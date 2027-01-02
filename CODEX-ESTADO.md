# CODEX-ESTADO

> Ultima resposta processada: **01/01/2027 23:20** · publicado em **01/01/2027 23:20** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 01/01 23:20 · sessao 00b672abc794 · - · - · origem=Ronald (tmux)

- **3019, DIETA (real 3018): JA FAZ.** Cabeçalho vigente em `bin/codex_pergunta.sh:970-971`, selos `bin/tests/test_codex_pergunta.sh:1456-1465`. Antes, 20,5k caracteres/sed, pico 142k, 695M em 173 sessões (`app/docs/BACKLOG.md:3018`). Registro pouso 13/12 14:06 `app/docs/RELATO.md:10271`.
- **3020, MENOS-E-MAIS (real 3019): JA FAZ.** Item 2 incorporado em `CLAUDE.md:179-184`. Item 1 pousou (`app/docs/BACKLOG.md:3024`). Registro pouso conjunto 11/12 18:56 `app/docs/RELATO.md:8945`.
- **3021, ENTRADA (real 3020): JA FAZ.** Todos os textos vivem em `CLAUDE.md:46-49,222-233,250-291`. Aplicação a todas as obras [nao verificado].
- **3022, CODEX-EFFORT (real 3021): FECHAR ou ESPERA PALAVRA.** Aval de 11/12 18:35: sonda/censo medium, demais high. Hoje ambos os ramos enviam high (`bin/codex_pergunta.sh:1149,1159`). Dano [nao medido]. Sem vaga própria. Moratória restringe obras novas (`app/docs/BACKLOG.md:3445`), não comprova suspensão literal desta antiga. Se retomada, rito pétreo antigo (`CLAUDE.md:348-352`), uma volta.
- **3023, CANÁRIO (real 3022): FECHAR a entrada independente.** Itens 1 e 3 medidos em 12/12: 39 e 195 chamadas, zero inválidas (`app/docs/RELATO.md:9202,9287-9299`). Item 2 isolado, até três voltas, execução [nao verificado] (`app/docs/BACKLOG.md:3022`).
- **3024, UPDATE (real 3023): JA FAZ, saldo de rito.** `app/docs/CORTES.md:1025` registra rito permanente. Dois selos e três chamadas; 26/12 19:23 registro de 0.177.3 já usado, faltam três selos (`app/docs/RELATO.md:653`). Reversão e fumaça [nao verificado].
- **3035, IMPORT-TARDIO (real 3034): OBRA.** Em 30/12, um trem reprovado. O selo ignora import de topo (`bin/import_tardio_contra_o_ar.py:15-18,64-81,168-173`). Registro 10:44: três memórias quebravam, nenhuma após cura daquele trem; 48/48 conferências ficaram verdes no trem velho (`app/docs/RELATO.md:30833,30836`). Exceção à moratória por bug que trava pouso (`app/docs/BACKLOG.md:3445`). Contrato único, `bin/import_tardio_contra_o_ar.py` e `bin/tests/test_import_tardio_contra_o_ar.sh`, RED reproduz módulo novo importado tarde com símbolo ausente no módulo antigo em memória. Exigir vermelho, mantendo caso histórico. Leitores selo e montagem (`CLAUDE.md:151`, `app/docs/CORTES.md:4123`), escritores somente stdout/rc. L-107 (`app/docs/LEIS.md:135`), uma volta proposta, pouso próprio (`.claude/skills/raias-e-pouso/SKILL.md:48-49`). Nenhuma alteração em produto.
- **3036, SELO-MAPA (real 3035): ESPERA PALAVRA.** Linha reposta (`app/docs/MAPA-JUIZES.md:174`), selo continua cego à atribuição `JUIZES['tela']` (`bin/tests/test_mapa_juizes.sh:26-43`, `app/core/juizes.py:756-773`). Uma linha perdida em 30/12, 15:09 registro (`app/docs/RELATO.md:31035`). Regenerar e comparar até liberação. ESMERIL reaberta exclusivamente para receita da prova (`app/docs/CORTES.md:5147,5157-5162`). Pergunta: libera a correção do selo para todas as famílias?

Instrumentos não têm consulta ORM de pessoas/dias. Impacto indireto [nao medido], sonda de chamada, selo ou trem conforme cada instrumento.

## 01/01 23:15 · sessao f55623b40c89 · O280 · verificador · origem=Code

TRIAGEM: segue | onde: app/ponto/calculador/ajustes_semanais.py:141

**1. A leitura da lei se sustenta.**

- Extra diária comum em relógio, conforme `app/docs/CORTES.md:4638` e `app/ponto/calculador/he_diaria.py:120-129`.
- Extra semanal em minutos legais, conforme `app/docs/CORTES.md:4997`.
- Reflexo de um sexto do total semanal, conforme `app/docs/CORTES.md:4989` e `app/docs/LEIS.md:912`.
- A soma nas unidades pagas decorre da leitura conjunta dessas regras. A citação literal de D-5 e D-9 no contrato está [nao verificado].

**2. Mensalista: conta certa.**

- Trabalho legal: 2.580 + 180/7 = 2.605,714286. Extra semanal: 2.605,714286 − 2.520 − 68,571429 = 17,142857. (`ajustes_semanais.py:27-40,86-105`)
- Base: 60 + 17,142857 = **77,142857**. Reflexo: base ÷ 6 = **12,857143**. (`ajustes_semanais.py:118-156`)

**3. Os dois casos estão escritos com gabarito.** (`x_4_casos.md:26-27`)

- A cura do horista produz (2.468,571429 − 68,571429)/6 = **400**, preservando a base do mensalista, conforme o patch fornecido (`x_6_cura_ensaiada_na_11a.patch:12-17,35`). Execução do ensaio [nao verificado].

**4. Nenhum bloqueio restante comprovado nesta triagem.**

- O único chamador fora dos testes publica o resultado no comando de comparação (`app/ponto/management/commands/diff_calculador.py:114-117`). O PRINCIPIO admite encaminhar esse saldo à bateria (`CLAUDE.md:166-174,269-271`).
- O horista tem cura prevista antes da fatia 13 e zero casos informados na sonda (`x_4_casos.md:22-27`). Incidência histórica [nao verificado].

## 01/01 23:14 · sessao 33d0fe4c07a9 · PILULA-UMA-MEDIDA · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 2 | proximo: leitura final | onde: app/colaboradores/tests/test_gaveta_da_ficha.py:96

**Conferências**

1. Os três arquivos coincidem integralmente com os hashes de retorno do anexo x_2. Cor restaurada em `_calendario_grade.html:110` e `espelho.html:206`. Teste da cor retirado de `test_chip_ausencia_duas_linhas.py:221`. Mensagem do commit [nao verificado]. [nao verificado]
2. Os dez escapes permanecem. `editar.html:234,256,263,288`; `gestao_usuarios.html:65,73`; `painel_colaborador.html:25`; `_fech_linha.html:3,63`; `flip_fila.html:17`.
3. Na varredura, nenhum outro comando com nome, razão social ou título cru foi encontrado. Cobertura absoluta [nao verificado].
4. Nenhuma conferência antiga foi retirada ou afrouxada no patch. Inclusive a devolução do foco ao posto. `test_gaveta_da_ficha.py:87-91,118`.
5. Oito grupos da cura passaram, com um teste pulado. Os cinco defeitos plantados foram capturados. `x_5_placar.txt:1-13`. [nao verificado]
6. Nenhuma mudança de consulta, gravação ou informação exibida no patch de produto. Teto respeitado, **10/25 produto e 18/100 teste**. `x_1_peca.patch`; `x_7_construtor.md:4-5`. [nao verificado]

**Fila**

- Ampliar a prova para razão social, título e texto efetivamente exibido na confirmação. Os mutantes previstos já caíram. `test_gaveta_da_ficha.py:96-107`.
- Melhorar a legibilidade da linha longa do onboarding, sem efeito funcional identificado. `editar.html:263`.

## 01/01 23:10 · sessao 6d44ebb395cd · O280 · verificador · origem=Code

RESUMO: bloqueia 14 | fila 3 | proximo: corrigir e plantar os casos abaixo | onde: app/ponto/calculador/fechamento.py:62

C = `app/ponto/calculador/`. T = `app/ponto/tests/`. M = `T/test_o280_fechamento.py`.

**BLOQUEIOS — contraprovas por leitura**

1. D-1. Corte 1 é permitido pelo cadastro, mas vira corte 2. Fevereiro retorna 02/01–01/02. O RED contorna isso passando janela explícita. `app/colaboradores/models.py:46`, `app/ponto/janelas.py:62`, M:51.
2. D-1/D-3. Janela civil com empresa de corte 21 deixa competências oficiais incompletas na carga. Folga autorizada pode ficar indeterminada mesmo com cadastro suficiente. C/dia_e_pares.py:111, C/he_diaria.py:100.
3. D-4. Segunda de feriado recusado, 480 trabalhados de 528 previstos, demais quatro dias completos: 480+4×528−2.520=72 extras semanais. `_retidos(-48)` devolve os 480 inteiros. A semana perde os 72. C/he_diaria.py:67,99, C/ajustes_semanais.py:95.
4. D-4. CCT sem prorrogação, jornada 22–05, previsto 360, trabalho 22–06 sem pausa, decisão pendente: 60 indenizados e 60 extras pendentes. Ambos ocupam 05–06. Com quatro dias diurnos de 525, excedente semanal=540+2.100−2.520=120. Desconta somente 60 e reaproveita outros 60. C/he_diaria.py:26,146,164, C/noturno.py:101, C/ajustes_semanais.py:36.
5. D-2. CCT, 180 extras, primeiras 120 declaradas, restantes 60 pendentes. O degrau de 50% já acabou. A composição lança espera de 60 em HE50 e zero em HE100. C/he_diaria.py:150, C/fechamento.py:62.
6. D-2. CCT, cinco dias de 528, carga 2.520: 120 extras semanais autorizadas sem classe definida. Publica 120 conhecidos em HE50 e HE100 zero respondido. A destinação permanece desconhecida. C/ajustes_semanais.py:96, C/fechamento.py:87.
7. D-2. Mesma semana de 2.640 com consulta de decisões indisponível: espera de 120 sai como `decisao`. A falha da consulta se perde no transporte semanal e no reflexo. C/dia_e_pares.py:99, C/noturno.py:115, C/fechamento.py:39,84.
8. D-8. Mês inteiro fora da vigência, sem dias lavrados: existe pendência de vínculo, mas previsto e trabalhado saem zero respondido por soma vazia. C/fechamento.py:43,101,110.
9. D-8/D-2. Uma saída isolada no buraco entre vínculos gera `saida orfa`, sem par. `_dia` responde trabalhado zero e não registra pendência desse dia. C/dia_e_pares.py:49, C/fechamento.py:53,104.
10. D-9. Isento com 240 minutos efetivamente trabalhados em folga autorizada: `propria` zera trabalhado e a atualização do isento zera também folga trabalhada. Os 240 desaparecem dessas rubricas. C/fechamento.py:66,71–73.
11. D-2. Horista com semana em dúvida: `horista=None`, sem texto específico de descanso do horista. A composição omite a rubrica e o mês pode responder zero ou somente as outras semanas. C/ajustes_semanais.py:143–154, C/fechamento.py:93.
12. D-2/D-10. Plantão cíclico com turno aberto e HE indeterminada: cotas vazias e pendência nula fazem `ha=False`. Reflexo mensal vira zero respondido. C/noturno.py:70, C/ajustes_semanais.py:119, C/fechamento.py:82.
13. D-13. O selo escapa de apelido por atribuição anotada: `a: object = fechar_mes_v3`, seguido de `a()`. Reconhece `ast.Assign`, mas não `ast.AnnAssign`. T/test_s5b_porta_unica.py:94,706. Execução desse mutante [nao verificado].
14. A1/A5. Falta a rubrica financeira total de HE50+HE100 na resposta mensal e nas partes. C/fechamento.py:29–31. Seu preenchimento na 11b [nao verificado].

**ONZE CASOS E ORIGEM — contas refeitas**

- A1. 20×504=10.080, dividido em quatro semanas conservadas. Teste correto. M:61, C/fechamento.py:58,110.
- A2 e origem. 10.080+3×120=10.440. Conhecidos 120, pendentes 120, reflexo conhecido 120/6=20 e outros 20 pendentes. Teste correto na janela injetada. M:66, C/ajustes_semanais.py:139,151.
- A3. 10.080−504−504−120=8.952. Falta 504, abono 504+60=564, atraso 60. Perde um descanso. M:72, C/ajustes_semanais.py:141.
- A4. 14×660=9.240. Dobra cadastrada acrescenta 660 à HE100, também identificada no subconjunto feriado. Reflexo zero. M:78, C/he_diaria.py:108–113.
- A5. 20×420=8.400 relógio; 8.400×8/7=9.600 legais. Teste correto. M:85, C/noturno.py:78.
- A6. Março: 23×504+120=11.712; abril: 22×504=11.088, mais reflexo 20 no domingo 04/04. M:88, C/ajustes_semanais.py:52.
- A7. Dez dias×504=5.040. Limites inclusivos de 08 a 21/02. M:94, C/fechamento.py:129.
- A8. 10×504+7×660=9.660; menos 60 de atraso e 120 de antecipada=9.480. M:99, C/fechamento.py:27.
- A9. Isento sem batidas: previsto 10.080, trabalho e rubricas de ponto zero. Teste correto para esse recorte. M:106, C/fechamento.py:72.
- A10. 19×504+240=9.816 conhecidos; saldo 264 em dúvida. Teste correto. M:110, C/fechamento.py:68.
- A11. 10.080+120=10.200 trabalhados, sem adicional presumido no órfão. Teste usa 13/02, portanto a virada ficou sem prova. M:115, C/fechamento.py:52.

**CONFERÊNCIA D-1 A D-13**

- D-1: porta e cargas em lote, C/fechamento.py:116–146, M:46. Ressalvas 1–2.
- D-2: estrutura e soma corretas; ressalvas 5–7, 11–12. C/fechamento.py:35–46, M:155.
- D-3: domingo para semana, dia para extra diária. M:88, C/fechamento.py:98–100.
- D-4: origem fica correta, contrastada pelos bloqueios 3–4. M:120, C/noturno.py:107.
- D-5: resto do dia correto nos cinco controles: 480−480=0; 480−300−180=0; 480−540+60=0; folga e feriado em folga: 0−540+540=0. C/lavratura_dia.py:90–92, T/test_v3_lavratura_dia.py:93–97.
- D-6: dia calado torna extra semanal indeterminada. C/fechamento.py:86, M:150.
- D-7: folga de 240 autorizada ou pendente fica na rubrica própria, trabalho 10.080; recusada dá 10.320 trabalhados. Reflexo zero. M:138, C/fechamento.py:66.
- D-8: órfão fechado correto, ressalvas 8–9. M:115, C/fechamento.py:52–57.
- D-9: controle sem batidas correto, ressalva 10. M:106, C/fechamento.py:72.
- D-10: cíclica e SDF excluídas da semana. Extra cíclica de 60 dá reflexo não respondido. M:143, C/ajustes_semanais.py:19–24, C/fechamento.py:80–83.
- D-11: reutiliza `sobra`, com ressalva na FAMILIA. C/he_diaria.py:64, C/lavratura_dia.py:90.
- D-12: resposta financeira em memória, sem campos administrativos. C/fechamento.py:23–32.
- D-13: chamadores diretos e apelido simples cobertos. Ressalva 13. T/test_s5b_porta_unica.py:67–102.

**GUARDAS E FILA**

- Soma das partes: `_soma` conserva subtotais e esperas; o teste confirma a identidade, mas aceita subtotais semanticamente errados dos bloqueios 5–6. C/fechamento.py:43–46, M:52–59.
- Consultas: cargas principais chamadas em lote, como no patch anterior. Contagem real por pessoa e dia [nao verificado]. C/fechamento.py:121–127.
- Comando: formato e ordem das linhas preservados no caminho concluído. Valores corrigidos mudam. `app/ponto/management/commands/diff_calculador.py:74–78`. Igualdade em produção [nao verificado].
- Teto: pelo patch fornecido, 184/205 produto, 181/200 testes, 13 do selo excluídas. `numstat` e hash [nao verificado], pois a cópia acessível não tem `.git`. [nao verificado]
- Placar fornecido informa os 33 defeitos pegos e as quatro curas verdes. Execução independente [nao verificado].
- FAMILIA 1. Comparação direta de `he100_feriado_min` com zero ignora `sobra`. Resíduo inferior a um segundo fica na fila. C/lavratura_dia.py:90.
- Fila 2. O teste mensal embaralha batidas, mas sempre passa uma pessoa. Falta provar ordem e isolamento entre pessoas. M:40–51,159. [nao verificado]
- Fila 3. Falta RED mensal específico para SDF e órfão exatamente na virada. M:115,143; cobertura semanal em T/test_v3_ajustes_semanais.py:224.

Leitura somente. Nenhum teste, banco ou arquivo alterado. [nao verificado]

## 01/01 23:08 · sessao 7847d16a014a · ENTRADA-LOTE70-0101 · leitura · origem=Code

RESUMO: achado | proximo: nenhuma | onde: app/docs/BACKLOG.md:1361

O anexo foi fornecido na mensagem. O arquivo `x_1_linhas.md` e o histórico Git não estão disponíveis na cópia, portanto o hash está [nao verificado]. As referências do BACKLOG estão deslocadas em uma linha.

## Instrumentos da fábrica

Teto de todas as entregas encerradas: zero voltas. Os instrumentos abaixo não exigem mudanças de motor, competência exportada, escala, vínculo ou migration. A entrada independente fecha conforme CLAUDE.md:255-283.

**3003 — DISJUNTOR-CENSO-SO-BRIEF-VIVO.** Já faz. Em 26/11, 10:0x, um brief superado recusou a volta 2. Hoje vale o mais recente, preservada a herança de leitores e escritores. Brief antigo ilegível ainda provoca recusa pela guarda vigente. Ocorrência atual [nao verificado]. Sonda: contar recusas causadas exclusivamente por decisão superada. Corte original registrado em app/docs/PROMPTS.md:3019; contrato vivo em .claude/skills/fila-e-dossie/SKILL.md:32-37 e bin/disjuntor.py:3204-3268.

**3008 — VIGIA-OCIOSA.** Absorvida pelo juiz único. Em 07/12, 07:36, um PAREI do ORÁCULO não calou o alarme. Hoje `!` e `lei:` são reconhecidos no bloco inteiro. PAREI comum na segunda linha continua sujeito ao alarme por regra deliberada. Qual era a classe do caso original [nao verificado]. Sonda: contar alarmes contra paradas legítimas. bin/rc_sem_colher.py:801-817; bin/hook_stop_fila1.py:950-970,1732-1756; app/docs/PROMPTS.md:3619.

**3009(1) — INVENTÁRIO, pousos falsos.** Entregue em 07/12 às 10:12. Foram 25+19 candidatos examinados; total confirmado de pousos falsos [nao verificado]. Sonda: confrontar cada declaração POUSADO com o merge citado e `git show --stat`. A entrega fecha, sem construtor. app/docs/RELATO.md:7759,7762,7784.

**3009(2) — INVENTÁRIO, gabarito.** Entregue em 07/12 às 10:12. Insumo de 603 linhas, 887 divergências da competência 11 às 09:50. L-099 encaminha cadastro ao DP e divergência estrutural à dona. Competências 12 e 01 [nao medido]. app/docs/RELATO.md:7755,7764,7776,7784; app/docs/LEIS.md:124.
Sonda de exposição por rubrica, em cada `(mes,ano)` de 12/2026 e 01/2027 — ler `FechamentoMensal.objects.filter(mes=mes,ano=ano)` e `DiaPago.objects.filter(mes=mes,ano=ano,tipo='dia',versao='motor')`; aplicar `eventos_do_fechamento_da_competencia` e `_rubricas_map(empresa)`; selecionar valores não zero nos códigos 25/150/200/243/8069/8792, incluindo `datas_falta` na rubrica correspondente. Contar colaboradores distintos e pares `(colaborador_id,data)` distintos. Divergências exigem o gabarito dessas competências, ausente. app/ponto/models.py:341-363,431-452; app/folha/export.py:239-245,449-535,1231-1240.

**3010(1) — PISTA.** Já faz. Em 07/12 às 09:42, dois recortes seguiram pela pista 3 e outro pela VM. Sonda: contar RED de worktree encaminhado à rota incorreta. app/docs/RELATO.md:7760; bin/suite.sh:368-390,678.

**3010(2) — PAR C9.** Encerrada sem pouso em 17/12. A candidata de 07/12 às 05:39 acrescentava 432 minutos de HE100 em cada um de quatro dias, duas pessoas. Certo pela regra: zero HE automática, aviso à Gestão. Corte de 17/12 às 18:05 mediu cinco pares, três colaboradores na competência 12. Destino atual: lista ao DP; a dívida do motor cruza O280 em `motor_calculo_v2.py`. app/docs/RELATO.md:1541; app/docs/CORTES.md:1033,1042,3693-3705; app/docs/BACKLOG.md:1951.
Sonda B — `r=medir(hoje=date(2027,1,1),competencias=2)` de `ponto.services.teto_na_lista`. Exigir `not r['erros']`; para cada competência, contar `len({x['colab'] ...})` e `len({(x['colab'],x['data']) ...})` em `r['itens']`, filtrando `x['competencia']`. Conta exposição C9. app/ponto/services/teto_na_lista.py:39-97; app/ponto/models.py:27-28.

**3011 — AVAL-CONFERIDO.** Pousado em 11/12 às 18:55, `e53f6d4ed`. Confere aval exigível mais recente, recibo rc=0 e hash do relatório, ou dispensa expressa. Em 11/12 às 07:04 havia zero negativas reais após o marco. Efeito posterior [nao verificado]. Sonda: contar construtores recusados por falta de conferência válida. app/docs/BACKLOG.md:2048; app/docs/RELATO.md:8497,8943; bin/disjuntor.py:3493-3533,3883-3948.

**3012 — AVAL-DO-CHAT.** Pousado em 11/12 às 08:18. Conferência v2 vermelha às 07:59, v5 verde às 08:09. Hoje ordem e escopo passam pela lei viva antes da construção, preservados cortes e `!`. Sonda: aval versus conferência e despacho. CLAUDE.md:208-216,232-245; app/docs/LEIS.md:140; app/docs/RELATO.md:8551.

**3013 — LAÇO.** Pousado junto. Em 11/12 às 07:51, ORÁCULO repetiu dois bloqueios e abriu leitura. A emenda de 19/12 também reconhece repetição da classe entre arquivos distintos, após caso de 14 versões. Sonda: repetição de classe versus despacho de leitura. CLAUDE.md:217-245; app/docs/RELATO.md:8519; app/docs/CORTES.md:1148-1153.

**3014 — TUDO-ANDA.** Aplicação encerrada. Em 11/12 às 07:57 havia 2/4 vagas ocupadas; às 08:05 as duas livres foram destinadas a SAÍDA e ORÁCULO. Hoje o dial é dois construtores; voltar a quatro depende da palavra posterior ao orquestrador. Sonda: minutos de vaga livre com dossiê andável. .claude/skills/fila-e-dossie/SKILL.md:16-24; app/docs/RELATO.md:8529,8538; app/docs/CORTES.md:1092,1475,2672; bin/codex_vagas.conf:1.

**3016 — JUIZ-VE-AVAIS.** Pousado em 12/12 às 07:33, `40e30c8b8`. Recibo HOOK-9G das 20:10 de 11/12 ficou sem colher até 22:43. Hoje o juiz lê raiz e versões, devolvendo rc=3 para conferência pendente. Sonda: recibos sem marca de colheita. app/docs/RELATO.md:9106,9236; bin/rc_sem_colher.py:504-532,926; app/docs/CORTES.md:1024.

**3017 — VOLTA-DO-MEIO.** Pousado em 12/12 às 07:39, `6d4b3f393`. Às 00:50, a FOLHA levou 1.004 segundos, encontrou nove B023 e um selo vermelho. Hoje a volta precede verificador e inteira, incluindo import tardio. Sonda: recortes entregues ao verificador sem volta válida. CLAUDE.md:150-154; bin/volta_intermediaria.sh:54-108; app/docs/RELATO.md:9185,9237; app/docs/CORTES.md:2501-2512.

Para os instrumentos de fábrica, pessoas, dias e dinheiro [nao medido]. As sondas contam eventos da fábrica em dezembro e janeiro. Nenhum cruzamento de arquivos de produto foi encontrado nesses instrumentos, excetuados PAR e o contraste de rubricas. Os literais antigos não localizados em CORTES estão [nao verificado].

## Produto

**3004 — FERIADO-12X36 (FN2 e FD6).** Vivo. Os dois `expectedFailure` permanecem, agora em app/ponto/tests/test_o280_bateria_da_lei.py:6426-6487.
- A — casos sintéticos de 02/09/2026. FN2, 19h–20h e 23h10–07h: HE100 noturna 50→110 minutos. FD6, 07h–13h40 e 17h–19h: HE100 120→100 minutos. O motor ainda desconta por par, embora o juiz aceite a passada por dia. O vigia existente identifica FD6. app/ponto/motor_calculo_v2.py:788-828,2102-2124,3302; app/folha/porta_export.py:321-375.
- B — [nao medido]. Sonda em leitura, para cada `Colaborador.objects.select_related('empresa').iterator()` e competência: obter `ini,fim=janela_fechamento(mes,ano,c.empresa)` e `r=autoridade_do_periodo(c,ini,fim,competencia=(ano,mes)).resultado`. Observar em memória `_escrever_dobra_do_dia` somente em `Motor12x36` e `Motor12x36ComEscala`. Antes do escritor, copiar cada período, recompor HE100 com `_trabalhado_da_base_da_he(p)` e aplicar `_aplicar_he_noturna` à cópia. Agrupar `r.periodos` por `r.dia_da_jornada[id(p)]`, com dois ou mais pares. Comparar a soma atual de `minutos_extra_100_feriado` e `minutos_extra_100_noturna` com as somas retornadas por `dobra_sem_o_suprimido([(trabalhado,intrajornada_indenizada,noturna_cheia),...])`. Contar diferenças por pessoa e pessoa-dia, somando minutos por componente. Conferir o lavrado em `DiaPago` pelo `colaborador_id,mes,ano,data,tipo='dia',versao='motor'`. app/ponto/services/espelho.py:1057; app/ponto/models.py:341-365; app/ponto/janelas.py:66.
- Lei e portão — L-031, L-085, L-086, L-095, L-097; C1 em app/docs/PROMPTS.md:2956. Cruza a bateria O280 e `app/ponto/calculador/regras.py:317-379`. Corte V3 proíbe alteração no v2. Teto autorizado [nao verificado]. **Autoriza ! restrito à passada por dia FN2/FD6, após medição e coordenação com O280?** app/docs/LEIS.md:79,115,117,119-120; app/docs/CORTES.md:3934,5006; CLAUDE.md:123.

**3006 — UI-RESCISAO-V2.** Fatia 1 no ar em 30/12 às 13:04. Desligar, conferir e gerar TXT na mesma gaveta já funciona. O restante segue congelado. app/docs/BACKLOG.md:1546; app/docs/CORTES.md:3804.

- Histórico/estado — há histórico de PDF com autor, data e arquivo, além do acervo de TXT. A lista ainda mostra Efetivado mesmo quando já existe TXT vigente. Exemplo sintético de 05/01/2027 às 12h locais, uma pessoa da prova R7: Efetivado; pela L3 deve aparecer o fato mais adiantado. Impacto [nao medido]. app/folha/tests/test_rescisao_ato_unico.py:33,271-296; app/folha/services/rescisao.py:49-105; app/templates/folha/_rescisao_lista.html:12; app/docs/LEIS-UI.md:31.
- Prazo — permanece registrado, sem campo de quitação verificado. A data efetiva de pagamento e eventual atraso [nao verificado]. Confirmar a regra com DP. app/docs/CORTES.md:3804; app/folha/models.py:261-286.
- Guarda — `julgar_desligamento` ainda aceita data anterior à admissão. Exemplo em memória, 05/01/2027 às 12h, admissão 04/01 e demissão 03/01: aceita; deveria recusar. Caso real documentado: col510, demissão 06/02/2026, admissão 27/04/2026, 32,45 horas fora do TXT da competência 11. Em 23/12 às 16:27, zero pessoas com batidas após a saída nas competências 12 e 01, nessa classe examinada. Caso já encaminhado ao DP. app/colaboradores/services/desligamento.py:59-104; app/docs/RELATO.md:3149-3150.
- B — por empresa e `janela_fechamento`, selecionar `Colaborador.objects.filter(empresa=e,data_demissao__range=(ini,fim))`. Anotar `com_estado_do_desligamento(q)` e `Exists(ExportacaoRescisaoParticipante.objects.filter(colaborador_id=OuterRef('pk'),data_demissao=OuterRef('data_demissao'),substituido_por__isnull=True))`. Contar pessoas e pares pessoa/data de saída por estado e existência do TXT. Para prazo, essa consulta delimita o universo; atraso real depende da quitação. Para guarda, selecionar toda a frota com `data_demissao__lt=F('data_admissao')`; por competência, contar `(c.pk,d)` distintos de `CargaDaJanela([c],ini,fim).dia_das_batidas(c).values()` onde `ini<=d<=fim` e `d>c.data_demissao`. app/colaboradores/models.py:321-327; app/folha/models.py:270-286; app/ponto/turnos.py:3535-3538.
- Teto anterior de uma volta valeu somente à fatia 1. Novo teto [nao verificado]. Guarda consome o juiz registrado na PIRÂMIDE em app/core/juizes.py:287; correção de cadastro/vínculo real exige palavra própria. **Autoriza descongelar histórico pelo fato mais adiantado, prazo confirmado pelo DP e validação de data na porta existente?** app/docs/CORTES.md:3804,881; app/docs/PROMPTS.md:3588.

**3007 — LISTA-DE-GESTAO-TEM-PDF.** Registrada e ainda congelada. Folha já usa o recorte compartilhado com o PDF. O lote de atestados oferece CSV/ZIP, e o parâmetro `formato=pdf` segue para HTML. Caso sintético de 25/09/2026 às 12h, recorte de 12/09, uma linha: HTML; pela regra pretendida, PDF daquela linha. app/folha/views_gestao.py:260-317; app/folha/views_retrato.py:383-431; app/relatorios/views.py:384-398; app/relatorios/tests/test_atestados_lote_tela.py:20,128-135.
- B — [nao medido]. Por empresa e competência 12/01, `linhas=LOTE.linhas(Colaborador.objects.filter(empresa=e),ini,fim,tipos=sorted(CAT.TIPOS_MEDICOS),status=['aprovada'])`. Contar pessoas distintas e pares `(x['colaborador'].pk,d)` para `d in dias_da_ausencia(x['tipo'],x['data'],x['data_fim'],ini,fim)`. São pessoas/dias do universo sem PDF; uso efetivo [nao verificado]. app/ponto/services/atestados_lote.py:32-82; app/ponto/models.py:774-808; app/ponto/turnos.py:3056.
- Cruza aparência e PILULA em `app/templates/ponto/ausencias.html`, componentes de filtro e botão padrão. L1, L6, L9 e L-038 exigem fonte e filtro comuns. Corte de 30/12 registra a entrega junto a RELATORIOS-UI, esperando palavra. Teto novo [nao verificado], zero voltas agora. **Autoriza abrir RELATORIOS-UI com PDF das listas filtradas restantes?** app/docs/CORTES.md:4180,4565-4588; app/docs/LEIS-UI.md:12,68,95; app/docs/LEIS.md:88.

## Fecho

Numeração da primeira coluna conforme o anexo; última coluna conforme a cópia.

| Linha | Item | Saída | Motivo | Arquivo:linha |
|---|---|---|---|---|
| 3003 | Brief vivo | JA FAZ | Censo escolhe decisões vigentes | bin/disjuntor.py:3204 |
| 3004 | FN2 | ESPERA ! | Motor inviolável, erro de HE noturna | app/ponto/tests/test_o280_bateria_da_lei.py:6432 |
| 3004 | FD6 | ESPERA ! | Motor inviolável, excesso de 20 minutos | app/docs/BACKLOG.md:1361 |
| 3006 | Histórico/estado | ESPERA PALAVRA | Histórico existe, promoção de estado congelada | app/docs/CORTES.md:3804 |
| 3006 | Prazo | ESPERA PALAVRA | Prazo reservado à etapa posterior | app/docs/CORTES.md:3804 |
| 3006 | Guarda | ESPERA PALAVRA | Caso no DP, validação ainda congelada | app/docs/RELATO.md:3150 |
| 3007 | PDF | ESPERA PALAVRA | Absorvido na revisão futura de relatórios | app/docs/CORTES.md:4180 |
| 3008 | Vigia | JA FAZ | Juiz reconhece paradas de lei e aval | bin/hook_stop_fila1.py:1732 |
| 3009 | 1 | FECHAR | Inventário entregue | app/docs/RELATO.md:7784 |
| 3009 | 2 | FECHAR | Contraste entregue, destinos definidos pela L-099 | app/docs/RELATO.md:7776 |
| 3010 | 1 | JA FAZ | RED já segue pela pista | bin/suite.sh:368 |
| 3010 | 2 | LISTA AO DP | PAR encerrada, jornada longa vira aviso | app/docs/CORTES.md:1042 |
| 3011 | Censo de aval | JA FAZ | Conferência exigida mecanicamente | bin/disjuntor.py:3493 |
| 3012 | Aval do chat | JA FAZ | Regra publicada | CLAUDE.md:208 | [nao verificado]
| 3013 | Laço | JA FAZ | Repetição provoca leitura | CLAUDE.md:217 |
| 3014 | Vagas | FECHAR | Despachos efetuados, dial posterior vigente | app/docs/CORTES.md:1092 |
| 3016 | Juiz de avais | JA FAZ | Recibo pendente entra na colheita | bin/rc_sem_colher.py:504 |
| 3017 | Volta do meio | JA FAZ | Regra e script vigentes | CLAUDE.md:150 |

**Nenhuma obra independente abre.** As três pendências da rescisão ficam agrupadas na UI-RESCISAO-V2, aguardando palavra. Não há pedido de construtor liberado. app/docs/CORTES.md:3804; CLAUDE.md:255-283.

## 01/01 23:08 · sessao 5445dfb968a7 · PILULA-UMA-MEDIDA · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 7 | proximo: leitura final | onde: app/colaboradores/services/detalhe.py:52

**Conferências**

- (a) A janela original foi preservada. Ambos os extremos, 01/01/2000 e 01/01/2100 à meia-noite UTC, são inclusivos. `app/colaboradores/services/detalhe.py:10,52` `app/ponto/turnos.py:3152-3155`
- O `DateTimeField` do Django interpreta o texto com `+00:00` como o mesmo instante UTC anterior. Execução específica nos limites contra o banco [nao verificado]. `app/ponto/models.py:28`
- (b) As duas telas consultam exatamente o mesmo universo de batidas apuráveis. `app/colaboradores/views.py:1175` `app/colaboradores/services/detalhe.py:52`
- (c) Um módulo antigo em memória pode não conter `DE_SEMPRE`. Porém, a porta antiga que carregava esse módulo já tinha carregado `views.py`. O HUP renova os workers. `app/colaboradores/views.py:3,569` `bin/deploy.sh:302-307`
- (d) Nenhuma asserção antiga retirada ou afrouxada. A preparação do HTML positivo ganhou `tem_app=True`, conferido pela nova prova ORM. `app/colaboradores/tests/test_gaveta_da_ficha.py:82-83,94-113,137`

**Último acesso**

- O bloco já existia no molde e usa a mesma conta enviada para mostrar o login. Sua presença anterior no ar [nao verificado]. `app/templates/colaboradores/partials/painel_colaborador.html:130,159-164`
- O teste anterior exige texto e cor. O Vincular mostra o mesmo dado sob a mesma permissão `ver_cadastro`. `app/colaboradores/tests/test_gaveta_da_ficha.py:83` `app/templates/colaboradores/partials/painel_vinculo.html:115-119` `app/colaboradores/views.py:328,1163`

**Placar e teto**

- 651 testes, um skip, oito defeitos plantados derrubados. `x_5_placar.txt:1-12` [nao verificado]
- Pelo patch fornecido, 15/15 linhas de produto e 25/35 de teste. Nenhuma gravação alterada. `x_1_peca.patch:1` `x_7_construtor.md:29` [nao verificado]

**Fila**

1. Username vazio, sem ocorrência na sonda fornecida. `x_4_triagem.md:5`
2. Divergência histórica do censo, preservado o delta correto de uma leitura. `x_4_triagem.md:22`
3. Prova específica dos limites UTC e do fuso. `app/colaboradores/tests/test_gaveta_da_ficha.py:102-113`
4. Prova visual do aplicativo nativo e dos canais simultâneos. `app/colaboradores/tests/test_gaveta_da_ficha.py:94-113,137`
5. Vincular ainda usa somente PWA. Dado fornecido de 566 ativos e 448 somente nativos. Registro no BACKLOG [nao verificado]. `app/colaboradores/views.py:75,121-123`
6. Numstat independente contra o pai [nao verificado].
7. Ordem da troca dos arquivos durante a publicação [nao verificado]. A cópia antecede o HUP. `bin/molde_fatia/cadeia.sh:35-48`

Aviso da subida deve mencionar o reaparecimento de Último acesso. `app/templates/colaboradores/partials/painel_colaborador.html:159-164`

## 01/01 23:06 · sessao 32f010c96534 · - · - · origem=Ronald (tmux)

**FERIADO-12X36-PASSADA-POR-DIA — ESPERA !.** A falha permanece declarada e reproduzível pela leitura dos testes, sem execução. [nao verificado]

- FN2, 02/09/2026, feriado sintético, 19h–20h e 23h10–07h. HE100 de 110 min, noturna de 50 min em vez de 110 min. FD6, 07h–13h40 e 17h–19h. HE100 de 120 min em vez de 100 min. `app/ponto/tests/test_o280_bateria_da_lei.py:6432–6487`.
- O motor chama o escritor por par `app/ponto/motor_calculo_v2.py:3302`; o juiz já admite todos os pares do dia `:788–828`; o vigia acusa excesso total `app/folha/porta_export.py:321–375`.
- Impacto em produção [nao medido]. FD6 documentado em `app/docs/BACKLOG.md:1361`. Consulta de leitura encaminhada ao coordenador.
- Lei L-085, L-086, L-031, L-095 e L-097 em `app/docs/LEIS.md:79,115,117,119,120`. C1 registrado em `app/docs/PROMPTS.md:2956`; literal em CORTES [nao verificado].
- Arquivo comum com O280, a bateria acima. Proibição explícita de tocar o v2 em `app/docs/CORTES.md:3934`, mantida em `:5006`; exige ! `CLAUDE.md:123`. Teto aprovado [nao verificado].
- Pergunta: autoriza ! restrito à passada por dia do 12x36, com impacto medido e coordenação com O280?



## 01/01 23:06 · sessao 77f136ae44b6 · - · - · origem=Ronald (tmux)

- **3003 JA FAZ.** Brief vivo pelo mtime, herança de leitores/escritores, decisões velhas ignoradas. Brief anterior ilegível ainda recusa, conforme guarda vigente. Exemplo registrado em 26/11 às 10:0x, uma recusa. `bin/disjuntor.py:3153–3166,3204–3231,3253–3268`; `.claude/skills/fila-e-dossie/SKILL.md:32–37`; `app/docs/PROMPTS.md:3019`.
- **3008 JA FAZ.** `!` e `lei:` reconhecidos no bloco inteiro. PAREI comum sem `!` e censo na segunda linha útil continuam listando pela regra vigente. Natureza do PAREI do ORACULO às 07:36 de 07/12 [nao verificado]. `bin/rc_sem_colher.py:729–733,801–817`; `bin/hook_stop_fila1.py:950–970,1732–1756`; `bin/tests/test_rc_sem_colher.sh:594–613,695–702`.
- **3009(1) FECHAR.** Entregue em 07/12 às 10:12, 25+19 candidatos a pouso falso, um exemplo parcial REGISTRADO-INSTRUMENTO. `app/docs/RELATO.md:7751,7759,7762,7784`.
- **3009(2) FECHAR.** Entregue junto, 603 linhas de gabarito, 887 divergências da comp11 às 09:50, dono por rubrica às 10:05. Comp12 e 01 [nao medido]. `app/docs/RELATO.md:7755,7764,7776,7784`. L-099 destina cadastro/batida ao admin e estrutura à dona (`app/docs/LEIS.md:124`; `app/ponto/management/commands/e6_oraculo.py:54`). Sonda de universo gravado em `DiaPago` e `FechamentoMensal`, eventos reais por rubrica e `datas_falta`, deduplicando pessoa/dia; campos em `app/ponto/models.py:341–363,431–452`; `app/folha/export.py:239–245,449–535,1231–1240`.
- **3010(1) JA FAZ.** Dois recortes na pista3 e um na VM em 07/12 09:42. `app/docs/RELATO.md:7760`; `bin/suite.sh:368–390,678`.
- **3010(2) LISTA AO DP.** PAR encerrada sem pouso, MOTOR absorvida pela DIA e congelada; débito do motor transferido ao O280. Regra de 17/12 18:05 manda jornada longa a aviso, teto de 26h mantido, 0 HE automática; comp12 5 pares/3 pessoas. Candidata de 07/12 05:39 pagava 432 min em cada um de quatro dias, correto 0 automático. `app/docs/RELATO.md:1541`; `app/docs/CORTES.md:1042,1136–1140,3693–3705`; `app/docs/BACKLOG.md:1951,2205`. Sonda somente leitura `teto_na_lista.medir(hoje=date(2027,1,1),competencias=2)` com contagem de distintos `colab` e `(colab,data)` por `competencia`, erro zero obrigatório. `app/ponto/services/teto_na_lista.py:39–97`; `app/ponto/models.py:27–28`.
- **3011 JA FAZ.** Pousou 11/12 18:55 `e53f6d4ed`; primeira negativa real ainda [nao verificado], efeito constava zero. Confere o aval exigível mais recente, `confere.rc` rc=0/hash do relatório ou dispensa de Ronald. `app/docs/RELATO.md:8497,8943,12683`; `bin/disjuntor.py:3493–3533,3686–3740,3754–3818,3883–3948`.

Instrumentos têm unidades de chamadas, obras, arquivos e recusas. Colabs/dias de produção [nao medido]; a sonda pertinente para cada instrumento é o seu contador de eventos na janela, sem consulta de modelo de folha, conforme os caminhos acima. Avais originais de 26/11 e 07/12 registrados em `app/docs/PROMPTS.md:3019,3619–3623`; literal correspondente em CORTES [nao verificado]. Nenhuma obra nova sugerida.

## 01/01 23:06 · sessao 21cd6812980f · PILULA-UMA-MEDIDA · verificador · origem=Code

TRIAGEM: bloqueia 1 | onde: app/templates/colaboradores/partials/_form_regularizar.html:12

**1. MESMA CLASSE? Sim.**

- x_4: “perde esses espaços na recusa”. `x_4_leitura_e_triagem_anteriores.md:7`.
- x_1: “o navegador descarta essa primeira quebra”. `x_1_leitura.md:6`.

**2. O FATO.** Na recusa, desaparece somente a primeira quebra inicial da observação. Reprodução no navegador [nao verificado]. `app/templates/colaboradores/partials/_form_regularizar.html:12`.
Ao registrar, o `.strip()` já retiraria todas as quebras e espaços das pontas. O gravado permanece igual. Há perda do digitado na devolução do formulário. `app/colaboradores/views.py:3323,3337,3340`, `app/chamados/services/regularizacao_ext.py:253`.

**3. SEGURA.** Entrega obrigatória do aval descumprida: “o que digitou ainda la”. É o mesmo fundamento da triagem anterior. Nenhum outro motivo de bloqueio demonstrado para esse achado. `x_2_aval.txt:13`, `CLAUDE.md:166-171`.

**4. TROCA.** Sim. Inserir uma quebra imediatamente após `box-sizing:border-box;">`, seguida de `{{ motivo }}</textarea>`, sem indentação adicional. `app/templates/colaboradores/partials/_form_regularizar.html:12`.
No teste, iniciar o motivo com `\n` na linha 32 e exigir `">\n\n  selfie travou no posto  </textarea>` na linha 102. Manter a conferência do gravado na linha 46. `app/chamados/tests/test_regularizacao_criar_view.py`.
**Teto: produto 40/40, testes 61/70.** A observação inicialmente vazia continua vazia, pois o navegador consome a quebra acrescentada. Execução [nao verificado]. `x_3_peca.patch`, `x_2_aval.txt:21`. [nao verificado]

**5. FILA.** Nenhum dos seis estabelece outro bloqueio nesta triagem (`x_1_leitura.md:19-24`, `CLAUDE.md:166-174`).

- Permissão depende de decisão do dono. `x_2_aval.txt:22`.
- Consumidor do diagnóstico e prova visual são conferências pendentes do Pronto [nao verificado].
- Hora sem dia conserva a regra anterior. `app/colaboradores/views.py:3327-3329`.
- Retorno ao parcial pelas entradas normais [nao verificado].
- Numstat real e mensagem do commit [nao verificado]. [nao verificado]

## 01/01 23:05 · sessao 8a0a12fa72f2 · - · - · origem=Ronald (tmux)

- **3012 AVAL-DO-CHAT — JA FAZ.** Pousado em 11/12 às 08:18, merge `0844e7bab`. Ordem e escopo passam pela lei viva, preservados corte Ronald e `!`. CLAUDE.md:208-216,232-245; app/docs/RELATO.md:8551; app/docs/LEIS.md:140.
- **3013 LAÇO — JA FAZ.** Mesma entrega. Em 11/12 às 07:51, ORÁCULO teve dois bloqueios em cada laudo e disparou leitura, suspendendo novo construtor. Agora contempla também repetição da classe e testes da suíte. CLAUDE.md:217-245; app/docs/RELATO.md:8519; app/docs/CORTES.md:1148-1153.
- **3014 TUDO-ANDA — FECHAR.** Em 11/12 às 07:57, havia duas vagas ocupadas de quatro. Às 08:05, as vagas livres receberam SAÍDA e ORÁCULO. Hoje são dois construtores por corte posterior. app/docs/RELATO.md:8529,8538; .claude/skills/fila-e-dossie/SKILL.md:16-24; app/docs/CORTES.md:1092,1475,2672; bin/codex_vagas.conf:1.
- **3016 JUIZ-VE-AVAIS — JA FAZ.** Em 11/12, recibo das 20:10 ficou sem colher até 22:43. O código atual lista o recibo com rc 3, inclusive em subdiretório de versão. Pousou em 12/12 às 07:33; efeito registrado às 08:28. app/docs/RELATO.md:9106,9236,9261; bin/rc_sem_colher.py:504-532,904,926; bin/tests/test_rc_sem_colher.sh:1173-1177.
- **3017 VOLTA-DO-MEIO — JA FAZ.** Em 12/12 às 00:50, a primeira volta da FOLHA levou 1.004 segundos e encontrou nove B023 e um selo vermelho. Pousada às 07:39, merge `6d4b3f393`. Regra vigente contempla impacto e import tardio. app/docs/RELATO.md:9185,9237; CLAUDE.md:150-154; bin/volta_intermediaria.sh:54-108; app/docs/CORTES.md:1027,2501-2512.

Para os cinco, teto de abertura zero, nenhum arquivo das obras de produto indicadas em comum nos caminhos examinados. Instrumentos da fábrica não têm consulta de colabs/dias. Impacto atual [nao medido], sondas mínimas por despachos, pares de laudos, minutos de vaga ociosa, recibos não colhidos e recortes sem volta. Execução atual [nao verificado].

## 01/01 23:05 · sessao c5e9fcb3202b · O280 · construtor · origem=Code

RESUMO: achado | proximo: sessão conferir os REDs, mutantes e divergências do contrato | onde: app/ponto/janelas.py:27

## Entrega

Reproduzi integralmente o x_4_troca.patch na cópia. Os **11 hashes de destino coincidem com os do anexo**. A verificação sintática por AST passou nos 11 arquivos. [nao verificado]

A troca está sem commit. Suite, execução dos REDs e morte dos 33 mutantes [nao verificado]. [nao verificado]

| Categoria | Linhas acrescentadas | Teto | Folga |
|---|---:|---:|---:|
| Produto | 184 | 205 | 21 |
| Testes | 181 | 200 | 19 | [nao verificado]
| Selo | 13 | Fora do teto | — |

A contagem inclui os dois arquivos novos, com 146 e 163 linhas, respectivamente. [fechamento.py:1](/home/ronald/wt-codex-o280-225624/app/ponto/calculador/fechamento.py:1) e [test_o280_fechamento.py:1](/home/ronald/wt-codex-o280-225624/app/ponto/tests/test_o280_fechamento.py:1).

## Conferência D-1 a D-13

Nas referências abaixo, `C/` significa `app/ponto/calculador/` e `T/` significa `app/ponto/tests/`.

| Decisão | Leitura | Onde |
|---|---|---|
| D-1 | Porta única e cargas em lote. Ressalva no corte 1. | C/fechamento.py:116-146 |
| D-2 | Estados distintos e rubricas sem resposta explícita. Ressalva sobre subtotais de classe indeterminada. | C/fechamento.py:23-46,87-92,111-113 |
| D-3 | Ajustes pelo domingo e parcelas diárias pela jornada. | C/ajustes_semanais.py:43-55, C/fechamento.py:98-100 |
| D-4 | Retidos transportados e deduzidos do excedente. Achado abaixo para feriado recusado abaixo do previsto. | C/he_diaria.py:62-67,99-103,146-164, C/noturno.py:107, C/ajustes_semanais.py:31-40,88-89 |
| D-5 | Dobra prevista e folga autorizada tratadas no resíduo. | C/lavratura_dia.py:89-92 |
| D-6 | Dia sem batida e sem decisão torna a extra semanal indeterminada. | C/fechamento.py:85-91 |
| D-7 | Rubricas próprias e exclusão do reflexo. | C/fechamento.py:66-71, C/ajustes_semanais.py:116-119 |
| D-8 | Órfão soma trabalho cru. Ressalva para mês sem dias lavrados. | C/fechamento.py:52-57,98-110 |
| D-9 | Rubricas de ponto do isento zeradas e ajuste excluído. | C/fechamento.py:72-73,100 |
| D-10 | Cíclica e SDF excluídas da semana. Reflexo indeterminado quando há extra diária. | C/ajustes_semanais.py:19-24, C/fechamento.py:80-83 |
| D-11 | Reutiliza `sobra`. Há comparação direta de minutos que merece correção. | C/he_diaria.py:64, C/lavratura_dia.py:90 |
| D-12 | Composição financeira em memória. | C/fechamento.py:23-32,110-114 |
| D-13 | Selo transferido para a cadeia comando → mês → parcelas. | T/test_s5b_porta_unica.py:67-102, app/ponto/management/commands/diff_calculador.py:74 |

## Divergências encontradas

Preservei o anexo exatamente, conforme solicitado.

1. **Corte 1.** O caso de origem passa `janela=(ini,fim)` explicitamente. A porta, quando chamada pelo comando, utiliza `janela_fechamento`, cujo juiz limita o corte ao mínimo 2. Portanto, uma empresa cadastrada com corte 1 não obtém fevereiro civil por essa chamada. `app/ponto/janelas.py:22-34,62-69`, C/fechamento.py:119, T/test_o280_fechamento.py:51.

2. **Feriado recusado com trabalho inferior ao previsto.** Para 300 minutos trabalhados e 480 previstos, `_retidos` recebe −180. `sobra(-180)` é diferente de zero, `_he` rejeita a cota negativa e `_retidos` devolve todo o trabalho como retido. Os 300 minutos normais acabam excluídos do excedente semanal. C/he_diaria.py:36-40,62-67,99.

3. **Mês inteiramente fora da vigência.** Se `do_mes` estiver vazio, `_soma([])` devolve zero respondido, inclusive para previsto e trabalhado, embora exista a pendência de vínculo. Isso contraria D-8. C/fechamento.py:43-46,98-110.

4. **Classe semanal indeterminada.** Quando `s.classe` é `None`, o código preserva `s.autorizada` como conhecido de HE50, embora essa classificação ainda esteja sem resposta. C/ajustes_semanais.py:92-113, C/fechamento.py:87-90.

5. **D-11.** A condição `n.he100_feriado_min` compara implicitamente um total de minutos com zero, sem passar por `sobra`. C/lavratura_dia.py:90.

6. **Inventário A1.** O total financeiro de HE, correspondente à soma de HE50 e HE100, ainda não possui rubrica mensal própria. C/fechamento.py:27-31. Sua entrega na 11b [nao verificado].

## REDs e mutantes

A BASE não possui a porta mensal. Os testes mensais, transplantados literalmente para ela, encontram primeiro a ausência do módulo importado. T/test_o280_fechamento.py:5-7.

Abaixo estão os motivos financeiros esperados do RED-CERTO e os mutantes específicos a conferir com a porta presente. Execução [nao verificado].

| RED em `T/test_o280_fechamento.py` | Conta esperada e mutante |
|---|---|
| 01, linha 61 | 20 × 504 = 10.080. Zerar `trabalhado` em `_dia`. |
| 02, linha 66, caso de origem | 10.080 + 360 = 10.440, 120 conhecidos, 120 pendentes, reflexos de 20 conhecidos e 20 pendentes. Restaurar `tolerados = []` em C/noturno.py:107. |
| 03, linha 72 | 8.952 trabalhados + 504 falta + 564 abono + 60 atraso = 10.080. Trocar `abonado='abono'` por `abonado='falta'`. |
| 04, linha 78 | 14 × 660 = 9.240, dobra de 660 quando cadastrada. Restaurar a expressão anterior de `residuo`. |
| 05, linha 85 | 8.400 × 8/7 = 9.600. Trocar `noturno='noturno_legal'` por `noturno='noturno_relogio'`. |
| 06, linha 88 | Março 11.712 trabalhados, abril 11.088 e reflexo de 20. Zerar `ajuste` em `_compoe`. |
| 07, linha 94 | 10 × 504 = 5.040. Tornar exclusivo o limite de admissão em C/fechamento.py:129. |
| 08, linha 99 | 9.660 previstos − 180 = 9.480 trabalhados. Trocar o mapeamento de antecipada pelo de atraso. |
| 09, linha 106 | Previsto 10.080, rubricas de ponto zeradas. Retirar a atualização do isento em C/fechamento.py:72-73. |
| 10, linha 110 | 19 × 504 + 240 = 9.816 conhecidos, 264 em dúvida. Usar `trabalho = linha['trabalho']` sem a condição de dúvida. |
| 11, linha 115 | 10.080 + 120 órfãos = 10.200. Substituir `cru` por zero. |
| Recusa, linha 120 | A extra recusada não reaparece na semana. Retirar `h.retidos` dos tolerados. |
| Noturno semanal, linha 133 | 4 × (5 × 480 × 8/7 − 2.520), integralmente noturno. Zerar a soma de `t.noturnos`. |
| Folga, linha 138 | 240 na rubrica própria, trabalho normal 10.080. Tornar `propria` sempre falso. |
| Não respondido, linha 143 | Banco, média cíclica, reflexo cíclico e ausência de vínculo preservam seu estado. Restaurar zero na resposta cíclica ou retirar `calado`. |
| Três estados, linha 155 | Consulta, decisão e dúvida distintas. Forçar `estado = 'duvida'` em `_rubrica`. |
| Propriedades, linha 159 | Mesmos fatos, mesma resposta e previsto independente. Trocar `previsto='previsto'` por `previsto='trabalho'`. |

### REDs dos dois achados do x_2

| Caso | Motivo do vermelho sem a cura | Onde |
|---|---|---|
| Feriado cheio | Resíduo incorreto de 480 | T/test_v3_lavratura_dia.py:94 |
| Feriado 5h | Resíduo incorreto de 300 | T/test_v3_lavratura_dia.py:95 |
| Feriado 9h | Resíduo incorreto de 480 | T/test_v3_lavratura_dia.py:96 |
| Plantão 12x36 | Resíduo incorreto de 660 | T/test_o280_fechamento.py:78-84 |
| Folga autorizada | 540 minutos acusados como excedente da identidade | T/test_v3_lavratura_dia.py:97 |
| Recusa semanal | Excedente residual volta a ser autorizado | T/test_v3_ajustes_semanais.py:91-98 |
| Dia misto recusado | Perda dos 480 minutos retidos, 1.140 − 660 | T/test_v3_he_diaria_dos_julgados.py:153-154 |

Mutantes correspondentes: restaurar `(extra or 0)` no cálculo do resíduo, retirar os retidos da lista dos tolerados e restaurar `()` no ramo de dobra mista recusada. C/lavratura_dia.py:92, C/noturno.py:82-83,107.

## Lacunas de teste e defeitos a plantar [nao verificado]

| Lacuna | Trecho literal → substituição proposta para mutante |
|---|---|
| Ordem e isolamento entre duas pessoas | `creditos[cid]` → `creditos[ids[0]]`. O auxiliar atual sempre passa `[self.colab]`. C/fechamento.py:130, T/test_o280_fechamento.py:51 |
| Competência oficial sem janela explícita | `ini, fim = janela or janela_fechamento(mes, ano, empresa)` → `ini, fim = janela`. Todos os casos mensais atuais passam janela. C/fechamento.py:119, T/test_o280_fechamento.py:51 |
| SDF mensal | `if d.base is None and d.causa != 'ciclo misto com escala semanal':` → a mesma condição acrescida de `and d.causa != 'SDF: parcela fixa'`. C/fechamento.py:80, T/test_o280_fechamento.py:143 |
| Fração inferior a um segundo retida | `if not trechos or not sobra(minutos):` → `if not trechos or not minutos:`. O teste direto usa 30 minutos. C/he_diaria.py:64, T/test_o280_fechamento.py:132 |

A morte desses mutantes [nao verificado]. Os casos de feriado recusado abaixo do previsto e de mês vazio precisam primeiro de RED para os defeitos já presentes.

## Guardas finais

- `except` novo: **0**.
- Ocorrências textuais novas de `fallback`: **0**.
- Fallback semântico encontrado: **1**, em `return he[4][0].trechos if he else trechos`. C/he_diaria.py:67.
- Funções de teste do arquivo novo: máximo de 13 linhas. A função preexistente `test_B04_B08_B09_B20_complementos`, ampliada pelo anexo, ficou com 67 linhas. T/test_v3_lavratura_dia.py:66.
- As duas questões jurídicas permanecem abertas conforme o aval. Quantidades de pessoas atingidas [nao verificado].

**Diff entregue exatamente como ensaiado.** Os achados acima ficam para julgamento da sessão antes da aprovação.

## 01/01 23:04 · sessao 1e05631cf590 · PILULA-UMA-MEDIDA · construtor · origem=Code

RESUMO: achado | proximo: sessão conferir RED, mutantes e suíte | onde: app/templates/colaboradores/partials/painel_colaborador.html:159

Apliquei exatamente a troca do anexo. Os seis hashes resultantes do diff coincidem com os fornecidos. [nao verificado]

**Decisões conferidas**

- V-1. Janela UTC preservada nas duas telas. `app/colaboradores/services/detalhe.py:10,52`, `app/colaboradores/views.py:1175`.
- V-2. Login lido na consulta da pessoa. `app/colaboradores/views.py:1170,1239`.
- V-3. Aplicativo julgado por `canal_de_push`, preservando a data da PWA. `app/core/canal.py:19`, `app/templates/colaboradores/partials/painel_colaborador.html:150`.
- V-4. Pendente mensal reancorado. `app/core/juizes.py:910`.
- V-5. Censo reduzido de 142 para 141 legítimos. `bin/esmeril_batida_censo_de_hoje.txt:4`.

**Ressalva:** fornecer `colab_user` também reativa o Último acesso. Isso coincide com o brief atual e mantém o efeito apontado pela triagem. `app/templates/colaboradores/partials/painel_colaborador.html:159-164`.

A quantidade de pessoas afetadas pela pílula do Vincular permanece [nao verificado].

**RED e mutantes previstos**

- Omitir `colab_user` deve derrubar a asserção de login.
- Considerar somente PWA deve derrubar a asserção de aplicativo nativo.
- Restaurar a contagem crua deve produzir 4 em vez de 2.
- Retirar a janela deve incluir a batida de 1999.

Todos cobertos pelo caso em `app/colaboradores/tests/test_gaveta_da_ficha.py:94-113`. Execução e certificação [nao verificado].

**Teto medido:** produto **15/15**, teste **25/35**, conforme `git diff --numstat HEAD`, incluindo registro e censo. [nao verificado]

Diff entregue na cópia, sem commit. [nao verificado]

## 01/01 23:04 · sessao ab30d62ef604 · PILULA-UMA-MEDIDA · verificador · origem=Code

RESUMO: bloqueia 1 | fila 6 | proximo: preservar a quebra de linha inicial | onde: app/templates/colaboradores/partials/_form_regularizar.html:12

**(a) Observação**

- As seis recusas devolvem o texto original do POST, inclusive vazio ou composto apenas de espaços. `app/colaboradores/views.py:3331-3341`.
- **Bloqueio:** se a observação começar com uma quebra de linha, o navegador descarta essa primeira quebra ao interpretar o `<textarea>`. O teste atual confere o HTML, sem conferir o valor efetivo do campo. `app/templates/colaboradores/partials/_form_regularizar.html:12`, `app/chamados/tests/test_regularizacao_criar_view.py:102`. Reprodução no navegador [nao verificado].
- Sinais de menor, aspas e fechamento de tags recebem o escape automático do Django. `app/config/settings/base.py:72-87`, `app/templates/colaboradores/partials/_form_regularizar.html:12`.

**(b) Gravado:** permanece igual. O escritor recebe o motivo aparado, a mesma categoria e os mesmos itens, na mesma ordem. `app/colaboradores/views.py:3322-3337`, `app/chamados/services/regularizacao_ext.py:234-260`.

**(c) Conferências antigas:** nenhuma retirada ou afrouxada. Permissão, criação, chamado, quantidade de itens e selo preservados. `app/colaboradores/views.py:3316-3318`, `app/chamados/tests/test_regularizacao_criar_view.py:38-55`, `app/core/tests/test_selo_volta_ao_contexto.py:639-663`.

**Prova:** 415 testes, um pulado. Os quatro defeitos do placar atual foram detectados. Os quinze anteriores permanecem cobertos. `x_5_placar.txt:1-6`, `x_3_leitura_anterior.md:23`. [nao verificado]
**Teto:** produto 39/40, testes 61/70, conforme anexos. `x_7_construtor.md:20-27`. [nao verificado]

**Fila**

1. Quem pode regularizar quem depende de decisão do dono. `app/colaboradores/views.py:3316-3318`.
2. Abertura pelo consumidor do diagnóstico [nao verificado].
3. Prova visual das entradas, teclado e duas resoluções [nao verificado].
4. Hora inválida sem dia continua ignorada, preservando a regra antiga. `app/colaboradores/views.py:3327-3329`.
5. Retorno a parcial interno merece conferência. `app/core/respostas.py:80-118`.
6. Numstat Git real e mensagem do commit [nao verificado]. [nao verificado]

## 01/01 23:03 · sessao 4c3d9665c59a · O280 · leitura · origem=Code

RESUMO: achado | proximo: curar somente a unidade do descanso do horista | onde: app/ponto/calculador/ajustes_semanais.py:158

**1. DECIDIDO PELA LEI V3-TERCEIRO-BLOCO | contestável.**

- Extra diária noturna em jornada comum: “60 min de hora extra, os 60 noturnos”. É minuto de relógio, conforme o caso escrito em `CORTES.md:4638`.
- O dia publica `legais` quando a régua é legal e o turno é partido. Nos demais casos, publica `relogio`. `he_diaria.py:120-129`.
- Extra semanal: “opcao B, minutos legais, com o mesmo fator que o motor novo ja usa para o noturno daquele dia”. `CORTES.md:4997`.
- Portaria, conforme o aval: “a extra habitual reflete no descanso em um sexto do total da semana”. `CORTES.md:4989`, `LEIS.md:912`. Texto integral da Portaria [nao verificado].
- D-5 determina “extra do dia decidida, mais a extra da semana autorizada”. `x_3_contrato.md:42` (anexo).

**Resposta: o reflexo soma cada extra na unidade em que é paga**, pela leitura conjunta dessas regras.

**2. Motor de hoje:** paga 60 minutos de HE diária e calcula reflexo de 60 ÷ 5 × 2 = **24 minutos**. `motor_calculo_v2.py:3894-3908,3974-3988`.

**3. A 9b está certa no caso do mensalista.** Trabalho legal = 2.580 + 180/7 = 2.605,71. Extra semanal = 2.605,71 − 2.520 − 68,57 = 17,14. Reflexo = (60 + 17,14)/6 = **12,86**. Converter ambas daria 14,29. `ajustes_semanais.py:86-105,118-156`.

**4. A dedução semanal está certa.** `_parcelas` mede os trechos pagos convertendo-os em minutos legais, independentemente da unidade publicada. Deduz 68,57, exatamente uma vez. `ajustes_semanais.py:27-40,94-105`. [nao verificado]

**5. Cura sobre x_5.** Preservar a base `decidida+(s.autorizada or 0)` da 11a. Para o horista, D-9 determina “horas normais da semana divididas por seis”. `x_3_contrato.md:46`, `CORTES.md:4989`.
- Em `noturno.py:12-13`, acrescentar `pendentes` ao namedtuple, com default `()`. Na linha 116, acrescentar ao construtor `_unir(t for h in hes if h.pendente_min for t in h.retidos)`, mediante variável local. Quatro linhas adicionadas.
- Inserir antes de `descanso_e_reflexo`, em `ajustes_semanais.py:124`, oito linhas contando os separadores:

```python
def _extras_legais(n):
    fator = n.noturno_legais_min/n.noturno_relogio_min if n.noturno_relogio_min else 1
    ts = [t for q in n.cotas if q.origem not in ('folga','feriado') for t in q.trechos]
    if not n.nao_decide.keys() & set(RUBRICAS[4:]):
        ts.extend(n.pendentes)
    return _minutos(_unir(ts),n.semana.janela,fator)
```

- Na linha 158, substituir `base+espera` por `sum(_extras_legais(diarios[d]) for d in dias if d in diarios)+(s.autorizada or 0)+(s.pendente or 0)`. Uma linha adicionada.
- **RED horista:** 5×480 normais, segunda com 60 extras noturnos. Descanso = (2.468,57 − 68,57)/6 = **400**, hoje 401,43. `ajustes_semanais.py:158`.
- **Teste mensalista:** caso da triagem, exigir base 77,142857 e reflexo 12,857143. `ajustes_semanais.py:142,156`. [nao verificado]
- Produto proposto: 184 + 13 = **197/205**. Testes estimados: 181 + 18 = **199/200**, reutilizando `test_v3_ajustes_semanais.py:22-40,195-198`. Contagem em diff e execução [nao verificado]. [nao verificado]

**6. Perguntas ao dono: zero.** A leitura conjunta resolve a unidade. Incidência histórica [nao verificado]. Nenhum arquivo alterado.

## 01/01 23:02 · sessao a93877d72d89 · PILULA-UMA-MEDIDA · construtor · origem=Code

RESUMO: verde | proximo: sessão certificar REDs, mutantes e suíte | onde: app/colaboradores/views.py:3340

Troca aplicada. Os hashes dos seis arquivos resultantes coincidem integralmente com `x_1_troca.patch`. Nenhuma divergência de linha identificada. [nao verificado]

### Decisões

- **R-1:** página com `base_tpl` e formulário compartilhado. `app/templates/colaboradores/regularizar.html:1`
- **R-2:** retorno pela autoridade existente, preservando o envelope. `app/colaboradores/views.py:3320`
- **R-3:** sucesso com nome, dias e confirmação pendente. `app/colaboradores/views.py:3343`
- **R-4:** observação integral na recusa e aparada na gravação. `app/colaboradores/views.py:3323`, `:3340`
- **R-5:** data ou hora inválida tratada antes da gravação. `app/colaboradores/views.py:3331`
- **R-6:** permissão 403 preservada. `app/colaboradores/views.py:3317`

### Teto conferido

| Arquivo | Linhas acrescentadas |
|---|---:|
| `colaboradores/views.py` | 22 |
| `colaboradores/services/drawer.py` | 1 |
| `_form_regularizar.html` | 8 |
| `regularizar.html` | 8 |
| **Produto** | **39/40** |
| `test_regularizacao_criar_view.py` | 59 |
| `test_selo_volta_ao_contexto.py` | 2 |
| **Testes** | **61/70** | [nao verificado]

### Mutantes a certificar

- Servir novamente o parcial isolado ou redirecionar ao Painel. `app/chamados/tests/test_regularizacao_criar_view.py:74`, `:77`
- Descartar os valores na recusa ou retirar o tratamento de `ValueError`. `app/chamados/tests/test_regularizacao_criar_view.py:98-109`
- Aparar a observação na recusa. `app/chamados/tests/test_regularizacao_criar_view.py:102`
- Gravar a observação com os espaços das pontas. `app/chamados/tests/test_regularizacao_criar_view.py:46`

`git diff --check HEAD` passou. Suíte, RED executado, mutantes e prova no navegador ficam para certificação da sessão [nao verificado]. Entrega na cópia, sem commit. [nao verificado]

## 01/01 22:58 · sessao 76656159b7b5 · O280 · verificador · origem=Code

TRIAGEM: bloqueia 1 | onde: app/ponto/calculador/ajustes_semanais.py:141

**1. O fato existe.**

- Trabalho semanal legal = 2.400 + 60 × 8/7 = 2.468,571429 minutos. Extra diária publicada = 60 minutos. Excedente semanal = zero. (`noturno.py:77`, `he_diaria.py:120-129`, `ajustes_semanais.py:86-95`) [nao verificado]
- Motor: (2.468,571429 − 60)/6 = **401,43**. Regra: (2.468,571429 − 68,571429)/6 = **400**. (`ajustes_semanais.py:158`, `app/docs/CORTES.md:4989`)

**2. Tamanho.**

- A sonda informa 426 tipos, 1.695 vínculos, 11 horistas em 13 vínculos, todos intermitentes nos dois atributos. Zero horistas em escala semanal. (`x_6_casos_escritos.md:24`, anexo)
- O juiz considera `tipo_base` OU `tipo_ciclo`. A distribuição fornecida é compatível com ele. Implementação da sonda e incidência histórica [nao verificado]. (`regras.py:386-387`)

**3. A outra mistura alcança mensalistas.**

- Caso montado: 5x2, 13h–22h24, uma hora de intervalo, segunda autorizada até 23h24. Trabalho legal = 2.580 + 180/7 = 2.605,71 minutos. (`noturno.py:77`, `ajustes_semanais.py:86`)
- Extra diária em relógio = 60. Extra semanal legal = 2.605,71 − 2.520 − 68,57 = 17,14. (`he_diaria.py:120-129`, `ajustes_semanais.py:27-40,94-105`)
- Reflexo publicado = (60 + 17,14)/6 = **12,86**. Se ambas entrarem em minutos legais, será **14,29**. (`ajustes_semanais.py:118,139-156`) [nao verificado]
- D-5 identifica as classes das extras. O aval determina minutos legais para a apuração semanal. A unidade de composição do reflexo misto permanece sem resposta inequívoca. (`x_3_contrato.md:42`, anexo, `app/docs/CORTES.md:4997-4999`)
- x_6 registra o caso, mas deixa sua resposta numérica para depois. Incidência em mensalistas [nao verificado]. (`x_6_casos_escritos.md:27`, anexo)

**4. Pela lei.**

- A peça calcula em memória e o único chamador de produto publica no comando de comparação. Nenhuma gravação de dinheiro ou alteração de competência foi encontrada nesse caminho. (`ajustes_semanais.py:124-161`, `diff_calculador.py:114-121`)
- D-9 fica cumprido no escopo reduzido, com a exceção e o gabarito de 400 escritos antes da fatia 13. (`CLAUDE.md:170,250-253`, `x_6_casos_escritos.md:26`, anexo)
- O bloqueio restante é a redução da segunda classe sem resposta fechada nem medida própria. MENOS-E-MAIS permite encaminhá-la à bateria. LACO-MEDE-IMPACTO ainda exige demonstrar seu tamanho. (`CLAUDE.md:171,179-182,250-272`)

## 01/01 22:58 · sessao ce06804fe6a1 · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: achado | proximo: Code certificar RED, mutantes e suíte | onde: app/colaboradores/tests/test_uniformes.py:56

Diff entregue na cópia, sem commit. Sintaxe Python e `git diff --check` conferidos. REDs e suíte [nao verificado]. [nao verificado]

| Decisão | Implementação | Mutante a plantar |
|---|---|---|
| U-1 | Escolha da sessão após autorização. `app/colaboradores/views_uniformes.py:52` | `supervisor = request.GET.get('supervisor_id', '')` |
| U-2 | Recorte pelo posto do pedido, compartilhado pela lista e barra. `app/colaboradores/views_uniformes.py:55` | Trocar `p.posto_id` por `p.colaborador.posto_id` no leitor. |
| U-3 | Valor inválido produz recorte vazio. `app/colaboradores/views_uniformes.py:53` | `supervisor = '' if supervisor == 'torto' else supervisor` |
| U-4 | Campo comum com opções e cabeçalho de escolha. `app/templates/core/_filtro_campos.html:33` | Retirar `hx-headers='{"X-Supervisor-Escolha":"1"}'`. |
| U-5 | Aviso atualizado junto da lista, com X. `app/templates/colaboradores/uniformes/lista.html:8` | Retirar `,#uniformes-aviso` do `hx-select-oob`. |
| U-6 | Supervisor explícito nos endereços e retornos. `app/colaboradores/views_uniformes.py:36` | Substituir a leitura do endereço por `request.session.get('supervisor_escolhido', '')`. |
| U-7 | Nome do supervisor no PDF. `app/colaboradores/views_uniformes.py:71` | Substituir o texto do chip por `'texto': supervisor`. |
| U-8 | Mapa único de donos, reaproveitado na visibilidade legada. `app/colaboradores/mixins.py:232` | Restaurar `donos = estrutura.donos_dos_postos(candidatos)` incondicionalmente. |

**REDs preparados**

- A, B, sem supervisor, valores inválidos, Histórico, PDF, sessão e Separar. `app/colaboradores/tests/test_uniformes.py:56`
- Consultas com 1 e 12 postos e preservação da visibilidade legada. `app/colaboradores/tests/test_uniformes.py:290` e `app/colaboradores/tests/test_uniformes.py:266`
- Percurso existente no navegador, incluindo escolha, pílula, aviso e X. `app/colaboradores/tests/test_smoke_uniformes.py:112`

**Teto conferido pelo `git diff --numstat HEAD`**

| Medida | Entregue | Teto |
|---|---:|---:|
| Produto | 36 | 39 |
| Testes | 65 | 65 | [nao verificado]
| Maior linha acrescentada | 178 | 200 |

Nenhum caso solicitado ficou fora do diff. A execução dos testes, dos mutantes e a conferência visual ficam pendentes de certificação [nao verificado]. [nao verificado]

LEI-AKITA: origem=app/colaboradores/views_uniformes.py:47, testemunha=colaboradores.services.estrutura.donos_dos_postos, RED=app/colaboradores/tests/test_uniformes.py:56, quem-mais-le=pílula Uniformes do Painel, juizes novos=0, padrao=Single Source of Truth.

PERGUNTAS DE LEI: 0

## 01/01 22:56 · sessao 950ecb741f33 · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

TRIAGEM: bloqueia 5 | onde: app/chamados/views_cobrar.py:467

| Ponto | Fato, origem e aval | Dano | Veredito |
|---|---|---|---|
| 1. Validar em lote | Confirmado. Já era global ontem. A escolha guardada agrava o desencontro. O aval exige «cada uma [...] gravando e cobrando no seu» (x_2_aval.txt:23). | A prévia mostra pessoas de B e permite validá-las com A escolhido. app/chamados/views_cobrar.py:467-501. | **SEGURA** |
| 2. Validar várias | Confirmado. O envelope protege referências e identidade da resposta, mas não o dono atual. Defeito desta peça. «Validar varias [...] na previa e no envio» (x_2_aval.txt:10). | Validação fora do recorte após transferência. app/chamados/views_resolver.py:402-408; app/chamados/services/disputa_vista.py:120. | **SEGURA** |
| 3. Fio aberto | Confirmado. Já ocorria ontem. O nome da pessoa continua visível. O aval anterior retirou expressamente a referência ao botão de cobrança individual (x_3_aval_do_filtro_de_ontem.txt:22). | Cobra a pessoa cujo fio o operador abriu deliberadamente. app/templates/chamados/painel_gestao.html:490; app/chamados/views_cobrar.py:145. | **FILA** |
| 4. Lista pronta | Confirmado se a transferência não gerar aviso de reconstrução. O posto antigo já existia na fotografia, mas agora determina o recorte. «Vale igual quando a tela le a tabela pronta [...] e quando consulta ao vivo» (x_2_aval.txt:10). | Lista, contagem e gaveta divergem. app/chamados/services/resolver_lavrado.py:79,142-146; app/chamados/views_resolver.py:564. | **SEGURA** |
| 5. Link externo | Confirmado. Ontem `colab` já era ignorado como filtro. Agora a escolha guardada pode esconder a pessoa. «Link vindo de fora que aponta uma pessoa [...] abre como hoje, sem o supervisor» (x_2_aval.txt:8). | Caso apontado pode desaparecer. app/templates/ponto/partials/painel_justificativa.html:86; app/chamados/views.py:859,866. | **SEGURA** |
| 6. Arquivados | Confirmado. Ontem a consulta já era global. A peça passa o supervisor, mas a consulta não o aplica. «A tela leva o dela em tudo o que pede» (x_2_aval.txt:8). | Gaveta mostra arquivados de B com A escolhido. app/templates/chamados/painel_gestao.html:372; app/chamados/views_arquivar.py:184-200. | **SEGURA** |

**Trocas propostas**

**1. Validar em lote — 10 linhas de produto, mais 5 compartilhadas com o ponto 2.**

- app/templates/chamados/painel_gestao.html:16 — trocar a URL fixa da prévia por `'{% url "chamados:lote_preview" %}?' + supervisorDaCentral()`.
- app/chamados/views_cobrar.py:467 — trocar `f = fila_validar_classificada()` por estas cinco linhas.
  ```python
  from chamados.models import perguntas_respondidas_a_validar
  supervisor = request.GET.get('supervisor_id', '')
  corte = estrutura.recorte_supervisor(supervisor)
  pessoas = set(corte[1].values_list('pk', flat=True)) if corte else None
  f = fila_validar_classificada(None if pessoas is None else [p for p in perguntas_respondidas_a_validar() if p.disputa.colaborador_id in pessoas])
  ```
- Acrescentar `'supervisor_id': supervisor` ao contexto em app/chamados/views_cobrar.py:469 e o campo oculto correspondente em app/templates/chamados/partials/_lote_preview.html:21.
- app/templates/chamados/painel_gestao.html:306 — acrescentar `&& !e.detail.elt.closest('[data-lote-previa]')` à condição que sobrescreve o supervisor. Linha da peça, custo zero.
- app/chamados/views_cobrar.py:501 — trocar a chamada por `corte = estrutura.recorte_supervisor(request.POST.get('supervisor_id', ''))` e `r = validar_lote_tela_com_trilha(request, refs, pessoas=corte[1] if corte else None)`.
- Teste previsto, +15 linhas. Prévia de A com sessão em B, envio incluindo referência de B e conferência dos carimbos. Deve pegar tanto a prévia global quanto o envio sem recorte. app/chamados/tests/test_fila_validar_lote.py:391-432.

**2. Validar várias — 13 linhas de produto, mais a troca compartilhada.**

- app/chamados/views_resolver.py:8 — acrescentar `parse_qs` e `urlsplit` ao import.
- Antes de `escolhidas`, em app/chamados/views_resolver.py:402, inserir:
  ```python
  pessoas = None
  if chamado is None:
      consulta = parse_qs(urlsplit(recorte).query, keep_blank_values=True)
      if 'supervisor_id' not in consulta:
          return JsonResponse({'ok': False, 'erros': ['Abra a prévia novamente.']}, status=403)
      corte = estrutura.recorte_supervisor(consulta['supervisor_id'][0])
      pessoas = corte[1] if corte else None
  ```
- app/chamados/views_resolver.py:404 — após selecionar os itens, restringi-los às referências de `PerguntaDisputa.objects.filter(pk__in=[i[0] for i in selecionados], disputa__colaborador_id__in=pessoas)` quando `pessoas is not None` (4 linhas). Na chamada da linha 408, acrescentar `pessoas=pessoas`.
- **Troca compartilhada** em app/chamados/services/validacao.py:1269,1351 — acrescentar `pessoas=None` à assinatura e substituir as duas linhas da releitura sob trava por `qs = PerguntaDisputa.objects.filter(pk=perg.pk)`, `if pessoas is not None:`, `    qs = qs.filter(disputa__colaborador_id__in=pessoas)` e `perg = qs.select_related('disputa').prefetch_related('decisoes').first()`. São 5 linhas. Reutiliza o juiz existente e a consulta sob trava.
- Teste previsto, +18 linhas. Transferência entre oferta e prévia, transferência antes da confirmação e envelope antigo sem supervisor. Verificar ausência de carimbos indevidos. app/chamados/tests/test_resolver_validacao_lote.py:193-207.

**4. Lista pronta — 4 linhas de produto.** Antes de `_adaptar`, em app/chamados/services/resolver_lavrado.py:142, inserir:
```python
if entradas.get('supervisor_id') and universo is None:
    postos_atuais = dict(Colaborador.objects.filter(pk__in={l.colaborador_id for l in linhas}).values_list('pk', 'posto_id'))
    if any(postos_atuais.get(l.colaborador_id) != l.posto_id for l in linhas):
        return None, None
```
O retorno já aciona a leitura viva. Teste previsto, +10 linhas. Lavrar, transferir sem nova lavra e conferir lista, contagens e gaveta de A e B. app/chamados/views_resolver.py:449-451; app/chamados/tests/test_supervisor_grudado.py:153.

**5. Link externo — 1 linha de produto.** Acrescentar `'colab'` à tupla da linha 859, já introduzida pela peça. Na linha 866, trocar `request.GET.get('colab_id', '')` por `request.GET.get('colab_id', request.GET.get('colab', ''))`. Teste previsto, +1 linha, ampliando o teste existente para conferir também `f_colab` e preservar a sessão em B. app/chamados/tests/test_supervisor_grudado.py:43.

**6. Arquivados — 2 linhas de produto.** Em app/chamados/views_arquivar.py:184, acrescentar `from chamados.services.painel import montar_qs_filtrado` e trocar `ChamadoColaborador.objects.filter(` por `montar_qs_filtrado(f_supervisor=request.GET.get('supervisor_id', ''), leve=True).filter(`. Teste previsto, +8 linhas. Conferir A, B, Todos e valor torto, preservando arquivados antigos no recorte correspondente. app/chamados/tests/test_f9_busca_historico.py:51.

**Teto:** +35 de produto e estimativa de +52 de teste. Total conjunto previsto de **184/150 e 312/260**. Sobram apenas 1 linha de produto e zero de teste antes das trocas. **Não cabe. Volta ao Ronald.** x_2_aval.txt:21. Contagem definitiva dos testes e execução das curas [nao verificado]. [nao verificado]

Ocorrências e impacto em produção [nao verificado]. Os três anexos de leitura e aval estavam disponíveis no texto fornecido, mas ausentes como arquivos locais.

## 01/01 22:56 · sessao 5bb9188d287b · PILULA-UMA-MEDIDA · verificador · origem=Code

TRIAGEM: bloqueia 1 | onde: app/colaboradores/views.py:3340

**1. Quem pode regularizar quem**

- A porta antiga já aceitava qualquer ficha, mediante a permissão `regularizar_batida` e as guardas do escritor. `app/colaboradores/views.py:3316-3318`, `app/chamados/services/regularizacao_ext.py:240-255`.
- O formulário antigo avulso não mostrava o nome. A gaveta já mostrava. A peça acrescenta nome no título visível e mensagem de sucesso com nome, datas e estado da confirmação. `app/templates/colaboradores/partials/_form_regularizar.html:1-25` (lado antigo do patch), `app/templates/colaboradores/partials/_drawer_diagnostico.html:5`, `app/templates/colaboradores/regularizar.html:5`, `app/colaboradores/views.py:3344`.
- Sonda fornecida: 21 contas enxergam as 1.030 fichas. Cinco da supervisão enxergam 1.028 cada. Das 53 regularizações, uma está fora da visibilidade atual do autor. Visibilidade na data da gravação [nao verificado].

**2. As três entradas**

- Gaveta: respeita o recorte individual. `app/colaboradores/views.py:3300`.
- Cadastro x realidade: usa empresas ativas, sem recorte por conta, e publica o link de regularização. `app/escala/views.py:949`, `app/colaboradores/queries.py:83-92`, `app/escala/services/cadastro_realidade.py:905-906`.
- Diagnóstico: busca por token, sem recorte individual, devolvendo nome e link. `app/api/views_mensageria.py:2003-2027`, `app/core/busca.py:116-151`, `app/ponto/services/diagnostico_escala.py:221-228`.
- Estreitar a porta retiraria de cada uma das cinco contas o acesso a duas fichas. Qual entrada originou a regularização encontrada pela sonda [nao verificado].

**3. Permissão — FILA**

A porta é o lugar correto para eventual restrição. Porém, mudar quem pode regularizar exige decisão de Ronald. O aval proíbe expressamente mudar permissão. `CLAUDE.md:193-196`, `x_2_aval.txt:13,22` (anexo).

**4. Observação — SEGURA**

O aval exige conservar o digitado na recusa. O `.strip()` elimina os espaços antes de devolver o formulário. `x_2_aval.txt:13`, `app/colaboradores/views.py:3323,3340`.

**5. Troca exata**

`app/colaboradores/views.py:3340`, na linha já acrescentada pela peça:

- Antes: `motivo=motivo`
- Depois: `motivo=request.POST.get('motivo') or ''`

Teste em `app/chamados/tests/test_regularizacao_criar_view.py`:

- L32: `'motivo': 'selfie travou no posto',` → `'motivo': '  selfie travou no posto  ',`
- L101: `'selfie travou no posto</textarea>'` → `'  selfie travou no posto  </textarea>'`
- Após L45, acrescentar `self.assertEqual(reg.motivo, 'selfie travou no posto')`.

Pega dois defeitos: aparar a observação na recusa e gravar os espaços que antes eram aparados. Teste proposto, execução [nao verificado]. [nao verificado]

**Teto após a troca:** produto 39/40, testes 61/70, uma volta. `x_3_peca.patch` (anexo), `x_2_aval.txt:21`. [nao verificado]

## 01/01 22:55 · sessao cd266277daa1 · O280 · leitura · origem=Code

RESUMO: achado | proximo: A — reduzir, escrever o caso e curar na 11a antes da 13 | onde: app/ponto/calculador/ajustes_semanais.py:158

**1. O fato existe? Sim, pela leitura do código.**

- Segunda: 540 minutos de relógio, dos quais 60 noturnos. Extra diária autorizada de 60 minutos, com unidade `relogio`. `he_diaria.py:120-152`.
- Trabalho semanal legal = 4 × 480 + 540 + 60 × 8/7 − 60 = 2.468,571429. `noturno.py:76-77`, `ajustes_semanais.py:86`.
- Limite = 2.520. Já pago em minutos legais = 68,571429. Excedente semanal = zero. `ajustes_semanais.py:27-40,94-105`.
- Base = 60, espera = zero. Descanso publicado = (2.468,571429 − 60)/6 = **401,428571**. `ajustes_semanais.py:118,141-158`. [nao verificado]
- A regra exige minutos legais também na subtração: (2.468,571429 − 68,571429)/6 = **400**. D-9, Portaria art. 11 §4 e CLT art. 73 §1, conforme `app/docs/CORTES.md:4989,4997-4999`. Execução independente [nao verificado].

**2. Mesma classe? Não.** x_2: “publicar dúvida onde a perda já determina zero”. x_1: “mistura minutos legais [...] com minutos de relógio”. São erros de publicação e de unidade, respectivamente. `ajustes_semanais.py:148,158`.

**3. Sonda fornecida:** 11 pessoas horistas, 13 vínculos de 1.695, 11 tipos de 426. Todos intermitentes nos dois atributos. Horistas com ciclo semanal: **zero pessoas, zero vínculos**. Conferência independente da sonda e incidência histórica por competência [nao verificado].

**4. DECIDIDO PELA LEI 7b: A, reduzir | contestável.**

- A classe cadastral medida está abaixo de dez pessoas. Cabe caso escrito e aviso, com cura antes da troca de pagamento. `CLAUDE.md:166-183,250-272,277-281`; `app/docs/CORTES.md:4985-4987`.
- D-9 conserva os gabaritos diurnos de 400 e 420, perda zero, dúvida no vínculo misto e na regra antiga, além do zero sem horas normais. `test_v3_ajustes_semanais.py:228-232`. A exceção fecha o escopo reduzido, mas sua prova numérica fica pendente até a cura.
- Troca proposta sobre x_6: preservar separadamente os trechos pendentes, pois `tolerados` reúne também recusados. Em `noturno.py:12-13`, acrescentar o campo `pendentes` com default `()`. Em `noturno.py:116`, acrescentar ao construtor `_unir(t for h in hes if h.pendente_min for t in h.retidos)`.
- Em `ajustes_semanais.py:123`, acrescentar a função abaixo e, na linha 158, substituir `base+espera` por `sum(_extras_legais(diarios[d]) for d in dias if d in diarios)+(s.autorizada or 0)+(s.pendente or 0)`.
```python
def _extras_legais(n):
    fator = n.noturno_legais_min/n.noturno_relogio_min if n.noturno_relogio_min else 1
    ts = [t for q in n.cotas if q.origem not in ('folga','feriado') for t in q.trechos]
    if not n.nao_decide.keys() & set(RUBRICAS[4:]):
        ts.extend(n.pendentes)
    return _minutos(_unir(ts),n.semana.janela,fator)
```
- Estimativa de 13 linhas de produto adicionais, reutilizando a conversão de `ajustes_semanais.py:27-28`. Cabe isoladamente junto de x_6 no teto 205/200 informado em x_7. Contagem completa da 11a e testes da cura [nao verificado]. [nao verificado]

**5. Caso para x_8**

- **HORISTA-EXTRA-NOTURNA-5X2:** semana de 04–10/01/2027, CLT, base intermitente, ciclo 5x2, carga 42h, dois repousos. Batidas de segunda a sexta: 13h, 17h, 18h, 22h. Segunda sai às 23h, autorizada. Sem falta. Resposta da regra: descanso de 400 minutos. Motor novo: 401,428571 minutos. `regras.py:386-387`, `ajustes_semanais.py:86,158`.

**6. Censo aritmético de `ajustes_semanais.py`** (R = relógio, L = legal):

| Linha | Operação e unidades |
|---|---|
| 28, 86 | R + acréscimo legal noturno = L. Conversão correta. |
| 57, 67 | Soma das cargas legais e soma do noturno R, respectivamente. |
| 88–89, 94–95, 103–105 | Acumulações e diferenças L com L. |
| 102 | Data/hora menos duração R, obtida dividindo L pelo fator. |
| 118, 139 | Cotas diárias R ou L somadas diretamente. Mistura possível. |
| 120 | Espera R ou L + noturno L − noturno R. Pode converter duas vezes ou acrescentar noite alheia à extra. |
| 141–144 | Semanal L, diária e espera R ou L. Mistura possível. x_6 elimina parte dela, mas a base ainda agrega unidades diferentes. |
| 156, 158 | Soma de repousos é contagem. Na 158, base + espera mistura R/L e é subtraída do trabalho L. |
| 54, 130, 136 | Soma de data com duração e concatenação textual. |

A unidade da base do reflexo também precisa de prova, especialmente com cotas de unidades diferentes, combinação já representada em `test_v3_ajustes_semanais.py:145-151`. Incidência desse segundo problema em produção [nao verificado].

_3237 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
