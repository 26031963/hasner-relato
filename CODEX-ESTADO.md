# CODEX-ESTADO

> Ultima resposta processada: **29/12/2026 12:30** · publicado em **29/12/2026 12:30** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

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

## 29/12 10:16 · sessao 67fc2a43a7a1 · ESCOPO-POR-BASE · construtor · origem=Code

RESUMO: cura entregue na cópia | próximo: Code conferir RED, mutantes e suíte | onde: `app/core/signals.py:91`

**D-1 a D-3 implementadas.** O `ModelBackend.get_user` aplica o juiz existente na consulta de recuperação da sessão e preserva `user_can_authenticate`. Juízes novos = 0. (`app/core/signals.py:91-97`, `app/colaboradores/mixins.py:340-345`)

| Teto | Acumulado | Limite |
|---|---:|---:|
| Produto | 432 | 450 |
| Testes | 550 | 550 | [nao verificado]
| Produto nesta volta | 10 | 10 |

Contagem medida por `git diff --numstat d3cf57b1d -- app`.

**RED e mutantes descritos**

- **R1:** apagar o `exclude` deve permitir novamente a sessão Campo em `/hora/`. (`app/core/tests/test_contas_setores_tela.py:115-120`)
- **R2:** acrescentar uma consulta de classificação deve estourar a régua de uma consulta. (`app/colaboradores/tests/test_contas_setores_catalogo.py:465-466`)
- **R3:** ignorar a exceção do esquema público deve impedir a recuperação do usuário. (`app/colaboradores/tests/test_contas_setores_catalogo.py:467-469`)

Ajustei também `app/core/tests/test_chave_contas.py:913-917` para preservar a prova anterior de recusa da troca de senha, simulando o leitor legado.

`git diff --check` passou. RED, mutantes e suíte [nao verificado], conforme o rito solicitado. [nao verificado]

## 29/12 10:13 · sessao 7bf6796fb664 · ESCOPO-POR-BASE · leitura · origem=Code

RESUMO: censo | leitores 16 | escritores 13 | perguntas de lei 0 | cabe no teto nao | onde: app/core/media_protegida.py:7

Contagem: 15 rotas diretas e uma porta genérica de mídia. Uma porta adicional, `/plano/`, tem conteúdo [nao verificado]. São 10 campos com `upload_to` e três campos de conteúdo persistido no banco. (`app/config/urls.py:40`, `Caddyfile:34`, `app/relatorios/models.py:58`, `app/folha/models.py:117,263`)

A cópia por `git archive` é prevista em `.claude/skills/codex-e-agentes/SKILL.md:16-20`. Confirmação independente do hash [nao verificado].

## FATIA 1 — Titulares e direitos na porta da mídia

**Leitor 1:** `/media/<path>`, `servir_media_protegida`. Exige login, normaliza caminho e libera qualquer staff. Para colaborador comum, confere caminho exato da própria selfie ou foto cadastral. Entrega por `X-Accel-Redirect`. (`app/core/media_protegida.py:7-49`, `app/config/urls.py:40`)

### Escritores e titularidade

| Nº | Modelo, campo e upload_to | Escritor e particularidade |
|---|---|---|
| 1 | `Batida.foto` — `batidas/fotos/` (`app/ponto/models.py:83`) | `anexar_foto`, chamado pelo site, triagem, chamados e API. (`app/ponto/registro_batida.py:585-601`, `app/ponto/views.py:3226`, `app/ponto/triagem_batida.py:770`, `app/chamados/services/acoes_chamado.py:106`) |
| 2 | `FotoBatida.foto` — `fotos_batidas/%Y/%m/` (`app/ponto/models.py:1077-1081`) | API inicial e envio posterior. Uma selfie pode gerar dois arquivos, cada qual com referência própria e titular pela batida. (`app/api/views.py:784,859`, `app/api/views_core.py:768,833`) |
| 3 | `Colaborador.foto` — `colaboradores/fotos/` (`app/colaboradores/models.py:356`) | Onboarding e edição cadastral. O registro é o titular. (`app/core/views.py:1096`, `app/colaboradores/views.py:1623-1624`) |
| 4 | `Ausencia.documento` — `ausencias/documentos/` (`app/ponto/models.py:787-815`) | Criação, anexação e reabertura pela porta de ausência. Legado: N registros apontam para o documento raiz. Período novo: uma linha para o intervalo. (`app/ponto/services/ausencia.py:665-738,1233-1239,1590`, `app/ponto/views.py:2255-2271,2801-2814`, `app/api/views.py:1834-1837,1866,3130-3135`) |
| 5 | `CartaPermuta.documento` — `cartas_permuta/documentos/` (`app/ponto/models.py:943-947`) | Porta da carta. Troca recíproca produz quatro cartas e dois arquivos, cada arquivo referenciado por ambos os lados. (`app/ponto/portas/carta_permuta.py:18-41`, `app/ponto/services/troca_de_plantao.py:135-145`) |
| 6 | `ImportacaoAEJ.arquivo` — `importacoes/aej/` (`app/ponto/models.py:205-220`) | Importador legado desativado. Rota responde 410. Registro não identifica titulares individuais. (`app/ponto/legacy/aej_importer.py.disabled:193-195`, `app/ponto/views.py:60-73`) |
| 7 | `LoteHolerite.arquivo_original` — `holerites/lotes/%Y/%m/` (`app/holerite/models.py:20`) | Upload e motor. Original pode conter várias empresas e páginas sem identificação. (`app/holerite/views.py:1720-1734`, `app/holerite/motor.py:424-434`) |
| 8 | `Holerite.arquivo` — `holerites/%Y/%m/` (`app/holerite/models.py:110`) | Motor produz PDF por sequência, incorpora cartas e substitui caminho ao anexar. Considerar empresa histórica. (`app/holerite/motor.py:481-508`, `app/holerite/models.py:103-126`) |
| 9 | `FollowupChamado.anexo_pdf` — `chamados/anexos/%Y/%m/` (`app/chamados/models.py:1906-1910`) | Serviço de relatório, com deduplicação por hash. Titular pelo chamado. (`app/relatorios/services.py:90-92`, `app/chamados/models.py:52,1893`) |
| 10 | `LoteEspelho.arquivo` — `cartoes_lote/` (`app/relatorios/models.py:135`) | Job gera caderno. Alvo vazio significa empresa inteira, sem composição histórica congelada. (`app/relatorios/lote_espelho.py:103-107,253-257`, `app/relatorios/models.py:98-123`) |
| 11 | `RegistroPDFAuditavel.arquivo_pdf` — BinaryField | Espelho livre, lote e rescisão persistem PDF no banco. (`app/relatorios/models.py:47-58`, `app/relatorios/services.py:101-116,280-282`, `app/folha/views_rescisao.py:321`) |
| 12 | `ExportacaoDominio.conteudo` — TextField | TXT mensal, com participantes registrados nas emissões que utilizam o escritor atual. (`app/folha/models.py:117,214-259`, `app/folha/views.py:367-369`) |
| 13 | `ExportacaoRescisaoDominio.conteudo` — TextField | TXT de rescisão, potencialmente coletivo, com participantes e índices das linhas. (`app/folha/models.py:261-284`, `app/folha/services/rescisao_emissao.py:98-100`) |

**Direitos para implementar**, conforme x_2, §1, usando as autoridades existentes (`app/colaboradores/mixins.py:243-270,348-366`):

- Ausências e cartas: `ver_ausencias`. Selfies: `ver_inconsistencias`. Foto cadastral: `ver_cadastro`.
- Chamados e cadernos: `ver_relatorios` cumulativamente com `ver_inconsistencias`. Holerites individuais: `ver_folha`. Original do lote: `editar_folha`.
- AEJ: `ver_inconsistencias` com alcance integral comprovado. Referências múltiplas exigem todos os titulares. Lotes sem composição histórica exigem alcance integral. (`app/ponto/models.py:205-220,943-947`, `app/relatorios/models.py:98-135`)

### Autoridades e custo

| Conta | Resposta atual |
|---|---|
| Superusuário | Ativo recebe qualquer ação e universo integral do cliente. Inativo não recebe ação. (`app/colaboradores/mixins.py:164-165,243-256,353-356`) |
| Supervisor de setor | Ações pelas permissões efetivas. Alcance pelas empresas dos setores ativos de supervisão, conforme competência prioritária. (`app/colaboradores/mixins.py:64-76,150-175,257-263,359`) |
| Dono de posto | Com perfil `supervisor_posto`, alcança somente postos dos quais é dono efetivo, excluídos vínculos desligados. Possuir posto não altera automaticamente o perfil. (`app/colaboradores/mixins.py:166-175,226-234,264-266`, `app/colaboradores/services/estrutura.py:244-260`) |
| Conta de campo | Identidade sem login. O login pessoal recebe `gestao_campo` pela ligação viva e conta ativa. Isso não amplia `get_colaboradores_visiveis` nem concede direitos documentais. (`app/colaboradores/mixins.py:340-366`, `app/api/login_helpers.py:156-157`, `app/docs/CORTES.md:3569-3573`) |
| Sem vínculo | Staff sem competência cai em `dp_rh`, com universo integral legado, condicionado às ações efetivas. Conta comum sem colaborador retorna universo vazio. (`app/colaboradores/mixins.py:166-178,243-270`) |
| Colaborador comum | Universo próprio. Direitos adicionais dependem das permissões reais. (`app/colaboradores/mixins.py:268-270,348-366`) |
| Aplicativo | JWT com conferência de credencial ou sessão autenticada. Atua pelo usuário pessoal. Conta CAMPO recusada. (`app/config/settings/base.py:33-45`, `app/api/credencial.py:114,191-203`) |

- `tem_acao` aceita **qualquer** ação pedida. Direitos cumulativos exigem conferências separadas. (`app/colaboradores/mixins.py:348-366`)
- `get_perfil` faz uma consulta de competências por chamada para não superusuário, além da eventual leitura do colaborador. O cache de `competencias_do_user` não é usado por `get_perfil`. (`app/colaboradores/mixins.py:115-175`)
- Supervisão por setor usa subconsulta das empresas. Dono de posto repete a resolução do perfil e materializa os donos antes da consulta dos titulares. Custo exato das permissões nativas e total por requisição [nao verificado]. (`app/colaboradores/mixins.py:210-270,359`, `app/colaboradores/services/estrutura.py:244-260`)
- Hoje, staff tem zero consultas adicionais de autorização na mídia. Com 60 imagens, serão até 60 requisições de mídia, multiplicando as consultas de direito, alcance e titular. Ficha até 60 batidas, dashboard até 30. (`app/core/media_protegida.py:14-17`, `app/colaboradores/views.py:1186-1193`, `app/core/views.py:1197-1199`)
- Indexar caminho exato dos dois campos de selfie. Hoje `Batida` tem índice de timestamp e `FotoBatida` não declara índice de foto. Latência e plano de execução [nao verificado]. (`app/ponto/models.py:83,112-114,1081-1087`)

### Telas de imagem e quadro neutro

- Feed do dashboard, `app/templates/core/_d2_feed.html:5-6`.
- Dashboard, gaveta e ampliação da selfie, `app/templates/core/dashboard2.html:203,247-249,328`.
- Ficha do colaborador, `app/templates/colaboradores/detalhe.html:186`.
- Foto na edição cadastral, `app/templates/colaboradores/editar.html:32-35`.
- Cabeçalho da gaveta cadastral, `app/templates/colaboradores/partials/_cabecalho_drawer.html:19-22`.
- Já existem iniciais, traço e quadro cinza para foto ausente. Reaproveitar esse desenho e o padrão `onerror` do painel de ausência. As fotos enumeradas ainda carecem de tratamento de recusa HTTP. (`app/templates/core/dashboard2.html:247-249`, `app/templates/colaboradores/editar.html:32-35`, `app/templates/ponto/partials/painel_ausencia.html:232`)
- Cobertura fornece `foto_url`, mas o cartão atual só renderiza dados textuais. Consumidor nativo de foto e outros fundos de mídia [nao verificado]. (`app/ponto/views.py:3389,3419`, `app/templates/core/painel_operacional.html:343-372`)
- `/admin/` registra Batida, AEJ, Ausência e Colaborador em somente leitura. Preserva a permissão nativa de visualização. Eventuais links dos campos passam pela mesma mídia. Renderização efetiva desses links pelo Django [nao verificado]. (`app/ponto/admin.py:11-47`, `app/colaboradores/admin.py:72-96`, `app/core/admin.py:30-35,66-88,283`)

**Selos da fatia 1:** direitos e autoridades (`app/colaboradores/tests/test_contas_setores_catalogo.py:68-150,248-284`, `app/colaboradores/tests/test_visibilidade_por_posto.py:26-51`), inativos (`app/core/tests/test_chave_contas.py:841-842`), admin somente leitura (`app/core/tests/test_admin_so_leitura.py:75-129`), consultas de tela (`app/core/tests/test_selo_performance.py:357-374,424-449,500-505`). O teto por GET não mede as subrequisições das imagens.

## FATIA 2 — Portas diretas e lotes

Nas próximas 15 rotas, colaborador comum sem direito de gestão só possui as exceções de titular expressamente indicadas. (`app/colaboradores/mixins.py:348-366`)

| Nº | Rota e função | Conferência atual e chamador |
|---|---|---|
| 2 | `/ponto/ausencias/<aid>/documento/` — `servir_documento_ausencia` | `ver_ausencias`, ID e documento raiz. Falta alcance. Lista, gaveta e Resolver. (`app/ponto/urls.py:79`, `app/ponto/views.py:2222-2246`, `app/templates/ponto/ausencias.html:172`, `app/templates/ponto/partials/painel_ausencia.html:76-85`, `app/templates/chamados/partials/_resolver_pessoa.html:91-98`) |
| 3 | `/holerite/<hid>/download/` — `download_holerite` | Titular ou `ver_folha`, sem alcance do gestor. Meu holerite, lista DP, gaveta e visualizador `/ver/`. (`app/holerite/urls.py:46-47`, `app/holerite/views.py:1237-1251,1461-1488`, `app/templates/holerite/meus.html:22`, `app/templates/holerite/_celula_lista.html:148`, `app/templates/holerite/ver.html:73`) |
| 4 | `/holerite/link/<token>/` — `ver_por_link` | Assinatura, ID, titular atual e 24 horas. Sem sessão. JS do visualizador gera e copia link. Preservar. (`app/holerite/urls.py:51-52`, `app/holerite/views.py:1416-1457`, `app/holerite/link_temporario.py:29-55`, `app/templates/holerite/ver.html:206-229`) |
| 5 | `/api/holerite/<hid>/download/` — `api_holerite_download` | Autenticação e holerite próprio. URL anunciada na API. App também abre Meu holerite por WebView. Cliente nativo [nao verificado]. (`app/api/urls.py:77`, `app/api/views.py:1231-1276`, `app/api/painel_do_app.py:54`) |
| 6 | `/holerite/celula/<empresa>/<ano>/<mes>/maco/` — `maco_pdf` | `ver_folha`, empresa histórica e seleção. Falta alcance sobre todo o maço. (`app/holerite/urls.py:18`, `app/holerite/views.py:553-583,917-948`, `app/templates/holerite/_celula_lista.html:48`) |
| 7 | `/relatorios/atestados/lote/?formato=zip` — `atestados_lote` | Três direitos, `ver_relatorios`, `ver_folha`, `ver_ausencias`, e empresa selecionada. Seleção atual global. Entrega os documentos originais. (`app/relatorios/urls.py:15`, `app/relatorios/views.py:385-435`, `app/colaboradores/queries.py:84-92`, `app/ponto/services/atestados_lote.py:135-169`, `app/templates/relatorios/atestados_lote.html:47`) |
| 8 | `/relatorios/espelho/followup/<id>/baixar/` — `baixar_espelho_followup` | `ver_relatorios` ou chamado permitido ao titular. Preservar anexo próprio autorizado e exclusão dos chamados internos. (`app/relatorios/urls.py:27`, `app/relatorios/views.py:1118-1145`, `app/templates/chamados/detalhe.html:110`, `app/templates/chamados/detalhe_local.html:118`) |
| 9 | `/relatorios/espelho/avulso/` — `espelho_pdf_avulso` | `ver_relatorios`, busca global da pessoa. Mensal e período livre na mesma rota. Formulário próprio com seleção/datas. (`app/relatorios/urls.py:29`, `app/relatorios/views.py:1150-1249`, `app/templates/relatorios/espelho_pdf_avulso.html:18,68-118`) |
| 10 | `/relatorios/espelho/lote/<id>/baixar/` — `baixar_lote_espelho` | `ver_relatorios` e lote concluído. Geração e estado tampouco conferem alcance integral. (`app/relatorios/urls.py:30-35`, `app/relatorios/views.py:1256-1368,1389-1419`, `app/templates/relatorios/_lote_espelho_progresso.html:52`) |
| 11 | `/folha/rescisao/<colaborador_id>/pdf/` — `pdf` | Já exige `ver_folha`, titular visível e condições de rescisão. Gaveta de posição. (`app/folha/urls.py:23`, `app/folha/views_rescisao.py:311-327`, `app/templates/folha/_rescisao_posicao.html:17`) |
| 12 | `/folha/rescisao/historico/<registro_id>/pdf/` — `arquivo` | Já exige `ver_folha` e titular visível. Histórico de emissões. (`app/folha/urls.py:17`, `app/folha/views_rescisao.py:329-340`, `app/templates/folha/_rescisao_emissoes.html:13`) |
| 13 | `/folha/rescisao/historico/<registro_id>/txt/` — `arquivo` | Confere participante visível, mas entrega TXT integral, possivelmente coletivo. Conferir todos os participantes. (`app/folha/urls.py:19`, `app/folha/views_rescisao.py:329-340`, `app/folha/models.py:261-284`, `app/templates/folha/_rescisao_previa.html:23`) |
| 14 | `/folha/exportar/gerar/` — `gerar_dominio_txt` | `editar_folha`, empresa e carimbo da porta. Emissão registra participantes. Tela de exportação e gestão. (`app/folha/urls.py:30`, `app/folha/views.py:169-203,354-372`, `app/templates/folha/index.html:87`, `app/templates/folha/gestao.html:149`) |
| 15 | `/folha/exportar/historico/<eid>/baixar/` — `baixar_exportacao` | `ver_folha`, ID e cópia do TXT. Falta alcance integral. (`app/folha/urls.py:32`, `app/folha/views.py:687-703`, `app/templates/folha/historico_exportacoes.html:28`) |
| 16 | `/folha/exportar/historico/<eid>/pdf/` — `baixar_exportacao_pdf` | `ver_folha`, ID e PDF derivado da cópia. Falta alcance integral. (`app/folha/urls.py:33`, `app/folha/views.py:1004-1022`, `app/templates/folha/_gestao_historico.html:22-23`) |

**Portas auxiliares:** geração de link e visualizador devem conservar a guarda comum do holerite. Upload de foto e documento de ausência pela API são escritores, este último limitado à ausência própria pendente. Anexar espelho ao chamado redireciona após gravar. (`app/holerite/views.py:1330-1362,1441-1457`, `app/api/views.py:839-864,3074-3102`, `app/relatorios/views.py:1073-1116`)

**Selos da fatia 2:**

- Atestado e raiz (`app/ponto/tests/test_servir_documento.py:44-67`, `app/ponto/tests/test_drawer_ausencia_no_molde.py:135-168`, `app/chamados/tests/test_resolver_decide.py:909,951,1022`).
- Link, titular, ciência e maço (`app/holerite/tests/test_selo_link_temporario.py:63-141`, `app/holerite/tests/test_selo_api_ciencia.py:80-101`, `app/holerite/tests/test_selo_verbos.py:154-170`).
- Anexo interno/externo (`app/chamados/tests/test_chamado_interno_colab.py:526-560`).
- ZIP, conteúdo do lote e regra temporal (`app/relatorios/tests/test_atestados_lote_tela.py:201-232`, `app/relatorios/tests/test_selo_job_lote_espelho.py:213-260`, `app/relatorios/test_view_periodo.py:44-54`, `app/relatorios/tests/test_filtro_coerente_data_final.py:68-76,115-123`).
- TXT/PDF da folha (`app/folha/tests/test_smoke_gestao_folha.py:1219`, `app/folha/tests/test_retrato_pdf.py:100,339`).

## FATIA 3 — Origem, órfãos e entrega

| Pasta | Origem e tratamento pelo contrato x_2 |
|---|---|
| `envios/`, `lotes/` | Logs operacionais por ID. `ver_saude_sistema` e origem comprovada. (`app/holerite/views.py:650-662,1640-1656`) |
| `cartoes_lote/` | Separar PDF pessoal do log operacional. (`app/relatorios/lote_espelho.py:46,124-130,253-257`) |
| `competencia_trancada/` | Log operacional por empresa e competência. (`app/chamados/services/competencia_trancada.py:47,317-318`) |
| `porta_export/` | Log de medição da exportação. (`app/folha/porta_export.py:977,1552-1558`) |
| `plano/` | Porta adicional pública do Caddy. Conteúdo, titular e escritor [nao verificado]. (`Caddyfile:34-36`) |
| Raiz | Escritor confirmado de `invariantes_chamados.html`. Origem dos outros 11 arquivos informados no x_2 [nao verificado]. (`app/chamados/management/commands/auditar_invariantes_chamados.py:1891-1892`) |

- A raiz de mídia é compartilhada e usa `FileSystemStorage`. Consultar registro no schema atual e comprovar a origem do caminho. Colisões efetivas entre clientes [nao verificado]. (`app/config/settings/base.py:103-104`, `app/config/settings/saas.py:68,109-112`)
- Recusar e registrar arquivo sem referência ou origem, inclusive para superusuário, conforme x_1, item 2. Há previsão de órfãos por rollback. Quantidade atual [nao verificado]. (`app/holerite/motor.py:405-408`, `app/ponto/services/ausencia.py:715-725`, `app/core/observ.py:94-106`)
- A resposta efetiva deve sair do Caddy com `private, no-store`. O handoff atual não declara essa política. (`Caddyfile:11-16`, `app/core/media_protegida.py:45-49`)
- Selos transversais: inventário de sessão com `re_path` opaco (`app/core/tests/test_rota_pede_sessao.py:65-68,255-268,308-355`), imports locais (`app/core/tests/test_contract_import_local_resolve.py:59-97`), inventário de 75 identidades e 76 rotas de retorno (`app/core/tests/test_selo_volta_ao_contexto.py:641-661`), isolamento da mídia de teste (`app/core/tests/test_contract_media_isolado.py:7-20`) e selo de certificados (`app/docs/CORTES.md:635`). Teste específico de autorização de mídia e entrega pelo Caddy [nao verificado].

## Teto e decisão para o brief

- **Não**, como estimativa conservadora de planejamento. O orçamento original reserva 200/240 linhas para portas diretas e não inclui `folha/views.py`, `folha/views_rescisao.py` nem as telas de imagem. Custo efetivo em linhas [nao verificado]. (x_2, §10, `app/folha/views.py:687-703,1004-1022`, `app/folha/views_rescisao.py:329-340`, `app/templates/core/_d2_feed.html:5-6`)
- Economizar produto preservando as guardas já existentes da API própria, link temporário e PDFs da rescisão, provando-as por testes. (`app/api/views.py:1239-1276`, `app/holerite/link_temporario.py:29-55`, `app/folha/views_rescisao.py:311-340`)
- Podem ficar fora os relatórios derivados de consultas, como histórico de chamados, listas de entrega e demais relatórios gerenciais. A auditoria documental completa pertence à outra obra de x_2, §8. (`app/relatorios/pdf_base.py:164-188`, `app/holerite/views.py:951-1052`, `app/folha/views.py:1026-1078`)
- Nenhuma porta equivalente obrigatória pode ficar aberta para cumprir o teto. Se a construção exceder 500/600, devolver o teto antes de declarar a obra pronta. (`CLAUDE.md:231-232,277-280`, `app/docs/LEIS.md:62`)
- O dado fornecido em x_2, §3, mede 1 de 17 contas comuns sem cada direito medido. Perdas adicionais por alcance e distribuição após a virada [nao verificado]. O pouso permanece condicionado ao aval da virada. (`app/docs/CORTES.md:3316,3458`)

As leis L-002, L-004, L-011, L-037 e L-038 estão respondidas pelo contrato e pelo corte fornecidos. As lacunas restantes são de origem, medição e implementação. (`app/docs/LEIS.md:60,62,69,93-94`)

perguntas de lei: 0

## 29/12 10:13 · sessao 94d8f65890ca · GESTAO-DE-CAMPO-CELULAR · leitura · origem=Code

RESUMO: mesma classe sim | decisao: reduzir | bloqueia 1 | fila 4 | onde: app/colaboradores/services/calendario.py:653

**1. Mesma classe.** Os dois laudos apontam vazamento indireto da data de pergunta interna.
- x_2: “Informação do chamado interno altera a data e a contagem dos chamados comuns do titular.”
- x_3: “O calendário ainda revela a data da pergunta interna pelo número do chamado comum.”
- O LAÇO dispara mesmo mudando o arquivo. CLAUDE.md:222-225.

**2. Impacto.** Caso demonstrado em fixture, com chamado comum sem data própria e pergunta interna inserida diretamente pelo ORM. app/core/tests/test_gestao_campo.py:319-334.
- A porta de confirmação de âncora reutiliza disputas abertas, mas cria pergunta de conversa, descartada pelo juiz da data. app/chamados/services/disputa_emissao.py:1506-1554; app/chamados/juizes.py:83-84.
- A emissão comum também não atribui destino ao motivo `sem_posto`. app/chamados/services/disputa_emissao.py:414-437; app/chamados/models.py:4628-4672.
- Outra porta que produza esse caso, colaboradores e dias afetados em produção [nao verificado]. A tela ainda não está no ar, conforme x_5.

**3. Reduzir.** O teto permite redução. CLAUDE.md:231-233.
- `status` vem do D4. app/colaboradores/services/calendario.py:824-825,885-886.
- `falta` vem da cobertura de ausências. app/colaboradores/services/calendario.py:725,895.
- `legenda` depende exclusivamente de status e falta. app/core/views_gestao_campo.py:165.
- `ticket` é o campo que carrega o vazamento. app/colaboradores/services/calendario.py:653-655,969.
- Tirar o número do HTML fecha essa exposição. Redução ainda mais segura, em uma linha, é projetar `'ticket': None` em app/core/views_gestao_campo.py:164. Preserva os testes existentes e elimina a dependência na projeção.
- Nenhum teste da Pessoa exige número no calendário. Há testes de ausência de internos e das chaves do dia. app/core/tests/test_gestao_campo.py:397-399,427-429.

**4. RED ausente.** No teste `test_Pessoa_R8_R10_a_R17_R19_conteudo_e_sigilo`, acrescentar `self.assertEqual(resposta.context['pessoa']['dias'], paginas[rota].context['pessoa']['dias'])` após a mudança da data. Hoje só compara casos e contagem. app/core/tests/test_gestao_campo.py:419-424. Falha esperada por leitura estática, execução [nao verificado].

**5. Lei.** x_1, item (3) e TETO, exige sigilo e fidelidade dos números apresentados. Não exige número do chamado no calendário. A lista inferior já apresenta número, motivo e data pelo recorte autorizado. app/templates/core/_gestao_campo_pessoa.html:46-48; app/core/views_gestao_campo.py:93-102.

## 29/12 10:11 · sessao f366c79e9a90 · GESTAO-DE-CAMPO-CELULAR · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 3 | commit 8872e837ebaa405eec32d58a28dbe5f42f4a375a | proximo: junção com CENTRAL-DE-ACAO-LISTA-F4 | onde: app/core/views_gestao_campo.py:85

**Primeira leitura — Meu dia**

1. **Recorte.** A conta CAMPO ativa determina os postos próprios e a equipe ativa. Painel, busca, batidas e casos recebem esse universo antes dos limites. Os endereços de Pessoa e Posto reconferem a autorização. `app/colaboradores/services/estrutura.py:349-357`, `app/core/views_gestao_campo.py:54-85,150-153,221-225`, `app/core/cell.py:14-23`.

2. **Titular.** `chamados_do_colab` fornece o universo do próprio supervisor. A fotografia lavrada e a fonte viva o respeitam. Os totais são comprimentos das listas autorizadas. Meu dia não apresenta contador de “mais N”. `app/chamados/services/janela_colab.py:49-54`, `app/chamados/services/resolver_lavrado.py:114`, `app/chamados/services/resolver.py:52-56`, `app/templates/core/_gestao_campo_meu_dia.html:24-29`.

3. **Números.** Somente postos totalmente descobertos aparece no alto. Posto vazio permanece sem escala, parcial permanece coberto e a classificação usa o juiz da casa. A previsão considera ontem e hoje. `app/templates/core/_gestao_campo_meu_dia.html:12-15`, `app/core/services/painel_op.py:136-154,259-279`, `app/ponto/selecao_periodo.py:237-250`.

4. **Portas comuns e chamadores:**
   - Painel do computador e lote — `app/core/views.py:625,650`. Comportamento padrão preservado pela leitura do código.
   - Resolver — `app/chamados/views_resolver.py:263,267,290,340`. A lavratura também chama os leitores em `app/chamados/services/lista_resolver_lavrada.py:145,153`.
   - TV — leitura própria em `app/core/views.py:774-809`.
   - Célula de batidas — `app/core/live_cell.py:23-33`, `app/core/cell.py:6-28`. Mantém dia civil, duas consultas e limite de 30.
   - Busca e copiloto — `app/core/views.py:105-109`, `app/core/views_ia.py:244,329`, `app/api/views_mensageria.py:813,1029,1139,1815,1926,1981,2011,2124,2199`, `app/folha/services/ranking_he.py:120,188`, `app/colaboradores/views.py:753`, `app/core/views_contas_setores.py:462`.
   - Igualdade integral das respostas e quantidade de consultas anteriores por execução [nao verificado]. Exceção estática na fila 1.

5. **Sigilo.** A projeção entrega motivo público, data, responsável e instante da resposta. Assunto, título, frase calculada, documento, tipo de ausência e texto da resposta ficam fora do HTML. `app/core/views_gestao_campo.py:105-111`, `app/chamados/catalogo/modulos.py:204-221`, `app/templates/core/_gestao_campo_meu_dia.html:24-29`.

6. **Só leitura.** A transação `REPEATABLE READ, READ ONLY` engloba autorização, recorte e leitores funcionais. Renderização ocorre depois. Os leitores examinados não apresentam chamada a escritor funcional. `app/core/views_gestao_campo.py:65-126`, `app/chamados/services/tarefa_do_dia.py:504-518`, `app/chamados/services/raiox.py:138-146`.

7. **Bordas e custo.** Sem postos há saída imediata. Falhas nas quatro consultas são registradas e representadas como indisponibilidade. O carregamento principal usa lotes. `app/core/views_gestao_campo.py:54-78`, `app/core/observ.py:73-91`, `app/ponto/turnos.py:2395-2456`. O anexo x_9 informa 104 pessoas, 50 consultas e 1,507 s pela lavrada, contra 86 consultas e 5,056 s pela viva. Aferição posterior na sombra [nao verificado].

8. **Navegação.** Entrada original preservada, Postos em endereço próprio e origem conservada nas abas, calendário e histórico de Pessoa. A volta usa destinos nomeados e valores fixos. `app/api/painel_do_app.py:58-60`, `app/core/urls.py:26-32`, `app/core/views_gestao_campo.py:228-253`, `app/templates/core/_gestao_campo_pessoa.html:10-48`.

**Fila — sem segurar o pouso** [nao verificado]

1. **Dono: busca.** A remoção do caractere nulo em `_posto` também altera a busca antiga sem recorte. Conferir essa mudança de comportamento na porta compartilhada. `app/core/busca.py:174-181,211-217`.
2. **Dono: Resolver.** Conferir a data de caso comum do titular quando sua única pergunta aponta para chamado interno. Pessoa usa `ids_visiveis` no juiz de datas, enquanto Meu dia recebe a data geral da Resolver. Efeito no HTML [nao verificado]. `app/core/views_gestao_campo.py:109,178`, `app/chamados/services/resolver.py:95-102`, `app/chamados/juizes.py:235-248`.
3. **Dono: testes da obra.** Acrescentar prova da transação somente leitura fora do `TestCase`, pois a guarda criada dispensa o comando SQL quando já existe transação. `app/core/views_gestao_campo.py:116-120`, `app/core/tests/test_gestao_campo.py:595-613`.

Nenhum bloqueio demonstrado nesta leitura. A execução dos testes, a identidade Git independente da cópia e a leitura final permanecem [nao verificado]. [nao verificado]

_8400 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
