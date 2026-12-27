# CODEX-ESTADO

> Ultima resposta processada: **27/12/2026 15:57** · publicado em **27/12/2026 15:57** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 27/12 15:57 · sessao 66f4b087d42c · CENTRAL-DE-ACAO-LISTA-F3 · leitura · origem=Code

RESUMO: achado | proximo: guardar a copia e encerrar a volta | onde: app/chamados/tests/e4b_c12_ast.py:21  
DECISAO: encerrar | mesma classe: sim | lei: ENTRADA-DE-OBRA item (5), CLAUDE.md:278-281

## 1. Mesma classe

**Sim.**

- x_3, bloqueio 2: «O produtor classifica o conjunto como ato 11.» (app/chamados/services/validacao.py:165-180)
- x_4, bloqueio 1: «Ambas sobrevivem ao filtro novo e RESPOSTA determina o aviso 11.» (app/chamados/models.py:3913-3929,5381-5385)

Mudou a origem das linhas de RESPOSTA. Permaneceu o defeito na escolha do número do ato. A execução da reprodução está [nao verificado].

## 2. O que efetivamente bloqueia

O número do ato identifica a ocorrência. O 11 significa responder pergunta e o 12, decidir pergunta. (app/chamados/models.py:5758-5759)

Quem o lê:

- A restrição do banco exige número entre 1 e 41. (app/chamados/models.py:5832)
- A cerca E4B exige número presente. (app/chamados/services/foto_e4b.py:324-337)
- Os testes conferem qual ato produziu o aviso. (app/chamados/tests/test_avisos_resolver_chamados.py:43)

O consumidor determina o alcance pelo escopo, pelos identificadores e pelo dia. A troca isolada de 11 por 12 conserva o alcance e o conteúdo publicado na tabela. (app/chamados/services/lista_resolver_lavrada.py:394-447,513-518)

| Achado | Bloqueia? | Fundamento |
|---|---|---|
| 11 no lugar de 12 | Sim, pela entrega literal de D-2 | A classificação pedida permanece incompleta. Sem efeito na projeção pela troca isolada. app/chamados/models.py:5381-5385 |
| Rastro com exceção bruta | Sim | Regressão criada pela volta. app/chamados/services/lista_resolver_lavrada.py:378-391 e app/core/observ.py:82 |
| Contrato e4b_c12 vermelho | Sim | Regressão do bloco 2 e portão obrigatório vermelho. app/chamados/tests/e4b_c12_ast.py:21-31 |
| R11 vermelho | Sim | Prova obrigatória impossível de satisfazer com a montagem atual. app/chamados/tests/test_avisos_resolver_chamados.py:202-211 |

O PRINCIPIO determina que regressões e entregas obrigatórias incompletas bloqueiam. A suíte verde continua obrigatória. (CLAUDE.md:166-176) [nao verificado]

**Sobre o rastro:** `_causa_tecnica` já extrai classe, SQLSTATE e local. O `exc_info=True` recupera a exceção bruta em tratamento, inclusive seu encadeamento. A cura deve conservar o registro e usar somente a causa sanitizada, dispensando o traceback bruto. (app/chamados/services/lista_resolver_lavrada.py:350-359,378-391; app/core/observ.py:73-83)

Vazamento efetivo em registros de produção [nao verificado].

## 3. Causa exata do e4b_c12

O contrato inclui o número de linha na identidade dos nove sítios nominais da cadeia de escrita. (app/chamados/tests/e4b_c12_ast.py:19-31,222-225)

O bloco dos três auxiliares `avisar_*`, iniciado em **app/chamados/models.py:30**, ocupa 25 linhas antes dos sítios. A emissão introduzida em **app/chamados/models.py:365** acrescenta mais uma linha aos sítios seguintes.

| Linha nominal | Linha atual | Deslocamento |
|---:|---:|---:|
| 231 | 256 | +25 |
| 337 | 362 | +25 |
| 502 | 528 | +26 |
| 709 | 735 | +26 |
| 881 | 907 | +26 |
| 901 | 927 | +26 |
| 1547 | 1573 | +26 |
| 1845 | 1871 | +26 |
| 1865 | 1891 | +26 |

Fonte das linhas nominais: app/chamados/tests/e4b_c12_ast.py:21-31. Linhas atuais: app/chamados/models.py, conforme a tabela.

O AST deixa de reconhecer os sítios como integrantes do corpo nominal. O verificador apresenta as violações restantes como escritores novos. (app/chamados/tests/e4b_c12_verificar.py:144-162; app/chamados/tests/test_e4b_c12_selo.py:22-32)

**Menor cura estrutural limpa no produto:**

- Deslocar os auxiliares de models.py:30-54 para depois de `ChamadoColaborador`, antes de models.py:1913.
- Compensar a linha adicional do aviso em models.py:365 retirando a linha vazia em models.py:389.

Isso restaura as nove posições, preservando os auxiliares e a emissão. São aproximadamente 51 linhas de diff, contando retiradas e inclusões. Mesmo uma recomposição apenas por retiradas exigiria 26 linhas. Curva verde após a alteração [nao verificado]. [nao verificado]

## 4. Causa exata do R11

**O teste exige uma mudança que a regra da Resolver não produz naquele cenário.** [nao verificado]

A montagem cria uma pergunta de conversa, com `conversa=True`. (app/chamados/tests/test_avisos_resolver_chamados.py:186-193,202-205; app/chamados/models.py:3486)

Dois leitores excluem expressamente conversas:

- A seleção da última resposta, em app/chamados/services/resolver.py:204-235.
- A seleção da pergunta exibida, em app/chamados/juizes.py:2702-2715.

O vermelho fornecido chega ao `assertNotEqual` da linha 53. Portanto, já passaram as cobranças de emissão do aviso, dono, confirmação e igualdade com a fonte viva. (app/chamados/tests/test_avisos_resolver_chamados.py:42-53)

Em relação a `428a8af3`, o contexto do patch x_6 demonstra que `mudou=True` já existia antes da volta. A comparação integral com aquele commit está [nao verificado], pois a cópia não contém o repositório Git.

**Correção que mantém a cobrança:**

- Na conversa, conservar a resposta e a correção pela porta real, exigir o ato 11, sua confirmação e igualdade com a fonte viva. (app/chamados/tests/test_avisos_resolver_chamados.py:42-53,202-211)
- Cobrar `mudou=True` na resposta e correção de pergunta de fato, com instantes distintos, verificando a referência e a data da resposta na tabela. Já existe uma montagem próxima em app/chamados/tests/test_avisos_resolver_chamados.py:213-223.

Assim permanece a exigência de que retirar o aviso derrube a prova. (app/docs/CORTES.md:2479)

## 5. Decisão pela lei viva

**IMPACTO.** A obra autorizada alcança 556 colaboradores, zero minutos e nenhuma competência. A ENTRADA-DE-OBRA item (2) registra esse impacto e não barra esta fatia de produto. (app/docs/CORTES.md:2474,2483)

Nesta cópia, nenhum colaborador está afetado em produção, conforme a premissa fornecida. Incidência potencial dos defeitos [nao verificado].

O Ronald concedeu uma volta adicional para cada bloco, conforme x_1, item 4. O pedido x_5 limita expressamente esta construção a uma passada e proíbe outra volta.

- Produto: 46 de 70. Restam 24 linhas.
- Testes: 170 de 190. Restam 20 linhas. [nao verificado]

Contagens fornecidas pelos anexos x_5 e x_6. Conferência independente [nao verificado].

**Um novo despacho seria uma nova volta.** A anterior já foi entregue e recebeu a segunda leitura. O saldo de linhas não repõe o número de voltas autorizado.

Além disso, a recomposição das posições do e4b_c12 já excede, sozinha, as 24 linhas restantes. (app/chamados/models.py:30-54,365)

A PARADA 3 permite reduzir ao que cabe ou encerrar. MENOS-E-MAIS veda introduzir complexidade para contornar o problema. (CLAUDE.md:179-183,231-235,278-281)

**Saída pelo item (3):**

- Guardar a cópia e registrar os quatro achados.
- Manter a Resolver pela leitura viva existente. (app/chamados/services/resolver.py:170-176)
- Registrar as pendências em aviso técnico simples. (CLAUDE.md:270-272)
- Manter vedado o pouso e a passagem ao bloco seguinte enquanto faltar a entrega obrigatória. (CLAUDE.md:166-176) [nao verificado]

Há ainda o vermelho R4 informado na pista, distinto dos quatro examinados. Sua causa exata permanece [nao verificado]. (app/chamados/tests/test_avisos_resolver_chamados.py:117-125)

## 6. Pedido do construtor

Encerrado pelo teto. Nenhum novo despacho de construção. (CLAUDE.md:278-281)

## 27/12 15:57 · sessao af8c6f8bab51 · ESCOPO-POR-BASE · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED-CERTO e conferir os ciclos restantes | onde: app/escala/services/cadastro_tipo.py:396

Construção entregue nos cinco arquivos autorizados, dentro dos dois tetos. Certificação [nao verificado].

## Decisões

- **V-1.** Conferência única da geradora da célula, antes da prévia e após as travas na confirmação. Célula sem geradora permanece admitida. `app/escala/escopo.py:35`, `app/escala/views_plano_folgas.py:166,237`. Teste: R-1.
- **V-2.** As quatro portas conferem o alcance antes de adquirir as travas e reconferem depois. `app/escala/views.py:496,683,766`, `app/escala/views_wizard.py:133`. Teste: R-2.
- **V-3.** Aplicado `no_key=True` às travas desta fatia sobre tipos e calendários. `app/escala/views.py:497,684,768,769`, `app/escala/views_wizard.py:137,146`. Teste: R-3.
- **V-4.** Células, folgas de todas as datas, feriados e blocos dos ciclos alimentados em lote. Sobram zero consultas de feriado por dia e até uma consulta de defeito por vínculo 6x1 sem folga semanal definida. `app/escala/views_plano_folgas.py:88-112,125`, `app/escala/models.py:1508-1517`. Testes: R-4 e R-5.
- **V-5.** Os perfis amplos conservam os ramos de autorização existentes. Igualdade em execução pendente. `app/escala/escopo.py:13-20`, `app/escala/tests/test_escopo_do_supervisor.py:376`.

## Ordem das travas

- A edição do calendário toma calendário → postos → empresa → pessoas → vínculos. A troca individual toma empresa → pessoa → vínculo → FK do calendário. A compatibilidade de `no_key=True` com a trava da FK elimina a incompatibilidade que originou B5 nessa ordem. `app/escala/views.py:684-690`, `app/escala/escopo.py:40-56`, `app/colaboradores/services/vinculo.py:507-526`.
- **Sobra ciclo possível em `salvar_tipo`.** A trava integral do tipo antecede a regeneração, que pode esperar a empresa. `executar_vinculo` pode deter a empresa durante a regeneração e esperar a FK do tipo no commit. `app/escala/services/cadastro_tipo.py:396,438,461`, `app/colaboradores/services/vinculo.py:324,365-373`, `app/ponto/portas/celula.py:293-301`.
- Há também inversão possível entre vínculo e empresa no executor: o vínculo pode ser atualizado antes de a regeneração solicitar a trava de entrega. `app/colaboradores/services/vinculo.py:319,365,739`, `app/escala/escopo.py:51-56`.

Reprodução desses ciclos residuais [nao verificado].

## RED preparado

| RED | Teste | Motivo previsto da queda na BASE | [nao verificado]
|---|---|---|
| R-1 | `app/escala/tests/test_escopo_do_supervisor.py:243` | A prévia pode ler a célula gerada pelo vínculo oculto e responder 200. |
| R-2 | `app/escala/tests/test_escopo_do_supervisor.py:557` | A recusa depende da liberação da linha travada. |
| R-3 | `app/escala/tests/test_escopo_do_supervisor.py:574` | A trava integral do calendário conflita com a FK da troca concorrente. |
| R-4 | `app/escala/tests/test_escopo_do_supervisor.py:395` | As consultas de células e folgas crescem com as cinco pessoas adicionais. |
| R-5 | `app/escala/tests/test_escopo_do_supervisor.py:436` | A BASE responde mediante consultas individuais. A asserção de alimentação falha. O mutante de janela mensal altera a paridade junto à fronteira do mês. |

Execução dos REDs e confirmação dos motivos [nao verificado].

## Mutantes a plantar

**M-1 — apagar a conferência da célula.** R-1, `app/escala/escopo.py:35-37`.

Antes:

```python
def celulas_fora_do_escopo(user, ec, datas):
    return CelulaDia.objects.filter(colaborador_id=ec.colaborador_id, data__in=datas,
        escala_geradora__isnull=False).exclude(escala_geradora__in=vinculos_visiveis(user, EscalaColaborador.objects.all())).exists()
```

Depois:

```python
def celulas_fora_do_escopo(user, ec, datas):
    return False
```

**M-2 — conferir somente na prévia.** R-1, `app/escala/views_plano_folgas.py:166,237`.

Antes:

```python
if recortado_por_posto(request.user) and celulas_fora_do_escopo(request.user, ec, [d]):
```

Depois:

```python
if not recebido and recortado_por_posto(request.user) and celulas_fora_do_escopo(request.user, ec, [d]):
```

Antes:

```python
if limitado and any(celulas_fora_do_escopo(request.user, vinculos[ec_id], datas) for ec_id, datas in por_ec.items()):
```

Depois:

```python
if not recebido and limitado and any(celulas_fora_do_escopo(request.user, vinculos[ec_id], datas) for ec_id, datas in por_ec.items()):
```

**M-3 — travar antes de conferir.** R-2, `app/escala/views.py:496-497`.

Antes:

```python
get_object_or_404(catalogo_visivel(request.user, tipos, 'tipo_escala_id', exclusivo=True), pk=tid)
tipos = tipos.select_for_update(no_key=True)
```

Depois:

```python
tipos = tipos.select_for_update(no_key=True)
```

A conferência posterior permanece. Aplicar a mesma retirada das conferências antecipadas nas demais portas de V-2.

**M-4 — restaurar trava integral do calendário.** R-3, `app/escala/views.py:684`.

Antes:

```python
cals = cals.select_for_update(no_key=True)
```

Depois:

```python
cals = cals.select_for_update()
```

**M-5 — retirar alimentação de células.** R-4, `app/escala/views_plano_folgas.py:112`.

Antes:

```python
prev = ec.eh_dia_trabalho(d, celulas=celulas, folgas=folgas, feriados=datas_feriado) if te else None
```

Depois:

```python
prev = ec.eh_dia_trabalho(d, folgas=folgas, feriados=datas_feriado) if te else None
```

**M-6 — retirar alimentação de folgas.** R-4, na mesma linha de M-5.

Depois:

```python
prev = ec.eh_dia_trabalho(d, celulas=celulas, feriados=datas_feriado) if te else None
```

**M-7 — carregar somente folgas do mês.** R-5, `app/escala/views_plano_folgas.py:91`.

Antes:

```python
folgas = folgas_do_periodo([e.pk for e in ecs], datetime.date.min, datetime.date.max)
```

Depois:

```python
folgas = folgas_do_periodo([e.pk for e in ecs], dias[0], dias[-1])
```

Mutantes executados [nao verificado].

## Apetite

| Categoria | Entram | Saem | Total | Teto |
|---|---:|---:|---:|---:|
| Produção | 34 | 11 | **45** | 45 |
| Testes | 157 | 4 | **161** | 170 | [nao verificado]

Conferência estática por AST e `git diff --check` concluída nos cinco arquivos. Suíte, navegador, REDs, mutantes, consultas medidas e igualdade de produção [nao verificado]. [nao verificado]

LEI-AKITA: juizes novos=0 | padrao=Single Source of Truth | `app/escala/escopo.py:13,23,35`

## 27/12 15:51 · sessao d088e0c80455 · CENTRAL-DE-ACAO-LISTA-F2 · construtor · origem=Code

RESUMO: achado | proximo: sessão executar suíte com quatro processos e mutantes | onde: app/chamados/services/lista_resolver_lavrada.py:28

**Decisões aplicadas** [nao verificado]

- D-1. Lista literal com os 25 campos do modelo, na mesma ordem, compartilhada pela comparação e pela gravação. Novo teste de cobertura. (app/chamados/services/lista_resolver_lavrada.py:28,151,189; app/chamados/tests/test_lista_resolver_lavrada.py:92)
- D-2. Cabeçalho de bolha acrescentado à docstring existente. (app/chamados/services/lista_resolver_lavrada.py:6)
- D-3. CLASSIFICAR registra o dia civil local de `agora`, usado na consulta de HE pendente. (app/core/tests/test_medida_turno_do_par.py:345; app/chamados/services/lista_resolver_lavrada.py:85)
- D-4. Auxiliar único com `os.fork`, prazo monotônico, `SIGKILL` e cobrança do código de saída. Preservadas as provas de fotografia, trava e cache. (app/chamados/tests/test_reconstruir_lista_resolver.py:221,278,285,319)
- D-5. As três ocorrências acusadas usam operações de dicionário equivalentes, preservando `aberto`. (app/folha/views_gestao.py:53,74,75)

**Mutantes a plantar pela sessão**

1. Retirar um campo da lista (app/chamados/services/lista_resolver_lavrada.py:33).

   Antes:
   ```python
       'frase_ausencia_id', 'versao_lista', 'lista_lavrada_em',
   ```

   Depois:
   ```python
       'versao_lista', 'lista_lavrada_em',
   ```

   Teste: `test_campos_gravados_cobrem_modelo` (app/chamados/tests/test_lista_resolver_lavrada.py:92).

2. Filho sair com zero mesmo após erro (app/chamados/tests/test_reconstruir_lista_resolver.py:230).

   Antes:
   ```python
                os._exit(codigo)
   ```

   Depois:
   ```python
                os._exit(0)
   ```

   Teste: `test_processo_filho_com_erro_e_vermelho` (app/chamados/tests/test_reconstruir_lista_resolver.py:245).

3. Endereço perder o parâmetro `aberto` (app/folha/views_gestao.py:53).

   Antes:
   ```python
        estado.update(aberto=aberto)
   ```

   Depois:
   ```python
        estado.update()
   ```

   Teste: `test_R8_filtros_cumulativos_e_limpar` (app/folha/tests/test_gestao_folha.py:593,635).

**Contagem do diff**

| Arquivo | Entram | Saem |
|---|---:|---:|
| lista_resolver_lavrada.py:28 | 14 | 6 |
| views_gestao.py:53 | 3 | 3 |
| **Produto** | **17** | **9** |
| test_lista_resolver_lavrada.py:92 | 5 | 0 |
| test_reconstruir_lista_resolver.py:221 | 35 | 19 |
| test_medida_turno_do_par.py:345 | 1 | 0 |
| **Teste** | **41** | **19** | [nao verificado]

Produto: **26/45**. Teste: **60/60**. [nao verificado]

Os cinco arquivos passaram pela análise estática de sintaxe. A ordem dos 25 campos foi conferida contra a declaração do modelo (app/chamados/models.py:5625). Suíte paralela, motivo dos REDs, execução dos mutantes e equivalência em execução [não verificado].

LEI-AKITA: origem=app/chamados/services/lista_resolver_lavrada.py:28 e app/folha/views_gestao.py:53, testemunha=app/chamados/models.py:5625, RED=x_1 e mutantes descritos [não verificado], quem-mais-le=app/chamados/services/lista_resolver_lavrada.py:151,189 e app/templates/folha/_gestao_lista.html:17, juizes novos=0, padrao=Single Source of Truth.

## 27/12 15:50 · sessao 693a7b3f98e9 · CENTRAL-DE-ACAO-LISTA-F3 · verificador · origem=Code

RESUMO: bloqueia 2 | fila 4 | commit 609c3a2b9800cf54bf04f453a7bb2ee7fca35b4f | proximo: devolver D-2 e D-4 | onde: app/chamados/models.py:5383

## BLOQUEIOS

1. **D-2 — O carimbo de validação ainda pode emitir ato 11. Mesma classe do bloqueio 2 anterior.**
   - Reprodução pela porta `resolver_perguntas_por_chamado_resolvido`, com pergunta legada contendo texto sem instante. Já existe essa montagem em `app/chamados/tests/test_materializar_carimba_respondida.py:62-79`.
   - A porta pede `resposta='validar'`, mas produz RESPOSTA e VALIDACAO com `MOTIVO_DO_CARIMBO`. Ambas sobrevivem ao filtro novo e RESPOSTA determina o aviso 11. `app/chamados/services/disputa_emissao.py:2358-2359`, `app/chamados/models.py:3913-3929,5381-5385`.
   - RED necessário: ampliar o teste existente para exigir aviso 12 e ausência do 11. Falharia na BASE e nesta volta pela mesma classificação. Execução [nao verificado]. [nao verificado]

2. **D-4 — A correção expõe o conteúdo bruto da exceção. Regressão da volta, distinta dos três bloqueios anteriores.**
   - `_causa_tecnica` elimina deliberadamente mensagens do driver que podem conter a linha inteira. O novo posicionamento do registro entrega a exceção original ao `exc_info=True`, contornando essa filtragem. `app/chamados/services/lista_resolver_lavrada.py:350-391`, `app/core/observ.py:73-82`.
   - Reprodução pelo escritor de produção `emitir_aviso_resolver`, passando colaborador, dia e `tipo_ato=42`. A restrição rejeita o INSERT e o traceback pode expor os campos da linha rejeitada nos registros persistentes. `app/chamados/models.py:5789-5835`, `app/config/settings/saas.py:128-151,183`.
   - RED necessário: ampliar R-8 para cobrar SQLSTATE, origem correta, ausência dos valores pessoais e da exceção exterior no texto formatado. O teste atual verifica apenas a exceção principal e a causa técnica. `app/chamados/tests/test_avisos_resolver.py:95-112`. Execução [nao verificado].

## FILA

- **B2** — A fotografia consolidada pode atribuir ao lote alterações de avisos antigos feitas pelo consumidor concorrente. O resultado alimenta o relato, sem nova aplicação da cerca. `app/chamados/management/commands/backfill_fio_morto_e4b.py:578-580`, `app/chamados/services/lista_resolver_lavrada.py:455-469,514-518`.
- **B2** — Cobrir captura com conflito, savepoint desfeito, aviso de falha e dois colaboradores no comando real. `app/chamados/tests/test_avisos_resolver_chamados.py:337-407`.
- **B2** — Ampliar os testes de devolução com acervo, validação de duas perguntas antigas e rollback da retratação. `app/chamados/tests/test_avisos_resolver_chamados.py:225-307`.
- **B2** — Agregação de INSERTs e redução das emissões redundantes continuam pendentes. `app/chamados/models.py:40-47`, `app/chamados/services/fio.py:2011-2012`.

## RESPOSTAS 1 A 9

1. **Curas de classe:** D-1 resolve a concorrência entre conexões. D-2 conserva o defeito acima. D-3 cobre as identidades retratadas e a canônica. D-4 corrige a origem do traceback, com a regressão descrita. `app/chamados/services/foto_e4b.py:340-343`, `app/chamados/models.py:5381-5385`, `app/chamados/services/fio.py:2008-2013`, `app/chamados/services/lista_resolver_lavrada.py:378-391`.
2. **D-1:** cada dia instala captura própria. Aviso próprio de terceiro recebe alcance vazio e recusa. Aviso concorrente de outra conexão fica fora da captura. Savepoint desfeito deixa chave na memória, mas sua linha desaparece da consulta. Conflito com zero linhas não acrescenta chave. Aviso de falha inserido é capturado. `app/chamados/services/foto_e4b.py:135-138,183-199,324-343`, `app/chamados/services/lista_resolver_lavrada.py:373-387`.
   - Callbacks permitidos executam antes da segunda fotografia, sob captura. Os recusados desfazem o dia. Cada pessoa/dia recebe nova captura; as fotografias inicial e final consultam por pessoa, fora dela. `app/chamados/services/foto_e4b.py:74-104`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:478-580`.
3. **ContextVar:** conserva a referência da conexão, mas exige wrapper ainda instalado. No comando sequencial, a captura anterior não é reutilizada. Efeito entre requisições ou inquilinos com capturas simultâneas [nao verificado]. `app/chamados/services/foto_e4b.py:10-17,114-116`.
4. **Rowcount:** a leitura ocorre imediatamente após `bulk_create`, antes da saída do atomic. Nenhum comando intermediário explícito na porta. Comportamento interno do ORM/driver [nao verificado]. `app/chamados/services/lista_resolver_lavrada.py:373-387`.
5. **D-2:** resposta de acervo + validação resulta em 12; resposta nova em 11; recusa e devolução em 12. Duas perguntas com validação geram um aviso por pessoa. Ressalva do carimbo misto no bloqueio 1. `app/chamados/models.py:40-47,5381-5385`, `app/chamados/services/validacao.py:177,311,389,1087`.
6. **D-3:** o 13 entra no mesmo atomic, deduplicado por PK, com destino e dia de cada identidade. A retratação não troca esses campos; a costura separada registra antes/depois. O save comum continua emitindo também o 12, conforme D-3. Há redundância de atualização. `app/chamados/services/fio.py:1253-1263,2005-2034`, `app/chamados/models.py:50-52,4015-4019`, `app/chamados/signals.py:302-306`.
7. **D-4:** o formato e os argumentos da mensagem técnica permanecem. O traceback completo muda e pode conter dados pessoais, conforme bloqueio 2. `app/core/observ.py:73-82`, `app/chamados/services/lista_resolver_lavrada.py:350-391`.
8. **Custo:** D-1, D-2 e D-4 sem SQL adicional explícito na porta. D-3 acrescenta INSERT e par de savepoints por identidade. Os selos de fechamento e batida têm tetos fixos; queda efetiva [nao verificado]. `app/chamados/services/lista_resolver_lavrada.py:373-377`, `app/ponto/tests/test_selo_chokepoint_escrita.py:124,218,254,349`.
9. **Testes:** R-1 usa duas conexões e portas reais; R-3/4/5/6/7 atravessam as portas pedidas e cobram mudança da projeção. R-8 cobra a origem do erro, mas deixa escapar o conteúdo bruto do registro. `app/chamados/tests/test_avisos_resolver_chamados.py:170-307,366-407`, `app/chamados/tests/test_avisos_resolver.py:95-112`.
   - A adaptação em memória preserva as recusas por terceiro e alcance inválido, com chaves injetadas artificialmente. R-16 mantém ambas as cobranças e passa a instalar a captura usada pelo comando. `app/chamados/tests/test_e4b_c4v7_memoria.py:494-522`, `app/chamados/tests/test_avisos_resolver_chamados.py:337-363`.

## NAO VERIFICADO

HEAD via Git indisponível nesta cópia, os 23 defeitos plantados, execução dos REDs, selos, concorrência efetiva, registros de produção e prevalência do legado [nao verificado].

## 27/12 15:49 · sessao dd0c7efc8af6 · GESTAO-DE-CAMPO-PAGINA-UNICA-F2 · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 2 | commit 2c48852539afd08fdae083c8a0fa13ae06184391 | proximo: certificar RED e mutantes na pista | onde: app/core/tests/test_smoke_supervisao_campo.py:1273

## BLOQUEIOS

Nenhum identificado na leitura estática, aplicado o corte autorizado da última volta e o princípio de `CLAUDE.md:166-174`. [nao verificado]

## FILA

1. Após recusa e falha da leitura da gaveta, voltar pelo posto recupera os controles, mas pode conservar o aviso de falha e omitir os nomes dos postos mudados. `_supervisores_script.html:221,574,597-598`.
2. Dar dois postos → fechar → provocar releitura isolada que falha. O Desfazer válido desaparece e seu texto é substituído, mesmo sem mudança de dono. É o saldo já apontado na volta 2. `_supervisores_script.html:140-148,785-790`.

## RESPOSTAS

**1. B3 a B6**

- **B3 — curado na classe da concorrência entre as duas releituras.** A segunda emissão saiu. A gravação própria permanece travada até terminar sua leitura vigente. `_supervisores_script.html:224-227,613-619,762`.
- **B4 — curado para toda releitura boa da página.** A conferência alcança todos os postos do ato, independentemente da origem. Ressalva da fila 2. `_supervisores_script.html:197-199,265,379-382`.
- **B5 — curado na classe do fechamento durante a gravação.** A devolução depende da identidade da abertura e ocorre depois de retirar `inert`. `_supervisores_script.html:225-227,340-345`.
- **B6 — curado para a releitura vigente bem-sucedida.** Os nomes chegam aos dois avisos. O 404 também os recupera quando a página foi relida com sucesso. Ressalva da fila 1. `_supervisores_script.html:206-214,229-233,637`.

**2. D-1.** Escape incrementa a abertura. Ao terminar o POST, o foco retorna ao controle de origem ou ao quadro. A mesma identidade autoriza a publicação final do texto da página, inclusive quando nenhuma releitura da gaveta foi emitida. `_drawer_generico.html:88-101`; `_supervisores_script.html:225-229,340-345`.

**3. D-2.** Página e gaveta chamam `venceuAto`. Dar registra o destinatário esperado, Tirar registra dono vazio, e Excluir suprime o ato. Basta um dos dois postos divergir para esconder o botão, preservando o texto em leitura boa. Posto alheio ao ato não interfere. A falha isolada permanece na fila 2. `_supervisores_script.html:178,197-204,265,378-384,580-585`.

**4. D-3.** Permanece o caso raro autorizado. Transferir um posto, fechar enquanto o POST demora e abrir o supervisor antes da gravação efetiva pode deixar a fotografia antiga com ações habilitadas. A página se atualiza e a gaveta aguarda gravação própria ou retorno pelo posto. `_gaveta_posto_script.html:167-189,267-271`; `_supervisores_script.html:613-619,668-674,758-791`.

- O servidor recusa dono divergente, posto inativo, Desfazer vencido ou exclusão com posto novo omitido. A transação é integral. `app/colaboradores/services/estrutura.py:210-258`; `app/core/views_supervisao_campo.py:224-262`.
- A série, a identidade da abertura, o nome do supervisor e os ouvintes restantes continuam utilizados. `_supervisores_script.html:541-542,595,616-619,672,745,770-791`.

**5. Testes.** A leitura do diff não mostrou retirada de cobrança independente da releitura eliminada. As provas de identidade, foco, trava, marcas, retorno e confirmação vencida continuam presentes. `app/core/tests/test_smoke_supervisao_campo.py:1175-1216,1293-1431,1787-1860`.

- R1 cobra o foco correto após Escape. `test_smoke_supervisao_campo.py:1273-1291`.
- R2 cobra botão escondido e texto preservado após transferência. `test_smoke_supervisao_campo.py:274-279,318-320,1783`.
- R3 cobra a preservação e execução do Desfazer válido. `test_smoke_supervisao_campo.py:151-156,595-602`.
- R4 cobra ausência do pedido excedente e operabilidade. Sua preparação já grava o novo dono antes de produzir a fotografia da gaveta, deixando o caso do dono velho sem prova de navegador. `test_smoke_supervisao_campo.py:533-539,1797-1805,1826-1828`.
- R5 cobra exatamente uma ocorrência do nome em cada aviso. O mutante específico mira essa cobrança. A BASE também pode cair pelo pedido excedente. `test_smoke_supervisao_campo.py:1306-1318,1368-1372`.

**6. Escopo e teto.** Pelo diff fornecido em x_6, as alterações correspondem a D-1 a D-3 e atingem somente os dois arquivos autorizados.

- Produção: **15 inclusões, 13 retiradas**, total 28/30. `_supervisores_script.html:10,197-229,265,379-382,580-585,762`.
- Testes: **73 inclusões, 36 retiradas**, total 109/110. `test_smoke_supervisao_campo.py:151-1860`. [nao verificado]

## NAO VERIFICADO

HEAD independente, diff contra a BASE no Git, execução dos RED, mutantes, navegador, suíte, pista e produção. [nao verificado] [nao verificado]

## 27/12 15:44 · sessao 1b26a0f7ee71 · GESTAO-DE-CAMPO-PAGINA-UNICA-F2 · construtor · origem=Code

RESUMO: achado | proximo: Code conferir RED-CERTO, mutantes e suíte | onde: app/templates/core/partials/_supervisores_script.html:227

## Decisões construídas

- **D-1.** Foco restaurado pela identidade da abertura. A publicação do texto também usa essa identidade quando a gaveta fecha antes da resposta. Teste R-1. `app/templates/core/partials/_supervisores_script.html:227-229`
- **D-2.** Página e gaveta compartilham `venceuAto`, que compara os postos e donos esperados com a fotografia recebida. Testes R-2 e R-3. `app/templates/core/partials/_supervisores_script.html:265,379,582`
- **D-3.** Retirada a segunda releitura automática do supervisor. A página segue relendo. Testes R-4 e R-5. `app/templates/core/partials/_supervisores_script.html:758-791`
- **D-4.** O diff está restrito aos dois arquivos autorizados. O aviso e seu texto permanecem. `app/templates/core/partials/_supervisores_script.html:265`

## RED e mutantes a plantar

**R-1 — Foco após Escape.** Na BASE, o fechamento antes da resposta impede a emissão da releitura exigida pela condição antiga. A prova exige o foco no controle de origem ou no quadro. `app/core/tests/test_smoke_supervisao_campo.py:1273-1290`

Antes de plantar:

```javascript
if (contexto && !drawerVisivel() && numeroAberturaDrawer === abertura + 1) devolverFoco(contexto.origem);
```

Depois:

```javascript
if (contexto && !drawerVisivel() && mandaGaveta(abertura + 1, pedido)) devolverFoco(contexto.origem);
```

**R-2 — Desfazer vencido.** Na BASE, a transferência pela gaveta do posto deixa disponível o Desfazer da página. A prova exige botão escondido e texto preservado. `app/core/tests/test_smoke_supervisao_campo.py:320,1755-1783`

Plantar removendo estas duas linhas, restando exclusivamente a conferência da gaveta. `app/templates/core/partials/_supervisores_script.html:199,265`

```javascript
if (paginaRelida && venceuAto(vistosAtoPagina, raiz)) aviso.querySelector('[data-desfazer]').hidden = true;
if (venceuAto(vistosAtoPagina, nova)) aviso.querySelector('[data-desfazer]').hidden = true;
```

**R-3 — Desfazer válido.** O posto Cais muda de dono fora do ato que deu Norte e Sul. A prova exige o botão disponível e o Desfazer executado. É uma proteção contra a invalidação indiscriminada e deve passar também na BASE. `app/core/tests/test_smoke_supervisao_campo.py:151-156,595-602`

Antes de plantar:

```javascript
if (venceuAto(vistosAtoPagina, nova)) aviso.querySelector('[data-desfazer]').hidden = true;
```

Depois:

```javascript
aviso.querySelector('[data-desfazer]').hidden = true;
```

**R-4 — Gravação solta do posto.** Na BASE, o término da gravação emite uma segunda leitura. A prova exige exatamente um pedido novo para a página e confirma que Excluir responde ao clique. `app/core/tests/test_smoke_supervisao_campo.py:1787-1805`

Antes de plantar:

```javascript
if (gavetaSupervisor() && emCena(supervisorAberto)) return;
if (historico) {
```

Depois:

```javascript
if (gavetaSupervisor() && emCena(supervisorAberto)) {
  const contexto = supervisorAberto, abertura = numeroAberturaDrawer, pedido = serieGaveta + 1;
  relerSupervisor(contexto).catch(falha => {
    if (!mandaGaveta(abertura, pedido)) return;
    if (falha.status === 404) { contexto.origem.controle = null; gavetaSupervisor().remove(); raiz.inert = false; fecharDrawer(); }
    else avisoAtualizacao(gavetaSupervisor(), 'A gaveta não atualizou: ' + causa(falha) + '. Recarregue a página (F5).');
  });
} else if (historico) {
```

**R-5 — Nome do posto nos dois avisos.** Na BASE, a releitura concorrente pode retirar a autoridade da primeira leitura. Na prova atual, a BASE também pode cair pelo pedido excedente. O mutante específico abaixo mantém o nome na gaveta e impede sua publicação na página. A prova exige exatamente uma ocorrência em cada aviso. `app/core/tests/test_smoke_supervisao_campo.py:1293-1318`

Antes de plantar:

```javascript
if (mandaGaveta(abertura, pedido) || !drawerVisivel() && numeroAberturaDrawer === abertura + 1) aviso.querySelector('[data-texto]').textContent = texto;
```

Depois:

```javascript
if (mandaGaveta(abertura, pedido) && !erro || !drawerVisivel() && numeroAberturaDrawer === abertura + 1) aviso.querySelector('[data-texto]').textContent = texto;
```

## Cobranças anteriores adaptadas

| Teste | Antes → Depois | [nao verificado]
|---|---|
| `test_releitura_e_dia_atrasados_nao_substituem_outra_abertura` | Releitura automática atrasada → releitura após Dar e Tirar, preservando as verificações de identidade e foco. `app/core/tests/test_smoke_supervisao_campo.py:1175` |
| `test_recusa_com_gaveta_extinta_ou_sem_releitura_impede_outro_dar` | G2 automática e recuperação automática → releitura da página e recuperação pela volta do posto. Mantém a prova de trava e marcas. `app/core/tests/test_smoke_supervisao_campo.py:1293` |
| `test_desfazer_respeita_todos_os_donos_na_volta_e_na_releitura_automatica` | Atualização automática da gaveta → atualização da página e retorno pelo posto, incluindo a confirmação vencida. `app/core/tests/test_smoke_supervisao_campo.py:1386` |
| `test_tirar_gente_e_voltar_rele_a_equipe_e_o_turno_do_supervisor` | Segunda leitura atrasada → ausência de segunda leitura, operabilidade e atualização no retorno. `app/core/tests/test_smoke_supervisao_campo.py:1787` |
| `test_foco_volta_ao_nome_clicado_em_postos_e_nao_ao_novo_dono` | Releitura da página e gaveta → releitura da página, preservando a cobrança do foco. `app/core/tests/test_smoke_supervisao_campo.py:1836` |

## Diff medido contra BASE

| Arquivo | Inclusões | Retiradas | Total | Teto |
|---|---:|---:|---:|---:|
| `app/templates/core/partials/_supervisores_script.html` | 15 | 13 | 28 | 30 |
| `app/core/tests/test_smoke_supervisao_campo.py` | 73 | 36 | 109 | 110 |

HEAD conferido. `git diff --check` e análise sintática Python concluídos.

**[nao verificado]** Execução dos RED, mutantes, suíte, sintaxe JavaScript, navegador e produção. Os motivos dos RED acima são conclusões de leitura estática, pendentes da certificação pelo Code. [nao verificado]

LEI-AKITA: origem=app/templates/core/partials/_supervisores_script.html:379, testemunha=app/colaboradores/services/estrutura.py:248-262, RED=app/core/tests/test_smoke_supervisao_campo.py:1273, quem-mais-le=página e gaveta (app/templates/core/partials/_supervisores_script.html:265,582), juizes novos=0, padrao=Single Source of Truth.

## 27/12 15:42 · sessao 1862e3b93d7a · CENTRAL-DE-ACAO-LISTA-F3 · construtor · origem=Code

RESUMO: verde | proximo: Code executar REDs e mutantes, opus conferir | onde: app/chamados/services/foto_e4b.py:340

### Decisões

- **D-1.** A porta única registra na captura da conexão as chaves dos avisos efetivamente inseridos, inclusive o sinal de falha. Aproveita o `execute_wrapper` existente, sem SQL adicional. R-1 e R-2. `app/chamados/services/foto_e4b.py:13,136,340`, `app/chamados/services/lista_resolver_lavrada.py:371-387`.
- **D-2.** Linhas de acervo ficam fora da classificação quando existe ato pedido. Mantido o comportamento do lote exclusivamente de acervo. R-3, R-4 e R-5. `app/chamados/models.py:5381-5385`.
- **D-3.** Retratação emite aviso 13 para as perguntas retratadas e a canônica, por identidade, dentro do atomic existente. R-6. `app/chamados/services/fio.py:2005-2013`.
- **D-4.** Os dois registros de falha recebem o traceback da exceção correspondente. R-8. `app/chamados/services/lista_resolver_lavrada.py:378-391`.
- **D-5.** Importação de módulo no escopo global. Preservadas as três funções `avisar_*` em `models.py`. R-6. `app/chamados/services/fio.py:232`, `app/chamados/models.py:30-55`.

### REDs e guardas

As razões abaixo decorrem da leitura estática da BASE. Execução [nao verificado].

| RED | Resultado esperado na BASE | Teste | [nao verificado]
|---|---|---|
| R-1 | Recusa pelo aviso concorrente de terceiro. | `test_avisos_resolver_chamados.py:366` |
| R-2 | A recusa existente deve passar. | `test_avisos_resolver_chamados.py:337` |
| R-3 | RESPOSTA de acervo classifica indevidamente a validação como 11. | `test_avisos_resolver_chamados.py:245` |
| R-4 | Mesmo defeito pela entrada pública do lote. | `test_avisos_resolver_chamados.py:251` |
| R-5 | Guarda do ato 11 com acervo, deve passar. | `test_avisos_resolver_chamados.py:213` |
| R-6 | Ausência do aviso 13 das retratações. | `test_avisos_resolver_chamados.py:295` |
| R-7 | Guarda do aviso 9. Deve passar pela cobertura existente em `app/chamados/signals.py:139`. | `test_avisos_resolver_chamados.py:170` |
| R-8 | Traceback associado à exceção exterior. | `test_avisos_resolver.py:95` |

### Mutantes a plantar

**M-1 — fotografia integral dos avisos.** R-1. `app/chamados/services/foto_e4b.py:341`.

```python
# Antes
    avisos = (AvisoResolver.objects.filter(chave_evento__in=captura.avisos_resolver) if captura is not None
              else AvisoResolver.objects.filter(colaborador_id=colab.pk))
# Depois
    avisos = AvisoResolver.objects.filter()
```

**M-2 — perda da recusa de terceiro.** R-2. `app/chamados/services/foto_e4b.py:341`.

```python
# Antes
    avisos = (AvisoResolver.objects.filter(chave_evento__in=captura.avisos_resolver) if captura is not None
              else AvisoResolver.objects.filter(colaborador_id=colab.pk))
# Depois
    avisos = AvisoResolver.objects.filter(colaborador_id=colab.pk)
```

**M-3 — classificação anterior.** R-3 e R-4. `app/chamados/models.py:5381`.

```python
# Antes
                atos = ({d.ato for d in criadas if d.ato_motivo != cls.MOTIVO_PROJECAO_SEM_LINHA}
                        or {d.ato for d in criadas})
# Depois
                atos = {d.ato for d in criadas}
```

**M-4 — resposta também vira 12.** R-5. `app/chamados/models.py:5383`.

```python
# Antes
                tipo_aviso = 12 if cls.RESPOSTA not in atos and atos & {cls.VALIDACAO, cls.RECUSA, cls.DEVOLUCAO} else 11
# Depois
                tipo_aviso = 12
```

**M-5 — aviso exclusivo da canônica.** R-6. `app/chamados/services/fio.py:2011`.

```python
# Antes
            for p in {p.pk: p for p in feitas + [canonica]}.values():
# Depois
            for p in [canonica]:
```

**M-6 — registro fora do tratamento correto.** R-8, plantar cada retirada de indentação separadamente. `app/chamados/services/lista_resolver_lavrada.py:380,391`.

```python
# Antes
        registrar_engolido(__name__, 'emitir_aviso', causa, evento=chave_evento)
# Depois
    registrar_engolido(__name__, 'emitir_aviso', causa, evento=chave_evento)
```

```python
# Antes
        registrar_engolido(__name__, 'sinal_aviso', causa, evento=chave_evento)
# Depois
    registrar_engolido(__name__, 'sinal_aviso', causa, evento=chave_evento)
```

### Consultas

- D-1 dispõe de zero SQL novo para a captura. A primeira fotografia com conjunto vazio pode economizar um SELECT. A segunda consulta por UUID. `app/chamados/services/foto_e4b.py:340-343`.
- D-2 e D-4, zero consultas adicionais pela alteração. `app/chamados/models.py:5381-5385`, `app/chamados/services/lista_resolver_lavrada.py:378-391`.
- D-3, previsão estrutural de três comandos SQL por identidade avisada, incluindo INSERT e savepoint. `app/chamados/services/fio.py:2011-2012`, `app/chamados/services/lista_resolver_lavrada.py:373-377`.
- Contagens efetivas e duração [nao verificado].

### Apetite e conferência

| Diff | Inclusões | Retiradas | Total | Teto |
|---|---:|---:|---:|---:|
| Produção | 38 | 8 | **46** | 70 |
| Testes | 161 | 9 | **170** | 190 | [nao verificado]

Somente os sete arquivos autorizados foram modificados. Sintaxe AST e `git diff --check` conferidos. HEAD verificado em `428a8af3e191200c34c931ae896be8552d0146f1`.

Suíte, REDs executados, mutantes executados, concorrência efetiva, igualdade da tabela e dado de produção [nao verificado]. Certificação pendente pelo Code e pelo opus. [nao verificado]

**LEI-AKITA:** origem=app/chamados/services/lista_resolver_lavrada.py:361, testemunha=app/chamados/services/foto_e4b.py:340, juizes novos=0, padrao=Single Source of Truth.

## 27/12 15:37 · sessao a71e5ca55ddc · TXT-RESCISAO-DOMINIO · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED-CERTO, mutantes e suíte, seguido de opus final | onde: app/folha/models.py:229

## B1a — Construção

- **H-1:** três tabelas reunidas na migration 0015. Data de início reservada ao B1d. `app/folha/migrations/0015_rescisao_e_quem_saiu_no_mensal.py:73` — R1.
- **H-2:** participação mensal identificada pelo colaborador, com empresa e código fotografados e unicidade por arquivo e pessoa. `app/folha/models.py:229` — R3/R4.
- **H-3:** data, autor e origem da lista mensal, inicialmente nulos. Origens `geracao` e `comando`. `app/folha/models.py:133` — R5.
- **H-4:** arquivo e participação rescisória com os campos do contrato. Escolhi índices de linhas, começando em zero, para suportar a associação individual exigida pela emenda P8. `app/folha/models.py:242` — R1.
- **H-5:** unicidade parcial por colaborador e data de demissão enquanto a substituição estiver nula. `app/folha/models.py:267` — R2.
- **H-6:** novas FKs com `PROTECT`. A reversão conserva tabelas e metadados da lista. `app/folha/migrations/0015_rescisao_e_quem_saiu_no_mensal.py:49` e `:68` — R1/R6.
- **H-7:** migration sem preenchimento retrospectivo do mensal. `app/folha/migrations/0015_rescisao_e_quem_saiu_no_mensal.py:80` — R6.
- **H-8:** docstrings identificam as tabelas e os respectivos lotes escritores. `app/folha/models.py:230`, `:243` e `:252`.

## RED-CERTO

Arquivo `app/folha/tests/test_rescisao_esquema.py`. Motivos previstos por leitura estática, execução [nao verificado].

| RED | Linha | Motivo da queda na BASE |
|---|---:|---|
| R1 | 56 | Modelos inexistentes no registro Django. |
| R2 | 82 | Participação rescisória e sua restrição inexistentes. |
| R3 | 98 | Participação mensal inexistente. |
| R4 | 105 | Estruturas de participação por pessoa inexistentes. |
| R5 | 115 | Campos de autoria e origem da lista inexistentes. |
| R6 | 137 | Migration 0015 inexistente. Guarda do acervo na ida, volta e reaplicação. |

## Defeitos a plantar pelo Code

**R1 — Permitir exclusão em cascata.** `app/folha/models.py:232`

Antes:

```python
    colaborador = models.ForeignKey('colaboradores.Colaborador', on_delete=models.PROTECT, related_name='+')
```

Depois:

```python
    colaborador = models.ForeignKey('colaboradores.Colaborador', on_delete=models.CASCADE, related_name='+')
```

`test_esquema_tres_tabelas` deve reprovar o `on_delete`.

**R2 — Retirar a unicidade parcial.** `app/folha/migrations/0015_rescisao_e_quem_saiu_no_mensal.py:136`

Antes:

```python
            options={'constraints': [
                models.UniqueConstraint(fields=('colaborador', 'data_demissao'),
                                        condition=models.Q(substituido_por__isnull=True),
                                        name='folha_rescisao_vigente_unica'),
            ]},
```

Depois:

```python
            options={'constraints': []},
```

`test_banco_recusa_duas_rescisoes_vigentes` deve falhar pela ausência do `IntegrityError`.

**R3 — Retirar a unicidade mensal.** `app/folha/migrations/0015_rescisao_e_quem_saiu_no_mensal.py:104`

Antes:

```python
            options={'constraints': [
                models.UniqueConstraint(fields=('arquivo', 'colaborador'), name='folha_mensal_participante_unico'),
            ]},
```

Depois:

```python
            options={'constraints': []},
```

`test_banco_recusa_participante_mensal_repetido` deve falhar pela ausência do `IntegrityError`.

**R4 — Identificar pelo código Domínio.** `app/folha/migrations/0015_rescisao_e_quem_saiu_no_mensal.py:105`

Antes:

```python
                models.UniqueConstraint(fields=('arquivo', 'colaborador'), name='folha_mensal_participante_unico'),
```

Depois:

```python
                models.UniqueConstraint(fields=('arquivo', 'codigo_dominio'), name='folha_mensal_participante_unico'),
```

`test_mesmo_codigo_em_duas_pessoas_nao_se_confunde` deve falhar ao inserir a segunda pessoa.

**R5 — Presumir lista existente.** `app/folha/models.py:137`

Antes:

```python
    lista_participantes_origem = models.CharField(
        max_length=7, choices=[('geracao', 'Geração'), ('comando', 'Comando posterior')],
        null=True, blank=True,
    )
```

Depois:

```python
    lista_participantes_origem = models.CharField(
        max_length=7, choices=[('geracao', 'Geração'), ('comando', 'Comando posterior')],
        null=True, blank=True, default='geracao',
    )
```

`test_lista_ausente_difere_da_lista_completa` deve reprovar a origem presumida.

**R6 — Apagar o histórico na reversão.** `app/folha/migrations/0015_rescisao_e_quem_saiu_no_mensal.py:49`

Antes:

```python
        pass
```

Depois:

```python
        super().database_backwards(app_label, schema_editor, from_state, to_state)
```

`test_migration_preserva_acervo_mensal` deve reprovar a ausência das tabelas. O mesmo mutante em `:68` deve reprovar a perda dos metadados da lista após reaplicação.

Resultados dos mutantes [nao verificado].

## Selos da casa

| Selo | O que cobra e encaminhamento |
|---|---|
| `app/core/tests/test_contract_escritores_estado.py:203` | Acrescentar os campos da lista em `:15` no B1b e `substituido_por` no B1e, quando existirem escritores. |
| `app/core/tests/test_contract_portas.py:32` | Censo das rotas de escrita. B1a somente estabelece o esquema. |
| `app/core/tests/test_censo_escritas.py:312` | Conferência dos modelos declarados. Acrescentar as três entidades em `app/core/portas.py:78` e seus escritores em `:517`, nos B1b/B1e. |
| `app/folha/tests/test_chokepoint_folha_gate.py:62` | Acrescentar as entidades à enumeração em `:32` nos lotes dos respectivos escritores. |
| `app/core/tests/test_contract_configuracao_nao_mente.py:93` | Conferência de campos editáveis nas telas e admins. B1a somente estabelece o esquema. |
| `bin/tests/test_mao_unica.sh:38` | A migration exige o rito de mão única e APROVA-DIFF. |

## Diff

| Arquivo | Linhas acrescentadas |
|---|---:|
| `app/folha/models.py:133` | 52 |
| `app/folha/migrations/0015_rescisao_e_quem_saiu_no_mensal.py:1` | 142 |
| `app/folha/tests/test_rescisao_esquema.py:1` | 200 |
| **Total** | **394** |

Sintaxe AST conferida nos três arquivos. Diff dentro do apetite de 400 linhas.

Execução da migration, recusas efetivas do banco, concorrência, RED/VERDE, mutantes e suíte [nao verificado]. [nao verificado]

LEI-AKITA: origem=app/folha/models.py:267, testemunha=restrição única parcial do banco, RED=app/folha/tests/test_rescisao_esquema.py:82, quem-mais-le=app/folha/export.py:670 e app/folha/services/competencia_paga.py:23, juizes novos=0, padrao=Single Source of Truth.

## 27/12 15:36 · sessao 85dd786df205 · ESCOPO-POR-BASE · leitura · origem=Code

RESUMO: achado 2 | proximo: medir na sombra nas duas arvores | onde: app/escala/views.py:474,490

Dois achados de leitura:

- `copiar_tipo_escala` permite copiar mediante GET. A função chamada cria um registro. [app/escala/views.py:472-483, app/escala/services/cadastro_tipo.py:504-525]
- `excluir_tipo_escala` permite excluir mediante GET, satisfeitas as condições de exclusão. [app/escala/views.py:487-517, app/escala/services/cadastro_tipo.py:528-530]

Essas portas de escrita ficam fora do ensaio, assim como as demais operações de alteração. [app/escala/urls.py:8-39]

O script intercepta o `render` para medir o contexto produzido pela view, incluindo a materialização dos seus dados. Os processadores de contexto da IA e das pautas escrevem no cache durante a renderização. Portanto, a contagem cobre a leitura da tela até o contexto, inclusive o JSON. [app/core/context_processors_ia.py:22-29, app/pautas/context_processors.py:16-33]

O plano mensal pode custar muitas consultas. A quantidade real de contas, supervisores, pessoas e diferenças permanece [nao verificado]. O resumo `[nome]` confere contagens e maiores pks, conforme solicitado. Alterações de conteúdo que preservem esses dois indicadores podem passar pelo resumo.

```python
import hashlib
import json
import logging
import os
import sys
import traceback

from collections import Counter, defaultdict
from contextlib import ExitStack, redirect_stdout, redirect_stderr
from datetime import timedelta
from importlib.util import find_spec
from unittest.mock import patch


AGORA = '2026-12-27T12:00:00-03:00'
HOST = 'juliani.hasner.com.br'
SCHEMA = 'juliani'
AMOSTRA = 3

SAIDA = sys.stdout
N_MEDIDAS = 0


class FalhaMedicao(RuntimeError):
    pass


class DescartarSaida:
    def write(self, texto):
        return len(texto)

    def flush(self):
        pass


class ContarConsultas:
    def __init__(self):
        self.n = 0

    def __call__(self, execute, sql, params, many, context):
        self.n += 1
        return execute(sql, params, many, context)


class VigiarSQL:
    def __init__(self):
        self.falhou = False

    def __call__(self, execute, sql, params, many, context):
        try:
            return execute(sql, params, many, context)
        except BaseException:
            self.falhou = True
            raise

    def conferir(self):
        if self.falhou:
            raise FalhaMedicao('Falha SQL durante a leitura')


def emitir(texto):
    print(texto, file=SAIDA, flush=True)


def resumo(valor):
    conteudo = json.dumps(
        valor,
        ensure_ascii=True,
        sort_keys=True,
        separators=(',', ':'),
    )
    return hashlib.sha256(conteudo.encode('utf-8')).hexdigest()


def medir(tela, conta, ids, consultas, *, total=None):
    global N_MEDIDAS

    ids = sorted(ids)

    if total is None:
        total = len(ids)

    emitir(
        f'MEDIDA {tela} {conta["perfil"]} '
        f'conta {conta["numero"]:03d} '
        f'total={total} resumo={resumo(ids)} '
        f'consultas={consultas}'
    )

    N_MEDIDAS += 1


def conferir_instancia():
    # Guardas do x_2 e de bin/sombra.sh:182-196.
    assert settings.HASNER_SOMBRA
    assert settings.BANCO_DE_ENSAIO
    assert connection.settings_dict['HOST'] == 'sombra_db'
    assert connection.settings_dict['NAME'] == 'sombra'
    assert connection.vendor == 'postgresql'
    assert not connection.in_atomic_block
    assert connection.get_autocommit()


def conferir_banco():
    with connection.cursor() as cursor:
        cursor.execute(
            'SELECT current_database(), current_schema()'
        )
        assert cursor.fetchone() == ('sombra', SCHEMA)

        cursor.execute('SHOW transaction_read_only')
        assert cursor.fetchone() == ('on',)

    assert Domain.objects.filter(
        domain=HOST,
        tenant__schema_name=SCHEMA,
    ).exists()


def fontes():
    modelos = (
        User,
        Colaborador,
        Empresa,
        Posto,
        Setor,
        PostoSupervisor,
        LigacaoConta,
        EscalaColaborador,
        TipoEscala,
        FolgaCalendario,
        FolgaCalendarioTamanho,
        FolgaDia,
        CelulaDia,
        User.groups.through,
        User.user_permissions.through,
        Group.permissions.through,
        Permission,
    )

    dados = {}

    for modelo in modelos:
        dados[modelo._meta.db_table] = (
            modelo._base_manager.aggregate(
                quantidade=Count('pk'),
                maior_pk=Max('pk'),
            )
        )

    return resumo(dados)


def pks(objetos):
    return sorted(obj.pk for obj in objetos)


def perfil_publicavel(user):
    # app/colaboradores/models.py:284-290
    # app/colaboradores/mixins.py:35-77,146-174
    perfil = get_perfil(user)
    conhecidos = (
        {valor for valor, _ in Colaborador.PERFIL_CHOICES}
        | COMPETENCIAS_VALIDAS
    )

    if perfil in conhecidos:
        return perfil

    # Preserva a identidade de eventual perfil legado sem
    # publicar texto arbitrario vindo do cadastro.
    return 'perfil_' + resumo([perfil])


def inventario():
    contas = []
    grupos = defaultdict(list)
    perfis = Counter()
    elegiveis = Counter()

    usuarios = User.objects.filter(
        is_active=True,
    ).order_by('pk')

    for numero, user in enumerate(usuarios, 1):
        perfil = perfil_publicavel(user)
        ver = tem_acao(user, 'ver_escalas')
        editar = tem_acao(user, 'editar_escalas')
        supervisor = perfil == 'supervisor_posto'

        conta = {
            'numero': numero,
            'pk': user.pk,
            'perfil': perfil,
            'ver': ver,
            'editar': editar,
            'elegivel': ver or editar or user.is_staff,
            'supervisor': supervisor,
        }

        contas.append(conta)
        perfis[perfil] += 1

        if conta['elegivel']:
            elegiveis[perfil] += 1

        if supervisor:
            emitir(
                f'SUPERVISOR conta {numero:03d} '
                f'elegivel={int(conta["elegivel"])}'
            )
            continue

        if not conta['elegivel']:
            continue

        # app/colaboradores/mixins.py:124-144,178-190,322-349
        chave = (
            perfil,
            user.is_staff,
            user.is_superuser,
            frozenset(user.get_all_permissions()),
            frozenset(competencias_do_user(user)),
        )
        grupos[chave].append(conta)

    for perfil in sorted(perfis):
        emitir(
            f'PERFIL {perfil} '
            f'ativas={perfis[perfil]} '
            f'elegiveis={elegiveis[perfil]}'
        )

    amostras = []

    for numero, grupo in enumerate(grupos.values(), 1):
        escolhidas = grupo[:AMOSTRA]
        amostras.extend(escolhidas)

        emitidas = ','.join(
            f'{c["numero"]:03d}' for c in escolhidas
        )

        emitir(
            f'GRUPO {numero:03d} {grupo[0]["perfil"]} '
            f'total={len(grupo)} '
            f'amostra={len(escolhidas)} '
            f'contas={emitidas}'
        )

    emitir(
        f'COBERTURA ativas={len(contas)} '
        f'telas={len(amostras)} '
        f'supervisores={sum(c["supervisor"] for c in contas)}'
    )

    return contas, sorted(amostras, key=lambda c: c['numero'])


def medir_juiz(conta, nome, juiz):
    # Usuario novo em cada chamada para evitar caches
    # de permissoes ou do perfil de outra medicao.
    user = User.objects.get(pk=conta['pk'])
    contador = ContarConsultas()

    with connection.execute_wrapper(contador):
        ids = pks(juiz(user))

    medir(nome, conta, ids, contador.n)


def medir_ia(conta):
    user = User.objects.get(pk=conta['pk'])
    contador = ContarConsultas()

    with connection.execute_wrapper(contador):
        permitido = pode_usar_a_ia(user)

    # Lista de uma entrada para permitido, vazia para recusado.
    medir(
        'pode_usar_a_ia',
        conta,
        [1] if permitido else [],
        contador.n,
    )


def medir_alcance(contas):
    # app/colaboradores/mixins.py:199-268
    # app/core/ia_acoes.py:69-71
    for conta in contas:
        medir_juiz(
            conta,
            'get_postos_visiveis',
            get_postos_visiveis,
        )

        medir_juiz(
            conta,
            'get_colaboradores_visiveis',
            get_colaboradores_visiveis,
        )

        medir_ia(conta)


def requisicao(conta, rota, args, parametros):
    caminho = reverse('escala:' + rota, args=args)

    request = RequestFactory().get(
        caminho,
        data=parametros,
        secure=True,
        HTTP_HOST=HOST,
    )

    request.user = User.objects.get(pk=conta['pk'])
    request.session = SessionStore()
    request.tenant = connection.tenant
    request.resolver_match = resolve(caminho)
    request._messages = FallbackStorage(request)

    return request


def ler_view(
    conta,
    rota,
    nome,
    extrair,
    *,
    args=(),
    parametros=None,
    acao='ver',
):
    request = requisicao(
        conta,
        rota,
        args,
        parametros or {},
    )

    contextos = []

    def capturar_render(
        request,
        template_name,
        context=None,
        *args,
        **kwargs,
    ):
        assert context is not None
        contextos.append(context)

        return HttpResponse(
            status=kwargs.get('status') or 200,
        )

    contador = ContarConsultas()

    # Inclui o decorador real da view, a montagem do contexto
    # e a avaliacao dos querysets necessarios a medicao.
    # buscar_escalas importa render dentro da propria funcao.
    # app/escala/views.py:549-568
    with connection.execute_wrapper(contador):
        with ExitStack() as pilha:
            for modulo in (shortcuts, views, plano, wizard):
                pilha.enter_context(
                    patch.object(
                        modulo,
                        'render',
                        capturar_render,
                    )
                )

            match = request.resolver_match
            resposta = match.func(
                request,
                *match.args,
                **match.kwargs,
            )

        if not conta[acao]:
            # app/colaboradores/mixins.py:335-349
            # app/core/respostas.py:165-193
            assert resposta.status_code == 302
            assert not contextos

            campos = [('recusa302', [], 0)]
            contexto = None

        else:
            assert resposta.status_code == 200
            assert len(contextos) <= 1

            contexto = contextos[0] if contextos else None
            campos = extrair(contexto, resposta)

    for sufixo, ids, total in campos:
        medir(
            f'{nome}.{sufixo}',
            conta,
            ids,
            contador.n,
            total=total,
        )

    return contexto


def campo(nome, ids, total=None):
    ids = list(ids)
    return nome, ids, len(ids) if total is None else total


def extrair_plano(ctx, resposta):
    # app/escala/views_plano_folgas.py:61-70,80-124
    assert ctx is not None

    linhas = ctx.get('linhas', [])

    return [
        campo('empresas', pks(ctx['empresas'])),
        campo('postos', pks(ctx.get('postos', []))),
        campo(
            'pessoas',
            [linha['ec'].colaborador_id for linha in linhas],
        ),
        campo(
            'vinculos',
            [linha['ec'].pk for linha in linhas],
        ),
    ]


def medir_plano(conta):
    # app/colaboradores/queries.py:78-86
    empresas = pks(empresas_visiveis())

    hoje = timezone.localdate()
    anterior = hoje.replace(day=1) - timedelta(days=1)

    for periodo, data in (
        ('atual', hoje),
        ('anterior', anterior),
    ):
        for numero, empresa in enumerate(
            [None, *empresas],
        ):
            nome = (
                f'plano_folgas.{periodo}.'
                f'empresa{numero:03d}'
            )

            dados = {'ano': data.year, 'mes': data.month}

            if empresa is not None:
                dados['empresa'] = empresa

            ctx = ler_view(
                conta,
                'plano_folgas',
                nome,
                extrair_plano,
                parametros=dados,
            )

            # Escolhe um posto realmente oferecido pela tela,
            # em ordem de pk, para cada empresa e mes.
            postos = (
                pks(ctx.get('postos', []))
                if ctx is not None else []
            )

            if postos:
                ler_view(
                    conta,
                    'plano_folgas',
                    nome + '.posto001',
                    extrair_plano,
                    parametros={
                        **dados,
                        'posto': postos[0],
                    },
                )
            elif empresa is not None and conta['ver']:
                emitir(
                    f'SEM_AMOSTRA {nome}.posto '
                    f'conta {conta["numero"]:03d}'
                )


def extrair_tipos(ctx, resposta):
    # app/escala/views.py:353-422
    assert ctx is not None

    tipos = {
        tipo.pk
        for grupo in ctx['arvore']
        for tipo in (grupo['tipo'], *grupo['filhas'])
    }

    tipos.update(
        grupo['tipo'].pk
        for grupo in ctx['grupos_inalcancaveis']
    )

    # A repeticao do pk do tipo codifica seu contador de uso.
    # Assim, uma troca de pessoas entre tipos altera o resumo
    # quando muda a distribuicao dos contadores.
    usos = [
        tid
        for tid, quantidade in ctx['uso'].items()
        for _ in range(quantidade)
    ]

    assert len(usos) == ctx['fu']['n']

    pessoas_painel = [
        pessoa['colab'].pk
        for grupo in ctx['grupos_painel']
        for pessoa in grupo['pessoas']
    ]

    return [
        campo('catalogo', tipos),
        campo('uso', usos, ctx['fu']['n']),
        campo('populacao', usos, ctx['fu']['total']),
        campo('pessoas_painel', pessoas_painel),
        campo(
            'postos',
            [pk for pk, _ in ctx['fu']['postos']],
        ),
        campo(
            'pracas',
            [pk for pk, _ in ctx['fu']['pracas']],
        ),
    ]


def extrair_json_pessoas(ctx, resposta):
    # app/escala/views.py:454-466
    assert ctx is None

    dados = json.loads(resposta.content)
    ids = [pessoa['id'] for pessoa in dados['colaboradores']]

    assert dados['total'] == len(ids)

    return [
        campo('pessoas', ids, dados['total']),
    ]


def extrair_busca_escalas(ctx, resposta):
    # app/escala/views.py:549-568
    assert ctx is not None

    return [
        campo('tipos', pks(ctx['escalas'])),
    ]


def extrair_candidatos(ctx, resposta):
    # app/escala/views.py:573-595
    assert ctx is None

    dados = json.loads(resposta.content)

    return [
        campo(
            'pessoas',
            [pessoa['id'] for pessoa in dados['colabs']],
        ),
    ]


def medir_tipos(conta, escolhas):
    ctx = ler_view(
        conta,
        'lista_tipos',
        'lista_tipos',
        extrair_tipos,
    )

    tid = escolhas['tipo']

    if tid is not None:
        ler_view(
            conta,
            'lista_tipos',
            'lista_tipos.painel',
            extrair_tipos,
            parametros={'painel': tid},
        )

    # JSON de TODOS os tipos ocupados no contexto da lista.
    # Acrescenta o tipo escolhido, mesmo que esteja vazio.
    # Isso confere as identidades individuais por tipo.
    tipos_json = {tid} if tid is not None else set()

    if ctx is not None:
        tipos_json.update(
            pk
            for pk, quantidade in ctx['uso'].items()
            if quantidade
        )

    for pk in sorted(tipos_json):
        numero = escolhas['ordem_tipos'][pk]

        ler_view(
            conta,
            'colaboradores_escala',
            f'json_pessoas_tipo.tipo{numero:03d}',
            extrair_json_pessoas,
            args=(pk,),
        )

    for nome, busca in (
        ('sem_q', ''),
        ('com_q', '12x36'),
    ):
        ler_view(
            conta,
            'buscar_escalas',
            f'buscar_escalas.{nome}',
            extrair_busca_escalas,
            parametros={'q': busca},
        )

    if tid is None:
        emitir(
            f'SEM_AMOSTRA buscar_candidatos '
            f'conta {conta["numero"]:03d}'
        )
        return

    for nome, busca in (
        ('sem_q', ''),
        ('com_q', 'a'),
    ):
        ler_view(
            conta,
            'escala_buscar_colabs',
            f'buscar_candidatos.{nome}',
            extrair_candidatos,
            args=(tid,),
            parametros={'q': busca},
        )


def extrair_calendarios(ctx, resposta):
    # app/escala/views.py:641-669
    assert ctx is not None

    itens = sorted(
        ctx['itens'],
        key=lambda item: item['cal'].pk,
    )

    campos = [
        campo(
            'calendarios',
            [item['cal'].pk for item in itens],
        ),
    ]

    for numero, item in enumerate(itens, 1):
        # Usa os vinculos efetivamente carregados pela view,
        # inclusive seu recorte, sem consultar EscalaColaborador
        # por fora do objeto retornado.
        ids = {
            ec.colaborador_id
            for ec in item['cal'].vinculos.all()
        }

        # A view conta nomes distintos. Com homonimos, o
        # contador apresentado pode diferir do numero de pks.
        campos.append(
            campo(
                f'calendario{numero:03d}.pessoas',
                ids,
                item['n_colabs'],
            )
        )

    return campos


def extrair_editor_calendario(ctx, resposta):
    # app/escala/views.py:728-740
    assert ctx is not None
    assert ctx['cal'] is not None

    return [
        campo('calendario', [ctx['cal'].pk]),
        campo('tipos', pks(ctx['tipos'])),
    ]


def extrair_wizard(ctx, resposta):
    # app/escala/views_wizard.py:85-122
    assert ctx is not None
    assert ctx['tipo'] is not None
    assert not ctx['criar']

    return [
        campo('tipo', [ctx['tipo'].pk]),
        campo(
            'calendarios',
            pks(ctx['folga_calendarios']),
        ),
    ]


def medir_calendarios_e_wizard(conta, escolhas):
    ler_view(
        conta,
        'lista_folga_calendarios',
        'lista_calendarios',
        extrair_calendarios,
    )

    cid = escolhas['calendario']

    if cid is not None:
        ler_view(
            conta,
            'editar_folga_calendario',
            'editor_calendario',
            extrair_editor_calendario,
            args=(cid,),
            acao='editar',
        )
    else:
        emitir(
            f'SEM_AMOSTRA editor_calendario '
            f'conta {conta["numero"]:03d}'
        )

    tid = escolhas['editavel']

    if tid is not None:
        ler_view(
            conta,
            'wizard_tipo_editar',
            'wizard_editar',
            extrair_wizard,
            args=(tid,),
            acao='editar',
        )
    else:
        emitir(
            f'SEM_AMOSTRA wizard_editar '
            f'conta {conta["numero"]:03d}'
        )


def primeiro(ids):
    return ids[0] if ids else None


def escolher_objetos():
    # Selecao deterministica. Procura objetos ocupados para
    # que a amostra nao seja somente de cadastros vazios.
    # app/escala/models.py:1127-1149
    tipos = list(
        TipoEscala.objects.order_by('pk')
        .values_list('pk', 'editavel')
    )

    ocupados = set(
        EscalaColaborador.objects.filter(ativa=True)
        .order_by()
        .values_list('tipo_escala_id', flat=True)
        .distinct()
    )

    editaveis = [
        pk for pk, editavel in tipos if editavel
    ]

    tipo = primeiro(
        [pk for pk, _ in tipos if pk in ocupados]
        or [pk for pk, _ in tipos]
    )

    editavel = primeiro(
        [pk for pk in editaveis if pk in ocupados]
        or editaveis
  

[truncado em 20000 de 25290 caracteres]

## 27/12 15:35 · sessao 6e3a54366314 · ESCOPO-POR-BASE · verificador · origem=Code

RESUMO: bloqueia 6 | fila 3 | commit ec24740e7d2fb099a3e81e97e8583db533c87194 | proximo: segunda volta do construtor | onde: app/escala/escopo.py:35

## BLOQUEIOS

**B1 — Contorno pela mesma permissão de escala.** O supervisor com `editar_escalas` pode forjar três POSTs que alcançam pessoas de outros postos, sem precisar de permissão adicional.

- `/colaboradores/<cid>/vincular/escala/` com tipo e vigência válidos. `app/colaboradores/views.py:485-535`
- `/colaboradores/<cid>/vincular/folga/` com calendário válido. `app/colaboradores/views.py:242-270`
- `/ponto/celula/feriado-vira-trabalho/` com pessoa alheia, feriado elegível e motivo. `app/ponto/views.py:3711-3739`
- RED: repetir os três POSTs como supervisor de A contra pessoa de B, exigindo recusa e retrato intacto. Ampliar `app/escala/tests/test_escopo_do_supervisor.py:257`.

**B2 — Folga de vínculo visível pode alcançar célula de vínculo invisível.** Pessoa cadastrada em A, dois vínculos sobrepostos A e B, célula gerada pelo B. O POST de toggle sobre A retorna os marcos e minutos da célula de B. Confirmado, pode substituir sua geradora. `app/escala/views_plano_folgas.py:145-177`, `app/escala/folgas.py:938-980`, `app/ponto/portas/celula.py:371-378`

- RED: acrescentar essa célula à base cruzada e exigir recusa na prévia e confirmação, com célula intacta. `app/escala/tests/test_escopo_do_supervisor.py:214`. Existência desse estado na frota atual [nao verificado].

**B3 — Recusa revela existência pelo bloqueio de linha.** Enquanto DP edita um tipo exclusivo de B, supervisor de A pede sua exclusão. A requisição espera a trava do tipo antes de conferir alcance. ID inexistente dispensa essa espera. O mesmo desenho existe nos calendários e wizard. `app/escala/views.py:495-498,680-686,762-769`, `app/escala/views_wizard.py:134-145`

- RED concorrente: manter a linha ocupada por uma edição legítima e exigir que a consulta alheia seja recusada independentemente da liberação. `app/escala/tests/test_cadastro_tipo_service.py:146`

**B4 — Oráculo de nome de calendário.** Supervisor envia ao mini-cadastro do wizard o nome de calendário oculto e depois um nome inexistente. Recebe, respectivamente, confirmação de existência com HTTP 400 e criação com HTTP 200. `app/escala/views_wizard.py:235-245`, `app/escala/folgas.py:784-797,911-920`

- RED: reproduzir com o calendário oculto da porta 5, sem permitir confirmação de sua existência. `app/escala/tests/test_escopo_do_supervisor.py:176`

**B5 — Ciclo calendário/entrega.** DP inicia `vincular/folga/`, segura Empresa e vínculo, escreve FK para calendário C. Supervisor inicia edição de C, trava C e espera Empresa. O commit do primeiro pode esperar a FK de C, fechando o ciclo. `app/colaboradores/services/vinculo.py:507-526`, `app/escala/views.py:680-687`, `app/escala/escopo.py:44-51`

- RED: duas conexões, POSTs concorrentes e barreiras de aquisição, exigindo conclusão sem deadlock. Usar o molde de `app/escala/tests/test_cadastro_tipo_service.py:146`.

**B6 — Plano descumpre consultas fixas.** Cada dia sem foto chama `eh_dia_trabalho`, que consulta a célula e eventualmente as folgas. O novo acesso sem empresa abre essa grade imediatamente. `app/escala/views_plano_folgas.py:65-69,94-119`, `app/escala/models.py:1354-1362,1552-1557`

- RED: incluir `plano_folgas` na medição antes/depois de acrescentar cinco pessoas. Hoje está ausente. `app/escala/tests/test_escopo_do_supervisor.py:350-378`

## FILA

- **ESMERIL:** excluir variante legada sem vínculos próprios, mas com filha oculta, denuncia a filha pela mensagem. A existência desse cadastro legado hoje [nao verificado]. `app/escala/views.py:510-515`, `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:806`
- **ESCOPO-POR-BASE:** importação de `mixins` antes de `models` pode alcançar `Setor` antes da definição de `COMPETENCIAS`. A ordem configurada carrega colaboradores primeiro. `app/colaboradores/mixins.py:9,32`, `app/colaboradores/services/estrutura.py:14`, `app/colaboradores/models.py:602`
- **ESCOPO-POR-BASE:** fortalecer prova dos perfis amplos, incluindo ordem, totais da lista de tipos e plano sem empresa. `app/escala/tests/test_escopo_do_supervisor.py:331-348`

## RESPOSTAS 1 A 11

1. **13 portas:** plano (1), tipos (2), JSON (3), busca (4) e calendários (5) recortam seus vínculos diretos. O plano tem B2/B6. `app/escala/views_plano_folgas.py:50`, `app/escala/views.py:359,458,578,643`
   - Excluir (6), toggle (7), lote (8), remover (9), aplicar calendário (10), editar calendário (11) e wizard (12) possuem conferência, com as ressalvas dos bloqueios. `app/escala/views.py:498,617,770,686`, `app/escala/views_plano_folgas.py:156,226`, `app/escala/views_wizard.py:145`
   - IA (13) fecha antes da sessão. Busca de tipos, cópia, preview e mini-cadastro receberam filtros. As três portas da régua fecham. `app/core/views_ia.py:886`, `app/escala/views.py:477,552,826,868`, `app/escala/views_wizard.py:243,266`
2. **Recusa:** toggle/lote e remove equiparam JSON de ID ausente e alheio. Busca retorna lista vazia. Exclusão confere antes das contagens. Persistem B3/B4 e a ressalva da fila. `app/escala/views_plano_folgas.py:148,222`, `app/escala/views.py:498-515,580-583,623`
3. **Perfis amplos:** plano sem empresa conserva o ramo antigo. `select_related` não restringe o universo. `_pessoas_por_tipo` prioriza posto do vínculo. O fallback cadastral é inalcançável pelo esquema atual, cujo posto é obrigatório. `tem_filha` e `tem_vinculo` conservam o universo amplo. `app/escala/views_plano_folgas.py:65-87`, `app/escala/views.py:148-153,246-254`, `app/escala/models.py:1129`
4. **Atomic:** recusas de vigência e nome repetido antecedem escritas. Tela velha e motivo obrigatório continuam protegidos pelo atomic interno do serviço. A nova transação estende a duração das travas até montar a resposta e posterga callbacks de commit. `app/colaboradores/services/vinculo.py:932-940`, `app/escala/folgas.py:806`, `app/escala/services/cadastro_tipo.py:388-425`, `app/escala/views_wizard.py:146-159`
   - O best-effort da regeneração e da auditoria já existia. A auditoria usa savepoint próprio. `app/escala/services/cadastro_tipo.py:430-444`, `app/core/observ.py:129-137`
5. **Travas:** postos, empresas, colaboradores e vínculos são adquiridos em ordem crescente. Tipo e calendário antecedem essa sequência. Há inversão com a porta de calendário individual, B5. `app/escala/escopo.py:35-51`, `app/escala/views.py:762-770`
6. **Reconferência:** relê o proprietário efetivo e o cadastro dos atingidos. Gestão de Campo usa a mesma trava do posto, serializando a troca de dono. `app/escala/escopo.py:54-74`, `app/colaboradores/mixins.py:221-231`, `app/colaboradores/services/estrutura.py:210-222`
7. **Consumidores:** a mudança alcança dashboard, troca de plantão, rescisões, resolver, par relâmpago, gaveta e botão de cadastro x realidade. Supervisor com vínculo duplicado perdedor ou desligado perde alcance. Perfis amplos conservam seus ramos. `app/core/views.py:356`, `app/ponto/views_troca_de_plantao.py:49`, `app/folha/views_rescisao.py:30`, `app/chamados/services/resolver.py:113`, `app/ponto/services/par_relampago_na_lista.py:434`, `app/colaboradores/views.py:3247`, `app/escala/views.py:914`, `app/colaboradores/mixins.py:209-231`
8. **IA:** POST, proposta, intake e botão compartilham o predicado. Qualquer supervisor de posto que antes tivesse uma ação da união perde acesso, conforme decidido. Contas reais nessa situação [nao verificado]. `app/core/ia_acoes.py:69-71`, `app/core/views_ia.py:886-924`, `app/core/context_processors_ia.py:30-31`, `app/templates/base.html:300`
9. **Consultas:** B6. As quatro outras leituras possuem medição de crescimento por pessoa, ainda sem resultado observado. `app/escala/tests/test_escopo_do_supervisor.py:350-378`
10. **Testes:** reconferências usam mocks de retirada de posto, sem concorrência entre conexões. Perfis amplos são comparados entre si. Navegador abre HTML em disco e confere o endereço forjado pelo cliente Django. O teste C5 conserva suas asserções e adapta os dublês ao ramo amplo. `app/escala/tests/test_escopo_do_supervisor.py:238-255,331-348,396-449`, `app/escala/tests/test_escala_nao_descreve_c5_sem_banco.py:99-106,151-192`
11. **Escopo:** nenhuma concessão nova de RBAC, alteração direta de motor, folha ou batida no diff fornecido. Os bloqueios decorrem dos caminhos alcançados pela autorização. Órfão novo específico [nao verificado]. `app/colaboradores/mixins.py:193-196`, `app/escala/escopo.py:13-74`

## NAO VERIFICADO

- RED, 22 mutantes, suíte, navegador com navegação HTTP real, tempos medidos e igualdade da frota antes/depois [nao verificado]. [nao verificado]
- Ferramentas do Haiku ausentes da implementação examinada. A obra está registrada como encerrada sem pouso. `app/docs/BACKLOG.md:3082`
- Confirmação independente do hash por Git indisponível nesta cópia [nao verificado].

## 27/12 15:33 · sessao db76a2824afc · COPILOTO-CONVERSA-POR-SESSAO · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 3 | commit 5a1a8ecff3a6fba61e6569fcb3bf131518a54cbb | proximo: certificar r_c3 e conferir teto com Ronald | onde: app/core/tests/test_copiloto_nao_guarda.py:185

**BLOQUEIOS**

Nenhum defeito no código certo demonstrado por porta de produção, conforme CLAUDE.md:166-173.

**FILA**

1. ESMERIL — permanece o retorno tardio após encerramento pelo ícone. app/templates/core/_copiloto.html:179-192
2. PROVA — recuperar a cobertura do histórico e do aviso no próprio documento restaurado. app/core/tests/test_copiloto_nao_guarda.py:195-210
3. Ronald — conferir a contagem do teto e atualizar o registro para duas voltas. app/docs/CORTES.md:2745; app/docs/BACKLOG.md:3076

**1. Delta.** Somente R6, conforme x_6. Todas as asserções foram mantidas textualmente, mas duas ficaram semanticamente mais fracas. O histórico e `respondeu` agora são conferidos após recarga, que reinicializa ambos. Uma falha isolada nessa limpeza durante `pageshow` fica mascarada. app/core/tests/test_copiloto_nao_guarda.py:190-210; app/templates/core/_copiloto.html:143-149,195

**2. Medição.** Sim. A leitura de `volta` ocorre imediatamente após o despacho síncrono. Sem o ouvinte, deve cair `assertFalse` da linha 203. Sem `limpar()`, deve cair a igualdade com texto vazio da linha 204. app/core/tests/test_copiloto_nao_guarda.py:195-204; app/templates/core/_copiloto.html:194-196. Execução dos mutantes [nao verificado].

**3. Término.** Sem PWA, a recarga explícita assegura o caminho para a segunda fase. Com PWA, são pedidas duas recargas na mesma tarefa. O código não demonstra que o Chromium sempre as consolida. Caso uma terceira carga ocorra após a remoção da chave, a sonda recomeça. app/static/pwa.js:431; app/core/tests/test_copiloto_nao_guarda.py:187-199. Ocorrência efetiva [nao verificado]. Há prazo externo de 120 segundos. app/core/tests/smoke_processo.py:14-34

**4. Isolamento.** Cada execução tem perfil próprio. R6 remove a chave antes de medir a segunda carga, e R3 compara suas próprias chaves em outra execução. app/core/tests/test_smoke_chromium.py:169-176; app/core/tests/test_copiloto_nao_guarda.py:125-139,187-191

**5. Corte.** Os requisitos funcionais e proibidos estão respeitados no x_7. Porém, somando inserções e remoções de produto, são 46 linhas, 19 inseridas e 27 removidas, diante do teto de 40. A divergência literal exige decisão de Ronald antes do pouso. app/templates/core/_copiloto.html:130-218; app/core/views_ia.py:893-899; app/docs/CORTES.md:2745; app/docs/LEIS.md:62

**NAO VERIFICADO**

Identidade Git independente, consolidação das recargas pelo Chromium, certificação do código certo, dezessete defeitos plantados, suíte e produção [nao verificado]. [nao verificado]

## 27/12 14:41 · sessao 6630a78fb455 · ESCOPO-POR-BASE · construtor · origem=Code

RESUMO: achado 2 | proximo: Code executar RED-CERTO, navegador, mutantes e verificador | onde: app/escala/escopo.py:13

**Fatia 1 construída.** As 13 portas receberam o recorte pelos juízes existentes, com reconferência das gravações após as travas e recusa integral de operações que atingem vínculos alheios. `app/escala/escopo.py:13-75`

O [r.md completo](/tmp/tmp.XepDubVwjV/r.md) contém o censo de consumidores, as consultas por tela, os testes e a tabela dos mutantes. [nao verificado]

### Portas e mutantes

Os testes 01–12 estão em `app/escala/tests/test_escopo_do_supervisor.py`.

| Porta | Implementação | Teste | Mutante a plantar | [nao verificado]
|---|---|---|---|
| 1. Plano | `views_plano_folgas.py:39` | :121,431 | Retirar o recorte ou a recusa do endereço forjado |
| 2. Tipos | `views.py:353` | :139 | Carregar pessoas alheias nos contadores |
| 3. JSON | `views.py:456` | :153 | Retornar o universo amplo |
| 4. Busca | `views.py:573` | :163 | Consultar todos os colaboradores |
| 5. Calendários | `views.py:641` | :176 | Retirar o filtro dos vínculos e calendários |
| 6. Excluir | `views.py:490` | :195 | Omitir a conferência anterior às contagens |
| 7. Toggle | `views_plano_folgas.py:135` | :214,238 | Aceitar vínculo alheio ou retirar a reconferência |
| 8. Lote | `views_plano_folgas.py:186` | :223,238 | Aceitar parcialmente o lote misto |
| 9. Remover | `views.py:603` | :257 | Retirar a autorização do vínculo |
| 10. Aplicar calendário | `views.py:746` | :272,396 | Aceitar tipo compartilhado |
| 11. Editar calendário | `views.py:675` | :281,396 | Omitir a conferência de todos os atingidos |
| 12. Wizard | `views_wizard.py:85,129` | :291,381,396 | Permitir edição compartilhada |
| 13. IA | `core/ia_acoes.py:69` | `core/tests/test_ia_perguntar_rbac.py:236,259` | Liberar pela ação RBAC isolada ou conferir depois da sessão |

Mutantes adicionais para o dono efetivo, os cruzamentos entre posto cadastral e posto escalado, os perfis amplos e as três portas laterais estão descritos no [r.md](/tmp/tmp.XepDubVwjV/r.md:28).

### Dois achados

- O posto do vínculo é obrigatório no esquema atual. O filtro prevê o fallback ao posto cadastral, mas uma prova com vínculo efetivamente nulo não é possível nesse esquema. `app/escala/models.py:1129`, `app/escala/escopo.py:18-20`
- A implementação das ferramentas HAIKU-OPERADOR-PERGUNTA não foi localizada na cópia fornecida. O contrato registra o consumo do juiz de pessoas. `app/docs/CORTES.md:2132` [nao verificado]

As três portas de régua e proposta que aceitavam staff receberam a recusa explícita do supervisor de posto. `app/chamados/views.py:42-45`, `app/escala/views.py:819-868`

### Verificação

A análise sintática dos 11 arquivos Python e `git diff --check` passaram. RED, mutantes, suíte, navegador e medições executadas antes/depois ficam pendentes de certificação pelo Code. [nao verificado] [nao verificado]

LEI-AKITA: padrao=Single Source of Truth — `app/colaboradores/mixins.py:199-265`, `app/escala/escopo.py:13-75`.

## 27/12 14:38 · sessao 78c27beeee50 · COPILOTO-CONVERSA-POR-SESSAO · construtor · origem=Code

RESUMO: achado | bloqueia 0 | proximo: Code certificar R6 e mutante | onde: app/core/tests/test_copiloto_nao_guarda.py:185

- Alterado somente o R6, com 15 linhas acrescentadas e 2 retiradas.
- A primeira carga mede `volta` imediatamente após o evento, guarda as medições e recarrega. A segunda remove a chave de teste, mede a página recarregada e emite o veredito, reunindo os dois POSTs em ordem. `app/core/tests/test_copiloto_nao_guarda.py:187-199`
- Preservadas as asserções anteriores e acrescentadas as verificações da recarga. `app/core/tests/test_copiloto_nao_guarda.py:201-210`
- Nenhum outro teste do arquivo dispara `pageshow`. `app/core/tests/test_copiloto_nao_guarda.py:196`

**Mutante:** remover o ouvinte de `app/templates/core/_copiloto.html:194-196` deve reprovar a asserção de painel fechado na linha 203. Remover apenas `limpar()` deve reprovar a de texto vazio na linha 204.

Execução do R6 e dos mutantes [nao verificado], a certificar pelo Code.

LEI-AKITA: origem=R6:185, testemunha=_copiloto.html:194-196, RED=test_R6_pageshow_persisted, quem-mais-le=sonda_no_chromium:156-173, juizes novos=0, padrao=Single Source of Truth

## 27/12 14:14 · sessao 9c64abedc231 · CENTRAL-DE-ACAO-LISTA-F2 · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: rodar lista_f2_igualdade.py na sombra e devolver as medidas à leitura final | onde: app/docs/CORTES.md:2478

- A medida 4 usa `fila`, `montar_casos`, `com_resposta` e `_enriquecer` da própria view, com até 50 pessoas distintas por lote. Inclui os entregues e percorre também os casos secundários de cada pessoa. `resolver.py:128-177,190-243`, `views_resolver.py:110-116,251-270`.
- `id`, `versao_lista` e `lista_lavrada_em` ficam fora da igualdade dos campos da tela por serem identidade interna, versão e carimbo da publicação. São conferidos separadamente. As referências da resposta, pergunta e frase entram na comparação, inclusive pela reconstrução do texto em memória. `models.py:5625-5651`, `lista_resolver_lavrada.py:88-112,128-172`.
- O comando da medida 7 recebe um relógio controlado três segundos adiante. A diferença atribuível ao relógio precisa reaparecer na leitura viva independente. `reconstruir_lista_resolver.py:20-29`.
- Riscos: valores reais de contexto podem derrubar o enriquecimento, inclusive na conversão de identificadores de ausência, batida e distância. A existência desses valores na sombra é [nao verificado]. `juizes.py:2734-2754`, `resolver_caso.py:162-181,417-419`. Uma interrupção abrupta do processo pode impedir o `finally` de retirar as tabelas [nao verificado].

Não identifiquei um defeito demonstrado no código da obra. A igualdade e a execução deste script permanecem [nao verificado].

```python
import hashlib
import io
import json
import logging
import re
import resource
import sys
import time
import traceback

from collections import Counter, defaultdict
from contextlib import contextmanager, redirect_stdout, redirect_stderr
from datetime import timedelta
from functools import partial
from types import SimpleNamespace
from unittest.mock import patch
from uuid import UUID

from django.conf import settings
from django.contrib.auth import get_user_model
from django.core.management import call_command
from django.db import connection, router, transaction
from django.db.migrations.loader import MigrationLoader
from django.db.migrations.recorder import MigrationRecorder
from django.db.models import Max
from django.utils import timezone

from freezegun import freeze_time

from chamados import views_resolver
from chamados.catalogo.modulos import MOTIVO_PEDIDO
from chamados.juizes import pergunta_respondida
from chamados.models import (
    AvisoResolver,
    CasoResolverLavrado,
    ChamadoColaborador,
    DecisaoPergunta,
    DisputaSupervisao,
    FollowupChamado,
    PerguntaDisputa,
    PerguntaNoAparelho,
)
from chamados.services import resolver, resolver_caso
from chamados.services.lista_resolver_lavrada import lavrar_lista_resolver
from colaboradores.models import Colaborador, Empresa, Posto, Praca
from colaboradores.queries import empresas_visiveis
from escala.models import CelulaDia
from folha.models import CompetenciaPagaForaDoSistema, ExportacaoDominio
from holerite.models import Holerite, LoteHolerite
from inteligencia.models import MetricaSnapshot
from ponto.catalogo.ausencias import invalidar_cache
from ponto.models import Ausencia, Batida, DecisaoHE, TipoAusencia
from ponto.services import gestao_he
from tenants.models import Domain


HOST = 'juliani.hasner.com.br'
SCHEMA = 'juliani'
MIGRATION = ('chamados', '0063_lista_resolver')
ANTERIOR = ('chamados', '0062_pergunta_no_aparelho')

CASO = CasoResolverLavrado
AVISO = AvisoResolver

TABELAS = {
    CASO._meta.db_table,
    AVISO._meta.db_table,
}

TIPOS = ('chamado', 'he')
VERSAO_ESPERADA = 1
CONTROLE_UUID = UUID(int=0)
TAMANHO_PAGINA = 50

SAIDA = sys.stdout
FALHAS = set()
APELIDOS = {}
SEM_REFERENCIA = object()

# Campos de interesse da lista, conferidos individualmente.
# app/chamados/models.py:5628-5649
CAMPOS = (
    'tipo',
    'chamado_id',
    'colaborador_id',
    'empresa_id',
    'posto_id',
    'praca_id',
    'verbo',
    'lado',
    'motivo',
    'dia_fato',
    'dia',
    'abertura',
    'competencia_mes',
    'competencia_ano',
    'folha_paga',
    'minutos_he',
    'estado_he',
    'resposta_pergunta_id',
    'resposta_em',
    'pergunta_exibida_id',
    'frase_calculada',
    'frase_origem',
    'frase_ausencia_id',
)

CAMPOS_APRESENTACAO = (
    'identidade',
    'frase',
    'resposta_lista',
    'resposta',
    'pergunta_exibida',
    'folha',
    'esperando_dias',
)

# Fotografias integrais das principais fontes.
# chamados/services/resolver.py:42-93,128-177,209-243
# chamados/services/resolver_caso.py:395-447
# ponto/services/gestao_he.py:69-108,397-435
# ponto/services/he_pendente_lavrado.py:261-266,313-319
[nome] = (
    ChamadoColaborador,
    FollowupChamado,
    DisputaSupervisao,
    PerguntaDisputa,
    DecisaoPergunta,
    PerguntaNoAparelho,
    CelulaDia,
    Batida,
    Ausencia,
    TipoAusencia,
    DecisaoHE,
    MetricaSnapshot,
    Colaborador,
    Empresa,
    Posto,
    Praca,
    CompetenciaPagaForaDoSistema,
    ExportacaoDominio,
    Holerite,
    LoteHolerite,
)


class FalhaEnsaio(RuntimeError):
    pass


class DescartarSaida:
    def write(self, texto):
        return len(texto)

    def flush(self):
        pass


# time.clock_gettime preserva a medicao real sob freeze_time.
def relogio():
    return time.clock_gettime(time.CLOCK_MONOTONIC)


def pico_kib():
    return resource.getrusage(resource.RUSAGE_SELF).ru_maxrss


def medir(numero, ok, dados):
    if not ok:
        FALHAS.add(numero)

    estado = 'OK' if ok else 'DIFERE'

    print(
        f'MEDIDA {numero} {estado} '
        + json.dumps(
            dados,
            ensure_ascii=True,
            sort_keys=True,
            separators=(',', ':'),
        ),
        file=SAIDA,
        flush=True,
    )


def apelido(pessoa):
    if pessoa not in APELIDOS:
        APELIDOS[pessoa] = f'col{len(APELIDOS) + 1:03d}'
    return APELIDOS[pessoa]


def local_erro(erro):
    quadros = traceback.extract_tb(erro.__traceback__)
    ultimo = quadros[-1]
    arquivo = ultimo.filename

    if '/app/' in arquivo:
        arquivo = 'app/' + arquivo.rsplit('/app/', 1)[1]

    return f'{arquivo}:{ultimo.lineno}'


def assinatura_erro(erro):
    return type(erro).__name__, local_erro(erro)


def conferir_sombra():
    # Guardas do anexo x_3.
    # bin/sombra.sh:182-196
    assert settings.HASNER_SOMBRA
    assert settings.BANCO_DE_ENSAIO
    assert connection.settings_dict['HOST'] == 'sombra_db'
    assert connection.settings_dict['NAME'] == 'sombra'
    assert connection.vendor == 'postgresql'
    assert not connection.in_atomic_block
    assert connection.get_autocommit()

    with connection.cursor() as cursor:
        cursor.execute('SELECT current_database(), current_schema()')
        assert cursor.fetchone() == ('sombra', SCHEMA)

    assert Domain.objects.filter(
        domain=HOST,
        tenant__schema_name=SCHEMA,
    ).exists()


def tabelas_presentes():
    with connection.cursor() as cursor:
        cursor.execute(
            """
            SELECT tablename
            FROM pg_catalog.pg_tables
            WHERE schemaname = current_schema()
            """
        )
        return {linha[0] for linha in cursor.fetchall()}


@contextmanager
def fotografia():
    # Cada leitura independente ganha uma fotografia somente leitura.
    invalidar_cache()

    try:
        with transaction.atomic(durable=True):
            with connection.cursor() as cursor:
                cursor.execute(
                    'SET TRANSACTION ISOLATION LEVEL '
                    'REPEATABLE READ, READ ONLY'
                )

            yield
    finally:
        invalidar_cache()


def preparar_migration():
    # app/chamados/migrations/0063_lista_resolver.py:4-7
    assert connection.features.can_rollback_ddl

    loader = MigrationLoader(connection)
    assert ANTERIOR in loader.applied_migrations
    assert MIGRATION not in loader.applied_migrations

    migracao = loader.get_migration(*MIGRATION)
    estado = loader.project_state([MIGRATION], at_end=False)

    posterior = migracao.mutate_state(estado.clone())

    for modelo in (CASO, AVISO):
        historico = posterior.apps.get_model(
            'chamados',
            modelo.__name__,
        )

        assert router.allow_migrate_model(
            connection.alias,
            historico,
        )

    return migracao, estado


def instalar(migracao, estado):
    conferir_sombra()
    assert not TABELAS.intersection(tabelas_presentes())

    # Somente as operacoes da migration. Sem MigrationExecutor.
    with connection.schema_editor(atomic=True) as editor:
        migracao.apply(estado.clone(), editor)

    assert not connection.in_atomic_block
    assert connection.get_autocommit()
    assert TABELAS <= tabelas_presentes()
    assert CASO.objects.count() == 0
    assert AVISO.objects.count() == 0


def retirar(migracao, estado):
    conferir_sombra()
    presentes = TABELAS.intersection(tabelas_presentes())

    if presentes:
        assert presentes == TABELAS

        with connection.schema_editor(atomic=True) as editor:
            migracao.unapply(estado.clone(), editor)

    assert not TABELAS.intersection(tabelas_presentes())


def hash_linhas(qs):
    digest = hashlib.sha256()
    quantidade = 0

    for linha in qs.order_by('pk').values().iterator(chunk_size=100):
        conteudo = json.dumps(
            linha,
            sort_keys=True,
            ensure_ascii=True,
            default=str,
            separators=(',', ':'),
        )

        digest.update(conteudo.encode('utf-8'))
        digest.update(b'\n')
        quantidade += 1

    return quantidade, digest.hexdigest()


def foto_fontes():
    with fotografia():
        dados = {
            modelo._meta.db_table: hash_linhas(
                modelo._base_manager.all()
            )
            for modelo in [nome]
        }

        recorder = MigrationRecorder(connection)

        dados['django_migrations'] = hash_linhas(
            recorder.migration_qs.all()
        )

        assert (
            recorder.migration_qs.count()
            == dados['django_migrations'][0]
        )

        return dados


def foto_projecao():
    with fotografia():
        return {
            CASO._meta.db_table: hash_linhas(CASO.objects.all()),
            AVISO._meta.db_table: hash_linhas(AVISO.objects.all()),
        }


def resumo_hashes(antes, depois):
    # Os digests completos ficam somente em memoria.
    return {
        tabela: {
            'antes': antes[tabela][0],
            'depois': depois[tabela][0],
            'hash_igual': int(antes[tabela] == depois[tabela]),
        }
        for tabela in antes
    }


def proteger_escrita(execute, sql, params, many, context):
    # Defesa adicional contra DML ORM em tabelas de origem.
    # O DDL da migration ocorre fora deste wrapper.
    instrucao = sql.lstrip()

    escrita = re.match(
        r'^(?:INSERT\s+INTO|UPDATE|DELETE\s+FROM)\s+"([^"]+)"',
        instrucao,
        flags=re.IGNORECASE,
    )

    if escrita:
        assert escrita.group(1) in TABELAS
    else:
        assert not re.match(
            r'^(?:INSERT|UPDATE|DELETE|TRUNCATE|ALTER|DROP|CREATE)\b',
            instrucao,
            flags=re.IGNORECASE,
        )

    return execute(sql, params, many, context)


class ContarConsultas:
    def __init__(self):
        self.n = 0

    def __call__(self, execute, sql, params, many, context):
        self.n += 1
        return execute(sql, params, many, context)


def tamanho_projecao():
    dados = {}

    with connection.cursor() as cursor:
        for tabela in sorted(TABELAS):
            qualificada = (
                connection.ops.quote_name(SCHEMA)
                + '.'
                + connection.ops.quote_name(tabela)
            )

            cursor.execute(
                """
                SELECT
                    pg_table_size(to_regclass(%s)),
                    pg_indexes_size(to_regclass(%s)),
                    pg_total_relation_size(to_regclass(%s))
                """,
                [qualificada, qualificada, qualificada],
            )

            tabela_bytes, indices_bytes, total_bytes = cursor.fetchone()

            cursor.execute(
                """
                SELECT c.relname, pg_relation_size(c.oid)
                FROM pg_index AS i
                JOIN pg_class AS c ON c.oid = i.indexrelid
                WHERE i.indrelid = to_regclass(%s)
                ORDER BY c.relname
                """,
                [qualificada],
            )

            dados[tabela] = {
                'tabela_bytes': tabela_bytes,
                'indices_bytes': indices_bytes,
                'total_bytes': total_bytes,
                'indices': dict(cursor.fetchall()),
            }

    return dados


def publicar(agora, aplicar=False, **recorte):
    # app/chamados/services/lista_resolver_lavrada.py:209-265
    conferir_sombra()

    with connection.execute_wrapper(proteger_escrita):
        resultado = lavrar_lista_resolver(
            agora=agora,
            aplicar=aplicar,
            relatorio=True,
            **recorte,
        )

    if resultado is None:
        raise FalhaEnsaio('TRAVA_OCUPADA')

    conferir_relatorio(resultado)
    return resultado


def conferir_relatorio(resultado):
    permitidos = set(CAMPOS) | {
        'faltantes',
        'excedentes',
        'duplicadas_fonte',
        'duplicadas_gravadas',
        'versao_lista',
        'lista_lavrada_em',
        'versao_controle',
        'aviso_estado',
        'reconstrucao_integral_em',
    }

    assert set(resultado['vivos']) == set(TIPOS)
    assert set(resultado['gravados']) == set(TIPOS)

    for tipo, campos in resultado['diferencas'].items():
        assert tipo in (*TIPOS, 'controle')
        assert set(campos) <= permitidos
        assert all(
            isinstance(n, int) and n >= 0
            for n in campos.values()
        )


def diferencas(resultado):
    return {
        tipo: {
            campo: n
            for campo, n in campos.items()
            if n
        }
        for tipo, campos in resultado['diferencas'].items()
        if any(campos.values())
    }


def zerado(resultado):
    return (
        not diferencas(resultado)
        and resultado['vivos'] == resultado['gravados']
    )


# ============================================================
# Comparador independente.
#
# A chave e o de-para abaixo pertencem ao ensaio.
# Fontes:
# app/chamados/services/resolver.py:50-93,128-177,209-263
# app/chamados/views_resolver.py:110-116,245-270
# app/chamados/services/resolver_caso.py:395-447
# app/chamados/models.py:5628-5649
# ============================================================

def pk_ou_none(objeto):
    return objeto.pk if objeto is not None else None


def chave_viva(caso):
    chamado = caso['chamado']

    if chamado is not None:
        return ('chamado', chamado.pk)

    mes, ano = caso['competencia_he']

    return (
        'he',
        caso['empresa_id'],
        ano,
        mes,
        caso['colab'].pk,
        caso['dia'],
    )


def chave_gravada(linha):
    if linha['tipo'] == 'chamado':
        return ('chamado', linha['chamado_id'])

    assert linha['tipo'] == 'he'

    return (
        'he',
        linha['empresa_id'],
        linha['competencia_ano'],
        linha['competencia_mes'],
        linha['colaborador_id'],
        linha['dia'],
    )


def campos_vivos(caso):
    chamado = caso['chamado']
    competencia = caso['competencia']
    he = chamado is None

    # casos_de_he so recebe itens_sem_decisao, por construcao
    # da leitura da Gestao de HE.
    # resolver.py:64-82
    # gestao_he.py:397-435
    return {
        'tipo': 'he' if he else 'chamado',
        'chamado_id': pk_ou_none(chamado),
        'colaborador_id': caso['colab'].pk,
        'empresa_id': caso['empresa_id'],
        'posto_id': pk_ou_none(caso['posto']),
        'praca_id': pk_ou_none(caso['praca']),
        'verbo': caso.get('verbo'),
        'lado': caso['lado'],
        'motivo': caso['motivo'],
        'dia_fato': caso.get('dia_do_fato'),
        'dia': caso['dia'],
        'abertura': caso['abertura'],
        'competencia_mes': competencia.mes if competencia else None,
        'competencia_ano': competencia.ano if competencia else None,
        'folha_paga': caso['folha_paga'],
        'minutos_he': caso['minutos'],
        'estado_he': 'sem_decisao' if he else None,
        'resposta_pergunta_id': caso['resposta_pergunta_id'],
        'resposta_em': caso['resposta_em'],
        'pergunta_exibida_id': caso['pergunta_exibida_id'],
        'frase_calculada': caso['frase_calculada'],
        'frase_origem': caso['frase_origem'],
        'frase_ausencia_id': caso['frase_ausencia_id'],
    }


def enriquecer_como_pagina(casos, agora, julgadas, dias_batidas, lidas):
    # Principal de cada pessoa, pagina de 50, mesmo caminho da view.
    # views_resolver.py:253-270
    # Nas rodadas seguintes medimos os secundarios restantes.
    saida = []

    for lado in resolver.LADOS:
        restantes = [c for c in casos if c['lado'] == lado]

        while restantes:
            principais = [
                linha['caso']
                for linha in resolver.por_pessoa(restantes)
            ]

            for inicio in range(0, len(principais), TAMANHO_PAGINA):
                pagina = principais[inicio:inicio + TAMANHO_PAGINA]

                pagina = resolver.com_resposta(
                    pagina,
                    agora=agora,
                    lidas=lidas,
                )

                enriquecidas = views_resolver._enriquecer(
                    pagina,
                    agora,
                    julgadas=dict(julgadas),
                    dias_batidas=dict(dias_batidas),
                )

                assert len(enriquecidas) == len(pagina)
                saida.extend(enriquecidas)

            mostrados = {id(c) for c in principais}
            restantes = [
                c for c in restantes
                if id(c) not in mostrados
            ]

    assert len(saida) == len(casos)
    return saida


def ler_tela(ator, agora):
    # app/chamados/views_resolver.py:40-44,54-80,242-270
    views_resolver._exige_acesso(SimpleNamespace(user=ator))

    empresas = list(empresas_visiveis())

    leitura, ver_todos, _, _ = views_resolver._leitura_get(
        {'ver_todos': '1'},
        agora=agora,
        empresas=empresas,
        legado=True,
    )

    assert ver_todos == '1'
    assert leitura['empresa'] == ''

    # Mesmo leitor da view, inclusive permissao de HE.
    # chamados/views.py:846-857
    he = views_resolver._pendencia_de_he(ator)
    assert he is not None

    julgadas, dias, lidas = {}, {}, {}

    fila = resolver.fila(
        leitura['entradas'],
        leitura['empresa'],
        he,
        agora,
        user=ator,
        julgadas=julgadas,
        dias_batidas=dias,
        lidas=lidas,
    )

    julgadas_todos, dias_todos, lidas_todos = {}, {}, {}

    todos = resolver.montar_casos(
        leitura['entradas'],
        leitura['empresa'],
        he,
        agora,
        user=ator,
        julgadas=julgadas_todos,
        dias_batidas=dias_todos,
        lidas=lidas_todos,
    )['casos']

    for caso in todos:
        apelido(caso['colab'].pk)

    entregues = [c for c in todos if c['folha_paga']]

    vivos_fila = Counter(
        chave_viva(c) for c in fila['vivos']
    )

    vivos_montar = Counter(
        chave_viva(c) for c in todos
        if not c['folha_paga']
    )

    entregues_montar = Counter(c['lado'] for c in entregues)

    consistente = (
        vivos_fila == vivos_montar
        and all(
            fila['entregues'][lado] == entregues_montar[lado]
            for lado in resolver.LADOS
        )
    )

    vistos = enriquecer_como_pagina(
        fila['vivos'],
        agora,
        julgadas,
        dias,
        lidas,
    )

    vistos += enriquecer_como_pagina(
        entregues,
    

[truncado em 20000 de 56199 caracteres]

## 27/12 14:13 · sessao e21cffc0878d · COPILOTO-CONVERSA-POR-SESSAO · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 1 | commit 0f86f09c4dd5b7df5b1508358a38fc148f8e55b8 | proximo: certificar r_c2 | onde: app/core/tests/test_copiloto_nao_guarda.py:85

**BLOQUEIOS**

Nenhum demonstrado pelo PRINCIPIO do CLAUDE.md:166-173.

**FILA**

1. ESMERIL — resposta tardia após encerramento pelo ícone pode repovoar a conversa. Comportamento preexistente, conforme x_5. app/templates/core/_copiloto.html:179-192

**1. Delta da volta**

- Somente teste, conforme x_4. Nenhuma asserção removida. app/core/tests/test_copiloto_nao_guarda.py:85-95,130-134,177,192,248
- O dublê fixa apenas a disponibilidade da IA durante o GET. O predicado de permissão, a renderização e os controles reais continuam exercitados. app/core/context_processors_ia.py:23-33; app/templates/base.html:300-303

**2. R1, R4 e R6**

- R1 acusa painel indevidamente aberto, falha de abertura, legado remanescente e histórico contaminado. Sua prova termina no POST. app/core/tests/test_copiloto_nao_guarda.py:103-118
- R4 exige reabertura, resposta no histórico, encerramento e ausência das chaves antigas. app/core/tests/test_copiloto_nao_guarda.py:141-164
- R6 exige abertura e resposta antes do `pageshow`, seguida de limpeza e aviso zerado. app/core/tests/test_copiloto_nao_guarda.py:185-197
- R3 complementa a prova contra armazenamento em novas chaves e recarga. app/core/tests/test_copiloto_nao_guarda.py:125-139

**3. Espera**

- `aguardaEnvio` é injetada no `<head>` antes dos scripts do produto. Resolve ao reabilitar o botão, inclusive se já estiver habilitado. app/core/tests/test_smoke_clique_ia_perguntar.py:43-56,156-160
- Enviar e Lote reabilitam seus botões depois dos tratamentos de rede, HTTP e JSON inválido. app/templates/core/_copiloto.html:173-181,217-237
- Uma requisição indefinidamente pendente ainda depende do prazo do driver. app/core/tests/test_smoke_clique_ia_perguntar.py:47-55,165-167

**4. Comboio**

- Na cópia, Gestão de campo e Resolver usam a casca comum. app/templates/core/painel_campo.html:1; app/templates/chamados/resolver.html:1; app/templates/base.html:418
- Histórico automático e avanço da Resolver abrem a gaveta comum, independente do copiloto. app/templates/core/painel_campo.html:25-31; app/templates/chamados/partials/_js_resolver.html:311-332
- Trocas de filtro da Resolver no mesmo documento conservam a conversa em memória. app/templates/chamados/partials/_js_resolver.html:149-187; app/templates/core/_copiloto.html:143
- Pautas conserva sua abertura explícita. app/templates/base.html:291-293; app/templates/core/_copiloto.html:629-652
- Conflito efetivo na junção Git [nao verificado].

**5. Fila anterior**

- Dependência da disponibilidade externa resolvida na preparação do GET. O ESMERIL permanece. app/core/tests/test_copiloto_nao_guarda.py:85-95; app/templates/core/_copiloto.html:179-192

**6. Proibidos**

- Nenhum identificado no x_5. Histórico em memória, aviso binário, permissão e escritor existentes preservados. app/templates/core/_copiloto.html:131-181; app/core/views_ia.py:879-905
- BACKLOG registra desenho, teto, aceite e independência da RECUSA-DO-ADMIN. app/docs/BACKLOG.md:833,3076-3077

**NAO VERIFICADO**

- Identidade Git independente, causa específica do prazo de R6, retorno real com resposta em voo, RED, quinze mutantes, suíte, r_c2 e produção [nao verificado]. [nao verificado]

## 27/12 14:06 · sessao aa16e7679cca · COPILOTO-CONVERSA-POR-SESSAO · construtor · origem=Code

RESUMO: verde | bloqueia 0 | proximo: Code certificar RED, mutantes e suite | onde: app/core/tests/test_copiloto_nao_guarda.py:85

**O que entrou**

- IA fixada em `ATIVO` pelo dublê do cache, exclusivamente durante o GET, seguindo o precedente da casa. `app/core/tests/test_copiloto_nao_guarda.py:85-87`
- Asserção com diagnóstico explícito caso o botão venha desabilitado. `app/core/tests/test_copiloto_nao_guarda.py:93-95`
- As duas esperas fixas foram substituídas por `aguardaEnvio`, aguardando a reabilitação dos respectivos botões. `app/core/tests/test_copiloto_nao_guarda.py:30,37,171`

**Os três vermelhos**

- R1 e R4 caíam porque o botão desabilitado impedia a abertura do painel. A preparação corrigida permite o clique. `app/templates/base.html:303`, `app/core/tests/test_copiloto_nao_guarda.py:112,154`
- R6 recebeu timeout no driver antigo, segundo x_2. A preparação corrigida permite abrir o painel e aguardar a resposta antes do `pageshow`. A causa específica do timeout permanece [nao verificado]. `app/core/tests/test_copiloto_nao_guarda.py:185-197`

**Testes que passavam sem provar a abertura** [nao verificado]

R3, R5 e R8 acionavam diretamente controles do painel oculto. Agora também exigem que o painel esteja aberto. R2 somente Pautas continua cobrindo a limpeza sem botão de IA. `app/core/tests/test_copiloto_nao_guarda.py:120-133,177,248`

**Recarga**

O driver ignora a ausência de veredito antes da primeira publicação e reinstala o observador a cada documento. R3 dispensa o nó provisório `data-smoke-pendente`. `app/core/tests/smoke_feriado_chromium.js:274,353-377`

**Mutantes para certificação**

- Substituir `ATIVO` por `INDISPONIVEL` no dublê. A asserção deve acusar o botão desabilitado. `app/core/tests/test_copiloto_nao_guarda.py:86,94`
- Suprimir a abertura pelo clique. As asserções de abertura devem reprovar. `app/core/tests/test_copiloto_nao_guarda.py:112,133,154,177,192,248`
- Substituir a espera por `Promise.resolve()`. R3 e R5 devem acusar a resposta ou proposta ainda ausente. `app/core/tests/test_copiloto_nao_guarda.py:30,134,178`

**Conferência**

- 16 linhas adicionadas, 5 removidas, dentro do teto de 30.
- Somente o arquivo autorizado foi alterado.
- Sintaxe Python e `git diff --check` conferidos.
- Nove métodos de teste preservados, com asserções fortalecidas. `app/core/tests/test_copiloto_nao_guarda.py:103-271`
- Suíte, RED e execução dos mutantes [nao verificado]. [nao verificado]

LEI-AKITA: origem=app/core/tests/test_copiloto_nao_guarda.py:85, testemunha=app/core/context_processors_ia.py:23-33, RED=R1/R4/R6, quem-mais-le=app/templates/base.html:301-303, juizes novos=0, padrao=Single Source of Truth.

## 27/12 12:57 · sessao 56eece4e09b3 · TIPO-ESCALA-EDICAO-SOBRE-TELA-VELHA · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 5 | commit 5caf32fb1f355802a0facdbb323d5300096bab1f | proximo: certificar na pista | onde: app/escala/tests/test_cadastro_tipo_service.py:146

## BLOQUEIOS

Nenhum novo bloqueio demonstrado. B1 curado na ordem de execução que motivou a primeira leitura, com restauração da trava da main. `app/escala/services/cadastro_tipo.py:396`

## FILA

1. **Lista do admin** — edição pelo Django Admin fora da conferência. `app/escala/admin.py:24-28`
2. **ESMERIL** — exclusão entre leitura e aquisição da trava pode produzir `DoesNotExist`. `app/escala/views_wizard.py:125-144`, `app/escala/services/cadastro_tipo.py:396`
3. **ESMERIL** — gerador pode carregar o tipo antigo antes da edição e criar célula posteriormente. `app/ponto/portas/celula.py:1658-1694`
4. **ESMERIL concorrência** — investigar FK ainda não conferida e inversão entre trava do tipo e escrita da célula, riscos preexistentes. `app/colaboradores/services/vinculo.py:324-373`, `app/escala/services/cadastro_tipo.py:396,455-485`
5. **ESMERIL testes** — sincronizar pelo PID da conexão concorrente e tornar a espera resistente à sobrecarga. `app/escala/tests/test_cadastro_tipo_service.py:157-181`

## RESPOSTAS

**1. B1:** a edição espera o vínculo novo quando sua FK já adquiriu KEY SHARE. Após o commit, a propagação encontra o vínculo. Se a FK ainda estiver pendente de conferência, essa garantia é incompleta. `app/escala/services/cadastro_tipo.py:396,455-485`, `app/escala/tests/test_cadastro_tipo_service.py:172`
- Troca de tipo segue a mesma garantia para a FK de destino. Clone espera somente se referenciar o tipo travado. Encerramento altera vigência e atividade, sem exigir diretamente nova trava da FK do tipo. `app/colaboradores/services/vinculo.py:316-336,940-943`, `app/escala/services/cadastro_tipo.py:504-524`
- `git show` da main (9383b418) confirma o mesmo `FOR UPDATE`, em `app/escala/services/cadastro_tipo.py:379` da base. A ampliação ocorre para chamadas com visto e sem autor. A porta HTTP já fornecia autor, e o chamado de folga continua sem ambos. `app/escala/views_wizard.py:132-133`, `app/chamados/services/limbo_folgas.py:84`

**2. Deadlock:** quem já detém KEY SHARE faz a edição esperar antes de qualquer escrita. Há risco na ordem inversa: vincular escreve célula, edição trava tipo e espera célula, vincular chega à conferência da FK e espera tipo. Risco da main restaurado. `app/colaboradores/services/vinculo.py:324-373`, `app/escala/services/cadastro_tipo.py:396,455-485`
- Regeneração e cron escrevem células cuja FK aponta ao vínculo. Não identifiquei aquisição direta posterior da trava do tipo nesses caminhos. Cadeia indireta de deadlock [nao verificado]. `app/escala/models.py:1970`, `app/ponto/portas/celula.py:367-379,1690-1694`

**3. Teste concorrente:** pode falhar sob sobrecarga. Há aproximadamente oito segundos de sondagem nominal, sem confirmação prévia de que o trabalhador abriu a conexão, e timeout de resultado de 20 segundos. `app/escala/tests/test_cadastro_tipo_service.py:157-181`
- A sondagem usa eventos e contagem fixa, sem depender de relógio congelado para progredir. A data está congelada. Isolamento efetivo do freezegun entre threads [nao verificado]. `app/escala/tests/test_cadastro_tipo_service.py:145-180`
- O atomic libera a trava, o executor aguarda a thread e o `finally` fecha sua conexão. O teste usa `TransactionTestCase`. Documentos fixos repetidos em outras classes ficam sujeitos ao isolamento dos testes. `app/escala/tests/test_cadastro_tipo_service.py:144-181`, `app/colaboradores/tests/test_vinculo_regenera_celulas.py:13-20`

**4. Resto da obra:** mantém o parecer anterior. Conferência antes da escrita, marca preservada na recusa, compatibilidade sem visto e motivo da carga preservado. Nenhuma regressão de produto identificada pela volta. `app/escala/services/cadastro_tipo.py:394-422`, `app/escala/views_wizard.py:102-139`

**5. Selos:** mordem pelas asserções pertinentes. O primeiro exige a modalidade SQL. O segundo observa espera antes da escrita, regeneração auditada e DNA final. Os selos HTTP verificam recusa, valores conservados e ausência de propagação indevida. `app/escala/tests/test_cadastro_tipo_service.py:21-27,170-185`, `app/escala/tests/test_wizard_views.py:187-280`

## NAO VERIFICADO

- REDs, mutantes, suíte, ruff, concorrência efetivamente executada, navegador e impacto em produção [nao verificado]. [nao verificado]

## 27/12 12:54 · sessao 7e7b4ccd5e87 · GESTAO-DE-CAMPO-PAGINA-UNICA-F2 · leitura · origem=Code

RESUMO: achado | proximo: corte do Ronald sobre a redução ou encerramento da F2 | onde: CLAUDE.md:280
DECISAO: do Ronald | bloqueiam: B3, B4, B5, B6 | fila: os dois saldos de x_5 | lei: CLAUDE.md:166-173,195-196,280-281

## 1. Os quatro achados

**B3 — Real, nascido na F2.**

- Exige quatro circunstâncias combinadas: gravação do posto ainda pendente, outra tentativa de gravação na gaveta do supervisor recusada por corrida, primeira releitura demorada e segunda releitura chegando antes dela. `_gaveta_posto_script.html:167-189`; `_supervisores_script.html:195-204,783-789`.
- A segunda leitura instala botões habilitados, mas `gravando` continua verdadeiro até terminar a primeira. Os cliques são descartados. A espera de rede tem teto de 60 segundos. `_supervisores_script.html:152,222,623,648`.
- É indisponibilidade temporária de tela. A gravação recusada permanece recusada integralmente. `app/colaboradores/services/estrutura.py:237-245`.

**B4 — Real, com antecedente na BASE.**

- Duas gravações legítimas e sequenciais bastam: dar postos, fechar a gaveta, abrir um posto pela página, transferi-lo e fechar. Não exige rede lenta nem corrida. `_supervisores_script.html:196,259-308,446`; `_gaveta_posto_script.html:241-271,293-295`.
- O Desfazer da página sobrevive à releitura. A conferência dos donos acontece somente na montagem da gaveta do supervisor. `_supervisores_script.html:572-577`.
- O servidor recusa o Desfazer vencido pela última alteração e pelo dono corrente, antes de gravar. `app/colaboradores/services/estrutura.py:248-262`.
- A BASE já tinha aviso persistente e Desfazer na página. A F2 acrescentou a origem desse aviso pela nova gaveta. A existência do mesmo defeito completo na BASE é plausível, mas [nao verificado]. `app/docs/CORTES.md:2217`; `app/docs/BACKLOG.md:3062`.

**B5 — Real, regressão da volta 2.**

- Exige uma gravação pendente e o administrador fechar a gaveta antes da resposta. Um Escape basta. Não exige outra gravação nem recusa. `_drawer_generico.html:88-102`.
- A devolução inicial do foco encontra a página inerte. A devolução final exige uma série de releitura que, nesse percurso, nunca foi emitida. `_supervisores_script.html:162,195-224,336-340,774-779`.
- É perda do foco do teclado após a operação. A gravação continua acompanhada e seu resultado é publicado. `_supervisores_script.html:173-196`. [nao verificado]
- A condição adicional que causa o defeito entrou na volta 2, conforme o diff x_6 em `_supervisores_script.html:224`.

**B6 — Real, nascido na F2.**

- Exige a mesma combinação de B3. Se a segunda leitura retornar 404, acrescenta-se a circunstância de desaparecimento do supervisor. `_supervisores_script.html:195-204,226-229,755-759`.
- Com a segunda leitura boa, os nomes aparecem na gaveta e faltam no aviso da página. Com 404, a gaveta fecha sem publicar os nomes. `_supervisores_script.html:629,758`.
- A recusa integral do servidor continua válida. `_supervisores_script.html:176-178`; `app/core/views_supervisao_campo.py:253-262`.

**Consequência comum:** nenhum dos quatro percursos demonstrados grava dono errado, altera competência exportada ou corrompe silenciosamente o dado. B3 termina com a leitura pendente, B4 e B6 se resolvem pela atualização da tela e B5 pela retomada da navegação. `app/colaboradores/services/estrutura.py:194-245,248-262`; `_supervisores_script.html:222,259-308,336-340`.

Frequência real dos quatro em produção [nao verificado].

## 2. O que bloqueia pela lei

| Achado | Classificação | Regra |
|---|---|---|
| B3 | Bloqueia. Defeito no caminho de gravação e releitura da nova gaveta. | `CLAUDE.md:167-169` |
| B4 | Bloqueia no percurso novo de Dar pela gaveta. A dívida equivalente da página anterior pode ficar registrada separadamente. | `CLAUDE.md:168,172-173`; `app/docs/LEIS-UI.md:40-44` |
| B5 | Bloqueia. Regressão introduzida pela volta e prejuízo à prova por teclado. | `CLAUDE.md:167-168`; `x_1_aval.txt:12` |
| B6 | Bloqueia pela variante 404 que perde os nomes. A divergência isolada entre os dois avisos, quando a gaveta informa corretamente os nomes, pode ficar na fila. | `CLAUDE.md:167-168`; `x_1_aval.txt:10` |

Os dois saldos de x_5 continuam na fila: aviso antigo de falha após recuperação e desaparecimento prematuro de Desfazer numa falha de leitura. `_supervisores_script.html:218,229,622-629,783-788`; `CLAUDE.md:172-173`.

A lei bloqueia também regressão de tela e entrega obrigatória incompleta. A inexistência de dinheiro errado, isoladamente, não libera o pouso. `CLAUDE.md:166-169,195-196`. [nao verificado]

## 3. Quem usa e quanto afeta

- Abre a Gestão de campo e grava supervisão quem possui `gerir_usuarios`. São permissões concedidas por usuário ou setor, além dos superusuários ativos. `app/core/views_painel_campo.py:84-88`; `app/core/views_supervisao_campo.py:249-262`; `app/colaboradores/mixins.py:315-325`.
- O registro de 26/12 informa **27 contas de gestão**, distribuídas em 15 gestor, 6 DP/RH, 3 DP/RH + gestor e 3 admin TI. Essa contagem é de contas elegíveis para ligação. `app/docs/RELATO.md:24104`; `app/colaboradores/services/estrutura.py:325-331`.
- Quantas pessoas distintas abrem essa página, quantas efetivamente gravam postos e quantas tiveram algum desses quatro defeitos [nao verificado].
- O universo registrado é de 216 postos, 211 sem supervisor e 5 com supervisor. `app/docs/BACKLOG.md:3060`.

O impacto declarado no corte é **0 colaboradores, 0 minutos, nenhuma competência**, com autorização expressa de produto. O impacto de utilização efetiva não está medido. `x_1_aval.txt:3`; `CLAUDE.md:250-253`.

## 4. R — Julgamento das remoções

Numeração de x_1 e x_2 a partir da primeira linha de cada aval fornecido. As contagens abaixo são de trechos identificados no código atual. Diff definitivo e quantidade de linhas dos testes [nao verificado]. [nao verificado]

| Remoção | Linhas saem/entram | Resultado |
|---|---:|---|
| Retirar Desfazer da página e da gaveta | 14/0 na remoção dos botões e consumidores imediatos, mais 3/3 para retirar referências órfãs | Elimina B4. Inclui código anterior à F2 e retira funcionalidade expressa. `painel_campo.html:13`; `_supervisor_gaveta.html:12`; `_supervisores_script.html:145-147,201,446,572-577,609,656-657`; `_supervisores_quadros.html:23`. |
| Retirar apenas a restauração do aviso na volta | 2/0 | Perde o aviso inteiro, inclusive seu texto. B4 da página permanece. `_supervisores_script.html:589,662`. |
| Retirar a releitura depois da recusa | 2/0 retirando a chamada e o consumo de seu resultado | Retira G1, mas também a releitura depois do sucesso. A recusa comum sequer contém instrução de F5. `_supervisores_script.html:203-204`; `app/colaboradores/services/estrutura.py:144`. |
| Impedir fechamento por Escape | 1/0 retirando a chamada comum | Afeta todas as gavetas. Fechamento pelo X e pelo fundo continuam possíveis. `_drawer_generico.html:3,7,95-102`. |
| Retirar somente a segunda releitura automática do supervisor | 8/1, com o encaixe do ramo restante | Elimina a concorrência específica de B3 e B6. Preserva a releitura após Dar e a volta do posto, mas perde a atualização automática da gaveta quando termina uma gravação pendente do posto. `_supervisores_script.html:585-595,754-761`. |

**Corte ainda menor para B5:** desfazer a alteração da volta 2 na linha 224, restaurando a condição anterior baseada no número da abertura. Sai 1 linha, entra 1 linha anteriormente existente na fatia. Preserva a proteção contra outra abertura, elimina o defeito descrito e dispensa alterar o Escape da casa. `_supervisores_script.html:224`; x_6, trecho correspondente a `@@ -192,37 +192,41`. A prova no navegador [nao verificado].

### O que Ronald perderia

- **Desfazer:** x_1 exige literalmente “Depois de gravar, o aviso com Desfazer, como hoje”. O item (7) também o preserva pelas portas atuais. Retirá-lo da página ainda alcança comportamento da BASE protegido pelo corte anterior. `x_1_aval.txt:7,11`; `app/docs/CORTES.md:2217`.
- **Releitura depois da recusa:** x_1 exige que a gaveta seja relida, nomeie os postos mudados e conserve somente as marcas válidas. Aviso e F5 eliminariam essa entrega. `x_1_aval.txt:10`.
- **Fechar durante a gravação:** impedir apenas o fechamento pendente seria uma restrição de interação. Implementá-la corretamente exige mudança no controle de fechamento. `_drawer_generico.html:3,7,88-102`.
- **Eliminar G2:** preserva as exigências literais de releitura da recusa e de retorno do posto, mas reduz a recuperação automática contratada e testada. `x_1_aval.txt:8,10`; `app/core/tests/test_smoke_supervisao_campo.py:1307-1312`.

**Conclusão de R:** há remoções pequenas que eliminam classes específicas. A eliminação conjunta dos quatro bloqueios exclusivamente por remoção de código novo, preservando íntegros os cortes, [nao verificado]. Retirar Desfazer ou a releitura da recusa exige decisão do Ronald. `CLAUDE.md:31-32,195-196`; `x_1_aval.txt:7,10`.

## 5. E — Encerrar pela saída existente

A página única que x_2 manda subir já oferece a gestão de supervisores e postos, Dar, Tirar, Excluir, Desfazer, conta válida, busca por colaborador, equipe, turno e Histórico. `app/docs/CORTES.md:2217`; `app/docs/BACKLOG.md:3063`; `x_2_aval_dos_dois_itens.txt:7`.

Encerrando F2, o administrador deixa de receber:

- A página com exatamente dois quadros e a gestão concentrada na gaveta do supervisor. `x_1_aval.txt:5-6`.
- Dar postos com prévia de carga dentro dessa gaveta e retorno direto do posto para o supervisor. `x_1_aval.txt:7-8`.
- A recuperação da recusa com nomes e marcas reconciliadas dentro da gaveta. `x_1_aval.txt:10`.
- As duas curas explicitamente encomendadas por x_2, referentes ao Histórico durante a gravação e à busca pendente por 250 ms. `x_2_aval_dos_dois_itens.txt:6`.

A saída existente é a própria porta do administrador na F1, com registro do saldo no RELATO e BACKLOG. `CLAUDE.md:270-272,282-283`. Pouso efetivo da F1 em produção [nao verificado]. [nao verificado]

## 6. Decisão e pergunta ao Ronald

A lei recomenda **E na ausência de novo corte**. O teto acabou e a redução integral demonstrável retiraria entregas expressas. `CLAUDE.md:232-234,280-281`. O exemplo da LISTA dependeu de um aceite literal e particular de Ronald. `x_7_corte_vizinho_lista.txt:5-6`.

**Pergunta para o PAREI:**

Ronald, sobraram quatro defeitos de tela, todos com proteção do servidor contra gravação indevida. `app/colaboradores/services/estrutura.py:237-258`.  
(a) Reduzir, autorizando retirar Desfazer da gestão e simplificar a recuperação da gaveta. Custo: perder parte do que você pediu. `x_1_aval.txt:7,10`.  
(b) Encerrar a F2 e conservar a página única. Custo: perder a nova gaveta e as duas curas adicionais. `x_1_aval.txt:5-10`; `x_2_aval_dos_dois_itens.txt:6`.  
Recomendo (b) pela lei vigente e pelo teto esgotado. A opção (a) precisa do seu corte expresso. `CLAUDE.md:195-196,280-281`.

**Verificação:** leitura estática da cópia e dos anexos. HEAD independente, reproduções executadas, suíte, mutantes e produção [nao verificado]. Nenhum arquivo alterado. [nao verificado]

## 27/12 12:54 · sessao a586de9b2235 · CENTRAL-DE-ACAO-LISTA-F3 · verificador · origem=Code

RESUMO: bloqueia 3 | fila 4 | commit 428a8af3e191200c34c931ae896be8552d0146f1 | proximo: corrigir B2 | onde: app/chamados/services/foto_e4b.py:326

## BLOQUEIOS

1. **E4B recusa ato legítimo por concorrência.** A fotografia inclui a tabela inteira de avisos. Uma escrita concorrente de outra pessoa pode aparecer entre as duas fotografias e provocar rollback do ato legítimo. `app/chamados/services/foto_e4b.py:126,167,308-326`.
   - Reprodução proposta: executar `backfill_fio_morto_e4b --aplicar` e, entre as fotografias, abrir chamado de pessoa de outra empresa por `ChamadoColaborador.criar`. A cerca encontra aviso de terceiro e desfaz o dia. `app/chamados/management/commands/backfill_fio_morto_e4b.py:505-565`.
   - RED necessário: duas conexões, exigindo commit do fechamento legítimo e preservação do aviso concorrente. Execução [nao verificado]. [nao verificado]

2. **Ato 12 classificado incorretamente no legado.** Validar pergunta respondida cuja resposta ainda não possui linha na sequência acrescenta RESPOSTA e VALIDACAO juntas. O produtor classifica o conjunto como ato 11. `app/chamados/services/validacao.py:165-180`, `app/chamados/models.py:5032-5040,5381-5385`.
   - RED: validar esse legado pela porta real e exigir aviso 12. Ampliar `app/chamados/tests/test_avisos_resolver_chamados.py:191`. Execução [nao verificado].

3. **Ato 13 incompleto na retratação de duplicata.** `retratar_para_canonica` chama `retratar_duplicata`, que grava por `carimbar_identidade`. O receiver emite ato 12, sem emissão própria do 13. `app/chamados/services/fio.py:1985-2028`, `app/chamados/models.py:3986-4024`, `app/chamados/signals.py:302-306`.
   - RED: ampliar R13 para retratar duplicata pela porta real e exigir aviso 13, além da igualdade da projeção. `app/chamados/tests/test_avisos_resolver_chamados.py:212`. Execução [nao verificado].

## FILA

- B2 — Acrescentar RED de remoção isolada de motivo. A escrita efetiva já tem cobertura pelo sinal. `app/chamados/models.py:2602`, `app/chamados/signals.py:133-139`.
- B2 — Exercitar `validar_lote_classe_a` pela entrada pública, incluindo o legado do bloqueio 2. `app/chamados/services/validacao.py:1208-1290`.
- B2 — Agregar INSERTs dos avisos em lote e eliminar redundância por eventos. `app/chamados/models.py:40-47,4099`.
- B2 — Corrigir associação do traceback ao erro efetivamente registrado. `registrar_engolido` usa `exc_info=True` após a saída do `except` interno, podendo capturar exceção exterior. `app/chamados/services/lista_resolver_lavrada.py:374-386`, `app/core/observ.py:73-82`.

## 1. Atos 1 a 15

| Ato | Cobertura encontrada |
|---|---|
| 1 | Herdado de 4/5, pessoa/dia. `app/ponto/portas/celula.py:1758` |
| 2 | Anotação, retratação, restauração e exclusão no atomic, pessoa/dias. `app/ponto/registro_batida.py:391,416-434,463` |
| 3 | Regeneração, edição, troca, permuta e geração, agregado por pessoa. `app/ponto/portas/celula.py:406,810,1401,1482,1604,1730` |
| 4 | Evento, save e bulk_update de insumos, pessoa/dia. `app/ponto/portas/celula.py:1758,1814,2125` |
| 5 | Nascimento pelas duas portas atômicas, chamado/pessoa. `app/chamados/models.py:1024,1182`, `app/chamados/signals.py:216` |
| 6 | Transição efetiva no atomic, chamado/pessoa. `app/chamados/models.py:340-365` |
| 7 | Arquivo e resgate, chamado/pessoa no mesmo atomic. `app/chamados/services/arquivo.py:173-176,216-218` |
| 8 | Contexto, texto e vínculos no atomic, chamado/pessoa. `app/chamados/services/contexto.py:80,108,133,171`, `app/chamados/services/texto.py:38`, `app/chamados/services/vinculos.py:91,105` |
| 9 | Fechamento, reabertura e remoção de motivo pelo save síncrono. `app/chamados/models.py:2433,2602,2665-2706`, `app/chamados/signals.py:139` |
| 10 | Nascimento, inclusive conversa, chamado/pergunta/pessoa. `app/chamados/models.py:3721,4387`, `app/chamados/signals.py:297` |
| 11 | Escritor comum de decisões, inclusive bulk_create, agregado por pessoa. Ressalva do bloqueio 2. `app/chamados/models.py:5366-5385` |
| 12 | Conferência, decisão e descarimbo em lote. Numeração incompleta conforme bloqueio 2. `app/chamados/services/validacao.py:1178`, `app/chamados/models.py:4144-4152,5383` |
| 13 | Costura coberta, retratação de duplicata incompleta conforme bloqueio 3. `app/chamados/services/fio.py:1253-1263,2028` |
| 14 | Relavra individual, lote e via. `app/chamados/veredito_lavrado.py:251-257,298-301`, `app/chamados/services/relavra_via.py:129-132` |
| 15 | Herdado de nascimento e contexto pelos detectores. `app/ponto/management/commands/detectar_ausencias.py:563,705,777`, `app/ponto/management/commands/processar_alertas_turno.py:335` |

## 2 a 9

2. **D-20:** todas as chamadas examinadas convergem no mesmo produtor. INSERT ordinário e sinal de falha têm savepoints independentes. Erro SQL de emissão isolado conserva utilizável a transação exterior. `app/chamados/services/lista_resolver_lavrada.py:360-386`. Falha do próprio logger permanece [nao verificado].

3. **Atomics:** geração de células passa de gravações individuais para transação por pessoa, prolongando as travas e desfazendo as células anteriores dessa pessoa se houver falha intermediária. O agendamento mensal continua posterior. `app/ponto/portas/celula.py:1687-1733`. Arquivo/resgate incluem save e aviso, mantendo a trilha depois do atomic. `app/chamados/services/arquivo.py:173-177,216-219`.

4. **Batida:** zero escrita nova diretamente em `registrar_batida`. Há custo indireto de julgamento e de anexação de selfie, pois esta atravessa `anotar`. Nenhuma recusa nova por falha SQL isolada do aviso foi encontrada. `app/ponto/registro_batida.py:171-241,391,481`, `app/api/views_core.py:762`, `app/chamados/services/lista_resolver_lavrada.py:371-386`.

5. **Repetição:** emissão comum produz um aviso por EventoCelula, mesmo sendo eventos da mesma pessoa. No lote de insumos, N células de P pessoas produzem P avisos e 3P comandos adicionais, além do atomic exterior. Não existe INSERT agregado de P avisos. `app/ponto/portas/celula.py:1758,2125`, `app/chamados/models.py:40-47`, `app/chamados/services/lista_resolver_lavrada.py:371-373`.

6. **Alcances:** ato 8 emite a pessoa/chamado atuais, sem referências anteriores explícitas. O consumidor expande a pessoa inteira. Ato 13 captura destino, pessoa e dia anteriores e atuais na costura. A porta recusa destino de outro colaborador. `app/chamados/services/vinculos.py:81-105`, `app/chamados/services/lista_resolver_lavrada.py:81-106,439`, `app/chamados/services/fio.py:1253-1263,1323-1329`.

7. **E4B:** verifica pessoa, chamado, pergunta, dia e competência. Aviso de terceiro recebe alcance indeterminado. Aviso sem dia depende do delta de negócio para determinar alcance. Há regressão concorrente no bloqueio 1. `app/chamados/services/foto_e4b.py:153-184,308-326`.

8. **REDs:** o auxiliar exige aviso do ato e igualdade com a fonte viva. Vários cenários deixam `mudou=False`, permitindo igualdade sem alteração real da projeção. R16 prova a cerca com emissão direta, sem demonstrar todos os fechamentos. As duas lacunas declaradas são lacunas de teste das portas, com defeito adicional de numeração no legado identificado acima. `app/chamados/tests/test_avisos_resolver_chamados.py:36-48,155,191,255-285`.

9. **Tetos:** há aumento estrutural de SQL em `_gravar_estado` e na batida que fecha furos. Os tetos continuam fixos e existem testes específicos dessas portas. A queda efetiva e o delta medido estão [nao verificado]. `app/chamados/models.py:365`, `app/ponto/tests/test_selo_chokepoint_escrita.py:124,218,254,343-349,435,509-517`.

## NAO VERIFICADO

HEAD por Git, REDs executados, mutantes, selos, concorrência real, tempos de trava, mediana das 200 batidas e produção [nao verificado]. Leitura restrita à cópia e aos anexos fornecidos. Nenhuma execução de suíte. [nao verificado]

## 27/12 12:51 · sessao 1b66298e8ede · TIPO-ESCALA-EDICAO-SOBRE-TELA-VELHA · construtor · origem=Code

RESUMO: achado | proximo: Code certificar REDs, mutante e suite; opus verificar | onde: app/escala/services/cadastro_tipo.py:396

- **D-1:** restaurado `select_for_update()` sem `no_key`. (`app/escala/services/cadastro_tipo.py:396`)
- **D-2:** comentário explica a espera pela FK do vínculo novo. (`app/escala/services/cadastro_tipo.py:395`)
- **D-3:** teste renomeado e exige SQL com `FOR UPDATE` e sem `NO KEY`. (`app/escala/tests/test_cadastro_tipo_service.py:21-27`)
- **D-4:** teste com duas conexões, sincronização por evento, verificação da trava, regeneração do vínculo e DNA final com horário `13:15`. (`app/escala/tests/test_cadastro_tipo_service.py:144-185`)

**Defeito a plantar — mutante comum aos dois REDs**

Antes:
```python
tipo = TipoEscala.objects.select_for_update().get(pk=tipo.pk)
```

Depois:
```python
tipo = TipoEscala.objects.select_for_update(no_key=True).get(pk=tipo.pk)
```

Falhas esperadas no mutante: D-3 rejeita o SQL enfraquecido e D-4 detecta a ausência de espera pela FK. (`app/escala/tests/test_cadastro_tipo_service.py:27,180`) Execução [nao verificado].

**Conferência:** sintaxe AST e `git diff --check` conferidos nos dois arquivos. Teto respeitado, com 3 linhas de produção e 60 de teste, contando inclusões e exclusões. [nao verificado]

**Pendente:** execução dos REDs, mutante, suíte, concorrência efetiva e impacto em produção [nao verificado]. [nao verificado]

LEI-AKITA: origem=app/escala/services/cadastro_tipo.py:396, testemunha=app/colaboradores/services/vinculo.py:324-373, RED=app/escala/tests/test_cadastro_tipo_service.py:21,146, quem-mais-le=app/escala/services/cadastro_tipo.py:455-485, juizes novos=0, padrao=Single Source of Truth.

_7560 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
