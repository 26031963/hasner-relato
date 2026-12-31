# CODEX-ESTADO

> Ultima resposta processada: **31/12/2026 08:21** · publicado em **31/12/2026 08:25** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 31/12 08:21 · sessao 34932d27aa48 · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED-CERTO e medir as 40 conversas | onde: app/chamados/services/fio.py:709

Diff entregue na cópia, sem commit. **73/125 linhas de produto e 102/105 de teste**, contando as 12 linhas do novo `_explicacao.html`. [nao verificado]

## Decisões

| Decisão | Entrega |
|---|---|
| M-1 | Pendente. A carga da vida nasce em `juizes.py:2882`, mas o lote devolve somente perguntas e booleanos em `:2894` e `:2734`. Expor essa carga exige alteração fora dos arquivos autorizados. |
| M-2 | Reutiliza mensagens carregadas, marcos por dia, recusas por fato e o chamado já carregado. `app/chamados/services/declaracao_texto.py:655`, `:666`, `:690`, `app/chamados/services/fio.py:83`. |
| M-3 | Julga cada órfão uma vez por abertura e compartilha a consulta avulsa de seis dias por data. O reaproveitamento da carga do C6 depende de M-1. `app/chamados/services/fio.py:787`, `app/chamados/services/disputa_emissao.py:806`. |
| M-4 | Renderiza a explicação uma vez por disputa na abertura. `app/chamados/views.py:1049`. |
| M-5 | Selo do HTML inteiro com relógio congelado e os casos solicitados. `app/chamados/tests/test_conversa_em_lote.py:152`. |
| M-6 | Selo de consultas e renderizações com 27 e 54 chamados na mesma disputa. `app/chamados/tests/test_conversa_em_lote.py:249`. |

A retirada de `marcos_do_lote` está fundamentada em `app/chamados/services/raiox.py:213-225`. O corpo de `pergunta_sem_acao_possivel` lê o veredito lavrado ou chama o juiz de fato, sem acessar o parâmetro `marcos`.

## Mutantes para RED-CERTO

Os testes abaixo pertencem a `app/chamados/tests/test_conversa_em_lote.py`. A execução permanece [nao verificado].

| Decisão | Trecho literal → troca | RED |
|---|---|---|
| M-1 | Pendente, sem mutante entregue. | [nao verificado] |
| M-2 | `followups=ch.followups.all()` → `followups=None` | Linha 195 |
| M-2 | Em `_insumos318`, `marcos_por_dia=marcos_por_dia` → `marcos_por_dia=None` | Linha 195 |
| M-2 | `aceita_por_fato=aceita_por_fato` → `aceita_por_fato=None` | Linha 195 |
| M-2 | Retirar o `elif` que reutiliza `p.disputa.chamado` em `fio.py:83`. | Linha 222 |
| M-3 | `(ch.orfao_regularizavel if com_explicacao else _orf(ch))` → `_orf(ch)` | Linha 230 |
| M-3 | Em `fio.py:789`, `turnos_por_dia=turnos_por_dia` → `turnos_por_dia=None` | Linha 230 |
| M-3 | Restaurar `marcos_do_lote([colaborador.pk])` no montador. | Linha 230 |
| M-4 | `if pk not in explicacoes_html:` → `if True:` | Linha 249 |
| M-5 | `pk = ch.disputa_obj.pk` → `pk = 0` | Linha 152 |
| M-6 | `pk = ch.disputa_obj.pk` → `pk = ch.pk` | Linha 249 |

## Conferência

AST, `git diff --check` e recomposição literal do template contra o HEAD passaram. A prova estática preserva integralmente o molde de `app/templates/chamados/partials/modal_fio.html:484`.

Igualdade do HTML recebido, REDs, mutantes, suíte e alcance da meta de 1 s/2 s [nao verificado]. A certificação cabe ao Code e ao opus verificador. [nao verificado]

**LEI-AKITA:** origem em `app/chamados/services/fio.py:709`, mesmos juízes, zero juiz novo. Leitores em `app/chamados/views.py:1045` e `app/chamados/services/fio.py:850`.

**PERGUNTAS DE LEI: 0.**

## 31/12 08:20 · sessao 577d2682af85 · HAIKU-OPERADOR-FAZ · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 4 | proximo: registrar e aguardar reset de 05/01 | onde: app/docs/CORTES.md:3984

**(1) PONTO DE PARTIDA — conforme.** Preserva os botões e a trava da ausência já registrados no BACKLOG. `app/docs/BACKLOG.md:3134`.
- Observação 1. Existência e conteúdo das duas refs guardadas [nao verificado].

**(2) PESSOA — conforme.** As três regras emendam expressamente o contrato anterior. `app/docs/CORTES.md:3984-3986`.
- **(2a) e (2b):** há sobreposição quando um primeiro nome isolado identifica outra pessoa. Vence a (2b), que exige pergunta. CPF, nome exato de duas ou mais palavras e resposta à pergunta são exceções expressas no x_1.
- **(2b) Dado pessoal:** a conferência interna cabe na emenda expressa. Continua proibido revelar pessoas fora do recorte. `app/docs/CORTES.md:3984,3991`.
- Observação 2. A pergunta genérica pode permitir inferir a existência de um primeiro nome. A garantia de sigilo também nesse caso [nao verificado].
- **(2c):** explicitar a pessoa mantida é compatível com a confirmação humana. `app/docs/CORTES.md:3985`.

**(3) DIA — conforme.** A leitura integral corrige o defeito B5 e conserva o caminho com IA desligada. `app/docs/RELATO.md:30367`, `app/docs/CORTES.md:3988`.

**(4) HORÁRIO — conforme.** Os horários do catálogo já estavam autorizados pela busca original. A prévia acrescenta esses mesmos dados. O perfil sujeito ao recorte de escalas está impedido de usar a IA hoje. `app/docs/CORTES.md:3984`, `app/escala/escopo.py:18`, `app/core/ia_acoes.py:71`.

**(5) PROVA — conforme.** Mantém 95% em cada rodada conhecida, acrescenta a segunda reserva com 45/50 e zero erro grave, e emenda expressamente a nota das perguntas. `app/docs/CORTES.md:3990`.
- Observação 3. Integridade e ineditismo da segunda reserva [nao verificado].

**(6) BLOQUEIOS — conforme.** A exceção da pessoa mantida é literal e limitada ao caso descrito. Os demais bloqueios permanecem. `app/docs/CORTES.md:3991`.

**EMENDA — conforme.** As alterações ao MORDE estão delimitadas e os dois consertos do TRES-RESPOSTAS ficam preservados. `app/docs/LEIS.md:874,906`.

**ENTRADA — conforme.** Produto expressamente pedido por corte Ronald, com impacto declarado, teto e preservação dos juízes. `CLAUDE.md:214,258-283`.

**VEZ — conforme pelos três anexos x_7.** Central 1 precede Vincular 1, Central 2 precede Vincular 2, e Vincular 3 espera também a troca de posto. HAIKU aguarda essas peças e o reset.
- Pirâmide 2 passa na frente se seus quatro pré-requisitos estiverem satisfeitos. O catálogo HAIKU continua atrás. `app/docs/BACKLOG.md:3134`.
- Observação 4. Registro dos três novos avais na cópia [nao verificado].

**QUEM E COMO — conforme.** Mão única, dossiê, censo, RED, mutantes, verificação independente, inteira certificada, APROVA-DIFF e pouso conjunto. `CLAUDE.md:177`, `.claude/skills/fila-e-dossie/SKILL.md:32-34`, `.claude/skills/suite-e-pistas/SKILL.md:47`, `.claude/skills/raias-e-pouso/SKILL.md:19`.

**TETO — conforme.** Nova volta e limites expressamente autorizados. `CLAUDE.md:277-283`.

**Proibido — conforme.** Preserva confirmação, permissões, escritores e zonas invioláveis. `app/docs/CORTES.md:4000`, `CLAUDE.md:123-126`.

**Pronto — conforme.** Caso de origem, testes, provas e aviso ao Ronald são portões de entrega. `CLAUDE.md:20,46`, `app/docs/CORTES.md:4001`.

## 31/12 08:18 · sessao 7b4fce057465 · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: bloqueia 1 | fila 5 | proximo: rever a consistência do desconto de Mensagens | onde: app/templates/chamados/painel_gestao.html:313

**1. Bloqueios anteriores**

- B1 — Curado em parte. Outra aba lê A: 2 → 1 → 1, correto. B recebe mensagem nova: 0 → 1 → 0 ao reabrir, correto sem urgência filtrada. O cabeçalho passa a informar se houve escrita efetiva de leitura. `views.py:1036,1047`; `painel_gestao.html:317-319`.
- B2 — Curado nos dois casos anteriores. Após decisão, 25 não lidas mais A retida resultam em 26 cartões e pílula 25. A 101ª abertura passa a integrar os 100 IDs enviados. `services/painel.py:503-506`; `painel_gestao.html:301,528`; `views.py:863`.
- B3 — Curado nos escritores da Detalhada. A lista volta a escrever diretamente e o placar usa a guarda temporal anterior. `painel_gestao.html:371-378,422`.

**2. Corridas e novos casos**

- A e B não lidas, respostas invertidas, sem fotografia intermediária: 2 → 1 → 0. Correto. `painel_gestao.html:313-319`.
- Fotografia posterior à leitura, entregue antes do fio: escreve 1, e o fio não desconta novamente. Correto. `painel_gestao.html:305-306,318`.
- **Bloqueio 1 — Duas leituras da mesma pessoa entre fotografias.** A e B não lidas, pílula 2. Abro A: 1. A recebe outra mensagem e reabro antes de novo placar. O servidor confirma nova escrita e a tela desconta novamente: **0, certo 1**. A escrita efetiva de mensagem não prova que aquela pessoa integrava a contagem exibida. `views.py:1047`; `painel_gestao.html:317-319`. Corrige-se na próxima fotografia suficientemente recente, mas viola o desconto imediato correto.
- Urgência filtrada: A recebe mensagem nova, placar mostra 1 e cartão permanece sem negrito. Reabrir A deixa **1, certo 0**, pois `limpou` é falso. Próxima fotografia corrige. Mesma deficiência do desconto. `painel_gestao.html:309-319,371`.
- Pessoa ausente da lista: não desconta localmente, conforme aval. Próximo placar pode corrigir. `painel_gestao.html:319`.
- Falha de rede ou login: 1 → 1, preservando o indicador. Se o servidor gravou antes da falha de transporte, o acerto depende da próxima fotografia. `painel_gestao.html:314,566,588`.
- Carimbos iguais: fotografia com `em === ultimaLeitura` é rejeitada, inclusive se contiver alteração posterior. O acerto depende de fotografia com carimbo maior. `painel_gestao.html:305`.

**3. Paginação**

- IDs retidos e já lidos ficam fora do paginador e são acrescentados à página solicitada. Não retiram vaga das 25 não lidas. `services/painel.py:503-506`.
- A troca explícita de página reinicia a memória. Não lidas seguem a paginação convencional. `painel_gestao.html:299-300,394`.
- `total_colabs` e quantidade de páginas contam o universo não lido em Mensagens. As retidas podem elevar a quantidade de cartões acima de 25. `services/painel.py:504,544`.
- Ausência de quebra visual nessa situação e travessia completa de páginas com dados concorrentes [nao verificado].

**4. Cabeçalhos, direito e recorte**

- `X-Fio-Lido-Em` e `X-Fio-Leu` são emitidos nas respostas completas fora do POST. No POST, o dicionário entregue a `headers.update` é vazio. `views.py:1047,1108`.
- Outros consumidores da resposta [nao verificado].
- Os IDs acrescentados passam pelo queryset existente e pela condição Mensagens/Resumo. A prova contempla empresa, praça, busca, colaborador, Detalhada e usuário sem direito. `services/painel.py:350`; `test_central_rapida.py:161-178`.

**5. Testes** [nao verificado]

- A perda de força na prova de entrega invertida da Detalhada permanece registrada na leitura anterior. `test_smoke_central_limpa.py:396`.
- R4 foi parcialmente substituído por `test_leituras_em_ordem_inversa_e_fotografias` e `test_abertos_so_no_resumo_mensagens_e_no_recorte`. A leitura, o negrito e a contagem são cobertos. A antiga tupla completa das cinco pílulas após abrir o fio não foi reproduzida integralmente. `test_smoke_central_limpa.py:234-257`; `test_central_rapida.py:161-178`.
- Resultado das provas e dos 21 defeitos plantados [nao verificado].

**6. Proibido do aval**

- Desenho novo — alterações correspondem ao cabeçalho preso, marca e barra autorizados. `_lista_resumo.html:47-48,63-87`; `painel_gestao.html:512-523`.
- Filtro, conta, ordem, direito — união de retidos autorizada, ordenação original preservada. Desconto local tem o bloqueio acima. `services/painel.py:350,502-506`; `painel_gestao.html:319`.
- Pedir lista na abertura do Resumo — retirado do caminho direto. `painel_gestao.html:568`.
- Detalhada — escritores restaurados. `painel_gestao.html:371-378,422,568`.
- Outra tela, menu superior, arquivos estáticos, ponto, folha e migrations — confirmação da cópia [nao verificado].
- Regresso visual no celular [nao verificado].

**Fila**

1. Limitação do carimbo quando duas operações têm horário igual. `painel_gestao.html:305,318`.
2. Recuperação de leitura gravada cuja resposta falhou no transporte. `painel_gestao.html:588`.
3. Restaurar a força da prova de resposta invertida na Detalhada. `test_smoke_central_limpa.py:396`.
4. Recuperar a afirmação integral das cinco pílulas de R4. `test_central_rapida.py:161-178`.
5. Enxugamento: `typeof iniciarLeitura === 'function' &&` é redundante dentro do mesmo script, pois a função está declarada em `painel_gestao.html:525,548`. Outros candidatos e contagem independente do teto [nao verificado].

## 31/12 08:13 · sessao 4805013aa093 · PIRAMIDE-DOS-JUIZES · leitura · origem=Code

RESUMO: achado | proximo: executar conta.py em produção | onde: app/api/views_mensageria.py:1297

## PARTE A — Os 12 lugares pendentes

| Ficha | Destino | Prova |
|---|---|---|
| CO45 1/2 | JÁ CURADO | São duas perguntas. Quais benefícios ativos entram no CSV mensal? Quais lançamentos aparecem na conferência com os filtros escolhidos? A intenção de exportar exatamente a tabela filtrada permanece [nao verificado]. `app/colaboradores/views.py:1991-2000,2044-2057,2210-2212`, `app/templates/colaboradores/beneficios_lista.html:59`. |
| CO45 2/2 | JÁ CURADO | São duas perguntas. Quais benefícios ativos entram no mês? Quais benefícios ativos pertencem ao titular, em todas as competências? `app/colaboradores/views.py:2210-2212,2233-2242`. |
| AP24 1/2 | JÁ CURADO | São duas perguntas. Quantos estavam retidos na fotografia materializada? Quantos estão retidos agora? O carimbo identifica a fotografia. `app/api/views_mensageria.py:257-280`, `app/inteligencia/calculadores.py:208-235`. |
| AP24 2/2 | JÁ CURADO | O ramo ao vivo chama `classificar_export` e agrega suas respostas. `app/api/views_mensageria.py:292-315`, `app/folha/export.py:960-969`. |
| AP28 1/3 | **AINDA REFAZ** | Código contendo somente espaços. `pendencias_do_colaborador` reconhece a ausência após `strip()`. A API conta somente nulo ou vazio literal. `app/colaboradores/services/cadastro.py:26-30,49-50,84-97`, `app/api/views_mensageria.py:1292-1297`. |
| RL18 1/1 | JÁ CURADO | São duas perguntas. Quem foi explicitamente selecionado? Quem pertence à empresa e situação solicitadas? O job preserva os dois universos. `app/relatorios/views.py:1270-1281`, `app/relatorios/services.py:124-130`, `app/relatorios/lote_espelho.py:191-208`. |
| HL23 1/1 | JÁ CURADO | São duas perguntas. Quais documentos faltantes podem ser publicados incrementalmente? Quais documentos anteriores podem ser substituídos pelo avulso? `app/holerite/motor.py:345-369,434-448`, `app/holerite/views.py:1169-1193`. |
| FE06 1/1 | JÁ CURADO | São duas perguntas. Quanto vender do saldo restante solicitado? A venda é permitida neste ciclo? A prévia consulta o teto verdadeiro. `app/core/views_ia.py:592-601`, `app/ferias/models.py:239-244`, `app/ferias/services.py:337-357`. |
| FE08 1/2 | JÁ CURADO | São duas perguntas. A pessoa pode cancelar antes de começar o gozo? O DP pode devolver administrativamente uma reserva ainda reversível? `app/ferias/models.py:308-310,336-343`, `app/ferias/services.py:636-676`, `app/ferias/views.py:350-368`. |
| PA03 1/2 | JÁ CURADO | São duas perguntas. Para os IDs selecionados de uma competência entregue, quais diferenças existem entre pago e devido? Quais diferenças surgiram após corrigir folgas determinadas? O recálculo usa a autoridade comum. `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:97-142`, `app/escala/folgas.py:1004-1058`, `app/ponto/services/fechamento.py:654-679`. |
| PA03 2/2 | JÁ CURADO | São duas perguntas. Quais diferenças dos dias modificados devem ser publicadas após a correção? Quais diferenças existem no universo da pauta mensal? `app/escala/folgas.py:1049-1058`, `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:97-142`. |
| NK28 1/1 | JÁ CURADO | `bloco_do_estado` chama `estado_da_porta`. São duas perguntas. Qual o resultado de uma tentativa? Qual o estado vigente da porta? `app/folha/porta_export.py:1247-1264,1377-1417,1430-1443`. |

**AP28 é o achado adicional.** A comparação anterior com código alfabético confundia presença e validade. O caso de espaços demonstra divergência na própria pergunta sobre ausência de código. Dona `VINCULO-DE-HOJE-FORA-DO-CENSO`, `app/docs/BACKLOG.md:1977`. Conserto estimado em 3–6 linhas [nao verificado].

## PARTE B — `conta.py`

Convenções da medida:

- `pessoas` conta titulares com pelo menos uma divergência. `juiz` e `outro` contam os titulares abrangidos pela resposta de cada lado. Em HL07, `pessoas` da segunda linha desconta quem já entrou na primeira, permitindo somar a união. `app/holerite/matriz.py:154-160,262-265`.
- FE07, FE08, FE25, AP28, NK31 e IN07 usam a fotografia de hoje. O VT utiliza o mês civil atual e seu valor numérico bruto. `app/ferias/models.py:247-263,336-343`, `app/api/views_mensageria.py:1292-1297`, `app/core/services/aplicacao_convencao.py:51-64`, `app/colaboradores/models.py:980-985`.
- NC4 aplica o limite global antes do recorte por competência. AP20 mede as opções persistidas das perguntas pendentes. `app/chamados/services/validacao.py:1583-1608`, `app/api/views.py:2517-2520,2576-2578`.
- HL27 mede a abertura inicial e o visto persistido. Eventos anteriores de sessão e clique estão [nao verificado]. `app/holerite/views.py:1491-1508`, `app/templates/holerite/meus.html:26-35,52-54`.
- A leitura encontrou uma chamada indireta a `get_or_create` na autoridade da tranca. O programa fornece o identificador já existente pelo contexto oficial `tranca_em_lote`. `app/core/utils.py:19`, `app/chamados/juizes.py:1347-1373,1430-1436`.

O programa tem 260 linhas, com sintaxe conferida em memória. Execução Django, números produtivos e duração efetiva [nao verificado].

```python
import logging, signal, time
from collections import defaultdict
from contextlib import redirect_stdout, redirect_stderr
from datetime import date, timedelta
from functools import lru_cache
from io import StringIO
from types import SimpleNamespace
from unittest.mock import patch
from django.db import connection, transaction
from django.utils import timezone
JANELAS = [('12/2026',date(2026,11,21),date(2026,12,20)),('01/2027',date(2026,12,21),date(2027,1,20))]
class TempoEsgotado(BaseException): pass
class SemTXT(Exception): pass
class SemParticipante(Exception): pass
def resultado(f,k,comp,j,o,por_dia=False,dias=None,ja=None):
    diff = j ^ o
    pessoas = {x[0] for x in diff}
    if ja is not None:
        pessoas -= ja; ja.update(pessoas)
    if por_dia: dias = len({x[:2] for x in diff})
    return f'LUGAR {f} {k} {comp} pessoas={len(pessoas)} dias={dias if dias is not None else "-"} juiz={len({x[0] for x in j})} outro={len({x[0] for x in o})}'
def estourou(*_): raise TempoEsgotado()
def roda(ficha, fn, *args):
    try:
        resto = LIMITE - time.monotonic()
        if resto <= 0: raise TempoEsgotado()
        signal.setitimer(signal.ITIMER_REAL, resto)
        with redirect_stdout(StringIO()), redirect_stderr(StringIO()), transaction.atomic():
            with connection.cursor() as c:
                c.execute('SET TRANSACTION READ ONLY')
                c.execute("SELECT set_config('statement_timeout', %s, true)", [str(int(resto*1000))])
            saida = fn(*args)
    except (Exception, TempoEsgotado) as e:
        saida = [f'NAO MEDIDO {ficha} {type(e).__name__}']
    finally:
        signal.setitimer(signal.ITIMER_REAL, 0)
    for s in saida: print(s)
@lru_cache(None)
def docs_hl(ano, mes):
    from colaboradores.queries import empresas_visiveis; from holerite.models import Holerite
    from holerite.matriz import com_webpush
    ids = list(empresas_visiveis().values_list('pk', flat=True))
    docs = defaultdict(list)
    for h in Holerite.objects.filter(competencia_ano=ano, competencia_mes=mes, empresa_folha_id__in=ids).select_related('colaborador').prefetch_related('assinatura').order_by('seq'):
        docs[h.colaborador_id,h.empresa_folha_id].append(h)
    push = com_webpush({cid for cid,emp in docs}) [nao verificado]
    for (cid,emp), meus in docs.items(): meus[0].colaborador._tem_webpush = cid in push [nao verificado]
    return ids, docs
def hl(f, k, comp, ano, mes, ja=None):
    from holerite.models import Holerite, LoteHolerite; from holerite.views import _filtrar_universal, entrega_comprovada
    from holerite.matriz import matriz_holerites, estado_da_pessoa, BADGE_ESTADOS; from colaboradores.models import Colaborador, Empresa
    j, o = set(), set()
    if f == 'HL27':
        req = SimpleNamespace(session={}); hs = Holerite.objects.filter(competencia_ano=ano,competencia_mes=mes,colaborador__usuario__isnull=False).prefetch_related('assinatura')
        j = {(h.colaborador_id,h.pk) for h in hs if not getattr(h,'assinatura',None) and entrega_comprovada(req,h)}  # app/templates/holerite/meus.html:26-35,52-54: disabled inicial, sem assinatura
        return [resultado(f,k,comp,j,o)]
    ids, docs = docs_hl(ano,mes)
    if f == 'HL31':
        chip = 'sem_ciencia'
        linhas = [{'k':x,'estado':estado_da_pessoa(x[1],hs,[],hs[0])} for x,hs in docs.items()]
        alvo = [x for x in linhas if chip in ('todos', x['estado'])]  # app/holerite/views.py:1080
        j = {x['k'] for x in _filtrar_universal(linhas, {'estado':chip})}
        return [resultado(f,k,comp,j,{x['k'] for x in alvo})]
    m = matriz_holerites(ids,[(ano,mes)],Holerite,Colaborador,LoteHolerite,Empresa)
    j = {x for x,hs in docs.items() if any(not hasattr(h,'assinatura') for h in hs)}
    if any(sum(x[1]==emp for x in j)!=m[emp,ano,mes]['sem_ciencia'] for emp in ids): raise ValueError
    for (cid,emp), meus in docs.items():
        if k == '1/2':
            desta, outras, empresa_id = meus, [], emp
            h = desta[0] if desta else None  # app/holerite/views.py:299,306-307
            estado = estado_da_pessoa(empresa_id, desta, outras, h)
        else:
            estado = estado_da_pessoa(emp, meus, [], meus[0])  # app/holerite/matriz.py:262,265
        chave = 'sem_ciencia'
        if estado in BADGE_ESTADOS[chave]: o.add((cid,emp))
    return [resultado(f,k,comp,j,o,ja=ja)]
def ferias(f, k):
    from ferias.models import PeriodoAquisitivo, AgendamentoFerias, vencendo
    j,o,dias = set(),set(),None
    hoje = timezone.localdate()
    if f == 'FE08':
        ags = {(ag.periodo_aquisitivo.colaborador_id,ag.pk):ag for ag in AgendamentoFerias.objects.select_related('periodo_aquisitivo')}
        j = {x for x,ag in ags.items() if ag.pode_cancelar_em(hoje)}
        o = {x for x,ag in ags.items() if ag.status == 'agendado'}  # app/templates/ferias/saldo.html:70
        dias = sum(ags[x].dias for x in j^o)
    elif f == 'FE07':
        for vivo in PeriodoAquisitivo.objects.all():
            x = (vivo.colaborador_id,vivo.pk)
            if vivo.pode_excluir: j.add(x)
            ativos = vivo.agendamentos.filter(status__in=['agendado', 'em_gozo', 'concluido']).count()  # app/ferias/services.py:889-890
            if ativos: continue
            o.add(x)
    else:
        qs = PeriodoAquisitivo.objects.all()
        j = {(p.colaborador_id,p.pk) for p in qs if vencendo(p,60,hoje)}
        qs = qs.filter(status='adquirido', data_limite_concessao__lte=hoje + timedelta(days=60))  # app/ferias/views.py:65
        o = set(qs.values_list('colaborador_id','pk'))
    return [resultado(f,k,'hoje',j,o,dias=dias)]
def ap28():
    from django.db.models import Q; from colaboradores.models import Colaborador
    from colaboradores.queries import empresas_visiveis; from colaboradores.services.cadastro import pendencias_do_colaborador
    base = Colaborador.objects.filter(situacao='ativo',isento_ponto=False,empresa__in=empresas_visiveis())
    sem_cod = base.filter(Q(codigo_dominio__isnull=True) | Q(codigo_dominio=''))  # app/api/views_mensageria.py:1292-1297
    j = {(c.pk,) for c in base if any(campo=='codigo_folha' for campo,_,_ in pendencias_do_colaborador(c))}
    return [resultado('AP28','1/3','hoje',j,set(sem_cod.values_list('pk')))]
def qp():
    from chamados.models import PerguntaDisputa
    return PerguntaDisputa.objects.select_related('disputa__colaborador__empresa','disputa__chamado','chamado_destino','celula').prefetch_related('decisoes')
def chave(q,*extra): return (q.disputa.colaborador_id,q.data_evento,q.pk,*extra)
def qsaida(f,k,j,o):
    out = [resultado(f,k,c,{x for x in j if x[1] and a<=x[1]<=b},
                 {x for x in o if x[1] and a<=x[1]<=b},por_dia=True) for c,a,b in JANELAS]
    if any(x[1] is None for x in j|o): out.append(f'NAO MEDIDO {f} data_evento_ausente')
    return out
def tranca(fn,*args):
    from django.contrib.auth.models import User; from chamados.juizes import tranca_em_lote,tranca_da_consulta
    with tranca_em_lote(sistema_pk=User.objects.get(username='sistema').pk), tranca_da_consulta([]): return fn(*args)
def nc1():
    from chamados.models import DecisaoPergunta,DisputaSupervisao,CLASSE_A; from chamados.juizes import classificar_resposta_validacao,tranca_da_consulta
    from chamados.services.validacao import classe_do_lote,LOTE_A; from chamados.services.painel import qs_na_fila
    from chamados.rotulos import eh_solicitacao; from chamados.catalogo.natureza import MODULOS_DO_ADMIN_VALIDAR
    from chamados.services.fio import disputas_do_chamado_em_lote
    chs = [ch.pk for ch in qs_na_fila().select_related('colaborador') if not eh_solicitacao(ch) and ch.modulo_origem not in MODULOS_DO_ADMIN_VALIDAR]
    ids = {d.pk for d in disputas_do_chamado_em_lote(chs).values()}
    j,o = set(),set()
    perguntas = list(qp().filter(disputa_id__in=ids))
    with tranca_da_consulta(perguntas):
        for q in DisputaSupervisao.sem_veredito_entre(perguntas):
            if classe_do_lote(q)[0] == LOTE_A: j.add(chave(q))
            if DecisaoPergunta.leitura(q).resposta_colab != q.resposta_colab: continue  # app/chamados/management/commands/validar_classe_a.py:39-42,81
            c = classificar_resposta_validacao(q)
            k = (c or {}).get('classe') or '(sem hora)'
            if k == CLASSE_A: o.add(chave(q))
    return qsaida('NC4','1/3',j,o)
@lru_cache(None)
def nc_fila():
    from chamados.models import PerguntaDisputa; from chamados.juizes import q_respondida_com_texto,perguntas_vivas_em_lote
    from chamados.services.validacao import fila_validar_classificada; from chamados.services.ordem_perguntas import chave_ordem_pergunta
    agora = timezone.now(); qs = qp().filter(PerguntaDisputa.q_vivas(),q_respondida_com_texto()).order_by('respondida_em','pk')
    vivas = perguntas_vivas_em_lote(qs,agora=agora)
    juiz = fila_validar_classificada(vivas,agora=agora)
    por = {x['ref']:cls for cls,vs in juiz['por_classe'].items() for x in vs}
    itens = [{'pergunta_id':p.pk,'classe':por[p.pk]} for p in sorted(vivas,key=chave_ordem_pergunta)]
    return juiz,itens,{p.pk:p for p in vivas}
def nc23(n):
    juiz,itens,ps = nc_fila(); refs = []
    if n == 2:
        TETO_LOTE = 200
        for i in itens:  # mensageria/nucleo/ferramentas.py:197-201,218
            classe = i.get('classe')
            if classe == 'a_obvio':
                ref = i.get('pergunta_id')
                if ref is not None and ref not in refs: refs.append(ref)
        refs = refs[:TETO_LOTE]
    else:
        a = [i for i in itens if i.get('classe') == 'a_obvio']  # mensageria/nucleo/ferramentas.py:1533,1542
        refs = [i['pergunta_id'] for i in a]
    return qsaida('NC4',f'{n}/3',{chave(ps[r]) for r in juiz['refs_lote']},{chave(ps[r]) for r in refs})
def opcoes_servidas(p):
    ops = p.opcoes or []
    if p.tipo_resposta == 'hora':  # app/api/views.py:2517-2520
        return [o for o in ops if not (isinstance(o, dict) and o.get('valor') == 'OUTRO_MOTIVO')]
    return ops
def ap20():
    from chamados.models import PerguntaDisputa; from chamados.juizes import perguntas_vivas_em_lote
    from chamados.services.pergunta_no_app import particao_do_app; from chamados.services.disputa_emissao import _resposta_invalida_para
    qs = qp().filter(PerguntaDisputa.q_vivas(),tipo_resposta='hora',data_evento__range=(JANELAS[0][1],JANELAS[-1][2]))
    j,o = set(),set()
    for p in particao_do_app(perguntas_vivas_em_lote(qs,agora=timezone.now()))['pendentes']:
        servidas = opcoes_servidas(p)
        for i,op in enumerate(p.opcoes or []):
            resposta = str(op.get('valor') if isinstance(op,dict) else op).strip()
            if resposta and _resposta_invalida_para(p,resposta) is None: j.add(chave(p,i))
            if op in servidas: o.add(chave(p,i))
    return qsaida('AP20','1/1',j,o)
def nk25(comp,ano,mes):
    from folha.models import ExportacaoDominio,ExportacaoDominioParticipante,RubricaCatalogo,RubricaDominio; from folha.rubricas import _catalogo_inequivoco
    from folha.pdf_export import traduzir_texto
    regs = list(ExportacaoDominio.objects.filter(ano=ano,mes=mes))
    if not regs or any(not r.conteudo for r in regs): raise SemTXT
    participantes = defaultdict(set)
    for rid,cod,cid in ExportacaoDominioParticipante.objects.filter(arquivo__in=regs).values_list('arquivo_id','codigo_dominio','colaborador_id'):
        participantes[rid,str(cod).strip().zfill(10)].add(cid)
    _cat = {}
    for rc in RubricaCatalogo.objects.all().only('codigo','descricao'): _cat[str(rc.codigo).strip().lstrip('0') or '0'] = rc.descricao
    rubs = list(RubricaDominio.objects.filter(ativo=True).select_related('catalogo'))
    juiz,j,o = lru_cache(None)(_catalogo_inequivoco),set(),set()
    for reg in regs:
        mapa = {str(r.codigo_fopag).zfill(4):r for r in reversed(rubs) if r.empresa_id is None}
        mapa.update({str(r.codigo_fopag).zfill(4):r for r in rubs if r.empresa_id==reg.empresa_id})
        for p in traduzir_texto(reg.conteudo,reg.empresa_id,nomes_por_codigo={})['colaboradores']:
            for item in p['rubricas']:
                r = mapa.get(item['rubrica'])
                if r is None or r.catalogo_id: continue  # app/folha/pdf_export.py:91-93,95-101 (ramo sem FK)
                desc = _cat.get(str(r.codigo_fopag).strip().lstrip('0') or '0', '')
                cat = juiz((r.codigo_fopag or '').strip())
                ids = participantes[reg.pk,p['matricula']]
                if len(ids)!=1: raise SemParticipante
                x = (next(iter(ids)),reg.pk,item['rubrica'])
                if cat: j.add((*x,cat.descricao))
                if desc: o.add((*x,desc))
    return [resultado('NK25','1/1',comp,j,o)]
def nk31():
    from colaboradores.models import Colaborador; from core.services.aplicacao_convencao import listar
    from core.regua_cct import _aplicacao_vigente; from escala.alimentacao import vinculos_dos_dias
    hoje,por_nivel = timezone.localdate(),{}
    for linha in listar():  # app/core/services/aplicacao_convencao.py:60-64
        if not linha.ativo: continue
        por_nivel.setdefault((linha.empresa_id,linha.praca_id),[]).append(linha)
    grupos = {k: v for k, v in por_nivel.items() if len(v) > 1}
    j,o = set(),set(); cs = list(Colaborador.objects.filter(situacao='ativo').values_list('pk','empresa_id'))
    vinc = vinculos_dos_dias((cid,hoje) for cid,emp in cs)
    for emp,praca in grupos:
        _,motivo = _aplicacao_vigente(emp,praca,hoje)
        nivel = 'praca' if praca else 'empresa'
        membros = {(cid,emp,praca) for cid,e in cs if e==emp and (praca is None or getattr(getattr(vinc[cid,hoje],'posto',None),'praca_id',None)==praca)}
        o.update(membros)
        if motivo == 'empate:'+nivel: j.update(membros)
    return [resultado('NK31','1/1','hoje',j,o)]
def vt(n):
    from colaboradores.models import LinhaTransporte,dias_uteis_do_mes
    hoje,grupos = timezone.localdate(),defaultdict(list)
    for lt in LinhaTransporte.objects.filter(ativa=True): grupos[lt.colaborador_id].append(lt)
    j,o = set(),set()
    with patch('colaboradores.models.dias_uteis_do_mes',lru_cache(None)(dias_uteis_do_mes)) as dias_do_mes:
        dias_uteis = dias_do_mes(hoje.year,hoje.month)
        for cid,qs_lt in grupos.items():
            if n==1:
                custo_vt = sum(float(lt.valor_passagem) * lt.viagens_dia * dias_uteis for lt in qs_lt)  # app/inteligencia/views.py:168 (subtotal por pessoa)
                j.add((cid,sum(lt.custo_mensal for lt in qs_lt)))
                o.add((cid,custo_vt))
            else:
                for lt in qs_lt:
                    custo = float(lt.valor_passagem) * lt.viagens_dia * dias_uteis  # app/inteligencia/views.py:475
                    j.add((cid,lt.pk,lt.custo_mensal))
                    o.add((cid,lt.pk,custo))
    return [resultado('IN07',f'{n}/4','hoje',j,o)]
def principal():
    global LIMITE
    LIMITE = time.mon

[truncado em 20000 de 24519 caracteres]

## 31/12 08:12 · sessao 5399afb8f1d7 · O280 · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 3 | proximo: executar suite, RED-CERTO e prova do dinheiro | onde: app/ponto/tests/test_o273_recusa_do_sistema_envelhece.py:562

### Os três contratos

**1. Cadastro — aprovado.** A resposta agora depende exclusivamente do retorno de `vinculo_do_dia`. Geradora ausente, geradora vencida e ausência de vínculo vigente convergem para `None`, conforme a regra E1. A causa escrita é `sem vinculo no dia`. (`app/escala/alimentacao.py:289-306`, `app/ponto/calculador/cadastro.py:40-57`)

- A busca encontrou somente o comando de comparação consumindo `CadastroDia.causas` fora dos testes. Ele imprime a tupla integralmente. (`app/ponto/management/commands/diff_calculador.py:79`)
- As expressões antigas encontradas no `supra_juiz` são mensagens próprias desse classificador. (`app/ponto/supra_juiz.py:300-309`)
- Há exatamente uma causa referente à ausência de vínculo. Outras dívidas independentes, como ausência de regime trabalhista, ainda podem coexistir na tupla. (`app/ponto/calculador/cadastro.py:55-65`, `:86`)

**2. Selo da recusa envelhecida — aprovado.** A permissão identifica arquivo, classe, função e expressão por igualdade da AST. A entrada do motor atual conserva seus requisitos. (`app/ponto/tests/test_o273_recusa_do_sistema_envelhece.py:519-524`, `:554-558`)

Um terceiro leitor direto no mesmo arquivo cai em `_crus`. Repetir a chamada permitida dentro da própria função também falha pela cardinalidade exigida em `assertCountEqual`. (`app/ponto/tests/test_o273_recusa_do_sistema_envelhece.py:559-562`)

**3. Carregador de decisões — predicados equivalentes.** Ambos consultam `vigentes()` em união com `origem=SISTEMA, estado=NAO`, incluindo as recusas envelhecidas. (`app/ponto/motor_calculo_v2.py:1671-1676`, `app/ponto/calculador/dia_e_pares.py:88-90`)

O motor atual monta o mapa por dia do colaborador. O novo monta mapas por colaborador e dia dentro do período solicitado. A unicidade da decisão é garantida pelo modelo. Ambos distinguem consulta vazia de consulta indisponível. (`app/ponto/models.py:1414`, `app/ponto/motor_calculo_v2.py:1673-1678`, `app/ponto/calculador/dia_e_pares.py:85-99`)

### Casos 13 e 19

**Aprovados pela regra.**

- Caso 13 — a geradora vencida devolve `None`, conforme E1. (`app/escala/alimentacao.py:292-303`, `app/ponto/tests/test_v3_cadastro_por_dia.py:36`)
- Caso 19 — nenhum vínculo cobre a data situada entre as duas vigências. (`app/escala/alimentacao.py:230-232`, `:305-306`, `app/ponto/tests/test_v3_cadastro_por_dia.py:41`)

Nos dois casos foram preservados os 240 minutos realizados, o previsto zero e a exigência de uma causa. O teste verifica a cardinalidade e a presença da frase por substring. (`app/ponto/tests/test_v3_cadastro_por_dia.py:36`, `:41`, `:69-70`)

### Teto e escopo

| Categoria | Inseridas | Removidas | Teto de inserções |
|---|---:|---:|---:|
| Produto | 1 | 6 | 5 |
| Testes | 17 | 12 | 20 | [nao verificado]

O patch fornecido respeita o teto pela contagem de inserções e contempla somente os três arquivos autorizados. (`app/ponto/calculador/cadastro.py:57`, `app/ponto/tests/test_v3_cadastro_por_dia.py:36`, `:41`, `app/ponto/tests/test_o273_recusa_do_sistema_envelhece.py:509-562`)

A cópia disponível não possui metadados Git acessíveis. Hash, ausência de alterações adicionais na cópia e `git diff --check` [nao verificado].

### Fila — três defeitos ou lacunas anteriores a esta volta

1. **Folga com escala incerta.** O novo calculador bloqueia o dia inteiro, enquanto o motor atual preserva as horas trabalhadas nessa situação. A própria bateria nova espera 240 minutos bloqueados. (`app/ponto/calculador/pausa_janela.py:71`, `:111`, `app/ponto/motor_calculo_v2.py:1723-1728`, `app/ponto/tests/test_o280_bateria_da_lei.py:6657`, `:6753`)

2. **Classificação ausente no comando de comparação.** O comando não fornece `classificacao`. Assim, um feriado elegível pode perder a liberação da L-097 por falta da informação de certeza. A bateria dessa regra injeta diretamente a classificação. (`app/ponto/management/commands/diff_calculador.py:80`, `app/ponto/calculador/pausa_janela.py:56-72`, `app/ponto/tests/test_o280_bateria_da_lei.py:6721`)

3. **Cobertura funcional da recusa envelhecida.** O selo comprova a presença da chamada permitida, mas não que seu resultado componha efetivamente o mapa. O teste do carregador verifica uma autorização vigente. Os casos de recusa na bateria recebem decisões já montadas. (`app/ponto/tests/test_o273_recusa_do_sistema_envelhece.py:554-562`, `app/ponto/tests/test_o280_bateria_da_lei.py:6604-6613`, `:6718`)

Ocorrência dos dois primeiros defeitos em batidas reais e sobrevivência dos mutantes à suíte inteira [nao verificado]. [nao verificado]

**Certificação pendente:** suíte inteira, cinco plantios RED e igualdade do dinheiro nas quatro competências [nao verificado]. [nao verificado]

PERGUNTAS DE LEI: 0

## 31/12 08:11 · sessao acf023cdf437 · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED-CERTO, mutantes e conferir teto bruto | onde: app/chamados/tests/test_smoke_central_limpa.py:216

Cura escrita na cópia, com `git diff --check HEAD` verde. Suíte, RED-CERTO, mutantes e provas de navegador [nao verificado]. [nao verificado]

### Cortes atendidos

| Corte | Implementação |
|---|---|
| V-1 | O servidor soma as duas escritas de leitura e carimba o resultado antes de renderizar. `app/chamados/views.py:1047` |
| V-2 | A paginação conta as pessoas não lidas e acrescenta as retidas na ordem existente. `app/chamados/services/painel.py:503` |
| V-3 | Últimos 100 IDs, com reabertura movendo a pessoa para o fim. `app/chamados/views.py:863`, `app/templates/chamados/painel_gestao.html:528` |
| V-4 | Escritores originais da Detalhada restaurados, inclusive a guarda do placar existente no pai da base. `app/templates/chamados/painel_gestao.html:371`, `:422` |
| V-5 | Dublê com `QueryDict` e `re`. `app/core/tests/test_selo_volta_ao_contexto.py:358` |
| V-6 | Retirados `fotoPendente`, `naoLido`, `anterior` e `foto` da abertura. `app/templates/chamados/painel_gestao.html:297`, `:312` |
| V-7 | Relógio avança explicitamente após cada resposta da prova de decisão. A afirmação original permanece. `app/chamados/tests/test_smoke_central_limpa.py:279`, `:301` |

A causa exata do vermelho anterior em V-7 permanece [nao verificado].

### Corridas da V-1

Resultados esperados pela implementação, com execução [nao verificado].

| Sequência | Número a cada passo |
|---|---|
| A e B não lidas, B responde primeiro, A responde depois | 2 → 1 → 0 |
| Fotografia anterior entregue após ambas as leituras | 0 → 0 |
| Fotografia posterior com mensagem nova | 0 → 1 |
| Outra aba lê A, placar atualizado, A aberta nesta aba | 2 → 1 → 1 |
| Mensagem nova com B já aberta, placar atualizado, reabertura | 0 → 1 → 0 |
| Abertura falha com uma pessoa não lida | 1 → 1 |

Provas em `app/chamados/tests/test_smoke_central_limpa.py:234-257`.

### Teto contra a BASE

Medido com `git diff --numstat HEAD`.

| Arquivo | Entram | Saem | Saldo |
|---|---:|---:|---:|
| `services/painel.py` | 5 | 3 | +2 |
| `views.py` | 8 | 7 | +1 |
| `painel_gestao.html` | 21 | 24 | −3 |
| **Produto** | **34** | **34** | **0** |
| `test_central_rapida.py` | 7 | 20 | −13 |
| `test_smoke_central_limpa.py` | 41 | 30 | +11 |
| `test_selo_volta_ao_contexto.py` | 4 | 2 | +2 |
| **Testes** | **52** | **52** | **0** | [nao verificado]

O saldo solicitado fecha. A contagem bruta contra o pai da base, também conferida, resulta em **81 linhas de produto e 163 de teste adicionadas**. O teto bruto precisa de conferência pelo Code. [nao verificado]

### Oito defeitos para plantar

Quedas previstas, com execução [nao verificado].

| # | Trecho literal → troca | Prova que deve cair |
|---:|---|---|
| 1 | `lidas + aberturas_lidas > 0` → `False` | `test_abertos_so_no_resumo_mensagens_e_no_recorte`, `views.py:1047` |
| 2 | `'X-Fio-Lido-Em'` carimbado em `cabecalhos_leitura` → carimbar após `resposta_render` | `test_abertos_so_no_resumo_mensagens_e_no_recorte`, `views.py:1108` |
| 3 | `if (!leu) return;` → apagar | `test_leituras_em_ordem_inversa_e_fotografias`, `painel_gestao.html:317` |
| 4 | `(!fe.dataset.urgencia \|\| limpou)` → `limpou` | `test_leituras_em_ordem_inversa_e_fotografias`, `painel_gestao.html:319` |
| 5 | `Paginator([g for g in lista if g['cid'] not in retidos or g['cid'] in base['pessoas_nao_lidas']], 25)` → `Paginator(lista, 25)` | `test_decisoes_restauram_retencao_e_marca`, `services/painel.py:504` |
| 6 | `reversed(request.GET.getlist('abertos'))` → `request.GET.getlist('abertos')` | `test_abertos_so_no_resumo_mensagens_e_no_recorte`, `views.py:863` |
| 7 | `.slice(-100)` → `.slice(0,100)` | `test_decisoes_restauram_retencao_e_marca`, `painel_gestao.html:301` |
| 8 | Encaminhar Mensagens da Detalhada a `fotografiaMensagens` nos dois escritores, retirando as condições de modo das linhas 371 e 422 | `test_lavrado_velho_so_atualiza_equipe`, `painel_gestao.html:371` |

A prova simples R4 foi substituída pelos casos de duas abas e reabertura. A prova de troca de página e pílula foi incorporada à decisão com 26 pessoas. `app/chamados/tests/test_smoke_central_limpa.py:243`, `:290-298`.

**LEI-AKITA:** origem=`app/chamados/views.py:1036`, testemunha=quantidade marcada pelos escritores existentes, RED=`app/chamados/tests/test_smoke_central_limpa.py:216`, quem-mais-le=gaveta, placar e Raio-X, juízes novos=0, padrão=Single Source of Truth.

**AVISO AO RONALD:** caso de origem a 1920, diferença de até 2 px e certificação das provas [nao verificado]. B4 permanece registrado em `app/docs/BACKLOG.md:3595`, fora do escopo autorizado desta volta.

**PERGUNTAS DE LEI: 0.**

## 31/12 08:08 · sessao b16ddce79f52 · O280 · construtor · origem=Code

RESUMO: achado | proximo: Code executar suíte e RED-CERTO | onde: app/ponto/calculador/cadastro.py:57

### Entrega

- **T-1:** causa única `sem vinculo no dia`, conforme o retorno da juíza. (`app/ponto/calculador/cadastro.py:57`)
- **T-2:** casos 13 e 19 ajustados, preservada a exigência de exatamente uma causa. (`app/ponto/tests/test_v3_cadastro_por_dia.py:36`, `:41`, `:70`)
- **T-3:** duas permissões nominais com predicado literal e cardinalidade exata por carregador. Docstring ajustado. (`app/ponto/tests/test_o273_recusa_do_sistema_envelhece.py:511`, `:519`, `:554-562`)

### Teto

Conferido por `git diff --numstat HEAD`.

| Arquivo | Entram | Saem |
|---|---:|---:|
| cadastro.py | 1 | 6 |
| test_v3_cadastro_por_dia.py | 2 | 2 |
| test_o273_recusa_do_sistema_envelhece.py | 15 | 10 |
| **Produto** | **1/5** | 6 |
| **Testes** | **17/20** | 12 | [nao verificado]

`git diff --check HEAD` passou. Diff restrito aos três arquivos autorizados. [nao verificado]

### Cinco defeitos para plantar

| Plantio | Troca literal | RED esperado |
|---|---|---|
| 1 | Restaurar `ger = getattr(cel, 'escala_geradora_id', None)` e o ramo `if ger` original. | `test_o_censo_que_IMPEDE_a_declaracao_e_MEDIDO_a_cada_run` (`app/escala/tests/test_contract_juiz_escala.py:223`) |
| 2 | Restaurar `buraco = any(v.data_fim and v.data_fim < dia for v in vs) and any(v.data_inicio and v.data_inicio > dia for v in vs)` no cadastro. | `test_o_censo_e_a_lista_congelada_nos_dois_sentidos` (`app/escala/tests/test_contract_juiz_escala.py:373`) |
| 3 | `estado=DecisaoHE.NAO` → `estado=DecisaoHE.AUTORIZADO` | `test_MORDE_todo_leitor_de_decisao_passa_por_vigentes` (`app/ponto/tests/test_o273_recusa_do_sistema_envelhece.py:561`) |
| 4 | Retirar `\| DecisaoHE.objects.filter(origem=DecisaoHE.ORIGEM_SISTEMA, estado=DecisaoHE.NAO)` | Mesmo selo, pela entrada ausente (`app/ponto/tests/test_o273_recusa_do_sistema_envelhece.py:562`) |
| 5 | Retirar `DecisaoHE.objects.vigentes() \|` | `test_carga_lote_um_e_trinta` (`app/ponto/tests/test_o280_bateria_da_lei.py:6604-6613`) |

### Dinheiro

Os dois carregadores preservam o predicado da recusa envelhecida da L-097. (`app/ponto/motor_calculo_v2.py:1672`, `app/ponto/calculador/dia_e_pares.py:88`)

Suíte, RED dos cinco plantios e igualdade dos valores pagos nas quatro competências **[nao verificado]**. Certificação reservada ao Code e ao opus verificador. [nao verificado]

## 31/12 08:07 · sessao f815981f3b65 · VINCULAR-UI · construtor · origem=Code

RESUMO: verde | proximo: Code certificar RED-CERTO, mutantes, suíte e fotos | onde: app/colaboradores/tests/test_vincular_linha.py:50

Peça 1 entregue na cópia. A execução das provas e as medidas reais de navegador estão [nao verificado].

### Entrega

| Decisão | Implementação |
|---|---|
| L-1 | Inicial, nome, empresa e alfinete. `app/templates/colaboradores/partials/vinculo_row.html:10` |
| L-2 | Matrícula, posto e pílulas compactas. `vinculo_row.html:6`, `:23`, `:38`, `:49` |
| L-3 | Ficha curta opcional, pausas completas, horário, dica e fallback escapado. `app/core/templatetags/hasner_filters.py:77` |
| L-4 | Assinatura atualizada. `app/core/juizes.py:1032` |
| L-5 | Tarja na primeira célula e seleção azul. `app/templates/colaboradores/vincular.html:16` |
| L-6 | Botão nativo, foco sem rolagem e restauração após swap. `vincular.html:117`, `:146` |
| L-7 | Seis colunas, chaves históricas, reticências e largura inicial da escala. `vinculo_row.html:6`, `vincular.html:22`, `:63` |
| L-8 | Vão removido e indicador de espera preservado. `vincular.html:9`, `:43` |
| L-9 | Duas classes compartilhadas. `app/static/css/hasner-ponto.css:483` |
| L-10 | Contrato da linha antiga preservado e prova de propagação do clique. `vinculo_row.html:2`, `app/colaboradores/tests/test_vincular_linha.py:80` |
| L-11 | Provas de geometria, ordenação, teclado e quatro contratos da ficha longa. `test_vincular_linha.py:50`, `:80`, `:97` |
| L-12 | Prova específica no Modelo da Casa, restrita a 1920 e 1366. `app/core/tests/test_modelo_da_casa.py:89` |

### Teto

| Categoria | Entradas | Limite |
|---|---:|---:|
| Produto | 65 | 88 |
| Testes | 126 | 126 | [nao verificado]

Contagem pelo `git diff --numstat HEAD`, incluindo as 118 linhas do arquivo novo medidas por `git diff --no-index`.

### Oito defeitos para plantar

| Nº | Sítio | Troca literal | Teste esperado | [nao verificado]
|---|---|---|---|
| 1 | `vincular.html:22` | `font-size:12px` → `font-size:13px` | `test_medidas_e_ordenacao` |
| 2 | `vincular.html:22` | `white-space:nowrap` → `white-space:normal` | `test_medidas_e_ordenacao` |
| 3 | `hasner_filters.py:100` | `pausas.replace('–', '-')` → `pausas.split(' e ')[0].replace('–', '-')` | `test_quatro_contratos_longos_e_forma_curta` |
| 4 | `hasner_filters.py:77` | `curta=False` → `curta=True` | `test_quatro_contratos_longos_e_forma_curta` |
| 5 | `vincular.html:17` | `.vinc-pendente>td:first-child{box-shadow:inset 3px 0 #f59e0b;}` → `.vinc-pendente{border-left:3px solid #f59e0b;}` | `test_medidas_e_ordenacao` |
| 6 | `vincular.html:16` | `#tbody-vinculos .vinc-row.ativo td` → `.vinc-row.ativo td` | `test_mouse_teclado_e_swap` |
| 7 | `vinculo_row.html:10` | Acrescentar ao botão `onclick="abrirPainelVinculo({{ d.colaborador.pk }}, this.closest('tr'))"` | `test_mouse_teclado_e_swap` |
| 8 | `vinculo_row.html:23` | `data-value="{{ d.posto_atual.nome\|default:'zzz' }}"` → `data-value="{% if d.sem_posto %}A definir{% else %}{{ d.posto_atual.nome }}{% endif %}"` | `test_medidas_e_ordenacao` |

Mordidas dos mutantes [nao verificado]. As provas correspondentes estão em `app/colaboradores/tests/test_vincular_linha.py:50`, `:80` e `:97`.

Pendente para a sessão: RED-CERTO, execução dos mutantes, suíte e fotos antes/depois [nao verificado]. [nao verificado]

## 31/12 08:05 · sessao 20bb402aa918 · TROCA-DE-POSTO-SEM-VINCULO · leitura · origem=Code

RESUMO: achado | proximo: rodar lista.py em produção somente leitura e dinheiro.py na sombra | onde: app/escala/folgas.py:767

**Há uma recusa importante para Ronald:** uma folga lançada à mão até 31 dias antes ou depois da data proposta pode impedir a troca de posto inteira. [app/escala/folgas.py:764]

Dos 71 colaboradores do aval, 47 pertencem aos grupos inicialmente elegíveis e 24 aos grupos excluídos. Ainda faltam aplicar as exclusões individuais e o mínimo de 20 batidas no outro posto. A quantidade final e o impacto financeiro em produção são [nao verificado].

Os três anexos foram considerados pelo conteúdo fornecido na mensagem. Os programas abaixo foram conferidos por leitura estática, sem execução.

## 1. `lista.py`

Preserva o universo, a ordem de classificação, o centroide, os colegas e o juiz da x_2. Usa os identificadores numéricos dos postos e do colaborador, incluindo a matrícula Hasner. A empresa é comparada pelo `empresa_id`. [app/ponto/services/vinculo_evidencia.py:48] [app/colaboradores/models.py:222] [app/colaboradores/models.py:304] [app/colaboradores/models.py:323]

```python
import datetime as dt
import json
from collections import Counter, defaultdict
from django.db import connection, transaction
from django.utils import timezone
from colaboradores.models import Colaborador, Posto
from colaboradores.services.feriado_do_posto import chave_ao_nascer
from escala.models import EscalaColaborador, FolgaDia
from escala.alimentacao import vinculo_do_dia_carregado, tem_vigencia_declarada
from ponto.models import Batida
from ponto.services.geofence import raio_do_posto
from ponto.services.vinculo_evidencia import classificar_evidencia
from ponto.services.vinculo_na_lista import _hav
from ponto.janelas import janela_fechamento
from core.feriados import feriados_de, feriados_do_colab

PISO = dt.date(2026, 12, 21)
UM = dt.timedelta(days=1)

def tem(p):
    return p is not None and p.latitude is not None and p.longitude is not None

def longe(lat, lon, p):
    return _hav(lat, lon, float(p.latitude), float(p.longitude))

def meio(v):
    return sorted(v)[len(v) // 2]

def marca(p):
    return (p.municipio_id, p.praca_id, p.opera_em_feriado) if p else None

def feriados_anteriores(c, p, desde):
    if desde is None or desde >= PISO:
        return 0
    a = feriados_do_colab(c, desde, PISO - UM)
    b = feriados_de(p.municipio, desde, PISO - UM)
    dif = a ^ b
    for d in a & b:
        e = vinculo_do_dia_carregado(c, d)
        if e and e.posto_id != p.pk:
            if chave_ao_nascer(p, e.tipo_escala, c.cargo, e.trabalha_em_feriado) != e.trabalha_em_feriado:
                dif.add(d)
    return len(dif)

def main():
    hoje = timezone.localdate()
    vinc = {}
    for e in EscalaColaborador.objects.filter(ativa=True, colaborador__situacao='ativo', colaborador__empresa_id__in=(2, 3, 4)).select_related('posto', 'tipo_escala').order_by('data_inicio'):
        vinc[e.colaborador_id] = e
    cs = {c.pk: c for c in Colaborador.objects.filter(pk__in=vinc).select_related('posto', 'empresa')}
    alvo = sorted(pk for pk, c in cs.items() if vinc[pk].posto_id != c.posto_id)
    postos = [p for p in Posto.objects.filter(ativo=True) if tem(p)]
    pts, cent, time = defaultdict(list), {}, defaultdict(list)
    for cid, lat, lon, ts in Batida.objects.filter(colaborador_id__in=cs, timestamp__date__gte=hoje-dt.timedelta(days=90), latitude__isnull=False, longitude__isnull=False, gps_accuracy__isnull=False).order_by('timestamp').values_list('colaborador_id', 'latitude', 'longitude', 'timestamp'):
        pts[cid].append((float(lat), float(lon), timezone.localtime(ts).date()))
    mes = {cid: [x for x in v if x[2] >= hoje-dt.timedelta(days=30)] for cid, v in pts.items()}
    for cid, v in mes.items():
        if v:
            cent[cid] = (meio([x[0] for x in v]), meio([x[1] for x in v]))
    for pk, c in cs.items():
        time[c.posto_id].append(pk)

    def juiz(pk, posto):
        v, (clat, clon) = mes[pk], cent[pk]
        disp = meio([_hav(clat, clon, x[0], x[1]) for x in v])
        outros = sorted((longe(clat, clon, p), p.pk, p) for p in postos if p.pk != posto.pk)
        cols = [x for x in time[posto.pk] if x in cent]
        juntos = [x for x in cols if _hav(clat, clon, *cent[x]) <= 150]
        r, _ = classificar_evidencia(n=len(v), dispersao=disp, dist_atual=longe(clat, clon, posto), raio_atual=raio_do_posto(posto), dist_proximo=outros[0][0], raio_proximo=raio_do_posto(outros[0][2]), frac_colegas_mesmo_ponto=len(juntos)/len(cols) if cols else 0.0, colegas_no_ponto=len(juntos))
        return r, outros[0][2]

    grupos, acoes, cruzado, lista = Counter(), Counter(), Counter(), []
    anteriores = feriados = 0
    for pk in alvo:
        c, e, certo = cs[pk], vinc[pk], None
        v, r, acao = mes.get(pk, []), 'poucas batidas no mes', 'fora'
        if len(v) >= 10:
            rf = juiz(pk, c.posto) if tem(c.posto) else ('sem_posto', None)
            rv = juiz(pk, e.posto) if tem(e.posto) else ('sem_coordenada', None)
            if rf[0] == rv[0] == 'ok':
                r, certo, acao = 'nos dois, vizinhos', c.posto, 'escala'
            elif rf[0] == 'ok':
                r, certo, acao = 'FICHA certa', c.posto, 'escala'
            elif rv[0] == 'ok':
                r, certo, acao = 'ESCALA certa', e.posto, 'ficha'
            elif 'coordenada_errada' in (rf[0], rv[0]):
                r = 'pino do posto errado'
            elif 'vinculo_divergente' in (rf[0], rv[0]):
                r, certo, acao = 'OUTRO posto', rf[1] if rf[0] == 'vinculo_divergente' else rv[1], 'ambos'
            elif 'itinerante' in (rf[0], rv[0]):
                r = 'circula entre lugares'
            else:
                r = 'lugar sem posto cadastrado'
        la = [x[2] for x in pts[pk] if certo and longe(x[0], x[1], certo) <= raio_do_posto(certo)]
        desde = min(la, default=None)
        n30 = sum(d >= hoje-dt.timedelta(days=30) for d in la)
        data = max(PISO, desde) if desde else None
        motivo = [r] if acao == 'fora' else []
        if pk == 398: motivo.append('exclusao expressa 398')
        if certo and certo.empresa_id != c.empresa_id: motivo.append('troca empresa')
        if r == 'OUTRO posto' and n30 < 20: motivo.append('menos de 20 batidas la')
        if certo and not desde: motivo.append('sem primeira batida observada la')
        if motivo: acao = 'fora'
        me = bool(certo and marca(certo) != marca(e.posto))
        mf = bool(certo and marca(certo) != marca(c.posto))
        modo = ('só troca' if e.data_inicio >= data else 'parte') if data else '-'
        atual = vinculo_do_dia_carregado(c, data-UM) if data else None
        folga31 = bool(data and atual and FolgaDia.objects.filter(escala_colaborador=atual, calendario_origem__isnull=True, data__range=(data-dt.timedelta(days=31), data+dt.timedelta(days=31))).exists())
        futuros = sum(tem_vigencia_declarada(x) for x in c.escalas.filter(data_inicio__gte=data)) if data else 0
        ant = feriados_anteriores(c, certo, desde) if certo else 0
        grupos[r] += 1
        acoes[acao] += 1
        cruzado[(r, acao)] += 1
        anteriores += ant
        feriados += acao != 'fora' and (me or mf)
        print(pk, c.matricula_hasner, r, acao, 'ficha', c.posto_id, 'escala', e.posto_id, 'certo', certo.pk if certo else None, 'data', data, 'primeira90', desde, 'batidas30', n30, modo, 'feriado_escala', me, 'feriado_ficha', mf, 'feriados_anteriores_potenciais', ant, 'folga31', folga31, 'vinculos_desde', futuros, 'janela', janela_fechamento(1, 2027, c.empresa), 'motivo', ', '.join(motivo))
        if acao != 'fora':
            lista.append(dict(cid=pk, ec=e.pk, empresa=c.empresa_id, ficha_de=c.posto_id or 0, escala_de=e.posto_id, certo=certo.pk, data=data.isoformat(), inicio_ec=e.data_inicio.isoformat(), acao=acao))
    assert sum(grupos.values()) == sum(acoes.values()) == len(alvo)
    print('TOTAL', len(alvo), 'aval', 71, 'hoje', hoje, 'grupos', dict(grupos), 'acoes', dict(acoes), 'cruzado', dict(cruzado), 'muda_feriado_elegiveis', feriados, 'feriados_anteriores_potenciais', anteriores)
    print('LISTA_JSON', json.dumps(lista, ensure_ascii=True))

with transaction.atomic():
    with connection.cursor() as cursor:
        cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")
    main()
```

**Leitura da data.** A primeira batida é a primeira evidência encontrada dentro dos 90 dias. Se ela for anterior a 21/12, a data proposta será 21/12. Uma presença anterior à própria janela permanece [nao verificado]. O programa também conta possíveis divergências de calendário ou chave de feriado anteriores ao corte, usando o vínculo que respondia pelo dia. [app/core/feriados.py:135] [app/colaboradores/services/feriado_do_posto.py:194]

O número original de 18 pessoas com mudança de feriado não é necessariamente o resultado da lista ampliada, que inclui os postos vizinhos e a comparação pelo lado da ficha. [nao verificado]

## 2. `dinheiro.py`

Colar o conteúdo de `LISTA_JSON` no literal `LISTA`. O programa utiliza a mesma função invocada pela emissão da folha, calcula também os eventos destinados ao TXT e desfaz cada ensaio individual e a transação externa. [app/folha/views.py:259] [app/folha/export.py:449] [app/config/settings/sombra.py:29]

```python
LISTA = []  # Colar aqui a lista produzida por lista.py.

import datetime as dt
from collections import Counter, defaultdict
from decimal import Decimal
from django.conf import settings
from django.db import connection, transaction
from django.utils import timezone
from freezegun import freeze_time
from colaboradores.models import Colaborador, Posto
from colaboradores.services.vinculo import levar_vinculo_para_posto
from colaboradores.services.colaborador import salvar_inteiro
from colaboradores.services.historico_vinculo import registrar_mudanca
from chamados.models import PerguntaDisputa
from escala.models import EscalaColaborador
from folha.export import (
    travar_entrega, EntregaNaoTravada, classificar_export,
    eventos_do_fechamento_da_competencia,
)
from ponto.models import FechamentoMensal
from ponto.services.fechamento import recalcular_fechamento_mes, GUARDA_COMPETENCIA
from ponto.catalogo.ausencias import invalidar_cache

MES, ANO = 1, 2027
PISO = dt.date(2026, 12, 21)

def conta(cid, empresa, agora):
    invalidar_cache()
    f = recalcular_fechamento_mes(
        MES, ANO, empresa_id=empresa, colaborador_ids=[cid],
        somente_leitura=True, retornar_objeto=True,
        propagar_falha=True, agora=agora,
    ).get(cid)
    if f is None:
        raise RuntimeError('sem fechamento calculado')
    valores = {}
    for campo in f._meta.concrete_fields:
        k = campo.name
        if k.startswith(('horas_', 'minutos_')) or k == 'saldo_banco_horas':
            v = getattr(f, k)
            fator = 1 if k.startswith('minutos_') else 60
            valores[k] = None if v is None else Decimal(str(v)) * fator
    for evento, v in eventos_do_fechamento_da_competencia(f):
        valores['evento.' + evento] = Decimal(round(float(v) * 100)) * Decimal('0.6')
    gravados = dict(FechamentoMensal.objects.filter(
        colaborador_id=cid, mes=MES, ano=ANO
    ).values_list('colaborador_id', 'turnos_abertos'))
    item = classificar_export(f.colaborador.empresa, MES, ANO,
                             fechamentos=[f], abertos_gravados=gravados)[0]
    return valores, (item['status'], item['motivo'])

def verificar(r, c, p, inicio):
    e = EscalaColaborador.objects.filter(colaborador=c, ativa=True).order_by('data_inicio').last()
    if (c.pk == 398 or c.situacao != 'ativo' or not p.ativo
            or inicio < PISO or c.empresa_id != p.empresa_id
            or c.empresa_id != r['empresa'] or (c.posto_id or 0) != r['ficha_de']
            or e is None or e.pk != r['ec'] or e.posto_id != r['escala_de']
            or e.data_inicio.isoformat() != r['inicio_ec']):
        raise ValueError('Cadastro divergiu da lista ou pessoa excluída.')
    if r['acao'] not in ('escala', 'ficha', 'ambos'):
        raise ValueError('Ação inválida.')
    if r['acao'] == 'escala' and c.posto_id != p.pk:
        raise ValueError('Destino diverge da ficha.')
    if r['acao'] == 'ficha' and e.posto_id != p.pk:
        raise ValueError('Destino diverge da escala.')

def main():
    assert settings.SETTINGS_MODULE == 'config.settings.sombra'
    assert connection.schema_name == 'juliani'
    assert connection.get_autocommit()
    assert (MES, ANO) not in GUARDA_COMPETENCIA
    with connection.cursor() as cur:
        cur.execute('SELECT current_database()')
        assert cur.fetchone()[0] == 'sombra'
    assert len({r['cid'] for r in LISTA}) == len(LISTA)
    agora = timezone.now()
    hoje = timezone.localdate(agora)
    soma, desconhecidos, n = defaultdict(Decimal), Counter(), Counter()
    with freeze_time(agora), transaction.atomic():
        for r in sorted(LISTA, key=lambda x: x['cid']):
            cid, c = r['cid'], None
            try:
                with transaction.atomic():
                    inicio = dt.date.fromisoformat(r['data'])
                    p = Posto.objects.get(pk=r['certo'])
                    travar_entrega(r['empresa'])
                    PerguntaDisputa.trava_na_ordem(cid)
                    c = Colaborador.objects.get(pk=cid)
                    verificar(r, c, p, inicio)
                    antes, txt_a = conta(cid, c.empresa_id, agora)
                    levar_vinculo_para_posto(c, p, inicio, hoje=hoje, autor=None)
                    if r['acao'] in ('ficha', 'ambos'):
                        anterior = c.posto
                        c.posto = p
                        salvar_inteiro(c, 'posto')
                        registrar_mudanca(c, 'posto', str(anterior or '-'), str(p),
                                          hoje, posto=p, motivo='transferencia')
                    depois, txt_b = conta(cid, c.empresa_id, agora)
                    transaction.set_rollback(True)
                mudou = txt_a != txt_b
                for campo in sorted(antes.keys() | depois.keys()):
                    a, b = antes.get(campo), depois.get(campo)
                    if a == b:
                        continue
                    mudou = True
                    delta = b - a if a is not None and b is not None else None
                    print(cid, campo, 'antes_min', a, 'depois_min', b, 'delta_min', delta)
                    if delta is None:
                        desconhecidos[campo] += 1
                    else:
                        soma[campo] += delta
                if txt_a != txt_b:
                    print(cid, 'classificacao_TXT', txt_a, '->', txt_b)
                n['mudou' if mudou else 'sem_delta'] += 1
            except (ValueError, EntregaNaoTravada) as exc:
                frase = str(exc)
                if c:
                    for segredo in (c.nome, c.cpf):
                        if segredo:
                            frase = frase.replace(segredo, '[oculto]')
                print(cid, 'RECUSA', frase)
                n['recusa'] += 1
            except Exception as exc:
                print(cid, 'FALHA', type(exc).__name__)
                n['falha'] += 1
        transaction.set_rollback(True)
    for k in sorted(soma.keys() | desconhecidos.keys()):
        print('SOMA', k, 'delta_min_conhecido', soma.get(k, 0),
              'deltas_desconhecidos', desconhecidos[k])
    print('TOTAL', len(LISTA), dict(n), 'hoje', hoje)

main()
```

### Qual é a conta que paga?

`recalcular_fechamento_mes`, com `somente_leitura=True` e `retornar_objeto=True`. A emissão do TXT utiliza o resultado dessa função para classificar os colaboradores e montar as rubricas. [app/folha/views.py:259] [app/folha/views.py:314]

- Cada chamada recarrega as células, os feriados e os vínculos. O objeto mensal é reconstruído e seus campos calculados são sobrescritos. Assim, a segunda chamada enxerga as escritas da própria transação. [app/ponto/services/fechamento.py:840] [app/ponto/services/fechamento.py:849] [app/ponto/services/fechamento.py:910] [app/ponto/services/fechamento.py:1199]
- Os caches da última batida e da escala certa nascem dentro da apuração. O cache persistente do catálogo de ausências é invalidado explicitamente pelo programa. O memo de janela da folha guarda o início por empresa e competência. [app/ponto/services/fechamento.py:869] [app/ponto/services/fechamento.py:1242] [app/ponto/catalogo/ausencias.py:263] [app/folha/export.py:1275]
- A troca agenda efeitos posteriores ao commit, incluindo recálculo, rejunção e reavaliação de faltas. O rollback descarta esses callbacks. A medição é da conta imediatamente após a alteração cadastral e das células. O efeito financeiro eventual desses callbacks permanece [nao verificado]. [app/ponto/portas/celula.py:645] [app/ponto/portas/celula.py:659] [nao verificado]

Os campos mensais de horas são convertidos para minutos preservando a precisão disponível. A emissão fornece quantidades de horas centesimais e dias. O valor final em reais calculado pelo Domínio permanece [nao verificado]. [app/ponto/models.py:417] [app/ponto/models.py:437] [app/folha/export.py:38]

## 3. A função aceita 21/12 no passado?

**Sim, condicionalmente, tanto em 31/12/2026 quanto em 02/01/2027.** A função recebe `inicio` explicitamente e utiliza a véspera dele para encontrar o vínculo anterior. Pode encerrá-lo nessa véspera e criar o sucessor com início em 21/12. [app/colaboradores/services/vinculo.py:1238] [app/colaboradores/services/vinculo.py:1261] [app/colaboradores/services/vinculo.py:1272]

| Situação | Comportamento | Fonte |
|---|---|---|
| Dia anterior a 21/12 | Permanece fora do alcance da troca | app/colaboradores/services/vinculo.py:1253 |
| Célula editada à mão | Preserva o conteúdo e altera a geradora e o identificador do vínculo no DNA | app/ponto/portas/celula.py:371 |
| Célula gerada já vivida | Pode ter trabalho, DNA e geradora reescritos | app/ponto/portas/celula.py:374 |
| Célula futura | Também desfaz o julgamento anterior | app/ponto/portas/celula.py:383 |
| Competência entregue | Recusa a troca inteira | app/colaboradores/services/vinculo.py:1259 |
| Folga manual próxima | Pode recusar a troca inteira | app/escala/folgas.py:767 |

Com `hoje=02/01`, os dias 01/01 e 02/01 já recebem o tratamento de dias vividos. Com `hoje=31/12`, recebem o tratamento de futuras. [app/ponto/portas/celula.py:383]

A guarda da competência entregue contempla também holerite publicado. [app/folha/export.py:772] [nao verificado]

## 4. Janeiro começa em 21/12?

Começa em **21/12/2026 e termina em 20/01/2027 se o corte da empresa for 21**. Esse é o default do modelo. O fechamento consulta o corte efetivo de cada empresa. [app/colaboradores/models.py:46] [app/ponto/janelas.py:22] [app/ponto/janelas.py:66] [app/ponto/services/fechamento.py:875]

O valor efetivamente cadastrado nas empresas 2, 3 e 4 está [nao verificado]. Por isso a lista imprime a janela de cada pessoa.

## 5. O que Ronald precisa saber antes do aval

- **Folgas manuais podem impedir a correção.** A coluna `folga31` antecipa uma das recusas da porta. [app/escala/folgas.py:767]
- **A troca alcança todos os vínculos com vigência declarada que começam desde a data indicada.** Isso inclui vínculos posteriores ao escolhido pela sonda. Até uma ação classificada como `ficha` pode alcançar outros vínculos. [app/colaboradores/services/vinculo.py:1244] [app/colaboradores/services/vinculo.py:1274]
- **O dinheiro pode mudar por outros motivos além do feriado.** A praça participa da resolução da convenção coletiva, e o posto pode determinar a carga semanal aplicável. [app/core/regua_cct.py:378] [app/core/regua_cct.py:390] [app/core/regua_cct.py:418]

Esses três pontos justificam apresentar a lista fechada junto com o resultado individual da sombra antes da autorização de gravação. As identidades dos 71, as recusas efetivas e os valores financeiros continuam [nao verificado].

## 31/12 08:04 · sessao b6e40b4a650f · - · - · origem=Ronald (tmux)

NC4 e AP20 conferidos e blocos de medição encaminhados ao agente principal.

- NC4 1/3: condição literal e guarda ato × projeção confirmadas. `app/chamados/management/commands/validar_classe_a.py:39-42,81`.
- NC4 2/3: a diferença de ordenação antecede o limite global de 200 perguntas. `app/api/views_mensageria.py:558`, `app/chamados/juizes.py:2002`, `mensageria/nucleo/ferramentas.py:198-218`.
- NC4 3/3: o chat conta todos os elegíveis, enquanto o juiz limita o lote. `mensageria/nucleo/ferramentas.py:1533,1542`, `app/chamados/services/validacao.py:1603-1608`.
- AP20: condição literal confirmada. A guarda de resposta é pura. `app/api/views.py:2517-2520`, `app/chamados/services/disputa_emissao.py:1610-1639`.

A leitura encontrou uma chamada indireta a `get_or_create` pelo juiz da tranca. O contexto oficial `tranca_em_lote`, alimentado por consulta somente leitura do usuário de sistema, evita esse caminho. `app/core/utils.py:19`, `app/chamados/juizes.py:1347-1373,1430-1436`.

Tempo e números produtivos [nao verificado].

## 31/12 08:03 · sessao 4f423019b7c2 · - · - · origem=Ronald (tmux)

- **HL31** — condição e linha exatas em `app/holerite/views.py:1080`. A gaveta usa `_filtrar_universal`, que inclui os estados do grupo sem ciência em `app/holerite/matriz.py:379-380`.
- **HL07** — condições e linhas exatas em `app/holerite/views.py:299,306-307` e `app/holerite/matriz.py:262,265`. A atribuição das pessoas pode ser feita em lote e conferida contra a agregação do juiz real em `matriz.py:154-160`. Os dois lugares produzem o mesmo conjunto divergente.
- **HL27** — a medida da prova persistente pode usar `entrega_comprovada` com sessão vazia e restringir titulares com conta, conforme `app/holerite/views.py:1491-1508`, `app/colaboradores/models.py:353` e `app/templates/holerite/meus.html:26-35`. Histórico de cliques [nao verificado].
- **FE08 tela** — condição e linha exatas em `app/templates/ferias/saldo.html:70`. O juiz puro recebe a data de hoje em `app/ferias/models.py:342-343`.
- **FE07** — o juiz real pode ser chamado sobre os estados carregados em lote, preservando a interface de `exclude().exists()`, conforme `app/ferias/models.py:247-248`. A outra condição consta de `app/ferias/services.py:889-890`.
- **FE25** — `vencendo` é puro e usa somente os campos do período em `app/ferias/models.py:99-106,220-222,257-263`. A condição da lista está em `app/ferias/views.py:65`.

As três amostras da primeira leitura conferidas, HL31, HL07 1/2 e FE08 tela, têm condições literais e coordenadas corretas. Código dos blocos enviado ao agente principal. Execução em produção [nao verificado].

## 31/12 08:03 · sessao b843c8254cf0 · - · - · origem=Ronald (tmux)

Parte A concluída. Sugiro 11 lugares já curados e AP28 ainda refazendo a conta.

AP28 tem divergência demonstrável para código contendo apenas espaços. O juiz `pendencias_do_colaborador` detecta ausência após `strip()`, enquanto o contador da API reconhece somente nulo ou vazio literal. `app/colaboradores/services/cadastro.py:26-30,49-50,84-97`, `app/api/views_mensageria.py:1292-1297`.

CO45/1 exige ressalva sobre a intenção do CSV. O botão está dentro do formulário dos filtros e transmite apenas mês e ano. A intenção de exportar a tabela filtrada permanece [nao verificado]. `app/templates/colaboradores/beneficios_lista.html:24-60`.

Com a classificação sugerida, são 35 fichas e 55 lugares, dos quais 34 ainda refazem, 14 já curados e 7 duplicados. A conta resulta dos anexos fornecidos, cuja numeração física permanece [nao verificado].

Todas as provas e detalhes de implementação foram encaminhados ao agente principal. Nenhum arquivo foi alterado. [nao verificado] quanto ao hash Git.

## 31/12 08:03 · sessao 4365a002e9ad · O280 · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 3 | proximo: fechar brief e abrir construtor | onde: app/docs/LEIS.md:117

- O corte Ronald escolhe exatamente a opção (a) oferecida na pergunta. (anexos x_1:1 e x_2:1)
- Fatia 4: a causa única respeita a autoridade da juíza da escala. (app/escala/alimentacao.py:299-306)
- Fatia 3: a segunda permissão nominal foi autorizada expressamente, preservando o predicado da L-097 e a rejeição de leitores adicionais. (anexo x_2:1; app/ponto/tests/test_o273_recusa_do_sistema_envelhece.py:549-557)
- O teto conjunto de 5 linhas de produto, 20 de teste e uma volta corresponde ao aval. (anexo x_1:1) [nao verificado]
- A sequência 5, 6 e 7 corresponde à opção escolhida, mantidas as condições de abertura do segundo bloco. (anexos x_1:1 e x_3:7)
- O rito proposto respeita a L-110, a mão única e os portões de pouso. (app/docs/LEIS.md:138; app/docs/CORTES.md:3901-3908; .claude/skills/raias-e-pouso/SKILL.md:17-19)
- Observação 1 — A prova do dinheiro inclui a mesma hora nas duas rodadas e a medida de desempenho da batida e do recálculo. (app/docs/CORTES.md:3902)
- Observação 2 — Os avais mais recentes foram conferidos pelo texto fornecido. Seu registro na cópia está [nao verificado].
- Observação 3 — Código final das fatias, contagem efetiva do diff, plantios, suíte e igualdade financeira [nao verificado]. [nao verificado]

## 31/12 07:59 · sessao e5e50d000649 · PIRAMIDE-DOS-JUIZES · leitura · origem=Code

RESUMO: achado | proximo: consolidar os destinos e medir os casos divergentes | onde: app/docs/RELATO.md:4523

**24 lugares nas 14 fichas solicitadas, mais 1 da NK30.** A contagem considera os sítios R dos laudos antigos. `x_4_p0_c15.md:142,153,156,161,163,166-168,178,180,182-183,186,188-189`.

Os anexos foram fornecidos no corpo do pedido. A numeração de suas linhas foi reconstruída pela sequência das tabelas [nao verificado] quanto à numeração física. As referências ao código correspondem à cópia examinada.

**Sonda:** o material fornecido contém laudos anteriores, mas faltam os registros cadastrais necessários para contar pessoas e dias nas competências 12/2026 e 01/2027. As medidas produtivas permanecem [nao verificado]. Os casos abaixo são contraprovas sintéticas derivadas do código.

## Mapa dos lugares

| Ficha e quantidade histórica | Lugar atual e destino | Juiz, tela e pagamento | Caso e condição para a sonda | Dona e tamanho estimado |
|---|---|---|---|---|
| NC4 — 1/3. `x_4:182` | **AINDA REFAZ**. `app/chamados/management/commands/validar_classe_a.py:41` | `classe_do_lote`, `app/chamados/services/validacao.py:1502-1545`. Comando que valida respostas após trava e pode repercutir na apuração. `validar_classe_a.py:124-133` | Resposta do tipo escolha, afirmativa, com projeção de ato. O juiz genérico dá A e o específico do lote dá C. Condições `c = classificar_resposta_validacao(q)` e `if k == CLASSE_A:` em `validar_classe_a.py:41,81`. Pessoas e dias. Faltam perguntas, respostas e projeções. | Sem dona localizada [nao verificado]. 5–10 linhas estimadas. |
| FE09 — 1/1. `x_4:142` | **AINDA REFAZ**. `app/ferias/services.py:695-696` | `AgendamentoFerias.pode_cancelar_admin` e `pode_corrigir_concluida`, `app/ferias/models.py:346-357`. Tela de férias, correção administrativa, com efeito sobre reserva e ausências. `app/templates/ferias/_secao_colab.html:161-163`, `app/ferias/services.py:697-706`. Efeito indireto na folha, `app/folha/export.py:268-275`. | Agendamento concluído de 01/12/2026 a 15/12/2026 passa pela guarda da tela. Antes da trava, uma correção concorrente muda as datas para janeiro e o estado para agendado. A porta ainda admite o cancelamento. `recusa = AgendamentoFerias.RECUSA_ESCRITA if permitir_concluido else AgendamentoFerias.RECUSA_CANCELAMENTO`, `services.py:695`. A união das duas guardas dá igual nos quatro estados válidos. A divergência está na rota específica sob concorrência. `app/ferias/views.py:439-452,533-542`, `app/ferias/services.py:724-746`. Pessoas e dias. Faltam estados e sequência dos atos. | FERIAS-2X-FILA, `app/docs/BACKLOG.md:2584`. 3–6 linhas estimadas [nao verificado]. |
| NK25 — 1/1. `x_4:183` | **AINDA REFAZ**. `app/folha/pdf_export.py:86-101` | `_catalogo_inequivoco`, `app/folha/rubricas.py:11-14`. PDF do histórico de exportações e da folha. `app/folha/views.py:961-979`. PDF informativo. Utilização externa do TXT [nao verificado]. | Código 270 com descrições distintas A e B, rubrica ativa sem FK e uma linha no TXT com esse código. O juiz recusa a associação, mas o PDF escolhe uma descrição. `if r.catalogo_id:` e `return _cat.get(str(r.codigo_fopag).strip().lstrip('0') or '0', '')`, `pdf_export.py:91,93`. Pessoas. Faltam catálogo, associações e linhas do TXT. | Sem dona localizada [nao verificado]. 5–12 linhas estimadas. |
| NK31 — 1/1. `x_4:189` | **AINDA REFAZ**. `app/core/services/aplicacao_convencao.py:51-64` | `_aplicacao_vigente`, `app/core/regua_cct.py:237-281`. Configurações de aplicações de convenção, `app/templates/core/config/aplicacoes.html:67-71,84`. Tela informativa de cadastro. A apuração utiliza a régua em `regua_cct.py:404-432`. | Duas aplicações ativas de convenções distintas na mesma empresa e praça. Uma vigente em dezembro e janeiro e outra vencida em 30/11/2026. A tela acusa empate e o juiz encontra uma aplicação vigente. `if not linha.ativo:` e `return {k: v for k, v in por_nivel.items() if len(v) > 1}`, `aplicacao_convencao.py:61,64`. Pessoas. Faltam aplicações e vínculos. A competência de referência da tela também está indefinida. | EMPATES-SEM-VIGENCIA, `app/docs/BACKLOG.md:1830`. 8–15 linhas após definição da referência [nao verificado]. |
| FE25 — 1/1. `x_4:153` | **AINDA REFAZ**. `app/ferias/views.py:65-75` | `vencendo`, `app/ferias/models.py:257-263`, que consulta `status_de_periodo`, `:99-106`. Lista e PDF de férias. `app/relatorios/services.py:312-321`, `app/templates/ferias/lista.html:63-70`. Informativos. | Em 31/12/2026, período com estado gravado adquirido, saldo 30 e limite de concessão em 29/12/2026. A lista inclui, o juiz considera vencido. `qs = qs.filter(status='adquirido', data_limite_concessao__lte=hoje + timedelta(days=60))`, `views.py:65`. Há também diferença de posto entre lista e PDF, pois o botão encaminha empresa e situação. Pessoas. Faltam períodos, saldos, estados e postos. | Sem dona da lista localizada [nao verificado]. 3–5 linhas estimadas. |
| IN06 — 1/1. `x_4:166` | **AINDA REFAZ**. `app/templates/inteligencia/index.html:255` | `_filtros`, `app/inteligencia/views.py:48-67`. Painel Inteligência, detalhes e PDF. `index.html:255-272`. Informativos. | Período personalizado de 01/12 a 10/12/2026, com ausência em 15/12/2026. Painel respeita a data final escolhida e o detalhe recebe 31/12. Condição literal `&data_fim={{ hoje\|date:"Y-m-d" }}`, `index.html:255`. O filtro de ausências usa `Ausencia.objects.filter(data__gte=data_inicio, data__lte=data_fim)`, `views.py:88,256`. Pessoas e dias. Faltam consultas realizadas e ausências. | Sem dona localizada [nao verificado]. 4 linhas estimadas entre contexto e template. |
| NC4 — 2/3. `x_4:182` | **AINDA REFAZ**. `mensageria/nucleo/ferramentas.py:198-218` | `fila_validar_classificada`, `app/chamados/services/validacao.py:1583-1608`. Proposta intermediária da IA. A porta atual recompõe os refs canônicos antes de apresentar e assinar o lote. `app/core/views_ia.py:137-162,195-200`. | 201 perguntas A, com ordem de resposta diferente da ordem dos dias de evento. A seleção dos primeiros 200 pode diferir. `if classe == 'a_obvio':`, `if ref is not None and ref not in refs:` e `'refs': refs[:TETO_LOTE],`, `ferramentas.py:198,200,218`. Pessoas e dias. A divergência do JSON intermediário é demonstrável. Divergência efetiva após a porta atual [nao verificado]. | Sem dona localizada [nao verificado]. 10–25 linhas estimadas. |
| NC4 — 3/3. `x_4:182` | **AINDA REFAZ**. `mensageria/nucleo/ferramentas.py:1533` | `fila_validar_classificada`, `app/chamados/services/validacao.py:1583-1608`. Chat informa quantidade validável, Central apresenta o lote limitado. `app/chamados/views_cobrar.py:397-414,464-472`. | 201 respostas A no mesmo universo. Chat informa 201 elegíveis e a prévia do lote contém 200. `a = [i for i in itens if i.get('classe') == 'a_obvio']` e `'elegiveis': len(a), 'lote': _rot(a),`, `ferramentas.py:1533,1542`. Pessoas e dias. Faltam respostas e recortes por operador. | Sem dona localizada [nao verificado]. 5–15 linhas estimadas. |
| IN07 — 1/4. `x_4:167` | **AINDA REFAZ**. `app/inteligencia/views.py:168` | `LinhaTransporte.custo_mensal`, `app/colaboradores/models.py:979-985`. Cartão de custo VT, `app/templates/inteligencia/index.html:207`. Estimativa informativa. | Passagem R$ 0,10, três viagens e 22 dias úteis. Juiz Decimal = 6,60. Fórmula float = 6,600000000000001. `sum(float(lt.valor_passagem) * lt.viagens_dia * dias_uteis for lt in qs_lt)`, `views.py:168`. Pessoas. Faltam linhas de transporte e valores. Diferença monetária após formatação do cartão [nao verificado]. | Sem dona localizada [nao verificado]. 1 linha no sítio e limpeza compartilhada de até 4 linhas estimadas. |
| IN07 — 2/4. `x_4:167` | **AINDA REFAZ**. `app/inteligencia/views.py:475` | `LinhaTransporte.custo_mensal`, `app/colaboradores/models.py:979-985`. Detalhe do custo VT, `app/inteligencia/views.py:475-481`. Informativo. | Mesmo cadastro da linha anterior. `custo = float(lt.valor_passagem) * lt.viagens_dia * dias_uteis`, `views.py:475`. Divergência numérica bruta. Exibição em duas casas decimais, `:481`. Pessoas. Faltam linhas e valores. | Sem dona localizada [nao verificado]. 1 linha no sítio, com limpeza compartilhada. |
| H15 — 1/2. `x_4:178` | **AINDA REFAZ**. `app/ponto/management/commands/gerar_celulas.py:128` | `TipoEscala.extra_declarada_do_dia`, `app/escala/models.py:376-390`. Congela DNA da célula. Consumido pelo espelho, `app/ponto/services/espelho.py:750-763`, e pela apuração da HE, `app/ponto/motor_calculo_v2.py:1916-1923`. | **Hoje dá igual sempre**, para uma escala válida e o mesmo dia de trabalho. `_ex_a = int(getattr(te, 'he_extra_antes_min', 0) or 0)`, `gerar_celulas.py:128`, equivale à primeira posição do retorno em `escala/models.py:390`. Pessoas e dias. Nenhum caso divergente demonstrado. | TIPO-DNA-9-CHAVES, cruzamento pelo arquivo, `app/docs/BACKLOG.md:2900`. 2 linhas conjuntamente com o lugar seguinte, estimativa [nao verificado]. |
| H15 — 2/2. `x_4:178` | **AINDA REFAZ**. `app/ponto/management/commands/gerar_celulas.py:129` | Mesmo juiz, `app/escala/models.py:376-390`. DNA gravado em `app/ponto/portas/celula.py:1691-1704`. Também consumido pelo calendário, `app/colaboradores/services/calendario.py:646-654`. | **Hoje dá igual sempre** para o mesmo domínio. `_ex_d = int(getattr(te, 'he_extra_depois_min', 0) or 0)`, `gerar_celulas.py:129`, equivale à segunda posição do retorno em `escala/models.py:390`. Pessoas e dias. Nenhum caso divergente demonstrado. | TIPO-DNA-9-CHAVES, `app/docs/BACKLOG.md:2900`. Mesmas 2 linhas conjuntas da H15. |
| NE2 — 1/1. `x_4:180` | **AINDA REFAZ**. `app/escala/services/fase_na_tela.py:25` | `EscalaColaborador.recusa_ancora_futura`, `app/escala/models.py:1205,1229-1239`. Assistente de fase mostra início de turno proposto, `app/templates/colaboradores/partials/_fase_12x36.html:20,27-29`. Tela de cadastro. | **Hoje dá igual sempre** para as mesmas datas válidas. `return max(hoje, data_inicio) if data_inicio else hoje`, `fase_na_tela.py:25`, reproduz literalmente o teto em `escala/models.py:1233`. Pessoas e datas. Nenhum caso divergente demonstrado. | Sem dona. JUIZ-UNICO-DA-ANCORA fechada em `app/docs/BACKLOG.md:1168`. Wizard pousado, `app/docs/RELATO.md:16465`. Uma expressão duplicada. Tamanho integral [nao verificado]. |
| PA10 — 1/1. `x_4:161` | **AINDA REFAZ**. `app/pautas/views.py:58` | `cancelar`, `app/pautas/services.py:322-339`. Botão de cancelar pauta, `app/templates/core/_copiloto.html:433-440`. Informativo quanto ao pagamento. | **Hoje dá igual sempre** no universo oferecido. `d['pode_cancelar'] = not p.feito_em`, `views.py:58`. A listagem já contém somente pautas próprias e não canceladas, `services.py:368-370`, `app/pautas/models.py:60-64`. Pessoas associadas às pautas [nao verificado]. | Sem dona localizada [nao verificado]. 2–4 linhas estimadas. |
| IN07 — 3/4. `x_4:167` | **AINDA REFAZ**. `app/inteligencia/views.py:175-176` | Dois respondedores reais, `index` e `api_financeiro`, `views.py:71,460`. Cartão VA e detalhe informativos. `app/templates/inteligencia/index.html:210-216`. Autoridade exclusiva do custo VA [nao verificado]. | **Hoje dá igual sempre** para mesma empresa, mês e fotografia cadastral. `ativos = qs_colab.filter(situacao='ativo', empresa=va.empresa).count()` e `custo_va += float(va.valor_mensal) * ativos`, `views.py:175-176`. O outro lugar aplica os mesmos filtros. Pessoas. | Sem dona localizada [nao verificado]. 2 linhas de fórmula no lugar. Tamanho integral [nao verificado]. |
| IN07 — 4/4. `x_4:167` | **AINDA REFAZ**. `app/inteligencia/views.py:495-496` | Respondedor correspondente `index`, `views.py:170-176`. Detalhe VA, `views.py:487-505`. Informativo. Autoridade exclusiva [nao verificado]. | **Hoje dá igual sempre** no mesmo universo. `ativos = Colaborador.objects.filter(situacao='ativo', empresa=va.empresa).count()` e `custo = float(va.valor_mensal) * ativos`, `views.py:495-496`. Ambos restringem situação ativa e empresa. Pessoas. | Sem dona localizada [nao verificado]. 2 linhas de fórmula. Tamanho integral [nao verificado]. |
| IN08 — 1/4. `x_4:168` | **AINDA REFAZ**. `app/inteligencia/views.py:132-142` | `fechamentos_da_competencia_corrente`, `app/ponto/janelas.py:117-133`, responde pelo universo. `index` e `exportar_pdf` respondem pelos totais. Painel Jornada e PDF informativos. `app/inteligencia/views.py:536-553`. | **Hoje dá igual sempre** quanto à soma de inconsistências, na mesma janela e fotografia. Ambos usam `total_inconsistencias=Sum('inconsistencias')`. `views.py:132-137,536-553`. Pessoas. Autoridade exclusiva do total [nao verificado]. | Sem dona. Registros livres TELA-72 a TELA-74, `app/docs/BACKLOG.md:3232-3234`. Tamanho integral [nao verificado]. |
| IN08 — 2/4. `x_4:168` | **AINDA REFAZ**. `app/inteligencia/views.py:403` | `index`, `views.py:142`, responde pelo alerta. Ambos consultam `fechamentos_da_competencia_corrente`. Cartão e modal Jornada, `app/templates/inteligencia/index.html:191-193`. Informativos. | **Hoje dá igual sempre** no mesmo recorte. `qs_fech = fechamentos_da_competencia_corrente(hoje, empresa_id, horas_extras__gt=10)`, `views.py:403`; painel usa `qs_fech.filter(horas_extras__gt=10).count()`, `:142`. Pessoas. Nenhum caso divergente demonstrado. | Sem dona, `app/docs/BACKLOG.md:3232-3234`. 2–6 linhas estimadas [nao verificado]. |
| IN08 — 4/4. `x_4:168` | **AINDA REFAZ**. `app/inteligencia/views.py:536-553` | `index`, `views.py:132-141`, responde pelo mesmo total. PDF executivo, `views.py:602-606,656-659`. Informativo. | **Hoje dá igual sempre** para as inconsistências no mesmo recorte. Ambos somam o campo gravado com `Sum('inconsistencias')`, `views.py:132-137,536-553`. Pessoas. Autoridade exclusiva da composição [nao verificado]. | Sem dona, `app/docs/BACKLOG.md:3233`. Tamanho integral [nao verificado]. |
| CF02 — 1/1. `x_4:163` | **AINDA REFAZ**. `app/config/crons.py:2106-2119` | `corrente`, `app/config/crons.py:1989-2033`. Ensaio da sombra, publicado em `/sombra/bloco.txt`, `bin/sombra.sh:472-480`. Arquivo de conferência. | **Hoje dá igual a ordem relativa** dos 16 elos declarados. `app/config/crons.py:1677-1960,2106-2119`. Um catálogo com descendente do primeiro irmão declarado antes do segundo irmão distinguiria as travessias. `_fim = [x['minuto'] for x in out if x['cmd'] == _enc['gatilho']]`, `crons.py:2110`. Unidade elos. Contagem por pessoa ou dia inaplicável. | Sem dona localizada [nao verificado]. 10–15 linhas estimadas. |
| IN08 — 3/4. `x_4:168` | **JA CURADO**. `app/inteligencia/views.py:417-428` | Consulta diretamente o juiz da competência e seleciona o campo de DSR já lavrado. `app/ponto/janelas.py:117-133`, `app/ponto/services/fechamento.py:1382`, `app/ponto/models.py:471`. Commit específico da cura [nao verificado]. | — | — |
| PA03 — 1/2. `x_4:156` | **NAO DEU PARA DIZER**. `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:97-142` | Chama `recalcular_fechamento_mes`, `app/ponto/services/fechamento.py:654-658`, para IDs explícitos e competência entregue. A identidade da pergunta com o outro lugar permanece [nao verificado]. | — | — |
| PA03 — 2/2. `x_4:156` | **NAO DEU PARA DIZER**. `app/escala/folgas.py:1004-1077` | Chama o mesmo recálculo em `:1049-1053`, com universo das folgas editadas e guardas próprias. Equivalência entre universos e cura histórica [nao verificado]. | — | — |
| NK28 — 1/1. `x_4:186` | **NAO DEU PARA DIZER**. `app/folha/porta_export.py:1413-1417,1438-1443` | Hoje `bloco_do_estado` consulta `estado_da_porta`. O resultado de uma tentativa medida possui juiz próprio, `resultado_de`, `:1247-1264`. A identidade do R histórico permanece [nao verificado]. | — | — |
| NK30 — 1/1, somente copiada do censo. `x_2_censo_c03b.md:78` | **JA CURADO** no censo de 21/12. | Ambos os caminhos consultavam `apurar_por_fatia`. `app/ponto/services/fechamento.py:167-209,991-994`, `app/ponto/services/espelho.py:1223-1246`. O ramo sem vigência preservava o universo de batidas da tela por corte explícito. | — | — |

## Conta por destino

| Destino | 14 fichas solicitadas | NK30 copiada | Total |
|---|---:|---:|---:|
| AINDA REFAZ | 20 | 0 | 20 |
| JA CURADO | 1 | 1 | 2 |
| SAI COM O MOTOR NOVO | 0 | 0 | 0 |
| DUPLICADO DE outra ficha | 0 | 0 | 0 |
| FONTE PERDIDA | 0 | 0 | 0 |
| NAO DEU PARA DIZER | 3 | 0 | 3 |
| **Soma** | **24** | **1** | **25** |

Fonte da soma histórica e dos destinos: linhas individualizadas na tabela, `x_4_p0_c15.md:142-189` e `x_2_censo_c03b.md:78`.

**AVISO — cinco primeiros:** NC4 (comando de validação), FE09 (correção administrativa), NK25 (descrição de rubrica), NK31 (empate de convenções) e FE25 (lista de vencendo). São os primeiros cinco lugares da tabela, com contraprovas documentadas.

Nenhuma cura executada. Medição produtiva de pessoas, dias e valores das duas competências [nao verificado].

## 31/12 07:59 · sessao 52f31023b9b2 · GESTAO-DE-CAMPO-PAGINA-UNICA-F4 · verificador · origem=Code

RESUMO: verde | fila 5 | proximo: executar as provas de pouso | onde: app/docs/CORTES.md:3970

**1. Sim.** Identidade coletiva retirada, guarda geral aplicada aos três botões e cancelamento do Enter repetido preservado. `app/templates/core/partials/_supervisores_script.html:8,457–462,758–761`.

**2. Sim, pela guarda.** `detail=1` e `detail=0` passam nos três botões, respeitando as condições normais de gravação. Mouse, toque e teclado reais [nao verificado]. `app/templates/core/partials/_supervisores_script.html:341–344,457–462`.

**3. Sim.** Arrasto, Desfazer, escolha do supervisor e escolha do lado têm caminhos independentes da guarda. `app/templates/core/partials/_supervisores_script.html:453–456,472,508–539`.

**4. O teste morde.** Abre Curitiba, vincula Norte e, após liberar a releitura, dispara `detail=2` no primeiro botão de posto restante, Sul. Exige ausência de novo pedido e os dois donos corretos. Mesma posição na lista comprovada pelo código. Mesmas coordenadas físicas [nao verificado]. `app/core/tests/test_smoke_supervisao_campo.py:865–877,901–902`.

**5. Sim, quanto às expectativas anteriores.** A negativa da praça migrou para o teste dos três botões. Permanecem as três gravações ordenadas, a deduplicação de Sul e as expectativas da fila. `app/core/tests/test_smoke_supervisao_campo.py:282–297,548–563,1521–1550`.

**6. Obra inteira.**

- Férias pelo juiz das datas, excluindo canceladas. Linha sem Habilitar, busca filtrada e recusa antes de criar ou reativar. `app/ferias/services.py:49–69`, `app/core/views_supervisao_campo.py:74–86,219–224`, `app/colaboradores/services/contas_setores.py:445–456`.
- Quem some deixa a escolha vazia. Clique e arrasto sem escolhido ficam protegidos. `app/templates/core/partials/_supervisores_script.html:34–36,341,513`, `app/core/tests/test_smoke_supervisao_campo.py:567–587`.
- A porta de postos conserva a conferência de elegibilidade e do dono anterior. `app/colaboradores/services/estrutura.py:320–331`.
- Criação com pessoa na mesma transação, superusuário obrigatório e conferência de código e revisão preservadas. `app/colaboradores/services/contas_setores.py:142–149,215–235,408–459`, `app/colaboradores/mixins.py:348–358`.

**7. Bloqueios encontrados na leitura: zero.** Regressão efetiva no ar, execução dos testes e comparação Git integral [nao verificado]. [nao verificado]

**Fila**

1. Cliques intencionais rápidos em botões vizinhos contados como repetidos. `app/templates/core/partials/_supervisores_script.html:458`.
2. Ativação involuntária com `detail=1` ou `0` sobre lista relida. `app/templates/core/partials/_supervisores_script.html:457–462`.
3. Enter segurado após recusa de pedido concorrente. `app/templates/core/partials/_supervisores_script.html:383–394,758–761`.
4. Cobertura dos limites civis de férias e sobreposição com afastamento. `app/core/tests/test_supervisao_campo.py:804–828`.
5. Prova do realce visual do arrasto sem escolhido. `app/core/tests/test_smoke_supervisao_campo.py:567–587`.

## 31/12 07:59 · sessao 57f2e5ef34ed · PIRAMIDE-DOS-JUIZES · leitura · origem=Code

RESUMO: achado | proximo: sondas de 12/2026 e 01/2027 | onde: app/docs/ADR/0004-piramide-dos-juizes-camada-aberta.md:61

**PIRAMIDE-VOLTA-3112-0750 — passo 1, leitura 31/12**

As 15 fichas atribuídas somam **19 lugares R históricos**. O censo de 21/12 acrescenta três lugares nas mesmas fichas, AP28 e FE08. As cinco fichas cuja disposição deve ser copiada somam outros oito lugares. `x_4_p0_c15.md:57,89,92-93,107,116,124-127,138-141,14,37,60,84-85,102`, `x_2_censo_c03b.md:32,54`.

Os números de linha dos anexos seguem a numeração do texto fornecido no pedido, pois os arquivos dos anexos estão ausentes na cópia.

## Mapa dos lugares

**Sonda:** as contagens produtivas de pessoas e dias nas competências 12/2026 e 01/2027 permanecem **não medidas**, pois o material fornecido não contém os registros cadastrais necessários. As identidades de predicados e os contraexemplos abaixo são provas de código.

Os tamanhos de conserto são estimativas de linhas de produto, todos [nao verificado] até eventual construção.

| Ficha / lugar histórico | Lugar de hoje / destino | Juiz, saída e pagamento | Caso para sonda e condição literal | Dona e tamanho |
|---|---|---|---|---|
| HL31 — 1/1. `x_4_p0_c15.md:14` | **AINDA REFAZ**. `exportar_filtro`, `app/holerite/views.py:1079-1080` | `_filtrar_universal`, `app/holerite/views.py:398-411`, consulta `aplicar`, `app/core/filtro.py:187-206`. CSV da célula de holerites, `views.py:1083-1100`. Pagamento pelo CSV [nao verificado]. | Recibo visto e não assinado, estado `lido`, filtro `sem_ciencia`: gaveta inclui 1, CSV inclui 0. Literal `alvo = [x for x in linhas if chip in ('todos', x['estado'])]`, `views.py:1080`. Unidade pessoas. Juiz de estado em `matriz.py:472-475`; conjunto em `matriz.py:379-380`. | Sem dona. `app/docs/BACKLOG.md:2600,3334-3341`. 2–4 linhas. |
| HL07 — 1/2. `x_4_p0_c15.md:116` | **AINDA REFAZ**. `_pessoas_da_celula`, `app/holerite/views.py:262-307` | `matriz_holerites`, juiz histórico, `app/holerite/matriz.py:138-210`. Gaveta da célula, `app/holerite/views.py:435,501,510,534-545`. Saída informativa. | Pessoa com dois recibos na mesma empresa e competência, sequência 1 assinada e sequência 2 sem assinatura. Matriz conta 1 sem ciência, gaveta conta 0. Literais `h = desta[0] if desta else None`, `estado = mtz.estado_da_pessoa(empresa_id, desta, outras, h)` e `contagem[estado] += 1`, `views.py:299,306-307`. Unidade pessoas. Autoridade definitiva sobre múltiplas sequências [nao verificado]. | Sem dona. `app/docs/BACKLOG.md:2600,3334-3341`. 10–20 linhas. |
| HL07 — 2/2. `x_4_p0_c15.md:116` | **AINDA REFAZ**. `resumo_entrega`, `app/holerite/matriz.py:262-265` | `matriz_holerites`, `matriz.py:154-160,203-207`. Barra Sem ciência, `app/holerite/views.py:75-78,152-154`. Saída informativa. | Mesmo cadastro do lugar anterior. Barra 0, matriz 1 sem ciência. Literais `estado = estado_da_pessoa(emp, meus, [], meus[0])` e `if estado in BADGE_ESTADOS[chave]:`, `matriz.py:262,265`. Unidade pessoas. Contar a pessoa uma única vez na união dos dois lugares. | Sem dona. `app/docs/BACKLOG.md:1829,3255`. 8–20 linhas. |
| HL27 — 1/1. `x_4_p0_c15.md:126` | **AINDA REFAZ**. `app/templates/holerite/meus.html:22-35,52-55` | `entrega_comprovada`, `app/holerite/views.py:1491-1508`. Botão Confirmar ciência, porta em `views.py:1531-1534`. Saída informativa e de oferta de ação. | Holerite sem assinatura, com visto já preenchido. O juiz permite ciência, mas a página abre com botão desabilitado. Literal `onclick="liberarCiencia({{ h.pk }})"` e `if (b) { b.disabled = false; b.title = ''; }`, `meus.html:22-23,32,52-54`. Unidade pessoas. O caso adicional de clique sem entrega efetiva exige registros de sessão e navegação, ausentes. | Sem dona [nao verificado]. 8–15 linhas. |
| FE08 — adicional do censo. `x_2_censo_c03b.md:54` | **AINDA REFAZ**. `app/templates/ferias/saldo.html:70-76` | `AgendamentoFerias.pode_cancelar_em(hoje)`, `app/ferias/models.py:336-343`. Saldo de Férias, botão Cancelar. POST em `app/ferias/views.py:349-368`. Não é arquivo pagador. | Agendamento `agendado` com início igual ou anterior ao dia da consulta. Tela oferece Cancelar, juiz nega. Literal `{% if ag.status == 'agendado' %}`, `saldo.html:70`. Unidades pessoas e dias reservados (`ag.dias`). | Sem dona [nao verificado]. 3 linhas. Já há leitura do juiz em `app/ferias/views.py:846`, `app/templates/ferias/_secao_colab.html:159`. |
| FE07 — 1/1. `x_4_p0_c15.md:140` | **AINDA REFAZ**. `app/ferias/services.py:889-890` | `PeriodoAquisitivo.pode_excluir`, `app/ferias/models.py:247-248`. Botão Excluir e resultado da porta, `app/templates/ferias/_secao_colab.html:100-101`, `app/ferias/views.py:915-933`. Ato sobre ciclo de férias. | Ciclo com único agendamento em estado irregular `status=''`. Juiz impede exclusão, porta admite. Literais `ativos = vivo.agendamentos.filter(status__in=['agendado', 'em_gozo', 'concluido']).count()` e `if ativos:`. Para os quatro estados válidos, hoje dá igual sempre, `models.py:298-303`. Existência de cadastro irregular em produção [nao verificado]. Unidade pessoas. | FERIAS-2X-FILA, arquivo de serviço comum, `app/docs/BACKLOG.md:2584`. 2–4 linhas. |
| AP20 — 1/1. `x_4_p0_c15.md:89` | **AINDA REFAZ**. `_opcoes_servidas`, `app/api/views.py:2518-2519` | `_resposta_invalida_para`, `app/chamados/services/disputa_emissao.py:1610-1639`. Opções da pergunta no aplicativo, JSON em `app/api/views.py:2533`. Consumo no cliente nativo e pagamento [nao verificado]. | Literal `if p.tipo_resposta == 'hora':` seguido de `return [o for o in ops if not (isinstance(o, dict) and o.get('valor') == 'OUTRO_MOTIVO')]`. Hoje dá igual quanto a retirar `OUTRO_MOTIVO` nas opções produzidas pelo catálogo, `app/chamados/catalogo/perguntas.py:47-62,123-139`. JSON legado irregular `opcoes=['OUTRO_MOTIVO']` passa pelo leitor, mas a porta recusa a resposta, `disputa_emissao.py:1624-1627`. Unidades pessoas e dias da pergunta. | APP-MENSAGENS-MSG-0, obra aberta com arquivo comum, `app/docs/BACKLOG.md:2742`. 3–6 linhas. |
| HL26 — 1/2. `x_4_p0_c15.md:125` | **AINDA REFAZ**. `download_holerite`, `app/holerite/views.py:1475-1477` | `_carimbar_entrega`, `app/holerite/views.py:1281-1302`. Download e prova de entrega na tela do holerite. Saída de ciência, sem arquivo pagador demonstrado. | **Hoje dá igual sempre quanto ao carimbo de sessão.** Mesmas operações `_entregues = request.session.get(SESSAO_ENTREGUES) or []`, `if holerite.pk not in _entregues:` e `request.session[SESSAO_ENTREGUES] = _entregues + [holerite.pk]`, `views.py:1293-1295,1475-1477`. Equivalência de visto entre visualizar e baixar [nao verificado]. | Sem dona. `app/docs/BACKLOG.md:2600,3334-3341`. 3–5 linhas. |
| HL26 — 2/2. `x_4_p0_c15.md:125` | **AINDA REFAZ**. `api_holerite_download`, `app/api/views.py:1269-1273` | `_carimbar_entrega`, `app/holerite/views.py:1296-1302`. Visto na matriz e no CSV, `app/holerite/matriz.py:472-492`, `app/holerite/views.py:1094`. Saídas informativas. | **Hoje dá igual sempre quanto à condição de primeiro visto do titular.** Literal `Holerite.objects.filter(pk=h.pk, visto_em__isnull=True).update(visto_em=_tz.now())`, `api/views.py:1272-1273`. Os dois escritores gravam somente visto antes nulo. | APP-MENSAGENS-MSG-0, arquivo comum, `app/docs/BACKLOG.md:2742`. 3–6 linhas. |
| HL28 — 1/1. `x_4_p0_c15.md:127` | **AINDA REFAZ**. `api_holerite_ciencia`, `app/api/views.py:1307-1323` | `confirmar_ciencia`, `app/holerite/views.py:1513-1554`. Ciência na gaveta e CSV, `app/templates/holerite/_celula_lista.html:138`, `app/holerite/views.py:1095`. Saída de comprovação. | **Hoje dá igual sempre** quanto à aceitação e assinatura para a mesma titularidade, prova e dados da requisição. Ambos fazem `AssinaturaHolerite.objects.get_or_create(...)`. Mesmos critérios de IP e agente, `api/views.py:1317-1323`, `holerite/views.py:1535-1542`. Unicidade da assinatura em `app/holerite/models.py:193-196`. | APP-MENSAGENS-MSG-0, arquivo comum, `app/docs/BACKLOG.md:2742`. 15–30 linhas. |
| FE05 — 1/1. `x_4_p0_c15.md:138` | **AINDA REFAZ**. `app/templates/ferias/saldo.html:46` | `PeriodoAquisitivo.pode_agendar`, `app/ferias/models.py:235-236`. Botão Agendar férias, `saldo.html:46-50`, `app/ferias/views.py:108-129`. Oferta de ação. | **Hoje dá igual sempre.** Literal `{% if p.status == 'adquirido' and p.dias_saldo > 0 %}`. O juiz retorna exatamente a mesma conjunção. Diferença lógica zero para o mesmo cadastro. | Sem dona. `app/docs/BACKLOG.md:2349`. 1 linha. |
| AP28 — adicional do censo. `x_2_censo_c03b.md:32` | **AINDA REFAZ**. `faltas_de_hoje_sem_cobranca`, `app/ponto/services/faltas_de_hoje.py:55` | `ids_com_adesao`, `app/ponto/services/adesao.py:32-49`. Placar de faltas sem cobrança, `bin/placar_code.sh:414-416`. Saída informativa. | **Hoje dá igual sempre na mesma fotografia.** Literal `if not _B.objects.filter(colaborador=c, retratada_em__isnull=True).exists():`. O juiz retorna os IDs com batida não retratada e sem janela quando chamado sem datas. Unidades pessoas e dia da apuração. | VINCULO-DE-HOJE-FORA-DO-CENSO, `app/docs/BACKLOG.md:1977`. 3–4 linhas. |
| AP28 — adicional do censo. `x_2_censo_c03b.md:32` | **AINDA REFAZ**. `apurar`, `app/ponto/services/deslogados.py:161` | `ids_com_adesao`, `app/ponto/services/adesao.py:32-49`. Métrica e pauta de deslogados, `app/ponto/management/commands/lavrar_deslogados.py:38,57-82`. Pagamento direto [nao verificado]. | **Hoje dá igual sempre na mesma fotografia.** Literal `if not Batida.objects.filter(colaborador=c, retratada_em__isnull=True).exists():`. Mesmo predicado de adesão. Unidades pessoas e dias do recorte, `deslogados.py:146-195`. | VINCULO-DE-HOJE-FORA-DO-CENSO, `app/docs/BACKLOG.md:1977`. 3–4 linhas. |
| CO45 — 1/2. `x_4_p0_c15.md:57` | **NAO DEU PARA DIZER**. `exportar_beneficios_csv`, `app/colaboradores/views.py:2202,2210-2212` | CSV por competência e ativos. A lista possui ainda recortes por empresa, posto e tipo, `views.py:1991-2000,2044-2057`. | Equivalência dos universos e destino monetário do CSV [nao verificado]. O botão transmite mês e ano, `app/templates/colaboradores/beneficios_lista.html:59`. | — |
| CO45 — 2/2. `x_4_p0_c15.md:57` | **NAO DEU PARA DIZER**. `beneficios_colaborador`, `app/colaboradores/views.py:2233-2242` | Consulta pessoal dos benefícios ativos de todas as competências. | Identidade da pergunta com o CSV mensal [nao verificado]. | — |
| AP24 — 1/2. `x_4_p0_c15.md:92` | **NAO DEU PARA DIZER**. Leitura do snapshot, `app/api/views_mensageria.py:262-285` | `prontidao_folha`, `app/inteligencia/calculadores.py:208-235`. | `den - num - modulo_proprio`, `views_mensageria.py:280`. Igualdade aritmética com a classificação na mesma fotografia demonstrada; equivalência temporal e de universo com o cálculo ao vivo [nao verificado]. | — |
| AP24 — 2/2. `x_4_p0_c15.md:92` | **NAO DEU PARA DIZER**. Ramo ao vivo, `app/api/views_mensageria.py:292-315` | Consulta `classificar_export`, `app/folha/export.py:960`, e agrega suas respostas. | Identidade com o universo do snapshot encerrado [nao verificado]. A seleção da fonte é explícita em `views_mensageria.py:257-261`. | — |
| AP28 — 1/1. `x_4_p0_c15.md:93` | **NAO DEU PARA DIZER**. `app/api/views_mensageria.py:1289-1302` | Contador de código ausente literal em `:1297`. `codigo_dominio_e_numerico`, `app/colaboradores/services/cadastro.py:53-60`, responde validade. | Código `ABC` escapa do contador de ausência e falha no juiz de validade. Identidade das duas perguntas [nao verificado]. A componente de adesão da API já chama a autoridade, `views_mensageria.py:1254`. | — |
| RL18 — 1/1. `x_4_p0_c15.md:107` | **NAO DEU PARA DIZER**. `app/relatorios/views.py:1270-1275` | Seleção explícita de IDs. `colaboradores_do_lote`, `app/relatorios/services.py:124-130`, seleciona por empresa e situação. | Os dois recortes são preservados pelo job, `app/relatorios/lote_espelho.py:191-208`, `app/relatorios/services.py:247-249`. Equivalência da pergunta [nao verificado]. | — |
| HL23 — 1/1. `x_4_p0_c15.md:124` | **NAO DEU PARA DIZER**. `_gravar`, `app/holerite/motor.py:434-448` | Guarda de ciência na publicação incremental. Avulso em `app/holerite/views.py:1169-1203`. | Incremental cria documentos faltantes; avulso pode substituir sequências. Identidade das guardas sobre o mesmo ato [nao verificado]. O arquivo é motor de publicação de holerites, `motor.py:490-510`. | — |
| FE06 — 1/1. `x_4_p0_c15.md:139` | **NAO DEU PARA DIZER**. `_preview_ferias`, `app/core/views_ia.py:594-601` | Prévia de quantidade de venda. `pode_vender`, `app/ferias/models.py:243-244`, e `checar_ferias_com_abono`, `app/ferias/services.py:337-357`. | A prévia calcula a quantidade solicitada, consulta o teto e entrega a quantidade ao escritor, `app/core/views_ia.py:746-750`. Equivalência integral entre oferta, quantidade e validade [nao verificado]. | — |
| FE08 — 1/1. `x_4_p0_c15.md:141` | **NAO DEU PARA DIZER**. `cancelar_agendamento_dp`, `app/ferias/services.py:661-676` | Porta consulta `RECUSA_CANCELAMENTO`, `app/ferias/models.py:308-310`, sob trava, `services.py:647,669`. | A porta aceita `em_gozo`, enquanto o juiz de oferta temporal recusa. Identidade da pergunta de oferta com a guarda documentada do escritor [nao verificado]. O lugar adicional da tela foi classificado acima. | — |
| CO18 — 1/2. `x_4_p0_c15.md:37` | **DUPLICADO DE IN07**. `app/inteligencia/views.py:152` | Recálculo de custo VT. Copiado do `x_2_censo_c03b.md:25`. | — | — |
| CO18 — 2/2. `x_4_p0_c15.md:37` | **DUPLICADO DE IN07**. `app/inteligencia/views.py:460` | Recálculo de custo VT. Copiado do `x_2_censo_c03b.md:25`. | — | — |
| CO48 — 1/3. `x_4_p0_c15.md:60` | **DUPLICADO DE IN07**. `app/colaboradores/models.py:826` | Fórmula de custo VT. Copiado do `x_2_censo_c03b.md:27`. | — | — |
| CO48 — 2/3. `x_4_p0_c15.md:60` | **DUPLICADO DE IN07**. `app/inteligencia/views.py:152` | Copiado do `x_2_censo_c03b.md:27`. | — | — |
| CO48 — 3/3. `x_4_p0_c15.md:60` | **DUPLICADO DE IN07**. `app/inteligencia/views.py:460` | Copiado do `x_2_censo_c03b.md:27`. | — | — |
| AP12 — 1/1. `x_4_p0_c15.md:84` | **DUPLICADO DE HL26**. `app/holerite/views.py:1296`, `app/api/views.py:1239-1240` | Primeiro visto. Copiado do `x_2_censo_c03b.md:28`. | — | — |
| AP13 — 1/1. `x_4_p0_c15.md:85` | **DUPLICADO DE HL28**. `app/holerite/views.py:1533-1537`, `app/api/views.py:1287-1291` | Ato de ciência. Copiado do `x_2_censo_c03b.md:29`. | — | — |
| RL09 — 1/1. `x_4_p0_c15.md:102` | **JA CURADO**. Antigo `bin/gate_cobranca.sh:63` | Retirado pela LIMPEZA-1. Leitores preservam ausência de medição em `app/folha/porta_export.py:691-700`, `bin/placar_code.sh:330-332`. Copiado do `x_2_censo_c03b.md:38`. | — | — |

## AVISO AO RONALD

Os cinco primeiros lugares pela divergência demonstrável na saída são:

1. **HL31** — CSV omite pessoa incluída pela gaveta. `app/holerite/views.py:1079-1080`
2. **HL07** — gaveta indica zero sem ciência para o caso de dois recibos. `app/holerite/views.py:299-307`
3. **HL07** — resumo repete a divergência de ciência. `app/holerite/matriz.py:262-265`
4. **HL27** — botão de ciência diverge da prova de entrega. `app/templates/holerite/meus.html:22-35`
5. **FE08** — botão de cancelamento diverge do juiz temporal. `app/templates/ferias/saldo.html:70`

Pagamento efetivamente incorreto em produção e ordenação por quantidade de pessoas atingidas [nao verificado].

## Total por destino

| Destino | 15 fichas, R históricos | Adicionais do x_2 | Fichas copiadas | Total |
|---|---:|---:|---:|---:|
| JA CURADO | 0 | 0 | 1 | 1 |
| AINDA REFAZ | 10 | 3 | 0 | 13 |
| SAI COM O MOTOR NOVO | 0 | 0 | 0 | 0 |
| DUPLICADO | 0 | 0 | 7 | 7 |
| FONTE PERDIDA | 0 | 0 | 0 | 0 |
| NAO DEU PARA DIZER | 9 | 0 | 0 | 9 |
| **Soma** | **19** | **3** | **8** | **30** |

**Conta histórica da lista atribuída: 10 + 9 = 19 lugares.** Com as cópias do censo, 19 + 8 = 27 lugares históricos. Os três adicionais elevam o inventário apresentado a 30. A conta deriva das linhas individualizadas dos anexos citados na tabela.

**Ressalva da DIETA:** na leitura delegada, duas janelas ultrapassaram o limite sem justificativa prévia, `app/holerite/matriz.py:138-270` e `app/holerite/views.py:104-250`. Houve também sobreposição em `app/holerite/views.py:445-449`.

Nenhum arquivo foi criado, editado ou apagado.

## 31/12 07:56 · sessao bd1581f7f16a · - · - · origem=Ronald (tmux)

**7 lugares históricos:** CO45 2, AP20 1, AP24 2, AP28 1, RL18 1. AP20 permanece **AINDA REFAZ**, os outros 6 permanecem **NAO DEU PARA DIZER** pelas diferenças de universo e de pergunta. Fontes: anexo x_5, §3, linhas respectivas das fichas.

As duas cópias adicionais de adesão identificadas pelo x_2 continuam **AINDA REFAZ**, com equivalência lógica comprovada na mesma fotografia. `app/ponto/services/faltas_de_hoje.py:55`, `app/ponto/services/deslogados.py:161`, `app/ponto/services/adesao.py:32-49`. Permanecem fora da soma histórica.

Nenhuma ocorrência produtiva foi medida [nao verificado].

## 31/12 07:56 · sessao 2ab612907a69 · - · - · origem=Ronald (tmux)

**NC4, NK25, NK28 e NK31 — 6 lugares históricos** (`x_4_p0_c15.md:182-183,186,189`).

| Ficha | Lugar atual | Destino |
|---|---|---|
| NC4 | `app/chamados/management/commands/validar_classe_a.py:41` | AINDA REFAZ |
| NC4 | `mensageria/nucleo/ferramentas.py:198` | AINDA REFAZ. A proposta intermediária recompõe a seleção, embora a porta atual reconstrua o lote canônico em `app/core/views_ia.py:137-162`. |
| NC4 | `mensageria/nucleo/ferramentas.py:1533` | AINDA REFAZ. A contagem do lote pode superar as 200 perguntas da prévia (`app/chamados/services/validacao.py:1603-1608`). |
| NK25 | `app/folha/pdf_export.py:93` | AINDA REFAZ |
| NK28 | `app/folha/porta_export.py:1413-1417,1438-1443` | NAO DEU PARA DIZER. O leitor atual consulta o estado publicado. A identidade da recomposição histórica permanece [nao verificado]. |
| NK31 | `app/core/services/aplicacao_convencao.py:64` | AINDA REFAZ |

**Total:** 5 AINDA REFAZ + 1 NAO DEU PARA DIZER = 6 lugares.

Os casos, condições literais, autoridades, consumidores e estimativas foram encaminhados ao agente principal. Contagens produtivas para 12/2026 e 01/2027 [nao verificado]. Nenhum arquivo criado, editado ou apagado.

## 31/12 07:55 · sessao 955cab8e66ea · - · - · origem=Ronald (tmux)

| Ficha / R histórico | Lugar atual e destino | Complemento |
|---|---|---|
| FE05 — 1, anexo x_4, linha FE05, `saldo.html:46` | **AINDA REFAZ** — `app/templates/ferias/saldo.html:46` | O botão Agendar férias repete literalmente `{% if p.status == 'adquirido' and p.dias_saldo > 0 %}`. Juiz `PeriodoAquisitivo.pode_agendar`, `app/ferias/models.py:235-236`. Hoje dá igual sempre sobre o mesmo período. Tela Saldo de Férias, sem arquivo pagador (`app/ferias/views.py:108-129`). Sem dona. Estimativa de 1 linha. |
| FE06 — 1, anexo x_4, linha FE06, `core/views_ia.py:544` | **NAO DEU PARA DIZER** — `app/core/views_ia.py:594-601` | A quantidade solicitada de abono é calculada pela prévia. O teto vem de `dias_vendaveis`; o juiz `checar_ferias_com_abono` valida a quantidade recebida (`app/ferias/models.py:239-244`, `app/ferias/services.py:337-357`). O escritor recebe a mesma quantidade da proposta (`app/core/views_ia.py:746-750`). Identidade da pergunta de oferta com a quantidade solicitada [nao verificado]. |
| FE07 — 1, anexo x_4, linha FE07, `services.py:872` | **AINDA REFAZ** — `app/ferias/services.py:889-890` | `ativos = vivo.agendamentos.filter(status__in=['agendado', 'em_gozo', 'concluido']).count()` seguido por `if ativos:`. Juiz `PeriodoAquisitivo.pode_excluir`, `app/ferias/models.py:247-248`. Iguais para os quatro estados válidos do catálogo (`:298-303`). Cadastro irregular com único filho `status=''` distingue os predicados. Existência produtiva desse cadastro [nao verificado]. Tela de férias, ação Excluir (`app/templates/ferias/_secao_colab.html:100-101`, `app/ferias/views.py:915-933`), sem arquivo pagador. Sem dona. Estimativa de 2–4 linhas. |
| FE08 — 1, anexo x_4, linha FE08, `services.py:652` | **NAO DEU PARA DIZER** — `app/ferias/services.py:669` | Lê `RECUSA_CANCELAMENTO`, `app/ferias/models.py:308-310`, pela guarda sob trava `app/ferias/services.py:647`. O serviço aceita `em_gozo`; a oferta temporal `AgendamentoFerias.pode_cancelar_em` recusa. Equivalência entre a oferta e a guarda documentada do escritor [nao verificado]. |

**FE08, sítio adicional registrado no x_2:** **AINDA REFAZ**, `app/templates/ferias/saldo.html:70`, literalmente `{% if ag.status == 'agendado' %}`. Juiz `AgendamentoFerias.pode_cancelar_em`, `app/ferias/models.py:336-343`. Cadastro com estado `agendado` e início igual ou anterior ao dia da consulta mostra Cancelar, embora o juiz negue. A tela é acessível ao próprio colaborador ou perfil autorizado (`app/ferias/views.py:108-129`). O POST exige permissão de edição (`:349-351`). Sem arquivo pagador, sem dona da tela. Estimativa de 3 linhas envolvendo a oferta e seu contexto, que já possui precedente em `app/ferias/views.py:846` e `app/templates/ferias/_secao_colab.html:159`.

**Sonda:** FE05 diferença zero por identidade dos predicados. FE07 contar pessoas com ciclo sem filhos nos três estados vivos e com filho em estado diferente de `cancelado`. FE08 contar pessoas e dias reservados nos agendamentos de estado `agendado` cujo início seja igual ou anterior ao dia de consulta. Quantidades produtivas nas duas competências [nao verificado], por ausência dos registros de cadastro.

**Subtotal histórico:** 4 lugares, 2 AINDA REFAZ e 2 NAO DEU PARA DIZER. FE08 possui também o lugar adicional de oferta identificado no x_2. Nenhum arquivo alterado.

## 31/12 07:55 · sessao 2885c5a01c88 · - · - · origem=Ronald (tmux)

Lote HL concluído com **8 lugares históricos, 7 AINDA REFAZ e 1 NAO DEU PARA DIZER**. Coordenadas históricas do anexo x_4_p0_c15.md:14,116,124–127.

| Ficha | Lugar atual | Destino |
|---|---|---|
| HL07 | `app/holerite/views.py:262–307` | AINDA REFAZ |
| HL07 | `app/holerite/matriz.py:262–265` | AINDA REFAZ |
| HL23 | `app/holerite/motor.py:439–448` | NAO DEU PARA DIZER. Atos e universos distintos, conforme `app/holerite/views.py:1169–1203`. |
| HL26 | `app/holerite/views.py:1475–1477` | AINDA REFAZ |
| HL26 | `app/api/views.py:1272–1273` | AINDA REFAZ |
| HL27 | `app/templates/holerite/meus.html:22–35,52–55` | AINDA REFAZ |
| HL28 | `app/api/views.py:1307–1323` | AINDA REFAZ |
| HL31 | `app/holerite/views.py:1079–1080` | AINDA REFAZ |

Casos, funções dos juízes, predicados literais, referências de telas, estimativas e lacunas de medição encaminhados ao agente principal. Sem dona comprovada para os oito lugares. Os dados produtivos das competências solicitadas permanecem [nao verificado].

Nota de método. Duas janelas ultrapassaram 120 linhas sem justificativa prévia, `app/holerite/matriz.py:138–270` e `app/holerite/views.py:104–250`. Houve sobreposição de cinco linhas em `app/holerite/views.py:445–449`. Nenhum arquivo foi criado, editado ou apagado.

_2460 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
