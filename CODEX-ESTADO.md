# CODEX-ESTADO

> Ultima resposta processada: **23/12/2026 22:51** · publicado em **23/12/2026 22:52** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 23/12 22:51 · sessao 0739001f93b6 · DIA-DA-BATIDA-JUIZ-UNICO · verificador · origem=Code

RESUMO: verde | proximo: medir pela funcao real, em memoria | onde: app/docs/CORTES.md:1221

**Nenhuma divergência bloqueante encontrada.** O aval contém autorização expressa para a medida e preserva a exigência de `!` para construir no motor. (`x_1_aval.txt:1`; `CLAUDE.md:123`)

As referências `x_1` a `x_5` usam a numeração dos anexos fornecidos na mensagem.

## 1. Alcance do aval

O aval libera a tabela, a simulação em memória, a classificação pela regra e o parecer. O trecho decisivo é **“aqui o minuto sai em memoria, sem gravar, em copia descartavel fora da arvore viva”**. (`x_1_aval.txt:1-8`)

A medida do motor recebendo os turnos prontos do juiz fica dentro desse alcance, inclusive diante da zona inviolável do motor. A autorização termina na experimentação em memória. (`CLAUDE.md:123,195-196`; `x_1_aval.txt:1,6`)

Continuam proibidos:

- Construtor, juiz novo, alteração da catraca e reabertura das causas D, F, H e B. (`x_1_aval.txt:9`)
- Alteração do gravado de qualquer competência, uso da sombra durante o ensaio e disputa de recursos com as baterias nomeadas. (`x_1_aval.txt:9`)
- Construção no motor sem novo aval de Ronald. **“Este texto nao da ! para o motor e nao abre construtor.”** (`x_1_aval.txt:1`)

A viabilidade técnica de executar toda a medida sem escrita persistente ainda é [nao verificado].

## 2. Emenda e os três lugares retirados

A emenda é precisa. O corte anterior dizia **“o minuto que muda so sai do DIFF de cada construcao”**. A exceção autoriza obter esse minuto em memória para esta medida específica. (`app/docs/CORTES.md:1221`; `x_1_aval.txt:1`)

Os três lugares continuam com os donos estabelecidos pela V3.

| Lugar | Dono da obra | Classe atual |
|---|---|---|
| Herança | VAO-DA-JORNADA-JUIZ | J — catraca:309 |
| Propositor | Bateria do v3 | J — catraca:313 |
| Oráculo | APOSENTA-ORACULO | J — catraca:254 |

A V3 determina literalmente **“Ficam J na catraca, com o nome de cada um”**. O novo aval determina **“aqui so se medem e nao trocam de dono”**. (`app/docs/CORTES.md:1232`; `x_1_aval.txt:1`)

O reconciliador efetivamente consome o propositor e veta quando todos os turnos abertos consultados apresentam completude posicional. (`app/chamados/reconciliador.py:113-116`)

## 3. Quem mede e quem lê

- **Codex:** censo, ancoragem e sonda pela função real, conferência do aval e verificação de volta. (`CLAUDE.md:327-329`; `app/docs/CORTES.md:1113,1221`)
- **Opus verificador:** leitura dos laudos, classificação pela lei viva, interpretação dos resultados e parecer. O corte explicita **“so a leitura que nao alimenta portao”**. (`app/docs/CORTES.md:1114`)
- **Opus final:** agente distinto, quando houver construção sujeita à certificação. (`app/docs/CORTES.md:1115`; `app/docs/LEIS.md:149`)

A divisão vale até 26/12 às 18:58. (`app/docs/CORTES.md:1112,1116`)

## 4. Referência e os 23 lugares

As duas funções existem na cópia.

- `turnos_do_colab` — **“Julga o histórico e apresenta os turnos cujo dia está em [ini, fim].”** (`app/ponto/turnos.py:1864-1884`)
- `dia_das_batidas` — **“AUTORIDADE do DIA DE CADA BATIDA”**, com resposta por PK. (`app/ponto/turnos.py:3041-3068`)

Ambas consultam `_carregar_dias_das_batidas`. Já `turnos_de_batidas` utiliza a receita de pareamento para batidas previamente carregadas. Portanto, a comparação separada solicitada pelo aval tem fundamento no código. (`app/ponto/turnos.py:1880,3065,1526-1543`)

O motivo do aval também confere:

- O motor alimenta `parear_turnos` com seus parâmetros `AUT_*`. (`app/ponto/motor_calculo_v2.py:559-563`)
- Consulta separadamente os turnos e o mapa de dias. (`app/ponto/motor_calculo_v2.py:2736-2743`)
- O mapa conserva batidas gravadas como entrada. (`app/ponto/motor_calculo_v2.py:993-1004`)
- `periodos_de_turnos` devolve o par `(e_ts, s_ts)` sem o dia no par. (`app/ponto/adaptador_motor.py:79-82`)

### Conferência da catraca

Os 23 lugares de x_4 correspondem ao registro J da cópia, incluindo os cinco ordinais de `e.date()`. A chave do registro contém arquivo, função, expressão e ordinal. (`app/ponto/tests/test_contract_no_batida_date.py:387-406`)

Na tabela abaixo, **catraca** significa `app/ponto/tests/test_contract_no_batida_date.py`. Os caminhos da última coluna são relativos a `app/`.

| Nº x_4 | Expressão | Catraca | Código atual |
|---|---|---|---|
| 1 | Data da entrada | 173 | chamados/services/disputa_emissao.py:810 |
| 2 | Data da saída | 174 | chamados/services/disputa_emissao.py:811 |
| 3 | `locs[_k][0].date()` | 238 | escala/utils.py:1994 |
| 4 | `tu[0].date()` | 254 | ponto/calculador/nucleo.py:220 |
| 5 | Data de `timestamp` | 257 | ponto/janelas.py:100 |
| 6 | `localizar(b.timestamp).date()` | 298 | ponto/motor_calculo_v2.py:635 |
| 7 | `localizar(e).date()` | 299 | ponto/motor_calculo_v2.py:743 |
| 8 | `localizar(k).date()` | 300 | ponto/motor_calculo_v2.py:744 |
| 9 | `_ent.date()` | 301 | ponto/motor_calculo_v2.py:1060 |
| 10 | `quando.date()` | 302 | ponto/motor_calculo_v2.py:1470 |
| 11 | `quando.date()` | 303 | ponto/motor_calculo_v2.py:1556 |
| 12–16 | `e.date()`, ordinais 1–5 | 304 | ponto/motor_calculo_v2.py:2441,2481,2506,2586,2588 |
| 17 | `localizar(entrada).date()` | 305 | ponto/motor_calculo_v2.py:2598 |
| 18 | `entrada_local.date()` | 306 | ponto/motor_calculo_v2.py:2798 |
| 19 | `data_jornada = _prev_dj` | 309 | ponto/motor_calculo_v2.py:2826 |
| 20 | `_tzp.localdate(b.timestamp)` | 313 | ponto/propositor.py:364 |
| 21 | `_data_local(b.timestamp)` | 334 | ponto/services/fechamento.py:255 |
| 22 | Data civil da batida | 338 | ponto/services/fechamento.py:1048 |
| 23 | Data civil do período órfão | 339 | ponto/services/fechamento.py:1094 |

### Deslocamentos e sentidos que a sonda deve respeitar

- As antigas referências `:2663` e `:2691` do MOTOR-14-VOLTA correspondem hoje a `:2798` e `:2826`. (`app/docs/CORTES.md:980`; `app/ponto/motor_calculo_v2.py:2798,2826`)
- A expressão da sobra aparece também em outra função, na linha 843. O lugar registrado é o da linha 1994. (`app/escala/utils.py:843,1409,1994`)
- A segunda ocorrência de `entrada_local.date()` e a segunda de `_data_local(b.timestamp)` são P na catraca atual. (`app/ponto/tests/test_contract_no_batida_date.py:307,335`)
- A herança atual contém condições de cobertura e de virada antes de aplicar `_prev_dj`. (`app/ponto/motor_calculo_v2.py:2800-2826`)
- A guarda `competencia_fechada` considera também a competência civil quando recebe o dia do turno. Seu efeito precisa ser medido pela resposta completa da função. (`app/ponto/janelas.py:100-113`)

A atribuição exata de cada alteração aos três pousos citados é [nao verificado]. A cópia disponível permite conferir o estado final, sem o histórico Git desses commits. [nao verificado]

## 5. Compatibilidade com os cortes e a lei viva

**A medida é compatível com as regras localizadas.**

- **L-085:** “A JORNADA PERTENCE AO DIA DE INICIO”. (`app/docs/LEIS.md:119`)
- **L-099:** “Divergencia tem DONO (ESTRUTURA / CADASTRO / BATIDA)”. (`app/docs/LEIS.md:124`)
- **L-110:** a resposta correta vem da regra aplicada ao cadastro e às batidas, escrita antes da leitura do resultado do código. (`app/docs/LEIS.md:138`)
- A sonda deve chamar a **“FUNCAO REAL (interceptando a escrita)”**. (`.claude/skills/cura-e-selos/SKILL.md:18`)
- F e H continuam encerradas, e B fechada sem abrir. (`app/docs/CORTES.md:440,1484`; `x_5_causas_f_h_b.txt:1-3`)

Quanto ao dado pessoal, a regra é explícita: **“Dado pessoal: nao exportar.”** (`CLAUDE.md:159`)

A leitura por Codex tem via autorizada pelo envelope de sonda, com raspagem anterior à entrega. (`.claude/skills/codex-e-agentes/SKILL.md:16-20`; `bin/codex_pergunta.sh:21-26`)

A saída solicitada por `colNNN`, sem nome nem CPF, é compatível com essa via. (`x_1_aval.txt:4,10`)

As perguntas sem resposta ficam no parecer por determinação expressa deste aval. Continua vigente a moratória de criação de lei. (`x_1_aval.txt:5`; `app/docs/LEIS.md:140`)

## Fila de conferência

1. Autenticidade do hash da cópia e diferenças individuais dos três pousos — [nao verificado].
2. Atualidade das medidas anteriores, os 31 indecidíveis, controle positivo, pessoas sem apuração e resultados das quatro competências — [nao verificado].
3. Disponibilidade da sombra e dos recursos no instante da execução — [nao verificado].

**Parecer sobre o aval: verde.** A medida pode prosseguir dentro dos limites expressos. A hipótese de zerar os 23 lugares permanece [nao verificado]. [nao verificado]

## 23/12 22:51 · sessao 1b218d8e5a05 · PIRAMIDE-DOS-JUIZES · construtor · origem=Code

RESUMO: verde | proximo: certificacao pelo Code e opus, com registro da sobrevivencia de M1 | onde: app/core/juizes.py:1617

### Cura

Seis declarações acrescentadas exclusivamente em `app/core/juizes.py`.

- K10 na camada 2 (:1617).
- `classificar_export` → K10 (:1684).
- K10 → K6 (:1688).
- C19 → flip (:1865).
- C19 → K9 (:1873).
- C19 → K10 (:1875).

O passivo permanece idêntico (`app/core/juizes.py:2032`).

### D4 — Autoridades conferidas

| Composição | Chamada e consumo da autoridade |
|---|---|
| C19 → K9 | `ponto/services/fechamento.py:2074-2075` |
| C19 → K10 | `ponto/services/fechamento.py:2089,1963,1902,1920-1928` |
| C19 → flip | `ponto/services/veredito_celula.py:432-434` |
| K1 → K10 | `folha/export.py:911,1195` e `ponto/services/fechamento.py:1920-1928` |
| K10 → K6 | `folha/services/competencia_paga.py:27,58-62` |

As cinco ligações foram confirmadas pelo percurso estático. A execução efetiva do ramo do flip depende de `com_resolver_f1a` (`app/colaboradores/services/calendario.py:1005`) [nao verificado em execução].

### RED e medição

Medidor x_2 executado localmente com Python `-B`, usando as funções reais do selo (`app/core/management/commands/gerar_diagrama.py:971`).

| Medida | Base | Cura |
|---|---:|---:|
| ERROS | 1 | 0 |
| NOVA | 5 | 0 |
| PASSIVO | 1 | 1 |
| Selo 1 (:51) | Falhou | Passou | [nao verificado]
| Selo 2 (:63) | Passou | Passou | [nao verificado]

Selos em `app/core/tests/test_piramide_dos_juizes.py`. A diferença do passivo retornou `([], [])`, conforme a asserção da linha 60. Suite integral [nao verificado].

### Mutantes

Executados isoladamente em memória.

**M1 — Sobreviveu.** Nenhum dos selos examinados detectou a camada errada. A única saída da K10 é K6, da camada 1. A regra da matriz permite essa ligação (`app/core/management/commands/gerar_diagrama.py:1007-1012`).

```diff
--- a/app/core/juizes.py
+++ b/app/core/juizes.py
@@ -1617 +1617 @@
-    ('fechamento', 'a competencia ja foi paga (TXT vigente ou marca externa ativa)?', 2),
+    ('fechamento', 'a competencia ja foi paga (TXT vigente ou marca externa ativa)?', 1),
```

**M2 — Selo 1 falhou** por `aresta sem declaracao`, C19 → K10 (`app/core/tests/test_piramide_dos_juizes.py:60`).

```diff
--- a/app/core/juizes.py
+++ b/app/core/juizes.py
@@ -1875,2 +1875,0 @@
-    (('chamado', 'quais acoes ainda sao exigiveis para cada instancia de marco do dia, de quem e por quais portas?'),
-     ('fechamento', 'a competencia ja foi paga (TXT vigente ou marca externa ativa)?')),
```

**M3 — Selo 1 falhou** por `aresta sem declaracao`, K10 → K6 (`app/core/tests/test_piramide_dos_juizes.py:60`).

```diff
--- a/app/core/juizes.py
+++ b/app/core/juizes.py
@@ -1688,2 +1688,0 @@
-    (('fechamento', 'a competencia ja foi paga (TXT vigente ou marca externa ativa)?'),
-     ('fechamento', 'a competencia ja foi entregue (lavrada)?')),
```

**LEI-AKITA:** origem=app/core/juizes.py:1617, testemunha=autoridades dos cinco caminhos conferidos, RED=app/core/tests/test_piramide_dos_juizes.py:57, quem-mais-le=app/core/management/commands/gerar_diagrama.py:971, juizes novos=0, padrao=single source of truth / um juiz por pergunta.

A certificação fica a cargo do Code e do opus verificador.

## 23/12 22:51 · sessao 5bc4153973d2 · O121 · verificador · origem=Code

RESUMO: verde | proximo: devolver a reconferencia à sessao | onde: app/docs/LEIS.md:73

### 1. Alcance do aval

O pedido corrigido cabe no aval literal: “uma volta a mais: opcao (a), so as duas leituras na mesma janela de folgas; se cair, encerra e nao reabre” (x_1_aval.txt:1).

A autorização exclui nova volta, alteração da regra de negócio e ampliação para leitores independentes. O pedido preserva esses limites (x_3_brief.md:3,14-16,42; CLAUDE.md:31-32).

### 2. Decisões e gabarito

**A divergência de x_4 com a L-022 foi resolvida.** A lei determina que “Dia fora da foto herda a paridade da folga mais proxima” (app/docs/LEIS.md:73). O código confirma “distancia IMPAR de um dia de folga = trabalho, distancia PAR = folga” (app/escala/models.py:1493-1514).

| Caso | Conferência pela regra |
|---|---|
| Origem e R-1 | 30/11 está a 2 dias de 02/12; 09/12, a 7. **Folga**, conforme o pedido corrigido (x_3_brief.md:6,19). |
| R-2 | 01/01 está a 2 dias de 30/12; 21/12, a 9. **Folga** (x_3_brief.md:20). |
| R-3 | A decisão por mês e por data é compatível com a regra, independentemente da ordem das perguntas (app/escala/models.py:1432-1433,1503-1514). Respostas concretas dos dois candidatos [nao verificado]. |

**J-1 — A margem de 30 dias é suficiente.** Se o mês do candidato contém uma folga, existe pelo menos uma referência a uma distância máxima de 30 dias, pois nenhum mês possui mais de 31 dias. Qualquer referência mais próxima estará dentro dessa margem. O arredondamento posterior somente amplia a janela. A própria cópia registra essa propriedade: “Com folga no próprio mês, a mais próxima está a no máximo 30 dias” (app/escala/services/fase_na_tela.py:179; app/escala/alimentacao.py:94-102).

Os dois exemplos de fevereiro de 2027 estão aritmeticamente corretos (x_3_brief.md:11,22).

**J-2 a J-6 — Compatíveis com o aval.**

- **J-2:** função pura junto ao carregador existente. Este já declara “A JANELA E ARREDONDADA PARA MESES INTEIROS” (app/escala/alimentacao.py:86).
- **J-3:** a alimentação compartilhada e sua correspondente leitura avulsa pertencem ao mesmo calendário. A cópia mostra `_folgas_mes` alimentando `fatos_do_periodo` (app/colaboradores/services/calendario.py:730-744). Os dois chamadores na BASE indicada estão [nao verificado].
- **J-4:** os demais leitores permanecem na fila, respeitando o escopo literal (x_3_brief.md:14; CLAUDE.md:31-32).
- **J-5:** o carregador declara “1 query”. Ampliar suas pontas preserva essa consulta (app/escala/alimentacao.py:83-104). Contagem completa das duas leituras [nao verificado].
- **J-6:** preserva a troca de nome e o restante da cura (x_3_brief.md:16).

Os controles também respeitam a regra existente: `return cel.trabalha` quando há célula e decisão pela âncora ou ciclo quando inexiste foto no próprio mês (app/escala/models.py:1241-1243,1430-1446,1515-1516).

### 3. Teto e saída

Ambos estão escritos literalmente: “1 volta extra, a ultima” e “Se cair, a obra encerra e nao reabre” (x_3_brief.md:3). Atende à exigência de apetite escrito (CLAUDE.md:277-280).

### 4. Leis e cortes vivos

Nenhum impedimento de escopo identificado para a construção em cópia:

- A L-126 autoriza “CONSTRUIR cura de negocio em COPIA PROPRIA” (app/docs/LEIS.md:149).
- O corte vigente atribui ao Codex “tudo o que alimenta portao: construir; conferir aval” (app/docs/CORTES.md:1113).
- A L-110 determina que “o codigo de hoje nao e gabarito do codigo novo”. O gabarito corrigido atende à regra (app/docs/LEIS.md:73,138).
- A reconferência verde integra o portão anterior ao construtor (CLAUDE.md:239-241). [nao verificado]

### Fila e limites

- A cópia disponível apresenta a consulta avulsa em app/escala/utils.py:1586. A implementação de `CargaDaJanela.folgas_foto` na BASE `0d0750b` permanece [nao verificado].
- R-3 ainda carece de datas e respostas concretas no enunciado (x_3_brief.md:21).
- O leitor independente de `fatos_do_periodo` continua consultando sem margem (app/ponto/precedencia.py:397), abrangido pela fila de J-4.
- RED efetivo, mutantes, resultados de produção e disponibilidade operacional para abertura imediata [nao verificado].

## 23/12 22:03 · sessao 030e3adb5220 · FOLGA-TRABALHADA-RESOLVE · construtor · origem=Code

RESUMO: achado | proximo: sessão executar RED na BASE, bateria, mutantes e sombra | onde: app/ponto/tests/test_folga_trabalhada_resolve.py:110

## Construção

- **Ato avulso:** ordenação E,S,E,S pelo histórico apurável, com proteção dos turnos vizinhos e lavratura de `trabalhou`. `app/ponto/services/veredito_celula.py:544,608`
- **Guardas financeiras:** K10, C20 e composição existente de K9/F6, com recusa textual e destino DP. `app/ponto/services/veredito_celula.py:498`
- **Oferta comum:** calendário corrente, customizado e consulta plural. Exclusão da seleção coletiva. `app/colaboradores/services/calendario.py:96,275,1033`, `app/templates/colaboradores/partials/_calendario_grade.html:157`
- **Atomicidade financeira:** recálculo síncrono, propagação da falha e releitura após a lavratura. `app/ponto/services/veredito_celula.py:833-878`

### Arquivos adicionais necessários

| Arquivo | Motivo |
|---|---|
| `app/ponto/services/flip_batida.py:10` | Permitir que o ato agrupado assuma o recálculo síncrono. |
| `app/ponto/registro_batida.py:343` | Evitar recálculo posterior duplicado e exigir trilha estrita nesse ato. |
| `app/ponto/portas/celula.py:1466` | Permitir geração da célula ausente dentro da mesma unidade financeira. |

## REDs e mutantes

Foram escritos **25 métodos de teste**, com validação sintática por AST. Execução, vermelho na BASE e morte dos mutantes [nao verificado]. [nao verificado]

Na tabela, as linhas de teste pertencem a `app/ponto/tests/test_folga_trabalhada_resolve.py`.

| Caso | Asserção prevista para o RED | Mutante a executar |
|---|---|---|
| R1 | 124, 128-144 | Suprimir a oferta, inverter incorretamente ou alterar PK/horário. |
| R2 | 106-108, 150-162 | Exigir inversão para lavrar ou omitir a decisão humana. |
| R3 | 168-177 | Contar apenas marcas exibidas ou aceitar quantidade ímpar/zero. |
| R4 | 184-188 | Incluir retratada no universo apurável. |
| R5 | 197 | Remover a guarda de marca intocável. |
| R6 | 211-223 | Substituir a natureza efetiva por `CelulaDia.trabalha`. |
| R7 | 234-239, 268 | Atribuir pelo dia civil ou omitir proteção da outra competência. |
| R8 | 252-256 | Suprimir a comparação das atribuições e assinaturas vizinhas. |
| R9 | 297-298, 496-497 | Dispensar releitura da natureza ou da empresa sob trava. |
| R10 | 312, 499-559 | Dispensar a trava comum ou deixar o mensal para depois do commit. | [nao verificado]
| R11 | 340-346 | Substituir K10 por K6, retirar uma guarda ou registrar encaminhamento. |
| R12 | 102, 364-384 | Retirar o rollback após falha no flip, lavratura ou mensal. |
| R13 | 154-155, 344-346 | Retirar o retorno idempotente ou registrar repetidamente a recusa. |
| R14 | 391 | Identificar lote apenas por `len(datas)`. |
| R15 | 398-399 | Alterar o ramo de trabalho incompleto. Controle esperado verde na BASE. | [nao verificado]
| R16 | 411-421 | Omitir o atalho corrente, a consulta plural ou a exclusão do checkbox. |

## Censo

- Atribuição e geometria continuam consumindo o juiz de turnos. `app/ponto/turnos.py:2997,3041,3154`
- Os leitores do Resolver incluem o perfil, drawer e tarefa do dia. `app/colaboradores/views.py:2146`, `app/colaboradores/services/drawer.py:142`, `app/chamados/services/tarefa_do_dia.py:781`
- O escritor da decisão permanece `lavrar_veredito`, e o escritor financeiro permanece `recalcular_por_evento`. `app/ponto/portas/celula.py:1700`, `app/ponto/services/fechamento.py:2312`

## Caso de origem

| Caso | Resultado exigido | Evidência |
|---|---:|---|
| col444, 20/12/2026 | 217 → 569 min | `x_1_alcance.txt:16` |
| col899, 01/11/2026 | 122 → 542 min | `x_1_alcance.txt:3` |
| col502, 10/10/2026 | Recusa pela competência protegida, destino DP | Fonte específica da proteção [nao verificado] |

PKs antes/depois, lavratura e resultados na sombra [nao verificado].

## Saldo com dono

- **Code e opus:** execução dos REDs, bateria, mutantes, inteira e certificação dos três casos de origem [nao verificado].
- **O121-GERAR-TXT-F2:** serialização da aprovação individual, coletiva, tranca e publicação, conforme o recorte do brief. `app/ponto/services/fechamento.py:1646,1658,1784`

`LEI-AKITA: origem=veredito_celula/resolver_dia_oferecido, testemunha=grade_dia/A2/D4/dia_das_batidas/batidas_apuraveis/K10/F6/C20/K9, RED=app/ponto/tests/test_folga_trabalhada_resolve.py, quem-mais-le=calendario/atalho_corrente/consulta_plural/tarefa_do_dia/Resolver_avulso_e_lote, juizes novos=0, padrao=Single Writer Principle`

## 23/12 21:41 · sessao d61be85dfe50 · IA-LEITURAS-LENTAS · leitura · origem=Code

RESUMO: achado | proximo: após K1, RED de equivalência e teto de consultas | onde: app/chamados/services/fila.py:134

# DOSSIE — IA-LEITURAS-LENTAS

**Aval:** abrir atrás da K1, teto de duas voltas, mesma resposta. Dossiê anterior ao construtor. `x_1_aval.txt:1`, `x_2_linha_backlog.md:1`, `.claude/skills/fila-e-dossie/SKILL.md:32-35`.

**Parecer:** vale a obra. Em idade, basta dispensar um cálculo que o assistente descarta. Em causa, existe alimentação em lote para os principais pontos de repetição. `mensageria/nucleo/ferramentas.py:1166-1190`, `app/chamados/services/fio.py:165-194`, `app/chamados/juizes.py:1308-1332`.

## 1. Mapa das leituras

O chat e a API do assistente montam o contexto antes de chamar `copiloto.responder()`. `mensageria/nucleo/views.py:100-102,145-147`.

| Quando | Leitura |
|---|---|
| Toda pergunta | Operação, saúde, prontidão da folha, fábrica, fonte da jornada, telas, ausências, férias, desvios de escala e pendências de cadastro. `mensageria/nucleo/ferramentas.py:379-402` |
| Pergunta comum | Fila-idade, fila-gestão e fila-decidir. `mensageria/nucleo/ferramentas.py:384-390,1155-1157` |
| Pergunta de estratégia | Fila-por-causa substitui o bloco de fila por idade e verbo. Possui cache existente de 300 segundos por cliente. `mensageria/nucleo/ferramentas.py:1448-1472,1558-1566` |
| Perguntas específicas | Lote, escala, revisão semanal, histórico, pessoa, dia, frota do dia, diagnóstico, horas extras e demais ferramentas condicionais. `mensageria/nucleo/ferramentas.py:391-434` |

A participação das demais leituras no tempo total está [nao verificado].

### Caminhos das duas leituras da obra

| Leitor | Caminho |
|---|---|
| Assistente — idade | `como_esta_a_fila` → `core_client.fila_idade` → GET `/api/mensageria/fila-idade/` → `idade_e_vazao` → `qs_na_fila`, `qs_vivos`, `ChamadoColaborador`, juízes do dia e partição por verbo. `mensageria/nucleo/ferramentas.py:1155-1157`, `mensageria/nucleo/core_client.py:397-399`, `app/api/views_mensageria.py:669-686`, `app/chamados/services/fila.py:88-142` |
| Assistente — causa | `estrategia_da_pergunta` → `fila_por_causa` → GET `/api/mensageria/fila-por-causa/` → `quadro(top=3)` → `particionar` → `toques(p=...)`. `mensageria/nucleo/ferramentas.py:1558-1566`, `mensageria/nucleo/core_client.py:249-251`, `app/api/views_mensageria.py:1611-1633` |
| Tela da Central | Compartilha a fonte da fila e a partição por verbo. `app/chamados/views.py:865-940`, `app/chamados/services/painel.py:212-232` |
| Cron da navbar | `lavrar_badge_navbar` → `particionar` → `toques` e `bloqueios_para_fechar` → `PlacarNavbar.payload_placar`. A cada cinco minutos. `app/core/management/commands/lavrar_badge_navbar.py:58-93`, `app/config/crons.py:411-412` |
| Revisão semanal | API e cron → `revisao_semanal_supervisao` → `linhas_para_a_pauta` → `toques`. `app/api/views_mensageria.py:2231-2253`, `app/ponto/management/commands/vigiar_familia_escala.py:21-36`, `app/escala/services/fase_12x36.py:267-278` |
| Comandos | `fila_por_causa` → `quadro`; `validar_classe_a` → `particionar`; `pre_fechamento` → `bloqueios_para_fechar`. `app/chamados/management/commands/fila_por_causa.py:12-26`, `app/chamados/management/commands/validar_classe_a.py:55-96`, `app/folha/management/commands/pre_fechamento.py:42-63` |

## 2. Onde nasce o custo

### Fila-idade

A sonda fornecida mede:

| Trecho | Tempo total | Consultas |
|---|---:|---:|
| Idade inteira | 23,58 s | 6.320 |
| `_sem_dia()` | 15,62 s | 6.303 |
| `por_verbo()` | 0,92 s | 3 |

`x_4_sonda_leituras.txt:5-11`.

O caminho das consultas repetidas é:

1. `idade_e_vazao()` chama `_sem_dia()`. `app/chamados/services/fila.py:134`.
2. `chamados_sem_dia_do_fato()` carrega somente `id`, `celula_id`, `contexto_json` e `modulo_origem`. `app/chamados/services/juizes_do_dia.py:92-94`.
3. `dias_do_fato()` percorre os chamados e chama `dia_do_fato(c, fortes=True)`. `app/chamados/juizes.py:177-194`.
4. O acesso a `chamado.celula.data` busca individualmente a célula pelo PK. O degrau de contexto fraco também pode buscar `colaborador_id`, omitido da carga inicial. `app/chamados/juizes.py:102-105,144-174`.

A sonda confirma 5.967 consultas unitárias de `CelulaDia` e 323 consultas de `ChamadoColaborador`. `x_4_sonda_leituras.txt:6-10`.

**O assistente usa:** `em_aberto`, `por_idade`, `mais_antigos_que_45_dias`, `vazao.ultimos_7_dias`, `por_categoria` e `por_verbo`. `mensageria/nucleo/ferramentas.py:1166-1181`.

**São calculados e descartados:** `sem_dia_do_fato`, `arquivados`, `registrados` e a vazão de 30 dias. `app/chamados/services/fila.py:104-142`, `mensageria/nucleo/ferramentas.py:1166-1190`.

### Fila-por-causa

| Trecho | Tempo total | Consultas |
|---|---:|---:|
| `quadro(top=3)` | 121,13 s | 36.490 |
| `particionar()` isolado | 129,12 s | 36.490 |
| `toques()` com partição pronta | 11,09 s | 12 |

`x_4_sonda_leituras.txt:12-18`. São medições separadas.

As repetições nascem em quatro lugares.

- `particionar()` carrega a fila e chama `dias_do_fato()`, sem carregar conjuntamente a relação `celula`. `app/chamados/services/fila_por_causa.py:160-162`, `app/chamados/juizes.py:104-105`.
- No laço por chamado, `_gaveta_de()` chama `_disputa_do_chamado()`. Este executa `disputas_do_chamado_em_lote()` com um único PK, buscando disputa aberta pelo container ou pelo destino da pergunta. `app/chamados/services/fila_por_causa.py:206-227`, `app/chamados/services/fio.py:121-194`.
- Havendo disputa aberta, `respostas_sem_veredito()` carrega perguntas, decisões e consulta a tranca da competência pelo juiz existente. O caminho avulso chega a `PeriodoFechado`, pela empresa, mês e ano, com `reaberto_em` nulo. `app/chamados/models.py:2082-2135`, `app/chamados/juizes.py:1092-1114,1197-1203`, `app/ponto/services/fechamento.py:1848-1854`.
- `toques()` recebe a partição com o mapa `dias` pronto e volta a executar `dias_do_fato()` sobre os chamados. `app/chamados/services/fila_por_causa.py:211,318-319`.

A sonda confirma 5.708 consultas repetidas de `PeriodoFechado` e 5.212 de `DisputaSupervisao`. Juntas, são 10.920 consultas. O SQL inteiro de `quadro` consumiu 22,90 s, com 98,23 s fora do SQL. A parcela do custo de materialização ORM e cálculo atribuível a cada repetição está [nao verificado]. `x_4_sonda_leituras.txt:12-14`.

O assistente recebe as gavetas completas, nomes, donos, ações, quantidades, toques, alavancas e data da leitura. O piso determinístico também consome esses resultados. `app/api/views_mensageria.py:1612-1633`, `mensageria/nucleo/ferramentas.py:1465-1472`, `mensageria/nucleo/copiloto.py:701-720`.

## 3. Censo fechado dos leitores

Censo dos chamadores produtivos encontrados para as funções candidatas à mudança na cópia.

| Função | Leitor e campos consumidos |
|---|---|
| `_sem_dia` | `idade_e_vazao`, campo `sem_dia_do_fato` inteiro. `app/chamados/services/fila.py:134` |
| `idade_e_vazao` | `api_mensageria_fila_idade`, resposta integral. `app/api/views_mensageria.py:686` |
| `core_client.fila_idade` | `como_esta_a_fila`, os seis campos discriminados no item 2. `mensageria/nucleo/ferramentas.py:1156-1190` |
| `_gaveta_de` | `particionar`, chave da gaveta na qual deposita o chamado. `app/chamados/services/fila_por_causa.py:206-211` |
| `particionar` | `quadro`, campos `total`, `gavetas`, `lido_em`; `toques`, `total`, `gavetas`; `bloqueios_para_fechar`, `gavetas`, `dias`; `validar_classe_a`, gaveta `respondido_a_decidir`. `app/chamados/services/fila_por_causa.py:278-337,349-386`, `app/chamados/management/commands/validar_classe_a.py:55-96` |
| `particionar` | Cron da navbar, que entrega a partição inteira a `toques` e `bloqueios_para_fechar`. `app/core/management/commands/lavrar_badge_navbar.py:58-65` |
| `quadro` | API da mensageria, todos os campos e `_particao`; comando manual, `total`, linhas, rótulos, donos, ações, colaboradores e nomes mais frequentes. `app/api/views_mensageria.py:1612-1633`, `app/chamados/management/commands/fila_por_causa.py:12-26` |
| `toques` | API, `gavetas.chave`, `toques`, `agrupado_por`, `n`, `meta`; navbar, `n`, `chamados`, `solicitacoes`; pauta semanal, `n`, `meta`, `grade_errada.chamados` e `grade_errada.toques`. `app/api/views_mensageria.py:1616-1633`, `app/core/management/commands/lavrar_badge_navbar.py:63-78`, `app/chamados/services/fila_por_causa.py:389-411` |

O oráculo de avaliação usa `como_esta_a_fila` e `fila_por_causa`. A reconciliação dos alertas usa `o_que_a_fila_pede.verbo` e `total`. `eval/oraculo.py:20,32`, `mensageria/nucleo/ferramentas.py:313-330`.

Há testes consumidores do contrato integral de idade, da equivalência com a lista e da exclusividade das gavetas. `app/api/tests/test_api_mensageria_fila.py:56-88,159-190`, `app/chamados/tests/test_f9_contador_bate_com_a_lista.py:181-213`, `app/chamados/tests/test_fila_por_causa.py:124-171`.

Consumidores externos à cópia estão [nao verificado].

## 4. Leis herdadas

| Lei | Consequência para a obra |
|---|---|
| L-001 / LEI-AKITA 1 | Curar a alimentação na origem das consultas repetidas. `app/docs/LEIS.md:59`, `CLAUDE.md:11-13` |
| L-002 / LEI-AKITA 2 | Entregar os fatos aos mesmos juízes, preservando a autoridade. `app/docs/LEIS.md:60`, `CLAUDE.md:14-16` |
| L-003 / LEI-AKITA 8 | Medir pela função real, com o universo correspondente. `app/docs/LEIS.md:61`, `CLAUDE.md:29-30` |
| L-004 | Respeitar literalmente o aval e o teto de duas voltas. `app/docs/LEIS.md:62` |
| L-061 | Ler a célula e a ata pela autoridade existente. `app/docs/LEIS.md:97` |
| L-090 | Competência determinada pela janela da empresa. `app/docs/LEIS.md:125` |
| L-110 | RED escrito pela regra. O DIFF desta obra comprova preservação do resultado. `app/docs/LEIS.md:138`, `CLAUDE.md:39-58` |
| L-123 e L-128 | Padrão declarado; relógio fornecido à prova. `app/docs/LEIS.md:146,152` |
| L-130 | Pergunta respondida exige instante e texto. `app/docs/LEIS.md:153` |

Cortes aplicáveis: LEI-AKITA, padrão na cura, autoridade de tranca e autoridade de resposta sem veredito. `app/docs/CORTES.md:468,589,642,651`.

## 5. Contrato de entrada

| Grandeza | Fonte, unidade e universo |
|---|---|
| Estoque e idade | Um `ChamadoColaborador` em cobrança: `aberto` ou `em_analise`, excluído silêncio futuro. Idade desde `criado_em`. `app/chamados/catalogo/motor.py:24-32`, `app/chamados/services/painel.py:135-190`, `app/chamados/services/fila.py:91-101` |
| Vivos | Inclui `registrado`. É o universo de `por_verbo` e do contador de chamados sem dia. `app/chamados/services/fila.py:117-142`, `app/chamados/services/juizes_do_dia.py:92-100` |
| Vazão | Toda a tabela, por `criado_em` e `resolvido_em` nos últimos 7 e 30 dias. `app/chamados/services/fila.py:104-110` |
| Dia do fato | Célula, data declarada, batida identificada, disputa e contexto fraco, pela ordem do juiz existente. `app/chamados/juizes.py:90-238` |
| Causa | Uma gaveta por chamado em cobrança. Batidas apuráveis, células de trabalho, vínculo do dia, feriado, fase lavrada e disputa eleita. `app/chamados/services/fila_por_causa.py:139-275` |
| Toque | Dependendo da gaveta, um chamado, um colaborador ou um colaborador por semana ISO. `app/chamados/services/fila_por_causa.py:68-90,295-337` |

**Escala medida na sombra:** 6.881 vivos, dos quais 5.664 na fila. `x_4_sonda_leituras.txt:4`.

O relógio participa da idade, vazão, vencimento do silêncio, horizonte da fase, competência e `lido_em`. `app/chamados/services/fila.py:91-141`, `app/chamados/services/painel.py:158-190`, `app/chamados/services/fila_por_causa.py:157-211,362-377`.

Entre duas leituras podem mudar o estado do chamado, o silêncio, a disputa, a célula, as respostas, a tranca e os atos humanos posteriores a ela. `app/chamados/models.py:66-107,2082-2135`, `app/chamados/juizes.py:1140-1145,1197-1218`.

## 6. Desenho mínimo

### Idade — dispensar o cálculo descartado

Permitir que a chamada feita por `como_esta_a_fila()` solicite a resposta sem executar `_sem_dia()`. Preservar a resposta integral como padrão de `idade_e_vazao()` e da API para os demais leitores. `app/chamados/services/fila.py:78-142`, `app/api/views_mensageria.py:669-686`, `mensageria/nucleo/ferramentas.py:1155-1190`.

**Ganho estimado pela sonda:** 23,58 − 15,62 = **7,96 s restantes**, economia aproximada de 66% do tempo e 6.303 consultas. Resultado posterior à mudança [nao verificado]. `x_4_sonda_leituras.txt:5-10`.

### Causa — alimentar os mesmos juízes

1. Carregar a célula junto com os chamados entregues a `dias_do_fato()`. O juiz já recebe a lista de chamados e possui os degraus em lote para batidas identificadas e disputas. `app/chamados/services/fila_por_causa.py:160-162`, `app/chamados/juizes.py:177-238`.
2. Chamar `disputas_do_chamado_em_lote()` uma vez para os PKs da fila. A busca existente elege a disputa com até duas consultas. `app/chamados/services/fio.py:165-194`.
3. Carregar todas as perguntas das disputas eleitas e suas decisões. `respostas_sem_veredito(perguntas=...)` já aceita a carga pronta e delega ao corpo único `sem_veredito_entre`. `app/chamados/models.py:2082-2135`.
4. Alimentar a tranca pela porta existente `tranca_da_consulta(perguntas)`, usando as mesmas instâncias. Ela chama `dias_trancados()` em lote. `app/chamados/juizes.py:1308-1332`.
5. Entregar o resultado dos juízes à `_gaveta_de()`, preservando a precedência atual de suas gavetas. Reaproveitar `p['dias']` em `toques()`, como `bloqueios_para_fechar()` já faz. `app/chamados/services/fila_por_causa.py:214-275,318-319,364-367`.

**Assinaturas:** `_gaveta_de` já recebe dias, turnos, previstos, feriados, fase e a função de eleição de disputa. A alteração privada mais direta é receber também o resultado pronto do juiz de respostas sem veredito. Os juízes de eleição, respostas e tranca possuem entradas existentes em lote. `app/chamados/services/fila_por_causa.py:214-227`, `app/chamados/models.py:2095-2135`, `app/chamados/services/fio.py:165-194`.

**Limite encontrado:** `dias_trancados()` ainda consulta por empresa × competência distinta. O degrau fraco de `dias_do_fato()` também pode carregar histórico individualmente para uma tentativa por timestamp. Uma porta em lote para várias tentativas está [nao verificado]. `app/chamados/juizes.py:144-174,1197-1203`, `app/ponto/turnos.py:3084-3110`.

Eliminar a releitura de dias em `toques()` pode economizar parte dos 11,09 s medidos. O ganho final de causa está [nao verificado]. `x_4_sonda_leituras.txt:15`.

## 7. Prova da mesma resposta

**Proposta de prova na sombra, execução [nao verificado].**

1. Fixar uma fotografia consistente do banco e um único `agora`, incluindo `localdate`. Executar a versão anterior e a candidata com instâncias ORM novas, evitando que a primeira leitura aqueça a segunda. `app/docs/GLOSSARIO.md:20,31`, `app/chamados/juizes.py:1269-1332`.
2. Percorrer a frota inteira pelas funções reais `idade_e_vazao`, `particionar`, `quadro` e `toques`. `app/chamados/services/fila.py:88-142`, `app/chamados/services/fila_por_causa.py:139-337`.
3. Comparar campo a campo:

| Saída | Igualdade exigida |
|---|---|
| API padrão de idade | JSON integral, inclusive `sem_dia_do_fato`. `app/chamados/services/fila.py:123-142` |
| Contexto do assistente | `como_esta_a_fila` integral e alertas reconciliados. `mensageria/nucleo/ferramentas.py:313-330,1166-1190` |
| Partição de causa | PK de cada chamado na mesma gaveta, mapa de dias, total e ordem. `app/chamados/services/fila_por_causa.py:206-211` |
| Quadro e toques | Todos os campos, nomes, ordem, meta, alavanca, arredondamento e `lido_em`. `app/chamados/services/fila_por_causa.py:278-337`, `app/api/views_mensageria.py:1616-1633` |
| Leitores derivados | Bloqueios por empresa, linhas da pauta e piso determinístico da estratégia. `app/chamados/services/fila_por_causa.py:349-411`, `mensageria/nucleo/copiloto.py:701-720` |

**Teto de consultas:** escrever RED com `CaptureQueriesContext`, comparando um chamado com muitos chamados, incluindo colaboradores distintos sob as mesmas chaves de empresa e competência. Contar a execução integral e exigir que o número de consultas permaneça constante nesse crescimento. Já existe teste desse padrão para o juiz da tranca. `app/chamados/tests/test_e2_tarefa_do_dia.py:1197-1210`.

Repetir com os casos de contexto fraco e empresas/competências distintas. A constância universal do custo ainda está [nao verificado].

## 8. Matriz RED

| Caso | Resposta da regra |
|---|---|
| Chamado sem dono atribuído | Permanece na fila, contabilizado como fila geral sem responsável. O colaborador é FK obrigatória. `app/chamados/models.py:52,78-80`, `app/chamados/services/fila.py:145-182` |
| Sem data | O contador completo declara ausência de dia. Em causa, preservar a precedência das gavetas e a distinção entre revisão de cadastro, sem dia por natureza e sem dia apurável. Semana desconhecida agrupa por PK. `app/chamados/services/juizes_do_dia.py:94-100`, `app/chamados/services/fila_por_causa.py:214-275,295-301` |
| Encerrado no meio | Encerrado antes da seleção fica fora. Depois da materialização da lista, permanece naquela fotografia carregada. Comparar ambas as versões no mesmo corte. `app/chamados/services/painel.py:158-190`, `app/chamados/services/fila_por_causa.py:160-162,206-211`. Equivalência sob alterações concorrentes entre consultas [nao verificado]. |
| Com pergunta filha | Eleger primeiro a disputa aberta do container. Na ausência, eleger a disputa aberta da pergunta de maior PK destinada ao chamado. Julgar todas as perguntas da disputa eleita. `app/chamados/services/fio.py:165-194`, `app/chamados/models.py:2095-2135` |
| Colaborador desligado | Se o chamado permanece no universo de cobrança, conta. A seleção da fila utiliza estado e silêncio do chamado. `app/chamados/services/painel.py:135-190` |
| Duas empresas | Manter a competência de cada empresa, o vínculo do dia e a identidade do colaborador no toque. `app/chamados/services/fila_por_causa.py:168-182,295-301,370-386`, `app/chamados/juizes.py:1197-1203` |
| Lista vazia | Totais e faixas zerados; partição por verbo vazia; gavetas de causa zeradas, toques zero e meta 100. `app/chamados/services/fila.py:53-67,94-142`, `app/chamados/services/fila_por_causa.py:206-211,278-337` |

## 9. Arquivos candidatos e obras vivas

Arquivos candidatos à intervenção mínima, conforme os caminhos identificados:

- `mensageria/nucleo/ferramentas.py:1156` e `mensageria/nucleo/core_client.py:397-399`.
- `app/api/views_mensageria.py:669-686`.
- `app/chamados/services/fila.py:88-142`.
- `app/chamados/services/fila_por_causa.py:139-337`.
- Testes de idade, causa e equivalência em `app/api/tests/test_api_mensageria_fila.py:52-88` e `app/chamados/tests/test_fila_por_causa.py:124-237`.

| Obra viva | Relação |
|---|---|
| ORDEM-CADASTRO-CELULA | K1 reduzida a cobrança e marco, prioridade anterior a esta obra. `app/docs/BACKLOG.md:2232`, `x_1_aval.txt:1` |
| IA-RESPONDE-INDISPONIVEL | Obra que originou a medição. Arquivos em voo [nao verificado]. `x_2_linha_backlog.md:1` |
| O121 | Fatia sobre lentidão de calendário e gaveta. Sobreposição direta [nao verificado]. `app/docs/BACKLOG.md:1414-1415` |
| O196 | Relavratura de fechamento mensal e diário. Sobreposição direta [nao verificado]. `app/docs/BACKLOG.md:1663` |
| FOLGA-TRABALHADA-RESOLVE | Dependente da K1 e do juiz do dia. `app/docs/BACKLOG.md:1165` |
| PIRAMIDE-DOS-JUIZES | Migração por camada após P3. Preservar as autoridades registradas. `app/docs/BACKLOG.md:2421`, `app/docs/CORTES.md:970` |
| V3-BATERIA | Casos do motor pela regra. Sobreposição direta [nao verificado]. `app/docs/BACKLOG.md:1779` |

Reconfirmar o censo no código após o pouso da K1. `x_1_aval.txt:1`, `.claude/skills/fila-e-dossie/SKILL.md:35`.

## 10. Perguntas de lei

**0 — abre após K1.** A mudança está restrita à alimentação e ao trabalho de leitura necessário, conforme o aval. `x_1_aval.txt:1`, `CLAUDE.md:197-207`.

**Padrão:** `single source of truth / um juiz por pergunta`. `app/docs/PLANO-PADROES.md:55-62`.

## 11. Contra e teto

A saída mais barata para idade já está identificada e deve vir primeiro.

[truncado em 20000 de 20812 caracteres]

## 23/12 21:38 · sessao 06179269c630 · - · - · origem=Ronald (tmux)

## Fila por causa

**A origem das consultas individuais** é o laço de `particionar`, que passa `_disputa_do_chamado` para `_gaveta_de`. O seletor executa uma busca em lote com apenas um chamado. A classificação também carrega as perguntas e decisões da disputa e consulta a tranca da competência. `app/chamados/services/fila_por_causa.py:206-227`, `app/chamados/services/fio.py:121-194`, `app/chamados/models.py:2082-2135`.

O código já oferece a alimentação necessária:

- `disputas_do_chamado_em_lote`, até duas consultas, preservando a precedência da disputa própria aberta e o desempate da pergunta de destino. `app/chamados/services/fio.py:165-194`.
- `respostas_sem_veredito(perguntas=...)` e `sem_veredito_entre` aceitam perguntas previamente carregadas, com os atos em `Prefetch`. `app/chamados/models.py:2095-2135`.
- `tranca_da_consulta` e `dias_trancados` fornecem o julgamento em lote da tranca, com escopo de uma leitura. `app/chamados/juizes.py:1126-1218,1308-1332`.
- A partição já devolve `dias`, mas `toques` recalcula. `bloqueios_para_fechar` já usa o mapa pronto, com fallback quando ausente. `app/chamados/services/fila_por_causa.py:211,318-319,363-367`.

A menor alteração concentra-se em `fila_por_causa.py`, usando esses carregadores e os mesmos juízes. A assinatura privada de `_gaveta_de` pode receber os vereditos das disputas preparados, preservando a eleição, os degraus e o universo de perguntas da disputa inteira. `app/chamados/services/fila_por_causa.py:209-275`, `app/chamados/models.py:2095-2135`.

### Censo de leitores

| Função | Leitores e campos |
|---|---|
| `particionar` | `quadro`: gavetas, nomes, total, lido_em; `toques`: gavetas, pk, colaborador_id, dias, total; `bloqueios_para_fechar`: dias, gavetas, pk, empresa_id. `app/chamados/services/fila_por_causa.py:278-337,363-386` |
| `particionar` | Comando `validar_classe_a`: gaveta `respondido_a_decidir`, com releitura da disputa e perguntas. `app/chamados/management/commands/validar_classe_a.py:55-96` |
| `quadro` | API repassa total, linhas, lido_em, incorpora toques/agrupamento/alavanca e ordena. Comando manual lê total, rótulo, n, colaboradores, dono, ação e top. `app/api/views_mensageria.py:1612-1633`, `app/chamados/management/commands/fila_por_causa.py:12-26` |
| `toques` | API lê gavetas.chave/toques/agrupado_por, n/meta. Lavra da navbar lê n/chamados/solicitacoes. Pauta lê grade_errada.chamados/toques e n/meta. `app/api/views_mensageria.py:1616-1632`, `app/core/management/commands/lavrar_badge_navbar.py:63-78`, `app/chamados/services/fila_por_causa.py:395-411` |
| `bloqueios_para_fechar` | Lavra da navbar lê n/por_empresa.*.n; pré-fechamento lê n/por_empresa.*.n/gavetas. `app/core/management/commands/lavrar_badge_navbar.py:65-67`, `app/folha/management/commands/pre_fechamento.py:42-63` |

A revisão semanal também paga a partição por `linhas_para_a_pauta`, tanto pelo comando cronificado quanto pela ferramenta condicional da mensageria. `app/escala/services/fase_12x36.py:245-280`, `app/ponto/management/commands/vigiar_familia_escala.py:21-36`, `app/config/crons.py:795`, `app/api/views_mensageria.py:2231-2253`, `mensageria/nucleo/ferramentas.py:918-937`.

### Limites da prova

A sonda mede 36.490 consultas no quadro e 11,09 s para toques sobre partição pronta. As duas consultas destacadas somam 10.920 execuções e 2,95 s de SQL. O ganho final de parede permanece [nao verificado]. `x_4_sonda_leituras.txt` (anexo).

Há ainda um ramo individual de recuperação do dia por tentativa, que chama o carregador de histórico de batidas para um colaborador e janela de três dias. A frequência desse ramo no acervo e uma porta de alimentação em lote para esse caso estão [nao verificado]. `app/chamados/juizes.py:144-174`, `app/ponto/turnos.py:3084-3110`.

Um teto constante deve levar isso em conta e também os pares distintos empresa/competência, pois o lote existente consulta a tranca uma vez por par. `app/chamados/juizes.py:1197-1208`.

Nenhum arquivo foi alterado.

## 23/12 21:37 · sessao d191248fd2be · - · - · origem=Ronald (tmux)

- A fila-idade é carregada somente nas perguntas em que não foi selecionado o contexto de estratégia. A estratégia substitui também fila-decidir. Ambos os caminhos montam o contexto antes de chamar o modelo. `mensageria/nucleo/ferramentas.py:372-402,1558-1566`, `mensageria/nucleo/views.py:100-102,145-147`.
- O assistente consome `em_aberto`, `por_idade`, `mais_antigos_que_45_dias`, `vazao.ultimos_7_dias`, `por_categoria` e `por_verbo`. Descarta `sem_dia_do_fato`, `arquivados`, `registrados` e a vazão de 30 dias. `mensageria/nucleo/ferramentas.py:1155-1190`, `app/chamados/services/fila.py:123-142`.
- Menor mudança proposta é dispensar `_sem_dia()` exclusivamente na chamada do assistente, preservando o contrato integral da API para as chamadas existentes. Economia estimada de 15,62 s, de 23,58 s para 7,96 s, e de 6.303 consultas das 6.320 medidas. Resultado posterior [nao verificado]. `x_4_sonda_leituras.txt:5-10`, `app/api/views_mensageria.py:669-686`, `app/chamados/services/fila.py:78-85,134`.
- As consultas repetidas nascem do carregamento parcial dos chamados, seguido do laço de `dias_do_fato` que acessa `chamado.celula.data` e, no último degrau, `colaborador_id` deferido. `app/chamados/services/juizes_do_dia.py:92-100`, `app/chamados/juizes.py:102-103,144-174,177-238`.
- O resultado de `por_verbo` já utiliza a partição comum, alimentada em lote e lendo veredito lavrado. Preservar inclusive o crédito da pergunta ao destino vivo, retornando ao pai quando o destino está morto. `app/chamados/services/fila.py:53-67`, `app/chamados/services/verbos.py:30-62`, `app/chamados/services/raiox.py:65-82,150-172`.
- Provar igualdade do bloco completo `como_esta_a_fila` e da reconciliação dos alertas, no mesmo instante e fotografia de dados. Conservar também a igualdade integral do contrato padrão da API. `mensageria/nucleo/ferramentas.py:313-330,1166-1190`, `app/api/tests/test_api_mensageria_fila.py:56-88,159-190`, `app/chamados/tests/test_f9_contador_bate_com_a_lista.py:181-213`.

Censo e detalhes adicionais foram encaminhados ao agente principal.

## 23/12 21:37 · sessao b1086f36f3e1 · - · - · origem=Ronald (tmux)

**Rito e parecer:** 0 perguntas de lei identificadas. O aval fixa a resposta e o teto de duas voltas. O construtor deve conservar as autoridades existentes, após a K1. `.claude/skills/fila-e-dossie/SKILL.md:32-35`, `CLAUDE.md:197-207,273-281`, `x_1_aval.txt:1`.

**Leis herdadas**

- L-001 / AKITA 1 — curar na origem da leitura. `app/docs/LEIS.md:59`, `CLAUDE.md:11-13`.
- L-002 / AKITA 2 — entregar dados ao mesmo juiz, preservando a autoridade dos resultados. `app/docs/LEIS.md:60`, `CLAUDE.md:14-16`.
- L-003 / AKITA 8 — medir pela função real, com universo e rótulos correspondentes. `app/docs/LEIS.md:61`, `CLAUDE.md:29-30`.
- RED primeiro, com casos pela regra e censo de leitores. `CLAUDE.md:22-23,39-58`.
- Tranca reversível por toque, competência pela janela da empresa e pergunta respondida por instante e texto. `app/docs/LEIS.md:94,125,153`.
- Padrão `single source of truth / um juiz por pergunta`, já nomeado no plano. `app/docs/PLANO-PADROES.md:55-62`. Padrões complementares existentes `Clock Injection` e `Identity Map`. `app/docs/GLOSSARIO.md:20,31`.
- Corte AKITA, corte de padrão, declaração dos juízes de tranca e veredito. `app/docs/CORTES.md:468,589,642,651`.

**Reaproveitamento**

`tranca_da_consulta(perguntas)` alimenta `dias_trancados` em lote para as mesmas instâncias de perguntas. O avulso consulta o resultado por identidade. O lote carrega empresas em conjunto e consulta tranca por empresa e competência distinta. `app/chamados/juizes.py:1092-1145,1177-1218,1307-1332`. A consulta remanescente vai a `PeriodoFechado` pela chave empresa, mês, ano e `reaberto_em` nulo. `app/ponto/services/fechamento.py:1848-1854`.

O teste de consultas deve aumentar chamados mantendo as chaves empresa/competência constantes. O custo do lote existente ainda pode crescer com o número de chaves distintas. `app/chamados/juizes.py:1197-1203`.

**Obras**

| Obra | Relação |
|---|---|
| ORDEM-CADASTRO-CELULA | K1 reduzida a cobrança e marco. Dependência de `chamados/models.py` e `fio.py`. `app/docs/BACKLOG.md:2232`, `app/docs/CORTES.md:697,709,1486`. |
| O121 | F2 trabalha lentidão de calendário/gaveta. Sobreposição de arquivos [nao verificado]. `app/docs/BACKLOG.md:1414-1415`. |
| O196 | Fotografia da relavratura mensal e diária. `app/docs/BACKLOG.md:1663`. |
| FOLGA-TRABALHADA-RESOLVE | Porta humana de folga, espera K1 e DIA. `app/docs/BACKLOG.md:1165`. |
| PIRAMIDE-DOS-JUIZES | P4 espera P3, migra violações comprovadas por camada. `app/docs/BACKLOG.md:2421`, `app/docs/CORTES.md:970`. |
| V3-BATERIA | Casos pela regra, pertencentes ao motor. `app/docs/BACKLOG.md:1779`. |
| IA-RESPONDE-INDISPONIVEL | Arquivos em voo [nao verificado]. `x_2_linha_backlog.md:1`. |

Há pendências anteriores envolvendo predicados próprios em fila-por-causa, feriado, toques e competência do fechamento. Preservar as regras existentes e limitar a obra à alimentação dos juízes. `app/docs/BACKLOG.md:1138,3053-3054,3332`. A correção da fase histórica foi encerrada em 11/12. `app/docs/BACKLOG.md:1081`.

## 23/12 21:36 · sessao 81a703a7a3ab · O121 · verificador · origem=Code

RESUMO: vermelho | proximo: devolver a divergencia do gabarito à sessao | onde: app/docs/LEIS.md:73

### 1. Alcance do aval

O aval libera exclusivamente uma volta adicional para igualar as janelas de folgas das duas leituras. A frase literal é “so as duas leituras na mesma janela de folgas; se cair, encerra e nao reabre” (anexo x_1_aval.txt:1).

O pedido cabe nesse escopo quanto à finalidade. O aval não autoriza mudar a regra de paridade, o motor ou outras funcionalidades (CLAUDE.md:31-32, anexo x_3_brief.md:41).

### 2. Decisões J-1 a J-6

- **J-1 a J-4:** compatíveis com a unificação da alimentação. O carregador existente declara “A JANELA E ARREDONDADA PARA MESES INTEIROS” (app/escala/alimentacao.py:86).
- **J-5:** cabe no escopo literal preservar a avulsa, mas o resultado exigido para R-1 conflita com a L-022.
- **J-6:** preserva o trabalho anterior, conforme o limite do aval (anexo x_3_brief.md:16).

**Bloqueio:** a L-022 determina que “Dia fora da foto herda a paridade da folga mais proxima” (app/docs/LEIS.md:73). O código explicita “distancia IMPAR de um dia de folga = trabalho, distancia PAR = folga” e admite a referência em qualquer direção (app/escala/models.py:1493-1496).

No caso fornecido, 30/11 está a dois dias de 02/12 e 09/12 está a sete. Pela regra, a folga mais próxima determina **folga**, enquanto R-1 exige **trabalho** (anexo x_3_brief.md:6,19; app/escala/models.py:1503-1514).

O aval permite igualar janelas, mas não contém exceção à L-022 (anexo x_1_aval.txt:1).

### 3. Teto e saída

Ambos estão escritos literalmente no pedido: “1 volta extra, a ultima” e “Se cair, a obra encerra e nao reabre” (anexo x_3_brief.md:3). Atende ao requisito de apetite escrito (CLAUDE.md:277-280).

### 4. Lei viva

A construção em cópia é permitida pela L-126 (app/docs/LEIS.md:149) e pelo corte CODEX-SO-CONSTROI-V2-2212-0800 (app/docs/CORTES.md:1113).

O impedimento é o gabarito obrigatório do pedido. A L-110 estabelece que “o codigo de hoje nao e gabarito do codigo novo” (app/docs/LEIS.md:138). A LEI-AKITA 13 exige escrever a resposta pela regra antes do código (CLAUDE.md:39-43). O cumprimento literal de J-5 e R-1 consolidaria a resposta divergente da L-022.

### Fila e limites da conferência

- A cópia examinada ainda apresenta a consulta direta `folgas_do_periodo([e.pk for e in rows], _ini_al, ref)` (app/escala/utils.py:1586). A implementação de `CargaDaJanela.folgas_foto` na BASE indicada pelo pedido está [nao verificado].
- As linhas dos três chamadores indicados no pedido diferem das encontradas nesta cópia (app/escala/utils.py:1586; app/colaboradores/services/calendario.py:730,743).
- Os números de produção e os 21.571 testes verdes constam do anexo x_2_pergunta.txt:1. Verificação independente [nao verificado]. [nao verificado]
- Admissão operacional de um construtor neste instante [nao verificado].

## 23/12 21:36 · sessao 446a03984a48 · O196 · verificador · origem=Code

RESUMO: verde | proximo: devolver aval conferido à sessão | onde: app/ponto/management/commands/recalcular_fechamento.py:141

**1. Escopo do aval — conforme.**

Ronald autorizou expressamente «uma volta a mais: opcao (a), so a empresa e o sufixo unico no nome do arquivo; se cair, encerra» (x_1_aval.txt:1).

O pedido respeita esse limite. Restringe os arquivos ao comando e seu teste e proíbe alterar serviço de relavratura, motor, `dia_pago.py` e `bin/` (x_3_brief.md:8,11-13,37). Não autoriza alteração de folha, conteúdo da foto ou produção. [nao verificado]

**2. Decisões N-1 a N-3 — conformes.**

- **N-1:** a colisão é demonstrável pelo código: `'recalculo_%02d-%d_%s.json'` seguido de `open(nome, 'w', encoding='utf-8')`. Empresa e sufixo resolvem a colisão descrita no aval (recalcular_fechamento.py:141-143; x_3_brief.md:11).
- **N-2:** preserva o JSON, a saída e o tratamento de erro. O recálculo já ocorre antes da composição do nome (recalcular_fechamento.py:130-150; x_3_brief.md:12).
- **N-3:** «ninguem os renomeia». Preserva os arquivos anteriores (x_3_brief.md:13).

**3. Teto e saída — escritos.**

«APETITE: 1 volta extra, a ultima» e «Se cair, a obra encerra» (x_3_brief.md:3). Correspondem literalmente à resposta de Ronald (x_1_aval.txt:1).

**4. Lei viva — nenhum impedimento identificado para construir em cópia.**

- CLAUDE.md:31-34 — «ESCOPO DO AVAL E' LITERAL» e «CONSTRUIR EM COPIA DO HEAD».
- CLAUDE.md:277-280 — exige teto escrito. A volta adicional tem autorização expressa (x_1_aval.txt:1).
- app/docs/CORTES.md:1113 — «O Codex fica com tudo o que alimenta portao: construir; conferir aval».
- app/docs/LEIS.md:160 — a L-113 preserva «a versao anterior do TXT guardada intacta». A foto JSON do comando é outro artefato (recalcular_fechamento.py:141-146).
- .claude/skills/dinheiro-e-exportacao/SKILL.md:46-48 — a exigência de nome canônico e arquivo único vigente refere-se ao TXT de exportação.
- .claude/skills/raias-e-pouso/SKILL.md:36 — «CONSTRUIR EM COPIA (LEI-AKITA 10)».

**Fila, sem bloqueio**

- A cópia recebida tem o escritor nas linhas 140-150 e o teste O208 termina na linha 96. As referências à versão da volta 2 divergem da cópia disponível (x_3_brief.md:24,30). Identidade da BASE `9d6f897…` e seus leitores/dublês adicionais [nao verificado].
- A descrição da colisão está em x_2_pergunta.txt:1. O pedido atribui-a a x_1 (x_3_brief.md:6).
- Os 52 testes, os 10 mutantes anteriores e a ocorrência efetiva em produção constam do relato fornecido, sem comprovação independente [nao verificado]. [nao verificado]

**Veredito:** o pedido cabe no aval literal. Nenhum vermelho demonstrado (x_1_aval.txt:1; x_3_brief.md:3,11-13).

## 23/12 19:02 · sessao 38f4554ae6b7 · O196 · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: encerrar pelo teto | onde: app/ponto/management/commands/recalcular_fechamento.py:233

1. **Mesma classe? Não.** X_2 bloqueou por “perda silenciosa de linhas” na contagem e interrupção do laço. X_1 bloqueou por “sobrescrever silenciosamente o JSON da primeira”. (`x_2_laudo_v1.md:5-6`, `x_1_laudo_v2.md:3`).

2. **Comparação:**
   - **Com o ar:** a colisão já era possível pelo nome com segundos e abertura em `w`. A cópia conserva esse risco, perde informação diária adicional quando colide e melhora a cobertura da auditoria quando os nomes diferem. (`x_4_evidencia.txt:2-29`).
   - **Com a volta 1:** melhora a continuidade do apply, mas piora a preservação da primeira fotografia quando a leitura posterior falha e a segunda empresa grava no mesmo segundo. (`x_2_laudo_v1.md:6`, `recalcular_fechamento.py:224-239`).

3. **Dado real:** há dois arquivos às 18:54:47 de 22/12, porém de competências diferentes. Há também empresas separadas por quatro segundos. A lista não demonstra ausência de sobrescritas. (`x_4_evidencia.txt:39-40,89-90,101`). Entre duas gravações há saída da primeira empresa, fotografias, recálculo por colaborador e lavratura da segunda. Escopo vazio ou guardado pode abreviar o trabalho. Duração mínima [nao verificado]. (`recalcular_fechamento.py:200-268`, `fechamento.py:757-786,864-867,1459-1476`).

4. **Bloqueia.** O PRINCIPIO inclui “corrompe ou mistura dado em silencio” e “o bug provado no caminho da fatia”. A prova admitida é “reproducao por porta de producao ou por dado real”. (`CLAUDE.md:166-171`, `CLAUDE.md:24-25`). O teste usa a porta real de gravação, diretório compartilhado e relógio congelado, embora simule o serviço de recálculo. A colisão decorre diretamente do escritor. Inspeção independente do arquivo resultante e ocorrência em produção [nao verificado]. (`test_o208_contador_do_recalculo.py:50,387-408`, `recalcular_fechamento.py:233-239`). [nao verificado]

5. **DECIDIDO PELA LEI CLAUDE.md:231-235,277-283: encerrar | contestavel.** O teto permite reduzir ao que cabe ou encerrar pela saída do item (3). Uma redução ao DRY deixaria incompleta a entrega obrigatória da fotografia do apply. Redução válida demonstrada [nao verificado]. Achados fora do marco seguem ao ESMERIL (`CLAUDE.md:172-174`).

6. **Outro bloqueio? Não identificado.** O emparelhamento ordenado está contratado. Falhas anteriores ao apply também. Ocorrência de valores não finitos e problemas efetivos de acesso aos arquivos [nao verificado]. (`x_3_contrato_volta2.md:13-16`, `recalcular_fechamento.py:94-104,200-201`).

## 23/12 19:01 · sessao a82c85b648c0 · O121 · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: encerrar a cura da lentidao sem pouso | onde: app/escala/utils.py:1594

**1. Mesma classe? Sim.** Divergência de paridade causada pelo alargamento da leitura na carga.

- Anterior: “A carga consulta inclusive vínculos antigos fora da janela” (`x_2_laudo_anterior.md:5`).
- Novo: “A carga entrega até o fim da janela inteira e pode incluir meses adicionais” (`x_1_laudo_novo.md:16`).

**2. O caso exige simultaneamente:**

- Vínculo vigente no dia, 12x36 ou 24x48.
- Folga cadastrada naquele mês, em data diferente da candidata.
- Candidata sem `CelulaDia`.
- Folga mais próxima em outro mês, alcançada somente pela carga, alterando a paridade.
- Dia passado com oferta de Resolver dia.

`app/escala/models.py:960,1237,1430,1502-1513`, `app/colaboradores/services/calendario.py:96-104`.

**3. Medida x_4.** Dos 14.025 dias lidos, 1.331 pertencem aos dois ciclos pertinentes. Todos esses 1.331 têm célula. Os únicos 20 dias sem célula pertencem a outros ciclos (`x_4_medida.md:58-70`).

A sonda usa o carregador e o cálculo reais, com os respectivos intervalos de foto. Examina diretamente cada vínculo, sem executar a seleção do vínculo, a precedência da célula ou a oferta. A leitura sem janela somente seria executada diante de divergência (`x_4_medida.md:28-45`, `app/escala/utils.py:1442-1453,1593-1594,1791`). Impacto em ofertas e minutos por competência [nao verificado].

**4. Portas de produção.**

| Porta | Quando cria a célula |
|---|---|
| Admissão e reativação da pessoa | Nunca nesse ato. Vínculo separado. `app/colaboradores/views.py:1347-1393`, `app/colaboradores/services/desligamento.py:315-337` |
| Troca ou reativação do vínculo | No mesmo ato até hoje. Futuras ausentes aguardam geração. `app/colaboradores/services/vinculo.py:287-366` |
| Reabertura de vigência e restauração de snapshot | Podem ampliar cobertura passada sem preencher ausentes. `app/colaboradores/services/vinculo.py:821-843,1124-1136` |
| Alteração de vigência por signal | Tenta regenerar, mas tolera falha. `app/escala/signals.py:70-83` |
| Plano de Folgas | Grava ou apaga foto. Relavra o passado pertinente e somente células futuras existentes. `app/escala/folgas.py:543-563,585-598` |
| Cron | Foto às 05:47, células às 05:50, estas na competência corrente. `app/config/crons.py:466-467`, `app/ponto/management/commands/gerar_celulas.py:290-302` |
| Importação | AEJ desabilitada. Efeito da sincronização externa Nexti [nao verificado]. `app/ponto/views.py:58-74` |
| Exclusão | Apagar vínculo elimina suas folgas e preserva células. Apagar colaborador elimina ambas. `app/escala/models.py:1743-1749,1839-1854` |

**A reabertura de vigência é uma porta relevante inclusive para dias passados.** A falta de célula também admite status `sem_certidao`, elegível à oferta conforme as demais condições (`app/ponto/status_dia.py:299-330`, `app/colaboradores/services/calendario.py:96-104`). Reprodução integral do caso [nao verificado].

**5. A carga obedece à regra no contraexemplo.** Em 02/12, a folga de 30/11 dista dois dias e determina folga. A avulsa encontra 09/12, sete dias, e determina trabalho. A regra manda escolher a foto mais próxima em qualquer direção (`app/escala/models.py:1493-1513`).

**6. O bloqueio fica.** “Reproducao so em memoria, com ausencia de produtor nas portas de producao pertinentes demonstrada, segue o destino do saldo. Duvida bloqueia.” (`CLAUDE.md:170-171`). A ausência de produtor permanece sem demonstração.

**7. Encerrar.** O aval das 17:30 limita a reabertura à troca nominal. A troca foi realizada (`app/docs/PROMPTS.md:4326`, conforme x_5, `app/ponto/turnos.py:3457-3460`). O teto esgotado permite reduzir ao que cabe ou encerrar. Como a paridade da própria cura segue bloqueada, cabe encerrar a cura da lentidão sem pouso. A lei escrita responde (`CLAUDE.md:229-236,273-277`, `app/docs/BACKLOG.md:1415`).

## 23/12 19:00 · sessao 8ec5f85a0e7a · - · - · origem=Ronald (tmux)

**Há portas capazes de deixar dias cobertos sem célula.**

- Admissão e reativação da pessoa não criam vínculo nem célula. O vínculo é cadastrado separadamente. `app/colaboradores/views.py:1347-1393`, `app/colaboradores/services/desligamento.py:315-337`.
- Troca ou reativação do vínculo grava a foto padrão e regenera até hoje no mesmo ato. Dias futuros ausentes aguardam o cron. `app/colaboradores/services/vinculo.py:180-205,287-366`, `app/ponto/services/cadastro_futuro.py:23-34`.
- Reparo de vigência impossível e restauração de snapshot podem ampliar cobertura passada sem criar células ausentes. `app/colaboradores/services/vinculo.py:821-843,1124-1136`.
- Alteração de vigência por `save()` tenta regenerar, mas tolera falha no passado. `app/escala/signals.py:70-83`.
- Ajuste automático cria ausentes no mesmo ato. `app/escala/services/escala_auto_executor.py:103-108,145-149`.
- Exclusão do vínculo apaga suas folgas e desassocia suas células. `app/escala/models.py:1743-1745,1850-1854`.
- Importação AEJ desabilitada. Sincronização externa Nexti por banco declarada. Seus efeitos [nao verificado]. `app/ponto/views.py:60-74`.

Reprodução integral do caso do laudo em produção [nao verificado]. Ausência de produtor não demonstrada.

## 23/12 19:00 · sessao 62fb5ce35e82 · - · - · origem=Ronald (tmux)

- Plano de Folgas aceita vínculos vigentes sem restrição de ciclo. Grava ou apaga `FolgaDia` e relavra no mesmo ato. Para dias futuros, alcança exclusivamente células geradas existentes. Uma folga futura pode ficar gravada sem célula, aguardando geração posterior (`app/escala/views_plano_folgas.py:145-178`, `app/escala/folgas.py:543-563`, `:585-598`, `app/ponto/services/cadastro_futuro.py:23-33`, `:54-68`).
- Editor de calendário fotografa o restante do mês mesmo fora do alcance das células existentes (`app/escala/folgas.py:849-884`). A lavra mensal precede o gerador diário (`app/config/crons.py:466-467`).
- Migração de folga manual altera seu vínculo e relavra. Antes da competência corrente, somente rejulga (`app/escala/folgas.py:743-753`). Exclusão de vínculo apaga suas folgas em cascata, enquanto exclusão do calendário preserva as fotos (`app/escala/models.py:1743-1749`).
- Produção efetiva do contraexemplo completo, incluindo oferta no dia sem célula, [nao verificado]. A ausência de produtor pertinente permanece sem demonstração.

## 23/12 19:00 · sessao 7cd5c1ae7ec5 · - · - · origem=Ronald (tmux)

- Regeneração cria célula faltante no próprio ato para todo dia coberto, inclusive folga, excetuada competência exportada. `app/ponto/portas/celula.py:301-364`.
- Cron cria faltantes às 05:50, somente na competência corrente. Vínculo inativo só entra em dias futuros. `app/config/crons.py:466-467`, `app/ponto/management/commands/gerar_celulas.py:290-302`, `app/ponto/portas/celula.py:1510-1523`.
- A lavra da foto alcança a competência seguinte; o calendário permite período arbitrário de até 366 dias. Há alcance possível de foto sem geração de célula. Oferta divergente nesse estado [nao verificado]. `app/escala/management/commands/lavrar_foto_folgas.py:61-83`, `app/colaboradores/services/calendario.py:401-420`.
- Editar dia cria célula imediatamente. Veredito tenta gerá-la quando há perguntas abertas. `app/ponto/portas/celula.py:754-800`, `app/ponto/services/veredito_celula.py:636-643`.
- Exclusão de vínculo preserva células e elimina suas folgas. Exclusão do colaborador elimina ambos. `app/escala/models.py:1008`, `:1743-1745`, `:1839-1853`. Apagador direto de célula [nao verificado].

## 23/12 18:58 · sessao fe23521e468b · O196 · verificador · origem=Code

RESUMO: bloqueia 1 | fila 4 | proximo: reter pouso | onde: app/ponto/management/commands/recalcular_fechamento.py:233

**Bloqueio novo.** Ao continuar para a segunda empresa, a volta 2 pode sobrescrever silenciosamente o JSON da primeira. O nome contém competência e horário com precisão de segundos, e o arquivo é aberto em modo `w`. O próprio teste usa relógio congelado e diretório compartilhado, mas somente confere os recálculos e o carimbo final. Na volta 1, a exceção posterior preservava o primeiro arquivo ao interromper o laço. `recalcular_fechamento.py:233-239`, `test_o208_contador_do_recalculo.py:50,376-410`, `CLAUDE.md:166-171`. [nao verificado]

**1. Bloqueios anteriores.** Resolvidos quanto à multiplicidade, soma e continuidade do laço. Os testes demonstram os dois ajustes e o recálculo das duas empresas. `recalcular_fechamento.py:173-182,224-230`, `test_o208_contador_do_recalculo.py:253-285,376-410`. [nao verificado]

**2. Contrato.**

- V-1 cumprida para valores finitos. `recalcular_fechamento.py:94-104,173-182`.
- V-2 cumprida na chamada individual, comprometida pela sobrescrita no encadeamento. `recalcular_fechamento.py:224-239,265-268`.
- V-3 cumprida. `recalcular_fechamento.py:200-218`.
- V-4 cumprida conforme o diff fornecido. `x_2_diff_inteiro.patch`, `recalcular_fechamento.py:57-78`.

**3. Emparelhamento.** Cardinalidade e soma conservam todas as linhas. Porém, `[2,10] → [10]` apresenta uma apagada e uma mudada, embora o valor 10 tenha sobrevivido intacto. É consequência do emparelhamento ordenado contratado. Inclusão e exclusão simultâneas na mesma chave podem aparecer como mudança. Os testes cobrem somente a exclusão do maior valor. `recalcular_fechamento.py:94-104,162-182`, `test_o208_contador_do_recalculo.py:276-285`. [nao verificado]

A ordenação comporta os números finitos, booleanos, nulos e detalhes JSON. `NaN` impediria uma ordem total dos valores numéricos. Garantia de finitude no gravado e ocorrência em produção [nao verificado]. `models.py:331-385`.

**4. Falhas.**

- Antes do apply, tanto a leitura mensal quanto a diária impedem o escritor, o JSON e a tabela subsequente. A exceção interrompe o laço. `recalcular_fechamento.py:200-218`, `aplicar_janela_he_total.py:144-149`.
- Depois do apply, a escrita permanece, o erro sai no stderr, o JSON recebe `dias_depois=null`, a tabela mensal sai, aparece o aviso diário e o laço continua, sujeito ao bloqueio acima. `recalcular_fechamento.py:218-268`.
- Código numérico efetivo de saída do CLI [nao verificado].

**5. Escritores, leitores e significados.**

- **Mensal:** recálculo e porta de restauração escrevem as rubricas canônicas. Horas e banco em horas, grade em minutos, dias, turnos, semanas e inconsistências em contagens. Leem folha, relatórios, inteligência e a fotografia. `aplicar_09_corte_b.py:71-78`, `fechamento.py:1423-1452,1723-1784`, `relatorios/views.py:102-117`, `inteligencia/views.py:119-124`.
- **Diário:** `lavrar` escreve identidade, dia publicado pelo motor, versão, rubricas, furo e detalhe. `retratar_exportada` especializa os minutos e ajustes; `apurar_furo_da_exportada` atualiza o furo. A grade fornece minutos por data da célula; DSR e banco pertencem ao ajuste mensal. Leem calendário, espelho, cartão, API, exportação e gestão HE. `dia_pago.py:113-119,301-382,537-616,748-750`, `calendario.py:26-27`, `espelho.py:464-466`, `cartao_pela_celula.py:133-135`, `api/views.py:1430`, `porta_export.py:398`, `gestao_he.py:256`.
- **JSON e saída:** a porta escreve escopo, processados e fotografias. O serviço conta colaboradores processados; os testes consomem esse contador e os rótulos. Há uso humano para reversão. `fechamento.py:1573`, `recalcular_fechamento.py:235-239`, `test_feriado_guarda_c11n.py:213`, `test_guarda_10_b.py:94-111`, `PENDENTES_RONALD.json:2726`. [nao verificado]

Nenhum novo juiz de domínio identificado. `recalcular_fechamento.py:80-104,143-191`.

**6. Compatibilidade.** Sem repetição e com leituras bem-sucedidas, a comparação estática indica a mesma saída linha a linha. DRY retorna antes do escritor e da gravação do JSON. `x_1_delta_volta2.patch`, `recalcular_fechamento.py:147-191,205-211`, `test_o208_contador_do_recalculo.py:310-325`.

**7. Mordida.** O placar fornecido registra 52 testes verdes, RED com quatro falhas/erros esperados e dez mutantes mortos. A sobrescrita do JSON escapa inclusive do novo teste encadeado. Patches efetivos dos mutantes e execução independente [nao verificado]. `test_o208_contador_do_recalculo.py:376-410`, `x_3_placar.txt:1-17`. [nao verificado]

**8. Regressão.** A perda da primeira fotografia no cenário de falha posterior encadeada é o bloqueio desta volta. `recalcular_fechamento.py:224-239`.

**Fila — ESMERIL**

1. Semântica do emparelhamento de ajustes repetidos e leitores que escolhem somente o primeiro ajuste. O dado fornecido registra 5.613 grupos e zero repetidos. `recalcular_fechamento.py:162-173`, `dia_pago.py:575-576`, `x_6_contagem_producao.md:3`.
2. Falha de gravação do JSON permite sucesso. `recalcular_fechamento.py:241-244`.
3. Acesso e retenção das fotografias individualizadas [nao verificado]. `recalcular_fechamento.py:235-239`.
4. Tratamento de valores desconhecidos e não finitos na fotografia. O mensal converte `None` em zero, embora o escritor use `None` para ausência de resposta. `recalcular_fechamento.py:72-75`, `fechamento.py:1370-1378`.

## 23/12 18:55 · sessao 58780d24304d · O121 · verificador · origem=Code

RESUMO: bloqueia 1 | fila 2 | proximo: verificar paridade da oferta na virada do mês | onde: app/escala/utils.py:1594

**1. Contrato — quatro pontos curados no recorte solicitado.**

- P1. A carga recebe o envelope calculado pelo carregador. Catraca mantida em 45. `app/ponto/turnos.py:3210`, `:3336`, `app/core/tests/test_medida_turno_do_par.py:140`.
- P2. Recorte delegado à juíza, com tratamento das vigências invertidas pelo carregador original. `app/ponto/turnos.py:3428-3446`.
- P3. Asserção corrigida para `historico_ensaio=None`. `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:117`.
- P4. Consulta indevida da foto antiga eliminada da abertura. `app/colaboradores/services/calendario.py:731-753`.

**2. Alargamento.** Preserva o universo solicitado e reaproveita envelopes repetidos. `_vinculos` já contém todos os vínculos. Os mapas entregues permanecem suficientes para seus respectivos recortes. `_geradoras` conserva o conteúdo inicial, consumido somente no construtor. `app/ponto/turnos.py:3217-3240`, `:3345-3409`, `app/ponto/tests/test_resolver_f1a.py:210-237`.

**3. Foto mensal — BLOQUEIO de paridade do ensaio.**

Os três chamadores são `calendario.py:733`, `:752` e `escala/utils.py:1594`. Os dois primeiros usam `data_ini`, o terceiro usa `data_ini−1`. Quando pertencem ao mesmo mês, o carregador arredonda ambos ao primeiro dia, preservando a foto. `app/escala/alimentacao.py:83-104`.

Entretanto, a grade avulsa consulta até o mês do candidato. A carga entrega até o fim da janela inteira e pode incluir meses adicionais. O cálculo da fase procura a folga mais próxima **em toda a foto**. `app/ponto/turnos.py:3454-3461`, `app/escala/models.py:1502-1513`.

Contraexemplo estático admissível: calendário de 01–20/12, candidato 02/12 sem célula, ciclo 12x36, folgas em 30/11 e 09/12. A avulsa encontra distância de sete dias (trabalho). A carga encontra distância de dois dias (folga), podendo vetar Trabalhou. `app/escala/models.py:1237-1243`, `:1502-1513`, `app/escala/utils.py:1593-1594`, `:1791`, `app/ponto/services/veredito_celula.py:413-414`.

Execução pela porta e ocorrência na frota [nao verificado]. A dúvida de paridade bloqueia pelo `CLAUDE.md:166-171`.

**4. Vigências.** Equivalência demonstrada para interseção inclusiva, fim vazio, desativado com ou sem fim, vigência invertida e geradora exterior. A ordenação das nomeadas acompanha a ordenação do modelo. `app/escala/alimentacao.py:151-161`, `:197-225`, `app/escala/models.py:1150`, `app/ponto/turnos.py:3424-3448`.

**5. Escritores e leitores da carga.**

| Campo | Escritor | Leitor |
|---|---|---|
| `_ensaio`, `_limites_ensaio` | construtor, alargamento | `celulas_de`, grade |
| `_colabs`, `ini`, `fim` | construtor | carregadores e fotos |
| `_cels`, `_cand`, `_vinculos_por_id` | construtor, alargamento | respectivos acessores e recorte histórico |
| `_vinculos` | construtor | `vinculos_de`, turnos, foto |
| `_vinculos_historicos_lidos` | `vinculos_historicos` | próprio método |
| `_folgas_foto` | `folgas_foto` | próprio método |

`app/ponto/turnos.py:3327-3461`, `app/escala/utils.py:1450`.

A carga de ensaio nasce no calendário. Materialização, cartório e fechamento continuam chamando o simulador ou a grade sem essa carga. `app/colaboradores/services/calendario.py:442`, `app/ponto/services/veredito_celula.py:548`, `app/ponto/services/cartorio.py:1396`, `app/ponto/services/fechamento.py:606`.

**6. Bloqueio anterior fechado.** Falha na consulta necessária continua propagada. O cache dispensa consultas repetidas após leitura bem-sucedida. Falha transitória numa consulta dispensada [nao verificado]. `app/ponto/turnos.py:3458-3461`, `app/colaboradores/services/calendario.py:733-763`.

**7. Mutantes e RED.** MA, MB e MC morrem pelas asserções pretendidas. Os 14 erros do RED correspondem à API ausente na base original. As oito falhas por asserção dão mordida aos selos, mas não cobrem a divergência entre meses. `x_6_placar.txt:2-5`, `app/ponto/tests/test_resolver_f1a.py:202-206`, `:231`, `:250-251`, `app/ponto/tests/test_veredito_view.py:556-602`.

**8. X7.** Troca nominal confirmada. As quatro referências usam `ids_faltantes`. O `faltam` restante pertence ao recorte histórico, em outra função. `app/ponto/turnos.py:3443`, `:3457-3460`.

**Fila 2:** permanecem custo da janela sem candidatos e qualidade de M2/M10. `x_5_verificador_anterior.md:11`.

Frota fornecida: 419 pessoas, zero diferenças, 16 acima de 3s. Tempo específico de col926 e Ruff [nao verificado]. `x_6_placar.txt:89`.

## 23/12 18:50 · sessao 131143c12def · O196 · construtor · origem=Code

RESUMO: achado | proximo: Code roda RED-CERTO, mutantes e suite | onde: app/ponto/management/commands/recalcular_fechamento.py:94

## Entrega O196 — volta 2

Os dois bloqueios receberam correção na cópia.

- **V-1.** Contagem e soma utilizam as listas de linhas gravadas. Chaves repetidas são emparelhadas por valor, com diagnóstico por versão, tipo e instante. `app/ponto/management/commands/recalcular_fechamento.py:94,143-191`
- **V-2.** Falha da leitura posterior ao apply mantém a foto mensal, registra o erro no stderr, grava `dias_depois=null` e imprime o aviso no stdout. `app/ponto/management/commands/recalcular_fechamento.py:224-268`
- **V-3.** A leitura anterior continua precedendo o escritor. `app/ponto/management/commands/recalcular_fechamento.py:201-215`

O diff contém somente os dois arquivos autorizados, com 126 inserções e 26 exclusões.

## RED esperado

| Teste | Motivo esperado do RED na BASE | [nao verificado]
|---|---|
| `test_RED_o196_ajustes_repetidos_contam_e_somam_as_duas_linhas` | A contagem acusa uma linha quando existem duas. Soma exigida de 12 para 14 horas. `app/ponto/tests/test_o208_contador_do_recalculo.py:253` |
| `test_RED_o196_um_dos_ajustes_repetidos_some` | A chave sobrevivente oculta a exclusão. Exigido `apagadas=1` e soma de 12 para 2 horas. `app/ponto/tests/test_o208_contador_do_recalculo.py:276` |
| `test_RED_o196_aplicar_janela_he_total_continua_apos_foto_diaria_falhar` | A exceção interrompe o laço após a primeira empresa. O teste exige as duas escritas controladas e o carimbo posterior da segunda. `app/ponto/tests/test_o208_contador_do_recalculo.py:376` |
| `test_MORDE_o196_foto_diaria_depois_falha_e_preserva_mensal` | A BASE relança a exceção. O teste ajustado exige retorno normal, stdout, stderr e JSON. `app/ponto/tests/test_o208_contador_do_recalculo.py:353` |

Controles de ausência de repetição e impedimento do apply quando falha a leitura anterior em `app/ponto/tests/test_o208_contador_do_recalculo.py:251,323,341`.

## Conferências executadas

- `py_compile` dos dois arquivos — rc 0.
- `git diff --check` — rc 0.
- `git apply --check` — **8/8 mutantes aplicáveis individualmente**.
- RED, GREEN, execução dos mutantes e suite Django [nao verificado]. A certificação fica com o Code e o opus verificador. [nao verificado]

## Quem mais lê

- `RUBRICAS` e `foto()` — `app/ponto/tests/test_o208_contador_do_recalculo.py:36,60-107`.
- JSON `processados` — `app/ponto/tests/test_feriado_guarda_c11n.py:213`.
- Rótulos, caminho da foto e DRY — `app/ponto/tests/test_guarda_10_b.py:94-111`.
- Apply encadeado — `app/ponto/management/commands/aplicar_janela_he_total.py:145-148`.
- Conferência humana para reversão — `app/docs/PENDENTES_RONALD.json:3043-3050`.

`LEI-AKITA: origem=recalcular_fechamento.py::foto_dia e _mostrar_dia, testemunha=DiaPago e FechamentoMensal gravados, RED=test_o208_contador_do_recalculo.py:253,276,353,376, quem-mais-le=aplicar_janela_he_total e consumidores do JSON, juizes novos=0, padrao=CQRS com projecoes reconstruiveis`

`app/docs/GLOSSARIO.md:25`

## Mutantes

O laudo x_2 menciona cinco mutantes mortos na volta 1, mas seus patches e sua numeração original estão [nao verificado]. M1–M5 foram reconstruídos a partir dos contratos e testes daquela volta. M6–M8 seguem o brief literal. [nao verificado]

Cada patch abaixo foi conferido separadamente contra a cópia curada.

### M1 — omitir oráculo

Morte esperada em `test_RED_o196_so_oraculo_muda`, `app/ponto/tests/test_o208_contador_do_recalculo.py:160`.

```diff
--- a/app/ponto/management/commands/recalcular_fechamento.py
+++ b/app/ponto/management/commands/recalcular_fechamento.py
@@ -56,7 +56,7 @@
 # `mes` e `ano` saem porque sao a CHAVE da competencia, nao valor que se compara.
 RUBRICAS = tuple(c for c in _CAMPOS_CANONICO if c not in ('mes', 'ano'))
 RUBRICAS_DIA = CAMPOS_DIA + CAMPOS_AJUSTE
-VERSOES = ('motor', 'oraculo')
+VERSOES = ('motor',)
 LIMIAR = 0.005
 
 
```

### M2 — comparar pela PK recriada

Morte esperada em `test_MORDE_o196_relavra_igual_mesmo_com_pk_nova`, `app/ponto/tests/test_o208_contador_do_recalculo.py:188`.

```diff
--- a/app/ponto/management/commands/recalcular_fechamento.py
+++ b/app/ponto/management/commands/recalcular_fechamento.py
@@ -85,7 +85,7 @@
         qs = qs.filter(colaborador__empresa_id=empresa_id)
     grupos = {v: {DiaPago.TIPO_DIA: [], DiaPago.TIPO_AJUSTE: []} for v in VERSOES}
     for linha in qs.order_by('colaborador_id', 'data').values(
-            'colaborador_id', 'data', 'tipo', 'versao', *RUBRICAS_DIA, 'furo_apurado', 'detalhe'):
+            'pk', 'colaborador_id', 'data', 'tipo', 'versao', *RUBRICAS_DIA, 'furo_apurado', 'detalhe'):
         linha['data'] = linha['data'].isoformat() if linha['data'] is not None else None
         grupos[linha['versao']][linha['tipo']].append(linha)
     return grupos
@@ -94,7 +94,7 @@
 def _linhas_por_chave(linhas):
     grupos = defaultdict(list)
     for linha in linhas:
-        grupos[linha['colaborador_id'], linha['data']].append(linha)
+        grupos[linha['colaborador_id'], linha['pk']].append(linha)
     # A constraint permite ajustes com a mesma chave e data nula. Emparelhar
     # pelos valores gravados, com desempate pelo furo e detalhe, sem usar PK.
     for grupo in grupos.values():
```

### M3 — omitir recorte por empresa

Morte esperada em `test_MORDE_o196_empresa_recorta_as_duas_fotos`, `app/ponto/tests/test_o208_contador_do_recalculo.py:213`.

```diff
--- a/app/ponto/management/commands/recalcular_fechamento.py
+++ b/app/ponto/management/commands/recalcular_fechamento.py
@@ -81,8 +81,6 @@
     """DiaPago gravado por versao e tipo, inclusive os ajustes sem data."""
     from ponto.models import DiaPago
     qs = DiaPago.objects.filter(mes=mes, ano=ano, versao__in=VERSOES)
-    if empresa_id:
-        qs = qs.filter(colaborador__empresa_id=empresa_id)
     grupos = {v: {DiaPago.TIPO_DIA: [], DiaPago.TIPO_AJUSTE: []} for v in VERSOES}
     for linha in qs.order_by('colaborador_id', 'data').values(
             'colaborador_id', 'data', 'tipo', 'versao', *RUBRICAS_DIA, 'furo_apurado', 'detalhe'):
```

### M4 — restringir a comparação diária aos colabs nomeados

Morte esperada em `test_MORDE_o196_colabs_nao_recorta_a_foto`, `app/ponto/tests/test_o208_contador_do_recalculo.py:224`.

```diff
--- a/app/ponto/management/commands/recalcular_fechamento.py
+++ b/app/ponto/management/commands/recalcular_fechamento.py
@@ -148,6 +148,8 @@
                 self.stdout.write(f'{rotulo} (linhas): atuais={sum(map(len, grupos.values()))}')
             totais = [0] * 5
             for tipo, linhas in grupos.items():
+                if colabs:
+                    linhas = [l for l in linhas if l['colaborador_id'] in colabs]
                 a = _linhas_por_chave(linhas)
                 repetidas_a = sum(len(g) > 1 for g in a.values())
                 if depois is None:
@@ -156,6 +158,8 @@
                         self.stdout.write(f'{rotulo} {tipo} (chaves repetidas): atuais={repetidas_a}')
                     continue
                 linhas_depois = depois[versao][tipo]
+                if colabs:
+                    linhas_depois = [l for l in linhas_depois if l['colaborador_id'] in colabs]
                 b = _linhas_por_chave(linhas_depois)
                 repetidas_b = sum(len(g) > 1 for g in b.values())
                 incluidas = apagadas = mudadas = 0
```

### M5 — ignorar mudanças de furo e detalhe

Morte esperada em `test_MORDE_o196_furo_detalhe_e_limiar`, `app/ponto/tests/test_o208_contador_do_recalculo.py:287`.

```diff
--- a/app/ponto/management/commands/recalcular_fechamento.py
+++ b/app/ponto/management/commands/recalcular_fechamento.py
@@ -168,7 +168,7 @@
                             incluidas += 1
                         elif not lb:
                             apagadas += 1
-                        elif rubricas or any(la[c] != lb[c] for c in ('furo_apurado', 'detalhe')):
+                        elif rubricas:
                             mudadas += 1
                         else:
                             continue
```

### M6 — contar chaves do dicionário

Morte esperada nos dois RED de ajustes repetidos, `app/ponto/tests/test_o208_contador_do_recalculo.py:253,276`.

```diff
--- a/app/ponto/management/commands/recalcular_fechamento.py
+++ b/app/ponto/management/commands/recalcular_fechamento.py
@@ -173,7 +173,7 @@
                         else:
                             continue
                         chaves_mexidas.add(chave)
-                numeros = (len(linhas), len(linhas_depois), incluidas, apagadas, mudadas)
+                numeros = (len(a), len(b), incluidas, apagadas, mudadas)
                 totais = [x + y for x, y in zip(totais, numeros)]
                 self.stdout.write(f'{rotulo} {tipo} (linhas): ' + contagem % numeros)
                 if repetidas_a or repetidas_b:
```

### M7 — somar uma linha por chave do dicionário

Morte esperada nos assertos das somas de ajustes repetidos, `app/ponto/tests/test_o208_contador_do_recalculo.py:266,282`.

```diff
--- a/app/ponto/management/commands/recalcular_fechamento.py
+++ b/app/ponto/management/commands/recalcular_fechamento.py
@@ -179,7 +179,7 @@
                 if repetidas_a or repetidas_b:
                     self.stdout.write(f'{rotulo} {tipo} (chaves repetidas): antes={repetidas_a} depois={repetidas_b}')
                 for r in RUBRICAS_DIA:
-                    x, y = (sum(l[r] for l in registros) for registros in (linhas, linhas_depois))
+                    x, y = (sum(g[-1][r] for g in registros.values()) for registros in (a, b))
                     if r in rubricas_mexidas or abs(y - x) >= LIMIAR:
                         unidade = 'minutos' if r.startswith('minutos_') else 'horas'
                         self.stdout.write(f'  {r} ({unidade}): antes={x:.2f} depois={y:.2f} delta={y - x:.2f}')
```

### M8 — relançar o erro da foto posterior

Morte esperada nos testes de recuperação da foto posterior e do apply encadeado, `app/ponto/tests/test_o208_contador_do_recalculo.py:353,376`.

```diff
--- a/app/ponto/management/commands/recalcular_fechamento.py
+++ b/app/ponto/management/commands/recalcular_fechamento.py
@@ -221,12 +221,13 @@
         if (mes, ano) in GUARDA_COMPETENCIA:
             self.stdout.write('GUARDA_COMPETENCIA %02d/%d: recalculo barrado pela guarda (acumulado)=%d -- saida: %s' % (
                 mes, ano, barrados_pela_guarda(mes, ano), GUARDA_COMPETENCIA[(mes, ano)]['saida']))
-        dias_depois = None
+        dias_depois, erro_dia = None, None
         try:
             dias_depois = foto_dia(mes, ano, emp)
         except Exception as e:
             # O apply ja aconteceu. A foto mensal precisa sair e o laco de
             # aplicar_janela_he_total nao pode parar entre empresas (ver _vigia_guarda).
+            erro_dia = e
             self.stderr.write(f'ERRO na foto de DiaPago apos apply: {type(e).__name__}: {e}')
         try:
             os.makedirs(FOTO_DIR, exist_ok=True)
@@ -264,5 +265,6 @@
             self.stdout.write('  ... e mais %d' % (len(mexidos) - 40))
         if dias_depois is None:
             self.stdout.write('DiaPago: depois nao foi lido')
+            raise erro_dia
         else:
             self._mostrar_dia(dias_antes, dias_depois, _ids)
```

**Pronto para o rito RED-CERTO nas pistas.** Diff entregue sem commit. Certificação funcional [nao verificado]. [nao verificado]

## 23/12 18:45 · sessao 87a85db1e57e · O196 · sonda · origem=Code

RESUMO: verde | 0 repetidos | proximo: encerrar sonda | onde: app/ponto/models.py:390-393

**1. Resultado:** 5.613 linhas com data nula, todas de ajuste, em 5.613 grupos. Zero repetidos em qualquer competência ou versão, zero com valores diferentes e zero ajustes com data preenchida. Dado fornecido em `sonda/anexos`, conferência independente [nao verificado].

**2. Leitores diante de duas linhas de ajuste:**

- `soma_da_competencia` soma ambas, inclusive DSR e banco. `app/ponto/services/dia_pago.py:631-640`.
- Contador do fechamento e totais do cartão sem fechamento herdam essa soma. `app/folha/porta_export.py:456`, `app/relatorios/cartao_pela_celula.py:135`.
- `retratar_exportada` pega a primeira. `app/ponto/services/dia_pago.py:575-576`.
- `soma_do_periodo` exclui ambas. `app/ponto/services/dia_pago.py:869-874`.
- O teste que usa `.get()` estouraria `MultipleObjectsReturned`. `app/ponto/tests/test_intervalo_pre_assinalado_contrato.py:175-176`.
- A foto de idempotência sobrescreve a anterior pela última encontrada. `bin/r5_idempotencia_frota.py:64-69`.

**3. Alcance:** zero repetidos no universo lido. A cobertura integral da tabela, os ajustes ausentes, duplicidades de dias datados, correção dos valores e duplicidades históricas ou transitórias permanecem [nao verificado].

## 23/12 18:43 · sessao e9553f0f6cc5 · ESMERIL-DA-FABRICA · leitura · origem=Code

RESUMO: achado | nao abre | proximo: aplicar a saida existente e apurar os rc sem causa | onde: CLAUDE.md:270-283

**1. Já faz?**

| Item de x_1 | Entrega hoje |
|---|---|
| Jaula e insumos MUNDO | **Entrega.** Namespace, montagem somente leitura, conferência e coleta Docker externa. `bin/suite_impacto_host.sh:235-237,393-456` |
| Montagem | **Em parte.** Caches descartáveis, staticfiles externo somente leitura. `bin/arvore_do_push.sh:50-81` |
| Fotografia e cópia | **Em parte.** Archive por SHA e revalidação da candidata. Ruff ainda monta a WT gravável e usa `latest`. `bin/arvore_do_push.sh:94-99`; `bin/suite.sh:144-172`; `bin/volta_intermediaria.sh:61-64` |
| Seleção e precedência | **Entrega.** Escopo de host, seleção conservadora e precedência do vermelho. `bin/suite_impacto.py:199-217,289-324`; `bin/volta_intermediaria.sh:88-103` |
| Trava | **Em parte.** Reserva do banco compartilhado, com descritor herdado pelos filhos. `bin/trava_teste.sh:265-338` |
| Pista por peso | **Entrega.** Admissão por núcleos, cópia e banco próprios por job. `bin/pista.sh:146-186`; `bin/pista_roda.sh:53-116` |
| Identidade e recuperação integral da tentativa | **Não entrega.** Há marcador de fim local. A garantia de recuperação integral permanece [nao verificado]. `bin/volta_intermediaria.sh:105-110` |

**2. Quanto afeta?**

Contagem de `x_4_voltas_7dias.txt:1–fim`:

- **63 recibos rc71** sem causa específica. Outro rc71 declara cancelamento pela ordem viva.
- **4 impedimentos por Docker ausente na jaula**, registrados como rc75. `x_4_voltas_7dias.txt:24-25,71-72`.
- **4 rodadas divididas**, expressamente excluídas da contagem de voltas. Três atingiram o teto do censo (420 s), uma o de vagas Codex (300 s). Todas tiveram recibo verde posterior. [nao verificado]
- **7 rc9** de lançador sem veredito. Causa [nao verificado].

Quantidade de tentativas únicas, minutos de ambiente, interferência e redução frente aos 341 minutos [nao verificado].

**3. Cabe em saída existente?**

Sim. Docker já é tratado pela coleta externa. Os timeouts têm diagnóstico próprio e a execução exclusiva da VM voltou a vigorar. `bin/suite_impacto_host.sh:16-67,393-448`; `app/docs/CORTES.md:433,1411-1420`.

Há um ajuste localizado possível na estimativa de fila de `bin/suite.sh:501-547`, que ainda conta vagas de dois jobs, embora a pista informe peso em `bin/pista.sh:309-315`. Sua relação com os rc71 observados [nao verificado].

**4. Depende de obra viva?**

Cancelamento coordenado, retomada com nova identidade, recuperação após morte do supervisor e medição por tentativa dependiam do registro e do orquestrador. `x_1_contrato.md`, §2.3 e §2.6; `app/docs/CORTES.md:830-851`. O registro apresentou verde falso nas interrupções. `x_2_medida_registro.txt:3,5,7`.

**5. Apetite**

**Zero voltas de construção nova.** O saldo comprovado cabe nas portas existentes. O benefício de outra fatia de isolamento [nao verificado]. `CLAUDE.md:270-283`.

_6910 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
