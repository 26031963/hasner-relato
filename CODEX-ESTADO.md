# CODEX-ESTADO

> Ultima resposta processada: **03/12/2026 16:38** · publicado em **03/12/2026 16:38** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 03/12 16:38 · sessao ec4e083f8df8 · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: A=0 B=0 C=2 | exportada tocada: nao | proximo: sonda por dia

O `nao` vale para o DIFF fornecido. Os dois contadores de exportadas ficaram em zero e os 21 recortes têm `entregue=false`. O estado em produção é [nao verificado]. `diff_frota/comparacao.json:5464–5658`.

Comparei `587a3f6` com `7fdaec9a3`. O anexo mediu `87b4d1f2` como obra. Os dois SHAs da obra têm o mesmo motor, fechamento e exportador nos caminhos citados abaixo. No motor, a mudança funcional é a entrada da pausa pré-assinalada no cálculo de `Motor12x36` e `MotorComercial`. `diff_frota/comparacao.json:5659–5665`, `app/ponto/motor_calculo_v2.py:2028–2080,3011–3041,3488–3515`, `app/ponto/services/fechamento.py:859–861,1069–1074`, `app/folha/export.py:453–456`.

### Classe 1 · HE50 nova — C

`col1023`, empresa 2, 11/2026, teve **+2,33 h na 0150 e na HE50 mensal, −4,72 h trabalhadas, −4,00 h de intra indenizada e −7,05 h de saldo de banco**. Os valores são mensais. `diff_frota/comparacao.json:1228–1243,4418–4457`.

O ramo novo deduz a pausa e deixa a intra indenizada em zero para o período elegível. O cálculo de HE já existente usa `trabalhado − limite`, e o limite soma ao previsto o menor valor entre o suprimido indenizado e o intervalo já retirado do previsto. Assim, o excedente bruto pode subir se esse complemento do limite cair mais que o trabalhado **no mesmo dia**. O `Motor12x36` calcula por período. O `MotorComercial` zera a HE por período e refaz a conta por dia no fechamento. A tolerância e a faixa de HE50 são aplicadas nessas contas. O fechamento soma a HE50 e o exportador a leva ao evento da 0150. `app/ponto/motor_calculo_v2.py:1980–1998,3011–3041,3093–3112,3488–3515,3578–3596,3639–3678`, `app/ponto/services/fechamento.py:1069–1074`, `app/folha/export.py:453–456`.

A L-031 e o aval V2 mandam deduzir a pausa cadastrada elegível sem gerar HE pela pausa. Falta ver, **por dia**, qual motor e limite foram usados, quanto a pausa reduziu o trabalhado e o limite, e em que trecho ficaram os minutos novos de HE50 após a janela L-097 e a decisão de HE. Se a divergência nascer no complemento do limite, o ponto a julgar é `BUG-HE-INTRA-DOBRADA`. Se nascer na aceitação de uma ponta, o juiz é `JANELA-DE-HE` (L-097). O ramo que explica os **+2,33 h** e o dono pela L-099 seguem [nao verificado]. `app/docs/LEIS.md:79–80,115,122,410`, `app/docs/BACKLOG.md:2763`, `app/docs/PROMPTS.md:2901`, `app/ponto/motor_calculo_v2.py:1924–1935,1960–1998`.

### Classe 2 · Resíduo de trabalhadas e banco — C

São **28 pares** com queda de trabalhadas sem delta mensal de intra, **15** com quedas de magnitudes diferentes, **2** só com queda de intra e **1** só com queda de banco (`col826`, 10/2026, **−0,01 h**). Em `col504`, trabalhadas e banco caem **20 h, 16 h e 5 h**, respectivamente em 10, 11 e 12/2026. O par de `col1023` também entra no grupo de magnitudes diferentes. `diff_frota/comparacao.json:1773,2266,3474,4418–4457,4842`.

O ramo novo exige um único turno fechado, duas batidas de borda, dia de trabalho e vínculo com `intervalo_indenizavel=False`. A pausa fixa é recortada à janela efetiva, que pode devolver zero minuto. A pausa livre deduz a duração cadastrada limitada ao tamanho do par. O comercial entra nesse ramo acima de **240 min**, enquanto a indenização no caminho anterior exige mais de **360 min** após a pausa batida. Isso permite cair trabalhadas com intra já zerada, cair só intra quando o recorte da pausa é zero, ou as duas caírem em magnitudes diferentes. No comercial, o banco soma por semana **trabalhado − extras pagos − jornada proporcional**, com tratamento próprio para a dobra e arredondamento ao fim da fatia. `app/ponto/motor_calculo_v2.py:2000–2080,2130–2138,3011–3041,3488–3515,3680–3712`, `app/ponto/services/fechamento.py:344–360,1225`.

Esses caminhos são compatíveis com o aval V2, que manda descontar o cadastrado e preservar o cálculo da pausa batida curta. Falta provar **por dia** o ramo escolhido, a pausa cadastrada e a efetivamente deduzida, o suprimido anterior e os componentes do banco antes do arredondamento. Isso vale também para os **−41 h de `col504`** e para o banco isolado. A atribuição de cada diferença à obra, a outro juiz, ao cadastro ou à batida segue [nao verificado]. A competência 10 integra a investigação como Pauta DP, conforme o aval. `app/docs/BACKLOG.md:2763`, `app/docs/LEIS.md:79–80,122`, `app/ponto/management/commands/e6_oraculo.py:98–110,182–195`.

### Sonda por dia · roteiro para execução futura

O molde `logs/RAMO2-HERANCA-VAO/sombra_dono4/lanca.sh` na cópia está [nao verificado]. O roteiro usa o `diff_frota/lanca.sh` fornecido e a entrada de leitura do fechamento. `diff_frota/lanca.sh:33–65`, `app/ponto/services/fechamento.py:528–553`.

1. **Recorte.** Ler `mensal.deltas`, agrupar por empresa, ID de colaborador e competência e calcular os deltas com `Decimal`. Selecionar os quatro grupos da classe 2 pelos campos trabalhadas, intra e saldo. Incluir `col1023` na 11/2026 e deduplicar o par. Rodar a **competência inteira**, com o corte da empresa e as batidas da véspera e do dia seguinte. `diff_frota/comparacao.json:1773,4418–4457`, `app/ponto/services/fechamento.py:725–738`.
2. **Coletor.** Chamar `recalcular_fechamento_mes(..., colaborador_ids=ids, somente_leitura=True, retornar_objeto=True, lavrar_dias_pagos=False, propagar_falha=True)`. Instrumentar em memória a apuração por fatia e os ramos citados. Imprimir JSONL por `colab_id`, competência e `data_turno`, com **previsto, trabalhado, pausa deduzida, intra indenizada, HE50, HE100 e contribuição ao banco**, em minutos com a precisão do cálculo. Juntar motor, flag do vínculo, marcos, pausa declarada e recortada, limite de HE antes e depois do complemento, decisão de HE e batidas com tipo e `timezone.localtime(b.timestamp).isoformat()`. Para o banco, imprimir também os componentes por semana e fatia, preservando o agrupamento por dia que cada parcela realmente usa. A saída usa uma lista explícita de campos e o script propaga falhas sem `try/except`. `app/ponto/services/fechamento.py:325–374,528–553,859–861`, `app/ponto/motor_calculo_v2.py:2030–2079,3583–3588,3694–3712`, `app/ponto/management/commands/e6_oraculo.py:149–154`.
3. **Lançador.** Conferir as duas árvores com `git --no-optional-locks -C "$arvore" rev-parse HEAD` e `git --no-optional-locks -C "$arvore" status --porcelain=v1 --untracked-files=all`. Usar a base `7fdaec9a3` e o SHA pedido `587a3f6`. Sob a mesma trava, `exec 8<"$raiz/logs/sombra.lock"` e `flock -x -w 7200 8`, fazer `bash bin/sombra.sh --conferir` e conferir `sha256sum .sombra_stamp` antes, entre e depois das rodadas. Para cada árvore, usar o `docker run` do anexo com `--read-only`, mounts `readonly`, `config.settings.sombra`, `POSTGRES_HOST=sombra_db` e `PGOPTIONS='-c default_transaction_read_only=on'`. O comando do coletor é `python -B /sombra/sonda_dia.py "$sha" "$stamp_sha" "$instante"`, no schema `juliani`, com o mesmo instante nas duas rodadas. Se o carimbo disponível diferir do anexo, identificar a rodada como nova medição. `diff_frota/lanca.sh:7–12,33–87`, `diff_frota/comparacao.json:5659–5665`, `bin/sombra.sh:410–429`, `app/config/settings/sombra.py:29,47–51`.
4. **Conferência e dono.** Comparar antes × obra pela chave diária e reconciliar as somas com o fechamento em memória, incluindo os arredondamentos da fatia e do mensal. Na classe 1, localizar os minutos que entraram na HE50. Na classe 2, fechar trabalhadas e intra por dia e banco por semana e fatia. Para a divergência que sobrar após conferir o contrato, passar os insumos do dia a `InsumosDoDono.dono(data)`. A L-099 encaminha CADASTRO e BATIDA ao admin e dá à ESTRUTURA o ramo que divergiu. A reconciliação e os donos efetivos seguem [nao verificado]. `app/ponto/motor_calculo_v2.py:3663–3712`, `app/ponto/services/fechamento.py:1069–1074,1100–1105,1125,1225`, `app/ponto/management/commands/e6_oraculo.py:98–110,182–195`, `app/docs/LEIS.md:122`.

## 03/12 16:36 · sessao b9b26622fddc · E4C-F5-82-FALTA · leitura · origem=Code

RESUMO: 5 classes | da obra: 3 | ambiente/pre-existente: 2 | proximo: c22 construtor

1. **`SeloEscritorUnicoTest` — da obra, 9 subtests.** A inclusão de `_CARTAO_NAO_INFORMADO` deslocou os nove sítios em uma linha. Como `CORPO` usa a linha na identidade de cada chamada, o censo reporta os mesmos escritores como novos. O teste passou na base `dc4b9867d3`. **Cura mínima:** atualizar as nove linhas de `CORPO` em `app/chamados/tests/e4b_c12_ast.py:18`. `app/chamados/models.py:26`, `app/chamados/models.py:212`, `app/chamados/tests/e4b_c12_ast.py:221`, `app/chamados/tests/test_e4b_c12_selo.py:32`.

2. **`BaseDaIdentidadeATodoSitioTest` — da obra, mesma causa.** A asserção sobre os sítios conhecidos passou. A seguinte recebeu os nove escritores em `outros`. O teste passou na base `dc4b9867d3`. **Cura mínima:** o mesmo ajuste em `CORPO`. Com as nove linhas corrigidas em memória, o verificador encontrou 55 sítios na porta e zero escritores adicionais. `app/chamados/tests/test_e4b_c12_base_sitio_mudou.py:54`, `app/chamados/tests/test_e4b_c12_base_sitio_mudou.py:57`, `app/chamados/tests/e4b_c12_verificar.py:138`, `app/chamados/tests/e4b_c12_ast.py:18`.

3. **`CatracaTurnoDoParTest` — da obra.** O `import re` deslocou a ocorrência B1 de `api_bater_ponto` da linha 719 para a 721. Foi a única divergência entre o censo e `LINHAS_REGISTRADAS` no SHA. Na base `dc4b9867d3`, o censo bateu com o registro. **Cura mínima:** trocar `[719]` por `[721]` nessa entrada de `app/core/tests/test_medida_turno_do_par.py:262`. `app/api/views.py:1`, `app/api/views.py:721`, `app/core/tests/test_medida_turno_do_par.py:565`.

4. **`SmokeCliqueAusenciaEfeitoTest` — ambiente/pre-existente.** O runner devolveu `Invalid InterceptionId.` enquanto aguardava o GET após o clique. A falha ocorreu na checagem de `motivo`, antes das asserções de efeito, chips e painel. O teste e o runner são idênticos aos da base. Qual requisição perdeu o ID e por quê [nao verificado]. **Cura mínima proposta:** relançar o smoke. Se repetir, identificar a requisição no tratamento de `Fetch.requestPaused` e tolerar apenas o cancelamento confirmado de recurso secundário, preservando a checagem do GET principal. `app/core/tests/test_smoke_clique_ausencia_efeito.py:168`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:176`, `app/core/tests/smoke_feriado_chromium.js:58`.

5. **`SmokeCliqueFeriadoViraTrabalhoTest` — ambiente/pre-existente.** O Node saiu com código 1 após `Chromium encerrou (0)`, antes da checagem do mutante. Nesse cenário, o runner recebe respostas HTMX sem `urlRecarga`. Por esse caminho, a promessa de interceptação fica sem `catch` e o `finally` chama `kill()` com `encerrando` falso. O teste e o runner são idênticos aos da base. O gatilho exato da saída [nao verificado]. **Cura mínima proposta:** tratar as promessas de interceptação também nesse caminho e marcar o encerramento antes do `kill()`, distinguindo a limpeza esperada de uma saída prematura. `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:561`, `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:764`, `app/core/tests/smoke_feriado_chromium.js:41`, `app/core/tests/smoke_feriado_chromium.js:58`, `app/core/tests/smoke_feriado_chromium.js:131`.

A reprodução na main `df390502d` fica **[nao verificado]** para as cinco classes.

## 03/12 16:33 · sessao 4084cfc8a266 · ABONO-X-SAIDA-ANTECIPADA · leitura · origem=Code

RESUMO: causa=a [nao verificado] | A sonda encontrou um par diferente do `(5, 5)` fixado pelo DIFF22 para a empresa 2 em 10/2026 (`compara_dia.py:10–17,52–55`, `sonda.err:1`) | proximo: medir o par no `obra_saida` da sombra atual (`lanca_sombra.sh:82–88`).

1. **De onde vieram as contagens?** O comentário de `CONTAGENS_DIFF22` aponta para `anexo_tri.md` e para os registros de `sombra.out:2–4,8–9,12–14,18–19`. O par registrado para empresa 2 em 10/2026 é `(5, 5)`. O identificador exato do DIFF, a base restaurada e a hora da medição estão [nao verificado]. (`compara_dia.py:10–17`)

   Nesta rodada, o cartório veio de `abono_dia1_obra.py`, com a árvore em `a558b47409f02b04fca7c3d0719c6e77584ac018`, no banco `sombra`, schema `juliani`, host `sombra_db`. O lançador usa a sombra já disponível, exige carimbo do dia com status `OK` e confere se os hashes do carimbo e da lavra se mantêm entre as duas coletas. A data e a hora do `--refazer`, os dumps restaurados e o uso de `--dump-agora` nesta rodada estão [nao verificado]. Para identificar a restauração, faltam `SOMBRA_REFEITA`, `SOMBRA_DUMP` e a linha que lista os nomes dos dumps. (`lanca_sombra.sh:11–18,25–35,53–54,62–88`, `app/config/settings/sombra.py:29,47–51`, `bin/sombra.sh:236–253,302–305`)

2. **Por que (a) fica como hipótese?** O relato do hash `09_10` da empresa 2 em 10/2026 e dos cinco casos fora aponta para o mesmo lote [nao verificado]. Para ligar essa mudança à falha, faltam os carimbos das duas medições e os pares `(id, dia)` do cartório histórico e do atual. A guarda confirma apenas que o tamanho dos conjuntos divergiu. Para testar **(b)**, compare o JSON bruto com os conjuntos deduplicados pelo comparador. Para testar **(c)**, compare o recorte do produtor com o do DIFF22 sobre a mesma base. As duas verificações dependem do JSON atual e do produtor ou registro histórico correspondente [nao verificado]. (`compara_dia.py:37–55`, `sonda.err:1`)

3. **Como medir?** Com `obra_saida` em memória, após a conferência de `lanca_sombra.sh:84`, rode o comando abaixo. Ele imprime só empresa, competência e o par de contagens, com a mesma deduplicação da guarda. A medição na sombra atual está [nao verificado]. (`lanca_sombra.sh:82–88`, `compara_dia.py:39–45,52–55`)

   ```bash
   printf '%s\n' "$obra_saida" | python3 -B -c '
   import json
   import sys

   linhas = [s.removeprefix("ABONO_DIA ") for s in sys.stdin if s.startswith("ABONO_DIA ")]
   if len(linhas) != 1:
       sys.exit("dump obra ausente ou duplicado [nao verificado]")
   dump = json.loads(linhas[0])
   if (dump["fase"], dump["banco"], dump["schema"]) != ("obra", "sombra", "juliani"):
       sys.exit("origem divergente [nao verificado]")
   for lote in dump["cartorio"]:
       candidatos = len(set(map(tuple, lote["candidatos"])))
       relavrados = len(set(map(tuple, lote["relavrados"])))
       print(lote["empresa"], lote["competencia"], (candidatos, relavrados))
   '
   ```

## 03/12 16:27 · sessao 6162396f2dcc · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: 197 mudancas | exportada tocada: nao | sem dono: 2 | proximo: PARADA do apply por HE50 e residuo mensal

As **197 mudanças de rubrica** atingem **153 pares colaborador–competência**, com **99 colaboradores distintos**. O mensal tem **461 mudanças de campo** em **177 pares**, com **113 colaboradores distintos**. Todos os pares com rubrica alterada também aparecem no mensal. **Colaborador–dia, inclusive por rubrica [nao verificado]**. O anexo traz valores por competência e não traz datas de turno. A unidade de “sem dono” no resumo é **classe de mudança**. `diff_frota/comparacao.json:63`, `:1773`, `:5467`.

**Exportada tocada: 0.** Os dois contadores, rubricas e mensal, são zero. Os 21 recortes empresa–competência estão marcados `entregue=false`. O estado das exportadas em produção [nao verificado]. `diff_frota/comparacao.json:5464–5658`.

### Impacto por rubrica

Cada célula mostra **pares colaborador–competência · delta em horas e minutos (horas decimais)**. Os minutos foram arredondados depois da soma. As duas contagens da última coluna são deduplicadas dentro de cada recorte. `diff_frota/comparacao.json:20`, `:63`, `:5467`.

| Competência | Empresa | 0243 · intrajornada | 8069 · faltas parciais | 0150 · HE50 | Pares rubrica / mensal |
|---|---:|---:|---:|---:|---:|
| 10/2026 | 1 | 1 · −2h00 (−2,00) | — | — | 1 / 1 |
| 10/2026 | 2 | 39 · −219h00 (−219,00) | 18 · +21h47 (+21,78) | — | 41 / 47 |
| 10/2026 | 3 | 9 · −48h30 (−48,50) | 1 · +0h16 (+0,27) | — | 9 / 11 |
| 10/2026 | 4 | 3 · −12h00 (−12,00) | — | — | 3 / 3 |
| **10/2026** | **Total** | **52 · −281h30 (−281,50)** | **19 · +22h03 (+22,05)** | — | **54 / 62** |
| 11/2026 | 1 | 1 · −13h00 (−13,00) | — | — | 1 / 1 |
| 11/2026 | 2 | 46 · −244h12 (−244,20) | 18 · +15h42 (+15,70) | 1 · +2h20 (+2,33) | 49 / 54 |
| 11/2026 | 3 | 8 · −49h20 (−49,33) | 2 · +2h28 (+2,47) | — | 9 / 10 |
| 11/2026 | 4 | 1 · −1h12 (−1,20) | 1 · +1h12 (+1,20) | — | 1 / 1 |
| **11/2026** | **Total** | **56 · −307h44 (−307,73)** | **21 · +19h22 (+19,37)** | **1 · +2h20 (+2,33)** | **60 / 66** |
| 12/2026 | 1 | 1 · −1h00 (−1,00) | 1 · +0h59 (+0,99) | — | 1 / 1 |
| 12/2026 | 2 | 28 · −92h00 (−92,00) | 10 · +5h11 (+5,18) | — | 30 / 39 |
| 12/2026 | 3 | 6 · −19h30 (−19,50) | — | — | 6 / 7 |
| 12/2026 | 4 | 2 · −3h00 (−3,00) | — | — | 2 / 2 |
| **12/2026** | **Total** | **37 · −115h30 (−115,50)** | **11 · +6h10 (+6,17)** | — | **39 / 49** |
| **Frota** | | **145 · −704h44 (−704,73)** | **51 · +47h35 (+47,59)** | **1 · +2h20 (+2,33)** | **153 / 177** |

As empresas 20, 21 e 29 têm zero pares e delta zero nas três competências. Os 145, 51 e 1 pares da frota correspondem a 93, 35 e 1 colaboradores distintos, respectivamente. `diff_frota/comparacao.json:4–18`, `:5467–5658`.

| Campo mensal | Pares | Delta |
|---|---:|---:|
| Intrajornada indenizada | 148 | −709h44 (−709,73 h) |
| Horas trabalhadas | 174 | −763h50 (−763,84 h) |
| Saldo de banco de horas | 70 | −172h30 (−172,50 h) |
| Atraso | 42 | +29h52 (+29,86 h) |
| Saída antecipada | 25 | +18h22 (+18,36 h) |
| Horas extras totais / HE50 | 1 em cada campo, mesmo par | +2h20 (+2,33 h) em cada campo |

Fonte dos campos mensais: `diff_frota/comparacao.json:1643–1772`.

### Regra, dono e alcance

- **0243 e redução da jornada líquida.** A L-031 explica a classe. Em dia de trabalho com turno fechado, duas batidas de borda e pausa cadastrada, `intervalo_indenizavel=False` deduz a pausa e zera a indenização daquele período. O intervalo indenizável ou batido curto segue o cálculo do suprimido. Menos horas líquidas também podem reduzir o banco. A elegibilidade de cada dia [nao verificado]. No cruzamento, os 148 pares com queda de intra no mensal incluem os 145 da 0243 e três pares de `col868`. O motivo da diferença de cobertura [nao verificado]. `app/docs/LEIS.md:79–80`, `app/docs/BACKLOG.md:2767`, `app/ponto/motor_calculo_v2.py:2028–2080`, `:3011–3041`, `:3491–3515`, `:3680–3712`, `diff_frota/comparacao.json:63`, `:1773`.
- **8069.** É um efeito indireto compatível com a L-093. Menos tempo trabalhado eleva o teto `previsto − trabalhado`, o que pode aumentar o desconto de pontualidade que já existia antes do teto. Nos **51 pares**, o aumento da rubrica bate com a soma dos deltas de atraso e saída antecipada e cabe na redução mensal de trabalhadas. O teto aplicado em cada dia [nao verificado]. `app/docs/LEIS.md:111`, `app/ponto/motor_calculo_v2.py:1113–1138`, `app/folha/export.py:400–416`, `diff_frota/comparacao.json:63`, `:1773`.
- **SEM DONO 1 — HE50 nova.** `col1023`, empresa 2, 11/2026, ganha **+2h20 (+2,33 h)** na 0150 e perde **−4h43 (−4,72 h)** de trabalhadas. A pausa pré-assinalada em si não gera HE pela L-031. O motor também recalcula o limite de HE quando cai o suprimido indenizado. O dia e a origem do excedente [nao verificado]. Abrir pela L-099 com o cálculo de HE por dia e os limites antes/depois. `diff_frota/comparacao.json:1228`, `:4426`, `:4442`, `app/docs/LEIS.md:79`, `:122`, `app/ponto/motor_calculo_v2.py:1960–1998`, `:3093–3112`.
- **SEM DONO 2 — resíduo de trabalhadas e banco.** **28 pares** perdem **−56h41 (−56,69 h)** de trabalhadas sem delta de intra no mensal. `col504` concentra **−41h00 (−41,00 h)** em três competências, também refletidas no banco. Há ainda **15 pares** em que as duas quedas têm magnitudes diferentes, **2** em que só a intra cai e **1** com banco isolado. O contrato usa a duração cadastrada para deduzir a pausa e o mínimo para calcular o suprimido, então a igualdade dos deltas mensais não é exigida. Atribuir o resíduo por dia a **ESTRUTURA, CADASTRO ou BATIDA** requer os insumos diários da L-099 [nao verificado]. `diff_frota/comparacao.json:1773`, `:2266`, `:3474`, `:4842`, `app/ponto/motor_calculo_v2.py:2000–2026`, `:2062–2079`, `app/ponto/management/commands/e6_oraculo.py:53–70`, `:98–110`.

**Batida fabricada e efeito fora da pausa.** O ramo lido exige as duas batidas reais nas bordas do turno, recorta a pausa cadastrada à janela efetiva e grava o desconto no objeto de cálculo. A pausa livre lança minutos sem criar uma janela. A criação, alteração ou reatribuição de batidas na frota [nao verificado]. A 8069 mostra efeito financeiro nas pontas do turno, compatível com o teto da L-093. A HE50 nova e o resíduo mensal são os sinais pendentes. Alteração efetiva de minutos fora da pausa [nao verificado]. `app/ponto/motor_calculo_v2.py:2028–2091`, `:2130–2138`, `:2511–2518`, `diff_frota/comparacao.json:14–18`, `:1228`, `:1773`.

**Próximo passo.** Manter o apply parado enquanto se apuram as duas classes, depois preparar a reversão com SHA antes do apply autorizado. Outubro integra a medição, e o contrato V2 registra 09/10 só para Pauta DP. O `stamp_sha256` identifica o carimbo informado no anexo. Snapshot de reversão e carimbo conferido de forma independente [nao verificado]. `app/docs/BACKLOG.md:1962`, `:2767`, `.claude/skills/dinheiro-e-exportacao/SKILL.md:20–24`, `diff_frota/comparacao.json:5659–5665`.

## 03/12 16:27 · sessao 1b05f4df9e83 · RAMO2-HERANCA-VAO · leitura · origem=Code

RESUMO: parte 2 | 8 ids 13 linhas com delta | exportada tocada: nao | proximo: juntar as 3 partes

Os 13 deltas vêm do diff reproduzido em `r.md`, com as classes A/B/C preservadas. A sonda detalha 11 desses deltas nas competências correspondentes. Para 297 e 446, ela traz 11/2026, enquanto os deltas do diff são de 10/2026 e 12/2026, respectivamente. [r.md:3–17, anexo] [saida_p2.txt:1–8,15, anexo]

**Exportação.** Nas seis combinações consultadas, empresas 2 e 3 × competências 10, 11 e 12/2026, `ExportacaoDominio = 0`, `competencia_entregue = false` e `exportada_tocada = false` antes e depois. Nenhuma combinação consultada acionou os três indicadores. A coluna **Exportada** reflete esse recorte. O vínculo de cada ID com a empresa está [nao verificado]. [saida_p2.txt:1–15, anexo] [app/folha/export.py:685–699]

Na cópia, o item (c) está em [CORTES.md:654](/home/ronald/codex_ws/848b71c763f557cdb0b2801b80a3b81ca4c46556/app/docs/CORTES.md:654). A remoção do filtro entrega as batidas da borda ao motor. As anomalias são registradas no pareamento, antes do recorte pelo dia da jornada. [app/ponto/services/fechamento.py:389–399,1260–1266] [app/ponto/motor_calculo_v2.py:2522–2533,2651–2654]

| ID colab | Competência | Empresa | Rubrica | Antes | Depois | Delta | Classe | Motivo pela regra | Exportada |
|---:|:---:|---|---|---:|---:|---|:---:|---|---|
| 297 | 10/2026 | [nao verificado] | `horas_reflexo_dsr` | 0,8367 h | 0,6529 h | ≈ −0 h 11 min (−0,1838 h) | A | A semana das extras e o divisor usam o dia publicado da jornada. Semana e contribuição exata em outubro [nao verificado]. [r.md:7, anexo] [saida_p2.txt:5, anexo] [app/ponto/motor_calculo_v2.py:2850–2874] | Não no recorte | [nao verificado]
| 82 | 11/2026 | [nao verificado] | `horas_extras` | 8,18 h | 15,29 h | ≈ +7 h 07 min (+7,11 h) | C | Com a borda no pareamento, o turno de 20/11 fechou às 15:30 no próprio dia. A folga promovida gerou 426,55 min de dobra, somados ao total. [r.md:8, anexo] [saida_p2.txt:1, anexo] [app/ponto/services/fechamento.py:1121–1128] | Não no recorte |
| 82 | 11/2026 | [nao verificado] | `horas_extras_100` | 6,96 h | 14,07 h | ≈ +7 h 07 min (+7,11 h) | C | A dobra da folga promovida de 20/11 também entra nas extras de 100%. [r.md:8, anexo] [saida_p2.txt:1, anexo] [app/ponto/services/fechamento.py:1121–1127] | Não no recorte |
| 82 | 11/2026 | [nao verificado] | `horas_extras_100_feriado` | 6,96 h | 14,07 h | ≈ +7 h 07 min (+7,11 h) | C | A mesma dobra entra na rubrica de 100% de feriado. [r.md:8, anexo] [saida_p2.txt:1, anexo] [app/ponto/services/fechamento.py:1121–1126] | Não no recorte |
| 82 | 11/2026 | [nao verificado] | `inconsistencias` | 3 | 2 | −1 ocorrência | B | A saída de 20/11 às 15:30 fechou a entrada das 06:57 e eliminou a anomalia de entrada sem saída. [r.md:9, anexo] [saida_p2.txt:1, anexo] | Não no recorte |
| 114 | 11/2026 | [nao verificado] | `inconsistencias` | 8 | 7 | −1 ocorrência | B | Em 21/11, a batida das 19:09 passou a fechar o par iniciado às 09:58. O par foi recortado e a anomalia de entrada sem saída desapareceu. [r.md:10, anexo] [saida_p2.txt:2, anexo] | Não no recorte | [nao verificado]
| 215 | 11/2026 | [nao verificado] | `horas_saida_antecipada` | 0 h | 1,05 h | +1 h 03 min (+1,05 h) | C | O par normal de 20/11 fechou às 18:01, com marco às 20:00. O teto reduziu a antecipada de 118,83 para 63,29 min, gravados como 1,05 h. [r.md:11, anexo] [saida_p2.txt:3, anexo] [app/ponto/services/fechamento.py:1162] | Não no recorte |
| 215 | 11/2026 | [nao verificado] | `inconsistencias` | 3 | 2 | −1 ocorrência | B | A saída das 18:01 fechou a entrada de 20/11 às 11:04 e eliminou a anomalia. [r.md:12, anexo] [saida_p2.txt:3, anexo] | Não no recorte |
| 215 | 11/2026 | [nao verificado] | `turnos_abertos` | 3 | 2 | −1 turno | C | O mesmo par normal de 20/11 passou de aberto a fechado dentro da competência. [r.md:13, anexo] [saida_p2.txt:3, anexo] [app/ponto/motor_calculo_v2.py:374–375] | Não no recorte | [nao verificado]
| 278 | 11/2026 | [nao verificado] | `inconsistencias` | 1 | 0 | −1 ocorrência | B | Em 21/11, a batida das 15:45 passou a fechar o par iniciado às 08:03. O par foi recortado e a anomalia desapareceu. [r.md:14, anexo] [saida_p2.txt:4, anexo] | Não no recorte | [nao verificado]
| 468 | 11/2026 | [nao verificado] | `inconsistencias` | 5 | 3 | −2 ocorrências | B | Em 21/11, as batidas das 17:15 e das 18:00 passaram de duas entradas sem saída a um par fechado, recortado da competência. [r.md:15, anexo] [saida_p2.txt:7, anexo] | Não no recorte |
| 922 | 11/2026 | [nao verificado] | `horas_reflexo_dsr` | 0 h | 5,4463 h | ≈ +5 h 27 min (+5,4463 h) | A | A apuração semanal lê o dia publicado. A sonda mostra o par de 26/10 às 07:00 herdando 25/10 dos dois lados, com vão de cerca de 3 h 40 min. A contribuição exata por semana está [nao verificado]. [r.md:16, anexo] [saida_p2.txt:8, anexo] [app/ponto/motor_calculo_v2.py:2590–2629,2850–2874] | Não no recorte | [nao verificado]
| 446 | 12/2026 | [nao verificado] | `inconsistencias` | 1 | 2 | +1 ocorrência | B | O diff registra uma anomalia líquida a mais, classificada como pareamento de borda. Dia e motivo em dezembro [nao verificado]. [r.md:17,19, anexo] [saida_p2.txt:6, anexo] | Não no recorte |

## 03/12 16:26 · sessao 5b4ba9f9927e · RAMO2-HERANCA-VAO · leitura · origem=Code

RESUMO: parte 3 | 8 ids 13 linhas com delta | exportada tocada: nao | proximo: juntar as 3 partes

Os valores e as classes vêm de `dono_frota3/r.md:7–17`. A sonda detalha o pareamento dos oito IDs em **12/2026**. Os motivos específicos dos deltas de **10/2026** e **11/2026** que a sonda não mostra estão marcados abaixo. [saida_p3.txt:1–8,15]

O item (c) está em `app/docs/CORTES.md:654` nesta cópia. A remoção do filtro deixa as batidas da borda chegarem ao motor. O motor registra as anomalias no pareamento, antes de aplicar a herança e recortar os períodos pelo dia da jornada. [app/ponto/services/fechamento.py:389–399,1260–1266] [app/ponto/motor_calculo_v2.py:2526–2533,2590–2629,2651–2654]

| ID colab | Competência | Empresa | Rubrica | Antes | Depois | Delta | Classe | Motivo pela regra | Exportada |
|---:|:---:|:---|---|---:|---:|---|:---:|---|:---:|
| 297 | 10/2026 | [nao verificado] | `horas_reflexo_dsr` | 0,8367 h | 0,6529 h | −0 h 11,028 min (−0,1838 h) | A | A herança usa o dia publicado da jornada para atribuir as extras à semana e contar os dias trabalhados no divisor. Semana e pares do delta [nao verificado]. [dono_frota3/r.md:7] [app/ponto/motor_calculo_v2.py:2850–2874,3679–3695] | não* | [nao verificado]
| 82 | 11/2026 | [nao verificado] | `horas_extras` | 8,18 h | 15,29 h | +7 h 6,6 min (+7,11 h) | C | O acréscimo coincide com o das duas rubricas de 100%, como na propagação da dobra de feriado ao total. Par, dia publicado e ramo da dobra [nao verificado]. [dono_frota3/r.md:8] [app/ponto/services/fechamento.py:1109–1128] | não* | [nao verificado]
| 82 | 11/2026 | [nao verificado] | `horas_extras_100` | 6,96 h | 14,07 h | +7 h 6,6 min (+7,11 h) | C | A dobra de feriado pode entrar nos 100% pelo período normal ou pela promoção da folga trabalhada. Origem do delta e vínculo com a remoção do filtro [nao verificado]. [dono_frota3/r.md:8] [app/ponto/services/fechamento.py:1112–1128] | não* |
| 82 | 11/2026 | [nao verificado] | `horas_extras_100_feriado` | 6,96 h | 14,07 h | +7 h 6,6 min (+7,11 h) | C | O acréscimo é compatível com a dobra de feriado. Par, dia publicado e caminho da dobra após a remoção do filtro [nao verificado]. [dono_frota3/r.md:8] [app/ponto/services/fechamento.py:1113–1128] | não* | [nao verificado]
| 82 | 11/2026 | [nao verificado] | `inconsistencias` | 3 | 2 | −1 ocorrência | B | Pareamento da borda, com uma anomalia líquida a menos. Ocorrência e motivo [nao verificado]. [dono_frota3/r.md:9,19] | não* |
| 114 | 11/2026 | [nao verificado] | `inconsistencias` | 8 | 7 | −1 ocorrência | B | Pareamento da borda, com uma anomalia líquida a menos. Dia e motivo [nao verificado]. [dono_frota3/r.md:10,19] | não* |
| 215 | 11/2026 | [nao verificado] | `horas_saida_antecipada` | 0 h | 1,05 h | +1 h 03 min (+1,05 h) | C | A rubrica soma antecipadas dos períodos normais. Par, marco de saída e valores antes e depois do teto que explicariam o delta [nao verificado]. [dono_frota3/r.md:11] [app/ponto/motor_calculo_v2.py:352–361,1150–1158] | não* |
| 215 | 11/2026 | [nao verificado] | `inconsistencias` | 3 | 2 | −1 ocorrência | B | Pareamento da borda, com uma anomalia líquida a menos. Se foi a mesma ocorrência da queda em `turnos_abertos` [nao verificado]. [dono_frota3/r.md:12,19] | não* |
| 215 | 11/2026 | [nao verificado] | `turnos_abertos` | 3 | 2 | −1 turno | C | O contador soma períodos normais abertos. Se o par ganhou saída, foi recortado ou passou a folga trabalhada [nao verificado]. [dono_frota3/r.md:13] [app/ponto/motor_calculo_v2.py:374–375,2651–2654,2690–2716] | não* | [nao verificado]
| 278 | 11/2026 | [nao verificado] | `inconsistencias` | 1 | 0 | −1 ocorrência | B | Pareamento da borda, com uma anomalia líquida a menos. Dia e motivo [nao verificado]. [dono_frota3/r.md:14,19] | não* |
| 468 | 11/2026 | [nao verificado] | `inconsistencias` | 5 | 3 | −2 ocorrências | B | Pareamento da borda, com duas anomalias líquidas a menos. Dias e motivos [nao verificado]. [dono_frota3/r.md:15,19] | não* |
| 922 | 11/2026 | [nao verificado] | `horas_reflexo_dsr` | 0 h | 5,4463 h | +5 h 26,778 min (+5,4463 h) | A | A herança usa o dia publicado da jornada para atribuir as extras à semana e contar os dias trabalhados no divisor. Semana e par que geraram o valor [nao verificado]. [dono_frota3/r.md:16] [app/ponto/motor_calculo_v2.py:2850–2874,3679–3695] | não* | [nao verificado]
| 446 | 12/2026 | [nao verificado] | `inconsistencias` | 1 | 2 | +1 ocorrência | B | Sem o filtro, as batidas de 20/11 chegaram ao pareamento. A entrada de 13h ficou sem saída e gerou uma anomalia antes do recorte. A anomalia de 02/12 aparece nos dois lados. [dono_frota3/r.md:17] [saida_p3.txt:6] [app/ponto/adaptador_motor.py:37–43] | não* |

\* **Exportação nas combinações fornecidas.** Para as empresas **2 e 3**, em **10, 11 e 12/2026**, os dois lados têm `ExportacaoDominio = 0`, `competencia_entregue = false` e `exportada_tocada = false`. Nenhuma das seis combinações medidas aciona qualquer dos três critérios. O vínculo de cada ID com a respectiva empresa está [nao verificado]. [saida_p3.txt:1–15]

## 03/12 16:26 · sessao e0430d6386f8 · RESOLVER-PASSA-NA-FRENTE · construtor · origem=Code

RESUMO — O dublê de `BaseE4b` agora aceita `carga=None` e preserva `dict.fromkeys(datas, sim)`. O selo sem banco passou de rc 1 para rc 0 e voltou a rc 1 com a assinatura antiga. `app/chamados/tests/test_e4_backfill.py:36`, `app/chamados/tests/test_e3_degrau_dono_e_porta.py:705`, `app/chamados/tests/e3_degrau_mutantes.py:183`.

**Censo dos dublês**

O `git grep -n -w resolver_dia_oferecido_nas_datas -- '*.py'` localizou as substituições. O dublê curado foi `_juiz`, instalado por `BaseE4b.setUp` para a chamada que passa `carga=self`. `app/chamados/tests/test_e4_backfill.py:36`, `app/chamados/tests/test_e4_backfill.py:74`, `app/chamados/services/tarefa_do_dia.py:766`, `app/colaboradores/services/calendario.py:158`.

- Dublês com `carga` explícita na base — `app/chamados/tests/test_e3_bloqueantes.py:69`, `app/chamados/tests/test_e3_leitores_c17_chamadores.py:66`, `app/chamados/tests/test_o261e_f5b_juiz_porta.py:213`, `app/chamados/tests/test_o261e_f5b_juiz_porta.py:291`, `app/chamados/tests/test_o261e_f5b_juiz_porta.py:319`, `app/chamados/tests/test_o66_furo_sem_canal.py:33`, `app/chamados/tests/test_o66_furo_sem_canal.py:42`, `app/escala/tests/test_f3_beco1_folga_na_lista.py:64`.
- Dublês com `carga` explícita em folha e ponto — `app/folha/tests/test_haiku_fora_da_folha.py:99`, `app/folha/tests/test_haiku_fora_da_folha.py:112`, `app/folha/tests/test_haiku_fora_da_folha.py:123`, `app/folha/tests/test_haiku_fora_da_folha.py:409`, `app/folha/tests/test_haiku_fora_da_folha.py:416`, `app/ponto/tests/test_o320_pauta_dos_discordantes.py:72`, `app/ponto/tests/test_o320_pauta_dos_discordantes.py:86`, `app/ponto/tests/test_o320_pauta_dos_discordantes.py:247`.
- Dublês variádicos da base que já aceitam a chamada — `app/chamados/tests/test_e3_degrau_dono_e_porta.py:867`, `app/chamados/tests/test_e3_r3_c7_sem_banco.py:239`, `app/chamados/tests/test_e3_tarefa_admin_sem_banco.py:98`, `app/chamados/tests/test_e4c_f5_voltaA_lotes.py:227`, `app/chamados/tests/test_e4c_f5_voltaB_sitios.py:270`, `app/chamados/tests/test_o261_vigia_fio.py:593`, `app/chamados/tests/test_o261e_f5_alcance.py:35`, `app/escala/tests/test_classe_d_c5_por_dia.py:44`.
- Substituições com `Mock` — `app/chamados/tests/test_e3_degrau_dono_e_porta.py:625`, `app/chamados/tests/test_e3_r3_c5_sem_banco.py:342`, `app/chamados/tests/test_e3_r3_c5_sem_banco.py:373`.

**Execuções locais**

| Recorte | Antes | Depois | Evidência |
|---|---:|---:|---|
| `RelogioEDesconhecimentoLU3` | rc 1 | rc 0 | 11 testes. O RED foi uma falha de asserção pela ausência de `carga`. `app/chamados/tests/test_e3_degrau_dono_e_porta.py:710` |
| `test_e4b_c4v11_memoria` | rc 0 | rc 0 | 2 testes. `app/chamados/tests/test_e4b_c4v11_memoria.py:48` |
| `test_e3_degrau_dono_e_porta` inteiro junto com `test_e4b_c4v11_memoria` | rc 1 | rc 1 | 77 testes, com o mesmo erro de importação de `django.utils` nas duas rodadas. `app/chamados/tests/test_e3_degrau_dono_e_porta.py:281`, `app/chamados/juizes.py:8` |

RC antes/depois dos módulos ORM [nao verificado]. O comando para a sessão cobre os quatro módulos que usam `BaseE4b` e o módulo do selo alterado. `app/chamados/tests/test_e4_backfill.py:117`, `app/chamados/tests/test_e4_passivo.py:31`, `app/chamados/tests/test_e4b_c4_orm.py:192`, `app/chamados/tests/test_f5_v7_guarda_sob_trava.py:518`, `app/chamados/tests/test_e3_degrau_dono_e_porta.py:693`, `bin/suite.sh:26`.

```bash
bin/suite.sh --dir /home/ronald/wt-codex-resolver-passa-na-frente-130357 \
  --only "chamados.tests.test_e4_backfill chamados.tests.test_e4_passivo chamados.tests.test_e4b_c4_orm chamados.tests.test_f5_v7_guarda_sob_trava chamados.tests.test_e3_degrau_dono_e_porta"
```

`duble_e4_sem_carga` remove `carga=None`, restaura a assinatura anterior e derruba o selo com rc 1, uma falha de asserção e zero erros. O mutante anterior `duble_e4_sem_agora` também deu rc 1 com a âncora atualizada. `app/chamados/tests/e3_degrau_mutantes.py:180`, `app/chamados/tests/test_e3_degrau_dono_e_porta.py:709`.

```json MUTANTES
[
  {
    "id": "duble_e4_sem_carga",
    "arquivo": "app/chamados/tests/test_e4_backfill.py",
    "ancora": "lambda _colab, datas, *, agora=None, carga=None:",
    "troca": "lambda _colab, datas, *, agora=None:"
  }
]
```

## 03/12 16:26 · sessao d126570c73f5 · RAMO2-HERANCA-VAO · leitura · origem=Code

RESUMO: parte 1 | 8 ids 1 linhas com delta | exportada tocada: nao | proximo: juntar as 3 partes

Os oito registros por ID em `saida_p1.txt` são de **10/2026**. Cruzando por ID e competência, só **297** tem delta no `dono_frota3/r.md`. Os outros 12 deltas do comparativo são de 11/2026 e 12/2026. [saida_p1.txt:1–8 e 15] [dono_frota3/r.md:3 e 7–17]

| ID colab | Competência | Empresa | Rubrica | Antes | Depois | Delta | Classe | Motivo pela regra | Exportada |
|---:|---|---|---|---:|---:|---|:---:|---|---|
| 297 | 10/2026 | [nao verificado] | `horas_reflexo_dsr` | 0,8367 h | 0,6529 h | −0 h 11 min (arred.) / −0,1838 h | A | O item (c) remove o filtro de borda, permitindo que a cauda do feriado chegue ao motor. O DSR usa o dia publicado da jornada para agrupar as extras por semana e contar os dias trabalhados. A sonda mostra os mesmos pares e dias publicados nos dois lados e nenhum par retido no filtro. O vínculo causal entre a remoção do filtro e este delta, assim como a semana e a parcela exata, fica [nao verificado]. [saida_p1.txt:5] [dono_frota3/r.md:7] [CORTES.md:654] [motor_calculo_v2.py:2853–2874] | Não nas empresas consultadas. [saida_p1.txt:9 e 12] | [nao verificado]

Em **10/2026**, as empresas **2 e 3** registram `ExportacaoDominio = 0`, `competencia_entregue = false` e `exportada_tocada = false` antes e depois. Nenhuma linha de exportação fornecida aciona qualquer dos três critérios. A empresa do ID 297 fica [nao verificado]. [saida_p1.txt:5 e 9–14]

Na cópia, o item (c) está em [CORTES.md:654](/home/ronald/codex_ws/848b71c763f557cdb0b2801b80a3b81ca4c46556/app/docs/CORTES.md:654).

## 03/12 16:24 · sessao 20bf1939147e · TELA-VOLTA-AO-CONTEXTO · censo · origem=Code

RESUMO: 75 views no censo r1, 70 com perda de contexto. A c1 migra 12 para `resposta_acao`, cobre as 11 com validação insuficiente e deixa 58 pendentes. Conferência das âncoras na cópia: 0 referências divergentes. `app/docs/RELATO.md:287` · `app/core/respostas.py:63` · `app/ponto/views.py:3596`

# Brief de construtor — TELA-VOLTA-AO-CONTEXTO

O censo r1 cobre **75 views e 76 rotas**. Criar e editar calendário de folgas chamam a mesma função. Nos corpos das views e nas respostas delegadas, **59** têm ao menos um redirect HTTP e **16** devolvem fragmento, render ou JSON sem redirect próprio. A contagem inclui as guardas explícitas das views. A autenticação dos decoradores segue seu próprio contrato. O r1 encontrou a ida para **71 das 75**. Os quatro emissores pendentes estão marcados nas tabelas. A identidade Git da cópia com `7fdaec9a3`, os fluxos em execução e o uso em produção ficam [nao verificado]. `app/escala/urls.py:37` · `app/escala/urls.py:38` · `app/chamados/views_cobrar.py:145` · `app/core/portas_da_tela.py:103` · `app/docs/RELATO.md:287`

Este é o conteúdo de `r.md` para o wrapper. As contagens são as do r1. O segmento nominal de um arquivo de teste aparece como `*` nas referências, com as linhas conferidas no arquivo correspondente. O parser em memória aceitou `perguntas de lei: nenhuma` com o rodapé em duas linhas. A forma `- nenhuma` entra na lista de perguntas e é recusada, assim como a prosa na mesma linha do rótulo no rodapé original. `bin/codex_pergunta.sh:988` · `bin/codex_pergunta.sh:999` · `bin/disjuntor.py:2447` · `bin/disjuntor.py:2462` · `bin/disjuntor.py:2465` · `bin/disjuntor.py:2495` · `app/ponto/tests/test_*_feriado_pela_tela.py:271`

## CENSO
leitores:
- `app/chamados/views.py:359` — Detalhe local. `app/templates/chamados/detalhe_local.html:136`
- `app/chamados/views.py:667` — Fio completo. `app/templates/chamados/painel_gestao.html:490`
- `app/chamados/views.py:877` — Modal do fio. `app/templates/chamados/painel_gestao.html:528`
- `app/chamados/views.py:1295` — Conferir data. `app/templates/chamados/partials/modal_fio.html:175`
- `app/chamados/views.py:1375` — Reabrir disputa. `app/templates/chamados/detalhe_local.html:320`
- `app/chamados/views_disputa_admin.py:63` — Encerrar disputa. `app/templates/chamados/disputa_admin.html:16`
- `app/chamados/views_cobrar.py:145` — Validar inline. `app/templates/chamados/partials/_lista_chamados.html:82`
- `app/chamados/views_cobrar.py:250` — Validar lote. `app/templates/core/_copiloto.html:247`
- `app/chamados/views_cobrar.py:324` — Cobrar dia. `app/templates/ponto/partials/_veredito_dia.html:25`
- `app/chamados/views_cobrar.py:390` — Validar lote da prévia. `app/templates/chamados/partials/_lote_preview.html:21`
- `app/chamados/views_regularizacao.py:42` — Criar lote. `app/templates/chamados/regularizacao_painel.html:14`
- `app/chamados/views_regularizacao.py:74` — Adicionar item. `app/templates/chamados/regularizacao_editar.html:45`
- `app/chamados/views_regularizacao.py:137` — Remover item. `app/templates/chamados/regularizacao_editar.html:30`
- `app/chamados/views_regularizacao.py:154` — Enviar lote. `app/templates/chamados/regularizacao_editar.html:63`
- `app/colaboradores/views.py:218` — Vincular folga. `app/templates/colaboradores/partials/painel_vinculo.html:191`
- `app/colaboradores/views.py:328` — Vincular posto. `app/templates/colaboradores/partials/painel_vinculo.html:112`
- `app/colaboradores/views.py:398` — Vincular escala. `app/templates/colaboradores/partials/painel_vinculo.html:136`
- `app/colaboradores/views.py:2338` — Criar bloco. `app/templates/colaboradores/partials/agenda_edit_dia.html:176`
- `app/colaboradores/views.py:2392` — Apagar bloco. `app/templates/colaboradores/partials/agenda_edit_dia.html:200`
- `app/colaboradores/views.py:2417` — Enviar agenda. `app/templates/colaboradores/partials/agenda_modal.html:204`
- `app/colaboradores/views.py:3025` — Regularizar. `app/templates/colaboradores/partials/_form_regularizar.html:2` · `app/colaboradores/views.py:2643`
- `app/ponto/views.py:515` — Decidir HE. `app/templates/ponto/gestao_he.html:260`
- `app/ponto/views.py:565` — Ciência ou recusa de HE em lote. `app/templates/ponto/gestao_he.html:72`
- `app/ponto/views.py:744` — Autorizar HE do período. `app/templates/ponto/gestao_he_periodo_previa.html:79`
- `app/ponto/views.py:1258` — Recalcular fechamento. `app/templates/ponto/fechamento.html:87`
- `app/ponto/views.py:1289` — Aprovar fechamento em lote. `app/templates/ponto/fechamento.html:143`
- `app/ponto/views.py:1415` — Reavaliar vazios. `app/templates/ponto/fechamento.html:76`
- `app/ponto/views.py:1466` — Reabrir colaborador. `app/templates/ponto/_fech_linha.html:55`
- `app/ponto/views.py:1493` — Aprovar colaborador. `app/templates/ponto/partials/painel_fechamento.html:86`
- `app/ponto/views.py:1552` — Reabrir competência. `app/templates/ponto/fechamento.html:223` · `app/ponto/views.py:1133`
- `app/ponto/views.py:1795` — Aprovar justificativas em lote. `app/templates/ponto/fila_justificativas.html:176`
- `app/ponto/views.py:1891` — Rejeitar justificativas em lote. `app/templates/ponto/fila_justificativas.html:188`
- `app/ponto/views.py:1943` — Aprovar justificativa. `app/templates/ponto/partials/painel_justificativa.html:51`
- `app/ponto/views.py:1955` — Rejeitar justificativa. `app/templates/ponto/partials/painel_justificativa.html:58` · `app/ponto/views.py:1732`
- `app/ponto/views.py:3289` — Materializar saída. `app/templates/ponto/materializar_saida_retroativa.html:38`
- `app/ponto/views.py:2169` — Anexar documento. `app/templates/ponto/partials/painel_ausencia.html:90`
- `app/ponto/views.py:2384` — Aprovar ausências em lote. `app/templates/ponto/ausencias.html:308`
- `app/ponto/views.py:2425` — Rejeitar ausências em lote. `app/templates/ponto/ausencias.html:321`
- `app/ponto/views.py:2461` — Cancelar ausências em lote. `app/templates/ponto/ausencias.html:278`
- `app/ponto/views.py:2505` — Lançar ausência. `app/templates/ponto/lancar_ausencia.html:12`
- `app/ponto/views.py:2744` — Reverter rejeição. `app/templates/ponto/partials/painel_ausencia.html:294`
- `app/ponto/views.py:2774` — Aprovar ausência. `app/templates/ponto/partials/painel_ausencia.html:323`
- `app/ponto/views.py:2840` — Editar período parcial. `app/templates/ponto/partials/painel_ausencia.html:311`
- `app/ponto/views.py:2858` — Rejeitar ausência. `app/templates/ponto/partials/painel_ausencia.html:344`
- `app/ponto/views.py:2901` — Cancelar ausência individual. Rota em `app/ponto/urls.py:77`. Emissor [nao verificado].
- `app/ponto/views.py:2934` — Editar ausência. `app/templates/ponto/partials/painel_ausencia.html:148` · `app/ponto/views.py:2216`
- `app/ponto/views.py:3220` — Designar cobertura. `app/templates/core/painel_operacional.html:410`
- `app/ponto/views.py:3443` — Inverter batida. `app/templates/colaboradores/partials/_calendario_grade.html:134` · `app/templates/ponto/flip_fila.html:16`
- `app/ponto/views.py:3457` — Retratar. `app/templates/colaboradores/partials/_calendario_grade.html:134`
- `app/ponto/views.py:3469` — Desfazer retratação. `app/templates/colaboradores/partials/_calendario_grade.html:134`
- `app/ponto/views.py:3482` — Decidir par-relâmpago. `app/templates/escala/cadastro_x_realidade.html:35`
- `app/ponto/views.py:3521` — Resolver dia ou lote. `app/templates/ponto/partials/_veredito_dia.html:17` · `app/templates/ponto/partials/_veredito_lote_barra.html:2`
- `app/ponto/views.py:3596` — Feriado vira trabalho. `app/templates/ponto/partials/_feriado_vira_trabalho.html:7`
- `app/escala/views.py:259` — Desvincular colaborador. Rota em `app/escala/urls.py:33`. Emissor [nao verificado].
- `app/escala/views.py:319` — Criar ou editar calendário. `app/templates/escala/folga_calendario_editar.html:9`
- `app/escala/views.py:379` — Aplicar calendário ao tipo. Rota em `app/escala/urls.py:39`. Emissor [nao verificado].
- `app/escala/views.py:459` — Corroborar régua. `app/templates/escala/cadastro_x_realidade.html:31`
- `app/escala/views.py:466` — Realocar régua. `app/templates/escala/cadastro_x_realidade.html:31`
- `app/escala/views.py:479` — Aplicar proposta. `app/templates/escala/cadastro_x_realidade.html:51`
- `app/escala/views_plano_folgas.py:103` — Alterar célula. `app/templates/escala/plano_folgas.html:147`
- `app/escala/views_plano_folgas.py:161` — Aplicar lote. `app/templates/escala/plano_folgas.html:203`
- `app/ferias/views.py:132` — Criar período. `app/templates/ferias/_secao_colab.html:6`
- `app/ferias/views.py:288` — Agendar. `app/templates/ferias/_secao_colab.html:60`
- `app/ferias/views.py:348` — Cancelar agendamento. `app/templates/ferias/_secao_colab.html:160`
- `app/ferias/views.py:371` — Cancelar admin. `app/templates/ferias/_secao_colab.html:162`
- `app/ferias/views.py:420` — Corrigir concluída. `app/templates/ferias/_secao_colab.html:166`
- `app/ferias/views.py:470` — Corrigir datas. `app/templates/ferias/_secao_colab.html:146`
- `app/ferias/views.py:574` — Cancelar em massa. `app/templates/ferias/cancelar_admin_massa.html:27`
- `app/ferias/views.py:638` — Agendar lote. `app/templates/ferias/agendar_lote.html:27`
- `app/ferias/views.py:707` — Editar agendamento. `app/templates/ferias/_secao_colab.html:130`
- `app/ferias/views.py:794` — Avaliar solicitação. `app/templates/ferias/solicitacoes.html:26`
- `app/ferias/views.py:883` — Editar período. Rota em `app/ferias/urls.py:23`. Emissor [nao verificado].
- `app/ferias/views.py:914` — Excluir período. `app/templates/ferias/_secao_colab.html:101`
- `app/ferias/views.py:937` — Enviar para aceite. `app/templates/ferias/_secao_colab.html:125`
- `app/ferias/views.py:1023` — Vender dias. `app/templates/ferias/_secao_colab.html:84`
- `app/core/templatetags/nav_extras.py:37` — Tag `voltar`.
- `app/core/templatetags/nav_extras.py:50` — Tag `next_para`.
- `app/templates/core/_drawer_generico.html:86` — `irComRetorno`.
- `app/templates/base.html:401` — Posição na base clássica.
- `app/templates/base_app.html:157` — Posição na base do app.
- `app/templates/chamados/painel_gestao.html:638` — Página e posição internas da Central.
- `app/ponto/views.py:696` — Prévia de HE, passagem da autorização.
- `app/chamados/views.py:1512` — GET adjacente para abrir ausência.
- `app/chamados/tests/_fixture_rota_b.py:75` — Asserção compartilhada do destino detalhe.
- `app/chamados/tests/test_e4d_contrato_rota_b_reabrir.py:310` — Asserção direta do destino detalhe.
- `app/colaboradores/tests/test_gate_postos.py:22` — Dashboard na guarda de vincular posto. `app/colaboradores/tests/test_gate_postos.py:27`
- `app/colaboradores/tests/test_rbac_aliases_s100.py:121` — Asserção negativa sobre a fila na materialização. `app/colaboradores/tests/test_rbac_aliases_s100.py:118`
- `app/escala/tests/test_smoke_clique_folga_calendario.py:287` — Destino lista de calendários.
- `app/ferias/test_hj090_um_juiz.py:454` — Destino exato do agendamento preenchido.
- `app/ferias/test_hj090_volta5.py:113` — Guarda de sessão na criação do período.
- `app/ponto/tests/test_revisar_par_relampago.py:105` — Destino Cadastro × Realidade.
- `app/ponto/views.py:3596` — Asserção compartilhada de destino do feriado em `app/ponto/tests/test_*_feriado_pela_tela.py:271`.
- `app/folha/tests/test_raiz_disputa_col476.py:266` — Login e `next` nas duas guardas do Plano de Folgas.
- `app/core/tests/test_resposta_acao_contrato.py:24` — Contrato 302 do helper, sem comparação de URL. `app/core/tests/test_resposta_acao_contrato.py:28`
- `app/ponto/tests/test_chamado_ausencia_botao.py:44` — Path do GET adjacente de ausência.
- `app/ponto/tests/test_chamado_ausencia_botao.py:45` — `registro` no GET adjacente de ausência.
escritores:
- `app/core/portas_da_tela.py:103` — Inventário de portas para o selo. `app/core/portas_da_tela.py:119`
- `app/core/respostas.py:63` — Envelope HTMX e redirect clássico. `app/core/respostas.py:70` · `app/core/respostas.py:71`
- `app/chamados/views.py:422` — Detalhe local. `app/chamados/views.py:420`
- `app/chamados/views.py:681` — Fio completo. `app/chamados/services/fio.py:645`
- `app/chamados/views.py:935` — Modal do fio.
- `app/chamados/views.py:1317` — Conferir data.
- `app/chamados/views.py:1401` — Reabrir disputa. `app/chamados/views.py:1396`
- `app/chamados/views_disputa_admin.py:110` — Encerrar disputa.
- `app/chamados/views_cobrar.py:150` — Guarda de validar inline. `app/chamados/views_cobrar.py:231`
- `app/chamados/views_cobrar.py:283` — Validar lote.
- `app/chamados/views_cobrar.py:344` — Cobrar dia.
- `app/chamados/views_cobrar.py:404` — Validar lote da prévia.
- `app/chamados/views_regularizacao.py:55` — Criar lote.
- `app/chamados/views_regularizacao.py:131` — Adicionar item.
- `app/chamados/views_regularizacao.py:148` — Remover item.
- `app/chamados/views_regularizacao.py:182` — Enviar lote.
- `app/colaboradores/views.py:263` — Vincular folga. `app/colaboradores/views.py:264`
- `app/colaboradores/views.py:394` — Vincular posto. `app/colaboradores/views.py:392`
- `app/colaboradores/views.py:478` — Vincular escala.
- `app/colaboradores/views.py:2381` — Criar bloco.
- `app/colaboradores/views.py:2412` — Apagar bloco.
- `app/colaboradores/views.py:2469` — Enviar agenda.
- `app/colaboradores/views.py:3063` — Regularizar.
- `app/ponto/views.py:561` — Decidir HE.
- `app/ponto/views.py:644` — Ciência ou recusa de HE em lote.
- `app/ponto/views.py:784` — Autorizar HE do período.
- `app/ponto/views.py:1285` — Recalcular fechamento.
- `app/ponto/views.py:1411` — Aprovar fechamento em lote.
- `app/ponto/views.py:1460` — Reavaliar vazios.
- `app/ponto/views.py:1487` — Reabrir colaborador.
- `app/ponto/views.py:1548` — Aprovar colaborador.
- `app/ponto/views.py:1580` — Reabrir competência.
- `app/ponto/views.py:1888` — Aprovar justificativas em lote.
- `app/ponto/views.py:1940` — Rejeitar justificativas em lote.
- `app/ponto/views.py:1950` — Aprovar justificativa.
- `app/ponto/views.py:1962` — Rejeitar justificativa.
- `app/ponto/views.py:3334` — Materializar saída.
- `app/ponto/views.py:2190` — Anexar documento.
- `app/ponto/views.py:2420` — Aprovar ausências em lote. `app/templates/ponto/ausencias.html:312`
- `app/ponto/views.py:2456` — Rejeitar ausências em lote. `app/templates/ponto/ausencias.html:325`
- `app/ponto/views.py:2500` — Cancelar ausências em lote. `app/templates/ponto/ausencias.html:282`
- `app/ponto/views.py:2632` — Lançar ausência.
- `app/ponto/views.py:2768` — Reverter rejeição.
- `app/ponto/views.py:2835` — Aprovar ausência.
- `app/ponto/views.py:2854` — Editar período parcial.
- `app/ponto/views.py:2896` — Rejeitar ausência.
- `app/ponto/views.py:2927` — Cancelar ausência individual.
- `app/ponto/views.py:2998` — Editar ausência. `app/templates/ponto/ausencias.html:268`
- `app/ponto/views.py:3231` — Designar cobertura. `app/ponto/services/cobertura.py:189` · `app/templates/core/painel_operacional.html:433`
- `app/ponto/views.py:3451` — Inverter batida.
- `app/ponto/views.py:3466` — Retratar.
- `app/ponto/views.py:3477` — Desfazer retratação.
- `app/ponto/views.py:3503` — Decidir par-relâmpago.
- `app/ponto/views.py:3579` — Resolver dia ou lote.
- `app/ponto/views.py:3646` — Feriado vira trabalho. `app/ponto/views.py:3602`
- `app/escala/views.py:282` — Desvincular colaborador.
- `app/escala/views.py:364` — Criar ou editar calendário.
- `app/escala/views.py:425` — Aplicar calendário ao tipo.
- `app/escala/views.py:462` — Corroborar régua. `app/escala/views.py:455`
- `app/escala/views.py:475` — Realocar régua. `app/escala/views.py:455`
- `app/escala/views.py:511` — Aplicar proposta.
- `app/escala/views_plano_folgas.py:156` — Alterar célula. `app/templates/escala/plano_folgas.html:156`
- `app/escala/views_plano_folgas.py:207` — Aplicar lote. `app/templates/escala/plano_folgas.html:212`
- `app/ferias/views.py:241` — Criar período. `app/ferias/views.py:227`
- `app/ferias/views.py:330` — Agendar.
- `app/ferias/views.py:367` — Cancelar agendamento.
- `app/ferias/views.py:385` — Cancelar admin.
- `app/ferias/views.py:433` — Corrigir concluída.
- `app/ferias/views.py:496` — Corrigir datas.
- `app/ferias/views.py:633` — Cancelar em massa.
- `app/ferias/views.py:699` — Agendar lote.
- `app/ferias/views.py:720` — Editar agendamento.
- `app/ferias/views.py:827` — Avaliar solicitação.
- `app/ferias/views.py:909` — Editar período.
- `app/ferias/views.py:932` — Excluir período.
- `app/ferias/views.py:977` — Enviar para aceite.
- `app/ferias/views.py:1044` — Vender dias.
- `app/ponto/views.py:721` — Retorno da prévia de HE. `app/ponto/views.py:724` · `app/ponto/views.py:730`
- `app/chamados/views.py:1537` — GET adjacente para abrir ausência.
decisoes:
- Migrar **12** para a autoridade de volta de `resposta_acao`. Chamados: detalhe local, conferir data e cobrar dia. Ponto: decisão HE, ciência ou recusa HE em lote, autorização HE do período, reverter rejeição de ausência, inverter, retratar, desfazer, resolver dia ou lote e feriado vira trabalho. Preservar guardas, envelopes de resposta e transições intermediárias. `app/core/respostas.py:20` · `app/chamados/views.py:359`, `:1295` · `app/chamados/views_cobrar.py:324` · `app/ponto/views.py:515`, `:565`, `:744`, `:2744`, `:3443`, `:3457`, `:3469`, `:3521`, `:3596`
- Cobrir as **11 com validação insuficiente** do anexo. São nove que passam destino do POST, uma com teste de prefixo e uma com Referer implícito. A 12ª já valida localmente. Transportar `contexto_volta` com destino, colaborador, período, filtros, âncora e posição. Validar na porta antes de emitir destino e recompor o fallback explícito com contexto. A prévia de HE retransmite o envelope. `app/docs/RELATO.md:287` · `app/chamados/views.py:56`, `:420`, `:1317` · `app/chamados/views_cobrar.py:342` · `app/ponto/views.py:540`, `:588`, `:667`, `:719`, `:732`, `:2756`, `:3450`, `:3465`, `:3476`, `:3541`, `:3602` · `app/templates/base.html:401`
- Manter **58 pendentes**, nomeadas nos cinco itens seguintes. O selo parte de `portas_do_codigo` e verifica cada ramo navegável por AST. A catraca após c1 é de 47 views com redirect HTTP por migrar, ou 51 incluindo as quatro que só navegam por reload. `app/docs/RELATO.md:287` · `app/core/portas_da_tela.py:103` · `app/core/tests/test_contract_trilha.py:41` · `app/ponto/views.py:2934` · `app/templates/ponto/ausencias.html:268`, `:282`, `:312`, `:325` · `app/templates/core/painel_operacional.html:433`
- Pendentes em Chamados — fio completo, modal do fio, reabrir, encerrar disputa, lote do Copiloto, criar lote de regularização externa, adicionar item, remover item e enviar lote. `app/chamados/views.py:667`, `:877`, `:1375` · `app/chamados/views_disputa_admin.py:63` · `app/chamados/views_cobrar.py:250` · `app/chamados/views_regularizacao.py:42`, `:74`, `:137`, `:154`
- Pendentes em Colaboradores — vincular posto, vincular escala, regularização manual, criar bloco, apagar bloco e enviar agenda. `app/colaboradores/views.py:328`, `:398`, `:3025`, `:2338`, `:2392`, `:2417`
- Pendentes em Ponto — aprovar e rejeitar justificativas em lote, aprovar e rejeitar justificativa individual, materializar saída, anexar documento, aprovar, rejeitar e cancelar ausências em lote, lançar ausência, aprovar ausência, editar período parcial, rejeitar, cancelar e editar ausência individual, designar cobertura, recalcular fechamento, aprovar fechamento em lote, reavaliar vazios, reabrir e aprovar colaborador, reabrir competência e decidir par-relâmpago. `app/ponto/views.py:1795`, `:1891`, `:1943`, `:1955`, `:3289`, `:2169`, `:2384`, `:2425`, `:2461`, `:2505`, `:2774`, `:2840`, `:2858`, `:2901`, `:2934`, `:3220`, `:1258`, `:1289`, `:1415`, `:1466`, `:1493`, `:1552`, `:3482`
- Pendentes em Escala — criar ou editar calendário, corroborar régua, realocar régua, aplicar proposta, desvincular colaborador e aplicar calendário ao tipo. `app/escala/views.py:319`, `:459`, `:466`, `:479`, `:259`, `:379`
- Pendentes em Férias — criar período, agendar, cancelar agendamento, cancelar admin, corrigir concluída, corrigir datas, cancelar em massa, agendar lote, editar agendamento,

[truncado em 20000 de 56973 caracteres]

## 03/12 16:24 · sessao d31db2a3833a · PISTA3-CHROMIUM-SAI · construtor · origem=Code

RESUMO: c13 arma a saída `2` também no EOF do filho controlado. Repetições e RED em execução [nao verificado]. (`app/core/tests/smoke_feriado_chromium_controlado.js:329`)

- O callback de EOF verifica se houve erro antes de armar `2` e fechar o fd 4 com `saida.end()`. A guarda preserva um código de erro já registrado. O callback de SIGTERM também arma `2`. (`app/core/tests/smoke_feriado_chromium_controlado.js:323`, `app/core/tests/smoke_feriado_chromium_controlado.js:329`, `app/core/tests/smoke_feriado_chromium_sonda.js:17`)
- O teste mantém o caso original e acrescenta um subteste que suprime o envio de SIGTERM, deixando o EOF real encerrar o filho. Ambos exigem o canal `Chromium`, o motivo `Chromium encerrou (2)`, `pronto: false` e saída `1` do lançador. (`app/core/tests/test_smoke_feriado_chromium.py:544`, `app/core/tests/test_smoke_feriado_chromium.py:664`)
- `git -C .. grep -nF smoke_feriado_chromium_controlado`, executado de `app/`, retornou uma única referência direta. `_executa` passa esse arquivo ao lançador, que o inicia com `spawn`. (`app/core/tests/test_smoke_feriado_chromium.py:15`, `app/core/tests/test_smoke_feriado_chromium.py:39`, `app/core/tests/smoke_feriado_chromium.js:30`)

A tentativa local parou com `FileNotFoundError` ao invocar `node`, antes das asserções. O `--seco` aceitou o recorte abaixo. As 30 execuções efetivas ficam com a sessão. (`app/core/tests/test_smoke_feriado_chromium.py:52`, `bin/suite.sh:302`)

```bash
cd /home/ronald/wt-codex-pista3-chromium-sai-175520 || exit 1
teste=core.tests.test_smoke_feriado_chromium.SmokeFeriadoChromiumTest.test_saida_do_filho_durante_encerramento_falha_com_codigo_e_canal [nao verificado]
for ((i = 1; i <= 30; i++)); do
  PYTHONDONTWRITEBYTECODE=1 bash bin/suite.sh --dir "$PWD" --only "$teste" --parallel 1 || exit 1
done
```

O RED esperado na base e no mutante é a falta do diagnóstico `Chromium encerrou (2)` no subteste `apenas EOF`. O mutante retira só a atribuição do código `2` no EOF e mantém o fechamento do fd 4. A falha em execução fica [nao verificado]. (`app/core/tests/test_smoke_feriado_chromium.py:556`, `app/core/tests/test_smoke_feriado_chromium.py:666`, `app/core/tests/smoke_feriado_chromium_controlado.js:331`)

```json MUTANTES
[
  {
    "id": "sem_codigo_2_no_eof",
    "arquivo": "app/core/tests/smoke_feriado_chromium_controlado.js",
    "ancora": "  if (cenario === 'saida-no-encerramento') {\n    if (!process.exitCode) process.exitCode = 2;\n    return saida.end();\n  }",
    "troca": "  if (cenario === 'saida-no-encerramento') {\n    return saida.end();\n  }"
  }
]
```

## 03/12 16:21 · sessao 6b15bfac5754 · ROTA-PISTA-PRIMEIRO · construtor · origem=Code

Recompus a c2 sobre `8591adb0b`. A rota prioriza a `pista3`, depois a `pista`, e coleta no host do aceite. O ACORDA confere o status cru antes do filtro, aplica a trava e a guarda de geração e pausa nos dois hosts, e sai com rc 71 quando as duas pistas estão cheias, com zero chamadas à trava da VM. [bin/suite.sh](/home/ronald/wt-codex-rota-pista-primeiro-161343/bin/suite.sh:373)

| Selo | Resultado |
|---|---|
| `test_suite_sh.sh` | **rc 0**, 3 casos novos aprovados. Na base, **rc 1** pela recusa dos resíduos da montagem. [Teste](/home/ronald/wt-codex-rota-pista-primeiro-161343/bin/tests/test_suite_sh.sh:146) | [nao verificado]
| `test_acorda.sh` | **rc 0**, 15/15 casos. Redirecionei os temporários para dentro da cópia durante a execução. [Teste](/home/ronald/wt-codex-rota-pista-primeiro-161343/bin/tests/test_acorda.sh:10) | [nao verificado]
| `test_suite_rota_pista.sh` original | **rc 1**, 40 acusações esperadas. O aceite agora inclui `host=`. A âncora de `oom_ignorado` ficou duplicada, a de `espera_sem_teto` ainda fixa `pista3`, e `recusa_qualquer_71` espera uma chamada ao log que a guarda de transporte intercepta. [Diagnóstico](/home/ronald/wt-codex-rota-pista-primeiro-161343/app/r.md:15) |

O [bloco SELO do r.md](/home/ronald/wt-codex-rota-pista-primeiro-161343/app/r.md:39) contém o diff exato para o opus. A proposta rodou em memória com **rc 0**. Pular o `flock` só na pista 2 acusou `lanca.lock livre durante o pede`. Liberar a VM no ramo das duas pistas cheias acusou `chamou a trava da VM`. O relatório também registra os mutantes de remedição e os demais REDs da c2. [RED-CERTO](/home/ronald/wt-codex-rota-pista-primeiro-161343/app/r.md:20) [nao verificado]

**Commit pendente.** Os metadados Git da worktree ficam na árvore viva, fora do escopo gravável. A mensagem para `-F`, com a linha `LEI-AKITA` exata da c2, está no relatório. [Mensagem](/home/ronald/wt-codex-rota-pista-primeiro-161343/app/r.md:322) [nao verificado]

## 03/12 16:18 · sessao a587916ba305 · RESOLVER-PASSA-NA-FRENTE · leitura · origem=Code

RESUMO: 1 classe | da obra: 1 | ambiente/pre-existente: 0 | proximo: c8 construtor

**`TypeError` por argumento `carga` inesperado — 19 erros.** Os 19 tracebacks terminam no mesmo mock. Ao consultar a oferta de Resolver dia, `CargaDaTarefa.tarefa()` passa `carga=self`, mas o `setUp` de `BaseE4b` substitui o resolvedor por `_juiz(False)`, cujo `lambda` só aceita `agora` como argumento nomeado. (`falhas.txt:7840` a `falhas.txt:8701`, `app/chamados/services/tarefa_do_dia.py:766`, `app/chamados/tests/test_e4_backfill.py:36` e `:74`.)

**Origem na obra.** No main `19ef7cbe1`, a chamada só passava `agora`, de acordo com a assinatura do mock. A c6 da obra (`1c1a1506c`), incluída na c7, adicionou `carga` à chamada e ao resolvedor real. O mock ficou com a assinatura anterior. (Main `app/chamados/services/tarefa_do_dia.py:765` e `app/colaboradores/services/calendario.py:125`. C7 `app/chamados/services/tarefa_do_dia.py:766`, `app/colaboradores/services/calendario.py:158` e `app/chamados/tests/test_e4_backfill.py:36`.)

**Cura mínima.** Adicionar `carga=None` após `agora=None` no `lambda` de `_juiz`, preservando `dict.fromkeys(datas, sim)`. A conferência em memória reproduziu o `TypeError` com a chamada da c7 e confirmou o retorno esperado com a assinatura proposta. (`app/chamados/tests/test_e4_backfill.py:36`, `app/chamados/services/tarefa_do_dia.py:766`.) Resultado da suíte inteira após a correção [nao verificado].

## 03/12 16:18 · sessao 0b9d8604fcd9 · PISTA3-CHROMIUM-SAI · leitura · origem=Code

RESUMO: corrida entre SIGTERM e EOF no filho controlado (app/core/tests/smoke_feriado_chromium_controlado.js:308–335) | da obra sim | proximo: c13 construtor

1. **Causa.** O lançador chama `kill()` e fecha o fd 3 com `envio.end()` sem esperar o filho processar o sinal. O filho só arma `process.exitCode = 2` no callback de `SIGTERM`. Se o EOF deixar o processo terminar antes desse callback, ele pode sair com `0`. Foi esse código que o lançador registrou, com `sinal:null`, `pendentes:[]` e `pronto:true`. A ordem exata dos callbacks nessa execução é [nao verificado]. (`app/core/tests/smoke_feriado_chromium_sonda.js:138–160`, `app/core/tests/smoke_feriado_chromium_controlado.js:308–335`, `traceback.txt:25–27`)
2. **Classificação.** Defeito intermitente da fixture JS da c12. `saida-no-encerramento` executa o filho controlado. O Chromium real só é acionado pelo cenário `normal`. (`app/core/tests/test_smoke_feriado_chromium.py:32–47`, `app/core/tests/test_smoke_feriado_chromium.py:544–547`, `app/core/tests/smoke_feriado_chromium_controlado.js:272–277`, `app/core/tests/smoke_feriado_chromium_controlado.js:355–359`)
3. **Cura mínima.** Em `app/core/tests/smoke_feriado_chromium_controlado.js:323–331`, manter o código `2` no caminho de `SIGTERM` e armá-lo também no EOF do cenário `saida-no-encerramento`, antes de fechar o fd 4 com `saida.end()`. Preservar eventual código de erro já registrado. O tratamento existente já converte `close(2, null)` em `Chromium encerrou (2)`, invalida `pronto` e marca saída `1`. (`app/core/tests/smoke_feriado_chromium_sonda.js:17–24`, `app/core/tests/smoke_feriado_chromium_sonda.js:138–144`, `app/core/tests/smoke_feriado_chromium.js:328–334`)

As linhas são da cópia fornecida. A confirmação do SHA via Git é [nao verificado].

## 03/12 16:15 · sessao c8021d4969fe · CUSTO-DE-COORDENACAO-OBRA-PRONTA-ACORDA · construtor · origem=Code

O Acorda agora exige `- sha` com 40 caracteres hexadecimais minúsculos e exporta o valor do plano como `ACORDA_SHA`. O evento `SHA_PLANO` registra o hash na sétima coluna de `disparos.tsv` e preserva a deduplicação por `RESERVADO`. [bin/acorda.py:32](/home/ronald/wt-codex-custo-de-coordenacao-obra-pronta-acorda-161013/bin/acorda.py:32) · [bin/r.md:7](/home/ronald/wt-codex-custo-de-coordenacao-obra-pronta-acorda-161013/bin/r.md:7)

`bash bin/tests/test_acorda.sh` saiu com **rc 0, 19 casos verdes**. Na base `43523b6c6`, o selo novo saiu com **rc 1**. O teste passa pelo Acorda real e pelo `lanca.sh`. Com SHA igual, a suíte pede a pista. Com SHA divergente, devolve rc 71 e `ACORDA: SHA fora do plano`, com zero pedidos e zero chamadas à trava da VM. [bin/r.md:15](/home/ronald/wt-codex-custo-de-coordenacao-obra-pronta-acorda-161013/bin/r.md:15)

Os três mutantes saíram com **rc 1**. M1 deixou o SHA vazio no filho, M2 permitiu um disparo sem SHA e M3 permitiu um disparo com SHA de 39 caracteres. [bin/r.md:20](/home/ronald/wt-codex-custo-de-coordenacao-obra-pronta-acorda-161013/bin/r.md:20)

```json MUTANTES
[
  {"id":"M1","arquivo":"bin/acorda.py","ancora":"env=dict(os.environ, ACORDA_GERACAO=geracao, ACORDA_SHA=sha),","troca":"env=dict(os.environ, ACORDA_GERACAO=geracao),"},
  {"id":"M2","arquivo":"bin/acorda.py","ancora":"if not re.fullmatch(r'[0-9a-f]{40}', sha):","troca":"if sha and not re.fullmatch(r'[0-9a-f]{40}', sha):"},
  {"id":"M3","arquivo":"bin/acorda.py","ancora":"if not re.fullmatch(r'[0-9a-f]{40}', sha):","troca":"if not re.fullmatch(r'[0-9a-f]+', sha):"}
]
```

O patch ficou na worktree. O commit exigiria escrita no `.git` da árvore viva, fora das raízes autorizadas. A mensagem com `OBRA` e `LEI-AKITA` está no relatório para o Code e o opus. [bin/r.md:34](/home/ronald/wt-codex-custo-de-coordenacao-obra-pronta-acorda-161013/bin/r.md:34) [nao verificado]

## 03/12 16:13 · sessao ccc54f785e0c · RAZAO-DA-SOBRA · construtor · origem=Code

As três correções da c20 estão na árvore de trabalho, com o resumo na primeira linha do `r.md`. A entrega ficou sem commit porque o brief proíbe `git commit`. [r.md:1](/home/ronald/wt-codex-razao-da-sobra-121013/app/r.md:1) [nao verificado]

- **Calendário.** O teste carrega o helper real no ambiente do prólogo, corta antes da carga e confirma 1–30/09/2026. Na base, dava `NameError`. Com o mutante, devolve setembro de 2025. [test_e3_r3_c11_sem_banco.py:64](/home/ronald/wt-codex-razao-da-sobra-121013/app/chamados/tests/test_e3_r3_c11_sem_banco.py:64) [nao verificado]
- **Censo.** A AST de `test_e3_degrau_dono_e_porta.py` mede **135** assertos, ante os 134 esperados na base. Como o censo lê exclusivamente fontes de testes, o mutante remove um asserto da fonte contada e faz o selo falhar com `134 != 135`. [test_e4c_f5_duble_conforme.py:19](/home/ronald/wt-codex-razao-da-sobra-121013/app/chamados/tests/test_e4c_f5_duble_conforme.py:19) [nao verificado]
- **Batidas.** O alvo está em `test_e3_c8b_sem_banco.py`. Ele percorre `dia_das_batidas()` com o cache de turnos preenchido e observa uma leitura do lote sem executar o pareador. Na base, observava zero leituras. Com o mutante, observa duas. [test_e3_c8b_sem_banco.py:522](/home/ronald/wt-codex-razao-da-sobra-121013/app/chamados/tests/test_e3_c8b_sem_banco.py:522)

Os três alvos passaram localmente, com o censo executado por AST. A execução mais ampla de 119 testes reproduziu os mesmos 18 erros de importação do Django na base e na c20. Suíte oficial e certificação pelo Code e pelo Opus [não verificado]. [r.md:13](/home/ronald/wt-codex-razao-da-sobra-121013/app/r.md:13) [nao verificado]

```json MUTANTES
[
  {
    "id": "calendario_ignora_ano_recebido",
    "arquivo": "app/colaboradores/services/calendario.py",
    "ancora": "    ano = ano_ou(GET.get('ano'), hoje.year)",
    "troca": "    ano = hoje.year"
  },
  {
    "id": "censo_perde_um_asserto",
    "arquivo": "app/chamados/tests/test_e3_degrau_dono_e_porta.py",
    "ancora": "            self.assertEqual(hoje, agora_do_relogio.date())\n",
    "troca": ""
  },
  {
    "id": "batidas_rele_lote",
    "arquivo": "app/ponto/turnos.py",
    "ancora": "        if self._bats is None:",
    "troca": "        if True:"
  }
]
```

## 03/12 16:09 · sessao d237883c01fd · TELA-VOLTA-AO-CONTEXTO · censo · origem=Code

RESUMO: 75 views conferidas na cópia, 70 com perda de contexto. A c1 proposta migra 12 para `resposta_acao`, cobre as 11 do anexo com validação insuficiente e deixa 58 com pendência de contexto. `app/docs/RELATO.md:287` · `app/core/respostas.py:63` · `app/ponto/views.py:3596`

# Brief de construtor — TELA-VOLTA-AO-CONTEXTO

O censo fecha sobre as **75 views nominais do anexo**, correspondentes a **76 rotas**, porque criar e editar calendário de folgas chamam a mesma função. Nos corpos das views e nas respostas delegadas, **59** têm ao menos um redirect HTTP e **16** devolvem fragmento, render ou JSON sem redirect próprio. A contagem inclui guardas explícitas da view e deixa os redirects de autenticação dos decoradores sob seu contrato próprio. Encontrei a ida no código para **71 das 75**. Os quatro emissores pendentes estão marcados nas tabelas. A identidade Git da cópia com `7fdaec9a3`, os fluxos em execução e o uso em produção ficam [nao verificado]. `app/escala/urls.py:37` · `app/chamados/views_cobrar.py:145` · `app/core/portas_da_tela.py:103` · `app/docs/RELATO.md:287`

## Portas existentes e chamadores

| Âncora | O que faz hoje | Chamadores |
|---|---|---|
| `app/core/portas_da_tela.py:103` | `portas_do_codigo` enumera rotas que aparentam aceitar POST e coleta guarda, trilha declarada e smoke. `_e_post` usa indícios do fonte. A função serve ao inventário. | **2 chamadas de código**, `censo` e `mapa_cobertura`, e **2 chamadas em testes**. `app/core/portas_da_tela.py:53`, `app/core/portas_da_tela.py:138`, `app/core/management/commands/gerar_diagrama.py:804`, `app/core/tests/test_contract_portas.py:49`, `app/core/tests/test_selo_diagrama_do_codigo.py:310` |
| `app/core/respostas.py:20`, `app/core/respostas.py:63` | `resposta_acao` registra recusas conforme o contrato, pode reexibir um formulário recusado e devolve **204 + `HX-Trigger`** em HTMX. No clássico, emite **302** com `redirect_url`, `HTTP_REFERER` ou `/`, nessa ordem, sem validação comum nem transporte de posição. | **135 chamadas em 52 das 75 views**, incluindo aliases e callbacks locais. Na cópia inteira, **292 chamadas diretas de código de aplicação**, incluindo aliases, e **4 em testes**. Chamados 50, colaboradores 56, core 11, escala 11, férias 28, folha 19, holerite 4 e ponto 113. `app/chamados/views.py:422`, `app/chamados/views_cobrar.py:344`, `app/chamados/views_regularizacao.py:55`, `app/colaboradores/views.py:394`, `app/colaboradores/mixins.py:312`, `app/core/views.py:312`, `app/core/views_config.py:52`, `app/core/views_usuarios.py:81`, `app/escala/views.py:363`, `app/escala/views_wizard.py:111`, `app/ferias/views.py:227`, `app/folha/views.py:50`, `app/holerite/views.py:1206`, `app/ponto/views.py:3451`, `app/ponto/views_motivos_retratacao.py:54`, `app/ponto/views_tipos_ausencia.py:63`, `app/core/tests/test_resposta_acao_contrato.py:22`, `app/colaboradores/tests/test_bug109_form_nao_descarta.py:108` |
| `app/core/templatetags/nav_extras.py:37`, `app/core/templatetags/nav_extras.py:50` | `voltar` lê GET `next`/`voltar` e testa prefixo. `next_para` codifica `get_full_path()` como `next`, levando a query e o encadeamento anterior. A posição do navegador fica fora desse valor. | **6 invocações de `voltar`** e **1 de `next_para`** em templates. `app/templates/ferias/agendar_lote.html:7`, `app/templates/ferias/cancelar_admin_massa.html:7`, `app/templates/ponto/fechamento.html:5`, `app/templates/colaboradores/editar.html:13`, `app/templates/colaboradores/vincular.html:21`, `app/templates/colaboradores/detalhe.html:9`, `app/templates/relatorios/ranking_furos.html:69` |

`_safe_next` tem **1 view chamadora**, o detalhe local. `_volta_segura` do feriado tem **2 chamadas na mesma view** e já usa host e HTTPS do request. Há precedentes fora das 75 no bridge WebView e em ciência de comunicados, esta com **2 chamadores** de `_next_seguro`. `app/chamados/views.py:56` · `app/chamados/views.py:420` · `app/ponto/views.py:3602` · `app/ponto/views.py:3610` · `app/ponto/views.py:3621` · `app/core/views.py:1274` · `app/comunicados/views.py:13` · `app/comunicados/views.py:47` · `app/comunicados/views.py:65`

## ESCRITORES E LEITORES DA IDA

Na coluna de volta, números isolados referem-se ao arquivo Python da primeira coluna. Ela inclui montagem, emissão e ramos de guarda. A coluna de ida aponta o formulário, link ou JS que entrega o ato e os campos de navegação que já aparecem no caminho. `app/core/respostas.py:63` · `app/core/portas_da_tela.py:119`

### Chamados — 14

| View | Escrita da volta | Leitura e montagem da ida |
|---|---|---|
| `app/chamados/views.py:359` detalhe local | 420 lê `next_url` ou monta detalhe; 422, 424, 425 emitem. Cartão HX em 409–417. As ações recebem o callback em 436, 466, 470, 473, 482, 509, 526, 544, 549, 552, 555. | Chamado no path, pergunta no formulário e alvo HX `#pergunta-…`. `app/templates/chamados/detalhe_local.html:136`, `:142`, `:173`, `:182`, `:229`, `:257`, `:290`, `:379` · `app/templates/chamados/partials/_pergunta_card.html:80`, `:105`, `:124` · `app/templates/chamados/partials/modal_fio.html:588`, `:604`, `:613`, `:636`. Links para o detalhe em `app/templates/colaboradores/partials/_calendario_grade.html:114`, `app/templates/chamados/partials/_meus_arquivados.html:27`, `app/templates/chamados/partials/_busca_arquivados.html:41`. |
| `app/chamados/views.py:667` fio completo | 679/681 montam e emitem para o fio do colaborador. 698/713 entregam GET `next`/`voltar` ao link Voltar. O POST delegado também pode devolver fragmento. `app/chamados/services/fio.py:645` | `app/templates/chamados/painel_gestao.html:490` monta o fio com path e query da Central. `app/templates/chamados/fio_colaborador.html:10`, `:260` leem a volta e postam no próprio fio. `app/templates/chamados/disputa_admin.html:6` e `app/templates/chamados/regularizacao_painel.html:45` ligam ao fio. |
| `app/chamados/views.py:877` modal do fio | 935/945/959 devolvem fragmento e leem GET `modo`. Foco explícito no próximo chamado. `app/templates/chamados/partials/modal_fio.html:69`, `:543` | Colaborador no path, painel em `#fio-conteudo`. `app/templates/chamados/painel_gestao.html:495`, `:528`, `:537` · `app/templates/colaboradores/fila_solicitacoes_beneficio.html:119` · `app/templates/chamados/partials/modal_fio.html:49`, `:56`, `:139`, `:190`, `:197`, `:298`, `:314`, `:327`, `:338`, `:390`, `:429`, `:543`, `:554`, `:565`, `:665`, `:681`, `:694`. |
| `app/chamados/views.py:1295` conferir data | 1312/1314/1317 deixam o clássico escolher Referer ou `/`. | Pergunta no path, HX sem swap. `app/templates/chamados/partials/modal_fio.html:175` |
| `app/chamados/views.py:1375` reabrir | 1396 e 1401–1402 voltam ao detalhe; 1403 devolve o modal. | `app/templates/chamados/detalhe_local.html:320` · `app/templates/chamados/partials/modal_fio.html:405`, `:410`. O modal envia `next_url`; o retorno usa o chamado do path. `app/chamados/views.py:1397` |
| `app/chamados/views_disputa_admin.py:63` encerrar | Render do resultado em 110. | Colaborador no path e `app=1` na query quando presente. `app/templates/chamados/disputa_admin.html:16` |
| `app/chamados/views_cobrar.py:145` validar inline | 150/152 redirecionam guardas ao dashboard. JSON operacional em 231, com aviso e refresh condicional no cliente. | Chamado no `data-url`. `app/templates/chamados/partials/_lista_chamados.html:82`, `:145`, `:163` |
| `app/chamados/views_cobrar.py:250` validar lote | 283 devolve JSON, e o chat insere o resultado e rola. | `refs` no JSON de ida. `app/templates/core/_copiloto.html:16`, `:166`, `:247` |
| `app/chamados/views_cobrar.py:324` cobrar dia | 332/336/341 deixam usar Referer. 342 lê POST `volta` ou monta a ficha; 344 emite. | `colab`, data e `volta` no mesmo formulário que resolve o dia, com `formaction` próprio. `app/templates/ponto/partials/_veredito_dia.html:19`, `:25` |
| `app/chamados/views_cobrar.py:390` validar lote da prévia | 396/404 devolvem fragmento no alvo da prévia. | `app/templates/chamados/partials/_lote_preview.html:21` |
| `app/chamados/views_regularizacao.py:42` criar lote | 50/51 voltam ao painel do colaborador; 55/56 abrem o editor do lote. | `app/templates/chamados/fio_colaborador.html:18` · `app/templates/chamados/regularizacao_painel.html:14`, `:38` |
| `app/chamados/views_regularizacao.py:74` mexer em item | Editor em 81/82, 89/90, 100/101, 112/113, 115/116, 118/119, 121/122, 131/132. | Lote no path e data do ato no form. `app/templates/chamados/regularizacao_editar.html:45` |
| `app/chamados/views_regularizacao.py:137` remover item | Editor em 144/145 e 148/149. | Item no path. `app/templates/chamados/regularizacao_editar.html:30` |
| `app/chamados/views_regularizacao.py:154` enviar lote | Editor em 161/162 e 164/165; painel do colaborador em 182/183. | Lote no path. `app/templates/chamados/regularizacao_editar.html:63`, `:74` |

### Colaboradores — 7

| View | Escrita da volta | Leitura e montagem da ida |
|---|---|---|
| `app/colaboradores/views.py:218` vincular folga | 257–264 dão aviso HX ou JSON no mesmo painel. | Colaborador no path, `hx-swap="none"`. `app/templates/colaboradores/partials/painel_vinculo.html:191` |
| `app/colaboradores/views.py:328` vincular posto | 331/333 guardas; 378/394 voltam a Vínculos no clássico. Render HX da linha em 392. | Colaborador no path e linha como alvo. `app/templates/colaboradores/partials/painel_vinculo.html:112` |
| `app/colaboradores/views.py:398` vincular escala | 410/471/478 voltam a Vínculos. 443/451/467/474 recompõem a linha. | `app/templates/colaboradores/partials/painel_vinculo.html:136`, `:176` |
| `app/colaboradores/views.py:2338` criar bloco | JSON em 2381. Cliente busca de novo o editor do dia. | `cid` e data no path. `app/templates/colaboradores/partials/agenda_edit_dia.html:176`, `:218`, `:259` |
| `app/colaboradores/views.py:2392` apagar bloco | JSON em 2412. Cliente busca de novo o editor do dia. | `cid` e bloco no path, data guardada no cliente. `app/templates/colaboradores/partials/agenda_edit_dia.html:197`, `:200`, `:218`, `:266` |
| `app/colaboradores/views.py:2417` enviar agenda | JSON em 2469; o cliente fecha o modal. | Colaborador no path. A navegação do modal usa `semana`. `app/templates/colaboradores/partials/agenda_modal.html:201`, `:204`, `:257` · `app/templates/colaboradores/vincular.html:174` |
| `app/colaboradores/views.py:3025` regularizar | 3063 volta ao Painel Situacional sem query. | Form com `cid` no path dentro do diagnóstico. O painel lê `periodo`, `plataforma`, `praca_id`, `empresa_id`, `q`. `app/templates/colaboradores/partials/_form_regularizar.html:2` · `app/templates/colaboradores/partials/_drawer_diagnostico.html:22` · `app/colaboradores/views.py:2643` |

### Ponto — 32

| View | Escrita da volta | Leitura e montagem da ida |
|---|---|---|
| `app/ponto/views.py:515` decidir HE | 540 monta por `voltar` ou Gestão de HE; 546/553/561 emitem. | Dia e colab do ato. `get_full_path` para a volta. `app/templates/ponto/gestao_he.html:260`, `:262`, `:422` |
| `app/ponto/views.py:565` ciência/recusa HE em lote | 588 monta; 600/615/644–645 emitem. | Lote geral ou por colab; `empresa`, `mes`, `ano`, `q` e `voltar`. `app/templates/ponto/gestao_he.html:72`, `:76`, `:143`, `:150`, `:349`, `:359` |
| `app/ponto/views.py:744` autorizar HE do período | 667/692/757 leem e retransmitem `voltar`; 759/766/773/784 emitem. A prévia também emite 721/724/730 e repassa o valor em 732. | `app/templates/ponto/gestao_he.html:170`, `:177`, `:381` · `app/templates/ponto/gestao_he_periodo_previa.html:79`, `:86`, `:96`, `:111`. A mesma origem atravessa a prévia e a confirmação. |
| `app/ponto/views.py:1258` recalcular fechamento | 1261 guarda; 1272–1274 montam `mes`, `ano`, `empresa`; 1285 emite. | `app/templates/ponto/fechamento.html:87`, `:189` · `app/templates/ponto/partials/painel_fechamento.html:116` |
| `app/ponto/views.py:1289` aprovar fechamento em lote | 1292 guarda; 1297–1299, 1353–1355, 1364–1366, 1411 montam e emitem. | `app/templates/ponto/fechamento.html:143`, `:209` |
| `app/ponto/views.py:1415` reavaliar vazios | 1425 guarda; 1429–1430, 1449–1451, 1460–1462 voltam ao fechamento. | `app/templates/ponto/fechamento.html:76` |
| `app/ponto/views.py:1466` reabrir colab | 1472 guarda; 1480–1481 e 1487–1489 voltam ao fechamento. | `app/templates/ponto/_fech_linha.html:55` |
| `app/ponto/views.py:1493` aprovar colab | 1497 guarda; 1517/1545/1548 voltam ao fechamento. | `app/templates/ponto/partials/painel_fechamento.html:86` |
| `app/ponto/views.py:1552` reabrir competência | 1555/1558 guardas; 1564–1566, 1569, 1580 voltam ao fechamento. | `app/templates/ponto/fechamento.html:223`. A tela lê `empresa`, `mes`, `ano`. `app/ponto/views.py:1133`, `:1139` |
| `app/ponto/views.py:1795` aprovar justificativas em lote | 1799/1803/1888 voltam à fila. | `app/templates/ponto/fila_justificativas.html:176` |
| `app/ponto/views.py:1891` rejeitar justificativas em lote | 1895/1900/1940 voltam à fila. | `app/templates/ponto/fila_justificativas.html:188` |
| `app/ponto/views.py:1943` aprovar justificativa | 1946/1950–1951 voltam à fila. | `jid` no path. `app/templates/ponto/partials/painel_justificativa.html:51` |
| `app/ponto/views.py:1955` rejeitar justificativa | 1958/1962–1963 voltam à fila. | `jid` no path. `app/templates/ponto/partials/painel_justificativa.html:58`. A fila lê `status`, `empresa`, `q`. `app/ponto/views.py:1732` |
| `app/ponto/views.py:3289` materializar saída | 3302 vai à fila, 3317/3319/3326 ao form, 3331/3333 escolhem e 3334 emite. | Form na URL da justificativa. `app/templates/ponto/materializar_saida_retroativa.html:7`, `:38` |
| `app/ponto/views.py:2169` anexar documento | 2182/2190/2191 voltam à lista. | Registro no path. `app/templates/ponto/partials/painel_ausencia.html:90` |
| `app/ponto/views.py:2384` aprovar ausências em lote | JSON em 2420; reload em JS. | IDs no JSON. `app/templates/ponto/ausencias.html:308`, `:312` |
| `app/ponto/views.py:2425` rejeitar ausências em lote | JSON em 2456; reload em JS. | IDs e motivo no JSON. `app/templates/ponto/ausencias.html:321`, `:325` |
| `app/ponto/views.py:2461` cancelar ausências em lote | JSON em 2500; reload em JS. | IDs no JSON. `app/templates/ponto/ausencias.html:278`, `:282` |
| `app/ponto/views.py:2505` lançar ausência | 2508 guarda; 2539/2632 voltam ao form. Recusas também renderizam em 2548/2607/2609. | Link da lista e form na própria URL. `app/templates/ponto/ausencias.html:43` · `app/templates/ponto/lancar_ausencia.html:12` |
| `app/ponto/views.py:2744` reverter rejeição | 2754 guarda; 2756 lê POST `volta` ou monta lista; 2762/2764/2768 emitem. | Form envia `volta_url`, ausente no contexto da view do painel. `app/templates/ponto/partials/painel_ausencia.html:294`, `:296` · `app/ponto/views.py:2111` |
| `app/ponto/views.py:2774` aprovar ausência | 2779/2786/2812/2832/2835/2838 voltam à lista. | Registro raiz no path. `app/templates/ponto/partials/painel_ausencia.html:323` |
| `app/ponto/views.py:2840` editar período parcial | 2844 guarda; 2846 monta lista; 2853/2854 emitem. | Registro no path. `app/templates/ponto/partials/painel_ausencia.html:311` |
| `app/ponto/views.py:2858` rejeitar ausência | 2863/2893/2896/2899 voltam à lista. | Registro raiz no path. `app/templates/ponto/partials/painel_ausencia.html:344` |
| `app/ponto/views.py:2901` cancelar ausência individual | 2907, 2911/2912, 2923/2925, 2927/2928, 2930 voltam à lista. | Rota em `app/ponto/urls.py:77`. Emissor individual [nao verificado]. |
| `app/ponto/views.py:2934` editar ausência | 2942/2946/2998–3000/3002–3007 têm retorno clássico à lista. O cliente HX salva estado do registro e recarrega a URL. | `app/templates/ponto/partials/painel_ausencia.html:148` · `app/templates/ponto/ausencias.html:201`, `:257`, `:267`, `:268`. A lista lê `mes`, `ano`, `colaborador`, `tipo`, `status`, `registro`, `de`, `ate`, `efeito`. `app/ponto/views.py:2216`, `:2231`, `:2265` |
| `app/ponto/views.py:3220` designar cobertura | 3231 delega ao JSON de `app/ponto/services/cobertura.py:189`. Cliente fecha o modal e faz refresh HX ou reload. | Titular, substituto, posto, escala e janela no JSON. `app/templates/core/painel_operacional.html:410`, `:414`, `:432`, `:433` |
| `app/ponto/views.py:3443` inverter batida | 3447 usa a saída implícita do helper; 3450 lê `volta` ou monta espelho com `colab`; 3451 emite. | Batida no path; grade usa ficha e fila de flip inclui `dias`. `app/templates/colaboradores/partials/_calendario_grade.html:134` · `app/templates/ponto/flip_fila.html:16` |
| `app/ponto/views.py:3457` retratar | 3461 usa saída implícita; 3465/3466 montam e emitem. | `app/templates/colaboradores/partials/_calendario_grade.html:134` |
| `app/ponto/views.py:3469` desfazer retratação | 3473 usa saída implícita; 3476/3477 montam e emitem. | `app/templates/colaboradores/partials/_calendario_grade.html:134` |
| `app/ponto/views.py:3482` decidir par-relâmpago | 3489 monta Cadastro × Realidade; 3499/3503 emitem. | Snapshot no path. `app/templates/escala/cadastro_x_realidade.html:35` |
| `app/ponto/views.py:3521` resolver dia/lote | 3525/3534/3536/3539 usam saída implícita. 3541 lê `volta` ou monta espelho com `colab`, `mes`, `ano`; 3572/3579 emitem. | `colab`, dia ou `datas` e `volta`. `app/templates/ponto/partials/_veredito_dia.html:17`, `:19` · `app/templates/ponto/partials/_veredito_lote_barra.html:2`, `:4` · `app/templates/colaboradores/calendario_partial.html:68` · `app/templates/colaboradores/partials/_drawer_diagnostico.html:36` |
| `app/ponto/views.py:3596` feriado vira trabalho | 3602–3607 validam/montam; 3610/3621 escolhem; 3612/3616/3624/3633/3639/3646 emitem. | `colab`, dia e `volta`. `app/templates/ponto/partials/_feriado_vira_trabalho.html:7`, `:9`. A ficha e o diagnóstico hoje fornecem a URL da ficha sem o recorte da grade. `app/colaboradores/views.py:2032`, `:2037` · `app/colaboradores/services/drawer.py:162` |

### Escala — 8

| View | Escrita da volta | Leitura e montagem da ida |
|---|---|---|
| `app/escala/views.py:259` desvincular colab | JSON em 282. | Lê `colab_id` em 265. Rota em `app/escala/urls.py:33`. Emissor [nao verificado]. |
| `app/escala/views.py:319` criar/editar calendário | 326/363 voltam a `request.path`; 364 volta à lista. | Links para as duas rotas e POST na URL do editor. `app/templates/escala/folga_calendarios_lista.html:8`, `:16`, `:28` · `app/templates/escala/folga_calendario_editar.html:9` · `app/templates/colaboradores/partials/painel_vinculo.html:208`, `:215` |
| `app/escala/views.py:379` aplicar calendário ao tipo | JSON em 425. | Rota em `app/escala/urls.py:39`. Emissor [nao verificado]. |
| `app/escala/views.py:459` corroborar régua | 462 delega a 451/455, que voltam a Cadastro × Realidade. | Vínculo no path. `app/templates/escala/cadastro_x_realidade.html:31` |
| `app/escala/views.py:466` realocar régua | 475 delega aos mesmos 451/455. | Vínculo no path. `app/templates/escala/cadastro_x_realidade.html:31` |
| `app/escala/views.py:479` aplicar proposta | 493/504/511 voltam à lista. | Colab no path. `app/templates/escala/cadastro_x_realidade.html:51` |
| `app/escala/views_plano_folgas.py:103` alterar célula | JSON em 156; JS repinta a própria célula. | Vínculo, `dia`, `mes`, `ano`, `tipo`. `app/templates/escala/plano_folgas.html:144`, `:147`, `:150`, `:156` |
| `app/escala/views_plano_folgas.py:161` aplicar lote | JSON em 207; JS repinta as células aceitas. | `ano`, `mes` e mudanças por vínculo/dia. `app/templates/escala/plano_folgas.html:194`, `:203`, `:205`, `:212` |

### Férias — 14

A volta clássica individual costuma apontar ao saldo pelo colab. O caminho HX recompõe `#ferias-secao`. O lançamento de período aquisitivo também tem uma **ida intermediária obrigatória** para o agendamento preenchido, com `data_inicio` e `dias`. `app/ferias/views.py:227` · `app/ferias/views.py:864` · `app/ferias/views.py:871` · `app/ferias/test_hj090_um_juiz.py:454`

| View | Escrita da volta | Leitura e montagem da ida |
|---|---|---|
| `app/ferias/views.py:132` criar período | 13

[truncado em 20000 de 37724 caracteres]

## 03/12 16:07 · sessao 1ba0dda2ee66 · ABONO-X-SAIDA-ANTECIPADA · leitura · origem=Code

RESUMO: o glob do lançador deixa `saida` indefinida | proximo: relancar com o lanca corrigido se a leitura padrão da lavra estiver autorizada. `dia_c1/lanca_sombra.sh:57–58` · `bin/sombra.sh:136–167,489`

1. **Comando, linha e mensagem.** `antes_saida=$(rodar "$antes" abono_dia1_dump.py)`, na linha 78, chama o `docker run` que executa `python -c "$leitor" /sombra/abono_dia1_dump.py`. Na linha 57, o Bash interpreta `[1]` como classe de caracteres no padrão de substituição. O padrão deixa de casar com `sys.argv[1]` e a atribuição a `saida` fica fora do código gerado. Com um dump simulado que retorna normalmente, reproduzi `NameError: name 'saida' is not defined` na linha 19 de `<string>`, em `for linha in saida.splitlines():`, com `rc=1` e stdout vazio. `dia_c1/lanca_sombra.sh:54–58,60–79`

2. **É um defeito do lançador.** Os dois HEADs conferiram e o `git diff --quiet HEAD -- app` passou nas duas worktrees. O erro reproduzido está no Python montado pelo shell. Na execução original, `2>/dev/null` descartou o traceback e a linha 79 gravou `dump antes falhou [nao verificado]`. O erro interno daquela execução específica permanece **[nao verificado]**. `dia_c1/lanca_sombra.sh:11–22,57–58,75–79` · `dia_c1/sonda.err:1` · `dia_c1/sonda.rc:1`

3. **Lançador corrigido.** Usa `bin/sombra.sh --rodar` para as duas fases sob a mesma trava. Prepara cópias temporárias para que o carimbo e a lavra esperada cheguem pelo volume `/sombra`. Exige um marcador de fim em cada fase porque o `echo` final de `--rodar` pode devolver sucesso após uma falha no Python. Validei a sintaxe com `bash -n`. A execução integrada permanece **[nao verificado]**. `bin/sombra_trava.sh:21–39` · `bin/sombra.sh:182–191,483–493` · `logs/sombra/abono_dia1_dump.py:61–76` · `logs/sombra/abono_dia1_obra.py:113–139`

A porta oficial **lê a lavra em produção** a cada `--rodar` e grava a cópia no banco sombra. O lançador abaixo pressupõe que essa leitura padrão está autorizada. Se “nada em prod” inclui leitura, o relançamento depende de um modo oficial que use a lavra local. `bin/sombra.sh:136–167,487–492` · `app/config/settings/sombra.py:47–51`

```bash
#!/usr/bin/env bash
set -euo pipefail
export TZ=America/Sao_Paulo

base=$(cd -- "$(dirname -- "${BASH_SOURCE[0]}")" && pwd -P)
raiz=$(cd -- "$base/../../.." && pwd -P)
cd -- "$raiz"
antes="$(dirname -- "$raiz")/wt-codex-heranca-antes-123245"
obra="$(dirname -- "$raiz")/wt-codex-abono-pouso-144436" [nao verificado]
montagem="$raiz/logs/sombra"
comparador="$base/compara_dia.py"

falha() { printf '%s\n' "$*" >&2; exit 1; }

confere_wt() {
  local wt=$1 sha=$2
  [[ $(git --no-optional-locks -C "$wt" rev-parse HEAD) == "$sha" ]] ||
    falha "HEAD divergente para $sha"
  git --no-optional-locks -C "$wt" diff --quiet HEAD -- app ||
    falha "app divergente para $sha"
  [[ -d "$wt/app/logs" && -d "$wt/app/media" ]] ||
    falha "faltam pontos de montagem no app para $sha"
}

confere_wt "$antes" a7db5c67ac0a0f274417c9dfbe2fd4d4997529d4
confere_wt "$obra" a558b47409f02b04fca7c3d0719c6e77584ac018
for arquivo in "$comparador" "$montagem/abono_dia1_dump.py" "$montagem/abono_dia1_obra.py"; do
  [[ -r "$arquivo" ]] || falha "arquivo ilegivel: ${arquivo##*/}"
done

unset SOMBRA_TRAVA_HERDADA SOMBRA_TRAVA_ID SOMBRA_TRAVA_RAIZ
export SOMBRA_TRAVA_TIMEOUT=7200
source "$raiz/bin/sombra_trava.sh"
trancar_sombra ABONO-DIA-C1 || falha "trava da sombra nao veio"

dia=$(date +%Y%m%d)
grep -Fxq "SOMBRA_DIA=$dia" .sombra_stamp &&
  grep -Fxq 'SOMBRA_STATUS=OK' .sombra_stamp ||
  falha "carimbo da sombra fora do dia ou sem status OK"

tmp=$(mktemp -d -- "$montagem/abono_dia1.XXXXXXXX")
pasta=${tmp##*/}
entrada=
limpa() {
  if [[ -n "$entrada" ]]; then rm -f -- "$entrada"; fi
  rm -f -- "$tmp"/{carimbo,antes.py,obra.py,lavra,antes.out,obra.out}
  rmdir -- "$tmp"
}
trap limpa EXIT
entrada=$(mktemp -- "$montagem/abono_dia1.XXXXXXXX.py")

cp -- .sombra_stamp "$tmp/carimbo"
sed "s|/sombra_stamp|/sombra/$pasta/carimbo|" \
  "$montagem/abono_dia1_dump.py" > "$tmp/antes.py"
sed "s|/sombra/abono_dia1_dump.py|/sombra/$pasta/antes.py|" \
  "$montagem/abono_dia1_obra.py" > "$tmp/obra.py"

confere_carimbo() {
  [[ $(date +%Y%m%d) == "$dia" ]] &&
    cmp -s -- .sombra_stamp "$tmp/carimbo" ||
    falha "dia ou carimbo da sombra mudou"
}

rodar() {
  local fase=$1 wt=$2 rc=0
  local saida="$tmp/$fase.out"
  cat > "$entrada" <<PY
import os
from pathlib import Path
from runpy import run_path

fase = "$fase"
pasta = Path("/sombra/$pasta")
if fase == "obra":
    os.environ["ABONO_DIA_LAVRA"] = (pasta / "lavra").read_text(encoding="utf-8").strip()
run_path(str(pasta / (fase + ".py")), run_name="__main__")
print("ABONO_DIA_FIM " + fase, flush=True)
PY
  SOMBRA_ARVORE="$wt/app" bash bin/sombra.sh --rodar "${entrada##*/}" \
    "ABONO-X-SAIDA-ANTECIPADA/dia_c1/rodar_$fase" > "$saida" 2>&1 </dev/null || rc=$?
  if [[ $rc -ne 0 ]] ||
      ! grep -Fq 'lavra_de_prod=OK ' "$saida" ||
      ! grep -Fxq "ABONO_DIA_FIM $fase" "$saida"; then
    sed '/^ABONO_DIA /d' "$saida" >&2
    falha "sonda $fase sem confirmacao de execucao (rc da porta=$rc)"
  fi
}

rodar antes "$antes"
python3 -B "$comparador" --validar "$tmp/antes.out" > "$tmp/lavra"
confere_carimbo
rodar obra "$obra"
confere_carimbo
python3 -B "$comparador" "$tmp/antes.out" "$tmp/obra.out"
```

## 03/12 16:06 · sessao e8ffeecedbfb · ROTA-PISTA-PRIMEIRO · construtor · origem=Code

ROTA-PISTA-PRIMEIRO c3 recomposta sobre `8591adb0b`. O ACORDA recusa a cópia suja antes do filtro de resíduos e aplica `flock`, geração e pausa ao host escolhido. Com as duas pistas acima do limite, encerra em `rc 71` antes da trava da VM. [bin/suite.sh:382](/home/ronald/wt-codex-rota-pista-primeiro-155951/bin/suite.sh:382) · [bin/suite.sh:556](/home/ronald/wt-codex-rota-pista-primeiro-155951/bin/suite.sh:556) · [bin/suite.sh:803](/home/ronald/wt-codex-rota-pista-primeiro-155951/bin/suite.sh:803)

| Selo | rc | Contagem |
|---|---:|---|
| [test_suite_rota_pista.sh](/home/ronald/wt-codex-rota-pista-primeiro-155951/bin/tests/test_suite_rota_pista.sh:686) | 0 | 45 acusações para 38 mutantes distintos. São 43 acusações herdadas e 2 novas. |
| [test_suite_sh.sh](/home/ronald/wt-codex-rota-pista-primeiro-155951/bin/tests/test_suite_sh.sh:164) | 0 | 3 casos de remedição, cada um com RED pelo mutante correspondente. |
| [test_acorda.sh](/home/ronald/wt-codex-rota-pista-primeiro-155951/bin/tests/test_acorda.sh:569) | 0 | 15 de 15 casos passaram. |

**RED dos dois mutantes novos**

- `acorda_pista2_sem_flock` pula o `flock` só para `pista`. O pedido chega à pista 2, mas o dublê consegue adquirir a trava durante o `pede`. O caso exige que ela já esteja ocupada. [Dublê SSH](/home/ronald/wt-codex-rota-pista-primeiro-155951/bin/tests/test_suite_rota_pista.sh:450) · [Caso e mutante](/home/ronald/wt-codex-rota-pista-primeiro-155951/bin/tests/test_suite_rota_pista.sh:686)
- `acorda_cai_na_vm` apaga a guarda final de `rc 71`. Com as duas pistas cheias, a trava da VM é chamada e o caso dá RED. [Caso](/home/ronald/wt-codex-rota-pista-primeiro-155951/bin/tests/test_suite_rota_pista.sh:565) · [Mutante](/home/ronald/wt-codex-rota-pista-primeiro-155951/bin/tests/test_suite_rota_pista.sh:690)

A sonda adicional deu RED ao mover a recusa da cópia suja para depois do filtro. Na remedição, os três mutantes retiraram os alvos do argv, aceitaram resíduos fora da montagem e esconderam uma alteração rastreada. [Guarda da cópia](/home/ronald/wt-codex-rota-pista-primeiro-155951/bin/suite.sh:556) · [Asserções da remedição](/home/ronald/wt-codex-rota-pista-primeiro-155951/bin/tests/test_suite_sh.sh:164) [nao verificado]

A execução usou dublês locais e temporários sob `app/`. Adaptei em memória a preparação do Git de teste da rota e o diretório temporário do selo ACORDA. Produção e certificação da volta ficam [nao verificado]. [nao verificado]

A entrega ficou no diff dos três arquivos autorizados. O commit e o `r.md` ficaram pendentes pelas proibições de commit e de arquivo novo no brief. [nao verificado] [nao verificado]

## 03/12 16:05 · sessao 3a0eccf5dab4 · RAZAO-DA-SOBRA · leitura · origem=Code

RESUMO: A=3 B=0 C=0 | proximo: c20 construtor

O diff acumulado da obra até `b4c160f9` explica as três falhas. A c19 introduziu a divergência na contagem de assertos. Os outros dois casos vieram da c18. A comparação com a main `7fdaec9a3` foi feita por leitura do código e, para o censo, por contagem estática da AST. [suite.log:8113](/home/ronald/saas-hasner/logs/RAZAO-DA-SOBRA/inteira_c19/suite.log:8113) [c19/r.md:1](/home/ronald/saas-hasner/logs/RAZAO-DA-SOBRA/c19/r.md:1) [c18/r.md:6](/home/ronald/saas-hasner/logs/RAZAO-DA-SOBRA/c18/r.md:6) [c18/r.md:10](/home/ronald/saas-hasner/logs/RAZAO-DA-SOBRA/c18/r.md:10)

1. **A, c18 — `test_calendario_abre_mes_ano_recebidos`.** A c18 extraiu `_instante_do_calendario`, mas o teste compila só o prólogo de `contexto_calendario`. A chamada ao helper dá `NameError`. Na main, a escolha do instante é inline e o ramo mensal chega a 1–30/09/2026. **Cura no teste.** Compilar o helper real no mesmo ambiente do prólogo, mantendo o corte antes da carga e o asserto exato das duas datas. [Diff c18, calendario.py:188](/home/ronald/wt-codex-razao-da-sobra-121013/app/colaboradores/services/calendario.py:188) [Teste:64](/home/ronald/wt-codex-razao-da-sobra-121013/app/chamados/tests/test_e3_r3_c11_sem_banco.py:64) [Main, calendario.py:192](/home/ronald/saas-hasner/app/colaboradores/services/calendario.py:192) [Main, calendario.py:239](/home/ronald/saas-hasner/app/colaboradores/services/calendario.py:239) [suite.log:8053](/home/ronald/saas-hasner/logs/RAZAO-DA-SOBRA/inteira_c19/suite.log:8053)

2. **A, c19 — `test_contagem_dos_asserts_igual_ao_main`.** A reescrita do teste do relógio acrescentou um `self.assert*` líquido. O censo da c19 mede **135** e espera **134**. Na main, o mesmo módulo mede **136** e espera **136**. **Cura no teste.** Atualizar só a entrada de `test_e3_degrau_dono_e_porta` para `135` na árvore da c19, preservando a igualdade exata e todas as verificações do relógio. [Diff c19, test_e3_degrau_dono_e_porta.py:659](/home/ronald/wt-codex-razao-da-sobra-121013/app/chamados/tests/test_e3_degrau_dono_e_porta.py:659) [Diff c19, test_e3_degrau_dono_e_porta.py:668](/home/ronald/wt-codex-razao-da-sobra-121013/app/chamados/tests/test_e3_degrau_dono_e_porta.py:668) [Censo c19:19](/home/ronald/wt-codex-razao-da-sobra-121013/app/chamados/tests/test_e4c_f5_duble_conforme.py:19) [Asserto:49](/home/ronald/wt-codex-razao-da-sobra-121013/app/chamados/tests/test_e4c_f5_duble_conforme.py:49) [Censo main:20](/home/ronald/saas-hasner/app/chamados/tests/test_e4c_f5_duble_conforme.py:20) [suite.log:8075](/home/ronald/saas-hasner/logs/RAZAO-DA-SOBRA/inteira_c19/suite.log:8075)

3. **A, c18 — `test_carregar_batidas_uma_vez_sem_executar_pareador`.** A c18 moveu a leitura para `_batidas_de`, alcançada via `_parear` em `turnos()`. Com o turno já em cache, o teste observa **zero** leituras. Na main, `turnos()` chama `_carregar_batidas()` antes de consultar o cache. A primeira chamada lê o lote e a segunda reutiliza a carga. **Cura em produção e na fixture.** Repor `_carregar_batidas()` antes da consulta ao cache e preencher `_pad_ini_carga` com `pad_ini` no dublê. Manter os assertos de uma leitura, retorno do turno já pareado e identidade da batida. [Diff c18, turnos.py:3142](/home/ronald/wt-codex-razao-da-sobra-121013/app/ponto/turnos.py:3142) [Carga c18, turnos.py:3108](/home/ronald/wt-codex-razao-da-sobra-121013/app/ponto/turnos.py:3108) [Main, turnos.py:3100](/home/ronald/saas-hasner/app/ponto/turnos.py:3100) [Main, turnos.py:3116](/home/ronald/saas-hasner/app/ponto/turnos.py:3116) [Fixture e assertos:537](/home/ronald/wt-codex-razao-da-sobra-121013/app/chamados/tests/test_e3_c8b_sem_banco.py:537) [suite.log:8098](/home/ronald/saas-hasner/logs/RAZAO-DA-SOBRA/inteira_c19/suite.log:8098)

## 03/12 16:04 · sessao e37961966209 · INSTRUMENTO-SO-COM-EFEITO · leitura · origem=Code

RESUMO: ambiente | rodar o módulo isolado na pista3

1. **Relação com o diff.** O `git show --stat c22c45b26` lista três arquivos. A mudança acrescenta uma regra à skill, uma entrada à referência e um teste shell que confere o texto da regra. A árvore `app/` tem o mesmo hash no commit e no pai. A triagem aponta para a execução do smoke no Chromium. [.claude/skills/raias-e-pouso/SKILL.md:67](/home/ronald/wt-instrumento-so-com-efeito-151429/.claude/skills/raias-e-pouso/SKILL.md:67) [bin/tests/claude_md_regras.ref:71](/home/ronald/wt-instrumento-so-com-efeito-151429/bin/tests/claude_md_regras.ref:71) [bin/tests/test_instrumento_so_com_efeito.sh:21](/home/ronald/wt-instrumento-so-com-efeito-151429/bin/tests/test_instrumento_so_com_efeito.sh:21) [suite.log:7931](/home/ronald/saas-hasner/logs/INSTRUMENTO-SO-COM-EFEITO/inteira_pouso/suite.log:7931)

2. **Traceback.** O Node retornou `1` na checagem de `_mede`. A linha 7931 registra `Error: Chromium encerrou (0)`, disparado em `smoke_feriado_chromium.js:41:49`. A linha 7897 registra o socket D-Bus ausente. `Invalid InterceptionId.` aparece no smoke de ausência de outra obra. A causa raiz da saída do Chromium segue [nao verificado]. [suite.log:7889](/home/ronald/saas-hasner/logs/INSTRUMENTO-SO-COM-EFEITO/inteira_pouso/suite.log:7889) [suite.log:7897](/home/ronald/saas-hasner/logs/INSTRUMENTO-SO-COM-EFEITO/inteira_pouso/suite.log:7897) [suite.log:7931](/home/ronald/saas-hasner/logs/INSTRUMENTO-SO-COM-EFEITO/inteira_pouso/suite.log:7931) [ABONO-X-SAIDA-ANTECIPADA/suite.log:7852](/home/ronald/saas-hasner/logs/ABONO-X-SAIDA-ANTECIPADA/inteira_v22/suite.log:7852) [ABONO-X-SAIDA-ANTECIPADA/suite.log:7875](/home/ronald/saas-hasner/logs/ABONO-X-SAIDA-ANTECIPADA/inteira_v22/suite.log:7875)

3. **Recorrência em 03/12.** O mesmo `test_MORDE_excecao_na_medicao` falhou no mesmo subcaso em `E4C-F5-82-FALTA/inteira14` e `RAMO2-B-EM-TURNO-QUE-CRUZA/inteira_c3`. Ambas registram `Chromium encerrou (0)`. [E4C-F5-82-FALTA/suite.log:7876](/home/ronald/saas-hasner/logs/E4C-F5-82-FALTA/inteira14/suite.log:7876) [suite.log:7929](/home/ronald/saas-hasner/logs/E4C-F5-82-FALTA/inteira14/suite.log:7929) [RAMO2-B-EM-TURNO-QUE-CRUZA/suite.log:7854](/home/ronald/saas-hasner/logs/RAMO2-B-EM-TURNO-QUE-CRUZA/inteira_c3/suite.log:7854) [suite.log:7907](/home/ronald/saas-hasner/logs/RAMO2-B-EM-TURNO-QUE-CRUZA/inteira_c3/suite.log:7907)

4. **Próximo passo.** Rodar o módulo isolado com o label completo em `--only`. Depois de `--`, o script só aceita flags da lista. Confirmar `ROTA PISTA: job=...` na saída. A triagem ficou em leitura, pois o comando grava uma ref e enfileira o job. [bin/suite.sh:219](/home/ronald/wt-instrumento-so-com-efeito-151429/bin/suite.sh:219) [bin/suite.sh:360](/home/ronald/wt-instrumento-so-com-efeito-151429/bin/suite.sh:360) [bin/suite.sh:459](/home/ronald/wt-instrumento-so-com-efeito-151429/bin/suite.sh:459) [bin/suite.sh:471](/home/ronald/wt-instrumento-so-com-efeito-151429/bin/suite.sh:471) [nao verificado]

   ```bash
   /home/ronald/wt-instrumento-so-com-efeito-151429/bin/suite.sh \ [nao verificado]
     --dir /home/ronald/wt-instrumento-so-com-efeito-151429 \
     --only core.tests.test_smoke_clique_feriado_vira_trabalho
   ```

_9981 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
