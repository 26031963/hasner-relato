# CODEX-ESTADO

> Ultima resposta processada: **18/12/2026 18:36** · publicado em **18/12/2026 18:35** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 18/12 18:36 · sessao 2713136f96ec · - · - · origem=Ronald (tmux)

**Causa da sonda: FIXTURE.** O cadastro criado pelo teste deixa a célula de trabalho sem vínculo válido. O classificador acusa `PREVISTO_COM_DIA_INDEFINIDO` mesmo sem minutos previstos e com turno ainda aberto, conforme `app/ponto/supra_juiz.py:211-224,505-507`.

- `_protesta` considera a ata de folga suficiente para retirar o protesto do chamado. `app/ponto/services/cartorio.py:1713-1714`; `app/chamados/juizes.py:507-522`.
- O fecho imediato `_porm` acontece antes da lavra definitiva, quando não há fio vivo nem outras guardas impeditivas. `app/ponto/services/cartorio.py:1828-1859`.
- Para `turno_aberto`, a premissa consulta a célula da véspera quando a ata indica folga. A ausência dessa célula resulta em premissa regularizada. `app/chamados/models.py:1381-1402`; `app/chamados/juizes.py:555-568`.
- A justificativa já foi criada pendente com `chamado_origem` antes do julgamento síncrono disparado pelo `post_save`. `app/ponto/services/justificativa.py:163-178`; `app/ponto/signals.py:197-204,97-114`.
- A rejeição automática escreve status e descrição em `_gravar_rejeicao`, após o fechamento e a consulta das retenções. `app/ponto/services/justificativa.py:474-487,555-572`.

O mesmo resultado é possível com registros persistidos cuja célula geradora esteja fora da vigência do vínculo, mesmo existindo outro vínculo válido. `app/escala/alimentacao.py:281-298`; `app/ponto/tests/test_fnd_pergunta_a_juiza.py:38-76`. Entretanto, uma pergunta viva impede o fechamento enquanto o veredito `indefinida` continuar acusando. `app/escala/models.py:1927-1928`; `app/chamados/juizes.py:1687-1691`; `app/chamados/models.py:469-483`.

Ocorrência efetiva em produção e comparação histórica do diff [nao verificado].

## 18/12 18:35 · sessao e4f185d8a3b5 · - · - · origem=Ronald (tmux)

**Raiz na fixture.** `PortasEnvio.setUp` não cria `TipoEscala` nem `EscalaColaborador`. A função `cobranca` fabrica células de trabalho sem vínculo gerador (`app/ponto/tests/test_envio_justificativa_unico.py:34-59`). O escritor real recusa explicitamente `montar_dna(None, data, True)` (`app/ponto/management/commands/gerar_celulas.py:73-84`).

A cadeia é:

- A grade consulta todos os vínculos, encontra nenhum, pula a montagem dos marcos antes de consultar o DNA e classifica a linha como folga. A batida remanescente vira órfã da data civil (`app/escala/utils.py:1434-1448`, `1746-1755`, `1923-1946`, `1961-1983`).
- `_insumos_do_vinculo` reconhece trabalho sem vínculo válido (`app/ponto/supra_juiz.py:211-224`). Como inexiste escala para afirmar encerramento do turno, dispara o ramo especial por data civil, sem previsto, pós-adesão, sem fio vivo e sem cobertura integral (`app/ponto/turnos.py:2074-2091`, `app/ponto/supra_juiz.py:505-507`). O código `PREVISTO_COM_DIA_INDEFINIDO` mapeia para `indefinida` (`app/escala/models.py:1769-1789`).
- O cartório considera a cobrança sem protesto mediante `ata.tipo_dia='folga'`, transiciona o chamado para resolvido e rejeita as justificativas pendentes associadas (`app/chamados/juizes.py:507-522`, `app/ponto/services/cartorio.py:1711-1717`, `1821-1859`).

A correção mínima proposta é criar vínculo vigente desde `DIA`, com escala 12x36 19h–07h, âncora em `DIA`, célula de trabalho nesse dia e folga no seguinte, utilizando `escala_geradora` e `montar_dna`. Há fixture semelhante em `app/ponto/tests/test_x1_folga_sem_adesao.py:410-427`. O resultado verde após o ajuste permanece [nao verificado].

Com cadastro consistente e vínculo válido, o ramo que acusa trabalho sem vínculo é impossível (`app/ponto/supra_juiz.py:217-224`). Com cadastro materializado incoerente, basta a célula nomear geradora fora da vigência para reproduzi-lo, mesmo existindo outro vínculo vigente (`app/escala/alimentacao.py:281-298`). Ocorrência real em produção [nao verificado].

## 18/12 18:34 · sessao 84718c0881ef · REGISTRO-LIMPO-1812-1830 · verificador · origem=Code

RESUMO: vermelho | proximo: corrigir a peneira pela estratificacao | onde: app/docs/CORTES.md:724

**A. Conferência dos fatos**

- Confirmados os 278 históricos e 242 atuais: 108 de tela, 123 de portas e 11 de feriado/prazo. Diferença de 36. `app/docs/BACKLOG.md:2970–3296`, `app/core/juizes.py:494,770,1073`.
- As contas 592 = 178 + 110 + 33 + 229 + 42, arquivo 363 e 242 = 105 + 26 + 111 fecham nos anexos. Classificações individuais, 74 dívidas de dinheiro e execução do consolidador [nao verificado]. Isso condiciona a execução, sem invalidar o escopo.
- ENTRADA-DE-OBRA e LACO-MEDE-IMPACTO conferem. A frase do segundo ainda aguarda pouso. `CLAUDE.md:233–239`, `app/docs/CORTES.md:332,717`.

**B. Escopo**

- O construtor da baixa cabe no pedaço 3. A restrição aos construtores está no pedaço 2 de x_1. A baixa exige contador no mesmo commit pela L-118. `app/docs/LEIS.md:141`.
- O pedaço 4 permanece leitura, com contrato submetido ao chat. [nao verificado] quanto à execução futura.

**C. Leis e correções**

- **L-109:** x_2 resolve o teto de 300 caracteres e a preservação do estado antigo. A marca FECHADA é reconhecida na coluna `[3]`. `app/docs/LEIS.md:137`, `bin/hook_stop_fila1.py:66,173–176`.
- **L-118:** x_2 corrige o rito. Os 26 são candidatos, sujeitos às quatro condições. TELA-55 permanece expressamente sem cura. O contador precisa medir a condição real, além da redução do tamanho do registro. `app/core/juizes.py:898–900,1511–1516`, `app/docs/LEIS.md:141`.
- **Divergência restante:** FOLHA-ESTRATIFICA exige filtro causal, universo inteiro, falso positivo e negativo zero e conferência na competência anterior. x_2 omite essas exigências. Além disso, somente dívida estrutural vira fatia, pela L-099. `app/docs/CORTES.md:724`, `app/docs/LEIS.md:124,534`.
- Antes de abrir eventual obra nova, vale também a quarta pergunta da ENTRADA-DE-OBRA, sobre peça padrão de mercado. `app/docs/PROMPTS.md:3906`.

**D. PRONTO**

Verificável mediante 363 marcas com provas preservadas, 229 vereditos medidos, 111 conclusões, baixas certificadas individualmente e contrato entregue ao chat. O resumo com ponteiro atende ao teto do RELATO. Baixar menos de 26 exige declarar o saldo incompleto. `app/docs/LEIS.md:137,141,157`, `app/core/tests/test_selo_baixa_diferida.py:50–71`.

**Fonte única**

Os três registros existem. A conciliação de 11/12 está documentada. O INVENTARIO-GERADOR consome a GRADE-MESTRA, enquanto `gerar_backlog.py` deriva a tabela de sítios de PENDENTES e preserva o bloco manual de obras. A lei exige autoridade única, mas a escolha da fonte comum ainda pertence ao contrato do pedaço 4. `app/docs/RELATO.md:2385,2398`, `bin/gerar_inventario.py:73,717–718`, `bin/gerar_backlog.py:63–100,109–148`, `CLAUDE.md:14–17,27–28`.

perguntas de lei: 0

## 18/12 18:33 · sessao f0f3bddc3580 · REGISTRO-LIMPO · leitura · origem=Code

RESUMO: achado 3 | proximo: executar ensaio no repositorio vivo | onde: bin/hook_stop_fila1.py:174

1. **Fechamento:** a marca `**FECHADA** ARQUIVADA` satisfaz o juiz canônico. Obras anteriormente fechadas ficam intactas, pois já receberam o veredito terminal do leitor. (`bin/hook_stop_fila1.py:66-67,174-176`)
2. **Teto:** quando ultrapassar 300 caracteres, o script transfere o estado anterior integral para a descrição. A L-109 determina o teto, aplicado pelo escritor opcional. Nenhum selo de comprimento foi localizado. (`app/docs/LEIS.md:137`, `bin/backlog_estado.py:22,51-55`)
3. **Donos:** existem vereditos ABSORVIDA que indicam apenas uma lei ou destinação administrativa. O script exige a identificação explícita da obra dona nesses casos. (`app/docs/BACKLOG.md:2167,2617,2652`)

**Leitores afetados**

| Leitor | Efeito |
|---|---|
| `bin/hook_stop_fila1.py:297-324,399-434` | Retira dos andáveis e das travas, inclui entre os que não andam. |
| `bin/disjuntor.py:3273-3284,3888-3890` | Pode deixar de exigir censo da obra. |
| `bin/rc_sem_colher.py:643-675` | Pode satisfazer dependências de outras obras. |
| `bin/rc_sem_colher.py:718-726` | Pula obras fechadas ao selecionar cabeças das raias. |
| `bin/handoff_sessao.sh:180-188,224-231,309-314` | Retira de avais pendentes, obras da raia do contrato 20 e travas. |
| `bin/interrompidas_estado.py:105-135` | Considera a obra encerrada. Se o estado antigo for transferido à descrição, pode perder a classificação histórica de interrompida. |
| `bin/gerar_estado.py:218-235` | Publica os contadores de interrompidas resultantes. |
| `bin/gerar_backlog_topo.py:6,18-32` | Usa predicado próprio. Pode continuar exibindo uma arquivada entre as abertas. |
| `bin/fabricante_alvo.py:255-280` | Estado contendo `livre` pode conservar elegibilidade mesmo com a marca terminal. |

**Execução**

O script espera o arquivo integral de 592 vereditos, com os totais fornecidos no anexo. A correspondência integral e os mtimes do vivo permanecem [nao verificado]. As pastas são identificadas pela convenção `logs/<OBRA>` e variantes de caixa. (`bin/rc_sem_colher.py:229-285`)

Execute com o caminho do anexo como argumento. Acrescente `--aplicar` para gravar. A conferência de conteúdo e metadados ocorre imediatamente antes de `os.replace`. A sessão deve manter exclusividade de escrita durante esse intervalo, pois o escritor existente não utiliza trava compartilhada. (`bin/backlog_estado.py:59-60`)

```python
#!/usr/bin/env python3
import argparse
from collections import Counter, defaultdict, namedtuple
import os
from pathlib import Path
import re
import stat
import sys
import tempfile
import time

sys.dont_write_bytecode = True
sys.path.insert(0, str(Path.cwd() / "bin"))
import hook_stop_fila1 as H


BACKLOG = Path("app/docs/BACKLOG.md")
LOGS = Path("logs")
TETO = 300
JANELA = 24 * 60 * 60
ALVOS = {"FEITA", "ABSORVIDA", "MORTA", "SEM PROVA"}

# Totais declarados no anexo x_1.
ESPERADO = {
    "FEITA": 178,
    "ABSORVIDA": 110,
    "MORTA": 33,
    "SEM PROVA": 42,
    "DIVIDA": 229,
}

CABECALHO = "## OBRAS PEDIDAS POR PROMPT (fora do registro por sitio)"
FIM = "<!-- OBRAS:FIM -->"

MARCA = " **FECHADA** ARQUIVADA 18/12 REGISTRO-LIMPO"
TRANSFERE = " [ESTADO ANTERIOR INTEGRAL] "
PONTEIRO = " Estado anterior integral na descricao. "

# Referencias permitidas pelo formato do anexo raspado.
FONTE = re.compile(
    r"logs/AUDITA-REGISTROS/consolida/"
    r"(?:x_[1-6]_cemiterio_l[1-6]\.md"
    r"|x_7_semprova_s1\.md"
    r"|x_8_semprova_s2\.md"
    r"|x_9_sonda\.txt):[1-9][0-9]*"
)

Veredito = namedtuple(
    "Veredito", "numero obra balde dinheiro fonte prova"
)


class Erro(ValueError):
    pass


# Donos literais das provas fornecidas no anexo.
# A chave e o numero HISTORICO do veredito.
# Nunca se usa essa chave para localizar uma linha no BACKLOG vivo.
# O texto de cada dono ainda precisa constar na prova lida.
DONOS_X1 = """
1464 O271
1511 PREVISTO-ZERADO-SEM-GUARDA; REGEN-09-PREVISTO-612-935
1512 O50-DESLIGAR-ENCERRA-TUDO; O50-CELULA-APOS-DESLIGAMENTO
1564 ATA-X-TURNO; ESCALA-NAO-DESCREVE
1621 O167; O-OUTBOX; VARREDURA-VIRA-EVENTO-24-CRONS
1660 FOLHA-ESTRATIFICA-1712-1845
1730 PERGUNTA-RESPONDIDA-E-MARCO-ACESO
1737 C5-FALTA-MAIOR-QUE-PREVISTO
1741 CRON-NAO-CABE-SOMBRA-65-MIN
1758 MOTOR-LE-O-TURNO
1800 FURO-APURADO-FALSO-EM-20378-LINHAS
1829 PERGUNTA-SEM-SELO
1863 V3-BATERIA-DE-CASOS-PELA-REGRA
1890 PAR-RELAMPAGO-A-LISTA-DO-ADMIN
1945 SELOS-DE-HOST-VERMELHOS-NO-MAIN
1958 REABRIR-PERGUNTA-A-PREMISSA
1959 REABRIR-PERGUNTA-A-PREMISSA
1973 V-FASE-DONO-AS-OF
1983 MANHA-0511
1986 ORDEM-VIVA-2811-1310
1987 ORDEM-VIVA-2811-1320
1988 ORDEM-VIVA-2811-1350
1989 ORDEM-VIVA-2811-1355
1990 ORDEM-VIVA-2811-1400
1991 ORDEM-VIVA-2811-1405
1992 ORDEM-VIVA-2811-1450
2051 CODEX-FECHA-A-VOLTA-VIVA; COLHEITA-NUM-BASH
2057 FAXINA-E-N4
2063 ORDEM-POS-E4A2
2107 LEI-H12H06-B-A
2120 P4-SYNC-FERIADO; MAPA-TRAVAS
2121 SUITE-OOM-ESTADOS-ANTES-2211-1025; WATCHDOG-NOS-LANCADORES [nao verificado]
2122 SIMPLIFICA-V3-2211-1726
2147 SELOS-DE-HOST-VERMELHOS-NO-MAIN; ATOMICIDADE-PORTA-NO-MAIN; ORFAOS-DOS-CENSOS-DE-HOST; GRADE-FONTE-EM-DADOS
2154 E1-PREVISAO-24H
2178 FERIADO-UM-JUIZ
2183 BO-TRI-R6-6-CDV-D2-ROTULO
2190 E4C-F1-B2b
2191 E4C no modelo da F8
2203 FERIADO-P4-MINIMO-V2-2211-1105
2205 SIMPLIFICA-V2-2211-1202
2206 SIMPLIFICA-V3-2211-1726
2209 CLAUDE-MD-ENXUTO-2
2222 E4C-F5-CONSTROI; E4C-F5-SILENCIO-ADMIN; E4D-PROJECAO-UM-ESCRITOR
2228 RAIZ-DA-DISPUTA
2232 VINCULO-LINHA-DO-TEMPO; VIGENCIA-SOBREPOSTA-COL515
2233 E4D-PROJECAO-UM-ESCRITOR
2237 GRADE-FONTE-EM-DADOS; INVENTARIO-PELA-REGRA
2243 TIPO-NA-FONTE
2245 RAZAO-DA-SOBRA
2286 DIA-DA-BATIDA-JUIZ-UNICO; MOTOR-LE-O-TURNO
2296 BO-[nome]-0611-V2
2317 ORACULO-E6-43-DEFEITOS; MOTOR-LE-O-TURNO-DIA-DO-PAR
2320 N4-CONTRATO-V2
2323 E4D-CONTRATO-ROTA-B
2326 CUSTO-DE-COORDENACAO
2346 SELOS-DE-HOST-VERMELHOS-NO-MAIN; SELOS-DE-HOST-SALDO-M10
2347 FAXINA-E-N4
2362 E4C-F5-82-FALTA
2365 DESLIGADO-PORTA-DO-CHAMADO
2369 INVENTARIO-PELA-REGRA; INVENTARIO-GERADOR
2404 INVENTARIO-PELA-REGRA
2413 E4D-PROJECAO-UM-ESCRITOR; E4D-CONTRATO-ROTA-B
2415 E4D-PROJECAO-UM-ESCRITOR
2425 E4C-F5-INSTANTE
2448 CUSTO-DE-COORDENACAO; PISTA3-NA-ESTEIRA; CRON-15-FIM-0512-1100
2454 AGENTE-NO-MODELO-V5; CODEX-FAZ-TUDO-WRAPPER-2
2457 E4D-PROJECAO-UM-ESCRITOR
2458 E4D-PROJECAO-UM-ESCRITOR
2459 E4D-PROJECAO-UM-ESCRITOR
2460 E4D-PROJECAO-UM-ESCRITOR
2489 ESPURIA-TELA-C11-FILA
2502 E3-RESTO-R3; E4C-F1-NOVA-JUIZ-RESPONDIDA
2521 APOSENTA-ORACULO-1112-1645
2533 COMPETENCIA-PAGA-UM-JUIZ
2543 SELOS-DE-HOST-VERMELHOS-NO-MAIN; ATOMICIDADE-PORTA-NO-MAIN; ORFAOS-DOS-CENSOS-DE-HOST
2577 CLASSE-D/LU2-07
2582 INTERMITENTE-CONVOCACAO-CADASTRO; O10-TROCA-DE-PLANTAO-ENTRA
2616 FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO
2648 BUG-PAR-DO-INTERVALO-EM-DOIS-ATOS
2653 E3-RESTO-R3-MATRIZ
2658 E3-RESTO-R2
2659 E3-POUSA-O-VERDE; E3-RESTO-R3 [nao verificado]
2663 PISTA2-JA; ROTA-PISTA-PRIMEIRO; PISTA-CERTIFICA-POUSO [nao verificado]
2670 UI-ANEXO-AUSENCIA; O30; O30-F3-CONSTRUIR; HJ-058
2682 RAIZ-DA-DISPUTA
2684 GRADE-MESTRA
2685 GABARITO-FABLE-VIRA-SOMBRA
2712 GRADE-MESTRA
2740 F5-CONTRATO-V2
2775 SELOS-HOST-VERMELHOS-HEAD; SELOS-DE-HOST-VERMELHOS-NO-MAIN
2778 ESMERIL-V2
2787 FERIADO-POR-POSTO
2817 SELOS-HOST-VERMELHOS-HEAD; SELOS-DE-HOST-VERMELHOS-NO-MAIN
2819 E4CAL-L1-P1
2826 BACKFILL-UNICO
2838 SUITE-POR-IMPACTO [nao verificado]
2849 TIPO-ATA-12-CHAVES-A
2859 EV-NA-BRECHA-1611; R1-SEM-DONO-2611
2862 APOSENTA-ORACULO-1112-1645
2866 O48; O252; O254; O257
2867 PORTAO-FATURAMENTO-RESTO
2870 MIUDOS-REABRE-O-ITEM-3
"""


def exige(condicao, mensagem):
    if not condicao:
        raise Erro(mensagem)


def le_vereditos(caminho):
    registros = []

    for n, linha in enumerate(
        caminho.read_text(encoding="utf-8").splitlines(), 1
    ):
        if not re.match(r"^\s*\d+\s*\|", linha):
            continue

        partes = linha.strip().split(" | ", 5)
        exige(len(partes) == 6, f"x_1:{n}: formato invalido")

        numero, obra, balde, dinheiro, fonte, prova = (
            campo.strip() for campo in partes
        )

        exige(numero.isdecimal() and obra, f"x_1:{n}: ID invalido")
        exige(balde in ESPERADO, f"x_1:{n}: balde invalido")

        registros.append(
            Veredito(int(numero), obra, balde, dinheiro, fonte, prova)
        )

    contagem = Counter(v.balde for v in registros)
    print("BALDES X_1", dict(contagem))

    exige(
        contagem == Counter(ESPERADO),
        f"Universo divergente. Esperado {ESPERADO}; lido {dict(contagem)}",
    )
    return registros


def assinatura(st):
    return (
        st.st_dev, st.st_ino, st.st_size,
        st.st_mtime_ns, st.st_ctime_ns,
        st.st_mode, st.st_uid, st.st_gid,
    )


def foto():
    antes = os.lstat(BACKLOG)
    exige(stat.S_ISREG(antes.st_mode), "BACKLOG nao e arquivo regular")

    with BACKLOG.open("rb") as arquivo:
        aberto = os.fstat(arquivo.fileno())
        bruto = arquivo.read()
        depois = os.fstat(arquivo.fileno())

    exige(
        assinatura(antes)
        == assinatura(aberto)
        == assinatura(depois)
        == assinatura(os.lstat(BACKLOG)),
        "BACKLOG mudou durante a leitura",
    )
    return bruto, antes


def indexa(linhas, inicio, fim):
    indice = defaultdict(list)

    for i in range(inicio, fim):
        linha = linhas[i]
        if not linha.startswith("|"):
            continue

        celulas = linha.split("|")
        if len(celulas) < 2:
            continue

        oid = celulas[1].strip()
        if oid in {"", "#", "id", "ID"}:
            continue
        if re.fullmatch(r":?-+:?", oid):
            continue

        indice[oid].append(i)

    return indice


def limites(linhas):
    inicios = [
        i for i, linha in enumerate(linhas)
        if linha.rstrip("\r\n") == CABECALHO
    ]
    exige(len(inicios) == 1, "Secao OBRAS PEDIDAS ambigua ou ausente")
    inicio = inicios[0]

    fins = [
        i for i in range(inicio + 1, len(linhas))
        if linhas[i].rstrip("\r\n") == FIM
    ]
    exige(len(fins) == 1, "OBRAS:FIM ambiguo ou ausente")

    return inicio + 1, fins[0]


def candidatas(oid, indice):
    if "[nome]" not in oid:
        return list(indice.get(oid, []))

    padrao = re.compile(
        re.escape(oid).replace(re.escape("[nome]"), r".+?")
    )
    return [
        i
        for candidato, posicoes in indice.items()
        if padrao.fullmatch(candidato)
        for i in posicoes
    ]


def protegidas(texto):
    # Formato do ponteiro e das raias:
    # bin/rc_sem_colher.py:170,679-699,828-857.
    topos = re.findall(
        r"<!--\s*ORDEM-VIVA-TOPO:\s*([^\r\n]+?)\s*-->",
        texto,
    )
    exige(len(topos) == 1, "ORDEM-VIVA-TOPO ambiguo ou ausente")
    topo = topos[0].strip()

    raias = re.findall(
        r"<!--\s*RAIAS\s+([^:=;\n]+?)\s*:\s*(.*?)\s*-->",
        texto,
    )
    atuais = [corpo for ordem, corpo in raias if ordem.strip() == topo]

    exige(len(atuais) == 1, "RAIAS vigente ambigua ou ausente")

    ids = {topo}
    for parte in atuais[0].split(";"):
        nome, separador, itens = parte.partition("=")
        exige(separador and nome.strip(), "RAIAS malformada")
        ids.update(item.strip() for item in itens.split(",") if item.strip())

    return ids


def erro_walk(exc):
    raise exc


def pasta_recente(pasta, limite):
    # Confere diretorios e arquivos sem abrir o conteudo dos logs.
    if pasta.stat().st_mtime >= limite:
        return True

    for raiz, dirs, arquivos in os.walk(
        pasta, followlinks=False, onerror=erro_walk
    ):
        for nome in dirs + arquivos:
            caminho = Path(raiz) / nome
            if caminho.lstat().st_mtime >= limite:
                return True
            if caminho.is_symlink() and caminho.stat().st_mtime >= limite:
                return True

    return False


def recentes(ids):
    limite = time.time() - JANELA
    por_nome = defaultdict(list)

    # Convencao logs/<OBRA>: bin/rc_sem_colher.py:229-285.
    with os.scandir(LOGS) as entradas:
        for entrada in entradas:
            if entrada.is_dir():
                por_nome[entrada.name.casefold()].append(Path(entrada.path))

    resultado = set()

    for oid in ids:
        for pasta in por_nome.get(oid.casefold(), ()):
            if pasta_recente(pasta, limite):
                resultado.add(oid)
                break

    return resultado


def mapa_donos():
    resultado = {}
    for linha in DONOS_X1.strip().splitlines():
        numero, nomes = linha.split(" ", 1)
        resultado[int(numero)] = [
            nome.strip() for nome in nomes.split(";")
        ]
    return resultado


def le_donos_explicitos(argumentos):
    # --dono NUMERO_HISTORICO=ID_DA_OBRA_DONA
    resultado = {}

    for argumento in argumentos:
        numero, igual, nome = argumento.partition("=")
        exige(igual and numero.isdecimal() and nome.strip(),
              "Formato de --dono: NUMERO=ID")
        exige(int(numero) not in resultado,
              f"--dono repetido: {numero}")
        resultado[int(numero)] = nome.strip()

    return resultado


def dono_do_veredito(v, donos, explicitos, indice_obras):
    if v.numero in explicitos:
        # Identificacao expressa pela sessao, com ID unico no bloco OBRAS.
        dono = explicitos[v.numero]
        exige(
            len(indice_obras.get(dono, [])) == 1,
            f"Dono explicito ausente ou repetido: {dono}",
        )
        return dono

    nomes = donos.get(v.numero, [])

    if nomes and all(
        H._casa_id_inteiro(nome, v.prova) for nome in nomes
    ):
        return ", ".join(nomes)

    # Aceita um dono literal quando a prova comeca
    # inequivocamente por seu ID, imediatamente seguido da
    # referencia a BACKLOG.md ou de uma separacao de campos.
    encontrados = [
        oid
        for oid, posicoes in indice_obras.items()
        if len(posicoes) == 1
        and oid != v.obra
        and re.match(
            r"^`?" + re.escape(oid)
            + r"`?\s*(?:,\s*`?(?:app/docs/)?BACKLOG\.md:|\s+\|\s+)",
            v.prova,
        )
    ]

    if len(encontrados) == 1:
        return encontrados[0]

    return None


def monta_marca(v, dono):
    exige(
        FONTE.fullmatch(v.fonte) is not None,
        f"Fonte curta fora do formato conhecido: {v.numero}",
    )

    marca = f"{MARCA} [{v.balde}]"

    if v.balde == "ABSORVIDA":
        exige(bool(dono), f"Dono ausente: {v.numero}")
        marca += f" dono: {dono}"

    if v.balde == "SEM PROVA":
        marca += " so volta com caso real pela ENTRADA-DE-OBRA-1112-1620"

    marca += f" prova: {v.fonte}. "

    exige(
        "|" not in marca and "\n" not in marca and "\r" not in marca,
        f"Marca contem separador ou quebra: {v.numero}",
    )
    return marca


def transforma(celulas, marca):
    exige(len(celulas) >= 6, "Linha com celulas insuficientes")

    novas = celulas.copy()
    antigo = celulas[3]
    moveu = len(marca + antigo) > TETO

    if moveu:
        novas[2] = celulas[2] + TRANSFERE + antigo
        novas[3] = marca + PONTEIRO
    else:
        novas[3] = marca + antigo

    exige(len(novas[3]) <= TETO, "A propria marca excede o teto")
    return novas, moveu


def confere(antes, depois, plano, reservadas, permitidas):
    exige(len(antes) == len(depois), "Numero de linhas mudou")

    for i, (velha, nova) in enumerate(zip(antes, depois)):
        if i not in plano:
            exige(velha == nova, f"Linha fora do alvo mudou: {i + 1}")
            continue

        v, marca, moveu = plano[i]
        exige(v.balde in ALVOS, f"Balde indevido: {i + 1}")
        exige(i in permitidas, f"Linha fora do universo: {i + 1}")
        exige(i not in reservadas, f"Linha DIVIDA: {i + 1}")

        a = velha.split("|")
        b = nova.split("|")

        exige(len(a) == len(b), f"Numero de celulas mudou: {i + 1}")

        for j in range(len(a)):
            if j not in {2, 3}:
                exige(a[j] == b[j], f"Outra celula mudou: {i + 1}/{j}")

        if moveu:
            exige(
                b[2] == a[2] + TRANSFERE + a[3]
                and b[3] == marca + PONTEIRO,
                f"Transferencia nao preservou texto: {i + 1}",
            )
        else:
            exige(
                b[2] == a[2] and b[3] == marca + a[3],
                f"Estado anterior nao preservado: {i + 1}",
            )

        exige(len(b[3]) <= TETO, f"Teto excedido: {i + 1}")
        exige(H._item_fechado(b), f"Juiz nao fechou: {i + 1}")

    texto = "".join(depois)
    exige(
        texto.splitlines(keepends=True) == depois,
        "A remontagem modificou a estrutura das linhas",
    )
    return texto.encode("utf-8")


def grava(bruto, st, novo, ids):
    temporario = None

    try:
        fd, nome = tempfile.mkstemp(
            prefix=".BACKLOG.registro-limpo.",
            dir=BACKLOG.parent,
        )
        temporario = Path(nome)

        with os.fdopen(fd, "wb") as arquivo:
            atual = os.fstat(arquivo.fileno())

            if (atual.st_uid, atual.st_gid) != (st.st_uid, st.st_gid):
                os.fchown(arquivo.fileno(), st.st_uid, st.st_gid)

            os.fchmod(arquivo.fileno(), stat.S_IMODE(st.st_mode))
            arquivo.write(novo)
            arquivo.flush()
            os.fsync(arquivo.fileno())

        ativos = recentes(ids)
        exige(
            not ativos,
            f"Obras com atividade superveniente em logs: {sorted(ativos)}",
        )

        # Ultima conferencia imediatamente antes da troca atomica.
        atual, st_atual = foto()
        exige(
            atual == bruto and assinatura(st_atual) == assinatura(st),
            "BACKLOG mudou desde a leitura; apply cancelado",
        )

        os.replace(temporario, BACKLOG)
        temporario = None

    finally:
        if temporario is not None:
            temporario.unlink()


def main():
    parser = argparse.ArgumentParser()
    parser.add_argument("vereditos", type=Path)
    parser.add_argument("--aplicar", action="store_true")
    parser.add_argument("--dono", action="append", default=[])
    args = parser.parse_args()

    registros = le_vereditos(args.vereditos)
    explicitos = le_donos_explicitos(args.dono)
    donos = mapa_donos()

    bruto, st = foto()
    texto = bruto.decode("utf-8")
    linhas = texto.splitlines(keepends=True)
    novas = linhas.copy()

    inicio, fim = limites(linhas)
    indice = indexa(linhas, inicio, fim)

    # O bloco canonico OBRAS comeca antes da secao alvo.
    # Donos podem morar nessa parte anterior.
    # app/docs/BACKLOG.md:722,817-841,1364,2968.
    comecos = [
        i for i, linha in enumerate(linhas)
        if linha.rstrip("\r\n") == H.MARCA_OBRAS
    ]
    exige(len(comecos) == 1, "OBRAS:INICIO ambiguo ou ausente")
    indice_obras = indexa(linhas, comecos[0] + 1, fim)

    raias_e_topo = protegidas(texto)

    # Resolve TODOS os vereditos, inclusive DIVIDA, para impedir
    # colisao entre uma divida e um alvo raspado.
    casas = [candidatas(v.obra, indice) for v in registros]
    numeros = Counter(v.numero for v in registros)
    ids_x1 = Counter(v.obra for v in registros)
    referencias = Counter(i for lista in casas for i in lista)

    reservadas = {
        i
        for v, lista in zip(registros, casas)
        if v.balde == "DIVIDA"
        for i in lista
    }

    casadas = []
    ausentes = []
    repetidas = []

    for v, lista in zip(registros, casas):
        if (
            numeros[v.numero] > 1
            or ids_x1[v.obra] > 1
            or len(lista) > 1
            or any(referencias[i] > 1 for i in lista)
        ):
            repetidas.append(
                (v.numero, v.balde, v.obra, [i + 1 for i in lista])
            )
        elif not lista:
            ausentes.append((v.numero, v.balde, v.obra))
        else:
            casadas.append((v, lista[0]))

    alvos = [(v, i) for v, i in casadas if v.balde in ALVOS]
    ids_alvo = {linhas[i].split("|")[1].strip() for v, i in alvos}
    logs_ativos = recentes(ids_al

[truncado em 20000 de 23535 caracteres]

## 18/12 18:30 · sessao 1379f56790ec · PREVISTO-ZERADO-SEM-GUARDA · construtor · origem=Code

RESUMO: achado | proximo: Code certificar REDs e mutantes | onde: app/ponto/tests/test_previsto_zerado_sem_guarda.py:128

**C13 construída na cópia**, sobre o HEAD `f5abf8fe83a6fbbd1a098621a601764ea54f5dbd`. Diff de 24 arquivos, com 772 inserções e 83 remoções.

- 69 testes sem banco executados com sucesso. [nao verificado]
- Validação sintática dos 24 arquivos e `git diff --check` concluídas.
- Suíte PostgreSQL, execução dos REDs concorrentes, mutantes e hash da 09 em produção [nao verificado]. [nao verificado]

### 1. Ordem das travas — tabela da seção 3 refeita

E = Empresa. C = Colaborador.

| Chamador | Ordem construída | Arquivo e função |
|---|---|---|
| Justificativa individual e lote | E → C → Chamados → Justificativa | `app/ponto/services/justificativa.py:155` |
| Materialização de saída e Resolver | E → C → demais donos | `app/ponto/services/veredito_celula.py:259` |
| Ausência e INSS | E → C → Ausência | `app/ponto/services/ausencia.py:75` |
| Regularização de retorno | E → C → Justificativa | `app/ponto/services/regularizacao.py:89` — `regularizar_turno_orfao` |
| Férias, serviços diretos | E → C → Agendamento/Período | `app/ferias/services.py:700` |
| Edição administrativa de férias | E → C → Agendamento/Período | `app/ferias/views.py:537` — `editar_datas_admin` |
| Avaliação de solicitação | E → C → Solicitação | `app/ferias/views.py:805` — `avaliar_solicitacao` |
| Validação inline | E → C → plantio | `app/chamados/views_cobrar.py:218` — `validar_inline` |
| Fio | E → C → plantio, inclusive irmã `declara_falta` | `app/chamados/services/fio.py:876` — `processar_post_fio` |
| Validação em lote e direta | E → C → plantio | `app/chamados/services/validacao.py:761` e `:1205` |
| Materialização da disputa | E → C → demais donos do plantio | `app/chamados/services/materializacao.py:2498` — `materializar_perguntas_validadas_da_disputa` |
| Comando de validação classe A | E → C → plantio | `app/chamados/management/commands/validar_classe_a.py:125` — `handle` |
| Vínculo direto | E → C → veredito relido → escrita | `app/colaboradores/services/vinculo.py:208` — `executar_vinculo` |
| Wizard/Limbo | E do conjunto → C do conjunto → template | `app/escala/services/cadastro_tipo.py:158` — `salvar_tipo` |
| Callback da frota | Novo atomic → E → C | `app/ponto/portas/celula.py:128` |
| Escala automática | E → C → cálculo do início → template | `app/escala/services/escala_auto_executor.py:101` — `aplicar_no_vinculo` |
| Propagação de feriado | E → C → Posto | `app/colaboradores/services/feriado_do_posto.py:369` |
| Retratação de feriado | E → C → Posto → Chamado | `app/colaboradores/services/feriado_do_posto.py:349` — `aplicar_marca` |
| Alteração de posto e município | E → C → Posto | `app/colaboradores/services/estrutura.py:52` — `_travar_posto_e_donos`, `atualizar_posto`, `definir_municipio_posto` |
| Plano de Folgas | E e C confirmados → vínculo | `app/escala/views_plano_folgas.py:120` — `_travar_correcao` |
| Edição de FK e transferência | E origem/destino → C → Posto relido | `app/colaboradores/views.py:1518` — `transferir_posto` |
| Empresa/Admin | E | `app/colaboradores/services/estrutura.py:19` |
| Aprovação/reabertura mensal | E → C → mensal | `app/ponto/services/fechamento.py:1644`, `:1681`, `:1848` |
| POST TXT | E → C da aprovação automática | `app/folha/views.py:135`, `:223` |
| Comando TXT | E → registro TXT | `app/folha/management/commands/regerar_txt_dominio.py:67` |

A ordem acima foi conferida pelo código. Execução concorrente do grafo completo [nao verificado].

### 2. Demais funções modificadas

| Arquivo::função | Cura |
|---|---|
| `app/colaboradores/services/vinculo.py:88` — `julgar_vinculo` | Recebe o dia da borda para o novo julgamento sob trava. |
| `app/colaboradores/services/vinculo.py:986` — `reavaliar_pela_troca_de_municipio` | Opera com os donos confirmados pela estrutura. |
| `app/colaboradores/services/estrutura.py:69` — `_evento_do_municipio` | Encaminha o conjunto confirmado. |
| `app/escala/services/cadastro_tipo.py:343`, `:375` — `_propagar_regeneracao_template`, `_propagar_futuras_template` | Limitam a propagação aos vínculos confirmados. |
| `app/escala/views.py:645` — `aplicar_folga_calendario` | Limita a aplicação aos donos confirmados. |
| `app/ponto/portas/celula.py:127` — `invalidar_mensal_da_frota` | Aquisição condicionada à escrita. |
| `app/ponto/services/fechamento.py:2110` — `invalidar_fechamento` | A delegação da sonda também pode executar em READ ONLY. |
| `app/chamados/services/competencia_trancada.py:334` — `disparar_no_ato` | Processo externo registrado em `on_commit`. Ramo pequeno executado no ato em `:310`. |

### 3. RED-CERTO e mutantes

Os números abaixo são linhas de `app/ponto/tests/test_previsto_zerado_sem_guarda.py`, salvo indicação expressa. Motivos esperados dos REDs e execução dos mutantes [nao verificado].

| Item | RED | Mutante e motivo da falha |
|---|---|---|
| 1 — Chamados | `:914`, `:924`, `:939`, `:948`, `:964`, `:976` | Restaurar C antes de E em cada porta. A validação ou a materialização chega à aquisição de Empresa com C registrado, ou deixa de demonstrar a espera exigida. |
| 1 — Férias | `:1074`, `:1092` | Retirar a aquisição da borda administrativa. Agendamento ou Solicitação aparece travado antes da Empresa. |
| 1 — Regularização | `:1111` | Recolocar a trava após a Justificativa. O primeiro escritor antecede E. |
| 1 — Posto e feriado | `:589`, `:592`, `:595` | Restaurar Posto antes de E/C. A espera ocorre em ordem incorreta ou deixa de ocorrer. |
| 1/2 — Escala automática | `:556`, `:559` | Calcular o início e derivar o template antes da aquisição. Com a mudança de corte na frente, o início resulta em 21/11 em vez de 25/10. |
| 2 — Transferência | `:491` | Consumir a Empresa antiga do Posto de destino. A FK persistida diverge da Empresa relida. |
| 2 — Vínculo | `:514` | Consumir o veredito anterior à espera. A vigência que passou a estar abaixo do piso seria escrita. | [nao verificado]
| 2 — Wizard/calendário | `:751`, `:758` | Retirar os filtros do conjunto confirmado. Um vínculo de PK inferior, que entrou depois da confirmação, passa a ser alcançado. |
| 3 — Sonda | `:258` | Restaurar a aquisição incondicional na frota ou no derivado. A transação READ ONLY recusa o bloqueio ou a contagem resulta incorreta. |
| 4 — Tranca | `:1454` | Executar `iniciar_processo()` imediatamente. `Popen` ocorre antes do commit ou durante o ato revertido. | [nao verificado]
| 5 — Teste sem banco | `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:332` | Retirar `travar_colaboradores_do_evento` do módulo simulado. Falha pelo import ausente, antes das asserções originais. |

**Falsos verdes da c12 enfrentados**

- Callback com fatos em 22/09 e 15/10, nas duas precedências, exigindo invalidação efetiva, encerramento e trilha. `app/ponto/tests/test_previsto_zerado_sem_guarda.py:849`, `:855`, `:862`.
- Reentrega exige novo registro vigente, autoria, `reexportacao`, trilha `export_txt` e preservação integral do mensal. Mutante de retorno antecipado com HTTP 200 deve cair. `app/ponto/tests/test_previsto_zerado_sem_guarda.py:1510`.
- Plano cruza transferência nas duas precedências e confere a lavra persistida. Mutante que restaura a aquisição pela FK antiga deve cair. `app/ponto/tests/test_previsto_zerado_sem_guarda.py:1398`, `:1401`.
- Primeiro ato com `statement_timeout` conferido, segundo backend com limite próprio e encerramento da thread antes do teardown. `app/ponto/tests/test_previsto_zerado_sem_guarda.py:128`.

### 4. Compatibilidade e consumidores

A execução sem banco encontrou módulos simulados que precisavam conhecer a nova aquisição. Foram ajustados preservando as asserções existentes.

| Teste executado | Referência | [nao verificado]
|---|---|
| Razão da sobra | `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:96` |
| Cadastro futuro | `app/ponto/tests/test_cadastro_futuro_sem_banco.py:393` |
| Fio K6 | `app/chamados/tests/test_fio_k6_sem_banco.py:29` |
| Saída noturna | `app/chamados/tests/test_saida_noturna_c45_sem_banco.py:136` |

Também foi adaptado o teste preexistente de competência grande para conferir o disparo pós-commit. `app/chamados/tests/test_competencia_trancada.py:85`. Execução com banco [nao verificado].

**Quem mais lê o que mudou**

- Wizard e Limbo consomem `salvar_tipo`. `app/escala/views_wizard.py:108`, `app/chamados/services/limbo_folgas.py:92`.
- Regularização de retorno tem consumidores HTML e API. `app/ponto/views.py:3523`, `app/api/views.py:2878`, `app/api/views_core.py:1164`.
- A sonda READ ONLY consome `invalidar_mensal_da_frota`. `app/scripts/medir_custo_frota_razao.py:44`, `:55`.
- Prontidão, projeções vencidas, ausência sem fim, retrato e REGEN consomem os carimbos protegidos. `app/folha/export.py:1221`, `app/ponto/services/fechamento.py:2151`, `app/ponto/services/ausencia.py:177`, `app/folha/retrato_folha.py:1480`, `app/ponto/portas/regen_exportada.py:158`.

### 5. PRONTO

A edição real do vínculo tem prova preparada de preservação da linha inteira e do hash da 09, com alteração efetiva do vínculo e invalidação da competência livre. Mutante: remover o veto de `invalidar_previsto`. `app/ponto/tests/test_previsto_zerado_sem_guarda.py:230`, `app/ponto/services/fechamento.py:2071`.

**Certificação do PRONTO pendente do Code e do opus verificador.** PostgreSQL, REDs concorrentes, mutantes e hash real da 09 [nao verificado].

**LEI-AKITA** — Single Writer Principle (escritor único), Policy Enforcement Point (porta do pai) e Clock Injection (hoje da borda). `app/docs/GLOSSARIO.md:12`, `:20`, `:33`.

## 18/12 18:29 · sessao 9d4ff0bf67e2 · REGISTRO-LIMPO-1812-1825 · verificador · origem=Code

RESUMO: vermelho | proximo: ajustar o arquivo e comprovar as 26 baixas pela L-118 | onde: app/docs/LEIS.md:141

**A. Conferência**

- Os números 592, 178, 110, 33, 229, 74 e 42 coincidem com x_3. A recontagem original permanece [nao verificado]. A soma dos quatro baldes fecha em 363.
- Confirmados na cópia os 242 pendentes, sendo 108 de tela, 123 de portas e 11 de feriado/prazo. `app/core/juizes.py:387,494,770,1073`.
- A tabela histórica contém 278. A diferença de 36 confere. Os 105 válidos, 26 superados e 111 inconclusivos permanecem classificações do laudo [nao verificado]. `app/docs/BACKLOG.md:2978`.

**B. Escopo**

- A interpretação sobre o construtor da O31 cabe no aval. A baixa foi expressamente autorizada no terceiro pedaço, sujeita à L-118. A proibição de construtores das dívidas continua valendo. `app/docs/LEIS.md:141`.
- A peneira deve medir pela função real, por competência, incluindo exatamente 10 colaboradores e casos com exportação errada na decisão. `CLAUDE.md:233–239`, `app/docs/CORTES.md:717`.
- O prefixo terminal proposto funciona. `ARQUIVADA` isoladamente não é reconhecida. `bin/hook_stop_fila1.py:66,157–177`.

**C. Divergências com a lei viva**

- **L-109:** prefixar preservando integralmente o estado antigo viola o teto de 300 caracteres em linhas como `app/docs/BACKLOG.md:2357`. Preservar a história no RELATO resolve. `app/docs/LEIS.md:137`.
- **L-118:** os 26 ainda carecem de comprovação individual. TELA-55, classificado como superado em x_4, está expressamente registrado como tela ainda não curada. `app/core/juizes.py:898–900`.
- Encontrar smoke no código também é insuficiente. A condição exige clique efetivo, e o censo aceita correspondência textual de rota. `app/core/juizes.py:1065–1071`, `app/core/portas_da_tela.py:151`.
- x_2 acerta ao conservar os pendentes sem prova de saída. Deve também registrar a pergunta no topo do RELATO quando ocorrer condição ambígua, universo vazio ou número fora da condição. `app/docs/LEIS.md:141`.

**D. PRONTO verificável**

- 363 marcas terminais com balde e prova, preservando a história. `bin/hook_stop_fila1.py:157–177`.
- 229 decisões individuais medidas e registradas, respeitando o teto de 25 linhas por marco. `CLAUDE.md:233–239`, `app/docs/LEIS.md:157`.
- 111 conclusões e 26 baixas comprovadas, saldo esperado de 216 na base atual. Conferência por arquivo e impressão, contador de saída, teste que morde e reversão. `app/core/registro_baixa.py:84–104`, `app/core/juizes.py:1516`, `app/docs/LEIS.md:141`.

Impacto financeiro e medições de frota [nao verificado]. Isso impede declarar o PRONTO, conforme `app/docs/LEIS.md:141` e `CLAUDE.md:233–239`.

**perguntas de lei: 0** — a L-118 resolve o procedimento e determina quando uma pergunta individual deve subir. `app/docs/LEIS.md:141`.

## 18/12 18:28 · sessao 26074191036f · - · - · origem=Ronald (tmux)

- A marca `**FECHADA** ARQUIVADA 18/12 ...` satisfaz o juiz e o regex usado pelo selo. `bin/hook_stop_fila1.py:59-67,174-188`, `bin/tests/test_hook_estado_e_a_coluna.sh:94-104`.
- Obras marcadas deixam a lista andável, entram na lista das que não andam e saem da lista de travas. `bin/hook_stop_fila1.py:297-324,399-434`.
- O disjuntor deixa de exigir censo para obras retiradas da fila viva. `bin/disjuntor.py:3273-3284,3888-3890`.
- O vigia pode considerar satisfeita a dependência de outra obra mesmo fora de RAIAS. `bin/rc_sem_colher.py:643-645,663-675`.
- O painel de interrompidas passa a considerar a obra encerrada, descontando-a das abertas ou antigas. Mover integralmente o estado anterior para descrição pode retirá-la também do universo histórico. `bin/interrompidas_estado.py:105-135`, `bin/gerar_estado.py:218-235`.
- O handoff retira obras fechadas dos avais não cumpridos, da raia do contrato 20 e das travas. `bin/handoff_sessao.sh:180-188,224-231,309-314`.
- O resumo BACKLOG-TOPO mantém predicado próprio e pode continuar exibindo obras arquivadas como abertas. `bin/gerar_backlog_topo.py:6,18-32`.
- O fabricante tem filtro próprio que reconhece `fechad` somente no escalonamento de item sem `livre`. Preservar `livre` na célula pode conservar elegibilidade. `bin/fabricante_alvo.py:255-280`.
- O teto de 300 está na L-109 e no escritor. `app/docs/LEIS.md:137`, `bin/backlog_estado.py:22,52-55`. Nenhum outro enforcement do teto encontrado na busca textual.

## 18/12 18:28 · sessao 246286af36c7 · - · - · origem=Ronald (tmux)

- RAIAS viva está no comentário com carimbo igual a ORDEM-VIVA-TOPO. O leitor divide as raias por `;`, `=` e `,`, preservando IDs inteiros. `app/docs/BACKLOG.md:8-17`, `bin/rc_sem_colher.py:166-170,679-699,828-857`.
- A convenção de pasta é `logs/<OBRA>`, com janela de 24 horas. Recomendo verificar metadados da pasta e descendentes, inclusive arquivos alterados em diretórios antigos. A atividade atual permanece [nao verificado]. `bin/rc_sem_colher.py:229-285`.
- Existem donos nomeados antes da seção alvo, como O-OUTBOX e E4D-CONTRATO-ROTA-B. `app/docs/BACKLOG.md:818,841,1364`.
- Alguns donos são descritos por aliases ou destino administrativo, exigindo tratamento explícito. `app/docs/BACKLOG.md:995,2191,2244,2617`.
- O campo fonte do anexo fornece a referência curta adequada, com validação estrita do padrão de nomes dos anexos. A correspondência integral dos vereditos permanece [nao verificado].

## 18/12 18:28 · sessao b54570d7714e · - · - · origem=Ronald (tmux)

- **Teto:** `bin/backlog_estado.py:22,51-55` recusa estados acima de 300 caracteres, incluindo espaços externos. `app/docs/LEIS.md:137` registra que o escritor é opcional e que inexiste selo de comprimento sobre o BACKLOG. A busca no código confirmou apenas esse medidor.
- **Preservação:** recomendo manter o estado antigo integral após a marca e contabilizar os excessos como exceções ao teto. Mover o estado para a descrição afeta os leitores de `bin/interrompidas_estado.py:105-125` e `bin/gerar_backlog_topo.py:22-31`.
- **Tabela:** `app/docs/BACKLOG.md:1364-1367`, encerrada em `:2968`. A forma heterogênea das linhas está documentada em `:1824`.
- **Raias e atividade:** `bin/rc_sem_colher.py:170,679-689` identifica a raia vigente. `:229-267` utiliza mtimes das pastas e arquivos de obras.
- **Selo do fechamento:** `bin/tests/test_hook_stop_borda.sh:167-182,651` verifica o veredito canônico de fechamento e parada.
- **Concorrência:** `bin/backlog_estado.py:59-60` escreve diretamente. Comparar o conteúdo imediatamente antes de `os.replace` reduz o risco de sobrescrever alterações concorrentes. A exclusão mútua com outros escritores está [nao verificado].

## 18/12 18:14 · sessao e050b9215027 · AUDITA-REGISTROS · leitura · origem=Code

RESUMO: achado | proximo: priorizar as 74 dívidas de dinheiro e concluir as 42 sem prova | onde: app/docs/BACKLOG.md:1369–2964

## 1. Script de consolidação

Recebe os caminhos de `x_1` a `x_9`, nessa ordem. Aplica os critérios específicos das 11 sondas, preserva a obra que recebeu cada absorção e imprime os vereditos individuais com sua fonte.

O argumento opcional `--universo` aceita um arquivo com os números de linha de um censo independente. Sem ele, o universo é a união das linhas dos seis lotes.

Sintaxe, leitura de tabela e regras das dez sondas completas conferidas em memória. Execução sobre os arquivos originais dos anexos [nao verificado].

```python
import argparse
import ast
import re
import unicodedata
from collections import Counter, defaultdict
from dataclasses import dataclass, replace
from pathlib import Path

BALDES = ("FEITA", "ABSORVIDA", "DIVIDA", "MORTA", "SEM PROVA")


@dataclass(frozen=True)
class Registro:
    linha: int
    obra: str
    balde: str
    dinheiro: str
    prova: str
    fonte: str


def normalizar(texto):
    return "".join(
        c for c in unicodedata.normalize("NFD", texto.upper())
        if unicodedata.category(c) != "Mn"
    )


def ler_tabela(caminho, texto):
    registros = []
    na_tabela = False

    for pos, linha in enumerate(texto.splitlines(), 1):
        if re.match(r"^\s*\|\s*BACKLOG linha\s*\|", linha, re.I):
            na_tabela = True
            continue

        if not na_tabela:
            continue

        if not linha.strip().startswith("|"):
            break

        colunas = [
            c.strip()
            for c in linha.strip().strip("|").split("|")
        ]

        if not colunas[0].isdigit():
            continue

        if len(colunas) < 5:
            raise ValueError(f"Tabela incompleta em {caminho}:{pos}")

        numero, obra, rotulo, prova, dinheiro = colunas[:5]
        tipo = normalizar(rotulo).split("—", 1)[0].strip()
        balde = "SEM PROVA" if tipo == "SONDA" else tipo

        if balde not in BALDES:
            balde = ""

        if balde == "ABSORVIDA" and "—" in rotulo:
            prova = rotulo.split("—", 1)[1].strip() + " | " + prova

        registros.append(Registro(
            int(numero), obra, balde, normalizar(dinheiro),
            prova, f"{caminho}:{pos}"
        ))

    if not registros:
        raise ValueError(f"Tabela ausente em {caminho}")

    return registros


def total_declarado(texto):
    m = re.search(
        r"^\s*\|\s*\**TOTAL\**\s*\|\s*\**(\d+)\**\s*\|",
        texto, re.I | re.M
    )
    return int(m[1]) if m else None


def decidir(n, u, r):
    # Critérios publicados nas respectivas linhas de x_9_sonda.txt. [nao verificado]
    # A leitura incompleta é descartada antes desta função.
    if u <= 0:
        return "SEM PROVA", ""

    if n == 1462 and u == 7 and r[:3] == (0, 0, 0):
        return "MORTA", ""

    if n == 1622 and u == 1:
        return ("FEITA" if r[0] == 0 else "DIVIDA"), ""

    if n == 1674 and r[0] == 0:
        return "MORTA", ""

    if n == 1795 and r[0] > 0:
        return "FEITA", ""

    if n == 1837 and r[0] == 0:
        return "MORTA", ""

    if n == 1914:
        if u == 2 and r[0] == 2:
            return "MORTA", ""
        if r[1] > 0:
            return "DIVIDA", ""

    if n == 1923:
        if r[1] == 0:
            return "MORTA", ""
        if r[3] > 0:
            return "DIVIDA", ""

    if n == 2118 and u == len(r) == 4 and all(c[3] == 1 for c in r):
        return "ABSORVIDA", "FERIADO-UM-JUIZ"

    if n == 2573:
        return ("DIVIDA" if r[3] > 0 else "FEITA"), ""

    if n == 2578:
        if r[1] > 0:
            return "DIVIDA", ""
        if r[0] > 0 and r[1] == 0:
            return "FEITA", ""

    if n == 2753:
        if r[1] == r[2] == 0:
            return "FEITA", ""
        if (
            r[1] == r[3] == r[4] == r[5] == 1
            and r[2] == r[6] == r[8] == r[9] == 0
        ):
            return "DIVIDA", ""

    return "SEM PROVA", ""


def aplicar(registros, final, universo, nome):
    grupos = defaultdict(list)

    for reg in registros:
        grupos[reg.linha].append(reg)

    conflitos = []

    for n, grupo in sorted(grupos.items()):
        if n not in universo:
            print("FORA DO UNIVERSO", n, nome)
            continue

        chaves = {
            (
                r.obra,
                r.balde,
                r.dinheiro if r.balde == "DIVIDA" else ""
            )
            for r in grupo
        }

        if len(chaves) > 1:
            conflitos.append(
                (n, [(r.balde, r.fonte) for r in grupo])
            )
            final[n] = replace(
                grupo[0], balde="SEM PROVA",
                prova="Conflito na mesma precedência"
            )
        else:
            final[n] = grupo[0]

    print("CONFLITOS", nome, conflitos)


def main():
    parser = argparse.ArgumentParser()
    parser.add_argument(
        "anexos", nargs=9, type=Path,
        help="x_1 a x_9, nessa ordem"
    )
    parser.add_argument(
        "--universo", type=Path,
        help="Opcional: IDs do BACKLOG, um por linha"
    )
    args = parser.parse_args()

    lotes, segundas, contagem_declarada = [], [], []

    for i, caminho in enumerate(args.anexos[:8], 1):
        texto = caminho.read_text(encoding="utf-8-sig")
        regs = ler_tabela(caminho, texto)

        if i <= 6:
            lotes.extend(regs)
            declarado = total_declarado(texto)
            contagem_declarada.append(declarado)

            print(
                "LOTE", i,
                "declarado", declarado,
                "lido", len(regs),
                dict(Counter(r.balde for r in regs))
            )
        else:
            segundas.extend(regs)

    ids_lotes = Counter(r.linha for r in lotes)
    universo = set(ids_lotes)

    if args.universo:
        universo = {
            int(l) for l in args.universo.read_text().splitlines()
            if l.strip()
        }

    print(
        "DUPLICADAS NOS LOTES",
        {n: c for n, c in ids_lotes.items() if c > 1}
    )
    print(
        "UNIVERSO SEM LINHA NOS LOTES",
        sorted(universo - ids_lotes.keys())
    )

    if all(n is not None for n in contagem_declarada):
        print(
            "UNIVERSO DECLARADO", sum(contagem_declarada),
            "DIFERENCA PARA IDS UNICOS",
            sum(contagem_declarada) - len(ids_lotes)
        )

    final = {}
    aplicar(lotes, final, universo, "lotes")
    aplicar(segundas, final, universo, "segunda passada")

    caminho = args.anexos[8]
    ocorrencias = ids_lotes + Counter(r.linha for r in segundas)
    sondas = []

    for pos, linha in enumerate(
        caminho.read_text(encoding="utf-8-sig").splitlines(), 1
    ):
        if not linha.startswith("LINHA "):
            continue

        m = re.fullmatch(
            r"LINHA (\d+) \| universo=(\d+) \| nao_lidos=(\d+)"
            r" \| resultado=(.*?) \| criterio=(.*)", linha
        )

        if not m:
            raise ValueError(f"Sonda malformada em {caminho}:{pos}")

        n, u, nao_lidos = map(int, m.groups()[:3])
        ocorrencias[n] += 1

        if nao_lidos:
            print("SONDA SEM DECISAO", n, "nao_lidos", nao_lidos)
            continue

        if n not in final:
            print("SONDA SEM VEREDITO ANTERIOR", n)
            continue

        balde, destino = decidir(n, u, ast.literal_eval(m[4]))
        sondas.append(replace(
            final[n],
            balde=balde,
            prova=f"{destino} | {linha}",
            fonte=f"{caminho}:{pos}"
        ))

    aplicar(sondas, final, universo, "sonda")

    print(
        "REPETIDAS EM TODAS AS PASSADAS",
        {n: c for n, c in sorted(ocorrencias.items()) if c > 1}
    )
    print(
        "OCORRENCIAS ADICIONAIS",
        sum(c - 1 for c in ocorrencias.values())
    )

    validos = {
        n: r for n, r in final.items() if r.balde in BALDES
    }
    contagem = Counter(r.balde for r in validos.values())

    for balde in BALDES:
        print(balde, contagem[balde])

    print("TOTAL", sum(contagem.values()), "UNIVERSO", len(universo))
    print("SEM VEREDITO", sorted(universo - validos.keys()))
    print(
        "SEM PROVA",
        sorted(n for n, r in validos.items() if r.balde == "SEM PROVA")
    )
    print(
        "DIVIDAS POR DINHEIRO",
        dict(Counter(
            r.dinheiro for r in validos.values() if r.balde == "DIVIDA"
        ))
    )

    for n, r in sorted(validos.items()):
        print(
            n, r.obra, r.balde, r.dinheiro, r.fonte, r.prova,
            sep=" | "
        )


if __name__ == "__main__":
    main()
```

## 2. Contagem consolidada

| Balde | Seis lotes | Após segunda passada | Final após sonda |
|---|---:|---:|---:|
| Feita sem marca | 169 | 174 | **178** |
| Absorvida | 99 | 110 | **110** |
| Dívida real | 225 | 228 | **229** |
| Morta | 31 | 31 | **33** |
| Sem prova | 68 | 49 | **42** |
| **Total** | **592** | **592** | **592** |

Fonte — vereditos dos seis lotes referentes a `app/docs/BACKLOG.md:1369–2964`, segundas passadas e `x_9_sonda.txt:3–13`.

### Fechamento por lote

| Lote | Feita | Absorvida | Dívida | Morta | Sem prova | Total final |
|---|---:|---:|---:|---:|---:|---:|
| 1 | 43 | 14 | 28 | 5 | 9 | 99 |
| 2 | 27 | 23 | 36 | 3 | 10 | 99 |
| 3 | 25 | 24 | 37 | 8 | 5 | 99 |
| 4 | 21 | 20 | 47 | 5 | 6 | 99 |
| 5 | 33 | 15 | 42 | 4 | 5 | 99 |
| 6 | 29 | 14 | 39 | 8 | 7 | 97 |
| **Total** | **178** | **110** | **229** | **33** | **42** | **592** |

**Fecha integralmente com o universo declarado de 592**, composto por cinco lotes de 99 e um de 97. Os intervalos correspondentes estão em `app/docs/BACKLOG.md:1369–1890,1905–2179,2180–2356,2357–2554,2562–2734,2735–2964`.

- Duplicadas entre os seis lotes — **0**.
- Conflitos entre lotes — **0**.
- Linhas do universo declarado sem veredito — **0**.
- Releituras — 63 linhas na segunda passada, das quais 11 também tiveram sonda. São 74 ocorrências adicionais esperadas.
- Cinco obras SEM PROVA do lote 3 ficaram sem segunda passada — `app/docs/BACKLOG.md:2220,2247,2308,2310,2344`.
- Completude do recorte original do cemitério perante um censo independente [nao verificado].

### Aplicação da sonda

| Linha | Resultado decisivo | Balde final | Fonte |
|---:|---|---|---|
| 1462 | Universo 7, primeiros três contadores zerados | Morta | `x_9_sonda.txt:3` |
| 1622 | Delta zero | Feita | `x_9_sonda.txt:4` |
| 1674 | 103 aceites sem folga | Sem prova | `x_9_sonda.txt:5` |
| 1795 | Um caso autorizável | Feita | `x_9_sonda.txt:6` |
| 1837 | 8.005 dias sem carimbo | Sem prova | `x_9_sonda.txt:7` |
| 1914 | Dois chamados terminais | Morta | `x_9_sonda.txt:8` |
| 1923 | 12 não lidos | Sem prova, preservado | `x_9_sonda.txt:9` |
| 2118 | Dois concordantes dos quatro casos | Sem prova | `x_9_sonda.txt:10` |
| 2573 | Universo 3.655, sem dono zero | Feita | `x_9_sonda.txt:11` |
| 2578 | Uma divergência comprovada | Dívida | `x_9_sonda.txt:12` |
| 2753 | Viva zero, trancada zero | Feita | `x_9_sonda.txt:13` |

### As 42 linhas finais SEM PROVA

Os números abaixo são linhas de `app/docs/BACKLOG.md`.

- Lote 1 — 1459, 1569, 1663, 1674, 1794, 1815, 1826, 1832, 1837.
- Lote 2 — 1909, 1923, 2044, 2058, 2077, 2118, 2150, 2152, 2153, 2174.
- Lote 3 — 2220, 2247, 2308, 2310, 2344.
- Lote 4 — 2357, 2461, 2488, 2522, 2537, 2541.
- Lote 5 — 2563, 2581, 2603, 2631, 2640.
- Lote 6 — 2836, 2852, 2902, 2909, 2913, 2916, 2918.

## 3. As 229 dívidas reais

A coluna **linha** refere-se a `app/docs/BACKLOG.md`. Os sítios de prova são os dos anexos vencedores pela precedência. A conferência independente de dez deles está na seção 5. Efeito financeiro efetivo em produção [nao verificado].

### Dinheiro — SIM (74)

| Linha | Obra | Sítio de prova |
|---:|---|---|
| 1369 | PAR-NAO-ADJACENTE | `app/escala/utils.py:473–481` |
| 1402 | BUG-8792 | `app/folha/export.py:169–186` |
| 1522 | K6-SITIOS-FORA-DO-CARTORIO | `app/ponto/signals.py:293–312`, `app/chamados/models.py:2672–2691` |
| 1549 | O67b | `app/relatorios/pdf_espelho.py:448,615–620,696–706` |
| 1550 | O68 | `app/ponto/motor_calculo_v2.py:594–623` |
| 1553 | O70 | `app/escala/alimentacao.py:280–298` |
| 1593 | SITUACAO-E-LAMPADA | `app/folha/export.py:930` |
| 1706 | CARIMBO-SEM-VIGENCIA | `app/ponto/services/cartorio.py:500–514,584–587` |
| 1787 | O304 | `app/ponto/calculador/regras.py:278–284` |
| 1828 | CADASTRO-DE-CCT-SEM-CARTORIO | `app/docs/BACKLOG.md:1828`, `app/core/services/aplicacao_convencao.py:123–156` |
| 1930 | ATA-X-TURNO-PAUSA | `app/escala/utils.py:599–605` |
| 1941 | VINCULO-DE-HOJE-FORA-DO-CENSO | `app/ponto/turnos.py:2552,2571` |
| 2079 | V3-ALIMENTACAO-VAZIA | `app/ponto/calculador/alimentacao.py:530–549`, `app/ponto/services/dia_pago.py:344–353` |
| 2091 | MODO-COMUM-PASSE-LIVRE-PELO-DIA | `app/core/constants.py:13–18` |
| 2135 | REG-EXTERNA-FATO-DE-CHAO | `app/chamados/services/regularizacao_ext.py:67–72` |
| 2137 | NOTURNO-A-ACHADOS-OPUS-V10B | `app/ponto/motor_calculo_v2.py:2663` |
| 2139 | PARTIDO-HE-NOTURNA-SAIDA-BRUTA | `app/ponto/motor_calculo_v2.py:1138–1143,3190–3208` |
| 2141 | INTERVALO-12X36-PAUSA-ENTRE-PARES | `app/ponto/motor_calculo_v2.py:3072–3092` |
| 2151 | E1-PREVISAO-24H | `app/escala/models.py:645–669,1911–1919` |
| 2155 | E1-INTERMITENTE-PAR-LONGO | `app/ponto/turnos.py:1440–1453` |
| 2163 | MESA-VALIDA-SEM-BATIDA | `app/chamados/services/validacao.py:862–886,912–913` |
| 2170 | PORTA-DO-RESOLVER-CONFERE-OFERTA | `app/ponto/services/veredito_celula.py:372–385`, `app/colaboradores/services/calendario.py:96` |
| 2184 | CDV-D3-SAVE-INTEGRAL | `app/colaboradores/services/colaborador.py:152–160` |
| 2193 | [nome]-PRECEDENCIA-FERIADO-EDITADA | `app/ponto/precedencia.py:358–383` |
| 2195 | [nome]-VIEW-EMPRESAS-VISIVEIS | `app/ponto/views.py:3702–3736` |
| 2196 | [nome]-BOTAO-EM-FOLGA-DA-ESCALA | `app/colaboradores/services/calendario.py:871–873` |
| 2197 | FERIADO-VINCULO-CHAVE-PELA-TELA | `app/colaboradores/views.py:428–480` |
| 2198 | FERIADO-MARCA-DO-POSTO-NO-POST | `app/colaboradores/views.py:898–930` |
| 2200 | P4-SYNC-FERIADO | `app/colaboradores/management/commands/sincronizar_feriado_admin.py:45–73` |
| 2235 | REGENERA-TOMA-CELULA-DE-OUTRO-VINCULO | `app/ponto/portas/celula.py:343–357` |
| 2236 | FERIADO-PREVISTO-EM-SEM-RECORTE | `app/ponto/services/fechamento.py:2019–2025` |
| 2239 | FERIADO-NASCER-ACHADOS-V1 | `app/colaboradores/services/feriado_do_posto.py:209–224` |
| 2240 | FERIADO-NASCER-ACHADOS-V2 | `app/colaboradores/services/vinculo.py:1163–1177` |
| 2241 | PONTA-ACHADOS-OPUS-V4 | `app/ponto/services/ponta_pequena.py:83–107` |
| 2254 | LASTRO-FAIXA-SEM-DEFAULT | `app/ponto/precedencia.py:52–79` |
| 2266 | FOLHA-JULGA-DIA-ORFAO-COL741 | `app/ponto/services/fechamento.py:1045–1084` |
| 2311 | ABONO-LE-O-CATALOGO | `app/ponto/services/dia_pago.py:423–431`, `app/ponto/catalogo/ausencias.py:92–93` |
| 2328 | PAUSA-INTERNA-NO-PARTIDO | `app/ponto/motor_calculo_v2.py:3199–3205` |
| 2330 | PAR-RELAMPAGO-ACHADOS-OPUS-2611 | `app/ponto/turnos.py:3170–3184`, `app/folha/export.py:599–618` |
| 2350 | E1C-LIMITE-COMERCIAL | `app/ponto/motor_calculo_v2.py:3676–3699` |
| 2358 | FDS-C6-ESC12-SAIDA-NA-PAUSA | `app/ponto/turnos.py:1363–1372` |
| 2405 | INVENTARIO-CLASSES-SEM-OBRA-T2 | `app/ponto/turnos.py:1363–1372`, `app/folha/tests/test_inventario_competencia.py:556–581` |
| 2410 | RELAVRA-11-DOS-50 | `app/ponto/management/commands/recalcular_fechamento.py:57–98,130–151` |
| 2416 | E4D-CONTRATO-ATO-FUTURO | `app/chamados/models.py:4954–4957,5237–5261` |
| 2475 | INVALIDAR-PREVISTO-ALCANCA-EXPORTADA | `app/ponto/services/fechamento.py:2019–2025` |
| 2512 | PORTA-EXPORT-FOTO-NAO-INVALIDA | `app/folha/porta_export.py:1381–1407` |
| 2536 | V2-I2-FILA | `app/ponto/motor_calculo_v2.py:1127–1144` |
| 2562 | E1-FILA-V2-3-A-6 | `app/chamados/juizes.py:921` |
| 2565 | E1-FILA-V2-2-OUTRAS-PORTAS | `app/chamados/services/materializacao.py:2367` |
| 2596 | E4B-FILA-OPUS-C14 | `app/chamados/management/commands/backfill_fio_morto_e4b.py:266` |
| 2606 | REGULARIZAR-TRAVA-PELO-DIA | `app/chamados/services/regularizacao_ext.py:118` |
| 2691 | BO-0611-05-RESTO-DA-CLASSE | `app/api/views_core.py:669`, `app/static/pwa.js:158` |
| 2692 | TRIAGEM-OFFLINE-SEM-CAMERA | `app/templates/ponto/triagem/apto.html:253` |
| 2693 | APP-MENSAGENS-MSG-0 | `app/api/views.py:1946`, `app/ponto/views.py:1679` |
| 2695 | APP-MENSAGENS-BECO-ACEITE-AGENDA | `app/chamados/views.py:495`, `app/escala/services/agenda.py:39` |
| 2699 | B5-F4-DONA-DO-PROTESTO | `app/ponto/services/cartorio.py:500`, `app/ponto/portas/celula.py:1865` |
| 2700 | GUARDA-09-TODO-ESCRITOR | `app/ponto/services/dia_pago.py:684–713` |
| 2702 | FERIADO-L097-FILA-OPUS-FINAL | `app/ponto/motor_calculo_v2.py:1585`, `app/ponto/services/he_pendente_lavrado.py:175,211` |
| 2708 | DATA-EVENTO-CRU | `app/chamados/services/validacao.py:820` |
| 2711 | BATIDA-DEDUP-RESIDUOS | `app/ponto/registro_batida.py:198–219` |
| 2718 | TRIAGEM-OFFLINE-FILA | `app/static/pwa.js:117,145–158` |
| 2725 | ABSOLVIDA-PELA-FOLGA | `app/chamados/management/commands/migrar_data_evento_dia_do_turno.py:169` |
| 2744 | REVERTER-IDA-TRILHA-FRACA | `app/ponto/management/commands/aplicar_col900.py:207–213,236–254` |
| 2780 | PLANTIO-SILENCIO-SEM-DIA | `app/chamados/services/disputa_emissao.py:453–457` |
| 2782 | PWA-FILA-OFFLINE-400 | `app/static/pwa.js:166–173`, `app/templates/ponto/bater_ponto_v2.html:366–381` |
| 2788 | O10-B-FILA | `app/ponto/portas/celula.py:710–727` |
| 2799 | H12H06-B-FILA-OPUS | `app/ponto/services/efeito_ausencia.py:48,55`, `app/ponto/services/credito_parcial.py:30` |
| 2830 | FAIXA-NO-CADASTRO | `app/ponto/precedencia.py:52–79` |
| 2832 | LASTRO-FILA-PREVERIF-C11 | `app/escala/services/semana_do_posto.py:177–179` |
| 2837 | O10-C | `app/ponto/portas/celula.py:813–842` |
| 2840 | RELOGIO-NA-BORDA | `app/escala/signals.py:67,119`, `app/colaboradores/services/pos_vinculo.py:62` |
| 2841 | RELOGIO-NA-BORDA-OPUS-C5E | `app/colaboradores/services/vinculo.py:768,780` |
| 2844 | TIPO-ATA-12-CHAVES-B | `app/ponto/services/cartorio.py:744–756,780` |
| 2845 | TIPO-DNA-9-CHAVES | `app/ponto/management/commands/gerar_celulas.py:68–69` |

### Dinheiro — NÃO (155)

| Linha | Obra | Sítio de prova |
|---:|---|---|
| 1370 | O261-E-F2-FILA | `app/chamados/models.py:3975,4119` |
| 1371 | O261-E-F2-FILA-V2 | `app/chamados/tests/test_o261e_f2_ramo_e_i20.py:12,157–163` |
| 1382 | O238 | `app/ponto/portas/regen_exportada.py:37,309–310` |
| 1548 | O67 | `app/templates/ponto/espelho.html:206–207` |
| 1623 | O172 | `app/ponto/services/cartorio.py:500–514` |
| 1641 | O190 | `bin/vigia_arvore.sh:72–89` |
| 1652 | O201 | `app/ponto/tests/test_contract_juiz_fechamento.py:59–62` |
| 1695 | RETRATO-PDF-HORA-DA-GERACAO | `app/relatorios/pdf_base.py:145,151` |
| 1701 | [nome]-HE-NAO-POR-MINUTO | `app/ponto/portas/he.py:521–550` |
| 1718 | Q-VIVAS-LEITORES-SEM-JUIZ | `app/chamados/services/janela_colab.py:61–66` |
| 1732 | O137-8932-ENTERRAR | `app/folha/export.py:165,193,201–205` |
| 1783 | O300 | `app/ponto/calculador/periodo.py:510–517` |
| 1788 | O305 | `app/ponto/calculador/periodo.py:663` |
| 1803 | L7-AJUDA-DA-REGUA-CCT | `app/templates/core/config/aplicacoes.html:35–36` |
| 1807 | NOME-EM-COMENTARIO-DE-CODIGO | `app/core/regua_cct.py:348` |
| 1825 | CONTROLE-SEM-PLANTIO-SEPARA-AS-DUAS-METADES | `app/chamados/management/commands/materializar_passivo_validado.py:54–77` |
| 1834 | PAUTA-DIA-EM-ABERTO-USA-O-PACKER | `app/pautas/management/commands/pauta_dia_em_aberto.py:46–60` |
| 1835 | EXCECAO-DE-IMPORT-TARDIO-VIRA-INSTRUMENTO | `bin/tests/test_import_tardio_contra_o_ar.sh:23–30` |
| 1917 | ESMERIL-7-ACHADOS | `app/ponto/services/vigia_ausencia.py:246`, `app/folha/export.py:201` |
| 1939 | DESCARTADAS-SEM-LEITOR | `app/api/hora_do_aparelho.py:156` |
| 1954 | FICHA-LE-O-CARIMBO | `app/colaboradores/services/ficha.py:126–129` |
| 1957 | DOIS-DESTINOS-NA-LINHA | `app/escala/services/regua_na_lista.py:38`, `app/ponto/services/es

[truncado em 20000 de 37841 caracteres]

## 18/12 18:13 · sessao 85250eead057 · AVISO-ABONO-EM-DIA-TRABALHADO · verificador · origem=Code

RESUMO: bloqueia 1 | fila 6 | proximo: restaurar atribuição segura do abono | onde: app/ponto/services/vigia_ausencia.py:67

**BLOQUEIO 1 — Atribuição suprimida.** O brief exige informar quem registrou o abono (x_brief.md:29, anexo). A c11 informa somente o número da ausência e as datas. A identificação do registro permite consultar o autor na tela, mas a frase perdeu a atribuição exigida. A aprovação distingue registrador de decisor. `app/ponto/services/vigia_ausencia.py:67-68`, `app/templates/ponto/partials/painel_ausencia.html:271-274`.

**Demais verificações**

1. **CPF do j10 — curado.** Frase, frase longa e ocorrências perderam o username. Pauta e ambas as APIs recebem essas frases. O comando imprime contadores e motivos, e a trilha da pauta grava a âncora. `app/ponto/services/vigia_ausencia.py:67-75`, `app/pautas/semanal.py:164`, `app/api/views_mensageria.py:1442,2245`, `app/ponto/management/commands/vigiar_familia_ausencia.py:25-31`, `app/pautas/services.py:407-411`.

   Permanecem dados indiretos, número da ausência e datas. A tela autorizada exibe o registrador, inclusive username como fallback. A resposta e a auditoria preexistentes do Haiku também exibem nomes. `app/ponto/views.py:2276`, `app/templates/ponto/ausencias.html:184`, `app/core/views_ia.py:1006-1011`. Vazamento adicional introduzido pela obra [nao verificado].

2. **Consumidores:** nenhum consumidor da chave removida encontrado. As APIs projetam campos expressamente e os testes foram atualizados. `app/api/views_mensageria.py:1441-1443,2245-2247`, `app/core/tests/test_haiku_cirurgico.py:142`, `app/ponto/tests/test_a6_vigia_familia_ausencia.py:309`.

3. **`.only()`:** suficiente. Inclui todos os campos acessados; `efeito` deriva de `tipo` e a consulta de batidas recebe `colaborador_id`. Há teste contra recarga pela PK. `app/ponto/services/vigia_ausencia.py:57`, `app/ponto/services/ausencia.py:251-267`, `app/ponto/models.py:855-857`, `app/ponto/tests/test_a6_vigia_familia_ausencia.py:323-333`.

4. **Escritores e leitores:** criação grava tipo, período, colaborador, status e registrador; edição altera tipo e período; decisão grava aprovador e status. O efeito vem do cadastro vigente. Os campos persistidos conservam a semântica. `app/ponto/services/ausencia.py:618-623,797-804,1145-1160,1278-1280`, `app/ponto/catalogo/ausencias.py:293-295`.

5. **RED:** passa pelas portas reais de envio e aprovação, preservando o registrador. As asserções verificam presença do aviso e ausência do CPF nas seis saídas. O recorte confirma queda do teste nos dois mutantes e no RED, com controle e volta verdes. A asserção exata da queda está [nao verificado]. `app/api/views.py:1793-1797`, `app/ponto/views.py:2870`, `app/ponto/tests/test_a6_vigia_familia_ausencia.py:257-309`, `x_red.txt:1-5` (anexo).

**FILA — seis itens mantidos**

- Custo e timeout aguardam medição na sombra [nao verificado].
- Lote do Resolver descarta o aviso, reservado à fatia 2. `app/ponto/views.py:3657-3682`.
- Resumo por números, limite de linhas e omissão de ocorrências nas APIs. `app/pautas/semanal.py:171,245-248`, `app/api/views_mensageria.py:1441`.
- Lançamento retroativo fora da semana. `app/ponto/services/vigia_ausencia.py:54-56`.
- Falha de uma consulta interrompe a revisão. `app/ponto/services/vigia_ausencia.py:62,267`.
- Rótulos e horários defasados. `app/api/views_mensageria.py:1424,1445`, `mensageria/nucleo/ferramentas.py:1680-1685`.

## 18/12 18:11 · sessao 20fe59447e7c · MOTOR-LE-O-TURNO · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED-CERTO, mutantes, inteira e DIFF de frota | onde: app/ponto/turnos.py:1506-1547

## 1. Cura n1f

Alterados dois arquivos sobre a BASE `b31f992f899c37555bf8974c80d9a0ad4464f5ec`.

- `app/ponto/turnos.py::parear_turnos` — guarda local das decisões de fecho autorizado e materialização na fronteira final. `app/ponto/turnos.py:1213,1456-1464,1506-1547`.
- `app/ponto/turnos.py::pares_separados_pelo_teto` — reutilização da identidade por PK ou instância. `app/ponto/turnos.py:183-219`.
- `app/ponto/tests/test_teto_vira_aviso.py` — REDs de pertença, sobrevivência, identidade e controles financeiros. As asserções anteriores foram preservadas.

### Ordem escolhida

1. O fecho E→S consulta o juiz da jornada e seu teto efetivo. `app/ponto/turnos.py:1444-1464`.
2. A absorção e a pausa deslocada precedem o registro da decisão pendente. Isso conserva a aceitação das pontas do N8. `app/ponto/turnos.py:1473-1508`.
3. Durante os julgamentos seguintes, `_vespera` encontra o aberto e a órfã produzidos pela separação. `app/ponto/turnos.py:1296-1302,1508-1510`.
4. O68b e O95 recebem essas duas figuras e podem exercer suas recuperações habituais. `app/ponto/turnos.py:1522-1523`.
5. A materialização exige uso exclusivo de ambas as identidades, entrada ainda aberta e saída ainda órfã. Preserva o dia decidido, concatena as batidas sobreviventes e carimba o excesso pelo escritor existente. `app/ponto/turnos.py:1525-1547`.

A pausa deslocada N8 conserva a trajetória autorizada na n1e, incluindo a absorção anterior ao registro do fecho pendente. A equivalência integral dessa trajetória com a main permanece [nao verificado].

## 2. REDs pela regra

As previsões abaixo são derivadas estaticamente da BASE e da candidata. Execução [nao verificado].

| Caso | Resultado exigido | Falha esperada na BASE n1e |
|---|---|---|
| x_2 diurno | D = 870 min, excesso 138. D+1 = 180 min | Sim. Segundo par puxado para D. `test_teto_vira_aviso.py:456` |
| x_2 sem marcos | Mesmos 870/180 | Sim. A ocupação da véspera desaparece pelo fecho antecipado. `:456` |
| x_2 marcos iguais | Mesmos 870/180 | Sim. Mesmo mecanismo. `:456` |
| Variante D+2 | D = 870 min. D+2 = 180 min | Sim. A órfã eliminada libera indevidamente D+1. `:456` |
| x_1, duas geometrias | 390 min em D−1, 30 ou 270 min em D | Não prevista. Controle da n1e. `:142` |
| N7 | 480 min em D−1, zero C9 | Não prevista. `:131` |
| Onze pares de origem | 778–783 min, excessos 46–51, uma C9 por par | Não prevista. `:22-34,57-73,430` |
| Três domingos | 780 min, excesso 48 | Não prevista. `:36-40,74-75,433` |
| col879 | 1.287 min, excesso 507, primeira entrada aberta | Não prevista. `test_h_portao_teto_do_dia.py:33-42` |
| Bordas | 732 sem aviso, 733 e 1.560 com aviso, 1.561 separado | Não prevista. `test_teto_vira_aviso.py:105` |
| Previsto de 23 h | Teto 1.620, par 1.561 fechado sem aviso | Não prevista. `:121` |
| N8 pausa deslocada | Vão 960, um aviso na saída aceita | Não prevista. `:230` |
| Janela integral comum | Base 492, pendentes 288, HE50/100 zero, intra 60 | Não prevista. `:519` |
| Feriado devido pelo ciclo | Dobra 432, HE50 zero | Não prevista. `:538` |
| Saída desligada | 48 HE50 | Não prevista. `:619` |
| Janela desligada ou sem vigência | 120 HE50 + 168 HE100 | Não prevista. `:593,607` |
| Janela integral afastada pela L-084 | 120 HE50 + 708 HE100 | Não prevista. `:627` |

Os quatro casos x_2 entram por `turnos_do_colab`, com colaborador, cadastro, vínculo contínuo, células e batidas aprovadas. `app/ponto/tests/test_teto_vira_aviso.py:436-487`.

### Conferência aritmética dos 14 pares

| Colaborador | Dia | Vão | Excesso |
|---|---|---:|---:|
| col129 | 25/10 | 780 | 48 |
| col129 | 01/11 | 780 | 48 |
| col129 | 02/11 | 779 | 47 |
| col129 | 08/11 | 780 | 48 |
| col129 | 15/11 | 780 | 48 |
| col129 | 29/11 | 780 | 48 |
| col155 | 25/10 | 781 | 49 |
| col155 | 01/11 | 782 | 50 |
| col155 | 15/11 | 783 | 51 |
| col155 | 22/11 | 778 | 46 |
| col155 | 29/11 | 781 | 49 |
| col129 | 11/10 | 780 | 48 |
| col155 | 04/10 | 780 | 48 |
| col155 | 18/10 | 780 | 48 |

Contas conferidas a partir da tabela dos testes, com teto de 732 minutos. Todos permanecem elegíveis pelo predicado preservado. Fechamento efetivo e sobrevivência nas portas reais [nao verificado]. `app/ponto/tests/test_teto_vira_aviso.py:22-40`, `app/ponto/turnos.py:1457-1464`.

### Provas adicionais

| Caso | Mordida esperada na BASE |
|---|---|
| O95 | Fecha antecipadamente 780 min, impedindo O95 de recuperar os 450 min até 01:00. `test_teto_vira_aviso.py:243` |
| O68b | Fecha 930 min em D. A recuperação pela duração deveria fechar em D−1, cujo teto é 960. `:256` |
| Identidade reivindicada duas vezes | Fecha apesar da duplicidade de PK em dois turnos. `:270` |
| Identidade reapresentada | Fecha antecipadamente o primeiro candidato consumido por O95 e altera a pertença posterior. `:287` |
| Teto civil na absorção | Controle herdado da n1e. 480 min cabem nos 960 da véspera. O teto civil de 420 não autoriza absorver a entrada das 10:00. `:489` |

A matriz principal e os casos de recuperação precederam a cura. Na revisão acrescentei os controles de exclusividade da identidade e de absorção pelo teto civil. `app/ponto/tests/test_teto_vira_aviso.py:270,489`.

## 3. Mutantes

Todos os diffs abaixo passaram por `git apply --check` e conferência de sintaxe. Morte efetiva [nao verificado]. Aplicar individualmente sobre a candidata.

### n1f_materializa_no_fluxo

Restaura a materialização antecipada. Mordida esperada nos quatro casos x_2. `app/ponto/tests/test_teto_vira_aviso.py:456`.

```diff
diff --git a/app/ponto/turnos.py b/app/ponto/turnos.py
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -1505,9 +1505,10 @@
                     continue
                 if _aviso_pendente:
                     # Conserva a ocupação do aberto e da órfã até os pós-passes.
-                    pendentes.append((cur["entrada"], b, _dia_fecho, _m_jornada, _teto_jornada, _vao_fecho))
-                    turnos.append(_mk(cur, None, _vespera_fecho, cont_max_s))
-                    turnos.append(_mk({"entrada": None, "batidas": [b]}, b, _vespera(None, b), cont_max_s))
+                    cur["batidas"].append(b)
+                    turnos.append(_mk(cur, b, _vespera_fecho, cont_max_s))
+                    _declara_excesso_do_teto(cur["entrada"], b, _m_jornada, _teto_jornada,
+                                            _vao_fecho, PAR_FECHADO_COM_AVISO)
                 else:
                     cur["batidas"].append(b)
                     turnos.append(_mk(cur, b, _vespera_fecho, cont_max_s))
```

### n1f_sem_conferir_sobrevivencia

Aceita identidades já consumidas ou reivindicadas por múltiplos turnos. Mordida esperada nos casos O95, O68b e exclusividade. `app/ponto/tests/test_teto_vira_aviso.py:243,256,270`.

```diff
diff --git a/app/ponto/turnos.py b/app/ponto/turnos.py
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -1531,15 +1531,10 @@
                 usos_e.append(i)
             if chave_s in chaves:
                 usos_s.append(i)
-        if len(usos_e) != 1 or len(usos_s) != 1:
+        if not usos_e or not usos_s:
             continue
         i, j = usos_e[0], usos_s[0]
         aberto, orfa = turnos[i], turnos[j]
-        if (not aberto.aberto or aberto.entrada is None or aberto.saida is not None
-                or _identidade_batida(aberto.entrada) != chave_e
-                or orfa.entrada is not None or orfa.saida is None
-                or _identidade_batida(orfa.saida) != chave_s):
-            continue
         turnos[i] = aberto._replace(data_turno=dia, saida=orfa.saida, aberto=False,
                                    batidas=aberto.batidas + orfa.batidas,
                                    cross_meianoite=data_local(orfa.saida.timestamp) != dia)
```

### n1f_identidade_perdida

Ignora o PK e perde a identidade das instâncias reapresentadas. Mordida esperada no teste de reapresentação e no leitor existente. `app/ponto/tests/test_teto_vira_aviso.py:287,199`.

```diff
diff --git a/app/ponto/turnos.py b/app/ponto/turnos.py
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -181,8 +181,7 @@
 
 
 def _identidade_batida(b):
-    pk = getattr(b, 'pk', None)
-    return ('pk', pk) if pk is not None else ('id', id(b))
+    return ('id', id(b))
 
 
 def pares_separados_pelo_teto(turnos):
```

### n1f_carimbo_errado

Grava a situação de separado sobre o par fechado. Mordida esperada na C9 dos onze pares e dos três domingos. `app/ponto/tests/test_teto_vira_aviso.py:57-75`.

```diff
diff --git a/app/ponto/turnos.py b/app/ponto/turnos.py
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -1544,7 +1544,7 @@
                                    batidas=aberto.batidas + orfa.batidas,
                                    cross_meianoite=data_local(orfa.saida.timestamp) != dia)
         del turnos[j]
-        _declara_excesso_do_teto(aberto.entrada, orfa.saida, marcos, teto_s, vao_s, PAR_FECHADO_COM_AVISO)
+        _declara_excesso_do_teto(aberto.entrada, orfa.saida, marcos, teto_s, vao_s, PAR_SEPARADO_PELO_TETO)
     # O partido (intra_max_s=0) usa os marcos internos como bordas de blocos.
     recusadas = getattr(papel_por_minuto, 'atas_recusadas', ()) if intra_max_s else ()
     return _TurnosComAta(turnos, recusadas, batidas)
```

### n1f_borda_inclusiva

Retira a inclusão das 26 horas exatas. Mordida esperada no par de 1.560 minutos. `app/ponto/tests/test_teto_vira_aviso.py:109-119`.

```diff
diff --git a/app/ponto/turnos.py b/app/ponto/turnos.py
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -1454,7 +1454,7 @@
                 _vespera_fecho = _vespera(cur)
                 _separa = _vao_fecho > _teto_fecho
                 _aviso_pendente = False
-                if _separa and _vao_fecho <= ENVELOPE_FECHO_SEGUNDOS:
+                if _separa and _vao_fecho < ENVELOPE_FECHO_SEGUNDOS:
                     _dia_fecho = _data_do_turno(cur["entrada"], _vespera_fecho, b, cont_max_s)
                     _m_jornada = (marcos_por_dia or {}).get(_dia_fecho)
                     _teto_jornada, _do_dia_jornada = _teto_do_fecho(_m_jornada, cur["entrada"], b)
```

### n1f_sem_26h

Retira o limite superior da exceção. Mordida esperada no par de 1.561 minutos com teto 732. `app/ponto/tests/test_teto_vira_aviso.py:110-119`.

```diff
diff --git a/app/ponto/turnos.py b/app/ponto/turnos.py
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -1454,7 +1454,7 @@
                 _vespera_fecho = _vespera(cur)
                 _separa = _vao_fecho > _teto_fecho
                 _aviso_pendente = False
-                if _separa and _vao_fecho <= ENVELOPE_FECHO_SEGUNDOS:
+                if _separa:
                     _dia_fecho = _data_do_turno(cur["entrada"], _vespera_fecho, b, cont_max_s)
                     _m_jornada = (marcos_por_dia or {}).get(_dia_fecho)
                     _teto_jornada, _do_dia_jornada = _teto_do_fecho(_m_jornada, cur["entrada"], b)
```

### n1f_classe_civil

Consulta os marcos civis para autorizar o excesso. Mordida esperada na absorção indevida da pausa de 08:00–10:00. `app/ponto/tests/test_teto_vira_aviso.py:489`.

```diff
diff --git a/app/ponto/turnos.py b/app/ponto/turnos.py
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -1456,7 +1456,7 @@
                 _aviso_pendente = False
                 if _separa and _vao_fecho <= ENVELOPE_FECHO_SEGUNDOS:
                     _dia_fecho = _data_do_turno(cur["entrada"], _vespera_fecho, b, cont_max_s)
-                    _m_jornada = (marcos_por_dia or {}).get(_dia_fecho)
+                    _m_jornada = _m_fecho
                     _teto_jornada, _do_dia_jornada = _teto_do_fecho(_m_jornada, cur["entrada"], b)
                     _aviso_pendente = (_do_dia_jornada
                                        and _vao_fecho > _teto_jornada
```

### n1f_classe_sem_juiz

Retira a restrição à jornada cruzada. Mordida esperada nos controles diurnos N5. `app/ponto/tests/test_teto_vira_aviso.py:77-90`.

```diff
diff --git a/app/ponto/turnos.py b/app/ponto/turnos.py
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -1459,8 +1459,7 @@
                     _m_jornada = (marcos_por_dia or {}).get(_dia_fecho)
                     _teto_jornada, _do_dia_jornada = _teto_do_fecho(_m_jornada, cur["entrada"], b)
                     _aviso_pendente = (_do_dia_jornada
-                                       and _vao_fecho > _teto_jornada
-                                       and turno_cruza_meia_noite(*_m_jornada[:2]))
+                                       and _vao_fecho > _teto_jornada)
                 if _separa and not _aviso_pendente:
                     if _excesso_do_dia:
                         _declara_excesso_do_teto(cur["entrada"], b, _m_fecho, _teto_fecho,
```

### n1f_sem_fecho_final

Suprime a materialização autorizada. Mordida esperada nos casos de origem e nos controles financeiros que dependem do fechamento. `app/ponto/tests/test_teto_vira_aviso.py:57,519,538,593,607,619,627`.

```diff
diff --git a/app/ponto/turnos.py b/app/ponto/turnos.py
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -1522,7 +1522,7 @@
     turnos = _fechar_aberto_com_saida_seguinte(turnos, marcos_por_dia, cont_max_s)
     turnos = _fechar_aberto_na_pausa_sem_volta(turnos, bs, marcos_por_dia, cont_max_s, ultima_batida)
     # Efetiva o fecho decidido no laço se ambas as pontas sobreviveram livres.
-    for entrada, saida, dia, marcos, teto_s, vao_s in pendentes:
+    for entrada, saida, dia, marcos, teto_s, vao_s in ():
         chave_e, chave_s = _identidade_batida(entrada), _identidade_batida(saida)
         usos_e, usos_s = [], []
         for i, turno in enumerate(turnos):
```

## 4. Quem mais lê

Censo fechado x_4 herdado. Consumidores diretamente relevantes à cura:

- Pertença em fluxo — `app/ponto/turnos.py:1296`.
- Recuperações O68b e O95 — `app/ponto/turnos.py:1015,1092`.
- Pareamento por vínculo — `app/ponto/turnos.py:1997`.
- C9 — `app/ponto/services/teto_na_lista.py:68,120` e `app/escala/services/cadastro_realidade.py:431`.
- Conversão em períodos — `app/ponto/adaptador_motor.py:60-86`.
- Herança financeira de seis horas — `app/ponto/motor_calculo_v2.py:2663-2713`.
- Pendências e dinheiro — `app/ponto/services/espelho.py:741-768`, `app/ponto/services/fechamento.py:1464-1478`, `app/ponto/services/dia_pago.py:197-210`.

A pertença do segundo período no motor após a herança de seis horas continua dependente da medição financeira [nao verificado].

**LEI-AKITA** — origem `ponto/turnos.py::parear_turnos`, testemunha `escala/servico_jornada.py:104`, RED `ponto.tests.test_teto_vira_aviso`, escritores do carimbo preservados, juízes novos = 0, padrão juiz único. `app/ponto/turnos.py:176,1457-1464,1547`.

## 5. Conferências e pendências

- HEAD conferido pelo `git rev-parse HEAD`.
- Sintaxe dos dois arquivos conferida em memória, com `PYTHONDONTWRITEBYTECODE=1` e `python3 -B`.
- `git diff --check` sem ocorrências.
- Diff limitado aos dois arquivos autorizados.

**Pendente de certificação** — Django, RED na BASE, execução dos mutantes, suíte inteira, DIFF financeiro das competências 10–12 e opus final [nao verificado]. [nao verificado]

O bloqueio financeiro permanece com a sessão, incluindo a exclusão única da dobra devida pelo ciclo e a conferência da herança do dia pago. `app/ponto/motor_calculo_v2.py:349-357,2663-2713`.

## 18/12 18:07 · sessao d271822750b6 · - · - · origem=Ronald (tmux)

Consolidação conferida por transcrição dos 592 vereditos dos seis lotes e aplicação das precedências em memória.

| Balde | Lotes | Segunda passada | Sonda |
|---|---:|---:|---:|
| Feita | 169 | 174 | 178 |
| Absorvida | 99 | 110 | 110 |
| Dívida | 225 | 228 | 229 |
| Morta | 31 | 31 | 33 |
| Sem prova | 68 | 49 | 42 |
| Total | 592 | 592 | 592 |

Fonte: anexos x_1 a x_9, `app/docs/BACKLOG.md:1369–2964`.

O universo declarado fecha em 592 (cinco lotes de 99 e um de 97). Zero conflitos entre lotes, zero duplicatas nos lotes e zero linhas do universo declarado sem veredito. Há 63 linhas revisadas e 11 sondadas, representando 74 ocorrências adicionais.

Cinco casos sem segunda passada ficaram SEM PROVA, `app/docs/BACKLOG.md:2220,2247,2308,2310,2344`. Seus títulos foram conferidos na cópia.

Das 229 dívidas, 74 tocam dinheiro e 155 não. As novas dívidas são 1522, 1549, 2478 e 2578, com dinheiro nas duas primeiras, conforme os anexos.

A sonda incompleta da linha 1923 conserva SEM PROVA, com 12 não lidos. A lista completa de SEM PROVA foi enviada ao agente principal.

## 18/12 18:07 · sessao 2f31adb96f6a · - · - · origem=Ronald (tmux)

Amostra de dez dívidas conferida na cópia. Os resíduos examinados permanecem nos sítios abaixo.

| Linha | Resultado | Evidência |
|---:|---|---|
| 1369 | Exige pontas adjacentes para reconhecer a pausa. | `app/escala/utils.py:473–485` |
| 1402 | TXT ainda deriva faltas pelo catálogo e pelas ausências. | `app/folha/export.py:169–185,851–855` |
| 1522 | Reabertura automática sem consulta explícita a K6 no percurso examinado. | `app/ponto/signals.py:293–311`; `app/chamados/models.py:2672–2691` |
| 1549 | Topo soma horas normais e a coluna paga inclui folgas. | `app/relatorios/pdf_espelho.py:448,616–620`; `app/ponto/services/dia_pago.py:913–924` |
| 1553 | Ausência de geradora mantém seleção alternativa por vigência. | `app/escala/alimentacao.py:280–298` |
| 1787 | Alimentação sem deduplicação, seguida de soma por período. | `app/ponto/calculador/alimentacao.py:318`; `app/ponto/calculador/regras.py:278–284` |
| 2184 | Gravação integral de instância previamente carregada. | `app/colaboradores/views.py:349,377`; `app/colaboradores/services/colaborador.py:152–160` |
| 2475 | Invalidação do previsto sem recorte de competência. | `app/ponto/services/fechamento.py:2019–2025` |
| 2578 | Sonda confirma uma divergência entre lâmpada e pergunta viva. | `x_9_sonda.txt:12`; `app/chamados/juizes.py:1684–1691` |
| 2782 | HTTP 400 elimina entrada offline e erro HTTP 5xx não enfileira. | `app/static/pwa.js:166–173`; `app/templates/ponto/bater_ponto_v2.html:366–381` |

Os efeitos financeiros atuais e o tamanho dos passivos permanecem [nao verificado]. Nenhum arquivo alterado.

## 18/12 18:07 · sessao 448ae5feb014 · - · - · origem=Ronald (tmux)

- Registro atual conferido: **242 pendentes**, sendo 108 de tela, 123 de portas e 11 de feriado/prazo. `app/core/juizes.py:495–515,771–1060,1074–1196`.
- Pelo laudo x91, são 105 válidos, 26 superados e 111 inconclusivos entre os atuais. Confirmação semântica integral [nao verificado].
- A matriz declara **19/20**. O item vermelho pertence à obra DIA-DA-BATIDA-JUIZ-UNICO. A baixa dos 242 não altera essa contagem. `app/core/contratos_estruturais.py:45–90,225–249,1043–1060`.
- Consolidação das 108 pendências de tela por pergunta e por tela, com 84 válidas, remetida ao agente principal, incluindo referências de código. `app/core/juizes.py:750–1060`.

## 18/12 18:04 · sessao 9d0b94b15111 · MOTOR-LE-O-TURNO · leitura · origem=Code

RESUMO: bloqueia 2 | proximo: executar o DIFF integral nas duas arvores | onde: app/ponto/turnos.py:1955-1963, app/ponto/services/fechamento.py:1464-1498

**Coleta.** Duas execuções pelo lançador x_5, com os SHAs efetivos da main e da próxima candidata, sob a mesma trava, carimbo e instante. A porta `--rodar` relavra a sombra antes de cada execução. `bin/sombra.sh:588-628`.

O diário financeiro será capturado pela chamada real do mensal à lavra, interceptando em memória as duas operações de persistência. Esse modo de instrumentação tem precedente em `app/ponto/management/commands/diff_calculador.py:119-145`. As competências 10–12 estão fora da guarda da 09. `app/ponto/services/fechamento.py:39-53`, `app/ponto/services/dia_pago.py:377-395`.

**Custo estimado por árvore.** Aproximadamente 6 minutos para os três mensais, mais 24 minutos para os espelhos, totalizando 30 minutos, acrescidos da leitura dos turnos e da lavra em memória. Extrapolação de medições históricas. Custo efetivo [nao verificado]. `app/ponto/services/fechamento.py:2041-2044,505-568`, `app/ponto/services/he_pendente_lavrado.py:4-7`.

```python
# coleta.py
# Argumentos do lançador x_5: SHA CARIMBO_SHA256 INSTANTE_ISO
# Executar com settings.sombra, PGOPTIONS read-only, -B e mounts read-only.

import os
import sys
import json
import hashlib
import logging
from datetime import date, datetime, timedelta
from decimal import Decimal
from pathlib import Path
from collections import defaultdict
from types import SimpleNamespace
from unittest.mock import patch

os.environ.setdefault("DJANGO_SETTINGS_MODULE", "config.settings.sombra")
sys.dont_write_bytecode = True
logging.disable(logging.CRITICAL)

import django
django.setup()

from django.conf import settings
from django.db import connection, transaction
from django.utils import timezone
from django_tenants.utils import schema_context
from freezegun import freeze_time

from colaboradores.models import Colaborador
from escala.alimentacao import (
    celulas_do_periodo, escalas_do_periodo, vinculo_do_dia,
)
from escala.servico_jornada import turno_cruza_meia_noite
from ponto.models import DiaPago, DecisaoHE
from ponto.turnos import (
    turnos_do_colab, pares_separados_pelo_teto,
    realizado_dos_turnos, batidas_apuraveis,
)
from ponto.janelas import janela_fechamento
from ponto.motor_calculo_v2 import MotorBase
from ponto.services import fechamento as F, dia_pago as DP
from ponto.services import he_pendente_lavrado as HE
from folha import export as EXPORT

ANO = 2026
MESES = (10, 11, 12)
SHA, STAMP, INSTANTE = sys.argv[1:]
AGORA = datetime.fromisoformat(INSTANTE.replace("Z", "+00:00"))
ARQUIVO_STAMP = Path("/sombra_stamp")

falhas = []
emitidos = defaultdict(int)


def json_default(valor):
    if isinstance(valor, Decimal):
        return str(valor)
    return valor.isoformat()


def canon(valor):
    return json.dumps(
        valor, default=json_default, sort_keys=True, allow_nan=False
    )


def emitir(tipo, **dados):
    print(canon(dict(tipo=tipo, **dados)), flush=True)
    emitidos[tipo] += 1


def falha(porta, cid=None, mes=None, erro=None):
    # Sem texto livre de exceções: pode conter nome.
    # app/ponto/services/fechamento.py:1573-1580
    falhas.append({
        "porta": porta, "colab": cid, "mes": mes,
        "erro": type(erro).__name__ if erro else "resposta_ausente",
    })


def datas(ini, fim):
    return [
        ini + timedelta(days=n)
        for n in range((fim - ini).days + 1)
    ]


def conferir_carimbo():
    # bin/sombra.sh:82-83,545-567
    bruto = ARQUIVO_STAMP.read_bytes()
    assert hashlib.sha256(bruto).hexdigest() == STAMP

    selo = dict(
        linha.split("=", 1)
        for linha in bruto.decode().splitlines()
        if "=" in linha
    )
    assert selo["SOMBRA_STATUS"] == "OK"
    assert selo["SOMBRA_DIVERGE"] == "0"
    assert selo["SOMBRA_DIA"] == timezone.localdate(AGORA).strftime("%Y%m%d")


def pk(batida):
    if batida is None:
        return None
    if batida.pk is None:
        raise ValueError("batida sem identidade persistida")
    return batida.pk


def forma(t):
    # app/ponto/turnos.py:43,1955-1963
    return {
        "dia": t.data_turno,
        "e": pk(t.entrada),
        "s": pk(t.saida),
        "aberto": t.aberto,
        "orfa": t.entrada is None and t.saida is not None,
        "batidas": [pk(b) for b in t.batidas],
    }


def c9_do_par(p):
    # app/ponto/turnos.py:190-220
    # x_3: a candidata acrescenta situacao ao leitor histórico.
    return {
        "dia": p["data_turno"],
        "e": pk(p["entrada"]),
        "s": pk(p["saida"]),
        "situacao": p.get("situacao", "separado"),
        "hi": p["hi"],
        "hf": p["hf"],
        "teto": p["teto_min"],
        "vao": p["vao_min"],
        # app/escala/servico_jornada.py:104-111
        "cruza": turno_cruza_meia_noite(p["hi"], p["hf"]),
    }


def minutos(campo, valor):
    if valor is None:
        return None
    # Conversão de unidade, sem derivação de rubrica.
    # app/ponto/services/dia_pago.py:34-46,197-210
    n = Decimal(str(valor))
    if not campo.startswith("minutos_"):
        n *= 60
    return str(n.quantize(Decimal("0.000001")))


def colher_turnos(c, janelas, marcas):
    # Julga o histórico completo antes do recorte de competências.
    # app/ponto/turnos.py:1864-1882,1955-1963
    ts = turnos_do_colab(c, None, None, ate=AGORA)
    cs = [c9_do_par(p) for p in pares_separados_pelo_teto(ts)]

    grupos = defaultdict(list)
    for t in ts:
        grupos[t.data_turno].append(t)

    ds = set(grupos)
    ds.update(p["dia"] for p in cs)
    for ini, fim in janelas.values():
        ds.update(datas(ini, fim))

    # Alimentação da juíza do vínculo.
    # app/escala/alimentacao.py:54,165,240-298
    celulas = celulas_do_periodo([c.pk], min(ds), max(ds))
    escalas = escalas_do_periodo(
        c.pk, min(ds), max(ds),
        mais={x.escala_geradora_id for x in celulas.values()
              if x.escala_geradora_id},
    )

    contexto = {}
    for d in sorted(ds):
        ec = vinculo_do_dia(c.pk, d, escalas, celulas=celulas)
        # Mesmos insumos de realizado_do_dia.
        # app/ponto/turnos.py:690-711,757-777
        livre = bool(ec and ec.tipo_escala
                     and ec.tipo_escala._intervalo_livre())
        pausa = ec.intervalo_do_dia(d, celulas=celulas) if ec else None

        contexto[str(d)] = {
            "vinculo": ec.pk if ec else None,
            "template": ec.tipo_escala_id if ec else None,
            "realizado": realizado_dos_turnos(
                grupos[d], d, livre=livre, intervalo=pausa,
            )._asdict(),
            # app/escala/models.py:1357-1380
            "extra_declarada": (
                ec.extra_declarada_do_dia(d, celulas=celulas)
                if ec else (0, 0)
            ),
        }

    emitir(
        "turnos", colab=c.pk,
        marcas=marcas,
        turnos=sorted(map(forma, ts), key=canon),
        c9=sorted(cs, key=canon),
        contexto=contexto,
    )


def periodo(p):
    # Carimbos do período produzidos pelo motor.
    # app/ponto/motor_calculo_v2.py:208-255
    campos = (
        "entrada", "saida", "efetivo_entrada", "efetivo_saida",
        "minutos_trabalhados", "minutos_base_da_he",
        "saida_da_base_da_he", "minutos_fora_janela",
        "minutos_extra_50", "minutos_extra_100",
        "minutos_extra_100_feriado",
        "minutos_intrajornada_indenizada",
    )
    return {k: getattr(p, k) for k in campos}


def colher_mensais(mes, universo):
    capturados = {}
    janelas_julgadas = defaultdict(set)
    grade_falhou = set()

    lavrar_real = DP.lavrar
    janela_real = MotorBase._janela_do_dia
    grade_real = EXPORT.grade_do_fechamento

    def observar_grade(fech):
        try:
            return grade_real(fech)
        except Exception:
            grade_falhou.add(fech.colaborador_id)
            raise

    def observar_janela(motor, entrada, saida=None):
        # Leitura do retorno do juiz, inclusive quando afastado pela L-084.
        # app/ponto/motor_calculo_v2.py:1039-1054,1677-1837
        resposta = janela_real(motor, entrada, saida)
        cid = getattr(motor, "_colab_do_calculo", None)
        if cid is not None and entrada is not None:
            dia, _ = motor._dia_do_turno_do_par(entrada)
            janelas_julgadas[(cid, dia)].add(canon({
                "entrada": entrada,
                "saida": saida,
                "janela": resposta,
                "l084": dia in getattr(motor, "_janela_fora_por_l084", ()),
            }))
        return resposta

    def capturar(c, m, a, **kw):
        # Chamada real do escritor mensal.
        # app/ponto/services/fechamento.py:1464-1498,1525-1548
        if kw["versao"] != "motor":
            return 0
        assert (m, a) == (mes, ANO)
        assert c.pk not in capturados

        novas = []

        def guardar(objetos, **opcoes):
            novas.extend(objetos)
            return objetos

        # Únicas operações de persistência da lavra.
        # app/ponto/services/dia_pago.py:392-395
        with patch.object(
            DiaPago.objects, "filter",
            return_value=SimpleNamespace(delete=lambda: None),
        ), patch.object(DiaPago.objects, "bulk_create", side_effect=guardar):
            lavrar_real(c, m, a, **kw)

        linhas = {}
        ajustes = []
        for x in novas:
            valores = {
                k: minutos(k, getattr(x, k))
                for k in DP.CAMPOS
            }
            if x.tipo == DiaPago.TIPO_AJUSTE:
                ajustes.append(valores)
                continue

            assert x.data not in linhas
            for campo, mapa in (
                ("minutos_previstos", "previsto_por_dia"),
                ("minutos_realizados", "realizado_por_dia"),
                ("minutos_abonados", "abono_por_dia"),
            ):
                if x.data not in (kw[mapa] or {}):
                    valores[campo] = None

            linhas[x.data] = {
                "rubricas": valores,
                "furo_apurado": x.furo_apurado,
                # Subconjunto de HE100, conforme a autoridade.
                # app/ponto/services/dia_pago.py:204-208,259-266
                "dobra_ciclo_min": valores["horas_extras_100_feriado"],
            }

        assert len(ajustes) == 1

        periodos = defaultdict(list)
        for grupo in ("periodos", "ft_certa", "ft_feriado", "ft_sem_escala"):
            for item in kw.get(grupo, ()):
                p = item[0] if grupo == "ft_feriado" else item
                # Mesmo dia empregado por lavrar.
                # app/ponto/services/dia_pago.py:109-134
                d = DP._dia_de(p, kw["dia_da_jornada"])
                periodos[d].append(dict(grupo=grupo, **periodo(p)))

        capturados[c.pk] = linhas, ajustes[0], periodos
        return len(novas)

    # Precedente de captura sem persistir DiaPago:
    # app/ponto/management/commands/diff_calculador.py:119-145
    # A flag de lavra alcança o call site real, integralmente interceptado.
    # app/ponto/services/fechamento.py:746,1383-1389,1453-1498
    assert (mes, ANO) not in F.GUARDA_COMPETENCIA
    with patch.object(DP, "lavrar", capturar), \
         patch.object(MotorBase, "_janela_do_dia", observar_janela), \
         patch.object(EXPORT, "grade_do_fechamento", observar_grade):

        mensais = F.recalcular_fechamento_mes(
            mes, ANO,
            colaborador_ids=sorted(universo),
            somente_leitura=True,
            lavrar_dias_pagos=True,
            retornar_objeto=True,
            calcular_devido=True,
            agora=AGORA,
        )

    return mensais, capturados, janelas_julgadas, grade_falhou


def colher_financeiro(c, mes, ini, fim, captura, mensal, julgadas):
    linhas, ajuste, periodos = captura

    # Mesma porta e contador de apurar, sem seu filtro de somente ativos.
    # app/ponto/services/he_pendente_lavrado.py:60-117,147-159
    espelho = dict(HE.dias_na_janela(c, ini, fim, ANO, AGORA))
    ds = set(datas(ini, fim)) | set(linhas)

    # Mantém também eventual dia pago que escapou da janela.
    for d in ds - set(datas(ini, fim)):
        espelho.update(HE.dias_na_janela(c, d, d, ANO, AGORA))

    if ds - espelho.keys():
        raise ValueError("dia de espelho ausente")

    # app/ponto/models.py:1315-1319,1335-1399
    decisoes = {
        x.data: {
            "pk": x.pk, "estado": x.estado, "origem": x.origem,
            "minutos_na_decisao": x.minutos_na_decisao,
            "atualizada_em": x.atualizada_em,
        }
        for x in DecisaoHE.objects.vigentes().filter(
            colaborador=c, data__range=(min(ds), max(ds)),
        )
    }

    dias = {}
    for d in sorted(ds):
        e = espelho[d]
        dias[str(d)] = {
            "pago": linhas.get(d),
            "periodos_motor": sorted(periodos.get(d, []), key=canon),
            "janela_julgada": [
                json.loads(s) for s in sorted(julgadas.get((c.pk, d), ()))
            ],
            "he_fora_min": HE.minutos_fora_do_dia(e),
            "he_estado_espelho": e["he_estado"],
            "pontas": [
                {k: p.get(k) for k in ("hora", "marco", "minutos", "sentido")}
                for p in e["he_fora_da_janela"]
            ],
            "decisao": decisoes.get(d),
        }

    emitir(
        "financeiro", colab=c.pk, mes=mes, dias=dias,
        ajuste=ajuste,
        mensal={k: minutos(k, getattr(mensal, k))
                for k in DP.CAMPOS},
    )


def coleta():
    conferir_carimbo()

    # app/config/settings/sombra.py:47-60
    assert settings.HASNER_SOMBRA
    assert connection.settings_dict["HOST"] == "sombra_db"

    with connection.cursor() as cur:
        cur.execute("""
            SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY
        """)
        cur.execute("""
            SELECT current_database(), current_schema(),
                   current_setting('transaction_read_only')
        """)
        assert cur.fetchone() == ("sombra", "juliani", "on")
        cur.execute("SELECT count(*) FROM juliani.django_migrations")
        assert cur.fetchone()[0] > 0

    # Pertença cobre inclusive pessoas fora do universo mensal.
    frota = {
        c.pk: c for c in Colaborador.objects.all().select_related("empresa")
    }

    # Universo oficial do dinheiro, independente de fechamento já gravado.
    # app/ponto/services/fechamento.py:505-568
    universos = {
        m: set(F.universo_da_competencia(m, ANO)
               .values_list("pk", flat=True))
        for m in MESES
    }

    janelas = {
        cid: {m: janela_fechamento(m, ANO, c.empresa) for m in MESES}
        for cid, c in frota.items()
    }

    emitir(
        "cabecalho", banco="sombra", schema="juliani", ano=ANO,
        unidade="minutos", versao="motor",
        sha=SHA, stamp=STAMP, instante=INSTANTE,
        campos=list(DP.CAMPOS),
        frota={
            cid: {
                "empresa": c.empresa_id,
                "janelas": janelas[cid],
                # app/colaboradores/models.py:58-117
                "cadastro_he": {
                    k: getattr(c.empresa, k)
                    for k in (
                        "janela_he_ativa", "janela_he_desde",
                        "janela_he_piso_min", "janela_he_teto_min",
                        "janela_he_saida_ativa", "janela_he_saida_teto_min",
                    )
                },
            }
            for cid, c in frota.items()
        },
        universos={m: sorted(u) for m, u in universos.items()},
    )

    # Universo das marcas antes do julgamento, inclusive não reivindicadas.
    # app/ponto/turnos.py:2992-3026
    marcas = defaultdict(dict)
    for cid, bid, ts, tipo in batidas_apuraveis(
        None, fim=AGORA,
    ).values_list("colaborador_id", "pk", "timestamp", "tipo"):
        marcas[cid][bid] = [ts, tipo]

    for cid, c in sorted(frota.items()):
        try:
            colher_turnos(c, janelas[cid], marcas[cid])
        except Exception as err:
            falha("turnos/C9", cid, erro=err)

    for mes, universo in universos.items():
        try:
            mensais, capturas, julgadas, grade_falhou = colher_mensais(
                mes, universo,
            )
        except Exception as err:
            for cid in universo:
                falha("mensal", cid, mes, err)
            continue

        for cid in sorted(universo):
            try:
                if cid not in mensais or cid not in capturas:
                    falha("mensal/DiaPago", cid, mes)
                    continue
                if cid in grade_falhou:
                    falha("grade", cid, mes)
                    continue
                colher_financeiro(
                    frota[cid], mes, *janelas[cid][mes],
                    capturas[cid], mensais[cid], julgadas,
                )
            except Exception as err:
                falha("financeiro", cid, mes, err)

    conferir_carimbo()


try:
    with freeze_time(AGORA), schema_context("juliani"), transaction.atomic():
        coleta()
except Exception as err:
    falha("coleta", erro=err)

emitir(
    "rodape", sha=SHA, stamp=STAMP, instante=INSTANTE,
    nao_lidos=len(falhas), falhas=falhas, contagens=dict(emitidos),
)
sys.exit(2 if falhas else 0)
```

**Comparador.** A autorização exige a identidade exata do C9 separado na main e fechado com aviso na candidata, com sobrevivência das pontas e preservação da composição. `app/ponto/turnos.py:190-220`, x_3.

O saldo residual é calculado individualmente por colaborador e competência. A exclusão da dobra acontece uma vez, pois HE100 feriado integra HE100. Também ficam discriminados os dias sem decisão vigente e os dias com recusa vigente. `app/ponto/services/dia_pago.py:204-208,259-266`, `app/ponto/models.py:1335-1342`.

```python
# compara.py
# Uso: compara.py ANTES OBRA SHA_ANTES SHA_OBRA STAMP INSTANTE
# Controle fabricado: compara.py --morde

import sys
import io
import json
import copy
from datetime import date, timedelta
from decimal import Decimal
from collections import Counter, defaultdict

MESES = ("10", "11", "12")
ZERO = Decimal(0)


def exigir(condicao, mensagem):
    if not condicao:
        raise ValueError(mensagem)


def canon(x):
    return json.dumps(x, sort_keys=True, default=str, allow_nan=False)


def dias_da_janela(janela):
    ini, fim = map(date.fromisoformat, janela)
    return {
        str(ini + timedelta(days=n))
        for n in range((fim - ini).days + 1)
    }


def ler(entrada, sha, stamp, instante):
    registros = [json.loads(l) for l in entrada]
    h, r = registros[0], registros[-1]

    exigir(h["tipo"] == "cabecalho" and r["tipo"] == "rodape",
           "dump incompleto")
    exigir((h["banco"], h["schema"], h["ano"], h["versao"], h["unidade"])
           == ("sombra", "juliani", 2026, "motor", "minutos"), "origem")
    for x in (h, r):
        exigir((x["sha"], x["stamp"], x["instante"])
               == (sha, stamp, instante), "carimbo/arvore/instante divergente")

    exigir(r["nao_lidos"] == 0 and not r["falhas"], "houve nao lido")
    exigir(r["contagens"] == dict(Counter(x["tipo"] for x in registros[:-1])),
           "contagens divergentes")
    exigir(set(h["universos"]) == set(MESES), "competencias incompletas")

    ts, fs = {}, {}
    for x in registros[1:-1]:
        cid = str(x["colab"])
        exigir(cid in h["frota"], "colab desconhecido")

        if x["tipo"] == "turnos":
            exigir(cid not in ts, "turnos duplicados")
            ts[cid] = x
        elif x["tipo"] == "financeiro":
            k = (str(x["mes"]), cid)
            exigir(k not in fs, "financeiro duplicado")
            fs[k] = x
            janela = h["frota"][cid]["janelas"][k[0]]
            exigir(dias_da_janela(janela) <= x["dias"].keys(),
                   "dia sem leitura financeira")
            for linha in x["dias"].values():
                pago = linha["pago"]
                if pago

[truncado em 20000 de 33200 caracteres]

## 18/12 18:02 · sessao 46f932a64786 · AUDITA-REGISTROS · leitura · origem=Code

RESUMO: verde 11 | proximo: executar a sonda de leitura | onde: bin/sonda_leitura.sh:235-240.

```python
import io
import logging
import re
import signal
from collections import Counter, defaultdict
from contextlib import redirect_stdout, redirect_stderr
from datetime import date, timedelta
from time import monotonic

from django.db import connection, transaction
from django.utils import timezone


# Orcamento: 20 segundos por obra, 220 segundos para as 11.
# Duracao efetiva em producao [nao verificado].
# FIM contabiliza obras integralmente lidas.
# Nos casos nominais, universo inclui os casos esperados.


class LimiteTempo(BaseException):
    pass


class LimiteConsultas(BaseException):
    pass


class SQLProibido(BaseException):
    pass


class PortaIncorreta(Exception):
    pass


class JuizIncompleto(Exception):
    pass


class SaidaReservada(io.TextIOBase):
    def write(self, texto):
        return len(texto)


def executar(numero, funcao):
    consultas = 0
    falha_sql = None
    nivel_log = logging.root.manager.disable
    anterior = signal.getsignal(signal.SIGALRM)

    def expirar(signum, frame):
        raise LimiteTempo()

    def limitar(execute, sql, params, many, context):
        nonlocal consultas, falha_sql
        consultas += 1

        try:
            teto = 2000 if numero == 1837 else 500
            if consultas > teto:
                raise LimiteConsultas()

            # Complementa o guard oficial contra travas SQL.
            if re.search(
                r"\bFOR\s+(?:UPDATE|NO\s+KEY\s+UPDATE|SHARE|KEY\s+SHARE)\b"
                r"|\bPG_(?:TRY_)?ADVISORY_\w+\b",
                str(sql),
                re.IGNORECASE,
            ):
                raise SQLProibido()

            # app/chamados/management/commands/diff_e3_sombra.py:30-38
            return somente_leitura(execute, sql, params, many, context)

        except BaseException as erro:
            falha_sql = erro
            raise

    try:
        signal.signal(signal.SIGALRM, expirar)
        signal.setitimer(signal.ITIMER_REAL, 20)
        logging.disable(logging.CRITICAL)

        with redirect_stdout(SaidaReservada()), \
             redirect_stderr(SaidaReservada()):

            from core.observ import engolidos
            from chamados.management.commands.diff_e3_sombra import (
                somente_leitura,
            )

            antes = engolidos()["total"]

            # bin/sonda_leitura.sh:136-164,235-240
            if connection.schema_name != "juliani" or connection.in_atomic_block:
                raise PortaIncorreta()

            with transaction.atomic():
                with connection.cursor() as cursor:
                    cursor.execute(
                        "SET TRANSACTION ISOLATION LEVEL "
                        "REPEATABLE READ, READ ONLY"
                    )
                    cursor.execute("SET LOCAL statement_timeout = '5s'")
                    cursor.execute("SET LOCAL lock_timeout = '1s'")
                    cursor.execute(
                        "SELECT current_user, "
                        "current_setting('transaction_read_only')"
                    )
                    if cursor.fetchone() != ("leitor", "on"):
                        raise PortaIncorreta()

                with connection.execute_wrapper(limitar):
                    universo, nao_lidos, resultado, criterio = funcao(
                        timezone.now()
                    )

                if falha_sql is not None:
                    raise falha_sql

                # app/core/observ.py:60-79
                if engolidos()["total"] != antes:
                    raise JuizIncompleto()

                transaction.set_rollback(True)

        print(
            f"LINHA {numero} | universo={universo} "
            f"| nao_lidos={nao_lidos} | resultado={resultado} "
            f"| criterio={criterio}"
        )
        return int(nao_lidos == 0)

    except (Exception, LimiteTempo, LimiteConsultas, SQLProibido) as erro:
        print(f"LINHA {numero} | NAO LIDA | {type(erro).__name__}")
        return 0

    finally:
        signal.setitimer(signal.ITIMER_REAL, 0)
        signal.signal(signal.SIGALRM, anterior)
        logging.disable(nivel_log)


def obra1462(agora):
    from colaboradores.models import Colaborador
    from ponto.models import FechamentoMensal
    from ponto.janelas import janela_fechamento
    from ponto.turnos import CargaDaJanela, _fim_fechado

    # app/docs/BACKLOG.md:1462
    ids = (43, 924, 882, 968, 947, 30, 643)
    pessoas = list(
        Colaborador.objects.filter(pk__in=ids).select_related("empresa")
    )
    mensais = {
        f.colaborador_id: f
        for f in FechamentoMensal.objects.filter(
            colaborador_id__in=ids, mes=10, ano=2026
        )
    }

    grupos = defaultdict(list)
    for p in pessoas:
        grupos[janela_fechamento(10, 2026, p.empresa)].append(p)

    zero = ausente = sem_vinculo = zero_trabalhadas = com_par = 0

    for (ini, fim), grupo in grupos.items():
        # Pareador real: app/ponto/turnos.py:3295-3389
        carga = CargaDaJanela(grupo, ini, fim)

        for p in grupo:
            # app/ponto/turnos.py:592-607
            pares = [
                t for t in carga.turnos(p)
                if ini <= t.data_turno <= fim
                and _fim_fechado(t) is not None
            ]
            if not pares:
                continue

            com_par += 1
            f = mensais.get(p.pk)

            if f is None:
                ausente += 1
            else:
                # app/ponto/models.py:417-430
                # app/docs/RELATO-ARQUIVO.md:26848-26879
                zero_trabalhadas += int(f.horas_trabalhadas == 0)
                zero += int(not any((
                    f.horas_trabalhadas,
                    f.horas_folga_trabalhada,
                    f.horas_extras_50,
                    f.horas_extras_100,
                    f.horas_extras_100_feriado,
                )))

            sem_vinculo += int(any(
                carga.vinculo(p, t.data_turno) is None
                for t in pares
            ))

    return (
        7, 7 - len(pessoas),
        (zero, ausente, sem_vinculo, zero_trabalhadas, com_par),
        "zero,ausente,sem_vinculo,zero_trabalhadas,com_par; "
        "primeiros 3 zerados e leitura completa=MORTA nominal; "
        "positivo=SEM PROVA do dono",
    )


def obra1622(agora):
    from ponto.models import FechamentoMensal
    from folha.export import grade_do_fechamento
    from ponto.services.dia_pago import por_dia_da_grade

    criterio = "delta_min; delta=0 FEITA atual; delta!=0 DIVIDA"

    # app/docs/BACKLOG.md:1622
    f = (
        FechamentoMensal.objects.filter(
            colaborador_id=369, mes=10, ano=2026
        )
        .select_related("colaborador__empresa")
        .first()
    )
    if f is None or f.minutos_realizados is None:
        return 1, 1, (), criterio

    # app/folha/export.py:329-339
    grade = grade_do_fechamento(f)
    dias = grade.get("dias") or []

    # Guarda de cobertura: app/ponto/services/fechamento.py:1293-1323
    if not dias or any(d.get("tipo_dia") == "sem_celula" for d in dias):
        return 1, 1, (), criterio

    # Derivacao usada pelo escritor.
    # app/ponto/services/dia_pago.py:399-436
    # app/ponto/services/fechamento.py:1334-1337
    _, _, realizado = por_dia_da_grade(grade)
    esperado = f._meta.get_field("minutos_realizados").get_prep_value(
        sum(realizado.values())
    )

    return 1, 0, (esperado - f.minutos_realizados,), criterio


def obra1674(agora):
    from chamados.models import PerguntaDisputa
    from chamados.services.validacao import _e_aceite_de_folga
    from escala.alimentacao import vinculos_dos_dias
    from escala.models import FolgaDia
    from ponto.precedencia import folga_lancada_do_dia

    # Validacao vigente: app/chamados/models.py:4164-4202
    perguntas = PerguntaDisputa.objects.filter(
        PerguntaDisputa.q_validada_pelo_ato()
    ).only("colaborador_id", "data_evento", "resposta_colab")

    dias = set()
    sem_data = 0

    for p in perguntas.iterator(chunk_size=1000):
        # app/chamados/services/validacao.py:509-511
        if _e_aceite_de_folga(p):
            if p.data_evento is None:
                sem_data += 1
            else:
                dias.add((p.colaborador_id, p.data_evento))

    folgas = defaultdict(list)
    faltam = 0

    if dias:
        # app/escala/alimentacao.py:346-371
        vinculos = vinculos_dos_dias(dias)

        # Alimentacao em lote das candidatas do juiz.
        # app/ponto/precedencia.py:194-209
        for f in FolgaDia.objects.filter(
            escala_colaborador__colaborador_id__in={cid for cid, _ in dias},
            data__in={d for _, d in dias},
        ).select_related("escala_colaborador").order_by("pk"):
            chave = (f.escala_colaborador.colaborador_id, f.data)
            if chave in dias:
                folgas[chave].append(f)

        # Juiz real: app/ponto/precedencia.py:212-237
        faltam = sum(
            folga_lancada_do_dia(folgas.get(ch), vinculos[ch]) is None
            for ch in dias
        )

    # Universo: dias distintos e registros sem data.
    return (
        len(dias) + sem_data, sem_data, (faltam,),
        "aceites_sem_folga; universo>0 e zero completo=MORTA atual; "
        "positivo=SEM PROVA da precedencia e competencia",
    )


def obra1795(agora):
    from colaboradores.models import Colaborador
    from ponto.services.he_pendente_lavrado import competencias_a_lavrar, ler
    from ponto.services.gestao_he import enriquecer
    from folha.export import competencia_entregue

    criterio = "autorizaveis; positivo=FEITA insumo; zero=SEM PROVA"

    # app/docs/BACKLOG.md:1789,1795
    p = (
        Colaborador.objects.select_related("empresa")
        .filter(matricula_hasner=1805)
        .first()
    )
    if p is None:
        return 1, 1, (), criterio

    # app/ponto/services/he_pendente_lavrado.py:330-345
    # app/folha/export.py:668-705
    comps = [
        (m, a)
        for m, a in competencias_a_lavrar(p.empresa, timezone.localdate(agora))
        if not competencia_entregue(p.empresa_id, m, a)
    ]

    nao_lidos = autorizaveis = 0

    for m, a in comps:
        # Retrato lavrado: app/ponto/services/he_pendente_lavrado.py:313-320
        foto, _ = ler(p.empresa, m, a)
        if foto is None:
            nao_lidos += 1
            continue

        recorte = dict(
            foto,
            colabs=[
                c for c in (foto.get("colabs") or [])
                if c["colab"] == p.pk
            ],
        )

        # Juiz interno real da Gestao de HE.
        # app/ponto/services/gestao_he.py:234-301,379-395,429-434
        vis = enriquecer(
            recorte,
            limite=int(p.empresa.limite_decisao_he_min or 0),
            colab=p.pk,
        )
        autorizaveis += vis["totais"]["acima_sem_decisao"]

    return len(comps), nao_lidos, (autorizaveis,), criterio


def obra1837(agora):
    from ponto.models import DiaPago
    from folha.porta_export import regua_das_linhas

    # app/docs/BACKLOG.md:1837
    # app/ponto/models.py:379
    qs = DiaPago.objects.filter(
        colaborador__empresa_id=2,
        mes=9, ano=2026,
        versao="motor", tipo=DiaPago.TIPO_DIA,
    )
    universo = qs.count()

    # Selecao das candidatas ao carimbo vazio.
    ids = list(
        qs.filter(versao_motor="")
        .order_by()
        .values_list("colaborador_id", flat=True)
        .distinct()
    )
    if not ids and universo:
        ids = [qs.order_by("pk").values_list("colaborador_id", flat=True).first()]

    # Contagem pelo leitor oficial: app/folha/porta_export.py:286-294
    vazio = sum(
        regua_das_linhas(cid, 9, 2026)["lavra_regua"].get("", 0)
        for cid in ids
    )

    return (
        universo, 0, (vazio,),
        "dias_sem_carimbo; universo>0 e zero=MORTA atual; "
        "positivo=SEM PROVA do dono",
    )


def obra1914(agora):
    from chamados.models import ChamadoColaborador
    from chamados.catalogo.motor import TERMINAIS, COBRANCA
    from chamados.services.cobranca_folha import dia_do_chamado
    from ponto.services.lastro import marcos_inexistentes, marcos_acesos
    from escala.models import CelulaDia

    # app/docs/BACKLOG.md:1914
    casos = {
        34548: date(2026, 10, 24),
        29292: date(2026, 10, 6),
    }
    chamados = {
        c.pk: c for c in ChamadoColaborador.objects.filter(
            pk__in=casos, colaborador_id=868
        )
    }

    terminais = vizinhos = outros = nao_lidos = 0

    for pk, dia in casos.items():
        ch = chamados.get(pk)

        # app/chamados/services/cobranca_folha.py:29-36
        if ch is None or dia_do_chamado(ch) != dia:
            nao_lidos += 1
            continue

        # app/chamados/catalogo/motor.py:24-29
        if ch.status_local in TERMINAIS:
            terminais += 1
            continue
        if ch.status_local not in COBRANCA:
            outros += 1
            continue

        vespera = dia - timedelta(days=1)
        celulas = {
            c.data: c for c in CelulaDia.objects.filter(
                colaborador_id=868, data__in=(dia, vespera)
            )
        }
        atual, anterior = celulas.get(dia), celulas.get(vespera)

        if atual is None or anterior is None or not atual.ata or not anterior.ata:
            nao_lidos += 1
            continue

        # Juizes reais: app/ponto/services/lastro.py:100-117,180-211
        if marcos_inexistentes(ch, atual) and marcos_acesos(ch, anterior) is True:
            vizinhos += 1
        else:
            outros += 1

    return (
        2, nao_lidos, (terminais, vizinhos, outros),
        "terminais,vizinhos_em_cobranca,outros; "
        "terminais=2 MORTA atual; vizinhos>0 DIVIDA; demais SEM PROVA",
    )


def obra1923(agora):
    from colaboradores.models import Colaborador
    from ponto.models import DiaPago
    from escala.models import CelulaDia
    from ponto.janelas import janela_fechamento
    from folha.export import minutos_de_falta_por_dia
    from ponto.services.cxr_na_lista import cxr_lavrado
    from ponto.management.commands.e6_oraculo import InsumosDoDono

    # Os 18 nominais originais: app/docs/BACKLOG.md:1726,1923
    ids = (
        200, 248, 307, 373, 427, 444, 569, 666, 697,
        699, 736, 769, 857, 889, 924, 944, 950, 954,
    )
    pessoas = {
        p.pk: p for p in Colaborador.objects.filter(pk__in=ids)
        .select_related("empresa")
    }
    pagos = defaultdict(list)
    for p in DiaPago.objects.filter(
        colaborador_id__in=ids, mes=10, ano=2026,
        versao="motor", tipo=DiaPago.TIPO_DIA,
    ):
        pagos[p.colaborador_id].append(p)

    # app/ponto/services/cxr_na_lista.py:165-189
    cxr = cxr_lavrado()
    cont = Counter()
    nao_lidos = 0

    for cid in ids:
        c = pessoas.get(cid)
        if c is None or not pagos[cid]:
            nao_lidos += 1
            continue

        ini, fim = janela_fechamento(10, 2026, c.empresa)
        atas = dict(
            CelulaDia.objects.filter(
                colaborador_id=cid, data__range=(ini, fim)
            ).values_list("data", "ata")
        )

        juiz = None
        incompleto = False

        for p in pagos[cid]:
            if not p.horas_falta:
                cont["dias"] += 1
                continue

            ata = atas.get(p.data) or {}
            if ata.get("minutos_previstos") is None:
                incompleto = True
                continue

            cont["dias"] += 1
            previsto = float(ata["minutos_previstos"])

            # Comparacao literal entre os gravados do BACKLOG:1923.
            # Conversao de unidade: app/ponto/services/dia_pago.py:305-308
            if p.horas_falta <= previsto / 60.0:
                continue

            cont["excesso"] += 1

            if juiz is None:
                # Leitor do escritor: app/folha/export.py:125-143
                # app/ponto/services/fechamento.py:1159-1165
                declaradas = minutos_de_falta_por_dia(c, ini, fim)

                # Juiz real sem motor.
                # app/ponto/management/commands/e6_oraculo.py:139-195
                juiz = InsumosDoDono(
                    c, ini, fim, timezone.localdate(agora),
                    agora=agora, sem_motor=True, cxr=cxr(cid, ini),
                )

            cont["excesso_declarado"] += int(
                declaradas.get(p.data, 0) > previsto
            )
            dono = juiz.dono(p.data)
            cont[dono] += 1
            incompleto |= dono is None

        nao_lidos += int(incompleto)

    return (
        len(ids), nao_lidos,
        tuple(cont[k] for k in (
            "dias", "excesso", "excesso_declarado",
            "ESTRUTURA", "CADASTRO", "BATIDA", None,
        )),
        "dias,excessos,declarados_entre_excessos,estrutura,cadastro,"
        "batida,indeterminados; zero completo=MORTA no recorte; "
        "estrutura>0 DIVIDA; demais SEM PROVA",
    )


def obra2118(agora):
    from escala.alimentacao import celulas_do_periodo, vinculos_dos_dias
    from escala.services.escala_certa import escala_certa_no_dia
    from core.feriados import carregar, feriados_de, lugar_do_vinculo
    from ponto.calculador.regras import (
        dobra_de_feriado_do_dia,
        feriado_em_dobra_do_ciclo,
        intermitente_do_tipo,
        rubrica_da_folga,
    )
    from ponto.models import DiaPago

    # app/docs/BACKLOG.md:2118
    casos = [
        (1036, date(2026, 11, 20)),
        (968, date(2026, 11, 2)),
        (968, date(2026, 11, 15)),
        (334, date(2026, 11, 2)),
    ]
    ids = {cid for cid, _ in casos}
    ini = min(d for _, d in casos)
    fim = max(d for _, d in casos)

    celulas = celulas_do_periodo(ids, ini, fim)
    # app/escala/alimentacao.py:346-371
    vinculos = vinculos_dos_dias(casos)
    feriados = carregar(ini, fim)

    pagos = {
        (p.colaborador_id, p.data): p
        for p in DiaPago.objects.filter(
            colaborador_id__in=ids, mes=11, ano=2026,
            versao="motor", tipo=DiaPago.TIPO_DIA,
        )
    }

    rubricas = (
        "horas_trabalhadas",
        "horas_folga_trabalhada",
        "horas_extras_100_feriado",
    )
    resultados = []
    cache = {}
    nao_lidos = 0

    for cid, dia in casos:
        chave = (cid, dia)
        c, p, v = celulas.get(chave), pagos.get(chave), vinculos.get(chave)
        r = concorda = cadastro = diverge = alterada = 0

        if (
            c is None or c.trabalha is None or not c.ata
            or c.ata.get("minutos_realizados") is None
        ):
            nao_lidos += 1

        elif (
            c.origem != "gerada" or c.trabalha
            or c.ata["minutos_realizados"] <= 0
        ):
            alterada = 1

        elif v is None or v.tipo_escala is None:
            cadastro = 1
            nao_lidos += 1

        elif p is None:
            nao_lidos += 1

        else:
            # app/core/feriados.py:70-83,96-98,124-133
            calendario = feriados_de(
                lugar_do_vinculo(v), ini, fim, carregados=feriados
            )

            # app/escala/services/escala_certa.py:49-51
            certa = escala_certa_no_dia(cid, dia, cache)
            tipo = v.tipo_escala

            # Autoridades usadas por particionar_ft.
            # app/ponto/calculador/regras.py:313-377,398-431
            dobra = bool(dobra_de_feriado_do_dia(
                dia, c.ata["minutos_realizados"],
                feriados=calendario,
                feriado_em_dobra=feriado_em_dobra_do_ciclo(tipo.tipo_ciclo),
                calendario_injetado=True,
            ))
            rubrica = rubrica_da_folga(
                escala_certa=certa,
                folga_e_feriado=bool(
                    certa and dobra
                    and v.feriado_vira_folga(dia, feriados=cal

[truncado em 20000 de 28678 caracteres]

## 18/12 18:01 · sessao 218e70e06b6f · PREVISTO-ZERADO-SEM-GUARDA · leitura · origem=Code

RESUMO: bloqueia 5 | proximo: corrigir a ordem nas bordas compostas, estabilizar o cadastro e executar os REDs | onde: app/chamados/views_cobrar.py:218

## 1. Auditoria por decisão do desenho

As linhas das funções existentes referem-se à cópia disponível. As linhas identificadas como **x_1** referem-se à árvore resultante do diff fornecido. A identidade do HEAD, a aplicação efetiva do patch, os testes e o estado de produção estão [nao verificado]. [nao verificado]

### Decisão 1 — Ordem das travas nas bordas

**PARCIAL.** O novo helper adquire Empresas por PK, depois Colaboradores por PK, reconfirma o conjunto e as FKs e desfaz o savepoint quando precisa repetir a aquisição. `app/ponto/services/fechamento.py:2372` (x_1).

Funções modificadas:

- `app/chamados/services/fio.py:745` — `processar_post_fio`.
- `app/chamados/services/materializacao.py:2367` — `travar_o_ato_do_plantio`.
- `app/colaboradores/services/feriado_do_posto.py:298` — `aplicar_marca`.
- `app/colaboradores/services/vinculo.py:53` — `_reler_dono_para_vinculo`.
- `app/colaboradores/services/vinculo.py:199` — `executar_vinculo`.
- `app/colaboradores/services/vinculo.py:478` — `trocar_calendario_de_folga`.
- `app/colaboradores/services/vinculo.py:854` — `encerrar_vinculo`.
- `app/colaboradores/services/vinculo.py:897` — `marcar_trabalha_em_feriado`.
- `app/colaboradores/services/vinculo.py:1002` — `criar_trecho_retroativo`.
- `app/colaboradores/services/vinculo.py:1012` — `corrigir_vinculo_retroativo`.
- `app/colaboradores/services/vinculo.py:1140` — `ajustar_vinculo_pelo_sistema`.
- `app/colaboradores/services/vinculo.py:1157` — `desfazer_ajuste_do_sistema`.
- `app/escala/services/cadastro_tipo.py:143` — `salvar_tipo`.
- `app/escala/views.py:611` — `aplicar_folga_calendario`.
- `app/ferias/services.py:273` — `agendar_ferias_porta`.
- `app/ferias/services.py:511` — `registrar_gozo_historico`.
- `app/ferias/services.py:563` — `executar_agendamento`.
- `app/ferias/services.py:661` — `cancelar_agendamento_dp`.
- `app/ferias/services.py:679` — `executar_cancelamento_admin`.
- `app/ferias/services.py:711` — `_trocar_janela`.
- `app/ferias/services.py:765` — `aprovar_solicitacao`.
- `app/ferias/services.py:881` — `excluir_periodo_aquisitivo`.
- `app/ferias/services.py:957` — `alinhar_status_por_data`.
- `app/ponto/services/ausencia.py:75` — `_travar_donos`.
- `app/ponto/services/ausencia.py:88` — `_abrir_ato`.
- `app/ponto/services/ausencia.py:320` — `criar_ausencia`.
- `app/ponto/services/ausencia.py:1524` — `espelhar_ferias`.
- `app/ponto/services/ausencia.py:1636` — `apagar_ausencias_de_ferias`.
- `app/ponto/services/ausencia.py:1653` — `rejeitar_ausencias_de_ferias`.
- `app/ponto/services/ausencia.py:1911` — `apagar_ausencias_em_ensaio`.
- `app/ponto/services/justificativa.py:112` — `travar_origem_antes`.
- `app/ponto/services/justificativa.py:117` — `_travar_origem_antes`.
- `app/ponto/services/veredito_celula.py:249` — `resolver_horario`.
- `app/ponto/services/veredito_celula.py:349` — `veredito_celula`.
- `app/ponto/views.py:2566` — `lancar_ausencia`.
- `app/ponto/services/fechamento.py:2372` (x_1) — `travar_colaboradores_do_evento`, nova.

**Bloqueio 1 — bordas compostas ainda invertidas.** A validação inline pode levantar `EntregaNaoTravada` com `declara_falta`. Edição de férias, regularização de retorno e alteração de posto também conservam ordens incompatíveis com as novas aquisições. O detalhamento está no item 3. `app/chamados/views_cobrar.py:218`, `app/ferias/views.py:537`, `app/ponto/services/regularizacao.py:89`, `app/colaboradores/services/estrutura.py:77`.

### Decisão 2 — Autoridade de cadastro

**PARCIAL.** Edição e transferência intencionais passaram a adquirir as travas da origem e do destino. Saves completos sem intenção de mudar Empresa preservam a FK gravada. A tela e o Admin de Empresa passam pela mesma trava de entrega. `app/colaboradores/services/colaborador.py:152`, `app/colaboradores/views.py:1518` (x_1), `app/colaboradores/services/estrutura.py:18` (x_1).

Funções modificadas:

- `app/colaboradores/services/colaborador.py:152` — `salvar_inteiro`.
- `app/colaboradores/services/colaborador.py:184` — `salvar_reativacao`.
- `app/colaboradores/views.py:1352` — `editar_colaborador`.
- `app/colaboradores/views.py:1490` — `transferir_posto`.
- `app/colaboradores/services/estrutura.py:18` — `atualizar_empresa`.
- `app/colaboradores/admin.py:21` (x_1) — `EmpresaAdmin.save_model`, nova.

**Bloqueio 2 — autoridade relida incompletamente e conjunto instável.**

- `transferir_posto` continua usando o Posto carregado antes da espera. A edição concorrente do Posto permite alterar sua Empresa, possibilitando gravar no Colaborador a Empresa anterior do destino. `app/colaboradores/views.py:899`, `app/colaboradores/views.py:1501`, `app/colaboradores/views.py:1518` (x_1).
- `executar_vinculo` recebe o veredito calculado anteriormente, incluindo o piso dependente do corte e o vínculo existente. A nova trava relê o dono, mas o veredito continua sendo consumido da foto anterior. `app/colaboradores/services/vinculo.py:64`, `app/colaboradores/services/vinculo.py:129`, `app/colaboradores/services/vinculo.py:209` (x_1).
- Wizard e aplicação de calendário podem reencontrar vínculos que entraram no universo depois da confirmação inicial. Uma nova Empresa ou PK inferior pode provocar recusa do helper. A aplicação de calendário também pode indexar um dono ausente do mapa. `app/escala/services/cadastro_tipo.py:342`, `app/escala/services/cadastro_tipo.py:369`, `app/escala/views.py:647` (x_1).

### Decisão 3 — Guarda dos escritores mensais

**PARCIAL.** Os dois invalidadores aplicam a guarda sob Empresa e Colaborador, antes de dependerem da existência do mensal. O previsto percorre todas as chaves cadastradas. O derivado conserva o savepoint por competência e encerra na primeira falha. A frota conserva agrupamento e pré-veto. `app/ponto/services/fechamento.py:2065` (x_1), `app/ponto/services/fechamento.py:2110` (x_1), `app/ponto/portas/celula.py:118` (x_1).

Funções modificadas:

- `app/ponto/services/fechamento.py:2019` — `invalidar_previsto`.
- `app/ponto/services/fechamento.py:2028` — `invalidar_fechamento`.
- `app/ponto/portas/celula.py:118` — `invalidar_mensal_da_frota`.
- `app/escala/signals.py:138` — `_ec_invalida_previsto`, alteração da docstring.

**Bloqueio 3 — regressão da sonda somente leitura.** A sonda existente executa `SET TRANSACTION READ ONLY` e chama `invalidar_mensal_da_frota(..., somente_leitura=True)`. O x_1 passa incondicionalmente pelo helper, chegando a `SELECT FOR NO KEY UPDATE` nessa transação. A sonda fica incompatível com o caminho de leitura do PostgreSQL. `app/scripts/medir_custo_frota_razao.py:44`, `app/scripts/medir_custo_frota_razao.py:55`, `app/ponto/portas/celula.py:127` (x_1), `app/folha/export.py:612`.

A paridade da sonda precisa contemplar esse consumidor real. Sua execução está [nao verificado].

### Decisão 4 — Portas administrativas e TXT

**PARCIAL.** As cinco operações receberam veto. A aprovação automática do TXT delega ao lote protegido. Reabertura de período verifica a guarda antes do `save()`. A REGEN nominal conserva validação e escrita próprias. `app/ponto/services/fechamento.py:1637` (x_1), `app/ponto/services/fechamento.py:1852` (x_1), `app/folha/views.py:223` (x_1), `app/ponto/portas/regen_exportada.py:177`.

Funções modificadas:

- `app/ponto/services/fechamento.py:1637` (x_1) — `_recusar_mensal_guardado`, nova.
- `app/ponto/services/fechamento.py:1642` (x_1) — `_mensais_livres_do_lote`, nova.
- `app/ponto/services/fechamento.py:1633` — `aprovar_lote`.
- `app/ponto/services/fechamento.py:1645` — `aprovar`.
- `app/ponto/services/fechamento.py:1676` — `reabrir_lote`.
- `app/ponto/services/fechamento.py:1681` — `reabrir`.
- `app/ponto/services/fechamento.py:1771` — `trancar_periodo`.
- `app/ponto/services/fechamento.py:1803` — `reabrir_periodo`.
- `app/ponto/views.py:1280` — `aprovar_fechamento`.
- `app/ponto/views.py:1406` — `reavaliar_vazios`.
- `app/ponto/views.py:1457` — `reabrir_colaborador`.
- `app/ponto/views.py:1484` — `aprovar_colaborador`.
- `app/ponto/views.py:1543` — `reabrir_periodo`.
- `app/folha/views.py:104` — `gerar_dominio_txt`.

**Bloqueio 4 — disparo da tranca antes do commit.** A aprovação agora engloba `trancar_periodo` no atomic da view. Para competências grandes, `disparar_no_ato` inicia processo externo, que pode consultar a competência antes de a tranca estar visível no banco. `app/ponto/views.py:1403` (x_1), `app/ponto/services/fechamento.py:1836` (x_1), `app/chamados/services/competencia_trancada.py:305`, `app/chamados/services/competencia_trancada.py:326`.

**Bloqueio 5 — teste preexistente incompatível com o patch.** O módulo simulado do teste sem banco fornece `invalidar_fechamento` e os leitores da guarda, mas não fornece `travar_colaboradores_do_evento`. A execução do novo `salvar_tipo` encontrará o import ausente antes de chegar às asserções originais. O arquivo ficou fora do diff. `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:83`, `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:323`, `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:382`, `app/escala/services/cadastro_tipo.py:156` (x_1).

Os outros arquivos de teste alterados são: [nao verificado]

- `app/ponto/tests/test_lote7_fato_de_ausencia_acorda_projecao.py:403` — `test_c6b_mover_a_falta_aprovada_pula_a_competencia_do_meio`.
- `app/ponto/tests/test_previsto_zerado_sem_guarda.py:1` (x_1) — arquivo novo, incluindo a classe `PrevistoZeradoSemGuardaTest`.

## 2. Doze mutantes

Cada bloco é independente, preparado sobre o contexto pós-x_1. Os nomes e as linhas dos testes referem-se ao novo arquivo de testes. A aplicação com `git apply` e os vermelhos efetivos estão [nao verificado]. [nao verificado]

O mutante de aprovação em lote cobre também o sexto chamador, o TXT, porque ambos utilizam o mesmo escritor.

### M01 — Previsto sem veto

Deve cair `test_previsto_guarda_toda_chave_e_hash_09`. A linha guardada perde `previsto_em`. `app/ponto/tests/test_previsto_zerado_sem_guarda.py:194`.

```diff
diff --git a/app/ponto/services/fechamento.py b/app/ponto/services/fechamento.py
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -2074,6 +2074,6 @@ def invalidar_previsto(colaborador_id):
             if linhas.filter(mes=mes, ano=ano).exists() and empresas_com_competencia_guardada(
                 mes, ano, empresa_ids=(colaborador.empresa_id,),
             ):
-                linhas = linhas.exclude(mes=mes, ano=ano)
+                pass
         # auto_now não dispara em update.
         return linhas.update(previsto_em=None, atualizado_em=timezone.now())
```

### M02 — Derivado sem veto

Deve cair `test_derivado_guarda_e_sonda_tem_a_mesma_selecao`, já na contagem da sonda. `app/ponto/tests/test_previsto_zerado_sem_guarda.py:204`.

```diff
diff --git a/app/ponto/services/fechamento.py b/app/ponto/services/fechamento.py
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -2120,7 +2120,7 @@ def invalidar_fechamento(colaborador, quando, *, motivo, ate=None, somente_leitura=False):
                         if (mes, ano) in GUARDA_COMPETENCIA and linhas.exists() and empresas_com_competencia_guardada(
                             mes, ano, empresa_ids=(colaborador.empresa_id,),
                         ):
-                            continue
+                            pass
                         if somente_leitura:
                             n += linhas.count()
                         else:
```

### M03 — Aprovação individual sem veto

Deve cair `test_post_aprovar_individual_recusa_guardada`, pela ausência da recusa e alteração da linha. `app/ponto/tests/test_previsto_zerado_sem_guarda.py:765`.

```diff
diff --git a/app/ponto/services/fechamento.py b/app/ponto/services/fechamento.py
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -1680,7 +1680,6 @@ def aprovar(fechamento, *, por):
     with transaction.atomic():
         dono = travar_colaboradores_do_evento([fechamento.colaborador_id])[fechamento.colaborador_id]
-        _recusar_mensal_guardado(dono.empresa_id, fechamento.mes, fechamento.ano)
         if competencia_entregue(dono.empresa_id, fechamento.mes, fechamento.ano):
             fechamento.status = 'aprovado'
             fechamento.aprovado_por = por
             fechamento.aprovado_em = timezone.now()
```

### M04 — Aprovação em lote e reentrega sem veto

Devem cair `test_post_aprovar_lote_misto_retorna_o_persistido` e `test_post_txt_reentrega_preserva_mensal_e_primeira_entrega_carimba`. `app/ponto/tests/test_previsto_zerado_sem_guarda.py:820`, `app/ponto/tests/test_previsto_zerado_sem_guarda.py:943`.

```diff
diff --git a/app/ponto/services/fechamento.py b/app/ponto/services/fechamento.py
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -1662,6 +1662,7 @@ def aprovar_lote(qs, *, por, observacao=None, retornar_ids=False):
     if observacao is not None:
         campos['observacao'] = observacao
     with transaction.atomic():
         ids = _mensais_livres_do_lote(qs)
+        ids = list(qs.order_by('pk').values_list('pk', flat=True))
         n = qs.filter(pk__in=ids).update(**campos)
     return ids if retornar_ids else n
```

### M05 — Reabertura individual sem veto

Deve cair `test_post_reabrir_individual_recusa_guardada`. `app/ponto/tests/test_previsto_zerado_sem_guarda.py:772`.

```diff
diff --git a/app/ponto/services/fechamento.py b/app/ponto/services/fechamento.py
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -1716,7 +1716,6 @@ def reabrir(fechamento):
     with transaction.atomic():
         dono = travar_colaboradores_do_evento([fechamento.colaborador_id])[fechamento.colaborador_id]
-        _recusar_mensal_guardado(dono.empresa_id, fechamento.mes, fechamento.ano)
         fechamento.status = 'aberto'
         fechamento.aprovado_por = None
         fechamento.aprovado_em = None
         fechamento.save(update_fields=['status', 'aprovado_por', 'aprovado_em'])
```

### M06 — Reabertura em lote sem veto

Deve cair `test_post_reavaliar_vazios_preserva_guardada_e_relata_zero`. `app/ponto/tests/test_previsto_zerado_sem_guarda.py:923`.

```diff
diff --git a/app/ponto/services/fechamento.py b/app/ponto/services/fechamento.py
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -1704,6 +1704,7 @@ def reabrir_lote(qs, *, retornar_ids=False):
     from django.db import transaction
 
     with transaction.atomic():
         ids = _mensais_livres_do_lote(qs)
+        ids = list(qs.order_by('pk').values_list('pk', flat=True))
         n = qs.filter(pk__in=ids).update(status='aberto', aprovado_por=None, aprovado_em=None)
     return ids if retornar_ids else n
```

### M07 — Reabertura de período sem veto

Deve cair `test_post_reabrir_periodo_recusa_antes_de_gravar_periodo`. A violação alcança também `PeriodoFechado`. `app/ponto/tests/test_previsto_zerado_sem_guarda.py:780`.

```diff
diff --git a/app/ponto/services/fechamento.py b/app/ponto/services/fechamento.py
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -1848,8 +1848,7 @@ def reabrir_periodo(periodo, *, por, motivo):
         travar_colaboradores_do_evento(
             lambda: Colaborador.objects.filter(empresa_id=periodo.empresa_id).values_list('pk', flat=True),
             empresa_ids=(periodo.empresa_id,),
         )
-        _recusar_mensal_guardado(periodo.empresa_id, periodo.mes, periodo.ano)
         periodo.ativo = False
         periodo.reaberto_por = por
         periodo.reaberto_em = timezone.now()
```

### M08 — K6 anterior à espera

Deve cair `test_escritor_previsto_consulta_k6_depois_da_entrega`. O escritor espera, mas conserva a decisão tomada antes do commit do TXT. `app/ponto/tests/test_previsto_zerado_sem_guarda.py:251`.

```diff
diff --git a/app/ponto/services/fechamento.py b/app/ponto/services/fechamento.py
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -2067,13 +2067,16 @@ def invalidar_previsto(colaborador_id):
     from django.db import transaction
     from ponto.models import FechamentoMensal
 
+    guardadas = {
+        (mes, ano) for mes, ano in GUARDA_COMPETENCIA
+        if empresas_com_competencia_guardada(mes, ano, colaborador_ids=(colaborador_id,))
+    }
+
     with transaction.atomic():
         colaborador = travar_colaboradores_do_evento([colaborador_id])[colaborador_id]
         linhas = FechamentoMensal.objects.filter(colaborador_id=colaborador_id, previsto_em__isnull=False)
         for mes, ano in GUARDA_COMPETENCIA:
-            if linhas.filter(mes=mes, ano=ano).exists() and empresas_com_competencia_guardada(
-                mes, ano, empresa_ids=(colaborador.empresa_id,),
-            ):
+            if (mes, ano) in guardadas and linhas.filter(mes=mes, ano=ano).exists():
                 linhas = linhas.exclude(mes=mes, ano=ano)
         # auto_now não dispara em update.
         return linhas.update(previsto_em=None, atualizado_em=timezone.now())
```

### M09 — Derivado sem trava

Deve cair `test_derivado_espera_empresa_livre`, pela ausência de espera observável. `app/ponto/tests/test_previsto_zerado_sem_guarda.py:263`.

```diff
diff --git a/app/ponto/services/fechamento.py b/app/ponto/services/fechamento.py
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -2105,10 +2105,11 @@ def invalidar_fechamento(colaborador, quando, *, motivo, ate=None, somente_leitura=False):
     from django.db import transaction
+    from colaboradores.models import Colaborador
     from ponto.models import FechamentoMensal
 
     try:
         with transaction.atomic():
-            colaborador = travar_colaboradores_do_evento([colaborador.pk])[colaborador.pk]
+            colaborador = Colaborador.objects.select_related('empresa').get(pk=colaborador.pk)
             comps = competencias_do_fato(colaborador, quando, ate)
             n = 0
             for mes, ano in comps:
                 try:
```

### M10 — FK antiga regravada

Deve cair `test_save_antigo_de_posto_preserva_fk_nova`. `app/ponto/tests/test_previsto_zerado_sem_guarda.py:405`.

```diff
diff --git a/app/colaboradores/services/colaborador.py b/app/colaboradores/services/colaborador.py
--- a/app/colaboradores/services/colaborador.py
+++ b/app/colaboradores/services/colaborador.py
@@ -160,8 +160,6 @@ def salvar_inteiro(colab, operacao, *, empresa_intencional=False):
         if empresa_intencional and colab.pk is not None:
             from ponto.services.fechamento import travar_colaboradores_do_evento
             travar_colaboradores_do_evento([colab.pk], empresa_ids=(colab.empresa_id,))
         _guarda_da_linha(colab, colab.situacao)
-        if not empresa_intencional and colab.pk is not None:
-            colab.empresa_id = Colaborador.objects.values_list('empresa_id', flat=True).get(pk=colab.pk)
         colab.save()
     return colab
```

### M11 — Último TXT revogado aceito

Deve cair `test_revogado_sem_substituta_libera_ambos_e_nao_ressuscita_antigo`, já no `assertFalse` de K6. `app/ponto/tests/test_previsto_zerado_sem_guarda.py:213`.

```diff
diff --git a/app/folha/export.py b/app/folha/export.py
--- a/app/folha/export.py
+++ b/app/folha/export.py
@@ -700,7 +700,7 @@ def competencia_entregue(empresa_id, mes, ano, registro=False, *, exportacoes=None):
     _vig = so_vigentes(anotar_vigencia(list(ExportacaoDominio.objects.filter(
         empresa_id=tripla[0], mes=tripla[1], ano=tripla[2])))
         if exportacoes is None else list(exportacoes))
-    vig = _vig[0] if _vig and _vig[0].invalidada_em is None else None
+    vig = _vig[0] if _vig else None
     if registro:
         return vig
     return vig is not None
```

### M12 — Savepoint por competência retirado

Deve cair `test_controle_savepoint_derivado_preserva_competencia_anterior`. O erro SQL na segunda compe

[truncado em 20000 de 29678 caracteres]

## 18/12 18:00 · sessao f6fc926ef0dc · UI-SETAS-CLASSE · construtor · origem=Code

RESUMO: achado | proximo: Code executar suite, RED e cinco mutantes | onde: app/templates/folha/exportar.html:23-56

## Cura s14

- A troca de empresa, mês ou ano esvazia as duas caixas e cancela o Raio-X pendente. Cada caixa possui sua própria sincronização HTMX. `app/templates/folha/exportar.html:23-56`
- O atalho Raio-X lê o formulário vigente pelo ouvinte existente. Selecionar Todas as empresas encaminha a empresa vazia à resposta prevista pela rota. `app/templates/ponto/fechamento.html:50-59,89` `app/templates/base.html:345-356` `app/folha/views.py:622-626`
- O cabeçalho identifica a razão social escapada ao lado da competência. `app/folha/views.py:674-678`

## RED-CERTO esperado na BASE

| Caso | Teste novo e motivo da falha esperada | [nao verificado]
|---|---|
| N1 | `test_raiox_e_previa_entregues_somem_ao_trocar_empresa_mes_ano`: o Raio-X entregue permanece após cada troca. `app/folha/tests/test_fechamento_para_folha.py:414-458` |
| N2/N3 | `test_raiox_concorre_com_previa_e_resposta_antiga_nao_reaparece`: a resposta atrasada repovoa a caixa. O mesmo teste exige as duas respostas do novo recorte. `app/folha/tests/test_fechamento_para_folha.py:460-504` |
| N4 | `test_atalho_raiox_le_empresa_no_clique_e_respeita_todas`: o endereço conserva E após selecionar F. `app/folha/tests/test_fechamento_para_folha.py:506-521` |
| N5 | `test_raiox_identifica_empresa_com_nome_escapado_no_cabecalho`: falta a razão social escapada no cabeçalho. `app/folha/tests/test_fechamento_para_folha.py:523-528` |

Os testes de interação usam Chromium, HTMX local e fragmentos das rotas reais. `app/folha/tests/test_fechamento_para_folha.py:65-125,414-521`

As asserções anteriores foram preservadas. `app/folha/tests/test_fechamento_para_folha.py:136-412`

## Quem mais lê

- Prévia e formulário do TXT recebem o recorte dos seletores. `app/templates/folha/exportar.html:24-48` `app/folha/views.py:465-471`
- Raio-X em gaveta da Folha também recebe o cabeçalho atualizado. `app/templates/folha/index.html:30-38`
- Menu de Folha e atalho Exportar compartilham o ouvinte de navegação. `app/templates/base.html:259,345-356` `app/templates/ponto/fechamento.html:88-89`
- Permissão, classificação e contagens permanecem nas respectivas funções existentes. `app/folha/views.py:620-645,679-685`

LEI-AKITA: origem=folha/exportar.html e base.html; testemunha=formulário da tela; RED=folha.tests.test_fechamento_para_folha; quem-mais-le=prévia, Raio-X e formulário do TXT; juízes novos=0; padrao=fonte unica. `app/templates/folha/exportar.html:23-56` `app/templates/base.html:345-356`

## Smoke de clique

1. PWA/admin: abrir Fechamento em E, 11/2026, selecionar F e clicar Raio-X sem Filtrar. Conferir F e 11/2026. `app/templates/ponto/fechamento.html:50-89`
2. Selecionar Todas as empresas e clicar Raio-X. Conferir pedido de seleção. `app/folha/views.py:622-626`
3. Em Exportar, entregar Raio-X e trocar empresa, mês e ano. Conferir esvaziamento imediato e descarte da resposta atrasada. `app/templates/folha/exportar.html:23-56`
4. Pedir Raio-X durante a prévia do mesmo recorte e conferir ambos os resultados. `app/templates/folha/exportar.html:24,56`
5. No WebView autorizado, repetir os cliques nas telas administrativas, que estendem `base.html`. `app/templates/ponto/fechamento.html:1` `app/templates/folha/exportar.html:1`
6. Na casca `base_app.html`, abrir Espelho e clicar um dia do calendário. Conferir a navegação ao dia. `app/templates/ponto/espelho.html:1,154`

## Mutantes

Os cinco diffs passaram em `git apply --check`, com três linhas de contexto. A execução da suite, dos REDs e dos mutantes está pendente da sessão certificadora [nao verificado]. [nao verificado]

### nome: s14_raiox_fica

Retira o esvaziamento do Raio-X. Deve morrer em N1. `app/folha/tests/test_fechamento_para_folha.py:454`

```diff
--- a/app/templates/folha/exportar.html
+++ b/app/templates/folha/exportar.html
@@ -23,8 +23,7 @@
     <div class="card" style="padding:1.5rem;display:grid;gap:1rem;"
          hx-include="#sel-empresa,#sel-mes,#sel-ano" hx-sync="#preview-box:replace"
          hx-on:change="document.getElementById('preview-box').replaceChildren();
-                       htmx.trigger(document.getElementById('raiox-box'), 'htmx:abort');
-                       document.getElementById('raiox-box').replaceChildren()">
+                       htmx.trigger(document.getElementById('raiox-box'), 'htmx:abort')">
       <div>
         <label>Empresa *</label>
         <select name="empresa" id="sel-empresa" required hx-get="{% url 'folha:preview_exportacao' %}" hx-target="#preview-box" hx-trigger="change{% if empresa_selecionada %}, load{% endif %}" class="w-full">
```

### nome: s14_raiox_atrasado_volta

Retira o cancelamento da requisição antiga. Deve morrer em N2. `app/folha/tests/test_fechamento_para_folha.py:493-494`

```diff
--- a/app/templates/folha/exportar.html
+++ b/app/templates/folha/exportar.html
@@ -23,7 +23,6 @@
     <div class="card" style="padding:1.5rem;display:grid;gap:1rem;"
          hx-include="#sel-empresa,#sel-mes,#sel-ano" hx-sync="#preview-box:replace"
          hx-on:change="document.getElementById('preview-box').replaceChildren();
-                       htmx.trigger(document.getElementById('raiox-box'), 'htmx:abort');
                        document.getElementById('raiox-box').replaceChildren()">
       <div>
         <label>Empresa *</label>
```

### nome: s14_raiox_cancela_previa

Faz o Raio-X compartilhar a sincronização da prévia. Deve morrer em N3. `app/folha/tests/test_fechamento_para_folha.py:495-498`

```diff
--- a/app/templates/folha/exportar.html
+++ b/app/templates/folha/exportar.html
@@ -53,7 +53,7 @@
         </div>
       </div>
     </div>
-    <button type="button" class="hx-btn" style="font-size:11px;padding:3px 10px;margin:6px 0;" hx-get="{% url 'folha:raiox_export' %}" hx-include="#sel-empresa,#sel-mes,#sel-ano" hx-target="#raiox-box" hx-sync="#raiox-box:replace" hx-swap="innerHTML">🔎 Raio-X da competência</button><div id="raiox-box"></div>
+    <button type="button" class="hx-btn" style="font-size:11px;padding:3px 10px;margin:6px 0;" hx-get="{% url 'folha:raiox_export' %}" hx-include="#sel-empresa,#sel-mes,#sel-ano" hx-target="#raiox-box" hx-sync="#preview-box:replace" hx-swap="innerHTML">🔎 Raio-X da competência</button><div id="raiox-box"></div>
   <div id="preview-box" style="margin-top:1rem;">
       <div style="font-size:12px;color:#6b7280;padding:8px;">Selecione empresa, mes e ano para ver quem entra e quem fica de fora antes de gerar. Competência = mês em que o período de apuração FECHA (corte 21: 21/06→20/07 = competência 07). O TXT sai carimbado com este mês.</div>
     </div>
```

### nome: s14_atalho_raiox_parado

Retira o vínculo do atalho com o formulário. Deve morrer em N4. `app/folha/tests/test_fechamento_para_folha.py:516`

```diff
--- a/app/templates/ponto/fechamento.html
+++ b/app/templates/ponto/fechamento.html
@@ -86,7 +86,7 @@
           <div style="font-size:10px;color:var(--hx-slate-500);text-transform:uppercase;font-weight:700;letter-spacing:.05em;margin-bottom:5px;">Atalhos</div>
           <div style="display:flex;gap:6px;align-items:center;flex-wrap:wrap;">
             <a href="{% url 'folha:exportar' %}?empresa={{ empresa_id|default:'' }}&mes={{ mes }}&ano={{ ano }}" data-folha-form="fc-filtro-competencia" class="hx-stat hx-atalho-fx" style="text-decoration:none;display:inline-flex;align-items:center;border-radius:999px;background:white;border:1px solid #e2e8f0;color:#1e40af;">Folha / Exportar</a>
-            {% if empresa_id %}<a href="{% url 'folha:raiox_export' %}?empresa={{ empresa_id }}&mes={{ mes }}&ano={{ ano }}" data-folha-form="fc-filtro-competencia" class="hx-stat hx-atalho-fx" style="text-decoration:none;display:inline-flex;align-items:center;border-radius:999px;background:white;border:1px solid #e2e8f0;color:#1e40af;">Raio-X da competencia</a>{% endif %}
+            {% if empresa_id %}<a href="{% url 'folha:raiox_export' %}?empresa={{ empresa_id }}&mes={{ mes }}&ano={{ ano }}" class="hx-stat hx-atalho-fx" style="text-decoration:none;display:inline-flex;align-items:center;border-radius:999px;background:white;border:1px solid #e2e8f0;color:#1e40af;">Raio-X da competencia</a>{% endif %}
             {% if empresa_id %}{# CATALOGO-RELATORIOS fatia 1 (censo 26/09, secao D1): o card "Quem cobrar" foi aposentado por CORTE (cobranca por EXCECAO, ranking de % sai) e esta pilula e a porta que o DP de fato usa -- 0 hits no card em 8 dias, mas a pilula esta na tela de Fechamento. Ela passa a levar para a AUDITORIA DE ESPELHOS da mesma empresa. O parametro MUDA DE NOME de proposito: `ranking_furos` lia `?empresa=`, `furos_espelho` le `?empresa_id=` (relatorios/views.py, `f_empresa = request.GET.get('empresa_id')`) -- manter `empresa=` mandaria o admin para a tela SEM empresa, que devolve lista vazia, e vazio por parametro errado e ausencia de sinal lida como sinal bom. O rotulo fica "Quem cobrar": e o nome da PERGUNTA do DP, nao do card que saiu. #}<a href="{% url 'relatorios:furos_espelho' %}?empresa_id={{ empresa_id }}" class="hx-stat hx-atalho-fx" style="text-decoration:none;display:inline-flex;align-items:center;border-radius:999px;background:white;border:1px solid #e2e8f0;color:#1e40af;">Quem cobrar</a>{% endif %}
             <form method="post" action="{% url 'ponto:reavaliar_vazios' %}" style="display:inline;"
                   onsubmit="return hxConfirmSubmit(this, 'Reabrir TODOS os aprovados com conta vazia de {{ mes_nome }} {{ ano }}?')">
```

### nome: s14_cabecalho_sem_empresa

Retira a empresa do cabeçalho. Deve morrer em N5. `app/folha/tests/test_fechamento_para_folha.py:527`

```diff
--- a/app/folha/views.py
+++ b/app/folha/views.py
@@ -671,11 +671,11 @@
             '%s <b style="color:#0f172a;font-weight:700;">%d</b></span>')
     partes.append(
         '<div style="margin-bottom:10px;">'
-        '<div style="font-size:14px;font-weight:700;color:#0f172a;">Raio-X da competencia %02d/%d — %s</div>'
+        '<div style="font-size:14px;font-weight:700;color:#0f172a;">Raio-X da competencia %02d/%d</div>'
         '<div style="font-size:11px;color:#64748b;margin:2px 0 7px;">%d colaboradores no universo '
         '· clique num dia pintado para abrir os chamados do colaborador</div>'
         '<div style="display:flex;flex-wrap:wrap;gap:6px;">%s%s%s%s%s%s%s</div></div>'
-        % (mes, ano, escape(empresa.razao_social), len(itens),
+        % (mes, ano, len(itens),
            _pil % ('#ecfdf5', '#bbf7d0', '#15803d', 'Entram na folha', n_entra),
            _pil % ('#fef2f2', '#fecaca', '#b91c1c', 'Furo de espelho', n_furo),
            (_pil % ('#eff6ff', '#bfdbfe', '#1d4ed8', 'Bateu em ferias', len(fer))) if fer else '',
```

## Estado da entrega

Sintaxe Python conferida e `git diff --check` sem erros nos quatro arquivos alterados.

Suite, comportamento no navegador e efeitos em produção [nao verificado]. [nao verificado]

## 18/12 17:59 · sessao cd68fb8bc431 · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: achado | proximo: executar a sonda de efeito na sombra | onde: app/ponto/motor_calculo_v2.py:3068

A troca amplia exclusivamente a guarda de desconto da pausa gozada. O próprio motor continua calculando trabalhado, base HE, indenização e noturno. A projeção diária utiliza os objetos produzidos pelo escritor `dia_pago.lavrar`, interceptado antes da persistência. (`app/ponto/motor_calculo_v2.py:3068-3101`, `app/ponto/services/dia_pago.py:369-397`)

O F7c reproduz o cadastro 07–19 da bateria efetivamente presente na cópia. (`app/ponto/tests/test_o280_bateria_da_lei.py:1167-1170,2106-2110`)

Execução e impacto efetivo na sombra [nao verificado].

```python
import sys
sys.dont_write_bytecode = True

import datetime as dt
import inspect
import logging
import textwrap
from collections import Counter, defaultdict
from decimal import Decimal
from unittest.mock import patch

from django.conf import settings
from django.db import connection, transaction
from django.utils import timezone

from escala.alimentacao import celulas_do_ato
from escala.models import CelulaDia, EscalaColaborador, TipoEscala
from folha.models import ExportacaoDominio
from folha.export import eventos_do_fechamento_da_competencia
from ponto.models import Batida, DiaPago, FechamentoMensal, PeriodoFechado
from ponto.services import dia_pago
from ponto.services.fechamento import (
    apurar_por_fatia,
    empresas_exportadas_no_escopo,
    empresas_com_competencia_guardada,
    recalcular_fechamento_mes,
    universo_da_competencia,
)
from ponto.janelas import janela_fechamento
from ponto.janela_he import marco_de_saida, minutos_ate_o_marco
from ponto.turnos import _borda_posicional

import ponto.motor_calculo_v2 as m


# Envelope de x_3.
db = connection.settings_dict
if (settings.SETTINGS_MODULE, db['HOST'], db['NAME']) != (
    'config.settings.sombra', 'sombra_db', 'sombra'
):
    raise RuntimeError('fora da sombra')

if connection.in_atomic_block:
    raise RuntimeError('exige transacao propria')

ANO = 2026
COMPS = (10, 11, 12)
MB = m.MotorBase

REAL_12 = m.Motor12x36.calcular_periodo
REAL_MES = MB.calcular_mes
REAL_F = recalcular_fechamento_mes
REAL_P = m._periodos_pelo_marco
REAL_LAVRA = dia_pago.lavrar

MODELOS = (
    Batida, CelulaDia, EscalaColaborador, TipoEscala,
    DiaPago, FechamentoMensal, PeriodoFechado, ExportacaoDominio,
)

CAMPOS_DIA = tuple(dia_pago.CAMPOS_DIA)
CAMPOS_GRADE = set(dia_pago.CAMPOS_GRADE)
CAMPOS_MENSAL = tuple(dia_pago.CAMPOS) + ('horas_extras',)

# Ruido numerico inferior a um decimo de microssegundo
# de minuto fica fora do delta publicado. [nao verificado]
EPS = Decimal('0.0000001')


class FimSonda(Exception):
    pass


class FimProjecao(BaseException):
    pass


class ControleDivergente(Exception):
    pass


class EstadoIncomparavel(Exception):
    pass


def conferir(funcao, numero, trecho):
    linhas, inicio = inspect.getsourcelines(funcao)
    i = numero - inicio
    if not (0 <= i < len(linhas) and trecho in linhas[i]):
        raise RuntimeError('sitio divergente: ' + funcao.__name__)


conferir(REAL_12, 3068, 'if _liq > 360:')
conferir(REAL_MES, 2839, '_pc.minutos_trabalhados')
conferir(REAL_MES, 2847, '_abs[0].minutos_trabalhados')
conferir(REAL_F, 1389, 'leitura[colab.pk]')
conferir(REAL_P, 664, 'periodos_do_dia')
conferir(REAL_LAVRA, 393, 'with transaction.atomic()')

for nome in (
    'somente_leitura', 'calcular_devido', 'propagar_falha',
    'lavrar_dias_pagos', 'retornar_objeto', 'agora',
):
    if nome not in inspect.signature(REAL_F).parameters:
        raise RuntimeError('assinatura divergente: ' + nome)


def contagens():
    return {model._meta.label: model.objects.count() for model in MODELOS}


def negar_lavra(*args, **kwargs):
    raise RuntimeError('tentativa de lavra')


def dias_da_janela(ini, fim):
    return tuple(
        ini + dt.timedelta(days=i)
        for i in range((fim - ini).days + 1)
    )


def decimal(valor):
    return Decimal(str(valor))


def em_minutos(campo, valor):
    if valor is None:
        return None
    fator = 60 if campo.startswith('horas_') or campo == 'saldo_banco_horas' else 1
    return decimal(valor) * fator


def ler_campos(obj, campos):
    return {
        campo: em_minutos(campo, getattr(obj, campo))
        for campo in campos
    }


def delta(antes, depois):
    out = {}

    for campo in antes.keys() | depois.keys():
        a = antes.get(campo)
        b = depois.get(campo)

        if a is None or b is None:
            if a != b:
                raise EstadoIncomparavel()
            continue

        diferenca = b - a
        if abs(diferenca) > EPS:
            out[campo] = diferenca

    return out


def publicado(valores): [nao verificado]
    return {
        campo: round(float(valor), 4)
        for campo, valor in sorted(valores.items())
    }


# L-084: alimentacao do juiz real com as pontas CRUAS.
# app/ponto/motor_calculo_v2.py:1719-1749,1769-1790,2186-2201
# app/ponto/janela_he.py:41-67
def classificar_l084(motor, entrada, saida):
    entrada, saida = m.localizar(entrada), m.localizar(saida)
    dia, origem = motor._dia_do_turno_do_par(entrada)

    if getattr(motor, '_folga_do_par', {}).get(entrada):
        return 'FOLGA_SEM_MARCO'

    md = getattr(motor, '_marcos_do_dia_fn', None)
    if not callable(md):
        return 'L084_SEM_MARCOS'

    def julgar(a, z, d, referencia):
        if a is None or z is None:
            return None

        marcas = md(d) or (None, None)
        hi, hf = marcas[:2]

        if hi is None or hf is None:
            return None

        ms = marco_de_saida(z, hi, hf, a, referencia)
        if ms is None:
            return None

        return motor._cadastro_nao_descreve(
            -minutos_ate_o_marco(a, hi, referencia),
            (ms - z).total_seconds() / 60,
        )

    resposta_par = julgar(entrada, saida, dia, origem)
    if resposta_par is True:
        return 'L084'

    # O juiz da janela tambem julga as bordas do dia inteiro.
    turnos = sorted(
        (
            t for t in (getattr(motor, '_turnos_juiz_calc', None) or ())
            if origem is not None
            and t.data_turno == origem
            and t.entrada is not None
        ),
        key=lambda t: t.entrada.timestamp,
    )

    resposta_dia = None

    if turnos:
        pos = _borda_posicional(turnos)
        ultimo = turnos[-1]

        a = m.localizar(turnos[0].entrada.timestamp)
        z = (
            m.localizar(pos[1].timestamp) if pos is not None
            else m.localizar(ultimo.saida.timestamp)
            if ultimo.saida is not None else None
        )

        resposta_dia = julgar(a, z, origem, origem)

    if resposta_dia is True:
        return 'L084'

    if resposta_par is False or resposta_dia is False:
        return 'L084_NEGATIVA'

    return 'L084_SEM_MARCOS'


# Estado da instrumentacao, renovado para cada passada.
ATUAL = None


def novo_estado(ativar):
    return {
        'ativar': ativar,
        'erro': False,
        'chamadas': Counter(),
        'dias_predicado': set(),
        'dias_elegiveis': set(),
    }


def contexto_da_chamada():
    """
    Le o contexto vivo da composicao e do credito aberto.
    app/ponto/services/fechamento.py:266-276,413-418
    app/ponto/motor_calculo_v2.py:2742-2744,2838-2847
    """
    frame = sys._getframe(1)
    carregar_dono = None
    dia_credito = None
    via = 'AVULSO'

    while frame is not None:
        if frame.f_code is REAL_MES.__code__:
            if frame.f_lineno == 2838:
                via = 'CREDITO_ABERTO'
                dia_credito = frame.f_locals.get('_d_a')
            else:
                via = 'CALCULAR_MES'

        if frame.f_code is apurar_por_fatia.__code__:
            carregar_dono = frame.f_locals.get('carregar_dono')
            break

        frame = frame.f_back

    return via, dia_credito, carregar_dono


def predicado_curto(motor, entrada, saida, e, s, intervalos, dia_jornada):
    """
    Invocado no sitio 3068, depois do recorte real em 3061.

    Exclusoes:
      - ausencia de vinculo: contrato x_4 A.2 / L-099;
      - L-084 positiva: contrato x_4 A.1.

    Pausa entre pares (F10h) fica fora pelo proprio predicado
    intra_real do par. Nenhuma regra SDF e ativada.

    app/ponto/motor_calculo_v2.py:3057-3068,2562
    app/ponto/services/fechamento.py:1020-1081
    app/docs/LEIS.md:118,124
    app/docs/BACKLOG.md:2141,2906
    """
    estado = ATUAL

    try:
        if saida is None or e is None or s is None:
            return False

        bruto = (s - e).total_seconds() / 60
        if not 0 < bruto <= 360:
            return False

        # O argumento intervalos ja foi recortado pela funcao
        # REAL _intervalos_na_janela no sitio 3061.
        pausa = motor._intra_real(intervalos)
        if pausa <= 0:
            return False

        via, dia_credito, carregar_dono = contexto_da_chamada()
        dia_geometrico, _ = motor._dia_do_turno_do_par(entrada)
        dia_pago_motor = dia_jornada or dia_credito or dia_geometrico

        estado['dias_predicado'].add(dia_pago_motor)

        ec = getattr(motor, '_ec', None)

        if ec is None or (
            callable(carregar_dono)
            and carregar_dono(dia_geometrico) is None
        ):
            classe = 'SEM_VINCULO'
        else:
            classe = classificar_l084(motor, entrada, saida)

        elegivel = classe not in ('SEM_VINCULO', 'L084')

        estado['chamadas'][
            type(motor).__name__, via, classe
        ] += 1

        if elegivel:
            estado['dias_elegiveis'].add(dia_pago_motor)

        return estado['ativar'] and elegivel

    except Exception:
        estado['erro'] = True
        raise


def fabricar_motor_em_memoria():
    """
    UNICA troca financeira:
    app/ponto/motor_calculo_v2.py:3068

    O corpo 3072-3094 continua intacto, inclusive desconto
    separado da base HE e guarda da indenizacao.

    Alcanca delegacoes por alterar o metodo da classe:
    Plantao :3831-3834, CE :3845-3856,
    Intermitente :3868.
    """
    linhas, inicio = inspect.getsourcelines(REAL_12)
    fonte = textwrap.dedent(''.join(linhas))

    antigo = 'if _liq > 360:'
    novo = (
        'if _liq > 360 or '
        '_predicado_curto(self, entrada, saida, e, s, '
        'intervalos, dia_jornada):'
    )

    if fonte.count(antigo) != 1:
        raise RuntimeError('sitio da troca ambiguo')

    fonte = fonte.replace(antigo, novo, 1)
    ambiente = dict(vars(m))
    ambiente['_predicado_curto'] = predicado_curto

    exec(
        compile(
            '\n' * (inicio - 1) + fonte,
            REAL_12.__code__.co_filename,
            'exec',
        ),
        ambiente,
    )

    return ambiente['calcular_periodo']


MOTOR_SONDA = fabricar_motor_em_memoria()


def executar(modo, funcao):
    global ATUAL

    estado = novo_estado(ativar=(modo == 'B'))
    anterior = ATUAL
    ATUAL = estado

    # A: original.
    # A0: instrumento presente, troca financeira desligada.
    # B: troca financeira ligada.
    metodo = REAL_12 if modo == 'A' else MOTOR_SONDA

    try:
        with patch.object(m.Motor12x36, 'calcular_periodo', metodo):
            resultado = funcao()

        if estado['erro']:
            raise RuntimeError('predicado incompleto')

        return resultado, estado

    finally:
        ATUAL = anterior


# RED que morde, com o cadastro REAL da bateria em memoria.
# app/ponto/tests/test_o280_bateria_da_lei.py:1167-1170,2086-2110
# app/escala/alimentacao.py:24-51
def f7c():
    from ponto.tests.test_o280_bateria_da_lei import _bats, leitura

    d = dt.date(2026, 9, 2)
    ancora = dt.date(2026, 8, 1)

    te = TipoEscala(
        tipo_ciclo='12x36',
        tipo_base='12x36',
        hora_inicio=dt.time(7),
        hora_fim=dt.time(19),
        hora_inicio_intervalo=dt.time(12),
        hora_fim_intervalo=dt.time(13),
        intervalo_modo='fixo',
        minutos_jornada=660,
    )

    ec = EscalaColaborador(
        tipo_escala=te,
        data_inicio=ancora,
        data_ancora_colaborador=ancora,
        ativa=True,
    )

    motor = m.get_motor(
        te, feriados=set(), datas_previstas_trabalho={d},
    )
    motor.celulas_alimentadas = {}
    motor.folgas_alimentadas = {}

    with celulas_do_ato(
        [ec], d - dt.timedelta(days=2),
        d + dt.timedelta(days=2), {},
    ):
        resultado = motor.calcular_mes(
            _bats(
                d,
                (9, 30, 'E'),
                (12, 0, 'S'),
                (13, 0, 'E'),
                (15, 0, 'S'),
            ),
            d, d,
            tipo_escala=te,
            escala_colaborador=ec,
        )

    lido = leitura(resultado)

    return tuple(
        lido[k] for k in (
            'pares', 'abertos', 'trab', 'intra_descontada',
            'intra_indenizada', 'extra',
        )
    )


def conferir_red():
    a, _ = executar('A', f7c)
    a0, _ = executar('A0', f7c)
    b, pred = executar('B', f7c)

    esperado_main = (1, 0, 330.0, 0.0, 0.0, 0.0)
    esperado_b = (1, 0, 270.0, 60.0, 0.0, 0.0)

    print(
        'F7c',
        'campos', (
            'pares', 'abertos', 'trabalhado_min',
            'descontado_min', 'indenizado_min', 'he_min',
        ),
        'main', a,
        'controle', a0,
        'troca', b,
    )

    if (
        a != esperado_main
        or a0 != a
        or b != esperado_b
        or not pred['dias_elegiveis']
    ):
        print('ERRO_F7c_MUTANTE_NAO_MORDEU')
        raise RuntimeError('F7c divergente')


# Porteira de leitura da lavra diaria.
# app/ponto/services/dia_pago.py:369-397
#
# O escritor REAL monta os objetos DiaPago.
# A interrupcao acontece ANTES do atomic e das duas escritas.
def projetar_dia_pago(captura, fechamento, mes):
    novas = None

    def trace(frame, evento, arg):
        nonlocal novas

        if frame.f_code is not REAL_LAVRA.__code__:
            return None

        if evento == 'line' and frame.f_lineno == 393:
            novas = list(frame.f_locals['novas'])
            raise FimProjecao()

        return trace

    resultado = captura['resultado']
    anterior = sys.gettrace()

    try:
        sys.settrace(trace)

        # Argumentos do escritor efetivo.
        # app/ponto/services/fechamento.py:1463-1491
        REAL_LAVRA(
            captura['colab'], mes, ANO,
            periodos=resultado.periodos,
            ft_certa=captura['_ft_certa'],
            ft_feriado=captura['_ft_feriado'],
            ft_sem_escala=captura['_ft_sem_escala'],
            orfaos_por_dia=captura['_orfaos_por_dia'],
            faltas_por_dia=captura['_faltas_por_dia'],
            atraso_por_dia=captura['_atrasos_dia'],
            credito_por_dia=captura['_creditos_dia'],
            reflexo_dsr=fechamento.horas_reflexo_dsr,
            banco=fechamento.saldo_banco_horas,
            abono_por_dia=captura['_abono_dia'],
            previsto_por_dia=captura['_prev_dia_m'],
            realizado_por_dia=captura['_real_dia_m'],
            dia_da_jornada=resultado.dia_da_jornada,
            furos_do_motor=captura['_furos_afirmaveis'],
            versao='motor',
            versao_motor=captura['_carimbo_regua'],
            regua_por_dia=captura['_regua_por_dia'],
            evento_origem='recalcular_fechamento_mes',
        )

    except FimProjecao:
        pass

    finally:
        sys.settrace(anterior)

    if novas is None:
        raise RuntimeError('projecao nao interceptada')

    return novas


def rodar(mes, cid, ini, fim, agora):
    captura = {}
    creditos = {}
    aceitos = {}
    erro_juiz = False

    def trace(frame, evento, arg):
        nonlocal erro_juiz
        codigo = frame.f_code

        if evento == 'call':
            if codigo is REAL_MES.__code__:
                creditos[frame] = Counter()
                return trace

            if codigo in (REAL_F.__code__, REAL_P.__code__):
                return trace

            return None

        l = frame.f_locals

        if codigo is REAL_P.__code__:
            if evento == 'exception' and frame.f_lineno == 664:
                erro_juiz = True

        elif codigo is REAL_MES.__code__:

            # Le a pausa calculada do par candidato ao credito.
            # app/ponto/motor_calculo_v2.py:2838-2844
            if evento == 'line' and frame.f_lineno == 2839:
                creditos[frame][l['_d_a']] += (
                    l['_pc'].intra_descontada
                )

            # Somente o credito realmente admitido.
            # app/ponto/motor_calculo_v2.py:2845-2857
            if evento == 'line' and frame.f_lineno == 2847:
                p = l['_abs'][0]
                aceitos[id(p)] = (
                    p, creditos[frame][l['_d_a']]
                )

            if evento == 'return':
                creditos.pop(frame, None)

        elif codigo is REAL_F.__code__:
            if evento == 'line' and frame.f_lineno == 1389:
                if l['colab'].pk == cid:
                    captura.update(l)

        return trace

    with transaction.atomic():
        anterior = sys.gettrace()

        try:
            sys.settrace(trace)
            retorno = REAL_F(
                mes, ANO,
                colaborador_ids=[cid],
                somente_leitura=True,
                calcular_devido=True,
                lavrar_dias_pagos=False,
                retornar_objeto=True,
                propagar_falha=True,
                agora=agora,
            )

        finally:
            sys.settrace(anterior)

        if cid not in retorno or not captura or erro_juiz:
            raise RuntimeError('apuracao incompleta')

        if (
            captura['_data_ini'] != ini
            or captura['_data_fim'] != fim
        ):
            raise RuntimeError('janela divergente')

        fechamento = retorno[cid]
        dias = set(dias_da_janela(ini, fim))

        # Mensal efetivo retornado pela porta real.
        # app/ponto/services/fechamento.py:1215-1271,1374-1389
        mensal = ler_campos(fechamento, CAMPOS_MENSAL)

        # Eventos-horas pela autoridade real do exportador.
        # app/folha/export.py:388-475
        eventos = {
            evento: decimal(horas) * 60
            for evento, horas in
            eventos_do_fechamento_da_competencia(fechamento)
        }

        # Rubricas diarias efetivamente produzidas pelo escritor.
        diario = {}
        ajuste = None

        for linha in projetar_dia_pago(captura, fechamento, mes):
            if linha.data is None:
                if ajuste is not None:
                    raise RuntimeError('ajuste duplicado')

                ajuste = ler_campos(linha, dia_pago.CAMPOS_AJUSTE)
                continue

            if linha.data not in dias or linha.data in diario:
                raise RuntimeError('dia pago divergente')

            diario[linha.data] = ler_campos(linha, CAMPOS_DIA)

        if ajuste is None:
            raise RuntimeError('ajuste ausente')

        # Medidas auxiliares lidas do resultado COMPOSTO.
        # A pausa admitida no aberto vem do credito capturado.
        # app/ponto/motor_calculo_v2.py:208-285,2838-2857
        med = defaultdict(Counter)
        r = captura['resultado']

        periodos = r.periodos + r.periodos_ft

        if len({id(p) for p in periodos}) != len(periodos):
            raise RuntimeError('periodo repetido')

        for p in periodos:
            d = r.dia_da_jornada[id(p)]

            if d not in dias:
                raise RuntimeError('dia fora da competencia')

            credito = aceitos.get(id(p), (None, 0))[1]

            valores = {
                'intra_descontada_periodos': p.intra_descontada,
                'intra_descontada_credito_admitido': credito,
                'trabalhado_periodos': p.minutos_trabalhados,
                'base_he_periodos': m._trabalhado_da_base_da_he(p),
                'noturno_relogio_periodos': p.minutos_noturnos_relogio,
                'fora_janela_perio

[truncado em 20000 de 32022 caracteres]

_4452 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
