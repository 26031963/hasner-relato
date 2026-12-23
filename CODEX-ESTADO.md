# CODEX-ESTADO

> Ultima resposta processada: **23/12/2026 13:38** · publicado em **23/12/2026 13:38** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 23/12 13:38 · sessao d234bb87fa9a · V3-BATERIA-DE-CASOS-PELA-REGRA · verificador · origem=Code

RESUMO: bloqueia 4 | fila 2 | proximo: corrigir os casos S2, col1023 e col879, repetir recorte e mutantes, colher suite inteira a parte | onde: app/ponto/tests/test_intervalo_pre_assinalado_contrato.py:738

## 1. Conferência dos sete casos pela regra

| Caso | Conta pela regra | Veredito |
|---|---|---|
| S1 | 240 + 180 = 420 minutos noturnos. 420 × 60 ÷ 52,5 = **480** legais. | Correto. `app/docs/LEIS.md:85`, `app/ponto/tests/test_v3_dobra_split_noturno_porta.py:223` |
| S2 | Pausa integral: 0 + 60 = **60**. Pausa de 20: 40 + 60 = **100**. | A aritmética fecha. A vigência e a classificação da fixture precisam de correção. `app/docs/LEIS.md:80`, `app/docs/PROMPTS.md:299` |
| S4 | 12x36: 22–05 = **420** legais. 6x1: 420 − 60 = 360; 360 × 60 ÷ 52,5 = **411,428571** legais. | Correto. `app/docs/LEIS.md:86`, `app/ponto/tests/test_inventario_escala.py:530` |
| Sábado | 08–12, sem pausa declarada = **240** minutos. | Correto. `app/docs/LEIS.md:71`, `app/docs/CORTES.md:811`, `app/ponto/tests/test_o62_pausa_sem_marco_no_dia.py:279` |
| col1023 | 10–18:20 = **500** minutos. As duas pontas distam 280 minutos dos marcos. Aplica-se L-084. | **BLOQUEIA 2.** `app/docs/PROMPTS.md:3996` |
| col211 | 19–07 = 720; pausa 21–22 = 60; líquido **660**. | Correto, com ressalva sobre a lei citada. `app/docs/CORTES.md:737`, `app/ponto/tests/test_bateria_lavratura.py:1619` |
| col879 | Jornada prevista de 480 minutos. Cauda de 08:00 do dia 17 até 05:27 do dia 18 = **1.287** minutos. | **BLOQUEIA 3 e 4.** `app/ponto/tests/test_o280_bateria_da_lei.py:6333`, `:6344` |

### BLOQUEIA 1 — S2 usa uma competência fora da vigência citada

O aval da folga trabalhada estabelece vigência a partir da competência 10. A fixture usa 01/09, pertencente à competência 09 pelo corte 21. `app/docs/PROMPTS.md:299`, `app/ponto/tests/test_v3_dobra_split_noturno_porta.py:253`, `app/ponto/tests/test_o280_bateria_da_lei.py:1155`, `app/ponto/janelas.py:22`.

**Contraexemplo:** uma implementação que aplique corretamente a regra a partir da competência 10 pode continuar falhando nesse teste. [nao verificado]

Além disso, a fixture injeta manualmente os períodos normal e FT no mesmo dia. Para aquele único vínculo, o motor consulta o mesmo dia da jornada para classificar ambos os períodos. O teste exercita a composição de rubricas depois da classificação. A origem dessa combinação pelas batidas apresentadas permanece [nao verificado]. `app/ponto/tests/test_v3_dobra_split_noturno_porta.py:257`, `app/ponto/motor_calculo_v2.py:2864`.

### BLOQUEIA 2 — col1023 afirma o número contrário ao corte nominal

O teste utiliza o aval das 10:13 de 18/12, que manda descontar somente o trecho alcançado da pausa. Às 11:42 houve resposta específica determinando que, em dia L-084, a pausa pré-assinalada não seja descontada pelo cadastro. O texto nomeia expressamente col1023 em 06/11. `app/docs/PROMPTS.md:3990`, `:3996`.

**Contraexemplo:** entrada 10:00 contra 14:40 e saída 18:20 contra 23:00. Ambas as distâncias são 280 minutos, superiores ao limite de 180 da L-084. Pela exceção nominal, são 500 minutos trabalhados. `app/docs/LEIS.md:118`, `app/ponto/tests/test_intervalo_pre_assinalado_contrato.py:745`.

Os avais gerais posteriores reafirmam o desconto parcial e intra zero. Uma revogação expressa da exceção nominal [nao verificado]. `app/docs/PROMPTS.md:4175`, `:4201`.

O MB demonstra sensibilidade ao desconto duplicado, com 460 contra 480. Esse resultado ainda carece do gabarito correto pela L-110. `x_6_provas.txt:6`, `app/docs/LEIS.md:138`.

### BLOQUEIA 3 — col879 tem geometria e decisão incompatíveis com o gabarito

O corte determina HE zero e 747 minutos pendentes. A fixture descreve uma cauda de 1.287 minutos e fornece 747 como argumento da autorização. A porta guarda esse argumento como fotografia da decisão. `app/docs/CORTES.md:869`, `app/ponto/tests/test_o280_bateria_da_lei.py:6344`, `:6361`, `app/ponto/portas/he.py:183`.

**Contraexemplo:** os próprios 120 + 1.167 minutos do gêmeo totalizam 1.287, diferença de 540 minutos perante o corte. `app/ponto/tests/test_o280_bateria_da_lei.py:6391`.

Há ainda uma recusa administrativa vigente no dia 16. Mesmo corrigindo a herança da jornada, o retrato consulta essa recusa pela data e publica `nao`. A revogação automática existente alcança recusas do sistema. O fundamento para transformar essa recusa administrativa em `sem_decisao` permanece [nao verificado]. `app/ponto/tests/test_o280_bateria_da_lei.py:6359`, `app/ponto/services/he_pendente_lavrado.py:103`, `app/ponto/portas/he.py:520`.

### BLOQUEIA 4 — col879, a montagem e o controle

A ata é produzida manualmente com as primeiras quatro batidas. Ficam ausentes os minutos realizados e o registro das sobras. O escritor de produção grava esses campos, inclusive quando vazios. O leitor aceita a ata incompleta e assume realizado zero na ausência do campo. `app/ponto/tests/test_o280_bateria_da_lei.py:6351`, `app/ponto/services/cartorio.py:778`, `app/escala/services/leitor_celula.py:553`.

A produção gerar essa ata para as seis batidas apresentadas está [nao verificado].

**Contraexemplo:** um calculador que continuasse pagando 1.287 minutos mesmo sem a autorização do dia 17 poderia deixar o controle verde. O controle descarta justamente as quatro rubricas de HE e cobra apenas `(5, 'nao')`, decorrente da ponta de entrada. `app/ponto/tests/test_o280_bateria_da_lei.py:6393`, `app/ponto/janela_he.py:282`.

### FILA 1 — col211, referência incompleta

O número 660 encontra fundamento adicional no corte que dá preferência à batida mais próxima do marco. A saída de 21:00 coincide com o marco e a de 21:02 está dentro do mesmo grupo de 15 minutos. `app/docs/CORTES.md:737`, `app/escala/orfa_classe.py:16`.

A LEI-PAR-ANINHADO trata de uma **pausa inteira** contida em outra. O teste apresenta somente uma saída interior repetida. `app/docs/PROMPTS.md:2003`, `app/ponto/tests/test_bateria_lavratura.py:1614`.

**Contraexemplo para ampliar a cobertura:** acrescentar S21:15/E21:35 dentro da pausa externa 21–22. Isso exercitaria o par interno completo.

### FILA 2 — sábado, contrato histórico concorrente

O teste antigo já exige 60 minutos do leitor datado diante de um override vazio. Quando o leitor passar a responder zero pela regra, esse teste antigo também precisará ser revisto na obra de correção. `app/ponto/tests/test_o62_pausa_sem_marco_no_dia.py:189`, `:203`, `:306`.

## 2. Expected failures e gêmeos

O recorte fornecido terminou com 326 testes, 15 skips e 18 expected failures. Os cinco pinos novos possuem gêmeos que chamam os mesmos auxiliares. `x_6_provas.txt:2`. [nao verificado]

| Pino | Falha esperada pela leitura | Gêmeo de hoje |
|---|---|---|
| S1 | Primeira asserção, 420 contra 240. | 240 e 274,285714. `app/ponto/tests/test_v3_dobra_split_noturno_porta.py:238` |
| S2 | Asserção da tupla 60/100 contra 0/0. | 0 e 0. `app/ponto/tests/test_v3_dobra_split_noturno_porta.py:281` |
| S4 | Segunda asserção, 420 contra 480. | 411,428571 e 480. `app/ponto/tests/test_inventario_escala.py:535` |
| Sábado | Segunda posição da tupla, zero contra 60. | `(0, 60, 0, 240)`. `app/ponto/tests/test_o62_pausa_sem_marco_no_dia.py:302` |
| col879 | Asserção final da tupla divergente. | `(120, 1167, 0, 0, 5, 'nao')`. `app/ponto/tests/test_o280_bateria_da_lei.py:6388` |

Nenhuma exceção de montagem compartilhada foi identificada nesses cinco auxiliares após a v2. Os gêmeos também executam as importações, consultas e asserções intermediárias. Os tracebacks individuais dos expected failures permanecem [nao verificado].

Os relógios estão congelados. O S4 associa resultados por data e usa `assertAlmostEqual`. O S2 usa `id()` somente para associar os objetos da própria execução. As tuplas de minutos dos demais gêmeos utilizam valores inteiros esperados. `app/ponto/tests/test_inventario_escala.py:494`, `:524`, `app/ponto/tests/test_v3_dobra_split_noturno_porta.py:182`, `:269`, `app/ponto/tests/test_o62_pausa_sem_marco_no_dia.py:260`, `app/ponto/tests/test_o280_bateria_da_lei.py:6307`.

Uma correção que satisfaça integralmente a asserção normativa torna o gêmeo incompatível e produz `unexpectedSuccess`. No S2 e col879, os bloqueios acima podem impedir que uma implementação correta da regra satisfaça a fixture problemática. `app/ponto/tests/test_o280_bateria_da_lei.py:50`.

## 3. col211 e MA

A batida interior efetivamente influencia o caminho exercitado. MA altera a deduplicação para conservar a segunda saída, às 21:02, e o teste cai por **662 != 660**. `app/escala/utils.py:1483`, `x_6_provas.txt:3`, `:6`.

A retirada do expectedFailure do col211 é justificada para esse caso específico. A cobertura do aninhamento integral permanece conforme a FILA 1. `app/ponto/tests/test_bateria_lavratura.py:1619`.

## 4. Integridade do diff e dados pessoais

- O diff fornecido é aditivo nos seis arquivos autorizados. Não há alteração de teste antigo identificada nele. Comparação independente contra a base [nao verificado]. [nao verificado]
- Os novos nomes são nomes de fixture. Existem CPF literais na cópia, com padrão numérico aparentemente construído. A origem fictícia dos números e sua eventual correspondência com pessoas reais permanecem [nao verificado]. `app/ponto/tests/test_v3_dobra_split_noturno_porta.py:195`, `app/ponto/tests/test_inventario_escala.py:503`, `app/ponto/tests/test_o280_bateria_da_lei.py:6338`.
- Nenhum relógio solto identificado nos casos novos, incluindo o congelamento local do col211. `app/ponto/tests/test_bateria_lavratura.py:1604`.

## 5. S3

A exclusão está expressa no contrato v1, decisão D-8. A falta de resposta normativa também está registrada em `app/docs/PROMPTS.md:4215`, que retira o número proposto para o dia misto e encaminha a pergunta da L-093 ao BACKLOG.

A exclusão está correta.

**Conclusão:** o recorte e os dois mutantes têm as provas fornecidas em `x_6_provas.txt:2`. Os quatro bloqueios são de conteúdo e montagem dos testes. A suíte inteira fica em `proximo:`, pendente de resultado [nao verificado]. [nao verificado]

## 23/12 13:34 · sessao 2afa463642ee · ORDEM-CADASTRO-CELULA · construtor · origem=Code

RESUMO: achado | proximo: Code rodar a suite e conferir o G-4 | onde: app/chamados/services/fio.py:607

### G-1 e G-2 — Executados

`empresas_exportadas_no_escopo` restaurada byte a byte ao texto de `b83ca6726`. O restante de `fechamento.py` foi conferido byte a byte contra a BASE.

Diff final da volta de quatro linhas adicionadas e quatro retiradas, exclusivamente em `app/ponto/services/fechamento.py:1880`.

### G-3 — Respostas da guarda

| Cenário | Fonte K10 | `exportada` | Guarda de exportação |
|---|---|---|---|
| Marca ativa, sem TXT | `paga_fora_do_sistema` | False | Não inclui |
| TXT vigente e marca ativa | `exportacao` | True | Inclui |
| TXT vigente e holerite publicado | `exportacao` | True | Inclui | [nao verificado]

O TXT tem precedência sobre a marca no K10. A guarda responde como na main nesses três cenários, considerando os mesmos dados. Referências `app/folha/services/competencia_paga.py:57`, `app/ponto/services/fechamento.py:1902` e `app/ponto/services/fechamento.py:1926`.

### G-4 — Diff contra `b83ca6726`

Inventário de produção obtido por `git diff --name-only b83ca6726 -- app ':!*/tests/*' ':!app/docs'`.

| Arquivo e função | Resposta sem marca |
|---|---|
| `app/chamados/services/fio.py:607` — `montar_chamados_fio` | **Diferente.** Com cabeçalho fechado e sem alvo da porta, o formulário passa a aparecer e usa o contador do cabeçalho. |
| `app/ponto/management/commands/materializar_turnos.py:37` — `handle` | Igual. Preserva os vetos por TXT vigente e holerite publicado. |
| `app/folha/models.py:233` — `anotar_vigencia` | Igual na chamada padrão. A opção `acervo_completo` acrescenta eleição pela leitura já realizada. |
| `app/ponto/services/fechamento.py:1880` — `empresas_exportadas_no_escopo` | Corpo idêntico. Mesma resposta com dados estáveis. |
| `app/ponto/services/fechamento.py:1905` — `marcos_da_competencia` | Marco visual diferente por decisão da K1. |
| `app/chamados/services/cobranca_folha.py:39` — `muda_a_folha` | Mesmo predicado com dados estáveis, acrescentando motivo e destino. |
| `app/chamados/views_cobrar.py:24` — `cobrar_chamado` | Diferente. Passa a recusar cobrança individual com TXT vigente. |
| `app/chamados/views_cobrar.py:69` — `cobrar_massa` | Acrescenta informações de exclusão à resposta. |
| `app/templates/chamados/painel_gestao.html:69` | Acrescenta a lista de excluídos na confirmação da cobrança. |
| `app/core/juizes.py:367` | Novo registro do K10. |
| `app/core/portas.py:78` | Novo registro da entidade e da porta de escrita. |
| `app/folha/admin.py:24` | Novos métodos administrativos do cadastro da marca. |
| `app/folha/services/competencia_paga.py:23` | K10 e suas funções auxiliares são novos. |
| `app/folha/migrations/0014_competenciapagaforadosistema.py:10` | Nova operação de esquema. |

**Outro achado independente da marca:** `app/core/censo_escritas.py` também mudou.

- `__init__`, `_colher_ligacoes` e `visit_ClassDef` passam a registrar modelos do admin e origem dos parâmetros (`:293`, `:410`, `:507`).
- `_modelos_do_admin`, `visit_Call` e `_escrita_do_admin` passam a reconhecer escritas administrativas (`:517`, `:559`, `:609`).
- `_candidatos_por_vinculo`, `_valor_dos_vinculos` e `_projecao` passam a compartilhar a resolução de vínculos, inclusive parâmetros (`:637`, `:667`, `:690`).

O resultado do censo pode mudar independentemente da existência de marca. Inventário executado [nao verificado].

Há ainda uma diferença possível sob concorrência na guarda. O K10 julga a fotografia de TXT já lida, enquanto a leitura direta do K6 consulta novamente o acervo na anotação de vigência. A igualdade em todas as intercalações concorrentes permanece [nao verificado]. Referências `app/folha/models.py:242`, `app/folha/export.py:702` e `app/folha/tests/test_competencia_ja_paga.py:103`.

### RED e mutante

Nenhum teste foi alterado. O mutante consiste em recolocar o import de `competencia_entregue` na função restaurada e retornar diretamente pelo K6. [nao verificado]

Os selos existentes fornecem a resposta por `marcos_da_competencia`, conforme `app/chamados/tests/test_e4_backfill_porta_c3.py:774` e `app/chamados/tests/test_e4_backfill_guarda_competencia.py:37`.

Suíte, motivo individual dos 22 vermelhos e morte do mutante [nao verificado]. A certificação fica com o Code e o verificador. [nao verificado]

## 23/12 13:27 · sessao 9e7e5d63b46b · V3-BATERIA-DE-CASOS-PELA-REGRA · construtor · origem=Code

RESUMO: achado | proximo: Code rodar o recorte e os mutantes | onde: app/ponto/tests/test_o280_bateria_da_lei.py:6355

### E-2 — Causa

A fixture cadastrava o colaborador ativo, mas faltava a célula lavrada do dia 16. O espelho recebia uma grade vazia e `apurar` omitía o colaborador do retrato. A montagem foi corrigida com DNA e ata das quatro batidas do turno previsto.

Referências: `app/ponto/services/he_pendente_lavrado.py:101`, `:156`, `:178`, `app/escala/services/leitor_celula.py:529`, `app/ponto/tests/test_o280_bateria_da_lei.py:6351`.

### Resultados previstos

| Caso | Resultado esperado | Onde |
|---|---|---|
| Col211 | Verde, 660 min. Gêmeo removido conforme medição x_1. | `app/ponto/tests/test_bateria_lavratura.py:1624` |
| Col879, lei | RED por asserção contra `(0, 0, 0, 0, 747, 'sem_decisao')` | `app/ponto/tests/test_o280_bateria_da_lei.py:6388` |
| Col879, gêmeo | `(120, 1167, 0, 0, 5, 'nao')` [nao verificado] | `app/ponto/tests/test_o280_bateria_da_lei.py:6391` |
| Col879, controle sem autorização do dia 17 | `(5, 'nao')` [nao verificado] | `app/ponto/tests/test_o280_bateria_da_lei.py:6394` |

O controle cobra a entrada às 19:55, cinco minutos antes do marco das 20:00. A retirada da marcação dessa ponta em `app/ponto/janela_he.py:282` deve derrubá-lo por asserção.

A previsão do gêmeo considera a herança da jornada pelo vão de três horas, a autorização do dia 17 e a divisão do excedente pelo calculador. Base de 480 min, cauda de 1287 min, HE50 de 120 e HE100 de 1167 [nao verificado]. Referências: `app/ponto/motor_calculo_v2.py:1952`, `:2802`, `:2826`, `app/ponto/calculador/regras.py:900`, `:932`, `:947`.

### MA — Pausa externa substituída pela batida interior

A deduplicação passa a conservar a última batida repetida. Resultado previsto de 662 min contra 660 [nao verificado].

Teste que deve matar o mutante: `app/ponto/tests/test_bateria_lavratura.py:1624`.

```diff
diff --git a/app/escala/utils.py b/app/escala/utils.py
--- a/app/escala/utils.py
+++ b/app/escala/utils.py
@@ -1483,6 +1483,7 @@
         for _loc in seq:
             _ts, _tp = _loc[0], _loc[1]
             if _out and _out[-1][1] == _tp and (_ts - _out[-1][0]) < _DUP:
+                _out[-1] = _loc
                 continue
             _out.append(_loc)
         return _out
```

### MB — Desconto duplicado da pausa pré-assinalada

A rubrica desconta novamente os 20 minutos já retirados dos segmentos. Resultado previsto de 460 min contra 480 [nao verificado]. Referência `app/ponto/calculador/alimentacao.py:154`.

Teste que deve matar o mutante: `app/ponto/tests/test_intervalo_pre_assinalado_contrato.py:752`.

```diff
diff --git a/app/ponto/calculador/regras.py b/app/ponto/calculador/regras.py
--- a/app/ponto/calculador/regras.py
+++ b/app/ponto/calculador/regras.py
@@ -860,7 +860,9 @@
             return Rubricas({}, _nd, det)
         det['intermitente_segue_como_trabalho'] = True
 
-    val['horas_trabalhadas'] = trab / 60
+    val['horas_trabalhadas'] = (
+        trab - float(pausa_min or 0) if intra_indenizada_do_motor_min is not None else trab
+    ) / 60
 
     # O PISO QUANDO O JUIZ NAO SABE O PREVISTO (S5b item 2, 28/09). O motor faz exatamente isto em
     # `MotorBase._intra_minima`: quando o previsto e 0 -- e o juiz devolve 0 tambem para "sem escala
```

**Validação local:** sintaxe AST, `git diff --check` e `git apply --check` dos dois mutantes passaram. Apenas os dois arquivos de teste autorizados foram alterados. Suite, RED e morte dos mutantes [nao verificado], pendentes do Code e do opus verificador. [nao verificado]

## 23/12 13:02 · sessao 7f21629c79de · V3-BATERIA-DE-CASOS-PELA-REGRA · construtor · origem=Code

RESUMO: achado | proximo: Code rodar os casos, conferir gêmeos e mutantes, seguir ao opus verificador | onde: app/ponto/tests/test_v3_dobra_split_noturno_porta.py:233

| Caso | Teste | Resposta da regra (min) | Lei | Espera hoje | Gêmeo previsto | [nao verificado]
|---|---|---|---|---|---|
| S1 | `test_v3_dobra_split_noturno_porta.py:233` | 420 relógio, 480 legais | L-035 | Vermelho | 240 relógio, 274,285714 legais (`:241`) |
| S2 | `test_v3_dobra_split_noturno_porta.py:276` | 60 e 100 de intra | L-031, PROMPTS.md:299 | Vermelho | 0 e 0 (`:283`) |
| S4 | `test_inventario_escala.py:530` | 360 relógio, 411,428571 legais no 6x1, 420 legais no plantão anterior | L-036 | Vermelho | 411,428571 e 480 (`:539`) |
| col1023 | `test_intervalo_pre_assinalado_contrato.py:738` | 480 trabalhados, intra zero | L-031/032/097 | Verde | — | [nao verificado]
| col211 | `test_bateria_lavratura.py:1621` | 660 realizados | PROMPTS.md:2003 | Vermelho | 662 (`:1628`) |
| Item 3 | `test_o62_pausa_sem_marco_no_dia.py:306` | Pausa 0, realizado 240 | L-020/032 | Vermelho | Histórico 60, DNA 0, realizado 240 (`:302`) |
| col879 | `test_o280_bateria_da_lei.py:6370` | HE zero, 747 pendentes no dia 16 | L-085/097, CORTES.md:869 | Vermelho | HE zero, 5 recusados (`:6377`) |

Todos os testes da tabela estão em `app/ponto/tests/`. As previsões de execução e os gêmeos permanecem [nao verificado]. [nao verificado]

### Mutantes para o RED-CERTO

| Caso | Mutante a matar |
|---|---|
| S1 | Perder a prorrogação quando a pausa divide o par (`calculador/regras.py:82-89`). |
| S2 | Descartar a intra da FT na composição diária (`calculador/regras.py:885-896`). |
| S4 | Aplicar o fator mensal a todos os vínculos (`calculador/alimentacao.py:479-495,650-653`). |
| col1023 | Descontar a pausa inteira ou repetir o desconto dos 20 minutos (`motor_calculo_v2.py:2217-2220`). |
| col211 | Exigir adjacência das pontas da pausa externa (`escala/utils.py:467-487`). |
| Item 3 | Usar a pausa escalar em lugar da pausa do sábado (`juiz_batida.py:164-189`). |
| col879 | Usar a autorização do dia seguinte e deixar de devolver os 747 minutos à pendência da jornada (`CORTES.md:869`). |

### Ressalvas

- **S4:** na fixture, a referência mensal é o último vínculo. A asserção inclui o plantão anterior para capturar o fator indevido (`app/ponto/services/fechamento.py:1104-1107`).
- **col1023:** a janela de HE foi desligada na fixture para isolar o desconto de 20 minutos. A pendência financeira real permanece [nao verificado].
- **col879:** o total trabalhado ficou de fora, conforme D-7. A geometria integral e a célula de D+1 permanecem [nao verificado].
- **S3:** excluído por falta de resposta de lei (`app/docs/PROMPTS.md:4215`).

**Entrega:** sete casos normativos e seis gêmeos. Inspeção AST e `git diff --check` concluídas, com alterações exclusivamente aditivas nos seis arquivos autorizados. Suíte, REDs e morte dos mutantes [nao verificado]. [nao verificado]

## 23/12 12:58 · sessao 0513ed644b20 · ORDEM-CADASTRO-CELULA · construtor · origem=Code

RESUMO: verde | proximo: Code executar recorte e mutantes | onde: app/folha/services/competencia_paga.py:30

### Retiradas

- T-1/T-2 — Retirada de `tripla_da_competencia`, de seu import local e da prosa obsoleta. `_tripla` preservada. `app/folha/services/competencia_paga.py:30,66`
- T-3 — Retirada exclusiva de `test_RED_tripla_respeita_janela_da_empresa`. `app/folha/tests/test_competencia_ja_paga.py:342`
- T-4 — Retirada da projeção no dublê e da menção ao K10 no comentário. `app/folha/tests/test_consumidores_competencia_paga.py:76,281`
- T-5 — Apenas os três arquivos modificados. Busca na cópia encontrou zero referências restantes à função retirada.

Leitores preservados em `app/chamados/services/cobranca_folha.py:78` e `app/ponto/services/fechamento.py:1920`.

### M3

Reintroduz a leitura do K10 na ponta pequena. `test_RED_c_ponta_pequena_leitura_igual_antes_durante_e_depois` deve falhar ao receber `'competencia entregue'` em vez de `None`. `app/folha/tests/test_consumidores_competencia_paga.py:217` [não verificado em execução]

```diff
diff --git a/app/ponto/services/ponta_pequena.py b/app/ponto/services/ponta_pequena.py
--- a/app/ponto/services/ponta_pequena.py
+++ b/app/ponto/services/ponta_pequena.py
@@ -43,3 +43,4 @@
     `competencia_do_dia_entregue` para quem pergunta varios dias da mesma competencia."""
-    from chamados.services.vigia_fio import competencia_do_dia_entregue
+    from folha.services.competencia_paga import competencia_ja_paga
+    from ponto.janelas import janela_atual
     from escala.models import CelulaDia
@@ -57,3 +58,9 @@
         return MOTIVO_SEM_CELULA
-    if competencia_do_dia_entregue(data, colaborador.empresa, memo):
+    _, fim = janela_atual(data, colaborador.empresa)
+    tripla = (colaborador.empresa_id, fim.month, fim.year)
+    if memo is None:
+        memo = {}
+    if tripla not in memo:
+        memo[tripla] = competencia_ja_paga(*tripla)
+    if memo[tripla]:
         return MOTIVO_ENTREGUE
```

### M4

Reintroduz a leitura do K10 na porta de HE. `test_RED_c_porta_he_dry_run_com_marca` deve falhar ao receber `recusada=False` na competência A. `app/folha/tests/test_consumidores_competencia_paga.py:229` [não verificado em execução]

```diff
diff --git a/app/ponto/portas/he.py b/app/ponto/portas/he.py
--- a/app/ponto/portas/he.py
+++ b/app/ponto/portas/he.py
@@ -385,3 +385,4 @@
 
-    from chamados.services.vigia_fio import competencia_do_dia_entregue
+    from folha.services.competencia_paga import competencia_ja_paga
+    from ponto.janelas import janela_atual
     if not dry_run:
@@ -396,3 +397,4 @@
             cursor.execute(f'LOCK TABLE {tabela} IN SHARE MODE')
-    if competencia_do_dia_entregue(data, colaborador.empresa):
+    _, fim = janela_atual(data, colaborador.empresa)
+    if competencia_ja_paga(colaborador.empresa_id, fim.month, fim.year):
         return {'recusada': False, 'ja_decidido': None, 'minutos': _min, 'entregue': True}
```

### Conferência

- `git diff --check` passou, assim como a análise sintática dos três arquivos. [nao verificado]
- Ambos os mutantes passaram em `git apply --check` e ficaram somente neste relatório.
- Suite e morte dos mutantes por FAIL pendentes de certificação pelo Code. [não verificado] [nao verificado]

## 23/12 12:55 · sessao 8722612aa078 · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: achado | proximo: medir as portas reais dos 55 dias na sombra | onde: app/ponto/supra_juiz.py:290

Há duas lacunas na explicação de x_1.

- O `sem_ancora` que o juiz utiliza inclui `folga_nao_definida`. A ata guarda somente o indicador da grade. Portanto, a sonda anterior pode encontrar `sem_ancora=False` na ata e o juiz ter recebido `sem_ancora=True`. `app/ponto/supra_juiz.py:290`, `app/ponto/services/cartorio.py:784`.
- O cartório pode avançar `julgada_em` conservando `veredito_em`. Conferir o encerramento no maior dos dois instantes deixa escapar uma possível lavra prematura original. `app/ponto/portas/celula.py:1761-1781`, `app/ponto/portas/celula.py:1877-1889`.

Qual dessas portas atingiu cada um dos 55 dias permanece **[nao verificado]**.

## 1. Portas do silêncio

A cura BUG-CONCORDE-SEM-ENTRADA existe e continua alcançável. Seu portão literal é este.

> `elif ((batidas_no_dia or protesto_da_ponta) and not real and dia_encerrado and dia_de_cobranca and prev`
>
> `      and not coberto_o_dia_inteiro and (protesto_da_ponta or (_n_missing and _cels_j and not sem_ancora))):`

`app/ponto/supra_juiz.py:519-520`

Ao passar pelos portões e pelas precedências de cobertura e vínculo, ela acrescenta `FURO_PARCIAL`, que deriva `furo`. A lista vazia deriva `concorde`. `app/ponto/supra_juiz.py:521-531`, `app/escala/models.py:1769-1790`.

| Porta | Trecho literal e efeito | Escritor, campo e prova |
|---|---|---|
| `sem_ancora` | `sem_ancora = bool(dia.get('sem_ancora')) or bool(folga_nao_definida)` — `app/ponto/supra_juiz.py:290` | A grade escreve `sem_ancora`. O carregador `cadastro_do_dia` acrescenta o defeito do vínculo. Conferir ambos os valores recebidos pelo classificador. `app/escala/utils.py:1930-1931`, `app/ponto/supra_juiz.py:248-252`. |
| `dia_encerrado` | `dia_encerrado = bool(turno_encerrado)` — `app/ponto/supra_juiz.py:334` | O cartório pergunta a `dias_encerrados`. O resultado depende do turno vivo e do fim previsto. A impressão recebe `enc` ou `teto` quando aplicável. Conferir os dois instantes de lavra separadamente. `app/ponto/services/cartorio.py:1345-1356`, `:1656-1660`, `app/ponto/turnos.py:2066-2096`. |
| `dia_de_cobranca` | `dia_de_cobranca = tipo_dia == 'trabalho' or (tipo_dia == 'ausencia' and cobertura_parcial)` — `app/ponto/supra_juiz.py:360` | A grade escreve `tipo_dia` e `cobertura_parcial`. O cartório guarda esses insumos na ata. Conferir grade atual, ata e decisão de ausência. `app/escala/utils.py:1340-1385`, `app/ponto/services/cartorio.py:780-815`. |
| `coberto_o_dia_inteiro` | `coberto_o_dia_inteiro = coberto_aprovado and not cobertura_parcial` — `app/ponto/supra_juiz.py:324` | A ausência tem status, autor e instante de aprovação. O cartório grava `CelulaDia.ausencia` e os indicadores na ata. Conferir a cobertura para cobrança e sua parcialidade. `app/ponto/services/ausencia.py:1309-1331`, `app/ponto/models.py:814-829`, `app/ponto/portas/celula.py:1883`. |
| `cobrancas_vivas` | `and not cobrancas_vivas and not coberto_o_dia_inteiro` — `app/ponto/supra_juiz.py:396` | Este portão pertence ao furo **sem batida**. O cartório conta chamados com pergunta viva, por `fio_vivo`. O estado do chamado é gravado em `status_local`, e a resolução da pergunta em `via_resolucao`. `app/ponto/services/cartorio.py:1642-1648`, `app/chamados/models.py:261`, `:3171`, `app/chamados/juizes.py:1707-1720`. |
| `pre_adocao` | `pre_adocao = bool(data and em_operacao_desde and data < em_operacao_desde)` — `app/ponto/supra_juiz.py:344` | Derivado do dia da primeira batida apurável pelo cartório. Quando a falta de batida é exigível, produz `FURO_PRE_ADOCAO`. Conferir `em_operacao_desde` recebido pelo juiz. `app/ponto/services/cartorio.py:1438-1446`, `app/ponto/supra_juiz.py:415-418`. |
| Veredito administrativo | `if cel.veredito_via == VIA_HUMANA: return cel.veredito, cel.veredito_via` — `app/ponto/portas/celula.py:1643-1644` | A porta humana grava `veredito_via`, `veredito_em` e trilha `veredito_celula`. Conferir `LogAuditoria.usuario_id`, `ator`, `criado_em` e `valor_depois`. `app/ponto/services/veredito_celula.py:246`, `app/ponto/portas/celula.py:1777-1789`. |
| Célula editada | `cel.save(update_fields=['trabalha', 'dna', 'escala_geradora', 'origem', 'editada_em', 'editada_por'])` — `app/ponto/portas/celula.py:801` | A edição altera os insumos do dia e deixa trilha `editar_dia`. Conferir os campos, a ata e os códigos do novo julgamento. `app/ponto/portas/celula.py:792-815`. |
| Dia decidido no Calendário | `ESTA FUNCAO NAO DECIDE NADA -- ela TRADUZ.` — `app/ponto/services/dia_decidido.py:365` | O Calendário lê a decisão administrativa da célula e o cartão da ausência. A autoria da ausência vem de `aprovado_por` ou `registrado_por`, com `aprovada_em` ou `criado_em`. `app/colaboradores/services/calendario.py:621-627`, `:765-768`, `app/ponto/services/dia_decidido.py:559-622`. |

### Outras portas encontradas

**Folga 6x1 indefinida.** O defeito oculto na sonda merece destaque.

> `return not FolgaDia.objects.filter(escala_colaborador=self, data__year=data.year, data__month=data.month).exists()`

`app/escala/models.py:1388-1397`

A existência da folga cadastrada no mês pode determinar a entrada no ramo de `FURO_PARCIAL`.

**Batida existente no pareador, mas ausente do insumo da classificação.**

> `n_bat = (sum(1 for x in (dia.get('celulas') or [])`
>
> `             if isinstance(x, dict) and not x.get('missing') and not x.get('dispensada'))`
>
> `         + len(dia.get('orfas') or []))`

`app/ponto/services/cartorio.py:1699-1702`

O número recebido pelo supra-juiz vem da grade. A sonda deve conferir `batidas_no_dia` mesmo quando x_1 apresenta uma batida no turno.

**Outras condições verificáveis:**

- Isenção. `if isento_ponto: return out`. Campo de cadastro `Colaborador.isento_ponto`. `app/ponto/supra_juiz.py:273-274`, `app/colaboradores/models.py:294`.
- Justificativa aprovada. `if dia.get('justificado'):` remove os `FURO_*` do ramo sem batida. A grade também limpa marcos dispensados. `app/ponto/supra_juiz.py:453-454`, `app/escala/utils.py:1386-1391`.
- Falta de batida inexigível. `elif falta_batida_exigivel:` condiciona os códigos de furo total. A dispensa vem da classificação do vínculo na borda. `app/ponto/supra_juiz.py:443-452`, `app/escala/services/leitor_celula.py:27-28`.
- Dia sem marcos faltantes. O ramo com realizado exige `_n_missing and _cels_j`. Isso importa também para os integrantes de x_1 com minutos realizados e zero marcos faltantes. `app/ponto/supra_juiz.py:498-508`, `x_1_dias.jsonl:17`, `:25`.
- Pulo por impressão igual. `if (_em_dia and not forcar ...): ... continue`. O cartório conserva o julgamento gravado. `app/ponto/services/cartorio.py:1667-1685`.
- Conservação da foto de sobras antigas, sem fato novo, pela L-124. `app/ponto/services/cartorio.py:1686-1694`.
- Guardas de competência fechada sem vínculo e de competência entregue com batida sem par. `app/ponto/services/cartorio.py:1305-1325`, `:1677-1681`.

**Duas distinções importantes para o caso dos 55 dias.**

`cobrancas_vivas`, `pre_adocao` e `falta_batida_exigivel` estão fora do portão específico da batida sem par com previsto. O dia pode chegar a esses portões caso o insumo real `batidas_no_dia` seja zero. `app/ponto/supra_juiz.py:394-454`, `:519-531`.

Além disso, a proteção HX-ADMIN-DECIDE-O-DIA existe, mas os valores administrativos permitidos hoje são:

> `VEREDITOS_ADMIN = ('trabalhou', 'faltou', 'justificado')`

`app/escala/models.py:1919`

Um `concorde` gravado com `veredito_via='admin'` exigiria explicação histórica própria [nao verificado].

## 2. O que acontece quando `julgada_em` anda?

**O cartório pode reclassificar o dia e conservar o veredito.** Há três casos demonstráveis.

| Caso | Trecho literal |
|---|---|
| Julgamento pulado | `_em_dia and not forcar` seguido de `continue`. `app/ponto/services/cartorio.py:1683-1685`. |
| Julgamento repetido com mesmo veredito, protestos e ata | `return []  # a mesma lavra de novo: nenhum save, nenhum evento`. `app/ponto/portas/celula.py:1761-1764`. |
| Decisão humana protegida | `return _ata + _st`. A ata e o status podem mudar enquanto permanece o veredito humano. `app/ponto/portas/celula.py:1745-1754`. |

Depois da lavra, o cartório chama `carimbar`. Esta é a porta que pode avançar a data com a mesma palavra.

> `cel.julgada_em = agora`
>
> `cel.impressao = impressao`
>
> `cel.insumos_em = agora`

`app/ponto/portas/celula.py:1881-1885`

Há ainda uma limitação relevante na impressão. Ela registra batidas, cobertura, chamados, DNA, teto, versão e outros insumos, mas `folga_nao_definida` não figura na assinatura nem nas partes do hash. `app/ponto/services/cartorio.py:504-595`. Se isso produziu um pulo indevido nos 55 dias [nao verificado].

Exemplo do dado raspado, col204 em 18/11, com `veredito_em=18/11 15:40` e `julgada_em=21/12 06:27`. O encerramento no segundo instante não demonstra encerramento no primeiro. `x_1_dias.jsonl:1`, `app/ponto/turnos.py:2066-2096`.

## 3. Há chamado para esses dias?

Existência, quantidade, status e autoria dos chamados nos 55 dias **[nao verificado]**.

Os leitores que respondem são:

- `dias_do_fato(chamados)` para associar todos os chamados ao dia correto. `app/chamados/juizes.py:177-183`.
- `chamados_que_falam_de_batida(colab)` para o universo específico do cartório, por `dia_do_fato(ch, fortes=True)`. `app/ponto/services/cartorio.py:133-159`.
- `fio_vivo(perguntas)` para distinguir chamado existente de cobrança efetivamente viva. `app/chamados/juizes.py:1707-1720`.

O `concorde` sem protestos tem consequências concretas.

**Impede a emissão de furo parcial**, porque o emissor exige:

> `_cobraria_parcial = ('FURO_PARCIAL' in cods and not esta_desligado(c) and not _fora_do_piso)`

`app/ponto/services/cartorio.py:2158`

**Impede a pergunta da fábrica:**

> `if cel.veredito and cel.veredito not in CelulaDia.VEREDITOS_ACUSAM:`
>
> `    return []   # nasceria muda`

`app/chamados/services/fabrica_da_celula.py:120-121`

**Pode absolver chamado existente**, conforme os predicados de lastro, marcos pendentes e conversa. O reconciliador dos chamados de turno lê `_absolvido_pela_celula`; a guarda `perguntas_que_seguram_csf` preserva determinadas conversas. `app/chamados/reconciliador.py:1297-1343`.

Um chamado vivo também pode coexistir com `concorde` quando ficou sem fio ou deixou de protestar. `app/ponto/services/cartorio.py:1783-1807`.

A folha lê a mesma lavra:

> `elif c.veredito in CelulaDia.VEREDITOS_ACUSAM:`

`app/folha/export.py:1478`

`concorde` está fora dessa tupla. Isso é compatível com o `segura=null` de x_1. `app/escala/models.py:1927-1928`, `x_1_dias.jsonl:1-55`.

## 4. Lei, corte e obra dona

| Referência | Texto literal |
|---|---|
| L-073 — `app/docs/LEIS.md:102` | `so valem comparar INSTANTE ou exigir FATO ENCERRADO` |
| L-061 — `app/docs/LEIS.md:97` | `O CONSUMIDOR LE A LAMPADA, nunca re-julga: chamado, pergunta, tela e folha leem a celula/ata` |
| L-099 — `app/docs/LEIS.md:124` | `se aparece errado no espelho, esta errado em todo lugar do sistema; se aparece certo, esta certo em todo lugar.` |
| L-124 — `app/docs/LEIS.md:147` | `o passado fica FOTO ate fato novo; o alcance do corte 07/10 acontece UMA vez, no BACKFILL UNICO no fim, nao a cada pouso.` |
| Corte atual — `app/docs/CORTES.md:1503` | `quero uma regra fixa que, quando o dia cair nessas condicoes, chama o DP para resolver e decidir.` |
| Corte atual — `app/docs/CORTES.md:1506` | `O DONO DE CADA DIA, pela L-099 (app/docs/LEIS.md:124), sem veredito automatico.` |

Há precedentes registrados para classes vizinhas.

- **CELULA-CONCORDE-NO-MEIO-DO-TURNO**, fechada em 26/10. A cura acrescentou `enc` à impressão para rejulgar depois do fim do turno. `app/docs/BACKLOG.md:1918`.
- **CONCORDE-CLASSE-B**, fechada em 24/10, com dono CADASTRO por `folga_nao_definida`, no universo com realizado positivo. `app/docs/BACKLOG.md:1729`.
- **LAVRA-PREMATURA-CONCORDE**, fechada em 11/12, com a indicação literal `MORTA, sem mexida e sem dono`. `app/docs/BACKLOG.md:2770`.
- **BACKFILL-UNICO**, `SO REGISTRADA, sem construir`. `app/docs/BACKLOG.md:1110`.
- **DIA-DA-BATIDA-JUIZ-UNICO**, com lista única ao DP e desenho em leitura. `app/docs/BACKLOG.md:1943`.

A obra atual abrange a investigação e o desenho da lista. A causa demonstrada e o dono específico de cada um destes 55 dias continuam **[nao verificado]**.

## 5. Sonda somente leitura

A sonda abaixo fixa os 55 registros de x_1, executa o julgamento normal e o forçado em sombra, seguindo a seleção histórica do cartório. Instrumenta os insumos e retornos das funções reais em memória. `app/ponto/management/commands/processar_cartorio.py:64-70`, `app/ponto/services/cartorio.py:1015-1037`, `:1237`.

Os totais saem por competência, porta e universo, com pessoas distintas dentro de cada parte. As portas simultâneas podem sobrepor-se. A apuração histórica usa os campos e a trilha sobreviventes, por isso conserva `[nao verificado]` quando falta a fotografia do ato original. Execução em produção [nao verificado].

```python
import sys
sys.dont_write_bytecode = True

import json
import logging
import traceback
from collections import Counter, defaultdict
from datetime import date, timedelta

logging.disable(logging.CRITICAL)

from django.db import connection, transaction
from django.utils import timezone
from django_tenants.utils import schema_context

from chamados.catalogo.motor import VIVOS
from chamados.juizes import dias_do_fato, fio_vivo
from chamados.models import ChamadoColaborador
from chamados.services.fabrica_da_celula import motivos_a_perguntar
from colaboradores.models import Colaborador, Empresa
from colaboradores.services.desligamento import esta_desligado
from core.constants import isento_ponto
from core.models import LogAuditoria
from escala.models import CelulaDia
from folha.export import competencia_entregue, motivos_retencao_celula
from ponto import supra_juiz
from ponto.janelas import janela_fechamento
from ponto.models import Ausencia, Batida, DiaPago
from ponto.services import cartorio
from ponto.services.dia_decidido import decididos_do_periodo
from ponto.services.dia_pago import pago_do_dia
from ponto.services.fechamento import universo_da_competencia
from ponto.turnos import CargaDaJanela, dia_das_batidas, dia_encerrado_motivo

PARTE = "0/4"
COMPS = ((10, 2026), (11, 2026), (12, 2026))
EMPRESAS = (1, 2, 3, 4)
NV = "[nao verificado]"
UM = timedelta(days=1)

# x_1_dias.jsonl:1-55. Lista fixa, independente do resultado atual.
X1 = {
    10: {
        924: "09-27 10-04", 964: "10-09 10-11 10-16",
        988: "10-14", 473: "09-21", 945: "10-18",
        362: "09-21", 446: "09-25", 618: "10-17",
        622: "10-18", 822: "09-21", 243: "09-26",
        583: "10-04", 787: "10-03",
    },
    11: {
        204: "11-18", 564: "11-03 11-20", 964: "10-23",
        945: "10-24", 1005: "11-10 11-17",
        174: "10-24 10-26 11-01 11-15", 346: "11-14",
        618: "10-21", 826: "11-07",
        919: "11-05 11-08 11-12 11-15 11-17",
    },
    12: {
        564: "11-26", 836: "12-20", 1104: "12-20",
        1060: "12-05 12-07", 469: "12-04",
        1057: "11-23 11-28 12-12", 1105: "12-17",
        1061: "11-28", 346: "11-29", 618: "12-14",
        990: "11-23", 1046: "11-22", 735: "12-17",
        819: "11-25", 903: "11-29", 919: "11-26 11-30",
    },
}

ALVOS = {
    (cid, (mes, 2026), date.fromisoformat("2026-" + texto))
    for mes, pessoas in X1.items()
    for cid, dias in pessoas.items()
    for texto in dias.split()
}
assert len(ALVOS) == 55

# app/ponto/services/cartorio.py, linhas desta copia.
PULOS = {
    1491: "competencia_fechada_sem_vinculo",
    1507: "competencia_entregue_sem_par",
    1510: "impressao_igual",
    1638: "competencia_fechada_sem_vinculo",
    1641: "cedo_no_teto",
    1673: "dia_ausente_na_grade",
    1681: "competencia_entregue_sem_par",
    1685: "impressao_igual",
    1694: "L124_foto_sobras_sem_fato_novo",
    1777: "impressao_igual_apos_comparar_sem_par",
}
ERROS = []
CONTAS = defaultdict(Counter)
GENTE = defaultdict(set)


def col(cid):
    return "col%03d" % cid


def local(ts):
    return timezone.localtime(ts).isoformat() if ts else None


def dias(ini, fim):
    return (ini + i * UM for i in range((fim - ini).days + 1))


def sai(tipo, **dados):
    print(tipo, json.dumps(dados, ensure_ascii=False,
                           default=str, sort_keys=True), flush=True)


def tentar(quem, etapa, fn, padrao=NV):
    try:
        with transaction.atomic():
            return fn()
    except Exception:
        tipo, _, tb = sys.exc_info()
        ERROS.append(quem)
        sai("ERRO", quem=quem, etapa=etapa, tipo=tipo.__name__,
            onde=["%s:%d:%s" % (f.filename.rsplit("/", 1)[-1],
                                 f.lineno, f.name)
                  for f in traceback.extract_tb(tb)[-4:]])
        return padrao


def sombra(p, cels, datas, agora, forcar):
    # Le os locais do juiz real no retorno e os continues do cartorio.
    # Nao chama lavrar_veredito, nem com save=False:
    # aquela porta tambem pode escrever LogAuditoria.
    reg = defaultdict(dict)
    codigo_juiz = supra_juiz.classificar_dia.__code__
    codigo_cartorio = cartorio._julgar_colab_corpo.__code__
    campos_juiz = (
        "tipo_dia", "prev", "real", "n_ok", "_n_missing",
        "sem_ancora", "folga_nao_definida", "sem_fase",
        "regua_degenerada", "sem_vinculo_no_dia",
        "sem_vinculo_em_dia_de_trabalho", "dia_encerrado",
        "turno_encerrado", "dia_de_cobranca",
        "coberto_o_dia_inteiro", "cobertura_status",
        "cobertura_parcial", "periodo_parcial",
        "chamados_vivos", "chamados_total", "cobrancas_vivas",
        "pre_adocao", "em_operacao_desde", "isento_ponto",
        "batidas_no_dia", "falta_batida_exigivel",
        "_tem_fato_dia", "_parcial_sem_resto", "ponta_sem_par",
    )

    def trace(frame, evento, arg):
        codigo = frame.f_code
        if codigo == codigo_juiz:
            if evento == "return" and isinstance(arg, list):
                f = frame.f_locals
                d = f.get("data")
                if d in datas:
                    ins = {x: f[x] for x in campos_juiz if x in f}
                    dia = f.get("dia") or {}
                    ins.update(
                        sem_ancora_grade=bool(dia.get("sem_ancora")),
                        justificado=bool(dia.get("justificado")),
                        celulas_grade=len(dia.get("celulas") or []),
                        orfas=len(dia.get("orfas") or []),
                        protesto_da_ponta=bool(f.get("protesto_da_ponta")),
                    )
                    reg[d]["insumos"] = ins
                    reg[d]["retorno_juiz"] = [x[0] for x in arg]
            return trace

        if codigo != codigo_cartorio:
            return None

        if evento == "line":
            f = frame.f_locals
            cel = f.get("cel")
            d = getattr(cel, "data", None)
            if d not in datas:
                return trace

            linha = frame.f_lineno
            r = reg[d]
            if linha in PULOS:
                r["pulo"] = PULOS[linha]
                r["linha_pulo"] = linha
                r["impressao_igual"] = f.get(
                    "_em_dia", f.get("_em_dia_nb", NV))
            elif linha == 1511:
                r["pulo"] = "sem_adesao_ramo_especial"
                r["linha_pulo"] = linha
            elif linha == 1815:
                r["lavra_prevista"] = f["_par_da_lavra"]
                r["impressao_igual"] = f["_em_dia"]
                r["impressao_atual"] = f["imp"]
                r["veredito_explicito"] = f["_vd"]
                r["ausencia_cobranca"] = getattr(f.get("cob"), "pk", None)
                r["versao_regra"] = f["_regra_cache"].get(d)
                r["motivo_encerramento"] = f["_enc"].get("m", {}).get(d, NV)
            elif linha == 2159:
                r["emissao"] = {
                    "cobraria_parcial": f["_cobraria_parcial"],
 

[truncado em 20000 de 36534 caracteres]

## 23/12 12:50 · sessao 3cb094b3a9cb · - · - · origem=Ronald (tmux)

- `app/chamados/services/fabrica_da_celula.py:120-121` impede a pergunta quando `if cel.veredito and cel.veredito not in CelulaDia.VEREDITOS_ACUSAM: return []`.
- `app/ponto/services/cartorio.py:2158-2182` exige `FURO_PARCIAL` nos códigos para emitir a cobrança parcial. O `concorde` com códigos vazios fica fora desse caminho.
- `app/chamados/reconciliador.py:1321-1343` absolve chamados de turno conforme o veredito, salvo ata provisória. `:1305-1306` protege a conversa pendente. `app/chamados/juizes.py:1627-1631` protege resposta discordante ainda não decidida pelo administrador.
- Leitura dos chamados por dia com `dias_do_fato` (`app/chamados/juizes.py:177`). Consultar todos os estados, com `VIVOS` definido em `app/chamados/catalogo/motor.py:24`. A existência de chamado nos 55 dias permanece [nao verificado].
- `app/docs/LEIS.md:147` determina que “o passado fica FOTO ate fato novo”, com BACKFILL-UNICO registrado em `app/docs/BACKLOG.md:1110`. `app/docs/BACKLOG.md:1918` registra cura anterior da lavra prematura. `:2770` registra LAVRA-PREMATURA-CONCORDE como fechada sem mexida e sem dono. O corte atual `app/docs/CORTES.md:1502-1512` exige lista, desenho em papel e apuração do dono, sem construção.
- A sonda pode chamar `cartorio.julgar_celula(..., apply_=False, forcar=True)` e instrumentar `ponto.supra_juiz.classificar_dia` para recolher os argumentos reais (`app/ponto/services/cartorio.py:1048,1115,1399-1402,1748-1755,2423,2510-2513`). Evitar `reconciliaria()` em transação READ ONLY, pois a leitura passa por uma trava `select_for_update` (`app/chamados/models.py:712-716,796-798,3304`).

Todas as citações detalhadas foram encaminhadas ao agente principal.

## 23/12 12:49 · sessao faf823b71aa3 · - · - · origem=Ronald (tmux)

A porta mais relevante é `sem_ancora`: o juiz combina a âncora da grade com `folga_nao_definida`, mas a ata guarda somente o primeiro indicador. Assim, `ata.sem_ancora=False` ainda pode calar `FURO_PARCIAL` por defeito de cadastro 6x1 (`app/ponto/supra_juiz.py:290`, `app/escala/models.py:1388`, `app/ponto/services/cartorio.py:783`). Aplicação aos 55 dias [nao verificado].

`julgada_em` pode avançar quando os insumos mudam, mesmo que o veredito permaneça idêntico. A decisão humana também conserva seu veredito enquanto o cartório atualiza ata/status (`app/ponto/portas/celula.py:1745`, `:1761`, `:1868`). A porta atual aceita somente `trabalhou`, `faltou`, `justificado` como vereditos administrativos (`app/escala/models.py:1919`).

O Calendário traduz decisões de ausência e lê decisões administrativas da célula, sem gravar `concorde` (`app/colaboradores/services/calendario.py:621`, `:765`, `app/ponto/services/dia_decidido.py:365`).

A sonda pode executar `julgar_colab` em lote, `apply_=False, forcar=True`, sob transação READ ONLY, instrumentando em memória a função real `classificar_dia` para capturar os insumos. A janela completa é necessária para preservar o pareamento (`app/ponto/services/cartorio.py:1015`, `:1034`, `:1048`, `:1237`).

## 23/12 12:49 · sessao 718ad71f7918 · - · - · origem=Ronald (tmux)

API de sombra recomendada: `cartorio.julgar_colab(p, cels, hoje=hoje, agora=agora, apply_=False, emissor=None, out=cartorio.contadores(), forcar=False/True)`, com células ordenadas da janela inteira. `forcar` ignora a impressão, mas preserva as guardas de entrega. A execução sem `apply_` não lavra nem emite. Verificação em produção [nao verificado]. `app/ponto/services/cartorio.py:1015-1038,1130,1237,1680-1694,2204-2241`.

Para identificar a porta sem reproduzir predicados, `sys.settrace` pode registrar:

- `_julgar_colab_corpo`: linhas 1491, 1507, 1510, 1638, 1641, 1673, 1681, 1685, 1694 e 1777 identificam pulos. Linha 1815 já dispõe de `cods` e `_par_da_lavra`.
- `supra_juiz.classificar_dia`: evento `return` fornece os locais `sem_ancora`, `dia_encerrado`, `dia_de_cobranca`, `coberto_o_dia_inteiro`, `pre_adocao`, `_tem_fato_dia`, `_n_missing`, `real`, `prev`, `n_ok`, `batidas_no_dia` e `cobrancas_vivas`. `app/ponto/supra_juiz.py:255-531`.

O dado anterior conferia `ata.sem_ancora`, mas o classificador soma `folga_nao_definida`, que vem do vínculo. `app/ponto/supra_juiz.py:247-254,287`. Também conferia encerramento em `max(julgada_em,veredito_em)`, o que não exclui lavra inicial anterior ao fechamento [nao verificado]. Medir os dois instantes separadamente.

O admin não recebe `concorde` entre vereditos válidos. `VEREDITOS_ADMIN = ('trabalhou', 'faltou', 'justificado')`. `app/escala/models.py:1920`; `app/ponto/portas/celula.py:1756-1759`. A trilha de autoria está em `LogAuditoria`, ação `veredito_celula`, modelo `CelulaDia`; selecionar apenas ator, `usuario_id`, instante e campos controlados de veredito. `app/ponto/portas/celula.py:1784-1790`; `app/core/models.py:285-308`.

A API de calendário `decididos_do_periodo` lê ausências inclusive rejeitadas, enquanto `veredito_do_dia` traduz fatos para apresentação. `app/ponto/services/dia_decidido.py:358-433,588-622`.

Os chamados podem ser consultados por `dias_do_fato` e por `cartorio.chamados_que_falam_de_batida`, incluindo estados vivos e históricos. Campos úteis são `status_local`, `via_encerramento`, `respondido_por_id`, `resolvido_em`, `criado_em` e `superado_por_id`. `app/ponto/services/cartorio.py:133-159`; `app/chamados/models.py:41-82`.

## 23/12 12:49 · sessao 5c454e9875b3 · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: achado | proximo: corte sobre o papel da primeira S na sequência S/E/S | onde: app/escala/utils.py:527-555

## 1. A L-033 deixa passar por quê?

**O dia de x_1 não cabe materialmente na L-033.** A entrada foi esquecida, conforme `x_1_lista.md:3`.

A lei exige literalmente:

> dia com entrada E saida batidas e so a batida de intervalo faltando e PAGAVEL

`app/docs/LEIS.md:83`

A própria folha tem teste para a situação correta, com entrada apagada, pausa completa e saída acesa: [nao verificado]

```python
ata=_ata(None, '12:01', '13:02', '17:03')
self.assertEqual(['espelho_furo'], self._motivos())
```

`app/folha/tests/test_furo_so_intervalo_nao_retem.py:94-96`

O problema nasce no **casamento**. A folha consulta `periodos_do_dia`, reconhece a entrada acesa e aplica a isenção quando só há marco de pausa apagado. Seu contrato diz literalmente:

> Aqui so se LE a resposta dela (LEI-AKITA 2).

`app/folha/export.py:1299-1331`

O leitor já migrou para a autoridade declarada. A lacuna está na atribuição do papel da primeira batida. Portanto, a pergunta da LEI-AKITA 4 não resolve este caso. `CLAUDE.md:18-20`, `app/escala/utils.py:471,554-555`.

## 2. O alcance do corte de 28/10

O corte JUIZ-DO-PAR-CURA-NA-FONTE está expresso no sítio do casamento:

> a ENTRADA senta na VOLTA de uma pausa so quando essa volta e o marco MAIS PROXIMO dela [...] em qualquer outro caso ela e a CABECA do turno e senta no 1o marco

`app/escala/utils.py:527-535`

**O texto fala do papel de entrada atribuído pelo pareador.** A implementação alcança tanto E quanto S gravadas, pois atribui à primeira batida o papel:

```python
out = [(_ks[0], 'ent')]
```

`app/escala/utils.py:450-487`

Os testes examinados fixam os seguintes casos. [nao verificado]

| Fonte | Trecho literal ou condição fixada | Alcance |
|---|---|---|
| `app/escala/tests/test_ata_x_turno_entrada.py:108-125` | “entrada que nao cumpriu a VOLTA e a CABECA do turno” | Entrada gravada E, às 13:41. |
| `app/escala/tests/test_juiz_do_par_ata_casa_pelo_turno.py:138-149` | “E 11:50 e S 19:00, sem par” | Cabeça atrasada permanece no `hi`. |
| `app/ponto/tests/test_o271_pontualidade_no_comercial.py:193-210` | Casos de entrada atrasada e volta da pausa | Controle do col060 e col345. |
| `app/ponto/tests/test_calculador_portoes_de_marco.py:54-63` | “EM CIMA de um marco dele -- so nao e o marco de entrada” | Volta da pausa sem atraso de entrada. |

Nenhum desses testes reproduz especificamente a primeira S na saída da pausa, seguida de E/S. A classificação desejada para essa sequência permanece [nao verificado]. [nao verificado]

O corte SAIDA-VALIDA-VIRA-ORFA protege a saída do turno fechado. O corte de concorrência entre marcos protege a batida mais próxima quando outras disputam o mesmo marco. Ambos pressupõem uma atribuição de papel ou uma disputa de marco já identificada. `app/escala/utils.py:527-535`, `app/docs/BACKLOG.md:1261`, `app/docs/CORTES.md:737`, `app/docs/CORTES.json:2112-2117`.

### O tipo gravado pode entrar na decisão?

A L-087 diz:

> O TIPO GRAVADO NAO DECIDE [...] o pareador nunca adivinha papel pelo campo `tipo`

`app/docs/LEIS.md:121`

O corte de 28/10 reafirma:

> o MARCO manda, nunca o tipo gravado

`app/docs/CORTES.md:632`, `app/docs/CORTES.json:1342`

**A lei veda dar autoridade decisória ao tipo gravado.** Usá-lo como evidência conjunta da sequência e da geometria dentro do próprio juiz não tem proibição literal identificada. A combinação específica dessas evidências ainda precisa de definição. `app/docs/LEIS.md:121,184`.

## 3. Saídas, da menor para a maior

| Opção | O que muda e quem mais lê | Consequência e autorização |
|---|---|---|
| **Menor — lista ao DP** | Confirmar e incluir a entrada pela regularização existente. `app/templates/chamados/regularizacao_editar.html:49-68` | Cabe hoje na L-099. Resolve individualmente, mediante confirmação. |
| **(i) Só folha** | Alterar a isenção em `nao_retem_pela_pausa`, lida também pelo vigia, prévia e fora da folha. `app/folha/export.py:1334-1349`, `app/folha/services/vigia_pausa.py:125-127`, `app/folha/previa.py:180`, `app/folha/fora_da_folha.py:125` | Criaria um segundo julgamento dos marcos. A cobrança continuaria errada. Uma exceção própria de retenção pediria corte. |
| **(ii) Só chamado** | Fazer a emissão pedir a entrada, usando, por exemplo, a contagem existente em `classificar_falta`. `app/escala/servico_jornada.py:480-489`, `app/chamados/services/disputa_emissao.py:1314-1342` | Criaria divergência com a ata e a folha. Alterar somente o texto também deixaria a ação vinculada ao marco errado. `app/chamados/services/tarefa_do_dia.py:301-354` |
| **(iii) Casamento** | A primeira batida ocupa `hii`, deixando `hi` apagado. A ata, o chamado e a folha passam a reconhecer a entrada faltante. `app/escala/utils.py:523-605`, `app/ponto/services/cartorio.py:2328-2354`, `app/folha/export.py:1324-1331` | Cura na fonte, mediante corte que delimite a classe. |

A opção (ii) conflita diretamente com o contrato do cartório:

> recasar aqui seria um segundo dono do mesmo fato

`app/ponto/services/cartorio.py:2287-2299`

A opção (iii) tem alcance maior. O juiz fornece a:

> MESMA resposta para a ata, para a Zona 5 e para cumpriu_a_volta

`app/escala/utils.py:617-627`

Uma alteração ampla quebraria o caso de cabeça realmente atrasada protegido pelo corte de 28/10. Também pode alterar os períodos considerados pelo cálculo, inclusive nos dias atualmente positivos. O impacto exato em minutos e rubricas está [nao verificado]. `app/ponto/motor_calculo_v2.py:689-692`.

## 4. ENTRADA-DE-OBRA

**(1) Já faz ou é produção?** A regularização individual existe. A identificação sistemática do marco faltante apresenta o defeito medido nos 36 dias. `x_1_lista.md:3-5`, `app/escala/utils.py:554-605`.

**(2) Quanto afeta?**

| Competência | Pessoas | Dias | Primeira perna prevista | Dias zerados |
|---|---:|---:|---:|---:|
| 11 | 12 | 12 | 3.660 min | 4 |
| 12 | 20 | 24 | ≈ 6.900 min | 6 |

`x_1_lista.md:7-51`. A soma dos valores exibidos na comp. 12 é 114,8 h, arredondada para 115 h.

As duas competências superam o limite de dez pessoas. A estratificação com falsos positivos e negativos zerados no universo inteiro está [nao verificado], conforme a exigência de `CLAUDE.md:263-268`. A ausência de TXT entregue é informação do enunciado [nao verificado na cópia].

**(3) Cabe em saída existente?** Sim, para resolver os casos conhecidos, pela lista ao DP e regularização. `x_1_lista.md:5`, `app/templates/chamados/regularizacao_editar.html:49-68`.

**(4) Depende de juiz em obra?** Sim.

JUIZ-DO-PAR-GRUPO-1 determina:

> migram para perguntar ao juiz (`escala/utils.py::_match_marcos`), um por vez, cada um com RED e DIFF

`app/docs/BACKLOG.md:958`

A obra dona é **DIA-DA-BATIDA-JUIZ-UNICO**, que já absorveu MOTOR-LE-O-TURNO. `app/docs/BACKLOG.md:959,1943`. Vale o comando:

> Se sim, nao abre: vira fatia k/N da dona.

`CLAUDE.md:273-275`

**(5) Apetite sugerido.** Zero voltas agora. Uma volta após o corte específico, respeitando o teto vigente da obra dona:

> construcao que estourar encerra com lista e volta ao chat, sem segunda volta

`app/docs/CORTES.md:1219`

O corte DIA-LISTA-UNICA-AO-DP-V3 de 23/12 reserva expressamente a decisão de construção ao Ronald. Seu alcance literal são as causas nele enumeradas. A sobreposição com os 36 dias está [nao verificado]. `app/docs/CORTES.md:1502-1512`, `app/docs/CORTES.json:3574`.

## 5. VEREDITO — FALTA LEI

A lacuna é distinguir **entrada realmente atrasada** de **entrada esquecida com a pausa batida** antes de atribuir o papel de cabeça.

As candidatas foram examinadas:

- **L-033** — determina a isenção conforme o furo identificado. Falta a classificação da primeira batida. `app/docs/LEIS.md:83`.
- **L-085** — “A JORNADA PERTENCE AO DIA DE INICIO”. Decide o dia da jornada. `app/docs/LEIS.md:119`.
- **L-087** — estabelece a autoridade do papel sobre o tipo gravado. Falta o critério para atribuir aquele papel nesta sequência. `app/docs/LEIS.md:121`.
- **L-032** — “batida de intervalo fora do horario exato mas dentro do envelope E o intervalo”. Pressupõe que a batida seja reconhecida como intervalo. `app/docs/LEIS.md:82`.
- **L-088** — “furo e marco nao cumprido, que e PERGUNTA em aberto e nao decisao”. Falta identificar qual marco. `app/docs/LEIS.md:122`.
- **L-115** — resolve a saída posicional depois de uma pausa fechada. Falta a regra da cabeça. `app/docs/LEIS.md:158`.
- **L-002, L-061 e L-099** — determinam autoridade única, coerência dos leitores e dono do defeito. A escolha do papel continua aberta. `app/docs/LEIS.md:60,97,124`.
- **Corte de 28/10** — protege a cabeça atrasada após seu reconhecimento como entrada. Os testes específicos não fixam a sequência de x_1. `app/escala/utils.py:527-535`, `app/escala/tests/test_ata_x_turno_entrada.py:108-125`.

### Duas opções para o corte

| Decisão | Comp. 11 | Comp. 12 |
|---|---:|---:|
| **A. Preservar o casamento vigente e encaminhar a classe ao DP.** | 0 novas retenções automáticas pela causa | 0 novas retenções automáticas pela causa |
| **B. Reconhecer a saída da pausa na fonte e deixar a entrada em aberto.** | Até 12 pessoas sujeitas à retenção | Até 20 pessoas sujeitas à retenção |

Custos calculados sobre `x_1_lista.md:7-51`, pela regra existente de `app/folha/export.py:1324-1349`. O incremento efetivo de pessoas retidas está [nao verificado], pois pode haver outras pendências ou isenções.

**Minha escolha submetida ao Ronald é B.** Ela permite que os consumidores reconheçam o mesmo furo pela autoridade existente, respeitando L-001, L-002 e L-061. `app/docs/LEIS.md:59-60,97`.

Nota de leitura: um explorador relatou ter solicitado uma janela de 152 linhas no teste `app/escala/tests/test_ata_x_turno_entrada.py`, acima da dieta sem justificativa prévia.

## 23/12 12:49 · sessao a428bf833f3c · V3-BATERIA-DE-CASOS-PELA-REGRA · leitura · origem=Code

RESUMO: achado | proximo: 1 volta de construtor, exclusivamente de testes pela regra | onde: app/docs/BACKLOG.md:1779

## 1. Onde está a bateria

A bateria existe na cópia. O censo estático dos arquivos em `app/ponto/tests/` encontrou:

| Arquivo | Métodos de teste | [nao verificado]
|---|---:|
| `test_o280_bateria_da_lei.py:1110` | 180 |
| `test_o287_leg2_absurdos_do_esmeril.py:242` | 11 |
| `test_bob_dia_pago_se_contradiz.py:131` | 10 |
| `test_v3_dobra_sem_noturna.py:60` | 6 |
| `test_v3_dobra_split_noturno_porta.py:75` | 5 |
| `test_v3_parei_p5_parte_menor_que_todo.py:50` | 34 |
| `test_s6_intermitente_feriado.py:133` | 6 |
| `test_feriado_sem_limite_do_suprimido.py:31` | 33 |
| `test_inventario_escala.py:188` | 15 |
| `test_inventario_ausencia.py:27` | 12 |
| `test_bateria_lavratura.py:2` | 52 |

A O280 tem **152 casos catalogados**, 139 marcados como exercitáveis, 13 classificados como `fora`, 60 chaves na MATRIZ e 13 métodos com `expectedFailure`. Métodos, casos catalogados e subcasos são unidades distintas. (`test_o280_bateria_da_lei.py:199`, `:284`, `:1110-1139`).

**Propriedades fixas da L-110**

| Propriedade | Cobertura |
|---|---|
| Partes somam o total | Sim. Presença, trabalhadas, intervalo, HE e respectivas sub-rubricas. `test_o280_bateria_da_lei.py:2945-2980`. |
| Idempotência | Sim. `test_o280_bateria_da_lei.py:2872-2882`, `:5538-5565`. |
| Previsto independente do realizado | Sim. Muda as batidas e conserva 440 previstos. `test_bob_dia_pago_se_contradiz.py:236-244`. |
| Todo leitor lê o mesmo número | Parcial. Há provas entre fechamento, exportação, DiaPago e cartão para rubricas específicas. `test_feriado_um_juiz_porta.py:67-98`, `:220-242`. A propriedade geral nas quatro pontas permanece [nao verificado]. |

**BACKLOG velho:** os 174 testes OK, CASOS 151, MATRIZ 76 e a referência à `wt-v3` são registros históricos. A cobertura dos cinco casos originais pela porta real está distribuída entre arquivos, incluindo `test_inventario_escala.py:47-71`, `:252-292` e `test_prorrogacao_pos5h_por_cadastro.py:149-206`. A reunião dos cinco numa única bateria, o verde atual e a situação de commit estão [nao verificado]. (`app/docs/BACKLOG.md:1779`).

## 2. Casos pendentes

Os cadastros sintéticos abaixo são propostas de fixtures para o construtor. Os horários reais ausentes permanecem identificados como FALTA DADO.

| Caso | Teste existente | Cadastro mínimo, batidas e previsto | Resposta pela regra | [nao verificado]
|---|---|---|---|
| **col879, 16/10** | Não integralmente. `test_h_portao_teto_do_dia.py:32-36` cobre somente o fecho do par. | Fixture de x_2. CLT 12x36, 20–05, pausa 01–02, previsto 480, janela ativa. E19:55, S01, E02, S05, E08, S05:27 do dia 18. Recusa de 5 em D e autorização de 747 em D+1. FALTA DADO da CCT, pausa interna real, segundos e célula de D+1. | Vão de 180 < 360, pertence a D. Trabalhadas **545 − 60 + 1287 = 1772**. Noturnas **(360 + 420) × 8/7 = 891,428571**. HE e intra zero. D+1 recebe zero trabalhado. Os 1767 do laudo antecedem a emenda dos cinco minutos da entrada. L-085, L-097, L-035, L-031/032. `LEIS.md:79-85`, `:117-120`, `CORTES.md:818`, `:869`. |
| **S1 — Prorrogação após pausa** | Parcial. `test_o280_bateria_da_lei.py:1915`, `test_v3_dobra_split_noturno_porta.py:96`. | Sintético. CLT 6x1 noturno, E00 S04 E05 S08, previsto 420. FALTA DADO da geometria original. | **240 + 180 = 420** minutos noturnos de relógio. **420 × 8/7 = 480** legais. A pausa preserva a continuidade da jornada. L-035, `LEIS.md:85`. |
| **S2 — Intra normal + FT** | Parcial. `test_dia_pago_soma.py:273-297` tem dia misto, sem cobrar a soma da intra. | Sintético. Normal E07 S14, pausa preassinalada 11–12, previsto 360. FT classificada no mesmo dia, E15 S22, sem pausa gozada. FALTA DADO da geometria e classificação originais. | **0 + 60 = 60** de intra. Variante com normal suprimida de 40: **40 + 60 = 100**. L-031, `LEIS.md:79-80`, e FOLGA-TRABALHADA-NAO-APAGA-RUBRICA item 2, `PROMPTS.md:299`. Registro específico desse corte em LEIS/CORTES [nao verificado]. |
| **S3 — FT no teto L-093** | Não. `test_teto_pausa_batida.py:503` cobre outra condição envolvendo FT. | Previsto 660, trabalho normal 630, FT 420. Fixture sintética: 07–19, pausa 11–12, E07:30 S11 E12 S19, FT de 420 atribuída ao mesmo dia. `BACKLOG.md:2955`. | **SEM LEI:** o trabalhado do dia da L-093 inclui a FT do dia misto? Se inclui, `max(660 − 630 − 420, 0) = 0`. Se exclui, `660 − 630 = 30`. `LEIS.md:113`, `PROMPTS.md:4215`. |
| **S4 — col174, fator no 6x1** | Parcial. `test_cl38d_hora_reduzida_12x36.py:140`, `test_o280_bateria_da_lei.py:4440`. | Sintético. CCT Vigilantes, vínculo 12x36 no início da competência, mudança para 6x1. E22 S02 E03 S05, previsto 360. FALTA DADO de 07/11 e dos elementos necessários para fechar as rubricas de 14/11. `BACKLOG.md:2574`. | **420 − 60 = 360** de relógio. **360 × 60/52,5 = 411,428571** legais. Cl. 38-d afasta a redução exclusivamente no 12x36. L-036, `LEIS.md:86`. |
| **INTERVALO-REFATORA-NO-JUIZ** | Parcial. `test_intervalo_pre_assinalado_contrato.py:408-444` cobre a pausa parcialmente alcançada e a não alcançada. Falta a prova da autoridade única. | col1023, 06/11, escala 14:40–23, pausa fixa 18–19, preassinalada. E10 S18:20. Previsto 440. `RELATO.md:14756`, `:14760`. | **500 − 20 = 480** trabalhadas, **480 − 440 = 40** HE pendente, HE paga e intra zero. O juiz entrega o desconto de 20 uma única vez. L-031/032/097, `LEIS.md:79-82`, `:117`, `CORTES.md:859`. FALTA DADO dos sete casos c71 e dos 18 dias da medida, `CORTES.md:977`. |
| **col211, 03/09** | Não. `test_bateria_lavratura.py:919-971` cobre duas pausas adjacentes. | X_6 identifica pausa 21:01:59.219–22:00 e batida interior às 21:02:07.573. FALTA DADO das bordas, tipos, cadastro e previsto real. Sintético: 12x36 19–07, E19 S21, solta21:02, E22 S07, previsto 660. | **720 − 60 = 660**. A batida interior não desfaz a pausa externa nem cria segundo desconto. L-085/087, `LEIS.md:119`, `:121`. LEI-PAR-ANINHADO literal em `PROMPTS.md:2003`. Sua presença em LEIS/CORTES [nao verificado]. |
| **INTERVALO-FILA-DO-OPUS, item 3** | Parcial. `test_o62_pausa_sem_marco_no_dia.py:105-117`, `:190-221` cobre DNA sem pausa e fallback histórico, sem selar igualdade dos ramos. | X_4 mostra tipos 180 e 178, com declarado 0 no cadastro e 60 no histórico. FALTA DADO do HPD, modo, DNA, marcos, batidas e previsto dos seis casos. Sintético: 6x1 padrão 08–17, pausa 12–13, sábado fixo 08–12 sem pausa. E08 S12, previsto 240. | Para o sábado sintético, pausa declarada **0**, realizado **240 − 0 = 240**. O DNA do dia governa. L-020/032, `LEIS.md:71`, `:82`, `CORTES.md:811`. O devido dos dias reais depende da jornada e do cadastro faltantes. |

O item 3 reúne cinco pessoas na competência 11 e uma na 12, conforme o registro de encerramento. O anexo parcial identifica col028, col030 e col032. A identificação das outras três está [nao verificado]. (`BACKLOG.md:1779`, `:3003`, `RELATO.md:1559`).

## 3. O que cabe agora

| Caso | Arquivo indicado em `app/ponto/tests/` | Vermelho previsto pela leitura |
|---|---|---|
| col879 | `test_o280_bateria_da_lei.py:5251` | Sim. RED histórico registrado em `RELATO.md:3894`. |
| S1 | `test_v3_dobra_split_noturno_porta.py:96` | Sim. Perda da prorrogação no recorte. `ponto/calculador/regras.py:82-89`. |
| S2 | `test_v3_dobra_split_noturno_porta.py:150` | Sim. Falta da soma da intra no dia misto. `ponto/calculador/regras.py:885-896`, `:1006-1010`. |
| S3 | `test_o280_bateria_da_lei.py:284` | Skip com a pergunta de lei. |
| S4 | `test_inventario_escala.py:252` | Sim. A régua mensal conserva o fator após a troca do vínculo. `ponto/calculador/alimentacao.py:479-495`, `:597-608`, `:653`. |
| REFATORA | `test_intervalo_pre_assinalado_contrato.py:408` | RED estrutural previsto pelo contrato de autoridade única. `CORTES.md:859`. |
| col211 | `test_bateria_lavratura.py:919` | Sim. O consumidor exige adjacência das pontas. `app/escala/utils.py:467-487`. |
| Item 3 | `test_o62_pausa_sem_marco_no_dia.py:190` | Sim, no contrato da leitura da pausa declarada para o mesmo dia. `ponto/juiz_batida.py:153-189`. |

A execução desses REDs nesta cópia está [nao verificado].

**Como a casa guarda o vermelho conhecido.** A O280 usa `@unittest.expectedFailure`, com gabarito da lei intacto, dono da pendência e remoção obrigatória do pino quando ocorrer sucesso inesperado. O contrato do arquivo também exige o gêmeo medido, cuja caracterização não conta como caso pela L-110. Há precedente explícito em `test_o280_bateria_da_lei.py:50-67`, `:6225-6229` e `BACKLOG.md:2980`. Para S3, a regra específica é `skip` com a pergunta escrita (`BACKLOG.md:1779`).

## 4. Tamanho

**Sugestão: uma volta de construtor.** Sete casos com resposta normativa, utilizando fixtures sintéticas onde necessário, e uma pergunta pendente de lei registrada como skip. Reaproveitar os arquivos indicados no bloco 3, conforme o pedido atual.

Ficam fora:

- Cura de produção e certificação por comparação de motores. `LEIS.md:138`.
- Resolução numérica de S3. `BACKLOG.md:2955`.
- Reprodução integral dos casos reais cujos insumos faltam.
- Completar a propriedade geral das quatro pontas e recuperar os casos ausentes da antiga `wt-v3`. `BACKLOG.md:1779`.

Leitura concluída. Nenhum arquivo criado, editado ou apagado. Resultados de execução [nao verificado].

## 23/12 12:47 · sessao e024ecfd62c0 · - · - · origem=Ronald (tmux)

**FALTA LEI** para decidir se a primeira S, junto do marco de saída da pausa e seguida de E/S, deve deixar de receber o papel de entrada.

- O corte de 28/10 trata do papel atribuído pelo juiz. O teste usa E gravada, seguida de S: “E 11:50 e S 19:00, sem par”. Ele afirma que a entrada senta no `hi`. `app/docs/PROMPTS.md:1598`, `app/escala/tests/test_juiz_do_par_ata_casa_pelo_turno.py:138-149`.
- A implementação generaliza a regra para qualquer tipo gravado ao atribuir `out = [(_ks[0], 'ent')]`. `app/escala/utils.py:471`.
- A L-087 diz “O TIPO GRAVADO NAO DECIDE”. O corte E3 reafirma “o MARCO manda, nunca o tipo gravado”, referindo-se ao conflito entre tipo e marco atribuído. A proibição de usar tipo como evidência adicional durante a atribuição está [nao verificado]. `app/docs/LEIS.md:121,184`, `app/docs/CORTES.md:576,632`.
- [nome] preserva ou retira casamentos segundo concorrência pelo marco. Não responde qual papel atribuir à primeira S quando a saída da pausa está vaga. `app/docs/CORTES.md:737`, `app/docs/CORTES.json:2112-2117`.
- O271 e col345 distinguem entrada atrasada de volta da pausa. Os testes específicos examinados usam pares ou timestamps, sem reproduzir a sequência S/E/S. `app/ponto/tests/test_o271_pontualidade_no_comercial.py:193-210`, `app/ponto/tests/test_calculador_portoes_de_marco.py:54-63`.

A lista existente para regularização humana cabe na L-099. Mudar a atribuição comum exige decidir o critério que distingue a entrada realmente atrasada da entrada esquecida. `app/docs/LEIS.md:124`, `app/escala/utils.py:523-535`.

## 23/12 12:47 · sessao 52b9ad12d372 · - · - · origem=Ronald (tmux)

**Q1 — Falha no casamento.** A L-033 exige “dia com entrada E saida batidas” (LEIS.md:83). A entrada de x_1 está ausente. O exportador consulta corretamente a autoridade `periodos_do_dia` (export.py:1299-1306,1324-1331). Esta reconhece a ponta acesa pela ata (juiz_batida.py:341-360), que recebeu indevidamente a primeira S como cabeça (utils.py:471,554-555,580-605). A regra específica de casamento precisa de decisão.

**Alternativas:**

- **Menor, sem construção.** Lista ao DP com confirmação e inclusão da entrada pelo fluxo existente (regularizacao_editar.html:49-68). Zero retenções novas automáticas. Regularização efetiva [nao verificado].
- **Só folha.** A trava extra no exportador julgaria novamente os marcos, contrariando export.py:1299-1306. Afetaria também o vigia, prévia e fora da folha (vigia_pausa.py:62,125-127,157; previa.py:180; fora_da_folha.py:125). Não corrige o chamado.
- **Só chamado.** A contagem alternativa já detecta E faltante (servico_jornada.py:480-489), mas a emissão por ata foi deliberadamente separada desse caminho (disputa_emissao.py:1314-1318,1334-1340). A substituição criaria divergência. cartorio.py:2290-2293 diz “recasar aqui seria um segundo dono do mesmo fato”.
- **Casamento.** Atribuir a primeira S à ida e apagar `hi`. A folha retém pela regra existente, selada em test_furo_so_intervalo_nao_retem.py:94-96. O chamado aponta entrada via cartorio.py:2328-2354. Afeta também Zona 5 e `cumpriu_a_volta` (utils.py:622-627). O motor deixa o dia aberto seguir pelo pareamento geométrico (motor_calculo_v2.py:689-692). Efeito monetário [nao verificado].

A via `batida_sem_par` também existe, mas requer sobra `SAIDA_SEM_ENTRADA` com realizado positivo (orfa_classe.py:48-55) e todas as lâmpadas acesas para a nova ponta (supra_juiz.py:383-385). O caso medido tem a pausa apagada.

O teto conhecido de novas pessoas sujeitas à retenção é 12 na comp 11 e 20 na comp 12, pelo anexo x_1. Retenções incrementais efetivas [nao verificado], inclusive porque isentos e desligados são dispensados (export.py:1382-1388).

## 23/12 12:47 · sessao 3d11b80423c1 · - · - · origem=Ronald (tmux)

**ENTRADA-DE-OBRA**

1. Há defeito na identificação da falta, conforme x_1 e `app/escala/utils.py:554-605`. A regularização individual existe.
2. Comp. 11: 12 pessoas, 12 dias, 3.660 minutos previstos, quatro dias zerados. Comp. 12: 20 pessoas, 24 dias, aproximadamente 6.900 minutos previstos, seis dias zerados. Ambos superam o limiar de dez pessoas (`CLAUDE.md:263-268`). Validação de falsos positivos e negativos [nao verificado].
3. Cabe lista ao DP, com inclusão da entrada pela regularização existente (`app/templates/chamados/regularizacao_editar.html:43-68`). Essa solução depende da decisão individual.
4. A dona é a DIA-DA-BATIDA-JUIZ-UNICO. `app/docs/BACKLOG.md:958` manda os leitores consultar `_match_marcos` e declara “TRIPWIRE: selo AST casamento batida x marco fora do juiz = VERMELHO”. O item 4 determina “vira fatia k/N da dona” (`CLAUDE.md:273-275`).
5. Teto sugerido de zero voltas agora. Se houver corte para construção, uma volta pelo teto vigente: “construcao que estourar encerra com lista e volta ao chat, sem segunda volta” (`app/docs/CORTES.md:1219`).

**Cortes restantes.** `DIA-LISTA-UNICA-AO-DP-V3-2312-0935` prevê lista e desenho da regra fixa exclusivamente para as causas nomeadas, com decisão de construir reservada ao Ronald (`app/docs/CORTES.md:1502-1512`). A aplicação à classe S/E/S não está determinada nesse texto.

O `CORTE-FOLHA-UNIDADE-1711` preserva a “isencao L-033 pelo leitor nao_retem_pela_pausa” (`app/docs/CORTES.md:727`). O corte do contador exige “furo_so_intervalo que bloqueia apto = 0” (`app/docs/CORTES.json:669`). Ambos dependem da classificação correta do furo. A classificação desta primeira S continua sem decisão específica.

O último estado nominal de JUIZ-DO-PAR-GRUPO-1 é “pouso 1 NO AR 9ed75130 29/10 20:1x (DIFF ZERO); pouso 2 (detector) a seguir” (`app/docs/BACKLOG.md:958`). Fechamento posterior [nao verificado].

## 23/12 12:47 · sessao 9c7737d9114b · - · - · origem=Ronald (tmux)

**Bateria O280** — 180 métodos de teste, 13 com `expectedFailure`. O catálogo possui 152 IDs, dos quais 139 exercitáveis e 13 classificados como `fora`. A matriz possui 60 chaves. São contagens estáticas, distintas dos 174 testes históricos do BACKLOG. (`app/ponto/tests/test_o280_bateria_da_lei.py:199-284,1110-6300`; `app/docs/BACKLOG.md:1779`).

Extensões diretamente relacionadas, com contagem por métodos declarados:

| Arquivo em `app/ponto/tests/` | Métodos |
|---|---:|
| `test_o287_leg2_absurdos_do_esmeril.py:64-523` | 11 |
| `test_bob_dia_pago_se_contradiz.py:131-244` | 10 |
| `test_v3_dobra_sem_noturna.py:60-116` | 6 |
| `test_v3_dobra_split_noturno_porta.py:75-150` | 5 |
| `test_v3_parei_p5_parte_menor_que_todo.py:50-531` | 34 |
| `test_s6_intermitente_feriado.py:133-168` | 6 |
| `test_feriado_sem_limite_do_suprimido.py:31-541` | 33 |
| `test_inventario_escala.py:188-473` | 15 |
| `test_inventario_ausencia.py:27-263` | 12 |

**Propriedades** — partição e idempotência cobertas no cálculo e releitura (`test_o280_bateria_da_lei.py:2872,2945,5538,5594`). Previsto independente do realizado em `test_bob_dia_pago_se_contradiz.py:236`. Igualdade entre fechamento, DiaPago motor, DiaPago oráculo e motor direto em casos de pontualidade (`test_abono_parcial_abate_a_ponta.py:79-127`). Igualdade geral entre espelho, fechamento, exportação e DiaPago [nao verificado].

**RED conhecido** — `@unittest.expectedFailure`, preservando o gabarito normativo e identificando o dono da pendência. A bateria documenta também o gêmeo medido e a remoção obrigatória do pino quando a lei passar a ser atendida (`test_o280_bateria_da_lei.py:50-67,6225-6229`, `app/docs/BACKLOG.md:2980`). Dúvida de lei usa `skip` com pergunta escrita (`app/docs/BACKLOG.md:1779`, `test_inventario_escala.py:381`).

Os 174 testes OK, 151 IDs, 76 itens de matriz e o estado de `wt-v3` são registros históricos (`app/docs/BACKLOG.md:1779`). Execução atual e situação de commit [nao verificado].

## 23/12 12:46 · sessao c28c139aa6b2 · - · - · origem=Ronald (tmux)

- **S1:** cobertura parcial em `app/ponto/tests/test_o280_bateria_da_lei.py:1915` e `app/ponto/tests/test_v3_dobra_split_noturno_porta.py:96`. Fixture proposta, CLT 6x1, E00 S04 E05 S08, previsto 420. Pela L-035, 240 + 180 = 420 minutos-relógio, equivalentes a 480 legais. Vermelho previsto em `app/ponto/calculador/regras.py:82-89`. Lei em `app/docs/LEIS.md:85`. Horários do caso original [nao verificado].
- **S2:** cobertura parcial em `app/ponto/tests/test_dia_pago_soma.py:273-297`. Fixture proposta, normal E07 S14 com pausa preassinalada 11–12, previsto 360, intra 0, mais período classificado como FT E15 S22, intra 60. Resultado 0 + 60 = 60. Também cabe caso de intra normal positiva. Fundamento em `app/docs/LEIS.md:79-80` e `app/docs/PROMPTS.md:299`. Vermelho previsto em `app/ponto/calculador/regras.py:885-896` e `app/ponto/calculador/alimentacao.py:390-435`.
- **S3:** SEM LEI. O trabalhado da L-093 inclui a FT do dia misto? Previsto 660, normal 630 e FT 420 dão teto 30 ou máximo de 660 − 1.050 e zero, conforme a resposta. `app/docs/BACKLOG.md:2955`, `app/docs/LEIS.md:113`, `app/docs/PROMPTS.md:4215`. Teste próximo em `app/ponto/tests/test_teto_pausa_batida.py:503` cobre apenas a exclusão da FT da cura do desconto da pausa. Destino skip com a pergunta.
- **S4:** cobertura parcial do fator em `app/ponto/tests/test_cl38d_hora_reduzida_12x36.py:140`. Fixture proposta, empresa CCT Vigilantes, início da competência em 12x36, troca para 6x1, E22 S02 E03 S05, previsto 360. Regra 360 × 60/52,5 = 411,428571 legais (`app/docs/LEIS.md:86`). Vermelho previsto pela retenção do fator mensal em `app/ponto/calculador/alimentacao.py:479-495,597-608,653`. Cadastro e batidas de 14/11 em `app/docs/BACKLOG.md:2574` trazem ressalva de pertença e C9. FALTA DADO de 07/11; os minutos absolutos dos dias reais permanecem [nao verificado].
- **REFATORA:** `app/docs/CORTES.md:859,977` determina autoridade única no juiz e consumo em um sítio pelo motor. col1023 E10 S18:20, escala 14:40–23, pausa 18–19 preassinalada, previsto 440, trabalho 500 − 20 = 480, HE pendente 40, intra e HE paga zero (`app/docs/RELATO.md:326,14756,14760`, `app/docs/LEIS.md:79-82,117-119`). Cobertura numérica parcial em `app/ponto/tests/test_intervalo_pre_assinalado_contrato.py:408-444`, inclusive pausa não alcançada. Faltam a prova do juiz único, o cadastro específico do col1023 e os dados dos sete casos c71 e dos 18 dias da medida.

S1 e S2 cabem na porta real de `test_v3_dobra_split_noturno_porta.py`, S4 na bateria de troca de vínculo e CCT, REFATORA em `test_intervalo_pre_assinalado_contrato.py`, S3 como pergunta pendente. As execuções permanecem [nao verificado].

## 23/12 12:46 · sessao d203c2f84b49 · ORDEM-CADASTRO-CELULA · construtor · origem=Code

RESUMO: verde | proximo: Code rodar recorte_k1r2 e mutante | onde: app/folha/models.py:233

**Cura entregue**

- A eleição por `(gerado_em, pk)` voltou para dentro de `anotar_vigencia`, preservando `acervo_completo` e as consultas. A auxiliar saiu. `app/folha/models.py:233-260`
- Removidos exclusivamente a classe `PautaFolgaCadastroConcorrenteTest`, seu auxiliar de concorrência e os dois imports exclusivos. `app/folha/tests/test_consumidores_competencia_paga.py:519` (BASE).
- Conferência estática confirmou os 28 testes restantes com AST idêntica à base. Somente os dois arquivos autorizados foram modificados. [nao verificado]

**RED de x_2**

| Teste | Resultado esperado | [nao verificado]
|---|---|
| `test_juiz_K6_com_e_sem_carga_e_leituras_constantes` | A função carregada isoladamente passa a conter toda a eleição. `app/chamados/tests/test_e3_c8b_sem_banco.py:505` |
| `test_T6h_lista_admin_descarta_transferencia_entre_cargas` | Retirado conforme S-2. `app/folha/tests/test_consumidores_competencia_paga.py:588` (BASE) |
| `test_T6h_lote_multiempresa_confere_a_empresa_de_cada_celula` | Retirado conforme S-2. Mesmo arquivo, linha 604 (BASE). |
| `test_T6h_lista_admin_descarta_inativacao_entre_cargas` | Retirado conforme S-2. Mesmo arquivo, linha 622 (BASE). |

**Mutante:** extrair novamente o laço de eleição para `_ultimos_por_competencia` e chamá-lo de `anotar_vigencia`. O teste de K6 reproduzirá o `NameError` de x_2. `app/folha/models.py:250`, `app/chamados/tests/e4_apoio.py:14`.

**Outras sobras encontradas e preservadas**

- `app/folha/tests/test_consumidores_competencia_paga.py:290` — comentário ainda atribui ao K10 a leitura do dia.
- `app/folha/tests/test_consumidores_competencia_paga.py:434` e `:473` — testes B4 de idempotência da pauta com TXT, independentes da marca.
- `app/folha/services/competencia_paga.py:30` — `tripla_da_competencia` ficou sem chamador de produção. Restaram seu teste em `app/folha/tests/test_competencia_ja_paga.py:342` e seu dublê em `app/folha/tests/test_consumidores_competencia_paga.py:95`.
- `app/folha/services/competencia_paga.py:43` — docstring ainda menciona consumidores nas fronteiras das portas de escrita.
- `app/docs/MAPA-JUIZES.md:128` e `app/docs/MAPA.md:215` — descrição antiga do K9 contradiz `app/folha/export.py:734`.

**Validação:** `git diff --check` passou. Suíte e mutante [nao verificado], reservados ao Code. [nao verificado]

## 23/12 12:45 · sessao 39cc4d950344 · - · - · origem=Ronald (tmux)

**Col879 — não coberto integralmente.**

- `app/ponto/tests/test_h_portao_teto_do_dia.py:32-36` cobre somente o fechamento de três batidas. A autorização em D+1 estava em teste de uma cópia que não pousou (`app/docs/RELATO.md:3894`, `app/docs/BACKLOG.md:2574`).
- Fixture do anexo x2, CLT 12x36, 20h–05h, pausa 01h–02h, previsto 480, janela ativa piso zero/teto 60, recusa de 5 min em D e autorização de 747 min em D+1. Batidas E 16/10 19:55, S 17/10 01:00, E 02:00, S 05:00, E 08:00, S 18/10 05:27.
- Vão 180 < 360, jornada pertence a D. Trabalhadas `(545−60)+1287=1772`, noturnas `(360+420)×8/7=891,428571`, HE zero, intra zero. Trabalhadas em D+1 zero. O gabarito anterior encaminhado ao DP é 1767 min, sem os cinco minutos da entrada antecipada. (`app/docs/LEIS.md:79-85,117,119-120`, `app/docs/CORTES.md:786,813,818,869`). FALTA DADO da pausa real, segundos exatos, CCT real e confirmação do previsto D+1 [nao verificado].
- Novo caso em `test_o280_bateria_da_lei.py`, no molde de `:5251-5272`. RED histórico em `RELATO.md:3894`, execução atual [nao verificado].

**Col211 — não coberto integralmente.**

- Casos próximos em `app/escala/tests/test_juiz_do_par_ata_casa_pelo_turno.py:106-131` e `app/ponto/tests/test_bateria_lavratura.py:919-971`. O teste de origem da cópia não pousada consta em `app/docs/RELATO-ARQUIVO.md:47278-47279`.
- X6 dá a pausa julgada 21:01:59.219–22:00 e marca interior 21:02:07.573, além da marca 20:00:20.402 na ata. Realizado de folha pela regra 660, pausa em minutos inteiros 59. FALTA DADO de bordas do turno, tipos, cadastro e previsto para fechar a conta real. A sonda limita o realizado de folha ao previsto (`app/ponto/services/dia_pago.py:386-421`).
- Fixture sintética possível, 12x36 19h–07h, cadastro pausa 21–22, previsto 660. E19:01, solta20:00:20.402, S21:01:59.219, solta21:02:07.573, E22:00, S07:00 D+1. Conta `719−59=660`. Fixar os papéis julgados das pontas externas, com duas soltas sem par (`app/ponto/turnos.py:781-798`). Acrescentar variante de pausa interna inteiramente aninhada, absorvida pela externa.
- L-085, L-087 (`app/docs/LEIS.md:119,121`), juiz único da ata (`app/docs/CORTES.md:632`). A resposta explícita LEI-PAR-ANINHADO está em `app/docs/PROMPTS.md:2003`, sua presença em LEIS/CORTES [nao verificado].
- Novo caso preferencialmente em `app/ponto/tests/test_bateria_lavratura.py`, pela ata e minuto; teste direto do consumidor no arquivo específico em escala referido acima. RED estrutural comprovado pela exigência de adjacência em `app/escala/utils.py:467-487` e pelo encerramento sem pouso em `app/docs/BACKLOG.md:1378`.

Exemplo do padrão para guardar número decidido e cura pendente `app/ponto/tests/test_o280_bateria_da_lei.py:2290-2319,5251-5272`, com `@unittest.expectedFailure`. O sucesso inesperado exige retirar o pino após a cura (`:2314-2317`).

## 23/12 11:56 · sessao 2ac5c54e2106 · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: achado | proximo: rodar a sonda | onde: app/ponto/juiz_batida.py:225

```python
import sys
sys.dont_write_bytecode = True

import json
import logging
import traceback
from collections import Counter, defaultdict
from datetime import date, time, timedelta

logging.disable(logging.CRITICAL)

from django.utils import timezone
from django_tenants.utils import schema_context

PARTE = "0/4"  # "k/n": pk % n == k; somar os contadores das partes
COMPS = ((10, 2026), (11, 2026), (12, 2026))
NV = "[nao verificado]"
ERROS = []

# Conferencia independente da condicao, x_2_oito_dias.json:1-8
DEVE_PEGAR = {
    (cid, date.fromisoformat(d)) for cid, d in (
        (37, "2026-11-14"),
        (37, "2026-12-14"),
        (200, "2026-10-29"),
        (272, "2026-12-03"),
        (515, "2026-12-06"),
        (727, "2026-11-10"),
        (852, "2026-12-15"),
        (857, "2026-12-05"),
    )
}

# app/escala/models.py:1810-1827
OUTROS = {
    "hii": "saida_da_pausa",
    "hii2": "saida_da_pausa",
    "hfi": "volta_da_pausa",
    "hfi2": "volta_da_pausa",
    "hf": "saida_final",
}


def col(cid):
    return "col%03d" % cid


def hora(b):
    return timezone.localtime(b.timestamp).strftime("%d/%m %H:%M") if b is not None else None


def sai(rotulo, **dados):
    print(rotulo, json.dumps(dados, ensure_ascii=False, default=str, sort_keys=True), flush=True)


def erro(quem, etapa):
    tipo, _, tb = sys.exc_info()
    onde = ["%s:%d:%s" % (f.filename.rsplit("/", 1)[-1], f.lineno, f.name)
            for f in traceback.extract_tb(tb)[-4:]]
    ERROS.append(quem)
    sai("ERRO", quem=quem, etapa=etapa, tipo=tipo.__name__, onde=onde)


def marca(b, gravadas):
    return dict(id=b.pk, tipo=gravadas.get(b.pk, NV),
                tipo_turno=b.tipo, hora=hora(b),
                instante=timezone.localtime(b.timestamp).isoformat())


def minutos(b, marco):
    instante = timezone.localtime(b.timestamp).replace(tzinfo=None)
    return abs((instante - marco["instante_marco"]).total_seconds()) / 60


def cobranca(ch):
    marcos = []
    for m in (ch.contexto_json or {}).get("marcos_faltantes") or []:
        if not isinstance(m, dict):
            continue
        try:
            h = time.fromisoformat(str(m.get("hora"))).strftime("%H:%M")
        except ValueError:
            h = None
        marcos.append(dict(
            tipo=m.get("tipo") if m.get("tipo") in ("E", "S") else None,
            hora=h,
            motivo=m.get("motivo") if m.get("motivo") in (
                "saida_sem_entrada", "intervalo_saida", "intervalo_volta",
                "orfao_14h",
            ) else None,
            sem_par=m.get("marco") == "batida_sem_par"))
    return dict(id=ch.pk, status=ch.status_local, categoria=ch.categoria,
                modulo=ch.modulo_origem, marcos_cobrados=marcos)


def caso_do_dia(cel, bs, vinculos, gravadas, conta):
    from ponto.juiz_batida import periodos_do_dia

    if cel is None:
        conta["sem_celula"] += 1
        return None

    # Autoridade da ata, app/ponto/juiz_batida.py:225-371
    leitura = periodos_do_dia(
        cel, None, com_intervalo=False, vinculos_por_id=vinculos)
    papeis = leitura.get("papeis") or []
    hi = next((m for m in papeis if m["chave"] == "hi"), None)

    if hi is None or hi["instante_marco"] is None:
        conta["sem_papel_da_entrada"] += 1
        return None
    if hi["acesa"] is not True or not hi["luz"]:
        return None

    apagados = [
        m for m in papeis
        if m["chave"] in OUTROS and m["acesa"] is False
        and m["instante_marco"] is not None
    ]
    if not apagados:
        return None

    # A ata identifica a luz pelo minuto, app/ponto/services/cartorio.py:751-755.
    # Ambiguidade de identidade, app/ponto/turnos.py:1618-1629.
    candidatas = [
        b for b in bs
        if timezone.localtime(b.timestamp).strftime("%H:%M") == hi["luz"]
    ]
    if len(candidatas) != 1:
        conta["luz_inconclusiva"] += 1
        return None

    b = candidatas[0]
    if b.pk not in gravadas or (
        hi.get("tipo_real") is not None
        and hi["tipo_real"] not in (gravadas[b.pk], b.tipo)
    ):
        conta["luz_inconclusiva"] += 1
        return None

    dist_hi = minutos(b, hi)
    outros = []
    for m in apagados:
        dist = minutos(b, m)
        if dist < dist_hi:
            outros.append(dict(
                marco=m["chave"], classe=OUTROS[m["chave"]],
                previsto=m["instante_marco"], distancia_min=round(dist, 2)))

    if not outros:
        return None

    return dict(
        marcos_previstos=[
            dict(marco=m["chave"], tipo=m["tipo"],
                 previsto=m["instante_marco"], acesa=m["acesa"],
                 luz=m["luz"], tipo_real=m.get("tipo_real"))
            for m in papeis
        ],
        batidas=[marca(x, gravadas) for x in bs],
        entrada_acesa_por=marca(b, gravadas),
        distancia_entrada_min=round(dist_hi, 2),
        outros_marcos_apagados=outros,
        veredito=cel.veredito,
        chamados=None,
        tarefa=NV,
        retem=NV,
        motivo_retencao=NV,
        dia_pago_lavrado=NV,
        pago_h=NV,
    )


def total(c, regs, esperado, conta):
    casos = {(r["cid"], r["dia"]) for r in regs}
    pegos = esperado & casos
    faltam = esperado - casos

    classes = {
        classe: sum(
            any(m["classe"] == classe for m in r["outros_marcos_apagados"])
            for r in regs
        )
        for classe in sorted(set(OUTROS.values()))
    }

    sai("TOTAL", comp="%02d/%d" % c,
        dias=len(regs), pessoas=len({r["cid"] for r in regs}),
        **classes,
        com_chamado=sum(bool(r["chamados"]) for r in regs),
        sem_chamado=sum(r["chamados"] == [] for r in regs),
        chamado_nao_lido=sum(r["chamados"] is None for r in regs),
        retidos=sum(r["retem"] is True for r in regs),
        nao_retidos=sum(r["retem"] is False for r in regs),
        retencao_nao_lida=sum(r["retem"] == NV for r in regs),
        sem_hora_paga=sum(r["pago_h"] in (None, 0) for r in regs),
        pago_zero=sum(r["pago_h"] == 0 for r in regs),
        pago_nao_sustentado=sum(r["pago_h"] is None for r in regs),
        pago_nao_lido=sum(r["pago_h"] == NV for r in regs),
        sem_linha_dia_pago=sum(r["dia_pago_lavrado"] is False for r in regs),
        x2_esperados=len(esperado), x2_pegos=len(pegos),
        x2_faltantes=[(col(cid), str(d)) for cid, d in sorted(faltam)],
        CONFERE="igual" if not faltam else "DIFERENTE",
        cobertura=dict(conta))


def main():
    from django.db import connection
    from chamados.catalogo.motor import VIVOS
    from chamados.juizes import dias_do_fato, dia_do_fato
    from chamados.models import ChamadoColaborador
    from chamados.services.tarefa_do_dia import carga_da_tarefa
    from colaboradores.models import Empresa, Colaborador
    from folha.export import competencia_entregue, motivos_retencao_celula
    from ponto.janelas import janela_fechamento
    from ponto.models import Batida, DiaPago
    from ponto.services.dia_pago import pago_do_dia
    from ponto.services.fechamento import universo_da_competencia
    from ponto.turnos import CargaDaJanela

    k, n = (int(x) for x in PARTE.split("/"))
    assert 0 <= k < n
    agora = timezone.now()
    um_dia = timedelta(days=1)
    ultima = Batida.objects.order_by("-criado_em").values_list(
        "criado_em", flat=True).first()

    sai("CABECALHO", parte=PARTE, banco=connection.settings_dict.get("NAME"),
        agora=timezone.localtime(agora),
        ultima_batida_gravada=timezone.localtime(ultima) if ultima else None)

    tudo = defaultdict(list)
    contas = defaultdict(Counter)
    esperados = defaultdict(set)
    pendentes = {(cid, d) for cid, d in DEVE_PEGAR if cid % n == k}
    empresas_x2 = dict(Colaborador.objects.filter(
        pk__in={cid for cid, _ in pendentes}
    ).values_list("pk", "empresa_id"))
    lidos = set()

    for emp in Empresa.objects.filter(pk__in=(1, 2, 3, 4)).order_by("pk"):
        janelas = {c: janela_fechamento(c[0], c[1], emp) for c in COMPS}
        pessoas, comps_de = {}, defaultdict(list)

        for c in COMPS:
            ini, fim = janelas[c]
            da_comp = {
                (cid, d) for cid, d in pendentes
                if empresas_x2.get(cid) == emp.pk and ini <= d <= fim
            }
            esperados[c].update(da_comp)
            pendentes.difference_update(da_comp)

            for p in universo_da_competencia(
                c[0], c[1], emp.pk
            ).select_related("empresa"):
                if p.pk % n == k:
                    pessoas.setdefault(p.pk, p)
                    comps_de[p.pk].append(c)

            sai("COMP", comp="%02d/%d" % c, empresa=emp.pk,
                ini=ini, fim=fim,
                txt_entregue=bool(competencia_entregue(emp.pk, *c)))

        if not pessoas:
            continue

        ini0 = min(j[0] for j in janelas.values())
        fim0 = max(j[1] for j in janelas.values())
        ids = list(pessoas)

        gravadas = dict(Batida.objects.filter(
            colaborador_id__in=ids,
            timestamp__date__range=(ini0 - um_dia, fim0 + 3 * um_dia)
        ).values_list("pk", "tipo"))

        carga = CargaDaJanela(list(pessoas.values()), ini0, fim0)
        regs = []

        for cid, p in sorted(pessoas.items()):
            try:
                por_dia = defaultdict(dict)
                for t in carga.turnos(p):
                    if t.data_turno is not None:
                        por_dia[t.data_turno].update(
                            {b.pk: b for b in t.batidas})

                vinculos = carga.vinculos_por_id(cid)

                for c in comps_de[cid]:
                    ini, fim = janelas[c]
                    contas[c]["pessoas_no_universo"] += 1
                    contas[c]["dias_no_universo"] += (fim - ini).days + 1

                    for d, batidas in sorted(por_dia.items()):
                        if not ini <= d <= fim or not batidas:
                            continue
                        contas[c]["dias_com_batida"] += 1
                        try:
                            bs = sorted(batidas.values(), key=lambda b: b.timestamp)
                            r = caso_do_dia(
                                carga.celula(cid, d), bs, vinculos,
                                gravadas, contas[c])
                            if r is not None:
                                r.update(cid=cid, dia=d, comp=c)
                                regs.append(r)
                        except Exception:
                            contas[c]["dias_com_erro"] += 1
                            erro(col(cid), "marcos %s" % d)

                lidos.add(cid)
            except Exception:
                erro(col(cid), "turnos da janela")

        if not regs:
            continue

        alvo = sorted({r["cid"] for r in regs})
        por_chave = defaultdict(list)
        por_pago = {}
        por_pessoa = defaultdict(list)

        for r in regs:
            cid, d, c = r["cid"], r["dia"], r["comp"]
            por_chave[(cid, d)].append(r)
            por_pago[(cid, c[0], c[1], d)] = r
            por_pessoa[(cid, c)].append(r)

        # Chamados vivos, juiz do dia do fato em lote.
        try:
            chamados = list(ChamadoColaborador.objects.filter(
                colaborador_id__in=alvo, status_local__in=VIVOS
            ).select_related("celula").order_by("pk"))
            dias = dias_do_fato(chamados)
            sem_dia = Counter(ch.colaborador_id for ch in chamados
                              if dias.get(ch.pk) is None)

            for r in regs:
                r["chamados"] = []
                r["chamados_vivos_sem_dia"] = sem_dia[r["cid"]]

            for ch in chamados:
                d = dias.get(ch.pk)
                for r in por_chave.get((ch.colaborador_id, d), ()):
                    item = cobranca(ch)
                    item["dia_forte"] = dia_do_fato(ch, fortes=True) == d
                    r["chamados"].append(item)
        except Exception:
            for r in regs:
                r["chamados"] = None
            erro("empresa%d" % emp.pk, "chamados vivos")

        # O pedido atual publicado pela tarefa. [nao verificado]
        try:
            carga_t = carga_da_tarefa(
                [pessoas[cid] for cid in alvo], ini0, fim0, agora)
            for r in regs:
                try:
                    t = carga_t.tarefa(pessoas[r["cid"]], r["dia"])
                    r["tarefa"] = dict(
                        rota=t.get("rota"), fio=t.get("fio"), acao=t.get("acao"),
                        pedidos=[
                            dict(instancia=i.get("instancia"), tipo=i.get("tipo"),
                                 hora=i.get("hora"), motivo=i.get("motivo"),
                                 razao=i.get("razao"),
                                 acoes=[(a.get("acao"), a.get("de"), a.get("porta"))
                                        for a in i.get("acoes") or []])
                            for i in t.get("instancias") or []
                            if i.get("acoes")
                        ])
                except Exception:
                    erro(col(r["cid"]), "tarefa %s" % r["dia"])
        except Exception:
            erro("empresa%d" % emp.pk, "carga da tarefa")

        # Retencao pela porta da folha, somente nas pessoas com casos.
        for (cid, c), dela in sorted(por_pessoa.items()):
            try:
                _, dias = motivos_retencao_celula(
                    pessoas[cid], *janelas[c],
                    hoje=timezone.localdate(agora), com_dias=True)
                motivos = {x["data"]: x["motivo"] for x in dias}
                for r in dela:
                    r["retem"] = r["dia"] in motivos
                    r["motivo_retencao"] = motivos.get(r["dia"])
            except Exception:
                erro(col(cid), "retencao da folha")

        # Horas pela lavra do motor da propria competencia.
        try:
            linhas = list(DiaPago.objects.filter(
                colaborador_id__in=alvo,
                versao="motor", tipo=DiaPago.TIPO_DIA,
                ano=2026, mes__in=(10, 11, 12),
                data__range=(ini0, fim0)))

            for r in regs:
                r["dia_pago_lavrado"] = False
                r["pago_h"] = None

            for lin in linhas:
                r = por_pago.get(
                    (lin.colaborador_id, lin.mes, lin.ano, lin.data))
                if r is None:
                    continue
                r["dia_pago_lavrado"] = True
                try:
                    r["pago_h"] = pago_do_dia(lin)
                except Exception:
                    r["pago_h"] = NV
                    erro(col(lin.colaborador_id), "horas pagas")
        except Exception:
            erro("empresa%d" % emp.pk, "carga do dia pago")

        for r in regs:
            tudo[r["comp"]].append(r)
            sai("DIA", col=col(r["cid"]), empresa=emp.pk,
                comp="%02d/%d" % r["comp"],
                **{x: v for x, v in r.items() if x not in ("cid", "comp")})

    for c in COMPS:
        total(c, tudo[c], esperados[c], contas[c])

    for cid, d in sorted(pendentes):
        sai("CONFERE", col=col(cid), dia=d, comp=NV,
            resultado="DIFERENTE", motivo="fora das janelas das empresas 1 a 4")

    sai("LEITURA", parte=PARTE, pessoas_lidas=len(lidos),
        erros=len(ERROS), quem=sorted(set(ERROS)))


from django.db import connection, transaction

try:
    with schema_context("juliani"):
        with transaction.atomic():
            with connection.cursor() as cursor:
                cursor.execute("SET TRANSACTION READ ONLY")
            main()
except Exception:
    erro("lote", "leitura")
print("FIM")
```

- Universo e competência — `universo_da_competencia` e `janela_fechamento`. `app/ponto/services/fechamento.py:511`, `app/ponto/janelas.py:66`
- Turno e batidas — `CargaDaJanela.turnos`, agrupando pelo dia-turno. `app/ponto/turnos.py:3384`, `app/ponto/turnos.py:3442`
- Marcos e luzes — `periodos_do_dia`. Distâncias calculadas sobre os instantes previstos fornecidos pelo juiz. `app/ponto/juiz_batida.py:109-122`, `app/ponto/juiz_batida.py:225`
- Veredito — `CargaDaJanela.celula`, campo `veredito` lavrado. `app/ponto/turnos.py:3309`, `app/folha/export.py:1352`
- Chamado e pedido — `VIVOS`, `dias_do_fato` e `carga_da_tarefa`. `app/chamados/catalogo/motor.py:24`, `app/chamados/juizes.py:177`, `app/chamados/services/tarefa_do_dia.py:1274`
- Retenção e horas — `motivos_retencao_celula` e `pago_do_dia`. `app/folha/export.py:1352`, `app/ponto/services/dia_pago.py:964`
- A ata guarda luz por minuto. Identidade ambígua fica inconclusiva. `app/ponto/services/cartorio.py:751-755`, `app/ponto/turnos.py:1618-1629`
- Hora efetivamente exportada, tempo de execução inferior a três minutos por parte e conferência real dos oito casos [nao verificado].

## 23/12 11:56 · sessao 4193a9c0d8ae · ORDEM-CADASTRO-CELULA · construtor · origem=Code

RESUMO: verde | proximo: Code certificar RED-CERTO, mutantes e suite | onde: app/folha/services/competencia_paga.py:23

**Construção concluída.** O verde corresponde às verificações estáticas. Execução comportamental [nao verificado]. [nao verificado]

### Cura

- `competencia_ja_paga` delega ao lote de uma tripla e preserva a assinatura e as fontes. `app/folha/services/competencia_paga.py:23`
- O lote carrega TXT e marca ativa, entregando ao K6 as linhas já anotadas. `app/folha/services/competencia_paga.py:56`
- Os sete casos exigem duas consultas, tanto para fonte quanto para booleano. `app/folha/tests/test_competencia_ja_paga.py:129`
- O censo por AST confirmou os mesmos dois pontos de escrita da BASE. `app/folha/services/competencia_paga.py:116` e `:142`

Somente os arquivos do serviço e do teste receberam diff. Os dois leitores continuam em `app/chamados/services/cobranca_folha.py:78` e `app/ponto/services/fechamento.py:1920`.

### RED na BASE

| Asserção | Motivo previsto do RED |
|---|---|
| `test_competencia_ja_paga.py:141` | A BASE executa uma consulta sem TXT e três com TXT. |
| `test_competencia_ja_paga.py:106` | O substituto intercalado deixa o TXT anteriormente lido sem vigência. |
| `test_competencia_ja_paga.py:116` | A chamada individual da BASE omite `exportacoes`. |

RED por execução e morte dos mutantes [nao verificado].

### Lista de produção contra `9298e0799`

```text
app/chamados/services/cobranca_folha.py
app/chamados/views_cobrar.py
app/core/censo_escritas.py
app/core/juizes.py
app/core/portas.py
app/folha/admin.py
app/folha/migrations/0014_competenciapagaforadosistema.py
app/folha/models.py
app/folha/services/competencia_paga.py
app/ponto/management/commands/materializar_turnos.py
app/ponto/services/fechamento.py
app/templates/chamados/painel_gestao.html
```

### Mutantes

Os 12 patches passaram individualmente em `git apply --check` sobre a cópia corrigida. As testemunhas abaixo são as asserções previstas para matá-los [nao verificado].

**M1 — K9 volta a ler a marca**

Testemunhas em `app/folha/tests/test_consumidores_competencia_paga.py:690` e `:733`.

```diff
diff --git a/app/folha/export.py b/app/folha/export.py
--- a/app/folha/export.py
+++ b/app/folha/export.py
@@ -730,5 +730,8 @@
     """
+    from folha.services.competencia_paga import competencia_ja_paga
+
     _f = []
-    if competencia_entregue(empresa_id, mes, ano):
-        _f.append('exportacao')
+    fonte = competencia_ja_paga(empresa_id, mes, ano, fonte=True)
+    if fonte:
+        _f.append(fonte)
     if colaborador_id:
```

**M2 — Composição partilhada volta ao K10**

Testemunha em `app/folha/tests/test_consumidores_competencia_paga.py:772`.

```diff
diff --git a/app/chamados/services/vigia_fio.py b/app/chamados/services/vigia_fio.py
--- a/app/chamados/services/vigia_fio.py
+++ b/app/chamados/services/vigia_fio.py
@@ -852,3 +852,3 @@
         return None
-    from folha.export import competencia_entregue
+    from folha.services.competencia_paga import competencia_ja_paga
     from ponto import janelas
@@ -857,5 +857,5 @@
     if memo is None:
-        return bool(competencia_entregue(*k))
+        return competencia_ja_paga(*k)
     if k not in memo:
-        memo[k] = bool(competencia_entregue(*k))
+        memo[k] = competencia_ja_paga(*k)
     return memo[k]
```

**M3 — Ponta pequena volta ao K10**

Testemunha em `app/folha/tests/test_consumidores_competencia_paga.py:245`.

```diff
diff --git a/app/ponto/services/ponta_pequena.py b/app/ponto/services/ponta_pequena.py
--- a/app/ponto/services/ponta_pequena.py
+++ b/app/ponto/services/ponta_pequena.py
@@ -43,3 +43,3 @@
     `competencia_do_dia_entregue` para quem pergunta varios dias da mesma competencia."""
-    from chamados.services.vigia_fio import competencia_do_dia_entregue
+    from folha.services.competencia_paga import competencia_ja_paga, tripla_da_competencia
     from escala.models import CelulaDia
@@ -57,3 +57,8 @@
         return MOTIVO_SEM_CELULA
-    if competencia_do_dia_entregue(data, colaborador.empresa, memo):
+    tripla = tripla_da_competencia(data, colaborador.empresa)
+    if memo is None:
+        memo = {}
+    if tripla not in memo:
+        memo[tripla] = competencia_ja_paga(*tripla)
+    if memo[tripla]:
         return MOTIVO_ENTREGUE
```

**M4 — Porta de HE volta ao K10**

Testemunhas em `app/folha/tests/test_consumidores_competencia_paga.py:257` e `:267`.

```diff
diff --git a/app/ponto/portas/he.py b/app/ponto/portas/he.py
--- a/app/ponto/portas/he.py
+++ b/app/ponto/portas/he.py
@@ -385,3 +385,3 @@
 
-    from chamados.services.vigia_fio import competencia_do_dia_entregue
+    from folha.services.competencia_paga import competencia_ja_paga, tripla_da_competencia
     if not dry_run:
@@ -396,3 +396,3 @@
             cursor.execute(f'LOCK TABLE {tabela} IN SHARE MODE')
-    if competencia_do_dia_entregue(data, colaborador.empresa):
+    if competencia_ja_paga(*tripla_da_competencia(data, colaborador.empresa)):
         return {'recusada': False, 'ja_decidido': None, 'minutos': _min, 'entregue': True}
```

**M5 — Abandono volta ao K10**

Testemunha em `app/folha/tests/test_consumidores_competencia_paga.py:374`.

```diff
diff --git a/app/ponto/management/commands/marcar_abandono_provisorio.py b/app/ponto/management/commands/marcar_abandono_provisorio.py
--- a/app/ponto/management/commands/marcar_abandono_provisorio.py
+++ b/app/ponto/management/commands/marcar_abandono_provisorio.py
@@ -23,3 +23,4 @@
     def handle(self, *args, **opts):
-        from folha.export import competencia_entregue, travar_entrega
+        from folha.export import travar_entrega
+        from folha.services.competencia_paga import competencia_ja_paga
         from ponto.services.fechamento import competencia_do_fato
@@ -98,3 +99,3 @@
                     mes, ano = competencia_do_fato(colab, dia)
-                    if competencia_entregue(colab.empresa_id, mes, ano):
+                    if competencia_ja_paga(colab.empresa_id, mes, ano):
                         ignorados_entregue += 1
```

**M6 — Materializar volta a recusar pela marca**

Testemunha em `app/folha/tests/test_consumidores_competencia_paga.py:807`.

```diff
diff --git a/app/ponto/management/commands/materializar_turnos.py b/app/ponto/management/commands/materializar_turnos.py
--- a/app/ponto/management/commands/materializar_turnos.py
+++ b/app/ponto/management/commands/materializar_turnos.py
@@ -42,2 +42,4 @@
                     motivos.append("paga")
+                if marcos["fonte_pagamento"] == "paga_fora_do_sistema":
+                    motivos.append("paga fora do sistema")
                 if motivos:
```

**M7 — Retrato de HE volta ao K10**

Testemunha em `app/folha/tests/test_consumidores_competencia_paga.py:184`.

```diff
diff --git a/app/ponto/services/he_pendente_lavrado.py b/app/ponto/services/he_pendente_lavrado.py
--- a/app/ponto/services/he_pendente_lavrado.py
+++ b/app/ponto/services/he_pendente_lavrado.py
@@ -338,3 +338,3 @@
     """
-    from folha.export import competencia_entregue
+    from folha.services.competencia_paga import competencia_ja_paga
     from ponto import janelas
@@ -343,3 +343,3 @@
     _ini_a, _fim_a = janelas.janela_anterior(hoje, empresa)
-    if not competencia_entregue(empresa.pk, _fim_a.month, _fim_a.year):
+    if not competencia_ja_paga(empresa.pk, _fim_a.month, _fim_a.year):
         out.append((_fim_a.month, _fim_a.year))
```

**M8 — Tarefa do dia volta ao K10**

Testemunha em `app/folha/tests/test_consumidores_competencia_paga.py:974`.

```diff
diff --git a/app/chamados/services/tarefa_do_dia.py b/app/chamados/services/tarefa_do_dia.py
--- a/app/chamados/services/tarefa_do_dia.py
+++ b/app/chamados/services/tarefa_do_dia.py
@@ -624,14 +624,6 @@
                 return barrados
-            from folha.models import ExportacaoDominio, anotar_vigencia
-            from folha.export import competencia_entregue
+            from folha.services.competencia_paga import competencias_ja_pagas
             triplas = {(c.empresa_id, f.month, f.year) for c, d in pares if c.empresa_id
                        for f in [janela_atual(d, c.empresa)[1]]}
-            if not triplas:
-                return set()
-            linhas = list(ExportacaoDominio.objects.filter(
-                empresa_id__in={e for e, m, a in triplas},
-                mes__in={m for e, m, a in triplas}, ano__in={a for e, m, a in triplas}))
-            anotar_vigencia(linhas)  # uma leitura para TODAS as triplas
-            entregues = {t for t in triplas if competencia_entregue(*t, exportacoes=[
-                x for x in linhas if (x.empresa_id, x.mes, x.ano) == t])}
+            entregues = {t for t, paga in competencias_ja_pagas(triplas).items() if paga}
             return {(c.pk, d) for c, d in pares if c.empresa_id
```

**M9 — Cobrança deixa de ler a marca**

Testemunha em `app/folha/tests/test_consumidores_competencia_paga.py:150`.

```diff
diff --git a/app/chamados/services/cobranca_folha.py b/app/chamados/services/cobranca_folha.py
--- a/app/chamados/services/cobranca_folha.py
+++ b/app/chamados/services/cobranca_folha.py
@@ -46,3 +46,3 @@
     from ponto.janelas import janela_atual
-    from folha.services.competencia_paga import competencia_ja_paga
+    from folha.export import competencia_entregue
 
@@ -77,3 +77,3 @@
     if chave not in cache:
-        cache[chave] = competencia_ja_paga(*chave, fonte=True)
+        cache[chave] = 'exportacao' if competencia_entregue(*chave) else None
     if cache[chave]:
```

**M10 — Marco deixa de mostrar a marca**

Testemunha em `app/ponto/tests/test_marco_da_competencia.py:88`.

```diff
diff --git a/app/ponto/services/fechamento.py b/app/ponto/services/fechamento.py
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -1916,6 +1916,6 @@
     from django.db.models import Q
-    from folha.services.competencia_paga import competencia_ja_paga
+    from folha.export import competencia_entregue
     from holerite.models import Holerite
     from ponto.models import FechamentoMensal
-    fonte = competencia_ja_paga(empresa_id, mes, ano, fonte=True)
+    fonte = 'exportacao' if competencia_entregue(empresa_id, mes, ano) else None
     m = {
```

**M11 — Individual volta a consultar K6 sem as linhas lidas**

Testemunhas em `app/folha/tests/test_competencia_ja_paga.py:106`, `:116` e `:141`.

```diff
diff --git a/app/folha/services/competencia_paga.py b/app/folha/services/competencia_paga.py
--- a/app/folha/services/competencia_paga.py
+++ b/app/folha/services/competencia_paga.py
@@ -26,3 +26,9 @@
     tripla = _tripla(empresa_id, mes, ano)
-    return competencias_ja_pagas([tripla], fontes=fonte)[tripla]
+    from folha.export import competencia_entregue
+
+    if competencia_entregue(*tripla):
+        return 'exportacao' if fonte else True
+    marca = CompetenciaPagaForaDoSistema.objects.filter(
+        empresa_id=tripla[0], mes=tripla[1], ano=tripla[2], ativo=True).exists()
+    return ('paga_fora_do_sistema' if marca else None) if fonte else marca
 
```

**M12 — Individual ignora a marca**

Testemunhas em `app/folha/tests/test_competencia_ja_paga.py:143` e `:294`.

```diff
diff --git a/app/folha/services/competencia_paga.py b/app/folha/services/competencia_paga.py
--- a/app/folha/services/competencia_paga.py
+++ b/app/folha/services/competencia_paga.py
@@ -26,3 +26,6 @@
     tripla = _tripla(empresa_id, mes, ano)
-    return competencias_ja_pagas([tripla], fontes=fonte)[tripla]
+    origem = competencias_ja_pagas([tripla], fontes=True)[tripla]
+    if origem == 'paga_fora_do_sistema':
+        origem = None
+    return origem if fonte else origem is not None
 
```

### Fila

A janela das duas leituras do K6 na main segue aberta. O selo exclusivo dessa janela saiu conforme C-3. A cura desta volta passa pelas linhas previamente carregadas pelo K10. `app/folha/export.py:702` e `app/folha/services/competencia_paga.py:68`.

Pendente de certificação pelo Code e opus verificador. Suíte, RED por execução e morte dos 12 mutantes [nao verificado]. [nao verificado]

_6803 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
