# AVAIS NA MESA — 8

> Gerado por `bin/gerar_avais.py` a partir de `app/docs/PENDENTES_RONALD.json`.
> **So itens ABERTOS.** Item respondido SOME daqui na proxima geracao -- a historia dele fica
> no JSON e no RELATO, nunca aqui. Ordem: o que trava a fila 1 primeiro, depois o mais antigo.

| # | id | tipo | desde | o numero | frase PRONTA para colar |
|---|---|---|---|---|---|
| 1 | `APP-DESENHA-A-PALAVRA-DO-DIA` | **!** | 02/10 10:2x | O SERVIDOR JA ENTREGA, o app nativo ainda nao desenha (O21 ROTULO-DO-DIA-DECIDIDO, seu corte de 24/09 10:xx). `api_espelho_v2` passou a levar em cada dia `veredito_dia`, `palavra_dia`, `cor_dia`, `decidido_por` e `decidi | `smoke Ronald: o app nativo passa a desenhar `palavra_dia`/`cor_dia` no release (as chaves ja saem de `api_espelho_v2`, aditivas -- app velho ignora) -- sao 615 dia-colab com decisao humana na competencia e 117 deles NAO-abonados, que hoje chegam ao celular iguais a um abono.   OU   fica com o tick g` |
| 2 | `RE-CARIMBO-DA-09-RECUSADO-EM-28-DIAS-SEM-LINHA` | **!** | 2026-10-20 | DRY na sombra carimbada de hoje (`logs/o140c/dry_09_20-10.out`; base `completa diverge=0`, `--cobre 2026-08-21 2026-09-20 = sim`, `lavra_de_prod=OK`), com a cura de `apurar_por_fatia` provada DENTRO da arvore (`9632cdbd` | `! carimba a 09 RECORTADA -- `apurar_furo_da_exportada --mes 9 --ano 2026 --apply --motivo "..." --colabs <todos menos os 24>`, ~10.500 linhas respondidas, os 24 colabs (268 linhas) ficam NULL e NOMEADOS no RELATO, ciente de que o furo COM linha errado pelo mesmo desvio nao foi medido   OU   ! a 09 e` |
| 3 | `SMOKE-DO-REENVIO-DO-ATESTADO-DEPOIS-DA-CURA` | **smoke** | 2026-10-20 | 4 POSTs de 18/10 07:06 deram 500 por `IntegrityError` na `uniq_ausencia_viva_por_tipo_e_dia`, 0 Ausencia criada, 4 anexos orfaos. Depois do deploy das 15:36: 0 requisicao em `POST /api/ausencias/` na janela medida, entao | `smoke do reenvio OK -- o atestado entrou (ou apareceu a recusa falada dizendo que ja existe atestado no dia), nenhum "erro ao enviar"   OU   AINDA FALHA: <o que a tela disse>, e ai o BO reabre com a mensagem nova como evidencia` |
| 4 | `SMOKE-DA-DECISAO-DE-HE-DEPOIS-DA-CURA` | **smoke** | 2026-10-22 | 2 ocorrencias de 500 medidas no errors.log em `/ponto/gestao-he/recusar-lote/` (as duas em 22/10 07:37:57) e 0 tentativa em `/decidir/` na janela medida; 11.550 testes verdes nao viram o defeito porque `TestCase` roda de | `smoke da HE OK -- autorizei (ou recusei) 1 dia pela tela e o lote tambem respondeu, sem 500 e sem "erro inesperado"   OU   AINDA FALHA: <o que a tela disse>, e ai o BO reabre com a mensagem nova como evidencia` |
| 5 | `SMOKE-UI-VINCULO-MOSTRA-O-CALENDARIO` | **smoke** | 2026-11-16T15:00 | UI-VINCULO-MOSTRA-O-CALENDARIO NO AR (pouso 7849ee7d2, suite inteira 16462 OK, opus APROVA). Clique: Colaboradores > vincular > painel do vinculo, e tambem pelo retrato da folha (drawer, casca app); na caixa Calendario d | `aval Ronald: SMOKE-UI-VINCULO-MOSTRA-O-CALENDARIO ok` |
| 6 | `RAMO2B-APPLY11-APLICADO-COM-DESVIO-DA-C4` | **!** | 2026-12-05T11:57 | **APLICADO em 11/2026 (competencia NAO exportada, DINHEIRO 1, pre-aprovado) e com DESVIO do DIFF c4 -- revise.** recalcular_fechamento --mes 11 --ano 2026 --apply empresas 1-4 apos o pouso da RAMO2-B-EM-TURNO-QUE-CRUZA ( | `Para reverter: restaurar os campos do snap.PRE.out (logs/RAMO2-B-EM-TURNO-QUE-CRUZA/apply11/) por colab, empresas 1-4, competencia 11/2026 -- ou responda 'aval Ronald: APPLY11-RAMO2B-FICA' se o desvio for o realinhamento esperado.` |
| 7 | `REGEN-09-PREVISTO-612-935-APLICADO-REVISE` | **!** | 2026-12-06T17:54 | **APLICADO, revise** -- ! REGEN-09-PELO-DONO-0612-0115 + LIBERA-REGEN-09-0612-1530: porta REGEN-EM-EXPORTADA (regen_previsto_exato, pousada em 8076c2b2d), comp 09/2026 emp 2, so previsto_em de 612 e 935 (autor 651). DIFF | `reversao pela mesma porta (staff): tenant_command regen_previsto_exato --schema=juliani --empresa 2 --mes 9 --ano 2026 --autor 651 --colaborador 935 --motivo <motivo> --antes 2026-09-30T19:56:46.635332+00:00 --depois NULL --aplicar --snapshot <arq>; idem 612 com --antes 2026-09-30T19:56:52.034336+00` |
| 8 | `SMOKE-RESOLVER-F1-COL502` | **smoke** | 2026-12-22T12:18 | Medida na sombra com a funcao real: 09/12 cria S 14:00 e E 15:00; 13/12 cria so E 14:01 (nunca 15:00). Universo da comp 12: 885 -> 1.078 dias resolvem, 0 regressao. | `smoke do Resolver OK -- 09/12 ficou com 14:00 e 15:00, 13/12 com 14:01   OU   AINDA FALHA: <o que a tela disse>` |

---

Total no JSON: **274** · aberto **8** · respondido **106** · sem-motivo **160**.

> `sem-motivo` nao e "resolvido": e *"ninguem julgou este item"*. A ordem de 18:4x proibe
> triar os 163 antigos, entao eles ficam ai, nomeados, em vez de serem chutados para um lado.

