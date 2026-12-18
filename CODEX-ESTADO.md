# CODEX-ESTADO

> Ultima resposta processada: **18/12/2026 05:21** · publicado em **18/12/2026 05:21** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 18/12 05:21 · sessao 6662e1d41a3a · O122-ETAPA-2 · construtor · origem=Code

**O122-ETAPA-2 c13 — cura e RED entregues**, sem commit. [nao verificado]

- Recorte, destaque e abertura do painel usam a mesma identificação de pessoas. [views.py:224](/home/ronald/wt-codex-o122-etapa-2-051741/app/escala/views.py:224)
- Termos distribuídos entre nome e escala contam como pessoa encontrada. [r.md:11](/home/ronald/wt-codex-o122-etapa-2-051741/app/r.md:11)
- RED escrito antes da cura. [test_o122_etapa2_filtro_em_tipos.py:356](/home/ronald/wt-codex-o122-etapa-2-051741/app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:356)

**Mutante para o Code.** Restaurar `tipos_de_pessoas` exclusivamente a partir do `cfiltro.aplicar`, em `views.py:235`.

Sonda em memória retornou RED `rc=1`, cura `rc=0` e mutante `rc=1`. Teste Django, suíte e smoke [nao verificado]. [nao verificado]

[Relatório completo — app/r.md](/home/ronald/wt-codex-o122-etapa-2-051741/app/r.md:1).

## 18/12 05:16 · sessao a7b2f7523648 · O122-ETAPA-2 · leitura · origem=Code

RESUMO: achado | proximo: reduzir | onde: app/escala/views.py:226

## 1. Julgamento dos bloqueios

| Achado | Decisão pela lei viva |
|---|---|
| B1 — Pesquisa por 📋 em tipo autorreferente | **Saldo.** O contraexemplo depende de cadastro cíclico produzido por `update()` direto na fixture. A equivalência textual do aviso excede o contrato da obra. `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:292-298` · `app/docs/BACKLOG.md:1913` |
| B novo — Pessoa encontrada sem destaque nem painel | **Bloqueia.** O casamento normalizado inclui a pessoa no recorte, porém `tipos_de_pessoas` ignora essa correspondência, descumprindo uma entrega expressa. `app/escala/views.py:226-231` · `app/docs/PROMPTS.md:1524` |

**Reprodução por porta de produção ou dado real dos dois achados:** [nao verificado].

Os dois contraexemplos dizem respeito à apresentação e ao recorte de leitura. Dinheiro errado, alteração de competência exportada ou corrupção irreversível [nao verificado]. `app/escala/views.py:265-315,354-364`

O PRINCIPIO exige julgar o bloqueio por achado. O corte posterior de mão dupla também preserva o bloqueio por entrega obrigatória faltante. `CLAUDE.md:162-170` · `app/docs/CORTES.md:646` · `app/docs/BACKLOG.md:3358`

## 2. PRONTO literal

Nesta cópia, a O122-ETAPA-2 está em `app/docs/BACKLOG.md:1913`. A linha 1916 trata da PASSADO-SEM-MARCOS-SEM-TETO.

O contrato literal contém:

> filtro universal em /escala/tipos/ (praca, posto, q)

> toggle "so em uso"; q abre o painel

`app/docs/BACKLOG.md:1913`

O aval original reforça:

> q destaca a escala do colab e abre o painel

`app/docs/PROMPTS.md:1524`

A **equivalência integral entre o texto pesquisável e cada apresentação HTML é critério adicional do verificador**. A obrigação expressa é o filtro universal, seu universo e a abertura do painel com destaque. `app/docs/BACKLOG.md:1913` · `app/docs/PROMPTS.md:1524`

## 3. Decisão — reduzir escopo

- **B1 vai para a fila.** Encerrar a cobrança de equivalência textual integral do aviso de hierarquia. O cadastro cíclico conserva o tratamento de aviso simples e segue ao seu dono, pela L-099. `app/docs/LEIS.md:124` · `CLAUDE.md:175-180`
- **B novo permanece na obra.** Em `_pessoas_por_tipo`, incorporar o casamento normalizado do nome à identificação das pessoas encontradas, reaproveitando essa identificação para o recorte e `tipos_de_pessoas`. Isso atende ao destaque e à abertura do painel. `app/escala/views.py:217-231,276-281`
- Após essa cura mínima, pousar com o saldo registrado, mediante suite verde e smoke exigido pelo aval. `CLAUDE.md:170-174` · `app/docs/BACKLOG.md:1913`

A MENOS-E-MAIS fundamenta o corte da exigência excedente neste quarto laço. `CLAUDE.md:175-178`

**DECIDIDO PELA LEI 7b: reduzir | contestavel** (`CLAUDE.md:212-219`).

## 18/12 05:15 · sessao 0159bad08773 · SELOS-LENTOS-CENSO-300 · construtor · origem=Code

Cura bw6 e RED deixados na cópia. Relato completo em [app/r.md](/home/ronald/wt-codex-selos-lentos-censo-300-050858/app/r.md:1).

- Montagem de `logs/` do host em somente leitura nos dois caminhos (`bin/suite_impacto_host.sh:304-323`).
- RED cobra leitura, recusa de escrita e isolamento do código (`bin/tests/test_suite_impacto_host_mundo.sh:405-424`).
- **Mutante para o Code:** retirar os dois `--ro-bind` da linha 322.
- `bash -n` e `git diff --check` retornaram 0 (`app/r.md:24-28`).

O bwrap recusou a criação de namespace. RED real, mutantes e bateria [nao verificado].

A razão histórica de a bw4 não apresentar esse vermelho também permanece [nao verificado].

## 18/12 05:14 · sessao 92344d426b80 · O122-ETAPA-2 · verificador · origem=Code

RESUMO: bloqueia 2 | fila 9 | proximo: LAÇO (c), completar a equivalência entre busca e tela | onde: app/escala/views.py:139

## BLOQUEIOS

### B1 residual — a busca ainda renderiza uma linha que a tela não apresenta

O redesenho resolveu a fonte paralela nas raízes e filhas alcançáveis. Restou um contraexemplo na hierarquia legada, reproduzível com a fixture existente em `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:292-298`.

Para o tipo autorreferente dessa fixture, consultar `q=📋`:

- O leitor renderiza o fragmento de filha porque `template_pai_id` está preenchido. `app/escala/views.py:139-148`
- Esse fragmento contém o emoji de copiar escala. `app/templates/escala/_tipos_resultado.html:44`
- A tela efetivamente apresenta o tipo no aviso de hierarquia, que contém código, nome, contador e pessoas. O emoji e o atributo `data-nome` estão ausentes dessa linha. `app/escala/views.py:308-313` · `app/templates/escala/_tipos_resultado.html:73-88`
- O casamento textual inclui a pessoa nas três leituras pela linha de filha renderizada exclusivamente para a busca. `app/escala/views.py:217-235,271,356`

A propriedade exigida pelo x_3 continua violada nesse caso. O próprio oráculo exclui as linhas `tipo-inalcancavel-*` e a fixture da propriedade contém somente tipos alcançáveis. `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:84,568-569`

Resultado deduzido da árvore. Execução e incidência em produção [nao verificado].

### B novo — busca por pessoa pode retornar uso sem destacar a escala nem abrir o painel

Considere uma pessoa chamada `João`, vinculada a uma escala cujo texto não contém `joao`, consultando `q=joao`.

- `por_pessoa` usa a comparação em caixa alta de `cfiltro`, que preserva o acento. `app/escala/views.py:226` · `app/core/filtro.py:200-203`
- O casamento combinado dobra o nome, encontra a pessoa e conserva seu vínculo no recorte. `app/escala/views.py:93-96,228-230`
- `tipos_de_pessoas` recebe exclusivamente os resultados de `por_pessoa`. Consequentemente, o contador e o JSON incluem a pessoa, mas o destaque e a abertura automática do painel não acontecem. `app/escala/views.py:231,273-281,354-364`

A c11 introduziu essa diferença entre os dois caminhos de casamento. A abertura do painel e o destaque fazem parte do comportamento exigido para a busca por pessoa. `app/docs/PROMPTS.md:1524` · `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:337-354`

Execução do contraexemplo [nao verificado].

## 1. Decisão do x_3

| Verificação | Parecer |
|---|---|
| Derivador `_texto_busca_tipo` | Removido. O caminho textual passa por `_textos_das_linhas`. `app/escala/views.py:133-149,217` |
| Fragmento compartilhado | Confirmado para raízes e filhas alcançáveis. `app/templates/escala/_tipos_resultado.html:2-49,57,60` |
| Escritor de `data-nome` | A própria tag entrega HTML, atributo e desenho. `app/core/templatetags/hasner_filters.py:76-109` |
| Extração textual | Nós concatenados sem separador intermediário, entidades decodificadas e atributo da linha acrescentado. `app/escala/views.py:107-123` |
| Fold | `lower()` seguido de NFD e remoção de marcas, conforme o algoritmo do JS. `app/escala/views.py:93-96` · `app/static/js/hasner-filter.js:4-5` |
| JSON | Compartilha o leitor textual da lista. `app/escala/views.py:210-217,356` |
| `para_busca` | Removido da assinatura e do chamador do wizard. `app/core/templatetags/hasner_filters.py:239` · `app/templates/escala/_wizard_preview.html:12` |

A ressalva arquitetural é o B1 acima. O template possui uma terceira apresentação efetiva de tipo, o aviso de hierarquia, que ficou fora da seleção do fragmento pesquisável. `app/templates/escala/_tipos_resultado.html:73-88` · `app/escala/views.py:139-144`

## 2. Contraexemplos e RED

| Contraexemplo | Cobertura na candidata |
|---|---|
| `SemanalEquipe` | Raiz e filha, pela concatenação dos nós. `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:598` |
| `STRAẞE` → `straße` | Raiz e filha, pelo fold. `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:599` |
| `2 filhos` | Inclui a variante sem pessoa. `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:558-559,599` |
| Apelido integral e truncado | `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:497-516,600` |
| `sistema` | `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:518-524,601` |
| Termos separados, acentos e ordem invertida | `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:526-540,601-602` |
| Legado dia 7 | `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:542-549,602` |
| Duas pausas e contribuição do nome canônico | `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:603-605` |
| Termos ausentes | `palavraausente`, `strasse` e comparação negativa por tipo. `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:611-645` |

**O RED é independente do leitor de produção.** Extrai texto das respostas HTTP sem `q`, compara lista e fragmento e calcula as correspondências esperadas com seu próprio parser e fold. O único dublê desse teste altera o apelido após a leitura real do banco, para exercitar a truncagem acima do limite persistido. `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:70-107,150-157,581-595`

As três leituras têm asserções de destaque, contador ou total e identidade das pessoas. CPF é tratado explicitamente como outra porta de busca. `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:621-645`

**Mordida na c10 por asserção, demonstrável por leitura.** O `2 filhos` exigido na linha 599 encontra na c10 o literal `2 filhas`, segundo o hunk fornecido em `x_1_delta_c11.patch`. A asserção explícita da fonte falha na linha 609. `SemanalEquipe` também produz divergência nas asserções 634 e 644, pelo derivador removido no mesmo delta.

A execução específica do RED sobre a c10 [nao verificado]. O `x_9_red.txt:1-6` registra os 84 testes da candidata e as quatro falhas do RED da c12, todas relacionadas aos selos. [nao verificado]

## 3. Regressões

| Item | Parecer |
|---|---|
| Consultas | Os tetos de 7/7/8/5/6 estão presentes no teste, com comparação da frota pequena e ampliada. `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:751-805` |
| JSON textual | Substitui a releitura de postos pela consulta do catálogo e mantém prefetch em lote dos personalizados. `app/escala/views.py:173-178,210-216` |
| Hora numérica | Porta exclusiva de início, com as mesmas faixas. `app/escala/views.py:152-163,169-171,206-208` |
| Só em uso | Omitir zeros e preservar raiz com uso próprio ou descendente continua protegido. `app/escala/views.py:254-258` · `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:314-335` |
| Contador de filhos | Mudou deliberadamente para o total de descendentes cadastrados, inclusive os ocultados pelo recorte. `app/escala/views.py:254-257` · `app/templates/escala/_tipos_resultado.html:17` |
| Legado dia 7 | Mantém proteção nos dois nomes canônicos, com recuperação do desenho. `app/core/templatetags/hasner_filters.py:81-109` |
| Tipo excluído concorrentemente | Lista e fragmento preservam o descarte anterior ao recorte. O JSON textual agora também carrega o catálogo e aplica esse descarte. `app/escala/views.py:178,192-195,270` |
| Posto excluído concorrentemente | A fonte do posto mudou exclusivamente no JSON textual. Há piora na fila 7, detalhada abaixo. `app/escala/views.py:173-190` |

A contagem efetivamente medida das consultas e a execução dos testes concorrentes [nao verificado]. [nao verificado]

## 4. Mutantes antigos

O x_5 fornece os onze nomes, sem o conteúdo dos patches. Busquei seus identificadores na cópia. A correspondência exata dos hunks originais e a aplicação ou morte dos substitutos ficam [nao verificado].

| Mutante | Propriedade e proteção atual |
|---|---|
| `c7_1.patch` | Propriedade original [nao verificado]. |
| `c7_2.patch` | Propriedade original [nao verificado]. |
| `c7_3.patch` | Propriedade original [nao verificado]. |
| `c8_m09_sem_rotulo.patch` | Sítio do derivador removido. A contribuição do texto visível está protegida. `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:598,634-645` |
| `c8_m15_volta_nome_canonico.patch` | Sítio do leitor antigo removido. A insuficiência do canônico isolado está protegida pelos casos obrigatórios. `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:598-609` |
| `m06_hora_fim.patch` | Exclusividade do início protegida. `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:372-392` |
| `m08_hora_vira_texto.patch` | Exclusividade da porta numérica protegida. `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:410-420` |
| `m10_sem_praca.patch` | Recorte por praça protegido nas três leituras. `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:159-187,712-719` |
| `m15_sem_prefetch.patch` | Orçamento de consultas e escalabilidade protegidos. `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:751-833` |
| `m16_ordem_da_c5.patch` | Leitura tardia do catálogo protegida pelo nascimento do tipo no gancho real. `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:189-229` |
| `m17_descarte_calado.patch` | Se a propriedade original é impedir o desaparecimento silencioso de tipos inalcançáveis, permanece protegida. `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:292-312` |

Os três mutantes c7 não têm informação suficiente para propor um rebase fiel. Os oito blocos abaixo são propostas de substituição pela propriedade inferida dos nomes, sobre os sítios atuais.

**c8_m09_sem_rotulo.patch**

```diff
--- a/app/escala/views.py
+++ b/app/escala/views.py
@@ -119,5 +119,5 @@
     def handle_data(self, data):
         self.nos.append(data)
 
     def texto(self):
-        return ''.join(self.nos) + ' ' + (self.nome or '')
+        return self.nome or ''
```

**c8_m15_volta_nome_canonico.patch**

```diff
--- a/app/escala/views.py
+++ b/app/escala/views.py
@@ -145,5 +145,8 @@
         leitor = _TextoLinha()
         leitor.feed(fragmento.render(contexto).strip())
         leitor.close()
-        textos[tipo.pk] = _dobrar_texto_busca(leitor.texto())
+        try:
+            textos[tipo.pk] = _dobrar_texto_busca(tipo.nome_canonico())
+        except Exception:
+            textos[tipo.pk] = ''
     return textos
```

**m06_hora_fim.patch**

```diff
--- a/app/escala/views.py
+++ b/app/escala/views.py
@@ -206,3 +206,4 @@
         if so_hora:
-            tipos_encontrados = {t.pk for t in tipos if _hora_inicio_casa(hora, t.hora_inicio)}
+            tipos_encontrados = {t.pk for t in tipos if _hora_inicio_casa(hora, t.hora_inicio)
+                                 or _hora_inicio_casa(hora, t.hora_fim)}
             recorte = [p for p in recorte if p['escala'].pk in tipos_encontrados]
```

**m08_hora_vira_texto.patch**

```diff
--- a/app/escala/views.py
+++ b/app/escala/views.py
@@ -169,4 +169,4 @@
     busca = filtro.get('q') or ''
     hora = int(busca) if len(busca) <= 2 and busca.isascii() and busca.isdecimal() else None
-    so_hora = hora is not None and hora <= 23
+    so_hora = False
     json_textual = tipos is None and bool(busca) and not so_hora
```

**m10_sem_praca.patch**

```diff
--- a/app/escala/views.py
+++ b/app/escala/views.py
@@ -197,4 +197,4 @@
     recorte = cfiltro.aplicar(
-        populacao, {campo: valor for campo, valor in filtro.items() if campo != 'q'},
+        populacao, {campo: valor for campo, valor in filtro.items() if campo not in ('q', 'praca')},
         leitor={'praca': lambda p: p['posto'].praca_id},
     )
```

**m15_sem_prefetch.patch**

Considerando como alvo o prefetch do JSON textual, reescrito pela c11. O alvo original exato [nao verificado].

```diff
--- a/app/escala/views.py
+++ b/app/escala/views.py
@@ -211,7 +211,4 @@
             if json_textual:
                 ids_recorte = {p['escala'].pk for p in recorte}
                 tipos_lidos = [t for t in tipos if t.pk in ids_recorte]
-                prefetch_related_objects(
-                    [t for t in tipos_lidos if t.tipo_ciclo == TipoEscala.CICLO_PERSONALIZADO], 'blocos_ciclo',
-                )
             textos = _textos_das_linhas(tipos, tipos_lidos, recorte)
```

**m16_ordem_da_c5.patch**

```diff
--- a/app/escala/views.py
+++ b/app/escala/views.py
@@ -268,5 +268,5 @@
     # ordem canonica da lista: agrupa por CICLO, pais/irmaos juntos
     # A primeira iteração avalia o catálogo depois de carregar os vínculos do dia.
-    tipos = _catalogo_tipos().prefetch_related('blocos_ciclo')
+    tipos = list(_catalogo_tipos().prefetch_related('blocos_ciclo'))
     pessoas, dados = _pessoas_por_tipo(filtro, hoje, tipos=tipos)
     por_id = {tipo.pk: tipo for tipo in tipos}
```

**m17_descarte_calado.patch**

Considerando como alvo o desaparecimento dos tipos inalcançáveis.

```diff
--- a/app/escala/views.py
+++ b/app/escala/views.py
@@ -308,7 +308,2 @@
-    ids_na_arvore = {tipo.pk for grupo in ctx['arvore'] for tipo in (grupo['tipo'], *grupo['filhas'])}
-    ctx['grupos_inalcancaveis'] = [
-        {'tipo': tipo, 'pessoas': pessoas.get(tipo.pk, ())}
-        for tipo in tipos
-        if tipo.pk not in ids_na_arvore and (not so_em_uso or uso[tipo.pk])
-    ]
+    ctx['grupos_inalcancaveis'] = []
     if request.headers.get('HX-Request') == 'true':
```

## 5. FILA (9)

| Item do x_2 | Situação |
|---|---|
| 1. Juiz da lixeira | Persiste. `app/escala/views.py:387-409` · `app/templates/escala/_tipos_resultado.html:45-47` |
| 2. Controles sem JS | Persiste. `app/templates/escala/_tipos_resultado.html:23-24,46` |
| 3. Legenda e emojis | Persiste. `app/templates/escala/_tipos_resultado.html:38,44-46,90-95` |
| 4. Relógio legado | Persiste. `app/escala/views.py:42,500,624` |
| 5. CSV e leitor externo | Persiste. `app/escala/models.py:410-415,969` |
| 6. Derivação dos nomes canônicos | Persiste. `app/escala/models.py:436-476,495-539` |
| 7. Concorrência de praça/posto | **Piorou**, conforme abaixo. |
| 8. Hierarquia autorreferente | Pendência cadastral persiste. O novo defeito de busca foi registrado no B1. `app/escala/models.py:383-400` · `app/escala/views.py:139-148` |
| 9. Duplicação visual | Persiste. `app/templates/escala/_tipos_resultado.html:80-83,102-111` |

**Fila 7.** Antes, as três leituras reliam os postos por `in_bulk`, conforme o trecho removido no x_1. Agora o JSON textual usa o posto capturado durante a carga dos vínculos, enquanto lista e fragmento consultam novamente os postos. Uma mudança de praça ou exclusão nesse intervalo pode produzir respostas diferentes. A lista ainda tem acesso por chave obrigatória em `postos[vinculo.posto_id]`, com possibilidade de `KeyError` se o posto desapareceu da segunda leitura. `app/escala/alimentacao.py:150-160` · `app/escala/views.py:173-199`

Ocorrência efetiva da corrida [nao verificado].

## 6. C12

**Preview preservado.** O corpo da função textual mantém o tipo, truncagem em 12 caracteres, estado do intervalo, dias, horário e separador `·`. A remoção do parâmetro sem uso é compatível com o chamador atualizado. `app/core/templatetags/hasner_filters.py:239-259` · `app/templates/escala/_wizard_preview.html:12` · `x_7_delta_c12.patch`

**Pendência honesta.** A classe C continua registrada com a assinatura atual. A tag mantém a decisão da cor dos dias e a derivação de PAUSA/INT, inclusive o fallback que recalcula o estado. `app/core/juizes.py:1025-1026` · `app/core/templatetags/hasner_filters.py:76,89,127-166,211-235`

Os quatro selos da c12 constam verdes na candidata fornecida em `x_9_red.txt:1-6`. O resultado `gerar_diagrama --check rc=0` consta no pedido. Reexecução independente [nao verificado].

**Limite da verificação:** identidade criptográfica do hash [nao verificado], pois a cópia não disponibiliza metadados Git. Suíte e mutantes não executados independentemente [nao verificado]. Toda a análise foi realizada em leitura. Nenhum arquivo foi criado, editado ou apagado. [nao verificado]

## 18/12 04:57 · sessao 9c68b66ea8f8 · INTERVALO-PRE-ASSINALADO-CONTRATO · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 8 | proximo: repetir mutantes rebaseados, volta inteira, DIFF comp 11 e opus final | onde: app/ponto/motor_calculo_v2.py:2783

## BLOQUEIO — nenhum

**B1 encerrado.** A c62 registra a procedência do dia no próprio laço de atribuição e a preserva durante a herança. A chave da pausa recusa o dia de origem civil. `app/ponto/motor_calculo_v2.py:2783-2830`

A contagem cai de **1 para 0**. O achado anterior era resto do B1. Nenhum bloqueio novo demonstrado. A trava LAÇO do x_4 não dispara.

## 1. Conferência dos caminhos da pausa

| Caminho | Veredito | Evidência |
|---|---|---|
| Atribuição inicial | A presença no mapa do juiz determina a procedência julgada. | `app/ponto/motor_calculo_v2.py:2795-2796` |
| Herança | `_prev_dj_julgado` acompanha `_prev_dj`, inclusive em heranças sucessivas. | `app/ponto/motor_calculo_v2.py:2825-2830` |
| Virada | A procedência julgada exige concordância dos dois juízos sobre as duas pontas dos pares. | `app/ponto/motor_calculo_v2.py:2810-2823` |
| Cobertura do partido | Conserva a atribuição inicial mediante confirmação dos pares fechados do juiz. | `app/ponto/motor_calculo_v2.py:2748-2756,2803-2808` |
| Período aberto | A ausência de saída impede a herança pelo sucessor, conforme O93. | `app/ponto/motor_calculo_v2.py:2798,2845` |
| Trechos R3 | `_d_a` seleciona somente turnos cujo `data_turno` foi julgado naquele dia. A chave ainda exige entrada reconhecida e recusa procedência civil registrada. | `app/ponto/motor_calculo_v2.py:2783-2789,2900-2941,3004` |

Os juízos da virada são produzidos pelo mesmo `_turnos_do_juiz`, alimentado pelos vínculos anterior e seguinte. A c62 aproveita essa confirmação existente. `app/ponto/services/fechamento.py:349-383`

Mesmo quando a virada confirma um dia e a entrada está ausente do mapa da fatia, a chave devolve `None`, preservando a guarda da c61. `app/ponto/motor_calculo_v2.py:2786-2789`

No R3, `_d_a` pode nascer da atribuição civil de um aberto. Entretanto, a construção dos trechos exige um turno do juiz com `data_turno == _d_a`. A pausa posicional também nasce desse conjunto de turnos. `app/ponto/motor_calculo_v2.py:2900-2941`

**Nenhum contraexemplo adicional de data civil aceita como chave de cadastro foi demonstrado.** Ocorrência em produção [nao verificado].

## 2. Isolamento da cura

Pelo delta x_1, as atribuições de `data_jornada` e `_prev_dj` conservam as mesmas expressões e condições da c61.

- Dia publicado da jornada e classificação de folga preservados. `app/ponto/motor_calculo_v2.py:2851-2878,2956-2983,3188`
- O93 preservada pela atribuição de `_prev_fim`. `app/ponto/motor_calculo_v2.py:2845`
- `pares_por_dia` alimenta exclusivamente a apuração e o rateio da pausa. `app/ponto/motor_calculo_v2.py:2884,2941-2952,3004`
- O partido continua consumindo `resultado.dia_da_jornada`. `app/ponto/motor_calculo_v2.py:3361,3374-3385`

A alteração dos minutos trabalhados decorrente do desconto da pausa pode repercutir nas rubricas que consomem esses minutos, preservado o dia atribuído. `app/ponto/motor_calculo_v2.py:3339-3347,3383-3385`

## 3. RED e controle

| Cenário | Expectativa pela regra |
|---|---|
| Primeiro par civil, sucessor julgado | 240 + 480 minutos trabalhados, desconto zero, duas consultas com dia `None`. |
| Dois pares julgados, com herança | 180 + 480 minutos trabalhados, desconto único de 60 minutos, uma consulta com dia D. |

As duas expectativas estão expressas em `app/ponto/tests/test_intervalo_pre_assinalado.py:108-134`. Têm lastro independente na L-031, L-032, L-085 e no invariante (b) do aval fornecido. `app/docs/LEIS.md:79-82,119`

O x_3 relata falha na c61 por **420 contra 480 minutos**, na asserção de medidas, e controle verde com ambos os pares julgados. A inspeção confirma o mecanismo descrito. `app/ponto/tests/test_intervalo_pre_assinalado.py:131-134`

O x_9 informa 584 testes na candidata com `rc=0` e RED com `rc=1`, uma falha no teste novo e 12 falhas esperadas. Traceback integral e reprodução independente [nao verificado]. [nao verificado]

## 4. Mutantes rebaseados

Ambas as proteções continuam necessárias. Os dois patches passaram em `git apply --check --verbose` sobre a cópia.

**c61_dia_sem_juiz.patch**

Protege a recusa da data civil direta, cobrada pelo RED C1. `app/ponto/tests/test_intervalo_pre_assinalado.py:83-94`

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2783,8 +2783,7 @@
         def chave_da_pausa(entrada, dia_atribuido):
             entrada_local = localizar(entrada)
             # A pausa exige o dia julgado, inclusive quando a data veio por herança.
-            dia = dia_atribuido if (entrada_local in _dia_turno_juiz
-                                    and entrada_local not in entradas_com_dia_civil) else None
+            dia = dia_atribuido
             # Cada par sem dia julgado tem sua própria apuração, como o avulso.
             return dia, entrada_local if dia is None else None
 
```

**c61_heranca_da_pausa.patch**

Protege o consumo do dia julgado herdado. A reversão consulta D+1 para o segundo par e quebra a apuração única exigida pelo controle. `app/ponto/tests/test_intervalo_pre_assinalado.py:118-134`

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2783,8 +2783,7 @@
         def chave_da_pausa(entrada, dia_atribuido):
             entrada_local = localizar(entrada)
             # A pausa exige o dia julgado, inclusive quando a data veio por herança.
-            dia = dia_atribuido if (entrada_local in _dia_turno_juiz
-                                    and entrada_local not in entradas_com_dia_civil) else None
+            dia = _dia_turno_juiz.get(entrada_local)
             # Cada par sem dia julgado tem sua própria apuração, como o avulso.
             return dia, entrada_local if dia is None else None
 
```

Mordida individual dos dois mutantes rebaseados em execução Django [nao verificado].

## 5. Regressão C1–C4

| Item | Veredito estático |
|---|---|
| C1 | Passa integralmente com a cura da procedência herdada. `app/ponto/motor_calculo_v2.py:2783-2830` |
| C2 | Preservado o julgamento do vínculo, a resposta de cadastro indisponível e o contador. `app/ponto/motor_calculo_v2.py:2061-2105`, `app/ponto/juiz_batida.py:181-194` |
| C3 | Preservado `None` como flag inicial e `SEM_ENTRADA` quando falta também o apurado. `app/ponto/calculador/regras.py:693,769-770,843-854`, `app/ponto/calculador/alimentacao.py:553-587` |
| C4 | Preservado o transporte da pausa do R3 e seu recolhimento antes dos descartes do aberto. `app/ponto/motor_calculo_v2.py:3004-3016`, `app/ponto/calculador/alimentacao.py:98-107,137-146` |

O delta x_1 está restrito ao acompanhamento da procedência e ao RED correspondente. A `GUARDA_COMPETENCIA` da competência 09 permanece declarada. `app/ponto/services/fechamento.py:39-54`

Nenhum juiz novo ou operação de escrita introduzidos pelo delta. `app/ponto/motor_calculo_v2.py:2760,2781-2830` Escritas efetivas em produção [nao verificado].

## FILA — 8 itens anteriores

| Item | Situação |
|---|---|
| F1 | DIFF comp 11 na sombra e opus final [nao verificado]. |
| F2 | Flag e duração do cadastro atual. `app/ponto/juiz_batida.py:147,227` |
| F3 | Data civil na passada órfã. `app/ponto/services/fechamento.py:1050-1055` |
| F4 | Data civil nas demais rubricas. `app/ponto/motor_calculo_v2.py:2795,2956` |
| F5 | Releitura legada. `app/ponto/calculador/periodo.py:747-764` |
| F6 | Apuração anterior ao isolamento por colaborador. `app/ponto/services/fechamento.py:965,1039-1041,1073` |
| F7 | Proteção referencial do tipo nomeado pelo DNA. `app/escala/models.py:1002,1831-1839` |
| F8 | Recusa preexistente do oráculo em dia exclusivamente aberto. `app/ponto/tests/test_feriado_um_juiz.py:461-486` |

## Limites

Os sítios examinados correspondem ao delta c62 fornecido. A identificação independente do HEAD solicitado [nao verificado], pois a cópia não contém metadados Git. A conferência foi realizada em somente leitura.

**Aval estático da c62 favorável**, com o resto do B1 curado e os invariantes (a), (b) e (c) preservados no recorte examinado. `app/ponto/motor_calculo_v2.py:2061-2180,2783-2830` O invariante (d), necessário ao pouso, permanece na F1 [nao verificado].

## 18/12 04:55 · sessao b9fc8c640901 · PORTA-DO-EXPORT-SEM-BECO · leitura · origem=Code

RESUMO: verde | proximo: rodar na sombra | onde: app/colaboradores/models.py:41

Conteúdo para `r.md`, respeitando a ordem de somente leitura.

```python
import sys
sys.dont_write_bytecode = True

import logging
from collections import Counter, defaultdict
from contextlib import redirect_stdout, redirect_stderr
from io import StringIO
from unittest.mock import patch

from django.db import connection, transaction
from django.db.models import Q
from django.utils import timezone

# app/colaboradores/models.py:40,283,311
from colaboradores.models import Empresa, Colaborador
# app/colaboradores/services/cadastro.py:53
from colaboradores.services.cadastro import codigo_dominio_e_numerico
# app/folha/models.py:75
from folha.models import ExportacaoDominio
# app/folha/export.py:224,266,668,799,802,879
from folha.export import (
    partes_da_linha, validar_layout_dominio, competencia_entregue,
    STATUS_NO_TXT, montar_linhas_export, classificar_export,
)
# app/folha/porta_export.py:374,1237
from folha.porta_export import medir, resultado_de
# app/ponto/services/he_pendente_lavrado.py:76,98,125,217,313
from ponto.services import he_pendente_lavrado as he
# app/ponto/janelas.py:66
from ponto.janelas import janela_fechamento
# app/ponto/services/fechamento.py:627
from ponto.services.fechamento import recalcular_fechamento_mes
from ponto.models import FechamentoMensal

MES, ANO = 11, 2026
ALVOS = ("J.A", "Seg", "G3")
saida = []


def emitir(*args):
    saida.append(args)


def matriculas_txt(linhas):
    return {
        p["matricula"] for linha in linhas
        if (p := partes_da_linha(linha)) and p["reg"] == "10"
    }


def dias_retidos(itens):
    # app/folha/export.py:1143-1151
    return {
        (i["colaborador_id"], d["data"]): d["minutos"]
        for i in itens if i["motivo"] == "he_sem_decisao"
        for d in i["dias_he_sem_decisao"]
    }


def retrato_pos_medicao(emp, r, retrato, hora, agora):
    # Projecao em memoria da atualizacao do selo.
    # app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:42-60
    # app/ponto/services/he_pendente_lavrado.py:287-310
    ini, fim = janela_fechamento(MES, ANO, emp)
    decisoes = he._decisoes_da_janela(emp, ini, fim)

    if hora is None:
        retrato = he.apurar(emp, MES, ANO, decisoes=decisoes)
    retrato = retrato or {}

    vivos = {cid: {} for cid in r["_colabs_he_medidos"]}
    for ponta in r["he_pendente"]:
        vivos[ponta["colab"]][ponta["dia"]] = ponta["minutos_do_dia"]

    foto = {linha["colab"]: linha for linha in retrato.get("colabs", ())}
    gravados = {
        cid: {d["data"]: d["minutos"] for d in linha["dias"]}
        for cid, linha in foto.items()
    }
    alterados = [
        cid for cid, dias in vivos.items()
        if dias != gravados.get(cid, {})
    ]

    for c in Colaborador.objects.filter(pk__in=alterados).select_related("empresa"):
        dias = he.dias_na_janela(c, ini, fim, ANO, agora)
        linha = he._linha_do_colaborador(c, dias, decisoes)
        if linha:
            foto[c.pk] = linha
        else:
            foto.pop(c.pk, None)

    return dict(retrato, colabs=list(foto.values()))


def apuracao(emp, agora):
    # app/folha/views.py:157-190
    fechs = list(recalcular_fechamento_mes(
        MES, ANO, empresa_id=emp.pk,
        somente_leitura=True, retornar_objeto=True,
        propagar_falha=True, agora=agora,
    ).values())
    abertos = dict(FechamentoMensal.objects.filter(
        colaborador__empresa=emp, mes=MES, ano=ANO,
        status__in=STATUS_NO_TXT,
    ).values_list("colaborador_id", "turnos_abertos"))
    return fechs, abertos


def classificar(emp, fechs, abertos):
    return classificar_export(
        emp, MES, ANO, fechamentos=fechs,
        abertos_gravados=abertos,
    )


def conferir_txt(emp, linhas, grupos, itens=None, fechs=None):
    mats = matriculas_txt(linhas)
    erros = len(validar_layout_dominio(linhas))
    ids_txt, ambiguos, sem_cadastro = set(), set(), 0

    if itens is not None:
        aptos = {i["colaborador_id"] for i in itens if i["status"] == "entra"}
        elegiveis = {
            f.colaborador_id: f for f in fechs
            if f.status in STATUS_NO_TXT and f.colaborador_id in aptos
        }

    for mat in mats:
        ids = set(grupos.get(mat, ()))
        if itens is not None:
            ids &= elegiveis.keys()
            # Resolve colisao na geracao pela propria montagem.
            if len(ids) > 1:
                ids = {
                    cid for cid in ids
                    if montar_linhas_export(
                        emp, MES, ANO, itens=itens,
                        fechamentos=[elegiveis[cid]],
                    )[0]
                }
        elif len(ids) > 1:
            ambiguos |= ids
            continue

        if ids:
            ids_txt |= ids
        else:
            sem_cadastro += 1

    emitivel = not erros and not ambiguos and not sem_cadastro
    emitir("empresa", emp.pk,
           "colabs_txt", len(ids_txt) if emitivel else "[nao verificado]",
           "matriculas_txt", len(mats),
           "colabs_txt_identificados", sorted(ids_txt),
           "colabs_txt_ambiguos", sorted(ambiguos),
           "matriculas_sem_cadastro", sem_cadastro,
           "linhas", len(linhas), "layout_valido", erros == 0,
           "erros_layout", erros, "txt_vazio", not linhas)
    return mats, ids_txt


def sondar(emp, grupos):
    agora = timezone.now()
    cadastro_original = emp.he_pendente_trava_export

    # Cadastro ligado exclusivamente no objeto Python.
    # app/folha/export.py:1109
    emp.he_pendente_trava_export = True
    r = medir(emp, MES, ANO)
    resultado = resultado_de(r)

    minutos = {
        (p["colab"], p["dia"]): p["minutos_do_dia"]
        for p in r["he_pendente"]
    }
    medidos = {k: minutos[k] for k in r["he_pendente_trava_dias"]}

    emitir("empresa", emp.pk,
           "cadastro_original", cadastro_original,
           "cadastro_sonda", emp.he_pendente_trava_export,
           "janela_he_ativa", emp.janela_he_ativa,
           "dias_medidos", len(medidos),
           "falhas_proprias", r["falhas_proprias"],
           "falhas_competencia", r["falhas_da_competencia"],
           "falhas", r["falhas"],
           "resultado_porta", resultado["resultado"])

    entregue = competencia_entregue(emp.pk, MES, ANO, registro=True)
    fechs, abertos = apuracao(emp, agora)

    emp.he_pendente_trava_export = False
    antes = classificar(emp, fechs, abertos)
    emp.he_pendente_trava_export = True

    lavrado = classificar(emp, fechs, abertos)
    itens = lavrado

    if not entregue and emp.janela_he_ativa:
        retrato, hora = he.ler(emp, MES, ANO)
        projetado = retrato_pos_medicao(emp, r, retrato, hora, agora)
        if projetado.get("erros"):
            emitir("empresa", emp.pk, "erros_retrato",
                   projetado["erros"], "[nao verificado]")
            raise RuntimeError("retrato incompleto")

        # O juiz importa ler() dentro de classificar_export.
        # app/folha/export.py:1114,1127-1151
        with patch.object(he, "ler", return_value=(projetado, hora)):
            itens = classificar(emp, fechs, abertos)

    retidos = dias_retidos(itens)
    ids_retidos = {cid for cid, _ in retidos}
    aptos_antes = {i["colaborador_id"] for i in antes if i["status"] == "entra"}
    aptos_depois = {i["colaborador_id"] for i in itens if i["status"] == "entra"}

    emitir("empresa", emp.pk, "entregue", bool(entregue),
           "dias_retidos_lavrado", len(dias_retidos(lavrado)),
           "dias_retidos", len(retidos),
           "colabs_retidos_he", len(ids_retidos),
           "aptos_antes", len(aptos_antes),
           "aptos_depois", len(aptos_depois),
           "demais_aptos_preservados",
           aptos_depois == aptos_antes - ids_retidos,
           "medicao_igual_retencao", medidos == retidos)

    for (cid, dia), min_dia in sorted(retidos.items()):
        emitir("empresa", emp.pk, "retido", "colab", cid,
               "dia", dia, "minutos", min_dia)

    for cid, dia in sorted(medidos.keys() | retidos.keys()):
        if medidos.get((cid, dia)) != retidos.get((cid, dia)):
            emitir("empresa", emp.pk, "diferenca_medicao_retencao",
                   "colab", cid, "dia", dia,
                   "medido", medidos.get((cid, dia)),
                   "retido", retidos.get((cid, dia)))

    if entregue:
        # A competencia entregue conserva o TXT vigente.
        linhas = entregue.conteudo.splitlines()
        emitir("empresa", emp.pk, "origem_txt", "vigente")
        mats, ids_txt = conferir_txt(emp, linhas, grupos)
    else:
        linhas, _ = montar_linhas_export(
            emp, MES, ANO, itens=itens, fechamentos=fechs,
        )
        demais, _ = montar_linhas_export(
            emp, MES, ANO, itens=antes,
            fechamentos=[f for f in fechs if f.colaborador_id not in ids_retidos],
        )
        emitir("empresa", emp.pk, "origem_txt", "geracao_projetada",
               "linhas_demais_preservadas", Counter(linhas) == Counter(demais))
        mats, ids_txt = conferir_txt(emp, linhas, grupos, itens, fechs)
        emitir("empresa", emp.pk, "aptos_sem_linhas",
               sorted(aptos_depois - ids_txt))

    emitir("empresa", emp.pk,
           "retidos_identificados_no_txt", sorted(ids_retidos & ids_txt),
           "retidos_com_matricula_no_txt",
           sorted(cid for mat in mats for cid in grupos.get(mat, ())
                  if cid in ids_retidos))
    return retidos


def censo_cadastro():
    grupos = defaultdict(lambda: defaultdict(set))
    invalidos = defaultdict(lambda: defaultdict(set))
    # Todos os vinculos, inclusive os desligados.
    # app/colaboradores/models.py:311-320
    for eid, cid, codigo in Colaborador.objects.values_list(
        "empresa_id", "pk", "codigo_dominio",
    ):
        codigo = (codigo or "").strip()
        if not codigo:
            continue
        if codigo_dominio_e_numerico(codigo) and len(codigo) <= 10:
            grupos[eid][codigo.zfill(10)].add(cid)
        else:
            invalidos[eid][codigo].add(cid)
    return grupos, invalidos


def sondar_duplicados(grupos, invalidos, retencoes):
    # Mesmo identificador da dispensa em app/folha/export.py:1120-1125.
    total = 0
    for eid in sorted(grupos.keys() | invalidos.keys()):
        duplicados = {
            mat: ids for mat, ids in grupos[eid].items() if len(ids) > 1
        }
        invalidos_repetidos = [
            ids for ids in invalidos[eid].values() if len(ids) > 1
        ]
        total += len(duplicados)

        if invalidos_repetidos:
            emitir("empresa", eid, "grupos_codigos_invalidos_repetidos",
                   len(invalidos_repetidos),
                   "colabs", [sorted(ids) for ids in invalidos_repetidos])

        if not duplicados:
            continue

        entregas = defaultdict(list)
        comps = ExportacaoDominio.objects.filter(
            empresa_id=eid,
        ).order_by("ano", "mes").values_list("mes", "ano").distinct()

        for mes, ano in comps:
            reg = competencia_entregue(eid, mes, ano, registro=True)
            if reg:
                for mat in matriculas_txt(reg.conteudo.splitlines()) & duplicados.keys():
                    entregas[mat].append((mes, ano))

        retidos = retencoes.get(eid)
        if retidos is None:
            # Para empresas fora da sonda, consulta o juiz sobre o gravado.
            # app/folha/export.py:879-905
            emp = Empresa.objects.get(pk=eid)
            retidos = dias_retidos(classificar_export(emp, MES, ANO))
            origem = "gravado"
        else:
            origem = "sonda"

        ids_retidos = {cid for cid, _ in retidos}
        for mat, ids in sorted(duplicados.items()):
            emitir("empresa", eid, "matricula_repetida", mat,
                   "contagem", len(ids), "colabs", sorted(ids),
                   "toca_retido", bool(ids & ids_retidos),
                   "colabs_retidos", sorted(ids & ids_retidos),
                   "origem_retencao", origem,
                   "toca_entregue", bool(entregas[mat]),
                   "competencias_entregues_com_matricula", entregas[mat])

    emitir("total_grupos_matriculas_repetidas", total)


nivel_anterior = logging.root.manager.disable
logging.disable(logging.CRITICAL)

try:
    with redirect_stdout(StringIO()), redirect_stderr(StringIO()):
        with transaction.atomic():
            with connection.cursor() as cursor:
                cursor.execute(
                    "SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY"
                )

            grupos, invalidos = censo_cadastro()
            retencoes = {}

            # app/colaboradores/models.py:41-44,165-170
            # nome e propriedade que retorna nome_fantasia ou razao_social.
            pks_por_alvo = {}

            for curto in ALVOS:
                pks = set(Empresa.objects.filter(
                    Q(nome_fantasia__icontains=curto)
                    | Q(razao_social__icontains=curto)
                ).values_list("pk", flat=True))

                pks_por_alvo[curto] = pks

                if len(pks) == 1:
                    emitir("alvo", curto, "empresa_pks", sorted(pks))
                else:
                    emitir("alvo", curto, "empresa_pks",
                           sorted(pks), "[nao verificado]")

            pks_aval = set().union(*pks_por_alvo.values())

            # app/colaboradores/models.py:44
            pks_ativas = set(Empresa.objects.filter(
                ativa=True,
            ).values_list("pk", flat=True))

            for eid in sorted(pks_ativas | pks_aval):
                try:
                    with transaction.atomic():
                        retencoes[eid] = sondar(
                            Empresa.objects.get(pk=eid), grupos[eid],
                        )
                except Exception as erro:
                    emitir("empresa", eid, "[nao verificado]", type(erro).__name__)

            emitir("empresas_ativas", len(pks_ativas),
                   "empresas_ativas_medidas",
                   len(pks_ativas & retencoes.keys()))

            pks_aval_medidas = pks_aval & retencoes.keys()
            total = sum(len(retencoes[eid]) for eid in pks_aval_medidas)

            emitir("empresas_medidas", len(pks_aval_medidas),
                   "dias_retidos_medidos", total,
                   "esperado", 18,
                   "total_confere",
                   all(len(pks) == 1 for pks in pks_por_alvo.values())
                   and len(pks_aval_medidas) == 3
                   and total == 18)

            sondar_duplicados(grupos, invalidos, retencoes)

except Exception as erro:
    emitir("[nao verificado]", type(erro).__name__)
finally:
    logging.disable(nivel_anterior)
    for linha in saida:
        print(*linha)
```

- Busca `icontains` nos dois campos de nome existentes. A propriedade `nome` deriva desses campos. (`app/colaboradores/models.py:41-42,165-170`)
- Mede toda empresa ativa e toda candidata aos alvos, uma vez por PK. (`app/colaboradores/models.py:44`)
- Confirma os 18 dias somente com três alvos identificados univocamente, três PKs distintos e medidos. Resultado na sombra [nao verificado].

## 18/12 04:51 · sessao 51df1170c5f5 · PORTA-DO-EXPORT-SEM-BECO · leitura · origem=Code

RESUMO: verde | proximo: rodar na sombra | onde: app/folha/export.py:1109

## r.md

```python
import sys
sys.dont_write_bytecode = True

import logging
from collections import Counter, defaultdict
from contextlib import redirect_stdout, redirect_stderr
from io import StringIO
from unittest.mock import patch

from django.db import connection, transaction
from django.utils import timezone

# app/colaboradores/models.py:40,283,311
from colaboradores.models import Empresa, Colaborador
# app/colaboradores/services/cadastro.py:53
from colaboradores.services.cadastro import codigo_dominio_e_numerico
# app/folha/models.py:75
from folha.models import ExportacaoDominio
# app/folha/export.py:224,266,668,799,802,879
from folha.export import (
    partes_da_linha, validar_layout_dominio, competencia_entregue,
    STATUS_NO_TXT, montar_linhas_export, classificar_export,
)
# app/folha/porta_export.py:374,1237
from folha.porta_export import medir, resultado_de
# app/ponto/services/he_pendente_lavrado.py:76,98,125,217,313
from ponto.services import he_pendente_lavrado as he
# app/ponto/janelas.py:66
from ponto.janelas import janela_fechamento
# app/ponto/services/fechamento.py:627
from ponto.services.fechamento import recalcular_fechamento_mes
from ponto.models import FechamentoMensal

MES, ANO = 11, 2026
ALVOS = ("J.A", "Seg", "G3")
saida = []


def emitir(*args):
    saida.append(args)


def matriculas_txt(linhas):
    return {
        p["matricula"] for linha in linhas
        if (p := partes_da_linha(linha)) and p["reg"] == "10"
    }


def dias_retidos(itens):
    # app/folha/export.py:1143-1151
    return {
        (i["colaborador_id"], d["data"]): d["minutos"]
        for i in itens if i["motivo"] == "he_sem_decisao"
        for d in i["dias_he_sem_decisao"]
    }


def retrato_pos_medicao(emp, r, retrato, hora, agora):
    # Projecao em memoria da atualizacao do selo.
    # app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:42-60
    # app/ponto/services/he_pendente_lavrado.py:287-310
    ini, fim = janela_fechamento(MES, ANO, emp)
    decisoes = he._decisoes_da_janela(emp, ini, fim)

    if hora is None:
        retrato = he.apurar(emp, MES, ANO, decisoes=decisoes)
    retrato = retrato or {}

    vivos = {cid: {} for cid in r["_colabs_he_medidos"]}
    for ponta in r["he_pendente"]:
        vivos[ponta["colab"]][ponta["dia"]] = ponta["minutos_do_dia"]

    foto = {linha["colab"]: linha for linha in retrato.get("colabs", ())}
    gravados = {
        cid: {d["data"]: d["minutos"] for d in linha["dias"]}
        for cid, linha in foto.items()
    }
    alterados = [
        cid for cid, dias in vivos.items()
        if dias != gravados.get(cid, {})
    ]

    for c in Colaborador.objects.filter(pk__in=alterados).select_related("empresa"):
        dias = he.dias_na_janela(c, ini, fim, ANO, agora)
        linha = he._linha_do_colaborador(c, dias, decisoes)
        if linha:
            foto[c.pk] = linha
        else:
            foto.pop(c.pk, None)

    return dict(retrato, colabs=list(foto.values()))


def apuracao(emp, agora):
    # app/folha/views.py:157-190
    fechs = list(recalcular_fechamento_mes(
        MES, ANO, empresa_id=emp.pk,
        somente_leitura=True, retornar_objeto=True,
        propagar_falha=True, agora=agora,
    ).values())
    abertos = dict(FechamentoMensal.objects.filter(
        colaborador__empresa=emp, mes=MES, ano=ANO,
        status__in=STATUS_NO_TXT,
    ).values_list("colaborador_id", "turnos_abertos"))
    return fechs, abertos


def classificar(emp, fechs, abertos):
    return classificar_export(
        emp, MES, ANO, fechamentos=fechs,
        abertos_gravados=abertos,
    )


def conferir_txt(emp, linhas, grupos, itens=None, fechs=None):
    mats = matriculas_txt(linhas)
    erros = len(validar_layout_dominio(linhas))
    ids_txt, ambiguos, sem_cadastro = set(), set(), 0

    if itens is not None:
        aptos = {i["colaborador_id"] for i in itens if i["status"] == "entra"}
        elegiveis = {
            f.colaborador_id: f for f in fechs
            if f.status in STATUS_NO_TXT and f.colaborador_id in aptos
        }

    for mat in mats:
        ids = set(grupos.get(mat, ()))
        if itens is not None:
            ids &= elegiveis.keys()
            # Resolve colisao na geracao pela propria montagem.
            if len(ids) > 1:
                ids = {
                    cid for cid in ids
                    if montar_linhas_export(
                        emp, MES, ANO, itens=itens,
                        fechamentos=[elegiveis[cid]],
                    )[0]
                }
        elif len(ids) > 1:
            ambiguos |= ids
            continue

        if ids:
            ids_txt |= ids
        else:
            sem_cadastro += 1

    emitivel = not erros and not ambiguos and not sem_cadastro
    emitir("empresa", emp.pk,
           "colabs_txt", len(ids_txt) if emitivel else "[nao verificado]",
           "matriculas_txt", len(mats),
           "colabs_txt_identificados", sorted(ids_txt),
           "colabs_txt_ambiguos", sorted(ambiguos),
           "matriculas_sem_cadastro", sem_cadastro,
           "linhas", len(linhas), "layout_valido", erros == 0,
           "erros_layout", erros, "txt_vazio", not linhas)
    return mats, ids_txt


def sondar(emp, grupos):
    agora = timezone.now()
    cadastro_original = emp.he_pendente_trava_export

    # Cadastro ligado exclusivamente no objeto Python.
    # app/folha/export.py:1109
    emp.he_pendente_trava_export = True
    r = medir(emp, MES, ANO)
    resultado = resultado_de(r)

    minutos = {
        (p["colab"], p["dia"]): p["minutos_do_dia"]
        for p in r["he_pendente"]
    }
    medidos = {k: minutos[k] for k in r["he_pendente_trava_dias"]}

    emitir("empresa", emp.pk,
           "cadastro_original", cadastro_original,
           "cadastro_sonda", emp.he_pendente_trava_export,
           "janela_he_ativa", emp.janela_he_ativa,
           "dias_medidos", len(medidos),
           "falhas_proprias", r["falhas_proprias"],
           "falhas_competencia", r["falhas_da_competencia"],
           "falhas", r["falhas"],
           "resultado_porta", resultado["resultado"])

    entregue = competencia_entregue(emp.pk, MES, ANO, registro=True)
    fechs, abertos = apuracao(emp, agora)

    emp.he_pendente_trava_export = False
    antes = classificar(emp, fechs, abertos)
    emp.he_pendente_trava_export = True

    lavrado = classificar(emp, fechs, abertos)
    itens = lavrado

    if not entregue and emp.janela_he_ativa:
        retrato, hora = he.ler(emp, MES, ANO)
        projetado = retrato_pos_medicao(emp, r, retrato, hora, agora)
        if projetado.get("erros"):
            emitir("empresa", emp.pk, "erros_retrato",
                   projetado["erros"], "[nao verificado]")
            raise RuntimeError("retrato incompleto")

        # O juiz importa ler() dentro de classificar_export.
        # app/folha/export.py:1114,1127-1151
        with patch.object(he, "ler", return_value=(projetado, hora)):
            itens = classificar(emp, fechs, abertos)

    retidos = dias_retidos(itens)
    ids_retidos = {cid for cid, _ in retidos}
    aptos_antes = {i["colaborador_id"] for i in antes if i["status"] == "entra"}
    aptos_depois = {i["colaborador_id"] for i in itens if i["status"] == "entra"}

    emitir("empresa", emp.pk, "entregue", bool(entregue),
           "dias_retidos_lavrado", len(dias_retidos(lavrado)),
           "dias_retidos", len(retidos),
           "colabs_retidos_he", len(ids_retidos),
           "aptos_antes", len(aptos_antes),
           "aptos_depois", len(aptos_depois),
           "demais_aptos_preservados",
           aptos_depois == aptos_antes - ids_retidos,
           "medicao_igual_retencao", medidos == retidos)

    for (cid, dia), min_dia in sorted(retidos.items()):
        emitir("empresa", emp.pk, "retido", "colab", cid,
               "dia", dia, "minutos", min_dia)

    for cid, dia in sorted(medidos.keys() | retidos.keys()):
        if medidos.get((cid, dia)) != retidos.get((cid, dia)):
            emitir("empresa", emp.pk, "diferenca_medicao_retencao",
                   "colab", cid, "dia", dia,
                   "medido", medidos.get((cid, dia)),
                   "retido", retidos.get((cid, dia)))

    if entregue:
        # A competencia entregue conserva o TXT vigente.
        linhas = entregue.conteudo.splitlines()
        emitir("empresa", emp.pk, "origem_txt", "vigente")
        mats, ids_txt = conferir_txt(emp, linhas, grupos)
    else:
        linhas, _ = montar_linhas_export(
            emp, MES, ANO, itens=itens, fechamentos=fechs,
        )
        demais, _ = montar_linhas_export(
            emp, MES, ANO, itens=antes,
            fechamentos=[f for f in fechs if f.colaborador_id not in ids_retidos],
        )
        emitir("empresa", emp.pk, "origem_txt", "geracao_projetada",
               "linhas_demais_preservadas", Counter(linhas) == Counter(demais))
        mats, ids_txt = conferir_txt(emp, linhas, grupos, itens, fechs)
        emitir("empresa", emp.pk, "aptos_sem_linhas",
               sorted(aptos_depois - ids_txt))

    emitir("empresa", emp.pk,
           "retidos_identificados_no_txt", sorted(ids_retidos & ids_txt),
           "retidos_com_matricula_no_txt",
           sorted(cid for mat in mats for cid in grupos.get(mat, ())
                  if cid in ids_retidos))
    return retidos


def censo_cadastro():
    grupos = defaultdict(lambda: defaultdict(set))
    invalidos = defaultdict(lambda: defaultdict(set))
    # Todos os vinculos, inclusive os desligados.
    # app/colaboradores/models.py:311-320
    for eid, cid, codigo in Colaborador.objects.values_list(
        "empresa_id", "pk", "codigo_dominio",
    ):
        codigo = (codigo or "").strip()
        if not codigo:
            continue
        if codigo_dominio_e_numerico(codigo) and len(codigo) <= 10:
            grupos[eid][codigo.zfill(10)].add(cid)
        else:
            invalidos[eid][codigo].add(cid)
    return grupos, invalidos


def sondar_duplicados(grupos, invalidos, retencoes):
    # Mesmo identificador da dispensa em app/folha/export.py:1120-1125.
    total = 0
    for eid in sorted(grupos.keys() | invalidos.keys()):
        duplicados = {
            mat: ids for mat, ids in grupos[eid].items() if len(ids) > 1
        }
        invalidos_repetidos = [
            ids for ids in invalidos[eid].values() if len(ids) > 1
        ]
        total += len(duplicados)

        if invalidos_repetidos:
            emitir("empresa", eid, "grupos_codigos_invalidos_repetidos",
                   len(invalidos_repetidos),
                   "colabs", [sorted(ids) for ids in invalidos_repetidos])

        if not duplicados:
            continue

        entregas = defaultdict(list)
        comps = ExportacaoDominio.objects.filter(
            empresa_id=eid,
        ).order_by("ano", "mes").values_list("mes", "ano").distinct()

        for mes, ano in comps:
            reg = competencia_entregue(eid, mes, ano, registro=True)
            if reg:
                for mat in matriculas_txt(reg.conteudo.splitlines()) & duplicados.keys():
                    entregas[mat].append((mes, ano))

        retidos = retencoes.get(eid)
        if retidos is None:
            # Para empresas fora do aval, consulta o juiz sobre o gravado.
            # app/folha/export.py:879-905
            emp = Empresa.objects.get(pk=eid)
            retidos = dias_retidos(classificar_export(emp, MES, ANO))
            origem = "gravado"
        else:
            origem = "sonda"

        ids_retidos = {cid for cid, _ in retidos}
        for mat, ids in sorted(duplicados.items()):
            emitir("empresa", eid, "matricula_repetida", mat,
                   "contagem", len(ids), "colabs", sorted(ids),
                   "toca_retido", bool(ids & ids_retidos),
                   "colabs_retidos", sorted(ids & ids_retidos),
                   "origem_retencao", origem,
                   "toca_entregue", bool(entregas[mat]),
                   "competencias_entregues_com_matricula", entregas[mat])

    emitir("total_grupos_matriculas_repetidas", total)


nivel_anterior = logging.root.manager.disable
logging.disable(logging.CRITICAL)

try:
    with redirect_stdout(StringIO()), redirect_stderr(StringIO()):
        with transaction.atomic():
            with connection.cursor() as cursor:
                cursor.execute(
                    "SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY"
                )

            grupos, invalidos = censo_cadastro()
            retencoes = {}

            for numero, curto in enumerate(ALVOS, 1):
                # app/colaboradores/models.py:42,165-170
                pks = list(Empresa.objects.filter(
                    nome_fantasia__iexact=curto,
                ).values_list("pk", flat=True))
                if not pks:
                    pks = list(Empresa.objects.filter(
                        nome_fantasia__istartswith=curto,
                    ).values_list("pk", flat=True))

                if len(pks) != 1 or pks[0] in retencoes:
                    emitir("alvo", numero, "empresa_pks", pks, "[nao verificado]")
                    continue

                eid = pks[0]
                try:
                    with transaction.atomic():
                        retencoes[eid] = sondar(
                            Empresa.objects.get(pk=eid), grupos[eid],
                        )
                except Exception as erro:
                    emitir("empresa", eid, "[nao verificado]", type(erro).__name__)

            total = sum(len(dias) for dias in retencoes.values())
            emitir("empresas_medidas", len(retencoes),
                   "dias_retidos_medidos", total,
                   "esperado", 18,
                   "total_confere", len(retencoes) == 3 and total == 18)

            sondar_duplicados(grupos, invalidos, retencoes)

except Exception as erro:
    emitir("[nao verificado]", type(erro).__name__)
finally:
    logging.disable(nivel_anterior)
    for linha in saida:
        print(*linha)
```

### Leitura do PRONTO

- `empresas_medidas=3` e `total_confere=True` provam a contagem exigida pelo aval. `app/docs/BACKLOG.md:2513`.
- Cada `retido` identifica colaborador, dia e minutos publicados pelo juiz. `app/folha/export.py:1137-1151`.
- `medicao_igual_retencao` confronta a medição com o veredito individual. `app/folha/porta_export.py:707-712`.
- `demais_aptos_preservados`, `linhas_demais_preservadas` e ausência de retidos no TXT conferem o corte individual. `app/folha/export.py:828-855`.
- `layout_valido=True` e `txt_vazio=False` conferem a montagem. `app/folha/export.py:266`, `app/folha/views.py:239-241`.
- `toca_entregue` identifica colisões capazes de interferir na dispensa por matrícula, inclusive em competências anteriores. `app/folha/export.py:1120-1125`.
- A projeção em memória reproduz a atualização do retrato usada pelo selo, preservando a guarda da competência entregue. `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:42-60`.
- Identidade histórica de matrículas, correspondência individual com os 18 dias originais e resultados na sombra **[nao verificado]**.
- HEAD c9 **[nao verificado]**. A cópia disponível não contém metadados Git. O script foi preparado pelas assinaturas efetivamente encontradas.
- Conteúdo de `r.md` entregue acima, respeitando a regra de somente leitura. Execução **[nao verificado]**.

## 18/12 04:41 · sessao a61154d80f47 · O317 · leitura · origem=Code

RESUMO: achado | proximo: reduzir | onde: app/ponto/portas/celula.py:1541

**1. O achado de x_1 não bloqueia o pouso pelo PRINCIPIO.** A reprodução demonstra uma recusa posterior ao INSERT em memória. O censo confirma ausência de produtor dessa combinação inválida nas portas de produção da cópia. Aplica-se o destino do saldo. `CLAUDE.md:162-170` [nao verificado]

### Censo de produtores

| Caminho | Resultado | Fonte |
|---|---|---|
| Emissão imediata | `agora=None`, mas `chave_lavrada=None`. O pedido nasce pendente. | `app/ponto/portas/celula.py:414,1525,1537-1545` |
| Emissão diferida pela REGEN | Único produtor capaz de fornecer chave coberta. Recusa `agora=None` antes do atomic. | `app/ponto/portas/regen_exportada.py:211-213,271-307` |
| REGEN sem mapa de lavras | Utiliza emissão imediata, sem cobertura. | `app/ponto/portas/regen_exportada.py:273-280,298-307` |
| API do passivo | Recusa `apply=True` sem instante antes da classificação. Encaminha o instante à REGEN. | `app/chamados/services/passivo_validado.py:349-359,447-449,549-551` |
| Comando do passivo | Fornece `_agora` tanto no ensaio quanto no apply. | `app/chamados/management/commands/materializar_passivo_validado.py:87,106,114` |
| Consumidor | Chama diretamente o escritor da baixa com instante capturado na rodada. | `app/chamados/reconciliador.py:1573,1592,1656` |

A chamada que força simultaneamente cobertura e `agora=None` está no teste em memória. **Zero produtores dessa combinação identificados na cópia.** `app/chamados/tests/test_dia_batida_c1.py:133-159` · `app/ponto/portas/celula.py:414-422` · `app/ponto/portas/regen_exportada.py:306-307`

Invocações externas à cópia e ocorrência efetiva em produção [nao verificado].

### 2. PRONTO obrigatório da O317

O BACKLOG estabelece literalmente para a fatia B1:

> RED = materializar_passivo_validado com apply em banco de teste, uma lavra so por pessoa e competencia depois do commit [nao verificado]

Esse critério deve ser cumprido antes de qualquer aplicação do passivo. `app/docs/BACKLOG.md:1808` · `app/docs/CORTES.md:690`

- **L-096** exige a troca inteira da obra estrutural. `app/docs/LEIS.md:116`
- **L-114** exige certificação pela bateria de cenários em banco de teste. `app/docs/LEIS.md:159`
- R1 fiscaliza a lavra única pelo comando real e pelo consumidor. R13 fiscaliza o instante injetado e a baixa dentro do atomic. `app/chamados/tests/test_o317_b1_lavra_unica.py:78-112,139-145,563-576`

A recusa antecipada da combinação inválida no emissor privado não integra o PRONTO registrado da B1. As portas pertinentes já antecipam essa recusa. `app/docs/BACKLOG.md:1808` · `app/ponto/portas/regen_exportada.py:211-213` · `app/chamados/services/passivo_validado.py:349-353`

### 3. Saldo para a FILA

- **Recusa tardia do emissor.** Antecipar em `_emitir_pedido_recalculo` a validação de pedido coberto sem instante, antes de qualquer emissão. Completar o RED fiscalizando também `emitir_evento_celula.assert_not_called()`, preservando os controles pendente e coberto com instante válido. `app/ponto/portas/celula.py:1525-1545` · `app/chamados/tests/test_dia_batida_c1.py:133-159`
- **Confirmação incompleta pelo consumidor.** Manter o achado preexistente em fila, conforme ambos os laudos. `app/ponto/services/fechamento.py:1537-1559` · `app/chamados/reconciliador.py:1651-1656`

### 4. Decisão do laço

**DECIDIDO PELA LEI CLAUDE.md PRINCIPIO: REDUZIR — pousar a fatia B1 com os dois achados em fila, satisfeitos os demais portões | contestavel.** `CLAUDE.md:158-174,211-220`

A emenda vigente manda julgar o bloqueio por achado e prevalece sobre a formulação anterior da SIMPLIFICA-V3. `app/docs/CORTES.md:652` · `CLAUDE.md:158-167`

Suíte integral verde, opus final, confirmação independente do hash e pouso efetivo [nao verificado]. [nao verificado]

## 18/12 04:41 · sessao e383d5f75600 · - · - · origem=Ronald (tmux)

**Não há produtor da combinação inválida nas portas de produção da cópia.** A emissão imediata recebe os dois argumentos como `None`, mas a tupla de quatro componentes impede a baixa. A emissão diferida recebe `chave_lavrada` e `agora` exclusivamente da REGEN, cuja guarda recusa `None` antes do atomic sempre que existe mapa de lavras. `app/ponto/portas/celula.py:413-423,1525,1537-1545` · `app/ponto/portas/regen_exportada.py:211-213,271-280,298-307`

A API do lote exige o instante com `apply=True`, e ambas as chamadas do comando fornecem `_agora`. O consumidor chama diretamente o escritor com o instante da rodada. `app/chamados/services/passivo_validado.py:349-359,447-449,535-551` · `app/chamados/management/commands/materializar_passivo_validado.py:87,106,114` · `app/chamados/reconciliador.py:1573,1592,1656`

**Decisão: reduzir**, com o achado de recusa tardia em FILA, condicionado aos demais portões. O PRONTO da B1 exige uma única lavra por pessoa e competência após o commit, pelo comando real em banco de teste. R1 e R13 fiscalizam esse contrato e o carimbo injetado. `CLAUDE.md:158-174,211-219` · `app/docs/BACKLOG.md:1808` · `app/docs/CORTES.md:690` · `app/chamados/tests/test_o317_b1_lavra_unica.py:77-90,139-145,552-576`

Execução integral da suíte, invocações externas à cópia e comportamento efetivo em produção [nao verificado]. [nao verificado]

## 18/12 04:41 · sessao 9c821f559e45 · - · - · origem=Ronald (tmux)

**Reduzir**, reclassificando o achado do emissor como saldo, condicionada à ausência de produtor real e ao cumprimento dos demais portões. CLAUDE.md:163-175.

O PRONTO da fatia B1 é “materializar_passivo_validado com apply em banco de teste, uma lavra so por pessoa e competencia depois do commit”, antes de aplicar o passivo. app/docs/BACKLOG.md:1808. O teste correspondente chama o comando real e verifica uma lavra diária e mensal após consumir os eventos. app/chamados/tests/test_o317_b1_lavra_unica.py:78-91,139-144. A recusa pré-INSERT no emissor privado não consta desse critério. app/docs/CORTES.md:690.

Saldo a registrar:

- Antecipar a recusa de pedido coberto sem `agora` em `_emitir_pedido_recalculo`, antes de qualquer emissão, preservando pedidos pendentes. app/ponto/portas/celula.py:1525-1545.
- Completar o RED com fiscalização de `emitir_evento_celula`, incluindo controle pendente e coberto com instante válido. Hoje fiscaliza apenas `save`. app/chamados/tests/test_dia_batida_c1.py:133-159.
- Corrigir o defeito preexistente de confirmação incompleta do consumidor. app/ponto/services/fechamento.py:1537-1559, app/chamados/reconciliador.py:1651-1656.

Suíte integral, opus final e pouso efetivo [nao verificado]. [nao verificado]

## 18/12 04:41 · sessao b04674f678f9 · - · - · origem=Ronald (tmux)

**REDUZIR**, condicionado à demonstração da ausência de produtor pelo censo. O PRINCIPIO manda julgar cada achado e destina ao saldo a reprodução exclusivamente em memória sem produtor nas portas pertinentes. A dúvida bloqueia. `CLAUDE.md:158-174`

O PRONTO específico da B1 é o RED pela porta `materializar_passivo_validado --apply`, em banco de teste, com uma única lavra por pessoa e competência após o commit. `app/docs/BACKLOG.md:1808` · `app/docs/CORTES.md:690`

R1 fiscaliza esse critério pelo comando real e pelo consumidor. R13 fiscaliza o instante injetado e a baixa anterior ao commit. A recusa antecipada do helper para aquela combinação de argumentos não integra o PRONTO registrado. `app/chamados/tests/test_o317_b1_lavra_unica.py:78-112,139-145,559-576`

L-096 exige a troca inteira e a cura estrutural na fonte. L-114 exige certificação pela bateria. Nenhuma delas transforma o cenário exclusivamente em memória em entrega obrigatória. `app/docs/LEIS.md:116,159`

A saída é pousar com os dois achados em fila, satisfeitos os demais portões. Execução integral da suíte [nao verificado]. `CLAUDE.md:165-174` [nao verificado]

Registro contestável do laço pela lei viva. `CLAUDE.md:211-220`

## 18/12 04:40 · sessao ecae70cb70fc · DESLIGADO-PORTA-DO-CHAMADO · verificador · origem=Code

RESUMO: achado | fila 7 | proximo: rodar os mutantes e a inteira | onde: app/chamados/services/disputa_emissao.py:349

**B3 datado, repasse e correção k14 aprovados por inspeção.** Resta um achado nos dedups não datados e de conversa, sem bloqueio produtivo demonstrado. `app/chamados/services/disputa_emissao.py:349` · `app/chamados/services/disputa_emissao.py:464`

## 1. B3 — Repasse

**Curado nos dois pontos de recusa.**

| Ponto | Conferência |
|---|---|
| Retorno filtrado | Considera `identidades_vivas`. `app/chamados/services/disputa_emissao.py:1219` |
| Condição final | Considera `tentativas`, `pendentes` e `identidades_vivas`. `app/chamados/services/disputa_emissao.py:1417` |
| Registro do dedup | `_ja_perguntou` alimenta o acumulador. `app/chamados/services/disputa_emissao.py:911` |
| Complemento | Encaminha o mesmo acumulador. `app/chamados/services/disputa_emissao.py:967` |

No contraexemplo de dois dias, D1 registra a recusa da porta e D2 registra as identidades vivas. A condição final deixa de levantar `RepasseSemPerguntas`. A tela recebe a disputa e comunica sucesso. O RED exige esse resultado, conserva os PKs das perguntas e verifica que nenhuma nova recusa foi registrada. `app/chamados/services/disputa_emissao.py:930` · `app/chamados/services/disputa_emissao.py:1417` · `app/chamados/services/acoes_disputa.py:232` · `app/chamados/tests/test_desligado_porta_do_chamado.py:423`

## 2. B3 — Dedup após readmissão

**Os dois dedups datados estão curados.** Ambos consomem a exclusão compartilhada que acrescenta `VIA_DESLIGAMENTO` a `VIAS_FORA_DO_FATO`. `app/chamados/services/disputa_emissao.py:332` · `app/chamados/services/disputa_emissao.py:423` · `app/chamados/services/disputa_emissao.py:444`

A identidade terminal do mesmo dia continua recusada pela porta. Outro dia constitui outro fato e permite nascimento na disputa reaberta. O RED exige os dois comportamentos e verifica motivo, data, destino e vitalidade das novas perguntas. `app/chamados/models.py:3582` · `app/chamados/tests/test_desligado_porta_do_chamado.py:481`

**Achado F7.** Permanecem duas consultas que admitem a via `desligamento`:

- Dedup de motivo não datado, sem episódio. `app/chamados/services/disputa_emissao.py:349`
- Dedup de conversa. `app/chamados/services/disputa_emissao.py:464`

Ambas podem saltar a emissão pela existência de uma pergunta terminal. Nenhuma alimenta `identidades_vivas`. A ocorrência por uma entrada produtiva após readmissão permanece [nao verificado].

O dedup do repasse, por sua vez, consulta `fio_vivo`, que reduz pelo juiz de vitalidade. `app/chamados/services/disputa_emissao.py:1580` · `app/chamados/juizes.py:1650` · `app/chamados/juizes.py:1745`

## 3. Quatro REDs e ajustes k13

O recibo fornecido registra **297 testes verdes na candidata e seis falhas sem a cura**, distribuídas pelos quatro REDs. `x_9_red.txt:1` · `x_9_red.txt:2` [nao verificado]

| RED | Mordida conferida |
|---|---|
| Repasse misto | Exige sucesso, apesar das identidades recusadas. `app/chamados/tests/test_desligado_porta_do_chamado.py:423` |
| Disputa reaberta | Exige recusa do fato terminal e nascimento dos fatos novos, nos dois motivos. `app/chamados/tests/test_desligado_porta_do_chamado.py:481` |
| Complemento filtrado | Exige ausência de recusa após dedup vivo e tentativa terminal. `app/chamados/tests/test_desligado_porta_do_chamado.py:518` |
| Entradas pendentes | Exige retorno da disputa e conservação dos PKs nos dois subtestes. `app/chamados/tests/test_desligado_porta_do_chamado.py:571` |

**A fixture k13 preserva a mordida.** O patch do cartório está restrito à criação do chamado. Depois, o teste comprova a pergunta viva, a terminal, os dois marcos faltantes e a chamada única à porta real para `orfao_14h`. Uma abstenção silenciosa não satisfaz essas asserções. `app/chamados/tests/test_desligado_porta_do_chamado.py:541` · `app/chamados/tests/test_desligado_porta_do_chamado.py:555` · `app/chamados/tests/test_desligado_porta_do_chamado.py:566`

**Dublê correto.** `via_desligamento()` lê por AST a atribuição dentro da classe real `PerguntaDisputa`. O dublê também passou a ler `VIAS_FORA_DO_FATO` da fonte real. `app/chamados/tests/test_cef_c1_sem_banco.py:48` · `app/chamados/tests/test_cef_c1_sem_banco.py:55` · `app/chamados/tests/test_cef_c1_sem_banco.py:152` · `app/chamados/models.py:3077`

O subteste de intervalo das entradas pendentes usa classificação controlada. Ele prova a ligação do acumulador, embora a classificação produtiva de falta devolva motivos de entrada ou saída. `app/chamados/tests/test_desligado_porta_do_chamado.py:613` · `app/escala/servico_jornada.py:466` · `app/escala/servico_jornada.py:492`

Execução independente sobre a árvore exata k11 [nao verificado].

## 4. Mutantes

### Oito da k12

Nenhum sobrevivente previsível entre os oito blocos fornecidos, pelas seguintes mordidas.

| Mutante `k12_` | RED que deve matá-lo |
|---|---|
| `sem_registro_dedup_repasse` | Complemento filtrado. `app/chamados/tests/test_desligado_porta_do_chamado.py:566` |
| `sem_vivas_no_complemento` | Complemento filtrado. `app/chamados/tests/test_desligado_porta_do_chamado.py:566` |
| `sem_vivas_condicao_retorno_filtrado` | Complemento filtrado. `app/chamados/tests/test_desligado_porta_do_chamado.py:566` |
| `sem_vivas_condicao_final` | Repasse misto. `app/chamados/tests/test_desligado_porta_do_chamado.py:433` |
| `sem_vivas_entradas_pendentes` | Entradas pendentes. `app/chamados/tests/test_desligado_porta_do_chamado.py:614` |
| `sem_registro_dedup_datado_sem_destino` | Subteste `intervalo_saida`. `app/chamados/tests/test_desligado_porta_do_chamado.py:591` |
| `sem_registro_dedup_datado_com_destino` | Subteste `orfao_14h`. `app/chamados/tests/test_desligado_porta_do_chamado.py:591` |
| `sem_exclusao_via_desligamento` | Ambos os subtestes da disputa reaberta. `app/chamados/tests/test_desligado_porta_do_chamado.py:499` |

Morte individual em execução [nao verificado].

### Antigos

Os quatro mutantes k10 descritos no laudo anterior conservam REDs correspondentes:

- `k10_piso_i6` — `app/colaboradores/tests/test_desligamento_liquida_fio.py:377`.
- `k10_cascade_na_porta` — `app/chamados/tests/test_desligado_porta_do_chamado.py:135` · `app/chamados/tests/test_desligado_porta_do_chamado.py:147`.
- `k10_sem_identidades_vivas` — `app/api/tests/test_desligado_recusa_chamado.py:112`.
- `k10_sem_guarda_gestor` — `app/colaboradores/tests/test_desligamento_liquida_fio.py:324`.

Os corpos dos 22 patches antigos não foram fornecidos integralmente. A aplicabilidade e a eventual sobrevivência de cada um ficam [nao verificado].

### Dois patches de x_6

| Mutante | Cobertura preservada |
|---|---|
| `k6_bloqueio_4_supressao_por_motivo` | `test_RED_recusa_de_um_dia_nao_suprime_pendencia_do_mesmo_motivo` e RED integrado de dois dias. `app/chamados/tests/test_cef_c1_sem_banco.py:236` · `app/chamados/tests/test_desligado_porta_do_chamado.py:420` |
| `k6_k6_repasse_vazio_calado` | O RED exige mensagem específica de recusa, ausência de push, trilha e rollback do agregado provisório. `app/chamados/tests/test_desligado_porta_do_chamado.py:394` |

Os dois comportamentos possuem testes específicos. A equivalência exata com os patches retirados permanece [nao verificado]. [nao verificado]

## 5. Regressão e consumidores

Para o colaborador sem histórico de desligamento, a cura conserva o resultado da emissão comum e do repasse. Os retornos recusados da porta dependem do dono desligado ou da canônica encerrada por desligamento. O acumulador adicional interfere nas condições que já dependem dessas recusas. `app/chamados/models.py:3504` · `app/chamados/models.py:3582` · `app/chamados/services/disputa_emissao.py:756` · `app/chamados/services/disputa_emissao.py:1417`

Demais consumidores das funções modificadas:

- Emissão pelas duas APIs, triagem e retroativo de foto. `app/api/views.py:759` · `app/api/views_core.py:747` · `app/ponto/services/triagem_batida.py:747` · `app/ponto/management/commands/marcar_foto_ausente_retro.py:96`
- Fábrica da célula e smoke. `app/chamados/services/fabrica_da_celula.py:174` · `app/chamados/management/commands/smoke_chamados.py:105`
- Pergunta no app, cobrança do dia e crons de repasse. `app/chamados/services/pergunta_no_app.py:289` · `app/chamados/services/cobrar_dia.py:49` · `app/ponto/management/commands/detectar_ausencias.py:818` · `app/ponto/management/commands/processar_alertas_turno.py:385` · `app/ponto/management/commands/processar_alertas_avancados.py:192`

As assinaturas permanecem compatíveis pelos parâmetros opcionais. `app/chamados/services/disputa_emissao.py:261` · `app/chamados/services/disputa_emissao.py:310`

## 6. K14 — Retratada um jeito

**Causa tecnicamente confirmada.**

1. O teste de fuso recarrega `pdf_espelho` duas vezes. `app/core/tests/test_contract_fuso_uma_fonte.py:88` · `app/core/tests/test_contract_fuso_uma_fonte.py:94`
2. Cada recarga redefine a classe `Marcacoes`. O desenho instancia a classe vigente no módulo. `app/relatorios/pdf_espelho.py:116` · `app/relatorios/pdf_espelho.py:595`
3. O teste anterior capturava a classe no import. Após a recarga, seu `isinstance` podia rejeitar as instâncias novas e devolver `[]`, preservando o texto produzido por `Paragraph`. A k14 consulta a classe vigente. `x_10_delta_k14.patch` · `app/ponto/tests/test_retratada_um_jeito.py:112`

A hipótese explica precisamente as três falhas, uma por origem. A ordem histórica efetiva dos testes da k13 permanece [nao verificado]. [nao verificado]

**As três asserções originais foram preservadas e duplicadas para antes e depois da recarga real:**

- Entrada viva exatamente `[('E', '22:00')]`.
- Saída retratada presente na véspera.
- Texto da retratada ausente no dia seguinte.

O teste ainda exige mudança de identidade da classe, restaura o namespace e conserva a prova da prévia e da apuração. `app/ponto/tests/test_retratada_um_jeito.py:238` · `app/ponto/tests/test_retratada_um_jeito.py:243` · `app/ponto/tests/test_retratada_um_jeito.py:247` · `app/ponto/tests/test_retratada_um_jeito.py:254`

O mutante `marcacoes_classe_capturada_no_import` deve cair na igualdade dos pares após a recarga. `app/ponto/tests/test_retratada_um_jeito.py:247`

**Produção:** o delta x_10 fornecido altera exclusivamente `test_retratada_um_jeito.py`. A comparação criptográfica k13 → k14 fica [nao verificado], pois a cópia carece de `.git`.

## 7. Fila e conclusão

Fila anterior F1–F6 mantida conforme x_2, com sua revalidação integral nesta volta [nao verificado]. Acrescento F7, relativo aos dedups não datados e de conversa. `app/chamados/services/disputa_emissao.py:349` · `app/chamados/services/disputa_emissao.py:464`

**Zero bloqueio demonstrado nas curas solicitadas.** Cabe agora a certificação pela bateria nominal e pela inteira. A verificação foi estritamente em leitura, em série, sem executar mutantes ou acessar banco.

## 18/12 04:39 · sessao 0eccb99da773 · SELOS-LENTOS-CENSO-300 · construtor · origem=Code

**bw5 entregue**, com RED escrito antes da cura e relatório em [app/r.md](r.md).

- Cura mediante bind somente leitura das worktrees registradas encobertas pelo isolamento. [suite_impacto_host.sh:300](../bin/suite_impacto_host.sh:300)
- RED verifica a visibilidade da pasta sob `/tmp`, a leitura e a recusa de escrita. [test_suite_impacto_host_mundo.sh:380](../bin/tests/test_suite_impacto_host_mundo.sh:380)
- Sonda com dublês retornou RED 1, cura 0 e mutante 1. [r.md:49](r.md:49)

**Mutante:** substituir por `: ;;` a inserção de `montagem_worktrees+=(--ro-bind "$wt" "$wt")` em `bin/suite_impacto_host.sh:312`.

O bwrap real está bloqueado nesta caixa. A diferença de execução da main na bw3 permanece [nao verificado]. A certificação cabe ao Code e ao Opus. [r.md:40](r.md:40)

As alterações estão na árvore de trabalho, com o HEAD na base solicitada.

## 18/12 04:39 · sessao 157ed74e4f0f · O317 · verificador · origem=Code

RESUMO: bloqueia 1 | fila 1 | proximo: antecipar a recusa do emissor antes do INSERT | onde: app/ponto/portas/celula.py:1541

## BLOQUEIO 1 — recusa posterior à escrita

O fallback da b8 foi eliminado, mas a recusa de um pedido coberto sem `agora` ainda acontece depois da emissão do evento. `app/ponto/portas/celula.py:1541-1545`

A reprodução em memória, pelo corpo real do emissor, confirmou:

- Uma chamada ao emissor antes do `ValueError`.
- Zero chamadas ao `save` da baixa.

O emissor real executa `EventoCelula.objects.create`. O RED atual fiscaliza somente o `save` da baixa, deixando passar o INSERT anterior à recusa. `app/ponto/portas/celula.py:1514` · `app/chamados/tests/test_dia_batida_c1.py:136-155`

**Cura exigida:** antecipar a recusa no caminho capaz de emitir um pedido coberto, preservando a emissão pendente sem `agora`. O critério de aceitação deve fiscalizar também a chamada ao emissor. `app/ponto/portas/celula.py:1525-1545`

Nenhum chamador de produção identificado fornece `None` nesse caminho. O bloqueio decorre do requisito explícito de recusa anterior à escrita. `app/ponto/portas/regen_exportada.py:211-213,307`

## 1. Origem do carimbo — aprovada

`recalculado_em` possui um escritor canônico, que recebe diretamente o instante injetado e recusa `None`. O campo nasce anulável, sem relógio automático. `app/ponto/portas/celula.py:1517-1522,1545` · `app/escala/models.py:2009`

As duas bordas identificadas são:

- Comando do passivo — `app/chamados/management/commands/materializar_passivo_validado.py:87,106,114`.
- Rodada do consumidor — `app/chamados/reconciliador.py:1573,1592,1656`.

Ambas fornecem o instante do respectivo ato, conforme Clock Injection e LEI-AKITA 1. `app/docs/PLANO-PADROES.md:97-103` · `CLAUDE.md:11-13`

A baixa por veto definitivo conserva a semântica preexistente de encerramento da etapa financeira. `app/escala/models.py:2007-2009` · `app/chamados/reconciliador.py:1655-1656`

## 2. Recusas e censo de produção

| Caminho | Resultado |
|---|---|
| `reparar` | Recusa antes da classificação e do atomic. `app/chamados/services/passivo_validado.py:349-359,431` |
| REGEN com mapa de lavras | Recusa antes da validação, leitura do gravado e atomic. `app/ponto/portas/regen_exportada.py:211-219,271` |
| Escritor da baixa | Recusa antes da atribuição e do próprio `save`. `app/ponto/portas/celula.py:1519-1522` |
| Comando | Fornece `_agora` em ambos os caminhos. `app/chamados/management/commands/materializar_passivo_validado.py:87,104-106,113-114` |
| `_trabalhar_o_par` | Recebe da API já validada e encaminha à REGEN. `app/chamados/services/passivo_validado.py:447-449,549-551` |
| Emissão imediata | Sem chave lavrada, nasce pendente. `app/ponto/portas/celula.py:414` |
| Emissão diferida | Recebe o instante posteriormente, dentro da REGEN. `app/ponto/portas/celula.py:419-422` · `app/ponto/portas/regen_exportada.py:306-307` |
| Consumidor | Fornece o instante capturado na rodada. `app/chamados/reconciliador.py:1573,1592,1656` |

O censo estático não revelou quebra de produção pela nova obrigatoriedade. Invocações externas à cópia [nao verificado].

## 3. Emissão pendente — aprovada

Sem chave lavrada, a comparação com a chave completa do pedido impede a baixa. O controle pendente do RED passou na execução local. `app/ponto/portas/celula.py:1537-1545` · `app/chamados/tests/test_dia_batida_c1.py:147-149`

## 4. Testes fora do brief — aprovados [nao verificado]

Conferidos os hunks de `x_3`. As asserções preexistentes foram preservadas e os instantes acrescentados são fixos.

| Teste | Instante e referência | [nao verificado]
|---|---|
| `test_bug_par_projetado` | 02/10/2026, 10h, fuso explícito. `app/chamados/tests/test_bug_par_projetado.py:31-35,434-435,784-785` |
| `test_e4c_f5_guarda_plantio_s144` | `AGORA` da fixture. `app/chamados/tests/test_e4c_f5_guarda_plantio_s144.py:111-112,197-198` |
| `test_e4c_f5_passivo_releitura` | `AGORA` da fixture. `app/chamados/tests/test_e4c_f5_passivo_releitura.py:101-102` |
| `test_o330_plantio_nao_abre_turno` | 09/07/2026, 09h UTC. `app/chamados/tests/test_o330_plantio_nao_abre_turno.py:127-128` |
| `test_cadastro_futuro_c5e` | Meio-dia UTC de `HOJE`. `app/ponto/tests/test_cadastro_futuro_c5e.py:241-249` |

A constante compartilhada `AGORA` também é fixa. `app/chamados/tests/cortes_f2_f9_apoio.py:31`

## 5. RED e mutantes b9 — confirmados

Executei os três testes na candidata e repeti a execução com as quatro alterações de comportamento da b9 revertidas somente em memória, pela infraestrutura existente. `app/chamados/tests/e4_catracas.py:4-9`

| RED | Falha observada sem a cura |
|---|---|
| `test_dia_batida_c1.py:92` | Ausência do `ValueError` e entrada no atomic. |
| `test_dia_batida_c1.py:109` | AssertionError ao entrar no atomic. |
| `test_dia_batida_c1.py:133` | Ausência do `ValueError` e baixa com `criado_em`. |

Resultado da inversão em memória, **5 falhas de asserção e zero erros**. Na candidata, os três testes passaram. `app/chamados/tests/test_dia_batida_c1.py:92-159`

Os quatro mutantes de `x_4` também morreram isoladamente por asserção.

- `sem_recusa_apply` — duas falhas. `app/chamados/tests/test_dia_batida_c1.py:100-103`
- `sem_recusa_regen` — uma falha. `app/chamados/tests/test_dia_batida_c1.py:112,129`
- `sem_recusa_escritor` — duas falhas. `app/chamados/tests/test_dia_batida_c1.py:151-155`
- `fallback_criado_em` — duas falhas. `app/chamados/tests/test_dia_batida_c1.py:151-154`

Cada mutante restaura o comportamento anterior correspondente. As expectativas decorrem da regra de origem e do relógio injetado. `CLAUDE.md:11-13` · `app/docs/PLANO-PADROES.md:103`

A existência e a precedência do commit RED `114342e3d` [nao verificado]. O anexo registra 187 testes verdes e cinco falhas sem a cura. `x_9_red.txt:1-7`

## 6. Mutantes antigos

As três proteções continuam necessárias. Os conteúdos originais dos patches estão [nao verificado], pois `x_7` fornece somente os nomes. Reconstruí mutações equivalentes e conferi individualmente a aplicabilidade com `git apply --check` sobre a árvore entregue. A execução ORM desses mutantes [nao verificado].

**b6_r13_fora_atomic.patch**

Adia exclusivamente a baixa para depois do commit. R13 exige que ela já exista dentro do ato. `app/chamados/tests/test_o317_b1_lavra_unica.py:563-574`

```diff
diff --git a/app/ponto/portas/celula.py b/app/ponto/portas/celula.py
--- a/app/ponto/portas/celula.py
+++ b/app/ponto/portas/celula.py
@@ -1542,7 +1542,7 @@
         # Só o pedido nascido no atomic da lavra completa recebe esta baixa.
         # A entrega da célula continua pendente, inclusive para a competência lavrada.
         if chave == chave_lavrada:
-            baixar_pedido_recalculo(evento, agora)
+            transaction.on_commit(lambda evento=evento: baixar_pedido_recalculo(evento, agora))
 
 
 def _emitir_eventos_das_folgas_reescritas(colaborador_id, dias, *, hoje):
```

**b6_r5_baixa_vizinha.patch**

Estende indevidamente a baixa à competência vizinha. R5 exige que essa competência permaneça pendente até o consumidor. `app/chamados/tests/test_o317_b1_lavra_unica.py:231-238`

```diff
diff --git a/app/ponto/portas/celula.py b/app/ponto/portas/celula.py
--- a/app/ponto/portas/celula.py
+++ b/app/ponto/portas/celula.py
@@ -1541,7 +1541,7 @@
         evento = emitir_evento_celula(cel, pedido_recalculo=pedido)
         # Só o pedido nascido no atomic da lavra completa recebe esta baixa.
         # A entrega da célula continua pendente, inclusive para a competência lavrada.
-        if chave == chave_lavrada:
+        if chave_lavrada is not None:
             baixar_pedido_recalculo(evento, agora)
 
 
```

**b7_relogio_interior.patch**

Substitui o instante válido da borda por uma leitura interna. R13 injeta deliberadamente um instante distinto do relógio corrente. O mutante `fallback_criado_em` cobre a ausência de instante, deixando independente esta proteção. `app/chamados/tests/test_o317_b1_lavra_unica.py:552,563-573`

```diff
diff --git a/app/ponto/portas/regen_exportada.py b/app/ponto/portas/regen_exportada.py
--- a/app/ponto/portas/regen_exportada.py
+++ b/app/ponto/portas/regen_exportada.py
@@ -304,7 +304,8 @@
             chave_lavrada = chave
             lavras_regen[chave] = lavras_completas[chave]
         for emitir_pedido in pedidos_duraveis:
-            emitir_pedido(chave_lavrada=chave_lavrada, agora=agora)
+            from django.utils import timezone
+            emitir_pedido(chave_lavrada=chave_lavrada, agora=timezone.now())
         _regua_depois = regua_das_linhas(colaborador, mes, ano)
         _mudaram = campos_do_gravado_que_mudaram(_antes, _depois)
         # A TRILHA E DO ATO, e ela guarda o hash dos DOIS lados -- e isso que transforma "mexeu" em "mexeu
```

## 7. Aval

O diff fornecido preserva os arquivos do motor e altera o despacho, a confirmação da lavra e a baixa financeira. `app/ponto/services/fechamento.py:1552-1559,2230-2236`

Os caminhos genéricos preexistentes continuam alcançando o escritor mensal de competências exportadas fora da GUARDA, conforme L-113. O diff reduz as repetições nesses caminhos. `app/docs/LEIS.md:161` · `app/chamados/reconciliador.py:1651-1656` · `app/ponto/services/fechamento.py:773,2230-2236`

Aplicação efetiva do passivo ou alteração de gravado exportado em produção [nao verificado].

## FILA 1 — confirmação incompleta pelo consumidor

Permanece o defeito preexistente do laudo b8. Uma `RecusaDeProcedencia` do oráculo pode deixar `falha_lavra` vazia e incrementar `processados`. O consumidor aceita esse retorno como confirmação financeira, enquanto a REGEN exige lavra completa. `app/ponto/services/fechamento.py:1537-1559` · `app/chamados/reconciliador.py:1651-1656`

A inspeção ocorreu em leitura. A confirmação independente do hash por Git está [nao verificado], pois a cópia não contém metadados de repositório acessíveis.

## 18/12 04:25 · sessao ebb671270911 · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

# INTERVALO-PRE-ASSINALADO-CONTRATO — c62

**Cura entregue na cópia. Certificação oficial pendente.**

A procedência julgada acompanha o dia durante a herança e a virada. A chave da pausa rejeita datas de origem civil, atribuindo `None` e chave própria ao par. `app/ponto/motor_calculo_v2.py:2783-2830`

## RED-CERTO

Ensaio em memória, com dublês de infraestrutura e execução do código da cópia.

| Execução | Resultado |
|---|---|
| Base c61 + RED | 420 minutos em vez de 480 |
| Cura c62 | 30 testes verdes | [nao verificado]
| Mutante c62 | Mesma falha de 420 contra 480 |
| Controle com ambos os pares julgados | Verde | [nao verificado]

`app/ponto/tests/test_intervalo_pre_assinalado.py:47,108-134`

A execução Django dos 13 módulos foi bloqueada pela ausência de `django.core` (`app/manage.py:11`). A correspondência exata entre a lista reconstituída e os módulos do x_2 permanece [nao verificado].

## Mutante `c62_aceita_dia_civil_herdado`

Restaura a aceitação do dia civil herdado. O RED falha na asserção de minutos trabalhados. `app/ponto/tests/test_intervalo_pre_assinalado.py:132`

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2783,8 +2783,7 @@
         def chave_da_pausa(entrada, dia_atribuido):
             entrada_local = localizar(entrada)
             # A pausa exige o dia julgado, inclusive quando a data veio por herança.
-            dia = dia_atribuido if (entrada_local in _dia_turno_juiz
-                                    and entrada_local not in entradas_com_dia_civil) else None
+            dia = dia_atribuido if entrada_local in _dia_turno_juiz else None
             # Cada par sem dia julgado tem sua própria apuração, como o avulso.
             return dia, entrada_local if dia is None else None
 
```

## Entrega

Dois arquivos preparados para os commits RED e cura, reservados ao Code pela proibição expressa do brief. [nao verificado]

- `app/ponto/tests/test_intervalo_pre_assinalado.py:108`
- `app/ponto/motor_calculo_v2.py:2760`

Corpo preparado para a cura:

```text
OBRA: INTERVALO-PRE-ASSINALADO-CONTRATO
LEI-AKITA: origem=_dia_turno_juiz,
testemunha=chave_da_pausa, RED=c62,
juizes novos=0, padrao=juiz unico
```

Suite oficial e certificação Code/Opus [nao verificado]. [nao verificado]

## 18/12 04:18 · sessao a117fc4941f8 · INTERVALO-PRE-ASSINALADO-CONTRATO · verificador · origem=Code

RESUMO: bloqueia 1 | fila 8 | proximo: curar o resto do B1 e repetir RED e mutantes | onde: app/ponto/motor_calculo_v2.py:2784

## BLOQUEIO

**B1 — A c61 permite que a pausa herde uma data civil de um período anterior sem dia julgado.**

A guarda de `chave_da_pausa` verifica a presença da entrada **atual** no mapa do juiz. Entretanto, o `dia_atribuido` pode ter vindo de `_prev_dj`, originalmente preenchido pela reserva civil.

O contraexemplo, por inspeção estática, é:

1. Primeiro par sem entrada no mapa, em D, recebe `data_jornada = D` pela data civil. `app/ponto/motor_calculo_v2.py:2792`
2. `_prev_dj` guarda esse D. `app/ponto/motor_calculo_v2.py:2821`
3. Segundo par, julgado em D+1, começa cinco horas depois da saída anterior. Sem cobertura ou virada confirmada, herda D. `app/ponto/motor_calculo_v2.py:2794-2820`
4. Como a segunda entrada consta no mapa, `chave_da_pausa` aceita D, que veio da data civil, e consulta seu cadastro. `app/ponto/motor_calculo_v2.py:2784,2875,2936`

O RED C1 cobre o mapa inteiramente vazio. Falta a combinação de par anterior sem julgamento e sucessor julgado. `app/ponto/tests/test_intervalo_pre_assinalado.py:83-106`

**Classificação: resto do B1**, mesma classe de violação do invariante (b). A contagem caiu de quatro para um. A trava LACO do x_2 não dispara. Ocorrência em produção [nao verificado].

## Conferência C1–C4

| Item | Veredito | Evidência |
|---|---|---|
| C1 | **Bloqueia parcialmente.** Entradas ausentes do mapa recebem chaves independentes com dia `None`. A procedência da data herdada permanece vulnerável. | `app/ponto/motor_calculo_v2.py:2781-2786,2792-2821` |
| C2 | Passa para colaboradores identificados. A geradora e o vínculo vigente são selecionados pela juíza. O default `escala` desapareceu desse caminho. | `app/ponto/motor_calculo_v2.py:2065-2104` |
| C3 | Passa. Sem flag e sem apurado, a rubrica entra em `SEM_ENTRADA`. | `app/ponto/calculador/regras.py:630,693,769-770,843-854` |
| C4 | Passa no transporte da pausa do R3. Os cinco campos são recolhidos antes dos descartes. A duração sem horário somente reduz pares fechados válidos. | `app/ponto/calculador/alimentacao.py:98-107,137-146,559-564` |

### C2 — Exceções e contador

- Os dois `raise` denunciados no B3 foram substituídos pelas respostas de cadastro indisponível. `app/ponto/motor_calculo_v2.py:2083-2105` e `app/ponto/juiz_batida.py:187,194,224`
- O contador nasce zerado, é reiniciado por cálculo, incrementado e publicado no `ResultadoMes`. A composição das fatias soma o campo. `app/ponto/motor_calculo_v2.py:317,927,2104,2651,3183` e `app/ponto/services/fechamento.py:123,430-432`
- A apuração do cadastro e o contador operam sem escrita em banco. A exposição efetiva do contador ao DP e o aproveitamento do contador da passada órfã permanecem [nao verificado].
- Persiste o `ValueError` para declaração de pausa indisponível, comportamento anterior expressamente protegido por teste. A apuração da frota continua parcialmente fora do `try` por colaborador. `app/ponto/juiz_batida.py:209-210`, `app/ponto/tests/test_intervalo_pre_assinalado.py:558-570` e `app/ponto/services/fechamento.py:965-967,1039-1041,1073`

Nenhuma nova exceção de negócio foi demonstrada nos dois cenários do B3. Falhas técnicas e dados malformados em produção [nao verificado].

### C3 — Chamador de produção

O único chamador direto de `regras.do_dia` encontrado fornece a flag de `cadastro_intervalo_do_dia` ou a apuração já publicada pelo motor. `_indenizavel` começa em `None`. `app/ponto/calculador/alimentacao.py:553-587`

A reserva anterior `_te_dia = getattr(_ec_dia, 'tipo_escala', None) or te` permanece para a alimentação legada. Seu alcance em produção [nao verificado]. `app/ponto/calculador/alimentacao.py:549-567`

### C4 — Número compartilhado

O teste cobra 10 minutos suprimidos e indenizados tanto no motor quanto na alimentação do calculador. O controle adicional do rateio verifica que a duração transportada pelo aberto não é descontada novamente. `app/ponto/tests/test_intervalo_pre_assinalado.py:222-237,354-360`

Existe uma limitação anterior quando o dia contém exclusivamente períodos abertos. O núcleo não o inclui em `v.minutos`, e o calculador pode deixar o dia sem rubrica. A porta já possui teste que exige a recusa de procedência nesse cenário. Classifico essa limitação como fila F8. `app/ponto/calculador/nucleo.py:143-150`, `app/ponto/calculador/alimentacao.py:509,533-536` e `app/ponto/tests/test_feriado_um_juiz.py:461-470`

## RED e expectativas

| RED, linha atual | Falha esperada na c58, por inspeção | Lastro |
|---|---|---|
| `test_intervalo_pre_assinalado.py:83` | 420 em vez de 480 minutos | Aval (b) e L-032 |
| `test_intervalo_pre_assinalado.py:108` | `ValueError` convertido em `self.fail` | L-020 e resposta de cadastro desconhecido |
| `test_intervalo_pre_assinalado.py:137` | `ValueError` convertido em `self.fail` | Decisão C2 do x_2 |
| `test_intervalo_pre_assinalado.py:150` | 60 em vez de 30 minutos | Vigência julgada e L-031 |
| `test_intervalo_pre_assinalado.py:214` | Indenização presente em `valores` | L-031, exigência da flag |
| `test_intervalo_pre_assinalado.py:222` | Perda dos 10 minutos da cauda | LEI-AKITA 2 e L-031 |

As expectativas têm lastro independente nas regras registradas em `app/docs/LEIS.md:60,71,79-82,119` e na decisão x_2 fornecida. A fronteira de HE continua exigindo zero aos 10 minutos e 11 integrais aos 11. `app/ponto/tests/test_o280_bateria_da_lei.py:5746-5750`

O x_4 relata os seis REDs e sete mutantes mordidos em memória. A certificação individual contra a c58 com Django [nao verificado].

Os `m59_*` fornecidos restauram os comportamentos denunciados nos quatro bloqueios. O `m59_c4_continue_antes` conserva a proteção aritmética nova e retira o recolhimento antecipado, isolando corretamente a regressão B4. `app/ponto/calculador/alimentacao.py:98-107,137-146`

## C60 e c61 — Censo de produção

Conferi sete sítios externos de chamada direta de `calcular_mes`. Todos fornecem `colaborador_id`.

| Chamador | Identidade fornecida |
|---|---|
| `app/ponto/services/fechamento.py:413-417` | `colab.id` |
| `app/ponto/services/fechamento.py:1039-1041` | `colab.id`, inclusive órfão |
| `app/ponto/services/espelho.py:1232-1233` | `colaborador.pk` |
| `app/ponto/services/esmeril_espelho.py:176-177` | `c.id` |
| `app/relatorios/management/commands/diff_extrato_parcial.py:68-69` | `colab.id` |
| `app/ponto/management/commands/diff_espelho_alimentacao.py:58-59` | `c.pk` |
| `app/ponto/management/commands/vigiar_motor_autoridade.py:58-59` | `c.pk` |

A instanciação de seleção de período consome somente `montar_periodos`. `app/ponto/selecao_periodo.py:36-40`

Portanto, pelo censo estático, a exceção autorizada pela c60/c61 para cadastro declarado sem identidade não reabre B1b em produção. Existe uma leitura nominal da duração quando simultaneamente faltam dia e identidade, dentro desse contrato de cálculo sem colaborador. `app/ponto/motor_calculo_v2.py:2099-2102` e `app/ponto/juiz_batida.py:219-222`

### Demais curas da c61

- **Dublês pela origem.** Os campos `pk`, `data_inicio`, `data_fim` e `ativa` passaram a integrar os dublês. Correspondem ao contrato do modelo e ao predicado existente da juíza. `app/ponto/tests/test_motor_pareia_pelo_dna.py:48-53`, `app/ponto/tests/test_turno_partido_zona5_marcos_do_vinculo.py:21-27`, `app/ponto/tests/test_feriado_um_juiz.py:396-399`, `app/escala/models.py:1000-1005` e `app/escala/alimentacao.py:213-224`
- **Herança.** Apurar a pausa pelo dia herdado tem lastro na L-085. Permanece o problema de procedência descrito no B1. `app/docs/LEIS.md:119` e `app/ponto/tests/test_ramo2_heranca_vao.py:156-160`
- **Ata legada.** A janela pode ser exibida pelo DNA, enquanto a apuração exige a origem da flag. A distinção preserva L-020, L-031 e o controle da L-033 utilizado pela folha. `app/ponto/juiz_batida.py:191-194,425-426`, `app/ponto/tests/test_intervalo_pre_assinalado.py:166-180` e `app/folha/tests/test_furo_so_intervalo_nao_retem.py:184-197`
- **Composição.** A expectativa de 5 registros decorre da soma das cargas 2 e 3 das duas fatias. `app/ponto/tests/test_composicao_de_fatias_e_total.py:75-98`
- **A10.** Os 720 minutos sem cadastro vigente decorrem das 12 horas registradas. Os 660 com célula decorrem da janela congelada de 60 minutos. O teste conserva previsto zero, HE zero pela convenção documentada e o censo. A alteração tem lastro nas L-020, L-031 e L-032. `app/ponto/tests/test_o280_bateria_da_lei.py:1262,2409-2420,3964-3994` e `app/docs/LEIS.md:71,79-82`

Os seis `c61_*` fornecidos são reversões dirigidas aos respectivos comportamentos anteriores. A execução individual dos mutantes [nao verificado].

O x_9 informa 583 testes verdes na candidata e 11 falhas no RED conjunto. A volta c60 registrou 19 falhas e 29 erros. A volta inteira da c61 e o traceback individual dos REDs [nao verificado]. [nao verificado]

## Mutantes rebaseados

Os quatro mutantes da c58 continuam necessários. Os quatro blocos abaixo passaram em `git apply --check --verbose` sobre os respectivos arquivos da cópia.

### 1. `c58_sem_autoridade_da_celula`

Retirar `para_dna=True` basta para ferir a autoridade histórica da geradora. A restauração do `raise` já é coberta por `m59_c2_raise_motor`. Testemunha em `app/ponto/tests/test_intervalo_pre_assinalado.py:513-520`.

app/ponto/motor_calculo_v2.py

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2086,6 +2086,5 @@
                         EscalaColaborador.objects.filter(colaborador_id=cid, pk=geradora)
                         .select_related('tipo_escala')
                     ),
-                    para_dna=True,
                     celulas={(cid, dia): celula},
                 )
```

### 2. `c58_sem_juiza_na_pausa`

Necessário para proteger a consulta à juíza no ramo da geradora. O mutante `m59_c2_vinculo_passado` cobre outro ramo. `app/ponto/tests/test_intervalo_pre_assinalado.py:509-520`

app/ponto/motor_calculo_v2.py

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2079,13 +2079,8 @@
                 # Alimenta a candidata nomeada pela célula, reaproveitando a que já veio na mão.
                 # L-020: a origem da pausa congelada subsiste ao encerramento da vigência.
-                vinculo_julgado = vinculo_do_dia(
-                    cid, dia,
-                    [vinculo] if geradora == getattr(vinculo, 'pk', None) else (
-                        EscalaColaborador.objects.filter(colaborador_id=cid, pk=geradora)
-                        .select_related('tipo_escala')
-                    ),
-                    para_dna=True,
-                    celulas={(cid, dia): celula},
-                )
+                vinculo_julgado = vinculo
+                if geradora != getattr(vinculo, 'pk', None):
+                    vinculo_julgado = (EscalaColaborador.objects.filter(colaborador_id=cid, pk=geradora)
+                                      .select_related('tipo_escala').first())
             else:
                 vinculos = list(EscalaColaborador.objects.filter(colaborador_id=cid).select_related('tipo_escala'))
```

### 3. `m07_c55_saldo_novo_no_r3`

Necessário para proteger a medida rateada entregue ao R3. `app/ponto/tests/test_intervalo_pre_assinalado.py:318-360`

app/ponto/motor_calculo_v2.py

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2994,3 +2994,3 @@
             for _e_a, _s_a, janela, _itv_a in trechos:
-                self._intervalo_preparado = janela, next(medidas_por_dia[chave_da_pausa(_e_a, _d_a)])
+                next(medidas_por_dia[chave_da_pausa(_e_a, _d_a)])
                 try:
```

### 4. `m08_c55_pausa_posicional_ignorada`

Necessário para proteger o gozo posicional da cauda. `app/ponto/tests/test_intervalo_pre_assinalado.py:362-381`

app/ponto/motor_calculo_v2.py

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2913,4 +2913,2 @@
                         _pares_a.append((_za.timestamp, _ult_a.timestamp, ()))
-                        pausa = (localizar(_ia.timestamp), localizar(_za.timestamp))
-                        pausas_posicionais_por_dia[chave_da_pausa(pausa[1], _d_a)] = {pausa[1]: (pausa,)}
                     else:
```

### Mutantes adicionais que perderam o sítio na c61

**`m59_c1_civil`** — a proteção está coberta por `c61_dia_sem_juiz`, que retira a guarda e enfrenta o mesmo RED C1. `app/ponto/motor_calculo_v2.py:2784` e `app/ponto/tests/test_intervalo_pre_assinalado.py:91-94`

**`m59_c2_raise_juiz`** — necessário. Rebase conferido com `git apply --check`.

app/ponto/juiz_batida.py

```diff
--- a/app/ponto/juiz_batida.py
+++ b/app/ponto/juiz_batida.py
@@ -184,6 +184,6 @@
 
             tipo_escala = TipoEscala.objects.filter(pk=tipo_id).first()
             if tipo_escala is None:
-                return 0, 'tipo do DNA indisponivel', (), False
+                raise ValueError(f'Tipo de escala indisponível para a pausa em {dia}.')
         marcos = dna.get('marcos') or {}
         hi, hf = _time(marcos.get('hi')), _time(marcos.get('hf'))
```

**`m59_c2_tipo_reserva`** — necessário. Rebase conferido com `git apply --check`.

app/ponto/motor_calculo_v2.py

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2099,5 +2099,5 @@
         if cid is None:
             vinculo_julgado = vinculo
-        tipo = escala if cid is None else getattr(vinculo_julgado, 'tipo_escala', None)
+        tipo = escala if cid is None else getattr(vinculo_julgado, 'tipo_escala', escala)
         cadastro = cadastro_intervalo_do_dia(tipo, dia, celula=celula, vinculo=vinculo_julgado, posicionar=True)
         if cadastro[1] in ('sem cadastro', 'tipo do DNA indisponivel'):
```

**`m60_escala_com_identidade`** — o bloco original não foi fornecido [nao verificado]. Para a proteção contra escala declarada com identidade conhecida e vínculo ausente, o `m60_tipo_sem_vinculo` documentado no x_7 é adequado. Rebase conferido com `git apply --check`. `app/ponto/tests/test_intervalo_pre_assinalado.py:208-212`

app/ponto/motor_calculo_v2.py

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2099,5 +2099,5 @@
         if cid is None:
             vinculo_julgado = vinculo
-        tipo = escala if cid is None else getattr(vinculo_julgado, 'tipo_escala', None)
+        tipo = escala if vinculo is None else getattr(vinculo_julgado, 'tipo_escala', None)
         cadastro = cadastro_intervalo_do_dia(tipo, dia, celula=celula, vinculo=vinculo_julgado, posicionar=True)
         if cadastro[1] in ('sem cadastro', 'tipo do DNA indisponivel'):
```

## FILA

| Item | Situação |
|---|---|
| F1 | DIFF comp 11 e opus final [nao verificado]. |
| F2 | Flag e duração continuam vindo do cadastro atual. `app/ponto/juiz_batida.py:145-147,227` |
| F3 | Passada órfã continua usando data civil e transportando trabalhado. `app/ponto/services/fechamento.py:1050-1055` |
| F4 | Data civil nas demais rubricas. `app/ponto/motor_calculo_v2.py:2792,2950` |
| F5 | Releitura legada de período. `app/ponto/calculador/periodo.py:747-764` |
| F6 | Apurações anteriores ao isolamento por colaborador. `app/ponto/services/fechamento.py:965,1039-1041,1073` |
| F7 | Proteção referencial do tipo nomeado pelo DNA. `app/escala/models.py:1002,1831-1839` |
| F8 | Recusa preexistente do oráculo em dia exclusivamente aberto, já protegida por teste. `app/ponto/tests/test_feriado_um_juiz.py:461-486` |

Pelo delta fornecido, a c59–c61 preservou a `GUARDA_COMPETENCIA` e reutilizou os juízes existentes. A guarda da competência 09 permanece declarada. `app/ponto/services/fechamento.py:39-54`

## Limites da conferência

A cópia contém os sítios examinados, mas `git rev-parse HEAD` devolveu ausência de repositório Git. A identidade independente do hash pedido permanece [nao verificado]. Os sete patches foram conferidos em modo somente leitura. Nenhum arquivo foi criado, editado ou apagado. Houve sobreposição pontual de leituras devido ao truncamento de saídas.

**Invariante (b) ainda impede o aval final**, pelo resto do B1 em `app/ponto/motor_calculo_v2.py:2784`.

## 18/12 04:08 · sessao 2823a07f3a26 · SELOS-LENTOS-CENSO-300 · construtor · origem=Code

Cura implementada e relato entregue em [app/r.md](/home/ronald/wt-codex-selos-lentos-censo-300-035724/app/r.md), com a causa, as sondas e o mutante M1.

- Montagem corrigida em `bin/suite_impacto_host.sh:265-295`.
- Caso RED acrescentado em `bin/tests/test_suite_impacto_host_mundo.sh:340-405`.
- Testes preexistentes com dublês passaram (`test_suite_impacto_host_mundo.sh:330`). [nao verificado]

**Pendência:** o ambiente bloqueou os namespaces do bwrap. RED, verde e mutante reais estão [nao verificado]. [nao verificado]

A separação em commits cabe ao Code, conforme a proibição de executar `git commit` nesta obra. [nao verificado]

## 18/12 04:05 · sessao 0315b7d2e766 · MOTOR-LE-O-TURNO · verificador · origem=Code

RESUMO: verde | fila 5 | proximo: conferir os blocos t7_a/t7_d e rodar a bateria final de mutantes | onde: app/ponto/turnos.py:1276

## 1. Cura conforme o laço

**Os quatro pontos da seção 2 de x_1 foram cumpridos.**

| Exigência | Verificação na t9 |
|---|---|
| O68b consulta a ocupação original | `app/ponto/turnos.py:1075` |
| O95 consulta a ocupação original | `app/ponto/turnos.py:1163` |
| Retirada de `turnos_atuais`, exclusão apenas do próprio turno | `app/ponto/turnos.py:1237,1276-1278` |
| Publicação após O95 e carimbo pelo dia definitivo | `app/ponto/turnos.py:1477-1484,177-189` |

A clausura `_vespera` conserva a lista original durante ambas as chamadas. O68b trabalha sobre uma cópia, substituindo e removendo elementos exclusivamente em `out`. Os turnos abertos sobreviventes conservam sua identidade para a exclusão feita pelo O95. `app/ponto/turnos.py:1040,1083-1085,1149-1168,1477-1480`

Nenhuma consulta de ocupação da véspera à lista modificada sobreviveu nos dois pós-passes. `app/ponto/turnos.py:1075,1163,1276-1278`

## 2. REDs e controles

Os quatro selos conferem integralmente o segundo par, seu dia, `cross_meianoite`, teto, carimbo e leitura do C9.

| Figura | Dia t9 | Cross | Teto | C9 (excesso) | Selo |
|---|---|---|---:|---:|---|
| O95 libera véspera | D+1 | False | 270 | +60 min | `app/ponto/tests/test_teto_vira_aviso.py:121-148` |
| A — O68b libera véspera | D+1 | False | 285 | +15 min | `app/ponto/tests/test_teto_vira_aviso.py:150-177` |
| B — O95 ocupa véspera | D | True | 732 | Ausente | `app/ponto/tests/test_teto_vira_aviso.py:179-205` |
| O68b → O95 | D+1 | False | 285 | +15 min | `app/ponto/tests/test_teto_vira_aviso.py:207-236` |

Na figura B, o primeiro par conserva seu próprio C9 de 48 minutos. O selo exige exatamente esse aviso e a ausência do aviso do segundo par. `app/ponto/tests/test_teto_vira_aviso.py:198-205`

**Mordem na t8.** O dado x_9 registra quatro falhas no RED sem a cura e `rc=0` para os 343 testes da candidata. As quatro falhas coincidem com os quatro selos. Execução e identidade Git da base certificadas independentemente [nao verificado]. [nao verificado]

### Controles preservados

| Controle | Selo |
|---|---|
| Ocupação por outro turno aberto | `app/ponto/tests/test_teto_vira_aviso.py:263-271` |
| Ocupação por turno já encerrado | `app/ponto/tests/test_o195_dia_do_turno_por_envelope.py:149-158` |
| Envelope absoluto de 26 h, inclusive a fronteira | `app/ponto/tests/test_teto_vira_aviso.py:51-98` |
| Envelope inclusivo da véspera | `app/ponto/tests/test_o195_dia_do_turno_por_envelope.py:65-75` |
| Limite subsidiário sem DNA definitivo | `app/ponto/tests/test_teto_vira_aviso.py:273-308` |
| O95 individual, 11h/13h → D+1, 09h30 → D | `app/ponto/tests/test_teto_vira_aviso.py:100-118` |
| O68b individual, mesma expectativa | `app/ponto/tests/test_teto_vira_aviso.py:238-261` |

Nos dois controles individuais, 11h e 13h conservam C9 com teto de 360 minutos. Às 09h30, conservam D e ausência de C9. `app/ponto/tests/test_teto_vira_aviso.py:116-118,258-261`

O GREEN desses controles é sustentado pela execução relatada em x_3 e x_9. Execução independente [nao verificado].

## 3. Mutantes

### Quatro novos — mordem por inspeção

| Mutante | Asserções que o matam |
|---|---|
| `t9_consulta_out_o68b` | Figura A, `app/ponto/tests/test_teto_vira_aviso.py:170` |
| `t9_consulta_out_o95` | Liberação, ocupação e caso misto, `app/ponto/tests/test_teto_vira_aviso.py:141,199,229` |
| `t9_consulta_lista_modificada` | Os quatro casos, `app/ponto/tests/test_teto_vira_aviso.py:141,170,199,229` |
| `t9_publicacao_precoce_o68b` | Caso misto, `app/ponto/tests/test_teto_vira_aviso.py:229` |

O quarto mutante sela especificamente a ordem de publicação, mesmo mantendo a consulta pela clausura. `app/ponto/turnos.py:1477-1480`

Morte efetiva dos quatro na bateria [nao verificado].

### Nove de x_5

O anexo fornece somente os nomes dos patches. A correspondência abaixo é comportamental, inferida dos nomes e dos selos atuais. Equivalência exata dos patches [nao verificado].

| Mutante antigo | Destino |
|---|---|
| `t2_m03_teto_di_rio_volta_a_cortar_no_.patch` | Corte pelo teto diário coberto pela igualdade/+1 min e pausa deslocada. `app/ponto/tests/test_teto_vira_aviso.py:310-316,349-360` |
| `t4_m4_fecho_o95_acima_das_26_h.patch` | Coberto pelo O95 de 26h01. `app/ponto/tests/test_teto_vira_aviso.py:84-98` |
| `t4_m6_teto_di_rio_volta_a_cortar.patch` | Corte diário no O95 e O68b coberto. `app/ponto/tests/test_teto_vira_aviso.py:373-382`, `app/ponto/tests/test_saida_pela_posicao_entre_turnos.py:249-257` |
| `t5-comercial-corte-do-teto.patch` | Coberto pelo comercial com DNA noturno nas três portas. `app/ponto/tests/test_teto_vira_aviso.py:482-528,536-540` |
| `t5-o95-26h-exclusivas.patch` | Coberto pelo fecho às 26h exatas. `app/ponto/tests/test_teto_vira_aviso.py:84-98` |
| `t5-o95-sem-26h.patch` | Coberto pela recusa às 26h01. `app/ponto/tests/test_teto_vira_aviso.py:84-98` |
| `t7_a.patch` | Comportamento e bloco para eventual rebase [nao verificado]. |
| `t7_d.patch` | Comportamento e bloco para eventual rebase [nao verificado]. |
| `t8_vespera_nao_liberada_o95.patch` | **Retirar.** A conservação da ocupação original passou a ser o comportamento exigido. `app/ponto/turnos.py:1163,1276-1278` |

Para `t7_a` e `t7_d`, faltam os diffs originais para decidir pela retirada, substituição ou rebase nomeado [nao verificado].

## 4. Regressão e leitores

**Nenhuma regressão identificada no caminho sem O68b/O95.** O delta conserva o fechamento do laço, `_mk`, o juiz do dia, a fórmula do teto e o carimbo final. Os turnos já fechados são descartados pelas guardas dos pós-passes. `app/ponto/turnos.py:73-89,172-189,312-324,1043-1046,1150-1152,1468-1484`

Leitores identificados:

- `_data_do_turno` tem como chamador de produção `_mk`. `app/ponto/turnos.py:318`.
- Pareamento para motor, histórico do colaborador e turno aberto. `app/ponto/turnos.py:1520,1934,2286`, `app/ponto/motor_calculo_v2.py:551,985`.
- Adaptador de períodos e anomalias. `app/ponto/adaptador_motor.py:36-76`.
- C9, cadastro × realidade e espelho. `app/ponto/services/teto_na_lista.py:56-74`, `app/escala/services/cadastro_realidade.py:427-435`, `app/ponto/services/espelho.py:630`.
- Outros chamadores diretos incluem triagem, lastro, piso de intervalo, diagnóstico de escala, fila por causa, semana do posto e meio período. `app/ponto/services/triagem_batida.py:178`, `app/ponto/services/lastro.py:317`, `app/ponto/services/piso_intervalo.py:48`, `app/ponto/services/diagnostico_escala.py:144`, `app/chamados/services/fila_por_causa.py:197`, `app/escala/services/semana_do_posto.py:120`, `app/escala/services/meio_periodo.py:168`.

## Fila mantida (5)

As três primeiras pendências vêm de x_2. Sua resolução nesta volta [nao verificado].

1. HE crua. `app/ponto/motor_calculo_v2.py:1748,1877,1927`
2. Substituição de períodos pela ata. `app/ponto/motor_calculo_v2.py:678,736`
3. Comentários antigos. `app/config/crons.py:556-558`, `app/ponto/turnos.py:219-222`
4. Certificação dos mutantes, incluindo identificação dos dois patches t7.
5. Lista ao DP das cascatas, incluindo ambas as direções e fronteira de competência. `app/ponto/services/teto_na_lista.py:56-74`

A incidência na frota, colaboradores afetados, rubricas, impacto financeiro e atendimento ao limite do laço permanecem [nao verificado].

**Conclusão:** cura t9 aprovada por inspeção. A cópia não contém metadados Git acessíveis, portanto a identidade do SHA solicitado permanece [nao verificado]. Nenhum arquivo alterado e nenhuma bateria de mutantes executada.

## 18/12 04:01 · sessao fd90ba8ac994 · DESLIGADO-PORTA-DO-CHAMADO · construtor · origem=Code

Entregue [app/r.md](r.md).

**Causa reproduzida em memória.** O teste de fuso recarrega o módulo do PDF, recriando a classe `Marcacoes`. O leitor do teste conservava a referência antiga e devolvia `[]` (`core/tests/test_contract_fuso_uma_fonte.py:88`, `:94`).

Corrigi a referência à classe e preservei as asserções nas três origens, com e sem recarga (`ponto/tests/test_retratada_um_jeito.py:112`, `:238-249`).

O mutante `marcacoes_classe_capturada_no_import` morreu por `AssertionError` nas três origens na sonda em memória. O diff está no relatório.

Suite Django integral [nao verificado], conforme a restrição de acesso ao banco. [nao verificado]

## 18/12 03:54 · sessao 1ebdf86d2424 · O122-ETAPA-2 · construtor · origem=Code

**c12 entregue** em [app/r.md](/home/ronald/wt-codex-o122-etapa-2-035247/app/r.md).

- Removido `para_busca` da assinatura e do chamado do wizard (`app/core/templatetags/hasner_filters.py:239`, `app/templates/escala/_wizard_preview.html:12`).
- Atualizada a impressão da pendência, preservando a classe C e seu motivo (`app/core/juizes.py:1025-1026`).

**Mutantes propostos**

- Restaurar `*, para_busca=False` na assinatura (`app/core/templatetags/hasner_filters.py:239`).
- Restaurar a impressão antiga no registro (`app/core/juizes.py:1025`).

Conferência pontual concluída (`app/r.md:16`). Suíte, mutantes e certificação [nao verificado]. Regeneração dos diagramas a cargo do Code (`app/r.md:18`).

_4088 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
