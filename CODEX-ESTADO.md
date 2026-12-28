# CODEX-ESTADO

> Ultima resposta processada: **28/12/2026 16:44** · publicado em **28/12/2026 16:44** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 28/12 16:44 · sessao 04a080f7c251 · ESCOPO-POR-BASE · verificador · origem=Code

RESUMO: vermelho | divergencias 1 | observacoes 13 | proximo: corrigir o plano e registrar o corte | onde: app/docs/CORTES.md:565

**DIVERGENCIA**
- D1 — O aval manda preservar o acesso do colaborador. O plano omite o replay obrigatório de 50 credenciais na sombra, exigido pela ACESSO-NUNCA-EM-LOTE. Acrescentar ao item 4: “replay antes e depois da fatia, sem regressão”. app/docs/CORTES.md:565; app/config/crons.py:1055-1060.

**OBSERVACAO**
- O1 — As emendas à CHAVE e ao proibido de mudar senha antes da virada são expressas e suficientes. app/docs/CORTES.md:2886,2896,3169.
- O2 — As duas divergências anteriores foram corrigidas: import tardio e APROVA-DIFF. app/docs/CORTES.md:2385-2387; .claude/skills/codex-e-agentes/SKILL.md:28-32.
- O3 — O pedido deve conservar também as perguntas da ENTRADA-DE-OBRA e os tetos somados da T1/T2 de 250/300 linhas, conforme x_1; CLAUDE.md:255-279.
- O4 — Confirmado: o login consulta a obrigação antes de chamar `login()`, e o juiz usa `last_login` vazio para conta sem colaborador. app/core/views.py:58-73; app/colaboradores/mixins.py:269-288.
- O5 — Redefinir apaga o último acesso. Criar conta também usa esse campo como marca. app/core/credenciais.py:185-193; app/core/views_usuarios.py:283-305.
- O6 — A troca pelo dono deixa trilha, com origem documentada em 10/09. app/core/credenciais.py:220-228; app/core/tests/test_bug116_credencial_deixa_trilha.py:1,146-153.
- O7 — A primeira linha em CredencialUsuario, com `desde` nulo, preserva tokens legados. Uma versão posteriormente alterada pode derrubá-los. A tabela própria é adequada. app/api/credencial.py:79-135.
- O8 — As duas APIs emitem tokens no login e na troca de senha, e possuem renovadores próprios. app/api/views.py:28,78,232,2945; app/api/views_core.py:21,128,212,1251.
- O9 — A WebView possui outra entrada de sessão, e o `/admin/` usa o Django. Ambos precisam entrar no censo. app/core/views.py:1243-1260; app/config/urls.py:24.
- O10 — O SSE consulta diretamente a sessão e sua validade temporal. O pedido precisa prever a publicação desse processo separado, pois o deploy recarrega somente três cascas. app/sse_server.py:31-71; bin/deploy.sh:335-338.
- O11 — Confirmado: desligamento imediato e agendado chegam ao mesmo serviço, que bloqueia `Colaborador.usuario`, sem consultar LigacaoConta. app/colaboradores/services/desligamento.py:185,231; app/colaboradores/management/commands/efetivar_desligamentos_agendados.py:45; app/core/credenciais.py:100-113.
- O12 — A trilha atual de credenciais pode engolir falhas. O bloqueio novo exige trilha estrita. app/core/auditoria.py:18-25; app/core/observ.py:94-110.
- O13 — Sem ciclo na dependência proposta sobre as migrations existentes. A CHAVE protege o login pessoal e o item (5) trata a conta de gestão ligada, preservando acesso integral conforme x_4. app/core/migrations/0018_carga_semanal.py:37-40; app/colaboradores/migrations/0059_ligacao_conta.py:8-11; app/colaboradores/services/estrutura.py:325-337.

**NAO VERIFICADO**
- [nao verificado] Registro de x_1, UAC-NO-DESENHO, pedidos T1/T2, ref da CHAVE e migrations futuras do miolo.
- [nao verificado] Implementação interna do sinal Django, data efetiva da primeira trilha em produção e contagens além das fornecidas.

## 28/12 16:39 · sessao e77d6ccc291f · PILHA-DA-BATIDA-RECALCULO-INLINE · construtor · origem=Code

RESUMO: achado | proximo: Code certificar RED-CERTO, mutantes e suite; opus verificar | onde: app/ponto/views.py:1450

## Entrega

**30 linhas adicionadas de produto e 90 de testes**, respectivamente 22 e 3 removidas no diff. [nao verificado]

- A conferência conta a lavratura sem mensal uma vez por pessoa, excluindo a recuperável. A porta preserva a competência entregue. `app/relatorios/cartao_pela_celula.py:221`, `app/folha/porta_export.py:540`
- O ramo órfão de `divergencia` saiu. `_totais_da_lavratura` conserva seu outro leitor. `app/relatorios/cartao_pela_celula.py:273`, `app/relatorios/cartao_pela_celula.py:422`
- O placar publica o contador ausente usando a saída existente. `bin/placar_code.sh:330-334`
- Aprovar todos ou a última conta aberta permite a tranca pelo escritor existente. `app/ponto/views.py:1450-1452`

## RED-CERTO

REDs escritos antes da cura. Execução na BASE e nos mutantes **[nao verificado]**.

| RED esperado | Teste | Mutante literal | [nao verificado]
|---|---|---|
| Lavratura sem mensal conta 1 | `app/folha/tests/test_porta_conta_pendente.py:205` | Apagar a linha `ids.update(...)` em `app/relatorios/cartao_pela_celula.py:228`. |
| Recuperável conta 0 | `app/folha/tests/test_porta_conta_pendente.py:210` | Apagar a linha `ids.difference_update(...)` em `app/relatorios/cartao_pela_celula.py:229`. |
| Entregue mantém o resultado da porta | `app/folha/tests/test_porta_conta_pendente.py:217-222` | Substituir a atribuição de `exportadas` por `exportadas = []` em `app/folha/porta_export.py:541`. |
| Placar publica 1 | `app/folha/tests/test_porta_conta_pendente.py:234` | Substituir o `echo` de `bin/placar_code.sh:334` por `:`. |
| Todos aprovados, tranca e chamado encerrado | `app/ponto/tests/test_recalculo_apaga_aprovacao.py:236` | Trocar `empresa_id and not (_pulados or _contas)` por `empresa_id and not _sel and not (_pulados or _contas)` em `app/ponto/views.py:1450`. |
| Uma de duas permanece aberta | `app/ponto/tests/test_recalculo_apaga_aprovacao.py:256` | Apagar `and not abertos_empresa.exists()` em `app/ponto/views.py:1450`. |
| Botão para mês aprovado | `app/ponto/tests/test_recalculo_apaga_aprovacao.py:270` | Restaurar `pode_aprovar = any(trava_do_grupo(r['travas']) is None for r in _abertos)` em `app/ponto/views.py:1220`. |
| POST sem seleção tranca | `app/ponto/tests/test_recalculo_apaga_aprovacao.py:271-272` | Apagar `and not _so_trancar` em `app/ponto/views.py:1400` e `:1411`. |
| Mês vazio permanece aberto, POST repetido é idempotente | `app/ponto/tests/test_recalculo_apaga_aprovacao.py:264`, `:273` | Apagar `and aprovados_empresa.exists()` dos predicados em `app/ponto/views.py:1399`, `:1450`, ou apagar a guarda `and not _fech.periodo_trancado(empresa_id, mes, ano)` em `:1399`. |

**Teste da BASE restaurado:** antes cobrava `aviso`, período aberto e `assertIsNone`; agora cobra `sucesso`, período bloqueado e `assertIsNotNone`. `app/ponto/tests/test_recalculo_apaga_aprovacao.py:226-228`

O teste do placar requer a cópia contendo `bin/`. `app/folha/tests/test_porta_conta_pendente.py:228-229`

Testes, mutantes, compilação e comportamento em produção **[nao verificado]**, conforme o brief. [nao verificado]

LEI-AKITA: origem=app/relatorios/cartao_pela_celula.py:221 e app/ponto/views.py:1450, testemunha=app/ponto/services/fechamento.py:1820 e :1929, RED=app/folha/tests/test_porta_conta_pendente.py:189 e app/ponto/tests/test_recalculo_apaga_aprovacao.py:236, quem-mais-le=app/folha/porta_export.py:540 e app/relatorios/management/commands/cartao_x_txt_divergentes.py:62 e bin/placar_code.sh:333 e app/templates/ponto/fechamento.html:223, juizes novos=0, padrao=juiz unico / escritor unico (app/docs/GLOSSARIO.md:12)

## 28/12 16:39 · sessao dc85e64e9413 · ESCOPO-POR-BASE · verificador · origem=Code

RESUMO: vermelho | divergencias 2 | observacoes 11 | proximo: acertar o rito e registrar o corte | onde: app/docs/CORTES.md:2385

**DIVERGENCIA**
- 1. O plano omite o checador de import tardio. A regra exige sua execução antes de reservar a VM. Acrescentar a conferência contra o commit no ar e, se ainda empilhada, contra a CHAVE (app/docs/CORTES.md:2385-2387).
- 2. O plano prevê laudo `APROVADO`. A migration exige também `APROVA-DIFF` com o digest do pouso. Acrescentar o recibo literal (.claude/skills/codex-e-agentes/SKILL.md:29-32).

**OBSERVACAO**
- 1. O texto do aval preserva o escritor único, o juiz existente e as emendas autorizadas (CLAUDE.md:26-28; app/docs/CORTES.md:2886,2896,3168).
- 2. O item (5) é compatível com a CHAVE: bloqueia automaticamente a conta comum e avisa sobre a integral. O bloqueio original do login pessoal continua devido (app/docs/CORTES.md:2886; app/core/credenciais.py:103-115).
- 3. Registrar as perguntas de entrada, o brief e o acréscimo de teto compartilhado pelas T1/T2. Incluir os itens (6)-(10) no Pronto delas (CLAUDE.md:255-283; x_1_aval.txt:20,22).
- 4. Explicitar as provas de Exigir, desligamento comum e integral, e contrato intacto da troca de senha do app (x_1_aval.txt:22).
- 5. O AVISO exige, além das cinco contagens, os casos anteriores a 10/09 excluídos da marca e as contas integrais poupadas do bloqueio (x_1_aval.txt:6,10,22).
- 6. O site consulta a troca antes de `login()` e novamente no dashboard. Redefinir apaga `last_login` (app/core/views.py:58-60,144-146; app/core/credenciais.py:185-189).
- 7. A trilha da troca pelo dono está documentada desde 10/09 e tem teste próprio (app/core/credenciais.py:1,224-227; app/core/tests/test_bug116_credencial_deixa_trilha.py:145-153).
- 8. Desligamento imediato e agendado convergem no mesmo serviço. Hoje bloqueiam o usuário pessoal. A trilha do novo bloqueio precisa ser estrita (app/colaboradores/services/desligamento.py:230-231; app/colaboradores/management/commands/efetivar_desligamentos_agendados.py:45; app/core/observ.py:94-110).
- 9. Linha nova em `CredencialUsuario`, por si só, não derruba o app. A recusa depende da versão ou de `desde` posterior ao token (app/api/credencial.py:78-97,109-135).
- 10. Ambas as APIs emitem e renovam JWT. Incluir a ponte WebView no censo. O SSE abre diretamente pela sessão do banco, fora do middleware Django (app/api/views.py:28,78,3014; app/api/views_core.py:21,128; app/core/views.py:1260; app/sse_server.py:31-82).
- 11. Na cópia atual, a nova dependência de colaboradores não fecha ciclo. Já existe dependência nesse sentido; a ligação está em 0059 (app/core/migrations/0018_carga_semanal.py:37-40; app/colaboradores/migrations/0059_ligacao_conta.py:8-11).

**NAO VERIFICADO**
- A cópia não contém `.git`. `git show refs/rescaldo/c26-chave` falhou. Implementação da CHAVE, árvore futura do miolo e pedidos T1/T2 [nao verificado].
- Implementação do sinal `update_last_login` dentro da biblioteca Django e cobertura histórica de todas as portas de troca [nao verificado].
- Cortes posteriores ao conteúdo da cópia, contagens de produção e eventual sobreposição entre contas integrais e logins pessoais [nao verificado].

## 28/12 16:33 · sessao abe09ea5040b · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: so A 12 | so B 11 | as duas 4 | nenhuma 3 | sem resposta 0 | proximo: conferir a chave | onde: app/docs/LEIS.md:138

```json
[
  {"i":1,"dia":"col080 2026-09-27","certa":"A","trab":720.9,"paga":60.0,"perto":null,"motivo":"27 18:53:22–28 06:54:15; sem pausa batida. Entrada e saída reais. app/docs/CORTES.md:927; app/docs/LEIS.md:79,117"},
  {"i":2,"dia":"col992 2026-11-29","certa":"A","trab":424.6,"paga":0,"perto":null,"motivo":"29 22:55:28–30 07:00:09; pausa 03:00:10–04:00:13. Entrada real. app/docs/CORTES.md:927; app/docs/LEIS.md:82,119"},
  {"i":3,"dia":"col491 2026-10-05","certa":"A","trab":418.6,"paga":0,"perto":null,"motivo":"05 22:51:27–06 06:50:03; pausa 02:00:04–03:00:04. Entrada real. app/docs/CORTES.md:927; app/docs/LEIS.md:82"},
  {"i":4,"dia":"col247 2026-12-19","certa":"as duas","trab":664.8,"paga":0,"perto":"A","motivo":"19 18:59:27–20 07:01:05; pausa 00:00:21–00:57:11. Supressão tolerada. app/docs/LEIS.md:80,117; app/docs/CORTES.md:927"},
  {"i":5,"dia":"col297 2026-11-03","certa":"as duas","trab":167.6,"paga":0,"perto":"B","motivo":"03 23:29:24–04 02:17:02; pausa até 03:17:16; jornada aberta. app/docs/CORTES.md:927,981; app/docs/LEIS.md:119"},
  {"i":6,"dia":"col129 2026-09-07","certa":"B","trab":779.5,"paga":60.0,"perto":null,"motivo":"07 17:30:39–08 06:30:10; sem pausa. Saída anterior pertence ao dia 06. app/docs/LEIS.md:79,119; app/docs/CORTES.md:927"},
  {"i":7,"dia":"col598 2026-12-24","certa":"A","trab":211.2,"paga":0,"perto":null,"motivo":"24 14:29:53–18:01:06; saída antes do intervalo; antecipada 208,8. app/docs/LEIS.md:113; app/docs/CORTES.md:927"},
  {"i":8,"dia":"col121 2026-11-03","certa":"A","trab":354.0,"paga":0,"perto":null,"motivo":"03 18:58:34–04 00:52:35; pausa até 01:55:08; falta saída. app/docs/CORTES.md:927,981; app/docs/LEIS.md:119"},
  {"i":9,"dia":"col382 2026-10-13","certa":"A","trab":409.5,"paga":0,"perto":null,"motivo":"13 23:47:01–14 07:50:47; pausa 04:11:32–05:25:50. Pontas reais. app/docs/LEIS.md:82,117; app/docs/CORTES.md:927"},
  {"i":10,"dia":"col843 2026-11-14","certa":"as duas","trab":660.1,"paga":0,"perto":"A","motivo":"14 18:59:54–15 07:00:09; pausa 03:00:04–04:00:15. Pontas reais. app/docs/LEIS.md:82,117; app/docs/CORTES.md:927"},
  {"i":11,"dia":"col923 2026-09-18","certa":"B","trab":544.6,"paga":0,"perto":null,"motivo":"18 23:19:55–19 09:20:17; pausa 04:04:05–04:59:54. Saída posicional apesar do tipo E. app/docs/LEIS.md:121,158; app/docs/CORTES.md:927"},
  {"i":12,"dia":"col1010 2026-11-05","certa":"nenhuma","trab":687.2,"paga":0,"perto":null,"motivo":"05 17:58:49–06 06:26:13; pausa 00:42:55–01:43:07. Madrugada anterior pertence ao dia 04. app/docs/LEIS.md:76,119,158"},
  {"i":13,"dia":"col879 2026-10-16","certa":"B","trab":484.6,"paga":0,"perto":null,"motivo":"16 19:55:22–17 05:00:00; pausa 00:00–01:00. Entrada 08:00 inicia outra jornada. app/docs/LEIS.md:119,158; app/docs/CORTES.md:927"},
  {"i":14,"dia":"col174 2026-11-14","certa":"nenhuma","trab":661.3,"paga":0,"perto":null,"motivo":"14 18:31:37–15 06:33:31; pausa 04:30:15–05:30:50. Pausa deslocada e saída fechada. app/docs/LEIS.md:80,158; app/docs/CORTES.md:3058"},
  {"i":15,"dia":"col992 2026-12-01","certa":"B","trab":426.1,"paga":0,"perto":null,"motivo":"01 22:55:03–02 07:00:43; pausa 03:00:09–03:59:42. Entrada real; teto zera antecipada. app/docs/CORTES.md:927; app/docs/LEIS.md:113"},
  {"i":16,"dia":"col081 2026-11-24","certa":"A","trab":420.6,"paga":0,"perto":null,"motivo":"24 15:57:14–23:59:11; pausa 18:33:26–19:34:47. Previsto líquido. app/docs/CORTES.md:927,1133; app/docs/LEIS.md:80"},
  {"i":17,"dia":"col627 2026-12-17","certa":"nenhuma","trab":1323.1,"paga":0,"perto":null,"motivo":"17 18:56:33–18 19:00:03; duas pausas válidas; interrupção 9,55 minutos integra trabalhado. app/docs/PROMPTS.md:2852; app/ponto/turnos.py:479"},
  {"i":18,"dia":"col601 2026-12-22","certa":"A","trab":655.8,"paga":0,"perto":null,"motivo":"22 22:54:48–23 10:50:14; pausa 02:02:48–03:02:28. Pausa real deslocada. app/docs/LEIS.md:80; app/docs/CORTES.md:927,3058"},
  {"i":19,"dia":"col499 2026-08-24","certa":"as duas","trab":240.8,"paga":0,"perto":"B","motivo":"24 18:59:17–23:00:03; pausa até 25 00:00:00; aberta. Marcos recuperáveis do vínculo. app/escala/models.py:1365; app/docs/CORTES.md:981"},
  {"i":20,"dia":"col189 2026-10-20","certa":"B","trab":592.3,"paga":0,"perto":null,"motivo":"20 18:07:45–21 06:04:17; pausa 23:59:33–02:03:45; antecipada 55,7. app/docs/CORTES.md:927; app/docs/LEIS.md:80,113"},
  {"i":21,"dia":"col331 2026-12-20","certa":"B","trab":314.6,"paga":0,"perto":null,"motivo":"20 19:58:34–21 01:13:10; retorno 07:27:19. Saída posterior excede 26h; aberta. app/docs/CORTES.md:922,981"},
  {"i":22,"dia":"col522 2026-10-25","certa":"A","trab":412.8,"paga":0,"perto":null,"motivo":"25 15:45:02–23:45:04; pausa 19:53:02–21:00:17; antecipada 7,2. app/docs/CORTES.md:927,1133"},
  {"i":23,"dia":"col245 2026-11-07","certa":"B","trab":426.2,"paga":0,"perto":null,"motivo":"07 15:51:57–23:59:00; pausa 20:00:29–21:01:23. Entrada real. app/docs/CORTES.md:927; app/docs/LEIS.md:82"},
  {"i":24,"dia":"col297 2026-12-16","certa":"A","trab":197.3,"paga":0,"perto":null,"motivo":"16 21:46:45–17 01:04:05; pausa não alcançada; antecipada limitada a 222,7. app/docs/CORTES.md:927; app/docs/LEIS.md:113"},
  {"i":25,"dia":"col907 2026-09-22","certa":"B","trab":655.8,"paga":0,"perto":null,"motivo":"22 18:57:18–23 07:01:31; pausa 01:30:51–02:39:19. Pontas reais. app/docs/CORTES.md:927; app/docs/LEIS.md:80,117"},
  {"i":26,"dia":"col1066 2026-12-19","certa":"B","trab":162.1,"paga":0,"perto":null,"motivo":"19 17:57:37–20:39:42; jornada curta sem pausa; antecipada 557,9. Retorno após 8h pertence ao dia 20. app/docs/CORTES.md:920; app/docs/PROMPTS.md:2852"},
  {"i":27,"dia":"col253 2026-11-01","certa":"B","trab":719.8,"paga":60.0,"perto":null,"motivo":"01 18:57:09–02 06:56:58; sem pausa batida. Antecipação integra trabalhado. app/docs/LEIS.md:79; app/docs/CORTES.md:927"},
  {"i":28,"dia":"col125 2026-11-05","certa":"A","trab":719.7,"paga":60.0,"perto":null,"motivo":"05 18:58:24–06 06:58:08; sem pausa batida. Pontas reais. app/docs/CORTES.md:927; app/docs/LEIS.md:79,117"},
  {"i":29,"dia":"col226 2026-11-24","certa":"A","trab":669.9,"paga":0,"perto":null,"motivo":"24 18:53:14–25 07:02:54; pausa 02:06:16–03:06:01. Pontas reais. app/docs/CORTES.md:927; app/docs/LEIS.md:80,117"},
  {"i":30,"dia":"col988 2026-12-17","certa":"B","trab":497.2,"paga":0,"perto":null,"motivo":"17 13:31:46–22:47:53; pausa 16:00:40–16:59:37. Jornada única; teto zera antecipada. app/docs/CORTES.md:927,3058; app/docs/LEIS.md:113"}
]
```

- **Entrada real:** 1–11, 13, 15–16, 18–30. ENTRADA-IGUAL-SAIDA-V2 inclui a antecipação no trabalhado e no noturno dos turnos que cruzam a meia-noite. `app/docs/CORTES.md:927`.
- **Saída real:** a emenda RAMO2 inclui a prorrogação no trabalhado. A decisão de HE classifica seu pagamento. `app/docs/LEIS.md:117`.
- **Pausa real:** 2–5, 8–16, 18–20, 22–23, 25, 29–30. Descontar sua duração efetiva. Supressão de até 10 minutos não indeniza. `app/docs/LEIS.md:80,82`.
- **Dia da jornada:** as marcas da madrugada pertencem ao início previsto do plantão, inclusive quando a entrada atrasa para depois da meia-noite. L-085. `app/docs/LEIS.md:119`.
- **6:** B acerta os minutos, mas suas jornadas exibidas estão erradas. A saída de 07 às 06:30 encerra o plantão de 06. `app/docs/LEIS.md:119`.
- **12:** as marcas de 05 às 01:04 e 05:59 pertencem à jornada iniciada em 04. A marca retratada fica excluída. `app/docs/LEIS.md:76,119`.
- **11, 14:** a última marca após pausa fechada constitui saída, inclusive longe do marco. L-115. `app/docs/LEIS.md:158`.
- **13:** às 05:00 termina a jornada de 16. A entrada às 08:00 pertence à jornada seguinte, cuja saída ultrapassaria 26h se anexada à anterior. `app/docs/CORTES.md:922`.
- **17:** jornada de 24h03min30s, com pausas válidas somando 120,4 minutos. A interrupção de 9,55 minutos mantém a continuidade e integra o trabalhado. `app/docs/PROMPTS.md:2852`; `app/ponto/turnos.py:479`.
- **21:** a saída de 22 às 10:03:30 excede o envelope de 26h, inclusive contado desde o retorno. Somente 314,6 minutos estão fechados. `app/docs/CORTES.md:922,981`.
- **26:** a segunda jornada, de 41 segundos, pertence ao dia 20, pois o descanso anterior supera 8h. `app/docs/PROMPTS.md:2852`.
- **Pontualidade:** antecipadas de 7, 20, 22, 24 e 26 conforme os valores indicados; demais jornadas fechadas resultam em zero. Jornadas abertas têm saída definitiva [nao verificado]. `app/docs/LEIS.md:113,118`; `app/docs/CORTES.md:1133`; `app/ponto/motor_calculo_v2.py:60`.
- **Troca de vínculo:** nenhuma troca dentro de jornada está demonstrada no dado. Aplicação adicional da L-132 [nao verificado]. `app/docs/LEIS.md:155`.
- **Ressalva de cadastro — 1, 6, 27, 28:** usei a flag indenizável fornecida como declaração válida. Sua trilha [nao verificado]. Sem trilha, o corte determina desconto da pausa e indenização zero, alterando os quatro vereditos para nenhuma. `app/docs/LEIS.md:79`; `app/docs/CORTES.md:984`.

## 28/12 16:33 · sessao f300ba7086b6 · ESCOPO-POR-BASE · construtor · origem=Code

RESUMO: achado | produto 247 de 290, teste 263 de 330 | proximo: Code conferir RED, mutantes e suíte | onde: app/core/views_contas_setores.py:141

Lote 1 construído nos oito arquivos autorizados. A área Atividades fica para o lote 2. A execução dos testes está **[não verificado]**, conforme o rito do construtor. [nao verificado]

### Decisões

| Decisão | Implementação |
|---|---|
| D-1 | Guarda, rota e GET preservados. `app/core/views_contas_setores.py:28` |
| D-2 | Etiqueta de avaliação e dois quadros da barra da casa. `app/templates/core/config/contas_setores.html:29` |
| D-3 | Pílulas e filtro compartilham a mesma função, com preservação de `grupo` e `app`. `app/core/views_contas_setores.py:76,202` |
| D-4 | Quatro colunas, pessoa ligada, setor por extenso e busca pelo novo código. `app/templates/core/config/_contas_setores_contas.html:3` |
| D-5 | Prefixos numéricos e exceção exata GERENCIAJULIANI. `app/core/regra_contas_setores.py:3` e `app/core/views_contas_setores.py:59` |
| D-6 | Barra e frase derivadas dos mesmos 14 módulos. `app/core/views_contas_setores.py:164` |
| D-7 | Último acesso local e destaque de Sem registro. `app/templates/core/config/_contas_setores_contas.html:26` |
| D-8 | Cinco botões de setor, seleção, endereço e foco. `app/templates/core/config/contas_setores.html:70` |
| D-9 | Cinco blocos exclusivos e linha discreta, com tratamento de Em parte. `app/core/views_contas_setores.py:141` |
| D-10 | Mensagens de acesso integral e setor indefinido. `app/templates/core/config/_contas_setores_conta.html:14` |
| D-11 | Uso, pessoa ligada e último acesso. `app/templates/core/config/_contas_setores_conta.html:31` |
| D-12 | Direitos acompanhados, descrições e ressalva do Campo. `app/templates/core/config/_contas_setores_conta.html:36` |
| D-13 | Cinco colunas de setores, contagens, cartões e notas. `app/templates/core/config/_contas_setores_setores.html:2` |
| D-14 | Lista e setores responsivos, gaveta com largura adaptável. `app/templates/core/config/contas_setores.html:5,83`. Aparência no navegador [não verificado]. |
| D-15 | Botões de setor com uma palavra e ação de comparação. `app/templates/core/config/_contas_setores_conta.html:10` |
| D-16 | Acrescentado o ícone `contas`, com duas pessoas. Setores reutiliza `lote`. `app/templates/core/_icone_barra.html:8` |
| D-17 | Preservada a leitura de direitos e pessoas em lote. Consultas efetivas [não verificado]. `app/core/views_contas_setores.py:104,173,213` |

### RED-CERTO

Defeitos identificados na BASE e mutantes propostos para execução pelo Code. Resultados de execução [não verificado].

| RED | Antes → depois | Mutante a conferir |
|---|---|---|
| U1 | `Ganha` e `Perde` → `Hoje mexe em 13, depois faz 4, só vê 5 e 5 não aparecem`, quatro blocos conferidos pelo nome. `app/core/tests/test_contas_setores_sombra.py:283` | Classificar `('Nada', 'Vê')` em Passa a só ver. |
| U2 | `return modulos` → `blocos_da_virada(modulos)`, com fechamento dos nove pares. `app/core/tests/test_contas_setores_sombra.py:313` | Classificar `('Vê', 'Vê')` em Passa a só ver. |
| U3 | Filtro somente `setor`, `q` → `_filtrar_grupo(contas, grupo)`. `app/core/tests/test_contas_setores_sombra.py:343` | Construir a lista com todas as contas, ignorando o grupo escolhido. |
| U4 | `startswith(prefixo)` → `CODIGOS_EXATOS` e sufixo numérico. `app/core/tests/test_contas_setores_sombra.py:378` | Retirar a exceção exata de Gerência ou a condição `numero.isdigit()`. |
| U5 | Coluna `Hoje` → marca `hoje em parte`, Tem e Falta. `app/core/tests/test_contas_setores_sombra.py:407` | Retirar `Em parte` da contagem de mexe. |
| U6 | `pessoas.get(conta.pk, 'Vaga')` → pessoa vazia e `Falta dizer quem é` na gaveta. `app/core/tests/test_contas_setores_sombra.py:419` | Restaurar o valor padrão `Vaga`. |
| U7 | GERENCIAJULIANI indefinida → cenário de teste `(12, 0)`. `app/core/tests/test_contas_setores_sombra.py:436` | Contar como ganho apenas módulos cujo nível anterior era Nada, eliminando ganhos de Vê para Faz. |
| U8 | `Ainda não tem conta` e lista simples → cartões, contagens e notas. `app/core/tests/test_contas_setores_sombra.py:445` | Substituir `numeros[setor]` por zero ou eliminar as notas específicas. |
| U9 | `#comparar-setor`, larguras 1366 e 480 → botões, quatro combinações de casca e largura, comparação e recarga. `app/core/tests/test_smoke_contas_setores.py:107` | Retirar a regra responsiva de empilhamento da lista ou a atualização de `ver_como` no endereço. |

### Testes antigos ajustados [nao verificado]

| Teste | Antes → depois | [nao verificado]
|---|---|
| DadosContas | Acrescentadas JSP04 e GERENCIAJULIANI. `app/core/tests/test_contas_setores_sombra.py:51` |
| R3 | Descrição dos direitos parciais → descrição e marca `hoje em parte`. `app/core/tests/test_contas_setores_sombra.py:126` |
| R5 | Campo recusado → Campo aceito, setor desconhecido ainda recusado e novas mensagens. `app/core/tests/test_contas_setores_sombra.py:150` |
| R7 | Lista de nomes → nomes extraídos dos cartões com notas, conservando a matriz esperada. `app/core/tests/test_contas_setores_sombra.py:191` |
| R8 | `Ainda não tem conta` → `Nenhuma conta ainda`. `app/core/tests/test_contas_setores_sombra.py:247` |
| R9 | Seletor JSP06 → botões JSP04, recarga e verificações em 1440 e 375. `app/core/tests/test_smoke_contas_setores.py:107` |
| R10 | Ressalva dentro de `<li>` → ressalva no pé da coluna Campo, com ausência em Supervisão. `app/core/tests/test_contas_setores_sombra.py:270` |

Preservados os testes de guarda, dos 33 direitos e das consultas. `app/core/tests/test_contas_setores_sombra.py:88,140,175`

### Achado em vizinho

`app/folha/tests/test_retrato_folha_duas_cascas.py:96,127` enumera telas da barra apenas quando o `extends` referencia uma casca literal. A tela Contas e setores usa `base_tpl`, portanto escapa dessa enumeração. O selo vizinho precisa contemplar as duas cascas dinâmicas. Mantido conforme a guarda do brief.

### Conferência pendente

- Sintaxe Python conferida por AST nos quatro arquivos Python alterados. `git diff --check` sem erros.
- RED, mutantes, suíte, consultas efetivas, navegador e sonda das 27 contas de produção [não verificado]. [nao verificado]
- Sintaxe JavaScript por Node [não verificado]. Executável indisponível na cópia.
- O smoke exige viewport de exatamente 375 px. A entrega dessa largura pelo navegador do executor precisa ser conferida. `app/core/tests/smoke_feriado_chromium.js:28,341`

LEI-AKITA: origem=app/core/views_contas_setores.py:141, testemunha=app/colaboradores/mixins.py::tem_acao, RED=U1 a U9, quem-mais-le=só esta tela, juizes novos=0, padrao=Single Source of Truth.

## 28/12 16:31 · sessao a9a2fef2c3c2 · PILHA-DA-BATIDA-RECALCULO-INLINE · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 5 | proximo: gravar a conferencia e abrir a volta curta | onde: CLAUDE.md:31 [nao verificado]

DIVERGENCIA: nenhuma identificada. A separação do pouso do placar atende à L-105 (app/docs/LEIS.md:133).

OBSERVACAO 1. Uma volta, dois pontos, teto de 30 linhas de produto, releitura restrita e parada se algum deles continuar bloqueado respeitam o aval (x_1_aval.txt:1; x_2_a_pergunta.txt:1). O teto de teste é definição técnica (.claude/skills/paradas-e-avais/SKILL.md:43).
OBSERVACAO 2. A regra sobre achados novos foi expressamente autorizada (x_1_aval.txt:1).
OBSERVACAO 3. A prova, a volta intermediária, a suíte certificada e a leitura final preservam o rito. Cabe também executar o verificador de import tardio antes de reservar a VM (CLAUDE.md:150-179; app/docs/CORTES.md:2385-2387).
OBSERVACAO 4. Os dois passos do produto já estão previstos no BACKLOG. O instrumento terá pouso próprio e primeiro efeito medido (app/docs/BACKLOG.md:826; .claude/skills/raias-e-pouso/SKILL.md:46-49,67-72).
OBSERVACAO 5. P2 e P3 respeitam a autoridade existente de competência entregue e a retirada de código órfão (app/folha/export.py:670; app/docs/LEIS.md:127,139).

NAO VERIFICADO: registro do aval das 16:26, pergunta das 16:16, base 26abb8c2d e código correspondente. A cópia disponível é anterior e não contém `referencias_ausentes` nem `conta_pendente.py` [nao verificado].
NAO VERIFICADO: números de produção, resultado das provas e preservação efetiva do estado da porta. A conferência é do plano, antes da construção [nao verificado].

## 28/12 16:29 · sessao b4970cc721e3 · PILHA-DA-BATIDA-RECALCULO-INLINE · verificador · origem=Code

RESUMO: vermelho | divergencias 1 | observacoes 5 | proximo: corrigir o plano de pouso | onde: app/docs/LEIS.md:133

DIVERGENCIA 1 — O aval libera “só os dois pontos”. O P4 inclui `bin/placar_code.sh`, mas a L-105 exige “produto pousa primeiro, instrumento em pouso próprio”. A menor correção é prever pouso próprio do placar, depois do produto. A exceção de 28/12 é nominal para outro arquivo. (app/docs/LEIS.md:133, app/docs/CORTES.md:3125, bin/placar_code.sh:330-332)

OBSERVACAO 1 — A volta adicional, o teto de 30 linhas e a releitura restrita estão expressamente liberados pelo x_1. O teto de teste é decisão técnica. (CLAUDE.md:31-32, .claude/skills/paradas-e-avais/SKILL.md:40-44)

OBSERVACAO 2 — Preservar a porta da competência entregue e reutilizar o juiz existente respeita a proteção do gravado. (app/docs/LEIS.md:127, app/folha/export.py:670)

OBSERVACAO 3 — A aprovação e a tranca devem seguir pelos escritores existentes. (app/ponto/services/fechamento.py:1646,1784)

OBSERVACAO 4 — Manter a prova completa dos mutantes antes do opus final e a certificação da árvore de cada pouso. (app/docs/CORTES.md:921, .claude/skills/raias-e-pouso/SKILL.md:42-49)

OBSERVACAO 5 — O rito inteiro conserva as provas originais do TXT, do horário de pico e da chave desligada. (app/docs/CORTES.md:2255,2257)

NAO VERIFICADO — Registro do aval das 16:26 no RELATO, hash 26abb8c2d e implementação de `referencias_ausentes` na base indicada, ausentes da cópia consultada. [nao verificado]

NAO VERIFICADO — Números de produção recebidos em x_2, sem confirmação independente. [nao verificado]

## 28/12 16:19 · sessao b562db7b2cf9 · TXT-RESCISAO-DOMINIO · construtor · origem=Code

RESUMO: achado | produto 57 de 70, teste 168 de 170 | proximo: Code certificar REDs, mutantes e conflitos com a BASE | onde: app/folha/services/rescisao_txt.py:29

## Decisões

- **D-1** — Recusa do dia lavrado em outra competência, com a data. `app/folha/services/rescisao_txt.py:169`
- **D-2** — Recusa da ciência administrativa posterior à conta com parcela suscetível. `app/folha/services/rescisao_txt.py:70`
- **D-3** — Recusa da autorização sem prova de inclusão na conta, inclusive após apuração de furo. `app/folha/services/rescisao_txt.py:75`
- **D-4** — Prova compartilhada em `_conta_lavrada_em`. `app/folha/services/rescisao_txt.py:29`
- **D-5** — Três frases aprovadas, acompanhadas da data. `app/folha/views_rescisao.py:92-94,110`
- **D-6** — Dia e ajuste lidos na mesma consulta. `app/folha/services/rescisao_txt.py:153`

O veredito incorpora as recusas e a emissão bloqueia a geração. `app/folha/services/rescisao_veredito.py:213,221` · `app/folha/services/rescisao_emissao.py:84`

## REDs e mutantes para o Code

| RED | Teste | Troca literal no produto que deve derrubá-lo | [nao verificado]
|---|---|---|
| C1a — Renomeação | `test_rescisao_txt.py:463` | `if divergentes:` → `if False:` |
| C1b — Homônimos | `test_rescisao_txt.py:466` | Idem |
| C1c — Cadastro | `test_rescisao_txt.py:469` | Idem |
| C2 — Folga desautorizada | `test_rescisao_gaveta_he.py:86` | `recusas.append({'motivo': 'he_decisao_posterior', 'data': decisao.data})` → `pass` |
| C3a — Retrato | `test_rescisao_txt.py:521` | `if not retrato and not carimbo_de_furo_incerto:` → `if True:` |
| C3b — Apuração de furo | `test_rescisao_txt.py:530` | Idem |
| C3 — Ajuste retratado | `test_rescisao_txt.py:538` | Remover `and ajustes[0].evento_origem != 'retrato'` |

Mutantes em `app/folha/services/rescisao_txt.py:38,73,171,174`. REDs escritos antes da cura. Resultado de execução [nao verificado].

## Vizinhos afetados

D-3 conflita com duas expectativas da BASE, identificadas por leitura.

- O teste que aceita HE positiva em retrato sem ajuste original deverá receber recusa. `app/folha/tests/test_rescisao_txt.py:554-566`
- O teste que aceita emitir apenas o atraso após retratar uma autorização sem prova deverá receber recusa. `app/folha/tests/test_rescisao_txt.py:568-594`

As duas asserções foram preservadas. Execução [nao verificado].

## Recusas conservadoras

- Dia de competência antiga ainda não paga. `app/folha/services/rescisao_txt.py:169`
- Ciência inicial posterior à conta com adicional noturno legítimo. `app/folha/services/rescisao_txt.py:70`
- Retrato ou apuração de furo com autorização correta, mas sem ajuste íntegro que comprove a data da conta. `app/folha/services/rescisao_txt.py:29-43`

## Conferência pendente

- Guarda de igualdade byte a byte escrita em `app/folha/tests/test_rescisao_txt.py:472`.
- Sintaxe dos quatro arquivos conferida por AST.
- Suíte, REDs executados, mutantes, igualdade geral do mensal e incidência em produção [nao verificado]. [nao verificado]

Diff entregue na cópia, sem commit. Os três casos cabem no apetite. [nao verificado]

## 28/12 16:17 · sessao 0fb74d669d07 · ESCOPO-POR-BASE · construtor · origem=Code

RESUMO: achado | produto 239 de 330, teste 478 de 480 | proximo: Code executar RED-CERTO e conferir a trava legada do Admin public | onde: app/core/credenciais.py:77

Diff entregue nos seis arquivos autorizados, sem commit. [nao verificado]

**Achado em D-0:** a edição e a troca de senha no Admin também consultam `Colaborador` pela trava legada de credenciais. O acerto da reserva foi construído, mas o funcionamento do Admin com todas as tabelas do cliente ausentes permanece pendente. `app/core/admin.py:159-192`, `app/core/credenciais.py:77-78`, `app/config/settings/saas.py:22-49`.

## Decisões

| Decisão | Construção |
|---|---|
| D-0 | Saída antecipada no public, centralizada em `travar_nomes`. `app/colaboradores/services/contas_setores.py:28-42` |
| D-1 | Exceção explícita para preparação inativa com ContaEquipe, sem login de colaborador. `app/colaboradores/services/estrutura.py:416-455` |
| D-2 | Empréstimo pelo dono, validação do destinatário e retirada pelo nível de fábrica. `app/colaboradores/services/contas_setores.py:229-270` |
| D-3 | Gaveta Só vê e Nada, preservando o Faz do dono. `app/colaboradores/services/contas_setores.py:229-277` |
| D-4 | Cobertura por ligação, data exclusiva, encerramento e conservação do período vencido. `app/colaboradores/services/contas_setores.py:309-376` |
| D-5 | Encerramento da cobertura integrado ao desligamento da ligação. `app/colaboradores/services/estrutura.py:482-522` |
| D-6 | Nova leitura `modulos_em_sombra`, com nível e origem por módulo. GER exclui Contas da equipe. `app/colaboradores/queries.py:107-138` |
| D-7 | Fábrica restaurada pelo campo `nivel_fabrica`. `app/colaboradores/services/contas_setores.py:281-285` |
| D-8 | Desfazer pela fotografia auditada e revisão do ato. `app/colaboradores/services/contas_setores.py:289-306` |
| D-9 | Revisão global conferida sob trava, com incremento e trilha na transação. `app/colaboradores/services/contas_setores.py:28-35,137-156` |
| D-10 | Recusas em linguagem humana e propagação dos erros do banco. `app/colaboradores/services/contas_setores.py:229-277,349-376` |

O encerramento decorrente de uma troca pelo coordenador integra a revisão desse ato. Quando provocado diretamente pela porta legada de ligação, recebe trilha própria dentro da transação de desligamento, sem incremento independente da revisão do quadro. Isso preserva a ordem de travas existente. `app/colaboradores/services/contas_setores.py:333-345`, `app/core/views_supervisao_campo.py:225-241`.

## RED-CERTO

Referências abreviadas para os testes: [nao verificado]

- **Q** — `app/colaboradores/tests/test_contas_setores_quadro.py`
- **E** — `app/colaboradores/tests/test_contas_setores_escritor.py`

Todos os REDs abaixo foram escritos. Execução e mutantes [nao verificado].

| RED | Teste | Trecho normal → mutante a plantar | [nao verificado]
|---|---|---|
| Q1 | `Q:82` | Em `tem_acao`, inserir retorno baseado em `modulos_em_sombra(conta)` antes da leitura `user.get_all_permissions()`. `app/colaboradores/mixins.py:341-353` |
| Q2 | `Q:123,199,367` | Apagar `if origem != concessao.modulo.setor_dono_id`, `if not concessao.modulo.emprestavel` ou `if destino == 'CAMPO'`, separadamente. `app/colaboradores/services/contas_setores.py:239-246` |
| Q3 | `Q:217` | `data_fim__gt=hoje` → `data_fim__gte=hoje`. `app/colaboradores/queries.py:111` |
| Q4 | `Q:241` | Apagar `if cobertura.setor_coberto_id == 'GER' and concessao.modulo_id == 'contas_equipe': continue`. Mutante adicional, `>` → `>=` na escolha do maior nível. `app/colaboradores/queries.py:128-130` |
| Q5 | `Q:255` | Apagar `encerrar_cobertura_da_ligacao(ligacao, ator=ator, agora=agora)`. `app/colaboradores/services/estrutura.py:520` |
| Q6 | `E:441`, `Q:356` | Retirar `or linha.revisao != revisao` da recusa. `app/colaboradores/services/contas_setores.py:144` |
| Q7 | `Q:275` | `niveis = ato.valor_antes['niveis']` → `niveis = fotografia['niveis']`. Separadamente, retirar a conferência da revisão do ato. `app/colaboradores/services/contas_setores.py:298-300` |
| Q8 | `Q:300,217` | Mover `observ.evento(...)` para depois da saída da transação de escrita. Mutante adicional, `estrito=True` → `estrito=False`. `app/colaboradores/services/contas_setores.py:137-156,333-336` |
| Q9 | `Q:345` | Acrescentar `CoberturaSetor.objects.all().delete()` em `voltar_fabrica`. `app/colaboradores/services/contas_setores.py:281-285` |
| Q10 | `E:293` | Apagar a saída `if getattr(connection, 'schema_name', None) == 'public': return None`. Separadamente, apagar a saída quando `travar_nomes() is None`. `app/colaboradores/services/contas_setores.py:30-42` |
| Q11 | `E:314` | Retirar `contaequipe__isnull=False` ou `colaborador__isnull=True`. Mutante adicional, `aceitar_preparacao=False` → `aceitar_preparacao=True` nas portas existentes. `app/colaboradores/services/estrutura.py:416-447` |
| Q12 | `Q:68,82` | Acrescentar `conta.usuario.groups.clear()` ao ato de cobertura. Caso adicional, atribuir uma permissão direta à conta. `app/colaboradores/services/contas_setores.py:349-367` |

## Q2 — Matriz de 54 transições

Sete operações implementadas com `subTest(estado=estado, operacao=operacao)`. `Q:123-197`.

Referências complementares:

- **P** — `app/colaboradores/tests/test_porta_posto_supervisor.py`
- **K** — `app/core/tests/test_chave_contas.py`
- **S** — `app/core/tests/test_supervisao_campo.py`

| Estado | Emprestar | Reemprestar | Cobrir | Encerrar | Trocar | Vagar | Posto | Senha | Fábrica/Desfazer |
|---|---|---|---|---|---|---|---|---|---|
| Próprio | Q:139 | Q:142 | Q:148 | Q:156 | Q:166 | Q:166 | P:81 | K:806 | Q:179 |
| Emprestado | Q:139 | Q:142 | Q:148 | Q:156 | Q:166 | Q:166 | P:81 | K:806 | Q:179 |
| Cobrindo | Q:139 | Q:142 | Q:148 | Q:156 | Q:166 | Q:166 | P:81 | K:806 | Q:179 |
| Vaga | Q:139 | Q:142 | Q:148 | Q:156 | Q:166 | Q:166 | P:81 | E:273 | Q:179 |
| Externa | Q:139 | Q:142 | Q:148 | Q:156 | Q:166 | Q:166 | S:129 | K:806 | Q:179 |
| Superusuária | Q:139 | Q:142 | Q:148 | Q:156 | Q:166 | Q:166 | P:81,95 | K:563 | Q:179 |

As duas colunas complementares remetem às provas existentes de elegibilidade para posto e da chave de credenciais. A equivalência da senha e da condição superusuária durante os novos atos também está testada em `Q:188-194`.

### Mutantes por classe da matriz

| Classe | Defeito literal |
|---|---|
| Emprestar | Apagar a proteção do dono, módulo ou destinatário. `app/colaboradores/services/contas_setores.py:234-246` |
| Reemprestar | Apagar `if origem != concessao.modulo.setor_dono_id`. `app/colaboradores/services/contas_setores.py:241` |
| Cobrir | Apagar as recusas de setor próprio, ligação ausente ou segunda cobertura vigente. Trocar `data_fim <= hoje` por `data_fim < hoje`. `app/colaboradores/services/contas_setores.py:353-363` |
| Encerrar | Apagar `cobertura.save(update_fields=['fim_antecipado'])`. `app/colaboradores/services/contas_setores.py:329` |
| Trocar | Apagar o encerramento da cobertura ou a gravação do fim da ligação. `app/colaboradores/services/estrutura.py:520-522` |
| Vagar | Suprimir a recusa de quem tem postos ou inserir `conta.usuario.set_unusable_password()` seguido de gravação. `app/colaboradores/services/estrutura.py:489-492`, `app/colaboradores/services/contas_setores.py:200-226` |
| Posto | Eliminar a exigência de conta válida ligada à pessoa. `app/colaboradores/services/estrutura.py:348-375` |
| Senha | Suprimir a proteção de superusuário na porta de senha do Admin. `app/core/admin.py:187-192` |
| Fábrica/Desfazer | Apagar a conferência da revisão anterior ou restaurar titulares junto aos níveis. `app/colaboradores/services/contas_setores.py:281-306` |

## Vizinhos

- Registro dos dois escritores atualizado em `app/core/portas.py:88,472-473`.
- O diagrama possui uma lista nominal de portas canônicas. Cabe ao Code avaliar a inclusão do coordenador e regenerar as respectivas projeções. `app/core/management/commands/gerar_diagrama.py:45-55`, `app/docs/MAPA.md:12`, `app/docs/ARQUITETURA.mmd:160`.
- A trava antiga de `Colaborador` no Admin public requer acerto fora dos arquivos autorizados neste lote. `app/core/credenciais.py:77-78`.
- A fonte operacional permanece em `tem_acao`. `app/colaboradores/mixins.py:341-353`.

## Conferência pendente

- Q10 prova a ausência das duas tabelas novas de reserva. Admin com ausência de todas as tabelas do cliente permanece [nao verificado]. `E:293`.
- Resultado dos REDs, mutantes, suite, concorrência em banco e igualdade efetiva dos 33 direitos [nao verificado]. [nao verificado]
- Verificação estática realizada com `ast.parse` e `git diff --check`. Certificação fica para o Code e o opus.

LEI-AKITA: origem=app/colaboradores/services/contas_setores.py, testemunha=ConcessaoModulo, CoberturaSetor e RevisaoContas, RED=Q1 a Q12, quem-mais-le=a tela em sombra e as quatro portas de nome, juizes novos=0, padrao=Parallel Change.

## 28/12 16:16 · sessao be296c381a12 · ESCOPO-POR-BASE · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 2 | commit a56fa876ff69b6c2e972c03c5bb3265b6783af4a | proximo: RED, mutante e suite | onde: app/core/tests/test_chave_contas.py:594

1. **Cliente:** as três chamadas preservam a ordem colaborador → conta. `app/core/admin.py:140,187`, `app/core/views_usuarios.py:91-92`.
   - A configuração separa as rotas do cliente das rotas públicas. `app/config/settings/saas.py:67-78`.
   - Nenhuma chamada direta na API, comando ou cron foi encontrada. Esquema efetivo em produção [nao verificado].

2. **Painel Hasner:** salvar dados comuns e trocar senha passam pela trava da conta, dispensando a tabela ausente. Nenhuma outra leitura obrigatória de tabela do cliente identificada nesses POSTs. `app/core/admin.py:137-174`, `app/core/credenciais.py:77-80`.
   - Na renderização, existe leitura de pautas protegida por tratamento de exceção. `app/pautas/context_processors.py:25-33`.

3. **Fila — dono: admin Hasner.**
   - Excluir conta, inclusive em lote. A relação que provoca acesso à tabela ausente existe desde a migration inicial. `app/colaboradores/migrations/0001_initial.py:78`. As exclusões estão em transação atômica. `app/core/admin.py:176-191`.
   - Promover a superusuário. Grava a conta e tenta observar a credencial em tabela exclusiva do cliente. A exceção desfaz a promoção inteira. `app/core/admin.py:153-174`, `app/api/credencial.py:81-94`, `app/config/settings/saas.py:34-50`.
   - Ocorrência anterior à chave e origem histórica do caminho de promoção [nao verificado].

4. **Poder:** a volta antecipada preserva as verificações de privilégios e as travas das contas. Nenhuma concessão indevida identificada. `app/core/admin.py:117-191`, `app/core/views_usuarios.py:87-98`.

5. **Teste:** RED correto por inspeção. Renomeia fisicamente a tabela, exige resposta 302, trava SQL da conta e valores gravados, com rollback do DDL. `app/core/tests/test_chave_contas.py:594-612`.

Identidade Git da cópia, execução do teste e comportamento em produção [nao verificado]. [nao verificado]

## 28/12 16:15 · sessao e257b8061248 · ESCOPO-POR-BASE · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 8 | proximo: abrir construtor na vez prevista | onde: app/docs/CORTES.md:3149

**DIVERGENCIA:** nenhuma incompatibilidade literal encontrada com as regras vivas consultadas (CLAUDE.md:8-76; app/docs/CORTES.md:3140-3157).

**OBSERVACAO**

1. A separacao de Atividades, se estourar o teto somado, esta autorizada pelo x_1. Atalho e botao devem acompanhar essa segunda fatia (app/docs/LEIS-UI.md:40).
2. Explicitar no plano a volta intermediaria antes do verificador, o recibo APROVA-DIFF junto ao APROVADO e o brief curto com as perguntas de entrada registradas (CLAUDE.md:150-154; app/docs/CORTES.md:3149).
3. Manter as provas herdadas: POST recusado, conta comum com 404 e conferencia dos 33 direitos por conta antes e depois do pouso. A soma de ganhos e perdas sozinha nao substitui essas provas (app/docs/CORTES.md:2897,3151).
4. Atividades cabe no leitor existente. Ele ja carrega a conta e resolve a pessoa pelo instante. Preservar a exclusao de login dos atos e efeitos da Gestao de campo, inclusive no PDF (app/core/atos_de_gestao.py:512-574,623-643).
5. As tres pilulas fecham: integral, comum com setor, comum sem setor. Sao grupos exclusivos que cobrem toda a equipe ativa. Sem registro cruza os tres pelo ultimo acesso (app/core/views_contas_setores.py:44-50,105-113).
6. Os nove pares fecham. F = Faz ou Em parte, V = Ve, N = Nada. Continua fazendo FF; passa a ver FV; continua vendo VV; deixa de aparecer FN/VN; comeca a ter NF/NV/VF; linha discreta NN. Cada par aparece uma vez (app/core/views_contas_setores.py:53-97).
7. O caso de origem fecha na matriz de teste existente: 13 fazem hoje; depois 4 fazem, 5 veem e 5 desaparecem. Ganha 1 e perde 9. Em parte deve conservar sua marca, inclusive quando passar a Faz (app/core/tests/test_contas_setores_sombra.py:23-38; app/core/views_contas_setores.py:85-95).
8. Aplicar a excecao de Gerencia somente a conta expressamente indicada. Preservar os numeros JSP/JDP e as excecoes de nomes reservados, sem renomear contas antes da virada (app/docs/CORTES.md:3164-3168; app/core/regra_contas_setores.py:3).

**NAO VERIFICADO:** total real de 27 contas, distribuicao das pilulas, direitos reais do caso de origem, soma de ganhos e perdas em producao, estado da fila e registro do x_1 na main [nao verificado].

## 28/12 16:09 · sessao a3cfc8246be7 · ESCOPO-POR-BASE · construtor · origem=Code

[resposta retida: senha_atribuida -- nao se publica credencial nem caminho de segredo]

## 28/12 16:07 · sessao b3fd68482093 · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

RESUMO: verde | produto 95 de 95, teste 220 de 220 | proximo: Code executar RED-CERTO e mutantes | onde: app/ponto/motor_calculo_v2.py:2038

Construção entregue na cópia, sem commit. Contagem por linhas adicionadas, incluindo o teste novo. Foram removidas 39 linhas de produto e 64 de testes. A análise sintática dos 12 arquivos passou. Suíte, REDs e mutantes aguardam certificação pelo Code. [nao verificado]

## Decisões implementadas

| Decisão | Implementação | Onde |
|---|---|---|
| P1 | Entrada e saída compartilham o mesmo predicado de alcance. | `app/ponto/motor_calculo_v2.py:2033` |
| P2 | A porta única registra também o início da base da HE. | `app/ponto/motor_calculo_v2.py:2067` |
| P3 | O ganho líquido recuperado é transferido dos minutos fora da janela para o trabalhado, conservando o insumo do teto. | `app/ponto/motor_calculo_v2.py:2088` |
| P4 | Os gatilhos de pausa de 360 e 240 minutos continuam lendo a duração anterior à recuperação. | `app/ponto/motor_calculo_v2.py:3243`, `3711` |
| P5 | A geometria recebida do juiz permanece a autoridade. | `app/ponto/motor_calculo_v2.py:1049` |
| P6 | Autorização, janela desligada e piso continuam passando pelas guardas existentes. | `app/ponto/motor_calculo_v2.py:1619`, `1962` |

**Uma precisão no caso de origem.** Entre 18:52 e 19:00 são recuperados oito minutos trabalhados. O adicional noturno permanece igual porque a faixa começa às 22:00. O RED complementar com entrada às 22:52 cobra oito minutos adicionais de noturno. `app/ponto/motor_calculo_v2.py:82`; `app/ponto/tests/test_entrada_antes_do_marco.py:41`.

## REDs e mutantes para o Code

Valores em minutos, deduzidos estaticamente da BASE e da regra. Execução [nao verificado].

Os testes abaixo pertencem a `app/ponto/tests/test_entrada_antes_do_marco.py`.

| RED | BASE esperada | Regra esperada | Mutante a aplicar no produto |
|---|---|---|---|
| Duas pontas, linha 41 | 721 trabalhados | 729, base 720 | Trocar `e, fe = entrada, 0.0` por `e, fe = e_he, fe`, motor:2063 |
| Entrada dentro da faixa noturna, linha 41 | 361 noturnos | 369 noturnos | Entregar `e` em vez de `_e_real` ao escritor do noturno, motor:3278 e 3738 |
| 23:00–05:00, linha 82 | 330 trabalhados, 30 fora | 360 trabalhados, zero fora, base 330, desconto zero | Restaurar a condição `s_he == s` para apagar a base explícita, motor:2083 |
| Gatilho da pausa, linha 95 | 360 ou 240, desconto zero | 368 ou 248, desconto zero | Somar `(e - _e_real).total_seconds()/60` à duração examinada pelos gatilhos, motor:3243 e 3711 |
| Pausa que cruza o marco, linha 106 | 460 trabalhados, 20 de pausa | 470 trabalhados, 30 de pausa factual, base 460 | Trocar o recorte anterior por `intervalos = _itv_real`, motor:3237 e 3706 |
| Duas jornadas, linha 150 | Outro par com 270 trabalhados e 30 de pausa na releitura | O mesmo resultado | Restaurar `com_cauda = any(getattr(p, 'saida_da_base_da_he', None) is not None for p, _ft in _ps)`, calculador/periodo.py:622 |
| Par inteiro antes do marco, linha 162 | Zero trabalhado, 90 fora | 60 trabalhados, 30 fora, teto 570 | Remover a transferência de minutos fora da janela, motor:2097 |
| Split da HE, linha 171 | 361 trabalhados, HE noturna 60 | 391 trabalhados, HE noturna 60 | Trocar `_e_ponta` por `e`, calculador/alimentacao.py:136 |

A prova auxiliar da base nos segmentos e na releitura está na linha 68. Seu mutante deve trocar a entrada financeira por `e` na leitura da base, em `app/ponto/calculador/alimentacao.py:49` ou `app/ponto/calculador/periodo.py:784`.

As guardas de diurno, Partido, Plantão, Intermitente, folga, autorização, janela desligada e piso estão no teste da linha 117. Devem passar na BASE e na cura. A retirada dos termos do predicado compartilhado é o mutante de alcance, motor:2033. [nao verificado]

## Testes acertados [nao verificado]

| Teste | Antes → depois | Conta | [nao verificado]
|---|---|---|
| `test_janela_he_saida.py:90` | 666 → 675 | +9 de entrada |
| `test_janela_he_saida.py:103` | 660 → 669 | +9 de entrada |
| `test_noturno_v4_janela_dia_do_turno.py:85` | 720 → 725 | +5 de entrada |
| `test_noturno_v4_janela_dia_do_turno.py:107` | 746 → 748 | +2 de entrada |
| `test_ramo2b_c2h_saida.py:256` | 780 → 790 | +20 de entrada −10 de pausa. Base 700 e indenizada 40 |
| `test_ramo2b_c2u_escopo.py:42` | 320 → 340 | +20 de entrada, pausa zero |
| `test_ramo2b_c2u_escopo.py:43` | 720 → 730 | +20 de entrada −10 de pausa |
| `test_ramo2b_turno_que_cruza.py:112` | 710 → 720 | +10 de entrada |
| `test_ramo2b_turno_que_cruza.py:121` | 746 → 748 | +2 de entrada |
| `test_ramo2b_turno_que_cruza.py:301` | 1.041 → 1.043 | 748 + 295 minutos |
| `test_o280_bateria_da_lei.py:5042` | 0 → 60 | Par factual recuperado, base vazia, 30 fora |

No último caso, a releitura passa a julgar o par anteriormente recusado pelo contador de invertidos. O teto esperado é 570, conforme x_4, e a guarda do par diurno invertido continua coberta. `app/ponto/tests/test_o280_bateria_da_lei.py:5042`; `app/ponto/tests/test_entrada_antes_do_marco.py:144`.

Os dois testes de contrato foram adaptados à sexta posição da janela. `test_ramo2b_c2_base_da_he.py:492`; `test_ramo2b_c2x_janela.py:42`. [nao verificado]

## Recorte dos anexos

- **x_3:** a abertura da pausa pela duração recuperada ficou de fora. Os dois motores calculam primeiro a duração financeira anterior, conforme P4. `app/ponto/motor_calculo_v2.py:3243`, `3711`.
- **x_4:** ficaram guardados os casos de fechamento acima do teto, da última competência e o A6 pinado. `test_h_portao_teto_do_dia.py:32`; `test_ultimo_dia_da_competencia.py:289`; `test_o280_bateria_da_lei.py:2291`.
- **x_6:** o split foi provado com HE efetiva de 60 minutos sobre base de 360. Os cinco casos antigos de entrada muito antecipada com pausa ficaram fora da bateria nova. Quatro deles descontavam pausa após ultrapassar o gatilho pela entrada recuperada, comportamento incompatível com P4. O pareamento desses casos na BASE permanece [nao verificado].

## Quem mais lê

- O calculador recebe a entrada financeira e o recorte da pausa pela mesma função. `app/ponto/calculador/alimentacao.py:42`, `193`; `app/ponto/calculador/periodo.py:783`.
- O teto da pontualidade conserva a soma de trabalhado e minutos fora. `app/ponto/motor_calculo_v2.py:1414`.
- A dobra e o banco semanal leem a base da HE. `app/ponto/motor_calculo_v2.py:2109`, `3808`.
- A folha lê as rubricas do período e a base da HE na conferência da exportação. `app/ponto/services/dia_pago.py:189`; `app/folha/porta_export.py:357`.

**Pendências de certificação:** motivo dos REDs, morte dos mutantes, suíte inteira, medida na sombra, zero piora, zero mudança em turno que não cruza e leitura às cegas dos 30 dias. [nao verificado] [nao verificado]

## 28/12 16:06 · sessao 501c110e4a87 · ESCOPO-POR-BASE · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 5 | proximo: abrir construtor em copia | onde: app/docs/CORTES.md:2894

DIVERGENCIA: nenhuma.

OBSERVACAO 1: O comboio seguinte e a cura condicional respeitam o aval literal. Resolver o conflito em cópia respeita `.claude/skills/raias-e-pouso/SKILL.md:41-45` e `x_1_aval.txt:1`.

OBSERVACAO 2: A cura na origem é coerente com a separação dos schemas e o padrão existente (`app/config/settings/saas.py:22-37`, `app/core/context_processors.py:16`). Valem os tetos de 5 linhas de produto e 35 de teste do `x_4_o_pedido_da_cura.md:5`.

OBSERVACAO 3: Antes da releitura, cumprir a volta intermediária. Antes do opus final, exigir os mutantes verdes e a suíte certificada (`CLAUDE.md:150-154`, `app/docs/CORTES.md:921`).

OBSERVACAO 4: O laudo final deve trazer também APROVA-DIFF. Conferir a árvore arquivo a arquivo antes do commit e usar `bin/deploy.sh --sem-migrate` (`app/docs/CORTES.md:2894`, `.claude/skills/raias-e-pouso/SKILL.md:18-19,41-47`).

OBSERVACAO 5: O aval autoriza os achados na lista, preservados os portões de lei e `!`. A virada permanece condicionada à entrega da competência nas três empresas e ao aval expresso (`x_1_aval.txt:1`, `app/docs/CORTES.md:2893`).

NAO VERIFICADO: A cópia não contém a implementação candidata da trava descrita em x_4. O hash da chave, o conflito de import, os testes anteriores e os números de produção ficam [nao verificado]. [nao verificado]

NAO VERIFICADO: O registro do novo aval nos documentos vivos [nao verificado].

## 28/12 16:06 · sessao 29a47ddca404 · CENTRAL-DE-ACAO-LISTA-F4 · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 5 | proximo: concluir as provas antes do pouso | onde: app/docs/CORTES.md:2871

DIVERGENCIA — Nenhuma encontrada no escopo conferido (CLAUDE.md:31, app/docs/CORTES.md:2873).

OBSERVACAO 1 — O patch acrescenta 11 linhas, sendo duas em branco, e retira quatro. A finalidade autorizada permanece respeitada (x_1, x_4, app/ponto/services/gestao_he.py:459).

OBSERVACAO 2 — A conta mantém uma única implementação. O relógio dispensa o endereço e a Central continua recebendo os links (app/chamados/services/resolver.py:70, app/ponto/services/gestao_he.py:459).

OBSERVACAO 3 — Suite e bateria compartilhadas são permitidas. Registrar cada pouso e os minutos da bateria no RELATO (app/docs/CORTES.md:3124 e 3129).

OBSERVACAO 4 — Conferir também o APROVA-DIFF, a volta intermediária e o verificador exigidos (app/docs/CORTES.md:2871, CLAUDE.md:150-153).

OBSERVACAO 5 — O encerramento exige três voltas consecutivas do relógio sem falha (app/docs/CORTES.md:2874).

NAO VERIFICADO — Registro local do novo aval e da pergunta, comparação das 60 mil entradas, junção sem conflito e resultados das provas previstas [nao verificado].

## 28/12 16:03 · sessao c272d392b190 · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: verde | produto 30 de 30, teste 80 de 80 | proximo: Code executar REDs, mutantes e suite | onde: app/chamados/views_resolver.py:538

### Entrega

- **F5-50 — Conversa.** A abertura devolve o texto integral e o recibo assinado. A leitura confirmada usa exclusivamente os IDs do recibo e o escritor `nota.marcar_lidas`. O aviso depende de carimbos efetivamente novos. `app/chamados/views_resolver.py:538`, `app/chamados/services/resolver_caso.py:305`
- A gaveta envia o recibo após inserir a conversa. Se a entrega falhar, conserva o texto e exibe «Conversa aberta.». `app/templates/chamados/partials/_js_resolver.html:609`, `app/templates/chamados/partials/_js_resolver.html:660`
- **F5-51 — Conferência.** A origem Resolver exige os três campos de identificação e passa pelo escritor existente. O fio antigo conserva sua condição de entrada. `app/chamados/views.py:1473`, `app/chamados/services/validacao.py:1181`
- **Trava.** Transação explícita envolvendo a aquisição da trava e a consulta do followup. `app/chamados/services/fio.py:1094`

### RED-CERTO

Mutantes propostos para o certificador, com execução pendente.

| RED | Defeito que deve detectar | Mutante proposto |
|---|---|---|
| R6 — `app/chamados/tests/test_resolver_conversa.py:173` | Perder a primeira resposta retira o destaque da Central. | Em `resolver_caso.py:309`, carimbar os IDs de `mensagens` quando `recibo` for `None`. |
| R2/R4 — `app/chamados/tests/test_resolver_conversa.py:61,123` | Carimbar mensagem alheia ou chegada depois da captura. | Em `resolver_caso.py:309`, substituir os IDs do recibo por todos os IDs atuais do chamado. |
| R4 — `app/chamados/tests/test_resolver_conversa.py:123` | Repetição gera novo aviso ou recarimbo. | Em `views_resolver.py:556`, trocar por `if lidas or recibo:`. Para o recarimbo, retirar o filtro de leitura nula em `nota.py:138`. |
| Identidade — `app/chamados/tests/test_resolver_conversa.py:146` | Aceitar recibo alheio ou adulterado. | Em `views_resolver.py:545`, dispensar a comparação de identidade para recibos. Em `views_resolver.py:542`, decodificar a carga sem verificar assinatura. |
| Cliente — `app/tenants/test_isolamento.py:89` | Aceitar recibo de outro schema. | Em `views_resolver.py:545`, excluir o schema da comparação. |
| P6 — `app/chamados/tests/test_resolver_mais_portas.py:159` | Conferência forjada sem identificação carimba outra pergunta. | Em `views.py:1473`, restaurar `confirmacao = None`. |
| Navegador — `app/chamados/tests/test_resolver_conversa.py:213` | Exibir texto sem confirmar a leitura ou apresentar erro quando o recibo se perde. | Suprimir o envio em `_js_resolver.html:661` ou retirar a condição `aviso.reciboPerdido` em `_js_resolver.html:609`. |

### Testes acertados [nao verificado]

- **R2, R4 e R6** agora exercitam os dois pedidos, preservando as verificações de alcance, idempotência, aviso e fila da Central. `app/chamados/tests/test_resolver_conversa.py:61,123,173`
- **R9** passa a exigir ausência de carimbo inclusive dentro da renderização, mantendo as verificações após a falha. `app/chamados/tests/test_resolver_conversa.py:200`

### Leitores e escritores

- Gaveta — `app/templates/chamados/partials/_js_resolver.html:468`
- Central — `app/chamados/services/painel.py:364`
- Tabela pronta — `app/chamados/services/lista_resolver_lavrada.py:326`
- Escritores únicos — `app/chamados/services/nota.py:132` e `app/chamados/services/validacao.py:1132`

Juízes novos: **0**.

### Conferência

Sintaxe Python e JavaScript conferida. Diff entregue na cópia, com HEAD na base informada.

A execução dos REDs, dos mutantes, do Chromium, da suite e a validação da trava em banco permanecem **[nao verificado]**, conforme o rito de certificação externa. [nao verificado]

## 28/12 16:01 · sessao d6b2d45e289c · ESCOPO-POR-BASE · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 4 | proximo: aguardar resposta sobre o terceiro caso | onde: CLAUDE.md:277-283 [nao verificado]

OBSERVAÇÃO 1 — O pouso próprio respeita a regra de exclusão do comboio por conflito de merge. (.claude/skills/raias-e-pouso/SKILL.md:45)
OBSERVAÇÃO 2 — Os dois casos estão expressamente dispensados pelo aval. O terceiro permanece sujeito ao PRINCÍPIO e ao teto de voltas. (x_1_aval.txt:1, CLAUDE.md:166-174,277-283)
OBSERVAÇÃO 3 — Se autorizada nova cura, são devidos RED, defeitos plantados, nova verificação e leitura final com APROVA-DIFF da árvore que pousará. (app/docs/CORTES.md:2894)
OBSERVAÇÃO 4 — A espera estaciona somente a chave. O miolo e a fila independente continuam, preservada a condição da virada. (CLAUDE.md:191, app/docs/CORTES.md:2893-2895)

NAO VERIFICADO — O aval novo e a terceira pergunta ainda não aparecem na cópia. A parada anterior consta em app/docs/RELATO.md:4.
NAO VERIFICADO — A configuração confirma que colaboradores pertence aos clientes (app/config/settings/saas.py:22-37). A falha da nova trava e a medição em produção não foram verificadas.
NAO VERIFICADO — A junção corrigida, a inclusão dos dois casos no BACKLOG e os portões do futuro pouso. A prova r_chave11b consta como verde no registro anterior (app/docs/RELATO.md:27223).

## 28/12 15:58 · sessao 22f501836248 · ESCOPO-POR-BASE · verificador · origem=Code

RESUMO: vermelho | divergencias 1 | observacoes 5 | proximo: aguardar autorizacao da nova volta | onde: CLAUDE.md:277-281

**DIVERGENCIA**
- Item 3. O aval diz «Sobe como esta». Preparar a cura mediante escrita das 5/20 linhas abre outra volta com o teto esgotado. A LEI-AKITA 6 não amplia o escopo literal. Correção mínima: antes da resposta, somente investigar e desenhar a cura. Construir após autorização. (x_1_aval.txt:1; CLAUDE.md:25-32,277-281; app/docs/RELATO.md:27233)

**OBSERVACAO**
- O pouso próprio resolve a divergência anterior. Conflito de merge fica fora do comboio. (.claude/skills/raias-e-pouso/SKILL.md:41-45)
- Os dois casos podem ir ao BACKLOG sem bloquear, por aceite literal. (x_1_aval.txt:1; app/docs/BACKLOG.md:2950)
- O terceiro caso fica fora desse aceite. A separação das tabelas por schema sustenta o risco descrito. (app/config/settings/saas.py:22-38; app/config/urls_public.py:7)
- Permanecem obrigatórios RED primeiro, mutante, censo, APROVA-DIFF, `cmp` e deploy no mesmo ato. (CLAUDE.md:22-24,177-178; app/docs/CORTES.md:2896; .claude/skills/raias-e-pouso/SKILL.md:41-49)
- Cada pouso deve contar novamente as contas com perfil Supervisor de Posto. A virada continua condicionada à entrega da competência e ao aceite. (app/docs/CORTES.md:3020,2895)

**NAO VERIFICADO**
- Registro do novo aval e da terceira pergunta, conteúdo do commit 7de94606e, conflito efetivo, reprodução do terceiro erro e números de produção. [nao verificado]

## 28/12 15:57 · sessao 63c401b58428 · TXT-RESCISAO-DOMINIO · leitura · origem=Code

RESUMO: cabe | produto 50, teste 145 | perguntas de lei: 0 | onde: app/folha/services/rescisao_txt.py:40,119

1. **Empresa trocada.** Na montagem, recusar quando o mês e o ano gravados no `DiaPago` divergirem da competência calculada pelo corte vigente. Isso pega os dias 21–27/12 anteriormente lavrados em dezembro e agora alcançados por janeiro, independentemente do nome da empresa. `app/folha/services/rescisao_txt.py:115-129` · `app/ponto/janelas.py:22-45`

   - `DiaPago` e `FechamentoMensal` guardam pessoa e competência, sem empresa histórica. `app/ponto/models.py:320-328,410-415`
   - A marca externa guarda empresa e competência. O participante do mensal identifica também a pessoa. Somente este último comprova individualmente a inclusão no arquivo. `app/folha/models.py:78-102,248-258`
   - A divergência de competência demonstra risco de duplicação. A recusa alcançará também contas antigas ainda não pagas. Não detectará uma origem apagada por relavratura. `app/ponto/services/dia_pago.py:379-381` Incidência [nao verificado].

2. **Folga trabalhada.** A ciência posterior pode deixar indevidamente `horas_folga_trabalhada`, `horas_noturnas`, `horas_intra_indenizada` e dobra nas rubricas HE100. A comparação atual cobre somente HE. `app/ponto/motor_calculo_v2.py:1698-1734` · `app/ponto/services/dia_pago.py:225-263` · `app/folha/services/rescisao_txt.py:38,57-64`

   Acrescentar recusa por ciência administrativa posterior à lavra monetária quando houver parcela suscetível. Preservar ciência sem dinheiro e recusa automática de ponta pequena, que deliberadamente dispensa relavratura. `app/ponto/portas/he.py:217-250,327-342`

   Comparar novamente todos os campos exigiria derivar a conta, contrariando a L-095. `app/docs/LEIS.md:115`

   A guarda temporal pode recusar ciência inicial sem efeito monetário. Essa população é [nao verificado]. Os **169 dias, 81 pessoas e 7 desligados** de x_4 tinham conta já refeita e devem passar quando comprovada a lavra posterior. Uma recusa indiscriminada por ciência mais HE positiva os atingiria. `x_4_as_medidas.txt:6-7`

3. **Retrato com HE antiga.** `evento_origem` identifica o ato, `versao_motor` identifica a régua, `detalhe` explica parcelas e `lavrado_em` identifica a última escrita. A hora original da conta monetária não tem campo próprio. `app/ponto/models.py:310-322,379-385`

   O retrato conserva dinheiro e atualiza o carimbo. A apuração de furo também atualiza o carimbo, inclusive preservando a origem anterior. `app/ponto/services/dia_pago.py:552-568,604-611,738-750`

   Há uma testemunha aproveitável nas reproduções sequenciais: a linha `TIPO_AJUSTE` da mesma competência, criada junto com todos os dias pela lavra. Se conservar a origem e o carimbo do motor, permite recuperar a referência temporal da lavra conjunta. O retrato pode também tocar esse ajuste, portanto a prova deixa de valer quando ele próprio vira retrato. `app/ponto/services/dia_pago.py:367-382,573-615`

   Usar essa prova quando íntegra. Recusar autorização posterior à conta comprovada ou cuja conta não possa ser comprovada, ainda que exista HE positiva. Retratos sem decisão continuam elegíveis. Retratos bons com decisão e prova perdida serão recusados conservadoramente, quantidade [nao verificado].

4. **Frases da tela.** Moram em `_MOTIVOS`, com apresentação da data por `_detalhes`. `app/folha/views_rescisao.py:75-114`

   - “A conta deste dia pertence a outra competência. Confira se já foi paga antes de gerar.”
   - “A decisão mudou depois da conta do dia. Refaça a conta e confira novamente.”
   - “Não foi possível comprovar que a conta inclui a autorização. Confira o acerto antes de gerar.”

5. **Tamanho estimado** [nao verificado].

   | Caso | Produto | Teste | [nao verificado]
   |---|---:|---:|
   | 1 | 9 | 45 |
   | 2 | 15 | 40 |
   | 3, incluindo a prova compartilhada com 2 | 26 | 60 |
   | **Total** | **50** | **145** |

   Cabe em 70/170 com a recusa conservadora. Uma distinção completa dos retratos legados sem prova exigiria informação hoje ausente. Registrar futuramente a revisão consumida pelo motor no JSON existente dispensaria migration, mas exigiria alterar `ponto/`, vedado pelo corte da rescisão. `app/docs/CORTES.md:2214`

6. **REDs e guardas.**

   - **1 — Renomeação:** marca externa ou mensal legado, corte alterado, dia gravado na competência anterior. **Homônimos:** mesma reprodução, sem associação pelo nome. **Cadastro:** troca direta sem histórico. Todos exigem recusa e linhas vazias. Guarda com competência coerente continua gerando. `app/colaboradores/tests/test_empresa_corte_com_arquivo.py:79-102` · `app/folha/tests/test_rescisao_txt.py:396-412`
   - **2 — Folga:** autorização, lavra com folga/noturno/intra positivos e HE zerada, ciência, falha na relavratura. Exigir recusa. Relavratura bem-sucedida e ciência sem parcela indevida continuam passando. `app/folha/tests/test_rescisao_gaveta_he.py:56-84`
   - **3 — Retrato:** HE legítima antiga de 60 minutos, autorização posterior de 30, falha na relavratura e retrato com carimbo novo. Exigir recusa, inclusive após toque de furo. Guarda com autorização anterior à lavra comprovada e retrato posterior continua passando. `app/folha/tests/test_rescisao_txt.py:431-471` · `app/ponto/services/dia_pago.py:738-750`

7. **Leitores e lei viva.** A alteração fica na montagem. O veredito incorpora as recusas, a fotografia as registra, a emissão impede a geração e a gaveta apresenta o motivo. `app/folha/services/rescisao_veredito.py:72-99,213-222` · `app/folha/services/rescisao_emissao.py:62-85` · `app/folha/views_rescisao.py:151-172`

   A guarda administrativa por nome permanece como limitação registrada. `app/colaboradores/services/estrutura.py:34-56` Os bloqueios 2 e 4 de x_3 ficam na lista, conforme x_1.

   A recusa na montagem respeita a autoridade do gravado, a L-095, a separação estrutural da L-099 e o escopo literal do aval. Zero juiz novo. `CLAUDE.md:11-29,179-184` · `app/docs/LEIS.md:115,124` · `app/docs/CORTES.md:2214-2216`

   **Portão:** medir os 172 desligados, inclusive os 38 pendentes, conforme `x_1_aval.txt:1`. REDs, contagem efetiva do diff e hash independente [nao verificado].

## 28/12 15:56 · sessao 49eaebe13c8b · - · - · origem=Ronald (tmux)

**Caso 2.** A troca para ciência zera o par de folga comum com escala certa quando a janela se aplica. O dinheiro antigo pode sobreviver em `horas_folga_trabalhada`, `horas_noturnas`, `horas_intra_indenizada` e nas HE de feriado/dobra. A comparação atual só alcança campo `horas_extras_*`. `app/ponto/motor_calculo_v2.py:1698-1734`; `app/ponto/services/dia_pago.py:225-263`; `app/folha/services/rescisao_txt.py:38,54-64`.

- Usar a decisão vigente do admin e sua data de atualização, verificando a proveniência da conta monetária. `lavrado_em` sozinho é insuficiente porque retrato e apuração do furo atualizam esse carimbo. `app/ponto/models.py:1368-1369`; `app/ponto/services/dia_pago.py:552-611,738-750`.
- Excluir ciência automática da recusa por anterioridade. Ela deliberadamente não relavra e não sobrescreve autorizações. Ciência inicial do admin também pode conservar dinheiro legítimo, cuja ocorrência não está medida. `app/ponto/portas/he.py:327-342`; `app/ponto/models.py:1337-1339`.
- X4 traz 169 dias, 81 pessoas, 7 desligadas com negativa, HE gravada e conta já refeita. Esses seriam falsos positivos de uma recusa indiscriminada. A quantidade que uma comparação temporal estrita recusaria indevidamente é [nao verificado].
- Recalcular para conferir cada campo viola a autoridade diária lavrada e exigiria reproduzir a distinção da folga e da dobra. `app/docs/LEIS.md:115`; `app/docs/CORTES.md:2214`; `CLAUDE.md:14-16`.
- RED na cena existente, trocando o par normal por `ft_certa`, com HE zero e FT/noturno/intra positivos. A decisão vira ciência, a relavra falha, a gaveta recusa e nenhum TXT nasce. Guardas depois da relavra e ciência inicial sem parcela suscetível. `app/folha/tests/test_rescisao_gaveta_he.py:56-84`.

Estimativa de 10–14 linhas de produto e 28–38 de teste, compartilhando a verificação de proveniência com o caso 3. [nao verificado] [nao verificado]

_8031 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
