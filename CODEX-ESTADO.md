# CODEX-ESTADO

> Ultima resposta processada: **19/12/2026 17:54** · publicado em **19/12/2026 17:53** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 19/12 17:54 · sessao ef5cd65c11c4 · GRADE-FOLGA-GERADOR · leitura · origem=Code

RESUMO: achado | proximo: medir divergencia e aprovar alcance da fase; construir cura no gerador | onde: app/escala/models.py:1436

## 1. Como o gerador decide

`EscalaColaborador.eh_dia_trabalho_calculado` devolve `True` (trabalho), `False` (folga) ou `None` (indeterminado). Seu universo de FolgaDia é o próprio vínculo. `app/escala/models.py:1399-1438`

A decisão segue esta ordem:

- Mês sem foto e com âncora válida: aplica o ciclo 12x36 ou 24x48. `app/escala/models.py:1439-1445`
- Data presente na foto: folga. `app/escala/models.py:1459-1467`
- Fora da foto: aplica o template. Quando este devolve `None`, usa a paridade da foto mais próxima. `app/escala/models.py:1468-1514`
- Feriado aplicável pode transformar trabalho em folga. `app/escala/models.py:1515-1521`

O juiz tem outro universo. `folgas_lancadas_do_periodo` carrega todas as candidatas da **pessoa**, ordenadas por PK, em uma consulta. `folga_lancada_do_dia` escolhe a primeira válida. A manual vale independentemente do vínculo de origem. A de calendário exige o vínculo do dia. `app/ponto/precedencia.py:226-271`

### Divergência

| Entrada | Gerador | Juiz da folga |
|---|---|---|
| Manual no próprio vínculo | Folga | Aceita |
| Manual no vínculo velho, novo prevê trabalho | Trabalho | Aceita |
| Manual no vínculo velho, novo sem fase | `None` | Aceita |
| Manual no vínculo velho, novo já prevê folga | Folga pelo ciclo | Aceita a folga explícita |
| Calendário do velho, novo prevê trabalho | Trabalho | Rejeita |

Fundamento da tabela: `app/escala/models.py:1430-1521`; `app/ponto/precedencia.py:244-271`.

A divergência também chega à precedência, que pode declarar a faixa `folga` enquanto `era_dia_previsto=True` pela célula gravada. `app/ponto/precedencia.py:424-436,468-496`

### Todos os chamadores diretos de produção

| Arquivo:linha | Finalidade |
|---|---|
| `app/escala/models.py:1243` | Leitor quando falta resposta da célula |
| `app/ponto/portas/celula.py:341` | Regeneração formal |
| `app/ponto/portas/celula.py:1465` | Geração periódica |
| `app/ponto/precedencia.py:434` | Previsão sem resposta gravada |
| `app/escala/folgas.py:741` | Prévia do Plano de Folgas |
| `app/ponto/services/vigia_cadastro_futuro.py:85` | Vigia de divergência futura |
| `app/ponto/management/commands/censo_col900.py:115` | Censo de DNA |
| `app/ponto/management/commands/tripwire_celulas.py:27` | Comparação com cadastro |
| `app/colaboradores/management/commands/corrigir_escala_retroativa.py:120` | Simulação retroativa |

## 2. Estado da obra

**GRADE-FOLGA-GERADOR continua viva.** A linha atual do BACKLOG corresponde ao anexo. A consulta própria permanece na ALLOWLIST e sua retirada exige a cura simultânea. `app/docs/BACKLOG.md:1128`; `app/ponto/tests/test_catraca_folga_lancada_um_juiz.py:160-162,177-181`

GRADE-FOLGA-JUIZ consta como pousada em `6f583cbc2`. `app/docs/BACKLOG.md:986`; `app/docs/RELATO-ARQUIVO.md:55015-55017`

O que pousou: [nao verificado]

- Juiz, carregador, registro da autoridade e catraca. `app/ponto/precedencia.py:226-271`; `app/core/juizes.py:208-212`
- Grade, precedência, declaração do dia e rejulgamento consultam a mesma autoridade. `app/escala/utils.py:1228-1250`; `app/ponto/precedencia.py:424,595`; `app/ponto/services/declarar_dia.py:69-75`; `app/ponto/management/commands/rejulgar_ausencia_em_folga.py:51-65`
- Guarda de fechamento pela premissa regularizada. `app/chamados/models.py:810-858`
- Vigia de fase destinado à obra FASE-CONFLITANTE-VINCULO-DO-DIA. Publicação de `eh_trabalho` destinada à E4-CALENDARIO. C5 fechada sem intervenção. `app/docs/BACKLOG.md:986-987,1011,1127`

O corte vinculante é GRADE-FOLGA-JUIZ de 31/10, que atribui a folga manual à pessoa e a de calendário ao vínculo. `app/docs/CORTES.md:567`

## 3. Censo fechado de FolgaDia

### Escritores diretos

| Escritor | Vínculo gravado |
|---|---|
| `_gerar_foto_folgas_no_ato` | EC recebido. Materializa calendário, preservando manuais. `app/escala/folgas.py:179-235` |
| `lancar_folga` | EC recebido. Cria manual após veto de precedência. `app/escala/folgas.py:318-362` |
| `_foto_do_dia` | EC recebido. Cria, altera, converte em manual ou exclui. Usado por `alterar_folga` e pelo lote. `app/escala/folgas.py:364-385,422-472` |
| `reparentar_folga` | EC escolhido pelo juiz do vínculo, se a origem deixou de cobrir o dia e o destino está desocupado. `app/escala/folgas.py:520-576` |

Entradas desses escritores:

- Plano de Folgas: vínculo informado e cobertura da data. `app/escala/views_plano_folgas.py:146-175,209-250`
- Declaração e aceite: vínculo do dia. `app/ponto/services/declarar_dia.py:56-58,179-194`; `app/chamados/services/validacao.py:541-596`
- Cadastro, edição e materialização de calendário. `app/colaboradores/services/vinculo.py:180-195,313-329,478-499`; `app/escala/folgas.py:620-690`; `app/escala/management/commands/lavrar_foto_folgas.py:170`
- Signal de vigência e comando de reparentamento. `app/escala/signals.py:185-207`; `app/escala/management/commands/reparentar_folgas.py:19-37`

### Leitores diretos

| Família | Sítios |
|---|---|
| Cálculo e defeito mensal | `app/escala/models.py:1396,1436,1460,1506-1511` |
| Carga de foto | `app/escala/alimentacao.py:83-107` |
| Plano e prévia | `app/escala/views_plano_folgas.py:76-99`; `app/escala/folgas.py:713-775` |
| Reconciliação de calendário e insumos dos escritores | `app/escala/folgas.py:94-122,194-213,348-381,546-585` |
| Vigia, diagnóstico e relatório de limbo | `app/escala/services/fase_conflitante.py:65-86`; `app/ponto/services/diagnostico_escala.py:89-104`; `app/relatorios/furos.py:78-108` |
| Juiz | `app/ponto/precedencia.py:226-271` |
| Auditor C5, ainda com regra própria | `app/chamados/management/commands/auditar_invariantes_chamados.py:1547-1586` |

Os consumidores indiretos incluem grade, calendário, API, painel, espelho e leitores da célula. `app/escala/utils.py:1240-1249,1554-1565`; `app/colaboradores/services/calendario.py:633-652`; `app/api/views.py:1525`; `app/core/services/painel_op.py:118`; `app/ponto/services/espelho.py:1103`

### Ciclo de vida do vínculo

- **Troca e correção por `save()`:** o signal tenta reparentar a manual. A migração pode conservar a foto antiga se o destino estiver ocupado ou indefinido. `app/colaboradores/services/vinculo.py:230-329,1002-1019`; `app/escala/signals.py:185-207`; `app/escala/folgas.py:546-575`
- **Encerramento individual:** alteração de datas por `save()` aciona o signal. `app/colaboradores/services/vinculo.py:854-881`
- **Fechamento em lote e reabertura por `update()`:** regeneram futuras, sem acionar o signal de reparentamento. Reativação exclusiva de `ativa` também escapa dele. `app/colaboradores/services/vinculo.py:669-694,758-781`; `app/escala/signals.py:196-204`
- **Exclusão:** CASCADE elimina as FolgaDia do vínculo. Exclusão do calendário usa SET_NULL, deixando a foto com a proveniência que o juiz interpreta como manual. `app/escala/models.py:1740-1763`; `app/ponto/precedencia.py:269-271`

Logo, a migração física da foto é insuficiente como garantia de respeito à folga pessoal. `app/escala/folgas.py:546-560`; `app/escala/models.py:1436-1438`

## 4. Matriz pela regra

| Caso | Resposta esperada pela lei, anterior ao código | Código atual |
|---|---|---|
| Manual do velho em dia do novo | Folga. `app/docs/CORTES.md:567` | Gerador pode produzir trabalho ou `None`. `app/escala/models.py:1430-1521` |
| Folga e contrafolga em vínculos diferentes | Decisão humana expressa mais recente prevalece. `app/docs/CORTES.md:718` | FolgaDia registra presença de folga. Retirada exclui a linha do EC informado. A precedência ainda aceita a manual sobrevivente. `app/escala/folgas.py:364-385`; `app/ponto/precedencia.py:424,468` |
| Template × manual | Manual complementa o ciclo. Calendário pertence ao vínculo. `app/docs/LEIS.md:74`; `app/docs/CORTES.md:567` | Correto para a foto própria. Falha para manual de outro vínculo. `app/escala/models.py:1430-1471` |
| Competência exportada | Correção deliberada pela porta, preservando TXT anterior, trilha e guardas explícitas. `app/docs/LEIS.md:127,160-161`; `app/docs/CORTES.md:716,718` | Regeneração ordinária tem guarda. O fato novo motivado segue a exceção formal. `app/ponto/portas/celula.py:243-251,336-340` |
| Célula editada por humano | Preservar na geração automática. Novo ato humano confirmado pode corrigir. `app/docs/LEIS.md:71`; `app/docs/CORTES.md:718` | Gerador pula editada. `app/ponto/portas/celula.py:349,1474-1475` |
| Dois vínculos no mesmo dia | Juiz escolhe o vínculo do dia. Folga manual da pessoa continua válida. `app/docs/CORTES.md:490,493,567` | Juíza usa carimbo dentro da vigência ou desempata pela vigência. A geração de célula ausente ainda itera ECs, podendo criar pelo primeiro ativo elegível. `app/escala/alimentacao.py:281-298`; `app/ponto/portas/celula.py:1460-1473` |

## 5. Desenho mínimo

**Proposta de desenho, sujeita à pergunta de fase do item 8.**

O ponto da intervenção é `app/escala/models.py:1436-1438`:

```python
_tem_foto_mes = FolgaDia.objects.filter(
    escala_colaborador=self,
    data__year=data.year, data__month=data.month).exists()
```

E a segunda decisão própria em `app/escala/models.py:1459-1460`:

```python
_na_foto = (data in _datas_folga if _datas_folga is not None
            else FolgaDia.objects.filter(
                escala_colaborador=self, data=data).exists())
```

Introduzir alimentação `folgas_lancadas` por pessoa na assinatura de `app/escala/models.py:1399`, consultando antes da aritmética:

```python
from ponto.precedencia import (
    folga_lancada_do_dia, folgas_lancadas_do_periodo,
)

if folgas_lancadas is None:
    folgas_lancadas = folgas_lancadas_do_periodo(
        self.colaborador_id, data, data,
    )
if folga_lancada_do_dia(folgas_lancadas.get(data), self):
    return False
```

A autoridade reutilizada está em `app/ponto/precedencia.py:226-271`.

Completar o desenho:

- Transferir as consultas de foto própria e referência de fase para a alimentação existente, preservando suas janelas e a referência mais próxima, inclusive entre meses. `app/escala/alimentacao.py:83-107`; `app/escala/models.py:1501-1514`
- Alimentar os laços do gerador, regenerador e vigia por pessoa e período. Reaproveitar a carga da precedência. `app/ponto/portas/celula.py:341,1465`; `app/ponto/services/vigia_cadastro_futuro.py:85`; `app/ponto/precedencia.py:353,434`
- Projetar também as candidatas na prévia do Plano, incluindo acréscimos e retiradas simulados. Hoje `posteriores` representa uma hipótese ainda em memória. `app/escala/folgas.py:725-741`
- Retirar a entrada do gerador na ALLOWLIST quando desaparecerem seus filtros diretos. `app/ponto/tests/test_catraca_folga_lancada_um_juiz.py:160-181`

**Import circular.** O import local é viável pela estrutura atual. A precedência importa FolgaDia localmente e seu juiz é puro, sem chamada de volta ao gerador. `app/ponto/precedencia.py:41-43,236,244-271`. Import executado [nao verificado].

**Custo.** Atualmente há uma consulta de existência mensal, outra de presença na data e até duas de referência de fase por dia. Com a alimentação proposta, uma consulta de candidatas por pessoa/período e uma carga de fase por lote, com zero consultas FolgaDia dentro do laço diário. `app/escala/models.py:1436-1438,1459-1460,1506-1511`; `app/ponto/precedencia.py:226-251`; `app/escala/alimentacao.py:83-107`

**Passivo.** A mudança de cálculo atua nas próximas gerações ou regenerações. O cron pula células futuras existentes. Uma regeneração formal modifica `trabalha`, DNA e trilha. `app/ponto/portas/celula.py:349-365,1487-1491`. A medida do passivo futuro deve usar `alcance_celulas_geradas`, sem apply. `app/ponto/services/cadastro_futuro.py:8-34`; `app/docs/BACKLOG.md:1128`

## 6. Arquivos comuns com obras em voo

| Obra | Interseção documentada |
|---|---|
| INTERVALO-PRE-ASSINALADO-CONTRATO | `app/ponto/portas/celula.py` e `app/escala/models.py`. Interseção histórica registrada. F18 em curso. `app/docs/RELATO.md:10925,4012-4013`; `app/docs/BACKLOG.md:2923` |
| DIA-DA-BATIDA-JUIZ-UNICO | Recebeu MOTOR-LE-O-TURNO como fatia. Deve respeitar a separação de arquivos da INTERVALO. `app/docs/BACKLOG.md:1929,2553` |
| O10-D-PERMUTA-RECIPROCA | Porta de célula publicada, fatia de tela aberta. `app/docs/BACKLOG.md:2805` |

O317, FOLHA-ONLINE, PREVISTO-ZERADO e LASTRO constam encerradas ou pousadas. `app/docs/BACKLOG.md:1813,2633,1536,2269`

A lista exata dos arquivos modificados pelas cópias em voo, inclusive eventual interseção atual em `app/ponto/precedencia.py`, está [nao verificado].

## 7. Consulta exata de contagem

Usa a competência de cada empresa, pelo corte cadastrado, e o futuro estrito já gerado. `app/ponto/janelas.py:25-69`; `app/ponto/services/cadastro_futuro.py:8-34`

Mede a divergência no mesmo vínculo escolhido pelo juiz, usando o gerador real e o juiz real. Conta separadamente a perda do fato explícito, a mudança de `trabalha` pela intervenção pontual e a célula gravada divergente. `app/escala/alimentacao.py:345-370`; `app/escala/models.py:1399-1521`; `app/ponto/precedencia.py:226-271`

Código para Django shell, no contexto do banco/schema que se deseja medir. A transação somente leitura segue o padrão existente em `app/chamados/management/commands/medir_passivo_slot_celula.py:184`. Execução e resultados [nao verificado].

```python
from collections import defaultdict
from datetime import date
from django.db import connection, transaction
from colaboradores.models import Empresa
from escala.models import FolgaDia
from escala.alimentacao import (
    celulas_do_periodo, vinculos_dos_dias,
    vinculo_cobre_a_data,
)
from ponto.janelas import janela_fechamento
from ponto.precedencia import (
    folgas_lancadas_do_periodo, folga_lancada_do_dia,
)
from ponto.services.cadastro_futuro import alcance_celulas_geradas

HOJE = date(2026, 12, 19)

def pares_folga(qs):
    return set(qs.order_by().values_list(
        "escala_colaborador__colaborador_id", "data"
    ).distinct())

def pares_competencia(mes, ano):
    pares = set()
    for empresa in Empresa.objects.all():
        ini, fim = janela_fechamento(mes, ano, empresa)
        pares.update(pares_folga(FolgaDia.objects.filter(
            escala_colaborador__colaborador__empresa=empresa,
            data__range=(ini, fim),
        )))
    return pares

def medir(pares):
    r = {k: set() for k in (
        "fato_perdido",
        "mudaria_trabalha",
        "gravada_contra_folga",
        "passivo_do_delta",
        "editada_trabalho",
        "sem_vinculo_comparavel",
    )}
    donos = vinculos_dos_dias(pares)
    grupos = defaultdict(set)
    for cid, d in pares:
        grupos[cid].add(d)

    for cid, dias in grupos.items():
        ini, fim = min(dias), max(dias)
        foto = folgas_lancadas_do_periodo(cid, ini, fim)
        celulas = celulas_do_periodo([cid], ini, fim)

        for d in dias:
            par = (cid, d)
            ec = donos[par]
            candidatas = foto.get(d, [])
            if folga_lancada_do_dia(candidatas, ec) is None:
                continue

            cel = celulas.get(par)
            gravada = (
                cel is not None and cel.origem == "gerada"
                and cel.trabalha is not False
            )
            if gravada:
                r["gravada_contra_folga"].add(par)
            if (cel is not None and cel.origem == "editada"
                    and cel.trabalha is True):
                r["editada_trabalho"].add(par)

            if ec is None or not vinculo_cobre_a_data(ec, d):
                r["sem_vinculo_comparavel"].add(par)
                continue

            if not any(f.escala_colaborador_id == ec.pk
                       for f in candidatas):
                r["fato_perdido"].add(par)

            if ec.eh_dia_trabalho_calculado(d) is not False:
                r["mudaria_trabalha"].add(par)
                if gravada:
                    r["passivo_do_delta"].add(par)

    return {
        k: {"pessoas": len({cid for cid, d in v}), "dias": len(v)}
        for k, v in r.items()
    }

with transaction.atomic():
    with connection.cursor() as cursor:
        cursor.execute(
            "SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY"
        )

    for mes in (11, 12):
        print(mes, 2026, medir(pares_competencia(mes, 2026)))

    gravadas = set(
        alcance_celulas_geradas(hoje=HOJE).order_by()
        .values_list("colaborador_id", "data")
    )
    candidatas = pares_folga(FolgaDia.objects.filter(data__gt=HOJE))
    print("futuro_gravado", medir(gravadas & candidatas))
```

O contador principal é `mudaria_trabalha`. `passivo_do_delta` mede as células geradas já gravadas atingidas pela mesma cura pontual. A extrapolação de fase exigiria outro contrafactual. `app/escala/models.py:1459-1514`; `app/ponto/precedencia.py:244-271`

## 8. Perguntas de lei remanescentes

**Duas perguntas, sendo a segunda condicional.**

**1. A folga manual de outro vínculo vale também como referência de fase dos demais dias do novo 12x36/24x48?**

| Candidata lida | Limite da resposta |
|---|---|
| L-022, `app/docs/LEIS.md:73` | Define paridade da foto, sem tratar sua transferência entre vínculos. |
| L-023, `app/docs/LEIS.md:74` | Define complementação do ciclo, sem definir proveniência da referência de fase. |
| `app/docs/CORTES.md:490,493,567` | Decide vínculo do dia e validade da folga naquela data. |
| `app/docs/CORTES.md:660,716,718` | Decide correção pontual e precedência entre atos humanos. |

A escolha entre correção pontual e transferência de fase pode alterar dias vizinhos. [nao verificado]

**2. Retirar folga no vínculo novo revoga a folga manual que continua materializada no velho?**

- `app/docs/CORTES.md:567` estabelece que a manual sobrevive à troca.
- `app/docs/CORTES.md:716,718` responde a correção expressa do dia e à decisão humana mais recente, deixando aberta a semântica de uma mera retirada em outro vínculo.
- L-007 e L-020 estabelecem trilha e soberania da célula, sem definir qual foto deve ser excluída. `app/docs/LEIS.md:65,71`

Se contrafolga significa ato humano explícito de trabalho, o corte de dezembro já responde: prevalece a decisão humana mais recente. `app/docs/CORTES.md:718`

**Produção:** o anexo confirma a origem da obra. Quantidade de pessoas, dias, valor financeiro e extensão do passivo atual [nao verificado].

## 19/12 17:53 · sessao 36ce93497e1e · FILA-LIVRE · leitura · origem=Code

RESUMO: achado | proximo: medir alcance das cinco classes e corrigir as portas de escrita primeiro | onde: app/ponto/views.py:3631

As cinco linhas ainda têm fundamento no código da cópia. O alcance atual em produção está [nao verificado]. As consultas abaixo são propostas de leitura, sem execução.

## 1. [nome] — VIEW-EMPRESAS-VISIVEIS

**1. Já faz? Defeito confirmado, com alcance maior que o registro original.**

`feriado_vira_trabalho_view` verifica a permissão `editar_escalas`, mas carrega diretamente o colaborador pelo identificador recebido.

```python
colab = get_object_or_404(Colaborador, pk=form.cleaned_data['colab'])
```

Confere a oferta do calendário e chama `editar_dia`, que efetivamente altera a célula. Falta conferir o alcance do usuário e a visibilidade da empresa. (`app/ponto/views.py:3624-3650`, `app/ponto/portas/celula.py:701-788`)

Há duas restrições distintas.

- `empresas_visiveis()` seleciona empresas ativas e exclui o prefixo de CNPJ `11222333`, usado para diagnóstico. A função é global. (`app/colaboradores/queries.py:78-87`)
- Existe restrição por usuário em `get_colaboradores_visiveis(user)`. Supervisores têm alcance pelas empresas dos setores associados aos seus grupos. Outros perfis têm alcance por posto, pelo próprio colaborador ou acesso amplo. (`app/colaboradores/mixins.py:200-265`, `app/colaboradores/models.py:595-624`)

`tem_acao` verifica a permissão funcional. A supervisão recebe `editar_escalas` na configuração padrão. Portanto, um supervisor pode alcançar pela porta direta um colaborador fora de seu setor. As permissões efetivamente concedidas em produção estão [nao verificado]. (`app/colaboradores/mixins.py:322-362`)

**Censo das portas irmãs encontradas**

| Porta | Situação | Prova |
|---|---|---|
| Feriado vira trabalho | Escrita, colaborador por PK direto | `app/ponto/views.py:3624-3650` |
| Resolver dia | Escrita, colaborador por PK direto | `app/ponto/views.py:3512-3566` |
| Regularizar | Formulário e escrita, colaborador por PK direto | `app/colaboradores/views.py:3119-3156` |
| Calendário | Leitura direta | `app/colaboradores/views.py:2082-2117` |
| Drawer diagnóstico | Já restringe por usuário, falta empresa visível | `app/colaboradores/views.py:3104-3114` |
| Painéis de fechamento e vínculo | Leitura direta | `app/ponto/views.py:987-1027`, `app/colaboradores/views.py:269-275` |
| Detalhe geográfico e atos sobre batida | Leitura e escrita por PK direto | `app/ponto/views.py:3420-3468` |
| Par Relâmpago | Já exige os dois recortes | `app/ponto/services/par_relampago_na_lista.py:382-409` |

O retrato da folha apresenta também seleção explícita de empresa por PK fora de `empresas_visiveis()`. (`app/folha/views_retrato.py:149-166`)

Censo integral de todas as portas do sistema [nao verificado].

**2. Quanto afeta?**

Consulta para contar pessoas e células potencialmente acessíveis fora do alcance de um usuário `u` com `editar_escalas`.

```python
from colaboradores.models import Colaborador
from colaboradores.queries import empresas_visiveis
from colaboradores.mixins import get_colaboradores_visiveis
from escala.models import CelulaDia

permitidos = get_colaboradores_visiveis(u).filter(
    empresa__in=empresas_visiveis()
)
fora = Colaborador.objects.exclude(pk__in=permitidos.values("pk"))
dias = CelulaDia.objects.filter(colaborador__in=fora, trabalha=False)

print(fora.count(),
      dias.values("colaborador_id").distinct().count(),
      dias.count())
```

Esse é um teto de exposição para a porta de feriado. A elegibilidade efetiva ainda depende da oferta do calendário e das guardas do escritor. (`app/ponto/views.py:3640-3650`, `app/escala/models.py:1839-1849`)

Para contar alterações registradas nessa porta sobre colaboradores atualmente fora do alcance de `u`

```python
from core.models import LogAuditoria

atos = LogAuditoria.objects.filter(
    usuario=u,
    acao="editar_dia",
    modelo="CelulaDia",
    valor_depois__motivo__startswith="feriado vira dia de trabalho: ",
    valor_antes__trabalha=False,
    valor_depois__trabalha=True,
)
afetados = CelulaDia.objects.filter(
    colaborador__in=fora, pk__in=atos.values("objeto_id")
)

print(afetados.values("colaborador_id").distinct().count(),
      afetados.values("colaborador_id", "data").distinct().count())
```

Fontes do registro e seus campos. (`app/ponto/portas/celula.py:761-769`, `app/core/models.py:295-307`)

Alcance histórico do usuário no instante da edição e acessos de leitura já realizados [nao verificado].

**3. Cabe na origem?** Sim, pela validação do alvo na entrada de cada porta. A correção pode reaproveitar os dois querysets existentes. (`app/colaboradores/mixins.py:200-265`, `app/colaboradores/queries.py:78-87`)

**4. Classe já curada ou em outra obra?**

- [nome] permanece registrada. `app/docs/BACKLOG.md:2209`.
- `UI-EMPRESA-OCULTA-POR-PK` e `ESCOPO-POR-BASE` são trabalhos relacionados. `app/docs/BACKLOG.md:2654,2915`, `app/docs/RELATO.md:9693,8783-8784`.
- Há molde funcional na porta Par Relâmpago. `app/ponto/services/par_relampago_na_lista.py:382-409`.
- Leis pertinentes em `app/docs/LEIS.md:60,65,69`. Absorção integral da [nome] em `CORTES.md` [nao verificado].

**5. Desenho mínimo de obra**

Centralizar a seleção do colaborador autorizado em `colaboradores/mixins.py` e aplicá-la nas portas identificadas de `ponto/views.py` e `colaboradores/views.py`. As views leem o queryset autorizado. O escritor `editar_dia` continua responsável pela célula e sua auditoria. (`app/colaboradores/mixins.py:200-265`, `app/ponto/portas/celula.py:701-788`)

**RED proposto:** supervisor da empresa A forja o PK de colaborador da empresa B. Repetir com empresa de diagnóstico e empresa inativa. A porta deve recusar antes de carregar ou alterar o dia. O colaborador autorizado continua passando.

## 2. MESA-BOTOES-CEGOS-SEM-TRATADOR

**1. Já faz? Defeito confirmado nos dois botões.**

| Botão | POST emitido | Destino e resultado |
|---|---|---|
| Aplicar correção sugerida | `acao=confirmar_correcao_pergunta`, `chamado_id`, `pergunta_id` | `modal_fio.html:191-197` |
| Apagar | `acao=apagar_pergunta_cega`, `chamado_id`, `pergunta_id` | `modal_fio.html:198-204` |

Caminho comum, seguindo o POST efetivamente emitido pelos formulários.

1. `app/chamados/urls.py:42` encaminha à view `modal_fio_colaborador`.
2. `app/chamados/views.py:903-915` valida gestor, carrega colaborador e marca followups lidos.
3. `app/chamados/views.py:986-989` encaminha para `processar_post_fio`.
4. `app/chamados/services/fio.py:760-763` recebe os campos. Os tratadores das linhas 769-819 não reconhecem as duas ações.
5. O ramo de resposta rápida exige `conteudo`, ausente nos formulários. `app/chamados/services/fio.py:981-982`.
6. Ambos chegam ao retorno **“Nada a fazer.”** `app/chamados/services/fio.py:1019`.

O teste de correção manipula diretamente o modelo. O contrato da rota B verifica a presença dos botões no HTML. Essas provas deixam o POST descoberto. (`app/chamados/tests/test_corrigir_pergunta_cega.py:54-74`, `app/chamados/tests/test_e4d_contrato_rota_b_deploy.py:194-214`)

**2. Quanto afeta?**

O anexo registra o chamado 36687. Quantidade atual de perguntas, pessoas, dias e cliques frustrados [nao verificado].

Consulta usando os leitores da própria mesa, para um gestor `u`.

```python
from django.db.models import Q
from chamados.models import ChamadoColaborador as C
from chamados.models import PerguntaDisputa as P, DecisaoPergunta as D
from chamados.services.fio import (
    carga_dos_cartoes_do_fio,
    disputa_do_cabecalho_no_fio,
    disputa_fechada_da_reabertura_admin,
)
from chamados.juizes import pergunta_respondida
from chamados.templatetags.chamados_extras import pergunta_cega
from chamados.utils import pode_agir_chamado
from chamados.views import _is_gestor

ids = set()
if _is_gestor(u):
    pessoas = P.objects.filter(
        motivo__in=("saida_sem_entrada", "orfao_14h")
    ).order_by().values_list("disputa__colaborador_id", flat=True).distinct()

    for cid in pessoas:
        cs = list(C.objects.filter(colaborador_id=cid))
        eleitas, por_ch, proprias, disputas, _ = carga_dos_cartoes_do_fio(
            cid, [c.pk for c in cs], com_fechadas=True
        )
        for c in cs:
            ps = por_ch.get(c.pk, ())
            d = disputa_do_cabecalho_no_fio(
                c.pk, ps, eleitas, disputas,
                disputa_fechada_da_reabertura_admin(proprias.get(c.pk, ()))
            )
            if d and pode_agir_chamado(u, c):
                ids.update(p.pk for p in ps
                           if pergunta_cega(p)
                           and not pergunta_respondida(D.composta(p)))

q = P.objects.filter(pk__in=ids)
print(q.count(),
      q.order_by().values("disputa__colaborador_id").distinct().count(),
      q.filter(conversa=False, data_evento__isnull=False).order_by()
       .values("disputa__colaborador_id", "data_evento").distinct().count(),
      q.filter(Q(conversa=True) | Q(data_evento__isnull=True)).count())
```

Retorna perguntas expostas, pessoas, pessoa-dia e perguntas sem dia factual identificável. (`app/chamados/services/fio.py:298-359,448-473`, `app/chamados/models.py:3015-3038,5150-5163`, `app/chamados/juizes.py:346-350,1745-1754`, `app/templates/chamados/partials/modal_fio.html:188-204`)

**3. Cabe na origem?** Parcialmente. A emissão atual procura derivar a data e recusa nascimento quando o texto continua ausente. As perguntas legadas continuam podendo chegar à mesa. Desabilitar a oferta cega elimina a promessa frustrada. Executar a correção exige tratador. (`app/chamados/services/disputa_emissao.py:365-387`, `app/chamados/services/fio.py:1019`)

**4. Classe já curada ou em outra obra?**

- A medida foi arquivada, mas o achado dos botões segue registrado. `app/docs/BACKLOG.md:2175-2176`.
- A família de portas que enganam integra `CHAMADO-PRESO-CLASSE-PORTAS-2611`, na E2 de ESCRITOR-UNICO-DE-CHAMADO. `app/docs/BACKLOG.md:850-851`, `app/docs/RELATO.md:12563,12696`.
- Existem atos irmãos tratados na mesma porta. `app/chamados/services/fio.py:786-819,898-912`.
- Leis pertinentes em `app/docs/LEIS.md:65,146,153`. Absorção literal da cura em `CORTES.md` [nao verificado].

**5. Desenho mínimo de obra**

Acrescentar os atos ao tratador `chamados/services/fio.py`, com releitura da pergunta sob `PerguntaDisputa.trava_na_ordem`, confirmação de vínculo ao chamado, autorização e estado vigente. (`app/chamados/models.py:3239-3259`, `app/chamados/services/fio.py:818-881`)

A correção deve usar o catálogo e a autoridade da data factual, inclusive quando uma jornada cruza a meia-noite. O leitor permanece a apresentação da pergunta. (`app/chamados/catalogo/query.py:45-66`, `app/chamados/models.py:3676-3685`, `app/chamados/juizes.py:1075-1089`)

Para Apagar, existe a porta de retratação por fato extinto, que preserva identidade e decisões. A ausência de data exige confirmação do fato antes de oferecer esse ato. (`app/chamados/models.py:2441-2508,2546-2564`)

Arquivos propostos para alteração:

- `chamados/services/fio.py`
- `chamados/models.py`, se necessária uma operação de correção auditada
- `templates/chamados/partials/modal_fio.html`
- `chamados/tests/test_corrigir_pergunta_cega.py`

**RED proposto:** realizar os dois POSTs reais. Correção válida atualiza a apresentação e grava trilha. Pergunta respondida, de outro colaborador ou sem data factual segura é recusada. Retratação válida preserva o histórico. Falha na auditoria desfaz o ato. (`app/core/observ.py:94-152`, `app/chamados/models.py:5296-5355`)

## 3. RETRATO-PDF-HORA-DA-GERACAO

**1. Já faz? A tela já avisa. O PDF continua com o defeito.**

O recorte comum lê a foto gravada e calcula a hora da lavra mais antiga do conjunto.

```python
_atualizado = min([r.lavrado_em for r in _retratos], default=None)
```

Também consulta `frescor_dos_retratos` e entrega `frescor_aviso`. (`app/folha/views_retrato.py:194-214,240-244`)

A tela exibe esse aviso ou a hora da atualização. (`app/templates/folha/_retrato_barra.html:20-23`)

O PDF recebe o mesmo `_rec`, mas seu cabeçalho usa apenas título, pessoas e contadores. O rodapé recebe `timezone.now()` do gerador auditável e imprime “Gerado em”. A hora da lavra e o aviso ficam fora do papel. (`app/folha/views_retrato.py:397-399,429-439,477-483`, `app/relatorios/pdf_base.py:70-79,145-151`)

O dado do anexo registra col967, foto de 06:49 e situação viva de rescisão. Estado atual desse caso [nao verificado].

**2. Quanto afeta?**

Toda foto emitida por essa rota está sujeita à omissão do carimbo da fonte. A comparação de frescor já possui autoridade no código. (`app/folha/retrato_folha.py:1504-1546`)

Consulta para contar o universo gravado e a parcela cujo fechamento mudou depois da lavra.

```python
from django.db.models import Exists, OuterRef
from colaboradores.queries import empresas_visiveis
from folha.models import RetratoFolha
from ponto.models import FechamentoMensal

mudou = FechamentoMensal.objects.filter(
    colaborador__empresa_id=OuterRef("empresa_id"),
    mes=OuterRef("mes"),
    ano=OuterRef("ano"),
    atualizado_em__gt=OuterRef("lavrado_em"),
)
q = RetratoFolha.objects.filter(
    empresa__in=empresas_visiveis()
).annotate(desatualizado=Exists(mudou))

def contar(qs):
    pessoas, dias = set(), set()
    sem_datas = 0
    for linhas in qs.values_list("linhas", flat=True).iterator():
        for l in linhas:
            pessoas.add(l["colab"])
            dias.update((l["colab"], d) for d in l.get("datas") or [])
            sem_datas += l.get("status") == "fora" and l.get("datas") is None
    return len(pessoas), len(dias), sem_datas

print(contar(q), contar(q.filter(desatualizado=True)))
```

A consulta lê os JSONs pelo ORM e conta internamente pessoas e dias gravados, incluindo a quantidade de linhas retidas sem datas conhecidas. (`app/folha/models.py:298-341,343-367`, `app/ponto/models.py:484`)

Mudança de carimbo comprova desatualização pelo critério existente. Divergência efetiva de cada pessoa e dia [nao verificado]. A foto anterior é substituída na próxima lavra. (`app/folha/management/commands/lavrar_retrato_folha.py:77-79`)

**3. Cabe na origem?** Sim. Para o defeito do PDF basta exibir a hora da fonte e o aviso já calculado. A invalidação da própria foto é uma questão adicional da O48, passo 6. (`app/folha/views_retrato.py:205-214`, `app/docs/BACKLOG.md:1698-1699`)

**4. Classe já curada ou em outra obra?**

- Aviso da tela já implementado e coberto por teste. `app/folha/tests/test_retrato_aviso_de_frescor.py:52-66`.
- Complemento do PDF permanece registrado. `app/docs/BACKLOG.md:1699`.
- `RETRATO-PDF-CORTA-POR-QUE` está arquivada como feita, com outro alcance. `app/docs/BACKLOG.md:2194`, `app/docs/RELATO.md:5972,12102`.
- O PDF como leitor do retrato integra o caminho da O48. `app/docs/CORTES.md:78`.
- L-002 exige que as testemunhas leiam a mesma autoridade. `app/docs/LEIS.md:60`.

**5. Desenho mínimo de obra**

Em `folha/views_retrato.py::retrato_pdf`, apresentar no cabeçalho `Retrato lavrado em DD/MM HH:MM`, usando `_rec['atualizado']`, e os avisos de `_rec['frescor_aviso']`. A geração do documento mantém seu próprio carimbo auditável. O lavrador continua como escritor da foto. (`app/folha/views_retrato.py:243-244,429-439`, `app/folha/management/commands/lavrar_retrato_folha.py:77-79`)

Arquivos propostos: `folha/views_retrato.py` e `folha/tests/test_retrato_pdf.py`.

**RED proposto:** foto de 06:49, fechamento alterado às 15:00, PDF emitido às 16:00. O papel deve mostrar 06:49 como lavra, a desatualização às 15:00 e 16:00 como emissão. Com duas empresas, mostrar a lavra mais antiga. O teste existente que exige zero chamadas à classificação viva continua valendo. (`app/folha/tests/test_retrato_pdf.py:138-150`)

## 4. ADMIN-FECHA-SEM-MOTIVO

**1. Já faz? Defeito confirmado.**

```python
def fechar(..., resolucao=''):
```

A API aceita resolução vazia. O ato de fechamento chega ao escritor de estado, que registra autor, via e estado antes/depois sem exigir motivo. (`app/chamados/models.py:505-511,261-279,327-337`)

A porta `transicionar_com_pauta` descarta o motivo no ramo de estados encerrados. A ação de detalhe aceita POST com o novo status sem conteúdo. O fio exige conteúdo para a resposta rápida, mas o registra como mensagem separada. (`app/chamados/services/fecho_runtime.py:174-188`, `app/chamados/services/acoes_chamado.py:292-338`, `app/chamados/services/fio.py:981-1019`)

**2. Quanto afeta?**

O dado fornecido mede historicamente 18 dias, sendo 17 no identificador #846 e um no #845. Natureza desses identificadores e quantidade atual de pessoas [nao verificado].

Consulta para contar chamados atualmente encerrados via admin com registro de transição sem motivo estruturado.

```python
from django.db.models import Q
from chamados.catalogo.motor import VIVOS, ENCERRADOS
from chamados.models import ChamadoColaborador
from chamados.juizes import dia_do_fato
from core.models import LogAuditoria

l = LogAuditoria.objects.filter(
    modelo="ChamadoColaborador",
    acao="estado_chamado",
    valor_antes__status_local__in=VIVOS,
    valor_depois__status_local__in=ENCERRADOS,
    valor_depois__via="admin",
).filter(
    Q(valor_depois__motivo__isnull=True)
    | Q(valor_depois__motivo="")
    | Q(valor_depois__motivo=None)
)
q = ChamadoColaborador.objects.filter(
    via_encerramento="admin", status_local__in=ENCERRADOS,
    pk__in=l.values("objeto_id"),
).select_related("celula")

pares = set()
sem_dia = 0
for c in q:
    d = dia_do_fato(c, fortes=True)
    if d is None:
        sem_dia += 1
    else:
        pares.add((c.colaborador_id, d))

print(q.count(),
      q.order_by().values("colaborador_id").distinct().count(),
      len(pares), sem_dia)
```

Fontes da consulta. (`app/chamados/models.py:52-74,327-337`, `app/chamados/juizes.py:90-132`, `app/core/models.py:285-307`)

Para restringir à classe E de pergunta viva presa em chamado encerrado, usar a interseção com `chamado_que_lista(p)` e `reabrir_credor_de_pergunta_viva(p, executar=False)`, modo de leitura já empregado pelo backfill. (`app/chamados/services/disputa_emissao.py:2102-2129,2162-2164`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:265-285`)

A consulta mede ausência de motivo estruturado nos atos registrados. Existência de justificativa em mensagens antigas sem vínculo formal ao ato [nao verificado].

**3. Cabe na origem?** Sim. Validar o motivo obrigatório na porta humana de encerramento e gravá-lo junto com a transição. A disputa já possui esse modelo de validação. (`app/chamados/models.py:2399-2420`)

**4. Classe já curada ou em outra obra?**

- `ADMIN-FECHA-SEM-MOTIVO` segue registrada como saída simples. `app/docs/BACKLOG.md:2738`.
- Na disputa administrativa, a classe irmã já exige motivo. `app/chamados/models.py:2410-2420`, `app/docs/BACKLOG.md:1696`, `app/docs/CORTES.md:478`, `app/docs/RELATO.md:13813-13816`.
- E4B trata pergunta viva e âncora encerrada. `app/docs/BACKLOG.md:2609`.
- A exigência de usuário, antes/depois e motivo está na L-007. `app/docs/LEIS.md:65`.

**5. Desenho mínimo de obra**

O escritor central exige motivo no encerramento humano, recebe o autor e grava a auditoria estrita na mesma transação. Os leitores das telas exibem o motivo do ato. As portas devem propagar o campo até o escritor existente. (`app/chamados/models.py:143-231,327-337`, `app/core/observ.py:94-152`)

Arquivos propostos:

- `chamados/models.py`
- `chamados/services/fecho_runtime.py`
- `chamados/services/acoes_chamado.py`
- `chamados/services/fio.py`
- Templates de detalhe, fio, modal e painel de chamado. (`app/templates/chamados/detalhe_local.html:384-401`, `app/templates/chamados/fio_colaborador.html:261-278`, `app/templates/chamados/partials/modal_fio.html:696-716`, `app/templates/chamados/partials/painel_chamado_turno.html:69-83`)

**RED proposto:** POST de encerramento humano com status e motivo vazio deve falhar. Com motivo válido, deve gravar uma única transição com autor, antes/depois e motivo. Falha na auditoria 

[truncado em 20000 de 25159 caracteres]

## 19/12 17:51 · sessao 66da964f6344 · - · - · origem=Ronald (tmux)

**Estado da obra.** GRADE-FOLGA-GERADOR permanece viva e em fila. A consulta própria do gerador continua na ALLOWLIST, cuja retirada exige a cura simultânea. [app/docs/BACKLOG.md:1128; app/ponto/tests/test_catraca_folga_lancada_um_juiz.py:160-181]

GRADE-FOLGA-JUIZ pousou em `6f583cbc2`, centralizando carregamento e validade da folga, grade, precedência, declaração do dia e rejulgamento. O vigia de fase ficou fora; C5 foi fechado sem intervenção. [app/docs/BACKLOG.md:986-987,1127; app/docs/RELATO-ARQUIVO.md:55015-55017; app/escala/utils.py:1228-1250; app/ponto/services/declarar_dia.py:69-75; app/ponto/management/commands/rejulgar_ausencia_em_folga.py:51-65]

**Matriz pela regra**

| Caso | Esperado |
|---|---|
| Folga manual do vínculo antigo | Folga, pertence à pessoa. CORTES.md:567 |
| Folga e contrafolga | Se contrafolga é decisão humana expressa de trabalho, vence o ato humano mais novo. CORTES.md:718. Se é mera retirada em outro vínculo, alcance da revogação [nao verificado]. |
| Folga calendário × manual | Calendário somente do vínculo do dia; manual da pessoa. CORTES.md:567; LEIS.md:74 |
| Exportada | Correção pela porta existente, respeitada guarda explícita, trilha e Pauta DP. CORTES.md:716,718; LEIS.md:127,160-161 |
| Célula editada | Regeração automática preserva; decisão humana mais nova confirmada pode corrigir. LEIS.md:71; CORTES.md:718 |
| Dois vínculos | Geradora vigente escolhe vínculo; juiz recebe todas as folgas da pessoa. CORTES.md:490,493,567 |

`FolgaDia` é exclusivamente positiva, com unicidade vínculo/data. A retirada apaga a linha. O Plano pode registrar trabalho por edição humana ao desmentir calendário. [app/escala/models.py:1740-1763; app/escala/folgas.py:380-419,740-767] A precedência atual ainda inclui folga válida mesmo quando a célula editada diz trabalho. [app/ponto/precedencia.py:424-434,468-486]

**Arquivos comuns.** INTERVALO-PRE-ASSINALADO-CONTRATO está em voo, com interseção histórica em `celula.py` e achado em `escala/models.py`. A lista de arquivos da volta f18 não está disponível [nao verificado]. [app/docs/BACKLOG.md:2923; app/docs/RELATO.md:3,10925,4012-4013] DIA-DA-BATIDA-JUIZ-UNICO recebeu MOTOR como fatia e deve construir fora dos arquivos de INTERVALO. [app/docs/BACKLOG.md:1929] O317 e FOLHA-ONLINE encerraram, LASTRO pousou, O10-D publicou porta/carta e tem tela aberta. [app/docs/BACKLOG.md:1813,2633,2269,2805] Interseção atual das cópias [nao verificado].

**Perguntas de lei**

1. Folga manual de vínculo antigo pode determinar a paridade dos outros dias do novo vínculo 12x36/24x48? L-022 trata paridade da foto, L-023 trata complementação do ciclo, ambas sem tratar proveniência entre vínculos. CORTES:567 decide o fato de um dia, :490/493 escolhem o vínculo, :660/716 corrigem o dia e :718 ordena atos humanos. Nenhuma explicita extrapolação de fase entre vínculos. [app/docs/LEIS.md:73-74; app/docs/CORTES.md:490,493,567,660,716,718]
2. Caso contrafolga signifique retirar, no vínculo novo, a folga manual ainda gravada no antigo, a retirada revoga o fato pessoal? Os cortes :567, :716 e :718 definem validade, alcance e ordem de decisões humanas, sem definir o registro alvo dessa retirada. L-007 exige trilha e L-020 protege a célula. [app/docs/CORTES.md:567,716,718; app/docs/LEIS.md:65,71] Caso signifique decisão humana explícita de trabalho, :718 responde a pergunta.

## 19/12 17:51 · sessao 62dbca43c2fa · - · - · origem=Ronald (tmux)

**MESA-BOTOES-CEGOS-SEM-TRATADOR: achado confirmado.**

1. Os botões **Aplicar correção sugerida** e **Apagar** continuam enviando as ações `confirmar_correcao_pergunta` e `apagar_pergunta_cega`, respectivamente, ao modal (`app/templates/chamados/partials/modal_fio.html:188-204`). A URL chama `modal_fio_colaborador` (`app/chamados/urls.py:42`), cuja view encaminha o POST para `processar_post_fio` (`app/chamados/views.py:986-989`). Nenhum verbo está na porteira da supervisão (`app/chamados/services/fio.py:818-819`). Ambos chegam ao retorno `"Nada a fazer."` (`app/chamados/services/fio.py:981-1019`). Os testes existentes simulam gravação/exclusão direta, sem exercitar o POST (`app/chamados/tests/test_corrigir_pergunta_cega.py:54-74`).

2. O alcance atual inclui perguntas `saida_sem_entrada` ou `orfao_14h` sem data no texto e sem resposta vigente, listadas em cartão com disputa e permissão de atuação (`app/chamados/templatetags/chamados_extras.py:6-11`, `app/templates/chamados/partials/modal_fio.html:125,188`). O anexo cita o chamado 36687. Quantidade atual e cliques efetivos [nao verificado]. A consulta ORM reproduzindo carga, autorização e resposta vigente e contando pessoas e pessoas-dia foi encaminhada ao agente principal.

3. O gerador atual já busca a data da grade e recusa criar pergunta quando não consegue produzir texto (`app/chamados/services/disputa_emissao.py:365-387`). O catálogo ainda admite literal de data inválido (`app/chamados/catalogo/query.py:62-66`). Aviso e retirada dos botões removem a promessa enganosa. Corrigir o estoque exige a porta de domínio (`app/docs/LEIS.md:59,65`).

4. A linha segue registrada (`app/docs/BACKLOG.md:2176`). A medida foi arquivada (`app/docs/BACKLOG.md:2175`). Há classe relacionada em CHAMADO-PRESO-CLASSE-PORTAS-2611, fatia do ESCRITOR-UNICO-DE-CHAMADO E2 incompleto (`app/docs/BACKLOG.md:850-851`, `app/docs/RELATO.md:12696`). Absorção literal desta cura em CORTES [nao verificado]. O mesmo tipo de omissão já foi tratado para recusar e corrigir respostas (`app/chamados/services/fio.py:813-819,898-912`).

5. Obra pequena a média. Reutilizar a porta do fio, autorização, vínculo pergunta/cartão e releitura sob a trava do colaborador (`app/chamados/services/fio.py:818-881`, `app/chamados/models.py:3239-3259`). Corrigir pela autoridade do dia e pela data civil da ponta (`app/chamados/services/fio.py:40-95`, `app/chamados/models.py:3676-3685`). Retração de ocorrência comprovadamente inválida conserva a pergunta e registra ator, instante e motivo (`app/chamados/models.py:2441-2486,2499-2508,2546-2564`). Usar trilha estrita no mesmo atomic (`app/core/observ.py:94-110,137-141`). RED via POST de cada formulário real, verificando efeito, trilha, recusa de data incerta, autorização, corrida de resposta e rollback quando falha a auditoria. A lei aplicável é L-007 e L-123 (`app/docs/LEIS.md:65,146`).

Uma porta irmã merece o censo. `aplicar_declaracao_texto` posta no modal (`app/templates/chamados/partials/modal_fio.html:138-145`), mas seu tratador está na página de detalhe (`app/chamados/views.py:511-514`). Incidência [nao verificado].

## 19/12 17:51 · sessao 2111a593cbcc · - · - · origem=Ronald (tmux)

### [nome]-VIEW-EMPRESAS-VISIVEIS

**1. Já faz? Parcialmente.** Feriado ainda carrega o colaborador por PK sem restrição de empresa ou usuário e chama o escritor da célula. O dia precisa ser feriado com célula de folga. `app/ponto/views.py:3624–3650`, `app/colaboradores/services/calendario.py:879–881`.

`empresas_visiveis()` é um filtro global da interface: empresa ativa, excluindo CNPJ iniciado por `11222333`. O escopo por usuário é independente e existe em `get_colaboradores_visiveis(user)`: supervisão limitada às empresas dos setores ativos do usuário, supervisor de posto limitado aos postos vinculados, perfis administrativos amplos veem todos. `app/colaboradores/queries.py:78–87`, `app/colaboradores/mixins.py:200–265`.

A permissão para editar escalas é atribuída por padrão à supervisão e TI. Superuser passa e outras permissões podem ser concedidas na gestão. A falha alcança empresas ocultas e colaboradores fora do escopo de supervisão. Permissões efetivas na produção [nao verificado]. `app/colaboradores/mixins.py:322–331,355–387`, `app/core/views_quadro.py:21–45`.

Censo da família imediata:

- Escritas sem ambos os recortes: Resolver dia, regularizar, flip, retratar e desfazer retratação. `app/ponto/views.py:3512–3566,3434–3468`, `app/colaboradores/views.py:3119–3156`.
- Leituras sem ambos: calendário, detalhe, painel de vínculo, cadastro, fechamento e geolocalização. `app/colaboradores/views.py:2082–2117,512–522,269–275,1021–1045`, `app/ponto/views.py:987–1027,3420–3430`.
- Drawer diagnóstico já aplica escopo do usuário, mas ainda falta filtro global de empresa. `app/colaboradores/views.py:3104–3114`.
- Par Relâmpago já exige os dois filtros. `app/ponto/services/par_relampago_na_lista.py:407–409`.

**2. Quanto afeta?** Pessoas e dias efetivamente atingidos [nao verificado]. Contagem ORM proposta do universo oculto e das edições de feriado sobre alvos atualmente ocultos:

```python
from colaboradores.models import Colaborador
from colaboradores.queries import empresas_visiveis
from escala.models import CelulaDia
from core.models import LogAuditoria

ocultos = Colaborador.objects.exclude(empresa__in=empresas_visiveis())
dias = CelulaDia.objects.filter(colaborador__in=ocultos)
ocultos.count(), dias.count()

trilha = LogAuditoria.objects.filter(
    acao='editar_dia',
    modelo='CelulaDia',
    valor_depois__motivo__startswith='feriado vira dia de trabalho: ',
    valor_antes__trabalha=False,
    valor_depois__trabalha=True,
)
alterados = dias.filter(pk__in=trilha.values('objeto_id'))
alterados.values('colaborador_id').distinct().count()
alterados.values('colaborador_id', 'data').distinct().count()
```

`app/colaboradores/models.py:321`, `app/escala/models.py:1839–1849,1994`, `app/core/models.py:295–307`, `app/ponto/views.py:3649`, `app/ponto/portas/celula.py:761–769`.

**3. Origem.** Validação de cadastro ou aviso não impede carregar PK fora do alcance. A guarda cabe antes de carregar a pessoa na porta da interface. `app/ponto/views.py:3631`, `app/ponto/services/par_relampago_na_lista.py:407–409`.

**4. Classe.** Continua registrada em `app/docs/BACKLOG.md:2209`. UI-EMPRESA-OCULTA-POR-PK é correlata e tem medida declarada para retrato/preferência, especificamente. `app/docs/BACKLOG.md:2654`, `app/docs/RELATO.md:9693`. ESCOPO-POR-BASE está em curso para recorte por postos, sem prova de absorção de [nome]. `app/docs/BACKLOG.md:2915`, `app/docs/RELATO.md:8783–8784,8877`. Leis pertinentes `app/docs/LEIS.md:60,65,69`. Corte específico em CORTES [nao verificado].

**5. Desenho proposto.** Reaproveitar a interseção de `get_colaboradores_visiveis(user)` com `empresas_visiveis()` em `app/colaboradores/mixins.py`, consumir nas portas irmãs em `app/colaboradores/views.py` e `app/ponto/views.py`. `editar_dia` conserva a responsabilidade de escrever célula, trilha e efeitos posteriores. `app/ponto/portas/celula.py:749–788`.

RED proposto: empresa de diagnóstico ativa, empresa inativa e empresa normal fora do setor do supervisor, cada uma aberta por PK em leitura e escrita. Exigir recusa e ausência de alterações na célula e na trilha. Controle positivo com empresa normal autorizada. `app/ponto/views.py:3631–3650`, `app/ponto/portas/celula.py:749–772`.

## 19/12 17:51 · sessao 82bd2e77e805 · - · - · origem=Ronald (tmux)

**ADMIN-FECHA-SEM-MOTIVO — achado confirmado.** A porta aceita resolução vazia, e o escritor registra estado, autor e via sem exigir motivo. A porta irmã `DisputaSupervisao.admin_encerra` já exige motivo escrito. A cura pode aproveitar esse padrão, o escritor existente e `LogAuditoria`, sem migration. (app/chamados/models.py:505–511,327–337,2410–2420; app/docs/LEIS.md:65)

Dado fornecido registra 18 dias históricos. Alcance atual [nao verificado]. A consulta ORM e o desenho com RED foram encaminhados ao agente principal.

**VETO-ATO-HUMANO-MOSTRA-E-TRILHA — achado confirmado.** A reabertura humana ignora a consulta do veto e a trilha específica da exceção. Desarquivamento, disputa administrativa e reabertura de competência possuem trilhas próprias que omitem o veto. A assinatura de reabertura implementada para desligados também não contém o veto da régua. (app/chamados/models.py:1442–1445,1492–1498,1544–1558; app/chamados/views_arquivar.py:79–101; app/chamados/services/acoes_disputa.py:275–293; app/chamados/services/competencia_trancada.py:288–301; app/chamados/services/trilha_reabertura.py:29–42)

O vigia existente permite contar chamados, pessoas e dias atualmente vetados mediante o juiz canônico. Quantidade e origem humana efetiva [nao verificado]. A obra permanece registrada como complemento da O261. (app/ponto/services/furos_vetados.py:88–114; app/docs/BACKLOG.md:1174,1184; app/docs/CORTES.md:563)

## 19/12 17:50 · sessao 0161de76ab4d · - · - · origem=Ronald (tmux)

### Censo de FolgaDia

Quatro funções gravam diretamente `FolgaDia`:

- `_gerar_foto_folgas_no_ato` materializa o calendário no vínculo recebido, preservando registros manuais. `app/escala/folgas.py:179-235`.
- `lancar_folga` cria folga manual no vínculo recebido, com veto de precedência. `app/escala/folgas.py:318-362`.
- `_foto_do_dia` cria, altera, remove ou transforma foto de calendário em manual no vínculo recebido. Usada pelas portas de alteração e aplicação em lote. `app/escala/folgas.py:364-385,422-472`.
- `reparentar_folga` muda a FK da folga manual para o vínculo escolhido pela juíza quando a origem deixou de cobrir o dia e o destino está desocupado. Sem destino ou com destino ocupado, conserva o registro e deixa trilha. `app/escala/folgas.py:520-576`.

Entradas dessas portas incluem Plano de Folgas, declaração pelo chat e aceite de folga, atribuição individual ou coletiva de calendário, edição de calendário, materialização periódica e comando de reparentamento. `app/escala/views_plano_folgas.py:146-175,209-250`; `app/core/intake.py:78-79,92-93`; `app/ponto/services/declarar_dia.py:56-58,179-194`; `app/chamados/services/validacao.py:541-596`; `app/colaboradores/views.py:227-253`; `app/escala/views.py:620-647`; `app/escala/folgas.py:620-690`; `app/escala/management/commands/lavrar_foto_folgas.py:160-170`; `app/escala/management/commands/reparentar_folgas.py:19-37`.

### Ciclo de vida

- Troca, criação e correção de datas por `save()` acionam o signal que tenta migrar folgas manuais. O signal captura exceções e registra falhas. `app/colaboradores/services/vinculo.py:230-329,1002-1019`; `app/escala/signals.py:18-31,185-207`.
- Encerramento individual usa `save()` e dispara a migração se mudar datas. Fechamento em lote e reabertura de vigência impossível utilizam `update()` e regeneram células futuras, sem chamar a migração. `app/colaboradores/services/vinculo.py:669-694,758-781,854-895`.
- Reparentamento mantém folga de calendário no vínculo original. No passado anterior à competência corrente, o alcance da migração é o rejulgamento do mês que saiu do defeito. `app/escala/folgas.py:533-536,563-575`.
- Exclusão de vínculo elimina suas folgas por CASCADE. Exclusão de calendário deixa `calendario_origem=None` por SET_NULL. Reversão de snapshot e desfazimento de ajuste podem excluir vínculos. `app/escala/models.py:1740-1764`; `app/colaboradores/services/vinculo.py:1033-1072,1157-1189`.

### Leitores

O censo das consultas diretas encontra cálculo e defeito mensal do vínculo, carga por período, Plano, prévia e reconciliação do calendário, vigia de fase, diagnóstico, relatório de limbo, auditor C5, precedência e reparentamento. `app/escala/models.py:1396,1436,1460,1506-1509`; `app/escala/alimentacao.py:83-107`; `app/escala/views_plano_folgas.py:76-99`; `app/escala/folgas.py:94-122,194-213,348-381,546-585,713-775`; `app/escala/services/fase_conflitante.py:65-86`; `app/ponto/services/diagnostico_escala.py:89-104`; `app/relatorios/furos.py:78-108`; `app/chamados/management/commands/auditar_invariantes_chamados.py:1547-1586`; `app/ponto/precedencia.py:226-271`; `app/escala/management/commands/reparentar_folgas.py:28-35`.

A prévia do Plano requer preservação da simulação em memória, pois acrescenta e retira dias ainda não gravados antes de chamar o cálculo. `app/escala/folgas.py:725-742`. O C5 ainda aplica regra própria, excluindo exportadas, e pode contar foto de calendário do vínculo velho. `app/chamados/management/commands/auditar_invariantes_chamados.py:1564-1584`.

## 19/12 17:50 · sessao a22007e0c10a · - · - · origem=Ronald (tmux)

**Achado confirmado.** O gerador ainda filtra exclusivamente o próprio vínculo, embora o juiz reconheça a folga manual pertencente à pessoa. `app/escala/models.py:1430-1438,1459-1467`; `app/ponto/precedencia.py:226-271`.

Chamadores diretos de produção:

- Leitor com fallback — `app/escala/models.py:1243`.
- Regeneração e geração periódica — `app/ponto/portas/celula.py:341,1465`.
- Precedência — `app/ponto/precedencia.py:434`.
- Projeção do Plano de Folgas — `app/escala/folgas.py:741`.
- Vigia — `app/ponto/services/vigia_cadastro_futuro.py:85`.
- Censo e tripwire — `app/ponto/management/commands/censo_col900.py:115`, `app/ponto/management/commands/tripwire_celulas.py:27`.
- Correção retroativa — `app/colaboradores/management/commands/corrigir_escala_retroativa.py:120`.

Desenho proposto: perguntar ao juiz antes da aritmética, transportar suas candidatas em lote por pessoa, preservar o contrato separado da foto de fase e remover os filtros diretos do gerador junto com a entrada da ALLOWLIST. `app/escala/models.py:1399-1521`; `app/escala/alimentacao.py:83-104`; `app/ponto/tests/test_catraca_folga_lancada_um_juiz.py:160-181`.

A consulta do juiz é pura depois da carga. O cálculo atual pode executar até quatro consultas FolgaDia por dia. A carga por pessoa e período custa uma consulta e permite eliminar as consultas diárias. `app/ponto/precedencia.py:226-251`; `app/escala/models.py:1436-1438,1459-1460,1506-1511`.

A alteração de código deixa intacto o passivo já gravado até um ato de regeneração. O cron pula células existentes futuras, e a regeneração formal protege células humanas e competências exportadas na operação ordinária. `app/ponto/portas/celula.py:336-365,1474-1491`. Contagens efetivas de produção [nao verificado].

## 19/12 17:47 · sessao bb203f52405e · ROTULO-APLICADA-SEM-BATIDA · construtor · origem=Code

RESUMO: verde 0 | proximo: Code executar suite, RED e mutantes | onde: app/chamados/tests/test_resumo_so_diz_gravado_com_batida.py:87

**Obra ROTULO-APLICADA-SEM-BATIDA construída.** [nao verificado]

[Diff completo contra a base 90bcd7b](</tmp/tmp.d94r96Tq9s/ROTULO-APLICADA-SEM-BATIDA.diff>).

`py_compile` passou nos dez arquivos indicados. `git diff --check` passou. Os quatro mutantes tiveram sua aplicabilidade conferida. Suite, RED e execução dos mutantes ficam pendentes da certificação pelo Code. [nao verificado]

## Decisões

| Decisão | Implementação |
|---|---|
| D1 | `RAMOS_COM_BATIDA` declara os três ramos do juiz existente. `app/chamados/juizes.py:752` |
| D2 | Uma chamada ao juiz detalhado fornece `prova_batida` e o motivo da resolução. `app/chamados/services/explicador.py:122` |
| D3 | Preservada a semântica de `gravou=False`. `app/chamados/services/explicador.py:136` |
| D4 | Resumo distingue batida provada, outra via e recusa. Ausência da chave equivale a prova ausente. `app/chamados/services/desenlace.py:67` |
| D5 | Testemunha retorna `carimbada`, com o mesmo custo de leitura. `app/chamados/services/materializacao.py:954,975` |
| D6 | Censo não encontrou leitor do literal nos arquivos vedados. `app/chamados/services/fio.py:380,599`, `app/templates/chamados/partials/modal_fio.html:237` |
| D7 | Oito cenários solicitados e um cenário adicional de validada sem gravar juntamente com outra via. `app/chamados/tests/test_resumo_so_diz_gravado_com_batida.py:87` |
| D8 | Expectativas e dublê migrados conforme o censo abaixo. |

## Censo D5

**Expectativas migradas:**

- `app/chamados/tests/test_estado_aplicacao.py:75`
- `app/chamados/tests/test_e4c_f5_voltaC_sitios.py:123`
- `app/chamados/tests/test_bug_par_projetado.py:1168,1173,1213`

**Leitores de produção inspecionados:**

- Fio e guarda de validação. `app/chamados/services/fio.py:362,380,599`
- Explicador, que consulta os estados de recusa. `app/chamados/services/explicador.py:134`
- Calendário, que consulta `aplicavel` e `ja_satisfeita`. `app/colaboradores/services/calendario.py:126`
- Tags e modal. `app/chamados/templatetags/chamados_tags.py:164`, `app/templates/chamados/partials/modal_fio.html:237`

As referências históricas a `aplicada` em `app/chamados/tests/test_badge_via_paridade.py:2,32` são mensagens do teste cuja expectativa continua sendo `recusada_paridade`.

Preservados os homônimos em `app/core/intake_conversa.py:18`, `app/core/views_ia.py:892` e `app/ponto/management/commands/rederivar_minutos_h06_comp11.py:191,263,275`.

## D8 — Dublês

- Migrado o item resolvido sintético para `prova_batida=True`. `app/chamados/tests/test_bug_par_projetado.py:312`
- Acrescentado teste de item legado sem a chave. `app/chamados/tests/test_desenlace.py:40`
- Nenhum dublê da projeção booleana alcançando diretamente o explicador foi localizado no censo estático. `app/chamados/tests/test_explicador_disputa.py:46`, `app/chamados/tests/test_o261_paridade_respeita_a_lampada.py:202`. Alcance transitivo em execução [nao verificado].

## RED-CERTO

Razões esperadas de falha contra a base, pendentes de execução.

| Cenário | RED esperado | Teste | [nao verificado]
|---|---|---|
| Slot vivo | Prova ausente no item | `test_resumo_so_diz_gravado_com_batida.py:87` |
| Célula absolveu | Resumo afirma gravado | `test_resumo_so_diz_gravado_com_batida.py:97` |
| Caso misto | Resumo omite outra via | `test_resumo_so_diz_gravado_com_batida.py:107` |
| Vinculada retratada | Trilha sem batida vira afirmação de gravado | `test_resumo_so_diz_gravado_com_batida.py:116` |
| Recusa mais outra via | Contagem incompleta | `test_resumo_so_diz_gravado_com_batida.py:138` |
| Validada sem gravar mais outra via | Contagem incompleta | `test_resumo_so_diz_gravado_com_batida.py:151` |
| Madrugada do mesmo turno | Prova ausente no item | `test_resumo_so_diz_gravado_com_batida.py:161` |
| Consultas | Resumo sem distinção entre provas | `test_resumo_so_diz_gravado_com_batida.py:171` |
| Carimbo sem batida | Estado incorreto | `test_resumo_so_diz_gravado_com_batida.py:187` |
| Item legado | Afirmação de gravado sem prova | `test_desenlace.py:40` |

A conta estática da base é de cinco consultas, discriminadas no teste. A medição em execução permanece [nao verificado]. `app/chamados/tests/test_resumo_so_diz_gravado_com_batida.py:175,180`.

## Mutantes

**M1 — Todo ramo aprovado conta como batida.**

Deve falhar `test_RED_celula_absolveu_sem_batida_e_outra_via`, linha 97.

```diff
diff --git a/app/chamados/services/explicador.py b/app/chamados/services/explicador.py
--- a/app/chamados/services/explicador.py
+++ b/app/chamados/services/explicador.py
@@ -124,1 +124,1 @@
-        prova_batida = ramo in RAMOS_COM_BATIDA
+        prova_batida = veredito
```

**M2 — Desenlace ignora `prova_batida`.**

Deve falhar `test_RED_uma_batida_e_uma_outra_via`, linha 107.

```diff
diff --git a/app/chamados/services/desenlace.py b/app/chamados/services/desenlace.py
--- a/app/chamados/services/desenlace.py
+++ b/app/chamados/services/desenlace.py
@@ -70,1 +70,1 @@
-            _outras = sum(1 for i in _itens if i.get('gravou') is not False and not i.get('prova_batida'))
+            _outras = 0
```

**M3 — Recusa conta também como outra via.**

Deve falhar `test_RED_recusa_e_outra_via_contam_uma_vez_cada`, linha 138.

```diff
diff --git a/app/chamados/services/desenlace.py b/app/chamados/services/desenlace.py
--- a/app/chamados/services/desenlace.py
+++ b/app/chamados/services/desenlace.py
@@ -70,1 +70,1 @@
-            _outras = sum(1 for i in _itens if i.get('gravou') is not False and not i.get('prova_batida'))
+            _outras = sum(1 for i in _itens if not i.get('prova_batida'))
```

**M4 — Testemunha volta a dizer `aplicada`.** [nao verificado]

Deve falhar `test_RED_testemunha_diz_carimbada_mesmo_sem_batida`, linha 187.

```diff
diff --git a/app/chamados/services/materializacao.py b/app/chamados/services/materializacao.py
--- a/app/chamados/services/materializacao.py
+++ b/app/chamados/services/materializacao.py
@@ -975,1 +975,1 @@
-        return {'estado': 'carimbada', 'detalhe': ''}
+        return {'estado': 'aplicada', 'detalhe': ''} [nao verificado]
```

**Certificação funcional pendente do Code e do opus verificador.** [nao verificado]

## 19/12 17:43 · sessao 7aa7068a3114 · O50-CELULA-APOS-DESLIGAMENTO · construtor · origem=Code

RESUMO: verde 0 | proximo: Code executar RED-CERTO e conferir os seis mutantes | onde: app/ponto/tests/test_o50_celula_apos_desligamento.py:75

## Construção — O50

Cura aplicada nas duas portas automáticas. O dia da demissão permanece incluído e os dias posteriores ao desligamento efetivado são vetados antes da escrita. (app/ponto/portas/celula.py:140,353,1482)

### Decisões

| Decisão | Entrega e localização |
|---|---|
| D1 | Auxiliar compartilhada que compõe `esta_desligado` com a data civil. Juízes novos = 0. `app/ponto/portas/celula.py:140` |
| D2 | Data ausente libera a avaliação pela vigência. Aviso agendado consulta a autoridade de desligamento. `app/ponto/portas/celula.py:142` |
| D3 | Readmissão pela porta própria e afastamento contemplados nos testes. `app/ponto/tests/test_o50_celula_apos_desligamento.py:118` |
| D4 | Veto anterior à criação, reescrita e enriquecimento de DNA. Comparação integral dos campos da célula existente. `app/ponto/portas/celula.py:353,1482` e `app/ponto/tests/test_o50_celula_apos_desligamento.py:90` |
| D5 | Guarda de exportação anterior ao veto. Ramo fora da vigência e laço `rejulgar` preservados. `app/ponto/portas/celula.py:295,346,353,403` |
| D6 | Colaborador carregado em lote pelo `select_related`. Teste compara as consultas de 2 e 20 colaboradores. `app/ponto/portas/celula.py:1450,1470` e `app/ponto/tests/test_o50_celula_apos_desligamento.py:166` |
| D7 | Alterações restritas aos dois arquivos indicados. `app/ponto/portas/celula.py:140,353,1441,1470,1482` |
| D8 | Casos a–j implementados, incluindo teste adicional da precedência da guarda exportada. `app/ponto/tests/test_o50_celula_apos_desligamento.py:75,90,118,154,166,181` |
| D9 | Censo abaixo. |

D6 inclui uma verificação da presença de data por vínculo antes do laço de dias. Isso também preserva a execução dos selos que extraem isoladamente o gerador com colaboradores simplificados e sem data de demissão. (`app/ponto/portas/celula.py:1471`, `app/ponto/tests/test_cadastro_futuro_c5b.py:253`, `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:269`). Execução desses selos [nao verificado].

### D6 — Ordem das gravações

- **Desligamento:** `_efetivar` grava situação e data de demissão em `app/colaboradores/services/desligamento.py:230`. A gravação atribui os campos ao objeto e salva em `app/colaboradores/services/colaborador.py:134`. Depois ocorre o fechamento dos vínculos em `app/colaboradores/services/desligamento.py:232`.
- O fechamento atualiza a vigência, relê os vínculos e chama o suplemento futuro em `app/colaboradores/services/vinculo.py:669,687,690`. Este chega à regeneração em `app/ponto/services/cadastro_futuro.py:65`. Portanto, nesse percurso, o vínculo relido acessa o cadastro já atualizado.
- **Reativação:** situação ativa e data limpa são atribuídas em `app/colaboradores/services/desligamento.py:322-324` e persistidas pela porta própria em `app/colaboradores/services/colaborador.py:184-200`. A revinculação posterior carrega o colaborador em `app/colaboradores/views.py:441` e cria o vínculo em `app/colaboradores/services/vinculo.py:317`.

### Quem mais lê

- Classificação pós-demissão e grade da célula — `app/escala/services/leitor_celula.py:30,45,487`.
- Entidade que guarda trabalho, geradora e DNA — `app/escala/models.py:1844,1850,1855`.
- Vigência e desligamento — `app/escala/alimentacao.py:213` e `app/colaboradores/services/desligamento.py:27`.
- Cartório e folha — `app/ponto/services/cartorio.py:1616` e `app/folha/export.py:335`.

### D9 — Selos existentes

| Arquivo | Expectativa encontrada |
|---|---|
| `app/escala/tests/test_selo_celula_alem_do_vinculo.py:70` | Reescrita da célula fora da vigência. |
| `app/ponto/tests/test_bateria_bo0611_05_ferias_desligado.py:753` | Célula posterior preexistente, gerada antes da demissão. |
| `app/ponto/tests/test_bateria_bo0611_05_ferias_desligado.py:766,773` | Ausência de célula após o encerramento do vínculo. |
| `app/ponto/tests/test_sem_celula_11_afastado_tem_celula.py:66` | Última célula na data da demissão. |
| `app/folha/tests/test_causas.py:441,474` | Geração com colaborador ativo. |
| `app/escala/tests/test_bug135_furo_sem_premissa.py:45,60,67` | Células e furos anteriores ao ato de desligamento. |
| `app/chamados/tests/test_hx_ata_nao_sabe.py:45,71` | Projeção de fora do vínculo após alteração da situação. |
| `app/folha/tests/test_lei_desligado_nao_trava.py:73` | Célula pós-demissão semeada diretamente para testar retenção. |
| `app/chamados/tests/test_o66_classe_c_memoria.py:200` | Passivo pós-demissão em memória para testar julgamento. |

Esses selos permanecem fora do diff. Compatibilidade em execução [nao verificado].

## Prova

- `python3 -m py_compile` com `PYTHONDONTWRITEBYTECODE=1` retornou rc 0 para os dois arquivos entregues.
- O diff da entrega e os seis mutantes passaram em `git apply --check --recount --unidiff-zero`, sobre cópias temporárias.
- Suite, RED executado, morte dos mutantes e número efetivo de consultas [nao verificado], conforme o rito reservado ao Code. [nao verificado]

**Motivo esperado do RED:** a, b e c falham na base porque a cobertura do vínculo permite nascerem células posteriores ao dia 10. A asserção compara o conjunto de datas efetivamente persistidas, em ambas as portas. (`app/ponto/tests/test_o50_celula_apos_desligamento.py:75`)

## Mutantes

### M1 — Veto somente no gerador

O regenerador volta a criar dias posteriores à saída. O caso a/b/c deve matar o mutante. (`app/ponto/tests/test_o50_celula_apos_desligamento.py:75`)

```diff
diff --git a/app/ponto/portas/celula.py b/app/ponto/portas/celula.py
--- a/app/ponto/portas/celula.py
+++ b/app/ponto/portas/celula.py
@@ -353,3 +352,0 @@
-            if _dia_apos_desligamento(ec.colaborador, d):
-                d += datetime.timedelta(days=1)
-                continue
```

### M2 — Veto somente na regeneração

O gerador volta a criar dias posteriores à saída. Os casos a/b/c e j devem matar o mutante. (`app/ponto/tests/test_o50_celula_apos_desligamento.py:75,166`)

```diff
diff --git a/app/ponto/portas/celula.py b/app/ponto/portas/celula.py
--- a/app/ponto/portas/celula.py
+++ b/app/ponto/portas/celula.py
@@ -1482,2 +1481,0 @@
-            if tem_data_demissao and _dia_apos_desligamento(colaborador, d):
-                continue
```

### M3 — Dia da demissão excluído

Os casos a/b e i exigem a célula do dia 10. (`app/ponto/tests/test_o50_celula_apos_desligamento.py:75,154`)

```diff
diff --git a/app/ponto/portas/celula.py b/app/ponto/portas/celula.py
--- a/app/ponto/portas/celula.py
+++ b/app/ponto/portas/celula.py
@@ -143 +143 @@
-    if demissao is None or data <= demissao:
+    if demissao is None or data < demissao:
```

### M4 — Desligado sem data vetado

O caso f exige todos os dias cobertos pela vigência nas duas portas. (`app/ponto/tests/test_o50_celula_apos_desligamento.py:127`)

```diff
diff --git a/app/ponto/portas/celula.py b/app/ponto/portas/celula.py
--- a/app/ponto/portas/celula.py
+++ b/app/ponto/portas/celula.py
@@ -143 +143 @@
-    if demissao is None or data <= demissao:
+    if demissao is not None and data <= demissao:
@@ -1482 +1482 @@
-            if tem_data_demissao and _dia_apos_desligamento(colaborador, d):
+            if _dia_apos_desligamento(colaborador, d):
```

### M5 — Aviso agendado vetado

O caso e inclui o dia 31 com aviso agendado para o dia 30 e situação ativa. (`app/ponto/tests/test_o50_celula_apos_desligamento.py:121`)

```diff
diff --git a/app/ponto/portas/celula.py b/app/ponto/portas/celula.py
--- a/app/ponto/portas/celula.py
+++ b/app/ponto/portas/celula.py
@@ -147 +147 @@
-    return esta_desligado(colaborador)
+    return True
```

### M6 — Célula existente alterada

O caso d compara integralmente a célula anterior e posterior ao ato, inclusive com DNA nulo. (`app/ponto/tests/test_o50_celula_apos_desligamento.py:90`)

```diff
diff --git a/app/ponto/portas/celula.py b/app/ponto/portas/celula.py
--- a/app/ponto/portas/celula.py
+++ b/app/ponto/portas/celula.py
@@ -353 +353 @@
-            if _dia_apos_desligamento(ec.colaborador, d):
+            if _dia_apos_desligamento(ec.colaborador, d) and d not in existentes:
@@ -1482 +1482 @@
-            if tem_data_demissao and _dia_apos_desligamento(colaborador, d):
+            if tem_data_demissao and _dia_apos_desligamento(colaborador, d) and d not in existentes:
```

## Diff da entrega

[Diff completo](</tmp/tmp.8NRdWla1oh/O50.diff>), contendo os dois arquivos:

- [app/ponto/portas/celula.py](/home/ronald/wt-codex-o50-celula-apos-desligamento-173300/app/ponto/portas/celula.py:140)
- [app/ponto/tests/test_o50_celula_apos_desligamento.py](/home/ronald/wt-codex-o50-celula-apos-desligamento-173300/app/ponto/tests/test_o50_celula_apos_desligamento.py:1)

Diff de produção:

```patch
diff --git a/app/ponto/portas/celula.py b/app/ponto/portas/celula.py
--- a/app/ponto/portas/celula.py
+++ b/app/ponto/portas/celula.py
@@ -136,6 +136,16 @@
 
 # ---------------------------------------------------------------- gerar ---
 # (corpos movidos byte a byte de ponto/management/commands/gerar_celulas.py)
+
+def _dia_apos_desligamento(colaborador, data):
+    """Composição da autoridade de desligamento com a data do dia, sem juiz novo."""
+    demissao = getattr(colaborador, 'data_demissao', None)
+    if demissao is None or data <= demissao:
+        return False
+    from colaboradores.services.desligamento import esta_desligado
+
+    return esta_desligado(colaborador)
+
 
 def regenerar_celulas_vinculo(ec, desde, ate, autor=None, motivo='', barrados=None, *,
                               hoje, apesar_da_lavra='', estender_horizonte=True,
@@ -338,6 +348,11 @@
                 _barr_ini = d if _barr_ini is None else min(_barr_ini, d)
                 _barr_fim = d if _barr_fim is None else max(_barr_fim, d)
                 d += datetime.timedelta(days=1); continue
+            # O50: dia coberto pelo vínculo, mas posterior ao desligamento efetivado.
+            # Deixa também o passivo existente para o ato próprio de cura.
+            if _dia_apos_desligamento(ec.colaborador, d):
+                d += datetime.timedelta(days=1)
+                continue
             valor = ec.eh_dia_trabalho_calculado(d)
             dna = montar_dna(ec, d, valor)
             cel = existentes.get(d)
@@ -1423,9 +1438,9 @@
     # vigente tem celula, e afastamento e ausencia que COBRE a celula, nunca falta de celula. O filtro
     # `colaborador__situacao='ativo'` que morava aqui deixava 11 afastados com EC ativa sem um dia sequer
     # (330 dias na 10, `sem_celula` RETENDO), enquanto `regenerar_celulas_vinculo` -- o outro escritor do
-    # dna -- nunca filtrou. O universo agora e o MESMO nos dois: EC ativa e a vigencia pela copia UNICA de "o
-    # vinculo cobre a data?", `escala/alimentacao.py::vinculo_cobre_a_data` (ESCALA E2 22/10, E4 25/10) -- nenhum predicado novo. Situacao
-    # nao entra; o desligado sai pelo `data_fim` que a porta de desligamento escreve (BUG 95).
+    # dna -- nunca filtrou. Os dois escritores perguntam à autoridade de vigência
+    # `escala/alimentacao.py::vinculo_cobre_a_data` (ESCALA E2 22/10, E4 25/10).
+    # O50: compõem essa resposta com o desligamento efetivado, inclusive quando o vínculo ainda cobre o dia.
     # D7 (matriz BUG-CADASTRO-NAO-ALCANCA-O-FUTURO): o universo e a VIGENCIA DECLARADA -- a candidatura da juiza
     # (`escala/alimentacao.py::q_sem_vigencia_declarada`, o contrario de `tem_vigencia_declarada`) --, nao
     # `ativa=True`: o vinculo inativo com `data_fim` futuro cobre os dias ate o fim e a celula AUSENTE dele nascia
@@ -1452,6 +1467,8 @@
             _por_colab.setdefault(_cel.colaborador_id, {})[_cel.data] = _cel
     for ec in ecs:
         existentes = _por_colab.setdefault(ec.colaborador_id, {})
+        colaborador = ec.colaborador
+        tem_data_demissao = getattr(colaborador, 'data_demissao', None) is not None
         for d in dias:
             # HX-GERADOR-VIGENCIA: cada dia so pela EC VIGENTE nele. Sem
             # este recorte, 2 ECs ativas fazem a ultima do queryset vencer
@@ -1461,6 +1478,8 @@
                 continue
             if not ec.ativa and (d <= hoje
                                  or vinculo_do_dia(ec.colaborador_id, d, _candidatos[ec.colaborador_id]) is not ec):
+                continue
+            if tem_data_demissao and _dia_apos_desligamento(colaborador, d):
                 continue
             valor = ec.eh_dia_trabalho_calculado(d)
             cel = existentes.get(d)
```

**Entregue para certificação pelo Code.** A validação comportamental permanece [nao verificado].

## 19/12 17:36 · sessao 14d3905dc62d · ROTULO-APLICADA-SEM-BATIDA · leitura · origem=Code

RESUMO: achado | proximo: aviso na testemunha de aplicacao, pela prova existente | onde: app/chamados/services/materializacao.py:972

## 1. ENTRADA-DE-OBRA

**(a) O sistema já diz a verdade em outro lugar da mesma tela?** Sim, parcialmente.

- O modal já informa que a pergunta está validada e a batida não está no espelho quando uma proposta de declaração encontra um marco faltante. É o tratamento O318. `app/templates/chamados/partials/modal_fio.html:131-149`
- O explicador já distingue pergunta resolvida de pergunta validada sem gravar ponto. O desenlace apresenta essa distinção no resumo da disputa. `app/chamados/services/explicador.py:121-147`, `app/chamados/services/desenlace.py:63-81`
- Entretanto, quando o juiz de fechamento absolve pela via administrativa, o explicador pode concluir que está resolvida e o desenlace dizer «Tudo validado e gravado». `app/chamados/services/explicador.py:121-132`, `app/chamados/services/desenlace.py:80`

Há ainda uma diferença importante em relação ao relato de novembro. O valor interno `aplicada` existe, mas o modal atual não tem um ramo que desenhe literalmente esse rótulo. Desenha **Validada**, pendência administrativa e determinados estados da testemunha. `app/templates/chamados/partials/modal_fio.html:224-284`

**(b) Medição.**

| Registro | Perguntas | Colaboradores | Fonte |
|---|---:|---:|---|
| 13/12, 08:29 | 361 | 88 | `app/docs/BACKLOG.md:2520` |
| 13/12, 14:09 | 373 | 88 | `app/docs/RELATO.md:5516` |

A primeira medição pertence à rodada `logs/FILA-LIVRE/sondas_1312d`, executada na sombra, em transação READ ONLY. A segunda pertence à `entrada_1312_p5`. `app/docs/RELATO.md:5290`, `:5297`, `:5516`

**Qual função produziu os 361/88?** [nao verificado]. Os scripts e resultados originais não estão disponíveis nesta cópia. O registro do censo de 16/11 confirma o defeito no código daquela data e declara o total da frota não verificado. `app/docs/RELATO-ARQUIVO.md:45538`

**(c) Cabe em aviso simples na origem?** Sim. Essa conclusão já foi registrada em 13/12 à tarde. A testemunha deve informar o efeito comprovado da resolução. As cascas que hoje omitem esse estado precisam exibi-lo. `app/docs/RELATO.md:5516`, `app/chamados/services/materializacao.py:948-975`, `app/templates/chamados/partials/modal_fio.html:237-284`

**(d) A classe já foi curada?**

- ROTULO-APLICADA-SEM-BATIDA seguia viva em 17/12, aguardando DESLIGADO pelo compartilhamento de `materializacao.py`. `app/docs/RELATO.md:9312-9314`
- MATERIALIZACAO-HORA-FALTOU-APLICADA é a mesma mentira diante do veredito `faltou`. Está registrada como obra separada. `app/docs/BACKLOG.md:2185`
- BUG-PAR já corrigiu duas vias de recusa que recebiam indevidamente `aplicada`. `app/chamados/services/materializacao.py:935-966`
- MESA-VALIDA-SEM-BATIDA recebeu em 19/12 a decisão de aviso simples, sem obra. `app/docs/BACKLOG.md:2177`
- FIO-MORTO-E-ESTRUTURAL já estabeleceu a distinção entre carimbo de saída da fila e resolução do fato. `app/docs/CORTES.md:459`

## 2. Juízes existentes

| Autoridade | O que responde | Quando desconhece |
|---|---|---|
| `fato_do_marco_no_espelho` | Se o marco cobrado tem lâmpada acesa na ata da célula. | `None` por falta de motivo, célula, marco ou lâmpada identificável. `juizes.py:1004-1072` |
| `_decisao_materializacao_de_fato` | Se a materialização tem testemunha externa. Entrega veredito, ramo e testemunha. | O retorno é booleano. Há ramos de aprovação que dispensam consulta à batida. `juizes.py:751-892` |
| `_pergunta_materializada_de_fato` | Projeção booleana da decisão anterior. | Não entrega terceiro estado. `juizes.py:738-741` |
| `vigia_carimbo.classificar_pergunta` | `com_registro`, `sem_plantio_nenhum`, `plantio_fora_do_slot`, `slot_nao_derivavel`. É o classificador usado por `passivo_validado`. | `slot_nao_derivavel` informa impossibilidade de derivar o slot. `services/vigia_carimbo.py:65-79`, `services/passivo_validado.py:45,359,499` |
| `_slot_esperado` | Instante e tipo pelo mesmo derivador do plantio. | Sentinelas como `PLANTIO_SEM_TS`, `SEM_RESPOSTA_VIGENTE` e `VETO_TEMPORAL`. `juizes.py:367-435` |
| `_batidas_na_janela_do_plantio` | Batida apurável já existente no slot derivado, inclusive de chão. Identifica também impedimento por retratação. | Depende de slot previamente derivado. `services/materializacao.py:1052-1062` |
| `_resposta_concorda_com_a_luz` | Concordância entre resposta e batida que acendeu o marco, pela tolerância existente. | Lâmpada sem prova, pausa dupla ou hora incomparável devolvem `None`. `juizes.py:1510-1569` |
| `marcos_acesos` | Se os marcos cobrados pelo chamado estão satisfeitos. | Marco ou ata insuficientes. `app/ponto/services/lastro.py:180-213` |
| `batidas_apuraveis` | Universo de batidas que participa da apuração, excluindo retratadas e incluindo pendentes de DP. | É uma seleção de marcas, sem veredito sobre a pergunta. `app/ponto/turnos.py:2992-3025` |
| `procedencia` | Origem, autor, data e vínculo das marcações apresentadas. | Ausência de origem ou autor registrado. Exclui as batidas de chão `app`. `app/ponto/services/procedencia_batida.py:34-89` |
| `veredito_lavrado` | Cache do juiz de materialização. | `indeterminado` por erro, ou lavra inaproveitável por vencimento ou alteração de insumo. `app/chamados/veredito_lavrado.py:213-237,263-290` |

Os caminhos abreviados da tabela estão sob `app/chamados/`.

### Qual é a autoridade exata?

**`_decisao_materializacao_de_fato` é a autoridade da materialização da pergunta.** É necessário ler o ramo e a testemunha que ela já entrega. Os ramos `slot`, `slot_vinculada` e `lampada_espelho` identificam a batida que sustenta a decisão. `app/chamados/juizes.py:812-838,883-887`

O booleano isolado apresenta uma limitação para esta obra. Pode retornar verdadeiro por identidade, competência antiga, ausência de acusação da lei, destino encerrado ou retratação auditada. Nesses casos, a decisão pode ter dispensado a investigação da batida. `app/chamados/juizes.py:744-799,841-869`

Consequentemente, `com_registro` do vigia também abrange encerramentos legítimos por outra testemunha. `app/chamados/services/vigia_carimbo.py:65-79`

Para o aviso sobre o **marco cobrado**, a resposta de três estados já existe em `fato_do_marco_no_espelho`. Para provar a **aplicação da resposta**, a decisão detalhada de materialização é a fonte. Não encontrei uma função existente que responda simultaneamente pelos dois significados com um único triestado. [nao verificado]

Há um cuidado adicional na leitura de intervalos. O juiz agrega as lâmpadas por `bool(estado_da_lampada(...))`, podendo converter uma lâmpada individual indeterminada em falso quando todas as entradas estão presentes na ata. `app/chamados/juizes.py:1061-1072`

## 3. Vias que podem carimbar sem plantar batida

O catálogo distingue vias sem testemunha derivada da resposta e vias sem lastro. `app/chamados/models.py:4692-4729`

Para uma pergunta de hora respondida e carimbada, o retorno atual é `aplicada` em todas as linhas abaixo, salvo as três exceções indicadas. `app/chamados/services/materializacao.py:958-975`

| Via | Rótulo verdadeiro disponível hoje | Origem |
|---|---|---|
| `admin_decidiu` | Admin decidiu o fato do dia | `models.py:3725-3742` |
| `celula_absolveu` | Célula soberana absolveu o dia | `models.py:3093,3146`, `reconciliador.py:753` |
| `cadastro_folga` | Folga não definida no cadastro | `juizes.py:2017-2042` |
| `adesao` | Furo agrupado sob adesão | `juizes.py:2017-2042` |
| `ausencia_dia` | Dia resolvido pela ausência declarada | `services/materializacao.py:1195-1222` |
| `completude_turno` | Turno fechado por saída real | `juizes.py:2043-2059` |
| `fantasma` | Pergunta fantasma | `models.py:4121-4128` |
| `sem_turno_aberto` | Sem turno aberto no dia | `reconciliador.py:410` |
| `juiz_aprovou` | Já aprovada pelo juiz no ato | `services/materializacao.py:2542-2559` |
| `duplicata` | Duplicata de pergunta do mesmo fato | `services/fio.py:1855-1870` |
| `motivo_retratado` | Motivo da pergunta removido | `models.py:2549-2561` |
| `competencia_trancada` | Competência imutável | `models.py:3151,3757-3758` |
| `chamado_encerrado` | Destino encerrado sem testemunha de turno | `juizes.py:2059`, `services/disputa_emissao.py:2420-2423` |
| `legado_sem_lastro` | Legado carimbado sem testemunha | `models.py:3106,3149` |
| `declaracao` | Colaborador declarou hora | `services/materializacao.py:1195-1222,1565-1581` |
| `paridade_recusada` | `recusada_paridade` | `services/materializacao.py:935-947,1670` |
| `fato_ocupado` | `recusada_fato_ocupado` | `services/materializacao.py:935-947,1922-1933` |
| `desligamento` | `encerrada_desligamento` | `models.py:3744-3753`, `services/materializacao.py:958-959` |

Os caminhos abreviados estão sob `app/chamados/`. Os textos de apresentação das vias estão em `app/chamados/models.py:3134-3153`.

Duas particularidades relevantes:

- `declaracao` pode resultar da absorção de uma irmã por ausência, ou do reuso de batida existente. O nome da via não garante criação de uma marca nova. `app/chamados/services/materializacao.py:1195-1222,1565-1581`
- `fato_materializado` troca a via de uma pergunta que já chegou carimbada, após a confirmação da lâmpada pelo chamador. Não é um escritor de batida e não aparece entre os textos de `VIAS` consultados. `app/chamados/models.py:3097-3102,3134-3153,4109-4118`

**O que a tela mostra hoje:** o modal apresenta o estado da validação e determinados detalhes de aplicação. O explicador, quando o juiz absolve, usa o texto de `via_resolucao`, mas só marca `gravou=False` automaticamente para os estados de recusa reconhecidos. Portanto, as demais vias podem contribuir para o resumo «Tudo validado e gravado». `app/templates/chamados/partials/modal_fio.html:224-284`, `app/chamados/services/explicador.py:121-132`, `app/chamados/services/desenlace.py:63-81`

## 4. Censo de consumidores

### Produção

| Local | Consumo e efeito de um estado novo |
|---|---|
| `app/chamados/models.py:5590` | Reexporta a função. |
| `app/chamados/services/fio.py:362-387` | Repassa o dicionário. A guarda de Validar usa uma lista de estados impeditivos. Um estado desconhecido não impede por si. |
| `app/chamados/services/fio.py:405-444` | Consulta a testemunha para decidir disponibilidade do formulário. |
| `app/chamados/services/fio.py:599` | Calcula e anexa o estado a cada pergunta do cartão. |
| `app/chamados/services/tarefa_do_dia.py:1035-1057` | Consome a disponibilidade do formulário para decidir o destino da ação. |
| `app/chamados/templatetags/chamados_tags.py:150-166,292-301` | Encaminha a leitura e a guarda compartilhada. |
| `app/templates/chamados/partials/modal_fio.html:237-284` | Enumera estados explicitamente. Um estado novo fica invisível. |
| `app/templates/chamados/partials/_pergunta_card.html:26-54` | Consulta aplicação no ramo ainda passível de validação. Um novo estado de pergunta já carimbada exige exposição no ramo correspondente. |
| `app/templates/chamados/detalhe_local.html:290`, `app/chamados/views.py:439` | Página e fragmento HTMX usam o cartão anterior. |
| `app/colaboradores/services/calendario.py:106-135` | Resolver oferece validação apenas para `aplicavel` e `ja_satisfeita`. Outro estado vira motivo informativo. |
| `app/templates/colaboradores/partials/_calendario_grade.html:158`, `app/templates/ponto/partials/_veredito_dia.html:9-13` | Exibem o motivo produzido pelo Resolver. |
| `app/chamados/services/explicador.py:121-146` | Reconhece `ESTADOS_DE_RECUSA`. Novo valor exige tratamento explícito para o resumo. |
| `app/chamados/services/desenlace.py:63-81` | Interpreta `gravou=False`. Atualmente atribui a recusa da porta aos itens diferentes de `validada_sem_gravar`. |
| `app/chamados/services/materializacao.py:313-384` | Contador U163 trata carimbadas separadamente. Estado novo em não carimbada entraria em `outras`. |
| `app/chamados/management/commands/bug_par_103.py:81-92` | Consome o contador anterior. |
| `app/chamados/services/materializacao.py:830-838`, `app/chamados/services/validacao.py:790` | Leitura exclusiva do estado `espera_declarado_x_gravado`. |
| `app/chamados/services/materializacao.py:841-853` | A escrita consulta o derivador diretamente, inclusive no reparo de pergunta carimbada. |

Há também a mensagem devolvida pelo POST de validação. Sem erros próprios, reuso ou par, termina afirmando que o ponto foi gravado. É uma saída da mesma classe que precisa consultar a testemunha corrigida. `app/chamados/services/validacao.py:881-913`

### API e app

- `chamados_v2` monta os cartões, mas serializa pergunta, motivo, dia, resposta e instante da resposta. `app/api/views.py:1004-1011,1118-1144`
- `api_disputa_perguntas` serializa `p.estado` e a exigência da tarefa. `app/api/views.py:2442-2498`
- O PWA Meu Atendimento calcula os dados do cartão, mas a apresentação da resposta usa campos próprios. `app/chamados/views.py:601-604`, `app/templates/chamados/partials/_card_atendimento.html:97-108,396-397`
- Consumidores em código nativo Android/iOS [nao verificado].
- O literal `aplicada` também existe para operações independentes da pergunta de disputa. `app/core/intake_conversa.py:18`, `app/core/views_ia.py:892`, `app/ponto/management/commands/rederivar_minutos_h06_comp11.py:191,263,275`

### Testes consumidores [nao verificado]

Arquivos sob `app/chamados/tests/`, salvo indicação:

| Teste | O que consome | [nao verificado]
|---|---|
| `test_estado_aplicacao.py:50-79` | Estados da testemunha, incluindo carimbo sem batida. |
| `test_bug_par_projetado.py:167-1417` | Aplicabilidade, paridade, reuso, recusa, indisponibilidade e resultado do plantio. |
| `test_bug_par_volta.py:60-575` | Estados da porta e da testemunha relativos a par e competência. |
| `test_badge_via_paridade.py:12-32` | Estado de recusa de paridade. |
| `test_bug_par_sem_banco.py:26-32`, `test_bug_par_c2_sem_banco.py:51` | Dublês e adaptadores da testemunha. |
| `test_fio_k6_sem_banco.py:21-46` | Guarda de competência compartilhada. |
| `test_e4c_f5_voltaC_sitios.py:117-123` | Aplicação de pergunta encerrada por identidade. |
| `test_e4c_f5_volta1_leem_o_ato.py:145`, `test_e4c_f5_volta2_juizes.py:179` | Substituições da testemunha para testar leitores do ato. |
| `test_e4c_f5_82c3c_cartao_misto.py:338-357` | Consulta pela disputa da própria pergunta. |
| `test_contract_leitores_vitalidade.py:117` | Registro estrutural do leitor. |
| `test_botao_do_dia_c17.py:29` | Dublê da disponibilidade do formulário. |
| `bug_par_mutantes.py:94-96` | Mutação do encaminhamento da testemunha. |
| `app/folha/tests/test_os6_botao_do_dia_c2.py:100-117,301-315` | Contrato do formulário e da testemunha. |
| `app/ponto/tests/test_resolver_f1a.py:270-507` | Estados oferecidos pelo Resolver. |
| `app/ponto/tests/test_resolver_f1a_grade.py:286` | Dublê do estado de aplicação. |

Censo textual dos chamadores diretos fechado na árvore consultada. O impacto individual de todos os cenários dos testes e de consumidores dinâmicos permanece [nao verificado]. [nao verificado]

## 5. Lei aplicável

**Para a honestidade da testemunha**, há lei suficiente.

| Lei | O que decide | Limite |
|---|---|---|
| L-001 | Cura na origem. | Não dá nome ao estado de aplicação. `app/docs/LEIS.md:59` |
| L-002 | Testemunha lê a mesma autoridade. | Não define o vocabulário de falso e desconhecido. `app/docs/LEIS.md:60` |
| L-025 | Retratadas ficam fora da apuração. | Trata o universo de batidas. `app/docs/LEIS.md:76` |
| L-061 | Autoridade da lâmpada. | Trata a satisfação do marco. `app/docs/LEIS.md:97` |
| L-085 e L-087 | Dia do turno e instante da batida. | Tratam identidade temporal do fato. `app/docs/LEIS.md:119,121` |
| L-088 | Furo em aberto. | Trata o dia e a pergunta viva. `app/docs/LEIS.md:122` |
| L-102 e L-103 | Dia sem turno pareado e seu tratamento no fechamento. | A unidade é o dia, inclusive a regra específica de zero. `app/docs/LEIS.md:130-131` |
| L-120 | Pílula coerente com a célula. | Não define o estado da aplicação de uma resposta. `app/docs/LEIS.md:143` |
| L-130 | Respondida exige instante e texto. | Responder é independente de provar a batida. `app/docs/LEIS.md:153` |
| UI L2, L3 e L7 | Fonte única, fato mais adiantado e texto compartilhado. | Não fixam os nomes específicos desta conclusão. `app/docs/LEIS-UI.md:23-37,77-85` |

Existe precedente direto no código para a distinção entre os dois resultados. A lavra declara `indeterminado` quando o juiz estoura. A tarefa exibe `veredito_sem_lavra_vigente` ou `validada_sem_efeito` conforme o que realmente conhece. `app/chamados/veredito_lavrado.py:263-290`, `app/chamados/services/tarefa_do_dia.py:180-191`

**Resposta à pergunta de lei:**

- **(a) Prova negativa.** A tela deve preservar o fato de que houve uma decisão e informar a ausência comprovada do registro pertinente. É a aplicação de L-002 e do corte que distingue saída da fila de resolução do fato. `app/docs/LEIS.md:60`, `app/docs/CORTES.md:459`
- **(b) Prova indeterminada.** Deve informar que o registro não pôde ser confirmado. O precedente da lavra preserva expressamente essa distinção. `app/chamados/veredito_lavrado.py:263-282`

Não encontrei corte que fixe literalmente os dois novos rótulos dessa testemunha. A lacuna a decidir é o vocabulário e sua apresentação, especialmente quando uma via administrativa encerra legitimamente a pergunta sem exigir batida. [nao verificado]

## 6. Custo

**Sim, a tela chama a testemunha por pergunta.** Inclusive no caminho compartilhado com o atendimento do colaborador. `app/chamados/services/fio.py:559-599`

| Leitura adicionada | Custo observado no código |
|---|---|
| `fato_do_marco_no_espelho` | Zero consultas adicionais quando `celula` já está carregada. `app/chamados/services/fio.py:284-351`, `app/chamados/juizes.py:1004-1072` |
| `_decisao_materializacao_de_fato` avulsa | Até três leituras diretas no caminho do slot, relativas a vínculo, janela e trilha, além do custo variável do derivador. `app/chamados/juizes.py:806-838,883-888` |
| `_batidas_na_janela_do_plantio` | Uma consulta bruta e outra apurável quando existe marca bruta. `app/chamados/services/materializacao.py:1052-1062` |
| `_fatos_das_perguntas` | Uma consulta de batidas apuráveis vinculadas para o lote. `app/chamados/services/tarefa_do_dia.py:489-495` |

A carga apropriada para reaproveitar a prova de materialização é **`carga_da_vida(tarefa, perguntas)`**. Já reúne trilhas, slots, batidas vinculadas, testemunhas de janela, grades e turnos. Inclui os vínculos fora da janela civil do lote. `app/chamados/services/carga_pergunta_viva.py:67-139,164-174`

A carga de efeitos da tarefa também serve para identificar plantio vinculado. Sozinha, não abrange a pergunta satisfeita por batida de chão. `app/chamados/services/tarefa_do_dia.py:489-502`

O número final de consultas da tela depois da cura permanece [nao verificado]. Exige medir o render real.

## 7. Desenho mínimo da cura

**Proposta de aviso, sem construção nesta leitura.**

1. Em `materializacao.py`, retirar a suficiência do carimbo para afirmar `aplicada`. Ler a testemunha da materialização e preservar os estados próprios de recusa e desligamento. `app/chamados/services/materializacao.py:958-975`
2. Aproveitar os ramos probatórios de `_decisao_materializacao_de_fato`, inclusive vínculo no dia do turno ou na cauda D+1. Quando a via dispensa a prova física, expor essa condição e a resposta do juiz do marco. Qualquer complemento da prova estrita pertence à autoridade existente. `app/chamados/juizes.py:256-282,751-888,1004-1072`
3. Alimentar as cascas com a mesma resposta em `fio.py`, `explicador.py`, `desenlace.py`, `modal_fio.html` e `_pergunta_card.html`. A mensagem de validação em `validacao.py` deve refletir o mesmo resultado. `app/chamados/services/fio.py:599`, `app/chamados/services/explicador.py:121-147`, `app/chamados/services/desenlace.py:63-81`, `app/templates/chamados/partials/modal_fio.html:237-284`, `app/templates/chamados/partials/_pergunta_card.html:26-54`, `app/chamados/services/validacao

[truncado em 20000 de 27334 caracteres]

## 19/12 17:32 · sessao 1e9e243cf29b · - · - · origem=Ronald (tmux)

**Consumidores, telas e custo — achado.**

- A função hoje devolve `aplicada` sem detalhe, mas o modal não possui ramo que renderize esse estado. Mostra **Validada** pelo ato, ou pendência administrativa e motivo de recusa. Um estado novo ficaria invisível. `app/chamados/services/materializacao.py:974`, `app/templates/chamados/partials/modal_fio.html:224-284`.
- A mesma tela já diz que a batida falta, quando uma proposta de declaração por texto encontra o marco faltante e sua porta recusa pelo carimbo. A verdade aparece também no PWA mediante a projeção O318. Esses caminhos têm alcance próprio. `app/templates/chamados/partials/modal_fio.html:131-149`, `app/templates/chamados/partials/_card_atendimento.html:219-227,300-302`, `app/chamados/services/declaracao_texto.py:280-287,456-508,626-632`.
- O desenlace tem uma mentira adicional possível, **Tudo validado e gravado**. O explicador só marca `gravou=False` para estados de recusa conhecidos ou quando reprova a materialização. O desenlace interpreta todo `gravou=False` cujo estado difere de `validada_sem_gravar` como recusa da porta. A gaveta do modal omite itens cujo estado é `resolvida`. `app/chamados/services/explicador.py:121-146`, `app/chamados/services/desenlace.py:63-83`, `app/templates/chamados/partials/modal_fio.html:118-121,477-489`.

**Censo de consumidores**

| Local | Consumo / efeito de estado novo |
|---|---|
| `app/chamados/models.py:5590` | Reexportação. |
| `app/chamados/services/fio.py:362-387` | Repassa dicionário. Guarda de Validar usa lista de estados impeditivos. Estado desconhecido não impede por si. |
| `app/chamados/services/fio.py:405-444` | Testemunha por pergunta selecionada, para saber se há formulário no fio. |
| `app/chamados/services/tarefa_do_dia.py:1035-1057` | Consumidor indireto da disponibilidade do formulário. Determina destino `com_botao` ou `acao_indisponivel`. |
| `app/chamados/services/fio.py:599` | Calcula por pergunta listada, inclusive no caminho quente do colaborador. |
| `app/chamados/templatetags/chamados_tags.py:150-166,292-301` | Filtros encaminham para testemunha/guarda. |
| `app/templates/chamados/partials/_pergunta_card.html:26-54` | Mostra Validada e evidência física. Consulta aplicação apenas para não validada com ação permitida. Estado novo não ganha texto automaticamente. |
| `app/templates/chamados/detalhe_local.html:290`, `app/chamados/views.py:439` | Página e resposta HTMX usam o cartão anterior. |
| `app/colaboradores/services/calendario.py:106-135,165` | Resolver F1a permite validar apenas `aplicavel`/`ja_satisfeita`. Estado novo gera motivo pelo detalhe, sem oferecer validação. |
| `app/templates/colaboradores/partials/_calendario_grade.html:158`, `app/templates/ponto/partials/_veredito_dia.html:9-13` | Exibem motivo produzido pelo Resolver. |
| `app/chamados/services/explicador.py:121-141` | Reconhece somente `ESTADOS_DE_RECUSA` dentro do ramo materializada de fato. Novo estado não muda diagnóstico automaticamente. |
| `app/chamados/services/materializacao.py:313-384` | Contador U163 pula carimbadas, salvo tratamento paridade/K6. Novo estado em não carimbada cairia em `outras`. |
| `app/chamados/management/commands/bug_par_103.py:81-92` | Lê contador U163. |
| `app/chamados/services/materializacao.py:830-838`, `app/chamados/services/validacao.py:790` | Espera declarado × gravado lê somente estado exato de espera. |
| `app/chamados/services/materializacao.py:841-853` | Escrita consulta derivador sem confiar no carimbo. Preservar esse caminho. |

A API `chamados_v2` não serializa estado de aplicação. A API de perguntas serializa `p.estado`, que é outro contrato, e a exigência de tarefa. O PWA mostra resposta enviada por campo independente. `app/api/views.py:1004-1011,1118-1144,2442-2498`, `app/templates/chamados/partials/_card_atendimento.html:97-108,396-397`. Código dos aplicativos nativos [nao verificado].

**Custo**

A montagem chama por pergunta. A carga seleciona disputa, colaborador, célula, destino e decisões em lote. O explicador compartilha objetos e carrega batidas numa consulta por disputa, mas consulta o juiz de materialização sem fornecer-lhe essas batidas. `app/chamados/services/fio.py:284-351,559-599`, `app/chamados/services/explicador.py:151-177`.

- `fato_do_marco_no_espelho` aproveita a célula carregada e normalmente não acrescenta consulta. `app/chamados/juizes.py:1004-1067`.
- `_decisao_materializacao_de_fato` pode acrescentar até três leituras diretas no caminho de slot, além da derivação variável de tipo, grade e vínculo. Consulta vinculadas, janela e trilha. `app/chamados/juizes.py:806-833,884-900`.
- A carga existente `carga_da_vida(tarefa, perguntas)` lê testemunhas, trilhas, grades, vínculos e turnos em lote. Já serve C6 e calendário. `app/chamados/services/carga_pergunta_viva.py:67-169`, `app/chamados/services/tarefa_do_dia.py:677`, `app/colaboradores/services/calendario.py:210`.
- `_batidas_na_janela_do_plantio` faz uma consulta bruta e, se encontra marca, outra pela autoridade apurável. `app/chamados/services/materializacao.py:1052-1061`.
- `_fatos_das_perguntas` carrega efeitos das batidas apuráveis vinculadas numa consulta. Isso identifica origem vinculada e não garante satisfação pela batida de chão. `app/chamados/services/tarefa_do_dia.py:489-495`.

**Testes existentes** [nao verificado]

Mudariam as expectativas de `aplicada` sem batida em `app/chamados/tests/test_estado_aplicacao.py:72-77`, `app/chamados/tests/test_e4c_f5_voltaC_sitios.py:117-123` e `app/chamados/tests/test_bug_par_projetado.py:1192-1219`.

Preservar os positivos de par gravado em `app/chamados/tests/test_bug_par_projetado.py:1153-1173`, satisfação prévia por chão em `:1124-1138`, falha da testemunha em `:1176-1190` e recusa por paridade em `app/chamados/tests/test_badge_via_paridade.py:12-32`.

Demais consumidores de teste encontrados pela busca textual: [nao verificado]

- `app/chamados/tests/test_contract_leitores_vitalidade.py:117`
- `app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:338-357`
- `app/chamados/tests/test_e4c_f5_volta1_leem_o_ato.py:145`
- `app/chamados/tests/test_e4c_f5_volta2_juizes.py:179`
- `app/chamados/tests/test_bug_par_volta.py:60-575`
- `app/chamados/tests/test_bug_par_sem_banco.py:26-32`
- `app/chamados/tests/test_bug_par_c2_sem_banco.py:51`
- `app/chamados/tests/test_fio_k6_sem_banco.py:21-46`
- `app/chamados/tests/test_botao_do_dia_c17.py:29`
- `app/chamados/tests/bug_par_mutantes.py:94-96`
- `app/folha/tests/test_os6_botao_do_dia_c2.py:100-117,301-315`
- `app/ponto/tests/test_resolver_f1a.py:270-507`
- `app/ponto/tests/test_resolver_f1a_grade.py:286`

Impacto individual de todos os cenários restantes [nao verificado]. Fixtures históricas `rota_b_legacy` também contêm a seleção explícita de estados, mas não constituem produção corrente. `app/chamados/tests/fixtures/rota_b_legacy/_pergunta_card.html:43-49`, `modal_fio.html:230-276`.

Nenhum arquivo alterado.

## 19/12 17:32 · sessao aae5f5a21357 · - · - · origem=Ronald (tmux)

- **Entrada de obra:** a decisão da tarde de 13/12 já responde à questão (3), aviso na testemunha, 373 perguntas/88 colaboradores, aguardando `materializacao.py` e `validacao.py` (`app/docs/RELATO.md:5516`). Os 361/88 são o registro anterior das 08:29 (`app/docs/BACKLOG.md:2520`). Ainda constava viva em 17/12, aguardando DESLIGADO pelo arquivo compartilhado (`app/docs/RELATO.md:9312-9314`).
- **Medição:** `RELATO.md:5290,5297` identifica a sonda em `logs/FILA-LIVRE/sondas_1312d`, executada na sombra, em transação de leitura e com contagens. A função específica usada para os 361/88 permanece [nao verificado]. O censo antigo confirma o defeito, com total da frota explicitamente não verificado (`app/docs/RELATO-ARQUIVO.md:45538`).
- **Obras próximas:** `MATERIALIZACAO-HORA-FALTOU-APLICADA` registrada separadamente (`BACKLOG.md:2185`, `PROMPTS.md:2868`). `MESA-VALIDA-SEM-BATIDA` recebeu decisão de aviso sem obra em 19/12 (`BACKLOG.md:2177`). `REG-EXTERNA-CARIMBO-SEM-PLANTIO` foi encerrada pela régua dos três colaboradores/oito dias (`BACKLOG.md:2150`). O BUG-117-COMPLEMENTO foi absorvido pela vitalidade da pergunta cujo marco está aceso (`BACKLOG.md:1734,1880`). `CORTES.md:459` já distingue saída da fila de resolução do fato. [nao verificado]
- **Leis:** L-001, L-002, L-025, L-061, L-085 e L-087 asseguram origem, autoridade única, universo apurável, dia do turno e papel da batida (`LEIS.md:59-60,76,97,119,121`). L-120 veda pílula dissonante da célula (`LEIS.md:143`). As leis de UI L2/L3/L7 determinam fonte única e vocabulário coerente (`LEIS-UI.md:23-37,77-85`). Nenhuma das candidatas lidas define a palavra específica para conclusão carimbada com prova falsa ou indeterminada. L-088 rege furos, L-102/103 regem dia sem turno e fechamento, L-130 rege resposta humana (`LEIS.md:122,130-131,153`). `CORTES.md:540,654` respeitam a incerteza em outros domínios; `:694` define o rótulo do ato específico do supervisor. Falta decidir o vocabulário de aplicação para os dois resultados pela L-110 (`LEIS.md:138`).
- **Precedente no código:** `app/chamados/services/desenlace.py:63-81` já mostra conclusão sem gravar ponto conforme `gravou=False` do explicador. `explicador.py:125-132` só marca esse valor quando o estado integra `ESTADOS_DE_RECUSA`. `validacao.py:881-913` ainda pode culminar na frase de sucesso por carimbo e ausência de erro. 
- **Teste explicitamente afetado:** `app/chamados/tests/test_bug_par_projetado.py:1195-1221` cria carimbo legado sem lastro, e a linha 1213 exige `aplicada`. A cura deve alterar essa expectativa de leitura e preservar a recusa de plantar hora diferente da declarada. `app/chamados/tests/test_o199_aceite_de_folga_decide_o_dia.py:255-292` já protege a tela contra promessa de plantio em uma recusa sem vínculo. `app/chamados/tests/test_validar_diz_o_seu.py:51-103` protege a distinção entre erro da própria pergunta e erro da irmã.
- **Autoria e satisfação:** `RELATO-ARQUIVO.md:52563` registra a autoridade S128 de plantio pela batida vinculada à pergunta. O `BACKLOG.md:3334` veda fazer da FK um segundo juiz dentro do classificador de passivo. `CORTES.md:475` determina o dia correto da absolvição, e `BACKLOG.md:2624` registra a obra do marco noturno sob `fato_do_marco_no_espelho`.

Entreguei essas referências ao agente principal. Nenhum arquivo foi modificado.

## 19/12 17:31 · sessao d7d4cf562641 · - · - · origem=Ronald (tmux)

### Juízes e âmbito da prova

- **`fato_do_marco_no_espelho`** responde se a lâmpada do marco cobrado está acesa. Retorna `None` por falta de motivo, célula, ata ou marco identificável. Para intervalos, exige todas as pausas correspondentes. (`app/chamados/juizes.py:1004-1072`)
- **`_decisao_materializacao_de_fato`** é a autoridade do fechamento. Retorna `(veredito, ramo, testemunha)`. O booleano isolado pode aprovar por identidade, ausência, destino encerrado ou retratação auditada. Os ramos `slot`, `slot_vinculada` e `lampada_espelho` trazem testemunha de batida. (`app/chamados/juizes.py:738-892`)
- **`vigia_carimbo.classificar_pergunta`**, utilizado pelo passivo validado, lê esse juiz e o slot. Classifica `com_registro`, `sem_plantio_nenhum`, `plantio_fora_do_slot` e `slot_nao_derivavel`. A primeira classe inclui resoluções aprovadas sem batida. (`app/chamados/services/vigia_carimbo.py:65-79`, `app/chamados/services/passivo_validado.py:11-14,45,359,499`)
- **`_batidas_na_janela_do_plantio`** é a leitura existente que prova a batida apurável no slot. Reutiliza `_batida_existente_na_janela` e `batidas_apuraveis`. (`app/chamados/services/materializacao.py:1052-1062`)
- **`procedencia`** descreve origem, autor e carimbo das batidas já fornecidas. Exclui a origem `app`, portanto seu resultado vazio tampouco prova ausência de batida. (`app/ponto/services/procedencia_batida.py:34-89`)

A decisão detalhada de materialização identifica o ramo probatório. Para uma via que absolve sem consultar batida, a presença de marca continua indeterminada. A cura pode reaproveitar os termos da prova desse próprio juiz, juntamente com o universo apurável, preservando a decisão de fechamento. (`app/chamados/juizes.py:763-888`; `app/ponto/turnos.py:2992-3025`)

### Vias e rótulos

As vias sem testemunha derivada da resposta estão enumeradas em `app/chamados/models.py:4692-4729`. Seus nomes de apresentação estão em `app/chamados/models.py:3134-3153`.

- Identidade ou encerramento administrativo: `admin_decidiu`, `duplicata`, `motivo_retratado`, `competencia_trancada`, `desligamento`.
- Resolução por testemunha distinta da declaração: `completude_turno`, `fantasma`, `sem_turno_aberto`, `juiz_aprovou`, `adesao`, `cadastro_folga`, `celula_absolveu`, `ausencia_dia`.
- Sem lastro reconhecido: `chamado_encerrado`, `legado_sem_lastro`.
- Recusas: `paridade_recusada`, `fato_ocupado`. A testemunha já devolve estados próprios para ambas e para desligamento. (`app/chamados/services/materializacao.py:935-974`)

`declaracao` também pode carimbar sem plantio, quando a irmã respondida é absorvida por ausência ou quando há reuso de uma batida já apurável. (`app/chamados/services/materializacao.py:1195-1222,1565-1581`)

### Desenho e testes [nao verificado]

O juiz atual contempla a marca vinculada no dia declarado **e na cauda D+1**, pela tolerância de vinte minutos. A prova por janela simples perderia uma dessas marcas. (`app/chamados/juizes.py:256-282`)

- Carimbo sem nenhuma prova — `test_aplicada_e_fora_de_escopo` atualmente prepara precisamente esse cenário e espera `aplicada`. (`app/chamados/tests/test_estado_aplicacao.py:72-79`)
- Batida de chão reaproveitada — preservar `ja_satisfeita`, com batida sem vínculo direto. (`app/chamados/tests/test_estado_aplicacao.py:50-55`)
- Batida retratada — já existe cura para impedir que a retratada prove materialização. (`app/chamados/juizes.py:874-887`)
- Overnight — R8 e R9 comprovam D/D+1, excluem D+2 e retratadas. (`app/chamados/tests/test_dia_do_fato_f7.py:190-235`)

A carga existente em lote é `carga_da_vida`, que consulta testemunhas de todas as perguntas juntas e inclui as vinculadas fora do período. (`app/chamados/services/carga_pergunta_viva.py:67-139,164-174`)

### Registros anteriores

O segundo censo de 13/12 registrou 373 perguntas de 88 colaboradores e concluiu que cabia aviso na testemunha. (`app/docs/RELATO.md:5516`) Em 17/12 a obra aguardava DESLIGADO por compartilhamento de `materializacao.py`. (`app/docs/RELATO.md:9314`)

A função utilizada para obter os 361/88 permanece [nao verificado]. Os logs citados não estão disponíveis no diretório deste checkout.

## 19/12 17:30 · sessao cc63da246822 · REABRIR-QUESTIONARIO-DESTRUTIVO · construtor · origem=Code

RESUMO: verde 0 | proximo: Code conferir RED-CERTO, mutantes e suite | onde: app/chamados/tests/test_reabrir_cobra_so_a_pendente.py:129

Construção concluída. Sintaxe conferida com `python3 -m py_compile` nos nove arquivos Python alterados. Suite e resultados dos REDs [nao verificado]. [nao verificado]

[Diff completo — 11 arquivos](</tmp/tmp.nL2rwT4net/reabrir-questionario-destrutivo.diff:1>). O `git diff --check` e a conferência de aplicabilidade dos quatro mutantes passaram.

## Entrega D1–D10

| Decisão | Implementação |
|---|---|
| D1 | Composição das duas autoridades em `app/chamados/services/acoes_disputa.py:105`. |
| D2 | Retirada zero com pendente viva, relida sob a trava em `app/chamados/services/acoes_disputa.py:114` e `:135`. |
| D3 | Anúncio pela mesma composição, com cache por disputa em `app/chamados/templatetags/chamados_tags.py:251`. |
| D4 | Conferência do anúncio, retirada, cobrança e aviso quando o escritor retorna zero em `app/chamados/views.py:1474`. |
| D5 | Autor e motivo enviados ao escritor da foto em `app/chamados/views.py:1478`. |
| D6 | Contagem da recobrança em `app/chamados/services/disputa_emissao.py:2009`. |
| D7 | Texto de cobrança e confirmação condicionada à retirada em `app/templates/chamados/detalhe_local.html:324` e `app/templates/chamados/partials/modal_fio.html:405`. |
| D8 | Reutilização das portas existentes em `app/chamados/views.py:1478` e `:1486`, com a trava existente em `app/chamados/services/acoes_disputa.py:135`. |
| D9 | Oito casos HTTP, com relógio congelado e push dublado, em `app/chamados/tests/test_reabrir_cobra_so_a_pendente.py:129`. |
| D10 | Ajustes dos testes e censo abaixo. | [nao verificado]

O anúncio reutiliza a lista de pendentes durante o render, permitindo uma consulta da composição por disputa. `app/chamados/templatetags/chamados_tags.py:267`.

## D10 — Censo dos testes existentes [nao verificado]

| Teste | Expectativa e tratamento | [nao verificado]
|---|---|
| `test_ui_resposta_diz_o_que_e.py:412` | Contradição corrigida. Disputa somente respondida anuncia 1. Disputa mista anuncia 0. Preservadas as verificações de confirmação. |
| `test_recobrar_questionario.py:123` | Disputa mista pelo serviço já esperava preservação da resposta e uma pendente. Docstring corrigida. |
| `test_saida_noturna_c45_sem_banco.py:450` | A primeira reabertura deixava uma pendente na fixture usada pela segunda porta. Separadas as duas execuções para preservar o teste de resposta corrigível em competência entregue. Adaptados também os módulos dublados em `:344`. | [nao verificado]
| `test_e4c_f5_voltaC3_reabrir.py:104` | Após reabrir, o novo render deve exibir cobrança. Atualizado o texto esperado e conferida uma chamada da composição por disputa. Âncora do mutante de contagem atualizada em `:28`. |
| `test_reabrir_pendente_pelo_juiz.py:71` | Uma pendente viva e uma morta devem anunciar cobrança de uma. Compatível. |
| `test_e4d_contrato_rota_b_reabrir.py:205` | Queda da contagem de 1 para 0 entre GET e POST exige recusa. Compatível. |
| `test_saida_noturna_c56_ancora.py:149` | Respostas da âncora e da irmã, com retirada somente da irmã corrigível. Compatível. |

Compatibilidade avaliada por leitura. Execução [nao verificado].

## RED-CERTO

Todos os testes abaixo pertencem a `app/chamados/tests/test_reabrir_cobra_so_a_pendente.py`. Estas são falhas esperadas pela leitura do código, cuja certificação fica com o Code.

| Linha | Falha esperada na base | Mutante |
|---|---|---|
| 129 | Anúncio zero recusado em disputa mista. | M1 |
| 143 | Anúncio antigo permite retirada. | M1 |
| 157 | Foto sem autor e motivo. | Remover os argumentos `por` e `motivo` da chamada em `views.py:1478`. |
| 161 | Foto sem autoria. | M2 impede a retirada ao contar a morta. |
| 167 | Trilha e log contam duas pendentes. | M3 |
| 179 | Sucesso falso após escritor retornar zero. | M4 |
| 191 | Formulários anunciam uma retirada. | M1 |
| 210 | Primeira cobrança recusada. | M1 |

## Mutantes

Os quatro patches foram conferidos individualmente com `git apply --check --recount --unidiff-zero`. Resultados dos testes contra os mutantes [nao verificado]. [nao verificado]

**M1 — A retirada ignora a pendente viva.** Deve falhar `test_RED_mista_anuncio_zero_preserva_resposta_validacao_e_decisoes`, linha 129.

```diff
diff --git a/app/chamados/services/acoes_disputa.py b/app/chamados/services/acoes_disputa.py
--- a/app/chamados/services/acoes_disputa.py
+++ b/app/chamados/services/acoes_disputa.py
@@ -124,2 +123,0 @@
-    if pendentes:
-        return PerguntaDisputa.objects.none()
```

**M2 — A pendente é contada sem consultar sua vitalidade.** Deve falhar `test_RED_pendente_morta_nao_impede_retirar_resposta`, linha 161.

```diff
diff --git a/app/chamados/services/acoes_disputa.py b/app/chamados/services/acoes_disputa.py
--- a/app/chamados/services/acoes_disputa.py
+++ b/app/chamados/services/acoes_disputa.py
@@ -111 +111 @@
-    return [p for p in sem_resp if pergunta_viva(p)]
+    return list(sem_resp)
```

**M3 — A recobrança volta a contar toda pergunta sem resposta.** Deve falhar `test_RED_viva_e_morta_mensagem_trilha_e_log_contam_uma`, linha 167.

```diff
diff --git a/app/chamados/services/disputa_emissao.py b/app/chamados/services/disputa_emissao.py
--- a/app/chamados/services/disputa_emissao.py
+++ b/app/chamados/services/disputa_emissao.py
@@ -2007 +2007 @@
-    from chamados.services.acoes_disputa import pendentes_a_cobrar
+    from chamados.models import PerguntaDisputa
@@ -2009 +2009,2 @@
-    pendentes = len(pendentes_a_cobrar(disputa))
+    from chamados.juizes import q_nao_respondida
+    pendentes = PerguntaDisputa.objects.filter(q_nao_respondida(), disputa=disputa).count()
```

**M4 — A porta registra reabertura mesmo quando o escritor retorna zero.** Deve falhar `test_RED_dono_desligado_escritor_zero_recusa_sem_reabertura_falsa`, linha 179.

```diff
diff --git a/app/chamados/views.py b/app/chamados/views.py
--- a/app/chamados/views.py
+++ b/app/chamados/views.py
@@ -1479,3 +1478,0 @@
-            if not quantas:
-                return _responder('aviso', 'Nenhuma resposta voltou para correcao. '
-                                  'Confira a situacao do colaborador e recarregue a pagina.')
```

LEI-AKITA: origem=app/chamados/services/acoes_disputa.py::corrigiveis_sob_a_trava, testemunha=chamados/juizes.py::pergunta_viva e perguntas_corrigiveis, RED=app/chamados/tests/test_reabrir_cobra_so_a_pendente.py, quem-mais-le=censo D10 e consumidores D1–D7, juizes novos=0, padrao=juiz unico

## 19/12 17:28 · sessao a614f9e976f1 · FILA-LIVRE · leitura · origem=Code

RESUMO: achado | proximo: abrir a cura de origem da O50 e a validacao da P14 | onde: app/docs/BACKLOG.md:1513

## Sete candidatas a obra

### 1. L1513 — O50-CELULA-APOS-DESLIGAMENTO

- **Defeito atual.** O desligamento deixa ativos os vínculos com início posterior à demissão. O gerador continua podendo criar células de trabalho por esses vínculos. `app/colaboradores/services/vinculo.py:883`, `app/ponto/portas/celula.py:1455`.
- **Impacto.** 108 colaboradores e 2.546 células medidos em produção em 11/11. Remedição de 17/12 na sombra encontrou 2.580 dias. Número atualizado de pessoas [nao verificado]. `app/docs/BACKLOG.md:1513`, `app/docs/RELATO.md:9863`.
- **Cura na origem.** Corrigir a porta de desligamento e a regeneração futura.
- **Precedente e lei.** A DESLIGADO já pousou sua primeira fatia. A lei da origem está respondida. O passivo exige `!` próprio. `app/docs/RELATO.md:11155`, `:9863`, `app/docs/BACKLOG.md:1513`.
- **Arquivos.** `app/colaboradores/services/desligamento.py`, `vinculo.py`, `app/ponto/portas/celula.py`, `app/ponto/services/cadastro_futuro.py`.

### 2. L1142 — P14-CONFIRMAR-IMPLAUSIVEL-SEM-MOTIVO

- **Defeito atual.** A validação aceita uma resposta implausível mediante confirmação booleana, sem exigir motivo escrito. `app/chamados/services/validacao.py:795`, `:809`.
- **Impacto.** [nao verificado]. Contar colaboradores distintos com perguntas respondidas, pendentes de validação e consideradas implausíveis pelo juiz existente. A trilha atual impede reconstruir as confirmações históricas. `app/docs/RELATO.md:11707`.
- **Cura na origem.** Sim. Exigir motivo quando o admin confirma a resposta implausível e gravá-lo na trilha.
- **Precedente e lei.** L-007, aval de 30/10 e decisão de 18/12 respondem. A O317, que impedia a abertura, encerrou. `app/docs/LEIS.md:65`, `app/docs/PROMPTS.md:1692`, `app/docs/RELATO.md:11572`, `:11683`.
- **Arquivos.** `app/chamados/services/validacao.py`, `acoes_disputa.py`, `declaracao_texto.py`, `app/ponto/services/veredito_celula.py` e os formulários de confirmação.

### 3. L1204 — O121-A1-VINCULO-CORRIGE-O-PASSADO

- **Defeito atual.** A porta ainda recusa início anterior ao piso de apuração. A regeneração mantém a guarda por competência exportada. `app/colaboradores/services/vinculo.py:83`, `:99`, `app/ponto/portas/celula.py:248`.
- **Impacto.** Um colaborador, 31 dias barrados no caso histórico já corrigido. Total atual [nao verificado]. Contar colaboradores pela trilha `NAO regenerados: competencia LAVRADA` e conferir células ainda divergentes. `app/docs/BACKLOG.md:1408`, `app/docs/PROMPTS.md:1674`.
- **Cura na origem.** Corrigir as guardas da porta de vínculo e regeneração.
- **Precedente e lei.** As cláusulas 1 e 3 da L-113 foram curadas. Falta a cláusula 2. O VETO A pousou e a O65 fechou. A guarda financeira da competência 09 continua aplicável. `app/docs/LEIS.md:160`, `:161`, `:209`, `app/docs/BACKLOG.md:1184`, `:1547`.
- **Arquivos.** `app/colaboradores/services/vinculo.py`, `app/colaboradores/views_fase.py`, `app/ponto/portas/celula.py`, `app/folha/export.py`.

### 4. L1159 — FOLGA-TRABALHADA-RESOLVE

- **Defeito atual.** O juiz de oferta do botão exclui `folga_trabalhada` e o serviço recusa o veredito de trabalho em dia de folga. `app/colaboradores/services/calendario.py:93`, `:104`, `app/ponto/services/veredito_celula.py:400`.
- **Impacto.** Um caso nominal, col502, 10/10. Total [nao verificado]. Contar colaboradores com folga trabalhada, batidas vivas em quantidade par e tipos divergentes da ordem E/S. `app/docs/BACKLOG.md:1159`.
- **Cura na origem.** Ação humana na porta existente, usando `flip_tipo`, com recusa explicada para quantidade ímpar.
- **Precedente e lei.** RESOLVER-PASSA-NA-FRENTE já pousou. O aval de 30/10 define expressamente o tratamento da folga. `app/docs/BACKLOG.md:2183`, `app/docs/PROMPTS.md:1666`.
- **Arquivos.** `app/colaboradores/services/calendario.py`, `app/ponto/services/veredito_celula.py`, `app/ponto/services/flip_batida.py` e template do veredito.

### 5. L1128 — GRADE-FOLGA-GERADOR

- **Defeito atual.** O gerador consulta folgas do próprio vínculo. Uma folga manual ligada ao vínculo anterior pode desaparecer da célula gerada pelo novo. `app/escala/models.py:1431`, `:1436`, `app/ponto/portas/celula.py:1465`.
- **Impacto.** [nao verificado]. Cruzar folgas manuais de vínculos anteriores com células de outra geradora marcadas como trabalho, contando colaboradores distintos.
- **Cura na origem.** Fazer o gerador perguntar ao juiz existente da folga lançada.
- **Precedente e lei.** GRADE-FOLGA-JUIZ já curou a classe no leitor. A regra da folga pessoal está respondida. A origem futura pode ser corrigida, o passivo exige `!`. `app/docs/BACKLOG.md:986`, `:1128`, `app/docs/CORTES.md:567`.
- **Arquivos.** `app/escala/models.py`, `app/ponto/precedencia.py` e a alimentação do gerador.

### 6. L1174 — VETO-ATO-HUMANO-MOSTRA-E-TRILHA

- **Defeito atual.** A reabertura humana pula a consulta ao veto. A porta registra a recusa automática, mas não registra o veto ultrapassado pelo administrador. `app/chamados/models.py:1442`, `:1492`.
- **Impacto.** [nao verificado]. Contar colaboradores distintos nos achados do vigia de chamados vivos em dias vetados, cruzados com os atos humanos da auditoria. `app/ponto/services/furos_vetados.py:88`.
- **Cura na origem.** Sim. Aviso e trilha com motivo na reabertura.
- **Precedente e lei.** VETO A já pousou. A lei exige expressamente mostrar o veto e registrar o motivo do ato humano. `app/docs/BACKLOG.md:1184`, `app/docs/PROMPTS.md:1659`.
- **Arquivos.** `app/chamados/models.py`, `services/trilha_reabertura.py`, `views_arquivar.py`, `views.py` e formulários de reabertura.

### 7. L746 — HJ-091-REJEITADA-SOBREVIVE-A-JANELA

- **Defeito atual.** A troca da janela apaga inclusive ausências rejeitadas. Se o dia voltar à janela, pode nascer novamente aprovado. `app/ferias/services.py:733`, `app/ponto/services/ausencia.py:1681`, `:1610`.
- **Impacto.** 18 colaboradores candidatos, zero sequências efetivamente provadas. `app/docs/BACKLOG.md:746`.
- **Cura na origem.** Avisar o DP antes da edição que elimina uma rejeição.
- **Precedente e lei.** HJ-091-LISTA já pousou. O aviso foi decidido em 13/12. Preservar automaticamente a rejeição ainda exige resposta de lei. `app/docs/BACKLOG.md:764`, `:746`.
- **Arquivos.** `app/ferias/services.py`, `app/ferias/views.py`.

## Contagem do anexo

Classificação exclusiva das linhas fornecidas de `app/docs/BACKLOG.md:742` a `:1513`.

| Grupo | Linhas |
|---|---:|
| Instrumento, selo, pista, cron, hook e registro técnico | 133 |
| Pousada, absorvida, fechada ou destinada a lista | 51 |
| Espera de lei, corte ou `!` | 28 |
| Dependência de obra aberta ou já em execução | 56 |
| Medida restante ou dano ainda indeterminado | 19 |
| Espera do app | 1 |
| Residual sem defeito de produto independente suficientemente confirmado | 24 |
| **Candidatas acima** | **7** |
| **Total** | **319** |

**Limite da leitura.** Os descartes foram classificados pelos registros do BACKLOG. A verificação integral dos fluxos de produção das 24 linhas residuais permanece [nao verificado]. As medidas de produção são as registradas no material fornecido e na documentação da cópia. Nenhum arquivo foi alterado.

## 19/12 17:28 · sessao bf20beaaf59a · FILA-LIVRE · leitura · origem=Code

RESUMO: achado | proximo: RED do ROTULO-APICADA-SEM-BATIDA | onde: app/docs/BACKLOG.md:2520

Das **321 linhas do anexo**, selecionei oito candidatas, priorizando alcance medido, consequência para o usuário e possibilidade de cura na origem.

## Candidatas a obra

### 1. Linha 2520 — ROTULO-APLICADA-SEM-BATIDA [nao verificado]

- **Defeito:** `materializada_em` basta para o leitor declarar a pergunta aplicada, mesmo sem prova apurável da batida (`app/chamados/services/materializacao.py:958-974`).
- **Alcance:** **88 colaboradores, 361 perguntas** (`app/docs/BACKLOG.md:2520`).
- **Saída simples:** sim. Aviso na origem do rótulo, consultando o juiz da prova.
- **Mesma classe:** a linha 2185 descreve essa classe. A fatia da DESLIGADO que bloqueava o arquivo pousou em 18/12 (`app/docs/RELATO.md:11155`).
- **Lei:** o juiz existente distingue prova positiva, negativa e indeterminada (`app/chamados/juizes.py:1004-1029`).
- **Arquivos da cura:** `app/chamados/services/materializacao.py`, `app/chamados/services/fio.py` e `app/chamados/services/explicador.py`.

### 2. Linha 2527 — PORTA-EXPORT-FOTO-NAO-INVALIDA

- **Defeito:** o carimbo verde da manhã continua liberando a exportação após mudanças nos dados durante o mesmo dia (`app/folha/porta_export.py:1381-1406,1448-1462`).
- **Alcance:** **8 de 609 colaboradores**, 185 dias tocados depois da foto na competência 12. Divergência financeira [nao verificado] (`app/docs/BACKLOG.md:2527`).
- **Saída simples:** exige invalidação da prova quando seus insumos mudam.
- **Mesma classe:** PORTA-DO-EXPORT-SEM-BECO pousou em 18/12 (`app/docs/BACKLOG.md:2528`).
- **Lei:** a O1, item 4, exige recusa do TXT quando os leitores discordam (`app/folha/views.py:146-158`). Resta definir como invalidar a prova atomicamente.
- **Arquivos da cura:** `app/folha/porta_export.py` e os escritores dos insumos da conferência, cujo censo completo está [nao verificado].

### 3. Linha 2405 — UI-RESCISAO-UNIVERSO-FM

- **Defeito:** a aprovação selecionada grava fechamentos sem consultar o universo da competência, e a rescisão lê o último fechamento aprovado pelo mesmo caminho incompleto (`app/ponto/views.py:1293-1299,1385`; `app/ponto/services/fechamento.py:1633-1642`; `app/folha/services/rescisao.py:71-85`).
- **Alcance:** **8 de 475 fechamentos**. Pessoas distintas [nao verificado]. Contar `colaborador_id` distinto dos fechamentos aprovados fora do universo (`app/docs/BACKLOG.md:2405`).
- **Saída simples:** validação no escritor e filtro no leitor pelo juiz existente.
- **Mesma classe:** a autoridade do universo já existe (`app/ponto/services/fechamento.py:505-557`).
- **Lei:** resta confirmar o tratamento do estoque histórico já aprovado fora do universo [nao verificado].
- **Arquivos da cura:** `app/ponto/views.py`, `app/ponto/services/fechamento.py`, `app/folha/services/rescisao.py`.

### 4. Linha 2209 — [nome]-VIEW-EMPRESAS-VISIVEIS

- **Defeito:** a porta busca o colaborador por PK sem conferir seu escopo e permite editar a célula (`app/ponto/views.py:3625-3632,3645-3652`).
- **Alcance:** [nao verificado]. Cruzar os atos registrados da porta com os colaboradores visíveis ao autor.
- **Saída simples:** sim. Consultar o juiz de escopo antes da edição (`app/colaboradores/mixins.py:238-259`).
- **Mesma classe:** a gaveta irmã recebeu essa proteção (`app/colaboradores/views.py:3106-3112`). A porta do feriado consta como saldo remanescente da obra da linha 1953, podendo entrar como fatia dela (`app/docs/BACKLOG.md:1953`).
- **Lei:** existem autoridade de visibilidade e escopo (`app/colaboradores/queries.py:78-86`; `app/colaboradores/mixins.py:238-259`).
- **Arquivos da cura:** `app/ponto/views.py` e os leitores de escopo existentes.

### 5. Linha 1705 — [nome]-HE-NAO-POR-MINUTO

- **Defeito:** a Gestão de HE lê a decisão por colaborador e dia, descartando os minutos abrangidos pela decisão anterior (`app/ponto/services/gestao_he.py:92-108,302-310`; `app/ponto/models.py:1356-1358`).
- **Alcance:** um colaborador documentado. Frota [nao verificado]. Cruzar decisões vigentes do admin com minutos novos acima do limite (`app/docs/BACKLOG.md:1705`).
- **Saída simples:** sim, reavaliar a necessidade de decisão na origem da Gestão de HE.
- **Mesma classe:** a recusa do sistema já recebeu tratamento equivalente (`app/docs/RELATO.md:5672`).
- **Lei:** respondida. Minutos novos acima do limite voltam ao DP, com dinheiro igual (`app/docs/CORTES.md:480`).
- **Arquivos da cura:** `app/ponto/services/gestao_he.py` e seus leitores de tela.

### 6. Linha 2176 — MESA-BOTOES-CEGOS-SEM-TRATADOR

- **Defeito:** dois botões enviam ações que o tratador do POST desconhece, resultando em “Nada a fazer” (`app/templates/chamados/partials/modal_fio.html:188-204`; `app/chamados/services/fio.py:818,1019`).
- **Alcance:** um chamado documentado. Frota [nao verificado]. Contar colaboradores com perguntas não respondidas pelo predicado `pergunta_cega` (`app/docs/BACKLOG.md:2176`; `app/chamados/templatetags/chamados_extras.py:6-11`).
- **Saída simples:** sim, retirar os botões sem ação.
- **Mesma classe:** formulário oferecido sem porta efetiva também aparece na linha 2230 (`app/docs/BACKLOG.md:2230`).
- **Lei:** sem ação, sem botão (`app/docs/LEIS-UI.md:40-41`). Para restaurar a ação de apagar, falta conferir sua compatibilidade com a preservação dos fatos (`app/docs/BACKLOG.md:1256`).
- **Arquivos da cura:** `app/templates/chamados/partials/modal_fio.html`, `app/chamados/services/fio.py`.

### 7. Linha 2521 — LOGIN-PUBLICO-HERDA-SESSAO

- **Defeito:** os dois endpoints públicos de login herdam `SessionAuthentication`, possibilitando recusa CSRF quando há cookie de sessão (`app/api/views.py:208-210`; `app/api/views_core.py:192-194`; `app/config/settings/base.py:34-40`).
- **Alcance:** [nao verificado]. Contar usuários distintos com tentativas de login recusadas por CSRF, caso essas recusas estejam persistidas em auditoria. Registro dessas recusas no banco [nao verificado].
- **Saída simples:** sim, definir a autenticação dos endpoints públicos de acordo com sua finalidade.
- **Mesma classe:** correção equivalente [nao verificado]. O bug está registrado e permanece nas duas portas (`app/docs/BACKLOG.md:2521`).
- **Lei:** registro do defeito em `app/docs/PROMPTS.md:2399`. Corte específico de autenticação [nao verificado].
- **Arquivos da cura:** `app/api/views.py`, `app/api/views_core.py`.

### 8. Linha 1699 — RETRATO-PDF-HORA-DA-GERACAO

- **Defeito:** o leitor conhece a hora da lavra, mas o PDF omite esse instante e imprime a hora da geração do documento (`app/folha/views_retrato.py:194-205,243,431-439,477-483`; `app/relatorios/pdf_base.py:70-74,145-151`).
- **Alcance:** um colaborador documentado. Frota [nao verificado]. Comparar retratos com fechamentos alterados posteriormente à lavra (`app/docs/BACKLOG.md:1699`).
- **Saída simples:** sim, imprimir a hora da foto no PDF.
- **Mesma classe:** o frescor já é tratado na tela (`app/folha/views_retrato.py:205-212`).
- **Lei:** a testemunha lê a autoridade e informa o instante dela (`app/docs/BACKLOG.md:1698-1699`).
- **Arquivo da cura:** `app/folha/views_retrato.py`.

## Contagem dos demais

Os números abaixo são referências às linhas de `app/docs/BACKLOG.md`, sem repetição.

| Grupo descartado | Linhas |
|---|---:|
| Instrumento, selo, pista, cron, hook, medida, limpeza técnica, conduta ou registro de aval | 141 |
| Pousados, absorvidos ou mesma classe de candidata selecionada (`1712, 1730, 1735, 1872, 2093, 2120, 2127, 2185, 2231, 2250, 2563, 2585, 2623, 2664, 2682`) | 15 |
| Dependência, espera de corte, `!`, app nativo ou condição prévia obrigatória | 84 |
| Cadastro, evolução, lista do admin, aviso ou alcance zero (`app/docs/RELATO.md:1153-1155`, entre outros) | 26 |
| Código ou nexo do defeito ainda [nao verificado] | 42 |
| Candidatas confirmadas fora do limite de oito (`1854, 1966, 2198, 2293, 2488`) | 5 |
| **Selecionadas** | **8** |
| **Total do anexo** | **321** |

**Limite da leitura:** a classificação do BACKLOG abrangeu as 321 linhas. O trecho intermediário da linha 2624 ficou truncado. O código dos descartados não recebeu verificação individual exaustiva. O hash fornecido pelo usuário ficou [nao verificado] por ausência de metadados Git na cópia.

## 19/12 17:27 · sessao dd3d07ecf2b1 · - · - · origem=Ronald (tmux)

**3 candidatos confirmados em 136 linhas.**

- **1142 — P14-CONFIRMAR-IMPLAUSIVEL-SEM-MOTIVO.** Confirmação sem justificativa humana permanece possível (`app/chamados/services/validacao.py:705`, `:795`, `:809`, `:872`). Correção simples na origem, amparada pela L-007 e pelo aval de 30/10 (`app/docs/LEIS.md:65`, `app/docs/PROMPTS.md:1692`). Número afetado [não verificado]. A trilha impede reconstruir as confirmações históricas (`app/docs/RELATO.md:11707`). O317, antiga dependência, encerrou sua segunda fatia (`app/docs/RELATO.md:11683`).
- **1128 — GRADE-FOLGA-GERADOR.** O gerador consulta folgas exclusivamente do vínculo (`app/escala/models.py:1431`, `:1436`, `:1460`), gravando o resultado (`app/ponto/portas/celula.py:341`, `:1465`). O juiz existente estabelece que folga manual pertence à pessoa (`app/ponto/precedencia.py:226`, `:244`, `:255`; `app/docs/CORTES.md:567`). Cura na origem para futuras, passado exige `!` (`app/docs/BACKLOG.md:1128`). Impacto [não verificado].
- **1159 — FOLGA-TRABALHADA-RESOLVE.** O botão exclui `folga_trabalhada` e o serviço recusa o veredito em dia que não seja trabalho (`app/colaboradores/services/calendario.py:93`, `:96`; `app/ponto/services/veredito_celula.py:400`). O aval já determina a correção humana por `flip_tipo` (`app/docs/PROMPTS.md:1666`). Caso nominal col502 em `app/docs/BACKLOG.md:1159`, total [não verificado].

**Contagem consolidada do trecho 954–1160 do anexo**

- Instrumento, selo, cron, pista, registro técnico: 53.
- Medida, caso sem dano demonstrado ou ato futuro: 16.
- Pousado, absorvido ou já feito: 21.
- Espera de lei, aval ou `!`: 7.
- Dependência de obra aberta: 20.
- App: 1.
- Candidatos selecionados: 3.
- Residual sem confirmação individual: 15.

**Total: 136.** Os residuais são `BACKLOG.md:1001,1002,1004,1008,1039,1077,1080,1082,1085,1086,1096,1102,1132,1140,1144`. Não concluí a verificação integral de seus fluxos de produção.

## 19/12 17:26 · sessao ea42827f4179 · FILA-LIVRE · leitura · origem=Code

RESUMO: achado | proximo: exigir motivo na porta de encerramento administrativo | onde: app/chamados/models.py:505

## Oito candidatas, por prioridade

**1. BACKLOG:2738 — ADMIN-FECHA-SEM-MOTIVO**

- **Defeito:** `ChamadoColaborador.fechar` aceita resolução vazia. A transição grava o encerramento sem exigir motivo. A trilha registra estado e ator, mas omite o motivo. `app/chamados/models.py:327`, `:505`; `app/chamados/services/fecho_runtime.py:181`.
- **Impacto:** 18 dias encerrados sem motivo. Pessoas distintas [nao verificado]. Contar colaboradores dos chamados encerrados via admin sem resolução ou motivo na trilha. `app/docs/BACKLOG.md:2738`.
- **Cura:** validação obrigatória na origem, com campo de motivo na tela. A mesma classe já foi curada no encerramento administrativo de disputas. Lei respondida pela L-007. `app/chamados/models.py:2410`; `app/docs/LEIS.md:65`.
- **Arquivos da cura:** `app/chamados/models.py:505`, `app/chamados/services/fecho_runtime.py:181`, `app/chamados/services/acoes_chamado.py:294`.

**2. BACKLOG:3485 — A4-PUSH-E-BOTAO-DA-ESPERA** [nao verificado]

- **Defeito:** push comunica espera de validação do DP mesmo quando falta documento. O botão PDF do histórico no painel de ausência aponta para uma página HTML. `app/ponto/services/ausencia.py:986`; `app/templates/ponto/partials/painel_ausencia.html:258`; `app/ponto/views.py:2035`, `:3055`.
- **Impacto:** 12 pessoas, 25 chamados em 90 dias, um chamado em 30 dias. Uso do botão PDF [nao verificado]. `app/docs/BACKLOG.md:3485`.
- **Cura:** saída simples, usando a espera correspondente ao estado e identificando corretamente o formato oferecido. A obra-mãe pousou em 17/12. Lei de UI respondida em L4 e L9. `app/docs/BACKLOG.md:2159`; `app/docs/LEIS-UI.md:39`, `:95`.
- **Arquivos da cura:** `app/ponto/services/ausencia.py:986`, `app/templates/ponto/partials/painel_ausencia.html:258`, `app/ponto/views.py:2035`.

**3. BACKLOG:3460 — LASTRO-GUARDA-NO-CADASTRO**

- **Defeito:** o cadastro permite ativar tipo de ausência sem faixa de precedência. A prévia do chat também pode aprová-lo. O juiz posteriormente recusa o mesmo tipo. `app/ponto/services/ausencia.py:1987`; `app/ponto/services/checar_ausencia.py:23`; `app/ponto/precedencia.py:104`.
- **Impacto:** [nao verificado]. Cruzar tipos ativos ausentes do mapa de precedência com colaboradores que possuem ausências desses tipos. A população da LASTRO foi de 124 pessoas em novembro e 93 em dezembro, conforme `app/docs/BACKLOG.md:2846`.
- **Cura:** guarda simples no cadastro, reutilizando a validação existente. Lei respondida pela LASTRO-FAIXA-SEM-DEFAULT, pousada em 19/12. `app/docs/BACKLOG.md:2269`; `app/ponto/services/ausencia.py:75`.
- **Arquivos da cura:** `app/ponto/services/ausencia.py:1987`, `app/ponto/views_tipos_ausencia.py:79`, `app/ponto/services/checar_ausencia.py:23`.

**4. BACKLOG:3351 — DP-LOTE-ACHADOS-FILA**

- **Defeito:** regularizar retorno pode devolver ao estado pendente uma justificativa já decidida, quando esta permanece sem saída informada. A consulta ao turno aberto ocorre antes da transação. `app/ponto/services/regularizacao.py:51`, `:87`.
- **Impacto:** [nao verificado]. Contar colaboradores com justificativa decidida, entrada ainda órfã e saída informada nula. Conferir mudanças posteriores na trilha de regularização.
- **Cura:** validação sob trava na origem. A classe já foi curada na porta de justificativa do aplicativo. LOST-UPDATE-AUSENCIA e DP-LOTE-SEM-TRAVA pousaram. `app/ponto/services/justificativa.py:126`; `app/docs/BACKLOG.md:2510`, `:2688`.
- **Lei:** L-007 exige trilha. A regra específica para eventual reabertura da justificativa nessa operação permanece [nao verificado]. `app/docs/LEIS.md:65`.
- **Arquivos da cura:** `app/ponto/services/regularizacao.py:87`, `app/ponto/services/justificativa.py:126`.

**5. BACKLOG:2736 — BO-0611-05-TEM-GPS-LEITORES**

- **Defeito:** o juiz considera coordenada zero como ausência de GPS. A contagem de vínculo e a reavaliação de ocorrências continuam aceitando pares apenas por serem não nulos. `app/ponto/services/geofence.py:51`, `:145`, `:436`.
- **Impacto:** o censo registrou 35 leitores divergentes entre 41 sítios. Pessoas afetadas [nao verificado]. Contar colaboradores com batidas de coordenada zero e comparar as decisões desses leitores com o juiz. `app/docs/BACKLOG.md:2736`.
- **Cura:** corrigir os leitores para consultar o juiz antes de limitar as batidas examinadas. A obra-mãe já pousou. A autoridade está decidida. `app/docs/BACKLOG.md:2613`; `app/docs/CORTES.md:572`.
- **Arquivos da cura:** `app/ponto/services/geofence.py:51`, `app/chamados/views.py:727` e demais leitores divergentes do censo.

**6. BACKLOG:2734 — TRIAGEM-OFFLINE-FILA**

- **Defeito:** a PWA guarda a precisão do GPS no IndexedDB e omite o campo durante a sincronização. A API aceita esse campo e o juiz usa sua ausência para classificar posição exterior como GPS incerto. `app/static/pwa.js:107`, `:143`; `app/api/views.py:426`; `app/ponto/services/geofence.py:111`.
- **Impacto:** [nao verificado]. Contar colaboradores com batidas sincronizadas, coordenadas válidas e `gps_accuracy` nula. A existência da precisão no dispositivo antes do envio exigiria evidência adicional.
- **Cura:** saída simples, transmitir o campo de precisão já coletado. A triagem de câmera offline permanece em obra parada. Esta fatia é de transporte do GPS. O contrato do campo já existe na API. `app/docs/BACKLOG.md:2707`; `app/api/views.py:659`.
- **Arquivos da cura:** `app/static/pwa.js:143`, com validação do recebimento em `app/api/views.py:426`.

**7. BACKLOG:2731 — BO-ROTULO-FILA-DO-VERIF-C6**

- **Defeito:** o PDF do histórico imprime diretamente `status_local`, embora a tela disponha do catálogo de rótulos. O filtro também aceita estados ausentes do seletor. `app/relatorios/pdf_chamados.py:116`; `app/chamados/templatetags/chamados_tags.py:84`; `app/relatorios/views.py:800`.
- **Impacto:** [nao verificado]. Cruzar registros de emissão de PDF do histórico com os chamados e estados apresentados.
- **Cura:** reutilizar o catálogo e validar o filtro na origem. O terceiro vocabulário já pousou. Lei de UI respondida por L1 e L6. `app/docs/BACKLOG.md:2730`; `app/docs/LEIS-UI.md:23`, `:77`.
- **Arquivos da cura:** `app/relatorios/pdf_chamados.py:116`, `app/relatorios/views.py:800`, `app/chamados/services/verbos.py:170`.

**8. BACKLOG:2827 — F-346-FILA-OPUS**

- **Defeito:** a remarcação de férias conserva a confirmação anterior após alterar as datas, oculta o reenvio na tela e carece de trilha própria da remarcação. `app/ferias/services.py:729`; `app/templates/ferias/_secao_colab.html:118`; `app/ferias/views.py:741`.
- **Impacto:** [nao verificado]. Cruzar agendamentos confirmados com alterações posteriores de datas e mensagens de confirmação. 
- **Cura:** cabe aviso na origem e trilha da remarcação pela L-007. Invalidar a confirmação exige resposta específica de lei, pois o teste atual exige sua conservação. A F-346 já pousou. `app/docs/LEIS.md:65`; `app/ferias/test_remarcar_limpa_janela_f346.py:107`; `app/docs/BACKLOG.md:2118`.
- **Arquivos da cura:** `app/ferias/services.py:729`, `app/ferias/views.py:741`, `app/templates/ferias/_secao_colab.html:118`.

## Descartes

As referências numéricas abaixo correspondem às linhas de `app/docs/BACKLOG.md` presentes no anexo.

- **Inventário de leitores, portas e juízes, sem defeito individual demonstrado — 278.** `app/docs/BACKLOG.md:2990` a `:3316`.
- **Instrumentos, selos, crons, hooks, medidas, registros de aval e resíduos técnicos — 111.** Linhas 2726, 2733, 2747–2749, 2754, 2760–2765, 2768, 2770–2771, 2773–2774, 2779, 2785, 2787, 2790, 2792, 2821, 2824, 2831, 2836, 2843, 2863, 2866, 2869–2870, 2900, 2910, 2913, 2918–2919, 2945–2946, 2951, 2957, 2959–2960, 2963–2967, 2974, 2977–2979, 2982–2984, 2987, 3317–3320, 3322, 3324–3325, 3329, 3333, 3336, 3339, 3342, 3346, 3348, 3356, 3368, 3373, 3375, 3384, 3386–3390, 3395–3396, 3402–3403, 3405–3410, 3416, 3418, 3420, 3424–3425, 3428, 3436, 3441–3445, 3464, 3468, 3476–3482, 3484.
- **Pousados, absorvidos ou superados — 17.** Linhas 2739, 2793, 2850, 2855, 2896, 2898, 2909, 2962, 2975–2976, 3347, 3380–3381, 3398, 3432, 3471–3472.
- **Espera de corte, `!`, decisão, medida ou lista ao DP — 49.** Linhas 2724, 2728–2729, 2753, 2777, 2815, 2834, 2837, 2845–2846, 2849, 2853, 2856–2858, 2860–2861, 2864, 2867, 2897, 2899, 2916–2917, 2944, 2948–2950, 3332, 3337, 3341, 3353–3355, 3399, 3401, 3421, 3426–3427, 3430, 3434, 3438–3440, 3454, 3461–3463, 3469–3470.
- **Dependência ou fatia com obra proprietária — 31.** Linhas 2723, 2737, 2781, 2796, 2804, 2806–2807, 2829, 2905, 2912, 2915, 2921, 2923, 2925–2926, 2928, 2947, 2969–2970, 3327–3328, 3350, 3367, 3393, 3431, 3446–3447, 3449, 3455, 3487, 3489.
- **Espera do aplicativo nativo — 3.** Linhas 3453, 3456, 3458.
- **Menor prioridade, ocorrência não demonstrada ou complemento de fatia — 4.** Linhas 2732, 3374, 3451, 3486.

**Total do anexo — 501 linhas = 493 descartadas + 8 selecionadas.**

**Limite da leitura:** conferi os pontos de código citados nas candidatas e alguns descartes. A classificação das demais linhas utiliza o texto do anexo. Não conferi individualmente o código dos 278 sítios do inventário nem todos os resíduos agrupados. Seus efeitos atuais ficam [nao verificado]. Nenhum arquivo foi alterado.

## 19/12 17:26 · sessao 3d5bab8dfe96 · - · - · origem=Ronald (tmux)

**Candidatas do trecho (76 linhas)**

1. **1513 — O50-CELULA-APOS-DESLIGAMENTO.** A porta de desligamento chama `fechar_vinculos_ativos`, que deixa vigências futuras abertas. O gerador respeita a vigência declarada e continua podendo gerar trabalho após demissão. `app/colaboradores/services/desligamento.py:230-232`, `app/colaboradores/services/vinculo.py:650-669`, `:883-892`, `app/ponto/portas/celula.py:1423-1465`. Medidos 108 colaboradores, 2.546 células na produção em 11/11 (`BACKLOG.md:1513`), 2.580 dias na sombra em 17/12 (`RELATO.md:9863`). Cura na porta, com regeneração futura. Lei decidida na origem (`RELATO.md:9851,9863`); passivo espera `!`. DESLIGADO fatia 1/2 já pousou (`RELATO.md:11155`). Arquivos de cura citados acima e `app/ponto/services/cadastro_futuro.py`.

2. **1204 — O121-A1-VINCULO-CORRIGE-O-PASSADO.** O piso e a guarda de regeneração persistem em `app/colaboradores/services/vinculo.py:64-102` e `app/ponto/portas/celula.py:248-251`. Medida histórica de 31 dias barrados em um colaborador, corrigido posteriormente (`BACKLOG.md:1408`). Atual [nao verificado]; contar colaboradores distintos nos registros de auditoria «NAO regenerados: competencia LAVRADA», conforme `PROMPTS.md:1674`. A L-113, cláusula 2, permanece pela metade (`LEIS.md:209`). Cláusulas 1 e 3 já curadas. O65 fechou (`BACKLOG.md:1547`). O aval libera a A1 após VETO A (`PROMPTS.md:1674`); guarda 09 permanece segundo `PROMPTS.md:3714`. Cura nas guardas da porta, com trilha e tratamento da competência guardada.

3. **1174 — VETO-ATO-HUMANO-MOSTRA-E-TRILHA.** `app/chamados/models.py:1442-1445` pula a consulta de veto quando humano, e `:1492-1499` só registra a recusa. O vigia explicita a falta de trilha humana em `app/ponto/services/furos_vetados.py:88-116`. Pessoas afetadas [nao verificado]; contar colaboradores distintos nos achados do vigia e cruzar com ações humanas da auditoria. Cabe em aviso e trilha na origem. Lei explícita `PROMPTS.md:1659`; pouso A já baixado em `BACKLOG.md:1184`, B/C residuais. Cura em `chamados/models.py`, `chamados/services/trilha_reabertura.py`, `chamados/views_arquivar.py`, `chamados/views.py` e `chamados/services/competencia_trancada.py`.

**Contagem exclusiva**

- Instrumento, selo, cron, placar ou registro — 17.
- Já pousado, absorvido ou lista — 7.
- Espera corte, `!` ou congelamento — 14.
- Dependência, complemento ou motor — 28.
- Medida anterior à cura — 3.
- Menor prioridade ou defeito de produto não comprovado — 4.
- Candidatas — 3.

Total 76. Classificação por linhas encaminhada ao agente principal. Código dos descartados sem leitura integral [nao verificado].

_5141 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
