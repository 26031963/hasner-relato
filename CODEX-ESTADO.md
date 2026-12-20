# CODEX-ESTADO

> Ultima resposta processada: **20/12/2026 10:29** · publicado em **20/12/2026 10:29** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 20/12 10:29 · sessao 1713fbd32212 · FOLGA-TRABALHADA-RESOLVE · leitura · origem=Code

RESUMO: achado | proximo: conferir as entradas das duas donas apos o pouso e abrir o construtor da fatia | onde: app/docs/CORTES.md:855

# FOLGA-TRABALHADA-RESOLVE — contrato da fatia

**DECIDIDO PELA LEI L-001/L-002/L-007/L-099 e CORTES.md:744,855: redesenhar pelas autoridades existentes, com a nova ação exclusivamente avulsa | contestavel**

A obra supera a ENTRADA-DE-OBRA. O sistema atualmente recusa `trabalhou` em folga, e a medida identifica 70 dias de 40 colaboradores, com repercussão financeira potencial nas cinco competências. `app/ponto/services/veredito_celula.py:400-401`, `x_2_medida.txt:23,73-77`, `CLAUDE.md:233-238`.

As referências aos anexos usam a numeração das linhas a partir do início de seu conteúdo fornecido. A identidade Git da cópia está [nao verificado].

## 1. Conferência da medida

### Fase A — universo atingido

| Competência | Folgas com par fora da ordem | Sem decisão humana | Protegidas | Proteção indeterminada |
|---|---:|---:|---:|---:|
| 08/2026 | 25 dias | 24 dias / 14 colabs | 25 | 0 |
| 09/2026 | 17 dias | 17 dias / 12 colabs | 17 | 0 |
| 10/2026 | 16 dias | 16 dias / 12 colabs | 0 | 1 |
| 11/2026 | 8 dias | 8 dias / 6 colabs | 0 | 0 |
| 12/2026 | 7 dias | 5 dias / 5 colabs | 0 | 0 |

Fontes por competência: `x_2_medida.txt:5,9,13,17,21`.

- A varredura encontrou 1.764 folgas com batida em 359 colaboradores. Dos 73 dias com par fora da ordem, 70 estavam sem decisão humana, envolvendo **40 colaboradores distintos**. `x_2_medida.txt:23`.
- Todos os 73 dias estavam lavrados. A coluna `sem_veredito` registra ausência de lavratura, enquanto `sem_veredito_humano` identifica ausência de decisão humana. O predicado exato usado pela sonda para classificar a autoria está [nao verificado]. `x_2_medida.txt:5,9,13,17,21`.
- Existem duas inversões intocáveis em setembro e duas em dezembro. Setembro tem os 17 dias entregues. Agosto tem os 25 trancados. A interseção individual dos estados com os 70 dias-alvo está [nao verificado]. `x_2_medida.txt:5,9,21`.

### Fase B — significado das colunas

| Coluna | Significado |
|---|---|
| `min_gravado` | Minutos da fotografia persistida do fechamento. |
| `min_devido_atual` | Minutos derivados dos fatos atuais. |
| `min_devido_ordenado` | Minutos da hipótese com os tipos das batidas-alvo ordenados. |
| `delta_atual_gravado` | Devido atual menos gravado. |
| `delta_ordenado_gravado` | Devido ordenado menos gravado. |
| `delta_ordenado_atual` | Efeito incremental da ordenação simulada. |
| `delta_abs_*` | Soma das diferenças individuais em módulo, expondo compensações ocultas pelo saldo líquido. |
| `colabs_comparados` | Colaboradores efetivamente comparados naquele agrupamento. |
| `colabs_delta_*` | Colaboradores com diferença na comparação indicada. |
| `colabs_entregues_delta_*` | Subconjunto com diferença e competência entregue. |

As identidades aritméticas conferem com os registros apresentados. As portas financeiras correspondentes são `valores_do_gravado`, `recalcular_fechamento_mes` com `calcular_devido=True` e `apurar_por_fatia`. A implementação da sonda de ordenação e seus argumentos efetivos estão [nao verificado]. `x_2_medida.txt:29-77`, `app/ponto/portas/regen_exportada.py:77-84`, `app/ponto/services/fechamento.py:167-231,648-676`.

### Efeito nas horas trabalhadas

Valores em minutos.

| Comp. | Gravado | Atual | Ordenado | Ordenado − atual | Diferença absoluta | Colabs afetados | Entregues afetados |
|---|---:|---:|---:|---:|---:|---:|---:|
| 08 | 241.126,8 | 272.550,6 | 279.273,6 | +6.723,0 | 6.723,0 | 8 | 6 |
| 09 | 265.234,8 | 293.502,0 | 297.300,6 | +3.798,6 | 3.798,6 | 7 | 7 |
| 10 | 315.671,4 | 314.689,8 | 317.041,2 | +2.351,4 | 3.637,8 | 7 | 0 |
| 11 | 298.932,6 | 298.932,6 | 299.474,4 | +541,8 | 541,8 | 1 | 0 |
| 12 | 240.240,6 | 240.240,6 | 240.789,0 | +548,4 | 648,0 | 3 | 0 |

Fonte: `x_2_medida.txt:73-77`.

### Rubricas que mudam pela ordenação

| Comp. | Empresa | Rubrica | Delta líquido (min) | Delta absoluto (min) | Colabs | Entregues |
|---|---:|---:|---:|---:|---:|---:|
| 08 | 2 | 25 | +540,0 | 640,8 | 4 | 4 |
| 08 | 2 | 150 | +120,0 | 120,0 | 1 | 1 |
| 08 | 2 | 200 | +1.306,2 | 1.407,0 | 5 | 5 |
| 08 | 2 | 243 | −360,0 | 480,0 | 6 | 6 |
| 08 | 3 | 243 | +120,0 | 120,0 | 1 | 0 |
| 09 | 2 | 243 | +10,8 | 130,8 | 3 | 3 |
| 09 | 3 | 243 | −60,0 | 60,0 | 1 | 1 |
| 10 | 2 | 25 | −94,8 | 216,0 | 3 | 0 |
| 10 | 2 | 200 | +129,0 | 129,0 | 2 | 0 |
| 10 | 2 | 243 | −180,0 | 300,0 | 5 | 0 |
| 10 | 3 | 200 | +126,6 | 126,6 | 1 | 0 |
| 10 | 3 | 243 | −120,0 | 120,0 | 2 | 0 |
| 11 | 2 | 200 | +249,0 | 255,0 | 3 | 0 |
| 11 | 2 | 243 | −120,0 | 120,0 | 2 | 0 |
| 11 | 3 | 200 | +98,4 | 98,4 | 1 | 0 |
| 11 | 3 | 243 | −180,0 | 180,0 | 1 | 0 |
| 12 | 2 | 243 | −49,8 | 49,8 | 1 | 0 |
| 12 | 3 | 200 | −49,2 | 49,2 | 1 | 0 |

Fonte: `x_2_medida.txt:29-72`.

A rubrica 25 corresponde ao adicional noturno. A 150 está associada à HE50, a 200 à HE100 e à folga trabalhada, e a 243 à intrajornada. O cadastro efetivo de rubricas pode variar por empresa mediante a autoridade `_rubricas_map`. `app/folha/export.py:437-466,1154-1161`, `app/ponto/models.py:1015-1025`.

A rubrica 8069 apresenta diferenças entre gravado e devido, mas sua coluna `delta_ordenado_atual` é zero nas cinco competências. É um controle importante para distinguir a divergência anterior do efeito específico desta obra. `x_2_medida.txt:29-72`, `app/folha/export.py:400-416`.

Os identificadores individuais dos colaboradores afetados e a união dos colaboradores entre rubricas estão [nao verificado]. As contagens por rubrica podem conter o mesmo colaborador.

**Conclusão financeira.** Há repercussão potencial por rubrica em competências entregues de agosto e setembro. O valor efetivamente pago, importado no Domínio ou devido em reais está [nao verificado]. A medida é suficiente para dimensionar a obra pela L-114. `x_2_medida.txt:29-47`, `app/docs/LEIS.md:159`.

### Os três `FechamentoSemResposta`

| Comp. | Tentadas | Comparadas | Sem gravado | Sem comparação | Dias-alvo medidos |
|---|---:|---:|---:|---:|---:|
| 08 | 40 | 37 | 3 | 3 | 24/24 |
| 09 | 40 | 38 | 1 | 2 | 17/17 |
| 10 | 40 | 37 | 3 | 3 | 16/16 |
| 11 | 40 | 36 | 4 | 4 | 8/8 |
| 12 | 40 | 33 | 5 | 7 | 5/5 |
| **Total** | **200** | **181** | **16** | **19** | **70/70** |

Fonte: `x_2_medida.txt:24-28`.

O encerramento registra três falhas em `B_financeiro`, com zero erros internos e zero exceções observadas do motor. A diferença entre 19 unidades sem comparação e 16 sem gravado é compatível com essas três falhas. A atribuição exata aos meses e colaboradores está [nao verificado]. `x_2_medida.txt:78`.

A porta financeira devolve um mapa por colaborador. Uma resposta pode faltar por ausência no universo, ausência de linha guardada, ausência de apuração ou falha capturada. A implementação da classe `FechamentoSemResposta` da sonda está [nao verificado]. Essas unidades devem permanecer indeterminadas na comparação financeira. `app/ponto/services/fechamento.py:746-767,1561-1569,1606-1609,2166-2174`.

## 2. Destino dos cinco bloqueios

| Bloqueio | Entrada da autoridade existente | O que sobra para a fatia | Desaparece pelo pouso? | [nao verificado]
|---|---|---|---|
| **B1 — ordem das travas** | `travar_entrega`, `exigir_entrega_travada` e o padrão Empresa → Colaborador → Batidas. `app/folha/export.py:599-665`, `app/ponto/services/par_relampago_na_lista.py:172-188`. | Consumir a entrada coordenada da dona, relendo empresa e jurisdição. A declaração de folga precisa compartilhar essa ordenação. `app/chamados/services/validacao.py:589-597`, `app/ponto/portas/celula.py:267-280`. | **Não demonstrado.** A cura da inversão permanece [nao verificado]. |
| **B2 — aprovação/tranca concorrentes** | K6, F6, C20, K9 e a entrada contratada `competencia_ja_paga`. `app/folha/export.py:668-741`, `app/ponto/janelas.py:87-104`, `app/chamados/juizes.py:1092-1106`, `app/docs/BACKLOG.md:2546`. | Garantir que aprovação individual, lote, tranca e ato de correção compartilhem a serialização até o commit. `app/ponto/services/fechamento.py:1621-1661,1759-1811`. | **Não demonstrado.** Unificar o predicado de competência paga ainda exige provar a coordenação dos escritores. |
| **B3 — FolgaDia × célula editada** | `grade_dia`, `folga_lancada_do_dia`, precedência A2 e status D4. `app/escala/utils.py:1228-1253`, `app/ponto/precedencia.py:244-271,416-471`, `app/ponto/status_dia.py:113-158`. | Usar a mesma natureza efetiva na oferta e no clique. Uma folga válida pode prevalecer sobre a célula de trabalho, conforme os testes existentes. `app/escala/tests/test_grade_folga_de_calendario_e_do_vinculo.py:70-104`. | **Não.** O vínculo entre oferta e ato pertence a esta fatia. |
| **B4 — universos de paridade** | `batidas_apuraveis`, `dia_das_batidas` e `CargaDaJanela`. `app/ponto/turnos.py:2992-3054,3341-3361,3380-3383`. | Consumir o mesmo conjunto de PKs apuráveis, incluindo as órfãs atribuídas pelo juiz. A tela atualmente percorre as batidas dos turnos apresentados. `app/colaboradores/services/calendario.py:357-361,437-440,725-737`. | A dona resolve a entrada comum de atribuição. A igualdade da contagem ainda precisa do encaixe desta fatia. |
| **B5 — promessa do lote** | POST avulso, formulário do Resolver e POST coletivo existentes. `app/ponto/views.py:3523,3564-3573`, `app/templates/ponto/partials/_veredito_dia.html:33-54`. | Dar a nova ação somente no avulso e recusar também sua execução mediante POST coletivo direto. | **Não.** A cura pertence integralmente a esta fatia. |

A `DIA-DA-BATIDA-JUIZ-UNICO` também tem em andamento a atomicidade do Resolver, JAN2/JAN3. Sua homologação final permanece [nao verificado]. A fatia deve consumir essa entrega. `x_3_dia.md:1-7`, `app/docs/BACKLOG.md:1929`.

**Condição de partida do construtor:** conferir particularmente B1 e B2 nas árvores resultantes dos pousos. Eventual saldo nessas autoridades deve ser curado na respectiva dona, pelo corte de entrada e laço por classe. `app/docs/CORTES.md:854-859`, `CLAUDE.md:163-167`.

## 3. Menor desenho

### Ato administrativo avulso

1. O juiz existente `resolver_dia_oferecido` alimenta a oferta. Para folga efetiva com batidas apuráveis em quantidade par positiva, apresentar **“Trabalhou — as batidas valem na ordem”**. Preservar as demais ofertas existentes do Resolver. `app/docs/BACKLOG.md:1159`, `app/colaboradores/services/calendario.py:93-104,178-183`.

2. No POST, a entrada transacional das donas relê natureza, vínculo, empresa, competência, universo apurável e jurisdição. A competência tem de ser obtida pela janela da empresa e pelo dia atribuído pelo juiz. `app/docs/LEIS.md:76-77,119`, `app/ponto/services/fechamento.py:1950-1981,2310-2331`.

3. Em competência apta, ordenar cronologicamente as marcas pertencentes ao dia e aplicar `E,S,E,S...`. Chamar `flip_tipo` somente nas divergentes, com autor admin e motivo literal `folga trabalhada: tipos pela ordem, decisao do admin`. Preservar todas as PKs, horários e marcas retratadas. Recusar integralmente se for necessária a inversão de marca intocável. `app/docs/BACKLOG.md:1159`, `app/docs/PROMPTS.md:1666`, `app/ponto/services/flip_batida.py:10-61`, `app/ponto/services/veredito_celula.py:20,417-424`.

4. Usar a geometria da dona para conferir a jornada corrigida e os dias vizinhos. A correção pode reorganizar os pares do dia-alvo, preservando a atribuição e a geometria dos dias estranhos ao ato. Conferir reclamantes, assinaturas de turnos e minutos, em conjunto com o mapa por PK. `app/ponto/turnos.py:3246-3278`, `app/docs/LEIS.md:119,124`.

5. Lavrar pelo mesmo fio de `veredito_celula`, inclusive quando o par já estiver em ordem e faltar a decisão humana. Todos os flips, lavratura e efeitos financeiros autorizados pertencem à mesma unidade atômica. `app/ponto/services/veredito_celula.py:174-246,480-542`, `app/ponto/services/fechamento.py:2334-2357`, `app/docs/LEIS.md:65`.

6. Preservar integralmente o comportamento do ramo de trabalho. A nova ação avulsa jamais poderá ser executada pelo POST coletivo, mesmo mediante uma lista de uma só data. `app/docs/BACKLOG.md:1159`, `app/ponto/views.py:3564-3573`.

### Competência protegida

As perguntas existentes têm escopos próprios.

| Entrada | Pergunta respondida |
|---|---|
| K6 — `competencia_entregue` | Existe exportação vigente? |
| F6 — `competencia_fechada` | O fechamento individual está aprovado ou exportado? |
| C20 — `dia_da_pergunta_trancado` | O acervo da pergunta está trancado? |
| K9 — `competencia_fechada_para_celula` | Há entrega ou holerite publicado que proteja a célula? | [nao verificado]
| `competencia_ja_paga` | Autoridade contratada para entrega ou pagamento externo cadastrado. |

`app/folha/export.py:668-741`, `app/ponto/janelas.py:87-104`, `app/chamados/juizes.py:1092-1106`, `app/docs/BACKLOG.md:2546`.

Em competência entregue, fechada ou paga fora, a porta recusa com texto, preserva o gravado e encaminha o caso ao DP pela porta existente de Pauta. Exemplo de texto para o contrato:

> Competência 09/2026 entregue. A correção das batidas foi encaminhada ao DP. O fechamento gravado foi preservado.

A Pauta leva colaborador, dia, empresa, competência, motivo e os números gravado/devido quando disponíveis. O caso indeterminado deve ser identificado como tal. Repetição da recusa deve reaproveitar o encaminhamento existente. `app/pautas/services.py:113-123,175-212`, `app/chamados/services/fabrica_da_celula.py:253-287`, `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:198-222`.

A recusa é específica deste ato administrativo. A L-113 disciplina o recálculo genérico fora da guarda, e a PARADA 2 protege intervenções no gravado exportado. `app/docs/LEIS.md:127,160-161`, `CLAUDE.md:189-203`.

## 4. Arquivos, leitores, escritores e certificação

### Arquivos da fatia

| Arquivo | Alteração prevista |
|---|---|
| `app/ponto/services/veredito_celula.py:349-542` | Ramo da folga, consumo das entradas das donas e lavratura. |
| `app/colaboradores/services/calendario.py:93-268` | Oferta pela natureza efetiva e pelo universo comum. |
| `app/ponto/views.py:3514-3599` | Entrada avulsa, recusa no coletivo e resposta administrativa. |
| `app/templates/ponto/partials/_veredito_dia.html:33-54` | Texto específico da nova ação. |
| `app/templates/colaboradores/partials/_calendario_grade.html:154-160` | Excluir a nova ação da seleção coletiva. |
| `app/ponto/tests/test_folga_trabalhada_resolve.py` | Novo módulo RED proposto, existência na cópia [nao verificado]. |

### Autoridades consumidas

- Alteração do tipo da batida por `flip_tipo`. `app/ponto/services/flip_batida.py:10-61`.
- Ata pelo escritor canônico da célula. `app/escala/models.py:1979-1989`, `app/ponto/tests/test_selo_veredito_so_pela_porta.py:181-228`.
- Atribuição e universo da batida pela dona DIA. `app/ponto/turnos.py:2992-3054`.
- Competência, janela, travas e recálculo pela respectiva dona. `app/folha/export.py:599-741`, `app/ponto/services/fechamento.py:1950-1981,2310-2357`.
- Encaminhamento ao DP por `pautas.services.escrever`. `app/pautas/services.py:175-212`.

O censo de leitores precisa abranger especialmente a oferta avulsa, o atalho da competência corrente, a consulta plural e `tarefa_do_dia`, que consome a oferta. O atalho atual monta sua resposta com data, status e recusa de precedência. `app/colaboradores/services/calendario.py:186-268,897-901`, `app/chamados/services/tarefa_do_dia.py:758-774`.

### Casos escritos pela regra antes do código

| Caso | Resposta exigida | Fundamento |
|---|---|---|
| Folga com 08h E, 12h S, 13h S, 17h E | Dois flips, terceira e quarta marcas. Dois intervalos trabalhados somando 480 minutos, intervalo real de 60 minutos, previsto de folga zero. A decisão de HE segue sua autoridade própria. | `BACKLOG.md:1159`, `LEIS.md:65,117`, `PROMPTS.md:1666` |
| Folga com E,S em ordem, sem decisão humana | Zero flips e veredito pelo fio existente. | `BACKLOG.md:1159` |
| Folga com três apuráveis, sendo uma órfã | Recusa explicando quantidade ímpar. Oferta e ato usam as mesmas três PKs. | `LEIS.md:60,76`, `BACKLOG.md:1159` |
| Duas apuráveis e uma retratada | Paridade dois. A retratada permanece íntegra e visível no universo cru. | `LEIS.md:76` |
| Uma inversão necessária envolve marca manual ou aprovada | Recusa integral, com zero alterações do ato. | `PROMPTS.md:1666`, `app/ponto/services/veredito_celula.py:417-424` |
| FolgaDia válida e célula editada para trabalho | Natureza efetiva conforme a precedência existente, igual na grade, oferta e clique. Controle oposto com calendário de vínculo alheio. | `app/escala/tests/test_grade_folga_de_calendario_e_do_vinculo.py:70-104` |
| Turno atravessa meia-noite ou virada da competência | Pertence ao dia determinado pelo juiz. Conferir proteção de todas as competências envolvidas. | `LEIS.md:77,119` |
| Correção absorveria uma batida do dia vizinho | Recusa integral, preservando a geometria alheia. | `LEIS.md:124`, `app/ponto/turnos.py:3246-3278` |
| Declaração de folga concorrente | Ambas as portas observam a ordem global das travas. | `app/folha/export.py:599-665` |
| Aprovação individual, coletiva ou tranca concorrente | Ordem serializável. Se a proteção vencer, recusa antes de qualquer flip. | `app/ponto/services/fechamento.py:1621-1661,1759-1811` |
| Competência entregue, fechada ou paga fora | Texto de recusa, encaminhamento DP, batidas e gravado preservados. | `CLAUDE.md:189-203`, `BACKLOG.md:2546` |
| Segundo flip falha ou lavratura falha | Rollback completo do ato. | `LEIS.md:65,124`, `x_3_dia.md:4-7` |
| Repetição do clique | Nenhuma nova inversão, duplicação de decisão ou de encaminhamento DP. | `CLAUDE.md:39-43` |
| POST coletivo com trabalho e folga, ou somente uma folga | A correção nova permanece exclusiva do ato avulso. | `app/ponto/views.py:3564-3573`, `app/templates/ponto/partials/_veredito_lote_barra.html:3-13` |
| Trabalho incompleto | Comportamento anterior do Resolver preservado. | `BACKLOG.md:1159`, `app/ponto/tests/test_veredito_celula.py:52-74,113-125` |

Nas referências abreviadas da tabela, `BACKLOG.md`, `LEIS.md` e `PROMPTS.md` pertencem a `app/docs/`.

### Mutantes que os selos devem matar

- Contar apenas as batidas exibidas, contar retratada ou aceitar ímpar.
- Introduzir veto local exclusivamente por `CelulaDia.trabalha`.
- Inverter marca intocável, alterar timestamp ou inserir uma batida.
- Permitir que somente o primeiro flip seja confirmado.
- Dispensar a releitura da competência sob trava ou desproteger a competência vizinha.
- Ocultar o checkbox deixando o POST coletivo executar a nova ação.
- Permitir respostas diferentes entre calendário e consulta plural.
- Duplicar efeito na repetição e alterar o ramo de dia de trabalho.

Contraexemplos e mutantes exigidos pelas L-002, L-007, L-025 e L-099 e pelo rito de revisão de mão única. `app/docs/LEIS.md:60,65,76,124`, `CLAUDE.md:22-29,171-174`.

**PRONTO:** col502, dia 10/10, chamado #35892, resolvido em um clique na sombra, obedecidas as guardas da jurisdição. Os dados individuais atuais desse caso estão [nao verificado]. O aceite original permanece `app/docs/BACKLOG.md:1159`.

### Linha do commit [nao verificado]

```text
LEI-AKITA: origem=veredito_celula/resolver_dia_oferecido, testemunha=grade_dia/A2/D4/dia_das_batidas/batidas_apuraveis/K6/F6/C20/K9/competencia_ja_paga, RED=test_folga_trabalhada_resolve, quem-mais-le=calendario_ofertas_plural/tarefa_do_dia/Resolver_avulso_e_lote, juizes novos=0, padrao=escritor unico
```

Linha proposta conforme `CLAUDE.md:58-65` e `app/docs/GLOSSARIO.md:12`. Sua realização deverá ser conferida no diff.

## 5. Algum pedaço construível já?

**Não há recorte funcional comprovadamente independente das duas donas.**

A interseção conhecida está no Resolver, cuja atomicidade é objeto de JAN2/JAN3. `app/ponto/services/veredito_celula.py:480-542`, `x_3_dia.md:1-7`.

Os demais candidatos a arquivos exclusivos são:

- `app/templates/ponto/partials/_veredito_dia.html`
- `app/templates/colaboradores/partials/_calendario_grade.html`
- Novo `ap

[truncado em 20000 de 21550 caracteres]

## 20/12 10:29 · sessao 5e8d06a97666 · Q-VIVAS-LEITORES-SEM-JUIZ · construtor · origem=Code

RESUMO: achado | proximo: Code conferir RED-CERTO, mutantes, suite e custo do C6 | onde: app/chamados/services/janela_colab.py:88

Implementada a mudança do seletor e escritos os seis testes solicitados. Sintaxe conferida em memória, sem executar a suíte ou gerar bytecode. (`app/chamados/services/janela_colab.py:48`, `app/chamados/tests/test_c1_janela_colab.py:123`.)

### Decisões

| Decisão | Implementação |
|---|---|
| D1 | Janela corrente preservada. Candidatas consultadas somente fora dela. `janela_colab.py:64-80` |
| D2 | Preserva chamado aberto, pergunta viva ou correção disponível. `janela_colab.py:81-112` |
| D3 | Reutiliza a eleição do cartão e `permite_correcao_no_cartao`. `services/fio.py:161`, `models.py:2700`, `janela_colab.py:94-112` |
| D4 | Relações, decisões e tranca carregadas em lote. `hoje` entregue ao C6. `janela_colab.py:62-89` |
| D5 | Queryset filtrável e ordenado por `-criado_em`. `janela_colab.py:114` |
| D6 | Docstrings e comentário atualizados. `janela_colab.py:1`, `48`, `70` |
| D7 | Seis testes com relógio explícito e C6 real. `test_c1_janela_colab.py:123-209` | [nao verificado]

### RED-CERTO e mutantes propostos

As referências dos testes são de `app/chamados/tests/test_c1_janela_colab.py`. As trocas literais são em `app/chamados/services/janela_colab.py`.

| Teste | Regra provada | Mutante a executar pelo Code | [nao verificado]
|---|---|---|
| A, linha 123 | Encerrado antigo, pergunta morta, sai para Arquivados. | L89, `com_pergunta.update(pk for pk, ps in por_chamado.items() if fio_vivo(ps, hoje=hoje))` → `com_pergunta.update(por_chamado)` |
| B, linha 136 | Uma pergunta viva basta para preservar o chamado. | L89, `if fio_vivo(ps, hoje=hoje)` → `if False` |
| C, linha 148 | Chamado ainda aberto permanece. | L81, `if p.chamado_destino.status_local not in ENCERRADOS:` → `if False:` |
| D, linha 155 | Correção disponível preserva o chamado, respeitada a eleição e o limite. | L112, `if d.permite_correcao_no_cartao(por_cartao[pk])` → `if False` e, separadamente, `if True` |
| E, linha 185 | Dentro da janela permanece sem consultar C6. | L80, `chamados.exclude(janela)` → `chamados.all()` |
| F, linha 193 | Igualdade de consultas entre 2 e 10 chamados. | L75, `.prefetch_related('decisoes').order_by()` → `.order_by()` |

Mutantes adicionais:

- B, relógio: `fio_vivo(ps, hoje=hoje)` → `fio_vivo(ps)`. (`janela_colab.py:89`.)
- D, eleição: substituir `disputas_do_chamado_em_lote(sem_acao, abertas_por_container=abertas_por_container)` por `{pk: por_chamado[pk][0].disputa for pk in sem_acao}`. (`janela_colab.py:96`.)
- D, universo do cartão: `.exclude(pk__in=ja_lidas)` → `.filter(pk__in=[])`. (`janela_colab.py:108`.)

**Motivo esperado do RED A na base:** a resposta concorda com a lâmpada da saída, portanto está morta pelo C6, mas permanece no pré-filtro `q_vivas`. O seletor original aceita diretamente seu destino. (`app/chamados/juizes.py:1632`, `app/chamados/models.py:4278`, `janela_colab.py:61` da base.) Execução do RED e dos mutantes [nao verificado].

### Leitores

| Leitor | Efeito |
|---|---|
| API v2 | Exclusão do chamado da lista. `app/api/views.py:995` |
| Meu Atendimento | Exclusão do cartão. `app/chamados/services/fio.py:462` |
| Detalhe | Guarda da lista passa a devolver falso para o chamado excluído. `app/chamados/views.py:233` |
| Arquivados | Recebe o chamado pelo complemento. `app/chamados/views_arquivar.py:207` |
| Auditoria I6 | Preserva a exceção das perguntas efetivamente vivas. `app/chamados/management/commands/auditar_invariantes_chamados.py:527-548` |

### Achado de custo pendente

O lote utiliza `tranca_da_consulta`, já empregado na leitura corrente do app. O teste F cobre a ampliação do número de chamados na mesma competência. O custo dos demais degraus do C6 ainda pode incluir consultas avulsas de falta e materialização, além das consultas de tranca por competência. (`app/chamados/services/pergunta_no_app.py:65`, `app/chamados/juizes.py:1168`, `1667-1688`.) Teto geral de consultas [nao verificado].

Certificação funcional, RED, mutantes e suíte ficam pendentes do Code e do opus verificador. [nao verificado]

## 20/12 10:26 · sessao 8770f54338d1 · - · - · origem=Ronald (tmux)

**B1/B2 — contrato de integração**

- Empresa → Colaborador → Batidas em ordem de PK. Reaproveitar `travar_entrega` e o padrão de `travar_batidas_do_sinal`. A entrada relê empresa e competência após as travas, como `_colaborador_do_evento_travado`. `app/folha/export.py:599-665`, `app/ponto/services/par_relampago_na_lista.py:172-188`, `app/ponto/services/fechamento.py:2310-2331`.
- B1 permanece até demonstrar a correção da declaração sob Colaborador, que ainda alcança a aquisição posterior de Empresa. `app/chamados/services/validacao.py:589-597`, `app/ponto/services/declarar_dia.py:188-193`, `app/ponto/portas/celula.py:267-280`.
- B2 permanece até aprovações e trancamento compartilharem a serialização. A entrada da dona `competencia_ja_paga` está contratada, mas sua existência no código pós-pouso e a cura dessas corridas estão [nao verificado]. `app/docs/BACKLOG.md:2546`, `app/ponto/services/fechamento.py:1621-1661,1759-1811`.
- K6 significa exportação vigente. F6 responde sobre fechamento individual aprovado/exportado. C20 responde sobre acervo trancado. K9 abrange entrega ou holerite publicado. A dona acrescenta a autoridade de competência paga fora do sistema. `app/folha/export.py:668-741`, `app/ponto/janelas.py:87-104`, `app/chamados/juizes.py:1092-1106`, `app/docs/BACKLOG.md:2546`.
- Reutilizar `competencias_do_intervalo` e o adaptador `competencias_do_fato`. O precedente `recalcular_na_revisao` mantém a consequência financeira no atomic administrativo e propaga falha. `app/ponto/services/dia_pago.py:799-816`, `app/ponto/services/fechamento.py:1950-1981,2334-2357`.
- Para recusas, a porta única de Pauta é `app/pautas/services.py:176-212`. Há precedente de encaminhamento idempotente ao DP por dia em `app/chamados/services/fabrica_da_celula.py:253-287`. A lista da competência 08 deve conservar caráter informativo, pois o corte registrado determina inexistência de acerto retroativo para 07/08. `app/docs/BACKLOG.md:1542-1543`.

**FechamentoSemResposta.** O anexo registra três falhas na etapa financeira. A leitura de fechamento retorna um mapa por colaborador e pode omitir uma chave por exclusão do universo ou falha capturada. O significado preciso da classe na sonda está [nao verificado]. `app/ponto/services/fechamento.py:746-767,1561-1569,1606-1609,2170-2174`. A cobertura fornecida soma 181 comparações de 200 tentativas, 19 sem comparação e 16 sem gravado. A diferença de três é compatível com as falhas informadas. Identidade dos colaboradores e causas individuais [nao verificado].

## 20/12 10:25 · sessao 73d36323e76d · - · - · origem=Ronald (tmux)

**B5 resolve-se mantendo a nova ação exclusivamente avulsa.** A promessa deve ser “Trabalhou — as batidas valem na ordem”, conforme `app/docs/BACKLOG.md:1159`. O checkbox e o POST coletivo devem excluir a nova correção de folga, inclusive quando `datas` contém apenas uma data. A barra coletiva conserva a promessa de horário da escala. `app/templates/colaboradores/partials/_calendario_grade.html:154-160`, `app/templates/ponto/partials/_veredito_dia.html:33-54`, `app/templates/ponto/partials/_veredito_lote_barra.html:3-13`, `app/ponto/views.py:3523,3564-3573`.

**Contrato do ato:** consumir as autoridades das donas sob suas travas. Alternar exclusivamente os tipos divergentes mediante `flip_tipo`, autor admin, motivo literal do BACKLOG, ação `veredito_flip`. Preservar PK, timestamp, retratadas e intocáveis. Recusar todo ato se uma inversão necessária envolver intocável ou se falhar qualquer escrita. Lavrar pelo fio existente, inclusive quando o par já estiver em ordem. `app/ponto/services/veredito_celula.py:20,174-246,349-401,417-424,480-542`, `app/ponto/services/flip_batida.py:10-61`, `app/docs/BACKLOG.md:1159`.

**Leitor frequentemente esquecido:** `_ofertas_da_competencia_corrente` chama `resolver_dia_oferecido` com apenas data, status e recusa de precedência. O calendário e a porta plural precisam consumir os mesmos fatos sobre natureza e paridade para que o leitor otimizado não divirja. As ofertas preexistentes de outros atos em folgas irregulares devem continuar. `app/colaboradores/services/calendario.py:93-104,178-268`, `app/chamados/services/tarefa_do_dia.py:760-766`, `app/colaboradores/tests/test_e4cal_l1_r8_resolver_pela_lavra.py:8-19,69-102`.

**Encaminhamento ao DP:** o envelope grava recusa crítica com a mensagem, colaborador e data. A porta de Pauta existente permite destinatário DP e ancora no dia ou na competência. Repetição deduplicada e gravado intacto são requisitos do contrato, cuja integração ainda está [nao verificado]. `app/core/respostas.py:145-160`, `app/pautas/services.py:175-212`, `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:198-222`.

**Arquivos da fatia:** `app/ponto/services/veredito_celula.py`, `app/colaboradores/services/calendario.py`, `app/ponto/views.py`, `app/templates/colaboradores/partials/_calendario_grade.html`, `app/templates/ponto/partials/_veredito_dia.html` e selos. Os caminhos consumidos estão identificados acima. O serviço do Resolver é compartilhado com a jan2/jan3 relatada no anexo x_3. A lista integral de arquivos das donas após pouso está [nao verificado]. Nenhum recorte funcional independente comprovado agora. Um módulo RED novo pode antecipar a prova, condicionado à reserva de nome e à definição das entradas após pouso.

**Mutantes obrigatórios:** contar apenas batidas exibidas, aceitar ímpar, inverter manual/aprovada, contar retratada, alterar horários, inserir batidas em folga, permitir sucesso parcial, dispensar motivo com pergunta aberta, reverter tipos na repetição, permitir POST coletivo direto, desproteger competência vizinha e modificar ramo de trabalho. Provas de controle existentes em `app/ponto/tests/test_veredito_celula.py:52-74,113-125`, `app/ponto/tests/test_veredito_view.py:194-215,250-269`. Respostas da regra fundamentadas em `app/docs/BACKLOG.md:1159`, `app/docs/LEIS.md:60,65,76,124,138`.

Formato da linha LEI-AKITA em `CLAUDE.md:59`, padrão `escritor unico` em `app/docs/GLOSSARIO.md:12`.

## 20/12 10:25 · sessao 1d793215def2 · - · - · origem=Ronald (tmux)

**B3 — natureza do dia.** A grade já consulta `folga_lancada_do_dia`, que distingue folga manual da pessoa e folga de calendário do vínculo. Uma folga válida pode prevalecer mesmo com `CelulaDia.trabalha=True`. O calendário e o Resolver devem consumir a mesma natureza efetiva, preservando A2 e D4. `app/ponto/precedencia.py:46,244-271,416-471`, `app/escala/utils.py:1228-1253`, `app/ponto/status_dia.py:113-158`.

A resposta já está escrita nos testes de ambos os builders, inclusive calendário alheio, folga manual de vínculo antigo e duas candidatas. `app/escala/tests/test_grade_folga_de_calendario_e_do_vinculo.py:10-25,70-104`. O pouso da DIA uniformiza atribuição e entrada do pareador. A equivalência da natureza usada pela oferta e pelo ato continua exigência desta fatia. `app/docs/CORTES.md:778-783,842-845`.

**B4 — universo da paridade.** Consumir `batidas_apuraveis` junto do mapa `dia_das_batidas`, por PK. A marca reclamada pertence ao dia do turno, a sem reclamante recebe o dia civil pelo próprio juiz. `CargaDaJanela` oferece o mapa e os turnos do mesmo histórico e instante. `app/ponto/turnos.py:2992-3054,3105-3114,3341-3361,3380-3383`.

A contagem atual da tela inclui apenas marcas dos turnos. `batidas_do_dia_turno` também restringe seu universo aos turnos. O contrato precisa incluir as apuráveis sem reclamante, contar cada PK uma vez e excluir retratadas pelo filtro oficial. `app/colaboradores/services/calendario.py:357-361,437-440,725-737`, `app/ponto/turnos.py:3416-3444`.

A dona da DIA entrega a autoridade comum de geometria. A mesma paridade na oferta e no clique permanece responsabilidade desta fatia. A validação deve abranger reclamantes, mudança de data e assinatura dos turnos vizinhos, além dos minutos devidos. `app/ponto/turnos.py:3246-3278`, `app/docs/CORTES.md:842-843`.

**Leitores que merecem selo de igualdade.** A oferta avulsa, o atalho da competência corrente, a consulta plural e a tarefa que consome essa consulta. O atalho atual alimenta somente status, data e recusa. `app/colaboradores/services/calendario.py:186-218,221-268,897-901`, `app/chamados/services/tarefa_do_dia.py:758-774`.

**Construção antecipada.** A disjunção completa de arquivos com ambas as donas permanece [nao verificado]. A candidata a peça independente é um teste dedicado novo da fatia. Alterar o Resolver antes de JAN3 concluir conflita com a responsabilidade de atomicidade registrada em x_3. Na cópia atual, uma recusa de flip pode coexistir com outras escritas porque o rollback ocorre somente quando há erros e nenhuma ação. `app/ponto/services/veredito_celula.py:480-487,511-513`.

## 20/12 10:24 · sessao 17e7c7a5feaa · LOTE-CONHECE-A-IRMA · sonda · origem=Code

RESUMO: achado | proximo: RED pela porta do lote e cura do classificador | onde: app/chamados/services/validacao.py:1342

## 1. Identidade da irmã

**Sim quanto à identidade.** A sonda reproduz os cinco critérios de `metade_irma_do_intervalo`: PK distinto, mesma disputa, mesmo `data_evento`, motivo complementar e mesmo sufixo de `instancia_marco`. (anexo `mede.py:19–24`, `app/chamados/services/materializacao.py:137–162`)

A diferença está na elegibilidade. O materializador procura perguntas de hora respondidas, ainda não materializadas, dentro do fato e fora de outro plantio em curso. A sonda procura batidas apuráveis já existentes, pelo elo `pergunta_origem`, e conta batidas candidatas. O elo também pode ser atribuído a uma batida reutilizada. (`app/chamados/services/materializacao.py:140–162`, `app/chamados/services/materializacao.py:1745–1749`)

## 2. O plantio aceita?

**Aceita quando a sequência fecha a paridade e as demais guardas permitem.** Uma irmã gravada com tipo complementar pode ser justamente a vizinha necessária para completar o intervalo. (`app/chamados/services/materializacao.py:96–129`)

Exemplo sintético, pelo código:

- Espelho: E 08:00, S 12:00, S 17:00.
- Pergunta `intervalo_volta`, resposta 13:00.
- Plantio E 13:00 produz E–S–E–S. As duas vizinhas imediatas são S, portanto a guarda de paridade permite. (`app/chamados/services/materializacao.py:1586–1588`)

Há recusas possíveis mesmo com uma única irmã próxima:

- Vizinha do outro lado, do mesmo tipo, dentro da janela de 12 horas, salvo preenchimento legítimo de furo. (`app/chamados/services/materializacao.py:96–129`, `app/chamados/services/materializacao.py:1586–1588`)
- Colisão de tipo oposto ou impedimento de competência no escritor da batida. (`app/ponto/registro_batida.py:200–223`)
- Reutilização de batida do mesmo tipo dentro de 20 minutos, inclusive com alteração do elo de origem. (`app/chamados/juizes.py:241–253`, `app/chamados/services/materializacao.py:1568–1581`, `app/chamados/services/materializacao.py:1745–1749`)

A cura abre efetivamente a porta do lote. Quantas das 50 perguntas chegarão a gravar uma nova batida é [nao verificado].

## 3. BRIEF — LOTE-CONHECE-A-IRMA

**Medida:** 50 perguntas de 27 colaboradores na classe `so_uma_irma`, das quais 43 voltas e 7 saídas. Supera o limiar de 10 colaboradores. Restam 130 conflitos das demais classes. (saída fornecida do anexo `mede.py:24–33`)

**perguntas de lei: 0** (`app/docs/BACKLOG.md:2928`)

### ARQUIVOS

| Arquivo | Trabalho |
|---|---|
| `app/chamados/services/validacao.py:1308` | Cura na classificação do conflito. |
| `app/chamados/services/materializacao.py:137` | Reaproveitar a identidade existente da metade irmã. |
| `app/chamados/services/validacao.py:1127`, `:1273` | Adequar os textos à exceção decidida. |
| `app/templates/chamados/partials/_lote_preview.html:14`, `app/templates/chamados/painel_gestao.html:17` | Adequar a descrição do lote ao critério vigente. |
| `app/chamados/tests/test_fila_validar_lote.py:73` | RED da classificação e prova pela porta. |
| `app/chamados/tests/test_bug_par_projetado.py:175` | Regressão das guardas do par. |

### LEITORES

- Fila classificada e seleção das referências — `app/chamados/services/validacao.py:1382`.
- Proposta, contador e prévia — `app/chamados/views_cobrar.py:306`, `:371`, `:384`.
- Proposta no chat — `app/core/views_ia.py:140`.
- Fila da mensageria — `app/api/views_mensageria.py:560`.
- Reclassificação na entrada e sob a trava — `app/chamados/services/validacao.py:1184`, `:1205`.

O comando CLI `validar_classe_a` consome outra classificação, `classificar_resposta_validacao`. (`app/chamados/management/commands/validar_classe_a.py:30–42`)

### ESCRITORES

- Executor comum do lote — `app/chamados/services/validacao.py:1144`.
- Entradas HTTP, tela e chat — `app/chamados/views_cobrar.py:279`, `:405`, `app/core/views_ia.py:181`.
- Validação — `app/chamados/services/acoes_disputa.py:13`, `app/chamados/services/validacao.py:165`.
- Materialização — `app/chamados/services/materializacao.py:2098`, `:1503`.
- Criação da batida e gravação do elo — `app/ponto/registro_batida.py:171`, `:330`, `app/chamados/services/materializacao.py:1745`.

### DECISÕES

- Só **exatamente uma irmã** sai do conflito. Duas ou mais mantêm o conflito. (`app/docs/BACKLOG.md:2928`)
- Uma irmã acompanhada de outra batida próxima continua em B. (`app/docs/BACKLOG.md:2928`, `app/chamados/services/validacao.py:1342–1344`)
- Preservar a janela inclusiva de ±60 minutos, o universo apurável e o instante derivado pelo slot. (`app/chamados/services/validacao.py:1264`, `:1333–1344`, `app/ponto/turnos.py:2992`)
- Preservar envelope, resposta vigente e demais guardas de validação e escrita. (`app/chamados/services/validacao.py:1328–1340`, `:837–847`)

### TESTES — respostas esperadas da regra [nao verificado]

| Caso | Resultado esperado |
|---|---|
| Uma única batida, irmã pela identidade completa | A |
| Uma irmã na borda de 60 minutos | A |
| Uma irmã e outra batida próxima | B |
| Duas irmãs gravadas candidatas | B |
| Mesmo motivo complementar, outra pausa | B |
| Motivo complementar, outra disputa ou outro `data_evento` | B |
| Batida sem `pergunta_origem` | B |
| Apenas batida retratada | A, cumpridos os demais critérios |

Base da matriz: `app/docs/BACKLOG.md:2928`, `app/chamados/services/materializacao.py:140–162`, `app/ponto/turnos.py:2992–3023`.

Provar também pela porta real:

- Irmã única e paridade correta: validar, gravar a metade faltante e preservar a irmã.
- Nova batida conflitante entre prévia e execução: recusar na reclassificação.
- Irmã única, mas paridade ainda quebrada: a guarda recusa o plantio.

(`app/chamados/services/validacao.py:1196–1226`, `app/chamados/services/materializacao.py:1583–1674`)

### CONTRA-EXEMPLOS

Uma irmã pelo elo pode estar gravada com tipo inadequado ou integrar uma sequência ainda quebrada. A exceção do lote admite a pergunta e o escritor conserva sua decisão de paridade. (`app/chamados/services/materializacao.py:1568–1674`)

Testes executados e resultado RED/verde: [nao verificado]. [nao verificado]

**LEI-AKITA:** origem=app/chamados/services/validacao.py:1342, testemunha=app/chamados/services/materializacao.py:140 + app/ponto/models.py:45, RED=app/chamados/tests/test_fila_validar_lote.py:73 (a construir), quem-mais-le=leitores acima, juizes novos=0, padrao=juiz unico. (`app/docs/GLOSSARIO.md:12`)

## 4. Mesma disputa, outro marco

**Conflito verdadeiro para a regra do lote.** Pertencer à mesma disputa é insuficiente para receber a exceção da irmã. A existência de uma duplicata física nesse caso é [nao verificado]. (`app/docs/BACKLOG.md:2928`, `app/chamados/services/materializacao.py:140–162`)

Dois exemplos sintéticos:

- Defeito do classificador: volta às 13:00, única batida próxima S 12:00 da saída da própria pausa.
- Conflito mantido: volta às 13:00, batida próxima originada da saída de outra instância de pausa da mesma disputa.

(`app/chamados/services/materializacao.py:154–162`)

O caso real da sonda é uma `intervalo_saida` de outubro. PK, horários e instância da outra batida são [nao verificado].

## 5. Dependência de obra viva

**Sim.** O caminho de escrita consome `dia_do_turno_da_batida`, pela determinação da janela de colisão em `registrar_batida`. A obra **DIA-DA-BATIDA-JUIZ-UNICO** está registrada como aberta e unifica essa família de decisões. (`app/ponto/registro_batida.py:54–62`, `app/docs/BACKLOG.md:1929`, `app/docs/RELATO.md:454`)

O classificador já consome `_slot_esperado`, cuja derivação de hora passa pelo plantio existente. (`app/chamados/services/validacao.py:1338`, `app/chamados/juizes.py:417–435`)

## 20/12 10:18 · sessao 43a7110d8060 · FILA-LIVRE · sonda · origem=Code

RESUMO: achado | proximo: abrir A com guarda das acoes, fechar B pela medida e refinar C | onde: app/chamados/services/janela_colab.py:61

Base da medida de 20/12/2026 é o `mede.py` transcrito no anexo. As referências a `x_1/mede.py` seguem a numeração dessa transcrição. Hash da cópia e execução em produção [nao verificado].

## A — Q-VIVAS-LEITORES-SEM-JUIZ

**Alcance medido: 774 chamados de 222 colaboradores.** (`x_1/mede.py:16-38`, saída A do anexo.)

### A contagem confere?

Sim, para a exceção da janela. O script reproduz os filtros de colaborador, destino da pergunta, janela corrente, silêncio e módulos internos. A diferença é justamente consultar `pergunta_viva` para identificar as perguntas mortas que o SQL generoso deixou passar. (`app/chamados/services/janela_colab.py:61-74`, `x_1/mede.py:17-35`.)

O contrato de `q_vivas` declara expressamente que o conjunto SQL contém todas as vivas e pode incluir mortas. (`app/chamados/models.py:4243-4250`.)

### O que chega à tela

| Leitor | Comportamento atual |
|---|---|
| API v2 | Inclui o chamado no JSON mesmo sem perguntas vivas. `app/api/views.py:995`, `1085-1155`. |
| Meu Atendimento | Mantém o cartão, ordenando os que têm pergunta viva primeiro. `app/chamados/services/fio.py:462`, `677-680`. |
| Detalhe | Calcula se aguarda resposta do titular, sem retirar o chamado. `app/chamados/views.py:223-240`. |

Pela distribuição dos estados fornecida, são 558 cartões com rótulo «Encerrado», 202 «Em apuracao» e 14 «Com o DP», considerando o rótulo pelo status. (`app/chamados/services/verbos.py:114-122`, saída A do anexo.)

No PWA, uma pergunta morta de disputa aberta pode aparecer como histórico, com o respectivo desfecho. A renderização efetiva do aplicativo nativo [nao verificado]. (`app/templates/chamados/partials/_card_atendimento.html:184-199`.)

### Esconder perde ação?

**Pode perder.**

- Responder diretamente à pergunta morta já é recusado pelas duas portas. (`app/chamados/views.py:1280-1287`, `app/api/views.py:2568-2575`.)
- Solicitar correção é outra ação. Uma disputa aberta, abaixo do limite de duas correções, pode oferecer esse botão mesmo quando nenhuma pergunta aguarda resposta. O conjunto corrigível inclui respostas sem carimbo de materialização, ainda que mortas pelo C6. (`app/chamados/models.py:2700-2706`, `app/chamados/juizes.py:1694-1698`, `1962-1968`.)
- O chamado aberto pode oferecer declaração de horário, motivo de ausência ou resposta textual independentemente de uma pergunta viva. (`app/templates/chamados/partials/_card_atendimento.html:215-231`, `431-441`.)
- O drawer Arquivados recupera os chamados retirados da lista, mas seu link leva ao detalhe. A equivalência das ações de correção e declaração nesse percurso [nao verificado]. (`app/chamados/views_arquivar.py:207-220`, `app/templates/chamados/partials/_meus_arquivados.html:28-38`.)

Portanto, os 774 são chamados cuja **inclusão pela exceção da janela** depende de perguntas mortas. A quantidade que pode sair sem perda de ação [nao verificado].

### ENTRADA-DE-OBRA

- **(1) Já faz? Não.** A seleção continua usando o pré-filtro generoso. (`app/chamados/services/janela_colab.py:61-69`.)
- **(2) Quanto afeta? Passa.** 222 colaboradores atingidos no seletor. Dias dos fatos e dinheiro errado exportado [nao verificado]. (`x_1/mede.py:34-38`.)
- **(3) Cabe na origem? Passa.** O defeito está na exceção do seletor de leitura. Aviso ou validação cadastral não corrigem essa seleção. (`app/chamados/services/janela_colab.py:54-74`.)

### Miolo do brief

- **Arquivo central:** `app/chamados/services/janela_colab.py:49-74`. Refinar a exceção pelo C6 existente.
- **Leitores:** `app/api/views.py:995`, `app/chamados/services/fio.py:462`, `app/chamados/views.py:233`, `app/chamados/views_arquivar.py:207`.
- **Escritores e portas a conferir:** nascimento da pergunta em `app/chamados/models.py:3424`, resposta em `app/chamados/services/disputa_emissao.py:1701`, correção em `app/chamados/models.py:2731` e `app/chamados/services/disputa_emissao.py:1801`, declaração e mensagem em `app/chamados/views.py:1082`.
- **Decisão:** a pergunta viva preserva a exceção à janela. A mudança de seleção deve preservar as ações autorizadas pelas portas existentes. (`app/chamados/services/janela_colab.py:55-69`, `app/chamados/models.py:2700-2706`.)
- **RED:** chamado encerrado fora da janela, disputa fechada, única pergunta aceita por `q_vivas` e morta pelo C6. Esperado: sai da lista de trabalho e aparece no Arquivados. (`app/chamados/models.py:4243-4250`, `app/chamados/views_arquivar.py:207-209`.)
- **Contra-exemplo:** chamado antigo com pergunta efetivamente viva permanece na lista. Disputa aberta com resposta corrigível sem materialização conserva a ação de correção. (`app/chamados/services/janela_colab.py:55-60`, `app/chamados/juizes.py:1962-1968`.)

## B — F1C4-3-NONE-LEITORES

**Alcance medido: 30 dias de um colaborador ativo**, de 21/11 a 20/12 inclusive. São 29 células com veredito `indefinida` e uma com veredito nulo. A sequência completa decorre da unicidade de colaborador/data. (`x_1/mede.py:40-45`, `app/escala/models.py:1994`, saída B do anexo.)

| Leitor | O que entrega hoje |
|---|---|
| Dia da frota | Soma a célula em `folga` e pula a classificação do veredito, inclusive `indefinida`. `app/relatorios/dia_da_frota.py:49-58`. |
| Dia do colaborador | Entrega `trabalha=null`, mas produz a frase «Dia sem trabalho previsto: nenhuma marca era esperada», salvo recusa anterior. `app/ponto/services/dia_do_colab.py:95-106`, `123-138`. |

Os 30 dias pertencem ao universo dos dois leitores. A passagem pelos filtros opcionais de empresa e ciclo da frota, a existência de `f.recusa` e o conteúdo efetivamente exibido ao usuário [nao verificado]. (`app/relatorios/dia_da_frota.py:37-48`, `app/ponto/services/dia_do_colab.py:124-125`.)

A decisão existente estabelece `None` como indeterminado. O juiz também considera o tipo de dia lavrado na ata e a cobertura parcial. Essas informações não vieram na medida. (`app/escala/models.py:1844-1846`, `app/chamados/juizes.py:502-517`.)

### ENTRADA-DE-OBRA

- **(1) Já faz? Não.** Os dois leitores usam `if not cel.trabalha`. (`app/relatorios/dia_da_frota.py:50`, `app/ponto/services/dia_do_colab.py:136`.)
- **(2) Quanto afeta? Não passa.** Um colaborador, 30 dias. Dinheiro errado exportado [nao verificado]. (`x_1/mede.py:42-45`.)
- **(3) Cabe na origem?** Cabe conferir o cadastro deste colaborador e usar o juiz vigente. A causa cadastral concreta [nao verificado]. (`app/chamados/juizes.py:502-517`.)

**Destino: lista ao DP, sem abrir obra pela medida atual.** (`CLAUDE.md:233-238`.)

## C — LOTE-CONHECE-A-IRMA

**Alcance medido: 2.526 perguntas na fila, 180 em conflito, 51 com uma única batida de outra pergunta da mesma disputa, em 28 colaboradores. Uma candidata ambígua.** (`x_1/mede.py:47-62`, saída C do anexo.)

### A identidade está provada?

O script consulta o juiz real `classe_do_lote`, recupera o slot real e as batidas apuráveis dentro de 60 minutos. Depois exige `pergunta_origem` diferente da própria pergunta e pertencente à mesma disputa. (`app/chamados/services/validacao.py:1338-1344`, `app/ponto/turnos.py:2992-3024`, `x_1/mede.py:49-59`.)

**Há uma lacuna na medida.** O significado da metade irmã inclui mesmo dia do turno e motivo complementar. O código atual também distingue a instância da pausa. O script não confere esses campos. (`app/chamados/services/materializacao.py:137-161`, `x_1/mede.py:57`.)

Assim, os 28 colaboradores são candidatos à correção. A quantidade que satisfaz integralmente a identidade da irmã [nao verificado].

A decisão escrita cobre a multiplicidade: exatamente uma irmã sai do conflito, duas ou mais mantêm `b_conversa`. O único caso ambíguo contado ainda precisa da conferência de identidade. (`app/docs/BACKLOG.md:2928`, `app/docs/PROMPTS.md:2569`.)

### ENTRADA-DE-OBRA

- **(1) Já faz? Não.** Qualquer batida apurável próxima provoca conflito, inclusive a da irmã. (`app/chamados/services/validacao.py:1341-1344`.)
- **(2) Quanto afeta? Pendente.** São 28 colaboradores candidatos. O alcance pelo conceito completo de irmã e dinheiro errado exportado [nao verificado]. (`x_1/mede.py:57-62`.)
- **(3) Cabe na origem? Passa.** A correção pertence ao classificador existente. (`app/docs/BACKLOG.md:2928`.)

### Miolo do brief, condicionado à confirmação do alcance

- **Arquivo central:** `app/chamados/services/validacao.py:1308-1344`, identidade da irmã em `app/chamados/services/materializacao.py:137-161`.
- **Leitores:** fila classificada em `app/chamados/services/validacao.py:1382`, prévia em `app/chamados/views_cobrar.py:384` e mensageria em `app/api/views_mensageria.py:560`.
- **Escritores:** lote reclassifica sob trava antes de validar (`app/chamados/services/validacao.py:1196-1208`). Plantio grava o elo de origem pela porta de batida (`app/chamados/services/materializacao.py:1745-1749`).
- **Decisão:** excluir do conflito exatamente uma batida identificada como metade irmã. Manter o conflito das demais batidas. (`app/docs/BACKLOG.md:2928`.)
- **RED:** resposta horária dentro da tolerância, com slot válido, cuja única batida próxima foi plantada pela metade complementar da mesma pausa, disputa e dia. Esperado `LOTE_A`. (`app/chamados/services/validacao.py:1328-1344`, `app/docs/PROMPTS.md:2569`.)
- **Contra-exemplo:** duas irmãs gravadas, ou batida próxima sem elo, ou de outro dia/motivo. Esperado `LOTE_B`. (`app/docs/BACKLOG.md:2928`, `app/chamados/services/materializacao.py:140-161`.)

---

**Fecho da sonda:** A passa nas três perguntas para a fatia de leitura, B fica abaixo do limiar e C depende da medida pela identidade completa. (`CLAUDE.md:233-238`, `x_1/mede.py:35-62`.)

O corte de 19/12 acrescenta uma quarta pergunta de dependência de juiz em obra viva. Sua conferência [nao verificado]. (`app/docs/CORTES.md:855`.)

## 20/12 10:11 · sessao deab98146be8 · FILA-LIVRE · leitura · origem=Code

RESUMO: achado | proximo: medir colaboradores distintos nas candidatas sem contagem | onde: app/docs/BACKLOG.md:1722

**Nenhuma obra confirmada para ocupar a vaga agora.** A varredura cobriu todo o bloco OBRAS, delimitado por `app/docs/BACKLOG.md:725` e `app/docs/BACKLOG.md:2988`.

## Candidatas que ainda precisam de contagem

Ordenação pelo efeito potencial para o usuário. [nao verificado]

### 1. Q-VIVAS-LEITORES-SEM-JUIZ — BACKLOG:1722

- **Defeito:** chamados antigos permanecem na lista de trabalho do colaborador por perguntas que o juiz considera mortas. `app/chamados/services/janela_colab.py:60`
- **Arquivos da cura:** `app/chamados/services/janela_colab.py:60` e `app/chamados/tests/test_c1_janela_colab.py:51`.
- **Leitores e escritor:** `app/api/views.py:994`, `app/chamados/views.py:231`, `app/chamados/services/fio.py:461`; escritor de carimbo em `app/chamados/models.py:3802`.
- **Número disponível:** 160 perguntas selecionadas indevidamente nas competências 10 e 11, 2.963 na frota. `app/docs/BACKLOG.md:1722`
- **RED proposto:** chamado fora da janela com todas as perguntas mortas desaparece da lista de trabalho.
- **Falta para o brief:** contar colaboradores distintos com chamados mantidos exclusivamente por esse defeito e validar o recorte sem interferência em competência exportada. [nao verificado]

### 2. F1C4-3-NONE-LEITORES — BACKLOG:1077

- **Defeito:** dois leitores ainda interpretam `trabalha=None` como folga ou dia sem marca esperada. `app/relatorios/dia_da_frota.py:50`, `app/ponto/services/dia_do_colab.py:136`
- **Arquivos da cura:** os dois leitores acima, consultando o juiz existente em `app/chamados/juizes.py:502`.
- **Leitores e escritores:** `app/api/views_mensageria.py:1844`, `app/api/views_mensageria.py:1993`, `app/colaboradores/services/ficha.py:282`; escritores da célula em `app/ponto/portas/celula.py:752` e `app/ponto/portas/celula.py:1646`.
- **Número disponível:** 196 dias indeterminados medidos em outro leitor, sem contagem atribuível a estes dois. `app/docs/RELATO-ARQUIVO.md:45749`
- **RED proposto:** dia indeterminado com marco apagado permanece visível como indeterminado.
- **Falta para o brief:** contar colaboradores afetados pelos dois leitores em competência aberta. [nao verificado]

### 3. LOTE-CONHECE-A-IRMA — BACKLOG:2928

- **Defeito:** a metade de intervalo já gravada é considerada conflito e impede a validação em lote da outra metade. `app/chamados/services/validacao.py:1342`
- **Arquivos da cura:** `app/chamados/services/validacao.py:1308` e `app/chamados/tests/test_fila_validar_lote.py:49`.
- **Leitores e escritores:** `app/chamados/views_cobrar.py:306`, `app/api/views_mensageria.py:560`; validação em `app/chamados/services/validacao.py:705` e materialização em `app/chamados/services/materializacao.py:2098`.
- **Número disponível:** 23 perguntas cujo único conflito era a irmã gravada. `app/docs/RELATO-ARQUIVO.md:44827`
- **RED proposto:** uma única irmã gravada permite a classe A, enquanto duas mantêm a classe B.
- **Falta para o brief:** contar colaboradores distintos e conferir disponibilidade de `validacao.py`, compartilhado com a P14. `app/docs/RELATO.md:1896`

### 4. DIA-FILA-HORA-DA-TENTATIVA-OFFLINE — BACKLOG:1936

- **Defeito:** as duas APIs registram a hora da recepção como hora da tentativa de saída offline. `app/api/views.py:631`, `app/api/views_core.py:620`
- **Arquivos da cura:** as duas APIs e `app/api/tests/test_dia_da_batida_f2.py:155`.
- **Escritor:** `app/chamados/services/disputa_emissao.py:646`. O consumo efetivo desse campo aninhado pela tela permanece [nao verificado].
- **RED proposto:** saída órfã enviada com atraso conserva a hora efetiva da tentativa.
- **Falta para o brief:** contar colaboradores com divergência real e comprovar o efeito no leitor. [nao verificado]

## Exclusões relevantes

| Obra | Motivo |
|---|---|
| A-TELA-PARTE-2 | 55 pessoas, mas espera FOLGA-TRABALHADA-RESOLVE. `app/docs/BACKLOG.md:2186`, `app/docs/RELATO.md:1884` |
| ROTULO-APLICADA-SEM-BATIDA | 88 colaboradores, construtor já despachado. `app/docs/RELATO.md:1811` |
| O38 | 13 pessoas, espera P14. `app/docs/BACKLOG.md:1499` |
| CONTRATO-20-E2-QUAL-ATO | 10 pessoas, depende da O-OUTBOX. `app/docs/BACKLOG.md:1234` |
| RECONCILIAR-SEM-GATILHO | 112 chamados, ainda falta identificar o gatilho omitido e contar colaboradores. `app/docs/BACKLOG.md:938` |

**Próximo passo:** leitura de alcance da Q-VIVAS-LEITORES-SEM-JUIZ, seguida da F1C4-3-NONE-LEITORES. Ambas conservam defeito observável no código desta cópia. `app/chamados/services/janela_colab.py:63`, `app/relatorios/dia_da_frota.py:50`

## 20/12 10:10 · sessao 21e8802e175a · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

RESUMO: verde | proximo: validacao pelo Code | onde: app/ponto/services/cartorio.py:1680

### Antes e depois

```diff
# cartorio.py:1675
- insumos = (bj, getattr(cob, 'status', None), lista, cel.dna)
+ insumos = (bj, getattr(cob, 'status', None), lista)

# cartorio.py:1680
- imp = impressao_insumos(*insumos, regra=_regra_do_dia(data), isento=_isento, **detalhes)
+ imp = impressao_insumos(*insumos, cel.dna, regra=_regra_do_dia(data), isento=_isento, **detalhes)

# cartorio.py:1693
- imprimir = partial(impressao_insumos, *insumos, isento=_isento, **detalhes)
+ imprimir = partial(impressao_insumos, *insumos, cel.dna, isento=_isento, **detalhes)
```

O hash permanece igual para os mesmos insumos, pois `cel.dna` continua sendo o quarto argumento posicional e a função de hash permanece intacta. (`cartorio.py:507`, `:594`)

### RED e prova

- O leitor AST volta a encontrar `cel.dna` explicitamente na chamada. (`escala/tests/test_d3_guarda_da_linha_celula.py:113`)
- Mutante descrito: devolver `cel.dna` à tupla e retirá-lo das duas chamadas, restaurando a violação original. (`cartorio.py:1675`, `:1680`, `:1693`)
- Sintaxe validada por compilação em memória, sem geração de bytecode. Diff restrito às três linhas indicadas.
- Suite e mutante [nao verificado], conforme o brief. Nenhum teste novo. [nao verificado]

## 20/12 10:09 · sessao 340f3d2bb3e6 · - · - · origem=Ronald (tmux)

Nenhum item das linhas 1367–2180 passou integralmente pelos seis critérios. [nao verificado] [nao verificado]

**Falta contagem de colaboradores**

- **Q-VIVAS-LEITORES-SEM-JUIZ** — a janela inclui chamados com perguntas selecionadas pelo prefiltro, sem consultar `pergunta_viva`. Contar pessoas com chamados indevidamente mantidos fora da janela. O número registrado é de perguntas. `app/docs/BACKLOG.md:1722`, `app/chamados/services/janela_colab.py:60`, `app/chamados/juizes.py:936`.
- **DIA-FILA-HORA-DA-TENTATIVA-OFFLINE** — as APIs registram a hora da recepção como hora da tentativa. Contar colaboradores com saída órfã offline e divergência entre as duas horas. `app/docs/BACKLOG.md:1936`, `app/api/views.py:631`, `app/api/views_core.py:620`. Consumo efetivo desse campo aninhado pelo usuário [nao verificado].

**Exclusões relevantes**

- ORIGEM-DISPUTA-S84-RETRO já corrigida. `app/ponto/models.py:24`, `app/docs/RELATO.md:6657`.
- V3-ALIMENTACAO-VAZIA precisa confirmar recusa efetiva pela lógica atual. `app/ponto/services/dia_pago.py:344`, `app/docs/BACKLOG.md:2093`.
- A4-FILA-DO-OPUS e PORTA-CONFERE-TRAVA-C3 tiveram zero ocorrências elegíveis na medida. `app/docs/RELATO.md:1885`, `app/docs/RELATO.md:1886`.
- PAR-NAO-ADJACENTE e FURO-APURADO-FALSE-EM-VEZ-DE-NONE aguardam ABONO-LE-O-CATALOGO. `app/docs/BACKLOG.md:1372`, `app/docs/BACKLOG.md:1854`.

## 20/12 10:09 · sessao c84b13e814ce · - · - · origem=Ronald (tmux)

**Nenhum item confirmado como elegível nas linhas 725–1366 do BACKLOG.** A triagem anterior dessa região também registrou ausência de obra pronta. `app/docs/RELATO.md:10067`, `app/docs/RELATO.md:10077`.

### Falta contagem

- **F1C4-3-NONE-LEITORES** — `app/docs/BACKLOG.md:1077`. Dois leitores continuam tratando `trabalha=None` como folga ou dia sem marca esperada, contrariando o juiz existente. Arquivos a tocar: `app/relatorios/dia_da_frota.py:50-52` e `app/ponto/services/dia_do_colab.py:136-138`. Leitores: `app/api/views_mensageria.py:1844,1992`, `app/colaboradores/services/ficha.py:281`. Fonte: célula consultada em `app/relatorios/dia_da_frota.py:38`; juiz em `app/chamados/juizes.py:502-517`. RED proposto: dia indeterminado com marco apagado não conta como folga nem informa ausência de marca prevista. Falta contar colaboradores distintos efetivamente afetados pelos dois leitores em competência aberta. Os 196 dias documentados pertencem à medição de outro leitor, e os 13 colaboradores somam três classes. `app/docs/RELATO-ARQUIVO.md:45749`.

- **RECONCILIAR-SEM-GATILHO** — `app/docs/BACKLOG.md:938`. Registro de 112 chamados que fechariam, sem contagem de pessoas. O comando permanece como vigia em `app/config/crons.py:430`, consulta `reconciliaria()` em `app/chamados/management/commands/reconciliar_chamados.py:95`. Escritor existente `app/chamados/models.py:695`; gatilhos `app/chamados/signals.py:397-402` e `app/chamados/reconciliador.py:1848`. Falta medir pessoas distintas, identificar o evento omitido e confirmar os arquivos da cura. RED proposto: fato que regulariza a premissa deve fechar o chamado pela porta existente. Persistência do caminho específico [nao verificado].

### Exclusões relevantes

- **LOTE-AGRUPA-POR-DIA-E-RASGA-O-PAR-DA-MEIA-NOITE** — `app/docs/BACKLOG.md:1247`. Ainda agrupa por dia do evento em `app/chamados/services/passivo_validado.py:105-128,572-580`, mas a mesma porta atua em competência exportada (`:540-550`). Falta contagem de pessoas e delimitação segura da cura. `app/docs/RELATO.md:10077`.
- **CONTRATO-20-E2-QUAL-ATO** — 16 cobranças, 10 pessoas, porém a atualização mantém dependência da O-OUTBOX e prevê atuação na porta de escala. `app/docs/BACKLOG.md:1234`, `app/docs/RELATO-ARQUIVO.md:49129`.
- **BO-[nome]-DESTRAVA** — 398 dias, 63 pessoas, já pousada em `a2f671609`. `app/docs/RELATO.md:10101,11090`.
- **COBPARC-FUROS-LEITOR-PARCIAL** — já no ar em `8946b97d6`. `app/docs/BACKLOG.md:933`.
- **BUGPAR103-PAUTA-RELE-A-LINHA** — 44 pessoas no universo, ocorrência efetiva depende de concorrência durante comando avulso; saída simples registrada. `app/docs/BACKLOG.md:1061`, `app/docs/RELATO.md:10322`.
- **ANALISAR-RELE-O-BANCO** — a implementação atual relê o estado dentro da trava antes de gravar. `app/chamados/models.py:788-807,893-902`.

## 20/12 10:01 · sessao 6072f112865b · ESMERIL-DA-FABRICA · leitura · origem=Code

RESUMO: vermelho | proximo: corrigir E1 sombra e comando, completar os REDs e reconferir | onde: bin/sombra.sh:606-615

## 1. E1 SOMBRA — Vermelho

**Universo completo? Não.** `--com-a-sombra` aceita um comando que deixa descendentes em segundo plano. O titular pode sair normalmente e apagar a pasta temporária antes que uma chamada herdada termine, perdendo seu registro mesmo com escritor disponível. (`bin/sombra.sh:606-615`, `bin/sombra_trava.sh:4-7,21-38`).

**Escritor único? Sim.** Os temporários guardam fatos por tentativa. A publicação do registro permanece sob autoridade do módulo. (`bin/registro_job.py:269-312,344-359`).

**Encaixe nos três titulares? Sim.** Há pontos para preparar antes da aquisição e concluir no EXIT, preservando o rc, inclusive sob `set -e` no diff. (`bin/sombra.sh:592-615,637-652`, `bin/simular_folha.sh:67-77,96-101`, `bin/diff_janela_he_total.sh:12-42`).

**Frase corrigida.** Cada chamada guarda id, declaração e identidade completos. O titular devolve seu descritor, preserva a pasta enquanto ela puder receber fatos e publica pelo módulo após a devolução efetiva da posse. Os fatos concluídos posteriormente ficam para o recuperador existente, sem espera operacional. (`bin/sombra_trava.sh:21-38`, `bin/registro_job.py:297-309,365-389`).

## 2. E3 RECIBO — Verde [nao verificado]

**Sim.** O id escrito pelo produtor fecha o contraexemplo de x_5. A remoção do id herdado precisa alcançar toda execução sem reserva utilizável, inclusive falhas de pipe, fork e publicação de `rodando`. (`bin/registro_job.py:438-445,466-474,485-507`).

**Não.** Nenhum leitor operacional encontrado quebra com o sufixo. Os leitores extraem o primeiro token ou o rc numérico. (`bin/acorda.py:82-83`, `bin/rc_sem_colher.py:219-222,313-315`, `bin/rito.py:41-47`).

**Frase corrigida.** Recibo leva exclusivamente o id da própria tentativa. Ausência de id ou `job=` vazio significa DESCOBERTO. (`bin/registro_job.py:438-445,485-507`).

## 3. E6 — Verde [nao verificado]

**Sim.** Um pipe exclusivo de erro, com close-on-exec e a ponta de escrita fechada no pai, distingue a falha de `execvpe` dos retornos legítimos 126 e 127. (`bin/registro_job.py:417-427,481-518`).

**Frase corrigida.** Falha comprovada de exec grava bruto nulo, AMBIENTE e diagnóstico fixo seguro. Execução nascida conserva seu bruto, inclusive 126 e 127. EOF isolado não prova nascimento quando o filho morre antes do exec. (`bin/registro_job.py:417-427,481-489`).

## 4. E7 ÁRVORE — Verde com frase corrigida [nao verificado]

**Não**, literalmente. O aval inclui a árvore na declaração imutável. A medição efetiva ocorre posteriormente e pode ser refeita na vez. (`app/docs/CORTES.md:756`, `bin/suite.sh:180-209,934-944`).

**Frase mínima.** A declaração imutável contém a árvore exigida, identificada pelo caminho relativo solicitado ou null. A árvore observada, com SHA ou null e descrição, integra os fatos do fechamento, gravados uma vez. (`app/docs/CORTES.md:756`, `bin/suite.sh:235-241,180-195`).

## 5. COMANDO — Vermelho

**Sim.** O próprio nome do programa pode conter um segredo. `executa` aceita um primeiro token arbitrário e realiza a reserva antes de tentar executá-lo. Gravar esse token ou seu basename permitiria o vazamento. (`bin/registro_job.py:423-439,710-714`).

**Frase corrigida.** Cada porta declara seu nome fixo e as opções próprias efetivamente consumidas pelo parser. `executa` grava um rótulo fixo de programa reconhecido, ou `opaco`, e a contagem de argumentos. (`bin/suite.sh:236-254`, `bin/registro_job.py:710-714`).

## 6. REDs ainda furados

**Sim.** Completar os casos existentes:

| RED | Regra quebrada que poderia passar |
|---|---|
| E1 sombra | Descendente conserva FD 8 e termina depois do EXIT normal do titular. Cobrar publicação posterior sem perda do fato. `bin/sombra.sh:606-615`, `bin/sombra_trava.sh:21-38` |
| E3 | B herda o id de A antes de falhar a abertura. Cobrar também recibos que nomeiam registro aberto ou ilegível, ambos INDETERMINADO. `bin/registro_job.py:224-239,438-445,485-507` |
| E6 | Falha de execução 126 continua confundida com retorno legítimo 126. Acrescentar esse par ao caso 127. `bin/registro_job.py:424-427` |
| E7 | Declaração alterada durante o fechamento. Comparar a declaração na reserva e após o término. `bin/tests/test_registro_job.sh:82-97`, `bin/registro_job.py:344-359` |
| Comando | Segredo gravado pelo primeiro token, enquanto os argumentos seguintes são omitidos. Exercitar também o nome do executável como segredo. `bin/registro_job.py:423,710-714` |

**Decisão:** dois bloqueios de desenho, E1 sombra e comando, exigem correção do código a construir. (`bin/sombra.sh:606-615`, `bin/registro_job.py:710-714`).

Execução dos REDs e incidência em produção [nao verificado]. Nenhum arquivo foi escrito.

## 20/12 10:00 · sessao 320a79531db1 · - · - · origem=Ronald (tmux)

**E3 — Sim, verde no desenho.** O recibo deve carregar exclusivamente o ID da própria tentativa. Em qualquer falha da abertura, inclusive pipe, fork ou publicação de `rodando`, remover o ID herdado. B escreve sem ID e permanece DESCOBERTO mesmo depois do fechamento de A. `bin/registro_job.py:438-445,466-474,485-487,503-507`.

**Leitores — Não.** Os leitores encontrados aceitam o sufixo ` job=<id>`. A ACORDA lê o primeiro token, o juiz extrai o RC numérico e `rito` reutiliza esse extrator. `bin/acorda.py:82-83`, `bin/rc_sem_colher.py:219-222,313-315`, `bin/rito.py:41-47`.

Os modelos de lançadores da sessão ainda usam a linha antiga. Sua adaptação no pouso está prevista pelo desenho, execução [nao verificado]. `app/docs/MODO-CHAT-CODEX.md:24-30,43-49`.

**RED — Sim, resta lacuna.** Cobrar também recibo que nomeia registro aberto ou ilegível, ambos INDETERMINADO, e assegurar que B herda o ID de A antes de provocar falha de abertura. `bin/registro_job.py:224-239,438-445,485-507,533-537,629-636`.

## 20/12 10:00 · sessao 59a440f1d184 · - · - · origem=Ronald (tmux)

- **E6 — Sim.** Pipe exclusivo de erro com close-on-exec distingue falha do `execvpe` de retorno legítimo 126/127. Bruto permanece nulo quando o nascimento não é comprovado. A evidência usa diagnóstico fixo, como a linha 425 atual. `bin/registro_job.py:407-427,481-518`.
- **Comando — Vermelho.** `executa` admite `argv[0]` arbitrário e reserva antes do `execvpe`. Mesmo um segredo passado como nome de programa inexistente pode entrar no JSON pelo desenho. Frase corrigida: gravar rótulo fixo de programa reconhecido ou `opaco`, e quantidade de argumentos. `bin/registro_job.py:423-439,710-714`.
- **RED — Sim, faltam dois casos.** Comparar falha de execução 126 com comando que retorna 126, além do par 127. Verificar também segredo no primeiro token do comando, pois o teste de argumento secreto posterior passa com essa fuga. `bin/registro_job.py:424-427,710-714`, `bin/tests/test_registro_job.sh:298-304`.

Execução futura [nao verificado].

## 20/12 10:00 · sessao 10013a8a41e2 · - · - · origem=Ronald (tmux)

**E1 sombra — não, com uma divergência remanescente.** `--com-a-sombra` aceita comando arbitrário, inclusive aquele que deixa descendente em segundo plano conservando FD 8. O titular pode sair normalmente e apagar a pasta antes da conclusão desse descendente, perdendo uma tentativa com o escritor disponível. (`bin/sombra.sh:606-615`, `bin/sombra_trava.sh:4-7,21-38`).

Frase corrigida: o titular fecha apenas seu descritor, conserva a pasta enquanto puder receber fatos válidos e publica pelo módulo após a devolução da posse efetiva, sem esperar pelo descendente.

**Escritor único — sim.** O temporário contém fatos por tentativa. O módulo publica o registro com identidade própria, declaração e autoridade do titular. (`bin/registro_job.py:269-312,344-359`).

**Encaixe nos três titulares — sim.** A reserva pode preceder a aquisição e o EXIT preservar o RC já decidido, inclusive sob `set -e` no diff. (`bin/sombra.sh:592-615,637-652`, `bin/simular_folha.sh:67-77,96-101`, `bin/diff_janela_he_total.sh:12-42`).

**RED — sim, pode passar com a regra quebrada.** Falta o descendente que conserva FD 8 e termina depois do EXIT normal do titular. (`bin/sombra_trava.sh:4-7`, `bin/sombra.sh:606-615`).

Ocorrência em produção e execução dos REDs [nao verificado].

## 20/12 09:59 · sessao f4bff7ca4865 · DIA-FILA-ABANDONO-COMPETENCIA · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED, mutantes e suite, seguido do opus verificador | onde: app/ponto/management/commands/marcar_abandono_provisorio.py:17

**Verde de sintaxe.** Certificação comportamental [nao verificado]. [nao verificado]

## 1. Decisões implementadas

| Decisão | Implementação |
|---|---|
| D1 | Consulta única das rejeitadas por colaborador, maior fim por data inicial e derivação canônica quando o fim é nulo. `app/ponto/management/commands/marcar_abandono_provisorio.py:17-26` |
| D1 | Consulta K6 para todas as competências do intervalo, com cache por empresa, mês e ano. Qualquer entrega impede a chamada à porta e incrementa o contador. `app/ponto/management/commands/marcar_abandono_provisorio.py:120-131` |
| D2 | Empresas travadas em ordem crescente, seguida da trava coletiva dos colaboradores e releitura pelo mesmo queryset de elegibilidade. `app/ponto/management/commands/marcar_abandono_provisorio.py:86-98` |
| D3 | Empresa relida fora do conjunto travado adia o candidato e imprime a mensagem de cadastro alterado. `app/ponto/management/commands/marcar_abandono_provisorio.py:100-105` |
| D4 | Preservados o intervalo candidato, a porta canônica, os contadores existentes e o rollback do dry-run. `app/ponto/management/commands/marcar_abandono_provisorio.py:116-159` |

**D5 — conferência da porta.** A leitura de `garantir_ausencia` identifica `_reabrir` como caminho de alteração da ausência existente. Os retornos por sobreposição devolvem a linha existente sem salvá-la. A transição da rejeitada persiste também o `data_fim` derivado, justificando expressamente T1b. `app/ponto/services/ausencia.py:576`, `:589-599`, `:754-763`, `:1165-1175`.

## 2. Testes entregues [nao verificado]

Resultados esperados por inspeção estática. Execução [nao verificado].

| Teste | Resposta exigida | Local | [nao verificado]
|---|---|---|
| T1 | Rejeitada, trilha e acervo intactos. Quatro dias ignorados e zero criações. | `app/ponto/tests/test_abandono_nucleo.py:298` |
| T1b | Mesma proteção com `data_fim=None` e `dias_corridos=2`. | `app/ponto/tests/test_abandono_nucleo.py:304` |
| T1c, adicional | Protege o maior fim entre duas rejeitadas do mesmo dia. | `app/ponto/tests/test_abandono_nucleo.py:313` |
| T2 | Reabre a linha original e cria somente as faltas de 22 e 23/10. | `app/ponto/tests/test_abandono_nucleo.py:321` |
| T3 | Transferência para empresa fora das travas, zero faltas e mensagem de adiamento. | `app/ponto/tests/test_abandono_nucleo.py:369` |
| T4 entregue | Empresa nova já travada, zero faltas e oito dias ignorados. | `app/ponto/tests/test_abandono_nucleo.py:408` |
| T4 aberta | Ambos os candidatos recebem as quatro faltas esperadas. | `app/ponto/tests/test_abandono_nucleo.py:413` |
| T5 | Desligamento entre seleção e trava impede a escrita. | `app/ponto/tests/test_abandono_nucleo.py:418` |
| T6 | Corte 3, janeiro de 2027 entregue. Somente 03, 04 e 05/01 recebem faltas. | `app/ponto/tests/test_abandono_nucleo.py:430` |
| T7 | Comparação da linha inteira do contador. | `app/ponto/tests/test_abandono_nucleo.py:127`, `:158`, `:171`, `:202`, `:237` |

A simulação de mudança cadastral chama a trava original e grava pela porta `salvar_inteiro`, com instância recém-lida e `ato_da_fixture`. `app/ponto/tests/test_abandono_nucleo.py:342-366`.

## 3. RED-CERTO — motivo esperado na BASE

- **T1.** A competência 10 permite a reabertura que alcança a competência 11 entregue. Falha esperada na igualdade das linhas e na ausência de chamadas à porta. `app/ponto/tests/test_abandono_nucleo.py:290-292`.
- **T1b.** O salvamento da reabertura deriva e persiste o fim em 21/10. Falha esperada na igualdade das linhas. `app/ponto/services/ausencia.py:1175`, `app/ponto/models.py:917-922`, `app/ponto/tests/test_abandono_nucleo.py:290`.
- **T3.** A instância antiga autoriza faltas pela empresa anterior. Falha esperada na inexistência de ausências. `app/ponto/tests/test_abandono_nucleo.py:379`.

T1c, T4 entregue e T5 também têm RED comportamental esperado. T2, T4 aberta e T6 são controles das respostas que precisam ser preservadas. `app/ponto/tests/test_abandono_nucleo.py:313`, `:321`, `:408`, `:413`, `:418`, `:430`.

RED executado [nao verificado].

## 4. Mutantes para o Code

Cada mutante abaixo deve ser aplicado individualmente. Morte efetiva [nao verificado]. [nao verificado]

| Mutante | Antes → depois | Asserção esperada que o mata |
|---|---|---|
| M1 — olhar somente o dia | `fim = fins_rejeitadas.get(dia, dia)` → `fim = dia` | T1, igualdade das linhas. `app/ponto/tests/test_abandono_nucleo.py:290` |
| M2 — ignorar dias corridos | `fim = data_fim or derivar_data_fim(...) or data` → `fim = data_fim or data` | T1b, igualdade das linhas. `app/ponto/tests/test_abandono_nucleo.py:290` |
| M3 — primeira competência | `competencias_do_fato(colab, dia, fim)` → `competencias_do_fato(colab, dia, fim)[:1]` | T1, igualdade das linhas. `app/ponto/tests/test_abandono_nucleo.py:290` |
| M4 — ausência de releitura | `colab = relidos.get(anterior.pk)` → `colab = anterior` | T3, zero ausências. `app/ponto/tests/test_abandono_nucleo.py:379` |
| M5 — releitura sem elegibilidade | `ativos.filter(pk__in=colab_ids)` → `Colaborador.objects.filter(pk__in=colab_ids)` | T5, zero ausências. `app/ponto/tests/test_abandono_nucleo.py:426` |
| M6 — seguir com empresa não travada | Remover o bloco `if colab.empresa_id not in empresas_travadas:` incluindo seu `continue`. | T3, mensagem obrigatória e contador zero. `app/ponto/tests/test_abandono_nucleo.py:380-382` |
| M7 — inverter travas | Mover `PerguntaDisputa.trava_na_ordem(colab_ids)` para antes do laço de empresas. | Precedência das travas. `app/ponto/tests/test_abandono_nucleo.py:235-236` |
| M8 — perder maior fim | `.order_by()` → `.order_by('pk')` e `fins[data] = max(fins.get(data, data), fim)` → `fins[data] = fim` | T1c, preservação das rejeitadas. `app/ponto/tests/test_abandono_nucleo.py:290`, `:313` |
| M9 — consulta por dia | Mover `fins_rejeitadas = _fins_das_faltas_rejeitadas(colab)` para dentro do laço de datas. | Cardinalidade exata de uma consulta. `app/ponto/tests/test_abandono_nucleo.py:293` |
| M10 — trava individual | `PerguntaDisputa.trava_na_ordem(colab_ids)` → chamar a porta individualmente para cada PK. | Primeira chamada contém o lote completo. `app/ponto/tests/test_abandono_nucleo.py:233` |
| M11 — contador incorreto | Na impressão, `{ignorados_entregue}` → `{ignorados_entregue * 10}` | T7, linha inteira. `app/ponto/tests/test_abandono_nucleo.py:127` |
| M12 — impedir reabertura aberta | `if any(entregues[chave] for chave in chaves):` → acrescentar `or len(chaves) > 1`. | T2, status reaberto. `app/ponto/tests/test_abandono_nucleo.py:327` |
| M13 — adiar toda transferência | Acrescentar `or colab.empresa_id != anterior.empresa_id` à condição de D3. | T4 aberta, datas esperadas. `app/ponto/tests/test_abandono_nucleo.py:404` |
| M14 — ano fixo | `(colab.empresa_id, mes, ano)` → `(colab.empresa_id, mes, 2026)` | T6, igualdade das datas. `app/ponto/tests/test_abandono_nucleo.py:441` |
| M15 — corte fixo | Inserir `colab.empresa.dia_inicio_competencia = 21` antes da derivação das competências. | T6, igualdade das datas. `app/ponto/tests/test_abandono_nucleo.py:441` |

## 5. LEI-AKITA

- Origem: `app/ponto/management/commands/marcar_abandono_provisorio.py:120`.
- Testemunhas: `app/folha/export.py:668` e `app/ponto/services/fechamento.py:1962`.
- Escritor canônico da ausência: `app/ponto/services/ausencia.py:754`.
- Autoridades de trava: `app/folha/export.py:599` e `app/chamados/models.py:3239`.
- Juízes novos: zero. `app/ponto/management/commands/marcar_abandono_provisorio.py:24`, `:121-131`.
- Padrão: o mesmo da volta 1, conforme o brief.

## 6. Prova e pendências

`PYTHONDONTWRITEBYTECODE=1 python3 -m py_compile` executado nos dois arquivos autorizados. **RC 0**, com cache temporário removido e nenhuma saída na busca por bytecode nos diretórios dos arquivos.

- [marcar_abandono_provisorio.py](ponto/management/commands/marcar_abandono_provisorio.py)
- [test_abandono_nucleo.py](ponto/tests/test_abandono_nucleo.py)

Suite, RED na BASE, morte dos mutantes, confirmação independente do hash e impacto em produção [nao verificado]. [nao verificado]

A certificação permanece com o Code e o opus verificador.

## 20/12 09:57 · sessao 1d99933b1c5d · ESMERIL-DA-FABRICA · leitura · origem=Code

RESUMO: vermelho | proximo: corrigir as divergencias remanescentes do desenho e reconferir | onde: bin/simular_folha.sh:68

## 1. Reconferência das divergências

| Item | Veredito | Conferência |
|---|---|---|
| E1 suite | Verde | Sim. O temporário independente de `_RCF` preserva o repasse de sinais e permite publicar o bruto depois da devolução da vez. `bin/suite.sh:210-223,959-998` |
| E1 sombra | **Vermelho** | A herança está incompleta e a unidade por ocupação pode esconder tentativas distintas. `bin/sombra.sh:606-615`, `bin/simular_folha.sh:67-70` |
| E3 | **Vermelho** | A fotografia identifica mudança do arquivo, mas ainda permite atribuí-la à tentativa errada. `bin/registro_job.py:429-445,512-518` |
| E5 | Verde | Frase corrigida. Todos os avisos, inclusive os do próprio Bash quando o módulo falta, usam o canal seguro ou `/dev/null`. `bin/suite_impacto_host.sh:27-33`, `bin/volta_intermediaria.sh:31-57` |
| E6 | **Vermelho** | Ainda falta distinguir executor que não nasceu de executor que devolveu legitimamente 126 ou 127. `bin/registro_job.py:417-427,487,512-518` |
| E7 | **Vermelho** | A representação perde a descrição da árvore já medida e deixa indefinido o momento da declaração imutável. `bin/suite.sh:180-195,307-318,668-689,935-944` |
| E8 | Verde no desenho | As três fixtures restauradas ficam sem escritor adjacente. Execução futura [nao verificado]. `bin/tests/test_suite_impacto_host_mundo.sh:106-113,223-229`, `bin/tests/test_suite_impacto.py:114-119`, `bin/tests/test_volta_intermediaria_rc.sh:10-40` |
| `executa` | Verde no princípio | A exceção explícita resolve a incompatibilidade apontada por x_5. O orçamento anterior ao comando inclui reserva, publicação de `rodando` e recuperação. `x_3_contrato_atual.md:8-9`, `bin/registro_job.py:429-518` |
| Comando | **Vermelho** | Selecionar todo argumento iniciado por `--` pode gravar um valor posicional secreto. `executa` admite comandos arbitrários. `bin/registro_job.py:710-714` |

### E6 — frase corrigida

Bruto da pista vem do recibo identificado, inclusive quando uma decisão posterior de transporte ou certificação impede o verde. Bruto desconhecido permanece nulo. A recusa de montagem anterior ao Ruff também deixa bruto nulo, pois o `ruff_rc=71` é atribuído pela porta. A exigência de decisão pela CLI e API está resolvida no texto. (`bin/suite.sh:787-815,833-853`, `bin/volta_intermediaria.sh:75-94`, `bin/registro_job.py:335-351,407-414,725-732`).

### E7 — frase corrigida

A árvore conserva também a descrição de `ARVORE_RUN`, que distingue cópia suja, ausência de Git, subpasta e falha de medição. A reconferência na vez ocorre somente quando há `DIR`. Falta definir como conservar a declaração imutável quando a suite abre seu ID antes da volta e da escolha da rota. (`bin/suite.sh:62-71,180-208,307-318,679-698`, `app/docs/CORTES.md:756`).

A regra de obra está resolvida no texto. O caminho seletivo recebe o ambiente herdado por `vizinhos_da_volta.py` e `suite_impacto.py`. (`bin/vizinhos_da_volta.py:27-33`, `bin/suite_impacto.py:298-306`).

Para o comando, conservar somente nomes de opções identificados como tais pela porta. Em comando opaco, um argumento como `--SEGREDO` pode ser simplesmente um valor entregue ao programa. (`bin/registro_job.py:423,710-714`).

## 2. E1 sombra — universo e titulares

A equivalência cabe para etapas internas de uma mesma operação. A regra geral por ocupação **não cabe integralmente no contrato literal**.

Uma foto chama `sombra.sh --conferir` e `--cobre-competencia`, cada qual com RC próprio. Além disso, `--com-a-sombra` admite qualquer comando, inclusive duas sondas `sombra.sh --rodar` distintas sob a mesma trava. A exceção de `suite --na-vez` trata expressamente da mesma execução. A ocupação da trava, isoladamente, é insuficiente para estabelecer essa identidade. (`bin/simular_folha.sh:67-77`, `bin/sombra.sh:606-615,637-647`, `x_3_contrato_atual.md:7-9,25`).

Há ainda duas divergências operacionais.

- `simular_folha par` e `diff_janela_he_total.sh` também podem ser chamados com trava herdada pelo comando admitido em `--com-a-sombra`. A regra de herança precisa alcançá-los. (`bin/sombra.sh:606-615`, `bin/sombra_trava.sh:21-22`).
- Fechar FD 8 no titular garante o fechamento daquele descritor. Descendentes podem conservar o descritor herdado. O fechamento do registro precisa respeitar a devolução efetiva, sem alterar a posse da trava existente. (`bin/sombra_trava.sh:4-7,26-38`).

**Titulares encontrados na cópia**

| Titular | Aquisição |
|---|---|
| `sombra.sh` | `bin/sombra.sh:592,605,610,641` |
| `simular_folha.sh` | `bin/simular_folha.sh:67,96` |
| `diff_janela_he_total.sh` | `bin/diff_janela_he_total.sh:18` |

Existem também aquisições breves para sondagem em `bin/handoff_sessao.sh:263-275` e `bin/disjuntor.py:435-454`. As fixtures adquirem travas descartáveis em `bin/tests/test_disjuntor.sh:244,251,307,646` e `bin/tests/test_b3_solta_sozinho.sh:817-818`.

Nenhum selo pétreo encontrado nomeia os dois scripts. A referência a `simular_folha.sh` está em `bin/tests/test_crons_na_documentacao.sh:18-23`, fora da lista de `bin/codex_pergunta.sh:345-358`.

## 3. E3 — identidade do recibo

A foto distingue reescrita byte a byte idêntica quando muda o inode, mtime ou ctime. Em reescrita no mesmo inode, depende da mudança observável dos timestamps. A casa já utiliza essa comparação, acrescentando `st_dev`. Garantia absoluta da resolução do sistema de arquivos [nao verificado]. (`bin/colher_rc.py:54-63`, `bin/codex_pergunta.sh:868-879`).

| Rotina | Efeito encontrado |
|---|---|
| Compressão | Seleciona `.log`. `bin/retencao_disco.py:385-407` |
| Colheita | Confere o recibo e publica PROXIMO e RELATO. `bin/colher_rc.py:94-111,155-168` |
| ACORDA | Lê o recibo e registra sua própria trilha. `bin/acorda.py:82-114` |
| Rito dos avais | Documenta movimentação do `r.rc` para `vN/`, preservando mtime. Efeito sobre ctime [nao verificado]. `bin/rc_sem_colher.py:115-125` |

O rito dos avais está fora da varredura atual de pastas de obras. Corrigir a expressão de x_1 para `logs/<OBRA>/`, conforme x_3. (`bin/registro_job.py:541-549`, `x_3_contrato_atual.md:10`).

**Contraexemplo decisivo.** A tentativa A fotografa um recibo velho. Uma tentativa B, cuja reserva falhou, executa diretamente e reescreve o mesmo recibo. A termina sem escrevê-lo e fotografa a versão produzida por B. Pela regra de x_1, existe exatamente um registro terminado com a foto atual. O recibo de B seria falsamente COBERTO. (`bin/registro_job.py:429-445,512-518`, `app/docs/MODO-CHAT-CODEX.md:24-30`).

Mudança da foto precisa estar acompanhada de vínculo comprovado ao produtor. Sem essa prova, permanece INDETERMINADO. A etapa preparada previamente também requer vínculo pelo insumo declarado, pois a regra atual ainda depende de sobreposição temporal. A busca do vínculo deve alcançar registros anteriores à janela que tenham produzido recibos dentro dela. (`bin/registro_job.py:536-552,636,655`).

## 4. E8 — retorno dos três selos

Pela inversão dos hunks de x_6, as fixtures restauradas deixam de copiar o módulo. Assim, nenhuma delas escreveria JSON do registro.

| Selo | Local da porta | Destino hipotético com o módulo adjacente e a raiz padrão de x_1 |
|---|---|---|
| MUNDO | `$T/porta/` e `$T/git-montagem/` | `$T/logs/registro_jobs` |
| Impacto | `self.root/porta/bin/` | `self.root/porta/logs/registro_jobs` |
| Volta RC | `$T/<caso>/bin/` | `$T/<caso>/logs/registro_jobs` |

(`bin/tests/test_suite_impacto_host_mundo.sh:106-113,223-229`, `bin/tests/test_suite_impacto.py:74-119`, `bin/tests/test_volta_intermediaria_rc.sh:10-40`, `bin/registro_job.py:59-68`).

O retorno é compatível com as portas registrando, desde que os avisos de escritor ausente respeitem E5. Há provas que exigem diagnóstico exato e seriam afetadas por esses avisos. (`bin/tests/test_volta_intermediaria_rc.sh:83-90`, `bin/tests/test_suite_impacto.py:1025-1037`).

Igualdade byte a byte com o blob da main e execução dos três selos [nao verificado]. A cópia fornecida não contém o repositório Git.

## 5. REDs ainda furados

| RED | Regra quebrada que poderia passar | Asserção que falta |
|---|---|---|
| E1 suite | Publicação prematura em `_RCF` ou demora no repasse de sinais. | Bruto separado, prontidão de `_RCF` e repasse de TERM, INT e HUP enquanto o executor existe. `bin/suite.sh:959-990` |
| E1 sombra | `par` ou diff abre registro sob trava herdada. | Executá-los também dentro de um titular anterior e observar a devolução efetiva. `bin/sombra.sh:610-615`, `bin/simular_folha.sh:96-101` |
| E3 | Foto de relance descoberto atribuída à tentativa registrada. | Relance concorrente sem registro, reescrita idêntica e tentativa ainda aberta declarando o caminho. `bin/registro_job.py:429-445,512-518` |
| E4 | Perda com rastro desaparece do censo. | Cobrar também a classificação do rastro independente e a declaração de quantidade desconhecida quando não há rastro. `bin/registro_job.py:525-622` |
| E5 | Escritor permanentemente desativado. | Exercitar a porta verdadeira com escritor disponível e indisponível, incluindo FD fechado. `bin/tests/test_registro_job.sh:240-246` |
| E6 | Falha de `execvpe` registrada como bruto 127. | Comparar comando inexistente com comando que efetivamente devolve 127. `bin/registro_job.py:417-427,512-518` |
| E7 | Obra correta apenas na volta inteira, árvore incorreta ou segredo em argumento iniciado por `--`. | Exercitar também a volta seletiva, conferir SHA efetivamente medido, descrição e argumento secreto posicional. `bin/suite.sh:307-318,180-195`, `bin/registro_job.py:710-714` |
| E8 | Ambas as variantes omitem o registro e apresentam decisões iguais. | Exigir execução da porta nas duas variantes e JSON terminado com o RC observado na variante com escritor. `bin/tests/test_suite_impacto_host_mundo.sh:139-159`, `bin/tests/test_registro_job.sh:606-615` |

**Decisão:** o construtor ainda precisa receber as correções de E1 sombra, E3, E6, E7 e comando. Elas alteram o comportamento a construir. (`app/docs/CORTES.md:756`, `bin/sombra.sh:606-615`, `bin/registro_job.py:417-445`, `bin/suite.sh:180-195`).

Conferência exclusivamente por leitura. Uma janela do subagente excedeu a dieta, com 152 linhas em `bin/tests/test_suite_impacto_host_mundo.sh:552-703`. Nenhum teste foi executado. Efeito em produção [nao verificado].

## 20/12 09:56 · sessao fa3b65b61fd9 · ATA-X-TURNO-PAUSA · leitura · origem=Code

RESUMO: achado 54 | proximo: integrar o acusador como fatia da DIA, depois da entrada única, e repetir a sonda e o DIFF | onde: app/ponto/motor_calculo_v2.py:3013

## 1. Onde o motor deve acusar

A publicação específica `l084_pausa` está faltando no motor. O ponto de integração é `MotorBase.calcular_mes`, imediatamente antes da publicação de `resultado.dias_cadastro_x_realidade`. (`app/ponto/motor_calculo_v2.py:2979-3013`)

Nesse ponto já existem as duas alimentações necessárias.

| Alimentação | Autoridade atual |
|---|---|
| Turnos reconhecidos pelo juiz | `self._turnos_juiz_calc` — `app/ponto/motor_calculo_v2.py:2656` |
| Par real da pausa | `intervalos_do_turno(turno)` — `app/ponto/turnos.py:485-529` |
| Dia do turno | `turno.data_turno` — `app/ponto/motor_calculo_v2.py:2599-2609` |
| Dono dos marcos | `_md_o73`, escolhido entre vínculo e template — `app/ponto/motor_calculo_v2.py:2979-2983` |
| Pausas cadastradas | `EscalaColaborador.pausas_do_dia` e `TipoEscala.pausas_do_dia` — `app/escala/models.py:1313-1355`, `:290-317` |
| Marcos em instantes absolutos | `cadeia_do_dia` — `app/escala/utils.py:354-364` |
| Predicado das duas distâncias | `_cadastro_nao_descreve` — `app/ponto/motor_calculo_v2.py:2184-2202` |

### Escritores atuais

| Escritor | Formato publicado | [nao verificado]
|---|---|
| `_janela_do_dia` | `dia`, `causa=l084_do_dia`, entrada e saída reais e cadastradas, deltas. `app/ponto/motor_calculo_v2.py:1803-1813` |
| `_acusa_cadastro_x_realidade` | `dia`, `causa`, `real`, `cadastrado`, `minutos_fora`. `app/ponto/motor_calculo_v2.py:1839-1857` |
| `aplicar_tolerancia` | `dia`, pontas reais e cadastradas, deltas, sem causa explícita. `app/ponto/motor_calculo_v2.py:2241-2258` |

A coleção nasce vazia em cada cálculo e é entregue ao resultado pelo motor. (`app/ponto/motor_calculo_v2.py:2534-2536`, `:3013`)

O formato aproveitável de x_3 é:

```python
{
    'dia': data_turno,
    'causa': 'l084_pausa',
    'pausa_real': [ida_iso, volta_iso],
    'pausa_cadastrada': [ida_cadastrada_iso, volta_cadastrada_iso],
    'delta_ida_min': ...,
    'delta_volta_min': ...,
}
```

Referência do formato — `x_3_raia.patch`, trecho de `app/ponto/motor_calculo_v2.py:1685`.

**Deduplicação.** Uma ocorrência de `l084_pausa` por colaborador-dia, com reinicialização junto da coleção mensal. Preservar as outras causas existentes. A composição de resultados concatena listas de fatias, portanto o dedupe por instância de x_3 precisa também da prova de ausência de duplicação entre fatias e do recorte ao dia da competência. (`app/ponto/motor_calculo_v2.py:2534-2536`, `app/ponto/services/fechamento.py:120-124`, `:393-430`)

## 2. Raia x_3, trecho a trecho

As referências da raia abaixo correspondem aos hunks do patch fornecido.

| Trecho de x_3 | Destino na cópia atual |
|---|---|
| `motor_calculo_v2.py:1685` — `_acusar_pausa_l084` | **Serve.** Predicado existente, causa explícita, deltas assinados e publicação na coleção do motor. `app/ponto/motor_calculo_v2.py:2184-2202`, `:3013` |
| Mesmo trecho — `_acusar_pausas_dos_turnos` | **Adaptar.** Usar todas as pausas do dia, a cadeia absoluta existente e o dia da fatia. A aritmética particular de meia-noite da raia perdeu a necessidade. `app/escala/models.py:1313-1355`, `app/escala/utils.py:331-364`, `app/ponto/services/fechamento.py:393-430` |
| `motor_calculo_v2.py:2362` — reset do dedupe | **Serve**, junto do reset atual em `app/ponto/motor_calculo_v2.py:2536`. |
| `motor_calculo_v2.py:2796` — chamada antes da publicação | **Serve conceitualmente.** Ponto atual `app/ponto/motor_calculo_v2.py:3010-3013`. |
| `motor_calculo_v2.py:879` e `turnos.py:1512` — alimentação por papel da ata | **Pertence à DIA.** O pareador financeiro já recebe papel por outro caminho, assim como `turnos_do_colab`. `_turnos_do_juiz` ainda tem a entrada distinta. `app/ponto/motor_calculo_v2.py:528-554`, `:970-985`, `app/ponto/turnos.py:1526-1544`, `:1905` |
| `escala/utils.py:1835` — `_orfa_civil` | **Fora.** A árvore atual possui tratamento por identidade da batida e das sobras. `app/escala/utils.py:2156-2160`, `:2195-2197` |
| `escala/utils.py:2063` — METADE PAUSA | **Fora.** Reacende lâmpadas, remove órfãs e redefine ocupação após o casador. Contraria x_2. `app/escala/utils.py:515-521`, `:594-605`, `:669-688` |
| `cxr_na_lista.py:26` — campos e serialização | **Serve.** A allowlist atual perde os quatro campos da pausa. `app/ponto/services/cxr_na_lista.py:29-44` |
| `cadastro_realidade.py:394` — texto da pausa | **Serve.** O formatador atual cairia no texto de entrada e saída com campos ausentes. `app/escala/services/cadastro_realidade.py:447-466` |
| `diff_janela_he.py:67` — contador | **Serve.** A pausa acusada não deve aumentar o contador rotulado como retirada da janela. `app/ponto/management/commands/diff_janela_he.py:58-71`, `:130-134` |
| `test_medida_turno_do_par.py:254` — atualização de linhas | **Obsoleto.** A catraca atual trabalha com contagens por função e critério. `app/core/tests/test_medida_turno_do_par.py:250-257`, `:535-550` |
| `test_ata_x_turno_pausa.py:1` | Aproveitar premissas do juiz e controle de igualdade financeira. Descartar expectativas de reacendimento da ata, retirada das órfãs e ocupação forçada. `app/docs/CORTES.md:672` |
| `test_ata_pausa_l084_cxr.py:1` | Aproveitar testes do acusador, duas pausas, dedupe, transporte dos campos e integração pelo espelho. Adaptar a fixture à árvore atual. `app/ponto/tests/test_cxr_tela_le_o_motor.py:84`, `:172` |
| `test_juiz_do_par_uma_entrada.py:1` | Aproveitar o caso como prova de entrada única na DIA. `app/docs/CORTES.md:526`, `:842-849` |

**A guarda decidida em x_2 já está implementada.** A exceção exige simultaneamente distância do próprio marco ≤90 minutos e distância da dona do marco vizinho >15 minutos. A autoridade da ocupação continua `_match_marcos`. (`app/escala/utils.py:515-521`, `:594-605`, `:669-688`, `app/core/juizes.py:222`)

## 3. Leitores e consequências da causa nova

| Leitor | Resposta à causa nova |
|---|---|
| `cxr_na_lista.medir` | Aceita a causa arbitrária. Precisa transportar `pausa_real`, `pausa_cadastrada` e os dois deltas. Deduplica registros idênticos. `app/ponto/services/cxr_na_lista.py:29-44`, `:79-110` |
| `cadastro_realidade` | C12 recebe o item. Precisa do formatador da pausa para mostrar real, cadastrado e distâncias. `app/escala/services/cadastro_realidade.py:447-466` |
| `e6_oraculo` | Lê pertinência por dia, independentemente da causa. Pode mudar o dono residual de ESTRUTURA para CADASTRO. Preserva a precedência dos demais ramos. `app/ponto/management/commands/e6_oraculo.py:98-110`, `:162-195` |
| Espelho e janela de HE | As pendências exigem causa contendo `janela de HE`. O contador acima do teto exige a causa de chegada fora da janela. `l084_pausa` fica fora desses filtros. `app/ponto/janela_he.py:356-367`, `app/ponto/services/espelho.py:762-764`, `:1320-1322` |
| Export e retenção | Leem protestos, veredito, lâmpadas e exceção de furo exclusivamente de intervalo. `app/folha/export.py:1325-1353`, `:1422-1429`, `:1482-1488` |
| Porta do export | Consome pendências próprias de HE. `app/folha/porta_export.py:181-229` |
| Tela e PDF CxR | Imprimem o detalhe do C12. A ação apresentada depende do dono. `app/templates/escala/cadastro_x_realidade.html:31`, `app/escala/services/cadastro_realidade.py:891-905`, `:1435-1444` |
| Sinais Django | Receivers vinculados aos eventos de batida, ausência e justificativa. `app/ponto/signals.py:97-114`, `:167-204`. Disparo por acréscimo da acusação [nao verificado]. |
| Sinal C13 | Possui snapshot e regra próprios de par relâmpago. `app/ponto/services/par_relampago_na_lista.py:302-378` |
| Vigia da pausa | Lê a mesma decisão `nao_retem_pela_pausa`. `app/folha/services/vigia_pausa.py:48-74` |
| Vigia do fio | Um dia novo em CADASTRO pode mudar o diagnóstico para o balde `fio_do_admin`. `app/escala/services/cadastro_realidade.py:1365-1387`, `app/chamados/services/vigia_fio.py:185-216`, `:252-279` |
| Pauta dos discordantes | Dia já discordante, ativo e sem fio pode ingressar na Pauta DP pela mudança de dono. `app/ponto/services/pautas_dos_discordantes.py:46-98`, `:147-165`, `:201-213` |

### Achado lateral importante — razão da órfã

A grade consulta a CxR lavrada. A presença do dia pode alterar a razão de uma sobra externa de `PERIODO_ADICIONAL` para `PERIODO_FORA_ESCALA_CADASTRO`. (`app/escala/utils.py:1028-1058`, `app/escala/orfa_classe.py:91-119`)

Essa razão alcança texto da ata, espelho, calendário e PDF. (`app/ponto/services/cartorio.py:807-810`, `app/ponto/services/espelho.py:775-782`, `app/colaboradores/services/calendario.py:746`, `app/relatorios/pdf_espelho.py:594`)

O supra-juiz usa a razão como detalhe do código de órfã. A razão que interfere na identificação de ponta faltante, `SAIDA_SEM_ENTRADA`, pertence a outro ramo. A emissão de perguntas segue os protestos e marcos do cartório. (`app/ponto/supra_juiz.py:565-586`, `app/escala/orfa_classe.py:48-55`, `app/ponto/services/cartorio.py:1739-1750`, `:2141-2177`)

Incidência efetiva dessa mudança de texto e das pautas na população de x_1 [nao verificado].

### Contadores

- `l084_sem_causa` é o balde das causas vazias. Acrescentar `l084_pausa` aumenta a contagem da nova causa, preservando a conta das entradas antigas. (`app/ponto/services/cxr_na_lista.py:119-129`)
- `diff_janela_he` conta toda a lista como dias retirados da janela. A exclusão da nova causa proposta em x_3 serve. (`app/ponto/management/commands/diff_janela_he.py:70`, `:130-134`)
- **Outro leitor esquecido por x_3.** `diff_reclassificar_partido` também conta toda a lista e a rotula como dias que deixaram de gerar pontualidade. Precisa preservar a semântica desse contador ao receber a pausa. (`app/ponto/management/commands/diff_reclassificar_partido.py:204-229`, `:315-329`)

## 4. DINHEIRO IGUAL

A inspeção permite demonstrar a separação dos caminhos de cálculo.

| Rubrica | Caminho financeiro que deve permanecer intacto |
|---|---|
| Períodos e minutos | `_periodos_pelo_marco`, `periodos_do_dia` e cálculo mensal. `app/ponto/motor_calculo_v2.py:664-752`, `:2742-2778` |
| Atraso e saída antecipada | Escolha dos marcos, tolerância e Zona 5. `app/ponto/motor_calculo_v2.py:2241-2258`, `:3353-3374` |
| Intrajornada | Valoração dos intervalos e cálculo do período. `app/ponto/motor_calculo_v2.py:2145`, `:3053-3096` |
| Noturno | `_escrever_noturnas` recebe períodos e intervalos. `app/ponto/motor_calculo_v2.py:1114-1147` |
| Totais mensais | Propriedades derivadas dos períodos. `app/ponto/motor_calculo_v2.py:315-391` |

A lista é escrita e publicada pelo motor. Os métodos atuais de janela e tolerância também possuem efeitos financeiros próprios. O acusador da pausa deve reutilizar exclusivamente o predicado `_cadastro_nao_descreve` e acrescentar o relato à coleção. (`app/ponto/motor_calculo_v2.py:1803-1813`, `:2184-2202`, `:2241-2258`, `:3013`)

A prova estática da mudança fica condicionada ao patch final conter apenas essas operações de leitura e publicação.

**O que exige DIFF executado:**

- Igualdade de cada período, seus instantes, intervalos e minutos, por colaborador-dia.
- Igualdade de atraso, antecipada, intrajornada, noturno, HE e demais rubricas, por colaborador-competência.
- Igualdade da retenção e das pendências de HE.
- Integridade do gravado de setembro.

Essas condições decorrem dos caminhos financeiros acima e do aval literal em `app/docs/CORTES.md:518`. Resultado efetivo do DIFF [nao verificado].

O `diff_frota.medir` existente oferece as colunas GRAVADO, HOJE e NOVO pelo escritor real. Entretanto, seu universo parte dos fechamentos gravados e a leitura padrão da competência guardada retorna o próprio gravado. Para setembro, a porta atual admite derivação em memória com `somente_leitura=True, calcular_devido=True`. (`app/ponto/services/diff_frota.py:45-98`, `app/ponto/services/fechamento.py:648-671`, `:792-810`)

## 5. Resposta da regra aos casos de borda

| Caso | Resposta |
|---|---|
| L-084 pelas pontas externas | A causa do turno inteiro permanece. Se houver também par real da pausa que satisfaz as duas distâncias, publicar `l084_pausa` uma vez. `app/ponto/motor_calculo_v2.py:1803-1813`, `app/docs/CORTES.md:518` |
| Pausa pré-assinalada sem batida | Sem par real reconhecido, sem acusação específica da pausa. Preservar a decisão da INTERVALO e o resultado vigente em dia L-084. `app/ponto/turnos.py:525-529`, `app/docs/PROMPTS.md:3996` |
| Meia pausa realmente ausente | Sem par completo, sem acusação. Segue a regra existente do furo exclusivamente de intervalo. `app/ponto/turnos.py:525-529`, `app/docs/LEIS.md:83` |
| Meia pausa órfã na ata, mas inteira no juiz | Acusar se as duas distâncias excederem 180 minutos. A situação da órfã continua decidida pelo casador. `app/docs/CORTES.md:518`, `:672` |
| Duas pausas reais ou declaradas | Comparar cada par real com todos os pares declarados. Se alguma pausa cadastrada o descreve, aquele par fica sem acusação. Uma ocorrência da causa por dia. `app/escala/models.py:1313-1355`, `x_3_raia.patch` — `app/ponto/motor_calculo_v2.py:1685` |
| Escala atravessando meia-noite | Comparar instantes absolutos e publicar no dia do turno. `app/escala/utils.py:331-364` |
| Marco de pausa ausente na célula | A célula existente sem par declarado completo devolve ausência de pausa cadastrada. Motivo de CADASTRO, sem fabricar comparando pelo template. `app/escala/models.py:1336-1355`, `app/docs/PROMPTS.md:2095` |
| Colaborador desligado | Considerar o histórico que pertence à competência. O universo oficial inclui desligamentos cuja data alcança a janela. `app/ponto/services/fechamento.py:505-566` |
| Competência exportada | Medir a acusação em memória. Preservar TXT, fechamento e DiaPago entregues. `app/docs/LEIS.md:160-161`, `app/ponto/services/fechamento.py:648-671` |
| Par abaixo de 15 minutos | `intervalos_do_turno` exclui da valoração do descanso. O casador continua podendo ler sua geometria. `app/ponto/turnos.py:525-549`, `app/escala/utils.py:453-469` |

Há ainda a composição por borda posicional de dois turnos, que o realizado reconhece por caminho próprio. Quantos dos 54 AUSENTES dependem dessa forma [nao verificado]. (`app/ponto/turnos.py:621-682`, `:708-715`)

## 6. Condição literal de pouso e sonda [nao verificado]

### Placar demonstrado

| Competência | Dias AUSENTES |
|---|---:|
| 09/2026 exportada | 15 |
| 10/2026 aberta | 5 |
| 11/2026 aberta | 14 |
| 12/2026 aberta | 20 |
| **Total** | **54** |

Dos 86 dias com ambas as pontas acima de 180 minutos, 32 já têm alguma publicação na CxR e 54 estão ausentes, envolvendo 18 colaboradores. Dos 54, 39 pertencem às competências abertas. (`x_1_cxr_da_pausa.txt:63-75`)

A condição histórica continua sendo 10 de 10 turnos explicados, com dinheiro igual. A identidade individual dos dez turnos históricos e sua correspondência com os 86 dias atuais [nao verificado]. (`app/docs/CORTES.md:518`, `x_4_avais.txt:1`)

### Repetir a sonda fornecida

Usar a mesma `sonda.py`, indicada pelo hash `360a441c8610c700`, sobre a mesma fotografia da sombra, com instante e competências fixados. O conteúdo executável dessa sonda e a relação individual dos 54 dias [nao verificado]. (`x_1_cxr_da_pausa.txt:1-7`, `:67-75`)

Funções reais para a medição:

| Operação | Função |
|---|---|
| Universo de cada competência | `universo_da_competencia` — `app/ponto/services/fechamento.py:505` |
| Janela por empresa | `janela_fechamento` — `app/ponto/janelas.py:66` |
| Batidas e grade viva | `batidas_apuraveis`, `montar_grade_prevista_periodo` — `app/ponto/turnos.py:2992`, `app/escala/utils.py:2245` |
| Alimentação em lote | `CargaDaJanela` — `app/ponto/turnos.py:3295-3393` |
| Vínculo do dia | `vinculo_do_dia` — `app/escala/alimentacao.py:240` |
| Pares do juiz | `turnos_do_colab`, `intervalos_do_turno` — `app/ponto/turnos.py:1864`, `:485` |
| Pausas e marcos soberanos | `pausas_do_dia`, `cadeia_do_dia` — `app/escala/models.py:1313`, `app/escala/utils.py:354` |
| Publicação real | `espelho_do_colab(..., agora=...)['resultado'].dias_cadastro_x_realidade` — `app/ponto/services/espelho.py:1260-1322` |
| Transporte à lista | `cxr_na_lista.medir(agora=..., competencias=4)` — `app/ponto/services/cxr_na_lista.py:47-140` |

A lavra usual cobre apenas duas competências. Para a prova, conferir as quatro janelas efetivamente devolvidas. A ausência de cobertura da lavra possui resposta distinta de uma lista coberta e vazia. (`app/ponto/services/cxr_na_lista.py:27`, `:34`, `:165`, `app/ponto/tests/test_cxr_tela_le_o_motor.py:299-315`)

O fechamento da sonda deve entregar dois placares:

- Os dez turnos históricos, individualmente, com `l084_pausa` ou motivo demonstrado por turno.
- Os 54 dias AUSENTES identificados no ANTES, acompanhados individualmente no DEPOIS.

Cada motivo precisa sair da resposta real do juiz e do cadastro. Uma `l084_sem_causa` isolada é insuficiente para explicar a pausa. Falha do motor, dia fora da cobertura e divergência de alimentação precisam aparecer com número próprio. (`app/ponto/services/cxr_na_lista.py:91-129`, `app/docs/CORTES.md:518`)

Resultado desses dois placares [nao verificado].

## 7. Cruzamento com obras em voo

| Obra | Cruzamento |
|---|---|
| INTERVALO-PRE-ASSINALADO-CONTRATO | `ponto/juiz_batida.py::periodos_do_dia` e previsto do builder em `escala/utils.py`. `app/ponto/juiz_batida.py:225`, `app/escala/utils.py:1784`, `app/docs/CORTES.md:794`, `app/docs/RELATO.md:1704` |
| DIA-DA-BATIDA-JUIZ-UNICO | Entrada do juiz, dia do turno e marcos usados pelo motor. Cruzamento direto em `app/ponto/motor_calculo_v2.py:970-985`, `app/ponto/turnos.py:1526-1544`. |
| ABONO-LE-O-CATALOGO | Cobertura de ausência no builder, em turnos e escritor de ausência. `app/escala/utils.py:1274-1313`, `app/ponto/turnos.py:2867-2890`, `app/ponto/services/ausencia.py:1989`, `app/docs/BACKLOG.md:1372`, `:2326` |

**Ordem para evitar conflito:**

1. INTERVALO pousa separadamente, conforme o corte de 19/12. (`app/docs/CORTES.md:845`)
2. Resolver as alterações compartilhadas com ABONO antes de integrar a fatia concorrente de turnos/ausência. A ordem absoluta entre ABONO e INTERVALO [nao verificado].
3. DIA estabiliza a entrada única pelas portas e trabalha os sítios do motor depois da INTERVALO. (`app/docs/CORTES.md:842-849`)
4. Integrar o acusador como fatia da DIA, pois consome o juiz cuja entrada está em unificação. (`app/docs/CORTES.md:854-855`)

O BACKLOG registra a ATA interrompida, a invalidação do DIFF antigo e a necessidade de refazê-lo por competência, incluindo setembro. (`app/docs/BACKLOG.md:1941`)

## 8. Brief para o construtor

### Arquivos

| Arquivo | Intervenção delimitada |
|---|---|
| `app/ponto/motor_calculo_v2.py:3013` | Acusador, chamada mensal e dedupe junto da coleção existente. Reutilizar o predicado de `:2184-2202`. |
| `app/ponto/services/cxr_na_lista.py:29-44` | Transporte dos quatro campos da pausa. |
| `app/escala/services/cadastro_realidade.py:447-466` | Detalhe legível da causa no C12. |
| `app/ponto/management/commands/diff_janela_he.py:70` | Preservar o significado do contador de retirada da janela. |
| `app/ponto/management/commands/diff_reclassificar_partido.py:315-329` | Preservar o significado do contador de pontualidade. |

As mudanças de ocupação, guarda, ata e alimentação do juiz da raia ficam fora desta fatia. (`app/docs/CORTES.md:672`, `:842-855`)

### RED e mutantes

| RED | Resposta exigida | Mutante que deve morrer |
|---|---|---|
| Ambas as pontas >180 | Uma acusação com causa explícita | Suprimir o append |
| Uma ponta longe | Sem acusação | Trocar AND por OR |
| Exatamente 180 | Sem acusação | Trocar `>` por `>=` |
| Ambas 180 min + 1 s | Acusa | Arredondar antes da comparação |
| Pausa adiantada e pausa atrasada | Mesma decisão por distância absoluta | Remover `abs` |
| Par completo do juiz, uma órfã na ata | Acusa se longe nas duas pontas | Exigir duas órfãs ou dois missing |
| Meia pausa real ou subpiso | Sem acusação específica | Reparear ba

[truncado em 20000 de 21878 caracteres]

## 20/12 09:56 · sessao 8bde3a922ee6 · BO-ROTULO-FILA-DO-VERIF-RF2 · leitura · origem=Code

RESUMO: achado | proximo: redesenhar, unificar a carga de perguntas do GET | onde: app/api/views.py:991,1007,1094,1121,1156

## 1. O laço e sua origem

**É a mesma classe de defeito.** A i5 substituía a fotografia recente pela antiga ao decidir a correção. A i6 restaurou a instância recente para a correção, mas o rótulo continua misturando as duas fotografias e pode contaminar o julgamento seguinte pelo memo do C6. `app/api/views.py:1094,1121,1156`.

O bloqueio da i5 referente ao titular gestor pertence a outra classe e foi resolvido pelo brief D1/T2. `x_4_brief_i6.md:11-22`, `app/api/tests/test_rotulo_da_espera_no_app.py:256-263`.

O GET realiza duas cargas principais, com universos diferentes.

| Carga | Por que existe |
|---|---|
| `consulta_do_app` | Lista perguntas vivas do colaborador, inclusive de disputas não eleitas. `app/api/views.py:991`, `app/chamados/services/pergunta_no_app.py:45-79`. |
| `carga_dos_cartoes_do_fio` | Elege a disputa e carrega as perguntas do cartão, inclusive mortas, necessárias à disponibilidade de correção. `app/api/views.py:1007`, `app/chamados/services/fio.py:260-349`. |

Há ainda duas possíveis leituras sobrepostas.

- Eleição pelo destino quando falta disputa no container. `app/chamados/services/fio.py:173-184`.
- Projeção dos marcos faltantes dos chamados de furo. `app/api/views.py:1065-1081`, `app/chamados/services/declaracao_texto.py:612-621`.

Portanto, são duas cargas diretamente responsáveis pelos três campos em questão, podendo chegar a quatro caminhos de leitura de perguntas no GET. A quantidade efetiva de consultas em produção está [nao verificado].

A i6 acrescentou um mapa de instâncias por PK entre essas cargas. A origem da incoerência permanece anterior ao serializador do cartão. `app/api/views.py:991,1007-1017,1094`.

## 2. Julgamento dos bloqueios da i6

### Bloqueio 1 — Procede

Para uma única pergunta viva de conversa, em disputa própria eleita:

1. A consulta inicial carrega a pergunta pendente. `app/api/views.py:991`.
2. O POST de resposta grava texto, instante e ato. `app/api/views.py:2582-2602`, `app/chamados/services/disputa_emissao.py:1698-1739`.
3. O fio carrega a pergunta respondida. `app/api/views.py:1007`.
4. O rótulo recebe a instância pendente e a correção recebe a respondida. `app/api/views.py:1094,1121,1156`.

| Campo | Main, conforme x_3 | i6 |
|---|---|---|
| Rótulo | Com o DP | Falta a sua resposta |
| Resposta no payload | Pendente | Pendente |
| Disponibilidade de correção | `True` | `True` |

Referências da derivação em `app/api/views.py:1121,1130-1156`, `app/chamados/models.py:2700-2706`, `app/chamados/services/verbos.py:114-122,162-167`.

A variante da pergunta nascida entre as cargas também procede. A reabertura administrativa pode criar uma conversa que entra no fio e fica ausente da lista anteriormente carregada. `app/chamados/services/acoes_disputa.py:271-284`, `app/api/views.py:991,1007-1017`.

- **Duração:** limitada à fotografia daquele GET. Um novo GET, com dados estabilizados, refaz as cargas. `app/api/views.py:991,1007`.
- **Gravação pelo defeito:** nenhuma na pergunta ou disputa. São campos da resposta HTTP. `app/api/views.py:1121,1130-1156`.
- **Main:** já admitia divergência entre payload e correção. A contradição explícita envolvendo a nova cobrança foi introduzida pela obra, conforme o diff fornecido.

**Bloqueia.** Existe produtor pela porta real, e o efeito alcança precisamente a entrega obrigatória da fatia. Ser transitório reduz sua gravidade, mas não elimina a regressão pelo princípio vigente. `CLAUDE.md:162-169`.

### Bloqueio 2 — Procede

1. A consulta inicial elimina a pergunta trancada. Seu memo de tranca é privado. `app/chamados/services/pergunta_no_app.py:65-79`, `app/chamados/juizes.py:1308-1332`.
2. O fio carrega a pergunta, ausente do mapa de julgadas. `app/chamados/services/fio.py:327-347`, `app/api/views.py:1094`.
3. O rótulo julga a morte pelo C6 e aquece o memo da instância, além do memo avulso da tranca. `app/api/views.py:1121`, `app/chamados/juizes.py:963-978,1269-1292,1603-1607`.
4. O administrador reabre a competência pela porta existente. `app/ponto/views.py:1546-1569`, `app/ponto/services/fechamento.py:1803-1819`.
5. A correção encontra o julgamento anterior. A chave do memo contém a estampa das travas da transação corrente, que não acompanha a reabertura em outro request. `app/chamados/juizes.py:925-978,1234-1245`, `app/chamados/services/trava_do_colaborador.py:65-71`.

Na configuração de uma pergunta ainda sem carimbo de encerramento, com célula acusando furo, a reabertura permite que o C6 volte a julgá-la viva. `app/chamados/juizes.py:1603-1607,1649-1653`.

| Disponibilidade de correção | Resultado esperado no contraexemplo |
|---|---|
| Main, com julgamento ainda frio | `False` |
| i6, com julgamento aquecido pelo rótulo | `True` |

`app/chamados/models.py:2700-2706`, `app/chamados/juizes.py:963-978`.

- **Duração:** limitada ao request, pois os memos são descartados com suas respectivas instâncias e contextos. `app/chamados/juizes.py:953-955,1269-1274,1308-1332`.
- **Gravação pelo defeito:** nenhuma na pergunta ou disputa. O POST de correção reavalia a disponibilidade, inclusive sob trava. `app/chamados/models.py:2776-2818`.
- **Main:** também está sujeita a leituras desatualizadas entre requests. A antecipação do julgamento pelo próprio rótulo é nova nesta sequência, conforme x_3.

**Bloqueia.** O campo de correção, anterior à obra, pode ter seu resultado alterado pela introdução do rótulo. `CLAUDE.md:162-169`.

Os dois contraexemplos têm produtores de produção identificados. Reprodução executada das corridas e ocorrência em produção [nao verificado]. A dúvida permanece bloqueante pelo próprio princípio. `CLAUDE.md:166-169`.

O GET já possui a escrita de carimbo de leitura das notas, e o caminho da tranca pode alcançar o `get_or_create` do usuário de sistema. Essas operações são preexistentes. `app/api/views.py:1020`, `app/chamados/services/nota.py:126-134`, `app/chamados/juizes.py:1405-1407`, `app/core/utils.py:6-17`.

## 3. Uma fotografia para os três campos

**É possível compartilhar uma fotografia das perguntas, preservando os resultados da main com dados estáveis. Isso exige redesenhar a carga em `fio.py`.**

Há duas condições que impedem simplesmente escolher uma das listas atuais.

- A lista da API precisa conservar perguntas vivas de disputas não eleitas. R9 exige expressamente isso. `app/api/tests/test_rotulo_da_espera_no_app.py:176-185`.
- A correção precisa conservar o universo completo das perguntas da disputa eleita, mesmo quando todas estão mortas. A existência desse conjunto participa da decisão. `app/chamados/models.py:2700-2706`.

### Menor desenho viável

| Arquivo e sítio | Mudança |
|---|---|
| `app/chamados/services/fio.py:284-349` | Permitir ao GET carregar em lote a união dos dois universos, aproveitando `q_vivas()` e o recorte existente das disputas. Cada pergunta carregada alimentaria ambos os mapas conforme seu universo. |
| `app/chamados/services/pergunta_no_app.py:45-79` | Permitir que a consulta julgue as instâncias já carregadas, preservando a ordenação, o C6 e `particao_do_app`. |
| `app/api/views.py:991-1017,1094-1156` | Consumir a carga compartilhada e retirar a substituição por PK. Avaliar a disponibilidade e a espera sobre as mesmas instâncias, antes da apresentação do rótulo. |

A consulta deve aproveitar o lote de tranca existente sobre o universo necessário, inclusive as perguntas do fio eliminadas pelo prefiltro do app. `app/chamados/juizes.py:1308-1332`, `app/chamados/models.py:4232-4250`.

A eleição pelo destino merece aproveitar a carga quando aplicável, mantendo a precedência e o desempate existentes, inclusive quando a disputa eleita é externa. `app/chamados/services/fio.py:161-184`.

O custo é alterar o carregador compartilhado e permitir entrada de instâncias previamente carregadas na consulta do app. Os juízes existentes já fornecem a decisão necessária. `app/chamados/juizes.py:936-978`, `app/chamados/services/fio.py:226-257`.

### Quem mais lê

| Função | Outros leitores de produção localizados |
|---|---|
| `carga_dos_cartoes_do_fio` | Detalhe web, porta de correção, disponibilidade de ações, montagem do fio. `app/chamados/views.py:235`, `app/chamados/models.py:2725`, `app/chamados/services/fio.py:421,471`. |
| `_perguntas_das_disputas_do_fio` | Carga principal e carga complementar da explicação administrativa. `app/chamados/services/fio.py:335,490`. |
| `disputas_do_chamado_em_lote` | Eleição avulsa, outra API de disputa e escalonamento. `app/chamados/services/fio.py:134,348`, `app/api/views.py:2527`, `app/ponto/management/commands/escalonar_chamados_supervisao.py:149`. |
| `perguntas_do_app` | Consulta, juiz `_no_app`, medição, consulta por dia e ficha do colaborador. `app/chamados/services/pergunta_no_app.py:79,241,264`, `app/chamados/juizes.py:1886`, `app/colaboradores/services/ficha.py:166`. |
| `consulta_do_app` | Outra API de disputa, avisos, cobrança e projeção do app. `app/api/views.py:2466`, `app/chamados/services/aviso_pendencia.py:9`, `app/chamados/services/cobranca.py:48`, `app/chamados/services/pergunta_no_app.py:133`. |

**Limite do desenho:** preservar literalmente cada resultado concorrente da main e obter uma fotografia única são exigências incompatíveis. A main podia devolver a resposta anterior no payload e a disponibilidade posterior no mesmo cartão. A fotografia compartilhada elimina justamente essa possibilidade. `app/api/views.py:991,1007,1130-1156`.

A proposta garante uma fotografia compartilhada pelos leitores do GET. Uma fotografia transacional de todas as tabelas, inclusive atos carregados por prefetch, permanece [nao verificado].

## 4. Contrato x_5

| Item | Situação |
|---|---|
| 5 — Rótulo da espera na API | Cumprido para dados estáveis, com os sete estados e o mesmo predicado do detalhe. `app/api/views.py:1121`, `app/api/tests/test_rotulo_da_espera_no_app.py:100-115`. |
| 5 — Coerência durante mudanças concorrentes | Pendente pelos dois bloqueios acima. `app/api/views.py:1094,1121,1156`. |
| 4 — Manual versus tela | O manual já descreve a espera no detalhe. O diff x_3 não inclui alteração do manual. O descompasso específico do item 4 não está detalhado no contrato fornecido. `app/templates/core/manual.html:248-259` [nao verificado]. |
| 1 — Estado desconhecido | Continua retornando `Encerrado`. `app/chamados/services/verbos.py:166-167`. |
| 2 — Texto do SLA | Continua dizendo genericamente «sem resposta», embora a referência seja a última resposta do DP ou o nascimento do chamado. `app/chamados/management/commands/alertar_chamados_sla.py:38-47`, `app/chamados/services/sla.py:17-24`. |
| 3, 6 a 9 — Saídas simples | Destinadas dessa forma pelo contrato fornecido. Cumprimento individual [nao verificado]. `x_5_contrato.txt:1`. |

O alcance informado no contrato é de **380 colaboradores e 3.687 chamados**. O dado fornecido não contém as fotografias individuais necessárias para reconferir o caso de origem após a i6. Melhoria medida em produção [nao verificado]. `x_5_contrato.txt:1`.

A cópia do BACKLOG não contém a linha RF2 indicada no anexo. O contrato considerado nesta leitura foi o fornecido em x_5.

## 5. Decisão e REDs

**DECIDIDO PELA LEI — REDESENHAR | contestável.** A LEI-AKITA manda curar a origem, compartilhar a autoridade e evitar derivação paralela. A MENOS-E-MAIS reforça a eliminação da complexidade que vem sustentando o laço. `CLAUDE.md:12-16,22-25,174-179,211-219`.

O corte mais recente também reconhece o disparo pela repetição da classe, além da repetição do arquivo. `app/docs/CORTES.md:854-857`.

O próximo brief precisa substituir a estratégia de D1/D2/D5 da i6 e autorizar a alteração do carregador. A asserção de T1 que exige conservar a resposta antiga no payload também precisa acompanhar a fotografia compartilhada. `x_4_brief_i6.md:14-18`, `app/api/tests/test_rotulo_da_espera_no_app.py:235-254`.

### REDs que permanecem

Todos no arquivo existente `app/api/tests/test_rotulo_da_espera_no_app.py:235-263`, usando as portas reais.

| RED | Resultado exigido |
|---|---|
| Resposta concorrente | Executar o POST de resposta entre as duas antigas cargas. Para a única pergunta do cartão, exigir coerência entre resposta, espera e correção. A i6 falha pela mistura demonstrada em `app/api/views.py:1094,1121,1156`. |
| Pergunta nascida entre cargas | Executar a reabertura administrativa real. A cobrança e a inclusão da pergunta na lista precisam acompanhar a mesma fotografia. `app/chamados/services/acoes_disputa.py:271-284`. |
| Reabertura de competência | Executar a porta real após o primeiro julgamento C6. Exigir um único julgamento frio daquela pergunta na fotografia compartilhada, disponibilidade calculada antes da apresentação do rótulo e atualização coerente no GET seguinte. A i6 julga a pergunta eliminada novamente, em outra instância. `app/chamados/services/pergunta_no_app.py:65-67`, `app/api/views.py:1094,1121,1156`, `app/ponto/services/fechamento.py:1803-1819`. |

O terceiro RED deve preservar também o contraexemplo literal de x_2 como caracterização do comportamento anterior. Na fotografia compartilhada, a reabertura anterior à carga produz uma pergunta viva. A reabertura posterior à carga será refletida no GET seguinte. `app/chamados/juizes.py:1603-1607`.

Manter os casos R1–R9, T2 e as três asserções originais do OS6. Reaproveitar R10 para medir uma e cinco perguntas, incluindo o cenário de mortas datadas. `app/api/tests/test_rotulo_da_espera_no_app.py:100-233,256-263`, `app/folha/tests/test_os6_botao_do_dia_c6.py:300-326`.

### Fila com dono

| Achado | Destino e dono |
|---|---|
| Colisão de identificadores GLPI | ESMERIL, Code. Preexistente. `app/chamados/views.py:244-250`. |
| Custo adicional das mortas datadas | Code, na própria revisão da carga compartilhada. A duplicação está demonstrada, mas sua frequência e custo executado estão [nao verificado]. `app/api/views.py:1094,1121`, `app/chamados/juizes.py:1389-1505`. |
| Compatibilidade dos consumidores nativos | Code, verificação pendente. [nao verificado]. |
| Item 4 do contrato | Code, conferência da divergência original e eventual ajuste textual. `app/templates/core/manual.html:248-259`, `x_5_contrato.txt:1`. |
| Itens 1–3 e 6–9 | Code, saídas simples conforme o contrato. `x_5_contrato.txt:1`. |

**Saldo final da i6: dois bloqueios mantidos.** O novo desenho deve atacar a carga duplicada antes de qualquer construtor novo. `CLAUDE.md:211-219`.

Leitura somente. Nenhum arquivo foi criado, editado ou apagado. Houve sobreposição de seis linhas na leitura de `app/chamados/services/pergunta_no_app.py:110-115`. Suite, mutantes e hash da cópia não foram certificados independentemente [nao verificado].

## 20/12 09:55 · sessao c2bb912c49ae · - · - · origem=Ronald (tmux)

- **E3 ainda exige correção de desenho.** A fotografia identifica mudança de versão dentro da tentativa, mas um relance sem registro pode produzir o recibo enquanto outra tentativa registrada está aberta. A execução direta após falha de reserva permite esse contraexemplo. A ocorrência em produção é [nao verificado]. (`bin/registro_job.py:429-445,512-518`, `app/docs/MODO-CHAT-CODEX.md:24-30`)
- A fotografia distingue reescrita idêntica por arquivo novo e rename mediante inode. Escrita no mesmo inode depende da mudança de mtime ou ctime. A casa já emprega essa comparação, incluindo também `st_dev`. (`bin/codex_pergunta.sh:868-879`, `bin/colher_rc.py:54-63`)
- Compressão seleciona apenas `.log`, colheita publica PROXIMO e RELATO e ACORDA lê recibos. O rito dos avais move `r.rc` para `vN/`, preservando mtime. O caminho muda. O efeito real sobre ctime é [nao verificado]. (`bin/retencao_disco.py:385-407`, `bin/colher_rc.py:155-168`, `bin/acorda.py:82-114`, `bin/rc_sem_colher.py:115-125`)
- A medida atual exclui `logs/avais` e percorre `vN/r.rc` sob pastas de obras. A expressão de x1 deve usar `logs/<OBRA>/`, conforme x3:10. (`bin/registro_job.py:541-549`)
- O tratamento da etapa preparada antecipadamente permanece indefinido. A regra atual exige sobreposição temporal para `lanca.sh`, `r.md`, `.out` e `.log`. O desenho precisa explicitar o uso do insumo declarado e os casos ambíguos. (`bin/registro_job.py:536-552`)
- **`executa`** resolve a divergência de princípio mediante exceção explícita do desenho. Persiste a necessidade de distinguir executor ausente de comando que efetivamente devolveu 126 ou 127. O fluxo atual converte ambos em status do filho. (`bin/registro_job.py:417-427,487,512-518`)

Os REDs de E3 precisam cobrar reescrita byte a byte idêntica, tentativa aberta declarando o caminho e relance concorrente com registro frustrado. O R16 atual utiliza somente `LANCADO` e `job.out`. (`bin/tests/test_registro_job.sh:552-584`)

_5579 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
