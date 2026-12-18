# CODEX-ESTADO

> Ultima resposta processada: **17/12/2026 23:44** · publicado em **17/12/2026 23:44** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 17/12 23:44 · sessao 131b3e307dd4 · O122-ETAPA-2 · sonda · origem=Code

RESUMO: verde | proximo: registrar zero afetados | onde: CLAUDE.md:235 [nao verificado]

**Catálogo:** 408 tipos. **Universo hoje:** 573 colaboradores.

| Ocorrência | Tipos | IDs tipos | Colabs hoje | IDs colabs |
|---|---:|---|---:|---|
| Hierarquia cíclica | 0 | [] | 0 | [] |
| Inalcançáveis por ciclo | 0 | [] | 0 | [] |
| Dias fora de 0..6 | 0 | [] | 0 | [] |
| CSV ilegível | 0 | [] | 0 | [] |
| **Total afetados** | **0** | **[]** | **0** | **[]** |

Fonte de todos os números: saída raspada fornecida. Reexecução em produção [nao verificado].

**L-099:** Sim. Abaixo de 10 colabs e sem dinheiro errado já exportado, o cadastral segue para correção ou lista do admin/DP (`CLAUDE.md:235-236`, `app/docs/ESTRUTURAL.md:38-39`). Dinheiro exportado [nao verificado].

## 17/12 23:43 · sessao 67e26363a1b8 · O122-ETAPA-2 · leitura · origem=Code

RESUMO: achado | proximo: reduzir escopo e colher sonda | onde: app/escala/views.py:98

## 1. Origem dos bloqueios

| Bloqueio | Veredito | Prova na main |
|---|---|---|
| B1 — Busca perde termos pesquisáveis | Regressão da obra. A c8 acrescentou uma perda à que já existia na c7. | `app/templates/escala/tipos_lista.html:116` e `:218` |
| B2 — Hierarquia cíclica invisível | Defeito cadastral preexistente. | `app/escala/models.py:383` e `app/templates/escala/tipos_lista.html:82` |
| B2 — Contador diverge da árvore | Regressão de apresentação introduzida pela obra. | `app/escala/views.py:91` (main) e `:232` (c8, x_6) |

**B1.** Na main, as filhas eram pesquisadas pelo nome canônico, enquanto as raízes eram pesquisadas pelo texto do cabeçalho. A c8 perde composições como `Equipe · Semanal`, além de continuar omitindo o descritor do desenho e os horários das pausas. `app/templates/escala/tipos_lista.html:116` e `:218` · `app/static/js/hasner-filter.js:37` · `app/core/templatetags/hasner_filters.py:108` e `:218`

Há uma distinção importante. `Equipe · Semanal` era uma composição pesquisável do nome canônico. O rótulo visual apresenta primeiro a pílula do ciclo e depois o apelido. `app/escala/models.py:436` · `app/core/templatetags/hasner_filters.py:85`

**B2.** A main já omitia tipos pertencentes a ciclos porque começava exclusivamente pelas raízes sem pai. A c8 passou a incluir essas pessoas no contador universal, criando a divergência da L1. `app/templates/escala/tipos_lista.html:82` e `:114` · `app/escala/views.py:168` e `:232` (c8, x_6) · `app/docs/LEIS-UI.md:12`

O dono do cadastro cíclico é **CADASTRO**, pela L-099. A origem permite o contraexemplo porque `_validar_hierarquia()` verifica o ciclo e o nível do pai, porém omite a comparação de PK. A porta do admin chega a `save()`. Reprodução efetiva pelo admin [nao verificado]. `app/escala/models.py:383` · `app/escala/admin.py:24` · `app/escala/services/cadastro_tipo.py:379` · `app/docs/LEIS.md:124`

## 2. QUANTO AFETA?

| Medida | Resultado |
|---|---|
| Mudança geral de contagem da obra | 5 colabs e 5 tipos (`app/docs/BACKLOG.md:1916`) |
| Tipos com hierarquia cíclica | [nao verificado] |
| Tipos com dias fora de 0..6 | [nao verificado] |
| Colabs atingidos pelos bloqueios | [nao verificado] |
| Minutos de folha alterados diretamente pelos GETs, por competência | 0 (`app/escala/views.py:187` e `:274`, c8, x_6) |
| Dinheiro anteriormente exportado errado por esses cadastros | [nao verificado] |

Os cinco colabs medidos correspondem à mudança geral de contagem da obra. A exposição específica aos dois bloqueios permanece [nao verificado]. `app/docs/BACKLOG.md:1916`

**Sonda avulsa, somente leitura.** Conta membros dos ciclos, tipos cuja cadeia de pais termina em ciclo e dias inválidos. Mede a população pela mesma juíza utilizada pela obra. `app/escala/models.py:146` e `:410` · `app/escala/alimentacao.py:332`

```python
from django.utils import timezone
from colaboradores.models import Colaborador
from escala.models import TipoEscala
from escala.alimentacao import vinculos_do_dia_carregado

tipos = list(TipoEscala.objects.values_list(
    "pk", "template_pai_id", "dias_trabalho_semana"
))
pais = {pk: pai for pk, pai, _ in tipos}

ciclos = set()
inalcancaveis = set()
fora = set()
ilegiveis = set()

for pk, _, csv in tipos:
    caminho = []
    visitados = {}
    atual = pk

    while atual in pais and atual not in visitados:
        visitados[atual] = len(caminho)
        caminho.append(atual)
        atual = pais[atual]

    if atual in visitados:
        ciclos.update(caminho[visitados[atual]:])
        inalcancaveis.add(pk)

    for trecho in (csv or "").split(","):
        if not trecho.strip():
            continue
        try:
            dia = int(trecho)
        except ValueError:
            ilegiveis.add(pk)
            continue
        if not 0 <= dia <= 6:
            fora.add(pk)

vinculos = vinculos_do_dia_carregado(
    Colaborador.objects.values_list("pk", flat=True),
    timezone.localdate(),
)

def resumo(ids):
    colabs = {
        cid for cid, v in vinculos.items()
        if v is not None and v.tipo_escala_id in ids
    }
    return {
        "tipos": len(ids),
        "ids_tipos": sorted(ids),
        "colabs_hoje": len(colabs),
        "ids_colabs": sorted(colabs),
    }

print({
    "total_catalogo": len(tipos),
    "universo_hoje": sum(v is not None for v in vinculos.values()),
    "membros_de_ciclo": resumo(ciclos),
    "inalcancaveis_por_ciclo": resumo(inalcancaveis),
    "dias_fora_0_6": resumo(fora),
    "csv_ilegivel": resumo(ilegiveis),
    "total_afetados": resumo(inalcancaveis | fora | ilegiveis),
})
```

Resultado da sonda [nao verificado].

## 3. Decisão pela lei viva

**Reduzir o escopo.** O terceiro laço deve aplicar a MENOS-E-MAIS e devolver os defeitos cadastrais ao seu dono. O corte quantitativo depende da sonda. A c8 permanece bloqueada até a medida e a resolução das regressões de apresentação. `CLAUDE.md:162`, `:168`, `:175` e `:233` · `app/docs/CORTES.md:706`

- **B1 fica na obra.** A busca deve incluir o texto efetivamente exibido da escala e preservar as composições anteriormente pesquisáveis. A fonte é `nome_canonico_partes()`, pelo leitor protegido `rotulo_escala_texto()`, incluindo os descritores de `rotulo_do_desenho()` e os horários de `pausas_cadastradas()`. Preservar a captura de exceção e o retorno do nome cadastrado ou descrição. `app/core/templatetags/hasner_filters.py:79`, `:108` e `:209` · `app/escala/servico_jornada.py:167` · `app/escala/models.py:271`
- **B2 cadastral sai da obra.** IDs encontrados seguem para a lista do admin pela L-099. Registrar no BACKLOG a trava na origem, com recusa de `self.pk == self.template_pai_id` em `_validar_hierarquia()`. A mesma destinação vale para a regularização dos CSVs legados. `app/docs/LEIS.md:124` · `CLAUDE.md:175` · `app/escala/models.py:383`
- **B2 estrutural fica restrito à L1.** Um aviso simples com os tipos inalcançáveis e suas pessoas, lidos do agrupamento existente, basta para preservar a igualdade entre contador e universo, dispensando reconstrução cadastral da hierarquia pela tela. `app/docs/LEIS-UI.md:12` · `app/escala/views.py:199` e `:232` (c8, x_6)

A redução de escopo decorre da origem cadastral demonstrada. A aplicação do limite de dez colabs exige a medida ainda pendente, conforme o aval. `app/docs/CORTES.md:706` · `CLAUDE.md:233`

**DECIDIDO PELA LEI 7b: reduzir | contestavel**

Fundamento também na L-099 e na L-117. `app/docs/LEIS.md:124` e `:140`

Conferência exclusivamente em leitura. A cópia corresponde aos trechos anteriores às alterações do diff x_6. Identidade criptográfica do hash [nao verificado].

## 17/12 23:39 · sessao 1ebb0beb616d · O122-ETAPA-2 · verificador · origem=Code

RESUMO: bloqueia 2 | fila 7 | proximo: preservar a busca pelo texto visível e fechar a divergência da árvore | onde: app/escala/views.py:98

## 1. Veredito da c8

**O bloqueio específico da c7 está curado.** A busca passou a chamar `rotulo_escala_texto()`, que captura a exceção de `nome_canonico_partes()` e recupera o nome cadastrado ou a descrição. A proteção alcança lista, fragmento e JSON pelo agrupador comum. `app/escala/views.py:98` · `app/core/templatetags/hasner_filters.py:209` · `app/escala/views.py:276`

O RED fornecido registra 32 testes verdes na candidata e três erros ao retirar a cura, todos no teste do cadastro legado. O contraexemplo corresponde ao acesso a `_WD[7]` da implementação anterior. Tracebacks completos e reexecução independente [nao verificado]. `x_9_red.txt:1` · `app/escala/models.py:434` · `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:413`

### BLOQUEIO 1 — A busca perdeu texto pesquisável que continua visível

O construtor está correto quanto à mudança de composição:

| Consulta | Antes, c7 | c8 |
|---|---|---|
| `Equipe · Semanal` | Casa | Pode deixar de casar |
| `12x36 · 08:00-12:00` | Casa | Pode deixar de casar |
| `Seg/Dom 08:00-12:00` | Casa | Continua casando |
| `AUTO-GERENCIADA` | Ausente do nome canônico padrão | Passa a casar |

`app/escala/models.py:436` · `app/escala/models.py:495` · `app/core/templatetags/hasner_filters.py:218`

A perda das duas primeiras composições decorre da decisão expressa do laço. Há, porém, uma regressão adicional da obra inteira contra a main.

A busca antiga das **raízes** recorria ao texto visível do cabeçalho. A candidata pesquisa código, nome, descrição, apelido, ciclo e `rotulo_escala_texto()`. Esse leitor omite o descritor do desenho e os horários das pausas. `x_1_diff.txt:1` (hunk de `tipos_lista.html`, função `buscaGlobalEscalas`) · `app/static/js/hasner-filter.js:37` · `app/escala/views.py:96` · `app/core/templatetags/hasner_filters.py:218`

Contraexemplo com uma raiz cujo nome cadastrado seja `Equipe`:

- A tela mostra `Jornada continua`, produzido pelo desenho do turno.
- A busca antiga encontrava esse texto no cabeçalho.
- A busca atual por `Jornada continua` deixa de encontrar a escala quando seus campos cadastrais não contêm a expressão.

O mesmo acontece com o horário de pausa exibido no rótulo. A c8 acrescenta a palavra `PAUSA`, mas omite seus horários. `app/escala/servico_jornada.py:167` · `app/templates/escala/_tipos_resultado.html:17` · `app/core/templatetags/hasner_filters.py:98` · `app/core/templatetags/hasner_filters.py:218`

Essa perda já estava na c7 e permanece na c8. Cabe preservar a proteção do cadastro legado e selar os termos visíveis que anteriormente eram pesquisáveis. `CLAUDE.md:162`

### Ainda existe caminho para 500?

- Nas três leituras examinadas, não encontrei chamada direta desprotegida de `nome_canonico()`. O nome visual e o textual protegem a leitura das partes. `app/core/templatetags/hasner_filters.py:79` · `app/core/templatetags/hasner_filters.py:214`
- O dia semanal legado `7` já não derruba essas leituras pelo erro da c7. `app/escala/views.py:98`
- O quadro DP captura erros de validação e de interpretação do CSV, apresentando o problema cadastral. `app/relatorios/pendencias.py:150`
- Permanece a chamada desprotegida em `TipoEscala.__str__()`, fora do caminho identificado das três leituras. `app/escala/models.py:937`
- Há possibilidade de `KeyError` se um posto desaparecer entre o carregamento dos vínculos e o dos postos. A referência é protegida e o admin de postos é somente leitura. Porta de produção que concretize essa corrida e ocorrência de 500 na frota [nao verificado]. `app/escala/views.py:118` · `app/escala/views.py:125` · `app/escala/models.py:1009` · `app/colaboradores/admin.py:33`

## 2. Universo de pessoas

O universo corresponde ao contrato da obra, que é a existência de vínculo decidido pela juíza do dia. `app/docs/BACKLOG.md:1913` · `app/escala/views.py:115`

| Caso | Resultado |
|---|---|
| Desligado | Conta enquanto houver vínculo decidido para hoje. |
| Afastado | Conta se houver vínculo decidido. |
| Sem vínculo | Fica fora. |
| Dois vínculos, sem geradora | Vence o maior par `(ativa, data_inicio)` entre os vigentes. |
| Célula com outra escala geradora válida | Conta na escala da geradora. |
| Geradora pertencente a outra pessoa | A juíza devolve `None`. |
| Vínculo futuro | Fica fora. |
| Encerrado antes de hoje | Fica fora. |
| Encerrado hoje | Ainda conta. |

`app/escala/views.py:115` · `app/escala/alimentacao.py:150` · `app/escala/alimentacao.py:224` · `app/escala/alimentacao.py:281` · `app/escala/alimentacao.py:294`

O desligamento normalmente encerra os vínculos iniciados, preservando eventuais vínculos futuros para correção cadastral. A tela, corretamente, continua perguntando à juíza. `app/colaboradores/services/desligamento.py:185` · `app/colaboradores/services/vinculo.py:853`

A medida fornecida registra **5 pessoas e 5 tipos com contagem alterada**. Causas individuais, situação dessas pessoas e universo total da frota [nao verificado]. `x_4_medida.txt:3`

## 3. Filtro

Praça E posto do vínculo decidido E `q`. O recorte utiliza o aplicador universal. `app/escala/views.py:126` · `app/escala/views.py:135` · `app/core/filtro.py:181`

| Entrada | Comportamento |
|---|---|
| Posto inexistente ou inválido | Zero pessoas. |
| Praça incompatível com posto | Zero pessoas. |
| `q` com acento | Comparação em maiúsculas, preservando acentos. |
| Apenas espaços | Filtro descartado. |
| Aspas | Caracteres literais, sem interpretação especial. |
| Um ou dois dígitos até 23 | Faixa da hora inicial exclusivamente. |
| Dois termos separados | Exige trecho contínuo na busca textual. |

`app/core/filtro.py:68` · `app/core/filtro.py:200` · `app/core/filtro.py:208` · `app/escala/views.py:140`

A busca antiga dobrava acentos e aceitava termos separados. A semântica textual atual acompanha o aplicador universal. A interpretação horária conserva a decisão da c3 e a faixa do JS anterior. `app/static/js/hasner-filter.js:4` · `app/escala/views.py:101` · `x_2_brief.md:18`

## 4. Partial compartilhado

Localizei três consumidores:

- Plano de Escalas — `app/templates/escala/tipos_lista.html:71`
- Drawer do Holerite — `app/templates/holerite/_drawer_celula.html:49`
- Retrato da Folha — `app/templates/folha/retrato_folha.html:50`

Somente o Plano fornece as chaves novas para ocultação dos campos e alteração do rótulo. As outras telas conservam os valores padrão pelo próprio template. Comparação renderizada independente [nao verificado]. `app/escala/views.py:230` · `app/templates/core/_filtro_campos.html:56` · `app/templates/core/_filtro_campos.html:91` · `app/templates/core/_filtro_campos.html:101`

## 5. JS, IDs e funcionalidades retiradas

A busca na árvore não encontrou outro leitor executável de `toggleRaiz`, `toggleForm`, `buscaGlobalEscalas`, `filtrarFilhos`, `abrirColabs`, `ativarLinha` ou `_escalaAbaColabs`. Os testes conhecidos que dependem de `form-raiz-*` e `filho-row-*` continuam atendidos. `app/escala/tests/test_ui_editar_raiz.py:30` · `app/escala/tests/test_o74_pilula_le_desenho.py:27` · `app/templates/escala/_tipos_resultado.html:31`

| Funcionalidade | Estado na c8 |
|---|---|
| Lembrar grupos abertos | Preservada, com a mesma chave de armazenamento. |
| Busca por horário | Preservada. |
| Busca dentro do grupo | Retirada por decisão expressa da c3. |
| Dica visível sobre busca horária | Retirada. |
| Clique genérico na linha | Retirado. O contador fornece a navegação. |

`app/templates/escala/tipos_lista.html:89` · `app/escala/views.py:101` · `app/templates/escala/_tipos_resultado.html:33` · `app/templates/core/_filtro_campos.html:107` · `x_2_brief.md:20`

## 6. Gestos com e sem JS

| Controle | Com JS | Sem JS |
|---|---|---|
| Contador | Solicita fragmento e conserva o estado dos grupos. | Navega pelo `href`. |
| Lápis | Interrompe propagação e abre o wizard. | Navega pelo `href`. |
| `+` | Interrompe propagação e abre o wizard. | Inerte. |
| Lixeira | Executa a confirmação da casa. Fica fora do `summary`. | Navega diretamente ao GET de exclusão. |
| `summary` | Expansão nativa com memória. | Expansão nativa. |

`app/templates/escala/_tipos_resultado.html:7` · `app/templates/escala/_tipos_resultado.html:20` · `app/templates/escala/_tipos_resultado.html:27` · `app/templates/escala/_tipos_resultado.html:50` · `app/templates/escala/tipos_lista.html:108`

Os selos do contador verificam grupos abertos, fechados, recarga e troca HTMX. Prova independente dos gestos de lápis, `+`, lixeira e execução sem JS [nao verificado]. `app/escala/tests/test_o122_etapa2_clique.py:194`

## 7. Permissões e dados pessoais

As três leituras exigem `ver_escalas`. Para autenticado sem a ação, lista e JSON comuns retornam 302, enquanto a requisição HTMX retorna 204 com aviso de acesso negado. `app/escala/views.py:187` · `app/escala/views.py:274` · `app/colaboradores/mixins.py:334` · `app/core/respostas.py:159`

O JSON acrescentou o **posto do vínculo decidido**. O painel apresenta ID, nome, matrícula, empresa e posto. O CPF serve de critério de busca, podendo o valor digitado reaparecer no input, chip e URL do contador. O CPF cadastrado não integra a serialização da pessoa. `app/escala/views.py:279` · `app/templates/escala/_tipos_resultado.html:81` · `app/templates/core/_filtro_campos.html:107` · `app/escala/views.py:226`

## 8. Custo e hierarquia

| Leitura | Consultas de dados previstas |
|---|---:|
| Lista e fragmento | Até 7 |
| Lista DP | Até 8 |
| JSON sem texto | Até 5 |
| JSON textual | Até 6 |

São tetos deduzidos do carregamento em lote, com consultas de catálogo e blocos, além da eventual busca suplementar de geradoras. Os testes excluem consultas da casca. `app/escala/alimentacao.py:354` · `app/escala/views.py:115` · `app/escala/views.py:195` · `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:480`

A memória cresce com colaboradores, células do dia, vínculos candidatos, postos, tipos e blocos. Mesmo o JSON de uma única escala carrega a população inteira. Quantidade efetiva de consultas, duração e memória em bytes na frota [nao verificado]. `app/escala/views.py:116` · `app/escala/views.py:276`

### BLOQUEIO 2 — L1 violada por hierarquia cíclica

A recursão começa exclusivamente nos tipos com pai nulo. Um ciclo fica inalcançável, portanto não provoca recursão infinita nesse percurso. `app/escala/views.py:168`

Entretanto, um tipo cíclico com uma pessoa vinculada entra em `uso` e em `fu.n`, sem produzir linha na árvore. O contador universal pode mostrar uma pessoa e a árvore mostrar zero. `app/escala/views.py:199` · `app/escala/views.py:225` · `app/escala/views.py:232`

Há ainda uma fragilidade na origem que impede presumir a impossibilidade desse cadastro. `_validar_hierarquia()` compara ciclo e nível do pai, mas não compara seu PK com o PK do próprio tipo. Um tipo raiz pode receber como pai uma instância separadamente carregada dele próprio, ainda com nível zero. O admin oferece o cadastro pela porta que chama `save()`. `app/escala/models.py:382` · `app/escala/models.py:913` · `app/escala/admin.py:24`

A execução desse contraexemplo pelo admin e a existência de ciclos na frota [nao verificado].

Reclassifico a FILA 8 da c7 como bloqueio de consistência da obra. A invisibilidade da hierarquia defeituosa já existia. A divergência com o novo contador universal é introduzida pela candidata. `app/docs/LEIS-UI.md:10` · `app/escala/views.py:232`

## 9. Selos e mutantes

O caderno c8 fornece RED executado para a retirada da proteção do cadastro legado. Para os demais testes, a leitura dos asserts permite identificar os mutantes que devem derrubar. Seus resultados individuais nesta volta [nao verificado]. `x_9_red.txt:1` [nao verificado]

| Teste ou grupo | Mutação combatida | [nao verificado]
|---|---|
| Cadastro legado | Restaurar chamada direta a `nome_canonico()`. `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:413` |
| Validação dos dias | Retirar recusa de valores fora do domínio ou ilegíveis. `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:36` |
| Wizard | Permitir gravação inválida ou recusar o CSV válido com espaços. `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:376` |
| Vigência e geradora | Restaurar contagem por `ativa=True` ou ignorar a geradora. `app/escala/tests/test_escala_roster.py:49` |
| Paridade das leituras | Usar posto cadastral ou recortes diferentes. `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:118` |
| Criação concorrente | Materializar catálogo antes dos vínculos. `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:148` |
| Exclusão concorrente | Conservar tipos excluídos na população, no painel ou no total. `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:213` |
| Só em uso | Eliminar raiz que tenha uso próprio ou de filha. `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:251` |
| Busca de pessoa e tipo | Retirar abertura de painel, destaque ou pesquisa por código/nome. `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:274` |
| Horários | Buscar fim do turno, igualdade de hora ou texto numérico. `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:309` |
| Dias e horários no nome | Retirar o rótulo pesquisável. `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:359` |
| Praça e posto | Retirar uma das condições cumulativas. `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:441` |
| Virada local | Usar data UTC em lugar da data local. `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:451` |
| Lixeira | Decidir exclusivamente pelo uso filtrado. `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:463` |
| Consultas | Reintroduzir consultas individuais de vínculos ou blocos. `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:480` · `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:532` |
| Permissão e URL | Retirar a proteção, fragmento ou endereço navegável do contador. `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:560` |
| Seis testes de clique | Retirar memória, preservação durante swap, tratamento de grupo fechado ou condicional de abertura do painel. `app/escala/tests/test_o122_etapa2_clique.py:194` |

**Mutantes e contraexemplos faltantes:**

- Retirar da busca o descritor visível de uma raiz e os horários da pausa, como ocorre atualmente. `app/core/templatetags/hasner_filters.py:148` · `app/escala/views.py:98`
- Manter no total uma pessoa de tipo inalcançável pela árvore. `app/escala/views.py:168` · `app/escala/views.py:232`
- Descartar silenciosamente a pessoa da escala legada inválida. O RED atual busca a escala válida, deixando a legada com contador zero. Falta buscar a própria legada pelo código e exigir sua pessoa. `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:413`
- Excluir concorrentemente a única pessoa de praça/posto distintos. O cenário atual usa o mesmo posto. `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:190`

## 10. Classes de falha e FILA

A contagem diária utiliza a juíza existente, e o relógio é lido na borda. A interpretação numérica de `q` foi expressamente decidida na c3. L1 permanece com o bloqueio acima. L6 usa o aplicador universal e L8 usa o diálogo da casa. L5 depende de medição de duração [nao verificado]. `app/escala/alimentacao.py:332` · `app/escala/views.py:140` · `app/escala/views.py:190` · `app/escala/views.py:276` · `app/templates/escala/_tipos_resultado.html:50`

**FILA — sete itens:**

1. **Juiz duplicado, L2 e L4.** Elegibilidade da lixeira calculada na apresentação e reconsultada na porta. Controles de escrita continuam visíveis para leitores sem edição. Filha de sistema oferece lápis que recebe 400. `app/escala/views.py:195` · `app/escala/views.py:309` · `app/escala/views_wizard.py:67` · `app/templates/escala/_tipos_resultado.html:37`
2. **Sem JS.** `+` inerte e GET de exclusão sem confirmação, herdados. `app/templates/escala/_tipos_resultado.html:27` · `app/templates/escala/_tipos_resultado.html:50` · `x_1_diff.txt:1`
3. **L7 e L10.** Legenda embarcada e emojis de lua, cópia e lixeira, herdados. `app/templates/escala/_tipos_resultado.html:42` · `app/templates/escala/_tipos_resultado.html:65`
4. **Relógio legado.** Desvínculo ainda utiliza `datetime.date.today()`. `app/escala/views.py:422`
5. **CSV com leitores divergentes.** A validação aceita vírgula final, enquanto `eh_dia_trabalho()` pode lançar `ValueError`. O campo permanece oculto no wizard, dificultando a correção de legado inválido. `app/escala/models.py:410` · `app/escala/models.py:969` · `app/templates/escala/wizard_tipo_escala.html:21`
6. **Derivação paralela de rótulo no modelo.** Continua existindo diferença entre `nome_canonico()` e `nome_canonico_partes()` para personalizadas sem blocos. A c8 resolveu essa divergência na busca do Plano. `app/escala/models.py:449` · `app/escala/models.py:517` · `app/escala/views.py:98`
7. **Opções fora da população final.** Praça e posto podem sobreviver à exclusão concorrente do último tipo que lhes fornecia pessoa. `app/escala/views.py:120` · `app/escala/views.py:132`

## 11. Portas de gravação de TipoEscala

| Porta | Escrita |
|---|---|
| Wizard, criação e edição | `app/escala/views_wizard.py:108` → `app/escala/services/cadastro_tipo.py:309` |
| Correção de folgas pelo chamado | `app/chamados/services/limbo_folgas.py:92` |
| Admin | `app/escala/admin.py:24` → `app/escala/services/cadastro_tipo.py:379` |
| Cópia | `app/escala/services/cadastro_tipo.py:393` |
| Derivação automática | `app/escala/services/escala_auto_executor.py:84` → `app/escala/services/cadastro_tipo.py:440` |
| Reclassificação | `app/escala/services/cadastro_tipo.py:136` |

Todas essas gravações chegam a `TipoEscala.save()`, que executa `full_clean()`, incluindo `clean()` e `_validar_semanal()`. `app/escala/models.py:356` · `app/escala/models.py:837` · `app/escala/models.py:934`

| Cadastro | Resultado |
|---|---|
| Dias válidos com espaços | Aceito. |
| Dias válidos com vírgula sobrando | Aceito, mantendo o problema do leitor legado. |
| Campo vazio em ciclo não semanal | Aceito. |
| Campo herdado com dias válidos | Aceito em qualquer ciclo. |
| Campo herdado inválido em ciclo não semanal | Recusado, inclusive em edição de outro atributo. |
| Escala antiga com CSV inválido | Edição, cópia e derivação podem ser recusadas. |
| CSV contendo apenas vírgulas | Ainda pode passar pela validação, pois produz conjunto vazio. |

`app/escala/models.py:410` · `app/escala/models.py:837` · `app/escala/services/cadastro_tipo.py:265` · `app/escala/services/cadastro_tipo.py:406`

O wizard preserva o CSV num campo oculto, portanto a recusa de um CSV inválido legado pode exigir outra porta de correção cadastral. A existência de escala legítima na frota atingida por esse caso [nao verificado]. `app/templates/escala/wizard_tipo_escala.html:21` · `app/escala/views_wizard.py:46`

`update()`, `bulk_create()`, `bulk_update()` e carregamento bruto de fixtures podem contornar `save()`. O próprio RED c8 demonstra a possibilidade por `update()`. Nenhuma porta normal de produção que grave esse CSV por esses caminhos foi identificada na leitura. Fixtures, sementes e quantidade de cadastros afetados [nao verificado]. `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:423` · `app/escala/tests/test_chokepoint_escala_gate.py:56`

---

Conferência realizada somente em leitura, em série e sem subagentes. A cópia contém a cura e o RED da c8. `app/escala/views.py:98` · `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:413`

Identidade criptográfica do HEAD, suíte geral da c8, medidas reais da frota e smoke final do usuário [nao verificado]. [nao verificado]

## 17/12 23:38 · sessao a183e01924f5 · PILHA-DA-BATIDA-RECALCULO-INLINE · leitura · origem=Code

[resposta retida: senha_atribuida -- nao se publica credencial nem caminho de segredo]

## 17/12 23:27 · sessao 02d2d4b3fd9f · PILHA-DA-BATIDA-RECALCULO-INLINE · leitura · origem=Code

RESUMO: achado | proximo: medir novamente com identificacao do bloqueador e commit real | onde: app/folha/export.py:612

## 1. O que a fase `trava_empresa` mede

**Os 453 segundos estão na aquisição da trava, praticamente todos dentro da execução do SQL.** A função `travar_entrega` executa `Empresa.objects.select_for_update(no_key=True)`, registra a sentinela transacional e retorna. O trabalho do cartório e do fechamento ocorre depois desse retorno. (`app/folha/export.py:599-627`)

O roteiro distingue três tempos:

| Medida | O que cronometra | Referência no anexo x_2 |
|---|---|---|
| `trava_empresa` | Execução de `travar_entrega` | `decomp_c3.py:545-556` |
| `select_for_update_s` | Execução do SQL `FOR NO KEY UPDATE` | `decomp_c3.py:400-415` |
| `posse_empresa_ate_rollback_s` | Do retorno do SQL até o término da transação experimental | `decomp_c3.py:562-565,1430-1436` |

A prova numérica está na batida **183841**:

| Medida | Segundos |
|---|---:|
| Fase `trava_empresa` | 97,220 |
| Primeiro `SELECT FOR NO KEY UPDATE` | 97,219 |
| Reentrada | 0,000575 |
| Posse até rollback | 0,825 |
| Mensal | 0,398 |
| Cartório | 0,262 |

Fonte: `x_1_saida_c3.md:49`.

No agregado, 452,765 dos 452,832 segundos atribuídos à trava estão dentro do executor SQL, correspondendo a **99,985% da fase**. (`x_1_saida_c3.md:74`)

### Quem provocou a demora?

- **Trabalho do cartório ou mensal contabilizado como aquisição:** hipótese descartada. O cronômetro da trava encerra antes desse trabalho e a medição das fases desconta as chamadas internas. (`decomp_c3.py:351-380,545-556`)
- **Transação do próprio preparo:** o `UPDATE` da batida e a medição utilizam o mesmo atomic externo. A lista de travas registradas no preparo está vazia. A reentrada posterior na mesma transação é praticamente imediata. (`decomp_c3.py:1173-1177,1243-1275`, `x_1_saida_c3.md:49`)
- **Cron concorrente da sombra:** [nao verificado]. A porta `--rodar` adquire o `flock` da sombra antes de executar o roteiro, serializando os processos que respeitam essa porta. (`bin/sombra.sh:618-627`, `bin/sombra_trava.sh:21-39`)
- **Bloqueador identificado no PostgreSQL:** [nao verificado]. O cronômetro mede a duração da chamada SQL pelo cliente. Faltam PID bloqueador, `pg_blocking_pids`, `wait_event` e dados de execução do servidor. (`decomp_c3.py:382-417`)

Portanto, a localização da demora está provada. Sua natureza exata, incluindo a hipótese de espera por outro escritor, permanece **[nao verificado]**.

## 2. Validade da v3

### O que vale

- Usa a mesma porta de escrita utilizada pela API. (`decomp_c3.py:1186-1205`, `app/api/views.py:658-674`)
- Corrigiu a repetição instrumental dos callbacks. A prova registra quatro execuções, recomposição das tuplas do Django e drenagem completa. Foram 68 execuções mensais em 68 batidas, sem repetição mensal. (`decomp_c3.py:987-1143`, `x_1_saida_c3.md:3,74`)
- O preparo passou a consumir somente 0,36 s, aproximadamente 0,06% do custo integral. (`x_1_saida_c3.md:74`) [nao verificado]
- As fases exclusivas permitem identificar onde o tempo foi gasto durante o ensaio. (`decomp_c3.py:351-380`)

### Limitações do instrumento

- **Preparo:** estaciona a batida original mediante `UPDATE`, preservando sua PK. Isso permite contornar a deduplicação e a FK protegida. As materializações anteriores continuam na fotografia utilizada pelo ensaio. A equivalência histórica permanece [nao verificado]. (`decomp_c3.py:1146-1183`, `app/ponto/registro_batida.py:185-201`, `app/chamados/models.py:2961`, `app/ponto/signals.py:45-48,167-171`)
- **Transações:** a drenagem manual mantém as sentinelas e a trava da Empresa até o rollback externo. O mensal reentra na trava do cartório. Em autocommit, os dois escopos transacionais podem adquirir e liberar a trava independentemente. (`decomp_c3.py:987-1035,1243-1332`, `app/ponto/services/cartorio.py:1064-1093`, `app/ponto/services/fechamento.py:2243-2263`)
- **Estados:** `tempo_classificavel` admite `ok` e `recusa_oraculo`. O critério verifica a drenagem e determinadas falhas instrumentais. A equivalência funcional com o resultado histórico de produção permanece [nao verificado]. (`decomp_c3.py:82,1382-1401`)
- **Push e logs:** o roteiro substitui os envios e intercepta o logger. Seus custos reais em produção permanecem [nao verificado]. (`decomp_c3.py:850-963`) [nao verificado]
- **Amostra:** 68 de 931 batidas, cobertura de 7,30%. Apenas três das 70 medições lentas da v1 foram recuperadas. Os outros 65 registros são controles sistemáticos, selecionados a cada 14 posições, sem confirmação prévia de rapidez. (`x_1_saida_c3.md:4,8,78`, `decomp_c3.py:1555-1583,1708-1742`)

### `melhor_filtro`

O filtro `dias_com_celula <= 7` apresenta TP=0, FP=1, FN=10 e TN=57. Sensibilidade de **0%**. Classificar todas as batidas como rápidas acertaria 58 casos, contra 57 desse filtro. (`x_1_saida_c3.md:77`)

O algoritmo minimiza `FP + FN` sobre limiares dos atributos disponíveis, medidos na fotografia posterior. Sua seleção não demonstra causalidade. A validação integral e a conferência na competência anterior permanecem pendentes. (`decomp_c3.py:1450-1542,1910-1971`, `app/docs/CORTES.md:713`)

## 3. As 18 recusas do oráculo

`dia_pago.lavrar` exige procedência declarada para os campos de cada dia. Calcula `_sem_dono` pela diferença entre os campos exigidos e os campos cuja autoridade foi declarada. Se sobrar algum, levanta `RecusaDeProcedencia`. (`app/ponto/services/dia_pago.py:50-76,344-353`)

Nas 18 ocorrências, o campo recusado foi `horas_trabalhadas`. A razão específica pela qual faltou sua declaração em cada dia permanece [nao verificado]. (`x_1_saida_c3.md:74`)

A lavratura do oráculo acontece em savepoint próprio, após a lavratura do motor. O fechamento captura a recusa, contabiliza-a e prossegue, podendo incrementar `processados`. A porta da batida retornou `criada` nos 18 casos. (`app/ponto/services/fechamento.py:1468-1527`, `x_1_saida_c3.md:5-73`)

**Existe viés potencial no custo do oráculo completo.** A recusa interrompe sua lavratura antes da persistência integral. O tempo necessário para concluir esses casos permanece [nao verificado]. (`app/ponto/services/dia_pago.py:344-354`)

Somando os tempos das linhas fornecidas:

| Estado | Batidas | Total | Trava |
|---|---:|---:|---:|
| `ok` | 50 | 345,14 s | 270,45 s |
| `recusa_oraculo` | 18 | 220,22 s | 182,38 s |

Fonte: cálculo sobre `x_1_saida_c3.md:5-74`.

Mesmo considerando somente as 50 `ok`, a aquisição representa **78,36%** do tempo observado. O achado principal sobrevive à exclusão das recusas. (`x_1_saida_c3.md:5-74`)

## 4. Fonte do custo e próximo passo

| Fase | Total medido | Participação |
|---|---:|---:|
| Trava Empresa | 452,83 s | 80,10% |
| Mensal | 47,05 s | 8,32% |
| Cartório/célula | 30,51 s | 5,40% |
| Demais | 34,98 s | 6,19% |

Fonte: `x_1_saida_c3.md:74`.

Subtraindo a aquisição, restam 112,53 s de execução medida. Nesse subtotal, o mensal representa 41,8% e o cartório 27,1%. Dentro do cartório, `montar_grade_prevista_periodo` consome 14,99 s exclusivos e `dias_encerrados`, 6,78 s. (`x_1_saida_c3.md:74`, `app/ponto/services/cartorio.py:1329,1370`)

O código prova dois caminhos que disputam a mesma trava de Empresa:

- Cartório, acionado pelo `post_save` da batida. (`app/ponto/signals.py:97-114,167-171`, `app/ponto/services/cartorio.py:1064-1093`)
- Mensal, acionado por `recalcular_por_evento`, via `on_commit`, na própria pilha em autocommit. (`app/ponto/registro_batida.py:254-262`, `app/ponto/services/fechamento.py:2178-2216,2243-2263`)

A participação causal de cada escritor na espera de produção permanece [nao verificado].

### ENTRADA-DE-OBRA

| Pergunta | Resposta |
|---|---|
| **Já faz?** | O mensal já recalcula e deduplica competências. A execução fora da pilha da batida continua pendente nesse caminho. (`app/ponto/services/fechamento.py:2178-2216`) |
| **Quanto afeta?** | Dez batidas acima de 5 s, de dez colaboradores distintos, em um dia de recepção na amostra. Alcance causal em produção [nao verificado]. (`x_1_saida_c3.md:5-74`) |
| **Cabe na origem?** | Há candidato estrutural no agendamento do fechamento. Causa específica que justifique a mudança [nao verificado]. (`app/ponto/registro_batida.py:254-262`, `app/docs/BACKLOG.md:819`) |

O padrão candidato é **Transactional Outbox — O-OUTBOX**, previsto expressamente para essa obra. Já existem `EventoCelula`, `pedido_recalculo`, `recalculado_em` e um consumidor financeiro para regenerações. São os sítios a avaliar para reaproveitamento. (`app/docs/GLOSSARIO.md:17`, `app/docs/PLANO-PADROES.md:10-22`, `app/escala/models.py:2000-2017`, `app/chamados/reconciliador.py:1635-1660`)

### Próxima medida (v4)

1. Cronometrar cada aquisição com PID, bloqueadores, `wait_event` e duração da posse real. Identificar o sítio chamador. (`app/folha/export.py:612`)
2. Executar em sombra descartável com fotografia anterior e commit efetivo, reproduzindo os limites transacionais dos callbacks. (`decomp_c3.py:1146-1183,1243-1332`) [nao verificado]
3. Recuperar integralmente o estrato lento e os controles comprovadamente rápidos. Medir por empresa, colaborador e dia. (`decomp_c3.py:1555-1583`, `app/docs/CORTES.md:713`)
4. Apurar a procedência das 18 recusas e comparar os tempos do oráculo completo. (`app/ponto/services/dia_pago.py:344-353`)
5. Validar a causa no universo integral e na competência anterior, com FP=FN=0. (`app/docs/CORTES.md:713`)

**Decisão pela ENTRADA-DE-OBRA:** repetir a medida. A abertura da cura aguarda a identificação da causa e do seu alcance, conforme `CLAUDE.md:233-239`.

Somente leitura. Hash Git da cópia [nao verificado]. As linhas dos anexos foram contadas a partir do conteúdo fornecido.

## 17/12 23:21 · sessao f41fa95cf4b2 · DESLIGADO-PORTA-DO-CHAMADO · construtor · origem=Code

RESUMO: verde | proximo: Code certificar RED e suite larga | onde: chamados/tests/test_selo_f3_celula_soberana.py:128

**K9 entregue.** O selo exige a guarda `if esta_desligado(disputa.colaborador):` no código sem comentários. A segunda asserção foi preservada. [Teste:128](/home/ronald/wt-codex-desligado-porta-do-chamado-231804/app/chamados/tests/test_selo_f3_celula_soberana.py:128) [nao verificado]

- Selo corrigido passou. [nao verificado]
- `k9_m_sem_guarda_desligado` morreu na primeira asserção.
- **13 testes passaram** nas verificações locais, detalhadas no [r.md:30](/home/ronald/wt-codex-desligado-porta-do-chamado-231804/app/r.md:30). [nao verificado]

O [r.md](/home/ronald/wt-codex-desligado-porta-do-chamado-231804/app/r.md) contém o diff do mutante, o censo dos demais selos e os resultados.

Suite Django integral k9 [nao verificado]. [nao verificado]

## 17/12 23:20 · sessao 599f0f0cc1f5 · - · - · origem=Ronald (tmux)

RESUMO: achado | proximo: medida v4 com identificação do bloqueador SQL | onde: app/folha/export.py:612

**Limite da leitura:** o x_2 recebido termina no início de `caminho_fonte`. A implementação dos cronômetros e os anexos x_3 e x_4 estão [nao verificado]. As linhas de x_1 abaixo são numeradas relativamente ao conteúdo colado, começando por `100 objects imported`.

## 1. O que `trava_empresa` mede

A trava de produção está em `travar_entrega`. Ela executa um `select_for_update(no_key=True)` sobre a linha da Empresa, dentro da transação do chamador. A função termina após registrar a aquisição na conexão. (`app/folha/export.py:599-627`)

Os próprios números da v3 localizam o custo:

| Batida ID | Fase trava | SQL de aquisição | Posse até rollback |
|---|---:|---:|---:|
| 183841 | 97,220 s | 97,219 s | 0,825 s |
| 183827 | 94,990 s | 94,989 s | 1,114 s |
| 184093 | 71,745 s | 71,744 s | 1,925 s |
| 184135 | 68,068 s | 68,067 s | 1,121 s |

Fonte: `x_1_saida_c3.md:48-49,67,70`.

Na soma, **99,985% do tempo atribuído à fase trava corresponde ao tempo declarado de aquisição SQL**. A interpretação de que os 97 segundos correspondem ao trabalho posterior dentro da seção travada é incompatível com esses números e com o corpo de `travar_entrega`. (`x_1_saida_c3.md:74-75`, `app/folha/export.py:611-618`)

### Quem provocou a espera?

| Hipótese | Veredito |
|---|---|
| Trabalho do mensal contado como aquisição | Descartado pelo corpo da função. `app/folha/export.py:599-618` |
| Concorrência com produção | Banco da sombra configurado em servidor próprio. `app/config/settings/sombra.py:47-51` |
| Cron normal da sombra | `--bloco`, `--refazer` e `--rodar` disputam o mesmo flock. `bin/sombra.sh:573,586,622`, `bin/sombra_trava.sh:28` |
| Preparo ou transação anterior | O JSON registra rollback confirmado e nenhuma Empresa previamente travada no preparo. `x_1_saida_c3.md:49,70` |
| Outra conexão, outro bloqueador ou latência de execução SQL | [nao verificado] |

**O tempo do `SELECT FOR UPDATE` está localizado. A natureza da espera e o processo bloqueador permanecem [nao verificado].** O cronômetro exato do roteiro também está [nao verificado].

## 2. Validade da v3

A v3 vale como decomposição do caminho exercitado na sombra, com as seguintes limitações.

| Fase | Segundos | Queries |
|---|---:|---:|
| Trava Empresa | 452,83 | 136 |
| Mensal | 47,05 | 14.007 |
| Cartório | 30,51 | 7.451 |
| DiaPago | 0,86 | 590 |
| Demais | 34,12 | 23.256 |

Fonte: `x_1_saida_c3.md:74-75`.

**O que vale**

- A porta real agenda um mensal serializado pelos dias afetados. O mensal resolve a competência e chama `recalcular_fechamento_mes`. (`app/ponto/registro_batida.py:221-230,254-262`, `app/ponto/services/fechamento.py:2178-2216`)
- Foram observadas 68 execuções mensais, uma por batida, todas em dezembro, sem repetição. A hipótese de multiplicação de competências perdeu sustentação nesta amostra. (`x_1_saida_c3.md:75`)
- A prova de drenagem confirma quatro callbacks executados e a recomposição das tuplas após savepoint. (`x_1_saida_c3.md:3`)

**Limitações do instrumento**

- O estacionamento retratado reconstrói uma situação posterior ao fato. A fotografia anterior exata continua [nao verificado]. (`x_1_saida_c3.md:5-73`)
- A transação externa com drenagem manual prolonga a posse da Empresa até o rollback. No caminho normal, o cartório abre seu contexto transacional e o mensal abre outro. A duração e a quantidade efetiva de aquisições em produção permanecem [nao verificado]. (`app/ponto/services/cartorio.py:1064-1068,2479-2494`, `app/ponto/services/fechamento.py:2254-2263`)
- Apenas 3 das 70 lentas anteriores foram recuperadas. As outras 65 medidas são controles sistemáticos cuja rapidez anterior está [nao verificado]. Foram cobertas 68 de 931 batidas, 7,3% do universo. (`x_1_saida_c3.md:4,8,79`)
- O `melhor_filtro` tem TP=0, FP=1, FN=10 e TN=57. Recupera zero lentas e produz um falso positivo. Não serve para selecionar a cura. (`x_1_saida_c3.md:78`)

A atribuição dos 80% ao custo da trava **em produção** permanece [nao verificado].

## 3. As 18 recusas do oráculo

A recusa é de **procedência de `horas_trabalhadas`**. `lavrar` exige um dono declarado para cada campo do dia antes de persistir as rubricas. (`app/ponto/services/dia_pago.py:50-76,344-353`)

O mensal lavra primeiro a versão motor. A versão oráculo roda em savepoint próprio, e a `RecusaDeProcedencia` é capturada, contabilizada e registrada. (`app/ponto/services/fechamento.py:1424-1476,1489-1525`)

As 18 batidas tiveram porta bem-sucedida e mensal processado, com recusa da lavratura aditiva. (`x_1_saida_c3.md:5-73`)

Reagrupando os registros individuais:

| Estado | Batidas | Total | Trava | Mensal |
|---|---:|---:|---:|---:|
| `ok` | 50 | 345,14 s | 270,45 s | 33,21 s |
| `recusa_oraculo` | 18 | 220,22 s | 182,38 s | 13,84 s |

Fonte: cálculo sobre `x_1_saida_c3.md:5-73`.

As recusas alteram a quantidade de trabalho concluído pelo oráculo e, portanto, enviesam a comparação do mensal completo. Mesmo considerando somente as 50 `ok`, a trava responde por **78,4% do tempo observado**. A causa específica da ausência de procedência nesses dias permanece [nao verificado].

## 4. Fonte do custo e próximo passo

Há três sítios comprovados.

- **Trava:** aquisição SQL da Empresa, responsável pela cauda extrema da v3. (`app/folha/export.py:612-613`, `x_1_saida_c3.md:75`)
- **Mensal:** recalcula uma competência inteira do colaborador por batida, incluindo leitura das batidas, apuração e lavraturas. Foram 47,05 s, aproximadamente 0,69 s por batida. (`app/ponto/services/fechamento.py:833-850,965-968,2195-2196`, `x_1_saida_c3.md:75`)
- **Cartório:** julgamento síncrono no `post_save` da batida. Grade prevista e dias encerrados respondem juntos por 71,4% do tempo exclusivo dessa fase. (`app/ponto/signals.py:112-114,167-171`, `app/ponto/services/cartorio.py:1326-1330,1370`, `x_1_saida_c3.md:75`)

Descontada a fase de aquisição, sobram 112,53 s observados. O mensal representa 41,8% desse saldo e o cartório 27,1%. A distribuição correspondente em produção está [nao verificado]. (`x_1_saida_c3.md:75`)

### Próxima medida — v4

- Registrar PID da conexão, `pg_blocking_pids`, `wait_event_type` e `wait_event` durante cada aquisição lenta. Sítio: `app/folha/export.py:612`.
- Reproduzir os limites reais das transações e separar aquisição, posse, commit e callback. Sítios: `app/ponto/services/cartorio.py:1064-1068`, `app/ponto/services/fechamento.py:2254-2263`.
- Recuperar o estrato das 70 lentas e usar fotografia anterior verificável. (`x_1_saida_c3.md:4,79`)
- Publicar agregados por estado, fase e empresa, com percentis e recusas discriminadas. (`x_1_saida_c3.md:74-78`)

### ENTRADA-DE-OBRA

| Pergunta | Parecer |
|---|---|
| **Já faz?** | Calcula e deduplica por competência. O mensal continua na pilha síncrona do `on_commit`. `app/ponto/services/fechamento.py:2178-2216` |
| **Quanto afeta?** | Universo de 355 colaboradores em um dia, com 68 batidas medidas de 65 colaboradores distintos e 10 lentas na reprodução. Alcance em produção [nao verificado]. `x_1_saida_c3.md:4-75` |
| **Cabe na origem?** | O desacoplamento cabe na porta do evento mensal. O problema é estrutural, de execução e serialização. `app/ponto/registro_batida.py:254-262`, `CLAUDE.md:233-238` |

**Cura candidata:** Transactional Outbox (`O-OUTBOX`), já prevista especificamente para esta obra no `app/docs/BACKLOG.md:819` e no `app/docs/GLOSSARIO.md:17`.

Existe infraestrutura reaproveitável, inclusive um pedido de recálculo persistente para regeneração e sua execução pelo consumidor. (`app/escala/models.py:2008-2009`, `app/chamados/reconciliador.py:1635-1660`)

A cura deve passar pelo contrato de entrada do padrão, com custo antes/depois e prova de vazão. (`app/docs/PLANO-PADROES.md:15-22`)

**Decisão: medir novamente antes de abrir construtor.** O mensal inline é comprovado, mas ainda falta identificar quem ou o que consome os segundos da aquisição SQL. (`app/folha/export.py:612`, `x_1_saida_c3.md:75`)

## 17/12 23:20 · sessao e3565db52940 · UI-SETAS-CLASSE · construtor · origem=Code

**s11 entregue.** O [novo teste](folha/tests/test_volta_do_fechamento.py:275) percorre ambas as setas sem empresa selecionada e confere a volta ao Retrato com os filtros originais.

| Mutante | RED esperado |
|---|---|
| [s11_m_seta_ant.diff](s11_m_seta_ant.diff:7) | Seta anterior, 08/2025 |
| [s11_m_seta_prox.diff](s11_m_seta_prox.diff:7) | Seta próxima, 10/2025 |

Ambos devem falhar na asserção `len(hrefs) == 1`, pela ausência do link `Voltar`. `app/folha/tests/test_volta_do_fechamento.py:89`.

O [r.md](r.md:1) contém a justificativa dos REDs e registra os dois itens mantidos na fila.

Sintaxe e diffs conferidos. Suíte e execução dos mutantes **[nao verificado]**, pendentes de certificação pelo Code. [nao verificado]

## 17/12 23:17 · sessao 90b11c9bbd6c · UI-SETAS-CLASSE · verificador · origem=Code

RESUMO: bloqueia 1 | fila 6 | proximo: completar a prova da heranca nas setas sem empresa | onde: app/templates/ponto/fechamento.html:39

## BLOQUEIO

1. **A herança da origem nas setas de competência ainda tem um ramo sem prova.** O teste troca competência com empresa selecionada. O caso de todas as empresas confere a volta imediata do Retrato, sem trocar competência. Um mutante que retire `herdar=True` exclusivamente das linhas 39 ou 40 perderá a origem nesse percurso, sem atingir as asserções atuais. Falta percorrer ambas as setas sem empresa e seguir a volta. Resultado integrado desse mutante [nao verificado]. `app/templates/ponto/fechamento.html:35-40`, `app/folha/tests/test_volta_do_fechamento.py:164`, `app/folha/tests/test_volta_do_fechamento.py:250`

O primeiro bloqueio da s9 está curado. O segundo avançou com as provas do trio do POST e os mutantes descritos, mas permanece incompleto pelo ramo acima. `app/core/respostas.py:115`, `app/folha/tests/test_volta_do_fechamento.py:116`

## 1. Redução e restos

A redução determinada no x_4 foi cumprida no código.

- `_selecao_competencia`, `periodo_escolhido` e o contexto de pré-seleção das duas telas desapareceram. `app/folha/views.py:86`, `app/folha/views.py:433`, `app/templates/folha/index.html:19`
- `origem_fechamento` permanece legitimamente no Retrato, com escritor e leitor. `app/folha/views_retrato.py:343`, `app/templates/folha/_retrato_barra.html:93`
- O `empresa_id` conferido no teste pertence ao Fechamento. O trio da Prévia pertence à ida e ao formulário do TXT. Os filtros já presentes na URL do pai são preservados na volta. `app/folha/tests/test_volta_do_fechamento.py:204`, `app/folha/tests/test_volta_do_fechamento.py:208`, `app/folha/tests/test_volta_do_fechamento.py:271`
- A lista legada do DP ficou fora do diff. A rota efetivamente utilizada renderiza `matriz_dp.html`. `app/holerite/views.py:95`

## 2. Folha, Exportar e TXT

**Equivalência com a main do x_1 confirmada por leitura estática**, considerando 25/12/2026.

| GET de entrada | Empresa inicial | Mês/ano inicial |
|---|---|---|
| Vazio | Vazia | 12/2026 |
| Só empresa | Vazia | 12/2026 |
| Só mês ou só ano | Vazia | 12/2026 |
| Empresa e metade do período | Vazia | 12/2026 |
| Par completo, com ou sem empresa | Vazia | 12/2026 |
| Empresa inválida | Vazia | 12/2026 |

As duas views ignoram o GET para o preenchimento inicial. Os templates consomem o mês e ano civis. `app/folha/views.py:92`, `app/folha/views.py:444`, `app/templates/folha/index.html:75`, `app/templates/folha/exportar.html:26`

O formulário da Folha conserva o trio dos seletores. A Prévia conserva os três campos ocultos derivados do GET efetivamente recebido. Para um mesmo POST, permanecem os saneadores, a recusa de campos inválidos, a consulta da empresa e o portão de exportação. `app/templates/folha/index.html:76`, `app/folha/views.py:306`, `app/folha/views.py:419`, `app/folha/views.py:104`

A s10 passou a conferir os valores dentro dos formulários por cardinalidade. A geração efetiva do TXT em produção fica [nao verificado]. `app/folha/tests/test_volta_do_fechamento.py:116`, `app/folha/tests/test_volta_do_fechamento.py:204`

## 3. Folha → Fechamento → Folha

Em 25/12/2026, com E representando uma empresa visível, a tabela resulta da leitura do atalho e do juiz da competência. Toda ida leva o envelope com destino `/folha/`. `app/templates/folha/index.html:17`, `app/templates/folha/index.html:38`, `app/ponto/views.py:1128`, `app/ponto/janelas.py:36`

| Entrada ou ação | Ida sem JS | Ida com JS | Volta |
|---|---|---|---|
| Qualquer GET da tabela anterior, sem alterar seletores | 01/2027 | 01/2027 | Folha limpa |
| Escolhe E | 01/2027 | E, 12/2026 | Folha limpa |
| Altera período com E | 01/2027 | E, 08/2025 | Folha limpa |
| Limpa E | 01/2027 | 01/2027 | Folha limpa |
| Altera período sem E | 01/2027 | 01/2027 | Folha limpa |
| Reescolhe E | 01/2027 | E, 07/2024 | Folha limpa |

A volta limpa significa empresa vazia e período civil 12/2026. A sequência JS agora inclui a reescolha e confere a seta e a página reaberta em cada etapa. Sem JS, o servidor fornece sempre o mesmo `href` inicial. `app/core/tests/test_setas_voltar_origem.py:149`, `app/core/tests/test_setas_voltar_origem.py:207`, `app/core/tests/test_setas_voltar_origem.py:226`

## 4. Juiz do destino

**O defeito funcional da s9 está curado.** A checagem alcança a query efetiva depois da mescla e o caminho sem mescla. O padrão devolvido também passa pela mesma condição. `app/core/respostas.py:93-119`

| Último `partial` efetivo | Resultado |
|---|---|
| Ausente ou vazio | Preserva destino |
| `0`, `1` ou outro texto preenchido | Usa padrão permitido |
| Padrão também com valor preenchido | `/` |
| Repetido | Decide pelo último valor |

A precedência de `filtros` sobre a query original coincide com o consumo da Busca. As chamadas sem `recusar_fragmento` conservam o retorno cedo e a mescla da main. `app/core/respostas.py:73`, `app/core/respostas.py:94`, `app/core/respostas.py:100`, `app/holerite/views.py:1136`

Destino externo direto é recusado pelo juiz existente. Autorretorno interno continua possível no juiz genérico. O mapa do Holerite exclui o próprio visualizador. Laço automático nos percursos fornecidos [nao verificado]. `app/core/respostas.py:51`, `app/holerite/views.py:1345`

## 5. Holerite por perfil

| Perfil admitido | Destinos acessíveis |
|---|---|
| Titular sem `ver_folha` | Meus |
| Titular com `ver_folha` | Meus, Matriz, Busca inteira |
| Gestor sem cadastro de colaborador | Matriz, Busca inteira |
| Gestor com cadastro de colaborador | Meus, Matriz, Busca inteira |

As condições do mapa correspondem às guardas das três views. A abertura sem titularidade e sem `ver_folha` recebe 404. A origem inválida cai em Meus para documento próprio e Matriz para documento alheio. `app/holerite/views.py:51`, `app/holerite/views.py:1110`, `app/holerite/views.py:1218`, `app/holerite/views.py:1236`, `app/holerite/views.py:1340`

Busca inteira, busca parcial e célula têm provas de `href` de volta. Há provas adicionais que seguem os destinos, conferem filtros, permissões e a casca app simulada. Aparelho real [nao verificado]. `app/core/tests/test_setas_voltar_origem.py:326`, `app/core/tests/test_setas_voltar_origem.py:354`, `app/core/tests/test_setas_voltar_origem.py:397`, `app/core/tests/test_setas_voltar_origem.py:421`

## 6. Asserções, REDs e mutantes

| Percurso | Asserção que acusa a perda |
|---|---|
| Padrão com fragmento | Igualdade com `/` ou padrão inteiro. `app/core/tests/test_destino_volta.py:47` |
| Folha sem JS e com JS | Envelope, competência, seta e reabertura. `app/core/tests/test_setas_voltar_origem.py:149`, `:226` |
| Histórico | Destino, HTTP 200 e template por permissão. `app/core/tests/test_setas_voltar_origem.py:237` |
| Inteligência, alerta e tabela | URL filtrada exata em cada subcaso. `app/core/tests/test_setas_voltar_origem.py:266`, `:281` |
| Retrato inteiro e OOB | Volta ao template inteiro e filtros exatos. `app/folha/tests/test_volta_do_fechamento.py:148`, `:164` |
| Prévia e Raio-X | Trio na ida e URL do pai na volta. `app/folha/tests/test_volta_do_fechamento.py:195`, `:219`, `:227` |
| Holerite | `href` exato, acesso ao destino e `partial` efetivo. `app/core/tests/test_setas_voltar_origem.py:310`, `:372` |

O x_9 fornecido registra 3.440 testes verdes e quatro falhas no teste do padrão. A causa detalhada dessas falhas, a execução dos demais mutantes do x_7 e a vinculação da suíte ao hash solicitado ficam [nao verificado]. [nao verificado]

**Mutantes adicionais que faltam conferir:**

- Retirar herança de cada seta exclusivamente no ramo sem empresa. É o bloqueio acima. `app/templates/ponto/fechamento.html:39`
- Acrescentar um campo de texto com `name="mes"` ao formulário do TXT. O leitor novo captura somente `select` e `input hidden`, permitindo que esse controle adicional escape da comparação de cardinalidade. `app/folha/tests/test_volta_do_fechamento.py:36`, `app/folha/tests/test_volta_do_fechamento.py:116`
- Acrescentar um segundo atalho ao Fechamento, com outro rótulo, apenas no parcial do Retrato. A contagem de rotas renderizadas cobre a página inicial. O parcial verifica o atalho por rótulo. `app/folha/tests/test_o48_passo6_menu_abre_o_retrato.py:369`, `app/folha/tests/test_o48_passo6_menu_abre_o_retrato.py:374`

**Houve estreitamento além da pré-seleção.** O leitor estrutural O48 passou de rota para rótulo. A checagem renderizada compensa essa mudança no caso completo exercitado. No parcial falta a contagem equivalente. `app/folha/tests/test_o48_passo6_menu_abre_o_retrato.py:94`, `:219`, `:369`, `:374`

A caracterização dos seletores civis deve passar também na main. O selo de includes e o leitor de PDF têm contraexemplos próprios. `app/folha/tests/test_volta_do_fechamento.py:125`, `app/core/tests/test_setas_voltar_origem.py:48`, `app/holerite/tests/test_selo_ha_download_attachment.py:77`

## 7. Classes de regressão e leis de UI

- **Juiz duplicado.** A validação de destino continua concentrada em `destino_volta`. O Holerite consome o juiz e declara as permissões dos destinos. `app/core/respostas.py:80`, `app/holerite/views.py:1345`
- **Derivação paralela.** O Retrato reutiliza a mesma query do recorte para PDF, Raio-X e volta. A Folha reutiliza os valores dos seletores. `app/folha/views_retrato.py:321`, `app/templates/folha/index.html:25`
- **Relógio.** As duas views passaram a ler o instante civil uma vez cada, na borda. `app/folha/views.py:92`, `app/folha/views.py:444`
- **Selo sem mordida.** Existe a lacuna concreta descrita no bloqueio. `app/folha/tests/test_volta_do_fechamento.py:250`
- **Leis de UI.** Os PDFs tocados continuam consumindo o componente único de L9. A Busca repete a leitura de `partial` no template e na view, com semântica coincidente. Outra violação nova de L2 demonstrada [nao verificado]. `app/templates/holerite/_busca_resultado.html:7`, `:29`, `app/holerite/views.py:1136`, `app/templates/holerite/_celula_lista.html:148`

## FILA

1. Ausência de `Referer` válido cai no padrão Folha ou Matriz. `app/core/respostas.py:82`, `app/templates/holerite/_celula_lista.html:11`
2. O formulário Filtrar do Fechamento perde o envelope. `app/templates/ponto/fechamento.html:48`
3. L4 na exportação legada. Gerar TXT e Exportar aparecem para perfil de consulta. Exportar mantém a volta para Rubricas. `app/templates/folha/index.html:120`, `app/templates/ponto/fechamento.html:86`, `app/templates/folha/exportar.html:6`
4. Inteligência mantém interpolação de células em HTML, filtro de fim do período e permissão de Detalhe separada. `app/templates/inteligencia/index.html:255`, `:315`, `app/colaboradores/views.py:502`
5. Holerite recompõe a página pai. A reabertura do drawer, o PDF legado de Meus e os emojis permanecem na fila. `app/templates/holerite/matriz_dp.html:29`, `app/templates/holerite/meus.html:22`, `app/templates/folha/index.html:21`
6. K8 permanece aberto. A escolha manual da empresa envia o período civil exibido, conforme a main. `app/core/juizes.py:837`, `app/folha/views.py:92`, `app/templates/folha/index.html:38`

**Identidade e limite da verificação.** Os 18 hashes de conteúdo dos arquivos alterados coincidem com os identificadores finais do x_1. A identidade Git do commit fica [nao verificado]. A verificação foi em somente leitura. Três janelas de leitura excederam aproximadamente 120 linhas, em `app/folha/tests/test_volta_do_fechamento.py:1`, `:143` e `app/core/tests/test_setas_voltar_origem.py:100`.

## 17/12 23:14 · sessao 63d8aea2a50f · PORTA-DO-EXPORT-SEM-BECO · construtor · origem=Code

RESUMO: verde 42 (local) | proximo: Code certificar RED e VOLTA | onde: app/ponto/tests/test_resolver_passa_na_frente.py:476

**Causa confirmada.** O parâmetro `apos_lavra` provocava um `TypeError` nas duas chamadas, deixando a lista vazia. `app/ponto/registro_batida.py:262-264`.

**Cura:** o dublê aceita o parâmetro nomeado e verifica a entrega de `relavrar_colaborador` nas duas batidas. Todas as asserções anteriores foram preservadas. A fronteira de importação também foi dublada para garantir o isolamento do teste. `app/ponto/tests/test_resolver_passa_na_frente.py:457-479`.

**RED-CERTO:** removi em memória `apos_lavra=relavrar_colaborador` da chamada. O teste falhou na nova asserção, recebendo `[None, None]`. `app/ponto/tests/test_resolver_passa_na_frente.py:476`.

**Censo:** nenhum outro dublê com a mesma assinatura antiga encontrado. Os vizinhos usam `Mock` ou já aceitam `apos_lavra`. `app/ponto/tests/test_resolver_f1a.py:79,268`, `app/ponto/tests/test_e4b_c5_sem_banco.py:990`, `app/ponto/tests/test_feriado_l097_c11.py:376`.

**FILA:** sim, em produção o `TypeError` também é engolido perante o chamador. Há emissão de `warning` com `exc_info=True`. Ocorrência efetiva em produção [nao verificado]. `app/ponto/registro_batida.py:244-251`.

Diagnóstico local com 42 testes aprovados. VOLTA pós-cura [nao verificado]. [nao verificado]

Diff de arquivo único, com a mensagem preparada para o commit pela porta, conforme a proibição inicial de executar `git commit`. [nao verificado]

LEI-AKITA: origem=app/ponto/registro_batida.py:264, testemunha=app/ponto/tests/test_resolver_passa_na_frente.py:476, RED=remover apos_lavra derruba a asserção, quem-mais-le=app/ponto/services/fechamento.py:2145, juizes novos=0, padrao=n/a (instrumento)

## 17/12 23:14 · sessao fee5fb75a010 · O317 · construtor · origem=Code

RESUMO: achado | proximo: Code certificar RED, mutantes e suite | onde: app/ponto/portas/regen_exportada.py:303

**B6 implementada.** A REGEN dá baixa no pedido coberto dentro da transação da lavra, utilizando o escritor único também chamado pelo consumidor. [celula.py:1516](ponto/portas/celula.py#L1516)

R5 conserva sua exigência de lavra única. R13 verifica a baixa anterior ao commit e a reapuração de um novo pedido após a alteração da CCT. [test_o317_b1_lavra_unica.py:568](chamados/tests/test_o317_b1_lavra_unica.py#L568)

O [r.md](/home/ronald/wt-codex-o317-225919/app/r.md) contém os seis mutantes, os REDs esperados e a linha LEI-AKITA.

Sintaxe e aplicabilidade dos diffs conferidas. Suite, RED efetivo e morte dos mutantes [nao verificado]. [nao verificado]

O commit fica para o Code, conforme a proibição expressa no brief. [nao verificado]

## 17/12 23:10 · sessao e0c73b0a8781 · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

RESUMO: achado | proximo: Code certificar recorte, mutantes e volta | onde: app/ponto/motor_calculo_v2.py:2059

### Quatro curas entregues

| Falha | Cura |
|---|---|
| Mypy | Dois dicionários anotados e `_intervalo_preparado` declarado `Optional`. `motor_calculo_v2.py:2767,2868,2922` |
| Juíza da escala | A geradora alimenta `vinculo_do_dia`, que decide sua vigência. Censo externo medido em zero. `motor_calculo_v2.py:2080` |
| Catraca | Registradas três funções legitimamente incorporadas pela c53. Composição de 54 para 57 funções, com contadores mantidos em 9 e 54. `core/tests/test_medida_turno_do_par.py:147` |
| API | Foto gravada de 11,0 para 10,0. A célula respondeu 11,0 na volta c56 devido ao desconto de 60 minutos. Preservadas as duas asserções exatas. `api/tests/test_espelho_app_fonte_e_geometria.py:96,121,124` |

A regra dos 240 minutos permanece idêntica à c56, conferida por AST. `ponto/motor_calculo_v2.py:2128`

### RED-CERTO

Sete testes passaram localmente com dublês, sem banco. O teste novo apresentou duas falhas na base e duas com o mutante que restaura a seleção direta da geradora, ambas por aceitar vínculo fora da vigência. `ponto/tests/test_intervalo_pre_assinalado.py:295`

**Mutante `c57_geradora_sem_juiza`:**

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2074,17 +2074,10 @@
             else:
                 celula = celulas.get((cid, dia))
             geradora = getattr(celula, 'escala_geradora_id', None)
             if geradora is not None:
-                # Alimenta a candidata nomeada pela célula, reaproveitando a que já veio na mão.
-                # A juíza decide se o carimbo vale para o dia, inclusive em vínculo hoje encerrado.
-                vinculo = vinculo_do_dia(
-                    cid, dia,
-                    [vinculo] if geradora == getattr(vinculo, 'pk', None) else (
-                        EscalaColaborador.objects.filter(colaborador_id=cid, pk=geradora)
-                        .select_related('tipo_escala')
-                    ),
-                    celulas={(cid, dia): celula},
+                vinculo = (
+                    EscalaColaborador.objects.filter(colaborador_id=cid, pk=geradora)
+                    .select_related('tipo_escala').first()
                 )
                 if vinculo is None:
                     raise ValueError(f'Vínculo gerador indisponível para a pausa de {cid} em {dia}.')
```

Mypy, execução Django da API, volta inteira e correspondência com a lista m01–m14 [nao verificado]. Os hunks dessa lista não vieram no anexo.

### Mensagem para o commit único pelo Code [nao verificado]

```text
INTERVALO-PRE-ASSINALADO-CONTRATO c57: cura os quatro vermelhos da volta c56

LEI-AKITA: origem=app/ponto/motor_calculo_v2.py::_cadastro_intervalo_da_jornada, testemunha=escala/alimentacao.py::vinculo_do_dia, RED=test_cadastro_da_pausa_obedece_ao_vinculo_julgado, quem-mais-le=test_contract_juiz_escala e test_medida_turno_do_par, juizes novos=0, padrao=Single Writer Principle
```

Patch entregue na cópia, sujeito à certificação do Code e à verificação final do Opus. Nenhum commit executado, conforme a restrição do construtor. [nao verificado]

## 17/12 23:04 · sessao b12e1cff6883 · PILHA-DA-BATIDA-RECALCULO-INLINE · leitura · origem=Code

RESUMO: achado | proximo: rodar decomp_c3 na sombra | onde: app/ponto/registro_batida.py:185-230

**Preparo:** a fotografia imediatamente anterior a cada batida está [nao verificado]. O `--rodar` utiliza a sombra existente (`bin/sombra.sh:618-628`). Os efeitos das batidas já estão materializados pelo núcleo, cartório e reconciliador (`app/ponto/signals.py:45-62,167-176,245-276`).

O preparo alternativo estaciona temporariamente a batida original em outro instante e a marca como retratada, mediante `update()` dentro do atomic. Preserva sua PK e a FK protegida. A mudança do instante é necessária porque a porta também deduplica batidas retratadas pela chave exata (`app/chamados/models.py:2957-2962`, `app/ponto/models.py:107-113`, `app/ponto/registro_batida.py:185-201`). A equivalência histórica desse preparo permanece [nao verificado].

**Porta real:** sim. O roteiro chama diretamente `registrar_batida`, a mesma função utilizada pela API (`app/api/views.py:658-674`, `app/ponto/registro_batida.py:171-230`). Os argumentos são recuperados da batida persistida. A correspondência integral com a requisição HTTP original está [nao verificado].

**Amostra:** a v1 abrangeu 15 e 16/12 e encontrou 70 medições lentas (`app/docs/RELATO.md:9556,9590,9592`). A lista integral está [nao verificado]. O roteiro procura `/sombra/x_1_fases.tsv` e aceita também `/sombra/decomp_c3_lentas.json`, contendo uma lista de IDs internos ou um objeto com `lentas`, `medicoes_lentas` e, opcionalmente, `rapidas`. Na ausência desses dados, utiliza os três IDs recuperáveis e declara a cobertura incompleta. O diretório `/sombra` corresponde a `logs/sombra` (`bin/sombra.sh:182-192`).

A execução do roteiro abaixo, seu custo efetivo e o hash Git da cópia estão [nao verificado].

```python
# PILHA-DA-BATIDA-RECALCULO-INLINE
# decomp_c3.py
#
# Sombra exclusivamente. Uma transacao desfeita por medida.
# Executabilidade e duracao efetiva: [nao verificado].
#
# bin/sombra.sh:618-628
# bin/sombra.sh --rodar decomp_c3.py decomp_c3

import ast
import csv
import io
import os
import sys
import json
import math
import signal
import inspect
import logging
import django

from pathlib import Path
from collections import Counter, defaultdict
from contextlib import (
    contextmanager, ExitStack, redirect_stdout, redirect_stderr,
)
from datetime import date, datetime, time, timedelta
from functools import wraps, lru_cache
from time import perf_counter
from unittest.mock import patch
from zoneinfo import ZoneInfo

INICIO = perf_counter()
TETO = 1500
ATE_MEDIR = INICIO + 1470

from django.conf import settings
from django.db import connection, transaction

from colaboradores.models import Colaborador
from ponto.models import Batida, FechamentoMensal
from escala.models import CelulaDia, EventoCelula
from chamados.models import ChamadoColaborador, PerguntaDisputa

from ponto import registro_batida as registro, turnos, supra_juiz
from ponto.services import fechamento, dia_pago, cartorio, cluster_espurio
from ponto.services.efeito_mensal import EfeitoMensalDeUmDia
from ponto.portas import celula
from ponto.janelas import janela_fechamento
from ponto.management.commands.detectar_ausencias import Command
from escala import utils as escala_utils
from folha import export
from chamados.services import disputa_emissao, fabrica_da_celula
from chamados.services.trava_do_colaborador import _TravaDoColaborador
from chamados import push_utils, fcm_utils [nao verificado]

DIA = date(2026, 12, 16)
FUSO = ZoneInfo("America/Sao_Paulo")
NV = "[nao verificado]"
LIMIAR_S = 5.0

# app/docs/RELATO.md:9592
ESPERADAS_LENTAS_V1 = 70

# x_1 fornecido: x_1_fases.tsv:283,287,408.
# Disponibilidade da lista integral: [nao verificado].
CONHECIDAS_V1 = {183393, 183395, 183456}

TSV_V1 = Path("/sombra/x_1_fases.tsv")
MANIFESTO_V1 = Path("/sombra/decomp_c3_lentas.json")

# Referencia conservadora inicial, antes das medidas do novo preparo.
# x_1_saida_c2.md:78 (reproduzido no anexo x_3).
CUSTO_INICIAL_S = 1470.0927230808884 / 43
MAX_CONTROLES = 70

FASES = (
    "trava_empresa", "mensal", "dia_pago", "cartorio_celula",
    "emissao", "push_mock", "resto", [nao verificado]
)

ESTADOS_VALIDOS = {"ok", "recusa_oraculo"}
SENTINELAS = (export._TravaDaEntrega, _TravaDoColaborador)

SAIDA = sys.stdout
ATUAL = None
EMPRESAS = {}

TEMPLATE_RECUSA = (
    "dia_pago oraculo: lavratura falhou colab=%s "
    "%02d/%s total_recusas=%d motivo=%s"
)


class Prazo(BaseException):
    pass


class FalhaInstrumento(BaseException):
    def __init__(self, mensagem, original=None):
        super().__init__(mensagem)
        self.original = original


class ErroCallbackReal(Exception):
    def __init__(self, original):
        super().__init__("callback real propagou excecao")
        self.original = original


def expirar(*args):
    raise Prazo()


def conferir_prazo():
    if perf_counter() >= ATE_MEDIR:
        raise Prazo()


@contextmanager
def instrumentacao():
    try:
        yield
    except Exception as exc:
        raise FalhaInstrumento(
            "falha na instrumentacao", exc
        ) from exc


def serializar(valor):
    if isinstance(valor, (date, datetime)):
        return valor.isoformat()
    raise TypeError("tipo inesperado na saida JSON")


def emitir(tipo, **dados):
    print(json.dumps(
        {"registro": tipo, **dados},
        ensure_ascii=True,
        default=serializar,
    ), file=SAIDA, flush=True)


class Descarte(io.TextIOBase):
    def write(self, texto):
        return len(texto)


def caminho_fonte(arquivo):
    if arquivo == "<string>":
        return "decomp_c3.py"
    if arquivo.startswith("/app/"):
        return "app/" + arquivo[len("/app/"):]
    if "/site-packages/" in arquivo:
        return arquivo.split("/site-packages/", 1)[1]
    if arquivo.startswith("app/"):
        return arquivo
    return os.path.basename(arquivo)


def localizacao(exc):
    tb = exc.__traceback__
    ultimo = None

    while tb is not None:
        ultimo = tb
        tb = tb.tb_next

    if ultimo is None:
        return NV

    return (
        caminho_fonte(ultimo.tb_frame.f_code.co_filename)
        + ":" + str(ultimo.tb_lineno)
    )


def erro_seguro(exc):
    # Texto livre de excecoes pode conter nomes, documentos,
    # coordenadas ou representacoes de objetos do aplicativo.
    # app/ponto/models.py:115-116
    # app/ponto/services/fechamento.py:1533-1534

    if isinstance(exc, (FalhaInstrumento, ErroCallbackReal)):
        if exc.original is not None:
            return erro_seguro(exc.original)

    if isinstance(exc, FalhaInstrumento):
        mensagem = str(exc)
    elif isinstance(exc, Prazo):
        mensagem = "orcamento temporal atingido"
    elif type(exc).__name__ == "ProtectedError":
        mensagem = "referencia protegida impediu operacao"
    elif type(exc).__name__ == "IntegrityError":
        mensagem = "restricao de integridade"
    elif type(exc).__name__ == "OperationalError":
        mensagem = "falha operacional do banco"
    elif type(exc).__name__ == "TypeError":
        mensagem = "argumento ou tipo incompativel"
    else:
        mensagem = "[texto livre suprimido por privacidade]"

    return {
        "classe": type(exc).__name__,
        "mensagem": mensagem,
        "arquivo_linha": localizacao(exc),
    }


def recusa_segura(exc):
    # app/ponto/services/dia_pago.py:34-40,345-353
    # Extrai apenas os nomes declarados no codigo.
    # O texto livre original nunca sai na resposta.

    permitidos = set(dia_pago.CAMPOS_DIA)
    campos = None
    dia = None
    tb = exc.__traceback__

    while tb is not None:
        frame = tb.tb_frame

        if (
            frame.f_globals.get("__name__") == dia_pago.__name__
            and frame.f_code.co_name == "lavrar"
        ):
            valores = frame.f_locals.get("_sem_dono")
            data = frame.f_locals.get("_d")

            if isinstance(valores, (set, frozenset)):
                campos = sorted(valores & permitidos)

            if type(data) is date:
                dia = data.isoformat()

        tb = tb.tb_next

    # Alternativa para uma excecao sem traceback disponivel.
    if campos is None:
        marcador = " com campos sem dono declarado: "
        texto = str(exc)

        if texto.startswith("lavrar(rubricas=...): ") and marcador in texto:
            try:
                lista = ast.literal_eval(
                    texto.split(marcador, 1)[1]
                )
                if isinstance(lista, list):
                    campos = sorted(
                        x for x in lista
                        if isinstance(x, str) and x in permitidos
                    )
            except (ValueError, SyntaxError):
                pass

    return {
        "classe": "RecusaDeProcedencia",
        "mensagem": (
            "lavrar(rubricas=...): "
            + (dia or "[dia suprimido]")
            + " com campos sem dono declarado: "
            + (repr(campos) if campos is not None else NV)
        ),
        "campos_sem_dono": campos if campos is not None else NV,
        "arquivo_linha": "app/ponto/services/dia_pago.py:352",
        "captura": "app/ponto/services/fechamento.py:1510-1514",
    }


def exigir_sombra():
    # app/config/settings/sombra.py:47-63
    # app/ponto/registro_batida.py:458-470
    registro.exigir_banco_de_ensaio("decomp_c3")

    condicoes = (
        os.environ.get("DJANGO_SETTINGS_MODULE") == "config.settings.sombra"
        and settings.HASNER_SOMBRA
        and settings.BANCO_DE_ENSAIO
        and connection.settings_dict["NAME"] == "sombra"
        and connection.settings_dict["HOST"] == "sombra_db"
        and connection.schema_name == "juliani"
        and not connection.in_atomic_block
        and connection.get_autocommit()
        and not connection.run_on_commit
    )

    if not condicoes:
        raise FalhaInstrumento("guarda da sombra recusou o ensaio")

    with connection.cursor() as cursor:
        cursor.execute("SELECT current_database(), current_schema()")
        if cursor.fetchone() != ("sombra", "juliani"):
            raise FalhaInstrumento("banco ou schema inesperado")


def macro_fases(valores):
    return {
        "trava_empresa": valores.get("trava_empresa", 0),
        "mensal": valores.get("mensal", 0),
        "dia_pago": valores.get("dia_pago", 0),
        "cartorio_celula": valores.get("cartorio_celula", 0),
        "demais": sum(
            valores.get(f, 0)
            for f in ("emissao", "push_mock", "resto") [nao verificado]
        ),
    }


class Medidor:
    def __init__(self, cid=None):
        self.cid = cid
        self.segundos = Counter()
        self.queries = Counter()
        self.chamadas = Counter()
        self.pilha = []

        self.cartorio_exclusivo = Counter()
        self.cartorio_inclusivo = Counter()
        self.cartorio_queries = Counter()
        self.cartorio_chamadas = Counter()

        self.competencia = None
        self.competencias = []
        self.execucoes = Counter()
        self.eventos = []
        self.eventos_ato = []

        self.dias_salvamento = set()
        self.dias_cartorio = set()
        self.dias_ato = set()
        self.dias_cartorio_ato = set()

        self.travas = []
        self.sql_trava = []
        self.inicio_posse = {}
        self.escopos_mensais = []

        self.push = Counter() [nao verificado]
        self.erros = Counter()
        self.erros_registrados = []
        self.recusas = []
        self.avisos = 0

        self.callbacks = []
        self.callback_atual = None
        self.callbacks_restantes = 0
        self.callbacks_guardados_atomic = 0
        self.drenagem_completa = False

    @contextmanager
    def fase(self, nome, funcao=None):
        with instrumentacao():
            inicio = perf_counter()
            quadro = [nome, funcao, 0.0]
            competencia = self.competencia

            self.pilha.append(quadro)
            self.chamadas[nome] += 1

            if nome == "cartorio_celula":
                self.cartorio_chamadas[funcao] += 1

        try:
            yield
        finally:
            with instrumentacao():
                duracao = perf_counter() - inicio
                exclusivo = max(0.0, duracao - quadro[2])
                self.pilha.pop()
                self.segundos[nome] += exclusivo

                if nome == "cartorio_celula":
                    self.cartorio_exclusivo[funcao] += exclusivo
                    self.cartorio_inclusivo[funcao] += duracao

                if competencia is not None:
                    competencia["segundos_fases"][nome] += exclusivo

                if self.pilha:
                    self.pilha[-1][2] += duracao

    def executar_sql(self, execute, sql, params, many, context):
        conferir_prazo()

        with instrumentacao():
            fase, funcao, _ = (
                self.pilha[-1] if self.pilha
                else ("resto", None, 0)
            )

            self.queries[fase] += 1

            if fase == "cartorio_celula":
                self.cartorio_queries[funcao] += 1

            if self.competencia is not None:
                self.competencia["queries_fases"][fase] += 1

            # app/folha/export.py:612-613
            aquisicao = (
                fase == "trava_empresa"
                and "FOR NO KEY UPDATE" in str(sql).upper()
            )

            inicio = perf_counter()

        try:
            resultado = execute(sql, params, many, context)
        except Exception as exc:
            self.erros[type(exc).__name__] += 1
            raise

        if aquisicao:
            fim = perf_counter()
            self.sql_trava.append((fim - inicio, fim))

        return resultado

    def repeticoes(self):
        return [
            {
                "empresa_id": emp,
                "ano": ano,
                "mes": mes,
                "colaborador_id": cid,
                "execucoes": n,
            }
            for (emp, ano, mes, cid), n in self.execucoes.items()
            if n > 1
        ]

    def funcoes_cartorio(self):
        return [
            {
                "funcao": nome,
                "exclusivo_s": segundos,
                "inclusivo_s": self.cartorio_inclusivo[nome],
                "queries": self.cartorio_queries[nome],
                "chamadas": self.cartorio_chamadas[nome],
            }
            for nome, segundos in sorted(
                self.cartorio_exclusivo.items(),
                key=lambda item: (-item[1], item[0]),
            )
        ]

    def resultado(self):
        return {
            "total_s": sum(self.segundos.values()),
            "segundos_fases": {
                f: self.segundos[f] for f in FASES
            },
            "queries_fases": {
                f: self.queries[f] for f in FASES
            },
            "segundos_macro_fases": macro_fases(self.segundos),
            "queries_macro_fases": macro_fases(self.queries),
            "queries_total": sum(self.queries.values()),
            "chamadas_fases": dict(self.chamadas),

            "cartorio_funcoes": self.funcoes_cartorio(),
            "cartorio_exclusivos_conferem": math.isclose(
                sum(self.cartorio_exclusivo.values()),
                self.segundos["cartorio_celula"],
                abs_tol=0.000001,
            ),
            "cartorio_queries_conferem": (
                sum(self.cartorio_queries.values())
                == self.queries["cartorio_celula"]
            ),

            "competencias": self.competencias,
            "execucoes_mensais_por_competencia": [
                {
                    "empresa_id": emp,
                    "ano": ano,
                    "mes": mes,
                    "colaborador_id": cid,
                    "execucoes": n,
                }
                for (emp, ano, mes, cid), n in self.execucoes.items()
            ],
            "repeticoes_mensais": self.repeticoes(),
            "eventos_mensais": self.eventos,
            "eventos_ato": self.eventos_ato,
            "dias_julgados": len(self.dias_ato),
            "dias_julgados_cartorio": len(self.dias_cartorio_ato),

            "travas": self.travas,
            "escopos_mensais": self.escopos_mensais,
            "aquisicao_sql_empresa_s": sum(
                s for s, _ in self.sql_trava
            ),

            "push_mock": dict(self.push), [nao verificado]
            "erros": sum(self.erros.values()),
            "classes_erro": dict(self.erros),
            "erros_registrados": self.erros_registrados,
            "recusas_oraculo": self.recusas,
            "avisos": self.avisos,

            "callbacks": self.callbacks,
            "callbacks_total": len(self.callbacks),
            "callbacks_mensais": sum(
                c["mensal"] for c in self.callbacks
            ),
            "callbacks_restantes": self.callbacks_restantes,
            "callbacks_guardados_atomic": self.callbacks_guardados_atomic,
            "drenagem_completa": self.drenagem_completa,
        }


def cronometrar(funcao, fase, nome=None, somente_interno=False):
    @wraps(funcao)
    def executar(*args, **kwargs):
        m = ATUAL

        if m is None:
            return funcao(*args, **kwargs)

        if somente_interno and (
            not m.pilha or m.pilha[-1][0] != "cartorio_celula"
        ):
            return funcao(*args, **kwargs)

        with m.fase(fase, nome):
            return funcao(*args, **kwargs)

    return executar


def instalar_wraps(patches):
    def instalar(objeto, nome, fase, rotulo=None, interno=False):
        original = getattr(objeto, nome)

        patches.enter_context(patch.object(
            objeto, nome,
            cronometrar(original, fase, rotulo, interno),
        ))

    # app/folha/export.py:599-627
    original_trava = export.travar_entrega

    @wraps(original_trava)
    def travar_empresa(empresa_id):
        m = ATUAL
        if m is None:
            return original_trava(empresa_id)

        with instrumentacao():
            reentrada = empresa_id in export.entregas_travadas()
            indice = len(m.sql_trava)
            inicio = perf_counter()

        with m.fase("trava_empresa"):
            resultado = original_trava(empresa_id)

        with instrumentacao():
            fim = perf_counter()
            sqls = m.sql_trava[indice:]

            if not reentrada:
                m.inicio_posse[empresa_id] = (
                    sqls[-1][1] if sqls else fim
                )

            m.travas.append({
                "empresa_id": empresa_id,
                "reentrada": reentrada,
                "aquisicao_s": fim - inicio,
                "select_for_update_s": sum(s for s, _ in sqls),
                "selects": len(sqls),
            })

        return resultado

    patches.enter_context(patch.object(
        export, "travar_entrega", travar_empresa
    ))

    # app/ponto/services/fechamento.py:2243-2263
    original_escopo = fechamento._colaborador_do_evento_travado

    @contextmanager
    def escopo_mensal(cid):
        m = ATUAL
        inicio = perf_counter()
        indice = len(m.sql_trava) if m is not None else 0
        entrada = None

        try:
            with original_escopo(cid) as colab:
                entrada = perf_counter()
                EMPRESAS[colab.pk] = colab.empresa_id
                yield colab
        finally:
            if m is not None:
                fim = perf_counter()
                sqls = m.sql_trava[indice:]

                m.escopos_mensais.append({
                    "colaborador_id": cid,
                    "escopo_total_s": fim - inicio,
                    "posse_ate_sair_escopo_s": (
                        fim - sqls[0][1] if sqls else NV
                    ),
                    "depois_entrada_contexto_s": (
                        fim - entrada if entrada is not None else NV
                    ),
                })

    patches.enter_context(patch.object(
        fec

[truncado em 20000 de 71224 caracteres]

## 17/12 23:02 · sessao cdee66fa2987 · O122-ETAPA-2 · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED, m15 e suite | onde: app/escala/views.py:98

- **Cura aplicada.** A busca lê `rotulo_escala_texto(tipo)`. `app/escala/views.py:98`
- **RED escrito primeiro**, cobrindo lista, fragmento e JSON. `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:413`
- **Mutante m15** restaura `tipo.nome_canonico()`. A sonda em memória reproduziu o `IndexError`. `app/escala/models.py:434`
- A busca preserva dias e horários. O trecho contínuo `Equipe · Semanal` deixa de casar quando o rótulo passa a `Semanal · Equipe`. `app/core/templatetags/hasner_filters.py:218`
- A filha já utiliza o rótulo protegido na cópia c7. `app/templates/escala/_tipos_resultado.html:36`

O [r.md](./r.md) contém os diffs dos mutantes m15 e m09, a conferência textual e a mensagem de commit com LEI-AKITA.

Suíte Django e reaplicação integral de m01–m14 [nao verificado]. Commit reservado ao Code, conforme o brief. [nao verificado]

## 17/12 22:57 · sessao 2e3567b9d8c2 · O122-ETAPA-2 · leitura · origem=Code

RESUMO: achado | proximo: continuar | onde: app/escala/views.py:95

## 1. JÁ FAZ?

**A main já quebra para uma filha inválida. A c7 amplia o defeito para raízes, busca textual e JSON.**

- **Origem:** a main exige que o CSV semanal esteja preenchido, permitindo `'7'`. `nome_canonico()` chega a `_WD[7]` e lança `IndexError`. `app/escala/models.py:842` · `app/escala/models.py:434` · `app/escala/models.py:473`
- **Main, raiz:** o rótulo visual captura a exceção e apresenta o nome cadastrado ou a descrição. `app/templates/escala/tipos_lista.html:89` · `app/core/templatetags/hasner_filters.py:79`
- **Main, filha:** o atributo `data-nome` chama `f.nome_canonico` diretamente durante a renderização. O erro antecede o filtro `default` e o próprio gesto de busca. `app/templates/escala/tipos_lista.html:116`
- **Main, JSON:** consulta vínculos diretamente, sem chamar o nome canônico. `app/escala/views.py:134`
- **c7:** a busca textual chama o nome canônico de todo o catálogo, inclusive tipos sem uso. O JSON também passa pelo agrupador, avaliando os tipos presentes no recorte. Uma única raiz inválida pode derrubar a busca por outra escala válida. **Essa ampliação é regressão da obra.** `app/escala/views.py:95` · `app/escala/views.py:151` · `app/escala/views.py:277` (c7)

## 2. QUANTO AFETA?

**Quantidade atual de tipos com dias fora de 0..6: [nao verificado].** O x_4 registra cinco pessoas e cinco tipos com contagem alterada por outra medida da obra. `x_4_medida.txt:3`

Efeito direto do GET sobre a folha e exportação: **zero minutos por competência e zero gravações de folha**. Existência de dinheiro anteriormente exportado errado por esse cadastro [nao verificado]. `app/escala/views.py:190` · `app/escala/views.py:277` (c7)

**Sonda avulsa para o shell Django**, somente leitura. Conta separadamente o defeito cadastral e as exceções da função real, inclusive porque índices negativos podem produzir rótulos incorretos sem lançar exceção. Usa a mesma juíza diária da candidata para quantificar colaboradores vinculados. `app/escala/models.py:410` · `app/escala/models.py:434` · `app/escala/alimentacao.py:332`

```python
from django.utils import timezone
from colaboradores.models import Colaborador
from escala.models import TipoEscala
from escala.alimentacao import vinculos_do_dia_carregado

tipos = list(TipoEscala.objects.prefetch_related(
    'blocos_ciclo'
).order_by('pk'))

fora = set()
ilegiveis = set()
indexerror = set()
outros_erros = set()

for tipo in tipos:
    for trecho in (tipo.dias_trabalho_semana or '').split(','):
        if not trecho.strip():
            continue
        try:
            dia = int(trecho)
        except ValueError:
            ilegiveis.add(tipo.pk)
            continue
        if not 0 <= dia <= 6:
            fora.add(tipo.pk)

    try:
        tipo.nome_canonico()
    except IndexError:
        indexerror.add(tipo.pk)
    except Exception:
        outros_erros.add(tipo.pk)

vinculos = vinculos_do_dia_carregado(
    Colaborador.objects.values_list('pk', flat=True),
    timezone.localdate(),
)

erros = indexerror | outros_erros

def resumo(ids):
    return {
        'total': len(ids),
        'ids': sorted(ids),
        'colabs_hoje': sum(
            v is not None and v.tipo_escala_id in ids
            for v in vinculos.values()
        ),
    }

print({
    'total_catalogo': len(tipos),
    'dias_fora_0_6': resumo(fora),
    'csv_ilegivel': resumo(ilegiveis),
    'nome_canonico_indexerror': resumo(indexerror),
    'nome_canonico_outros_erros': resumo(outros_erros),
    'nome_canonico_erros_total': resumo(erros),
    'erros_em_raizes': resumo({
        t.pk for t in tipos
        if t.pk in erros and t.template_pai_id is None
    }),
})
```

Resultado da execução [nao verificado].

## 3. DECIDIDO PELA LEI 7b: continuar | contestavel

O PRINCÍPIO bloqueia regressões criadas pela volta e determina que dúvida bloqueia. A MENOS-E-MAIS exige trava na origem e aviso simples. A c7 já acrescentou essa validação cadastral. `CLAUDE.md:162` · `CLAUDE.md:167` · `CLAUDE.md:175` · `app/escala/models.py:837` (c7)

O aval LACO-MEDE-IMPACTO exige medida real antes de aplicar o corte de menos de dez colaboradores. A exposição específica continua [nao verificado]. Portanto, cabe a cura local na c8. `app/docs/CORTES.md:706` · `CLAUDE.md:233`

**Se a sonda retornar zero**, e estiver demonstrada a ausência de produtor nas portas pertinentes da candidata, o caso cai em saldo pela exceção expressa do PRINCÍPIO. Zero isoladamente, com dúvida remanescente sobre a produção do cadastro inválido, ainda bloqueia. Os cadastros defeituosos eventualmente encontrados pertencem à lista do admin pela L-099. `CLAUDE.md:166` · `app/docs/LEIS.md:124`

## 4. Cura de uma linha

**Existe.** Substituir `tipo.nome_canonico()` por `rotulo_escala_texto(tipo)` em `_texto_busca_tipo`, com o respectivo import. Esse leitor existente já usa as mesmas partes do rótulo visual e captura a exceção, recorrendo ao nome cadastrado ou à descrição. A substituição alcança lista, fragmento e JSON pelo agrupador compartilhado. `app/core/templatetags/hasner_filters.py:209` · `app/escala/views.py:95` · `app/escala/views.py:151` · `app/escala/views.py:277` (c7)

A cura conserva a validação na origem e dispensa mecanismo novo. Sua execução e os selos da c8 estão [nao verificado].

Conferência exclusivamente em leitura. Identidade independente do HEAD [nao verificado].

## 17/12 22:56 · sessao 78ca6ecd7c49 · - · - · origem=Ronald (tmux)

- A recusa do oráculo deve ser identificada no registro específico de `fechamento.py:1510-1514`, verificando `RecusaDeProcedencia` no argumento da mensagem. A lista de campos pode ser extraída de `_sem_dono` em `dia_pago.py:349-353`, validada contra `CAMPOS_DIA` em `dia_pago.py:34-40`. O mensal continua em `fechamento.py:1522-1527`.
- As subfases do cartório devem usar tempos exclusivos na mesma pilha de fases da v2. Instrumentar `julgar_celula`, `julgar_colab`, `_julgar_colab_corpo`, `chamados_que_falam_de_batida`, `ata_do_dia`, `lampadas_do_dia`, `impressao_insumos`, `dispensar_por_ausencia`, `insumos_da_ata`, `_reescrita_da_folga_cobrada` e `aplicar_precedencia_na_celula`. (`app/ponto/services/cartorio.py:2397,1006,1271,133,763,630,500,851,888,2506,2372`).
- Convém medir também montagem de grade, classificação, carregamento de cadastro, encerramentos, fábrica e reconciliação de cluster, quando chamadas dentro da fase cartório. (`app/ponto/services/cartorio.py:1160-1172,1318,1329,1370-1374`).
- Os aliases importados estaticamente para `carimbar` e `carimbar_precedencia` exigem instrumentação nas duas referências, com o mesmo nome de função no agregado. (`app/ponto/services/cartorio.py:32`, `app/ponto/portas/celula.py:1786,1810`).
- O callback `julgar_apos_commit` possui guarda explícita contra execução no atomic. Conservar a indicação de drenagem parcial quando aparecer. (`app/ponto/services/cartorio.py:2429-2435`).
- O runner executa a sonda com `exec(open(...).read())`. Mapear `<string>` do traceback para `decomp_c3.py`. (`bin/sombra.sh:618-627`).

Execução da proposta [nao verificado]. Nenhum arquivo alterado.

## 17/12 22:56 · sessao 4d8887aa4b6a · - · - · origem=Ronald (tmux)

- A porta real é `registrar_batida` (`app/ponto/registro_batida.py:171-230`), chamada pela API em `app/api/views.py:658-674`. A reprodução dos argumentos originais HTTP permanece [nao verificado].
- O preparo alternativo consiste em carregar a batida original, reservar um timestamp anterior ao mínimo daquele colaborador por três dias e executar `QuerySet.update(timestamp=..., retratada_em=b.timestamp, aprovada=False)`, preservando a PK e as FKs, dentro do atomic. Retratar isoladamente não permite recriação, pois a porta deduplica pela chave exata independentemente da retratação (`app/ponto/registro_batida.py:185-201`, `app/ponto/models.py:107-113`). A execução do preparo permanece [nao verificado].
- A equivalência à fotografia anterior não pode ser demonstrada. Existem efeitos persistidos anteriormente pelos receivers (`app/ponto/signals.py:45-62,167-176,245-276`) e relações de episódio que permanecem vinculadas à PK original (`app/chamados/models.py:2957-2962`). O roteiro deve registrar a aproximação e seu limite.
- O timestamp de estacionamento deve evitar expansão excessiva do histórico, pois as marcas cruas reapresentam retratadas e podem ampliar a carga temporal (`app/ponto/turnos.py:3117-3137,3185-3225,3239-3243`).
- `--rodar` executa o roteiro no banco sombra existente após importar a lavra atual, conforme `bin/sombra.sh:136-167,618-627`. Uma fotografia imediatamente anterior a cada batida permanece [nao verificado].

## 17/12 22:55 · sessao 5bb073a91f20 · - · - · origem=Ronald (tmux)

- V1 mediu o conjunto de 15–16/12 e encontrou 70 medidas lentas. Inclua prioritariamente os IDs de ambos os dias, com controles exclusivamente de 16/12. `app/docs/RELATO.md:9556,9590,9592`.
- A lista integral e o cabeçalho de `x_1_fases.tsv` estão [nao verificado]. Os três IDs recuperáveis são 183393, 183395 e 183456, citados no anexo x_1. Aceitar manifesto de IDs internos em `/sombra/decomp_c3_lentas.json`, registrar explicitamente a cobertura incompleta quando ausente.
- `bin/sombra.sh:618-628` executa o script em `logs/sombra/`, montado em `/sombra` conforme `bin/sombra.sh:182-192`. O mecanismo disponível restaura o dump atual ou último backup, sem fotografia individual por batida. `bin/sombra.sh:327-351`.
- Estimar capacidade após piloto contabilizando preparo, porta, drenagem, rollback e atributos. Priorizar todas as lentas e selecionar controles cada k-ésima posição por `criado_em,pk`, com teto de 1470 segundos e reserva de 30 segundos. O custo integral do novo preparo permanece [nao verificado].

## 17/12 22:55 · sessao f9df1d16322b · MOTOR-LE-O-TURNO · construtor · origem=Code

RESUMO: achado | proximo: cadeia t5 | onde: app/ponto/tests/test_teto_vira_aviso.py:84

As quatro falhas eram de fixture.

- **Comercial:** corrigi o cadastro dominical e a geração do DNA pelo produtor real. [test_teto_vira_aviso.py:191](/home/ronald/wt-codex-motor-le-o-turno-224710/app/ponto/tests/test_teto_vira_aviso.py:191)
- **O95:** a batida posterior era absorvida como volta de pausa. Corrigi seu horário para exercitar o fecho de 26 h. Ambos os subtestes passaram no ensaio isolado. [test_teto_vira_aviso.py:84](/home/ronald/wt-codex-motor-le-o-turno-224710/app/ponto/tests/test_teto_vira_aviso.py:84)

**Entrega:** [r.md](/home/ronald/wt-codex-motor-le-o-turno-224710/app/r.md), com causas, evidências, três mutantes aplicáveis e mensagem de commit LEI-AKITA. As 43 asserções foram preservadas. [r.md:17](/home/ronald/wt-codex-motor-le-o-turno-224710/app/r.md:17) [nao verificado]

Django integrado e execução dos M1–M12 herdados [nao verificado].

O diff está na cópia. O commit ficou pendente pela proibição expressa de `git commit` e escrita em `.git*`. [nao verificado]

## 17/12 22:54 · sessao bbbd4b70a073 · O122-ETAPA-2 · verificador · origem=Code

RESUMO: bloqueia 1 | fila 8 | proximo: proteger a busca textual contra cadastro legado inválido e selar as três leituras | onde: app/escala/views.py:95

## BLOQUEIO

**A c7 resolveu integralmente o bloqueio específico da c6.** Resta uma regressão da obra diante de cadastro legado. `app/escala/views.py:130` · `app/escala/models.py:433`

Uma escala semanal antiga com `dias_trabalho_semana='7'` e horário de 08:00 a 12:00 fornece um contraexemplo:

- A validação anterior permitia esse CSV preenchido. A nova validação impede sua gravação, mas os registros anteriores continuam possíveis. `x_1_diff.txt:7` · `app/escala/models.py:837`
- A busca textual chama `nome_canonico()` de todo o catálogo, que tenta acessar `_WD[7]` e lança `IndexError`. Uma escala inválida pode derrubar a busca por outra escala válida. `app/escala/views.py:151` · `app/escala/models.py:433` · `app/escala/models.py:471`
- O JSON também passou a ter esse caminho de erro. O rótulo visual da base já possuía tratamento de exceção para cadastro ilegível. Portanto, existe regressão de leitura além do defeito cadastral preexistente. `app/escala/views.py:277` · `app/core/templatetags/hasner_filters.py:79` · `x_1_diff.txt:1`

O mutante m13 registra inclusive um erro no teste que aceita uma escala válida e tenta buscar depois da gravação inválida. O traceback completo e a existência desse cadastro na frota estão [nao verificado]. `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:376` · `x_9_red.txt:53`

## Conferência específica da c7

| Pergunta | Veredito |
|---|---|
| Exclusão concorrente com texto | Curada. O tipo ausente sai da população antes da montagem de `textos`. `app/escala/views.py:130` |
| Painel do tipo excluído | Curado. O grupo ausente jamais chega a `por_id[pk]`. `app/escala/views.py:132` · `app/escala/views.py:203` |
| Total sem busca | Curado. `total`, `uso` e painel derivam da população já filtrada. `app/escala/views.py:162` · `app/escala/views.py:200` |
| Catálogo avaliado duas vezes | Uma avaliação SQL. As iterações posteriores reutilizam o cache do mesmo `QuerySet`. `app/escala/views.py:131` · `app/escala/views.py:194` |
| Consulta adicional | Zero introduzidas pela c7. `app/escala/views.py:130` |
| Criação concorrente | Continua protegida pela avaliação do catálogo depois dos vínculos. `app/escala/views.py:116` · `app/escala/views.py:131` |
| JSON fora do filtro do catálogo | Continua usando os tipos carregados pelos próprios vínculos. Pode devolver o retrato anterior à exclusão numa requisição concorrente. Comportamento preservado pelo brief. `app/escala/views.py:140` · `app/escala/views.py:277` |
| Praça e posto sem pessoa | Possível. Os mapas de opções são montados antes da retirada da pessoa. Se ela era a única daquele posto e praça, ambos continuam oferecidos com zero pessoas. **FILA 7.** `app/escala/views.py:117` · `app/escala/views.py:132` · `app/escala/views.py:162` |

Uma eventual exclusão do posto entre as leituras também produziria `KeyError` em `postos[vinculo.posto_id]`. Contudo, o posto tem referências protegidas e seu admin é somente leitura. Porta normal que permita concretizar essa exclusão [nao verificado]. `app/escala/views.py:125` · `app/escala/models.py:1009` · `app/colaboradores/admin.py:33` · `app/core/admin.py:65`

## Conferência dos 11 pontos

**1. Escritores e leitores.** `_pessoas_por_tipo` produz os grupos em memória. A lista deriva `uso`, o fragmento reutiliza a lista e o JSON serializa o mesmo agrupador. O painel lê `grupos_painel`. A lixeira lê `editavel`, `tem_vinculo` e `tem_filha`. A exclusão efetiva reconsulta as referências e grava por `excluir_tipo()`. Permanecem duas contagens cadastrais na exclusão e uma consulta de vigência no quadro DP, para perguntas distintas do uso diário. `app/escala/views.py:158` · `app/escala/views.py:194` · `app/escala/views.py:262` · `app/escala/views.py:275` · `app/escala/views.py:317` · `app/escala/services/cadastro_tipo.py:415` · `app/templates/escala/_tipos_resultado.html:49`

**2. Universo de pessoas.**

| Caso | Resultado |
|---|---|
| Desligado ou afastado | Conta se a juíza ainda devolver vínculo para o dia. `app/escala/views.py:115` |
| Sem vínculo decidido | Fica fora. `app/escala/views.py:123` |
| Dois vínculos sem geradora | Vence o maior par `(ativa, data_inicio)` entre os vigentes. `app/escala/alimentacao.py:294` |
| Célula com geradora de outro tipo | Conta na escala da geradora válida. `app/escala/alimentacao.py:281` |
| Geradora de outra pessoa | Fica fora, mesmo havendo vínculo concorrente. `app/escala/alimentacao.py:150` · `app/escala/alimentacao.py:290` |
| Futuro ou encerrado antes de hoje | Fica fora, inclusive se apontado pela célula. `app/escala/alimentacao.py:292` |
| Encerrado hoje | Conta, pois o fim é inclusivo. `app/escala/alimentacao.py:224` |

O desligamento fecha vínculos ativos já iniciados e preserva os futuros existentes para correção cadastral. `app/colaboradores/services/desligamento.py:185` · `app/colaboradores/services/vinculo.py:853`

**3. Filtro.** Praça E posto do vínculo decidido E `q`. Posto inválido resulta em zero pessoas. Espaços são descartados, aspas são literais e a querystring é codificada. O texto usa trecho contínuo em maiúsculas, preservando acentos. A busca antiga dobrava acentos e aceitava termos separados. A busca de um ou dois dígitos até 23 continua usando a faixa da hora inicial, conforme a decisão da c3. `app/core/filtro.py:68` · `app/core/filtro.py:181` · `app/core/filtro.py:200` · `app/core/filtro.py:208` · `app/escala/views.py:100` · `app/static/js/hasner-filter.js:4`

**4. Partial compartilhado.** Três consumidores encontrados:

- Plano de Escalas — `app/templates/escala/tipos_lista.html:71`
- Drawer do Holerite — `app/templates/holerite/_drawer_celula.html:49`
- Retrato da Folha — `app/templates/folha/retrato_folha.html:50`

Somente o Plano fornece as novas chaves. As demais telas seguem com faixa, escala, rótulo e placeholder padrão. Comparação do HTML renderizado [nao verificado]. `app/templates/core/_filtro_universal.html:22` · `app/templates/core/_filtro_campos.html:56` · `app/templates/core/_filtro_campos.html:91` · `app/escala/views.py:229`

**5. JS e IDs retirados.** A busca na árvore não encontrou outro leitor executável das funções removidas. Os testes anteriores que usam `form-raiz-*` e `filho-row-*` continuam atendidos. A memória dos grupos e a busca por horário permanecem. Desapareceram a busca dentro do grupo, a dica visível de horários e o clique genérico na linha. A retirada da busca interna foi expressamente decidida na c3. `app/escala/tests/test_ui_editar_raiz.py:30` · `app/escala/tests/test_o74_pilula_le_desenho.py:27` · `app/templates/escala/tipos_lista.html:89` · `app/templates/escala/_tipos_resultado.html:31` · `x_2_brief.md:20`

**6. Gestos.** O contador tem prova em Chromium de preservação dos grupos, inclusive antes do *settle*. Lápis e `+` dentro do `summary` interrompem a propagação. A lixeira fica fora do `summary`. Sem JS, `details` funciona nativamente, contador e lápis navegam pelo `href`, `+` fica inerte e a lixeira navega diretamente ao GET de exclusão. Prova em navegador dos gestos sem JS, lápis, `+` e lixeira [nao verificado]. `app/templates/escala/_tipos_resultado.html:7` · `app/templates/escala/_tipos_resultado.html:20` · `app/templates/escala/_tipos_resultado.html:27` · `app/templates/escala/_tipos_resultado.html:50` · `app/escala/tests/test_o122_etapa2_clique.py:194`

**7. Permissão e dados pessoais.** Para autenticado sem `ver_escalas`, lista e JSON comuns recusam com 302, fragmento com 204 e aviso. O JSON acrescenta o posto do vínculo. O painel entrega ID, nome, matrícula, empresa e posto. O CPF cadastrado serve à busca, podendo o valor digitado em `q` reaparecer no campo, chip e URL. `app/escala/views.py:187` · `app/escala/views.py:274` · `app/colaboradores/mixins.py:334` · `app/core/respostas.py:159` · `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:532` · `app/templates/core/_filtro_campos.html:107`

**8. Custo e ciclo.**

| Leitura | Consultas de dados, fora da casca |
|---|---:|
| Lista ou fragmento | Até 7 |
| Lista DP | Até 8 |
| JSON | Até 5 |
| JSON textual | Até 6 |

Os tetos vêm do carregamento em lote e dos testes de crescimento. A memória cresce linearmente com colaboradores, células do dia, vínculos candidatos, postos, tipos e blocos. Mesmo o JSON de um tipo carrega toda a população. SQL efetivo, memória em bytes e tamanho da frota [nao verificado]. `app/escala/alimentacao.py:332` · `app/escala/views.py:114` · `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:452` · `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:504`

Um ciclo em `template_pai` é inalcançável pela recursão iniciada nas raízes de pai nulo. Ele pode, contudo, esconder tipos que contribuem para `fu.n`. **FILA 8.** `app/escala/views.py:167` · `app/escala/views.py:231`

## 9. Selos e mutantes

As três provas novas da c7 mordem exatamente os sintomas da c6, nas duas rotas.

| Teste | Mutantes derrubados | [nao verificado]
|---|---|
| `test_busca_textual_omite_tipo_excluido...` | c7_1. Dois erros registrados. `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:213` |
| `test_painel_de_tipo_excluido...` | c7_1 e c7_2. Dois erros por mutante. `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:223` |
| `test_total_sem_busca_nem_painel...` | c7_1, c7_2 e c7_3. Duas falhas por mutante. Também exige os números íntegros antes da exclusão. `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:233` |

O registro confirma a distribuição esperada. A correspondência com `KeyError` e total divergente é demonstrável pelo código anterior. Tracebacks integrais [nao verificado]. `x_9_red.txt:2` · `x_6_delta_c7.txt:1`

Os demais grupos de mutantes registrados cobrem:

- m01–m05: clique, grupo aberto e fechado, recarga, filtro e ausência de painel sem clique. `app/escala/tests/test_o122_etapa2_clique.py:194`
- m06–m09: faixa horária, prioridade numérica e nome canônico. `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:309`
- m10–m12: praça cumulativa e virada local. `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:413`
- m13–m15: validação dos dias e consultas de blocos. `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:36` · `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:504`
- m16–m17: ordem das leituras e descarte silencioso dos tipos criados e excluídos. `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:148` · `x_9_red.txt:1`

Os demais testes possuem asserts específicos de vigência, geradora, paridade, lixeira, permissão, consultas e URLs. Seus REDs isolados pelo motivo pretendido estão [nao verificado]. `app/escala/tests/test_escala_roster.py:49` · `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:118` · `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:435`

**Mutante que falta:** usar uma escala legada com dia fora do domínio, já existente antes da validação nova, e buscar outra escala válida. Também falta a exclusão concorrente da única pessoa de um posto e praça distintos. Os três testes da c7 usam o mesmo posto para ambas as pessoas. `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:190` · `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:376`

## 10. Classes de falha e FILA

A nova contagem diária usa a juíza existente, lê o relógio local na borda e centraliza lista, painel e JSON. L1 fica atendida na exclusão concorrente corrigida pela c7. L6 usa o aplicador universal e contempla a interpretação horária aprovada. L8 usa o diálogo da casa. A duração necessária para avaliar L5 está [nao verificado]. `app/escala/alimentacao.py:332` · `app/escala/views.py:134` · `app/escala/views.py:190` · `app/escala/views.py:277` · `app/templates/core/_dialogo.html:223`

Os oito itens de FILA são:

1. **Juiz duplicado, L2 e L4.** Elegibilidade da lixeira calculada na apresentação e na porta. Leitores sem edição ainda veem controles de escrita, e filha de sistema oferece lápis que recebe 400. `app/escala/views.py:195` · `app/escala/views.py:308` · `app/escala/views_wizard.py:65` · `app/templates/escala/_tipos_resultado.html:37`
2. **Sem JS.** `+` inerte e exclusão direta por GET, herdados. `app/templates/escala/_tipos_resultado.html:27` · `app/templates/escala/_tipos_resultado.html:50` · `x_1_diff.txt:1`
3. **L7 e L10.** Legenda embarcada e emojis de lua, cópia e lixeira, herdados. `app/docs/LEIS-UI.md:77` · `app/docs/LEIS-UI.md:120` · `app/templates/escala/_tipos_resultado.html:42`
4. **Relógio legado.** O desvínculo ainda usa `datetime.date.today()`. `app/escala/views.py:421`
5. **CSV com dois leitores.** Cadastro e rótulo aceitam vírgula sobrando, enquanto `eh_dia_trabalho()` pode lançar `ValueError`. `app/escala/models.py:410` · `app/escala/models.py:969`
6. **Derivação paralela de rótulo.** Personalizada legada sem blocos pode exibir `horarios_por_dia`, mas omiti-los em `nome_canonico()`. `app/escala/models.py:449` · `app/escala/models.py:517`
7. **Opções fora da população final.** Praça e posto podem sobreviver à exclusão do último tipo que lhes fornecia pessoa. `app/escala/views.py:120` · `app/escala/views.py:132`
8. **Hierarquia legada cíclica.** Tipo invisível na árvore pode contribuir para o total. Existência na frota [nao verificado]. `app/escala/views.py:167` · `app/escala/views.py:231`

## 11. Portas de gravação de TipoEscala

| Porta | Caminho |
|---|---|
| Wizard, criação e edição | `app/escala/views_wizard.py:108` → `app/escala/services/cadastro_tipo.py:309` |
| Correção de folgas pelo chamado | `app/chamados/services/limbo_folgas.py:92` |
| Admin | `app/escala/admin.py:24` → `app/escala/services/cadastro_tipo.py:379` |
| Cópia | `app/escala/services/cadastro_tipo.py:393` |
| Derivação automática | `app/escala/services/escala_auto_executor.py:84` → `app/escala/services/cadastro_tipo.py:440` |
| Reclassificação | `app/escala/services/cadastro_tipo.py:136` |

Todas essas gravações chegam a `save()`, `full_clean()` e `_validar_semanal()`, inclusive com `update_fields`. `app/escala/models.py:899` · `app/escala/models.py:934` · `app/escala/models.py:356`

- Espaços e vírgula final com dias válidos são aceitos.
- Campo vazio em ciclo não semanal é aceito.
- Campo herdado com dias válidos é aceito em qualquer ciclo.
- CSV inválido legado pode barrar edição, cópia e reclassificação, mesmo quando o ciclo já deixou de usar o campo. `app/escala/models.py:410` · `app/escala/models.py:837` · `app/escala/services/cadastro_tipo.py:264` · `app/escala/services/cadastro_tipo.py:406`

`update`, `bulk_update`, `bulk_create` e fixtures brutas podem contornar `save()`. Não localizei porta normal que grave esse CSV por tais caminhos. Fixture, semente ou cadastro legítimo atingido na frota [nao verificado]. `app/escala/models.py:934` · `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:438`

---

A medida fornecida registra **5 pessoas e 5 tipos com contagem alterada**. A candidata registra **1.591 testes verdes**. Causas individuais, ocorrências reais de 500 e reexecução independente [nao verificado]. `x_4_medida.txt:3` · `x_9_red.txt:1` [nao verificado]

Conferência realizada somente em leitura, sem subagentes. Houve releitura de uma janela de `tipos_lista.html` após saída truncada. A cópia contém o filtro e os três testes da c7. Confirmação independente do HEAD [nao verificado], pois a cópia não contém metadados Git. `app/escala/views.py:130` · `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:213`

_4015 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
