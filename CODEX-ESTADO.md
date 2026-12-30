# CODEX-ESTADO

> Ultima resposta processada: **30/12/2026 09:55** · publicado em **30/12/2026 09:56** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 30/12 09:55 · sessao f67d6d754b5d · PWA-FILA-OFFLINE-400 · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 10 | proximo: seguir para o pouso | onde: CLAUDE.md:166-175 [nao verificado]

### 1. Os três bloqueios

| Ponto | Veredito | Evidência |
|---|---|---|
| B1 — Ordem de bater novamente | **Fechado** | O motivo de proximidade agora é explicativo. O teste exige a ausência de “Aguarde um instante”. `app/static/pwa.js:182`, `app/ponto/tests/test_fila_offline_recusa.py:71,77` |
| B2 — Aviso no painel inicial | **Fechado** | O indicador recebe a ligação para a tela da batida quando existem recusadas. O teste confere endereço e texto. `app/static/pwa.js:210`, `app/ponto/tests/test_fila_offline_recusa.py:58,68-69` |
| B3 — Exclusão dos dados | **Fechado** | A confirmação informa expressamente a exclusão dos dados locais, inclusive da foto. O teste confere a pergunta, o cancelamento e a exclusão individual. `app/static/pwa.js:229-231`, `app/ponto/tests/test_fila_offline_recusa.py:96-100` |

O anexo relata 164 testes verdes nas quatro baterias e os três mutantes correspondentes abatidos. `x_6_prova.txt:1-7`. [nao verificado]

### 2. Regressões das três trocas

- **Painel inicial:** os dois modelos de painel possuem o indicador necessário para receber a ligação. `app/templates/core/dashboard_colaborador.html:17`, `app/templates/core/dashboard_colaborador_v2.html:17`.
- **Tela da batida:** a v2 e a triagem exibem o quadro completo. A ligação alternativa alcança também a tela antiga que possui somente o indicador. `app/templates/ponto/bater_ponto_v2.html:38-39`, `app/templates/ponto/triagem/base_triagem.html:15-16`, `app/templates/ponto/bater_ponto.html:41`.
- **Duas cascas:** ambas carregam o mesmo PWA e incluem o mesmo diálogo. As duas portas da API devolvem `ignorada_intervalo`, tratado pelo novo motivo. `app/templates/base.html:20,395`, `app/templates/base_app.html:20,145`, `app/api/views_core.py:682-687`, `app/api/views.py:698-703`.
- **Chamadores e repetição:** cada atualização substitui o conteúdo do indicador antes de acrescentar a ligação. Portanto, as ligações não se acumulam. A ausência dos dois elementos também está protegida. `app/static/pwa.js:123,189,192-210,231,356-364`.
- **Online:** recusadas deixam de contar como pendentes de sincronização e permanecem visíveis pelo aviso ou pela ligação. `app/static/pwa.js:200-214`.
- **Sem rede:** a ligação também aparece, pois sua criação independe de `navigator.onLine`. A navegação offline até a tela continua sujeita à limitação anterior do service worker. `app/static/pwa.js:206-210`, `app/static/sw.js:29-30,45-50`, `app/docs/BACKLOG.md:3500`.

Nenhuma regressão bloqueante identificada nas três substituições. Aparência no celular e navegação real sem rede [nao verificado].

### 3. Integridade e confirmação

- O motivo continua entrando por `textContent`. O teste exige que `<b>Tipo inválido</b>` apareça literalmente, sem criar elemento HTML. `app/static/pwa.js:220-221`, `app/ponto/tests/test_fila_offline_recusa.py:67`.
- A marcação da recusa preserva o registro existente, inclusive a foto. `app/static/pwa.js:135-143`.
- O descarte manual exige confirmação positiva. Cancelar preserva a fila e a ausência do diálogo impede o descarte. `app/static/pwa.js:222-230`, `app/templates/core/_dialogo.html:158-188`, `app/ponto/tests/test_fila_offline_recusa.py:96-102`.
- A exclusão automática por `ok` ou `ja_registrada` continua permitida. As duas ordens concorrentes são exercitadas pelo teste, impedindo a ressurreição de uma batida confirmada. `app/static/pwa.js:175-183`, `app/ponto/tests/test_fila_offline_recusa.py:83-86`.

O resultado de `m6b_foto` ainda não consta da prova fornecida. O teste de integridade compara o conteúdo da foto antes e depois da recusa. `app/ponto/tests/test_fila_offline_recusa.py:51,65`, `x_6_prova.txt:18`. Resultado do substituto [nao verificado].

### 4. PRINCÍPIO

**Zero bloqueios.** Os três impedimentos anteriores foram corrigidos. A entrega autorizada de conservar a batida recusada e avisar o colaborador está implementada. Não identifiquei novo achado bloqueante pelos critérios do PRINCÍPIO. `CLAUDE.md:166-175`, `x_5_aval.txt:1`, `app/static/pwa.js:175-236`.

### Fila (10)

Donos propostos abaixo. Atribuição efetiva [nao verificado].

| # | Saldo | Dono proposto | Referência |
|---|---|---|---|
| 1 | Deduplicação de toques distintos | Admin/DP | `app/api/views_core.py:533-549` |
| 2 | Idempotência fora das 48 horas | Backend Ponto | `app/api/hora_do_aparelho.py:139-153` |
| 3 | Clientes com JS legado | PWA | `x_2_recusada_inteira.diff` [nao verificado em produção] |
| 4 | Identidade do colaborador na fila | Segunda fatia | `app/static/pwa.js:113-119` |
| 5 | Barreiras cadastrais anteriores | Admin/DP | `app/api/views_core.py:406-416` |
| 6 | Câmera obrigatória na triagem offline | Front Ponto | `app/templates/ponto/triagem/apto.html:239-258` |
| 7 | Prova do mutante de foto e cobertura integral das cascas | Construtor | `app/ponto/tests/test_fila_offline_recusa.py:115-120` |
| 8 | Retentativa dependente de novo gatilho | PWA | `app/static/pwa.js:16,356-364` |
| 9 | Aviso desatualizado em outra aba | PWA | `app/static/pwa.js:229-231,356-364` |
| 10 | Navegação sem rede até o detalhe | PWA | `app/static/sw.js:45-50`, `app/docs/BACKLOG.md:3500` |

**Fecho favorável da peça.** Execução independente dos testes, certificação do hash Git, comparação integral do teto e efeitos em produção [nao verificado]. [nao verificado]

## 30/12 09:53 · sessao 0c08f2900c22 · CENTRAL-DE-ACAO-LISTA-F5 · leitura · origem=Code

RESUMO: achado | escolha: b | proximo: reunir os tres elos e resolver os ciclos de importacao | onde: bin/import_tardio_contra_o_ar.py:64

## 1. O que o selo de importação mede

O selo compara os `from módulo_local import símbolo` escritos dentro de funções com os símbolos existentes no commit registrado em `logs/deploy.stamp`. Usa AST e `git show`. Também cobra que o caso histórico de `previstas_do_periodo` continue sendo detectado. [bin/import_tardio_contra_o_ar.py:45](bin/import_tardio_contra_o_ar.py:45), [bin/import_tardio_contra_o_ar.py:64](bin/import_tardio_contra_o_ar.py:64), [bin/import_tardio_contra_o_ar.py:141](bin/import_tardio_contra_o_ar.py:141), [bin/tests/test_import_tardio_contra_o_ar.sh:32](bin/tests/test_import_tardio_contra_o_ar.sh:32).

- **Importação no topo:** fica fora da medição.
- **Chamada por atributo de módulo:** também fica fora da medição.
- **Importação tardia de símbolo novo:** fica vermelha enquanto o símbolo estiver ausente do commit no ar. [nao verificado]

Fonte comum aos três casos: `bin/import_tardio_contra_o_ar.py:64-81`.

O import de topo elimina essa classe de falha para módulos já carregados pelo worker velho. O worker novo importa a árvore nova durante o reload. `bin/import_tardio_contra_o_ar.py:15-18`, `bin/deploy.sh:302-307`.

Quanto ao template, há uma proteção concreta nesta obra. Os novos formulários dependem de variáveis de contexto introduzidas pelas novas views, como `url_cobrar_massa`, `url_validacao`, `url_conversa`, `validacao_integral` e `aberto.mais`. O contexto antigo não oferece esses formulários. `app/templates/chamados/resolver.html:75-94`, `app/templates/chamados/partials/_resolver_pessoa.html:129`, `:155`, `:192`.

A ausência de qualquer outro 500 durante a janela de publicação permanece **[nao verificado]**.

## 2. Censo dos chamadores

Há uma diferença na contagem da pergunta. Os anexos apresentam 11 nomes sem dono no primeiro elo e 13 no segundo, com oito em comum. São **16 nomes distintos** na união dos dois censos. Incluí todos abaixo, usando a classificação implementada em `bin/esmeril_chamado_censo.py:212-254`.

Nos caminhos da tabela, a raiz é `app/chamados/`.

| Nome | Chamadores em 9a3b2aab0 | Forma |
|---|---|---|
| `_confirmacao_mais` | `services/fio.py:909,934,964,974` | Direta, mesmo módulo |
| | `services/validacao.py:1156,1186` | Tardia |
| | `services/resolver_caso.py:344` | Atributo |
| `disputa_da_reabertura_no_chamado` | `services/acoes_disputa.py:335,336,351` | Tardia |
| | `services/resolver_caso.py:374` | Atributo |
| `disputa_do_inline` | `views_cobrar.py:258,259,315` | Tardia |
| | `services/validacao.py:1251` | Direta |
| | `views_resolver.py:550` | Atributo |
| `disputa_tem_pergunta_muda` | `services/fio.py:1242` | Direta |
| | `services/resolver_caso.py:382` | Atributo |
| `identidade_confirmada` | `services/fio.py:933-934` | Tardia |
| | `services/validacao.py:1260` | Direta |
| | `views_resolver.py:351,554` | Atributo |
| `orfaos_com_marcos_a_perguntar` | `services/fio.py:893,902` | Tardia |
| `origem_resolver` | `views.py:1460,1466,1468,1556` | Direta |
| | `views_disputa_admin.py:12,52` | Topo |
| `pendentes_do_questionario` | `services/disputa_emissao.py:2052-2053`, `views.py:1553,1603` | Tardia |
| | `services/resolver_caso.py:325` | Atributo |
| `pendentes_inline` | `views_cobrar.py:258,265,316` | Tardia |
| | `services/validacao.py:1255` | Direta |
| | `views_resolver.py:551` | Atributo |
| `perguntas_para_conferir_data` | `services/validacao.py:1156,1185` | Tardia |
| | `services/resolver_caso.py:339` | Atributo |
| `pode_reenviar_questionario` | `views.py:1575,1606` | Direta |
| | `services/resolver_caso.py:316,323` | Tardia |
| `orfaos_para_perguntar` | `services/fio.py:1063,1067`, `services/resolver_caso.py:364` | Direta e atributo |
| `previa_da_regularizacao` | `services/fio.py:1230`, `services/resolver_caso.py:385` | Direta e atributo |
| `previa_dos_orfaos` | `services/fio.py:1068`, `services/resolver_caso.py:366` | Direta e atributo |
| `previa_perguntas` | `services/acoes_disputa.py:279,290`, `views.py:1553,1609` | Tardia |
| | `services/resolver_caso.py:330,355` | Atributo |
| `propostas_aceitas_no_fio` | `services/fio.py:1114`, `services/resolver_caso.py:391` | Direta e atributo |

Há outros três nomes novos relevantes para reunir os elos. Eles já tinham chamador nos degraus e por isso não apareceram entre os sem dono.

| Nome | Chamadores |
|---|---|
| `disputa_do_colaborador` | `services/fio.py:229`, `services/resolver_caso.py:321`, imports tardios em `services/acoes_disputa.py:125` e `views.py:1582` |
| `aberta_do_container` | `services/fio.py:226,662`, chamadas diretas |
| `perguntas_mudas_vivas` | `services/fio.py:920`, `services/resolver_caso.py:349`, import tardio em `services/acoes_disputa.py:279` |

### Ciclos que precisam ser resolvidos

Subir mecanicamente todos os imports nominais ao topo cria quatro problemas.

- `fio → acoes_disputa → fio`. `app/chamados/services/fio.py:258`, `app/chamados/services/acoes_disputa.py:125`.
- `fio → validacao → lista_resolver_lavrada → resolver_caso → fio`. `app/chamados/services/fio.py:933`, `app/chamados/services/validacao.py:52`, `app/chamados/services/lista_resolver_lavrada.py:23`, `app/chamados/services/resolver_caso.py:25`.
- `models → disputa_emissao → fio`. Essa antecipação pode carregar dependências antes de terminar a definição dos modelos. `app/chamados/models.py:5623`, `:5647`, `:5717`, `app/chamados/services/disputa_emissao.py:2052`.
- `views → lista_resolver_lavrada → resolver_caso → views`. `app/chamados/views.py:33`, `app/chamados/services/lista_resolver_lavrada.py:23`, `app/chamados/services/resolver_caso.py:316`.

## 3. O que o censo aceita

**Mecanicamente, aceita um dono temporário.** A declaração é identificada pelo par `(arquivo, nome qualificado)`. `bin/esmeril_chamado_censo.py:159-176`.

| Situação posterior | Resultado |
|---|---|
| Ganhou chamador | Vermelho, `ganhou chamador de producao` |
| Foi apagado | Vermelho, `sumiu dos candidatos` |
| Mudou de arquivo ou escopo | Vermelho pela chave antiga |
| Mudou somente de linha | Continua válido |
| Duplicou a definição | Vermelho, `tem mais de uma definicao` |

Fonte: `bin/esmeril_chamado_censo.py:198-235`. O selo comprova remoção, novo chamador e duplicação em `bin/tests/test_esmeril_chamado_censo.sh:219-231`.

Importante: o contador considera também menções AST, atributos, aliases e determinados literais. Sua pergunta é mais ampla que contar chamadas efetivamente executadas. `bin/esmeril_comum.py:49-70`.

## 4. A saída (a) é permitida?

**Não no mesmo pouso do produto.** [nao verificado]

A L-111 determina:

> Ela se APAGA no ato (lapide no sitio), os testes que a sustentavam vao com ela, e o pendente da familia sai no MESMO commit, pela funcao real. [nao verificado]

`app/docs/LEIS.md:139`.

O selo admite a declaração quando existe necessidade medida:

> se PRECISA ficar, ganha dono em _SEM_CHAMADOR_DECLARADO com o motivo MEDIDO.

`bin/tests/test_esmeril_chamado_censo.sh:48-49`.

Contudo, a RAIAS item 5 determina expressamente:

> INSTRUMENTO (`bin/`, selo de host, portao do push) nao pousa com PRODUTO: pouso proprio, depois. [nao verificado]

`.claude/skills/raias-e-pouso/SKILL.md:46-49`.

Além disso, os merges que tocam `bin/` exigem recibo `APROVA-DIFF` correspondente ao diff que pousa. `.claude/skills/codex-e-agentes/SKILL.md:28-33`.

## 5. Escolha (b) — um único elo de produto

Reunir os três elos e deslocar quatro funções para resolver as dependências de importação. O objetivo é certificar uma árvore única, conforme `.claude/skills/raias-e-pouso/SKILL.md:41-45`.

### Trocas literais propostas

Todos os caminhos abaixo são relativos a `app/chamados/`. A contagem considera linhas não vazias alteradas sobre 9a3b2aab0.

**`utils.py` — +7 linhas**

Mover para junto de `pode_agir_chamado` as duas guardas de autorização. `utils.py:76`, `views.py:65-67`, `services/acoes_disputa.py:272-273`.

```python
def pode_admin_disputa(user):
    return user.is_staff or user.groups.filter(name='admin_ti').exists()


def pode_reenviar_questionario(user, chamado, *, resolver=False):
    from colaboradores.mixins import tem_acao
    from colaboradores.services.desligamento import esta_desligado
    return (tem_acao(user, 'gerir_chamados') or pode_agir_chamado(user, chamado)) and (
        not resolver or not esta_desligado(chamado.colaborador))
```

**`services/disputa_emissao.py` — +5/-1**

Mover integralmente `pendentes_do_questionario` de `services/fio.py:923-928` para antes de `recobrar_questionario`. Remover o import tardio em `services/disputa_emissao.py:2052`.

**`services/fio.py` — +8/-8**

Substituir o import de `pode_admin_disputa` e acrescentar os imports de emissão ao topo. `services/fio.py:258,893`.

```python
from chamados.utils import pode_admin_disputa
from chamados.services.disputa_emissao import (
    dia_na_lista_do_admin, orfaos_com_marcos_a_perguntar,
    pendentes_do_questionario as pendentes_do_questionario,
)
```

Remover o import tardio de emissão e a definição transferida de `pendentes_do_questionario`. Mover `identidade_confirmada` de `services/validacao.py:1220-1225` para antes de `previa_perguntas`, aproveitando os nomes já disponíveis no fio. `services/fio.py:98,257,931-934`.

```python
def identidade_confirmada(tela):
    return [tela.disputa_id, chamado_que_lista(tela.pergunta), tela.disputa.colaborador_id,
            str(tela.respondida_em), resposta_vista(tela), str(tela.data_evento)]
```

Remover o import tardio de `identidade_confirmada` na linha 933.

**`services/validacao.py` — +3/-6**

Acrescentar ao topo:

```python
from chamados.services.fio import (
    _confirmacao_mais, data_do_fato_de, identidade_confirmada, perguntas_para_conferir_data,
)
```

Remover o import tardio da linha 1156 e a definição transferida das linhas 1220-1225. O nome `validacao.identidade_confirmada` continua disponível aos chamadores.

**`services/acoes_disputa.py` — +6/-5**

Acrescentar ao topo:

```python
from chamados.services.fio import (
    disputa_da_reabertura_no_chamado, disputa_do_colaborador, perguntas_mudas_vivas, previa_perguntas,
)
from chamados.utils import pode_admin_disputa
```

Nas linhas 125 e 279, deixar somente o import preexistente de `_disputa_do_chamado`. Remover o import da linha 335 e a definição transferida das linhas 272-273.

**`views.py` — +7/-10**

Consolidar os imports de topo:

```python
from colaboradores.mixins import pode_abrir_resolver
from chamados.services.fio import (
    disputa_do_colaborador, pendentes_do_questionario, prepara_formulario_da_pergunta, previa_perguntas,
)
from chamados.utils import pode_admin_disputa, pode_reenviar_questionario
```

Remover os imports substituídos das linhas 13, 30-31, 35-36 e a definição transferida das linhas 65-67. Deixar somente `contexto_parcial_fio` no import da linha 1553 e `_disputa_do_chamado` no da linha 1582.

**`views_cobrar.py` — +1/-1**

Subir literalmente o import da linha 258 ao topo do módulo.

```python
from chamados.services.validacao import disputa_do_inline, pendentes_inline
```

**`services/resolver_caso.py` — +1/-3**

Substituir os imports das linhas 26, 31 e 316 por um único import de topo.

```python
from chamados.utils import pode_admin_disputa, pode_reenviar_questionario, recusa_de_area
```

**Ajuste obrigatório no teste sem banco — estimativa +10/-7** [nao verificado]

O teste extrai funções isoladamente por AST. É preciso atualizar os caminhos das funções transferidas e fornecer aos ambientes de `reabrir_disputa_supervisao` e `corrigiveis_sob_a_trava` as dependências que passaram ao topo. Preservar os dublês e as verificações existentes. `app/chamados/tests/test_saida_noturna_c45_sem_banco.py:348-381`, `app/chamados/tests/e4_apoio.py:14-19`.

### Custo por elo

| Elo | Troca proposta |
|---|---|
| `ad51d96be` | Integrado ao elo único |
| `16f4fff0a` | Integrado ao elo único |
| `9a3b2aab0` recomposto | +38/-34 linhas de produto e aproximadamente +10/-7 de teste |
| Instrumentos | Zero linhas |

Contagem proposta pelas trocas acima. O diff resultante e a execução permanecem **[nao verificado]**.

O custo esperado é **uma suíte inteira, uma leitura final e um pouso de produto**, com os dois selos originais. A árvore recomposta precisa receber o verde efetivo antes do pouso. `.claude/skills/raias-e-pouso/SKILL.md:41-49`.

## 6. Elos posteriores

**[nao verificado]**. A cópia disponível não contém o histórico Git nem foram fornecidos diffs posteriores a `9a3b2aab0`. O zero informado para esse elo não certifica seus sucessores.

## 30/12 09:51 · sessao e8bd49944c33 · UNIFORMES · construtor · origem=Code

RESUMO: verde | proximo: Code certificar RED e mutantes | onde: app/colaboradores/services/uniformes.py:155

Cura entregue na cópia. O prazo dos pedidos encerrados termina na data local do último passo gravado.

**Numstat** — entradas e saídas, respectivamente. Teto cumprido.

```text
4   3   app/colaboradores/services/uniformes.py
15  15  app/colaboradores/tests/test_uniformes.py
```

**Mutantes para certificação**

Todos atingem `test_prazo_posto_congelado` (app/colaboradores/tests/test_uniformes.py:117).

- **R1** — `uniformes.py:155`. Trocar a atribuição de `fim` por `fim = hoje`. A entrega no prazo deve falhar na asserção da linha 136.
- **R2** — `uniformes.py:155`. Trocar `('entregue', 'recusado')` por `('entregue',)`. A recusa no prazo deve falhar na linha 136.
- **R3** — `uniformes.py:157`. Trocar `p.atrasado = p.dias_uteis > p.peca.prazo_dias_uteis` por `p.atrasado = p.estado in ABERTOS and p.dias_uteis > p.peca.prazo_dias_uteis`. A entrega atrasada deve falhar na linha 136.

Sintaxe Python e `git diff --check` passaram. Execução da suíte e dos mutantes [nao verificado], conforme o rito solicitado. [nao verificado]

## 30/12 09:48 · sessao 689894812cf0 · O280 · verificador · origem=Code

RESUMO: achado | cabe sim | produto 30 | teste 28 | proximo: RED e recontagem independente | onde: app/ponto/turnos.py:1575

Contagem proposta por leitura, incluindo B5 e B8. O tamanho efetivo do diff e a prova verde estão [nao verificado]. [nao verificado]

### 1. As 32 sobras

Há uma classe de defeito, com três formas observáveis nas batidas fornecidas.

| Forma | 10/26 | 11/26 | 12/26 | 01/27 | Total |
|---|---:|---:|---:|---:|---:|
| Madrugada com dia certo na véspera | 5 | 2 | 2 | 1 | 10 |
| Dia civil certo, precedido por E | 3 | 5 | 5 | 3 | 16 |
| Dia civil certo, precedido por S | 2 | 1 | 2 | 1 | 6 |
| **Total** | **10** | **8** | **9** | **5** | **32** |

Contagem pelos registros DET dos anexos `x_2_saida_10.txt`, `x_2_saida_11.txt`, `x_2_saida_b.txt` e `x_2_saida_01.txt`. A classificação física definitiva dos predecessores está [nao verificado].

O defeito tem três pontos:

- O juiz devolve `aberto` quando falta a saída e os dias são diferentes, sem testar se a continuidade é obrigatória. `app/ponto/turnos.py:401-402`.
- A dúvida anterior passa ao bloco seguinte sem comparar os dias possíveis. `app/ponto/turnos.py:1345-1346`.
- A revisão perde o predecessor quando ele está aberto ou tem saída disputada. `app/ponto/turnos.py:1575,1588-1593`.

### 2. Regra e demonstração

**Se todas as saídas possíveis do bloco anterior dão o mesmo dia ao bloco seguinte, seu dia é certo; se dão dias diferentes, permanece em dúvida.** L-085, dia do início; L-087, papel julgado; L-088, furo em aberto; L-132, troca de vínculo separa. `app/docs/LEIS.md:119,121-122,155`.

Perguntar ao `vao_da_jornada` pela saída mais cedo admissível depois da entrada anterior e pela mais tarde admissível antes da entrada seguinte.

Bastam os extremos porque, mantendo o início candidato e as demais provas, a única comparação dependente dessa saída é o vão de seis horas. O resultado é monotônico. O teto de 26 horas, o vínculo e a prova de entrada nova independem desse vão. `app/ponto/turnos.py:393-404`.

As seis horas exatas incluem continuidade. Os extremos são hipóteses temporárias, respeitando a geometria admissível do par. `app/docs/CORTES.md:3554`, `app/ponto/turnos.py:124-137`.

É indispensável conservar os possíveis **inícios da jornada**, mesmo quando todos dão o mesmo dia. B8 demonstra a necessidade. `app/ponto/turnos.py:398-402,1345`.

### 3. Os 18 indeterminados

São 11 em outubro, 5 em novembro, 2 em dezembro e zero em janeiro. Dos registros fornecidos, 11 têm uma possível ponta de saída e 7 estão sem ela. Anexos `x_2_saida_10.txt:32`, `x_2_saida_11.txt:32`, `x_2_saida_b.txt:33`, `x_2_saida_01.txt:27`.

Há atas recusadas, lâmpadas sem correspondência localizada e divergências entre os papéis da ata e as marcas disponíveis. As guardas que produzem essas recusas estão em `app/ponto/turnos.py:1743-1749,1771-1779,1866-1878`.

Para classificá-los, é necessário identificar cada ponta pelo PK e instante, ler a ata vigente e recompor os predecessores. Par limpo com dia único entra nas sobras. Furo próprio ou dias possíveis distintos permanece aberto. A classificação individual dos 18 está [nao verificado].

### 4. Menor diff proposto

Aproveitar a revisão final existente, depois dos dois fechamentos físicos, dentro de `jornada_v3`. `app/ponto/turnos.py:1562-1593`.

- Retirar a seleção restrita por `rever_apos`.
- Conservar o predecessor físico e o conjunto de possíveis inícios e dias.
- Com saída anterior certa, perguntar uma vez ao juiz. Com saída faltante ou disputada, perguntar pelos dois extremos admissíveis.
- Passar sempre a saída efetiva do bloco atual como `fim_bloco`.
- Na continuidade, conservar o início candidato. Na separação, guardar o novo início.
- Publicar dúvida quando os dias divergem. Preservar a proteção das pontas disputadas.

O cálculo das seis e das 26 horas permanece exclusivamente em `vao_da_jornada`. `app/ponto/turnos.py:393-404`.

**Orçamento estimado** em `app/ponto/turnos.py:1562-1593`, 18 linhas incorporadas e 12 retiradas, total 30. Teste estimado em 28 linhas alteradas, aproveitando a tabela existente. Contagem definitiva [nao verificado].

### 5. Casos RED

D é o primeiro dia civil. Cadastro sem marcos, vínculo único e sem ata, salvo indicação. Respostas esperadas pela L-085, L-087, L-088 e L-132. `app/docs/LEIS.md:119,121-122,155`, `app/docs/CORTES.md:3554`.

| Caso | Batidas | Resposta da regra |
|---|---|---|
| Forma das 32 | D 19:01 E, D+1 00:59 E, 01:55 S | 56 min em D, primeira E aberta |
| Dia muda | D 19 E, D+1 04 E, 08 S | Segundo par em dúvida |
| Mesmo dia | D 07 E, 14 E, 18 S | 240 min em D, primeira E aberta |
| Seis horas exatas | D 20 E, D+1 02 E, 06 S | 240 min em D |
| 26h exatas | D 01 E, D+1 00 E, 03 S | Segundo par em dúvida |
| 26h + 1s | Caso anterior, S às 03:00:01 | Segundo par em D+1 |
| Troca de vínculo em D+1 | D 23 E, D+1 04 E, 08 S | 240 min em D+1 |
| Ata D+1 04–08 confirma ambas as pontas | D 23 E, D+1 04 E, 08 S | 240 min em D+1 |

O primeiro caso deriva da geometria de dezembro fornecida, simplificada para teste. Cadastro integral de produção [nao verificado]. [nao verificado]

**Dois testes existentes precisam de resposta corrigida pela lei:** [nao verificado]

- Caso 15 sem prova, D 23 E, D+1 04 E, 08 S: 240 em D, apenas a primeira E aberta. `app/ponto/tests/test_o280_bateria_da_lei.py:6503`.
- Caso 42: 240 e 480 em D-1, 420 em D+1, apenas a primeira E aberta. `app/ponto/tests/test_o280_bateria_da_lei.py:6542-6543`.

### 6. Propriedades obrigatórias da prova

- As 140 dúvidas reais são 33 próprias, 68 sem saída e 39 dependentes da saída anterior. Todas continuam abertas. `x_3_pergunta.md:1`, anexo fornecido.
- Comparar por identidade as pontas, minutos e dia de cada par anteriormente certo.
- Exigir idempotência com entrada repetida, invertida e duplicada, incluindo `dia_por_pk`, abertos e pendências. `app/docs/LEIS.md:124`, `app/ponto/tests/test_o280_bateria_da_lei.py:6594-6595`.
- Preservar o comportamento padrão do pareador e o corte legado de previsto mais quatro horas. `app/ponto/tests/test_o280_bateria_da_lei.py:6598-6602`.

Essas propriedades ainda estão [nao verificado] após a cura.

### 7. Arquivos, leitores e escritores

- Produto: `app/ponto/turnos.py:1562-1593`. Teste: `app/ponto/tests/test_o280_bateria_da_lei.py:6481`.
- Porta nova: `app/ponto/calculador/dia_e_pares.py:14-35,69-83`. Leitor diagnóstico: `app/ponto/management/commands/diff_calculador.py:63-79`.
- Leitores atuais: `app/ponto/motor_calculo_v2.py:563,996`. A ativação nova é exclusiva pelo argumento `jornada_v3=True`. `app/ponto/turnos.py:1191-1193`.
- Escritores existentes: `app/ponto/registro_batida.py:171`, `app/ponto/portas/celula.py:1638`. A porta nova trabalha sobre cópias. `app/ponto/calculador/dia_e_pares.py:16-22`.
- Testes vizinhos: porta única `app/ponto/tests/test_s5b_porta_unica.py:49`, herança `app/ponto/tests/test_ramo2_heranca_vao.py:326,338,377`, carga em lote `app/ponto/tests/test_o280_bateria_da_lei.py:6603`.
- Padrões: fonte única, juiz único, selo estrutural e Parallel Change. `app/docs/GLOSSARIO.md:11-15,19`.

### 8. B5 e B8

**B5:** D 01–22, D+1 02 E, 02:00:30 S, 04 S. O juiz aceita a saída provisória, a saída degenerada é descartada e a efetiva alcança 27 horas. Resultado devido 1.260/120 minutos. `app/ponto/turnos.py:1339-1343,1548-1554,1575`.

**B8:** D 01 E, 20 E, 21 S, D+1 02 E, 04 S. A jornada iniciada às 01 ou às 20 muda o julgamento do último par. Os 60 minutos intermediários pertencem certamente a D. Os últimos 120 permanecem em dúvida. `app/ponto/turnos.py:398-404,1345-1347`.

**O zero do B5 é insuficiente.** A sonda mede desde a entrada do bloco imediatamente anterior e exige mudança de data civil e saída provisória degenerada ou marcada como intervalo. Ocorrências das formas excluídas em produção [nao verificado].

Acrescentar dois RED de alcance:

- Entradas dos dois blocos no mesmo dia civil, com saída efetiva ultrapassando 26 horas.
- D 01–08, D 12–22, D+1 02 E, 02:30 Si, 05 S. Jornada de 28 horas, sem batida colada. São 1.020 minutos em D e 180 em D+1. A geometria explicita a falha da medição pelo predecessor imediato. `app/ponto/turnos.py:1339,1345,1433-1439,1575`. Reprodução executada [nao verificado].

**Sonda corrigida:** percorrer todos os blocos físicos em ordem desde o primeiro início possível, conservar cada início e dia candidato, julgar com a saída efetiva, comparar com a publicação e contar também pares fechados erroneamente. Retirar os filtros de mudança civil e marca provisória. Capturar a prova diretamente da ata. `app/ponto/turnos.py:1564-1593`, `app/ponto/juiz_batida.py:225`.

A mesma revisão proposta cobre as duas falhas. Se ultrapassar 30/30, priorizar B5/B8, que afirmam dia errado, e manter a cura das 32 obrigatória antes da migração de leitores. `x_1_aval.txt:1`, `app/ponto/turnos.py:1588-1593`.

A recontagem também deve confirmar que cada uma das 32 possui saída física recuperável e pontas livres de disputa própria. Os anexos não demonstram isso integralmente. [nao verificado]

**PERGUNTAS DE LEI: 0.** `app/docs/CORTES.md:3554`, `app/docs/LEIS.md:119,121-122,155`.

Nenhum arquivo alterado. Os anexos `x_*` foram considerados pelo conteúdo fornecido na mensagem, pois estão ausentes da cópia.

## 30/12 09:47 · sessao 59580b697206 · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: achado | cabe nao | produto 31 | teste 21 | proximo: ampliar teto e autorizar migration | onde: app/docs/CORTES.md:2990

1. A abertura do site grava em `ChamadoColaborador.descricao`. O painel reúne essa descrição com os followups para escolher a última mensagem. O negrito depende das mensagens não lidas. `app/chamados/services/abertura.py:52`, `app/chamados/services/painel.py:504-519`.

2. Criar um followup no nascimento custa inicialmente duas linhas e um INSERT. Porém, duplicaria a mensagem no fio, no detalhe e na API do celular. `app/templates/chamados/partials/modal_fio.html:500-509`, `app/templates/chamados/detalhe_local.html:75-93`, `app/api/views.py:1126-1155`.
   - Aumentaria a contagem de mensagens e poderia gerar propostas de horários ou falsa cobrança pelo prefixo `[COBRANCA]`. `app/chamados/views.py:1063-1068`, `app/chamados/services/declaracao_texto.py:652-654`, `app/chamados/views_cobrar.py:48-51`.
   - Silêncio e crédito da resposta usam campos do chamado e perguntas. `app/chamados/services/verbos.py:34-52`, `app/chamados/services/raiox.py:78-100`.
   - Push já sai pela abertura. E-mail adicional [nao verificado]. `app/chamados/services/abertura.py:71-88`.
   - Campo próprio preserva esses consumidores e permite manter uma consulta agregada para Mensagens. `app/chamados/services/painel.py:238-242`.

3. O corte existente é o instante `applied` da migration 0057, em `django_migrations`. A referência do anexo está deslocada nesta cópia. `app/chamados/models.py:5109-5115`. Propongo campo triestado, com `NULL` para antigas, `False` para novas e `True` para lidas. Dispensa regravar as 137 pessoas declaradas em `x_2_pergunta.md:1` (anexo fornecido).

4. O escritor continua sendo `nota.marcar_lidas`, chamado pelo fio e pela confirmação assinada da conversa da Resolver. A lista apenas consulta. `app/chamados/services/nota.py:131-138`, `app/chamados/views.py:1040`, `app/chamados/views_resolver.py:608-615`.

**Diff proposto — 31 linhas de produto acrescentadas, incluindo migration, e 11 retiradas.** [nao verificado por execução]

```diff
# app/chamados/models.py:56 — inserir
+    abertura_lida_dp = models.BooleanField(null=True, blank=True)
# app/chamados/models.py:1201 — inserir
+
+    @classmethod
+    def marcar_aberturas_lidas(cls, **filtro):
+        return cls.objects.filter(abertura_lida_dp=False, **filtro).update(abertura_lida_dp=True)
# migration nova após 0064_origem_mensagem_dp.py:5
+from django.db import migrations, models
+
+
+class Migration(migrations.Migration):
+    dependencies = [('chamados', '0064_origem_mensagem_dp')]
+    operations = [migrations.AddField(model_name='chamadocolaborador',
+                     name='abertura_lida_dp', field=models.BooleanField(null=True, blank=True))]
# app/chamados/services/abertura.py:52 — inserir após
+        abertura_lida_dp=False,
# app/chamados/services/nota.py:55 inserir; :131-132,135,137 substituir; :136 inserir após
+from django.db import transaction
+@transaction.atomic
+def marcar_lidas(*, lado, aberturas=None, **filtro):
+    """Carimba as notas do filtro e as aberturas indicadas pelo DP que
+    from chamados.models import ChamadoColaborador, FollowupChamado
+    lidas = ChamadoColaborador.marcar_aberturas_lidas(**aberturas) if lado == 'dp' and aberturas is not None else 0
+    return lidas + FollowupChamado.objects.filter(**filtro, **{campo + '__isnull': True}).update(
# app/chamados/services/painel.py:238-241,383,387 — substituir
+    pessoas_nao_lidas = set(ChamadoColaborador.objects.filter(
+        pk__in=[cid for cid, v in _part['mapa'].items() if v not in FORA_DA_LISTA_PADRAO], status_local__in=COBRANCA,
+    ).filter(Q(abertura_lida_dp=False) | Q(followups__autor_tipo='colaborador', followups__lido_dp_em__isnull=True)
+    ).order_by().values_list('colaborador_id', flat=True).distinct())
+        nao_lido = c.abertura_lida_dp is False or any(
+        n_nao_lidos = int(c.abertura_lida_dp is False) + sum(
# app/chamados/views.py:1040 — substituir
+    _nota.marcar_lidas(lado='dp', chamado__colaborador=colaborador, autor_tipo='colaborador',
+                      aberturas={'colaborador': colaborador})
# app/chamados/services/resolver_caso.py:307-308 — inserir
+    if recibo is None and chamado.abertura_lida_dp is not None:
+        mensagens.insert(0, SimpleNamespace(pk=0, autor_tipo='colaborador', conteudo=chamado.descricao, criado_em=chamado.criado_em, get_autor_tipo_display='Colaborador'))
+                             aberturas={'pk': chamado.pk} if 0 in recibo else None,
```

**RED — 21 linhas de teste propostas.** [nao verificado por execução] [nao verificado]

| Caso | Resposta da regra | Linhas |
|---|---|---:|
| Nascimento pelo site | Pendente, descrição preservada, zero followups. `test_abrir_chamado_caracterizacao.py:81-88` | 1 |
| Antiga, nova, lista, pílula e fio | Antiga lida; nova em negrito; consultar não carimba; abrir fio carimba. `test_central_rapida.py:154-165` | 13 |
| Resolver e recibo | Texto uma vez, carimba só o chamado confirmado; repetição idempotente. `test_resolver_conversa.py:126-147` | 7 |

**Recomendação única:** autorizar o campo próprio com teto de 31 linhas acrescentadas de produto e 21 de teste. A proibição anterior de migration consta em `app/docs/CORTES.md:2990`.

**PERGUNTAS DE LEI: 1** — Autorizar a migration desta volta?

## 30/12 09:46 · sessao c86ad1425ed7 · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: achado | cabe nao | proximo: RED dos itens 1, 2 e 5 | onde: app/ponto/signals.py:330

## 1. O que já existe

- **(1) Evento:** existe para alteração do Posto. Falta o evento da troca de posto da pessoa. `app/ponto/signals.py:330-346`.
- **(2) Estoque:** comando pronto, com simulação, aplicação e contagem das recusas. `app/ponto/management/commands/reconciliar_geofence.py:13-46`.
- **(3) Gaveta:** já tem contagem de ocorrências e mapa. Falta a lista individual, seleção e julgamento pelo posto atual. `app/templates/chamados/partials/_resolver_pessoa.html:82-94`.
- **(4) Posto:** o cabeçalho lê o cadastro atual, enquanto o mapa lê o contexto histórico. Falta explicitar a divergência. `app/templates/chamados/partials/_resolver_pessoa.html:19,85-92`.
- **(5) Recusar:** a porta já recebe `batida_id`. Falta selecionar, contar as restantes, corrigir a trilha e impedir recusa de retirada. `app/chamados/services/acoes_chamado.py:303-341`.
- **(6) Textos:** faltam as duas correções. `app/templates/chamados/painel_gestao.html:3`, `app/templates/chamados/resolver.html:73`.

O arquivo `x_1_aval.txt` está ausente da cópia. Usei o literal fornecido na mensagem. A medida de produção foi recebida pelo anexo [nao verificado].

## 2. Censo dos escritores do posto

| Caminho | Escrita constatada | Sítio |
|---|---|---|
| Vincular posto | `salvar_inteiro`, save com campos | `app/colaboradores/views.py:435-444` |
| Transferir posto | `salvar_inteiro`, save com campos | `app/colaboradores/views.py:1691-1700` |
| Pôr pessoas no posto, em lote | `gravar`, save individual com `update_fields` | `app/colaboradores/views.py:830-856` |
| Tirar pessoa do posto | `gravar`, save com `update_fields` | `app/colaboradores/views.py:879-886` |
| Admissão | `create`, passando pelo save | `app/colaboradores/views.py:1449-1454`, `app/colaboradores/services/colaborador.py:222-224` |
| Editar cadastro | Save com todos os campos não reservados, incluindo posto | `app/colaboradores/views.py:1633`, `app/colaboradores/services/colaborador.py:177-178` |
| Troca de vínculo de escala | Escreve `EscalaColaborador.posto` | `app/colaboradores/services/vinculo.py:312-334` |
| Importação Nexti localizada | Save de telefone e e-mail | `app/colaboradores/management/commands/importar_telefones_nexti.py:111-113` |
| Admin Django | Somente leitura | `app/colaboradores/admin.py:73`, `app/core/admin.py:72-87` |
| Desligamento e reativação | Save de situação e datas, preservando posto | `app/colaboradores/services/desligamento.py:242,270,362-373` |

**Achado na Gestão de campo:** o arrastar encontrado transfere postos entre supervisores, escrevendo `PostoSupervisor`. A troca de equipe da pessoa usa a gaveta do posto e as portas de pôr/tirar já censadas. `app/templates/core/partials/_supervisores_script.html:489-507`, `app/colaboradores/services/estrutura.py:388-393`, `app/templates/colaboradores/partials/_gaveta_posto_script.html:193-196,312-318`.

- A porta de atualização por queryset proíbe explicitamente escrever posto. `app/colaboradores/services/colaborador.py:181-188`.
- Queryset `update`, `bulk_update` e SQL direto escapariam do `post_save`. Os dois primeiros aparecem em preparação de testes. `app/core/tests/test_gestao_campo.py:174,653`. Outros escritores de produção por essas vias [nao verificado].
- **Sítio comum menor:** `Colaborador.save`, imediatamente junto ao save existente, delegando o evento ao consumidor de geofence. `app/colaboradores/models.py:417-440`.
- Para detectar mudança real, comparar o `posto_id` persistido antes da gravação, sob a trava da pessoa, com o efetivamente gravado. Pular criação e saves parciais que não incluem posto. Reusar a trava estabelecida. `app/colaboradores/services/colaborador.py:72-92`.

## 3. Evento e estoque

- Registrar `on_commit` somente após mudança confirmada. O consumidor relê os chamados vivos da pessoa com `select_related` e chama `reavaliar_chamados_geofence`. `app/ponto/signals.py:337-346`.
- Custo estimado para dez pessoas, com callbacks individuais: 10 leituras do posto anterior + 10 buscas de chamados + C consultas de precisão das batidas + 10 buscas do usuário de sistema. Total de **30 + C**, antes das travas e dos encerramentos. `app/ponto/services/geofence.py:431-453`, `app/core/utils.py:7-18`.
- A avaliação agrupada dos dez IDs reduziria a parcela pós-commit para **2 + C**, antes dos encerramentos. Contagem efetiva de SQL [nao verificado]. [nao verificado]
- Sem posto ou sem coordenadas no destino, a função preserva o chamado. `app/ponto/services/geofence.py:433-438`.

**Recusas da porta:**

- `retencao` — resposta irmã ainda pendente de validação ou justificativa alheia protegida. `app/chamados/reconciliador.py:442-468,590-594`.
- `competencia_entregue` — a cerca desfaz o ato quando ele gravaria pergunta protegida. `app/chamados/reconciliador.py:597-603`.
- `transicao` — o encerramento foi recusado pela porta de transição. `app/chamados/reconciliador.py:604-605,647-655`.

O relatório já separa as três recusas. O AVISO deve transportar os totais efetivamente aplicados, incluindo as recusas. `app/ponto/services/geofence.py:454-458`, `app/ponto/management/commands/reconciliar_geofence.py:44-46`.

Empresas 2, 3 e 4 têm vigia às 07:24, 07:25 e 07:26. O comando recebe ID de empresa e imprime nomes de colaboradores. `app/docs/CRONS.md:78`, `app/ponto/management/commands/reconciliar_geofence.py:15-16,34-36`. Execução e armazenamento do resultado [nao verificado].

## 4. Gaveta e posto

- Cada ocorrência guarda seis chaves: `batida_id`, `alerta_geofence_id`, `distancia_metros`, `batida_lat`, `batida_lon`, `tipo_batida`. `app/ponto/services/geofence.py:345-352`.
- A frase individual está em `AlertaGeofence.log`, registrada com distância, posto e raio. `app/ponto/services/geofence.py:323-327`, `app/ponto/models.py:250-251`.
- Dia, hora, precisão e retirada vêm da Batida. `app/ponto/models.py:28-29,65-72`.
- A primeira ocorrência tem também o retrato do posto no contexto principal. As seguintes são agregadas por união. `app/ponto/services/geofence.py:365-400`, `app/chamados/services/contexto.py:131-155`.
- Hoje a gaveta consulta somente a primeira batida e carrega a conversa. `app/chamados/services/resolver_caso.py:430-445`.
- Reutilizar uma consulta `in_bulk` para todas as batidas e outra para todos os alertas. Para 33 batidas, **duas consultas da carga GPS**, com 33 cálculos em memória e o posto previamente carregado. `app/chamados/services/resolver_caso.py:430`, `app/chamados/views_resolver.py:514`.
- Ordenar por `timestamp` decrescente, riscar `retratada_em` preenchido e desabilitar sua seleção. `app/ponto/models.py:28,72`.
- Distância atual por `calcular_distancia`, raio por `raio_do_posto`, classificação por `classificar_posicao`. Somente o retorno `dentro` recebe essa indicação. `app/ponto/services/geofence.py:86-125,199-206`.
- **Achado adicional:** a reavaliação atual inclui ocorrências retiradas, embora o modelo as declare fora da geometria. A exclusão deve usar o mesmo carimbo, sem mudar o juiz. `app/ponto/services/geofence.py:436-444`, `app/ponto/models.py:70-72`.
- No cabeçalho, apresentar o posto atual e o histórico quando divergirem. O contexto histórico contém nome e coordenadas, mas carece do ID do posto. Identidade histórica inequívoca em caso de homônimos [nao verificado]. `app/ponto/services/geofence.py:392-397`.

**Mapa e rolagem**

- `desenharGpsResolver` recebe `blat`, `blon`, `plat`, `plon`, `raio`, `dist`, `pnome`. Já desenha círculo, marcadores, seta e distância. `app/static/js/geo-colab-map.js:112-146`.
- Reutilizar esse elemento e a instância do mapa. No clique, atualizar posição da batida, seta, distância e enquadramento, junto ao `batida_id` do formulário. `app/templates/chamados/partials/_js_resolver.html:835`, `app/templates/chamados/partials/_resolver_pessoa.html:170-188`.
- Quadro com altura limitada a dez linhas e `overflow-y:auto`, texto quebrável. A gaveta já tem largura máxima de 92vw. `app/templates/core/_drawer_generico.html:4`. Resultado em 1366 e 375 [nao verificado].

## 5. Recusar

- Alterar a porta em `app/chamados/services/acoes_chamado.py:317-341` e a montagem dos atos em `app/chamados/services/resolver_caso.py:189-201`.
- Usar `retratar_batida(..., informar_gravacao=True)`. A porta existente identifica retirada anterior sob trava. Se retornar falso, devolver erro antes da nota e do fecho. `app/ponto/registro_batida.py:358-363,399-408`.
- Outros consumidores: detalhe em `app/chamados/views.py:608-609`; conversa em `app/chamados/services/fio.py:1032-1052`. Preservar os respectivos mecanismos de resposta.
- Hoje a nota e a descrição da auditoria da batida usam distância, posto e raio da primeira ocorrência. A auditoria do chamado registra apenas o ID da recusada. `app/chamados/services/acoes_chamado.py:326-341`.
- Texto proposto para nota e auditoria: “Batida de DD/MM HH:MM RECUSADA. [Distância e frase original do alerta selecionado]. Motivo: [...]. N outras batidas ficaram aceitas.” [nao verificado — proposta].
- Na Resolver, contar exclusivamente batidas não retiradas. Suportar o rótulo do aval e ocultar Recusar quando nenhuma estiver disponível. `app/chamados/services/resolver_caso.py:193-201`.

## 6. Textos

- `app/templates/chamados/painel_gestao.html:3` — título “Gestão de Atendimento”. A inclusão da gaveta já existe em `app/templates/base.html:406`.
- `app/templates/chamados/resolver.html:73` — imediatamente abaixo, “Os números dos botões contam casos, a lista conta pessoas”.

## 7. Orçamento

Estimativa de construção [nao verificado].

| Item | Produto | Teste | [nao verificado]
|---|---:|---:|
| 1 | 30 | 70 |
| 2 | 0 | 12 |
| 3 | 65 | 48 |
| 4 | 8 | 8 |
| 5 | 36 | 46 |
| 6 | 2 | 6 |
| Total | **141** | **190** |

Aplicar o corte literal do aval fornecido: primeiro **(1), (2) e (5)**, com a primeira batida não retirada. Estimativa dessa entrega: **75 linhas de produto e 142 de teste** [nao verificado]. [nao verificado]

## 8. Casos RED

1. **40590 — todas dentro:** encerrar com trilha. Fixture de 29 ocorrências, troca de posto e execução do callback após commit. `app/ponto/tests/test_reconciliar_geofence.py:68-108`.
2. **40541 — uma ainda fora:** manter vivo. Fixture de 33 ocorrências, pelo menos uma com precisão que sustenta a acusação. `app/ponto/services/geofence.py:439-445`.
3. **Recusar a vigésima:** retirar exclusivamente a vigésima, fechar o chamado e registrar seus dados e as restantes aceitas. `app/chamados/services/acoes_chamado.py:317-341`.
4. **Recusar retirada:** devolver erro, sem nova nota nem encerramento. `app/ponto/registro_batida.py:358-363`.
5. **Gravar outro campo:** nenhum evento de geofence. Controle adicional gravando o mesmo posto novamente. `app/colaboradores/models.py:417-440`.
6. **Sem posto ou coordenadas:** preservar o chamado. `app/ponto/services/geofence.py:433-438`.
7. **Competência entregue:** preservar estado protegido e contar recusa. `app/chamados/tests/test_e4c_b2_cerca_retratar.py:509-524`.
8. **Rollback da transferência:** nenhum callback executado. `app/colaboradores/views.py:441-444`.
9. **33 linhas e escolha no navegador:** todas presentes, retirada riscada, mapa e formulário acompanhando a seleção, rolagem em 1366 e 375. Ampliar `app/core/tests/test_smoke_resolver_portas.py:312`.

## 9. Arquivos e estados

- Posto — escritor `app/colaboradores/models.py:417`, consumidor `app/ponto/signals.py:330`.
- Contexto histórico — escritor `app/ponto/services/geofence.py:345-400`, agregação `app/chamados/services/contexto.py:131`, leitor `app/chamados/services/resolver_caso.py:430-445`.
- Retirada — escritor `app/ponto/registro_batida.py:399`, leitor novo em `app/chamados/services/resolver_caso.py:430`.
- Fecho e trilha — portas `app/chamados/reconciliador.py:562`, `app/chamados/services/acoes_chamado.py:303`, `app/chamados/services/nota.py:75`.
- Apresentação — os templates e JS indicados nos itens 4 a 6.

Testes vizinhos: `test_porta_colaborador.py:29`, `test_troca_de_posto_avisa_o_vinculo.py:179`, `test_resolver_atos.py:206`, `test_resolver_gaveta.py:55`, `test_geofence_validar_e_recusar.py:86`, `test_geofence_volta_no_fio.py:201`, além dos já citados. [nao verificado]

Padrões realizados: **crons virando evento**, **juiz único**, **escritor único** e **porta**. `app/docs/GLOSSARIO.md:12,16,33`.

## 10. Perguntas de lei

**N = 0.** A lei existente responde ao evento, ao juiz, à porta e à preservação da competência. `app/docs/CORTES.md:703,2128-2152,2624-2638`, `CLAUDE.md:197-208`. A divergência sobre o arrastar é um achado de código, conforme o censo acima.

Nenhum teste executado. Construção, execução em produção e verificação no navegador [nao verificado]. [nao verificado]

## 30/12 09:45 · sessao 574ca4231d6a · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 7 | proximo: DOSSIE | onde: CLAUDE.md:255 [nao verificado]

**Conferência do aval**

- As três emendas são compatíveis com os cortes anteriores. app/docs/CORTES.md:703,2137,2634-2637.
- A entrada abaixo de 10 pessoas foi expressamente autorizada pelo corte Ronald. CLAUDE.md:212,269.
- O rito previsto atende à mão única. CLAUDE.md:163-179; app/docs/LEIS.md:135.

**Observações**

1. **Comando do estoque:** `--empresa` aceita ID inteiro. Sem `--apply`, nada é gravado. Os nomes dos colaboradores saem limitados a 24 caracteres. app/ponto/management/commands/reconciliar_geofence.py:15-39.
   - `docker exec saas_core python manage.py tenant_command reconciliar_geofence --schema=juliani --empresa 2`
   - Repetir para 3 e 4. Acrescentar `--apply` depois da conferência. app/config/crons.py:18-21,2054-2055.

2. **Competência entregue:** a porta recusa quando o ato alcança escrita de pergunta protegida. Pode encerrar GPS sem pergunta protegida, pois a cerca não veta pelo dia da própria batida. app/chamados/reconciliador.py:562-606; app/chamados/services/fio.py:1825-1908.
   - O teste existente vincula uma pergunta de competência entregue. app/chamados/tests/test_e4c_b2_cerca_retratar.py:510-524.
   - DOSSIE deve fechar essa proteção nos itens (1) e (2), antes do apply, conforme a proibição expressa do aval [nao verificado].

3. A porta de atualização em lote já proíbe escrever posto. A tela de posto usa `gravar` por colaborador. Incluir os demais escritores no censo. app/colaboradores/services/colaborador.py:183-188; app/colaboradores/views.py:843-850.

4. A recusa já aceita `batida_id`, mas lê a evidência do contexto original. A contagem atual inclui todas as IDs. O item (5) corrige ambos. app/chamados/services/acoes_chamado.py:296-341.

5. Se houver alteração em JS estático ou template base, vale o smoke nas duas cascas. .claude/skills/front-ui/SKILL.md:15-17.

6. O registro de decidir batida por batida ainda está [nao verificado] nesta cópia. app/docs/BACKLOG.md:3074.

7. Os números e casos de produção foram fornecidos no anexo. Confirmação independente [nao verificado].

## 30/12 09:44 · sessao 6d2a38759807 · PWA-FILA-OFFLINE-400 · verificador · origem=Code

RESUMO: mesma classe sim | continuar | segura 3 | proximo: trocar 3 linhas de produto e 6 de teste, provar | onde: app/static/pwa.js:182-229

### 1. Mesma classe — SIM

- x_1: “A novidade é marcar definitivamente uma batida já gravada como recusada.” (anexo x_1_leitura_um.md:6).
- x_2: “A recusa por proximidade exibe a mensagem do servidor mandando aguardar e bater novamente.” (anexo x_2_leitura_dois.md:17).
- Mesma classe de aviso enganoso introduzido pela obra. A exclusão local também permanece como classe de bloqueio nas duas leituras. Dispara o LAÇO. (CLAUDE.md:222-228).

### 2. Julgamento pelo PRINCÍPIO

- **B1 — SEGURA.** A mensagem do servidor já existia. A novidade é apresentá-la numa recusa antiga, induzindo outra batida. Regressão desta volta. (app/api/views_core.py:687, app/api/views.py:703, app/static/pwa.js:182,221).
- **B2 — SEGURA.** O painel já existia. A entrega obrigatória do aviso fica incompleta justamente na tela inicial, para onde a triagem retorna automaticamente. (app/templates/core/dashboard_colaborador_v2.html:17, app/templates/ponto/triagem/apto.html:298, app/static/pwa.js:200-210).
- **B3 — SEGURA.** A nova confirmação anuncia retirada do aviso e apaga todo o registro local, inclusive a foto. Regressão desta volta. (app/static/pwa.js:118,139,229-230).

Os três bloqueiam pelo PRINCÍPIO. Alterações gerais no servidor e no painel ficam na fila. (CLAUDE.md:166-175).

### 3. Trocas literais de produto

**app/static/pwa.js:182**
```js
const motivo = data?.status === 'ignorada_intervalo' ? 'Batida muito próxima de outra de tipo diferente já registrada.' : data?.erro || data?.mensagem || data?.detail || (data ? JSON.stringify(data) : 'HTTP ' + resp.status);
```

**app/static/pwa.js:210**
```js
if (!aviso) { if (el && fila.some(b => b.recusa)) el.append(Object.assign(document.createElement('a'), {href: '/ponto/bater-v2/', textContent: 'Batida recusada salva neste celular — conferir com o DP'})); return; }
```

**app/static/pwa.js:229**
```js
if (!await hxConfirmar('O DP já conferiu e acertou a batida das ' + hora + ' (' + (b.tipo === 'E' ? 'Entrada' : 'Saída') + ')' + data + ', feita neste celular? Ao confirmar, os dados locais desta batida serão apagados, inclusive a foto, se houver.', 'Já acertei com o DP')) return;
```

### 4. Trocas literais de teste [nao verificado]

Em `app/ponto/tests/test_fila_offline_recusa.py`:

```js
// 58
resultados.vazio = !!aviso()?.hidden && !texto(); const a = aviso(), el = $('indicador-conexao'); a.removeAttribute('id'); await atualizarIndicadorOffline(); resultados.vazio &&= !el.querySelector('a'); a.id = 'aviso-batidas-recusadas';
// 68
resultados.online = indicador().includes('Online') && !indicador().includes('Sincronizando'); a.removeAttribute('id'); await atualizarIndicadorOffline(); const link = el.querySelector('a'); resultados.online &&= link?.getAttribute('href') === '/ponto/bater-v2/' && link.textContent === 'Batida recusada salva neste celular — conferir com o DP' && !el.querySelector('b');
// 69
el.removeAttribute('id'); await atualizarIndicadorOffline(); a.id = 'aviso-batidas-recusadas'; await atualizarIndicadorOffline(); resultados.online &&= !a.hidden && texto().includes('Batida das 08:00'); el.id = 'indicador-conexao'; await sync(); resultados.pula = !envios.length;
// 71
[404,{erro:'Colaborador não encontrado.'}],[409,{erro:'conflito'}],[422,{erro:'inválida'}],[200,{status:'ignorada_intervalo',mensagem:'Entrada ja registrada as 10:00. Aguarde um instante antes de bater de novo.'}]];
// 77
resultados.definitivas = ids(recusadas) === '1,3,4,5,6,7,8,9' && recusadas.find(b => b.latitude === 9)?.recusa.motivo === 'Batida muito próxima de outra de tipo diferente já registrada.' && texto().includes('Batida muito próxima de outra de tipo diferente já registrada.') && !texto().includes('Aguarde um instante');
// 96
botao()?.click(); resultados.pergunta = !fundo.hidden && fundo.textContent.includes('O DP já conferiu e acertou a batida das 08:00 (Entrada), feita neste celular? Ao confirmar, os dados locais desta batida serão apagados, inclusive a foto, se houver.') && $('hx-confirma-sim').getClientRects().length > 0 && ids(await fila()) === '1,3,4,5,6,7,8,9';
```

- Sem ambos os elementos, retorna na linha 194. Sem `aviso`, a troca da linha 210 protege o acesso a `el`. O motivo do servidor continua passando por `textContent`. (app/static/pwa.js:193-221).
- O teste preserva os 20 resultados e as substituições acrescentam zero linhas ao tamanho atual. (app/ponto/tests/test_fila_offline_recusa.py:119, anexo x_6_recusada.diff).

### 5. DECIDIDO PELA LEI — CONTINUAR | contestável

Afetados, dias e minutos por competência [nao verificado]. Redução por impacto inferior a dez colaboradores [nao verificado].

As trocas cabem no teto informado e completam o aviso autorizado. (CLAUDE.md:274-281, anexo x_4_aval.txt:1). Comparação contra a base, execução dos testes e suíte verde [nao verificado]. [nao verificado]

## 30/12 09:19 · sessao fefb5e9dca81 · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 3 | proximo: desenho em leitura | onde: CLAUDE.md:32 [nao verificado]

1. **Aval compatível.** Ronald autorizou expressamente mais uma volta de 12 linhas de produto e 30 de teste (x_1_aval.txt:1). [nao verificado]
2. Escritor único, RED primeiro e construção em cópia respeitam a LEI-AKITA (CLAUDE.md:22-35).
3. Lista sem marcar leitura e conversa marcando somente o chamado correspondente respeitam app/docs/CORTES.md:3024.
4. O rito proposto é compatível com CLAUDE.md:150-154 e .claude/skills/raias-e-pouso/SKILL.md:41-48.

**Sobre as aberturas antigas**

Basta distinguir as anteriores ao marco de implantação. A casa já usa o instante de aplicação da migration registrado em `django_migrations` para separar acervo de registros novos (app/chamados/models.py:5091-5097). Dispensa regravar as antigas.

**Observações**

- O escritor existente é `nota.marcar_lidas`, idempotente (app/chamados/services/nota.py:132-138).
- Há proibição de migration no corte anterior da F5. eventual liberação no corte novo precisa ser conferida (app/docs/CORTES.md:2990).
- CENTRAL-LIMPA-E-LEVE-3012-0030 não localizado nesta cópia. Seu conteúdo permanece [nao verificado].

## 30/12 09:19 · sessao 32ec5070388a · O280 · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 3 | proximo: juntar a fatia 2 e cumprir os portões de pouso | onde: CLAUDE.md:166-178 [nao verificado]

**1. Nenhuma divergência encontrada.**

- Ronald autorizou expressamente a subida com as 32 sobras, destinando-as a uma fatia própria da O280. x_1_aval.txt:1; CLAUDE.md:173-174.
- O rito proposto respeita a suíte certificada, a leitura final independente e o merge com deploy no mesmo ato. .claude/skills/suite-e-pistas/SKILL.md:18-24; app/docs/LEIS.md:135.
- O teto de 30 linhas de produto e 30 de teste, o dossiê, o censo e o RED anterior à construção estão de acordo com o aval e as regras. x_1_aval.txt:1; CLAUDE.md:23-30,277-281. [nao verificado]
- A sombra do motor pagador comprova a conservação dos valores. A certificação do motor novo continua pela bateria da regra e pelas propriedades fixas. CLAUDE.md:39-57.

**2. As 32 sobras precisam estar no ar antes da primeira utilização do motor novo por folha, tela ou TXT.** As fatias 3 e 4 podem seguir após a subida da fatia 2, respeitada essa condição. x_1_aval.txt:1; CLAUDE.md:29.

**Observações**

1. O corte V3-PRIMEIRO-BLOCO-2912-2135 e a autorização anterior das fatias 3 e 4 estão [nao verificado].
2. O código da nova volta, suas provas, desempenho e ausência de consumidores em produção estão [nao verificado].
3. Os 18 casos indeterminados devem conservar destino registrado. A distribuição das 32 sobras por colaborador e competência está [nao verificado]. x_3_pergunta.md:1; CLAUDE.md:263-270.

## 30/12 09:17 · sessao e3cb2b29d31e · PWA-FILA-OFFLINE-400 · verificador · origem=Code

RESUMO: bloqueia 3 | fila 9 | proximo: corrigir aviso, motivo e confirmação | onde: app/static/pwa.js:182,210,229

**1. Os quatro pontos anteriores**

- P1 — Fechado. A frase admite que a batida pode já estar no espelho, inclusive após resposta perdida e posterior recusa cadastral. `app/static/pwa.js:220`, `app/api/views_core.py:406-416,533-549`
- P2 — Fechado. A recusa relê o item dentro da transação e jamais recria um item apagado. `app/static/pwa.js:135-143`
- P3 — Parcial. Celular, horário e tipo individualizam a batida. A confirmação ainda omite a destruição dos dados locais. `app/static/pwa.js:220-231`
- P4 — As duas ordens concorrentes estão exercitadas. O anexo relata testes verdes, mas a prova de `m6b_foto` permanece pendente. `app/ponto/tests/test_fila_offline_recusa.py:83-86`, `x_5_prova.txt:2-19`

**2. Concorrência**

- Confirmação primeiro: apaga, depois a recusa encontra o item ausente. Recusa primeiro: marca, depois a confirmação apaga. Nenhuma ressurreição. `app/static/pwa.js:135-143,175-183`
- Podem ocorrer dois POSTs. A mesma chave colaborador/instante tem restrição única. Fora das 48 horas, os horários efetivos podem divergir e permitir duplicação, risco anterior à obra. `app/static/pwa.js:150-174`, `app/ponto/models.py:111`, `app/api/hora_do_aparelho.py:139-153`, `app/ponto/registro_batida.py:187-203,229-232`

**3. Aviso**

- **BLOQUEIO 1 — Instrução enganosa.** A recusa por proximidade exibe a mensagem do servidor mandando aguardar e bater novamente, inclusive para uma batida de ontem. O aviso manda procurar o DP. `app/api/views_core.py:681-691`, `app/api/views.py:697-707`, `app/static/pwa.js:182,220-221`
- Substituir `app/static/pwa.js:182` por:
```js
const motivo = data?.status === 'ignorada_intervalo' ? 'Batida muito próxima de outra de tipo diferente já registrada.' : data?.erro || data?.mensagem || data?.detail || (data ? JSON.stringify(data) : 'HTTP ' + resp.status);
```
- Atualizar o motivo esperado em `app/ponto/tests/test_fila_offline_recusa.py:77` e simular a mensagem real na linha 71.
- **BLOQUEIO 2 — Recusa invisível no painel.** O indicador fica verde quando restam apenas recusadas. O painel padrão não contém o aviso, e a triagem redireciona automaticamente para ele. `app/static/pwa.js:200-210`, `app/templates/core/dashboard_colaborador_v2.html:17`, `app/core/views.py:278`, `app/templates/ponto/triagem/apto.html:291-298`
- Substituir `app/static/pwa.js:210` por:
```js
if (!aviso) { if (el && fila.some(b => b.recusa)) el.insertAdjacentHTML('beforeend', ' <a href="/ponto/bater-v2/">Batida recusada — conferir com o DP</a>'); return; }
```

**4. Confirmação**

- **BLOQUEIO 3 — Exclusão disfarçada de retirada de aviso.** A pergunta diz que o aviso sai, mas executa `delete` do registro inteiro, inclusive da foto guardada. Conferir com o DP também pode significar que o acerto ainda está pendente. `app/static/pwa.js:119,139,229-230`
- Substituir `app/static/pwa.js:229` por:
```js
if (!await hxConfirmar('O DP já conferiu e acertou a batida das ' + hora + ' (' + (b.tipo === 'E' ? 'Entrada' : 'Saída') + ')' + ' — ' + dia.toLocaleDateString('pt-BR') + ', feita neste celular? Ao confirmar, os dados locais desta batida serão apagados.', 'Já acertei com o DP')) return;
```
- Atualizar a asserção da pergunta para exigir também a informação sobre a exclusão dos dados. `app/ponto/tests/test_fila_offline_recusa.py:96`

**5. Retentativa**

- Batidas ainda não enviadas, falhas de rede, 401, 403 de sessão e redirecionamentos permanecem pendentes. Retentam na próxima sincronização disparada. `app/static/pwa.js:146-186,356-364`

**6. Atualização**

- A fila antiga é compatível com o JS novo. O banco continua na versão 2 e itens sem `recusa` continuam elegíveis para envio. `app/static/pwa.js:50-56,154`
- Ocorrência de versões misturadas em aparelhos reais [nao verificado].

**7. Prova concorrente**

- Sim. O primeiro fetch aguarda `espera`, o segundo recebe `cedo` e termina antes de `solta()`. A inversão dos retornos exercita ambas as ordens. `vez === 2` conta efetivamente os dois envios simulados. `app/ponto/tests/test_fila_offline_recusa.py:24-25,83-86`
- Efeitos concorrentes no servidor real [nao verificado].

**8. Teto**

- O anexo informa 74 linhas adicionadas de produto e 120 de teste. A cópia confirma as 120 de teste. As correções propostas substituem linhas existentes. Comparação independente contra a base integral [nao verificado]. `x_5_prova.txt:20-24` [nao verificado]

**Fila (9)**

1. Deduplicação de toques distintos. `app/api/views_core.py:533-549`
2. Idempotência fora das 48 horas. `app/api/hora_do_aparelho.py:139-153`
3. Cliente legado ainda capaz de apagar recusadas. `x_1_recusada.diff` (trecho removido)
4. Autoria da fila por colaborador, reservada ao segundo defeito. `x_4_aval.txt:1`
5. Barreiras cadastrais e colisões anteriores. `app/api/views_core.py:406-416,677-691`
6. Câmera obrigatória na triagem offline. `app/templates/ponto/triagem/apto.html:239-258`
7. Provas pendentes de foto e triagem. `x_5_prova.txt:12-19`, `app/ponto/tests/test_fila_offline_recusa.py:115-120`
8. Retentativa dependente de novo gatilho. `app/static/pwa.js:16,356-364`
9. Aviso desatualizado em outra aba aberta após exclusão. `app/static/pwa.js:229-231,356-364`

Produção e execução independente das provas [nao verificado].

## 30/12 09:16 · sessao 39eefe372d0e · CRON-NAO-CABE-SOMBRA-155-MIN · verificador · origem=Code

RESUMO: B1 e B3 antigos na origem, B2 novo | continuar | segura 2 | proximo: trocas de linha | onde: bin/sombra.sh:478-480,555,589

**1. Mesma classe? Sim.** A primeira leitura encontrou um carimbo que bloqueia pouso indevidamente (x_2_leitura_um.md:13-18). A segunda encontrou outro caso de bloqueio indevido por ausência de base (x_3_leitura_dois.md:29-31). [nao verificado]

**2. Origem e julgamento pelo princípio**

- **B1 — Antigo na origem.** Os dois comandos já pertencem ao bloco e os retornos 0 e 2 já são aceitos. Sua leitura procede. Contudo, E-4 exige expressamente que erro técnico conserve a pendência. A quitação introduzida nesta obra descumpre essa entrega obrigatória. **Segura.** (app/config/crons.py:608,1959,2075-2120; x_5_sombra_no_ar.sh:510-518; x_4_decisoes.md:6; x_7_principio.md:8-10).
- **B2 — Novo.** O primeiro `--completa` pode terminar sem base, e o incremental seguinte rearma a pendência, bloqueando inclusive pousos inertes. **Segura.** (bin/sombra.sh:215,476-481,648-650).
- **B3 — Antigo.** O incremental anterior já preservava o OK quando falhava antes do carimbo final. O portão anterior já aceitava esse OK. Regressão efetiva ou ocorrência em produção [nao verificado]. **Fila ESMERIL — SOMBRA-INCREMENTAL-FALHA-CONSERVA-OK.** (x_5_sombra_no_ar.sh:196-217,545-568; x_7_principio.md:11-15).

**3. Trocas literais**

B1 — Inserir após `bin/sombra.sh:555` conforme a segunda leitura.

```sh
case "$cmd:$rc" in
  selo_leitores_no_mesmo_numero:0)
    grep -q "^SELO VERDE:" "$log" || rc=1 ;; [nao verificado]
  selo_leitores_no_mesmo_numero:2)
    { grep -q "^SELO VERMELHO: [0-9][0-9]* divergencia(s)" "$log" &&
      ! grep -q "sem medicao valida" "$log"; } || rc=1 ;;
  auditar_invariantes_chamados:0|auditar_invariantes_chamados:2)
    grep -q "^ERR " "$log" && rc=1 ;;
esac
```

Prova por troca em `bin/tests/test_sombra_pendentes.sh`:

- L45 → `selo_leitores_no_mesmo_numero) touch "$FIXTURE/logs/relavrou"; [ "${FALHA_SELO:-0}" = 0 ] || { echo 'SELO VERMELHO: 1 empresa sem medicao valida'; exit 2; }; echo 'SELO VERDE:';;`
- L49 → `auditar_invariantes_chamados) [ "${FALHA_AUDITORIA:-0}" = 0 ] || echo 'ERR I1';; fim) exit "${RC_FIM:-0}";;`
- L109 → `for falha in lista erro falta carimbo selo auditoria; do`
- L111 → conservar os casos existentes e acrescentar `selo) FALHA_SELO=1 recusa --completa;; auditoria) FALHA_AUDITORIA=1 recusa --completa;;`
- L113 → conservar a condição e acrescentar `\|selo_leitores_no_mesmo_numero\|auditar_invariantes_chamados` ao padrão do `grep`.

B2 — Confirmo a troca proposta.

- Retirar L478-480 de `bin/sombra.sh`.
- Após L481, inserir:

```bash
  local base
  base="$(git rev-parse HEAD)" || falhou "commit da arvore ensaiada" [nao verificado]
```

- L589 → `"SOMBRA_BASE_COMMIT=$base" "SOMBRA_PENDENTES=\"$pendentes_final\"" "SOMBRA_STATUS=$status"; then`

Prova por troca em `bin/tests/test_sombra_pendentes.sh`:

- L115 → `cp logs/reduzido .sombra_stamp; cp logs/noite "$tsv"; sed -i '/^SOMBRA_BASE_COMMIT=/d' .sombra_stamp; sombra --completa; grep -qx "SOMBRA_BASE_COMMIT=$ar" .sombra_stamp`
- L116 → `sombra --refazer --incremental; grep -qxF "$pend" .sombra_stamp; recusa --conferir --inteiro; sombra --conferir --sobe "$inert"`

**4. Sentido da base**

Após a quitação, a base deve representar a árvore em que os **dois comandos pendentes rodaram**. O prefixo do bloco conserva seu resultado anterior. A correspondência exata entre HEAD e a árvore viva ensaiada é [nao verificado]. (bin/sombra.sh:203,510-518,648-656).

Uma completa fracassada pode gravar base nova com pendência aberta e `STATUS=FALHOU`. Isso não libera pouso, pois a conferência exige OK antes de examinar qualquer diff. (bin/sombra.sh:578-589,628,639,709-712).

**5. Decisão — continuar.** As trocas propostas acrescentam 11 linhas de instrumento, retiram duas e preservam a quantidade de linhas de teste. Execução dos testes e contagem final [nao verificado]. Nenhum arquivo alterado. [nao verificado]

## 30/12 09:13 · sessao e9eb06929b53 · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: achado | proximo: Code rodar suíte e mutantes | onde: app/chamados/services/raiox.py:171

Diff entregue na cópia, sem commit. Os 13 arquivos alterados passaram pela análise sintática. Suíte e mutantes [nao verificado], conforme o rito solicitado. [nao verificado]

## Apetite da obra

`git diff --numstat af5ba51c5332ac08d0a4441f19547f51f2ff2c0b`

**Produto: 395/400. Testes: 500/500.** [nao verificado]

```text
2    1   app/chamados/catalogo/motor.py
42   9   app/chamados/juizes.py
5    1   app/chamados/management/commands/encerrar_por_competencia_trancada.py
21   0   app/chamados/migrations/0065_competencia_arquivada.py
54   12  app/chamados/models.py
5    2   app/chamados/services/carga_pergunta_viva.py
132  26  app/chamados/services/competencia_trancada.py
4    4   app/chamados/services/disputa_emissao.py
1    1   app/chamados/services/janela_colab.py
16   4   app/chamados/services/raiox.py
1    1   app/chamados/tests/e3_c8b_apoio.py
424  0   app/chamados/tests/test_arquivo_competencia.py
1    0   app/chamados/tests/test_e1_v9.py
1    1   app/chamados/tests/test_e2_tarefa_do_dia.py
1    1   app/chamados/tests/test_e3_r3_c7_sem_banco.py
1    1   app/chamados/tests/test_e4_backfill_porta_c3.py
9    7   app/chamados/tests/test_e4b_classe_e_memoria.py
6    4   app/chamados/tests/test_o44_tranca_nao_barra_o_toque.py
2    2   app/chamados/tests/test_porta_confere_trava_entrega.py
54   0   app/chamados/tests/test_smoke_central_limpa.py
1    0   app/chamados/urls.py
59   7   app/chamados/views_arquivar.py
2    1   app/core/portas.py
21   0   app/templates/chamados/partials/_arquivo_meses.html
30   2   app/templates/chamados/partials/_busca_arquivados.html
```

## Decisões

| Item | Cura por leitura |
|---|---|
| A-1 | `Exists` integra a consulta das candidatas. Somente perguntas com possibilidade de arquivo são carregadas com `only`. `app/chamados/services/raiox.py:166` |
| A-2 | Uma consulta em lote para as competências ausentes do memo. A diferença de duas consultas entre cinco casos e um caso continua aplicável. `app/chamados/juizes.py:1250`, `app/chamados/tests/test_resolver_lista_autoridades.py:930` |
| A-3 | A reabertura usa `fio_vivo`. `app/chamados/services/competencia_trancada.py:404` |
| A-4 | Quatro leitores declarados no selo. `app/chamados/tests/test_o44_tranca_nao_barra_o_toque.py:370`, `:380`, `:381`, `:404` |
| A-5 | Dublês aceitam os argumentos adicionais. Modelo de arquivo substituído nos testes sem banco. `app/chamados/tests/e3_c8b_apoio.py:124`, `app/chamados/tests/test_e4b_classe_e_memoria.py:344` |
| A-6 | `dias_trancados` resolve o chamado da pergunta quando precisa julgar o resgate. Os quatro leitores usam essa porta. `app/chamados/juizes.py:1261` |
| A-7 | Intervenção restrita aos leitores, ao uso de `fio_vivo` e aos testes. Porta de escrita em `app/chamados/services/competencia_trancada.py:231` preservada. |

## Falhas de x_2

Correspondência conferida por leitura. Resultado executado [nao verificado].

| Falha | Linha que trata a causa |
|---|---|
| `test_B_complemento_textual_real_C6_com_e_sem_carga` | `app/chamados/tests/e3_c8b_apoio.py:124` |
| `test_ausencia_alimentada_nao_pode_sumir_ou_ser_de_outro_colab` | `app/chamados/services/carga_pergunta_viva.py:91` |
| `test_carga_da_tarefa_pergunta_ao_c6_avulso_lote_e_idempotencia` | `app/chamados/tests/e3_c8b_apoio.py:124` |
| `test_memo_avulso_nao_contamina_nem_e_contaminado_pela_carga` | `app/chamados/services/carga_pergunta_viva.py:91` |
| `test_recorte_exato_de_ausencias_inclusive_sobreposicao_e_range_malformado` (2 subcasos) | `app/chamados/services/carga_pergunta_viva.py:91` |
| `test_slot_hora_noturno_alimenta_grade_vinculo_e_plantio_reais` | `app/chamados/services/carga_pergunta_viva.py:91` |
| `test_testemunha_N1_N4_leituras_constantes_e_mesmo_veredito` | `app/chamados/services/carga_pergunta_viva.py:91` |
| `test_testemunhas_de_materializacao_com_e_sem_carga` (5 subcasos) | `app/chamados/services/carga_pergunta_viva.py:91` |
| `test_tranca_carregada_e_mesmo_c6` | `app/chamados/services/carga_pergunta_viva.py:91` |
| `test_turno_textual_fechado_e_trilha_com_e_sem_carga` (3 subcasos) | `app/chamados/services/carga_pergunta_viva.py:91` |
| `test_RED_CF_recebe_instante_e_avulso_conserva_borda` | `app/chamados/services/carga_pergunta_viva.py:91` |
| `test_RED_geradora_estrangeira_mesmo_carregador` | `app/chamados/services/carga_pergunta_viva.py:91` |
| `test_BR1_RED_plano_le_so_perguntas_candidatas` | `app/chamados/services/raiox.py:171` |
| `test_R1_RED_plano_todos_le_cada_pergunta_no_maximo_uma_vez` | `app/chamados/services/raiox.py:171` |
| `test_BR5_MORDE_dois_instantes_de_selecao` | `app/chamados/services/raiox.py:173` |
| `test_BR5_MORDE_universo_inicialmente_vazio` | `app/chamados/services/raiox.py:173` |
| `test_RED_tranca_nao_le_o_dia_civil_da_conversa` | `app/chamados/tests/test_e1_v9.py:426` |
| `test_RED_S143_retira_avulso_com_memo_do_ato_sem_aquecer_cargas` | `app/chamados/tests/test_e4b_classe_e_memoria.py:344` |
| `test_RED_snapshot_e_copia_nao_aquece_fonte_e_app_segue_fresco` | `app/chamados/tests/test_e4b_classe_e_memoria.py:344` |
| `test_RED_snapshot_restaura_contexto_no_erro` | `app/chamados/tests/test_e4b_classe_e_memoria.py:344` |
| `test_RED_C7_nao_herda_consulta_externa` | `app/chamados/tests/test_e4b_classe_e_memoria.py:344` |
| `test_RED_C7_rele_reabertura_apos_cargas` | `app/chamados/tests/test_e4b_classe_e_memoria.py:344` |
| `test_RED_C7_rele_tranca_apos_cargas` | `app/chamados/tests/test_e4b_classe_e_memoria.py:344` |
| `test_RED_sem_mudanca_duas_leituras_para_tres_perguntas` | `app/chamados/tests/test_e4b_classe_e_memoria.py:344` |
| `test_RED_tranca_restaura_contexto_na_recusa_e_no_erro` | `app/chamados/tests/test_e4b_classe_e_memoria.py:490` |
| `test_RED_tranca_unica_cobre_duas_cargas_sem_colapsar_instancias` | `app/chamados/tests/test_e4b_classe_e_memoria.py:490` |
| `test_mutantes_mordem_no_assert_pretendido` (`tranca_volta_avulsa`, `tranca_so_ancoradas`) | `app/chamados/tests/test_e4b_classe_e_memoria.py:490` |
| `test_RED_costura_rele_o_dono_sob_a_trava` | `app/chamados/tests/test_porta_confere_trava_entrega.py:37` |
| `test_RED_fechar_rele_o_dono_sob_a_trava` | `app/chamados/tests/test_porta_confere_trava_entrega.py:37` |
| `test_RED_plantio_rele_o_dono_sob_a_trava` | `app/chamados/tests/test_porta_confere_trava_entrega.py:37` |
| `test_RED_orfas_rele_o_dono_sob_cada_trava` | `app/chamados/tests/test_porta_confere_trava_entrega.py:37` |
| `test_veredito_entrega_ao_c20_o_dono_carregado_sob_a_trava` | `app/chamados/tests/test_porta_confere_trava_entrega.py:46` |
| `test_nenhuma_reducao_de_pergunta_viva_fora_de_fio_vivo` | `app/chamados/services/competencia_trancada.py:404` |
| `test_quem_le_a_tranca_em_producao` | `app/chamados/tests/test_o44_tranca_nao_barra_o_toque.py:370–404` |
| `test_TETO_json_loads_por_pergunta` | `app/chamados/services/raiox.py:174` |
| `test_custo_motivos_mistos_empresas_e_competencias` | `app/chamados/juizes.py:1250` |

O RED novo exige duas consultas sem arquivo, igualdade de custo entre 5 e 50 perguntas com arquivo e os conjuntos corretos de créditos. `app/chamados/tests/test_arquivo_competencia.py:225`.

A asserção do avulso passou a conferir também o novo argumento exato `perguntas=[p]`, em `app/chamados/tests/test_e2_tarefa_do_dia.py:1222`.

## Seis defeitos a plantar

| Arquivo e linha | Trecho literal → troca | Caso que deve cair |
|---|---|---|
| `app/chamados/services/raiox.py:173` | `pk__in=[p[5] for p in linhas if p[6]]` → `pk__in=[p[5] for p in linhas]` | RED novo, teto de duas consultas |
| `app/chamados/services/raiox.py:178` | `_vivas = [p[:6] for p in linhas if p[5] not in excluidas]` → `_vivas = [p[:6] for p in linhas]` | RED novo, crédito arquivado indevido |
| `app/chamados/services/raiox.py:170` | `mes_absoluto__lte=mes_civil + 1` → `mes_absoluto__lte=mes_civil` | RED novo, corte que atravessa mês civil |
| `app/chamados/juizes.py:1253` | Bloco `da_vez.update({('arquivo', e, m, a): em ...})` → consulta individual por chave de `faltam_arquivo`, conforme abaixo | `test_custo_motivos_mistos_empresas_e_competencias` |
| `app/chamados/juizes.py:1380` | `dias_trancados(pares, perguntas=perguntas)` → `dias_trancados(pares)` | `test_RED_05_resgate_individual_e_segunda_passada` |
| `app/chamados/services/competencia_trancada.py:404` | `fio_vivo(d.perguntas.all())` → `any(pergunta_viva(q) for q in d.perguntas.all())`, ajustando o import correspondente | `test_nenhuma_reducao_de_pergunta_viva_fora_de_fio_vivo` |

Troca literal do quarto mutante:

```python
        da_vez.update({('arquivo', e, m, a): em for e, m, a, em in CompetenciaArquivada.objects.filter(
            empresa_id__in={k[1] for k in faltam_arquivo}, mes__in={k[2] for k in faltam_arquivo}, ano__in={k[3] for k in faltam_arquivo}
        ).values_list('empresa_id', 'mes', 'ano', 'arquivado_em')})
```

Por:

```python
        for ka in faltam_arquivo:
            da_vez[ka] = CompetenciaArquivada.objects.filter(
                empresa_id=ka[1], mes=ka[2], ano=ka[3]).values_list(
                    'arquivado_em', flat=True).first()
```

Morte dos seis mutantes [nao verificado]. Certificação pendente do Code e do opus verificador.

## 30/12 09:12 · sessao 0e6860bfe8bc · CRON-NAO-CABE-SOMBRA-155-MIN · verificador · origem=Code

RESUMO: bloqueia 3 | fila 4 | proximo: corrigir a quitacao dos pendentes | onde: bin/sombra.sh:215,555,587

### 1. Os cinco consertos

- **V1 — Fecha.** Arquivos soltos na raiz deixam de contar. Caddyfile e JSON são inertes. O leitor direto do JSON encontrado é `app/config/crons.py:155-169`. Dependências transitivas exaustivas [nao verificado]. `bin/sombra.sh:633-658`.
- **V2 — Fecha o defeito original.** A completa conserva OK durante a execução e carimba FALHOU se o bloco devolver erro. `bin/sombra.sh:476-481,703-713`.
- **V3 — Fecha o caso do candidato igual ao ar.** Os dois diffs são obrigatórios. Base ausente ou desconhecida reprova. Há uma regressão descrita abaixo. `bin/sombra.sh:648-668`.
- **V4 — Fecha.** Ambos os modos recusam árvore alternativa antes de alterar banco ou carimbo. `bin/sombra.sh:674-678`.
- **V5 — Fecha por leitura.** `bash` e `-n` pertencem à lista permitida pelo selo. Execução desse selo [nao verificado]. `bin/placar_code.sh:155-156`, `bin/tests/test_placar_conta_o_retido_do_lastro.sh:463-485,630`.

### 2. Bloqueios novos e trocas literais

**B1 — A completa pode quitar uma medição tecnicamente fracassada.**
- O selo dos leitores termina com rc 2 quando uma medição levanta exceção, ou rc 0 quando retorna sem veredito. A auditoria registra exceções como `ERR`, podendo terminar com rc 0. Ambos quitam a pendência. `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:266-285,383-407`, `app/chamados/management/commands/auditar_invariantes_chamados.py:566-575,1870-1897`, `bin/sombra.sh:555-589`.
- Inserir após `bin/sombra.sh:555`, preservando os alarmes de negócio.

```bash
case "$cmd:$rc" in
  selo_leitores_no_mesmo_numero:0)
    grep -q "^SELO VERDE:" "$log" || rc=1 ;; [nao verificado]
  selo_leitores_no_mesmo_numero:2)
    { grep -q "^SELO VERMELHO: [0-9][0-9]* divergencia(s)" "$log" &&
      ! grep -q "sem medicao valida" "$log"; } || rc=1 ;;
  auditar_invariantes_chamados:0|auditar_invariantes_chamados:2)
    grep -q "^ERR " "$log" && rc=1 ;;
esac
```

**B2 — O primeiro carimbo quitado continua sem base.**
- Após a primeira completa, um incremental bem-sucedido recoloca os pendentes. Todos os pousos, inclusive inertes, passam a ser recusados por ausência de base. `bin/sombra.sh:215,476-481,587-589,648-650`.
- Mover `local base` e `base="$(git rev-parse HEAD)" || falhou "commit da arvore ensaiada"` para imediatamente após o `fi` da linha 481. Eliminar o carimbo isolado da linha 480 e acrescentar `"SOMBRA_BASE_COMMIT=$base"` ao carimbo final da linha 587. [nao verificado]

**B3 — Incremental fracassado pode receber certificação inteira.**
- A cópia altera o banco antes da máscara e do selo pessoal. Se estes falharem, permanece o OK anterior. A completa aceita esse estado e pode quitar os pendentes. `bin/sombra_incremental.sh:68-77`, `bin/sombra.sh:215-230,707-713`.
- Mover `local st_ant; st_ant="$(sed -n 's/^SOMBRA_STATUS=//p' "$STAMP")"` da linha 227 para antes da 215. Trocar a linha 215 por `carimbar "SOMBRA_PENDENTES=\"$SOMBRA_PENDENCIAS\"" "SOMBRA_STATUS=FALHOU" || falhou "carimbo do incremental"`. O carimbo final restaura o status anterior após o selo.

### 3. Primeiro dia

- **Aceita o formato antigo**, desde que seja de hoje, OK e o banco responda. Campo ausente significa pendência. A base só é exigida pelo portão de pouso. `bin/sombra.sh:133-138,605-630,648-650,707-708`.
- Regenera a lista vigente, encontra o primeiro dos dois comandos, conserva o prefixo do TSV anterior e roda todo o restante. Se o prefixo divergir da lista vigente, reprova. `bin/sombra.sh:497-518,579-585`.
- Terminando com sucesso, grava pendentes vazios, republica a captura e libera `--conferir`, ressalvados B1 e B2. Existência do TSV correto de hoje [nao verificado]. `bin/sombra.sh:584-592,643-644`.
- A madrugada seguinte refaz a cópia, rearma os pendentes e registra HEAD no bloco reduzido. Término antes das 04:45 [nao verificado]. `app/config/crons.py:403-404`, `bin/sombra.sh:361,476-481`.
- Falha técnica impede repetir diretamente `--completa`. A recuperação prevista é `--refazer && --bloco && --completa`, ou restaurar o instrumento anterior se a janela acabou. `bin/sombra.sh:678-713`.

### 4–5. Horário e interrupção

- Trava exclusiva, espera padrão de 1.800 segundos. A hora é conferida depois de adquirir a trava. Com estimativa de 55 minutos, começar até 22:25, ou solicitar a trava até 21:55 considerando a espera máxima. Prazo real [nao verificado]. `bin/sombra_trava.sh:18-35`, `bin/sombra.sh:704-706`.
- Carimbo atômico e prefixo recuperável. O teste de interrupção comprova ambos no dublê. Não há restauração do banco ao ponto anterior ao sufixo. Repetibilidade de todas as escritas e encerramento do container sob `kill` real [nao verificado]. `bin/sombra.sh:90-104,195-205,510-511`, `bin/tests/test_sombra_pendentes.sh:100-105`.

### 6–8. Leitores, testes e tamanho [nao verificado]

- O parser Python aceita campos adicionais. Os consumidores de dinheiro exigem inteiro. `app/core/sombra_cobertura.py:15-23`, `bin/trava.sh:52`, `bin/simular_folha.sh:68`, `bin/diff_janela_he_total.sh:19`.
- As asserções antigas de status, retorno e publicação continuam presentes. Os selos de captura e guarda única são compatíveis por leitura. `bin/tests/test_sombra_bloco_falhou_rc.sh:75-87`, `bin/tests/test_sombra_captura_teste.sh:44-63,85-99`, `bin/tests/test_sombra_guarda_num_sitio.sh:25-33`.
- A prova fornecida registra 20 mutantes detectados e um sobrevivente explicado pelo tratamento externo. Faltam casos para B1–B3. O teste usa comandos e banco simulados. `x_5_prova.txt:2-24` (anexo), `bin/tests/test_sombra_pendentes.sh:16-53,109-117`.
- **Teto respeitado.** 147 linhas adicionadas ao instrumento e 120 aos testes, contando as duas adicionadas ao selo antigo. `x_5_prova.txt:31-38` (anexo). [nao verificado]

### Fila

- **Q1 — Esteiras históricas:** corrigir leitores antigos se reativados. Atividade atual [nao verificado]. `fatias_agendadas/o135-teto20/esteira.sh:81`, `fatias_agendadas/abono-no-ar/esteira.sh:30`.
- **Q2 — Prazo:** impedir que a completa iniciada antes das 23:20 atravesse a janela noturna. `bin/sombra.sh:704-706`.
- **Q3 — Medição:** confirmar redução efetiva da duração noturna. `bin/crons_duracao.py:96-116`.
- **Q4 — Interrupção real:** provar repetibilidade do banco e republicação da captura após interrupção entre carimbo e publicação. `bin/sombra.sh:587-592,713`.

## 30/12 09:07 · sessao e89894140e5d · HAIKU-OPERADOR-FAZ · verificador · origem=Code

RESUMO: bloqueia 3 | fila 4 | proximo: corrigir as três regressões | onde: app/core/views_ia.py:948

**1. Sim digitado — BLOQUEIO 1**

- Sim. Sem proposta alguma, o código agora intercepta a conversa e responde como se houvesse proposta vencida. Viola B-2 e o comportamento anterior. `views_ia.py:943-949`, `app/docs/CORTES.md:2803`.
- Troca literal em `app/core/views_ia.py:948`:
  - Sai `or (sim and not identidade)):`
  - Entra `or (sim and not identidade and PROPOSTA_NA_SESSAO in request.session)):`

**2. Cancelamento — BLOQUEIO 2**

- Sem proposta e sem ação em curso, "cancela" deixou de chegar ao modelo. `app/core/views_ia.py:973-980`.
- Troca literal em `app/core/views_ia.py:973`:
  - Sai `if cancelar:`
  - Entra `if cancelar and (proposta or _ik_estado):`
- A perda do nome da ação e da pessoa atende B-4. A tela exibe e guarda a resposta no histórico. Os testes existentes cobram o motivo e a trilha guarda campos próprios. `app/templates/core/_copiloto.html:160-193`, `app/core/tests/test_haiku_cirurgico.py:246`, `app/core/intake_conversa.py:79-85`.

**3. Consumo do sim**

- Para a mesma identidade, a trava, a releitura da sessão e a trilha persistente impedem uma segunda aplicação, inclusive após restaurar a proposta consumida. Concorrência efetivamente executada [nao verificado]. `app/core/views_ia.py:250-271`.
- Recusas do juiz consomem a confirmação, informam a recusa e permitem novo pedido. `app/core/views_ia.py:957-964`, `:758-759`, `:1110-1111`.
- Sim, `ia_sim` fica registrado mesmo quando `respondeu=0` ou o escritor recusa. Registra o consumo da confirmação. A fase `aplicada` depende do retorno do escritor. `app/core/views_ia.py:264-265`, `:954-964`.
- **Fila 1 — IA-SESSAO-SOBRESCRITA.** A sessão inteira ainda é salva a partir da fotografia carregada pela requisição. Alterações concorrentes de outras chaves podem ser perdidas, como já podiam anteriormente. `app/core/views_ia.py:259-270`, `app/holerite/views.py:1735`, `app/config/settings/base.py:144`.
- **Fila 2 — IA-ERRO-RESULTADO-INCERTO.** Exceção inesperada produz aviso genérico no navegador. No lote pode haver processamento parcial. Caminho anterior preservado. `app/chamados/services/validacao.py:1346`, `app/templates/core/_copiloto.html:194`.

**4. Visibilidade**

- Busca inicial, prévia e confirmação filtram a pessoa. O período aquisitivo está vinculado ao colaborador em ambas as etapas. `app/core/views_ia.py:375`, `:505-509`, `:591`, `:746`.
- "Pessoa indisponível." abrange pessoa excluída ou fora da visão, sem confirmar sua existência atual. `app/core/views_ia.py:167-168`.
- **Fila 3 — IA-LEMBRETE-VISIBILIDADE.** Estado anteriormente guardado pode repetir nome ou homônimos cuja visibilidade mudou. O caminho do lembrete permaneceu igual. `app/core/views_ia.py:987`, `app/core/intake_conversa.py:33-38`, `:70-76`.
- **Fila 4 — IA-ATALHO-LOTE-VISIBILIDADE.** O antigo botão Validar em lote possui porta própria, lista global com nomes e escrita sem esse novo recorte. `app/templates/core/_copiloto.html:231-260`, `app/chamados/views_cobrar.py:342-408`.

**5. Lote**

- Para quem enxerga todos, permanecem a mesma fila, ordem e teto de 200. `app/chamados/juizes.py:1998-2003`, `app/chamados/services/validacao.py:1587-1615`, `app/chamados/views_cobrar.py:464`.
- Já havia materialização em Python. Agora acrescenta-se o conjunto de IDs visíveis e outra filtragem linear, poupando a classificação das perguntas excluídas. Custo real [nao verificado]. `app/core/views_ia.py:148-150`.

**6. Extração do nome — BLOQUEIO 3**

- A expressão nova prioriza "semana" ou "12x36" sobre o nome reconhecido pelo extrator anterior. Regressão na resolução da pessoa. `app/core/views_ia.py:300-315`, `:364-365`.
- Troca literal em `app/core/views_ia.py:365`:
  - Sai `termo = trecho[1] if trecho else _termo_de_pessoa_no_core(texto, primeira)`
  - Entra `termo = _termo_de_pessoa_no_core(texto, primeira) or (trecho[1] if trecho else None)`

**7. Tela**

- Texto e rótulos entram por `textContent`. Os novos botões desaparecem no envio seguinte e no recarregamento. `app/templates/core/_copiloto.html:143-193`.
- Altura mínima de 36 px implementada. Geometria efetiva em 375 px [nao verificado]. `app/templates/core/_copiloto.html:165`, `app/core/tests/test_smoke_operador_botoes.py:49-51`.
- O campo legado `botao` permanece. A confirmação digitada de uma proposta nova continua compatível com a página antiga. Proposta legada sem identidade é recusada conforme B-7. `app/core/views_ia.py:546`, `:943-956`.

**8. Testes** [nao verificado]

- Os dez mutantes descritos têm asserções capazes de detectar as alterações plantadas. Resultado efetivo [nao verificado]. `app/core/tests/test_ia_botoes_da_proposta.py:54-164`, `app/core/tests/test_smoke_operador_botoes.py:37-59`.
- O teste antigo do sim solto passa mesmo com o bloqueio 1, pois verifica apenas ausência de escrita. Trocar `esc.assert_not_called()` por `self.assertEqual((esc.call_count, _ch.call_count), (0, 1))`. `app/core/tests/test_ia_escreve_com_sim.py:73-76`.
- Faltam provas de cancelamento sem estado, precedência do extrator antigo e concorrência real [nao verificado].
- Nenhuma asserção removida nos três testes alterados. O perfil e as perguntas da fixture permitem alcançar os gates originais. `app/core/tests/test_ia_escala_com_sim.py:124-130`, `app/core/tests/test_ia_intake.py:135-139`, `app/core/tests/test_ia_escreve_com_sim.py:146-149`, `:229-234`.

**9. Escopo e tamanho**

- 110 linhas de produto e 230 de testes conforme o diff fornecido. Medição independente [nao verificado]. [nao verificado]
- B-6 diverge literalmente quanto à recuperação da conversa. A página vazia preserva a escolha expressa do corte anterior. `app/docs/CORTES.md:2802`.
- Os três bloqueios corrigem regressões por substituições de igual número de linhas, conforme o PRINCÍPIO. `CLAUDE.md:166-172`.

Suíte, mutantes, navegador e produção [nao verificado]. [nao verificado]

## 30/12 09:04 · sessao 9322bd3c189c · PWA-FILA-OFFLINE-400 · verificador · origem=Code

RESUMO: mesma classe sim | continuar | bloqueia 3 | proximo: corrigir as três regressões dentro do teto e repetir a prova | onde: app/static/pwa.js:135-234

**1. Classe**

- x_1: “o novo `else` apaga inclusive essa posição válida”. `x_1_leitura_anterior.md:16` (anexo).
- x_2: “executa `put` sobre sua cópia antiga, recriando o item”. `x_2_leitura_de_agora.md:20` (anexo).
- Mesma classe de regressão: uma operação concorrente modifica indevidamente um estado válido. Dispara o LAÇO. `CLAUDE.md:222-227`

**2. Bloqueios pelo PRINCÍPIO**

- **P1 — SIM.** A recusa cadastral precede a deduplicação. A mensagem nova pode induzir ao acerto de uma batida já registrada. Há uma correção importante na premissa: a versão anterior apagava 400 e sucessos HTTP, mas conservava 403 para nova tentativa. A suspensão desse reenvio foi prevista expressamente no desenho. `app/api/views_core.py:406-416,533-549`, `app/static/pwa.js:158-179` (versão anterior, anexo x_3), `x_4_decisoes.md:4`.
- **P2 — SIM.** A concorrência já existia. Ressuscitar um item confirmado mediante `put` é regressão introduzida pela peça. `app/static/pwa.js:135-140,176-183,356-364`
- **P3 — SIM.** A nova exclusão manual alcança inclusive recusadas que anteriormente permaneciam na fila. A mensagem “seu ponto” atribui implicitamente a batida à conta que lê o aviso. A confirmação genérica agrava esse risco. `app/static/pwa.js:113-119,220-234`
- **P4 — NÃO.** A cura da pergunta ficou verde com 33 testes. O anexo também informa 11 mutantes derrubados. Suíte integral verde [nao verificado]. `x_6_prova_e_aval.txt:2-16` [nao verificado]

**3. Consertos literais**

P1 e P3 — substituir somente `app/static/pwa.js:220` por:

```js
linha.textContent = 'Batida das ' + hora + ' feita neste celular: o servidor recusou o envio. Ela continua salva neste celular e pode já estar registrada. Confira o espelho com o DP. ' +
```

Conservar tipo, data e motivo da linha 221. Substituir `app/static/pwa.js:229` por:

```js
if (!await hxConfirmar('Confirma que o DP conferiu e acertou a batida feita neste celular às ' + hora + ' (' + (b.tipo === 'E' ? 'Entrada' : 'Saída') + ')' + data + '?', 'Já acertei com o DP')) return;
```

Isso corrige a atribuição implícita e exige confirmação individualizada. Impedir tecnicamente a exclusão por outra conta exige a autoria, reservada pelo aval ao segundo defeito. `app/static/pwa.js:113-119`, `x_6_prova_e_aval.txt:17`

P2 — substituir as três linhas `app/static/pwa.js:138-140` por:

```js
const store = tx.objectStore('batidas_pendentes');
const req = remover ? store.delete(b.id) : store.get(b.id);
if (!remover) req.onsuccess = () => { if (req.result) store.put({...req.result, recusa: b.recusa}); };
```

- Confirmação primeiro: a leitura posterior encontra o item ausente e a recusa não o recria.
- Recusa primeiro: a confirmação posterior apaga o item marcado.
- Ambas as ordens ficam cobertas pela mesma transação `readwrite`, preservando os campos do item existente. `app/static/pwa.js:135-143`
- Execução dessa correção [nao verificado].

**4. Provas faltantes dentro das 120 linhas**

- **P1:** na linha 78, simular resposta perdida para o item 3 antes do 403. Na linha 80, acrescentar à asserção existente a presença do motivo cadastral e da informação de que a batida pode já estar registrada. Atualizar o texto esperado nas linhas 67 e 93. Mutante: restaurar mensagem que induz à conclusão de batida ausente. `app/ponto/tests/test_fila_offline_recusa.py:67-93`
- **P2:** permitir resposta assíncrona controlada no dublê da linha 24. Antes da recarga da linha 91, semear um item, suspender seu primeiro fetch, completar a segunda sincronização e liberar o primeiro. Repetir invertendo `ok` e 400. Nas duas ordens, exigir ausência do item, incorporando o resultado a `resultados.confirmadas`. Mutantes: restaurar `put(b)` incondicional e impedir a exclusão de item já marcado. `app/ponto/tests/test_fila_offline_recusa.py:24,82,91`
- **P3:** incorporar à asserção `resultados.pergunta` a conferência do texto do diálogo, incluindo celular, 08:00 e Entrada. Mutante: restaurar pergunta genérica. `app/ponto/tests/test_fila_offline_recusa.py:96`, `app/templates/core/_dialogo.html:121-122`
- Para acomodar seis linhas da prova concorrente, aproveitar as cinco linhas vazias existentes e juntar as linhas 87–88. Mantêm-se os 20 resultados exigidos. `app/ponto/tests/test_fila_offline_recusa.py:4,6,9,87-88,109-110,119`. Contagem após aplicação [nao verificado].

**5. Decisão pela lei**

A exposição informada é de 55 pessoas. Colaboradores efetivamente afetados, dias e minutos por competência [nao verificado]. O limite de redução por impacto inferior a dez colaboradores não está demonstrado. `x_5_desenho.md:28`, `CLAUDE.md:250-273`

**DECIDIDO PELA LEI — PRINCÍPIO e ENTRADA-DE-OBRA (3)(5): continuar | contestavel.** Os ajustes de produto cabem por substituição de linhas na primeira cura autorizada. O segundo defeito permanece reservado. O pouso depende das novas provas e da suíte verde, dentro do teto de 74/120 e da volta autorizada. `CLAUDE.md:166-177,274-281`, `x_6_prova_e_aval.txt:17-18` [nao verificado]

PERGUNTAS DE LEI: 0

## 30/12 09:03 · sessao 9405a29652ae · CRON-NAO-CABE-SOMBRA-155-MIN · construtor · origem=Code

RESUMO: verde | proximo: Code certificar os REDs e Opus verificar o diff | onde: bin/sombra.sh:648

### Numstat contra `ee5639f369640ef23f1931de8bfd9356b14dc2bc`

```text
1    0   bin/crons_duracao.py
1    1   bin/diff_janela_he_total.sh
2    1   bin/placar_code.sh
1    1   bin/simular_folha.sh
141  24  bin/sombra.sh
2    0   bin/tests/test_sombra_bloco_falhou_rc.sh
118  0   bin/tests/test_sombra_pendentes.sh
1    1   bin/trava.sh
```

**Teto cumprido:** instrumento 147/180, testes 120/120, app 0/0. [nao verificado]

### Decisões

- **V-1:** arquivos inertes aceitos e novos não rastreados limitados a `app/`. A leitura recursiva dos imports dos dois comandos não encontrou caminho até o leitor do JSON. (`bin/sombra.sh:633,657`, `app/config/crons.py:155-169`)
- **V-2:** completa conserva o carimbo durante a corrida, admite retomada após interrupção e grava FALHOU diante de erro técnico, inclusive antecipado. (`bin/sombra.sh:476-480,709-712`)
- **V-3:** base da noite registrada e ambos os diffs exigidos. Base ausente ou desconhecida reprova. (`bin/sombra.sh:479-480,648-658`)
- **V-4:** árvore alternativa recusada antes da trava nos dois modos. (`bin/sombra.sh:674`)
- **V-5:** placar aprovado pelo selo existente. (`bin/placar_code.sh:155-156`)
- **V-6:** B6, Q1, Q2 e demais itens excluídos ficaram fora do diff desta volta.

### Saída dos cinco testes [nao verificado]

Todos retornaram 0.

```text
test_sombra_pendentes: OK
test_sombra_bloco_falhou_rc: OK
test_sombra_captura_teste: OK
test_sombra_guarda_num_sitio: OK -- 1 assercao, 1 definicao, 3 leitores da MESMA guarda
test_placar_conta_o_retido_do_lastro: OK -- trecho do placar AVALIADO ate o TOTAL, ecos (a)/(a2) lidos da saida: (a)=0/(a2)=3 -> 0/3, (a)=2/(a2)=0 -> 2/0, saida vazia -> 'sem medida'/'?' e 1+1 no TOTAL; rotulo (a2) nomeia premissa e pergunta viva
```

### Sete defeitos para plantar

Executados em cópias temporárias, com retorno 1 em cada caso. Certificação cabe ao Code.

| Arquivo e linha | Trecho literal | Troca | Caso que cai |
|---|---|---|---|
| `bin/sombra.sh:633` | `Caddyfile\|app/config/crons_duracao.json\|` | Apagar | Inertes, teste:81 |
| `bin/sombra.sh:657` | `git ls-files --others --exclude-standard -z -- app/` | Retirar `-- app/` | Arquivos soltos na raiz, teste:81 |
| `bin/sombra.sh:476` | `if [ "$modo" != completa ]; then` | `if true; then` | Carimbo durante a completa, teste:100 |
| `bin/sombra.sh:710` | Linha inteira iniciada por `carimbar` e terminada em `falhou "carimbo de falha da completa"` | `:` | Falha antecipada da lista, teste:112 |
| `bin/sombra.sh:656` | `git diff --no-renames --name-only -z "$base" "${candidato[@]}" -- &&` | `true &&` | Commit do ar igual ao candidato, teste:87 |
| `bin/sombra.sh:674` | Braço `--bloco\|--completa)` | `--bloco\|--completa) : ;;` | Árvore alternativa, teste:98 |
| `bin/placar_code.sh:155-156` | `$(bash -c '. bin/sombra.sh; pendentes; conferir_carimbo >/dev/null')` e `[ -n "$_pendentes" ] &&` | Restaurar as duas linhas da BASE | Lista fechada do selo, linha 555 |

As referências `teste:N` correspondem a `bin/tests/test_sombra_pendentes.sh`.

A execução contra a BASE retornou 1 na ausência de `SOMBRA_BASE_COMMIT` (`bin/tests/test_sombra_pendentes.sh:72`).

Diff entregue na cópia, sem commit. Resultado efetivo em produção e falha permanente do armazenamento [nao verificado]. [nao verificado]

## 30/12 09:01 · sessao 45c033533db0 · HAIKU-OPERADOR-FAZ · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED, mutantes e suite | onde: app/docs/CORTES.md:2802

Construção entregue na cópia, sem commit. Há uma divergência em B-6 sobre recuperar a conversa ao recarregar. A base estabelece que a página nova começa vazia. [nao verificado]

## Numstat

| Arquivo | Entram | Saem |
|---|---:|---:|
| app/core/views_ia.py | 90 | 30 |
| app/templates/core/_copiloto.html | 20 | 6 |
| app/core/tests/test_ia_botoes_da_proposta.py | 164 | 0 |
| app/core/tests/test_smoke_operador_botoes.py | 59 | 0 |
| app/core/tests/test_ia_escala_com_sim.py | 1 | 1 |
| app/core/tests/test_ia_escreve_com_sim.py | 5 | 1 |
| app/core/tests/test_ia_intake.py | 1 | 1 |

**Produto 110/110. Testes 230/230.** Os dois arquivos novos foram contabilizados pelo `git diff --no-index`. [nao verificado]

## Decisões

| Item | Implementação |
|---|---|
| B-1 | Identidade nova e dois botões nos dois caminhos. `views_ia.py:159`, `:243`, `:544`. |
| B-2 | Identidade divergente recebe a frase de proposta vencida. Sim digitado continua aceitando a proposta viva. `views_ia.py:943`. |
| B-3 | Trava da sessão, releitura, trilha estrita e consumo transacional. Guarda `respondeu` preservada. `views_ia.py:250`, `:954`. |
| B-4 | Cancelamento da proposta e da ação em curso, com trilha. `views_ia.py:267`, `:973`. |
| B-5 | Visibilidade na busca, prévia e confirmação, inclusive lote. Período aquisitivo vinculado à pessoa. `views_ia.py:148`, `:167`, `:193`, `:375`, `:505`, `:591`, `:746`. |
| B-6 | Botões na bolha, altura mínima de 36 px, envio da identidade, texto seguro e remoção dos botões anteriores. `_copiloto.html:151`, `:165`, `:178`, `:181`. |
| B-7 | Confirmação sem identidade recebe proposta vencida. `views_ia.py:947`. |
| B-8 | Entrada permanece em `_abrir_intake` e `_completar_intake`. `views_ia.py:393`, `:984`, `:988`. |

**Divergência B-6.** Preservei a página vazia ao recarregar, conforme o corte COPILOTO-NAO-GUARDA-2712-1055 (`app/docs/CORTES.md:2802`).

Para alcançar a frase literal do caso de origem, acrescentei a extração do nome em minúsculas no resolvedor existente (`views_ia.py:363`).

## Testes existentes alterados [nao verificado]

- `test_ia_escala_com_sim.py:124` — perfil com visibilidade para continuar exercitando a falta da permissão de escrita.
- `test_ia_intake.py:135` — mesma adequação para férias.
- `test_ia_escreve_com_sim.py:146` — importação dos modelos da fixture.
- `:147` — os três IDs esperados pelo teste existente. [nao verificado]
- `:148` — criação da disputa correspondente.
- `:149` — criação da pergunta para permitir a conferência real de visibilidade.
- `:229` — perfil com visibilidade para exercitar o gate do lote.

## Recorte de x_2

Ficaram fora o operador, a mensageria, a apresentação das buscas, os avisos de homônimos, os preenchimentos automáticos, `dias_vendidos`, `sem_operador` e a alteração do gate do lote. Foram conservados o intake existente e `tem_acao` (`views_ia.py:190`, `:393`, `:988`).

## Defeitos a plantar

Nos casos abaixo, o arquivo de produto é `app/core/views_ia.py`, salvo indicação contrária. Os resultados esperados dos mutantes estão **[nao verificado]**.

| Nº | Sítio e trecho literal | Troca | Caso que deve cair |
|---|---|---|---|
| 1 | `:247` — `{'rotulo': 'Cancelar', 'enviar': 'cancela', 'proposta': identidade}` | Retirar o segundo botão | `test_origem_e_sim_gasto` |
| 2 | `:947` — `if (('proposta' in request.POST and (not identidade or request.POST['proposta'] != identidade)) or (sim and not identidade)):` | `if False:` | `test_velha_ou_de_outra_conta_preserva_a_viva`, `test_legada_expirada_e_pagina_sem_resposta` |
| 3 | `:259` — `sessao.get_decoded().get(PROPOSTA_NA_SESSAO) != proposta` | `False` | `test_sessao_mudou_entre_leitura_e_trava` |
| 4 | `:261` — `or LogAuditoria.objects.filter(acao__in=('ia_sim', 'ia_cancelou_proposta'), usuario=request.user, descricao=identidade).exists()` | `or False` | `test_trava_trilha_estrita_e_reenvio_da_sessao` |
| 5 | `:265` — `descricao=identidade, ator=request.user, estrito=True` | `estrito=False` | `test_trava_trilha_estrita_e_reenvio_da_sessao` |
| 6 | `:973` — `if cancelar:` imediatamente antes de `request.session.pop(INTAKE_NA_SESSAO, None)` no corpo de `ia_perguntar` | `if cancelar and not proposta:` | `test_lote_recortado_e_cancelavel` |
| 7 | `:167` — `if proposta.get('colab') and not get_colaboradores_visiveis(request.user).filter(pk=proposta['colab']).exists():` | `if False:` | `test_visibilidade_na_previa_e_no_sim` |
| 8 | `:150` — `if p.colaborador_id in visiveis` | `if True` | `test_lote_recortado_e_cancelavel` |
| 9 | `:746` — `colaborador_id=proposta['colab']` | Retirar esse filtro | `test_periodo_de_outra_pessoa` |
| 10 | `app/templates/core/_copiloto.html:178` — `fio.querySelectorAll('.hx-ia-proposta').forEach(function(el){el.remove();});` | Retirar a linha | `test_cliques_e_recarregar` |

Os oito testes de servidor e o smoke estão escritos com relógio controlado (`test_ia_botoes_da_proposta.py:52`, `test_smoke_operador_botoes.py:35`). [nao verificado]

**RED, mutantes, navegador e suíte não executados**, conforme o brief. Certificação pendente do Code e do opus [nao verificado]. [nao verificado]

PERGUNTAS DE LEI: 0

## 30/12 08:59 · sessao 26283d2442c8 · PWA-FILA-OFFLINE-400 · verificador · origem=Code

RESUMO: bloqueia 4 | fila 6 | proximo: corrigir regressões e completar prova | onde: app/static/pwa.js:135-183

**1. Batida gravada com aviso falso**

- As duas APIs devolvem HTTP 200 com `ok` para criação e `ja_registrada` para reaproveitamento. Ambos são aceitos pelo celular. `app/api/views_core.py:539,694,805; app/api/views.py:560,710,821; app/ponto/services/resposta_batida.py:21; app/static/pwa.js:176`
- **BLOQUEIO 1 — recusa falsa após resposta perdida.** Se a primeira tentativa gravar e a resposta se perder, uma tentativa posterior durante férias pode receber 403 antes de alcançar a deduplicação. A novidade é marcar definitivamente uma batida já gravada como recusada. `app/api/views_core.py:406-416,533-540; app/static/pwa.js:179-183`

**2. Batida que não entrou e ainda é apagada**

- As recusas explícitas estão cobertas, inclusive `ignorada_intervalo`. `app/api/views_core.py:396-431,677-691; app/api/views.py:417-452,693-707; app/static/pwa.js:176-183`
- **FILA 1 — deduplicação de toques distintos.** Uma nova batida do mesmo tipo dentro de cinco minutos pode receber `ja_registrada` e ser apagada sem registro próprio. Comportamento anterior à peça. `app/api/views_core.py:533-549`

**3. Estado desconhecido e repetição**

- Nenhuma das duas APIs produz atualmente outro `status` de sucesso. `app/api/views_core.py:539,681,694,805; app/api/views.py:560,697,710,821`
- **FILA 2 — idempotência fora da janela temporal.** O servidor reconhece a mesma chave e batidas próximas. Fora das 48 horas aceitas, usa a hora da chegada, permitindo duplicação em tentativas suficientemente afastadas. Defeito anterior. `app/ponto/registro_batida.py:187-203; app/api/hora_do_aparelho.py:139-153`

**4. Concorrência**

- **BLOQUEIO 2 — ressurreição de batida.** Duas sincronizações leem a mesma pendência. Uma recebe `ok` e apaga. A outra recebe recusa e executa `put` sobre sua cópia antiga, recriando o item. Na ordem inversa, a confirmação apaga a recusa recém-marcada. `app/static/pwa.js:125-154,176-183`
- Os gatilhos existentes permitem sobreposição inclusive na mesma aba. O novo `put` introduz a ressurreição. `app/static/pwa.js:16,356-364`

**5. Compatibilidade**

- Item antigo funciona com JS novo. O IndexedDB permanece na versão 2 e a ausência de `recusa` permite envio. HTML antigo com JS novo pode conservar a recusa sem apresentar aviso. `app/static/pwa.js:50-56,154,193-212`
- **FILA 3 — cliente legado.** JS antigo continua podendo apagar uma recusada por 400 ou `ignorada_intervalo`, inclusive uma já marcada pela versão nova. `app/static/pwa.js:155-179` (versão anterior, anexo x_1).
- Há armazenamento estático versionado e renovação do cache pelo SW. Ocorrência real da combinação incompatível [nao verificado]. `app/config/settings/saas.py:111; app/core/views.py:542-593; app/static/sw.js:1-20,53-63`

**6. Aviso e autoria**

- Motivo inserido por `textContent`. Exclusão pelo botão exige confirmação. `app/static/pwa.js:220-234; app/templates/core/_dialogo.html:172-197`
- **BLOQUEIO 3 — exclusão por terceiro.** A conta B pode visualizar horário, tipo e motivo da recusada de A e apagá-la mediante sua própria confirmação. A peça cria essa possibilidade. `app/static/pwa.js:113-119,213-234`
- **FILA 4 — autoria da fila offline.** O envio pela sessão de outro colaborador já existia e permanece fora do escopo autorizado. `app/static/pwa.js:148-173; app/api/views_core.py:394`

**7. Batida de chão**

- A peça conserva os caminhos de envio direto e guarda offline da v2, independentemente da leitura do aviso. `app/templates/ponto/bater_ponto_v2.html:376-425; app/static/pwa.js:107-123,191-199`
- **FILA 5 — barreiras cadastrais e de colisão existentes.** As APIs ainda recusam determinados estados cadastrais e colisões de tipo oposto. `app/api/views_core.py:406-416,677-691`
- **FILA 6 — câmera obrigatória na triagem offline.** Se a câmera falhar, a triagem esconde o botão de captura. Defeito anterior. `app/templates/ponto/triagem/apto.html:239-258`

**8. Provas**

- O teste exercita IndexedDB, classificação das respostas, persistência, cancelamento e confirmação. As respostas do servidor são simuladas. `app/ponto/tests/test_fila_offline_recusa.py:20-102`
- Um mutante que troque todos os motivos dos 403 por texto genérico passaria. O teste verifica especificamente os motivos apenas do primeiro 400 e do `ignorada_intervalo`. `app/ponto/tests/test_fila_offline_recusa.py:65,80`
- Remover o aviso da triagem também passaria. O teste renderiza somente a v2 nas duas cascas. `app/ponto/tests/test_camera_alternativa_previa.py:220-235; app/ponto/tests/test_fila_offline_recusa.py:116-120`
- **BLOQUEIO 4 — prova incompleta.** O anexo declara `faltando: cura_pergunta`. Aprovação da cura e suíte verde [nao verificado]. `x_4_prova.txt:2; CLAUDE.md:168-176` [nao verificado]

Ocorrências e perdas efetivas em produção [nao verificado].

## 30/12 08:55 · sessao 476864f79c53 · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: achado | proximo: Code executar suíte, REDs e mutantes | onde: app/chamados/services/competencia_trancada.py:189

Construção entregue na cópia, sem commit. Certificação pendente [nao verificado]. [nao verificado]

## Numstat

| Arquivo | Entram | Saem |
|---|---:|---:|
| `chamados/services/competencia_trancada.py` | 44 | 17 |
| `chamados/views_arquivar.py` | 44 | 0 |
| `chamados/urls.py` | 1 | 0 |
| `templates/chamados/partials/_busca_arquivados.html` | 30 | 2 |
| `templates/chamados/partials/_arquivo_meses.html`¹ | 21 | 0 |
| `chamados/tests/test_arquivo_competencia.py` | 126 | 0 |
| `chamados/tests/test_smoke_central_limpa.py` | 54 | 0 |

¹ Arquivo novo, contado adicionalmente ao `git diff --numstat` da base.

| | Entram | Teto |
|---|---:|---:|
| Produto | **140** | 140 |
| Testes | **180** | 180 | [nao verificado]

## Contrato G-1 a G-9

| Regra | Construção |
|---|---|
| G-1 | Seleção mensal compartilhada em lote pelo C14. `app/chamados/services/competencia_trancada.py:189` |
| G-2 | Carga sob demanda, calendário por empresa e autoria pela trilha. `app/chamados/views_arquivar.py:257` |
| G-3 | Prévia com pessoas, respostas não lidas e Ver com links. `app/chamados/views_arquivar.py:280` |
| G-4 | Reconferência anterior à gravação e nova confirmação após HTTP 409. `app/chamados/services/competencia_trancada.py:255`, `app/templates/chamados/partials/_busca_arquivados.html:87` |
| G-5 | Permissão geral e conferência dos departamentos nos dois atos. `app/chamados/views_arquivar.py:256`, `app/chamados/services/competencia_trancada.py:250` |
| G-6 | Atualização da lista, aviso de processo, botão desabilitado e erro na linha. `app/templates/chamados/partials/_busca_arquivados.html:74` |
| G-7 | Conversão das recusas em HTTP 400 e 403. Escrita condicionada ao POST. `app/chamados/views_arquivar.py:272` |
| G-8 | Ativação pelo primeiro gesto, diálogo da casa e tabela fluida. Smoke em 375 px preparado. `app/templates/chamados/partials/_busca_arquivados.html:6`, `app/chamados/tests/test_smoke_central_limpa.py:204` |
| G-9 | Reutilização de C14, C20 e da porta mensal existente. `app/chamados/services/competencia_trancada.py:189` |

## Selos

A leitura estática indica compatibilidade dos quatro selos. A aprovação depende da execução.

| Selo | Conferência |
|---|---|
| `test_selo_volta_ao_contexto.py` | Links usam `next_para`. `app/core/tests/test_selo_volta_ao_contexto.py:504` |
| `test_contract_l8_dialogo.py` | Usa `hxConfirmar`. `app/core/tests/test_contract_l8_dialogo.py:92` |
| `test_selo_performance.py` | Rotas medidas preservadas. `app/core/tests/test_selo_performance.py:408` |
| `test_b8_smoke_portas.py` | Portas enumeradas preservadas. `app/chamados/tests/test_b8_smoke_portas.py:32` |

Resultado dos selos [nao verificado].

## Defeitos a plantar

As quedas abaixo são esperadas [nao verificado].

| Nº | Arquivo e trecho literal | Troca | RED esperado |
|---|---|---|---|
| 1 | `competencia_trancada.py:197` — `if not fica_fora_da_tranca(ch.modulo_origem)` | Retirar a condição | G-1, inclui cadastro e rescisão |
| 2 | `competencia_trancada.py:199` — `comps = competencias_dos_chamados(chamados, agora=timezone.now())` | Importar `competencia_do_chamado` e calcular individualmente | G-1, consultas crescem |
| 3 | `competencia_trancada.py:224` — `lido_dp_em__isnull=True).exclude` | Retirar o filtro | G-3, inclui resposta lida |
| 4 | `competencia_trancada.py:255` — `if aplicar and len(previa['chamados']) > vistos:` | Trocar `>` por `<` | G-4, aceita número velho |
| 5 | `competencia_trancada.py:253` — `if erro := recusa_de_area(autor, departamento=dep):` | `if False:` | G-5, aceita departamento alheio |
| 6 | `competencia_trancada.py:246` — `>= janela_anterior(timezone.localdate(), emp)[1]` | Trocar `>=` por `>` | G-5, permite mês anterior |
| 7 | `views_arquivar.py:267` — `meses.keys() \| arquivos.keys() \| protegidos.keys()` | Retirar `arquivos.keys()` da união | G-6, desaparece mês arquivado sem vivos |
| 8 | `_busca_arquivados.html:87` — `linha.querySelector('[data-ver]').innerHTML = d.ver;` | Retirar a linha | Smoke, desaparece Ver |
| 9 | `_busca_arquivados.html:96` — `if (d.processo)` | `if (false)` | Smoke, desaparece aviso de processo |

Testes em `app/chamados/tests/test_arquivo_competencia.py:295` e `app/chamados/tests/test_smoke_central_limpa.py:204`.

## Limites da entrega

- O Ver permanece na linha e pode ser consultado após cancelar a confirmação, antes de solicitar novamente o Arquivar. `app/templates/chamados/partials/_busca_arquivados.html:87`
- A medição das disputas pelo executor existente permanece com suas consultas próprias. A prévia da gaveta usa a seleção em lote. `app/chamados/services/competencia_trancada.py:220`
- Desempenho efetivo, concorrência, comportamento no Chromium e os números de produção continuam [nao verificado].

Nenhum teste ou mutante foi executado nesta volta, conforme solicitado. [nao verificado]

**PERGUNTAS DE LEI: 0**

_8758 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
