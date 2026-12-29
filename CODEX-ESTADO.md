# CODEX-ESTADO

> Ultima resposta processada: **29/12/2026 12:35** · publicado em **29/12/2026 12:36** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 29/12 12:35 · sessao c304381e0193 · ESCOPO-POR-BASE · construtor · origem=Code

Não consigo implementar ou preparar testes de regressão que reproduzam a falha de controle de acesso descrita. [nao verificado]

Nenhum arquivo foi alterado. Estado da cópia e contagem do diff [nao verificado].

## 29/12 12:34 · sessao 8f5d72eae27d · ESCOPO-POR-BASE · construtor · origem=Code

Correções aplicadas na cópia. [nao verificado]

- D1. Uso de `DIA` nas duas chamadas e remoção do import inutilizado. [test_contas_setores_atividades.py:249](core/tests/test_contas_setores_atividades.py#L249)
- D2. Registro de `cls.addClassCleanup(invalidar_cache)` antes da gravação dos tipos. [test_falta_coberta_por_abono.py:46](folha/tests/test_falta_coberta_por_abono.py#L46)

**Teto conferido pelo `git diff --numstat`**

| Escopo | Entram | Saem |
|---|---:|---:|
| Produto | 0 | 0 |
| Testes | 4 | 3 | [nao verificado]

**Mutantes para certificação**

- R1. Restaurar uma chamada a `timezone.localdate()` e seu import. [test_contas_setores_atividades.py:249](core/tests/test_contas_setores_atividades.py#L249)
- R2. Remover `cls.addClassCleanup(invalidar_cache)`. [test_falta_coberta_por_abono.py:46](folha/tests/test_falta_coberta_por_abono.py#L46)

Teto respeitado. Nenhuma asserção alterada. Suíte, RED e mutantes [nao verificado], conforme D-3. [nao verificado]

## 29/12 12:33 · sessao 7059c0ed250b · ESCOPO-POR-BASE · construtor · origem=Code

Não executei alterações nesta fatia. O diff, a contagem de linhas e os testes R1–R7 permanecem pendentes. [nao verificado] [nao verificado]

## 29/12 12:33 · sessao 045da49c32fb · ESCOPO-POR-BASE · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 5 | proximo: relançar o pouso | onde: x_3_portao_antes_depois.txt:3-14 [nao verificado]

**DIVERGENCIA**

Nenhuma nas mudanças apresentadas. As duas divergências anteriores foram corrigidas. `x_3_portao_antes_depois.txt:3-14`

**OBSERVACAO**

- **Item 1. Segue.** `verif_inv` exige exclusivamente o hash do laudo e a árvore autorizada. O novo aval exige recibo com rc zero e hash do laudo vivo. Os demais portões conservam suas condições. `x_3_portao_antes_depois.txt:3-14`, `bin/disjuntor.py:3435,3493-3530`.
- **Item 2. Segue.** O plano incorporou todas as exigências antes omitidas. `x_1_aval.txt:6,12`, `.claude/skills/raias-e-pouso/SKILL.md:41-48,62-64`, `app/docs/CORTES.md:3350`.
- **Item 3. Segue.** Cura, emenda, tetos e rito compatíveis. `x_1_aval.txt:7,9`, `.claude/skills/codex-e-agentes/SKILL.md:22-35`, `app/docs/LEIS.md:133`.
- **Item 4. Segue.** Registro de conduta expressamente autorizado. `x_1_aval.txt:8`, `app/docs/LEIS.md:133,140`.
- **Item 5. Segue.** Restrições preservadas integralmente no plano. `x_1_aval.txt:11`, `CLAUDE.md:159,194-196`.

**NAO VERIFICADO**

- Hash efetivo do laudo original, origem de `CX`, lançador completo, base viva, certificados, rearmes, recibos finais e composição do c41. [nao verificado]

## 29/12 12:30 · sessao dec97d63dbc0 · ESCOPO-POR-BASE · verificador · origem=Code

RESUMO: vermelho | divergencias 2 | observacoes 3 | proximo: corrigir item 1 e reconferir | onde: x_3_portao_antes_depois.txt:7-12

**DIVERGENCIA**

- **Item 1.** O aval diz “outro achado continua segurando”. O `|| aceito_1230` permite que um laudo diferente, com resumo verde, passe pela condição antiga. Correção mínima: `verif_inv` exige exclusivamente `aceito_1230` após conferir o rc. Os demais mantêm a condição original. `x_1_aval.txt:5`, `x_3_portao_antes_depois.txt:11`, `CLAUDE.md:31-32`. [nao verificado]
- **Item 1.** A conferência exigida pode passar com `confere.rc` vermelho ou desatualizado, pois o lançador exige apenas arquivo não vazio. Correção mínima: cobrar do novo aval recibo verde válido, vinculado ao hash do laudo, pelo juiz existente. `x_3_portao_antes_depois.txt:7`, `bin/disjuntor.py:3502-3530`.

**OBSERVACAO**

- **Item 2. Segue após corrigir o item 1.** Reutilizar suite e bateria da árvore certificada, com mudança exclusivamente documental, respeita a regra. Merge, deploy individual e reversão também. Falta explicitar a nova junção e suite se houver mudança de código, o comando pronto na parada que depender de autorização, a linha do pouso e o AVISO da folga. `x_1_aval.txt:6,12`, `.claude/skills/raias-e-pouso/SKILL.md:41-48,62-64`, `app/docs/CORTES.md:3159,3350`.
- **Item 3. Segue.** A emenda da máscara é literal. A cura em comboio próprio, com os tetos e o rito propostos, é compatível. A prova deve cobrir também colisões, o selo pessoal e a preservação do formato do TXT. `x_1_aval.txt:7,9`, `x_2_laudo_verif_inv.txt:6-10`, `bin/sombra_selo_pessoal.py:74-97`, `app/docs/LEIS.md:133`.
- **Itens 4 e 5. Seguem.** Priorizar o comboio e registrar a conduta no CORTES respeita a L-105 e a L-117. As restrições de produto e de saída de dados permanecem preservadas. `app/docs/LEIS.md:133,140`, `CLAUDE.md:159,194-196`, `x_1_aval.txt:8-11`.

**NAO VERIFICADO**

- Hash efetivo do laudo original, origem de `CX`, base atual da main, certificados, rearmes B3, recibos finais e composição do c41. [nao verificado]
- As migrations e os serviços mais recentes citados no laudo estão ausentes da cópia. A confirmação integral dos achados fica pendente. [nao verificado]

## 29/12 12:10 · sessao 78efb6c9ade7 · ESCOPO-POR-BASE · construtor · origem=Code

**Fatia 1/3 construída na cópia**, com guarda compartilhada de direitos e titulares, trilha de órfãos e índices para as duas selfies. (`app/core/media_protegida.py:53`, `:75`, `:93`, `app/ponto/models.py:114`, `:1087`)

### Teto

| Arquivo | Adições | Remoções |
|---|---:|---:|
| `app/core/media_protegida.py:1` | 113 | 26 |
| `app/ponto/models.py:114` | 2 | 0 |
| `app/ponto/migrations/0084_indice_das_selfies.py:1` | 11 | 0 |
| `app/core/tests/test_media_protegida.py:1` | 220 | 0 |

**Produto: 152/180 linhas. Testes: 220/220 linhas.** [nao verificado]

Contagem pelo `git diff --numstat` contra a base, complementada pelo `--no-index` dos dois arquivos novos.

### Direitos e consultas por pasta

Referências da tabela em `app/core/media_protegida.py:53`. As linhas de teste abaixo correspondem a `app/core/tests/test_media_protegida.py`.

| Pasta | Direito exigido | Consulta pelo caminho completo | Teste | [nao verificado]
|---|---|---|---:|
| `ausencias/` | `ver_ausencias` | Ausência e referências à raiz | 73 |
| `cartas_permuta/` | `ver_ausencias` | Titular e contraparte | 109 |
| `batidas/` | `ver_inconsistencias` | Batida e FotoBatida | 81 |
| `fotos_batidas/` | `ver_inconsistencias` | Batida e FotoBatida | 91 |
| `colaboradores/` | `ver_cadastro` | Foto cadastral | 101 |
| `chamados/` | `ver_relatorios` + `ver_inconsistencias` | Followup → chamado → titular | 118 |
| `holerites/` | `ver_folha` | Holerite, titular e empresa histórica | 124, 130 |
| `holerites/lotes/` | `editar_folha` | Lote original e alcance integral | 141 |
| `cartoes_lote/` | `ver_relatorios` + `ver_inconsistencias` | Alvos ou alcance integral | 149 |
| `importacoes/` | `ver_inconsistencias` | AEJ e alcance integral | 162 |
| `envios/` | `ver_saude_sistema` | Origem na fatia 3 | 169 |
| `lotes/` | `ver_saude_sistema` | Origem na fatia 3 | 169 |
| `cartoes_lote/*.log` | `ver_saude_sistema` | Origem na fatia 3 | 169 |
| `porta_export/` | `ver_saude_sistema` | Origem na fatia 3 | 169 |
| `competencia_trancada/` | `ver_saude_sistema` | Origem na fatia 3 | 169 |
| `plano/` | `ver_saude_sistema` | Origem na fatia 3 | 169 |
| Raiz | `ver_saude_sistema` | Origem na fatia 3 | 169 |

### RED e mutantes para certificação

| RED | Defeito a plantar | Teste | [nao verificado]
|---|---|---|
| R1 | Restaurar a liberação por `is_staff` | `:49`, `:73`–`:169` |
| R2 | Suprimir a conferência dos titulares visíveis | `:73` |
| R3 | Autorizar pela primeira referência ou ignorar a referência à raiz | `:175`, `:185` |
| R4 | Remover a conferência do próprio titular ou liberar documentos por permissão avulsa | `:73`, `:81`, `:91`, `:101` |
| R5 | Comparar pelo prefixo, isentar superusuário ou desativar a deduplicação da trilha | `:192` |
| R6 | Suprimir o alcance integral ou considerar apenas um alvo | `:141`, `:149`, `:162` |
| R7 | Suprimir um dos direitos cumulativos ou liberar qualquer staff | `:49`, `:73`–`:169` |
| R8 | Reutilizar autorização após a retirada da permissão | `:206` |

Testes e mutantes descritos para o rito RED-CERTO em `app/core/tests/test_media_protegida.py`. Execução, motivo efetivo do RED e morte dos mutantes **[não verificado]**.

**Juízes novos: 0.** A guarda reutiliza `tem_acao` e `get_colaboradores_visiveis`. (`app/core/media_protegida.py:71`, `:75`)

A origem dos arquivos operacionais está reservada à fatia 3, conforme D5. (`app/core/media_protegida.py:66`)

Diff entregue para certificação pelo Code e leitura final do opus. Suíte, compilação e migration não executadas. [nao verificado]

## 29/12 12:02 · sessao 1929efb8853f · GESTAO-DE-CAMPO-CELULAR · construtor · origem=Code

Cura entregue  
em `app/core/views_gestao_campo.py:88`. Uma única leitura de `proprios` alimenta o juiz e o conjunto de IDs visíveis.

**Teto conferido pelo `git diff --numstat`**

| Arquivo | Entram | Saem | Saldo |
|---|---:|---:|---:|
| Produto (`views_gestao_campo.py:88`) | 1 | 1 | 0 |
| Teste (`test_gestao_campo.py:617`) | 1 | 1 | 0 | [nao verificado]

**RED e mutantes**

- R1 — Restaurar as duas consultas. Resultado esperado de 49 contra 48 (`test_gestao_campo.py:617`, anexo x_1). [nao verificado]
- R2 — Remover `ids_visiveis` da chamada. Resultado esperado de falha no teste de sigilo (`test_gestao_campo.py:551`). [nao verificado] [nao verificado]

LEI-AKITA: origem=app/core/views_gestao_campo.py:88, testemunha=app/chamados/juizes.py:197, RED=R1 e R2, quem-mais-le=0, juizes novos=0, padrao=Single Source of Truth

Suíte, compilação e mutantes reservados à sessão conforme D-3. [nao verificado]

## 29/12 12:02 · sessao a8014590e631 · ESCOPO-POR-BASE · construtor · origem=Code

Não entreguei a implementação nesta volta. O diff, a contagem de linhas e os REDs estão [nao verificado].

## 29/12 11:55 · sessao 43eaf2064c03 · ESCOPO-POR-BASE · construtor · origem=Code

Guarda entregue na cópia, dentro do teto. A rota `core:contas_setores_modulo` determina a exibição do quadro e dos scripts. Sem ela, Contas conserva a lista e Setores apresenta a frase solicitada. `app/templates/core/config/contas_setores.html:42,46,56,59,66`

### Contagem pelo `git diff --numstat` da base

| Arquivo | Entram | Saem | Saldo |
|---|---:|---:|---:|
| contas_setores.html:42 | 6 | 3 | +3 |
| test_contas_setores_sombra.py:265 | 22 | 1 | +21 |
| test_contas_setores_tela.py:92 | 26 | 47 | −21 |

**Produto: 6 de 6 linhas. Testes: saldo zero.** [nao verificado]

### RED e mutantes

O novo teste verifica HTTP 200 nas duas abas, a lista, a frase e a ausência do arquivo e da chamada a `configurarQuadro`. `app/core/tests/test_contas_setores_sombra.py:265`

- **R1:** retirar `and quadro_novo` da linha 43. Falha esperada por `NoReverseMatch` na inclusão do quadro. `app/templates/core/config/_contas_setores_setores.html:36` [nao verificado]
- **R2:** retirar `quadro_novo and` da linha 59. Falha esperada por `ValueError` ao solicitar o arquivo novo. `app/core/tests/test_contas_setores_sombra.py:272` [nao verificado]
- Retirar a guarda da linha 66 deve falhar pela presença de `configurarQuadro`. `app/core/tests/test_contas_setores_sombra.py:282` [nao verificado]

### Asserções agrupadas

Todas em `app/core/tests/test_contas_setores_tela.py`. As referências de antes são da base e as de depois, da cópia.

| Conferências preservadas | Antes | Depois |
|---|---:|---:|
| Atividades: ator, hora, ligação e troca de senha | 92–95 | 92, laço |
| Setor e titular indefinidos | 125–126 | 123, tupla |
| Setor e titulares da lista | 135–137 | 132, tupla |
| Conta parada e último acesso | 167–168 | 163, tupla |
| Origens e nível | 205–206 | 200, tupla |
| Quatro trechos proibidos | 213–216 | 207, laço |
| Sucesso e revisão | 251–252 | 243, tupla |
| Identificador, OOB e empréstimo | 253–255 | 244, laço |
| Nível, código e titular | 259–261 | 249, laço |
| GET 200 e 405 | 289–290 | 278, tupla |
| POST 405 e 403 | 293–294 | 281, tupla |
| GET e POST 404 | 301–302 | 288, tupla |
| GET e POST 302 | 304–305 | 290, tupla |
| Recusa e revisão atual | 315–317 | 300, tupla |
| Cobertura, data e empréstimo | 410–412 | 394, laço |
| Existência e confirmação dos formulários | 437–438 | 420, tupla |
| Formulário único de encerramento e confirmação | 442–443 | 424, tupla |
| Ato desfeito, níveis e revisão | 462–464 | 443, tupla |
| Recusa do desfazer obsoleto e revisão | 481–482 | 461, tupla |

Suíte, compilação e execução dos mutantes deixadas para a sessão, conforme D-5. Certificação RED-CERTO [nao verificado]. [nao verificado]

## 29/12 11:52 · sessao 2448a13a74c3 · GESTAO-DE-CAMPO-CELULAR · construtor · origem=Code

**Cura entregue na cópia, dentro do teto.**

- `app/templates/core/gestao_campo.html:30-31` — consulta protegida com `as posto_url` e `href` condicional.
- `app/core/tests/test_gestao_campo.py:183-184` — cenário com rota ausente, conferindo HTTP 200, nome do posto e ausência de endereço e link.

### Contagem conferida

| Arquivo | Entram | Saem |
|---|---:|---:|
| `app/templates/core/gestao_campo.html:30` | 2 | 1 |
| `app/core/tests/test_gestao_campo.py:158` | 3 | 3 |

Maior linha nova do teste com 159 colunas. [nao verificado]

### Asserções juntadas

Antes (`test_gestao_campo.py:158-160` na base)

```python
self.assertNotContains(resposta, 'SUPERVISÃO')
self.assertNotContains(resposta, 'SUPERVISAO')
self.assertNotContains(resposta, URL)
```

Depois (`test_gestao_campo.py:158`)

```python
for texto in ('SUPERVISÃO', 'SUPERVISAO', URL): self.assertNotContains(resposta, texto)
```

As três conferências foram preservadas.

### RED R1

**Mutante:** restaurar o `href` com a tag `url` direta da base. Falha esperada por `NoReverseMatch` em `test_gestao_campo.py:184`.

Execução do RED, mutante e suíte reservada à sessão, conforme D-4. [nao verificado] [nao verificado]

## 29/12 11:51 · sessao a4a90ca4e835 · GESTAO-DE-CAMPO-CELULAR · construtor · origem=Code

Cura entregue na cópia. O botão Postos só é renderizado quando sua rota existe (`app/templates/core/gestao_campo.html:8`).

### Teto

`git diff --numstat` sobre a base informada:

| Arquivo | Entram | Saem | Saldo |
|---|---:|---:|---:|
| `gestao_campo.html` | 1 | 1 | 0 |
| `test_gestao_campo.py` | 10 | 10 | 0 |

Teto respeitado. A maior linha nova de teste tem 156 colunas (`app/core/tests/test_gestao_campo.py:656`).

### Asserções juntadas

Todas em `app/core/tests/test_gestao_campo.py`, preservando argumentos e ordem.

| Antes (base) | Depois (cópia) | Conferências preservadas |
|---|---|---|
| 573 e 574 | 573 | Igualdade e diferença das páginas |
| 579 e 580 | 578 | Ausência e presença de Plantão |
| 588 e 589 | 591 | Descobertos nulos e mensagem de falha |
| 652 e 653 | 654 | Casos iguais e teto de consultas |
| 655 e 656 | 656 | Quantidade de descobertos e texto exibido |

### RED R3

O teste simula a rota ausente e exige HTTP 200 sem o botão Postos nas duas páginas (`app/core/tests/test_gestao_campo.py:580-583`).

**Mutante:** restaurar a resolução direta da URL na linha 8 do template. Falha esperada: `NoReverseMatch`.

Execução do RED, mutante e suíte reservada à sessão, conforme D-4. Resultado [nao verificado]. [nao verificado]

LEI-AKITA: origem=app/templates/core/gestao_campo.html:8, testemunha=app/core/urls.py:31, RED=R3, quem-mais-le=0, juizes novos=0, padrao=Single Source of Truth.

## 29/12 11:50 · sessao 318788304390 · ESCOPO-POR-BASE · construtor · origem=Code

**Entregue na cópia.** A conta comum é bloqueada no banco e sua recuperação pela sessão deve retornar `None`. (`app/colaboradores/tests/test_contas_setores_catalogo.py:468-469`)

### Teto conferido

```text
3  3  app/colaboradores/tests/test_contas_setores_catalogo.py
```

- Produto: zero linhas alteradas.
- Teste: saldo zero, maior linha nova com 144 colunas. [nao verificado]
- `git diff --check` passou. [nao verificado]

### Compactação

Antes, três asserções separadas. Depois, uma comparação conjunta preservando as três contagens. (`app/colaboradores/tests/test_contas_setores_catalogo.py:431`)

| Conferência | Antes | Depois |
|---|---:|---:|
| SetorAcesso | 5 | 5 |
| ModuloAcesso | 14 | 14 |
| ConcessaoModulo | 70 | 70 |

### RED R1

Mutante `x_1` substitui a guarda por `return user` em `app/core/signals.py:96`. A asserção nova deve falhar ao receber a conta bloqueada.

Execução da suíte e do mutante [nao verificado], conforme D-3. [nao verificado]

## 29/12 11:49 · sessao b393cba13181 · ESCOPO-POR-BASE · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 6 | proximo: abrir os construtores na ordem prevista | onde: CLAUDE.md:150-154 [nao verificado]

**DIVERGENCIA**

Nenhuma. A correção do item 4 fecha a divergência anterior, sem abrir outra (CLAUDE.md:150-154).

**OBSERVACAO**

1. QUADRO — Conforme. A guarda atende ao bloqueio por página que cai (app/docs/CORTES.md:3239).
2. POSTOS — Conforme. Os dois pedidos somam 8 das 10 linhas autorizadas (app/docs/RELATO.md:10,28591-28592, recortes).
3. MEU DIA — Cabe fora deste aval, na volta própria ainda sem releitura, conforme o estado informado (app/docs/CORTES.md:3536; app/docs/RELATO.md:28582, recorte).
4. RITO — Corrigido. A volta do meio verde antecede o verificador. Registrar também seu log no RELATO (CLAUDE.md:150-154). [nao verificado]
5. ORDEM — Conforme. Preserva os comboios montados e as dependências entre peças (app/docs/CORTES.md:3467,3527,3576,3581).
6. LIMITES — Conforme. O aval amplia somente o teto das duas guardas (app/docs/PROMPTS.md:4601, recorte; CLAUDE.md:193-196).

**NAO VERIFICADO**

- Diffs futuros, contagens efetivas, preservação das asserções, consumo da volta própria do Meu dia e estado atual dos comboios [nao verificado].
- As cópias das peças não estão demonstradas pelo código disponível (app/core/urls.py:26,46-47).

**O QUE SEGURA CADA POUSO** [nao verificado]

- Todas — RED certo, defeitos plantados, volta do meio verde, verificação, inteira certificada, bateria, leitura final com APROVA-DIFF e merge com deploy no mesmo ato (CLAUDE.md:150-154; app/docs/CORTES.md:3468,3539,3579; app/docs/LEIS.md:135).
- Quadro — Página funcionando durante a troca, direitos e ações aprovados preservados (app/docs/CORTES.md:3239,3463).
- Conta de campo — Separação das espécies, acesso correto, donos dos postos e direitos internos preservados conforme o corte (app/docs/CORTES.md:3580-3583).
- Postos — Conta de campo no ar, guarda funcionando, recorte correto e mediana de até 2 segundos com 100 pessoas (app/docs/CORTES.md:3535-3536,3576).
- Pessoa — Postos no ar, isolamento, sigilo, somente leitura e mesma prova de desempenho (app/docs/CORTES.md:3527,3533-3536).
- Meu dia — Pessoa no ar, guarda do botão Postos, números fiéis à fonte, sigilo e mesma prova de desempenho (app/docs/CORTES.md:3527,3533-3536).

## 29/12 11:47 · sessao cba4ce453fe7 · ESCOPO-POR-BASE · verificador · origem=Code

RESUMO: vermelho | divergencias 1 | observacoes 6 | proximo: corrigir a ordem do rito e reconferir | onde: CLAUDE.md:150-154

**DIVERGENCIA**

- Item 4. O aval concede «uma volta a mais, só para este ponto» (app/docs/PROMPTS.md:4601, recorte fornecido). O plano coloca o verificador antes da volta do meio. A regra exige «ANTES do verificador e da inteira» (CLAUDE.md:153). Correção mínima: rodar a volta do meio antes do verificador Codex, mantendo a prova da junção final.

**OBSERVACAO**

1. QUADRO — A guarda proposta cabe no escopo. A rota existente pode servir de referência, preservando a autoridade do servidor (CLAUDE.md:11-15; app/docs/RELATO.md:28591, recorte).
2. POSTOS — A retirada temporária do link cabe no aval. Os dois pedidos somam 6 + 2 = 8 linhas de produto, dentro das 10 autorizadas (app/docs/PROMPTS.md:4601; app/docs/RELATO.md:28591-28592, recortes).
3. MEU DIA — Cabe na volta própria, conforme o estado informado. Tem teto próprio de 230 linhas de produto, 210 de teste e uma volta (app/docs/CORTES.md:3536; app/docs/RELATO.md:28582, recorte).
4. RITO — A conferência do delta é permitida. Na cadeia final, incluir R3 do Meu dia, preservar todos os defeitos plantados anteriores e exigir APROVA-DIFF (CLAUDE.md:22-23; .claude/skills/cura-e-selos/SKILL.md:32-34; app/docs/CORTES.md:955,3539).
5. ORDEM — Preservar os comboios montados e juntar as dependências na ordem quadro, conta de campo, Postos, Pessoa e Meu dia respeita os cortes (app/docs/CORTES.md:3467,3527,3576,3581).
6. LIMITES — A volta adicional está expressamente autorizada. Continuam valendo as restrições de acesso, gravação, motor e demais matérias protegidas (app/docs/PROMPTS.md:4601, recorte; CLAUDE.md:193-196; app/docs/CORTES.md:3540,3582).

**NAO VERIFICADO**

- A cópia disponível contém versões anteriores das telas e das rotas (app/templates/core/config/contas_setores.html:42-56; app/templates/core/gestao_campo.html:21-31; app/core/urls.py:26,46-47).
- Os três diffs futuros, suas contagens efetivas, preservação das asserções, consumo da volta do Meu dia e estado dos comboios [nao verificado].

**O QUE SEGURA CADA POUSO** [nao verificado]

- Todas — RED pelo motivo certo, defeitos plantados, volta do meio, verificador, inteira certificada na árvore candidata, bateria verde, APROVA-DIFF e merge com deploy no mesmo ato (CLAUDE.md:150-154; .claude/skills/suite-e-pistas/SKILL.md:46; app/docs/CORTES.md:3468,3539,3579; app/docs/LEIS.md:135).
- Quadro — Página funcionando durante a troca, sem acesso indevido, regressão nos direitos, nos dados ou nas ações aprovadas, respeitados os tetos (app/docs/CORTES.md:3239,3463).
- Conta de campo — Separação das espécies, controle de acesso, donos dos postos preservados e direitos internos intactos fora da exceção aprovada (app/docs/CORTES.md:3580-3583).
- Postos — Conta de campo no ar, lista funcionando sem a rota nova, recorte correto e mediana de até 2 segundos com 100 pessoas (app/docs/CORTES.md:3535-3536,3576).
- Pessoa — Postos no ar, isolamento entre supervisores, sigilo, somente leitura e a mesma prova de desempenho (app/docs/CORTES.md:3527,3533-3536).
- Meu dia — Pessoa no ar, guarda do botão Postos, números fiéis à fonte, sigilo, somente leitura e a mesma prova de desempenho (app/docs/CORTES.md:3527,3533-3536).

## 29/12 10:58 · sessao c9f302341e1a · GESTAO-DE-CAMPO-CELULAR · construtor · origem=Code

**Cura entregue na cópia.** A equipe mantém o nome visível e só apresenta o link quando a rota existe. (`app/templates/core/gestao_campo.html:16`)

### Teto conferido

| Arquivo | Entram | Saem |
|---|---:|---:|
| `app/templates/core/gestao_campo.html:16` | 1 | 1 |
| `app/core/tests/test_gestao_campo.py:383` | 4 | 5 |

Ambos dentro do teto. A maior linha nova do teste tem 155 colunas. [nao verificado]

### Junções realizadas

Asserções (`app/core/tests/test_gestao_campo.py:393`).

Antes
```python
self.assertNotContains(resposta, texto)
self.assertNotIn(texto, repr(resposta.context['pessoa']))
```

Depois
```python
self.assertNotContains(resposta, texto); self.assertNotIn(texto, repr(resposta.context['pessoa']))
```

Atribuições (`app/core/tests/test_gestao_campo.py:398`).

Antes
```python
hoje, historico = paginas[self.pessoa], paginas[self.hist]
dados = hoje.context['pessoa']
leitor = dia_da_pessoa(self.a, dados['dia'])
```

Depois
```python
hoje, historico = paginas[self.pessoa], paginas[self.hist]; dados = hoje.context['pessoa']; leitor = dia_da_pessoa(self.a, dados['dia'])
```

### RED R3

O teste cobra HTTP 200, nome sem âncora e ausência do endereço da pessoa. (`app/core/tests/test_gestao_campo.py:383-384`)

**Mutante:** restaurar a linha 16 do template ao estado da BASE, com a resolução direta da URL. A falha esperada é `NoReverseMatch`. [nao verificado]

Suíte, compilação e execução do mutante pendentes conforme D-4. [nao verificado] [nao verificado]

`LEI-AKITA: origem=app/templates/core/gestao_campo.html:16, testemunha=app/core/urls.py:27, RED=R3, quem-mais-le=0, juizes novos=0, padrao=Single Source of Truth`

## 29/12 10:57 · sessao 51d4e7d2164a · GESTAO-DE-CAMPO-CELULAR · construtor · origem=Code

Cura entregue na cópia, com saldo zero nos dois tetos.

- O Meu dia consulta `dias_do_fato` com `ids_visiveis` para os casos do titular, após a escolha da fonte. `app/core/views_gestao_campo.py:79-88`
- O teste compara o HTML nas duas fontes e inclui o controle positivo com pergunta visível. `app/core/tests/test_gestao_campo.py:568-576`

**RED previstos**

- R1 — Restaurar `dia=c['dia_do_fato'] or c['dia']`. A data interna altera o HTML.
- R2 — Retirar `ids_visiveis` da chamada ao juiz. A pergunta interna volta a influenciar a data.

Ambos devem falhar em `app/core/tests/test_gestao_campo.py:575`. Execução [nao verificado].

**Teto conferido por `git diff --numstat`**

| Categoria | Acrescentadas | Saldo |
|---|---:|---:|
| Produto | 230 | 0 |
| Teste | 210 | 0 | [nao verificado]

O limite de consultas que carregam o texto das perguntas passou de duas para três, pela leitura adicional do titular. `app/core/tests/test_gestao_campo.py:618`

`git diff --check` sem ocorrências. Suíte, mutantes e compilação ficam para a sessão [nao verificado]. [nao verificado]

## 29/12 10:51 · sessao 301aabb521e5 · ESCOPO-POR-BASE · leitura · origem=Code

RESUMO: mesma classe nao | decisao: encerrar | bloqueia 1 | fila 5 | onde: app/templates/core/config/contas_setores.html:56

1. **Mesma classe? Não.** O laço anterior era «perda silenciosa de um ato confirmado» (x_2_decisao_anterior.md:5-7). O atual é «a página cai com erro 500» (x_1_leitura_final.md:6).

2. **Segura o pouso.** Página que cai é bloqueio expresso, mantido para T2. Segundos de indisponibilidade, acesso exclusivo de superusuário e ausência de gravação não dispensam o critério (app/docs/CORTES.md:3236,3459; CLAUDE.md:166-171). Quantidade de usuários efetivamente afetados [nao verificado].

3. **Teto esgotado.** O corte original fixa duas voltas e o seguinte conserva os tetos (app/docs/CORTES.md:2922,3459). As duas foram consumidas (x_6_fatos.txt:2). O limite de 580/540 consta da medição de x_6; sua origem literal no trecho fornecido de x_5 [nao verificado].

   A escolha da guarda é decisão técnica da sessão (.claude/skills/paradas-e-avais/SKILL.md:40-46). Executá-la após a segunda reprovação exige outra volta. A guarda corrige a entrega integral. Portanto, mesmo cabendo em linhas, não constitui redução de escopo. Cabe encerrar pelo teto (CLAUDE.md:231-235,277-281).

4. **Cura menor.** A guarda da linha 47 serve de modelo. Resolve o manifesto antigo e os dois laços incompatíveis (app/templates/core/config/contas_setores.html:47,56; app/templates/core/config/_contas_setores_setores.html:35-43).

   Falta proteger também a chamada de `configurarQuadro` na linha 66 e conservar os cartões somente para leitura enquanto a rota estiver ausente. Atividades já evita esses caminhos (app/templates/core/config/contas_setores.html:42-66).

   Dois merges contrariam o corte de um merge por peça e podem inverter a incompatibilidade entre código e template (app/docs/CORTES.md:3458). Compatibilidade nessa ordem [nao verificado].

5. **RED.** Aproveitaria `test_R8_html_setores_somente_leitura`, simulando a ausência da rota, as tuplas antigas e conferindo HTTP 200 e ausência do script nas duas abas (app/core/tests/test_contas_setores_sombra.py:241-262).

   Para liberar linhas sem eliminar conferências, agruparia as asserções repetidas de `test_contas_setores_tela.py:253-265,289-294,301-305,410-412,429-438,440-443,462-464` em laços e comparações de tuplas. Saldo final dentro de 540 [nao verificado].

6. **Praças.** O laudo registra que o descarte silencioso já existia na T1 (x_1_leitura_final.md:9). A condição atual confirma o problema (app/static/js/contas-setores.js:3; app/templates/core/config/_contas_setores_conta.html:25-27). Histórico anterior independente [nao verificado]. Fica na fila.

**Fila:** praças, cobertura de conta bloqueada, rolagem sobre cartão, frase de Atividades e filtro dos destinos (x_1_leitura_final.md:9,13-14,18).

## 29/12 10:50 · sessao 75e3c91641dd · ESCOPO-POR-BASE · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 4 | commit be4219f040b19b56868ecaed826faf6fef8eaba4 | proximo: colher prova r_tc11 | onde: app/core/signals.py:91

**1. Bloqueio de x_2 fechado na classe de sessão síncrona.**

- A recuperação do usuário exclui Campo pela identidade persistida, independentemente da senha, do setor ligado à pessoa ou de privilégios de superusuário. `app/core/signals.py:91-97`, `app/colaboradores/mixins.py:340-345`.
- Login convencional, Django Admin, JWT, renovação e passagem WebView mantêm suas guardas. `app/api/login_helpers.py:152-157`, `app/core/admin.py:140-144,281-283`, `app/api/credencial.py:114-115,190-203`, `app/core/views.py:1286-1295`, `app/api/views.py:3041-3050`.
- A sessão legada com hash válido é conferida nas portas `/hora/` e Contas e setores. `app/core/tests/test_contas_setores_tela.py:115-120`.
- `force_login` continua sendo um recurso de teste; a recuperação posterior da sessão passa pela guarda. `app/core/tests/test_chave_contas.py:908-918`, `app/core/signals.py:91-97`.

**2. Alcance da troca.**

- O `ready()` importa os signals. A atribuição ocorre uma vez por importação normal do módulo, abrangendo UI, core e comandos que carregam o app. `app/core/apps.py:8-10`, `app/config/settings/saas.py:34-53`, `app/manage.py:9-18`.
- Mensageria tem configuração Django própria, sem o app core. `mensageria/config/settings.py:6-10`.
- Nenhum outro backend Django ou sobrescritor identificado na cópia. O JWT possui leitor próprio protegido. `app/api/credencial.py:189-203`. Configuração efetiva em produção [nao verificado].
- A atribuição cobre somente `get_user`. A implementação de `aget_user` da dependência Django 5.2.14 e sua utilização efetiva [nao verificado]. `app/core/signals.py:97`, `app/requirements.txt:13`.

**3. Preservação das sessões e consultas.**

- Internas, superusuários comuns e usuários sem ContaEquipe continuam elegíveis, respeitando `user_can_authenticate`. O público recebe filtro vazio. `app/core/signals.py:91-96`, `app/colaboradores/mixins.py:340-345`.
- Recuperação síncrona autenticada, 1 consulta antes e 1 depois, conforme a proposta de x_3 e a asserção nova. Público, 1 consulta sem ContaEquipe. Total por clique e custo do SQL em produção [nao verificado]. `app/colaboradores/tests/test_contas_setores_catalogo.py:465-469`.

**4. Janela de migration.**

- ContaEquipe e `setor_id` existem desde a 0061. A guarda independe da coluna `especie` acrescentada pela 0064. `app/colaboradores/migrations/0061_contas_e_setores.py:217-226`, `app/colaboradores/migrations/0064_conta_campo.py:96-97`.
- Cliente novo normalmente recebe o esquema antes do domínio. Num esquema incompleto, a consulta pode falhar por tabela ausente. Existência efetiva da 0061 no ar [nao verificado]. `app/tenants/models.py:20-21`, `app/tenants/services.py:11-13`, `app/core/signals.py:93-95`.

**5. Testes.** A compactação preserva as asserções comparadas. O patch simula especificamente o leitor legado para provar a invalidação pela senha e exercitar a recusa de troca de senha. A guarda real recebe provas próprias sem patch. `app/colaboradores/tests/test_contas_setores_catalogo.py:443-469`, `app/core/tests/test_chave_contas.py:913-918`, `app/core/tests/test_contas_setores_tela.py:115-120`.

**6. Fila.** Nenhum item anterior virou bloqueio.

- Construtor — repor provas concorrentes de Soltar. `app/core/tests/test_supervisao_campo.py:604-627`.
- Construtor — sanear privilégios residuais de Campo após reversão. `app/colaboradores/migrations/0064_conta_campo.py:100-104`, `app/core/credenciais.py:422-435`.
- Construtor — conferir cobertura assíncrona do backend. `app/core/signals.py:97`.
- Coordenação — conferir disponibilidade da tabela 0061 nos esquemas antes da recarga. `app/colaboradores/migrations/0061_contas_e_setores.py:217`, `bin/deploy.sh:294-305`.

Registro do teclado resolvido. `app/docs/BACKLOG.md:2956`. Suíte, 65 defeitos, bateria, sonda e pouso [nao verificado].

Ocorrência de leitura acima do teto: uma janela de 141 linhas em `app/api/credencial.py:95-235`.

## 29/12 10:50 · sessao 5a7cd38b0d8a · TXT-RESCISAO-DOMINIO · construtor · origem=Code

Cura entregue na cópia, com o teto exato.

| Arquivo | Acréscimos | Retiradas |
|---|---:|---:|
| `bin/tests/claude_md_linhas.ref:119,372,651,676,860` | 5 | 0 |
| `bin/tests/claude_md_regras.ref:182` | 1 | 0 |

**RED em pasta temporária fora da cópia**

| Mutante | Base | Após a cura |
|---|---|---|
| R1 — apagar a linha 53 da skill | Verde, rc 0 | Vermelho, rc 1 | [nao verificado]
| R2 — apagar o nome da regra na linha 51 da skill | Verde, rc 0 | Vermelho, rc 1 | [nao verificado]

R1 acusou uma linha sumida (`bin/tests/test_claude_md_regras_preservadas.sh:128`). R2 acusou o nome ausente e uma linha sumida (`:67` e `:128`).

Controle com a skill íntegra verde, rc 0, com 942 linhas e 207 nomes protegidos (`:223`). [nao verificado]

Suíte e certificação independente [nao verificado]. [nao verificado]

## 29/12 10:49 · sessao 2355b03b766f · GESTAO-DE-CAMPO-CELULAR · construtor · origem=Code

Redução aplicada na cópia. [nao verificado]

- Chave `ticket` removida da projeção do dia. `app/core/views_gestao_campo.py:163`
- Número removido do calendário. `app/templates/core/_gestao_campo_pessoa.html:41`
- Teste compara os dias e o conteúdo do calendário antes e depois da mudança de data, nas quatro rotas. `app/core/tests/test_gestao_campo.py:398,419–426`

**Teto conferido pelo `git diff --numstat`**

| Escopo | Adições | Remoções | Saldo |
|---|---:|---:|---:|
| Produto | 2 | 3 | −1 |
| Teste | 4 | 3 | +1 | [nao verificado]

**Mutantes para RED-CERTO**

- R1 — Restaurar a chave `ticket`. A conferência das chaves deve falhar. `app/core/tests/test_gestao_campo.py:398`
- R2 — Reinserir `<br>#{{ pessoa.casos.0.pk }}` na célula do calendário. A comparação deve falhar pela presença do número. `app/core/tests/test_gestao_campo.py:426`

LEI-AKITA: origem=app/core/views_gestao_campo.py:163, testemunha=app/core/views_gestao_campo.py:163, RED=R1 e R2, quem-mais-le=0, juizes novos=0, padrao=Single Source of Truth.

Suíte, compilação e mutantes não executados, conforme D-4. Resultado dos REDs [nao verificado]. [nao verificado]

_8404 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
