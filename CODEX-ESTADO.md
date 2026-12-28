# CODEX-ESTADO

> Ultima resposta processada: **28/12/2026 05:17** · publicado em **28/12/2026 05:17** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 28/12 05:17 · sessao e2a4aa6bfc02 · ESCOPO-POR-BASE · verificador · origem=Code

RESUMO: bloqueia 5 | fila 8 | commit 3124030f54ebc542abe2501e436014887eda4e72 | proximo: voltar ao Ronald | onde: app/core/credenciais.py:298

## Bloqueios

1. **P1 — Troca da própria senha durante a promoção.** C redefine a senha de T, entra como T e inicia uma troca de senha. S promove T depois da conferência da senha atual e antes da gravação. C prossegue, sobrescreve a provisória e consegue entrar como superusuário. O escritor não relê a credencial sob trava. Mesma classe do bloqueio 1 de x_4. `app/core/views.py:286-299`, `app/core/credenciais.py:298-306`, `app/api/views.py:2880-2915`, `app/api/views_core.py:1203-1238`. RED faltante: intercalar a promoção no RED70 e exigir a sobrevivência da provisória.

2. **P1 — WebView atravessa a promoção.** C autentica a emissão do link como T. S promove T e inutiliza os tokens existentes. C conclui a emissão depois disso e consome o novo link. O bridge autentica com a conta já promovida. Também há janela entre marcar o token consumido e carregar seu usuário. Mesma classe do bloqueio 1 de x_4. `app/api/views.py:2995-3024`, `app/core/credenciais.py:267`, `app/core/views.py:1252-1259`. RED faltante: intercalar a promoção nos dois momentos do bridge real.

3. **P2 — Provisória apresentada na ficha errada.** S confirma a promoção de T, seleciona outra conta enquanto o POST está pendente e recebe a resposta depois de carregar a segunda ficha. A senha de T substitui essa ficha sem identificar T. O reset anterior identifica expressamente o titular. Regressão da volta. `app/templates/core/config/usuarios_ad.html:112-125,185-192,220-228`. RED faltante: variante do navegador da linha 191 com resposta retida e seleção de outra conta.

4. **P3 — Agendamento substituído pode voltar.** C agenda T para D1 e inicia edição ordinária do cadastro. S promove T e substitui o agendamento por D2. C conclui o save antigo, restaurando D1 e seu motivo. O histórico de D1 continua existente e o cron aceita essa intenção antiga, bloqueando T. Mesma classe de corrupção silenciosa do bloqueio 5 de x_4, agravada pela dispensa de ator na efetivação. `app/colaboradores/views.py:1601-1606`, `app/colaboradores/services/colaborador.py:159-168`, `app/colaboradores/services/desligamento.py:161-187,200-209`. RED faltante: variante intercalada do RED22.

5. **P5 — Formulário antigo ainda restaura CPF.** C abre a edição de uma conta comum com CPF A. S altera para B. C envia o formulário antigo depois da alteração. A view carrega B, interpreta A como troca intencional e grava novamente A na pessoa e na conta. O teste atual intercala somente depois da leitura da instância. Mesma classe do bloqueio 5 de x_4. `app/templates/colaboradores/editar.html:48`, `app/colaboradores/views.py:1492-1496,1561-1569,1601-1606`. RED faltante: GET anterior à alteração e POST posterior, exigindo preservação de B.

## Demais conferências

- **P1:** promoção sequencial troca a senha dentro do atomic. Rebaixamento conserva a senha. Senha anterior, sessão anterior, JWT carimbado e token WebView pendente têm provas sequenciais. `app/core/views_usuarios.py:83-105`, `app/core/tests/test_chave_contas.py:151-189`.
- **Admin:** criação por comum recusada. Promoção de conta existente troca a senha dentro da transação. `app/core/admin.py:117-118,153-174`. Troca obrigatória pelo login nativo [nao verificado].
- **Sigilo:** a provisória fica fora dos valores da trilha e da URL construída. A prova consulta LogAuditoria e LogEntry. Vazamento por infraestrutura, cookies ou logs externos [nao verificado]. `app/core/credenciais.py:112-126,244-268`, `app/core/tests/test_chave_contas.py:187-189`.
- **P2:** promoção, rebaixamento e recusa sequenciais coerentes. Os demais chamadores encontrados são testes. `app/core/views_usuarios.py:84-105`, `app/templates/core/config/usuarios_ad.html:179-195`, `app/core/tests/test_u1_niveis.py:37-56`.
- **P3:** agendar conta já superusuária exige a chave. O POST manual entrega sempre uma proposta. O cron passa `None`. `app/colaboradores/services/desligamento.py:173-175`, `app/colaboradores/views.py:1719-1721`, `app/colaboradores/management/commands/efetivar_desligamentos_agendados.py:45`.
- **P4:** as quatro portas do Admin e a promoção adquirem Colaborador antes de User. Admissão cria User novo e a gaveta trabalha com LigacaoConta. Nenhum ciclo adicional demonstrado nesses caminhos. `app/core/admin.py:137-191`, `app/core/views_usuarios.py:91-92`, `app/colaboradores/views.py:1419-1449`, `app/colaboradores/services/estrutura.py:370-459`.
- **P5:** os três chamadores de produção de `salvar_inteiro` foram contemplados. A releitura protege a instância antiga e a troca expressa sincroniza o login. `app/colaboradores/views.py:438,1603-1606,1660`, `app/colaboradores/services/colaborador.py:163-168`.
- **P6:** contraprovas de leitura, senha, acesso, CPF intencional, desligamento e reativação comuns presentes. `app/core/tests/test_chave_contas.py:643-699`.
- **P7:** os REDs sequenciais têm motivo de queda no código antigo. O navegador espera condições do DOM e troca o cliente antes de entregar a ficha, sem atraso fixo para acertar a recusa. Execução [nao verificado]. `app/core/tests/test_chave_contas.py:151-221,323-342,481-494,546-560`, `app/core/tests/navegador_com_portas.py:164-171`.

## x_7 e defeito plantado

- **Selo:** passou a aceitar trilha por chamada transitiva no mesmo arquivo. A retirada da trilha de `_gravar_acesso` continua acusando `definir_acesso`. A análise é existencial, sem garantia por ramo. `app/core/tests/test_bug116_credencial_deixa_trilha.py:199-224`.
- **Travas:** o lote agora trava todos os PKs capturados ainda existentes, inclusive conta que deixou de satisfazer o filtro original. A exclusão conserva o filtro e o limite dos PKs. `app/core/admin.py:185-191`, `app/core/credenciais.py:61-62`.
- **Teste sem banco:** a porta simulada recebe a credencial e continua examinando a cascata do desligamento. `app/chamados/tests/test_os6_relogio_memoria.py:225-274`.
- **P8:** retiradas as duas menções a `is_superuser`, a guarda de `senha_de_promocao` ainda relê a conta promovida e recusa o ator comum. Isso alcança também a autopromoção. O atomic externo desfaz a gravação. Retirada também essa última guarda, o RED33 deve cair na comparação do retrato. `app/core/admin.py:153-174`, `app/core/credenciais.py:65-80,248-263`, `app/core/tests/test_chave_contas.py:83-87,437-441`. Falta prova isolada das guardas administrativas.

**Fila:** sete saldos herdados, incluindo a gaveta retirada pelo teto, conforme x_5 e x_6, mais a prova isolada do P8, dono Testes. Persistência dos saldos no registro [nao verificado]. [nao verificado]

Identidade Git, exploração em produção e resultados de execução [nao verificado]. Os bloqueios decorrem das portas de produção identificadas no código, pelo PRINCÍPIO de `CLAUDE.md:166-173`.

## 28/12 05:11 · sessao 1f19d33bb821 · PILHA-DA-BATIDA-RECALCULO-INLINE · construtor · origem=Code

RESUMO: achado | produto 299 de 480, teste 620 de 620 | proximo: Code ajustar os dublês fora da lista e executar RED-CERTO | onde: app/ponto/services/conta_pendente.py:8

Diff entregue na cópia, sem commit. Análise sintática dos 22 arquivos alterados e `git diff --check` concluídos. Certificação pelo Code **[nao verificado]**. [nao verificado]

## Decisões

| Decisão | Construção |
|---|---|
| F2-1 | Pergunta única em lote, usando os dias da obrigação e o cadastro vigente. `app/ponto/services/conta_pendente.py:8` |
| F2-2 | Obrigações financeiras sem baixa, inclusive excepcionais e esgotadas. Deduplicação por pessoa e competência. `app/ponto/services/conta_pendente.py:33` |
| F2-3 | Juiz registrado com o corte literal autorizado. `app/core/juizes.py:330` |
| F2-4 | Quarta trava antes das saídas antecipadas do classificador. `app/folha/export.py:962` |
| F2-5 | Reconferência da aprovação sob Empresa e Colaborador, com nomes dos pulados. `app/ponto/services/fechamento.py:1658`, `app/ponto/views.py:1397` |
| F2-6 | Tranca consulta toda a empresa dentro da transação, inclusive pessoas sem mensal. `app/ponto/services/fechamento.py:1820` |
| F2-7 | TXT conserva sua montagem, com o número efetivamente carimbado na trilha e a frase condicional na recusa. `app/folha/views.py:249`, `app/folha/views.py:345` |
| F2-8 | Recuperáveis excluídos da cobertura estrutural dos dois laços e do cartão, com contador persistido. Esgotados permanecem medidos. `app/folha/porta_export.py:547`, `app/folha/porta_export.py:710`, `app/folha/porta_export.py:830` |

A coleta de HE necessária ao retrato foi preservada durante a exclusão estrutural, pois esse retrato participa da decisão de entrada no TXT. `app/folha/porta_export.py:555`, `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:47`

## RED e mutantes

Provas escritas. Motivo efetivo do RED e morte dos mutantes **[nao verificado]**.

| Prova | Defeito literal a plantar |
|---|---|
| Financeiro vivo, morto, baixado e ordinário. `app/ponto/tests/test_conta_pendente.py:34` | Acrescentar `.filter(esgotado=False)` à consulta financeira. |
| Falha dupla, cinco tentativas e exclusão. `app/ponto/tests/test_conta_pendente.py:48` | `batidas = list(...)` → `batidas = []`. Separadamente, `exclusoes = list(...)` → `exclusoes = []`. |
| Deduplicação por competência. `app/ponto/tests/test_conta_pendente.py:64` | `competencia_do_fato(cadastro[cid], dia)` → `(dia.month, dia.year)`. |
| Transferência com desdobramento. `app/ponto/tests/test_conta_pendente.py:73` | Filtrar os pedidos por `pedido_recalculo__empresa_id` original. |
| Aprovação individual, cega e selecionada. `app/ponto/tests/test_aprovacao_conta_pendente.py:58` | `IGNORA_NO_SELECIONADO = ('conta_vazia',)` → `('conta_vazia', 'conta_pendente')`. |
| Travas coexistentes. `app/ponto/tests/test_aprovacao_conta_pendente.py:66` | Mover `'conta_pendente'` para o fim de `ORDEM_TRAVA`. |
| Tranca com obrigação de pessoa sem mensal. `app/ponto/tests/test_aprovacao_conta_pendente.py:76` | Retirar `raise ContaPendente(nomes)`. |
| TXT durante a espera. `app/folha/tests/test_txt_conta_pendente.py:86` | Acrescentar `'conta_pendente'` a `TRAVAS_FORA_DO_CARIMBO_DO_TXT` ou fazê-la alterar `item['status']` para `'fora'`. |
| Guarda sem mensal elegível. `app/folha/tests/test_txt_conta_pendente.py:96` | Retirar `if conta_pendente(...)`, tornando a frase incondicional. |
| Cobertura com recuperável e morto. `app/folha/tests/test_porta_conta_pendente.py:50` | `if estado == RECUPERAVEL` → `if estado == ESGOTADA`. |
| Segundo universo e cartão. `app/folha/tests/test_porta_conta_pendente.py:50`, `:58` | `_com_dado - _vistos - recuperaveis` → `_com_dado - _vistos`. Separadamente, retirar o `continue` do cartão. |
| Persistência do contador. `app/folha/tests/test_porta_conta_pendente.py:67` | `'contas_chegando': r.get('contas_chegando', 0)` → `'contas_chegando': 0`. |
| Custo com 1 e 300 pessoas. `app/ponto/tests/test_conta_pendente.py:81` | Substituir a consulta em lote por consultas dentro de um laço por pessoa. |

## Concorrência e TXT

- **Concorrência:** `TransactionTestCase`, conexões independentes e barreiras com prazo. Foram escritas as intercalações de batida primeiro, obrigação sem pedido primeiro e aprovação primeiro. Mutantes: `pendentes = conta_pendente(...)` → `pendentes = {}`, antecipar a consulta para antes de `travar_entrega` ou deslocar a escrita para fora do `atomic`. `app/ponto/tests/test_aprovacao_conta_pendente.py:127`
- **Dois TXT:** isolamento por rollback integral entre os cliques, confrontando conteúdo, matrícula, rubrica, quantidade, tentativa e carimbo. A prova também consulta a HE nova pela L-097 e exige mudança efetiva de veredito. Mutantes: retirar `transaction.set_rollback(True)`, conferir apenas a fotografia anterior ou omitir a mudança de veredito. `app/folha/tests/test_txt_conta_pendente.py:115`
- **Caso de origem:** col707, 24/12/2026, 07:00:07, competência 01/2027. A fixture sintética foi ampliada com rubrica exportável conhecida e aprovação durante a espera. Valores reais de produção **[nao verificado]**. `app/ponto/tests/test_batida_recalculo_fila_igualdade.py:199`

Execução PostgreSQL, igualdade efetiva dos TXT e medição das consultas **[nao verificado]**.

## Testes vizinhos [nao verificado]

- Quarta trava e mensagem nominal. `app/ponto/tests/test_botao_aprovar_le_o_juiz.py:125`
- Trava antes da saída antecipada do classificador. `app/folha/tests/test_contrato_export_um_juiz.py:153`
- Carimbo do TXT sem dispensa da pendência. `app/folha/tests/test_txt_le_a_celula_e_o_juiz.py:284`
- Quantidade efetivamente aprovada. `app/folha/tests/test_porta_folha.py:44`
- Reconferência sob as duas travas. `app/ponto/tests/test_recalculo_apaga_aprovacao.py:271`
- Exibição condicional da exclusão medida. `app/folha/tests/test_porta_do_export.py:589`

## Achado fora da lista autorizada

Três fixtures sem banco precisam fornecer a nova resposta do juiz por meio de seus dublês:

- `app/ponto/tests/test_ramo2b_porta_7a_testemunha.py:11`
- `app/folha/tests/test_ferias_com_batida.py:116`, compartilhada também por `app/folha/tests/test_retrato_portas_ferias_com_batida.py:81`
- `app/folha/tests/test_raiox_dias_deriva.py:26`

Esses arquivos estão fora da lista desta entrega. O efeito na suíte permanece **[nao verificado]**. [nao verificado]

## O que os lotes 2 e 3 recebem

Mapa por `(colaborador_id, mês, ano)`, com estados `RECUPERAVEL` e `ESGOTADA`, disponível para os leitores financeiros e suas telas. `app/ponto/services/conta_pendente.py:4`

**Pendente de certificação:** RED-CERTO, mutantes, suíte inteira, concorrência, igualdade dos TXT, custos efetivos e opus final **[nao verificado]**. [nao verificado]

LEI-AKITA: origem=app/ponto/services/conta_pendente.py:8, testemunha=EventoCelula.pedido_recalculo e marca da batida, RED=os do lote 1, quem-mais-le=aprovação, TXT, medida e telas, juizes novos=conta_pendente (CORTES.md:2244), padrao=Single Source of Truth

## 28/12 05:04 · sessao f41ac44dcfd7 · FOLHA-GESTAO-ETAPA-3 · leitura · origem=Code

RESUMO: achado | tempo estimado 15 min [nao verificado] | perguntas de lei: 0 | onde: app/folha/views_retrato.py:164

```python
"""Sonda FOLHA-GESTAO-ETAPA-3. Django carregado. PostgreSQL de ensaio."""
import sys
sys.dont_write_bytecode = True
import logging
import os
import re
from html.parser import HTMLParser
from statistics import median
from time import perf_counter
from urllib.parse import urlencode
from unittest.mock import patch

from django.contrib.auth import get_user_model
from django.core.cache import cache
from django.db import connection, transaction
from django.test import RequestFactory, override_settings
from django.urls import resolve, reverse

from colaboradores.mixins import tem_acao
from colaboradores.models import Empresa, PreferenciaUI
from folha.views_gestao import gestao_folha

logging.disable(logging.CRITICAL)
RF = RequestFactory()
ERROS = 0
COLS = "pront folha causa trabalhadas noturnas extras dsr abertos status".split()
ROT = dict(total="Total", ativos="Ativos", desligados="Desligados",
           outros="Afast./férias", aprovados="Aprovados", pendentes="Pendentes",
           turno_aberto="Turno aberto", sem_escala="Sem escala",
           sem_ancora="Sem âncora", sem_calculo="Sem cálculo")
GRUPOS = list(ROT)[4:]


class No:
    def __init__(self, tag="", attrs=()):
        self.tag, self.a, self.c = tag, dict(attrs), []

    def filhos(self, tag=None):
        return [n for n in self.c if isinstance(n, No) and (tag is None or n.tag == tag)]

    def todos(self, tag=None):
        for n in self.filhos():
            if tag is None or n.tag == tag:
                yield n
            yield from n.todos(tag)

    def bruto(self):
        return "".join(n.bruto() if isinstance(n, No) else n for n in self.c)

    def txt(self):
        return " ".join(self.bruto().split())


class HTML(HTMLParser):
    VAZIOS = set("area base br col embed hr img input link meta param source track wbr".split())

    def __init__(self, conteudo):
        super().__init__()
        self.raiz = No()
        self.pilha = [self.raiz]
        self.feed(conteudo)
        self.close()

    def handle_starttag(self, tag, attrs):
        n = No(tag, attrs)
        self.pilha[-1].c.append(n)
        if tag not in self.VAZIOS:
            self.pilha.append(n)

    def handle_startendtag(self, tag, attrs):
        self.pilha[-1].c.append(No(tag, attrs))

    def handle_endtag(self, tag):
        for i in range(len(self.pilha) - 1, 0, -1):
            if self.pilha[i].tag == tag:
                del self.pilha[i:]
                break

    def handle_data(self, data):
        self.pilha[-1].c.append(data)


def url(rota, **q):
    return reverse(rota) + "?" + urlencode(q)


def pedido(view, endereco):
    r = RF.get(endereco)
    r.user = get_user_model().objects.get(pk=USUARIO)
    r.resolver_match = resolve(r.path_info)
    return r


def resposta(view, r):
    resp = view(r)
    if resp.status_code != 200:
        raise RuntimeError("HTTP")
    return resp


def html(view, endereco):
    resp = resposta(view, pedido(view, endereco))
    return HTML(resp.content.decode(resp.charset)).raiz


def linha(tr, antiga):
    td = {n.a["data-col"]: n for n in tr.filhos("td") if "data-col" in n.a}
    c = {k: td[k].txt() for k in COLS if k != "folha"}
    c["_escala"] = td["escala"].txt()
    c["_estado"] = tr.a.get("data-status", "")
    c["status"] = next(n.txt() for n in td["status"].todos("span")
                       if "badge" in n.a.get("class", "").split())
    if antiga:
        p = td["pront"].filhos("span")[0]
        bs = p.filhos("b")
        c["pront"] = bs[0].txt() if bs else p.txt()
        itens = p.filhos()
        depois = itens[itens.index(bs[0]) + 1:] if bs else []
        c["folha"] = " ".join(n.txt() for n in depois + td["pront"].filhos("a")
                              if n.txt())
    else:
        c["folha"] = td["folha"].txt()
    return int(tr.a["data-colab" if antiga else "data-pessoa"]), c


def paginas(view, endereco, antiga=False):
    dados, visitadas, primeira = [], set(), None
    while endereco:
        if endereco in visitadas:
            raise RuntimeError("paginacao_circular")
        visitadas.add(endereco)
        doc = html(view, endereco)
        primeira = doc if primeira is None else primeira
        marca = "data-colab" if antiga else "data-pessoa"
        dados.extend(linha(tr, antiga) for tr in doc.todos("tr") if marca in tr.a)
        if antiga:
            endereco = next((tr.a["hx-get"] for tr in doc.todos("tr")
                             if "offset=" in tr.a.get("hx-get", "")), "")
            if endereco:
                view = fechamento_linhas
        else:
            endereco = next((a.a["href"] for nav in doc.todos("nav")
                             if nav.a.get("aria-label") == "Páginas de pessoas"
                             for a in nav.todos("a") if a.txt() == "Próxima"), "")
    if len(dados) != len(dict(dados)):
        raise RuntimeError("id_repetido")
    return primeira, dict(dados)


def pilulas(doc, antiga=False):
    if antiga:
        bloco = next(n for n in doc.todos("div") if n.a.get("class") == "fc-topo")
    else:
        bloco = next(n for n in doc.todos("div")
                     if any(f.txt() == "Situação" for f in n.filhos("div")))
    out = {}
    for n in bloco.todos("span"):
        if "hx-stat" not in n.a.get("class", "").split() or not n.filhos("b"):
            continue
        b = n.filhos("b")[-1].txt()
        rotulo = n.txt().removesuffix(b).strip()
        out[rotulo] = (int(b.replace(".", "").replace("\xa0", "")),
                       re.search(r"location.href='([^']+)'", n.a.get("onclick", "")))
    return out


def membros(dados, antigo=False):
    from colaboradores.models import Colaborador
    from colaboradores.services.desligamento import esta_desligado
    m = {k: set() for k in ROT}
    m["total"] = set(dados)
    for c in Colaborador.objects.filter(pk__in=dados).only("situacao"):
        m["ativos" if c.situacao == "ativo" else
          "desligados" if esta_desligado(c) else "outros"].add(c.pk)
    for cid, r in dados.items():
        for k, cond in (
            ("aprovados", r["status"] == "Aprovado"),
            ("pendentes", r["status"] == "Pendente" and r["_estado"] != "exportado"),
            ("turno_aberto", int(r["abertos"]) > 0),
            ("sem_escala", r["_escala"] == "A definir"),
            ("sem_calculo", r["status"] == "Sem dados"),
        ):
            if cond:
                m[k].add(cid)
    return m


def comparar(emp, mes):
    q = dict(empresa=emp, mes=mes, ano=2026)
    qold = dict(q, empresa="" if emp == "todas" else emp)
    velho, a = paginas(fechamento_mensal, url("ponto:fechamento", **qold), True)
    novo, b = paginas(gestao_folha, url("folha:gestao_folha", **q, modo="colunas"))
    motivos = html(gestao_folha, url("folha:gestao_folha", **q))
    comuns = a.keys() & b.keys()
    excecao = {i for i in comuns if a[i]["_estado"] == "exportado" and b[i]["status"] == ""}
    print("LINHAS antigo/novo", len(a), len(b), "exclusivos", len(a.keys()-b.keys()), len(b.keys()-a.keys()))
    print("ORDEM", list(a) == list(b), "EXPORTADO excecao", len(excecao), sorted(excecao)[:5])
    for k in COLS:
        dif = [i for i in comuns if a[i][k] != b[i][k] and not (k == "status" and i in excecao)]
        print("COLUNA", k, len(dif), sorted(dif)[:5])
    va, vb = membros(a, True), membros(b)
    pa, pb, pm = pilulas(velho, True), pilulas(novo), pilulas(motivos)
    for k, rot in ROT.items():
        n = len(vb[k])
        if k == "sem_ancora" and emp == "todas":
            print("QUADRO", k, "ausente", rot not in pb and rot not in pm)
            continue
        if k in GRUPOS:
            item = pb.get(rot)
            href = item[1].group(1) if item and item[1] else url(
                "folha:gestao_folha", **q, modo="colunas", situacao=k)
            _, filtradas = paginas(gestao_folha, href)
            n = len(filtradas) if k == "sem_ancora" else n
            print("FILTRO", k, len(filtradas), "ok",
                  set(filtradas) <= b.keys() if k == "sem_ancora" else set(filtradas) == vb[k])
        rotold = {"sem_ancora": "Sem ancora", "sem_calculo": "Sem calculo"}.get(k, rot)
        antigo = pa.get(rotold, (None, None))[0]
        col = pb.get(rot, (None, None))[0]
        mot = pm.get(rot, (None, None))[0]
        esperado = n or None
        print("QUADRO", k, "motivos", mot, "colunas", col, "linhas", n,
              "antigo_visivel", antigo, "antigo_linhas", len(va[k]) if k != "sem_ancora" else None,
              "ok_colunas", col == esperado,
              "ok_motivos", mot == (None if k == "sem_ancora" else esperado))


def peso(emp, mes):
    amostras = []
    for _ in range(3):
        r = pedido(gestao_folha, url("folha:gestao_folha", empresa=emp, mes=mes, ano=2026))
        consultas = []
        def contar(execute, sql, params, many, context):
            consultas.append(1)
            return execute(sql, params, many, context)
        with connection.execute_wrapper(contar):
            t = perf_counter()
            resposta(gestao_folha, r)
            amostras.append((len(consultas), round((perf_counter()-t)*1000, 2)))
    print("PESO", amostras, "MEDIANA consultas/ms", *(median(v) for v in zip(*amostras)))


def rodar(func, recortes):
    global ERROS
    for emp, mes in recortes:
        print(func.__name__, "empresa", emp, "competencia", mes, 2026)
        try:
            with transaction.atomic():
                func(emp, mes)
        except Exception as e:
            ERROS += 1
            print("ERRO", type(e).__name__)


try:
    with override_settings(ALLOWED_HOSTS=["testserver"], CACHES={
        "default": {"BACKEND": "django.core.cache.backends.locmem.LocMemCache"}
    }), patch.object(PreferenciaUI, "set_pref", return_value=None), transaction.atomic():
        with connection.cursor() as cursor:
            cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")
        cache.set("ia_hasner_estado", "indisponivel", timeout=None)
        USUARIO = next(u.pk for u in get_user_model().objects.filter(is_active=True)
                       .order_by("-is_superuser", "-is_staff", "pk")
                       if tem_acao(u, "ver_folha") and tem_acao(u, "ver_saude_sistema"))
        empresas = list(Empresa.objects.filter(ativa=True).order_by("pk").values_list("pk", flat=True))
        recortes = [(e, m) for m in (12, 11) for e in empresas + ["todas"]]
        rodar(peso, recortes)
        if os.environ.get("SO_PESO") != "1":
            from freezegun import freeze_time
            from django.utils import timezone
            from ponto.views import fechamento_mensal, fechamento_linhas
            with freeze_time(timezone.now()):
                rodar(comparar, recortes)
except Exception as e:
    ERROS += 1
    print("ERRO GERAL", type(e).__name__)
print("FIM ERROS", ERROS)
```

- **Paginação** antiga de 30 linhas, seguida de lotes de 100 pela sentinela HTMX. Nova de 50 linhas. `app/ponto/views.py:1085`, `app/ponto/views.py:1183`, `app/templates/ponto/_fech_lote.html:8`, `app/folha/views_gestao.py:185`.
- **Identidade** antiga `data-colab`, nova `data-pessoa`. `app/templates/ponto/_fech_linha.html:2`, `app/templates/folha/_gestao_colunas.html:10`.
- **Decoradores** atravessados normalmente com usuário autenticado e autorizado. `app/ponto/views.py:1066`, `app/folha/views_gestao.py:32`, `app/folha/views_gestao.py:367`.
- **Gravação evitada** substituindo `PreferenciaUI.set_pref` durante a sonda. Cache exclusivamente em memória e transação PostgreSQL somente leitura. `app/folha/views_retrato.py:164`, `app/colaboradores/models.py:212`, `app/core/context_processors_ia.py:29`, `app/pautas/context_processors.py:33`.
- **Achado de texto** `sem vigencia` versus `sem vigência`, `sem calculo` versus `sem cálculo` e `✓` versus `✓ Entra` contam como diferenças. `app/templates/ponto/_fech_linha.html:9`, `app/templates/ponto/_fech_linha.html:16`, `app/templates/folha/_gestao_pessoa.html:9`, `app/templates/folha/_gestao_colunas.html:28`.
- **Sem âncora** é contado ao abrir colunas, por depender das travas do juiz. `app/folha/services/gestao_fechamento.py:35`, `app/folha/services/gestao_fechamento.py:85`.
- **Pendentes** na tela antiga tem contador agregado oculto. A referência da sonda é a etiqueta individual, com a exceção exportado prevista em x_5. `app/templates/ponto/fechamento.html:167`, `app/templates/ponto/_fech_linha.html:72`.
- **Todas as empresas** tem diferença potencial de universo, pois a nova restringe às empresas visíveis. `app/folha/services/gestao_fechamento.py:60`, `app/ponto/services/fechamento.py:569`.
- Execução, `ast.parse`, resultados, duração efetiva e compatibilidade com `3935de20b` [nao verificado].

## 28/12 04:58 · sessao af9aa216b960 · PILHA-DA-BATIDA-RECALCULO-INLINE · leitura · origem=Code

RESUMO: achado | linhas mudadas 139 | tempo estimado da rodada inteira 45 min | perguntas de lei: 0 | onde: preparo, chave da empresa, relógio, quitação e projeção final [nao verificado]

```diff
--- a/roteiro.py
+++ b/roteiro.py
@@ -74,18 +74,19 @@
     django.setup()
 
-    from django.conf import settings
     from django.db import connections, transaction
     from django.db.models import Max
     from django.utils import timezone
 
     from colaboradores.models import Colaborador
-    from ponto.models import Batida, FechamentoMensal, DiaPago
+    from colaboradores.services.estrutura import atualizar_empresa
+    from core.models import LogAuditoria
+    from chamados.models import PerguntaDisputa
+    from ponto.models import Batida, FechamentoMensal, DiaPago, DecisaoHE
     from ponto import registro_batida as registro, turnos
     from ponto.services import fechamento
     from escala.models import EventoCelula
     from chamados import reconciliador
 
-    settings.PILHA_MEDIDA_FILA = jeito == "B"
     registro.exigir_banco_de_ensaio("pilha_medida")
 
     erros = Counter()
@@ -101,6 +102,8 @@
     dias_esperados = {}
     mensais_a = defaultdict(list)
     baixas_visiveis = {}
+    quitacoes_visiveis = {}
+    falhas_sem_pedido = set()
     eventos = {}
     cron = Counter()
     bloqueios = Counter()
@@ -201,7 +204,7 @@
             # O consumidor adia alguns eventos e eles ficam na fila, como na producao: passa ate parar de baixar.
             while len(passadas) < 8:
                 n = reconciliador.eventos_pendentes().count()
-                r = reconciliador.consumir_eventos_celula(limite=100, prazo_s=PRAZO_PREPARO)
+                r = reconciliador.consumir_eventos_celula(limite=max(100, n))
                 passadas.append([n, reconciliador.eventos_pendentes().count(), r["adiados"], r["falhas"]])
                 print("PASSADA", *passadas[-1], flush=True)
                 if passadas[-1][1] >= n and not r["falhas"]:
@@ -244,6 +247,12 @@
     lote = lote[:LIMITE] if LIMITE else lote
     n = len(lote)
     exigir(n > 0, "fotografia sem rajada elegivel")
+
+    empresas = {b.colaborador.empresa_id: b.colaborador.empresa for b in lote}
+    for empresa in empresas.values():
+        atualizar_empresa(empresa, batida_recalculo_na_fila=jeito == "B")
+        exigir(registro.batida_recalculo_na_fila(empresa.pk) == (jeito == "B"),
+               "chave nao gravada")
 
     perfil = Counter(
         (int((b.criado_em - ini).total_seconds()),
@@ -283,6 +292,7 @@
     ultimo_evento = EventoCelula.objects.aggregate(
         maior=Max("pk")
     )["maior"] or 0
+    ultimo_log = LogAuditoria.objects.aggregate(maior=Max("pk"))["maior"] or 0
     pendentes_iniciais = reconciliador.eventos_pendentes().count()
 
     # Captura os dias entregues pela porta em ambos os jeitos.
@@ -327,15 +337,27 @@
         if not da_batida:
             return mensal_real(mes, ano, *args, **kwargs)
 
-        sem_dia = kwargs.setdefault("lavras_sem_dia", set())
-        retorno = mensal_real(mes, ano, *args, **kwargs)
-        with mutex:
-            mensais_a[original].append(
-                (mes, ano, bool(retorno) and not sem_dia)
-            )
+        retorno, vetos = mensal_real(
+            mes, ano, *args, retornar_barrados=True, **kwargs)
+        def confirmar():
+            with mutex:
+                mensais_a[original].append(
+                    (mes, ano, bool(retorno) or
+                     "competencia_entregue" in vetos.values(),
+                     timezone.now()))
+        transaction.on_commit(confirmar)
         return retorno
 
     fechamento.recalcular_fechamento_mes = mensal_observado
+
+    def registrar_observado(*args, **kwargs):
+        def capturar(execute, sql, params, many, context):
+            retorno = execute(sql, params, many, context)
+            if sql.lstrip().upper().startswith('INSERT INTO "PONTO_BATIDA"'):
+                transaction.on_commit(lambda: setattr(local, "commit_em", timezone.now())) [nao verificado]
+            return retorno
+        with connections["default"].execute_wrapper(capturar):
+            return registro.registrar_batida(*args, **kwargs)
 
     # N conexões da rajada, uma do cron e uma do observador.
     N = min(n, 80)
@@ -355,6 +377,7 @@
                 try:
                     colab = Colaborador.objects.get(pk=b.colaborador_id)
                     local.original = b.pk
+                    local.commit_em = None [nao verificado]
 
                     inicio = time.monotonic()
                     with mutex:
@@ -364,7 +387,7 @@
                         max_ativos = max(max_ativos, ativos)
 
                     try:
-                        nova, conflito = registro.registrar_batida(
+                        nova, conflito = registrar_observado(
                             colab, b.timestamp, b.tipo, "app",
                             autoridade_humana=False,
                             canal=b.canal,
@@ -393,10 +416,11 @@
                            and not conexao.run_on_commit,
                            "transacao residual")
 
+                    exigir(local.commit_em is not None, "commit nao observado") [nao verificado]
                     resultado.update(
                         pk=nova.pk,
                         cid=nova.colaborador_id,
-                        criado_em=nova.criado_em,
+                        commit_em=local.commit_em, [nao verificado]
                         segundos=fim_porta - inicio,
                         atraso_disparo=max(0, inicio - previsto),
                     )
@@ -435,7 +459,8 @@
 
                 with reconciliador.consumidor_exclusivo() as pegou:
                     if pegou:
-                        r = reconciliador.consumir_eventos_celula()
+                        r = reconciliador.consumir_eventos_celula(
+                            prazo_s=reconciliador.PRAZO_CONSUMO_S)
                         with mutex:
                             cron["disparos"] += 1
                             cron["falhas"] += r["falhas"]
@@ -460,7 +485,7 @@
         # app/escala/models.py:2027-2028
         linhas = list(EventoCelula.objects.filter(
             pk__gt=ultimo_evento,
-            pedido_recalculo__has_key="batida_id",
+            pedido_recalculo__tipo="batida",
         ).values(
             "pk", "colaborador_id", "data",
             "pedido_recalculo", "recalculado_em",
@@ -474,6 +499,17 @@
             eventos[pk] = linha
             if linha["recalculado_em"] is not None:
                 baixas_visiveis.setdefault(pk, agora)
+
+        for pk, acao in LogAuditoria.objects.filter(
+            pk__gt=ultimo_log, modelo="Batida", acao__in=(
+                "quitar_recalculo_batida",
+                "recalculo_batida_falhou",
+                "tentativa_recalculo_batida",
+            ),
+        ).values_list("objeto_id", "acao"):
+            if acao == "quitar_recalculo_batida":
+                quitacoes_visiveis.setdefault(pk, timezone.now())
+            else:
+                falhas_sem_pedido.add(pk)
 
     threads = [
         threading.Thread(target=executar_batidas, daemon=True)
@@ -494,7 +530,7 @@
         pronta.wait(timeout=35)
         verificar_sessoes(db)
 
-        inicio_monotono = time.monotonic() + 1
+        inicio_monotono = time.monotonic() + 61 - (time.time() + 1) % 60
         partida.set()
 
         indice = 0
@@ -533,6 +569,7 @@
     except Exception:
         errar("instrumento")
     finally:
+        janela_fim_em = timezone.now()
         parar.set()
         ate_cron = time.monotonic() + PRAZO_PARADA_CRON
         partida.set()
@@ -601,52 +638,47 @@
         erros["pedido_estranho"] += 1
 
     atrasos = []
-    vetos = Counter()
+    atrasos_visiveis = []
+    sem_carimbo = 0
     censuradas = 0
 
     for r in boas:
         original = r["original"]
         comps = esperadas.get(original, set())
         if jeito == "A":
-            feitas = mensais_a[original]
-            realizadas = {(m, a) for m, a, ok in feitas if ok}
-            if realizadas != comps:
+            feitas = [f for f in mensais_a[original] if f[3] <= janela_fim_em]
+            realizadas = {(m, a) for m, a, ok, t in feitas if ok}
+            if not comps or realizadas != comps:
                 erros["mensal_A_incompleto"] += 1
+                censuradas += 1
+            else:
+                atrasos.append((max(f[3] for f in feitas) - r["commit_em"]).total_seconds()) [nao verificado]
             if len(feitas) != len(comps):
                 erros["mensal_A_repetido_ou_ausente"] += 1
             continue
 
         pedidos = por_batida[r["pk"]]
-        realizados = set()
-        vistos = []
-        for e in pedidos:
-            comp = fechamento.competencia_do_fato(
-                colabs[r["cid"]], e["data"]
-            )
-            realizados.add(comp)
-            resultado = e["pedido_recalculo"].get("resultado_medida")
-            if (e["pk"] in baixas_visiveis and resultado == "lavra"):
-                vistos.append(baixas_visiveis[e["pk"]])
-            elif resultado:
-                vetos[resultado] += 1
-
-        if realizados != comps or len(pedidos) != len(comps):
+        realizados = {
+            (e["pedido_recalculo"]["mes"], e["pedido_recalculo"]["ano"])
+            for e in pedidos
+        }
+        if not realizados <= comps or len(pedidos) != len(realizados):
             erros["cobertura_B"] += 1
 
-        if pedidos and len(vistos) == len(pedidos) and realizados == comps:
-            atrasos.append(
-                (max(vistos) - r["criado_em"]).total_seconds()
-            )
-        else:
+        quitada = quitacoes_visiveis.get(r["pk"])
+        if not comps or quitada is None or any(
+            e["pk"] not in baixas_visiveis for e in pedidos
+        ):
             censuradas += 1
+            continue
+
+        atrasos_visiveis.append((quitada - r["commit_em"]).total_seconds()) [nao verificado]
+        if pedidos:
+            atrasos.append((max(e["recalculado_em"] for e in pedidos)
+                            - r["commit_em"]).total_seconds()) [nao verificado]
+        else:
+            sem_carimbo += 1
 
     if jeito == "B":
         erros["fila_incompleta"] += censuradas
 
@@ -680,6 +712,25 @@
             (cid, mes, ano, sorted(fm, key=str), sorted(dp, key=str))
         )
 
+    perguntas = PerguntaDisputa.objects.filter(
+        colaborador_id__in=colabs
+    ).values_list(
+        "colaborador_id", "data_evento", "motivo", "instancia_marco",
+        "conversa", "batida_origem__timestamp", "batida_origem__tipo",
+        "origem_marco", "tipo_resposta", "opcoes", "pergunta",
+        "resposta_colab", "via_resolucao", "pendencia_admin",
+        "veredito_lavrado", "respondida_em", "validada_em", "materializada_em",
+    )
+    perguntas = [(*r[:-3], *(v is not None for v in r[-3:])) for r in perguntas]
+    decisoes = DecisaoHE.objects.filter(
+        colaborador_id__in=colabs
+    ).values_list(
+        "colaborador_id", "data", "estado", "minutos_na_decisao",
+        "origem", "motivo", "decidida_por_id", "revogada_motivo",
+        "minutos_na_revogacao", "revogada_em",
+    )
+    decisoes = [(*r[:-1], r[-1] is not None) for r in decisoes]
+
     resultado = {
         "universo": n,
         "foto_total": len(foto),
@@ -699,13 +750,21 @@
         "atraso_disparo_s": estatistica(
             [r["atraso_disparo"] for r in boas]
         ),
-        "fila_s": estatistica(atrasos),
+        "conta_s": estatistica(atrasos),
+        "fila_s": estatistica(atrasos if jeito == "B" else []),
+        "conta_visivel_s": estatistica(atrasos_visiveis if jeito == "B" else atrasos),
         "censuradas": censuradas,
-        "vetos": dict(vetos),
+        "contas_para_tras": censuradas,
+        "contas_sem_carimbo_quitadas": sem_carimbo,
+        "carimbos_antes_commit": sum(t < 0 for t in atrasos),
         "competencias": digest(sorted(
             (pk, sorted(comps)) for pk, comps in esperadas.items()
         )),
         "projecao_numerica": digest(projecao),
+        "projecao_perguntas": digest(sorted(perguntas, key=str)),
+        "projecao_he": digest(sorted(decisoes, key=str)),
         "pedidos_financeiros": len(eventos),
+        "pedidos_falharam": sum(e["tentativas"] > 0 for e in eventos.values()),
+        "pedidos_para_tras": sum(e["recalculado_em"] is None for e in eventos.values()),
+        "batidas_falharam_sem_pedido": len(falhas_sem_pedido & novas),
         "pendentes_iniciais": pendentes_iniciais,
         "cron": dict(cron),
         "amostras_bloqueio": dict(bloqueios),
@@ -897,7 +956,7 @@
                     stdout=subprocess.PIPE,
                     stderr=subprocess.PIPE,
                     text=True,
-                    timeout=prazo(PRAZO_PREPARO if preparo else max(310, janela + 100)),
+                    timeout=prazo(PRAZO_PREPARO if preparo else max(370, janela + 160)),
                 )
                 linhas = [
                     linha[len("RESULTADO "):]
@@ -905,8 +964,6 @@
                     for linha in p.stdout.splitlines()
                     if linha.startswith("RESULTADO ")
                 ]
-                if len(linhas) != 1:
-                    print("STDERR " + p.stderr[-1500:], flush=True)
                 exigir(len(linhas) == 1, "runner sem resultado")
                 dado = json.loads(linhas[0])
                 rodada.update(dado)
@@ -931,8 +988,6 @@
             except Exception as exc:
                 erros += 1
                 rodada["falha"] = type(exc).__name__
-                ate = getattr(exc, "stdout", None) or b""
-                rodada["ate_onde"] = (ate if isinstance(ate, str) else ate.decode())[-300:]
             finally:
                 try:
                     remover_runner(nome)
@@ -963,6 +1018,7 @@
 
         for campo in (
             "identidade", "competencias", "projecao_numerica",
+            "projecao_perguntas", "projecao_he",
             "pendentes_iniciais",
         ):
             if len({r[campo] for r in rodadas}) != 1:
```

- Chave `batida_recalculo_na_fila`, gravada pelo cadastro em `ParametroSistema`, lida por `registrar_batida`. A/B usam a mesma cópia. `app/colaboradores/services/estrutura.py:29-38`, `app/ponto/registro_batida.py:171-187`.
- Sem migration na fatia. Os campos necessários existem. `app/core/models.py:251-274`, `app/ponto/models.py:32`, `app/escala/models.py:2150-2154`.
- Obrigação gravada por competência sob o atomic da batida. `app/ponto/registro_batida.py:182-185,314-348`, `app/ponto/portas/celula.py:1763-1791`.
- **Achado:** `recalculado_em` recebe o horário tomado antes da execução do lote. Pode subestimar a espera real. O JSON mantém também a espera até a quitação visível. `app/chamados/reconciliador.py:1716,1824`, `app/ponto/portas/celula.py:1746-1759`.
- Tarefa a cada minuto, prazo de 45 segundos e advisory lock por esquema, isolado por banco. `app/config/crons.py:446`, `app/chamados/reconciliador.py:1545-1576`.
- Perguntas e decisões comparadas por projeções ordenadas, publicadas somente por hash. `app/chamados/models.py:3033-3060,3173-3214`, `app/ponto/models.py:1353-1409`.
- Rodada extra dispensada pelo teste `SeloAppOffTest.test_RED_tres_portas_off_mesmo_percurso`. Confere resposta, consultas, callbacks e mensal. `app/ponto/tests/test_selo_chokepoint_escrita.py:587-631`. Comparação direta com `3935de20b` [nao verificado].
- O instante do commit é aproximado pela confirmação ao cliente. Aplicabilidade do diff, execução, contagem de linhas e duração efetiva [nao verificado]. [nao verificado]

## 28/12 04:58 · sessao c2b634454a02 · FOLHA-GESTAO-ETAPA-3 · construtor · origem=Code

RESUMO: verde | produto 115 de 180, teste 196 de 220 | proximo: Code conferir REDs, mutantes e suite | onde: app/folha/views_gestao.py:256

Diff entregue na cópia, sem commit. Verde da conferência estática dos arquivos Python e do `git diff --check`. Certificação funcional [nao verificado]. [nao verificado]

## Decisões

- D-1. Mais integrado ao quadro Atalhos, com os cinco destinos e suas permissões existentes. `app/folha/views_gestao.py:256-294`
- D-2. Quem cobrar recebe a janela explícita da competência da empresa. `app/folha/views_gestao.py:288-290`
- D-3. Folha/Exportação utiliza o formulário vigente após troca HTMX. `app/templates/folha/gestao.html:4-5`
- D-4. Salto de página utiliza endereços canônicos nos dois modos. `app/folha/views_gestao.py:144,199`
- D-5. Janela, rescisão e permissão do espelho consumidas pelas autoridades existentes. `app/folha/views_gestao.py:14-29,224-232`
- HE por motivos utiliza os dias, minutos e endereços publicados na fotografia. `app/folha/views_gestao.py:56-69,119`

## REDs e mutantes

Morte dos mutantes e execução dos REDs na BASE [nao verificado].

| RED | Teste em `app/folha/tests/test_gestao_atalhos.py` | Mutante literal antes → depois |
|---|---|---|
| 3.1 | :36 | `'folha:raiox_export'` → `'folha:retrato_raiox'` |
| 3.2 | :40 | `'folha:exportar'` → `'folha:preview_exportacao'` |
| 3.3 | :47 | `data_ini=ini.isoformat(), data_fim=fim.isoformat()` → `**competencia` |
| 3.4 | :57 | `link('Rubricas', 'folha:lista_rubricas', **empresa)` → `link('Rubricas', 'folha:lista_rubricas')` |
| 3.5 | :61 | `link('Tela anterior', 'ponto:fechamento', **selecao)` → `link('Tela anterior', 'ponto:fechamento', **empresa)` |
| 3.6 | :84 | `{% block menu_folha_form %}gestao-form{% endblock %}` → `{% block menu_folha_form %}retrato-form{% endblock %}` |
| 3.7 | :100 | `{% voltar rotulo='Painel de Gestão' %}` → `{% voltar fallback='folha:index' rotulo='Folha de Pagamento' %}` |
| 3.8 | :109 | `r.colaborador.data_demissao` → `r.colaborador.data_admissao` |
| 3.9 | :122 | `href="{{ dia.href }}"` → `href="{{ dia.href\|cut:'&dia=' }}"`. Mutante da leitura visível `{{ dia.dia_minutos }}` → vazio. |
| 3.10 | :143 | `endereco(pagina=n)` → `rec['url'] + '?' + urlencode({'pagina': n})`. Nos motivos, `link_pagina(n)` → `rota + '?' + urlencode({'pagina': n})`. |
| 3.11 | :168 | `{% if ver_espelho and r.colaborador %}` → `{% if ver_espelho and r.colaborador and abre_pessoa %}` |
| 3.12 | :184 | `r.escala.data_inicio` → `r.colaborador.escalas.first.data_inicio` |
| Permissões de Mais | :76 | `if pode_editar:` → `if True:` nos atalhos de Exportar e Rubricas, individualmente. |

## Comparação x_4

| ID | Leitura | Onde ficou | Testemunha |
|---|---|---|---|
| R75 | Menu com recorte | `app/templates/folha/gestao.html:4-5` | RED 3.6 |
| A02 | Voltar com contexto | `app/templates/folha/gestao.html:10-12` | RED 3.7 |
| A03 | Fallback Painel de Gestão | `app/templates/folha/gestao.html:14` | RED 3.7 |
| A09 | Total clicável | `app/folha/views_gestao.py:243-247` | Bloco 1 |
| A21 | Total do universo | `app/folha/services/gestao_fechamento.py:89` | RED 1.14 |
| A22 | Ativos | `app/folha/services/gestao_fechamento.py:96` | RED 1.14 |
| A23 | Desligados | `app/folha/services/gestao_fechamento.py:96` | RED 1.14 |
| A24 | Afastados/férias | `app/folha/services/gestao_fechamento.py:96` | RED 1.14 |
| A48 | Selo de desligamento | `app/templates/folha/_gestao_colunas.html:19-22` | RED 3.8 |
| A51 | HE com link, dia e minutos | `app/templates/folha/_gestao_pessoa.html:1-4,23` | RED 3.9 |
| A70 | Seletor de página | `app/templates/folha/_gestao_colunas.html:2-8` | RED 3.10 |
| A77 | Ver espelho | `app/templates/folha/_gestao_pessoa.html:19-22` | RED 3.11 |
| A97 | Início da escala de referência | `app/templates/folha/_gestao_colunas.html:38` | RED 3.12 |
| A98 | Menu com recorte após HTMX | `app/templates/folha/gestao.html:5,16-25` | RED 3.6 |
| R39 | LED clicável | `app/templates/folha/_gestao_lista.html:40` | `app/folha/tests/test_gestao_situacao.py:329` |
| A66 | Largura persistente | `app/templates/folha/gestao.html:60` | `app/folha/tests/test_gestao_situacao.py:329` |

## Pendências

REDs na BASE, morte dos mutantes, suíte, navegador em 1920 e 1366, desempenho e igualdade com produção [nao verificado]. [nao verificado]

Compilação dos templates [nao verificado], pois o ambiente local não disponibilizou `django.conf`.

LEI-AKITA: origem `app/folha/views_gestao.py:256`, testemunhas `app/ponto/janelas.py:66` e rotas existentes, REDs em `app/folha/tests/test_gestao_atalhos.py:36-196`, quem-mais-lê Folha, juízes novos 0, padrão Single Source of Truth.

## 28/12 04:56 · sessao d7a890ab284f · - · - · origem=Ronald (tmux)

- A tarefa usa `prazo_s=45` e trava exclusiva por esquema, com isolamento entre bancos. `app/chamados/reconciliador.py:1545-1576`, `app/config/crons.py:446`.
- O preparo deve omitir `prazo_s` para evitar esperar os 2.700 segundos mesmo após drenar a fila. `app/chamados/reconciliador.py:1708-1728`.
- O commit pode ser observado com `transaction.on_commit` registrado após o INSERT da batida. `criado_em` antecede o commit. `app/ponto/models.py:84`, `app/ponto/registro_batida.py:177-187`.
- `recalculado_em` recebe o horário do início do lote. Conservar também a latência até a visibilidade da baixa. `app/chamados/reconciliador.py:1716,1824`, `app/ponto/portas/celula.py:1747-1748`.
- O teste `SeloAppOffTest.test_RED_tres_portas_off_mesmo_percurso` confere resposta, sequência SQL, leitura adicional da chave, callbacks e mensal nas três portas. `app/ponto/tests/test_selo_chokepoint_escrita.py:587-631`. Comparação direta com o commit 3935de20b [nao verificado].

## 28/12 04:55 · sessao 46dd7495da1b · - · - · origem=Ronald (tmux)

- Identidade das perguntas por colaborador, dia, motivo, instância e episódio. Compare também resposta, estado, via de resolução e presença dos carimbos. Normalize o episódio por timestamp/tipo da batida para evitar dependência da sequência de PKs. `app/chamados/models.py:3033-3060,3173-3214,4310-4326`.
- Identidade das decisões de HE por colaborador/dia, estado, minutos decididos, origem e condição de revogação. `app/ponto/models.py:1353-1409`.
- Retorne somente os hashes das projeções ordenadas, incluindo os campos textuais no digest.
- O carimbo `recalculado_em` representa o instante tomado pelo consumidor antes da lavra. A visibilidade pós-commit continua relevante como medida complementar. `app/chamados/reconciliador.py:1714-1718,1796-1824`.

## 28/12 04:52 · sessao 8dcbc3e9c7d6 · BOTAO-PRESO-NO-ENVIANDO · leitura · origem=Code

RESUMO: E | mesma classe: sim | sobra no ar: 3 | perguntas de lei: 0 | onde: CLAUDE.md:166-174

1. **Mesma classe? Sim.** Perda da trava durante um POST por recriação do botão.

   - x_3, bloqueio 2 — “recria o botão habilitado, enquanto o POST original continua”. `app/templates/holerite/_celula_parcial.html:8`
   - x_4, bloqueio 3 — “criando botões habilitados e uma fila independente enquanto o POST anterior continua”. `app/templates/core/_drawer_generico.html:24-40`

2. **Impacto.** Em 120 dias, 6 eventos de envio e 1 de disparo de job, segundo x_5. Podem corresponder ao mesmo envio. `app/holerite/servicos.py:134-141`, `app/holerite/views.py:671-678`

   - Pessoas afetadas e minutos perdidos por competência [nao verificado].
   - Impacto direto sobre o cálculo da folha: zero, pelo alcance da cura. `app/templates/holerite/_celula_lista.html:27-41`
   - Enquadramento abaixo de dez colaboradores [nao verificado]. `CLAUDE.md:263-269`

3. **R1 — Sim, quanto às regressões introduzidas pela fila.** Sem `hx-sync`, emissores distintos disparam pedidos independentes. Desaparece o descarte pela fila compartilhada. Permanece a corrida preexistente pela ordem das respostas. `app/templates/holerite/_drawer_celula.html:16`, `app/core/tests/vendor/htmx-1.9.10.min.js:1`

4. **R2 — Sim.** A regra que devolve opacidade `.75` e cursor `progress` ao Ver mais independe da fila. `app/templates/holerite/_drawer_celula.html:65`, `app/templates/holerite/_celula_lista.html:160-163`

5. **R3 — Os dois defeitos são preexistentes**, considerando a base fornecida em x_1. Identidade Git do commit de produção [nao verificado]. [nao verificado]

   | Percurso | Produção, conforme x_1 | Cura reduzida |
   |---|---|---|
   | Filtro | GET → POST → GET substitui a lista → botão novo habilitado → segundo POST possível. | Mesmo percurso. O formulário conserva o indicador, mas o botão novo está habilitado e mostra repouso. |
   | Reabertura | POST → fechar → reabrir por `fetch` → formulário novo → segundo POST possível. | Mesmo percurso. O indicador pertence ao formulário antigo. |

   Evidências: `app/templates/core/_filtro_universal.html:20-24`, `app/templates/holerite/_celula_parcial.html:8`, `app/templates/core/_drawer_generico.html:13-40,87-94`, `app/templates/holerite/_drawer_celula.html:61-65`.

   Nos estados descritos, a redução não agrava os dois defeitos. A proteção perdida continua sendo a do elemento recriado. Demais estados e execução independente [nao verificado].

6. **R4 — Proteção no servidor.**

   - **Validar e enviar:** exclui holerites já avisados. `app/holerite/servicos.py:92-93,144-157`
   - **Reenviar:** exclui os já lidos e os avisados nas últimas 24 horas. `app/holerite/servicos.py:17,103-108`
   - **Sem proteção:** dois pedidos concorrentes podem carregar o mesmo estado anterior ao carimbo. O push precede a atualização de `avisado_em`. O caminho por job também admite disparos concorrentes. `app/holerite/servicos.py:109-115`, `app/holerite/views.py:553-584,635-649`

   Duplicidade efetiva em produção [nao verificado].

7. **R5 — Bloqueiam a cura reduzida.** A distinção legal é explícita.

   - Bloqueio — “Bloqueiam a regressao criada pela volta, o bug provado no caminho da fatia”. `CLAUDE.md:167-168`
   - Saldo — “Reproducao so em memoria, com ausencia de produtor nas portas de producao pertinentes demonstrada, segue o destino do saldo”. `CLAUDE.md:170`
   - Persistindo dúvida — “Duvida bloqueia”. `CLAUDE.md:171`

   Os dois percursos têm produtores nas próprias portas dos botões curados e contrariam a trava exigida pela L5. A ausência de duplicidade medida não demonstra ausência desses produtores. `app/docs/LEIS-UI.md:56-60`, `app/holerite/views.py:605-619,734-747`

8. **DECIDIDO PELA LEI PRINCIPIO + ENTRADA-DE-OBRA (5): E — ENCERRAR | contestavel.** O teto gasto permite redução somente se satisfeitos os bloqueios vigentes. `CLAUDE.md:277-281`

   **Registro de saldo proposto:** BOTAO-PRESO-NO-ENVIANDO — encerrada sem pouso, cópia a guardar. Permanecem o defeito original nos dois botões e os dois percursos de perda da trava. Pendência estrutural de envio concorrente registrada para futura entrada, conforme `CLAUDE.md:283-284` e `app/holerite/servicos.py:92-115`.

## 28/12 04:49 · sessao da84d2271e90 · BOTAO-PRESO-NO-ENVIANDO · verificador · origem=Code

RESUMO: bloqueia 3 | fila 2 | commit 59c21acf111400f44094725402763471e8eb0871 | proximo: devolver ao construtor | onde: app/templates/holerite/_drawer_celula.html:16

**Os dois bloqueios anteriores fecharam.**

- O Ver mais recuperou opacidade `.75` e cursor `progress` durante o GET. `app/templates/holerite/_drawer_celula.html:65`.
- Filtro e envio deixaram de correr simultaneamente na mesma gaveta. `app/templates/holerite/_drawer_celula.html:16`.

**Bloqueios desta leitura**

1. **Envio clicado desaparece silenciosamente.** Regressão criada pela volta, sujeita ao `CLAUDE.md:166-171`.
   - Mudar a praça, clicar em Validar e enviar durante o GET e receber o filtro 200. O botão antigo desaparece, nenhum POST sai e o novo botão aparece em repouso. Vale para Reenviar. `app/templates/holerite/_celula_parcial.html:8`, `app/core/tests/vendor/htmx-1.9.10.min.js:1`.
   - Se houver outra mudança de filtro antes da resposta, `queue last` também elimina o envio pendente. Antes, o POST era efetivamente disparado. `app/templates/holerite/_drawer_celula.html:16`, `app/core/tests/vendor/htmx-1.9.10.min.js:1`.
   - RED necessário no caso `a`, exigindo que o primeiro clique tenha desfecho perceptível. O teste atual aceita expressamente zero POSTs e precisa clicar novamente. `app/core/tests/test_smoke_holerite_botao_envio.py:69-83`.

2. **Filtro visível diverge permanentemente da lista.** Regressão com risco de ação sobre público diferente daquele apresentado. `CLAUDE.md:166-171`.
   - Mudar a praça, reter o GET, mudar a faixa de nomes e clicar em Todos. A fila conserva apenas Todos. A primeira resposta substitui essa pílula por OOB, descartando também seu pedido. A faixa permanece alterada enquanto a lista e os contadores refletem o primeiro GET. `app/templates/core/_filtro_campos.html:59-80`, `app/templates/core/_filtro_estados.html:14-23`, `app/templates/holerite/_celula_parcial.html:8-10`, `app/core/tests/vendor/htmx-1.9.10.min.js:1`.
   - O próximo envio lê os campos atuais e pode alcançar pessoas diferentes das exibidas. Antes, os emissores distintos disparavam seus GETs, sujeitos à corrida de respostas. `app/templates/holerite/_celula_lista.html:30-39`, `app/holerite/views.py:560-581`.
   - RED necessário no percurso de concorrência, conferindo campos, lista, contador e parâmetros do POST após os três gestos. `app/core/tests/test_smoke_holerite_botao_envio.py:46-84`.

3. **Fechar e reabrir a mesma célula contorna a trava.** Bug preexistente no caminho da fatia. `CLAUDE.md:166-171`.
   - Iniciar envio, fechar pelo X, reabrir o quadrinho antes da resposta e clicar novamente. A abertura usa `fetch` e substitui o conteúdo, criando botões habilitados e uma fila independente enquanto o POST anterior continua. `app/templates/core/_drawer_generico.html:13-38`, `app/templates/core/_drawer_generico.html:87-94`, `app/templates/holerite/_quadrinho_celula.html:17`.
   - RED necessário após `pendente('POST', 1)`, fechando, reabrindo e repetindo o clique. Duplicidade efetiva em produção [nao verificado]. `app/core/tests/test_smoke_holerite_botao_envio.py:73-74`.

**Alcance e funcionamento da fila**

- Todos os pedidos HTMX internos herdam a fila, incluindo filtro, links superiores, pílulas, Ver mais e ambos os envios. O alvo próprio do filtro não interfere na herança. `app/templates/holerite/_drawer_celula.html:16-53`, `app/templates/core/_filtro_universal.html:20-24`, `app/templates/holerite/_celula_lista.html:27-39`, `app/templates/holerite/_celula_lista.html:160-163`, `app/core/tests/vendor/htmx-1.9.10.min.js:1`.
- Ficam fora a abertura externa por `fetch`, a navegação para PDFs e a tela de progresso com polling próprio. `app/templates/core/_drawer_generico.html:25-38`, `app/templates/core/_btn_pdf.html:34-45`, `app/templates/holerite/_envio_progresso.html:11-13`.
- No 200 com troca inteira, `Ne()` limpa os dados internos da gaveta antiga, inclusive a fila. A nova nasce limpa. No caso `c`, o segundo envio desaparece e a pessoa recebe somente o resultado do primeiro. `app/core/tests/vendor/htmx-1.9.10.min.js:1`, `app/core/tests/test_smoke_holerite_botao_envio.py:73-77`.
- Esperar mais de 30 segundos é aceitável pela L5 enquanto o envio permanece travado e identificado. O filtro enfileirado fica sem feedback próprio. Acima do corte de 50, há caminho por job. O timeout padrão é zero. Duração efetiva em produção [nao verificado]. `app/docs/LEIS-UI.md:56-60`, `app/holerite/views.py:600-649`, `app/core/tests/vendor/htmx-1.9.10.min.js:1`.

**Testes** [nao verificado]

- O percurso original permanece inteiro, nas duas cascas. Cairia na base pelo rótulo preso após 500 ou queda de rede. Os casos `a/b/c` detectam ausência de serialização e `d` detecta a regressão visual da volta anterior. `app/core/tests/test_smoke_holerite_botao_envio.py:56-103`, `app/core/tests/test_smoke_holerite_botao_envio.py:133-188`.
- Os casos `a/c` consolidam o descarte silencioso como comportamento esperado, deixando passar o bloqueio 1. `app/core/tests/test_smoke_holerite_botao_envio.py:75-83`, `app/core/tests/test_smoke_holerite_botao_envio.py:171-178`.

**Fila**

- Holerite/serviços — concorrência entre abas ou sessões distintas sobre os mesmos holerites. `app/holerite/servicos.py:92-115`.
- Testes Holerite — conferir repouso após POST 204, timeout, cancelamento e ausência de classe residual. `app/core/tests/test_smoke_holerite_botao_envio.py:83`, `app/core/tests/test_smoke_holerite_botao_envio.py:183-188`.

Identidade Git da cópia, execução dos REDs e resultado independente de r_3 [nao verificado].

## 28/12 04:47 · sessao 5445cfc2f6df · FOLHA-GESTAO-ETAPA-3 · construtor · origem=Code

RESUMO: verde | produto 300 de 300, teste 369 de 380 | proximo: Code conferir REDs, mutantes e suite | onde: app/folha/services/gestao_fechamento.py:100

Bloco 2 entregue na cópia, sem commit. O verde corresponde à conferência estática dos seis arquivos Python alterados e ao `git diff --check`. A certificação dos testes permanece [nao verificado]. [nao verificado]

## Decisões

- **D-1.** Detalhe pelo mensal gravado e pela projeção do bloco 1. O clique nas colunas atualiza somente a linha individual e seu detalhe. `app/folha/services/gestao_fechamento.py:100,132`
- **D-2.** Tranca, guarda e permissão controlam a oferta dos atos pela empresa da pessoa. `app/folha/services/gestao_fechamento.py:123-128`
- **D-3.** POST normal pelas portas existentes, com envelope de retorno validado. `app/templates/folha/_gestao_pessoa.html:52`, `app/ponto/views.py:1461`
- **D-4.** A volta encontra a situação e a página vigentes da pessoa, inclusive após uma recusa. `app/folha/views_gestao.py:137-178`
- **D-5.** Submissão desabilitada enquanto o POST está pendente. `app/templates/folha/gestao.html:122-137`
- **D-6.** Importação das autoridades de leitura no serviço próprio. `app/folha/services/gestao_fechamento.py:4-17`
- **Resposta 3.** A frase acompanha o aviso existente, usando `lavrado_em` do juiz de frescor. `app/folha/views_gestao.py:284-291`

## REDs e mutantes

Os mutantes abaixo ficam descritos para execução pelo Code. Sua morte permanece [nao verificado].

| RED | Teste em `app/folha/tests/test_gestao_atos.py` | Trecho antes → depois |
|---|---|---|
| 2.1 | :74 | `FechamentoMensal.objects.filter(...).order_by().first()` → `fechamento_lido(colab, mes, ano)` |
| 2.2 | :92 | `<span data-causa-evidencia>{{ r.causa.evidencia }}</span>` → vazio |
| 2.3 | :97 | `.order_by('-criado_em')[:10]` → `.order_by('-criado_em')` e, separadamente, `data_turno__range=janela` → `criado_em__range=janela` |
| 2.4 | :117 | `ler_fechamentos(rec, colunas=False)` → `ler_fechamentos(rec, colunas=True)` |
| 2.5 | :138 | `estado['situacao'] = next(...)` → `pass` |
| 2.6 | :157 | `redirect_url=_destino_ato_colaborador(...)` na recusa → `redirect_url=f"/ponto/fechamento/?mes={mes}&ano={ano}&empresa={empresa_id}"` |
| 2.7 | :169 | `_t not in IGNORA_NO_SELECIONADO` → `True` e, separadamente, `_t not in IGNORA_NO_SELECIONADO and _t != 'sem_ancora_12x36'` |
| 2.8 | :186 | `periodo_trancado(empresa_id, mes, ano)` → `periodo_trancado(rec['emp'].pk if rec['emp'] else None, mes, ano)` |
| 2.9 | :198 | `empresas_com_competencia_guardada(mes, ano, empresa_id)` → `empresas_com_competencia_guardada(mes, ano)` |
| 2.10 | :208 | `tem_acao(user, 'editar_folha')` → `tem_acao(user, 'ver_folha')` |
| 2.11 | :217 | `botao.disabled = true` → `botao.disabled = false` |
| 2.12 | :235 | `return caminho + '?' + urlencode(estado)` → `return dict(parse_qsl(contexto_volta(request)))['destino']` |
| 2.13 | :249 | `fechamento_lido(fechamento.colaborador, fechamento.mes, fechamento.ano)` → `fechamento_lido(fechamento.colaborador, int(mes), int(ano))` |
| 2.14 | :261 | `for f in rec['frescor_aviso']` → `for f in ([] if request.GET.get('retorno_ato') == '1' else rec['frescor_aviso'])` |
| 2.16 | :261 | `timezone.localtime(f['lavrado_em'])` → `timezone.localtime(timezone.now())`. Mutante de exibição permanente: `for f in rec['frescor_aviso']` → `for f in rec['frescor_aviso'] or [dict(rotulo_admin='', lavrado_em=rec['atualizado'])]` |

### RED 2.15 — matriz A10

As células T4, T5 e T6 estão identificadas por `subTest`, com prova das ofertas, desabilitação e resultados pelas portas reais. `app/folha/tests/test_gestao_atos.py:283`

| Estado | T4: mutante da etiqueta | T5 e T6: oferta esperada |
|---|---|---|
| S0 | `'Sem dados'` → `'Pendente'` | Ambas ausentes |
| S1 | `'Pendente'` → `'Aprovado'` | Aprovar disponível |
| S2 | `'T. Aberto'` → `'Pendente'` | Aprovar desabilitado |
| S3 | `'Aprovado'` → `'Pendente' if not turnos else 'Aprovado'` | Reabrir disponível |
| S4 | `'Aprovado'` → `'T. Aberto' if turnos else 'Aprovado'` | Reabrir disponível |
| S5 | `''` → `'Pendente' if not turnos else ''` | Aprovar disponível |
| S6 | `''` → `'T. Aberto' if turnos else ''` | Aprovar desabilitado |

Mutantes de oferta e resultado, aplicáveis individualmente às células da matriz:

- Oferta sem mensal: `{% if r.ato %}` → `{% if r.ato or not r.fechamento %}`. `app/templates/folha/_gestao_pessoa.html:46`
- Inversão da oferta: `'reabrir' if mensal.status == 'aprovado' else 'aprovar'` → `'aprovar' if mensal.status == 'aprovado' else 'reabrir'`. `app/folha/services/gestao_fechamento.py:128`
- Desabilitação: `disabled` → vazio. `app/templates/folha/_gestao_pessoa.html:63`
- Resultado da aprovação: `_fech.aprovar(fechamento, por=request.user)` → `pass`. `app/ponto/views.py:1563`
- Resultado da reabertura: `_fech.reabrir(f)` → `pass`. `app/ponto/views.py:1500`

A matriz também percorre os sete estados sob tranca, guarda e ausência da permissão de edição. `app/folha/tests/test_gestao_atos.py:309`

## Duas sessões

O teste prepara duas sessões com a mesma leitura inicial e submete os atos sucessivamente. `app/folha/tests/test_gestao_atos.py:338`

- Segunda reabertura: recusa pelo estado já aberto. `app/ponto/views.py:1495`
- Segunda aprovação: `ValueError` pelo UPDATE condicionado existente. `app/ponto/services/fechamento.py:1671-1686`
- Reaberturas efetivamente simultâneas, ambas lendo aprovado antes da gravação: unicidade da auditoria [nao verificado].

## Encadeamento

O bloco 3 recebe o detalhe compartilhado, os endereços canônicos com pessoa aberta e as colunas com fragmento individual. `app/templates/folha/_gestao_pessoa.html:1`, `app/folha/views_gestao.py:181-209`

O selo SQL foi atualizado para cobrar as leituras individuais autorizadas, mantendo a prova de custo independente da quantidade de pessoas. O leitor visual da tranca foi declarado no selo O44. `app/folha/tests/test_gestao_folha.py:1060-1088`, `app/chamados/tests/test_o44_tranca_nao_barra_o_toque.py:403`

**Pendências de verificação:** REDs na BASE, morte dos mutantes, suíte, navegador em 1920 e 1366, custo SQL efetivo e igualdade com produção [nao verificado]. A compilação dos templates também permanece [nao verificado], pois o ambiente local não disponibilizou `django.template`. [nao verificado]

LEI-AKITA: origem=`app/folha/services/gestao_fechamento.py:100`, testemunha=mensal gravado e portas individuais, RED=`app/folha/tests/test_gestao_atos.py:74`, quem-mais-le=Folha, juizes novos=0, padrao=Single Writer Principle.

## 28/12 04:38 · sessao cd1882547eb5 · PILHA-DA-BATIDA-RECALCULO-INLINE · censo · origem=Code

RESUMO: achado | perguntas de lei 0 | proximo: entregar os tres lotes ao construtor, na ordem de dependencia | onde: app/ponto/services/fechamento.py:1650

## 1. Conferência da fatia 1

- A cópia contém o produto da fatia 1, inclusive seus testes de concorrência, recuperação e caso de origem. A identificação criptográfica do commit não pôde ser conferida porque a cópia não contém `.git`. Nenhuma suíte foi executada. `app/ponto/tests/test_batida_recalculo_fila_igualdade.py:198` [nao verificado].

### A pergunta única

| Fonte existente | O que entrega | Referência |
|---|---|---|
| `batidas_sem_pedido_recalculo` | Batidas da fila sem pedido materializado e sem quitação | `app/ponto/registro_batida.py:354-370` |
| `exclusoes_sem_quitacao` | Obrigações sobreviventes à exclusão da batida | `app/ponto/registro_batida.py:373-380` |
| `obrigacoes_sem_pedido_recalculo` | Obrigações recuperáveis pelo consumidor, limitadas e com tentativas disponíveis | `app/ponto/registro_batida.py:383-395` |
| `eventos_pendentes` | Eventos vivos | `app/chamados/reconciliador.py:1580` |
| `filtro_evento_morto` | Eventos que esgotaram tentativas | `app/chamados/reconciliador.py:1586` |
| `contas_paradas` | Obrigações financeiras alarmáveis, materializadas ou excepcionais | `app/chamados/reconciliador.py:1599-1631` |
| `baixar_pedido_recalculo` | Confirmação da quitação financeira | `app/ponto/portas/celula.py:1740` |

**Achado principal:** `obrigacoes_sem_pedido_recalculo` sozinho é insuficiente para `conta_pendente`. Ele exclui os mortos, limita o universo e devolve somente identidades, sem competência. `contas_paradas` também é insuficiente sozinho, pois exclui contas jovens ainda recuperáveis. As fontes primárias necessárias já existem. `app/ponto/registro_batida.py:383-395`, `app/chamados/reconciliador.py:1615-1631`.

O construtor deve compartilhar os predicados financeiros existentes e a determinação dos dias hoje feita pelo consumidor. Assim, a pergunta terá uma única origem e nenhuma regra paralela de apuração. `app/chamados/reconciliador.py:1796-1860`.

A resposta precisa distinguir:

- Pendente recuperável.
- Pendente com tentativas esgotadas.
- Quitado.
- Evento ordinário sem obrigação financeira.

A aprovação e as telas consideram os dois primeiros pendentes. A medição exclui temporariamente somente quem possui obrigação recuperável. Se coexistirem um pedido morto e outro vivo, permanece uma conta recuperável naquela competência. `app/docs/CORTES.md:2244`, `app/chamados/reconciliador.py:1615-1628`.

### Identidade da competência

O consumidor já relê o cadastro atual e determina as competências pelos dias do pedido. Para REGEN anterior, usa a data do evento. Para batida, usa os dias registrados no JSON. A pergunta precisa compartilhar essa resolução, inclusive quando uma troca de corte desdobra a competência original. `app/chamados/reconciliador.py:1807-1818`, `app/ponto/tests/test_batida_recalculo_fila_igualdade.py:98`.

Para obrigação sem pedido, compartilhar também a união dos dias julgados, dos dias da exclusão e dos dias registrados na trilha da falha. A identidade original permanece disponível para diagnóstico. `app/chamados/reconciliador.py:1830-1860`.

## 2. BRIEF PARA O CONSTRUTOR

### Lote 1 — Juiz, aprovação, TXT e medição

**ARQUIVOS de produção**

- `app/ponto/services/conta_pendente.py` — novo módulo proposto. Origem dos predicados em `app/ponto/registro_batida.py:354-395` e `app/chamados/reconciliador.py:1599-1631`.
- `app/core/juizes.py` — registrar a autoridade `conta_pendente`, ao lado da família financeira. O corte literal está presente na cópia. `app/core/juizes.py:330-339`, `app/docs/CORTES.md:2244`.
- `app/ponto/registro_batida.py`, `app/chamados/reconciliador.py` — compartilhar as fontes de obrigação, tentativas e resolução de competência com recuperação e vigia. `app/ponto/registro_batida.py:354-395`, `app/chamados/reconciliador.py:1830-1860`.
- `app/ponto/services/fechamento.py` — `aprovar`, `aprovar_lote`, coordenação com `trancar_periodo`, reutilizando `_colaborador_do_evento_travado`. `app/ponto/services/fechamento.py:1650-1691`, `app/ponto/services/fechamento.py:1788`, `app/ponto/services/fechamento.py:2475`.
- `app/ponto/views.py` — `ORDEM_TRAVA`, `trava_do_grupo`, `aprovar_fechamento`, `aprovar_colaborador`. `app/ponto/views.py:43-55`, `app/ponto/views.py:1285-1403`, `app/ponto/views.py:1489-1545`.
- `app/folha/export.py` — `classificar_export`, acrescentar `conta_pendente` às travas de aprovação de todos os itens pertinentes. `app/folha/export.py:881-974`.
- `app/folha/views.py` — `gerar_dominio_txt`, recusa sem mensal elegível, quantidade efetivamente carimbada e resultado da aprovação. `app/folha/views.py:248-269`, `app/folha/views.py:294-343`.
- `app/folha/porta_export.py`, `app/templates/folha/_estado_da_porta.html`, `app/relatorios/management/commands/cartao_x_txt_divergentes.py` — `medir`, `lavrar`, `bloco_do_estado` e a testemunha cartão × TXT. `app/folha/porta_export.py:537-551`, `app/folha/porta_export.py:681-804`, `app/folha/porta_export.py:1430-1456`, `app/relatorios/management/commands/cartao_x_txt_divergentes.py:48-74`.

**Construção**

1. `conta_pendente` recebe o recorte de pessoas, empresas e competências, responde em lote e informa se há obrigação recuperável ou esgotada. O chamador reutiliza a resposta em seus produtores internos. Compartilhar a identificação de dias e competências com o consumidor existente. `app/chamados/reconciliador.py:1796-1860`.

2. A pergunta financeira termina na baixa financeira, mesmo quando restarem efeitos ordinários do evento. A existência de vários pedidos da mesma pessoa resulta em uma pessoa pendente no contador da competência. `app/chamados/reconciliador.py:1615-1622`, `app/escala/models.py:2142-2151`.

3. Acrescentar a trava antes das saídas antecipadas de `classificar_export`. Ela deve estar presente também quando coexistir com conta vazia, turno aberto, falta de âncora ou retenção ordinária. Nenhuma dispensa do modo selecionado ou do carimbo automático pode dispensá-la. `app/folha/export.py:942-967`, `app/folha/export.py:875`, `app/ponto/views.py:43-55`.

4. No escritor de aprovação, adquirir Empresa e Colaborador na ordem existente, reler as linhas candidatas e perguntar novamente usando o instante da gravação. Devolver os efetivamente aprovados e os pulados ao chamador, preservando os retornos exigidos pelos consumidores atuais. O nome de quem ficou pendente aparece na resposta do clique. `app/ponto/services/fechamento.py:1650-1687`, `app/ponto/services/fechamento.py:2475-2498`, `app/folha/tests/test_porta_folha.py:33-36`.

5. Manter a decisão de trancar dentro da mesma proteção transacional do ato. Uma conta pendente descoberta na reconferência impede a tranca daquela empresa e competência. Considerar também obrigação da pessoa que ainda não tem mensal. `app/ponto/views.py:1390-1399`, `app/ponto/services/fechamento.py:1788-1818`, `app/docs/CORTES.md:2244`.

6. No TXT, conservar o caminho atual de `somente_leitura=True`, a classificação de entrada e a montagem das rubricas pelos mesmos objetos recalculados. Usar a pendência exclusivamente no carimbo e na frase da guarda sem mensal elegível. O contador da trilha de aprovação deve vir da quantidade efetivamente gravada. `app/folha/views.py:248-343`.

7. Na medição, retirar os recuperáveis de ambos os universos antes de incrementar denominadores ou executar testemunhas. O segundo laço e o comando cartão × TXT também devem consumir a exclusão. Persistir a quantidade de pessoas temporariamente excluídas no resultado da medição e mostrá-la no bloco de estado quando positiva. `app/folha/porta_export.py:537-551`, `app/folha/porta_export.py:681-804`, `app/folha/porta_export.py:807-833`, `app/relatorios/management/commands/cartao_x_txt_divergentes.py:48-74`.

8. O carimbo e a tentativa continuam regidos pelo estado atual da porta. A chegada de um pedido financeiro, por si, não dispara nova medição nem recusa o TXT. `app/folha/porta_export.py:1377-1417`, `app/docs/CORTES.md:2246`.

**RED e mutantes**

Arquivos novos propostos em cada linha. [nao verificado].

| Dado e ato | Esperado pela regra | Mutante | Teste | [nao verificado]
|---|---|---|---|
| Evento ordinário, financeiro vivo, morto e baixado | Somente financeiro sem baixa permanece pendente | Incluir evento ordinário ou excluir morto | `app/ponto/tests/test_conta_pendente.py` |
| Falha dupla sem pedido, depois cinco falhas e exclusão da batida | Obrigação continua identificável até quitação | Ler apenas `EventoCelula` | Mesmo arquivo |
| Duas obrigações da mesma pessoa e uma de outra competência | Uma pessoa no contador do mês correto | Contar pedidos ou usar mês civil | Mesmo arquivo |
| Troca de empresa ou corte, inclusive desdobramento | Resposta acompanha as competências que o consumidor vai liquidar | Usar apenas empresa/mês original do JSON | Mesmo arquivo |
| Individual, lote cego e selecionado com uma pessoa pendente e uma limpa | Pendente conserva carimbo, resposta diz seu nome, limpa segue | Dispensar trava no modo selecionado | `app/ponto/tests/test_aprovacao_conta_pendente.py` |
| Pendente com conta vazia ou turno aberto | Mensagem identifica conta chegando e conserva as outras travas | Primeira trava esconde pendência | Mesmo arquivo |
| TXT com mensal aberto, pessoa elegível e conta pendente | Rubricas corretas no TXT, carimbo antigo preservado | Retirar pessoa do TXT ou carimbar pelo recálculo lido | `app/folha/tests/test_txt_conta_pendente.py` |
| Empresa sem mensal elegível e com conta chegando | Recusa atual acrescida da frase; após a conta, TXT correto | Aplicar frase indiscriminadamente ou remover guarda | Mesmo arquivo |
| Medição com pessoa limpa, recuperável e morta | Recuperável fora da cobertura; morta volta a ser medida | Medir vivo, excluir morto ou contar excluído como certo | `app/folha/tests/test_porta_conta_pendente.py` |
| Pessoa pendente exclusiva do segundo universo ou cartão × TXT | Também excluída, uma vez por pessoa | Filtrar apenas primeiro laço | Mesmo arquivo |

Referências das regras dos RED acima: `app/docs/CORTES.md:2244`, `app/docs/CORTES.md:2246`, `app/ponto/registro_batida.py:373-395`, `app/chamados/reconciliador.py:1796-1860`, `app/folha/export.py:942-967`, `app/folha/porta_export.py:681-804`.

#### Concorrência real da aprovação

Acrescentar `TransactionTestCase` em `app/ponto/tests/test_aprovacao_conta_pendente.py`, seguindo o precedente das duas conexões da fatia 1. `app/ponto/tests/test_batida_recalculo_fila_concorrencia.py:20-53`.

- **Conexão A:** consulta de aprovação vê pessoa limpa e para antes da aquisição das travas do escritor.
- **Conexão B:** registra pelo chokepoint real uma batida do app, com chave ligada, e confirma a transação com o pedido durável.
- **Conexão A:** retoma a aprovação real, adquire as travas e refaz a pergunta. Deve pular a pessoa, mostrar seu nome e conservar o carimbo anterior. No lote, aprova as demais e deixa a competência aberta.
- Repetir com ordem inversa. A aprovação que adquiriu as travas primeiro pode terminar antes da nova batida. A batida posterior permanece livre e durável.
- Repetir a primeira ordem para obrigação sem pedido materializado.
- Usar barreiras com prazo, conexões independentes, commits reais e as travas reais. Mutantes: retirar a reconferência, antecipá-la para antes da trava e soltar a trava antes da escrita. [nao verificado]

Fundamento: `app/docs/CORTES.md:2244`, `app/ponto/services/fechamento.py:1650-1687`, `app/ponto/services/fechamento.py:2475-2498`, `app/ponto/tests/test_batida_recalculo_fila_concorrencia.py:55-77`.

#### CASO-DE-ORIGEM e prova dos dois TXT

- **CASO-DE-ORIGEM: col707, 24/12/2026, 07:00:07, competência 01/2027 → resposta antes da conta mensal, pedido durável, TXT correto durante a espera e mesmo resultado financeiro após consumo.** A fatia 1 já contém a entrada sintética correspondente, com mensal aberto, dia lavrado e corte 21. `app/ponto/tests/test_batida_recalculo_fila_igualdade.py:198-249`. A confirmação dos valores individuais reais de produção está [nao verificado].

- Estender esse teste e acrescentar a prova por `app/folha/tests/test_txt_conta_pendente.py`. O caso sintético atual tem zero minutos nas rubricas verificadas e um turno aberto. Para exigir presença física no TXT, preparar também rubrica exportável conhecida pela regra e demonstrar o valor esperado da matrícula. `app/ponto/tests/test_batida_recalculo_fila_igualdade.py:199-205`, `app/folha/export.py:842-855`.

- Preparar duas bases de teste independentes com os mesmos cadastros, batidas, mensais, TXT vigente e carimbo verde. Na A, gerar o TXT com pedidos pendentes. Na B, consumir completamente os pedidos e posteriormente gerar pela mesma porta. Comparar conteúdo integral, matrícula, rubrica, quantidade e inclusão de pessoas. Conferir a tentativa e o carimbo iniciais e finais. `app/docs/CORTES.md:2246`, `app/folha/porta_export.py:1377-1417`.

**Os três cuidados obrigatórios:**

- Independência das duas execuções, pois o primeiro TXT altera `matriculas_entregues`, que participa do crivo de HE do segundo. Mutante: executar os dois cliques sequencialmente sobre a mesma base. `app/folha/export.py:1121-1129`.
- Caso de HE genuinamente nova antes ou depois do marco, acima do limite aplicável. Conferir os minutos, sua exclusão do pagamento sem decisão e a pendência pela L-097, além da igualdade dos arquivos. Mutante: ambos os TXT concordarem lendo o mesmo retrato antigo. `app/docs/LEIS.md:117`, `app/folha/export.py:1129-1149`.
- Caso com veredito efetivamente diferente após a batida. Assertar os valores anterior e posterior do veredito e o resultado de `_dias_sem_decisao`. Mutante: escolher um caso cujo veredito permaneça igual. `app/folha/export.py:1428-1487`, `app/docs/CORTES.md:2246`.

Empresa sem mensal fica em prova própria, incluindo a variante em que existem mensais, todos fora dos estados elegíveis. `app/folha/views.py:233-249`, `app/docs/CORTES.md:2246`.

Qualquer alteração de linha, inclusão ou exclusão causada pela conta pendente interrompe a obra e volta ao responsável pelo aval. `app/docs/CORTES.md:2246`.

**Testes atuais a estender** [nao verificado]

- `app/ponto/tests/test_botao_aprovar_le_o_juiz.py:107` — o teste dos três crivos ganha cenário com a quarta trava, conforme “Aprovar, um ou em lote, pula a pessoa e diz o nome”. `app/docs/CORTES.md:2244`.
- `app/folha/tests/test_txt_le_a_celula_e_o_juiz.py:252` e `app/folha/tests/test_contrato_export_um_juiz.py:143-218` — acrescentar pendência às travas sem alterar `status` e `motivo` de entrada. Os casos atuais sem obrigação conservam as expectativas. `app/docs/CORTES.md:2244`.
- `app/folha/tests/test_porta_folha.py:33-36` e `app/ponto/tests/test_recalculo_apaga_aprovacao.py:234-271` — conservar idempotência, carimbos e comportamento de reabertura, acrescentando reconferência sob trava. `app/docs/CORTES.md:2244`.
- `app/folha/tests/test_porta_do_export.py:226-597` — acrescentar exclusão temporária da cobertura sem enfraquecer divergência efetiva, validade do carimbo ou tentativa. `app/docs/CORTES.md:2244`.
- `app/ponto/tests/test_batida_recalculo_fila_igualdade.py:198` — completar o CASO-DE-ORIGEM com a geração do TXT durante a espera. `app/docs/CORTES.md:2246`.

**Tamanho estimado:** 380–540 linhas de produção e 450–620 de teste. [nao verificado]. [nao verificado]

---

### Lote 2 — Dia, total, espelho, calendário, PDF, cartão e página do app

**ARQUIVOS de produção**

- `app/ponto/services/espelho.py` — `horas_do_dia`, `montar_dias`, `espelho_do_colab`. `app/ponto/services/espelho.py:122-138`, `app/ponto/services/espelho.py:800-854`, `app/ponto/services/espelho.py:1267`.
- `app/relatorios/cartao_pela_celula.py` — `_ler_folha`, `_totais_do_fechamento`, `folha_manda`. `app/relatorios/cartao_pela_celula.py:54-100`, `app/relatorios/cartao_pela_celula.py:292-386`.
- `app/relatorios/pdf_espelho.py` — `_coletar_dados_espelho`, `_coletar_dados_espelho_mes`, `_build_story`. `app/relatorios/pdf_espelho.py:176`, `app/relatorios/pdf_espelho.py:314`, `app/relatorios/pdf_espelho.py:363`.
- `app/colaboradores/services/calendario.py`, `app/colaboradores/services/drawer.py`, `app/colaboradores/views.py` — `contexto_calendario`, `contexto_drawer`, `calendario_ponto`. `app/colaboradores/services/calendario.py:365`, `app/colaboradores/services/calendario.py:871-906`, `app/colaboradores/services/drawer.py:141-142`, `app/colaboradores/views.py:2211`.
- `app/relatorios/furos.py`, `app/ponto/views.py` — consumidores do calendário em `dataset_furos` e do espelho em `espelho_ponto`. `app/relatorios/furos.py:122-184`, `app/ponto/views.py:100-214`, `app/ponto/views.py:3701-3728`.
- `app/templates/ponto/espelho.html`, `app/templates/colaboradores/calendario_partial.html`, `app/templates/colaboradores/partials/_calendario_grade.html`, `app/templates/colaboradores/partials/painel_colaborador.html`, `app/templates/relatorios/furos.html`. `app/templates/ponto/espelho.html:290`, `app/templates/colaboradores/calendario_partial.html:69-73`, `app/colaboradores/views.py:3254-3256`, `app/relatorios/views.py:1634`.
- `app/folha/services/rescisao.py`, `app/templates/folha/_rescisao_posicao.html` — `posicao` e `saldo_banco_da_rescisao`. `app/folha/services/rescisao.py:73-127`, `app/folha/views_rescisao.py:53-57`.
- `app/colaboradores/services/ficha.py` — propagar a marca do resumo já consumido por `ficha_do_colab`. `app/colaboradores/services/ficha.py:198-211`.

**Construção**

- Levantar a carga de `conta_pendente` uma vez por pessoa e pelas competências abrangidas pela janela. Reusar o mapa no calendário, espelho, totais e PDF. A associação de dia e competência vem da autoridade existente. `app/ponto/services/fechamento.py:2014-2020`, `app/ponto/services/dia_pago.py:786`.

- Dia com `DiaPago` existente, inclusive zero, conserva o número lavrado. Acrescentar a marca **conta chegando** junto da informação financeira. Dia sem lavratura usa `horas_do_dia` e o rótulo **sem apuração ainda**, com a fonte discriminada. `app/ponto/services/espelho.py:122-138`, `app/docs/CORTES.md:2246`.

- O total mensal correspondente recebe a marca. Reutilizar o mapeamento financeiro existente. O PDF conserva a mesma resposta do produtor, inclusive quando a janela cruza competências. `app/relatorios/cartao_pela_celula.py:77-100`, `app/relatorios/pdf_espelho.py:298-299`, `app/relatorios/pdf_espelho.py:448-515`.

- A página `/ponto/espelho/` servida dentro do aplicativo consome o mesmo template web. O JSON nativo mantém sua apresentação contratada. `app/api/painel_do_app.py:41-46`, `app/api/views.py:1328`, `app/docs/CORTES.md:2246`.

- Rescisão que apresenta o período e o saldo individual transporta a marca pela competência efetiva do número mostrado. O cálculo e a emissão do TXT de rescisão ficam sob a obra própria. `app/folha/services/rescisao.py:73-127`, `app/docs/BACKLOG.md:1558`.

**RED e mutantes**

| Dado e ato | Esperado | Mutante | Teste | [nao verificado]
|---|---|---|---|
| Dia lavrado com número antigo e batida nova na fila | Número antigo e marca no dia | Substituir pelo cálculo instantâneo | `app/ponto/tests/test_espelho_conta_pendente.py` |
| Dia lavrado em zero, cálculo atual positivo | Zero gravado com marca | Tratar zero como ausência | Mesmo arquivo |
| Dia sem `DiaPago` | Número de `horas_do_dia` e rótulo sem apuração | Mostrar zero ou apresentar número como lavrado | Mesmo arquivo |
| Janela com duas competências e pendência em uma delas | Marca no recorte afetado e total correspondente | Usar mês civil ou marcar competência alheia | Mesmo arquivo |
| Abrir espelho, PDF e cartão antes e depois do consumo | Mesma marca antes, retirada após baixa e número novo | Omitir marca em um dos três | `app/relatorios/tests/test_cartao_conta_pendente.py` |
| Calendário individual, gaveta e relatório de furos | Mesma marca na informação financeira comum | Marcar apenas a página principal | `app/colaboradores/tests/test_calendario_conta_pendente.py`

[truncado em 20000 de 47094 caracteres]

## 28/12 04:37 · sessao 736c0c703c6a · ESCOPO-POR-BASE · construtor · origem=Code

RESUMO: verde | produto 16 de 25, teste 17 de 60 | proximo: Code conferir os sete REDs, mutantes e suite | onde: app/chamados/services/declaracao_texto.py:665

### Sete quedas

- `test_declaracao_textual_reusada_recortada` — pergunta duplicada. Antecipei a montagem à emissão do cartório e acrescentei a conferência da identidade reaproveitada. `app/chamados/tests/test_o199_aceite_de_folga_decide_o_dia.py:312`.
- `test_inline_misto_e_botoes` — entrada já emitida. Reaproveitei essa pergunta, mantendo a contestação no marco da saída. `app/chamados/tests/test_o199_aceite_de_folga_decide_o_dia.py:274`.
- `test_a_fila_do_supervisor_gateia_o_aplicar_pelo_aceita` — procura pelo antigo `if`. Agora exige o `elif` e verifica os limites do ramo, incluindo o formulário. `app/chamados/tests/test_o318_dia_misto_projecao_por_marco.py:300`.
- `test_RED_reapontar_ignora_validacao_da_concorrente_posterior_ao_corte` — import no topo incompatível com o módulo isolado. Restaurei o import anterior e coloquei os novos imports nos consumidores. `app/chamados/services/fio.py:232,478,491`.
- `test_producao_respeita_catraca` — atribuição condicional não reconhecida pela catraca. As duas leituras agora usam atribuição direta do compositor. `app/chamados/services/declaracao_texto.py:667,708`.
- `test_MORDE_get_do_app_com_pergunta_crua` — consequência da mesma infração. Cura por R-1. `app/chamados/tests/test_e4c_f5_voltaB_sitios.py:37`.
- `test_MORDE_par_do_intervalo_com_pergunta_crua` — consequência da mesma infração. Cura por R-1. `app/chamados/tests/test_e4c_f5_voltaC_sitios.py:33`.

### Defeitos a plantar

| Teste | Trecho corrigido → mutante | [nao verificado]
|---|---|
| Três testes da catraca | `resposta = DecisaoPergunta.composta(canonica)` → `resposta = DecisaoPergunta.composta(canonica) if canonica is not None else None`. Plantar em cada sítio separadamente. `declaracao_texto.py:667,708` | [nao verificado]
| OS6 | `from chamados.models import ChamadoColaborador` → `from chamados.models import ChamadoColaborador, DecisaoPergunta, perguntas_vivas_de` no topo. `fio.py:232` |
| O318 | Mover o formulário contendo `Aplicar {{ pt.hora }} e validar` para depois do `{% endif %}` que fecha o ramo. `modal_fio.html:142–154` |
| O199 inline | `hora = PerguntaDisputa.do_fato(c.pk, 'saida_sem_entrada', self._dia()).get()` → restaurar o `PerguntaDisputa.objects.create(...)` da base para o mesmo fato. `test_o199_aceite_de_folga_decide_o_dia.py:274` |
| O199 textual | Mover `ch, d, (p,) = self._questionario(c, dia, ['FOLGA_CONTESTA'])` para depois de `call_command('processar_cartorio', '--empresa', str(self.emp.pk), '--apply', verbosity=0)`. `test_o199_aceite_de_folga_decide_o_dia.py:313–318` |

O teste textual exige a mesma identidade do marco para provar o reaproveitamento. Por isso, antecipei a criação da pergunta e acrescentei a conferência do seu PK após o cartório. `app/chamados/tests/test_o199_aceite_de_folga_decide_o_dia.py:319`.

**LEI-AKITA:** origem=app/chamados/services/declaracao_texto.py:665, testemunha=DecisaoPergunta.composta, RED=sete quedas de x_1, quem-mais-le=seção D do dossiê, juízes novos=0, padrão=Policy Enforcement Point.

**Conferência:** AST dos quatro arquivos e `git diff --check` passaram. Contagem pelas linhas adicionadas. Execução dos REDs, mordida dos mutantes e suite [nao verificado]. [nao verificado]

## 28/12 04:33 · sessao 30400c8ad89a · DIA-DA-BATIDA-JUIZ-UNICO · verificador · origem=Code

RESUMO: encerra e volta | pioras confirmadas 15 de 15 | commit df1dfea4f83fc0026eb044364be8a94c38e077a5 | proximo: devolver lista de regressões | onde: app/ponto/turnos.py:1417

## 1. Os 15 dias

Valores em minutos trabalhados, hoje → candidato, conforme x_3.

- **col288 22/10 — piora confirmada.** 351 → 60. Jornada até 23:00, pausa prevista anterior à entrada. `app/docs/LEIS.md:82,117,121`.
- **col465 21/09 — piora confirmada.** 360 → 391. Bruto 391, menos 31 de sobreposição da pausa. Indenização zero. `app/docs/LEIS.md:79,82,117`.
- **col934 16/10 — piora confirmada.** 420 → 1378. Primeiro bloco fechado, retorno aberto, próxima entrada quase 16 horas depois. `app/docs/CORTES.md:908,970`.
- **col516 23/11 — piora confirmada.** 651 → 711. Bruto 711 menos pré-assinalação de 60. Indenização zero. `app/docs/LEIS.md:79,82,119`.
- **col898 30/11 — piora confirmada.** 298 → 358. Bruto 358 menos pré-assinalação de 60. `app/docs/LEIS.md:79,82,119`.
- **col288 23/12 — piora confirmada.** 337 → 61. Entrada 17:23, saída computável 23:00, pausa anterior à entrada. `app/docs/LEIS.md:82,117,121`.
- **col355 25/10 — piora confirmada.** 352 → 54. Jornada 15:00–20:52, pausa anterior à entrada. `app/docs/LEIS.md:82,121`.
- **col992 03/11 — piora confirmada.** 368 → 368, mas surge indenização indevida de 60. Pausa registrada de 55, déficit tolerado de 5. Saída retratada excluída. `app/docs/LEIS.md:76,80`.
- **col320 18/12 — piora confirmada.** 355 → 61. Trabalho comprovado entre retorno 13:05 e saída 19:00. `app/docs/LEIS.md:121,122`.
- **col489 28/08 — piora confirmada.** 839 → 420. Dois blocos de jornada, com descontos de 60 cada, pertencem ao vínculo iniciado em 28/08. `app/docs/LEIS.md:155`.
- **col922 04/11 — piora confirmada.** 398 → 458. Bruto 458 menos pré-assinalação de 60. `app/docs/LEIS.md:79,82,121`.
- **col820 28/10 — piora confirmada.** 174 → 610. DNA daquele dia termina às 22:00, entrada às 19:06. `app/docs/CORTES.md:562,916`, `app/docs/LEIS.md:117`.
- **col1074 09/12 — piora confirmada.** 300 → 554. Janela 12:50–19:00 menos pausa de 70. `app/docs/LEIS.md:79,82,117`.
- **col489 27/08 — piora confirmada.** Saída órfã passa a carregar 419 minutos pertencentes ao dia seguinte e ao novo vínculo. `app/docs/LEIS.md:119,122,155`.
- **col922 07/11 — piora confirmada.** 399 → 459. Bruto 459 menos pré-assinalação de 60. `app/docs/LEIS.md:79,82,113`.

O recorte da pausa ao trecho alcançado também está explicitamente decidido em `app/docs/PROMPTS.md:3990`. As demais rubricas ausentes de x_3 são [nao verificado].

## 2–3. Causas e padrões para contar

**A. L-084 aplicada prematuramente ao par provisório — 7 dias.** col288 (2), col465, col355, col320, col898 e col1074. O candidato testa a distância da primeira S ao hf antes de conhecer a saída definitiva. Pode impedir a absorção e encerrar precocemente a jornada. Regressão introduzida em `parear_turnos`, `app/ponto/turnos.py:1417-1427`, x_2.
- Padrão. E–S–S, pausa com horário, primeira E distante mais de 180 min de hi, primeira S distante mais de 180 min de hf e próxima de um marco interno em até 90 min. Segunda S próxima da saída prevista. Classes x_5 E `not,trab`, E `atraso,not,trab`, E `trab`, C `atraso,desc,paga,trab`, C `atraso,desc,trab` e C `desc,e50,extra,paga,trab`. `app/ponto/turnos.py:1410-1427`.

**B. Borda ou propriedade da ata prevalece sobre pausa incompleta — 4 dias.** col516, col992 e col922 (2). O candidato passa a consumir propriedade mesmo de luzes cuja ata não publicou papel e veta absorção por borda. Ramos novos em `papel_por_minuto_da_ata`, `app/ponto/turnos.py:1694-1715`, e `parear_turnos`, `:1314-1326,1389-1410,1469`.
- Padrão. Turno noturno, três marcas E–S–S, E–E–S ou E–S–E sem saída apurável, marca intermediária próxima da pausa cadastrada. Classes x_5 C `atraso,desc,not,paga,trab`, C `antec,atraso,desc,not,paga,trab` e D 1→2 `not,paga`. A luz e a guarda efetivamente acionadas em cada caso são [nao verificado].

**Efeito financeiro comum a A e B.** A geometria partida impede a pré-assinalação quando `_pausa_pre_assinalada` exige exatamente um turno. A substituição de períodos pela ata pode ainda recuperar o bruto integral. Defeito preexistente exposto pela regressão do pareamento. `app/ponto/motor_calculo_v2.py:2198-2207,676-751`.

**C. Fecho posicional atravessa descanso — 1 dia.** col934. A retirada do teto previsto+4h permite que a pós-passagem tome a entrada do dia seguinte como saída, quando não encontra hi concorrente. Falta preservar a separação nesse caminho. `app/ponto/turnos.py:972-990,1036-1059`.
- Padrão. E–S–E–E, pausa fechada até 180 min, última E no dia seguinte, vão superior a 180 min após retorno, total inferior a 26h. Classe E `desc,e100,e50,extra,not,trab`, um dia em x_5. `app/docs/CORTES.md:911`, `app/docs/PROMPTS.md:2852`.

**D. Propriedade atravessa vínculo — 2 dias.** col489. A propriedade nova pode anteceder o julgamento da vigência na formação de `data_turno`. O recorte por segmento aceita o dia assim atribuído. Regressão do candidato. `app/ponto/turnos.py:301-302,1192,1709-1712,2026-2032`.
- Padrão. Troca de vínculo à meia-noite, véspera sem marcos, S órfã na véspera e E–S–E–S na madrugada do novo vínculo. Classe em x_4 `caso que piorou ou em duvida`. Correspondência exata em x_5 [nao verificado].

**E. Herança financeira — 1 dia.** col820. O motor conserva a herança legada de até seis horas entre períodos, mesmo diante de outro dia do juiz. Defeito anterior potencialmente exposto. `app/ponto/motor_calculo_v2.py:2815-2843`. A composição exata dos 610 minutos é [nao verificado].
- Padrão para investigação. E–S e E–S subsequente iniciada na madrugada, vão inferior a seis horas, DNA do primeiro dia diurno e template noturno. Classe E `desc,paga,trab`, um dia em x_5.

## 4. Origem e casos separados

- **col922 20/12 — fecha.** 585 − 60 = 525 minutos, indenização zero. x_1, caso de origem, e x_6, caso #148.
- col263 24/08 — ainda paga 13, devido zero. x_6, #54.
- col911 08/09 — ainda paga 21, devido 12. x_6, #143.
- col788 19/12 — ainda paga zero, devido 12. x_6, #129.

## 5. Proibido

- O diff altera reconhecimento de pausas e remove o teto de `_pausa_fechada_carimbada`. A preservação do separador por classe nesse caminho é [nao verificado]. `app/ponto/turnos.py:876-893`.
- Altera a alimentação financeira fora da antecipação ao publicar `atas_curtas` junto às recusadas. `app/ponto/adaptador_motor.py:54-56`, `app/ponto/motor_calculo_v2.py:676`.
- Altera a base da HE e o recorte da pausa para recuperação da entrada, previstos no aval. Os limites numéricos de tolerância permanecem iguais no diff fornecido. `app/ponto/motor_calculo_v2.py:2055-2079,3227-3262,3700-3734`.
- A catraca e o placar não têm alteração direta no diff x_2. Efeito indireto sobre a porta da batida [nao verificado]. `app/api/views_core.py:617-641`, `app/ponto/turnos.py:2372-2379`.
- A decisão de pareamento continua dentro de `parear_turnos`. A coerência entre todos os leitores é [nao verificado].

## 6–7. Decisão e eventual outra volta

**Encerra e volta.** O item (4) de x_1 determina literalmente: “na segunda, se ainda piora alguem ou o caso de origem segue errado sem causa provada, encerra e volta a mim com a lista.”

Além dos 15, x_6 registra 2 regressões entre os 174 casos, col489 28/08 e col988 16/10. A segunda exige investigação própria [nao verificado].

Onde concentrar eventual correção: `app/ponto/turnos.py:1314-1427,1036-1059,301-302,1709-1712`. A herança permanece localizada em `app/ponto/motor_calculo_v2.py:2815-2843`. Preservação dos 54 acertos da leitura cega após outra correção [nao verificado].

A cópia contém o produto apresentado, mas não disponibiliza `.git` para conferência independente do hash e da base [nao verificado].

## 28/12 04:31 · sessao e4251c67fb61 · CENTRAL-DE-ACAO-LISTA-F3 · verificador · origem=Code

RESUMO: bloqueia 3 | fila 4 | commit cd0054b31628e41fdca64ba9e5e855ca5881fe92 | proximo: devolver ao Ronald conforme x_1 | onde: app/chamados/models.py:5364

## Bloqueios

1. **D-2 ainda aberto na classe.** O carimbo de validação pedido explicitamente foi curado. Mas `admin_encerra` → `fechar` → `fechar_por_admin` → `carimbar_identidade` registra SILENCIO e emite 11, embora seja decisão do admin. A mesma classificação incorreta alcança REABERTURA, RETRATACAO e ABSORCAO. `app/chamados/models.py:2372,3741,3755,3999,5364,5738-5739`.
   - RED: ampliar `test_encerrar_uma_pergunta_deixa_a_irma_viva_e_a_disputa_aberta` para exigir 12 e ausência de 11. A disputa permanece aberta, portanto o aviso 9 não salva esse caminho. `app/chamados/tests/test_c7_tela_admin_encerra.py:290-302`.

2. **Batida de chão com selfie ganha aviso de retratação.** A API registra a batida, chama `anexar_foto`, que chama `anotar`, que emite 2 incondicionalmente após qualquer alteração. São três SQL síncronos adicionais no caminho da batida normal. Contraria o corte do item 6. Mesma classe de classificação do D-2, com custo adicional no chão. `app/api/views.py:667,773`, `app/api/views_core.py:762`, `app/ponto/registro_batida.py:391,480`, `app/docs/CORTES.md:2495`.
   - RED: ampliar `test_pwa_com_foto_nao_cria_disputa_de_foto` para exigir ausência do aviso 2. `app/api/tests/test_api_bater_pwa.py:95`.

3. **Batida sem célula pode deixar a frase da Resolver envelhecida.** Reproduzir com chamado vivo, duas perguntas pendentes ancoradas nele, sem célula e sem batida no dia. Publicar a fotografia e registrar a primeira entrada pela porta real. A presença muda «Falta o dia inteiro» para «Falta a entrada e a saída». O cartório retorna sem célula, a primeira entrada não fecha turno anterior e as perguntas sem carimbo continuam vivas. `app/chamados/services/resolver_caso.py:84-95,424-439`, `app/ponto/registro_batida.py:233-241`, `app/ponto/services/cartorio.py:2445-2447`, `app/ponto/nucleo.py:64-71`, `app/chamados/juizes.py:1707-1708`.
   - RED: adaptar a montagem de `test_1_1_falta_dia_inteiro_ou_as_pontas` para esse ramo e exigir igualdade incremental após `registrar_batida`. Classe distinta de D-2/D-4. Execução [nao verificado]. `app/chamados/tests/test_resolver_lista_autoridades.py:534-541`.

## Demais verificações

- **D-4 fechado na classe examinada.** Os quatro registros do emissor e consumidor passam causa sanitizada e `com_rastro=False`. O teste da restrição real cobra SQLSTATE, origem e ausência do conteúdo da linha. `app/chamados/services/lista_resolver_lavrada.py:360-401,484-492,534`, `app/core/observ.py:73-82`, `app/chamados/tests/test_avisos_resolver.py:121-138`.
- **Transporte.** Um receptor com `dispatch_uid` e envio síncrono. Sem receptor registrado, o sinal não grava aviso. As configurações base e SaaS incluem chamados. Escrita durante inicialização ou em processo sem esse app pronto [nao verificado]. `app/chamados/services/avisos_resolver.py:5-11`, `app/chamados/signals.py:19`, `app/chamados/apps.py:8-10`, `app/config/settings/base.py:9-32`, `app/config/settings/saas.py:35-53`.
- **Redundância.** A costura pode emitir 12 pelo save, 13 pela identidade e 4 pelo evento da célula. O x_6 cobra exatamente um 4 por emissão direta e zero quando suprimido. `app/chamados/signals.py:295-312`, `app/chamados/services/fio.py:1258-1263`, `app/chamados/models.py:4075-4080`, `app/chamados/tests/test_avisos_resolver_chamados.py:104-112`.
- **Atomicidade e carga.** Edição, permuta, regeneração, insumos, vínculo e decisões têm emissão dentro das respectivas transações. Os INSERTs do aviso e da falha têm savepoints próprios. Tempo de espera do INSERT e mediana das 200 batidas [nao verificado]. `app/ponto/portas/celula.py:406,809,1399,1479,1600,1725,1749-1752,1803-1807,2115-2117`, `app/chamados/services/vinculos.py:87-104`, `app/chamados/services/lista_resolver_lavrada.py:382-401`.
- **A16 verdadeiro.** O módulo importa UUID, Signal e relógio. A ligação ao escritor fica no módulo de sinais carregado pelo `ready`. O selo restaura `sys.modules` após provar a inércia. `app/chamados/services/avisos_resolver.py:1-5`, `app/chamados/signals.py:18-19`, `app/core/tests/test_contract_direcao_a16.py:140-172`.
- **Consumidor.** Trava exclusiva por schema, conferência da sessão, reserva dos IDs selecionados e publicação com relógio renovado em REPEATABLE READ. Aviso novo da mesma pessoa permanece pendente se nasceu fora da seleção. Rollback da publicação conserva a tentativa e permite repetir. `app/chamados/services/lista_resolver_lavrada.py:48-94,288-300,459-474,510-529`, `app/chamados/tests/test_avisos_resolver.py:178-237,550-566`.
- **Captura.** A chave de aviso de savepoint desfeito pode permanecer na memória, mas a linha revertida desaparece da fotografia. O teste de cerca cobra reversão conjunta da ata e do aviso. `app/chamados/services/foto_e4b.py:135-138,340-343`, `app/chamados/tests/test_e4b_c4_orm.py:218-245`.

## Tetos e os 34 testes [nao verificado]

- Vínculo 6→8 SQL, sendo três do aviso e um SELECT eliminado. E2 conserva 15 SQL por vivo; C20 conserva delta original 2 e cobra delta total 5. `app/chamados/tests/test_porta_vinculos.py:81,376-393`, `app/chamados/tests/test_e2_celula_regenerada_reavalia.py:256-257`, `app/chamados/tests/test_c20_juiz3_outbox.py:194-197`.
- O teto de três furos que ficam subiu 225→226. A igualdade de 256 SQL entre base e cura está declarada, sem captura SQL fornecida para conferência independente. `app/ponto/tests/test_selo_chokepoint_escrita.py:291-293` [nao verificado].
- **A1–A9:** os contadores exigem 8/10, 2 e 4/10 avisos conforme os cenários. Conferem quantidade e tripleto SQL, mas os tipos estão somente nos comentários. Trocar 12 por 11 pode conservar todos esses números. A correspondência integral entre cada ocorrência e a regra segue [nao verificado]. `app/ponto/tests/test_selo_chokepoint_escrita.py:324-335,489,524,559`.
- **B1–B10:** as nove identidades correspondem aos sítios atuais. B11–B14 corrigem falso positivo da catraca: o literal do dicionário conserva a fotografia sem produzir argumento nomeado `data_evento`. `app/chamados/tests/e4b_c12_ast.py:20-28`, `app/chamados/models.py:232,338,503,710,882,902,1548,1846,1866,3637`, `app/chamados/tests/test_e1_v15_escritor_pelo_juiz.py:126`.
- **C1–C11:** os dublês recebem os atributos exigidos pelo aviso e a assinatura real de `dias_do_salvamento`. `app/ponto/tests/test_justificativa_entrada_c13.py:58-59`, `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:84`, `app/ponto/turnos.py:3302`.
- **REDs:** W1, W2, W4 e x_6 mordem perda de emissão. W3 morde a forma AST, preservando a semântica da fotografia. Os motivos efetivos das 61 quedas e o total de linhas contra a base [nao verificado]. `app/chamados/veredito_lavrado.py:300-301`, `app/ponto/tests/test_selo_chokepoint_escrita.py:405-421,524`, `app/chamados/tests/test_porta_vinculos.py:243-244`.

## Fila de x_3

- **B2:** fotografia consolidada ainda pode atribuir mudanças concorrentes de avisos antigos ao relato. `app/chamados/management/commands/backfill_fio_morto_e4b.py:576-580`.
- **B2:** cobertura conjunta de conflito, falha, savepoint desfeito e dois colaboradores no comando real continua incompleta. `app/chamados/tests/test_avisos_resolver_chamados.py:412-484`.
- **B2:** devolução de acervo, validação real de duas perguntas antigas e rollback da retratação continuam sem prova integral. `app/chamados/tests/test_avisos_resolver_chamados.py:326-383`.
- **B2:** agregação dos INSERTs e redução das emissões redundantes, incluindo prova dos tipos por cenário. `app/chamados/services/avisos_resolver.py:14-22`, `app/chamados/services/fio.py:2009-2012`.

Prevalência em produção, latência efetiva e execução dos REDs aqui identificados [nao verificado].

## 28/12 04:29 · sessao 2198c0220eef · FOLHA-GESTAO-ETAPA-3 · construtor · origem=Code

RESUMO: verde | produto 284 de 420, teste 348 de 380 | proximo: Code conferir REDs, mutantes e suite | onde: app/folha/services/gestao_fechamento.py:22

**Construção do bloco 1 entregue na cópia, sem commit.** O verde refere-se à construção e à conferência estática. A certificação dos testes permanece [nao verificado]. [nao verificado]

## Decisões

- D-1. Universo anterior nas colunas, com junção por identidade e identificação de ausência de retrato. `app/folha/services/gestao_fechamento.py:49`
- D-2. Leitura leve em lote na abertura e `montar_resumos` ao abrir colunas. `app/folha/services/gestao_fechamento.py:72`
- D-3. Projeção única de situação na Folha, com precedência existente para Sem âncora. Exportado permanece sem rótulo, conforme x_3. `app/folha/services/gestao_fechamento.py:22`
- D-4. Ordenação global anterior à paginação de 50 pessoas. `app/folha/views_gestao.py:127`
- D-5. Reaproveitamento das autoridades de universo, vínculo, filtro, mensal, resumos e travas. `app/folha/services/gestao_fechamento.py:4`

## REDs e mutantes

Os defeitos plantados abaixo são instruções para a conferência pelo Code. A execução e a morte dos mutantes estão [nao verificado].

| RED | Teste | Mutante, trecho antes → depois | [nao verificado]
|---|---|---|
| 1.1 | `test_gestao_situacao.py:76` | `visiveis.update(l['colab'] for l in ausentes)` → `pass` |
| 1.2 | `test_gestao_situacao.py:82` | `linhas, _ = montar_resumos(...)` → acrescentar novamente as linhas com identidade presente no retrato |
| 1.3 | `test_gestao_situacao.py:87` | `total=len(pessoas)` → `total=len(pessoas) + len(fotos - ids_anteriores)` |
| 1.4 | `test_gestao_situacao.py:93` | `elif status == 'aberto':` → `elif status != 'aprovado':` |
| 1.5 | `test_gestao_situacao.py:99` | `if turnos > 0:` → `if turnos > 0 and status != 'aprovado':` |
| 1.6 | `test_gestao_situacao.py:107` | `rotulo = ''` → `rotulo = 'Pendente'` |
| 1.7 | `test_gestao_situacao.py:128` | `trava_do_grupo(travas) == 'sem_ancora_12x36'` → `'sem_ancora_12x36' in travas` |
| 1.8 | `test_gestao_situacao.py:146` | `montar_resumos(..., empresa_id)` → `montar_resumos(..., empresa_id or rec['emps'][0].pk)` |
| 1.9 | `test_gestao_situacao.py:154` | `if contagem[chave]:` → `if True:` no laço das situações |
| 1.10 | `test_gestao_situacao.py:160` | Preservar a ordem de `montar_resumos` → `linhas.sort(key=lambda r: not (r['faixa'] == 'cego'))` |
| 1.11 | `test_gestao_situacao.py:163` | `ordenar_colunas(linhas, ordem, direcao)` antes de `Paginator` → ordenar somente a página |
| 1.12 | `test_gestao_situacao.py:186` | `if colunas:` que escolhe o montador → `if True:` |
| 1.13 | `test_gestao_situacao.py:195` | `por_id = {f.colaborador_id: f for f in mensais}` → consulta `mensais.filter(colaborador_id=c.pk).first()` dentro de laço |
| 1.14 | `test_gestao_situacao.py:220` | `esta_desligado(c)` → `c.situacao != 'ativo'` |
| 1.15 | `test_gestao_situacao.py:227` | `sem vigência` → `0%` na apresentação do espelho cego |

O RED 1.6 compara também a célula HTML produzida pelas duas telas. A exceção expressamente decidida para os dois estados exportados está registrada no teste. `app/folha/tests/test_gestao_situacao.py:107`

### RED 1.16 — matriz A10

As 42 células estão identificadas individualmente por `subTest`.

| Células | Teste | Defeito plantado | [nao verificado]
|---|---|---|
| S0–S6 T1 | `test_gestao_situacao.py:236` | Abertura por motivos → abertura em colunas ou alteração da contagem pertinente ao estado |
| S0–S6 T2 | `test_gestao_situacao.py:252` | `situacao in r['situacoes']` → `situacao not in r['situacoes']` |
| S0–S6 T3 | `test_gestao_situacao.py:261` | `reverse=direcao == 'desc'` → `reverse=direcao == 'asc'` |
| S0–S6 T7 | `test_gestao_situacao.py:267` | Projeção do mensal relido → projeção do estado anterior |
| S0–S6 T8 | `test_gestao_situacao.py:282` | Preservar situação e descartar página/pessoa → perder situação ou transportar página/pessoa no formulário |
| S0–S6 T9 | `test_gestao_situacao.py:303` | `nav += '&' + lista['estado_colunas']` → `pass` |

## Leituras por estado

| Estado da tela | Leitura |
|---|---|
| Abertura e motivos | Retrato, universo anterior, mensal restrito a identidade/status/turnos e vínculo de referência em lote. `app/folha/services/gestao_fechamento.py:49` |
| Colunas, empresa escolhida | Mensal completo, `montar_resumos`, prontidão, veredito e Sem âncora. `app/folha/services/gestao_fechamento.py:72` |
| Colunas, Todas | Mesmo montador com `empresa_id=None`, conforme comportamento da autoridade anterior. `app/ponto/services/fechamento_lista.py:85` |
| Ordenação e paginação | Conjunto integral filtrado antes da página. `app/folha/views_gestao.py:127` |

O selo SQL existente agora exige exatamente uma leitura leve adicional, preservando a leitura das quatro horas exclusivamente para a pessoa aberta. `app/folha/tests/test_gestao_folha.py:1055`

## Inventário

| Arquivo | Entrega |
|---|---|
| `app/folha/services/gestao_fechamento.py:1` | Novo serviço |
| `app/folha/views_gestao.py:127` | Estado, quadro e paginação |
| `app/templates/folha/_gestao_colunas.html:1` | Nova tabela |
| `app/templates/folha/_gestao_barra.html:13` | Alternância de modo |
| `app/templates/folha/_gestao_lista.html:1` | Inclusão das colunas e LED clicável |
| `app/templates/folha/_gestao_parcial.html:9` | Estado HTMX |
| `app/templates/folha/gestao.html:46` | Integração do redimensionador existente |
| `app/folha/tests/test_gestao_situacao.py:1` | REDs do bloco |
| `app/folha/tests/test_gestao_folha.py:1055` | Emenda do contrato SQL |

Os novos imports estão em `app/folha/services/gestao_fechamento.py:2` e `app/folha/views_gestao.py:22`. As rotas existentes atendem ao bloco. `app/folha/urls.py:8`

## Encadeamento

O bloco 2 recebe `projetar_situacao`, as linhas de `montar_resumos`, o mensal gravado e o estado canônico das colunas. `app/folha/services/gestao_fechamento.py:22`, `app/folha/views_gestao.py:127`

Conferidos por AST os quatro arquivos Python alterados. `git diff --check` sem apontamentos. Execução dos REDs na BASE, mutantes, suíte, navegador, custo real de abertura e igualdade com produção permanecem [nao verificado]. [nao verificado]

LEI-AKITA: origem=app/folha/services/gestao_fechamento.py:22, testemunha=montar_resumos e fechamento gravado, RED=app/folha/tests/test_gestao_situacao.py:76, quem-mais-le=app/folha/views_gestao.py:205, juizes novos=0, padrao=Single Source of Truth.

## 28/12 04:27 · sessao aebc14a4ca48 · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: so A 16 | so B 14 | as duas 0 | nenhuma 27 | sem resposta 11 | proximo: conferir a chave | onde: app/docs/CORTES.md:871

```json
[
  {"i":1,"dia":"col1051 2026-12-09","certa":"nenhuma","trab":233,"paga":0,"motivo":"Entrada faltante; pausa 11:52–13:12, 80min; retorno até 17:05. L087/L088 app/docs/LEIS.md:121-122"},
  {"i":2,"dia":"col369 2026-12-13","certa":"nenhuma","trab":410,"paga":0,"motivo":"14:03–21:53, pausa61; saída antecipada limitada a10. B omite desconto. app/docs/CORTES.md:916 app/docs/LEIS.md:113"},
  {"i":3,"dia":"col788 2026-09-25","certa":"nenhuma","trab":936,"paga":0,"motivo":"Folga; 04:40–05:26 e 07:05–21:55, pausa99. Ambas excedem a soma dos pares. L031 app/docs/LEIS.md:80"},
  {"i":4,"dia":"col814 2026-12-24","certa":"B","trab":316,"paga":0,"motivo":"12:00 efetiva–18:13, pausa58, saída antecipada102 pelo teto. L093/L097 app/docs/LEIS.md:113,117"},
  {"i":5,"dia":"col255 2026-10-23","certa":"sem resposta","trab":null,"paga":0,"motivo":"17:56–23:02 fechado; E06:31 próxima de hf, papel de retorno ou saída indeterminado. [nao verificado] app/docs/LEIS.md:121,158"},
  {"i":6,"dia":"col107 2026-10-06","certa":"B","trab":440,"paga":0,"motivo":"06:59–15:52, pausa92. Duas pontas distantes; pontualidade zero. L084 app/docs/LEIS.md:118"},
  {"i":7,"dia":"col522 2026-12-25","certa":"nenhuma","trab":573,"paga":0,"motivo":"Folga; 12:55–23:28, pausa60. Ambas cobram pontualidade indevida. L093 app/docs/LEIS.md:113"},
  {"i":8,"dia":"col940 2026-12-21","certa":"nenhuma","trab":114,"paga":0,"motivo":"Entrada faltante; pausa12:00–13:00, retorno até14:54. Pontualidade em aberto. L088 app/docs/LEIS.md:122"},
  {"i":9,"dia":"col945 2026-10-22","certa":"B","trab":424,"paga":0,"motivo":"08:13–16:18, tipos E corrigidos pelos marcos, pausa preassinalada60; atraso14, antecipada42. L032/L087 app/docs/LEIS.md:82,121"},
  {"i":10,"dia":"col841 2026-11-19","certa":"nenhuma","trab":662,"paga":0,"motivo":"18:51–06:54, pausa01:37–02:39 de62min; tipos intermediários invertidos. L087 app/docs/LEIS.md:121"},
  {"i":11,"dia":"col241 2026-11-08","certa":"A","trab":669,"paga":0,"motivo":"18:51–07:00, pausa61; entrada antecipada integra trabalhado noturno. app/docs/CORTES.md:916"},
  {"i":12,"dia":"col849 2026-10-09","certa":"A","trab":416,"paga":0,"motivo":"11:00–19:00, pausa64. Cadastro distante nas duas pontas; pontualidade zero. L084 app/docs/LEIS.md:118"},
  {"i":13,"dia":"col1026 2026-11-11","certa":"nenhuma","trab":422,"paga":0,"motivo":"Folga; 14:47–22:50, pausa60. Saída antecipada indevida nas duas contas. L093 app/docs/LEIS.md:113"},
  {"i":14,"dia":"col922 2026-10-12","certa":"sem resposta","trab":null,"paga":0,"motivo":"23:10–04:27 fechado; E07:03 próxima de hf, pausa sem fechamento inequívoco. Papel final [nao verificado]. app/docs/LEIS.md:121,158"},
  {"i":15,"dia":"col988 2026-12-23","certa":"sem resposta","trab":null,"paga":0,"motivo":"17:46–05:58, vão54; união daria678 trabalhados, excedendo teto provisório. Limite empresarial [nao verificado]. app/docs/CORTES.md:871"},
  {"i":16,"dia":"col992 2026-11-03","certa":"A","trab":368,"paga":0,"motivo":"19:00–01:07, pausa55, retorno02:03 aberto; saída retratada excluída. L025/L031 app/docs/LEIS.md:76,80"},
  {"i":17,"dia":"col173 2026-11-02","certa":"nenhuma","trab":662,"paga":0,"motivo":"18:49–06:51, bruto722, intervalo ausente60 descontado; marca indenizável sem trilha. app/docs/CORTES.md:916,973"},
  {"i":18,"dia":"col320 2026-12-18","certa":"B","trab":355,"paga":0,"motivo":"Entrada faltante; retorno13:05, S14:05 órfã, saída19:00 pelos marcos. L087 app/docs/LEIS.md:121"},
  {"i":19,"dia":"col262 2026-09-24","certa":"nenhuma","trab":678,"paga":0,"motivo":"17:50–06:08, retorno02:02; saída de pausa faltante, desconto60. Entrada antecipada preservada. app/docs/LEIS.md:82 app/docs/CORTES.md:916"},
  {"i":20,"dia":"col130 2026-10-29","certa":"nenhuma","trab":672,"paga":0,"motivo":"18:56–07:06, pausa00:33–01:31 de58min. Última E é saída posicional. L115 app/docs/LEIS.md:158"},
  {"i":21,"dia":"col988 2026-11-13","certa":"A","trab":543,"paga":13,"motivo":"09:02–18:52, pausa47, HE autorizada, complemento13; duas pontas distantes. L031/L084 app/docs/LEIS.md:80,118"},
  {"i":22,"dia":"col788 2026-10-01","certa":"nenhuma","trab":1075,"paga":0,"motivo":"Folga; 03:48–04:46 e 06:00–22:58, pausa74. A omite trabalhado; B indeniza pausa tirada. app/docs/LEIS.md:80"},
  {"i":23,"dia":"col247 2026-10-24","certa":"nenhuma","trab":668,"paga":0,"motivo":"18:45–06:53, marca intermediária00:00; pausa incompleta preassinalada60. Entrada antecipada conta. app/docs/LEIS.md:82 app/docs/CORTES.md:916"},
  {"i":24,"dia":"col087 2026-10-19","certa":"B","trab":373,"paga":12,"motivo":"Entrada efetiva14:00, saída21:11, pausa58; realizado433 supera previsto líquido430. Pontualidade zero. app/docs/CORTES.md:1122 app/docs/LEIS.md:80,117"},
  {"i":25,"dia":"col1069 2026-12-21","certa":"nenhuma","trab":625,"paga":0,"motivo":"Folga; 12:20–23:55, pausa69. Ambas omitem trabalhado e cobram pontualidade. L093 app/docs/LEIS.md:113"},
  {"i":26,"dia":"col988 2026-10-16","certa":"sem resposta","trab":null,"paga":0,"motivo":"S12:00 isolada, quatro E; possível fechamento 17/10 às12:00 excede teto provisório. Pareamento [nao verificado]. app/docs/CORTES.md:871"},
  {"i":27,"dia":"col788 2026-10-02","certa":"sem resposta","trab":null,"paga":null,"motivo":"05:29–06:25 e 07:04–22:58, vão39; extensão excede teto provisório. Limite empresarial [nao verificado]. app/docs/CORTES.md:871"},
  {"i":28,"dia":"col082 2026-10-27","certa":"A","trab":447,"paga":0,"motivo":"06:56–15:50, pausa88. Ambas pontas distantes dos marcos; pontualidade zero. L031/L084 app/docs/LEIS.md:80,118"},
  {"i":29,"dia":"col174 2026-11-11","certa":"B","trab":662,"paga":0,"motivo":"18:59–07:01, pausa61; ambas as pontas reais contam no turno noturno. app/docs/CORTES.md:916"},
  {"i":30,"dia":"col1100 2026-12-24","certa":"B","trab":403,"paga":0,"motivo":"09:24–17:07, pausa60, atraso25, saída antecipada233; última marca encerra jornada. L115 app/docs/LEIS.md:158"},
  {"i":31,"dia":"col272 2026-12-09","certa":"nenhuma","trab":275,"paga":0,"motivo":"Entrada10/12 00:22 pertence ao turno9; saída05:57, pausa incompleta60, atraso383. app/docs/CORTES.md:562 app/docs/LEIS.md:82"},
  {"i":32,"dia":"col489 2026-08-28","certa":"A","trab":839,"paga":0,"motivo":"00:00–08:00 pertence ao novo vínculo; 22:00–06:00 segunda jornada, descanso14h, duas pausas60. L132 app/docs/LEIS.md:155"},
  {"i":33,"dia":"col1105 2026-12-25","certa":"A","trab":660,"paga":0,"motivo":"17:54–06:04, pausa70; entrada real antecipada conta no noturno. app/docs/CORTES.md:916"},
  {"i":34,"dia":"col087 2026-10-25","certa":"B","trab":411,"paga":0,"motivo":"10:23–18:16, pausa61; atraso24 limitado a19 pelo previsto líquido430. app/docs/CORTES.md:1122"},
  {"i":35,"dia":"col277 2026-10-28","certa":"nenhuma","trab":662,"paga":0,"motivo":"18:31–06:33, pausa02:00–03:00 de60min; tipos intermediários invertidos. L087 app/docs/LEIS.md:121"},
  {"i":36,"dia":"col363 2026-12-21","certa":"sem resposta","trab":null,"paga":0,"motivo":"E12:30 equidistante dos marcos de pausa; S13:30 e S17:00. Papel inicial [nao verificado]. L087 app/docs/LEIS.md:121"},
  {"i":37,"dia":"col820 2026-10-05","certa":"sem resposta","trab":null,"paga":0,"motivo":"20:14–21:22 fechado; E00:11 próxima de hf. Papel dessa marca [nao verificado]. L087/L115 app/docs/LEIS.md:121,158"},
  {"i":38,"dia":"col087 2026-11-20","certa":"nenhuma","trab":455,"paga":13,"motivo":"10:56–19:27, pausa57, feriado nacional; ambas omitem indenização13. L031/L097 app/docs/LEIS.md:80,117 app/core/views_config.py:126"},
  {"i":39,"dia":"col382 2026-10-26","certa":"nenhuma","trab":423,"paga":0,"motivo":"23:46–07:50, pausa incompleta preassinalada60; antecipação preservada. app/docs/CORTES.md:916 app/docs/LEIS.md:82"},
  {"i":40,"dia":"col450 2026-10-25","certa":"nenhuma","trab":907,"paga":0,"motivo":"12:56–05:03, bruto967, pausa ausente descontada60. L032 app/docs/LEIS.md:82 app/docs/CORTES.md:916"},
  {"i":41,"dia":"col087 2026-12-11","certa":"nenhuma","trab":265,"paga":13,"motivo":"14:00 efetiva–19:22, pausa57; complemento13 devido, pontualidade limitada pelo realizado450. app/docs/LEIS.md:80,117"},
  {"i":42,"dia":"col922 2026-11-04","certa":"B","trab":398,"paga":0,"motivo":"23:11–06:49, retorno04:00, pausa preassinalada60; atraso11, antecipada11. L032/L087 app/docs/LEIS.md:82,121"},
  {"i":43,"dia":"col788 2026-11-02","certa":"sem resposta","trab":null,"paga":null,"motivo":"Múltiplos blocos, marcas consecutivas invertidas e extensão superior ao teto. Jornada e pausas [nao verificado]. app/docs/CORTES.md:871"},
  {"i":44,"dia":"col988 2026-11-21","certa":"A","trab":618,"paga":0,"motivo":"07:46–18:59, pausa54; déficit6 dentro da tolerância. HE autorizada. L031 app/docs/LEIS.md:80"},
  {"i":45,"dia":"col348 2026-10-12","certa":"nenhuma","trab":658,"paga":0,"motivo":"Intermitente; 06:37–18:35, intervalo ausente60 descontado, marca retratada excluída. app/docs/CORTES.md:891 app/docs/LEIS.md:76,82"},
  {"i":46,"dia":"col522 2026-12-21","certa":"A","trab":504,"paga":0,"motivo":"13:36–23:00, pausa60; escala atravessa meia-noite, antecipação preservada. app/docs/CORTES.md:916"},
  {"i":47,"dia":"col820 2026-10-28","certa":"A","trab":174,"paga":0,"motivo":"19:06–23:28, saída efetiva22:00; entrada inicial ausente, marca00:43 do dia seguinte. app/docs/CORTES.md:562,916"},
  {"i":48,"dia":"col788 2026-09-30","certa":"sem resposta","trab":null,"paga":0,"motivo":"05:17–06:11 e 08:05–21:59, vão114; extensão excede teto provisório. Limite empresarial [nao verificado]. app/docs/CORTES.md:871"},
  {"i":49,"dia":"col911 2026-10-22","certa":"B","trab":500,"paga":0,"motivo":"Entrada efetiva10:00, E11:00 excedente, retorno14:00, saída19:20; pausa preassinalada60. L032/L087/L097 app/docs/LEIS.md:82,121,117"},
  {"i":50,"dia":"col300 2026-10-28","certa":"nenhuma","trab":673,"paga":0,"motivo":"17:48–06:01, bruto733; desconta60 sem indenização por marca sem trilha. app/docs/CORTES.md:916,973"},
  {"i":51,"dia":"col220 2026-12-20","certa":"nenhuma","trab":435,"paga":0,"motivo":"07:00 pertence à véspera; jornada22:13–07:00, pausa92. Ambas incluem marca indevida. L085/L115 app/docs/LEIS.md:119,158"},
  {"i":52,"dia":"col923 2026-12-26","certa":"B","trab":427,"paga":0,"motivo":"19:26–05:01, pausa148; intervalo efetivamente tirado, pontualidade zero pelo teto. L031/L093 app/docs/LEIS.md:80,113"},
  {"i":53,"dia":"col297 2026-12-20","certa":"B","trab":483,"paga":0,"motivo":"19:57–05:00, pausa60; entrada antecipada preservada, pontualidade zero pelo teto. app/docs/CORTES.md:916 app/docs/LEIS.md:113"},
  {"i":54,"dia":"col865 2026-10-22","certa":"A","trab":403,"paga":0,"motivo":"12:17–20:00 efetiva, pausa59; atraso limitado a1 pelo realizado419 e previsto líquido420. app/docs/CORTES.md:916,1122"},
  {"i":55,"dia":"col788 2026-10-05","certa":"A","trab":1001,"paga":27,"motivo":"Folga; 05:39–06:29 e 07:02–22:52, pausa33, E23:52 aberta. Complemento27. L031 app/docs/LEIS.md:80"},
  {"i":56,"dia":"col245 2026-12-24","certa":"A","trab":511,"paga":0,"motivo":"08:52–18:31, pausa68; duas pontas distantes, entrada real preservada. L084 app/docs/LEIS.md:118 app/docs/CORTES.md:916"},
  {"i":57,"dia":"col1074 2026-12-09","certa":"B","trab":300,"paga":0,"motivo":"Entrada efetiva12:50, saída19:00, retorno faltante, pausa preassinalada70. L032/L097 app/docs/LEIS.md:82,117"},
  {"i":58,"dia":"col489 2026-08-27","certa":"A","trab":null,"paga":null,"motivo":"27/08 apenas S08:00 órfã; pares de28 pertencem ao novo vínculo. Valores [nao verificado]. L132 app/docs/LEIS.md:155"},
  {"i":59,"dia":"col502 2026-10-14","certa":"nenhuma","trab":214,"paga":0,"motivo":"10:00 efetiva–13:33, pausa139, retorno15:52 aberto. L031/L097 app/docs/LEIS.md:80,117"},
  {"i":60,"dia":"col712 2026-12-16","certa":"nenhuma","trab":296,"paga":0,"motivo":"Entrada faltante; pausa11:01–12:04 de63min, retorno até17:00 efetiva. Déficit9 tolerado. app/docs/LEIS.md:80,117,121"},
  {"i":61,"dia":"col1052 2026-11-27","certa":"A","trab":null,"paga":null,"motivo":"Folga27 sem marco, E21:00 aberta; madrugada28 pertence ao próprio dia. Valores [nao verificado]. app/docs/CORTES.md:562"},
  {"i":62,"dia":"col302 2026-12-06","certa":"sem resposta","trab":null,"paga":0,"motivo":"06:01–00:24 excede teto provisório; S06:02 adicional, retorno faltante. Pareamento [nao verificado]. app/docs/CORTES.md:871"},
  {"i":63,"dia":"col922 2026-11-07","certa":"A","trab":399,"paga":0,"motivo":"23:22–07:01, retorno04:00, pausa preassinalada60; atraso limitado21. L032/L093 app/docs/LEIS.md:82,113"},
  {"i":64,"dia":"col861 2026-12-06","certa":"nenhuma","trab":376,"paga":0,"motivo":"Entrada faltante; retorno13:26, S14:26 órfã, saída19:42. Indenização indevida na A. L087/L031 app/docs/LEIS.md:121,79"},
  {"i":65,"dia":"col451 2026-10-23","certa":"sem resposta","trab":null,"paga":0,"motivo":"06:52–07:00 seguinte daria1447min, excedendo teto provisório. Limite empresarial [nao verificado]. app/docs/CORTES.md:871"},
  {"i":66,"dia":"col1105 2026-12-23","certa":"B","trab":672,"paga":0,"motivo":"06:04 pertence à véspera; 17:54–06:03, pausa57, déficit3 tolerado. L085/L031 app/docs/LEIS.md:119,80"},
  {"i":67,"dia":"col988 2026-10-17","certa":"nenhuma","trab":371,"paga":0,"motivo":"S12:00 isolada; 15:39–22:48, pausa58, última E encerra jornada pela posição. L115 app/docs/LEIS.md:158"},
  {"i":68,"dia":"col382 2026-12-25","certa":"nenhuma","trab":513,"paga":0,"motivo":"19:24–04:58, bruto573, pausa fixa ausente descontada60; antecipação conta. app/docs/LEIS.md:82 app/docs/CORTES.md:916"}
]
```

**Causas agrupadas**

- Entrada antecipada perdida em escala que atravessa meia-noite — 2, 11, 19, 23, 29, 33, 39, 46, 53, 66, 68. app/docs/CORTES.md:916.
- Pausa efetivamente tirada tratada como suprimida — 6, 12, 16, 22, 28, 44, 52, 55, 59. app/docs/LEIS.md:80.
- Pausa ausente ou incompleta sem o desconto devido — 9, 17, 19, 23, 39, 40, 42, 45, 49, 50, 63, 68. app/docs/LEIS.md:82 e app/docs/CORTES.md:973.
- Complemento de pausa paga omitido ou incorreto — 21, 24, 38, 41, 55. app/docs/LEIS.md:80.
- Papel da marca determinado incorretamente pelo tipo gravado — 4, 9, 10, 18, 20, 30, 35, 64, 67. app/docs/LEIS.md:121,158.
- Pontualidade cobrada em folga ou jornada aberta — 1, 7, 8, 13, 25, 60. app/docs/LEIS.md:113 e app/ponto/motor_calculo_v2.py:1265.
- Teto de pontualidade incorreto — 2, 24, 34, 54. app/docs/LEIS.md:113 e app/docs/CORTES.md:1122.
- Dia da jornada ou troca de vínculo incorretos — 31, 32, 51, 58, 61, 66. app/docs/LEIS.md:119,155 e app/docs/CORTES.md:562.
- Limite de jornada contínua ou papel de marca insuficientemente determinado — 5, 14, 15, 26, 27, 36, 37, 43, 48, 62, 65. app/docs/CORTES.md:871 e app/docs/LEIS.md:121,158.
- Vínculos inativos sem término foram excluídos da candidatura à vigência nos dias 15, 21, 37, 44, 47, 56. A geradora efetiva da célula não consta do anexo [nao verificado]. app/escala/alimentacao.py:262.
- Para o dia 38, se o feriado não estiver registrado no calendário efetivo, o trabalhado pela janela diurna seria 271; a indenização permanece 13. Calendário efetivo [nao verificado]. app/docs/LEIS.md:80,117.

**Critério da comparação:** considerei rubricas omitidas em contas fechadas como zero. Essa convenção do anexo, a trilha da indenização ausente e os parâmetros empresariais necessários à apuração integral de HE e noturno estão [nao verificado].

## 28/12 04:25 · sessao 5cc81cf04fb3 · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: so A 17 | so B 22 | as duas 0 | nenhuma 21 | sem resposta 8 | proximo: conferir a chave | onde: app/docs/LEIS.md:138

```json
[
  {"i":1,"dia":"col829 2026-11-21","certa":"B","trab":453,"paga":0,"motivo":"06:57–16:01, pausa91. Ambas pontas distantes, pontualidade zero. app/docs/LEIS.md:80,118"},
  {"i":2,"dia":"col789 2026-12-18","certa":"B","trab":440,"paga":0,"motivo":"08:00–20:20, pausa60, cômputo10:00–18:20 pela janela diurna. app/docs/LEIS.md:117; app/docs/CORTES.md:916"},
  {"i":3,"dia":"col789 2026-12-07","certa":"nenhuma","trab":439,"paga":0,"motivo":"07:30–15:50, pausa60. Folga impõe atraso e antecipada zero. app/docs/LEIS.md:113"},
  {"i":4,"dia":"col288 2026-10-22","certa":"A","trab":351,"paga":0,"motivo":"17:08–23:03, pausa prevista anterior à entrada, cômputo até23:00, atraso limitado305. Atraso em A [nao verificado]. app/docs/LEIS.md:82,113,117"},
  {"i":5,"dia":"col297 2026-09-21","certa":"sem resposta","trab":null,"paga":null,"motivo":"Troca de vínculo na virada, marcas invertidas e período superior a16h. Pareamento indeterminado. app/docs/LEIS.md:155; app/docs/CORTES.md:1604"},
  {"i":6,"dia":"col968 2026-12-20","certa":"A","trab":662,"paga":0,"motivo":"06:58–19:00, pausa60. Duas pontas distantes, jornada única, pontualidade zero. app/docs/LEIS.md:80,118"},
  {"i":7,"dia":"col407 2026-12-25","certa":"B","trab":504,"paga":0,"motivo":"Folga, 13:11–22:35, pausa60, pontualidade zero. Trabalhado informado por B [nao verificado]. app/docs/LEIS.md:80,113"},
  {"i":8,"dia":"col082 2026-10-14","certa":"B","trab":451,"paga":0,"motivo":"07:06–16:00, pausa83. Ambas pontas distantes, pontualidade zero. app/docs/LEIS.md:80,118"},
  {"i":9,"dia":"col638 2026-10-19","certa":"nenhuma","trab":450,"paga":0,"motivo":"06:56–22:14, cômputo11:00–20:00, pausa prevista90 pré-assinalada, flag falsa. app/docs/LEIS.md:79,82,117"},
  {"i":10,"dia":"col638 2026-10-01","certa":"B","trab":447,"paga":0,"motivo":"06:59–15:53, pausa87. Ambas pontas distantes, pontualidade zero. app/docs/LEIS.md:80,118"},
  {"i":11,"dia":"col634 2026-12-19","certa":"nenhuma","trab":360,"paga":0,"motivo":"20:05–03:05 seguinte, retorno faltante, pré-assinalação60, atraso limitado300. app/docs/LEIS.md:79,82,113,119"},
  {"i":12,"dia":"col082 2026-10-12","certa":"A","trab":473,"paga":0,"motivo":"06:58–15:51, pausa60, diferença inferior a10; ambas pontas distantes. app/docs/LEIS.md:80,118"},
  {"i":13,"dia":"col282 2026-12-26","certa":"nenhuma","trab":655,"paga":0,"motivo":"19:05–07:00 seguinte, última E no marco hf. Retorno faltante, pré-assinalação60. app/docs/LEIS.md:121; app/docs/CORTES.md:973"},
  {"i":14,"dia":"col820 2026-10-20","certa":"cadastro","trab":null,"paga":null,"motivo":"Vigências sobrepostas em outubro. Vínculo efetivo indeterminado. app/docs/LEIS.md:72"},
  {"i":15,"dia":"col087 2026-12-18","certa":"nenhuma","trab":450,"paga":0,"motivo":"Folga, 10:57–19:27, pausa60. Pontualidade zero. app/docs/LEIS.md:80,113"},
  {"i":16,"dia":"col949 2026-11-03","certa":"cadastro","trab":null,"paga":null,"motivo":"Vigências sobrepostas com escalas diurna e noturna incompatíveis. app/docs/LEIS.md:72"},
  {"i":17,"dia":"col468 2026-11-21","certa":"B","trab":418,"paga":0,"motivo":"08:57–18:00, pausa82. Última E fecha posicionalmente, cômputo09:00–17:20. app/docs/LEIS.md:117,158"},
  {"i":18,"dia":"col922 2026-12-23","certa":"nenhuma","trab":523,"paga":0,"motivo":"23:40–09:25 seguinte, pausa62. Cauda pertence ao dia23; atraso limitado a zero. app/docs/LEIS.md:80,113,119"},
  {"i":19,"dia":"col922 2026-10-25","certa":"sem resposta","trab":null,"paga":null,"motivo":"254 minutos fechados; retorno07:00 e marca23:10 coincidente com próxima jornada deixam fechamento incerto. app/docs/LEIS.md:119,122; app/docs/CORTES.md:1604"},
  {"i":20,"dia":"col735 2026-11-16","certa":"B","trab":380,"paga":0,"motivo":"09:44–17:04, retorno faltante, pré-assinalação60; atraso104, antecipada55. app/docs/LEIS.md:82,121"},
  {"i":21,"dia":"col474 2026-12-24","certa":"B","trab":509,"paga":0,"motivo":"19:31–05:00 seguinte, pausa60. Teto pontualidade zero, cauda pertence ao dia24. app/docs/LEIS.md:113,119"},
  {"i":22,"dia":"col926 2026-10-22","certa":"B","trab":307,"paga":0,"motivo":"08:01–18:06, pausa119, início computável11:00. Trabalho real486 zera pontualidade. app/docs/LEIS.md:113,117; app/docs/CORTES.md:916"},
  {"i":23,"dia":"col465 2026-09-21","certa":"A","trab":360,"paga":0,"motivo":"12:58–19:39, cômputo até19:30, sobreposição da pausa prevista31, atraso limitado290. app/docs/LEIS.md:82,113,117"},
  {"i":24,"dia":"col491 2026-10-17","certa":"B","trab":420,"paga":0,"motivo":"22:50–06:50 seguinte, pausa60. Entrada antecipada integra trabalhado; teto pontualidade zero. app/docs/CORTES.md:916; app/docs/LEIS.md:113"},
  {"i":25,"dia":"col297 2026-09-22","certa":"nenhuma","trab":539,"paga":0,"motivo":"23:28–09:28 seguinte, pausa61, última E fecha. Marcas01:56 e02:56 pertencem ao dia21. app/docs/LEIS.md:119,158"},
  {"i":26,"dia":"col446 2026-12-06","certa":"B","trab":441,"paga":0,"motivo":"Folga, 11:00–19:20, pausa60, pontualidade zero. Trabalhado informado por B [nao verificado]. app/docs/LEIS.md:80,113"},
  {"i":27,"dia":"col915 2026-10-11","certa":"nenhuma","trab":114,"paga":11,"motivo":"08:48–16:34, início computável14:40, pausa49, retorno17:22 aberto. Total pendente. app/docs/LEIS.md:80,122; app/docs/CORTES.md:916,970"},
  {"i":28,"dia":"col474 2026-12-25","certa":"A","trab":507,"paga":0,"motivo":"19:33–05:00 seguinte, pausa60. Madrugada pertence ao dia25; pontualidade zero pelo teto. app/docs/LEIS.md:113,119"},
  {"i":29,"dia":"col1105 2026-12-18","certa":"nenhuma","trab":null,"paga":null,"motivo":"05:59 pertence à jornada anterior; entrada17:57 aberta. Total trabalhado [nao verificado]. app/docs/LEIS.md:119,122"},
  {"i":30,"dia":"col670 2026-11-22","certa":"nenhuma","trab":420,"paga":0,"motivo":"12:38–20:02, cômputo até20:00, sobreposição da pausa prevista22; retorno faltante. app/docs/LEIS.md:79,82,117"},
  {"i":31,"dia":"col087 2026-09-27","certa":"B","trab":424,"paga":11,"motivo":"10:16–18:23, cômputo até18:20, pausa59. Teto líquido430 menos427 reais: atraso3. app/docs/LEIS.md:80,113; app/docs/CORTES.md:1122"},
  {"i":32,"dia":"col836 2026-11-06","certa":"nenhuma","trab":300,"paga":0,"motivo":"08:20–14:36, três pares, pausas13 e63, atraso20, antecipada144. app/docs/LEIS.md:113,154"},
  {"i":33,"dia":"col934 2026-10-16","certa":"B","trab":420,"paga":0,"motivo":"06:59–14:00, pausa59, retorno14:59 aberto. Próxima entrada após16h de vão. app/docs/CORTES.md:908,970"},
  {"i":34,"dia":"col255 2026-11-02","certa":"nenhuma","trab":633,"paga":0,"motivo":"18:27–06:00 seguinte, última E coincide com hf, pausa60 pré-assinalada. app/docs/LEIS.md:121; app/docs/CORTES.md:973"},
  {"i":35,"dia":"col618 2026-10-30","certa":"A","trab":297,"paga":0,"motivo":"07:03–17:00, pausa60, cômputo limitado a13:00 pela janela diurna. app/docs/LEIS.md:117; app/docs/CORTES.md:916"},
  {"i":36,"dia":"col219 2026-11-13","certa":"nenhuma","trab":473,"paga":0,"motivo":"19:07–07:04 seguinte, pausas132 e111; três pares, atraso8. As seis marcas pertencem ao dia13. app/docs/LEIS.md:119,121,154"},
  {"i":37,"dia":"col152 2026-12-27","certa":"nenhuma","trab":481,"paga":0,"motivo":"Folga, 07:26–16:25, pausa59, pontualidade zero. app/docs/LEIS.md:80,113"},
  {"i":38,"dia":"col087 2026-10-28","certa":"A","trab":371,"paga":11,"motivo":"12:48–21:10, início computável14:00, pausa59. Real443 supera previsto líquido430; antecipada zero. app/docs/LEIS.md:80,117; app/docs/CORTES.md:1122"},
  {"i":39,"dia":"col516 2026-11-23","certa":"A","trab":651,"paga":0,"motivo":"19:14–07:05 seguinte, retorno faltante, pré-assinalação60. Atraso limitado9. app/docs/LEIS.md:79,82,113,119"},
  {"i":40,"dia":"col986 2026-12-18","certa":"nenhuma","trab":420,"paga":0,"motivo":"13:59–23:00, cômputo até22:00, pausa60 pré-assinalada; atraso limitado180. app/docs/LEIS.md:79,82,113,117"},
  {"i":41,"dia":"col988 2026-11-24","certa":"B","trab":548,"paga":0,"motivo":"08:50–18:54, pausa57. Ambas pontas distantes, pontualidade zero. app/docs/LEIS.md:80,118"},
  {"i":42,"dia":"col407 2026-12-26","certa":"B","trab":500,"paga":0,"motivo":"13:16–22:36, pausa61. Ambas pontas distantes, pontualidade zero. app/docs/LEIS.md:80,118"},
  {"i":43,"dia":"col599 2026-10-04","certa":"A","trab":661,"paga":0,"motivo":"11:28–23:30, pausa61. Ambas pontas distantes, pontualidade zero. app/docs/LEIS.md:80,118"},
  {"i":44,"dia":"col899 2026-09-26","certa":"cadastro","trab":null,"paga":null,"motivo":"Vínculos 6x1 e 12x36 sobrepostos, intervalos distintos. app/docs/LEIS.md:72"},
  {"i":45,"dia":"col788 2026-09-24","certa":"sem resposta","trab":null,"paga":null,"motivo":"Entradas consecutivas, marcas órfãs e possível par de17h01. Papéis e fechamento indeterminados. app/docs/LEIS.md:121,122; app/docs/CORTES.md:1604"},
  {"i":46,"dia":"col866 2026-09-29","certa":"nenhuma","trab":660,"paga":0,"motivo":"05:54–21:58, cômputo06:00–18:00, pausa60 pré-assinalada por duração. HE recusada. app/docs/LEIS.md:117; app/docs/CORTES.md:973"},
  {"i":47,"dia":"col898 2026-11-30","certa":"A","trab":298,"paga":0,"motivo":"18:33–00:31 seguinte, retorno faltante, pré-assinalação60, atraso limitado362. app/docs/LEIS.md:79,82,113,119"},
  {"i":48,"dia":"col995 2026-12-27","certa":"sem resposta","trab":60,"paga":null,"motivo":"15:09–16:09, parte fechada60. Última marca junto ao intervalo, saída definitiva incerta. app/docs/LEIS.md:122; app/docs/CORTES.md:675"},
  {"i":49,"dia":"col865 2026-12-27","certa":"nenhuma","trab":498,"paga":0,"motivo":"Folga, 13:30–22:47, pausa59. Pontualidade zero. app/docs/LEIS.md:80,113"},
  {"i":50,"dia":"col376 2026-12-16","certa":"nenhuma","trab":258,"paga":0,"motivo":"Entrada faltante, pausa72, bloco fechado13:09–17:27. Atraso efetivo [nao verificado]; ambas atribuem atraso. app/docs/LEIS.md:652"},
  {"i":51,"dia":"col751 2026-09-21","certa":"A","trab":485,"paga":0,"motivo":"07:58–17:01, pausa58, intermitente sem marcos. Pontualidade zero. app/docs/LEIS.md:80,113"},
  {"i":52,"dia":"col988 2026-11-09","certa":"B","trab":536,"paga":0,"motivo":"08:40–18:40, pausa64, ambas pontas distantes, HE autorizada. app/docs/LEIS.md:118; app/docs/CORTES.md:916"},
  {"i":53,"dia":"col118 2026-12-09","certa":"nenhuma","trab":226,"paga":0,"motivo":"Entrada faltante, pausa160, bloco fechado14:40–18:27. Atraso efetivo [nao verificado]; ambas atribuem atraso. app/docs/LEIS.md:652"},
  {"i":54,"dia":"col991 2026-12-23","certa":"B","trab":300,"paga":0,"motivo":"08:36–18:00, início computável12:00, pausa60; trabalho real zera pontualidade. app/docs/LEIS.md:113,117; app/docs/CORTES.md:916"},
  {"i":55,"dia":"col988 2026-10-15","certa":"sem resposta","trab":null,"paga":null,"motivo":"03:00, duas saídas11:09 e12:00; papéis de pausa e fechamento incertos. app/docs/LEIS.md:121,122"},
  {"i":56,"dia":"col087 2026-12-26","certa":"nenhuma","trab":348,"paga":12,"motivo":"10:57–20:46, início computável14:00, pausa58 devida70. Déficit indenizável12. app/docs/LEIS.md:80; app/docs/CORTES.md:916"},
  {"i":57,"dia":"col947 2026-12-05","certa":"B","trab":602,"paga":0,"motivo":"08:00–19:01, retorno faltante, pausa60 pré-assinalada, antecipada58. app/docs/LEIS.md:79,82,121"},
  {"i":58,"dia":"col787 2026-12-15","certa":"B","trab":466,"paga":0,"motivo":"07:43–16:45, início computável08:00, retorno faltante, pausa60 pré-assinalada, antecipada limitada58. app/docs/LEIS.md:82,113,117"},
  {"i":59,"dia":"col288 2026-12-23","certa":"B","trab":337,"paga":0,"motivo":"17:23–23:02, cômputo até23:00, pausa prevista anterior à entrada, atraso limitado321. app/docs/LEIS.md:82,113,117"},
  {"i":60,"dia":"col992 2026-12-22","certa":"A","trab":505,"paga":0,"motivo":"19:36–05:00 seguinte, pausa60, antecipada limitada a zero. app/docs/LEIS.md:113,119; app/docs/CORTES.md:916"},
  {"i":61,"dia":"col1102 2026-12-26","certa":"A","trab":665,"paga":0,"motivo":"18:52–06:55 seguinte, pausa58; duração cadastrada0 diverge dos marcos60, ambas pontas distantes. app/docs/LEIS.md:80,118,119"},
  {"i":62,"dia":"col926 2026-12-23","certa":"A","trab":303,"paga":0,"motivo":"07:59–17:03, início computável11:00, pausa61. Trabalho real484 zera pontualidade. app/docs/LEIS.md:113,117; app/docs/CORTES.md:916"},
  {"i":63,"dia":"col355 2026-10-25","certa":"A","trab":352,"paga":0,"motivo":"15:00–20:52, pausa prevista anterior à entrada. Atraso limitado308, rubrica em A [nao verificado]. app/docs/LEIS.md:82,113,121"},
  {"i":64,"dia":"col868 2026-10-19","certa":"nenhuma","trab":395,"paga":0,"motivo":"Primeiro par19:11–01:45 pertence ao dia19; segundo02:52–06:55 ao dia20 pela troca de vínculo. app/docs/LEIS.md:119,155"},
  {"i":65,"dia":"col865 2026-11-21","certa":"A","trab":419,"paga":0,"motivo":"14:49–22:49, pausa60, HE autorizada; antecipada11 limitada a1 pelo teto líquido. app/docs/LEIS.md:113; app/docs/CORTES.md:1122"},
  {"i":66,"dia":"col996 2026-10-23","certa":"B","trab":440,"paga":0,"motivo":"06:55–15:55, cômputo07:00–15:50, retorno faltante, pausa90 pré-assinalada. app/docs/LEIS.md:79,82,117"},
  {"i":67,"dia":"col975 2026-11-01","certa":"A","trab":644,"paga":0,"motivo":"06:14–18:01, pausa63, intermitente sem marcos. Pontualidade zero. app/docs/LEIS.md:80,113"},
  {"i":68,"dia":"col922 2026-12-25","certa":"B","trab":912,"paga":0,"motivo":"06:42–23:36, pausa103, duas pontas distantes. Jornada longa gera aviso. app/docs/LEIS.md:118; app/docs/CORTES.md:911"}
]
```

**Causas agrupadas**

- **Pausa efetivamente gozada tratada como suprimida:** 1, 6, 8, 10, 12, 17, 18, 27, 32, 38, 41, 42, 56, 68. Complemento cadastrado com tolerância de 10 minutos. `app/docs/LEIS.md:80` e `app/docs/CORTES.md:2208`.
- **Pausa pré-assinalada e retorno faltante:** 9, 11, 13, 20, 23, 30, 34, 39, 40, 46, 47, 57, 58, 66. `app/docs/LEIS.md:79`, `app/docs/LEIS.md:82` e `app/docs/CORTES.md:973`.
- **Entrada antecipada e saída prorrogada:** 2, 4, 17, 22, 24, 25, 27, 31, 35, 38, 46, 54, 56, 59, 60, 62, 66. O corte escrito restringe a emenda aos turnos que cruzam a meia-noite, no 12x36 e Comercial. `app/docs/LEIS.md:117` e `app/docs/CORTES.md:916`.
- **Horário cadastrado distante da jornada real:** 1, 6, 8, 10, 12, 41, 42, 43, 52, 61, 68. Afastamento das duas pontas superior a três horas. `app/docs/LEIS.md:118`.
- **Madrugada atribuída ao dia errado:** 18, 21, 25, 28, 29, 34, 36, 39, 47, 64. A L-085 inclui expressamente a entrada que escorrega para depois da meia-noite. A troca de vínculo tem a exceção da L-132. `app/docs/LEIS.md:119` e `app/docs/LEIS.md:155`.
- **Tipo gravado e saída posicional:** 4, 13, 17, 20, 23, 25, 34, 57, 58, 59, 63, 66. `app/docs/LEIS.md:121` e `app/docs/LEIS.md:158`.
- **Pontualidade indevida em folga ou superior ao déficit real:** 3, 7, 15, 26, 31, 37, 38, 49, 65. `app/docs/LEIS.md:113` e `app/docs/CORTES.md:1122`.
- **Entrada faltante:** 50 e 53. Os minutos apresentados correspondem ao bloco comprovadamente fechado. `app/docs/LEIS.md:652`.
- **Cadastro conflitante:** 14, 16 e 44. Incluídos nos oito casos sem resposta do resumo. `app/docs/LEIS.md:72`.
- **Pareamento ou fechamento indeterminado:** 5, 19, 45, 48 e 55. `app/docs/LEIS.md:122` e `app/docs/CORTES.md:675`.
- **Limites da comparação:** campos omitidos por A ou B, composição de HE, regime do noturno e trilha cadastral da indenização permanecem [nao verificado]. Os vereditos favoráveis consideram os campos efetivamente apresentados.

## 28/12 04:22 · sessao b734fbacad1d · - · - · origem=Ronald (tmux)

| Dia | Certa | Trab | Paga | Motivo |
|---|---|---:|---:|---|
| 47 | A | 174 | 0 | Par 19:06–23:28, limite diurno 22:00. L097, CORTES.md:916. Pertencimento de 00:43 incerto. |
| 48 | sem resposta | null | null | Dois pares fechados, pausa114, extensão superior ao teto padrão; cadastro empresarial omitido. CORTES.md:871. |
| 49 | B | 500 | 0 | Entrada efetiva10:00, retorno14:00, saída19:20, intervalo preassinalado60. LEIS.md:82,117,121. |
| 50 | nenhuma | 673 | 0 | Bruto733, pausa por duração ausente descontada sem indenização. CORTES.md:916,973. |
| 51 | nenhuma | 435 | 0 | 07:00 pertence à véspera. Jornada22:13–07:00, pausa92. LEIS.md:119,158. |
| 52 | B | 427 | 0 | 19:26–05:01, pausa148. LEIS.md:80, CORTES.md:916. |
| 53 | B | 483 | 0 | 19:57–05:00, pausa60. CORTES.md:916, LEIS.md:80. |
| 54 | A | 403 | 0 | Pausa59, antecipação inexistente, atraso limitado a1 pelo trabalhado real419. CORTES.md:916,1122. |
| 55 | A | 1001 | 27 | Folga, pausa33, 23:52 aberta. LEIS.md:80,113. |
| 56 | A | 511 | 0 | 08:52–18:31, pausa68, vínculo inativo sem fim excluído. CORTES.md:916, LEIS.md:80. |
| 57 | B | 300 | 0 | 12:50–19:00, retorno faltante, preassinalação70. LEIS.md:82,83,117. |
| 58 | A | null | null | 27/08 só saída órfã; pares de28 pertencem ao novo vínculo. LEIS.md:155. |
| 59 | nenhuma | 214 | 0 | 10:00–13:33 efetivo, pausa139, retorno15:52 aberto. LEIS.md:80,117. |
| 60 | nenhuma | 296 | 0 | Entrada faltante, retorno12:04–17:00 efetivo, pausa63. LEIS.md:80,117,121. |
| 61 | A | null | null | Folga27 sem marco, entrada21:00 aberta; madrugada28 sem herança. CORTES.md:562. |
| 62 | sem resposta | null | null | Extensão superior ao teto padrão, duas saídas, retorno faltante. CORTES.md:871. |
| 63 | A | 399 | 0 | 23:22–07:01, retorno04:00, pausa preassinalada60, atraso limitado21. LEIS.md:82,113,121. |
| 64 | nenhuma | 376 | 0 | Retorno13:26–19:42, entrada faltante, papel de14:26 incerto. LEIS.md:79,121. |
| 65 | sem resposta | null | null | Par hipotético1447 minutos excede teto padrão; cadastro empresarial omitido. CORTES.md:871. |
| 66 | B | 672 | 0 | 06:04 pertence à véspera; 17:54–06:03, pausa57. LEIS.md:80,119; CORTES.md:916. |
| 67 | nenhuma | 371 | 0 | 15:39–22:48, pausa58, última E é saída posicional. LEIS.md:118,158. |
| 68 | nenhuma | 513 | 0 | 19:24–04:58 bruto573, pausa fixa ausente descontada60. LEIS.md:82; CORTES.md:916. |

## 28/12 04:21 · sessao 92653de0114e · - · - · origem=Ronald (tmux)

Dias 24–46, pela leitura das marcações e leis:

| Dia | Certa | Trab. | Paga | Motivo |
|---|---|---:|---:|---|
| 24 | B | 373 | 12 | Pausa 58, entrada efetiva 14h, teto sobre realizado bruto. LEIS:80,113,117; CORTES:1122. |
| 25 | nenhuma | 625 | 0 | Folga, 12:20–23:55, pausa 69, pontualidade zero. LEIS:80,113. |
| 26 | sem resposta | null | null | Saída isolada, quatro entradas consecutivas e possível par excessivamente longo no dia seguinte. LEIS:121,158; CORTES:871. |
| 27 | sem resposta | null | null | Blocos 05:29–06:25 e 07:04–22:58 excedem teto de jornada, pausa 39. CORTES:871. |
| 28 | A | 447 | 0 | 06:56–15:50, pausa 88, ambas pontas distantes. LEIS:80,118. |
| 29 | B | 662 | 0 | 18:59–07:01, pausa 61, antecipação noturna integra trabalhado. CORTES:916. |
| 30 | B | 403 | 0 | 09:24–17:07, pausa 60, atraso 25, saída antecipada 233. LEIS:82,158. |
| 31 | nenhuma | 275 | 0 | 00:22–05:57 pertence ao dia 9, pausa incompleta pré-assinalada 60. LEIS:79,82,119; CORTES:562. |
| 32 | A | 839 | 0 | Troca de vínculo atribui pares 00:00–08:00 ao dia 28, segunda jornada 22:00–06:00. LEIS:155; CORTES:562,871. |
| 33 | A | 660 | 0 | 17:54–06:04, pausa 70, antecipação noturna integra trabalhado. CORTES:916. |
| 34 | B | 411 | 0 | 10:23–18:16, pausa 61, atraso limitado a 19 pelo teto líquido. LEIS:113; CORTES:754,1122. |
| 35 | nenhuma | 662 | 0 | 18:31–06:33, pausa 02:00–03:00 reconhecida independentemente dos tipos invertidos. LEIS:80,121. |
| 36 | sem resposta | null | null | Duas marcas disputam os papéis do intervalo, entrada efetiva indeterminada. LEIS:121,158. |
| 37 | cadastro | null | null | Vigências sobrepostas. LEIS:72. |
| 38 | nenhuma | 455 | 13 | 10:56–19:27, pausa 57, feriado nacional; calendário efetivo [nao verificado]. LEIS:80,117; app/core/views_config.py:126. |
| 39 | nenhuma | 423 | 0 | 23:46–07:50, pausa incompleta pré-assinalada 60, antecipação noturna preservada. LEIS:79,82; CORTES:916. |
| 40 | nenhuma | 907 | 0 | 12:56–05:03, pausa não batida pré-assinalada 60. LEIS:79,82; CORTES:916. |
| 41 | nenhuma | 265 | 13 | 10:55–19:22, pausa 57, entrada diurna recortada às 14h. LEIS:80,117,118. |
| 42 | B | 398 | 0 | 23:11–06:49, pausa incompleta pré-assinalada 60, atraso 11, saída antes 11. LEIS:79,82,121. |
| 43 | sem resposta | null | null | Sucessão de blocos e tipos invertidos extrapola limite da jornada. CORTES:871. |
| 44 | cadastro | null | null | Vigências abertas coincidentes. LEIS:72. Isoladamente, 618 trabalhados e pausa54, indenização zero. LEIS:80. |
| 45 | nenhuma | 658 | 0 | 06:37–18:35, pausa cadastrada 60, marca retratada excluída. LEIS:76,79,82; CORTES:891. |
| 46 | A | 504 | 0 | 13:36–23:00, pausa 60, escala atravessa meia-noite. CORTES:916. |

Ressalvas: no dia 27, a pausa de 39 implicaria indenização de 21 minutos se reconhecida na mesma jornada (LEIS:80). No dia 38, no cenário sem feriado efetivo, o trabalhado seria 271 (LEIS:117). No dia 32, as duas jornadas têm pausas efetivas de aproximadamente 60 minutos cada (LEIS:80; CORTES:871).

## 28/12 04:21 · sessao da2f5b54a7d6 · - · - · origem=Ronald (tmux)

Dias 1–23 conferidos, com resultados e referências enviados para consolidação.

Correção relevante do dia 17: nenhuma. Trabalhado 662 minutos e pausa paga zero, conforme app/docs/CORTES.md:973 e :916.

Dias 5, 15 e 18 apresentam ambiguidades de enquadramento. Dia 2 exige verificar a saída antecipada de aproximadamente 10 minutos, conforme app/docs/LEIS.md:113.

_7862 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
