# CODEX-ESTADO

> Ultima resposta processada: **06/12/2026 06:02** · publicado em **06/12/2026 06:02** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 06/12 06:02 · sessao 6d96d27dccc4 · E4B-SCA-25-COBRANCA-INDEVIDA · leitura · origem=Code

RESUMO: achado 3 | proximo: corrigir a chamada do subcaso porta e registrar os dois REDs que c27 já satisfaz | onde: app/ponto/tests/test_e4b_c5_sem_banco.py:1483

Os 10 `FAIL` do recorte B são falhas por asserção de regra. Dos três `ERROR`, um é um RED mal formado e dois são artefatos esperados da troca de código sob os mutantes P1. A tabela segue a ordem do anexo `red_B.log` e cita a linha de cada ocorrência. O `OK, Ran 180` em c34 consta do enunciado. O conteúdo de `only_c34.log` [nao verificado].

| Teste | Commit que criou ou alterou | RED-CERTO | ARTEFATO | SUSPEITO | [nao verificado]
|---|---|---|---|---|
| `test_RED_c32_rejulgamento_e_pos_vinculo_leem_a_via_humana` (`leitor='porta'`) | c32 `d03c5af1d` | — | — | `TypeError` ao omitir `motivo_recalculo`. A chamada para antes da asserção de despacho. `app/ponto/tests/test_e4b_c5_sem_banco.py:1483` |
| `test_MUTANTE_localdate_no_rabo_morre` | Criado em `58de06922`, âncora alterada em c33 `5637f6735` | — | A troca de `hoje` por `timezone.localdate()` procura o literal de c32. Em c27, o corte usa `_hoje_j`. O `RuntimeError` ocorre ao instalar o mutante. `app/colaboradores/tests/test_feriado_matriz_p1.py:59`, `app/colaboradores/tests/test_feriado_matriz_p1.py:86`, c27 `app/ponto/portas/celula.py:478` | — |
| `test_MUTANTE_maior_vira_maior_igual_morre` | Criado em `58de06922`, âncora alterada em c33 `5637f6735` | — | A troca de `>` por `>=` procura o mesmo literal de c32. Em c27, a contagem da âncora dá zero e o cenário fica sem execução. `app/colaboradores/tests/test_feriado_matriz_p1.py:71`, `app/colaboradores/tests/test_feriado_matriz_p1.py:86`, c27 `app/ponto/portas/celula.py:478` | — |
| `test_RED_evento_da_frota_le_a_folga_sem_despachar_ao_cartorio` | c28 `71185a8c4` substituiu o teste anterior. c34 `523eaed5a` ajustou o carregador. | O consumidor deve ler a folga sem despachar ao cartório. O mock recebeu uma chamada, contra zero esperadas. `app/ponto/tests/test_e4b_c5_sem_banco.py:225`, `app/ponto/tests/test_e4b_c5_sem_banco.py:426` | — | — |
| `test_RED_c32_frota_lavra_folga_com_carimbos_iguais` | c32 `d03c5af1d` | Com `julgada_em == regenerada_em`, a folga publicada deve trazer a lavra com o chamado. Saiu `None`, esperado `[5]`. `app/chamados/tests/test_e2_celula_regenerada_reavalia.py:335`, `app/chamados/tests/test_e2_celula_regenerada_reavalia.py:337` | — | — |
| `test_red_2_intervalo_frota_sem_recalculo` | Já presente em `1992f7a41`. c28 `71185a8c4` mudou a regra esperada. c34 `523eaed5a` acrescentou a asserção que falhou. | A frota deve julgar a folga antes do consumo, mesmo com `recalculo=False`. `julgada_em` veio `None`. `app/chamados/tests/test_e2_celula_regenerada_reavalia.py:290`, `app/chamados/tests/test_e2_celula_regenerada_reavalia.py:293` | — | — |
| `test_RED_c32_rejulgamento_e_pos_vinculo_leem_a_via_humana` (`leitor='pos_vinculo'`) | c32 `d03c5af1d` | Só o dia com via `admin` deve ser pulado. c27 pulou os dois dias pelo rótulo `justificado`, dando `2 != 1`. `app/ponto/tests/test_e4b_c5_sem_banco.py:1464`, `app/ponto/tests/test_e4b_c5_sem_banco.py:1489`, c27 `app/colaboradores/services/pos_vinculo.py:68` | — | — |
| `test_RED_c32_carimbo_nao_decide_despacho_da_folga` (`julgada_em_anterior=14:00:00 UTC`) | c32 `d03c5af1d` | Com carimbo igual ao da reescrita, a lavra já deve existir quando o evento sai. Saiu `[None]`. `app/ponto/tests/test_e4b_c5_sem_banco.py:1281`, `app/ponto/tests/test_e4b_c5_sem_banco.py:1288` | — | — |
| `test_RED_c32_carimbo_nao_decide_despacho_da_folga` (`julgada_em_anterior=14:00:01 UTC`) | c32 `d03c5af1d` | Com carimbo um segundo posterior ao da reescrita, vale a mesma ordem. O evento saiu com `[None]` em vez da lavra. `app/ponto/tests/test_e4b_c5_sem_banco.py:1281`, `app/ponto/tests/test_e4b_c5_sem_banco.py:1288` | — | — |
| `test_RED_c32_folga_com_decisao_humana_chega_ao_juiz` | c32 `d03c5af1d` | A folga com cobrança e decisão humana deve chegar ao juiz, preservando `trabalhou/admin`. A asserção que falhou foi a do despacho, com zero chamadas em vez de uma. `app/ponto/tests/test_e4b_c5_sem_banco.py:1294`, `app/ponto/tests/test_e4b_c5_sem_banco.py:1295`, `app/ponto/tests/test_e4b_c5_sem_banco.py:1296` | — | — |
| `test_RED_cadastro_da_frota_lavra_a_folga_antes_do_consumo` (`fim_vinculo=None`) | c28 `71185a8c4`. Fixture compartilhada ajustada em c29, c30 e c32. | A frota deve julgar a folga reescrita antes do consumo. A célula ficou com o julgamento das 13:59, anterior à reescrita das 14:00 UTC. `app/ponto/tests/test_e4b_c5_sem_banco.py:1209`, `app/ponto/tests/test_e4b_c5_sem_banco.py:1257` | — | — |
| `test_RED_cadastro_da_frota_lavra_a_folga_antes_do_consumo` (`fim_vinculo=2026-12-02`) | c28 `71185a8c4`. Fixture compartilhada ajustada em c29, c30 e c32. | A folga cobrada fora da vigência também deve receber o carimbo da reescrita. `regenerada_em` veio `None`. c27 grava `trabalha` e `dna` nesse ramo do passado. `app/ponto/tests/test_e4b_c5_sem_banco.py:1206`, `app/ponto/tests/test_e4b_c5_sem_banco.py:1258`, c27 `app/ponto/portas/celula.py:272`, c27 `app/ponto/portas/celula.py:279` | — | — |
| `test_RED_com_recalculo_reescrita_lavra_antes_do_evento` | c29 `9704418a6`. Fixture compartilhada ajustada em c30 e c32. | Com recálculo, o evento deve sair depois do julgamento da reescrita. O evento capturou 13:59 em vez de 14:00 UTC. `app/ponto/tests/test_e4b_c5_sem_banco.py:959`, `app/ponto/tests/test_e4b_c5_sem_banco.py:1276` | — | — |

**Subcaso `porta`.** c29 tornou `motivo_recalculo` opcional. c32 escreveu a chamada usando esse default, disponível em c34. Em c27, o argumento é obrigatório. Em c35, passar `motivo_recalculo='c32'` na chamada do teste. Pela leitura do código, c27 então filtraria os dois dias por `justificado`, faria zero chamadas ao cartório e chegaria à asserção que exige uma chamada só para `DIA`. Essa execução após o ajuste [nao verificado]. O `FAIL` de `pos_vinculo` comprova a regra naquele leitor. c29 `app/ponto/portas/celula.py:431`, c34 `app/ponto/portas/celula.py:429`, c27 `app/ponto/portas/celula.py:406`, c27 `app/ponto/portas/celula.py:474`, `app/ponto/tests/test_e4b_c5_sem_banco.py:1483`, `app/ponto/tests/test_e4b_c5_sem_banco.py:1485`, `app/ponto/tests/test_e4b_c5_sem_banco.py:1489`.

**Mutantes P1.** Ronald ajustou as duas âncoras em c33 para acompanhar o corte direto em `hoje` introduzido por c32. O literal `if _d > hoje or _d in _humanas:` existe em c32 e c34. Em c27 há `_hoje_j = hoje` e a condição usa `_hoje_j`. O `RuntimeError` é o comportamento esperado do recorte B e antecede a asserção `MORDE` que demonstraria a morte de cada mutante. `app/colaboradores/tests/test_feriado_matriz_p1.py:59`, `app/colaboradores/tests/test_feriado_matriz_p1.py:71`, `app/colaboradores/tests/test_feriado_matriz_p1.py:84`, `app/colaboradores/tests/test_feriado_matriz_p1.py:149`, c27 `app/ponto/portas/celula.py:473`, c27 `app/ponto/portas/celula.py:478`, c34 `app/ponto/portas/celula.py:501`.

**Cobertura do rito.** Nenhuma das 13 ocorrências é de teste intocado pela obra. Os dois métodos P1 já existiam, mas c33 alterou a mutação que cada um aplica. Dois REDs novos do módulo de frota ficaram fora do vermelho. O de c29 exige que a frota sem cobrança viva preserve o julgamento anterior e dispense o cartório, comportamento que c27 já tem com `recalculo=False`. O de c30 exige ausência de trava nessa frota, e o trecho correspondente de c27 já entra na regeneração sem essa trava. São lacunas do RED contra **c27**. Os mutantes da obra explicitam as regressões que esses testes cobrem. `app/colaboradores/tests/test_feriado_matriz_p1.py:153`, `app/colaboradores/tests/test_feriado_matriz_p1.py:162`, `app/ponto/tests/test_e4b_c5_sem_banco.py:1262`, `app/ponto/tests/test_e4b_c5_sem_banco.py:1269`, c27 `app/escala/services/cadastro_tipo.py:353`, c27 `app/ponto/portas/celula.py:225`, c27 `app/ponto/portas/celula.py:469`, `app/chamados/tests/e4b_c7_mutantes.py:114`, `app/chamados/tests/e4b_c7_mutantes.py:151`.

A leitura literal de “todo teste alterado” também alcança o controle de paridade que c34 renomeou e os três testes que passaram a gravar a via `admin` na fixture, preservando as asserções anteriores. O recorte não certifica que todo teste alterado tenha um RED contra c27. Resultados fora dos nove módulos [nao verificado]. `app/ponto/tests/test_e4b_c5_sem_banco.py:1516`, `app/ponto/tests/test_ordem_regen_julga_antes_do_dinheiro.py:123`, `app/ponto/tests/test_porta_celula_dia.py:282`, `app/ponto/tests/test_reverter_regen_recalcula_dinheiro.py:245`.

```text
RED-CERTO E4B-SCA-25-COBRANCA-INDEVIDA test_RED_c32_rejulgamento_e_pos_vinculo_leem_a_via_humana[porta] volta — passar motivo_recalculo para chegar à asserção em c27. app/ponto/tests/test_e4b_c5_sem_banco.py:1483
RED-CERTO E4B-SCA-25-COBRANCA-INDEVIDA test_MUTANTE_localdate_no_rabo_morre artefato — âncora de c32 ausente em c27. app/colaboradores/tests/test_feriado_matriz_p1.py:59
RED-CERTO E4B-SCA-25-COBRANCA-INDEVIDA test_MUTANTE_maior_vira_maior_igual_morre artefato — âncora de c32 ausente em c27. app/colaboradores/tests/test_feriado_matriz_p1.py:71
RED-CERTO E4B-SCA-25-COBRANCA-INDEVIDA test_RED_evento_da_frota_le_a_folga_sem_despachar_ao_cartorio ok — app/ponto/tests/test_e4b_c5_sem_banco.py:426
RED-CERTO E4B-SCA-25-COBRANCA-INDEVIDA test_RED_c32_frota_lavra_folga_com_carimbos_iguais ok — app/chamados/tests/test_e2_celula_regenerada_reavalia.py:337
RED-CERTO E4B-SCA-25-COBRANCA-INDEVIDA test_red_2_intervalo_frota_sem_recalculo ok — app/chamados/tests/test_e2_celula_regenerada_reavalia.py:293
RED-CERTO E4B-SCA-25-COBRANCA-INDEVIDA test_RED_c32_rejulgamento_e_pos_vinculo_leem_a_via_humana[pos_vinculo] ok — app/ponto/tests/test_e4b_c5_sem_banco.py:1489
RED-CERTO E4B-SCA-25-COBRANCA-INDEVIDA test_RED_c32_carimbo_nao_decide_despacho_da_folga[14:00:00 UTC] ok — app/ponto/tests/test_e4b_c5_sem_banco.py:1288
RED-CERTO E4B-SCA-25-COBRANCA-INDEVIDA test_RED_c32_carimbo_nao_decide_despacho_da_folga[14:00:01 UTC] ok — app/ponto/tests/test_e4b_c5_sem_banco.py:1288
RED-CERTO E4B-SCA-25-COBRANCA-INDEVIDA test_RED_c32_folga_com_decisao_humana_chega_ao_juiz ok — app/ponto/tests/test_e4b_c5_sem_banco.py:1295
RED-CERTO E4B-SCA-25-COBRANCA-INDEVIDA test_RED_cadastro_da_frota_lavra_a_folga_antes_do_consumo[fim_vinculo=None] ok — app/ponto/tests/test_e4b_c5_sem_banco.py:1209
RED-CERTO E4B-SCA-25-COBRANCA-INDEVIDA test_RED_cadastro_da_frota_lavra_a_folga_antes_do_consumo[fim_vinculo=2026-12-02] ok — app/ponto/tests/test_e4b_c5_sem_banco.py:1206
RED-CERTO E4B-SCA-25-COBRANCA-INDEVIDA test_RED_com_recalculo_reescrita_lavra_antes_do_evento ok — app/ponto/tests/test_e4b_c5_sem_banco.py:1276
RED-CERTO E4B-SCA-25-COBRANCA-INDEVIDA test_RED_frota_sem_cobranca_viva_nao_despacha_folga_ao_cartorio volta — registrar que a asserção já passa em c27 e demonstrar a regressão de c29 contra o pai imediato ou o mutante. app/ponto/tests/test_e4b_c5_sem_banco.py:1266
RED-CERTO E4B-SCA-25-COBRANCA-INDEVIDA test_RED_frota_sem_cobranca_viva_nao_trava_colaborador volta — registrar que a asserção já passa em c27 e demonstrar a regressão de c30 contra o pai imediato ou o mutante. app/ponto/tests/test_e4b_c5_sem_banco.py:1271
```

## 06/12 05:53 · sessao 422453c473d7 · E4B-SCA-25-COBRANCA-INDEVIDA · construtor · origem=Code

A c34 está na cópia de trabalho, sem commit. O `MSG:` traz a LEI-AKITA com os leitores por arquivo e linha e a medida fornecida da `sonda_universo_c33` de 0 mudanças em 839 células, sendo 0 em 191 na 09/2026. [r.md](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-201950/app/r.md:5) [nao verificado]

Os **112 testes sem banco passaram**. Com as fontes do pai de c28 em memória, o RED do evento chegou a `cartorio.assert_not_called()` e acusou uma chamada. O cenário `furo` passou no pai e ficou como controle de paridade. O teste ORM agora afirma a presença do julgamento antes de comparar os carimbos. [Prova local](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-201950/app/r.md:16) · [Asserção ORM](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-201950/app/chamados/tests/test_e2_celula_regenerada_reavalia.py:293) [nao verificado]

O executor local registrou **56/56 mutantes mortos por asserção**. `evento_volta_a_despachar` recoloca o despacho do consumidor ao cartório. `regen_sem_julgar_folga` remove a lavra anterior à emissão. `resposta_depende_do_chamador` permite que só o consumidor aceite a folga sem a lavra exigida pelos outros leitores. [Mutantes](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-201950/app/r.md:19)

O instrumento de leitura da SOMBRA grava a foto integral de `FechamentoMensal` da 09/2026 e calcula o SHA-256 do arquivo gravado. Os comandos exatos de PRE e POS, os rótulos `--only` e os híbridos c28, c29, c30, c32 e c33 estão no relato. A execução com Django, os hashes reais e a certificação pelo Code e pelo opus ficam [nao verificado]. [Comandos PRE/POS](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-201950/app/r.md:46) · [Rótulos e RED por commit](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-201950/app/r.md:24) [nao verificado]

## 06/12 05:43 · sessao 97e3afa5c680 · E4B-SCA-25-COBRANCA-INDEVIDA · leitura · origem=Code

RESUMO: vermelho | proximo: corrigir a prova de RED em c34 | onde: app/ponto/tests/test_cadastro_futuro_sem_banco.py:400

Usei `git show --stat`, os diffs dos commits e a busca `-S` para conferir os nomes introduzidos. `NAO-TOCADO` indica corpo de teste intacto, inclusive quando o commit alterou o carregador compartilhado. As linhas da triagem apontam para a versão do teste usada em cada execução. Os vereditos cobrem os módulos do anexo. Suíte integral e execução dos mutantes externos ao recorte ficam [nao verificado]. `app/ponto/tests/test_e4b_c5_sem_banco.py:224`, `app/ponto/tests/test_cadastro_futuro_sem_banco.py:400`, `app/chamados/tests/e4b_c7_mutantes.py:337`.

### c28 · 71185a8c4

O pai ainda chama `_julgar_folgas_reescritas_do_lote` antes das etapas de retenção e retratação. Os dois carregadores AST de c28 deixaram de incluir essa função. O consumidor captura a exceção e contabiliza `falhas=1`, por isso a quebra aparece como `FAIL`. O teste do evento isolado substitui `test_RED_evento_da_frota_entrega_folga_ao_cartorio_antes_do_csf` e tem nome e expectativa novos. `app/chamados/reconciliador.py:1640`, `app/chamados/reconciliador.py:1605` (pai), `app/ponto/tests/test_e4b_c5_sem_banco.py:224`, `app/ponto/tests/test_os6_turno_aberto_saida.py:337`, `app/ponto/tests/test_e4b_c5_sem_banco.py:416` (c28).

O `TypeError` vem da comparação de `julgada_em=None` com `regenerada_em=FakeDatetime`. A chamada de regeneração chegou ao fim e a célula já estava de folga. A ausência de julgamento é relevante para a regra, mas a comparação precisa produzir uma falha de asserção quando o carimbo estiver ausente. `app/chamados/tests/test_e2_celula_regenerada_reavalia.py:289`, `app/chamados/tests/test_e2_celula_regenerada_reavalia.py:293` (c28).

```text
c28 | test_red_2_intervalo_frota_sem_recalculo | ALTERADO-em-c | não | TypeError ao comparar None com FakeDatetime | — | app/chamados/tests/test_e2_celula_regenerada_reavalia.py:293
c28 | test_RED_36424_o_evento_executa_csf_uma_vez_com_premissa_viva | NAO-TOCADO | não | carregador omite _julgar_folgas_reescritas_do_lote, falhas=1 | — | app/ponto/tests/test_e4b_c5_sem_banco.py:254
c28 | test_RED_conversa_impede_retratacao_generica_do_turno (premissa_morta=False) | NAO-TOCADO | não | mesmo NameError capturado, falhas=1 | — | app/ponto/tests/test_e4b_c5_sem_banco.py:320
c28 | test_RED_conversa_impede_retratacao_generica_do_turno (premissa_morta=True) | NAO-TOCADO | não | mesmo NameError capturado, falhas=1 | — | app/ponto/tests/test_e4b_c5_sem_banco.py:320
c28 | test_RED_conversa_redirecionada_impede_fecho_por_lastro | NAO-TOCADO | não | mesmo NameError capturado, falhas=1 | — | app/ponto/tests/test_e4b_c5_sem_banco.py:278
c28 | test_RED_evento_da_frota_le_a_folga_sem_despachar_ao_cartorio | NOVO-em-c | não | mesmo NameError, para em falhas=1 antes de cartorio.assert_not_called() | — | app/ponto/tests/test_e4b_c5_sem_banco.py:429
c28 | test_RED_evento_executa_csf_antes_da_absolvicao_generica | NAO-TOCADO | não | mesmo NameError capturado, falhas=1 | — | app/ponto/tests/test_e4b_c5_sem_banco.py:347
c28 | test_RED_folga_de_hoje_reentrega_amanha_e_fecha | NAO-TOCADO | não | mesmo NameError capturado, falhas=1 | — | app/ponto/tests/test_e4b_c5_sem_banco.py:402
c28 | test_RED_42148_saida_religa_no_corte_carimba_e_fecha_antes_da_baixa | NAO-TOCADO | não | NameError de _julgar_folgas_reescritas_do_lote registrado no evento | — | app/ponto/tests/test_os6_turno_aberto_saida.py:100, app/ponto/tests/test_os6_turno_aberto_saida.py:620
c28 | test_RED_e2_falha_de_c7_desfaz_carimbo_e_segunda_passada_fecha | NAO-TOCADO | não | o evento registra NameError antes da falha injetada em C7 | — | app/ponto/tests/test_os6_turno_aberto_saida.py:106, app/ponto/tests/test_os6_turno_aberto_saida.py:610
c28 | test_RED_e2_falha_de_carimbo_interrompe_as_etapas_que_dependem_dele | NAO-TOCADO | não | o evento registra NameError antes da falha injetada no carimbo | — | app/ponto/tests/test_os6_turno_aberto_saida.py:112, app/ponto/tests/test_os6_turno_aberto_saida.py:610
c28 | test_RED_e2_falha_python_do_c6_impede_baixa_e_permite_repetir | NAO-TOCADO | não | o evento registra NameError antes da falha injetada em C6 | — | app/ponto/tests/test_os6_turno_aberto_saida.py:109, app/ponto/tests/test_os6_turno_aberto_saida.py:610
c28 | test_RED_e2_retem_setembro_entregue_e_processa_novembro | NAO-TOCADO | não | NameError de _julgar_folgas_reescritas_do_lote registrado no evento | — | app/ponto/tests/test_os6_turno_aberto_saida.py:115, app/ponto/tests/test_os6_turno_aberto_saida.py:620
c28 | test_RED_falha_da_fabrica_mantem_evento_pendente_e_preserva_carimbo_e_fecho | NAO-TOCADO | não | o evento registra NameError antes da falha injetada na fábrica | — | app/ponto/tests/test_os6_turno_aberto_saida.py:121, app/ponto/tests/test_os6_turno_aberto_saida.py:596
c28 | test_RED_k6_falha_no_insert_da_retencao_de_setembro_impede_baixa | NAO-TOCADO | não | a chamada ao nome omitido precede o INSERT K6, e a lista de inserções ficou vazia | erro do evento nesse subcaso [nao verificado] | app/ponto/tests/test_os6_turno_aberto_saida.py:606, app/chamados/reconciliador.py:1640 (pai)
c28 | test_RED_outbox_reserva_evento_posterior_ao_inicio_da_rodada | NAO-TOCADO | não | NameError de _julgar_folgas_reescritas_do_lote registrado no primeiro evento | — | app/ponto/tests/test_os6_turno_aberto_saida.py:103, app/ponto/tests/test_os6_turno_aberto_saida.py:620
c28 | test_RED_cadastro_da_frota_lavra_a_folga_antes_do_consumo (fim_vinculo=None) | NOVO-em-c | sim, julgamento 13:59 anterior à reescrita 14:00 | — | — | app/ponto/tests/test_e4b_c5_sem_banco.py:1189
c28 | test_RED_cadastro_da_frota_lavra_a_folga_antes_do_consumo (fim_vinculo=2026-12-02) | NOVO-em-c | sim, a reescrita saiu sem regenerada_em, pré-condição da lavra | — | — | app/ponto/tests/test_e4b_c5_sem_banco.py:1186, app/ponto/portas/celula.py:277 (pai)
```

Também houve um teste alterado que passou no pai. `test_RED_juiz_responde_igual_para_os_tres_chamadores` acrescentou o cenário `furo`, que o juiz do pai já barrava pelo veredito. Esse cenário não demonstrou RED para c28. `app/ponto/tests/test_e4b_c5_sem_banco.py:1426` (c28), `app/ponto/supra_juiz.py:603` (pai).

### c29 · 9704418a6

Os 22 `NameError` são de `_reescrever_grade_gerada`. A função já existe no pai c28, nascido ali segundo `-S`, e o pai a chama nas linhas 274 e 304 mostradas no traceback. c29 removeu a função e suas chamadas do código regular e também retirou o nome da lista do carregador AST. No híbrido, o carregador de c29 seleciona o corpo do pai, mas deixa sua dependência de fora. O erro antecede as asserções dos 22 testes. `app/ponto/portas/celula.py:112`, `app/ponto/portas/celula.py:274`, `app/ponto/portas/celula.py:304` (pai), `app/ponto/tests/test_cadastro_futuro_sem_banco.py:27`, `app/ponto/tests/test_cadastro_futuro_sem_banco.py:400` (c29).

```text
c29 | test_admin_tipo | NAO-TOCADO | não | AST omite _reescrever_grade_gerada | — | app/ponto/tests/test_cadastro_futuro_sem_banco.py:541
c29 | test_calendario_alcanca_gerada_alem_da_janela_e_so_ela | NAO-TOCADO | não | mesmo NameError do AST | — | app/ponto/tests/test_cadastro_futuro_sem_banco.py:698
c29 | test_calendario_preserva_foto_manual_e_passado | NAO-TOCADO | não | mesmo NameError do AST | — | app/ponto/tests/test_cadastro_futuro_sem_banco.py:684
c29 | test_corrigir_escala_retroativa_com_piso_amanha | NAO-TOCADO | não | mesmo NameError do AST | — | app/ponto/tests/test_cadastro_futuro_sem_banco.py:666
c29 | test_executar_vinculo | NAO-TOCADO | não | mesmo NameError do AST, no ramo de fim de vínculo | — | app/ponto/tests/test_cadastro_futuro_sem_banco.py:480
c29 | test_fechar_vigencia | NAO-TOCADO | não | mesmo NameError do AST, no ramo de fim de vínculo | — | app/ponto/tests/test_cadastro_futuro_sem_banco.py:505
c29 | test_feriado_excluido | NAO-TOCADO | não | mesmo NameError do AST | — | app/ponto/tests/test_cadastro_futuro_sem_banco.py:578
c29 | test_feriado_movido_atualiza_data_antiga | NAO-TOCADO | não | mesmo NameError do AST | — | app/ponto/tests/test_cadastro_futuro_sem_banco.py:585
c29 | test_feriado_nao_escolhe_outra_geradora_sobreposta | NAO-TOCADO | não | mesmo NameError do AST | — | app/ponto/tests/test_cadastro_futuro_sem_banco.py:752
c29 | test_feriado_salvo | NAO-TOCADO | não | mesmo NameError do AST | — | app/ponto/tests/test_cadastro_futuro_sem_banco.py:572
c29 | test_foto_mensal_inclui_folga_sem_celula_fora_da_janela | NAO-TOCADO | não | mesmo NameError do AST | — | app/ponto/tests/test_cadastro_futuro_sem_banco.py:787
c29 | test_futuro_sem_lacunas_novas | NAO-TOCADO | não | mesmo NameError do AST | — | app/ponto/tests/test_cadastro_futuro_sem_banco.py:523
c29 | test_marcar_trabalha_em_feriado | NAO-TOCADO | não | mesmo NameError do AST | — | app/ponto/tests/test_cadastro_futuro_sem_banco.py:488
c29 | test_propagar_regeneracao_template | NAO-TOCADO | não | mesmo NameError do AST | — | app/ponto/tests/test_cadastro_futuro_sem_banco.py:498
c29 | test_reavaliar_pela_troca_de_municipio | NAO-TOCADO | não | mesmo NameError do AST | — | app/ponto/tests/test_cadastro_futuro_sem_banco.py:493
c29 | test_regeneracao_idempotente | NAO-TOCADO | não | mesmo NameError do AST | — | app/ponto/tests/test_cadastro_futuro_sem_banco.py:722
c29 | test_relavrar_foto_futura_so_alcanca_existentes | NAO-TOCADO | não | mesmo NameError do AST | — | app/ponto/tests/test_cadastro_futuro_sem_banco.py:744
c29 | test_reverter_para_snapshot | NAO-TOCADO | não | mesmo NameError do AST | — | app/ponto/tests/test_cadastro_futuro_sem_banco.py:592
c29 | test_salvar_calendario | NAO-TOCADO | não | mesmo NameError do AST | — | app/ponto/tests/test_cadastro_futuro_sem_banco.py:654
c29 | test_signal_ancora_futura_so_reescreve_existentes | NAO-TOCADO | não | mesmo NameError do AST | — | app/ponto/tests/test_cadastro_futuro_sem_banco.py:729
c29 | test_signal_vigencia_futura_so_reescreve_existentes | NAO-TOCADO | não | mesmo NameError do AST | — | app/ponto/tests/test_cadastro_futuro_sem_banco.py:737
c29 | test_trocar_calendario | NAO-TOCADO | não | mesmo NameError do AST | — | app/ponto/tests/test_cadastro_futuro_sem_banco.py:646
c29 | test_RED_com_recalculo_reescrita_lavra_antes_do_evento | NOVO-em-c | sim, evento emitido com julgamento 13:59 em vez de 14:00 | — | — | app/ponto/tests/test_e4b_c5_sem_banco.py:1269
c29 | test_RED_frota_sem_cobranca_viva_nao_despacha_folga_ao_cartorio (fim_vinculo=None) | NOVO-em-c | sim, julgar.assert_not_called() viu 1 despacho | — | — | app/ponto/tests/test_e4b_c5_sem_banco.py:1263
c29 | test_RED_frota_sem_cobranca_viva_nao_despacha_folga_ao_cartorio (fim_vinculo=2026-12-02) | NOVO-em-c | sim, julgar.assert_not_called() viu 1 despacho | — | — | app/ponto/tests/test_e4b_c5_sem_banco.py:1263
```

### c30 · 4f06df941

```text
c30 | test_RED_frota_sem_cobranca_viva_nao_trava_colaborador | NOVO-em-c | sim, cadastro.travar.assert_not_called() viu 1 chamada | — | — | app/ponto/tests/test_e4b_c5_sem_banco.py:1270
```

Os dois testes citados de c27 mordem nos pais próprios pela asserção da regra. O de despacho morde nos dois subcasos em c29. O de trava morde em c30, cujo pai travava no ramo `recalculo=False` mesmo sem cobrança viva. Em c30, o teste de despacho passou no pai com as mesmas expectativas, agora acessando o mock pelo retorno `cadastro.julgar`. `app/ponto/tests/test_e4b_c5_sem_banco.py:1263` (c29), `app/ponto/portas/celula.py:235` (pai de c30), `app/ponto/tests/test_e4b_c5_sem_banco.py:1264`, `app/ponto/tests/test_e4b_c5_sem_banco.py:1270` (c30).

### c32 · d03c5af1d

```text
c32 | test_RED_c32_rejulgamento_e_pos_vinculo_leem_a_via_humana (leitor=porta) | NOVO-em-c | sim, o dia sem via humana deveria ser julgado e teve 0 chamadas | — | — | app/ponto/tests/test_e4b_c5_sem_banco.py:1489
c32 | test_RED_c32_rejulgamento_e_pos_vinculo_leem_a_via_humana (leitor=pos_vinculo) | NOVO-em-c | sim, o placar pulou 2 dias por decisão humana em vez de 1 | — | — | app/ponto/tests/test_e4b_c5_sem_banco.py:1493
c32 | test_RED_c32_frota_lavra_folga_com_carimbos_iguais | NOVO-em-c | sim, a lista de chamados da lavra ficou ausente | — | — | app/chamados/tests/test_e2_celula_regenerada_reavalia.py:336
c32 | test_RED_c32_carimbo_nao_decide_despacho_da_folga (carimbo igual) | NOVO-em-c | sim, o evento saiu com lavra_ao_emitir=None | — | — | app/ponto/tests/test_e4b_c5_sem_banco.py:1292
c32 | test_RED_c32_carimbo_nao_decide_despacho_da_folga (carimbo posterior) | NOVO-em-c | sim, o evento saiu com lavra_ao_emitir=None | — | — | app/ponto/tests/test_e4b_c5_sem_banco.py:1292
c32 | test_RED_c32_folga_com_decisao_humana_chega_ao_juiz | NOVO-em-c | sim, a folga com decisão humana teve 0 consultas ao juiz em vez de 1 | — | — | app/ponto/tests/test_e4b_c5_sem_banco.py:1299
```

O teste existente `test_celula_com_veredito_HUMANO_nao_e_rejulgada` passou com ajuste de fixture. Agora registra `justificado` via `admin` e continua esperando zero chamadas. O pai já excluía `justificado` pelo rótulo. A âncora `desfazer_apaga_admin` também foi ajustada no catálogo de mutantes. A execução dessa variante fica [nao verificado]. `app/ponto/tests/test_ordem_regen_julga_antes_do_dinheiro.py:118`, `app/ponto/portas/celula.py:502`, `app/colaboradores/services/pos_vinculo.py:15` (pai), `app/ponto/tests/test_cadastro_futuro_c5.py:38`, `app/ponto/tests/test_cadastro_futuro_c5.py:75`.

### c33 · 5637f6735

O anexo registra 34 testes passando no pai. O diff mostra dois corpos de teste ajustados e duas âncoras compartilhadas atualizadas, sem teste novo. Os quatro casos afetados são ajustes de fixture ou de âncora. `app/ponto/tests/test_porta_celula_dia.py:276`, `app/ponto/tests/test_reverter_regen_recalcula_dinheiro.py:243`, `app/colaboradores/tests/test_feriado_matriz_p1.py:58`.

- `test_reverter_nao_julga_dia_futuro_nem_veredito_humano` congela o relógio em 30/09 para lavrar `trabalhou` via `admin`. O pai já usa a via humana para decidir se deve rejulgar. As expectativas continuam sendo zero chamadas nos dois cenários. `app/ponto/tests/test_porta_celula_dia.py:276`, `app/ponto/portas/celula.py:498` (pai).
- `test_veredito_humano_preserva_ata_mas_dispara_dinheiro` passa a lavrar `justificado` via `admin`. O pai já grava `veredito_via` pela lavra e usa essa via na exclusão do rejulgamento. As asserções existentes de reversão, ata e dinheiro continuam valendo. `app/ponto/tests/test_reverter_regen_recalcula_dinheiro.py:220`, `app/ponto/tests/test_reverter_regen_recalcula_dinheiro.py:243`, `app/ponto/portas/celula.py:498`, `app/ponto/portas/celula.py:1207` (pai).
- `test_MUTANTE_localdate_no_rabo_morre` e `test_MUTANTE_maior_vira_maior_igual_morre` mantêm os cenários e a asserção que exige a morte do mutante. As duas âncoras agora apontam para `if _d > hoje or _d in _humanas`, trecho que já existe no pai c32 e permite aplicar ambas as substituições. `app/colaboradores/tests/test_feriado_matriz_p1.py:59`, `app/colaboradores/tests/test_feriado_matriz_p1.py:71`, `app/colaboradores/tests/test_feriado_matriz_p1.py:148`, `app/ponto/portas/celula.py:501` (pai).

### Volta c34

```text
RED-CERTO E4B-SCA-25-COBRANCA-INDEVIDA test_red_2_intervalo_frota_sem_recalculo volta | afirmar a presença do julgamento antes de comparar os carimbos | app/chamados/tests/test_e2_celula_regenerada_reavalia.py:293 (c28)
RED-CERTO E4B-SCA-25-COBRANCA-INDEVIDA test_RED_36424_o_evento_executa_csf_uma_vez_com_premissa_viva volta | carregar a dependência do consumidor no pai | app/ponto/tests/test_e4b_c5_sem_banco.py:224 (c28)
RED-CERTO E4B-SCA-25-COBRANCA-INDEVIDA test_RED_conversa_impede_retratacao_generica_do_turno volta | carregar a dependência nos dois subcasos | app/ponto/tests/test_e4b_c5_sem_banco.py:224 (c28)
RED-CERTO E4B-SCA-25-COBRANCA-INDEVIDA test_RED_conversa_redirecionada_impede_fecho_por_lastro volta | carregar a dependência do consumidor no pai | app/ponto/tests/test_e4b_c5_sem_banco.py:224 (c28)
RED-CERTO E4B-SCA-25-COBRANCA-INDEVIDA test_RED_evento_da_frota_le_a_folga_sem_despachar_ao_cartorio volta | corrigir o carregador para a prova chegar à asserção de despacho | app/ponto/tests/test_e4b_c5_sem_banco.py:430 (c28)
RED-CERTO E4B-SCA-25-COBRANCA-INDEVIDA test_RED_evento_executa_csf_antes_da_absolvicao_generica volta | carregar a dependência do consumidor no pai | app/ponto/tests/test_e4b_c5_sem_banco.py:224 (c28)
RED-CERTO E4B-SCA-25-COBRANCA-INDEVIDA test_RED_folga_de_hoje_reentrega_amanha_e_fecha volta | carregar a dependência do consumidor no pai | app/ponto/tests/test_e4b_c5_sem_banco.py:224 (c28)
RED-CERTO E4B-SCA-25-COBRANCA-INDEVIDA test_RED_42148_saida_religa_no_corte_carimba_e_fecha_antes_da_baixa volta | carregar a dependência do consumidor no pai | app/ponto/tests/test_os6_turno_aberto_saida.py:337 (c28)
RED-CERTO E4B-SCA-25-COBRANCA-INDEVIDA test_RED_e2_falha_de_c7_desfaz_carimbo_e_segunda_passada_fecha volta | remover o NameError que intercepta a falha C7 | app/ponto/tests/test_os6_turno_aberto_saida.py:610 (c28)
RED-CERTO E4B-SCA-25-COBRANCA-INDEVIDA test_RED_e2_falha_de_carimbo_interrompe_as_etapas_que_dependem_dele volta | remover o NameError que intercepta a falha de carimbo | app/ponto/tests/test_os6_turno_aberto_saida.py:610 (c28)
RED-CERTO E4B-SCA-25-COBRANCA-INDEVIDA test_RED_e2_falha_python_do_c6_impede_baixa_e_permite_repetir volta | remover o NameError que intercepta a falha C6 | app/ponto/tests/test_os6_turno_aberto_saida.py:610 (c28)
RED-CERTO E4B-SCA-25-COBRANCA-INDEVIDA test_RED_e2_retem_setembro_entregue_e_processa_novembro volta | carregar a dependência do consumidor no pai | app/ponto/tests/test_os6_turno_aberto_saida.py:337 (c28)
RED-CERTO E4B-SCA-25-COBRANCA-INDEVIDA test_RED_falha_da_fabrica_mantem_evento_pendente_e_preserva_carimbo_e_fecho volta | remover o NameError que intercepta a falha da fábrica | app/ponto/tests/test_os6_turno_aberto_saida.py:596 (c28)
RED-CERTO E4B-SCA-25-COBRANCA-INDEVIDA test_RED_k6_falha_no_insert_da_retencao_de_setembro_impede_baixa volta | corrigir o carregador antes de aferir o INSERT K6 | app/ponto/tests/test_os6_turno_aberto_saida.py:337 (c28)
RED-CERTO E4B-SCA-25-COBRANCA-INDEVIDA test_RED_outbox_reserva_evento_posterior_ao_inicio_da_rodada volta | carregar a dependência do consumidor no pai | app/ponto/tests/test_os6_turno_aberto_saida.py:337 (c28)
RED-CERTO E4B-SCA-25-COBRANCA-INDEVIDA test_RED_cadastro_da_frota_lavra_a_folga_antes_do_consumo ok | asserções de reescrita e julgamento mordem nos dois subcasos | app/ponto/tests/test_e4b_c5_sem_banco.py:1186 (c28)
RED-CERTO E4B-SCA-25-COBRANCA-INDEVIDA test_RED_juiz_responde_igual_para_os_tres_chamadores volta | o cenário novo já passa no pai, tratar como controle ou demonstrar a diferença de regra na asserção | app/ponto/tests/test_e4b_c5_sem_banco.py:1430 (c28), app/ponto/supra_juiz.py:606 (pai)
RED-CERTO E4B-SCA-25-COBRANCA-INDEVIDA test_admin_tipo volta | carregar _reescrever_grade_gerada do pai | app/ponto/tests/test_cadastro_futuro_sem_banco.py:541 (c29)
RED-CERTO E4B-SCA-25-COBRANCA-INDEVIDA test_calendario_alcanca_gerada_alem_da_janela_e_so_ela volta | mesmo ajuste de carregador | app/ponto/tests/test_cadastro_futuro_sem_banco.py:698 (c29)
RED-CERTO E4B-SCA-25-COBRANCA-INDEVIDA test_calendario_preserva_foto_manual_e_passado volta | mesmo ajuste de carregador | app/ponto/tests/test_cadastro_futuro_sem_banco.py:684 (c29)
RED-CERTO E4B-SCA-25-COBRANCA-INDEVIDA test_corrigir_escala_retroativa_com_piso_amanha volta | mesmo ajuste de carregador | app/ponto/tests/test_cadastro_futuro_sem_banco.py:666 (c29)
RED-CERTO E4B-SCA-25-COBRANCA-INDEVIDA test_executar_vinculo volta | mesmo ajuste de carregador | app/ponto/tests/test_cadastro_futuro_sem_banco.py:480 (c29)
RED-CERTO E4B-SCA-25-COBRANCA-INDEVIDA test_fechar_vigencia volta | mesmo ajuste de carregador | app/ponto/tests/test_cadastro_futuro_sem_banco.py:505 (c29)
RED-CERTO E4B-SCA-25-COBRANCA-INDEVIDA test_feriado_excluido volta | mesmo ajuste de carregador | app/ponto/tests/test_cadastro_futuro_sem_banco.py:578 (c29)
RED-CERTO E4B-SCA-25-COBRANCA-IN

[truncado em 20000 de 25064 caracteres]

## 06/12 05:35 · sessao 9449b075c249 · EXPIRACAO-DA-ABERTA-COPIA-ANTIGA · sonda · origem=Code

RESUMO: achado 1 | proximo: registrar 1 batida com mudança de data_turno em 129.923 apuráveis, 0 de 26.799 em 09/2026 e 0 de 4.631 em 12/2026 (DADO RASPADO:3) | onde: app/ponto/turnos.py:308

```json
{
  "competencia_corrente": "2026-12",
  "competencia_exportada_guardada": "2026-09",
  "destaques_por_competencia_e_empresa": {
    "2026-09": {
      "1": {
        "apuraveis": {"batidas": 59, "data_turno_diferente": 0},
        "hf_da_vespera_noturna": {"hf_0s_a_59s": {"batidas": 0, "data_turno_diferente": 0}, "hf_1min_a_10min": {"batidas": 0, "data_turno_diferente": 0}, "igual_hf": {"batidas": 0, "data_turno_diferente": 0}, "sem_hf": {"batidas": 59, "data_turno_diferente": 0}},
        "hf_do_dia_civil": {"hf_0s_a_59s": {"batidas": 13, "data_turno_diferente": 0}, "hf_1min_a_10min": {"batidas": 0, "data_turno_diferente": 0}, "igual_hf": {"batidas": 13, "data_turno_diferente": 0}, "sem_hf": {"batidas": 0, "data_turno_diferente": 0}}
      },
      "2": {
        "apuraveis": {"batidas": 20914, "data_turno_diferente": 0},
        "hf_da_vespera_noturna": {"hf_0s_a_59s": {"batidas": 505, "data_turno_diferente": 0}, "hf_1min_a_10min": {"batidas": 432, "data_turno_diferente": 0}, "igual_hf": {"batidas": 48, "data_turno_diferente": 0}, "sem_hf": {"batidas": 15170, "data_turno_diferente": 0}},
        "hf_do_dia_civil": {"hf_0s_a_59s": {"batidas": 1610, "data_turno_diferente": 0}, "hf_1min_a_10min": {"batidas": 1488, "data_turno_diferente": 0}, "igual_hf": {"batidas": 188, "data_turno_diferente": 0}, "sem_hf": {"batidas": 159, "data_turno_diferente": 0}}
      },
      "3": {
        "apuraveis": {"batidas": 4785, "data_turno_diferente": 0},
        "hf_da_vespera_noturna": {"hf_0s_a_59s": {"batidas": 83, "data_turno_diferente": 0}, "hf_1min_a_10min": {"batidas": 106, "data_turno_diferente": 0}, "igual_hf": {"batidas": 10, "data_turno_diferente": 0}, "sem_hf": {"batidas": 3433, "data_turno_diferente": 0}},
        "hf_do_dia_civil": {"hf_0s_a_59s": {"batidas": 330, "data_turno_diferente": 0}, "hf_1min_a_10min": {"batidas": 415, "data_turno_diferente": 0}, "igual_hf": {"batidas": 48, "data_turno_diferente": 0}, "sem_hf": {"batidas": 74, "data_turno_diferente": 0}}
      },
      "4": {
        "apuraveis": {"batidas": 1041, "data_turno_diferente": 0},
        "hf_da_vespera_noturna": {"hf_0s_a_59s": {"batidas": 38, "data_turno_diferente": 0}, "hf_1min_a_10min": {"batidas": 28, "data_turno_diferente": 0}, "igual_hf": {"batidas": 2, "data_turno_diferente": 0}, "sem_hf": {"batidas": 648, "data_turno_diferente": 0}},
        "hf_do_dia_civil": {"hf_0s_a_59s": {"batidas": 97, "data_turno_diferente": 0}, "hf_1min_a_10min": {"batidas": 74, "data_turno_diferente": 0}, "igual_hf": {"batidas": 10, "data_turno_diferente": 0}, "sem_hf": {"batidas": 0, "data_turno_diferente": 0}}
      },
      "20": {
        "apuraveis": {"batidas": 0, "data_turno_diferente": 0},
        "hf_da_vespera_noturna": {"hf_0s_a_59s": {"batidas": 0, "data_turno_diferente": 0}, "hf_1min_a_10min": {"batidas": 0, "data_turno_diferente": 0}, "igual_hf": {"batidas": 0, "data_turno_diferente": 0}, "sem_hf": {"batidas": 0, "data_turno_diferente": 0}},
        "hf_do_dia_civil": {"hf_0s_a_59s": {"batidas": 0, "data_turno_diferente": 0}, "hf_1min_a_10min": {"batidas": 0, "data_turno_diferente": 0}, "igual_hf": {"batidas": 0, "data_turno_diferente": 0}, "sem_hf": {"batidas": 0, "data_turno_diferente": 0}}
      },
      "21": {
        "apuraveis": {"batidas": 0, "data_turno_diferente": 0},
        "hf_da_vespera_noturna": {"hf_0s_a_59s": {"batidas": 0, "data_turno_diferente": 0}, "hf_1min_a_10min": {"batidas": 0, "data_turno_diferente": 0}, "igual_hf": {"batidas": 0, "data_turno_diferente": 0}, "sem_hf": {"batidas": 0, "data_turno_diferente": 0}},
        "hf_do_dia_civil": {"hf_0s_a_59s": {"batidas": 0, "data_turno_diferente": 0}, "hf_1min_a_10min": {"batidas": 0, "data_turno_diferente": 0}, "igual_hf": {"batidas": 0, "data_turno_diferente": 0}, "sem_hf": {"batidas": 0, "data_turno_diferente": 0}}
      },
      "29": {
        "apuraveis": {"batidas": 0, "data_turno_diferente": 0},
        "hf_da_vespera_noturna": {"hf_0s_a_59s": {"batidas": 0, "data_turno_diferente": 0}, "hf_1min_a_10min": {"batidas": 0, "data_turno_diferente": 0}, "igual_hf": {"batidas": 0, "data_turno_diferente": 0}, "sem_hf": {"batidas": 0, "data_turno_diferente": 0}},
        "hf_do_dia_civil": {"hf_0s_a_59s": {"batidas": 0, "data_turno_diferente": 0}, "hf_1min_a_10min": {"batidas": 0, "data_turno_diferente": 0}, "igual_hf": {"batidas": 0, "data_turno_diferente": 0}, "sem_hf": {"batidas": 0, "data_turno_diferente": 0}}
      }
    },
    "2026-12": {
      "1": {
        "apuraveis": {"batidas": 15, "data_turno_diferente": 0},
        "hf_da_vespera_noturna": {"hf_0s_a_59s": {"batidas": 0, "data_turno_diferente": 0}, "hf_1min_a_10min": {"batidas": 0, "data_turno_diferente": 0}, "igual_hf": {"batidas": 0, "data_turno_diferente": 0}, "sem_hf": {"batidas": 15, "data_turno_diferente": 0}},
        "hf_do_dia_civil": {"hf_0s_a_59s": {"batidas": 1, "data_turno_diferente": 0}, "hf_1min_a_10min": {"batidas": 1, "data_turno_diferente": 0}, "igual_hf": {"batidas": 0, "data_turno_diferente": 0}, "sem_hf": {"batidas": 0, "data_turno_diferente": 0}}
      },
      "2": {
        "apuraveis": {"batidas": 3742, "data_turno_diferente": 0},
        "hf_da_vespera_noturna": {"hf_0s_a_59s": {"batidas": 87, "data_turno_diferente": 0}, "hf_1min_a_10min": {"batidas": 88, "data_turno_diferente": 0}, "igual_hf": {"batidas": 0, "data_turno_diferente": 0}, "sem_hf": {"batidas": 2660, "data_turno_diferente": 0}},
        "hf_do_dia_civil": {"hf_0s_a_59s": {"batidas": 249, "data_turno_diferente": 0}, "hf_1min_a_10min": {"batidas": 276, "data_turno_diferente": 0}, "igual_hf": {"batidas": 0, "data_turno_diferente": 0}, "sem_hf": {"batidas": 1, "data_turno_diferente": 0}}
      },
      "3": {
        "apuraveis": {"batidas": 737, "data_turno_diferente": 0},
        "hf_da_vespera_noturna": {"hf_0s_a_59s": {"batidas": 11, "data_turno_diferente": 0}, "hf_1min_a_10min": {"batidas": 20, "data_turno_diferente": 0}, "igual_hf": {"batidas": 0, "data_turno_diferente": 0}, "sem_hf": {"batidas": 507, "data_turno_diferente": 0}},
        "hf_do_dia_civil": {"hf_0s_a_59s": {"batidas": 43, "data_turno_diferente": 0}, "hf_1min_a_10min": {"batidas": 48, "data_turno_diferente": 0}, "igual_hf": {"batidas": 0, "data_turno_diferente": 0}, "sem_hf": {"batidas": 0, "data_turno_diferente": 0}}
      },
      "4": {
        "apuraveis": {"batidas": 137, "data_turno_diferente": 0},
        "hf_da_vespera_noturna": {"hf_0s_a_59s": {"batidas": 7, "data_turno_diferente": 0}, "hf_1min_a_10min": {"batidas": 7, "data_turno_diferente": 0}, "igual_hf": {"batidas": 0, "data_turno_diferente": 0}, "sem_hf": {"batidas": 67, "data_turno_diferente": 0}},
        "hf_do_dia_civil": {"hf_0s_a_59s": {"batidas": 13, "data_turno_diferente": 0}, "hf_1min_a_10min": {"batidas": 13, "data_turno_diferente": 0}, "igual_hf": {"batidas": 0, "data_turno_diferente": 0}, "sem_hf": {"batidas": 0, "data_turno_diferente": 0}}
      },
      "20": {
        "apuraveis": {"batidas": 0, "data_turno_diferente": 0},
        "hf_da_vespera_noturna": {"hf_0s_a_59s": {"batidas": 0, "data_turno_diferente": 0}, "hf_1min_a_10min": {"batidas": 0, "data_turno_diferente": 0}, "igual_hf": {"batidas": 0, "data_turno_diferente": 0}, "sem_hf": {"batidas": 0, "data_turno_diferente": 0}},
        "hf_do_dia_civil": {"hf_0s_a_59s": {"batidas": 0, "data_turno_diferente": 0}, "hf_1min_a_10min": {"batidas": 0, "data_turno_diferente": 0}, "igual_hf": {"batidas": 0, "data_turno_diferente": 0}, "sem_hf": {"batidas": 0, "data_turno_diferente": 0}}
      },
      "21": {
        "apuraveis": {"batidas": 0, "data_turno_diferente": 0},
        "hf_da_vespera_noturna": {"hf_0s_a_59s": {"batidas": 0, "data_turno_diferente": 0}, "hf_1min_a_10min": {"batidas": 0, "data_turno_diferente": 0}, "igual_hf": {"batidas": 0, "data_turno_diferente": 0}, "sem_hf": {"batidas": 0, "data_turno_diferente": 0}},
        "hf_do_dia_civil": {"hf_0s_a_59s": {"batidas": 0, "data_turno_diferente": 0}, "hf_1min_a_10min": {"batidas": 0, "data_turno_diferente": 0}, "igual_hf": {"batidas": 0, "data_turno_diferente": 0}, "sem_hf": {"batidas": 0, "data_turno_diferente": 0}}
      },
      "29": {
        "apuraveis": {"batidas": 0, "data_turno_diferente": 0},
        "hf_da_vespera_noturna": {"hf_0s_a_59s": {"batidas": 0, "data_turno_diferente": 0}, "hf_1min_a_10min": {"batidas": 0, "data_turno_diferente": 0}, "igual_hf": {"batidas": 0, "data_turno_diferente": 0}, "sem_hf": {"batidas": 0, "data_turno_diferente": 0}},
        "hf_do_dia_civil": {"hf_0s_a_59s": {"batidas": 0, "data_turno_diferente": 0}, "hf_1min_a_10min": {"batidas": 0, "data_turno_diferente": 0}, "igual_hf": {"batidas": 0, "data_turno_diferente": 0}, "sem_hf": {"batidas": 0, "data_turno_diferente": 0}}
      }
    }
  },
  "fuso": "UTC-03:00",
  "por_empresa_e_competencia": {
    "1": {
      "2026-07": {
        "apuraveis": {"batidas": 2, "data_turno_diferente": 0},
        "hf_da_vespera_noturna": {"hf_0s_a_59s": {"batidas": 0, "data_turno_diferente": 0}, "hf_1min_a_10min": {"batidas": 0, "data_turno_diferente": 0}, "igual_hf": {"batidas": 0, "data_turno_diferente": 0}, "sem_hf": {"batidas": 2, "data_turno_diferente": 0}},
        "hf_do_dia_civil": {"hf_0s_a_59s": {"batidas": 0, "data_turno_diferente": 0}, "hf_1min_a_10min": {"batidas": 0, "data_turno_diferente": 0}, "igual_hf": {"batidas": 0, "data_turno_diferente": 0}, "sem_hf": {"batidas": 2, "data_turno_diferente": 0}}
      },
      "2026-09": {
        "apuraveis": {"batidas": 59, "data_turno_diferente": 0},
        "hf_da_vespera_noturna": {"hf_0s_a_59s": {"batidas": 0, "data_turno_diferente": 0}, "hf_1min_a_10min": {"batidas": 0, "data_turno_diferente": 0}, "igual_hf": {"batidas": 0, "data_turno_diferente": 0}, "sem_hf": {"batidas": 59, "data_turno_diferente": 0}},
        "hf_do_dia_civil": {"hf_0s_a_59s": {"batidas": 13, "data_turno_diferente": 0}, "hf_1min_a_10min": {"batidas": 0, "data_turno_diferente": 0}, "igual_hf": {"batidas": 13, "data_turno_diferente": 0}, "sem_hf": {"batidas": 0, "data_turno_diferente": 0}}
      },
      "2026-10": {
        "apuraveis": {"batidas": 115, "data_turno_diferente": 0},
        "hf_da_vespera_noturna": {"hf_0s_a_59s": {"batidas": 0, "data_turno_diferente": 0}, "hf_1min_a_10min": {"batidas": 0, "data_turno_diferente": 0}, "igual_hf": {"batidas": 0, "data_turno_diferente": 0}, "sem_hf": {"batidas": 115, "data_turno_diferente": 0}},
        "hf_do_dia_civil": {"hf_0s_a_59s": {"batidas": 32, "data_turno_diferente": 0}, "hf_1min_a_10min": {"batidas": 0, "data_turno_diferente": 0}, "igual_hf": {"batidas": 32, "data_turno_diferente": 0}, "sem_hf": {"batidas": 0, "data_turno_diferente": 0}}
      },
      "2026-11": {
        "apuraveis": {"batidas": 104, "data_turno_diferente": 0},
        "hf_da_vespera_noturna": {"hf_0s_a_59s": {"batidas": 0, "data_turno_diferente": 0}, "hf_1min_a_10min": {"batidas": 0, "data_turno_diferente": 0}, "igual_hf": {"batidas": 0, "data_turno_diferente": 0}, "sem_hf": {"batidas": 104, "data_turno_diferente": 0}},
        "hf_do_dia_civil": {"hf_0s_a_59s": {"batidas": 26, "data_turno_diferente": 0}, "hf_1min_a_10min": {"batidas": 0, "data_turno_diferente": 0}, "igual_hf": {"batidas": 24, "data_turno_diferente": 0}, "sem_hf": {"batidas": 0, "data_turno_diferente": 0}}
      },
      "2026-12": {
        "apuraveis": {"batidas": 15, "data_turno_diferente": 0},
        "hf_da_vespera_noturna": {"hf_0s_a_59s": {"batidas": 0, "data_turno_diferente": 0}, "hf_1min_a_10min": {"batidas": 0, "data_turno_diferente": 0}, "igual_hf": {"batidas": 0, "data_turno_diferente": 0}, "sem_hf": {"batidas": 15, "data_turno_diferente": 0}},
        "hf_do_dia_civil": {"hf_0s_a_59s": {"batidas": 1, "data_turno_diferente": 0}, "hf_1min_a_10min": {"batidas": 1, "data_turno_diferente": 0}, "igual_hf": {"batidas": 0, "data_turno_diferente": 0}, "sem_hf": {"batidas": 0, "data_turno_diferente": 0}}
      }
    },
    "2": {
      "2026-04": {
        "apuraveis": {"batidas": 2, "data_turno_diferente": 0},
        "hf_da_vespera_noturna": {"hf_0s_a_59s": {"batidas": 0, "data_turno_diferente": 0}, "hf_1min_a_10min": {"batidas": 0, "data_turno_diferente": 0}, "igual_hf": {"batidas": 0, "data_turno_diferente": 0}, "sem_hf": {"batidas": 2, "data_turno_diferente": 0}},
        "hf_do_dia_civil": {"hf_0s_a_59s": {"batidas": 0, "data_turno_diferente": 0}, "hf_1min_a_10min": {"batidas": 0, "data_turno_diferente": 0}, "igual_hf": {"batidas": 0, "data_turno_diferente": 0}, "sem_hf": {"batidas": 2, "data_turno_diferente": 0}}
      },
      "2026-05": {
        "apuraveis": {"batidas": 30, "data_turno_diferente": 0},
        "hf_da_vespera_noturna": {"hf_0s_a_59s": {"batidas": 0, "data_turno_diferente": 0}, "hf_1min_a_10min": {"batidas": 0, "data_turno_diferente": 0}, "igual_hf": {"batidas": 0, "data_turno_diferente": 0}, "sem_hf": {"batidas": 29, "data_turno_diferente": 0}},
        "hf_do_dia_civil": {"hf_0s_a_59s": {"batidas": 1, "data_turno_diferente": 0}, "hf_1min_a_10min": {"batidas": 5, "data_turno_diferente": 0}, "igual_hf": {"batidas": 1, "data_turno_diferente": 0}, "sem_hf": {"batidas": 1, "data_turno_diferente": 0}}
      },
      "2026-06": {
        "apuraveis": {"batidas": 154, "data_turno_diferente": 0},
        "hf_da_vespera_noturna": {"hf_0s_a_59s": {"batidas": 5, "data_turno_diferente": 0}, "hf_1min_a_10min": {"batidas": 6, "data_turno_diferente": 0}, "igual_hf": {"batidas": 0, "data_turno_diferente": 0}, "sem_hf": {"batidas": 118, "data_turno_diferente": 0}},
        "hf_do_dia_civil": {"hf_0s_a_59s": {"batidas": 14, "data_turno_diferente": 0}, "hf_1min_a_10min": {"batidas": 9, "data_turno_diferente": 0}, "igual_hf": {"batidas": 4, "data_turno_diferente": 0}, "sem_hf": {"batidas": 40, "data_turno_diferente": 0}}
      },
      "2026-07": {
        "apuraveis": {"batidas": 7315, "data_turno_diferente": 0},
        "hf_da_vespera_noturna": {"hf_0s_a_59s": {"batidas": 182, "data_turno_diferente": 0}, "hf_1min_a_10min": {"batidas": 133, "data_turno_diferente": 0}, "igual_hf": {"batidas": 10, "data_turno_diferente": 0}, "sem_hf": {"batidas": 5369, "data_turno_diferente": 0}},
        "hf_do_dia_civil": {"hf_0s_a_59s": {"batidas": 594, "data_turno_diferente": 0}, "hf_1min_a_10min": {"batidas": 489, "data_turno_diferente": 0}, "igual_hf": {"batidas": 47, "data_turno_diferente": 0}, "sem_hf": {"batidas": 108, "data_turno_diferente": 0}}
      },
      "2026-08": {
        "apuraveis": {"batidas": 20772, "data_turno_diferente": 1},
        "hf_da_vespera_noturna": {"hf_0s_a_59s": {"batidas": 582, "data_turno_diferente": 1}, "hf_1min_a_10min": {"batidas": 430, "data_turno_diferente": 0}, "igual_hf": {"batidas": 52, "data_turno_diferente": 1}, "sem_hf": {"batidas": 14890, "data_turno_diferente": 0}},
        "hf_do_dia_civil": {"hf_0s_a_59s": {"batidas": 1695, "data_turno_diferente": 1}, "hf_1min_a_10min": {"batidas": 1482, "data_turno_diferente": 0}, "igual_hf": {"batidas": 146, "data_turno_diferente": 1}, "sem_hf": {"batidas": 133, "data_turno_diferente": 0}}
      },
      "2026-09": {
        "apuraveis": {"batidas": 20914, "data_turno_diferente": 0},
        "hf_da_vespera_noturna": {"hf_0s_a_59s": {"batidas": 505, "data_turno_diferente": 0}, "hf_1min_a_10min": {"batidas": 432, "data_turno_diferente": 0}, "igual_hf": {"batidas": 48, "data_turno_diferente": 0}, "sem_hf": {"batidas": 15170, "data_turno_diferente": 0}},
        "hf_do_dia_civil": {"hf_0s_a_59s": {"batidas": 1610, "data_turno_diferente": 0}, "hf_1min_a_10min": {"batidas": 1488, "data_turno_diferente": 0}, "igual_hf": {"batidas": 188, "data_turno_diferente": 0}, "sem_hf": {"batidas": 159, "data_turno_diferente": 0}}
      },
      "2026-10": {
        "apuraveis": {"batidas": 21887, "data_turno_diferente": 0},
        "hf_da_vespera_noturna": {"hf_0s_a_59s": {"batidas": 571, "data_turno_diferente": 0}, "hf_1min_a_10min": {"batidas": 446, "data_turno_diferente": 0}, "igual_hf": {"batidas": 61, "data_turno_diferente": 0}, "sem_hf": {"batidas": 15823, "data_turno_diferente": 0}},
        "hf_do_dia_civil": {"hf_0s_a_59s": {"batidas": 1662, "data_turno_diferente": 0}, "hf_1min_a_10min": {"batidas": 1429, "data_turno_diferente": 0}, "igual_hf": {"batidas": 189, "data_turno_diferente": 0}, "sem_hf": {"batidas": 28, "data_turno_diferente": 0}}
      },
      "2026-11": {
        "apuraveis": {"batidas": 21082, "data_turno_diferente": 0},
        "hf_da_vespera_noturna": {"hf_0s_a_59s": {"batidas": 549, "data_turno_diferente": 0}, "hf_1min_a_10min": {"batidas": 501, "data_turno_diferente": 0}, "igual_hf": {"batidas": 33, "data_turno_diferente": 0}, "sem_hf": {"batidas": 15017, "data_turno_diferente": 0}},
        "hf_do_dia_civil": {"hf_0s_a_59s": {"batidas": 1573, "data_turno_diferente": 0}, "hf_1min_a_10min": {"batidas": 1527, "data_turno_diferente": 0}, "igual_hf": {"batidas": 128, "data_turno_diferente": 0}, "sem_hf": {"batidas": 73, "data_turno_diferente": 0}}
      },
      "2026-12": {
        "apuraveis": {"batidas": 3742, "data_turno_diferente": 0},
        "hf_da_vespera_noturna": {"hf_0s_a_59s": {"batidas": 87, "data_turno_diferente": 0}, "hf_1min_a_10min": {"batidas": 88, "data_turno_diferente": 0}, "igual_hf": {"batidas": 0, "data_turno_diferente": 0}, "sem_hf": {"batidas": 2660, "data_turno_diferente": 0}},
        "hf_do_dia_civil": {"hf_0s_a_59s": {"batidas": 249, "data_turno_diferente": 0}, "hf_1min_a_10min": {"batidas": 276, "data_turno_diferente": 0}, "igual_hf": {"batidas": 0, "data_turno_diferente": 0}, "sem_hf": {"batidas": 1, "data_turno_diferente": 0}}
      }
    },
    "3": {
      "2026-05": {
        "apuraveis": {"batidas": 97, "data_turno_diferente": 0},
        "hf_da_vespera_noturna": {"hf_0s_a_59s": {"batidas": 4, "data_turno_diferente": 0}, "hf_1min_a_10min": {"batidas": 0, "data_turno_diferente": 0}, "igual_hf": {"batidas": 4, "data_turno_diferente": 0}, "sem_hf": {"batidas": 46, "data_turno_diferente": 0}},
        "hf_do_dia_civil": {"hf_0s_a_59s": {"batidas": 4, "data_turno_diferente": 0}, "hf_1min_a_10min": {"batidas": 0, "data_turno_diferente": 0}, "igual_hf": {"batidas": 4, "data_turno_diferente": 0}, "sem_hf": {"batidas": 32, "data_turno_diferente": 0}}
      },
      "2026-06": {
        "apuraveis": {"batidas": 1900, "data_turno_diferente": 0},
        "hf_da_vespera_noturna": {"hf_0s_a_59s": {"batidas": 19, "data_turno_diferente": 0}, "hf_1min_a_10min": {"batidas": 52, "data_turno_diferente": 0}, "igual_hf": {"batidas": 8, "data_turno_diferente": 0}, "sem_hf": {"batidas": 1250, "data_turno_diferente": 0}},
        "hf_do_dia_civil": {"hf_0s_a_59s": {"batidas": 94, "data_turno_diferente": 0}, "hf_1min_a_10min": {"batidas": 163, "data_turno_diferente": 0}, "igual_hf": {"batidas": 34, "data_turno_diferente": 0}, "sem_hf": {"batidas": 96, "data_turno_diferente": 0}}
      },
      "2026-07": {
        "apuraveis": {"batidas": 5537, "data_turno_diferente": 0},
        "hf_da_vespera_noturna": {"hf_0s_a_59s": {"batidas": 93, "data_turno_diferente": 0}, "hf_1min_a_10min": {"batidas": 118, "data_turno_diferente": 0}, "igual_hf": {"batidas": 10, "data_turno_diferente": 0}, "sem_hf": {"batidas": 3772, "data_turno_diferente": 0}},
        "hf_do_dia_civil": {"hf_0s_a_59s": {"batidas": 313, "data_turno_diferente": 0}, "hf_1min_a_10min": {"batidas": 458, "data_turno_diferente": 0}, "igual_hf": {"batidas": 46, "data_turno_diferente": 0}, "sem_hf": {"batidas": 147, "data_turno_diferente": 0}}
      },
      "2026-08": {
        "apuraveis": {"batidas": 4959, "data_turno_diferente": 0},
        "hf_da_vespera_noturna": {"hf_0s_a_59s": {"batidas": 81, "data_turno_diferente": 0}, "hf_1min_a_10min": {"batidas": 130, "data_turno_diferente": 0}, "igual_hf": {"batidas": 14, "data_turno_diferente": 0}, "sem_hf": {"batidas": 3442, "data_turno_diferente": 0}},
        "hf_do_dia_civil": {"hf_0s_a_59s":

[truncado em 20000 de 35352 caracteres]

## 06/12 05:32 · sessao f7037a2789bc · E4B-SCA-25-COBRANCA-INDEVIDA · leitura · origem=Code

RESUMO: bloqueia 19 | proximo: validar a base com fixtures compatíveis e confirmar a coleta dos dois REDs ausentes | onde: app/ponto/tests/test_os6_turno_aberto_saida.py:337

Das 27 ocorrências, **8 atingem a asserção da regra e 19 são artefatos da execução mista**. Entre os artefatos, 17 ocorrências são de métodos antigos e 2 de métodos novos. A origem de cada método foi apurada com `git log -S 'def test_…('` na ancestralidade de `5637f6735`. As linhas abaixo seguem a ordem do anexo e citam o ponto da falha.

### 27 ocorrências

`test_red_2_intervalo_frota_sem_recalculo` | ANTIGO `1992f7a41` | ARTEFATO — c28 trocou a expectativa anterior por uma comparação que levanta `TypeError` com `julgada_em=None`. `app/chamados/tests/test_e2_celula_regenerada_reavalia.py:293`, `c27:app/chamados/tests/test_e2_celula_regenerada_reavalia.py:290`  
`test_RED_c32_rejulgamento_e_pos_vinculo_leem_a_via_humana` (`leitor='porta'`) | NOVO `d03c5af1d` | ARTEFATO — a chamada omite `motivo_recalculo`, obrigatório na assinatura c27. `app/ponto/tests/test_e4b_c5_sem_banco.py:1487`, `c27:app/ponto/portas/celula.py:406`  
`test_MUTANTE_localdate_no_rabo_morre` | ANTIGO `58de06922` | ARTEFATO — a âncora de texto atualizada em c33 procura `hoje` onde c27 usa `_hoje_j`. O mutante aborta antes do cenário. `app/colaboradores/tests/test_feriado_matriz_p1.py:59`, `app/colaboradores/tests/test_feriado_matriz_p1.py:86`, `c27:app/ponto/portas/celula.py:478`  
`test_MUTANTE_maior_vira_maior_igual_morre` | ANTIGO `58de06922` | ARTEFATO — a mesma incompatibilidade de âncora impede aplicar a troca de `>` por `>=`. `app/colaboradores/tests/test_feriado_matriz_p1.py:71`, `app/colaboradores/tests/test_feriado_matriz_p1.py:86`, `c27:app/ponto/portas/celula.py:478`  
`test_RED_36424_o_evento_executa_csf_uma_vez_com_premissa_viva` | ANTIGO `1992f7a41` | ARTEFATO — `falhas=1` no consumidor montado por AST com o auxiliar ausente. `app/ponto/tests/test_e4b_c5_sem_banco.py:254`  
`test_RED_conversa_impede_retratacao_generica_do_turno` (`premissa_morta=False`) | ANTIGO `1992f7a41` | ARTEFATO — `falhas=1` no mesmo consumidor isolado. `app/ponto/tests/test_e4b_c5_sem_banco.py:320`  
`test_RED_conversa_impede_retratacao_generica_do_turno` (`premissa_morta=True`) | ANTIGO `1992f7a41` | ARTEFATO — `falhas=1` no mesmo consumidor isolado. `app/ponto/tests/test_e4b_c5_sem_banco.py:320`  
`test_RED_conversa_redirecionada_impede_fecho_por_lastro` | ANTIGO `1992f7a41` | ARTEFATO — `falhas=1` no mesmo consumidor isolado. `app/ponto/tests/test_e4b_c5_sem_banco.py:278`  
`test_RED_evento_da_frota_le_a_folga_sem_despachar_ao_cartorio` | NOVO `71185a8c4` | ARTEFATO — o contador cai antes de `cartorio.assert_not_called()`, que verifica a regra. `app/ponto/tests/test_e4b_c5_sem_banco.py:429`, `app/ponto/tests/test_e4b_c5_sem_banco.py:430`  
`test_RED_evento_executa_csf_antes_da_absolvicao_generica` | ANTIGO `5710be966` | ARTEFATO — `falhas=1` no consumidor isolado. `app/ponto/tests/test_e4b_c5_sem_banco.py:347`  
`test_RED_folga_de_hoje_reentrega_amanha_e_fecha` | ANTIGO `1992f7a41` | ARTEFATO — `falhas=1` no consumidor isolado. `app/ponto/tests/test_e4b_c5_sem_banco.py:402`  
`test_RED_c32_frota_lavra_folga_com_carimbos_iguais` | NOVO `d03c5af1d` | RED-CERTO — os carimbos estão iguais e a folga está gravada, mas falta a lavra do chamado. `app/chamados/tests/test_e2_celula_regenerada_reavalia.py:334`, `app/chamados/tests/test_e2_celula_regenerada_reavalia.py:336`  
`test_RED_c32_rejulgamento_e_pos_vinculo_leem_a_via_humana` (`leitor='pos_vinculo'`) | NOVO `d03c5af1d` | RED-CERTO — c27 pula as duas células pelo veredito, embora só uma tenha via humana. `app/ponto/tests/test_e4b_c5_sem_banco.py:1467`, `app/ponto/tests/test_e4b_c5_sem_banco.py:1493`, `c27:app/colaboradores/services/pos_vinculo.py:68`  
`test_RED_42148_saida_religa_no_corte_carimba_e_fecha_antes_da_baixa` | ANTIGO `941570863` | ARTEFATO — `NameError` registrado no evento. `app/ponto/tests/test_os6_turno_aberto_saida.py:100`, `app/ponto/tests/test_os6_turno_aberto_saida.py:620`  
`test_RED_e2_falha_de_c7_desfaz_carimbo_e_segunda_passada_fecha` | ANTIGO `941570863` | ARTEFATO — o evento registra `NameError` antes da falha de C7 injetada pelo teste. `app/ponto/tests/test_os6_turno_aberto_saida.py:106`, `app/ponto/tests/test_os6_turno_aberto_saida.py:610`  
`test_RED_e2_falha_de_carimbo_interrompe_as_etapas_que_dependem_dele` | ANTIGO `941570863` | ARTEFATO — o evento registra `NameError` antes da falha de carimbo esperada. `app/ponto/tests/test_os6_turno_aberto_saida.py:112`, `app/ponto/tests/test_os6_turno_aberto_saida.py:610`  
`test_RED_e2_falha_python_do_c6_impede_baixa_e_permite_repetir` | ANTIGO `941570863` | ARTEFATO — o evento registra `NameError` antes da falha de C6 injetada pelo teste. `app/ponto/tests/test_os6_turno_aberto_saida.py:109`, `app/ponto/tests/test_os6_turno_aberto_saida.py:610`  
`test_RED_e2_retem_setembro_entregue_e_processa_novembro` | ANTIGO `941570863` | ARTEFATO — `NameError` registrado no evento. `app/ponto/tests/test_os6_turno_aberto_saida.py:115`, `app/ponto/tests/test_os6_turno_aberto_saida.py:620`  
`test_RED_falha_da_fabrica_mantem_evento_pendente_e_preserva_carimbo_e_fecho` | ANTIGO `f733f25c4` | ARTEFATO — o evento registra `NameError` antes da falha de fábrica esperada. `app/ponto/tests/test_os6_turno_aberto_saida.py:596`, `c27:app/chamados/reconciliador.py:1593`  
`test_RED_k6_falha_no_insert_da_retencao_de_setembro_impede_baixa` | ANTIGO `96dc3ea35` | ARTEFATO — a chamada ao auxiliar ausente precede o INSERT. A lista vazia é verificada antes da leitura do erro do evento. `c27:app/chamados/reconciliador.py:1640`, `c27:app/chamados/reconciliador.py:1644`, `app/ponto/tests/test_os6_turno_aberto_saida.py:606`  
`test_RED_outbox_reserva_evento_posterior_ao_inicio_da_rodada` | ANTIGO `acd0e673c` | ARTEFATO — `NameError` no evento da rodada. `app/ponto/tests/test_os6_turno_aberto_saida.py:103`, `app/ponto/tests/test_os6_turno_aberto_saida.py:620`  
`test_RED_c32_carimbo_nao_decide_despacho_da_folga` (`julgada_em_anterior=14:00:00`) | NOVO `d03c5af1d` | RED-CERTO — com carimbos iguais, o evento sai sem a lavra. `app/ponto/tests/test_e4b_c5_sem_banco.py:1292`  
`test_RED_c32_carimbo_nao_decide_despacho_da_folga` (`julgada_em_anterior=14:00:01`) | NOVO `d03c5af1d` | RED-CERTO — com julgamento anterior à operação mas carimbo maior que o da reescrita, o evento também sai sem a lavra. `app/ponto/tests/test_e4b_c5_sem_banco.py:1284`, `app/ponto/tests/test_e4b_c5_sem_banco.py:1292`  
`test_RED_c32_folga_com_decisao_humana_chega_ao_juiz` | NOVO `d03c5af1d` | RED-CERTO — o juiz recebe zero chamadas para a folga com decisão humana. `app/ponto/tests/test_e4b_c5_sem_banco.py:1299`  
`test_RED_cadastro_da_frota_lavra_a_folga_antes_do_consumo` (`fim_vinculo=None`) | NOVO `71185a8c4` | RED-CERTO — a folga reescrita mantém o julgamento anterior à reescrita. `app/ponto/tests/test_e4b_c5_sem_banco.py:1213`  
`test_RED_cadastro_da_frota_lavra_a_folga_antes_do_consumo` (`fim_vinculo=2026-12-02`) | NOVO `71185a8c4` | RED-CERTO — a célula vira folga, mas c27 grava só `trabalha` e `dna` nesse ramo e deixa `regenerada_em=None`. A asserção do carimbo falha antes da checagem da lavra. `app/ponto/tests/test_e4b_c5_sem_banco.py:1210`, `c27:app/ponto/portas/celula.py:272`, `c27:app/ponto/portas/celula.py:279`  
`test_RED_com_recalculo_reescrita_lavra_antes_do_evento` | NOVO `9704418a6` | RED-CERTO — o evento é emitido com a hora do julgamento anterior à reescrita. `app/ponto/tests/test_e4b_c5_sem_banco.py:1280`, `c27:app/ponto/portas/celula.py:328`

### Por que o `NameError` aparece

**A omissão veio de c28 `71185a8c4`.** O teste extrai funções individuais do fonte por AST e as executa no dicionário `rec`. Em c27, o OS6 incluía `_julgar_folgas_reescritas_do_lote` nessa lista. C28 retirou a inclusão junto com a chamada e a definição no reconciliador. Na combinação do anexo, a função continua definida no arquivo c27, mas o carregador dos testes c33 executa apenas os nós da lista e deixa esse nome fora de `rec`. A chamada c27 então levanta `NameError`. `app/chamados/tests/e4_apoio.py:8`, `app/chamados/tests/e4_apoio.py:14`, `c27:app/ponto/tests/test_os6_turno_aberto_saida.py:340`, `app/ponto/tests/test_os6_turno_aberto_saida.py:337`, `c27:app/chamados/reconciliador.py:1640`, `c27:app/chamados/reconciliador.py:1666`.

O consumidor captura a exceção, grava `evento.erro` e soma `falhas`. O carregador de `EntregaCsfTest` perdeu a mesma inclusão em c28. Isso explica estaticamente os sete `falhas=1` dessa classe e o INSERT ausente no caso K6. A mensagem interna desses oito casos é [nao verificado], pois o anexo mostra apenas o contador ou a lista vazia. Com os testes próprios de c27, o nome é carregado e esse `NameError` específico fica explicado pela mistura de versões. O resultado de uma execução de c27 com seus próprios testes é [nao verificado]. `c27:app/chamados/reconciliador.py:1605`, `c27:app/chamados/reconciliador.py:1612`, `c27:app/chamados/reconciliador.py:1620`, `c27:app/ponto/tests/test_e4b_c5_sem_banco.py:224`, `app/ponto/tests/test_e4b_c5_sem_banco.py:224`, `app/ponto/tests/test_os6_turno_aberto_saida.py:606`.

### Novos ausentes dos `ERROR` e `FAIL`

- `test_RED_frota_sem_cobranca_viva_nao_despacha_folga_ao_cartorio` | NOVO `9704418a6` (c29). Os dois subcasos retornam após `salvar_tipo`. A frota de c27 já chama a regeneração com `recalculo=False`, e o julgamento nessa base depende de `recalculo`. A expectativa de zero despachos já é satisfeita em c27. `app/ponto/tests/test_e4b_c5_sem_banco.py:1206`, `app/ponto/tests/test_e4b_c5_sem_banco.py:1266`, `c27:app/escala/services/cadastro_tipo.py:353`, `c27:app/ponto/portas/celula.py:469`.
- `test_RED_frota_sem_cobranca_viva_nao_trava_colaborador` | NOVO `4f06df941` (c30). A regeneração de c27 já entra no bloco de escrita sem essa trava. A trava que o teste verifica existia em c29 para o caminho com `recalculo=False`. `app/ponto/tests/test_e4b_c5_sem_banco.py:1273`, `c27:app/ponto/portas/celula.py:225`, `c29:app/ponto/portas/celula.py:235`.

Os nove módulos de teste alterados somam 180 métodos, o total informado no anexo. Os dois métodos ausentes pertencem à mesma classe que aparece entre as falhas, e a leitura do caminho executado sustenta que ambos **não mordem em c27**. A lista literal dos nove labels e o resultado individual dos testes que passaram são [nao verificado]. `app/ponto/tests/test_e4b_c5_sem_banco.py:941`, `app/ponto/tests/test_e4b_c5_sem_banco.py:1266`, `app/ponto/tests/test_e4b_c5_sem_banco.py:1273`.

## 06/12 05:31 · sessao 82a168bb074b · - · - · origem=Ronald (tmux)

O `NameError` é um artefato do ensaio misto. No c27, o teste OS6 carregava `_julgar_folgas_reescritas_do_lote` no dicionário `rec`. O c28 `71185a8c4` tirou essa entrada da lista de extração, e o c33 herdou a remoção. `funcao()` compila uma função por vez com `rec` como namespace, de modo que uma definição presente no arquivo pode faltar no namespace. O c27 chama o nome em `:1640` e o define em `:1666`. A fixture do próprio c27 inclui o nome e usa uma célula de trabalho sem carimbo de reescrita, que o helper descarta. O resultado integral de c27 com seus próprios testes segue [nao verificado]. `c27:app/ponto/tests/test_os6_turno_aberto_saida.py:160`, `c27:app/ponto/tests/test_os6_turno_aberto_saida.py:340`, `app/ponto/tests/test_os6_turno_aberto_saida.py:337`, `app/chamados/tests/e4_apoio.py:8`, `c27:app/chamados/reconciliador.py:1640`, `c27:app/chamados/reconciliador.py:1666`, `c27:app/chamados/reconciliador.py:1676`.

| Teste OS6 | Origem e classificação | [nao verificado]
|---|---|
| `test_RED_42148_saida_religa_no_corte_carimba_e_fecha_antes_da_baixa` | ANTIGO `941570863` · ARTEFATO · `NameError` em `app/ponto/tests/test_os6_turno_aberto_saida.py:620` |
| `test_RED_e2_falha_de_c7_desfaz_carimbo_e_segunda_passada_fecha` | ANTIGO `941570863` · ARTEFATO · `NameError` em `app/ponto/tests/test_os6_turno_aberto_saida.py:610` |
| `test_RED_e2_falha_de_carimbo_interrompe_as_etapas_que_dependem_dele` | ANTIGO `941570863` · ARTEFATO · `NameError` em `app/ponto/tests/test_os6_turno_aberto_saida.py:610` |
| `test_RED_e2_falha_python_do_c6_impede_baixa_e_permite_repetir` | ANTIGO `941570863` · ARTEFATO · `NameError` em `app/ponto/tests/test_os6_turno_aberto_saida.py:610` |
| `test_RED_e2_retem_setembro_entregue_e_processa_novembro` | ANTIGO `941570863` · ARTEFATO · `NameError` em `app/ponto/tests/test_os6_turno_aberto_saida.py:620` |
| `test_RED_falha_da_fabrica_mantem_evento_pendente_e_preserva_carimbo_e_fecho` | ANTIGO `f733f25c4` · ARTEFATO · `NameError` em `app/ponto/tests/test_os6_turno_aberto_saida.py:596` |
| `test_RED_k6_falha_no_insert_da_retencao_de_setembro_impede_baixa` | ANTIGO `96dc3ea35` · ARTEFATO · `[] != [23]` em `app/ponto/tests/test_os6_turno_aberto_saida.py:606`. A chamada do helper ausente antecede `registrar_retencao` em `c27:app/chamados/reconciliador.py:1640` e `c27:app/chamados/reconciliador.py:1644`. Erro interno desta ocorrência [nao verificado]. |
| `test_RED_outbox_reserva_evento_posterior_ao_inicio_da_rodada` | ANTIGO `acd0e673c` · ARTEFATO · `NameError` em `app/ponto/tests/test_os6_turno_aberto_saida.py:620` |

A fixture de `EntregaCsfTest` perdeu a mesma entrada em `71185a8c4`. Isso explica estaticamente as sete ocorrências de `falhas=1` na classe. O log só imprime o contador para elas, então a exceção interna individual segue [nao verificado]. `c27:app/ponto/tests/test_e4b_c5_sem_banco.py:224`, `app/ponto/tests/test_e4b_c5_sem_banco.py:224`, `c27:app/chamados/reconciliador.py:1605`, `c27:app/chamados/reconciliador.py:1620`.

Dois métodos adicionados ficaram fora da lista de falhas: `test_RED_frota_sem_cobranca_viva_nao_despacha_folga_ao_cartorio` (`9704418a6`, c29) e `test_RED_frota_sem_cobranca_viva_nao_trava_colaborador` (`4f06df941`, c30). Ambos pertencem à classe com falhas registradas no anexo. A passagem individual é inferida pela ausência de falhas, já que o anexo não lista os sucessos nominalmente. `app/ponto/tests/test_e4b_c5_sem_banco.py:939`, `app/ponto/tests/test_e4b_c5_sem_banco.py:1266`, `app/ponto/tests/test_e4b_c5_sem_banco.py:1273`.

## 06/12 05:31 · sessao 06d01f0536f9 · - · - · origem=Ronald (tmux)

A faixa introduz 9 nomes de teste, incluindo uma substituição em c28. Os únicos ausentes das ocorrências ERROR/FAIL são: [nao verificado]

- `test_RED_frota_sem_cobranca_viva_nao_despacha_folga_ao_cartorio` — c29 `9704418a6`, confirmado por `git log -S`. Os dois subcasos verificam ausência de despacho e preservação do carimbo anterior. `app/ponto/tests/test_e4b_c5_sem_banco.py:1266`
- `test_RED_frota_sem_cobranca_viva_nao_trava_colaborador` — c30 `4f06df941`, confirmado por `git log -S`. Verifica ausência da trava. `app/ponto/tests/test_e4b_c5_sem_banco.py:1273`

Os nove módulos `test_*.py` tocados somam 180 métodos, exatamente a contagem do anexo. A classe inclui quatro métodos novos que constam do log e os dois acima, todos coletáveis e sem marca de skip. O comando literal dos nove labels está [nao verificado]. `app/ponto/tests/test_e4b_c5_sem_banco.py:941`

Ambos os testes entram no ramo `legada=False` e param depois de `salvar_tipo`. A frota c27 usa `recalculo=False` e, portanto, pula o julgamento. A porta de regeneração c27 também não chama a trava introduzida no intervalo. Isso explica por que as duas asserções já são satisfeitas na base comum. `app/ponto/tests/test_e4b_c5_sem_banco.py:1206`, `5710be966:app/escala/services/cadastro_tipo.py:355`, `5710be966:app/ponto/portas/celula.py:225`, `5710be966:app/ponto/portas/celula.py:469`

## 06/12 05:31 · sessao a4bd8bad978d · - · - · origem=Ronald (tmux)

As sete ocorrências de `EntregaCsfTest` são artefatos do carregamento por AST. O c28 `71185a8c4` retirou `_julgar_folgas_reescritas_do_lote` da lista de funções que o teste carrega. A rotina c27 ainda chama o nome no namespace isolado e converte a exceção em `falhas=1`. O anexo imprime apenas o contador para esses sete casos, mas o encadeamento explica a falha antes das asserções de regra. `c33:app/ponto/tests/test_e4b_c5_sem_banco.py:217–229`, `app/chamados/tests/e4_apoio.py:8–20`, `c27:app/chamados/reconciliador.py:1593`, `:1605–1620`, `:1640`.

- `test_RED_36424_o_evento_executa_csf_uma_vez_com_premissa_viva` | ANTIGO `1992f7a41` | ARTEFATO, global omitida no carregamento AST. `app/ponto/tests/test_e4b_c5_sem_banco.py:254`.
- `test_RED_conversa_impede_retratacao_generica_do_turno` (`premissa_morta=False`) | ANTIGO `1992f7a41` | ARTEFATO, global omitida no carregamento AST. `app/ponto/tests/test_e4b_c5_sem_banco.py:320`.
- `test_RED_conversa_impede_retratacao_generica_do_turno` (`premissa_morta=True`) | ANTIGO `1992f7a41` | ARTEFATO, global omitida no carregamento AST. `app/ponto/tests/test_e4b_c5_sem_banco.py:320`.
- `test_RED_conversa_redirecionada_impede_fecho_por_lastro` | ANTIGO `1992f7a41` | ARTEFATO, global omitida no carregamento AST. `app/ponto/tests/test_e4b_c5_sem_banco.py:278`.
- `test_RED_evento_da_frota_le_a_folga_sem_despachar_ao_cartorio` | NOVO `71185a8c4` | ARTEFATO, global omitida no carregamento AST. A execução para no contador em `app/ponto/tests/test_e4b_c5_sem_banco.py:429`, antes de `cartorio.assert_not_called()` em `:430`.
- `test_RED_evento_executa_csf_antes_da_absolvicao_generica` | ANTIGO `5710be966` | ARTEFATO, global omitida no carregamento AST. `app/ponto/tests/test_e4b_c5_sem_banco.py:347`.
- `test_RED_folga_de_hoje_reentrega_amanha_e_fecha` | ANTIGO `1992f7a41` | ARTEFATO, global omitida no carregamento AST. `app/ponto/tests/test_e4b_c5_sem_banco.py:402`.
- `test_MUTANTE_localdate_no_rabo_morre` | ANTIGO `58de06922` | ARTEFATO, o padrão atualizado em c33 aborta a aplicação do mutante. `c33:app/colaboradores/tests/test_feriado_matriz_p1.py:59`, `:86`, `:153`, `c27:app/ponto/portas/celula.py:473`, `:478`.
- `test_MUTANTE_maior_vira_maior_igual_morre` | ANTIGO `58de06922` | ARTEFATO, o padrão atualizado em c33 aborta a aplicação do mutante. `c33:app/colaboradores/tests/test_feriado_matriz_p1.py:71`, `:86`, `:162`, `c27:app/ponto/portas/celula.py:478`.

O carregador original de c27 inclui o auxiliar tanto em Entrega quanto em OS6. O c28 remove a inclusão dos dois testes junto com a definição e a chamada do código. O `NameError` específico está explicado pela combinação do carregador novo com a chamada antiga. O resultado de uma execução integral do próprio c27 é [nao verificado]. `c27:app/ponto/tests/test_e4b_c5_sem_banco.py:224`, `c27:app/ponto/tests/test_os6_turno_aberto_saida.py:340`, `c33:app/ponto/tests/test_os6_turno_aberto_saida.py:337–343`, `c27:app/chamados/reconciliador.py:1640`, `:1666`. [nao verificado]

No K6, a chamada ao auxiliar precede o trecho que coleta e registra a retenção, o que explica estaticamente a lista sem INSERT. O anexo traz `[] != [23]`; a exceção individual de K6 é [nao verificado]. `c27:app/chamados/reconciliador.py:1640–1644`, `c33:app/ponto/tests/test_os6_turno_aberto_saida.py:437–443`, `:603–610`.

## 06/12 05:22 · sessao bf9fbf7e0f8d · E4B-SCA-25-COBRANCA-INDEVIDA · sonda · origem=Code

RESUMO: verde | proximo: usar 0 de 191 na GUARDA 09/2026 | onde: app/docs/RELATO.md:403

1. **O universo é plausível e não vazio.** O JSON traz `"celulas_total": 159152`, `"celulas_com_veredito": 148886` e `"celulas_veredito_no_alvo": 839`. A distribuição `{"faltou": 108, "justificado": 57, "trabalhou": 674}` soma `839` e coincide com os valores de `VEREDITOS_ADMIN` e `_HUMANOS`. Dentro do alvo, o filtro `veredito_via IS NULL OR veredito_via <> 'admin'` deveria retornar **0**, pois `"alvo_por_via": {"admin": 839}` cobre o alvo inteiro. (`app/escala/models.py:1772`, `app/colaboradores/services/pos_vinculo.py:15`, `app/docs/RELATO.md:403`)
2. **O zero da `sonda_via_c33` se confirma no JSON fornecido.** São **0 de 839** no total e **0 de 191** em `2026-09`, onde o JSON traz `"c32_rejulgaria": 0`. A execução em PROD e o código da sonda que gerou este JSON ficam [nao verificado]. (`app/docs/RELATO.md:403`)
3. **Impacto do achado 2 na GUARDA 09/2026: 0 células do alvo com via diferente de `admin` e 0 com via nula.** O JSON traz `"alvo_09_2026_por_via": {"admin": 191}`. Na cópia, a lavra do cartório preserva o veredito quando a via é `admin`. (`app/ponto/portas/celula.py:1114`, `app/ponto/portas/celula.py:1121`)

## 06/12 05:21 · sessao c7b8d3af385a · EXPIRACAO-DA-ABERTA-COPIA-ANTIGA · leitura · origem=Code

RESUMO: achado 1 | proximo: revisar a SONDA corrigida | onde: sonda_falhou.py:143

### Causas e caminhos de falha

1. **`TypeError` confirmado no anexo.** `contar_faixas` exige `mudou`. A chamada da faixa civil passa esse argumento e a chamada da véspera noturna o omite. A primeira batida que chegar à segunda chamada encerra a sonda, inclusive quando `hf_noturno` é `None`. A exceção que efetivamente produziu o `rc=1` em PROD é [nao verificado]. `sonda_falhou.py:91`, `sonda_falhou.py:137`, `sonda_falhou.py:143`.

2. **Envelope e guarda de transação.** Em PROD, o wrapper monta a árvore em `/app:ro`, usa `config.settings.saas` e chama `python manage.py tenant_command shell --schema=juliani --command "exec(...)"` com a role `leitor`. O envelope inicia um processo de shell Django e o `atomic()` explícito está na sonda. O settings da cópia usa o backend PostgreSQL de `django-tenants` com o autocommit padrão do Django. Se a conexão chegar com `in_atomic_block=True` ou autocommit desligado, o anexo levanta seu próprio `RuntimeError`. Se `get_autocommit()` falhar ao obter a conexão, a exceção também escapa. O estado da conexão na execução de PROD é [nao verificado]. `bin/sonda_leitura.sh:93`, `bin/sonda_leitura.sh:128`, `bin/sonda_leitura.sh:140`, `bin/sonda_leitura.sh:232`, `bin/sonda_leitura.sh:235`, `bin/sonda_leitura.sh:239`, `app/config/settings/saas.py:83`, `sonda_falhou.py:147`.

3. **`SET TRANSACTION` e `.iterator()`.** O anexo pede `REPEATABLE READ, READ ONLY` antes da primeira consulta ORM explícita do seu `atomic()`. Uma consulta que já tenha fixado o snapshot **na mesma transação** pode fazer o `SET` falhar. O `.iterator()` aparece depois do `SET` e é consumido dentro do `atomic()`, portanto sua posição no anexo não causa um `SET` tardio. Falhas do cursor ou do banco durante a leitura também escapam no original. O SQL emitido pelas dependências e o estado do cursor naquela execução são [nao verificado]. A correção usa o cursor do driver para o `SET` antes do primeiro cursor ORM da transação e materializa páginas por colaborador. `sonda_falhou.py:152`, `sonda_falhou.py:154`, `sonda_falhou.py:158`, `sonda_falhou.py:163`, `app/requirements.txt:16`, `app/requirements.txt:21`.

4. **Vínculo, aridade e chaves conferem.** `celulas_do_periodo` retorna `dict[(colaborador_id, data), CelulaDia]`. Cada valor tem `escala_geradora_id`, que pode ser nulo e é aceito em `mais=`. `vinculo_do_dia` recebe o mesmo mapa e devolve `EscalaColaborador` ou `None`. `EscalaColaborador.marcos_do_dia` aceita `celulas=` e devolve quatro itens. Seu fallback chama `TipoEscala.marcos_do_dia(data)`, que aceita só `data` e também devolve quatro itens. O anexo passa a keyword ao vínculo, como exige o contrato. `app/escala/alimentacao.py:54`, `app/escala/alimentacao.py:75`, `app/escala/alimentacao.py:157`, `app/escala/alimentacao.py:240`, `app/escala/alimentacao.py:281`, `app/escala/models.py:1703`, `app/escala/models.py:1109`, `app/escala/models.py:1144`, `app/escala/models.py:326`.

5. **Horários e dados inválidos podem derrubar a leitura.** Os campos do template são `TimeField`. Os overrides e o DNA são convertidos para `time` antes do retorno normal. Um override malformado pode falhar no `.get`, no índice ou na conversão. Um `dna` ou `marcos` com estrutura inesperada pode falhar no `.get`, e um marco fora de `HH:MM` pode falhar no `.split`, no desempacotamento ou em `time(...)`. Isso alcança tanto a leitura das faixas como a carga histórica. Se um `str` chegar diretamente aos consumidores, há caminhos para `TypeError` em `combine` e nas comparações, e para `AttributeError` em `hi.hour`. Timestamp ingênuo também pode falhar em `localtime`. A presença desses dados em PROD é [nao verificado]. `app/escala/models.py:50`, `app/escala/models.py:214`, `app/escala/models.py:224`, `app/escala/models.py:337`, `app/escala/models.py:1135`, `app/escala/utils.py:19`, `app/escala/utils.py:103`, `app/escala/servico_jornada.py:111`, `app/ponto/turnos.py:55`, `app/ponto/turnos.py:236`, `app/ponto/turnos.py:343`, `app/ponto/turnos.py:3076`, `sonda_falhou.py:45`, `sonda_falhou.py:48`, `sonda_falhou.py:95`.

6. **O histórico cobre as PKs apresentadas na mesma fotografia.** Nesta chamada sem recorte, evento ou `ate`, a carga usa o mesmo `batidas_apuraveis(None)`, filtrado pelos colaboradores do lote. Inicializa `dias` com a data civil de cada PK e sobrescreve as reclamadas por turno. A forma é `{cid: (turnos, dias)}`. Os acessos diretos do anexo poderiam levantar `KeyError` se faltasse `cid` ou `pk`. Com carga concluída, mesmos IDs e mesmo snapshot, a cobertura decorre desse código, inclusive para batida sem turno reclamante. `app/ponto/turnos.py:2932`, `app/ponto/turnos.py:2998`, `app/ponto/turnos.py:3019`, `app/ponto/turnos.py:3043`, `app/ponto/turnos.py:3079`, `app/ponto/turnos.py:3085`, `sonda_falhou.py:126`, `sonda_falhou.py:132`.

7. **O patch alcança o juiz nesta cópia.** A carga chama `_turnos_do_colab_puro`, que chama `parear_turnos`, que chama `_mk`. `_mk` resolve `_data_do_turno` no próprio módulo `ponto.turnos`, onde a sonda aplica o patch. O predicado da cópia usa `<`; a variante inclusiva troca essa comparação por `<=`. `app/ponto/turnos.py:3077`, `app/ponto/turnos.py:1963`, `app/ponto/turnos.py:1498`, `app/ponto/turnos.py:325`, `app/ponto/turnos.py:308`, `sonda_falhou.py:62`.

O wrapper registra o `rc` do `docker run` e encaminha a saída filtrada ao terminal. A linha da trilha, por si só, não distingue falha de inicialização de exceção no anexo. A árvore efetivamente montada e a causa da saída em PROD são [nao verificado]. `bin/sonda_leitura.sh:232`, `bin/sonda_leitura.sh:235`, `bin/sonda_leitura.sh:241`, `bin/sonda_leitura.sh:249`.

### SONDA

O JSON mantém as chaves e faixas do anexo. Uma batida observada continua em `batidas`. Quando falta o veredito, ela soma em `nao_julgado_data_turno` e fica fora de `data_turno_diferente`. Falha de leitura de marco soma no `nao_julgado_*` do eixo. Os contadores de conexão, abertura e enumeração contam falhas da etapa, pois o número de batidas pendentes pode ser desconhecido. Os históricos que falham em lote são tentados em lotes menores na mesma fotografia. Validação sintática feita em memória. Execução e contagens em PROD [nao verificado]. `sonda_falhou.py:67`, `sonda_falhou.py:76`, `sonda_falhou.py:176`, `app/ponto/turnos.py:3010`.

```python
import json
from collections import Counter, defaultdict
from datetime import datetime, time, timedelta, timezone as datetime_timezone
from functools import lru_cache, partial
from unittest.mock import patch

from django.db import connection, transaction
from django.utils import timezone

from colaboradores.models import Empresa
from escala.alimentacao import (
    celulas_do_periodo,
    escalas_do_periodo_por_colab,
    vinculo_do_dia,
)
from escala.servico_jornada import turno_cruza_meia_noite
from ponto import turnos


SCHEMA = "juliani"
FUSO = datetime_timezone(timedelta(hours=-3))
UM_DIA = timedelta(days=1)
COMPETENCIA_EXPORTADA = "2026-09"
TAMANHO_LOTE = 16
CIVIL = "hf_do_dia_civil"
VESPERA = "hf_da_vespera_noturna"
FAIXAS = ("sem_hf", "igual_hf", "hf_0s_a_59s", "hf_1min_a_10min")


def hora(valor):
    if valor is None:
        return None
    if isinstance(valor, str):
        valor = time.fromisoformat(valor)
    if not isinstance(valor, time) or valor.tzinfo is not None:
        raise ValueError("Marco sem hora local valida")
    return valor


def data_do_turno(entrada, vespera, saida=None, cont_max_s=14 * 3600, *, inclui_hf):
    referencia = entrada if entrada is not None else saida
    dia = turnos.data_local(referencia.timestamp)
    if not vespera:
        return dia
    hi, hf = map(hora, vespera)
    if not turno_cruza_meia_noite(hi, hf):
        return dia
    if entrada is None:
        cabe = turnos._cabe_na_jornada_da_vespera(dia, hi, hf, saida, cont_max_s)
        return dia - UM_DIA if cabe else dia
    t = timezone.localtime(entrada.timestamp).time()
    minuto = t.hour * 60 + t.minute
    minuto_hi = hi.hour * 60 + hi.minute
    dentro = t <= hf if inclui_hf else t < hf
    longe = (minuto_hi - minuto) % 1440 > turnos.VESPERA_LONGE_DO_INICIO_MIN
    if dentro and longe:
        if saida is not None and not turnos._cabe_na_jornada_da_vespera(
            dia, hi, hf, saida, cont_max_s
        ):
            return dia
        return dia - UM_DIA
    return dia


def julgar(ids, inclui_hf):
    predicado = partial(data_do_turno, inclui_hf=inclui_hf)
    with patch.object(turnos, "_data_do_turno", predicado):
        return turnos._carregar_dias_das_batidas(ids)


def mapa_de_dias(resultado, cid):
    item = resultado.get(cid) if isinstance(resultado, dict) else None
    if isinstance(item, tuple) and len(item) == 2 and isinstance(item[1], dict):
        return item[1]
    return None


def historicos(ids):
    etapa = "historico_exclusivo"
    try:
        with transaction.atomic():
            base = julgar(ids, False)
            etapa = "historico_inclusivo"
            inclusivo = julgar(ids, True)
            etapa = "savepoint_historico"
    except Exception:
        if len(ids) == 1:
            yield ids[0], None, None, etapa
        else:
            meio = len(ids) // 2
            yield from historicos(ids[:meio])
            yield from historicos(ids[meio:])
        return
    for cid in ids:
        yield cid, mapa_de_dias(base, cid), mapa_de_dias(inclusivo, cid), None


def preparar_bordas(ids, inicio, fim):
    try:
        with transaction.atomic():
            inicio -= UM_DIA
            celulas = celulas_do_periodo(ids, inicio, fim)
            escalas = escalas_do_periodo_por_colab(
                ids, inicio, fim,
                mais=[c.escala_geradora_id for c in celulas.values()],
            )
    except Exception:
        return None

    @lru_cache(maxsize=None)
    def bordas(cid, dia):
        try:
            vinculo = vinculo_do_dia(cid, dia, escalas.get(cid, ()), celulas=celulas)
            if vinculo is None:
                return None, None
            hi, hf, _, _ = vinculo.marcos_do_dia(dia, celulas=celulas)
            return hi, hf
        except Exception:
            return None

    return bordas


def contagem():
    return {"batidas": 0, "data_turno_diferente": 0}


def contagem_competencia():
    return {
        "apuraveis": contagem(),
        CIVIL: {faixa: contagem() for faixa in FAIXAS},
        VESPERA: {faixa: contagem() for faixa in FAIXAS},
    }


def incrementar(contador, chave):
    contador[chave] = contador.get(chave, 0) + 1


def registrar(contador, mudou):
    incrementar(contador, "batidas")
    if mudou is None:
        incrementar(contador, "nao_julgado_data_turno")
    else:
        contador["data_turno_diferente"] += mudou


def faixas_da_batida(local, hf):
    if hf is None:
        return ("sem_hf",)
    marco = datetime.combine(local.date(), hf, tzinfo=FUSO)
    segundos = (local - marco).total_seconds()
    if segundos == 0:
        return ("igual_hf", "hf_0s_a_59s")
    if 0 < segundos < 60:
        return ("hf_0s_a_59s",)
    if 60 <= segundos <= 600:
        return ("hf_1min_a_10min",)
    return ()


def contar_hf(linha, eixo, bordas, cid, local, mudou, falhas):
    motivo = "carga_bordas_" + eixo
    try:
        if bordas is not None:
            motivo = eixo
            dia = local.date() - UM_DIA if eixo == VESPERA else local.date()
            par = bordas(cid, dia)
            if par is not None:
                hi, hf = par
                hf = hora(hf)
                if eixo == VESPERA and not turno_cruza_meia_noite(hora(hi), hf):
                    hf = None
                for faixa in faixas_da_batida(local, hf):
                    registrar(linha[eixo][faixa], mudou)
                return
    except Exception:
        pass
    falhas[motivo] += 1
    incrementar(linha, "nao_julgado_" + eixo)


def contar_lote(marcas, por_empresa, falhas):
    por_colab = defaultdict(list)
    datas = set()
    for cid, empresa, pk, timestamp in marcas:
        try:
            if not isinstance(timestamp, datetime):
                falhas["timestamp"] += 1
                continue
            local = timezone.localtime(timestamp)
        except (TypeError, ValueError, OverflowError):
            falhas["timestamp"] += 1
            continue
        por_colab[cid].append((empresa, pk, local))
        datas.add(local.date())
    if not por_colab:
        return

    ids = list(por_colab)
    bordas = preparar_bordas(ids, min(datas), max(datas))
    for cid, base, inclusivo, erro in historicos(ids):
        for empresa, pk, local in por_colab[cid]:
            linha = por_empresa[empresa][local.strftime("%Y-%m")]
            mudou = None
            if erro is not None:
                falhas[erro] += 1
            elif base is None or inclusivo is None:
                falhas["historico_sem_mapa"] += 1
            elif base.get(pk) is None or inclusivo.get(pk) is None:
                falhas["historico_sem_pk"] += 1
            else:
                mudou = base[pk] != inclusivo[pk]
            registrar(linha["apuraveis"], mudou)
            contar_hf(linha, CIVIL, bordas, cid, local, mudou, falhas)
            contar_hf(linha, VESPERA, bordas, cid, local, mudou, falhas)


def sondar():
    por_empresa = defaultdict(lambda: defaultdict(contagem_competencia))
    falhas = Counter()
    empresas = []
    corrente = datetime.now(FUSO).strftime("%Y-%m")
    etapa = "conexao"
    try:
        if connection.in_atomic_block or not connection.get_autocommit():
            falhas["transacao_externa"] += 1
        elif getattr(connection, "schema_name", None) != SCHEMA:
            falhas["schema"] += 1
        else:
            etapa = "snapshot"
            with timezone.override(FUSO), transaction.atomic():
                # O SET precede o primeiro cursor ORM da transacao.
                with connection.connection.cursor() as cursor:
                    cursor.execute(
                        "SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY"
                    )
                etapa = "consulta_empresas"
                empresas = list(Empresa.objects.order_by("pk").values_list("pk", flat=True))
                universo = turnos.batidas_apuraveis(None)
                ultimo = None
                while True:
                    etapa = "enumeracao_batidas"
                    pagina = universo
                    if ultimo is not None:
                        pagina = pagina.filter(colaborador_id__gt=ultimo)
                    ids = list(
                        pagina.order_by("colaborador_id")
                        .values_list("colaborador_id", flat=True).distinct()[:TAMANHO_LOTE]
                    )
                    if not ids:
                        break
                    marcas = list(
                        universo.filter(colaborador_id__in=ids)
                        .order_by("colaborador_id", "timestamp", "pk")
                        .values_list("colaborador_id", "colaborador__empresa_id", "pk", "timestamp")
                    )
                    etapa = "lote"
                    contar_lote(marcas, por_empresa, falhas)
                    ultimo = ids[-1]
                etapa = "fim_snapshot"
    except Exception:
        falhas[etapa] += 1

    destaques = {
        competencia: {empresa: por_empresa[empresa][competencia] for empresa in empresas}
        for competencia in (COMPETENCIA_EXPORTADA, corrente)
    }
    print(json.dumps({
        "schema": SCHEMA,
        "fuso": "UTC-03:00",
        "competencia_exportada_guardada": COMPETENCIA_EXPORTADA,
        "competencia_corrente": corrente,
        "destaques_por_competencia_e_empresa": destaques,
        "por_empresa_e_competencia": por_empresa,
        **{"nao_julgado_" + motivo: total for motivo, total in falhas.items()},
    }, sort_keys=True))


sondar()
```

## 06/12 05:06 · sessao 5bc5338a067d · EXPIRACAO-DA-ABERTA-COPIA-ANTIGA · leitura · origem=Code

RESUMO: achado 1 | proximo: medir a incidencia por empresa e competencia com a sonda de leitura | onde: app/ponto/turnos.py:309

## 1. O que muda e quem lê

- **Base 328bc5142 e `main` local usam `t < hf`. O HEAD a17934199 usa `t <= hf`.** A alteração só faz diferença direta quando a hora local da batida que o pareador escolheu como **entrada** é exatamente igual ao `hf` da véspera, incluindo segundos e microssegundos. Com `hf=07:00`, `07:00:00.000000` entra no ramo do HEAD. `07:00:00.000001`, `07:00:17` e `07:03` ficam fora desse ramo nas duas versões. O teste do c6 usa a entrada solta no instante exato. `328bc5142:app/ponto/turnos.py:308`, `main:app/ponto/turnos.py:308`, `app/ponto/turnos.py:306–317`, `app/ponto/tests/test_colabs_em_turno_stored.py:183–190`, `logs/EXPIRACAO-DA-ABERTA-COPIA-ANTIGA/final/laudo_c6.md:4`
- **Entrada solta ou turno aberto.** Se o pareador fornecer as bordas da véspera, elas cruzarem a meia-noite e `(m_hi - m) % 1440 > 90`, a entrada exata em `hf` passa do dia civil `D` para `D−1`. O pareador pode suprimir as bordas da véspera se ela já tiver um turno aberto ou encerrado naquele dia. Cadastro diurno **da véspera**, com `hf > hi`, sai antes da comparação. Bordas iguais contam como travessia de 24 h, mas na igualdade a distância em minutos é zero. Uma entrada de trabalho diurno real também pode cair no ramo se o **cadastro da véspera** for noturno. `app/ponto/turnos.py:62`, `app/ponto/turnos.py:292–317`, `app/ponto/turnos.py:1284–1291`, `app/escala/servico_jornada.py:104–111`, `logs/EXPIRACAO-DA-ABERTA-COPIA-ANTIGA/final/laudo_c6.md:5`
- **Par fechado e saída órfã.** Se a entrada do par cai exatamente em `hf`, a troca para `D−1` ainda exige que a saída caiba no envelope da véspera, ancorado em `hi` e calculado pela duração prevista mais 4 h nesse caso. Uma `S` efetiva sem entrada usa o ramo do envelope que vem antes da comparação alterada. Uma `S` efetiva que fecha um par pode mudar de dia **junto com a entrada**, assim como as demais marcas do turno. O que vale para essa distinção é o papel atribuído pelo pareador, que pode vir da ata. Uma saída real gravada como `E` pode, portanto, virar a entrada solta do caso acima. Há ainda efeitos indiretos possíveis em marcas fora de `hf`, pois o pareador consulta o `data_turno` já atribuído ao julgar marcas seguintes e ao tentar fechar uma aberta. `app/ponto/turnos.py:85–89`, `app/ponto/turnos.py:236–238`, `app/ponto/turnos.py:300–332`, `app/ponto/turnos.py:1070–1087`, `app/ponto/turnos.py:1284–1291`, `app/ponto/turnos.py:1385–1390`, `app/ponto/turnos.py:1498–1509`, `app/ponto/tests/test_colabs_em_turno_stored.py:183–190`
- **Dinheiro e espelho.** `_mk` é o chamador direto. No histórico, `turnos_do_colab` chega a `_carregar_dias_das_batidas` e a `_turnos_do_colab_puro`, que chama `parear_turnos` e recorta por `data_turno`. O espelho web usa esses turnos para o realizado por dia, e o PDF os lê para o resumo. O motor também tem caminho próprio até o mesmo pareador, por `turnos_de_batidas`, e usa o dia retornado ao atribuir o período à jornada. O fechamento chama `motor.calcular_mes` e usa os períodos resultantes na lavra de `DiaPago`. Impacto monetário ou sobre a exportada de 09/2026 [nao verificado]. `app/ponto/turnos.py:320–332`, `app/ponto/turnos.py:1543–1545`, `app/ponto/turnos.py:1874–1878`, `app/ponto/turnos.py:1964–1969`, `app/ponto/turnos.py:3144–3147`, `app/ponto/services/espelho.py:584–590`, `app/ponto/services/espelho.py:648`, `app/relatorios/pdf_espelho.py:251–254`, `app/ponto/motor_calculo_v2.py:975–997`, `app/ponto/motor_calculo_v2.py:2660–2663`, `app/ponto/services/fechamento.py:412–417`, `app/ponto/services/fechamento.py:1360–1367`
- **Presença.** `turno_aberto_de` e `turnos_abertos_de` chegam a `_turno_aberto_puro`, que pareia e consulta a expiração usando o fim previsto do `data_turno` mais 4 h. Para uma entrada solta às `07:00` em escala `19:00–07:00`, a troca da âncora de `D` para `D−1` antecipa a expiração de `D+1 11:00` para `D 11:00`. Leem o lote o dashboard e seu polling, o supervisor, a TV, a tela de turnos abertos, o painel operacional e o situacional. Entre os leitores singulares estão `api_me`, o ping geográfico, a triagem e as verificações de entrada ou saída sem par da API. `app/ponto/turnos.py:1972–2002`, `app/ponto/turnos.py:2245–2260`, `app/ponto/turnos.py:2314–2336`, `app/ponto/turnos.py:2431–2435`, `app/ponto/selecao_periodo.py:43`, `app/core/views.py:122`, `app/core/views.py:366`, `app/core/views.py:770`, `app/core/views.py:1147`, `app/ponto/views.py:391`, `app/core/services/painel_op.py:80`, `app/colaboradores/services/situacional.py:155`, `app/api/views_core.py:299`, `app/api/views_core.py:914`, `app/ponto/services/geofence.py:219`, `app/ponto/services/triagem_batida.py:650`, `app/api/views.py:621–643`

**Critério da sonda.** A competência é o mês civil da batida em UTC−3. A empresa é o `empresa_id` do cadastro do colaborador no snapshot. O JSON traz o `hf` cadastrado para o dia civil e, em contadores próprios, o `hf` da véspera quando suas bordas cruzam meia-noite. A igualdade também entra na faixa `[0, 60 s)`, e a segunda faixa vai de `+60 s` até `+600 s`, inclusive. A diferença de `data_turno` é medida por PK sobre todo o histórico apurável reprocessado com os dois predicados, usando o mesmo mapa que atribui o dia civil a uma marca sem turno reclamante. `app/ponto/models.py:25–27`, `app/colaboradores/models.py:321`, `app/escala/alimentacao.py:240–245`, `app/escala/models.py:1109–1114`, `app/ponto/turnos.py:2976–3008`, `app/ponto/turnos.py:3011–3038`, `app/ponto/turnos.py:3066–3075`

SONDA:
```python
import json
from collections import defaultdict
from datetime import datetime, timedelta, timezone as datetime_timezone
from functools import lru_cache, partial
from itertools import groupby, islice
from operator import itemgetter
from unittest.mock import patch

from django.db import connection, transaction
from django.utils import timezone
from django_tenants.utils import schema_context

from colaboradores.models import Empresa
from escala.alimentacao import (
    celulas_do_periodo,
    escalas_do_periodo_por_colab,
    vinculo_do_dia,
)
from escala.servico_jornada import turno_cruza_meia_noite
from ponto import turnos


UM_DIA = timedelta(days=1)
FUSO = datetime_timezone(timedelta(hours=-3))
COMPETENCIA_EXPORTADA = "2026-09"


def data_do_turno(entrada, vespera, saida=None, cont_max_s=14 * 3600, *, inclui_hf):
    referencia = entrada if entrada is not None else saida
    dia = turnos.data_local(referencia.timestamp)
    if not vespera or not vespera[0] or not vespera[1]:
        return dia

    hi, hf = vespera
    if not turno_cruza_meia_noite(hi, hf):
        return dia

    if entrada is None:
        if turnos._cabe_na_jornada_da_vespera(dia, hi, hf, saida, cont_max_s):
            return dia - UM_DIA
        return dia

    t = timezone.localtime(entrada.timestamp).time()
    minuto = t.hour * 60 + t.minute
    minuto_hi = hi.hour * 60 + hi.minute
    # Base 328bc5142 e main local: app/ponto/turnos.py:308.
    # HEAD a17934199: app/ponto/turnos.py:309.
    dentro_da_fronteira = t <= hf if inclui_hf else t < hf
    longe_do_inicio = (minuto_hi - minuto) % 1440 > turnos.VESPERA_LONGE_DO_INICIO_MIN
    if dentro_da_fronteira and longe_do_inicio:
        if saida is not None and not turnos._cabe_na_jornada_da_vespera(
            dia, hi, hf, saida, cont_max_s
        ):
            return dia
        return dia - UM_DIA
    return dia


def julgar_historicos(ids, *, inclui_hf):
    # Troca a função só em memória durante a leitura histórica do MAIN.
    # main:app/ponto/turnos.py:3010 e :3076–3086.
    predicado = partial(data_do_turno, inclui_hf=inclui_hf)
    with patch.object(turnos, "_data_do_turno", predicado):
        return turnos._carregar_dias_das_batidas(ids)


def contagem():
    return {"batidas": 0, "data_turno_diferente": 0}


def registrar(contador, mudou):
    contador["batidas"] += 1
    contador["data_turno_diferente"] += mudou


def faixas_vazias():
    return {
        chave: contagem()
        for chave in ("sem_hf", "igual_hf", "hf_0s_a_59s", "hf_1min_a_10min")
    }


def contagem_competencia():
    return {
        "apuraveis": contagem(),
        "hf_do_dia_civil": faixas_vazias(),
        "hf_da_vespera_noturna": faixas_vazias(),
    }


def contar_faixas(faixas, local, hf, mudou):
    if hf is None:
        registrar(faixas["sem_hf"], mudou)
        return
    marco = datetime.combine(local.date(), hf, tzinfo=FUSO)
    segundos = (local - marco).total_seconds()

    if segundos == 0:
        registrar(faixas["igual_hf"], mudou)
    if 0 <= segundos < 60:
        registrar(faixas["hf_0s_a_59s"], mudou)
    elif 60 <= segundos <= 600:
        registrar(faixas["hf_1min_a_10min"], mudou)


def contar_lote(lote, por_empresa):
    ids = [cid for cid, _ in lote]
    inicio = min(timezone.localtime(marcas[0][3]).date() for _, marcas in lote) - UM_DIA
    fim = max(timezone.localtime(marcas[-1][3]).date() for _, marcas in lote)
    celulas = celulas_do_periodo(ids, inicio, fim)
    escalas = escalas_do_periodo_por_colab(
        ids, inicio, fim, mais=[celula.escala_geradora_id for celula in celulas.values()]
    )

    @lru_cache(maxsize=None)
    def bordas(cid, dia):
        vinculo = vinculo_do_dia(cid, dia, escalas.get(cid, ()), celulas=celulas)
        if vinculo is None:
            return None, None
        hi, hf, _, _ = vinculo.marcos_do_dia(dia, celulas=celulas)
        return hi, hf

    base = julgar_historicos(ids, inclui_hf=False)
    head = julgar_historicos(ids, inclui_hf=True)
    for cid, marcas in lote:
        _, dias_base = base[cid]
        _, dias_head = head[cid]
        for _, empresa_id, pk, timestamp in marcas:
            local = timezone.localtime(timestamp)
            dia = local.date()
            competencia = dia.strftime("%Y-%m")
            mudou = dias_base[pk] != dias_head[pk]
            linha = por_empresa[empresa_id][competencia]
            registrar(linha["apuraveis"], mudou)

            _, hf = bordas(cid, dia)
            contar_faixas(linha["hf_do_dia_civil"], local, hf, mudou)

            hi_anterior, hf_anterior = bordas(cid, dia - UM_DIA)
            hf_noturno = (
                hf_anterior if turno_cruza_meia_noite(hi_anterior, hf_anterior) else None
            )
            contar_faixas(linha["hf_da_vespera_noturna"], local, hf_noturno)


def sondar():
    if connection.in_atomic_block or not connection.get_autocommit():
        raise RuntimeError("A sonda exige transação externa própria de leitura.")

    por_empresa = defaultdict(lambda: defaultdict(contagem_competencia))
    # app/chamados/tests/cef_c3_sonda.py:16–25.
    with schema_context("juliani"), timezone.override(FUSO), transaction.atomic():
        with connection.cursor() as cursor:
            cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")

        corrente = timezone.localdate().strftime("%Y-%m")
        competencias_em_destaque = (COMPETENCIA_EXPORTADA, corrente)
        empresas = list(Empresa.objects.order_by("pk").values_list("pk", flat=True))
        marcas = (
            turnos.batidas_apuraveis(None)
            .order_by("colaborador_id", "timestamp", "pk")
            .values_list("colaborador_id", "colaborador__empresa_id", "pk", "timestamp")
            .iterator(chunk_size=2000)
        )
        grupos = ((cid, list(grupo)) for cid, grupo in groupby(marcas, key=itemgetter(0)))
        while lote := list(islice(grupos, 16)):
            contar_lote(lote, por_empresa)

        destaques = {
            competencia: {
                empresa_id: por_empresa[empresa_id][competencia]
                for empresa_id in empresas
            }
            for competencia in competencias_em_destaque
        }

    print(json.dumps({
        "schema": "juliani",
        "fuso": "UTC-03:00",
        "competencia_exportada_guardada": COMPETENCIA_EXPORTADA,
        "competencia_corrente": corrente,
        "destaques_por_competencia_e_empresa": destaques,
        "por_empresa_e_competencia": por_empresa,
    }, sort_keys=True))


sondar()
```

## 06/12 05:04 · sessao af321fc81f1d · E4B-SCA-25-COBRANCA-INDEVIDA · sonda · origem=Code

RESUMO: verde | proximo: registrar no achado 2 que o c32 rejulgaria 0 no total e 0 em 09/2026, conforme o JSON fornecido [nao verificado] | onde: app/docs/RELATO.md:405

```json
{
  "destaque_09_2026": {
    "competencia": "2026-09",
    "por_empresa": [],
    "totais": {
      "c32_rejulgaria": 0,
      "c32_rejulgaria_humanos_antigos": 0,
      "c32_rejulgaria_vereditos_admin": 0,
      "humanos_antigos_sem_via_admin": 0,
      "vereditos_admin_sem_via_admin": 0
    }
  },
  "hoje": "2026-12-06",
  "humanos_antigos": ["faltou", "justificado", "trabalhou"],
  "por_empresa_competencia": [],
  "schema": "juliani",
  "vereditos_admin": ["faltou", "justificado", "trabalhou"]
}
```

No JSON fornecido, `por_empresa_competencia` está vazio, o que dá **0 células para rejulgamento no total reportado**. Em **09/2026**, `por_empresa` também está vazio e os cinco contadores são zero. Conferi o JSON em memória. Uma nova execução da sonda em produção e a abrangência da consulta ficam [nao verificado].

Na cópia, os rótulos humanos antigos e os vereditos de admin têm os mesmos três valores: `faltou`, `justificado` e `trabalhou`. O relato registra que o c32 passou a identificar a decisão humana pela via `admin`, que é a mudança medida pelo achado 2. [app/colaboradores/services/pos_vinculo.py:15](/home/ronald/codex_ws/75dc96a919608a67809d77e6ec51a5a2f1c1ec06/app/colaboradores/services/pos_vinculo.py:15), [app/escala/models.py:1772](/home/ronald/codex_ws/75dc96a919608a67809d77e6ec51a5a2f1c1ec06/app/escala/models.py:1772), [app/docs/RELATO.md:406](/home/ronald/codex_ws/75dc96a919608a67809d77e6ec51a5a2f1c1ec06/app/docs/RELATO.md:406)

## 06/12 05:02 · sessao aa6d60e60bae · E4B-SCA-25-COBRANCA-INDEVIDA · leitura · origem=Code

RESUMO: achado 1 | proximo: medir o impacto em PROD com a sonda, destacando 09/2026 | onde: logs/E4B-SCA-25-COBRANCA-INDEVIDA/final/laudo_c33.md:6

## 1. Censo no hash `5637f6735`

O c32 passou a proteger a célula por `veredito_via='admin'`. Um rótulo humano com via nula, vazia ou diferente de `admin` perde essa proteção. Para um dia no recorte do ato, até `hoje` e ainda pendente, os dois caminhos podem chamar `julgar_celula(..., forcar=True)`. Se a execução chegar à lavra do cartório, ela pode substituir o par gravado. `app/ponto/catalogo/vereditos.py:3–7`, `app/colaboradores/services/pos_vinculo.py:62–79`, `app/ponto/portas/celula.py:490–504`, `app/ponto/portas/celula.py:1068–1077`, `app/ponto/portas/celula.py:1174–1183`, `app/ponto/portas/celula.py:1207–1212`.

### Leitores e escritores em código de aplicação

| Papel | Arquivo e linha |
|---|---|
| Declara `VEREDITOS_ADMIN`, `VIAS_VEREDITO` e o campo anulável `veredito_via` | `app/escala/models.py:1772`, `app/escala/models.py:1782–1784` |
| Define `VIA_HUMANA` e filtra as datas pela via | `app/ponto/catalogo/vereditos.py:3–7` |
| Aplica o filtro no pós-vínculo e na porta de regeneração. `so_julgar=True` usa o conjunto vazio na porta | `app/colaboradores/services/pos_vinculo.py:59`, `app/colaboradores/services/pos_vinculo.py:68–79`, `app/ponto/portas/celula.py:494`, `app/ponto/portas/celula.py:498–504` |
| Lê a via para projetar o par da lavra, determinar o status, preservar decisão administrativa e comparar a lavra nova com a anterior. Valida `VEREDITOS_ADMIN` na projeção e na escrita | `app/ponto/portas/celula.py:1067–1077`, `app/ponto/portas/celula.py:1106–1109`, `app/ponto/portas/celula.py:1138–1143`, `app/ponto/portas/celula.py:1174–1190` |
| Escreve o par na instância e salva os campos. O método do modelo delega. O caminho `save=False` entrega os campos a `carimbar`, que os salva | `app/ponto/portas/celula.py:1046–1054`, `app/ponto/portas/celula.py:1207–1219`, `app/escala/models.py:1832–1842`, `app/ponto/portas/celula.py:1297–1317`, `app/ponto/services/cartorio.py:1359`, `app/ponto/services/cartorio.py:1387`, `app/ponto/services/cartorio.py:1959`, `app/ponto/services/cartorio.py:1983` |
| Transporta o par do julgamento em curso e atribui o par à cópia em memória | `app/ponto/services/cartorio.py:80–86`, `app/ponto/services/cartorio.py:1588–1592`, `app/chamados/juizes.py:472–486`, `app/ponto/portas/celula.py:1080–1096` |
| Lê o par na trilha do julgamento futuro, preserva via administrativa ou grava `None` nos campos do julgamento | `app/ponto/portas/celula.py:1226–1235`, `app/ponto/portas/celula.py:1260–1287` |
| Lê a via para contar julgamentos futuros administrativos e para decidir qual lavra vale na cobrança | `app/ponto/services/vigia_cadastro_futuro.py:28`, `app/ponto/services/vigia_cadastro_futuro.py:54–57`, `app/ponto/supra_juiz.py:563–575` |
| Lê para o histórico do app, a chave de memoização, a precedência da decisão administrativa e a reconciliação. Também lê a via registrada na trilha do ato | `app/chamados/services/pergunta_no_app.py:89–95`, `app/chamados/juizes.py:950–955`, `app/chamados/juizes.py:1463–1469`, `app/chamados/juizes.py:1574`, `app/chamados/juizes.py:1591–1593`, `app/chamados/models.py:1272–1273`, `app/chamados/models.py:1346–1349`, `app/chamados/reconciliador.py:1196–1201` |
| Lê para a decisão mostrada no calendário. O serviço de decisão reexporta `VIA_HUMANA` e chama a lavra com `via='admin'` | `app/colaboradores/services/calendario.py:531–536`, `app/ponto/services/veredito_celula.py:16`, `app/ponto/services/veredito_celula.py:108–112`, `app/ponto/services/veredito_celula.py:235–236` |
| Lê para o diagnóstico do comando `celula_veredito_velho` | `app/ponto/management/commands/celula_veredito_velho.py:109`, `app/ponto/management/commands/celula_veredito_velho.py:127` |
| Adiciona as colunas de veredito e via por migration de esquema | `app/escala/migrations/0036_b5_celula_veredito.py:18–31` |
| Copia ou restaura a linha inteira, incluindo a via de origem, quando a tabela está no dump. A prova da cópia incremental compara `veredito` entre as colunas selecionadas | `bin/sombra_incremental.sh:35`, `bin/sombra_incremental.sh:55–68`, `bin/sombra_incremental.sh:74–77`, `bin/sombra.sh:335`, `bin/sombra.sh:358`, `scripts/backup_tenant.sh:10`, `scripts/restore_tenant.sh:8` |

`VEREDITOS_ADMIN` e `_HUMANOS` antigo contêm exatamente `trabalhou`, `faltou`, `justificado`. No hash da obra, a referência remanescente a `_HUMANOS` em Python está no texto que o teste AST usa como fonte antiga. No pai do c32 e no `main` conferido (`25aebab1e`), `_HUMANOS` é executável. `app/escala/models.py:1772`, `app/ponto/tests/test_reverter_regen_sem_banco.py:25–41`, `d03c5af1d^:app/colaboradores/services/pos_vinculo.py:15`, `d03c5af1d^:app/colaboradores/services/pos_vinculo.py:68`, `d03c5af1d^:app/ponto/portas/celula.py:495–502`, `25aebab1e:app/colaboradores/services/pos_vinculo.py:15`, `25aebab1e:app/colaboradores/services/pos_vinculo.py:68`, `25aebab1e:app/ponto/portas/celula.py:470–475`.

### Acessos em testes e fixtures [nao verificado]

| Grupo | Arquivos e linhas |
|---|---|
| Chamados, fixtures e escritas de teste | `app/chamados/tests/_celula_absolve.py:22`, `app/chamados/tests/e3_c8b_apoio.py:194`, `app/chamados/tests/e3_fixtures.py:55`, `app/chamados/tests/test_adesao_agrupa_so_vivo.py:47`, `app/chamados/tests/test_b2d_resposta_visivel.py:88,124`, `app/chamados/tests/test_bug117_marco_no_espelho.py:61`, `app/chamados/tests/test_cortes_f2_f9_m18.py:46`, `app/chamados/tests/test_cortes_f2_f9_m4.py:41`, `app/chamados/tests/test_e2_pergunta_so_ao_c6.py:77`, `app/chamados/tests/test_e3_bloqueantes.py:79,134`, `app/chamados/tests/test_e3_item1b.py:75`, `app/chamados/tests/test_e3_leitores_c17_chamadores.py:79`, `app/chamados/tests/test_e3_leitores_fio_disputa.py:56`, `app/chamados/tests/test_e3_portas_tarefa.py:361`, `app/chamados/tests/test_e3_pos_suite_sem_banco.py:107`, `app/chamados/tests/test_e3_tarefa_admin_sem_banco.py:114,203` |
| Chamados, demais fixtures e escritas de teste | `app/chamados/tests/test_e4b_c11_orm.py:139`, `app/chamados/tests/test_e4b_c12_orm.py:50,58`, `app/chamados/tests/test_e4b_c4v11_memoria.py:65`, `app/chamados/tests/test_e4b_c6_memoria.py:21`, `app/chamados/tests/test_e4b_c6_orm.py:64,69`, `app/chamados/tests/test_e4b_classe_e_memoria.py:290,935,1017`, `app/chamados/tests/test_e4c_b2_cerca_retratar.py:142,178`, `app/chamados/tests/test_e4c_f2_leitura_do_ato.py:408`, `app/chamados/tests/test_e4c_f5_82_render_le_o_juiz.py:57`, `app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:83`, `app/chamados/tests/test_e4c_f5_guarda_reconciliador.py:157`, `app/chamados/tests/test_explicador_disputa.py:165`, `app/chamados/tests/test_fio_disputa_resolvido.py:48`, `app/chamados/tests/test_fio_le_o_juiz.py:53`, `app/chamados/tests/test_jv3_reconciliar_vira_vigia.py:132`, `app/chamados/tests/test_limbo_nao_fecha_com_filho_no_defeito.py:69`, `app/chamados/tests/test_o168_pai_com_conversa_no_gate.py:329`, `app/chamados/tests/test_o261_resposta_vazia.py:48`, `app/chamados/tests/test_o261e_f1_porta_encerramento.py:216` |
| Chamados, demais fixtures e escritas de teste | `app/chamados/tests/test_orfas_nao_morre_na_guarda_da_porta.py:67,107`, `app/chamados/tests/test_orfas_pelo_evento.py:68,313`, `app/chamados/tests/test_os6_relogio_memoria.py:226`, `app/chamados/tests/test_pergunta_respondida_e_marco_aceso.py:45`, `app/chamados/tests/test_pergunta_viva.py:34,39,45,56,63,69,74`, `app/chamados/tests/test_raiz_disputa_acervo.py:72`, `app/chamados/tests/test_raiz_disputa_col265.py:30`, `app/chamados/tests/test_reconciliar_pergunta_a_premissa.py:223,228,240,250`, `app/chamados/tests/test_selo_celula_absolveu.py:55,131–132`, `app/chamados/tests/test_selo_disparo_nao_cobra_desligado.py:73`, `app/chamados/tests/test_selo_memo_pergunta_viva.py:149` |
| Chamados, leituras e mutantes | `app/chamados/tests/test_e2_celula_regenerada_reavalia.py:363`, `app/chamados/tests/test_hx_b7_trilha.py:40–44`, `app/chamados/tests/test_o261e_f2_ramo_e_i20.py:171`, `app/chamados/tests/test_selo_memo_pergunta_viva.py:150`, `app/chamados/tests/test_viva_delega_ao_juiz.py:97`, `app/chamados/tests/e4b_c7_mutantes.py:54,133,136–149,250`, `app/chamados/tests/test_tranca_vivas_08.py:303` |
| Colaboradores, Escala, Folha e Relatórios, fixtures e leituras | `app/colaboradores/tests/test_calendario_hoje_nao_e_falta.py:83,132`, `app/colaboradores/tests/test_calendario_um_juiz.py:90`, `app/escala/tests/test_b5_veredito.py:40,42,53`, `app/escala/tests/test_f3_beco1_cadastro_entrou.py:71`, `app/escala/tests/test_f3_beco1_folga_na_lista.py:101`, `app/escala/tests/test_hx_numero_honesto.py:63`, `app/folha/tests/test_o48_passo4_simular_folha_lido.py:109,112`, `app/relatorios/tests/test_cauda_trilha_do_cartao.py:105` |
| Ponto, fixtures, escritas e leituras | `app/ponto/tests/test_a_tela_v18_protestos_gravado.py:64,78,193`, `app/ponto/tests/test_bateria_lavratura.py:129,131,293,295,1163`, `app/ponto/tests/test_cadastro_futuro_c5.py:116`, `app/ponto/tests/test_cadastro_futuro_c5d_banco.py:34,62`, `app/ponto/tests/test_cadastro_futuro_sem_banco.py:294`, `app/ponto/tests/test_cxr_tela_le_o_motor.py:360`, `app/ponto/tests/test_e3_status_lavrado.py:235`, `app/ponto/tests/test_e4b_c5_sem_banco.py:77,309,330,392,418,499,509,618,623,627,1019,1021,1241,1300,1468,1469,1529,1531,1533` |
| Ponto, demais fixtures, escritas e leituras | `app/ponto/tests/test_fechar3_troca_escala_gate.py:441,668,675`, `app/ponto/tests/test_lastro_parte3_fecho_na_pergunta.py:87`, `app/ponto/tests/test_o261e_f1c4_ressuscita_pergunta_ao_c6.py:53`, `app/ponto/tests/test_o_outbox_celula.py:899`, `app/ponto/tests/test_orfas_vigia.py:57`, `app/ponto/tests/test_os6_turno_aberto_saida.py:163,277`, `app/ponto/tests/test_resolver_f1a.py:543`, `app/ponto/tests/test_resolver_passa_na_frente.py:254,258,305,358,360,419,472`, `app/ponto/tests/test_selo_b5u_nunca_bateu_ve_ausencia.py:114`, `app/ponto/tests/test_supra_juiz_executor.py:60`, `app/ponto/tests/test_t31_gate_celula.py:22`, `app/ponto/tests/test_veredito_celula.py:121,140,204` |
| Contratos que buscam o campo no fonte, mutantes e snapshots de código | `app/core/tests/test_contract_escritores_estado.py:45`, `app/core/tests/test_contrato_varre_comentario.py:61–63`, `app/core/tests/test_o20_contrato_julga_codigo.py:21,47–48`, `app/escala/tests/test_d3_guarda_da_linha_celula.py:56,225`, `app/ponto/tests/test_cadastro_futuro_c5.py:39`, `app/ponto/tests/test_reverter_regen_sem_banco.py:31–34`, `app/ponto/tests/test_selo_veredito_so_pela_porta.py:16–18,83,214,231`, `app/chamados/tests/e4b_c12_base.json:4,15,24,30` |

### Escritas de rótulo humano sem via `admin`

- **Fixtures ORM da obra.** `trabalhou` é gravado omitindo a via em três pontos de `app/folha/tests/test_haiku_fora_da_folha.py:65–67,77–80,459–463`, na criação por `_cel` em `app/folha/tests/test_previa_cobre_pelo_juiz.py:57–59,100` e na criação direta em `app/folha/tests/test_txt_le_a_celula_e_o_juiz.py:136–138`. O campo admite `NULL` e a declaração não fornece default. `app/escala/models.py:1784`.
- **Fixture em memória da obra.** O teste do c32 monta `justificado` com `veredito_via=None` e verifica a chamada forçada pelos dois caminhos. O cartório é um mock nesse teste. `app/ponto/tests/test_e4b_c5_sem_banco.py:1464–1478`, `app/ponto/tests/test_e4b_c5_sem_banco.py:1485–1494`.
- **`.update()` legado reproduzível no `main` e no pai do c32.** São os três testes que alteravam só o rótulo: `25aebab1e:app/ponto/tests/test_ordem_regen_julga_antes_do_dinheiro.py:122`, `25aebab1e:app/ponto/tests/test_porta_celula_dia.py:281`, `25aebab1e:app/ponto/tests/test_reverter_regen_recalcula_dinheiro.py:245`. Na obra, os três gravam pela lavra administrativa. `app/ponto/tests/test_ordem_regen_julga_antes_do_dinheiro.py:123`, `app/ponto/tests/test_porta_celula_dia.py:282`, `app/ponto/tests/test_reverter_regen_recalcula_dinheiro.py:245`.
- **Código de aplicação.** A varredura do hash encontrou a lavra como escritora do par. A via administrativa aceita os rótulos humanos, a do cartório valida seu próprio conjunto e o desfazimento grava `None` nos dois campos. O `.update()` da reversão escreve DNA e vínculo, e o `bulk_update()` de `CelulaDia` escreve os insumos. A migration que introduz o par usa `AddField`. Não encontrei `.update()`, `bulk_update()` ou migration de dados que introduza rótulo humano sem via administrativa na aplicação deste hash. Escritas históricas fora da árvore e a origem de eventuais linhas em PROD ficam [nao verificado]. `app/ponto/portas/celula.py:908–910`, `app/ponto/portas/celula.py:1068–1077`, `app/ponto/portas/celula.py:1140–1142`, `app/ponto/portas/celula.py:1182–1212`, `app/ponto/portas/celula.py:1281–1283`, `app/ponto/portas/celula.py:1353`, `app/escala/migrations/0036_b5_celula_veredito.py:18–31`, `app/ponto/tests/test_selo_veredito_so_pela_porta.py:181–198`.

## 2. Sonda de leitura

Os campos usados coincidem no `main` conferido (`25aebab1e`) e na obra: `CelulaDia.colaborador`, `data`, `veredito`, `veredito_via` e a unicidade de `(colaborador, data)`. A empresa é a FK atual `Colaborador.empresa`. A diferença em `CelulaDia` está na assinatura e no repasse de `cobranca_da_folga` em `lavrar_veredito`. `25aebab1e:app/escala/models.py:1692–1696,1772–1784,1832–1846`, `app/escala/models.py:1692–1696,1772–1784,1832–1847`, `25aebab1e:app/colaboradores/models.py:321`, `app/colaboradores/models.py:321`.

A sonda usa o mês civil de `data`, a empresa atual e contadores independentes para os dois conjuntos. O subtotal `c32_rejulgaria` conta uma vez cada célula da união que passaria pelo filtro até `hoje`, sob a hipótese de o dia estar no recorte do ato e ainda pendente. A execução efetiva ainda depende da chamada e das guardas do cartório. No `main`, que ainda usa `_HUMANOS`, a sonda reproduz o filtro do c32 pela exclusão de `admin`, equivalente por colaborador e dia dada a unicidade. Na árvore da obra, importa e aplica o helper por colaborador. `app/colaboradores/services/pos_vinculo.py:62–79`, `app/ponto/portas/celula.py:490–504`, `app/ponto/services/cartorio.py:2160–2173`, `app/ponto/catalogo/vereditos.py:3–7`, `app/escala/models.py:1847`, `25aebab1e:app/colaboradores/services/pos_vinculo.py:68`.

A transação segue o molde solicitado e o script imprime um único JSON com IDs de empresa, competências e contagens. Execução e contagens de PROD [nao verificado]. `app/chamados/tests/cef_c3_sonda.py:16–25`, `bin/sonda_leitura.sh:232–241`.

SONDA:

```python
import json
from itertools import groupby
from operator import itemgetter

from django.db import connection, transaction
from django.db.models import Q
from django.utils import timezone
from django_tenants.utils import schema_context

from colaboradores.services import pos_vinculo
from escala.models import CelulaDia

try:
    from ponto.catalogo.vereditos import VIA_HUMANA, datas_com_decisao_humana
except ModuleNotFoundError as exc:
    if exc.name != "ponto.catalogo.vereditos":
        raise
    # Reprodução no MAIN do predicado de app/ponto/catalogo/vereditos.py:3–7.
    VIA_HUMANA = "admin"
    datas_com_decisao_humana = None

# No MAIN, a definição vem de app/colaboradores/services/pos_vinculo.py:15.
# O literal conserva o conjunto de d03c5af1d^ quando executado na obra.
HUMANOS_ANTIGOS = frozenset(
    getattr(pos_vinculo, "_HUMANOS", ("trabalhou", "faltou", "justificado"))
)
VEREDITOS_ADMIN = frozenset(CelulaDia.VEREDITOS_ADMIN)
SETEMBRO = "2026-09"


def contadores():
    return {
        "vereditos_admin_sem_via_admin": 0,
        "humanos_antigos_sem_via_admin": 0,
        "c32_rejulgaria": 0,
        "c32_rejulgaria_vereditos_admin": 0,
        "c32_rejulgaria_humanos_antigos": 0,
    }


def sondar():
    # Molde de app/chamados/tests/cef_c3_sonda.py:16–25.
    if connection.in_atomic_block:
        raise RuntimeError("A sonda exige transação externa própria de leitura.")

    por_empresa_competencia = {}
    with schema_context("juliani"), transaction.atomic(), connection.cursor() as cursor:
        cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")
        hoje = timezone.localdate()
        celulas = CelulaDia.objects.using(connection.alias)

        # O complemento de via='admin' inclui NULL, vazio e qualquer outra via.
        sem_via_admin = Q(veredito_via__isnull=True) | ~Q(veredito_via=VIA_HUMANA)
        linhas = (
            celulas.filter(
                sem_via_admin,
                veredito__in=sorted(VEREDITOS_ADMIN | HUMANOS_ANTIGOS),
            )
            .order_by("colaborador_id", "data")
            .values_list("colaborador_id", "colaborador__empresa_id", "data", "veredito")
        )

        for colaborador_id, grupo in groupby(
            linhas.iterator(chunk_size=2000), key=itemgetter(0)
        ):
            linhas_do_colaborador = list(grupo)
            humanas = set()
            if datas_com_decisao_humana is not None:
                humanas = datas_com_decisao_humana(
                    celulas.filter(
                        colaborador_id=colaborador_id,
                        data__in=[linha[2] for linha in linhas_do_colaborador],
                    )
                )

            for _, empresa_id, dia, veredito in linhas_do_colaborador:
                competencia = dia.strftime("%Y-%m")
                totais = por_empresa_competencia.setdefault(
                    (empresa_id, competencia), contadores()
                )
                em_admin = veredito in VEREDITOS_ADMIN
                em_humanos = veredito in HUMANOS_ANTIGOS

                # No MAIN, sem_via_admin já aplica o complemento do helper
                # para a chave única (colaborador, data) de escala/models.py:1846.
                # Teto e filtro do despacho c32 em pos_vinculo.py:62–79
                # e em ponto/portas/celula.py:490–504.
                rejulgaria = dia <= hoje and dia not in humanas

                totais["vereditos_admin_sem_via_admin"] += int(em_admin)
                totais["humanos_antigos_sem_via_admin"] += int(em_humanos)
                totais["c32_rejulgaria"] += int(rejulgaria)
                totais["c32_rejulgaria_vereditos_admin"] += int(rejulgaria and em_admin)
                totais["c32_rejulgaria_humanos_antigos"] += int(
                    rejulgaria and em_humanos
                )

    resultado = [
        {"empresa_id": empresa_id, "competencia": competencia, **totais}
        for (empresa_id, competencia), totais in sorted(por_empresa_competencia.items())
    ]
    setembro = [linha for linha in resultado if linha["competencia"] == SETEMBRO]
    totais_setembro = {
        chave: sum(linha[chave] for linha in setembro) for chave in contadores()
    }

    print(json.dumps({
        "schema": "juliani",
        "hoje": hoje.isoformat(),
        "vereditos_admin": sorted(VEREDITOS_ADMIN),
        "humanos_antigos": sorted(HUMANOS_ANTIGOS),
        "destaque_09_2026": {
            "competencia": SETEMBRO,
            "totais": totais_setembro,
            "por_empresa": setembro,
        },
        "por_empresa_competencia": resultado,
    }, sort_keys=True))


sondar()
```

## 06/12 04:49 · sessao fe6a8068971b · E4C-F8-FILA-POS-POUSO · sonda · origem=Code

RESUMO: verde | proximo: anexar a medida de impacto ao laudo c24 | onde: app/docs/RELATO.md:9

| empresa_id | universo_perguntas | perguntas_com_ato | ultima_resposta_com_texto | so_texto_vazio | so_instante_ausente | ambos | alvo |
|---|---:|---:|---:|---:|---:|---:|---:|
| 1 | 268 | 53 | 0 | 0 | 0 | 0 | 0 |
| 2 | 46810 | 3807 | 891 | 0 | 0 | 0 | 0 |
| 3 | 9697 | 945 | 275 | 0 | 0 | 0 | 0 |
| 4 | 2425 | 205 | 34 | 0 | 0 | 0 | 0 |
| 29 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| **Total** | **59201** | **5010** | **1200** | **0** | **0** | **0** | **0** |

A tabela e as conferências usam o JSON raspado fornecido. O arquivo da sonda e a execução em PROD ficam [nao verificado].

Em cada empresa e no total, `alvo = so_texto_vazio + so_instante_ausente + ambos` e `ultima_resposta_com_texto <= perguntas_com_ato <= universo_perguntas`. A soma das linhas por empresa confere com o total em todas as colunas do JSON fornecido.

Nenhum dos dois sinais de surpresa aparece no JSON fornecido. O `alvo` é `0` em todas as empresas e fica abaixo do universo em cada uma delas e no total. A situação das disputas vivas por empresa fica [nao verificado].

## 06/12 04:31 · sessao 9f512ea536fb · E4B-SCA-25-COBRANCA-INDEVIDA · construtor · origem=Code

A c33 está na cópia, sem commit. O diff corrige três arquivos de teste. O `r.md` contém o bloco `MSG:` com a linha LEI-AKITA e os oito rótulos `--only`, quatro das falhas e quatro dos RED da c32. [app/r.md:1](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-201950/app/r.md:1) [nao verificado]

- **`localdate_no_rabo`** sela a lei do relógio da borda. A âncora antiga quebrava antes do cenário. O mutante atualizado troca `hoje` por `timezone.localdate()` e deve fazer R6 acusar o despacho indevido de D+1. [test_feriado_matriz_p1.py:59](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-201950/app/colaboradores/tests/test_feriado_matriz_p1.py:59)
- **`maior_vira_maior_igual`** sela a inclusão do dia D. O mutante atualizado troca `>` por `>=` e deve fazer o controle inverso acusar a ausência de D. [test_feriado_matriz_p1.py:71](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-201950/app/colaboradores/tests/test_feriado_matriz_p1.py:71)
- **Reverter futuro ou humano.** O traceback passou pela asserção de zero chamadas para o futuro. A falha veio no segundo cenário, cuja fixture gravava apenas `trabalhou`. Agora a fixture lavra pela via `admin` e ambas as asserções continuam exigindo zero chamadas. [test_porta_celula_dia.py:276](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-201950/app/ponto/tests/test_porta_celula_dia.py:276) [nao verificado]
- **Reverter humano com recálculo.** A fixture agora lavra `justificado` pela via `admin`. O teste continua exigindo zero chamadas ao juiz, uma ao recálculo, DNA restaurado, ata preservada e veredito `justificado`. [test_reverter_regen_recalcula_dinheiro.py:222](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-201950/app/ponto/tests/test_reverter_regen_recalcula_dinheiro.py:222) [nao verificado]

**DECIDIDO PELA LEI E4B-PERGUNTA-SAI-DO-RECONCILIADOR-0612-0020.** As duas fixtures agora usam a via que o juiz único lê. A reversão da c32 salta dias futuros e decisões lavradas pela via `admin`. [supra_juiz.py:724](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-201950/app/ponto/supra_juiz.py:724) · [celula.py:498](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-201950/app/ponto/portas/celula.py:498)

A checagem local confirmou as âncoras e os efeitos dos dois mutantes no despacho isolado. A suite Django e a certificação RED-CERTO pelo Code e pelo opus seguem **[nao verificado]**. [app/r.md:14](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-201950/app/r.md:14) [nao verificado]

## 06/12 04:03 · sessao a1d36d50ce5e · EXPIRACAO-DA-ABERTA-COPIA-ANTIGA · construtor · origem=Code

A c6 ficou no diff da cópia. O painel e o juiz usam a mesma janela civil, da meia-noite local do primeiro dia até a meia-noite de amanhã, exclusiva. O painel mantém as entradas futuras no recorte de exibição e usa a entrada julgada quando há turno vivo. [turnos.py:2216](/home/ronald/wt-codex-expiracao-da-aberta-copia-antiga-214840/app/ponto/turnos.py:2216) · [painel_op.py:77](/home/ronald/wt-codex-expiracao-da-aberta-copia-antiga-214840/app/core/services/painel_op.py:77)

O censo voltou a **9 pareadores e 71 derivações**. Os nove testes da triagem passaram no recorte em memória. Os dois novos REDs falharam contra a c5 e derrubaram os mutantes que incluíam a meia-noite de amanhã no lote do juiz e que excluíam as entradas futuras da exibição, respectivamente. [r.md:8](/home/ronald/wt-codex-expiracao-da-aberta-copia-antiga-214840/app/r.md:8) · [r.md:17](/home/ronald/wt-codex-expiracao-da-aberta-copia-antiga-214840/app/r.md:17) [nao verificado]

A sandbox parou no import de `django.core`. O custo real de **1 consulta de Batida + 1 de CelulaDia**, a inteira da c6 e a conferência integral do mapa ficam **[nao verificado]**. Os rótulos `--only`, os mutantes e o bloco `MSG:` estão no [r.md](/home/ronald/wt-codex-expiracao-da-aberta-copia-antiga-214840/app/r.md:1).

## 06/12 04:02 · sessao 70b91b092dd3 · E4C-F8-FILA-POS-POUSO · construtor · origem=Code

A c24 está na cópia de trabalho, com o teste atualizado e a entrega em [r.md](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-015822/app/r.md:1). [nao verificado]

- **REDs na base `5704cff52`.** Pela leitura do código, os dois casos com texto vazio na projeção, um com `respondida_em=CORTE` e outro com `None`, devem falhar porque a base devolve `aguarda_validacao` / `validar` onde as asserções exigem `respondida_sem_texto` / `responder`. `app/chamados/tests/test_e4c_f8_fila_pos_pouso.py:80` e `:93`, `5704cff52:app/chamados/services/tarefa_do_dia.py:175`.
- **Controles.** Renomeei o caso das duas respostas e documentei que é controle. O caso com `respondida_em=None` e texto preenchido também é controle. A leitura composta usa o instante do ato e o texto da projeção, o que conserva `aguarda_validacao` / `validar`. `app/chamados/tests/test_e4c_f8_fila_pos_pouso.py:98` e `:112`, `app/chamados/models.py:4922`.
- **Mutantes.** O (a) restaura `texto_vazio(ult.ato_texto)` e seu import em `app/chamados/services/tarefa_do_dia.py:175` e `:155`. O (b) remove a comparação com `cls._reduzir(seq)['respondida']`, deixando apenas `len(no_corte) == len(seq)` em `app/chamados/models.py:4825`. As trocas exatas e o `--only` estão em `app/r.md:14`.

Conferi a sintaxe do teste e da sonda. O `r.md` contém a sonda somente leitura em `juliani`, com contagens por empresa, total e universo, e o bloco `MSG:` com a linha LEI-AKITA. `app/r.md:12`, `:40` e `:104`. Execução Django/Postgres, morte dos mutantes e contagens de PROD [nao verificado].

## 06/12 04:00 · sessao 25d12614057f · HOLERITE-ZIP-MATRICULA · construtor · origem=Code

Corrigi os três itens da c2 na cópia, sem commit. As lápides marcam os sítios da view e da rota removidas e apontam para `LAPIDES.md#lap-80`. A busca na cópia confirmou que a âncora antiga aparecia apenas na definição substituída. [views.py:1213](/home/ronald/wt-codex-holerite-zip-matricula-022350/app/holerite/views.py:1213) · [urls.py:9](/home/ronald/wt-codex-holerite-zip-matricula-022350/app/holerite/urls.py:9) · [LAPIDES.md:962](/home/ronald/wt-codex-holerite-zip-matricula-022350/app/docs/LAPIDES.md:962) [nao verificado]

`git diff --check` passou e as árvores sintáticas dos arquivos Python coincidem com a base. As verificações estáticas rejeitaram três mutantes em memória: apagar a lápide da view, apagar a lápide da rota e restaurar a âncora antiga. [r.md:5](/home/ronald/wt-codex-holerite-zip-matricula-022350/app/r.md:5) [nao verificado]

O bloco `MSG:` contém a linha `LEI-AKITA` com origem nos sítios de código e o RED da c1 registrado pela sessão (`Ran 6`, `failures=20`). Suíte Django da c2 [nao verificado]. [r.md:10](/home/ronald/wt-codex-holerite-zip-matricula-022350/app/r.md:10) [nao verificado]

A lápide em Markdown cita a linha 36 da base. Com a inserção do comentário, a rota ativa passou para a linha 37. [LAPIDES.md:977](/home/ronald/wt-codex-holerite-zip-matricula-022350/app/docs/LAPIDES.md:977) · [urls.py:37](/home/ronald/wt-codex-holerite-zip-matricula-022350/app/holerite/urls.py:37) [nao verificado]

## 06/12 03:59 · sessao f98fc24904aa · E4B-SCA-25-COBRANCA-INDEVIDA · construtor · origem=Code

O item 2 da c32 ficou corrigido na cópia, sem commit. A porta envia a folga reescrita com cobrança viva ao cartório antes do evento da regeneração. O cartório consulta `pode_executar_csf` depois da lavra e só retrata com autorização do juiz. O critério compartilhado de decisão humana é `veredito_via == 'admin'`. A ordem de travas do item 1 ficou fora do diff. [Porta](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-201950/app/ponto/portas/celula.py:335) · [Cartório](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-201950/app/ponto/services/cartorio.py:1197) · [Critério](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-201950/app/ponto/catalogo/vereditos.py:3) · [Travas](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-201950/app/ponto/portas/celula.py:235) [nao verificado]

Os três REDs em memória falharam no fonte de `4f06df941` pelos motivos esperados e passaram na cópia. O recorte local passou **146 testes**. Os **seis mutantes c32** morreram ao restaurar a comparação dos carimbos (`<` ou `<=`), vetar a via `admin` na porta ou no despacho, ou voltar a ler o rótulo do veredito em cada um dos dois leitores. [Evidências e mutantes](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-201950/app/r.md:22)

O `r.md` reúne o censo, os rótulos `--only` e o bloco `MSG:` com a linha LEI-AKITA. A execução ampliada encontrou dependências ausentes na sandbox. O novo RED ORM, a suíte com banco e a certificação pelo Code e pelo opus seguem **[nao verificado]**. [Censo](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-201950/app/r.md:15) · [Limitações e rótulos](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-201950/app/r.md:33) · [MSG](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-201950/app/r.md:47) [nao verificado]

## 06/12 03:48 · sessao 0eebf8ea5741 · EXPIRACAO-DA-ABERTA-COPIA-ANTIGA · leitura · origem=Code

RESUMO: bloqueia 9 | proximo: corrigir a carga compartilhada e regenerar os registros da c6 | onde: app/core/tests/test_medida_turno_do_par.py:524
leis lidas: LEI-AKITA (`CLAUDE.md:8`), cláusula pétrea (`CLAUDE.md:239`), L-073, L-074, L-085, L-106 e L-111 (`app/docs/LEIS.md:100`, `:101`, `:117`, `:132`, `:137`), cura e selos (`.claude/skills/cura-e-selos/SKILL.md:13`), suite e pistas (`.claude/skills/suite-e-pistas/SKILL.md:11`), teto temporal (`.claude/skills/ponto-e-escala/SKILL.md:11`) e diagrama (`.claude/skills/mapa-sistema/SKILL.md:11`).

**Triagem da `inteira_c5`** — 7 falhas de classe **(a)**, 2 de classe **(b)** e 0 de classe **(c)** entre os nove blocos fornecidos. Reproduzi os nove em memória, com `unittest` no lugar de `SimpleTestCase`, conforme o procedimento da cópia. No delta da obra, `328bc5142..0d451fa2b`, a base e a c4 `2e1e8435b` medem **9 pareadores, 68 B1 e 71 derivações**. A c5 mede **9, 70 e 73**. As duas novas ocorrências B1 estão no painel e no filtro do lote fornecido ao juiz. O rc da suite inteira, seu rodapé `FAILED` e o efeito em produção ficam **[nao verificado]**. `app/core/tests/test_medida_turno_do_par.py:39`, `:126`, `:524` · `app/core/medida_turno_do_par.py:425` · `app/core/services/painel_op.py:89` · `app/ponto/turnos.py:2401` · `app/ponto/tests/test_contract_no_raw_tipo_judgment.py:78` · `app/ponto/tests/test_contract_no_batida_date.py:532`

| Falha | Assertiva e valor exato | Classe e cura mínima |
|---|---|---|
| `test_CATRACA_linhas_reais_congeladas_exigem_registro_no_mesmo_commit` | `assertEqual(registradas, _ocorrencias(medida))`. Derivações **131 registradas, 133 medidas**. Os únicos pares divergentes são `montar_painel_operacional/B1` e `turnos_abertos_de/B1`, ambos **ausente → 1**. Pareadores **9 = 9** ocorrências. `app/core/tests/test_medida_turno_do_par.py:265`, `:575`, `:586`, `:591` · `app/core/services/painel_op.py:89` · `app/ponto/turnos.py:2401` | **(a)** Retirar as duas projeções por batida na origem da carga. |
| `test_CATRACA_numeros_exatos_e_registro_no_mesmo_commit` | `assertLessEqual(measured, registered)` em `derivacoes_de_dia`: **73 ≤ 71**, falso. `app/core/tests/test_medida_turno_do_par.py:126`, `:524`, `:560` | **(a)** Corrigir os dois sítios que elevaram B1. `app/core/services/painel_op.py:89` · `app/ponto/turnos.py:2401` |
| `test_MORDE_candidato_amplo_novo_e_publicado_sem_travar_a_catraca` | `_catraca(mutant)` cai em **73 ≤ 71** antes de conferir `novo.py::civil` em `B2_menos_B1` e `novo.py::adaptador` em `A2_menos_A1`. `app/core/tests/test_medida_turno_do_par.py:524`, `:809` | **(a)** Corrigir a medição da árvore usada pelo mutante, nos mesmos dois sítios. `app/core/services/painel_op.py:89` · `app/ponto/turnos.py:2401` |
| `test_MORDE_chamada_morta_no_juiz_exige_registro_da_composicao` | `_catraca(mutant)` cai em **73 ≤ 71** antes do `assertRaisesRegex` que espera `composicao mudou: registrar no MESMO commit`. `app/core/tests/test_medida_turno_do_par.py:524`, `:666` | **(a)** Corrigir os dois B1 da c5. A composição real medida coincide com a registrada. `app/core/services/painel_op.py:89` · `app/ponto/turnos.py:2401` · `app/core/tests/test_medida_turno_do_par.py:529` |
| `test_MORDE_numero_curado_pede_registro_no_mesmo_commit` | O subteste reduz **73 → 72** e espera a regex `MESMO commit`. Recebe `72 not less than or equal to 71 : derivacoes_de_dia SUBIU: derivacao nova; ler o juiz do turno`. `app/core/tests/test_medida_turno_do_par.py:524`, `:948` | **(a)** Corrigir os dois B1. Com a medida em **71**, o mutante cai para **70** e alcança a guarda `DESCEU`. `app/core/tests/test_medida_turno_do_par.py:526`, `:952` |
| `test_a_classificar_publicado_sem_entrar_como_criterio_amplo` | `assertEqual(CLASSIFICAR, self.c['a_classificar_pela_regra'])`. `A2_menos_A1` é idêntico, **9 = 9**. `B2_menos_B1` tem **122 registrados, 119 medidos**. Saem `core/services/painel_op.py::montar_painel_operacional` e, em `ponto/turnos.py`, `_turno_aberto_calc`, `_turno_aberto_puro` e `turnos_abertos_de`. Entra `ponto/turnos.py::janela_do_turno_aberto`. `app/core/tests/test_medida_turno_do_par.py:346`, `:400`, `:467`, `:658` · `app/ponto/turnos.py:2210` | **(b)** Remedir e atualizar `CLASSIFICAR` a partir do código final da c6. `app/core/medida_turno_do_par.py:431` |
| `test_julgamento_tipo_so_na_autoridade_ou_allowlist` | `assertEqual(violacoes, [])`. Medido `['core/services/painel_op.py: 1 site(s) [91] SEM allowlist']`. `app/ponto/tests/test_contract_no_raw_tipo_judgment.py:78` · `app/core/services/painel_op.py:91` | **(a)** Delegar à autoridade a seleção de entradas da carga compartilhada. O painel consome a seleção de exibição e a entrada do turno julgado. `app/ponto/tests/test_contract_no_raw_tipo_judgment.py:13` · `app/core/services/painel_op.py:94` |
| `test_registro_por_sitio` | `assertEqual((novos, obsoletos), ([], []))`. Medidos **5 novos e 3 obsoletos**, discriminados abaixo. `app/ponto/tests/test_contract_no_batida_date.py:513`, `:532` | **(b)** Atualizar o registro dos sítios que restarem depois da cura de **(a)**. `app/ponto/tests/test_contract_no_batida_date.py:146`, `:246`, `:456` |
| `test_selo_turno_sem_derivacao_nova` | Chama a mesma `_catraca(c)` e cai em **73 ≤ 71**. A asserção seguinte, sobre a ausência de `CargaDaVida.__init__`, fica sem execução. `app/chamados/tests/test_e3_c8c_sem_banco.py:153`, `:162` · `app/core/tests/test_medida_turno_do_par.py:524` | **(a)** Corrigir a origem da alta no painel e no lote. `app/core/services/painel_op.py:89` · `app/ponto/turnos.py:2401` |

No contrato de data, todos os sítios abaixo têm ordinal `[1]`. `app/ponto/tests/test_contract_no_batida_date.py:110`, `:513`

- **Novos no painel** — `timestamp__date__range=(inicio, hoje)` e `timezone.localdate(batida.timestamp)`. `app/core/services/painel_op.py:83`, `:89`
- **Novos no juiz** — `timestamp__date__gte=inicio` em `_turno_aberto_calc` e em `turnos_abertos_de`, mais `timezone.localdate(b.timestamp)` em `turnos_abertos_de`. `app/ponto/turnos.py:2233`, `:2396`, `:2401`
- **Obsoletos** — `montar_painel_operacional / timestamp__date=hoje`, `_turno_aberto_calc / timestamp__date__gte=hoje - datetime.timedelta(days=2)` e `turnos_abertos_de / timestamp__date__gte=_d0`. `app/ponto/tests/test_contract_no_batida_date.py:248`, `:456`, `:458`

**Diagrama e arquivos protegidos.** Nenhum dos nove blocos acusa o diagrama. A saída Mermaid gerada em memória bateu com o `.mmd` da c5, **435 linhas**. A seção `tela` do `MAPA.md` também bateu com o censo estático, **108 sítios**, sendo **66 sem chamar, 5 chama e deriva e 37 não sei**. A comparação integral do `MAPA.md` ficou **[nao verificado]**, pois o gerador usa o resolvedor Django. O delta e os arquivos da cura proposta ficam fora de `app/config/crons.py`, `.claude/`, `models/` e da lista fechada de `bin/`. `app/core/management/commands/gerar_diagrama.py:799`, `:911` · `app/core/portas_da_tela.py:130` · `app/docs/ARQUITETURA.mmd:360` · `app/docs/MAPA.md:216` · `bin/codex_pergunta.sh:283`, `:297`

**Brief para o construtor da c6**

1. **Corrigir a carga na origem.** Partir de `0d451fa2b`. Usar uma única fonte para os limites civis da carga e aplicar os mesmos instantes no ORM e no lote em memória, da meia-noite local do primeiro dia até a meia-noite seguinte a `hoje`, exclusiva. O painel usa a mesma carga apurável para ler a atividade civil de hoje e a entrada de exibição das últimas 24 h. A seleção de `E` sai pela autoridade. Preservar o alcance atual dessa seleção, inclusive as entradas posteriores a hoje admitidas pela consulta, e usar a entrada julgada quando houver turno vivo. `app/ponto/turnos.py:2210`, `:2392`, `:2952` · `app/core/services/painel_op.py:77`, `:94`, `:272`
2. **Preservar o julgamento e a prova de custo.** Manter a atribuição inclusiva da borda da c4 e a expiração pelo juiz. Conferir a batida solta das **07:00**, a equivalência do lote fornecido com a carga própria nas bordas civis, a exclusão de retratadas da atividade e a prova de **uma consulta de Batida e uma de CelulaDia** na fixture de turno vivo. Conservar as assertivas e os mutantes. `app/ponto/turnos.py:308`, `:1982` · `app/ponto/tests/test_colabs_em_turno_stored.py:180` · `app/core/tests/test_e4_7iii_painel_e_presenca.py:133` · `app/core/tests/test_expiracao_aberta_leitores.py:169`
3. **Remedir e certificar no mesmo commit.** Cobrar **9 pareadores e 71 derivações** para a cura mínima, sem elevar o teto nem afrouxar a allowlist de tipo. Atualizar `CLASSIFICAR` e o registro civil conforme os sítios efetivos da c6. Conferir `ARQUITETURA.mmd` e `MAPA.md` pelo gerador na cópia e incluir os derivados se houver diferença. Rodar o recorte dos nove, os testes de borda e custo e a inteira da c6 antes do opus final. `app/core/tests/test_medida_turno_do_par.py:126`, `:524`, `:658` · `app/ponto/tests/test_contract_no_raw_tipo_judgment.py:17` · `app/ponto/tests/test_contract_no_batida_date.py:527` · `app/core/management/commands/gerar_diagrama.py:921` · `CLAUDE.md:153` · `.claude/skills/cura-e-selos/SKILL.md:38`

_10864 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
