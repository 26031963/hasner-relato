# CODEX-ESTADO

> Ultima resposta processada: **07/12/2026 10:16** · publicado em **07/12/2026 10:15** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 07/12 10:16 · sessao c2b99430d81b · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

RESUMO: achado 1 | proximo: Code rodar o recorte e os mutantes na pista | onde: app/ponto/tests/test_tela_gestao_he_fatia2_lote_limite.py:257

- **PDF da competência 12.** O dublê agora fornece a flag, o dia de trabalho e a lista vazia de pausas. As asserções de dia herdado e igualdade tela/PDF foram preservadas. Retirar qualquer um dos três atributos reproduziu isoladamente o `AttributeError`. `app/ponto/tests/test_ramo2_heranca_vao.py:685` · `app/ponto/tests/test_ramo2_heranca_vao.py:727`
- **L-031.** Os 16 subcasos mantêm as duas apurações e comparam os dias na ordem dos períodos, consultando o mapa de cada resultado. Restaurar a igualdade direta reproduziu a falha por identidade. Fazer `_intervalo_pre_assinalado` retornar `(None, (), 0)` devolveu 60 minutos indenizados em vez de zero no ramo isolado dos dois motores. `app/ponto/tests/test_he_intra_dobrada.py:90` · `app/ponto/tests/test_he_intra_dobrada.py:116` · `app/ponto/motor_calculo_v2.py:2081`
- **I26-D1.** A O271 alinha 12h ao `hii` por custo. Pelo papel no turno fechado, a ata classifica a batida como entrada e deixa os dois marcos da pausa livres. O fixture declara `intervalo_indenizavel=True` só no D1, preservando **426 minutos trabalhados e 234 de atraso**. Retirar essa configuração devolveu **366 e 294** no check isolado. `app/escala/utils.py:403` · `app/escala/utils.py:514` · `app/docs/LEIS.md:79` · `app/docs/LEIS.md:111` · `app/ponto/tests/test_o280_bateria_da_lei.py:5849`

O vermelho de base segue com `SELO-LE-O-RELATO-ROTACIONADO`. Sintaxe, `git diff --check` e checks em memória passaram. O recorte Django, o aceite RED-CERTO, o opus e o DIFF da rubrica 243 na sombra ficam **[nao verificado]**. O commit ficou pendente porque o Git da worktree grava metadados fora das raízes autorizadas. [app/r.md](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-092125/app/r.md:9) [nao verificado]

## 07/12 10:14 · sessao ff0bdcb0b199 · PAR-PELO-TURNO · construtor · origem=Code

RESUMO: bloqueia 2 | proximo: Code rodar a suíte com Django e registrar o commit | onde: app/ponto/turnos.py:1866

O commit `2e3ccd605` levou a chamada ao pareador para dentro do carregador. A cura devolve a chamada direta a `turnos_do_colab`. O carregador entrega os dados, e a casca e `CargaDaJanela.turnos` usam o mesmo corpo puro. [turnos.py:1866](/home/ronald/wt-codex-par-pelo-turno-222914/app/ponto/turnos.py:1866) · [turnos.py:3138](/home/ronald/wt-codex-par-pelo-turno-222914/app/ponto/turnos.py:3138)

**RED-CERTO.** Na base, o selo falhou na asserção da chamada direta. Com a cura, passaram os cinco testes estruturais executados com `unittest.TestCase` em memória. O mutante substitui a chamada da casca por `return []` e faz o selo falhar na mesma asserção. [Selo:187](/home/ronald/wt-codex-par-pelo-turno-222914/app/ponto/tests/test_selo_motor_nao_pareia_pelo_tipo_gravado.py:187) · [Comando reproduzível](/home/ronald/wt-codex-par-pelo-turno-222914/app/r.md:22) [nao verificado]

```bash
PYTHONDONTWRITEBYTECODE=1 python3 -m unittest \
  ponto.tests.test_selo_motor_nao_pareia_pelo_tipo_gravado \
  ponto.tests.test_gestao_he_c9 \
  ponto.tests.test_motor_he_c9 \
  ponto.tests.test_par_pelo_turno
```

O comando terminou com quatro erros de importação do Django. O selo completo e os testes da obra ficam [nao verificado]. O commit ficou pendente pela proibição de `git commit` no brief. A mensagem com `OBRA` e `LEI-AKITA` está no relatório. [Resultado da execução](/home/ronald/wt-codex-par-pelo-turno-222914/app/r.md:10) · [Mensagem de commit](/home/ronald/wt-codex-par-pelo-turno-222914/app/r.md:74) [nao verificado]

## 07/12 10:14 · sessao a54880a2451d · FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO · construtor · origem=Code

Corrigi o teste do desfazer. Ele agora chama `retratar_humano.desfazer`, a mesma porta da view, e verifica que o mensal passa de `0` a `1` antes dos callbacks. A porta já pede a relavra no ato ao escritor único. O c3 confirma a invalidação da jornada de 23/10, a lavra de 10/2026 e a preservação de 11/2026, marcada como entregue no cenário. [views.py:3481](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/ponto/views.py:3481) · [retratar_humano.py:204](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/ponto/services/retratar_humano.py:204) · [teste da publicação:246](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:246) · [c3:69](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/ponto/tests/test_folha_online_defasagem_c3_sem_banco.py:69) [nao verificado]

**RED e mutantes em memória**

- O teste antigo chamava `anotar` sem `relavrar_no_ato` e falhava com `0 != 1`. No teste corrigido, forçar `desfez_retratacao = False` ou adiar a relavra para `on_commit` devolveu o mesmo `0 != 1`. [r.md:5](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/r.md:5) · [r.md:11](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/r.md:11) [nao verificado]
- No c3, usar só a data da saída eliminou a consulta de outubro. Antecipar a jornada em um dia produziu `22/10` onde o teste esperava `23/10`. Desativar o veto da competência entregue produziu uma segunda invalidação, em `24/10`. [r.md:12](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/r.md:12) · [r.md:13](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/r.md:13) [nao verificado]

**Validação local:** 20 testes sem banco passaram. O recorte ampliado de 66 casos teve um erro de importação de `django.db`, reproduzido isoladamente. O vermelho de base da fatia 2 segue com `SELO-LE-O-RELATO-ROTACIONADO`. [r.md:17](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/r.md:17) · [r.md:18](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/r.md:18) [nao verificado]

A pista fica com a sessão. Certificação do Code e verificação do opus [nao verificado]. O commit ficou pendente porque os metadados Git da worktree ficam fora das raízes autorizadas para escrita. [r.md:19](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/r.md:19) [nao verificado]

## 07/12 10:13 · sessao b11b6d10d35e · ORACULO-E6-43-DEFEITOS · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: recuperar na VM a normalizacao de nome e o mapa de empresas do gerador do TSV | onde: app/docs/RELATO.md:912

A rubrica **25 / 0025** é `adicional_noturno`. O export lê `FechamentoMensal.horas_noturnas`, em horas, e `_rubricas_map` dá precedência ao cadastro ativo da empresa sobre o global. A sonda confere código e tipo em cada empresa. O corte 21 produz **21/10/2026 a 20/11/2026**, inclusive. O corte efetivo e o mapa das três empresas serão conferidos pela sonda na VM. `app/folha/export.py:34`, `app/folha/export.py:442`, `app/folha/export.py:461`, `app/folha/export.py:1100`, `app/ponto/models.py:416`, `app/ponto/janelas.py:22`, `app/ponto/janelas.py:48` [nao verificado]

### Régua da sonda

- **Batidas e dia.** O universo é a união de colaboradores com `CelulaDia`, batida apurável na janela civil ou fechamento da competência, sem filtro de situação ou de status do fechamento. O pareador lê o histórico de batidas apuráveis e atribui a madrugada ao `data_turno`. A sonda usa a borda posicional da L-115 quando o juiz a reconhece. Ela usa os instantes das batidas e conserva o trecho trabalhado após a saída prevista, conforme a emenda da L-097. A classificação desse trecho como HE fica fora da medição. `app/ponto/turnos.py:2997`, `app/ponto/turnos.py:3122`, `app/ponto/turnos.py:3200`, `app/docs/LEIS.md:115`, `app/docs/LEIS.md:117`, `app/docs/LEIS.md:119`, `app/docs/LEIS.md:153`, `app/docs/CORTES.md:645`
- **Pausa.** L-032 retira o intervalo cadastrado da jornada. A pausa efetiva reconhecida pelo pareador usa seus próprios instantes, inclusive quando deslocada dentro do envelope. A pausa fixa sem par reconhecido usa a janela declarada do dia, limitada ao trecho de trabalho. A sonda desconta a interseção da pausa com a mesma janela noturna da jornada, inclusive na prorrogação. As pausas fixas do previsto vêm do DNA da célula, inclusive o segundo par. `app/docs/LEIS.md:80`, `app/ponto/turnos.py:485`, `app/ponto/turnos.py:690`, `app/ponto/turnos.py:1234`, `app/escala/models.py:1177`, `app/docs/BACKLOG.md:2851`, `app/docs/PROMPTS.md:1759`
- **Janela, redução e prorrogação.** A janela-base é 22h–05h. A hora legal é de 52min30s, salvo o afastamento cadastrado da redução no 12x36. Para CLT declarada, a prorrogação fica desligada no 12x36 e ligada na jornada comum. Em CCT vale o flag do sindicato vigente, resolvido por empresa e praça do vínculo do dia. A aplicação da praça vence a geral e o empate é lacuna de cadastro. A sonda consulta essa régua no dia do turno. Usa como evidência de continuidade o trabalho na madrugada e a cauda da mesma jornada fechada, preservando a continuidade através de pausa reconhecida. O percentual do adicional não entra na conversão da referência em horas. `app/docs/LEIS.md:83`, `app/docs/LEIS.md:84`, `app/core/models.py:34`, `app/core/models.py:72`, `app/core/models.py:119`, `app/core/regua_cct.py:153`, `app/core/regua_cct.py:231`, `app/core/regua_cct.py:297`, `app/core/regua_cct.py:352`, `app/docs/PROMPTS.md:1937`, `app/folha/export.py:34`, `app/folha/export.py:461`
- **Escala e gravado.** O previsto diário usa `CelulaDia.trabalha`, `EC.marcos_do_dia` e `EC.pausas_do_dia`, respeitando a virada. O fechamento guarda o total mensal. A leitura diária vem de `DiaPago`, `tipo=dia`, `versao=motor`, via `rubricas_do_dia()['noturnas']`. A ausência de linha diária fica como `null`. A sonda mostra o resíduo entre o mensal e a soma das linhas diárias disponíveis, sem atribuí-lo a um dia. `app/escala/models.py:1109`, `app/escala/models.py:1177`, `app/escala/models.py:1692`, `app/escala/servico_jornada.py:69`, `app/ponto/models.py:314`, `app/ponto/models.py:401`, `app/ponto/services/dia_pago.py:583`, `app/ponto/services/dia_pago.py:947`
- **Diferenças.** `dif_a` é referência pelas batidas menos horas do fechamento. `dif_b` é referência pela escala menos referência do TSV. As duas convertem a soma mensal para horas centesimais no fim. `dias_dif_a` conta diferenças diárias observadas, inclusive quando se cancelam no mês. Uma diferença mensal com dias desconhecidos ou resíduo precisa dessa evidência antes de ser atribuída a defeito com data. `dif_b=0` mostra coincidência com a escala no recorte, sem verificar o procedimento do DP. `app/folha/export.py:34`, `app/ponto/services/fechamento.py:1187`, `app/ponto/services/dia_pago.py:947`, `app/docs/RELATO.md:912` [nao verificado]

lei: L-032 manda deduzir a duração cadastrada, mas não dá posição no relógio à pausa livre ou ao complemento de uma pausa curta. Se posições possíveis mudarem o total noturno, a sonda emite `ERRO LeiPendente` e deixa o lado indeterminado. Também pede revisão se a posição puder mudar a própria incidência da prorrogação. `app/docs/LEIS.md:80`, `app/ponto/turnos.py:690`, `app/ponto/juiz_batida.py:379`, `app/docs/PROMPTS.md:1759`

lei: L-032 não define janela, redução ou prorrogação. A janela-base vem da regra escrita e o cadastro expõe a prorrogação, sem campos de início e fim em `Sindicato`. O código cadastral só representa o afastamento da redução no 12x36, embora o registro da cláusula 10 do SINEEPRES cite hora de 60 minutos. A sonda sinaliza a combinação identificada como SINEEPRES/SINDEPRESTEM fora do 12x36, com noturno positivo, em vez de adjudicar a referência. A identificação e a configuração efetivas na VM estão [nao verificado]. `app/docs/LEIS.md:80`, `app/docs/LEIS.md:83`, `app/docs/LEIS.md:84`, `app/core/models.py:34`, `app/core/regua_cct.py:153`, `app/docs/PROMPTS.md:1293`

### Uso pela sessão

O anexo `base_sonda_contraste5.py` fornecido não contém a função de normalização nem o casamento do TSV. A cópia confirma o contrato de SHA-256 do nome completo, sem `cod_colab`. Na VM, a sessão deve antepor ao bloco a **função pura original** `normalizar_nome_gab(nome)` e o dicionário `EMPRESAS_TSV` com as chaves do produtor, no formato `{rotulo_tsv: empresa_id}`. Os aliases do exemplo não demonstram a correspondência com os IDs. O bloco reporta falta desse insumo sem apresentar `dif_b` ou contar falsos `sem_gabarito`. `app/docs/RELATO.md:912`, `app/docs/RELATO.md:918` [nao verificado]

O wrapper da cópia monta `/app/logs` em `tmpfs` e passa apenas a sonda. Se o TSV não estiver visível no contêiner, a sessão pode antepor `GAB_TSV` com o **texto lido do arquivo na própria VM**, pelo mesmo mecanismo de injeção já registrado. A sonda aceita essa entrada ou abre `GAB` em leitura. Ela escreve as três `TABELA`, os `ERRO` e o `FIM`, nessa ordem, antes de `COLAB` e `DIA`. O bloco está entregue aqui em formato de `r.md`. A execução Django, os totais e os dados da VM estão [nao verificado]. `bin/sonda_leitura.sh:203`, `bin/sonda_leitura.sh:214`, `bin/sonda_leitura.sh:235`, `app/docs/RELATO.md:918`

### Sonda

```python
import builtins
import csv
import inspect
import io
import json
import re
from collections import Counter, defaultdict
from datetime import date, datetime, timedelta
from decimal import Decimal
from hashlib import sha256
from unittest.mock import patch

from django.utils import timezone

from colaboradores.models import Colaborador, Empresa
from core.regua_cct import regua_para
from escala.alimentacao import celulas_do_periodo, vinculos_dos_dias
from escala.models import CelulaDia
from folha.export import _rubricas_map, janela_competencia
from ponto import turnos
from ponto.juiz_batida import intervalo_cadastrado
from ponto.models import DiaPago, FechamentoMensal
from ponto.services.dia_pago import rubricas_do_dia

ANO, MES = 2026, 11
INI, FIM = date(2026, 10, 21), date(2026, 11, 20)
EMPRESAS = (2, 3, 4)
GAB = "logs/INVENTARIO-PELA-REGRA/gabarito_c1/gabarito_hash.tsv"
COLUNAS = ("empresa", "cod_colab", "nome_sha256", "cod_rubrica", "referencia")
ZERO = Decimal(0)
CENT = Decimal("0.01")
PREC_DIA = Decimal("0.000001")
MIN_DIA, NOITE_INI, NOITE_FIM = 1440, 22 * 60, 5 * 60

ERROS = []
DETALHES = []


class Insumo(ValueError):
    pass


class LeiPendente(ValueError):
    pass


def registrar(exc, etapa, empresa=None, cid=None, dia=None):
    partes = [f"etapa={etapa}"]
    if empresa is not None:
        partes.append(f"empresa={empresa}")
    if cid is not None:
        partes.append(f"colab_id={cid}")
    if dia is not None:
        partes.append(f"dia={dia}")
    # Mensagens do ORM ou do parser podem incorporar dados individuais.
    if isinstance(exc, (Insumo, LeiPendente, OSError)):
        msg = str(exc) if not isinstance(exc, OSError) else "falha de leitura"
        partes.append(msg.replace("\n", " ").replace("\r", " "))
    ERROS.append((empresa, f"ERRO {type(exc).__name__} {' '.join(partes)}"))


def geometria():
    # Na cópia, os únicos dois imports locais desse cálculo buscam o
    # limiar da L-084 (app/ponto/turnos.py:1447 e :1708).
    # Executa em namespace privado a mesma geometria, com o limiar escrito
    # em app/docs/LEIS.md:116. Não altera o módulo nem o arquivo.
    fonte = inspect.getsource(turnos)
    nome_modulo = "ponto." + "motor_calculo_v2"
    importacao = f"from {nome_modulo} import {'Motor' + 'Base'} as _MB"
    limite = "_MB.CADASTRO_NAO_DESCREVE_MIN"
    if fonte.count(importacao) != 2 or fonte.count(limite) != 3:
        raise Insumo("revisar dependencias da geometria desta copia")
    fonte = fonte.replace(importacao, "pass").replace(limite, "180")
    escopo = {"__name__": turnos.__name__, "__file__": turnos.__file__}
    exec(compile(fonte, turnos.__file__, "exec"), escopo)
    return escopo["turnos_do_colab"]


def ler_gabarito():
    normalizar = globals().get("normalizar_nome_gab")
    empresas_tsv = globals().get("EMPRESAS_TSV")
    if not callable(normalizar) or not isinstance(empresas_tsv, dict):
        raise Insumo("faltam normalizador original e mapa de empresas do produtor TSV")
    if not set(EMPRESAS).issubset(empresas_tsv.values()):
        raise Insumo("mapa TSV sem todas as empresas do recorte")

    texto_vm = globals().get("GAB_TSV")
    entrada = (
        open(GAB, "r", encoding="utf-8-sig", newline="")
        if texto_vm is None
        else io.StringIO(texto_vm.removeprefix("\ufeff"), newline="")
    )
    valores = defaultdict(list)
    with entrada as arquivo:
        leitor = csv.DictReader(arquivo, delimiter="\t", strict=True)
        if tuple(leitor.fieldnames or ()) != COLUNAS:
            raise Insumo("cabecalho TSV inesperado")
        for row in leitor:
            if None in row or any(value is None for value in row.values()):
                raise Insumo(f"TSV linha={leitor.line_num} numero de campos invalido")
            if row["cod_rubrica"].strip().lstrip("0") != "25":
                continue
            empresa = empresas_tsv.get(row["empresa"].strip())
            if empresa is None:
                raise Insumo(f"TSV linha={leitor.line_num} empresa sem mapa")
            if empresa not in EMPRESAS:
                continue
            nome_hash = row["nome_sha256"].strip().lower()
            ref = row["referencia"].strip()
            if not re.fullmatch(r"[0-9a-f]{64}", nome_hash):
                raise Insumo(f"TSV linha={leitor.line_num} hash invalido")
            if not re.fullmatch(r"[0-9]+(?:,[0-9]{1,2})?", ref):
                raise Insumo(f"TSV linha={leitor.line_num} referencia invalida")
            valores[(empresa, nome_hash)].append(Decimal(ref.replace(",", ".")))
    if not valores:
        raise Insumo("TSV sem linhas da rubrica 25 no recorte")
    return normalizar, valores


def universo(empresa):
    celulas = CelulaDia.objects.filter(
        colaborador__empresa=empresa, data__range=(INI, FIM)
    )
    batidas = turnos.batidas_apuraveis(None).filter(
        colaborador__empresa=empresa, timestamp__date__range=(INI, FIM)
    )
    mensais = dict(FechamentoMensal.objects.filter(
        colaborador__empresa=empresa, ano=ANO, mes=MES
    ).order_by().values_list("colaborador_id", "horas_noturnas"))
    ids = set(mensais)
    for qs in (celulas, batidas):
        ids.update(qs.order_by().values_list("colaborador_id", flat=True).distinct())
    return ids, mensais


def minuto(ts):
    if timezone.is_aware(ts):
        ts = timezone.localtime(ts)
    return ts.date().toordinal() * MIN_DIA + ts.hour * 60 + ts.minute


def marca(dia, hora):
    return minuto(datetime.combine(dia, hora))


def trechos_previstos(colab, dia, cel, ec, celulas):
    dna = (cel.dna or {}) if cel is not None else {}
    tipo = ec.tipo_escala if ec is not None else None
    if ec is not None:
        hi, hf, _, _ = ec.marcos_do_dia(dia, celulas=celulas)
        pausas = ec.pausas_do_dia(dia, celulas=celulas)
    else:
        marcos = dna.get("marcos") or {}
        horas = {
            chave: datetime.strptime(hora, "%H:%M").time()
            for _, chave, hora in CelulaDia.marcos_presentes(marcos)
        }
        hi, hf = horas.get("hi"), horas.get("hf")
        pausas = [(horas.get(a), horas.get(z)) for a, z in CelulaDia.PARES_PAUSA_DNA]

    livre = dna.get("intervalo_livre")
    if livre is None and tipo is not None:
        livre = tipo.intervalo_modo == tipo.INTERVALO_DURACAO
    if livre and tipo is None:
        raise LeiPendente("pausa por duracao sem modelo do dia")
    duracao = intervalo_cadastrado(tipo, dia=dia)[0] if livre else 0

    bordas = None
    if hi is not None and hf is not None:
        a, z = marca(dia, hi), marca(dia, hf)
        bordas = (a, z + MIN_DIA if z <= a else z)

    fixas = []
    for inicio, fim in pausas:
        if inicio is None and fim is None:
            continue
        if inicio is None or fim is None or bordas is None:
            raise LeiPendente("pausa fixa com marcos incompletos")
        a, z = marca(dia, inicio), marca(dia, fim)
        if a < bordas[0]:
            a += MIN_DIA
        while z < a:
            z += MIN_DIA
        if not (bordas[0] <= a < z <= bordas[1]):
            raise LeiPendente("pausa fixa fora dos marcos do dia")
        if fixas and a < fixas[-1][1]:
            raise LeiPendente("pausas fixas fora de ordem ou sobrepostas")
        fixas.append((a, z))
    if bordas is None and cel is not None and cel.trabalha is True:
        raise LeiPendente("celula de trabalho sem marcos de inicio e fim")
    return bordas, fixas, duracao


def batidas_do_dia(do_dia):
    pos = turnos._borda_posicional(do_dia)
    if pos is not None:
        primeiro, ultimo, (a, z) = pos
        return (
            [(minuto(primeiro.entrada.timestamp), minuto(ultimo.timestamp))],
            [(minuto(a), minuto(z))],
        )
    trechos, pausas = [], []
    for turno in do_dia:
        if turno.entrada is None or turno.saida is None or turno.aberto:
            raise LeiPendente("turno sem ambas as bordas confirmadas")
        a, z = minuto(turno.entrada.timestamp), minuto(turno.saida.timestamp)
        if z < a:
            raise LeiPendente("bordas do turno invertidas")
        trechos.append((a, z))
        pausas.extend((minuto(i), minuto(f)) for i, f in turnos.intervalos_do_turno(turno))
    return trechos, sorted(set(pausas))


def pausas_pelas_batidas(reais, fixas, duracao):
    # L-032 e envelope do pareador em app/ponto/turnos.py:1234-1239.
    faltam = max(0, duracao - sum(z - a for a, z in reais))
    usadas = set()
    janelas = list(reais)
    for a, z in fixas:
        candidatas = [
            par for par in reais
            if abs(par[0] - a) <= 90 and abs(par[1] - z) <= 90
        ]
        if len(candidatas) > 1 or any(par in usadas for par in candidatas):
            raise LeiPendente("casamento ambiguo de pausa batida com pausa fixa")
        if candidatas:
            par = candidatas[0]
            usadas.add(par)
            faltam += max(0, (z - a) - (par[1] - par[0]))
        elif reais and len(fixas) == 1:
            raise LeiPendente("pausa batida e janela fixa sem correspondencia")
        else:
            janelas.append((a, z))
    return janelas, faltam


def minutos_noturnos(trechos, pausas, sem_posicao, prorrogacao):
    # Minuto civil local (app/ponto/turnos.py:567 e :588).
    # União evita contar a mesma marca ou janela duas vezes.
    pausa = {m for a, z in pausas for m in range(a, z)}
    trabalho, noite = set(), set()
    for a, z in trechos:
        parte = set(range(a, z)) - pausa
        trabalho.update(parte)
        noite.update(m for m in parte if m % MIN_DIA >= NOITE_INI or m % MIN_DIA < NOITE_FIM)
        if not prorrogacao:
            continue
        for ordinal in range(a // MIN_DIA, z // MIN_DIA + 1):
            virada = ordinal * MIN_DIA
            cinco = virada + NOITE_FIM
            if z <= cinco:
                continue
            madrugada = sum(m in parte for m in range(virada, cinco))
            cauda = parte.intersection(range(cinco, z))
            if madrugada and cauda:
                if madrugada <= sem_posicao:
                    raise LeiPendente("pausa sem posicao pode mudar a prorrogacao")
                noite.update(cauda)

    if sem_posicao > len(trabalho):
        raise LeiPendente("duracao cadastrada excede o trecho disponivel")
    # Menor e maior desconto noturno possíveis para a duração sem posição.
    minimo = max(0, sem_posicao - len(trabalho - noite))
    maximo = min(len(noite), sem_posicao)
    if minimo != maximo:
        raise LeiPendente("posicao da pausa cadastrada muda os minutos noturnos")
    return len(noite) - minimo


def minutos_legais(trechos, pausas, sem_posicao, regua, ciclo, cct_pendente):
    relogio = minutos_noturnos(
        trechos, pausas, sem_posicao, regua["prorrogacao_noturna_pos5h"]
    )
    if not relogio:
        return ZERO
    if cct_pendente:
        raise LeiPendente("regime ou aplicacao CCT sem resolucao")
    if not ciclo:
        raise LeiPendente("ciclo do turno sem cadastro para resolver hora reduzida")
    fonte = regua["fonte"].upper()
    if ciclo != "12x36" and ("SINEEPRES" in fonte or "SINDEPRESTEM" in fonte):
        raise LeiPendente("hora de 60 min da clausula sem campo para este ciclo")
    if ciclo == "12x36" and regua["hora_reduzida_afastada_12x36"]:
        return Decimal(relogio)
    return Decimal(relogio) * 8 / 7


def referencia(minutos):
    # Mesma unidade e operação de arredondamento do TXT
    # (app/folha/export.py:34-43), aplicada depois da soma mensal.
    if minutos is None:
        return None
    return Decimal(round(float(minutos / 60) * 100)) / 100


def total(valores):
    return None if any(v is None for v in valores) else sum(valores, ZERO)


def subtrair(a, b):
    return None if a is None or b is None else a - b


def json_detalhe(obj):
    return json.dumps(obj, ensure_ascii=True, default=str, separators=(",", ":"))


def sondar_colab(colab, mensal, calcular_turnos, rubrica_ok, ref_gab):
    eid, cid = colab.empresa_id, colab.pk
    celulas = celulas_do_periodo([cid], INI, FIM)
    linhas = {linha.data: linha for linha in DiaPago.objects.filter(
        colaborador_id=cid, ano=ANO, mes=MES, versao="motor",
        tipo=DiaPago.TIPO_DIA, data__range=(INI, FIM),
    )}
    por_dia = defaultdict(list)
    a_disponivel = calcular_turnos is not None
    if a_disponivel:
        try:
            for turno in calcular_turnos(colab, INI, FIM):
                por_dia[turno.data_turno].append(turno)
        except Exception as exc:
            registrar(exc, "parear", eid, cid)
            a_disponivel = False

    dias = sorted({d for _, d in celulas} | linhas.keys() | por_dia.keys())
    chaves = [(cid, d) for d in (dias or [FIM])]
    vinculos = vinculos_dos_dias(chaves)
    valores_a, valores_b, dias_diff = [], [], []
    cct_pendente = False
    sem_linha_diaria = 0
    regime = (colab.empresa.regime_trabalhista or "").strip()

    for chave in chaves:
        dia = chave[1]
        cel, ec = celulas.get(chave), vinculos[chave]
        ciclo = ((cel.dna or {}).get("tipo_ciclo") if cel is not None else None)
        if ciclo is None and ec is not None:
            ciclo = ec.tipo_escala.tipo_ciclo
        try:
            regua = regua_para(colab, dia, tipo_ciclo=ciclo)
            cct_dia = regime != "clt" and regua["reg

[truncado em 20000 de 29460 caracteres]

## 07/12 10:05 · sessao 2cdbf1da2bc3 · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: bloqueia 3 | proximo: completar o duble do PDF, corrigir a comparacao do RED e conferir a elegibilidade B1 no I26-D1 | onde: app/ponto/motor_calculo_v2.py:2087

O recorte tem **18 falhas e 1 erro**. Três métodos concentram os 18 registros da CURA, já contando os 16 subcasos do RED L-031. O outro método é da BASE. `app/ponto/tests/test_he_intra_dobrada.py:115` · `app/ponto/tests/test_o280_bateria_da_lei.py:1321` · `app/ponto/tests/test_ramo2_heranca_vao.py:720` · `app/ponto/tests/test_tela_gestao_he_fatia2_lote_limite.py:257`

### `test_RED_pdf_comp12_le_a_apuracao_da_tela_com_a_vespera_inteira`

- **CURA.** O teste e o dublê são iguais no main `c42327017` e na cura `f5a87d3f0`. O caminho do main não lê a flag. A cura passou a lê-la durante a apuração da tela, antes da chamada ao PDF. Resultado integral do teste no main [nao verificado]. `app/ponto/tests/test_ramo2_heranca_vao.py:680` · `app/ponto/tests/test_ramo2_heranca_vao.py:720` · main `app/ponto/motor_calculo_v2.py:3061` · cura `app/ponto/motor_calculo_v2.py:3114`
- **Causa.** O `SimpleNamespace` de `tipo_escala` não tem `intervalo_indenizavel`, que o novo ramo lê diretamente. `app/ponto/tests/test_ramo2_heranca_vao.py:40` · `app/ponto/motor_calculo_v2.py:2112`
- **Próxima volta.** Completar o dublê local. O cenário usa vínculo sem pausa cadastrada. Declarar a flag e, se usar `False` como no default do modelo, fornecer também o contrato de dia de trabalho e de lista de pausas vazia. Preservar as asserções de dia herdado e igualdade tela/PDF. `app/escala/models.py:108` · `app/ponto/motor_calculo_v2.py:2111` · `app/ponto/tests/test_ramo2_heranca_vao.py:684` · `app/ponto/tests/test_ramo2_heranca_vao.py:724`

### `test_RED_L031_pausa_ausente_obedece_ao_vinculo_do_dia`

- **CURA, 16 subcasos.** O método foi acrescentado pela cura. São oito casos de `Motor12x36` e oito de `MotorComercial`, com `False` e `True` para cada pausa ausente, completa, curta e abaixo do piso. Todos os tracebacks chegam à última asserção, depois das verificações de previsto, desconto, indenização, trabalhado e HE. Main `app/ponto/tests/test_he_intra_dobrada.py:77` · cura `app/ponto/tests/test_he_intra_dobrada.py:78` · `app/ponto/tests/test_he_intra_dobrada.py:89` · `app/ponto/tests/test_he_intra_dobrada.py:104` · `app/ponto/tests/test_he_intra_dobrada.py:115`
- **Causa.** A igualdade dos dois `ResultadoMes` inclui `dia_da_jornada`. O motor já indexava esse mapa por `id(periodo)`, e cada execução cria outro período para a mesma data. Main `app/ponto/motor_calculo_v2.py:2744` · cura `app/ponto/motor_calculo_v2.py:313` · `app/ponto/motor_calculo_v2.py:2797`
- **Próxima volta.** Manter as duas execuções e os demais asserts. Comparar os dias na ordem dos períodos, consultando o `id()` de cada período no mapa do próprio resultado. `app/ponto/tests/test_he_intra_dobrada.py:115` · `app/docs/LEIS.md:136`
- **Escopo do `MotorComercial`.** Está dentro do aval V2 e já chama `_intervalo_pre_assinalado` neste commit. Seus oito vermelhos pedem a mesma correção no teste. A L-031 já dá a regra, portanto o motor não vira linha de lei. `app/docs/BACKLOG.md:2851` · `app/ponto/motor_calculo_v2.py:3586` · `app/docs/LEIS.md:79` · `app/docs/LEIS.md:138`

### `test_i26_D1_a_batida_no_hii_e_saida_PARA_o_intervalo`

- **CURA.** O teste e a expectativa `426 trabalhados / 234 de atraso` já existem no main. No caminho do main, o motor carimba os intervalos julgados. A dedução contratual que explica a diferença foi introduzida pela cura. Execução do teste no main [nao verificado]. Main `app/ponto/tests/test_o280_bateria_da_lei.py:5830` · main `app/ponto/motor_calculo_v2.py:3061` · cura `app/ponto/motor_calculo_v2.py:3125`
- **Causa.** Com a flag `False`, o ramo novo toma as duas pontas do par como prova de ausência de batida na pausa e tira os 60 min de 12h–13h. O trabalhado cai de 426 para 366 e o teto da L-093 sobe de 234 para `660 − 366 = 294`. `app/ponto/tests/test_o280_bateria_da_lei.py:1167` · `app/escala/models.py:108` · `app/ponto/motor_calculo_v2.py:2087` · `app/ponto/motor_calculo_v2.py:2125` · `app/ponto/motor_calculo_v2.py:3125` · `app/ponto/motor_calculo_v2.py:1331`
- **Próxima volta.** Conferir a batida das 12h pela autoridade da pausa. A O271 a alinha em `hii` para decidir a pontualidade, e o código distingue esse alinhamento por custo do papel da batida. O aval manda decidir por pausa. Zero batidas é B1. Uma ponta segue pela lâmpada. O estado da lâmpada no caso executado fica [nao verificado]. Se houver uma ponta, corrigir o predicado da cura e preservar `426/234`. Se a autoridade confirmar B1, explicitar `intervalo_indenizavel=True` apenas no D1 para conservar a prova numérica da O271/L-093, com `False` coberto pelo RED L-031. `app/escala/utils.py:403` · `app/ponto/juiz_batida.py:294` · `logs/AVAIS-1515/INTERVALO-LEIS-1-4-2611.txt:1` · `app/ponto/tests/test_o280_bateria_da_lei.py:1269` · `app/ponto/tests/test_o280_bateria_da_lei.py:5849` · `app/ponto/tests/test_he_intra_dobrada.py:89`

### `test_MORDE_a_fatia_2_segue_REGISTRADA_com_o_pedido_de_patch`

- **BASE.** O teste existe no main e a cura não altera o teste, o template ou o `RELATO.md` em relação à sua base `91c8ff302`. No `RELATO.md` de `c42327017`, os dois primeiros nomes checados estão presentes e `limite_decisao_rotulo` está ausente. Isso determina a mesma falha no mesmo `assertIn` por inspeção. O `RELATO` registra uma execução anterior no main com falha nesse assert. Execução no SHA exato `c42327017` [nao verificado]. `app/ponto/tests/test_tela_gestao_he_fatia2_lote_limite.py:60` · `app/ponto/tests/test_tela_gestao_he_fatia2_lote_limite.py:254` · main `app/docs/RELATO.md:789` · main `app/docs/RELATO.md:834`
- **Causa.** O selo lê apenas o `RELATO.md` vivo, mas o pedido com `limite_decisao_rotulo` foi movido ao `RELATO-ARQUIVO.md`. `app/ponto/tests/test_tela_gestao_he_fatia2_lote_limite.py:255` · `app/docs/RELATO-ARQUIVO.md:25723` · `app/docs/BACKLOG.md:1913`
- **Próxima volta.** Registrar o vermelho de base e deixar o reparo com `SELO-LE-O-RELATO-ROTACIONADO`. O aval já aceita o mesmo teste e o mesmo assert quando varia o nome citado na mensagem. `app/docs/BACKLOG.md:1913` · `app/docs/PROMPTS.md:3613` · `app/docs/PROMPTS.md:3616`

Depois das correções, repetir o recorte. A entrega da obra pede também a rubrica 243 da comp. 11 na sombra, antes e depois, com DIFF ao DP. Resultado dessa medição [nao verificado]. `app/docs/PROMPTS.md:3619`

## 07/12 10:04 · sessao 04f62f43a8c9 · BECO-FATIA-3-EXPORT-FORA · leitura · origem=Code

RESUMO: achado bloqueia 0 | proximo: alinhar o hunk do Raio-X e medir DINHEIRO 1 e lista | onde: app/folha/views.py:600

# BECO-FATIA-3-EXPORT-FORA — Dossiê antes do construtor

Base `ca8d1e6012e9bf03f2c01baf54d66c33df0170ed`. Conferi os três arquivos do mapa contra o objeto Git desse hash, acessível pelas worktrees. O commit `703fa07b3` é ancestral da base. Dossiê entregue na conversa, em leitura estática. As referências sem prefixo de worktree apontam para a cópia. `app/folha/export.py:1209`, `app/folha/views.py:600`, `app/escala/services/leitor_celula.py:38`, `app/docs/RELATO.md:875`.

## 1. Mapa

**T4.2 é `escala.services.leitor_celula._fora(colab)`.** A função devolve `julgar(data, ata) -> ClasseVinculo`. Criar o juiz custa O(1), com zero SQL se os campos do colaborador já estão carregados. Cada dia custa O(1) em Python. Na primeira consulta a um dia posterior à demissão de um **desligado efetivo**, há um `EXISTS` de batida apurável desde D+1. A resposta posterior é memorizada na função devolvida, então há **no máximo um `EXISTS` por colaborador por instância do juiz**, inclusive quando vários dias posteriores são lidos. A consulta ao estado de um objeto em `esta_desligado` é em memória. Latência em produção [nao verificado]. `app/escala/services/leitor_celula.py:34–67`, `app/colaboradores/services/desligamento.py:26–40`, `app/ponto/turnos.py:3021–3029`.

| Sítio no HEAD | O que faz hoje e de onde vem a data | Resposta que deve ler |
|---|---|---|
| **Retenção, recorte** `app/folha/export.py:1382–1398` | Recorta `[ini, fim]` pelos dois campos do `Colaborador`, inclusive. Se a janela colapsa, devolve `([], [])` antes de carregar as células e os vínculos de escala. | T4.2 pode dizer `DENTRO` depois de D para um ativo e antes da admissão se a ata do dia traz fato. A vigência da escala para dia sem célula já vem de `vinculo_cobre_a_data`. `app/escala/services/leitor_celula.py:45–65`, `app/folha/export.py:1393–1398`. |
| **Retenção, borda** `app/folha/export.py:1415–1432` | Compara o dia com `colab.data_demissao`. Em D dispensa `sem_celula`, tanto quando a célula falta quanto quando existe sem veredito e com `trabalha` definido. O ramo de veredito acusatório lê o gravado e aplica suas isenções. | D sem fato é `FORA_NA_BORDA` e dispensa falta de batida. D com fato é `DENTRO` e segue o fluxo de auditoria do dia. O veredito gravado continua sendo a fonte da acusação. `app/escala/services/leitor_celula.py:21–27,60–65`, `app/folha/export.py:1364–1371,1420–1430`. |
| **Prontidão** `app/folha/export.py:1147,1167–1235` | No cálculo ao vivo, `colab.data_demissao` encurta **a variável local** `fim`. O efeito é o retorno antecipado `cego=True, motivo='rescisao'` se D antecede a janela. Se a janela sobrevive, `grade_do_fechamento` busca **a janela inteira** e já lê T4.2. No ramo de snapshot com previsto zero, há outra comparação crua no mesmo leitor, em `:1190`, para escolher `rescisao` ou `sem_escala`. | Para ativo com D anterior à janela, T4.2 devolve `DENTRO` nos dias posteriores, respeitada a borda de admissão. Ao vivo, a grade pode produzir previsto e percentual. Com snapshot zerado e sem base para `rescisao`, o resultado continua cego, com `sem_escala`. `app/folha/export.py:329–338,1172–1193,1203–1235`, `app/escala/services/leitor_celula.py:45–65,512–525`. |
| **Raio-X** `app/folha/views.py:574–608` | Entre itens `fora/furo_espelho`, recarrega `Colaborador`, encurta a consulta a `furos_por_dia` em `c.data_demissao` e pula a linha se D antecede a janela. `furos_por_dia` já chega a T4.2 pela grade, restrito aos dias que recebeu. | Entregar a janela ao leitor existente permite que ele veja D+1 `DENTRO` para ativo. As classes fora da grade e os dias sem marco faltante seguem sem pintura. O acesso à matriz depende da classificação anterior do TXT. `app/relatorios/furos.py:192–215`, `app/escala/services/leitor_celula.py:502,514–525`, `app/folha/views.py:577–604`. |

## 2. Censo em `app/`

Cruzei `data_demissao`, `data_admissao`, `_dia_dem` e `desligad*` em código e templates. O censo registra a pergunta feita em cada sítio, inclusive os portões de janela encontrados na busca. O aval da fatia enumera retenção, prontidão e Raio-X. `app/docs/BACKLOG.md:1532`, `app/docs/RELATO.md:56`.

### Dinheiro — exportação, fechamento e holerite

| Sítio | Pergunta ou efeito | Pergunta ao T4.2? |
|---|---|---|
| `app/folha/export.py:1382–1385` | Quais dias entram na retenção e no informativo de rescisão. | **Não.** Datas cadastrais diretas. |
| `app/folha/export.py:1420–1430` | D está dispensado da pendência `sem_celula`? | **Não.** Igualdade direta com a data de demissão. |
| `app/folha/export.py:54–60,972–977` | H12, roteamento da verba para o módulo de rescisão ou TXT mensal. `D <= fim` dá `rescisao_modulo_proprio`, inclusive para ativo com essa data preenchida. | **Não.** Autoridade própria de destino da verba. O mesmo portão alimenta a tela do fechamento e a posição de rescisão. `app/ponto/services/fechamento_lista.py:107–115`, `app/folha/services/rescisao.py:129–134`. |
| `app/ponto/services/fechamento.py:551–566` | Quem entra no universo mensal do fechamento. Inclui todo não desligado e o desligado com D a partir do início da janela da empresa. Desligado com D nula fica fora. | **Não.** Consulta `esta_desligado` e aplica o corte mensal. Escritor e telas leem esse mesmo universo. `app/ponto/services/fechamento.py:505–513,723`, `app/ponto/views.py:1100,1137`. |
| `app/holerite/matriz.py:80–101` | Quem tinha vínculo no mês civil para a matriz de holerite. Exclui `admissão > fim`, `demissão < início` e desligado com ambas as datas nulas. | **Não.** Consulta `esta_desligado` para a exclusão sem datas e cruza as datas cadastrais com o mês civil. Também alimenta o detalhe da competência. `app/holerite/matriz.py:52–56,89–100,146`, `app/holerite/views.py:259`. |
| `app/folha/export.py:329–338` | Grade da competência para o fechamento. | **Sim**, por `grade_da_celula`. `app/escala/services/leitor_celula.py:502,514–525`. |

O TXT consulta o retentor em `app/folha/export.py:1084–1089,1435–1441`, e o recálculo materializa `motivos_espelho` pelo mesmo caminho em `app/ponto/services/fechamento.py:1311–1314`. A prévia, os dias que seguram e o informativo do Retrato também leem a origem, herdando hoje o recorte cru. `app/folha/previa.py:171`, `app/folha/fora_da_folha.py:124–136`, `app/folha/retrato_folha.py:1291–1305`.

### Tela e operação

| Sítio | Pergunta ou efeito | Pergunta ao T4.2? |
|---|---|---|
| `app/folha/export.py:1185–1193,1203–1217` | Prontidão da lista de fechamento. A data decide `rescisao` no snapshot zerado e no retorno antecipado do cálculo ao vivo. | **Não** nesses dois portões. **Sim** para os dias da grade que o cálculo ao vivo chega a consultar. `app/ponto/services/fechamento_lista.py:89–90,115–121`, `app/folha/export.py:329–338`. |
| `app/folha/views.py:597–608` | Quais dias o Raio-X entrega à consulta de furos. | **Não** no recorte. **Sim** a jusante para os dias entregues. `app/relatorios/furos.py:192–215`. |
| `app/folha/views.py:646` | A presença de D imprime o rótulo `†deslig.` na linha. | **Não.** É outro uso da data nesse leitor, para rótulo de estado. A autoridade de estado é `esta_desligado`. `app/colaboradores/services/desligamento.py:26–40`. |
| `app/ponto/utils.py:141–150,169–181` | Disponibilidade de ativo para cobrir posto. D até o dia final exclui o candidato, inclusive quando a janela é de agendamento. Alimenta tela e serviço de cobertura. | **Não.** É um portão de disponibilidade de outra operação. `app/ponto/views.py:3253,3271`, `app/ponto/services/cobertura.py:49,86`. |
| `app/relatorios/furos.py:192–215` | Dias de trabalho ou ausência parcial com marco apagado na ata. | **Sim**, por `grade_da_celula`. `app/escala/services/leitor_celula.py:502,514–525`. |

A busca também encontrou seleção de registros e períodos da **rescisão** (`app/folha/services/rescisao.py:12–16,47–51`, `app/folha/views_rescisao.py:53–57,90–101`), classificação de **recém-admitidos** (`app/api/views_mensageria.py:1247–1253`, `app/relatorios/views.py:1763`), **efetivação** de desligamento agendado e **reparo** de vínculo legado (`app/colaboradores/management/commands/efetivar_desligamentos_agendados.py:39–58`, `app/colaboradores/management/commands/fechar_vinculo_de_desligado.py:36–57`). São usos cadastrais ou operacionais com perguntas próprias. Na outra ponta, o cartório pergunta diretamente ao T4.2 pela inexigibilidade, e o supra-juiz pergunta pela classe pós-demissão no ramo de célula de trabalho sem vínculo de escala. `app/ponto/services/cartorio.py:1211–1217,1524–1530,1623–1630`, `app/ponto/supra_juiz.py:170–180,205–218`.

## 3. Leis herdadas

- **L-099.** O desacordo entre leitores sobre o mesmo cadastro e dia é de ESTRUTURA. Batida apurável depois do desligamento efetivo é caso de CADASTRO para o DP, pelo corte O66. `app/docs/LEIS.md:122`, `app/docs/RELATO.md:123,297`.
- **L-020 e L-061, célula soberana.** Dia, marcos e veredito vêm de `CelulaDia` e da ata lavrada. O leitor usa esse fato na borda, e a retenção lê a acusação gravada. `app/docs/LEIS.md:71,199`, `app/escala/services/leitor_celula.py:34–35,60–65`, `app/folha/export.py:1298–1306,1424–1428`.
- **Juiz único e LEI-AKITA 2 / L-002.** A testemunha lê a mesma autoridade. T4.2 responde pela classe do dia em relação à vida laboral. `vinculo_do_dia` responde **qual** vínculo de escala vale naquele dia, pela geradora e sua vigência. `CLAUDE.md:14–21,35–36`, `app/docs/LEIS.md:60`, `app/escala/alimentacao.py:240–259,281–294`.
- **GRADE-E-O66-LEI-0512-2045 item 2 e DESLIGADO-NAO-TRAVA.** Depois de D efetivada, sem batida apurável há dispensa; com batida apurável há caso de cadastro para o DP. Desligado segue sem reter a folha em qualquer dia da competência. Pendência anterior à saída segue no informativo. `app/docs/RELATO.md:123,297`, `app/docs/CORTES.md:525`, `app/folha/export.py:1318–1349`.
- **L-117 e aval da fatia.** A troca de autoridade nos leitores já foi decidida. O aval pede DINHEIRO 1 e lista antes da construção, na vez da obra. `app/docs/LEIS.md:138`, `app/docs/RELATO.md:56`, `app/docs/BACKLOG.md:1532`.

## 4. Contrato de entrada do T4.2

| Campo | Contrato |
|---|---|
| **Fonte e unidade** | Um `Colaborador` com `data_admissao` e `data_demissao` (`DateField` anuláveis) e `situacao` carregados. Cada chamada recebe **um dia** como `date` e a `ata` daquele dia, ou `None` sem ata. Na borda, fato é `minutos_realizados` ou `n_celulas - n_missing > 0`, inclusive lâmpada dispensada já lavrada. `app/colaboradores/models.py:324–325`, `app/escala/services/leitor_celula.py:34–65`. |
| **Universo do dia** | Para não desligado, D+1 em diante é `DENTRO`, salvo a regra de pré-admissão. Antes da admissão e em D, sem fato dá `FORA_NA_BORDA`; com fato dá `DENTRO`. O próprio dia da admissão não é pré-admissão. Uma data cadastral ausente desativa a respectiva borda. `app/escala/services/leitor_celula.py:38–65`. |
| **Universo do pós-demissão** | Para desligado efetivo, D+1 em diante recebe `POS_DEMISSAO_CURA` sem batida apurável, ou `POS_DEMISSAO_DP` se existir qualquer batida apurável desde a meia-noite local de D+1, **sem teto de competência**. Batida retratada fica fora; pendente de DP conta. As duas classes são fora do vínculo. Só `FORA_NA_BORDA` e `POS_DEMISSAO_CURA` dispensam falta de batida. `app/escala/services/leitor_celula.py:15–31,45–59`, `app/ponto/turnos.py:2997–3014,3021–3029`. |
| **Janela e escala** | O chamador fornece a janela inclusiva e reutiliza uma instância por colaborador. A classe usa cadastro e ata, sem receber a lista de `EscalaColaborador`. Assim, `DENTRO` num intervalo entre dois vínculos não cria escala nem célula. Grade, vigência e elegibilidade mensal têm seus contratos próprios. `app/escala/services/leitor_celula.py:38–67,487–525`, `app/escala/alimentacao.py:213–224,240–259`, `app/folha/export.py:1391–1398,1415–1423`. |

## 5. Matriz de transições e REDs

Dias sintéticos na competência `21/10/2026–20/11/2026`, com `hoje=07/12/2026`. **Hoje → pela lei** é leitura estática. Para provar o recorte do Raio-X em isolamento, fornecer à view um item `fora/furo_espelho`. Na rota real, H12 intercepta todo D preenchido até o fim da janela e devolve `rescisao_modulo_proprio` antes de `furo_espelho`. Um teste integrado deve observar esse portão também. `app/ponto/janelas.py:66–69,87–92`, `app/folha/export.py:54–60,972–977,1084–1089`, `app/folha/views.py:577–604`.

| Caso sintético | Retenção e borda hoje → pela lei | Prontidão hoje → pela lei | Raio-X hoje → pela lei |
|---|---|---|---|
| **1. Ativo com D passada.** Admissão `01/09`, D `15/10`, escala vigente e ata acusatória em `28/10`, com 480 min previstos, 240 realizados e marco faltante. Único dia computável da fixture. | `([], [])` pela janela colapsada → `28/10` é `DENTRO`; retorna a acusação lavrada se ela passa pelas isenções do retentor. `app/folha/export.py:1364–1371,1382–1389,1424–1428`, `app/escala/services/leitor_celula.py:45–65`. | Ao vivo, `cego/rescisao` → `previsto=8 h`, `pct=50`. Com snapshot zerado, `cego/rescisao` → `cego/sem_escala`. `app/folha/export.py:1172–1193,1203–1235`. | Com item de furo fornecido, pula a linha → mostra `28/10` pela ata. Na rota real, o item hoje chega como rescisão. `app/folha/views.py:577–608`, `app/relatorios/furos.py:192–215`, `app/folha/export.py:972–977`. |
| **2. Demitido efetivo no meio.** Admissão `01/09`, D `10/11`, pendência lavrada em `08/11`. Rodar sem batida posterior e depois com uma apurável em `24/11`, fora da competência. | Trava vazia; `08/11` no informativo → mesmo destino. Em `11/11`, o corte cru hoje cala as duas variantes; a autoridade distingue `POS_DEMISSAO_CURA` de `POS_DEMISSAO_DP`. A segunda é caso do DP, sem virar trava da folha. `app/folha/export.py:1318–1349,1382–1389`, `app/escala/services/leitor_celula.py:21–31,45–59`, `app/docs/RELATO.md:297`. | Ambas as classes pós-D já ficam fora do denominador ao vivo, pois D cai dentro da janela e a grade inteira é consultada → mesmo resultado. `app/folha/export.py:1203–1228`, `app/escala/services/leitor_celula.py:514–525`. | Rescisão na rota; nenhuma pintura pós-D mesmo com item de furo fornecido → mesmo resultado, com a exclusão posterior vinda da grade. `app/folha/views.py:577–604`, `app/folha/export.py:972–977`, `app/relatorios/furos.py:200–209`. |
| **3. Readmitido com dois vínculos.** Admissão `01/09`, antigo até `31/10`, novo a partir de `06/11`, ativo. Sem célula em `03/11`; ata com furo em `09/11`. Rodar com D limpa pela reativação e repetir com D residual `31/10`. | D limpa: `09/11` acusa e `03/11` fica vazio → idem. D residual: recorte perde `09/11` → T4.2 dá `DENTRO` e o furo volta ao leitor. Sem célula e sem escala, `03/11` continua fora da lista de retenção. `app/colaboradores/services/desligamento.py:273–285`, `app/folha/export.py:1382–1398,1415–1428`, `app/escala/services/leitor_celula.py:45–65`. | Ao vivo, o `fim` local em `31/10` não colapsa a janela. Já lê a ata do vínculo novo e `03/11` fica sem célula → idem nas duas variantes. `app/folha/export.py:1203–1223`, `app/escala/services/leitor_celula.py:514–525`. | D limpa: `09/11` aparece se o item é de furo → idem. D residual: na prova isolada, some pelo recorte → aparece pela ata. Na rota real, a variante residual aciona H12. `app/folha/views.py:577–608`, `app/relatorios/furos.py:192–215`, `app/folha/export.py:972–977`. |
| **4. Admissão no meio.** Ativo, admissão `06/11`, sem D. Em `05/11`, testar primeiro sem fato e depois com ata de trabalho com um marco casado, outro faltante e veredito acusatório. | `05/11` cai fora nas duas variantes → sem fato fica `FORA_NA_BORDA`; com fato fica `DENTRO` e a acusação lavrada pode reter. `06/11` é dia dentro, inclusive se faltar uma célula de escala vigente. `app/folha/export.py:1382–1383,1415–1430`, `app/escala/services/leitor_celula.py:60–65`. | A grade já exclui `05/11` sem fato e leva o dia ao denominador na variante com ata de trabalho → idem. `app/folha/export.py:1217–1223`, `app/escala/services/leitor_celula.py:514–525`. | Se o item chega como furo, a grade já esconde `05/11` sem fato e mostra o marco faltante com fato → idem. Se esse for o único dia acusatório, o retentor atual pode impedir que o item chegue à matriz. `app/folha/views.py:577–604`, `app/relatorios/furos.py:200–215`, `app/folha/export.py:1084–1089,1382–1383`. |
| **5. Demissão no último dia.** Desligado, D `20/11`. Variar em D entre célula sem fato, célula com fato mas sem veredito e célula com fato e acusação lavrada. | A trava é vazia em todas as variantes. No informativo, `_dia_dem` hoje oculta `sem_celula` mesmo com fato → sem fato mantém a dispensa; com fato e `trabalha` definido o dia pendente aparece no informativo. A acusação lavrada com fato continua passando pelas isenções existentes. `app/folha/export.py:1326–1349,1364–1371,1420–1430`, `app/escala/services/leitor_celula.py:60–65`. | Sem corte por `< fim`. Ao vivo, D sem fato fica fora; D com fato e ata de trabalho ou ausência entra no denominador → idem. `app/folha/export.py:1203–1223`, `app/escala/services/leitor_celula.py:60–65,514–525`. | H12 dá rescisão inclusive no último dia → idem. Com item de furo fornecido, D com fato e marco faltante já é visível e D sem fato fica fora. `app/folha/export.py:54–60,972–977`, `app/folha/views.py:593–608`, `app/relatorios/furos.py:200–215`. |

Os casos 1, 3 com D residual, 4 com fato pré-admissão e 5 com fato sem veredito distinguem o recorte cru da resposta do juiz. O caso 2 e as variantes coincidentes são controles de preservação. A força dos REDs executados [nao verificado]. `CLAUDE.md:22–23`, `app/folha/export.py:1382–1432`, `app/escala/services/leitor_celula.py:45–65`.

## 6. Padrão

**`padrao=Single Writer Principle`**, alias **juiz único**. A pergunta sobre a classe do dia tem uma fonte em `_fora`. O retentor continua lendo a ata e o veredito da célula soberana, o **Single Source of Truth** do fato lavrado. Juízes novos previstos pelo dossiê: zero. `app/docs/GLOSSARIO.md:11–12`, `app/docs/LEIS.md:144`, `app/escala/services/leitor_celula.py:38–67`, `app/folha/export.py:1298–1306,1424–1428`.

## 7. Arquivos da fatia e obras em voo

Arquivos de negócio delimitados pelo aval: `app/folha/export.py` e `app/folha/views.py`. Conferi `git -C <wt> diff main...HEAD -- app/folha/` nas três worktrees. Os números de hunk abaixo pertencem à base de cada diff. `app/docs/BACKLOG.md:1532`, `app/folha/export.py:1209,1382,1420`, `app/folha/views.py:600`.

| Worktree | Colisão de hunk |
|---|---|
| `wt-codex-atela-pergunta-propria-sem-par-193658` | **Não.** O diff toca `_furo_so_da_pausa` (`@@ -1271,0 +1272,2`) e `previa_proposta` (base `:724`, `:757–769`). Há encontro funcional pela isenção de pausa que a retenção já chama. `app/folha/export.py:1238,1280–1295,1364–1371`, `app/folha/views.py:689`. |
| `wt-codex-razao-da-sobra-220856` | **Não.** Os hunks ficam em `classificar_export` (base `:869–941`) e `gerar_dominio_txt` (base `:176–255`). O caminho funcional do TXT continua chegando à retenção mais adiante. `app/folha/export.py:869,1084–1089`, `app/folha/views.py:105`. |
| `wt-codex-raiox-dias-deriva-033939` | **Sim, em `views.py`.** O hunk `@@ -631,16 +632,14` remove precisamente o recorte por `data_demissao` que está em `app/folha/views.py:597–604` na cópia. O HEAD da wt passa a ler `dias_que_seguram` para escolher os dias e usa `furos_por_dia` para detalhe. Nenhum hunk em `export.py` nessa wt. A lista da nova view continua dependendo do retentor. `wt-codex-raiox-dias-deriva-033939/app/folha/views.py:614–616,632–644`, `wt-codex-raiox-dias-deriva-033939/app/folha/fora_da_folha.py:155–174`. |

## 8. Perguntas de lei

**0 — abre quanto à lei.** Juiz único, L-002 e o aval da fatia já decidem a migração. A readmissão com dois vínculos usa o contrato existente de vigência para a escala e o T4.2 para a classe do dia. H12, universo do fechamento e universo do holerite ficam registrados no censo com seus contratos e fora dos sítios enumerados 

[truncado em 20000 de 20712 caracteres]

## 07/12 10:04 · sessao 016279089b36 · FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: alinhar o teste do desfazer à porta real e repetir o recorte pela pista | onde: app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:233

1. **BASE — `test_MORDE_a_fatia_2_segue_REGISTRADA_com_o_pedido_de_patch`.** O teste é idêntico no main `c42327017`, na base `c7f51db7a` e na cura `5a892ea3d`. Reexecutei a asserção em memória com o `RELATO.md` de cada commit. No main falta `limite_decisao_rotulo`. Na base e na cura falta `url_autorizar_marcados`, como no anexo. É o mesmo teste e o mesmo assert, com o nome ausente variando conforme o RELATO, conforme o aval registrado. Rodada Django no SHA exato do main [nao verificado]. `app/ponto/tests/test_tela_gestao_he_fatia2_lote_limite.py:254–257` · `app/docs/RELATO.md:789,834` (main) · `app/docs/PROMPTS.md:3616` (main).

   **Causa.** O selo lê só `RELATO.md`, e a rotação levou o registro durável a `RELATO-ARQUIVO.md`. `app/ponto/tests/test_tela_gestao_he_fatia2_lote_limite.py:255` · `app/docs/RELATO-ARQUIVO.md:36` · `app/docs/BACKLOG.md:1913` (main).

   **Próxima volta.** Registrar a evidência de base e encaminhar o selo à dona `SELO-LE-O-RELATO-ROTACIONADO`, cujo escopo já prevê ler o RELATO e o arquivo, com a asserção preservada. `app/docs/BACKLOG.md:1913` (main) · `app/docs/PROMPTS.md:3613,3616` (main).

2. **CURA — `test_anotacao_que_desfaz_retratacao_publica_o_mensal`.** O caso entrou na c2 (`a347ac1f6`). No main e na base, o arquivo passa do caso de troca de tipo direto para `lavra`. `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:212–223` (main/base) · `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:224–235` (c2/cura).

   **Causa.** O teste limpa `retratada_em` chamando `anotar` sem `relavrar_no_ato`, então o ramo que dispara a relavra do desfazer fica inativo e o gravado permanece em `0`. `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:224–235` · `app/ponto/registro_batida.py:305–307,361–378`.

   **Próxima volta.** Exercitar `retratar_humano.desfazer`, a porta usada pela view, e cobrar a publicação `0 → 1` antes de drenar callbacks. Usar o caso c3 para conferir a jornada da véspera e a preservação da competência entregue. Rodar os casos focados e repetir o `--only` pela pista. `app/ponto/views.py:3475–3481` · `app/ponto/services/retratar_humano.py:204–205` · `app/ponto/tests/test_folha_online_defasagem_c3_sem_banco.py:50–71` · `app/docs/PROMPTS.md:3622` (main).

**Motor e INTERVALO.** RED desta obra falhando no `MotorComercial` [nao verificado]. O aval da FOLHA cobre a defasagem do gravado por evento. O `!` de motor da L-031/V2 é exclusivo de `INTERVALO-PRE-ASSINALADO-CONTRATO`. Se aparecer um RED que exija tocar o motor fora do aval, registrar no topo do RELATO uma linha `lei:` como pergunta com os valores observado e esperado, conforme L-117. `app/docs/BACKLOG.md:2577,2851` (main) · `CLAUDE.md:119` · `app/docs/LEIS.md:79,138`.

## 07/12 10:04 · sessao 787e10749592 · - · - · origem=Ronald (tmux)

**RED L-031, 16 subcasos — CURA.** O método foi acrescentado em `app/ponto/tests/test_he_intra_dobrada.py:78`. No main `c42327017`, `_roda` passa direto ao RED anterior em `app/ponto/tests/test_he_intra_dobrada.py:66–77`. Os oito casos de cada motor chegam à última asserção, depois das verificações de previsto, desconto, indenização, trabalhado e HE. `app/ponto/tests/test_he_intra_dobrada.py:89–115`.

**Causa.** A comparação de dois `ResultadoMes` compara também `dia_da_jornada`, indexado pelo `id()` de cada período recém-criado. As duas execuções têm chaves diferentes para a mesma data. O mapa já existia no main, em `app/ponto/motor_calculo_v2.py:313,2744,3011`, e o RED novo expõe essa diferença na cura em `app/ponto/motor_calculo_v2.py:313,2795–2797,3064`.

**Próxima volta.** Preservar as verificações de negócio e a repetição. Comparar a associação ao dia por período correspondente, consultando o seu `id()` em cada resultado. A idempotência segue exigida pela L-110. `app/ponto/tests/test_he_intra_dobrada.py:104–115`, `app/docs/LEIS.md:136`.

**MotorComercial.** Está no escopo do V2, que autoriza o motor em função da escala e do intervalo cadastrado, e já chama a mesma apuração de pré-assinalação na cura. Os oito subcasos chegaram à mesma comparação de identidades. A correção é no selo e segue a L-117. `app/docs/BACKLOG.md:2851` no main, `app/ponto/motor_calculo_v2.py:3584–3598`, `app/docs/LEIS.md:138`.

**Apoio ao D1.** A cura toma duas extremidades do par como ausência de batida de intervalo, mas o caso existente identifica a primeira batida exatamente em `hii` e cobra pela O271/L-093. O gate deve respeitar a classificação já vigente e preservar os controles E2/E5. Apenas receber o rótulo `hii` por alinhamento de custo não prova uma batida de intervalo cumprida. `app/ponto/motor_calculo_v2.py:2087–2095,2415–2425`, `app/escala/utils.py:477–490,647–655`, `app/ponto/tests/test_o280_bateria_da_lei.py:5840–5851,5896–5904,5926–5930`.

**Apoio à Fatia 2.** O BACKLOG registra o mesmo selo vermelho no main, a rotação do registro e a obra específica que deve corrigir seu leitor. A execução exatamente em `c42327017` permanece [nao verificado]. `app/docs/BACKLOG.md:1913`, `app/docs/RELATO.md:674`.

## 07/12 10:03 · sessao 05a3a071fa40 · - · - · origem=Ronald (tmux)

**I26-D1 — CURA, por comparação estática.** O main contém o mesmo teste, com 426 min trabalhados e 234 min de atraso, e carimba apenas os intervalos já julgados. A execução no main fica [nao verificado]. `app/ponto/tests/test_o280_bateria_da_lei.py:5830` e `app/ponto/motor_calculo_v2.py:3061` no main.

**Causa.** O D12 cadastra pausa de 12h–13h com `intervalo_indenizavel=False` por padrão. A cura passa a descontar os 60 min do par E–S sem pausa interna. O trabalhado cai de 426 para 366 min e o teto L-093 passa a `660 − 366 = 294`. `app/ponto/tests/test_o280_bateria_da_lei.py:1167`, `app/escala/models.py:108`, `app/ponto/motor_calculo_v2.py:2093`, `app/ponto/motor_calculo_v2.py:2125`, `app/ponto/motor_calculo_v2.py:3125`, `app/ponto/motor_calculo_v2.py:1331`.

**Próxima volta.** Atualizar a expectativa e a descrição de I26-D1 para 366/294, mantendo a testemunha de O271, o atraso cru de 300 min e a L-093. A grade alinha a batida das 12h em `hii` por custo, e o juiz do turno lhe atribui a entrada do par. O aval autoriza deduzir a pausa cadastrada nesse caso. `app/ponto/tests/test_o280_bateria_da_lei.py:1007`, `app/ponto/tests/test_o280_bateria_da_lei.py:5840`, `app/escala/utils.py:403`, `app/escala/utils.py:437`, `logs/INTERVALO-PRE-ASSINALADO-CONTRATO/DOSSIE-2611/aval.txt:1`.

## 07/12 10:02 · sessao 2895b6ad37df · - · - · origem=Ronald (tmux)

**PDF da comp. 12 — CURA.** O teste já existe no main, com o mesmo corpo. O erro observado nasce da chamada adicionada pela cura: `_intervalo_pre_assinalado` lê `intervalo_indenizavel` de um `SimpleNamespace` sem esse campo na apuração da tela, antes de chamar o PDF. O main entra no cálculo anterior, sem essa leitura. Resultado integral do teste no main [nao verificado]. `app/ponto/tests/test_ramo2_heranca_vao.py:40`, `app/ponto/tests/test_ramo2_heranca_vao.py:680`, `app/ponto/tests/test_ramo2_heranca_vao.py:720`, cura `app/ponto/motor_calculo_v2.py:2112`, cura `app/ponto/motor_calculo_v2.py:3114`, main `app/ponto/motor_calculo_v2.py:3068`.

**Próxima volta.** Completar a fixture local com o contrato do vínculo e a ausência de pausa cadastrada, preservando as asserções de dia herdado e igualdade tela/PDF. O aval V2 cobre a leitura pelo motor. `app/ponto/tests/test_ramo2_heranca_vao.py:684`, `app/ponto/tests/test_ramo2_heranca_vao.py:724`, `app/escala/models.py:108`, `app/escala/models.py:1080`, `app/escala/models.py:1177`, main `app/docs/BACKLOG.md:2851`.

## 07/12 09:56 · sessao 2e46e06d5bfe · INVENTARIO-PELA-REGRA · leitura · origem=Code

RESUMO: achado 2 | proximo: injetar DIV na VM para a rodada de leitura | onde: app/ponto/management/commands/e6_oraculo.py:182, bin/sonda_leitura.sh:191

```python
DIV_TXT = """__DIV__"""

from collections import Counter, defaultdict
from datetime import timedelta
import re
import sys

RUBRICAS = (25, 150, 200, 243, 8069, 8792)
TIPOS = {"dif", "so_dominio", "so_hasner"}
DONOS = ("ESTRUTURA", "CADASTRO", "BATIDA")
DONOS_PAR = (*DONOS, "INDEFINIDO")
CAMPOS_DIA = (*DONOS, "sem_dono", "sem_divergencia")
LIMITE_BYTES = 200_000
UM_DIA = timedelta(days=1)


def ler_pares():
    pares = {}
    for n, linha in enumerate(DIV_TXT.splitlines(), 1):
        if linha.split(maxsplit=1)[:1] != ["DIV"]:
            continue
        campos = re.findall(r"(?<!\S)(rubrica|colab_id|tipo)=(\S+)", linha)
        dados = dict(campos)
        if (
            len(campos) != 3
            or dados.keys() != {"rubrica", "colab_id", "tipo"}
            or not re.fullmatch(r"[0-9]{1,19}", dados["colab_id"])
            or dados["rubrica"] not in {str(r) for r in RUBRICAS}
            or dados["tipo"] not in TIPOS
        ):
            raise SystemExit(f"ERRO DIV invalida na linha {n}")
        rubrica, cid = int(dados["rubrica"]), int(dados["colab_id"])
        if not 1 <= cid <= 2**63 - 1:
            raise SystemExit(f"ERRO colab_id fora da faixa na linha {n}")
        if pares.setdefault((rubrica, cid), dados["tipo"]) != dados["tipo"]:
            raise SystemExit(f"ERRO tipos conflitantes para o par na linha {n}")
    if not pares:
        raise SystemExit("ERRO nenhuma linha DIV valida. Injete __DIV__ na VM.")
    return sorted(pares)


def contar_dias(pares):
    etapa = "importar_leitores"
    cid_em_leitura = None
    try:
        from django.utils import timezone

        from colaboradores.models import Colaborador
        from escala.services.cadastro_realidade import _carga_do_cadastro
        from folha.export import janela_competencia
        from ponto.management.commands.e6_oraculo import InsumosDoDono
        from ponto.services.cxr_na_lista import cxr_lavrado

        etapa = "carregar_colabs_e_janelas"
        agora = timezone.now()
        hoje = timezone.localdate(agora)
        ids = {cid for _, cid in pares}
        colabs = Colaborador._base_manager.select_related("empresa").in_bulk(sorted(ids))
        janelas = {cid: janela_competencia(c.empresa, 11, 2026) for cid, c in colabs.items()}
        por_janela = defaultdict(set)
        for cid, janela in janelas.items():
            por_janela[janela].add(cid)

        etapa = "carregar_cadastro_e_cxr"
        _, cadastros = _carga_do_cadastro(por_janela, colabs)
        cxr_do = cxr_lavrado()
        ini_ref, fim_ref = janela_competencia(None, 11, 2026)
        dias_comp = (fim_ref - ini_ref).days + 1
        contagens = {cid: Counter(sem_dono=dias_comp) for cid in ids - colabs.keys()}

        etapa = "julgar_dias"
        for cid, (ini, fim) in janelas.items():
            cid_em_leitura = cid
            insumos = InsumosDoDono(
                colabs[cid], ini, fim, hoje, agora=agora,
                cadastro=cadastros[(cid, ini)], sem_motor=True, cxr=cxr_do(cid, ini),
            )
            contagem = Counter()
            dia = ini
            while dia <= fim:
                dono = insumos.dono(dia)
                if dono is None:
                    contagem["sem_dono"] += 1
                elif dono in DONOS:
                    contagem[dono] += 1
                else:
                    raise ValueError("retorno inesperado do juiz")
                dia += UM_DIA
            contagens[cid] = contagem
        return contagens
    except Exception as erro:
        identificador = "" if cid_em_leitura is None else f" colab_id={cid_em_leitura}"
        raise SystemExit(f"ERRO etapa={etapa}{identificador} classe={type(erro).__name__}") from None


def publicar(pares, contagens):
    totais = {r: Counter() for r in RUBRICAS}
    detalhes = []
    for rubrica, cid in pares:
        dias = contagens[cid]
        dono = next((d for d in DONOS if dias[d]), "INDEFINIDO")
        totais[rubrica][dono] += 1
        contadores = "/".join(str(dias[d]) for d in CAMPOS_DIA)
        detalhes.append(f"PAR rubrica={rubrica} colab_id={cid} dono={dono} dias={contadores}\n")

    linhas = [
        f"TABELA rubrica={r} " + " ".join(f"{d}={totais[r][d]}" for d in DONOS_PAR) + "\n"
        for r in RUBRICAS
    ]
    linhas.append("FIM\n")
    tamanho = sum(len(linha.encode("utf-8")) for linha in linhas)

    def aviso(restantes):
        return f"DETALHE CORTADO na sonda: {restantes} linhas\n"

    if tamanho + sum(len(linha.encode("utf-8")) for linha in detalhes) <= LIMITE_BYTES:
        linhas.extend(detalhes)
    else:
        reserva = len(aviso(len(detalhes)).encode("utf-8"))
        for i, linha in enumerate(detalhes):
            tamanho += len(linha.encode("utf-8"))
            if tamanho + reserva > LIMITE_BYTES:
                linhas.append(aviso(len(detalhes) - i))
                break
            linhas.append(linha)
    sys.stdout.write("".join(linhas))


pares = ler_pares()
publicar(pares, contar_dias(pares))
```

- **Janela.** `janela_competencia(colab.empresa, 11, 2026)` é a mesma chamada usada pelo leitor da grade do fechamento. A janela inclusiva tem 31 dias para qualquer corte admitido. Se um ID do `DIV` estiver ausente no cadastro, a sonda mantém o par com 31 `sem_dono`, usando só a duração comum da competência, sem atribuir datas ou empresa ao ID. A presença desses IDs em PROD é [nao verificado]. `app/folha/export.py:47`, `app/folha/export.py:329`, `app/ponto/janelas.py:22`, `app/ponto/janelas.py:48`.
- **Juiz e insumos.** A sonda usa o mesmo caminho da C5. `_carga_do_cadastro` carrega células e vínculos em lote e `InsumosDoDono.dono(dia)` chama `dono_da_divergencia` com as batidas apuráveis, os turnos, a fase lavrada e o cadastro do dia. `cxr_lavrado()` fornece o Cadastro x Realidade já publicado. Com `sem_motor=True`, um dia que depende de CxR sem cobertura retorna `None` e soma em `sem_dono`. A cobertura da comp 11 em PROD é [nao verificado]. `app/escala/services/cadastro_realidade.py:185`, `app/escala/services/cadastro_realidade.py:224`, `app/ponto/management/commands/e6_oraculo.py:128`, `app/ponto/management/commands/e6_oraculo.py:182`, `app/ponto/services/cxr_na_lista.py:152`.
- **Precedência do par.** A sonda aplica `ESTRUTURA > CADASTRO > BATIDA > INDEFINIDO` do enunciado. Entre as três fontes pedidas, a L-099 define os donos e seus destinos, o placar soma os dias por dono, e o E6 tem uma ordem interna para decidir **um dia**. A precedência entre dias de um par mensal está ausente nesses trechos. `app/docs/LEIS.md:122`, `app/core/placar_estrutural.py:116`, `app/core/placar_estrutural.py:130`, `app/ponto/management/commands/e6_oraculo.py:98`, `app/ponto/management/commands/e6_oraculo.py:425`.
- **Achado 1 — `sem_divergencia`.** O quinto contador fica em zero porque a chamada diária retorna um dos três donos ou `None`. O comando E6 verifica a divergência diária de minutos antes de chamar o juiz. Ao consultar a janela inteira, inclusive dias sem batida, a sonda agrega os rótulos que o juiz devolve. A existência de divergência em cada dia e a causa da divergência mensal de cada rubrica são [nao verificado]. `app/ponto/management/commands/e6_oraculo.py:53`, `app/ponto/management/commands/e6_oraculo.py:98`, `app/ponto/management/commands/e6_oraculo.py:182`, `app/ponto/management/commands/e6_oraculo.py:331`.
- **Achado 2 — envelope.** O Python usa leitores e escreve em stdout. `bin/sonda_leitura.sh` executa o shell de `juliani` com a árvore e a sonda montadas em leitura. O próprio envelope reescreve a credencial, ajusta a role e os grants, cria a cópia temporária e registra a trilha. A exigência de zero escrita, se aplicada também ao envelope, é incompatível com essa versão. `bin/sonda_leitura.sh:121`, `bin/sonda_leitura.sh:140`, `bin/sonda_leitura.sh:153`, `bin/sonda_leitura.sh:191`, `bin/sonda_leitura.sh:216`, `bin/sonda_leitura.sh:235`, `bin/sonda_leitura.sh:245`.
- **Tempo.** Com os 887 pares informados [nao verificado], são 27.497 contribuições dia-par. A sonda faz 31 consultas ao carregador do juiz por colaborador distinto encontrado e reutiliza a contagem para suas rubricas. Para 887 colaboradores distintos, uma média hipotética de 0,1–0,5 s por colaborador daria **1,5–7,4 minutos**, mais a carga inicial [nao verificado]. O custo depende do histórico apurável carregado para os turnos e das lavras de fase. Tempo e totais de PROD [nao verificado]. `app/ponto/janelas.py:22`, `app/ponto/management/commands/e6_oraculo.py:149`, `app/ponto/management/commands/e6_oraculo.py:174`, `app/ponto/turnos.py:3138`, `app/escala/services/fase_12x36.py:117`.

## 07/12 09:56 · sessao 9bfe446c9425 · - · - · origem=Ronald (tmux)

A precedência entre dias de um par é a do pedido: `ESTRUTURA > CADASTRO > BATIDA`. A L-099 reserva ESTRUTURA à fatia e o placar documenta o dono de um dia-colab. A precedência no juiz resolve sinais concorrentes dentro de um dia. [app/docs/LEIS.md:122] [app/core/placar_estrutural.py:130] [app/ponto/management/commands/e6_oraculo.py:98]

O caminho sem motor usa `cxr_lavrado()` e `InsumosDoDono(..., sem_motor=True, cxr=...)`, com carga opcional em lote por `_carga_do_cadastro`, como na C5. `dono(data)` é o chamador do juiz e devolve `None` quando falta a lavra necessária para responder. [app/escala/services/cadastro_realidade.py:185] [app/escala/services/cadastro_realidade.py:232] [app/ponto/services/cxr_na_lista.py:165] [app/ponto/management/commands/e6_oraculo.py:182]

O juiz presume uma divergência diária e só devolve os três donos. O `BATE` do comando depende de comparação anterior com o espelho. A sonda deve manter `sem_divergencia` em zero, com igualdade diária `[nao verificado]`. ESTRUTURA residual na janela tampouco identifica a causa de uma rubrica mensal. [app/ponto/management/commands/e6_oraculo.py:53] [app/ponto/management/commands/e6_oraculo.py:98] [app/ponto/management/commands/e6_oraculo.py:315] [app/ponto/management/commands/e6_oraculo.py:365]

São 31 dias inclusivos por par e 27.497 avaliações lógicas para 887 pares distintos. O juiz pode ser consultado uma vez por colab/dia, pois não recebe rubrica. A duração é `[nao verificado]` e depende também do histórico carregado para resolver turnos e das lavras de fase. [app/folha/export.py:47] [app/ponto/janelas.py:22] [app/ponto/turnos.py:3138] [app/escala/services/fase_12x36.py:117]

O envelope inicia o shell `juliani` com código montado em leitura e credencial `leitor`. A preparação do próprio envelope escreve metadados de credencial, cria cópia temporária e grava trilha. Nenhum comando do envelope foi executado. [bin/sonda_leitura.sh:126] [bin/sonda_leitura.sh:140] [bin/sonda_leitura.sh:216] [bin/sonda_leitura.sh:235] [bin/sonda_leitura.sh:245]

## 07/12 09:55 · sessao d9655031380a · - · - · origem=Ronald (tmux)

A sonda pode reaproveitar `_carga_do_cadastro` e `InsumosDoDono.dono(data)` com `sem_motor=True` e `cxr=cxr_lavrado()(colab.pk, ini)`. `_nunca_bateu` usa essa montagem. A janela da sonda vem de `janela_competencia(colab.empresa, 11, 2026)`, com os dois limites inclusivos. `app/escala/services/cadastro_realidade.py:185-243`, `app/ponto/management/commands/e6_oraculo.py:128-195`, `app/folha/export.py:47-51,329-338`, `app/ponto/janelas.py:22-33,48-69`.

O juiz devolve três donos. `InsumosDoDono` pode devolver `None` quando falta publicação de CxR e a resposta depende dela. `sem_divergencia` fica em zero porque a sonda consulta todos os dias, e o teste de divergência do E6 fica no comando que chama o juiz. A relação causal do rótulo diário com a rubrica mensal é [nao verificado]. `app/ponto/management/commands/e6_oraculo.py:98-110,182-195,331-378`, `app/ponto/services/cxr_na_lista.py:165-185`.

As três fontes consultadas descrevem o dono diário e o destino das classes. A precedência entre dias para um par vem do pedido. `app/docs/LEIS.md:122`, `app/ponto/management/commands/e6_oraculo.py:98-110,425-439`, `app/core/placar_estrutural.py:116-145`.

Cada janela de novembro tem 31 dias, totalizando 27.497 dias-par para os 887 pares informados [nao verificado em produção]. Pode-se julgar `31 × número de colaboradores distintos` e reutilizar a contagem para cada rubrica. Tempo de execução [nao verificado], com custo de batidas, histórico de turnos, leitura de fase e consultas condicionais de turno aberto. `app/ponto/janelas.py:22-33`, `app/ponto/management/commands/e6_oraculo.py:149-160,174-195,207-212`, `app/ponto/turnos.py:3122-3214`, `app/escala/services/fase_12x36.py:97-148`.

O envelope executa `tenant_command shell --schema=juliani` com a aplicação montada somente para leitura. Sua preparação altera credencial e grants, grava a cópia temporária e apensa a trilha. Esses efeitos importam se o requisito de zero escrita se estender à futura execução do envelope. `bin/sonda_leitura.sh:115-143,153-164,191-193,216-217,235-250`.

## 07/12 09:53 · sessao 8b35978c4c3c · - · - · origem=Ronald (tmux)

A janela da sonda é `janela_competencia(colab.empresa, 11, 2026)`, como no leitor da grade do fechamento. Os limites são inclusivos e somam 31 dias para qualquer corte configurado. O recorte admissão/demissão pertence à pergunta de retenção e fica fora da janela pedida. `app/folha/export.py:47-51`, `app/folha/export.py:329-338`, `app/folha/export.py:1374-1389`, `app/ponto/janelas.py:22-33`, `app/ponto/janelas.py:48-69`.

O caminho em lote existente usa `_carga_do_cadastro(por_jan, col)` e passa `cadastro=cad[(cid, ini)]`, `sem_motor=True` e `cxr=cxr_lavrado()(cid, ini)` a `InsumosDoDono`. A chamada `.dono(dia)` delega ao juiz real. `None` significa `sem_dono`, enquanto `sem_divergencia` fica zero sob a instrução de consultar todos os dias. O E6 original só consulta dono após detectar uma diferença diária de minutos. `app/escala/services/cadastro_realidade.py:185-202`, `app/escala/services/cadastro_realidade.py:565-597`, `app/ponto/services/cxr_na_lista.py:152-185`, `app/ponto/management/commands/e6_oraculo.py:98-110`, `app/ponto/management/commands/e6_oraculo.py:182-195`, `app/ponto/management/commands/e6_oraculo.py:331-378`.

A precedência pedida é própria da agregação mensal. Os três pontos consultados definem o dono diário, destinos, somas e ordem de exibição. `app/docs/LEIS.md:122`, `app/core/placar_estrutural.py:116-141`, `app/ponto/management/commands/e6_oraculo.py:98-110`, `app/ponto/management/commands/e6_oraculo.py:378-381`, `app/ponto/management/commands/e6_oraculo.py:425-439`.

O teto calculado é 27.497 dias-par, usando os 887 pares relatados [nao verificado]. A sonda pode consultar 31 vezes por colaborador distinto e reutilizar a contagem para suas rubricas. Tempo estimado na ordem de minutos [nao verificado], com custo também dependente do histórico de batidas e da lavra. `app/ponto/management/commands/e6_oraculo.py:156-180`, `app/ponto/management/commands/e6_oraculo.py:207-212`, `app/ponto/turnos.py:3138-3183`.

O envelope executa `tenant_command shell --schema=juliani` com os mounts da árvore e da sonda em leitura. O envelope mantém credencial, grants, arquivo temporário e trilha operacional próprios. `bin/sonda_leitura.sh:121-143`, `bin/sonda_leitura.sh:153-164`, `bin/sonda_leitura.sh:216-218`, `bin/sonda_leitura.sh:235-250`.

## 07/12 09:52 · sessao 744e1a131f4b · PAR-PELO-TURNO · construtor · origem=Code

**PAR-PELO-TURNO cura_c2 — achado.** Na cópia, o 12x36 e o Turno Partido passaram a excluir os pares C9 da HE automática usando a mesma leitura da Gestão. No feriado de controle, o par no teto manteve os 732 minutos de dobra. [Motor](/home/ronald/wt-codex-par-pelo-turno-222914/app/ponto/motor_calculo_v2.py:557) · [Teste](/home/ronald/wt-codex-par-pelo-turno-222914/app/ponto/tests/test_motor_he_c9.py:68) [nao verificado]

O RED inicial teve 10 falhas de asserção. Após a cura, os quatro testes novos e o recorte de 32 testes passaram em memória. Os cinco mutantes voltaram a falhar ao esvaziar a leitura C9, desligar a guarda da ata, retirar o bloqueio no 12x36, retirar o filtro diário ou reincluir o C9 na soma semanal. A suíte Django e a certificação pelo Code e pelo Opus ficam [nao verificado]. [RED, mutantes e comandos](/home/ronald/wt-codex-par-pelo-turno-222914/app/r.md:25) [nao verificado]

Há dois pontos pendentes. O Comercial e o oráculo ainda geram HE na fixture por caminhos fora do aval. A igualdade entre a HE retirada e o sinal da Gestão valeu na dobra integral e na base semanal ensaiadas. No dia comum, a cura retirou 465 minutos de HE e a Gestão mostrou os 945 minutos do vão bruto. [Pendências](/home/ronald/wt-codex-par-pelo-turno-222914/app/r.md:35)

O commit ficou pendente pela vedação expressa do brief. O corpo com `LEI-AKITA` e `OBRA` está no [r.md](/home/ronald/wt-codex-par-pelo-turno-222914/app/r.md:40). [nao verificado]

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

_11156 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
