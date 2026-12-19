# CODEX-ESTADO

> Ultima resposta processada: **18/12/2026 22:47** · publicado em **18/12/2026 22:46** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 18/12 22:47 · sessao e4237ef47e96 · PREVISTO-ZERADO-SEM-GUARDA · leitura · origem=Code

RESUMO: reduzir | proximo: obter ! para reduzir o PRONTO aos dois invalidadores e registrar os riscos residuais | onde: app/ponto/services/fechamento.py:2071

**DECISÃO DO LAÇO — REDUZIR ESCOPO.** A cura do dano medido cabe nos dois invalidadores. A garantia concorrente de todos os escritores ainda exige um protocolo cuja segurança a c15 não demonstrou. Proponho reduzir mediante corte literal do Ronald, pois o PRONTO vigente continua exigindo proteção integral do mensal guardado. `app/docs/BACKLOG.md:1533`, `CLAUDE.md:162-170`, `CLAUDE.md:233-238`

## 1. Causa das falhas

O mecanismo principal é a **retenção das travas entre atos do mesmo TestCase**.

Na c15, criar um vínculo já chama `invalidar_previsto`, que adquire Colaborador antes mesmo de verificar se existe mensal candidato. A aquisição fica registrada na fila de `on_commit` da transação exterior. Quando um ato posterior pede Empresa, o helper exige que ela tenha sido registrada antes do primeiro Colaborador daquela transação. `app/escala/signals.py:138-150`, `app/ponto/services/fechamento.py:2076-2085`, `app/ponto/services/fechamento.py:2409-2420`, `app/chamados/services/trava_do_colaborador.py:32-80`, `app/folha/export.py:624-665`

Isso explica tanto a mensagem de Empresa ausente quanto a de Empresa travada depois do dono. A exigência considera todos os donos registrados na transação, inclusive aqueles de atos anteriores. `app/folha/export.py:653-665`

| Porta | Chamador de produção já segura Colaborador? |
|---|---|
| `executar_vinculo` | Nenhum identificado entre tela, régua, Haiku, chamado e comando de cura de fase. O executor abre seu atomic e pede a trava na entrada. `app/colaboradores/services/vinculo.py:196-208`, `app/colaboradores/views.py:427`, `app/escala/regua_defesa.py:314`, `app/colaboradores/services/troca_pelo_chat.py:75`, `app/ponto/management/commands/censo_fase_12x36.py:426` |
| `aplicar_marca` | Na execução normal do comando, nenhum dono anterior identificado. Cada segmento possui sua própria transação. `app/colaboradores/management/commands/marcar_feriado_do_posto.py:103-124`, `app/colaboradores/services/feriado_do_posto.py:324-378` |
| `previa_da_marca` | **Sim, entre segmentos da própria prévia.** O atomic exterior conserva as travas até desfazer a simulação. Uma segunda Empresa pode provocar a exceção mesmo fora de TestCase. A prévia está restrita à sombra. `app/colaboradores/services/feriado_do_posto.py:394-430` |
| Plano de folgas | Nenhum identificado. A aquisição começa em `_travar_correcao`. `app/escala/views_plano_folgas.py:115-125`, `app/escala/views_plano_folgas.py:157`, `app/escala/views_plano_folgas.py:217` |
| `marcar_trabalha_em_feriado` | Sim, quando chamada por `aplicar_marca`, mas nesse caminho Empresa já antecede Colaborador. O comando administrativo chama diretamente. `app/colaboradores/services/feriado_do_posto.py:369-375`, `app/colaboradores/management/commands/sincronizar_feriado_admin.py:69-73` |
| Posto | Nenhum identificado na entrada pela tela ou pelo backfill. A aquisição começa dentro do serviço. `app/colaboradores/views.py:929`, `app/colaboradores/management/commands/backfill_municipio_posto.py:93`, `app/colaboradores/services/estrutura.py:65` |
| Transferência | A view começa a aquisição. O serviço `salvar_inteiro` recebe Colaborador já travado, com origem e destino adquiridos anteriormente pela view. O decorator apenas consulta. `app/colaboradores/mixins.py:292-313`, `app/colaboradores/views.py:1511-1535`, `app/colaboradores/services/colaborador.py:162` |
| `aplicar_folga_calendario` | Nenhum identificado. O decorator confere permissão e a view inicia a aquisição no próprio atomic. `app/colaboradores/mixins.py:329-346`, `app/escala/views.py:642-644` |

As fixtures que reproduzem a retenção incluem as de escala, feriado, plano, calendário e transferência. `app/colaboradores/tests/test_escala_aceite.py:26-50`, `app/colaboradores/tests/test_feriado_por_posto.py:52-100`, `app/escala/tests/test_bug136_plano_em_lote_relavra.py:29-47`, `app/escala/tests/test_folga_aplicar.py:12-32`, `app/ponto/tests/test_materializar_turnos.py:50-122`

**Conclusão:** há fundamento para atribuir grande parte do vermelho à transação exterior dos testes. A prévia tem um contraexemplo próprio, e a cobertura de todas as composições possíveis em produção permanece [nao verificado]. Ocorrência efetiva de `EntregaNaoTravada` em produção [nao verificado]. [nao verificado]

## 2. Fidelidade à opção C

A c15 cumpriu C parcialmente. Os invalidadores passaram a sincronizar pelo Colaborador e os dois registradores de TXT passaram a adquirir os donos dos mensais existentes. `app/ponto/services/fechamento.py:2077`, `app/ponto/services/fechamento.py:2117`, `app/ponto/services/fechamento.py:2445-2457`, `app/folha/views.py:137`, `app/folha/management/commands/regerar_txt_dominio.py:69`

Entretanto, permaneceu a seguinte ampliação:

| Exigência | Portas que ainda a fazem |
|---|---|
| `com_empresa=True` | `app/colaboradores/services/vinculo.py:208,947`, `app/colaboradores/services/feriado_do_posto.py:349,369`, `app/colaboradores/services/estrutura.py:65`, `app/escala/views.py:644`, `app/escala/views_plano_folgas.py:120` |
| `empresa_ids` | `app/colaboradores/services/colaborador.py:162`, `app/colaboradores/views.py:1518`, `app/ponto/services/fechamento.py:1856` |
| `para_lavra=True` | `app/escala/services/cadastro_tipo.py:158`, `app/ponto/portas/celula.py:620`, encaminhado ao helper em `app/ponto/portas/celula.py:128` |

O Plano já possuía ordem Empresa → Colaborador na main. A célula também já possuía aquisição específica para cobrança viva pertinente ao intervalo. A c15 amplia essa última exigência para qualquer cobrança viva do dono. `x_6_diff_producao.patch`, `app/ponto/portas/celula.py:270-285`, `app/ponto/services/fechamento.py:2401-2412`

**O PRONTO exige o veto à escrita do mensal guardado e a exceção pela REGEN.** Nenhuma das novas exigências de Empresa nas portas de vínculo, posto, feriado ou calendário aparece no PRONTO. A sincronização de transferência, corte e nascimento foi uma escolha técnica da decisão c14. `app/docs/BACKLOG.md:1533`, `app/docs/CORTES.md:725`

## 3. Corte mínimo

### A. Guarda nos escritores do mensal

Há duas variantes.

**A1 — K6 no predicado do UPDATE.** Estreita a corrida entre consulta e escrita. Se o comando SQL começar antes do commit do TXT e esperar a linha mensal, sua visão da exportação pode continuar anterior à entrega. A demonstração em duas conexões permanece [nao verificado]. O POST aprova antes de registrar o TXT, enquanto o comando registra a entrega sem essa aprovação. `app/folha/views.py:224,282`, `app/folha/management/commands/regerar_txt_dominio.py:125`

Além disso, o predicado teria de preservar a autoridade do K6, incluindo desempate por `(gerado_em, pk)` e revogação do último TXT. `app/folha/export.py:669-705`, `app/folha/models.py:203-222`

**A2 — Trava da linha mensal e K6 relido depois da espera.** Fecha a corrida de primeira entrega somente se os registradores do TXT também participarem da sincronização. O comando constitui o contraexemplo à solução restrita ao escritor. `app/ponto/services/fechamento.py:2071-2085`, `app/folha/management/commands/regerar_txt_dominio.py:65-129`

Ainda há dois pontos:

- A Empresa do mensal vem do cadastro atual do Colaborador. Uma transferência concorrente pode trocar uma Empresa livre por outra guardada entre o K6 e o UPDATE. Travar exclusivamente o mensal deixa aberta essa mudança de autoridade. `app/ponto/models.py:410`, `app/ponto/models.py:490`, `app/colaboradores/views.py:1531-1535`
- Há caminho que invalida o mensal e depois alcança a trava do Colaborador pela revalidação de disputas. Acrescentar Mensal à ordem Empresa → Colaborador cria possibilidade de inversão com esse caminho. `app/escala/signals.py:138-182`, `app/chamados/models.py:2508-2519`, `app/ponto/services/fechamento.py:1106-1140`

O corte de competência interfere na escolha dos mensais alcançados pelo fato. A guarda da linha usa seu próprio mês e ano. Isso permite retirar `estrutura.py` da cura estrita da escrita proibida, deixando a eventual corrida de mapeamento de fatos para investigação própria. `app/ponto/services/fechamento.py:1992`, `app/ponto/services/fechamento.py:2014-2040`

### B. Somente os dois invalidadores

Consultar a guarda existente, excluir os mensais protegidos e conservar a invalidação síncrona dos livres. Reaproveitar os savepoints. Retirar a aquisição nova de Empresa e Colaborador. `app/ponto/services/fechamento.py:1984-1997`, `app/ponto/services/fechamento.py:2071-2149`

| Critério | A — Todos os escritores | B — Dois invalidadores |
|---|---|---|
| Arquivos e tamanho estimado | `fechamento.py`, aproximadamente 60–100 linhas. Respostas administrativas em `ponto/views.py`, 15–30. Protocolo dos dois TXT e estabilização específica da FK levariam o total a aproximadamente 125–225 linhas. Estimativa [nao verificado]. | `fechamento.py`, aproximadamente 15–35 linhas líquidas de produção. Estimativa [nao verificado]. |
| Resíduo | Primeira entrega, mudança da FK e ordem das travas enquanto não houver protocolo comum certificado. `app/folha/views.py:282`, `app/colaboradores/views.py:1535` | Primeira entrega e mudança da FK entre K6 e UPDATE. Também permanecem os escritores administrativos fora do veto novo. `app/ponto/services/fechamento.py:1668,1690,1711,1728,1875` |
| Dinheiro na corrida dos invalidadores | O UPDATE altera somente carimbos. Valores monetários errados como consequência posterior [nao verificado]. `app/ponto/services/fechamento.py:2085,2134` | Mesmo efeito direto. Os escritores de valores continuam sendo recálculo e restauração. `app/ponto/services/fechamento.py:1399,1419,1803` |
| PRINCÍPIO 7b | **Bloqueia enquanto o resíduo não estiver fechado.** `CLAUDE.md:162-170` | **Bloqueia pelo PRONTO atual**, mesmo com dinheiro intacto. `CLAUDE.md:162-170`, `app/docs/BACKLOG.md:1533` |

Há ainda o risco independente do `save()` inteiro da aprovação, capaz de regravar atributos antigos. O B8 recebeu essa responsabilidade e consta como pousado no BACKLOG. É necessário trazer sua versão vigente na nova base. `app/ponto/services/fechamento.py:1690`, `app/docs/CORTES.md:713`, `app/docs/BACKLOG.md:3346`

**Resposta direta:** não encontrei desenho demonstravelmente suficiente para o PRONTO literal, limitado aos escritores e sem sincronização nova em nenhuma outra porta. A simples guarda dentro do UPDATE melhora a situação, mas deixa a corrida descrita. `app/folha/management/commands/regerar_txt_dominio.py:125`, `app/ponto/services/fechamento.py:2085`

## 4. O que aproveitar e desfazer

### Aproveitar

- O predicado `GUARDA_COMPETENCIA` + K6. `app/ponto/services/fechamento.py:39,1984`
- O veto nominal da REGEN, já restrito ao universo autorizado. `app/ponto/services/fechamento.py:1732-1749`, `app/ponto/portas/regen_exportada.py:148-184`
- A ideia de excluir protegidas nos dois invalidadores e os savepoints que preservam o ato do DP. `app/ponto/services/fechamento.py:2075-2085,2121-2139`
- Os casos de hash, chave alternativa, revogação, liberdade fora da guarda e isolamento de falha SQL. `app/ponto/tests/test_previsto_zerado_sem_guarda.py:329,339,358,367,391,403,1314,1344,1363`

### Voltar ao texto da main NA CÓPIA

O x_6 identifica 24 arquivos de produção. Para o corte B, partir da main em todos eles e recolocar somente a cura dos invalidadores.

| Arquivos | Alterações a abandonar |
|---|---|
| `app/chamados/services/competencia_trancada.py:305`, `app/chamados/services/fio.py:874`, `app/chamados/views_cobrar.py:218` | Alterações de fronteira transacional e importações. |
| `app/colaboradores/admin.py:21`, `app/colaboradores/services/colaborador.py:152`, `app/colaboradores/services/estrutura.py:19`, `app/colaboradores/services/feriado_do_posto.py:349`, `app/colaboradores/services/vinculo.py:208`, `app/colaboradores/views.py:1518` | Protocolos novos de cadastro, transferência, posto, feriado e vínculo. |
| `app/escala/services/cadastro_tipo.py:158`, `app/escala/services/escala_auto_executor.py:101`, `app/escala/signals.py:138`, `app/escala/views.py:644`, `app/escala/views_plano_folgas.py:120` | Aquisições antecipadas, estabilização de frota e alteração do protocolo do Plano. |
| `app/ferias/services.py:299`, `app/ferias/views.py:537` | Travas novas de férias. |
| `app/folha/management/commands/regerar_txt_dominio.py:67`, `app/folha/views.py:135` | Sincronização nova da entrega e mudanças na aprovação automática. |
| `app/ponto/portas/celula.py:118`, `app/ponto/services/ausencia.py:75`, `app/ponto/services/regularizacao.py:89`, `app/ponto/services/veredito_celula.py:260` | Infraestrutura de trava da c15. Recuperar especialmente a ordem preexistente da ausência. |
| `app/ponto/views.py:1282` | Mudanças administrativas e antecipação da trava. |
| `app/ponto/services/fechamento.py:2071` | Recuperar a versão da main e aplicar exclusivamente os dois vetos locais. |

### Testes adaptados nas voltas [nao verificado]

Recuperar da main os testes cujas adaptações acompanharam a infraestrutura abandonada: [nao verificado]

- `app/ponto/tests/test_materializar_turnos.py:122`
- `app/ponto/tests/test_saida_noturna_c48_sem_banco.py:268`
- `app/ponto/tests/test_e4b_c5_sem_banco.py:1037`
- `app/chamados/tests/test_e4_backfill_porta_c3.py:465`
- `app/chamados/tests/test_e4b_c4v14_memoria.py:88`
- `app/escala/tests/test_atomicidade_plano_folgas.py:18`
- `app/colaboradores/tests/test_lote3_c5_recusa_e_trava.py:71`
- `app/chamados/tests/test_saida_noturna_c45_sem_banco.py:136`
- `app/chamados/tests/test_fio_k6_sem_banco.py:29`
- `app/ponto/tests/test_cadastro_futuro_sem_banco.py:387`
- `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:82`

Conferir também os dublês do Resolver citados na triagem anterior. A necessidade de revertê-los depende do diff efetivo com a main. `app/ponto/tests/test_resolver_passa_na_frente.py:201`, `app/ponto/tests/test_resolver_f1a.py:64`, `app/ponto/tests/test_resolver_f1a_grade.py:177`

Reconstruir os testes próprios da obra conforme o novo contrato. `app/ponto/tests/test_previsto_zerado_sem_guarda.py:265`

A cópia não contém histórico Git. A lista completa das alterações de testes desde a base e a identidade do commit fornecido permanecem [nao verificado]. [nao verificado]

## 5. Outros vermelhos de x_1

Pelo cabeçalho de x_1, são 59 testes distintos fora da classe nominal `EntregaNaoTravada`. A triagem abaixo fecha esse total. [nao verificado]

| N | Classe e causa | Efeito esperado do corte B |
|---:|---|---|
| 6 | Cura de fase. A exceção de trava é convertida em mensagem `RECUSADO`. `app/ponto/management/commands/censo_fase_12x36.py:428-433` | Remove a causa. |
| 19 | Dublês sem os argumentos `com_empresa` e `para_lavra`. `app/ponto/tests/test_cadastro_futuro_sem_banco.py:387`, `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:82` | Remove a causa. |
| 1 | Retomada do feriado. A recusa prematura cai no `assertRaises(RuntimeError)` antes da segunda propagação esperada. `app/colaboradores/tests/test_feriado_por_posto.py:512-524`, `app/folha/export.py:645` | Remove a causa. |
| 1 | E2. A alteração do corte passou a travar Colaborador dentro da interposição que deveria anteceder sua trava. `app/chamados/tests/test_e2_pergunta_so_ao_c6.py:205-220`, `app/colaboradores/services/estrutura.py:19-24` | Remove a causa. |
| 6 | Lost-update de ausência. Foi retirada a aquisição preexistente de Empresa, alterando a ordem e os pontos de interposição. `app/ponto/services/ausencia.py:75-91`, `app/ponto/tests/test_lost_update_ausencia_c3.py:62,108`, `app/ponto/tests/test_lost_update_ausencia_c5.py:131,177,370`, `app/ponto/tests/test_lost_update_ausencia_c7.py:207` | Recupera o protocolo anterior. |
| 5 | Mensagens da aprovação em lote alteradas. `app/ponto/views.py:1407`, `app/ponto/tests/test_botao_aprovar_le_o_juiz.py:118,131,148,212,244` | Recupera o contrato textual. |
| 14 | O140, O85, C42, O280, reversão, LIMBO e quatro PDFs. O sinal adquire Colaborador mesmo sem mensal, e o recálculo pode vetar nascimento ou lavratura por ordem das travas. `app/ponto/services/fechamento.py:746,1117-1140,2076-2078` | Remove a aquisição prematura. |
| 2 | Ata de ponta sem par e razão de sobra. Compatíveis com adiamento da lavra por conflito de precedência. `app/ponto/services/cartorio.py:2422-2447`, `app/folha/tests/test_causas.py:746`, `app/ponto/tests/test_razao_sobra_lavra.py:232` | Causa específica [nao verificado]. |
| 2 | Testes próprios de app e validação. Exigem derivado nulo após o commit, quando já existe relavratura agendada. O teste do app passou na asserção anterior ao commit, conforme x_7. `app/ponto/tests/test_previsto_zerado_sem_guarda.py:268-276,291-305`, `app/chamados/services/validacao.py:819-821`, `app/ponto/services/fechamento.py:2348-2353` | Testar invalidação antes do commit e correção do derivado posterior. Callback exato [nao verificado]. |
| 1 | B8. A view refresca a competência e perde a identidade da intenção original. `app/ponto/views.py:1527-1529`, `app/ponto/tests/test_recalculo_apaga_aprovacao.py:343-353` | Recuperar a base com a obra B8 pousada. `app/docs/BACKLOG.md:3346` |
| 2 | Diagrama divergente. `app/core/tests/test_selo_diagrama_do_codigo.py:46,98` | Conferir na base e depois da cura. |

O desaparecimento efetivo dos 59 vermelhos exige execução. [nao verificado]

## 6. Decisão e brief da próxima volta

**REDUZIR ESCOPO pela MENOS-E-MAIS, ENTRADA-DE-OBRA, L-081 e PARADA 3(c).** O dano medido foi de dois mensais da 09/2026, com alteração de carimbos e dinheiro intacto, conforme o dado fornecido e o registro da obra. Frequência atual das corridas [nao verificado]. `app/docs/BACKLOG.md:1533`, `CLAUDE.md:175-179`, `CLAUDE.md:212-238`, `app/docs/LEIS.md:110`

O custo das quinze voltas reforça a necessidade de aplicar o critério de impacto do LAÇO. `app/docs/CORTES.md:717`

**PAREI: ! redução literal do PRONTO e autorização expressa do saldo concorrente | espera Ronald.** O corte precisa autorizar a proteção dos dois invalidadores em estado estável e admitir, como saldo identificado, a corrida de primeira entrega, a corrida de transferência e os escritores administrativos restantes. Registrar esses itens no BACKLOG, por si só, não libera o pouso pelo PRINCÍPIO. `CLAUDE.md:162-170,190-192` [nao verificado]

### BASE

Nova cópia da main vigente, incluindo a cura B8 registrada como pousada. Usar o hash informado `5f5967071` para reproduzir a base histórica quando disponível. Compatibilidade e estado corrente da main [nao verificado]. `app/docs/BACKLOG.md:3346`

### ARQUIVOS

- `app/ponto/services/fechamento.py:2071,2088` — produção.
- `app/ponto/tests/test_previsto_zerado_sem_guarda.py:329` — bateria da obra.
- Registro do novo corte e dos saldos no BACKLOG pelo Code, após o aval. `CLAUDE.md:212-221`

### CENSO FECHADO

`leitores:`

- app/ponto/services/fechamento.py:1984 (guarda da competência)
- app/folha/export.py:669 (K6)
- app/folha/models.py:203 (vigência do TXT)
- app/ponto/services/fechamento.py:1182 (mensal gravado usado na leitura)
- app/folha/export.py:802 (montagem do TXT)
- app/folha/export.py:1221 (prontidão do previsto)
- app/ponto/services/fechamento_lista.py:97 (lista de fechamento)
- app/folha/management/commands/simular_folha.py:87 (simulação)
- app/ponto/services/fechamento.py:2152 (projeções vencidas)
- app/ponto/management/commands/projecoes_vencidas.py:64 (vigia)
- app/ponto/services/ausencia.py:177 (teto da ausência em aberto)
- app/folha/retrato_folha.py:1480 (frescor pelo toque)
- app/chamados/services/foto_e4b.py:301 (fotografia)
- app/ponto/portas/regen_exportada.py:158 (verificação e fotografia da REGEN)
- app/ponto/management/commands/lavrar_dias_pagos.py:68 (hash de frota)

`escritores:`

- app/ponto/services/fechamento.py:1194 (nascimento do mensal)
- app/ponto/services/fechamento.py:1399 (save do recálculo)
- app/ponto/services/fechamento.py:1419 (UPDATE de valores calculados)
- app/ponto/services/fechamento.py:1668 (aprov

[truncado em 20000 de 24355 caracteres]

## 18/12 22:46 · sessao cf3677c01c79 · ESCADA-PELA-COTA-1312-1825 · verificador · origem=Code

RESUMO: bloqueia 1 | fila 8 | proximo: retirar o agora orfao do Agent e concluir o selo | onde: bin/disjuntor.py:2974

**B5 — Fora do N.** A skill ainda estabelece escada exclusivamente pela palavra. Corrigir depois da LIMPEZA-3-ORIGEM e antes do pouso da ESCADA. `.claude/skills/paradas-e-avais/SKILL.md:14`, `app/docs/BACKLOG.md:2967`.

## 1. B10 — Curado na origem

Todo caminho que grava `desde` passa pela seguinte sequência:

1. Adquire a trava. `bin/disjuntor.py:384`.
2. Executa `se(est)` e colhe o relógio. `bin/disjuntor.py:399`, `:2938`, `:2949`.
3. Entrega o instante ao Stop. `bin/disjuntor.py:2954-2956`.
4. Grava `desde` com esse instante. `bin/disjuntor.py:3009`.

O ramo de exceção observa fora da trava, mas retorna `resultado = None`, sem executar a transição. Portanto, nenhum `desde` nasce desse relógio. `bin/disjuntor.py:2962-2967`.

O handoff com mtime estritamente anterior ao novo `desde` perde a autorização, ressalvado o limite B7. A intercalação T0–T4 do novo RED cobra exatamente essa propriedade. `bin/disjuntor.py:3011`, `bin/tests/test_disjuntor.sh:869-897`.

**Igualdade e resolução.** A comparação inclusiva admite `mtime == desde`. O hook usa `st_mtime` e o disparo usa `time.time()`, ambos sujeitos à resolução dos respectivos relógios. Colisão temporal entre disparos distintos, retrocesso do relógio e resolução efetiva em produção [nao verificado]. O dado apresentado não comprova furo real nessa borda. `bin/hook_stop_fila1.py:1269`, `bin/disjuntor.py:2938`, `:3011`.

## 2. B7 — Limite aceito

A docstring diz a verdade. Uma falha de persistência conserva o estado antigo, e o Agent continua passando quando desarmado. A autorização anterior pode sobreviver. `bin/disjuntor.py:407-419`, `:2933`, `:2969-2980`.

Há uma distinção entre os anexos. O x_7 ainda classificava B7 como bloqueio. A decisão posterior que admite expressamente o limite está no D3 do x_8. `x_7_decisao_do_laco.md:11`, `x_8_brief_c5.md:20`.

A decisão restringe a garantia literal de desarme persistido diante de falha de escrita. O aval original não especifica tratamento de indisponibilidade do estado e exige passagem abaixo de 98%. `x_2_aval.txt:2-4`.

A medida fornecida é de zero falhas de gravação e zero travas ocupadas em 19.115 linhas. `x_8_brief_c5.md:20`. Conferência da trilha original [nao verificado].

**Destino:** limite declarado conforme D3, sem reabrir B7.

## 3. D2 — Mordida preservada

A escolha D2(b) está implementada. Pelas asserções do caso:

| Regressão | Motivo da queda |
|---|---|
| B3 dividido em duas posses | `n != 1`. `bin/tests/test_disjuntor.sh:1578`, `:1591` |
| Topo lido fora da posse | `all(L)` falso. `bin/tests/test_disjuntor.sh:1560-1562` |
| Topo lido em outra posse | Contagem adicional. `bin/tests/test_disjuntor.sh:2960-2964` |
| B4 consulta B3 pelo estado recebido | Chave alheia registrada. `bin/tests/test_disjuntor.sh:1531-1533`, `:1591` |
| B4 modifica B3 pelo estado recebido | Chave alheia registrada. `bin/tests/test_disjuntor.sh:1534-1539`, `:1591` |

O caso exige também a liberação efetivamente registrada do B3 e a remoção de `b4_para`. `bin/tests/test_disjuntor.sh:1587-1592`.

**F8 — Limitação da instrumentação. Fila.** O contador mede chamadas a `_com_estado`, classificadas pela presença de `se`. Uma leitura adicional mediante `ler_estado(raiz).get('b3')` escaparia do `MutableMapping`. Também escaparia uma divisão interna da posse física dentro de `_com_estado`. O código atual do B4 não realiza essas operações. `bin/tests/test_disjuntor.sh:1546-1559`, `bin/disjuntor.py:424-435`, `:2947-2958`.

Sobrevivência desses mutantes adicionais por execução [nao verificado]. Os mutantes especificamente exigidos por D2 têm mordida demonstrável por inspeção. Seus RCs relatados em x_4 [nao verificado].

## 4. B11 — Parâmetro órfão no Agent. Bloqueia

O valor de `agora` perdeu sua função nas duas assinaturas. Os testes temporais passaram a controlar `D.time.time` diretamente. `bin/disjuntor.py:2974-2980`, `:3000-3017`, `bin/tests/test_disjuntor.sh:869`, `:950-952`, `:996-998`.

- **`b4_decide`:** o chamador está no próprio arquivo e continua passando um argumento inútil. Sua retirada cabe integralmente nos arquivos autorizados. `bin/disjuntor.py:4455`.
- **`b4_stop`:** a assinatura ainda serve à compatibilidade com o hook, cuja alteração foi expressamente proibida nesta volta. A docstring informa que o relógio da borda é ignorado. `bin/hook_stop_fila1.py:1700`, `bin/disjuntor.py:3002`, `x_8_brief_c5.md:21`.

O bloqueio é pela limpeza obrigatória do órfão introduzido no Agent, expressamente exigida em D4 e no PRINCÍPIO 7b. `x_8_brief_c5.md:21`, `CLAUDE.md:168`.

## 5. Relógio, cota, AVISO e leitores

| Componente | Veredito estático |
|---|---|
| Escada | Palavra prioritária e 98% inclusivo preservados. `bin/disjuntor.py:2917-2927` |
| Frescor | Usa o instante posterior à aquisição da trava para conferir `resets_at`. `bin/disjuntor.py:2827`, `:2938-2939` |
| AVISO | A mesma medida e instante fundamentam decisão e horas restantes. `bin/disjuntor.py:2942-2945`, `:2988-2989` |
| `cota.json` | Escritor único e publicação atômica preservados. `bin/statusline_cota.py:45-54` |
| ESTADO | Continua lendo pelo leitor existente, com relógio próprio. `bin/disjuntor.py:4659`, `bin/gerar_estado.py:279-280` |
| Stop | Continua interpretando `libera`, `lembrete` e `siga` pelas mesmas portas. `bin/hook_stop_fila1.py:1875-1883` |
| Trilha | Conserva o relógio de registro do evento. `bin/disjuntor.py:222-230` |

Nenhuma regressão funcional adicional identificada nesses caminhos. Execução em produção [nao verificado].

## 6. Dependência de tempo e carga

Os instantes decisórios dos casos ajustados são controlados por relógio injetado. A ordenação concorrente usa eventos e `flock` real. `bin/tests/test_disjuntor.sh:803-827`, `:859-897`, `:950-952`, `:996-998`.

Ainda há dependência da carga da máquina pelos prazos de 15 segundos e pelas vinte tentativas de aquisição da trava, com intervalos de 50 ms. Os casos integrados também usam mtime real e espera de 10 ms no `_handoff`. `bin/disjuntor.py:382-389`, `bin/tests/test_disjuntor.sh:121`, `:826-827`, `:865`, `:891`.

**Destino:** permanece F6. Instabilidade efetivamente observada nesta volta [nao verificado].

## 7. Fila consolidada

Os sete saldos da c4 permanecem, acrescidos de F8.

| Achado | Estado que falha | Evidência | Destino |
|---|---|---|---|
| F1 | AST admite leitor indireto | `bin/tests/test_disjuntor.sh:1192-1202` | Fila |
| F2 | 97,9% aparece arredondado como 98% no ESTADO e status line | `bin/disjuntor.py:4896`, `bin/statusline_cota.py:62` | Fila |
| F3 | Leitor aceita booleano que o escritor normal recusa | `bin/disjuntor.py:2827`, `bin/statusline_cota.py:28` | Fila |
| F4 | Queda e retorno sem observação conservam disparo | `bin/disjuntor.py:2947-2957` | Fila |
| F5 | Selo direto pode produzir bytecode | `bin/tests/test_disjuntor.sh:124-127` | Fila |
| F6 | Prazos concorrentes sensíveis à carga | `bin/tests/test_disjuntor.sh:865-891` | Fila |
| F7 | Corrida entre verificar existência da base e executar o checador. Ocorrência [nao verificado] | `bin/tests/test_hook_stop_vivo.sh:47-62` | Fila |
| F8 | Instrumentação admite acessos indiretos ao estado | `bin/tests/test_disjuntor.sh:1546-1559` | Fila |

Classificação conforme `CLAUDE.md:162-174`.

## Veredito

B10 curado. B7 aceito como limite declarado. D2 preserva a mordida exigida. Resta B11 pela limpeza obrigatória do parâmetro órfão do Agent.

Pouso condicionado também a B5, aos pré-requisitos registrados, ao selo integral verde, opus final e APROVA-DIFF. `app/docs/BACKLOG.md:3367`, `CLAUDE.md:172-174`, `:301`.

Resultados do selo c5 [nao verificado]. Inspeção exclusivamente estática.

## 18/12 22:46 · sessao b79c38ea6503 · LIMPEZA-3-ORIGEM-1212-2010 · construtor · origem=Code

RESUMO: verde | proximo: Code conferir suite, RED e mutantes, seguido de opus final com APROVA-DIFF | onde: bin/tests/test_copias_por_obra.sh:149

## Alterações

- `.claude/skills/raias-e-pouso/SKILL.md:76` — **B1:** ressalva literal do brief, abrangendo todo momento de `LEASE_PERDIDA`. Linha 75 preservada integralmente.
- `bin/tests/test_copias_por_obra.sh:4,25,34-36,141-149` — **B2:** títulos de nível 1 proibidos em toda a skill, com rc 3 e indicação da linha. Limite do selo documentado. Acrescentados os três MORDE pedidos.
- `bin/tests/claude_md_linhas.ref:321` — substituído exclusivamente o hash da ressalva antiga. Multiconjunto conferido com zero faltantes e zero excedentes.

## RED

Resultados observados com o juiz de `bin/tests/test_copias_por_obra.sh:14-49`.

| Estado | Resultado |
|---|---|
| x_1 contra a base | rc 0 — defeito |
| x_1 contra o novo juiz | rc 3 — linha 74 |
| Título sublinhado por `=` | rc 3 — linha 75 |
| Frase `LEASE_PERDIDA` apagada | rc 3 |
| Skill corrigida | rc 0 |

A retirada da guarda de títulos fez os MORDE 14 e 15 darem verde indevidamente, derrubando o selo. A retirada da frase `LEASE_PERDIDA` da skill e da expectativa também derrubou o selo pelo MORDE 16 (`bin/tests/test_copias_por_obra.sh:61-75,141-146`).

## Selos executados

**Verde — `bin/tests/test_copias_por_obra.sh:77-149`**

```text
MORDE 1 (secao apagada): vermelho
MORDE 2 (limite trocado): vermelho
MORDE 3 (frase do pouso apagada): vermelho [nao verificado]
MORDE 4 (secao em comentario HTML): vermelho
MORDE 5 (frase contraria acrescentada): vermelho
MORDE 6 (frase da ref apagada): vermelho
MORDE 7 (proibicao de copia suja apagada): vermelho
MORDE 8 (titulo duplicado): vermelho
MORDE 9 (secao em pre): vermelho
MORDE 10 (secao em details): vermelho
MORDE 11 (secao em cerca de crases): vermelho
MORDE 12 (secao em cerca de tis): vermelho
MORDE 13 (comentario HTML aberto no meio de uma linha anterior): vermelho
MORDE 14 (secao sob titulo de regras revogadas): vermelho
MORDE 15 (secao sob titulo sublinhado de regras revogadas): vermelho
MORDE 16 (frase da LEASE_PERDIDA apagada): vermelho
OK test_copias_por_obra (secao vigente inteira, 16 MORDE)
```

**Verde — `bin/tests/test_claude_md_regras_preservadas.sh:223-224`**

194 nomes preservados, 16 skills, 17 blocos literais, 882 linhas congeladas e 8 MORDE vermelhos. Rc 0. Houve um aviso `grep: write error: Broken pipe`, cuja causa ficou [nao verificado].

## Entrega

[r.md completo](/tmp/tmp.NerPOLk1u9/r.md), com censo, hashes, RED e mutantes.

Diff restrito aos três arquivos autorizados. Sem commit. Nenhum bytecode ou `__pycache__` encontrado na conferência final. [nao verificado]

Suite inteira, comparação direta com a main, certificação pelo Code, opus final, APROVA-DIFF e efeito em produção [nao verificado]. [nao verificado]

## 18/12 22:44 · sessao 7b41b9484e6d · - · - · origem=Ronald (tmux)

**Recomendo REDESENHAR**, limitando a cura aos escritores do mensal, aos dois produtores do TXT e à alteração canônica da FK de Empresa. O PRINCÍPIO bloqueia escrita em exportada e PRONTO incompleto, mesmo sem dinheiro alterado. `CLAUDE.md:162-174`, `app/docs/BACKLOG.md:1533`.

- O predicado no UPDATE deixa uma corrida de snapshot durante a espera pela linha do mensal. A trava de linha, seguida de nova consulta K6, resolve esse trecho se POST e command também travarem os mensais antes de montar o TXT. `app/folha/views.py:224,282`, `app/folha/management/commands/regerar_txt_dominio.py:91,125`. Certificação concorrente [nao verificado].
- A FK também precisa participar. O mensal identifica empresa pelo cadastro do colaborador. Transferência concorrente pode mudar a resposta da guarda sem modificar a linha mensal. `app/ponto/models.py:410,490`, `app/colaboradores/views.py:1533`.
- O corte do calendário afeta a seleção da competência do fato. A guarda consulta mês e ano da linha existente. Esse problema de corte pode permanecer em saldo próprio, desde que o escritor nunca modifique a chave protegida. `app/ponto/services/fechamento.py:1992,2014-2040`.
- A ordem precisa considerar sinal que invalida mensal e depois revalida disputa, tomando Colaborador. Portanto existe caminho M→C, enquanto o recálculo guardado toma E→C→M. `app/escala/signals.py:138-182`, `app/chamados/models.py:2508-2519`, `app/ponto/services/fechamento.py:1106-1140`. Uma retentativa integral da transferência após rollback das travas próprias é alternativa técnica a certificar [nao verificado].
- Estimativa para a próxima volta entre 125 e 225 linhas de produção, concentradas nos escritores, tratamento das recusas administrativas, entrega e FK [nao verificado].
- O corte dos dois invalidadores custaria aproximadamente 15–35 linhas. Preservaria o dinheiro e curaria o dano estável. Deixaria a corrida residual e os demais escritores administrativos fora do PRONTO. `app/ponto/services/fechamento.py:1668,1690,1692,1711,1728,1875,2085,2134`.

Escolher esse último corte exigiria autorização expressa de Ronald para redefinir o PRONTO e aceitar a corrida residual capaz de tocar exportada. Uma linha no BACKLOG é insuficiente. `CLAUDE.md:162-174,190-192`.

## 18/12 22:43 · sessao ce650717d139 · - · - · origem=Ronald (tmux)

## Arquivos a retornar à main

O diff x_6 identifica 24 arquivos de produção. Recomendo reconstruir o corte partindo da main, removendo as alterações dessas famílias:

- `app/chamados/services/competencia_trancada.py:305`, `app/chamados/services/fio.py:874`, `app/chamados/views_cobrar.py:218`.
- `app/colaboradores/admin.py:21`, `app/colaboradores/services/colaborador.py:152`, `app/colaboradores/services/estrutura.py:19`, `app/colaboradores/services/feriado_do_posto.py:349`, `app/colaboradores/services/vinculo.py:208`, `app/colaboradores/views.py:1518`.
- `app/escala/services/cadastro_tipo.py:158`, `app/escala/services/escala_auto_executor.py:101`, `app/escala/signals.py:138`, `app/escala/views.py:644`, `app/escala/views_plano_folgas.py:120`.
- `app/ferias/services.py:299`, `app/ferias/views.py:537`.
- `app/folha/management/commands/regerar_txt_dominio.py:67`, `app/folha/views.py:135`.
- `app/ponto/portas/celula.py:118`, `app/ponto/services/ausencia.py:75`, `app/ponto/services/regularizacao.py:89`, `app/ponto/services/veredito_celula.py:260`, `app/ponto/views.py:1282`.
- `app/ponto/services/fechamento.py:2071`, aproveitando somente a lógica de guarda, os savepoints e os vetos pertinentes ao PRONTO. Se o desenho escolhido exigir sincronização dos registradores de TXT ou tratamento das recusas administrativas, reconstruir apenas esses trechos nos arquivos pertinentes.

Os testes adaptados nomeados pelo relato x_3 que deixam de necessitar das mudanças são: [nao verificado]

- `app/ponto/tests/test_materializar_turnos.py:122`.
- `app/ponto/tests/test_saida_noturna_c48_sem_banco.py:268`.
- `app/ponto/tests/test_e4b_c5_sem_banco.py:1037`.
- `app/chamados/tests/test_e4_backfill_porta_c3.py:465`.
- `app/chamados/tests/test_e4b_c4v14_memoria.py:88`.
- `app/escala/tests/test_atomicidade_plano_folgas.py:18`.
- `app/colaboradores/tests/test_lote3_c5_recusa_e_trava.py:71`.

Outros dublês da infraestrutura introduzida nas voltas são `app/chamados/tests/test_saida_noturna_c45_sem_banco.py:136`, `app/chamados/tests/test_fio_k6_sem_banco.py:29`, `app/ponto/tests/test_cadastro_futuro_sem_banco.py:387` e `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:82`. X_2 também identifica dublês do Resolver em `test_resolver_passa_na_frente.py:201`, `test_resolver_f1a.py:64` e `test_resolver_f1a_grade.py:177`. O diff total dos testes frente à main permanece [nao verificado], pois a cópia não contém histórico Git.

Preservar e adaptar os REDs de `app/ponto/tests/test_previsto_zerado_sem_guarda.py:265` ao protocolo mínimo escolhido.

## Os 59 vermelhos restantes

| Quantidade | Classe e causa |
|---:|---|
| 6 | `AssertionError` no comando de cura de fase. São recusas pela própria `EntregaNaoTravada`, encapsuladas na mensagem de `app/ponto/management/commands/censo_fase_12x36.py:428-433`. |
| 19 | `TypeError` dos dublês que não aceitam `com_empresa` ou `para_lavra`. A assinatura dos dublês é `ids`, em `app/ponto/tests/test_cadastro_futuro_sem_banco.py:387` e `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:82`. |
| 1 | Retomada de marca de feriado. O teste esperava uma propagação concluída e falha na segunda. A primeira também pode sofrer a nova recusa. `app/colaboradores/tests/test_feriado_por_posto.py:512-524`, `app/colaboradores/services/feriado_do_posto.py:369`. |
| 1 | E2, interposição da atualização de corte antes da trava. A atualização passou a adquirir o Colaborador e viola a própria premissa adversarial. `app/chamados/tests/test_e2_pergunta_so_ao_c6.py:205-220,269`, `app/colaboradores/services/estrutura.py:19-24`. |
| 6 | Lost-update de ausência. A mudança retirou a aquisição preexistente de Empresa, alterando a ordem exigida e impedindo os ganchos concorrentes dos testes. `app/ponto/services/ausencia.py:75-91`, `app/ponto/tests/test_lost_update_ausencia_c3.py:62,108`, `app/ponto/tests/test_lost_update_ausencia_c5.py:131,177,370`, `app/ponto/tests/test_lost_update_ausencia_c7.py:207`. |
| 5 | Contrato textual da aprovação em lote alterado. `app/ponto/views.py:1407`, `app/ponto/tests/test_botao_aprovar_le_o_juiz.py:121,134,151,215,247`. |
| 14 | Ausência de recálculo ou lavratura em setembro, incluindo O140, O85, C42, O280, reversão, LIMBO e quatro testes de PDF. O novo invalidador adquire Colaborador mesmo sem mensal candidato. Isso conserva o dono no `TestCase`, e o recálculo veta o nascimento sem Empresa precedente. A lavratura avulsa de `DiaPago` também passa pelo crivo. `app/escala/signals.py:137-150`, `app/ponto/services/fechamento.py:746,1117-1140,2076-2078`. O280 explicita o veto `ordem_travas` em x_1. |
| 2 | Ata de ponta sem par e razão de sobra. Mecanismo compatível com o adiamento do cartório quando existe Colaborador sem Empresa. `app/folha/tests/test_causas.py:738-747`, `app/ponto/tests/test_razao_sobra_lavra.py:224-232`, `app/ponto/services/cartorio.py:2422-2447`. Causa específica [nao verificado]. |
| 2 | Testes novos do app e validação exigem `derivado_em` nulo após commit. O primeiro passou na asserção dentro do atomic, conforme x_7. Já existe recálculo agendado no commit, inclusive na validação. `app/ponto/tests/test_previsto_zerado_sem_guarda.py:268-276,291-305`, `app/chamados/services/validacao.py:819-821`, `app/ponto/services/fechamento.py:2348-2353`. Na resposta do app, Ausencia dispara julgamento, que pode agendar recálculo pela célula. `app/ponto/signals.py:179-183`, `app/ponto/portas/celula.py:1561-1581`. Callback efetivamente executado [nao verificado]. |
| 1 | B8. A view relê a competência depois da espera e perde a identidade da intenção originalmente carregada. Essa obra tem outra dona. `app/ponto/views.py:1527-1529`, `app/ponto/tests/test_recalculo_apaga_aprovacao.py:343-353`, `app/docs/BACKLOG.md:3346`. |
| 2 | Diagrama divergente. `app/core/tests/test_selo_diagrama_do_codigo.py:46,98`. |

Voltar a infraestrutura anterior elimina estaticamente as causas introduzidas pelas novas assinaturas, precedências e aquisições de Colaborador. A confirmação de quais testes efetivamente voltam ao verde exige execução do recorte na base e depois no desenho mínimo [nao verificado]. [nao verificado]

## 18/12 22:43 · sessao 426675e254bf · - · - · origem=Ronald (tmux)

## Causa

O registro da trava de Colaborador vive na fila de `on_commit` da conexão. O helper exige Empresa antes do primeiro Colaborador registrado na transação inteira, ainda que seja de outro ato. `app/chamados/services/trava_do_colaborador.py:32-80`, `app/ponto/services/fechamento.py:2409-2420`, `app/folha/export.py:624-665`

A criação da fixture de `EscalaColaborador` dispara o sinal que chama `invalidar_previsto`. Na c15, essa função trava o Colaborador mesmo quando não existe mensal para invalidar. O `TestCase` conserva esse registro em sua transação exterior. Isso explica as duas mensagens de `EntregaNaoTravada` apresentadas. `app/escala/signals.py:136-151`, `app/ponto/services/fechamento.py:2072-2086`

| Porta | Colaborador previamente travado em produção |
|---|---|
| `executar_vinculo` | Nenhum chamador identificado. O executor abre seu atomic. Tela, Haiku, lista, chamado e cura de fase chegam por consultas. `app/colaboradores/services/vinculo.py:196-208`, `app/colaboradores/views.py:427-478`, `app/colaboradores/services/troca_pelo_chat.py:64-75`, `app/escala/regua_defesa.py:283-314`, `app/chamados/views.py:482-487`, `app/ponto/management/commands/censo_fase_12x36.py:403-433` |
| `aplicar_marca` | CLI sem atomic exterior. Cada segmento tem sua própria transação. `app/colaboradores/management/commands/marcar_feriado_do_posto.py:41-77,103-124`, `app/colaboradores/services/feriado_do_posto.py:324-378` |
| `previa_da_marca` | Executa somente na SOMBRA, em atomic exterior que engloba todos os segmentos. Pode exigir nova Empresa depois do primeiro dono, independentemente de `TestCase`, caso o universo atravesse empresas. A seleção usa o posto do vínculo, e a transferência altera a empresa do cadastro. `app/colaboradores/services/feriado_do_posto.py:209-225,394-430`, `app/colaboradores/views.py:1531-1545` |
| Plano de folgas | Nenhum anterior identificado. O POST confirmado começa a aquisição em `_travar_correcao`. `app/escala/views_plano_folgas.py:115-125,135-157,183-217` |
| `marcar_trabalha_em_feriado` | Sim, quando chamado pela marca, mas Empresa já antecede Colaborador. O comando administrativo chama diretamente, sem dono anterior. `app/colaboradores/services/feriado_do_posto.py:369-375`, `app/colaboradores/management/commands/sincronizar_feriado_admin.py:69-73`, `app/colaboradores/services/vinculo.py:916-947` |
| Posto | Nenhum anterior identificado. Tela e backfill chegam aos serviços com atomic próprio. `app/colaboradores/views.py:929`, `app/colaboradores/management/commands/backfill_municipio_posto.py:93`, `app/colaboradores/services/estrutura.py:65,87-100,120-129` |
| Transferência | O decorator apenas consulta disputa. A view inicia a aquisição de origem e destino. `salvar_inteiro` recebe dono já travado pela view, com Empresas em precedência. `app/colaboradores/mixins.py:292-313`, `app/chamados/services/disputa_emissao.py:39-47`, `app/colaboradores/views.py:1511-1535`, `app/colaboradores/services/colaborador.py:162` |
| `aplicar_folga_calendario` | Nenhum anterior identificado. O decorator confere permissão, e o atomic começa nas linhas 642–644. `app/colaboradores/mixins.py:329-346`, `app/escala/views.py:609-644` |

As fixtures confirmam o mecanismo em `app/colaboradores/tests/test_escala_aceite.py:26,28,50`, `app/chamados/tests/test_jv1_feriado_vira_vigia.py:39,56`, `app/chamados/tests/test_jv1_volta2_lugar_e_ciclo.py:45,77`, `app/colaboradores/tests/test_feriado_por_posto.py:52,100`, `app/escala/tests/test_bug136_plano_em_lote_relavra.py:29,47`, `app/escala/tests/test_folga_alcanca_o_dia.py:37,53`, `app/escala/tests/test_folga_aplicar.py:12,32`, `app/colaboradores/tests/test_troca_de_posto_avisa_o_vinculo.py:27,49` e `app/ponto/tests/test_materializar_turnos.py:50,91,122`.

Ocorrência efetiva em produção [nao verificado].

## Fidelidade

A opção C foi cumprida parcialmente. Os invalidadores usam Colaborador, e a entrega toma Empresa e os donos dos mensais existentes da chave cadastrada. `app/ponto/services/fechamento.py:2077,2117,2446-2457`, `app/folha/views.py:135-138`, `app/folha/management/commands/regerar_txt_dominio.py:67-69`

Restam:

- `com_empresa=True` em vínculo, flag de feriado, dois segmentos da marca, posto, calendário e Plano. `app/colaboradores/services/vinculo.py:208,947`, `app/colaboradores/services/feriado_do_posto.py:349,369`, `app/colaboradores/services/estrutura.py:65`, `app/escala/views.py:644`, `app/escala/views_plano_folgas.py:120-122`.
- `empresa_ids` na transferência, no save inteiro com intenção de transferir e na reabertura de período com chave cadastrada. `app/colaboradores/views.py:1518-1519`, `app/colaboradores/services/colaborador.py:162`, `app/ponto/services/fechamento.py:1854-1857`.
- `para_lavra=True` na edição de template e no callback de célula. O helper considera qualquer cobrança viva do dono, enquanto o protocolo já existente da célula restringe a aquisição às cobranças relevantes ao intervalo regenerado. `app/escala/services/cadastro_tipo.py:158`, `app/ponto/portas/celula.py:128,270-285,620-631`, `app/ponto/services/fechamento.py:2401-2412,2434-2442`.

O Plano já adquiria Empresa antes de Colaborador na main, conforme o diff x_6. Esse protocolo deve ser recuperado. As novas exigências de Empresa nas demais portas constituem escolhas técnicas da c15. O PRONTO exige proteger o mensal guardado, permitir REGEN nominal e preservar o hash após edição do vínculo. `app/docs/BACKLOG.md:1533`, `app/docs/LEIS.md:161`, `app/docs/CORTES.md:725`

Duas classes aparentemente diferentes em x_1 são efeitos da mesma exceção:

- O teste da falha na segunda propagação captura `RuntimeError`. `EntregaNaoTravada` herda dessa classe, permitindo que a exceção prematura passe despercebida até a asserção `[False, False]`. `app/colaboradores/tests/test_feriado_por_posto.py:504-524`, `app/folha/export.py:645`.
- As seis falhas de cura de fase recebem `RECUSADO` porque o comando captura toda exceção do executor e a imprime. `app/ponto/management/commands/censo_fase_12x36.py:426-433`.

A leitura respeitou o caráter somente leitura. Nenhum teste foi executado. [nao verificado]

## 18/12 22:41 · sessao d78aeabf0ee7 · ESCADA-PELA-COTA-1312-1825 · construtor · origem=Code

RESUMO: verde | proximo: Code conferir RED-CERTO e sessao rodar selo integral | onde: bin/disjuntor.py:2938

# r.md — ESCADA-PELA-COTA-1312-1825 c5

## 1. Diff por função

- `_b4_transicao` — obtém o instante da observação sob a trava e usa a mesma leitura de relógio para a validade da cota, o AVISO e o disparo. `bin/disjuntor.py:2937`
- `b4_stop` — grava em `desde` o instante recebido da observação. Preserva a comparação inclusiva com o mtime do handoff. `bin/disjuntor.py:3009`
- `b4_decide` — utiliza a transição com o relógio da observação. `bin/disjuntor.py:2974`
- `b3_atomico` — **escolha D2(b)**. A leitura do transcript e da cota alongaria a posse do B3 se fosse incorporada à sua transição. O selo exige uma posse para o B3 e comprova, mediante instrumentação dos acessos ao estado, que a posse do B4 consulta e modifica exclusivamente `b4_para`. `bin/disjuntor.py:2050`, `bin/disjuntor.py:2937`, `bin/tests/test_disjuntor.sh:1528`
- B7 — limite declarado na docstring conforme D3. `bin/disjuntor.py:2933`
- D4 — limiar inclusivo de 98%, palavra prioritária e tratamento de ilegibilidade preservados. `bin/disjuntor.py:2913`

## 2. RED na base

**D1 — `escada_instante_disparo`**, `bin/tests/test_disjuntor.sh:837`.

```text
escada_instante_disparo: desde-T0=0 handoff anterior=libera handoff novo=libera
AssertionError
escada_instante_disparo: rc=1
```

A ordenação é feita por `flock` real e eventos. O teste controla o relógio com `patch.object(D.time, 'time', ...)`, avançando de T0 até T4. O instante T0 continua sendo passado pela borda. `bin/tests/test_disjuntor.sh:850`, `bin/tests/test_disjuntor.sh:864`, `bin/tests/test_disjuntor.sh:869`

**D2 — `b3_atomico` original**, executado antes da alteração do selo. `bin/tests/test_disjuntor.sh:1499`

```text
b3_atomico stop: recado=[] travas=1 leituras_dentro=[True, True]
b3_atomico pretool: neg=None travas=2 leituras_dentro=[True, True]
b3_atomico restat: aberturas=6 paradas=['OBRA-C', 'OBRA-F', 'OBRA-G']
b3_atomico falhas: [2]
b3_atomico: rc=2
```

## 3. Cura

```text
escada_instante_disparo: desde-T0=3 handoff anterior=lembrete handoff novo=libera
escada_instante_disparo: rc=0

b3_atomico stop: recado=[] travas=1 leituras_dentro=[True, True]
b3_atomico pretool: neg=None travas_b3=1 leituras_dentro=[True, True] travas_b4=1 chaves_b4=['b4_para'] liberou=True
b3_atomico restat: aberturas=6 paradas=['OBRA-C', 'OBRA-F', 'OBRA-G']
b3_atomico falhas: []
b3_atomico: rc=0
```

Resultados dos casos selecionados, executados com Python `-B` e `PYTHONDONTWRITEBYTECODE=1`.

| Caso | Base | Cura | Testemunha |
|---|---:|---:|---|
| `escada_instante_disparo` | 1 | 0 | `bin/tests/test_disjuntor.sh:837` |
| `b3_atomico` original | 2 | — | `bin/tests/test_disjuntor.sh:1499` |
| `b3_atomico` ajustado | 0 | 0 | `bin/tests/test_disjuntor.sh:1581` |
| `escada_rearme_concorrente` | 0 | 0 | `bin/tests/test_disjuntor.sh:767` |
| `escada_estado_indisponivel` | 0 | 0 | `bin/tests/test_disjuntor.sh:900` |
| `escada_desarme_sem_gravar` | 0 | 0 | `bin/tests/test_disjuntor.sh:930` |
| `escada_rearme_ilegivel` | 0 | 0 | `bin/tests/test_disjuntor.sh:981` |

O verde do `b3_atomico` ajustado na base decorre da escolha D2(b). A mordida contra a divisão do B3 foi conferida pelos mutantes abaixo. `bin/tests/test_disjuntor.sh:2956`

## 4. Mutantes da volta

**`escada-desde-entrada`** — `escada_instante_disparo`, rc=1. Gravou T0 e liberou o handoff anterior. `bin/tests/test_disjuntor.sh:2736`

```diff
- b4p = est['b4_para'] = {'desde': instante}
+ b4p = est['b4_para'] = {'desde': agora}
```

**`escada-desde-antes-da-trava`** — `escada_instante_disparo`, rc=1. Gravou T0 e liberou o handoff anterior. `bin/tests/test_disjuntor.sh:2737`

```diff
+ agora = time.time()
  def observar():
-     agora = time.time()
```

**`escada-handoff-antigo`** — `escada_instante_disparo`, rc=1. Gravou T3 corretamente, porém liberou o handoff de T1. `bin/tests/test_disjuntor.sh:2740`

```diff
- and handoff_mtime >= b4p['desde']:
+ and True:
```

**`B3-topo-em-outra-trava`** — `b3_atomico`, rc=1, casos 1 e 2 vermelhos. Duas posses do B3, ambas com leituras internas. `bin/tests/test_disjuntor.sh:2960`

```diff
@@ _fn(est)
- topo, mt = _topo_consistente()
  _le_transcripts()

@@ decide_b3
  gravou = []
+ topo, mt = _com_estado(lambda est: _topo_consistente(), raiz)
  out = _com_estado(_fn, raiz, gravou, _anuncia)
```

**`B3-topo-fora-da-trava`** — `b3_atomico`, rc=1, casos 1 e 2 vermelhos. `leituras_dentro=[False, True]`. `bin/tests/test_disjuntor.sh:2930`

```diff
+ topo, mt = _topo_consistente()
  def _fn(est):
      ...
-     topo, mt = _topo_consistente()
```

**`escada-le-b3`** — `b3_atomico`, rc=2. A instrumentação registrou `['b3', 'b4_para']`. `bin/tests/test_disjuntor.sh:2741`

```diff
  e, _, _ = observacao
+ est.get('b3')
  return stop is not None if e else 'b4_para' in est
```

**`escada-muda-b3`** — `b3_atomico`, rc=2. A instrumentação registrou `['b3_limiar', 'b4_para']`. `bin/tests/test_disjuntor.sh:2745`

```diff
+ est['b3_limiar'] = 99
  est.pop('b4_para', None)
```

## 5. Mutantes anteriores reconferidos

**`B3-duas-travas`** — `b3_atomico`, rc=1, casos 1 e 2. `bin/tests/test_disjuntor.sh:2956`

```diff
  gravou = []
+ _com_estado(lambda e: None, raiz)
  out = _com_estado(_fn, raiz, gravou, _anuncia)
```

**`B3-sem-mtime`** — `b3_atomico`, rc=5. `bin/tests/test_disjuntor.sh:2898`

```diff
- if mt < float(r.get('disparado_em') or 0):
+ if False:
```

**`B3-mtime-estrito`** — `b3_atomico`, rc=4. `bin/tests/test_disjuntor.sh:2899`

```diff
- if mt < float(r.get('disparado_em') or 0):
+ if mt <= float(r.get('disparado_em') or 0):
```

**`B3-observacao-sem-restat`** — `b3_atomico`, rc=6. `bin/tests/test_disjuntor.sh:2928`

```diff
- if chave(s1) != chave(s2) or d1 != d2:
+ if d1 != d2:
```

**`escada-observa-fora-trava`** — `escada_rearme_concorrente`, rc=1. `bin/tests/test_disjuntor.sh:2757`

```diff
  nonlocal observacao
- observacao = observar()
+ if observacao is None:
+     observacao = observar()

@@
+ observacao = observar()
  try:
      resultado = _com_estado(transita, raiz, gravou=gravou, se=se)
```

**`escada-stop-desarma-medida-velha`** — `escada_rearme_concorrente`, rc=1. `bin/tests/test_disjuntor.sh:2764`

```diff
+ if stop is not None:
+     observacao = observar()
+     if not observacao[0]:
+         _com_estado(lambda est: est.pop('b4_para', None), raiz,
+                     se=lambda est: 'b4_para' in est)
+         return None, None
  try:
      resultado = _com_estado(transita, raiz, gravou=gravou, se=se)
```

**`escada-aviso-apos-estado`** — `escada_estado_indisponivel`, rc=1. Âncora atualizada para a observação com três valores. `bin/tests/test_disjuntor.sh:2772`

```diff
@@ observar()
- if not e:
-     if stop is None:
-         _b4_so_aviso(agora, medida, raiz)
-     elif medida is None:
-         _b4_so_aviso(agora, medida, raiz, porta='Stop')
  return e, medida, agora

@@ transicao normal
  resultado = _com_estado(transita, raiz, gravou=gravou, se=se)
+ e, medida, agora = observacao
+ if not e:
+     if stop is None:
+         _b4_so_aviso(agora, medida, raiz)
+     elif medida is None:
+         _b4_so_aviso(agora, medida, raiz, porta='Stop')
```

**`escada-descarte-gravou`** — `escada_desarme_sem_gravar`, rc=1. `bin/tests/test_disjuntor.sh:2784`

```diff
- if not e and gravou == [False]:
+ if False:
```

**`escada-so-desarma-legivel`** — `escada_rearme_ilegivel`, rc=1. `bin/tests/test_disjuntor.sh:2785`

```diff
- return stop is not None if e else 'b4_para' in est
+ return stop is not None if e else observacao[1] is not None and 'b4_para' in est
```

**`escada-apaga-estado`** — `escada_rearme_ilegivel`, rc=1. `bin/tests/test_disjuntor.sh:2786`

```diff
- est.pop('b4_para', None)
+ est.clear()
```

## 6. Fecho

- **17 mutantes executados.** Todos produziram RC vermelho pelo caso correspondente. Declarações em `bin/tests/test_disjuntor.sh:2736` e `bin/tests/test_disjuntor.sh:2898`.
- Inventário conferido estaticamente. 370 nomes, sendo 63 casos, 60 controles, 242 mutantes e 5 preparos. `bin/tests/test_disjuntor.sh:3098`
- `bash -n` e `git diff --check` passaram. O `find ../bin ../app -type d -name __pycache__` retornou vazio.
- Alterações limitadas a `bin/disjuntor.py:2930` e `bin/tests/test_disjuntor.sh:767`. Sem commit.

**LEI-AKITA** — origem `_b4_transicao`, testemunha `ler_cota_e_reset`, leitores `b4_decide` e `b4_stop`, juízes novos=0. `bin/disjuntor.py:2820`, `bin/disjuntor.py:2930`, `bin/disjuntor.py:2974`, `bin/disjuntor.py:3000`

**Pendente:** execução do restante do selo, certificação pelo Code, opus verificador e APROVA-DIFF. [nao verificado]

perguntas de lei: 0

## 18/12 22:37 · sessao 3cd5a4d6601c · BO-ROTULO-TERCEIRO-VOCABULARIO · construtor · origem=Code

RESUMO: achado | proximo: Code certificar RED-CERTO, mutantes e suite, seguido do opus verificador | onde: app/folha/portas_retencao.py:357

## 1. Construção

| Arquivo | Alteração |
|---|---|
| `app/escala/services/cadastro_realidade.py:1125-1135` | D1. Retira a derivação pelo carimbo e o `except-pass`. Campo `medido_ate` ausente ou `None` conserva ambas as A11. Texto malformado propaga o erro. |
| `app/folha/portas_retencao.py:352-360` | D2. Publica `sem_acesso` a partir dos estados já devolvidos pelo C19 durante a filtragem. |
| `app/folha/fora_da_folha.py:353-365` | D2. A retenção individual lê o campo publicado e conserva o aviso cadastral. Retira os dois imports que violavam a L-129. |
| `app/folha/fora_da_folha.py:269,313` | Descarta o campo de permissão individual nas duas entradas da fotografia. |
| `app/folha/tests/test_dono_cadastral_do_dia.py:261,485,501` | Dois casos novos e atualização da fixture histórica de B2. |

### D1 — Testemunha da medição

O Esmeril inicializa `medido_ate` com `None`, recebe o fim efetivamente medido e publica a identidade do vínculo em `ecs_a11`. O leitor passa a exigir o fim medido para comparar as pendências. `app/ponto/services/esmeril_espelho.py:250-279`, `app/escala/services/cadastro_realidade.py:1125-1135,1217-1222`

A fixture `test_a11_datada_representa_agregada_do_mes_e_vinculo_medidos` conserva agora `medido_ate` no segundo controle, que retira apenas `ecs_a11`. Preserva as três asserções existentes, inclusive a conservação das duas assinaturas diante da ausência de data. `app/folha/tests/test_dono_cadastral_do_dia.py:485-498`

### D2 — Permissão na publicação

`destinos_das_datas` já devolve endereços permitidos, estado da oferta e indicação de destino indisponível. `publicacoes_dos_dias` usa essa resposta para publicar `sem_acesso`, com valor falso para o app, para a lavra e para consultas sem usuário. A consulta de ofertas continua única. `app/chamados/services/tarefa_do_dia.py:1005-1058`, `app/folha/portas_retencao.py:337-360`

A apresentação individual conserva o alcance de B1, incluindo a indicação de indisponibilidade junto ao aviso cadastral. `app/folha/fora_da_folha.py:353-365`

B2 conserva a comparação de vínculo e mês medidos. B3 conserva a caminhada pelas competências abertas. B4 conserva a retirada da A11 obsoleta após a resposta do juiz atual. `app/escala/services/cadastro_realidade.py:663,1217-1222,1340-1341`

## 2. Quem mais lê e acervo

| Consumidor | Resultado por leitura |
|---|---|
| Retenção individual | Consome `sem_acesso` para apresentar o texto correspondente. `app/folha/fora_da_folha.py:353-365` |
| Retenção agregada | Continua agregando os fios e as ações publicados. `app/folha/fora_da_folha.py:257-291` |
| Retrato — dias retidos | O campo transitório é retirado antes de alimentar `tarefas_retencao`. `app/folha/fora_da_folha.py:269-270`, `app/folha/retrato_folha.py:1333,1355` |
| Retrato — turnos de férias | O campo também é retirado dessa entrada da fotografia. `app/folha/fora_da_folha.py:309-313`, `app/folha/retrato_folha.py:1336` |
| Lista do admin | Continua consumindo os avisos cadastrais datados do Retrato. `app/escala/services/cadastro_realidade.py:663-680` |

**A fotografia mantém seu formato.** O teste novo exige explicitamente a ausência de `sem_acesso` nas tarefas gravadas. `app/folha/tests/test_dono_cadastral_do_dia.py:297-300`

Chamadores adicionais encontrados são os testes `app/folha/tests/test_os6_botao_do_dia_c3.py:243`, `app/folha/tests/test_os6_fio_unico_sem_banco.py:583` e `app/escala/tests/test_o143_batida_sem_vinculo.py:505`.

## 3. Conferência dos 13 vermelhos de x_4

Executei os corpos originais dos selos por AST, usando `unittest.TestCase` como base, fora do Django, pelo mecanismo de `app/chamados/tests/e3_pos_suite_sem_banco.py:69-81`.

| Selo | Resultado AST | Local |
|---|---|---|
| `test_a_classificar_publicado_sem_entrar_como_criterio_amplo` | OK | `app/core/tests/test_medida_turno_do_par.py:635` |
| `test_CATRACA_linhas_reais_congeladas_exigem_registro_no_mesmo_commit` | OK | `app/core/tests/test_medida_turno_do_par.py:567` |
| `test_CATRACA_numeros_exatos_e_registro_no_mesmo_commit` | OK | `app/core/tests/test_medida_turno_do_par.py:537` |
| `test_lista_e_detalhe_de_he_respeitam_a_fronteira_da_tarefa` | OK | `app/folha/tests/test_he_retem_so_o_colab.py:58` |
| `test_MORDE` | OK | `app/folha/tests/test_l129_fora_da_folha_so_le_a_tarefa.py:90` |
| `test_MORDE_candidato_amplo_novo_e_publicado_sem_travar_a_catraca` | OK | `app/core/tests/test_medida_turno_do_par.py:787` |
| `test_MORDE_chamada_morta_no_juiz_exige_registro_da_composicao` | OK | `app/core/tests/test_medida_turno_do_par.py:644` |
| `test_MORDE_numero_curado_pede_registro_no_mesmo_commit` | OK | `app/core/tests/test_medida_turno_do_par.py:926` |
| `test_o_leitor_so_le_a_tarefa` | OK | `app/folha/tests/test_l129_fora_da_folha_so_le_a_tarefa.py:79` |
| `test_registro_por_sitio` | OK | `app/ponto/tests/test_contract_no_batida_date.py:466` |
| `test_selo_L129_mantem_a_tarefa_como_origem` | OK | `app/chamados/tests/test_e3_degrau_dono_e_porta.py:375` |
| `test_selo_turno_sem_derivacao_nova` | OK | `app/chamados/tests/test_e3_c8c_sem_banco.py:153` |
| `test_sem_except_pass_novo` | OK | `app/ponto/tests/test_contract_no_except_pass.py:73` |

Também passou `test_o_leitor_le_de_fato_a_porta_da_tarefa`, em `app/folha/tests/test_l129_fora_da_folha_so_le_a_tarefa.py:83`.

Recibo da execução local por AST:

```text
Ran 14 tests in 45.857s
OK
```

Os testes funcionais de B1–B4 e a suíte Django permanecem [nao verificado]. [nao verificado]

## 4. RED dos casos novos

Os motivos abaixo foram conferidos por leitura. A execução contra a BASE cabe ao Code [nao verificado].

| Decisão | Teste | RED esperado na BASE | [nao verificado]
|---|---|---|
| D1 | `test_a11_sem_fim_medido_conserva_agregada_mesmo_com_carimbo` | A derivação pelo carimbo suprime a agregada. Os controles adicionais exigem conservar ambas perante `None` e propagar `ValueError` perante texto inválido. `app/folha/tests/test_dono_cadastral_do_dia.py:501-518` |
| D2 | `test_publicacao_distingue_falta_de_acesso_do_dia_no_app_e_da_lavra` | A publicação da BASE carece do campo `sem_acesso`. O teste cobre DP, editor, app, lavra, ausência de usuário e cardinalidade das consultas de oferta. `app/folha/tests/test_dono_cadastral_do_dia.py:261-300` |

As asserções originais de B1a e B1b foram preservadas. `app/folha/tests/test_dono_cadastral_do_dia.py:216-259`

## 5. Mutantes

Os seis blocos abaixo foram conferidos individualmente com `git apply --check --no-index`, todos com rc 0. A morte pela execução dos respectivos testes permanece [nao verificado]. [nao verificado]

### M-D1

Restaura a derivação pelo carimbo e o tratamento silencioso de erro. Deve derrubar `test_a11_sem_fim_medido_conserva_agregada_mesmo_com_carimbo`. `app/folha/tests/test_dono_cadastral_do_dia.py:501`

```diff
--- a/app/escala/services/cadastro_realidade.py
+++ b/app/escala/services/cadastro_realidade.py
@@ -1122,9 +1122,18 @@
     ids = {int(k) for k in por_colab} | set(cad)
     vinc = _vinculos(sorted(ids), hoje)
     # Só a mesma pendência (EC e mês civil do fim da janela medida) pode
-    # ser representada pela A11 datada. Sem fim medido, conservam-se ambas.
-    medido_ate = d.get('medido_ate')
-    dia_da_lavra = datetime.date.fromisoformat(medido_ate) if medido_ate is not None else None
+    # ser representada pela A11 datada. Lavras antigas só trazem o carimbo.
+    dia_da_lavra = None
+    try:
+        if 'medido_ate' in d:
+            dia_da_lavra = datetime.date.fromisoformat(d['medido_ate'])
+        else:
+            instante = datetime.datetime.fromisoformat(d.get('lavrado_em') or '')
+            if timezone.is_aware(instante):
+                instante = timezone.localtime(instante)
+            dia_da_lavra = instante.date() - datetime.timedelta(days=1)
+    except (TypeError, ValueError, OverflowError):
+        pass
     mes_da_lavra = dia_da_lavra.isoformat()[:7] if dia_da_lavra is not None else None
     ecs_da_lavra = {}
     if dia_da_lavra is not None:
```

### M-D2

Apaga a distinção de permissão da publicação. Deve derrubar o caso novo D2 e B1b. `app/folha/tests/test_dono_cadastral_do_dia.py:261,238`

```diff
--- a/app/folha/portas_retencao.py
+++ b/app/folha/portas_retencao.py
@@ -354,8 +354,7 @@
         registro = publicacao_da_retencao(
             colab, d, portas[data], enderecos=enderecos, vinculo=vinculo, defeito_folga=defeito)
         # O C19 já distinguiu a oferta sem permissão da ação sem destino disponível.
-        registro['sem_acesso'] = (usuario is not None and not para_lavra
-                                  and estado in ('sem_portao', 'sem_acao') and not sem_destino)
+        registro['sem_acesso'] = False
         publicacoes.append(registro)
     return publicacoes
 
```

### M-B1

Restaura a associação entre aviso sem link e falta de acesso, retirando também o aviso individual. RED esperado em B1a e B1b. `app/folha/tests/test_dono_cadastral_do_dia.py:216,238`

```diff
--- a/app/folha/fora_da_folha.py
+++ b/app/folha/fora_da_folha.py
@@ -356,13 +356,11 @@
         _f = _publicacao['fio']
         _links = [link_da_publicacao(_publicacao, destino) for destino in _publicacao['enderecos']]
         _dest = texto_das_portas(_links) if _publicacao['causal'] else DESTRAVA[_f]
-        if _publicacao.get('aviso_cadastral') and _publicacao['sem_acesso']:
+        if _publicacao.get('aviso_cadastral') and not _links:
             _dest = 'Sem acesso à tela da ação'
         _out.append({'data': str(d['data']), 'veredito': d['veredito'], 'motivo': d['motivo'],
                      'fio': _f, 'destrava': _dest, 'chamado': _publicacao['fila'],
                      **_publicacao['acao'], 'portas': _links, 'nao_sei': _publicacao['nao_sei']})
-        if 'aviso_cadastral' in _publicacao:
-            _out[-1]['aviso_cadastral'] = _publicacao['aviso_cadastral']
     # DESLIGADO NAO RETEM (LEI-DESLIGADO-NAO-TRAVA, corte Ronald 13/11 11:22): os dias sem decisao dele saem aqui como
     # INFORMATIVO para o DP (rescisao), nunca em `dias` (trava) -- pela porta `folha/export.py::informativo_rescisao`,
     # que pergunta ao MESMO laco do retentor. Nao desligado = lista vazia.
```

### M-B2

Restaura a supressão pelo vínculo de hoje. RED esperado nos controles de identidade de mês, vínculo e fim medidos. `app/folha/tests/test_dono_cadastral_do_dia.py:466,476,485,521,531`

```diff
--- a/app/escala/services/cadastro_realidade.py
+++ b/app/escala/services/cadastro_realidade.py
@@ -1214,11 +1214,7 @@
                 continue
             if cod == 'A11':
                 da_lavra.add(cid)
-                ec_da_lavra = getattr(ecs_da_lavra.get(cid), 'pk', None)
-                ec_medido = (d['ecs_a11'] or {}).get(str(cid)) if 'ecs_a11' in d else ec_da_lavra
-                if ec_da_lavra is not None and ec_medido == ec_da_lavra and any(
-                        a['codigo'] == 'A11' and a['ec_do_dia'] == ec_da_lavra
-                        and a['data'][:7] == mes_da_lavra for a in cad.get(cid, ())):
+                if any(a['codigo'] == 'A11' and a['ec_do_dia'] == v.get('ec_id') for a in cad.get(cid, ())):
                     continue
                 _e = por_cod.setdefault(cod, {'colabs': set(), 'ocorrencias': 0})
                 _e['colabs'].add(cid)
```

### M-B3

Restaura o universo de duas competências. RED esperado em `test_a11_visita_retrato_da_terceira_competencia_aberta` e no controle inicial de `test_a11_para_na_competencia_entregue_sem_pular_para_a_anterior`. `app/folha/tests/test_dono_cadastral_do_dia.py:552,559`

```diff
--- a/app/escala/services/cadastro_realidade.py
+++ b/app/escala/services/cadastro_realidade.py
@@ -648,20 +648,19 @@
     from colaboradores.models import Empresa
     from escala.alimentacao import vinculos_dos_dias
     from folha.models import RetratoFolha
+    from folha.export import competencia_entregue
     from folha.portas_retencao import avisos_cadastrais_da_linha
-    from ponto.services.esmeril_espelho import janelas_da_lista
+    from ponto.services.he_pendente_lavrado import competencias_a_lavrar
 
     emps = Empresa.objects.filter(ativa=True)
     if empresas is not None:
         emps = emps.filter(pk__in=empresas)
     por_dia = {}
     for emp in emps.order_by('pk'):
-        fotos = RetratoFolha.objects.filter(empresa=emp)
-        mais_antiga = fotos.order_by('ano', 'mes').values_list('ano', 'mes').first()
-        if mais_antiga is None:
-            continue
-        for _, fim in janelas_da_lista(emp, hoje, competencia_minima=mais_antiga):
-            foto = fotos.filter(ano=fim.year, mes=fim.month).first()
+        for mes, ano in competencias_a_lavrar(emp, hoje):
+            if competencia_entregue(emp.pk, mes, ano):
+                continue
+            foto = RetratoFolha.objects.filter(empresa=emp, mes=mes, ano=ano).first()
             if foto is None:
                 continue
             for linha in foto.linhas or ():
```

### M-B4

Retira a remoção da A11 obsoleta. RED esperado em `test_a11_lavrada_e_c9_divergentes_leem_o_juiz_atual`. `app/folha/tests/test_dono_cadastral_do_dia.py:573`

```diff
--- a/app/escala/services/cadastro_realidade.py
+++ b/app/escala/services/cadastro_realidade.py
@@ -1337,8 +1337,6 @@
         for a in assinaturas:
             if a['codigo'] == 'C14' and not cadastro_do_dia(cid, dia)['sem_vinculo_no_dia']:
                 cad[cid].remove(a)
-            elif a['codigo'] == 'A11' and dono is not None and dono != 'CADASTRO':
-                cad[cid].remove(a)
             else:
                 a['dono_do_dia'] = dono
         if not cad[cid]:
```

## 6. Entrega para certificação

A construção está nos quatro arquivos autorizados. A sintaxe dos quatro foi conferida por AST. Os 13 vermelhos de x_4 passaram na conferência local fora do Django, conforme seção 3.

RED funcional, morte dos mutantes funcionais, suíte integral e resultado em produção [nao verificado]. [nao verificado]

**LEI-AKITA:** origem=publicacoes_dos_dias e medido_ate da lavra, testemunha=publicacao do dia e lavra do esmeril, RED=13 vermelhos de x_4 mais os dois casos novos, quem-mais-le=retenção individual, lista do admin e Retrato, juizes novos=0, padrao=juiz unico. `app/folha/portas_retencao.py:322-360`, `app/escala/services/cadastro_realidade.py:1125-1135`, `app/ponto/services/esmeril_espelho.py:250-279`.

## 18/12 22:37 · sessao 87b1e27b240e · UI-GAVETA-ESCRITOR-UNICO · leitura · origem=Code

RESUMO: achado | proximo: rodar a sonda por --sonda e conferir os candidatos | onde: app/holerite/views.py:1664-1668

## Alcance da medida

| Medida | Trilha disponível |
|---|---|
| Lotes publicados | `LoteHolerite.publicado_em` e auditoria de conclusão. `app/holerite/models.py:25-30`, `app/holerite/management/commands/processar_lote_holerite.py:131-155` |
| Pares entre empresas | Disparos de prévia e publicação. A autoria registrada corresponde ao autor do upload. `app/holerite/views.py:1664-1668,1723-1725` |
| Republicações | Sobreposição de colaboradores na mesma competência. O motor pula recibos anteriormente publicados. `app/holerite/motor.py:339-376` |
| Substituições | Carimbo de substituição e auditoria avulsa. Esta última perde a referência ao lote quando apaga o documento anterior. `app/holerite/models.py:154-159`, `app/holerite/views.py:1184-1191` |
| Postos | Histórico com colaborador, posto, motivo, autor e instante da operação. `app/colaboradores/models.py:565-589` |

A abertura da gaveta e a empresa efetivamente exibida no momento do clique não ficam registradas pelas portas examinadas. A causalidade da falha em produção permanece [nao verificado]. `app/holerite/views.py:354-360,1700-1713`, `app/templates/core/_drawer_generico.html:12-39`

## Gravidade dos holerites

**Sim, com ressalva quanto ao formato.** Publicar o lote A enquanto a gaveta apresenta B continua usando o arquivo e a competência de A. O motor identifica o destinatário pelo conteúdo do documento. No formato Domínio, usa nome completo e CNPJ quando presente. No configurável, pode usar CPF e CNPJ. `app/holerite/views.py:1700-1713`, `app/holerite/management/commands/processar_lote_holerite.py:86-94`, `app/holerite/motor.py:163-170,215-259`

O documento é gravado para o colaborador encontrado pelo motor, e a consulta do titular utiliza esse vínculo. Isso reduz a gravidade específica da troca de empresa na gaveta. Correção do conteúdo, competência e intenção da publicação em produção [nao verificado]. `app/holerite/motor.py:490-511`, `app/holerite/views.py:1218-1250`

## Sonda

Janela móvel de 90 dias, pares distintos com intervalo estritamente inferior ao solicitado e dias de operação no calendário local. O wrapper já seleciona o tenant `juliani`. `bin/sonda_leitura.sh:235-240`, `app/config/settings/base.py:94-96`

O script abaixo segue o envelope de leitura de `x_2`. Sua execução em produção permanece [nao verificado].

```python
import io
import logging
import re
import signal
from collections import Counter, defaultdict, deque
from contextlib import redirect_stdout, redirect_stderr
from datetime import timedelta

from django.db import connection, transaction
from django.utils import timezone


AGORA = timezone.now()
INICIO = AGORA - timedelta(days=90)


class LimiteTempo(BaseException):
    pass


class LimiteConsultas(BaseException):
    pass


class SQLProibido(BaseException):
    pass


class PortaIncorreta(Exception):
    pass


class TrilhaInsuficiente(Exception):
    pass


class TrilhaInvalida(Exception):
    pass


class SaidaReservada(io.TextIOBase):
    def write(self, texto):
        return len(texto)


def erro(nome, exc):
    print(f"{nome} ERRO {type(exc).__name__}")


def executar(nome, funcao):
    consultas = 0
    falha_sql = None
    anterior = signal.getsignal(signal.SIGALRM)
    nivel_log = logging.root.manager.disable

    def expirar(signum, frame):
        raise LimiteTempo()

    def limitar(execute, sql, params, many, context):
        nonlocal consultas, falha_sql
        consultas += 1
        try:
            if consultas > 500:
                raise LimiteConsultas()
            if re.search(
                r"\bFOR\s+(?:UPDATE|NO\s+KEY\s+UPDATE|SHARE|KEY\s+SHARE)\b"
                r"|\bPG_(?:TRY_)?ADVISORY_\w+\b",
                str(sql), re.IGNORECASE,
            ):
                raise SQLProibido()

            # app/chamados/management/commands/diff_e3_sombra.py:30-38
            return somente_leitura(execute, sql, params, many, context)
        except BaseException as exc:
            falha_sql = exc
            raise

    try:
        signal.signal(signal.SIGALRM, expirar)
        signal.setitimer(signal.ITIMER_REAL, 20)
        logging.disable(logging.CRITICAL)

        with redirect_stdout(SaidaReservada()), \
             redirect_stderr(SaidaReservada()):
            from chamados.management.commands.diff_e3_sombra import (
                somente_leitura,
            )
            from core.observ import engolidos

            antes = engolidos()["total"]

            # bin/sonda_leitura.sh:235-240
            schema = connection.schema_name
            if not schema or schema == "public" or connection.in_atomic_block:
                raise PortaIncorreta()

            with transaction.atomic():
                with connection.cursor() as cursor:
                    cursor.execute(
                        "SET TRANSACTION ISOLATION LEVEL "
                        "REPEATABLE READ, READ ONLY"
                    )
                    cursor.execute("SET LOCAL statement_timeout = '5s'")
                    cursor.execute("SET LOCAL lock_timeout = '1s'")
                    cursor.execute(
                        "SELECT current_user, "
                        "current_setting('transaction_read_only'), "
                        "current_schema()"
                    )
                    if cursor.fetchone() != ("leitor", "on", schema):
                        raise PortaIncorreta()

                with connection.execute_wrapper(limitar):
                    linhas, pessoas, dias = funcao()

                if falha_sql is not None:
                    raise falha_sql
                if engolidos()["total"] != antes:
                    raise TrilhaInsuficiente()

                transaction.set_rollback(True)

        for rotulo, valores in linhas.items():
            texto = " ".join(f"{k}={v}" for k, v in valores.items())
            print(f"{rotulo} {texto}")
        return pessoas, dias

    except (Exception, LimiteTempo, LimiteConsultas, SQLProibido) as exc:
        erro(nome, exc)
        return None

    finally:
        signal.setitimer(signal.ITIMER_REAL, 0)
        signal.signal(signal.SIGALRM, anterior)
        logging.disable(nivel_log)


def dia(instante):
    return timezone.localdate(instante)


def resumo(pessoas, dias, **contagens):
    return dict(
        contagens,
        colaboradores=len(pessoas),
        dias=len(dias),
    )


def itens_do_lote(lote, estados=None):
    # app/holerite/models.py:23-24
    # app/holerite/motor.py:374-376,391-394
    detalhe = lote["detalhe"]
    itens = detalhe.get("itens") if isinstance(detalhe, dict) else None
    if not isinstance(itens, list):
        return Counter(), False

    pessoas = Counter()
    for item in itens:
        if not isinstance(item, dict):
            raise TrilhaInvalida()
        if estados is not None and item.get("status") not in estados:
            continue
        pessoa = item.get("colaborador_id")
        if pessoa is not None:
            if not isinstance(pessoa, int):
                raise TrilhaInvalida()
            pessoas[pessoa] += 1
    return pessoas, True


def publicados(): [nao verificado]
    from holerite.models import LoteHolerite, Holerite
    from core.models import LogAuditoria

    # app/holerite/models.py:13-30
    datas = dict(
        LoteHolerite.objects.filter(
            publicado_em__range=(INICIO, AGORA) [nao verificado]
        ).values_list("pk", "publicado_em") [nao verificado]
    )

    # app/core/models.py:295-307
    # app/holerite/management/commands/processar_lote_holerite.py:149-155
    auditoria = LogAuditoria.objects.filter(
        modelo="LoteHolerite",
        acao="lote_holerite_publicado",
        criado_em__range=(INICIO, AGORA),
        objeto_id__isnull=False,
    ).order_by("criado_em").values_list("objeto_id", "criado_em")

    for lote, instante in auditoria:
        datas.setdefault(lote, instante)

    # app/holerite/models.py:13-30,53
    lotes = {
        l["pk"]: l
        for l in LoteHolerite.objects.filter(pk__in=datas).values(
            "pk", "empresa_id", "competencia_mes", "competencia_ano",
            "publicado_por_id", "publicado_em", "estado", [nao verificado]
            "total_publicados", "detalhe",
        )
    }

    # app/holerite/models.py:104-114,154-159,173-176
    documentos = list(
        Holerite.objects.filter(lote_id__in=lotes).values_list(
            "pk", "lote_id", "colaborador_id",
            "publicado_em", "substituido_em", [nao verificado]
        )
    )

    existentes = defaultdict(Counter)
    for _, lote, pessoa, _, _ in documentos:
        existentes[lote][pessoa] += 1

    originais = {}
    completos = set()
    for pk, lote in lotes.items():
        esperados, completo = itens_do_lote(lote, {"ok"})
        originais[pk] = esperados | existentes[pk]
        if completo:
            completos.add(pk)

    return datas, lotes, documentos, existentes, originais, completos


def medir_publicados():
    datas, lotes, docs, _, originais, completos = publicados() [nao verificado]
    pessoas = set().union(*(set(c) for c in originais.values()))
    dias = {dia(t) for t in datas.values()}

    return {
        "A_PUBLICADOS": resumo(
            pessoas, dias,
            lotes=len(datas),
            documentos_remanescentes=len(docs),
            lotes_sem_registro=len(datas.keys() - lotes.keys()),
            lotes_sem_placar=len(lotes.keys() - completos),
        )
    }, set(), set()


def pares_temporais(eventos, minutos):
    # Cada evento: (registro, autor, alvo, instante).
    filas = defaultdict(deque)
    pares = set()
    envolvidos = set()
    dias = set()
    limite = timedelta(minutes=minutos)

    for registro, autor, alvo, instante in sorted(
        eventos, key=lambda e: (e[3], e[0])
    ):
        if autor is None or alvo is None:
            continue

        fila = filas[autor]
        while fila and instante - fila[0][2] >= limite:
            fila.popleft()

        for anterior, outro_alvo, outro_instante in fila:
            if anterior != registro and outro_alvo != alvo:
                pares.add(tuple(sorted((anterior, registro))))
                envolvidos.update((anterior, registro))
                dias.update((dia(outro_instante), dia(instante)))

        fila.append((registro, alvo, instante))

    return pares, envolvidos, dias


def medir_pares_lotes():
    from holerite.models import LoteHolerite, Holerite
    from core.models import LogAuditoria
    from django.db.models import Q

    # app/core/models.py:295-307
    # app/holerite/views.py:1664-1668
    jobs = list(
        LogAuditoria.objects.filter(
            modelo="LoteHolerite",
            acao="lote_holerite_job",
            criado_em__range=(INICIO, AGORA),
        ).filter(
            Q(descricao__startswith="Job disparado (previa)")
            | Q(descricao__startswith="Job disparado (publicar)")
        ).values_list("objeto_id", "usuario_id", "criado_em", "descricao")
    )

    # app/holerite/models.py:13-30
    lotes = {
        l["pk"]: l
        for l in LoteHolerite.objects.filter(
            pk__in={j[0] for j in jobs if j[0] is not None}
        ).values("pk", "empresa_id", "detalhe", "publicado_em") [nao verificado]
    }

    eventos = [
        (pk, autor, lotes[pk]["empresa_id"], instante)
        for pk, autor, instante, _ in jobs if pk in lotes
    ]

    pares, envolvidos, dias = pares_temporais(eventos, 10)

    pessoas = set()
    sem_placar = 0
    for pk in envolvidos:
        contagem, completo = itens_do_lote(lotes[pk])
        pessoas.update(contagem)
        sem_placar += int(not completo)

    # app/holerite/models.py:104-107,173-176
    pessoas.update(
        Holerite.objects.filter(lote_id__in=envolvidos)
        .values_list("colaborador_id", flat=True)
        .distinct()
    )

    return {
        "A_PARES_JOBS_EMPRESAS_10MIN": resumo(
            pessoas, dias,
            jobs=len(jobs),
            jobs_previa=sum(
                j[3].startswith("Job disparado (previa)") for j in jobs
            ),
            jobs_publicacao=sum(
                j[3].startswith("Job disparado (publicar)") for j in jobs
            ),
            pares=len(pares),
            lotes_envolvidos=len(envolvidos),
            jobs_sem_lote=sum(pk not in lotes for pk, _, _, _ in jobs),
            jobs_sem_autor=sum(autor is None for _, autor, _, _ in jobs),
            jobs_sem_empresa=sum(alvo is None for _, _, alvo, _ in eventos),
            lotes_envolvidos_sem_placar=sem_placar,
        )
    }, pessoas, dias


def medir_reprocessamentos():
    datas, lotes, _, _, originais, completos = publicados() [nao verificado]

    anteriores = defaultdict(set)
    pares = set()
    pessoas = set()
    dias = set()
    lotes_anteriores = set()

    for pk in sorted(lotes, key=lambda k: (datas[k], k)):
        lote = lotes[pk]
        competencia = (lote["competencia_ano"], lote["competencia_mes"])

        # app/holerite/motor.py:339-376
        repetidos, _ = itens_do_lote(lote, {"ok", "ja_publicado"})

        for pessoa in repetidos:
            for anterior in anteriores[(*competencia, pessoa)]:
                if datas[anterior] < datas[pk]:
                    pares.add((anterior, pk))
                    lotes_anteriores.add(anterior)
                    pessoas.add(pessoa)
                    dias.update((dia(datas[anterior]), dia(datas[pk])))

        for pessoa in originais[pk]:
            anteriores[(*competencia, pessoa)].add(pk)

    return {
        "B_REPROCESSAMENTO_CANDIDATO": resumo(
            pessoas, dias,
            lotes_anteriores=len(lotes_anteriores),
            pares=len(pares),
            lotes_sem_placar=len(lotes.keys() - completos),
            lotes_sem_registro=len(datas.keys() - lotes.keys()),
        )
    }, pessoas, dias


def medir_substituicoes():
    datas, lotes, docs, existentes, originais, completos = publicados() [nao verificado]

    substituidos = set()
    pessoas_substituidas = set()
    dias_substituidos = set()
    documentos_substituidos = 0

    # app/holerite/models.py:154-159
    for _, lote, pessoa, _, substituido_em in docs:
        if substituido_em and datas[lote] < substituido_em <= AGORA:
            substituidos.add(lote)
            pessoas_substituidas.add(pessoa)
            dias_substituidos.update(
                (dia(datas[lote]), dia(substituido_em))
            )
            documentos_substituidos += 1

    # app/holerite/models.py:21-24,173-176
    # app/holerite/motor.py:490-511
    faltantes = set()
    pessoas_faltantes = set()
    dias_faltantes = set()
    documentos_faltantes = 0

    for pk, lote in lotes.items():
        falta = originais[pk] - existentes[pk]
        diferenca = max(
            sum(falta.values()),
            lote["total_publicados"] - sum(existentes[pk].values()),
            0,
        )
        if diferenca:
            faltantes.add(pk)
            pessoas_faltantes.update(falta)
            dias_faltantes.add(dia(datas[pk]))
            documentos_faltantes += diferenca

    from holerite.models import LoteHolerite

    # app/holerite/models.py:45-53
    divergentes = {
        pk for pk, lote in lotes.items()
        if lote["publicado_em"] is not None [nao verificado]
        and lote["estado"] != LoteHolerite.PUBLICADO [nao verificado]
    }
    pessoas_divergentes = set().union(
        *(set(originais[pk]) for pk in divergentes)
    )
    dias_divergentes = {dia(datas[pk]) for pk in divergentes}

    linhas = {
        "B_SUBSTITUIDOS_CARIMBO": resumo(
            pessoas_substituidas, dias_substituidos,
            lotes=len(substituidos),
            documentos=documentos_substituidos,
        ),
        "B_DOCUMENTOS_FALTANTES_CANDIDATO": resumo(
            pessoas_faltantes, dias_faltantes,
            lotes=len(faltantes),
            documentos=documentos_faltantes,
            lotes_sem_placar=len(lotes.keys() - completos),
        ),
        "B_ESTADO_DIVERGENTE_CANDIDATO": resumo(
            pessoas_divergentes, dias_divergentes,
            lotes=len(divergentes),
        ),
        "B_UNIAO_SINAIS": resumo(
            pessoas_substituidas | pessoas_faltantes | pessoas_divergentes,
            dias_substituidos | dias_faltantes | dias_divergentes,
            lotes=len(substituidos | faltantes | divergentes),
        ),
    }

    return (
        linhas,
        pessoas_substituidas | pessoas_faltantes | pessoas_divergentes,
        dias_substituidos | dias_faltantes | dias_divergentes,
    )


def medir_auditoria_avulsa():
    from core.models import LogAuditoria
    from holerite.models import Holerite

    # app/core/models.py:295-307
    # app/holerite/views.py:1184-1191
    # app/holerite/servicos.py:62-71
    trilha = list(
        LogAuditoria.objects.filter(
            modelo="Holerite",
            acao__in=("holerite_substituido_avulso", "holerite_nova_versao"),
            criado_em__range=(INICIO, AGORA),
        ).values_list("objeto_id", "acao", "criado_em")
    )

    # app/holerite/models.py:104-107,173-176
    recuperados = {
        pk: (lote, pessoa)
        for pk, lote, pessoa in Holerite.objects.filter(
            pk__in={r[0] for r in trilha if r[0] is not None}
        ).values_list("pk", "lote_id", "colaborador_id")
    }

    pessoas = {p for _, p in recuperados.values()}
    dias = {dia(t) for _, _, t in trilha}

    return {
        "B_TRILHA_AVULSA_90D": resumo(
            pessoas, dias,
            substituicoes_avulsas=sum(
                acao == "holerite_substituido_avulso"
                for _, acao, _ in trilha
            ),
            eventos_nova_versao=sum(
                acao == "holerite_nova_versao"
                for _, acao, _ in trilha
            ),
            eventos_sem_documento=sum(
                pk not in recuperados for pk, _, _ in trilha
            ),
            documentos_com_lote=len({
                pk for pk, (lote, _) in recuperados.items()
                if lote is not None
            }),
        )
    }, set(), set()


def medir_postos():
    from colaboradores.models import HistoricoVinculo

    # app/colaboradores/models.py:565-589
    campos = (
        "pk", "colaborador_id", "posto_id", "registrado_por_id",
        "motivo", "de", "para", "criado_em",
    )
    historico = list(
        HistoricoVinculo.objects.filter(
            tipo="posto",
            criado_em__range=(INICIO, AGORA),
        ).order_by("criado_em", "pk").values(*campos)
    )

    # app/colaboradores/views.py:693-746,378-379,1523-1528
    motivos = {"vinculo", "desvinculo", "transferencia"}
    gaveta = {"vinculo", "desvinculo"}

    atos = {
        h["pk"]: h for h in historico
        if h["motivo"] in motivos
    }

    def evento(h):
        return (
            h["pk"], h["registrado_por_id"],
            h["posto_id"], h["criado_em"],
        )

    pares, envolvidos, dias_pares = pares_temporais(
        [evento(h) for h in atos.values()], 2
    )

    pares_gaveta, envolvidos_gaveta, dias_gaveta = pares_temporais(
        [evento(h) for h in atos.values() if h["motivo"] in gaveta], 2
    )

    def pessoas_de(registros):
        return {atos[pk]["colaborador_id"] for pk in registros}

    # Uma linha anterior por colaborador para detectar retorno.
    # PostgreSQL: DISTINCT ON no tenant corrente.
    anteriores = list(
        HistoricoVinculo.objects.filter(
            tipo="posto",
            colaborador_id__in=pessoas_de(atos),
            criado_em__lt=INICIO,
        ).order_by(
            "colaborador_id", "-criado_em", "-pk"
        ).distinct("colaborador_id").values(*campos)
    )

    sequencias = defaultdict(list)
    for h in anteriores + historico:
        sequencias[h["colaborador_id"]].append(h)

    desconhecido = object()

    def estado(h):
        if h is None:
            return de

[truncado em 20000 de 25775 caracteres]

## 18/12 22:33 · sessao 63b1576d6818 · PISTA-PESO · leitura · origem=Code

RESUMO: bloqueia 5 | proximo: redesenhar o pouso A | onde: bin/pista_roda.sh:132

**DECIDIDO PELA LEI — PRINCIPIO 7b, MENOS-E-MAIS e LEI-AKITA 1, 7 e 9 — contestável.** Redesenhar o controle do ciclo de vida dos jobs, preservando integralmente os avais. A c4 passou a manter em arquivos informações que o próprio Docker possui, criando novas possibilidades de divergência. `CLAUDE.md:10-34,163-180`; `bin/pista.sh:277-358`; `bin/pista_roda.sh:132-160`.

As referências aos três arquivos novos correspondem ao diff fornecido em x_3. A identidade Git da cópia, a execução dos selos e o comportamento real das pistas estão [nao verificado].

## 1. Julgamento dos cinco bloqueios

| Bloqueio | Classificação | Consequência real |
|---|---|---|
| B1 — término convertido em cancelamento | Regressão introduzida pela recuperação automática. No cancelamento explícito, o predecessor já tinha esse defeito. | Perda do resultado verdadeiro e necessidade de repetir a suíte. `bin/pista.sh:318-344`; `x_7_servidor_hoje.sh:47-54` |
| B2 — lançamento inconclusivo | Regressão. O predecessor recolhia o retorno do `docker run` e seguia para o recibo. | Uma rejeição definitiva pode paralisar a FIFO permanentemente. `x_8_roda_hoje.sh:58-73`; `bin/pista.sh:331-335,437-448` |
| B3 — preparação bloqueada | Defeito preexistente, agravado pela nova exclusão por job. | A preparação já podia prender uma vaga. Agora pode também impedir diretamente o cancelamento e a recuperação. `x_8_roda_hoje.sh:25-52`; `bin/pista_roda.sh:38-95`; `bin/pista.sh:404-425,660-661` |
| B4 — lançamento posterior ao pedido de cancelamento | Defeito preexistente e entrega não cumprida do contrato de cancelamento. | Suíte superada pode nascer depois do pedido, consumir recursos e criar bancos de teste. `x_8_roda_hoje.sh:54-64`; `bin/pista_roda.sh:132-149`; `bin/pista.sh:652-672`; `app/docs/RELATO-ARQUIVO.md:45752` |
| B5 — perda do log | Regressão da coleta. | Pode perder as provas necessárias para certificar uma execução válida. `x_8_roda_hoje.sh:58-64`; `bin/pista_roda.sh:151-160` |

### Pode produzir verde falso? [nao verificado]

- **Rc 130 falso:** a c4 devolve `cancelado`, sem recibo certificável. O cliente tenta recolher o recibo até três vezes e termina como infraestrutura, rc 71. `bin/pista.sh:578-580`; `bin/suite.sh:688-748`.
- **Log incompleto:** se faltar uma prova exigida, o certificador recusa e o cliente pode tentar a outra pista. Se todas as provas estiverem presentes, o certificador pode aceitar mesmo com linhas diagnósticas ausentes. `bin/pista_certifica.sh:48-119`; `bin/suite.sh:792-805,638-656`.
- **Verde falso efetivo decorrente dos cinco achados:** [nao verificado]. O certificador verifica identidade, camadas, seleção da inteira, contagem de testes, rc e OOM. A integridade integral do transporte do log está fora dessas verificações. `bin/pista_certifica.sh:48-111`.

O dano demonstrável predominante é de disponibilidade e perda de evidência. B2 e B3 ainda podem produzir paralisação persistente da pista. O PRINCIPIO manda bloquear regressões mesmo quando o certificador protege o resultado final. `CLAUDE.md:163-167`.

## 2. A menor entrega que cumpre o aval

| Obrigação | Entrega mínima |
|---|---|
| Admissão por peso | Peso persistido, padrão 8, reserva indivisível, capacidade respeitada e fila ordenada. `x_4_backlog.txt:1`; `bin/pista.sh:437-448` |
| Versionamento | Par servidor/executor no repositório, instalado nas duas pistas com identidade conferida. `x_5_avais.txt:1-2` |
| Retenção | Arquivar os terminados antigos, conservar consultas por ID. Manter o limite técnico de 200 da decisão anterior. `x_5_avais.txt:2`; `x_6_decisao_anterior.md:35` |
| Cancelamento | Cumprir o contrato anterior, incluindo limpeza exclusiva dos bancos, rc 130, ID exato e auditoria. `app/docs/RELATO-ARQUIVO.md:45752` |
| Instalação e volta | Drenagem comprovada, troca segura e restauração dos recibos. A automação integral dessa operação administrativa é uma escolha técnica. `x_6_decisao_anterior.md:34`; `bin/pista.sh:784-838` |

A recuperação de reservas abandonadas é necessária para o progresso da admissão. O lançamento de recuperadores destacados por consultas de `ping`, `estado` e `espera` é mecanismo novo que pode sair. `bin/pista.sh:404-434`; `CLAUDE.md:175-180`.

O PRONTO integral da obra ainda inclui a atualização do cliente, NOC e vercodex, além das quatro medidas por pista nas duas horas anteriores e posteriores. `x_4_backlog.txt:1`.

## 3. Desenho com menos estados

**Usar o Docker como autoridade sobre existência, execução e término do container da suíte.** Os arquivos continuam necessários para a fila anterior ao nascimento do container, a reserva de capacidade e os recibos históricos. `CLAUDE.md:10-29`; `bin/pista.sh:141-160,277-316,437-448`.

Proponho separar `docker create` de `docker start`. O construtor deve comprovar as garantias dessa separação no daemon real [nao verificado].

1. Aceitar o pedido e persistir identidade, ordem e peso.
2. Reservar o peso atomicamente antes da preparação.
3. Criar um container identificado pelo ID exclusivo do Docker, nome `pista_<id>` e rótulo do job.
4. Autorizar o início sob a mesma exclusão que publica o cancelamento.
5. Recolher o término pelo estado do container, incluindo ExitCode e OOM.
6. Recolher o log completo com retorno conferido. Persistir o recibo antes de remover o container.
7. Concluir a limpeza e publicar `rc` como último ato terminal.

Esse desenho substitui as transições atuais distribuídas entre lançamento, coleta, publicação e limpeza. `bin/pista_roda.sh:113-173`; `bin/pista.sh:277-395`.

### Marcas que podem desaparecer

| Marca da c4 | Substituição proposta |
|---|---|
| `lancamento`, `lancado` | Container criado, identificado e consultável. |
| `coleta` | Estado terminal comprovado pelo Docker. |
| `resultado` | Recibo persistido antes da remoção da fonte. |
| `limpeza` | Publicação do `rc` somente após concluir a limpeza. |
| `preparo` | Caminho exclusivo do worktree e limpeza pelo Git. |
| `dados_suite` | Metadados imutáveis do container necessários ao recibo. |

Fontes das marcas substituídas: `bin/pista.sh:245-344,369-383,437-448`; `bin/pista_roda.sh:91-95,135-159`.

Conservar `peso`, `ordem`, `dono`, `inicio`, `resumo`, `log`, `fim`, `rc` e uma marca de cancelamento pendente. A marca `cancelando` ainda tem função própria: impedir novo início após a aceitação de um cancelamento cuja limpeza falhou. `bin/pista_roda.sh:33-36`; `bin/pista.sh:652-675`.

### O efeito sobre os bloqueios

- **B1:** desaparece a dependência da marca `coleta`. Um container terminado permite recolher o resultado. `bin/pista.sh:318-327`.
- **B2:** desaparece a dependência de um futuro `lancado`. Uma criação definitivamente recusada pode terminar como infraestrutura. Uma resposta inconclusiva continua exigindo confirmação segura. `bin/pista.sh:331-335`.
- **B3:** exige solução adicional de prazo e encerramento dos subprocessos de preparação. `bin/pista_roda.sh:38-95`.
- **B4:** fecha mediante exclusão entre a publicação do cancelamento aceito e a autorização efetiva de início. `bin/pista_roda.sh:132-149`; `bin/pista.sh:652-672`.
- **B5:** fecha pela coleta conferida, retomável enquanto o container existir. `bin/pista_roda.sh:151-160`.

O comportamento de uma criação atrasada, de um `start` inconclusivo e da remoção concorrente pelo daemon instalado permanece [nao verificado]. Um container apenas criado deve permanecer incapaz de executar sem nova autorização. Essa propriedade é o RED central do redesenho.

## 4. Brief do construtor

### Decisões numeradas

1. **Admissão:** conservar a reserva atômica da c4, FIFO, padrão 8, ID exclusivo e recusa de peso impossível. Manter as operações demoradas fora de `.admissao`. `bin/pista.sh:437-448,486-539`.

2. **Ciclo de vida:** implementar o desenho `create`/`start`, usando a identidade imutável do container. A ausência inconclusiva de container ou uma operação de início ainda possível conserva a reserva. `bin/pista.sh:331-344`; `CLAUDE.md:10-17`.

3. **Recibo:** recolher o rc real e o log antes de destruir sua fonte. Uma suíte efetivamente terminada conserva seu resultado. Falhas de infraestrutura usam rc 71. O rc 130 representa cancelamento concluído. `bin/suite.sh:741-748,799-805`; `app/docs/RELATO-ARQUIVO.md:45752`.

4. **Cancelamento:** publicar a aceitação somente sob a exclusão que autoriza o início. Se a operação estiver inconclusiva, informar falha e conservar a reserva. Consultar término antes de cancelar, limpar exclusivamente os bancos do ID e retomar limpezas pendentes. `bin/pista.sh:350-357,632-675`.

5. **Preparação:** conservar a serialização da preparação da imagem e do Git. Estabelecer prazo para cada operação, inclusive seus descendentes. Capturar camadas e identidade da imagem de maneira consistente e executar pelo ID capturado. `bin/pista_roda.sh:53-95,137-147`.

6. **Recuperação:** aproveitar o executor da cabeça da fila e a espera pelo próprio job para reconciliar abandonados comprovados. Retirar o disparo indiscriminado de processos destacados a cada consulta. `bin/pista.sh:398-434`; `CLAUDE.md:175-180`.

7. **Histórico:** manter `runs`, `runs_antigos`, os 200 terminados visíveis e as consultas concorrentes por ID exato. A retenção deve tornar suficiente a varredura dos jobs ativos e do histórico recente, sem processo por entrada. `bin/pista.sh:457-483,541-610`.

8. **Instalação e volta:** substituir a descoberta heurística de produtores via `/proc` por procedimento administrativo com barreira efetivamente comprovada. Uma pista por vez, hashes conferidos, drenagem, backup e restauração sem sobrescrita. Preservar as consultas durante a manutenção prevista. A disponibilidade desse mecanismo administrativo nas pistas está [nao verificado]. `bin/pista.sh:696-838`; `bin/suite.sh:637-656`.

9. **Certificação:** preservar o cliente e o certificador atuais neste pouso. A certificação em parallel 8 continua obrigatória pelo aval, independentemente dos campos que o certificador utiliza como provas. `x_4_backlog.txt:1`; `bin/pista_certifica.sh:7-13`; `bin/suite.sh:815-819`.

### RED e mutantes

| Caso RED | Mutante que deve morrer |
|---|---|
| Em 10 núcleos, 8+2 entra e 8+8 espera. Pedidos simultâneos preservam reserva e unicidade. | Conferir capacidade fora da exclusão. `bin/pista.sh:437-448,503-539` |
| Cabeça de peso 8 impede ultrapassagem pelo pedido de peso 2, inclusive na virada do ano. | Admitir qualquer pedido que couber. `bin/pista.sh:141-160,437-448` |
| Morte após término real verde ou vermelho, antes de recolher o recibo. | Recuperar pela ausência de marca de coleta. `bin/pista.sh:318-327` |
| Criação recusada definitivamente, morte antes da criação e criação atrasada. | Bloquear para sempre aguardando nascimento ou liberar peso com início ainda possível. `bin/pista.sh:331-335` |
| Morte durante `worktree add` e transferência de imagem. | Conservar descritores em subprocesso sem prazo. `bin/pista_roda.sh:38-95` |
| Cancelamento aceito imediatamente antes do início, limpeza falha e repetição. | Autorizar início fora da exclusão do cancelamento. `bin/pista_roda.sh:132-149` |
| Cancelar job já terminado. Cancelar em voo preservando bancos de IDs vizinhos. | Gravar cancelamento antes de consultar término ou usar prefixo no SQL. `bin/pista.sh:350-357,670-672` |
| Falha de coleta do log de uma suíte verde, seguida de nova coleta íntegra e certificação. | Ignorar falha da coleta e remover a fonte. `bin/pista_roda.sh:151-160` |
| Arquivamento concorrente com `espera` e `log`, incluindo ID legado. | Consultar somente `runs`. `bin/pista.sh:91-98,561-610` |
| Fechamento, produtor legado suspenso, falha na troca e volta com colisão. | Trocar executor antes da drenagem ou sobrescrever histórico. `bin/pista.sh:784-838` |

Os casos de Docker devem distinguir duas provas: intercalamento determinístico nos dublês e comportamento efetivo do daemon nos pontos de criação, início e término. `CLAUDE.md:165-167`; `bin/tests/test_pista_admissao.sh:597-668`.

### Arquivos e supressões propostas

- `bin/pista.sh` — simplificar admissão, recibo, cancelamento e retenção.
- `bin/pista_roda.sh` — substituir o ciclo atual de lançamento e coleta.
- `bin/tests/test_pista_admissao.sh` — adaptar os casos às propriedades do novo desenho.
- `app/docs/PISTA.md` — registrar o procedimento administrativo e os limites do instrumento. `app/docs/PISTA.md:174-179`.

Retirar as marcas substituídas da seção 3, o mecanismo `--recupera` destacado e a automação de drenagem baseada em `/proc`. `bin/pista.sh:404-434,696-838,843-855`.

### Fila como limite declarado

| Limite | Tratamento |
|---|---|
| Daemon sem resposta e estado inconclusivo | Intervenção operacional com reserva conservada. Liberação somente após prova. `bin/pista.sh:331-335` |
| Limpeza recusada por permissões do host | Informar o passo e conservar a possibilidade de retomada. Permissões reais [nao verificado]. `bin/pista.sh:245-275` |
| Redução de capacidade durante execução | Suspender novas admissões quando a soma não couber. Variação real de capacidade [nao verificado]. `bin/pista.sh:177-184,437-448` |
| Estimativa ponderada, painéis e tratamento explícito de cancelamento pelo cliente | Pouso B e entrega dos painéis. `bin/suite.sh:496-547`; `x_4_backlog.txt:1` |

Qualquer limite que permita excesso de peso, lançamento após cancelamento aceito ou recibo verde sem provas permanece bloqueador pelo PRINCIPIO. `CLAUDE.md:163-167`. [nao verificado]

O rito é RED evidenciado, censo, mutantes, inteira de pouso, verificação e opus final com APROVA-DIFF. Os mutantes entram na cadeia que abre o opus final, conforme o corte vigente. `CLAUDE.md:171-174,306-307`; `app/docs/CORTES.md:720`.

## 5. Perguntas de lei

**0.**

- O PRINCIPIO define quais achados bloqueiam. `CLAUDE.md:163-169`.
- MENOS-E-MAIS determina a simplificação técnica. `CLAUDE.md:175-180`.
- A LEI-AKITA define origem, autoridade, escritor único e escopo literal. `CLAUDE.md:10-34`.
- A PARADA 5 atribui a decisão de implementação ao Code. `.claude/skills/paradas-e-avais/SKILL.md:40-46`.
- O contrato existente determina o comportamento do cancelamento. `app/docs/RELATO-ARQUIVO.md:45752`.

O gatilho literal do LAÇO por repetição do arquivo não ocorreu entre os dois laudos fornecidos. A repetição de falhas na inteira está [nao verificado]. `CLAUDE.md:212-219`.

Impacto em colaboradores e minutos por competência, frequência dos cinco defeitos nas pistas e medidas de disponibilidade e produtividade: [nao verificado]. A medida operacional continua devida pelo aval. `app/docs/CORTES.md:717`; `x_4_backlog.txt:1`.

**Próximo passo:** entregar ao construtor o brief do redesenho, começando pela prova de criação separada do início e pela recuperação do resultado de um container já terminado. São as duas propriedades que eliminam a origem dos estados artificiais da c4. `bin/pista.sh:318-344`; `bin/pista_roda.sh:132-160`.

Nenhum arquivo foi criado, editado ou apagado.

## 18/12 22:30 · sessao 799b15e79b22 · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

RESUMO: vermelho | proximo: integrar a resposta do juiz ao motor e ao oráculo, completar os REDs e certificar | onde: app/ponto/juiz_batida.py:233

## 1. Entrega parcial

Construí a primeira parte da fatia 2, correspondente à decisão financeira do intervalo pela ata, quando acompanhada da testemunha temporal necessária. A decisão está dentro do juiz existente, acessível por `periodos_do_dia`. Nenhuma alteração financeira foi ativada nos consumidores. (`app/ponto/juiz_batida.py:233,426,658`)

A obra permanece aberta. O requisito de eliminar as derivações próprias do motor ainda não foi cumprido. (`app/ponto/motor_calculo_v2.py:3068,3530`)

### Arquivos alterados

| Arquivo | Alteração |
|---|---|
| `app/ponto/juiz_batida.py:225` | Resposta explícita de conservação da main, com classe e quantidades financeiras indeterminadas. |
| `app/ponto/juiz_batida.py:233` | Decisão por pausa, cadastro do dia, testemunhas reais, desconto incidente, déficit, abatimento noturno e atribuição. |
| `app/ponto/juiz_batida.py:426` | Extensão compatível da assinatura de `periodos_do_dia` por `contexto_intervalo`. |
| `app/ponto/tests/test_intervalo_nucleo_f2.py:35` | 30 métodos de teste, com relógio congelado. |

A bateria inicial foi escrita antes da implementação da decisão. Acrescentei guardas durante o refinamento, incluindo a compatibilidade da leitura nominal legada. (`app/ponto/tests/test_intervalo_nucleo_f2.py:185,277`)

## 2. Cobertura construída

| Regra | Teste | [nao verificado]
|---|---|
| RED 1 e 2, B1 fixo diurno e noturno | `test_intervalo_nucleo_f2.py:92,100` |
| RED 3 e 4, déficit exato de dois minutos | `test_intervalo_nucleo_f2.py:105,111` |
| RED 7, 8, 13 e 14, interseção da pausa fixa | `test_intervalo_nucleo_f2.py:116,124,154` |
| RED 9, uma ponta sem validação | `test_intervalo_nucleo_f2.py:129` |
| RED 10, duas marcas abaixo do piso | `test_intervalo_nucleo_f2.py:136` |
| RED 11 e 12, duração escalar noturna e jornada curta | `test_intervalo_nucleo_f2.py:144,150` |
| Duas pausas e segundos reais | `test_intervalo_nucleo_f2.py:160` |
| Flag histórica adiada | `test_intervalo_nucleo_f2.py:168` |
| Cadastros diferentes em dias consecutivos | `test_intervalo_nucleo_f2.py:174` |
| Lacunas da distribuição escalar | `test_intervalo_nucleo_f2.py:198,316` |
| Conservação L-084, crédito aberto e destinatário | `test_intervalo_nucleo_f2.py:209` |
| Dispensa, validação e insuficiência da testemunha | `test_intervalo_nucleo_f2.py:222,231,244` |
| SDF exclusivamente por nome, sem reconhecimento cadastral | `test_intervalo_nucleo_f2.py:288` |

Os testes acima exercitam a resposta do juiz. Seus efeitos nas rubricas pagas pelo motor e pelo oráculo permanecem [nao verificado]. [nao verificado]

### Sete casos do laço c71

| Caso | Situação |
|---|---|
| B1a | Releitura v3 integral [nao verificado]. |
| B1b | Pontualidade legada [nao verificado]. |
| B1c | Leitura nominal legada e conservação L-084, `test_intervalo_nucleo_f2.py:277`. Valoração integral pendente. |
| B2 | Contagem de julgamentos produtivos [nao verificado]. |
| B3 | Guarda contra contexto de outro dia, `test_intervalo_nucleo_f2.py:261`. Herança pelo motor pendente. |
| B4 | Respeito à recusa já publicada, `test_intervalo_nucleo_f2.py:253`. Precedência entre duas atas pela porta real pendente. | [nao verificado]
| 90 minutos de HE | Insumos da decisão, `test_intervalo_nucleo_f2.py:269`. HE pelo escritor real pendente. |

## 3. Mapa do motor antes e depois

Os quatro sítios abaixo continuam pendentes de migração.

| Sítio | Antes | Depois |
|---|---|---|
| `motor_calculo_v2.py:2058` | Mínimo aplicável | Idêntico |
| `motor_calculo_v2.py:3068` | Desconto e déficit 12x36 | Idêntico |
| `motor_calculo_v2.py:3530` | Desconto e déficit Comercial | Idêntico |
| `motor_calculo_v2.py:1089` | Abatimento noturno por segmentos | Idêntico |

**Contagem do núcleo no motor: 4 → 4.** O destino exigido pelo corte continua sendo zero derivações próprias da pausa. (`app/docs/CORTES.md:767`)

Outras três derivações identificadas pertencem às demais fatias.

- Crédito aberto, `app/ponto/motor_calculo_v2.py:2838`.
- Pausa interna no Partido, `app/ponto/motor_calculo_v2.py:3205`.
- Déficit dos vãos no Partido, `app/ponto/motor_calculo_v2.py:3286`.

O transporte pelo motor continua pendente em `app/ponto/motor_calculo_v2.py:664,2741`. Os escritores existentes de segmentos, base HE e noturno continuam nas linhas `2087,1987,1114`.

## 4. Quem mais lê

| Função | Leitores identificados |
|---|---|
| `periodos_do_dia` | Motor, `app/ponto/motor_calculo_v2.py:664` |
| | Pareamento, `app/ponto/turnos.py:1645` |
| | Chamados, `app/chamados/juizes.py:1107` |
| | Cadastro × Realidade, `app/escala/services/cadastro_realidade.py:301` |
| | Exportação, `app/folha/export.py:1330` |
| `_decisao_intervalo_da_ata` | `app/ponto/juiz_batida.py:658` |
| `_conservar_intervalo` | `app/ponto/juiz_batida.py:233,460` |

A leitura financeira adicional exige contexto explícito. O retorno legado e `com_intervalo=False` têm guarda de compatibilidade em `app/ponto/tests/test_intervalo_nucleo_f2.py:185`.

LEI-AKITA: origem=ponto/juiz_batida.py::periodos_do_dia, testemunha=DNA do vínculo e batidas apuráveis, RED=ponto/tests/test_intervalo_nucleo_f2.py, quem-mais-le=censo acima, juizes novos=0, padrao=juiz unico.

## 5. Mutantes para certificação pelo Code

Os diffs seguintes foram conferidos com `git apply --check` sobre a candidata. A coluna de testes indica a falha esperada por inspeção do código. A morte efetiva dos mutantes permanece [nao verificado]. [nao verificado]

Cada bloco deve ser aplicado individualmente. [nao verificado]

### M01 — B1 retorna desconto zero e déficit nominal

Teste `test_red_01_b1_fixa`, linha 92. [nao verificado]

```diff
--- a/app/ponto/juiz_batida.py
+++ b/app/ponto/juiz_batida.py
@@ -369,8 +369,8 @@
                 pausa['estado'] = 'DISPENSADA' if pausa['dispensas'] else 'SEM_INSTANTE'
                 return _conservar_intervalo('LAMPADA_ACESA_SEM_INSTANTE', julgadas)
             if not li and not lf:
-                pausa['estado'] = 'B1'
-                pecas = (janela,)
+                pausa['estado'] = 'UMA_PONTA'
+                pecas = ()
             elif li != lf:
                 pausa['estado'] = 'UMA_PONTA'
                 if chaves in contexto['pausas_validadas']:
```

### M02 — Zera déficit até dez minutos

Testes `test_red_03_batida_58_sem_tolerancia` e `test_red_04_batida_58_noturna`, linhas 105 e 111. [nao verificado]

```diff
--- a/app/ponto/juiz_batida.py
+++ b/app/ponto/juiz_batida.py
@@ -400,6 +400,8 @@
                     return _conservar_intervalo('MINIMO_SUBLEGAL_AJUSTE_NAO_COMPROVADO', julgadas)
                 pausa['devido'] = devido_total if len(pausas) == 1 else n
                 deficit = max(0.0, pausa['devido'] - desconto_base)
+                if deficit <= 10:
+                    deficit = 0.0
                 if deficit > 0 and base <= 240:
                     return _conservar_intervalo('DEFICIT_DIA_CURTO_SEM_REGRA_ESPECIFICA', julgadas)
             noturno = minutos_noturnos_dos_intervalos(e, s, recorte, prorrogacao=prorrogacao)
```

### M03 — Reconhece par abaixo do piso

Teste `test_red_10_piso_do_par_de_dois_minutos`, linha 136. [nao verificado]

```diff
--- a/app/ponto/juiz_batida.py
+++ b/app/ponto/juiz_batida.py
@@ -380,7 +380,7 @@
                 ini, fim = instantes[a], instantes[z]
                 if ini > fim:
                     return _conservar_intervalo('PONTAS_DA_PAUSA_INVERTIDAS', julgadas)
-                if (fim - ini).total_seconds() < PISO_INTERVALO_SEGUNDOS:
+                if (fim - ini).total_seconds() < 0:
                     pausa['estado'] = 'ABAIXO_PISO'
                     pecas = ()
                 else:
```

### M04 — Uma ponta recebe valoração B1

Teste `test_red_09_uma_ponta_pergunta`, linha 129. [nao verificado]

```diff
--- a/app/ponto/juiz_batida.py
+++ b/app/ponto/juiz_batida.py
@@ -372,10 +372,10 @@
                 pausa['estado'] = 'B1'
                 pecas = (janela,)
             elif li != lf:
-                pausa['estado'] = 'UMA_PONTA'
+                pausa['estado'] = 'B1'
                 if chaves in contexto['pausas_validadas']:
                     return _conservar_intervalo('VALIDADA_SEM_PAR_APURAVEL', julgadas)
-                pecas = ()
+                pecas = (janela,)
             else:
                 ini, fim = instantes[a], instantes[z]
                 if ini > fim:
```

### M05 — Deduz janela fixa inteira

Testes das linhas 116, 124, 154 e 269. [nao verificado]

```diff
--- a/app/ponto/juiz_batida.py
+++ b/app/ponto/juiz_batida.py
@@ -388,7 +388,7 @@
                     pecas = ((ini, fim),)
                     pausa['gozo'] = pecas
 
-            recorte = MotorBase._intervalos_na_janela(e, s, pecas)
+            recorte = pecas if pausa['estado'] == 'B1' else MotorBase._intervalos_na_janela(e, s, pecas)
             recorte_base = MotorBase._intervalos_na_janela(e, s_he, recorte)
             desconto = MotorBase._intra_real(recorte)
             desconto_base = MotorBase._intra_real(recorte_base)
```

### M06 — Deduz duração até quatro horas

Teste `test_red_12_duracao_ate_quatro_horas`, linha 150. [nao verificado]

```diff
--- a/app/ponto/juiz_batida.py
+++ b/app/ponto/juiz_batida.py
@@ -323,7 +323,7 @@
                              devido=nominal, estado='B1', gozo=(), batidas=(), dispensas=(), janela=None,
                              flag_indenizavel=te.intervalo_indenizavel, segmentos=(),
                              desconto=0.0, desconto_base=0.0, deficit=0.0, desconto_noturno=0.0))
-        if bruto > 240:
+        if bruto > 0:
             mista = 0 < n_bruto < bruto
             if s_he != s:
                 outras = ('DURACAO_SEM_DISTRIBUICAO_NOTURNO',) if mista else ()
```

### M07 — Conserva noturno bruto após desconto escalar integralmente noturno

Teste `test_red_11_duracao_inteiramente_noturna_sem_segmento_fabricado`, linha 144. [nao verificado]

```diff
--- a/app/ponto/juiz_batida.py
+++ b/app/ponto/juiz_batida.py
@@ -333,7 +333,7 @@
             if nominal > bruto:
                 return _conservar_intervalo('DURACAO_MAIOR_QUE_PRESENCA', julgadas)
             julgadas[0].update(desconto=float(nominal), desconto_base=float(nominal),
-                               desconto_noturno=float(nominal) if n_bruto == bruto else 0.0)
+                               desconto_noturno=0.0)
     else:
         marcos = celula.dna['marcos']
         if any(bool(marcos.get(a)) != bool(marcos.get(z)) for a, z in CelulaDia.PARES_PAUSA_DNA):
```

### M08 — Permite nova valoração de L-084

Testes das linhas 209 e 277. [nao verificado]

```diff
--- a/app/ponto/juiz_batida.py
+++ b/app/ponto/juiz_batida.py
@@ -264,9 +264,7 @@
         return _conservar_intervalo('CONTEXTO_INTERVALO_INCOMPLETO')
     if contexto['familia'] not in ('comercial', '12x36'):
         return _conservar_intervalo('FAMILIA_FORA_DA_FATIA_2')
-    if contexto['cadastro_descreve'] is False:
-        return _conservar_intervalo('L084_COM_PAUSA')
-    if contexto['cadastro_descreve'] is not True:
+    if contexto['cadastro_descreve'] is None:
         return _conservar_intervalo('L084_SEM_MARCOS')
     if contexto['destinatario_unico'] is not True:
         return _conservar_intervalo('SEM_DESTINATARIO_UNICO_DA_PAUSA')
```

### M09 — Ativa a flag histórica sem fundamento cadastral

Teste `test_flag_historica_adiada`, linha 168. [nao verificado]

```diff
--- a/app/ponto/juiz_batida.py
+++ b/app/ponto/juiz_batida.py
@@ -369,8 +369,8 @@
                 pausa['estado'] = 'DISPENSADA' if pausa['dispensas'] else 'SEM_INSTANTE'
                 return _conservar_intervalo('LAMPADA_ACESA_SEM_INSTANTE', julgadas)
             if not li and not lf:
-                pausa['estado'] = 'B1'
-                pecas = (janela,)
+                pausa['estado'] = 'UMA_PONTA' if te.intervalo_indenizavel else 'B1'
+                pecas = () if te.intervalo_indenizavel else (janela,)
             elif li != lf:
                 pausa['estado'] = 'UMA_PONTA'
                 if chaves in contexto['pausas_validadas']:
```

### M10 — Reconhece SDF pelo nome

Teste `test_nome_sdf_sem_cadastro_nao_dispensa_deficit`, linha 288. [nao verificado]

```diff
--- a/app/ponto/juiz_batida.py
+++ b/app/ponto/juiz_batida.py
@@ -399,7 +399,7 @@
                 if devido_total is None:
                     return _conservar_intervalo('MINIMO_SUBLEGAL_AJUSTE_NAO_COMPROVADO', julgadas)
                 pausa['devido'] = devido_total if len(pausas) == 1 else n
-                deficit = max(0.0, pausa['devido'] - desconto_base)
+                deficit = 0.0 if 'SDF' in te.descricao else max(0.0, pausa['devido'] - desconto_base)
                 if deficit > 0 and base <= 240:
                     return _conservar_intervalo('DEFICIT_DIA_CURTO_SEM_REGRA_ESPECIFICA', julgadas)
             noturno = minutos_noturnos_dos_intervalos(e, s, recorte, prorrogacao=prorrogacao)
```

### M11 — Trunca segundos reais

Teste `test_duas_pausas_e_segundos_reais`, linha 160. [nao verificado]

```diff
--- a/app/ponto/juiz_batida.py
+++ b/app/ponto/juiz_batida.py
@@ -385,7 +385,7 @@
                     pecas = ()
                 else:
                     pausa['estado'] = 'BATIDA'
-                    pecas = ((ini, fim),)
+                    pecas = ((ini.replace(second=0, microsecond=0), fim.replace(second=0, microsecond=0)),)
                     pausa['gozo'] = pecas
 
             recorte = MotorBase._intervalos_na_janela(e, s, pecas)
```

### M12 — Ignora a segunda pausa

Testes das linhas 160 e 185. [nao verificado]

```diff
--- a/app/ponto/juiz_batida.py
+++ b/app/ponto/juiz_batida.py
@@ -349,7 +349,7 @@
             else:
                 devido_total = None
 
-        for chaves, par in zip(CelulaDia.PARES_PAUSA_DNA, pausas):
+        for chaves, par in zip(CelulaDia.PARES_PAUSA_DNA, pausas[:1]):
             a, z = chaves
             pi, pf = por_chave[a], por_chave[z]
             n, _ = intervalo_cadastrado(te, dia=celula.data, cadastro=True, pausas=(par,))
```

### M13 — Substitui o DNA do dia pelos horários escalares

Teste `test_dias_consecutivos_cadastro_do_dna`, linha 174. [nao verificado]

```diff
--- a/app/ponto/juiz_batida.py
+++ b/app/ponto/juiz_batida.py
@@ -353,7 +353,8 @@
             a, z = chaves
             pi, pf = por_chave[a], por_chave[z]
             n, _ = intervalo_cadastrado(te, dia=celula.data, cadastro=True, pausas=(par,))
-            janela = (localizar(pi['instante_marco']), localizar(pf['instante_marco']))
+            janela = (localizar(pi['instante_marco']).replace(hour=te.hora_inicio_intervalo.hour, minute=te.hora_inicio_intervalo.minute),
+                      localizar(pf['instante_marco']).replace(hour=te.hora_fim_intervalo.hour, minute=te.hora_fim_intervalo.minute))
             pausa = dict(chaves=chaves, modo='fixo', fonte=fonte, nominal=n, devido=n,
                          flag_indenizavel=te.intervalo_indenizavel, janela=janela,
                          batidas=tuple((k, instantes[k]) for k in chaves if k in instantes),
```

### M14 — Escolhe distribuição da duração mista

Testes das linhas 198 e 316. [nao verificado]

```diff
--- a/app/ponto/juiz_batida.py
+++ b/app/ponto/juiz_batida.py
@@ -325,11 +325,6 @@
                              desconto=0.0, desconto_base=0.0, deficit=0.0, desconto_noturno=0.0))
         if bruto > 240:
             mista = 0 < n_bruto < bruto
-            if s_he != s:
-                outras = ('DURACAO_SEM_DISTRIBUICAO_NOTURNO',) if mista else ()
-                return _conservar_intervalo('DURACAO_SEM_DISTRIBUICAO_BASE_HE', julgadas, outras_classes=outras)
-            if mista:
-                return _conservar_intervalo('DURACAO_SEM_DISTRIBUICAO_NOTURNO', julgadas)
             if nominal > bruto:
                 return _conservar_intervalo('DURACAO_MAIOR_QUE_PRESENCA', julgadas)
             julgadas[0].update(desconto=float(nominal), desconto_base=float(nominal),
```

### M15 — Oculta crédito aberto e destinatário indeterminado

Teste `test_guardas_l084_aberto_e_destinatario`, linha 209. [nao verificado]

```diff
--- a/app/ponto/juiz_batida.py
+++ b/app/ponto/juiz_batida.py
@@ -255,9 +255,7 @@
     if (contexto['dia'], contexto['colaborador_id'], contexto['vinculo_id']) != (
             celula.data, celula.colaborador_id, vinculo.pk):
         return _conservar_intervalo('CONTEXTO_DE_OUTRA_JORNADA')
-    if contexto['jornada_aberta'] is True:
-        return _conservar_intervalo('CREDITO_FATIA_4')
-    if (contexto['jornada_aberta'] is not False
+    if (contexto['jornada_aberta'] not in (True, False)
             or contexto['batidas'] is None
             or contexto['pausas_validadas'] is None
             or contexto['prorrogacao_pos5h'] not in (True, False)):
@@ -268,8 +266,6 @@
         return _conservar_intervalo('L084_COM_PAUSA')
     if contexto['cadastro_descreve'] is not True:
         return _conservar_intervalo('L084_SEM_MARCOS')
-    if contexto['destinatario_unico'] is not True:
-        return _conservar_intervalo('SEM_DESTINATARIO_UNICO_DA_PAUSA')
     if fora['em_aberto'] or fora['desalinhado'] or fora['orfas']:
         return _conservar_intervalo('ATA_SEM_RESPOSTA_FINANCEIRA_SEGURA')
 
```

### M16 — Converte dispensa em lâmpada apagada

Teste `test_dispensa_sem_instante`, linha 222. [nao verificado]

```diff
--- a/app/ponto/juiz_batida.py
+++ b/app/ponto/juiz_batida.py
@@ -362,7 +362,7 @@
             julgadas.append(pausa)
             if janela[0] >= janela[1]:
                 return _conservar_intervalo('PONTAS_DA_PAUSA_CADASTRADA_INVERTIDAS', julgadas)
-            li, lf = pi['acesa'], pf['acesa']
+            li, lf = bool(pi['acesa'] and a in instantes), bool(pf['acesa'] and z in instantes)
             if li not in (True, False) or lf not in (True, False):
                 return _conservar_intervalo('LAMPADA_SEM_ESTADO_LAVRADO', julgadas)
             if (li and a not in instantes) or (lf and z not in instantes):
```

### M17 — Ignora validação sem par apurável

Teste `test_uma_ponta_validada_sem_par`, linha 231. [nao verificado]

```diff
--- a/app/ponto/juiz_batida.py
+++ b/app/ponto/juiz_batida.py
@@ -373,8 +373,6 @@
                 pecas = (janela,)
             elif li != lf:
                 pausa['estado'] = 'UMA_PONTA'
-                if chaves in contexto['pausas_validadas']:
-                    return _conservar_intervalo('VALIDADA_SEM_PAR_APURAVEL', julgadas)
                 pecas = ()
             else:
                 ini, fim = instantes[a], instantes[z]
```

### M18 — Substitui ausência de modo e pausa positiva por uma resposta presumida

Teste `test_dna_sem_modo_ou_sem_pausa_positiva`, linha 237. [nao verificado]

```diff
--- a/app/ponto/juiz_batida.py
+++ b/app/ponto/juiz_batida.py
@@ -276,13 +276,11 @@
     te = vinculo.tipo_escala
     livre = celula.dna.get('intervalo_livre')
     if livre is not True and livre is not False:
-        return _conservar_intervalo('DNA_SEM_MODO_DE_INTERVALO')
+        livre = te._intervalo_livre()
     if livre and pausas:
         return _conservar_intervalo('MODO_DURACAO_COM_MARCOS_FIXOS')
     nominal, fonte = intervalo_cadastrado(te, dia=celula.data, cadastro=True,
                                          pausas=None if livre else pausas)
-    if nominal <= 0:
-        return _conservar_intervalo('SEM_PAUSA_POSITIVA_DECLARADA')
 
     # As luzes identificam os papéis. A batida apurável fornece o timestamp,
     # inclusive segundos. Mais de uma batida no minuto impede a atribuição.
```

### M19 — Admite testemunha ambígua ou incompleta

Teste `test_ata_exige_testemunha_univoca_e_integral`, linha 244. [nao verificado]

```diff
--- a/app/ponto/juiz_batida.py
+++ b/app/ponto/juiz_batida.py
@@ -293,7 +293,7 @@
             continue
         minuto = localizar(papel['instante_luz'])
         candidatos = [t for t in raw if t.replace(second=0, microsecond

[truncado em 20000 de 28282 caracteres]

## 18/12 22:30 · sessao 60f58b70ff55 · MOTOR-LE-O-TURNO · construtor · origem=Code

RESUMO: bloqueia 2 | proximo: Code certificar REDs e mutantes e obter ! de Ronald | onde: app/ponto/motor_calculo_v2.py:2663

## 1. Construção

Alterado [test_teto_vira_aviso.py](/home/ronald/wt-codex-motor-le-o-turno-222045/app/ponto/tests/test_teto_vira_aviso.py:131).

- BASE conferida pelo HEAD informado.
- Análise sintática e `git diff --check` passaram.
- Ambos os mutantes passaram em `git apply --check`.
- Execução dos testes e morte dos mutantes [nao verificado]. [nao verificado]

Relato completo salvo em [r.md](/tmp/tmp.YLlqNGLbEo/r.md).

## 2. Gabaritos pela regra

### Col879

A fixture usa horários representativos, pois os horários completos e o cadastro original estão [nao verificado].

- Primeiro turno de 19:55 a 05:00, com 545 − 5 recusados − 60 gozados = 480 min trabalhados.
- Segundo turno de 08:00 a 05:27 do dia seguinte, com 1.287 min trabalhados.
- Vão de 180 min. Ambos pertencem ao dia 16.
- Recusa de 5 min no dia 16 e autorização de 747 min no dia 17, gravadas pelas portas reais.

Referências `app/ponto/tests/test_teto_vira_aviso.py:571-633`, `app/docs/LEIS.md:117-119`.

| Rubrica em minutos | Devido em 16/10 |
|---|---:|
| Trabalhadas | 1.767 |
| Noturnas legais | 891,428571 |
| HE50 | 0 |
| HE100 | 0 |
| HE50 noturna | 0 |
| HE100 noturna | 0 |
| HE100 feriado/dobra | 0 |
| Intrajornada indenizada | 0 |
| Previsto | 480 |

Noturnas pela conta `(360 + 420) × 60 / 52,5`. A base de HE do segundo par é zero. Todas as rubricas são cobradas em `app/ponto/tests/test_teto_vira_aviso.py:622-633`.

O valor da pendência reapurada e a incidência dos 4,622 min citados em x_1 continuam [nao verificado]. Ficaram fora das asserções.

### Pertença dos pares seguintes

| Caso | Vão | Dia dos pares | Realizado |
|---|---:|---|---|
| Diurno | 30 min | D / D | 1.050 em D |
| Sem marcos | 30 min | D / D | 1.050 em D |
| Marcos iguais | 30 min | D / D | 1.050 em D |
| D+2 | 1.470 min | D / D+2 | 870 em D e 180 em D+2 |

Identidades, durações individuais de 870 e 180 min e dia financeiro conferidos pelo teste. (`app/ponto/tests/test_teto_vira_aviso.py:521-569`)

### N9 e dobra

As expectativas existentes estão de acordo com o gabarito pedido. (`app/ponto/tests/test_teto_vira_aviso.py:707-714,762-826`)

| Caso | Trabalhadas | Intra | HE devida |
|---|---:|---:|---:|
| Janela desligada | 780 | 60 | 0 |
| Vigência None | 780 | 60 | 0 |
| Vigência futura | 780 | 60 | 0 |
| Saída desligada | 540 | 60 | 0 |
| L-084 integral | 1.320 | 60 | 0 |
| Dobra pelo ciclo | — | 60 | 432 HE100 feriado |

A dobra conserva a conta 492 − 60 = 432.

## 3. Vermelhos previstos na BASE

Previsões por leitura. Execução [nao verificado].

| Caso | Asserção no teste | Causa na BASE | [nao verificado]
|---|---|---|
| Col879, pertença | `:610` | `turnos.py:293-317` |
| Col879, HE total, HE50/100 e noturnas | `:632` | `motor_calculo_v2.py:1719,1837,2663-2693,3147-3162` |
| Col879, intra e base da cauda | `:632-633` | `motor_calculo_v2.py:1928-1948,3054-3099` |
| x2 diurno | `:548` | `turnos.py:293-317` |
| x2 sem marcos | `:548` | `turnos.py:293-317` |
| x2 marcos iguais | `:548` | `turnos.py:293-317` |
| N9 janela desligada | `:773` | `motor_calculo_v2.py:1562,3147-3162` |
| N9 vigência None | `:785` | `motor_calculo_v2.py:1565-1567,3147-3162` |
| N9 vigência futura | `:785` | `motor_calculo_v2.py:1565-1567,3147-3162` |
| N9 saída desligada | `:794` | `motor_calculo_v2.py:1928-1929,3147-3162` |
| N9 L-084 integral | `:826` | `motor_calculo_v2.py:1743-1758,3147-3162` |

As linhas da segunda coluna pertencem a `app/ponto/tests/test_teto_vira_aviso.py`.

As contas dos contraexemplos financeiros são:

- Col879: 1287 − (480 + 60) = 747, repartidos em 120 HE50 e 627 HE100.
- Janela desligada e ambos os casos sem vigência: 780 − 492 = 288, repartidos em 120/168.
- Saída desligada: 780 − 240 − 492 = 48 HE50.
- L-084 integral: 1320 − 492 = 828, repartidos em 120/708.

Referências `app/ponto/motor_calculo_v2.py:3054-3099,3147-3162`.

## 4. Mutantes sobreviventes

### `r_sem_l084`

Novo teste em `app/ponto/tests/test_teto_vira_aviso.py:131-154`.

- 13:00–10:00 = 1.260 min. Distâncias de 510 e 258 min. A L-084 permite o fechamento ordinário, C9 vazio e nenhuma declaração.
- Controle 18:30–10:00 = 930 min. Distâncias de 180 e 258 min. O teto de 732 produz aviso de 198 min.

O mutante faz surgir C9 no primeiro subcaso. Morte prevista na asserção de C9 vazio.

```diff
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -1243,12 +1243,6 @@
     def _teto_do_fecho(marcos, entrada, saida):
         # O teto do dia cede ao envelope de 26 h quando a L-084 se aplica.
         teto, do_dia = _teto_da_jornada(marcos, ENVELOPE_FECHO_SEGUNDOS)
-        if marcos and marcos[0] and marcos[1]:
-            from ponto.motor_calculo_v2 import MotorBase as _MB
-            de = _dist_marco(entrada.timestamp, [marcos[0]])
-            ds = _dist_marco(saida.timestamp, [marcos[1]])
-            if de > _MB.CADASTRO_NAO_DESCREVE_MIN and ds > _MB.CADASTRO_NAO_DESCREVE_MIN:
-                return ENVELOPE_FECHO_SEGUNDOS, False
         return teto, do_dia
 
     def _vespera(c, saida=None):
```

### `sem_excesso`

Novo teste em `app/ponto/tests/test_teto_vira_aviso.py:156-179`.

O vão de 390 min supera o teto civil de 360 e cabe no teto da véspera de 960. O teste cobra o carimbo de separado **antes** da chamada real a O68b. Depois da recuperação, exige o par fechado na véspera, 390 min realizados e C9 vazio. [nao verificado]

O mutante suprime esse carimbo, fazendo falhar a asserção em `:168`, mesmo com a recuperação final preservada.

```diff
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -1461,9 +1461,6 @@
                         separado = (_m_fecho, _teto_fecho) if _excesso_do_dia else None
                         pendentes.append((cur["entrada"], b, _dia_fecho, _m_jornada,
                                           _teto_jornada, _vao_fecho, separado))
-                    elif _excesso_do_dia:
-                        _declara_excesso_do_teto(cur["entrada"], b, _m_fecho, _teto_fecho,
-                                                _vao_fecho, PAR_SEPARADO_PELO_TETO)
                     turnos.append(_mk(cur, None, _vespera(cur), cont_max_s))
                     turnos.append(_mk({"entrada": None, "batidas": [b]}, b, _vespera(None, b), cont_max_s))
                     cur = None
```

Aplicabilidade dos dois diffs conferida. Execução na BASE e morte dos mutantes [nao verificado].

## 5. Menor cura, somente em leitura

1. **Juiz.** Resolver a pertença pelo predecessor fechado após O68b, O95 e efetivação dos pendentes, aproveitando a autoridade única de vão estabelecida pelo QUATRO-B. (`app/ponto/turnos.py:1515-1545`, `app/docs/PROMPTS.md:3497`)
2. **Motor.** Consumir a pertença final do juiz no mapa usado pela janela, decisão de HE, previsto e publicação financeira. (`app/ponto/motor_calculo_v2.py:1039-1054,2657-2693,2744`)
3. **L-084.** Aplicar a autoridade às pontas cruas do dia inteiro quando disponíveis. O retorno antecipado pela L-084 individual impede essa resposta no segundo par. (`app/ponto/motor_calculo_v2.py:1743-1809`)
4. **N9.** Consultar a decisão do dia antes de escrever HE extraordinária originada pelo fecho com aviso, preservando trabalhadas, intra devida e dobra pelo ciclo. (`app/ponto/motor_calculo_v2.py:1562-1592,1820-1837,3108-3162`)

### Achado na revisão dos controles vizinhos

A aplicação da herança única também exige alinhar expectativas antigas, preservando os pares físicos.

| Controle | Resposta pela regra | Asserção antiga |
|---|---|---|
| N8 pausa deslocada | 930 em D | `:293-296` |
| Pausa deslocada pela porta | 1.560 em D | `:650-653` |
| Pendentes por identidade | 1.050 no dia do predecessor | `:376-379` |
| Véspera, vão de 210 min | 420 em D | `:198-209` |
| V1/V2 com predecessor recuperado | 540 em D | `:219-239` |
| Teto civil com O68b | 600 na véspera | `:670-679` |

Referências em `app/ponto/tests/test_teto_vira_aviso.py` e `app/docs/PROMPTS.md:3497`.

Essas expectativas estão fora das janelas de escrita dos testes existentes do censo fechado. Foram preservadas nesta volta. Para todos os controles ficarem verdes, a cura precisará alinhar essas asserções pela mesma lei. [nao verificado]

LEI-AKITA: origem=ponto/turnos.py (dia do par) e motor_calculo_v2.py (decisao pelo dia), testemunha=turnos_do_colab, RED=test_teto_vira_aviso, quem-mais-le=censo do brief, juizes novos=0, padrao=juiz unico.

**Pendente:** certificação pelo Code e opus, cura autorizada do motor e do juiz e DIFF financeiro das competências 10, 11 e 12 [nao verificado].

## 18/12 22:29 · sessao f75c70b08277 · UI-GAVETA-ESCRITOR-UNICO · leitura · origem=Code

RESUMO: achado | proximo: medir impacto antes de abrir a obra | onde: app/templates/core/_drawer_generico.html:12-39

**1. JÁ FAZ? Não.** A cópia ainda permite que respostas superadas escrevam na gaveta vigente. A cura x_3 continua necessária. `app/templates/core/_drawer_generico.html:12-39,74-79`

**Holerites — existe sequência de cliques pelo código:**

1. Abrir o quadrinho A, fechar antes da resposta e abrir B. Receber B primeiro e A depois. O título permanece B enquanto o formulário passa a ser A. `app/templates/holerite/_quadrinho_celula.html:17` `app/templates/core/_drawer_generico.html:12-39`
2. Analisar o PDF de A. O formulário interno é substituído pela prévia, cujo cabeçalho omite a empresa. `app/templates/holerite/_drawer_modo_lote.html:9-19` `app/templates/holerite/_lote_progresso.html:35-49`
3. Publicar envia `lote_id` de A. A porta verifica permissão, existência e publicação anterior. O job processa o arquivo e a competência de A, identificando a empresa pelo CNPJ impresso. Nenhuma dessas conferências compara a empresa exibida na gaveta. `app/templates/holerite/_lote_progresso.html:119-127` `app/holerite/views.py:1672-1676,1700-1713` `app/holerite/management/commands/processar_lote_holerite.py:86-94` `app/holerite/motor.py:490-511`

Outras portas:

- **Histórico +Lote:** análise atrasada escreve no corpo global após fechar e reabrir. O título é genérico. `app/templates/holerite/historico_lotes.html:7` `app/templates/holerite/_lote_drawer.html:19`
- **Erro da matriz:** devolve o formulário com alvo global. Alcance desse retorno por clique normal [nao verificado]. `app/holerite/views.py:1584-1593,1716-1718`
- **Postos:** o POST grava a operação em A e pode reinjetar seu painel enquanto B está selecionado. `app/colaboradores/views.py:693-746` `app/templates/colaboradores/postos.html:62-65,94-101`
- **Folha:** trocar o trio mantém o Raio-X anterior aberto. `app/templates/folha/index.html:25-33,84-117`

Reprodução executada e ocorrência em produção [nao verificado].

**2. QUANTO AFETA?** Universo de usuários autorizados, lotes, titulares dos holerites e vínculos alcançados pelas portas. Quantidade afetada [nao verificado]. `app/holerite/views.py:1671-1676,1724-1735` `app/colaboradores/views.py:693-746`

**Sonda somente leitura proposta:** por tenant e competência, cruzar requisições temporalmente sobrepostas do mesmo usuário com auditoria de publicação e históricos de vínculo. Emitir exclusivamente contagens de candidatos, lotes, colaboradores distintos, dias, documentos publicados e vistos, com cobertura temporal. `app/gunicorn.conf.py:48-49,83` `app/holerite/management/commands/processar_lote_holerite.py:149-155` `app/colaboradores/models.py:548-589`

A trilha disponível no código carece da identidade da abertura e empresa exibida. Confirmação causal dos candidatos [nao verificado]. `app/gunicorn.conf.py:48-49` `app/holerite/views.py:1664-1668`

**3. CABE NA ORIGEM? Sim.** Aplicar x_3, fechar na troca do recorte e fazer todo escritor respeitar a mesma identidade de abertura, inclusive alvos HTMX, retornos de erro e callbacks. Razão social na prévia ajuda a detectar a divergência, mas o botão continuaria publicando pelo ID antigo. `app/templates/core/_drawer_generico.html:12-39` `app/templates/folha/index.html:84-117` `app/templates/holerite/_lote_progresso.html:119-127`

### Mapa da candidata a obra

As duas cascas compartilham `_drawer_generico.html`. `app/templates/base.html:403` `app/templates/base_app.html:154`

| Escritores e arquivos a tocar | Sítio |
|---|---|
| Autoridade comum, abertura e fechamento | `app/templates/core/_drawer_generico.html:12-39,74-79` |
| Folha, troca do recorte | `app/templates/folha/index.html:84-117` |
| Postos, reinjeção | `app/templates/colaboradores/postos.html:94-101` |
| Holerites, formulários, progresso e erro | `app/templates/holerite/_lote_drawer.html:19`, `_drawer_modo_lote.html:13-19`, `_lote_progresso.html:7-9,119-127`, `app/holerite/views.py:1584-1593` |
| Mapas, abertura e callbacks | `app/static/js/geo-colab-map.js:33-89`, `app/templates/chamados/fio_colaborador.html:311-337`, `app/templates/chamados/painel_gestao.html:605-643` |
| Arquivados, reinjeção | `app/templates/chamados/partials/_busca_arquivados.html:64-72`, `_meus_arquivados.html:45-52` — ativação normal [nao verificado] |

Leitores da autoridade incluem calendário, restauração de posição, eventos de conteúdo e popover. `app/templates/core/_drawer_generico.html:98-184` `app/templates/core/_posicao_volta.html:144-164` `app/static/js/popover-acao.js:40,174`

**RED:** preservar os casos de x_3 e acrescentar troca de trio pendente/carregado, POST A após abertura B em Postos, quadrinhos A/B e publicação efetiva em banco de teste, histórico reaberto, mapas e arquivados nas duas cascas. `app/templates/folha/index.html:84-117` `app/templates/colaboradores/postos.html:94-101` `app/templates/holerite/_lote_drawer.html:19` `app/static/js/geo-colab-map.js:33-89`

**Obra viva cruzando sítio:** UI-SETAS-CLASSE, fatia aberta de Fechamento → Folha. Há também o achado TELA-PREFIXO-SEM-GUARDA na gaveta genérica. `app/docs/BACKLOG.md:3380,1106`

**Mão única:** juiz executado sobre os caminhos propostos, rc 1 por `app/templates/folha/index.html`. `bin/mao_unica.py:240-292,343-350`

**Leis suficientes:** L-001, L-002, L-003 e L-007, origem, autoridade, medida e escritor único. O corte de impacto exige medir antes de decidir. `app/docs/LEIS.md:59-65` `app/docs/CORTES.md:717`

**Veredito:** candidata estrutural com risco grave. A entrada como obra ainda depende da resposta 2, conforme o corte Ronald. `CLAUDE.md:233-238`

**Perguntas de lei: 0.** Juízes novos: 0. Padrão Single Writer Principle. `CLAUDE.md:26-28,193-202` `app/docs/GLOSSARIO.md:512`

Identidade Git independente do hash [nao verificado].

## 18/12 22:29 · sessao b0e45e9111fa · - · - · origem=Ronald (tmux)

**Universo e medida faltante:** usuários autorizados às gavetas de Folha, Postos e Holerites, incluindo lotes, colaboradores e vínculos alcançados. Ocorrência e dimensão em produção [nao verificado]. `app/holerite/views.py:1671-1676,1724-1735`, `app/colaboradores/views.py:693-746`.

**Sonda somente leitura:** por schema e período disponível, exclusivamente por agregação:

- Ler `access-ui.log*`, contar usuários e requisições por porta, identificar intervalos HTTP sobrepostos entre duas aberturas distintas do mesmo usuário.
- Cruzar candidatos com eventos `lote_holerite_job`, `lote_holerite_publicado` e históricos de vínculo/desvínculo. Contar lotes, holerites, colaboradores distintos, avisados, vistos e assinados.
- Emitir somente contagens por competência, estado e porta, incluindo cobertura temporal. `app/gunicorn.conf.py:48-49,83`, `app/core/portas_da_tela.py:109-125`, `app/holerite/management/commands/processar_lote_holerite.py:149-155`, `app/holerite/models.py:103-176`, `app/colaboradores/models.py:548-589`.

O log disponível registra rota, duração e usuário, sem identidade da abertura ou empresa exibida. A auditoria do job atribui o ator ao criador do lote. A publicação sobrescreve `empresa` e `detalhe` do lote, inclusive a empresa esperada. Assim, a sonda produz candidatos. Número de publicações efetivamente autorizadas sob empresa divergente [nao verificado]. `app/gunicorn.conf.py:48-49`, `app/holerite/views.py:1664-1668,1724-1729`, `app/holerite/motor.py:423-433`.

## 18/12 22:29 · sessao 330cc153e9ff · - · - · origem=Ronald (tmux)

**Há sequência de cliques capaz de publicar A sob título B:** abrir quadrinho A, fechar antes da resposta, abrir B e receber o GET de A por último. O código atual injeta A sem alterar o título B. Analisar o PDF A substitui o formulário interno pela prévia, que omite a razão social. O botão envia `lote_id` de A. `app/templates/holerite/_quadrinho_celula.html:17`, `app/templates/core/_drawer_generico.html:12-39,74-79`, `app/templates/holerite/_drawer_modo_lote.html:9-19`, `app/templates/holerite/_lote_progresso.html:35-49,119-127`

A publicação verifica permissão, existência e estado já publicado. A conferência de CNPJ esperado ocorre na análise. O job publica o arquivo e competência de A, atribuindo os documentos conforme o CNPJ impresso. Reprodução executada [nao verificado]. `app/holerite/views.py:1672-1676,1700-1713`, `app/holerite/management/commands/processar_lote_holerite.py:86-94,108-122`, `app/holerite/motor.py:490-511`

O histórico mantém escritor global concorrente. A porta de erro da matriz devolve esse formulário global. Seu alcance por clique comum [nao verificado], pois o arquivo é obrigatório e o teste existente realiza POST direto. `app/templates/holerite/historico_lotes.html:7`, `app/templates/holerite/_lote_drawer.html:19`, `app/holerite/views.py:1584-1593,1714-1716`, `app/templates/holerite/_drawer_modo_lote.html:30`, `app/holerite/tests/test_drawer_erro.py:24-28`

**Cura:** x_3 mais vincular toda escrita, swap, polling e retorno de erro à identidade vigente. Preservar o recorte nos erros da matriz. A razão social na prévia permite perceber a divergência, mas o POST continua selecionando pelo ID. `app/templates/holerite/_lote_progresso.html:7-9,119-127`, `app/holerite/views.py:1700-1713`

## 18/12 22:28 · sessao 7d2ee756ac8f · - · - · origem=Ronald (tmux)

**A classe existe na cópia.** O corpo persistente recebe diretamente respostas antigas, inclusive erros, sem testemunha da abertura. Ambas as cascas incluem a autoridade comum. `app/templates/core/_drawer_generico.html:12-39,74-86`; `app/templates/base.html:403`; `app/templates/base_app.html:154`.

- **Folha:** Raio-X captura o trio, mas os três seletores apenas atualizam a prévia. Fechar e invalidar a abertura ao mudar o trio. `app/templates/folha/index.html:25-33,84-117`.
- **Postos:** linha B fica ativa, enquanto o POST anterior pode reinjetar o painel A. O POST realmente grava vínculo/desvínculo e retorna o painel daquele posto. `app/templates/colaboradores/postos.html:62-65,94-101,129-136`; `app/colaboradores/views.py:650-667,693-744`.
- **Mapas:** três aberturas escrevem título e corpo diretamente. Também há callbacks que utilizam IDs ou instâncias globais. Migrar abertura e callbacks para a identidade comum. `app/templates/chamados/fio_colaborador.html:311-337`; `app/templates/chamados/painel_gestao.html:605-643`; `app/static/js/geo-colab-map.js:33-89`.
- **Arquivados:** buscas reinjetam respostas no corpo global. A ativação dos scripts inline no fluxo inicial permanece [nao verificado]. `app/templates/chamados/partials/_busca_arquivados.html:22,64-72`; `app/templates/chamados/partials/_meus_arquivados.html:19,45-52`.
- **Leitores:** restauração do calendário, eventos de conteúdo e posição, popover. Abas internas capturam contêiner próprio. `app/templates/core/_drawer_generico.html:98-120,129-184`; `app/templates/core/_posicao_volta.html:144-164`; `app/static/js/popover-acao.js:40,174`.

**Menor cura proposta:** aplicar x₃, centralizar abertura e escrita protegida, prender alvos HTMX à abertura de origem e fechar na troca do trio. O padrão de alvo interno já existe. `app/templates/chamados/partials/_lote_preview.html:21`; `app/templates/holerite/_lote_progresso.html:120-121`.

RED com respostas adversariais, POST efetivo no banco de teste em Postos, troca de recorte pendente e carregado, mapa entre duas aberturas, busca arquivada nas duas cascas. Execução dessas provas [nao verificado]. [nao verificado]

## 18/12 22:28 · sessao da473958f000 · PISTA-PESO · verificador · origem=Code

RESUMO: bloqueia 5 | fila 7 | proximo: corrigir termino, lancamento e recuperacao | onde: bin/pista.sh:318

## BLOQUEIO

### B1. Uma suíte concluída ainda pode virar cancelada [nao verificado]

**Parcialmente corrigido.** A persistência de `resultado` protege o rc contra falhas posteriores de inspect, remoção e limpeza. Resta um intercalamento anterior à coleta. `bin/pista.sh:277-316`

1. A suíte termina e o container fica em estado `exited`. [nao verificado]
2. O executor morre antes de gravar `coleta`.
3. A recuperação encontra o container terminado, mas não consulta seu resultado porque falta a marca `coleta`.
4. Remove o container, limpa os bancos e publica 130.
   
Esse caminho decorre de `bin/pista_roda.sh:151-160` e `bin/pista.sh:318-358,369-383`.

O cancelamento explícito também pode destruir o resultado de um container já terminado, pois grava `cancelando` antes de consultar seu estado. `bin/pista.sh:670-672`

**Correção mínima:** recuperar o resultado de todo container comprovadamente terminado antes de decidir seu cancelamento. Acrescentar RED com morte entre o término da suíte e a gravação de `coleta`. [nao verificado]

### B2. Uma falha definitiva de lançamento pode prender a pista indefinidamente

A cura de F1 introduziu uma condição sem saída.

O executor grava `lancamento`, mas qualquer retorno não zero de `docker run` vira lançamento inconclusivo. Mesmo quando o Docker rejeita definitivamente o comando e nenhuma criação acontece, a recuperação exige que apareça um container para prosseguir. `bin/pista_roda.sh:136-149`, `bin/pista.sh:331-335`

O peso permanece reservado, o cancela sempre falha e a FIFO pode ficar permanentemente parada. O selo atual só exercita a variante em que o container aparece posteriormente. `bin/tests/test_pista_admissao.sh:634-655`

Inclusive uma interrupção do executor entre a gravação de `lancamento` e a chamada ao Docker produz essa condição.

**Correção mínima:** distinguir rejeição definitiva, lançamento ainda em processamento e lançamento comprovadamente concluído. Garantir resolução recuperável de cada estado.

### B3. Uma operação por job pode nunca liberar suas travas

A preparação executa SSH, inspeção de imagem, carga, consulta ao PostgreSQL e Git sem timeout, transmitindo aos subprocessos os descritores de `.operacao` e `.prepara`. `bin/pista_roda.sh:38-44,53-95`

Se um desses subprocessos permanecer bloqueado:

- A morte do executor pode deixar ambas as travas ocupadas.
- A recuperação automática pula o job.
- O cancelamento explícito espera indefinidamente.
- Outros executores podem reservar peso e ficar esperando `.prepara`.

`bin/pista.sh:404-425,660-661`, `bin/pista_roda.sh:116-128`

**Correção mínima:** estabelecer prazo e encerramento verificável para as operações de preparação, inclusive seus descendentes. Cobrir morte do executor durante `git worktree add` e durante a transferência da imagem.

### B4. O cancelamento ainda permite lançamento posterior ao pedido

Intercalamento diretamente reproduzível pela porta:

1. O executor grava `lancamento` e é suspenso antes de chamar Docker.
2. `cancela` registra o pedido, mas deixa de gravar `cancelando` justamente porque existe `lancamento`.
3. O executor volta a executar e cria o container.
4. Somente depois o cancela adquire `.operacao`.

`bin/pista_roda.sh:132-149`, `bin/pista.sh:652-672`

Isso contraria a decisão 12. O selo de cancelamento anterior ao lançamento suspende a preparação em um ponto anterior a essa janela. `bin/tests/test_pista_admissao.sh:519-554,657-668`

**Correção mínima:** coordenar a autorização efetiva de lançamento com a publicação do cancelamento e resolver separadamente operações já recebidas pelo daemon.

### B5. A coleta do log perdeu tratamento de falhas

O predecessor capturava diretamente stdout e stderr do `docker run`. O novo executor chama `docker logs -f`, ignora seu retorno e prossegue para publicar o resultado. `x_7_roda_atual.sh:58-64`, `bin/pista_roda.sh:151-160`

Uma falha de coleta pode produzir rc 0 com log incompleto, impedindo a certificação de uma suíte realmente verde. `bin/pista.sh:308-316`, `bin/pista_certifica.sh:48-111`

**Correção mínima:** comprovar a coleta íntegra antes de remover a fonte do log, permitindo nova coleta quando houver falha.

## FILA

1. **Retenção e resposta do cancela.** Entre `conclui_limpeza` e a impressão da resposta, outro arquivador pode mover a pasta. O cancela lê o caminho antigo e imprime `ja terminou rc=` vazio. Uma morte depois de publicar rc e antes de arquivar também deixa recibo terminal fora da retenção até outro `estado`. Capturar o rc sob exclusão e assegurar retomada da retenção. `bin/pista.sh:369-383,457-483,672-675`

2. **Permissões da cópia e helper órfão.** O cancelamento depende de remoção pelo usuário do host. O predecessor usava o container auxiliar para remover arquivos produzidos pela suíte. Se a remoção pelo host for permanentemente recusada, repetir cancela conserva a reserva. O helper normal também pode exceder o timeout sem comprovação de sua saída no daemon. Permissões e comportamento efetivos nas pistas [nao verificado]. `x_7_roda_atual.sh:71-73`, `bin/pista.sh:245-275`

3. **Capacidade variável e recuperação repetida.** Uma capacidade reduzida depois do `nproc` pode invalidar a admissão. Um peso já aceito pode tornar-se impossível e segurar a fila. Recuperadores também são relançados a cada consulta elegível, sem intervalo próprio de repetição. Tratar mudanças de capacidade e limitar novas tentativas por job. `bin/pista.sh:177-184,404-448`, `bin/pista_roda.sh:115-123`

4. **Consumidores do pouso B.** O cliente atual aceita a gramática ampliada, mas continua decidindo por duas vagas e desconhece o cancelamento. A adaptação pertence ao pouso B. `bin/suite.sh:501-547,685-748`

5. **Drenagem.** A identificação por `/proc` continua sujeita a mudanças entre observações e considera somente processos do UID do instalador. Executar a instalação com outro UID e o HOME da pista pode deixar produtores legados invisíveis. A configuração administrativa real [nao verificado]. Exigir a identidade correta e comprovar a barreira com o predecessor real. `bin/pista.sh:696-781`

6. **Selo.** Ainda há lacunas de intercalamento, prazos curtos e identificação inicial por PID, detalhadas abaixo. `bin/tests/test_pista_admissao.sh:203-239,597-655`

7. **Auditoria.** Uma morte depois da trilha de conclusão e antes da publicação do rc permite repetir o registro de conclusão. Tornar a conclusão auditável idempotente. A identidade individual do solicitante SSH [nao verificado]. `bin/pista.sh:362-383,633`

## 0. Reavaliação do laudo anterior

| Achado de x_9 | Situação | Evidência |
|---|---|---|
| B1 — resultado convertido em cancelamento | Parcial | Resultado persistido, mas resta a janela anterior à coleta. `bin/pista.sh:277-344` |
| B2 — Docker sob admissão | Fechou | Operações demoradas passaram à exclusão por job. `bin/pista_roda.sh:126-160` |
| B3 — espera legada impede recuperação | Fechou | Produtores são drenados antes de aguardar os leitores. `bin/pista.sh:735-781` |
| B4 — cópias abandonadas | Parcial | Remoção e retomada implementadas. Garantia dependente das permissões do host. `bin/pista.sh:245-275` |
| F1 — lançamento inconclusivo | Parcial | Conserva a reserva, mas pode conservá-la para sempre. `bin/pista.sh:331-335` |
| F2 — progresso da fila | Parcial | `nproc` ganhou timeout. Preparação continua sem prazo. `bin/pista.sh:177-184`, `bin/pista_roda.sh:38-95` |
| F3 — retenção na recuperação | Parcial | Recuperação chama arquivamento. Persistem as janelas descritas na fila 1. `bin/pista.sh:427-434,672-675` |
| F4 — consumidores | Parcial | Compatibilidade sintática comprovada por leitura. Semântica pendente do B. `bin/suite.sh:501-547,685-748` |
| F5 — drenagem | Parcial | Containers terminais são tratados. Barreira de processos permanece incompleta. `bin/pista.sh:696-781` |
| F6 — selo | Parcial | Eventos, resultados vermelhos e pidfd acrescentados. Restam fragilidades. `bin/tests/test_pista_admissao.sh:203-259,556-655` |
| F7 — auditoria e entrega | Parcial | Trilha anterior ao rc implementada. Mutantes apresentados em x_8. Execução efetiva [nao verificado]. `bin/pista.sh:369-383` |

## 1. Docker lento e recuperação em segundo plano

Não encontrei chamada de Docker, Git ou limpeza de worktree executada com `.admissao` tomada. `bin/pista.sh:245-358,404-425`, `bin/pista_roda.sh:53-95,126-160`

A recuperação passa o descritor de `.operacao` ao filho, impedindo duas recuperações simultâneas do mesmo job enquanto a exclusão permanecer válida. Os recuperadores são destacados, sem supervisor ou limite global de quantidade. `bin/pista.sh:404-434`

O selo exercita ping e estado diante de três donos mortos e Docker lento, mas deixa de exercitar `pede` durante a demora. `bin/tests/test_pista_admissao.sh:597-631`

**Prazo de 30 segundos nas pistas:** [nao verificado]. O estado ainda aguarda `.arquivo` e pode percorrer o histórico inteiro durante o fechamento. `bin/pista.sh:457-483,541-559`

## 2. As 12 decisões

| Decisão | Julgamento | Evidência |
|---|---|---|
| 1. Admissão por peso | Cumprida | Peso persistido, default 8, admissão por soma. `bin/pista.sh:437-448,486-539` |
| 2. FIFO | Parcial | Ordem persistida, mas existem condições de bloqueio permanente. `bin/pista.sh:141-160,437-448` |
| 3. Reserva | Parcial | Exclusão correta para capacidade constante. Lançamento incerto pode prender a reserva. `bin/pista.sh:331-335,437-448` |
| 4. Instalação e volta | Parcial | Fechamento, hashes e restauração implementados. Drenagem ainda incompleta. `bin/pista.sh:696-838` |
| 5. Retenção | Parcial | 200 visíveis, consultas aos dois diretórios. Restam janelas de recuperação. `bin/pista.sh:91-98,427-483` |
| 6. Custo por entrada | Cumprida | Índice de ativos e leitura em Python. `bin/pista.sh:105-160,541-559` |
| 7. Protocolo | Parcial | Gramática preservada em geral. Perda de resultado e de log comprometem o recibo. `bin/pista.sh:290-358`, `bin/pista_roda.sh:153` |
| 8. Cliente fora do A | Cumprida por leitura | O selo utiliza `_rp_estima` atual. `bin/tests/test_pista_admissao.sh:729-757` |
| 9. Porta e credenciais | Cumprida | Caracteres e verbos delimitados. Credenciais permanecem no host. `bin/pista.sh:612-678`, `bin/pista_roda.sh:137-147` |
| 10. ID exclusivo | Cumprida | Colisões verificadas nos dois diretórios sob exclusão. `bin/pista.sh:503-539` |
| 11. Contrato operacional | Parcial | Instrumento e limite implementados. RELATO, medições e certificação efetiva [nao verificado]. `bin/pista.sh:437-448,612-627` |
| 12. Cancela | Parcial | SQL delimitado e retomada implementados. Permanecem B1, B3 e B4 deste laudo. `bin/pista.sh:318-395,632-675` |

Com `nproc` constante, pelo par novo e índice íntegro, não encontrei intercalamento que produza reserva acima da capacidade ou ultrapassagem da FIFO após a publicação do pedido. A ordem, a conferência da soma e a gravação de `inicio` estão serializadas. `bin/pista.sh:437-448,503-539`, `bin/pista_roda.sh:115-123`

A fila pode travar permanentemente nas condições dos bloqueios B2 e B3.

## 3. Resultado e leitores

| Saída do servidor | Comportamento do consumidor atual |
|---|---|
| Verde com provas completas | Certifica pelas verificações existentes. `bin/pista_certifica.sh:48-119` |
| Vermelho com provas completas | Retorna 1. `bin/suite.sh:799-802` |
| Cancelado, rc 130 | Tenta recolher recibo até três vezes e termina como infraestrutura 71. `bin/suite.sh:688-748` |
| Abandono por infraestrutura, rc 130 | Recebe o mesmo tratamento do cancelamento explícito. `bin/pista.sh:379-380,578-580`, `bin/suite.sh:741-748` |
| Suíte que retorna 130 | Grava `resultado=130`, publica rc 1. Sem prova de vermelho, o pouso trata como infraestrutura. O recorte pode devolver 1 mesmo sem essa prova. `bin/pista.sh:293-296`, `bin/suite.sh:799-809` |
| Falha de inspect | Conserva o rc e publica `oom=1`. Certificador recusa a prova. `bin/pista.sh:301-316`, `bin/pista_certifica.sh:70-79` |

A divergência entre `resultado=130` e `rc=1` é deliberada no código. Sua semântica precisa ser considerada pelo consumidor.

Não encontrei caminho que publique cancelamento concluído em 130 e posteriormente o converta em verde. A autorização do executor verifica `rc` e `cancelando`. `bin/pista_roda.sh:33-36,133-136,155-159`

O leitor de impacto aceita somente 0 ou 1 no TSV. A adaptação do escritor desse registro [nao verificado]. `bin/suite_impacto_estado.py:48-56`

## 4. Cancela e bancos

**Delimitação correta.** O SQL usa igualdade para `test_<id>` e expressão ancorada para `test_<id>_[0-9]+`. Nem um ID legado de sete caracteres alcança outro de oito pelo prefixo. `bin/pista.sh:31,91-98,350-357`

O `psql` recebe `"$POSTGRES_USER"` dentro de `pista_db`, sem senha no texto. Autenticação efetiva [nao verificado]. `bin/pista.sh:355-357`

O impedimento de nascimento posterior ao pedido de cancelamento permanece bloqueado conforme B4 deste laudo.

## 5. Instalação e volta

A drenagem reconhece Bash suspenso por argumento ou descritor do script antigo, `setsid` e `nohup` pelo caminho do executor, além de `docker logs` pelo argumento `pista_<id>`. `bin/pista.sh:696-747`

A dependência circular da espera legada foi corrigida. Containers terminais remanescentes também passaram a receber tratamento. `bin/pista.sh:751-781`

Ainda pode esperar indefinidamente por uma preparação bloqueada, um produtor suspenso ou um `docker logs` que nunca encerre. `bin/pista.sh:756-781`, `bin/pista_roda.sh:38-95,153`

A volta verifica colisões antes dos renames, devolve o histórico e restaura o executor antes da porta antiga. Dentro da exclusão prevista, preserva o histórico sem sobrescrever. `bin/pista.sh:816-838`

A cobertura integral dos produtores reais permanece [nao verificado].

## 6. Comparação com x_6/x_7

| Aspecto | Resultado |
|---|---|
| Variáveis, CPU, memória 6 GB, rede, montagens, argumentos Django | Preservados. `x_7_roda_atual.sh:58-63`, `bin/pista_roda.sh:137-147` |
| Shm e ulimits | Ambos usam os padrões do Docker. Mesmas referências acima. |
| Imagem | Melhora ao capturar e executar pelo ID sob `.prepara`. `bin/pista_roda.sh:84-87,146` |
| Limpeza normal | Passa a tentar Git antes do helper Docker. `x_7_roda_atual.sh:71-72`, `bin/pista.sh:245-275` |
| Log | Captura destacada por `docker logs -f`, com regressão B5. `bin/pista_roda.sh:151-153` |
| Diagnóstico de lançamento | Preserva stderr do erro, mas pode deixar o job indefinidamente sem recibo. `bin/pista_roda.sh:148-149,170-173` |
| SHA de sete caracteres | Novo pedido recusado. Consulta histórica preservada. `x_6_servidor_atual.sh:13-14`, `bin/pista.sh:31,486-489` |

## 7. Selo

Fragilidades restantes:

- `lancamento_incerto` sempre faz aparecer posteriormente o container. Falta exercitar rejeição definitiva e morte antes de entregar o comando ao Docker. `bin/tests/test_pista_admissao.sh:634-655`
- `docker_lento` verifica ping e estado, mas deixa de testar `pede` concorrente. `bin/tests/test_pista_admissao.sh:597-631`
- `remocao_falha` cobre falhas posteriores à coleta. Falta morte com container genuinamente terminado antes de `coleta`. `bin/tests/test_pista_admissao.sh:556-595`
- `morto` observa o nascimento do container sem exigir a gravação de `lancado` antes de matar o executor. A corrida corrigida em `retencao_recuperada` permanece possível nesse caso. `bin/tests/test_pista_admissao.sh:327-358,690-708`
- `mata` usa pidfd, mas abre o descritor pelo PID gravado sem conferir a identidade inicial. Se o PID já tiver sido reutilizado, pode atingir outro processo. `bin/tests/test_pista_admissao.sh:203-211`
- `encerra` melhorou a identificação pelo HOME, mas faz uma única varredura sem comprovar a saída de todos os descendentes. `bin/tests/test_pista_admissao.sh:213-230`
- Timeout de Docker de 2 s, `ate` de 8 s e comunicações de 5 s continuam sensíveis à carga. Frequência efetiva de oscilação [nao verificado]. `bin/tests/test_pista_admissao.sh:166-168,232-238,474`
- O predecessor simulado cobre suspensão e travas, mas ainda não reproduz o lançamento e a limpeza Docker do predecessor real. `bin/tests/test_pista_admissao.sh:760-809`, `x_7_roda_atual.sh:58-73`

## 8. Shell/Python, SSH e HOME

A estrutura dupla é compatível por inspeção com execução direta pelo shell e carregamento por `runpy`. O HOME é resolvido por `Path.home()`, e `SSH_ORIGINAL_COMMAND` continua selecionando o verbo remoto. As APIs utilizadas são compatíveis com Python 3.9. `bin/pista.sh:1-31,840-868`, `bin/pista_roda.sh:1-31`

A configuração efetiva do comando forçado, a versão de Python, o HOME e o suporte do kernel a pidfd nas pistas permanecem [nao verificado].

**Veredito: pouso A bloqueado pelos cinco achados.** Execução dos REDs, mutantes, certificação e APROVA-DIFF [nao verificado]. Revisão realizada exclusivamente por leitura. [nao verificado]

## 18/12 22:22 · sessao 882126a0545a · UI-SETAS-CLASSE · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: REDUZIR ESCOPO e separar a concorrencia da gaveta generica | onde: app/templates/holerite/_lote_drawer.html:19

## 1. Origem dos dois bloqueios

Ambos são preexistentes, conforme a reconstrução da main pelo diff integral fornecido.

| Achado | Main | s16 | Comparação |
|---|---|---|---|
| 1 — Trocar competência com gaveta aberta | `app/templates/folha/index.html:25-33,80-110` | `app/templates/folha/index.html:30-38,91-129` | Melhor. O cabeçalho identifica a empresa, mas a troca ainda deixa a abertura vigente. |
| 2 — Postos reinjeta resposta antiga | `app/templates/colaboradores/postos.html:94-101,129-136` | Mesmas linhas, ausentes do diff x_3 | Igual no caminho do POST. |
| 2 — Holerites escreve no corpo global | `app/templates/holerite/_lote_drawer.html:17-19` | Mesmas linhas, ausentes do diff x_3 | Igual no caminho do POST. |

A cura de s15 melhorou a concorrência entre chamadas de `abrirDrawer` e o fechamento. A main escrevia incondicionalmente em `app/templates/core/_drawer_generico.html:26-39`. A s16 verifica a identidade da abertura em `app/templates/core/_drawer_generico.html:30-48,83-89`.

Identidade Git independente da main e do HEAD [nao verificado]. A comparação utiliza x_3 e x_5.

## 2. Aplicação do PRINCIPIO

| Critério de bloqueio | Bloqueio 1 | Bloqueio 2 |
|---|---|---|
| Dinheiro errado gravado | [nao verificado] | [nao verificado] |
| Competência exportada tocada | [nao verificado] | [nao verificado] |
| Corrupção ou mistura silenciosa | Fragmento identifica o recorte consultado. `app/folha/views.py:674-678` | Há risco de associação silenciosa entre a prévia apresentada e a publicação autorizada. `app/templates/holerite/_lote_progresso.html:35-37,119-127` |
| Ato sem volta | [nao verificado] | Publicação indevida consumada [nao verificado] |
| Regressão criada pela volta | Ausente no diff x_5 | Escritores preexistentes, ausentes do diff x_5 |
| Bug provado no caminho da fatia | Reprodução pelo teclado [nao verificado] | Reprodução concorrente [nao verificado] |
| Entrega obrigatória descumprida | O clique do aval está atendido. `app/folha/views.py:95-105` | Fora do item do aval. `x_4_item_do_aval.txt:1` |

**Julgo o primeiro como achado e mantenho o segundo como bloqueio por dúvida enquanto a gaveta compartilhada integrar o diff.** O PRINCIPIO determina expressamente esse tratamento. `CLAUDE.md:162-169`

### Holerites — correção importante do laudo s16

Existem dois caminhos diferentes.

- **Quadrinho da matriz.** A view vigente renderiza `matriz_dp.html`, cujo quadrinho abre `_drawer_modo_lote.html`. O POST tem alvo interno `#drawer-modo`, substituído quando outra abertura ocupa o corpo. `app/holerite/views.py:95-101,355-360`, `app/templates/holerite/matriz_dp.html:67`, `app/templates/holerite/_drawer_modo_lote.html:9-19`
- **+ Lote do histórico.** Este caminho realmente utiliza o corpo global como alvo. Fechar e iniciar outro lote na mesma página pode deixar uma resposta anterior atingir o novo formulário. `app/templates/holerite/historico_lotes.html:7`, `app/templates/holerite/_lote_drawer.html:17-19`

A combinação específica entre o formulário global e o quadrinho de outra empresa, descrita em x_2, permanece [nao verificado]. Existe ainda uma porta de erro que devolve o formulário global, relevante para a prova na matriz. `app/holerite/views.py:1584-1593,1716-1718`

**O que acontece se a prévia antiga de A ocupar a abertura de B?**

- A prévia mostra competência, contagens e exceções. O botão mostra quantos holerites serão publicados. A razão social do lote não integra o cabeçalho da prévia. `app/templates/holerite/_lote_progresso.html:35-49,107-127`
- O formulário envia `acao=publicar` e o `lote_id` de A. `app/templates/holerite/_lote_progresso.html:123-124`
- O POST recupera A pelo ID e dispara o job de publicação daquele lote. `app/holerite/views.py:1700-1715`
- O job utiliza o arquivo, formato e competência gravados em A. O motor grava os holerites dos colaboradores encontrados e identifica a empresa do documento pelo CNPJ impresso. `app/holerite/management/commands/processar_lote_holerite.py:86-94`, `app/holerite/motor.py:490-507`

Portanto, quem publica pode estar vendo o título da empresa B enquanto autoriza o lote A. A ocorrência efetiva desse cenário e seu impacto permanecem [nao verificado].

## 3. Bloqueio 1 — menor cura na origem

O aval exige que o clique Fechamento → Folha conserve empresa e competência. Esse caminho está atendido pelo código e possui testes correspondentes. `x_4_item_do_aval.txt:1`, `app/templates/base.html:345-356`, `app/folha/views.py:95-105`, `app/folha/tests/test_fechamento_para_folha.py:333-347`

A menor cura complementar cabe em **uma linha de alteração funcional**, no `hx-on:change` já existente, fechando a gaveta quando estiver aberta. O `fecharDrawer()` da s16 já invalida a resposta pendente. `app/templates/folha/index.html:92`, `app/templates/core/_drawer_generico.html:83-89`

Essa cura depende da proteção de identidade introduzida em s15. Sua execução pelo teclado e seus efeitos em outras aberturas da Folha [nao verificado].

## 4. Bloqueio 2 — classe própria

Nome canônico proposto **UI-GAVETA-ESCRITOR-UNICO**, pelo padrão Single Writer Principle. `app/docs/GLOSSARIO.md:12`, `CLAUDE.md:26-28`

O censo deve abranger:

- Autoridade da abertura e fechamento. `app/templates/core/_drawer_generico.html:12-48,83-89`
- Reinjeção de Postos. `app/templates/colaboradores/postos.html:94-101,129-136`
- Análise, progresso e publicação de Holerites. `app/templates/holerite/_lote_drawer.html:19`, `app/templates/holerite/_drawer_modo_lote.html:13-19`, `app/templates/holerite/_lote_progresso.html:7-9,119-127`
- Mapas e buscas de arquivados. `app/templates/chamados/fio_colaborador.html:313-318`, `app/templates/chamados/painel_gestao.html:607-612`, `app/static/js/geo-colab-map.js:33-44`, `app/templates/chamados/partials/_busca_arquivados.html:70`, `app/templates/chamados/partials/_meus_arquivados.html:50`
- As duas cascas. `app/templates/base.html:416`, `app/templates/base_app.html:154`

**Prova exigida:** duas aberturas distintas, respostas reais das views entregues em ordem adversarial, POST efetivo no banco de teste e conferência da identidade apresentada e gravada. A resposta superada deve perder o direito de modificar a abertura vigente. `CLAUDE.md:23-25,164-173` [nao verificado]

Quantidade de colaboradores e lotes afetados em produção [nao verificado]. O registro da classe é cabível. Sua abertura como obra independente deve cumprir ENTRADA-DE-OBRA. `CLAUDE.md:233-238`

## 5. Decisão pela lei viva

**DECIDIDO PELA LEI PRINCIPIO 7b e PARADA 3(c): REDUZIR ESCOPO | contestavel.** `CLAUDE.md:162-179,212-224`

- **Fica na UI-SETAS-CLASSE** a navegação do aval, a preservação do recorte na volta, os seletores e a proteção das prévias que alimentam o TXT. `app/templates/ponto/fechamento.html:88`, `app/templates/folha/index.html:18-57,85-129`, `app/templates/folha/exportar.html:23-56`
- **Passa à classe própria** a alteração da gaveta genérica de x_5, seus testes de concorrência e a cura complementar do bloqueio 1. Preservar a cura já construída como ponto de partida dessa classe. `app/templates/core/_drawer_generico.html:12-48,83-89`, `app/folha/tests/test_fechamento_para_folha.py:567-652`

O LACO foi corretamente disparado pela passagem de um para dois bloqueios no mesmo arquivo, mas os achados revelam uma classe de concorrência que ultrapassa o contrato de navegação. A redução segue MENOS-E-MAIS e o escopo literal da LEI-AKITA 9. `x_1_laudo_s14.md:1`, `x_2_laudo_s16.md:1`, `CLAUDE.md:175-179,212-218,30-31`

A L-111 obriga eliminar órfãos deixados pela própria volta. Os escritores examinados são anteriores a ela. `app/docs/LEIS.md:139`

### Validade das provas

| Prova s16 | Destino após alteração |
|---|---|
| Volta de s15 | Evidência histórica da cura original. Preservar seus casos na classe nova. |
| Recorte | Reexecutar RED/GREEN e testes do escopo resultante. | [nao verificado]
| Inteira em curso | Aproveitar como diagnóstico da s16. O novo hash exige própria certificação. |

Fundamento de certificação: `app/docs/LEIS.md:159`, `bin/pista_certifica.sh:54-58,74-75`, `CLAUDE.md:171-174`.

Os 50 verdes, quatro RED e dez mutantes mortos constam de x_2. Logs originais e resultado final da inteira [nao verificado]. Os mutantes seguem exigidos no portão final, conforme o corte vigente. `app/docs/CORTES.md:709`

## 6. Brief para construtor

**Navegação:** preservar os testes de chegada, ida e volta, prévia e parâmetros do POST. Separar o delta compartilhado de x_5. `app/folha/tests/test_fechamento_para_folha.py:173-207,244-347,361-416`

**Gaveta:** quando despachada, exigir estes RED pela regra:

- Trocar o trio com Raio-X aberto, pendente e carregado. Mutante que retira o fechamento na troca. `app/templates/folha/index.html:92`
- Posto A retorna após abertura de B. Mutante que permite reinjeção no corpo global. `app/templates/colaboradores/postos.html:96-101`
- Histórico + Lote reaberto durante análise anterior, incluindo retorno de erro à matriz. Mutante que restaura o alvo global sem vínculo com a abertura. `app/templates/holerite/_lote_drawer.html:19`, `app/holerite/views.py:1584-1593`
- Conferir empresa apresentada, ID submetido e holerites efetivamente gravados. `app/templates/holerite/_lote_progresso.html:119-127`, `app/holerite/motor.py:490-507`

`LEI-AKITA: origem=app/templates/core/_drawer_generico.html:12-48 + app/templates/folha/index.html:92, testemunha=identidade da abertura vigente, RED=troca de recorte e respostas concorrentes de Postos/Holerites, quem-mais-le=censo da secao 4, juizes novos=0, padrao=Single Writer Principle`

## 7. Pergunta de lei

A decisão está coberta pelo PRINCIPIO, pela PARADA 3(c), por MENOS-E-MAIS e pela LEI-AKITA. As incertezas restantes são de reprodução e impacto. `CLAUDE.md:162-179,193-218`

perguntas de lei: 0

## 18/12 22:21 · sessao c47f0880cb73 · ESCADA-PELA-COTA-1312-1825 · verificador · origem=Code

RESUMO: bloqueia 2 | fila 7 | proximo: curar persistencia e identidade temporal do disparo | onde: bin/disjuntor.py:2960

## 1. Bloqueios da c3

| Achado | Veredito c4 | Evidência |
|---|---|---|
| B5 | Fora desta volta e da contagem | Atualização após LIMPEZA-3-ORIGEM, antes do pouso da ESCADA. `.claude/skills/paradas-e-avais/SKILL.md:14` |
| B6 | Curado | Observação e remoção seletiva ocorrem sob a mesma trava. `bin/disjuntor.py:399`, `:2946`, `:2955` |
| B7 | Parcialmente curado. **Bloqueia** | AVISO recuperado e falha de persistência diagnosticada. Autorização antiga ainda pode valer. `bin/disjuntor.py:2960`, `:2967`, `:3007` |
| B8 | Curado | Cinco formas de ilegibilidade, ambas as portas, disparo previamente atendido e preservação de chaves alheias. `bin/tests/test_disjuntor.sh:914`, `:947`, `:2671` |
| B9 | Curado | Existência da cópia, RC, decisão na trilha temporária e preservação dos logs nas duas modalidades. `bin/tests/test_hook_stop_vivo.sh:51`, `:62`, `:76`, `bin/tests/test_disjuntor.sh:1036` |

A mordida dessas testemunhas é demonstrável por inspeção. Resultados efetivos dos controles e mutantes relatados em x_4 [nao verificado].

## 2. B7 — Limite da falha de persistência

**Bloqueia pelo D3 literal.** A seção 4 de x_4 reconhece precisamente o estado incorreto que D3 exigia eliminar.

- Disparo anterior atendido.
- Agent observa 80%, tenta remover `b4_para` e a gravação falha.
- Agent passa, com diagnóstico na trilha.
- Cota retorna a 98%. Stop aceita o handoff anterior. `bin/disjuntor.py:409`, `:2955`, `:2967`, `:3007`.

O mesmo saldo existe quando falha a aquisição da trava. A observação recuperada permite a passagem, mas nenhuma remoção ocorre. `bin/disjuntor.py:2963-2966`.

A testemunha atual introduz obrigatoriamente outra observação desarmada bem-sucedida antes do retorno a 98%. Portanto, cobra a recuperação posterior, deixando escapar a sequência defeituosa. `bin/tests/test_disjuntor.sh:907-910`.

O relato do construtor não comprova uma alteração do aval que dispense D3. Essa dispensa [nao verificado]. Pelo PRINCÍPIO 7b, a entrega obrigatória continua incompleta. `CLAUDE.md:163-167`.

## 3. B10 — Identidade temporal do novo disparo

**Bloqueia, inclusive quando todas as gravações funcionam.** O instante registrado em `desde` é obtido antes da aquisição da trava e da observação que arma a escada. `bin/hook_stop_fila1.py:1698`, `bin/disjuntor.py:2947`, `:3005`.

Intercalação possível:

1. Stop A começa em T0 e demora a adquirir a trava.
2. Em T1, outro Stop aceita o handoff do disparo anterior.
3. Agent observa 97% e remove `b4_para`.
4. A cota retorna a 98%.
5. Stop A retoma, observa 98% e grava `desde=T0`.
6. O próximo Stop aceita o handoff de T1, pois T1 é posterior a T0, embora pertença ao disparo anterior.

A comparação que permite isso está em `bin/disjuntor.py:3005-3008`. As portas compartilham o mesmo estado em `bin/disjuntor.py:141`, `:4451` e `bin/hook_stop_fila1.py:1700`.

A testemunha concorrente fornece ao Stop posterior um `agora` artificialmente posterior, deixando essa inversão temporal sem cobrança. `bin/tests/test_disjuntor.sh:812`, `:827`.

**Destino:** bloqueia por violar a identidade do disparo exigida em D1. `CLAUDE.md:163-167`. Reprodução executada e ocorrência real [nao verificado].

## 4. Travas e latência

- **Posse alongada:** sim. A seção crítica passa a incluir a leitura e análise de até aproximadamente 4 MiB do transcript, a leitura da cota e eventualmente a escrita do AVISO. `bin/disjuntor.py:2865-2903`, `:2937-2949`.
- **Espera adicional:** mesmo um Agent com escada armada tenta adquirir a trava. São 20 tentativas não bloqueantes, com espera acumulada nominal de um segundo em caso de contenção. `bin/disjuntor.py:383-389`, `:2959`.
- **Reentrada:** não encontrei. `_b4_so_aviso` chama `trilha`, que abre e escreve o arquivo diretamente. O caminho termina em I/O, sem chamada a `_com_estado`. `bin/disjuntor.py:216-233`, `:2980-2987`.
- **Inversão de travas:** não encontrei caminho novo de estado para RELATO. O rearme B3 conserva RELATO → estado. A consulta a `sombra.lock` pelo Stop já existia e usa `LOCK_NB`. `bin/disjuntor.py:2258-2269`, `:440-459`, `:3001`.

Impacto de latência e contenção sob carga real [nao verificado]. Destino na fila, F6.

## 5. Exceções e estado indisponível

| Situação | Resultado |
|---|---|
| Agent armado | Continua negado pela observação recuperada. `bin/disjuntor.py:2963`, `:2975` |
| Agent desarmado | Passa com AVISO quando cabível. `bin/disjuntor.py:2938-2942`, `:2977` |
| Stop armado | Devolve `None` ao hook, que segue seu caminho normal de recuperação. `bin/disjuntor.py:2965`, `:3012`, `bin/hook_stop_fila1.py:1875-1887` |
| Erro após observação | Continua propagado ao tratador da porta. `bin/disjuntor.py:2961-2962` |

As negativas anteriores do censo, do juiz do aval e do modelo continuam ocorrendo antes de B4. `bin/disjuntor.py:4443-4451`, `:4518-4527`.

O Stop continua respondendo, mas pode deixar de exigir o handoff quando o estado está indisponível. Essa recuperação já existia na porta do Stop. `bin/hook_stop_fila1.py:1718-1725`. O reaproveitamento posterior da autorização integra B7.

## 6. Selo do Stop

- **Múltiplas linhas:** a busca aceita qualquer linha nova correspondente ao padrão, independentemente de avisos intermediários. `bin/tests/test_hook_stop_vivo.sh:76`.
- **BLOCK:** as quatro saídas de bloqueio usam o mesmo escritor e formato, com motivos diferentes aceitos pelo padrão. `bin/hook_stop_fila1.py:48`, `:1858`, `:1881`, `:1890`, `:1896`.
- **Raiz sem logs:** `_trilha` cria o diretório. A ausência da trilha original gera apenas alarme. `bin/hook_stop_fila1.py:46`, `bin/tests/test_hook_stop_vivo.sh:93-99`.
- **Silêncio por falha aberta:** fica corretamente vermelho no cenário neutro, pois exige `ALLOW fila 1 vazia`. `bin/tests/test_hook_stop_vivo.sh:65`, `:76`, `bin/hook_stop_fila1.py:1973`.

Os testes concorrentes usam eventos para ordenar a execução, mas dependem do prazo real de aquisição da trava e dos timeouts de 15 segundos. Sob atraso suficiente, podem falhar por carga. `bin/tests/test_disjuntor.sh:785`, `:803-826`, `bin/disjuntor.py:383-389`. Ocorrência [nao verificado]. F6.

## 7. Censo de leitores e escritores

| Objeto | Resultado |
|---|---|
| `escada` | Juiz único, palavra prioritária e limiar inclusivo. `bin/disjuntor.py:2913-2927` |
| `b4_decide` e `b4_stop` | Usam a transição comum. `bin/disjuntor.py:2974`, `:3012` |
| `ler_cota` | Delega ao leitor existente. `bin/disjuntor.py:2836-2839` |
| `cota.json` | Escritor existente preserva publicação atômica. `bin/statusline_cota.py:45-54` |
| Codex | Decisão continua pelo anexo, sem freio de cota. `bin/disjuntor.py:3140-3156` |
| ESTADO | Continua consumindo a medida existente. `bin/disjuntor.py:4655`, `bin/gerar_estado.py:279` |
| R15 | Leitor direto recebe raiz vazia explícita. `bin/tests/test_orcamento_contexto.sh:798` |

Não encontrei segundo juiz, segundo escritor de cota ou derivação paralela no caminho examinado. `bin/disjuntor.py:2820`, `:2930`, `bin/statusline_cota.py:54`.

## 8. Fila

| Achado | Estado incorreto ou saldo | Destino |
|---|---|---|
| F1 | AST admite leitura indireta fora das funções enumeradas. `bin/tests/test_disjuntor.sh:1122` | Fila |
| F2 | ESTADO e status line ainda arredondam 97,9% para 98%. `bin/disjuntor.py:4892`, `bin/statusline_cota.py:62` | Fila |
| F3 | Leitor aceita booleano produzido externamente. O produtor normal o rejeita. `bin/disjuntor.py:2827`, `bin/statusline_cota.py:28` | Fila |
| F4 | Queda e retorno sem observação pelas portas conservam o disparo. `bin/disjuntor.py:2947`, `bin/statusline_cota.py:54` | Fila |
| F5 | Selo principal chamado diretamente pode gerar bytecode. `bin/tests/test_disjuntor.sh:124-127` | Fila |
| F6 | Sensibilidade dos prazos concorrentes à carga e aumento da posse da trava. `bin/tests/test_disjuntor.sh:785-826`, `bin/disjuntor.py:383-389` | Fila |
| F7 | Desaparecimento da base entre a escolha da raiz do selo e a execução do checador pode provocar escrita na raiz julgada. Produtor concorrente [nao verificado]. `bin/tests/test_hook_stop_vivo.sh:47`, `bin/relato_afirma_com_prova.py:101` | Fila |

Classificação pelo `CLAUDE.md:166-168`.

## 9. Portão do pouso [nao verificado]

Permanecem B5 na ordem decidida em D6, a dependência registrada da PETREA-CODEX, selo integral verde, opus final e APROVA-DIFF. `app/docs/BACKLOG.md:3367`, `CLAUDE.md:172-174`, `:301`.

Pouso dos pré-requisitos, resultados do selo integral e aprovações [nao verificado]. [nao verificado]

**Veredito: devolver pelos dois bloqueios B7 e B10.** Ambos permitem reaproveitar autorização de disparo anterior após desarme efetivamente observado. `bin/disjuntor.py:2965-2968`, `:3005-3008`, `CLAUDE.md:163-167`.

Inspeção exclusivamente estática, sem executar selos ou modificar arquivos.

## 18/12 22:20 · sessao 2ec1390bdcfb · PISTA-PESO · construtor · origem=Code

RESUMO: verde | proximo: Code conferir REDs, certificar pouso A e colher opus final/APROVA-DIFF | onde: bin/tests/test_pista_admissao.sh:944

OBRA PISTA-PESO, volta C4, base `19c71b7c79381c48c30fdc643b1a99eec66f11f0`.

## Entrega

- **B1.** O rc real da suíte é persistido em `resultado` antes de inspect, remoção e limpeza. O recibo pode ser publicado com a reserva ainda mantida. A recuperação conserva o resultado conhecido. Uma suíte que retorna 130 conserva esse valor em `resultado` e publica rc 1 no protocolo. `bin/pista.sh:119,199,277,290,318`.
- **B2.** A exclusão `.admissao` protege as transições de estado. A operação demorada usa `.operacao` por job. Ping, estado e espera podem disparar recuperação em segundo plano. `bin/pista.sh:41,404,427,437,541,562,612`, `bin/pista_roda.sh:126`.
- **B3.** A drenagem comprova primeiro a saída dos produtores legados, recupera os abandonados e aguarda os leitores antes de trocar o executor. `bin/pista.sh:696,751,785`.
- **B4.** Cancelamento antes ou depois do lançamento remove a cópia pelo host. A limpeza contempla também uma remoção parcial que deixou o diretório sem `.git`. A falha conserva a possibilidade de repetição. `bin/pista.sh:245,318,369`.
- **F1.** Lançamento comprometido sem resposta, com `ps` vazio, conserva a reserva. A presença posterior do container permite resolver a limpeza. `bin/pista_roda.sh:136,149`, `bin/pista.sh:329-337`.
- **F3.** Recuperações disparadas por ping ou espera acionam a retenção. A varredura e ordenação do histórico ocorrem fora da exclusão de admissão. `bin/pista.sh:404,427,457`.
- **F6.** O Docker falso passou a produzir resultados vermelhos, atrasos parametrizados por etapa e eventos de intercalamento. A identificação e espera pela morte dos processos do selo usam pidfd. `bin/tests/test_pista_admissao.sh:26,203,213,241,556,597`.
- **F7.** A trilha registra o pedido antes da operação e a conclusão antes da publicação terminal do cancelamento. `bin/pista.sh:362,369,652`.

O diff ficou restrito a `bin/pista.sh`, `bin/pista_roda.sh` e `bin/tests/test_pista_admissao.sh`, com o cliente do pouso B preservado. `bin/suite.sh:496-547`, `bin/tests/test_pista_admissao.sh:729`.

## Execução local

**19 casos verdes. 14 mutantes mortos, todos com rc 1.** Os diffs foram aplicados individualmente em cópias temporárias por `git apply`. O selo final retornou rc 0. `bin/tests/test_pista_admissao.sh:944`.

Comando executado:

```bash
PYTHONDONTWRITEBYTECODE=1 TMPDIR=/tmp/tmp.R4gtoYQhEi \
  bash bin/tests/test_pista_admissao.sh
```

A certificação oficial pelo Code, a suíte contra as pistas atuais e o opus final permanecem [nao verificado]. [nao verificado]

## REDs

| Regra | Falha observada sem a cura | Selo |
|---|---|---|
| B1 | Rc real ausente quando a limpeza falha | `bin/tests/test_pista_admissao.sh:556` |
| B2 | Consulta expira após 30 s | `bin/tests/test_pista_admissao.sh:597` |
| B3 | Espera legada expira aguardando o executor morto | `bin/tests/test_pista_admissao.sh:904` |
| B4 | Cópia criada antes do lançamento permanece | `bin/tests/test_pista_admissao.sh:657` |
| F1 | Lançamento inconclusivo termina indevidamente em 130 | `bin/tests/test_pista_admissao.sh:634` |
| F3 | Ping recupera o job, mas deixa o recibo fora da retenção | `bin/tests/test_pista_admissao.sh:690` |
| F7 | Rc terminal publicado antes da trilha | `bin/tests/test_pista_admissao.sh:711` |
| B4 parcial | Remoção inconclusiva da cópia cujo `.git` desapareceu | `bin/tests/test_pista_admissao.sh:657` |

Durante a execução, a fixture de retenção revelou uma corrida entre o nascimento do container e a confirmação do lançamento. Corrigi o teste para aguardar `lancado` antes de matar o dono e simular a saída do container. O caso final passou e o mutante F3 continuou vermelho. `bin/tests/test_pista_admissao.sh:690`.

## Mutantes aplicáveis

Cada bloco deve ser aplicado isoladamente sobre a entrega C4, seguido do caso indicado. [nao verificado]

### D1 — admissão por peso

`capacidade` falhou em `8+8 em 10`. `bin/tests/test_pista_admissao.sh:263`.

```diff
diff --git a/bin/pista.sh b/bin/pista.sh
--- a/bin/pista.sh
+++ b/bin/pista.sh
@@ -441,7 +441,7 @@
     fila = [o for o in ds if not (o / "rc").exists() and not (o / "inicio").exists()]
     if not fila or min(fila, key=ordem) != d:
         return False
-    if medida(ds)["voo"] + peso(d) > capacidade:
+    if False:
         return False
     grava(d / "limpeza", agora())
     grava(d / "inicio", agora())
```

### D2 — FIFO

`fifo` falhou em `ultrapassou dezembro`. `bin/tests/test_pista_admissao.sh:288`.

```diff
diff --git a/bin/pista.sh b/bin/pista.sh
--- a/bin/pista.sh
+++ b/bin/pista.sh
@@ -439,7 +439,7 @@
     if not d.is_dir() or (d / "rc").exists() or (d / "cancelando").exists():
         return False
     fila = [o for o in ds if not (o / "rc").exists() and not (o / "inicio").exists()]
-    if not fila or min(fila, key=ordem) != d:
+    if not fila:
         return False
     if medida(ds)["voo"] + peso(d) > capacidade:
         return False
```

### D3 — conservação da reserva

`morto` falhou na conservação do peso do container vivo. `bin/tests/test_pista_admissao.sh:327,344`.

```diff
diff --git a/bin/pista.sh b/bin/pista.sh
--- a/bin/pista.sh
+++ b/bin/pista.sh
@@ -333,7 +333,7 @@
                 # ps vazio nao prova que o daemon terminou um run sem resposta.
                 raise Recusa(f"pista: {d.name}: lancamento inconclusivo")
             grava(d / "lancado", agora())
-        if (automatico and not normal and not legado_terminal and
+        if (False and automatico and not normal and not legado_terminal and
                 not (d / "cancelando").exists() and estado and
                 estado not in ("exited", "dead", "created")):
             return False
```

### D4 — fechamento

`instala_volta` falhou na recusa de pedido pela porta fechada. `bin/tests/test_pista_admissao.sh:846`.

```diff
diff --git a/bin/pista.sh b/bin/pista.sh
--- a/bin/pista.sh
+++ b/bin/pista.sh
@@ -501,7 +501,7 @@
     capacidade = nucleos()
     segundo = subprocess.check_output(["date", "+%m%d%H%M%S"], text=True).strip()
     with trava():
-        if FECHADA.exists():
+        if False:
             raise Recusa("pista: fechada")
         if par > capacidade:
             raise Recusa(f"pista: peso {par} excede os nucleos")
```

### D5 — retenção

`historico` falhou na contagem de 200 terminados. `bin/tests/test_pista_admissao.sh:435`.

```diff
diff --git a/bin/pista.sh b/bin/pista.sh
--- a/bin/pista.sh
+++ b/bin/pista.sh
@@ -468,7 +468,7 @@
             if rc:
                 (visiveis if fim_visivel(d, rc) else ocultos).append(d)
         visiveis.sort(key=ordem)
-        antigos = visiveis[:-200] + ocultos
+        antigos = ocultos
         ARQUIVO.mkdir(exist_ok=True)
         for inicio in range(0, len(antigos), 32):
             with trava():
```

### D12 — cancelamento impede lançamento

`copia_cancelada` falhou em `lancou apos cancelar`. `bin/tests/test_pista_admissao.sh:657`.

```diff
diff --git a/bin/pista_roda.sh b/bin/pista_roda.sh
--- a/bin/pista_roda.sh
+++ b/bin/pista_roda.sh
@@ -130,8 +130,6 @@
                 return
             il, img_id, pg, labels = preparado
             with trava():
-                if not autorizado():
-                    return
                 grava(R / "dados_suite", json.dumps({"sha": sha, "il": il, "img_id": img_id, "pg": pg}))
                 grava(R / "lancamento", pista["agora"]())
             r = docker("run", "-d", "--name", "pista_" + id, "--cpus", par,
```

### B1 — persistência do resultado real

`remocao_falha` falhou em `rc real nao foi gravado antes da limpeza`. `bin/tests/test_pista_admissao.sh:556`.

```diff
diff --git a/bin/pista.sh b/bin/pista.sh
--- a/bin/pista.sh
+++ b/bin/pista.sh
@@ -280,7 +280,7 @@
         raise Recusa(f"pista: {d.name}: docker wait ilegivel")
     # Testemunha do rc real, anterior a inspect, rm, ps e remocao da copia.
     with trava():
-        grava(d / "resultado", saida)
+        pass
 
 
 def resultado_conhecido(d):
```

### B2 — exclusão durante consulta Docker

`docker_lento` expirou após 30 segundos. `bin/tests/test_pista_admissao.sh:597`.

```diff
diff --git a/bin/pista.sh b/bin/pista.sh
--- a/bin/pista.sh
+++ b/bin/pista.sh
@@ -229,7 +229,8 @@
 
 
 def container(id, fd):
-    return containers(fd).get("pista_" + id, "")
+    with trava():
+        return containers(fd).get("pista_" + id, "")
 
 
 def passo(d, nome, operacao):
```

### B3 — drenagem dos leitores

`instala_abandonado` expirou esperando o recibo legado. `bin/tests/test_pista_admissao.sh:904`.

```diff
diff --git a/bin/pista.sh b/bin/pista.sh
--- a/bin/pista.sh
+++ b/bin/pista.sh
@@ -740,7 +740,7 @@
             pedido = next((v.split(b"=", 1)[1] for v in env if v.startswith(b"SSH_ORIGINAL_COMMAND=")), b"")
             verbo = pedido.split()[:1]
             if verbo in ([b"espera"], [b"log"], [b"ping"], [b"estado"]):
-                if leitores:
+                if True:
                     encontrados.append(proc.name)
                 continue
         if filho_roda or filho_porta or roda in nomes or porta_antiga:
```

### B4 — remoção da cópia

`copia_cancelada` falhou em `copia anterior ao run sobrou`. `bin/tests/test_pista_admissao.sh:657`.

```diff
diff --git a/bin/pista.sh b/bin/pista.sh
--- a/bin/pista.sh
+++ b/bin/pista.sh
@@ -355,7 +355,6 @@
             passo(d, "limpar bancos", lambda: docker("exec", "-i", "pista_db", "sh", "-c",
                   'exec psql -X -v ON_ERROR_STOP=1 -U "$POSTGRES_USER" -d postgres',
                   fd=fd, entrada=sql))
-    limpa_copia(d, fd, normal)
     return True
 
 
```

### F1 — lançamento sem resposta

`lancamento_incerto` recebeu indevidamente resposta de cancelamento concluído. `bin/tests/test_pista_admissao.sh:634`.

```diff
diff --git a/bin/pista.sh b/bin/pista.sh
--- a/bin/pista.sh
+++ b/bin/pista.sh
@@ -329,9 +329,6 @@
     if em_voo:
         estado = container(d.name, fd)
         if (d / "lancamento").exists() and not (d / "lancado").exists():
-            if not estado:
-                # ps vazio nao prova que o daemon terminou um run sem resposta.
-                raise Recusa(f"pista: {d.name}: lancamento inconclusivo")
             grava(d / "lancado", agora())
         if (automatico and not normal and not legado_terminal and
                 not (d / "cancelando").exists() and estado and
```

### F3 — retenção após recuperação

`retencao_recuperada` falhou em `ping nao arquivou a recuperacao`. `bin/tests/test_pista_admissao.sh:690`.

```diff
diff --git a/bin/pista.sh b/bin/pista.sh
--- a/bin/pista.sh
+++ b/bin/pista.sh
@@ -431,7 +431,6 @@
             cancela_job(d, fd, "dono morto", automatico=True)
         except Recusa:
             return  # Falha conserva o estado e a reserva, para nova tentativa.
-    arquiva()
 
 
 def admite(d, capacidade):
```

### F7 — auditoria anterior ao rc

`auditoria_previa` falhou em `rc saiu antes da trilha`. `bin/tests/test_pista_admissao.sh:711`.

```diff
diff --git a/bin/pista.sh b/bin/pista.sh
--- a/bin/pista.sh
+++ b/bin/pista.sh
@@ -371,15 +371,15 @@
         # A trilha precede a publicacao terminal. A medida posterior projeta
         # a retirada deste job, ainda sob a mesma exclusao.
         depois = medida([o for o in pendentes() if o != d])
-        if not resultado_conhecido(d):
-            trilha(d.name, quem, antes, depois, "limpeza concluida" if legado_terminal else "cancelado")
-        elif quem != "termino" and quem != "dono morto":
+        if resultado_conhecido(d) and quem != "termino" and quem != "dono morto":
             trilha(d.name, quem, antes, depois, f"ja terminou rc={le(d / 'rc')}")
         (d / "limpeza").unlink(missing_ok=True)
         if not (d / "rc").exists():
             terminal(d, 130)
         else:
             (ATIVOS / d.name).unlink(missing_ok=True)
+        if not resultado_conhecido(d):
+            trilha(d.name, quem, antes, depois, "limpeza concluida" if legado_terminal else "cancelado")
 
 
 def cancela_job(d, fd, quem, automatico=False, legado_terminal=False):
```

### B4 adicional — retomada de remoção parcial

`copia_cancelada` falhou em `remover copia inconclusiva`. `bin/tests/test_pista_admissao.sh:657`.

```diff
diff --git a/bin/pista.sh b/bin/pista.sh
--- a/bin/pista.sh
+++ b/bin/pista.sh
@@ -253,14 +253,6 @@
                                    capture_output=True, pass_fds=(fd, preparo_fd), timeout=DOCKER_TIMEOUT)
             except (OSError, subprocess.TimeoutExpired) as e:
                 raise Recusa(f"pista: {d.name}: remover copia: {e}") from None
-            if r.returncode and w.exists() and not (w / ".git").exists():
-                # O git pode ter removido o registro antes de falhar. A
-                # pasta restante continua exclusiva do ID e pode ser podada.
-                try:
-                    shutil.rmtree(w)
-                except OSError as e:
-                    if not normal:
-                        raise Recusa(f"pista: {d.name}: remover copia: {e}") from None
             if r.returncode and w.exists() and normal and (d / "dados_suite").exists():
                 # A suite roda como root na imagem. O helper original e apenas [nao verificado]
                 # para a limpeza normal, nunca para um cancelamento.
```

## Censo dos 24 casos de x_5

| Caso | Destino |
|---|---|
| 1, 2, 3, 8 | Publicação atômica, dono identificado, executor suspenso e staging incompleto em `bin/tests/test_pista_admissao.sh:478`. O abandono depende da identidade do dono. `bin/pista.sh:398`. |
| 4, 5 | Falhas de remoção e Docker inconclusivo em `bin/tests/test_pista_admissao.sh:327,556,634`. |
| 6 | Publicação, retenção, cancelamento e auditoria em `bin/tests/test_pista_admissao.sh:360,453,556,711`. |
| 7 | Colisão em `runs` e arquivo, concorrência e virada anual em `bin/tests/test_pista_admissao.sh:288,307`. |
| 9 | ID exato, prefixos inválidos e recibos legados de sete hexadecimais em `bin/tests/test_pista_admissao.sh:360,395`. |
| 10, 11 | Cancelamentos concorrentes, SQL delimitado, falhas e retomada em `bin/tests/test_pista_admissao.sh:360,657`. |
| 12 | Arquivo concorrente com espera, log e cancela em `bin/tests/test_pista_admissao.sh:395,453`. |
| 13 | Pede durante exclusão do arquivo e histórico de 5.566 entradas em `bin/tests/test_pista_admissao.sh:395`. A varredura ocorre fora da admissão em `bin/pista.sh:457`. |
| 14 | Restauração do histórico e colisão na volta em `bin/tests/test_pista_admissao.sh:825`. |
| 15 | Reconhecimento de cancelamento pelo cliente pertence ao pouso B. `bin/suite.sh:685-754`. |
| 16 | Recusa de peso impossível no servidor em `bin/tests/test_pista_admissao.sh:263`. Elegibilidade antecipada pertence ao B. `bin/suite.sh:589-606`. |
| 17 | Falha de nproc e compatibilidade do ping em `bin/tests/test_pista_admissao.sh:263,729`. Validação dos campos novos pelo cliente pertence ao B. `bin/suite.sh:501-516`. |
| 18 | Conciliação entre ping e estado pertence à fórmula do pouso B. `bin/suite.sh:501-547`. |
| 19 | Fronteira fracionária e mutante C16 pertencem ao B. `bin/tests/test_suite_pista_c16.sh:225-233,365`. |
| 20 | Default remoto 8 em `bin/tests/test_pista_admissao.sh:263`. Default local preservado em `bin/suite.sh:191,665-668`. |
| 21 | Troca concorrente da tag em `bin/tests/test_pista_admissao.sh:519`. |
| 22 | Barreira de instalação, hashes, abandono legado e falhas em `bin/tests/test_pista_admissao.sh:825,904,919`. |
| 23, 24 | Fixtures do ping antigo e âncoras dos mutantes pertencem ao B. `bin/tests/test_suite_pista_c16.sh:89,365`, `bin/tests/test_suite_rota_pista.sh:59,477,721-746,830-839`, `bin/tests/test_suite_pouso_na_pista.sh:133`, `bin/tests/test_acorda.sh:386`. |

## Decisões técnicas a conferir

- Um lançamento já comprometido pela marca `lancamento` pode ter sido recebido pelo daemon. O cancela registra o pedido imediatamente e coordena sua resolução pela exclusão do job. O peso permanece retido perante incerteza, com o ID identificável no estado. `bin/pista_roda.sh:132-149`, `bin/pista.sh:329-337,652-673`.
- Falha de inspect conserva o rc real e registra `oom=1` conservadoramente quando falta a prova de `OOMKilled=false`. A certificação continua exigindo `oom=0`. `bin/pista.sh:290`, `bin/pista_certifica.sh:70-79`.
- A limpeza cancelada utiliza a remoção pelo host. Se permissões do diretório a impedirem, o passo falha e a reserva permanece pendente para repetição. O helper Docker original está reservado à limpeza normal. As permissões efetivas das cópias nas pistas estão [nao verificado]. `bin/pista.sh:245-275`.
- A identificação dos processos legados depende de `/proc`, argumentos, descritores e ambiente. Sua correspondência com os processos reais das duas pistas permanece [nao verificado]. `bin/pista.sh:696`.

## Instalação e volta pela sessão

1. Code conclui a revisão dos REDs, certifica o pouso A com `bin/suite.sh` atual contra as pistas atuais e colhe opus final/APROVA-DIFF. `bin/tests/test_pista_admissao.sh:729,944`. Certificação efetiva [nao verificado].

2. Instalar primeiro `pista` e depois `pista3`, uma por vez. Medir a janela anterior e preparar o par executável em staging, conferindo os SHA256. `bin/pista.sh:681,785`. Operação real [nao verificado].

3. Em cada pista, por acesso administrativo autorizado, executar:

   ```bash
   env -u SSH_ORIGINAL_COMMAND \
     "$staging/pista.sh" --instala "$staging/pista_roda.sh" "$backup"
   ```

   O backup exclusivo conserva o par e os hashes. A porta nova fecha a entrada, drena produtores, abandonados e leitores, troca o executor, confere o par e reabre. `bin/pista.sh:751,785`.

4. Conferir os hashes instalados, ping com `fechada=0`, recibos antigos e um pedido completo com parallel 8. Concluir a primeira pista antes de iniciar a segunda. `bin/pista.sh:486,562,591,785`. Operação real [nao verificado].

5. Medir duas horas antes e duas horas depois por pista, considerando suítes/hora, duração média, tempo do estado e carga. A sessão registra os números no RELATO. O instrumento usa o pedido SSH do `bin/suite.sh`, quem pediu espera o job, o limite é a capacidade da pista e Docker inconclusivo conserva peso. Desligamento por decisão expressa de Ronald. `bin/suite.sh:496-547,665-712`, `bin/pista.sh:437,486,562`. Medições completas [nao verificado].

6. Para desligar, a sessão primeiro reverte, certifica e publica o cliente com ambas as pistas novas abertas. Depois, em cada pista separadamente:

   ```bash
   env -u SSH_ORIGINAL_COMMAND \
     "$staging/pista.sh" --volta "$backup"
   ```

   A volta fecha a entrada, drena, verifica colisões, restaura o histórico, restaura o executor e por último a porta anterior. Conferir hashes, recibos antigos e pedido completo. `bin/pista.sh:816`, `bin/tests/test_pista_admissao.sh:825`. Operação real [nao verificado].

LEI-AKITA — origem `bin/pista.sh` e `bin/pista_roda.sh`, testemunhas `peso`, `inicio` e `resultado`, RED `bin/tests/test_pista_admissao.sh`, consumidor `bin/suite.sh`, juízes novos 0. `bin/pista.sh:277,437,486`, `bin/tests/test_pista_admissao.sh:944`.

_4595 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
