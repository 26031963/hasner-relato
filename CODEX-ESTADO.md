# CODEX-ESTADO

> Ultima resposta processada: **13/12/2026 19:41** · publicado em **13/12/2026 19:43** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 13/12 19:41 · sessao 28a37e4f0777 · CONFERENCIA-MAO-DUPLA-1312-1940 · verificador · origem=Code

RESUMO: vermelho | proximo: decidir se regressão da volta, bug provado, entrega obrigatória ou PRONTO e dúvida ainda barram mão dupla | onde: CLAUDE.md:162

**1. Referências do aval.** O “a critério” está em `CLAUDE.md:174`, com o rito proporcional em `:172–173`. As linhas `:164–166` tratam de entrega, PRONTO e prova. Os quatro danos estão em `:162–163`; `:159` classifica caminhos. `bin/mao_unica.py:220` aponta certo para a função, que devolve mão dupla em `:237`. (`x_aval.txt:2`, anexo)

**2. O que barra hoje e o que o aval faz.** (`x_aval.txt:2`, anexo)

| Item | Hoje | Aval |
|---|---|---|
| Dinheiro errado | Barra. `CLAUDE.md:162` | Mantém. |
| Competência exportada | Barra. `CLAUDE.md:162` | Mantém. |
| Dado corrompido ou misturado em silêncio | Barra. `CLAUDE.md:163` | Mantém. |
| Sem volta | Barra. `CLAUDE.md:163` | Mantém. |
| Regressão criada pela volta | Barra. `CLAUDE.md:163` | Muda para lista se nenhum dos quatro danos for provado. |
| Bug provado no caminho | Barra. `CLAUDE.md:163–165` | Muda para lista na mesma condição. |
| Entrega obrigatória ou PRONTO descumpridos | Barram. `CLAUDE.md:164` | Muda para lista quando tratados como achado. O efeito como portão próprio ficou aberto. |
| Dúvida | Barra. `CLAUDE.md:167` | Silêncio expresso. A exigência de prova permite mandar a dúvida para lista. |
| Inteira vermelha | Barra por portão próprio. `CLAUDE.md:172` | Silêncio expresso. “A obra pousa com a lista” precisa ressalvar esse portão. |

**3. Alcance.** Concorrência, schema e multi-tenant podem cair na frase do aval se o juiz devolver falso. Migration já dá mão única. A regra viva exige revisão Codex, opus final, mutante e censo também nos três casos. Na pétrea, vale mão única com opus final completo e `APROVA-DIFF` mesmo com falso. No código, a aprovação do diff guardado é checada antes do aviso B3. (`x_aval.txt:2–4`, `bin/mao_unica.py:23`, `bin/mao_unica.py:199–237`, `CLAUDE.md:172–174`, `CLAUDE.md:301`, `.claude/skills/cura-e-selos/SKILL.md:55–57`, `bin/disjuntor.py:2395–2407`)

**4. Divergências para o chat.** As opções A preservam os portões e o alcance da regra atual. As B exigem alteração expressa. (`x_aval.txt:2–5`, anexo)

- **Regressão da volta ainda barra?** A) Barra. B) Vira lista fora dos quatro danos. `CLAUDE.md:163`, `CLAUDE.md:146–150`.
- **Bug provado no caminho ainda exige cura antes do pouso?** A) Exige. B) Vira lista fora dos quatro danos. `CLAUDE.md:24–25`, `CLAUDE.md:163–165`, `app/docs/LEIS.md:110`.
- **Entrega obrigatória ou PRONTO faltante ainda barra?** A) Barra. B) Pode pousar com a falta registrada. `CLAUDE.md:164`, `app/docs/LEIS.md:116`, `app/docs/LEIS.md:159`.
- **Dúvida sobre o produtor ainda barra?** A) Barra. B) Vai à lista até haver prova de um dos quatro danos. `CLAUDE.md:167`, `.claude/agents/verificador.md:19–22`.
- **Inteira vermelha ainda barra?** A) Barra. B) Pode virar lista e permitir o pouso. `CLAUDE.md:172`, `.claude/skills/cura-e-selos/SKILL.md:50–51`, `.claude/skills/codex-e-agentes/SKILL.md:61–67`, `.claude/skills/suite-e-pistas/SKILL.md:18`, `.claude/skills/raias-e-pouso/SKILL.md:46`, `app/docs/CORTES.md:646`, `app/docs/LEIS.md:112`, `app/docs/LEIS.md:133`.
- **O laço ainda segura construtor até a decisão quando dispara?** A) Sim. B) Só com prova de um dos quatro danos. `CLAUDE.md:212–218`, `.claude/skills/cura-e-selos/SKILL.md:42–50`.
- **Correção de redação exige reconferência quando o recibo é exigível?** A) Sim, ou dispensa literal. B) A passada única basta também nesse caso. `CLAUDE.md:221–225`, `bin/disjuntor.py:3809–3822`.
- **O regime de lista alcança concorrência, schema ou multi-tenant com juiz falso?** A) Ficam fora, com rito obrigatório. B) A lista vale também nesses casos, com o rito obrigatório preservado. `CLAUDE.md:173`, `.claude/skills/cura-e-selos/SKILL.md:54–57`, `app/docs/CORTES.md:645–646`.
- **Juiz falso pode tirar o diff pétreo do rito integral?** A) Prevalece a pétrea. B) Prevalece o falso, mediante alteração expressa do rito. `CLAUDE.md:301`, `app/docs/CORTES.md:681–682`, `.claude/skills/cura-e-selos/SKILL.md:57`.

Também precisam de remissão explícita ao PRINCÍPIO a triagem que manda bloqueio confirmado de volta à cura, o aviso B3 limitado ao merge e a L-126, que ainda diz “TODA obra” com opus final “sem exceção”, embora a regra proporcional já tenha sido registrada. (`.claude/skills/cura-e-selos/SKILL.md:42–57`, `.claude/skills/paradas-e-avais/SKILL.md:20–28`, `app/docs/LEIS.md:149`, `app/docs/LEIS.md:224`, `app/docs/CORTES.md:645`)

**5. Minuta mínima, se prevalecerem as opções A.** Inserir no PRINCÍPIO após `CLAUDE.md:174`, antes de `MENOS-E-MAIS` em `:175`. O aval pede registro imediato no RELATO e inclusão pela próxima vaga de ferramenta, com Codex escrevendo e opus conferindo. Cumprimento [nao verificado]. (`x_aval.txt:4`, `CLAUDE.md:297–301`)

> Em mão dupla fora da pétrea e do rito obrigatório acima, achado de verificador, conferência de aval ou laço que não configure bloqueio deste PRINCÍPIO vai ao RELATO e não segura construtor nem pouso. Cumpridos os portões, pousa com a lista. A conferência de aval tem uma passada, com correção de redação no ato, observada a reconferência quando exigível. [nao verificado]

## 13/12 19:37 · sessao 1e785e074a99 · TROCA-DE-POSTO-SEM-VINCULO · verificador · origem=Code

RESUMO: bloqueia 1 | fila 3 | proximo: corrigir a resposta quando a leitura falha após a gravação | onde: app/colaboradores/views.py:1504

**BLOQUEIA**

- **Criado pela obra.** Se o carregador falhar, posto e histórico já foram gravados e a tela recebe erro. `vincular_posto` via HTMX já podia falhar nas consultas de escala e geo, e o painel de adicionar/retirar já consultava o banco após gravar. Na transferência e no vínculo sem HTMX, a obra introduziu a consulta pós-gravação onde a resposta antes seguia direto para a confirmação. O teste força a exceção e confere a gravação. `app/colaboradores/views.py:382`, `app/colaboradores/views.py:384`, `app/colaboradores/views.py:633`, `app/colaboradores/views.py:1504`, `app/colaboradores/tests/test_troca_de_posto_avisa_o_vinculo.py:189`

**D1–D7**

- **D1 ✓** Serviço único delega ao carregador do dia, sem ler `ativa`. `app/colaboradores/services/aviso_posto.py:4`
- **D2 ✓** Os dois textos correspondem ao brief. `app/colaboradores/services/aviso_posto.py:10`
- **D3 ✓** Vínculo ausente, sem posto ou com posto igual retorna vazio. `app/colaboradores/services/aviso_posto.py:7`
- **D4 ✓** As quatro portas enviam o aviso após gravar. Fragmento HTMX usa `info`, `fetch` recebe HTML e `resposta_acao` mantém a confirmação. `app/colaboradores/views.py:396`, `app/colaboradores/views.py:637`, `app/colaboradores/views.py:693`, `app/colaboradores/views.py:716`, `app/colaboradores/views.py:1504`
- **D5 ✓** Uma `localdate()` por porta para o aviso, com leitura do vínculo fora do `atomic`. `app/colaboradores/tests/test_troca_de_posto_avisa_o_vinculo.py:164`
- **D6 ✓ estrutural.** A exceção propaga. Rodei 21 verificações estruturais com `unittest.TestCase` no lugar de `SimpleTestCase`. Execução com Django completo [nao verificado]. `app/colaboradores/views.py:382`, `app/core/tests/test_contract_excecoes_engolidas.py:112`
- **D7 ✓ no código e no anexo.** Os casos HTTP pedidos estão presentes, com relógio congelado e checagem do histórico. Reexecução local [nao verificado]. `app/colaboradores/tests/test_troca_de_posto_avisa_o_vinculo.py:26`, `app/colaboradores/tests/test_troca_de_posto_avisa_o_vinculo.py:64`, `x_red.txt:1`

**Censo e resposta**

- As quatro são as trocas explícitas encontradas. Admissão grava o posto inicial sem aviso. O lote rejeita esse campo, o importador Nexti da cópia grava telefone/e-mail e o admin é somente leitura. Não encontrei troca de posto na API. Sincronização externa por banco [nao verificado]. `app/colaboradores/views.py:346`, `app/colaboradores/views.py:684`, `app/colaboradores/views.py:709`, `app/colaboradores/views.py:1483`, `app/colaboradores/views.py:1274`, `app/colaboradores/services/colaborador.py:170`, `app/colaboradores/management/commands/importar_telefones_nexti.py:113`, `app/colaboradores/admin.py:48`, `app/api/views_core.py:998`, `app/ponto/views.py:62`
- O GET do drawer injeta o corpo sem aviso. GET nas duas portas redireciona para esse painel. Os POSTs por `fetch` reinjetam o corpo com um alerta escapado, que some ao recarregar. HTMX usa só o cabeçalho e `textContent`. O alerta fica antes do fragmento rolável. Leiaute no navegador [nao verificado]. O texto pode identificar posto de outro CNPJ do mesmo tenant, como no teste de transferência. Exposição indevida em produção [nao verificado]. `app/colaboradores/views.py:627`, `app/colaboradores/views.py:675`, `app/colaboradores/views.py:702`, `app/templates/colaboradores/postos.html:65`, `app/templates/colaboradores/postos.html:96`, `app/templates/colaboradores/partials/painel_posto.html:3`, `app/templates/core/_dialogo.html:37`, `app/colaboradores/tests/test_troca_de_posto_avisa_o_vinculo.py:153`
- `info` não registra recusa. `resposta_render` mantém 200 e o mesmo `outerHTML` da linha. `resposta_acao` mantém 204 em HTMX e 302 fora dele. As permissões e o histórico seguem iguais. O histórico de `vincular_posto` usa a data local e os outros três mantêm `date.today()`. São **2–3 consultas adicionais** por ação gravada, por leitura do código. `app/core/recusa_critica.py:34`, `app/core/respostas.py:159`, `app/core/respostas.py:173`, `app/templates/colaboradores/partials/painel_vinculo.html:112`, `app/colaboradores/views.py:354`, `app/colaboradores/views.py:687`, `app/colaboradores/views.py:712`, `app/colaboradores/views.py:1493`, `app/escala/alimentacao.py:301`

**FILA**

1. **Duplicação preexistente.** Fora de HTMX, a confirmação já aparecia no corpo e no toast. O aviso novo acompanha as duas cópias. `app/templates/base.html:334`, `app/templates/colaboradores/editar.html:17`, `app/templates/colaboradores/vincular.html:97`
2. **Sobrescrita concorrente preexistente.** Editar cadastro, desligar e reativar fazem `save()` inteiro. Podem devolver ao banco um posto lido antes de uma troca concorrente, sem aviso. `app/colaboradores/views.py:1432`, `app/colaboradores/services/desligamento.py:171`, `app/colaboradores/services/colaborador.py:152`, `app/colaboradores/services/colaborador.py:193`
3. **Lacuna dos testes novos.** Uma retirada que avisasse só em HTMX passaria, embora a tela use `fetch`. O RED da base é compatível com a ausência do aviso, do leitor e da exceção; o anexo lista as falhas sem todas as asserções. D1–D7 falham pelos motivos esperados, com falhas adicionais de lint em D1/D4. Reexecução [nao verificado]. `app/colaboradores/tests/test_troca_de_posto_avisa_o_vinculo.py:139`, `app/colaboradores/tests/test_troca_de_posto_avisa_o_vinculo.py:146`, `app/templates/colaboradores/postos.html:131`, `x_red.txt:2`, `x_red.txt:17`

## 13/12 19:34 · sessao 60446ab89f79 · RC1-1-AUSENCIA-SEM-COMPROVANTE · construtor · origem=Code

RESUMO: verde | proximo: Code rodar a suíte Django e colher a verificação do opus | onde: app/ponto/tests/test_rc1_1_ausencia_sem_comprovante.py:26

- **D1.** A frase condicionada do brief está no `help_text` do modelo e na mesma migration `0080`. `app/ponto/models.py:588` `app/ponto/migrations/0080_alter_tipoausencia_exige_documento.py:16`
- **D2.** Separei as verificações do literal para que cada uma falhe pelo próprio texto. O teste de fluxo preserva o recebimento sem anexo em `aguardando_documento`, a passagem para `aguardando_decisao` após anexar e os lançamentos administrativos aprovados, com prazo conforme a exigência do tipo. `app/ponto/tests/test_rc1_1_ausencia_sem_comprovante.py:26` `app/ponto/tests/test_rc1_1_ausencia_sem_comprovante.py:56` `app/ponto/tests/test_rc1_1_ausencia_sem_comprovante.py:64` `app/ponto/tests/test_rc1_1_ausencia_sem_comprovante.py:71`
- **D3.** O teste usa 25 e 26 de junho de 2026. Em férias avulsas sem agendamento de origem, com e sem anexo, exige `AusenciaInvalida` com código `ferias_derivada` e consulta se ficou alguma linha para o colaborador na data. `app/ponto/tests/test_rc1_1_ausencia_sem_comprovante.py:86` `app/ponto/services/ausencia.py:330`
- **D4.** O diff contém somente os três arquivos do brief. No código de produção, a alteração se limita ao `help_text`. `app/ponto/models.py:588` `app/ponto/migrations/0080_alter_tipoausencia_exige_documento.py:16` `app/ponto/tests/test_rc1_1_ausencia_sem_comprovante.py:19`

**RED sem banco.** Executei os quatro testes em memória, com dependências de Django e persistência simuladas. Com o teste da c3 sobre a base c2, os dois testes de texto falharam pela frase anterior, e férias passou pela guarda que já existia. Com a c3, os quatro passaram. Os nove patches abaixo passaram individualmente em `git apply --check` na raiz e produziram as falhas descritas, quando executados isoladamente em memória. `app/ponto/tests/test_rc1_1_ausencia_sem_comprovante.py:26` `app/ponto/tests/test_rc1_1_ausencia_sem_comprovante.py:30` `app/ponto/tests/test_rc1_1_ausencia_sem_comprovante.py:37` `app/ponto/tests/test_rc1_1_ausencia_sem_comprovante.py:86`

**1. Modelo.** Restaurar a frase da c2 falha na comparação do campo do modelo. `app/ponto/tests/test_rc1_1_ausencia_sem_comprovante.py:28`

```diff
--- a/app/ponto/models.py
+++ b/app/ponto/models.py
@@ -587,3 +587,3 @@
     exige_documento = models.BooleanField(default=False,
-        help_text='Um novo pedido enviado pelo próprio colaborador, válido nos demais requisitos, é registrado como “Aguardando documento do colaborador” se faltar o comprovante exigido nesse fluxo.')
+        help_text='Sem comprovante, o pedido do colaborador é recebido e fica aguardando o documento.')
     bloqueia_ponto = models.BooleanField(default=False,
```

**2. Migration.** Restaurar a frase da c2 falha na comparação da operação `AlterField`. `app/ponto/tests/test_rc1_1_ausencia_sem_comprovante.py:32`

```diff
--- a/app/ponto/migrations/0080_alter_tipoausencia_exige_documento.py
+++ b/app/ponto/migrations/0080_alter_tipoausencia_exige_documento.py
@@ -15,3 +15,3 @@
                 default=False,
-                help_text='Um novo pedido enviado pelo próprio colaborador, válido nos demais requisitos, é registrado como “Aguardando documento do colaborador” se faltar o comprovante exigido nesse fluxo.',
+                help_text='Sem comprovante, o pedido do colaborador é recebido e fica aguardando o documento.',
             ),
```

**3. Recebimento.** Reintroduzir a recusa por falta de documento dispara a falha «O pedido sem comprovante deveria ser recebido». `app/ponto/tests/test_rc1_1_ausencia_sem_comprovante.py:53`

```diff
--- a/app/ponto/services/ausencia.py
+++ b/app/ponto/services/ausencia.py
@@ -475,2 +475,4 @@
     _st_inicial, _precisa_prazo = estado_inicial(tipo, bool(documento))
+    if not status and _precisa_prazo:
+        raise AusenciaInvalida('Documento obrigatorio.')
     _prazo_doc = None
```

**4. Prazo do pedido.** Desligar o cálculo do prazo para o pedido em espera produz `None` onde o teste espera 30 de junho de 2026. `app/ponto/tests/test_rc1_1_ausencia_sem_comprovante.py:57`

```diff
--- a/app/ponto/services/ausencia.py
+++ b/app/ponto/services/ausencia.py
@@ -942,3 +942,3 @@
     if tipo in TIPOS_EXIGEM_DOC:
-        return 'aguardando_documento', True
+        return 'aguardando_documento', False
     return 'aguardando_decisao', False
```

**5. Anexo posterior.** Retirar a transição deixa o pedido em `aguardando_documento` após anexar. `app/ponto/tests/test_rc1_1_ausencia_sem_comprovante.py:65`

```diff
--- a/app/ponto/services/ausencia.py
+++ b/app/ponto/services/ausencia.py
@@ -1033,5 +1033,2 @@
             antes={'documento': _nome_antes}, depois={'documento': getattr(ausencia.documento, 'name', None)})
-    if ausencia.status == 'aguardando_documento':
-        mudar_estado(ausencia, 'aguardando_decisao', por=por,
-                     motivo='documento anexado', request=request)
     return ausencia
```

**6. Aprovação administrativa.** Usar sempre o estado inicial derruba a comparação com `aprovada` nos dois tipos. `app/ponto/tests/test_rc1_1_ausencia_sem_comprovante.py:82`

```diff
--- a/app/ponto/services/ausencia.py
+++ b/app/ponto/services/ausencia.py
@@ -485,3 +485,3 @@
         data_fim=data_fim, minutos=minutos, hora_extra_100=hora_extra_100,
-        descricao=descricao, status=(status or _st_inicial),
+        descricao=descricao, status=_st_inicial,
         prazo_documento=_prazo_doc, registrado_por=registrado_por,
```

**7. Prazo administrativo com exigência.** Suprimir o prazo em lançamentos aprovados produz `None` para o tipo que exige documento. `app/ponto/tests/test_rc1_1_ausencia_sem_comprovante.py:73` `app/ponto/tests/test_rc1_1_ausencia_sem_comprovante.py:83`

```diff
--- a/app/ponto/services/ausencia.py
+++ b/app/ponto/services/ausencia.py
@@ -476,3 +476,3 @@
     _prazo_doc = None
-    if _precisa_prazo:
+    if _precisa_prazo and status != 'aprovada':
         import datetime as _dt_a4
```

**8. Prazo administrativo sem exigência.** Impor prazo a todo lançamento aprovado produz 30 de junho de 2026 para o tipo que dispensa documento. `app/ponto/tests/test_rc1_1_ausencia_sem_comprovante.py:74` `app/ponto/tests/test_rc1_1_ausencia_sem_comprovante.py:83`

```diff
--- a/app/ponto/services/ausencia.py
+++ b/app/ponto/services/ausencia.py
@@ -476,3 +476,3 @@
     _prazo_doc = None
-    if _precisa_prazo:
+    if _precisa_prazo or status == 'aprovada':
         import datetime as _dt_a4
```

**9. Férias avulsas.** Retirar a guarda de origem faz os dois subcasos falharem na expectativa de `AusenciaInvalida`. `app/ponto/tests/test_rc1_1_ausencia_sem_comprovante.py:92`

```diff
--- a/app/ponto/services/ausencia.py
+++ b/app/ponto/services/ausencia.py
@@ -329,4 +329,2 @@
     # existe em ferias. Lancamento avulso de ferias pela tela/API/comando e recusado com o caminho da Gestao de Ferias.
-    if tipo == 'ferias' and agendamento_ferias is None:
-        raise AusenciaInvalida(mensagem_ferias_derivada(colaborador_id=colaborador.pk), codigo='ferias_derivada')
     if agendamento_ferias is not None and tipo != 'ferias':
```

**Dúvidas e pendências.** O Python disponível não importou `django.test`. Suíte Django, persistência real, SQL efetivo da `0080`, produção e certificação independente pelo Code e pelo opus seguem [nao verificado]. [nao verificado]

## 13/12 19:32 · sessao aac06acd0ea6 · COBPARC-FUROS-LEITOR-PARCIAL · leitura · origem=Code

RESUMO: achado | bloqueia 0 | proximo: rodar na sombra e conferir os totais 52/23/8 | onde: app/ponto/services/cartorio.py:801

```python
import sys

sys.dont_write_bytecode = True

import json
import logging
import re
import signal
from collections import defaultdict
from contextlib import redirect_stderr, redirect_stdout
from functools import lru_cache
from typing import NamedTuple
from unittest.mock import patch

from django.db import DatabaseError, connection, transaction

ITEM = "COBPARC-FUROS-LEITOR-PARCIAL"
NV = "[nao verificado]"
COMPETENCIAS = ((10, 2026), (11, 2026), (12, 2026))
PERIODOS = ("todos", "com_periodo_declarado", "sem_periodo_cadastro", "periodo_nao_verificado")
CASOS = (
    "universo", "omite_previsto", "omite_furo_nominal", "muda_causa",
    "muda_causa_e_omite_furo_nominal", "furo_sem_marco_nominal_na_grade",
)


class FalhaDeLeitura(BaseException):
    def __init__(self, tipo):
        self.tipo = tipo


class Descarte:
    def write(self, texto):
        return len(texto)

    def flush(self):
        pass


def somente_leitura(executar, sql, params, many, contexto):
    comando = re.match(r"^\s*(SELECT|WITH|SHOW|SAVEPOINT|RELEASE|ROLLBACK)\b", sql, re.I)
    if not comando or re.search(r";\s*\S", sql):
        raise FalhaDeLeitura("ComandoForaDaLeitura")
    if comando[1].upper() == "WITH" and re.search(r"\b(INSERT|UPDATE|DELETE|MERGE)\b", sql, re.I):
        raise FalhaDeLeitura("ComandoForaDaLeitura")
    if re.search(r"\bFOR\s+(?:NO\s+KEY\s+)?UPDATE\b|\bFOR\s+(?:KEY\s+)?SHARE\b", sql, re.I):
        raise FalhaDeLeitura("BloqueioDeLinha")
    try:
        return executar(sql, params, many, contexto)
    except DatabaseError as erro:
        raise FalhaDeLeitura(type(erro).__name__) from None


def prazo(_sinal, _frame):
    raise FalhaDeLeitura("PrazoTotalExcedido")


def falha_registrada(_logger, _operacao, erro, **_contexto):
    raise FalhaDeLeitura(type(erro).__name__) from None


@lru_cache(maxsize=1)
def usuario_sistema_lido():
    from django.contrib.auth.models import User

    try:
        return User.objects.only("pk").get(username="sistema")
    except User.DoesNotExist as erro:
        raise FalhaDeLeitura(type(erro).__name__) from None


def observar_emissao(funcao, disputa):
    ref = None

    def eventos(frame, evento, arg):
        nonlocal ref
        if evento == "exception" and isinstance(arg[1], Exception):
            raise FalhaDeLeitura(type(arg[1]).__name__) from None
        if evento == "return":
            ref = frame.f_locals.get("ref")
        return eventos

    def entrar(frame, evento, _arg):
        if evento == "call" and frame.f_code is funcao.__code__:
            return eventos
        return None

    anterior = sys.gettrace()
    try:
        sys.settrace(entrar)
        resposta = funcao(disputa)
    finally:
        sys.settrace(anterior)
    return resposta, ref


class DiaMedido(NamedTuple):
    colaborador: int
    dia: object
    periodo: str
    casos: frozenset
    batida_casada: bool
    pendente: bool
    dispensada: bool
    lampadas_lavradas: bool
    entregue: bool


def preparar():
    from chamados.services.vigia_fio import _em_operacao
    from colaboradores.queries import empresas_visiveis
    from folha.export import competencia_entregue
    from folha.models import ExportacaoDominio, anotar_vigencia, so_vigentes
    from ponto.janelas import janela_fechamento

    empresas = {empresa.pk: empresa for empresa in _em_operacao(empresas_visiveis())}
    janelas = {
        (eid, mes, ano): janela_fechamento(mes, ano, empresa)
        for eid, empresa in empresas.items()
        for mes, ano in COMPETENCIAS
    }
    registros = ExportacaoDominio.objects.filter(
        empresa_id__in=empresas, mes__in=(10, 11, 12), ano=2026,
    ).only("empresa_id", "mes", "ano", "gerado_em", "invalidada_em")
    vigentes = defaultdict(list)
    for registro in so_vigentes(anotar_vigencia(list(registros))):
        vigentes[registro.empresa_id, registro.mes, registro.ano].append(registro)
    entregas = {
        chave: competencia_entregue(*chave, exportacoes=vigentes[chave])
        for chave in janelas
    }
    return empresas, janelas, entregas


def chave_do_dia(colab, dia, empresas, janelas):
    from ponto.janelas import janela_atual

    if dia is None or colab.empresa_id not in empresas:
        return None
    _, fim = janela_atual(dia, empresas[colab.empresa_id])
    chave = (colab.empresa_id, fim.month, fim.year)
    return chave if chave in janelas else None


def medir_causa(empresas, janelas, entregas):
    from chamados.juizes import ausencia_parcial_cobra_o_resto
    from colaboradores.models import Colaborador
    from escala.models import CelulaDia
    from escala.services.leitor_celula import _n_dispensadas, grade_da_celula
    from folha.causas import classificar_causa
    from ponto.services.cartorio import parcial_so_lista
    from ponto.services.fechamento import vinculo_de_referencia
    from ponto.services.lastro import marcos_pendentes
    from ponto.supra_juiz import _celulas_com_hora
    from ponto.turnos import CargaDaJanela, dia_do_turno_da_celula
    from relatorios.furos import contagem_de_marcos, marcos_apagados

    medidas = defaultdict(dict)
    parciais_com_furo = defaultdict(set)
    for (eid, _mes, _ano), (ini, fim) in janelas.items():
        ids = CelulaDia.objects.filter(
            colaborador__empresa_id=eid, data__range=(ini, fim),
            ata__cobertura_parcial=True,
        ).order_by().values("colaborador_id")
        colabs = list(Colaborador.objects.filter(pk__in=ids).select_related("empresa"))
        carga = CargaDaJanela(colabs, ini, fim)
        for colab in colabs:
            cels = carga.celulas_de(colab.pk, ini, fim)
            escalas = carga.vinculos_de(colab.pk)
            grade = grade_da_celula(
                colab, ini, fim, celulas={d: c for (_, d), c in cels.items()},
                escalas=escalas,
            )
            if grade["isento_ponto"]:
                continue
            vinculo = vinculo_de_referencia(colab.pk, ini, fim, escalas, cels)
            regua = {"classe": getattr(vinculo, "regua_classe", "") or ""}
            atual = classificar_causa(grade, regua=regua)
            for i, linha in enumerate(grade["dias"]):
                if not ausencia_parcial_cobra_o_resto(linha):
                    continue
                dia = dia_do_turno_da_celula(linha["data"])
                _, furados = contagem_de_marcos(linha)
                if furados:
                    parciais_com_furo[colab.pk].add(dia)
                chave = chave_do_dia(colab, dia, empresas, janelas)
                if chave is None:
                    continue

                dias = list(grade["dias"])
                dias[i] = dict(linha, tipo_dia="trabalho")
                contraste = classificar_causa(dict(grade, dias=dias), regua=regua)
                nominal = bool(marcos_apagados(linha["celulas"], linha["marcos"]))
                omite_furo = nominal and contraste["dias_furo"] > atual["dias_furo"]
                muda = contraste["causa"] != atual["causa"]
                indicadores = {
                    "universo": True,
                    "omite_previsto": contraste["dias_previstos"] > atual["dias_previstos"],
                    "omite_furo_nominal": omite_furo,
                    "muda_causa": muda,
                    "muda_causa_e_omite_furo_nominal": muda and omite_furo,
                    "furo_sem_marco_nominal_na_grade": furados and not nominal,
                }

                celula = cels[colab.pk, linha["data"]]
                ata = celula.ata
                # Sem julgamento anterior, o juiz isola a ida incondicional à lista.
                if parcial_so_lista(colab.pk, dia, ata, julgada_em=None):
                    periodo = "sem_periodo_cadastro"
                elif ata.get("periodo_parcial") in ("dentro", "fora", "nao_sei"):
                    periodo = "com_periodo_declarado"
                else:
                    periodo = "periodo_nao_verificado"

                medidas[chave][colab.pk, dia] = DiaMedido(
                    colaborador=colab.pk,
                    dia=dia,
                    periodo=periodo,
                    casos=frozenset(caso for caso, sim in indicadores.items() if sim),
                    batida_casada=bool(_celulas_com_hora(linha["celulas"])),
                    pendente=bool(marcos_pendentes(celula)),
                    dispensada=bool(_n_dispensadas(ata)),
                    lampadas_lavradas=bool(ata.get("lampadas")),
                    entregue=entregas[chave],
                )
    return medidas, parciais_com_furo


def medir_emissao(empresas, janelas, parciais_com_furo):
    from chamados.catalogo.query import texto_pergunta_com_data
    from chamados.models import DisputaSupervisao
    from chamados.services.disputa_emissao import MOTIVOS_DATADOS_SET, _data_furo_da_grade

    medidas = defaultdict(set)
    disputas = DisputaSupervisao.objects.filter(
        colaborador_id__in=parciais_com_furo,
    ).select_related("colaborador__empresa", "chamado")
    for disputa in disputas.iterator(chunk_size=500):
        motivos = [
            motivo for motivo in set(disputa.motivos or ()) & MOTIVOS_DATADOS_SET
            if texto_pergunta_com_data(motivo, disputa.contexto) is None
        ]
        if not motivos:
            continue
        resposta, dia = observar_emissao(_data_furo_da_grade, disputa)
        if dia not in parciais_com_furo[disputa.colaborador_id]:
            continue
        chave = chave_do_dia(disputa.colaborador, dia, empresas, janelas)
        if chave is None:
            continue
        caso = "leitor_sem_data" if resposta is None else "leitor_devolve_dia"
        for motivo in motivos:
            unidade = (disputa.pk, motivo, disputa.colaborador_id, dia)
            medidas[chave, "universo"].add(unidade)
            medidas[chave, caso].add(unidade)
    return medidas


def resumo_dias(linhas):
    uniao = {(linha.colaborador, linha.dia): linha for linha in linhas}
    dias = uniao.values()
    return {
        "dias": len(dias),
        "colaboradores_distintos": len({linha.colaborador for linha in dias}),
        "dias_com_batida_casada": sum(linha.batida_casada for linha in dias),
        "dias_com_ponta_pendente": sum(linha.pendente for linha in dias),
        "dias_com_ponta_dispensada": sum(linha.dispensada for linha in dias),
        "dias_com_ponta_pendente_ou_dispensada": sum(
            linha.pendente or linha.dispensada for linha in dias
        ),
        "dias_em_competencia_entregue": sum(linha.entregue for linha in dias),
        "dias_sem_lampadas_lavradas": sum(not linha.lampadas_lavradas for linha in dias),
    }


def publicar(eid, competencia, recorte, resultado):
    mes_ano = None if competencia is None else f"{competencia[0]:02d}/{competencia[1]}"
    print(json.dumps({
        "item": ITEM, "empresa_id": eid, "competencia": mes_ano,
        "recorte": recorte, "resultado": resultado,
    }), flush=True)


def publicar_causa(janelas, medidas):
    escopos = defaultdict(list)
    for eid, mes, ano in sorted(janelas):
        comp = (mes, ano)
        for escopo in ((eid, comp), (eid, None), (None, comp), (None, None)):
            escopos[escopo].extend(medidas[eid, mes, ano].values())
    escopos.setdefault((None, None), [])
    for (eid, comp), linhas in escopos.items():
        resultado = {}
        for periodo in PERIODOS:
            grupo = [linha for linha in linhas if periodo == "todos" or linha.periodo == periodo]
            resultado[periodo] = {
                caso: resumo_dias(linha for linha in grupo if caso in linha.casos)
                for caso in CASOS
            }
        publicar(eid, comp, "causa", resultado)


def publicar_emissao(janelas, entregas, medidas):
    for chave in sorted(janelas):
        eid, mes, ano = chave
        resultado = {}
        for caso in ("universo", "leitor_sem_data", "leitor_devolve_dia"):
            unidades = medidas[chave, caso]
            dias = {(cid, dia) for _, _, cid, dia in unidades}
            resultado[caso] = {
                "unidades": len({(did, motivo) for did, motivo, _, _ in unidades}),
                "dias": len(dias),
                "colaboradores_distintos": len({cid for cid, _ in dias}),
                "dias_em_competencia_entregue": len(dias) if entregas[chave] else 0,
            }
        publicar(eid, (mes, ano), "emissao_sem_data", resultado)


def rodar():
    etapa = "protecao"
    nivel = logging.root.manager.disable
    descarte = Descarte()
    alarme_anterior = signal.getsignal(signal.SIGALRM)
    try:
        signal.signal(signal.SIGALRM, prazo)
        signal.alarm(300)
        logging.disable(logging.CRITICAL)
        with redirect_stdout(descarte), redirect_stderr(descarte):
            if connection.vendor != "postgresql" or connection.in_atomic_block:
                raise FalhaDeLeitura("SessaoPostgreSQLJaEmTransacaoOuIncompativel")
            if not connection.get_autocommit():
                raise FalhaDeLeitura("SessaoSemAutocommit")
            with transaction.atomic():
                with connection.cursor() as cursor:
                    cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")
                    cursor.execute("SET LOCAL statement_timeout = '150s'")
                    cursor.execute("SELECT current_database(), current_user")
                    if tuple(cursor.fetchone()) != ("sombra", "leitor"):
                        raise FalhaDeLeitura("SessaoForaDaSombraComoLeitor")
                with connection.execute_wrapper(somente_leitura):
                    with patch("core.utils.get_user_sistema", usuario_sistema_lido), patch(
                        "core.observ.registrar_engolido", falha_registrada,
                    ):
                        etapa = "universo_e_entregas"
                        empresas, janelas, entregas = preparar()
                        etapa = "causa"
                        dias, parciais_com_furo = medir_causa(empresas, janelas, entregas)
                        etapa = "emissao_sem_data"
                        emissoes = medir_emissao(empresas, janelas, parciais_com_furo)
                etapa = "rollback"
                transaction.set_rollback(True)
        etapa = "publicacao_causa"
        publicar_causa(janelas, dias)
        etapa = "publicacao_emissao_sem_data"
        publicar_emissao(janelas, entregas, emissoes)
    except BaseException as erro:
        tipo = erro.tipo if isinstance(erro, FalhaDeLeitura) else type(erro).__name__
        print(json.dumps({"item": ITEM, "recorte": etapa, "universo": NV, "erro": tipo}), flush=True)
        return
    finally:
        signal.alarm(0)
        signal.signal(signal.SIGALRM, alarme_anterior)
        usuario_sistema_lido.cache_clear()
        logging.disable(nivel)
    print("SONDA_COMPLETA", flush=True)


rodar()
```

**Notas**

- **A ata já publica o sinal por dia.** A grade chama `batida_dentro_da_parcial`, que delega a leitura dos limites a `periodo_da_parcial_no_dia`. `ata_do_dia` grava `cobertura_parcial` e `periodo_parcial`, e `grade_da_celula` repassa os campos. O teste da cópia cobre a correção posterior do cadastro com a ata ainda em `sem_periodo`. Para o construtor, a fonte é a ata do dia julgado. `app/escala/utils.py:1352–1359` · `app/ponto/turnos.py:2713–2771` · `app/ponto/services/cartorio.py:798–806` · `app/escala/services/leitor_celula.py:558–579` · `app/escala/tests/test_cobparc7_leitor_transporta_a_lampada.py:27–38`
- **O corte de CADASTRO usa `parcial_so_lista` com `julgada_em=None`.** Esse argumento isola o ramo incondicional de `sem_periodo`. Os carimbos `dentro`, `fora` e `nao_sei` comprovam que havia período declarado. `nao_sei` descreve a incerteza sobre a batida. A sonda registra carimbo ausente ou desconhecido em `periodo_nao_verificado`, pois a resposta operacional do emissor, nesses casos, segue o ramo de período declarado sem comprovar o cadastro histórico. `app/docs/CORTES.md:478` · `app/ponto/services/cartorio.py:424–455` · `app/ponto/turnos.py:2713–2740`
- **O cruzamento usa o contraste anterior, um dia por vez.** A sonda chama `classificar_causa` sobre a grade original e sobre a cópia com apenas aquele dia rotulado `trabalho`, usando a mesma régua de referência. No recorte `causa`, `empresa_id: null` agrega a frota e `competencia: null` agrega as três competências. Os distintos usam a união das chaves internas. A batida casada é do mesmo dia **do turno**. Pendência e dispensa aparecem separadas e em união. A entrega segue `competencia_entregue` e a vigência do TXT. `app/folha/causas.py:27–72` · `app/ponto/services/fechamento.py:133–150` · `app/relatorios/furos.py:39–59` · `app/ponto/turnos.py:3108–3112` · `app/ponto/supra_juiz.py:104–123` · `app/ponto/services/lastro.py:150–162` · `app/escala/services/leitor_celula.py:119–124` · `app/folha/export.py:668–706`
- O raspado registra **52 previstos omitidos, 23 furos nominais omitidos e 8 dias com troca de causa**. Registra **zero dias em competência exportada** nesses grupos naquela rodada. A divisão por período, o cruzamento dos 8 com os 23, os distintos por união e as contagens de batida, pendência e dispensa seguem **[nao verificado]**. `x_medida.txt:17–39`
- O caminho de ensaio é `SONDA_ARVORE=<copia>/app bin/sonda_leitura.sh --sombra <arquivo-da-sonda.py>`. Acrescentei a conferência de banco e papel da sessão e um alarme de 300 segundos ao limite de 150 segundos por consulta. Conferi em memória a sintaxe, a união, os cruzamentos, a recusa de SQL e a captura de `ref` com dados sintéticos. A execução integrada na sombra segue **[nao verificado]**. `bin/sonda_leitura.sh:4–5,42–45,94,225–240`

## 13/12 19:29 · sessao f3d6fb1ca208 · RC1-1-AUSENCIA-SEM-COMPROVANTE · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: corrigir a frase e verificar a nova volta | onde: app/ponto/models.py:588

### 1. O pedido original

O corte manda corrigir o texto do campo para explicar que a falta do comprovante, por si só, leva o pedido recebido a `aguardando_documento`, com RED e selo próprios. **O texto do campo já estava no pedido.** A frase literal do c2 e a migration `0080` são escolhas da implementação. O corte aponta a linha 584, e o campo está na 588 da cópia. `x_registros.txt:1` `app/docs/CORTES.md:534` `app/docs/BACKLOG.md:768` `app/ponto/models.py:588` `x_diff.txt:22` `x_diff.txt:35`

### 2. O que bloqueia e o que vai para a fila

**O c2 bloqueia pelo texto entregue.** O 7b bloqueia uma regressão criada pela volta e uma entrega obrigatória incorreta. A guarda de férias é anterior à obra. A candidata introduz a promessa de que o pedido do colaborador será recebido e ficará aguardando, mas PWA e API oferecem Férias e encaminham o pedido avulso ao escritor, que o recusa por falta de agendamento de origem, com ou sem comprovante. O bloqueio é corrigir essa promessa no campo. `CLAUDE.md:162` `app/docs/CORTES.md:534` `x_diff.txt:35` `app/ponto/views.py:2766` `app/ponto/views.py:2791` `app/api/views.py:1777` `app/api/views.py:1842` `app/ponto/services/ausencia.py:328`

**A frase antiga erra em mais caminhos na cópia.** “Recusa o lancamento sem comprovante anexado” prevê recusa para atestado, afastamento INSS e licenças com exigência ativa, embora pedidos novos válidos do colaborador entrem em espera no PWA e na API. Também prevê recusa onde o painel administrativo, inclusive no INSS, grava `aprovada` sem arquivo e onde férias agendadas nascem `aprovada`. Em férias avulsas, acerta o resultado e erra a causa. O c2 acerta o caso comum e restringe a frase ao pedido do colaborador, mas ainda promete demais em férias avulsas e em pedidos de tipos que dispensam comprovante, que nascem em `aguardando_decisao`. A comparação usa o literal antigo da cópia. A main viva fica [nao verificado]. `app/ponto/models.py:588` `app/ponto/migrations/0052_seed_tipoausencia.py:14` `app/ponto/migrations/0052_seed_tipoausencia.py:17` `app/ponto/migrations/0052_seed_tipoausencia.py:19` `app/ponto/services/ausencia.py:330` `app/ponto/services/ausencia.py:938` `app/ponto/services/ausencia.py:1389` `app/ponto/views.py:2631` `x_diff.txt:35`

**Fila pelo 7b.** O “obrigatório” do PWA com envio vazio permitido, a mensagem genérica da aprovação em lote e a instrução de atestado por horas que também abrange o lançamento administrativo são achados preexistentes fora da correção do campo. `CLAUDE.md:168` `.claude/skills/paradas-e-avais/SKILL.md:12` `app/templates/ponto/submeter_ausencia.html:50` `app/templates/ponto/submeter_ausencia.html:83` `app/ponto/services/ausencia.py:774` `app/ponto/views.py:2472` `mensageria/nucleo/cards/procedimento_atestado_por_horas.md:19`

### 3. Quem vê o texto

- **Literal do `help_text`.** Nenhuma tela leitora encontrada na cópia. Em **Tipos de ausência**, superusuários e usuários com `editar_ausencias` veem “exige” ou um traço na lista e “Exige documento comprobatorio” no painel lateral. Ambos leem o booleano. O Django Admin de Ponto registra `Ausencia`, e o cadastro de `TipoAusencia` usa os templates próprios. `app/ponto/views_tipos_ausencia.py:19` `app/ponto/views_tipos_ausencia.py:37` `app/ponto/views_tipos_ausencia.py:48` `app/templates/ponto/tipos_ausencia.html:43` `app/templates/ponto/partials/painel_tipo_ausencia.html:36` `app/ponto/admin.py:37`
- **Booleano e mensagens.** O catálogo lê a flag. Usuários com acesso a **Atestados Lote** veem a contagem de tipos que exigem documento e estão sem ele, e o CSV leva `sim` ou `nao`. O colaborador vê instruções próprias em **Solicitar Ausência** no PWA e recebe uma mensagem com prazo quando o pedido entra em espera. A API retorna opções e estados, sem o literal. A tela do app nativo fica [nao verificado]. `app/ponto/catalogo/ausencias.py:249` `app/relatorios/views.py:347` `app/templates/relatorios/atestados_lote.html:53` `app/ponto/services/atestados_lote.py:119` `app/ponto/services/atestados_lote.py:130` `app/templates/ponto/submeter_ausencia.html:9` `app/ponto/views.py:2785` `app/api/views.py:1832` `app/api/views.py:1842`

### 4. Decisão — continuar

> Um novo pedido enviado pelo próprio colaborador, válido nos demais requisitos, é registrado como “Aguardando documento do colaborador” se faltar o comprovante exigido nesse fluxo.

A frase descreve o nascimento do pedido e usa o rótulo do estado no modelo. Conferência por leitura do código. `app/ponto/models.py:705` `app/ponto/services/ausencia.py:473` `app/ponto/services/ausencia.py:926`

| Caso | Resultado da conferência |
|---|---|
| Férias | O avulso falha na validação de origem. O agendado é materializado como `aprovada`, e férias estão fora da cobrança de documento ao colaborador. `app/ponto/services/ausencia.py:330` `app/ponto/services/ausencia.py:894` `app/ponto/services/ausencia.py:1389` |
| Atestado | Com a exigência ativa, o pedido novo válido sem anexo entra em `aguardando_documento`. O anexo posterior o move para `aguardando_decisao`. `app/ponto/migrations/0052_seed_tipoausencia.py:17` `app/ponto/services/ausencia.py:942` `app/ponto/services/ausencia.py:1034` |
| Afastamento INSS | O pedido válido do colaborador segue o juiz comum quando a exigência está ativa. O lançamento administrativo passa `aprovada` explicitamente. `app/ponto/migrations/0052_seed_tipoausencia.py:15` `app/ponto/services/ausencia.py:942` `app/ponto/views.py:2622` `app/ponto/views.py:2636` |
| Licença | Paternidade, luto e maternidade têm exigência no seed. Com a flag ativa, ficam em espera sem anexo. Se a flag for desligada, o pedido entra em `aguardando_decisao`. `app/ponto/migrations/0052_seed_tipoausencia.py:19` `app/ponto/catalogo/ausencias.py:250` `app/ponto/services/ausencia.py:942` |
| Lançamento administrativo | O painel grava `aprovada`. O escritor calcula o prazo separadamente, de modo que pode haver prazo mesmo na ausência já aprovada. `app/ponto/views.py:2631` `app/ponto/services/ausencia.py:475` `app/ponto/services/ausencia.py:486` |
| App | PWA e API delegam o estado do pedido novo ao escritor comum. O reenvio pela API pode devolver `ja_recebido`. A operação de anexar a um registro existente exige arquivo. `app/ponto/views.py:2766` `app/api/views.py:1777` `app/api/views.py:1811` `app/api/views.py:3093` |

**Próximo ato do Code.** Conferir as referências e registrar no RELATO `DECIDIDO PELA LEI 7b: continuar com a frase condicionada | contestavel`. Em seguida, despachar em cópia a correção do literal no modelo e na mesma `0080`, com o selo conferindo os dois textos, o recebimento, a guarda de férias na porta e a aprovação administrativa. Colher RED, mutantes e verificação independente antes do pouso. O corte já dá o escopo dessa volta. `CLAUDE.md:171` `CLAUDE.md:204` `CLAUDE.md:212` `.claude/skills/raias-e-pouso/SKILL.md:36` `app/docs/CORTES.md:534` `app/docs/LEIS.md:149` `x_diff.txt:1`

Execução da suíte, RED independente, SQL efetivo da migration, cadastro ativo, acessos e comportamento em produção [nao verificado]. [nao verificado]

## 13/12 19:26 · sessao d41aba62c297 · RC1-1-AUSENCIA-SEM-COMPROVANTE · verificador · origem=Code

RESUMO: bloqueia 1 | fila 3 | proximo: limitar a promessa aos pedidos que aceitam envio sem comprovante | onde: app/ponto/models.py:588

**BLOQUEIA**

1. **A obra criou a promessa, a recusa já existia.** Férias vêm com `exige_documento=True` no seed e aparecem nas opções do PWA e da API. O pedido avulso recebe `ferias_derivada` por faltar o agendamento de origem. Confirmei a guarda em memória com e sem arquivo. `app/ponto/migrations/0052_seed_tipoausencia.py:23` `app/ponto/views.py:2791` `app/api/views.py:1842` `app/ponto/services/ausencia.py:330`

**Brief**

- **D1 — Cumprida no literal.** Modelo e mesma `0080` têm a frase pedida. `app/ponto/models.py:588` `app/ponto/migrations/0080_alter_tipoausencia_exige_documento.py:16`
- **D2 — Cumprida pela ressalva.** Com datas fixas, o teste cobre recebimento, anexo e aprovação administrativa. A aprovação sem anexo tem prazo se o tipo exige documento e `None` se dispensa. `app/ponto/tests/test_rc1_1_ausencia_sem_comprovante.py:27` `app/ponto/tests/test_rc1_1_ausencia_sem_comprovante.py:55` `app/ponto/services/ausencia.py:477`
- **D3 — Cumprida no diff fornecido.** Só mudam os três arquivos previstos, sem alteração de fluxo. `x_diff_obra.txt:1`

**Migration.** A `0080` depende da `0079_alter_batida_origem_s84` e é a única folha de `ponto` na cópia. O `AlterField` muda apenas `help_text` no estado do Django. O efeito esperado no banco é o registro em `django_migrations`, sem DDL nem alteração dos dados de ausências. SQL efetivo e colisão na main viva [nao verificado]. `app/ponto/migrations/0080_alter_tipoausencia_exige_documento.py:6` `app/ponto/migrations/0051_tipoausencia.py:20`

**Portas.** PWA e API recebem pedido novo sem anexo em `aguardando_documento` quando o tipo exige e a origem é válida. API e painel exigem arquivo na operação de anexar. Painel, INSS administrativo e férias agendadas gravam `aprovada`. O cron de abandono lança falta pelo escritor comum, e o de documentos encaminha vencidos ao DP. App nativo [nao verificado]. `app/ponto/views.py:2766` `app/api/views.py:1777` `app/ponto/services/ausencia.py:938` `app/api/views.py:3093` `app/ponto/views.py:2236` `app/ponto/views.py:2636` `app/ponto/views.py:2648` `app/ponto/services/ausencia.py:1391` `app/ponto/management/commands/marcar_abandono_provisorio.py:76` `app/ponto/services/ausencia.py:1177`

**FILA**

1. **Preexistente.** O PWA pede anexo e mostra “obrigatório” por tipo pago, com envio vazio permitido. Cadastro e lista têm rótulos próprios. A ajuda generaliza a espera para o lançamento administrativo. `app/templates/ponto/submeter_ausencia.html:9` `app/templates/ponto/submeter_ausencia.html:50` `app/templates/ponto/submeter_ausencia.html:83` `app/templates/ponto/partials/painel_tipo_ausencia.html:36` `app/templates/ponto/tipos_ausencia.html:43` `mensageria/nucleo/cards/procedimento_atestado_por_horas.md:23`
2. **Preexistente.** Atestados Lote consulta e exporta. Aprovação em lote pode barrar um pedido já recebido sem anexo e atribuir o bloqueio a “anexo com tipo que desconta”. `app/relatorios/views.py:385` `app/ponto/services/ausencia.py:774` `app/ponto/views.py:2455` `app/ponto/views.py:2472`
3. **Preexistente.** O literal antigo fica na `0051`. O ticket registra a recusa histórica, e o selo ainda a descreve no presente, embora teste o recebimento. `app/ponto/migrations/0051_tipoausencia.py:20` `app/docs/TICKETS.md:1039` `app/ponto/tests/test_a4_estados_com_porta.py:27` `app/ponto/tests/test_a4_estados_com_porta.py:112`

**RED.** O anexo simulado mostra as oito falhas esperadas, em ordem: frase do modelo, frase da migration, recusa, prazo do pedido, transição após anexo, aprovação explícita, prazo da aprovação com exigência e prazo indevido sem exigência. Os oito patches passaram em `git apply --check`. A entrega relata o RED da base c1 pela frase antiga. `volta rc=0` sozinho não demonstra essa falha. RED independente na base, suíte Django e produção [nao verificado]. `x_red.txt:1` `x_red.txt:3` `x_red.txt:10` `x_entrega.md:7` [nao verificado]

## 13/12 19:25 · sessao 0b4dc75c5fb2 · COBPARC-FUROS-LEITOR-PARCIAL · leitura · origem=Code

RESUMO: achado | bloqueia 1 | proximo: decidir se dias_furo inclui lampada apagada de parcial sem periodo | onde: app/docs/CORTES.md:478

## 1. Zero realizado com ponta pendente ou dispensada

**A lei decide a contagem. A palavra mensal é decisão técnica.** A L-024 diz que “a grade é fonte única de previsto”. A L-061 manda “ler a lâmpada”, e a L-073 exige comparar o instante ou ter fato encerrado. Assim, uma parcial com previsão lavrada entra em `dias_previstos`. A ponta pendente (`acesa=None`) e a dispensada (acesa, sem batida e com carimbo) somam zero em `dias_furo`. Essas leis definem fonte, previsão e vencimento. A L-102 define “Sem turno pareado” nos leitores do dia. A L-103 define o zero declarado no fechamento. Nenhuma delas escolhe a palavra do diagnóstico mensal. `app/docs/LEIS.md:75,97,102,130–131` · `app/ponto/services/cartorio.py:623–627,970–983` · `app/escala/services/leitor_celula.py:173–203`

**Saída técnica: `indeterminado`.** Exemplo, uma única parcial com entrada dispensada, saída pendente, previsto positivo, zero minuto realizado e sem veredito da régua ou órfã. A saída é **1 previsto / 0 furos**, com a evidência “1 dia previsto, zero minuto realizado. Entrada dispensada, saída pendente.” A lista mostra **a apurar**. Para item cujo motivo já seja `furo_espelho`, o Retrato mostra **Sem causa**. O ramo atual escreveria “células ok” e daria a pílula **Não bate**. Ao vencer a saída ainda apagada, a mesma janela passa a **1/1**. `app/folha/causas.py:58–90` · `app/templates/ponto/_fech_linha.html:29–32` · `app/folha/retrato_folha.py:241–244,283–291,416–427` · `app/ponto/services/cartorio.py:945–955,970–983`

## 2. Furo com batida casada no mesmo dia

**DECIDIDO PELA LEI L-039 e L-088:** o marco apagado é “em aberto”. Falta é decidida e exige dia previsto sem trabalho e sem justificativa. O corte **FALTA-UM-SIGNIFICADO** manda exibir separadamente o furo em aberto no cartão. O corte **RESPOSTA-LEI-A-TELA-2411-0050** admite `FURO_PARCIAL` com batida em casos do dia encerrado. A L-033 trata da retenção quando só falta intervalo. Esses textos decidem o significado do furo, o que o dia pode acusar e, no último caso, o que pode reter. A palavra mensal e sua pílula ficam como decisão técnica. **SEM-SELO-CAUSA-ESPELHO-09** e **RESPOSTAS-TOPO-2710-1720** fixam a régua do vínculo de referência e delimitam aquele pouso de causa/hash. O `BACKLOG` registra a divergência do leitor na fila 1, sem prescrever a palavra. `app/docs/LEIS.md:83,89,122` · `app/docs/CORTES.md:338,468,471,658` · `app/docs/BACKLOG.md:929`

**Saída técnica: `indeterminado` quando a causa depender da inferência que a batida desmente.** Exemplo, uma parcial com uma batida casada e outra ponta vencida e apagada, sem órfã nem veredito de escala. A saída é **1/1**, com a evidência “1 de 1 dia previsto com marco apagado. Há batida casada no mesmo dia.” Se houver também órfã na folga, a evidência pode registrar esse fato. A conta continua **1/1** e a troca de dias segue sem prova. Leia a hora casada da ata e preserve a precedência da régua. Se a classe for `FASE_INVERTIDA`, saem **1/1**, `escala_fase_deslocada` e a evidência da régua ou a própria classe. A fase não declarada também continua disponível quando `sem_ancora` vier lavrado e o ramo for alcançado. `app/ponto/supra_juiz.py:104–123` · `app/escala/services/leitor_celula.py:173–203,546–553` · `app/folha/causas.py:13–20,58–72,92–108`

## 3. Parcial sem período em mês com outros furos

**DECIDIDO PELO CORTE COBERTURA-PARCIAL-PERIODO e pelas L-006 e L-099:** “parcial sem período” é **CADASTRO**, vai à lista do admin e fica sem chamado. O teste da cópia mostra duas lâmpadas apagadas, nenhuma dispensa e `PARCIAL_SEM_PERIODO` como resultado do dia. A L-089 limita o efeito da ausência a dia previsto. **COBERTURA-ABONO-DO-PERIODO** separa ausência de justificativa e fixa o dia de início na virada. **PARCIAL-BORDA-V2-2511** fixa a borda da dispensa. **JUSTIFICATIVA-B-NAO-FECHA** exclui casos de CADASTRO da contagem específica de dias que virariam falta inteira no DIFF. Cada um desses textos tem um objeto definido. O contrato de `dias_furo` quando a janela mistura CADASTRO e BATIDA segue **[nao verificado]**. É a única decisão de negócio pendente. `app/docs/LEIS.md:64,123–124` · `app/docs/CORTES.md:478,489,512,664` · `app/ponto/services/cartorio.py:424–455` · `app/ponto/tests/test_cobparc_marco_no_periodo.py:196–204`

## Entrega menor

**Dá para recuperar os 23 como evidência factual.** O próprio classificador pode devolver um subtotal explícito de **dias de parcial carimbada com marco nominal apagado na ata**, junto do diagnóstico existente. Isso cobre **23/23** dias no recorte medido (`8 + 10 + 2 + 2 + 1`), entre **52** dias previstos omitidos. A sonda isolada registrou **8** dias com troca de palavra. O cruzamento desses 8 com os 23 e a parcela dos 23 com `sem_periodo` estão **[nao verificado]**. O subtotal mantém `causa`, a evidência atual, `dias_previstos` e `dias_furo` do diagnóstico intactos. Mantém também o tipo do Retrato, a prontidão, o ranking e a retenção, que têm suas próprias entradas. Para mostrar o subtotal na lista mesmo quando a palavra antiga é `sem_furo`, a célula da lista precisaria exibi-lo explicitamente. Hoje ela mostra um traço nesse caso. `x_medida.txt:17–39` · `app/folha/causas.py:23–46,74–90` · `app/templates/ponto/_fech_linha.html:29–32` · `app/folha/retrato_folha.py:1171–1174` · `app/folha/export.py:1093–1098,1176–1183` · `app/escala/services/furos_diarios.py:176–179`

**Trocar só os dois contadores oficiais pode deixar palavra e contagem em contradição.** Uma janela antes `sem_furo` pode passar a `dias_furo > 0` e ainda carregar “nenhuma célula missing”. O subtotal factual, com o universo explícito, evita atribuir os 23 à causa antiga, mas deixa aberta a correção do diagnóstico mensal. Uma fatia mensal restrita a parciais com período declarado já pode usar as saídas técnicas acima. Quantos dos 23 ela cobre está **[nao verificado]**. `app/folha/causas.py:39–46,74–108` · `app/escala/services/leitor_celula.py:558–565` · `x_medida.txt:17–39`

## Sobreposição com JUSTIFICATIVA-PAGA-O-PERIODO

**Sim, no ramo de `realizado_zero`.** A c12 foi registrada como entregue e commitada na raia `a73c61dd4`, com `sem ata → indeterminado` em `classificar_causa`. A cópia lida ainda tem o ramo de zero sem essa guarda por dia. A obra reabriu como lateral pelo **CORTE-LU2-06-PAGA**. A entrada de **11/12 16:49** no `BACKLOG` pede **MEDIR** colaboradores, dias e deltas de abono, faltas e DSR. O encaixe é técnico: ambos os casos precisam impedir uma conclusão indevida no ramo de zero, um por falta de ata e o outro pelos estados que a ata efetivamente lavrou. Pouso da c12, estado atual da raia, identidade Git da cópia e execução dos REDs desta leitura estão **[nao verificado]**. `app/docs/RELATO-ARQUIVO.md:45894` · `app/docs/CORTES.md:589` · `app/docs/BACKLOG.md:2527` · `app/folha/causas.py:74–90`

## O que o construtor recebe como decidido

- **Fonte e contagem.** **A, aplicar:** ler o carimbo existente e contar uma vez cada dia com `missing` lavrado, preservando isenção, `_preve` diário e régua. Custo: exercitar integral, pendência, dispensa e vencimento pela ata. **B, filtrar só por `trabalho`:** alteração zero, com os 23 dias ainda omitidos. `app/chamados/juizes.py:494–504` · `app/folha/causas.py:23–72` · `app/docs/LEIS.md:60,97,99` · `x_medida.txt:17–39`
- **Palavra nos casos 1 e 2.** **A, aplicar:** usar `indeterminado` com o fato lavrado quando faltar prova para uma causa específica. Custo: a pílula fica **Sem causa** nesses casos. **B, preservar as heurísticas atuais após ampliar o filtro:** diff menor, com risco demonstrável de “células ok”, “nenhuma batida” ou “previsto sem batida” em desacordo com a ata. `app/folha/causas.py:74–108` · `app/folha/retrato_folha.py:278–291` · `.claude/skills/paradas-e-avais/SKILL.md:40–46`

## O que só o Ronald pode responder

- **Qual é o universo de `dias_furo` na janela mista?** Exemplo: um dia de trabalho com furo de BATIDA e uma parcial `sem_periodo` com lâmpada apagada, ambos previstos. **A — contar marcos nominais apagados:** **2/2**. A evidência mensal precisa identificar o dia de CADASTRO e o dia de BATIDA. Custo: um contador reúne dois donos e exige explicar a composição. **B — contar furos de BATIDA:** **2/1**. A evidência registra a parcial como CADASTRO, e a palavra de batida se apoia no outro dia. Custo: `dias_furo` deixa de representar todas as lâmpadas nominais apagadas. Nas duas opções, a parcial segue na lista do admin. Quantos dos 23 mudariam entre A e B está **[nao verificado]**. `app/docs/CORTES.md:478,512` · `app/docs/LEIS.md:122,124,140` · `app/ponto/tests/test_cobparc_marco_no_periodo.py:196–204` · `app/folha/causas.py:39–46` · `CLAUDE.md:195–221` · `x_medida.txt:17–39`

## 13/12 19:21 · sessao 8d407f167f10 · FILA-LIVRE · leitura · origem=Code

RESUMO: achado | bloqueia 5 | proximo: rodar a sonda na copia de ensaio e conferir as unioes observaveis | onde: app/chamados/services/materializacao.py:603

```python
import sys

sys.dont_write_bytecode = True

import json
import logging
import re
from collections import Counter, defaultdict
from contextlib import ExitStack, redirect_stderr, redirect_stdout
from copy import copy
from datetime import date, datetime, time, timedelta
from functools import lru_cache
from pathlib import Path
from unittest.mock import patch

from django.db import DatabaseError, connection, connections, transaction
from django.db.models import BooleanField, Case, OuterRef, Q, Value, When
from django.utils import timezone
from django.utils.dateparse import parse_datetime

NV = "[nao verificado]"
COMPETENCIAS = ((10, 2026), (11, 2026), (12, 2026))
SEM_DATA = "sem data"
UM_DIA = timedelta(days=1)
UM_MICROSSEGUNDO = timedelta(microseconds=1)
AGORA = timezone.now()
HOJE = timezone.localdate(AGORA)


class FalhaDeLeitura(BaseException):
    def __init__(self, tipo, mensagem, origem=None):
        super().__init__(mensagem)
        self.tipo = tipo
        self.origem = origem


class Descarte:
    def write(self, texto):
        return len(texto)

    def flush(self):
        pass


def local(arquivo, linha):
    partes = Path(arquivo).parts
    nome = "/".join(partes[partes.index("app"):]) if "app" in partes else Path(arquivo).name
    return f"{nome}:{linha}"


def origem_do_erro(erro):
    tb = erro.__traceback__
    ultimo = None
    ultimo_do_app = None
    while tb is not None:
        arquivo = tb.tb_frame.f_code.co_filename
        ultimo = local(arquivo, tb.tb_lineno)
        if "app" in Path(arquivo).parts:
            ultimo_do_app = ultimo
        tb = tb.tb_next
    return ultimo_do_app or ultimo or NV


def erro_publico(erro):
    if isinstance(erro, FalhaDeLeitura):
        return {
            "tipo": erro.tipo,
            "onde": erro.origem or origem_do_erro(erro),
            "mensagem": str(erro),
        }
    mensagens = {
        "TimeoutError": "Prazo da leitura excedido.",
        "OperationalError": "A operacao de leitura do banco falhou.",
        "AttributeError": "A resposta veio sem um atributo exigido.",
        "KeyError": "A resposta veio sem uma chave exigida.",
        "TypeError": "A chamada de leitura recebeu uma forma inesperada.",
        "ValueError": "A leitura devolveu um valor fora do contrato.",
    }
    tipo = type(erro).__name__
    return {
        "tipo": tipo,
        "onde": origem_do_erro(erro),
        "mensagem": mensagens.get(tipo, "A leitura levantou uma excecao."),
    }


def proteger_sql(executar, sql, params, many, contexto):
    if contexto["connection"].alias != connection.alias:
        raise FalhaDeLeitura("OutraConexao", "Consulta fora da conexao protegida.")
    if many or not re.match(r"^\s*(SELECT|WITH|SHOW|SAVEPOINT|RELEASE|ROLLBACK)\b", sql, re.I):
        raise FalhaDeLeitura("ComandoForaDaLeitura", "Comando SQL recusado.")
    if re.search(r"\bFOR\s+(?:NO\s+KEY\s+)?UPDATE\b|\bFOR\s+(?:KEY\s+)?SHARE\b", sql, re.I):
        raise FalhaDeLeitura("TravaDeLinha", "Pedido de trava de linha recusado.")
    try:
        return executar(sql, params, many, contexto)
    except DatabaseError as erro:
        causa = erro.__cause__
        estado = getattr(causa, "sqlstate", None) or getattr(causa, "pgcode", None)
        mensagem = {
            "57014": "Consulta SQL cancelada ou com prazo excedido.",
            "25006": "PostgreSQL recusou comando em transacao de leitura.",
            "42P01": "Relacao esperada ausente da copia.",
            "42703": "Coluna esperada ausente da copia.",
        }.get(estado, "Consulta PostgreSQL falhou.")
        raise FalhaDeLeitura(type(erro).__name__, mensagem, origem_do_erro(erro)) from erro


@lru_cache(maxsize=1)
def usuario_sistema_lido():
    # app/core/utils.py:6
    from django.contrib.auth.models import User

    return User.objects.only("pk").get(username="sistema")


class Sonda:
    def __init__(self, item, *, total_exato, balde_sem_data=False):
        from chamados.services.vigia_fio import _em_operacao
        from colaboradores.queries import empresas_visiveis
        from ponto.janelas import janela_fechamento

        # app/chamados/services/vigia_fio.py:282; app/ponto/janelas.py:66
        self.item = item
        self.total_exato = total_exato
        self.balde_sem_data = balde_sem_data
        self.empresas = {e.pk: e for e in _em_operacao(empresas_visiveis())}
        self.janelas = {
            (eid, mes, ano): janela_fechamento(mes, ano, emp)
            for eid, emp in self.empresas.items()
            for mes, ano in COMPETENCIAS
        }
        self.linhas = defaultdict(dict)
        self.erros = []

    def envelope(self):
        return (
            min(ini for ini, _ in self.janelas.values()),
            max(fim for _, fim in self.janelas.values()),
        )

    def chave(self, empresa, dia):
        if dia is None:
            if self.balde_sem_data and empresa in self.empresas:
                return empresa, SEM_DATA, None
            return None
        for mes, ano in COMPETENCIAS:
            chave = empresa, mes, ano
            janela = self.janelas.get(chave)
            if janela is not None and janela[0] <= dia <= janela[1]:
                return chave
        return None

    def marcar(self, colab, dia, unidade, rotulos, *, positivo=False, incerto=False):
        chave = self.chave(colab.empresa_id, dia)
        if chave is not None:
            assinatura = tuple(sorted(rotulos))
            self.linhas[chave][unidade] = colab.pk, assinatura, positivo, incerto

    def falha_registrada(self, logger, operacao, erro, **_contexto):
        if (logger, operacao) == ("chamados.materializacao", "tipo_marco_divergente"):
            # app/chamados/services/materializacao.py:603
            return
        if self.item == "CXR-BECO-SEM-BATIDA-FORA-DA-LAVRA" and (
            logger, operacao
        ) == ("chamados.vigia_fio", "fio_do_admin_lista"):
            # app/chamados/services/vigia_fio.py:185
            self.erros.append({"etapa": "lista", "erro": erro_publico(erro)})
            return
        frame = sys._getframe(1)
        onde = origem_do_erro(erro) if erro.__traceback__ else local(
            frame.f_code.co_filename, frame.f_lineno,
        )
        raise FalhaDeLeitura(
            type(erro).__name__, "O leitor registrou falha interna.", onde,
        ) from erro

    def publicar(self):
        chaves = list(sorted(self.janelas))
        if self.balde_sem_data:
            chaves.extend((eid, SEM_DATA, None) for eid in sorted(self.empresas))
        if not chaves:
            print({"item": self.item, "universo": "universo vazio"}, flush=True)
            return

        bases = {}
        for chave in chaves:
            eid, mes, ano = chave
            bases[chave] = {
                "item": self.item,
                "empresa_id": eid,
                "competencia": mes if ano is None else f"{mes:02d}/{ano}",
            }
            linhas = self.linhas[chave].values()
            universo = (
                {"unidades": len(linhas), "colaboradores_distintos": len({r[0] for r in linhas})}
                if linhas else "universo vazio"
            )
            print({**bases[chave], "universo": universo}, flush=True)

        unioes = defaultdict(set)
        com_lacunas = defaultdict(set)
        universos = defaultdict(set)
        for chave in chaves:
            linhas = self.linhas[chave].values()
            if not linhas:
                continue
            eid = chave[0]
            por_unidade = Counter()
            por_colab = defaultdict(set)
            positivos = set()
            incertos = set()
            for cid, rotulos, positivo, incerto in linhas:
                assinatura = (
                    *rotulos,
                    "positivo_observavel" if positivo else "sem_positivo_observavel",
                    "indeterminado" if incerto else "leitura_concluida",
                )
                por_unidade[assinatura] += 1
                por_colab[cid].add(assinatura)
                if positivo:
                    positivos.add(cid)
                if incerto:
                    incertos.add(cid)
            perfis = Counter(tuple(sorted(perfil)) for perfil in por_colab.values())
            print({
                **bases[chave],
                "resultado": dict(sorted(por_unidade.items())),
                "combinacoes_por_colaborador": dict(sorted(perfis.items())),
                "uniao_observavel": len(positivos),
                "uniao": len(positivos) if self.total_exato and not incertos else NV,
            }, flush=True)
            universos[eid].update(por_colab)
            unioes[eid].update(positivos)
            com_lacunas[eid].update(incertos)

        periodo = "10-12/2026 + sem data" if self.balde_sem_data else "10-12/2026"
        for eid in sorted(self.empresas):
            base = {"item": self.item, "empresa_id": eid, "competencia": periodo}
            if not universos[eid]:
                print({**base, "universo": "universo vazio"}, flush=True)
                continue
            print({
                **base,
                "universo_colaboradores_distintos": len(universos[eid]),
                "uniao_observavel": len(unioes[eid]),
                "colaboradores_com_leitura_indeterminada": len(com_lacunas[eid]),
                "uniao": len(unioes[eid]) if self.total_exato and not com_lacunas[eid] else NV,
            }, flush=True)
        for erro in self.erros:
            print({"item": self.item, **erro}, flush=True)


def perguntas(sonda):
    from chamados.models import PerguntaDisputa

    return PerguntaDisputa.objects.filter(disputa__colaborador__empresa_id__in=sonda.empresas)


def carregar(qs):
    return qs.select_related(
        "disputa__colaborador__empresa", "disputa__chamado__celula",
        "chamado_destino__celula", "celula", "batida_origem",
    ).prefetch_related("decisoes")


def data_do_contexto(valor):
    if not valor:
        return None
    try:
        return date.fromisoformat(str(valor)[:10])
    except ValueError:
        return None


def bloco_1(s):
    from chamados.catalogo.modulos import CALADOS_POR_ISENCAO
    from chamados.catalogo.motor import COBRANCA
    from chamados.juizes import _celula_furada
    from chamados.models import ChamadoColaborador
    from chamados.services import disputa_emissao as de, pergunta_no_app as app
    from chamados.services.declaracao_texto import _marcos_faltantes
    from chamados.services.fabrica_da_celula import limbo_vai_a_pauta, motivos_a_perguntar
    from colaboradores.models import Colaborador
    from ponto.models import Ausencia
    from ponto.services.cartorio import parcial_so_lista
    from ponto.turnos import (
        CargaDaJanela, _pelo_efeito, _q_cobertura, ausencia_cobre,
        ausencia_explica_o_dia_inteiro, dia_do_turno_da_celula,
    )

    # app/docs/PROMPTS.md:1984; app/chamados/services/materializacao.py:60
    def ausencia_inteira(colab, dia):
        a = ausencia_cobre(colab, dia, para="cobranca") if dia is not None else None
        return a is not None and ausencia_explica_o_dia_inteiro(a)

    for (eid, _mes, _ano), (ini, fim) in s.janelas.items():
        ids = _pelo_efeito(
            Ausencia.objects.filter(colaborador__empresa_id=eid), "cobranca",
        ).filter(_q_cobertura(ini, fim)).order_by().values("colaborador_id")
        colabs = list(Colaborador.objects.filter(pk__in=ids).select_related("empresa"))
        if not colabs:
            continue
        carga = CargaDaJanela(colabs, ini, fim)
        chamados = defaultdict(list)
        for ch in ChamadoColaborador.objects.filter(
            colaborador_id__in=[c.pk for c in colabs],
            colaborador__situacao="ativo", status_local__in=COBRANCA,
            modulo_origem__in=CALADOS_POR_ISENCAO,
        ).select_related("celula"):
            dia = app._dia(ch)
            if dia is not None and ini <= dia <= fim:
                chamados[ch.colaborador_id, dia].append(ch)
        por_dia = defaultdict(list)
        for p in carregar(perguntas(s).filter(
            disputa__colaborador_id__in=[c.pk for c in colabs],
            conversa=False, data_evento__range=(ini, fim),
        )):
            por_dia[p.disputa.colaborador_id, p.data_evento].append(p)

        for c in colabs:
            vivas = app.perguntas_do_app(c, em_lote=True, agora=AGORA)
            no_app = {p.chamado_destino_id for p in vivas}
            for d in carga.cobertura(c, "cobranca"):
                dia = dia_do_turno_da_celula(d)
                a = de._coberto_por_ausencia(c, dia)
                a_proposto = ausencia_inteira(c, dia)
                b = _celula_furada(c, dia.isoformat())
                flags = {
                    "a_cala" if a else "a_passaria",
                    {True: "b_acusa", False: "b_cala", None: "b_indeterminado"}[b],
                }
                cel = carga.celula(c.pk, d)
                estado, _ = _marcos_faltantes(c, dia.isoformat())
                if cel is None or estado == "sem_celula":
                    flags.add("ata_sem_resposta")
                else:
                    lista = parcial_so_lista(c.pk, d, cel.ata, cel.julgada_em, AGORA)
                    flags.add("lista_dp" if lista else "fora_da_lista_dp")
                    motivos = motivos_a_perguntar(cel, HOJE, AGORA)
                    if motivos:
                        flags.add("emissao_pauta_dp" if limbo_vai_a_pauta(cel, motivos)
                                  else "emissao_com_motivo")
                    else:
                        flags.add("emissao_sem_motivo")

                # app/chamados/services/pergunta_no_app.py:164
                mudou = False
                for ch in chamados[c.pk, d]:
                    ch.colaborador = c
                    if estado == "sem_celula":
                        continue
                    antes = app.retencao(ch, no_app, vivas, HOJE)
                    with patch.object(de, "_coberto_por_ausencia", ausencia_inteira):
                        depois = app.retencao(ch, no_app, vivas, HOJE)
                    if antes != depois:
                        mudou = True
                        flags.add("muda_resposta_do_passivo")
                        if app.dono(antes) != app.dono(depois):
                            flags.add("muda_dono_do_passivo")
                    else:
                        flags.add("passivo_sem_mudanca")
                # app/chamados/services/disputa_emissao.py:1961
                for p in por_dia[c.pk, d]:
                    plano = de.reabrir_credor_de_pergunta_viva(p, executar=False, agora=AGORA)
                    if plano == "reabriria":
                        flags.add("reabertura_planejada")
                    elif plano and "credor_toca_exportada" in plano:
                        flags.add("reabertura_recusada_k6")
                    elif plano:
                        flags.add("reabertura_recusada")
                    else:
                        flags.add("sem_ato_de_reabertura")
                if a != a_proposto:
                    flags.add("a_sensivel_ao_aval")
                s.marcar(c, d, (c.pk, d), flags, positivo=mudou, incerto=a != a_proposto)


def recusa_de_origem(p, memo, origem=None):
    from chamados.models import BatidaRetratadaNaoEFato, EpisodioSemDiaDoTurno
    from chamados.services.fio import recusa_batida_retratada

    prova = copy(p)
    prova.conversa = False
    if origem is not None:
        prova.batida_origem_id = origem
    try:
        recusa_batida_retratada(prova, memo)
    except BatidaRetratadaNaoEFato:
        return "retratada"
    except EpisodioSemDiaDoTurno:
        return "episodio_sem_dia"
    return "sem_recusa"


def bloco_2(s):
    from chamados.catalogo.motivos import FAMILIA_BATIDA, motivos_da_familia
    from chamados.management.commands.backfill_decisoes_pergunta import (
        _grupos_fora, admin_decidiu_sem_ato, horizonte_por_empresa,
    )
    from chamados.models import PerguntaDisputa
    from chamados.services.fio import CHAVE_DA_FAMILIA, universo_da_linha, veto_de_competencia
    from ponto.turnos import batidas_apuraveis

    # app/chamados/services/fio.py:1874; app/chamados/migrations/0053_pergunta_unica_por_familia.py:42
    campos = CHAVE_DA_FAMILIA[FAMILIA_BATIDA]
    motivos = motivos_da_familia(FAMILIA_BATIDA)
    ini, fim = s.envelope()
    sementes = perguntas(s).filter(
        Q(data_evento__range=(ini, fim)) | Q(data_evento__isnull=True),
        motivo__in=motivos, batida_origem__isnull=False,
    ).exclude(batida_origem_id__in=batidas_apuraveis(None).order_by().values("pk"))
    indice = next(x for x in PerguntaDisputa._meta.constraints
                  if x.name == "pergunta_unica_por_episodio")
    qs = PerguntaDisputa.objects.filter(
        batida_origem_id__in=sementes.order_by().values("batida_origem_id"),
        motivo__in=motivos,
    ).annotate(
        no_indice=Case(When(indice.condition, then=Value(True)),
                      default=Value(False), output_field=BooleanField()),
    )
    grupos = defaultdict(list)
    memo = {}
    for p in carregar(qs).iterator(chunk_size=500):
        grupos[tuple(getattr(p, campo) for campo in campos)].append(p)
    grupos = [ps for ps in grupos.values()
              if any(recusa_de_origem(p, memo) == "retratada" for p in ps)]
    pks = [p.pk for ps in grupos for p in ps]
    if not pks:
        return

    # app/chamados/management/commands/backfill_decisoes_pergunta.py:121
    candidatos = set(admin_decidiu_sem_ato(pks=pks))
    sem_data = set(admin_decidiu_sem_ato(sem_dia=True, pks=pks))
    horizonte_diverge = any(linha[3] for linha in horizonte_por_empresa())
    por_dono = defaultdict(list)
    for ps in grupos:
        for p in ps:
            if p.pk in candidatos:
                por_dono[p.colaborador_id].append(p)
    vetadas, sem_competencia = set(), set()
    for ps in por_dono.values():
        empresa = ps[0].colaborador.empresa
        memo_k6 = {}
        componentes = [{p.pk, *(q.pk for q in universo_da_linha(p))} for p in ps]
        fora, _, sem_comp = _grupos_fora(
            componentes, lambda dias: veto_de_competencia(empresa, dias, memo_k6),
        )
        vetadas.update(fora)
        sem_competencia.update(sem_comp)

    for ps in grupos:
        duplicado = len(ps) > 1
        colide = sum(p.no_indice for p in ps) > 1
        tem_sem_data = any(p.data_evento is None for p in ps)
        for p in ps:
            c = p.disputa.colaborador
            flags = {"grupo_duplicado" if duplicado else "grupo_unitario"}
            if colide:
                flags.add("colide_no_indice")
            if tem_sem_data:
                flags.add("grupo_com_sem_data")
            if p.pk in sem_data:
                flags.add("admin_sem_ato_fora_do_horizonte_sem_data")
            elegivel = p.pk in candidatos and not (
                horizonte_diverge or p.pk in vetadas or p.pk in sem_competencia
            )
            if p.pk in candidatos:
                flags.add("silencio_elegivel_na_leitura" if elegivel else "silencio_barrado")
            if p.pk in vetadas:
                flags.add("veto_k6")
            if p.pk in sem_competencia:
                flags.add("competencia_indeterminada")
            if horizonte_diverge and p.pk in candidatos:
                flags.add("horizonte_diverge")
            s.marcar(c, p.data_evento, p.pk, flags, positivo=duplicado or elegivel)


def bloco_3(s):
    from chamados.catalogo.motivos import FAMILIA_BATIDA, motivos_da_familia
    from chamados.juizes import perguntas_corrigiveis
    from chamados.models import DecisaoPergunta, PerguntaDisputa
    from core.models import LogAuditoria
    from ponto.turnos import batidas_apuraveis

    ini, fim = s.env

[truncado em 20000 de 49521 caracteres]

## 13/12 19:20 · sessao 7575aae29d2f · COBPARC-FUROS-LEITOR-PARCIAL · censo · origem=Code

RESUMO: achado | bloqueia 3 | proximo: fechar as tres respostas de lei antes de abrir o construtor | onde: app/folha/causas.py:79

# Dossiê — COBPARC-FUROS-LEITOR-PARCIAL

A entrada como **OBRA** está demonstrada para o diagnóstico. O filtro atual descarta a parcial carimbada antes de contar previstos e furos. A sonda encontrou **52 dias previstos omitidos em 17–36 colaboradores**, **23 dias com furo nominal omitido em 11–22**, e **8 dias cuja inclusão mudou a palavra da causa em 5–8**. Só a empresa 2 em novembro teve **10 colaboradores distintos** com furo omitido, atingindo o limiar da obra. A troca isolada do filtro também muda quais casos chegam às heurísticas de causa. É aí que a proposta do anexo precisa de corte. (`app/folha/causas.py:39–46`, `app/folha/causas.py:79–108`, `CLAUDE.md:233–238`, `x_medida.txt:17–39`)

## 1. Mapa curto

`classificar_causa` devolve `causa`, `evidencia`, `dias_previstos` e `dias_furo` para o plano de ação do fechamento. O fechamento materializa o resultado para a lista do DP e para o Retrato. Hoje, a parcial rotulada `ausencia` fica em `uteis`, pode contribuir com órfãs e minutos realizados, e fica fora de `prev` e `furo`. (`app/folha/causas.py:1–8`, `app/folha/causas.py:28–46`, `app/folha/causas.py:84–85`, `app/ponto/services/fechamento.py:1316–1328`, `app/ponto/services/fechamento_lista.py:124–126`, `app/folha/retrato_folha.py:1153–1174`)

| Ordem atual | Resposta e papel da parcial hoje |
|---|---|
| Grade ausente ou isenção | `indeterminado` ou `sem_furo`, ambos com `0/0`, antes de ler os dias. (`app/folha/causas.py:32–37`) |
| Sem previsão | `sem_escala` ou `sem_previsao_escala`. Minutos e células da parcial ficam fora de `_preve`, mas sua órfã pode escolher a segunda palavra. (`app/folha/causas.py:39–64`) |
| Régua com classe reconhecida | A classe do vínculo de referência da janela escolhe a causa depois de `_preve`. A parcial hoje pode deixar a janela sem previsão e impedir que se chegue à régua. (`app/folha/causas.py:13–20`, `app/folha/causas.py:56–70`, `app/ponto/services/fechamento.py:1061–1064`, `app/ponto/services/fechamento.py:1320–1327`) |
| Sem furo nominal entre os previstos | `orfa_isolada` até dois dias com órfãs, `indeterminado` acima disso, depois `realizado_zero` ou `sem_furo`. A parcial já pesa em órfãs e realizado, mas seus minutos previstos e suas pontas apagadas ficam fora. (`app/folha/causas.py:72–90`) |
| Com furo e sem veredito da régua | Em ordem, `adesao_zero`, `escala_fase_nao_declarada`, `dias_trocados`, `falta_real`. Furo e fase da parcial ficam fora. A órfã da parcial já pode impedir `adesao_zero`, mas só órfã de `folga` abre `dias_trocados`. (`app/folha/causas.py:41–46`, `app/folha/causas.py:92–108`) |

## 2. Censo de leitores e escritores

Há três contagens homônimas relevantes. O JSON conta dias do diagnóstico. A coluna mensal `dias_previstos` conta `trabalho` **e** `ausencia` para prontidão. O ranking conta linhas de `FuroDiario` que têm marcos furados. (`app/folha/causas.py:39–46`, `app/ponto/services/fechamento.py:1292–1296`, `app/folha/export.py:1176–1183`, `app/escala/services/furos_diarios.py:176–181`)

| Leitor | Efeito da obra e uso do valor |
|---|---|
| **Lista do fechamento, tela inicial e lote** | `montar_resumos` passa o JSON gravado. A célula mostra a palavra, usa a evidência no tooltip e publica a palavra como valor da coluna. Palavra e evidência podem mudar após regravar. Os dois contadores do JSON ficam dentro do objeto e só aparecem quando a frase os inclui. Uso de conferência. (`app/ponto/views.py:1063–1075`, `app/ponto/views.py:1172–1174`, `app/ponto/services/fechamento_lista.py:124–126`, `app/templates/ponto/_fech_linha.html:29–32`, `app/templates/ponto/_fech_lote.html:8`) |
| **Lavrador do Retrato, tela, PDF e Raio-X** | `_causas_gravadas` extrai somente `causa`. Para item já classificado como `furo_espelho`, a palavra escolhe o `tipo`. Após nova lavra, podem mudar a pílula, sua contagem e as linhas do recorte filtrado. Status, motivo, datas e saldo vêm de outras entradas. O comando soma status no relatório e grava as linhas em `--apply`. Tela, PDF e Raio-X leem o recorte do Retrato. (`app/folha/retrato_folha.py:416–427`, `app/folha/retrato_folha.py:629–675`, `app/folha/retrato_folha.py:1153–1174`, `app/folha/retrato_folha.py:1215–1255`, `app/folha/management/commands/lavrar_retrato_folha.py:65–79`, `app/folha/views_retrato.py:196–200`, `app/folha/views_retrato.py:260`, `app/folha/views_retrato.py:394–419`, `app/folha/views_retrato.py:520`) |
| **Prontidão da lista** | O número fica igual. `prontidao` compara a **coluna mensal** com zero e usa as horas previstas como denominador. O classificador escreve outro valor, dentro do JSON. (`app/ponto/services/fechamento_lista.py:89`, `app/folha/export.py:1176–1211`, `app/ponto/services/fechamento.py:1323–1331`) |
| **Retenção, TXT, PDF dos retidos e PDF de validação** | O diagnóstico deixa os números e a seleção dessas portas intactos pelo código. O bloqueio `furo_espelho` vem de `motivos_retencao_celula`. O TXT seleciona os itens `entra` e monta rubricas. O PDF dos retidos usa os itens e dias do preview. O vínculo com valor efetivamente entregue está **[nao verificado]**. (`app/folha/export.py:802–858`, `app/folha/export.py:1093–1105`, `app/folha/export.py:1448–1454`, `app/folha/views.py:826–847`, `app/folha/views.py:855`, `x_medida.txt:17–39`) |
| **Ranking web/PDF e listas de pendências** | A contagem própria fica igual. `ranking_colabs` agrega e ordena `dias_furo` de `FuroDiario`. O ranking web e PDF exibem a razão, e as listas exibem o número. A seleção dos retidos de cadastro usa `classificar_export` em separado. (`app/escala/services/furos_diarios.py:176–181`, `app/escala/services/furos_diarios.py:231–236`, `app/templates/relatorios/ranking_furos.html:58–72`, `app/relatorios/views.py:1704–1739`, `app/relatorios/views_pend.py:23–26`, `app/relatorios/views_pend.py:55–96`, `app/templates/relatorios/pendencias_cadastro.html:50`, `app/templates/relatorios/pendencias_espelho.html:50`) |
| **Comandos de recálculo, comparação e restauração** | `recalcular_fechamento` soma e compara `CAMPOS`, inclusive a coluna mensal, e seu `fechamentos_mexidos` pode deixar passar uma mudança só na causa. As fotos de `aplicar_09_corte_b`, `aplicar_09_he_intra`, os diffs `diff_col900`, `diff_passivo_s84`, `diff_janela_he_total` e os snapshots/restores leem a coluna mensal. `e6_piso_autopsia` a imprime. `mapa_divergencia` soma e cruza um conjunto local homônimo. Esses números ficam iguais com a troca no classificador. (`app/ponto/management/commands/aplicar_09_corte_b.py:71–78`, `app/ponto/management/commands/aplicar_09_corte_b.py:204–205`, `app/ponto/management/commands/aplicar_09_he_intra.py:43–48`, `app/ponto/management/commands/aplicar_09_he_intra.py:125–128`, `app/ponto/management/commands/recalcular_fechamento.py:54–66`, `app/ponto/management/commands/recalcular_fechamento.py:153–166`, `app/ponto/management/commands/diff_col900.py:38–45`, `app/ponto/management/commands/diff_passivo_s84.py:42–50`, `app/ponto/management/commands/diff_janela_he_total.py:87–115`, `bin/snapshot_relavratura_10_2026.py:22–31`, `bin/snapshot_o263_comp10.py:38–58`, `bin/diff_o118_col221.py:23–38`, `app/ponto/management/commands/e6_piso_autopsia.py:124`, `app/ponto/management/commands/mapa_divergencia.py:235–262`) |
| **Hash e Pauta DP** | O hash inclui a causa inteira e a coluna mensal. Uma alteração só no JSON pode mexer no hash e acionar a conferência de concorrência do comando de Pauta. O comparador numérico da Pauta usa `CAMPOS`, que deixa o JSON fora, e uma mudança só nele não cria aviso automático por `_publicar_movimento_exportado`. Essa comparação protege a escrita da Pauta. (`app/ponto/portas/regen_exportada.py:37–38`, `app/ponto/portas/regen_exportada.py:56–91`, `app/ponto/services/fechamento.py:613–624`, `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:111–130`, `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:185–190`) |
| **Testes** | Leitura direta do resultado em `test_causas`, `test_causas_sem_previsao`, fronteira do remap e razão das sobras. O teste do vínculo espiona a entrada da régua. Os testes do Retrato verificam a tabela de causas, o tipo gravado e a ausência de segunda chamada. Os de ranking conferem a contagem própria. Os de fechamento, export e recálculo exercitam a coluna mensal. São asserções e fixtures, sem efeito financeiro em execução de produção. (`app/folha/tests/test_causas.py:22–85`, `app/folha/tests/test_causas_sem_previsao.py:38–69`, `app/escala/tests/test_fronteira_remap.py:45–78`, `app/ponto/tests/test_razao_sobra_leitores.py:330–338`, `app/ponto/tests/test_semselo5_causa_espelho_pelo_vinculo_da_janela.py:42–66`, `app/folha/tests/test_retrato_folha_quadros.py:292–311`, `app/folha/tests/test_retrato_folha_quadros.py:1343–1373`, `app/folha/tests/test_retrato_folha_tela2.py:580–584`, `app/escala/tests/test_furos_diarios.py:87`, `app/ponto/tests/test_o48_sem_celula_nao_e_zero.py:178–210`, `app/folha/tests/test_porta_do_export.py:540`, `app/ponto/tests/test_o208_contador_do_recalculo.py:32`) |

**Escritores.** `classificar_causa` monta as chaves do JSON. `recalcular_fechamento_mes` atribui a causa, atribui `None` se o classificador falhar e persiste pelo `save()` de aberto ou pelo `update()` dos demais. A mesma porta deriva a coluna mensal de `_dt_trab` e usa `None` quando a grade fica sem resposta. O modo em memória entrega o objeto inteiro ou o recorte de `CAMPOS`. `restaurar_fechamento` aceita esses campos por nome e repõe valores conhecidos. Os scripts históricos de restore também escrevem a coluna via `CAMPOS`. O lavrador escreve `RetratoFolha.linhas`, e `apurar` escreve a base `FuroDiario` do ranking. O `dias_previstos` do propositor é `len(prev)` da proposta de escala e viaja no seu payload, com fonte própria. (`app/folha/causas.py:28–46`, `app/ponto/services/fechamento.py:1292–1345`, `app/ponto/services/fechamento.py:1357–1415`, `app/ponto/services/fechamento.py:1664–1704`, `app/ponto/services/fechamento.py:2097–2112`, `bin/restore_relavratura_10_2026.py:34–80`, `bin/restore_o263_comp10.py:27–50`, `app/folha/management/commands/lavrar_retrato_folha.py:77–79`, `app/escala/services/furos_diarios.py:53–57`, `app/escala/services/propositor.py:558–589`, `app/api/views_mensageria.py:2036`)

## 3. O que muda nos ramos que leem `prev`

| Ramo | Com a inclusão isolada | Resposta pela lei |
|---|---|---|
| `_preve` | Só uma parcial com minutos lavrados ou células já tira a janela de `sem_escala` ou `sem_previsao_escala` e permite consultar a régua. | Correto para a pergunta sobre previsão. A parcial conserva a previsão do dia. O carimbo sozinho, sem minutos ou células, continua insuficiente para `_preve`. (`app/folha/causas.py:47–70`, `app/chamados/juizes.py:494–504`, `app/docs/LEIS.md:97`) |
| `realizado_zero` | Os minutos previstos da parcial passam a abrir o ramo. Com uma ponta dispensada e outra pendente, `n_furo=0` e realizado zero já bastam para escrever “células ok”. | O zero de realizado tem sentido próprio. A pendência da ata continua indeterminada e a dispensa continua sem batida. A evidência atual e a pílula `nao_bate` exigem resposta no item 10.1. (`app/folha/causas.py:79–90`, `app/ponto/services/cartorio.py:970–983`, `app/escala/services/leitor_celula.py:173–203`, `app/folha/retrato_folha.py:283–285`, `app/docs/LEIS.md:97`, `app/docs/LEIS.md:131`) |
| `adesao_zero` | Uma ou mais parciais furadas podem completar `n_furo == n_prev`, mesmo com batida casada e sem órfãs. Uma parcial sem furo também pode quebrar a igualdade antiga. | A igualdade mede dias com algum marco apagado. Ela é insuficiente para afirmar “nenhuma batida” ou escolher `nao_bate`. Item 10.2. (`app/folha/causas.py:41–46`, `app/folha/causas.py:92–95`, `app/folha/retrato_folha.py:283–287`, `app/docs/LEIS.md:97`, `app/docs/LEIS.md:122`) |
| `sem_ancora` | A parcial pode passar a contar na evidência e levar a `escala_fase_nao_declarada`, se alcançar o ramo depois da régua e de `adesao_zero`. | Correto ler a fase já declarada na ata. A entrada nova expõe a precedência de `adesao_zero` no caso anterior. (`app/folha/causas.py:66–70`, `app/folha/causas.py:92–99`, `app/ponto/services/cartorio.py:763–779`, `app/escala/services/leitor_celula.py:546–553`, `app/docs/LEIS.md:73`, `app/docs/LEIS.md:97`) |
| `dias_trocados` e residual `falta_real` | O furo da parcial pode abrir `dias_trocados` com órfã na folga e aumentar o número na evidência. Sem órfã na folga, pode abrir `falta_real`. | A ata sustenta a existência dos fatos em cada dia. Um marco apagado com batida no mesmo dia não prova “previsto sem batida”, troca de dias ou falta do dia. O Retrato traduz as palavras para `folga` e `falta`. Item 10.2. (`app/folha/causas.py:100–108`, `app/folha/retrato_folha.py:278–287`, `app/docs/LEIS.md:122`) |

## 4. `missing` nas duas grades

- **Montador.** Na parcial aprovada com período, a posição antes `missing` cujo marco previsto cai dentro do período vira `missing=False`, `hora=None`, `status=None`, `dispensada=<tipo>`. Fora do período, a posição sem batida continua `missing=True` na grade viva. A integral limpa as posições. `sem_periodo` conserva as posições e segue como cadastro. O teto pertence à lavra. (`app/escala/utils.py:1290–1313`, `app/escala/utils.py:1341–1384`, `app/ponto/services/cartorio.py:1596–1608`, `app/docs/CORTES.md:478`)
- **Ata e leitor.** O cartório grava a dispensada com `acesa=True`, sem `luz`, e leva `dispensada`. Uma cobrada vencida e apagada tem `acesa=False` e volta como `missing=True`. Uma cobrada pendente tem `acesa=None` e volta como `missing=False`, sem hora, com `acesa_lavrada=None`. A ata agregada conserva `n_missing`, mas perde a identidade do marco. (`app/ponto/services/cartorio.py:626–627`, `app/ponto/services/cartorio.py:713–759`, `app/ponto/services/cartorio.py:970–983`, `app/escala/services/leitor_celula.py:170–233`)
- **Dado suficiente.** `ausencia_parcial_cobra_o_resto` basta para reconhecer o **dia** carimbado. `_miss` basta para contar dias com ao menos um `missing` na projeção lavrada. A afirmação de que houve batida, de que todas as células estão resolvidas ou de que o período está cadastrado exige ler os respectivos sinais já publicados. A ata sem carimbo fica fora da ampliação. O leitor transporta o carimbo da ata e não consulta a ausência atual para completar o passado. (`app/chamados/juizes.py:494–504`, `app/folha/causas.py:23–25`, `app/escala/services/leitor_celula.py:173–233`, `app/escala/services/leitor_celula.py:558–579`)

## 5. Leis herdadas

- **L-002, L-061 e L-099.** Ler a mesma autoridade e a lâmpada lavrada. Corrigir a divergência do leitor. Cadastro e batida têm tratamento pelo seu dono. (`app/docs/LEIS.md:60`, `app/docs/LEIS.md:97`, `app/docs/LEIS.md:124`)
- **L-006, L-088, L-089 e L-103.** O período é cadastro. Furo é marco em aberto. Falta exige dia previsto sem trabalho e sem justificativa. Ausência com efeito só alcança dia de trabalho. Zero de realizado sem par é zero declarado. Os cortes **COBERTURA-PARCIAL-PERIODO**, **COBERTURA-ABONO-DO-PERIODO** e **PARCIAL-BORDA-V2-2511** fixam a ida a cadastro sem horas, a virada pelo dia de início e a borda inclusiva do marco previsto. (`app/docs/LEIS.md:64`, `app/docs/LEIS.md:122–123`, `app/docs/LEIS.md:131`, `app/docs/CORTES.md:478`, `app/docs/CORTES.md:489`, `app/docs/CORTES.md:664`)
- **L-070, L-110, L-121 e L-124.** Caso que morde, resposta primeiro pela regra, reconstrução da competência aberta pela porta quando couber e horizonte para frente com passado em foto até fato novo. **SEM-SELO-CAUSA-ESPELHO-09** e **RESPOSTAS-TOPO-2710-1720** tratam de um precedente delimitado de causa/hash e vínculo de referência. (`app/docs/LEIS.md:99`, `app/docs/LEIS.md:138`, `app/docs/LEIS.md:144–147`, `app/docs/CORTES.md:468`, `app/docs/CORTES.md:471`, `app/docs/CORTES.md:521`)
- **L-092 e L-113 com DINHEIRO 2.** A distinção vigente é a guarda da competência, detalhada no item 8. (`app/docs/LEIS.md:127`, `app/docs/LEIS.md:160–161`)

## 6. Contrato de entrada e escala

Uma janela inclusiva de **um colaborador por competência**, pelo corte de sua empresa. O insumo é `grade_do_fechamento` → `grade_da_celula` → `CelulaDia.ata`. A régua é a `regua_classe` do vínculo de referência da janela. A unidade do resultado é **dia do turno**. Várias pontas apagadas somam um dia furado. Para a ampliação, entram `trabalho` e parcial reconhecida pelo predicado existente. Isentos saem antes da conta. `fora_envelope` e `fora_vinculo` ficam fora de `uteis`. Integral, folga, falta aprovada e `sem_celula` ficam fora de `prev`. A porta trata uma janela toda sem célula dentro do vínculo como sem resposta. (`app/folha/export.py:329–338`, `app/escala/services/leitor_celula.py:487–526`, `app/ponto/services/fechamento.py:1061–1064`, `app/ponto/services/fechamento.py:1289–1296`, `app/ponto/services/fechamento.py:1323–1345`, `app/folha/causas.py:10`, `app/folha/causas.py:23–46`, `app/chamados/juizes.py:494–504`)

A escala observada é empresas **2, 3 e 4**, competências **10–12/2026**, parciais carimbadas, fora os isentos. A empresa 3 e dezembro da empresa 4 tiveram universo vazio no recorte de causa. As faixas de pessoas são limites a partir dos subtotais mensais por empresa. A união exata, as atas sem carimbo, a distribuição das trocas por ramo e o dinheiro entregue estão **[nao verificado]**. Houve **zero** cruzamentos com TXT vigente nos dias publicados e o recorte de emissão sem data veio vazio. (`x_medida.txt:17–39`, `app/folha/export.py:668–706`)

## 7. Matriz RED

Montar a grade a partir da **ata real**, usando um cenário de escala, batidas e ausência como o teste de marco dentro/fora do período. Para o teto, passar pela lavra e pelo leitor. A população nominal da sonda foi agregada, então os cenários abaixo são reproduções de regra. Execução dos REDs e dos mutantes **[nao verificado]**. (`app/ponto/tests/test_cobparc_marco_no_periodo.py:124–204`, `app/ponto/services/cartorio.py:1596–1608`, `app/escala/services/leitor_celula.py:541–565`, `x_medida.txt:17–39`)

| RED | Entrada → resposta da regra | Mutante que cai |
|---|---|---|
| 1 | Normal completo + parcial aprovada com uma ponta dentro do período e outra vencida e apagada, sem veredito de escala → **2 previstos, 1 furo**, com a ponta descoberta identificada. O anexo propõe `falta_real`, que é a queda atual após incluir o dia. A palavra de apresentação depende de 10.2. (`app/ponto/tests/test_cobparc_marco_no_periodo.py:176–194`, `app/folha/causas.py:39–46`, `app/folha/causas.py:92–108`) | Restaurar filtro só por `trabalho`; excluir a parcial inteira ao ver uma dispensada. |
| 2 | Mesmo normal + ausência integral → **1 previsto, 0 furos**. Repetir com parcial isento → **0/0**, `sem_furo`. (`app/folha/causas.py:35–43`, `app/escala/utils.py:1380–1382`) | Admitir qualquer `ausencia`; passar pelo filtro antes de respeitar a isenção. |
| 3 | Parcial com entrada dispensada e saída sem luz, antes do teto e no instante inclusivo de vencimento → **1/0** antes, **1/1** no teto. Antes, pendência fica indeterminada e dispensa fica sem hora. A palavra de zero fica em 10.1. (`app/ponto/services/cartorio.py:925–955`, `app/ponto/services/cartorio.py:970–983`, `app/escala/services/leitor_celula.py:173–203`) | Contar `hora=None` como furo, ou tratar `acesa=None` como apagada. |
| 4 | Uma parcial com previsão lavrada, uma batida casada e outra ponta cobrada apagada, sem órfãs → **1/1**; existe batida e existe furo. Repetir com classe `FASE_INVERTIDA` → **1/1**, `escala_fase_deslocada`. (`app/folha/causas.py:13–20`, `app/folha/causas.py:56–70`, `app/folha/causas.py:92–95`, `app/docs/LEIS.md:122`) | Conservar a afirmação “nenhuma batida” pela igualdade dos dias; deixar `_preve` fora da ampliação; deslocar a precedência da régua. |
| 5 | Normal completo + parcial furada com `sem_ancora` lavrado → **2/1**, `escala_fase_nao_declarada`. Repetir sem `sem_ancora`, com órfã de folga e batida casada 

[truncado em 20000 de 27770 caracteres]

## 13/12 19:16 · sessao b27f690bd358 · - · - · origem=Ronald (tmux)

**E1.** Agrupar pela chave inteira de `CHAVE_DA_FAMILIA['batida']`, carregando todos os membros antes do corte por competência. A condição do índice e o fecho do fato servem a classificações distintas. O fecho exclui a batida retratada. `admin_decidiu_sem_ato` identifica candidatos a SILÊNCIO, incluindo a consulta separada sem data. `_grupos_fora`, `veto_de_competencia` e `horizonte_por_empresa` permitem ler as guardas do apply. O escritor `aplicar` exige transação e travas. [app/chamados/services/fio.py:1638](app/chamados/services/fio.py:1638) [app/chamados/services/fio.py:1874](app/chamados/services/fio.py:1874) [app/chamados/services/fio.py:2261](app/chamados/services/fio.py:2261) [app/chamados/management/commands/backfill_decisoes_pergunta.py:121](app/chamados/management/commands/backfill_decisoes_pergunta.py:121) [app/chamados/management/commands/backfill_decisoes_pergunta.py:175](app/chamados/management/commands/backfill_decisoes_pergunta.py:175) [app/chamados/management/commands/backfill_decisoes_pergunta.py:193](app/chamados/management/commands/backfill_decisoes_pergunta.py:193) [app/chamados/management/commands/backfill_decisoes_pergunta.py:389](app/chamados/management/commands/backfill_decisoes_pergunta.py:389)

**Retratada.** Para conversa persistida sem FK, `batida_origem_do_nascimento` e `recusa_batida_retratada` em uma cópia em memória medem a suspeita pelo contexto atual. A atribuição ao nascimento fica [nao verificado] porque o contexto da disputa pode receber outra batida. Na reabertura, `perguntas_corrigiveis` responde pela seleção usual. `fora_do_fato` responde pela exclusão terminal do lote. A trilha `DecisaoPergunta.ATOS_COM_FOTO`, considerando `es_da_ressuscitacao` e a temporalidade da retratação, dá evidência de escrita observada. O alcance efetivo de um novo pedido depende do escritor `reabrir_para_correcao`. [app/chamados/models.py:4258](app/chamados/models.py:4258) [app/chamados/services/fio.py:2114](app/chamados/services/fio.py:2114) [app/chamados/services/disputa_emissao.py:554](app/chamados/services/disputa_emissao.py:554) [app/chamados/juizes.py:1997](app/chamados/juizes.py:1997) [app/chamados/models.py:3846](app/chamados/models.py:3846) [app/chamados/models.py:3954](app/chamados/models.py:3954) [app/chamados/models.py:4699](app/chamados/models.py:4699) [app/chamados/models.py:4802](app/chamados/models.py:4802) [app/chamados/services/disputa_emissao.py:1663](app/chamados/services/disputa_emissao.py:1663)

## 13/12 19:16 · sessao 3f28bb77a496 · - · - · origem=Ronald (tmux)

**4. Admin.** O `JustificativaAdmin` herda o formulário genérico. Use `LogEntry` para localizar edição de `Status`, compare o último ato encontrado com `Justificativa.atualizado_em` e confronte com a auditoria `aprovar` e `mat_saida_retro`. A edição genérica registra campos alterados. O valor histórico, a aprovação em lote sem auditoria própria e o que ocorreu na hora do ato ficam [nao verificado]. O `post_save` genérico também aciona o cartório. (`app/ponto/admin.py:18`, `app/ponto/models.py:183`, `app/ponto/services/justificativa.py:251`, `app/ponto/services/justificativa.py:558`, `app/ponto/views.py:1875`, `app/ponto/views.py:1916`, `app/ponto/signals.py:188`)

Para contar o resíduo no retrato atual, use `invalidar_fechamento(..., somente_leitura=True)`. Um `derivado_em` anterior à edição de status fortalece o indício de invalidação faltante. Para origem viva, use `retencao_da_retratacao(ch, via_reconciliar=True)` sob `no_ato_de_aprovar(j.pk)`. `ch.reconciliaria()` consulta o mesmo juiz da transição, mas pede travas dentro de `atomic`. No protocolo anterior, `_gate_premissa_do_fechamento(registrar=False)` fornece só a resposta da premissa. O resultado da cerca e do resolver permanece [nao verificado]. (`app/ponto/services/fechamento.py:1963`, `app/ponto/models.py:468`, `app/chamados/reconciliador.py:433`, `app/chamados/reconciliador.py:593`, `app/chamados/models.py:686`, `app/chamados/models.py:762`, `app/chamados/models.py:784`)

**5. Reatar.** `perguntas_orfas_reatavies` delimita a entrada e `_derivar_chamado_destino` encontra o destino vivo. Passe o dia do fato da linha e do destino comprovado ao juiz em lote `dias_trancados`, no modo padrão que considera toque humano. Para HIST, c1 e c2, identifique separadamente a referência de contexto sobre a qual a porta tentaria operar. Conte trancas nos dias comprovados e referências de tranca em rótulo próprio. `resolvedora_valida` julga a legitimidade da costura. `pergunta_viva` e `pode_fechar` dão as respostas atuais dos juízes, com o fecho ainda dependente do estado pós-carimbo. (`app/chamados/reconciliador.py:1842`, `app/chamados/services/disputa_emissao.py:167`, `app/chamados/reconciliador.py:1924`, `app/chamados/juizes.py:1161`, `app/chamados/juizes.py:2563`, `app/chamados/models.py:2077`)

A chegada exata à escrita permanece [nao verificado]. O HIST executa costura e S128 dentro da cerca. A função de c1 chama `carimbar`, que aplica o estado em memória, julga e persiste. A de c2 chama o escritor de chamado e pode lavrar a célula ao preparar seu contexto. Essas funções ficam fora da execução da sonda. (`app/chamados/reconciliador.py:2002`, `app/chamados/reconciliador.py:410`, `app/chamados/models.py:3764`, `app/chamados/models.py:3791`, `app/chamados/reconciliador.py:892`, `app/chamados/reconciliador.py:1100`)

## 13/12 19:15 · sessao b26bff8067fd · - · - · origem=Ronald (tmux)

A sonda anterior promove a erro o aviso `tipo_marco_divergente`. O aplicativo fabrica `Exception(...)` como argumento de `registrar_engolido` e devolve seu veredito normalmente. O registro raspado omite a origem, então a causa daquela execução permanece [nao verificado]. Ignore apenas a dupla `('chamados.materializacao', 'tipo_marco_divergente')` no gancho, preservando as falhas reais e os estados de lista sem resposta. [app/chamados/services/materializacao.py:603](app/chamados/services/materializacao.py#L603) [app/core/observ.py:73](app/core/observ.py#L73) [x1_medicao.txt:125]

Cruze os dias previstos de colaboradores com zero `Batida` bruta na janela civil com as linhas `sem_porta` de `censo_alcance`, de tarefa conhecida e lista respondida. Onde `cxr_lavrado()(cid, ini)` é `None`, pergunte a `InsumosDoDono.dono` com `sem_motor=True`. Se continuar sem resposta, repita com os mesmos insumos e o espelho real. Conte `CADASTRO` como dono encontrado. `ESTRUTURA` é a resposta residual e o vigia mantém esse caso no beco. Preserve na partição as empresas guardadas, lista sem resposta, cobertura sem divergência e falha do motor. [app/escala/alimentacao.py:373](app/escala/alimentacao.py#L373) [app/ponto/services/cxr_na_lista.py:66](app/ponto/services/cxr_na_lista.py#L66) [app/ponto/services/cxr_na_lista.py:165](app/ponto/services/cxr_na_lista.py#L165) [app/chamados/services/vigia_fio.py:576](app/chamados/services/vigia_fio.py#L576) [app/chamados/services/vigia_fio.py:689](app/chamados/services/vigia_fio.py#L689) [app/ponto/management/commands/e6_oraculo.py:182](app/ponto/management/commands/e6_oraculo.py#L182)

## 13/12 19:12 · sessao db881ee5b563 · PAR-PELO-TURNO · verificador · origem=Code

RESUMO: vermelho | proximo: decidir o alcance da fatia, que tem zero caso medido elegível pelo horizonte | onde: x_aval.txt:2

### 1. Os oito casos medidos

Valores em minutos. As faixas estão na ordem HE50/HE100. As datas são de 2026. `x_casos_medidos.txt:2`–`:9` · `app/ponto/motor_calculo_v2.py:3308`

| Comp. | Emp. | Colab. | Dia | Previsto | Versão HE | Bases dos pares | Faixas por par → por jornada | Δ min | Fonte |
|---|---:|---|---|---:|---|---|---|---:|---|
| 08 | 2 | col278 | 24/07 | 420 | `None` | 132,7 + 300,9 | 0/0 → 13,5/0 | +13,5 | `x_casos_medidos.txt:2` |
| 08 | 2 | col442 | 19/08 | 720 | `None` | 130,3 + 659,3 | 0/0 → 69,6/0 | +69,6 | `x_casos_medidos.txt:3` |
| 09 | 2 | col570 | 22/08 | 720 | 1 | 712,4 + 718,1 | 0/0 → 120/590,5 | +710,5 | `x_casos_medidos.txt:4` |
| 09 | 2 | col820 | 03/09 | 660 | 1 | 151,4 + 660 + 0 | 0/0 → 120/31,4 | +151,4 | `x_casos_medidos.txt:5` |
| 09 | 3 | col876 | 13/09 | 660 | 1 | 668,4 + 240 | 0/0 → 120/100,4 | +220,4 | `x_casos_medidos.txt:6` |
| 10 | 2 | col599 | 16/10 | 660 | 4 | 335,7 + 337,7 | 0/0 → 13,4/0 | +13,4 | `x_casos_medidos.txt:7` |
| 10 | 2 | col788 | 30/09 | 420 | 4 | 57,4 + 1.018 | 120/418 → 120/475,4 | +57,4 | `x_casos_medidos.txt:8` |
| 10 | 2 | col992 | 16/10 | 660 | 4 | 485,2 + 656,3 | 0/0 → 120/301,5 | +421,5 | `x_casos_medidos.txt:9` |

A sonda comparou HE do **12x36** por par e por jornada em **113 dias com 2+ pares**, distribuídos em 26/33/31/16/7 nas comps. 08–12. Nas comps. **11 e 12**, examinou 16 e 7 dias, com **zero diferença** nessa comparação. Jornada estendida, noturno, corte por duração, banco, reflexo em DSR, efeito gravado e cobertura dos demais motores por essa sonda ficam [nao verificado]. `x_casos_medidos.txt:1`–`:12` · `app/docs/RELATO.md:3830`

### 2 e 5. Divergências que voltam ao Ronald

1. **A fatia fica só com aviso e prova histórica ou passa a cobrir uma classe de casos com evidência elegível desde 11/2026?** **A)** Fechar a entrega como aviso e prova histórica. **B)** Autorizar um recorte funcional por classe e medir essa classe desde 11. O objetivo restringe a fatia aos oito casos, e o veto deixa os oito na regra antiga. Efeito literal **08**: aviso ao DP de 83,1 min. **09**: gravado intacto, devido em memória na Pauta DP de 1.082,3 min. **10**: aviso ao DP de 492,3 min. **11 e 12**: zero caso medido com delta para a fatia. O recorte serve ao aviso histórico e deixa vazia a entrega funcional anunciada. `x_aval.txt:2`–`:3` · `x_casos_medidos.txt:10`–`:12` · `app/docs/RELATO.md:3682`–`:3683`, `:3830`

2. **A cura da HE do 12x36 fica no v6 da PAR ou segue em entrega própria?** **A)** Preservar no v6 o adendo HE-12X36-1212-1530 com C37. **B)** Transferir expressamente a entrega para **HE-12X36-DOIS-PARES**, com o mesmo horizonte e portões. O aval vigente exige versão nova desde 11, devido da 09 em memória, Pauta por rubrica e impacto de 09 e 11. A cópia já seleciona a versão 6 por competência e desconta o previsto uma vez por jornada no ramo novo. A sonda com zero delta em 11 e 12 não elimina essa obrigação. `app/docs/PROMPTS.md:3839`–`:3840` · `app/docs/BACKLOG.md:2426` · `app/ponto/services/cartorio.py:163` · `app/ponto/motor_calculo_v2.py:848`, `:3315`, `:3331` · `x_contrato_v5_2.md:190`

3. **A entrega da lei de 23/11 e do C9 fica no v6 para as classes que ela alcança ou segue em fatia própria antes do pouso?** **A)** Preservar essa entrega no v6, inclusive nos leitores exigidos pelo PAR-POUSO. **B)** Dar-lhe fatia explícita e condicionar o pouso à entrega. A lei de 23/11 mantém antecipação e prorrogação na jornada, preserva o separador de cada classe, troca o corte `previsto + 4 h` pelo sinal C9 e conserva o teto de 26 h. Os oito deltas de HE não medem essa classe. O PAR-POUSO é compatível com preservar 08–10 e avisar os cinco da 08/10. A volta geral à main precisa preservar também o C9 vindo do juiz do turno em todos os leitores, exigência que o PAR-POUSO mantém. `app/docs/PROMPTS.md:2852`, `:3667`, `:3859` · `app/docs/RELATO.md:133`, `:3682` · `app/docs/LEIS.md:146` · `x_aval.txt:2`

### 3 e 4. Contagem e a6

- **18** é a soma dos bloqueios dos laudos **A (11) + B (7)**. Nessa soma ficaram fora **C1–C5** e o segundo vermelho da suíte, o **riscado**. A triagem tira **A6/C1**, reúne **A11/B1/B2** e **B3/C3**, conta **C4** uma vez e acrescenta o riscado. O v6 deve classificar **os 19 itens da lista única**, mantendo as **oito linhas de fila** rastreáveis. `x_laudo_a.md:1` · `x_laudo_b.md:1` · `x_laudo_c.md:1` · `x_triagem.md:5`–`:7`, `:11`–`:40` [nao verificado]
- **a6 confere.** Na cópia, a troca confirmada pelos dois juízos vem primeiro. Sem ela, o ramo de feriado herda com vão `< 6 h`. No exemplo da troca, são **240 min em D e 240 em D+1**. A ordem coincide com a **L-132** e com o corte de herança do feriado. O laudo atribui a mesma ordem à main pelo diff anexado. A main atual, de forma independente, fica [nao verificado]. `app/ponto/motor_calculo_v2.py:2799`–`:2813` · `app/ponto/tests/test_par_pelo_turno_p1.py:442` · `app/docs/LEIS.md:155` · `app/docs/CORTES.md:658` · `x_laudo_a.md:17`

### 6. Donos e outros achados

- **HE e reflexo de DSR a menor por descontar o previsto em cada par** têm dono em **HE-12X36-DOIS-PARES**. O BACKLOG registra exposição na sombra de **25 dias/11 colabs na 09** e **12 dias/9 colabs na 11**. Exposição e delta financeiro são medidas distintas. O **noturno zerado em trecho fechado de turno aberto** tem dono em **NOTURNO-NAO-APURADO**. O **recorte do Partido de 43 min num par de 11** nasceu na PAR e fica na PAR, com retirada do delta ou cura segundo o recorte decidido. Gravação em produção dos demais defeitos dos laudos [nao verificado]. `app/docs/BACKLOG.md:2426`, `:2120` · `app/docs/RELATO.md:1426` · `app/docs/PROMPTS.md:3682` · `x_triagem.md:7`
- O veto à escrita **pela PAR** preserva o gravado deste pouso. Um veto **genérico** contrariaria a L-113, que admite recálculo fora da guarda, e a L-124, que preserva o tratamento de fato novo. A igualdade com a main em 4d/5 vale como controle de compatibilidade. A certificação continua pela bateria da regra, com DIFF de impacto. Lista existente ao DP, inteira verde e opus final são compatíveis com o rito conferido. `app/docs/LEIS.md:147`, `:159`–`:161` · `CLAUDE.md:163`–`:172` · `.claude/skills/dinheiro-e-exportacao/SKILL.md:30` · `.claude/skills/validacao-do-calculo/SKILL.md:14` · `.claude/skills/cura-e-selos/SKILL.md:44` · `x_aval.txt:3`–`:5`

## 13/12 19:11 · sessao b1a4e0f7aff5 · FILA-LIVRE · leitura · origem=Code

RESUMO: achado | bloqueia 6 | proximo: corrigir o classificador da causa parcial e fechar os recortes pendentes | onde: app/folha/causas.py:41

A entrada em **OBRA** está demonstrada para o diagnóstico de causa em `COBPARC-FUROS-LEITOR-PARCIAL`. Há também um caso corrigível para lista do DP em `RETRATADA-CONVERSA-E-REABRIR`. Os outros seis itens precisam medir o efeito que decidiria a entrada. Usei a cópia no diretório indicado, em leitura. A identidade Git do hash e a execução dos REDs estão [nao verificado]. (`CLAUDE.md:233–238`, `x1_medicao.txt:17–39`, `x1_medicao.txt:66–75`)

A sonda cobre as empresas visíveis em operação 2, 3 e 4, nas janelas de 10–12/2026. Conto dias como pares **colaborador × dia do turno**. Onde só existe `data_evento`, reporto referências. O mesmo PK pertence a uma empresa no snapshot do bloco. Para unir meses, uso o maior subtotal mensal de cada empresa como piso e a soma dos subtotais como teto. O total exato exige a união dos PKs. A sonda publica `universo vazio` separadamente e, se o bloco falha, não publica suas contagens parciais. (`x1_medicao.txt:3–125`, `x2_sonda.py`, `app/colaboradores/queries.py:78–87`, `app/colaboradores/models.py:319`, `app/chamados/services/vigia_fio.py:282–292`, `app/ponto/janelas.py:64–83`)

**Exportação.** O zero reportado nos recortes com dados é o cruzamento com **TXT vigente pelo K6**. Dinheiro errado já exportado está **[nao verificado] nos oito itens**. A prova exigiria ligar colaborador, competência e rubrica ao TXT efetivamente entregue, recuperar os fatos da época e comparar o valor entregue com o devido pela porta real em leitura. A L-113 rege fora da guarda e a DINHEIRO 2 rege dentro dela. O recorte pedido termina na conferência e na Pauta DP. (`app/folha/export.py:668–706`, `app/folha/haiku_export.py:76–101`, `app/docs/LEIS.md:160–161`, `.claude/skills/dinheiro-e-exportacao/SKILL.md:29–44`)

### 1. COBPARC-AUSENCIA-CALA-DOIS-JUIZES — FALTA MEDIR

- **Mediu a divergência dos leitores.** O universo tem **51 dias**, com ausência parcial vencedora para cobrança. A usa `ausencia_cobre` e B usa `_celula_furada`. Ficaram fora as integrais, as parciais que perderam a precedência e o efeito nas portas de emissão, lista e reabertura. A empresa 3 inteira e a empresa 4 em dezembro vieram vazias. `a_cala_b_sem_resposta` teve zero no universo publicado. Ainda há 16 dias sem qualquer rótulo de resultado, pois a sonda não publica todas as combinações de A/B. (`x1_medicao.txt:3–16`, `x2_sonda.py`, `app/ponto/turnos.py:2608–2655`, `app/chamados/services/materializacao.py:60–87`, `app/chamados/juizes.py:525–588`)
- **Contagem.** A cala e B acusa em **8–11 colaboradores, 12 dias**. Ambos calam em **5–8 colaboradores, 10 dias**, com **0** sob o predicado específico de prova apagada no rótulo de ausência. B cala e A não em **5–11 colaboradores, 13 dias**. A união de colaboradores desses ramos não sai das contagens. **0 dias em entregue** nos recortes publicados. (`x1_medicao.txt:3–16`, `app/chamados/juizes.py:506–588`, `app/folha/export.py:668`)
- **Lei e entrada.** A divergência é estrutural. O aval manda A ler `ausencia_explica_o_dia_inteiro`. Parcial sem horas segue para a lista de cadastro e o #23109 entregue segue para Pauta DP, com zero reabertura. Os **8–11** são exposição ao ramo que o ajuste de A pode mudar. Decide a união dos colaboradores cujo resultado **na porta** muda após as guardas de lista, emissão e reabertura. Para conferir dinheiro, falta demonstrar qual efeito atravessou essas guardas e chegou a uma rubrica entregue. (`app/docs/PROMPTS.md:1984`, `app/docs/CORTES.md:478`, `app/docs/LEIS.md:60,97,147`, `app/chamados/services/disputa_emissao.py:848–859,936–959,1961–2022`)

### 2. COBPARC-FUROS-LEITOR-PARCIAL — OBRA no classificador de causa

- **Mediu a causa diretamente.** Nas grades de 52 dias parciais carimbados, fora os isentos, a sonda mudou somente `tipo_dia` de uma linha por vez. O classificador omitiu dia previsto em **17–36 colaboradores, 52 dias**, omitiu furo nominal em **11–22 colaboradores, 23 dias**, e mudou a palavra da causa em **5–8 colaboradores, 8 dias**. Os grupos se sobrepõem. Houve **0 dias em entregue**. O recorte de causa veio vazio na empresa 3 e na empresa 4 em dezembro. Atas sem carimbo de parcial ficaram fora. (`x1_medicao.txt:17–39`, `x2_sonda.py`, `app/escala/services/leitor_celula.py:541–565`, `app/folha/causas.py:28–46`)
- **Emissão sem data ficou sem medida.** Os nove recortes vieram vazios. A sonda exige motivo datado sem texto com data e que o `ref` interno coincida com um dia parcial furado. Sem batida de referência resolvida pelo juiz, a disputa cai fora antes da contagem. O leitor ainda aceita somente `tipo_dia == 'trabalho'`. A sonda também não mede defasagem do `FuroDiario` gravado nem exercita `simular_dia` e `veredito_celula`. Os leitores principais de furos e indicadores já incluem o resto da parcial. (`x1_medicao.txt:17–39`, `x2_sonda.py`, `app/chamados/services/disputa_emissao.py:47–92,354–376`, `app/escala/services/furos_diarios.py:34–51`, `app/inteligencia/calculadores.py:42–73,141–159`, `app/ponto/services/simular_dia.py:11–23`, `app/ponto/services/veredito_celula.py:395–401`)
- **Lei, número decisório e dinheiro.** L-002, L-061 e L-099 mandam ler a mesma ata. O diagnóstico perde um furo nominal já apurado, em **10 colaboradores distintos só na empresa 2 em novembro**. Esse piso sozinho passa a entrada. A troca da palavra da causa, em 5–8 pessoas, é um efeito adicional. Os dados demonstram erro no diagnóstico calculado. Para provar erro financeiro, falta ligar esse diagnóstico a uma diferença em rubrica entregue. (`x1_medicao.txt:21`, `CLAUDE.md:233–238`, `app/docs/LEIS.md:60,97,124`, `app/folha/causas.py:39–46`, `app/ponto/services/fechamento.py:1323–1331`)
- **Menor diff.** Em `app/folha/causas.py:39–43`, incluir no conjunto `prev` o dia que `ausencia_parcial_cobra_o_resto` reconhece. Usar a projeção de `missing` da grade para o furo nominal. A ata é escrita pelo cartório e transportada pelo leitor da célula. O fechamento escreve `causa_espelho`, que alimenta a lista do fechamento e o Retrato. O diff fica no classificador e em `app/folha/tests/test_causas.py:62`. Padrão **Single Source of Truth**, com zero juiz novo. (`app/chamados/juizes.py:494–504`, `app/ponto/services/cartorio.py:801–802`, `app/escala/services/leitor_celula.py:173–203,558–565`, `app/ponto/services/fechamento.py:1323–1328,1363–1370,1413`, `app/ponto/services/fechamento_lista.py:126`, `app/folha/retrato_folha.py:1153–1174`, `app/docs/GLOSSARIO.md:11`)
- **REDs e mutantes.** Dia normal completo + parcial com saída descoberta e apagada, sem veredito de régua → **2 previstos, 1 furo, `falta_real`**. Mutante restaura o filtro só por `trabalho`. Dia normal completo + ausência integral → **1 previsto, 0 furos**. Mutante admite qualquer `ausencia`. Parcial com um marco dispensado e a outra ponta ainda pendente → **1 previsto, 0 furos**. Mutante conta lâmpada pendente sem marca como apagada. O último RED deve montar a grade a partir da ata, para observar a semântica de `missing` na origem. (`app/folha/causas.py:23–46,79–105`, `app/folha/tests/test_causas.py:62–79`, `app/ponto/services/cartorio.py:970–983`, `app/escala/services/leitor_celula.py:173–203`)
- **Arquivos em voo.** Os dois arquivos do diff ficam fora dos caminhos identificados na cópia para **PAR-PELO-TURNO**, **LOST-UPDATE-AUSENCIA**, **DP-LOTE-SEM-TRAVA**, **ESPURIA-TELA-RETRATADA-UM-JEITO**, **RC1-1-AUSENCIA-SEM-COMPROVANTE** e **O143**. Há vizinhança de leitura com a futura fatia de Retrato/PDF da PAR. A interseção com os diffs integrais fora da main está [nao verificado]. (`app/docs/BACKLOG.md:768,1592,2160,2268,2488,2665,3323–3325`)

### 3. E1-DUPLICATA-SOBRE-RETRATADA — FALTA MEDIR

- **Mediu o cruzamento no acervo publicável.** São **32 perguntas, 8–13 colaboradores, 21 referências e 0 dias do turno**, em 2 e 3, novembro e dezembro. Entre elas houve **0 duplicadas, 0 colisões 0053, 0 `admin_sem_ato` e 0 interseções**, com **0 referências em entregue**. Outubro e a empresa 4 vieram vazios. A sonda agrupa as retratadas antes de publicar, então uma irmã sem data pode marcar o grupo de uma linha com referência. Um grupo inteiro sem referência publicável desaparece da saída. Também ficam fora conversas, vias fora do fato e membros da chave que o leitor de retratadas exclui. A aplicação da migration no ambiente está [nao verificado]. (`x1_medicao.txt:40–65`, `x2_sonda.py`, `app/chamados/services/fio.py:2401–2425`, `app/chamados/migrations/0053_pergunta_unica_por_familia.py:24–46`)
- **Lei e entrada.** Pelo aval E1, tirar a retratada do fecho do fato é correto. A 0053 julga a chave do índice no horizonte e o dry exige um fecho com duas linhas. O backfill ainda pode gravar `SILENCIO` a partir de `sem_ato`. Falta lei para o mérito entre, por exemplo, duas linhas históricas da mesma retratada, uma respondida e outra só com carimbo legado. O **0** baixa a hipótese no acervo publicado. Para decidir o item inteiro, contar a união de colaboradores com grupo histórico duplicado ou elegível à escrita, tomando toda a chave e declarando um balde sem data. Para dinheiro, falta ligar grupo ou ato a uma rubrica efetivamente entregue. (`app/docs/PROMPTS.md:1986–1989`, `app/chamados/services/fio.py:2428–2436,2470–2508`, `app/chamados/management/commands/backfill_decisoes_pergunta.py:121–135,328–365`, `CLAUDE.md:233–238`)

### 4. RETRATADA-CONVERSA-E-REABRIR — CADASTRO/LISTA no caso medido

- **Mediu corrigibilidade.** A consulta pegou perguntas persistidas, respondidas com texto, data de referência e origem fora da apuração. Encontrou **1 colaborador, 1 referência, 0 dias do turno e 0 referências em entregue**, na empresa 2 em novembro. A linha é corrigível e tem `conversa=False`. Os outros oito recortes vieram vazios. Ficaram fora conversas sem FK de origem, tentativas de nascimento, linhas sem data e a chegada efetiva ao escritor por chamada direta. (`x1_medicao.txt:66–75`, `x2_sonda.py`, `app/ponto/turnos.py:3001–3028`, `app/chamados/juizes.py:1812–1821,1997–2001`)
- **Lei e entrada.** O aval exige recusa declarada `batida_retratada`. O chamador pode perder a origem no fallback para conversa, enquanto a seleção de correção admite a pergunta sem carimbo e o escritor pode fotografar e limpar a resposta. São caminhos de defeito. O **1** autoriza só listar o caso medido para conferência do DP. A frequência de nascimentos e das reaberturas que chegam à escrita fica [nao verificado]. Para subir a obra, medir a união dessas duas portas. Para dinheiro, falta provar a escrita, o efeito no fechamento e a rubrica entregue. (`app/docs/PROMPTS.md:1986`, `app/chamados/services/disputa_emissao.py:394–462,1696–1751`, `app/chamados/juizes.py:1729–1733`, `CLAUDE.md:233–238`)

### 5. JUSTIFICATIVA-ADMIN-FORA-DA-PORTA — FALTA MEDIR

- **Mediu sintomas das aprovadas.** Houve **405 dias de aprovadas**. São **0** sem autor ou instante e **0** com origem viva sem retenção nesse leitor. As origens vivas somam **5–7 colaboradores, 7 dias**, todos retidos pela guarda atual. **0 dias em entregue**. Dezembro veio vazio nas três empresas. O bloco não identifica quem mudou o status pelo Django Admin, o estado das guardas na hora da aprovação nem a invalidação do fechamento. Também não executa a cadeia inteira do encerramento. (`x1_medicao.txt:76–90`, `x2_sonda.py`, `app/ponto/admin.py:18–22`, `app/chamados/reconciliador.py:433–466`, `app/ponto/services/justificativa.py:37–68,225–273`)
- **Lei e entrada.** A retenção atual por irmã ou justificativa pendente é correta. A edição de aprovação pelo admin genérico é um escritor fora da porta, contra L-007 e o aval que põe aprovação e tentativa de encerrar origem no mesmo atomic. Decide o número de colaboradores com aprovação atribuível ao admin genérico e efeito de porta faltante, como invalidação ou encerramento que passaria pelas guardas. O zero dos sintomas publicados não mede essa procedência. Para dinheiro, falta comparar o fechamento que alcançou o TXT com o devido após a aprovação regular. (`app/docs/LEIS.md:65`, `app/docs/BACKLOG.md:952,1229`, `app/ponto/admin.py:18–22`, `app/ponto/services/justificativa.py:225–273`, `app/ponto/services/fechamento.py:871–881`)

### 6. REATAR-ESCREVE-EM-DIA-TRANCADO — FALTA MEDIR

- **Mediu tranca em candidatas, antes do ato.** São **2.919 órfãs reatáveis, 100–239 colaboradores e 906 dias**. Houve **0 colaboradores e 0 dias** com o dia da pergunta trancado nesse recorte. Houve um destino vivo derivado, de **1 colaborador e 1 dia**, destrancado. **0 dias em entregue**. A empresa 4 veio vazia e só a empresa 2 em novembro teve destino vivo no recorte. A sonda não percorreu HIST, `c1` e `c2` até as escritas. Um destino sem dia comprovado é enviado ao juiz como `None`, e a linha sem dia e sem referência sequer entra na publicação. (`x1_medicao.txt:91–115`, `x2_sonda.py`, `app/chamados/juizes.py:1161–1191`, `app/chamados/reconciliador.py:1842–1863,1890–2028`)
- **Lei e entrada.** L-051 e o corte posterior preservam a história e calam pela leitura da tranca, com retorno ao destrancar. O HIST legado ainda pode tentar costura e fecho, e o `c1` pode tentar carimbar quando C6 cala pela própria tranca. A cerca de competência entregue responde a outra pergunta. Decide o número de colaboradores que chegariam a carimbo, costura, reemissão ou fecho com tranca viva **no dia efetivo da escrita**, considerado o toque humano. Para dinheiro, falta alcançar a escrita e demonstrar que ela alterou uma rubrica entregue. (`app/docs/LEIS.md:94`, `app/docs/CORTES.md:379,523`, `app/docs/PROMPTS.md:1338`, `app/chamados/reconciliador.py:403–418,930–939,1947–2028`, `app/chamados/juizes.py:1161–1172`)

### 7. C6-TETO-MARCO-PENDENTE — FALTA MEDIR

- **O universo inteiro veio vazio.** O bloco só admite pergunta datada de marco, sem conversa, ligada a célula que acusa e tem pendência gravada. Só testa a borda do teto nas candidatas com a própria ponta pendente sem luz e já vivas em `AGORA`. Ficaram fora episódios cuja ata já mudou, células sem acusação, perguntas sem vínculo com célula e a própria porta do carimbo. **Colaboradores, dias e quantos em entregue [nao verificado].** (`x1_medicao.txt:116–124`, `x2_sonda.py`, `app/chamados/juizes.py:1039–1107,1630–1709`, `app/chamados/models.py:3764`)
- **Lei e entrada.** A ata mantém pendente como indeterminado. L-061 e o teto temporal exigem instante ou fato encerrado para tratar a ponta como prova. O C6 pode manter viva a pergunta pelo veredito acusador da célula, comportamento que tem teste explícito. A lacuna é a ação oferecida quando, por exemplo, a entrada já acusa e só a saída noturna perguntada ainda está antes do teto. Decide o número de colaboradores com **ação prematura apoiada nessa saída**. Para medir, observar ata, juiz e porta antes, no limite inclusivo e depois, com os fatos de cada instante. Para dinheiro, falta demonstrar que a ação passou e alterou uma rubrica do TXT. (`app/docs/LEIS.md:97`, `.claude/skills/ponto-e-escala/SKILL.md:11–12`, `app/docs/PROMPTS.md:1387`, `app/ponto/marcos.py:117–133`, `app/ponto/services/cartorio.py:925,970–983`, `app/chamados/tests/test_o261_pergunta_viva_teto.py:52–81`)

### 8. CXR-BECO-SEM-BATIDA-FORA-DA-LAVRA — FALTA MEDIR

- **O bloco falhou com `Exception`.** A etapa, a causa, os colaboradores, os dias e o cruzamento com entregue estão [nao verificado]. A busca pretendida parte de dia previsto e zero **batidas brutas na janela civil**, deixando fora quem tem só batida retratada ou uma marca em outro dia da mesma janela. Para o beco, usa `sem_porta` no universo de dias retidos do vigia. O censo explícito exclui empresas guardadas e pode registrar `sem_porta` por falta de resposta da lista. `limite=0` preserva as linhas `sem_porta`. (`x1_medicao.txt:125`, `x2_sonda.py`, `app/escala/alimentacao.py:373`, `app/ponto/turnos.py:3001–3028`, `app/chamados/services/vigia_fio.py:524–538,571–590,629–635,689–712`)
- **Lei e entrada.** A lavra hoje parte de `Batida`. O leitor distingue chave ausente (`None`) de chave coberta sem divergência (conjunto vazio). Preservar essa distinção é correto. L-040 e L-099 mandam lista/PDF comum e dono pela autoridade. Falta corte sobre ampliar a lavra para, por exemplo, um trabalhador previsto, sem batida na janela, retido e sem dono pelos demais insumos. Decide o número de colaboradores **em beco real** que ganham dono com leitura bem-sucedida do motor. A remedição precisa publicar o denominador, distinguir falha da lista e da lavra e contar a interseção entre beco e resposta do motor. Para dinheiro, falta demonstrar o efeito na retenção ou liberação e conferir a rubrica entregue. (`app/ponto/services/cxr_na_lista.py:47–79,111–148,165–185`, `app/ponto/management/commands/e6_oraculo.py:182–195`, `app/docs/LEIS.md:90,124`, `app/docs/CORTES.md:614`, `app/docs/PROMPTS.md:1978`)

| Item | Colaboradores | Dias | Veredito |
|---|---:|---:|---|
| COBPARC-AUSENCIA-CALA-DOIS-JUIZES | 8–11 em A cala/B acusa | 12 nesse ramo | FALTA MEDIR · `x1_medicao.txt:3–16` |
| COBPARC-FUROS-LEITOR-PARCIAL | 17–36 com previsto omitido, 11–22 com furo nominal omitido | 52 com previsto omitido, 23 com furo nominal omitido | OBRA na causa · `x1_medicao.txt:17–39` |
| E1-DUPLICATA-SOBRE-RETRATADA | 0 no cruzamento publicado, 8–13 no universo publicado | 0 dias de turno, 21 referências no universo | FALTA MEDIR · `x1_medicao.txt:40–65` | [nao verificado]
| RETRATADA-CONVERSA-E-REABRIR | 1 corrigível | 0 dias de turno, 1 referência | CADASTRO/LISTA no caso medido · `x1_medicao.txt:66–75` |
| JUSTIFICATIVA-ADMIN-FORA-DA-PORTA | 0 nos sintomas de quebra, 5–7 com origem viva retida | 0 nos sintomas de quebra, 7 com retenção | FALTA MEDIR · `x1_medicao.txt:76–90` |
| REATAR-ESCREVE-EM-DIA-TRANCADO | 0 com tranca nos dias testados, escritas [nao verificado] | 0 trancados nos dias testados, escritas [nao verificado] | FALTA MEDIR · `x1_medicao.txt:91–115` |
| C6-TETO-MARCO-PENDENTE | [nao verificado] | [nao verificado] | FALTA MEDIR · `x1_medicao.txt:116–124` |
| CXR-BECO-SEM-BATIDA-FORA-DA-LAVRA | [nao verificado] | [nao verificado] | FALTA MEDIR · `x1_medicao.txt:125` |

## 13/12 19:09 · sessao 52f91a450dbf · ACORDA-NA-PORTA-USO · leitura · origem=Code

RESUMO: vermelho | proximo: reproduzir o timeout parcial e corrigir a leitura no forno do selo | onde: bin/tests/test_censo_antes_da_vaga.sh:536

1. **Selo e protocolo.** O selo é `test_censo_antes_da_vaga.sh`, da obra `SELOS-CANON-I1`. O executor é o **forno**, um Python persistente por lote. Ele atende o CLI no controle e nos mutantes e também recebe operações `:mao`. O canal `0` é o padrão das chamadas em série. A mensagem `EXECUTOR (forno)` sai do Bash, em `_forno_cai`. [bin/tests/test_censo_antes_da_vaga.sh:219](/home/ronald/codex_ws/5bf732d9653ad14ecad911d94f7672e23c5177f4/bin/tests/test_censo_antes_da_vaga.sh:219), [bin/tests/test_censo_antes_da_vaga.sh:346](/home/ronald/codex_ws/5bf732d9653ad14ecad911d94f7672e23c5177f4/bin/tests/test_censo_antes_da_vaga.sh:346), [bin/tests/test_censo_antes_da_vaga.sh:506](/home/ronald/codex_ws/5bf732d9653ad14ecad911d94f7672e23c5177f4/bin/tests/test_censo_antes_da_vaga.sh:506), [app/docs/BACKLOG.md:812](/home/ronald/codex_ws/5bf732d9653ad14ecad911d94f7672e23c5177f4/app/docs/BACKLOG.md:812)

   `_pede` incrementa o contador do canal, monta a senha `0.40`, grava o pedido com campos separados por NUL e manda o byte `0` no FIFO de pedidos. O Python abre o arquivo do canal, exige a próxima senha exata e devolve `senha rc\n` no FIFO do canal. Para o CLI, devolve após colher o filho. `0.40` é **canal 0, pedido 40**. `.40` é o `id` que o Bash leu, compatível com a mesma senha sem o primeiro byte. Como a mensagem saiu depois da validação do `rc`, o restante da linha ainda continha um `rc` numérico. O log prova a divergência textual. A chegada de uma resposta de outro pedido e os argumentos exatos do pedido 40 ficam [nao verificado]. [bin/tests/test_censo_antes_da_vaga.sh:409](/home/ronald/codex_ws/5bf732d9653ad14ecad911d94f7672e23c5177f4/bin/tests/test_censo_antes_da_vaga.sh:409), [bin/tests/test_censo_antes_da_vaga.sh:439](/home/ronald/codex_ws/5bf732d9653ad14ecad911d94f7672e23c5177f4/bin/tests/test_censo_antes_da_vaga.sh:439), [bin/tests/test_censo_antes_da_vaga.sh:529](/home/ronald/codex_ws/5bf732d9653ad14ecad911d94f7672e23c5177f4/bin/tests/test_censo_antes_da_vaga.sh:529)

2. **Origem e duplicação.** Pelo diff fornecido em x3, o selo e seu forno já vinham da base. A alteração da `.claude/skills/codex-e-agentes/SKILL.md` aparece em x1 como o motivo para acionar a bateria de host, que percorre os `test_*.sh` da candidata. O bloco em x1 é da **mesma execução, impressa duas vezes**. O seletor escreve em `.porque`, `suite.sh` imprime esse arquivo ao falhar e `volta_intermediaria.sh` imprime o mesmo arquivo ao retomar. A comparação independente com o pai e a reprodução nele ficam [nao verificado]. [bin/suite_impacto.py:199](/home/ronald/codex_ws/5bf732d9653ad14ecad911d94f7672e23c5177f4/bin/suite_impacto.py:199), [bin/suite_impacto.py:296](/home/ronald/codex_ws/5bf732d9653ad14ecad911d94f7672e23c5177f4/bin/suite_impacto.py:296), [bin/suite_impacto_host.sh:5](/home/ronald/codex_ws/5bf732d9653ad14ecad911d94f7672e23c5177f4/bin/suite_impacto_host.sh:5), [bin/suite.sh:272](/home/ronald/codex_ws/5bf732d9653ad14ecad911d94f7672e23c5177f4/bin/suite.sh:272), [bin/volta_intermediaria.sh:44](/home/ronald/codex_ws/5bf732d9653ad14ecad911d94f7672e23c5177f4/bin/volta_intermediaria.sh:44)

3. **Corrida.** A janela está em `read -r -t 1 id rc`. Se a leitura consumir `0` e vencer antes do `\n`, o laço repete o `read` sem guardar o fragmento. A tentativa seguinte lê `.40` e o `rc`, e a comparação derruba o executor. Essa sequência depende do instante em que vence o prazo de 1 segundo e é possível com um único leitor, mesmo com a resposta escrita em um só `os.write`. O instante exato do corte, a carga do host e a contribuição do paralelismo naquela rodada ficam [nao verificado]. [bin/tests/test_censo_antes_da_vaga.sh:409](/home/ronald/codex_ws/5bf732d9653ad14ecad911d94f7672e23c5177f4/bin/tests/test_censo_antes_da_vaga.sh:409), [bin/tests/test_censo_antes_da_vaga.sh:536](/home/ronald/codex_ws/5bf732d9653ad14ecad911d94f7672e23c5177f4/bin/tests/test_censo_antes_da_vaga.sh:536)

4. **Cura mínima na origem.** Em `_pede`, ler com `IFS= read -r -t 1` para uma variável de fragmento, acumular os bytes devolvidos a cada tentativa e só separar `id` e `rc` ao completar a linha. Manter o limite de espera, a checagem de vida do forno e a validação da senha. O arquivo é da `SELOS-CANON-I1` e cai na `JUIZ-FECHADA` porque o selo nomeia `disjuntor.py`, `hook_stop_fila1.py` e `codex_pergunta.sh`. [bin/tests/test_censo_antes_da_vaga.sh:536](/home/ronald/codex_ws/5bf732d9653ad14ecad911d94f7672e23c5177f4/bin/tests/test_censo_antes_da_vaga.sh:536), [bin/tests/test_censo_antes_da_vaga.sh:25](/home/ronald/codex_ws/5bf732d9653ad14ecad911d94f7672e23c5177f4/bin/tests/test_censo_antes_da_vaga.sh:25), [bin/codex_pergunta.sh:312](/home/ronald/codex_ws/5bf732d9653ad14ecad911d94f7672e23c5177f4/bin/codex_pergunta.sh:312), [app/docs/BACKLOG.md:812](/home/ronald/codex_ws/5bf732d9653ad14ecad911d94f7672e23c5177f4/app/docs/BACKLOG.md:812)

5. **RED e mutante.** Exercitar `_pede` no canal 0 com contador em `39`. Usar uma barreira para forçar a primeira leitura a consumir `0` e devolver timeout com esse fragmento. Só então liberar `.40 0\n`. O código atual deve emitir o erro de senha e sair `1`. Com a cura, deve aceitar `0.40` e pôr `0` em `_PRC`. O mutante descarta o fragmento quando a leitura vence e deve reproduzir a mesma queda. `SO_CASOS` sozinho passa ao largo desse teste, pois sai antes de acender o forno. Execução do RED [nao verificado]. [bin/tests/test_censo_antes_da_vaga.sh:529](/home/ronald/codex_ws/5bf732d9653ad14ecad911d94f7672e23c5177f4/bin/tests/test_censo_antes_da_vaga.sh:529), [bin/tests/test_censo_antes_da_vaga.sh:2201](/home/ronald/codex_ws/5bf732d9653ad14ecad911d94f7672e23c5177f4/bin/tests/test_censo_antes_da_vaga.sh:2201)

6. **Unidades sem julgamento.** Só a unidade 14, `controle casos_linha`. `_forno_cai` remove `forno.vale` e sai `1`. Se a falha veio de um subshell, `_familia` propaga a queda ao ver a marca ausente. O lote 3 sai antes de fechar a unidade e publicar sua declaração final. O pai registra essas duas falhas, a falta do recibo da unidade 14 e a anti-vacuidade. Em x1, as outras 183 unidades têm recibo correspondente. Os `mutante … VERMELHO` são quedas esperadas dos mutantes. [bin/tests/test_censo_antes_da_vaga.sh:140](/home/ronald/codex_ws/5bf732d9653ad14ecad911d94f7672e23c5177f4/bin/tests/test_censo_antes_da_vaga.sh:140), [bin/tests/test_censo_antes_da_vaga.sh:516](/home/ronald/codex_ws/5bf732d9653ad14ecad911d94f7672e23c5177f4/bin/tests/test_censo_antes_da_vaga.sh:516), [bin/tests/test_censo_antes_da_vaga.sh:2195](/home/ronald/codex_ws/5bf732d9653ad14ecad911d94f7672e23c5177f4/bin/tests/test_censo_antes_da_vaga.sh:2195), [bin/tests/test_censo_antes_da_vaga.sh:2225](/home/ronald/codex_ws/5bf732d9653ad14ecad911d94f7672e23c5177f4/bin/tests/test_censo_antes_da_vaga.sh:2225), [bin/tests/test_censo_antes_da_vaga.sh:2243](/home/ronald/codex_ws/5bf732d9653ad14ecad911d94f7672e23c5177f4/bin/tests/test_censo_antes_da_vaga.sh:2243), [bin/tests/test_censo_antes_da_vaga.sh:2557](/home/ronald/codex_ws/5bf732d9653ad14ecad911d94f7672e23c5177f4/bin/tests/test_censo_antes_da_vaga.sh:2557)

## 13/12 19:07 · sessao 6bac1f197eed · PAR-PELO-TURNO · construtor · origem=Code

RESUMO: bloqueia 6 | proximo: anexar o aval explícito do Ronald para editar o motor | onde: CLAUDE.md:119

O item 1 do aval está atendido pelo material fornecido. O recibo identifica a execução isolada da he_c32, com 20.286 testes, 79 erros e 82 falhas. Os tracebacks, a triagem por origem e o contrato v5.2 completam a prova. A conferência independente da execução fica [nao verificado]. `x_aval.txt:1` · `x_recibo_he_c32.txt:3` · `x_tracebacks_he_c32.txt:1` · `x_triagem_he_c32.md:3` · `x_contrato_v5_2.md:1` [nao verificado]

Apliquei as curas **1, 2, 8, 16 e 19**. Os itens **3, 4, 5, 6, 7 e 9** têm testes escritos na c43 e aguardam o aval específico da zona inviolável. O laudo menciona `x_aval_motor_2130.txt`, cujo teor não consta dos anexos. `CLAUDE.md:119` · `x_laudo_a.md:43` · `app/ponto/tests/test_par_pelo_turno_he_c43.py:158`

| Nº | Causa, cura e leitores |
|---|---|
| **1** | O envelope de um bloco escapava da associação com o fragmento contido. O adaptador registra todos os envelopes fechados e veta o fragmento quando o envelope recebe crédito. A sonda mensal ficou com `1/4`, **825 min**, HE zero e uma antecipação de **75 min**. O mensal e o DiaPago leem a seleção. `app/ponto/adaptador_motor.py:137` · `app/ponto/adaptador_motor.py:179` · `app/ponto/motor_calculo_v2.py:2707` · `app/ponto/services/dia_pago.py:213` · `app/ponto/tests/test_par_pelo_turno_he_c43.py:95` |
| **2** | O fecho procurava a última marca num turno isolado e levantava `StopIteration` quando ela já estava no próprio turno. O juiz fecha ali e conserva a pausa posicional. A sonda deu `1/4`, pausa `2/3` e **270 − 15 = 255 min**. O realizado e o adaptador leem o mesmo fecho. `app/ponto/turnos.py:716` · `app/ponto/turnos.py:793` · `app/ponto/turnos.py:1561` · `app/ponto/adaptador_motor.py:129` · `app/ponto/tests/test_par_pelo_turno_he_c43.py:128` |
| **3** | Pendente. O Intermitente herda o ramo que repõe a saída bruta no C9. O RED cobra **720 min e 30 de recorte** no C32 e separação quando **975 > 960** no DNA. Mensal e lavra leem essa geometria. `app/ponto/motor_calculo_v2.py:3221` · `app/ponto/motor_calculo_v2.py:3980` · `app/ponto/services/dia_pago.py:213` · `app/ponto/tests/test_par_pelo_turno_he_c43.py:158` |
| **4** | Pendente. O ramo antigo do 12x36 usa a cauda autorizada como piso de HE. Em outubro, **240 trabalhados < 480 previstos** dá HE zero, mesmo com 30 min de cauda autorizada. A fábrica fornece a versão e o DiaPago lê a rubrica. `app/ponto/motor_calculo_v2.py:3297` · `app/core/regua_cct.py:462` · `app/ponto/services/dia_pago.py:221` · `app/ponto/tests/test_par_pelo_turno_he_c43.py:187` |
| **5** | Pendente. O escritor diário lança todo o excedente no último par. O RED cobra HE **60/30** e contribuição ao banco **480/0**, mantendo HE total de **90 min**. O split noturno e o banco leem a rubrica de cada par. `app/ponto/motor_calculo_v2.py:1183` · `app/ponto/motor_calculo_v2.py:1205` · `app/ponto/motor_calculo_v2.py:3175` · `app/ponto/tests/test_par_pelo_turno_he_c43.py:208` |
| **6** | Pendente. A foto nasce dentro do motor da fatia, após o primeiro juiz da virada. O RED grava o `sim` durante o primeiro juiz e cobra **T240/HE0/G30** na primeira passagem e **T270/HE30/G0** na seguinte. A mesma foto ainda precisa chegar às fatias e ao O85. `app/ponto/services/fechamento.py:372` · `app/ponto/services/fechamento.py:1053` · `app/ponto/motor_calculo_v2.py:2662` · `app/ponto/tests/test_par_pelo_turno_he_c43.py:230` |
| **7** | Pendente. A segunda passada do Comercial ignora a falha de HE na guarda semanal. O RED cobra zero DSR novo na semana desconhecida e um DSR OK na semana sadia. O fechamento lê esses contadores. `app/ponto/motor_calculo_v2.py:3072` · `app/ponto/motor_calculo_v2.py:3885` · `app/ponto/services/fechamento.py:1211` · `app/ponto/tests/test_par_pelo_turno_he_c43.py:264` |
| **8** | Os avisos do segundo motor eram descartados. O O85 agora agrega os avisos dos dias órfãos, deduplica e entrega o resultado antes da decisão de preservar o mensal e a lavra. A sonda conferiu a agregação. A preservação pelo escritor ficou [nao verificado]. `app/ponto/services/fechamento.py:1057` · `app/ponto/services/fechamento.py:1095` · `app/ponto/services/fechamento.py:1211` · `app/ponto/tests/test_par_pelo_turno_he_c43.py:295` |
| **9** | Pendente. A busca da empresa pode falhar antes do savepoint da foto. O RED escrito cobre o vínculo sem cache pela chamada avulsa. Ainda falta a prova dessa falha pelas portas do espelho e do fechamento. Os leitores são C9, dia sem previsto e janela. `app/ponto/motor_calculo_v2.py:1608` · `app/ponto/motor_calculo_v2.py:1671` · `app/ponto/motor_calculo_v2.py:1732` · `app/ponto/motor_calculo_v2.py:1837` · `app/ponto/tests/test_par_pelo_turno_he_c43.py:350` |
| **16** | O montador publicava a identidade na célula e o cartório a copiava para a ata. Retirei a chave dos dois escritores e dos selos que a cobravam. A sonda confirmou as **seis chaves** da célula, a forma legada da lâmpada e a identidade interna do par. O fuzz segue com a asserção original. `app/escala/utils.py:315` · `app/ponto/services/cartorio.py:634` · `app/ponto/turnos.py:56` · `app/escala/tests/test_grade_fuzz.py:96` · `app/ponto/tests/test_par_pelo_turno_he_c43.py:383` |
| **19** | O teste comparava o dicionário inteiro do aviso. Agora compara `hora`, `marco`, `minutos` e `sentido`. A sonda aceitou `04:06 / 04:00 / 6 / depois` com os campos adicionais, e a assertiva antiga falhou. As asserções de tela continuam iguais. `app/colaboradores/tests/test_relogio_riscado_calendario.py:155` · `app/ponto/services/espelho.py:737` |

**Mutantes das curas aplicadas.** Cada comando, executado separadamente a partir da raiz da cópia, reverte só a cura indicada. Conferi os cinco com `git apply --check -R`. As sondas dos itens 1 e 2 falharam pelo crédito duplicado e pelo `StopIteration`, respectivamente. A execução dos REDs pela porta com Django fica [nao verificado]. `app/ponto/tests/test_par_pelo_turno_he_c43.py:6` · `app/ponto/tests/test_par_pelo_turno_he_c43.py:95`

```bash
# 1 — volta a exigir mais de um bloco para associar a proposta contida
git diff -- app/ponto/adaptador_motor.py | git apply -R
# 2 — volta a exigir outro turno unitário para a última marca
git diff -- app/ponto/turnos.py | git apply -R
# 8 — volta a decidir a preservação com os avisos da primeira passada
git diff -- app/ponto/services/fechamento.py | git apply -R
# 16 — recoloca identidade na célula e na lâmpada
git diff -- app/escala/utils.py app/ponto/services/cartorio.py | git apply -R
# 19 — restaura a igualdade do dicionário inteiro
git diff -- app/colaboradores/tests/test_relogio_riscado_calendario.py | git apply -R
```

**Verificação local.** `git diff --check` e a análise sintática dos dez arquivos passaram. Os nove testes da c31 e c42 passaram em memória, com as fronteiras de Django substituídas. A execução da c43 pela porta de registro, mensal e lavra parou na importação de `django.test`. Suíte, RED-CERTO pela porta, impacto na frota e certificação ficam [nao verificado]. `app/ponto/tests/test_par_pelo_turno_he_c31.py:12` · `app/ponto/tests/test_par_pelo_turno_he_c42.py:15` · `app/ponto/tests/test_par_pelo_turno_he_c43.py:6`

**Próxima volta.** Ficam os nº **10 a 15, 17 e 18**. O nº 16 remove a chave nova da ata, resolvendo essa parte do nº 10. O nº 8 faz os avisos do O85 chegarem também à condição que pode omitir a linha do devido no nº 15. A paridade da escrita em exportada e os efeitos nos demais itens adiados ficam [nao verificado]. `x_triagem.md:1` · `app/ponto/services/cartorio.py:734` · `app/ponto/services/fechamento.py:1095` · `app/ponto/services/fechamento.py:1430`

## 13/12 18:52 · sessao a098696ed376 · PAR-PELO-TURNO · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: anexar a seção TRACEBACKS com os 161 blocos da he_c32 | onde: x_indice_vermelhos_he_c32.txt:1

O recibo registra o SHA `3e7a96c313caaf4be6ab0d58173a2401263694ea`, a cópia dedicada limpa ao fim e a suíte inteira com 20.286 testes, 82 falhas e 79 erros. A triagem registra que recebeu os 161 tracebacks e os agrupou por exceção e arquivo:linha. O contrato v5.2 está anexado. `x_recibo_he_c32.txt:3` · `x_recibo_he_c32.txt:5` · `x_triagem_he_c32.md:3` · `x_contrato_v5_2.md:1`

Falta a prova conferível do item 1(a). O índice traz os grupos, o caminho e o SHA-256 do arquivo completo, mas declara que a seção com os 161 tracebacks ficou fora do anexo. A conferência de cada traceback fica **[nao verificado]**. Parei antes de editar arquivos ou rodar testes. `x_indice_vermelhos_he_c32.txt:1` · `x_triagem.md`, §7, passo 1 · `x_aval.txt:1` [nao verificado]

## 13/12 18:51 · sessao 3b042845a521 · PAR-PELO-TURNO · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: decidir o alcance do veto da PAR no recálculo futuro e provar a escrita pela porta real | onde: app/ponto/services/fechamento.py:978

1. **Lei que vale.** A L-092 (27/09/2026) congelava o gravado. A L-095 (28/09) exige escritor único e versão nova com DIFF por rubrica para mudar regra. A L-113 (07/10) revogou a recusa genérica e a Pauta como pré-condição. Os dois avais de 25/11 fizeram a L-113 prevalecer fora da guarda. O GUARDA-10-B deixou só 09/2026. A hierarquia é lei viva > corte > dossiê/BACKLOG/brief. Corte literal vale nos seus limites. `app/docs/LEIS.md:115,127,160–161` · `app/docs/BACKLOG.md:2149` · `x_avais_2207_0015_0115.txt:3` · `CLAUDE.md:196–202`

2. **Recálculo pedido fora da guarda: permitido com condições.** Vale a regra certificada e vigente para a competência, com trilha de quem fez e aviso ao DP com os dois números quando houver mudança. A lei exige DIFF publicado antes de ato de frota. O ESPELHO-ONLINE (03/12) dispensa impacto prévio como portão de pouso e manda lista ao DP no ato, sem TXT de reposição. Se houver reemissão própria, o anterior fica intacto. A cópia tem `WARNING`, Pauta antes/depois quando muda o mensal e porta separada de reemissão. O comando aceita motivo vazio apesar da ajuda e do CONFERE-0115 (11/12), e o POST chama sem motivo. Identificação do solicitante na trilha genérica e publicação do DIFF [nao verificado]. `app/docs/LEIS.md:138,147,160–161` · `app/docs/CORTES.md:663` · `.claude/skills/dinheiro-e-exportacao/SKILL.md:25–33` · `app/ponto/services/fechamento.py:625–636,743–751,1574–1575` · `app/folha/management/commands/regerar_txt_dominio.py:136–146` · `x_avais_2207_0015_0115.txt:3` · `app/ponto/management/commands/recalcular_fechamento.py:87–88,127–132` · `app/ponto/views.py:1276`

3. **“Tocar exportada”.** PAR-POUSO (12/12) manda manter 08 e 10 na regra antiga, preservar o gravado de 08/09/10 no pouso e avisar o DP sobre cinco colaboradores. O aval e o v5.2 (13/12) vedam tocar exportada. A EMENDA-V3 (12/12) bloqueia por achado e manda bloquear na dúvida. Esses textos cobrem a escrita da obra e **não dizem expressamente** se o veto alcança o efeito do código novo num pedido futuro. `app/docs/PROMPTS.md:3859` · `app/docs/BACKLOG.md:2001` · `x_aval.txt:1` · `x_contrato_v5_2.md:14,238` · `x_emenda_v3.txt:1`

4. **Guarda e vigência.** O recálculo genérico barra a escrita da 09 para empresa com TXT vigente, reconfere na transação e devolve o gravado na leitura comum. A vigência é outra decisão: o corte HE-12X36 de 12/12 usa `versao_para` pela competência da jornada. A cópia seleciona HE por jornada com múltiplos pares desde 11/2026 e por par antes. O ramo antigo ainda aplica o piso da cauda autorizada. Há seleção da versão de HE, mas a apuração da PAR é compartilhada. A paridade integral com a main [nao verificado]. `app/ponto/services/fechamento.py:39–49,778–789,978,1103–1113,1927–1931` · `app/folha/export.py:665–672` · `app/docs/PROMPTS.md:3840` · `app/ponto/services/cartorio.py:163–165,286–307` · `app/core/regua_cct.py:437–439,462,484` · `app/ponto/motor_calculo_v2.py:3297–3306,3331–3337`

5. **Aviso sem resposta: sim, pode haver mensal parcial com dia e ajuste antigos.** A exportada pula a retenção do mensal. Com dia conhecido, `DiaPago` conserva a linha e o ajuste. Sem data e sem outro dia retido, essa proteção fica vazia. Conservar a lavra antiga é correto. Publicar o parcial como novo total oficial incoerente com ela é defeito por si. A menor cura é reaproveitar `preservar_lavra` para qualquer `VereditoAusente`, manter os valores e mandar motivo, batidas e escala à lista existente do DP. `app/ponto/services/fechamento.py:983–989,1195–1205,1394–1402,1439,1505` · `app/ponto/services/dia_pago.py:202–203,390–419` · `app/docs/LEIS.md:115,159` · `x_aval.txt:1`

6. **Para baixar o nº 10.** Corrigir a escrita parcial e provar pelas portas reais, em banco de teste, a guarda da 09, a regra antiga de 08/10 e o resultado autorizado de mensal, DiaPago, ajuste, ata, retrato, Pauta e TXT. O veto da PAR não se resolve só com a cura do aviso. A pergunta é: **com os mesmos insumos, um pedido futuro numa exportada fora da guarda e dentro da vigência pode gravar a regra nova da PAR?** A L-092/DINHEIRO 2 só congela a guardada. A L-113/ESPELHO-ONLINE abre a porta geral, sem interpretar o veto da PAR. A L-095/L-124 define versão e horizonte, sem decidir essa autorização. Aval, contrato e emenda vedam o toque sem definir o alcance futuro. **A)** Usar a versão vigente, com trilha e aviso. Custo: reconciliar diferenças com o DP. **B)** Preservar o caminho anterior nessas escritas, desde antes do juiz. Custo: manter esse caminho ou recortar a entrega. Via legada integral selecionável e gravação efetiva em produção [nao verificado]. `app/docs/LEIS.md:115,147,159–161` · `app/docs/CORTES.md:663` · `x_aval.txt:1` · `x_contrato_v5_2.md:14,238` · `x_emenda_v3.txt:1` · `app/ponto/services/fechamento.py:977–989` · `app/ponto/services/cartorio.py:751,2191` · `app/folha/management/commands/lavrar_retrato_folha.py:77`

## 13/12 18:50 · sessao 7ca229ae4364 · PAR-PELO-TURNO · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: anexar o recibo isolado da he_c32 com os tracebacks e a triagem por origem, ou registrar a dispensa expressa de Ronald | onde: x_aval.txt:1

A construção da he_c43 ficou bloqueada pelo item 1 do aval. O recibo fornecido cobre a he_c42, SHA `78d23fccc412f804f782baa2f6c72ff38ca0381e`, com 3.931 testes e dois vermelhos. A triagem registra a medição isolada da he_c32 como [nao verificado]. `x_aval.txt:1` · `x_vizinhos.txt:2` · `x_vizinhos.txt:26` · `x_triagem.md`, §7, item 1.

A cópia estava no SHA solicitado e terminou sem alterações. As 12 fontes existentes do escopo passaram em `ast.parse`. Os selos c32 e c42 pararam na importação por falta de `django.test`. Curas, REDs, mutantes e suíte integral ficam [nao verificado]. `app/ponto/tests/test_par_pelo_turno_he_c32.py:6` · `app/ponto/tests/test_par_pelo_turno_he_c42.py:7`.

Para a próxima volta, a leitura confirmou duas interseções com o nº 10. A cura 16 retiraria da ata a chave apontada no laudo, e a cura 4 eliminaria o vetor específico de HE30 na versão antiga do 12x36. A paridade das demais escritas de competência entregue e os efeitos sobre os nº 11–15, 17 e 18 ficam [nao verificado]. `app/ponto/services/cartorio.py:751` · `app/ponto/motor_calculo_v2.py:3297` · `app/ponto/services/fechamento.py:989` · `app/ponto/services/fechamento.py:1505`.

## 13/12 18:45 · sessao 8e577f88bedb · O143 · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: Code rodar a matriz O143 e decidir a allowlist da lavra no selo D11 | onde: app/chamados/tests/test_juiz_pauta_cadastro_sem_turno.py:25

Implementei a **C14 — Batida sem vínculo** e a pauta ao DP na cópia da O143. O bloqueio constatado é o selo que autoriza a fábrica de pauta a ser chamada apenas por `perguntar_pela_celula`. A D6 acrescenta a lavra como chamador da mesma porta. Na execução isolada do selo, essa foi a única falha em 14 casos. O selo ficou sem edição. `app/escala/services/cadastro_realidade.py:136` · `app/escala/management/commands/lavrar_previsto_cego.py:77` · `app/chamados/tests/test_juiz_pauta_cadastro_sem_turno.py:25,153,260`

### Decisões

| Decisão | Entrega |
|---|---|
| D1 | A carga atribui cada PK ao dia do turno e resolve o vínculo desse dia. O oráculo recebe `sem_vinculo_no_dia=True`. Uma marca apurável basta. `app/escala/services/previsto_cego.py:144` · `app/ponto/turnos.py:3389` · `app/ponto/management/commands/e6_oraculo.py:98` |
| D2 | A medida usa a competência corrente e as duas anteriores. Tranca e entrega são verificadas por competência. O lote exclui empresa inativa, isento, desligado e afastado na data da lavra. O afastamento usa o lote de `afastamentos_no_dia` com efeito `cobranca` e a guarda de situação usada por `afastado_na_batida`. `app/escala/services/previsto_cego.py:117,188` · `app/ponto/services/afastado_avisa.py:20` · `app/ponto/turnos.py:2848` |
| D3 | O detalhe do snapshot inclui `batida_sem_vinculo` com colaboradores, dias e lista inteira. O C3 mantém sua janela, seu mínimo de duas batidas e suas contas. O teste de consultas cobre o lote O143 com colaboradores cobertos e descobertos. O C3 legado ainda pode consultar célula e folga por dia quando há par e vínculo. `app/escala/services/previsto_cego.py:193,224,264` · `app/escala/tests/test_o143_batida_sem_vinculo.py:331` · `app/escala/utils.py:2417` · `app/escala/models.py:1208,1391` |
| D4 | `ultimo_lavrado()` entrega o payload legado. O leitor nominal pede `incluir_nominal=True`. A amostra legada do C3 conserva seus campos, inclusive o nome quando presente. `app/escala/services/previsto_cego.py:234,272` · `app/api/views_mensageria.py:646` |
| D5 | A C14 leva data, dono, detalhe e ação **Conferir vínculo** à lista, ao HTML e ao PDF. Aplica o recorte da empresa lavrada e da empresa visível na lista. Em conflito de assinaturas do mesmo dia, usa o dono lavrado pela C14, seguindo a precedência que o oráculo dá à falta de vínculo. A pauta viva deixa a C14 visível. A ausência de snapshot conserva `sem_medida`. `app/escala/services/cadastro_realidade.py:704,763,1060,1123,1227,1266` · `app/escala/services/previsto_cego.py:278` · `app/templates/escala/cadastro_x_realidade.html:18,31` |
| D6 | O `--apply` grava o snapshot antes da entrega. A lavra percorre os dias em ordem e usa a trava, o juiz de entrega e a porta existentes. O dry informa quantas pautas nasceriam. `app/escala/management/commands/lavrar_previsto_cego.py:34,55` · `app/chamados/services/fabrica_da_celula.py:321,371` |
| D7 | A pauta O143 usa o texto do brief e a mesma data no texto e em `prazo`. O seletor reconhece os dois prefixos entre vivas e encerradas. O texto legado foi preservado. `app/chamados/services/fabrica_da_celula.py:305,309,321,376` |
| D8 | O prazo é o fim da competência do dia mais `PRAZO_DEPOIS_DO_FIM`. Quando esse vencimento passou, vale a data da lavra. `app/escala/management/commands/lavrar_previsto_cego.py:62,75` · `app/folha/management/commands/pre_fechamento.py:30` |
| D9 | O contador de cadastro soma colaboradores distintos com pauta viva de qualquer dos dois textos. O vigia usa esse total na linha `VFM` e no carimbo. `app/chamados/services/fabrica_da_celula.py:309,343` · `app/chamados/management/commands/vigiar_fio_morto.py:205,251,299` |
| D10 | A falha da fábrica sobe depois da gravação do snapshot. As escritas da obra passam pelo snapshot existente e pela porta de pauta. `app/escala/management/commands/lavrar_previsto_cego.py:44,77` · `app/chamados/services/fabrica_da_celula.py:371,383` · `app/pautas/services.py:176,204` |
| D11 | O ponto a decidir é a inclusão da lavra na allowlist de `CHAMA_ESCRITOR`. A checagem da ordem trava → juiz → escrita passou na execução isolada. A suite Django completa fica [nao verificado]. `app/chamados/tests/test_juiz_pauta_cadastro_sem_turno.py:25,241,262` |
| D12 | Acrescentei 17 testes com datas fixas e relógio congelado. A matriz com Django e banco fica [nao verificado]. `app/escala/tests/test_o143_batida_sem_vinculo.py:36,97,352` |

### Leitores do censo

| Leitor | O que passa a ver |
|---|---|
| `cadastro_realidade._previsto_cego` | C3 e C14 a partir do mesmo snapshot. HTML e PDF recebem a mesma lista. `app/escala/services/cadastro_realidade.py:704,1302` · `app/escala/views.py:537` |
| `cadastro_realidade.dias_na_lista` | O par colaborador e dia da C14 com dono `CADASTRO`. `app/escala/services/cadastro_realidade.py:1193,1266` |
| API de mensageria | O contador C3 no formato legado, com a lista O143 reservada ao leitor nominal. `app/api/views_mensageria.py:646` · `app/escala/services/previsto_cego.py:272` |
| `contador_cadastro_sem_turno` e `vigiar_fio_morto` | A família de pautas dos dois textos, contada por colaborador nas vivas. `app/chamados/services/fabrica_da_celula.py:343` · `app/chamados/management/commands/vigiar_fio_morto.py:205,251` |
| Aba do DP | O texto da O143 e a mesma data no campo serializado `prazo`. `app/pautas/views.py:37` · `app/chamados/services/fabrica_da_celula.py:380` |
| `core/placar_estrutural.py` e `core/espelho_verdade.py` | As referências existentes ao C3 e às provas históricas. A C14 fica disponível pela lavra e pelos leitores acima. `app/core/placar_estrutural.py:362,631` · `app/core/espelho_verdade.py:61,200` |

### RED-CERTO

Compilei os cinco arquivos em memória e passei `git diff --check`. Em execução isolada, passaram seis casos estáticos de cron e os dois testes AST de leitura do C3. No contrato da escala, 15 casos terminaram com sucesso e um parou por falta de `django.db`. A execução dos testes de integração e a certificação ficam [nao verificado]. `app/chamados/tests/test_contract_crons.py:280` · `app/escala/tests/test_contador_previsto_cego.py:166` · `app/escala/tests/test_c3_na_lista_e_contador_por_codigo.py:135` · `app/escala/tests/test_contract_juiz_escala.py:358`

Conferi 33 patches com `git apply --check`. Em memória, com dependências simuladas, observei o RED de `dono`, `api`, `lista`, `visao`, `campo`, `dry`, `falha` e `snapshot`. A morte dos demais mutantes na matriz de integração fica [nao verificado]. `app/escala/services/previsto_cego.py:155,281` · `app/escala/services/cadastro_realidade.py:736` · `app/escala/management/commands/lavrar_previsto_cego.py:39,44` · `app/chamados/services/fabrica_da_celula.py:383`

| Caso | Mutante e motivo do RED esperado |
|---|---|
| Vínculo encerrado | `fim` estende a cobertura em um dia e apaga o dia 07. `app/escala/tests/test_o143_batida_sem_vinculo.py:97` |
| Vínculo futuro e marca única | `futuro` antecipa a vigência, `par` exige duas marcas e `dono` pula a chamada ao oráculo. `app/escala/tests/test_o143_batida_sem_vinculo.py:115` |
| Troca de geradora | `troca` usa o vínculo de hoje e acusa o dia 06 coberto por A. `app/escala/tests/test_o143_batida_sem_vinculo.py:131` |
| Saída noturna | `noturno` usa a data civil e acusa indevidamente o dia 07. `app/escala/tests/test_o143_batida_sem_vinculo.py:146` |
| Outro dia previsto | `previsto` omite o descoberto assim que encontra previsto na competência. `app/escala/tests/test_o143_batida_sem_vinculo.py:159` |
| Pauta viva e encerrada | `viva` permite reentrega, `familia` perde o prefixo novo, `historico` reabre no dia do fecho e `ordem` entrega o dia 09 antes do dia 08. `app/escala/tests/test_o143_batida_sem_vinculo.py:173,188` |
| Retratada | `retratada` reinsere a marca crua e cria uma entrada indevida. `app/escala/tests/test_o143_batida_sem_vinculo.py:207` |
| Exclusões | `desligado`, `afastamento`, `status`, `isento` e `inativa` admitem cada excluído. `janela` perde outubro, `tranca` readmite outubro trancado e `entrega` readmite dezembro entregue. `app/escala/tests/test_o143_batida_sem_vinculo.py:215,232` |
| Prazo | `campo` deixa `prazo` vazio, `corte` aplica o corte padrão e `vencido` grava uma data anterior à lavra. `app/escala/tests/test_o143_batida_sem_vinculo.py:252,268` |
| Dry | `dry` grava, `conta-dry` inclui a pessoa já entregue. `app/escala/tests/test_o143_batida_sem_vinculo.py:277` |
| Lista e mensageria | `lista` tira a data usada por `dias_na_lista`, `visao` inclui a empresa oculta, `api` divulga a chave nova e `sem-medida` inventa medida zero. `app/escala/tests/test_o143_batida_sem_vinculo.py:289,317` |
| Lote e lista inteira | `nmais1` carrega por pessoa e `teto` limita a lista a 20. `app/escala/tests/test_o143_batida_sem_vinculo.py:331` |
| Falha após lavra | `falha` engole a exceção e `snapshot` chama a pauta antes de gravar. `app/escala/tests/test_o143_batida_sem_vinculo.py:352` |

O bloco gera um patch unificado por nome, a partir de `app/`. Troque `fim` pelo mutante desejado. O comando abaixo confere o patch sem aplicá-lo. Os caminhos são os quatro arquivos de produção listados no brief.

```bash
PYTHONDONTWRITEBYTECODE=1 python3 - fim <<'PY' | git apply --check
from difflib import unified_diff
from pathlib import Path
import sys

M = 'escala/services/previsto_cego.py'
L = 'escala/services/cadastro_realidade.py'
F = 'chamados/services/fabrica_da_celula.py'
C = 'escala/management/commands/lavrar_previsto_cego.py'

cobertura = 'if carga.vinculo(colab, dia) is not None:'
dono = '            dono = dono_da_divergencia(marcas, False, sem_vinculo_no_dia=True)'
ler_dia = '            por_dia.setdefault(dia, []).append(pk)'
por_dia = '        for dia, marcas in sorted(por_dia.items()):'
lote = '    carga = CargaDaJanela(aptos, terceira[0], corrente[1])'
laco = '    itens = []\n    for colab in aptos:'
pautas = '        pautas = _encaminhar_ao_dp(itens, hoje, aplicar=True)\n'
gravar = (
    '        MetricaSnapshot.objects.update_or_create(\n'
    "            chave=CHAVE, escopo='frota', escopo_id=None, data_ref=hoje,\n"
    "            defaults={'data_ini': hoje, 'numerador': d['total'], 'denominador': d['universo'],\n"
    "                      'valor': None, 'detalhe': d})\n"
)

mutantes = {
    'fim': (M, cobertura, cobertura[:-1] +
            " or getattr(carga.vinculo(colab, dia - um_dia), 'data_fim', None) == dia - um_dia:"),
    'futuro': (M, cobertura, cobertura[:-1] +
               " or getattr(carga.vinculo(colab, dia + um_dia), 'data_inicio', None) == dia + um_dia:"),
    'troca': (M, cobertura,
              "if getattr(carga.vinculo(colab, hoje), 'data_inicio', _dt.date.max) <= dia:"),
    'noturno': (M, ler_dia,
                '            from ponto.models import Batida\n'
                '            from ponto.turnos import data_local\n'
                '            por_dia.setdefault(data_local(Batida.objects.get(pk=pk).timestamp), []).append(pk)'),
    'par': (M, dono, '            if len(marcas) < PAR_MINIMO:\n                continue\n' + dono),
    'dono': (M, dono, "            dono = 'CADASTRO'"),
    'previsto': (M, '    for colab in aptos:\n        por_dia = {}',
                 '    for colab in aptos:\n'
                 '        from escala.utils import minutos_previstos_do_dia\n'
                 '        if any(minutos_previstos_do_dia(colab, corrente[0] + _dt.timedelta(days=i),'
                 ' escalas=carga.vinculos_de(colab))\n'
                 '               for i in range((corrente[1] - corrente[0]).days + 1)):\n'
                 '            continue\n        por_dia = {}'),
    'retratada': (M, por_dia,
                  '        from ponto.models import Batida\n'
                  '        from ponto.turnos import data_local\n'
                  '        for b in Batida.objects.filter(colaborador=colab, retratada_em__isnull=False):\n'
                  '            por_dia.setdefault(data_local(b.timestamp), []).append(b.pk)\n' + por_dia),
    'desligado': (M, 'if not esta_desligado(c)', 'if True'),
    'afastamento': (M, ' and c.pk not in afastados', ''),
    'status': (M, 'c.situacao != SITUACAO_AFASTADO and c.pk not in afastados', 'c.pk not in afastados'),
    'isento': (M, 'empresa_id=emp.pk, isento_ponto=False', 'empresa_id=emp.pk'),
    'inativa': (M, 'Empresa.objects.filter(ativa=True)', 'Empresa.objects.all()'),
    'janela': (M, 'terceira = janela_atual(anterior[0] - um_dia, empresa)', 'terceira = anterior'),
    'tranca': (M, 'if not competencia_trancada(empresa.pk, fim.month, fim.year)', 'if True'),
    'entrega': (M, 'and not competencia_entregue(empresa.pk, fim.month, fim.year)', ''),
    'teto': (M, "'lista': batida_sem_vinculo,", "'lista': batida_sem_vinculo[:20],"),
    'nmais1': (M, lote + '\n' + laco,
               laco + '\n        carga = CargaDaJanela([colab], terceira[0], corrente[1])'),
    'api': (M, "    if not incluir_nominal:\n        d.pop('batida_sem_vinculo', None)\n", ''),
    'sem-medida': (M, "return {'total': None, 'esperado': 0, 'sem_medida': True}",
                   "return {'total': 0, 'esperado': 0, 'sem_medida': False}"),
    'lista': (L, "'codigo': 'C14', 'data': item['dia'], 'dono_do_dia': item['dono'],",
              "'codigo': 'C14', 'dono_do_dia': item['dono'],"),
    'visao': (L, "        if empresas is not None and item['empresa'] not in empresas:\n            continue\n", ''),
    'viva': (F, 'if pauta_cadastro_existente(cel.colaborador_id, cel.data):', 'if False:'),
    'historico': (F, 'timezone.localdate(fechou) >= dia', 'timezone.localdate(fechou) > dia'),
    'familia': (F, ' | Q(texto__startswith=PAUTA_BATIDA_SEM_VINCULO)', ''),
    'ordem': (C, "sorted(itens, key=itemgetter('dia', 'colaborador'))",
              "sorted(itens, key=itemgetter('dia', 'colaborador'), reverse=True)"),
    'campo': (F, 'texto=texto, prazo=prazo)', 'texto=texto)'),
    'corte': (C, "_, fim = janela_atual(dia, empresas[item['empresa']])", '_, fim = janela_atual(dia)'),
    'vencido': (C, 'prazo = max(hoje, fim + timedelta(days=PRAZO_DEPOIS_DO_FIM))',
                'prazo = fim + timedelta(days=PRAZO_DEPOIS_DO_FIM)'),
    'dry': (C, "if not o.get('apply'):", 'if False:'),
    'conta-dry': (C, 'elif not pauta_cadastro_existente(cid, dia):', 'elif True:'),
    'falha': (C, pautas, '        try:\n    ' + pautas + '        except RuntimeError:\n            pautas = 0\n'),
    'snapshot': (C, gravar + pautas, pautas + gravar),
}

arquivo, antes, depois = mutantes[sys.argv[1]]
fonte = Path(arquivo).read_text(encoding='utf-8')
assert fonte.count(antes) == 1, arquivo
mutada = fonte.replace(antes, depois, 1)
sys.stdout.writelines(unified_diff(fonte.splitlines(True), mutada.splitlines(True),
                                   'a/app/' + arquivo, 'b/app/' + arquivo))
PY
```

**Pontos para o verificador.** O alcance do teto de consultas precisa ser explicitado caso também cubra o C3 legado com pares e vínculos. A prova das oito horas verifica o pareamento e as marcas preservadas. As rubricas e os valores do fechamento em produção ficam [nao verificado]. `app/escala/utils.py:2417` · `app/escala/tests/test_o143_batida_sem_vinculo.py:97,331` · `app/ponto/services/fechamento.py:1220`

_3125 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
