# CODEX-ESTADO

> Ultima resposta processada: **23/12/2026 05:51** · publicado em **23/12/2026 05:52** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 23/12 05:51 · sessao ee9aa69f241b · ORDEM-CADASTRO-CELULA · construtor · origem=Code

RESUMO: bloqueia 3 | proximo: sessão adequar os selos fora do escopo, registrar o corte e executar RED-CERTO | onde: app/chamados/tests/test_e3_c8b_sem_banco.py:562

## Construção entregue

- Cadastro sem `carga_id`, com histórico e auditoria estrita. `app/folha/models.py:77`, `app/folha/migrations/0014_competenciapagaforadosistema.py:73`, `app/folha/admin.py:21`, `app/folha/services/competencia_paga.py:101`.
- Espinha consulta K10 pela composição compartilhada. `app/chamados/services/vigia_fio.py:847`.
- Cobrança individual, prévia e envio em massa consultam a mesma regra, com identificação dos excluídos e destino DP. `app/chamados/services/cobranca_folha.py:39`, `app/chamados/views_cobrar.py:36`, `app/templates/chamados/painel_gestao.html:69`.
- Carga automática consulta K10 em lote. `app/chamados/services/tarefa_do_dia.py:625`.
- Marco visual `paga` consulta K10, com evidência independente de holerite publicado para F1. `app/ponto/services/fechamento.py:1905`, `app/ponto/management/commands/materializar_turnos.py:43`.
- C11 reutiliza o julgamento da competência anterior. `app/escala/services/cadastro_realidade.py:648`.
- K10 registrado como `competencia_ja_paga`. `app/core/juizes.py:365`.
- Testes exclusivos da carga retirados. Os dois testes de normalização foram restaurados byte a byte para `9298e0799`. `app/folha/tests/test_competencia_ja_paga.py:408`, `app/folha/tests/test_chokepoint_folha_gate.py:91`, `app/ponto/tests/test_cadastro_futuro_c5.py:71`, `app/ponto/tests/test_reverter_exportada_sem_banco.py:1`.

## RED caso a caso

Bases indicadas correspondem ao RED esperado por leitura. A execução e o motivo efetivo de cada RED permanecem **[nao verificado]**.

| Caso | Base esperada | Linha da asserção |
|---|---|---|
| R1 | 9298 | `app/folha/tests/test_competencia_ja_paga.py:151` |
| R2 | 9298 | `app/folha/tests/test_competencia_ja_paga.py:159` |
| R3 | 9298 | `app/folha/tests/test_competencia_ja_paga.py:174` |
| R4 | 9298 | `app/folha/tests/test_competencia_ja_paga.py:190` |
| R5a, R5b, R5c | 9298 | `app/folha/tests/test_competencia_paga_lote2.py:63`, casos independentes em 73, 76 e 79 |
| R6 | 9298 | `app/folha/tests/test_consumidores_competencia_paga.py:136`, isolado em 646 |
| R7a | 9298 e BASE | `app/folha/tests/test_consumidores_competencia_paga.py:657` |
| R7b | 9298 e BASE | `app/folha/tests/test_consumidores_competencia_paga.py:670` |
| R7c | 9298 e BASE | `app/folha/tests/test_consumidores_competencia_paga.py:685` |
| R8 | 9298 e BASE | `app/folha/tests/test_consumidores_competencia_paga.py:698`, 707 e 757 |
| R9a | 9298 e BASE | `app/folha/tests/test_consumidores_competencia_paga.py:717` |
| R9b | 9298 e BASE | `app/folha/tests/test_consumidores_competencia_paga.py:726` |
| R10 | 9298 e BASE | `app/folha/tests/test_consumidores_competencia_paga.py:741` |
| R11a | 9298 | `app/folha/tests/test_consumidores_competencia_paga.py:154` |
| R11b | 9298 | `app/folha/tests/test_consumidores_competencia_paga.py:170` |
| R12a | 9298 | `app/folha/tests/test_consumidores_competencia_paga.py:193` |
| R12b | 9298 | `app/folha/tests/test_consumidores_competencia_paga.py:203` |
| R12c | 9298 | `app/folha/tests/test_consumidores_competencia_paga.py:213` |
| R13 | 9298 | `app/folha/tests/test_consumidores_competencia_paga.py:279` |
| R14 | 9298 | `app/folha/tests/test_consumidores_competencia_paga.py:312` |
| R15a | 9298; BASE pela consulta duplicada | `app/folha/tests/test_consumidores_competencia_paga.py:389`, 393 |
| R15b | 9298 | `app/folha/tests/test_consumidores_competencia_paga.py:353` |
| R16a | 9298 e BASE | `app/ponto/tests/test_marco_da_competencia.py:76` |
| R16b | 9298 e BASE | `app/ponto/tests/test_marco_da_competencia.py:105` |
| R17 | 9298 | `app/folha/tests/test_consumidores_competencia_paga.py:600` |

A preparação usa POST pela tela e tolera sua ausência no RED. `app/folha/tests/test_competencia_ja_paga.py:28`. Os casos isolados da espinha usam dublê do K10 com K6 real. `app/folha/tests/test_consumidores_competencia_paga.py:63`.

## Mutantes para o Code

| Arquivo e trecho a mutar | Caso que deve matar |
|---|---|
| `app/folha/admin.py:12`, retirar registro no admin | R1 |
| `app/folha/services/competencia_paga.py:67`, ignorar marca ativa | R2, R6, R16, R17 |
| `app/folha/services/competencia_paga.py:53`, aceitar marca inativa ou perder dimensão da tripla | R2, R3 |
| `app/folha/services/competencia_paga.py:114`, duplicar marca ativa; `:139`, apagar histórico | R3 |
| `app/folha/services/competencia_paga.py:100`, retirar atomicidade; `:119`, retirar auditoria estrita | Controle em `app/folha/tests/test_competencia_ja_paga.py:391` |
| `app/folha/export.py:732`, retornar apenas K6 | R5a–c |
| `app/ponto/management/commands/gerar_celulas.py:174`, retirar marcas da enumeração | R4 |
| `app/chamados/views_cobrar.py:36`, retirar filtro individual; `:104`, retirar filtro comum | R7a–c |
| `app/chamados/services/cobranca_folha.py:56`, retirar identificação ou destino | R7a–c |
| `app/chamados/services/vigia_fio.py:865`, voltar ao K6 exclusivo | R8, R9a–b |
| `app/chamados/services/tarefa_do_dia.py:628`, voltar ao lote exclusivo de TXT | R10 |
| `app/ponto/services/he_pendente_lavrado.py:344`, aceitar anterior paga; `app/ponto/services/gestao_he.py:479`, aceitar corrente paga | R11a–b |
| `app/ponto/services/ponta_pequena.py:62`, ignorar pagamento; `app/ponto/portas/he.py:396`, retirar veto automático | R12a–c, R13 |
| `app/ponto/management/commands/marcar_abandono_provisorio.py:100`, retirar veto adicional | R14 |
| `app/escala/services/cadastro_realidade.py:648`, ignorar paga ou consultar novamente a anterior | R15a |
| `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:101`, substituir K10 por K6 | R15b |
| `app/ponto/services/fechamento.py:1928`, derivar `paga` do holerite | R16a–b |
| `app/ponto/management/commands/materializar_turnos.py:43`, retirar motivo de pagamento externo | R17 |
| `app/ponto/services/fechamento.py:1949`, incluir marca externa na guarda | Controle da 10 em `app/folha/tests/test_competencia_paga_lote2.py:113` |

Morte efetiva dos mutantes **[nao verificado]**.

## Bloqueios fora dos arquivos autorizados

1. Registro literal em `app/docs/CORTES.md` pela sessão, conforme autorização em `app/docs/PROMPTS.md:2328`. O selo exige essa inscrição. `bin/tests/test_juiz_novo_tem_corte.sh:41`.
2. Adequação dos dublês antigos à origem K10, incluindo o selo de contagem de consultas em `app/chamados/tests/test_e3_c8b_sem_banco.py:562`. Também requerem conferência `app/chamados/tests/test_e4_backfill_porta_c3.py:198`, `app/chamados/tests/test_e1_v15d.py:126`, `app/chamados/tests/test_e1_v13d_exportada_fora.py:57` e `app/chamados/tests/test_o261e_f1_porta_encerramento.py:116`.
3. Fixtures de cobrança individual sem data que esperam envio. Precisam receber dia conhecido em competência aberta. `app/chamados/tests/test_e5_cobrar.py:19`, `app/chamados/tests/test_aceite_cobranca.py:23`, `app/chamados/tests/test_cobranca_persiste_na_lista.py:38`.

Os demais dublês de K6 encontrados em testes de fronteira também precisam ser conferidos pela sessão. `app/chamados/tests/test_e1_entradas.py:275`, `app/chamados/tests/test_e1_c2_grupo_vetado_inteiro.py:61`, `app/chamados/tests/test_migrar_data_evento_dia_do_turno.py:201`, `app/chamados/tests/test_e4c_f5_instante_c1.py:153`, `app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:332`.

## Verificação e saldo

- Sintaxe Python compilada em memória e `git diff --check` concluídos. Os dois arquivos restaurados tiveram igualdade de bytes conferida.
- Suite, RED efetivo, mutantes e sombra **[nao verificado]**. [nao verificado]
- **CASO-DE-ORIGEM:** E2, E3 e E4, 10/2026. Dos 499 chamados em cobrança fornecidos, resultado exigido após as três marcas é zero em cobrança, com destino identificável e gravado preservado. Medida real e desfazimento na sombra **[nao verificado]**.

LEI-AKITA: origem=app/folha/services/competencia_paga.py:23 + app/chamados/services/vigia_fio.py:847, testemunha=marca ativa ou TXT vigente, RED=app/folha/tests/test_consumidores_competencia_paga.py:646, quem-mais-le=seção 2 de x_1, juizes novos=competencia_ja_paga (app/docs/PROMPTS.md:2328), padrao=Single Source of Truth.

Perguntas de lei: 0.

## 23/12 05:42 · sessao ab34623ea3cd · FILA-LIVRE · leitura · origem=Code

RESUMO: achado | proximo: medir GLPI e painel, encerrar hora_tentativa | onde: CLAUDE.md:263

### 1. Colisão GLPI

- **Existe.** A rota procura primeiro um chamado interno pelo PK e redireciona para outro registro. O fio publica o endereço ambíguo. `app/chamados/views.py:245-250`, `app/templates/chamados/fio_colaborador.html:289-292`.
- **Cura disponível.** Já existe uma rota específica para chamados internos, utilizada por outros leitores. A colisão permanece. `app/chamados/urls.py:12-15`, `app/chamados/views.py:143,215`.
- **Saída e dependências.** Cabe no link e detalhe existentes, sem alteração de juiz ou célula nesse trecho. Sobreposição com arquivos de obras vivas [nao verificado]. `app/chamados/views.py:244-250`.

**MEDIR** — eliminar a ambiguidade entre os dois endereços existentes, conferindo links legados. Teto proposto de uma fatia e uma volta. `app/chamados/urls.py:12-15`.

### 2. Linha reprovada do painel

- **Existe.** A substituição da linha perde o `data-filtered` e a ocultação aplicada pelo filtro. `app/static/js/live-cell.js:50-51`, `app/templates/colaboradores/partials/_ps_linha.html:1-2`.
- **Cura disponível.** A troca por HTMX já reaplica o filtro preservando a página. `app/templates/colaboradores/partials/painel_situacional.html:114-122`.
- **Saída e dependências.** Cabe na lista existente. É saldo registrado do ESMERIL. A correção pode ficar na apresentação, reutilizando o filtro. `app/docs/BACKLOG.md:1066`, `app/templates/colaboradores/partials/painel_situacional.html:129-144`.

**MEDIR** — reaplicar `__painelFiltroApply` após substituir a linha. Teto proposto de uma volta de UI. `app/templates/colaboradores/partials/painel_situacional.html:114-122`.

### 3. Hora da tentativa offline

- **Existe na gravação.** As duas APIs usam a hora da recepção no contexto aninhado, embora conservem o timestamp efetivo. `app/api/views.py:631,753-754`, `app/api/views_core.py:620,742-743`.
- **Leitor.** O cartão lê o campo de topo. A resposta da API já mostra o timestamp efetivo. O painel genérico renderiza o contexto, mas os links normais selecionam outros módulos. Consumo efetivo do valor aninhado [nao verificado]. `app/chamados/services/acoes_chamado.py:381-385`, `app/templates/chamados/partials/_pergunta_card.html:39-42`, `app/api/views.py:806`, `app/ponto/views.py:394-396`.
- **Dependência.** Está registrada na fila da DIA. As APIs também consultam o juiz do dia. `app/docs/BACKLOG.md:1952`, `app/api/views.py:737-745`.

**ENCERRAR** — não é obra pela tela normal conferida. Teto zero. Se surgir consumidor comprovado, a troca mínima seria preencher o campo com `ts_efetivo`. `CLAUDE.md:260-272`, `app/api/views.py:753`.

### Sonda única

A sonda mede colisões pela rota efetiva, usando a criação do chamado como referência temporal. No painel, mede o universo atual pela consulta utilizada pela tela. Os eventos efetivos de reaparecimento dependem do filtro e da visibilidade no navegador [nao verificado]. `app/chamados/views.py:244-252`, `app/colaboradores/views.py:2806,2992`, `app/static/js/live-cell.js:29-32,58-63`.

Para `hora_tentativa`, mede indícios no contexto persistido. A agregação pode sobrescrever `ultima_batida`, impedindo comprovar o nexo com a tentativa original. `app/chamados/services/disputa_emissao.py:593-619`.

```python
from datetime import date, datetime
from functools import lru_cache
from urllib.parse import urlsplit

from django.test import RequestFactory
from django.urls import resolve, reverse
from django.utils import timezone

from chamados.models import ChamadoColaborador, DisputaSupervisao
from colaboradores.queries import colaboradores_em_operacao
from ponto.models import Batida
from ponto.janelas import janela_atual

NV = "[nao verificado]"

# Competência pelo corte real da empresa: ponto/janelas.py:72-75.
@lru_cache(maxsize=None)
def competencia(dia, empresa):
    return janela_atual(dia, empresa)[1].strftime("%Y-%m") if dia else NV


def linha(colab, dia, empresa, minutos=0):
    return colab, dia, competencia(dia, empresa), minutos


def resumo(rotulo, linhas):
    if linhas is None:
        print(rotulo, "casos", NV, "pessoas", NV, "dias", NV)
        return
    pessoas = sorted({r[0] for r in linhas})
    dias = {r[1] for r in linhas if r[1]}
    pessoa_dias = {(r[0], r[1]) for r in linhas if r[1]}
    print(rotulo, len(linhas),
          "pessoas", len(pessoas),
          " ".join(f"col{pk:03d}" for pk in pessoas),
          "dias_conhecidos", len(dias),
          "pessoa_dias", len(pessoa_dias),
          "sem_dia", sum(r[1] is None for r in linhas))


def quadro(nome, universo, casos, indicios=None):
    print(nome)
    for comp in ["TOTAL"] + sorted({r[2] for r in universo}):
        def recorte(linhas):
            if linhas is None:
                return None
            return [r for r in linhas if comp == "TOTAL" or r[2] == comp]

        print("competencia", comp, "universo", len(recorte(universo)))
        resumo("casos", recorte(casos))
        print("minutos_de_impacto", NV)
        if indicios is not None:
            dados = recorte(indicios)
            resumo("indicios", dados)
            print("minutos_atraso_diagnostico",
                  round(sum(r[3] for r in dados), 2))


# 1. GLPI: rota real, interrompida antes da consulta externa.
# chamados/views.py:38-41,244-252,271-275.
class ChegouAutorizacao(Exception):
    pass


class UsuarioSonda:
    is_authenticated = True

    @property
    def is_staff(self):
        raise ChegouAutorizacao


rf = RequestFactory()
universo, casos, indeterminados = [], [], 0

links = ChamadoColaborador.objects.filter(
    ticket_id_glpi__gt=0
).values_list(
    "ticket_id_glpi", "colaborador_id",
    "colaborador__empresa_id", "criado_em"
)

for ticket, colab, empresa, criado in links.iterator():
    registro = linha(colab, timezone.localdate(criado), empresa)
    universo.append(registro)

    url = reverse("chamados:detalhe", args=[ticket])
    request = rf.get(url)
    request.user = UsuarioSonda()
    rota = resolve(url)

    try:
        resposta = rota.func(request, *rota.args, **rota.kwargs)
    except ChegouAutorizacao:
        continue

    destino = reverse("chamados:detalhe_local", args=[ticket])
    if (resposta.status_code == 302
            and urlsplit(resposta.url).path == destino):
        casos.append(registro)
    else:
        indeterminados += 1

quadro("GLPI_LINKS_POTENCIAIS", universo, casos)
print("respostas_indeterminadas", indeterminados)
print("cliques_efetivos", NV)


# 2. Painel: consulta real da tela.
# colaboradores/views.py:2806,2992.
hoje = timezone.localdate()
universo = [
    linha(colab, hoje, empresa)
    for colab, empresa in colaboradores_em_operacao()
    .order_by().values_list("pk", "empresa_id").distinct()
]
quadro("PAINEL_UNIVERSO_POTENCIAL_HOJE", universo, None)


# 3. Saída offline: diagnóstico do contexto gravado.
# api/views.py:630-632,745,750-755.
# chamados/services/disputa_emissao.py:593-619.
universo, indicios = [], []

disputas = DisputaSupervisao.objects.filter(
    contexto__saida_sem_entrada__has_key="hora_tentativa"
).values_list("colaborador_id", "colaborador__empresa_id", "contexto")

for colab, empresa, contexto in disputas.iterator():
    saida = contexto["saida_sem_entrada"]

    try:
        dia = date.fromisoformat(saida.get("data", ""))
    except (TypeError, ValueError):
        dia = None

    universo.append(linha(colab, dia, empresa))
    ultima = contexto.get("ultima_batida") or {}

    try:
        efetiva = datetime.fromisoformat(ultima["timestamp"])
        recebida = datetime.fromisoformat(ultima["recebida_em"])
        pk = ultima["id"]
    except (KeyError, TypeError, ValueError):
        continue

    if ultima.get("tipo") != "S":
        continue

    if timezone.is_naive(efetiva) or timezone.is_naive(recebida):
        continue

    if not Batida.objects.filter(
        pk=pk, colaborador_id=colab, tipo="S", timestamp=efetiva
    ).exists():
        continue

    hora = saida.get("hora_tentativa")
    if (hora == recebida.strftime("%H:%M")
            and hora != efetiva.strftime("%H:%M")):
        atraso = abs((recebida - efetiva).total_seconds()) / 60
        indicios.append(linha(colab, dia, empresa, atraso))

quadro("HORA_TENTATIVA_SAIDA", universo, None, indicios)
print("nexo_com_tentativa_original", NV)

print("FIM")
```

Execução da sonda, alcance em produção e dinheiro exportado [nao verificado]. Nenhuma abertura se justifica antes da medida exigida em `CLAUDE.md:263-269`.

## 23/12 05:40 · sessao 0471f41f2939 · - · - · origem=Ronald (tmux)

**ENCERRAR.** A hora aninhada está errada na saída e na entrada espelho (`app/api/views.py:630-650`, `app/api/views_core.py:619-639`). A resposta da API já mostra a hora efetiva (`app/api/views.py:792-808`).

O cartão lê `hora_tentativa` no nível superior (`app/chamados/services/acoes_chamado.py:381-385`, `app/templates/chamados/partials/_pergunta_card.html:39-42`). O painel genérico exibiria o JSON aninhado, porém seus links normais selecionam outros módulos (`app/ponto/views.py:394-396`, `app/chamados/catalogo/furo_modulos.py:15-16`, `app/folha/portas_retencao.py:55-57`). Nenhum consumidor normal do erro foi identificado. Não é obra. Acesso direto ao painel [nao verificado].

Para diagnóstico, consultar `DisputaSupervisao.contexto` (`app/chamados/models.py:1970-1982`), comparar `ultima_batida.id` com a batida gravada e os horários ISO de recepção e efetivo (`app/api/views.py:750-759`). A associação entre a última batida e a hora aninhada pode ter sido perdida pelas agregações (`app/chamados/services/disputa_emissao.py:593-619`). O resultado mede indícios de divergência, com alcance de tela [nao verificado]. Teto proposto zero.

## 23/12 05:38 · sessao 81ccfa7cba75 · - · - · origem=Ronald (tmux)

- **Defeito confirmado.** O desvio pelo PK de chamado interno antecede a consulta GLPI e a autorização. O fio e a tabela publicam links para essa rota. `app/chamados/views.py:245-250,252-269`, `app/templates/chamados/fio_colaborador.html:289-292`, `app/templates/chamados/partials/tabela_chamados.html:46`.
- **Cura existente parcialmente.** A rota interna específica já existe e é utilizada. O desvio permanece no detalhe GLPI. `app/chamados/urls.py:12,15`, `app/chamados/views.py:143,215,245-250`.
- **Alcance mensurável.** Links locais com ticket GLPI positivo, contando os redirecionamentos pela rota real. O próprio registro com PK igual ao ticket GLPI não colide, pois a procura exige ticket nulo. Todo desvio aponta a outro registro local. `app/chamados/models.py:52-53`, `app/chamados/views.py:245-250`, `app/chamados/services/fio.py:544-564,773-776`. Cliques efetivos e impacto financeiro [nao verificado].
- **MEDIR** — corrigir a ambiguidade do roteamento existente, teto proposto de uma fatia e uma volta. `app/chamados/views.py:245-250`, `app/chamados/urls.py:12,15`. Sem dependência de juiz ou célula no trecho proposto. Cura de links legados externos [nao verificado].

O parent recebeu a estratégia da sonda com sentinela na autorização, interrompendo a execução antes de qualquer chamada GLPI. `app/chamados/views.py:38-41,252,271-275`.

## 23/12 05:37 · sessao a422a1478e20 · - · - · origem=Ronald (tmux)

**Painel — MEDIR.**

- Defeito presente. O `replaceChild` substitui a linha sem reaplicar filtros. O fragmento perde `data-filtered` e `display:none`, expondo novamente a linha. `app/static/js/live-cell.js:50–51`, `app/templates/colaboradores/partials/_ps_linha.html:1–2`, `app/templates/colaboradores/partials/painel_situacional.html:129–144`.
- Há cura equivalente para lotes HTMX, preservando a página atual. Reaproveitar `__painelFiltroApply` após o refresh da linha. `app/templates/colaboradores/partials/painel_situacional.html:114–122`.
- Universo potencial atual mensurável por `colaboradores_em_operacao().select_related('empresa')`, mesma consulta da tela, agrupando pela competência de `janela_atual(hoje, c.empresa)[1]`. Casos reais, pessoas atingidas e dias dependem do filtro local, visibilidade e momento do refresh [nao verificado]. `app/colaboradores/views.py:2806,2992`, `app/colaboradores/queries.py:50–65`, `app/ponto/janelas.py:72–75`, `app/static/js/live-cell.js:29–32,58–63`.
- Saída na lista existente, saldo registrado na ESMERIL. Correção proposta restrita à apresentação e teto de uma volta UI. `app/docs/BACKLOG.md:1066`, `app/templates/colaboradores/partials/painel_situacional.html:114–122`.

## 23/12 05:32 · sessao 4b6a01add1bf · ORDEM-CADASTRO-CELULA · leitura · origem=Code

RESUMO: achado | proximo: construtor | onde: app/chamados/models.py:416

# BRIEF FINAL — ORDEM-CADASTRO-CELULA, fatia 3, K1

**DECIDIDO PELA LEI L-001, L-007 e pelo CORTE-LU2-06-PAGA: reduzir a m11 ao cadastro da competência paga fora do sistema, completar seus consumidores e certificar o resultado.** `app/docs/LEIS.md:59,65`, `app/docs/CORTES.md:702`.

**Teto: uma construção e um verificador.** A m11 encerrou sem pouso, e K1 recebeu as três pendências do verificador. `app/docs/RELATO.md:2115`, `app/docs/BACKLOG.md:2231`.

## 1. Reaproveitamento da m11 — MENOS-E-MAIS

**Reaproveitar a m11 inteira seria incorreto.** A cópia contém trabalho aproveitável, mas também mecanismos dispensáveis para o corte atual. `CLAUDE.md:179-184,255-283`.

### Aproveitar

| Componente | Onde |
|---|---|
| Cadastro por empresa, mês e ano, com unicidade da marca ativa | `app/folha/models.py:77-104` |
| Tela administrativa de marcação e desfazimento | `app/folha/admin.py:8-56` |
| Escritor único, transação por empresa e auditoria estrita | `app/folha/services/competencia_paga.py:101-145` |
| K10 individual e em lote, delegando a entrega ao K6 | `app/folha/services/competencia_paga.py:23-70` |
| K9 reconhecendo pagamento externo | `app/folha/export.py:711-742` |
| Cadastro declarado na família de escritores | `app/core/portas.py:78,512` |
| Migration com unicidade e preservação do histórico | `app/folha/migrations/0014_competenciapagaforadosistema.py:7-95` |

### Retirar do recorte

- `carregar_competencias_pagas.py`, manifesto JSON, `--apply`, `--reverter`, UUID `carga_id` e testes exclusivos da carga. O corte manda cadastrar e desfazer pela tela, **nada por shell**. `app/docs/CORTES.md:702`, `app/folha/management/commands/carregar_competencias_pagas.py:59-159`, `app/folha/models.py:90`.
- A inscrição desse comando em `FORA_DE_PIPELINE`. A retirada pertence à sessão. `app/config/crons.py:825-831`, `CLAUDE.md:331-333`.
- A normalização geral de `apesar_da_lavra` e as alterações nos comandos de retificação que tratam desse outro problema. `app/ponto/portas/celula.py:140,175,735,956,1395`, `app/ponto/portas/regen_exportada.py:95`, `app/ponto/management/commands/aplicar_col900.py:149`, `app/colaboradores/management/commands/corrigir_escala_retroativa.py:62`.
- A releitura instrumental da empresa na geração do TXT e a ampliação de otimizações de vigência para leitores alheios ao K1. Conservar somente a alimentação necessária ao K10 em lote, com a eleição já estabelecida pelo K6. `app/folha/views.py:164`, `app/folha/haiku_export.py:69`, `app/folha/services/vigia_txt.py:215,300`, `app/folha/models.py:234-264`.
- A ampliação das travas do publicador, fechamento, reata e regeneração. A ocorrência efetiva que justificaria essa construção permanece [nao verificado]. `app/docs/BACKLOG.md:2231`, `app/docs/RELATO.md:187`.

A cobertura histórica continua devida para competências anteriores a 09/2026 de todas as empresas, além da 10/2026 das empresas 2, 3 e 4. O ato de cadastro será pela tela. A primeira competência histórica existente no acervo [nao verificado]. `app/docs/PROMPTS.md:2416`, `app/docs/BACKLOG.md:2566`, `app/docs/CORTES.md:702`.

### Falta

- Completar o portão da espinha e da cobrança, inclusive o destino dos chamados.
- Ligar o marco `paga` ao K10.
- Eliminar as consultas duplicadas do C11 e do F1.
- Registrar formalmente o K10.
- Refazer o RED comportamental e a medida exigida pelo corte.

`app/chamados/models.py:416`, `app/chamados/services/fio.py:1143,1740`, `app/chamados/views_cobrar.py:109-115`, `app/ponto/services/fechamento.py:1926-1928`, `app/escala/services/cadastro_realidade.py:647`, `app/ponto/management/commands/materializar_turnos.py:38-44`, `app/docs/RELATO.md:2115`.

## 2. Portão LU2-06 — censo da cobrança

| Sítio | Estado da cópia e construção exigida |
|---|---|
| `app/chamados/models.py:401-424` | `_vivas_entre` ainda consulta K6. Deve reconhecer K10 ao decidir se uma pergunta viva segura o fechamento do chamado. |
| `app/chamados/services/fio.py:1141-1154` | A costura ainda distingue competência aberta pelo K6. Migrar a fronteira para K10. |
| `app/chamados/services/fio.py:1730-1740` | O veto de competência ainda compõe janela + K6. Migrar a pergunta de pagamento, preservando o retorno `None` por data desconhecida. |
| `app/chamados/services/vigia_fio.py:839-861` | A composição compartilhada ainda chama exclusivamente `competencia_entregue`. É a origem comum da lacuna da espinha. |
| `app/chamados/services/cobranca_folha.py:39-72` | **Já lê K10.** Distingue `exportada`, `paga_fora` e `sem_data`, com cache por tripla. |
| `app/chamados/views_cobrar.py:24-57` | A cobrança individual envia push e grava ocorrência sem consultar a competência paga. Deve consumir a regra comum. |
| `app/chamados/views_cobrar.py:61-139` | Prévia e envio em massa já usam `muda_a_folha`. Falta expor `paga_fora` nos retornos e informar o destino. |
| `app/chamados/services/verbos.py:30-62` | A partição dos verbos independe do pagamento. A seleção efetivamente cobrável deve consultar a regra comum, preservando os demais verbos. |
| `app/templates/chamados/painel_gestao.html:64-74` | Exibir na prévia o motivo e o destino das exclusões. |
| `app/chamados/services/tarefa_do_dia.py:612-639` | O ramo automático ainda alimenta as competências exportadas pelo K6. Deve reconhecer a marca externa. |
| `app/chamados/reconciliador.py:920-943` | A fronteira de encaminhamento ao DP ainda lê a composição de entrega. |
| `app/chamados/services/fabrica_da_celula.py:225-233,245-246` | O limbo que vai à Pauta DP consulta a mesma composição. |
| `app/chamados/services/disputa_emissao.py:1224-1231,2150-2151` | As fronteiras automáticas de emissão ainda leem a entrega. Preservar o ramo específico da guarda em `:2138-2147`. |
| `app/chamados/services/vigia_fio.py:811-835` | A medida do dono precisa distinguir pagamento externo e entrega por TXT. |

### Destino do chamado

O chamado excluído da cobrança deve continuar identificável por PK, colaborador, empresa, competência, dia, origem e motivo da exclusão, com encaminhamento ao DP pela saída que a regra já determina. Para a pergunta ressuscitada, observar o corte posterior RESPOSTAS-1711-1120, inclusive a tarefa de responder que já pertence ao colaborador. `app/chamados/models.py:372-374`, `app/chamados/reconciliador.py:920-924`, `app/docs/PROMPTS.md:2472`, `app/docs/RELATO.md:17335`.

A lista textual ao DP serve ao passivo da competência paga. Preservar os registros e as portas existentes de encaminhamento. A marca não autoriza encerramento indiscriminado, arquivamento ou criação de uma pauta individual por chamado. `app/docs/CORTES.md:719`, `app/docs/LEIS.md:124,127`, `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:131-144`.

Preservar também a distinção entre sem data, aberta e paga. O vigia e as fronteiras da espinha já possuem tratamentos particulares para `None`. `app/chamados/services/vigia_fio.py:839-861`, `app/chamados/models.py:416`, `app/chamados/services/fio.py:1738-1740`.

## 3. Invariantes financeiras

| Invariante | Prova por leitura |
|---|---|
| A marca preserva o gravado | `marcar` e `desfazer` escrevem o cadastro e sua auditoria. `app/folha/services/competencia_paga.py:101-145`. |
| Guarda da 09 | `GUARDA_COMPETENCIA` contém a 09/2026 e a proteção depende da exportação vigente. `app/ponto/services/fechamento.py:39-55,1945-1957`. |
| Recálculo protegido | A guarda é consultada e reconfirmada sob as travas existentes. `app/ponto/services/fechamento.py:782-810,1122-1156`. |
| Hash do TXT | O hash deriva do conteúdo. A invalidação altera os campos de invalidação e substituição. `app/folha/export.py:553-581`, `app/folha/models.py:174-220`. |
| Vigência do TXT | K6 elege o registro vigente e recusa o último revogado sem substituto. `app/folha/export.py:670-708`, `app/folha/models.py:152-169`. |
| Recálculo permitido da 10 | GUARDA-10-B autoriza o recálculo, com diferença entregue ao DP. `app/docs/PROMPTS.md:2967,2970`, `app/ponto/tests/test_guarda_10_b.py:152-167`. |

### Decisão sobre os três predicados

- **K6:** TXT vigente e válido. `app/folha/export.py:670-708`.
- **K10:** K6 ou marca externa ativa da tripla. `app/folha/services/competencia_paga.py:37-70`.
- **K9:** K10 ou holerite publicado do próprio colaborador. `app/folha/export.py:711-742`.

O marco visual `marcos['paga']` deve consultar **K10**, conforme P3. A m11 ainda o calcula pela existência de holerite publicado. A evidência de holerite da empresa deve continuar disponível ao F1, separadamente, utilizando a consulta existente. `app/docs/RELATO-ARQUIVO.md:45711`, `app/ponto/services/fechamento.py:1905-1931`, `app/ponto/management/commands/materializar_turnos.py:37-48`.

A preservação efetiva dos hashes e do gravado de produção permanece [nao verificado].

## 4. Registro do juiz

**Juiz novo = 1, K10, `competencia_ja_paga`.**

O registro da família fechamento termina hoje no K9. `app/core/juizes.py:328-363`.

A autorização literal existe em `app/docs/PROMPTS.md:2328`.

> corte Ronald: juiz competencia_ja_paga nasce

A busca pela frase literal em `app/docs/CORTES.md` não a encontrou. O selo consulta especificamente CORTES e exige esse registro. `CLAUDE.md:74-76`, `bin/tests/test_juiz_novo_tem_corte.sh:27-44`.

O BACKLOG já determina registrar essa autorização literal no pouso. Cabe efetuá-lo pelo rito existente. `app/docs/BACKLOG.md:2566`.

## 5. RED por comportamento

O RED anterior é inválido. Os três módulos falharam ao importar o modelo introduzido pela própria construção, em vez de executar a regra. `app/folha/tests/test_competencia_ja_paga.py:23-24`, `app/folha/tests/test_competencia_paga_lote2.py:16-18`, `app/folha/tests/test_consumidores_competencia_paga.py:22`, `app/docs/RELATO.md:2107,2115`. O traceback é confirmado pelo anexo x_5.

### Forma obrigatória

Os módulos de teste devem carregar na base anterior à m11. Usar a porta administrativa existente, o cliente HTTP, as fixtures antigas e `LogAuditoria`. A ausência do cadastro deve produzir uma asserção de comportamento, sem `ImportError`, `NoReverseMatch` ou erro de tabela. `app/config/urls.py:24`, `CLAUDE.md:22-23`.

Nos REDs isolados de consumidores, oferecer a resposta externa por dublê da fonte nova em memória, conservando a execução real do consumidor antigo e do K6. Na integração, repetir os casos com cadastro físico pela tela. `app/chamados/tests/test_e3_c8b_sem_banco.py:477-555`.

### Casos

Cada operação indicada constitui um caso independente.

| RED | Cadastro e chamada de porta existente | Resposta exigida pela regra |
|---|---|---|
| R1 | Admin autorizado consulta `admin:index` | Cadastro acessível pela tela. `app/config/urls.py:24`, `app/docs/CORTES.md:702`. |
| R2 | E2, 10/2026, sem TXT ou holerite. POST pelo admin | K9 devolve `paga_fora_do_sistema`; auditoria identifica ator, tripla, motivo e antes/depois. `app/folha/export.py:711-742`, `app/folha/services/competencia_paga.py:101-121`. |
| R3 | Marca ativa. Segundo ato pela tela de cadastro e posterior desfazimento | Uma marca ativa, uma trilha de cada ato efetivo, registro histórico preservado e K9 volta a aberta. `app/folha/admin.py:24-56`, `app/folha/services/competencia_paga.py:110-145`. |
| R4 | Marca externa sem TXT. Chamar `_competencias_exportadas` | Janela da competência aparece entre as protegidas. `app/ponto/management/commands/gerar_celulas.py:154-191`. |
| R5a–c | Célula alterável, marca ativa. Chamar separadamente `regenerar_celulas_dia`, `editar_dia` e `reverter_regeneracao_dia` | Retornos `0`, `barrada`, `False`, respectivamente, com foto integral preservada. `app/ponto/portas/celula.py:267-357,732-788,1392-1448`. |
| R6 | Chamado com dia conhecido em competência marcada. Chamar `muda_a_folha` | `False`, fonte `paga_fora`, chamada única por tripla no lote. `app/chamados/services/cobranca_folha.py:39-72`. |
| R7a–c | Chamado elegível à cobrança, competência marcada. Chamar prévia, envio em massa e cobrança individual | Exclusão informada com destino identificável, zero push e zero ocorrência de cobrança desse chamado. `app/chamados/views_cobrar.py:24-139`. |
| R8 | Pergunta viva ancorada, competência marcada. Chamar `ch.reconciliar()` | A viva paga não segura o fechamento quando satisfeitas as demais condições, com destino DP. `app/chamados/tests/test_o261e_f1_porta_encerramento.py:47-119`. |
| R9a–b | Âncora e destino terminal em competência marcada. Chamar costura e veto de competência | Resposta correspondente à competência paga, mantendo as demais condições da costura. `app/chamados/services/fio.py:1141-1154,1730-1740`. |
| R10 | Dia em competência marcada. Chamar a carga da tarefa | O conjunto automático reconhece a competência paga. `app/chamados/services/tarefa_do_dia.py:612-639`. |
| R11a–b | Anterior marcada. Chamar seleção de competências e contador da Central HE | Anterior paga sai da seleção. Corrente paga sai dos atalhos de cobrança de HE. `app/ponto/services/he_pendente_lavrado.py:330-346`, `app/ponto/services/gestao_he.py:459-524`. |
| R12a–c | Ponta pequena elegível, competência marcada. Chamar leitura, dry-run e porta de escrita | Veto pela competência paga, zero decisão automática. `app/ponto/services/ponta_pequena.py:44-66`, `app/ponto/portas/he.py:317-398`. |
| R13 | Evento de célula elegível com marca externa. Chamar consumidor do outbox | Evento processado sem decisão automática indevida. `app/folha/tests/test_consumidores_competencia_paga.py:179-233`. |
| R14 | Abandono cuja falta adicional cai na competência marcada. Chamar command existente | Apenas o alcance adicional é vetado. `app/ponto/management/commands/marcar_abandono_provisorio.py:92-105`. |
| R15a–b | Beco C11 em competência paga. Chamar seleção da reata e encaminhamento existente à Pauta DP | Reata exclui a paga; DP recebe o caso pela competência paga, com fonte correta. `app/escala/services/cadastro_realidade.py:621-650`, `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:98-144`. |
| R16a–b | TXT vigente sozinho; holerite publicado sozinho. Chamar `marcos_da_competencia` | Respectivamente `paga=True` e `paga=False`. K9 individual continua verdadeiro quando há holerite próprio. `app/docs/RELATO-ARQUIVO.md:45711`, `app/ponto/services/fechamento.py:1905-1931`. |
| R17 | Marca externa sem TXT ou holerite. Chamar `materializar_turnos` | Recusa declarada por pagamento externo, zero chamada a `recompute_turnos`. `app/ponto/management/commands/materializar_turnos.py:27-48`. |

Para R2–R17, a preparação pela tela deve tolerar a ausência da marca na BASE e prosseguir até a asserção da resposta da porta antiga, quando aplicável. Testes específicos das entidades novas complementam a certificação no VERDE. A execução desses REDs permanece [nao verificado]. [nao verificado]

### Controles

- TXT vigente, revogado, substituto e empate de vigência. `app/folha/tests/test_k6_competencia_entregue.py:60-85`.
- Outra empresa, outro mês, outro ano, marca desfeita e janela de empresa diferente de 21. `app/folha/tests/test_competencia_ja_paga.py:158-231`.
- Holerite próprio publicado, holerite de outra pessoa e lote sem publicação. `app/ponto/tests/test_contract_competencia_lavrada.py:35-96`.
- Cobrança legítima, um push por pessoa, filtro de área e throttle diário. `app/chamados/views_cobrar.py:78-139`.
- Decisão humana de HE permitida nas condições existentes. `app/folha/tests/test_consumidores_competencia_paga.py:166-175`.
- Idempotência da Pauta existente e identificação por PK, preservando o comportamento do vivo. `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:125-144`, `app/docs/RELATO.md:187`.
- Falha da auditoria reverte o ato; marcação e desfazimento travam somente a empresa da marca. `app/folha/tests/test_competencia_ja_paga.py:269-315,541-558`.
- Guarda da 09, hash íntegro, recálculo da 10 e preservação do gravado ao cadastrar. `app/ponto/tests/test_guarda_10_b.py:152-167`, `app/folha/tests/test_txt_invalidado_com_trilha.py:56-68`.

### Mutantes

| Mutante | Caso que o mata |
|---|---|
| K10 ignora a marca externa | R2, R6, R16–R17 |
| Marca inativa continua valendo | R3 |
| Chave perde empresa, mês ou ano | R2 com os controles de isolamento |
| Desfazimento apaga o histórico ou duplica trilha | R3 |
| Escrita direta pelo admin ou auditoria fora da transação | Controles do escritor e auditoria |
| K9 consulta só K6; enumerador esquece a marca | R4, R5a–c |
| Prévia ou envio individual ignora K10 | R7a–c |
| Exclusão sem destino ou sem contador | R7a–c, R8 |
| Costura, reconciliação ou veto continuam exclusivos do K6 | R8, R9a–b |
| Tarefa automática continua exclusiva do K6 | R10 |
| Anterior paga entra no retrato HE | R11a–b |
| Leitura veta, mas porta de escrita permite recusa automática | R12a–c, R13 |
| Abandono ignora K10 no alcance adicional | R14 |
| Reata ignora competência paga ou Pauta imputa por nome | R15a–b e controle de identificação |
| Marco `paga` continua derivado de holerite | R16a–b |
| Backfill ignora pagamento externo | R17 |
| Marca externa vira veto do recálculo da 10 | Controle GUARDA-10-B |

Referências das autoridades e respostas são as dos respectivos casos acima. Resultado dos mutantes nesta nova fatia [nao verificado].

## 6. Contrato do construtor

**ARQUIVOS:**

```text
app/folha/models.py
app/folha/migrations/0014_competenciapagaforadosistema.py
app/folha/admin.py
app/folha/services/competencia_paga.py
app/folha/management/commands/carregar_competencias_pagas.py
app/core/portas.py
app/core/censo_escritas.py
app/core/juizes.py
app/folha/export.py
app/chamados/models.py
app/chamados/services/fio.py
app/chamados/services/vigia_fio.py
app/chamados/services/cobranca_folha.py
app/chamados/services/tarefa_do_dia.py
app/chamados/reconciliador.py
app/chamados/services/fabrica_da_celula.py
app/chamados/services/disputa_emissao.py
app/chamados/views_cobrar.py
app/templates/chamados/painel_gestao.html
app/ponto/services/fechamento.py
app/ponto/services/he_pendente_lavrado.py
app/ponto/services/gestao_he.py
app/ponto/services/ponta_pequena.py
app/ponto/portas/he.py
app/ponto/management/commands/gerar_celulas.py
app/ponto/management/commands/materializar_turnos.py
app/ponto/management/commands/marcar_abandono_provisorio.py
app/escala/services/cadastro_realidade.py
app/pautas/management/commands/pauta_folga_nao_definida_exportada.py
app/templates/relatorios/index.html
app/folha/tests/test_competencia_ja_paga.py
app/folha/tests/test_consumidores_competencia_paga.py
app/folha/tests/test_competencia_paga_lote2.py
app/folha/tests/test_chokepoint_folha_gate.py
app/chamados/tests/test_atalho_he_na_central.py
app/chamados/tests/test_cobrar_so_o_que_muda_a_folha.py
app/ponto/tests/test_marco_da_competencia.py
app/docs/CORTES.md
```

A lista delimita o núcleo de K1. A retirada dos deltas excedentes identificados na seção 1 integra o recorte da m11, juntamente com seus respectivos ajustes de testes. `CLAUDE.md:29,179-184`. [nao verificado]

**leitores:**

```text
app/folha/services/competencia_paga.py:23-70
app/folha/export.py:670-742
app/ponto/services/fechamento.py:1880-1957
app/ponto/management/commands/gerar_celulas.py:154-218
app/ponto/management/commands/materializar_turnos.py:27-48
app/ponto/services/he_pendente_lavrado.py:330-346
app/ponto/services/gestao_he.py:459-524
app/ponto/services/ponta_pequena.py:44-66
app/ponto/portas/he.py:385-398
app/ponto/management/commands/marcar_abandono_provisorio.py:92-105
app/escala/services/cadastro_realidade.py:621-650
app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:98-144
```

Acrescentam-se os leitores de cobrança e espinha enumerados integralmente na seção 2.

**escritores:**

```text
app/folha/admin.py:48-56
app/folha/services/competencia_paga.py:101-121
app/folha/services/competencia_paga.py:124-145
app/core/observ.py:138-154
app/core/portas.py:512
app/chamados/services/fecho_runtime.py:95-143
app/chamados/services/nota.py:75
app/pautas/management/commands/pauta_folga_nao_definida_ex

[truncado em 20000 de 24806 caracteres]

## 23/12 05:30 · sessao 6144036a7b88 · - · - · origem=Ronald (tmux)

**Lei e recorte conferidos.**

- K10 é autoridade nova para o registro, que termina em K9. A frase literal de nascimento existe em `app/docs/PROMPTS.md:2328`, mas está ausente do CORTES.md. O selo consulta exclusivamente CORTES.md. O registro da autorização já recebida é pendência expressamente prevista para a integração, sem necessidade de nova autorização. `app/core/juizes.py:180-188,328-363`, `bin/tests/test_juiz_novo_tem_corte.sh:27-44`, `app/docs/BACKLOG.md:2566`, `app/docs/RELATO.md:6268`.

- O cadastro histórico abrange todas as empresas até 08/2026, mais outubro das empresas 2, 3 e 4. Os atos de cadastrar e desfazer devem ocorrer pela tela, conforme o corte literal. O comando, manifesto, carga_id e testes exclusivos de carga são excedentes. A retirada da entrada do comando em crons.py cabe à sessão. `app/docs/PROMPTS.md:2416`, `app/docs/CORTES.md:702`, `app/config/crons.py:825-831`, `CLAUDE.md:331-333`. Primeiro mês do acervo efetivo [nao verificado].

- O corte reduzido anterior preservava os dez consumidores, F1 e B4, sem introduzir as demais travas. O cadastro só pode pousar acompanhado da migração dos consumidores. As redundâncias de C11/F1 e o portão LU2-06 continuam pendentes. `app/docs/RELATO.md:187,2083,2115,2607,2618`, `app/docs/PROMPTS.md:4149`.

- A saída para o DP pode ser textual, identificada por PK e colNNN, sem escrita. Para ressuscitadas vale a lei posterior, distinguindo a tarefa existente do colaborador, silêncio decidido em aberta para o admin, e entregue ou paga fora para o DP. A pauta individual nova saiu expressamente do escopo anterior. `app/docs/CORTES.md:719`, `app/docs/RELATO.md:17335-17338,6735`, `app/docs/PROMPTS.md:2472`.

- O marco `paga` precisa consumir K10, com preservação da evidência independente de holerite publicado. A falta dessa ligação já foi bloqueio em verificação anterior. `app/docs/RELATO.md:6258,6485`, `app/ponto/services/fechamento.py:1905-1931`, `app/ponto/tests/test_marco_da_competencia.py:53-83`.

- MENOS-E-MAIS, teto e proteção do dinheiro impõem escopo mínimo, RED válido, prova e verificador. `CLAUDE.md:165-184,255-283`, `app/docs/LEIS.md:59-69,110,124,140,160-161`. O padrão registrado é `juiz unico`. `app/docs/GLOSSARIO.md:12`, `app/docs/BACKLOG.md:2566`.

**Perguntas de lei — 0.** O registro literal do K10 e a medida de sombra são portões pendentes, ambos com instrução existente. `app/docs/BACKLOG.md:2566`, `app/docs/CORTES.md:702`.

## 23/12 05:29 · sessao 2702424931f4 · - · - · origem=Ronald (tmux)

**Portão LU2-06 incompleto.**

- A espinha ainda consulta K6 em `app/chamados/models.py:416`, `app/chamados/services/fio.py:1143,1740`, pela composição de `app/chamados/services/vigia_fio.py:839-861`.
- `muda_a_folha` já consulta K10 e conta `paga_fora` por tripla. `app/chamados/services/cobranca_folha.py:39-72`.
- A cobrança individual carece da guarda, e a cobrança em massa omite `paga_fora` dos retornos. `app/chamados/views_cobrar.py:24-57,82-115,137-139`.
- O destino declarado é Pauta DP sem cobrança, preservando os registros. `app/chamados/models.py:372-374`, `app/chamados/reconciliador.py:920-924`, `app/chamados/services/vigia_fio.py:811-815`. A porta existente que oferece precedente de escrita idempotente por competência é `app/chamados/services/fecho_runtime.py:95-143`.

**RED pela regra.** Reutilizar a fixture anterior à m11, com K6 real falso e marca externa oferecida por dublê da fonte K10. Chamar `ch.reconciliar()` e exigir sucesso, status resolvido e destino registrado, além da variante de `reapontar_resolvedora` com controle de aberta. `app/chamados/tests/test_o261e_f1_porta_encerramento.py:47-119,354-363`. A base ignora a fonte externa e a asserção de comportamento deve falhar. Execução [nao verificado].

Demais consumidores e controles foram encaminhados ao agente principal com os respectivos arquivos e linhas.

## 23/12 05:29 · sessao 53aa989717a8 · - · - · origem=Ronald (tmux)

- **P3 exige exatamente K10 no marco `paga`.** O registro literal diz “marcos['paga'] pergunta a _K10 [...] so relatorio”. Holerite publicado continua autoridade independente para K9 e para o veto do F1. `app/docs/RELATO-ARQUIVO.md:45711`, `app/docs/RELATO.md:12243`, `app/folha/export.py:711-742`, `app/ponto/management/commands/materializar_turnos.py:37-48`.
- **GUARDA-10-B:** apenas 09 consta da guarda, condicionada a TXT vigente. A 10 continua recalculável, inclusive com TXT posterior. `app/ponto/services/fechamento.py:39-55,782-810,1122-1156,1945-1957`, `app/docs/PROMPTS.md:2967,3714`.
- **Gravado e hash:** marcação e desfazimento escrevem exclusivamente o cadastro e a auditoria. O TXT conserva conteúdo e hash inclusive ao ser invalidado. `app/folha/services/competencia_paga.py:101-145`, `app/folha/models.py:174-220`, `app/folha/export.py:570-581`. Preservação efetiva da produção [nao verificado].
- **RED discriminante na base:** holerite publicado sozinho, sem TXT, deve dar `marcos['paga'] == False`, K9 individual verdadeiro e F1 barrado. Outro caso com TXT vigente sozinho deve dar `paga == True`, `exportada == True`. Ambos chamam portas antigas e dispensam importação do modelo novo. `app/docs/RELATO-ARQUIVO.md:45711`, `app/ponto/tests/test_marco_da_competencia.py:51-83`, `app/ponto/tests/test_materializar_turnos.py:143-215`.
- Controles existentes de hash e guarda em `app/ponto/tests/test_previsto_zerado_sem_guarda.py:103-124`, `app/folha/tests/test_txt_invalidado_com_trilha.py:56-68`, `app/ponto/tests/test_guarda_10_b.py:152-167`.

## 23/12 05:28 · sessao 0db876dcad50 · FILA-LIVRE · leitura · origem=Code

RESUMO: achado | proximo: sonda REABERTURA-QUE-A-PORTA-RECUSA | onde: app/docs/BACKLOG.md:2248

**Vaga vazia por falta de obra que já tenha passado pela ENTRADA-DE-OBRA.** A melhor candidata para medir agora é a REABERTURA-QUE-A-PORTA-RECUSA. O defeito permanece no código e há uma medida histórica de 119 cartões afetados. Falta contar colaboradores distintos. `CLAUDE.md:255`, `app/docs/BACKLOG.md:2248`, `app/docs/RELATO.md:16260`.

A varredura considerou o bloco OBRAS até seu delimitador atual, na linha 3023. `app/docs/BACKLOG.md:729`, `app/docs/BACKLOG.md:3023`, `.claude/skills/fila-e-dossie/SKILL.md:25`.

## 1. Descartes relevantes

| Obra | Motivo |
|---|---|
| PORTA-DO-ADMIN-NA-PERGUNTA-VENCIDA | Espera decisão de lei. `BACKLOG.md:789` |
| SILENCIO-VENCIDO-VOLTA | Espera QUARENTENA. `BACKLOG.md:928` |
| RECONCILIAR-SEM-GATILHO | 112 chamados, emissor responsável ainda desconhecido, somente registro autorizado. `BACKLOG.md:943` |
| F1C4-3-NONE-LEITORES | Um colaborador, 30 dias, saída pelo cadastro. `BACKLOG.md:1083` |
| FOLGA-TRABALHADA-RESOLVE | Espera DIA e COMPETENCIA-PAGA, toca veredito_celula.py. `BACKLOG.md:1165` |
| VETO-ATO-HUMANO-MOSTRA-E-TRILHA | Dois colaboradores, nenhuma reabertura em dia vetado. `BACKLOG.md:1180` |
| E2-EMISSORES-FATOS-DO-DIA | Quatro pessoas, oito faltas, lista ao DP. `BACKLOG.md:1232` |
| CONTRATO-20-E2-QUAL-ATO | Continua subordinada à O-OUTBOX. `BACKLOG.md:1240` |
| PAR-NAO-ADJACENTE | Espera INTERVALO. `BACKLOG.md:1378` |
| O38 | Fechada em 21/12, pouso `a682f237e`. `BACKLOG.md:1511` |
| O50-CELULA-APOS-DESLIGAMENTO | Fechada em 23/12, quatro colaboradores na lista do DP. `BACKLOG.md:1525` |
| INTERVALO-DECLARADO | Consome o julgamento do intervalo e da célula. `BACKLOG.md:1716` |
| Q-VIVAS-LEITORES-SEM-JUIZ | Janela pousada. Saldo inclui o escritor veredito_celula.py. `BACKLOG.md:1734`, `RELATO.md:945` |
| INTERMITENTE-K-FORA-DO-DNA | Depende do DNA da célula e do ESPELHO-VERDADE. `BACKLOG.md:1740` |
| FURO-APURADO-FALSE-EM-VEZ-DE-NONE | Encerrada hoje, conforme dado fornecido. `BACKLOG.md:1868` |
| ORACULO-RECUSA-LINHA-SO-FOLGA | Toca dia_pago.py. `BACKLOG.md:1924` |
| LOTE-VAZA-ENTRE-COLABS | Toca fechamento.py. `BACKLOG.md:1925` |
| DIA-ULTIMO-DIA-SALDO | Depende de medida e de novo `!`. `BACKLOG.md:1944` |
| DIA-GUARDA-E-PISO-SALDO | Espera decisões F e H. `BACKLOG.md:1945` |
| DIA-FILA-ABANDONO-COMPETENCIA | Fechada hoje, nove colaboradores, lista ao DP. `BACKLOG.md:1947` |
| ATA-X-TURNO-PAUSA | Espera julgamento da pausa pela DIA. `BACKLOG.md:1957`, `RELATO.md:1280` |
| FICHA-LE-O-CARIMBO | Consome célula da ORDEM-CADASTRO-CELULA. `BACKLOG.md:1982` |
| V3-ALIMENTACAO-VAZIA | Toca dia_pago.py e fechamento.py. `BACKLOG.md:2109` |
| MESA-BOTOES-CEGOS-SEM-TRATADOR | Cinco pessoas, entrada recusada. `RELATO.md:4745` |
| A-TELA-PARTE-2 | Espera FOLGA-TRABALHADA-RESOLVE. `BACKLOG.md:2202`, `RELATO.md:1280` |
| [nome]-VIEW-EMPRESAS-VISIVEIS | Zero pessoas expostas na medida registrada. `RELATO.md:4742` |
| P4-SYNC-FERIADO | Espera ORDEM-CADASTRO-CELULA. `BACKLOG.md:2230`, `BACKLOG.md:2232` |
| ORDEM-CREDENCIAL | Espera corte de ordem do Ronald. `BACKLOG.md:2233` |
| AUSENCIA-UMA-VIGENTE | Consome a conta de faltas do fechamento em voo, passivo exportado exige `!`. `BACKLOG.md:2300`, `app/ponto/services/fechamento.py:1177` |
| ESMERIL-SEM-DIAS-PREVISTOS | Toca fechamento.py e regen_exportada.py. `BACKLOG.md:2322` |
| UI-RESCISAO-UNIVERSO-FM | Depende do juiz do universo da competência. `BACKLOG.md:2424` |
| E4C-F5-L130-DUPLO | Toca validacao.py. `BACKLOG.md:2441` |
| LOGIN-PUBLICO-HERDA-SESSAO | Entrada recusada em 19/12, alcance máximo de oito respostas 403. `RELATO.md:4729` |
| APP-LE-PROXIMA-BATIDA | Espera próxima versão Android/iOS. `BACKLOG.md:2543` |
| ABSOLVIDA-PELA-FOLGA | Fechada hoje, passivo destinado ao DP e admin. `BACKLOG.md:2765` |
| PWA-FILA-OFFLINE-400 | Espera corte sobre o desfecho visível da reconexão. `BACKLOG.md:2822` |
| JV1-MERGE-FILA | Toca fechamento.py. `BACKLOG.md:2853` |
| CELULA-TRILHA-QUE-FALHA-ENGOLIDA | Toca portas/celula.py. `BACKLOG.md:2977` |
| GRADE-FONTE-EM-DADOS | Moratória de instrumento. `BACKLOG.md:2429` |
| V6-FURO-OUTPUT | Moratória de instrumento. `BACKLOG.md:2477` |
| LOTE-CONHECE-A-IRMA | Pousada em 22/12. `BACKLOG.md:2961` |

## 2. Candidatas restantes, em ordem de efeito para o usuário

### 1. REABERTURA-QUE-A-PORTA-RECUSA

`app/docs/BACKLOG.md:2248`

1. **Erra hoje? Sim.** O formulário é oferecido para cartão sem disputa própria reabrível. O POST devolve «Nenhuma disputa fechada neste chamado para reabrir». `app/chamados/services/fio.py:606`, `app/templates/chamados/partials/modal_fio.html:429`, `app/chamados/services/acoes_disputa.py:286`.
2. **Alcance:** 119 cartões entre 38.821, na sombra de 23/11. Colaboradores, dias e minutos [nao verificado]. `app/docs/RELATO.md:16260`.
3. **Saída simples:** o montador já conhece o alvo da porta. Pode corrigir a oferta pelo campo existente, conforme aval A9. `app/chamados/services/fio.py:606`, `app/docs/PROMPTS.md:2859`.
4. **Juiz em obra:** a correção proposta fica na apresentação e usa o eleitor existente. `app/chamados/services/fio.py:197`.
5. **Teto proposto:** uma fatia, uma volta. [nao verificado]

### 2. BO-ROTULO-RF2-FILA-DO-VERIF-I5 — colisão GLPI

`app/docs/BACKLOG.md:2529`

1. **Erra hoje? Sim.** O endereço de um ticket GLPI redireciona para um chamado interno quando os números coincidem. Há links reais que chegam por essa rota. `app/chamados/views.py:244`, `app/templates/chamados/fio_colaborador.html:291`.
2. **Alcance:** colaboradores, dias e minutos [nao verificado].
3. **Saída simples:** corrigir a identificação do destino na rota existente. `app/chamados/urls.py:12`, `app/chamados/urls.py:15`.
4. **Juiz em obra:** a correção proposta está no roteamento. `app/chamados/views.py:245`.
5. **Teto proposto:** uma fatia, uma volta. [nao verificado]

### 3. ESMERIL-LIVE-CELL-LINHA-REPROVADA

`app/docs/BACKLOG.md:1066`

1. **Erra hoje? Sim.** Atualizar uma linha do painel pode fazê-la reaparecer apesar do filtro selecionado. `app/static/js/live-cell.js:46`, `app/templates/colaboradores/partials/painel_situacional.html:114`.
2. **Alcance:** colaboradores, dias e minutos [nao verificado].
3. **Saída simples:** reaplicar o filtro existente depois da substituição. `app/templates/colaboradores/partials/painel_situacional.html:114`.
4. **Juiz em obra:** correção exclusivamente de apresentação. `app/static/js/live-cell.js:46`.
5. **Teto proposto:** uma volta de UI. [nao verificado]

### 4. DIA-FILA-HORA-DA-TENTATIVA-OFFLINE

`app/docs/BACKLOG.md:1952`

1. **Erra hoje? Sim, no contexto gravado.** As APIs colocam a hora da recepção em `hora_tentativa`, embora já tenham o instante efetivo. `app/api/views.py:631`, `app/api/views_core.py:620`, `app/api/views.py:750`.
2. **Alcance:** colaboradores, dias, minutos divergentes e consumo efetivo desse campo aninhado pela tela [nao verificado].
3. **Saída simples:** corrigir o preenchimento na origem. `app/api/views.py:631`, `app/api/views_core.py:620`.
4. **Juiz em obra:** a troca proposta da fonte do horário pode usar `ts_efetivo` já recebido pela rota. `app/api/views.py:752`.
5. **Teto proposto:** uma fatia, uma volta nas duas APIs. [nao verificado]

## 3. Sonda pronta — REABERTURA-QUE-A-PORTA-RECUSA

A sonda usa o montador real do modal administrativo, a autorização de ação e o eleitor que a porta consulta. Conta o universo inteiro, cartões afetados, colaboradores distintos, dias por competência e divergências entre o filtro e a regra da porta. `app/chamados/views.py:928`, `app/chamados/services/fio.py:197`, `app/chamados/utils.py:68`, `app/chamados/juizes.py:2651`.

Python destinado a `bin/sonda_leitura.sh <arquivo.py>`. Disponível abaixo para execução externa. Execução e resultados [nao verificado]. `bin/sonda_leitura.sh:56`.

```python
import logging
from collections import defaultdict, Counter
from django.contrib.auth import get_user_model
from django.db.models import Q

from colaboradores.models import Colaborador
from chamados.models import DisputaSupervisao
from chamados.services.fio import (
    montar_chamados_fio,
    disputa_fechada_da_reabertura_admin,
)
from chamados.utils import pode_agir_chamado
from chamados.juizes import competencia_do_chamado

logging.disable(logging.CRITICAL)


def medir():
    admins = list(
        get_user_model().objects.filter(is_active=True)
        .filter(Q(is_staff=True) | Q(groups__name="admin_ti"))
        .distinct()
    )
    totais = Counter()
    pessoas = Counter()
    dias = set()
    por_comp = defaultdict(Counter)
    pessoas_comp = defaultdict(set)
    dias_comp = defaultdict(set)

    colabs = (
        Colaborador.objects.filter(chamados__isnull=False)
        .distinct().select_related("empresa").order_by("pk")
    )

    for col in colabs.iterator(chunk_size=100):
        cartoes = list(montar_chamados_fio(col, com_explicacao=True))
        proprias = defaultdict(list)

        for d in DisputaSupervisao.objects.filter(
            chamado_id__in=[ch.pk for ch in cartoes],
            fechada_em__isnull=False,
        ):
            proprias[d.chamado_id].append(d)

        for ch in cartoes:
            totais["universo"] += 1

            oferece = (
                ch.disputa_obj is not None
                and not ch.disputa_obj.aberta
                and ch.reabertura_admin_visivel
                and ch.reaberturas_admin_do_formulario < 2
                and any(pode_agir_chamado(u, ch) for u in admins)
            )

            alvo = disputa_fechada_da_reabertura_admin(
                proprias[ch.pk]
            )
            defeito = oferece and alvo is None
            filtro = oferece and ch.disputa_da_reabertura_admin is None

            totais["formularios"] += int(oferece)
            totais["falso_positivo"] += int(filtro and not defeito)
            totais["falso_negativo"] += int(defeito and not filtro)

            if oferece and alvo is not None:
                totais["controle_com_alvo"] += 1

            if not defeito:
                continue

            totais["cartoes_afetados"] += 1
            pessoas[col.pk] += 1
            comp = competencia_do_chamado(ch)
            chave = f"{comp.ano}-{comp.mes:02d}" if comp else "sem_dia"

            por_comp[chave]["cartoes"] += 1
            pessoas_comp[chave].add(col.pk)

            if comp:
                dia = (col.pk, comp.dia)
                dias.add(dia)
                dias_comp[chave].add(dia)
            else:
                totais["cartoes_sem_dia"] += 1

    print("admins", len(admins))
    for chave, quantidade in sorted(totais.items()):
        print(chave, quantidade)

    print("colabs_distintos", len(pessoas))
    print("colab_dias_distintos", len(dias))

    for chave in sorted(por_comp):
        print(
            chave,
            "cartoes", por_comp[chave]["cartoes"],
            "colabs", len(pessoas_comp[chave]),
            "dias", len(dias_comp[chave]),
        )

    for pk, quantidade in sorted(pessoas.items()):
        print(f"col{pk:03d}", quantidade)


try:
    medir()
except Exception:
    print("erros", 1)
    raise SystemExit(1)
```

O contador de dias usa a competência do fato atribuída pelo juiz existente. Minutos financeiros e ocorrência efetiva de cliques recusados [nao verificado]. `app/chamados/juizes.py:2651`.

## 4. Linhas velhas do BACKLOG

| Linha | Fato |
|---|---|
| 1083 | F1C4-3 ainda diz aberta, entrada recusada em 20/12. `BACKLOG.md:1083` |
| 1525 | O50 ainda contém estado em construção, encerrada em 23/12. `BACKLOG.md:1525` |
| 1734 | Q-VIVAS ainda diz janela_colab em construção, pousada em 20/12. `RELATO.md:945` |
| 1868 | FURO-APURADO-FALSE ainda registrada, encerrada conforme dado fornecido. |
| 1886 | ORIGEM-DISPUTA-S84-RETRO pousada em 13/12. `RELATO.md:9579` |
| 2192 | MESA-BOTOES-CEGOS registrada, entrada recusada em 19/12. `RELATO.md:4745` |
| 2247 | E4C-F5-82-FALTA ainda aberta, pousada. `RELATO.md:11760` |
| 2755 | BO-ROTULO-FILA-DO-VERIF-RF2 ainda aberta, encerrada em 21/12. `RELATO.md:2350` |
| 2756 | BO-ROTULO-FILA-DO-LAUDO-J1 ainda em curso, pousada. `RELATO.md:2121` |
| 2944 | AVISO-ABONO-EM-DIA-TRABALHADO ainda diz fatia 2 aberta, ambas pousadas. `RELATO.md:887` |

**Decisão:** manter a vaga de construtor vazia e medir primeiro a REABERTURA-QUE-A-PORTA-RECUSA. A contagem histórica de cartões ainda não satisfaz a pergunta (2) da ENTRADA-DE-OBRA. `CLAUDE.md:263`, `app/docs/RELATO.md:16260`.

## 23/12 05:26 · sessao 1ed7695529fb · - · - · origem=Ronald (tmux)

### Trecho 1901–2400

A candidata mais delimitada do trecho é **REABERTURA-QUE-A-PORTA-RECUSA** (`app/docs/BACKLOG.md:2248`).

- Defeito confirmado. O montador oferece formulário administrativo mesmo sem disputa própria fechada, que a porta recusa. `app/chamados/services/fio.py:606–610`, `app/templates/chamados/partials/modal_fio.html:429`, `app/chamados/services/acoes_disputa.py:286–288`.
- Medida histórica de 23/11: 119 cartões entre 38.821, sem contagem de pessoas, dias ou minutos. `app/docs/RELATO.md:16260`.
- Pré-requisito F5 pousado. `app/docs/RELATO.md:11760`.
- Saída possível pela apresentação existente, ocultando a oferta impossível. Teto proposto de uma fatia e uma volta. [nao verificado]
- Sonda pela função `montar_chamados_fio(c, com_explicacao=True)`, usando `competencia_do_chamado` para agrupar fatos. `app/chamados/services/fio.py:544`, `app/chamados/juizes.py:2651`.

**AUSENCIA-UMA-VIGENTE** (`BACKLOG.md:2300`) ainda apresenta divergência entre soma de descontos e cobertura única. `app/folha/export.py:125–144`, `app/ponto/turnos.py:2872–2920`. Quatro pessoas, quatro dias, 2.820 minutos medidos historicamente na sombra, três dias em competências exportadas. `app/docs/RELATO-ARQUIVO.md:47619`. Pagamento errado efetivo e alcance atual [nao verificado]. A correção consome o mapa lido pelo fechamento em voo, e o passivo requer decisão expressa. `app/ponto/services/fechamento.py:1177`.

### Descartes relevantes

- ORACULO-RECUSA-LINHA-SO-FOLGA — toca `dia_pago.py`. `BACKLOG.md:1924`.
- DIA-FILA-ABANDONO-COMPETENCIA — encerrada 23/12, nove pessoas, lista ao DP. `BACKLOG.md:1947`.
- DIA-GUARDA-E-PISO-SALDO — espera decisão F/H. `BACKLOG.md:1945`.
- ATA-X-TURNO-PAUSA — registrada sem construtor, depende da pausa do juiz. `BACKLOG.md:1957`.
- V3-ALIMENTACAO-VAZIA — toca `dia_pago.py` e `fechamento.py`. `BACKLOG.md:2109`.
- MESA-BOTOES-CEGOS-SEM-TRATADOR — cinco pessoas, entrada recusada. `RELATO.md:4745`.
- [nome]-VIEW-EMPRESAS-VISIVEIS — nenhuma pessoa exposta. `RELATO.md:4742`.
- A-TELA-PARTE-2 — depende da FOLGA-TRABALHADA-RESOLVE, conforme anexo.
- ORDEM-CREDENCIAL — aguarda corte de ordem. `BACKLOG.md:2233`.
- ESMERIL-SEM-DIAS-PREVISTOS — toca `fechamento.py` e `regen_exportada.py`. `BACKLOG.md:2322`.

### Linhas velhas

| BACKLOG | Fato registrado |
|---:|---|
| 2156 | PORTA-CONFERE-TRAVA-C3 recusada pela entrada em `RELATO.md:4805`. |
| 2174 | A4-FILA-DO-OPUS recusada em `RELATO.md:4806`. |
| 2192 | MESA-BOTOES-CEGOS recusada em `RELATO.md:4745`. |
| 2225 | [nome]-VIEW recusada em `RELATO.md:4742`. |
| 2247 | E4C-F5-82-FALTA pousada em `RELATO.md:11760`. |
| 2311 | UI-PILULA-HE-CENTRAL-SALDO pousada em `RELATO.md:2657`. |

DIA-FILA-HORA-DA-TENTATIVA-OFFLINE está na linha `app/docs/BACKLOG.md:1952`.

## 23/12 05:24 · sessao a1e8d9a0ce88 · - · - · origem=Ronald (tmux)

Varredura do intervalo `app/docs/BACKLOG.md:1373–1900` concluída.

**Nenhuma vaga de construtor confirmada nesse trecho.** A medição independente que ainda pode valer é o saldo do Raio-X da Q-VIVAS.

- `app/chamados/services/raiox.py:65,155–160` ainda permite leitura sem confirmação pelo juiz. `app/chamados/services/verbos.py:34` utiliza esse caminho.
- A cobrança já consulta o juiz em `app/chamados/services/cobranca.py:242`.
- O escritor já consulta o juiz sob trava em `app/ponto/services/veredito_celula.py:217`.
- Colaboradores, dias e minutos afetados especificamente pelo Raio-X [nao verificado].
- Teto proposto [nao verificado]: uma fatia de leitor, duas voltas, condicionado à medição e à independência das obras em voo.

**Linhas desatualizadas**

- `1734` — janela_colab pousou em 20/12, conforme `app/docs/RELATO.md:945`.
- `1868` — FURO-APURADO-FALSE encerrada em 23/12, conforme premissa fornecida.
- `1886` — ORIGEM-DISPUTA-S84-RETRO pousou em 13/12. `app/docs/RELATO.md:9579`, `app/ponto/models.py:24`.
- `1435` — O108 ainda espera aval para alimentar o previsto, já presente no código. `app/ponto/services/espelho.py:1174–1176`.

Exclusões e proposta de sonda encaminhadas ao agente principal.

## 23/12 05:24 · sessao 964e898809f6 · - · - · origem=Ronald (tmux)

**Faixa examinada:** `app/docs/BACKLOG.md:726–1372`. Nenhuma obra com entrada completa para ocupar a vaga.

**Candidata ainda sem alcance medido**

- ESMERIL-LIVE-CELL-LINHA-REPROVADA — a substituição de uma linha perde o estado do filtro. Defeito vivo em `app/static/js/live-cell.js:46–50`, combinado com `app/templates/colaboradores/partials/painel_situacional.html:42–58` e `:114–134`. Colabs, dias e minutos afetados [nao verificado]. Depende de interação e temporização no navegador. Sem juiz de negócio. Teto proposto de uma volta de UI.

**Exclusões relevantes**

- RECONCILIAR-SEM-GATILHO — 112 chamados, emissor omitido ainda desconhecido. `app/docs/BACKLOG.md:943`.
- SILENCIO-VENCIDO-VOLTA — depende de QUARENTENA-DO-COLAB. `app/docs/BACKLOG.md:928`.
- FOLGA-TRABALHADA-RESOLVE — espera DIA e COMPETENCIA-PAGA. `app/docs/BACKLOG.md:1165`.
- CONTRATO-20-E2-QUAL-ATO — depende de O-OUTBOX. `app/docs/BACKLOG.md:1240`.
- CHAMADO-NASCE-EM-EXPORTADA — 10 pessoas em 17/12, registro sem autorização de construção, decisão da competência pendente. `app/docs/BACKLOG.md:1305`, `app/chamados/models.py:1097`.
- UI-ANEXO-AUSENCIA — histórico já lê tipo real, conversão HEIC espera rebuild. `app/templates/ponto/partials/painel_ausencia.html:216–230`, `app/docs/BACKLOG.md:1317`.
- VETO-ATO-HUMANO-MOSTRA-E-TRILHA — duas pessoas e nenhuma reabertura em dia vetado na medida de 20/12. `app/docs/BACKLOG.md:1180`.
- E2-EMISSORES-FATOS-DO-DIA — quatro pessoas, oito faltas, lista ao DP. `app/docs/BACKLOG.md:1232`.

**Linhas velhas**

- `app/docs/BACKLOG.md:1083` — F1C4-3 ainda diz aberta; entrada de 20/12 fechou por alcance de uma pessoa.
- `app/docs/BACKLOG.md:1166` — BO-[nome]-DESTRAVA pousou em 18/12, merge a2f671609. `app/docs/RELATO.md:14258`.
- `app/docs/BACKLOG.md:1196` — CAL-CUSTO-NO-MAPA-DE-FUROS ainda registrada, fechada em 17/12.
- `app/docs/BACKLOG.md:869` — UI-EDITOR-CAL-REPETIR-CONFIRMA ainda FILA, fechada com pouso e38d3001c.
- `app/docs/BACKLOG.md:1077` — V-FASE-AS-OF-UNIVERSO ainda aberta, consulta atual contempla qualquer vínculo 12x36 histórico. `app/ponto/management/commands/censo_fase_12x36.py:109–115`. Pouso [nao verificado].

## 23/12 05:22 · sessao db38c027abae · BUG-ORFAO-COM-PAR · sonda · origem=Code

RESUMO: achado | proximo: construtor | onde: app/ponto/utils_turno_orfao.py:20-31

## 1. Completude e comparabilidade

**Sonda completa e comparável em agregado**, conforme os dois envelopes fornecidos.

| Cobertura | 20/12 | 23/12 |
|---|---:|---:|
| Colaboradores consultados | 770 | 773 |
| Colaboradores com geometria | 496 | 492 |
| Perguntas consultadas | 35.314 | 35.994 |
| Perguntas vivas medidas | 7.918 | 8.100 |
| Erros | 0 | 0 |
| Interrupções | 0 | 0 |

A definição de vitalidade e a porta da geometria continuam disponíveis na cópia. `app/chamados/juizes.py:936-977`, `app/ponto/turnos.py:1864-1882`.

A execução independente da sonda, a identidade individual dos universos e o motivo de 281 colaboradores consultados ficarem sem geometria estão [nao verificado].

## 2. Impacto

| Medida | 20/12 | 23/12 | Variação |
|---|---:|---:|---:|
| Perguntas indevidas comprovadas | 59 | **64** | +5 |
| Pessoas | 31 | **33** | +2 |
| Colaborador-dias | 59 | **64** | +5 |
| Datas distintas | 43 | **45** | +2 |

Fonte: envelopes fornecidos, com a medida anterior registrada em `app/docs/BACKLOG.md:3483`. Execução independente [nao verificado].

**Quantas nasceram depois de 20/12?** [nao verificado]. A janela móvel de 14 dias contém hoje 20 comprovadas, contra 17 anteriormente. A diferença de três entre essas janelas não permite determinar os nascimentos desde 20/12. O nascimento individual é registrado pela auditoria. `app/chamados/models.py:3685-3699`.

Das 20 nascidas nos últimos 14 dias:

- 2 possuem saída registrada antes do nascimento.
- 6 possuem saída registrada depois do nascimento.
- 12 têm cronologia indeterminada.

Ordem efetiva dos commits e geometria histórica no nascimento [nao verificado]. `app/ponto/models.py:84`, `app/chamados/models.py:3693-3699`.

**Distribuição por competência**, conforme envelope e definição do K6 em `app/folha/export.py:670-708`.

| Empresa | Competência | Pessoas | Dias | Minutos brutos | Entregue |
|---|---|---:|---:|---:|---|
| 2 | 09/26 | 14 | 24 | 6.136,43 | Sim |
| 2 | 10/26 | 5 | 5 | 1.144,56 | Não |
| 2 | 11/26 | 2 | 2 | 891,31 | Não |
| 2 | 12/26 | 11 | 21 | 10.857,15 | Não |
| 2 | 01/27 | 2 | 2 | 1.383,74 | Não |
| 3 | 10/26 | 2 | 4 | 1.266,60 | Não |
| 3 | 11/26 | 3 | 3 | 557,59 | Não |
| 3 | 12/26 | 1 | 1 | 779,46 | Não |
| 3 | 01/27 | 2 | 2 | 1.565,07 | Não |

Total de 24.581,91 minutos brutos dos pares. Dinheiro errado exportado [nao verificado].

## 3. Trava da DIA

**O emissor está livre para a construção preventiva na origem**, pela leitura literal da ENTRADA-DE-OBRA (4). `CLAUDE.md:274-278`.

- A entrada histórica necessária já está disponível em `turnos_do_colab`. O detector ainda alimenta diretamente o pareador, sem aquela carga histórica. `app/ponto/turnos.py:1864-1882`, `app/ponto/utils_turno_orfao.py:20-31`.
- A, B, C e D tratam do motor, fechamento e atribuição de períodos. E e G tratam da guarda e do piso de adesão. São causas distintas da alimentação do detector. `app/docs/CORTES.md:1216-1221`.
- H merece atenção específica. Seus dois sítios pertencem a `_orfao_resolvido_cross_meianoite`, chamado pela guarda de elegibilidade de chamados órfãos. A emissão direta passa por `gerar_perguntas_disputa`. A prevenção pode consumir o juiz histórico existente, independentemente da solução de H. `app/ponto/tests/test_contract_no_batida_date.py:172-174`, `app/chamados/services/disputa_emissao.py:769-774,785-815,878-886`.
- H está parada por decisão do Ronald, e seu arquivo foi liberado para outra obra. `app/docs/RELATO.md:1348-1350`.
- A fatia estrutural do DESLIGADO pousou em 18/12. A emissão já consulta o desligamento sob trava. `app/docs/RELATO.md:14658`, `app/chamados/services/disputa_emissao.py:704-715`.

O caminho histórico exato que emitiu a pergunta 52340 está [nao verificado].

## 4. Decisão

**DECIDIDO PELA LEI ENTRADA-DE-OBRA: obra independente BUG-ORFAO-COM-PAR, com recorte preventivo na origem | contestavel.** `CLAUDE.md:260-284`.

- **(1) Já faz?** Parcialmente. Das 64 comprovadas, somente uma recebe `encerra` pela porta medida. Sobram 63 sem esse veredito. `app/chamados/reconciliador.py:1372-1418`.
- **(2) Quanto afeta?** 33 pessoas e 64 colaborador-dias, acima do limiar de dez. `CLAUDE.md:263-270`.
- **(3) Cabe na saída existente?** As portas existentes servem à reconciliação, mas a prevenção ainda exige corrigir a origem da emissão. `app/chamados/reconciliador.py:1848-1880`, `app/ponto/utils_turno_orfao.py:20-31`.
- **(5) Apetite:** uma construção e uma volta de verificador. `CLAUDE.md:279-284`.

## 5. Brief ao construtor

**Padrão:** juiz único. `app/docs/BACKLOG.md:3483`, `app/docs/LEIS.md:60,146`.

**leitores:**

- Geometria histórica e instante de corte. `app/ponto/turnos.py:1864-1882`.
- Detector e triagem web. `app/ponto/utils_turno_orfao.py:20-42`, `app/chamados/detector_anomalias.py:29-53`, `app/ponto/services/triagem_batida.py:129-204`.
- C6, identidade C8 e K6. `app/chamados/juizes.py:936-977,2457-2465`, `app/folha/export.py:670-708`.

**escritores:**

- Emissão e repasse das entradas pendentes. `app/chamados/services/disputa_emissao.py:261-303,704-779`.
- Porta única de nascimento. `app/chamados/models.py:3424-3441`.
- Reconciliação por batida e evento. `app/ponto/signals.py:245-257`, `app/chamados/signals.py:272-295`, `app/chamados/reconciliador.py:1773-1798,1848-1880`.

**decisoes:**

1. Consumir a geometria histórica e conferir a entrada particular sob a trava existente, usando o envelope do ato de emissão. `app/ponto/turnos.py:1864-1882`, `app/chamados/services/disputa_emissao.py:310-325,704-715`.
2. Provar reavaliação após o último commit da corrida entre batida e emissão. A consulta anterior à trava pode retornar antes que a pergunta concorrente esteja visível. `app/chamados/reconciliador.py:725-738`.
3. Reutilizar as portas de reconciliação. A suficiência delas para perguntas sem célula e sem destino está [nao verificado].

**perguntas de lei:** zero identificadas para esse recorte. `app/docs/LEIS.md:59-60,76,102,119,156`.

**leis lidas:** L-001, L-002, L-025, L-073, L-085, L-099, L-110, L-113, L-123, L-130 e L-133. `app/docs/LEIS.md:59-60,76,102,119,124,138,146,153,156,160`.

**REDs — resposta pela regra antes do código**

| Caso | Resultado exigido | Fundamento |
|---|---|---|
| 52340: entrada 31/10 19h, saída 01/11 07h | Zero pergunta pela entrada fechada | BACKLOG.md:3483 |
| Par fechado e outra entrada realmente aberta | Cobrança legítima preservada | LEIS.md:156 |
| Saída do intervalo e jornada ainda aberta | Cobrança conforme o prazo real | LEIS.md:102 |
| Emissão e saída concorrentes, ambas as ordens de commit, com e sem célula | Zero cobrança indevida viva após reavaliação | app/chamados/reconciliador.py:725-738,1773-1798 |
| Resposta humana existente, repetição do evento e competência entregue | Respeito à resposta, idempotência e proteção do gravado | app/chamados/reconciliador.py:1372-1418, CLAUDE.md:163-172 |

**Controles e mutantes**

- Controles de orfandade verdadeira, limites de 14h/96h, batida retratada e disponibilidade da batida de chão. `app/ponto/services/triagem_batida.py:17-30`, `app/docs/LEIS.md:76`, `CLAUDE.md:124`.
- Mutantes que restauram o pareamento cru, confundem entradas do mesmo dia, aceitam contexto desatualizado ou retiram a reavaliação de cada uma das duas ordens de commit. `app/ponto/utils_turno_orfao.py:20-31`, `app/chamados/services/disputa_emissao.py:261-303`, `app/chamados/reconciliador.py:725-738`.
- Tetos de consultas existentes, controle verde, RED por asserção, mutantes mortos e suíte inteira. `app/ponto/tests/test_selo_chokepoint_escrita.py:110`, `app/docs/LEIS.md:149`.

**Arquivos candidatos:** `app/ponto/utils_turno_orfao.py`, `app/chamados/detector_anomalias.py`, `app/ponto/services/triagem_batida.py`, `app/chamados/services/disputa_emissao.py`, os gatilhos e reconciliador acima, com testes em `app/chamados/tests/test_emissao_reata_orfa.py:109`. Diff exato necessário [nao verificado].

**Teto: 1 construção + 1 volta de verificador.** Bloqueio confirmado ao esgotar o teto encerra a volta pelo rito da ENTRADA-DE-OBRA (5). `CLAUDE.md:279-284`.

## 23/12 05:21 · sessao 738a47ac2088 · ORDEM-CADASTRO-CELULA · leitura · origem=Code

RESUMO: achado | proximo: encerra | onde: CLAUDE.md:231

## 1. B1 e B2 confirmados

**B1 — regressão criada pela volta, com duas portas de produção identificadas.**

Chamando Empresa de E e Colaborador de C, a sequência é:

1. A validação inline adquire C numa transação externa. O fio faz o mesmo. `app/chamados/views_cobrar.py:211-226`, `app/chamados/services/fio.py:969-981`.
2. A validação interna dispensa E porque a transação já está aberta. Aceita a folga e chama a declaração. `app/chamados/services/validacao.py:763-774,598-599`.
3. O Resolver ordinário, simultaneamente, adquire E e espera C. `app/ponto/services/veredito_celula.py:514-526`.
4. A declaração escreve a folga. Havendo outra cobrança viva no intervalo regenerado, a regeneração pede E enquanto conserva C. **Fecha-se o ciclo E → C → E.** `app/ponto/services/declarar_dia.py:208-223`, `app/escala/folgas.py:477-485,533-540`, `app/ponto/portas/celula.py:285-297`.

O POST do Resolver e o da validação inline são produtores reais. O aceite avulso pelo detalhe do chamado também pode ocupar o lado E → C. `app/ponto/urls.py:58`, `app/chamados/urls.py:36`, `app/chamados/views.py:515-534`, `app/chamados/services/validacao.py:763-774`.

Pelos laudos x_1 e x_2, o Resolver ordinário e o aceite avulso adquiriam C primeiro na base. A inversão interna é herdada, mas o ciclo entre essas portas nasce da volta. Comparação independente com o diff da base [nao verificado].

**B2 — corrida herdada, com caminho de produção confirmado.**

1. O aceite pelo inline ou fio conserva C e dispensa E. `app/chamados/services/validacao.py:763-774`.
2. A declaração consulta a guarda da competência e aceita o dia. `app/ponto/services/declarar_dia.py:108-119,208-219`.
3. O TXT adquire E, registra a entrega e comita. `app/folha/views.py:126,163,298-301`.
4. A declaração grava `FolgaDia`. Mesmo se a regeneração barrar a célula pela entrega, a declaração contabiliza o dia como feito. `app/escala/folgas.py:526-540`, `app/ponto/services/declarar_dia.py:182-194,220-240`.

Existe a segunda janela de B2. A regeneração pode ler `_exp` antes da entrega, esperar E e prosseguir usando a resposta anterior, reescrevendo a célula. `app/ponto/portas/celula.py:252-297,349-375`.

B2 precede a volta segundo x_1, seção 6. Comparação independente com a base e ocorrência efetiva em produção [nao verificado].

## 2. Quanto afeta a fatia 1?

| Medida | Resultado |
|---|---|
| Travamentos atribuídos ao cadastro | 0 de 17 travamentos observados. `x_3_ocorrencias.txt:5-7` |
| Avisos das origens sondadas | 0 ocorrências. `x_3_ocorrencias.txt:1-4` |
| Medida original da MAPA-TRAVAS f1 | 15 colabs, 106 dia-colab contrafactuais. `app/docs/BACKLOG.md:2231`, `app/docs/RELATO.md:939` |
| Sondagem anterior da classe ampla | 208 dia-colab, 70.120 minutos previstos, zero em entregue. `app/docs/RELATO.md:926` |
| Folgas indevidamente gravadas após entrega por B2 | [nao verificado] |
| Células desatualizadas atribuíveis à concorrência | [nao verificado] |
| Dinheiro errado já exportado atribuível à fatia 1 | [nao verificado] |

Os 15 colabs justificaram a entrada da obra ampla. A atribuição dessa medida às portas efetivamente modificadas na oc1 permanece [nao verificado]. `app/docs/BACKLOG.md:2231`, `CLAUDE.md:263-269`.

**Sonda de leitura para o número que falta.** Usa K6, a competência do fato, a trilha do aceite efetivo, os carimbos da folga/célula e o tripwire existente. `app/folha/export.py:670-709`, `app/ponto/services/fechamento.py:1993-2000`, `app/chamados/services/validacao.py:598-612`, `app/escala/models.py:1740-1759,1860-1879`, `app/ponto/management/commands/tripwire_celulas.py:12-35`.

Para executar no Django shell autorizado, em leitura:

```python
from collections import defaultdict
from datetime import date, timedelta
import re

from django.db import connection, transaction
from core.models import LogAuditoria
from chamados.models import PerguntaDisputa
from colaboradores.models import Colaborador
from escala.models import FolgaDia, CelulaDia
from escala.utils import minutos_previstos_do_dia
from folha.export import competencia_entregue
from ponto.services.fechamento import competencia_do_fato
from ponto.management.commands.tripwire_celulas import medir_stale

with transaction.atomic():
    with connection.cursor() as cur:
        cur.execute(
            "SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY"
        )

    grupos = defaultdict(set)
    cache = {}
    universo = 0
    sem_rastro = 0

    def marca(rotulo, cid, dia):
        c = cache[cid]
        mes, ano = competencia_do_fato(c, dia)
        grupos[rotulo, ano, mes].add((cid, dia))

    for log in LogAuditoria.objects.filter(
        acao="val_perg_folga", modelo="PerguntaDisputa"
    ).iterator():
        universo += 1
        m = re.match(
            r"O199 colab=(\d+) dia=(\d{4}-\d{2}-\d{2}): antes=sem folga",
            log.descricao,
        )
        if not m:
            sem_rastro += 1
            continue

        cid, dia = int(m[1]), date.fromisoformat(m[2])
        if cid not in cache:
            cache[cid] = Colaborador.objects.select_related(
                "empresa"
            ).filter(pk=cid).first()

        c = cache[cid]
        if c is None:
            sem_rastro += 1
            continue

        comp = competencia_do_fato(c, dia)
        txt = competencia_entregue(c.empresa_id, *comp, registro=True)
        if not txt:
            continue

        fd = FolgaDia.objects.filter(
            escala_colaborador__colaborador_id=cid,
            data=dia,
            calendario_origem_id=None,
            gerado_em__gt=txt.gerado_em,
            gerado_em__lte=log.criado_em,
        ).first()

        if not fd:
            continue

        marca("B2_folga_candidata", cid, dia)

        validada = PerguntaDisputa.objects.filter(
            pk=log.objeto_id
        ).values_list("validada_em", flat=True).first()

        if validada and validada < txt.gerado_em:
            marca("B2_janela_temporal_candidata", cid, dia)

        cel = CelulaDia.objects.filter(
            colaborador_id=cid, data=dia, origem="gerada"
        ).first()

        if cel:
            if cel.trabalha is not False:
                marca("B2_celula_divergente_candidata", cid, dia)
            carimbo = cel.regenerada_em or cel.gerada_em
            if txt.gerado_em < carimbo <= log.criado_em:
                marca("B2_celula_tocada_candidata", cid, dia)

    hoje = date.today()
    ok, stale, sem_vinculo = medir_stale(
        hoje, hoje + timedelta(days=45)
    )

    for cid, dia, *_ in stale:
        if cid not in cache:
            cache[cid] = Colaborador.objects.select_related(
                "empresa"
            ).get(pk=cid)
        marca("stale_futura", cid, dia)

    print("aceites", universo, "sem_rastro", sem_rastro)
    print("tripwire", ok, len(stale), sem_vinculo)

    for (rotulo, ano, mes), dias in sorted(grupos.items()):
        ids = {cid for cid, dia in dias}
        minutos = sum(
            minutos_previstos_do_dia(cache[cid], dia)
            for cid, dia in dias
        )
        print(rotulo, ano, mes, len(ids), len(dias), minutos,
              ",".join(f"col{cid:03d}" for cid in sorted(ids)))
```

A sonda produz candidatos por competência, com minutos previstos pela função real. Os carimbos antecedem o commit, o K6 consulta a entrega vigente e a auditoria pode ser incompleta. O tripwire tem domínio futuro, pois o passado possui irretroatividade. `app/folha/models.py:176-227`, `app/core/auditoria.py:8-24`, `app/escala/utils.py:2427-2478`, `app/ponto/management/commands/tripwire_celulas.py:1-8`.

Causalidade, falsos positivos e negativos zerados, diferença monetária e certificação na competência anterior [nao verificado]. A sonda permanece por executar.

## 3. Teto esgotado

**Sim.** O teto do dossiê é uma fatia integral e uma volta de verificador. A construção ocorreu e x_1/x_2 são as duas partes dessa volta. `x_4_dossie_fatia1.md:192`.

A lei restringe agora a decisão a reduzir ao que cabe no teto ou encerrar. Os bloqueios de concorrência, exportada e certificação continuam exigíveis. `CLAUDE.md:166-178,231-233,277-283`, `app/docs/CORTES.md:972`.

## 4. Decisão única

**DECIDIDO PELA LEI ENTRADA-DE-OBRA (5) + PRINCIPIO: (c) encerrar a fatia 1 sem pouso | contestavel.** `CLAUDE.md:166-174,277-283`. [nao verificado]

Corrigir B1 e B2 exigiria outra construção e certificação concorrente. O teto não comporta esse trabalho. `CLAUDE.md:177-178,231-233`.

Para reduzir, seria necessário retirar as novas aquisições antecipadas e conferências associadas:

- Edição avulsa, preservando sua guarda e a proteção anterior do ato humano. `app/ponto/portas/celula.py:738-779`.
- Troca e permuta. `app/ponto/portas/celula.py:928-950,1225-1255`.
- Aceite avulso de folga. `app/chamados/services/validacao.py:763-778,826-829`.
- Resolver ordinário. `app/ponto/services/veredito_celula.py:514-532`.

Retirar somente o Resolver deixa outros cruzamentos E → C contra C → E. Manter apenas releituras conserva a possibilidade de entrega concorrente. Os controles R1–R7 perderiam parte de seu objeto, e os K1–K4 são provas de conservação. `app/ponto/portas/celula.py:285-297,738-779`, `app/ponto/tests/test_ordem_cadastro_oc1.py:150-278`.

Recorte autônomo certificado que valha o pouso dentro do teto [nao verificado]. A inteira e o DIFF também estão [nao verificado]. [nao verificado]

**Linha de saldo proposta**

> ORDEM-CADASTRO-CELULA f1 ENCERRADA SEM POUSO — teto consumido, B1 regressivo e B2 herdado. 0/17 travamentos atribuídos ao cadastro. Reabre mediante ≥10 colabs afetados pela causa comprovada, dinheiro errado já exportado ou bug comprovado no caminho obrigatório de outra fatia, com teto próprio escrito e prova pela colheita existente. B2 permanece saldo da integração da f3. [nao verificado]

`CLAUDE.md:166-174,228-235,250-283`, `x_3_ocorrencias.txt:5-7`.

## 5. Destino de B2

**ORDEM-CADASTRO-CELULA, fatia 3, saldo de integração entre os escritores e a autoridade da entrega.** A origem da cura continua sendo o aceite/declaração. `app/docs/BACKLOG.md:2231`, `app/docs/RELATO.md:191,2133`, `app/docs/LEIS.md:59,65`.

Quando essa integração for caminho obrigatório da f3, B2 bloqueia seu pouso. Se ultrapassar o contrato ou teto da f3, permanece saldo estrutural registrado, com aviso ao DP para os casos identificados pela medida. `CLAUDE.md:166-174,231-233`, `app/docs/LEIS.md:124`.

Preservar K6/K9 e a guarda vigente. O aval da O121 sobre atos humanos possui jurisdição expressa e limitada. `app/folha/export.py:670-741`, `app/docs/CORTES.md:989-996`, `CLAUDE.md:193-197`.

## 6. Efeito nas dependências

| Opção | FOLGA-TRABALHADA-RESOLVE | Fatia 3 |
|---|---|---|
| (a) Corrigir | Poderia receber a garantia comum do aceite e Resolver após certificação. Continuaria dependente da DIA e do K1. | Receberia as portas humanas coordenadas. |
| (b) Reduzir | Perderia a garantia comum de serialização. | Perderia a premissa de proteção já certificada nas portas retiradas. |
| **(c) Encerrar** | Continua esperando a resolução da classe, DIA e autoridade de competência. Os cinco casos medidos seguem para o DP. | Segue seu contrato integral, incluindo fechamento, publicador, K1, LU2-06 e prova concorrente de integração com os escritores. | [nao verificado]

Fundamentos `app/docs/BACKLOG.md:12,1165,2231`, `app/docs/RELATO.md:2186,2725,2871`, `app/docs/CORTES.md:702`, `x_5_fecho_fatia2.md:21`.

O encerramento da f1 consome sua vez de construção. A dependência técnica da FOLGA permanece registrada. `CLAUDE.md:274-283`, `app/docs/BACKLOG.md:12`.

## 7. Perguntas de lei

**0.** PRINCIPIO, MENOS-E-MAIS, LAÇO e ENTRADA-DE-OBRA respondem à decisão. `CLAUDE.md:162-184,198-207,228-283`, `app/docs/LEIS.md:59-65,140`.

Leitura concluída. Nenhum arquivo criado, editado ou apagado.

## 23/12 05:21 · sessao 83c3257454cf · ORDEM-CADASTRO-CELULA · leitura · origem=Code

RESUMO: achado | proximo: construtor | onde: app/ponto/services/fechamento.py:1646

## 1. ENTRADA-DE-OBRA — Já faz?

| Pedido da fatia 3 | Estado da árvore |
|---|---|
| Recálculo com trava ordenada | Existe para a guarda da competência 09, incluindo releitura da empresa e recusa por entrega concorrente, inversão de ordem ou mudança de empresa. `app/ponto/services/fechamento.py:782-800,1122-1156` |
| Aprovação individual | Parcial. O crivo ocorre antes da escrita. O ramo com TXT salva o objeto inteiro; o outro usa atualização condicional. Falta serialização Empresa → Colaborador. `app/ponto/views.py:1498-1544`, `app/ponto/services/fechamento.py:1658-1686` |
| Aprovação em lote | Falta. O crivo precede a atualização, e a tranca acontece em chamada subsequente. `app/ponto/views.py:1320-1395` |
| Tranca e reabertura | Existem as portas e a idempotência. Falta coordenação com os atos concorrentes. `app/ponto/services/fechamento.py:1784-1836` |
| Publicador | Trava o lote. O motor casa os titulares antes do atomic de gravação. O carimbo definitivo da publicação ocorre em outro atomic. `app/holerite/motor.py:337-411`, `app/holerite/management/commands/processar_lote_holerite.py:53-94,124-147` |
| Marca paga fora | Ausente. A candidatura m11 encerrou sem pouso, transferindo K1 e suas três pendências à ORDEM. `app/docs/RELATO.md:2197` |

**K1 para o DP:** cadastro reversível do pagamento realizado fora do sistema, por empresa e competência, para que a proteção das células e a cobrança reconheçam esse pagamento. `app/docs/CORTES.md:702`, `app/docs/RELATO.md:3109`

Hoje a competência paga fora pode continuar aberta para K6 e para a cobrança. A proteção K9 depende do TXT vigente ou do holerite publicado do próprio colaborador. O marco visual `paga` depende de holerite publicado. `app/folha/export.py:670-742`, `app/chamados/services/cobranca_folha.py:39-72`, `app/ponto/services/fechamento.py:1905-1931`

**Distinção indispensável:** o pagamento externo protege a célula. A guarda do gravado do fechamento continua vinculada à exportação, conforme decisão já registrada. `app/docs/RELATO.md:3109`, `app/docs/LEIS.md:161`

## 2. Quanto afeta?

| Medida existente | Número e procedência |
|---|---|
| Entrada original da ORDEM | 15 colaboradores, 106 dia-colab contrafactuais. `app/docs/BACKLOG.md:2232` |
| K1, LU2-06 | Três triplas da competência 10/2026, empresas 2, 3 e 4. Na simulação histórica, 620 colaboradores mudariam de estado e 1.134 chamados vivos sairiam da cobrança. `app/docs/RELATO-ARQUIVO.md:45711` |
| Marco de pagamento | 6 de 37 triplas divergentes na comparação histórica, chegando a 7 com a marca da 10. `app/docs/RELATO-ARQUIVO.md:45711` |
| Holerites da 10 | 418 colaboradores na empresa 2, 111 na 3, zero na 4, conforme levantamento de 27/11. `app/docs/RELATO.md:15641` |
| TXT da 10 | Zero exportações em todas as empresas na sonda de 25/11. A 09 possuía exportação protegida. `app/docs/RELATO.md:16011` |
| Diferenças do recálculo da 10 | 96 colaboradores entre 597 gravados das empresas 2 e 3, além de 58 sem mensal. Medida histórica do GUARDA-10-B. `app/docs/RELATO.md:15998` |
| FOLGA-TRABALHADA | 70 dias de 40 colaboradores, com alteração de minutos nas competências 08 a 12. `app/docs/RELATO.md:2926` |
| Corrida do publicador | B3 registrado como ocorrência estrutural sem regressão nem alteração monetária demonstrada naquele laudo. `app/docs/RELATO.md:1619,1623` |

**Medida faltante:** incidência efetiva das corridas de aprovação, tranca e publicação, colaboradores atingidos por elas, minutos efetivamente alterados e dinheiro exportado incorretamente [nao verificado].

O K1 possui medida histórica acima do limiar de entrada. A exposição do publicador precisa de medida própria. `CLAUDE.md:263-269`, `app/docs/RELATO-ARQUIVO.md:45711`

### Sonda de leitura

A sonda abaixo mede exposição atual por competência, usando o universo do fechamento, K6, K9, o crivo real de aprovação e o juiz da cobrança. Inclui a 09 como controle e as competências históricas alcançadas pelo cadastro previsto. Os minutos são os registrados no mensal dos grupos expostos. `app/ponto/services/fechamento.py:511-572`, `app/folha/export.py:670-742,881-898`, `app/chamados/services/cobranca_folha.py:39-72`, `app/ponto/models.py:437-450`

Salvar o código em arquivo próprio e executar `bin/sonda_leitura.sh <arquivo.py>`. Para sombra, acrescentar `--sombra`. `bin/sonda_leitura.sh:4-5,54-68`

```python
from collections import Counter, defaultdict

from colaboradores.models import Empresa
from chamados.models import ChamadoColaborador
from chamados.catalogo.motor import VIVOS
from chamados.services.verbos import particionar_verbos
from chamados.services.cobranca_folha import dia_do_chamado, muda_a_folha
from folha.export import (
    competencia_entregue, competencia_fechada_para_celula,
    classificar_export, hash_do_txt,
)
from folha.models import ExportacaoDominio
from holerite.models import Holerite
from ponto.janelas import janela_atual
from ponto.models import DiaPago, FechamentoMensal
from ponto.services.fechamento import (
    universo_da_competencia, marcos_da_competencia,
)

def cols(ids):
    return " ".join(f"col{i:03d}" for i in sorted(set(ids)))

def alvo(e, m, a):
    return (a, m) < (2026, 9) or (
        (a, m) == (2026, 10) and e in (2, 3, 4)
    )

chamados = defaultdict(Counter)
cobrados = defaultdict(set)
holerites = defaultdict(Counter)
expostos = defaultdict(set)
cache = {}

qs = ChamadoColaborador.objects.filter(status_local__in=VIVOS)
verbos = particionar_verbos(qs)["mapa"]
sem_data = 0

for ch in qs.select_related("colaborador__empresa").iterator():
    dia = dia_do_chamado(ch)
    if dia is None:
        sem_data += 1
        continue
    emp = ch.colaborador.empresa_id
    fim = janela_atual(dia, ch.colaborador.empresa)[1]
    k = emp, fim.month, fim.year
    chamados[k]["vivos"] += 1
    if muda_a_folha(ch, cache=cache):
        chamados[k]["vivos_comp_aberta"] += 1
        if verbos.get(ch.pk) == "cobrar":
            chamados[k]["cobrar_comp_aberta"] += 1
            cobrados[k].add(ch.colaborador_id)

for cid, emp, doc, m, a, lote, pub in Holerite.objects.values_list(
    "colaborador_id", "colaborador__empresa_id", "empresa_folha_id",
    "competencia_mes", "competencia_ano", "lote_id", "lote__publicado_em"
).iterator():
    k = emp, m, a
    holerites[k]["recibos"] += 1
    if doc is not None and doc != emp:
        holerites[k]["empresa_documento_diferente"] += 1
    if lote is None:
        holerites[k]["sem_lote"] += 1
    elif pub is None:
        holerites[k]["lote_sem_publicacao"] += 1
        if not competencia_fechada_para_celula(emp, m, a, cid):
            expostos[k].add(cid)

mensais = FechamentoMensal.objects
txts = ExportacaoDominio.objects
triplas = set(chamados) | set(holerites)
triplas.update(mensais.values_list(
    "colaborador__empresa_id", "mes", "ano"
).distinct())
triplas.update(txts.values_list("empresa_id", "mes", "ano").distinct())

empresas = {e.pk: e for e in Empresa.objects.all()}
triplas.update((e, m, 2026) for e in empresas for m in (9, 10, 11, 12))

print("chamados_sem_data", sem_data)

for e, m, a in sorted(triplas, key=lambda k: (k[2], k[1], k[0])):
    k = e, m, a
    ids = set(universo_da_competencia(m, a, e).values_list("pk", flat=True))
    abertos = {
        i for i in ids
        if not competencia_fechada_para_celula(e, m, a, i)
    }
    fm = mensais.filter(colaborador_id__in=abertos, mes=m, ano=a)
    ed = competencia_entregue(e, m, a, registro=True)
    marcos = marcos_da_competencia(e, m, a)

    print(k, "alvo_K1", int(alvo(*k)), "universo", len(ids),
          "K9_abertos", len(abertos), "K6", int(bool(ed)),
          "paga_hoje", int(marcos["paga"]),
          "TXT_registros", txts.filter(empresa_id=e, mes=m, ano=a).count())
    print("chamados", dict(chamados[k]), "cobrar", cols(cobrados[k]))
    print("publicador", dict(holerites[k]), [nao verificado]
          "K9_abertos_com_recibo", len(expostos[k]), cols(expostos[k]))
    print("colabs_K9_abertos", cols(abertos))

    print("dias_gravados_expostos", DiaPago.objects.filter(
        colaborador_id__in=abertos, mes=m, ano=a,
        tipo=DiaPago.TIPO_DIA, versao="motor"
    ).values("colaborador_id", "data").distinct().count())

    for campo in ("minutos_previstos", "minutos_realizados", "minutos_abonados"):
        valores = list(fm.values_list(campo, flat=True))
        print(campo, sum(v for v in valores if v is not None),
              "nulos", valores.count(None), "sem_mensal", len(abertos)-len(valores))

    if (a, m) in {(2026, 9), (2026, 10), (2026, 11), (2026, 12)}:
        aprovados = list(mensais.filter(
            colaborador__empresa_id=e, mes=m, ano=a, status="aprovado"
        ).select_related("colaborador"))
        itens = classificar_export(empresas[e], m, a, fechamentos=aprovados)
        travados = {
            it["colaborador_id"] for it in itens if it["travas_aprovacao"]
        }
        print("aprovados_com_crivo_atual", len(travados), cols(travados))

    if (a, m) == (2026, 9) and ed:
        print("TXT_hash_divergente", int(hash_do_txt(ed.conteudo) != ed.hash_sha256))
```

Fontes adicionais da sonda: `app/holerite/models.py:103-125,173`, `app/ponto/models.py:316-328`, `app/folha/models.py:75-86`, `app/folha/export.py:570-579`, `app/chamados/services/verbos.py:30-62`.

A diferença entre empresa do documento e empresa atual pode decorrer de transferência legítima. A existência de recibo ainda sem publicação representa exposição à janela transacional. A ocorrência histórica da corrida permanece [nao verificado]. `app/holerite/models.py:115-125`, `app/holerite/management/commands/processar_lote_holerite.py:85-147`

**Portão final da LU2-06:** medir novamente na sombra com a marca real, apresentar os destinos dos chamados, confrontar 1.134/620 e comprovar a preservação do hash da 09. A sonda acima permite estabelecer a base dessa comparação. `app/docs/CORTES.md:702`

Execução da sonda [nao verificado].

## 3. Cabe em saída que já existe?

- **K1:** cabe na porta administrativa existente. Falta o cadastro, seu escritor e a trilha reversível. `app/config/urls.py:24`, `app/folha/admin.py:1-2`, `app/docs/CORTES.md:702`.
- **Diferença de valores da 10:** lista ao DP por colaborador e rubrica, conforme GUARDA-10-LISTA-DP. O valor efetivamente pago fora carece de fonte no sistema. `app/docs/RELATO.md:15998`.
- **Aprovação e publicador:** reutilizar o crivo, a recusa administrativa e o estado de erro do lote. A serialização precisa acontecer dentro das portas existentes. `app/ponto/views.py:1332-1399,1533-1544`, `app/holerite/management/commands/processar_lote_holerite.py:95-147`.
- **Fatia 2:** permanece encerrada pela saída por aviso, conforme `x_2_fecho_da_fatia2.md:3-12` (anexo fornecido).

## 4. Depende de juiz em obra?

**A autoridade que a FOLGA espera possui três partes.**

| Pergunta | Autoridade |
|---|---|
| Competência do fato | `competencia_do_fato`, existente. `app/ponto/services/fechamento.py:2004-2011` |
| Ato humano pode prosseguir? | `motivo_que_barra_ato_humano`, existente e já consumida pelo Resolver. `app/ponto/services/fechamento.py:2037-2104`, `app/ponto/services/veredito_celula.py:514-538` |
| Competência já paga? | `competencia_ja_paga`, K10 autorizado, ainda pendente de implementação. `app/docs/PROMPTS.md:2328`, `app/docs/RELATO.md:6340,2197` |

K10 possui predicado definido, composto por K6 ou marca externa ativa. K9 conserva o holerite publicado próprio como proteção individual. `app/docs/RELATO.md:12325`, `app/folha/export.py:711-742`

### DIA

- **B:** mapa interno do motor, com decisão pendente. `app/docs/CORTES.md:1217`, `app/docs/RELATO.md:7`.
- **F:** destino da sobra na grade, com decisão pendente. `app/docs/CORTES.md:1221`, `app/docs/RELATO.md:5`.
- **H:** cobrança que cruza a meia-noite, com decisão pendente. `app/docs/CORTES.md:1222`, `app/docs/RELATO.md:6`.

O recorte desta fatia pode consumir as autoridades atuais e serializar os atos. A definição do dia, a atribuição dos minutos e a geometria da cobrança permanecem sob responsabilidade da DIA. Eventual alteração compartilhada em `disputa_emissao.py` exige conciliação com H. `CLAUDE.md:273-276`, `app/docs/CORTES.md:1217-1226`

Existe também interseção expressa com o B3 residual da O121, referente à publicação ou tranca durante ato administrativo. A mesma prova concorrente serve às duas obras. `app/docs/BACKLOG.md:1415`

## 5. Decisão

**DECIDIDO PELA LEI L-001, L-007 e ENTRADA-DE-OBRA — CONSTRUIR o recorte mínimo | contestável.** `app/docs/LEIS.md:59,65`, `CLAUDE.md:255-283`

- **K1:** construir pelo impacto histórico medido e pelo corte literal LU2-06. `app/docs/RELATO-ARQUIVO.md:45711`, `app/docs/CORTES.md:702`.
- **Publicador e fechamento:** construir exclusivamente a serialização necessária ao contrato herdado e à integração da FOLGA. A justificativa é estrutural. O impacto monetário dessas corridas permanece [nao verificado]. `app/docs/BACKLOG.md:2232`, `app/docs/RELATO.md:1358,1619`.

## 6. Contrato da fatia 3/3

**Teto:** uma volta de construção e uma de verificador, conforme o teto registrado da divisão em três fatias. `app/docs/RELATO.md:1358`

### Recorte de construção

1. **Fechamento.** Adquirir Empresas por PK e Colaboradores por PK antes de reler o universo, a titularidade e o crivo. Aprovação e eventual tranca do mesmo ato ficam coordenadas até o commit. Preservar aprovação parcial, seleção manual e os retornos existentes. `app/ponto/views.py:1285-1395,1489-1544`, `app/ponto/services/fechamento.py:1646-1700,1784-1836`.

2. **Publicador.** Coordenar o casamento definitivo, a consulta dos recibos já publicados, a gravação e o carimbo do lote. Relê-se a titularidade sob trava. Universo novo exige reinício integral da unidade transacional ou recusa pela porta existente. `app/holerite/motor.py:200-258,312-411,489-514`, `app/holerite/management/commands/processar_lote_holerite.py:85-147`.

3. **K1.** Cadastro ativo por empresa, mês e ano, com escritor de marcação/desfazimento, trilha e tela administrativa. Carga histórica anterior a setembro de 2026 e cobertura da 10 das empresas 2, 3 e 4. Uma Empresa por transação, inclusive na reversão. `app/docs/BACKLOG.md:2567`, `app/docs/RELATO.md:191,194,2164`.

4. **K10 e consumidores.** Implementar a autoridade autorizada, consumir a marca na proteção da célula e na fronteira da cobrança. O marco `paga` segue o K10 contratado. Preservar a evidência independente de holerite publicado utilizada pelo F1 e pelo K9. `app/docs/RELATO.md:6340`, `app/docs/RELATO-ARQUIVO.md:45711`, `app/ponto/management/commands/materializar_turnos.py:27-48`.

Reutilizar `travar_entrega`, `exigir_entrega_travada` e `PerguntaDisputa.trava_na_ordem`. `app/folha/export.py:601-667`, `app/chamados/models.py:3239-3306`.

### RED pela regra — respostas anteriores à construção

| Caso | Resposta exigida | Mutante |
|---|---|---|
| Edição vence aprovação individual ou lote | Crivo relido recusa ou pula a pessoa que ficou inelegível | Crivo somente antes da trava |
| Tranca vence Resolver em competência com TXT | Resolver recusa conforme veto humano existente | Consulta de tranca antecipada |
| Publicação vence Resolver | K9 identifica holerite publicado antes da decisão do ato | Soltar Empresa antes do carimbo | [nao verificado]
| Transferência entre casamento inicial e publicação | Titularidade relida, operação coerente ou reiniciada | Objeto antigo, Empresa adquirida tardiamente |
| Falha no carimbo da publicação | Recibos novos revertidos; repetição idempotente | Dois commits independentes | [nao verificado]
| Competência 10 paga fora, sem TXT nem holerite | Célula protegida, cobrança retirada com destino, backfill recusado | Consumidor lê apenas K6 |
| Carga E1/E2 com falha em E2 | E1 concluída, E2 revertida, retomada sem duplicação | Atomic global |
| Desfazimento repetido | Uma reversão efetiva com trilha coerente | Trilha duplicada |

Fundamentos dos casos: `app/ponto/views.py:1320-1395,1508-1544`, `app/ponto/services/fechamento.py:2037-2104`, `app/holerite/motor.py:337-411`, `app/holerite/management/commands/processar_lote_holerite.py:124-147`, `app/docs/CORTES.md:702`, `app/docs/RELATO.md:191,2164`.

**Controles obrigatórios:**

- Aprovação parcial e idempotência do carimbo. `app/folha/tests/test_porta_folha.py:33-91`.
- TXT vigente, TXT revogado, holerite próprio e holerite de outro colaborador. `app/folha/export.py:670-742`.
- Prévia sem gravação, republicação e rollback. `app/holerite/tests/test_selo_job_lote.py:100-140`, `app/holerite/tests/test_selo_c3_lote_atomico.py:67-116`.
- Recálculo permitido da competência 10, preservada a guarda da 09. `app/ponto/tests/test_guarda_10_b.py:152-163`.
- Tranca/reabertura e os ganchos da fila, incluindo subprocesso que precisa observar o commit. `app/chamados/services/competencia_trancada.py:188-238,264-332`.

Os REDs devem chamar as portas existentes na base. A falha deve decorrer da resposta de negócio esperada. O erro de importação dos três módulos novos foi precisamente o bloqueio que encerrou a m11. `app/docs/RELATO.md:2197`

### Censo para o construtor

```text
leitores:
  app/folha/export.py:670-742
  app/ponto/services/fechamento.py:1905-1931,2037-2104
  app/ponto/services/veredito_celula.py:514-538
  app/ponto/portas/celula.py:773-788
  app/colaboradores/services/calendario.py:201-214
  app/ponto/management/commands/gerar_celulas.py:182-214
  app/ponto/management/commands/materializar_turnos.py:27-48
  app/escala/services/cadastro_realidade.py:612-667
  app/chamados/services/tarefa_do_dia.py:612-639
  app/chamados/models.py:401-424
  app/chamados/services/fio.py:1141-1143,1730-1740
  app/chamados/services/vigia_fio.py:839-861
  app/chamados/services/cobranca_folha.py:39-72
  app/chamados/views_cobrar.py:78-114

escritores:
  app/ponto/views.py:1386-1395,1542-1544
  app/ponto/services/fechamento.py:1646-1700,1784-1836
  app/folha/views.py:162-163,243
  app/holerite/motor.py:394-514
  app/holerite/management/commands/processar_lote_holerite.py:53-94,124-147
  app/holerite/views.py:1173-1205
  app/chamados/services/competencia_trancada.py:188-238,264-332
  app/colaboradores/services/colaborador.py:72-91,152-161
```

A porta avulsa de holerite e a transferência entram como controles de integração. A m11 guardada e seus diffs integrais estão [nao verificado].

**Portão LU2-06:** a espinha ainda utiliza a entrega K6. A prévia de cobrança discrimina somente exportada e sem data. A migração deve alcançar a decisão comum à prévia e ao envio, com destino dos chamados conforme a regra. `app/chamados/models.py:416`, `app/chamados/services/fio.py:1730-1740`, `app/chamados/views_cobrar.py:95-114`

### Cruzamentos obrigatórios

| Arquivo | Condição de integração |
|---|---|
| `app/ponto/services/espelho.py:1031-1082` | Preservar a autoridade do período e a apuração comum. |
| `app/ponto/services/dia_pago.py:478-535,669-761` | Preservar retrato exportado e exceção já autorizada da 09. |
| `app/folha/porta_export.py:378-419` | Continuar medindo exportadas pela autoridade de entrega. A marca externa possui jurisdição própria. |
| `app/ponto/services/fechamento.py:1945-1957` | Preservar a guarda baseada em competência e TXT vigente. |

**PRONTO:** RED comportamental na base, controles verdes, mutantes mortos, prova concorrente com `TransactionTestCase`, verificador, inteira e portão LU2-06 certificado. `CLAUDE.md:163-178`, `app/escala/tests/test_atomicidade_plano_folgas.py:13-45`, `app/docs/CORTES.md:702`

## 7. Perguntas de lei — 0

L-001, L-002, L-003, L-006, L-007, L-011 e L-117, juntamente com o corte LU2-06, o GUARDA-10-B e a autorização literal do K10, respondem ao desenho. Cabe registrar formalmente a autorização já recebida do K10 ao incorporá-lo. `app/docs/LEIS.md:59-69,140,160-161`, `app/docs/CORTES.md:702`, `app/docs/PROMPTS.md:2328`

**Estado da entrega:** somente leitura. Nenhum arquivo criado, editado ou apagado. Testes, sonda e dados atuais de prod

[truncado em 20000 de 20139 caracteres]

## 23/12 05:20 · sessao 15857cd1c542 · - · - · origem=Ronald (tmux)

- A medida de 15 colabs/106 dias é contrafactual da MAPA-TRAVAS f1, não medida de dano real causado ou curado pela oc1. `app/docs/BACKLOG.md:2231`, `app/docs/RELATO.md:939`.
- A sondagem anterior registrou 208 dias, 70.120 minutos previstos e zero em entregue. `app/docs/RELATO.md:926`.
- B2 ocorrido, célula velha atribuível à concorrência e dinheiro errado já exportado estão [nao verificado].
- A sonda encaminhada ao agente principal utiliza K6, competência do fato, trilha `val_perg_folga`, timestamp da foto manual e o tripwire real de células futuras, em transação somente leitura. `app/folha/export.py:670-709`, `app/ponto/services/fechamento.py:1993-2000`, `app/chamados/services/validacao.py:607-612`, `app/escala/models.py:1740-1759`, `app/ponto/management/commands/tripwire_celulas.py:12-67`.
- Os resultados serão candidatos. Atribuição causal, transações históricas, falsos positivos/negativos e impacto monetário permanecem [nao verificado]. `app/folha/models.py:176-227`, `app/core/auditoria.py:8-24`. 

Nenhum arquivo criado ou alterado.

## 23/12 05:20 · sessao 1dc578154355 · FURO-APURADO-FALSE-EM-VEZ-DE-NONE · leitura · origem=Code

RESUMO: achado | proximo: encerra | onde: app/ponto/services/dia_pago.py:365

## 1. JA FAZ?

**Não. O defeito permanece.**

- `fechamento.py:487-491` continua declarando expressamente a dívida.
- `fechamento.py:493-508` entrega somente os furos cujo encerramento foi afirmado.
- `dia_pago.py:365` grava `False` para qualquer dia fora dessa lista, inclusive em voo.
- As duas versões da lavratura, motor e oráculo, recebem a mesma lista. `app/ponto/services/fechamento.py:1495,1552`.

A causa C corrigiu a atribuição do dia utilizando o mapa publicado pelo motor e introduziu a recusa quando falta resposta nesse mapa. O contrato de `furo_apurado` permanece intacto. `app/ponto/services/dia_pago.py:109-119,365`, `app/ponto/services/fechamento.py:1283,1510-1511`.

As antigas dependências de fila também perderam o objeto. ABONO pousou em 20/12 e COMPETENCIA-PAGA encerrou sem pouso em 21/12. `app/docs/BACKLOG.md:2345,2567`.

Confirmação independente do hash e histórico completo dos pousos [nao verificado].

## 2. QUANTO AFETA DE VERDADE?

**328 linhas e 296 pessoas com estado diário incorreto**, conforme a medida de 19/12. `x_3_backlog.txt:1868`, `app/docs/BACKLOG.md:1868`.

O censo dos leitores atuais apresenta o seguinte resultado.

| Leitor | Consequência |
|---|---|
| Vigia O140 | Considera `False` e `True` igualmente apurados. `app/ponto/services/dia_pago.py:665-666` |
| Porta do TXT | Publica o contador estrutural O140, fora de `falhas`. `app/folha/porta_export.py:490-500,735-737` |
| Selo | Conta a ocorrência, sem alterar o veredito pelo O140 isoladamente. `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:287-307,396-409` |
| Backfill histórico | Seleciona linhas nulas. `app/ponto/services/dia_pago.py:726-737` |
| Espelho e PDF | Leem listas produzidas pelo motor. `app/ponto/services/espelho.py:384`, `app/relatorios/pdf_espelho.py:293-297` |
| Prontidão | Consome horas e grade. `app/folha/export.py:1255-1285` |
| Painel de furos | Consome o estado D4 e os marcos da ata. `app/relatorios/furos.py:138-188` |
| Rubricas | O campo está expressamente excluído dos campos monetários. `app/ponto/services/dia_pago.py:166-169` |
| Pauta | A decisão diária usa listas do motor, decisões cadastradas e dias em curso. `app/ponto/services/dia_decidido.py:346-355` |

Existem ainda leitores técnicos que fotografam todos os campos do `DiaPago` e detectam diferenças, incluindo essa coluna. `app/chamados/services/foto_e4b.py:126-131,258-263,300`.

**Nenhum leitor de produção identificado decide tela, prontidão, liberação do TXT, rubrica ou pauta pelo `False` indevido.** Os consumidores específicos do campo são controles de apuração e backfill. `app/ponto/services/dia_pago.py:665-666,726-737`, `app/folha/porta_export.py:735-737`.

A sonda fornecida também possui uma limitação. Ela considera o `False` conhecido e concordante com a ausência na lista dos afirmáveis, deixando passar precisamente este defeito. `logs/REGISTRO-LIMPO/nove_sombra/r.md:796-809`, anexo x_2.

### A lavra seguinte corrige?

**Sim, na próxima lavra elegível e bem-sucedida após o encerramento do dia.** O escritor substitui atomicamente todas as linhas daquela competência e versão. `app/ponto/services/dia_pago.py:380-383`.

A antiguidade do defeito não garante sua correção diária em toda a frota. O cron atual agenda recálculo dos colaboradores tocados e a recusa introduzida pela causa C pode preservar a lavra anterior. `app/config/crons.py:1240-1249`, `app/ponto/services/fechamento.py:1509-1511`.

- Linhas já corrigidas, persistentes ou congeladas em exportada [nao verificado].
- Dinheiro efetivamente exportado incorretamente por essas linhas [nao verificado].
- Movimento monetário decorrente da troca isolada do campo nas linhas existentes é zero pelo contrato das rubricas. `app/ponto/services/dia_pago.py:166-169`.

Nenhuma contagem faltante decide a entrada diante do censo atual de consumidores. A sonda adicional fica dispensada pelo critério da ENTRADA-DE-OBRA. `CLAUDE.md:263-272`.

## 3. CABE EM SAIDA QUE JA EXISTE?

**Sim.** A relavratura existente recompõe a resposta quando o dia termina, mediante recálculo elegível. `app/ponto/services/fechamento.py:493-508`, `app/ponto/services/dia_pago.py:365,380-383`.

O erro de representação fica registrado como saldo. A entrada vigente permite encerrar pela saída existente. `CLAUDE.md:270-282`.

## 4. DEPENDE DE JUIZ EM OBRA?

| Causa | Dependência |
|---|---|
| B | Pode alterar `datas_falta`, pois a presença de trabalho por dia depende do mapa dos períodos. `app/ponto/motor_calculo_v2.py:2794-2799,3005-3039` |
| F | Atua na destinação da sobra na grade. Alterações de ata podem repercutir indiretamente nos insumos. `app/escala/utils.py:1994-2012`, `app/ponto/juiz_batida.py:240-247` |
| H | Atua na cobrança que atravessa meia-noite. `app/chamados/services/disputa_emissao.py:786-813,874-882` |

`dias_encerrados` já existe e aplica em lote o mesmo predicado de encerramento. `app/ponto/turnos.py:2079-2148`.

**A cura proposta mudaria o contrato do escritor e consumiria as autoridades existentes.** Não exigiria modificar o mapa que B está unificando, a grade de F ou a cobrança de H. O conteúdo futuro de `datas_falta` poderá mudar por B. `app/ponto/services/dia_pago.py:151-169`, `app/docs/CORTES.md:1216-1223`.

A dependência de implementação das três causas, portanto, não justifica transformar este saldo em fatia da DIA. `CLAUDE.md:273-275`.

## 5. DECISÃO ÚNICA

**ENCERRAR COM LINHA DE SALDO.**

DECIDIDO PELA LEI ENTRADA-DE-OBRA (2)(3) | contestável. `CLAUDE.md:263-272,282-283`.

Linha de saldo proposta para o BACKLOG, item de `app/docs/BACKLOG.md:1868`.

> FURO-APURADO-FALSE-EM-VEZ-DE-NONE — ENCERRADA SEM POUSO pela ENTRADA-COM-APETITE-V2. Achado permanece em dia_pago.py:365. Medida 19/12: 328 linhas/296 pessoas. Nenhum consumidor decisório de produto identificado. O140 estrutural fora de falhas. Autocorrigível na próxima lavra elegível após encerramento. Persistência em produção [nao verificado]. [nao verificado]

## 6. BRIEF

Sem abertura de construtor, conforme a decisão de encerramento. `CLAUDE.md:282-283`.

## 7. PERGUNTAS DE LEI

**0.**

Leis lidas que resolvem a entrada.

- L-002 — autoridade única. `app/docs/LEIS.md:60`.
- L-073 — teto temporal pelo instante ou fato encerrado. `app/docs/LEIS.md:102`.
- L-092 — preservação da exportada. `app/docs/LEIS.md:127`.
- ENTRADA-COM-APETITE-V2 — impacto, saída existente e encerramento. `CLAUDE.md:255-283`, `app/docs/CORTES.md:972`.

## 23/12 05:19 · sessao 5c39064bbb0f · - · - · origem=Ronald (tmux)

**Leitores decisórios:** nenhum encontrado com semântica de `False` = dia limpo. O vigia O140 distingue nulo de preenchido, a porta publica esse contador fora de `falhas`, e o selo mantém-no fora do veredito. `app/folha/porta_export.py:490-500,735-737,787-789,823,1394-1417`, `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:287-307,349-352,373,396-409`.

A tela, o espelho e a pauta usam outras autoridades para os furos. `app/relatorios/furos.py:138-163,175-188`, `app/ponto/services/espelho.py:371-386`, `app/ponto/services/dia_decidido.py:346-355`, `app/relatorios/pdf_espelho.py:293-297`. Prontidão usa horas e grade. `app/folha/export.py:1255-1285`.

**Leitores técnicos:** inventário do backfill identifica nulos, fotografias e DIFFs genéricos incluem todos os campos concretos, e a reversão confere igualdade integral. `app/ponto/management/commands/apurar_furo_da_exportada.py:56-67,95-113`, `app/chamados/services/foto_e4b.py:126-131,155-174,258-263,300`, `bin/snapshot_o263_comp10.py:88-108`, `bin/restore_o263_comp10.py:122-137`. Outros leitores indiretos [nao verificado].

**Auto-correção:** próxima lavra elegível após encerramento. O cron diário gera células e agenda mensal dos colaboradores tocados, portanto não garante relavrar todos os colaboradores. `app/config/crons.py:467,1240-1249`, `app/ponto/portas/celula.py:1449-1462,1518-1545`, `app/ponto/registro_batida.py:274-284`. Quantas das 328 linhas já se corrigiram [nao verificado].

Não identifiquei número faltante que determine uma decisão negocial e justifique sonda. `app/folha/porta_export.py:735-737`, `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:373,396-409`.

## 23/12 05:19 · sessao 705ff1932c32 · - · - · origem=Ronald (tmux)

**Decisão (c), encerrar a fatia 1 sem pouso.** O teto de uma construção e uma volta de verificador foi consumido. A lei admite reduzir ou encerrar, mantendo os bloqueios do pouso. `CLAUDE.md:166-174,231-233,277-283`, `app/docs/CORTES.md:972`.

A redução exigiria retirar ou restaurar à base:

- Aquisição e conferências novas de Empresa em `editar_dia`, preservando a guarda anterior e a trava original do ato humano. `app/ponto/portas/celula.py:738-779`.
- Aquisições em troca e permuta, com conferências dependentes. `app/ponto/portas/celula.py:928-935,949-950,1225-1231,1254-1255`.
- Aquisição antecipada no aceite avulso e recusas associadas. `app/chamados/services/validacao.py:763-778,826-829`.
- Nova aquisição no Resolver ordinário. `app/ponto/services/veredito_celula.py:514-532`.

Manter a aquisição nova apenas na edição avulsa ainda permite o cruzamento com a declaração C → E. A releitura isolada também não serializa a consulta da competência com o TXT. Nenhum recorte autônomo certificado foi demonstrado. Diff integral contra a base [nao verificado].

**B2 permanece saldo estrutural da ORDEM-CADASTRO-CELULA**, na fatia 3 enquanto integrar obrigatoriamente os escritores com a autoridade de entrega. Caso a integração ultrapasse o contrato ou teto da f3, fica como pendência explícita e aviso ao DP, sujeito à reabertura medida. A origem da cura continua sendo o aceite/declaração, usando a autoridade existente. `app/docs/BACKLOG.md:2231`, `app/docs/RELATO.md:191,2133`, `app/docs/LEIS.md:59,65,95,124`, `CLAUDE.md:166-174,228-235,270-283`.

| Opção | FOLGA | Fatia 3 |
|---|---|---|
| Corrigir | Poderia obter B1 do ft6 certificado, ainda sujeita à DIA, à guarda de entrega e ao pagamento externo. | Receberia portas humanas coordenadas, faltando certificar suas próprias origens. |
| Reduzir | Perde a garantia comum declaração/Resolver. | Perde a premissa de serialização dessas portas. |
| Encerrar | Continua dependendo da resolução da classe, da DIA e da autoridade de competência. Os cinco casos medidos permanecem na lista DP. | Segue seu contrato de fechamento, publicador, K1 e LU2-06, incluindo prova concorrente de integração com os escritores. | [nao verificado]

Fundamentos `app/docs/BACKLOG.md:12,1165,2231`, `app/docs/RELATO.md:2186,2725,2871`, `app/ponto/services/fechamento.py:1635-1661,1773-1798`, `app/holerite/management/commands/processar_lote_holerite.py:124-147`, `app/docs/CORTES.md:702`, anexo x5 §5.

O corte de ato humano da O121 possui autorização literal restrita ao ato do admin em competência com TXT gerado e aberta. Ele não cobre a corrida ordinária do aceite. `app/docs/CORTES.md:989`, `CLAUDE.md:193-197`.

**Perguntas de lei: 0.** `CLAUDE.md:198-207,228-235,250-283`, `app/docs/LEIS.md:140`.

_6686 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
