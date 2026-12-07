# CODEX-ESTADO

> Ultima resposta processada: **07/12/2026 09:44** · publicado em **07/12/2026 09:49** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 07/12 09:44 · sessao 6a723aceca60 · INVENTARIO-PELA-REGRA · leitura · origem=Code

RESUMO: verde | proximo: injetar o TSV na VM e rodar a sonda pelo envelope | onde: bin/sonda_leitura.sh:235–241

```python
GABARITO_TSV = """__GABARITO__"""

import csv
import hashlib
import io
import re
import unicodedata
from collections import Counter, defaultdict
from decimal import Decimal

from colaboradores.models import Colaborador
from folha.export import (
    _feriado_no_mensal, _rubricas_map, datas_falta,
    eventos_do_fechamento_da_competencia, montar_bloco_falta, montar_linha_10,
    partes_da_linha,
)
from folha.pdf_export import _fmt
from ponto.models import FechamentoMensal

ANO, MES = 2026, 11
COMP = f"{ANO:04d}{MES:02d}"
EMPRESAS = {"ja": 2, "jsp": 3, "g3": 4}
PRINCIPAIS = ("25", "150", "200", "243", "8069", "8792")
AVULSAS = ("284", "251", "286")
RUBRICAS = tuple(codigo.zfill(4) for codigo in PRINCIPAIS + AVULSAS)
COLUNAS = ["empresa", "cod_colab", "nome_sha256", "cod_rubrica", "referencia"]
TOLERANCIA = Decimal("0.01")
ZERO = Decimal("0")
LIMITE_BYTES = 200_000
CORTE = "DETALHE CORTADO na sonda: "
DONO_NAO_APLICAVEL = (
    "DONO_NAO_APLICAVEL e6_oraculo.dono_da_divergencia recebe insumos "
    "de dia-colab, e o gabarito fornece referencias mensais por rubrica"
)


def norm(s):
    s = unicodedata.normalize('NFKD', s)
    s = ''.join(c for c in s if not unicodedata.combining(c))
    return ' '.join(s.upper().split())


def ler_dominio():
    por_hash = defaultdict(list)
    colabs = Colaborador.objects.order_by().values_list("pk", "nome", "empresa_id")
    for cid, nome, empresa_id in colabs.iterator():
        chave = hashlib.sha256(norm(nome).encode("utf-8")).hexdigest()
        por_hash[chave].append((cid, empresa_id))

    texto = GABARITO_TSV.strip("\r\n").removeprefix("\ufeff")
    leitor = csv.reader(io.StringIO(texto), delimiter="\t", strict=True)
    if next(leitor, None) != COLUNAS:
        raise ValueError("Cabecalho do TSV invalido ou gabarito ainda nao injetado")

    valores = defaultdict(Decimal)
    sem_par = Counter()
    ambiguos = 0
    pares_ambiguos = set()
    for linha in leitor:
        if len(linha) != len(COLUNAS):
            raise ValueError(f"Numero de colunas invalido na linha {leitor.line_num}")
        empresa, _, chave, codigo, referencia = (campo.strip() for campo in linha)
        if empresa not in EMPRESAS or not re.fullmatch(r"[0-9a-f]{64}", chave):
            raise ValueError(f"Empresa ou hash invalido na linha {leitor.line_num}")
        if not re.fullmatch(r"[0-9]{1,4}", codigo):
            raise ValueError(f"Rubrica invalida na linha {leitor.line_num}")
        codigo = codigo.zfill(4)
        if codigo not in RUBRICAS:
            continue
        if not re.fullmatch(r"[+-]?[0-9]+(?:,[0-9]+)?", referencia):
            raise ValueError(f"Referencia invalida na linha {leitor.line_num}")

        candidatos = por_hash.get(chave, ())
        if len(candidatos) > 1:
            ambiguos += 1
            pares_ambiguos.update((cid, codigo) for cid, _ in candidatos)
        elif not candidatos or candidatos[0][1] != EMPRESAS[empresa]:
            sem_par[empresa] += 1
        else:
            cid = candidatos[0][0]
            valores[cid, codigo] += Decimal(referencia.replace(",", "."))
    return valores, sem_par, ambiguos, pares_ambiguos


def ler_hasner(pares_ambiguos):
    valores = defaultdict(Decimal)
    unidades = {r.zfill(4): "dias" if r == "8792" else "horas" for r in PRINCIPAIS}
    config = {}
    mensais = FechamentoMensal.objects.filter(
        ano=ANO, mes=MES, colaborador__empresa_id__in=EMPRESAS.values(),
    ).select_related("colaborador__empresa").order_by()

    for fech in mensais.iterator():
        colab = fech.colaborador
        empresa = colab.empresa
        if empresa.pk not in config:
            config[empresa.pk] = (
                _rubricas_map(empresa), _feriado_no_mensal(MES, ANO, empresa.pk),
            )
        mapa, feriado_no_mensal = config[empresa.pk]
        linhas = []
        for evento, valor in eventos_do_fechamento_da_competencia(
            fech, feriado_no_mensal=feriado_no_mensal,
        ):
            rubrica = mapa.get(evento)
            if valor and rubrica and rubrica.codigo_fopag.zfill(4) in RUBRICAS:
                linhas.append((
                    montar_linha_10("0", COMP, rubrica.codigo_fopag, rubrica.tipo, valor, "0"),
                    rubrica.tipo,
                ))

        falta = mapa.get("falta_diurna")
        if falta and falta.codigo_fopag.zfill(4) in RUBRICAS:
            bloco = montar_bloco_falta(
                "0", COMP, datas_falta(colab, empresa, MES, ANO), "0",
                falta.codigo_fopag, falta.tipo,
            )
            if bloco:
                linhas.append((bloco[0], falta.tipo))

        for linha, tipo in linhas:
            registro = partes_da_linha(linha)
            if registro is None or registro["reg"] != "10":
                raise ValueError(f"Registro 10 invalido para colab_id={colab.pk}")
            codigo = registro["rubrica"]
            if tipo not in ("horas", "dias") or unidades.setdefault(codigo, tipo) != tipo:
                raise ValueError(f"Unidade incompativel na rubrica {int(codigo)}")
            par = (colab.pk, codigo)
            if par not in pares_ambiguos:
                numero = _fmt(registro["valor"], tipo).split()[0]
                valores[par] += Decimal(numero.replace(",", "."))
    return valores


def comparar(dominio, hasner):
    agregados, detalhes = [], []
    chaves = dominio.keys() | hasner.keys()
    for codigo in RUBRICAS:
        rubrica = int(codigo)
        contagem = Counter()
        soma_dom = soma_has = ZERO
        for cid in sorted(cid for cid, rub in chaves if rub == codigo):
            par = (cid, codigo)
            dom, has = dominio.get(par, ZERO), hasner.get(par, ZERO)
            soma_dom += dom
            soma_has += has
            if par not in hasner:
                tipo = "so_dominio"
            elif par not in dominio:
                tipo = "so_hasner"
            else:
                tipo = "iguais" if abs(dom - has) <= TOLERANCIA else "dif"
            contagem[tipo] += 1
            if tipo != "iguais":
                detalhes.append(
                    f"DIV rubrica={rubrica} colab_id={cid} dom={dom:f} has={has:f} tipo={tipo}"
                )
        agregados.append(
            f"AGREGADO rubrica={rubrica} iguais={contagem['iguais']} dif={contagem['dif']} "
            f"so_dominio={contagem['so_dominio']} so_hasner={contagem['so_hasner']} "
            f"soma_dom={soma_dom:f} soma_has={soma_has:f}"
        )
    return agregados, detalhes


def emitir(cabecalho, detalhes):
    def tamanho(linha):
        return len(linha.encode("utf-8")) + 1

    usados = sum(map(tamanho, cabecalho))
    print(*cabecalho, sep="\n")
    if usados + sum(map(tamanho, detalhes)) <= LIMITE_BYTES:
        for linha in detalhes:
            print(linha)
        return

    reserva = tamanho(f"{CORTE}{len(detalhes)} linhas")
    for i, linha in enumerate(detalhes):
        usados += tamanho(linha)
        if usados + reserva > LIMITE_BYTES:
            print(f"{CORTE}{len(detalhes) - i} linhas")
            break
        print(linha)


def main():
    dominio, sem_par, ambiguos, pares_ambiguos = ler_dominio()
    hasner = ler_hasner(pares_ambiguos)
    agregados, detalhes = comparar(dominio, hasner)
    cabecalho = agregados + [f"SEM_PAR empresa={e} n={sem_par[e]}" for e in EMPRESAS]
    cabecalho.extend([f"AMBIGUO n={ambiguos}", "FIM", DONO_NAO_APLICAVEL])
    emitir(cabecalho, detalhes)


main()
```

- O hash usa `Colaborador.nome` e a normalização fornecida. A sonda procura o hash no cadastro inteiro e, quando encontra um único colaborador, confere a empresa da linha. O mapeamento usado é `ja=2`, `jsp=3`, `g3=4`. `SEM_PAR` e `AMBIGUO` contam linhas do TSV. Pares Hasner ligados a um hash ambíguo ficam fora da comparação daquela rubrica para evitar um `so_hasner` indevido. `app/colaboradores/models.py:319–321`, `CLAUDE.md:118–122`, `app/docs/RELATORIOS-PLANO.md:27`, `app/docs/E0-FOLHA.md:14–18`.
- Para **25, 150, 200, 243 e 8069**, `eventos_do_fechamento_da_competencia` lê o `FechamentoMensal` de 11/2026 e devolve valores **em horas** por evento. `_rubricas_map` resolve evento para código e unidade, com precedência do cadastro da empresa. A sonda usa todos os mensais gravados das três empresas como universo Hasner. Os filtros de entrada e de status do emissor respondem a quem sairia no TXT. `app/ponto/models.py:408–431`, `app/ponto/models.py:484–490`, `app/folha/export.py:388–397`, `app/folha/export.py:419–466`, `app/folha/export.py:819–843`, `app/folha/export.py:1100–1107`.
- Para **8792**, o valor **em dias** vem de `datas_falta` e `montar_bloco_falta`. O export consulta as faltas aprovadas na janela da empresa e usa `len(datas)` no registro 10. Para ambas as unidades, a sonda usa a montagem real, lê o valor bruto com `partes_da_linha` e chama `_fmt` para obter a referência em horas decimais ou dias inteiros. Os zeros passados à montagem preenchem apenas os campos de identificação dessas linhas em memória. Eventos com o mesmo código são somados por `colab_id` e rubrica. `app/folha/export.py:34–45`, `app/folha/export.py:165–185`, `app/folha/export.py:215–252`, `app/folha/export.py:836–848`, `app/folha/pdf_export.py:34–40`.
- **284, 251 e 286** ocupam os três `AGREGADO` finais e aparecem por `colab_id` quando divergem. O aviso `DONO_NAO_APLICAVEL` sai uma vez após `FIM`. O juiz L-099 recebe insumos de **dia-colab**, e a assinatura não atribui dono a uma diferença mensal por rubrica. A atribuição fica para a leitura seguinte. O contraste mede impacto, conforme L-110. `app/ponto/management/commands/e6_oraculo.py:53–55`, `app/ponto/management/commands/e6_oraculo.py:182–195`, `app/docs/LEIS.md:122`, `app/docs/LEIS.md:138`, `CLAUDE.md:39–52`.
- O ensaio em memória passou com dados fictícios e as funções reais de montagem, leitura e conversão. Cobriu colisão de hash, soma de eventos, tolerância de `0,01` e corte em 200.000 bytes. O envelope da cópia executa `tenant_command shell --schema=juliani` com a role `leitor` e mantém sua própria trilha administrativa. Execução na VM, conteúdo do TSV real e resultados de produção: [nao verificado]. `bin/sonda_leitura.sh:115–143`, `bin/sonda_leitura.sh:235–250`.

## 07/12 09:40 · sessao 24e5468af6ac · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

C7 entregue com [relatório r.md](/home/ronald/wt-codex-dia-da-batida-juiz-unico-185631/app/r.md:1). A expansão do K6 por dia datado ficou fora da leitura do modal e do POST que valida a pergunta viva sem reabrir a disputa. A exceção vale só para o PK selecionado no fio. [Seleção do K6](/home/ronald/wt-codex-dia-da-batida-juiz-unico-185631/app/chamados/services/materializacao.py:890) · [Leitura do modal](/home/ronald/wt-codex-dia-da-batida-juiz-unico-185631/app/chamados/services/fio.py:362) · [POST](/home/ronald/wt-codex-dia-da-batida-juiz-unico-185631/app/chamados/services/fio.py:881)

**96 testes sem banco passaram.** Os dois novos falharam na base `ce1cbeeb9` pelo veto do K6, que ocultou Validar e recusou o POST. Ambos passaram com a cura e voltaram a falhar com o mutante que remove a condição por PK e reaplica o K6 a toda pergunta datada. [Resultados e mutante](/home/ronald/wt-codex-dia-da-batida-juiz-unico-185631/app/r.md:11)

Os dois testes ORM de referência ficaram intactos. A execução local parou no import de `django.contrib`, antes das asserções. O RED e o verde ORM seguem **[nao verificado]**, com os módulos para o Code no relatório. [Testes ORM](/home/ronald/wt-codex-dia-da-batida-juiz-unico-185631/app/chamados/tests/test_fio_le_o_juiz.py:17) · [Módulos para o Code](/home/ronald/wt-codex-dia-da-batida-juiz-unico-185631/app/r.md:24) [nao verificado]

## 07/12 09:39 · sessao 05a1799b7aeb · INVENTARIO-PELA-REGRA · leitura · origem=Code

RESUMO: achado 19 | proximo: revisar os deltas dos 19 FALSOS | onde: app/docs/BACKLOG.md:1689

A numeração da tabela é a do BACKLOG no anexo `linhas.txt`. Em **presente no stat?**, cada token aponta para seu bloco `===` no `stat.txt`. `†` marca `NAO-E-COMMIT` e `?` marca token sem bloco fornecido. Comparei a união dos arquivos listados pelo primeiro pai dos tokens de cada linha. **FALSO** indica que pelo menos um arquivo prometido ficou fora dessa união. Registrei na tabela quando a própria linha descreve a parte faltante como pendente. [nao verificado]

**Sim*** em **existe no HEAD?** confirma a linha 1 dos caminhos indicados na cópia. A referência Git `HEAD` é **[nao verificado]**. Entrego o conteúdo de `r.md` nesta resposta, em modo somente leitura.

| linha BACKLOG | obra | token(s) | arquivo prometido | presente no stat? | existe no HEAD? | veredito |
|---|---|---|---|---|---|---|
| BACKLOG.md:1680 | BUG-DIA-SEM-SAIDA | — | — | — | — | SEM-ARQUIVO-PROMETIDO |
| BACKLOG.md:1683 | C7-TELA-ADMIN-ENCERRA | `c5b8c7ac`, `3835dc128`, `dc4b9867d` | — | — | — | SEM-ARQUIVO-PROMETIDO |
| BACKLOG.md:1684 | BO-ATESTADO-409-MUDO | `665dd97e` | — | — | — | SEM-ARQUIVO-PROMETIDO |
| BACKLOG.md:1689 | VARREDURA-VIRA-EVENTO-24-CRONS | `fa5cd14`?, `aa36219d`, `88c07448` | `app/colaboradores/services/colaborador.py` | Não nos dois pousos listados. O gancho está na parte a nascer. | Sim* | FALSO |
| BACKLOG.md:1690 | CONTRATOS-RESTANTES-E1-E2-FOLHA-K6 | `fa5cd14`?, `b85f1e47`, `e604e68d`, `825bb46a`, `123237b3`, `02d65a44` | `app/escala/alimentacao.py`, `app/escala/folgas.py`, `app/ponto/management/commands/gerar_celulas.py` | Nenhum dos três nos blocos fornecidos. | Sim* | FALSO |
| BACKLOG.md:1697 | TURNO-ABERTO-UM-EMISSOR | `02d65a44`, `7b051b0b` | `app/docs/RELATO.md` | Sim, `7b051b0b` e `02d65a44`. | Sim* | OK |
| BACKLOG.md:1699 | ATA-NAO-DISPENSA-JUSTIFICADA | `44e268a8` | `app/ponto/services/cartorio.py` | Sim, `44e268a8`. | Sim* | OK |
| BACKLOG.md:1703 | SONDA-PARA-O-[nome] | — | `bin/sondas.sh`, `bin/sondas_rollback.py`, `bin/tests/test_sondas_rollback.sh`, `app/docs/RELATO.md` | [nao verificado] | Sim* | SEM-COMMIT |
| BACKLOG.md:1707 | VARREDURA-TRIAGEM | `23146e4e` | `app/docs/RELATO.md` | Sim, `23146e4e`. | Sim* | OK |
| BACKLOG.md:1715 | ESPELHO-FERIADO-DOBRA | `917b8afa`, `dc562da6` | `app/folha/porta_export.py`, `app/ponto/services/dia_pago.py` | Ambos em `917b8afa`. | Sim* | OK |
| BACKLOG.md:1730 | O262 | — | `app/core/juizes.py`, `app/core/contratos_estruturais.py`, `app/escala/models.py` | [nao verificado] | Sim* | SEM-COMMIT |
| BACKLOG.md:1731 | O263 | `5d157d1f` | `app/ponto/motor_calculo_v2.py`, `app/ponto/calculador/regras.py` | Ambos em `5d157d1f`. | Sim* | OK |
| BACKLOG.md:1732 | O263-FT | — | — | — | — | SEM-ARQUIVO-PROMETIDO |
| BACKLOG.md:1741 | O272 | `aad64415`, `3d644aa8` | `app/ponto/motor_calculo_v2.py` | Sim, `aad64415`. | Sim* | OK |
| BACKLOG.md:1742 | O273 | `75a5f4bf`, `aad64415`, `d9a32f55` | `app/ponto/services/he_pendente_lavrado.py` | Sim, `d9a32f55`. | Sim* | OK |
| BACKLOG.md:1749 | O280 | `a867325a` | — | — | — | SEM-ARQUIVO-PROMETIDO |
| BACKLOG.md:1754 | O284 | `8c545a89` | `app/relatorios/views.py`, `app/relatorios/services.py`, `app/relatorios/migrations/0002_loteespelho.py` | Todos em `8c545a89`. | Sim* | OK |
| BACKLOG.md:1758 | O288 | `8c545a89` | `app/folha/export.py`, `app/relatorios/cartao_pela_celula.py` | Nenhum em `8c545a89`, citado como base da certificação. | Sim* | FALSO |
| BACKLOG.md:1759 | O289 | — | `app/folha/porta_export.py` | [nao verificado] | Sim* | SEM-COMMIT |
| BACKLOG.md:1762 | O292 | `2613da74`, `20261016`† | `app/folha/porta_export.py` | Sim, `2613da74`. | Sim* | OK |
| BACKLOG.md:1776 | O306 | — | `app/chamados/juizes.py`, `app/chamados/services/declaracao_texto.py` | [nao verificado] | Sim* | SEM-COMMIT |
| BACKLOG.md:1777 | O307 | `5b37100b` | — | — | — | SEM-ARQUIVO-PROMETIDO |
| BACKLOG.md:1779 | O309 | `dd7beaad`, `6bd163b3` | — | — | — | SEM-ARQUIVO-PROMETIDO |
| BACKLOG.md:1780 | O310 | `14a34256` | — | — | — | SEM-ARQUIVO-PROMETIDO |
| BACKLOG.md:1786 | O316 | `bed515b7` | — | — | — | SEM-ARQUIVO-PROMETIDO |
| BACKLOG.md:1789 | O310-RAIOX | `3ea519d7`, `14a34256` | `app/folha/views_retrato.py`, `app/folha/urls.py` | Ambos em `3ea519d7`. | Sim* | OK |
| BACKLOG.md:1797 | O318 | — | — | — | — | SEM-ARQUIVO-PROMETIDO |
| BACKLOG.md:1799 | REGUA-DO-PERIODO-VEM-DA-ESCALA-DE-HOJE | `0752101f`, `f00f5a51` | Em `app/`, `ponto/services/fechamento.py`, `ponto/services/espelho.py`, `relatorios/pdf_espelho.py`, `folha/export.py`, `ponto/services/esmeril_espelho.py`, `ponto/management/commands/vigiar_motor_autoridade.py` | Os três primeiros em `0752101f`. Os três últimos são os pendentes nomeados e faltam em ambos os blocos. | Sim* | FALSO |
| BACKLOG.md:1820 | ESCREVER-CORTA-PAUTA-EM-SILENCIO | `3ea519d7` | `app/pautas/services.py` | Não. A linha cita o commit pelo transbordo e registra a cura como pendente. | Sim* | FALSO |
| BACKLOG.md:1848 | BO-HE-RECUSAR-LOTE-500 | — | `app/ponto/portas/he.py`, `bin/tests/test_atomicidade_da_porta.sh` | [nao verificado] | Sim* | SEM-COMMIT |
| BACKLOG.md:1849 | SEM-CELULA-11-DEVE-TER-CELULA | `a391c6e4` | `app/ponto/portas/celula.py` | Sim, `a391c6e4`. | Sim* | OK |
| BACKLOG.md:1853 | PLACAR-R6-CONTRATOS-COPIA-VELHA | — | `app/core/placar_estrutural.py` | [nao verificado] | Sim* | SEM-COMMIT |
| BACKLOG.md:1854 | JUIZ-CLASSIFICAR-POSICAO-NAO-POUSOU | `c7147608` | `app/config/crons.py`, `app/ponto/management/commands/reconciliar_geofence.py` | Ambos em `c7147608`. | Sim* | OK |
| BACKLOG.md:1856 | ITEM-3-TRANCA-SAI-PELA-L111 | `a7b8346a` | `app/ponto/services/fechamento.py`, `app/folha/management/commands/pre_fechamento.py`, `bin/placar_code.sh` | Os dois primeiros em `a7b8346a`. O placar é atribuído a outro comboio, sem token. | Sim* | FALSO |
| BACKLOG.md:1861 | CASA-ESCALA-E1 | — | `app/escala/servico_jornada.py`, `app/core/juizes.py`, `app/core/contratos_estruturais.py` | [nao verificado] | Sim* | SEM-COMMIT |
| BACKLOG.md:1862 | CASA-CHAMADO-C1 | — | `app/ponto/supra_juiz.py` | [nao verificado] | Sim* | SEM-COMMIT |
| BACKLOG.md:1863 | PERGUNTA-RESPONDIDA-E-MARCO-ACESO | — | `app/chamados/juizes.py` | [nao verificado] | Sim* | SEM-COMMIT |
| BACKLOG.md:1864 | CASA-ESCALA-E2 | — | `app/chamados/management/commands/auditar_invariantes_chamados.py` | [nao verificado] | Sim* | SEM-COMMIT |
| BACKLOG.md:1866 | CASA-ESCALA-E3 | — | `app/ponto/services/fechamento.py` | [nao verificado] | Sim* | SEM-COMMIT |
| BACKLOG.md:1867 | CASA-CHAMADO-C3 | — | — | — | — | SEM-ARQUIVO-PROMETIDO |
| BACKLOG.md:1870 | PAR-RELAMPAGO-PELO-TURNO | `87b42b45` | `app/ponto/management/commands/detectar_par_relampago.py` | Sim, `87b42b45`. | Sim* | OK |
| BACKLOG.md:1871 | REABRIR-PERGUNTA-A-PREMISSA | `bdfad18f`, `c03d1831`, `311b6a48`, `2cb96754` | `app/chamados/models.py` | Sim, `bdfad18f`. | Sim* | OK |
| BACKLOG.md:1873 | FECHADOR-POR-BATIDA-X-ENTRADA-ADIANTADA | `c03d1831` | `app/ponto/management/commands/detectar_ausencias.py` | Sim, `c03d1831`. | Sim* | OK |
| BACKLOG.md:1879 | ADMIN-RESOLVE-FLAP | `9705fb1f`, `a8dae552` | — | — | — | SEM-ARQUIVO-PROMETIDO |
| BACKLOG.md:1880 | ATA-X-TURNO | — | — | — | — | SEM-ARQUIVO-PROMETIDO |
| BACKLOG.md:1883 | FECHAR-PERGUNTA-A-PREMISSA | `927d8a02` | `app/chamados/models.py` | Sim, `927d8a02`. | Sim* | OK |
| BACKLOG.md:1884 | R1-A-i-FILTRO-DATA-CIVIL | — | `app/ponto/motor_calculo_v2.py` | [nao verificado] | Sim* | SEM-COMMIT |
| BACKLOG.md:1885 | S-ORFA-EM-ABERTO | — | — | — | — | SEM-ARQUIVO-PROMETIDO |
| BACKLOG.md:1887 | CELULA-CONCORDE-NO-MEIO-DO-TURNO | `a6e1a86a`, `ec3ec1d9` | `app/ponto/services/cartorio.py` | Sim, `a6e1a86a`. | Sim* | OK |
| BACKLOG.md:1888 | DIAPAGO-ATRAS-DA-RETRATACAO | — | — | — | — | SEM-ARQUIVO-PROMETIDO |
| BACKLOG.md:1890 | HE100-SEM-PREVISTO-SOZINHA | `46b61163` | — | — | — | SEM-ARQUIVO-PROMETIDO |
| BACKLOG.md:1891 | ABONADO-COM-SAIDA-ANTECIPADA | `3df9c01f` | — | — | — | SEM-ARQUIVO-PROMETIDO |
| BACKLOG.md:1893 | ORACULO-RECUSA-LINHA-SO-FOLGA | `46b61163` | `app/ponto/services/dia_pago.py` (`lavrar`) | Não. | Sim* | FALSO |
| BACKLOG.md:1899 | CONTRATO-20-DOIS-EVENTOS | `38f9fd00` | — | — | — | SEM-ARQUIVO-PROMETIDO |
| BACKLOG.md:1907 | LAUDO-[nome]-COL33-0310 | — | — | — | — | SEM-ARQUIVO-PROMETIDO |
| BACKLOG.md:1912 | DIA-DA-BATIDA-JUIZ-UNICO | `0747ffc92`, `fb8194db0` | — | — | — | SEM-ARQUIVO-PROMETIDO |
| BACKLOG.md:1923 | ESMERIL-PENDENTE | `01632417` | — | — | — | SEM-ARQUIVO-PROMETIDO |
| BACKLOG.md:1925 | QUEM-ACHA-O-BUG | — | `app/docs/RELATO.md` | [nao verificado] | Sim* | SEM-COMMIT |
| BACKLOG.md:1927 | R1-H-TURNO-DE-21H | `aaadf877` | `app/ponto/turnos.py` | Sim, `aaadf877`. | Sim* | OK |
| BACKLOG.md:1928 | BUG-RETRATO-HE-COMP-ANTERIOR | `a51b5dd4` | `app/ponto/management/commands/lavrar_he_pendente.py` | Sim, `a51b5dd4`. | Sim* | OK |
| BACKLOG.md:1929 | FOTO-X-VIVO | `d6e31350`, `5830d894` | — | — | — | SEM-ARQUIVO-PROMETIDO |
| BACKLOG.md:1932 | R1-DONO-LE-A-TELA | `a61ece3b` | `app/ponto/management/commands/e6_oraculo.py` | Sim, `a61ece3b`. | Sim* | OK |
| BACKLOG.md:1933 | R1-B-CXR-DIA | `a61ece3b` | `app/ponto/motor_calculo_v2.py` | Sim, `a61ece3b`. | Sim* | OK |
| BACKLOG.md:1935 | R1-F-ECO-FLUSH-SEM-TETO | `a61ece3b` | `app/ponto/turnos.py` | Sim, `a61ece3b`. | Sim* | OK |
| BACKLOG.md:1941 | CATRACA-DA-PERGUNTA-2 | — | `app/ponto/services/fechamento.py`, `app/folha/export.py`, `app/folha/previa.py` | [nao verificado] | Sim* | SEM-COMMIT |
| BACKLOG.md:1951 | BO-GESTAO-HE-ACESSO | — | `app/ponto/views.py` | [nao verificado] | Sim* | SEM-COMMIT |
| BACKLOG.md:1965 | TOAST-E-NOME-CALENDARIO | `ffd97ed8`, `6310e141` | `app/escala/folgas.py` | Sim, `ffd97ed8`. | Sim* | OK |
| BACKLOG.md:1969 | MANHA-0511 | `fbd10adb` | — | — | — | SEM-ARQUIVO-PROMETIDO |
| BACKLOG.md:1979 | ORDEM-VIVA-2811-1825 | `eb3611186`, `de15021a9`, `30fd995dc` | `app/folha/export.py` | Sim, `eb3611186`, citado para E4C-F5. | Sim* | OK |
| BACKLOG.md:2020 | CODEX-FAZ-TUDO-WRAPPER-2 | `c8fe9d364` | — | — | — | SEM-ARQUIVO-PROMETIDO |
| BACKLOG.md:2042 | LASTRO-PARTE-3 | — | `app/chamados/services/disputa_emissao.py` | [nao verificado] | Sim* | SEM-COMMIT |
| BACKLOG.md:2043 | PEP-REENTRADA | `8f0f16b9` | `app/chamados/services/disputa_emissao.py` | Não. O bloco lista `materializacao.py` e o teste. | Sim* | FALSO |
| BACKLOG.md:2055 | CODEX-CONSTRUTOR-NEGOCIO | `37880aa1` | `app/docs/LEIS.md`, `app/docs/CORTES.md`, `CLAUDE.md`, `bin/tests/test_codex_pergunta.sh` | Três em `37880aa1`. Falta `app/docs/CORTES.md`. | Sim* | FALSO |
| BACKLOG.md:2060 | SOMBRA-NAO-CABE-2 | `0d234d12` | — | — | — | SEM-ARQUIVO-PROMETIDO |
| BACKLOG.md:2074 | C20-O169 | — | `app/ponto/services/cluster_espurio.py` | [nao verificado] | Sim* | SEM-COMMIT |
| BACKLOG.md:2079 | F-346 | `2d508beb` | — | — | — | SEM-ARQUIVO-PROMETIDO |
| BACKLOG.md:2080 | H12H06-SEPARA-E-CRONTAB | `ca278fc4` | `app/ponto/migrations/0077_ausencia_minutos_help_text_grade.py` | Sim, `ca278fc4`. | Sim* | OK |
| BACKLOG.md:2083 | LEI-H12H06-B-A | `858b5d7a`, `0fca1581` | — | — | — | SEM-ARQUIVO-PROMETIDO |
| BACKLOG.md:2089 | TIPO-NA-FONTE | — | `bin/leitores_de_chave.py` | [nao verificado] | Sim* | SEM-COMMIT |
| BACKLOG.md:2090 | CADEIA-DO-CONTRATO-20 | `d6da985`?, `f3ebd821b` | `app/folha/export.py`, `app/ponto/services/dia_pago.py` | Nenhum em `f3ebd821b`, a cópia citada para o passo 3. | Sim* | FALSO |
| BACKLOG.md:2092 | FERIADO-POR-POSTO | `df7cd9d29`, `a95a47d4c` | — | — | — | SEM-ARQUIVO-PROMETIDO |
| BACKLOG.md:2094 | UMA-OBRA-FERIADO-2211-0105 | `df7cd9d29` | — | — | — | SEM-ARQUIVO-PROMETIDO |
| BACKLOG.md:2102 | A-TELA-DO-DIA-LE-UM-JUIZ | `4bac7b0f9` | — | — | — | SEM-ARQUIVO-PROMETIDO |
| BACKLOG.md:2105 | NOTURNO-A-JANELA-NO-DIA-DO-TURNO | `0d1e5ddf5` | `app/ponto/motor_calculo_v2.py` | Sim, `0d1e5ddf5`. | Sim* | OK |
| BACKLOG.md:2117 | FERIADO-SEM-LIMITE-DO-SUPRIMIDO | `03e430f59`, `24851c4f9` | `app/ponto/motor_calculo_v2.py`, `app/folha/porta_export.py` | Ambos nos dois blocos. | Sim* | OK |
| BACKLOG.md:2118 | A4-ESPELHO-AUSENCIA-ABERTA | `fe0d48b36` | — | — | — | SEM-ARQUIVO-PROMETIDO |
| BACKLOG.md:2133 | GUARDA-10-B | `4bac7b0f9` | — | — | — | SEM-ARQUIVO-PROMETIDO |
| BACKLOG.md:2138 | UI-EDITAR-RAIZ | `be0bf6863` | `app/templates/escala/tipos_lista.html` | Sim, `be0bf6863`. | Sim* | OK |
| BACKLOG.md:2142 | RESOLVER-PASSA-NA-FRENTE | `ce4a9887e`, `a103bd362`, `ffdecbf34`, `e3bed7c83`, `43d0f921c` | — | — | — | SEM-ARQUIVO-PROMETIDO |
| BACKLOG.md:2148 | [nome]-FERIADO-PELA-TELA | `4b6c5cf6e`, `0554705e3` | — | — | — | SEM-ARQUIVO-PROMETIDO |
| BACKLOG.md:2154 | CODIGO-DOMINIO-VALIDO | `9fe5de435` | — | — | — | SEM-ARQUIVO-PROMETIDO |
| BACKLOG.md:2160 | FIM-DE-SEMANA-JA-OS-6-DO-RETRATO | `a062568df`, `4c11dd7fd`, `ae908123b` | — | — | — | SEM-ARQUIVO-PROMETIDO |
| BACKLOG.md:2165 | VIGIA-ORFAS-NO-ESTADO | `99dc1f3df`, `4a26e0917` | `app/chamados/management/commands/reconciliar_chamados.py`, `bin/gerar_estado.py`, `bin/relato.sh`, `bin/vigia_orfas_estado.py` | Produtor em `99dc1f3df`. Três leitores em `4a26e0917`, citado como branch. | Sim* para os três primeiros. `bin/vigia_orfas_estado.py` ausente da cópia. | OK |
| BACKLOG.md:2180 | SIMPLIFICA-V3-2211-1726 | `6f48ecf3b`, `f71acc4bb` | — | — | — | SEM-ARQUIVO-PROMETIDO |
| BACKLOG.md:2223 | FIO-DUP-BUG31-PAI | `212742e70`, `be537f593` | `app/chamados/reconciliador.py`, `app/chamados/models.py` | Respectivamente em `212742e70` e `be537f593`. | Sim* | OK |
| BACKLOG.md:2230 | C20-JUIZ-3 | `de9fd69b`, `0f918814` | — | — | — | SEM-ARQUIVO-PROMETIDO |
| BACKLOG.md:2236 | DIA-SEM-TRABALHO-PORTA-L1-PELA-HE | `335650292`, `5bf811b24`, `dd91a4466`, `3e1c8b356` | — | — | — | SEM-ARQUIVO-PROMETIDO |
| BACKLOG.md:2261 | V2-BUGS-DO-MOTOR | `a23831c3` | — | — | — | SEM-ARQUIVO-PROMETIDO |
| BACKLOG.md:2271 | FERIAS-CANCELAR-2X | `96796e7a` | `app/ferias/services.py` | Sim, `96796e7a`. | Sim* | OK |
| BACKLOG.md:2276 | UI-CAMERA-ALTERNATIVA | `93b532e5a`, `7d7e74651`, `151b0666a` | `app/templates/ponto/bater_ponto_v2.html` | Sim, `93b532e5a` e `151b0666a`. | Sim* | OK |
| BACKLOG.md:2293 | AGENTE-NO-MODELO-V5 | `78cb8aee4`, `eb76e7be7`, `86a57f55b`, `a0b0defec`, `815c32833`†, `1126200141`† | `CLAUDE.md`, `bin/disjuntor.py`, `app/docs/PISTA.md` | Os dois primeiros em `78cb8aee4`. `PISTA.md` consta na lista a curar e falta nos blocos. | Sim* | FALSO |
| BACKLOG.md:2298 | RAMO2-B-EM-TURNO-QUE-CRUZA | `d63a32aec`, `aa0fc4cf2`, `942343568`, `60b7c7c0a` | — | — | — | SEM-ARQUIVO-PROMETIDO |
| BACKLOG.md:2305 | FERIADO-L097-MOTOR | `b81fa076e`, `b5f31ce1`† | `app/ponto/motor_calculo_v2.py` | Sim, `b81fa076e`. | Sim* | OK |
| BACKLOG.md:2323 | RAMO2-HERANCA-VAO | `baa545c4f`, `f8a0e4c18`, `2055d8760`, `54f9b267e`, `dd9afbd15`† | `app/ponto/motor_calculo_v2.py` | Sim, inclusive em `54f9b267e`. | Sim* | OK |
| BACKLOG.md:2332 | FDS-FERIAS-COM-BATIDA-PORTA | `2ec3775a5`, `03bde8fd0` | — | — | — | SEM-ARQUIVO-PROMETIDO |
| BACKLOG.md:2337 | INVENTARIO-PELA-REGRA | `a7db5c67a` | `logs/INVENTARIO/progresso.md`, `logs/INVENTARIO/lista.md` | Nenhum em `a7db5c67a`. | Ambos ausentes da cópia. | FALSO |
| BACKLOG.md:2361 | LISTA-LIMPA-0612 | — | `app/docs/RELATO.md` | [nao verificado] | Sim* | SEM-COMMIT |
| BACKLOG.md:2389 | DST-L2-JZ1 | `dfb866cf8`, `c5a74ace3`, `5e79a6e25`, `1119032433`† | `app/ponto/services/cartorio.py`, `app/chamados/reconciliador.py` | Ambos em `5e79a6e25`. `c5a74ace3` lista o reconciliador. | Sim* | OK |
| BACKLOG.md:2393 | E4C-F5-INSTANTE | `2c1e9bd93`, `eb3611186`, `e5e107913` | Em `app/chamados/migrations/`, `0057_decisao_entrada_do_ato.py`, `0058_decisao_entrada_do_ato_historico.py` | Ambas em `eb3611186` e `e5e107913`. | Sim* | OK |
| BACKLOG.md:2396 | SUITE-ROTEIA-PARA-PISTA | `38a3f0b91`, `e44ffdd74`, `2bdf699ce`, `b0cf0c2cd` | — | — | — | SEM-ARQUIVO-PROMETIDO |
| BACKLOG.md:2397 | SUITE-ROTEIA-F2 | `a6e4ed534`, `75ba1fb99`, `1f4b92cff`, `1126201342`† | — | — | — | SEM-ARQUIVO-PROMETIDO |
| BACKLOG.md:2398 | V6-LISTA-ORFAS | `123713978` | — | — | — | SEM-ARQUIVO-PROMETIDO |
| BACKLOG.md:2399 | O30-LOTE-MINIMA | `5365ba350` | — | — | — | SEM-ARQUIVO-PROMETIDO |
| BACKLOG.md:2400 | CODEX-CONSTROI-MOTOR | `279aac944`, `73464f2fd` | — | — | — | SEM-ARQUIVO-PROMETIDO |
| BACKLOG.md:2409 | CUSTO-DE-COORDENACAO-OBRA-PRONTA-ACORDA | `cef444531`, `301e86ef`†, `ac2b7bf31`, `e4300ff94`, `01987fb8b`, `d6dc66ce2` | `bin/rc_sem_colher.py`, `bin/acorda.py`, `bin/tests/test_acorda.sh` | Todos em `cef444531` e `ac2b7bf31`. | Sim* | OK |
| BACKLOG.md:2411 | CUSTO-DE-COORDENACAO-B3-POR-EFEITO | `8d67524cc`†, `eaa6b984e` | `bin/disjuntor.py`, `bin/tests/test_b3_solta_sozinho.sh` | Ambos em `eaa6b984e`. | Sim* | OK |
| BACKLOG.md:2424 | CRON15-PRAZO-E-FOLGA-RELOGIO | `8b24a50ec` | — | — | — | SEM-ARQUIVO-PROMETIDO |
| BACKLOG.md:2439 | E4C-F1-B2b-F0 | `f3bac95b7` | `app/chamados/services/fio.py`, `app/chamados/models.py`, `app/chamados/reconciliador.py` | Só `reconciliador.py`. | Sim* | FALSO |
| BACKLOG.md:2440 | E4C-F8 | `6d43fe48f` | — | — | — | SEM-ARQUIVO-PROMETIDO |
| BACKLOG.md:2441 | E4C-F8-FILA-POS-POUSO | `cbbf2c37b` | `app/chamados/juizes.py`, `app/chamados/services/carga_pergunta_viva.py`, `app/colaboradores/services/calendario.py`, `app/escala/services/cadastro_realidade.py`, `app/chamados/services/tarefa_do_dia.py` | Só `juizes.py` e `tarefa_do_dia.py`. | Sim* | FALSO |
| BACKLOG.md:2442 | DST-L2-JZ1-C6 | `c5a74ace3` | `app/chamados/reconciliador.py` | Sim, `c5a74ace3`. | Sim* | OK |
| BACKLOG.md:2443 | DST-L2-JZ1-C7 | `1c4e50fce` | `app/chamados/reconciliador.py` | Sim, `1c4e50fce`. | Sim* | OK |
| BACKLOG.md:2457 | TREM-DE-POUSO-1911 | `154d30455`, `3308f7599`, `8a4697c0e` | — | — | — | SEM-ARQUIVO-PROMETIDO |
| BACKLOG.md:2464 | RETOMA-HE-REVOGADA-E-LOTE3 | `271ecba2e`, `be4a6219e` | — | — | — | SEM-ARQUIVO-PROMETIDO |
| BACKLOG.md:2476 | S6-INTERMITENTE-FERIADO-CURA-A | `cfc392c64`, `6d087c0e`† | `app/ponto/motor_calculo_v2.py`, `app/core/juizes.py` | Nenhum em `cfc392c64`. | Sim* | FALSO |
| BACKLOG.md:2498 | MOTOR-LE-O-TURNO-INSTRUMENTO | `ffbda473`, `a1d70f61`, `390a53c8` | — | — | — | SEM-ARQUIVO-PROMETIDO |
| BACKLOG.md:2504 | ACORDA-NA-PORTA | `e52652852` | `bin/acorda.py` | Sim, `e52652852`. | Sim* | OK |
| BACKLOG.md:2509 | RESOLVER-F1 | `880cabf6b` | — | — | — | SEM-ARQUIVO-PROMETIDO |
| BACKLOG.md:2515 | FIO-E0-V4-E1-ENTRADAS | `a8a692f55`, `297499b8`, `12740227`, `344a9ddd` | — | — | — | SEM-ARQUIVO-PROMETIDO |
| BACKLOG.md:2516 | FIO-E0-V4-E1-FILA | `7aa48401`, `45cf0e53` | — | — | — | SEM-ARQUIVO-PROMETIDO |
| BACKLOG.md:2523 | E1-FILA-V2-2-TRAVA | `e9bf5de2` | — | — | — | SEM-ARQUIVO-PROMETIDO |
| BACKLOG.md:2528 | FIO-E0-V4-E2-FUNCAO | `e93205c6`, `e2dc08e2`, `7c16da320` | — | — | — | SEM-ARQUIVO-PROMETIDO |
| BACKLOG.md:2542 | FIO-E0-V4-E4-ESCRITORES | `892159c5f`, `71a29260b` | — | — | — | SEM-ARQUIVO-PROMETIDO |
| BACKLOG.md:2552 | FIO-E0-V4-E4A-2 | `613a51498` | `app/config/crons.py` | Não. | Sim* | FALSO |
| BACKLOG.md:2598 | BUG-PAR-VOLTA-AGORA | `43c820cbc`, `41f5648af` | `app/chamados/services/materializacao.py` | Sim nos dois blocos. | Sim* | OK |
| BACKLOG.md:2606 | PAR-RELAMPAGO-A-LISTA-DO-ADMIN | `e216b756a` | `app/config/crons.py`, `app/ponto/management/commands/detectar_par_relampago.py` | Ambos em `e216b756a`. | Sim* | OK |
| BACKLOG.md:2607 | O168-GUARDA-NO-GATE-DO-PAI | `d33c0a899` | `app/ponto/supra_juiz.py` | Sim, `d33c0a899`. | Sim* | OK |
| BACKLOG.md:2628 | PISTA-CAMADAS | `67fa8dcf4`, `051e1b5b4` | `bin/pista_certifica.sh` | Sim, `051e1b5b4`. | Sim* | OK |
| BACKLOG.md:2657 | PROPORCAO-POR-RISCO | `6756cd7e6` | `bin/selo_proporcao.sh`, `bin/tests/test_selo_proporcao.sh`, `app/docs/CORTES.md` | Só `app/docs/CORTES.md`. | Sim* | FALSO |
| BACKLOG.md:2708 | O169-FECHADA | — | `app/ponto/services/cluster_espurio.py` | [nao verificado] | Sim* | SEM-COMMIT |
| BACKLOG.md:2734 | O10-TROCA-DE-PLANTAO-ENTRA | `c3ba27d7`, `40019f43` | `app/ponto/portas/celula.py` | Não em ambos. | Sim* | FALSO |
| BACKLOG.md:2750

[truncado em 20000 de 23850 caracteres]

## 07/12 09:39 · sessao 1bf288a63765 · INVENTARIO-PELA-REGRA · leitura · origem=Code

RESUMO: achado 25 | proximo: conferir os diffs dos pousos apontados | onde: app/docs/BACKLOG.md:1238

`BACKLOG.md` abaixo é `app/docs/BACKLOG.md`. A coluna do `stat` cruza os arquivos prometidos com a união dos blocos dos tokens citados na própria linha. `†` indica `NAO-E-COMMIT` no anexo. `FALSO` indica que pelo menos um arquivo prometido ficou fora dessa união. O critério inclui alterações descritas como pendentes e arquivos cuja publicação é explícita. Isso permite ler os achados de pouso parcial no contexto da própria linha. (`BACKLOG.md:913`, `BACKLOG.md:942`, `BACKLOG.md:1497`)

Na coluna do HEAD, **Sim** significa que todos os caminhos da célula existem na cópia entregue, com a linha 1 disponível em cada arquivo. As ausências na cópia estão discriminadas. A identidade Git do HEAD fica **[nao verificado]**, pois a cópia não tem `.git`. O relatório segue no chat para respeitar a regra de só leitura.

| linha BACKLOG | obra | token(s) | arquivo prometido | presente no stat? | existe no HEAD? | veredito |
|---|---|---|---|---|---|---|
| BACKLOG.md:18 | DEPLOY-[nome]-ELO-DA-CORRENTE → MODO-COMUM-OUT-DO-LOTE | `af710af2`, `dcd18e10`, `a25e2149` | — | — | — | SEM-ARQUIVO-PROMETIDO |
| BACKLOG.md:19 | JUSTIFICATIVA-ENCERRA-ORIGEM → O261-FIO-MORTO-PELO-RETRATO | `77eb28ce` | — | — | — | SEM-ARQUIVO-PROMETIDO |
| BACKLOG.md:22 | COL129-DONO-PELO-JUIZ → LASTRO-DEGRAU-2 | `98dea532` | — | — | — | SEM-ARQUIVO-PROMETIDO |
| BACKLOG.md:23 | CONTRATO-20-LASTRO-E-ORFAS → COL129-DONO-PELO-JUIZ | `ac721607`, `6e43f5cd` | — | — | — | SEM-ARQUIVO-PROMETIDO |
| BACKLOG.md:24 | O-OUTBOX → CONTRATO-20-LASTRO-E-ORFAS | `e0bb9cf8`, `2cd634cb`, `42d59e46` | — | — | — | SEM-ARQUIVO-PROMETIDO |
| BACKLOG.md:25 | JUIZ-DO-PAR-DUAS-ENTRADAS → O-OUTBOX | `b3bf529e`, `77c6193c` | — | — | — | SEM-ARQUIVO-PROMETIDO |
| BACKLOG.md:30 | PENDENCIA-SEM-JUIZ-3 → SILENCIO-VENCIDO-VOLTA | — | — | — | — | SEM-ARQUIVO-PROMETIDO |
| BACKLOG.md:31 | REGISTRADO-INSTRUMENTO → PENDENCIA-SEM-JUIZ-3 | `a8730557` | — | — | — | SEM-ARQUIVO-PROMETIDO |
| BACKLOG.md:32 | CONTRATO-20-DOIS-EVENTOS → REGISTRADO-INSTRUMENTO | `38f9fd00` | — | — | — | SEM-ARQUIVO-PROMETIDO |
| BACKLOG.md:35 | TERMOMETRO-GRAVA-SEM-TRILHA → SOMBRA-NAO-CABE-ANTES-DO-VIZINHO | `96c5225c` | — | — | — | SEM-ARQUIVO-PROMETIDO |
| BACKLOG.md:37 | O245-CAMADA-COBERTURA → SELO-FECHAR3-INSTAVEL | `9d0cd974` | — | — | — | SEM-ARQUIVO-PROMETIDO |
| BACKLOG.md:38 | TRILHA-DO-VINCULO-MENTE → O245-CAMADA-COBERTURA | `5e9a0a51` | — | — | — | SEM-ARQUIVO-PROMETIDO |
| BACKLOG.md:40 | JUIZ-PERGUNTA-VIVA-MUDA-SEM-FATO → PASSIVO-VIVA-EM-DISPUTA-FECHADA | `2db04de4` | — | — | — | SEM-ARQUIVO-PROMETIDO |
| BACKLOG.md:49 | FECHAR-PERGUNTA-A-PREMISSA → COBERTURA-PARCIAL-UM-JUIZ | `927d8a02` | — | — | — | SEM-ARQUIVO-PROMETIDO |
| BACKLOG.md:50 | PERGUNTA-DO-DIA-EM-CURSO → FECHAR-PERGUNTA-A-PREMISSA | `165fee20` | — | — | — | SEM-ARQUIVO-PROMETIDO |
| BACKLOG.md:84 | CASA-CHAMADO-C1 → CASA-ESCALA-E4 | — | — | — | — | SEM-ARQUIVO-PROMETIDO |
| BACKLOG.md:90 | JUIZ-CLASSIFICAR-POSICAO-NAO-POUSOU | `c7147608` | — | — | — | SEM-ARQUIVO-PROMETIDO |
| BACKLOG.md:93 | CASA-CHAMADO-C3 | — | — | — | — | SEM-ARQUIVO-PROMETIDO |
| BACKLOG.md:96 | CASA-ESCALA-E3 → CASA-CHAMADO-C3 | — | — | — | — | SEM-ARQUIVO-PROMETIDO |
| BACKLOG.md:99 | CASA-ESCALA E1–E3 / CASA-CHAMADO C1–C2 | — | — | — | — | SEM-ARQUIVO-PROMETIDO |
| BACKLOG.md:102 | CASA-ESCALA-E2 → CASA-CHAMADO-C1 | — | — | — | — | SEM-ARQUIVO-PROMETIDO |
| BACKLOG.md:104 | CASA-ESCALA-E1 → CASA-ESCALA-E2 | — | — | — | — | SEM-ARQUIVO-PROMETIDO |
| BACKLOG.md:106 | GRUPO-D-DIA-ACUSA-SEM-FIO → CASA-ESCALA-E1 | — | — | — | — | SEM-ARQUIVO-PROMETIDO |
| BACKLOG.md:109 | SEM-CELULA-11-DEVE-TER-CELULA | `a391c6e4` | — | — | — | SEM-ARQUIVO-PROMETIDO |
| BACKLOG.md:119 | REABRIR-NAO-DESTROI | `0204513c` | — | — | — | SEM-ARQUIVO-PROMETIDO |
| BACKLOG.md:123 | BO-ATESTADO-ANDROID-ERRO-AO-ENVIAR | `51cc4984` | — | — | — | SEM-ARQUIVO-PROMETIDO |
| BACKLOG.md:128 | VIGIA-NAO-VE-350-DOS-369-DIAS-CALADOS | `d7ca74da` | — | — | — | SEM-ARQUIVO-PROMETIDO |
| BACKLOG.md:135 | BO-INSS-LEITORES-QUE-NAO-MIGRARAM → SEM-CELULA-NA-JANELA-INTEIRA | `9e0ce0f6` | — | — | — | SEM-ARQUIVO-PROMETIDO |
| BACKLOG.md:138 | LOG-BEST-EFFORT-EM-DOBRO → BO-INSS-LEITORES-QUE-NAO-MIGRARAM | `a86d0e1d` | — | — | — | SEM-ARQUIVO-PROMETIDO |
| BACKLOG.md:150 | E1, pares (5) | — | — | — | — | SEM-ARQUIVO-PROMETIDO |
| BACKLOG.md:241 | O286 citada | — | — | — | — | SEM-ARQUIVO-PROMETIDO |
| BACKLOG.md:321 | O259 / O262 / GRUPO-D | — | — | — | — | SEM-ARQUIVO-PROMETIDO |
| BACKLOG.md:581 | O204 / O200 / GEO-SILENCIO-DE-PING | — | — | — | — | SEM-ARQUIVO-PROMETIDO |
| BACKLOG.md:600 | O197 → O44 | — | — | — | — | SEM-ARQUIVO-PROMETIDO |
| BACKLOG.md:737 | LEI-DESLIGADO-NAO-TRAVA | `9e2c54017` | `app/folha/fora_da_folha.py`, `app/folha/export.py` | Sim | Sim | OK |
| BACKLOG.md:744 | SITUACAO-LEITOR-CRU | `c06ed46c7`, `5bfb8cb76` | `app/colaboradores/services/desligamento.py` | Sim | Sim | OK |
| BACKLOG.md:757 | HJ-091-LISTA | `63bed9ab5`, `8376da7aa` | — | — | — | SEM-ARQUIVO-PROMETIDO |
| BACKLOG.md:777 | E3-RESTO-R3 | `522b7eb48`, `f8ee770a5`, `690fde88b` | — | — | — | SEM-ARQUIVO-PROMETIDO |
| BACKLOG.md:785 | HOOK-DE-MENSAGEM-EM-TODA-COPIA | — | `commit-msg` | — | Ausente na cópia | SEM-COMMIT | [nao verificado]
| BACKLOG.md:809 | SELOS-CANON-I1 | `8f0982990` | `bin/tests/test_censo_antes_da_vaga.sh` | Sim | Sim | OK |
| BACKLOG.md:814 | O-OUTBOX | `e0bb9cf8` | `app/docs/PLANO-PADROES.md`, `app/config/crons.py` | Só `crons.py` | Sim | FALSO |
| BACKLOG.md:832 | E4C-F1-B2 | `c26d0941f` | — | — | — | SEM-ARQUIVO-PROMETIDO |
| BACKLOG.md:836 | E4D-CONTRATO-ROTA-B | `bd8973793`, `a6b4feb71`, `bf7b6deba` | — | — | — | SEM-ARQUIVO-PROMETIDO |
| BACKLOG.md:848 | SMOKE-CHROMIUM-ENCERRA-0 | `557110fab` | `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py`, `app/core/tests/smoke_feriado_chromium.js` | Sim | Sim | OK |
| BACKLOG.md:852 | AUSENCIA-EFEITO-PELO-ESTADO | `44e0be955` | — | — | — | SEM-ARQUIVO-PROMETIDO |
| BACKLOG.md:853 | AUSENCIA-EFEITO-POS-SALVAR-FILA | `e62b7091c` | — | — | — | SEM-ARQUIVO-PROMETIDO |
| BACKLOG.md:865 | UI-VINCULO-MOSTRA-O-CALENDARIO | `7849ee7d2` | `app/templates/colaboradores/partials/painel_vinculo.html`, `app/colaboradores/views.py` | Sim | Sim | OK |
| BACKLOG.md:872 | TERMOMETRO-GRAVA-SEM-TRILHA | `96c5225c`, `47ce5996` | `app/colaboradores/services/vinculo.py`, `app/escala/regua_defesa.py` | Sim, `96c5225c` | Sim | OK |
| BACKLOG.md:873 | SOMBRA-NAO-CABE-ANTES-DO-VIZINHO | `9269eae0` | — | — | — | SEM-ARQUIVO-PROMETIDO |
| BACKLOG.md:892 | POUSOS-CONDICIONAIS-1611 | `3adf703e3` | — | — | — | SEM-ARQUIVO-PROMETIDO |
| BACKLOG.md:903 | N1-PERGUNTAS-DO-APP | `4892a6ab`, `0e4e4b71`, `3e631f42` | `app/chamados/juizes.py`, `app/colaboradores/services/ficha.py` | Sim, `4892a6ab` | Sim | OK |
| BACKLOG.md:904 | LAVRAR-HE-PENDENTE-ESCALA | `18e1afc4` | — | — | — | SEM-ARQUIVO-PROMETIDO |
| BACKLOG.md:907 | JUIZ-DO-PAR-DUAS-ENTRADAS | `b3bf529e`, `77c6193c` | — | — | — | SEM-ARQUIVO-PROMETIDO |
| BACKLOG.md:909 | TRILHA-DO-VINCULO-MENTE | `5e9a0a51` | `app/colaboradores/services/vinculo.py`, `app/colaboradores/views.py` | Sim | Sim | OK |
| BACKLOG.md:911 | REGISTRADO-NAO-E-VIVO | — | — | — | — | SEM-ARQUIVO-PROMETIDO |
| BACKLOG.md:912 | REGISTRADO-INSTRUMENTO | `a8730557` | `app/core/tests/test_registrado_nao_e_pendencia.py` | Não | Sim | FALSO |
| BACKLOG.md:913 | PENDENCIA-SEM-JUIZ-3 | `a8730557`, `511b6cad` | `app/chamados/services/painel.py`, `app/chamados/views.py`, `app/escala/services/furos_diarios.py` | Faltou `painel.py` | Sim | FALSO |
| BACKLOG.md:917 | COBERTURA-PARCIAL-UM-JUIZ | `fb813587`, `03bb451d` | `app/ponto/supra_juiz.py`, `app/escala/utils.py` | Só `supra_juiz.py`, em `03bb451d` | Sim | FALSO |
| BACKLOG.md:925 | FIO-LE-O-JUIZ | `7c9e4c27` | `app/chamados/services/disputa_emissao.py`, `app/chamados/services/fio.py` | Sim | Sim | OK |
| BACKLOG.md:926 | O245-CAMADA-COBERTURA | `9d0cd974` | `app/docs/MAPA.md` | Sim | Sim | OK |
| BACKLOG.md:927 | SELO-FECHAR3-INSTAVEL | `5e8a2fd4`, `368067ac` | `app/chamados/tests/test_fechar3_retorno_do_gate.py` | Sim, `368067ac` | Sim | OK |
| BACKLOG.md:930 | CXR-TELA-LE-O-MOTOR | `94d41ea5`, `6a5e5ad8` | `app/escala/services/cadastro_realidade.py` | Sim, `94d41ea5` | Sim | OK |
| BACKLOG.md:942 | CODEX-ESTADO-NO-RELATO | `0161967a` | `CODEX-ESTADO.md`, `bin/raspar_publico.py`, `bin/relato.sh` | Só `bin/relato.sh` | `CODEX-ESTADO.md` ausente na cópia, outros dois presentes | FALSO |
| BACKLOG.md:944 | JUIZ-DO-PAR-GRUPO-1 | `9ed75130` | `app/ponto/propositor.py`, `app/ponto/services/flip_auto.py`, `app/chamados/services/materializacao.py`, `app/ponto/management/commands/propor_reorganizacao.py`, `app/ponto/services/cartorio.py`, `app/chamados/services/desvio_escala.py`, `app/chamados/services/declaracao_texto.py`, `app/chamados/detector_anomalias.py`, `app/ponto/services/lastro.py` | Só `flip_auto.py` e `cartorio.py` | Sim | FALSO |
| BACKLOG.md:952 | CALENDARIO-HOJE-MINIMO | `8c23399a` | `app/colaboradores/services/calendario.py` | Sim | Sim | OK |
| BACKLOG.md:965 | E4-7-LOTE-D4 | `a62862d4` | `app/ponto/status_dia.py` | Não | Sim | FALSO |
| BACKLOG.md:970 | DISJUNTOR-B1-ESPERA-OCIOSA | — | — | — | — | SEM-ARQUIVO-PROMETIDO |
| BACKLOG.md:973 | E4-D5-PROD | — | — | — | — | SEM-ARQUIVO-PROMETIDO |
| BACKLOG.md:974 | E4-1-SAIDA-II | `fb84b97d` | — | — | — | SEM-ARQUIVO-PROMETIDO |
| BACKLOG.md:975 | E4-6-SAIDA-II | `fb84b97d` | — | — | — | SEM-ARQUIVO-PROMETIDO |
| BACKLOG.md:979 | E4-7-SAIDA-III | `a62862d4` | — | — | — | SEM-ARQUIVO-PROMETIDO |
| BACKLOG.md:984 | B3-DISPARO-TARDIO-EM-OBRA-POUSADA | `4307c01e6`, `a3657859e95eaebb1`† | — | — | — | SEM-ARQUIVO-PROMETIDO |
| BACKLOG.md:985 | E4-8-SAIDA-I | `115196f4` | `app/relatorios/furos.py` | Sim | Sim | OK |
| BACKLOG.md:991 | COBPARC-FILA-ROTULO | — | `app/inteligencia/calculadores.py`, `app/chamados/services/pergunta_no_app.py` | — | Sim | SEM-COMMIT |
| BACKLOG.md:1011 | E4CAL-L1-POUSO-0411 | `95aa4fe1`, `44dd43c6`, `c960973b` | — | — | — | SEM-ARQUIVO-PROMETIDO |
| BACKLOG.md:1024 | V3-DOBRA-SEM-NOTURNA | — | — | — | — | SEM-ARQUIVO-PROMETIDO |
| BACKLOG.md:1026 | O261-E-CELULA-20-UM-DONO | `a8709a53` | — | — | — | SEM-ARQUIVO-PROMETIDO |
| BACKLOG.md:1039 | O261-E-F1C4-LEN-VIVOS | — | `app/ponto/supra_juiz.py` | — | Sim | SEM-COMMIT |
| BACKLOG.md:1067 | F1C4-3-NONE-COBRA | `4f771457` | `app/chamados/juizes.py` | Sim | Sim | OK |
| BACKLOG.md:1079 | BUG-ENC-CELULAS-FORMA | `7825fec5b`, `a2cd7981d` | `app/ponto/turnos.py` | Sim, `7825fec5b` | Sim | OK |
| BACKLOG.md:1089 | F1C4-3-EMISSORES | `3885d5f8` | `app/chamados/services/fabrica_da_celula.py`, `app/chamados/services/materializacao.py`, `app/ponto/services/cluster_espurio.py`, `app/ponto/management/commands/detectar_intervalo_ausente.py` | Nenhum | Sim | FALSO |
| BACKLOG.md:1092 | ISENTO-H10 | `c9f16a60`, `1222ab98`, `e8d4f4f3` | `app/ponto/services/cartorio.py`, `app/docs/ADR/0003-celula-tres-naturezas.md` | Sim, ambos em `1222ab98` | Sim | OK |
| BACKLOG.md:1098 | DEPLOY-[nome]-ELO-DA-CORRENTE | `e1c08457`, `af710af2`, `c0aa9993` | `bin/deploy.sh` | Sim, `af710af2` | Sim | OK |
| BACKLOG.md:1108 | CLAUDE-MD-ENXUTO | `9ce5181d` | `CLAUDE.md`, `app/docs/LAPIDES.md`, `app/docs/PISTA.md` | Sim | Sim | OK |
| BACKLOG.md:1175 | O261-VETO-NA-PORTA | `7a8e4604`, `cdc7d8e2` | `app/core/juizes.py`, `app/docs/MAPA.md` | Sim, `cdc7d8e2` | Sim | OK |
| BACKLOG.md:1178 | CALENDARIO-HOJE-NAO-E-FALTA | `8c23399a` | `app/colaboradores/services/calendario.py` | Sim | Sim | OK |
| BACKLOG.md:1187 | SUITE-POR-IMPACTO | `12f5a285b`, `c8fe9d3646`, `2d91d5905`, `08928f59b` | `bin/suite.sh` | Sim, `12f5a285b`, `2d91d5905`, `08928f59b` | Sim | OK |
| BACKLOG.md:1196 | ESPERA-SEM-TURNO | `bdcad619` | `bin/hook_stop_fila1.py` | Sim | Sim | OK |
| BACKLOG.md:1223 | JUSTIFICATIVA-ENCERRA-ORIGEM | `77eb28ce` | — | — | — | SEM-ARQUIVO-PROMETIDO |
| BACKLOG.md:1224 | COL129-DONO-PELO-JUIZ | `98dea532` | — | — | — | SEM-ARQUIVO-PROMETIDO |
| BACKLOG.md:1225 | EXPIRACAO-DA-ABERTA-COPIA-ANTIGA | `20fc5accd`, `4e50c7e5`† | `app/ponto/selecao_periodo.py` | Sim, `20fc5accd` | Sim | OK |
| BACKLOG.md:1226 | JUIZ-PERGUNTA-VIVA-MUDA-SEM-FATO | `f3dfe90b`, `2db04de4` | — | — | — | SEM-ARQUIVO-PROMETIDO |
| BACKLOG.md:1233 | BO-INSS-NUNCA-BATEU | `09955e50` | `app/ponto/services/cartorio.py` | Sim | Sim | OK |
| BACKLOG.md:1237 | BO-INSS-LEITORES-QUE-NAO-MIGRARAM | `9e0ce0f6` | `app/escala/services/leitor_celula.py` | Sim | Sim | OK |
| BACKLOG.md:1238 | LOG-BEST-EFFORT-EM-DOBRO | `b139562e`, `a86d0e1d` | `app/config/settings/base.py` | Não | Sim | FALSO |
| BACKLOG.md:1239 | SEM-CELULA-NA-JANELA-INTEIRA | `a391c6e4` | — | — | — | SEM-ARQUIVO-PROMETIDO |
| BACKLOG.md:1240 | VIGIA-NAO-VE-350-DOS-369-DIAS-CALADOS | `d7ca74da` | — | — | — | SEM-ARQUIVO-PROMETIDO |
| BACKLOG.md:1241 | BO-ATESTADO-ANDROID-ERRO-AO-ENVIAR | — | — | — | — | SEM-ARQUIVO-PROMETIDO |
| BACKLOG.md:1242 | RETRATO-PARADO-2010 | `3cdd49a7`, `8959d592` | `app/ponto/management/commands/detectar_cluster_espurio.py`, `app/config/crons.py`, `eval/golden.py` | Só `crons.py` | Sim | FALSO |
| BACKLOG.md:1243 | SAIDA-VALIDA-VIRA-ORFA | `3bcabf1c`, `02d65a44` | `app/escala/utils.py`, `app/chamados/detector_anomalias.py` | Só `utils.py`, em `3bcabf1c` | Sim | FALSO |
| BACKLOG.md:1244 | REABRIR-NAO-DESTROI | `0204513c` | `app/chamados/services/disputa_emissao.py` | Sim | Sim | OK |
| BACKLOG.md:1247 | PARADO-CITADO-E-PROSA-QUE-EXPLICA | `e900c2a0`, `246c3988`, `85962605`, `16c0e012` | `app/core/placar_tickets.py` | Não | Sim | FALSO |
| BACKLOG.md:1250 | O256 | — | `app/templates/core/_barra_gestao.html`, `app/templates/core/_filtro_universal.html`, `app/templates/core/_drawer_generico.html`, `eval/golden.py` | — | Sim | SEM-COMMIT |
| BACKLOG.md:1284 | O-JANELA-HE | `843f74e8` | — | — | — | SEM-ARQUIVO-PROMETIDO |
| BACKLOG.md:1289 | GRUPO-D-DIA-ACUSA-SEM-FIO | `a391c6e4` | — | — | — | SEM-ARQUIVO-PROMETIDO |
| BACKLOG.md:1298 | BUG-APP-SESSAO-401 | — | — | — | — | SEM-ARQUIVO-PROMETIDO |
| BACKLOG.md:1305 | O-JANELA-HE Gestao de HE (LISTAGEM) | `6f77788a`, `882c2dbd` | `app/ponto/views.py`, `app/templates/ponto/gestao_he.html` | Sim, `6f77788a` | Sim | OK |
| BACKLOG.md:1307 | GESTAO-HE-FORMA | `04c027ed` | `app/templates/ponto/gestao_he.html` | Não | Sim | FALSO |
| BACKLOG.md:1308 | O-JANELA-HE parte B2 (AUTORIZAR) | `95389e29`, `843f74e8` | — | — | — | SEM-ARQUIVO-PROMETIDO |
| BACKLOG.md:1320 | O145 | `32782d0d` | `app/ponto/janela_he.py` | Sim | Sim | OK |
| BACKLOG.md:1321 | O146 | `cfd4ff83`, `ce212bb8` | `app/escala/models.py` | Sim, `cfd4ff83` | Sim | OK |
| BACKLOG.md:1364 | O232 | — | `app/ponto/tests/test_bateria_lavratura.py` | — | Sim | SEM-COMMIT |
| BACKLOG.md:1365 | O219 | `374b7712` | `app/ponto/services/cartorio.py` | Não | Sim | FALSO |
| BACKLOG.md:1366 | O223 | — | `app/core/configuracao_efeito.py` | — | Sim | SEM-COMMIT |
| BACKLOG.md:1369 | O228 | `b4d938aa`, `7cb0efbb`, `31fce87c` | `app/ponto/turnos.py` | Sim, `31fce87c` | Sim | OK |
| BACKLOG.md:1381 | O222 | — | `app/ponto/services/cartorio.py`, `app/ponto/management/commands/processar_cartorio.py` | — | Sim | SEM-COMMIT |
| BACKLOG.md:1382 | O218 | `672f88e1`, `a364847b` | `app/ponto/services/cartorio.py` | Não | Sim | FALSO |
| BACKLOG.md:1391 | O130 | `d1689254` | `app/ponto/services/dia_decidido.py` | Não | Sim | FALSO |
| BACKLOG.md:1394 | O119 | `801253ed` | `app/ponto/motor_calculo_v2.py`, `app/ponto/tests/test_o119_intra_de_todas_as_pausas.py` | Sim | Sim | OK |
| BACKLOG.md:1399 | O124 | `4088657e` | `app/ponto/services/alertas_ausencia.py`, `app/relatorios/views.py`, `app/ponto/views.py` | Sim | Sim | OK |
| BACKLOG.md:1401 | O118 | `96beb803` | — | — | — | SEM-ARQUIVO-PROMETIDO |
| BACKLOG.md:1403 | O116 | `abea49b1` | `app/ponto/services/dia_pago.py` | Sim | Sim | OK |
| BACKLOG.md:1404 | O115 | `69f42550` | `app/ponto/tests/test_s5b_split_noturno_tem_um_dono.py` | Não | Sim | FALSO |
| BACKLOG.md:1405 | O114 | `a2e903e1` | `app/ponto/management/commands/gerar_celulas.py`, `app/templates/escala/_wizard_preview.html`, `app/templates/escala/tipos_lista.html` | Faltou `tipos_lista.html` | Sim | FALSO |
| BACKLOG.md:1419 | O100 | — | `CLAUDE.md`, `app/folha/export.py`, `app/folha/haiku_export.py` | — | Sim | SEM-COMMIT |
| BACKLOG.md:1420 | O99 | — | — | — | — | SEM-ARQUIVO-PROMETIDO |
| BACKLOG.md:1426 | O5 | — | `deck.py`, `deck.html` | — | Ambos ausentes na cópia | SEM-COMMIT | [nao verificado]
| BACKLOG.md:1440 | L-084-VENCE-O-T8 | — | `app/ponto/motor_calculo_v2.py`, `app/ponto/tests/test_l084_vence_o_t8.py` | — | Sim | SEM-COMMIT |
| BACKLOG.md:1441 | DOIS-JUIZES-DA-ENTRADA-LONGE | — | — | — | — | SEM-ARQUIVO-PROMETIDO |
| BACKLOG.md:1442 | PONTUALIDADE-EM-TURNO-ABERTO | — | `app/ponto/motor_calculo_v2.py` | — | Sim | SEM-COMMIT |
| BACKLOG.md:1451 | UI-RESPOSTA-DIZ-O-QUE-E | `432058dd` | `app/templates/chamados/partials/_pergunta_card.html`, `app/templates/chamados/partials/modal_fio.html`, `app/templates/chamados/detalhe_local.html`, `app/chamados/services/validacao.py` | Sim | Sim | OK |
| BACKLOG.md:1454 | FILA-DA-NOITE | — | — | — | — | SEM-ARQUIVO-PROMETIDO |
| BACKLOG.md:1461 | O14 | `099fa332` | `app/api/views.py` | Sim | Sim | OK |
| BACKLOG.md:1485 | O36 | — | `bin/fabricante.sh`, `bin/selo_espera_por_processo.sh`, `bin/tests/test_selo_espera_processo_morde.sh` | — | Sim | SEM-COMMIT |
| BACKLOG.md:1493 | O44 | — | `app/chamados/services/cobrar_dia.py`, `app/ponto/services/cartorio.py` | — | Sim | SEM-COMMIT |
| BACKLOG.md:1497 | O48 | `00e4593a` | `bin/simular_folha.sh`, `app/folha/export.py`, `app/ponto/services/fechamento.py`, `app/colaboradores/services/detalhe.py`, `app/inteligencia/resumo.py` | Só `export.py` | Sim | FALSO |
| BACKLOG.md:1571 | O135 | `fb1c78ac` | `app/core/contratos_estruturais.py`, `app/core/placar_estrutural.py` | Nenhum | Sim | FALSO |
| BACKLOG.md:1576 | O139 | — | `app/config/crons.py` | — | Sim | SEM-COMMIT |
| BACKLOG.md:1579 | DOSSIES-DAS-CELULAS | `4ecf7a39` | — | — | — | SEM-ARQUIVO-PROMETIDO |
| BACKLOG.md:1585 | O148 | — | `app/escala/folgas.py`, `app/docs/LEIS.md` | — | Sim | SEM-COMMIT |
| BACKLOG.md:1623 | O185 | `e49a8289` | `bin/janela_auth.sh`, `bin/deploy.sh` | Nenhum | `deploy.sh` presente, `janela_auth.sh` ausente na cópia | FALSO |
| BACKLOG.md:1629 | O191 | `fdd6f42c`, `20261005`† | `app/ponto/supra_juiz.py` | Não | Sim | FALSO |
| BACKLOG.md:1637 | O199 | — | — | — | — | SEM-ARQUIVO-PROMETIDO |
| BACKLOG.md:1638 | O200 | `6c53bc46` | `app/colaboradores/views.py`, `app/ponto/services/geofence.py`, `app/api/views_core.py`, `app/api/views.py`, `app/ponto/views.py`, `app/colaboradores/services/situacional.py`, `app/colaboradores/painel_cell.py`, `app/ponto/management/commands/reconciliar_vinculo.py`, `app/ponto/management/commands/reconciliar_geofence.py`, `app/colaboradores/services/geofence_raios.py` | Sim | Sim | OK |
| BACKLOG.md:1642 | O204 | `1791071932000`†, `1791158355000`†, `d2cf6606` | `app/api/views_core.py`, `app/api/views.py`, `app/api/hora_do_aparelho.py` | Sim, `d2cf6606` | Sim | OK |
| BACKLOG.md:1644 | O206 | `c849f340` | `app/templates/chamados/partials/modal_fio.html`, `app/templates/chamados/partials/_lista_chamados.html`, `app/templates/chamados/partials/_js_cobranca.html` | Nenhum | Sim | FALSO |
| BACKLOG.md:1645 | O207 | `353818c5`, `4831eb93` | `app/colaboradores/views_fase.py` | Sim, nos dois | Sim | OK |
| BACKLOG.md:1651 | O216 | `8fce4967` | — | — | — | SEM-ARQUIVO-PROMETIDO |
| BACKLOG.md:1654 | O231 | — | `app/ponto/management/commands/fechar_cobranca_com_lastro.py` | — | Sim | SEM-COMMIT |
| BACKLOG.md:1668 | O253 | `f2659343` | `app/templates/folha/retrato_folha.html`, `app/folha/retrato_folha.py`, `app/templates/core/_led.html`, `app/folha/views_retrato.py` | Sim | Sim | OK |
| BACKLOG.md:1671 | O258 | `f1249fa8` | `app/config/crons.py`, `app/ponto/turnos.py`, `app/ponto/supra_juiz.py` | Faltou `supra_juiz.

[truncado em 20000 de 24364 caracteres]

## 07/12 09:34 · sessao c5c7ff406167 · PAR-PELO-TURNO · construtor · origem=Code

**Vermelho. A Gestão de HE recebeu o sinal de conferência dos pares C9. O bloqueio de HE automática segue pendente.** Na base `2e3ccd605`, as linhas 1935–1947 tratam de intrajornada. A dobra e a soma de excedentes ficam fora do trecho autorizado. [r.md](/home/ronald/wt-codex-par-pelo-turno-222914/app/r.md:1) · [motor_calculo_v2.py:1935](/home/ronald/wt-codex-par-pelo-turno-222914/app/ponto/motor_calculo_v2.py:1935)

- **Quatro feriados C9.** A tela lê os pares da lavra existente. O ensaio financeiro da base ficou RED com 492 min em cada uma das três rubricas de HE 100, por par, contra zero esperado. O anexo registrou 432 min por rubrica na revisão da sonda. [gestao_he.html:41](/home/ronald/wt-codex-par-pelo-turno-222914/app/templates/ponto/gestao_he.html:41) · [r.md:15](/home/ronald/wt-codex-par-pelo-turno-222914/app/r.md:15)
- **col988.** A sonda sintética confirmou que feriado só em 30/10 não dispara a dobra do turno de 29/10 e que o excedente comum pode gerar HE 100. A origem dos +620,81 min e +23,51 min, a folga e o feriado civil de 30/10 ficam [nao verificado]. [r.md:20](/home/ronald/wt-codex-par-pelo-turno-222914/app/r.md:20)
- **col572 e competência 12.** A causa dos −174,9 min e o dono L-099 de col572 ficam [nao verificado]. Em dezembro, o anexo mostra col450 passando a aberto e col788 trocando a saída. O ramo do pareador que tomou essas decisões fica [nao verificado]. [r.md:14](/home/ronald/wt-codex-par-pelo-turno-222914/app/r.md:14) · [r.md:16](/home/ronald/wt-codex-par-pelo-turno-222914/app/r.md:16)

O teste da Gestão falhou com zero pares, passou com quatro e voltou a falhar quando o mutante trocou o retorno de `conferencias_c9` por `[]`. Rodei a view em memória com dublês nas fronteiras de Django. Renderização, suíte e certificação pelo Code e pelo opus ficam [nao verificado]. [test_gestao_he_c9.py:39](/home/ronald/wt-codex-par-pelo-turno-222914/app/ponto/tests/test_gestao_he_c9.py:39) · [r.md:24](/home/ronald/wt-codex-par-pelo-turno-222914/app/r.md:24) [nao verificado]

## 07/12 09:31 · sessao 5066f8aea9cd · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

Recompus c1–c3 na cópia. O motor lê `intervalo_indenizavel` pelo vínculo do dia, aplica a pausa contratual à jornada líquida e usa as pausas batidas no adicional noturno do par. O desconto respeita o recorte da base da HE do RAMO2-B, a herança e a virada de vínculo. [motor_calculo_v2.py:2081](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-092125/app/ponto/motor_calculo_v2.py:2081) · [r.md:5](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-092125/app/r.md:5)

Os mutantes descritos removem o ramo pré-assinalado para B1 e O280, apagam a leitura da flag para B2 e o selo estrutural, forçam a pausa do template no dia sem cadastro, passam o carimbo contratual ao cálculo do noturno ou descontam a pausa inteira da base da HE. O relatório traz o motivo de cada RED e a linha `LEI-AKITA`. [r.md:23](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-092125/app/r.md:23)

A catraca passou em **43 testes em memória**. O selo estrutural e o RED da cauda passaram com a cura e falharam na base e com seus mutantes. A suíte Django e os oito casos O280 em integração ficam **[nao verificado]** porque o ambiente não carrega `django.core`. A certificação fica com o Code e o Opus verificador. [r.md:41](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-092125/app/r.md:41) · [manage.py:11](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-092125/app/manage.py:11) [nao verificado]

## 07/12 09:29 · sessao ae9154b02a39 · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

**Vermelho, 2 bloqueios de regra.** O `r.md` registra causa, cura e veredito para os 21 casos. Os dois testes do fio em disputa fechada continuam bloqueados pelo conflito entre o aval FIO-EXPORTADA-X-O44 e o veto K6 vigente. [Relatório](/home/ronald/wt-codex-dia-da-batida-juiz-unico-185631/app/r.md:1) · [Veto K6](/home/ronald/wt-codex-dia-da-batida-juiz-unico-185631/app/chamados/services/validacao.py:805) [nao verificado]

**71 testes sem banco passaram.** Os mutantes falharam por restaurar a chamada sem `exc`, apagar o registro da falha da nota ou voltar a consultar o turno quando a janela S148 está vazia. A suíte ORM parou no import de `django.core`. Os tetos de 32 e 26 consultas e o Ruff ficam [nao verificado]. [Execuções e RED-CERTO](/home/ronald/wt-codex-dia-da-batida-juiz-unico-185631/app/r.md:41) [nao verificado]

**Resolver F1-a.** A obra passou a consultar K6 nesse caminho e expôs um dublê incompleto no recorte. A sonda em memória reproduziu o `ImportError` ao retirar a correção. A execução isolada completa parou antes da renderização por falta de `django.template`. [Diagnóstico](/home/ronald/wt-codex-dia-da-batida-juiz-unico-185631/app/r.md:35) [nao verificado]

## 07/12 09:26 · sessao df3e16a963a1 · INVENTARIO-PELA-REGRA · leitura · origem=Code

RESUMO: bloqueia 75 | proximo: obter os stats integrais e conferir os SHAs de pouso pendentes | onde: app/docs/BACKLOG.md:917

**O inventário não fecha nas quatro classes com o material disponível.** A busca literal por `POUSADO`, `POUSADA` ou `NO AR` na cópia retornou 305 linhas. Dessas, 235 têm pelo menos um token hexadecimal de 8 a 40 caracteres, num total de 344 tokens distintos. Os blocos colados cobrem 236 desses tokens. Os 108 restantes e o histórico Git da cópia ficaram [nao verificado]. app/docs/BACKLOG.md:18, app/docs/BACKLOG.md:3251

A tabela compara o arquivo que a linha atribui à fatia pousada com o stat do SHA associado. Quando a linha nomeia uma função, usei o arquivo que a define ou o leitor que a linha manda alterar. Referências a dependências, versões de teste e pousos de outras obras ficaram fora dessa comparação. Entrego o conteúdo no chat, conforme a restrição de somente leitura. app/docs/BACKLOG.md:913, app/docs/BACKLOG.md:1089, app/docs/BACKLOG.md:2850

| obra | linha BACKLOG | merge | arquivo prometido | presente? | classe |
|---|---|---|---|---|---|
| LEI-DESLIGADO-NAO-TRAVA | app/docs/BACKLOG.md:737 | `9e2c54017` | `app/folha/fora_da_folha.py`, `app/folha/export.py` | Sim | PRESENTE |
| SITUACAO-LEITOR-CRU | app/docs/BACKLOG.md:744 | `c06ed46c7` | `app/colaboradores/services/desligamento.py` | Sim | PRESENTE |
| SELOS-CANON-I1 | app/docs/BACKLOG.md:809 | `8f0982990` | `bin/tests/test_censo_antes_da_vaga.sh` | Sim | PRESENTE |
| O-OUTBOX | app/docs/BACKLOG.md:814 | `e0bb9cf8` | `app/config/crons.py`, `app/chamados/management/commands/consumir_eventos_celula.py` | Sim | PRESENTE |
| E4D-CONTRATO-ROTA-B | app/docs/BACKLOG.md:836 | `bd8973793` | — | — | SEM-PROMESSA |
| SMOKE-CHROMIUM-ENCERRA-0 | app/docs/BACKLOG.md:848 | `557110fab` | `app/core/tests/smoke_feriado_chromium.js` | Sim | PRESENTE |
| AUSENCIA-EFEITO-PELO-ESTADO | app/docs/BACKLOG.md:852 | `44e0be955` | `app/ponto/views.py`, `app/templates/ponto/ausencias.html` | Sim | PRESENTE |
| UI-VINCULO-MOSTRA-O-CALENDARIO | app/docs/BACKLOG.md:865 | `7849ee7d2` | `app/templates/colaboradores/partials/painel_vinculo.html`, `app/colaboradores/views.py` | Sim | PRESENTE |
| TERMOMETRO-GRAVA-SEM-TRILHA | app/docs/BACKLOG.md:872 | `96c5225c` | `app/colaboradores/services/vinculo.py`, `app/escala/regua_defesa.py` | Sim | PRESENTE |
| N1-PERGUNTAS-DO-APP | app/docs/BACKLOG.md:903 | `4892a6ab` | `app/chamados/services/pergunta_no_app.py`, `app/chamados/juizes.py`, `app/colaboradores/services/ficha.py` | Sim | PRESENTE |
| LAVRAR-HE-PENDENTE-ESCALA | app/docs/BACKLOG.md:904 | `18e1afc4` | `app/ponto/services/fechamento.py` (`apurar_por_fatia`) | Sim | PRESENTE |
| TRILHA-DO-VINCULO-MENTE | app/docs/BACKLOG.md:909 | `5e9a0a51` | `app/colaboradores/services/vinculo.py`, `app/colaboradores/views.py` | Sim | PRESENTE |
| REGISTRADO-INSTRUMENTO | app/docs/BACKLOG.md:912 | `a8730557` | `app/core/tests/test_registrado_nao_e_pendencia.py` | Não | FALSO |
| PENDENCIA-SEM-JUIZ-3, sítios 2 e 3 | app/docs/BACKLOG.md:913 | `511b6cad` | `app/chamados/views.py`, `app/escala/services/furos_diarios.py` | Sim | PRESENTE |
| COBERTURA-PARCIAL-UM-JUIZ | app/docs/BACKLOG.md:917 | `b264acbb` no relato de deploy, `fb813587` na linha | `app/ponto/supra_juiz.py`, `app/escala/utils.py` | [nao verificado] no SHA de deploy | [nao verificado] |
| FIO-LE-O-JUIZ | app/docs/BACKLOG.md:925 | `7c9e4c27` | `app/chamados/services/disputa_emissao.py`, `app/chamados/services/fio.py` | Sim | PRESENTE |
| O245-CAMADA-COBERTURA | app/docs/BACKLOG.md:926 | `9d0cd974` | `app/docs/MAPA.md` | Sim | PRESENTE |
| SELO-FECHAR3-INSTAVEL | app/docs/BACKLOG.md:927 | `368067ac` | `app/chamados/tests/test_fechar3_retorno_do_gate.py` | Sim | PRESENTE |
| CXR-TELA-LE-O-MOTOR | app/docs/BACKLOG.md:930 | `94d41ea5` | `app/escala/services/cadastro_realidade.py` | Sim | PRESENTE |
| CODEX-ESTADO-NO-RELATO | app/docs/BACKLOG.md:942 | `0161967a` | `bin/relato.sh` | Sim | PRESENTE |
| CALENDARIO-HOJE-MINIMO | app/docs/BACKLOG.md:952 | `8c23399a` | `app/colaboradores/services/calendario.py` | Sim | PRESENTE |
| E4-7-LOTE-D4 | app/docs/BACKLOG.md:965 | `b0c77771` | `app/ponto/status_dia.py` | [nao verificado] | [nao verificado] |
| E4-6-SAIDA-II | app/docs/BACKLOG.md:975 | `fb84b97d` | `app/escala/views.py` (`minha_escala`) | Sim | PRESENTE |
| E4-7-SAIDA-III | app/docs/BACKLOG.md:979 | `b0c77771` | Leitor do painel operacional e medidor | [nao verificado] | [nao verificado] |
| E4-8-SAIDA-I | app/docs/BACKLOG.md:985 | `115196f4` | `app/relatorios/furos.py` | Sim | PRESENTE |
| E4CAL-L1-POUSO-0411 | app/docs/BACKLOG.md:1011 | `c960973b` | — | — | SEM-PROMESSA |
| O261-E-CELULA-20-UM-DONO, F2 | app/docs/BACKLOG.md:1026 | `a8709a53` | — | — | SEM-PROMESSA |
| F1C4-3-NONE-COBRA | app/docs/BACKLOG.md:1067 | `4f771457` | `app/chamados/juizes.py` | Sim | PRESENTE |
| BUG-ENC-CELULAS-FORMA | app/docs/BACKLOG.md:1079 | `7825fec5b` | `app/ponto/turnos.py` (`dias_encerrados`) | Sim | PRESENTE |
| F1C4-3-EMISSORES | app/docs/BACKLOG.md:1089 | `836c57b7` | `fabrica_da_celula.py`, `materializacao.py`, `cluster_espurio.py`, `detectar_intervalo_ausente.py` | [nao verificado] | [nao verificado] |
| DEPLOY-[nome]-ELO-DA-CORRENTE | app/docs/BACKLOG.md:1098 | `af710af2` | `bin/deploy.sh` | Sim | PRESENTE |
| CLAUDE-MD-ENXUTO | app/docs/BACKLOG.md:1108 | `9ce5181d` | `CLAUDE.md`, `app/docs/LAPIDES.md`, `app/docs/PISTA.md` | Sim | PRESENTE |
| O261-VETO-NA-PORTA, pouso A | app/docs/BACKLOG.md:1175 | `cdc7d8e2` | `app/core/juizes.py`, `app/chamados/models.py` | Sim | PRESENTE |
| CALENDARIO-HOJE-NAO-E-FALTA | app/docs/BACKLOG.md:1178 | `8c23399a` | `app/colaboradores/services/calendario.py`, `app/ponto/turnos.py` | Sim | PRESENTE |
| ESPERA-SEM-TURNO | app/docs/BACKLOG.md:1196 | `bdcad619` | `bin/hook_stop_fila1.py` | Sim | PRESENTE |
| JUSTIFICATIVA-ENCERRA-ORIGEM | app/docs/BACKLOG.md:1223 | `77eb28ce` | `app/ponto/services/justificativa.py`, porta de aprovação | Sim | PRESENTE |
| COL129-DONO-PELO-JUIZ | app/docs/BACKLOG.md:1224 | `98dea532` | `app/ponto/management/commands/e6_oraculo.py` (`dono_da_divergencia`) | Sim | PRESENTE |
| EXPIRACAO-DA-ABERTA-COPIA-ANTIGA | app/docs/BACKLOG.md:1225 | `20fc5accd` | `app/ponto/selecao_periodo.py`, `app/ponto/turnos.py` | Sim | PRESENTE |
| JUIZ-PERGUNTA-VIVA-MUDA-SEM-FATO | app/docs/BACKLOG.md:1226 | `2db04de4` | `app/chamados/services/validacao.py`, carimbo e devolução | Sim | PRESENTE |
| BO-INSS-NUNCA-BATEU | app/docs/BACKLOG.md:1233 | `09955e50` | `app/ponto/services/cartorio.py` | Sim | PRESENTE |
| BO-INSS-LEITORES-QUE-NAO-MIGRARAM | app/docs/BACKLOG.md:1237 | `9e0ce0f6` | `app/escala/services/leitor_celula.py` (`grade_da_celula`) | Sim | PRESENTE |
| LOG-BEST-EFFORT-EM-DOBRO | app/docs/BACKLOG.md:1238 | `a86d0e1d` | `app/config/settings/base.py` | Não | FALSO |
| VIGIA-NAO-VE-350-DOS-369-DIAS-CALADOS | app/docs/BACKLOG.md:1240 | `d7ca74da` | `app/folha/management/commands/vigiar_retido_calado.py` | Sim | PRESENTE |
| RETRATO-PARADO-2010 | app/docs/BACKLOG.md:1242 | `3cdd49a7` | `app/config/crons.py` | Sim | PRESENTE |
| SAIDA-VALIDA-VIRA-ORFA | app/docs/BACKLOG.md:1243 | `3bcabf1c` | `app/escala/utils.py` (`_match_marcos`) | Sim | PRESENTE |
| REABRIR-NAO-DESTROI | app/docs/BACKLOG.md:1244 | `0204513c` | `app/chamados/services/disputa_emissao.py` | Sim | PRESENTE |
| O-JANELA-HE, listagem na raia | app/docs/BACKLOG.md:1305 | `6f77788a` | `app/ponto/views.py`, `app/templates/ponto/gestao_he.html` | Sim | PRESENTE |
| GESTAO-HE-FORMA | app/docs/BACKLOG.md:1307 | `04c027ed` | `app/templates/ponto/gestao_he.html` | Não | FALSO |
| O-JANELA-HE, B2 | app/docs/BACKLOG.md:1308 | `95389e29`, motor. `843f74e8`, tela | `app/ponto/motor_calculo_v2.py`, `app/templates/ponto/gestao_he.html`, respectivamente | Sim | PRESENTE |
| O145 | app/docs/BACKLOG.md:1320 | `32782d0d` | `app/ponto/janela_he.py` | Sim | PRESENTE |
| O146 | app/docs/BACKLOG.md:1321 | `cfd4ff83` | `app/escala/models.py`, `app/ponto/janela_he.py` | Sim | PRESENTE |
| O228, metade turno | app/docs/BACKLOG.md:1369 | `31fce87c` | `app/ponto/turnos.py` | Sim | PRESENTE |
| O130 | app/docs/BACKLOG.md:1391 | `d1689254` | `app/ponto/services/dia_decidido.py` | Não | FALSO |
| O119 | app/docs/BACKLOG.md:1394 | `801253ed` | `app/ponto/motor_calculo_v2.py` | Sim | PRESENTE |
| O124 | app/docs/BACKLOG.md:1399 | `4088657e` | `app/ponto/services/alertas_ausencia.py`, `app/ponto/views.py`, `app/relatorios/views.py` | Sim | PRESENTE |
| O118 | app/docs/BACKLOG.md:1401 | `96beb803` | `app/escala/utils.py` (`_seq_do_dia`), `app/ponto/services/cartorio.py` | Sim | PRESENTE |
| O116 | app/docs/BACKLOG.md:1403 | `abea49b1` | `app/ponto/services/dia_pago.py` | Sim | PRESENTE |
| O114 | app/docs/BACKLOG.md:1405 | `a2e903e1` | `app/escala/models.py`, `app/ponto/management/commands/gerar_celulas.py` | Sim | PRESENTE |
| UI-RESPOSTA-DIZ-O-QUE-E | app/docs/BACKLOG.md:1451 | `432058dd` | `app/templates/chamados/partials/_pergunta_card.html`, `app/templates/chamados/partials/modal_fio.html`, `app/templates/chamados/detalhe_local.html` | Sim | PRESENTE |
| O14 | app/docs/BACKLOG.md:1461 | `099fa332` | `app/api/views.py`, leitor do juiz | Sim | PRESENTE |
| O48, passo 4 | app/docs/BACKLOG.md:1497 | `00e4593a` | `app/folha/export.py`, `app/folha/management/commands/simular_folha.py` | Sim | PRESENTE |
| O135 | app/docs/BACKLOG.md:1571 | `fb1c78ac` | `app/core/contratos_estruturais.py`, `app/core/placar_estrutural.py` | Não | FALSO |
| O191 | app/docs/BACKLOG.md:1629 | `fdd6f42c` | `app/ponto/supra_juiz.py`, zero declarado | Não | FALSO |
| O200 | app/docs/BACKLOG.md:1638 | `6c53bc46` | `app/colaboradores/views.py`, `app/ponto/services/geofence.py`, `app/colaboradores/services/geofence_raios.py` | Sim | PRESENTE |
| O204 | app/docs/BACKLOG.md:1642 | `d2cf6606` | `app/api/hora_do_aparelho.py`, `app/api/views.py`, `app/api/views_core.py` | Sim | PRESENTE |
| O207 | app/docs/BACKLOG.md:1645 | `353818c5` | `app/colaboradores/views_fase.py` | Sim | PRESENTE |
| O258, item 1 | app/docs/BACKLOG.md:1671 | `f1249fa8` | `app/ponto/turnos.py`, `app/ponto/services/flip_auto.py`, `app/config/crons.py` | Sim | PRESENTE |
| BUG-LINHA-X-BADGE, parte B | app/docs/BACKLOG.md:1674 | `861100a1` | `app/ponto/services/dia_pago.py`, `app/ponto/services/fechamento.py`, `app/core/regua_cct.py`, `app/folha/porta_export.py` | Sim | PRESENTE |
| BO-ATESTADO-409-MUDO | app/docs/BACKLOG.md:1684 | `665dd97e` | — | — | SEM-PROMESSA |
| TURNO-ABERTO-UM-EMISSOR, B3 | app/docs/BACKLOG.md:1697 | `02d65a44` | `app/ponto/management/commands/reconciliar_fantasmas.py` | Sim | PRESENTE |
| ATA-NAO-DISPENSA-JUSTIFICADA | app/docs/BACKLOG.md:1699 | `44e268a8` | `app/ponto/services/cartorio.py` | Sim | PRESENTE |
| VARREDURA-TRIAGEM, lote prazo 1 | app/docs/BACKLOG.md:1707 | `23146e4e` | — | — | SEM-PROMESSA |
| ESPELHO-FERIADO-DOBRA | app/docs/BACKLOG.md:1715 | `917b8afa` | `app/ponto/services/dia_pago.py`, `app/folha/porta_export.py` | Sim | PRESENTE |
| O263 | app/docs/BACKLOG.md:1731 | `5d157d1f` | `app/ponto/motor_calculo_v2.py`, `app/ponto/calculador/regras.py` | Sim | PRESENTE |
| O272 | app/docs/BACKLOG.md:1741 | `aad64415` | `app/ponto/motor_calculo_v2.py` | Sim | PRESENTE |
| O273, deploy da cura | app/docs/BACKLOG.md:1742 | `d9a32f55` | `app/ponto/portas/he.py`, `app/ponto/services/he_pendente_lavrado.py` | Sim | PRESENTE |
| O284 | app/docs/BACKLOG.md:1754 | `8c545a89` | `app/relatorios/views.py`, `app/relatorios/services.py`, entrada do lote | Sim | PRESENTE |
| O292 | app/docs/BACKLOG.md:1762 | `2613da74` | `app/folha/porta_export.py` | Sim | PRESENTE |
| O307 | app/docs/BACKLOG.md:1777 | `5b37100b` | — | — | SEM-PROMESSA |
| O309 | app/docs/BACKLOG.md:1779 | `dd7beaad`, `6bd163b3` | — | — | SEM-PROMESSA |
| O310, bloco nas abas | app/docs/BACKLOG.md:1780 | `14a34256` | — | — | SEM-PROMESSA |
| O316, parcial | app/docs/BACKLOG.md:1786 | `bed515b7` | — | — | SEM-PROMESSA |
| O310-RAIOX | app/docs/BACKLOG.md:1789 | `3ea519d7` | `app/folha/views_retrato.py`, `app/folha/urls.py`, `app/templates/folha/_retrato_raiox.html` | Sim | PRESENTE |
| REGUA-DO-PERIODO-VEM-DA-ESCALA-DE-HOJE | app/docs/BACKLOG.md:1799 | `0752101f` | `app/ponto/services/fechamento.py`, `app/ponto/services/espelho.py`, `app/relatorios/pdf_espelho.py` | Sim | PRESENTE |
| SEM-CELULA-11-DEVE-TER-CELULA | app/docs/BACKLOG.md:1849 | `a391c6e4` | `app/ponto/portas/celula.py` | Sim | PRESENTE |
| JUIZ-CLASSIFICAR-POSICAO-NAO-POUSOU | app/docs/BACKLOG.md:1854 | `c7147608` | `app/config/crons.py`, `app/ponto/management/commands/reconciliar_geofence.py` | Sim | PRESENTE |
| ITEM-3-TRANCA-SAI-PELA-L111, produto | app/docs/BACKLOG.md:1856 | `a7b8346a` | `app/ponto/services/fechamento.py`, `app/folha/management/commands/pre_fechamento.py` | Sim | PRESENTE |
| PAR-RELAMPAGO-PELO-TURNO | app/docs/BACKLOG.md:1870 | `87b42b45` | `app/ponto/management/commands/detectar_par_relampago.py`, `app/ponto/turnos.py` | Sim | PRESENTE |
| REABRIR-PERGUNTA-A-PREMISSA | app/docs/BACKLOG.md:1871 | `bdfad18f` | `app/chamados/models.py` (`reabrir`) | Sim | PRESENTE |
| FECHADOR-POR-BATIDA-X-ENTRADA-ADIANTADA | app/docs/BACKLOG.md:1873 | `c03d1831` | `app/ponto/management/commands/detectar_ausencias.py`, `app/api/views.py`, `app/api/views_core.py`, `app/ponto/services/lastro.py` | Sim | PRESENTE |
| ADMIN-RESOLVE-FLAP, reabrir | app/docs/BACKLOG.md:1879 | `9705fb1f` | `app/chamados/models.py` (`reabrir`) | Sim | PRESENTE |
| FECHAR-PERGUNTA-A-PREMISSA | app/docs/BACKLOG.md:1883 | `927d8a02` | `app/chamados/models.py` (`reconciliar`) | Sim | PRESENTE |
| CELULA-CONCORDE-NO-MEIO-DO-TURNO | app/docs/BACKLOG.md:1887 | `a6e1a86a` | `app/ponto/services/cartorio.py` (`impressao_insumos`) | Sim | PRESENTE |
| HE100-SEM-PREVISTO-SOZINHA | app/docs/BACKLOG.md:1890 | `46b61163` | — | — | SEM-PROMESSA |
| ABONADO-COM-SAIDA-ANTECIPADA | app/docs/BACKLOG.md:1891 | `3df9c01f` | — | — | SEM-PROMESSA |
| CONTRATO-20-DOIS-EVENTOS, E2 | app/docs/BACKLOG.md:1899 | `38f9fd00` | `app/ponto/portas/celula.py`, `app/chamados/services/feriado_reavaliar.py` | Sim | PRESENTE |
| DIA-DA-BATIDA-JUIZ-UNICO | app/docs/BACKLOG.md:1912 | `0747ffc92` | — | — | SEM-PROMESSA |
| ESMERIL-PENDENTE, instrumento | app/docs/BACKLOG.md:1923 | `01632417` | — | — | SEM-PROMESSA |
| R1-H-TURNO-DE-21H | app/docs/BACKLOG.md:1927 | `aaadf877` | `app/ponto/turnos.py` | Sim | PRESENTE |
| BUG-RETRATO-HE-COMP-ANTERIOR | app/docs/BACKLOG.md:1928 | `a51b5dd4` | `app/ponto/management/commands/lavrar_he_pendente.py` | Sim | PRESENTE |
| FOTO-X-VIVO | app/docs/BACKLOG.md:1929 | `d6e31350`, `5830d894` | — | — | SEM-PROMESSA |
| R1-DONO-LE-A-TELA | app/docs/BACKLOG.md:1932 | `a61ece3b` | `app/ponto/management/commands/e6_oraculo.py` | Sim | PRESENTE |
| R1-B-CXR-DIA | app/docs/BACKLOG.md:1933 | `a61ece3b` | `app/ponto/motor_calculo_v2.py` | Sim | PRESENTE |
| R1-F-ECO-FLUSH-SEM-TETO | app/docs/BACKLOG.md:1935 | `a61ece3b` | `app/ponto/turnos.py` | Sim | PRESENTE |
| TOAST-E-NOME-CALENDARIO, A e B | app/docs/BACKLOG.md:1965 | `ffd97ed8`, `6310e141` | `app/escala/folgas.py`, `app/templates/core/_dialogo.html`, respectivamente | Sim | PRESENTE |
| CODEX-FAZ-TUDO-WRAPPER-2 | app/docs/BACKLOG.md:2020 | `c8fe9d364` | `CLAUDE.md`, `bin/codex_pergunta.sh`, `bin/disjuntor.py` | Sim | PRESENTE |
| PEP-REENTRADA | app/docs/BACKLOG.md:2043 | `fbd10adb`, identificado em app/docs/BACKLOG.md:1969 | `app/chamados/services/disputa_emissao.py`, `app/chamados/services/materializacao.py` | Sim | PRESENTE |
| F-346 | app/docs/BACKLOG.md:2079 | `2d508beb` é a ponta da raia | `app/ferias/services.py` (`remarcar_agendamento`) | [nao verificado] no pouso | [nao verificado] |
| H12H06-SEPARA-E-CRONTAB, A | app/docs/BACKLOG.md:2080 | `ca278fc4` | — | — | SEM-PROMESSA |
| LEI-H12H06-B-A | app/docs/BACKLOG.md:2083 | `858b5d7a` | — | — | SEM-PROMESSA |
| FERIADO-POR-POSTO | app/docs/BACKLOG.md:2092 | `df7cd9d29` | — | — | SEM-PROMESSA |
| A-TELA-DO-DIA-LE-UM-JUIZ | app/docs/BACKLOG.md:2102 | `4bac7b0f9` | — | — | SEM-PROMESSA |
| NOTURNO-A-JANELA-NO-DIA-DO-TURNO | app/docs/BACKLOG.md:2105 | `0d1e5ddf5` | `app/ponto/motor_calculo_v2.py`, `app/ponto/janela_he.py` | Sim | PRESENTE |
| FERIADO-SEM-LIMITE-DO-SUPRIMIDO | app/docs/BACKLOG.md:2117 | `03e430f59` | `app/ponto/motor_calculo_v2.py`, `app/folha/porta_export.py` | Sim | PRESENTE |
| A4-ESPELHO-AUSENCIA-ABERTA | app/docs/BACKLOG.md:2118 | `1fdc76986`; `fe0d48b36` certificou a cópia | Leitores de `Ausencia.esta_aberta` no espelho e no PDF | [nao verificado] | [nao verificado] |
| GUARDA-10-B | app/docs/BACKLOG.md:2133 | `4bac7b0f9` | — | — | SEM-PROMESSA |
| UI-EDITAR-RAIZ | app/docs/BACKLOG.md:2138 | `be0bf6863` | `app/templates/escala/tipos_lista.html` | Sim | PRESENTE |
| RESOLVER-PASSA-NA-FRENTE | app/docs/BACKLOG.md:2142 | `a103bd362` | — | — | SEM-PROMESSA |
| FERIADO-PELA-TELA | app/docs/BACKLOG.md:2148 | `4b6c5cf6e` | — | — | SEM-PROMESSA |
| CODIGO-DOMINIO-VALIDO | app/docs/BACKLOG.md:2154 | SHA publicado [nao verificado]; `9fe5de435` é o merge de main **na cópia** | `classificar_export` e o formulário de cadastro | [nao verificado] | [nao verificado] |
| FIM-DE-SEMANA-JA-OS-6-DO-RETRATO | app/docs/BACKLOG.md:2160 | `a062568df` | — | — | SEM-PROMESSA |
| SIMPLIFICA-V3-2211-1726 | app/docs/BACKLOG.md:2180 | `6f48ecf3b` | `bin/pista_certifica.sh`, `bin/hooks.sh` | Sim | PRESENTE |
| FIO-DUP-BUG31-PAI | app/docs/BACKLOG.md:2223 | `212742e70` | `app/chamados/reconciliador.py` | Sim | PRESENTE |
| C20-JUIZ-3 | app/docs/BACKLOG.md:2230 | `de9fd69b` | `app/ponto/nucleo.py` (`recompute_turnos`), `app/chamados/models.py` (`criar`) | Sim | PRESENTE |
| INTERVALO-PRE-ASSINALADO-CONTRATO | app/docs/BACKLOG.md:2850 | `3d8438278` | `app/ponto/motor_calculo_v2.py` | Não, segundo o enunciado e o RELATO; bloco integral [nao verificado] | FALSO |

Para as divergências de SHA na tabela, o arquivo de relato identifica `fb813587` como HEAD da cópia certificada e `b264acbb` como commit de deploy, `b0c77771` como merge de `a62862d4`, `836c57b7` como merge de `3885d5f8`, e `1fdc76986` como merge da A4. Para F-346, o relato registra a ponta `2d508beb`, a árvore de pouso e a faixa do push. Para CODIGO-DOMINIO-VALIDO, registra `9fe5de435` como merge de main na cópia. O stat do SHA publicado em cada um desses casos ficou [nao verificado]. app/docs/RELATO-ARQUIVO.md:49293, app/docs/RELATO-ARQUIVO.md:49294, app/docs/RELATO-ARQUIVO.md:54772, app/docs/RELATO-ARQUIVO.md:54752, app/docs/RELATO.md:3838, app/docs/RELATO-ARQUIVO.md:55456, app/docs/RELATO-ARQUIVO.md:55465, app/docs/RELATO-ARQUIVO.md:55467, app/docs/RELATO-ARQUIVO.md:57049

### FALSO — prova por obra

- **REGISTRADO-INSTRUMENTO, `a8730557`.** A linha nomeia `app/core/tests/test_registrado_nao_e_pendencia.py` como o tripwire a mudar. O bloco inteiro traz `app/core/tests/test_tripwire_contagem_de_pendencia.py | 473 …` e `1 file changed`. O caminho prometido está ausente. app/docs/BACKLOG.md:912 · `stat_a.txt`, bloco `a8730557`.
- **LOG-BEST-EFFORT-EM-DOBRO, `a86d0e1d`.** A linha põe a cura no `LOGGING` de `app/config/settings/base.py`. O bloco traz `app/config/settings/saas.py | 17 …` e `4 files changed`, sem `base.py`. O `LOGGING` da cópia está em `saas.py`. app/docs/BACKLOG.md:1238, app/config/settings/saas.py:119 · `stat_a.txt`, bloco `a86d0e1d`.
- **GESTAO-HE-FORMA, `04c027ed`.** A linha identifica `app/templates/ponto/gestao_he.html` como a página a refazer e associa o `NO AR` ao SHA. O bloco traz, entre outros, `app/ponto/services/fechamento.py | 16 …`, `app/ponto/services/he_pendente_lavrado.py | 36 …` e `13 files changed`, sem o template. A própria linha registra a volta do expandido para a bancada. app/docs/BACKLOG.md:1307 · `stat_a.txt`, bloco `04c027ed`.
- **O130, `d1689254`.** A linha localiza a palavra a corrigir em `app/ponto/services/dia_decidido.py`. O bloco traz `app/ponto/services/dia_pago.py | 4 …` e `15 files changed`, sem `dia_decidido.py`. app/docs/BACKLOG.md:1391 · `stat_a.txt`, bloco `d1689254`.
- **O135, `fb1c78ac`.** A linha nomei

[truncado em 20000 de 23621 caracteres]

## 07/12 09:25 · sessao 209356fa6a0c · ORACULO-E6-43-DEFEITOS · construtor · origem=Code

G1 e G2 corrigidos na cópia. O teto do pareador lê o DNA da célula e o fecho em fluxo usa o envelope de 26 h quando o dia não declara jornada. O dublê de G2 agora aciona a leitura do espelho. [turnos.py:1506](/home/ronald/wt-codex-oraculo-e6-43-defeitos-190242/app/ponto/turnos.py:1506) · [test_e3_r3_c14_sem_banco.py:212](/home/ronald/wt-codex-oraculo-e6-43-defeitos-190242/app/chamados/tests/test_e3_r3_c14_sem_banco.py:212)

O RED-CERTO reproduziu três falhas em memória. Restaurar o fallback do c6 separou o par de 961 min. Retirar a célula fez falhar os seis casos E6, incluindo o C9 das 06:30 encontrado durante a revisão. Apagar `dono_local_sem_cxr` reproduziu os dois `AttributeError`. No teste integrado, alinhei a coluna fixa da grade a 05:42 para preservar a asserção de sobras. [r.md:6](/home/ronald/wt-codex-oraculo-e6-43-defeitos-190242/app/r.md:6) · [r.md:13](/home/ronald/wt-codex-oraculo-e6-43-defeitos-190242/app/r.md:13) [nao verificado]

Passaram **19 testes de G2** e **54 testes de portão, COL129 puro e E6 com dublês locais**. A pista oficial e os contraexemplos com banco seguem **[nao verificado]**. A entrega ficou em diff pela restrição de `git commit` do brief, com a mensagem preparada no relatório. [r.md:19](/home/ronald/wt-codex-oraculo-e6-43-defeitos-190242/app/r.md:19) · [r.md:24](/home/ronald/wt-codex-oraculo-e6-43-defeitos-190242/app/r.md:24) [nao verificado]

## 07/12 09:24 · sessao c7f9226afefd · ATELA-PERGUNTA-PROPRIA-SEM-PAR · leitura · origem=Code

RESUMO: achado 1 | proximo: isolar o teste de aprovação na obra e no main com timeout e pilha | onde: app/ponto/services/cartorio.py:2368

**1. Último bloco.** Os dois recortes terminam no mesmo ponto **da saída** de `reavaliar_ausencias_lancadas` com `--apply --suspender`. O comando encontrou uma cobrança viva, registrou `silenciou` e imprimiu `APLICADO: 0 chamados reconciliados. {'silenciou': 1}` na última instrução de `handle()`. [app/ponto/management/commands/reavaliar_ausencias_lancadas.py:39](/home/ronald/codex_ws/35506c04c5add29c3cef322816f524986778d589/app/ponto/management/commands/reavaliar_ausencias_lancadas.py:39), [app/ponto/management/commands/reavaliar_ausencias_lancadas.py:57](/home/ronald/codex_ws/35506c04c5add29c3cef322816f524986778d589/app/ponto/management/commands/reavaliar_ausencias_lancadas.py:57)

O primeiro candidato é `PendenteSuspendeCobrancaTest.test_MORDE_aprovar_pela_porta_fecha_por_lastro`. Ele produz esse bloco em `_varrer()` e em seguida chama `decidir()` dentro de `captureOnCommitCallbacks(execute=True)`. Outros métodos da classe usam `_varrer()`, e a suíte roda com quatro processos por padrão. O método exato em execução quando cada corrida parou segue [nao verificado]. [app/chamados/tests/test_s4_pendente_suspende_cobranca.py:46](/home/ronald/codex_ws/35506c04c5add29c3cef322816f524986778d589/app/chamados/tests/test_s4_pendente_suspende_cobranca.py:46), [app/chamados/tests/test_s4_pendente_suspende_cobranca.py:81](/home/ronald/codex_ws/35506c04c5add29c3cef322816f524986778d589/app/chamados/tests/test_s4_pendente_suspende_cobranca.py:81), `bin/suite.sh:191`

**2. Espera possível e relação com o diff.** O silenciamento toma a trava do colaborador dentro da transação do `TestCase`. A aprovação salva a ausência e o signal chama `julgar_celula`. Com a trava do colaborador registrada e a da empresa ausente, `julgar_celula` agenda **a si própria** em `on_commit`, antes mesmo de consultar se a célula existe. Executar o callback sem encerrar a transação mantém a condição e acrescenta outro callback à fila. Na sonda em memória da função da cópia, cinco execuções acrescentaram cinco callbacks e fizeram zero consultas de célula. Ao simular a liberação da trava, a chamada consultou a célula e parou de reagendar. [app/chamados/services/arquivo.py:170](/home/ronald/codex_ws/35506c04c5add29c3cef322816f524986778d589/app/chamados/services/arquivo.py:170), `app/chamados/models.py:511`, `app/chamados/services/trava_do_colaborador.py:39`, `app/ponto/services/ausencia.py:989`, `app/ponto/signals.py:170`, [app/ponto/services/cartorio.py:2368](/home/ronald/codex_ws/35506c04c5add29c3cef322816f524986778d589/app/ponto/services/cartorio.py:2368)

O hunk visível do diff que acrescenta `reler_lote=True` entra por `rejulgar_furos_do_vinculo`, do desfazimento da régua. O caminho deste teste entra por `post_save(Ausencia) → julgar_celula`, e o reagendamento acontece antes de `julgar_colab`. O anexo do diff acaba no meio do hunk de `detectar_ausencias.py`. A presença ou ausência da mudança em `cartorio.py:2368` no diff completo, e a atribuição do travamento a ela, seguem [nao verificado]. `diff_c11.patch` (hunk `@@ -693,7 +693,7`), `app/escala/regua_defesa.py:696`, `app/escala/regua_defesa.py:728`, `app/ponto/management/commands/detectar_ausencias.py:681`, `app/ponto/services/cartorio.py:2371`, `app/ponto/services/cartorio.py:2395`

**3. Prova no main.** No ambiente de CI, a partir de `app/`, rode o mesmo método na obra e no main, com a mesma imagem e o mesmo limite. Timeout com a mesma pilha de reagendamento nos dois confirma que o defeito já existia no main. Se só a obra reproduzir, compare o ramo de `julgar_celula` e seus chamadores entre as duas árvores. O teste Django e a comparação com o main seguem [nao verificado]. `bin/suite.sh:890`, `app/chamados/tests/test_s4_pendente_suspende_cobranca.py:81`, `app/ponto/services/cartorio.py:2368`

```sh
(ulimit -c 0
 timeout -s ABRT -k 10s 180s python -B -u -X faulthandler manage.py test \
   chamados.tests.test_s4_pendente_suspende_cobranca.PendenteSuspendeCobrancaTest.test_MORDE_aprovar_pela_porta_fecha_por_lastro \
   --settings=config.settings.ci --noinput --parallel 1 -v 2)
```

**4. Cura proposta ao construtor**

- Em `julgar_celula`, confirme que existe célula antes de adiar. Releia a célula sob a trava da empresa quando houver trabalho. `app/ponto/services/cartorio.py:2368`, `app/ponto/services/cartorio.py:1063`
- Separe o agendamento da execução pós-commit para que o callback não se reinscreva. Preserve a ordem Empresa → Colaborador. `app/ponto/services/cartorio.py:2368`, `app/folha/export.py:599`
- Execute o teste de aprovação em `TransactionTestCase`, com commit real, preservando as asserções de fechamento, lastro e limpeza do marcador. `app/chamados/tests/test_s4_pendente_suspende_cobranca.py:81`
- Valide também com uma célula existente para exercitar o adiamento e confirmar que a fila termina após o commit. `app/ponto/services/cartorio.py:2371`

## 07/12 09:23 · sessao 4b276745b5de · FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO · construtor · origem=Code

RESUMO: bloqueia 2 | proximo: Code roda C6 e os 12 RED c1 no PostgreSQL e registra o commit na wt | onde: app/ponto/tests/test_folha_online_defasagem.py:38

- **C6.** A c2 adiou a invalidação para o callback pós-commit. Por isso a aprovação ainda via a projeção como fresca. A decisão agora vence o carimbo no próprio ato. O callback revalida a entrega e relavra a competência aberta. [app/ponto/tests/test_lote7_fato_de_ausencia_acorda_projecao.py:376] [app/ponto/services/ausencia.py:1130] [app/ponto/services/fechamento.py:2197] [nao verificado]
- **F5.** A c2 fez `anotar` agendar um terceiro callback ao limpar `retratada_em`. O desfazer humano agora relavra no próprio ato, sob as travas de Empresa e Colaborador e com a guarda de entrega. A restauração C13 segue pela sua própria relavra. [app/ponto/tests/test_juiz_unico_eventos.py:923] [app/ponto/registro_batida.py:323] [app/ponto/registro_batida.py:363] [app/ponto/registro_batida.py:394]

**RED-CERTO.** Os dois testes novos falharam na c2, passaram na cópia corrigida e voltaram a falhar com seus mutantes em memória. No C6, retirar `invalidar_no_ato=True` deixa outubro fresco antes do callback. No F5, retirar `no_atomic_do_ato=True` volta a registrar um callback no desfazer. [app/ponto/tests/test_folha_online_defasagem_c3_sem_banco.py:43] [app/ponto/tests/test_folha_online_defasagem_c3_sem_banco.py:69] [nao verificado]

O recorte local passou **48 testes**, incluindo a F5 original. O dublê original da F5 omite o juiz de entrega e emite um aviso. O teste novo fornece esse dublê e verifica a relavra e a proteção da competência entregue. C6 original e os 12 RED c1 **[nao verificado]** por indisponibilidade de Django/PostgreSQL. [app/ponto/tests/test_juiz_unico_eventos.py:139] [app/ponto/tests/test_folha_online_defasagem_c3_sem_banco.py:69] [app/config/settings_test.py:4] [nao verificado]

O patch ficou na wt. O commit segue pendente pelo veto do cabeçalho ao construtor. [bin/codex_pergunta.sh:894] [nao verificado]

## 07/12 09:22 · sessao d770e6cdd0b7 · ACORDA-FATIA2-0612 · construtor · origem=Code

**Volta c6 descartada pela regra do brief, rc 3.** O `test_colher_rc.sh` retornou rc 0 nos 19 casos, mas o `TMPDIR` que escolhi para a execução fez o selo criar fixtures sob `logs/`, caminho coberto pelo `.gitignore`. O `trap` removeu as fixtures ao sair. [test_colher_rc.sh:6](/home/ronald/wt-codex-acorda-fatia2-0612-145521/bin/tests/test_colher_rc.sh:6) · [.gitignore:53](/home/ronald/wt-codex-acorda-fatia2-0612-145521/.gitignore:53)

Reproduzi as seis falhas na base. A c5 deixava o mtime do `PROXIMO.md` calar a cobrança antes da validação da V6, do teto de 180 s ou do recibo do par. A cura ficou no juiz existente. O único ajuste de expectativa foi em `reserva_orfa_vence`, para a reescrita do `lanca.sh` contar como avanço conforme o laudo c4. O [r.md](/home/ronald/wt-codex-acorda-fatia2-0612-145521/app/r.md:1) detalha a origem e a cura de cada caso. [rc_sem_colher.py:251](/home/ronald/wt-codex-acorda-fatia2-0612-145521/bin/rc_sem_colher.py:251) · [test_colher_rc.sh:371](/home/ronald/wt-codex-acorda-fatia2-0612-145521/bin/tests/test_colher_rc.sh:371)

O teste novo falhou na base porque o plano vencido ainda calava seu gatilho sem V6 nem `LANCADO`. O mutante que volta a contar sempre o mtime em `RC SEM COLHER` reproduziu essa falha. O mutante que desconsidera todo plano armado falhou no controle do RC alheio ao plano. O relatório registra os seis mutantes executados e suas asserções. [test_colher_rc.sh:281](/home/ronald/wt-codex-acorda-fatia2-0612-145521/bin/tests/test_colher_rc.sh:281) · [r.md:28](/home/ronald/wt-codex-acorda-fatia2-0612-145521/app/r.md:28) [nao verificado]

| Selo | Resultado local |
| --- | --- |
| `test_colher_rc.sh` | rc 0, com a ressalva acima. [r.md:41](/home/ronald/wt-codex-acorda-fatia2-0612-145521/app/r.md:41) |
| `test_rc_sem_colher.sh` | rc [nao verificado]. O selo cria repositório de fixture e grava `sitecustomize.py`. [r.md:42](/home/ronald/wt-codex-acorda-fatia2-0612-145521/app/r.md:42) |
| `test_acorda.sh` | rc [nao verificado]. O selo faz `git init` e `git commit` na fixture. [r.md:43](/home/ronald/wt-codex-acorda-fatia2-0612-145521/app/r.md:43) | [nao verificado]
| `test_disjuntor.sh` | rc [nao verificado]. O selo grava `.claude/` e faz commit e merge na fixture. [r.md:44](/home/ronald/wt-codex-acorda-fatia2-0612-145521/app/r.md:44) | [nao verificado]

A cura ficou na wt sem commit, pela vedação expressa do brief. A minuta `LEI-AKITA`, com `padrao=TIPO-SOMA`, está no [r.md:50](/home/ronald/wt-codex-acorda-fatia2-0612-145521/app/r.md:50). [nao verificado]

## 07/12 09:18 · sessao dfc7effb2f0d · - · - · origem=Ronald (tmux)

F5 reproduz sem banco. O comando `PYTHONDONTWRITEBYTECODE=1 python3 -m unittest ponto.tests.test_juiz_unico_eventos.JuizUnicoEventosTest.test_f5_retratar_depois_de_desfazer_com_copia_retratada` falhou na base com `3 != 2`. O módulo completo executou 46 testes e teve também um erro de ambiente ao importar `django.db`. `app/ponto/tests/test_juiz_unico_eventos.py:468`, `app/ponto/tests/test_juiz_unico_eventos.py:923`.

C6 e os 12 REDs c1 usam fixtures Django/PostgreSQL. A classe c1 inteira pode ser selecionada pelo rótulo `ponto.tests.test_folha_online_defasagem.FolhaOnlineDefasagemTest`. A execução PostgreSQL fica pendente. `app/config/settings_test.py:4`, `app/ponto/tests/test_lote7_fato_de_ausencia_acorda_projecao.py:63`, `app/ponto/tests/test_folha_online_defasagem.py:38`.

A primeira linha da resposta final alimenta o arquivo de resposta do wrapper. O wrapper também distingue o commit externo pela porta em voltas encadeadas e a proibição de commit pelo construtor. `bin/codex_pergunta.sh:97`, `bin/codex_pergunta.sh:102`, `bin/codex_pergunta.sh:894`, `bin/codex_pergunta.sh:1078`.

## 07/12 09:18 · sessao 9457ba4cfa02 · - · - · origem=Ronald (tmux)

A regressão C6 começa em `_acordar_projecao`. A c2 moveu a invalidação do ato de ausência para o callback pós-commit. O escalonamento passou pelas asserções que exigem carimbo e contador intactos. A aprovação falhou ao consultar o contador antes da execução do callback. `ponto/services/ausencia.py:192–195,1114–1115`, `ponto/services/fechamento.py:2190–2199,2214–2219`, `ponto/tests/test_lote7_fato_de_ausencia_acorda_projecao.py:362–377`.

A correção proposta invalida uma vez no ato, aplica a guarda existente de competência entregue e mantém a reconstrução pós-commit com nova conferência da guarda. A ordem Empresa → Colaborador deve ser respeitada, inclusive quando o cartório já travou o dono. `ponto/services/fechamento.py:1080–1105,2293–2309`, `ponto/services/cartorio.py:1059–1063`, `ponto/tests/test_folha_online_defasagem.py:205–210,417–421`.

Mutante proposto: retirar a invalidação no ato, preservando a reconstrução pós-commit. A asserção C6 volta a encontrar a projeção carimbada enquanto o callback estiver pendente. `ponto/tests/test_lote7_fato_de_ausencia_acorda_projecao.py:376–377`. Execução e mutante [nao verificado].

## 07/12 09:17 · sessao df2ea697d67d · - · - · origem=Ronald (tmux)

Reproduzi F5 sem banco. A c2 passou a tratar `retratada_em=None` em `anotar` como gatilho automático do mensal. O desfazer humano entrou como terceiro `on_commit`, além das duas retratações efetivas. O mesmo gatilho redundante alcança a restauração C13, que já recalcula no próprio ato. [registro_batida.py:348](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/ponto/registro_batida.py:348) [registro_batida.py:394](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/ponto/registro_batida.py:394) [test_juiz_unico_eventos.py:923](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/ponto/tests/test_juiz_unico_eventos.py:923) [nao verificado]

O desfazer humano pode seguir o precedente de relavra síncrona de ato administrativo. A porta existente já documenta a ordem Empresa → Colaborador → Batida e o RED c1 exige as rubricas gravadas após o desfazer, incluindo o turno que cruza a competência. [fechamento.py:2316](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/ponto/services/fechamento.py:2316) [test_folha_online_defasagem.py:120](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/ponto/tests/test_folha_online_defasagem.py:120)

## 07/12 09:11 · sessao 2288811250e3 · - · - · origem=Ronald (tmux)

ok

## 06/12 23:06 · sessao b98af9d94db7 · PIRAMIDE-DOS-JUIZES · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: cruzar as fichas recuperadas com a lista nominal da c15 | onde: app/docs/RELATO.md:789

As cinco voltas fecham **658 faces `b` nominais**, com **diferença zero** frente aos subtotais dos anexos. Cada coordenada aponta para uma definição distinta na cópia e satisfaz o predicado AST da c4. As tabelas agrupadas já trazem ID, pergunta e juiz para todas essas faces. O bloqueio restante é a lista das **124 fichas da c15**. A abertura informa seu tamanho, mas a composição por ficha e por sítio fica [nao verificado]. `app/core/medida_turno_do_par.py:231`, `app/docs/RELATO.md:672`, `app/docs/RELATO.md:719`, `app/docs/RELATO.md:748`, `app/docs/RELATO.md:766`, `app/docs/RELATO.md:776`, `app/docs/RELATO.md:789`

### Fechamento nominal

Cada definição conta como uma face. As colunas `Sim`, `Não` e `NV` contam as perguntas agrupadas e preservam as marcações dos anexos. A atualização de B48 aparece abaixo. `app/docs/PROMPTS.md:3602`, `app/folha/export.py:95`, `app/ponto/models.py:1282`, `app/ponto/services/triagem_batida.py:390`, `app/chamados/catalogo/natureza.py:36`

| Volta e bloco | Faces nominais / anexo | Diferença | Perguntas `Sim / Não / NV` | Evidência |
|---|---:|---:|---:|---|
| c4 | **34 / 34** | 0 | 24 / 3 / 0 | O mapa `B` da seção 5 vincula as faces às fichas. Os arquivos com subtotal individual somam 24 e os demais somam 10. `app/folha/export.py:23`, `app/ponto/services/dia_pago.py:50`, `app/ponto/janelas.py:48`, `app/ponto/services/credito_parcial.py:15`, `app/ponto/portas/celula.py:1135`, `app/docs/RELATO.md:672` |
| c8 | **20 / 20** | 0 | 11 / 4 / 0 | `folha/` fecha **12 / 12** e `ponto/` fecha **8 / 8**. `app/folha/views.py:105`, `app/folha/views.py:454`, `app/ponto/portas/he.py:110`, `app/ponto/services/fechamento.py:1632`, `app/docs/RELATO.md:719` |
| c10 | **66 / 66** | 0 | 43 / 12 / 4 | As 66 faces das fichas e as 19 `a` e 4 `c` das tabelas recompõem exatamente as 89 coordenadas pendentes da c8. `app/ponto/calculador/periodo.py:370`, `app/ponto/views.py:1795`, `app/docs/RELATO.md:748` |
| c12 | **182 / 182** | 0 | 87 / 5 / 16 | `escala/` fecha **139 / 139** e `core/` fecha **43 / 43**. As coordenadas das fichas coincidem com a coluna `b` do manifesto em ambos os módulos. `app/escala/alimentacao.py:373`, `app/core/busca.py:63`, `app/docs/RELATO.md:766` |
| c13 | **356 / 356** | 0 | 146 / 19 / 34 | Raiz e catálogo **96 / 96**, views e tags **26 / 26**, serviços **195 / 195**, comandos **39 / 39**. As coordenadas das fichas coincidem com a coluna `b` do manifesto nos quatro blocos. `app/chamados/juizes.py:241`, `app/chamados/views.py:37`, `app/chamados/services/abertura.py:19`, `app/chamados/management/commands/arquivar_competencia_encerrada.py:90`, `app/docs/RELATO.md:776` |
| **Total recuperado** | **658 / 658** | **0** | **311 / 43 / 54** | `app/docs/RELATO.md:672`, `app/docs/RELATO.md:719`, `app/docs/RELATO.md:748`, `app/docs/RELATO.md:766`, `app/docs/RELATO.md:776` |

**Para fechar as 1.031 faces `b`, faltam 373 coordenadas no material desta volta.** São **25 do delta c5** (`59 − 34`) e **348 do delta c14** (`1.031 − 683`). Os dois deltas estão fora dos cinco anexos solicitados. Quais dessas coordenadas foram publicadas na c15 fica [nao verificado]. `app/docs/RELATO.md:672`, `app/core/medida_turno_do_par.py:231`, `app/docs/RELATO.md:684`, `app/docs/RELATO.md:776`, `app/docs/RELATO.md:789`

### Dinheiro e leitores conferidos na cópia

**c10 · B48 · Quando a escala fixa gera aviso por horário? · Dinheiro Sim, condicional.** O crivo cria ou reaproveita o chamado `batida_fora_horario`. O aviso fornece tipo e hora ao pedido de anuência. O POST pode reaproveitar o chamado vivo, selecionado por pessoa e módulo, e gravar o motivo. A aprovação pode registrar batida e acionar o mensal. Há **uma chamada direta localizada**, além do consumo do retorno no registro e do formulário de anuência. A execução do ramo e a presença de B48 na c15 ficam [nao verificado]. Com essa revisão, a c10 passa a **44 Sim / 12 Não / 3 NV** e as cinco voltas passam a **312 Sim / 43 Não / 53 NV** por pergunta agrupada. `app/ponto/services/triagem_batida.py:390`, `app/ponto/services/triagem_batida.py:459`, `app/ponto/services/triagem_batida.py:671`, `app/ponto/services/triagem_batida.py:699`, `app/ponto/services/triagem_batida.py:325`, `app/ponto/services/triagem_batida.py:371`, `app/templates/ponto/triagem/fora_horario.html:22`, `app/templates/chamados/partials/modal_fio.html:630`, `app/chamados/views.py:428`, `app/chamados/services/acoes_chamado.py:44`, `app/ponto/registro_batida.py:216`

| Ficha `Sim` | Leitores confirmados no recorte | Recalculam a mesma resposta, LEI-AKITA 2 |
|---|---|---|
| **c4 · NK10** — Quanto atraso sobra após o crédito parcial do próprio dia? `app/ponto/services/credito_parcial.py:91` | **2**. Mensal em `app/ponto/services/fechamento.py:1239` e lavra diária em `app/ponto/services/dia_pago.py:294`. A lavra recebe os mesmos mapas em `app/ponto/services/fechamento.py:1429`. | **1**. A lavra calcula de novo o abatimento diário e o atraso residual em `app/ponto/services/dia_pago.py:294`, `app/ponto/services/dia_pago.py:296`. |
| **c8 · H16** — Qual motivo permite autorizar HE? `app/ponto/portas/he.py:110` | **4**. Porta avulsa e lote em `app/ponto/portas/he.py:203`, `app/ponto/portas/he.py:617`. Os dois formulários aplicam o piso em `app/templates/ponto/gestao_he.html:376`, `app/templates/ponto/gestao_he.html:417`. | **2**. Cada formulário aplica seu próprio literal de comprimento após `trim()`. `app/templates/ponto/gestao_he.html:375`, `app/templates/ponto/gestao_he.html:376`, `app/templates/ponto/gestao_he.html:416`, `app/templates/ponto/gestao_he.html:417`, `app/ponto/portas/he.py:124` |
| **c10 · B39** — Quando e sob que guarda se pode inverter E/S? `app/ponto/services/flip_batida.py:10`, `app/ponto/services/flip_batida.py:29` | **4 chamadas**. View, veredito e comando chamam a porta. A porta delega à face sob trava. `app/ponto/views.py:3458`, `app/ponto/services/veredito_celula.py:484`, `app/ponto/management/commands/flip_automatico.py:69`, `app/ponto/services/flip_batida.py:26` | As quatro chamadas delegam. Outras implementações da mesma guarda ficam [nao verificado]. `app/ponto/services/flip_batida.py:18`, `app/ponto/services/flip_batida.py:34`, `app/ponto/services/flip_batida.py:43` |
| **c12 · ES20** — Quanto de pausa declarada retorna ao teto? `app/escala/utils.py:2338` | **5 chamadas**. `app/ponto/motor_calculo_v2.py:1499`, `app/ponto/calculador/periodo.py:516`, `app/ponto/calculador/alimentacao.py:605`, `app/ponto/services/espelho.py:1194`, `app/folha/porta_export.py:600` | Os cinco sítios leem a duração declarada. O cálculo vizinho do previsto líquido pode descontar múltiplas pausas. A equivalência para esses dias fica [nao verificado]. `app/escala/utils.py:2368`, `app/escala/utils.py:2446`, `app/folha/porta_export.py:365` |
| **c13 · R13** — Qual batida existente ocupa a janela do plantio? `app/chamados/juizes.py:241` | **7 chamadas**. As seis das fichas estão em `app/chamados/juizes.py:909`, `app/chamados/services/materializacao.py:233`, `app/chamados/services/materializacao.py:245`, `app/chamados/services/materializacao.py:1000`, `app/chamados/services/materializacao.py:1004`, `app/chamados/services/carga_pergunta_viva.py:169`. A sétima é diagnóstica, em `app/chamados/management/commands/medir_ramo_slot_celula.py:119`. O mesmo comando registra a função como valor em `app/chamados/management/commands/medir_ramo_slot_celula.py:59`. | As sete chamadas reutilizam a consulta. O plantio consulta universos bruto e apurável para efeitos distintos. Implementações adicionais ficam [nao verificado]. `app/chamados/juizes.py:249`, `app/chamados/services/materializacao.py:998`, `app/chamados/services/materializacao.py:1004` |

**Contadores finais.** O recorte das cinco fichas da tabela tem **22 pares ficha × sítio**, dos quais **3 recalculam** a resposta. B48 tem a cadeia adicional indicada acima. O total combinado de fichas `Sim` (**124 + novas**), leitores, recalculadores e pendências de verificação fica **[nao verificado]**. Os **1.311 pares e 51 sítios recalculadores** são os agregados fornecidos para a c15. Para somar o delta é preciso saber quais fichas e sítios a c15 já contou. Os **53 NV** acima medem a coluna *Dinheiro* das fichas agrupadas. Despachos dinâmicos, campos renomeados e clientes externos seguem [nao verificado] no censo de leitores. `CLAUDE.md:14`, `app/docs/MAPA.md:78`, `app/docs/MAPA.md:79`, `app/docs/MAPA.md:80`, `app/docs/RELATO.md:789`

**HL31 conferido.** Gaveta e CSV leem `_pessoas_da_celula`. A gaveta usa o filtro universal, que inclui praça, posto e escala. O CSV aplica seleção própria por `chip` e igualdade de estado. A diferença nas linhas efetivamente exportadas fica [nao verificado]. `app/holerite/views.py:395`, `app/holerite/views.py:425`, `app/holerite/views.py:432`, `app/holerite/views.py:1075`, `app/holerite/views.py:1077`, `app/core/filtro.py:181`

## 06/12 22:57 · sessao 5f427d66a2e9 · ORACULO-E6-43-DEFEITOS · leitura · origem=Code

RESUMO: achado | proximo: confirmar os marcos da quarta noturna no dado raspado | onde: app/ponto/turnos.py:1437

**(2) Lei falta para decidir se o template pode fornecer o teto de fecho na ORACULO quando faltam marcos no DNA.** O corte de outubro manda usar o “teto do dia”. A regra da célula soberana prevê fallback para **ler marcos**. Nenhum dos dois diz expressamente que esse fallback também pode **vetar o fecho**. A cópia passa o mapa de DNA ao ramo de fecho. O fallback de `_MarcosDeFecho.get` foi relatado na sonda c6 do anexo. `app/docs/PROMPTS.md:1484` `app/docs/PROMPTS.md:1486` `CLAUDE.md:126` `app/ponto/turnos.py:1437` `app/ponto/turnos.py:3114` `r_wt.md`, “Achado no teto sem DNA”

| Candidata | Texto literal e efeito nos casos sem marcos no DNA |
|---|---|
| **Teto também pelo template** | “fora dela o portao usa o teto do dia” + “EC.eh_dia_trabalho e EC.marcos_do_dia LEEM a celula (fallback aritmetico/template).” Se o fallback alimentar o teto, **A6b 840 > 780** e **C9 780 > 732** separam. No A6b, as distâncias aos marcos são **0 e 300 min**. No C9, **240 e 48 min**. Em ambos, só uma ponta passa de 180 min. `app/docs/PROMPTS.md:1486` `CLAUDE.md:130` `app/ponto/turnos.py:1446` `app/ponto/tests/test_o280_bateria_da_lei.py:2328` `app/ponto/tests/test_col129_par_separado_pelo_teto.py:57` |
| **Teto só pelos marcos congelados** | “dia + marcos sao DADO com DNA congelado, irretroativo” + “26 h segue sendo o teto do dia sem jornada declarada”. Se a falta de marcos no DNA deixar o fecho no envelope de **1.560 min**, **A6b 840** e **C9 780** fecham. Com os marcos `21:30–05:42` fornecidos ao fecho, o C9 volta a separar em **780 > 732**. `app/docs/LEIS.md:71` `app/ponto/tests/test_h_portao_teto_do_dia.py:1` `app/ponto/turnos.py:73` `app/ponto/turnos.py:390` `app/ponto/tests/test_col129_par_separado_pelo_teto.py:57` |

- **a) L-084 — não responde porque** seus 180 min medem a distância de **cada ponta** ao marco. O corte de 26/10 estende essa exceção ao fecho quando **as duas** passam de 3 h. O texto da lei cita um marco de template na origem da regra de pontualidade. As lápides registram essa história e o erro do `ou`. O corte `LAUDOS-[nome]-2810` exige um juiz único para o par, sem especificar a origem dos marcos para o teto. `app/docs/LEIS.md:116` `app/docs/PROMPTS.md:1486` `app/docs/LAPIDES.md:193` `app/docs/LAPIDES.md:581` `app/docs/LAPIDES.md:590` `app/docs/CORTES.md:505`
- **b) Célula soberana, L-020 — responde pela fonte dos marcos.** `CelulaDia.dna` é o snapshot congelado e admite nulo. `EC.marcos_do_dia` usa o template se faltar `dna.marcos`. **Não responde pelo veto de fecho porque** esse leitor devolve horários, enquanto o ramo de fecho da cópia recebe o mapa de DNA da janela, que omite dias sem `marcos`. `app/docs/LEIS.md:71` `CLAUDE.md:126` `app/escala/models.py:1708` `app/escala/models.py:1135` `app/escala/utils.py:103` `app/ponto/turnos.py:1437` `app/ponto/turnos.py:3114`
- **c) L-097 emendada em 25/11 e L-032 — não respondem porque** RAMO2 (b) preserva o trabalhado e o noturno após o marco de saída **de um par**, deixando a classificação da HE à L-097. A L-032 rege a pausa cadastrada e seu desconto. Nenhuma escolhe os marcos que podem impedir a formação do par. `app/docs/LEIS.md:115` `app/docs/PROMPTS.md:2928` `app/docs/LEIS.md:80`
- **d) Bateria O280 — não resolve o alcance do teto.** **A6** mede **1.020 min fechados** pelo envelope e cita art. 59 §1 e Súmula 376 II. O **pino A6** cita **O316(3)/O276** para cobrar **aberto, 0 min**, diante de **1.020 > 960**. A **L-099** dá o dono ESTRUTURA. **A6b** cita **HX-TETO-ENVELOPE/O276** e usa **L-117** como regra de conduta. Seus **840 min** são uma caracterização medida. **A9** cita **L-073** para o instante futuro e **L-099** para o dono no contrato da matriz. Seus **900 min** também são uma caracterização medida. `app/ponto/tests/test_o280_bateria_da_lei.py:2253` `app/ponto/tests/test_o280_bateria_da_lei.py:2264` `app/ponto/tests/test_o280_bateria_da_lei.py:2290` `app/ponto/tests/test_o280_bateria_da_lei.py:2322` `app/ponto/tests/test_o280_bateria_da_lei.py:2334` `app/ponto/tests/test_o280_bateria_da_lei.py:528` `app/ponto/tests/test_o280_bateria_da_lei.py:2385`
- **e) C9 — não responde porque** o anexo mostra a quarta **sintética** e a publicação `[]` às 06:00 e `[(780, 732)]` às 06:30. A criação de `CelulaDia` com DNA na fixture E6 está **[nao verificado]**. `test_e6_quatro_regras_do_oraculo.py` não consta da cópia disponível. O teste anterior injeta `21:30–05:42` em `marcos_por_dia`, e o teste de lavra dubla `marcos_dna_periodo`. Ambos exercitam **marcos fornecidos ao pareador**. O DNA da quarta real em PROD está **[nao verificado]**. Portanto, afirmar que o C9 sem DNA é fixture incompleta ou regra está **[nao verificado]**. `r_wt.md`, “Achado no teto sem DNA” `app/ponto/tests/test_col129_par_separado_pelo_teto.py:57` `app/ponto/tests/test_col129_teto_vira_lista.py:33` `app/ponto/tests/test_col129_teto_vira_lista.py:58`

O corte de **28/10** manteve o teto e mandou os **30 pares** à lista. O corte posterior **PAR-PELO-TURNO-V6** responde pela mudança da obra PAR com o texto “teto previsto+4h (turnos.py:66-82/1430) deixa de cortar -> C9 teto_na_lista; 26h segue cortando”. Ele dá destino ao teto nessa obra. A distinção pedida na ORACULO, **fechar A6b e separar C9 com ambos sem marcos no DNA**, segue sem resposta escrita nas fontes lidas. `app/docs/PROMPTS.md:1599` `app/docs/PROMPTS.md:2852` `app/docs/BACKLOG.md:2137` `app/docs/RELATO.md:787`

## 06/12 22:57 · sessao 43c5cec987e0 · ACORDA-FATIA2-0612 · construtor · origem=Code

`PROXIMO.md` e os lançadores da obra voltaram a colher o rc quando escritos mais de 5 s depois dele, conforme o critério da base e o filtro das pastas da cadeia. [bin/rc_sem_colher.py:239](/home/ronald/wt-codex-acorda-fatia2-0612-145521/bin/rc_sem_colher.py:239)

- `test_rc_sem_colher.sh` imprimiu `rc_sem_colher: OK` e saiu com `rc=0`. `test_acorda.sh` passou os 24 casos e saiu com `rc=0`. [bin/r.md:10](/home/ronald/wt-codex-acorda-fatia2-0612-145521/bin/r.md:10) [nao verificado]
- Na c4, `caso_colhe_proximo` e `caso_colhe_lanca` retornaram 1. Com a cura, ambos retornaram 0. O mutante que exclui `PROXIMO.md` de `outro` voltou a listar `RC SEM COLHER OBRA-PX v1/r.rc 22:47 rc=1` e derrubou `caso_colhe_proximo`. O mutante que exclui os lançadores do plano derrubou `caso_colhe_lanca`. [bin/r.md:6](/home/ronald/wt-codex-acorda-fatia2-0612-145521/bin/r.md:6)
- `ESPERA_UNICA` consulta o veredito do juiz na entrada e no laço. O hook fornece a prova de `ESPERANDO` que o juiz consulta. [bin/disjuntor.py:3053](/home/ronald/wt-codex-acorda-fatia2-0612-145521/bin/disjuntor.py:3053) [bin/hook_stop_fila1.py:635](/home/ronald/wt-codex-acorda-fatia2-0612-145521/bin/hook_stop_fila1.py:635) [bin/hook_stop_fila1.py:713](/home/ronald/wt-codex-acorda-fatia2-0612-145521/bin/hook_stop_fila1.py:713)

O commit ficou pendente porque os metadados Git da worktree ficam fora da área gravável. As linhas `OBRA` e `LEI-AKITA` estão no relatório para a entrega ao Code e ao opus. [bin/r.md:12](/home/ronald/wt-codex-acorda-fatia2-0612-145521/bin/r.md:12) [nao verificado]

## 06/12 22:55 · sessao ec2e94e2d22f · PIRAMIDE-DOS-JUIZES · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: obter as fichas nominais b das voltas c4, c8, c10, c12 e c13 | onde: app/docs/RELATO.md:776

# PIRAMIDE-DOS-JUIZES · P0 c15 · r.md

O censo parcial abaixo cobre **124 fichas `b` marcadas `Sim` nos anexos**, com **1.311 pares ficha × sítio** e **51 sítios de recálculo dentro desse subtotal**. A divergência entre a gaveta e o CSV está provada na ficha existente **HL31**, fora do subtotal `Sim`. O total exaustivo permanece **[nao verificado]**. A c13 acumulou 683 faces `b` e o anexo c5 identifica nominalmente 25 delas. Faltam os vínculos de 658 faces históricas a ficha, pergunta e marcação financeira. A c8, por exemplo, registra 11 perguntas novas com dinheiro, sem publicar seus IDs no relato. `p0_c5.md:15–17`, `app/docs/RELATO.md:672,684,719,748,766,776`, `app/docs/MAPA-JUIZES.md:3–11`, `app/holerite/views.py:432,1077`

## HL31 · Que estados entram no CSV da célula?

| Predicado | Mesma entrada para a mesma empresa e competência | Resultado para uma linha sintética `lido` |
|---|---|---|
| Gaveta | `?chip=sem_ciencia`, demais filtros ausentes. `chip` vira `estado`. A gaveta aplica `x['estado'] ∈ BADGE_ESTADOS['sem_ciencia']`. O conjunto é `sem_app`, `sem_notificacao`, `notificacao_negada`, `falhou`, `novo`, `enviado`, `lido`. | **Inclui.** `app/holerite/urls.py:12`, `app/holerite/views.py:395–408,425–436`, `app/core/filtro.py:88–91,173–192`, `app/holerite/matriz.py:379–380` |
| CSV | `?chip=sem_ciencia`, demais filtros ausentes. O CSV aplica `chip == 'todos' or chip == x['estado']`. | **Exclui.** `app/holerite/urls.py:26`, `app/holerite/views.py:1068–1083` |

Um recibo da própria empresa com `visto_em` preenchido e sem assinatura produz `lido`. Executei em memória o juiz de estado, o normalizador, o aplicador e a seleção do CSV extraídos da cópia. Para esse universo sintético de uma linha, a gaveta selecionou **1** e o CSV **0**. A ficha `b` **HL31** tem os dois predicados acima e **1 leitor com regra própria**, o CSV em `views.py:1077`. A prova cobre a população exportada de estados e carimbos. A ligação desse CSV a cálculo ou guarda monetária, seu acionamento por cliente externo e sua ocorrência em produção ficam **[nao verificado]**. `app/holerite/matriz.py:465–499`, `app/holerite/views.py:425–436,1075–1097`, `app/holerite/tests/test_selo_barra_drawer.py:254–266`

## Censo parcial por ficha

`n` conta coordenadas de código distintas por ficha. Um sítio repetido em outra ficha conta para aquela pergunta também. A lista inclui chamadas, despachos resolvidos, leituras identificáveis de campos publicados e sondas com chamada explícita. Testes ficam fora de `n`. A coluna **R** marca sítios de `n` com derivação própria da resposta ou recomposição em lugar de consumir o resultado disponível. Uma releitura sob trava pelo mesmo juiz fica na coluna de leitores. `CLAUDE.md:14–16`, `app/docs/MAPA.md:75–82`, `app/ferias/views.py:675,684–691`, `app/ferias/services.py:577–578`

Os caminhos abreviados partem de `app/`, salvo `bin/` e `mensageria/`. Na coluna **[nao verificado]**, **M** indica falta da implementação do cliente móvel para seguir o campo, **E** indica que a trilha termina em resposta, documento ou saída sem consumidor identificado, **C** indica invocação externa de comando ou agendamento instalado ausente das fontes, **D** indica resolução dependente de registro, extensão ou receptor sem vínculo completo na cópia. Um `—` nessa coluna indica ausência de pendência específica adicional registrada na linha. O limite de exaustividade vale para o quadro inteiro. `app/api/views.py:3053`, `app/holerite/views.py:1094–1097`, `app/config/crons.py:1853–1864,1928`, `app/docs/MAPA.md:78–82`

### Colaboradores

`V` = `colaboradores/views.py`, `U` = `colaboradores/urls.py`, `S/` = `colaboradores/services/`, `M/` = `colaboradores/management/commands/`, `T/` = `templates/colaboradores/`, `E` = `folha/export.py`.

| ID | Pergunta | Juiz/sítio | Leitores (`n`) | R | [nao verificado] |
|---|---|---|---|---|---|
| CO02 | Que posto sem município tem correspondência inequívoca? | `M/backfill_municipio_posto.py:44` | **3** `M/backfill_municipio_posto.py:42,75,93` | — | C · `config/crons.py:1468` cataloga ato sob ordem |
| CO04 | Quando corrigir escala retroativamente e até onde regenerar? | `M/corrigir_escala_retroativa.py:53,90,164` | **4** `M/corrigir_escala_retroativa.py:51,126,151,162` | — | C · `config/crons.py:1460` |
| CO06 | Que opções permitem marcar, sugerir ou retomar feriado? | `M/marcar_feriado_do_posto.py:41` | **4** `M/marcar_feriado_do_posto.py:76,119,122,124` | — | C · `config/crons.py:1383–1387` |
| CO09 | Qual cargo administrativo muda o regime do feriado? | `M/sincronizar_feriado_admin.py:20` | **4** `M/sincronizar_feriado_admin.py:63` · `S/feriado_do_posto.py:189,201` · `escala/models.py:920` | — | C · `config/crons.py:1458` |
| CO10 | Como aliases, grupos e precedência determinam o perfil eficaz? | `colaboradores/mixins.py:86,110,126,154` | **13** `chamados/models.py:144` · `chamados/utils.py:59` · `colaboradores/mixins.py:166,193,196,209,247` · `S/troca_pelo_chat.py:72` · `V:406` · `core/views.py:150,350` · `core/views_ia.py:965` · `escala/regua_defesa.py:319` | — | — |
| CO11 | Que pessoa e posto estão no alcance do perfil? | `colaboradores/mixins.py:200,238` | **11** `colaboradores/mixins.py:259` · `core/views.py:354` · `escala/views.py:538` · `folha/views_rescisao.py:30,38,46,54,64,91,109` · `ponto/services/par_relampago_na_lista.py:407` | — | — |
| CO13 | Quando disputa ativa veta POST? | `colaboradores/mixins.py:300` | **6** `V:1448,1496,1517,1695,1861,1969`. O decorador resolve a isenção em `colaboradores/mixins.py:292–307`. | — | — |
| CO14 | Que permissão ou padrão de competência autoriza o ato? | `colaboradores/mixins.py:322,390` | **255** · lista nominal abaixo | — | D · inventário nominal das ligações Python demonstradas, `colaboradores/mixins.py:322,334,342` |
| CO17 | Quando exigir posto e quando conservar ou mudar o pareamento? | `colaboradores/models.py:930` · `S/aparelho.py:16` | **6** `colaboradores/models.py:928,947` · `api/views.py:2745,481` · `api/views_core.py:1058,465` | — | M · cliente da prova, `api/views.py:481–485` |
| CO18 | Quantos dias úteis multiplicam o custo de VT e VA? | `colaboradores/models.py:993` | **7** `colaboradores/models.py:825` · `V:2235` · `inteligencia/views.py:148,152,452,460` · `T/linhas_transporte.html:59` | `inteligencia/views.py:152,460` refazem a fórmula de custo a partir dos dias lidos | — |
| CO19 | Que código identifica o trabalhador no TXT? | `S/cadastro.py:53` | **3** `V:1180,1341` · `E:982` | — | E · consumo do TXT fora da cópia |
| CO20 | Que dados barram cadastro ou geram pendência? | `S/cadastro.py:63,78,84` | **8** `V:1190,1361,1434,3293` · `S/cadastro.py:121,130` · `E:978,982`. A chave renomeada é resolvida em `S/cadastro.py:49–50,87–92`. | — | Efeito financeiro da pendência isolada sem consumidor ligado a `S/cadastro.py:78–92` |
| CO21 | Que alteração de situação e campos pode ser gravada? | `S/colaborador.py:55,110,164` | **11** `S/colaborador.py:91,129,143,157,169,180,190` · `colaboradores/fcm.py:61` · `M/backfill_plataforma_fossil.py:73` · `M/normalizar_identificadores.py:109` · `ponto/views.py:1993` | — | C · invocação dos backfills, `config/crons.py:1461` |
| CO23 | Quando a escrita de posto recusa marca ou reavalia município? | `S/estrutura.py:67` | **4** `V:888` · `S/estrutura.py:62,78,106` | — | — |
| CO24 | Quando feriado no posto afasta cobrança? | `S/feriado_do_posto.py:60` | **3** `config/crons.py:364` · `ponto/management/commands/detectar_ausencias.py:631` · `S/feriado_do_posto.py:352` | — | C · execução do cron |
| CO26 | Que cargo, ciclo e vínculo recebem a marca, e com qual chave? | `S/feriado_do_posto.py:179,192,207` | **8** `M/sincronizar_feriado_admin.py:56` · `S/feriado_do_posto.py:223,231,291,368` · `S/vinculo.py:1128,1162` · `M/vinculos_divergentes_da_marca_do_posto.py:18` | — | C · invocação dos comandos |
| CO27 | Que chamados e vínculos entram na aplicação ou retomada? | `S/feriado_do_posto.py:241,269,296` | **6** `M/marcar_feriado_do_posto.py:122` · `S/feriado_do_posto.py:285,331,350,378,418` | — | C · acionamento manual |
| CO29 | Que adesão pode fechar após batida no período? | `S/pos_vinculo.py:17` | **4** `S/pos_vinculo.py:95` · `ponto/signals.py:233,261` · `chamados/services/adesao.py:46`. Registro em `ponto/apps.py:7–8`. | — | — |
| CO30 | Que templates o chat oferece e quando exige início? | `S/troca_pelo_chat.py:18,41` | **2** `core/views_ia.py:446,523` | — | Efeito financeiro da lista isolada, `S/troca_pelo_chat.py:18–39` |
| CO31 | Quando herdar ou sincronizar calendário do template? | `S/vinculo.py:152,453` | **8** `S/vinculo.py:285,301,468` · `V:246` · `escala/views.py:412` · `escala/folgas.py:688,689` · `escala/alimentacao.py:100` | — | — |
| CO33 | Que vigências fechar, reabrir, absorver ou encerrar? | `S/vinculo.py:583,677,759,829` | **11** `S/vinculo.py:215,242,254,865,1121,1154` · `M/fechar_vinculo_de_desligado.py:57` · `escala/management/commands/corrigir_vinculo_vigencia.py:86,107,120` · `escala/views.py:272` | — | C · `config/crons.py:1037–1047,1462–1467` |
| CO34 | Quando chave de feriado ou município obriga a relavrar? | `S/vinculo.py:872,937` | **9** `M/sincronizar_feriado_admin.py:73` · `S/feriado_do_posto.py:370` · `S/estrutura.py:62` · `S/vinculo.py:918,925,967,971` · `ponto/portas/celula.py:137` · `escala/folgas.py:689` | — | C · invocação manual |
| CO35 | Quando restaurar retrato ou desfazer ajuste preservando a geradora? | `S/vinculo.py:1008,1132` | **7** `chamados/services/acoes_chamado.py:149` · `escala/services/escala_auto_executor.py:145` · `S/vinculo.py:1046,1048,1151,1154` · `ponto/portas/celula.py:971` | — | — |
| CO37 | Quando reativar posto e que disputas recebem o evento? | `colaboradores/signals.py:51` · `V:902` | **7** `U:41` · `V:919` · `S/estrutura.py:86` · `colaboradores/signals.py:49,77` · `T/partials/painel_posto.html:67` · `escala/signals.py:174`. Registro em `colaboradores/apps.py:7–8`. | — | — |
| CO39 | Quando mudar isenção e com qual motivo? | `V:152` | **12** `U:10` · `V:183,211,213` · `templates/core/config/hub.html:14` · `core/constants.py:18` (`getattr` literal) · `E:434,1017,1156,1326,1345` · `ponto/services/fechamento.py:487` | — | — |
| CO40 | Que empresa ou praça a tela grava, com corte e regime? | `V:511,584` | **15** `U:28,29,33,34` · `V:547,558,606,609` · `ponto/janelas.py:62` · `core/regua_cct.py:264,353` · `T/empresas.html:8,42` · `T/pracas.html:8,32` | — | — |
| CO41 | Quem é candidato ao posto e que dados geográficos podem ser gravados? | `V:637,740,3167,3215,3239` | **12** `U:38,39,42` · `V:751,822,834,845,888` · `ponto/services/geofence.py:206,259` · `T/postos.html:26` · `T/partials/painel_posto.html:63` | — | Efeito financeiro da busca isolada, `V:3167,3215,3239` |
| CO42 | Quem vê o retrato financeiro e que portas são publicadas? | `V:940,944,953` | **10** `U:48` · `V:948,1043,1049` · `folha/management/commands/sondar_botoes_do_retrato.py:34,40,43` · `T/partials/painel_colaborador.html:26` · `templates/folha/_retrato_raiox.html:68` · `folha/views_retrato.py:287` | — | — |
| CO43 | Que admissão ou edição grava código, data e posto? | `V:1169,1311` | **12** `U:49,50` · `V:1256,1284,1341,1434` · `E:946,978,982` · `T/lista.html:22` · `T/editar.html:25` · `T/partials/painel_colaborador.html:155` | — | — |
| CO45 | Que lançamentos entram em conferência, CSV ou consulta pessoal? | `V:1754,1984,2015` | **17** `U:68,72,73` · `V:1773,1839,1856,1857,1992,2001,2020,2021` · `T/beneficios_lista.html:24,59,63` · `T/_tabela_beneficios.html:23,36` · `T/beneficios_colaborador.html:26` | `V:1992` recorta mês/ano e ativos. `V:2020` recorta titular e ativos em todas as competências. A lista usa empresa, tipo e estado em `V:1773–1782,1825–1839`. | E · destino do CSV |
| CO46 | Que benefício é lançado, pulado por duplicata ou cancelado? | `V:1862,1913,1970` | **11** `U:69,70,71` · `V:1889,1942,1977,1773,1992,2179` · `T/beneficios_lista.html:9,10` | — | — |
| CO47 | Que solicitação nasce e qual aprovação gera VA ou VT inicial? | `V:2068,2149` | **8** `U:74,76` · `V:2092,2158,2179,2190,1992` · `T/painel_solicitacao_beneficio.html:15` | — | — |
| CO48 | Que linha de VT e valor de VA entram na configuração? | `V:2212,2244,2253` | **16** `U:78,79,80` · `V:2234,2235,2248,2269` · `inteligencia/views.py:152,160,460,481` · `colaboradores/models.py:825,826` · `T/linhas_transporte.html:59,61` · `templates/core/config/hub.html:52` | No ramo de custo VT, `colaboradores/models.py:826` · `inteligencia/views.py:152,460` calculam os produtos. | — |

**CO14 · lista nominal.** São **234 linhas de chamadas diretas** e **21 aplicações do decorador** que chega à guarda por `colaboradores/mixins.py:334,342`. Há duas chamadas em cada uma das linhas `colaboradores/views.py:941`, `ponto/services/par_relampago_na_lista.py:386` e `ponto/views.py:931`. Os usos da guarda compartilhada entram no subtotal por pertencerem à mesma ficha. `colaboradores/mixins.py:322,334,342,390`

- `chamados/services/fio.py:731` · `chamados/services/proposta_no_fio.py:136,168` · `chamados/views.py:81,155,968,1309,1411,1529` · `chamados/views_arquivar.py:26,54,97,158` · `chamados/views_cobrar.py:25,64,149,268,301,334,359`
- `colaboradores/mixins.py:342` · `colaboradores/services/drawer.py:21,160` · `colaboradores/signals.py:30` · `colaboradores/views.py:26,158,230,271,316,331,408,485,504,512,577,585,623,625,639,641,659,686,708,741,904,941,976,982,1077,1170,1312,1451,1499,1520,1539,1553,1570,1593,1613,1632,1661,1679,1699,1706,1740,1755,1863,1914,1971,1985,2017,2032,2044,2062,2117,2140,2151,2215,2245,2257,2299,2375,2423,2453,2520,2666,2931,3065,3126` · `colaboradores/views_fase.py:38,120`
- `comunicados/views.py:91` · `core/ia_acoes.py:69` · `core/portas_da_tela.py:186` · `core/views.py:159,348,602,627,692,755,905,978,1159` · `core/views_config.py:13,514` · `core/views_ia.py:177,657,688,776,853,991,1014` · `core/views_quadro.py:14` · `core/views_usuarios.py:17`
- `escala/views.py:526,533` · `escala/views_plano_folgas.py:28,32` · `ferias/views.py:25,116,134,290,350,388,436,500,580,644,711,762,784,796,858,885,916,940,1026`
- `folha/views.py:32,88,106,287,301,425,448,455,476,490,507,539,567,702,812,834,861` · `folha/views_retrato.py:257,380,517` · `holerite/views.py:49,346,419,608,724,733,853,920,958,966,1073,1108,1144,1242,1539,1614,1659,1730,1768` · `inteligencia/views.py:28`
- `ponto/portas/he.py:197` · `ponto/services/par_relampago_na_lista.py:386` · `ponto/services/retratar_humano.py:141` · `ponto/views.py:175,382,455,802,931,992,1001,1085,1127,1260,1291,1424,1471,1496,1556,1697,1729,1798,1894,1945,1957,2099,2103,2156,2182,2393,2434,2475,2515,2764,2852,2915,2950,3023,3234,3263,3310,3441,3455,3469,3481,3519,3534,3561,3642` · `ponto/views_motivos_retratacao.py:28` · `ponto/views_tipos_ausencia.py:20` · `relatorios/views.py:24,349,350,753,843,874,933`
- Decoradores em `escala/views.py:81,122,143,158,187,234,258,286,318,378` · `escala/views_wizard.py:64,97,136,225` · `folha/views_rescisao.py:27,35,43,51,61,88,106`

### API

`V`, `K`, `G`, `U` e `UK` = `api/views.py`, `api/views_core.py`, `api/views_mensageria.py`, `api/urls.py` e `api/urls_core.py`.

| ID | Pergunta | Juiz/sítio | Leitores (`n`) | R | [nao verificado] |
|---|---|---|---|---|---|
| AP01 | O corpo chegou integralmente? | `api/corpo_recebido.py:45` | **4** `V:1728,3104` · `ponto/views.py:2544,2669` | — | — |
| AP03 | Que foto e pergunta do episódio podem ser validadas? | `api/foto_recebida.py:48,64,99` · `V:846` · `K:828` | **10** `U:59` · `UK:8` · `V:868` · `K:850` · `api/foto_recebida.py:74,91,93,114` · `chamados/services/validacao.py:844` · `chamados/signals.py:228` | — | M · consumo da resposta nas rotas de foto |
| AP04 | Que instante do aparelho entra na batida? | `api/hora_do_aparelho.py:124` | **8** `V:514,661,673` · `K:498,650,662` · `ponto/registro_batida.py:216,249` | — | — |
| AP09 | Que prova do aparelho é verificada na batida? | `V:138` · `K:56` | **4** `V:481,2316` · `K:465,890` | — | M · implementação do cliente que forma a prova |
| AP10 | Que tentativa entra, reaproveita batida ou altera tipo e motivo? | `V:394` · `K:378` | **8** `U:67` · `UK:14` · `static/pwa.js:153` · `templates/ponto/bater_ponto_v2.html:360` · `ponto/registro_batida.py:216,249` · `V:622,643` | — | M · outros clientes da resposta |
| AP11 | Que ato do titular entra no fio e quando há comprovante ou declaração? | `V:972` | **5** `U:73,83` · `V:1076,3124` · `templates/chamados/partials/_card_atendimento.html:70` | — | M · leitura das chaves de `V:1076–1093`. O formulário web liga à porta de anexo. |
| AP12 | De quem é o PDF e quando download sela o visto? | `V:1214` | **8** `U:77` · `V:1206,1288` · `holerite/matriz.py:474` · `holerite/views.py:1091,1289,1487` · `holerite/servicos.py:103` | `holerite/views.py:1289` decide o carimbo inicial na porta web até `:1295`. | M · uso de `download_url`, `V:1206` |
| AP13 | Quando o titular pode assinar ciência? | `V:1257` | **13** `U:79` · `V:1197` · `holerite/comprovante.py:26,35` · `holerite/matriz.py:160` · `holerite/motor.py:442` · `holerite/views.py:1019,1092,1173,1492` · `holerite/management/commands/lembrar_holerites.py:50,79` · `holerite/servicos.py:70` | `holerite/views.py:1492` tem guarda própria de titular e gravação. A prova é compartilhada em `:1510` e `V:1288`. | M · uso da resposta nativa |
| AP14 | Que ausência é recusada, criada ou reaproveitada para anexo? | `V:1660` | **6** `U:82` · `ponto/services/ausencia.py:262,1006` · `ponto/signals.py:289` · `folha/export.py:844` · `ponto/views.py:2544` | — | — |
| AP16 | Quando abrir ou reutilizar chamado e justificar dia? | `V:1918` | **7** `U:84` · `chamados/services/vinculos.py:81` · `ponto/services/justificativa.py:142,188,205` · `ponto/services/regularizacao.py:91,105` | — | — |
| AP19 | Que pergunta ancora o payload e entra no histórico ou pendentes? | `V:2487` | **7** `U:92` · `V:2571,2572,2576,2577,2578,2579` | — | M · chaves do GET. O POST busca por pk e titular em `U:93`, `V:2613–2617`. |
| AP20 | Que opção de hora é ofertável? | `V:2515` | **7** `V:2519,2535,2629` · `U:92,93` · `chamados/services/disputa_emissao.py:1439,1471` | `V:2519–2522` refaz o recorte das opções persistidas e retira `OUTRO_MOTIVO` para hora. | M · consumo de `opcoes`, `V:2535` |
| AP21 | Que aparelho é pareado e quando muda plataforma principal? | `V:2712` · `K:1025` | **7** `U:62` · `UK:11` · `colaboradores/services/aparelho.py:16,33,43` · `V:481` · `K:465` | — | Efeito da plataforma isolada, `V:2760–2773`, `K:1072–1086` |
| AP23 | Quando o titular pode anexar comprovante? | `V:3066` | **6** `U:83` · `templates/chamados/partials/_card_atendimento.html:70` · `ponto/services/ausencia.py:1020,1034,1058` · `folha/export.py:844` | — | M · clientes além do formulário localizado |
| AP24 | Quando prontidão vem de snapshot, empresa ao vivo ou frota? | `G:166` | **7** `U:21` · `G:272,283,285` · `mensageria/nucleo/core_client.py:131,142` · `mensageria/nucleo/ferramentas.py:1239` | `G:272` deriva retidos dos campos do snapshot. `G:283` relê ao vivo pelo classificador e agrega em `:285–288`. | E · chamada de empresa exposta por `core_client.py:131`, sem consumidor externo ligado |
| AP28 | Quem aparece sem plano, adesão ou código cadastral? | `G:1208` | **10** `U:20` · `G:1271,1284` · `mensageria/nucleo/core_client.py:421` · `mensageria/nucleo/ferramentas.py:1366,1371,1372` · `folha/export.py:946,978,982` | `G:1284–1288` usa `NULL` ou vazio literal. Um ativo não isento com código `ABC` escapa desse contador e falha no crivo TXT em `folha/export.py:978–984`. | Efeito autônomo de plano e adesão, `G:1249–1289` |

### Relatórios e Holerite

Nesta tabela, `R/` = `relatorios/`, `H/` = `holerite/`, `RV` = `relatorios/views.py`, `HV` = `holerite/views.py`, `Z` = `holerite/matriz.py`, `PE` = `folha/porta_export.py`, `HP` = `holerite/management/commands/processar_lote_holerite.py`, `HT/` = `template

[truncado em 20000 de 46914 caracteres]

_11141 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
