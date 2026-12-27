# CODEX-ESTADO

> Ultima resposta processada: **27/12/2026 12:22** · publicado em **27/12/2026 12:24** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 27/12 12:22 · sessao d0096ac17d39 · SMOKE-NAVEGADOR-NAO-FECHA-SALDO · construtor · origem=Code

RESUMO: achado 5 | proximo: Code certificar RED, mutantes, ruff e suite | onde: app/core/tests/test_smoke_gaveta_carrega_uma_vez.py:68

### Decisões

- D-1 — Removido o congelamento duplicado. Mesmos valores de relógio declarados na classe (`app/core/tests/test_smoke_gaveta_carrega_uma_vez.py:68`).
- D-2 — Extraídos `_cadastro_da_tarefa` e `_tranca_da_tarefa`. Removida a atribuição redundante de cadastro (`app/chamados/tests/test_e3_r3_c7_sem_banco.py:220`).
- D-3 — Expressão aceita atributos e tags de template. Preservadas as quatro conferências (`app/holerite/tests/test_selo_barra_drawer.py:399`).
- D-4 — Atualizado exclusivamente `CLASSIFICAR` (`app/core/tests/test_medida_turno_do_par.py:347`).
- D-5 — Censo AST encontrou 40 classes descendentes de `Cena` ou `CenaDaDecisao` e zero outras com decorador `freeze_time` (`app/chamados/tests/test_resolver.py:35`, `app/chamados/tests/test_resolver_decide.py:33`).

### RED e mutantes para certificação

| Teste | Trecho antes → depois | Mutante que deve derrubá-lo | [nao verificado]
|---|---|---|
| Gaveta | `@freeze_time(...)` → `RELOGIO` e `RELOGIO_REAL_ASYNCIO` (`app/core/tests/test_smoke_gaveta_carrega_uma_vez.py:68`) | Duplicar o elemento com `hx-trigger="load"` (`app/templates/chamados/partials/_resolver_pessoa.html:160`). A conferência exige exatamente dois GETs no ciclo (`app/core/tests/test_smoke_gaveta_carrega_uma_vez.py:143`). |
| Carga | Extração de `_fatos_das_perguntas` → extração também de cadastro e tranca (`app/chamados/tests/test_e3_r3_c7_sem_banco.py:220`) | Retirar `chamado_destino` de `select_related` (`app/chamados/services/tarefa_do_dia.py:598`). Falha esperada na asserção da linha 225 do teste. |
| Namespace | `assertRaisesRegex(NameError, '_fatos_das_perguntas')` → mesma asserção (`app/chamados/tests/test_e4c_f6f7_c7_sem_banco.py:83`) | Alterar `sem_extracao` para permitir a extração de `_fatos_das_perguntas`. Falha esperada por ausência de `NameError`. |
| Barra | Regex restrita a `<div style=` → reconhecimento de atributos e tags (`app/holerite/tests/test_selo_barra_drawer.py:399`) | Remover qualquer um dos quatro wrappers (`app/templates/core/_barra_gestao.html:62-66`). A contagem deve falhar com `3 != 4`. |
| Retrato | 126 → 129 entradas de `B2_menos_B1` (`app/core/tests/test_medida_turno_do_par.py:347`) | Retirar a entrada `resolver.py::apresentar_linhas`. Falha esperada na igualdade da linha 630. |

Certificação dos cinco REDs e mutantes pelo Code [nao verificado].

### D-4 — Retrato medido em memória

Entraram em `B2_menos_B1`:

- `chamados/services/resolver.py::apresentar_linhas` — idade da espera (`app/chamados/services/resolver.py:223-232`).
- `chamados/views_resolver.py::_leitura_get` — data civil do período inicial (`app/chamados/views_resolver.py:73`).
- `chamados/views_resolver.py::pagina` — data civil da medição de HE (`app/chamados/views_resolver.py:276`).

Saídas: nenhuma.

Medidos A1=6, A2=15, B1=42, B2=171. Contadores preservados em 9 pareadores e 45 derivações. Composição preservada (`app/core/medida_turno_do_par.py:435-439`). As três entradas são retratos de apresentação ou recorte civil, conforme os sítios acima.

### D-5 — Outras classes

Nenhuma encontrada pelo censo AST local. Referência da classe-base `app/chamados/tests/test_resolver.py:35`.

### Entrega

17 linhas de diff, em quatro arquivos de teste. O quinto teste mantém a asserção existente. Na conferência isolada da expressão da barra, a condição atual e a futura produziram quatro wrappers, e cada retirada individual produziu três (`app/holerite/tests/test_selo_barra_drawer.py:399`).

Suite e ruff [nao verificado]. [nao verificado]

LEI-AKITA: origem=contratos dos cinco testes, testemunha=fontes citadas, RED=anexo x_1 e mutantes descritos, quem-mais-le=D-5, juizes novos=0, padrao=Single Source of Truth. [nao verificado]

## 27/12 12:22 · sessao a910c5afc689 · CENTRAL-DE-ACAO-LISTA-F3 · construtor · origem=Code

RESUMO: cura escrita | proximo: RED-CERTO pelo Code e verificação opus | onde: app/chamados/services/lista_resolver_lavrada.py:494

## B6 — Cura

- Seleção com corte temporal e `skip_locked` em aplicação. `app/chamados/services/lista_resolver_lavrada.py:443-449`
- Reserva durável da tentativa, com transição para `falha` na quinta. `app/chamados/services/lista_resolver_lavrada.py:453-457,494-501`
- Publicação em transação própria, com saldo conferido, relógio atualizado e zeragem das tentativas na confirmação. `app/chamados/services/lista_resolver_lavrada.py:502-514`
- Interrupção após reserva incompleta ou perda da sessão. `app/chamados/services/lista_resolver_lavrada.py:517-526`

## REDs na BASE

Resultados esperados por inspeção estática. Execução [nao verificado].

| RED | Asserção que deve ficar vermelha na BASE |
|---|---|
| R1 | Doente com uma tentativa após o primeiro esgotamento, em vez de zero. `test_avisos_resolver.py:452` |
| R2 | Após perder a sessão depois do commit da reserva, primeiro aviso com uma tentativa e nenhuma publicação. `test_avisos_resolver.py:363-368` | [nao verificado]
| R3 | Aviso livre confirmado enquanto outro permanece travado. `test_avisos_resolver.py:385-399` |
| R4 | Sucesso após retry com zero tentativas. `test_avisos_resolver.py:165,183` |
| R5 | Restauração do timeout para `17s`, conferida na mesma conexão nas cinco falhas e no sucesso. Caracterização de regra existente, incorporada ao RED de B6. `test_avisos_resolver.py:430-458` |
| R6 | Seleção sem aviso futuro e confirmação pelo relógio atualizado. `test_avisos_resolver.py:466-482` |

## Defeitos plantados para o Code

Antes = código entregue. Depois = mutante proposto. Execução dos mutantes [nao verificado].

**R1 — Contabilização tardia.** `lista_resolver_lavrada.py:499-500,522-523`

Antes, na reserva:

```python
if aplicar:
    _tentar_avisos(ids, instante)
```

Depois, retirar esse trecho da reserva e substituir o `pass` do tratamento posterior ao erro pelo mesmo trecho. Cobra `test_avisos_resolver.py:452`.

**R2 — Reserva dentro da publicação.** `lista_resolver_lavrada.py:499-506`

Antes:

```python
with _fotografia(aplicar, limite=limite, conferir=conferir):
    conferir()
```

Depois, retirando a reserva da primeira transação:

```python
with _fotografia(aplicar, limite=limite, conferir=conferir):
    if aplicar:
        _tentar_avisos(ids, instante)
    conferir()
```

Cobra `test_avisos_resolver.py:364`.

**R3 — Espera pela linha presa.** `lista_resolver_lavrada.py:446`

Antes:

```python
candidatos = candidatos.select_for_update(skip_locked=True)
```

Depois:

```python
candidatos = candidatos.select_for_update()
```

Cobra `test_avisos_resolver.py:390-399`.

**R4 — Dois mutantes independentes.**

- Zeragem em `lista_resolver_lavrada.py:512`:

  Antes: `aviso_erro=None, aviso_tentativas=0`

  Depois: `aviso_erro=None`

  Cobra `test_avisos_resolver.py:165,183`.

- Quinta tentativa em `lista_resolver_lavrada.py:456`:

  Antes: `then=Value('falha')`

  Depois: `then=Value('pendente')`

  Cobra `test_avisos_resolver.py:454`.

**R5 — Timeout de sessão.** `lista_resolver_lavrada.py:258`

Antes:

```python
cursor.execute(f'SET LOCAL statement_timeout = {_saldo_ms(limite)}')
```

Depois:

```python
cursor.execute(f'SET statement_timeout = {_saldo_ms(limite)}')
```

Cobra `test_avisos_resolver.py:450-457`.

**R6 — Retirada do corte temporal.** `lista_resolver_lavrada.py:444`

Antes:

```python
AvisoResolver.objects.filter(aviso_estado='pendente', criado_em__lte=instante)
```

Depois:

```python
AvisoResolver.objects.filter(aviso_estado='pendente')
```

Cobra `test_avisos_resolver.py:479,482`.

## Contagem do diff

| Arquivo | Adições | Remoções | Total | Teto |
|---|---:|---:|---:|---:|
| `lista_resolver_lavrada.py:443` | 22 | 11 | 33 | 40 |
| `test_avisos_resolver.py:12` | 82 | 5 | 87 | 90 |

AST dos dois arquivos e `git diff --check` conferidos.

## Saldo por dono

- **B1:** chave negativa e perda da advisory na mesma sessão. [nao verificado] `lista_resolver_lavrada.py:53-61`
- **B2–B3:** logger dentro de `except` exterior. [nao verificado] `app/core/observ.py:73-84`
- **B4:** diagnóstico sob orçamento esgotado. [nao verificado] `lista_resolver_lavrada.py:528-538`
- **F2/F3:** vinculação automática da prova de idempotência da baixa. [nao verificado] `app/core/contratos_estruturais.py:505-510`

RED, mutantes, suíte, comportamento PostgreSQL e certificação final [nao verificado]. [nao verificado]

**LEI-AKITA:** origem=lista_resolver_lavrada.py:443-526, testemunha=app/chamados/models.py:5761-5832, RED=test_avisos_resolver.py:309-482, quem-mais-le=consumir_avisos_resolver.py:16-25, juizes novos=0, padrao=Transactional Outbox (`app/docs/GLOSSARIO.md:17`).

## 27/12 12:21 · sessao cfddb724c1be · PAINEL-APROVA-COM-CONFIRMACAO · verificador · origem=Code

RESUMO: bloqueia 2 | fila 2 | commit 56e8c02bbc6a70fdfc3e4bc8c767426dcc4face9 | proximo: encerrar obra sem pouso | onde: app/chamados/services/resolver_caso.py:232

## BLOQUEIOS

- **B1 — Regressão de visibilidade no intervalo legado.** Leitor sem permissão de decidir abre a Resolver de uma raiz com filhas e documento contraditório. Na BASE recebia o aviso. Agora perde essa informação. D-1 mandava preservar a tela legada integralmente. Nasceu na obra. `app/chamados/services/resolver_caso.py:230-243`, lado removido de x_4.
  - RED proposto: adaptar `test_ausencia_exige_editar_ausencias_na_gaveta_e_nas_duas_portas` para exigir o aviso e a ausência do formulário nesse intervalo. `app/chamados/tests/test_resolver_decide.py:924`.
- **B2 — Exposição do nome do documento.** Conta staff com `ver_saude_sistema` e `editar_ausencias`, sem `ver_ausencias`, abre na Resolver uma falta avulsa com anexo. A guarda esconde o documento, mas a identidade textual entrega seu nome no HTML. Nasceu na obra. `app/colaboradores/mixins.py:315`, `app/chamados/views_resolver.py:40`, `app/chamados/services/resolver_caso.py:211-243`, `app/ponto/services/ausencia.py:972-973`, `app/templates/chamados/partials/_resolver_pessoa.html:147`.
  - RED proposto: adaptar o teste de permissões para exigir ausência do nome do arquivo no HTML, preservando o ato autorizado. `app/chamados/tests/test_resolver_decide.py:907-924`.
- Ambos são regressões demonstráveis pelos caminhos de produção e enquadram-se no PRINCÍPIO. `CLAUDE.md:166-169`.

## FILA

- **F1 — Formulário vencido com motivo ainda presente.** A recusa devolve o motivo vigente, mas a gaveta reabilita o mesmo formulário. Falta orientar a reabertura. `app/ponto/views.py:2805-2809`, `app/templates/chamados/partials/_js_resolver.html:569-582`.
- **F2 — Confirmação coletiva e trilha legadas.** Uma confirmação antiga pode abranger filhas sem confirmação própria e registrar aprovação apesar de anexo quando o motivo já desapareceu. Preexistente, preservado pelo recorte do LAÇO. `app/ponto/views.py:2824-2835`.

## RESPOSTAS

**1. D-1 a D-7**

- D-1 — Parcial. Corte estrutural correto, inclusive filha rejeitada e range avulso. B1 viola a preservação da Resolver legada. `app/ponto/services/ausencia.py:970`.
- D-2 — Cumprido. Pergunta compartilhada entre painel, Resolver e porta. `app/ponto/views.py:2100,2805`, `app/chamados/services/resolver_caso.py:233`.
- D-3 — Cumprido quanto aos campos exigidos. A representação introduziu B2. `app/ponto/services/ausencia.py:972-973`.
- D-4 — Cumprido. Comparação sob trava, inclusive motivo desaparecido, com exceção da chegada exclusiva do documento. `app/ponto/views.py:2804-2809`.
- D-5 — Cumprido. Motivo, campo, rótulo e guarda no painel. `app/ponto/views.py:2100`, `app/templates/ponto/partials/painel_ausencia.html:320-338`.
- D-6 — Parcial, pelo B2. O transporte da identidade e o protocolo `1` estão implementados. `app/chamados/services/resolver_caso.py:243`.
- D-7 — Cumprido para registro único. Ressalva legada F2. `app/ponto/views.py:2832-2835`.

**2. Decisão gravada.** Alterações vigentes de tipo, datas, dias, minutos, nome do documento, autor, colaborador, estado ou período invalidam a identidade única. Outro PK também invalida. A chegada exclusiva do documento permite aprovação direta. `app/ponto/services/ausencia.py:964-973`, `app/ponto/views.py:2805-2809`. Se todos os campos retornarem aos valores anteriores, a identidade volta a coincidir. É uma comparação da foto vigente, conforme D-3.

**3. Vários dias.** Range avulso continua elegível e mostra suas datas. Família legada mantém alvo raiz, propagação, estados e período anteriores. A diferença funcional encontrada é B1. `app/templates/ponto/partials/painel_ausencia.html:50-52,323-338`, `app/ponto/views.py:2810-2830`, `app/chamados/services/resolver_caso.py:205-243`.

**4. Trava.** Sim para registro único. `abrir_decisao_individual` relê a mesma instância com `select_for_update` antes da comparação. `app/ponto/services/ausencia.py:128-142,1160-1164`, `app/ponto/views.py:2804-2805`.

**5. Permissões.** O motivo da confirmação fica restrito a quem decide. O leitor da Resolver perde o aviso anterior, contrariando a preservação expressa dos intervalos legados. Há também B2. `app/ponto/views.py:2100`, `app/chamados/services/resolver_caso.py:230-243`.

**6. Trilha.** Confirmação única registra o motivo vigente. Aprovação direta e chegada exclusiva do documento dispensam a trilha de confirmação. Range avulso segue a mesma regra. A família legada conserva F2. `app/ponto/views.py:2805-2809,2824-2835`.

**7. Outros emissores.** Somente testes encontrados além dos dois formulários: `app/ponto/tests/test_lost_update_ausencia_c13.py:44`, `app/ponto/tests/test_lost_update_ausencia_c15.py:36`, `app/ponto/tests/test_lost_update_ausencia_c16.py:75`, `app/chamados/tests/test_resolver_decide.py:829`. O `1` antigo é recusado no registro único. Com motivo vigente, falta a orientação de reabrir. `app/ponto/views.py:2805-2809`.

**8. Testes.** R1–R8 têm cobranças identificáveis. R1 usa o formulário renderizado, R2–R4 exigem linha intacta, R5 aprovação sem confirmação, R6 inclui filha rejeitada, R7 vigia a chamada ao gate, R8 envia o ato da Resolver. Falta cobertura dos dois bloqueios. `app/chamados/tests/test_resolver_decide.py:822-875`.

## NAO VERIFICADO

- Execução dos REDs, nove mutantes, vizinhos, suíte, ocorrência em produção e dinheiro efetivamente afetado [nao verificado]. [nao verificado]
- Teto de 90 linhas informado pelo construtor. A cópia não disponibiliza metadados Git para conferir independentemente o hash e a contagem [nao verificado].

## 27/12 12:20 · sessao a2853f4ddd56 · GESTAO-DE-CAMPO-PAGINA-UNICA-F2 · verificador · origem=Code

RESUMO: bloqueia 2 | fila 1 | commit 8bafc5e11dfa70cc2736a05c5f77f0cff4033cd0 | proximo: volta 2, curar concorrência da releitura e validade do Desfazer | onde: app/templates/core/partials/_supervisores_script.html:204

## BLOQUEIOS

**B3 — A trava pode recair sobre uma leitura boa ou liberar uma leitura velha. Mesma classe de B2, por concorrência da classe de B1.**

- Prender a gravação de um posto, fechar sua gaveta, abrir o supervisor, marcar postos e confirmar Dar com recusa. Prender a releitura G1. Soltar a gravação do posto, que dispara outra releitura G2 na mesma abertura. `app/templates/colaboradores/partials/_gaveta_posto_script.html:167-189,267-271`; `app/templates/core/partials/_supervisores_script.html:195-199,767-774`.
- Se G2 chegar bem e G1 falhar depois, a falha desabilita os botões da fotografia nova. Se G1 chegar bem, porém superada por G2, e G2 falhar, a fotografia velha permanece operável. A guarda de série protege a resposta bem-sucedida, enquanto o tratamento da falha verifica somente a abertura. `app/templates/core/partials/_supervisores_script.html:204-219,597-599,611-616,740-744`.
- RED necessário: ampliar `app/core/tests/test_smoke_supervisao_campo.py:1260` com as duas ordens, exigindo botões operáveis após leitura boa e nenhum segundo POST após leitura velha. Execução [nao verificado].

**B4 — A volta ressuscita um Desfazer vencido. Mesma classe de B2, por manter ação inválida operável.**

- Dar um posto ao supervisor, entrar nesse posto, transferi-lo a outro supervisor e voltar. A gaveta restaura integralmente o aviso do ato anterior, inclusive Desfazer. `app/templates/core/partials/_supervisores_script.html:579,648-651`; `app/templates/colaboradores/partials/_gaveta_posto_script.html:241-264`.
- O servidor recusa o Desfazer vencido. A regressão está na oferta da ação inválida e descumpre D-5. `app/colaboradores/services/estrutura.py:248-258`. Bloqueia pelo `CLAUDE.md:166-169`.
- RED necessário: ampliar `app/core/tests/test_smoke_supervisao_campo.py:921` com transferência do posto antes da volta, exigindo que o Desfazer vencido desapareça. Execução [nao verificado].

## FILA

- Se página e gaveta falharem na releitura, uma resposta 404 fecha a gaveta, mas a página conserva a fotografia velha e pode devolver o foco à linha do supervisor extinto. Há aviso de F5 e proteção do escritor contra donos divergentes. `app/templates/core/partials/_supervisores_script.html:186-222,332-337`; `app/colaboradores/services/estrutura.py:229-238`.

## RESPOSTAS

1. **B1 e B2.** B1 curado entre aberturas, inclusive ida e volta ao mesmo supervisor, fechamento, reabertura, troca de pessoa e falha atrasada. Na mesma abertura, permanece B3. B2 curado no caminho isolado de 404 ou falha de rede. `app/templates/core/partials/_supervisores_script.html:204-215,594-599,740-744`.
2. **D-2.** Com página relida, reconcilia os postos, limpa marcas, fecha, devolve foco à origem ou ao quadro e libera cliques. O aviso está fora da raiz substituída. Se a página falhou, segue o caso da fila. `app/templates/core/partials/_supervisores_script.html:206-227,332-337`; `app/templates/core/painel_campo.html:11-15`.
3. **Travas.** Existem os dois caminhos incorretos descritos em B3. Uma releitura boa isolada recria os botões habilitados. `app/templates/core/partials/_supervisores_script.html:213,611-616`.
4. **F1 e F2 curados.** A data retorna ao dia exibido e o foco identifica também o supervisor clicado. F3 preserva o aviso, porém sem conferir validade. Cada abertura independente cria contexto próprio, portanto o aviso guardado não passa para outro supervisor. `app/templates/core/partials/_supervisores_script.html:82-84,579,588-591,719-723`.
5. **Cadastro e gaveta do posto.** O diff fornecido toca somente o controlador da Gestão de campo e seus testes. O Cadastro de Postos continua consumindo o controlador compartilhado do posto. `app/templates/core/painel_campo.html:21-22`; `app/templates/colaboradores/postos.html:61`.
6. **Achados da volta.** B3 introduz a possibilidade de travar uma leitura boa. B4 introduz a restauração do Desfazer vencido. `app/templates/core/partials/_supervisores_script.html:213,579`.
7. **Testes.** R1 cobra equipe, turno, carga e marca após liberar a fotografia antiga. R2 já era protegido na BASE pela guarda de contexto, conforme x_6. R3/R4 cobram fechamento, aviso, segundo POST e recuperação isolada. F2 diferencia a troca do dono, mas F3 cobre somente ato ainda válido. Faltam os RED de B3/B4 e a cobrança de foco após fechamento por código. `app/core/tests/test_smoke_supervisao_campo.py:921-945,1182-1202,1260-1310,1664-1735`. Resultados [nao verificado].

## NAO VERIFICADO

- Hash efetivo, diff independente e contagem do teto, pois a cópia não possui metadados Git. [nao verificado]
- RED executados, 31 defeitos plantados, navegador, suíte, pista e produção. [nao verificado] [nao verificado]

## 27/12 12:09 · sessao d8f88ba29db7 · GESTAO-DE-CAMPO-PAGINA-UNICA-F2 · construtor · origem=Code

RESUMO: verde | proximo: Code conferir RED, mutantes e suite | onde: app/templates/core/partials/_supervisores_script.html:594

## Decisões

- **D-1:** releitura captura a abertura existente antes do pedido e descarta respostas de aberturas aposentadas. `app/templates/core/partials/_supervisores_script.html:597`
- **D-2:** recusa seguida de 404 fecha a gaveta e informa os postos alterados. Falha de rede bloqueia os botões dependentes da leitura antiga até nova leitura válida. `app/templates/core/partials/_supervisores_script.html:204`
- **D-3:** falha na troca do dia restaura a data exibida. `app/templates/core/partials/_supervisores_script.html:721`
- **D-4:** retorno ao nome clicado em Postos identifica também o supervisor. Se o nome desaparecer, o foco retorna ao quadro. `app/templates/core/partials/_supervisores_script.html:82`
- **D-5:** ida ao posto e volta preservam o aviso e o identificador do Desfazer. `app/templates/core/partials/_supervisores_script.html:579,648`
- **D-6:** alterações restritas ao controlador da tela e aos testes. `app/templates/core/partials/_supervisores_script.html:160`

## RED e mutantes para o Code

**R-1 — resposta antiga após voltar do posto.** Cobra equipe, turno, carga e marcação atuais. `app/core/tests/test_smoke_supervisao_campo.py:1664`

Trecho novo

```js
if (abertura !== numeroAberturaDrawer || pedido !== serieGaveta) return [];
```

Mutante

```js
if (!emCena(contexto) || pedido !== serieGaveta) return [];
```

**R-2 — fechar e reabrir o mesmo supervisor.** A BASE já contém uma guarda de contexto que protege esse caminho específico. A cobrança foi acrescentada ao roteiro existente. Para exercitar a perda da identidade da abertura, plantar o mutante abaixo. `app/core/tests/test_smoke_supervisao_campo.py:1187`

```js
if (!emCena(supervisorAberto) || pedido !== serieGaveta) return [];
```

**R-3 — supervisor excluído durante a abertura.** Cobra fechamento, nome do posto alterado e ausência de segundo POST. `app/core/tests/test_smoke_supervisao_campo.py:1260`

Trecho novo

```js
if (falha.status === 404 || (paginaRelida && !linhaDe(contexto.pk))) {
```

Mutante

```js
if (!erro && (falha.status === 404 || (paginaRelida && !linhaDe(contexto.pk)))) {
```

**R-4 — recusa seguida de falha de rede.** Cobra bloqueio do segundo Dar e recuperação após leitura válida. `app/core/tests/test_smoke_supervisao_campo.py:1279`

Trecho novo

```js
gavetaSupervisor().querySelectorAll('[data-dar],[data-tirar],[data-excluir]').forEach(botao => botao.disabled = true);
```

Mutante

```js
gavetaSupervisor().querySelectorAll('[data-dar],[data-tirar],[data-excluir]').forEach(botao => botao.disabled = false);
```

**R-5/F1 — dia.** Cobra a data anterior junto ao PDF correspondente. `app/core/tests/test_smoke_supervisao_campo.py:1226`

Trecho novo

```js
campo.value = campo.defaultValue;
```

Mutante — remover essa linha.

**R-5/F2 — foco.** Cobra retorno ao nome clicado e ao quadro quando uma releitura substitui o dono do posto. `app/core/tests/test_smoke_supervisao_campo.py:1710`

Trecho novo

```js
const controle = foco.matches('[data-abre-supervisor]') ? `[data-abre-supervisor="${foco.dataset.abreSupervisor}"]` :
```

Mutante

```js
const controle = foco.matches('[data-abre-supervisor]') ? '[data-abre-supervisor]' :
```

**R-5/F3 — aviso e Desfazer.** Cobra sua preservação após visitar um posto. `app/core/tests/test_smoke_supervisao_campo.py:921`

Trecho novo

```js
if (local && contexto.aviso) local.querySelector('[data-aviso-gaveta]').replaceWith(contexto.aviso);
```

Mutante — remover essa linha.

## Censo e diff

O controlador é consumido pela Gestão de campo em `app/templates/core/painel_campo.html:21`. A identidade da abertura continua vindo da gaveta comum, em `app/templates/core/_drawer_generico.html:12`.

| Arquivo | Adições | Retiradas | Total |
|---|---:|---:|---:|
| Produto — `_supervisores_script.html:82` | 33 | 8 | **41/45** |
| Teste — `test_smoke_supervisao_campo.py:870` | 121 | 6 | **127/130** | [nao verificado]

BASE conferida pelo hash informado. `git diff --check` e análise sintática Python concluídos sem erros.

Execução dos RED, mutantes, navegador e suíte integral **[nao verificado]**. Certificação pendente pelo Code e pelo opus. [nao verificado]

LEI-AKITA: origem=app/templates/core/partials/_supervisores_script.html:594, testemunha=app/templates/core/_drawer_generico.html:12, RED=app/core/tests/test_smoke_supervisao_campo.py:1664, quem-mais-le=app/templates/core/painel_campo.html:21, juizes novos=0, padrao=Single Source of Truth.

## 27/12 12:06 · sessao 9ae9a4a8bb74 · CENTRAL-DE-ACAO-LISTA-F3 · leitura · origem=Code

RESUMO: achado | proximo: volta 2 do bloco 1 | onde: app/chamados/services/lista_resolver_lavrada.py:511
DECISAO: continuar | mesma classe: sim | lei: CLAUDE.md:166-170,222-235

## 1. Mesma classe

**Sim, B4.**

- B4, primeira leitura: “contabilização de falha, purga e diagnóstico executam fora desse timeout.” `app/chamados/services/lista_resolver_lavrada.py:431-467` (revisão anterior, x_3).
- B6, segunda leitura: “A volta interrompe a corrida antes de contabilizar a falha quando o saldo acaba.” `app/chamados/services/lista_resolver_lavrada.py:507-515`.

A cura do orçamento deixou a contabilização da tentativa dependente do saldo que a própria tentativa consome. O gatilho do LACO por classe se cumpre. `CLAUDE.md:222-226`

## 2. B6 bloqueia pelo PRINCIPIO

Sequência deduzida do código:

- Corrida 1: aviso doente e aviso saudável, ambos com zero tentativas, entram na mesma fotografia. Uma linha lavrada presa impede a publicação. `app/chamados/services/lista_resolver_lavrada.py:218-231,443-448`
- Esgota-se o orçamento. A fotografia reverte e o `break` impede a contabilização da tentativa. Ambos continuam pendentes com zero tentativas. `app/chamados/services/lista_resolver_lavrada.py:277-288,507-515`
- Corridas 2 a N: repete-se o agrupamento. **Desde a primeira corrida o saudável fica sem avançar, por número ilimitado de corridas.** `app/chamados/services/lista_resolver_lavrada.py:443-454`

`reconstruir_lista_resolver --apply` pode reparar a projeção quando a fonte e as linhas estiverem disponíveis. A fila permanece intacta, inclusive suas tentativas. O B6 sobrevive à reconstrução. `app/chamados/management/commands/reconstruir_lista_resolver.py:23-29`, `app/chamados/services/lista_resolver_lavrada.py:319-344`

Nenhum ato emite aviso ainda, conforme a declaração do bloco 1. Isso diminui a exposição atual. **Continua bloqueando**, pela regressão criada na volta e pelo comprometimento da entrega obrigatória de frescor da fatia. `app/config/crons.py:849-852`, `CLAUDE.md:166-170`, `app/docs/CORTES.md:2479`

Reprodução executada e ocorrência em produção [nao verificado].

## 3. Decisão pela lei viva

**DECIDIDO PELA LEI, PARADA 3 e ENTRADA-DE-OBRA (5): continuar | contestavel.** `CLAUDE.md:231-235,277-281`

- Item (2). O impacto original da obra é de 556 colaboradores, 0 minutos, nenhuma competência. Quantos seriam atingidos especificamente pelo B6 [nao verificado]. O corte da obra determina expressamente que a medição do item (2) se registra e não barra esta fatia. `app/docs/CORTES.md:2474,2483`
- Item (3). A reconstrução existente recupera a projeção, mas não resolve o impedimento da fila. `CLAUDE.md:270-272`, `app/chamados/services/lista_resolver_lavrada.py:319-344`
- Item (5). Resta uma volta autorizada. A correção cabe nos campos e na trava existentes, respeitando MENOS-E-MAIS. `CLAUDE.md:179-183,277-281`, `app/chamados/models.py:5761-5765`

## 4. Menor cura da classe

**Escolha (a), contabilizar duravelmente antes da publicação e zerar na confirmação.** Reaproveitar `_falhar_avisos` como reserva da tentativa, conservando os cinco limites e o isolamento já existente. `app/chamados/services/lista_resolver_lavrada.py:443-455`

| Falha | Tentativa com a cura | Isolamento e próxima corrida |
|---|---|---|
| Orçamento esgotado | Sobrevive ao rollback | Doente passa a seleção individual. |
| Conexão perdida após reserva | Sobrevive à perda da sessão | Nova corrida adquire a advisory e retoma individualmente. |
| Linha lavrada presa | Sobrevive ao timeout SQL | Doente isolado, sai da seleção ao atingir cinco. |
| Erro de fonte | Sobrevive ao rollback | Saudáveis avançam individualmente quando houver saldo. |

Comportamento proposto sobre `app/chamados/services/lista_resolver_lavrada.py:53-75,255-288,443-455,490-515`.

Com dois avisos e o doente mais antigo consumindo todo o saldo, a corrida 1 contabiliza ambos. As corridas 2 a 5 tentam individualmente o doente. A corrida 6 pode confirmar o saudável. A ordem atual permite essa espera finita. `app/chamados/services/lista_resolver_lavrada.py:443-455`

Se a própria linha do aviso estiver presa, usar `skip_locked` na reserva para permitir o avanço dos demais. Se a reserva falhar antes do commit, nenhuma tentativa foi adquirida. `app/chamados/services/lista_resolver_lavrada.py:458-462,490-515` (proposta).

**(b)** Reservar saldo ajuda no timeout, mas perde a contabilização se a sessão cair ou a própria gravação da tentativa ficar presa. `app/chamados/services/lista_resolver_lavrada.py:53-61,513-515`

**(c)** A corrida seguinte não dispõe de registro durável que identifique os avisos da tentativa interrompida. Persistir essa identificação antes da publicação equivale a (a). `app/chamados/models.py:5761-5765`, `app/chamados/services/lista_resolver_lavrada.py:482-515`

Antes, trecho literal de `app/chamados/services/lista_resolver_lavrada.py:511-515`

```python
if not ids or monotonic() >= limite:
    break
with transaction.atomic(), _saldo_sql(limite, conferir):
    if aplicar:
        _falhar_avisos(ids, relogio())
```

Depois, recorte proposto para `app/chamados/services/lista_resolver_lavrada.py:490-515`

```python
with _fotografia(aplicar, limite=limite, conferir=conferir):
    avisos = _selecionar_avisos(vistos, instante, aplicar)
    if not avisos:
        break
    ids = {a.pk for a in avisos}
    if aplicar:
        _tentar_avisos(ids, instante)  # atual _falhar_avisos
vistos.update(ids)
instante = max(instante, relogio())
with _fotografia(aplicar, limite=limite, conferir=conferir):
    # Alcance e publicação existentes.
    if aplicar:
        AvisoResolver.objects.filter(pk__in=ids).update(
            aviso_estado='confirmado', aviso_confirmado_em=instante,
            aviso_erro=None, aviso_tentativas=0)
```

A quinta reserva já deixa o estado `falha`, conservado se a publicação fracassar e substituído por `confirmado` se vencer. Uma interrupção após o commit da reserva consome a tentativa. A baixa continua atômica com a publicação. `app/chamados/services/lista_resolver_lavrada.py:451-455,500-503` (proposta).

## 5. Fila de x_4

- **Entra:** item 1, restauração do `statement_timeout` nas duas saídas. Prova pequena da fotografia que será reutilizada. `app/chamados/services/lista_resolver_lavrada.py:255-288`
- **Entra em parte:** item 2, aviso posterior ao relógio, diretamente pertinente à separação da seleção e publicação. Chave negativa e perda da advisory na mesma sessão ficam como saldo do bloco 1. `app/chamados/services/lista_resolver_lavrada.py:53-61,490-495`
- **Blocos 2 e 3:** item 3, logger dentro de `except` exterior, pelas portas produtoras reais. `app/core/observ.py:73-82`
- **Bloco 4:** item 4, contrato do diagnóstico sob orçamento esgotado. `app/chamados/services/lista_resolver_lavrada.py:520-527`
- **Dono do contrato F2/F3:** item 5, vinculação automática da prova de idempotência da baixa. `app/core/contratos_estruturais.py:505-510`

Cabimento estimado dentro do teto, contagem efetiva [nao verificado]. Identidade Git independente, execução dos REDs e mutantes [nao verificado]. Saldo do bloco 1 não autoriza terceira volta. `app/docs/CORTES.md:2484`

## 6. Pedido do construtor

PAPEL: construir  
OBRA: CENTRAL-DE-ACAO-LISTA-F3, conserto final do bloco 1 de 4, B6.  
APETITE: 1 passada. Teto 40 linhas de produção e 90 de teste. Volta 2 de 2 da fatia 3 inteira.   [nao verificado]
BASE: @H@. COPIA: @W@ (HEAD = BASE, limpa)  
CASO-DE-ORIGEM: aviso doente consome todo o orçamento repetidamente → tentativa sobrevive, doente passa a retry individual e saudáveis voltam a avançar. `app/chamados/services/lista_resolver_lavrada.py:443-515`  
ARQUIVOS: app/chamados/services/lista_resolver_lavrada.py, app/chamados/tests/test_avisos_resolver.py

leitores:
- Estados, campos e restrições do aviso. `app/chamados/models.py:5761-5832`
- Comando consumidor e sinal de falha. `app/chamados/management/commands/consumir_avisos_resolver.py:16-25`
- Reconstrução independente da fila. `app/chamados/services/lista_resolver_lavrada.py:319-344`

escritores:
- Trava, orçamento e fotografia. `app/chamados/services/lista_resolver_lavrada.py:33-75,255-288`
- Seleção, contabilização e baixa. `app/chamados/services/lista_resolver_lavrada.py:443-515`

decisoes:
- Selecionar e reservar a tentativa em transação própria, sob a mesma advisory e o mesmo orçamento da corrida. Reaproveitar `_falhar_avisos`, renomeando para `_tentar_avisos`. `app/chamados/services/lista_resolver_lavrada.py:443-455`
- Filtrar a criação pelo relógio antes do limite de seleção. Em aplicação, usar `select_for_update(skip_locked=True)`. Simulação permanece somente leitura. `app/chamados/services/lista_resolver_lavrada.py:277-288,443-448`
- Começar a publicação somente após commit da reserva e com saldo. Relógio atualizado, confirmação nunca anterior à criação, baixa e zeragem das tentativas no commit da publicação. `app/chamados/services/lista_resolver_lavrada.py:490-506`
- Preservar a conferência da sessão após erro, interromper se a reserva não foi concluída ou a trava foi perdida. Quinta tentativa esgotada conserva `falha`. `app/chamados/services/lista_resolver_lavrada.py:53-75,451-455,507-515`

RED:
- R1. Dois avisos, projeção do doente presa por outra conexão, cinco corridas esgotadas e sexta saudável confirmada. Defeito plantado: contar só depois da fotografia. `app/chamados/tests/test_avisos_resolver.py:165-179,354-405`
- R2. Ampliar B3 para perdas antes e depois do commit da reserva. Antes, zero tentativas. Depois, uma no selecionado e zero no outro, sem publicação ou purga após a perda. Defeito plantado: reserva dentro da transação que publica. `app/chamados/tests/test_avisos_resolver.py:305-352`
- R3. Linha do próprio aviso presa e outro aviso livre. Livre confirmado, preso preservado. Defeito plantado: seleção que espera a linha presa. `app/chamados/tests/test_avisos_resolver.py:354-377`
- R4. Reforçar R5, R8 e R9. Simulação conserva tentativas, erro de fonte conta uma vez, quinto fracasso termina em falha e sucesso zera tentativas. Defeitos plantados: retirar a zeragem ou a transição da quinta tentativa. `app/chamados/tests/test_avisos_resolver.py:90-107,140-179`
- R5. Mesma conexão, restaurar `statement_timeout` depois do sucesso e do rollback. Defeito plantado: timeout de sessão em lugar de `SET LOCAL`. `app/chamados/services/lista_resolver_lavrada.py:255-288`
- R6. Aviso posterior ao relógio da seleção permanece pendente com zero tentativas. Defeito plantado: retirar o corte temporal. `app/chamados/services/lista_resolver_lavrada.py:490-495`

perguntas de lei: 0

PROIBIDO: arquivo fora de ARQUIVOS, campo novo, migration, mecanismo novo, segunda trava, segunda montagem, mudança da reconstrução, produtores de aviso, agendamento, afrouxar testes, import dentro de função quando couber no topo, relógio solto em teste, suíte, migrate ou commit. [nao verificado]

ENTREGA: primeira linha do r.md no formato RESUMO pedido, B6 com arquivo:linha da cura, asserções vermelhas na BASE, antes e depois literal de cada defeito plantado e teste que o pega, contagem do diff de produção e teste, saldo por bloco dono e pendências [nao verificado]. LEI-AKITA padrao=Transactional Outbox, conforme `app/docs/GLOSSARIO.md:17`.

## 27/12 12:04 · sessao fc7396455d26 · PAINEL-APROVA-COM-CONFIRMACAO · construtor · origem=Code

RESUMO: achado | proximo: Code certificar RED-CERTO, mutantes e suíte | onde: app/ponto/services/ausencia.py:964

Construção entregue na cópia, dentro do teto de 90 linhas tocadas.

## Decisões

- **D-1.** Registro único exige ausência de raiz referenciada e de qualquer filha. `app/ponto/services/ausencia.py:970`
- **D-2.** Painel, Resolver e porta consultam a mesma função. `app/ponto/services/ausencia.py:964`, `app/ponto/views.py:2100`, `app/chamados/services/resolver_caso.py:177`
- **D-3.** Identidade inclui todos os campos exigidos. `app/ponto/services/ausencia.py:972`
- **D-4.** Comparação sob trava, com exceção para a chegada exclusiva do documento. `app/ponto/views.py:2804`
- **D-5.** Motivo, campo oculto, novo rótulo e guarda de decisão. `app/templates/ponto/partials/painel_ausencia.html:325`, `app/ponto/views.py:2100`
- **D-6.** Resolver transporta a identidade, preservando o protocolo legado `1`. `app/chamados/services/resolver_caso.py:187`
- **D-7.** Trilha da confirmação única registra o motivo. `app/ponto/views.py:2835`

## Defeitos a plantar

| RED | Trecho bom | Mutante |
|---|---|---|
| R2 — motivo desapareceu | `if not confirmado and (motivo or visto):` | `if motivo and not confirmado:` |
| R3 — minutos | `a.dias_corridos, a.minutos,` | `a.dias_corridos,` |
| R6 — registro único | `if a.documento_referencia_id or a.dias_relacionados.exists():` | `if False:` |
| R1 — campo | `<input type="hidden" name="confirmar_desconto" value="{{ pergunta.2 }}">` | Apagar a linha. |
| R1 — rótulo | `Aprovar{% if pergunta.2 %} assim mesmo{% endif %}` | `Aprovar` |
| R7 — guarda do painel | `if pode_decidir_ausencias(request.user) and a.pode_aprovar` | `if a.pode_aprovar` |
| R7 — guarda da Resolver | `elif pode_decidir:` | `else:` |
| R4 — documento trocado | `a.documento.name or '',` | Retirar esse elemento da identidade. |
| R5 — chegada do documento | `visto = ''` na exceção | `pass` |

Referências dos mutantes: `app/ponto/services/ausencia.py:970`, `app/ponto/views.py:2807`, `app/ponto/views.py:2100`, `app/chamados/services/resolver_caso.py:176`, `app/templates/ponto/partials/painel_ausencia.html:326`, `app/templates/ponto/partials/painel_ausencia.html:338`.

Os oito cenários estão cobertos pela fixture existente da Resolver. R3 também exercita a recusa da identidade vencida pela gaveta, compondo R8. `app/chamados/tests/test_resolver_decide.py:790`, `app/chamados/tests/test_resolver_decide.py:806`

## Contagem do diff

Medida com `git diff --numstat` contra a BASE informada.

| Categoria | Linhas tocadas |
|---|---:|
| Produto | 43 |
| Testes | 47 | [nao verificado]
| **Total** | **90** |

75 inserções e 15 remoções. Sintaxe Python conferida por AST e `git diff --check` sem erros.

## Pendente de certificação

- Execução dos REDs contra a BASE, morte dos mutantes e suíte integral [nao verificado]. [nao verificado]
- Comportamento em produção [nao verificado].
- Permanência da referência a Corrigir no texto original do gate. `app/ponto/services/ausencia.py:949`

LEI-AKITA: origem=app/ponto/services/ausencia.py:964 | testemunha=app/ponto/services/ausencia.py:943 | RED=app/chamados/tests/test_resolver_decide.py:806 | juizes novos=0 | padrao=Single Source of Truth

## 27/12 12:02 · sessao 771e547409b3 · FOLHA-GESTAO-ETAPA-2 · construtor · origem=Code

RESUMO: achado | proximo: Code conferir os dois smokes e os mutantes | onde: app/folha/tests/test_smoke_gestao_folha.py:716

- **D-1.** Corrigidos os endereços relativos dos estáticos na página inicial do R15. A cobrança dos erros de console permanece integral. `app/folha/tests/test_smoke_gestao_folha.py:716-734`

- **D-2.** R8 usa `abre_por_veredito` com o perfil de download já preparado e o prazo de 120 segundos. `app/folha/tests/test_smoke_gestao_folha.py:1363-1368`

- **D-3.** Preservadas as verificações, os valores esperados e a conferência do nome e conteúdo do TXT. `app/folha/tests/test_smoke_gestao_folha.py:1373-1395`

**Mutantes para Code plantar**

R15 — `app/folha/tests/test_smoke_gestao_folha.py:725`

Antes:
```python
rotas[rota] = html.replace('="static/', '="/static/').replace('="htmx.js"', '="/htmx.js"')
```

Depois:
```python
rotas[rota] = html.replace('="static/', '="/static/').replace('="htmx.js"', '="/htmx.js"').replace('</head>', '<link rel="stylesheet" href="/static/r15-recurso-inexistente.css"></head>', 1)
```

RED esperado na conferência dos erros de console, linha 733. [nao verificado]

R8 — `app/templates/folha/gestao.html:109`

Antes:
```javascript
link.click();
```

Depois:
```javascript
// link.click();
```

RED esperado na conferência do arquivo baixado, linha 1392 do teste. [nao verificado] [nao verificado]

**Diff** — 16 inserções, 15 exclusões, 31 linhas alteradas exclusivamente em `app/folha/tests/test_smoke_gestao_folha.py:716-1377`.

Conferência sintática por AST e `git diff --check` concluídas. Suíte, navegador e mutantes [nao verificado]. [nao verificado]

LEI-AKITA: juizes novos=0 | padrao=n/a (instrumento)

## 27/12 12:02 · sessao fe48d387cd70 · RECUSA-DO-ADMIN-DIZ-O-QUE-FAZER · verificador · origem=Code

RESUMO: bloqueia 1 | fila 1 | commit 4b3aa6310a86b61329705e0835b6da080580563e | proximo: encerrar sem pouso | onde: app/core/respostas.py:184

**BLOQUEIOS**

- **B1 — A recusa enriquecida ainda pode atravessar contas pelo navegador.** Resolver dia permite POST clássico, que entrega a frase completa ao Django Messages. O logout não limpa explicitamente essas mensagens, e ambas as cascas as exibem sem conferir `ver_ausencias`. `app/templates/ponto/partials/_veredito_dia.html:47`, `app/core/respostas.py:183-193`, `app/core/views.py:82-87`, `app/templates/base.html:338`, `app/templates/base_app.html:92`
- Reprodução pelo armazenamento padrão de mensagens: DP recebe a recusa, deixa o redirect pendente, sai da conta e entra com usuário sem `ver_ausencias`. A mensagem pendente pode alcançar a segunda conta. `app/config/settings/base.py:65`, `app/core/tests/test_resposta_acao_contrato.py:13-17`, `app/core/views.py:45-87`
- RED proposto: reaproveitar a fixture do Resolver, retirar `HX-Request`, postar sem seguir o redirect, trocar de conta e exigir ausência do número, situação e documento na página seguinte. `app/ponto/tests/test_veredito_view.py:61-79`. Execução e exposição consumada [nao verificado]. Aplica-se a guarda de mistura de dados e dúvida. `CLAUDE.md:166-171`

**FILA**

- F1 — A frase antiga da edição ainda recomenda cancelar ou corrigir outra ausência para quem tem apenas `editar_ausencias`. É anterior à obra. `app/ponto/services/ausencia.py:851-854`, `app/ponto/views.py:2981`, `app/ponto/views.py:2198`. Ocorrências reais [nao verificado].

**RESPOSTAS**

1. **Sim, nas três saídas.** Prévia restaura a frase curta, confirmação interpola a exceção original e declaração interna conserva a recusa original. `app/ponto/services/checar_ausencia.py:38`, `app/core/views_ia.py:1021`, `app/ponto/services/veredito_celula.py:631`. O risco remanescente está em B1.
   O histórico do copiloto continua compartilhado. O log recebe a frase completa, mas o leitor do Haiku devolve contagens. A edição recusada não grava seu toast em `history.state`, e os lotes conservam as frases anteriores. `app/templates/core/_copiloto.html:141-178`, `app/core/recusa_critica.py:108-129`, `app/templates/ponto/ausencias.html:269-278`, `app/ponto/views.py:2409`
2. **Sim na emissão administrativa; ressalvado B1.** Número, tipo, período, situação, documento e orientação passam pelo formatador protegido por `ver_ausencias`. A duplicidade sem linha identificada informa tipo e data. `app/ponto/services/ausencia.py:79-104`
3. **Sim.** Resolver passa `motivo`, inclusive vazio. Declaração interna omite o argumento. `app/ponto/views.py:3634-3637`, `app/ponto/services/declarar_dia.py:243-248`. A distinção permanece na assinatura e no tratamento da exceção. `app/ponto/services/veredito_celula.py:495-499,631`
4. **Nenhum órfão encontrado.** Assinatura e chamada da prévia restauradas. Os atributos `ausencia` e `duplicidade` continuam alimentando o formatador. `app/ponto/services/checar_ausencia.py:15`, `app/core/views_ia.py:959`, `app/ponto/services/ausencia.py:72-85,729,783`
5. **Sim para a frase enriquecida.** A lista aceita busca pelo número, o painel oferece edição e rejeição, e a barra oferece cancelamento. Sem edição, orienta procurar o DP. Férias encaminha ao DP responsável. `app/ponto/views.py:2207-2223`, `app/templates/ponto/ausencias.html:76,123-124`, `app/templates/ponto/partials/painel_ausencia.html:145-148,320-348`, `app/ponto/services/ausencia.py:99-104`
6. **Sim pela leitura.** Os três REDs cobram as frases literais e alcançam os respectivos caminhos. A declaração força a passagem pela checagem inicial e encontra o veto na escrita. `app/ponto/tests/test_recusa_diz_o_que_fazer.py:105-139`, `app/ponto/services/ausencia.py:661-674`. Os REDs administrativos cobrem criação, edição e Resolver. `app/ponto/tests/test_recusa_diz_o_que_fazer.py:46-55`, `app/ponto/tests/test_aus_salvar_erro.py:59-73`, `app/ponto/tests/test_veredito_view.py:61-79`
7. **Junção.** A cópia contém as travas da LOST-UPDATE-AUSENCIA, a DP-LOTE-SEM-TRAVA, os avisos de abono e as guardas do Resolver. Devem ser preservados. `app/docs/BACKLOG.md:2537,2715,2951`, `app/ponto/services/ausencia.py:834-872`, `app/ponto/views.py:3635-3685`

**NAO VERIFICADO**

- A cópia não contém metadados Git. Identidade do commit e delta efetivo da main desde `d0f7f4a670ac6f9ab5a11d6f6ae523dc92a58f1a` [nao verificado].
- Execução dos REDs, mutantes, vizinhos, configuração efetiva do armazenamento de mensagens e reprodução em produção [nao verificado].

## 27/12 12:01 · sessao 7f7866a3391a · GESTAO-DE-CAMPO-PAGINA-UNICA-F2 · verificador · origem=Code

RESUMO: bloqueia 2 | fila 3 | commit d8694f4645f9534960b3839abc73e33358a6dddd | proximo: volta 1, curar B1 e B2 | onde: app/templates/core/partials/_supervisores_script.html:575

## BLOQUEIOS

**B1 — Releitura antiga pode sobrescrever a gaveta depois da volta do posto.**

- A identidade da abertura é mutável. `relerSupervisor` confere o contexto depois do pedido, mas o mesmo contexto recebe outra identidade ao entrar no posto e ao voltar. `app/templates/core/partials/_supervisores_script.html:565,580,630-631`
- Reprodução: prender uma gravação no posto, abrir o supervisor pela página, concluir a gravação e prender a releitura automática do supervisor. Entrar num posto, alterar sua equipe, voltar ao supervisor e liberar a releitura antiga. Ela passa pela guarda e substitui os números novos pelos antigos, em silêncio. `app/templates/core/partials/_supervisores_script.html:575-597,711-725`
- RED necessário: ampliar o teste de respostas atrasadas para a ida e volta ao **mesmo supervisor**, conferindo equipe, turno, carga e marcas depois de liberar a resposta antiga. `app/core/tests/test_smoke_supervisao_campo.py:1160` — execução [nao verificado].

**B2 — Recusa deixa uma gaveta inválida operável quando o supervisor desaparece.**

- Reprodução: abrir supervisor com conta e zero postos, marcar dois postos livres. Outro administrador exclui esse supervisor e dá um dos postos marcados a outra pessoa. Confirmar Dar na gaveta original. O escritor recusa, a página relê corretamente, mas a gaveta recebe 404 e conserva as marcas antigas e o botão Dar. `app/core/views_supervisao_campo.py:224-242`; `app/core/views_painel_campo.py:157-161`; `app/templates/core/partials/_supervisores_script.html:190-208`
- Viola o item 6 do aval e D-17. A reconciliação das marcas depende de uma leitura bem-sucedida da gaveta. `app/templates/core/partials/_supervisores_script.html:575-597`
- RED necessário: ampliar o teste de recusa para supervisor excluído durante a abertura, exigindo retirada da seleção vencida, identificação do posto alterado e encerramento ou atualização coerente da gaveta. `app/core/tests/test_smoke_supervisao_campo.py:1192` — execução [nao verificado].

## FILA

- **F1.** Falha ao trocar manualmente o dia deixa a data escolhida no campo, com atividades e PDF do dia anterior. Há aviso de falha. `app/templates/core/partials/_supervisores_script.html:680-708`
- **F2.** Abrir pelo nome do supervisor dentro de Postos devolve o foco ao botão daquele posto, divergindo do retorno à linha do supervisor estipulado em D-14. `app/templates/core/partials/_supervisores_script.html:301-314,385,569-572,733-738`
- **F3.** Dar postos, visitar um posto e voltar elimina o aviso e o Desfazer da gaveta. O Desfazer permanece disponível na página. `app/templates/core/partials/_supervisor_gaveta.html:9-12`; `app/templates/core/partials/_supervisores_script.html:204-209,556-565`

## RESPOSTAS 1 A 9

1. **Os dois itens de x_2.** A guarda da cena agora usa a abertura da casa. A gravação concluída fora da cena dispara atualização imediatamente, e `mudou` é consumido antes da emissão. O temporizador e as respostas da busca verificam a cena e a raiz. A cura está no código para troca direta, fechamento e reabertura. `app/templates/colaboradores/partials/_gaveta_posto_script.html:10-11,42-47,90-103,188,267-295`. Cobertura escrita nas duas cascas, inclusive resposta atrasada com HTTP 500. `app/core/tests/test_smoke_supervisao_campo.py:1039`; `app/core/tests/test_smoke_gaveta_do_posto.py:293,317`. Execução [nao verificado].

2. **Porta nova.** GET, sessão, `never_cache`, `gerir_usuarios`, 403 sem ação, 405 para método indevido e 404 para supervisor fora do universo. A leitura de postos, donos e cargas é a mesma da página. Não identifiquei ampliação de acesso. `app/core/urls.py:46`; `app/core/views_painel_campo.py:104-124,151-169`; `app/core/tests/test_supervisao_campo.py:147-169`.

3. **Escritores.** Dar, Tirar, Desfazer e Excluir seguem pelas portas existentes, com donos vistos, conta vista na exclusão e ato original no Desfazer. Há trava contra segundo POST no controlador, recusa integral no servidor e conferência do último ato para desfazer. `app/templates/core/partials/_supervisores_script.html:157,352-367,620-625`; `app/core/views_supervisao_campo.py:189-262`; `app/colaboradores/services/estrutura.py:194-260`. Não identifiquei caminho novo de sobrescrita silenciosa no escritor.

4. **Prévia.** Soma postos distintos e respectivas equipes da mesma fotografia. Se a equipe mudar antes do POST, a prévia pode divergir da carga relida, pois o escritor confere donos e elegibilidade. `app/templates/core/partials/_supervisores_script.html:20-24,514-530`; `app/colaboradores/services/estrutura.py:223-240`. Igualdade sob a mesma fotografia cobrada em `app/core/tests/test_painel_campo_postos.py:141-146` e `app/core/tests/test_smoke_supervisao_campo.py:870,1241`.

5. **Navegação e falhas.** A abertura genérica protege A contra B. O dia troca parcialmente e o botão Voltar é recomposto após alteração da equipe. `app/templates/core/_drawer_generico.html:12-55`; `app/templates/core/partials/_supervisores_script.html:680-708`; `app/templates/colaboradores/partials/_gaveta_posto_script.html:163-164,204-206,258`. Permanecem B1, B2, F1 e F3.

6. **Consumidores.** O Cadastro de Postos compartilha `_gaveta_posto_script.html`. `_supervisores_script.html` pertence à Gestão de campo. `_painel_campo_dia.html` atende à leitura parcial e à gaveta completa. `app/templates/colaboradores/postos.html:61`; `app/templates/core/painel_campo.html:21-22`; `app/core/views_painel_campo.py:182`; `app/templates/core/partials/_supervisor_gaveta.html:32`. Regressão do cadastro coberta por `app/core/tests/test_smoke_gaveta_do_posto.py:255`, resultado [nao verificado].

7. **Consultas.** Postos, equipes e supervisores são carregados em lote. O teste compara consultas HTTP e da view ao aumentar separadamente postos, supervisores e pessoas. A gravação tem teste próprio de crescimento da trilha. `app/core/views_supervisao_campo.py:23-98`; `app/colaboradores/services/gaveta_posto.py:28-38`; `app/core/tests/test_supervisao_campo.py:502-563,740-751`. Contagens efetivas [nao verificado].

8. **Teto e avais.** O anexo x_4 declara 1.346 linhas, 695 de testes, dentro do teto. Conferência independente do diff [nao verificado]. Dois quadros, destino condicionado, exclusão na linha e na gaveta, elegibilidade e lápide presentes. `app/templates/core/partials/_supervisores_quadros.html:27-74`; `app/templates/core/partials/_supervisor_gaveta.html:19-42`; `app/docs/LAPIDES.md:1064-1070`. B1 e B2 impedem o cumprimento integral do Pronto.

9. **Testes.** Há testemunhas para recusa integral, marcas, prévia, retorno, foco, duplo POST e atualização do Histórico. `app/core/tests/test_smoke_supervisao_campo.py:870,1039,1192,1279,1593,1675`. Falta cobrar a identidade através da volta ao mesmo supervisor, a recusa quando ele desaparece e o clique no nome do supervisor dentro de Postos. `app/templates/core/partials/_supervisores_script.html:385,565,580`; `app/core/tests/test_smoke_supervisao_campo.py:1160,1192`. Os 24 mutantes de x_7 permanecem [nao verificado].

## NAO VERIFICADO

- Hash efetivo e comparação independente com a BASE. A cópia disponibilizada não possui metadados Git. [nao verificado]
- RED-CERTO, mutantes, navegador real, larguras, regressão da troca de plantão, suíte e consultas medidas. [nao verificado] [nao verificado]
- Pouso anterior, produção, contrato registrado e atualização do BACKLOG e RELATO da sessão. [nao verificado] [nao verificado]

## 27/12 12:00 · sessao 3a4b6c5c37e2 · CENTRAL-DE-ACAO-LISTA-F3 · verificador · origem=Code

RESUMO: bloqueia 1 | fila 5 | commit d480e1f58c07f90695718f2db1887f7952b9c125 | proximo: volta 2 do bloco 1 | onde: app/chamados/services/lista_resolver_lavrada.py:511

## BLOQUEIOS

**B6 — Esgotar o orçamento pode impedir indefinidamente a contabilização das tentativas.**

- A volta interrompe a corrida antes de contabilizar a falha quando o saldo acaba. O aviso conserva zero tentativas, continua elegível ao agrupamento e pode impedir avisos saudáveis de avançar nas corridas seguintes. `app/chamados/services/lista_resolver_lavrada.py:443-454,507-515`.
- Reprodução proposta em banco de teste: publicar um caso, emitir seu aviso pela porta, manter a linha lavrada travada por outra conexão e executar `consumir_avisos_resolver --apply` repetidamente até esgotar o orçamento. [nao verificado]
- RED: combinar o esgotamento de orçamento do teste B4 com o isolamento progressivo de falhas do R9. Exigir que cinco falhas de publicação não deixem eternamente o aviso com zero tentativas. `app/chamados/tests/test_avisos_resolver.py:165-179,379-405`. Execução [nao verificado].

## FILA

1. **F3/B1:** provar restauração do `statement_timeout` em conexão reutilizada, nas saídas normal e excepcional. `app/chamados/services/lista_resolver_lavrada.py:255-288`.
2. **F3/B1:** conferir separadamente perda da advisory na mesma sessão, chave negativa e aviso posterior ao relógio da própria fotografia. `app/chamados/services/lista_resolver_lavrada.py:53-61,490-495`.
3. **F3/B2–B3:** permanece a conferência do logger quando o produtor emitir dentro de um `except` exterior. `app/core/observ.py:73-82`.
4. **F3/B4:** definir o diagnóstico quando o orçamento acaba. O resultado pode omitir `pendentes`, `falhas` e `idade_mais_antigo_s`. `app/chamados/services/lista_resolver_lavrada.py:520-527`.
5. **F2/F3:** a emissão entrou na classe de idempotência declarada, mas a prova da baixa permanece referenciada na nota. `app/chamados/tests/test_porta_chamado_e3.py:43-51`, `app/core/contratos_estruturais.py:505-510`.

## RESPOSTAS

**1. B1 a B5**

- **B1:** curado na classe. Cada fotografia captura seu instante e exclui avisos posteriores. `app/chamados/services/lista_resolver_lavrada.py:490-503`.
- **B2:** curado na classe. O alcance por dia percorre os retratos das empresas visíveis, nas competências da fonte viva. `app/chamados/services/lista_resolver_lavrada.py:427-433,110-114`.
- **B3:** curado para perda da sessão PostgreSQL e reconexão entre etapas. `app/chamados/services/lista_resolver_lavrada.py:53-75,255-266,513-524`.
- **B4:** cura parcial da classe. Consultas recebem saldo renovado, mas o tratamento do esgotamento introduziu B6. `app/chamados/services/lista_resolver_lavrada.py:255-274,507-515`.
- **B5:** correção compatível com o backend PostgreSQL convencional da suíte. `app/chamados/tests/test_avisos_resolver.py:203-242`, `app/config/settings/ci.py:6-18`.

**2. Sessão e trava:** a conferência final precede o commit. A perda da sessão durante a transação impede sua publicação. A consulta distingue as duas metades da chave, converte a segunda para 32 bits sem sinal e exige `objsubid=2`. A chave deriva do schema. `app/chamados/services/lista_resolver_lavrada.py:36-61,261-285`.

**3. Limite:** a cópia configura uma conexão default. O wrapper alcança seus `execute` e os lotes SQL durante a fotografia, contabilização, purga e diagnóstico. Aquisição, configuração inicial da transação e commit ficam fora dele. Fetches de cursor de servidor e duração absoluta [nao verificado]. `app/config/settings/saas.py:83-93`, `app/chamados/services/lista_resolver_lavrada.py:33-75,215-231,255-301,513-524`. O `SET LOCAL` tem escopo transacional, com restauração esperada após commit ou rollback. `app/chamados/services/lista_resolver_lavrada.py:257-258,280-288`.

**4. Relógio:** alcance, montagem, comparação e confirmação usam o mesmo `instante`. O aviso posterior permanece pendente. A comparação horária do bloco 4 ainda precisa cumprir o mesmo relógio. `app/chamados/services/lista_resolver_lavrada.py:305-310,490-503`, `app/docs/CORTES.md:2505`.

**5. Purga:** sim. O `skip_locked` exclui a linha somente da seleção corrente. O teste exige sua remoção na próxima corrida. `app/chamados/services/lista_resolver_lavrada.py:458-462`, `app/chamados/tests/test_avisos_resolver.py:354-377`.

**6. Achado novo:** B6, na interação entre orçamento e isolamento das falhas. `app/chamados/services/lista_resolver_lavrada.py:507-515`.

**7. Testes:** mordida esperada por inspeção estática. [nao verificado]

- R1–R2 cobram publicação da HE. R1 também cobra o carimbo correto. `app/chamados/tests/test_avisos_resolver.py:265-303`.
- R3 cobra interrupção após perda da sessão, inclusive ausência de baixa e purga. `app/chamados/tests/test_avisos_resolver.py:305-352`.
- R4–R5 cobram conclusão da purga concorrente e redução efetiva do saldo SQL. `app/chamados/tests/test_avisos_resolver.py:354-405`.
- R6 cobra independência dos schemas. R7 fecha a lacuna anterior da invalidação do cache nas duas saídas. `app/chamados/tests/test_avisos_resolver.py:230-239,407-416`.

## NAO VERIFICADO

Identidade Git independente da cópia, execução dos REDs, mutantes, suíte, duração efetiva, dados de produção e portões do pouso. [nao verificado] [nao verificado]

## 27/12 11:59 · sessao 2bcc69bed4c4 · CENTRAL-DE-ACAO-LISTA · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 7 | commit b54b724ff2f4d07d2d02d5b41b7467b32442ee9c | proximo: registrar a fila e aguardar suite e selos | onde: app/chamados/services/resolver.py:192

## BLOQUEIOS

Nenhum novo demonstrado pela leitura. B4 e B8 seguem o aceite literal de x_1, conforme o PRINCIPIO de `CLAUDE.md:162-175`.

## FILA

Destino dos sete itens: CENTRAL-DE-ACAO-LISTA-DEPOIS.

- B4 — Resposta com traço durante recusa concorrente. `com_resposta`, `app/chamados/services/resolver.py:189-195`. Levar à fatia 4 da tabela pronta.
- B8 — Continuação pela ordem anterior à atualização da lista. `reler`, `app/templates/chamados/partials/_js_resolver.html:466-489`.
- F1 — Espera encoberta pela gaveta. `app/templates/chamados/partials/_js_resolver.html:30`.
- F2 — Recarga atravessando mudança de competência. `app/chamados/views_resolver.py:274`.
- F3 — Marcador de paginação com PKs dispersas. `app/chamados/views_resolver.py:86-93`.
- F5 — Custo crescente por competências e perguntas sem data. `app/chamados/juizes.py:2717,2865`.
- F6 — C14 coletivo pode divergir no dia e na fonte da mesma competência. `app/chamados/juizes.py:2742`.

## RESPOSTAS

**1.** Os encontros estão coerentes. O `ANY` conserva a busca rápida numa consulta de candidatas, os dois caminhos produzem seis campos e o crédito decide uma vez por pergunta. `app/chamados/services/raiox.py:52-82,159-187`.
O roteiro de Histórico, busca, detalhe, conta e volta está inteiro. A largura verifica `#painel-campo` e a rolagem da página. O teste dedicado mede o interior de `main.hx-shell`. `app/core/tests/test_smoke_painel_campo.py:58-113,193-206`, `app/core/tests/test_largura_cheia_campo_resolver.py:17-35,64-66`.

**2.** Lista, lado, período, paginação, busca e histórico usam o coordenador próprio. `app/templates/chamados/partials/_js_resolver.html:124-190,229-254,746-755`.
Gaveta, calendário, decisão e volta conservam processamento explícito e ouvintes próprios. Nenhuma dependência demonstrada do ouvinte global retirado. `app/templates/core/_drawer_generico.html:34-46`, `app/templates/chamados/partials/_js_resolver.html:493-495,524-551,757-829`. O teste cobra exatamente uma carga de calendário por abertura e releitura em `app/core/tests/test_smoke_gaveta_carrega_uma_vez.py:124-169`.

**3.** A barra nova está condicionada a `resolver_controles`. Gestão de campo usa o ramo comum e o mesmo leitor de donos. `app/templates/core/_barra_gestao.html:62-67`, `app/templates/core/painel_campo.html:16`, `app/core/views_supervisao_campo.py:27`.
Central e navbar conservam a interface de partição. A carga reduzida da tarefa é opcional, acionada pelo C6 em lote. `app/chamados/services/painel.py:230`, `app/core/context_processors.py:90`, `app/chamados/services/tarefa_do_dia.py:1284-1297`, `app/chamados/juizes.py:2874`.

**4.** A cobrança continua estrita. O teste exige `Não, 1` após a correção intercalada e `Sim, 1` na abertura posterior, conferindo também o carimbo. Os testes de autoridade exigem lado, texto, instante e idade juntos. `app/chamados/tests/test_resolver_lista.py:260-292`, `app/chamados/tests/test_resolver_lista_autoridades.py:89-130`. Diff isolado de x_4 [nao verificado].

**5.** D3 fecha estaticamente para recorte estável. Pílulas e linhas nascem do mesmo conjunto de vivos, agrupado por pessoa e paginado sem repetir os IDs vistos. O teste soma todas as páginas com e sem motivo. `app/chamados/views_resolver.py:216-230,250-267`, `app/chamados/services/resolver.py:165-176`, `app/chamados/tests/test_resolver_lista.py:336-357`.
O Pronto tem cobertura de largura, colunas, período, paginação e consultas fixas. O contrato consta no RELATO. `app/core/tests/test_smoke_resolver_lista.py:67-169,441`, `app/chamados/tests/test_resolver_lista.py:392-423`, `app/docs/RELATO.md:139`. Cumprimento executado e medida desta árvore [nao verificado].

**6.** `lidas` nasce na lista e na gaveta, é preenchido pelos créditos e consumido por `com_resposta`. A tupla nasce em `values_list` ou `_linhas_com_vitalidade_confirmada` e é desempacotada dentro dos próprios créditos. `app/chamados/views_resolver.py:250,268`, `app/chamados/services/resolver.py:192,246,269`, `app/chamados/services/raiox.py:63,163-187`.
`hx-view-full` é escrito pelos templates, lido pelo CSS da moldura e conferido pelo teste geométrico. `app/templates/chamados/resolver.html:24`, `app/templates/core/painel_campo.html:6`, `app/static/css/hasner-ponto.css:292-293`, `app/core/tests/test_largura_cheia_campo_resolver.py:17-35`.

**7.** Nenhuma violação demonstrada do Proibido de x_1. Os trechos conferidos conservam a leitura em memória e as decisões pelas portas existentes. `app/chamados/services/raiox.py:159-187`, `app/chamados/views_resolver.py:250-270,393-447`. Identidade integral do diff [nao verificado].

## NAO VERIFICADO

A cópia não contém `.git`. Os anexos x_4, x_5, x_6 e x_7 não chegaram no envelope completo. O corte de origem foi localizado em `app/docs/CORTES.md:2138-2158`; D3 em `app/docs/CORTES.md:2173`.

Suite inteira, bateria de selos, resultados dos REDs, desempenho desta árvore, produção e registro final da fila [nao verificado]. Suite e selos seguem como portões do lançador. [nao verificado]

Leitura somente estática, sem gravação ou execução de testes. Uma janela de 135 linhas excedeu a dieta em `app/templates/chamados/partials/_js_resolver.html:121`.

## 27/12 11:58 · sessao 7a342b237065 · FOLHA-GESTAO-ETAPA-2 · construtor · origem=Code

RESUMO: achado | proximo: Code executar REDs, mutantes e suíte | onde: app/folha/tests/test_smoke_gestao_folha.py:801

**Cura aplicada** [nao verificado]

- Redução literal dos dois trechos decididos pelo LAÇO. `app/templates/folha/gestao.html:62-74`
- R16 ampliado com sucesso sem foco e falha de rede com foco, exigindo a preservação de `PESSOAX`, segundo GET, endereço e lista correspondentes. `app/folha/tests/test_smoke_gestao_folha.py:801-823`
- Expectativa anterior de restauração da busca adaptada, preservadas as demais verificações de R15 e R16. `app/folha/tests/test_smoke_gestao_folha.py:828-869`

**Mutante 1** — `app/templates/folha/gestao.html:62-65`

Antes de plantar:

```javascript
} else if (campo.type !== 'search') {
  campo.defaultValue = valor;
  campo.value = valor;
}
```

Depois de plantar:

```javascript
} else {
  campo.defaultValue = valor;
  if (campo.type !== 'search' || campo !== document.activeElement) campo.value = valor;
}
```

RED esperado no caso `busca-sucesso`. `app/folha/tests/test_smoke_gestao_folha.py:812-823` [não verificado].

**Mutante 2** — `app/templates/folha/gestao.html:72-74`

Antes de plantar:

```javascript
const busca = document.getElementById('fu-q');
busca.defaultValue = busca.value;
document.getElementById('gestao-form').reset();
```

Depois de plantar:

```javascript
document.getElementById('gestao-form').reset();
```

RED esperado no caso `busca-rede`. `app/folha/tests/test_smoke_gestao_folha.py:812-823` [não verificado].

**Contagem do diff**

| Arquivo | Inserções | Exclusões | Total |
|---|---:|---:|---:|
| `app/templates/folha/gestao.html:62` | 4 | 2 | 6/6 |
| `app/folha/tests/test_smoke_gestao_folha.py:748` | 29 | 1 | 30/40 |

REDs, morte dos mutantes, navegador e suíte inteira [não verificado]. Certificação pendente pelo Code e opus verificador. [nao verificado]

LEI-AKITA: origem=app/templates/folha/gestao.html:62-74, testemunha=x_1 item 3, RED=app/folha/tests/test_smoke_gestao_folha.py:801-823, quem-mais-le=app/folha/views_gestao.py:162-183, juizes novos=0, padrao=Single Source of Truth.

## 27/12 11:55 · sessao f8e056c8e15d · RECUSA-DO-ADMIN-DIZ-O-QUE-FAZER · construtor · origem=Code

RESUMO: verde | proximo: Code certificar os REDs e mutantes, seguido do opus verificador | onde: app/ponto/tests/test_recusa_diz_o_que_fazer.py:105

### Decisões

- D-1. Restauradas as chamadas e a resposta original do copiloto. `app/core/views_ia.py:959,1021`
- D-2. Restaurada integralmente `checar_ausencia`. `app/ponto/services/checar_ausencia.py:15,38`
- D-3. Formatação administrativa condicionada a `motivo is not None`. `app/ponto/services/veredito_celula.py:631`
- D-4. Retirado o parâmetro órfão do formatador. Preservados os atributos da exceção. `app/ponto/services/ausencia.py:72-85`
- D-5. Três REDs independentes cobram as frases antigas do copiloto, incluindo o veto surgido após uma prévia aceita. `app/ponto/tests/test_recusa_diz_o_que_fazer.py:105-139`

### Diff

| Arquivo | Inserções | Retiradas |
|---|---:|---:|
| app/core/views_ia.py | 2 | 4 |
| app/ponto/services/ausencia.py | 2 | 5 |
| app/ponto/services/checar_ausencia.py | 2 | 4 |
| app/ponto/services/veredito_celula.py | 1 | 1 |
| **Produto** | **7** | **14** |
| app/ponto/tests/test_recusa_diz_o_que_fazer.py | 32 | 5 |

Produto: **21/21 linhas**. Testes: **37/60 linhas**. `git diff --check` e leitura sintática por `ast.parse` passaram nos arquivos alterados. [nao verificado]

### RED-CERTO — defeitos a plantar

**D-1 — Confirmação**

`app/core/views_ia.py:1019-1021`

Trecho corrigido:

```python
transaction.set_rollback(True)
return JsonResponse({'resposta': 'Nao lancou: %s' % e, 'motivo': 'intake_recusado'})
```

Mutante:

```python
msg = mensagem_recusa_admin(e, request.user)
transaction.set_rollback(True)
return JsonResponse({'resposta': 'Nao lancou: %s' % msg, 'motivo': 'intake_recusado'})
```

Restaurar também o import de `mensagem_recusa_admin` no topo. A cobrança literal da confirmação deve cair. `app/ponto/tests/test_recusa_diz_o_que_fazer.py:123-125`

**D-2 — Prévia**

`app/ponto/services/checar_ausencia.py:38`

Trecho corrigido:

```python
erros.append('ja existe %s em %s.' % (conflito.get_tipo_display(), conflito.data.strftime('%d/%m/%Y')))
```

Mutante:

```python
erros.append(mensagem_recusa_admin(None, usuario, ausencia=conflito))
```

Restaurar conjuntamente os encaixes necessários do mutante:

- Import de `mensagem_recusa_admin` e assinatura `def checar_ausencia(colaborador, tipo, data, dias_corridos=1, *, usuario=None):`. `app/ponto/services/checar_ausencia.py:10,15`
- Chamada `v = checar_ausencia(colab, lidos['tipo'], lidos['data'], dias, usuario=request.user)`. `app/core/views_ia.py:959`
- Assinatura `def mensagem_recusa_admin(erro, usuario, *, ausencia=None):` e atribuição `a = ausencia or getattr(erro, 'ausencia', None)`. `app/ponto/services/ausencia.py:79-80`

A cobrança literal da prévia deve cair pela mensagem enriquecida. `app/ponto/tests/test_recusa_diz_o_que_fazer.py:111-112`

**D-3 — Declaração de falta**

`app/ponto/services/veredito_celula.py:631`

Trecho corrigido:

```python
erros.append('ausencia: %s' % (mensagem_recusa_admin(e, autor) if motivo is not None else e))
```

Mutante:

```python
erros.append('ausencia: %s' % mensagem_recusa_admin(e, autor))
```

A cobrança literal da declaração deve cair. O teste simula a checagem inicial que ainda não viu o conflito e exercita a recusa real da escrita. `app/ponto/tests/test_recusa_diz_o_que_fazer.py:129-139`

### Caso de origem e leitores

- Caso nominal #5209 × #5210, em 28/10. Os fatos do veto e a orientação continuam vindo do formatador administrativo. `app/docs/CORTES.md:688`, `app/ponto/services/ausencia.py:89-104`
- DP — lançar, reverter rejeição, aprovar e editar. `app/ponto/views.py:2605,2768,2855,3048`
- Resolver — POST entrega `motivo`, inclusive vazio. `app/ponto/views.py:3634-3637`
- Declaração interna — omite `motivo` e transporta a recusa até o copiloto. `app/ponto/services/declarar_dia.py:243-248,277-279`, `app/core/views_ia.py:796-807`
- Outro leitor de `checar_ausencia` conserva a chamada de quatro argumentos. `app/ponto/tests/test_bo_atestado_range_absolve_tudo.py:142`
- REDs administrativos preservados no diff. `app/ponto/tests/test_recusa_diz_o_que_fazer.py:46-103`, `app/ponto/tests/test_veredito_view.py:61-79`

**Pendências:** execução dos REDs na BASE, queda dos mutantes, suíte, certificação pelo opus e reprodução do caso em produção [nao verificado]. [nao verificado]

LEI-AKITA: origem=app/ponto/services/ausencia.py:668-674 | testemunha=app/ponto/precedencia.py:170 | juizes novos=0 | padrao=Single Source of Truth.

## 27/12 11:55 · sessao 23bf71e5842c · ESMERIL-DA-FABRICA · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 4 | proximo: seguir a fila | onde: app/docs/CORTES.md:2530
ITENS: 1 verde | 2 verde | 3 verde | 4 verde [nao verificado]

**DIVERGENCIA**
- Nenhuma regra viva contrariada sem autorização expressa. O corte Ronald vale como ordem nos seus limites (CLAUDE.md:212-214).

**OBSERVACAO**
1. O item (1) preserva os pré-requisitos da Lista e da Folha. A proteção das vagas respeita «PROIBIDO [...] tirar vaga de obra em voo» (.claude/skills/fila-e-dossie/SKILL.md:39).
2. A parte A da Folha fica livre somente da espera pelo registro, conforme emenda expressa. O rito de mão única permanece inteiro, incluindo volta, verificador, suíte, bateria, mutantes, leitura final e pouso (app/docs/CORTES.md:2224,2530; CLAUDE.md:150-154; .claude/skills/suite-e-pistas/SKILL.md:21-24).
3. O item (2) mantém o pouso próprio do instrumento e a exceção autorizada de ordem (app/docs/LEIS.md:133; app/docs/CORTES.md:2305-2308).
4. Os textos são conciliáveis. O x_4 substitui expressamente os itens (3), (4) e o Pronto. Bateria já rodando termina e pousa, conforme x_1; o desarme fica restrito ao que está armado e ainda não iniciou (x_1_aval.txt:5; x_4_corte_que_emenda.txt:5,8).

**NAO VERIFICADO**
- Incorporação dos cortes 1135 e 1155 aos documentos da cópia. [nao verificado]
- Estado atual das duas obras, ensaio, VM e cumprimento dos 16 selos. [nao verificado]

## 27/12 11:53 · sessao e3ad96fb2c3a · ESMERIL-DA-FABRICA · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 7 | proximo: cumprir o aval | onde: app/docs/CORTES.md:2422
ITENS: 1 verde | 2 verde | 3 verde | 4 verde | proibido verde | pronto verde [nao verificado]

**DIVERGENCIA**

Nenhuma identificada nas regras conferidas. O corte Ronald vale como ordem nos seus limites literais (CLAUDE.md:212-218).

**OBSERVACAO**

1. Item (1) — O PAREI estaciona somente a ESMERIL (CLAUDE.md:191). A hora sem bateria nova está expressamente autorizada; as vagas Codex e demais despachos continuam pelas regras vigentes (.claude/skills/fila-e-dossie/SKILL.md:16-24). Marcar `RESPONDIDA por` quando vier o sim.
2. Item (2) — As condições de abertura e o desarme temporário estão expressamente autorizados (x_1_aval.txt:5). A ESPERA UNICA continua valendo, inclusive durante a janela, sem espera por alvo exclusivo (CLAUDE.md:302-317). Reconferir a VM após pausar a ACORDA evita largada concorrente (bin/pausar.sh:34-40).
3. Item (3) — A pausa exige quem, motivo e condição de saída (app/docs/LEIS.md:108). O aval fornece a saída: fechamento por qualquer motivo, limitado a três horas (x_1_aval.txt:6). A trilha decorre do comando, com `PAUSOU` e `SOLTOU` em `logs/pausas.log` (bin/pausar.sh:16,63,90). Usar `--soltar` no encerramento.
   A L-062 exige prazo, tripwire e item de fila (app/docs/LEIS.md:98). Há obra registrada no BACKLOG:3026, prazo expresso e selo da pausa em bin/tests/test_acorda.sh:501-511. A fiscalização do prazo cabe à sessão.
4. Item (4) — Subir comando e motivo da recusa é compatível com o precedente do K1 (app/docs/CORTES.md:1691). A ordem específica das 11:03 está [nao verificado].
5. Proibido — A retirada do lançador está expressamente autorizada. Bateria e leitura final da própria obra podem rodar: o item (2) as manda executar e o item (3) restringe outras obras (x_1_aval.txt:5-9). Permanecem exigíveis a regra do teto de host, APROVA-DIFF e pouso próprio (app/docs/CORTES.md:2304-2308).
6. Pronto — Compatível com a semana de uma porta. Registrar também o r.rc do pouso e dia e hora de início da semana, pelas exigências herdadas (app/docs/CORTES.md:2309). Vermelho próprio encerra com motivo (app/docs/CORTES.md:2422).
7. Outros cortes — Nenhuma emenda adicional necessária identificada.
   - A espera da Folha em CONSTROI-ENQUANTO-ESPERA está expressamente retirada pelo x_2_depois_de_folha_e_resolver.txt:4 (app/docs/CORTES.md:2530).
   - A precedência da GAVETA está coberta pela nova condição de abertura (app/docs/CORTES.md:2346).
   - GRADE-DA-MADRUGADA continua proibida dentro da janela (app/docs/CORTES.md:2412).
   - O orquestrador continua condicionado ao pouso do registro; sua reserva é de outra natureza (app/docs/CORTES.md:2235-2236).

**NAO VERIFICADO**

- Os dois cortes de 27/12 às 11:35 e 11:55 foram conferidos pelos anexos fornecidos; seus registros na cópia não foram localizados. [nao verificado]
- Falhas do lançador, estado atual da VM, ensaio, selos, TXT e pousos efetivamente realizados. [nao verificado]

## 27/12 11:53 · sessao bebb57c91196 · - · - · origem=Ronald (tmux)

RESUMO: vermelho | divergencias 2 | observacoes 4 | proximo: corrigir e reconferir antes de armar | onde: x_5_lancador_uma_vez.txt:17-26
ITENS: 1 verde | 2 vermelho | 3 vermelho | 4 verde [nao verificado]

**DIVERGENCIA**

1. **Ponto 1 de x_4 — ainda vivo na precedência.** O aval manda a bateria que «só estiver pronta» esperar. Um lançador anteriormente armado, ainda esperando, impede a janela e pode largar sua bateria depois de cumprido o item (1). A menor correção é desarmar os lançadores de produto que ainda não iniciaram a bateria, preservando os já iniciados e seus pousos. x_1_aval.txt:5-6; x_5_lancador_uma_vez.txt:17-20; x_7_travas_da_bateria.txt:24-30.
2. **Ponto 4 de x_4 — parcialmente resolvido.** O ensaio é reconferido e a hora vem por último. Ainda existe intervalo até gravar a abertura. A sombra pode perder o verde nesse intervalo. A suite também pode largar depois das 20:30, pois a montagem ocorre após a guarda. Menor correção: efetivar a abertura junto da largada da suite, com o ensaio protegido e a hora conferida nesse ato. x_5_lancador_uma_vez.txt:19,25-34; bin/sombra.sh:429-431,545-568; app/docs/CORTES.md:2305.

**OBSERVACAO**

1. **Ponto 2 de x_4:** a corrida permanece no mecanismo. Dois reservadores podem passar por `reservada` e o segundo apagar a reserva do primeiro antes do `set -C`. A conduta de tentativas sucessivas evita esse cenário. x_5_lancador_uma_vez.txt:21-23.
2. **Ponto 3 de x_4: resolvido.** A reserva deixou de acompanhar a espera pelas duas obras. x_5_lancador_uma_vez.txt:18-23.
3. **Ponto 5 de x_4: resolvido pela conduta informada.** A sessão deve aguardar o pouso devido mesmo no intervalo sem processo vivo. x_1_aval.txt:5; x_5_lancador_uma_vez.txt:17-19. [nao verificado]
4. Ainda existe espera indefinida pelo recibo dos selos, anterior à reserva. Contraria a descrição de tentativa única, sem contrariar diretamente o aval. x_5_lancador_uma_vez.txt:7.

**NAO VERIFICADO**

- Abertura com obra ainda contando: recusada para registros corretos de `item1.txt`. A correspondência desses registros com o estado real permanece [nao verificado]. x_5_lancador_uma_vez.txt:10-13.
- Abertura sobre produto: recusada para os processos reconhecidos pela expressão de busca. Os argumentos dos lançadores reais permanecem [nao verificado]. x_5_lancador_uma_vez.txt:17-19.
- Atualização do PROXIMO, cadeia reg9, encerramento da janela e cumprimento efetivo do Pronto. [nao verificado]

## 27/12 11:52 · sessao 8d827b2a9ae9 · SMOKE-NAVEGADOR-NAO-FECHA-SALDO · construtor · origem=Code

RESUMO: verde | proximo: Code conferir RED-CERTO, mutantes e suite | onde: app/core/tests/test_smoke_resolver_portas.py:138

**Decisões executadas**

- D-1. `self.addCleanup(invalidar_cache)` registrado antes da criação do tipo. `app/ponto/tests/test_o10d_troca_na_tela.py:285`
- D-2. Ambas as classes limpam o cache em cada `setUp`, preservando suas asserções. `app/ponto/tests/test_catalogo_ausencias.py:30` e `:51`
- D-3. Limite de 1,5 s, com comentário sobre o filho de 2,5 s. `app/core/tests/test_smoke_feriado_chromium_encerramento.py:180`
- D-4. Folga de abertura de 30 s, orçamento da página de 18 s e asserção incluindo os 4 s de observação. `app/core/tests/test_smoke_resolver_portas.py:83`, `:109` e `:138`
- D-5. Nenhuma espera adicional introduzida. `app/core/tests/smoke_processo.py:66` e `app/core/tests/test_smoke_resolver_portas.py:109`. Duração real [nao verificado].

**Mutantes para o Code**

R-1. Retirar conjuntamente as três limpezas.

```diff
-        self.addCleanup(invalidar_cache)
         TipoAusencia.objects.create(codigo='troca_de_plantao', nome='Troca de plantão', efeito='abona')
```

`app/ponto/tests/test_o10d_troca_na_tela.py:285`

Retirar de ambas as classes:

```diff
-    def setUp(self):
-        CAT.invalidar_cache()
```

`app/ponto/tests/test_catalogo_ausencias.py:30` e `:51`

Executar `Recusas.test_R02` seguido do catálogo, no mesmo processo. Os três RED esperados são os testes das linhas `:42`, `:54` e `:62` do catálogo. Reprodução [nao verificado]. [nao verificado]

R-2. Plantar em `app/core/tests/smoke_processo.py:49`:

```diff
-    alarme = Timer(limite_s, encerra_grupo)
+    alarme = Timer(limite_s, expirou.set)
```

O alarme registra a expiração sem matar o filho durante a saída do contexto. Selo esperado: `test_prazo_cobre_saida_do_contexto_quando_entrada_falha`, na asserção de 1,5 s. `app/core/tests/test_smoke_feriado_chromium_encerramento.py:181`. RED [nao verificado].

R-3. Plantar em `app/core/tests/test_smoke_resolver_portas.py:82`:

```diff
-FOLGA_VEREDITO_S = 10
+FOLGA_VEREDITO_S = 0
```

O tempo da página mais a observação alcançaria pelo menos 22 s. Selo esperado: `test_etapa_sem_fim_devolve_prazo_da_etapa_antes_da_porta`, na nova asserção da linha `:138`. RED [nao verificado].

**Conferência**

- Diff de 4 arquivos de teste, 13 inserções e 2 remoções. Total de 15 linhas alteradas, dentro do teto de 45. [nao verificado]
- `git diff --check` passou. [nao verificado]
- Suite, execução dos mutantes e abertura retardada em 12 s [nao verificado]. Certificação pendente pelo Code e opus. [nao verificado]

LEI-AKITA: origem=app/ponto/tests/test_o10d_troca_na_tela.py:285 + app/core/tests/test_smoke_feriado_chromium_encerramento.py:181 + app/core/tests/test_smoke_resolver_portas.py:109, testemunha=app/ponto/catalogo/ausencias.py:263 + app/core/tests/smoke_processo.py:49 + app/core/tests/test_smoke_chromium.py:146, RED=R-1/R-2/R-3 [nao verificado], quem-mais-le=app/ponto/tests/test_catalogo_ausencias.py:23 e :48 + app/core/tests/test_smoke_resolver_portas.py:187, juizes novos=0, padrao=n/a (instrumento)

## 27/12 11:52 · sessao e113b45f7174 · GESTAO-DE-CAMPO-PAGINA-UNICA-F2 · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED-CERTO, mutantes, recorte e suite | onde: app/templates/core/partials/_supervisores_script.html:514

Construção entregue na cópia indicada, sobre `45d8f85dda2345073afcaaf95041f1156019f21a`.

**Diff: 1.346 linhas, das quais 695 de testes.** Dentro do apetite de aproximadamente 1.550 linhas, com até 720 de testes. [nao verificado]

O verde refere-se à construção e à conferência estática. A certificação funcional permanece com o Code e o opus verificador. [nao verificado]

## 1. Decisões implementadas

| Decisão | Implementação |
|---|---|
| D-1 | Leitura GET da gaveta completa e molde compartilhado. `app/core/views_painel_campo.py:154` |
| D-2 | Dois quadros, destinatário condicionado, Dar e Tirar. `app/templates/core/partials/_supervisores_quadros.html:27,56,67` |
| D-3 | Controlador da gaveta, prévia, seleção, gravação e retorno. `app/templates/core/partials/_supervisores_script.html:514` |
| D-4 | Provas de navegador, regressões e lápide. `app/core/tests/test_smoke_supervisao_campo.py:870`, `app/docs/LAPIDES.md:1064` |
| D-5 | Uma única construção na mesma cópia, HEAD preservado. |
| D-6 | Sessão, GET, `never_cache`, `gerir_usuarios`, 403 e 404. `app/core/views_painel_campo.py:151` |
| D-7 | Fotografia pelos leitores existentes e acumulador compartilhado. `app/core/views_painel_campo.py:157`, `app/templates/core/partials/_supervisores_script.html:20` |
| D-8 | POST com donos vistos, conta vista na exclusão e ato original. `app/templates/core/partials/_supervisores_script.html:352,356,625` |
| D-9 | Volta ao supervisor com releitura e consumo da atualização pendente. `app/templates/colaboradores/partials/_gaveta_posto_script.html:13` |
| D-10 | Troca parcial do dia a dia. `app/templates/core/partials/_supervisores_script.html:703` |
| D-11 | Identidade da abertura e série da releitura. `app/templates/core/partials/_supervisores_script.html:510,580,680` |
| D-12 | Censo e retirada dos ramos do terceiro quadro. `app/docs/LAPIDES.md:1064` |
| D-13 | Endereços, duas cascas, diálogo e Histórico preservados. `app/core/tests/test_smoke_painel_campo.py:128`, `app/core/tests/test_smoke_supervisao_campo.py:663` |
| D-14 | Foco na abertura, retorno do posto e fechamento. `app/templates/core/partials/_supervisores_script.html:556,733` |
| D-15 | Motivo proveniente de `supervisores`, pelo juiz existente. `app/core/views_painel_campo.py:158`, `app/core/views_supervisao_campo.py:89` |
| D-16 | Lista de supervisores e controlador compartilhado do posto preservados. `app/core/views_supervisao_campo.py:134`, `app/templates/colaboradores/postos.html:61` |
| D-17 | Recusa dentro da gaveta, nomes alterados e reconciliação das marcas. `app/templates/core/partials/_supervisores_script.html:126,156` |
| D-18 | Lápide registrada. `app/docs/LAPIDES.md:1064` |
| D-19 | Identidade da abertura substitui `aberta`. `app/templates/colaboradores/partials/_gaveta_posto_script.html:10` |
| D-20 | Gravação encerrada fora de cena dispara atualização. `app/templates/colaboradores/partials/_gaveta_posto_script.html:188,267` |
| D-21 | Guarda da busca antes do pedido e na resposta. `app/templates/colaboradores/partials/_gaveta_posto_script.html:90` |
| D-22 | Releitura usa valores submetidos e conserva o formulário vivo. `app/templates/core/partials/_supervisores_script.html:680,722` |
| D-23 | Falha automática conserva conteúdo e apresenta aviso. `app/templates/core/partials/_supervisores_script.html:695` |
| D-24 | Gaveta genérica da casa preservada. `app/templates/core/_drawer_generico.html:12` |

## 2. Matriz de estados e provas

Referências de testes abreviadas nesta tabela: [nao verificado]

- **S** = `app/core/tests/test_smoke_supervisao_campo.py`
- **P** = `app/core/tests/test_smoke_gaveta_do_posto.py`
- **T** = `app/core/tests/test_supervisao_campo.py`

| Estado ou ação | Prova escrita |
|---|---|
| Abrir pelo nome | S:870 |
| Abrir pela última atividade | `app/core/tests/test_smoke_painel_campo.py:128` |
| Abrir pelo supervisor de um posto | Molde e controlador em `app/templates/core/partials/_supervisores_moldes_postos.html:4` e `_supervisores_script.html:385`. Prova específica do clique [nao verificado] |
| Marcar e desmarcar posto | S:848 |
| Marcar praça e projetar carga | S:870 |
| Trocar Sem supervisor/De outro | S:1241 |
| Buscar e conservar somente marcas visíveis | S:1192,1622 |
| Dar e reler carga | S:870 |
| Tirar e desfazer | S:1241 |
| Recusa 409 e conservação das marcas válidas | S:1192 |
| Trocar dia sem perder prévia e marcas | S:1192 |
| Ir ao posto | S:870 |
| Pôr gente e conservar Voltar | S:1563 |
| Tirar gente e conservar Voltar | S:1593 |
| Voltar com releitura e foco no posto | S:870,1563,1593 |
| Excluir, cancelar, confirmar e restaurar foco | S:777,1542 |
| Fechar durante a carga | S:1140 |
| Abrir B e liberar resposta de A | S:1140,1160 |
| Fechar durante POST | P:280, S:1039 |
| Histórico com digitação em curso | S:1279 |
| Falha de releitura do Histórico | S:1279 |

## 3. RED-CERTO

Motivos esperados de RED por leitura do código. Execução de todos os testes e mutantes [nao verificado]. [nao verificado]

| RED | Testemunha e motivo |
|---|---|
| R-1 | S:870. Na BASE, o clique no supervisor não abre a gaveta completa. Prova preparada com entrada efetiva via CDP, nas duas cascas, a 1920, 1366, 412 e 360. |
| R-2 | S:848,1527. Na BASE existem terceiro quadro e escolha prévia do supervisor. |
| R-3 | S:1140,1160. Na BASE falta a abertura completa e sua releitura específica. |
| R-4 | `app/core/tests/test_painel_campo_postos.py:103`, S:870,1192. Na BASE falta a leitura da carga da gaveta e sua prévia. |
| R-5 | S:1241. Na BASE falta Dar/Tirar/Desfazer dentro da gaveta. O selo existente dos escritores permanece em T:570. |
| R-6 | S:1192. Na BASE falta a recusa dentro da gaveta e a reconciliação dos donos. O posto alterado continua em De outro, evitando que o filtro sozinho faça o teste passar. | [nao verificado]
| R-7 | S:1192, `app/core/tests/test_painel_campo.py:709`. Na BASE trocar o dia substitui a gaveta inteira. |
| R-8 | S:1563,1593, P:255. Na BASE falta a volta contextual e a releitura do supervisor. |
| R-9 | S:777,1542. Na BASE o destino alternativo fica no quadro escolhido. |
| R-10 | T:147,212,753. Na BASE inexiste a rota específica com universo, motivo e acesso próprios. |
| R-11 | T:502,740. A nova leitura ainda não existe na BASE. Comparações acrescentadas para postos, colaboradores e supervisores, incluindo consultas HTTP e da view. |
| R-12 | S:1160,1640,1675. Provas de releitura atrasada, falha e duplo clique. A releitura específica do supervisor inexiste na BASE. |
| R-13 | S:663,686,1527. Os endereços são regressões preservadas. A cobrança nova de exatamente dois quadros cai na BASE. |
| R-14 | Regressão existente em `app/ponto/tests/test_o10d_troca_no_navegador.py:232`. Resultado [nao verificado]. |
| R-15 | S:848,1527. Seleção, partição e ações condicionadas. |
| R-16 | S:1192, T:212,593. Donos vistos, recusa integral, marcas e elegibilidade. |
| R-17 | S:870,1160,1192,1542,1563,1675. Identidades, dia parcial, retorno, foco, duplo POST e arraste. |
| R-18 | T:502,740. Igualdade das consultas ao variar o universo e trilha por alteração. |
| R-19 | S:1039, modalidade `direta`. A BASE depende do fechamento para emitir a atualização. |
| R-20 | P:317. Na BASE o temporizador sobrevive à troca direta para uma pessoa. Também cobre resposta já enviada e HTTP 500 atrasado. |
| R-21 | S:1279. Na BASE a releitura submete o texto em digitação e substitui o formulário. A falha destrói o conteúdo anterior. |
| R-22 | S:1039,1279, P:317. Guardas de cena, busca atrasada, filtros submetidos e emissão única. |

## 4. Mutantes a plantar separadamente

Os trechos **antes** correspondem ao código entregue ou ao escritor existente indicado. Os trechos **depois** são mutantes propostos para o Code aplicar individualmente e retirar após a prova.

### R-15 — Terceiro quadro

`app/templates/core/partials/_supervisores_quadros.html:56`

Antes:

```html
<section class="quadro" data-quadro="postos" tabindex="-1" aria-label="Postos">
```

Depois:

```html
<section class="quadro" data-quadro="dele"></section>
<section class="quadro" data-quadro="postos" tabindex="-1" aria-label="Postos">
```

Testemunha: S:1527.

### R-15 — Contar posto já do destinatário

`app/templates/core/partials/_supervisores_script.html:105`

Antes:

```javascript
const marcadosParaDar = () => marcadosDe('postos').filter(posto => posto.dataset.dono !== estado.destinatario);
```

Depois:

```javascript
const marcadosParaDar = () => marcadosDe('postos');
```

Testemunha: S:848, que cobra Dar 1 com dois postos marcados, um já pertencente ao destinatário.

### R-15 — Permitir Dar zero

`app/templates/core/partials/_supervisores_script.html:119`

Antes:

```javascript
dar.hidden = !estado.destinatario || !n;
```

Depois:

```javascript
dar.hidden = !marcados.length;
```

Para que a mutação produza Dar zero em vez de uma exceção na apresentação, substituir também a leitura do nome por `linhaDe(estado.destinatario)?.dataset.nome || ''`.

Testemunha: S:848.

### R-15 — Omitir Tirar

`app/templates/core/partials/_supervisores_script.html:121`

Antes:

```javascript
tirar.hidden = !marcadosParaTirar().length;
```

Depois:

```javascript
tirar.hidden = true;
```

Testemunha: S:848.

### R-16 — Substituir dono visto pelo relido

`app/colaboradores/services/estrutura.py:236`

Antes:

```python
if not eventos and any(donos.get(pk) != visto for pk, visto in vistos.items()):
    raise SupervisaoRecusada(_DONO_MUDOU)
```

Depois:

```python
vistos = {pk: donos.get(pk) for pk in vistos}
if not eventos and any(donos.get(pk) != visto for pk, visto in vistos.items()):
    raise SupervisaoRecusada(_DONO_MUDOU)
```

Testemunhas: T:593, S:1192.

### R-16 — Aceitar lote parcial

Mesmo trecho do escritor.

Depois:

```python
if not eventos:
    destinos = {pk: destino for pk, destino in destinos.items()
                if donos.get(pk) == vistos[pk]}
```

Testemunhas: T:593, S:1192, que exigem 409 para o lote inteiro.

### R-16 — Restaurar marca com dono alterado

`app/templates/core/partials/_supervisores_script.html:129`

Antes:

```javascript
mudaram.forEach(posto => selecao.marcados.delete(posto.dataset.posto));
```

Depois: remover essa linha.

Testemunha: S:1192. Norte passa de Bruno para Dora e continua no recorte De outro. A marca precisa desaparecer pela reconciliação.

### R-16 — Retirar elegibilidade

`app/templates/core/partials/_supervisor_gaveta.html:19`

Antes:

```django
{% if not carga.motivo %}
```

Depois:

```django
{% if carga %}
```

Testemunhas: T:147,212.

### R-17 — Resposta de A sobrescrever B

`app/templates/core/partials/_supervisores_script.html:580`

Antes:

```javascript
if (!emCena(contexto) || pedido !== serieGaveta) return [];
```

Depois:

```javascript
if (pedido !== serieGaveta) return [];
```

Testemunha: S:1160.

### R-17 — Trocar dia apaga a gaveta

`app/templates/core/partials/_supervisores_script.html:707`

Antes:

```javascript
atualizarAtividade(secao, url, false);
```

Depois:

```javascript
abrirDrawer(titulo.textContent, url, 760);
```

Testemunha: S:1192.

### R-17 — Perder Voltar após pôr gente

`app/templates/colaboradores/partials/_gaveta_posto_script.html:164`

Antes:

```javascript
if (atual(raiz)) { clearTimeout(espera); corpo().innerHTML = nova; mostrarVolta(); }
```

Depois:

```javascript
if (atual(raiz)) { clearTimeout(espera); corpo().innerHTML = nova; }
```

Testemunhas: S:1563,1593.

### R-17 — Suprimir releitura do supervisor

`app/templates/core/partials/_supervisores_script.html:630`

Antes:

```javascript
window.abrirPainelPosto(pk, null, {nome: contexto.nome, voltar: () => carregarSupervisor(contexto, pk)});
```

Depois:

```javascript
window.abrirPainelPosto(pk, null, {nome: contexto.nome, voltar: () => titulo.focus()});
```

Testemunhas: S:870,1563.

### R-17 — Suprimir foco de retorno

`app/templates/core/partials/_supervisores_script.html:563`

Antes:

```javascript
(alvo || (atividade && local?.querySelector('[data-atividade-supervisor]')) || titulo).focus();
```

Depois:

```javascript
titulo.focus();
```

Testemunhas: S:870,1563,1593.

### R-17 — Permitir segundo POST

`app/templates/core/partials/_supervisores_script.html:157`

Antes:

```javascript
if (gravando) return;
```

Depois: remover essa linha.

Testemunha: S:1675, com dois cliques e fila de pedidos conferida.

### R-17 — Reintroduzir arraste para tirar

`app/templates/core/partials/_supervisores_script.html:470`

Antes:

```javascript
const linha = alvo.closest('tr[data-supervisor]');
```

Depois:

```javascript
if (quadro.dataset.quadro === 'postos') {
  const postos = arrastado.postos.filter(posto => posto.dataset.dono);
  return postos.length ? {lugar: quadro, faz: () => tirar(postos)} : null;
}
const linha = alvo.closest('tr[data-supervisor]');
```

Testemunhas: S:1542,1622.

### R-18 — Consulta por posto

`app/core/views_painel_campo.py:157`

Antes:

```python
postos = postos_com_equipe()
```

Depois:

```python
postos = postos_com_equipe()
for linha in postos:
    Colaborador.objects.filter(posto=linha['posto']).exists()
```

Testemunha: T:502.

### R-18 — Consulta por supervisor

`app/core/views_painel_campo.py:158`

Antes:

```python
cargas = supervisores(postos, com_equipe=True)
```

Depois:

```python
cargas = supervisores(postos, com_equipe=True)
for carga in cargas:
    Colaborador.objects.filter(pk=carga['dono'].pk).exists()
```

Testemunha: T:502.

### R-22 — Cena dependente do fechamento

`app/templates/colaboradores/partials/_gaveta_posto_script.html:188`

Antes:

```javascript
if (cena !== numeroAberturaDrawer) refazerTabela();
```

Depois:

```javascript
if (document.getElementById('drawer-geral-backdrop').style.display === 'none') refazerTabela();
```

Testemunha: S:1039, modalidade direta.

### R-22 — Temporizador fora de cena

`app/templates/colaboradores/partials/_gaveta_posto_script.html:92`

Antes:

```javascript
if (!emCena() || !gaveta()) return;
```

Depois: remover essa linha.

Testemunha: P:317, modalidade anterior aos 250 ms.

### R-22 — Resposta atrasada da busca

`app/templates/colaboradores/partials/_gaveta_posto_script.html:98`

Antes:

```javascript
if (pedido !== serie || !atual(raiz)) return;
```

Depois:

```javascript
if (pedido !== serie) return;
```

Testemunha: P:317, modalidade `em_voo`.

Mutação independente da falha atrasada, no mesmo arquivo:

Antes:

```javascript
if (pedido === serie && atual(raiz)) lista.textContent = falhou('Erro na busca', erro);
```

Depois:

```javascript
if (pedido === serie) lista.textContent = falhou('Erro na busca', erro);
```

Testemunha: P:317, modalidade `falha`.

### R-22 — Enviar busca em digitação

`app/templates/core/partials/_supervisores_script.html:722`

Antes:

```javascript
Array.from(form.elements).filter(campo => campo.name).forEach(campo => filtros.set(campo.name, campo.defaultValue));
```

Depois:

```javascript
Array.from(form.elements).filter(campo => campo.name).forEach(campo => filtros.set(campo.name, campo.value));
```

Testemunha: S:1279.

### R-22 — Falha automática destrói conteúdo

`app/templates/core/partials/_supervisores_script.html:695`

Antes:

```javascript
avisoAtualizacao(secao, 'A atividade não atualizou: ' + causa(falha));
```

Depois:

```javascript
secao.replaceChildren();
avisoAtualizacao(secao, 'A atividade não atualizou: ' + causa(falha));
```

Testemunha: S:1279.

### R-22 — Emissão duplicada

`app/templates/colaboradores/partials/_gaveta_posto_script.html:270`

Antes:

```javascript
document.dispatchEvent(new CustomEvent('postos:mudaram'));
```

Depois:

```javascript
document.dispatchEvent(new CustomEvent('postos:mudaram'));
document.dispatchEvent(new CustomEvent('postos:mudaram'));
```

Testemunha: S:1039, pela fila exata de pedidos.

## 5. L-111

Lápide registrada em `app/docs/LAPIDES.md:1064`.

> Aval CAMPO-GAVETA-DO-SUPERVISOR-2712-0740, itens 1, 5 e 7. Pela L-111 saem o terceiro quadro `dele`, o estado `escolhido`, `escolhida`, `escolher`, `repartir` e a classe `tr.escolhido`, bem como os destinos de arraste para o quadro próprio e de volta a Postos. O destino alternativo de Excluir passa ao pé da gaveta. O molde de posto/praça é comum. Continuam com chamadores a busca de pessoas, a lista de supervisores e o script da gaveta do posto no cadastro.

Texto para a sessão: **GESTAO-DE-CAMPO-PAGINA-UNICA-F2 — retirada do quadro escolhido e seus ramos exclusivos pela L-111, com lápide 84.**

## 6. Testes adaptados [nao verificado]

- `app/core/tests/test_supervisao_campo.py:128` — partição de três para dois lados e prova da nova leitura.
- `app/core/tests/test_painel_campo_postos.py:103` — igualdade das fotografias da página e da gaveta.
- `app/core/tests/test_painel_campo.py:709` — atividade da gaveta completa, parcial e PDF.
- `app/core/tests/test_smoke_supervisao_campo.py:138` — ações e verificações anteriormente dependentes do quadro escolhido, incluindo arraste, exclusão, busca, seleção, releitura e foco.
- `app/core/tests/test_smoke_painel_campo.py:128` — última atividade abre a gaveta completa, com troca parcial de dia.
- `app/core/tests/test_smoke_gaveta_do_posto.py:280` — atualização imediata após gravação encerrada em outra cena.

A prova de entrada efetiva utiliza o driver Chromium da casa com um adaptador temporário de CDP no teste. `app/core/tests/test_smoke_supervisao_campo.py:115`. Execução desse adaptador [nao verificado].

## 7. Contagem do diff

| Arquivo | Adições | Retiradas |
|---|---:|---:|
| `app/core/urls.py` | 1 | 0 |
| `app/core/views_painel_campo.py` | 22 | 1 |
| `app/templates/core/partials/_supervisores_quadros.html` | 10 | 23 |
| `app/templates/core/partials/_supervisores_linha.html` | 1 | 1 |
| `app/templates/core/partials/_supervisores_moldes_postos.html` | 7 | 0 |
| `app/templates/core/partials/_supervisor_gaveta.html` | 45 | 0 |
| `app/templates/core/partials/_painel_campo_dia.html` | 2 | 2 |
| `app/templates/core/partials/_supervisores_script.html` | 346 | 117 |
| `app/templates/colaboradores/partials/_gaveta_posto_script.html` | 47 | 17 |
| `app/core/tests/test_painel_campo.py` | 12 | 0 |
| `app/core/tests/test_painel_campo_postos.py` | 5 | 0 |
| `app/core/tests/test_supervisao_campo.py` | 52 | 3 |
| `app/core/tests/test_smoke_supervisao_campo.py` | 475 | 87 |
| `app/core/tests/test_smoke_painel_campo.py` | 3 | 3 |
| `app/core/tests/test_smoke_gaveta_do_posto.py` | 49 | 6 |
| `app/docs/LAPIDES.md` | 9 | 0 |
| **Total** | **1.086** | **260** |

## 8. Conferência e pendências

- AST dos oito arquivos Python e sintaxe dos controladores JavaScript conferidas estaticamente.
- `git diff --check` sem apontamentos.
- HEAD conferido na base solicitada.
- REDs, mutantes, Chromium, contagem efetiva de consultas, recorte, regressão de troca de plantão, suíte e produção [nao verificado]. [nao verificado]

O `node` está indisponível nesta cópia. A conferência sintática JavaScript foi realizada no avaliador disponível, sem executar os controladores ou as sondas.

**LEI-AKITA:** origem=app/core/views_supervisao_campo.py:23-98 e app/core/atos_de_gestao.py:599-652, testemunha=app/core/views_painel_campo.py:154 e app/templates/core/partials/_supervisores_script.html:514, RED=R-1 a R-22, quem-mais-le=app/templates/colaboradores/postos.html:61, juizes novos=0, padrao=Single Source of Truth.

## 27/12 11:51 · sessao ba40133255fe · FOLHA-GESTAO-ETAPA-2 · leitura · origem=Code

RESUMO: achado | proximo: reduzir a sincronizacao da busca | onde: app/templates/folha/gestao.html:63
DECISAO: reduzir | lei: CLAUDE.md:230-235,279-281

## 1. Mesma classe

**Sim.**

- x_2, B2: “Curado apenas nos exemplos. Ainda há divergência dos filtros e perda da busca.”
- x_3, B2: “A classe da perda de busca permanece aberta.”

A segunda volta conserva dois escritores capazes de apagar texto digitado depois do pedido. app/templates/folha/gestao.html:63-74.

## 2. O PRINCIPIO

| Critério literal de CLAUDE.md:166-172 | B2 |
|---|---|
| Grava dinheiro errado | [nao verificado] |
| Mexe em competencia exportada | [nao verificado] |
| Corrompe ou mistura dado em silencio | Perde texto transitório, sem corrupção persistente demonstrada. app/templates/folha/gestao.html:63-74 |
| Nao tem volta | Recuperável mediante nova digitação. app/templates/folha/gestao.html:29 |
| Regressao criada pela volta | Sim, a regressão de sincronização registrada em x_2 persiste. app/templates/folha/gestao.html:64-72 |
| Bug provado no caminho da fatia | Sim, há produtor pelos controles reais. app/templates/core/_filtro_campos.html:106-109 |
| Entrega obrigatoria ou PRONTO nao cumpridos | Descumprimento independente do Pronto literal [nao verificado] |

**Bloqueia pela regressão.** A pessoa perde o trecho digitado depois do primeiro pedido, até redigitá-lo. Na resposta saudável vê o texto recuar sem aviso. Na falha recebe aviso de conexão, sem informação específica sobre a perda da digitação. app/templates/folha/gestao.html:63-74; app/templates/core/_dialogo.html:73-76.

No Fechamento de x_6, os lotes substituem linhas da tabela. A busca antiga, hoje escondida, filtra localmente as linhas existentes. A resposta do lote não escreve no campo. A reaplicação automática desse filtro às linhas recém-chegadas [nao verificado]. app/templates/ponto/fechamento.html:167,185-187,281,300-312.

**ENTRADA (2):** alcance declarado de 581 colaboradores, zero minutos, nenhuma competência afetada financeiramente pela parte A. Quantos sofreram B2 [nao verificado]. app/docs/CORTES.md:2212.

**ENTRADA (3):** o aviso existente informa a falha, mas não conserva a digitação. app/templates/core/_dialogo.html:73-76; app/templates/folha/gestao.html:72.

## 3. REDUZIR

**Escolho (a).** Retirar a autoridade da resposta parcial sobre o texto da busca. A busca conserva a digitação, enquanto lista, endereço e chips representam o último recorte confirmado. app/templates/folha/gestao.html:53-74; app/folha/views_gestao.py:175-183.

A opção (b) exigiria registrar o texto de cada pedido e compará-lo também na falha. Acrescentaria coordenação ao mecanismo que originou a classe. CLAUDE.md:179-183; app/templates/folha/gestao.html:41-74.

**Antes** — app/templates/folha/gestao.html:62-65

```javascript
} else {
  campo.defaultValue = valor;
  if (campo.type !== 'search' || campo !== document.activeElement) campo.value = valor;
}
```

**Depois**

```javascript
} else if (campo.type !== 'search') {
  campo.defaultValue = valor;
  campo.value = valor;
}
```

**Antes** — app/templates/folha/gestao.html:72

```javascript
document.getElementById('gestao-form').reset();
```

**Depois**

```javascript
const busca = document.getElementById('fu-q');
busca.defaultValue = busca.value;
document.getElementById('gestao-form').reset();
```

São seis linhas de diff de produto, contando inserções e exclusões. O `reset()` conserva o texto atual da busca como valor de repouso e restaura os demais controles. Funcionamento no navegador [nao verificado].

### Percursos conferidos

| Percurso | Efeito da redução |
|---|---|
| Voltar/avançar | A recarga integral renderiza a busca do endereço. app/templates/folha/gestao.html:7,28; app/templates/core/_filtro_campos.html:107 |
| X do chip ou limpar | O próprio clique esvazia o campo e envia o valor vazio. app/templates/core/_filtro_ativos.html:16-27; app/templates/core/_filtro_universal.html:30-34 |
| Pílula da barra | Navega pelo documento, carregando o recorte canônico. app/folha/retrato_folha.py:960,1088; app/templates/core/_barra_gestao.html:68 |
| Motivo, detalhe e paginação | Os links parciais carregam o recorte confirmado que os produziu. app/folha/views_gestao.py:73-77,99-110; app/templates/folha/_gestao_lista.html:16-17,29-30,58-60 |
| Preferência guardada | Guarda empresa. A busca vem do GET. app/folha/views_retrato.py:164-166,223 |
| Endereço aberto com outro `q` | O documento novo renderiza esse `q`. app/folha/views_gestao.py:158-181; app/templates/core/_filtro_campos.html:107 |

**Perda aceita:** a normalização visual de maiúsculas e espaços e a restauração automática da busca confirmada após falha. app/core/filtro.py:68-87; app/templates/folha/gestao.html:63-72.

Existe divergência residual deliberada. Após falhar uma busca B, o campo conserva B. Um link parcial de detalhe ou página ainda pode trazer o recorte A. A lista e os chips mostram A até novo pedido bem-sucedido ou recarga. A redução preserva B para a pessoa poder reenviá-lo. app/folha/views_gestao.py:99-123; app/templates/core/_filtro_ativos.html:12-18.

Esta é a redução explícita de comportamento dentro do teto, sujeita ao RED. CLAUDE.md:230-235,279-281.

## 4. ENCERRAR

Encerrar sem pouso atende à saída prevista no corte. Perde-se a entrega da parte A, incluindo recolhimento por motivo e pessoa, horas do fechamento, ajustes e TXT pela gaveta. app/docs/CORTES.md:2212.

Escolho reduzir porque o escritor responsável pode sair mantendo essas entregas e o aviso existente. app/templates/folha/gestao.html:53-74; CLAUDE.md:272-275,279-281.

## 6. BACKLOG

- **B4 — FOLHA-GESTAO-SALDO:** seleção composta por URL apresenta Falta resolver 10 contra Bloqueados 13 na fixture. app/folha/tests/test_gestao_folha.py:540-554.
- **F1 — FOLHA-GESTAO-SALDO:** empresa oculta aceita por URL ou preferência diverge do seletor. app/folha/views_retrato.py:161-173; app/folha/views_gestao.py:133.
- **F2 — FOLHA-GESTAO-SALDO:** sessão expirada durante POST do TXT recebe aviso genérico de download. app/templates/folha/gestao.html:89-94,124-125.

## 5. Pedido do construtor

PAPEL: construir

OBRA: FOLHA-GESTAO-ETAPA-2 — parte A, redução final.

APETITE: até 6 linhas de produto e 40 de teste, somando inserções e exclusões. Redução pela ENTRADA-DE-OBRA (5), CLAUDE.md:279-281. [nao verificado]

BASE: @H@

COPIA: @W@ (HEAD = BASE, limpa)

CASO-DE-ORIGEM: DP continua digitando enquanto uma busca está em trânsito → resposta ou falha conserva o texto posterior e o próximo GET aplica esse texto. app/templates/folha/gestao.html:53-74.

ARQUIVOS
- app/templates/folha/gestao.html
- app/folha/tests/test_smoke_gestao_folha.py

leitores:
- Formulário, filtros, chips e recorte canônico. app/folha/views_gestao.py:162-183.
- Histórico, limpeza e corrida no navegador. app/folha/tests/test_smoke_gestao_folha.py:474-519,733-840.

escritores:
- Resposta parcial e restauração após falha. app/templates/folha/gestao.html:53-74.
- Limpeza explícita pelo usuário. app/templates/core/_filtro_universal.html:30-34.

decisoes:
- D1. Aplicar literalmente os dois trechos da redução acima. app/templates/folha/gestao.html:62-72.
- D2. Adaptar somente a expectativa de R16 que exige restaurar o texto após falha. Conservar as demais verificações. app/folha/tests/test_smoke_gestao_folha.py:803-840.

RED:
- R16, sucesso: reter GET de PESSOA, acrescentar X, sair do campo e entregar a primeira resposta antes do segundo GET. Exigir PESSOAX preservado e segundo pedido, URL e lista correspondentes. Defeito plantado: restaurar o ramo original de escrita da busca. app/templates/folha/gestao.html:62-65.
- R16, rede: reter GET de PESSOA com falha, acrescentar X mantendo foco e entregar a falha antes do segundo GET. Exigir o aviso, PESSOAX preservado e segundo pedido, URL e lista correspondentes. Defeito plantado: retirar as duas linhas anteriores ao `reset()`. app/templates/folha/gestao.html:72.

perguntas de lei: 0

PROIBIDO: mecanismo novo, terceira volta, ampliar escopo, corrigir fila, tocar Fechamento, Exportar, motor, menu ou parte B. app/docs/CORTES.md:2212; CLAUDE.md:279-281.

ENTREGA: RED anterior à redução, ambos os mutantes mortos, conservação de R15 e R16, suíte inteira e leitura final de mão única. Import novo somente no topo do arquivo. CLAUDE.md:163-178; app/docs/CORTES.md:2212,2348. Execução, desempenho, bytes efetivos e identidade independente do HEAD [nao verificado].

_7526 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
