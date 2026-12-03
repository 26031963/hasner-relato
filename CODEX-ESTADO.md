# CODEX-ESTADO

> Ultima resposta processada: **03/12/2026 11:34** · publicado em **03/12/2026 11:40** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 03/12 11:34 · sessao b5f2fdeec7bb · INVENTARIO-PELA-REGRA · sonda · origem=Code

RESUMO — S2 **339** · S3 **382** · S4 **54** colaboradores. `sonda/anexos:6`

```text
{"secao": "S2_AGREGADO", "n": 339, "n_por_total": {"1,0": 56, "2,0": 21, "outro": 262}, "combinacoes": [{"pausa_zero": false, "intervalo_indenizavel": false, "pre_assinalada_no_juiz": false, "n_dias": 154}, {"pausa_zero": false, "intervalo_indenizavel": false, "pre_assinalada_no_juiz": true, "n_dias": 21}, {"pausa_zero": false, "intervalo_indenizavel": true, "pre_assinalada_no_juiz": false, "n_dias": 4}, {"pausa_zero": false, "intervalo_indenizavel": true, "pre_assinalada_no_juiz": true, "n_dias": 9}, {"pausa_zero": true, "intervalo_indenizavel": false, "pre_assinalada_no_juiz": false, "n_dias": 10}, {"pausa_zero": true, "intervalo_indenizavel": false, "pre_assinalada_no_juiz": true, "n_dias": 568}, {"pausa_zero": true, "intervalo_indenizavel": true, "pre_assinalada_no_juiz": false, "n_dias": 0}, {"pausa_zero": true, "intervalo_indenizavel": true, "pre_assinalada_no_juiz": true, "n_dias": 1669}, {"pausa_zero": false, "intervalo_indenizavel": false, "pre_assinalada_no_juiz": null, "n_dias": 8}, {"pausa_zero": true, "intervalo_indenizavel": false, "pre_assinalada_no_juiz": null, "n_dias": 17}, {"pausa_zero": true, "intervalo_indenizavel": null, "pre_assinalada_no_juiz": null, "n_dias": 1}, {"pausa_zero": true, "intervalo_indenizavel": true, "pre_assinalada_no_juiz": null, "n_dias": 10}, {"pausa_zero": null, "intervalo_indenizavel": null, "pre_assinalada_no_juiz": null, "n_dias": 6}, {"pausa_zero": false, "intervalo_indenizavel": true, "pre_assinalada_no_juiz": null, "n_dias": 1}], "quadrantes_o49": [{"intra_gravada": false, "intervalo_indenizavel": false, "n_dias": 3129}, {"intra_gravada": false, "intervalo_indenizavel": true, "n_dias": 633}, {"intra_gravada": true, "intervalo_indenizavel": false, "n_dias": 778}, {"intra_gravada": true, "intervalo_indenizavel": true, "n_dias": 1693}, {"intra_gravada": false, "intervalo_indenizavel": null, "n_dias": 28}, {"intra_gravada": true, "intervalo_indenizavel": null, "n_dias": 7}]}
{"secao": "S3_AGREGADO", "n": 382, "n_com_par_22h_trabalhadas": 3, "n_com_par_22h_normais": 3, "n_com_par_22h_HE100_e_folga": 0, "n_HE100_zero_nas_celulas": 349, "n_sem_lavratura_em_alguma_celula": 33, "n_HE100_zero_no_mensal": 361, "n_sem_mensal": 17}
{"secao": "S4_AGREGADO", "n": 54, "n_com_25_datas": 0, "n_com_25_dias_distintos": 0, "comum_25": {}, "perfis_25": []}
FIM S2=339 S3=382 S4=54
```

As referências `sonda/anexos:N` contam as linhas do anexo colado a partir de `sonda_leitura`, incluindo a linha em branco.

### S2 · Intrajornada 0243

Dos **339 colaboradores**, **56** têm **1,0 h**, **21** têm **2,0 h** e **262** têm outro total. Em **2.237 dos 2.478 dias com intrajornada gravada (90,3%)**, a pausa reconhecida foi zero e o juiz indicou pré-assinalação. Foram **568 dias** com `intervalo_indenizavel=False` e **1.669** com `True`. `sonda/anexos:3`

| Pausa reconhecida = 0 | `intervalo_indenizavel` | Pré-assinalada no juiz | Dias · `sonda/anexos:3` |
|---|---|---|---:|
| `false` | `false` | `false` | 154 |
| `false` | `false` | `true` | 21 |
| `false` | `true` | `false` | 4 |
| `false` | `true` | `true` | 9 |
| `true` | `false` | `false` | 10 |
| `true` | `false` | `true` | 568 |
| `true` | `true` | `false` | 0 |
| `true` | `true` | `true` | 1.669 |
| `false` | `false` | `null` | 8 |
| `true` | `false` | `null` | 17 |
| `true` | `null` | `null` | 1 |
| `true` | `true` | `null` | 10 |
| `null` | `null` | `null` | 6 |
| `false` | `true` | `null` | 1 |

**O49.** Com a flag `False`, foram **778 dias com** intrajornada indenizada gravada e **3.129 sem**. Com a flag `True`, foram **1.693 com** e **633 sem**. Com `null`, foram **7 com** e **28 sem**. `sonda/anexos:3`

**A saída, sozinha, não prova que o motor ignora a flag.** Ela prova que `False` **não impediu a indenização gravada em 778 dias**, dos quais **568** tinham pausa zero e pré-assinalação no juiz. Esse é o grupo que mais diretamente contrasta com a O49, que prevê `False` sem indenização para intervalo não batido. Na cópia, o código confirma que o motor não consulta a flag para decidir a indenização. O ramo 12x36 calcula o mínimo menos a pausa reconhecida e grava o suprimido acima da tolerância. `sonda/anexos:3` · `app/docs/BACKLOG.md:1488` · `app/ponto/motor_calculo_v2.py:899` · `app/ponto/motor_calculo_v2.py:2971`

**INTERVALO-PRE-ASSINALADO-CONTRATO** explicaria o padrão de intervalo cadastrado que o juiz trata como pré-assinalado enquanto o motor reconhece zero de pausa e grava o suprimido. No `colab_id` 32, em 22/10, a amostra mostra janela declarada, pausa zero e 60 min indenizados com a flag `False`. A regra proposta no BACKLOG descontaria o intervalo cadastrado da jornada, zeraria a intra e dispensaria cobrança no dia sem batida de intervalo. Com batida curta, seguiria indenizando o suprimido. Quantos dos **2.237 dias** satisfazem todas as condições da proposta [nao verificado]. `sonda/anexos:3` · `sonda/anexos:14` · `app/ponto/juiz_batida.py:302` · `app/docs/BACKLOG.md:2761`

### S3 · HE100 0200 no 12x36 em 02/11, 15/11 e 20/11

| Medida | Resultado | Fonte |
|---|---|---|
| Colaboradores no recorte | 382 | `sonda/anexos:4` |
| Com pelo menos um par de 22,0 h | **3** em horas trabalhadas, **3** em horas normais e **0** em HE100 + folga | `sonda/anexos:4` |
| HE100 nas células gravadas | **349** com zero. **33** sem lavratura em pelo menos uma célula | `sonda/anexos:4` |
| HE100 no mensal | **361** com zero, **4** com valor diferente de zero e **17** sem mensal | `sonda/anexos:4` |
| Traço no detalhe visível | Feriado reconhecido nas três datas. A flag sindical aparece como `false` ou `null`. Onde há lavratura no trecho, a dobra do motor aparece como `false`. | `sonda/anexos:8` · `sonda/anexos:13` · `sonda/anexos:24` |

O padrão visível é coerente com o BUG 91. No 12x36, o código parte de hora simples no feriado e habilita a dobra por cláusula cadastrada. Os `colab_id` dos três pares de 22,0 h e a flag sindical específica desses casos ficam [nao verificado]. `app/core/models.py:49` · `app/core/regua_cct.py:473` · `sonda/anexos:4`

### S4 · 8792

| Medida | Resultado | Fonte |
|---|---|---|
| Colaboradores no recorte | 54 | `sonda/anexos:5` |
| Com 25 datas ou com 25 dias distintos | **0** em ambas as contagens | `sonda/anexos:5` |
| Tipos, situação e afastamento em comum no grupo de 25 | Grupo vazio, com `comum_25={}` e `perfis_25=[]`. O perfil dos casos da auditoria do DP fica [nao verificado]. | `sonda/anexos:5` · `app/docs/BACKLOG.md:2758` |

Na cópia, a 8792 conta as datas de ausências aprovadas cujo efeito vigente é desconto, recortadas à competência. O catálogo-base classifica `falta` como desconto e `afastamento_inss` como supressão. `app/folha/export.py:88` · `app/folha/export.py:179` · `app/folha/export.py:218` · `app/ponto/catalogo/ausencias.py:88` · `app/ponto/catalogo/ausencias.py:93`

## 03/12 11:30 · sessao a312d402c22d · RESOLVER-PASSA-NA-FRENTE · construtor · origem=Code

**RESUMO — 17/17 testes classe A verdes na cópia. A matriz do Resolver passou com 8/8 casos, incluindo o novo RED.** `app/core/tests/test_medida_turno_do_par.py:552`, `app/chamados/tests/test_o44_tranca_nao_barra_o_toque.py:419`, `app/core/tests/test_contract_esmeril.py:22`, `app/chamados/tests/test_e3_c8c_sem_banco.py:151`, `app/ponto/tests/test_os6_turno_aberto_saida.py:91`, `app/ponto/tests/test_resolver_passa_na_frente.py:368`

A validação do Resolver e o recorte consultam `marcos_da_competencia()['trancada']` pela mesma porta, sob a trava do colaborador. As batidas reais e planejadas usam `_so_a_data`, a conversão civil do fechamento. O contador voltou a **81**. Atualizei a linha deslocada de `competencia_fechada` e publiquei os dois candidatos B2 medidos, o histórico do app e a data do relógio usada para gerar a célula. `app/ponto/services/veredito_celula.py:268`, `app/ponto/janelas.py:37`, `app/ponto/services/fechamento.py:1668`, `app/ponto/services/veredito_celula.py:371`, `app/core/tests/test_medida_turno_do_par.py:111`, `:292`, `:388`, `:467`

| Teste | Classe | Sítio curado | rc | [nao verificado]
|---|---|---|---:|
| `test_quem_le_a_tranca_em_producao` | A | `app/ponto/janelas.py:37`, `app/ponto/services/veredito_celula.py:274` | 0 |
| `test_ruff_zero` | A | `app/ponto/services/veredito_celula.py:220` | 0 |
| `test_CATRACA_linhas_reais_congeladas_exigem_registro_no_mesmo_commit` | A | `app/core/tests/test_medida_turno_do_par.py:292` | 0 |
| `test_CATRACA_numeros_exatos_e_registro_no_mesmo_commit` | A | `app/ponto/services/veredito_celula.py:371` | 0 |
| `test_MORDE_candidato_amplo_novo_e_publicado_sem_travar_a_catraca` | A | `app/ponto/services/veredito_celula.py:371` | 0 |
| `test_MORDE_chamada_morta_no_juiz_exige_registro_da_composicao` | A | `app/ponto/services/veredito_celula.py:371` | 0 |
| `test_MORDE_numero_curado_pede_registro_no_mesmo_commit` | A | `app/ponto/services/veredito_celula.py:371` | 0 |
| `test_a_classificar_publicado_sem_entrar_como_criterio_amplo` | A | `app/core/tests/test_medida_turno_do_par.py:388`, `:467` | 0 |
| `test_selo_turno_sem_derivacao_nova` | A | `app/ponto/services/veredito_celula.py:371` | 0 |
| `test_RED_42148_saida_religa_no_corte_carimba_e_fecha_antes_da_baixa` | A | `app/ponto/tests/test_os6_turno_aberto_saida.py:463` | 0 |
| `test_RED_e2_falha_de_c7_desfaz_carimbo_e_segunda_passada_fecha` | A | `app/ponto/tests/test_os6_turno_aberto_saida.py:463` | 0 |
| `test_RED_e2_falha_de_carimbo_interrompe_as_etapas_que_dependem_dele` | A | `app/ponto/tests/test_os6_turno_aberto_saida.py:463` | 0 |
| `test_RED_e2_falha_python_do_c6_impede_baixa_e_permite_repetir` | A | `app/ponto/tests/test_os6_turno_aberto_saida.py:463` | 0 |
| `test_RED_e2_retem_setembro_entregue_e_processa_novembro` | A | `app/ponto/tests/test_os6_turno_aberto_saida.py:463` | 0 |
| `test_RED_falha_da_fabrica_mantem_evento_pendente_e_preserva_carimbo_e_fecho` | A | `app/ponto/tests/test_os6_turno_aberto_saida.py:463` | 0 |
| `test_RED_k6_falha_no_insert_da_retencao_de_setembro_impede_baixa` | A | `app/ponto/tests/test_os6_turno_aberto_saida.py:463` | 0 |
| `test_RED_outbox_reserva_evento_posterior_ao_inicio_da_rodada` | A | `app/ponto/tests/test_os6_turno_aberto_saida.py:463` | 0 |

**Comandos na cópia**

- `PYTHONDONTWRITEBYTECODE=1 python3 -B -m unittest -v ponto.tests.test_resolver_passa_na_frente ponto.tests.test_os6_turno_aberto_saida` deu **rc 0**, 16 testes. `app/ponto/tests/test_resolver_passa_na_frente.py:114`, `app/ponto/tests/test_os6_turno_aberto_saida.py:90`
- `PYTHONDONTWRITEBYTECODE=1 python3 -B -`, com `unittest.TextTestRunner` em memória, deu **rc 0** nos oito testes do O44, da catraca e do C8c selecionados na tabela. Usei o rito sem Django da catraca e carreguei a classe estrutural do O44 por AST. `app/core/tests/test_medida_turno_do_par.py:28`, `app/chamados/tests/test_o44_tranca_nao_barra_o_toque.py:331`, `app/chamados/tests/test_e3_c8c_sem_banco.py:151`
- `RUFF_NO_CACHE=true ruff check . --output-format concise`, pelo `test_ruff_zero`, e `ruff check --config ruff.toml --no-cache` nos cinco arquivos tocados deram **rc 0**. Usei Ruff `0.17.4`, disponível em cache. A versão `0.16.4` fixada pela casa, a suíte inteira e a classe B estão **[nao verificado]** nesta volta. `app/core/tests/test_contract_esmeril.py:22`, `app/ruff.toml:1`, `app/requirements.txt:34`

**RED e mutantes**

- **Tranca.** Restaurei em memória a chamada direta a `competencia_trancada` em cada um dos dois sítios da c1, isoladamente. Cada mutante deu **rc 1** e o O44 nomeou o respectivo arquivo na asserção. `app/chamados/tests/test_o44_tranca_nao_barra_o_toque.py:433`
- **Data civil.** O novo teste falhou com **rc 1** ao carregar em memória o serviço de `4b7fbba13`, pois as duas batidas planejadas deixaram de passar pela porta civil. O mutante que trocou `_so_a_data(b.timestamp)` por `timezone.localdate(b.timestamp)` nas duas coleções reproduziu o RED e fez o C8c cair com **82 > 81**, ambos com **rc 1**. `app/ponto/tests/test_resolver_passa_na_frente.py:394`, `app/ponto/services/veredito_celula.py:371`, `app/core/tests/test_medida_turno_do_par.py:517`
- **Escrita após a meia-noite.** Substituir a guarda das batidas que alcançam outro dia por `if False:` deu **rc 1**. O novo teste recebeu `sucesso` onde exigia recusa. `app/ponto/services/veredito_celula.py:373`, `app/ponto/tests/test_resolver_passa_na_frente.py:390`
- **B023.** Remover o argumento default `ato_motivo=ato_motivo` da lambda deu **rc 1**, com B023 na captura do motivo do laço. `app/ponto/services/veredito_celula.py:220`

Certificação pelo Code e verificação pelo opus **[nao verificado]**.

```text
OBRA: RESOLVER-PASSA-NA-FRENTE

Usa o recorte da competência para validar o Resolver sob a trava
do colaborador e consome a data civil já apurada pelo fechamento.
Vincula o motivo de cada iteração, atualiza o censo e completa o
dublê da OS6.

LEI-AKITA (origem=app/ponto/janelas.py:37 e app/ponto/services/fechamento.py:1703, testemunha=app/chamados/tests/test_o44_tranca_nao_barra_o_toque.py:419 e app/ponto/tests/test_resolver_passa_na_frente.py:368, RED=chamada direta e derivação civil reintroduzidas morrem, quem-mais-le=app/ponto/nucleo.py:46 e app/ponto/services/cartorio.py:2084 para o recorte e app/ponto/services/par_relampago_na_lista.py:106 para a data civil, juizes novos=0, padrao=Single Source of Truth)
```

## 03/12 11:30 · sessao 44ca43b18067 · INVENTARIO-PELA-REGRA · sonda · origem=Code

A última linha da saída fornecida é `DETALHE CORTADO na sonda: 775 linhas por colab, impressas ate 200 KB`, fora do formato exigido `FIM S2=.. S3=.. S4=..`. Referência no arquivo original [nao verificado].

## 03/12 11:22 · sessao 8d9d2f5dea30 · INVENTARIO-PELA-REGRA · sonda · origem=Code

O anexo termina no meio da linha de S3 abaixo, sem o rodapé `FIM S2=.. S3=.. S4=..`. A conclusão da execução em PROD fica [nao verificado].

```text
{"secao": "S3", "colab_id": 567, "dias": [{"data": "2026-11-15", "tipo_ciclo": "12x36", "c---- FIM DO DADO ----
```

## 03/12 11:22 · sessao 37729800a5de · RESOLVER-PASSA-NA-FRENTE · leitura · origem=Code

**RESUMO — 17 A, 1 B, 0 C.** As 18 classificações têm a asserção e a origem na tabela.

| Teste | Classe | Prova arquivo:linha | Cura sugerida | [nao verificado]
|---|---|---|---|
| `test_quem_le_a_tranca_em_producao` | A | O diff acrescentou duas chamadas diretas a `competencia_trancada`, em `app/ponto/janelas.py:37` e `app/ponto/services/veredito_celula.py:276`. O selo encontrou os dois arquivos em `fora` e esperava `{}` em `app/chamados/tests/test_o44_tranca_nao_barra_o_toque.py:433`. | Concentrar a consulta ao juiz de tranca em uma porta com papel explícito no O44, usada tanto na validação quanto no recorte. Preservar a consulta sob a trava do colaborador. |
| `test_ruff_zero` | A | **B023** em `app/ponto/services/veredito_celula.py:222:58`. A lambda do diff captura `ato_motivo`, variável do laço atribuída na linha 219. Na base, o motivo era calculado dentro da lambda a partir de `data` (`57796e460`, mesmo arquivo, linha 202). O selo exigia `returncode == 0` e recebeu `1` em `app/core/tests/test_contract_esmeril.py:24`. | Vincular o motivo de cada iteração ao criar o callback e manter a correção no serviço. |
| `test_CATRACA_linhas_reais_congeladas_exigem_registro_no_mesmo_commit` | A | A igualdade dos mapas falhou em `app/core/tests/test_medida_turno_do_par.py:567`. A inserção em `app/ponto/janelas.py:8` deslocou a ocorrência registrada de `competencia_fechada` de `84` para `120`. O diff também adicionou a entrada B1 de `app/ponto/services/veredito_celula.py:373–374`. O registro anterior está em `app/core/tests/test_medida_turno_do_par.py:292`. | Resolver a nova derivação B1 e regenerar `LINHAS_REGISTRADAS` sobre o diff final, no mesmo commit. |
| `test_CATRACA_numeros_exatos_e_registro_no_mesmo_commit` | A | As duas conversões de `b.timestamp` em `app/ponto/services/veredito_celula.py:373–374` entram como uma função B1 nova. A chamada em `app/core/tests/test_medida_turno_do_par.py:551` cai na linha 515 com `82 <= 81` falso. O censo conta entradas por função em `app/core/medida_turno_do_par.py:426–429`. | Fazer o Resolver consumir datas civis já apuradas pela porta responsável pela competência da batida e conferir que o contador volta a 81. |
| `test_MORDE_candidato_amplo_novo_e_publicado_sem_travar_a_catraca` | A | A chamada com o mutante em `app/core/tests/test_medida_turno_do_par.py:722` já recebe o B1 extra de `app/ponto/services/veredito_celula.py:373–374`. A linha 515 falha com `82 <= 81` antes das asserções sobre o candidato amplo. | Retirar a derivação B1 do Resolver e manter a prova de que os candidatos amplos do mutante passam pela catraca. |
| `test_MORDE_chamada_morta_no_juiz_exige_registro_da_composicao` | A | A chamada com o mutante em `app/core/tests/test_medida_turno_do_par.py:584` falha na linha 515 com `82 <= 81` pelo B1 de `app/ponto/services/veredito_celula.py:373–374`, antes da checagem de composição da linha 587. | Retirar a derivação B1 do Resolver e preservar a prova de mudança na composição. |
| `test_MORDE_numero_curado_pede_registro_no_mesmo_commit` | A | O mutante subtrai 1 na linha 861 e espera `AssertionError` com `MESMO commit` na linha 862 de `app/core/tests/test_medida_turno_do_par.py`. Com o B1 do diff em `app/ponto/services/veredito_celula.py:373–374`, `82 − 1 = 81`, exatamente o registrado. A catraca aceita o valor. | Restabelecer a medição real em 81 para que o mutante volte a exercitar a queda para 80. |
| `test_a_classificar_publicado_sem_entrar_como_criterio_amplo` | A | `timezone.localdate(agora)` no código novo de `app/chamados/services/pergunta_no_app.py:89` acrescentou `encerradas_pelo_resolver` a `B2_menos_B1`. Foi a única mudança nas listas de candidatos medidas. A igualdade com `CLASSIFICAR` falhou em `app/core/tests/test_medida_turno_do_par.py:573`. | Se o cálculo da competência vigente ficar nesse leitor, publicar o novo candidato em `CLASSIFICAR` no mesmo commit. Manter os critérios do censo. |
| `test_MORDE_o_produto_tem_UM_nome` | B | O teste e `app/docs/PROMPTS.md` têm blobs idênticos na base e na c1. `recado` é proibido em `app/pautas/tests/test_contract_vocabulario.py:19`. Nas duas árvores, a única ocorrência apurada foi `app/docs/PROMPTS.md:3391`, que quebra `ruins == []` em `app/pautas/tests/test_contract_vocabulario.py:46`. | **A `main` consultada, `d55aa5f79`, já tem a cura.** `fa3c4d7e8` trocou `recado velho` por `aviso velho` em `app/docs/PROMPTS.md:3391`. A varredura das fontes rastreadas na `main` deu zero ocorrências. |
| `test_selo_turno_sem_derivacao_nova` | A | O selo chama a mesma `_catraca` em `app/chamados/tests/test_e3_c8c_sem_banco.py:160`. O B1 acrescentado em `app/ponto/services/veredito_celula.py:373–374` faz `82 <= 81` falhar em `app/core/tests/test_medida_turno_do_par.py:515`. A checagem de `CargaDaVida` na linha 161 do selo só vem depois. | Corrigir a derivação no Resolver e manter o selo C8c como está. |
| `test_RED_42148_saida_religa_no_corte_carimba_e_fecha_antes_da_baixa` | A | O cenário entra em `app/ponto/tests/test_os6_turno_aberto_saida.py:92`. O import novo em `app/ponto/nucleo.py:45` aborta a recomputação com o dublê da linha 462. A asserção da linha 512 recebe `[]` em vez de `[(cel.pk, dia)]`. | Completar o dublê da OS6 com o comportamento de `app/ponto/janelas.py:25–29` fora do Resolver. |
| `test_RED_e2_falha_de_c7_desfaz_carimbo_e_segunda_passada_fecha` | A | Cenário em `app/ponto/tests/test_os6_turno_aberto_saida.py:98`. O import de `app/ponto/nucleo.py:45` falha no dublê e a lista de eventos fica vazia na linha 512, antes da falha simulada de C7 na linha 544. | Completar o dublê da linha 462 e preservar a prova da segunda passada. |
| `test_RED_e2_falha_de_carimbo_interrompe_as_etapas_que_dependem_dele` | A | Cenário em `app/ponto/tests/test_os6_turno_aberto_saida.py:104`. O import de `app/ponto/nucleo.py:45` falha no dublê e o evento esperado na linha 512 falta antes do cenário de carimbo. | Completar o dublê da linha 462 e preservar as asserções do carimbo. |
| `test_RED_e2_falha_python_do_c6_impede_baixa_e_permite_repetir` | A | Cenário em `app/ponto/tests/test_os6_turno_aberto_saida.py:101`. O import de `app/ponto/nucleo.py:45` falha no dublê e `[]` quebra a asserção da linha 512 antes do cenário de C6. | Completar o dublê da linha 462 e preservar a prova da repetição. |
| `test_RED_e2_retem_setembro_entregue_e_processa_novembro` | A | Cenário em `app/ponto/tests/test_os6_turno_aberto_saida.py:107`. O import de `app/ponto/nucleo.py:45` falha no dublê e falta o evento na linha 512. O ramo de setembro começa na linha 523. | Completar o dublê da linha 462 e preservar a simulação da competência entregue. |
| `test_RED_falha_da_fabrica_mantem_evento_pendente_e_preserva_carimbo_e_fecho` | A | Cenário em `app/ponto/tests/test_os6_turno_aberto_saida.py:113`. O import de `app/ponto/nucleo.py:45` falha no dublê e o evento esperado na linha 512 já falta antes da fábrica. | Completar o dublê da linha 462 e preservar as asserções de evento pendente, carimbo e fecho. |
| `test_RED_k6_falha_no_insert_da_retencao_de_setembro_impede_baixa` | A | Cenário em `app/ponto/tests/test_os6_turno_aberto_saida.py:110`. O import de `app/ponto/nucleo.py:45` falha no dublê e `[]` quebra a asserção da linha 512 antes do cenário de retenção. | Completar o dublê da linha 462 e preservar a falha simulada de inserção K6. |
| `test_RED_outbox_reserva_evento_posterior_ao_inicio_da_rodada` | A | Cenário em `app/ponto/tests/test_os6_turno_aberto_saida.py:95`. O import de `app/ponto/nucleo.py:45` falha no dublê e a asserção do primeiro evento na linha 512 já recebe `[]`. | Completar o dublê da linha 462 e preservar o cenário do evento posterior. |

Os oito `test_RED_*` são da **FIM-DE-SEMANA-JA-OS-6-DO-RETRATO**. O pouso `dc4b9867d` trouxe a r9 (`798966abd`) para a ancestralidade de `57796e460`, a base pós-C7 escolhida para o Resolver. A r9 já trazia a cura anterior no dublê de `Decisoes`. O nome `RED` identifica os casos de regressão. Executei os oito em memória e obtive **8 passaram na base, 8 falharam na c1 e 8 passaram na c1 com o dublê completado**. `app/docs/BACKLOG.md:2107`, `app/docs/BACKLOG.md:2125`, `app/ponto/tests/test_os6_turno_aberto_saida.py:168`, `app/ponto/tests/test_os6_turno_aberto_saida.py:512`.

No cenário OS6, a c1 também introduziu o mesmo import em `app/ponto/services/cartorio.py:2083`. As duas fronteiras toleram a exceção durante a batida. Por isso o traceback do anexo chega à asserção com o evento ausente. `app/ponto/signals.py:19–31`, `app/ponto/signals.py:85–93`, `app/ponto/nucleo.py:72–74`.

A comparação em memória dos seis testes da catraca deu **6 passaram na base e 6 falharam na c1**. A triagem foi feita em leitura, sem sonda em banco. Resultado da suíte inteira na base e na `main` **[nao verificado]**. `app/core/tests/test_medida_turno_do_par.py:512–518`, `app/core/tests/test_medida_turno_do_par.py:550–587`, `app/core/tests/test_medida_turno_do_par.py:718–724`, `app/core/tests/test_medida_turno_do_par.py:857–863`.

## 03/12 11:21 · sessao 8645b7dda563 · ESCOPO-POR-BASE · leitura · origem=Code

**RESUMO —** Hoje, `supervisao` vê os postos ativos das empresas dos seus setores. O acesso geral é compartilhado por vários perfis, incluindo `gestor_regional`. `Posto.praca` já aponta para um cadastro de praças. [app/colaboradores/mixins.py:210](/home/ronald/codex_ws/ee17a3e9504bbd1ca03ffec73e4c49afacd700a5/app/colaboradores/mixins.py:210) [app/colaboradores/models.py:230](/home/ronald/codex_ws/ee17a3e9504bbd1ca03ffec73e4c49afacd700a5/app/colaboradores/models.py:230)

### 1. Perfis e papéis

| Onde | Regra atual |
|---|---|
| `Colaborador.perfil` | Campo ligado ao `auth.User`. Choices: `colaborador` (padrão), `supervisor_posto`, `dp_rh`, `gestor_regional`, `admin_ti`. [app/colaboradores/models.py:284](/home/ronald/codex_ws/ee17a3e9504bbd1ca03ffec73e4c49afacd700a5/app/colaboradores/models.py:284) [app/colaboradores/models.py:351](/home/ronald/codex_ws/ee17a3e9504bbd1ca03ffec73e4c49afacd700a5/app/colaboradores/models.py:351) |
| `Setor.competencia` + Django `Group` | Cada setor pertence a uma empresa. Choices: `supervisao`, `dp`, `rh`, `financeiro`, `ti`, `juridico`, `seguranca`, `comercial`, `hasner`. `supervisao` é a competência usada no recorte por empresa. `supervisor_posto` é o perfil legado com recorte por posto. São aliases nas checagens de perfil. [app/colaboradores/models.py:595](/home/ronald/codex_ws/ee17a3e9504bbd1ca03ffec73e4c49afacd700a5/app/colaboradores/models.py:595) [app/colaboradores/mixins.py:33](/home/ronald/codex_ws/ee17a3e9504bbd1ca03ffec73e4c49afacd700a5/app/colaboradores/mixins.py:33) [app/colaboradores/mixins.py:78](/home/ronald/codex_ws/ee17a3e9504bbd1ca03ffec73e4c49afacd700a5/app/colaboradores/mixins.py:78) [app/colaboradores/mixins.py:213](/home/ronald/codex_ws/ee17a3e9504bbd1ca03ffec73e4c49afacd700a5/app/colaboradores/mixins.py:213) |
| `get_perfil(user)` | Ordem: `is_superuser` → `admin_ti`; competência de maior prioridade entre setores ativos dos grupos; `Colaborador.perfil`; fallback `is_staff` → `dp_rh`; padrão `colaborador`. [app/colaboradores/mixins.py:110](/home/ronald/codex_ws/ee17a3e9504bbd1ca03ffec73e4c49afacd700a5/app/colaboradores/mixins.py:110) [app/colaboradores/mixins.py:154](/home/ronald/codex_ws/ee17a3e9504bbd1ca03ffec73e4c49afacd700a5/app/colaboradores/mixins.py:154) |
| Opções na criação de usuários | **Supervisão** atribui `gestor` e os grupos de setores de supervisão existentes. **DP** atribui `dp_rh` e os grupos de DP existentes. **Chefe** combina os dois conjuntos, com `is_superuser=False`. **[nome]** usa o grupo `admin_ti` e ativa `is_superuser`. A criação grava grupos e flags. Com setor DP ativo, **Chefe** resolve para `dp`, que tem prioridade sobre `supervisao`. [app/core/views_usuarios.py:35](/home/ronald/codex_ws/ee17a3e9504bbd1ca03ffec73e4c49afacd700a5/app/core/views_usuarios.py:35) [app/core/views_usuarios.py:295](/home/ronald/codex_ws/ee17a3e9504bbd1ca03ffec73e4c49afacd700a5/app/core/views_usuarios.py:295) [app/colaboradores/mixins.py:59](/home/ronald/codex_ws/ee17a3e9504bbd1ca03ffec73e4c49afacd700a5/app/colaboradores/mixins.py:59) |
| Gerência e leitores | O juiz atual tem um ramo geral compartilhado, sem perfil exclusivo `gerencia`. `get_postos_visiveis` e `get_colaboradores_visiveis` leem o perfil efetivo. O dashboard usa `tem_acao('ver_dashboard_gestao')` para a entrada e encaminha `supervisor_posto` ao painel próprio. Chamados também usa `is_staff` ou os grupos legados `dp_rh`, `gestor`, `admin_ti` para acesso ao painel de gestão. [app/colaboradores/mixins.py:209](/home/ronald/codex_ws/ee17a3e9504bbd1ca03ffec73e4c49afacd700a5/app/colaboradores/mixins.py:209) [app/colaboradores/mixins.py:247](/home/ronald/codex_ws/ee17a3e9504bbd1ca03ffec73e4c49afacd700a5/app/colaboradores/mixins.py:247) [app/core/views.py:159](/home/ronald/codex_ws/ee17a3e9504bbd1ca03ffec73e4c49afacd700a5/app/core/views.py:159) [app/core/views.py:229](/home/ronald/codex_ws/ee17a3e9504bbd1ca03ffec73e4c49afacd700a5/app/core/views.py:229) [app/chamados/views.py:24](/home/ronald/codex_ws/ee17a3e9504bbd1ca03ffec73e4c49afacd700a5/app/chamados/views.py:24) [app/chamados/views.py:731](/home/ronald/codex_ws/ee17a3e9504bbd1ca03ffec73e4c49afacd700a5/app/chamados/views.py:731) |

### 2. `get_postos_visiveis`

| Ramo ou chamada | Comportamento |
|---|---|
| Assinatura | `get_postos_visiveis(user)` retorna um `QuerySet` de `Posto`. [app/colaboradores/mixins.py:200](/home/ronald/codex_ws/ee17a3e9504bbd1ca03ffec73e4c49afacd700a5/app/colaboradores/mixins.py:200) |
| Geral | Todos os postos ativos, sem filtro de empresa, para `admin_ti`, `dp_rh`, `dp`, `rh`, `financeiro`, `juridico`, `seguranca`, `comercial`, `ti`, `gestor_regional`. Superusuário entra via `admin_ti`. [app/colaboradores/mixins.py:163](/home/ronald/codex_ws/ee17a3e9504bbd1ca03ffec73e4c49afacd700a5/app/colaboradores/mixins.py:163) [app/colaboradores/mixins.py:210](/home/ronald/codex_ws/ee17a3e9504bbd1ca03ffec73e4c49afacd700a5/app/colaboradores/mixins.py:210) |
| Supervisão | `supervisao` recebe postos ativos das empresas dos setores ativos de supervisão dos seus grupos. `supervisor_posto` recebe postos ativos vinculados por `PostoSupervisor.ativo=True`. [app/colaboradores/mixins.py:213](/home/ronald/codex_ws/ee17a3e9504bbd1ca03ffec73e4c49afacd700a5/app/colaboradores/mixins.py:213) |
| Demais perfis | Próprio posto, inclusive se inativo. Sem posto, queryset vazio. [app/colaboradores/mixins.py:229](/home/ronald/codex_ws/ee17a3e9504bbd1ca03ffec73e4c49afacd700a5/app/colaboradores/mixins.py:229) |
| Duas chamadas diretas localizadas | `core.views.dashboard_supervisor`, rota `/supervisor/`, usa os postos para buscar colaboradores ativos. `get_colaboradores_visiveis` chama o juiz para `gestor_regional` e `supervisor_posto`. O ramo `supervisao` desse segundo helper aplica seu próprio filtro por empresa. [app/core/urls.py:28](/home/ronald/codex_ws/ee17a3e9504bbd1ca03ffec73e4c49afacd700a5/app/core/urls.py:28) [app/core/views.py:354](/home/ronald/codex_ws/ee17a3e9504bbd1ca03ffec73e4c49afacd700a5/app/core/views.py:354) [app/colaboradores/mixins.py:251](/home/ronald/codex_ws/ee17a3e9504bbd1ca03ffec73e4c49afacd700a5/app/colaboradores/mixins.py:251) |

### 3. Praça, Base e Regional

| Item | Evidência |
|---|---|
| `Posto.praca` | FK obrigatória para `Praca`, com `on_delete=PROTECT`. `Praca` tem `nome`, `cidade`, `estado` e `ativa`. [app/colaboradores/models.py:177](/home/ronald/codex_ws/ee17a3e9504bbd1ca03ffec73e4c49afacd700a5/app/colaboradores/models.py:177) [app/colaboradores/models.py:230](/home/ronald/codex_ws/ee17a3e9504bbd1ca03ffec73e4c49afacd700a5/app/colaboradores/models.py:230) |
| Base e Regional | Cadastro próprio de `Base` ou `Regional` [nao verificado]. Os cadastros próximos encontrados são `Praca` e `Setor`. `Setor` tem nome e empresa. `gestor_regional` é uma choice de perfil. [app/colaboradores/models.py:177](/home/ronald/codex_ws/ee17a3e9504bbd1ca03ffec73e4c49afacd700a5/app/colaboradores/models.py:177) [app/colaboradores/models.py:284](/home/ronald/codex_ws/ee17a3e9504bbd1ca03ffec73e4c49afacd700a5/app/colaboradores/models.py:284) [app/colaboradores/models.py:604](/home/ronald/codex_ws/ee17a3e9504bbd1ca03ffec73e4c49afacd700a5/app/colaboradores/models.py:604) |
| `A definir` | O relato histórico identifica o rótulo como praça sem nome no cadastro. A tabela de postos renderiza `p.praca`, cujo texto vem de `Praca.nome` e `estado`. Origem do registro operacional [nao verificado]. [app/docs/RELATO-ARQUIVO.md:11867](/home/ronald/codex_ws/ee17a3e9504bbd1ca03ffec73e4c49afacd700a5/app/docs/RELATO-ARQUIVO.md:11867) [app/templates/colaboradores/partials/_postos_tabela.html:20](/home/ronald/codex_ws/ee17a3e9504bbd1ca03ffec73e4c49afacd700a5/app/templates/colaboradores/partials/_postos_tabela.html:20) [app/colaboradores/models.py:193](/home/ronald/codex_ws/ee17a3e9504bbd1ca03ffec73e4c49afacd700a5/app/colaboradores/models.py:193) |
| `T` | O teste `ToleranciaExcedente` cria explicitamente uma praça `T`. Origem do `T` operacional [nao verificado]. [app/ponto/tests/test_tolerancia_excedente.py:16](/home/ronald/codex_ws/ee17a3e9504bbd1ca03ffec73e4c49afacd700a5/app/ponto/tests/test_tolerancia_excedente.py:16) |

### 4. Telas de cadastro

| Referência | Onde fica |
|---|---|
| Posto e praça | Rotas de lista, criação e edição em `colaboradores/urls.py`. Views `form_posto` e `form_praca`, com templates `posto_form.html` e `praca_form.html`. [app/colaboradores/urls.py:32](/home/ronald/codex_ws/ee17a3e9504bbd1ca03ffec73e4c49afacd700a5/app/colaboradores/urls.py:32) [app/colaboradores/views.py:583](/home/ronald/codex_ws/ee17a3e9504bbd1ca03ffec73e4c49afacd700a5/app/colaboradores/views.py:583) [app/colaboradores/views.py:739](/home/ronald/codex_ws/ee17a3e9504bbd1ca03ffec73e4c49afacd700a5/app/colaboradores/views.py:739) |
| Entidade com nome e várias praças | Cadastro de **Sindicato**. O formulário tem campo de nome e checkboxes de praças. `form_sindicato` lê `request.POST.getlist('pracas')`. [app/core/urls.py:46](/home/ronald/codex_ws/ee17a3e9504bbd1ca03ffec73e4c49afacd700a5/app/core/urls.py:46) [app/templates/core/config/sindicato_form.html:9](/home/ronald/codex_ws/ee17a3e9504bbd1ca03ffec73e4c49afacd700a5/app/templates/core/config/sindicato_form.html:9) [app/templates/core/config/sindicato_form.html:41](/home/ronald/codex_ws/ee17a3e9504bbd1ca03ffec73e4c49afacd700a5/app/templates/core/config/sindicato_form.html:41) [app/core/views_config.py:273](/home/ronald/codex_ws/ee17a3e9504bbd1ca03ffec73e4c49afacd700a5/app/core/views_config.py:273) |
| Vínculo usuário → entidade | **Usuários e Permissões**, em `/configuracoes/usuarios-ad/`. A ficha do usuário tem controles de vincular e desvincular setor, tratados por `vincular_setor_usuario`. [app/core/urls.py:65](/home/ronald/codex_ws/ee17a3e9504bbd1ca03ffec73e4c49afacd700a5/app/core/urls.py:65) [app/templates/core/config/_ficha_usuario.html:38](/home/ronald/codex_ws/ee17a3e9504bbd1ca03ffec73e4c49afacd700a5/app/templates/core/config/_ficha_usuario.html:38) [app/core/views_usuarios.py:191](/home/ronald/codex_ws/ee17a3e9504bbd1ca03ffec73e4c49afacd700a5/app/core/views_usuarios.py:191) |
| Supervisor | A Gestão de Usuários dos colaboradores edita `supervisor_posto` pelo seletor de perfil. Tela dedicada ao vínculo `PostoSupervisor` [nao verificado]. [app/colaboradores/urls.py:56](/home/ronald/codex_ws/ee17a3e9504bbd1ca03ffec73e4c49afacd700a5/app/colaboradores/urls.py:56) [app/colaboradores/views.py:1512](/home/ronald/codex_ws/ee17a3e9504bbd1ca03ffec73e4c49afacd700a5/app/colaboradores/views.py:1512) [app/templates/colaboradores/gestao_usuarios.html:33](/home/ronald/codex_ws/ee17a3e9504bbd1ca03ffec73e4c49afacd700a5/app/templates/colaboradores/gestao_usuarios.html:33) |

Leitura estática do snapshot, sem escrita ou consulta ao banco. Hash Git [nao verificado].

## 03/12 11:20 · sessao 0ce2a38adb2a · INVENTARIO-PELA-REGRA · sonda · origem=Code

A última linha do anexo termina com `... "fonte_intervalo_juiz": "duracao declarada"}---- FIM DO DADO ----` (`S2`, `colab_id=195`). O marcador esperado `FIM S2=.. S3=.. S4=..` está ausente. Conclusão da sonda [nao verificado].

## 03/12 11:18 · sessao af10eff5489b · ESCOPO-POR-PRACA · leitura · origem=Code

**RESUMO — (a) 33 leitores para usuário e (b) 17 usos internos sem `get_postos_visiveis`, conforme as tabelas.**

`app/core/views.py:652` conta todos os postos ativos, sem recorte por empresa. `app/core/views.py:846` lista os ativos e aplica empresa somente quando selecionada. A grade do painel operacional e seus lotes têm uma terceira consulta, compartilhada, com filtro opcional de empresa. O `dashboard_supervisor` usa `get_postos_visiveis(request.user)`. `app/core/views.py:611–617`, `app/core/views.py:635–656`, `app/core/views.py:846–848`, `app/core/services/painel_op.py:274–277`, `app/core/views.py:354–356`

**Censo.** O diretório foi lido com `--no-index`. SHA pelo Git e permissões efetivas no banco [nao verificado]. A busca ampla retornou **3.567 linhas brutas**, das quais **630** após retirar testes e migrações. A busca literal de `Posto.objects` retornou **55 linhas** com o mesmo filtro. Os totais do resumo contam cada lista ou bloco de KPI uma vez por categoria. Página, fragmentos e lotes que compartilham a montagem ficam na mesma linha. `app/core/views.py:605–621`, `app/core/views.py:632–656`

```bash
git grep -n -w --no-index -e Posto -e PostoSupervisor -e get_postos_visiveis \
  -e posto_set -e postos -e 'posto__[[:alnum:]_]*' \
  -e 'colaborador__posto[[:alnum:]_]*' \
  -- '*.py' '*.html' '*.js' '*.sql' '*.sh' | wc -l

git grep -n -w --no-index -e Posto -e PostoSupervisor -e get_postos_visiveis \
  -e posto_set -e postos -e 'posto__[[:alnum:]_]*' \
  -e 'colaborador__posto[[:alnum:]_]*' \
  -- '*.py' '*.html' '*.js' '*.sql' '*.sh' \
  ':!**/tests/**' ':!**/migrations/**' ':!**/test*.py' | wc -l

git grep -n -w --no-index -F 'Posto.objects' \
  -- '*.py' ':!**/tests/**' ':!**/migrations/**' ':!**/test*.py' | wc -l
```

### (a) Tela, KPI, export ou API que abastece usuário

Nas linhas com ação RBAC, vale a permissão efetiva da conta ou o passe de superusuário. Os perfis entre parênteses são os padrões de semeadura. **Copiloto** indica login e qualquer ação da união do mapa, com acesso de serviço por token. O pedido ao serviço leva cliente, pergunta e histórico. `app/colaboradores/mixins.py:322–331`, `app/colaboradores/mixins.py:354–386`, `app/core/ia_acoes.py:22–69`, `app/core/views_ia.py:857–866`, `app/core/views_ia.py:907–910`, `app/api/views_mensageria.py:33–38`

| Arquivo:linha | Função/view | O que chega ao usuário | Juiz? | Acesso |
|---|---|---|---|---|
| `app/core/views.py:652` | `painel_operacional` | Total global de ativos usado no KPI de cobertura, sem escala e percentual. | Não | Login + `ver_painel_situacional` (`supervisao`, `dp`, `ti`). `app/core/views.py:624–627` |
| `app/core/views.py:846` | `painel_tv` | Lista de postos ativos e cobertura por posto, com empresa opcional. | Não | Login + `ver_painel_situacional` (`supervisao`, `dp`, `ti`). `app/core/views.py:752–755` |
| `app/core/services/painel_op.py:274` | `montar_painel_operacional` | Cartões por posto, com cobertura, pessoas em turno, geofence e chamados. Abastece página e lotes. | Não | Login + `ver_painel_situacional` (`supervisao`, `dp`, `ti`). `app/core/views.py:592–617`, `app/core/views.py:624–640` |
| `app/core/busca.py:173` | `_posto` → `buscar` | Autocomplete de posto para âncora de pauta. A mesma busca resolve candidatos no Copiloto. | Não | Login + GET + `is_staff` na busca web. Copiloto na busca de semana. `app/core/views.py:87–103`, `app/templates/core/_copiloto.html:507–520`, `app/api/views_mensageria.py:2084`, `app/api/views_mensageria.py:2110–2117` |
| `app/core/views_config.py:530` | `saude_sistema` | Total de postos ativos. | Não | Login + `ver_saude_sistema` (`ti`). `app/core/views_config.py:512–515` |
| `app/colaboradores/views.py:275` | `painel_vinculo` | Seletor de postos ativos no painel lateral de vínculo. `app/templates/colaboradores/partials/painel_vinculo.html:120` | Não | `ver_cadastro` (`supervisao`, `dp`, `ti`). `app/colaboradores/views.py:268–271` |
| `app/colaboradores/views.py:709` | `lista_postos` | Cadastro filtrável por empresa, praça e status, com total de pessoas ativas por posto. `app/colaboradores/views.py:710–735`, `app/templates/colaboradores/partials/_postos_tabela.html:29` | Não | Login + `ver_postos` (`supervisao`, `ti`). `app/colaboradores/views.py:705–708` |
| `app/colaboradores/views.py:626` | `painel_posto` | Lista e total de pessoas ativas no posto aberto. Inclusão e remoção reapresentam o painel. `app/templates/colaboradores/partials/painel_posto.html:45–47`, `app/colaboradores/views.py:679`, `app/colaboradores/views.py:702` | Não | Login + `ver_postos` e `ver_cadastro` (`supervisao`, `ti`). `app/colaboradores/views.py:619–627` |
| `app/colaboradores/views.py:1147` | `admitir_colaborador` | Seletor de postos ativos na admissão. `app/templates/colaboradores/admitir.html:80` | Não | `editar_cadastro` (`dp`, `ti`). `app/colaboradores/views.py:1143–1145` |
| `app/colaboradores/views.py:1290` | `editar_colaborador` | Seletor de postos ativos na edição. `app/templates/colaboradores/editar.html:219` | Não | Login + `editar_cadastro` (`dp`, `ti`). `app/colaboradores/views.py:1284–1287` |
| `app/colaboradores/views.py:1816` | `lista_beneficios` | Sugestões de nomes distintos de postos ligados a colaboradores ativos. `app/colaboradores/views.py:1817–1819`, `app/templates/colaboradores/beneficios_lista.html:57` | Não | Login + `ver_beneficios` (`dp`, `ti`). `app/colaboradores/views.py:1727–1730` |
| `app/templates/colaboradores/empresas.html:40` | `lista_empresas` | `e.postos.count`, total de postos por empresa. | Não | Login + `ver_cadastro` (`supervisao`, `dp`, `ti`). `app/colaboradores/views.py:501–506` |
| `app/templates/colaboradores/pracas.html:31` | `lista_pracas` | `p.postos.count`, total de postos por praça. | Não | Login + `ver_cadastro` (`supervisao`, `dp`, `ti`). `app/colaboradores/views.py:574–579` |
| `app/ponto/worklist.py:49`, `app/ponto/worklist.py:77` | `painel_inconsistencias_posto` | Inconsistências agrupadas por posto e total de postos com lacunas. `app/colaboradores/views.py:3098–3106` | Não | Login + `ver_inconsistencias` (`supervisao`, `dp`, `ti`). `app/colaboradores/views.py:3090–3097` |
| `app/colaboradores/admin.py:32` | `PostoAdmin` | Lista do Django admin por nome, empresa, praça e status. | Não | Staff ativo com permissão Django de visualização do modelo, via admin. `app/config/urls.py:24`, `app/core/admin.py:53–75` |
| `app/colaboradores/admin.py:92` | `DeviceColaboradorAdmin` | Autocomplete de posto no cadastro de aparelho, com pesquisa por nome do `PostoAdmin`. `app/colaboradores/admin.py:32–36` | Não | Staff ativo com permissão Django de visualização de `Posto` no autocomplete. `app/config/urls.py:24`, `app/colaboradores/admin.py:74–93` |
| `app/comunicados/views.py:123` | `console` | Seletor de posto para definir destinatários de comunicado. `app/templates/comunicados/console.html:67` | Não | Login + `gerir_comunicados` (`supervisao`, `dp`, `ti`). `app/comunicados/views.py:91–100` |
| `app/escala/views_plano_folgas.py:45` | `plano_folgas` | Seletor de postos com escala ativa de colaboradores da empresa selecionada. | Não | Login + `user_passes_test` com `ver_escalas` (`supervisao`, `dp`, `ti`). `app/escala/views_plano_folgas.py:18–30` |
| `app/ferias/views.py:52` | `lista_ferias` | Sugestões de posto no filtro de férias. `app/templates/ferias/lista.html:33–35` | Não | Login + `ver_ferias` (`supervisao`, `dp`, `ti`). `app/ferias/views.py:22–25` |
| `app/inteligencia/views.py:67` | `index` | KPIs de total de postos, sem GPS e sem colaborador. `app/inteligencia/views.py:107–109` | Não | Login + `ver_dashboard_gestao` (`supervisao`, `dp`, `ti`). `app/inteligencia/views.py:24–28`, `app/inteligencia/views.py:53–55` |
| `app/inteligencia/views.py:213` | `api_kpi` | Listas dos três modais de postos em Inteligência. `app/inteligencia/views.py:300–316` | Não | Login + `ver_dashboard_gestao` (`supervisao`, `dp`, `ti`). `app/inteligencia/views.py:24–28`, `app/inteligencia/views.py:200–202` |
| `app/relatorios/views.py:909` | `filtro_search_ajax` | Autocomplete de postos no caderno de espelhos, com quantidade de pessoas por opção. `app/relatorios/views.py:873–879`, `app/relatorios/views.py:909–914` | Não | `ver_relatorios` (`supervisao`, `dp`, `ti`). `app/relatorios/views.py:885–886` |
| `app/relatorios/views.py:1567` | `relatorio_builder` | Seletor de postos das empresas retornadas por `empresas_visiveis()`. `app/templates/relatorios/builder.html:24–25` | Não | Login + `ver_relatorios` (`supervisao`, `dp`, `ti`). `app/relatorios/views.py:19–22`, `app/relatorios/views.py:1494–1497` |
| `app/relatorios/views.py:1504`, `app/relatorios/views.py:1427` | `_grupos_por_posto` → `relatorio_builder` | CSV e PDF opcionais agrupados pela lotação cadastral, com total por grupo no PDF. `app/relatorios/views.py:1484–1488`, `app/relatorios/views.py:1547–1562` | Não | Login + `ver_relatorios` (`supervisao`, `dp`, `ti`). `app/relatorios/views.py:19–22`, `app/relatorios/views.py:1494–1497` |
| `app/relatorios/views.py:1650` | `_pilulas` → `ranking_furos` | Filtro de posto com percentual de furos e quantidade de colaboradores. `app/relatorios/views.py:1643–1659`, `app/relatorios/views.py:1711` | Não | `is_staff`. `app/relatorios/views.py:1662–1667` |
| `app/folha/views_retrato.py:301` | `retrato_folha` | Seletor dos postos do universo do retrato, via cadastro ou escala. `app/folha/views_retrato.py:104–121` | Não | Login + `ver_folha` (`dp`, `ti`). `app/folha/views_retrato.py:251–258` |
| `app/holerite/views.py:463` | `drawer_celula` | Seletor dos postos da célula de empresa e competência, via escala ou cadastro. `app/holerite/views.py:306–312`, `app/holerite/views.py:445–453` | Não | Login + `ver_folha` (`dp`, `ti`). `app/holerite/views.py:414–423` |
| `app/chamados/services/disputa_emissao.py:343` | `gerar_perguntas_disputa` | Opções gravadas de postos ativos da empresa para o seletor da pergunta no fio e no app. `app/chamados/services/disputa_emissao.py:448–458`, `app/templates/chamados/partials/_card_atendimento.html:153–160` | Não | Colaborador autenticado, no próprio atendimento ou na API `IsAuthenticated`. `app/chamados/views.py:566–577`, `app/api/views.py:2536–2554` |
| `app/api/views_mensageria.py:611` | `api_mensageria_saude` | Ranking de postos com pior preenchimento e contagem de postos sem medida. `app/api/views_mensageria.py:608–626`, `mensageria/nucleo/ferramentas.py:380` | Não | Copiloto. Token na API. `app/api/views_mensageria.py:581–594` |
| `app/api/views_mensageria.py:1302` | `_postos_sem_coordenada` | Lista e total de postos ativos sem coordenadas nas pendências de cadastro. `app/api/views_mensageria.py:1271`, `mensageria/nucleo/ferramentas.py:1373` | Não | Copiloto. Token na API. `app/api/views_mensageria.py:1207–1215` |
| `app/escala/services/semana_do_posto.py:229` | `contador_por_posto` | Ranking semanal de postos com dias sem explicação e pares prováveis. `app/api/views_mensageria.py:2091–2102` | Não | Copiloto. Token na API. `app/api/views_mensageria.py:2067–2085`, `mensageria/nucleo/ferramentas.py:422` |
| `app/api/views_mensageria.py:2118` | `api_mensageria_semana_do_posto`, com termo | Totais de pessoas, dias sem explicação e batidas sem previsão para o posto selecionado. `app/api/views_mensageria.py:2122–2136` | Não | Copiloto. Token na API. `app/api/views_mensageria.py:2067–2085` |
| `app/colaboradores/services/geofence_raios.py:41` | `raios_fora_do_padrao` → revisão semanal | Totais e amostras de postos com problemas de cerca ou raio. `app/colaboradores/services/geofence_raios.py:78–102`, `app/escala/services/fase_12x36.py:274`, `app/api/views_mensageria.py:2227–2232` | Não | Copiloto. Token na API. `app/api/views_mensageria.py:2204–2216`, `mensageria/nucleo/ferramentas.py:411` |

Duas listas ficam no contexto de renderização, fora do total de saídas visíveis. `vincular_colaboradores` carrega `postos`, mas a tabela usa o posto de cada colaborador. `gestao_he` carrega as opções de posto, mas o formulário atual exibe empresa, competência e busca. `app/colaboradores/views.py:56`, `app/colaboradores/views.py:126–135`, `app/templates/colaboradores/partials/vinculo_row.html:16–21`, `app/ponto/views.py:981–989`, `app/templates/ponto/gestao_he.html:26–35`

### (b) Cron, comando, motor ou serviço interno

| Arquivo:linha | Função/entrada | Uso | Juiz? |
|---|---|---|---|
| `app/api/views_mensageria.py:439` | `api_mensageria_sinais` | Lista postos sem coordenadas para o coletor de sinais, com total de ativos por posto. `mensageria/nucleo/management/commands/coletar_sinais.py:18` | Não |
| `app/colaboradores/management/commands/backfill_municipio_posto.py:53` | `_rodar` | Varre postos ativos e conta os que têm município. `app/colaboradores/management/commands/backfill_municipio_posto.py:70–73` | Não |
| `app/inteligencia/management/commands/gerar_alertas.py:145` | `handle` | Conta postos vazios para alerta do cron. `app/config/crons.py:746` | Não |
| `app/ponto/management/commands/checklist_golive.py:77` | `handle` | Conta postos ativos, sem GPS e com nome provisório. `app/ponto/management/commands/checklist_golive.py:77–79` | Não |
| `app/ponto/management/commands/detectar_vinculo_divergente.py:36` | `handle` | Conta postos ativos sem latitude. | Não |
| `app/ponto/management/commands/reconciliar_alertas_geofence.py:32` | `handle` | Mapa de coordenadas e raios de postos para reconciliar alertas. | Não |
| `app/ponto/management/commands/zerar_dados_operacionais.py:64` | `handle` | Total de postos no inventário do comando. | Não |
| `app/ponto/services/vinculo_na_lista.py:48` | `achar` | Lista de postos geolocalizados para detectar vínculo divergente. `app/ponto/management/commands/detectar_vinculo_divergente.py:34–35` | Não |
| `app/ponto/services/pautas_do_esmeril.py:31`, `app/ponto/services/pautas_do_esmeril.py:74` | `alvo_da_lavra` → `sincronizar` | Agrupa por posto e ação e carrega os postos das pautas automáticas. | Não |
| `app/colaboradores/services/feriado_do_posto.py:95` | `presenca_em_feriado` | Percentuais por posto para o comando de sugestões de feriado. `app/colaboradores/services/feriado_do_posto.py:114–145`, `app/colaboradores/management/commands/marcar_feriado_do_posto.py:50–64` | Não |
| `app/colaboradores/management/commands/marcar_feriado_do_posto.py:112` | `_marcar` | Contagens de chamados, vínculos e células afetadas no posto escolhido. `app/colaboradores/management/commands/marcar_feriado_do_posto.py:79–101`, `app/colaboradores/management/commands/marcar_feriado_do_posto.py:129–141` | Não |
| `app/escala/services/furos_diarios.py:118`, `app/escala/services/furos_diarios.py:159` | `ranking` | Agregado de furos no eixo posto. Chamador de produção [nao verificado]. | Não |
| `app/escala/services/meio_periodo.py:152`, `app/escala/services/meio_periodo.py:187` | `observado_meio_periodo` | Lista e total de postos com sinal de meio período, via API com token. Chamador humano [nao verificado]. `app/api/views_mensageria.py:1374–1399`, `eval/oraculo.py:77` | Não |
| `app/inteligencia/calculadores.py:38`, `app/inteligencia/calculadores.py:77` | `preenchimento_espelho` | Métrica por posto para o snapshot do cron. `app/inteligencia/calculadores.py:99–105`, `app/config/crons.py:400` | Não |
| `app/escala/services/cadastro_realidade.py:850`, `app/escala/services/cadastro_realidade.py:1170` | `lista` | Agrupamento `dados['postos']` consumido pela vigia e pelos comandos. A tela e o PDF usam posto como coluna da lista de pessoas. `app/chamados/services/vigia_fio.py:198`, `app/escala/management/commands/fechar_avisos_regua_na_lista.py:30`, `app/escala/services/cadastro_realidade.py:943–945` | Não |
| `app/ponto/management/commands/worklist_dp.py:20` | `handle` | Saída de console com lacunas por posto, pelo agrupador do painel. `app/ponto/management/commands/worklist_dp.py:22–30`, `app/ponto/worklist.py:77` | Não |
| `app/ponto/management/commands/vigiar_familia_escala.py:33` | `handle` | Reusa o diagnóstico de raio e cerca na vigia semanal. `app/escala/services/fase_12x36.py:274`, `app/colaboradores/services/geofence_raios.py:41` | Não |

### Juiz, vínculo de supervisão e praça

| Item | O que existe |
|---|---|
| Assinatura e resolução de perfil | `get_postos_visiveis(user)` retorna queryset de `Posto`. `get_perfil(user)` resolve, em ordem, superusuário como `admin_ti`, competência prioritária de Setor ativo via grupo, perfil cadastral, staff como `dp_rh` e padrão `colaborador`. `app/colaboradores/mixins.py:110–123`, `app/colaboradores/mixins.py:154–179`, `app/colaboradores/mixins.py:200–212` |
| Ramos do juiz | `admin_ti`, `dp_rh`, `dp`, `rh`, `financeiro`, `juridico`, `seguranca`, `comercial`, `ti` e `gestor_regional` veem todos os postos ativos. `supervisao` vê os ativos das empresas de seus Setores ativos de supervisão. `supervisor_posto` vê postos ativos com vínculo ativo em `PostoSupervisor`, com retorno vazio em caso de exceção. O ramo restante devolve o posto cadastral mesmo se inativo, ou vazio. `app/colaboradores/mixins.py:209–235` |
| Quem usa o juiz | `dashboard_supervisor` **sim**, diretamente. `get_colaboradores_visiveis` **sim**, nos ramos `gestor_regional` e `supervisor_posto`. `app/core/views.py:354–356`, `app/colaboradores/mixins.py:258–260` |
| `PostoSupervisor` e leitores | Modelo com FK para colaborador de perfil `supervisor_posto`, FK para `Posto`, flag `ativo` e par supervisor/posto único. As leituras ORM localizadas são o juiz e `furos_diarios.ranking` no eixo `supervisor`. Chamador de produção desse eixo [nao verificado]. `app/colaboradores/models.py:646–664`, `app/colaboradores/mixins.py:223–225`, `app/escala/services/furos_diarios.py:140–152` |
| Praça e cidade no posto | `Posto.praca` é FK obrigatória, `Posto.municipio` é FK opcional e `Posto.cidade` é texto opcional. As relações reversas de empresa, praça e município se chamam `postos`. `app/colaboradores/models.py:221`, `app/colaboradores/models.py:230–231`, `app/colaboradores/models.py:237` |
| Cadastro de praça | Existe. `Praca` tem nome, cidade e UF. Há lista com `ver_cadastro`, criação e edição com `editar_cadastro`, além de registro no Django admin. `app/colaboradores/models.py:177–180`, `app/colaboradores/urls.py:32–34`, `app/colaboradores/views.py:574–611`, `app/colaboradores/admin.py:22–29` |

## 03/12 11:16 · sessao 972b8fe4d467 · - · - · origem=Ronald (tmux)

`get_postos_visiveis(user)` fica em `app/colaboradores/mixins.py:200`. `get_perfil` resolve superuser como `admin_ti`, depois competência de Setor, perfil cadastral e fallback de staff ou colaborador (`app/colaboradores/mixins.py:154–179`). O juiz retorna todos os ativos para os perfis globais (`:209–212`), ativos das empresas dos Setores ativos da supervisão (`:213–220`), ativos dos vínculos ativos de `supervisor_posto` (`:221–228`) ou apenas o posto cadastral, mesmo inativo, com fallback vazio (`:229–235`). Aplicação direta no dashboard em `app/core/views.py:354` e indireta em `app/colaboradores/mixins.py:259`.

`PostoSupervisor` fica em `app/colaboradores/models.py:646–664`, com par único supervisor/posto e flag `ativo`. Os leitores ORM localizados são `app/colaboradores/mixins.py:223` e `app/escala/services/furos_diarios.py:143`, este último no ranking por supervisor. `app/core/portas.py:83` registra a entidade no inventário.

`Posto` tem FK obrigatória `praca` em `app/colaboradores/models.py:230`, FK opcional `municipio` em `:231` e texto opcional `cidade` em `:237`. `Praca` tem nome, cidade e UF em `:177–180`. O cadastro existe nas rotas `app/colaboradores/urls.py:32–34`, com leitura controlada por `ver_cadastro` e criação/edição por `editar_cadastro` em `app/colaboradores/views.py:574–611`, e no admin em `app/colaboradores/admin.py:22–29`.

As listas e contadores indiretos localizados, sem juiz, incluem Empresas e Praças (`app/templates/colaboradores/empresas.html:40`, `app/templates/colaboradores/pracas.html:31`), benefícios (`app/colaboradores/views.py:1816`), inconsistências por posto (`app/colaboradores/views.py:3099`, `app/ponto/worklist.py:49`), painel lateral de um posto (`app/colaboradores/views.py:626`, `app/templates/colaboradores/partials/painel_posto.html:46`), retrato da folha (`app/folha/views_retrato.py:301`), entrega de holerites (`app/holerite/views.py:463`), gestão HE (`app/ponto/services/gestao_he.py:293`, `app/ponto/views.py:986`), builder PDF/CSV agrupado (`app/relatorios/views.py:1427`, `:1486`, `:1551`, `:1562`) e autocomplete Django de aparelho (`app/colaboradores/admin.py:92`).

A mensageria entrega ao copiloto a saúde por posto (`app/api/views_mensageria.py:611`, `mensageria/nucleo/ferramentas.py:380`), pendências sem GPS (`app/api/views_mensageria.py:1302`, `mensageria/nucleo/ferramentas.py:1373`), semana por posto (`app/escala/services/semana_do_posto.py:229`, `mensageria/nucleo/ferramentas.py:422`) e revisão de geofence (`app/colaboradores/services/geofence_raios.py:41`, `app/api/views_mensageria.py:2231`, `mensageria/nucleo/ferramentas.py:411`). O login e a permissão de copiloto são conferidos em `app/core/views_ia.py:857–866` e `app/core/ia_acoes.py:63–69`.

Entre os internos, `preenchimento_espelho` gera snapshot por posto (`app/inteligencia/calculadores.py:38`, `:77`, `:100`, `app/config/crons.py:400`). A sugestão de feriado por posto é lida no comando (`app/colaboradores/services/feriado_do_posto.py:95`, `app/colaboradores/management/commands/marcar_feriado_do_posto.py:50`). A API de sinais abastece o coletor (`app/api/views_mensageria.py:439`, `mensageria/nucleo/management/commands/coletar_sinais.py:3`). O comando de worklist reaproveita o agrupador do painel (`app/ponto/management/commands/worklist_dp.py:12`), e a vigia de escala reaproveita o diagnóstico de geofence da revisão (`app/ponto/management/commands/vigiar_familia_escala.py:33`). O meio período agrupa por posto em `app/escala/services/meio_periodo.py:152`, `:188`, com API de serviço em `app/api/views_mensageria.py:1374`, e chamador humano [nao verificado].

`git grep --no-index -n -w -e Posto -e posto_set -e get_postos_visiveis -e PostoSupervisor -- '*.py' '*.html' ':!**/tests/**' ':!**/migrations/**' ':!**/test*.py' | wc -l` retornou 319 linhas de busca, entre elas 55 com `Posto.objects` [nao verificado no histórico Git].

## 03/12 11:15 · sessao fe1c41890211 · - · - · origem=Ronald (tmux)

Fora de `app/core`, identifiquei 28 sítios com saída para usuário e 12 usos internos sob a regra de uma linha por função que monta a lista ou KPI. Esse recorte inclui o Copiloto, o admin Django e seletores derivados de relações. O censo literal retornou 55 linhas com `Posto.objects` e o ampliado retornou 630 linhas candidatas, conforme os comandos enviados.

- Os contadores reversos de postos aparecem em `app/templates/colaboradores/empresas.html:40` e `app/templates/colaboradores/pracas.html:31`.
- O seletor de postos de Vínculos está no painel lateral, em `app/colaboradores/views.py:275` e `app/templates/colaboradores/partials/painel_vinculo.html:120`. A consulta de `app/colaboradores/views.py:56` só entrega o queryset ao contexto da tela principal, cujas linhas exibem o posto atual do colaborador. `app/colaboradores/views.py:121`, `app/templates/colaboradores/partials/vinculos_tabela.html:1`, `app/templates/colaboradores/partials/vinculo_row.html:16`.
- O seletor de disputa usa postos ativos da empresa do colaborador e fica gravado nas opções da pergunta, servidas no fio e na API do colaborador. `app/chamados/services/disputa_emissao.py:343`, `app/chamados/services/disputa_emissao.py:448`, `app/templates/chamados/partials/_card_atendimento.html:153`, `app/api/views.py:2538`, `app/api/views.py:2578`.
- `PostoSupervisor` tem dois leitores ORM de produção encontrados, em `app/colaboradores/mixins.py:223` e `app/escala/services/furos_diarios.py:143`. O cadastro de praça tem modelo, rotas operacionais de lista/criação/edição e registro no Django admin. `app/colaboradores/models.py:177`, `app/colaboradores/urls.py:32`, `app/colaboradores/admin.py:22`.

## 03/12 11:14 · sessao 63a283568438 · INVENTARIO-PELA-REGRA · leitura · origem=Code

RESUMO — Sonda para `bin/sonda_leitura.sh`, com janela fixa de 21/10 a 20/11/2026. Ela lê o mensal da 0243, as células e a lavratura diária para a 0200 e as datas aprovadas da 8792. Contagens de produção e interseção com o CSV do DP [nao verificado]. [bin/sonda_leitura.sh:235–241; app/folha/export.py:388–397,437–462,844–848]

| Saída | Fonte na cópia |
|---|---|
| **S2 · total e unidade da 0243** | O export lê `FechamentoMensal.horas_intra_indenizada`. O mensal soma os períodos normais e de folga trabalhada. A sonda exige o mapeamento ativo para `0243` e inclui todos os fechamentos gravados com valor emitível pelo leitor do evento. [app/folha/export.py:434–462,836–843,1102–1109; app/ponto/services/fechamento.py:1125; app/ponto/motor_calculo_v2.py:363–370] |
| **S2 · dia, pausa, mínimo, cadastro e O49** | A indenização vem de `DiaPago`. Pausa e mínimos vêm da leitura em memória do espelho, pelos segmentos efetivos do motor e pelo juiz de turnos no partido. `intervalo_modo` é o campo que o cadastro usa para declarar pausa por duração. `pre_assinalada_no_juiz` indica que o juiz respondeu com a pausa cadastrada. A flag `intervalo_indenizavel` é lida separadamente para cruzar com a indenização gravada. Os quadrantes incluem todos os dias lavrados dos colabs de S2, inclusive os dias com zero. O vínculo ausente entra com `null`. [app/ponto/services/dia_pago.py:197–210,238–240,583–596,934–959; app/ponto/services/espelho.py:1205–1212,1239–1240; app/ponto/motor_calculo_v2.py:899–909,2005–2042,2092–2112,2964–2984,3165–3208,3433–3452; app/ponto/turnos.py:502–546; app/escala/models.py:103–110,243–250; app/ponto/juiz_batida.py:294–340; app/docs/BACKLOG.md:1488] |
| **S3 · célula, feriado e sindicato** | Trabalho e origem vêm da célula. Os marcos vêm do DNA, assim como o ciclo quando presente. O vínculo do dia resolve o ciclo quando o DNA não o traz. O feriado vem do calendário que alimenta o motor. A cláusula é consultada na data inicial da fatia da régua aplicada e o carimbo gravado sai junto. A cláusula histórica em si [nao verificado]. [app/escala/models.py:1682–1712; app/escala/alimentacao.py:228–286,334–358; app/ponto/management/commands/gerar_celulas.py:104–112; app/core/feriados.py:135–167; app/core/models.py:56–58; app/core/regua_cct.py:231–275,328–380,428–479; app/ponto/services/fechamento.py:332–339; app/ponto/models.py:376–383] |
| **S3 · horas e 22,0 h** | Os campos de hora vêm de `DiaPago`. HE100 de feriado já integra HE100. A sonda conta pares de células com 22,0 h trabalhadas, marca o subconjunto sem HE ou folga e também conta pares com 22,0 h de HE100 mais folga. HE100 zero nas células exige lavratura em todas as células selecionadas. O mensal tem contador próprio. [app/ponto/models.py:328–336; app/ponto/services/dia_pago.py:197–208,249–274,934–949; app/folha/export.py:437–460; app/ponto/services/fechamento.py:1073–1098] |
| **S4 · datas, tipo, situação e afastamento** | `datas_falta_janela` é o leitor da 8792 para a janela explícita. A sonda preserva ocorrências repetidas e conta também os dias distintos. Situação vem do cadastro e do leitor da tela na data de corte. Afastamento no período vem das ausências aprovadas do tipo que o juiz de afastamento reconhece. [app/folha/export.py:63–92,146–185,215–220,844–848; app/ponto/catalogo/ausencias.py:331–333; app/colaboradores/models.py:323–325; app/colaboradores/services/situacao_exibida.py:37–63; app/ponto/turnos.py:2785–2813; app/folha/export.py:54–60] |

Para a leitura em memória, a sonda passa **20/11/2026** onde o leitor legado de intervalo usaria a data corrente. Os valores de pausa, mínimo e régua dessa leitura descrevem os insumos disponíveis na execução. A coincidência com os insumos da lavratura original [nao verificado]. Conferi a sintaxe, as restrições estáticas e casos sintéticos de S2, S3 e S4 em memória. Execução pelo envelope contra o banco [nao verificado]. [app/ponto/juiz_batida.py:106–131,277–278,311–321; app/ponto/services/espelho.py:1014–1032,1205–1212; app/ponto/models.py:376–383]

```python
import json
from collections import Counter, defaultdict
from datetime import date
from itertools import combinations, product
from unittest.mock import patch

from colaboradores.models import Colaborador
from colaboradores.services.situacao_exibida import palavra
from core.regua_cct import fonte_da_regua, impressao_da_regua, regua_para
from escala.alimentacao import celulas_do_periodo, vinculos_dos_dias
from escala.models import CelulaDia, TipoEscala
from folha.export import (
    _feriado_no_mensal, _rubricas_map, ausencias_na_janela, datas_falta_janela,
    datas_no_periodo, eventos_do_fechamento_da_competencia, sai_pela_rescisao,
)
from ponto import juiz_batida
from ponto.catalogo.ausencias import descontam_vigentes
from ponto.models import Ausencia, DiaPago, FechamentoMensal
from ponto.motor_calculo_v2 import MotorTurnoPartido
from ponto.services.dia_pago import _dia_de, rubricas_do_dia, soma_da_competencia
from ponto.services.espelho import autoridade_do_periodo
from ponto.turnos import TIPOS_AFASTADO, intervalos_do_turno, turnos_do_colab

ANO, MES = 2026, 11
INI, FIM = date(2026, 10, 21), date(2026, 11, 20)
DATAS_S3 = tuple(date(ANO, MES, dia) for dia in (2, 15, 20))
CICLO = TipoEscala.CICLO_12x36
INTERVALO_CADASTRADO = juiz_batida.intervalo_cadastrado


def intervalo_com_data_fixa(tipo_escala, dia=None):
    # app/ponto/juiz_batida.py:126-131,277-278
    return INTERVALO_CADASTRADO(tipo_escala, dia=FIM if dia is None else dia)


def emitir(secao, **campos):
    print(json.dumps({"secao": secao, **campos}, ensure_ascii=False, default=str))


def mensais_s2(mensais):
    config = {}
    for cid, mensal in mensais.items():
        if not mensal.horas_intra_indenizada:
            continue
        empresa = mensal.colaborador.empresa
        if mensal.colaborador.empresa_id not in config:
            config[mensal.colaborador.empresa_id] = (
                _rubricas_map(empresa).get("intrajornada_diurna"),
                _feriado_no_mensal(MES, ANO, mensal.colaborador.empresa_id),
            )
        rubrica, feriado_no_mensal = config[mensal.colaborador.empresa_id]
        if rubrica and rubrica.codigo_fopag.zfill(4) == "0243":
            eventos = dict(eventos_do_fechamento_da_competencia(
                mensal, feriado_no_mensal=feriado_no_mensal,
            ))
            valor = eventos.get("intrajornada_diurna")
            if valor:
                yield cid, (valor, rubrica.tipo)


def ciclo_do_dia(celula, tipo_escala):
    congelado = (celula.dna or {}).get("tipo_ciclo") if celula else None
    return congelado if congelado is not None else (
        tipo_escala.tipo_ciclo if tipo_escala else None
    )


def medidas_intra(colab, autoridade, datas):
    resultado = autoridade.resultado
    por_dia = defaultdict(list)
    for periodo in (*resultado.periodos, *resultado.periodos_ft):
        dia = _dia_de(periodo, resultado.dia_da_jornada)
        if dia in datas and periodo.efetivo_saida is not None:
            contexto = (autoridade.contexto_por_periodo_ft.get(id(periodo))
                        or autoridade.contexto_por_dia.get(dia))
            if contexto is not None:
                por_dia[dia].append((periodo, contexto[0]))

    turnos_por_dia = defaultdict(list)
    if any(isinstance(m, MotorTurnoPartido) for pares in por_dia.values() for _, m in pares):
        for turno in turnos_do_colab(colab, INI, FIM):
            turnos_por_dia[turno.data_turno].append(turno)

    medidas = {}
    for dia, pares in por_dia.items():
        pares.sort(key=lambda item: item[0].entrada)
        partido = any(isinstance(m, MotorTurnoPartido) for _, m in pares)
        if partido:
            pausas = [par for t in turnos_por_dia[dia] for par in intervalos_do_turno(t)]
            pausa = pares[0][1]._intra_real(pausas) if turnos_por_dia[dia] else None
        else:
            pausa = sum(m._intra_real(p.intervalos_do_motor) for p, m in pares)

        normais = [(p, m) for p, m in pares if not p.folga_trabalhada]
        anteriores = {id(p): anterior for (anterior, _), (p, _) in zip(normais, normais[1:])}
        minimos = set()
        for p, motor in pares:
            if not p.minutos_intrajornada_indenizada:
                continue
            if isinstance(motor, MotorTurnoPartido):
                anterior = anteriores.get(id(p))
                if anterior is not None:
                    bruto = sum(q.minutos_trabalhados for q, m in normais if m is motor)
                    minimos.add(motor._intra_minima(anterior.saida, bruto))
            else:
                bruto = (p.efetivo_saida - p.efetivo_entrada).total_seconds() / 60
                minimos.add(motor._intra_minima(p.efetivo_entrada, bruto))
        medidas[dia] = (pausa, sorted(minimos) or None)
    return medidas


def sondar_s2(colab, valor_unidade, linhas, vinculos, celulas, autoridade, contagens):
    valor, unidade = valor_unidade
    faixa = {1.0: "1,0", 2.0: "2,0"}.get(valor, "outro")
    totais, combinacoes, quadrantes = contagens
    totais[faixa] += 1
    intra = {d: rubricas_do_dia(linha)["intra"] for d, linha in linhas.items()}
    medidas = medidas_intra(colab, autoridade, {d for d, h in intra.items() if h})
    soma = soma_da_competencia(colab, MES, ANO)
    dias = []
    for dia, horas in sorted(intra.items()):
        par = (colab.pk, dia)
        ec = vinculos[par]
        tipo = ec.tipo_escala if ec else None
        flag = tipo.intervalo_indenizavel if tipo else None
        quadrantes[bool(horas), flag] += 1
        linha = dict(data=dia, intra_indenizada_min=horas * 60, intervalo_indenizavel=flag)
        if horas:
            celula = celulas.get(par)
            intervalo = juiz_batida.periodos_do_dia(celula, tipo)["intervalo"] if celula and tipo else None
            pre = None if intervalo is None else (
                intervalo["minutos"] > 0
                and intervalo["fonte"] in ("janela declarada", "duracao declarada")
            )
            pausa, minimos = medidas.get(dia, (None, None))
            combinacoes[None if pausa is None else pausa == 0, flag, pre] += 1
            linha |= dict(
                tipo_ciclo=ciclo_do_dia(celula, tipo),
                intervalo_modo=tipo.intervalo_modo if tipo else None,
                pausa_reconhecida_min=pausa,
                minimos_exigidos_min=minimos,
                pre_assinalada_no_juiz=pre,
                fonte_intervalo_juiz=intervalo["fonte"] if intervalo else None,
            )
        dias.append(linha)
    emitir("S2", colab_id=colab.pk, total_h=valor, faixa_h=faixa, unidade_rubrica=unidade,
           soma_lavratura_comp_h=soma["horas_intra_indenizada"] if soma else None, dias=dias)


def clausula_aplicada(colab, dia, autoridade):
    contexto = autoridade.contexto_por_dia.get(dia)
    if contexto is None:
        return None, None
    motor, _ = contexto
    if motor.regua_excedente != "legais":
        return None, motor.feriado_em_dobra
    fonte, impressao = fonte_da_regua(motor), impressao_da_regua(motor)
    inicios = [
        ini for ini, fim, origem, carimbo in autoridade.regua_por_fatia
        if ini <= dia <= fim and origem == fonte and carimbo == impressao
    ]
    if not inicios:
        return None, motor.feriado_em_dobra
    ciclo = motor.escala.tipo_ciclo
    regua = regua_para(colab, inicios[-1], tipo_ciclo=ciclo)
    return regua["feriado_12x36_em_dobra"], motor.feriado_em_dobra


def sondar_s3(colab, celulas, linhas, mensal, autoridade, contagem):
    dias, lavrados = [], {}
    for cel in celulas:
        dia = cel.data
        linha = linhas.get(dia)
        clausula, dobra = clausula_aplicada(colab, dia, autoridade)
        campos = None if linha is None else {
            "horas_trabalhadas": linha.horas_trabalhadas,
            "horas_extras_50": linha.horas_extras_50,
            "horas_extras_100": linha.horas_extras_100,
            "horas_extras_100_feriado": linha.horas_extras_100_feriado,
            "horas_folga_trabalhada": linha.horas_folga_trabalhada,
        }
        if campos is not None:
            campos["horas_normais_sem_HE_ou_folga"] = (
                linha.horas_trabalhadas if not any(
                    campos[k] for k in ("horas_extras_50", "horas_extras_100",
                                        "horas_extras_100_feriado", "horas_folga_trabalhada")
                ) else None
            )
        dias.append(dict(
            data=dia, tipo_ciclo=CICLO,
            celula=dict(eh_dia_trabalho=cel.trabalha, origem=cel.origem,
                        marcos={chave: hora for _, chave, hora in cel.marcos_presentes(
                            (cel.dna or {}).get("marcos"))}),
            feriado_reconhecido=dia in autoridade.feriados,
            sindicato_feriado_12x36_em_dobra=clausula,
            motor_feriado_em_dobra=dobra,
            regua_lavrada=linha.versao_motor if linha else None,
            horas_gravadas=campos,
        ))
        if linha is not None:
            lavrados[dia] = campos

    pares_22h, pares_22h_normais, pares_22h_he100_e_folga = [], [], []
    for a, b in combinations(lavrados, 2):
        par = (lavrados[a], lavrados[b])
        if round(sum(d["horas_trabalhadas"] for d in par), 2) == 22:
            pares_22h.append((a, b))
            if all(d["horas_normais_sem_HE_ou_folga"] is not None for d in par):
                pares_22h_normais.append((a, b))
        if round(sum(d["horas_extras_100"] + d["horas_folga_trabalhada"] for d in par), 2) == 22:
            pares_22h_he100_e_folga.append((a, b))

    completo = len(lavrados) == len(celulas)
    he100_zero = all(d["horas_extras_100"] == 0 for d in lavrados.values()) if completo else None
    mensal_he100 = mensal.horas_extras_100 if mensal else None
    contagem["n"] += 1
    contagem["n_com_par_22h_trabalhadas"] += bool(pares_22h)
    contagem["n_com_par_22h_normais"] += bool(pares_22h_normais)
    contagem["n_com_par_22h_HE100_e_folga"] += bool(pares_22h_he100_e_folga)
    contagem["n_HE100_zero_nas_celulas"] += he100_zero is True
    contagem["n_sem_lavratura_em_alguma_celula"] += not completo
    contagem["n_HE100_zero_no_mensal"] += mensal_he100 == 0
    contagem["n_sem_mensal"] += mensal is None
    emitir("S3", colab_id=colab.pk, dias=dias, pares_22h_trabalhadas=pares_22h,
           pares_22h_normais=pares_22h_normais, pares_22h_HE100_e_folga=pares_22h_he100_e_folga,
           HE100_zero_nas_celulas=he100_zero, HE100_mensal_h=mensal_he100)


def sondar_s4(colab, datas, tipos_desconto):
    tipos = sorted({a.tipo for a in ausencias_na_janela(colab, tipos_desconto, INI, FIM)
                    if datas_no_periodo(a, INI, FIM)})
    afastamentos = [(a, datas_no_periodo(a, INI, FIM))
                    for a in ausencias_na_janela(colab, TIPOS_AFASTADO, INI, FIM)]
    afastamentos = [(a, ds) for a, ds in afastamentos if ds]
    perfil = dict(
        tipos=tipos, situacao_cadastro=colab.situacao,
        situacao_em_20_11=palavra(colab, dia=FIM),
        tipos_afastamento=sorted({a.tipo for a, _ in afastamentos}),
        sai_pela_rescisao=sai_pela_rescisao(colab, FIM),
    )
    emitir("S4", colab_id=colab.pk, n_datas=len(datas), n_dias_distintos=len(set(datas)),
           datas=datas, afastamentos=[
               dict(tipo=a.tipo, status=a.status, inicio=a.data, fim=a.data_fim, n_dias=len(ds))
               for a, ds in afastamentos
           ], **perfil)
    return perfil


def main():
    mensais = {m.colaborador_id: m for m in FechamentoMensal.objects.filter(
        ano=ANO, mes=MES,
    ).select_related("colaborador__empresa")}
    s2 = dict(mensais_s2(mensais))
    candidatos_s3 = list(CelulaDia.objects.filter(
        data__in=DATAS_S3, trabalha=True,
    ).order_by().values_list("colaborador_id", flat=True).distinct())
    celulas = celulas_do_periodo(sorted(set(s2) | set(candidatos_s3)), INI, FIM)
    pares_s3 = {par for par, cel in celulas.items() if par[1] in DATAS_S3 and cel.trabalha is True}
    vinculos_s3 = vinculos_dos_dias(pares_s3)
    s3 = defaultdict(list)
    for par in sorted(pares_s3):
        ec = vinculos_s3[par]
        if ciclo_do_dia(celulas[par], ec.tipo_escala if ec else None) == CICLO:
            s3[par[0]].append(celulas[par])

    linhas = defaultdict(dict)
    for linha in DiaPago.objects.filter(
        colaborador_id__in=sorted(set(s2) | set(s3)), ano=ANO, mes=MES, versao="motor",
        tipo=DiaPago.TIPO_DIA, data__range=(INI, FIM),
    ):
        linhas[linha.colaborador_id][linha.data] = linha
    vinculos_s2 = vinculos_dos_dias((cid, d) for cid in s2 for d in linhas[cid])

    tipos_desconto = descontam_vigentes()
    candidatos_s4 = list(Ausencia.objects.filter(
        status="aprovada", data__lte=FIM, tipo__in=tipos_desconto,
    ).order_by().values_list("colaborador_id", flat=True).distinct())
    colabs = Colaborador.objects.in_bulk(set(s2) | set(s3) | set(candidatos_s4))
    totais = Counter({faixa: 0 for faixa in ("1,0", "2,0", "outro")})
    combinacoes = Counter({chave: 0 for chave in product((False, True), repeat=3)})
    quadrantes = Counter({chave: 0 for chave in product((False, True), repeat=2)})
    contagem_s3 = Counter()
    with patch.object(juiz_batida, "intervalo_cadastrado", new=intervalo_com_data_fixa):
        for cid in sorted(set(s2) | set(s3)):
            colab = colabs[cid]
            autoridade = autoridade_do_periodo(colab, INI, FIM, competencia=(ANO, MES))
            if cid in s2:
                sondar_s2(colab, s2[cid], linhas[cid], vinculos_s2, celulas, autoridade,
                          (totais, combinacoes, quadrantes))
            if cid in s3:
                sondar_s3(colab, s3[cid], linhas[cid], mensais.get(cid), autoridade, contagem_s3)

    perfis, n4, n25_datas, n25_dias = Counter(), 0, 0, 0
    for cid in sorted(candidatos_s4):
        colab = colabs[cid]
        datas = datas_falta_janela(colab, INI, FIM)
        if not datas:
            continue
        n4 += 1
        perfil = sondar_s4(colab, datas, tipos_desconto)
        tem25_datas, tem25_dias = len(datas) == 25, len(set(datas)) == 25
        n25_datas += tem25_datas
        n25_dias += tem25_dias
        if tem25_datas or tem25_dias:
            perfis[json.dumps(perfil, sort_keys=True, ensure_ascii=False)] += 1

    emitir("S2_AGREGADO", n=len(s2), n_por_total=totais,
           combinacoes=[
               dict(pausa_zero=p, intervalo_indenizavel=i, pre_assinalada_no_juiz=a, n_dias=n)
               for (p, i, a), n in combinacoes.items()
           ], quadrantes_o49=[
               dict(intra_gravada=g, intervalo_indenizavel=i, n_dias=n)
               for (g, i), n in quadrantes.items()
           ])
    emitir("S3_AGREGADO", **{chave: contagem_s3[chave] for chave in (
        "n", "n_com_par_22h_trabalhadas", "n_com_par_22h_normais", "n_com_par_22h_HE100_e_folga",
        "n_HE100_zero_nas_celulas", "n_sem_lavratura_em_alguma_celula",
        "n_HE100_zero_no_mensal", "n_sem_mensal",
    )})
    grupos_25 = [dict(n=n, **json.loads(perfil)) for perfil, n in sorted(perfis.items())]
    comum = {}
    if grupos_25:
        for campo in ("situacao_cadastro", "situacao_em_20_11", "sai_pela_rescisao"):
            valores = {g[campo] for g in grupos_25}
            if len(valores) == 1:
                comum[campo] = valores.pop()
        for campo in ("tipos", "tipos_afastamento"):
            comum[campo] = sorted(set.intersection(*(set(g[campo]) for g in grupos_25)))
    emitir("S4_AGREGADO", n=n4, n_com_25_datas=n25_datas, n_com_25_dias_distintos=n25_dias,
           comum_25=comum, perfis_25=grupos_25)
    print(f"FIM S2={len(s2)} S3={len(s3)} S4={n4}")


main()
```

## 03/12 11:14 · sessao 12f7f1dafc27 · - · - · origem=Ronald (tmux)

No recorte de `app/core`, são **5 sítios de consulta para usuário e 0 internos**, contando uma vez o serviço compartilhado pelo painel e seus lotes. `git grep -n -w --no-index -F 'Posto.objects' -- app/core ':!app/core/tests'` retornou 5 linhas.

| Sítio | Função e saída | Juiz | Acesso |
|---|---|---|---|
| `app/core/busca.py:173` | `_posto`. Até 20 nomes e IDs de postos para autocomplete de âncora em Pautas. `app/core/busca.py:175-176`, `app/templates/core/_copiloto.html:507-520` | Não | Login, GET e `is_staff`. `app/core/views.py:87-103` |
| `app/core/services/painel_op.py:274` | `montar_painel_operacional`. Cartões de cobertura e contagens por posto na primeira página, fragmento e lotes. `app/core/services/painel_op.py:275-301`, `app/core/views.py:611-621,635-640,665,683-685` | Não | Login e `ver_painel_situacional`. `app/core/views.py:592-602,624-627` |
| `app/core/views.py:652` | `painel_operacional`. Total global de postos ativos, usado para calcular sem escala e percentual coberto. `app/core/views.py:650-656`, `app/templates/core/_painel_stats.html:22-24` | Não | Login e `ver_painel_situacional`. `app/core/views.py:624-627` |
| `app/core/views.py:846` | `painel_tv`. Lista de postos ativos, filtro opcional de empresa, cobertura, previsto, presente e alertas por posto. `app/core/views.py:846-848,870-899` | Não | Login e `ver_painel_situacional`. `app/core/views.py:752-755` |
| `app/core/views_config.py:530` | `saude_sistema`. Contador global de postos ativos. `app/templates/core/config/saude.html:13-14` | Não | Login e `ver_saude_sistema`. `app/core/views_config.py:512-515` |

`ver_painel_situacional` é semeada para `supervisao`, `dp` e `ti` no código atual. A migração inicial de grupos existentes dava essa ação a `supervisao` e `ti`. `ver_saude_sistema` é semeada para `ti`. `tem_acao` aceita superusuário ou a permissão efetiva da conta. Permissões cadastradas no banco [nao verificado]. `app/colaboradores/mixins.py:322-331,354-377`, `app/colaboradores/migrations/0035_catalogo_acoes_rbac_2.py:17-20,35-38`

Como referência, `dashboard_supervisor` usa o juiz para o contador de postos sob responsabilidade. Login e `ver_dashboard_gestao`. `app/core/views.py:338-356,430-431`, `app/templates/core/dashboard_supervisor.html:8`

`get_postos_visiveis(user)` resolve o perfil por superusuário (`admin_ti`), competência prioritária de setor ativo, perfil do colaborador, legado staff (`dp_rh`) e padrão `colaborador`. Devolve todos os ativos para `admin_ti`, `dp_rh`, `dp`, `rh`, `financeiro`, `juridico`, `seguranca`, `comercial`, `ti` e `gestor_regional`. `supervisao` recebe ativos das empresas de seus setores ativos. `supervisor_posto` recebe ativos dos vínculos ativos em `PostoSupervisor`, ou vazio em exceção. O ramo restante devolve o próprio posto sem exigir atividade, ou vazio. `app/colaboradores/mixins.py:110-123,154-179,200-235`

`PostoSupervisor` tem FKs de colaborador supervisor e posto, marca de atividade e unicidade do par. Os leitores diretos localizados são o juiz e o eixo supervisor do ranking de furos. Chamador de produção desse eixo [nao verificado]. `app/colaboradores/models.py:646-664`, `app/colaboradores/mixins.py:223-225`, `app/escala/services/furos_diarios.py:123,140-152`

`Posto` tem FK obrigatória `praca`, FK opcional `municipio` e campo de texto `cidade` opcional. Há cadastro de praça com lista, criação e edição, mais registro no Django admin. `app/colaboradores/models.py:177-191,219-237`, `app/colaboradores/views.py:574-612`, `app/colaboradores/urls.py:31-34`, `app/colaboradores/admin.py:22-29`

Casos fora de `core` comunicados para consolidação incluem os contadores de postos por empresa e praça, o filtro de postos de Benefícios e os consumidores do admin. `app/templates/colaboradores/empresas.html:40`, `app/templates/colaboradores/pracas.html:31`, `app/colaboradores/views.py:1816-1820`, `app/templates/colaboradores/beneficios_lista.html:57`, `app/colaboradores/admin.py:32-36,92`

## 03/12 11:13 · sessao f7959042da50 · FIM-DE-SEMANA-JA-OS-6-DO-RETRATO · construtor · origem=Code

**RESUMO — O C7 agora retira em memória a marca “Sem leitura” do laço de datas. A catraca registrou `19/19 mortos` e o módulo sem banco passou `18/18`, ambos com `rc=0`.** `app/chamados/tests/e3_r3_c14_mutantes.py:60`, `app/chamados/tests/e3_r3_c14_mutantes.py:103`, `app/chamados/tests/test_e3_r3_c14_sem_banco.py:3`

| Item | Sítio | rc |
|---|---|---|
| C7 na base | `app/chamados/tests/e3_r3_c14_mutantes.py:90` | `1` — alvo antigo ausente, `0/1 mortos` |
| RED do C7 | `app/chamados/tests/test_e3_r3_c14_sem_banco.py:440` | Catraca `0` — `MORTO`, uma falha de asserção e zero erros |
| Catraca completa (`python3 -m chamados.tests.e3_r3_c14_mutantes`) | `app/chamados/tests/e3_r3_c14_mutantes.py:103` | `0` — `TOTAL: 19/19 mortos` |
| Módulo sem banco | `app/chamados/tests/test_e3_r3_c14_sem_banco.py:3` | `0` — `Ran 18 tests`, `OK` |

O mutante apaga `{% elif d in retrato_linha.dias_sem_leitura %} · Sem leitura`. O conjunto passa a conter só `dias_sem_porta`, e a asserção aponta a ausência de `dias_sem_leitura`. A docstring de `_grupo` descreve as duas marcas. `app/templates/folha/_retrato_o_que_fazer.html:46`, `app/chamados/tests/test_e3_r3_c14_sem_banco.py:440`, `app/folha/fora_da_folha.py:99`

Certificação pelo Code e pelo opus verificador [nao verificado].

```text
Retargeta o mutante C7 para a marca Sem leitura do drawer

OBRA: FIM-DE-SEMANA-JA-OS-6-DO-RETRATO
LEI-AKITA: origem=app/docs/PROMPTS.md:2315 e app/folha/fora_da_folha.py:99, testemunha=app/templates/folha/_retrato_o_que_fazer.html:46, RED=ausência de dias_sem_leitura em app/chamados/tests/test_e3_r3_c14_sem_banco.py:440, quem-mais-le=app/folha/retrato_folha.py:1266 e app/folha/vigia_retido_calado.py:84, juizes novos=0, padrao=n/a (instrumento)
```

## 03/12 11:12 · sessao cc45586ae310 · PISTA3-NA-ESTEIRA · verificador · origem=Code

BLOQUEIA 1

**Texto que promete o que o código não faz.** O `OK` ainda diz que “o resto vai a trava com ROTA VM”. A chamada sem `--dir` pula o bloco que emite esse diagnóstico e segue pelo caminho local. A inteira com motivo inválido sai com `rc 2` antes da trava, como o próprio selo exige. O `OK` também põe `3 ou 75 vira 1` no parêntese que inclui o pouso. Essa conversão só é executada no recorte e no `pre-opus`. `bin/tests/test_suite_rota_pista.sh:241–246,530` · `bin/suite.sh:302–309,357,654–677,683–692,758–761,820`

O cabeçalho novo descreve os ramos pedidos. `bin/tests/test_suite_rota_pista.sh:10–13`

- No recorte e no `pre-opus`, o aceite vem do ID válido. Com recibo e log validados, a rota devolve o `rc` do job, convertendo `3` e `75` em `1`. `bin/suite.sh:542–548,611–649,675–691`
- No pouso aceito, certificador `1` com `espera` efetivo `0` ou vermelho remoto provado encaminham para a trava. `bin/suite.sh:574–582,654–672,683–691,758–761`
- `--seco` sai antes da rota e da trava. Após o aceite, recusa sem prova e falha de transporte que impede validar a coleta encerram com `ERRO-INFRA PISTA`, `rc 71`. `bin/suite.sh:312–319,357–358,605–617,625–635,665–673,683–691`

**Nenhuma asserção mudou.** Ao reverter em memória os dois trechos do anexo, o hash do arquivo voltou ao blob anterior indicado no diff. Mudaram os comentários e a mensagem de sucesso. A condição que emite `OK` e o `exit "$falhou"` são os mesmos. `delta.diff:2,5–22` · `bin/tests/test_suite_rota_pista.sh:530–531`

## 03/12 11:09 · sessao e8e045f613a6 · FIM-DE-SEMANA-JA-OS-6-DO-RETRATO · construtor · origem=Code

**RESUMO — O teste C14 agora exige `dias_sem_porta` e `dias_sem_leitura`, e a docstring de `_grupo` descreve as duas marcas do drawer. Os 18 testes do módulo passaram (`rc=0`).** `app/chamados/tests/test_e3_r3_c14_sem_banco.py:3`, `:436`, `app/folha/fora_da_folha.py:99`, `app/templates/folha/_retrato_o_que_fazer.html:46`

| Item | Sítio | Lei | rc |
|---|---|---|---|
| Base c3 | `app/chamados/tests/test_e3_r3_c14_sem_banco.py:440` | DESENHOS-DA-NOITE (2)(A), `app/docs/PROMPTS.md:2315` | `1` — o esperado antigo rejeitava `dias_sem_leitura` |
| Teste corrigido e checagem da docstring | `app/chamados/tests/test_e3_r3_c14_sem_banco.py:436`, `:441`, `app/folha/fora_da_folha.py:99` | (2)(A) atribui “sem leitura (sistema)” à ESTRUTURA. L-099 atribui dono às divergências. `app/docs/PROMPTS.md:2315`, `app/docs/RELATO-ARQUIVO.md:31147` | `0` — 1/1 |
| Módulo sem banco | `app/chamados/tests/test_e3_r3_c14_sem_banco.py:3` | Mesmo contrato C14 | `0` — 18/18 |
| Mutante do drawer | Em memória, retirei o ramo `{% elif d in retrato_linha.dias_sem_leitura %} · Sem leitura`. `app/templates/folha/_retrato_o_que_fazer.html:46`, `app/chamados/tests/e4_catracas.py:8` | DESENHOS-DA-NOITE (2)(A), `app/docs/PROMPTS.md:2315` | `1` — uma falha de asserção pela ausência de `dias_sem_leitura`, zero erros. `app/chamados/tests/test_e3_r3_c14_sem_banco.py:440` |

O mutante preexistente `C7_grupo_promete_marca` também retornou `rc=1`, por procurar uma frase ausente na docstring. O RED da tabela veio da retirada do ramo do template. `app/chamados/tests/e3_r3_c14_mutantes.py:60`, `:91`, `app/folha/fora_da_folha.py:99`

Certificação pelo Code e pelo opus [nao verificado].

```text
Alinha o teste C14 e a docstring às marcas do drawer [nao verificado]

OBRA: FIM-DE-SEMANA-JA-OS-6-DO-RETRATO
LEI-AKITA: origem=app/docs/PROMPTS.md:2315 e app/folha/fora_da_folha.py:228, testemunha=marcas por data em app/templates/folha/_retrato_o_que_fazer.html:46, RED=app/chamados/tests/test_e3_r3_c14_sem_banco.py:440, quem-mais-le=lavrador em app/folha/retrato_folha.py:1266 e vigia em app/folha/vigia_retido_calado.py:84, juizes novos=0, padrao=Single Source of Truth
```

## 03/12 11:07 · sessao b319724158a4 · E4C-F5-82-FALTA · construtor · origem=Code

RESUMO — Retirei a entrada obsoleta da lista de relógio e regenerei os diagramas na cópia. Só `testes_sem_relogio.txt` e `MAPA.md` ficaram no diff. Os três testes afetados e os dois módulos completos passaram na execução local adaptada. `app/core/tests/testes_sem_relogio.txt:15` `app/docs/MAPA.md:236` `app/core/tests/test_selo_teste_sem_relogio.py:72` `app/core/tests/test_selo_diagrama_do_codigo.py:44`

| Item | Sítio | Antes | Depois | rc |
|---|---|---|---|---|
| `test_a_lista_so_encolhe` | `app/core/tests/testes_sem_relogio.txt:15` · `app/api/tests/test_chamados_v2_destino.py:20` | O teste congelado ainda constava na lista. | Entrada removida, com `@freeze_time` preservado. | `1 → 0` |
| Comparação dos diagramas | `app/core/tests/test_selo_diagrama_do_codigo.py:44` · `app/docs/MAPA.md:236` | Mapa com 171 portas e 150 sem `registrar_log` na view. | Mapa regenerado com 172 e 151. `ARQUITETURA.mmd` idêntico byte a byte. | `1 → 0` |
| Aresta a mais no `.mmd` | `app/core/tests/test_selo_diagrama_do_codigo.py:85` · `app/core/tests/test_selo_diagrama_do_codigo.py:98` | Após restaurar o `.mmd`, o mapa ainda divergia. | O selo rejeitou a aresta plantada e aceitou os artefatos restaurados. | `1 → 0` |
| Rota de correção | `app/chamados/views.py:1338` · `app/core/portas_da_tela.py:53` · `app/core/portas_da_tela.py:123` | Fora do censo. | Conta como porta de escrita sem `registrar_log` na view. A trilha de negócio é gravada pelos escritores abaixo. | Gerador `0` |
| Módulos completos | `app/core/tests/test_selo_teste_sem_relogio.py:66` · `app/core/tests/test_selo_diagrama_do_codigo.py:42` | Três falhas reproduzidas no recorte. | Relógio `3/3` e diagrama `21/21`. | `0` em cada módulo |

**Trilha da rota.** Escreve. `reabrir_por_colab` atualiza o contador e delega a reabertura a `reabrir_para_correcao`, que grava o ato com autor em `DecisaoPergunta`. Havendo chamado pai, `reabrir_por_colab` também tenta gravar a nota `pedido_de_correcao` em `FollowupChamado`. No limite, `anotar_contexto` grava o carimbo e a view tenta anexar a nota `supervisao_omissa`. Esses ramos têm trilha de negócio, sem evento próprio em `LogAuditoria`. `app/chamados/views.py:1342` `app/chamados/views.py:1354` `app/chamados/views.py:1369` `app/chamados/models.py:2389` `app/chamados/models.py:2537` `app/chamados/models.py:2545` `app/chamados/models.py:4926` `app/chamados/services/disputa_emissao.py:1699` `app/chamados/services/nota.py:103` `app/core/observ.py:152`

**RED e mutantes.** Recolocar só a entrada de relógio derrubou apenas `test_a_lista_so_encolhe`. Restaurar só os contadores `171/150` derrubou apenas os dois testes de diagrama, ambos por divergência de `MAPA.md`. Cada mutante deu `rc=1`. Após restaurar a cura, o recorte e o `--check` do gerador deram `rc=0`. `app/core/tests/test_selo_teste_sem_relogio.py:74` `app/core/tests/test_selo_diagrama_do_codigo.py:46` `app/core/tests/test_selo_diagrama_do_codigo.py:98` `app/core/management/commands/gerar_diagrama.py:923`

**Execução.** O comando nativo saiu com `rc=1` no import de `django.core`. Os resultados da tabela vieram dos selos existentes via `unittest` e da mesma função `gerar()` que o selo chama, com resolução de rotas por AST em memória. Suíte Django nativa [nao verificado]. `app/manage.py:11` `app/core/tests/test_selo_diagrama_do_codigo.py:29`

```text
Encolhe a lista de relógio e regenera o mapa de portas

OBRA: E4C-F5-82-FALTA
LEI-AKITA: origem=app/core/tests/test_selo_teste_sem_relogio.py:72 + app/core/management/commands/gerar_diagrama.py:841, testemunha=app/api/tests/test_chamados_v2_destino.py:20 + app/core/portas_da_tela.py:123, RED=app/core/tests/test_selo_teste_sem_relogio.py:74 + app/core/tests/test_selo_diagrama_do_codigo.py:46 e :98, quem-mais-le=bin/placar_code.sh:458 + app/core/tests/test_selo_diagrama_do_codigo.py:36, juizes novos=0, padrao=n/a (instrumento)
```

## 03/12 11:07 · sessao 34e7cd980b9a · FIM-DE-SEMANA-JA-OS-6-DO-RETRATO · construtor · origem=Code

**RESUMO — Corrigi o C5 no vigia e atualizei os testes de seis grupos. C14 segue vermelho porque a correção exige mudar o valor esperado. O conjunto dos 25 verdes [nao verificado].** `app/chamados/services/vigia_fio.py:641`, `app/chamados/tests/test_e3_r3_c14_sem_banco.py:440`

| Grupo | Sítio | Produção/teste | Lei ou fonte real | rc | [nao verificado]
|---|---|---|---|---|
| C5 no vigia | `app/chamados/services/vigia_fio.py:641`, `:655` | Produção | FIO-MORTO-DONO-NA-LISTA e L-099. O vigia lê o dono lavrado por dia. `BATIDA` e `CADASTRO` vão para `fio_do_admin`. Dia da lista sem dono fica em `sem_porta/e/dia_na_lista_dono_nenhum`. `app/docs/PROMPTS.md:1670`, `app/escala/services/cadastro_realidade.py:1247`, `app/chamados/services/vigia_fio.py:202`, `:273`, `:682` | `0` com a cura, `1` com o mutante. Três asserções executadas em memória com fontes sintéticas. ORM [nao verificado]. `app/escala/tests/test_classe_d_c5_por_dia.py:265`, `:275`, `:283` |
| Lavrador do Retrato | `app/folha/tests/test_retrato_folha_quadros.py:1348`, `:1431`, `:1479` | Teste | O comando passa uma empresa com `pk`. O selo preserva o conjunto de chaves legadas e admite `tarefas_retencao`, que a lavra grava e o leitor trata como adição. `app/folha/management/commands/lavrar_retrato_folha.py:51`, `:65`, `app/folha/retrato_folha.py:1038`, `:1248`, `:1272` | `0`, 12 casos em memória. Módulo Django [nao verificado]. |
| Dias retidos nos dublês do vigia | `app/chamados/tests/test_e4c_f5_voltaC_lotes.py:62`, `app/chamados/tests/test_e4c_f5_voltaC_sitios.py:142`, `app/chamados/tests/test_n1_perguntas_do_app.py:405`, `app/chamados/tests/test_sombra_c1_resolver_em_lote.py:55` | Teste | O retentor entrega `date` e `motivo`. Volta C usa `sem_celula` para a célula sem veredito. N1 e Sombra usam `espelho_furo` para a célula lavrada como `furo`. `app/folha/export.py:1393`, `:1437`, `:1439`, `app/chamados/services/tarefa_do_dia.py:908`, `app/chamados/tests/test_n1_perguntas_do_app.py:341` | ORM [nao verificado]. |
| Links C11 | `app/chamados/tests/test_e3_r3_c11_sem_banco.py:47`, `:317` | Teste | LU-03. As linhas de teste levam o fio gravado e a publicação real da tarefa. Os asserts cobrem os dois dias de turno e `somente_decisao=1`. `app/folha/retrato_folha.py:1035`, `app/folha/portas_retencao.py:85`, `:89`, `app/chamados/tests/test_e3_degrau_dono_e_porta.py:928` | `0`, dois casos no recorte sem banco. |
| Instante C15 | `app/chamados/tests/test_e3_r3_c15_sem_banco.py:278` | Teste | G2. O dublê acompanha o import de `publicacao_da_retencao`. A asserção continua cobrando o mesmo dia civil na retenção e no informativo. `app/folha/fora_da_folha.py:269`, `:274`, `:279`, `:295` | `0`, módulo sem banco. |
| Marcas C14 | `app/chamados/tests/test_e3_r3_c14_sem_banco.py:440` | Teste, pendente | DESENHOS-DA-NOITE 2B e L-099. O drawer marca `dias_sem_porta` e `dias_sem_leitura`. Preservei a asserção literal conforme o brief. `app/folha/fora_da_folha.py:94`, `app/templates/folha/_retrato_o_que_fazer.html:46` | `1`, falha pelo conjunto de marcas. |
| Contagem de asserts | `app/chamados/tests/test_e4c_f5_duble_conforme.py:20` | Teste | O selo AST passa de 136 para 137 pelo assert de persistência da publicação. `app/chamados/tests/test_e4c_f5_duble_conforme.py:29`, `:49`, `app/chamados/tests/test_e3_degrau_dono_e_porta.py:930` | `0`, selo e contraprova executados por AST. Módulo Django [nao verificado]. |
| Ruff B023 | `app/chamados/tests/test_e3_r3_c5_sem_banco.py:137` | Teste | O Esmeril exige a cura na origem. A lambda recebe `tarefas` por argumento padrão, vinculado à iteração. `app/core/tests/test_contract_esmeril.py:22` | `0` na árvore com Ruff 0.17.4. Versão fixada 0.16.4 [nao verificado]. `app/requirements.txt:34` |

**Mutante C5.** Em memória, troquei `if rota and publicacao['acao']['acao'] != 'c5':` por `if rota:`, restaurando o alcance original do `continue`. Os três casos falharam por classificação como `porta_acao`, com zero erros de execução. `app/chamados/services/vigia_fio.py:641`, `:648`, `app/escala/tests/test_classe_d_c5_por_dia.py:272`, `:278`, `:285`

Os quatro casos identificados da `red_c2` deram `rc=0` em execução por AST. A execução integral e a certificação pelo Code e pelo opus [nao verificado]. A tentativa de carregar os módulos Django deu `rc=1` por dependência indisponível. `app/folha/tests/test_retrato_por_que_por_dia.py:1003`, `:1015`, `:1027`, `:1105`, `app/requirements.txt:13`

```text
Lê o dono lavrado do dia C5 no vigia e alinha os dublês ao Retrato

OBRA: FIM-DE-SEMANA-JA-OS-6-DO-RETRATO
LEI-AKITA: origem=app/escala/services/cadastro_realidade.py:1247, testemunha=dono_do_dia lido por ListaDoAdmin em app/chamados/services/vigia_fio.py:202, RED=app/escala/tests/test_classe_d_c5_por_dia.py:265/275/283, quem-mais-le=censo em app/chamados/services/vigia_fio.py:419 e tela C5 em app/escala/services/cadastro_realidade.py:1102, juizes novos=0, padrao=Single Source of Truth
```

## 03/12 11:02 · sessao 2cb63d4437a1 · PISTA3-NA-ESTEIRA · verificador · origem=Code

BLOQUEIA 1

**O `OK` do selo ainda descreve uma rota que `bin/suite.sh` não executa.** A mensagem diz que “o aceite nunca cai na VM”. No pouso, depois do aceite, a porta segue para a trava se o certificador devolve `1` com `espera` efetivo `0`, ou se o vermelho remoto é comprovado. A mesma mensagem diz que “o resto fica na VM”, mas `--seco` sai antes da rota e da trava. O cabeçalho novo também precisa registrar que, no recorte e no `pre-opus`, os códigos remotos `3` e `75` viram `1`. `bin/tests/test_suite_rota_pista.sh:9–11,241–246,528–529` · `bin/suite.sh:312–319,654–677,683–692,758–761`

**RED da rota e mutantes.**

- **As duas recusas cobradas no c17 foram corrigidas no teste.** Pelas asserções antigas, `recusa` e `recusa_nua` reprovam porque esperam uma ida à trava e recebem zero. Na sonda em memória da rota c18, ambas saíram `71`, com uma chamada de `espera`, zero de `log` e sem liberar a VM. O selo novo exige aceite do job, `ERRO-INFRA` desse job e o motivo específico. O literal `3 tentativas` de `recibo incompleto` também aparece após uma só tentativa, pois o `71` encerra a coleta. Execução integral com `rc 1` no c17 e `rc 0` no c18 [nao verificado]. `r.md:4` · `bin/tests/test_suite_rota_pista.sh:199–206,277–297,380,403` · `bin/suite.sh:602–617`
- **`recusa_qualquer_71` morre pelo motivo certo.** Com `imagem=` e `oom=0`, o mutante atravessa a divergência SSH `255` × recibo `71`, chama `log` uma vez e termina com o mesmo `71`. A contagem de `log` e a exigência do diagnóstico de divergência pegam a regressão. **`recusa_com_imagem` também morre.** A rota da cópia busca o log do job e imprime `rc=71 -> 71`. O mutante libera a VM antes do log, acionando a asserção de ida à trava. Confirmei esses efeitos em memória com Git e trava dublados. Todas as âncoras do c18 tiveram uma ocorrência e as substituições passaram em `bash -n`. `bin/tests/test_suite_rota_pista.sh:72–74,86–87,292–305,381,386–395,430–478` · `bin/suite.sh:611–635,675–691`
- **O selo mede efeitos da porta da cópia.** A fixture fornece respostas SSH e registra chamadas. O código real de `suite.sh` decide o aceite, o diagnóstico, a busca do log e se libera a trava. Para OOM no pouso e histórico ambíguo, as asserções cobradas no c17 continuam no selo de pouso. A régua aborta antes da suíte se um selo de host sair com erro. `bin/tests/test_suite_rota_pista.sh:29–46,147–159,277–297` · `bin/suite.sh:542–548,599–635,683–692` · `bin/tests/test_suite_pouso_na_pista.sh:487–498,559–562,609–624` · `bin/regua.sh:138–145`

**Escritas, relógio e campos.**

- **Diretório temporário.** A fixture aponta `git init`, `git commit` e `git worktree add` para a árvore criada sob `$T`. Há uma saída possível fora dos temporários: a fixture chama `--volta` e preserva `VOLTA_PORQUE` do ambiente. Se a variável apontar para fora, a porta redireciona o stderr do helper para esse caminho. Efeitos de hooks Git e escritas externas em execução [nao verificado]. `bin/tests/test_suite_rota_pista.sh:19–31,139–150,225–230,425–447` · `bin/suite.sh:210–219`
- **Segundo escritor.** No pouso vermelho, a porta publica o bloco recortado em `espera.job` e entrega esse arquivo ao juiz, que lê uma cópia privada. O mutante de reescrita continua sendo detectado pelo `cmp` do dublê. A ressalva do c17 continua válida: a asserção exige a ausência de um diagnóstico do juiz, que também pode faltar por outra falha. `bin/suite.sh:559–595,625–628,654–656` · `bin/pista_certifica.sh:26–30` · `bin/tests/test_suite_pista_c16.sh:51–59,208–212,316–322`
- **Relógio fora da borda.** O corte usa o dobro da espera e preserva a fração de meio segundo. Um `rodando desde` posterior ao `ping` ainda produz restante maior que a duração medida. Ocorrência em produção [nao verificado]. `bin/suite.sh:462–470,499–512`
- **Campo com dois significados.** No recorte, `71` pode ser o código transportado de um job com recibo válido ou a saída de infra. O selo distingue os dois pela linha `ROTA PISTA: fim` ou `ERRO-INFRA PISTA`. No pouso, o `rc` do fim da pista é o `espera` efetivo, `certifica_rc` vem do juiz e o `rc` do fim da VM vem da rodada local. `bin/tests/test_suite_rota_pista.sh:277–305,386–395` · `bin/suite.sh:357–358,574–582,654–677,820–821`

A sonda usou apenas trechos em memória, sem criar, editar ou apagar arquivos. `--red-base`, execução na pista real e bytes do lançador em produção [nao verificado].

## 03/12 10:57 · sessao 2ee380e0b0f0 · FIM-DE-SEMANA-JA-OS-6-DO-RETRATO · leitura · origem=Code

**RESUMO — 25 blocos (18 ERROR, 7 FAIL), em 8 grupos. As causas já estão em `7a6449c79`, pai da c2. O merge-base é `8cca5719b`. A `main` local (`77523e84e`) tem os mesmos trechos relevantes da base, portanto não há commit de cura na `main` nem necessidade de recompor a cópia para estes 25.** `main:app/docs/RELATO.md:68`, `8cca5719b:app/chamados/services/vigia_fio.py:634`, `7a6449c79:app/chamados/services/vigia_fio.py:636`, `7a6449c79:app/folha/retrato_folha.py:1248`

| Grupo | Testes (n) | Causa | Da obra? | Cura | Sítio | [nao verificado]
|---|---|---|---|---|---|
| Lavrador do Retrato | **12 ERROR** em `LavradorGravaOsTresEixosTest`. Onze passam por `_monta` e um chama `montar_linhas` diretamente. `app/folha/tests/test_retrato_folha_quadros.py:1347`, `:1478` | Os testes passam `object()` como empresa. A publicação dos bloqueios passou a ler `empresa.pk`, inclusive antes de o publicador descartar um item `entra`. `app/folha/retrato_folha.py:1244`, `app/chamados/services/tarefa_do_dia.py:961` | **Sim**, em `7a6449c79`. A base só lia `empresa.pk` para destino agregado que exigia empresa. `8cca5719b:app/folha/retrato_folha.py:1284` | **Teste.** Dar `pk` ao dublê nos dois pontos, como exige a chamada real do lavrador. O selo de chaves também precisa admitir `tarefas_retencao` como adição do contrato, preservando as chaves antigas e a leitura de retratos legados. `app/folha/management/commands/lavrar_retrato_folha.py:51`, `:65`, `app/folha/retrato_folha.py:1025`, `:1272`, `app/chamados/tests/test_e3_degrau_dono_e_porta.py:929` | `app/folha/tests/test_retrato_folha_quadros.py:1347`, `:1425`, `:1478` |
| Dias retidos nos dublês do vigia | **4 ERROR**. Volta C sítios e lotes, N1 e Sombra C1. `app/chamados/tests/test_e4c_f5_voltaC_sitios.py:142`, `app/chamados/tests/test_e4c_f5_voltaC_lotes.py:194`, `app/chamados/tests/test_n1_perguntas_do_app.py:412`, `app/chamados/tests/test_sombra_c1_resolver_em_lote.py:61` | Os dublês omitem `motivo`. O vigia passou a entregar o registro inteiro ao publicador, que exige `data` e `motivo`. A fonte real já emitia ambos. `app/chamados/services/vigia_fio.py:636`, `app/chamados/services/tarefa_do_dia.py:908`, `8cca5719b:app/folha/export.py:1395` | **Sim**, em `7a6449c79`. A base extraía a data e a convertia para `date` antes de chamar a tarefa. `8cca5719b:app/chamados/services/vigia_fio.py:583`, `:634` | **Teste.** Fornecer `data` como `date`, inclusive no dublê de lotes, e um `motivo` real compatível com o cenário. Preservar a premissa de dia sem porta e os asserts do vigia. `app/folha/export.py:1395`, `app/chamados/services/tarefa_do_dia.py:706`, `:925` | `app/chamados/tests/test_e4c_f5_voltaC_lotes.py:62`, `app/chamados/tests/test_n1_perguntas_do_app.py:405`, `app/chamados/tests/test_sombra_c1_resolver_em_lote.py:55` |
| C5 no vigia | **3 FAIL**. Premissa sem porta, dia com dono `CADASTRO` e dia sem dono. `app/escala/tests/test_classe_d_c5_por_dia.py:265`, `:275`, `:283` | `espelho_nunca_bateu` ganha `porta_acao` e dono admin pelo motivo. O `continue` do vigia pula a leitura do dono daquele dia na C5. `app/chamados/services/tarefa_do_dia.py:937`, `:941`, `app/chamados/services/vigia_fio.py:639`, `:653` | **Sim**, em `7a6449c79`. Na base, sem rota da tarefa, o dia chegava à classificação pela lista. `8cca5719b:app/chamados/services/vigia_fio.py:642`, `:656` | **Produção.** Usar o dono lavrado da lista por dia para autorizar o destino C5 e preservar o balde `fio_do_admin` quando a lista tem `BATIDA` ou `CADASTRO`. Dia da lista sem dono segue em `sem_porta/e/dia_na_lista_dono_nenhum`. É o contrato `FIO-MORTO-DONO-NA-LISTA`, sobre a L-099. `app/docs/PROMPTS.md:1670`, `app/chamados/services/vigia_fio.py:202`, `:273`, `:680` | `app/chamados/services/tarefa_do_dia.py:937`, `app/chamados/services/vigia_fio.py:636` |
| Links C11 | **2**. Um FAIL no calendário e um ERROR no link de ausência. `app/chamados/tests/test_e3_r3_c11_sem_banco.py:52`, `:315` | Os testes entregam só `colab` e `acoes`. A guarda nova exige fio com dono, inclusive na leitura legada, e devolve `[]`. `app/folha/retrato_folha.py:1025`, `:1035` | **Sim**, em `7a6449c79`. A guarda da base exigia apenas `colab`. `8cca5719b:app/folha/retrato_folha.py:1035` | **Teste.** Usar linha lavrada com dono e publicação real da tarefa, como no teste LU-03 de persistência. Manter a prova dos dois dias de turno e de `somente_decisao=1`. `app/chamados/tests/test_e3_degrau_dono_e_porta.py:901`, `:928`, `app/folha/portas_retencao.py:85`, `:112` | `app/chamados/tests/test_e3_r3_c11_sem_banco.py:52`, `:315` |
| Instante da borda C15 | **1 ERROR** em `test_RED_o_que_segura_entrega_o_dia_do_instante_as_duas_portas`. `app/chamados/tests/test_e3_r3_c15_sem_banco.py:268` | O módulo simulado oferece `porta_da_tarefa`. `o_que_segura` passou a importar `publicacao_da_retencao`, antes de examinar a lista vazia. `app/chamados/tests/test_e3_r3_c15_sem_banco.py:278`, `app/folha/fora_da_folha.py:269` | **Sim**, em `7a6449c79`. A base importava `porta_da_tarefa`. `8cca5719b:app/folha/fora_da_folha.py:291` | **Teste.** Atualizar o dublê do import e manter o assert G2 de que retenção e informativo recebem o mesmo dia civil do `agora` da borda. `app/chamados/tests/test_e3_r3_c15_sem_banco.py:282`, `app/folha/fora_da_folha.py:273`, `:279`, `:295` | `app/chamados/tests/test_e3_r3_c15_sem_banco.py:278` |
| Marcas por data C14 | **1 FAIL** em `test_RED_grupo_nao_promete_marcar_o_que_a_tela_nao_marca`. `app/chamados/tests/test_e3_r3_c14_sem_banco.py:436` | O teste espera só `dias_sem_porta`. O drawer também marca `dias_sem_leitura`. `app/chamados/tests/test_e3_r3_c14_sem_banco.py:440`, `app/templates/folha/_retrato_o_que_fazer.html:46` | **Sim**, em `7a6449c79`. A base só marcava `dias_sem_porta`. `8cca5719b:app/templates/folha/_retrato_o_que_fazer.html:46` | **Teste.** Esperar as duas marcas e manter a checagem da docstring. O contrato `DESENHOS-DA-NOITE 2B` + L-099 preserva os dois tipos de dia na linha mista, e `_grupo` documenta a marca junto à data. `app/folha/fora_da_folha.py:94`, `:99` | `app/chamados/tests/test_e3_r3_c14_sem_banco.py:440` |
| Contagem de asserts | **1 FAIL** no subteste `test_e3_degrau_dono_e_porta`. `app/chamados/tests/test_e4c_f5_duble_conforme.py:77` | A obra acrescentou o assert de persistência de `tarefas_retencao`. O contador AST dá 137 na obra e 136 no merge-base e na `main`. `app/chamados/tests/test_e3_degrau_dono_e_porta.py:930`, `app/chamados/tests/test_e4c_f5_duble_conforme.py:20`, `:29` | **Sim**, em `7a6449c79`. `7a6449c79:app/chamados/tests/test_e3_degrau_dono_e_porta.py:930` | **Teste.** Atualizar a referência de 136 para 137 e manter o assert novo, conforme o contrato do selo de contagem. `app/chamados/tests/test_e4c_f5_duble_conforme.py:14`, `:49` | `app/chamados/tests/test_e4c_f5_duble_conforme.py:20` |
| Ruff | **1 FAIL** em `test_ruff_zero`. `app/core/tests/test_contract_esmeril.py:22` | B023. A lambda captura `tarefas`, variável do laço, sem vinculá-la na assinatura. `app/chamados/tests/test_e3_r3_c5_sem_banco.py:129`, `:137` | **Sim**, em `7a6449c79`. A base usava um dublê de `_porta` com `side_effect`. `8cca5719b:app/chamados/tests/test_e3_r3_c5_sem_banco.py:135` | **Teste.** Vincular o valor da iteração com `lambda c, d, tarefas=tarefas: tarefas[d]`, conforme o contrato Esmeril de corrigir na origem. `app/core/tests/test_contract_esmeril.py:24` | **`app/chamados/tests/test_e3_r3_c5_sem_banco.py:137:82`** |

A atribuição à base é por comparação de código. Resultado de uma inteira no merge-base ou após as curas [nao verificado].

## 03/12 10:56 · sessao e0e43724d05a · E4C-F5-82-FALTA · leitura · origem=Code

RESUMO — A c18 deixou uma entrada obsoleta na lista de relógios e fez o censo contar uma rota web já existente. A mesma divergência em `MAPA.md` explica os dois selos de diagrama. `app/api/tests/test_chamados_v2_destino.py:20` `app/core/tests/testes_sem_relogio.txt:15` `app/chamados/views.py:1338` `app/core/management/commands/gerar_diagrama.py:923`

| Falha | Causa | Da obra? | Cura | Sítio |
|---|---|---|---|---|
| `test_a_lista_so_encolhe` | O `freeze_time` faz o varredor devolver zero para o arquivo inteiro. A entrada ficou na lista e caiu em `lista − soltos`. `app/core/tests/test_selo_teste_sem_relogio.py:28–35,72–74` | **c18.** Ela congelou a classe e o `timezone.now()` novo já roda sob esse congelamento. Na c16 e em `c4b20682b`, o `localdate()` antigo ainda era detectado e a entrada era válida. `app/api/tests/test_chamados_v2_destino.py:20,43,75` `dfb96e003:app/api/tests/test_chamados_v2_destino.py:41` `c4b20682b:app/api/tests/test_chamados_v2_destino.py:37` | A obra mantém `@freeze_time('2026-10-20 12:00:00')` e retira a entrada da lista. `app/api/tests/test_chamados_v2_destino.py:20` `app/core/tests/testes_sem_relogio.txt:15` | `app/core/tests/testes_sem_relogio.txt:15` |
| `test_MORDE_o_mmd_commitado_bate_com_o_codigo` | O rótulo da asserção cita o `.mmd`, mas a saída do gerador aponta `MAPA.md`. Ao aparecer `request.POST.get('chamado_id')`, a rota existente de correção passa a contar como uma porta de escrita sem trilha. `app/core/tests/test_selo_diagrama_do_codigo.py:44–47` `app/chamados/urls.py:19` `app/chamados/views.py:1338` `app/core/portas_da_tela.py:53–55,115–124` | **c18.** Na c16, em `c4b20682b` e na base ancestral `dc4b9867d`, a view barrava outros métodos com `!= 'POST'`, forma que o censo não reconhece. O import novo de `recusa_da_solicitacao_de_correcao` fica fora das portas que geram arestas. `dfb96e003:app/chamados/views.py:1325` `c4b20682b:app/chamados/views.py:1325` `dc4b9867d:app/chamados/views.py:1325` `app/chamados/views.py:1323` `app/core/management/commands/gerar_diagrama.py:45–56,209–224` | A obra roda `python3 bin/gerar_diagrama.py` na cópia da c18 e inclui o `MAPA.md` regenerado. O delta estático é **+1 porta e +1 sem trilha**. O `.mmd` coincide com o código. `bin/gerar_diagrama.py:15–16` `app/core/management/commands/gerar_diagrama.py:841–844,923–934` | `app/docs/MAPA.md:236` |
| `test_MORDE_uma_aresta_a_mais_no_mmd_derruba_o_selo` | A falha ocorre no segundo check. O `finally` já restaurou o `.mmd` após inserir `c_gerar_celulas --> c_health_crawl`, e o check conjunto ainda encontra o `MAPA.md` divergente. `app/core/tests/test_selo_diagrama_do_codigo.py:88–98` `app/core/management/commands/gerar_diagrama.py:923–930` | **c18**, pelo mesmo efeito de `request.POST` no censo. `app/chamados/views.py:1338` `app/core/portas_da_tela.py:53–55` | A mesma regeneração do mapa pela obra resolve a causa dos dois selos. `app/core/management/commands/gerar_diagrama.py:920–934` | `app/core/tests/test_selo_diagrama_do_codigo.py:98` `app/docs/MAPA.md:236` |

_9887 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
