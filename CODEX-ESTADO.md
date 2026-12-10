# CODEX-ESTADO

> Ultima resposta processada: **10/12/2026 18:59** · publicado em **10/12/2026 18:59** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 10/12 18:59 · sessao 109f8597877a · INVENTARIO-PELA-REGRA · leitura · origem=Code

RESUMO: sonda pronta | bloqueio da linha histórica individual por falta de chave admitida no TXT (`CLAUDE.md:122`, `app/folha/export.py:34-45`)

```python
import hashlib
import logging
import re
import unicodedata
from collections import defaultdict
from contextlib import contextmanager
from datetime import date, timedelta
from functools import lru_cache
from unittest.mock import patch

from django.utils import timezone

from colaboradores.models import Colaborador
from core.regua_cct import fonte_da_regua, impressao_da_regua
from escala.alimentacao import vinculos_dos_dias
from folha.export import (
    STATUS_NO_TXT, _rubricas_map, classificar_export, janela_competencia,
    montar_linhas_export, partes_da_linha, validar_layout_dominio,
)
from folha.models import ExportacaoDominio
from folha.pdf_export import _fmt
from ponto.calculador import regras
from ponto.models import FechamentoMensal
from ponto.motor_calculo_v2 import FATOR_HORA_NOTURNA
from ponto.services import fechamento
from ponto.services.espelho import autoridade_do_periodo
from ponto.turnos import turnos_do_colab

ANO, MES = 2026, 11
INI, FIM = date(2026, 10, 21), date(2026, 11, 20)
CORTE = date(2026, 12, 3)
COMP, RUB = "202611", "0025"
EMPRESAS = {"ja": 2, "jsp": 3}
NV = "[nao verificado]"
CASOS = (
    (1, "jsp", "d0ae1834428cbc6b5aa892d0b52a6e01b729071686b825c6124482f3c7968efc"),
    (2, "ja", "dc383f7f1dd27a23fc66009cb642d4aef5db1ab92d9e1a4d93f7187bf47fb7e4"),
    (3, "jsp", "62a820b642c10bb7fe807748e7bd9082e81c7d69a4542e1f543dd88670b8d1f8"),
    (4, "ja", "c89c30a620b6852ec45c50360ffd67cbf87967dddf719ebfe1b5cf9ee1a3030d"),
    (5, "jsp", "3a881d1b5f155c127e974f9d9e7dc158cf8bc93a122c47a878a37e2008908bf7"),
)


def norm(nome):
    decomposicao = unicodedata.normalize("NFKD", nome)
    sem_acento = "".join(c for c in decomposicao if not unicodedata.combining(c))
    return " ".join(sem_acento.upper().split())


@lru_cache(maxsize=1)
def indice():
    alvos = {chave for _, _, chave in CASOS}
    pares = defaultdict(list)
    consulta = Colaborador.objects.order_by().values_list("pk", "nome", "empresa_id")
    for pk, nome, empresa_id in consulta.iterator():
        chave = hashlib.sha256(norm(nome).encode("utf-8")).hexdigest()
        if chave in alvos:
            pares[chave].append((pk, empresa_id))
    return pares


def limpar(texto, colab):
    texto = str(texto)
    if colab is not None and colab.nome:
        for nome in {colab.nome, norm(colab.nome)}:
            texto = re.sub(re.escape(nome), "[nome]", texto, flags=re.IGNORECASE)
    texto = re.sub(r"(?<!\d)\d{3}\.?\d{3}\.?\d{3}-?\d{2}(?!\d)", "[CPF]", texto)
    return " ".join(texto.split())


def erro(caso, etapa, exc, colab=None):
    causa = exc.__cause__ or exc
    print(f"ERRO caso {caso}: {type(causa).__name__} {etapa} {limpar(causa, colab)}")


@contextmanager
def observar_fatias(colab, dados):
    apurar = fechamento.apurar_por_fatia

    def observar_apuracao(c, ini, fim, batidas, escalas, celulas, montar, **kwargs):
        motores = []

        def observar_motor(vinculo, de, ate):
            motor = montar(vinculo, de, ate)
            motores.append((vinculo.pk, de, ate, motor, impressao_da_regua(motor)))
            return motor

        ap = apurar(c, ini, fim, batidas, escalas, celulas, observar_motor, **kwargs)
        if c.pk == colab.pk:
            dados.update(ap=ap, janela=(ini, fim), motores=motores)
        return ap

    with patch.object(fechamento, "apurar_por_fatia", observar_apuracao):
        yield


def ler_mensal(colab, dados):
    particionar = regras.particionar_ft

    def observar_folgas(c, resultado, *args, **kwargs):
        particao = particionar(c, resultado, *args, **kwargs)
        if c.pk == colab.pk and dados.get("ap") and dados["ap"].resultado is resultado:
            dados["feriados"] = {id(f.periodo): f for f in particao[1]}
        return particao

    with observar_fatias(colab, dados), patch.object(regras, "particionar_ft", observar_folgas):
        return fechamento.recalcular_fechamento_mes(
            MES, ANO, empresa_id=colab.empresa_id, colaborador_ids=[colab.pk],
            somente_leitura=True, retornar_objeto=True, propagar_falha=True,
        ).get(colab.pk)


def medir_dia(periodos, feriados):
    relogio = legais = 0.0
    for p in periodos:
        rel, leg = p.minutos_noturnos_relogio, p.minutos_noturnos_legais
        f = feriados.get(id(p))
        if f is not None and f.minutos_noturnos_legais != leg:
            rel, leg = f.minutos_noturnos, f.minutos_noturnos_legais
        relogio += rel
        legais += leg
    return relogio, legais / 60


def local(batida):
    if batida is None:
        return "—"
    return timezone.localtime(batida.timestamp).isoformat(timespec="seconds")


def rotulo_fator(motor):
    fator = motor.fator_hora_noturna
    if fator == FATOR_HORA_NOTURNA:
        return "8/7"
    return format(fator, "g")


def memoria(colab, dados):
    dados_dia = dados
    mesma_janela = dados.get("janela") == (INI, FIM)
    aut = None
    if not mesma_janela:
        dados_dia = {}
        with observar_fatias(colab, dados_dia):
            aut = autoridade_do_periodo(colab, INI, FIM, competencia=(ANO, MES))
    ap = dados_dia.get("ap")
    if ap is None:
        resultado = aut.resultado
        cobertos, contexto_ft = set(), aut.contexto_por_periodo_ft or {}
    else:
        resultado = ap.resultado
        cobertos, contexto_ft = ap.dias_cobertos, ap.contexto_por_periodo_ft

    feriados = dados_dia.get("feriados", {})
    comparavel = mesma_janela and "feriados" in dados_dia
    if comparavel:
        fonte = "fechamento"
    elif mesma_janela:
        fonte = f"motor, ajuste mensal {NV}"
    else:
        fonte = "espelho, total bruto do motor"

    dias = [INI + timedelta(days=i) for i in range((FIM - INI).days + 1)]
    vinculos = vinculos_dos_dias((colab.pk, d) for d in dias)
    periodos, turnos = defaultdict(list), defaultdict(list)
    for p in resultado.periodos + resultado.periodos_ft:
        periodos[resultado.dia_da_jornada[id(p)]].append(p)
    for turno in turnos_do_colab(colab, INI, FIM):
        turnos[turno.data_turno].append(turno)

    print(f"Memoria diaria fonte={fonte}")
    print("Data\tPosto/escala\tCCT\tEntrada real\tSaida real\tNoturno real (min)\tFator\tNoturno devido (h)")
    totais = []
    for dia in dias:
        vinculo = vinculos[colab.pk, dia]
        posto = f"{vinculo.posto.nome} / {vinculo.tipo_escala.descricao}" if vinculo else "—"
        motores = []
        if ap is not None and dia in cobertos:
            candidatos = [(pk, m) for pk, de, ate, m, carimbo in dados_dia["motores"]
                          if de <= dia <= ate and carimbo == ap.regua_por_dia.get(dia)]
            do_vinculo = [m for pk, m in candidatos if pk == getattr(vinculo, "pk", None)]
            motores = do_vinculo or [m for _, m in candidatos]
        elif aut is not None and ap is None:
            motores = [aut.motor]

        motores.extend(contexto_ft[id(p)][0] for p in periodos[dia] if id(p) in contexto_ft)
        ccts = {fonte_da_regua(m) or NV for m in motores}
        fatores = {rotulo_fator(m) for m in motores}
        if not mesma_janela and not ccts:
            ccts = {origem or NV for de, ate, origem, _ in aut.regua_por_fatia if de <= dia <= ate}

        reais = turnos[dia]
        rel, h = medir_dia(periodos[dia], feriados)
        apurado = bool(periodos[dia]) or dia in cobertos
        if apurado:
            totais.append(h)
        print(
            dia, limpar(posto, colab), limpar(" / ".join(sorted(ccts)) or NV, colab),
            ",".join(local(t.entrada) for t in reais) or "—",
            ",".join(local(t.saida) for t in reais) or "—",
            f"{rel:.9f}" if any(p.saida is not None for p in periodos[dia]) else "—",
            " / ".join(sorted(fatores)) or NV, f"{h:.9f}" if apurado else "—", sep="\t",
        )

    total = sum(totais) if totais or comparavel else None
    print("Total memoria (h)", f"{total:.9f}" if total is not None else NV)
    return total, comparavel


def pos_pouso(colab, mensal, total, comparavel):
    empresa = colab.empresa
    ini, fim = janela_competencia(empresa, MES, ANO)
    if mensal is None:
        print(f"Hasner pos-pouso apuracao={NV} txt=SEM_FECHAMENTO_LIDO janela={ini}/{fim}") [nao verificado]
        return

    horas = float(mensal.horas_noturnas)
    delta = f"{horas - round(total, 2):+.2f}" if comparavel and total is not None else NV
    print(f"Hasner pos-pouso apuracao_h={horas:.2f} delta_mensal_memoria_h={delta} janela={ini}/{fim}") [nao verificado]

    gravados = FechamentoMensal.objects.filter(
        colaborador__empresa=empresa, mes=MES, ano=ANO, status__in=STATUS_NO_TXT,
    )
    if not gravados.exists():
        print("TXT rubrica=25 SEM_FECHAMENTO_GRAVADO_HABILITANTE")
        return
    abertos = dict(gravados.filter(colaborador_id=colab.pk)
                   .values_list("colaborador_id", "turnos_abertos"))
    itens = classificar_export(empresa, MES, ANO, fechamentos=[mensal], abertos_gravados=abertos)
    if itens[0]["status"] != "entra":
        print(f"TXT rubrica=25 SEM_LINHA motivo={itens[0]['motivo']}")
        return

    linhas, _ = montar_linhas_export(empresa, MES, ANO, itens=itens, fechamentos=[mensal])
    falhas = validar_layout_dominio(linhas)
    if falhas:
        raise ValueError(f"layout do TXT do caso com {len(falhas)} falha(s)")
    valores = []
    for linha in linhas:
        p = partes_da_linha(linha)
        if p and p["reg"] == "10" and p["competencia"] == COMP and p["rubrica"] == RUB:
            valores.append(p["valor"])
    if not valores:
        print("TXT rubrica=25 SEM_LINHA")
        return

    tipos = {r.tipo for r in _rubricas_map(empresa).values() if r.codigo_fopag.zfill(4) == RUB}
    tipo = next(iter(tipos)) if len(tipos) == 1 else None
    valores_fmt = " / ".join(_fmt(valor, tipo) for valor in valores)
    print(f"TXT rubrica=25 valores={valores_fmt}")


def historico(colab):
    arquivos = ExportacaoDominio.objects.filter(
        empresa_id=colab.empresa_id, mes=MES, ano=ANO, gerado_em__date=CORTE,
    )
    if not arquivos.exists():
        print("Hasner 03/12 SEM_EXPORTACAO_REGISTRADA")
    elif not arquivos.exclude(conteudo="").exists():
        print(f"Hasner 03/12 SEM_CONTEUDO rubrica=25 {NV}")
    else:
        print(f"Hasner 03/12 EXPORTACAO_REGISTRADA rubrica=25 {NV} SEM_CHAVE_NO_TXT")


def main():
    nivel = logging.root.manager.disable
    logging.disable(logging.CRITICAL)
    try:
        for caso, empresa, chave in CASOS:
            colab = None
            try:
                pares = indice().get(chave, ())
                if len(pares) != 1 or pares[0][1] != EMPRESAS[empresa]:
                    estado = "AMBIGUO" if len(pares) > 1 else "SEM_PAR"
                    print(f"CASO {caso} empresa={empresa} rubrica=25 match={estado} col=-")
                    continue
                colab = Colaborador.objects.select_related("empresa").get(
                    pk=pares[0][0], empresa_id=EMPRESAS[empresa],
                )
                print(f"CASO {caso} empresa={empresa} rubrica=25 match=ok col={colab.pk}")

                dados, mensal = {}, None
                try:
                    mensal = ler_mensal(colab, dados)
                except Exception as exc:
                    erro(caso, "apuracao", exc, colab)

                total, comparavel = None, False
                try:
                    total, comparavel = memoria(colab, dados)
                except Exception as exc:
                    erro(caso, "memoria", exc, colab)

                try:
                    pos_pouso(colab, mensal, total, comparavel)
                except Exception as exc:
                    erro(caso, "TXT atual", exc, colab)

                historico(colab)
            except Exception as exc:
                erro(caso, "identificacao ou historico", exc, colab)
    finally:
        logging.disable(nivel)


main()
```

**Identificação.** Os cinco hashes vêm do gabarito anexado. O caso 2 tem hash na linha da rubrica 243 e o caso 5 tem o mesmo hash nas três linhas de outras rubricas. A busca conta homônimos normalizados no tenant antes de conferir a empresa do par único, conforme o modelo anexado. `x_gabarito_hash_10casos.tsv:2-12`, `app/colaboradores/models.py:319-321`, `CLAUDE.md:122`.

| Coluna | Fonte |
|---|---|
| Data | `ResultadoMes.dia_da_jornada` agrupa os períodos do motor. `Turno.data_turno` agrupa as marcações apresentadas. `app/ponto/motor_calculo_v2.py:3011`, `app/ponto/turnos.py:319-331`, `app/ponto/turnos.py:3231-3236` |
| Posto/escala | `vinculos_dos_dias` chama `vinculo_do_dia` com as células e vigências. A coluna lê o posto e a descrição da escala do vínculo. `app/escala/alimentacao.py:281-298`, `app/escala/alimentacao.py:346-370`, `app/escala/models.py:48`, `app/escala/models.py:871-874` |
| CCT | `fonte_da_regua` lê a origem registrada no motor da fatia. `regua_para` consulta o vínculo da data e resolve a `AplicacaoConvencao` pela empresa, praça e vigência. `app/core/regua_cct.py:251-275`, `app/core/regua_cct.py:328-366`, `app/core/regua_cct.py:479-508`, `app/ponto/services/fechamento.py:342-348` |
| Entrada real e Saída real | `turnos_do_colab` lê `batidas_apuraveis` e devolve as pontas julgadas. A sonda apresenta as pontas na ordem dos turnos, com `timezone.localtime` e data completa para mostrar a virada. `app/ponto/turnos.py:319-331`, `app/ponto/turnos.py:1862-1877`, `app/ponto/turnos.py:2999-3031`, `app/ponto/turnos.py:3163-3170`, `CLAUDE.md:123-124` |
| Noturno real, Fator e Noturno devido | `MotorBase.calcular_noturnas` devolve minutos de relógio e legais, já com os intervalos julgados e a regra de prorrogação. `_escrever_noturnas` publica os dois no período. O fator vem de `motor.fator_hora_noturna`. Quando a promoção de folga em feriado altera o noturno legal, a sonda lê o ajuste devolvido por `particionar_ft`, o mesmo que entra no mensal. `app/ponto/motor_calculo_v2.py:44-46`, `app/ponto/motor_calculo_v2.py:1089-1125`, `app/core/regua_cct.py:458-472`, `app/ponto/calculador/regras.py:432-450`, `app/ponto/services/fechamento.py:1187-1214` |

**Hasner pós-pouso.** Na cópia, a competência 11 recalcula em memória. O mensal gravado fornece os campos iniciais, a existência de fechamento habilitante e os turnos abertos usados na classificação. A rubrica `adicional_noturno` vem de `horas_noturnas` do objeto recalculado. A sonda passa esse objeto pelo classificador, pelo montador e pelo validador de layout do TXT para o caso. A liberação da empresa inteira pela porta HTTP fica [nao verificado]. Se a janela efetiva da empresa divergir da janela pedida, a memória usa a autoridade do espelho para o recorte fixo e o delta mensal fica [nao verificado]. `app/folha/views.py:133-188`, `app/folha/views.py:231-248`, `app/ponto/services/fechamento.py:39-53`, `app/ponto/services/fechamento.py:766-784`, `app/ponto/services/fechamento.py:1139-1156`, `app/folha/export.py:461`, `app/folha/export.py:795-850`, `app/ponto/services/espelho.py:1199-1234`.

**Histórico de 03/12.** `ExportacaoDominio` guarda empresa, competência, data de geração e cópia fiel do TXT. O registro `10` identifica a pessoa por `codigo_dominio` e carrega competência, rubrica e valor. O PDF acrescenta o nome consultando a matrícula no cadastro atual. Por isso, a sonda verifica a existência da exportação e do conteúdo em 03/12, e o valor individual continua [nao verificado] sob a chave exigida. `app/folha/models.py:75-86`, `app/folha/models.py:173-188`, `app/folha/export.py:34-45`, `app/folha/export.py:246-252`, `app/folha/export.py:829-843`, `app/folha/pdf_export.py:144-150`, `CLAUDE.md:122`.

**Casos 8 e 9.** `1979` e `379` ficam `SEM_NOME`. O Hasner tem CPF único e nome completo no cadastro. Uma fonte do Domínio com CPF ou nome completo permitiria aplicar a chave prevista na regra. O TXT da folha carrega matrícula. `x_planilha.txt:10-11`, `x_gabarito_hash_10casos.tsv:1-12`, `app/colaboradores/models.py:311-321`, `app/folha/export.py:34-45`, `CLAUDE.md:122`.

**Verificação.** Sintaxe e verificações com objetos simulados passaram. Execução no tenant, valores de produção e hash Git da cópia [nao verificado]. O conteúdo de `r.md` está nesta resposta. O envelope chama o shell `juliani` e mantém sua própria trilha operacional. `bin/sonda_leitura.sh:235-250`.

## 10/12 18:56 · sessao 976b1e573c5c · PAREI-ESTACIONA-SO-A-OBRA · verificador · origem=Code

RESUMO: bloqueia 4

1. **O `rc_sem_colher` ainda decide pela primeira linha.** `ociosas()` consulta `_estacionadas`, mas mantém `_pareis_do_topo()` e `_parei_nomeia()` como outra via para suprimir o aviso. Num ensaio em memória com `PARK-A` como única cabeça e ociosa há 800 s, `PAREI: PARK-A | espera Ronald` suprime `OBRA OCIOSA` na primeira linha útil. A mesma declaração depois de `Nota` deixa `PARK-A` aparecer. O juiz retorna `{}` nas duas posições. O selo vizinho ainda protege expressamente o recorte `janela[:1]`. `bin/rc_sem_colher.py:679`, `bin/rc_sem_colher.py:687`, `bin/rc_sem_colher.py:780`, `bin/tests/test_rc_sem_colher.sh:1210`

2. **O alarme e o Stop divergem no censo.** Para `!` e `lei:`, o alarme passou a usar `_estacionadas` e `_relato_parou`. Para censo, ele limpa e testa todas as linhas do bloco. Com `> PAREI: censo-PARK-A | espera Codex` e a prova do produtor simulada como válida, o alarme cala e o Stop deixa de reconhecer a declaração. A asserção do `PAREI:` sem `!` usa `bloco-x`, ausente do BACKLOG da fixture, de modo que também passa se o filtro de `!` cair. Em memória, `PAREI: ! CLEAR PARK-A` e `PAREI: ! COTA PARK-A` deixam o alarme ativo, mas os selos encontrados para essas formas exercitam as portas do Stop. `bin/alarme_sessao_ociosa.py:142`, `bin/hook_stop_fila1.py:949`, `bin/hook_stop_fila1.py:963`, `bin/hook_stop_fila1.py:1723`, `bin/tests/test_hook_esperando_com_prova.sh:42`, `bin/tests/test_hook_esperando_com_prova.sh:243`, `bin/tests/test_orcamento_contexto.sh:347`, `bin/tests/test_disjuntor.sh:530`

3. **O B3 unificou a leitura de `TopoB3.inteiro`, mas ainda há recortes paralelos em `bin/`.** O censo por busca textual em todo `bin/` e AST dos Python e heredocs encontrou o handoff lendo até `## ` com limpeza própria, o rearme B3 editando até `## ` e o vigia de disco com recorte e contagem próprios. No ensaio `AVISO: atual` → `- 16:50 colhido PARK-B` → `PAREI: ! PARK-A B3 | espera Ronald` → `## seção`, o bloco central exclui o `PAREI`, o handoff o recolhe e o rearme o marca `RESPONDIDA`. Uma linha `AVISO: DISCO-VIGIA historico` na mesma posição é removida pelo vigia. Também seguem leitores da primeira linha no handoff do censo e nas portas específicas CLEAR/COTA do hook. `bin/disjuntor.py:1233`, `bin/disjuntor.py:2112`, `bin/handoff_sessao.sh:106`, `bin/handoff_sessao.sh:148`, `bin/disco_estado.py:426`, `bin/hook_stop_fila1.py:540`, `bin/hook_stop_fila1.py:1403`, `bin/hook_stop_fila1.py:1658`

4. **O diário corta uma pergunta de lei ainda registrada como trava.** Na cópia, o primeiro diário está na linha 191. A pergunta `lei: E2-PAI-FECHADO-COM-DISPUTA-VIVA` está na linha 4060, e duas conferências de vagas registram a obra travada por lei. Com o BACKLOG da cópia, o juiz considera a obra andável. Aplicando o recorte antigo em memória, ela fica estacionada por `lei`. Com o novo, desaparece de `_estacionadas`. É uma das sete exclusões que a sonda classificou como históricas. Há ainda um erro na outra borda: `# RELATO` → faixa de censo → `# RELATO` → `PAREI: ! PARK-A` atravessa o segundo cabeçalho porque `out` segue vazio. `app/docs/RELATO.md:191`, `app/docs/RELATO.md:209`, `app/docs/RELATO.md:1815`, `app/docs/RELATO.md:4060`, `app/docs/BACKLOG.md:2330`, `x_medida_topo.txt:13`, `bin/hook_stop_fila1.py:535`, `bin/hook_stop_fila1.py:1742`

**RED e mutantes.** O RED reproduz os quatro sintomas da c2 nas fixtures. Os mutantes mordem a retirada da consulta de `ociosas`, o retorno à regra antiga do alarme, a duplicação com o literal exato da limpeza e a remoção do corte por diário. A cobertura fica aquém da classe: o AST olha três módulos e aceitaria uma cópia equivalente com os caracteres de `lstrip` reordenados, e o teste do diário pressupõe que tudo abaixo dele seja histórico. O segundo `# RELATO` com somente a faixa de censo acima também fica fora da fixture. `x_red.txt:2`, `x_mutante.txt:56`, `bin/tests/test_parei_estaciona_so_a_obra.sh:156`, `bin/tests/test_parei_estaciona_so_a_obra.sh:206`, `bin/tests/test_parei_estaciona_so_a_obra.sh:215`

**Bateria parcial.** `test_b3_solta_sozinho rc=2` tem atribuição **[nao verificado]**. O delta altera casos e um mutante desse selo, e o `2` agrega falhas de casos, controles e mutantes. O anexo traz o código agregado, sem o caso que caiu ou o resultado na base. `test_codex_n_vagas rc=124` tem precedente de timeout na base e na versão curada de outra obra. Neste delta, o selo usa o disjuntor real no caminho do censo, fora dos trechos alterados. A causa exata dos 900 s nesta execução e a repetição em `3a19d37ec` ficam **[nao verificado]**. `x_bateria_parcial.txt:5`, `x_bateria_parcial.txt:7`, `bin/tests/test_b3_solta_sozinho.sh:1642`, `bin/tests/test_b3_solta_sozinho.sh:2076`, `bin/tests/test_b3_solta_sozinho.sh:2300`, `bin/tests/test_codex_n_vagas.sh:45`, `bin/disjuntor.py:3020`, `app/docs/RELATO.md:3127`

Os 12 blobs alterados na cópia conferem com o diff anexado. A mensagem e o pai do commit ficam **[nao verificado]**. O conteúdo de `r.md` está nesta resposta, em modo somente leitura. `x_diff_c3.diff:1` [nao verificado]

## 10/12 18:55 · sessao 0879a0eacca1 · FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO · construtor · origem=Code

RESUMO: verde -- 3 entradas [nao verificado]

`main`, `medir_com_rollback` e `medir_frota` usam `localdate(agora)` como referência da sonda e foram registradas em `CLASSIFICAR['B2_menos_B1']`. `scripts/folha_c20_custo_e_diff.py:88,271,295`, [core/tests/test_medida_turno_do_par.py:445](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-185104/app/core/tests/test_medida_turno_do_par.py:445).

O RED teve uma falha na catraca. Após a edição, os 43 testes passaram. Cada mutante removeu uma das três entradas em memória e reproduziu a falha na mesma asserção. Os testes usaram o executor em memória com `unittest`. A execução com Django fica [nao verificado]. [r.md:18](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-185104/app/r.md:18). [nao verificado]

O `r.md` contém o diff, as saídas e o bloco pronto do commit. Ruff 0.17.4 passou. A versão fixada 0.16.4 fica [nao verificado]. [r.md:11](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-185104/app/r.md:11), [r.md:51](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-185104/app/r.md:51). [nao verificado]

## 10/12 18:52 · sessao 836932e7c141 · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

Implementei a sonda c38 na cópia, sem commit. Ela registra as batidas apuráveis pelo dia do turno, com horário local e tipo. Em cada passagem da L-093, lê do motor o previsto líquido, o trabalhado real, o déficit com sinal, o teto, os minutos fora da janela de HE por período e as pontas após abono e após o teto. Quando o motor pula o cálculo do limite, esses valores saem como `null`. [Batidas](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-173509/bin/intervalo_c38_insumos.py:101) · [Teto](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-173509/bin/intervalo_c38_insumos.py:176) [nao verificado]

A captura usa uma transação `READ ONLY` no banco `sombra` e emite uma linha `INSUMOS_JSON`. O `--comparar` emite uma linha por par com `antes` e `depois`, inclusive quando os valores são iguais. O `py_compile` passou em memória. Com dois JSON sintéticos, o comparador emitiu uma linha com déficit **95 → 35 min** e antecipação final **80 → 35 min**. [Captura](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-173509/bin/intervalo_c38_insumos.py:456) · [Comparador](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-173509/bin/intervalo_c38_insumos.py:515) [nao verificado]

Os três testes passaram na sonda e falharam por asserção com os respectivos mutantes em memória. [nao verificado]

- Trocar o dia atribuído pelo juiz pela data civil removeu a saída das 06:00 do turno. [Teste](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-173509/bin/tests/test_intervalo_c38_insumos.py:46) [nao verificado]
- Retirar a observação da chamada a `max` deixou o trabalhado real em `null`, em vez de 385 min. [Teste](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-173509/bin/tests/test_intervalo_c38_insumos.py:64) [nao verificado]
- Suprimir a linha quando os dois lados são iguais fez o comparador emitir zero linhas. [Teste](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-173509/bin/tests/test_intervalo_c38_insumos.py:128) [nao verificado]

Execução na sombra, desconto final dos 31 pares D e certificação pelo Code e pelo opus [nao verificado].

## 10/12 18:50 · sessao 5e324c6a7487 · PAR-PELO-TURNO · leitura · origem=Code

RESUMO: a=3 b=2 c=0

**1. (a) EFEITO-DA-OBRA — corrigir o teste.** A L-115 fecha pela posição o par 16:00–17:30. Como só uma ponta do dia está a mais de 3 h do marco, a L-084 mantém a janela. O main devolvia 130 min desde o marco de 15:20. A linha `:1960` do diff limita o recorte à duração do par, como manda o aval **PAR-RECORTE-1012-1820**. A cauda dá **90 min fora, 0 trabalhados e 0 HE**. O dia fecha em **146 + 90 = 236 min**, o total do juiz. Trocar `self.assertEqual(lido['fora_janela'], 130.0)` por `self.assertEqual(lido['fora_janela'], 90.0)` e atualizar o comentário que fixa os 130. `app/docs/LEIS.md:115–116,153`, `cbb30a957:app/ponto/motor_calculo_v2.py:1948`, `app/ponto/motor_calculo_v2.py:1960,2820–2831`, `app/ponto/tests/test_bob_dia_pago_se_contradiz.py:204–219`.

**2. (a) EFEITO-DA-OBRA — corrigir o teste e preservar a cobertura do portão.** O main levava a entrada do par 17:30–18:30 até 19:00. As linhas `:1981–1982` do diff limitam a entrada à saída real, conforme **PAR-RECORTE-1012-1820**. O efetivo fica **18:30–18:30**, com **60 min brutos, 0 trabalhados, 60 fora e 0 HE**. Em `:5051–5053`, trocar a exigência `_s < _e` por `self.assertEqual((_e, _s), (p.saida, p.saida))` e cobrar esses minutos. Em `:5058–5062`, esperar `(efetivo_invertido, relidos) == (0, 1)` e `invertidos == []`. Em `:5066`, esperar `dias_sem_pontualidade_por_par_nao_lido == 0`. Manter o balanço do censo e exercitar a recusa com um carimbo invertido injetado pelo gancho `v3c(..., antes=...)`. O portão só recusa `s_ < e`. `cbb30a957:app/ponto/motor_calculo_v2.py:1965–1973`, `app/ponto/motor_calculo_v2.py:1981–1982,3036–3045`, `app/ponto/tests/test_o280_bateria_da_lei.py:4685–4705,5043–5067`, `app/ponto/calculador/periodo.py:702–706,802–803,825–842`.

**3. (b) VERMELHO-DE-BASE — relógio solto.** Em ambas as árvores, a fixture monta o feriado de 10/12 com célula `trabalha=True`, turno 08:00–17:00 e relógio real. Ao criar o chamado, o `post_save` aciona o cartório. A partir das 17:00, ele pode lavrar a ata antes da reavaliação. Com a ata furada, a porta de fechamento recusa e o chamado fica `aberto`. A fatia própria `394d92461` congela a fixture às **16:00** e preserva a asserção `status_local == 'resolvido'`. Hora efetiva da inteira e reexecução no main [nao verificado]. `cbb30a957:app/ponto/tests/test_reavaliar_feriado_pelo_juiz.py:16–43,94–105`, `app/chamados/signals.py:222–230`, `app/ponto/services/cartorio.py:2230–2262`, `app/chamados/juizes.py:566–570`, `app/chamados/models.py:1366–1373`, `394d92461:app/ponto/tests/test_reavaliar_feriado_pelo_juiz.py:14–24`.

**4. (b) VERMELHO-DE-BASE conhecido — com ressalva no hash exato.** O selo procura os nomes no `RELATO.md` vivo. O pedido foi movido para `RELATO-ARQUIVO.md`. O main já registrou falha no mesmo teste e na mesma asserção, e os avais **SOLTA-NOITE-2-0612-2355**, item 2, e **FATIA2-TEM-DONO-1012-1250** tratam o caso como vermelho de base com fatia própria. Executei o corpo do teste em memória com os arquivos versionados, sem Django. A c26 falha por `limite_decisao_rotulo`. **O `cbb30a957` exato passa**, porque a própria nota da triagem contém esse nome. A inteira desse hash [nao verificado]. `app/ponto/tests/test_tela_gestao_he_fatia2_lote_limite.py:254–281`, `app/docs/RELATO-ARQUIVO.md:54479–54480`, `cbb30a957:app/docs/RELATO.md:843,1270,1280`, `cbb30a957:app/docs/PROMPTS.md:3616,3659`.

**5. (a) EFEITO-DA-OBRA — corrigir as duas expectativas de valor.** No par 06:00–06:30, com escala 07:00–15:00, o main contava 60 min fora. O mesmo recorte das linhas `:1981–1982`, pelo aval **PAR-RECORTE-1012-1820**, conta os **30 min reais**, com 0 trabalhados. O teto L-093 usa `trabalhado + fora`. A antecipada passa de `480 − 60 = 420 min` para `480 − 30 = 450 min`, ou **7,5 h**. Trocar `(0, 7)` por `(0, 7.5)` em `:507` e `(self.DIA, 0, 7)` por `(self.DIA, 0, 7.5)` em `:509`. Preservar `rubricas == {}` e a recusa por falta de dono. `cbb30a957:app/ponto/motor_calculo_v2.py:1334–1344,1965–1973`, `app/ponto/motor_calculo_v2.py:1337–1347,1981–1982,3568–3571`, `app/ponto/tests/test_feriado_um_juiz.py:387–395,503–511`, `app/docs/LEIS.md:111`.

No Partido **07:32–07:43**, a **LEI-DO-DIA** faz a janela e a pontualidade lerem a jornada herdada, com marco **07:00**. O selo da c26 cobra **11 total, 0 trabalhados, 11 fora e 0 HE**. A **LEI-DO-C9** faz os leitores consumirem o sinal do juiz do turno. Quando o juiz publica C9, o par vai à Gestão para conferência, com **0 HE automática**. Essas regras sustentam a correção das três expectativas de teste acima. `app/docs/LEIS.md:117`, `app/ponto/motor_calculo_v2.py:1718–1720,2306–2318,2718–2725`, `app/ponto/tests/test_ramo2b_c2_base_da_he.py:423–436`, `app/ponto/turnos.py:200–221,363–380`, `app/docs/PROMPTS.md:3618,3622`.

## 10/12 18:49 · sessao bbf7b7628fa7 · ORACULO-E6-43-DEFEITOS · construtor · origem=Code

**PAREI na equivalência do vigia.** A troca muda o alerta em um caso reproduzido em memória. A worktree ficou sem diff e sem commit. [Pareamento do vigia](/home/ronald/wt-codex-oraculo-e6-43-defeitos-174316/app/ponto/management/commands/vigiar_motor_autoridade.py:74) · [Regra da autoridade](/home/ronald/wt-codex-oraculo-e6-43-defeitos-174316/app/ponto/turnos.py:858) [nao verificado]

O mutante experimental substituiu o laço do vigia pela soma dos pares retornados por `_pares_marcados` em turnos fechados. No caso `EEES` às `08:00, 12:00, 13:00, 17:00`, com pausa cadastrada das 12h às 13h, a autoridade absorveu as duas marcas internas, mas recusou o par `E→E` sem respaldo da ata. A cobertura passou de **480 para 540 min**. Com o retorno do motor fixado em 480 min, limiar 15 e teto 0, a asserção de equivalência falhou: o comando passou de `IGUAL`, saída 0, para `DIF -60min`, saída 2. [Absorção](/home/ronald/wt-codex-oraculo-e6-43-defeitos-174316/app/ponto/turnos.py:1370) · [Aceitação do par](/home/ronald/wt-codex-oraculo-e6-43-defeitos-174316/app/ponto/turnos.py:858) · [Alerta](/home/ronald/wt-codex-oraculo-e6-43-defeitos-174316/app/ponto/management/commands/vigiar_motor_autoridade.py:90) [nao verificado]

Os controles deram a mesma cobertura antes e depois: `ESES` 480 min, `EEEE` sem marcos 0 min, `EEEE` com pausa declarada pela ata 480 min, virada da meia-noite 420 min e pausa cadastrada sem batidas internas 540 min. [Cobertura](/home/ronald/wt-codex-oraculo-e6-43-defeitos-174316/app/ponto/management/commands/vigiar_motor_autoridade.py:65) · [Carimbos da ata](/home/ronald/wt-codex-oraculo-e6-43-defeitos-174316/app/ponto/turnos.py:1304)

O outro comando de auditoria, `e6_piso_autopsia`, também tem uma diferença concreta: descarta blocos ímpares inteiros, enquanto `minutos_do_oraculo` soma os pares fechados desses blocos. O censo ficou em `pareadores=10`, `A1=7` e `derivacoes_de_dia=55`, com os registros congelados e o pareamento independente do R1 preservado. [Autópsia](/home/ronald/wt-codex-oraculo-e6-43-defeitos-174316/app/ponto/management/commands/e6_piso_autopsia.py:89) · [Núcleo](/home/ronald/wt-codex-oraculo-e6-43-defeitos-174316/app/ponto/calculador/nucleo.py:244) · [Catraca](/home/ronald/wt-codex-oraculo-e6-43-defeitos-174316/app/core/tests/test_medida_turno_do_par.py:130) · [R1](/home/ronald/wt-codex-oraculo-e6-43-defeitos-174316/app/ponto/oraculo_r1.py:174)

- **Triagem isolada:** 9 testes, 3 verdes e 7 falhas, contando os dois subcasos de `MORDE_numero_curado` separadamente. [Catraca](/home/ronald/wt-codex-oraculo-e6-43-defeitos-174316/app/core/tests/test_medida_turno_do_par.py:495) · [Subcasos](/home/ronald/wt-codex-oraculo-e6-43-defeitos-174316/app/core/tests/test_medida_turno_do_par.py:920) [nao verificado]
- **Recortes locais:** 15 testes do oráculo e 8 dos contratos que citam o vigia passaram. Ruff 0.17.4 passou no comando original. Os contratos do vigia rodaram em memória com `unittest`. [R1](/home/ronald/wt-codex-oraculo-e6-43-defeitos-174316/app/ponto/tests/test_oraculo_r1_independencia.py:119) · [Porta dos períodos](/home/ronald/wt-codex-oraculo-e6-43-defeitos-174316/app/ponto/tests/test_s5b_porta_unica.py:486) · [Vínculo](/home/ronald/wt-codex-oraculo-e6-43-defeitos-174316/app/ponto/tests/test_regua_do_periodo_vem_da_janela.py:280) · [Ruff](/home/ronald/wt-codex-oraculo-e6-43-defeitos-174316/app/ruff.toml:1) [nao verificado]
- **Consumidores:** a configuração direciona a saída do vigia para `vigia_motor.log`. O adaptador do motor e o alinhador da escala já leem os pares julgados pela autoridade. Efeito em produção [nao verificado]. [Configuração](/home/ronald/wt-codex-oraculo-e6-43-defeitos-174316/app/config/crons.py:596) · [Adaptador](/home/ronald/wt-codex-oraculo-e6-43-defeitos-174316/app/ponto/adaptador_motor.py:79) · [Alinhador](/home/ronald/wt-codex-oraculo-e6-43-defeitos-174316/app/escala/utils.py:455)

## 10/12 18:49 · sessao eb98135b7f31 · - · - · origem=Ronald (tmux)

**5 — (a) EFEITO-DA-OBRA, com ajuste no teste.** A fixture usa `06:00–06:30` e escala `07:00–15:00`, com 480 minutos previstos e sem pausa. O main registrava 60 minutos fora entre entrada e marco. A c26 fixa a entrada efetiva em `06:30` e limita o fora a 30 minutos, conforme `PAR-RECORTE-1012-1820`. O teto da L-093 passa de `480 − 60 = 420 min` para `480 − 30 = 450 min`, ou 7,5 h. `app/ponto/tests/test_feriado_um_juiz.py:387–395,503–507`, `cbb30a957:app/ponto/janela_he.py:125–136`, `cbb30a957:app/ponto/motor_calculo_v2.py:1965–1973`, `app/ponto/motor_calculo_v2.py:1980–1984,1334–1347`, `app/docs/LEIS.md:111`.

Trocar `(0, 7)` por `(0, 7.5)` na asserção mensal e `(self.DIA, 0, 7)` por `(self.DIA, 0, 7.5)` na do `DiaPago`. A recusa por falta de dono continua sendo a propriedade coberta. `app/ponto/tests/test_feriado_um_juiz.py:506–511`.

**4 — ressalva confirmada.** Executei a função do teste em memória com os arquivos de cada SHA, sem Django. Passa em `cbb30a957` porque uma linha da própria triagem cita `limite_decisao_rotulo`. Falha em `5b523447` pelo texto ausente. O vermelho histórico de base e seu tratamento operacional estão registrados no RELATO e no aval `SOLTA-NOITE-2-0612-2355`, item 2. `cbb30a957:app/docs/RELATO.md:843,1280`, `app/ponto/tests/test_tela_gestao_he_fatia2_lote_limite.py:254–261`, `app/docs/PROMPTS.md:3616`.

## 10/12 18:49 · sessao c980fc9f5f28 · - · - · origem=Ronald (tmux)

**3. VERMELHO-DE-BASE.** A fixture de 10/12/2026 monta uma célula 08:00–17:00 com `trabalha=True` e cria o chamado sem congelar o relógio. O `post_save` chama o cartório, que lê a hora real. A partir do fim do turno, a ata pode registrar uma lâmpada apagada. O gate de fechamento então lê a célula furada antes de consultar o fallback do juiz do feriado. O mesmo caminho está em `cbb30a957`. A fatia `394d92461` congela o relógio às 16:00 e preserva a asserção. A hora efetiva da inteira c26 está [nao verificado]. `app/ponto/tests/test_reavaliar_feriado_pelo_juiz.py:35-43,68-73,94-105`, `app/chamados/signals.py:195-230`, `app/ponto/services/cartorio.py:2230-2252`, `app/chamados/juizes.py:566-570`, `app/chamados/models.py:1366-1373`, `394d92461:app/ponto/tests/test_reavaliar_feriado_pelo_juiz.py:14-24`.

**4. VERMELHO-DE-BASE histórico, com ressalva para o hash exato.** O selo procura o texto no `RELATO.md` vivo, embora o pedido tenha ido para `RELATO-ARQUIVO.md`. Uma inteira anterior do main registrou o mesmo teste e o mesmo assert, e `SOLTA-NOITE-2-0612-2355` item 2 permite variação do token. Em `cbb30a957`, porém, a própria nota de investigação na linha 1280 contém incidentalmente `limite_decisao_rotulo`, e os outros três nomes também ocorrem. Executei em memória a classe de teste extraída da AST, com os blobs versionados e `unittest.TestCase`, sem Django. Ela passa no `cbb30a957` e falha na c26. A inteira do hash exato está [nao verificado]. `app/ponto/tests/test_tela_gestao_he_fatia2_lote_limite.py:254-281`, `app/docs/RELATO-ARQUIVO.md:54479-54480`, `app/docs/RELATO.md:787,793,952`, `app/docs/PROMPTS.md:3616`, `cbb30a957:app/docs/RELATO.md:843,888,1002,1280`, `cbb30a957:app/docs/PROMPTS.md:3659`.

## 10/12 18:48 · sessao 3116c84cdcd0 · - · - · origem=Ronald (tmux)

**1. EFEITO-DA-OBRA.** O `main` devolvia o marco de saída e os minutos desde o marco (`app/ponto/motor_calculo_v2.py:1948` em `cbb30a957`). O diff da c26 colapsa a saída efetiva na entrada quando o marco antecede o par e mede `saída − entrada` (`app/ponto/motor_calculo_v2.py:1960`). Pelo aval `PAR-RECORTE-1012-1820`, a cauda posicional 16:00–17:30 fica com 90 minutos fora, 0 de trabalho e 0 HE. O dia tem 146 minutos trabalhados e `146 + 90 = 236`, como no juiz. A correção é trocar `self.assertEqual(lido['fora_janela'], 130.0)` por `self.assertEqual(lido['fora_janela'], 90.0)` e atualizar o comentário que documenta o comportamento antigo. `app/ponto/tests/test_bob_dia_pago_se_contradiz.py:204–219`, `app/ponto/motor_calculo_v2.py:2820–2831`, `app/docs/LEIS.md:115–116,153`.

**2. EFEITO-DA-OBRA.** No fixture 17:30–18:30 com marco 19:00, o `main` devolvia a entrada recortada em 19:00 e a saída em 18:30 (`app/ponto/motor_calculo_v2.py:1885–1898,1965–1973` em `cbb30a957`). Pelo mesmo aval, o diff limita a entrada efetiva à saída e recalcula a parte de fora (`app/ponto/motor_calculo_v2.py:1977–1985`). As efetivas passam a 18:30–18:30, com 60 brutos, 0 trabalhados, 60 fora e 0 HE. A correção é trocar a asserção de inversão por `self.assertEqual((_e, _s), (p.saida, p.saida))`, cobrar `(0.0, 60.0, 0.0)` para `(p.minutos_trabalhados, p.minutos_fora_janela, p.minutos_extra)`, trocar `(1, 0)` por `(0, 1)` para `(censo.efetivo_invertido, censo.relidos)`, afirmar `censo.invertidos == []` no lugar da conferência do item e trocar `dias_sem_pontualidade_por_par_nao_lido` de 1 por 0. A releitura recusa somente `saída < entrada`. O teste pode continuar cobrando rubricas não negativas e contador igual ao universo. Para exercitar a recusa, `v3c(..., antes=...)` permite injetar um carimbo invertido antes da releitura. `app/ponto/tests/test_o280_bateria_da_lei.py:4685–4705,5043–5067`, `app/ponto/calculador/periodo.py:702–706,755–769,802–803,825–842`.

O teste de referência da c26 sela o Partido 07:32–07:43 ao herdar a jornada D com marco 07:00. São 11 brutos, 0 trabalhados, 11 fora, 0 de base e 0 HE. O Partido chama a janela sem projeção da base da HE. A `LEI-DO-DIA-NO-COMBOIO-1012-1638` está registrada no commit `2a09f1f57` e a `LEI-DO-C9-NO-COMBOIO-1012-1657`, no `6cac8e3a6`. A janela lê o dia julgado, e a C9 vem do fecho válido acima do teto do dia, como sinal de conferência na Gestão com 0 HE automática. O controle 12x36 B-I28 cobre a cauda que entra no trabalhado e tem base de HE zero. `app/ponto/tests/test_ramo2b_c2_base_da_he.py:423–436`, `app/ponto/motor_calculo_v2.py:1718–1737,2718–2726,3198–3217`, `app/ponto/turnos.py:200–211,363–380`, `app/docs/RELATO.md:20,890`, `app/ponto/tests/test_o280_bateria_da_lei.py:5135–5164`.

## 10/12 18:44 · sessao 9d5818921635 · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: A=20 B=0 C=0 D=31

A sonda permite atribuir a mudança nos 51 pares. Em 20, o depois corrige a pontualidade pela data do turno ou pela pausa aplicada no trabalhado. Nos outros 31, o depois corrige o **previsto líquido**, mas o recorte não traz o trabalhado real e as batidas necessários para confirmar o **desconto final** pela regra. `x_comparar_51.jsonl:1–51`, `app/docs/LEIS.md:79–80,111,117,136`, `app/ponto/motor_calculo_v2.py:1332–1358`.

### Régua aplicada [nao verificado]

- **Tolerância.** O art. 58 § 1º estabelece 5 minutos por marcação e 10 no dia. Para desconto de pontualidade, as duas versões usam a decisão mais benéfica da casa de **10 minutos por marcação**. Passado o limite, conta a ponta inteira. Os campos de tolerância da régua CCT, da praça e de parâmetros do sistema não alimentam esse cálculo. A cláusula 38-d dos vigilantes de Londrina documentada na cópia trata da duração da hora noturna no 12x36. A convenção vigente e eventual cláusula específica de tolerância de cada par estão [nao verificado]. `app/ponto/tests/test_o280_bateria_da_lei.py:3387–3418`, `3a19d37ec/app/ponto/motor_calculo_v2.py:60,2259–2263`, `app/ponto/motor_calculo_v2.py:52–61,2395–2399`, `app/core/configuracao_efeito.py:52–56,79–93`, `app/core/regua_cct.py:72–88,127–139,328–374`.
- **Intervalo e teto.** A pausa declarada sai do previsto. No realizado, a pausa batida segue o registro do dia, e a pré-assinalada elegível sai do par pelo cadastro. O art. 71 distingue o piso do intervalo da indenização pelo período suprimido. A L-093 vem depois do julgamento das pontas e do abono. Limita a soma a `max(0, previsto líquido − trabalhado real)`, incluindo no trabalhado os minutos fora da janela de HE e preservando a proporção entre atraso e antecipação. Um valor final abaixo de 10 minutos pode, portanto, vir de uma ponta bruta acima de 10. `app/escala/models.py:6–21`, `app/docs/LEIS.md:79–80,111`, `app/escala/utils.py:2353–2372`, `app/ponto/motor_calculo_v2.py:1286–1358,2117–2222,3206–3234`.

### 1. A data do marco de entrada mudou — 5 pares A

O main consultava o vínculo e montava a entrada prevista pela **data civil da batida**. Nesses cinco pares, o marco ficava na noite seguinte à entrada efetiva, produzindo zero de atraso bruto. A obra usa o **dia do turno do juiz**, como manda a L-085. A sonda já mostra a diferença antes do teto, e o estágio após abono conserva o bruto posterior. A L-093 reduz os cinco valores. A L-084 exige duas pontas a mais de três horas para rejeitar o horário do turno. `3a19d37ec/app/ponto/motor_calculo_v2.py:2301–2306,2344–2350,2368–2373`, `app/ponto/motor_calculo_v2.py:1045–1060,2322–2338,2437–2443,2481–2487,2507–2509,2577–2597`, `app/docs/LEIS.md:111,116–117`, `x_comparar_51.jsonl:3–4,26,30,49`.

**Exemplo.** Em **col218 21/11**, a entrada prevista mudou de `22/11 21:00` para `21/11 21:00`. O novo marco dá **382,06 min brutos**, limitados a **321,78 min**. A pausa aplicada permaneceu sem delta. Em **col857 28/11**, a pausa também mudou, mas é a data do marco que faz a ponta bruta passar de **0** para **237,51 min**, antes de o teto baixar o valor para **236,72 min**. `x_comparar_51.jsonl:3,30`, `app/ponto/motor_calculo_v2.py:1332–1358,2441–2443,2481–2487`.

| Par | Atraso bruto antes → depois | Atraso final antes → depois | Fonte |
|---|---:|---:|---|
| col218 21/11 | 0 → 382,06 | 0 → **321,78** | `x_comparar_51.jsonl:3` |
| col218 30/11 | 0 → 389,12 | 0 → **328,99** | `x_comparar_51.jsonl:4` |
| col601 22/11 | 0 → 85,43 | 0 → **84,73** | `x_comparar_51.jsonl:26` |
| col857 28/11 | 0 → 237,51 | 0 → **236,72** | `x_comparar_51.jsonl:30` |
| col922 24/11 | 0 → 300,00 | 0 → **237,43** | `x_comparar_51.jsonl:49` |

### 2. A pausa pré-assinalada reduziu o trabalhado — 15 pares A

A sonda registra **60 minutos de pausa aplicada** e **60 minutos a menos de trabalhado** em cada par. O caminho exige vínculo com `intervalo_indenizavel=False`, turno elegível e janela declarada dentro do par. As mudanças de chamadas de marcos nesses registros acompanham a leitura adicional da pausa. O delta de pontualidade aparece na saída da L-093, após mudar o trabalhado. Com o previsto e os demais insumos do teto mantidos, retirar esses 60 minutos do trabalhado aumenta o déficit em até 60 minutos. `x_comparar_51.jsonl:1–2,5–8,27–29,31–32,35–36,50–51`, `app/docs/LEIS.md:79–80,111`, `app/ponto/motor_calculo_v2.py:1332–1358,2117–2222,3201–3205,3671–3675`.

**Col1031 27/11 dava zero pelo teto do main.** A entrada às `19:11:37` contra `19:00` dá **11,62 min** e supera a tolerância de 10 min nas duas versões. O plantão `19:00–07:00` com a pausa `23:00–00:00` dá **660 min previstos**. Antes, os **703,25305 min** de trabalhado já superavam o previsto e o teto era **0**. Depois, ao deduzir a pausa contratual, sobram **643,25305 min** de trabalhado e a diferença para o previsto é **16,74695 min**, suficiente para comportar os **11,62 min** de atraso. A diferença vem do cômputo da pausa no trabalhado. `x_comparar_51.jsonl:1`, `3a19d37ec/app/escala/utils.py:2459–2474`, `3a19d37ec/app/ponto/motor_calculo_v2.py:2259–2263,3068–3096`, `app/ponto/motor_calculo_v2.py:1348–1358,2395–2399,3201–3205`.

| Par | Atraso / antecipação antes → depois, em min | Fonte |
|---|---:|---|
| col1031 27/11 | 0 / 0 → **11,62 / 0** | `x_comparar_51.jsonl:1` |
| col1061 27/11 | 0 / 0 → **12,23 / 0** | `x_comparar_51.jsonl:2` |
| col331 02/12 | 0 / 0 → **18,51 / 14,25** | `x_comparar_51.jsonl:5` |
| col363 30/11 | 0 / 148,33 → **0 / 208,33** | `x_comparar_51.jsonl:6` |
| col416 22/11 | 0 / 0 → **28,92 / 0** | `x_comparar_51.jsonl:7` |
| col416 06/12 | 0 / 0 → **0 / 9,61** | `x_comparar_51.jsonl:8` |
| col788 24/11 | 0 / 0 → **16,82 / 0** | `x_comparar_51.jsonl:27` |
| col788 27/11 | 0 / 0 → **42,91 / 0** | `x_comparar_51.jsonl:28` |
| col788 29/11 | 0 / 0 → **8,61 / 0** | `x_comparar_51.jsonl:29` |
| col860 06/12 | 0 / 0 → **0,07 / 0** | `x_comparar_51.jsonl:31` |
| col860 08/12 | 0 / 0 → **0,59 / 0** | `x_comparar_51.jsonl:32` |
| col868 22/11 | 0 / 0 → **9,22 / 0** | `x_comparar_51.jsonl:35` |
| col868 28/11 | 0 / 0 → **12,33 / 0** | `x_comparar_51.jsonl:36` |
| col952 07/12 | 0 / 292,48 → **0 / 352,48** | `x_comparar_51.jsonl:50` |
| col983 04/12 | 0 / 0 → **0,77 / 0** | `x_comparar_51.jsonl:51` |

### 3. A pausa por duração reduziu apenas o previsto — 31 pares D

São **19 pares com redução de 60 min** e **12 com redução de 70 min**. O main deduzia janelas fixas do previsto e ignorava a pausa por duração. A obra passa a ler a duração declarada do vínculo e do DNA do dia e a deduzi-la quando `intervalo_indenizavel=False`. Por isso, o previsto vai de **480 para 420** em col522 e col865 e de **500 para 430** em col87. A L-032 e o aval sobre pausa por duração confirmam o **previsto do depois**. A redução do previsto baixa o teto da L-093 e explica todos os deltas deste grupo. `x_comparar_51.jsonl:9–25,33–34,37–48`, `3a19d37ec/app/escala/utils.py:2384–2388,2459–2474`, `app/ponto/juiz_batida.py:135–175`, `app/escala/utils.py:2353–2372`, `app/docs/PROMPTS.md:3651`, `app/docs/LEIS.md:80,111`.

**Exemplo.** Em **col865 06/12**, a antecipação cai de **60,85 para 0,85 min** quando o previsto perde 60 min e o trabalhado fica igual na comparação. Para validar **0,85** pela regra, falta confirmar, pelas batidas e seus papéis, o trabalhado real, inclusive fora da janela, e por que a pausa declarada não produziu desconto adicional no realizado. O carimbo `pausa_pre_assinalada=false` informa o caminho da apuração e não distingue, sozinho, pausa já batida de período inelegível. Também faltam as pontas brutas após eventual abono para refazer o rateio independentemente. Por isso, o valor devido fica [nao verificado] nos 31 pares. `x_comparar_51.jsonl:9–25,33–34,37–48`, `app/ponto/motor_calculo_v2.py:1297–1358,2117–2177,3658–3683`.

| Par | Atraso / antecipação observados antes → depois, em min | Fonte |
|---|---:|---|
| col522 21/11 | 0 / 13,23 → 0 / 0 | `x_comparar_51.jsonl:9` |
| col522 22/11 | 0 / 14,93 → 0 / 0 | `x_comparar_51.jsonl:10` |
| col522 23/11 | 0 / 14,90 → 0 / 0 | `x_comparar_51.jsonl:11` |
| col522 24/11 | 0 / 14,92 → 0 / 5,46 | `x_comparar_51.jsonl:12` |
| col522 25/11 | 0 / 14,43 → 0 / 2,84 | `x_comparar_51.jsonl:13` |
| col522 26/11 | 0 / 14,96 → 0 / 0,45 | `x_comparar_51.jsonl:14` |
| col522 28/11 | 0 / 14,85 → 0 / 0 | `x_comparar_51.jsonl:15` |
| col522 29/11 | 0 / 14,92 → 0 / 0 | `x_comparar_51.jsonl:16` |
| col522 30/11 | 0 / 14,94 → 0 / 0,19 | `x_comparar_51.jsonl:17` |
| col522 01/12 | 0 / 14,94 → 0 / 0,57 | `x_comparar_51.jsonl:18` |
| col522 02/12 | 0 / 14,96 → 0 / 0 | `x_comparar_51.jsonl:19` |
| col522 03/12 | 0 / 14,93 → 0 / 0 | `x_comparar_51.jsonl:20` |
| col522 05/12 | 0 / 14,94 → 0 / 0 | `x_comparar_51.jsonl:21` |
| col522 06/12 | 0 / 14,71 → 0 / 0,05 | `x_comparar_51.jsonl:22` |
| col522 07/12 | 0 / 14,62 → 0 / 0 | `x_comparar_51.jsonl:23` |
| col522 08/12 | 0 / 14,92 → 0 / 1,86 | `x_comparar_51.jsonl:24` |
| col522 09/12 | 0 / 14,85 → 0 / 0 | `x_comparar_51.jsonl:25` |
| col865 21/11 | 0 / 10,93 → 0 / 0,63 | `x_comparar_51.jsonl:33` |
| col865 06/12 | 0 / 60,85 → 0 / 0,85 | `x_comparar_51.jsonl:34` |
| col87 21/11 | 0 / 41,19 → 0 / 0 | `x_comparar_51.jsonl:37` |
| col87 23/11 | 0 / 38,04 → 0 / 0 | `x_comparar_51.jsonl:38` |
| col87 24/11 | 0 / 45,72 → 0 / 0 | `x_comparar_51.jsonl:39` |
| col87 26/11 | 0 / 52,70 → 0 / 0 | `x_comparar_51.jsonl:40` |
| col87 28/11 | 0 / 55,80 → 0 / 0 | `x_comparar_51.jsonl:41` |
| col87 30/11 | 0 / 54,91 → 0 / 0 | `x_comparar_51.jsonl:42` |
| col87 01/12 | 0 / 66,09 → 0 / 0 | `x_comparar_51.jsonl:43` |
| col87 02/12 | 34,25 / 179,91 → 23,05 / 121,10 | `x_comparar_51.jsonl:44` |
| col87 04/12 | 0 / 80,10 → 0 / 10,10 | `x_comparar_51.jsonl:45` |
| col87 05/12 | 0 / 109,06 → 0 / 39,06 | `x_comparar_51.jsonl:46` |
| col87 07/12 | 0 / 65,21 → 0 / 0 | `x_comparar_51.jsonl:47` |
| col87 09/12 | 0 / 58,22 → 0 / 0 | `x_comparar_51.jsonl:48` |

## 10/12 18:43 · sessao b53f31f3af27 · ORACULO-E6-43-DEFEITOS · construtor · origem=Code

**Entrega parcial na worktree, sobre `16e92fa706735ccb1841a8c2786e6eebb94c8e5c`.** Três dos dez resultados da triagem passaram. Os sete restantes dependem da cura do A1. [Publicação](core/tests/test_medida_turno_do_par.py:629) · [Censo](escala/tests/test_contract_juiz_escala.py:370) · [Registro por sítio](ponto/tests/test_contract_no_batida_date.py:470) · [Catraca](core/tests/test_medida_turno_do_par.py:495)

A troca pelo pareador que o vigia usa **não foi equivalente**. Na sonda em memória, com os mesmos instantes `08:00, 12:00, 13:00, 17:00`, a autoridade fechou um turno para `ESES` e zero para `EEEE`. O R1 recebe apenas PK e instante e, para essa entrada, devolveu dois pares e 480 minutos. A autoridade usa o papel da ata quando disponível e recorre ao tipo gravado. Mantive o A1 excedente visível na catraca: `pareadores=10`, `A1=7`, `derivacoes_de_dia=55`. Os tetos e `CONTAGENS_REGISTRADAS` seguem congelados. [Vigia](ponto/management/commands/vigiar_motor_autoridade.py:65) · [Autoridade](ponto/turnos.py:1384) · [Entrada do R1](ponto/oraculo_r1_dados.py:155) · [A1 excedente](ponto/oraculo_r1.py:174) · [Tetos e contagens](core/tests/test_medida_turno_do_par.py:130)

- `carregar_periodo` passou a chamar `q_vinculo_cobre_a_data(inicio, fim=final)` e inclui os vínculos que as células nomeiam explicitamente, preservando a leitura da geradora. O selo de independência admite esse símbolo apenas no carregador. O consumidor de produção encontrado é `e6_oraculo`, que usa a projeção antes de ler e comparar o espelho. [Consulta](ponto/oraculo_r1_dados.py:164) · [Geradora](ponto/oraculo_r1_dados.py:32) · [Selo](ponto/tests/test_oraculo_r1_independencia.py:76) · [Consumidor](ponto/management/commands/e6_oraculo.py:318)
- `B2_menos_B1` ganhou as quatro entradas medidas na árvore final. As asserções que mantêm A2 e B2 fora dos contadores foram preservadas. `agora_local.date()` ficou registrado como `P`, com dono `ponto`, pelo uso do dia civil do ato no fallback da duração da pausa. [Retrato](core/tests/test_medida_turno_do_par.py:425) · [Asserções](core/tests/test_medida_turno_do_par.py:632) · [Registro](ponto/tests/test_contract_no_batida_date.py:347)

**Resultados locais, sem banco.** Para a triagem, usei `unittest.TestCase` no lugar de `SimpleTestCase`, conforme o molde em memória do contrato. [Molde](core/tests/test_medida_turno_do_par.py:43)

| Recorte | Resultado |
|---|---|
| Triagem c18 | `Ran 9 tests — FAILED (failures=7)`. Passaram `CLASSIFICAR`, pergunta 2 (`COPIAS=0`) e registro por sítio. As duas catracas, os dois `MORDE` individuais, os dois subcasos de `MORDE_numero_curado` e o selo C8 ficaram vermelhos. [Catracas](core/tests/test_medida_turno_do_par.py:531) · [Subcasos](core/tests/test_medida_turno_do_par.py:920) · [C8](chamados/tests/test_e3_c8c_sem_banco.py:153) |
| `ponto/tests/test_oraculo*` | `Ran 15 tests — OK`. [Bateria](ponto/tests/test_oraculo_r1_bateria.py:41) · [Selo](ponto/tests/test_oraculo_r1_independencia.py:119) |
| Ruff 0.17.4 | `All checks passed!` nos cinco arquivos do diff. [Configuração](ruff.toml:1) |

**RED local da projeção.** O teste ampliado falhou sobre a c18 na asserção do predicado enviado à consulta. Os dois mutantes em memória também falharam nessa asserção: um remove `Q(pk__in=geradoras)` e o outro remove `q_vinculo_cobre_a_data(...)`. A certificação fica com Code e opus. [Regra](ponto/oraculo_r1_dados.py:168) · [Asserção](ponto/tests/test_oraculo_r1_bateria.py:356)

## 10/12 18:38 · sessao 1e8f97340708 · VERMELHO-DE-BASE-0612-2210 · construtor · origem=Code

Congelei o relógio às **16h de São Paulo no dia de cada fixture**. A mudança cobre `ReavaliarFeriadoPerguntaAoJuizTest` e o vizinho `CronLeOJuizNaoALavraTest`, que também cria uma célula de trabalho antes de abrir o chamado. O diff contém somente esses dois arquivos de teste. A comparação da AST com a base confirmou que as fixtures e as asserções foram preservadas. [test_reavaliar_feriado_pelo_juiz.py:24](/home/ronald/wt-codex-vermelho-de-base-0612-2210-183357/app/ponto/tests/test_reavaliar_feriado_pelo_juiz.py:24) · [test_e4_1_cron_le_o_juiz_nao_a_lavra.py:31](/home/ronald/wt-codex-vermelho-de-base-0612-2210-183357/app/ponto/tests/test_e4_1_cron_le_o_juiz_nao_a_lavra.py:31) [nao verificado]

### Reprodução e mutante

O teste Django isolado, o arquivo completo e os vizinhos pararam na importação de `django.core`, todos com **rc 1**. O RED original `'aberto' != 'resolvido'` consta no anexo. A reprodução dessa asserção e o resultado da suíte Django nesta cópia ficam **[nao verificado]**. [app/manage.py:11](/home/ronald/wt-codex-vermelho-de-base-0612-2210-183357/app/manage.py:11) · [app/ponto/tests/test_reavaliar_feriado_pelo_juiz.py:108](/home/ronald/wt-codex-vermelho-de-base-0612-2210-183357/app/ponto/tests/test_reavaliar_feriado_pelo_juiz.py:108) [nao verificado]

A sonda sem banco executou o signal e o corte temporal do código da cópia, com um dublê para registrar a chamada à lavra. A leitura de `_celula_furada()` retornou `None` com ata vazia e `True` com a ata de trabalho e lâmpada apagada fornecida à sonda. A guarda só consulta o feriado quando essa leitura retorna `None`. [app/chamados/signals.py:222](/home/ronald/wt-codex-vermelho-de-base-0612-2210-183357/app/chamados/signals.py:222) · [app/ponto/services/cartorio.py:2247](/home/ronald/wt-codex-vermelho-de-base-0612-2210-183357/app/ponto/services/cartorio.py:2247) · [app/chamados/juizes.py:559](/home/ronald/wt-codex-vermelho-de-base-0612-2210-183357/app/chamados/juizes.py:559) · [app/chamados/models.py:1366](/home/ronald/wt-codex-vermelho-de-base-0612-2210-183357/app/chamados/models.py:1366)

| Sonda nas duas fixtures | Chamada à lavra | rc |
|---|---:|---:|
| Base às 16h59 | 0 | 0 |
| Base às 17h01 | 1 | 1 |
| Relógio externo às 17h01 e instante da fixture às 16h | 0 | 0 |
| Mutante com relógio externo às 17h01 | 1 | 1 |

O **mutante** elimina somente o `@freeze_time(...)` da classe sob prova, deixando o signal ler o relógio externo. A sonda ignorou o decorador em memória e falhou nas duas fixtures pela chamada à lavra. A queda do mutante na asserção Django permanece **[nao verificado]**. [app/ponto/tests/test_reavaliar_feriado_pelo_juiz.py:24] [app/ponto/tests/test_e4_1_cron_le_o_juiz_nao_a_lavra.py:31]

### Censo dos vizinhos

- **Corrigido** `test_e4_1_cron_le_o_juiz_nao_a_lavra` cria célula de trabalho em data fixa e abre `batida_ausente` antes de chamar a mesma reavaliação. [app/ponto/tests/test_e4_1_cron_le_o_juiz_nao_a_lavra.py:51] [app/ponto/tests/test_e4_1_cron_le_o_juiz_nao_a_lavra.py:58] [app/ponto/tests/test_e4_1_cron_le_o_juiz_nao_a_lavra.py:88]
- `test_varredura_feriado_evento` abre o chamado antes de preparar a célula de folga. `test_reavaliar_catalogo_premissa` usa data relativa e prepara `trabalha=False` no caso de fechamento. `test_c5_emissores` usa D−2. `test_furo_feriado_pelo_juiz` passa `agora` ao funil. `test_precedencia_folga_de_calendario_e_do_vinculo` consulta a precedência diretamente. [app/chamados/tests/test_varredura_feriado_evento.py:50] [app/ponto/tests/test_reavaliar_catalogo_premissa.py:40] [app/ponto/tests/test_reavaliar_catalogo_premissa.py:77] [app/chamados/tests/test_c5_emissores.py:46] [app/ponto/tests/test_furo_feriado_pelo_juiz.py:55] [app/ponto/tests/test_precedencia_folga_de_calendario_e_do_vinculo.py:41]
- `test_e2_celula_regenerada_reavalia` e os quatro vizinhos JV1 já usam `@freeze_time`. [app/chamados/tests/test_e2_celula_regenerada_reavalia.py:39] [app/chamados/tests/test_jv1_feriado_vira_vigia.py:38] [app/chamados/tests/test_jv1_volta2_lugar_e_ciclo.py:124] [app/chamados/tests/test_jv1_volta3_municipio_e_quem_chegou.py:21] [app/chamados/tests/test_jv1_volta4_posto_do_dia.py:63]

### Comandos na cópia

As quatro invocações Django abaixo retornaram **rc 1** no mesmo import. `git diff --check` retornou **rc 0**. Três testes estruturais dos vizinhos rodaram com `unittest`, sem Django, com **rc 0**. [app/manage.py:11] [app/ponto/tests/test_e4_1_cron_le_o_juiz_nao_a_lavra.py:150] [app/chamados/tests/test_c5_emissores.py:27] [nao verificado]

```bash
alvo=ponto.tests.test_reavaliar_feriado_pelo_juiz
caso="$alvo.ReavaliarFeriadoPerguntaAoJuizTest.test_MORDE_celula_que_nao_leu_o_feriado_nao_decide"
PYTHONDONTWRITEBYTECODE=1 CONGELAR_EM='2026-12-10 16:59:00-03:00' python3 manage.py test "$caso" --settings=config.settings.ci --noinput
PYTHONDONTWRITEBYTECODE=1 CONGELAR_EM='2026-12-10 17:01:00-03:00' python3 manage.py test "$caso" --settings=config.settings.ci --noinput
PYTHONDONTWRITEBYTECODE=1 CONGELAR_EM='2026-12-10 17:01:00-03:00' python3 manage.py test "$alvo" --settings=config.settings.ci --noinput
PYTHONDONTWRITEBYTECODE=1 python3 manage.py test \
  ponto.tests.test_e4_1_cron_le_o_juiz_nao_a_lavra \
  ponto.tests.test_reavaliar_catalogo_premissa \
  ponto.tests.test_furo_feriado_pelo_juiz \
  ponto.tests.test_precedencia_folga_de_calendario_e_do_vinculo \
  chamados.tests.test_varredura_feriado_evento \
  chamados.tests.test_e2_celula_regenerada_reavalia \
  chamados.tests.test_c5_emissores \
  chamados.tests.test_jv1_feriado_vira_vigia \
  chamados.tests.test_jv1_volta2_lugar_e_ciclo \
  chamados.tests.test_jv1_volta3_municipio_e_quem_chegou \
  chamados.tests.test_jv1_volta4_posto_do_dia \
  --settings=config.settings.ci --noinput
git diff --check
```

### Mensagem de commit proposta [nao verificado]

```text
Fixa o relógio das fixtures de reavaliação de feriado e folga

LEI-AKITA: origem=app/ponto/tests/test_reavaliar_feriado_pelo_juiz.py:24, testemunha=app/ponto/tests/test_reavaliar_feriado_pelo_juiz.py:108, RED=anexo registra aberto != resolvido; sonda da lavra rc 0 às 16h59 e rc 1 às 17h01; RED Django [nao verificado], quem-mais-le=E4-1 corrigido; catálogo de premissa + furo pelo juiz + precedência de folga + evento de feriado + E2 + C5 + JV1 voltas 1–4 revistos, juizes novos=0, padrao=n/a (instrumento)
OBRA: VERMELHO-DE-BASE-0612-2210
```

## 10/12 18:36 · sessao 215a3c96177c · ORACULO-E6-43-DEFEITOS · leitura · origem=Code

RESUMO: a=10 b=1 c=0.

| Teste | Classe | Prova arquivo:linha | [nao verificado]
|---|---|---|
| `test_a_classificar_publicado_sem_entrar_como_criterio_amplo` | (a) EFEITO-DA-OBRA | O censo da obra acrescenta quatro entradas a `B2_menos_B1`: `_janelas_pausa`, `_atribuir_dias`, `_examinar` e `carregar_periodo`. A lista congelada é a do main. `app/ponto/oraculo_r1.py:61`, `app/ponto/oraculo_r1.py:81`, `app/ponto/oraculo_r1.py:224`, `app/ponto/oraculo_r1_dados.py:151`, `app/core/tests/test_medida_turno_do_par.py:626` |
| `test_CATRACA_linhas_reais_congeladas_exigem_registro_no_mesmo_commit` | (a) EFEITO-DA-OBRA | O único delta no mapa por função e critério é uma ocorrência nova de `_pares_e_pausas/A1`. `_pares_marcados/A1` continua com uma ocorrência. `app/ponto/oraculo_r1.py:174`, `app/ponto/turnos.py:795`, `app/core/tests/test_medida_turno_do_par.py:253`, `app/core/tests/test_medida_turno_do_par.py:543` |
| `test_CATRACA_numeros_exatos_e_registro_no_mesmo_commit` | (a) EFEITO-DA-OBRA | O `range` com passo 2 de `_pares_e_pausas` acrescenta um A1. Main → obra: A1 `6→7`, `pareadores` `9→10`, `derivacoes_de_dia` `55→55`. A primeira asserção barra `10 > 9`. `app/ponto/oraculo_r1.py:174`, `app/core/medida_turno_do_par.py:185`, `app/core/medida_turno_do_par.py:425`, `app/core/tests/test_medida_turno_do_par.py:130`, `app/core/tests/test_medida_turno_do_par.py:492` |
| `test_MORDE_candidato_amplo_novo_e_publicado_sem_travar_a_catraca` | (a) EFEITO-DA-OBRA | O mutante acrescenta candidatos amplos sobre a árvore real. O A1 da obra faz `_catraca(mutant)` falhar com `10 > 9` antes das asserções de publicação. `app/core/tests/test_medida_turno_do_par.py:504`, `app/core/tests/test_medida_turno_do_par.py:777`, `app/core/medida_turno_do_par.py:435`, `app/ponto/oraculo_r1.py:174` |
| `test_MORDE_celula_que_nao_leu_o_feriado_nao_decide` | (b) VERMELHO-DE-BASE | No main `3a19d37ec`, a fixture fixa 10/12/2026, cria célula `trabalha=True` com marcos 08h–17h, sem batidas, e abre o chamado. O `post_save` chama o cartório com relógio real. Passado o turno, a grade lê a célula como trabalho e o cartório pode gravar a ata com lâmpadas apagadas. A reavaliação identifica o feriado, mas a porta de fechamento lê `_celula_furada=True` antes de recorrer a `espurios` e conserva `aberto`. O instante efetivo da rodada é [nao verificado]. `app/ponto/tests/test_reavaliar_feriado_pelo_juiz.py:42`, `app/ponto/tests/test_reavaliar_feriado_pelo_juiz.py:94`, `app/chamados/signals.py:230`, `app/ponto/services/cartorio.py:2230`, `app/ponto/services/cartorio.py:2247`, `app/escala/models.py:1105`, `app/escala/utils.py:1739`, `app/ponto/services/cartorio.py:1431`, `app/chamados/services/feriado_reavaliar.py:37`, `app/chamados/services/feriado_reavaliar.py:52`, `app/chamados/juizes.py:574`, `app/chamados/models.py:1366`, `app/chamados/models.py:805`, `app/chamados/models.py:838` |
| `test_MORDE_chamada_morta_no_juiz_exige_registro_da_composicao` | (a) EFEITO-DA-OBRA | `_catraca(mutant)` encontra `10 > 9` antes da asserção que cobra o registro da composição do mutante. O censo da obra sem mutação mantém a composição do main. `app/ponto/oraculo_r1.py:174`, `app/core/tests/test_medida_turno_do_par.py:501`, `app/core/tests/test_medida_turno_do_par.py:634`, `app/core/medida_turno_do_par.py:442` |
| `test_MORDE_numero_curado_pede_registro_no_mesmo_commit` (`derivacoes_de_dia`) | (a) EFEITO-DA-OBRA | O mutante baixa `55→54`, mas `_catraca` verifica `pareadores` primeiro. O `10 > 9` produz `SUBIU` antes da mensagem `MESMO commit` esperada pelo subteste. `app/ponto/oraculo_r1.py:174`, `app/core/tests/test_medida_turno_do_par.py:130`, `app/core/tests/test_medida_turno_do_par.py:489`, `app/core/tests/test_medida_turno_do_par.py:916` |
| `test_MORDE_numero_curado_pede_registro_no_mesmo_commit` (`pareadores`) | (a) EFEITO-DA-OBRA | O mutante baixa `10→9` e coincide com o registro. Na base, a mesma mutação baixa `9→8` e dispara `DESCEU`, com a mensagem `MESMO commit`. `app/ponto/oraculo_r1.py:174`, `app/core/tests/test_medida_turno_do_par.py:130`, `app/core/tests/test_medida_turno_do_par.py:494`, `app/core/tests/test_medida_turno_do_par.py:916` |
| `test_o_censo_e_a_lista_congelada_nos_dois_sentidos` | (a) EFEITO-DA-OBRA | `carregar_periodo` acrescenta à consulta ORM as duas bordas da vigência. O censo encontra exatamente essa função a mais na obra. No main, as duas diferenças de conjuntos são vazias. `app/ponto/oraculo_r1_dados.py:162`, `app/core/censo_pergunta2.py:74`, `app/escala/tests/test_contract_juiz_escala.py:370` |
| `test_registro_por_sitio` | (a) EFEITO-DA-OBRA | A obra acrescenta o sítio `carregar_periodo [1] agora_local.date()`. O detector reconhece `agora_local` explicitamente. Há um sítio novo e zero obsoletos, ante zero nos dois sentidos no main. `app/ponto/oraculo_r1_dados.py:150`, `app/ponto/tests/test_contract_no_batida_date.py:52`, `app/ponto/tests/test_contract_no_batida_date.py:467` |
| `test_selo_turno_sem_derivacao_nova` | (a) EFEITO-DA-OBRA | O selo mede a árvore real e chama a mesma `_catraca`. O teste isolado passa no main e falha na obra com `pareadores` `10 > 9`, antes da asserção específica de C8. `app/chamados/tests/test_e3_c8c_sem_banco.py:153`, `app/core/tests/test_medida_turno_do_par.py:492`, `app/ponto/oraculo_r1.py:174` |

**Curas no mesmo commit** [nao verificado]

1. **Publicação `CLASSIFICAR`.** Após a cura de código, regenere o retrato exato. Se os quatro sítios permanecerem, inclua-os em `B2_menos_B1`. Preserve as asserções que mantêm A2 e B2 fora dos contadores. `app/core/tests/test_medida_turno_do_par.py:318`, `app/core/tests/test_medida_turno_do_par.py:625`
2. **Catraca de ocorrências.** Depois de curar o A1 excedente, registre em `CONTAGENS_REGISTRADAS` o mapa exato da árvore final. Se houver troca de identidade, retire o sítio curado e registre a ocorrência do substituto. Preserve a igualdade dos mapas. `app/core/tests/test_medida_turno_do_par.py:253`, `app/core/tests/test_medida_turno_do_par.py:543`
3. **Catraca numérica.** Elimine uma derivação A1 efetiva para manter `pareadores=9` e `A1=6`. Para preservar o pareamento independente do R1, um candidato à migração é o pareamento de pausas do vigia, que já recebe turnos da autoridade. A equivalência dessa migração é [nao verificado]. Registre a troca em `REGISTRO` e `CONTAGENS_REGISTRADAS`. `app/core/tests/test_medida_turno_do_par.py:130`, `app/core/tests/test_medida_turno_do_par.py:187`, `app/core/tests/test_medida_turno_do_par.py:253`, `app/ponto/management/commands/vigiar_motor_autoridade.py:65`, `app/ponto/management/commands/vigiar_motor_autoridade.py:85`, `app/ponto/tests/test_oraculo_r1_independencia.py:11`
4. **Mutante de candidato amplo.** Aplique a cura do A1 na árvore real. Preserve as asserções que exigem a publicação de `novo.py::civil` e `novo.py::adaptador` nas listas amplas. `app/ponto/oraculo_r1.py:174`, `app/core/tests/test_medida_turno_do_par.py:777`
5. **Mutante da chamada morta.** Aplique a cura do A1 na árvore real. Preserve a exigência de que a chamada morta altere a composição e faça `_composicao` pedir registro. `app/ponto/oraculo_r1.py:174`, `app/core/tests/test_medida_turno_do_par.py:634`
6. **Mutante de baixa em `derivacoes_de_dia`.** Restabeleça primeiro `pareadores=9` por cura de código. Assim a baixa sintética `55→54` chega à asserção `DESCEU` do próprio contador. `app/core/tests/test_medida_turno_do_par.py:130`, `app/core/tests/test_medida_turno_do_par.py:489`, `app/core/tests/test_medida_turno_do_par.py:916`
7. **Mutante de baixa em `pareadores`.** Restabeleça a medição real em `9`. Preserve a mutação de uma unidade, que deve produzir `8` e exigir registro. `app/core/tests/test_medida_turno_do_par.py:130`, `app/core/tests/test_medida_turno_do_par.py:494`, `app/core/tests/test_medida_turno_do_par.py:916`
8. **Censo da pergunta 2.** Use a porta de vigência `q_vinculo_cobre_a_data(inicio, fim=final)` se o desenho preservar a fronteira de dados crus. Se a consulta independente ficar, declare `ponto/oraculo_r1_dados.py::carregar_periodo` com o motivo explícito da projeção no censo. Preserve a comparação nos dois sentidos e `COPIAS=0`. `app/escala/alimentacao.py:227`, `app/ponto/tests/test_oraculo_r1_independencia.py:11`, `app/core/censo_pergunta2.py:34`, `app/escala/tests/test_contract_juiz_escala.py:370`
9. **Registro por sítio.** Registre a chave exata `ponto/oraculo_r1_dados.py | carregar_periodo | 1 | agora_local.date()` como `P`, com dono e motivo. Ela projeta o dia civil do relógio do ato para decidir o fallback de duração do cadastro. `app/ponto/oraculo_r1_dados.py:104`, `app/ponto/oraculo_r1_dados.py:151`, `app/ponto/oraculo_r1_dados.py:205`, `app/ponto/tests/test_contract_no_batida_date.py:144`, `app/ponto/tests/test_contract_no_batida_date.py:427`
10. **Selo C8.** Aplique a cura comum do A1 e rode o selo com o censo da árvore final. Preserve a chamada a `_catraca` e a asserção sobre `CargaDaVida.__init__`. `app/ponto/oraculo_r1.py:174`, `app/chamados/tests/test_e3_c8c_sem_banco.py:153`

## 10/12 18:35 · sessao f0e2f8220a8f · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

Entreguei [bin/intervalo_c37_insumos.py](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-173509/bin/intervalo_c37_insumos.py:1). A sessão precisa instalar o arquivo como `logs/sombra/intervalo_c37_insumos.py`, onde `sombra.sh --rodar` o procura. A entrega ficou em `bin/` porque `logs/` é ignorado pelo Git. [.gitignore:53](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-173509/.gitignore:53) · [bin/sombra.sh:615](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-173509/bin/sombra.sh:615)

A sonda exige 51 pares distintos e emite uma linha `INSUMOS_JSON` com um registro por `colNNN` × dia. Registra o vínculo e o DNA do dia e da véspera, as batidas locais com segundos e o papel dado pelo juiz, e os valores por período antes e depois de cada passagem pelo L-093. A captura exige o banco `sombra` e usa transação somente leitura com rollback. [Cadastro](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-173509/bin/intervalo_c37_insumos.py:65) · [Batidas](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-173509/bin/intervalo_c37_insumos.py:96) · [Teto](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-173509/bin/intervalo_c37_insumos.py:213) · [Captura](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-173509/bin/intervalo_c37_insumos.py:408)

**Funções reais espiadas**

- A apuração passa por `apurar_por_fatia`. As consultas de marcos passam por `EscalaColaborador.marcos_do_dia` e `TipoEscala.marcos_do_dia`. O ponto de chamada em `_julgar_pontualidade` liga a consulta ao período, e `aplicar_tolerancia` registra os marcos efetivamente comparados. [fechamento.py:167](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-173509/app/ponto/services/fechamento.py:167) · [escala/models.py:1109](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-173509/app/escala/models.py:1109) · [escala/models.py:326](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-173509/app/escala/models.py:326) · [motor_calculo_v2.py:2401](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-173509/app/ponto/motor_calculo_v2.py:2401) · [motor_calculo_v2.py:2340](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-173509/app/ponto/motor_calculo_v2.py:2340)
- `_aplicar_teto_pontualidade`, `_previsto_do_dia` e `_minutos_da_ponta_cobertos` mostram as pontas na entrada, após o abono parcial e na saída do teto. `por_dia_da_grade` e `creditos_por_dia` registram o abono da grade e o crédito parcial sem ponta. [motor_calculo_v2.py:1163](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-173509/app/ponto/motor_calculo_v2.py:1163) · [motor_calculo_v2.py:1389](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-173509/app/ponto/motor_calculo_v2.py:1389) · [motor_calculo_v2.py:485](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-173509/app/ponto/motor_calculo_v2.py:485) · [dia_pago.py:399](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-173509/app/ponto/services/dia_pago.py:399) · [credito_parcial.py:35](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-173509/app/ponto/services/credito_parcial.py:35)
- `_papel_da_ata` é espiada durante a chamada a `dia_do_turno_da_batida`, sobre as marcas retornadas por `batidas_apuraveis`. [turnos.py:899](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-173509/app/ponto/turnos.py:899) · [turnos.py:3103](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-173509/app/ponto/turnos.py:3103) · [turnos.py:3025](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-173509/app/ponto/turnos.py:3025)

**Provas locais.** O `py_compile` terminou com `rc 0`, com o bytecode retido em memória. O `--comparar` sobre dois JSONs manuais reportou só os campos alterados de dois pares e omitiu o par igual. O teste sintético com o método L-093 da cópia observou `30/25 → 20/25 → 6,67/8,33` minutos. RED e mutante são n/a para este instrumento. A execução dos 51 pares na sombra segue **[nao verificado]**. [Comparador](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-173509/bin/intervalo_c37_insumos.py:459) · [Espião do teto](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-173509/bin/intervalo_c37_insumos.py:213) [nao verificado]

## 10/12 18:33 · sessao d447f628bd0c · ATELA-PERGUNTA-PROPRIA-SEM-PAR · leitura · origem=Code

RESUMO: a=0 b=1 c=0.

| teste | classe | prova arquivo:linha | [nao verificado]
|---|---|---|
| `ReavaliarFeriadoPerguntaAoJuizTest.test_MORDE_celula_que_nao_leu_o_feriado_nao_decide` | **(b) VERMELHO-DE-BASE** | O anexo mostra `'aberto' != 'resolvido'` na asserção de `app/ponto/tests/test_reavaliar_feriado_pelo_juiz.py:105`. No main `3a19d37ec`, o mesmo teste fixa 10/12/2026, cria a célula com `trabalha=True` e abre o chamado sem congelar o relógio (`app/ponto/tests/test_reavaliar_feriado_pelo_juiz.py:35-44,68-79,94-105`). Ao criar o chamado, o signal chama o cartório. A partir das 17h do dia do teste, ou em data posterior, o relógio real permite a lavra (`app/chamados/signals.py:195-230`, `app/ponto/services/cartorio.py:2225-2262`). A grade usa `cel.trabalha` e o cartório grava a ata de trabalho com lâmpadas apagadas (`app/escala/models.py:1105-1107`, `app/escala/utils.py:1732-1741,1945-1949`, `app/ponto/services/cartorio.py:709-744,759-767,1431-1459`). A reavaliação seleciona o feriado, mas `_celula_furada()` devolve `True` pela ata. A guarda recusa o fechamento antes que `premissa_regularizada()` consulte o feriado, e o chamado fica `aberto` também no main (`app/chamados/services/feriado_reavaliar.py:30-40,44-53`, `app/chamados/juizes.py:571-575`, `app/chamados/models.py:805-838,1366-1373`). |

A falha no main foi demonstrada por leitura do código. O horário efetivo da suíte anexada e a reprodução executada no main ficam [nao verificado]. [nao verificado]

## 10/12 18:31 · sessao acaf138574a0 · PAR-PELO-TURNO · leitura · origem=Code

VEREDITO: NASCEU-NA-PAR

No main `3a19d37ec`, o par **07:32–07:43 dá 11 min trabalhados, 0 fora e 0 HE**. No caso do aval, 07:00 é o marco de **saída** do Partido 19:00–07:00. O juiz põe o par em D+1, sem marco disponível para o recorte. [app/ponto/tests/test_ramo2b_c2_base_da_he.py:61](app/ponto/tests/test_ramo2b_c2_base_da_he.py:61) [app/ponto/tests/test_ramo2b_c2_base_da_he.py:424](app/ponto/tests/test_ramo2b_c2_base_da_he.py:424)

O recorte equivalente no main está em `_saida_efetiva`, no `return marco, fora, marco`, e em `_janela_do_par`, que repassa os minutos ao Partido. Essa conta já dava **43** se recebesse o marco de saída da véspera, pois media `07:43 − 07:00`. [app/ponto/motor_calculo_v2.py:1948](app/ponto/motor_calculo_v2.py:1948) [app/ponto/motor_calculo_v2.py:1965](app/ponto/motor_calculo_v2.py:1965) [app/ponto/motor_calculo_v2.py:3198](app/ponto/motor_calculo_v2.py:3198) [app/ponto/janela_he.py:192](app/ponto/janela_he.py:192)

A PAR c23 (`2a09f1f57`) passou a gravar o **dia herdado da véspera** em `_dia_turno_juiz_calc[entrada_local]` antes de calcular o par. Isso fez a janela aplicar o marco de 07:00 a esse par. O teste da PAR registrou **43 fora em 11 brutos**. [motor_calculo_v2.py da PAR:2671](/home/ronald/wt-codex-par-pelo-turno-104635/app/ponto/motor_calculo_v2.py:2671) [motor_calculo_v2.py da PAR:2720](/home/ronald/wt-codex-par-pelo-turno-104635/app/ponto/motor_calculo_v2.py:2720) [falhas.md:59](/home/ronald/saas-hasner/logs/PAR-PELO-TURNO/inteira_c24/falhas.md:59)

Sonda sem banco com `PYTHONPATH=app python3 -B -`, usando as seis batidas do teste, o juiz real e `calcular_periodo`. Saída do main `total=11 trabalhado=11 fora=0 HE=0`. Ao publicar em memória o dia herdado, a saída foi `total=11 trabalhado=0 fora=43 HE=0`. [app/ponto/tests/test_ramo2b_c2_base_da_he.py:110](app/ponto/tests/test_ramo2b_c2_base_da_he.py:110) [app/ponto/motor_calculo_v2.py:987](app/ponto/motor_calculo_v2.py:987) [app/ponto/motor_calculo_v2.py:3189](app/ponto/motor_calculo_v2.py:3189)

## 10/12 18:27 · sessao 2b92e0435c8e · PAR-PELO-TURNO · construtor · origem=Code

Entreguei a c26 em [app/r.md](/home/ronald/wt-codex-par-pelo-turno-104635/app/r.md:1), com os contraexemplos, os RCs e a mensagem de commit proposta. [nao verificado]

No Partido 19–07, o par 07:32–07:43 agora fecha em **11 minutos brutos = 0 trabalhados + 11 fora + 0 de pausa**, com base e HE zeradas. As alterações do motor ficaram nas linhas autorizadas, e a linha 3388 foi conferida byte a byte. [app/r.md:1] [app/r.md:7]

Na sonda mensal em memória, o controle deu `rc=0` com a cura. A base e o mutante que restaura `return marco, fora, marco` deram `rc=1` em `_l093`, com `43 != 11`. [app/r.md:23] [app/r.md:27]

Ruff 0.17.4 deu `rc=0`. O comando Django dos oito módulos deu `rc=1` antes da coleta por falta de `django.core.management`. A suíte completa, o Ruff fixado e a certificação pelo Code e pelo opus estão [nao verificado]. [app/r.md:33] [app/r.md:46] [nao verificado]

## 10/12 18:22 · sessao cf9ab74320b9 · EC141-JORNADA-42H-1012-1110 · leitura · origem=Code

RESUMO: bloqueia 3 | proximo: levar PA9, PA10 e PA15 à decisão e medir a frota | onde: app/docs/RELATO.md:21

# Dossiê v3 · EC141-JORNADA-42H-1012-1110

**PA9, PA10 e PA15 são os únicos bloqueios de decisão.** A construção fica condicionada ao pouso de PAR+INTERVALO e a competência exportada fica fora de intervenção. O pouso efetivo está [nao verificado]. Esta é a versão em texto do `r.md`. `x_aval.md:1` · `app/docs/PROMPTS.md:3650–3652`

**PA2, PA3, PA7, PA8 e PA12 estão com universo a medir.** O dado fornecido traz os cenários e as memórias, sem contagem de frota [nao verificado]. Após a medição, **0 = registrado sem vez** e **N > 0 = aplica-se a regra decidida aos casos abrangidos**. As decisões de PA1, PA4 e PA5 fixam o critério e usam o cadastro dos RED abaixo. O instrumento e a grade de vínculos reais da Juliani estão [nao verificado]. `x_aval.md:1` · `app/docs/LEIS.md:64,136` · `app/core/regua_cct.py:231–275,328–380`

**Fontes.** `03` é o encaminhamento Häsner WK. `04` é o adendo Häsner WK. As páginas citadas são as dos pareceres indicadas nesses anexos. Os RED são casos sintéticos pela regra. A execução no Django da Juliani está [nao verificado]. `app/docs/PROMPTS.md:3652` · `app/docs/LEIS.md:136,154`

## PA1–PA8

### PA1 · Piso especial em vínculo parcial

**DECIDIDO PELA LEI aval item 4 + 04 C2 §4 pp. 3–4 + L-006/L-021: B quando a projeção regular comprovada cabe no teto mensal, A quando o piso condicionado não se sustenta | contestavel** `x_aval.md:1` · `app/docs/LEIS.md:64,72` · `app/escala/alimentacao.py:240–298` · `app/escala/utils.py:2384–2440`

**Por quê e RED.** Instrumento aplicável confirma 12×36 diurna válida. A grade vigente, com marcos e pausas, confirma **15 plantões de 12 h** na projeção de 30 dias e **oito plantões batidos de 12 h líquidas** nos 15 dias de vínculo. `15×12 = 180 h = 42×30/7`. O piso condicionado cobre as `8×12 = 96 h`, com **0 HE mensal**. A memória divergente de C2 fica registrada. Sem a condição comprovada, `96−42×15/7 = 6 h` de HE mensal. Na fase de 40 h, a projeção de 180 h supera o teto completo e o proporcional dá `96−40×15/7 = 10h17min08,571s`. `x_aval.md:1` · `04 C2 §4 pp. 3–4` · `app/core/regua_cct.py:231–275,328–380` · `app/escala/utils.py:2384–2440` · `app/ponto/services/fechamento.py:1288–1294`

### PA2 · Segundo repouso em contrato público

**DECIDIDO PELA LEI 04 C8 §10 pp. 9–10: A, segundo repouso desde 16/12 mesmo com a transição contratual da carga semanal | contestavel** `x_aval.md:1` · `app/colaboradores/models.py:219–231` · `app/ponto/motor_calculo_v2.py:2875–2915`

**Regra no código.** No vínculo alocado a posto público com marco de redução documentado, manter a vigência contratual do teto semanal e exigir dois repousos desde 16/12. `04 C8 §10 pp. 9–10` · `app/escala/alimentacao.py:240–298` · `app/ponto/motor_calculo_v2.py:2875–2915`

**RED.** Contrato comprovadamente a 44 h até o marco de 14/04/2027. Em 21–27/12, seis dias batidos `E08 S12 E13 S16:20` e um repouso fruído. São **44 h trabalhadas**, teto de **44 h** e `2−1 = 1` **repouso faltante**. **Universo a medir** [nao verificado]. `04 C8 §10 pp. 9–10` · `app/ponto/motor_calculo_v2.py:2875–2915`

### PA3 · Mesmo vínculo em dois postos no mesmo dia

**DECIDIDO PELA LEI 04 C8 §10 pp. 9–10: A, somar o trabalho do vínculo e aplicar o menor limite diário comprovado | contestavel** `x_aval.md:1` · `03 Q13 §2, parecer p. 9` · `app/escala/alimentacao.py:240–298` · `app/ponto/services/fechamento.py:413–435,935–952`

**Regra no código.** Para dois trechos documentados no mesmo vínculo e dia, carregar o limite válido de cada posto na entrada da apuração e comparar a soma das horas com o menor deles. `04 C8 §10 pp. 9–10` · `app/ponto/models.py:84–103` · `app/ponto/services/fechamento.py:413–435,935–952`

**RED.** Posto A com limite de 528 min, `E08 S12:18`. Posto B com limite de 504 min, `E13:18 S17:36`. Com os dois trechos admitidos, `258+258 = 516 min` e `516−504 = 12 min` de HE diária. **Universo a medir** [nao verificado]. `04 C8 §10 pp. 9–10` · `app/ponto/models.py:84–103` · `app/ponto/services/fechamento.py:935–952`

### PA4 · Atribuição do excedente às horas concretas

**DECIDIDO PELA LEI aval item 4 + L-006 + 04 C1/C5/C7: aplicar a cláusula vigente por matéria e usar A, última faixa elegível, quando o instrumento silencia sobre a atribuição | contestavel** `x_aval.md:1` · `app/docs/LEIS.md:64,115,136` · `app/core/regua_cct.py:231–275,328–380` · `app/ponto/motor_calculo_v2.py:3466–3476`

**Por quê e RED.** O cadastro identifica a aplicação convencional e as batidas identificam a faixa trabalhada. A atribuição à última faixa elegível é a decisão técnica subsidiária, coerente com a atribuição ao último período no ramo semanal da cópia. No RED, há **60 min semanais residuais** e duas pontas admitidas de **60 min apurados** cada. A ponta diurna é a 50% e a última, noturna, é a 75% pelo instrumento do caso. Resultado **60 min de HE a 75%**, uma vez, mais o adicional noturno próprio. Se ambos os percentuais incidem na mesma hora e o instrumento silencia, `max(50,75) = 75%` para aquela hora. A cláusula concreta e a rubrica de 75% no Domínio estão [nao verificado]. `04 C1 §3, C5 §7 p. 7, C7 §9 pp. 8–9` · `app/ponto/motor_calculo_v2.py:3466–3476,3708–3715` · `app/folha/export.py:441–475`

**RED de repouso.** Repouso trabalhado sem compensação, `E08 S12 E13 S17`. Os **60 min** de HE diária do controle estão dentro dos **480 min** já classificados em dobro pelo mesmo fato. Resultado **480 min em dobro e 0 min de HE repetida**. Uma HE autônoma fora dessa faixa conserva seu fundamento. `04 C5 §7 p. 7 e C7 §9 pp. 8–9` · `app/docs/LEIS.md:118` · `app/folha/export.py:453–461`

### PA5 · Referência do banco na semana mista

**DECIDIDO PELA LEI aval item 4 + L-006 + 04 C1/C7: B quando o instrumento válida a carga da grade como referência de compensação, A quando determina o teto legal proporcional | contestavel** `x_aval.md:1` · `app/docs/LEIS.md:64,136` · `app/core/regua_cct.py:231–275,328–380` · `app/ponto/motor_calculo_v2.py:3717–3749`

**Por quê e RED.** O teto de C1 decide a HE semanal. O instrumento do banco define a referência do saldo. No RED de B, a grade válida e pactuada é `2×528+3×504 = 2.568 min`. Segunda e terça têm chegada batida 9 min após o marco, e os demais marcos são cumpridos. Após tolerância, são **2.550 min**, **0 min de HE paga** e `2.550−2.568 = −18 min` de saldo. Se a cláusula estabelece a referência de C1, `2.550−2.554 2/7 = −4min17,143s`. Um débito depende de título válido e referência demonstrada. `compensacao_autorizada` e `compensacao_janela` são campos de cadastro marcados sem efeito no cálculo da cópia. Referência contratual real [nao verificado]. `03 Q10/T3 §2` · `04 C1 §3 pp. 2–3 e C7 §9 pp. 8–9` · `app/core/models.py:65–69` · `app/core/regua_cct.py:72–79` · `app/ponto/motor_calculo_v2.py:3717–3749`

### PA6 · Prorrogação da 12×36 e pós-05h

**DECIDIDO PELA LEI 04 C3 §5 pp. 4–5: A, preservar a 12×36 válida, classificar a prorrogação real como HE diária e usar a semana como alerta | contestavel** `x_aval.md:1` · `app/ponto/motor_calculo_v2.py:3093–3167`

**Regra no código.** Comparar a duração computada ao previsto do plantão, manter cenário de descaracterização informativo e contar o pós-05h em relógio no piso da 12×36, ressalvada norma aplicável. `04 C3 §5 pp. 4–5` · `app/docs/LEIS.md:83–84` · `app/core/regua_cct.py:153–168,467–479` · `app/ponto/motor_calculo_v2.py:3141–3167`

**RED.** Quatro plantões diurnos com **12, 12, 12 e 13 h líquidas batidas**, última hora autorizada e residual mensal zero. `49−48 = 1 h` de HE diária e **0 HE semanal autônoma**. No controle noturno com `S07`, o trecho 05h–07h soma **120 min computados e 0 min sujeitos a adicional nesse trecho** pelo piso. Se a norma válida estende redução e adicional, são `120×8/7 = 137min08,571s` computados e **120 min de relógio sujeitos a adicional**. `03 Q2 §2, parecer pp. 4–5` · `04 C3 §5 pp. 4–5` · `app/core/regua_cct.py:153–168` · `app/ponto/motor_calculo_v2.py:3093–3167`

### PA7 · Banco na 12×36

**DECIDIDO PELA LEI 04 C7 §9 pp. 8–9: A, compensar só o excedente estrutural por folga adicional expressamente autorizada e pagar a prorrogação real | contestavel** `x_aval.md:1` · `app/ponto/motor_calculo_v2.py:3141–3167,3717–3749`

**Regra no código.** Destinar o residual mensal estrutural da 12×36 a folga adicional somente com cláusula expressa e prazo. Encaminhar prorrogação real, saldo vencido ou saldo de rescisão ao pagamento cabível. `04 C7 §9 pp. 8–9` · `app/ponto/models.py:342,471` · `app/ponto/motor_calculo_v2.py:3141–3167,3717–3749`

**RED.** 12×36 com autorização coletiva expressa. O mês tem **4 h estruturais residuais** e dois finais de plantão batidos uma hora além do marco, já admitidos como **2 h de prorrogação real**. São **4 h a compensar por folga adicional e 2 h a pagar**. Vencidas as 4 h sem fruição, **6 h a pagar no total**. Sem cláusula expressa, **6 h a pagar e 0 h a compensar**. **Universo a medir** [nao verificado]. `04 C7 §9 pp. 8–9` · `app/docs/LEIS.md:115` · `app/ponto/motor_calculo_v2.py:3141–3167`

### PA8 · Tolerância coletiva

**DECIDIDO PELA LEI RESPOSTAS-COERENCIA-1.4 + 04 C4 §6 pp. 5–6: B, 5 min por marcação e 10 min absolutos no dia | contestavel** `app/docs/CORTES.md:529` · `app/core/regua_cct.py:39–46,72–79` · `app/ponto/motor_calculo_v2.py:2204–2263`

**RED.** Marcos `E08 S12 E13 S17`, cadastro convencional hipotético de 7/14 e batidas `E07:54 S12 E13 S17:06`. Pontas de trabalho efetivo e admitido. `6>5` e `6+6>10` levam **12 min integrais** à apuração de HE. O censo mede a **declaração convencional selecionada** acima de 5/10. Na cópia, esses parâmetros ficam fora dos campos injetados no motor. **Universo a medir** [nao verificado]. `04 C4 §6 pp. 5–6` · `app/docs/CORTES.md:529` · `app/docs/LEIS.md:115` · `app/core/models.py:59–62` · `app/core/regua_cct.py:72–89,458–478`

## PA9–PA16

### PA9 · Aberto — divisor e precisão no Domínio

**A.** Salário de R$ 2.200 e 1 h de HE50 em cada fase. Por origem, `2.200/220×1,5 + 2.200/210×1,5 = R$ 30,71` após arredondamento. **B.** Se o contrato aceita um divisor por competência, `2×2.200/220×1,5 = R$ 30,00` e **R$ 0,71** por ajuste homologado. Para `96/7 min`, os controles são **14 min**, **0,2286 h** ou **0,23 h**, que equivalem a **13min48s**. Contrato homologado e caminho efetivo no Domínio [nao verificado]. `03 Q5 §2, parecer p. 6` · `04 C4 §6 e C8 §10` · `app/core/views_config.py:458–466,496–507` · `app/ponto/services/fechamento.py:1189` · `app/folha/export.py:34–45,825–843`

### PA10 · Aberto — liquidação após o corte

Corte 21, competência 12 aberta até 20/12 e especial com 200 h computadas em dezembro civil. `200−(44×15/7+42×16/7) = 9h42min51,429s`. **A.** Levar o saldo uma vez à 01, com origem dezembro. **B.** Encaminhar as **9h42min51,429s** por fluxo de diferença aprovado e lançar **0 h** no TXT ordinário da 01. Borda de integração `20/12 19h → 21/12 07h`, sem pausa. São **12 h na 12** pela identidade do turno, ou **5 h na 12 e 7 h na 01** se a integração exigir segmentação. Homologação [nao verificado]. `03 Q7/T1 §2, parecer p. 8` · `04 C1 §3 pp. 2–3 e C3 §5` · `app/docs/LEIS.md:117` · `app/ponto/janelas.py:22–45,66–69` · `app/ponto/services/fechamento.py:413–435`

### PA11 · DSR do horista e reflexo na folha

**DECIDIDO PELA LEI INVENTARIO-LEIS-2711-1935 + L-088/L-095: primeiro DSR preservado no ponto, liquidação e reflexo na folha, zero evento próprio de DSR no TXT do ponto | contestavel** `app/docs/PROMPTS.md:3170` · `app/docs/RELATO-ARQUIVO.md:56814` · `app/docs/LEIS.md:113,120` · `app/folha/export.py:453–475`

**RED.** Horista admitido sábado, `E08 S12`, domingo de repouso e zero batidas. São **240 min trabalhados no sábado**, **um repouso elegível**, **zero falta, desconto ou cobrança no domingo** e **zero evento DSR no TXT**. O corte deixa a liquidação fora do TXT do ponto. Os divisores `240/6 = 40 min` e `240/1 = 240 min` seguem sem gabarito de pagamento no material [nao verificado]. Para **60 min de HE**, cinco dias trabalhados e dois repousos, o indicador interno do motor é `60/5×2 = 24 min`. A memória de **10 min** vem de `1/6` no 03. Com falta decidida, o cenário preserva os **dois repousos físicos** e as HE autônomas e registra **uma semana com efeito remuneratório de DSR**. Liquidação efetiva no Domínio [nao verificado]. `03 Q11/T1 §2` · `04 C5 §7 p. 7 e C6 §8 pp. 7–8` · `app/docs/FILA.md:34,53,57` · `app/folha/tests/test_inventario_competencia.py:313–345` · `app/ponto/motor_calculo_v2.py:3770–3798` · `app/folha/export.py:467–475`

### PA12 · Diferimento e sétimo dia

**DECIDIDO PELA LEI 04 C5 §7 pp. 6–7: A exclusivamente com os requisitos documentados da exceção, B na regra geral | contestavel** `x_aval.md:1` · `03 Q6 §2, parecer pp. 6–8` · `app/ponto/motor_calculo_v2.py:2859–2949` · `app/folha/export.py:419–475`

**RED.** Categoria fora dos regimes enumerados, referência de **8 h**, um segundo repouso por fruir na virada. Com cláusula expressa apoiada na cautelar, quantidade, prazo e trilha, fica **1 dia pendente** e **0 dia em dobro** se fruído a tempo. Sem exceção aplicável, **1 dia vencido**, referência **8 h em dobro** na premissa do caso. No ciclo especial comprovadamente abrangido, oito dias com `E08 S12 E13 S17` e seis repousos imediatos no retorno dão `6≥ceil(2×14/7)=4` e `64/2=32 h/sem`. Com os demais requisitos cumpridos, **zero ocorrência autônoma de sétimo dia** pelo critério de ciclo de C5. Pela regra geral, o sétimo dia gera **uma ocorrência de 8 h**, preservada após a folga. **Universo a medir** [nao verificado]. `04 C5 §§7,12 pp. 6–7` · `app/escala/models.py:116–125,1593–1608` · `app/ponto/motor_calculo_v2.py:2859–2949`

### PA13 · Falta já decidida

**DECIDIDO PELA LEI L-039/L-088 + juiz da ausência: A, preservar os minutos positivos decididos e usar o rateio vigente para a faixa | contestavel** `app/docs/LEIS.md:87,120` · `app/ponto/models.py:881–900` · `app/folha/export.py:95–143,169–185`

**RED.** Competência 12 aberta, 16/12 sem batidas, falta aprovada com **528 min** gravados e grade vigente de **504 min**. A lavra recebe **528 min** e a 8792 recebe **1 dia**, com data 16/12. No controle da mesma ausência decidida com **1.032 min em dois dias**, o rateio dá **516/516 min**. Para falta aprovada com zero a derivar, o juiz usa o previsto do dia. `app/ponto/models.py:881–900` · `app/ponto/services/fechamento.py:1123–1138` · `app/folha/export.py:95–143,169–185,215–221`

### PA14 · Gala ou nojo

**DECIDIDO PELA LEI 04 C6 §8 pp. 7–8: B, abonar pelo título e proporcionalizar o teto pelo dia de gala ou nojo | contestavel** `x_aval.md:1` · `03 Q3 §2, parecer p. 5` · `app/ponto/models.py:565–585,663–707` · `app/ponto/services/fechamento.py:1288–1294`

**Regra no código.** Usar o título aprovado e a data do fato. Para um dia de gala ou nojo, aplicar a proporcionalização prudencial de C6 e manter o trabalho computado restrito ao realizado. `04 C6 §8 pp. 7–8` · `app/ponto/models.py:746–762` · `app/ponto/services/fechamento.py:1288–1294`

**RED.** Regime especial em mês de 30 dias na fase de 42 h, um dia abonado de gala ou nojo sem batidas, demais pares somando **176 h computadas** e zero HE diária. `42×29/7 = 174 h`, logo **2 h de HE mensal**. Abono do dia pelo título e **0 h de trabalho fictício**. `04 C6 §8 pp. 7–8` · `app/ponto/models.py:565–585,746–762`

### PA15 · Aberto — dobra convencional no Natal

Vigilante 12×36 previsto, `24/12 19h → 25/12 07h`, pausa 21h–22h. **A.** L-085/L-086 e regra geral do plantão previsto, **0 min de dobra**. **B.** Se comprovada cláusula cobrindo as horas civis de 25/12, **420 min de dobra**, com **300 min** coincidentes com a janela da 0025. Controle diurno previsto no feriado, **660 min líquidos** e **0 min de dobra** pela regra geral, ou a quantidade coberta pela cláusula. A cl. 38-d disponível trata de hora noturna de 60 min e preserva o adicional. Cláusula concreta de dobra e sua base [nao verificado]. `app/docs/LEIS.md:117–118` · `app/docs/FILA.md:31–33` · `app/core/regua_cct.py:127–150,473–478` · `app/folha/export.py:363–397,419–475`

### PA16 · Competência 12 exportada

**DECIDIDO PELA LEI aval da obra + CLAUDE.md PARADA 3 + L-092 + DINHEIRO 2/3: B, Pauta DP informativa com os dois números e competência exportada intocada | contestavel** `x_aval.md:1` · `app/docs/PROMPTS.md:3650–3652` · `CLAUDE.md:174–179` · `app/docs/LEIS.md:125,155–156` · `.claude/skills/dinheiro-e-exportacao/SKILL.md:30–44`

**RED.** Empresa com 12 entregue segundo K6. As batidas do controle da semana mista dão **14 min de HE devida** no formato sintético em minutos. O TXT vigente tem **0 min entregues**. A Pauta DP informa **0 min entregues, 14 min devidos, diferença +14 min**. Resultado operacional **0 alteração do gravado, 0 reemissão e 0 TXT novo**. O rótulo **pago** exige evidência de liquidação. O aval desta obra mantém a proibição também fora de `GUARDA_COMPETENCIA`. `04 C1 §3 pp. 2–3` · `app/docs/PROMPTS.md:3650` · `app/folha/export.py:661–683` · `app/ponto/services/fechamento.py:1801–1831` · `app/pautas/models.py:74–89` · `.claude/skills/dinheiro-e-exportacao/SKILL.md:30–44`

## Predicados de censo

A sonda mede exposição de **16 a 31/12/2026** no schema Juliani, uma vez por pessoa e empresa em cada PA. Usa o universo das competências 12 e 01, recorta as datas do vínculo e resolve o cadastro de cada dia pelo juiz `vinculo_do_dia`, com a geradora da célula. O recorte e a deduplicação são critérios desta sonda. `app/config/crons.py:18` · `app/ponto/services/fechamento.py:505–566` · `app/colaboradores/models.py:321–325` · `app/escala/alimentacao.py:54–80,138–156,240–298`

| PA | Predicado e limite da evidência |
|---|---|
| **PA2** | `EscalaColaborador.posto_id` do vínculo do dia, ou lotação efetiva documentada para o dia, intersecta `Posto.pk` amparado por contrato público ainda a 44 h naquela data. O cadastro de posto e praça fornece a chave. Contrato abrangido, aditivo, eficácia e PNCP exigem lastro documental [nao verificado]. `app/escala/models.py:871–877` · `app/colaboradores/models.py:219–231` · `04 C8 §10 pp. 9–10` |
| **PA3** | Mesmo `EscalaColaborador.pk` e dia, dois postos efetivos distintos comprovados, com pelo menos um posto ainda a 44 h e outro no calendário geral. As chaves de evidência são `Batida.posto_efetivo_id`, `Batida.ordem_substituicao_id` e `OrdemSubstituicao.posto_id/data_inicio/data_fim/status`. Quem conferir batidas usa `batidas_apuraveis`, com `retratada_em IS NULL`. A lotação intradiária exige dois trechos comprovados. O juiz diário devolve um vínculo por dia. `app/ponto/models.py:84–103,1054–1101` · `app/ponto/turnos.py:2999–3031` · `app/escala/alimentacao.py:240–298` |
| **PA7** | `vinculo_do_dia(...).tipo_escala.tipo_ciclo == '12x36'` e autorização coletiva expressa de folga adicional estrutural vigente no dia. `Sindicato.compensacao_autorizada` e `compensacao_janela` servem à triagem. O saldo escalar gravado não comprova cláusula, prazo nem destinação de prorrogação. `app/escala/models.py:24–34,116–125,871–877` · `app/core/models.py:65–69` · `app/core/regua_cct.py:72–79` · `app/ponto/models.py:342,471` · `04 C7 §9 pp. 8–9` |
| **PA8** | `regua_para(colab, dia)` retorna `tolerancia_marcacao_min > 5` **ou** `tolerancia_dia_min > 10`. Com regime `cct`, o juiz consulta `AplicacaoConvencao.ativo=True`, empresa, praça quando aplicável e vigência inclusiva de `Sindicato.cct_vigencia_inicio/fim`. A aplicação específica vence e o empate cai no piso. `app/core/models.py:34–39,59–62,143–156` · `app/core/regua_cct.py:231–275,328–380` |
| **PA12** | No vínculo vigente, há segundo repouso identificado com gozo previsto em mês posterior, ou ciclo de categoria abrangida identificado com permanência fora da base superior a sete dias. `TipoEscala.tipo_ciclo/ciclo_dias`, `CelulaDia.trabalha` e `FolgaDia.data` dão o desenho da escala. Categoria legal, base, cláusula, natureza do repouso e prazo exigem lastro [nao verificado]. O rótulo `FD` é informativo. `app/escala/models.py:116–1

[truncado em 20000 de 27328 caracteres]

## 10/12 18:20 · sessao e3a10ce60f49 · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: achado 51 | proximo: recuperar os insumos anonimizados e isolar marcos, previsto e pausa, a começar por col218 | onde: app/ponto/motor_calculo_v2.py:2441

**(a) Efeito da obra pela regra do contrato: 0 confirmados. (b) Efeito de outra obra da integração: 0 confirmados. (c) Suspeitos por falta de atribuição: 51.** Os 51 deltas estão no recorte. O ramo executado, o valor devido pela regra e o dono L-099 de cada dia seguem [nao verificado]. Pela L-110, a comparação antes/depois mede impacto. A memória do valor devido exige o cadastro e as batidas do dia. `x_diferentes.jsonl:1–51`, `app/docs/LEIS.md:122,136`.

Comparei em leitura as cópias `3a19d37ec` e `2f3ae5bd2`. As referências aos JSONL numeram as linhas do texto fornecido. O detalhe traz totais, datas civis e vínculo quando `nao_cruza` tem registro. Para os 51 dias, os horários das batidas, o DNA e os marcos vigentes, a pausa aplicada, os minutos trabalhados e os abonos estão [nao verificado]. A sonda indicada também ficou [nao verificado] nos dois caminhos informados. `x_detalhe_51.jsonl:1–102`.

### O que mudou no código

- **Teto da pontualidade — L-031, L-032 e L-093.** No main, o previsto descontava janelas fixas e excluía a pausa por duração. Na integração, a leitura do DNA e do vínculo permite descontar a duração declarada com `intervalo_indenizavel=False` e mede a união das janelas fixas. No 12x36 e no Comercial, a pré-assinalação também pode reduzir o trabalhado de um turno elegível. O caso de código com escala `19:00–07:00`, duas batidas e pausa por duração de 60 min dá **660 min previstos e 660 trabalhados**. Retirar os mesmos 60 min dos dois lados conserva o teto. Retirar só do previsto pode baixá-lo. Retirar só do trabalhado pode subi-lo. A releitura v3 também passa a usar os minutos trabalhados carimbados. `3a19d37ec/app/escala/utils.py:2384,2459`, `app/escala/utils.py:2353–2372`, `app/ponto/motor_calculo_v2.py:2117–2222,3201–3205,3671–3675`, `app/ponto/calculador/periodo.py:747,812–818`, `app/ponto/tests/test_noturno_desconta_intervalo.py:119–157`.
- **Marcos da pontualidade — L-085.** O main buscava os marcos pela data da entrada efetiva e usava uma heurística para datar a saída noturna. A integração usa o dia do turno do juiz na consulta da escala, na entrada, no teste de volta da pausa e na saída. O caso de código com turno às `23:30` e entrada às `00:10` do dia seguinte dá **40 min de atraso**. O aval registra essa mudança na própria INTERVALO. O RELATO também registra quatro dos dias do recorte como casos anteriores de **MOTOR-LE-O-TURNO**, por E6 zero e espelho no dia da véspera. A causa daquele diagnóstico e a causa numérica da c36 só podem ser vinculadas com os insumos do dia [nao verificado]. `3a19d37ec/app/ponto/motor_calculo_v2.py:2306,2346,2371,2451,2463`, `app/ponto/motor_calculo_v2.py:2441–2443,2481–2487,2507–2509,2577–2597`, `app/ponto/tests/test_ramo2b_turno_que_cruza.py:381–395`, `app/docs/PROMPTS.md:3669`, `app/docs/RELATO.md:695–696`.

### (c) Os 51 dias

A memória calculável com o recorte é o **déficit mínimo compatível com a saída observada**. Para cada dia, se o teto L-093 foi aplicado com previsto conhecido, `previsto líquido − trabalhado real` precisa cobrir a soma de atraso e antecipação positivos, à precisão do arredondamento por período. O trabalhado real para esse teto inclui os minutos fora da janela de HE. `—` indica que a saída zero não estabelece um mínimo positivo. `app/docs/LEIS.md:111`, `app/ponto/motor_calculo_v2.py:1332–1358`.

**Teto primeiro** identifica os 21 dias em que o registro posterior de `nao_cruza` dá a mesma data para entrada civil, saída civil e dia do turno. Para o par registrado, se a entrada efetiva também caiu nessa data e os marcos foram os mesmos, a troca de âncora por si só não explica o delta. **Marcos e teto** indica os 30 dias com lista vazia no depois. Em quatro deles, **Véspera e teto** indica a pista nominal do RELATO. Em cada linha, a coluna indica o caminho a conferir, com execução [nao verificado]. `x_detalhe_51.jsonl:52–102`, `app/ponto/motor_calculo_v2.py:2441–2443,2481–2487`, `app/ponto/tests/test_ramo2b_turno_que_cruza.py:432–453`, `app/docs/RELATO.md:696`.

| Colaborador e dia | Atraso / antecipação antes → depois, em min | Déficit mínimo depois, se aplicado o teto | Caminho a conferir | Fonte | [nao verificado]
|---|---:|---:|---|---|
| col1031 27/11 | 0 / 0 → 11,62 / 0 | 11,62 | Marcos e teto | `x_diferentes.jsonl:1` |
| col1061 27/11 | 0 / 0 → 12,23 / 0 | 12,23 | Teto primeiro | `x_diferentes.jsonl:2` |
| col218 21/11 | 0 / 0 → 321,78 / 0 | 321,78 | Véspera e teto | `x_diferentes.jsonl:3` |
| col218 30/11 | 0 / 0 → 328,99 / 0 | 328,99 | Véspera e teto | `x_diferentes.jsonl:4` |
| col331 02/12 | 0 / 0 → 18,51 / 14,25 | 32,76 | Teto primeiro | `x_diferentes.jsonl:5` |
| col363 30/11 | 0 / 148,33 → 0 / 208,33 | 208,33 | Teto primeiro | `x_diferentes.jsonl:6` |
| col416 22/11 | 0 / 0 → 28,92 / 0 | 28,92 | Marcos e teto | `x_diferentes.jsonl:7` |
| col416 06/12 | 0 / 0 → 0 / 9,61 | 9,61 | Marcos e teto | `x_diferentes.jsonl:8` |
| col522 21/11 | 0 / 13,23 → 0 / 0 | — | Marcos e teto | `x_diferentes.jsonl:9` |
| col522 22/11 | 0 / 14,93 → 0 / 0 | — | Marcos e teto | `x_diferentes.jsonl:10` |
| col522 23/11 | 0 / 14,90 → 0 / 0 | — | Marcos e teto | `x_diferentes.jsonl:11` |
| col522 24/11 | 0 / 14,92 → 0 / 5,46 | 5,46 | Marcos e teto | `x_diferentes.jsonl:12` |
| col522 25/11 | 0 / 14,43 → 0 / 2,84 | 2,84 | Marcos e teto | `x_diferentes.jsonl:13` |
| col522 26/11 | 0 / 14,96 → 0 / 0,45 | 0,45 | Marcos e teto | `x_diferentes.jsonl:14` |
| col522 28/11 | 0 / 14,85 → 0 / 0 | — | Marcos e teto | `x_diferentes.jsonl:15` |
| col522 29/11 | 0 / 14,92 → 0 / 0 | — | Marcos e teto | `x_diferentes.jsonl:16` |
| col522 30/11 | 0 / 14,94 → 0 / 0,19 | 0,19 | Marcos e teto | `x_diferentes.jsonl:17` |
| col522 01/12 | 0 / 14,94 → 0 / 0,57 | 0,57 | Marcos e teto | `x_diferentes.jsonl:18` |
| col522 02/12 | 0 / 14,96 → 0 / 0 | — | Marcos e teto | `x_diferentes.jsonl:19` |
| col522 03/12 | 0 / 14,93 → 0 / 0 | — | Marcos e teto | `x_diferentes.jsonl:20` |
| col522 05/12 | 0 / 14,94 → 0 / 0 | — | Marcos e teto | `x_diferentes.jsonl:21` |
| col522 06/12 | 0 / 14,71 → 0 / 0,05 | 0,05 | Marcos e teto | `x_diferentes.jsonl:22` |
| col522 07/12 | 0 / 14,62 → 0 / 0 | — | Marcos e teto | `x_diferentes.jsonl:23` |
| col522 08/12 | 0 / 14,92 → 0 / 1,86 | 1,86 | Marcos e teto | `x_diferentes.jsonl:24` |
| col522 09/12 | 0 / 14,85 → 0 / 0 | — | Marcos e teto | `x_diferentes.jsonl:25` |
| col601 22/11 | 0 / 0 → 84,73 / 0 | 84,73 | Véspera e teto | `x_diferentes.jsonl:26` |
| col788 24/11 | 0 / 0 → 16,82 / 0 | 16,82 | Teto primeiro | `x_diferentes.jsonl:27` |
| col788 27/11 | 0 / 0 → 42,91 / 0 | 42,91 | Marcos e teto | `x_diferentes.jsonl:28` |
| col788 29/11 | 0 / 0 → 8,61 / 0 | 8,61 | Teto primeiro | `x_diferentes.jsonl:29` |
| col857 28/11 | 0 / 0 → 236,72 / 0 | 236,72 | Véspera e teto | `x_diferentes.jsonl:30` |
| col860 06/12 | 0 / 0 → 0,07 / 0 | 0,07 | Marcos e teto | `x_diferentes.jsonl:31` |
| col860 08/12 | 0 / 0 → 0,59 / 0 | 0,59 | Marcos e teto | `x_diferentes.jsonl:32` |
| col865 21/11 | 0 / 10,93 → 0 / 0,63 | 0,63 | Teto primeiro | `x_diferentes.jsonl:33` |
| col865 06/12 | 0 / 60,85 → 0 / 0,85 | 0,85 | Teto primeiro | `x_diferentes.jsonl:34` |
| col868 22/11 | 0 / 0 → 9,22 / 0 | 9,22 | Marcos e teto | `x_diferentes.jsonl:35` |
| col868 28/11 | 0 / 0 → 12,33 / 0 | 12,33 | Marcos e teto | `x_diferentes.jsonl:36` |
| col87 21/11 | 0 / 41,19 → 0 / 0 | — | Teto primeiro | `x_diferentes.jsonl:37` |
| col87 23/11 | 0 / 38,04 → 0 / 0 | — | Teto primeiro | `x_diferentes.jsonl:38` |
| col87 24/11 | 0 / 45,72 → 0 / 0 | — | Teto primeiro | `x_diferentes.jsonl:39` |
| col87 26/11 | 0 / 52,70 → 0 / 0 | — | Teto primeiro | `x_diferentes.jsonl:40` |
| col87 28/11 | 0 / 55,80 → 0 / 0 | — | Teto primeiro | `x_diferentes.jsonl:41` |
| col87 30/11 | 0 / 54,91 → 0 / 0 | — | Teto primeiro | `x_diferentes.jsonl:42` |
| col87 01/12 | 0 / 66,09 → 0 / 0 | — | Teto primeiro | `x_diferentes.jsonl:43` |
| col87 02/12 | 34,25 / 179,91 → 23,05 / 121,10 | 144,15 | Teto primeiro | `x_diferentes.jsonl:44` |
| col87 04/12 | 0 / 80,10 → 0 / 10,10 | 10,10 | Teto primeiro | `x_diferentes.jsonl:45` |
| col87 05/12 | 0 / 109,06 → 0 / 39,06 | 39,06 | Teto primeiro | `x_diferentes.jsonl:46` |
| col87 07/12 | 0 / 65,21 → 0 / 0 | — | Teto primeiro | `x_diferentes.jsonl:47` |
| col87 09/12 | 0 / 58,22 → 0 / 0 | — | Teto primeiro | `x_diferentes.jsonl:48` |
| col922 24/11 | 0 / 0 → 237,43 / 0 | 237,43 | Marcos e teto | `x_diferentes.jsonl:49` |
| col952 07/12 | 0 / 292,48 → 0 / 352,48 | 352,48 | Teto primeiro | `x_diferentes.jsonl:50` |
| col983 04/12 | 0 / 0 → 0,77 / 0 | 0,77 | Teto primeiro | `x_diferentes.jsonl:51` |

### Memória de cálculo dos padrões mais discriminantes

- **col218, 21/11 e 30/11.** O caso histórico no código documenta escala `21:00–05:00` em outubro. Para os dois dias pedidos, cadastro e batidas [nao verificado]. **Se** o previsto líquido fosse 480 min, `480 − 321,78 = 158,22` e `480 − 328,99 = 151,01` seriam os máximos trabalhados admitidos pelos resultados, à precisão do anexo. Pela L-084, se ambas as pontas reconhecidas estiverem a mais de 180 min dos seus marcos, o dia vale **0 / 0**. Se só a entrada estiver distante e ela for reconhecida como início, o atraso pode ultrapassar 180 min e ainda fica sujeito ao teto. A guarda de volta da pausa ou de entrada longe em dia sem marcos de pausa também pode retirar o marco de entrada. Com marcos, previsto e pontualidade bruta fixos, tirar só 60 ou 70 min do trabalhado elevaria o teto em até 60 ou 70 min. Essa hipótese isolada fica aquém dos dois saltos. A antecipação de col218 é **0 → 0** nos dois dias. `x_diferentes.jsonl:3–4`, `app/ponto/tests/test_filtro_do_marco_pelo_dia_da_jornada.py:7`, `app/docs/LEIS.md:111,116`, `app/ponto/motor_calculo_v2.py:2335–2338,2362–2399,2507–2537`.
- **col87, 12 dias.** Há um caso histórico de `10:00–18:20` com 70 min por duração. Nos dias do anexo, cadastro, batidas e pausa gozadas [nao verificado]. Se só o previsto cai 70 min, o trabalhado e as pontas brutas ficam iguais e o teto limita os resultados, os nove valores anteriores abaixo de 70 vão a zero. Em 04/12, `80,10 − 70 = 10,10`. Em 05/12, `109,06 − 70 = 39,06`. Em 02/12, a soma cai de `214,16` para `144,15`. Ratear `214,16 − 70 = 144,16` na proporção dos dois valores anteriores publicados dá aproximadamente **23,06 / 121,10**, contra **23,05 / 121,10** no anexo. A diferença de um centésimo fica [nao verificado] sem os valores por período. `x_diferentes.jsonl:37–48`, `app/ponto/tests/test_o62_pausa_sem_marco_no_dia.py:44–49,76–89`, `app/ponto/motor_calculo_v2.py:1348–1358`.
- **col363, col952 e col865.** Com bruto suficiente e teto ativo nos dois lados, reduzir só o trabalhado em 60 min reproduz `148,33 + 60 = 208,33` e `292,48 + 60 = 352,48`. Reduzir só o previsto em 60 reproduz `60,85 − 60 = 0,85` para col865 em 06/12. Essas contas determinam o movimento necessário no teto sob as hipóteses. A pausa, o previsto e as batidas efetivos estão [nao verificado]. `x_diferentes.jsonl:6,34,50`, `app/ponto/motor_calculo_v2.py:1332–1358`.
- **col522 e os valores abaixo de 10 min.** São 17 quedas de antecipação de col522, com dez zeros e sete resíduos de **0,05 a 5,46 min**. Se todos os valores anteriores fossem o próprio teto e a única mudança fosse tirar 15 min do previsto, os 17 zerariam. Para os sete resíduos, essa hipótese precisa de outro insumo. No conjunto, 15 linhas têm valor positivo posterior inferior a 10 min. Na via que escreve `:2599`, uma ponta bruta precisa superar 10 min. Abono parcial e teto podem deixar valores menores. Qual redução ocorreu em cada linha está [nao verificado]. `x_diferentes.jsonl:8–25,29,31–35,51`, `app/ponto/motor_calculo_v2.py:60,1297–1318,1332–1358,2395–2399,2597–2606`.

Para fechar a atribuição, o recorte mínimo por dia e por árvore é o vínculo e o DNA que decidiram o previsto, as batidas com segundos e o papel de cada uma, o dia do turno, os marcos usados, a pausa aplicada, o trabalhado com os minutos fora da janela, o abono e as duas pontas antes e depois do teto. Com esses campos é possível calcular o valor pela regra e isolar as mudanças de marcos, de previsto e de trabalhado sobre os mesmos insumos. `app/docs/LEIS.md:122,136`, `app/escala/utils.py:2340–2372`, `app/ponto/motor_calculo_v2.py:1297–1358,2151–2177,2362–2399,2441–2443`.

## 10/12 18:19 · sessao be6d73a81925 · - · - · origem=Ronald (tmux)

A cópia permite localizar os mecanismos do diff. A pré-assinalação muda o previsto e o trabalhado que alimentam o teto da L-093. A mudança de data troca a referência civil pelo dia do turno na consulta de marcos, na entrada, na volta da pausa e na saída. `app/escala/utils.py:2353–2372`, `app/ponto/motor_calculo_v2.py:1332–1358`, `:2441–2443`, `:2481–2484`, `:2507–2509`, `:2577–2593`, `:3201–3205`, `:3671–3675`.

O recorte traz 21 linhas com `nao_cruza` preenchido no depois e 30 vazias. O vínculo e as datas civis coincidentes das 21 ajudam a priorizar a investigação pelo teto. Horários, marcos, pausas, abatimentos e identidade dos períodos antes/depois estão `[nao verificado]`. O arquivo da sonda indicado está `[nao verificado]`.

As 12 linhas de col87 são compatíveis com uma redução de 70 min no teto, com 0,01 min de diferença no total proporcional de 02/12. As linhas de col363 e col952 sobem 60 min e a de col865 em 06/12 cai 60 min. São assinaturas compatíveis com alteração do previsto ou do trabalhado. A atribuição pelo cadastro e pelas batidas permanece `[nao verificado]`. `x_diferentes.jsonl:6`, `:34`, `:37–48`, `:50`, `app/ponto/motor_calculo_v2.py:1332–1358`.

O histórico da cópia registra a hipótese MOTOR-LE-O-TURNO para as mesmas datas de col218, col601 e col857, em uma apuração anterior. Também registra o escopo posterior da mudança de pontualidade dentro de INTERVALO. O nexo de cada número da c36 continua `[nao verificado]`. `app/docs/RELATO.md:2–4`, `:695–696`, `app/docs/PROMPTS.md:3669`, `app/core/tests/test_medida_turno_do_par.py:31–32`.

Os 321,78 e 328,99 min de col218 exigem, caso o teto tenha previsto disponível, um déficit de pelo menos esses valores dentro da precisão de arredondamento. A L-084 admite uma ponta distante e zera com ambas acima de 180 min. Sem marcos e batidas, o valor devido e seu dono ficam `[nao verificado]`. `x_diferentes.jsonl:3–4`, `app/docs/LEIS.md:111`, `:116`, `:122`, `:136`, `app/ponto/motor_calculo_v2.py:2322–2338`, `:2359–2399`.

_11444 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
