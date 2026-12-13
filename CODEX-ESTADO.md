# CODEX-ESTADO

> Ultima resposta processada: **13/12/2026 17:02** · publicado em **13/12/2026 17:02** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 13/12 17:02 · sessao 1861542efefb · LOST-UPDATE-AUSENCIA · verificador · origem=Code

RESUMO: verde | proximo: construir c9 e refazer o recorte_c8 | onde: x_brief_c9.md:21 [nao verificado]

1. **Aval.** A PARADA 6(a) só preaprova cancelar job de volta superada. Este job exigia a ordem específica de `x_aval.txt:2`. Nos trechos lidos, não encontrei conflito com lei ou outro aval. Há precedente de ordem específica para cancelar job pendurado e refazer o teste com limite. `.claude/skills/paradas-e-avais/SKILL.md:52`, `app/docs/PROMPTS.md:3481`, `CLAUDE.md:24`.

2. **Teste.** A leitura aponta `test_cron_escalona_duas_vencidas_quando_a_primeira_muda_de_empresa` pela causa do brief. O mutante trava o Colaborador antes de chegar ao gancho da Empresa. O `UPDATE` da outra conexão espera essa linha, e `result(timeout=12)` expira sem encerrar a thread que o executor aguarda. A identidade do teste na execução cancelada fica [nao verificado]. `x_brief_c9.md:8`, `x_c7.py.txt:51`, `x_c7.py.txt:195`, `app/chamados/models.py:3202`, `x_fatos.txt:61`.

   Nos outros casos dos quatro anexos, não encontrei espera de trava sem limite com o mutante 07. C4 já tem limites de 1 s para trava e 6 s por comando. C5 tem 8 s por comando e esperas de `Event` de até 12 s. `trava` tem 6 s por comando e esperas de `Event` de até 8 s. Os outros usos do auxiliar em C7 chamam `pg_terminate_backend` com 5 s de espera. `x_c4.py.txt:24`, `x_c5.py.txt:60`, `x_c5.py.txt:79`, `x_c5.py.txt:159`, `x_trava.py.txt:47`, `x_trava.py.txt:62`, `x_c7.py.txt:67`.

3. **Brief.** A cura fica nos testes da própria obra. O auxiliar leva o limite à conexão que disputa a trava e reaproveita os prazos já usados em C4. O recorte continua sendo a etapa seguinte exigida pelo aval. `x_brief_c9.md:6`, `x_brief_c9.md:21`, `x_c4.py.txt:28`, `x_aval.txt:3`. [nao verificado]

**À parte**

- Dono e contagem de jobs acima de 1 h nos últimos sete dias [nao verificado]. `x_aval.txt:4`.

## 13/12 17:01 · sessao 2aac61c27179 · PAR-PELO-TURNO · leitura · origem=Code

RESUMO: vermelho | bloqueia 11 | proximo: curar a seleção do envelope e fechar os selos, depois medir a suíte integral | onde: app/ponto/adaptador_motor.py:127

O recorte registrou **36 vermelhos em 981 testes**, com 27 falhas e 9 erros. Os 11 bloqueios contam causas agrupadas, conforme a coluna **Bloqueia**. A suíte integral verde segue exigida para o pouso. Efeito em produção, dinheiro gravado e alteração de competência exportada ficam [nao verificado]. O filtro de avisos sem data está fora desta triagem. [x_vermelhos_c35.txt:1–2, x_emenda_v3.txt:1, CLAUDE.md:164, app/relatorios/pdf_espelho.py:300]

`p/` abrevia `app/ponto/` e `f/` abrevia `app/folha/`. A origem temporal compara os blocos com a triagem da he_c32. [x_triagem_he_c32.md:1, x_vermelhos_c35.txt:2]

| Blocos | Causa e classe | O que a regra manda esperar → menor cura | Origem / bloqueia |
|---|---|---|---|
| **2 · C30 envelope, E2** | **REGRESSÃO de produção.** O adaptador vincula ao envelope só os blocos exatos derivados da pausa. O fragmento 08–10 de C30 e o 07–09 de E2 escapam do veto mensal. Produtor real da sobreposição [nao verificado]. [p/adaptador_motor.py:59,127,169, p/motor_calculo_v2.py:2708] | D4, C06b/C07 e P7 exigem um envelope de **480 min**, pausa julgada de **60** e crédito único, preservando pares distintos no dia. Corrigir o vínculo na seleção do adaptador e conferir o veto mensal. [p/tests/test_par_pelo_turno_he_c30.py:247–267, p/tests/test_par_pelo_turno_he_c28.py:38–52, app/docs/LEIS.md:159] | Dois blocos novos da causa C06b/C07 da c32. **Sim, PRONTO.** [x_triagem_he_c32.md:1, x_emenda_v3.txt:1] |
| **2 · ata B1, singular e por turno** | **REGRESSÃO de produção.** Os dois montadores passam pelo alinhador que deixa a identidade fora da coluna. O cartório já copia a identidade quando ela chega. [app/escala/utils.py:315,658,705,826,1857, p/services/cartorio.py:751,764] | LEI-AKITA 2 manda transportar `['pk', 4]` na ocorrência acesa de 07:14. Levar a identidade da batida já casada ao construtor da coluna em `app/escala/utils.py`. Gravação da fixture [nao verificado]. [CLAUDE.md:14, p/tests/test_atela_pergunta_sem_par.py:269–286, p/services/cartorio.py:1378,1615,2191] | **c32**, com a perda remanescente na grade após a cura do serializador. **Sim, dúvida na ata.** [x_triagem_he_c32.md:1, x_relatorio_he_c34.md:12, x_emenda_v3.txt:1] |
| **7 · seis C5/C6 do retrato e P5** | **TESTE com formato antigo.** A igualdade integral acusa a chave adicional `avisos_he_do_par`. A Gestão lê `pontas`, e o único leitor literal encontrado da chave nova do retrato é o RED c34. Leitor dinâmico [nao verificado]. [p/services/he_pendente_lavrado.py:94–106, p/services/gestao_he.py:147,223, p/tests/test_par_pelo_turno_he_c34.py:29–34] | L-097 e os cortes da recusa exigem **240 pendentes sem pagar** nos C5/C6 e **43 pendentes** no P5. Retirar a projeção órfã em `he_pendente_lavrado.py:106` e cobrar identidade e instante no motor e no espelho no RED c34. [app/docs/LEIS.md:117,139, app/docs/PROMPTS.md:3302–3303, x_contrato_v5_2.md:33, p/tests/test_feriado_um_juiz_porta.py:1517, p/tests/test_par_pelo_turno_p5.py:40] | A chave nasceu na **c34**. Os seis já falhavam por zero dias na c32. P5 entrou agora. **Sim, órfão da volta sai no mesmo commit.** [x_triagem_he_c32.md:1, x_emenda_v3.txt:1] |
| **3 · col476, folga 5a e 6/K6** | **TESTE com preparação antiga.** `registrar` é chamado sem conferência de hoje e recusa antes do `create`. [f/tests/test_raiz_disputa_col476.py:284, app/escala/tests/test_folga_alcanca_o_dia.py:158, f/models.py:179, f/porta_export.py:392–395] | Desde 11/2026, esperar recusa sem medição. Para preparar o TXT entregue, criar nas duas fixtures pedido concluído e carimbo da mesma tentativa, com versão reconhecida e `par_nao_medido=[]`. Preservar as provas de prévia e guarda da exportada. [f/porta_export.py:1493–1507, f/tests/test_porta_do_export.py:33–48, p/tests/test_par_pelo_turno_he_c30.py:70–80] | **c32. Sim, PRONTO das provas de emissão e guarda.** [x_triagem_he_c32.md:1, x_emenda_v3.txt:1] |
| **2 · ordem da view e carimbo em ambos os sentidos** | **TESTE com chamada antiga.** Um procura o `filter` no corpo antigo da view. O outro procura `with` no primeiro nível da AST. [f/tests/test_porta_do_export.py:610–617, p/tests/test_razao_sobra_c6_txt_sem_banco.py:45–62] | Cobrar a porta antes da montagem e o carimbo pelos abertos gravados nos dois sentidos. Corrigir as duas provas para seguir a delegação a `_gerar_txt_conferido` e o savepoint atual. [f/views.py:136–166,191–228, app/docs/LEIS.md:115] | **c32. Fila do instrumento.** [x_triagem_he_c32.md:1, x_emenda_v3.txt:1] |
| **2 · C13, alimentação e escrita da sombra** | **TESTE com expectativa antiga.** Ambos exigem exceção propagada da sombra após a mudança D4. [p/tests/test_feriado_um_juiz.py:152–158,247,630–635, p/services/fechamento.py:1530,1563–1585] | O aval manda registrar a falha e desfazer o savepoint da sombra, preservando mensal e lavra `motor`. Falha do motor ainda desfaz ambos. Corrigir os dois subcasos em `test_feriado_um_juiz.py`. O RED transacional de 240 min fica [nao verificado]. [x_aval.txt:1, p/services/fechamento.py:1520, p/tests/test_par_pelo_turno_he_c35.py:146] | Vermelhos **novos na c35**. **Fila do ajuste de teste.** [x_relatorio_he_c35.md:9, x_emenda_v3.txt:1] |
| **2 · C9 antecipação e pausa na cauda** | **FORA DO CONTRATO, sombra.** A alimentação usa o trabalhado ou corta na base, e a regra legada refaz a HE pelo previsto. A sombra retorna **3 h de HE100** e **0 h de HE50**, respectivamente. Insumos exatos da execução [nao verificado]. [p/calculador/alimentacao.py:165–171,612–613,641–650, p/calculador/regras.py:917–958, p/tests/test_feriado_um_juiz_porta.py:161] | L-095/L-097 e P3 cobram do motor **2 h HE50 e 2 h HE100** nos dois casos. Na raia da sombra, transportar as parcelas autorizadas em `alimentacao.py` e `regras.py`. O TXT prova transporte e bloqueio. [app/docs/LEIS.md:115,117, p/tests/test_feriado_um_juiz_porta.py:970–976,1026–1038, x_aval.txt:1] | Antecipação **c32**. Cauda já falhava na Gestão e agora chega à sombra. **Fila da sombra.** [x_triagem_he_c32.md:1, x_aval.txt:1] |
| **1 · F3b** | **FORA DO CONTRATO, releitura.** O dia só de FT pula a redistribuição e conserva `480/480/True` no período. As somas da rubrica já passaram com zero HE. [p/calculador/periodo.py:784–788,826–833, p/tests/test_o280_bateria_da_lei.py:4370–4376] | Corte de 19/09 e Súmula 146, conforme F3b, cobram **FT 480 e HE `0/0/False`** na releitura. Curar em `periodo.py`, distinguindo esse FT da dobra C9 autorizada de 540. [p/tests/test_o280_bateria_da_lei.py:4355–4365, p/tests/test_par_pelo_turno_he_c35.py:109–129] | Bloco **novo**. **Fila da releitura.** [x_triagem_he_c32.md:1, x_aval.txt:1] |
| **1 · B22** | **FORA DO CONTRATO na releitura. Causa desconhecida.** O contador só vê `periodos`. Se o aberto caiu em `periodos_ft` na rodada [nao verificado]. [p/tests/test_o280_bateria_da_lei.py:165–177, p/motor_calculo_v2.py:2913–2939] | L-088/L-115 cobram **um aberto, zero trabalhado e zero FT** no dia seguinte, com ID da marca. Rastrear juiz, resultado e releitura antes de definir o arquivo da cura. [p/tests/test_o287_leg2_absurdos_do_esmeril.py:209–214,251–257, app/docs/LEIS.md:122,158] | **c32. Fila da releitura.** [x_triagem_he_c32.md:1, x_aval.txt:1] |
| **1 · E9, cadastro zero** | **TESTE com expectativa antiga.** A foto devolve `dias=None` por falta de contagem e a montagem sequer publica a chave da asserção seguinte. [f/retrato_folha.py:1245–1275, p/tests/test_par_pelo_turno_he_c28.py:182–197] | L-003 exige **`None`** na foto. A fatia 1 cobra aviso sem data e **NÃO MEDIDO** na testemunha. Ajustar E9 em `test_par_pelo_turno_he_c28.py` e usar o RED c34 para o transporte. [app/docs/LEIS.md:61, x_contrato_v5_2.md:33, p/tests/test_par_pelo_turno_he_c34.py:57–81] | **c32. Fila da foto.** [x_triagem_he_c32.md:1, x_emenda_v3.txt:1] |
| **1 · calendário riscado** | **TESTE com fixture incompleta.** O mock de `marcar_pontas_fora` devolve `[]`, então o calendário fica sem candidata para consultar o recorte publicado. [app/chamados/tests/e3_lu3_apoio.py:116,133, app/colaboradores/services/calendario.py:518–527] | L-097 cobra **15 min riscados**, zero sem risco e uma só apuração. Ligar a produtora real ou fornecer sua candidata na fixture de `test_razao_sobra_c11_sem_banco.py`. Projeção de produção [nao verificado]. [app/docs/LEIS.md:117, p/tests/test_razao_sobra_c11_sem_banco.py:74–99, x_contrato_v5_2.md:32] | **c32. Fila da fatia 3.** [x_triagem_he_c32.md:1, x_emenda_v3.txt:1] |
| **2 · col129, dono BATIDA** | **TESTE com premissa antiga.** A fixture tem E07/S17. PAR-V6 fecha os 600 min abaixo de 26 h, sinaliza C9 acima de 480 e deixa a prova sem a órfã que sustentaria `BATIDA`. [p/tests/test_col129_teto_vira_lista.py:174,197–220, p/turnos.py:1613–1620, p/management/commands/e6_oraculo.py:98–110,198–212] | Cobrar o par fechado nessa fixture. Para provar a porta `BATIDA`, montar órfã real em `test_col129_teto_vira_lista.py` e cobrar apenas regularização. [app/docs/PROMPTS.md:1480,2852, app/docs/LEIS.md:124, app/escala/services/cadastro_realidade.py:813–825] | **c32**, causa localizada nesta leitura. **Fila do teste.** [x_triagem_he_c32.md:1, x_emenda_v3.txt:1] |
| **1 · B27c, permutações** | **TESTE com fixture incompatível.** `_B` fornece `id` e o rótulo do subteste acessa `pk` antes da conta. [p/tests/test_o280_bateria_da_lei.py:105, p/tests/test_o287_leg2_absurdos_do_esmeril.py:378–387] | P10 cobra **24 ordens, 540 trabalhados e pausa 60**. Usar `b.id` para rotular no teste. [p/tests/test_o287_leg2_absurdos_do_esmeril.py:378–387] | **c32. Fila da fixture.** [x_triagem_he_c32.md:1, x_emenda_v3.txt:1] |
| **1 · matriz B-B27** | **GERADO, catraca de cobertura.** As 24 permutações existem, mas os testes deixaram de registrar o caso declarado `B-B27` no corpo que a matriz inspeciona. [p/tests/test_o280_bateria_da_lei.py:868,1073–1085,4957–4972] | L-114 exige exercício reconhecido. Usar `self.confere('B-B27', …)` na prova existente em `test_o280_bateria_da_lei.py`, preservando as asserções de geometria e perguntas. [app/docs/LEIS.md:159, p/tests/test_o280_bateria_da_lei.py:4957–4972] | **c32. Sim, PRONTO.** [x_triagem_he_c32.md:1, x_emenda_v3.txt:1] |
| **1 · desempenho do calendário** | **REGRESSÃO de desempenho. Causa desconhecida.** A rota fez **56 consultas**, teto **55**. A consulta excedente [nao verificado]. [app/core/tests/test_selo_performance.py:349–355,409–413] | C8 manda conservar o teto sem justificativa escrita. Capturar a consulta excedente na rota e corrigir sua origem, ainda [nao verificado]. [PLANO_PISCADA.md:10–14, app/colaboradores/views.py:2045] | **c32. Sim, dúvida e selo.** [x_triagem_he_c32.md:1, x_emenda_v3.txt:1] |
| **1 · Ruff** | **GERADO, estilo.** Oito `B023` herdados e um `F401` novo, `SEGUINTE`. [x_vermelhos_c35.txt:2, p/tests/test_par_pelo_turno_he_c35.py:15] | Esperar `rc=0`. Vincular variáveis em `test_par_pelo_turno_he_c28.py:115`, `test_par_pelo_turno_he_c29.py:84–88` e `test_par_pelo_turno_p17.py:66`. Remover o import em `test_par_pelo_turno_he_c35.py:15`. [app/core/tests/test_contract_esmeril.py:22–24] | **c32 + c35. Sim, selo.** [x_triagem_he_c32.md:1, x_emenda_v3.txt:1] |
| **1 · mypy** | **GERADO, tipo. Causa desconhecida.** O recorte traz `rc=1` e notas, com diagnóstico cortado pelo selo. [app/core/tests/test_contract_mypy.py:19–26] | Esperar `rc=0` com a configuração vigente. Colher o erro integral e corrigir no arquivo de origem [nao verificado]. [app/core/tests/test_contract_mypy.py:19–26] | **c32. Sim, selo e dúvida.** [x_triagem_he_c32.md:1, x_emenda_v3.txt:1] |
| **1 · hash do Partido** | **GERADO, corpo congelado.** O hash de `MotorTurnoPartido` diverge do corpo registrado. [p/tests/test_ramo2b_c2u_escopo.py:76–85, p/motor_calculo_v2.py:3349] | O controle exige hash do corpo revisado, com dia julgado, pausa, vão e cauda conforme C17/L-097. Registrar o hash em `test_ramo2b_c2u_escopo.py` depois de revisar a seleção. [p/tests/test_ramo2b_c2u_escopo.py:76–85, app/docs/LEIS.md:117] | **Novo. Sim, selo.** [x_triagem_he_c32.md:1, x_emenda_v3.txt:1] |
| **2 · composição e CLASSIFICAR** | **GERADO, catracas.** A composição medida mudou com as funções de identidade. `CLASSIFICAR` acrescenta `segmentos_do_motor` e `reler` a A2−A1. [app/core/medida_turno_do_par.py:391–400,442–453, app/core/tests/test_medida_turno_do_par.py:140,330] | Conferir o censo e registrar ambos no mesmo commit em `test_medida_turno_do_par.py`, preservando os limites oficiais. [app/core/tests/test_medida_turno_do_par.py:510–514,638–644] | **c32. Sim, PRONTO.** [x_triagem_he_c32.md:1, x_emenda_v3.txt:1] |
| **2 · diagrama e mutante** | **GERADO, mapa.** As duas checagens acusam `MAPA.md`, inclusive após restaurar o mutante. Mudança exata que alterou o mapa [nao verificado]. [app/core/tests/test_selo_diagrama_do_codigo.py:44–47,85–98] | Esperar igualdade com a árvore final. Regenerar `app/docs/MAPA.md` pelo gerador oficial e conferir o selo. [app/core/management/commands/gerar_diagrama.py:858–865,920–934] | **c32. Sim, selo.** [x_triagem_he_c32.md:1, x_emenda_v3.txt:1] |

**Paralelo.** Seleção, identidade da ata, retirada da chave do retrato, fixtures de emissão, provas estruturais do TXT, C13, col129, calendário riscado e matriz têm arquivos de cura distintos. Dividem arquivo os dois registros da catraca, E9 e Ruff em `test_par_pelo_turno_he_c28.py`, e B27c e a eventual adequação da fixture de B22 em `test_o287_leg2_absurdos_do_esmeril.py`. Hash, censo e mapa devem ser conferidos sobre a árvore curada. Sobreposição com mypy, a consulta extra e a origem de B22 [nao verificado]. [p/adaptador_motor.py:127, app/escala/utils.py:315, p/services/he_pendente_lavrado.py:106, f/tests/test_raiz_disputa_col476.py:284, app/escala/tests/test_folga_alcanca_o_dia.py:158, f/tests/test_porta_do_export.py:616, p/tests/test_razao_sobra_c6_txt_sem_banco.py:48, p/tests/test_feriado_um_juiz.py:633, p/tests/test_col129_teto_vira_lista.py:213, p/tests/test_razao_sobra_c11_sem_banco.py:74, p/tests/test_o280_bateria_da_lei.py:4957, app/core/tests/test_medida_turno_do_par.py:510,638, p/tests/test_par_pelo_turno_he_c28.py:115,196, p/tests/test_o287_leg2_absurdos_do_esmeril.py:256,383, p/tests/test_ramo2b_c2u_escopo.py:85, app/core/management/commands/gerar_diagrama.py:861]

## 13/12 16:59 · sessao 709ee6c264c8 · - · - · origem=Ronald (tmux)

- **2 Col129 — TESTE, herdado.** A fixture tem E07/S17, 600 min diante do teto de 480. O PAR-V6 fecha o par dentro de 26 h e carimba C9. O teste pressupõe que o teto separou a saída. `ESTRUTURA` é o resultado observado para o par fechado com duas marcas. A prova da porta `BATIDA` precisa de uma fixture com órfã real. A cura fica no teste. Fila pelo achado. [app/ponto/tests/test_col129_teto_vira_lista.py:174] [app/ponto/tests/test_col129_teto_vira_lista.py:197] [app/docs/PROMPTS.md:1480] [app/docs/PROMPTS.md:2852] [app/ponto/turnos.py:1462] [app/ponto/turnos.py:1617] [app/ponto/management/commands/e6_oraculo.py:104] [app/escala/services/cadastro_realidade.py:821] [nao verificado]
- **1 desempenho — selo, herdado, bloqueia.** Calendário fez 56 consultas e o teto é 55. Causa da consulta extra [nao verificado]. Capturar SQL no segundo acesso e curar na origem. [app/core/tests/test_selo_performance.py:257] [app/core/tests/test_selo_performance.py:340] [app/core/tests/test_selo_performance.py:413] [PLANO_PISCADA.md:10] [x_emenda_v3.txt:1]
- **1 Ruff — GERADO, bloqueia.** Vincular as variáveis dos oito `B023` herdados e remover o import `SEGUINTE` novo. O selo exige retorno zero. [app/ponto/tests/test_par_pelo_turno_he_c28.py:115] [app/ponto/tests/test_par_pelo_turno_he_c29.py:84] [app/ponto/tests/test_par_pelo_turno_p17.py:66] [app/ponto/tests/test_par_pelo_turno_he_c35.py:15] [app/core/tests/test_contract_esmeril.py:24]
- **1 mypy — GERADO, herdado, bloqueia.** Retorno 1, causa [nao verificado]. Obter diagnóstico completo e curar na origem, preservando o contrato de retorno zero. [app/core/tests/test_contract_mypy.py:19] [x_emenda_v3.txt:1]
- **2 composição e CLASSIFICAR — GERADO, herdado, bloqueia.** O censo lido em memória confirma que a composição perde `folgas_do_periodo` e `_geometria_do_plantao`, ganha `copiar_batida_para_parear` e `identidade_da_batida`. A2−A1 ganha `segmentos_do_motor` e `reler`. Os totais 8/52 e A1/B1 5/49 conferem. Revisar e registrar ambos no mesmo arquivo e commit. [app/core/medida_turno_do_par.py:391] [app/core/medida_turno_do_par.py:442] [app/core/tests/test_medida_turno_do_par.py:39] [app/core/tests/test_medida_turno_do_par.py:138] [app/core/tests/test_medida_turno_do_par.py:330] [app/core/tests/test_medida_turno_do_par.py:638] [nao verificado]
- **2 diagrama — GERADO, herdado, bloqueia.** Um `MAPA.md` desatualizado derruba a comparação normal e a checagem após restaurar o mutante. Regenerar pelo gerador oficial. A diferença exata [nao verificado]. [app/core/tests/test_selo_diagrama_do_codigo.py:44] [app/core/tests/test_selo_diagrama_do_codigo.py:85] [app/core/management/commands/gerar_diagrama.py:920] [bin/gerar_diagrama.py:15]

Ruff divide `test_par_pelo_turno_he_c28.py` com qualquer ajuste de prova de E2 ou E9. Composição e CLASSIFICAR dividem `test_medida_turno_do_par.py`. Diagrama tem saída própria, mas sua conferência e a do censo dependem da árvore final. [app/ponto/tests/test_par_pelo_turno_he_c28.py:52] [app/ponto/tests/test_par_pelo_turno_he_c28.py:115] [app/ponto/tests/test_par_pelo_turno_he_c28.py:196] [app/core/tests/test_medida_turno_do_par.py:140] [app/core/tests/test_medida_turno_do_par.py:330] [app/core/management/commands/gerar_diagrama.py:861] [app/core/medida_turno_do_par.py:458]

## 13/12 16:59 · sessao 09528b00e462 · - · - · origem=Ronald (tmux)

| Blocos | Causa, regra e cura |
|---:|---|
| 7 | **TESTE com formato antigo.** C5/C6 param ao comparar o retrato inteiro, e P5 para na mesma comparação. `pontas` conserva 240 ou 43 minutos e aparece a chave aditiva `avisos_he_do_par`. C5/C6 já falhavam na c32 ao receber zero dias. A divergência de formato e o vermelho de P5 aparecem nesta volta. L-097 e os cortes da recusa mandam preservar a pendência e a decisão. P9 cobra IDs na publicação do par. A projeção extra no retrato só tem leitura literal no RED novo da c34. A menor cura conforme a lista fechada é retirar essa projeção e manter a prova dos IDs no motor e no espelho. [app/ponto/services/he_pendente_lavrado.py:94–106, app/ponto/tests/test_feriado_um_juiz_porta.py:1517, app/ponto/tests/test_par_pelo_turno_p5.py:33–41, app/ponto/tests/test_par_pelo_turno_he_c34.py:29–34, app/docs/LEIS.md:117, app/docs/PROMPTS.md:3302–3303, x_contrato_v5_2.md:1] |
| 2 | **TESTE com regra antiga, novo na c35.** C13 exige propagar duas falhas da sombra. O aval manda registrar a falha, desfazer só o savepoint da sombra e conservar mensal e lavra do motor, também com `propagar_falha=True`. Ajustar `test_feriado_um_juiz.py`, preservando a asserção de rollback integral quando é o motor que falha. A execução do RED transacional de 240 minutos segue [nao verificado]. [app/ponto/tests/test_feriado_um_juiz.py:152–158,247,630–635, app/ponto/services/fechamento.py:1520,1530,1563–1585, app/ponto/tests/test_par_pelo_turno_he_c35.py:146, x_aval.txt:1] |
| 2 | **FORA DO CONTRATO, fila da sombra.** A leitura usa o trabalhado integral na antecipação e recorta à base quando a cauda vem na saída. O cálculo legado aplica o previsto sobre esse insumo, enquanto os totais de HE publicados só alimentam o split noturno. Isso explica 3 h de HE100 em vez de 2 h na antecipação e 0 h de HE50 em vez de 2 h na cauda. Os insumos efetivos da rodada ficam [nao verificado]. A menor cura na sombra seria transportar as parcelas autorizadas e publicadas em `alimentacao.py` e `regras.py`. A bateria pela regra cobra 2 h de HE50 e 2 h de HE100 do motor nos dois casos. O primeiro é herdado. O segundo já era vermelho na Gestão e agora chega à divergência da sombra. [app/ponto/calculador/alimentacao.py:165–171,612–613,641–650, app/ponto/calculador/regras.py:721,884–886,917–958, app/ponto/tests/test_feriado_um_juiz_porta.py:161,970–976,1026–1038, app/docs/LEIS.md:115,117, x_aval.txt:1] |
| 1 | **TESTE com expectativa antiga, herdado.** E9 deve esperar `dias=None` no `cadastro_zero` pela L-003 e pela definição da fonte. A foto sequer publica a chave da asserção seguinte. Cobrar o aviso sem data e `NÃO MEDIDO` na testemunha da c34. Cura em `test_par_pelo_turno_he_c28.py`, também tocado pelo Ruff. [app/ponto/tests/test_par_pelo_turno_he_c28.py:182–197, app/folha/retrato_folha.py:1209–1211,1245–1275, app/ponto/tests/test_par_pelo_turno_he_c34.py:57–81, app/docs/LEIS.md:61] |
| 1 | **TESTE com fixture incompleta, herdado.** O calendário recebe o mapa de recortes só quando há candidata da grade. A fixture substitui `marcar_pontas_fora` por mock vazio e o teste só prepara a grade e o resultado do motor. Ajustar `test_razao_sobra_c11_sem_banco.py` para fornecer a candidata na forma real e cobrar riscado aos 15 minutos, zero sem riscado e uma apuração. A projeção real pertence à fatia 3 e ocorrência em produção fica [nao verificado]. [app/chamados/tests/e3_lu3_apoio.py:116,133, app/ponto/tests/test_razao_sobra_c11_sem_banco.py:74–99, app/colaboradores/services/calendario.py:518–527,693–704,759, app/ponto/janela_he.py:315–321, app/docs/LEIS.md:117] |

As curas no retrato, C13 e fixture do calendário podem correr em paralelo. Se a cura de C5/C6 for feita na asserção, ela divide `test_feriado_um_juiz_porta.py` com a adequação da prova das duas divergências da sombra. [app/ponto/services/he_pendente_lavrado.py:106, app/ponto/tests/test_feriado_um_juiz.py:633, app/ponto/tests/test_razao_sobra_c11_sem_banco.py:74, app/ponto/tests/test_feriado_um_juiz_porta.py:161,1517]

## 13/12 16:59 · sessao 26c9e6eabf88 · SELOS-DE-HOST-VERMELHOS-NO-MAIN · verificador · origem=Code

RESUMO: bloqueia 1 | fila 2 | proximo: corrigir os remetimentos do índice | onde: app/docs/LEIS.md:434

**BLOQUEIA**

1. **Remetimentos do índice.** `LU-15` decide a identidade do chamado pela chave do catálogo e pelo dia do fato, mas remete a um filtro de **perguntas** por motivo, data e marco. `LEI-RESOLVER-COM-PERGUNTA-ABERTA` remete só à execução do ato. A oferta do botão, que o corte também decide, está no calendário. As duas entradas podem remeter ao próprio corte. `app/docs/LEIS.md:434`, `app/docs/CORTES.json:1638`, `app/chamados/models.py:3283`, `app/docs/LEIS.md:492`, `app/docs/CORTES.json:2326`, `app/ponto/services/veredito_celula.py:349`, `app/colaboradores/services/calendario.py:96`

**FILA**

1. Uma entrada inteira dentro de comentário ainda satisfaz o selo. A limitação é herdada. A checagem do destino das setas saiu por decisão do laço. `bin/tests/test_leis_indice.sh:37`, `x_laco.md:12`
2. `nascente` rejeita duplicatas no formato usado pelas tabelas. Em memória, aceitou uma segunda declaração HTML sem aspas, forma sem produtor encontrado. O leitor herdado do campo `lei` também aceitou pergunta duplicada na FILA. `app/folha/tests/_inventario_bateria.py:41`, `app/folha/tests/_inventario_bateria.py:80`, `app/folha/tests/_inventario_bateria.py:131`, `app/docs/FILA.md:65`

**Conferido.** Os três bloqueios anteriores foram tratados. FOL‑07 confere a rubrica e a data de `montar_bloco_falta`, FOL‑14 confere a vigência por `competencia_entregue` e Dono do Dia remete ao próprio corte. Os patches ficam fora do commit por decisão da sessão. O diff acrescenta 138 entradas ao índice e preserva o texto e a numeração das leis. O filtro genérico saiu. Sobrou o `PYTHONDONTWRITEBYTECODE` no selo. `app/folha/tests/test_inventario_folha.py:231`, `app/folha/tests/test_inventario_folha.py:437`, `app/docs/LEIS.md:487`, `x_brief_m4.md:24`, `app/docs/LEIS.md:397`, `app/docs/LEIS.md:574`, `bin/tests/test_leis_indice.sh:16`

As 65 nascentes resolvem. As quatro baterias escrevem `nascente`, gerador e censo leem pelo resolvedor comum, e o `relato` publica a emissão e os docs. O selo lê os IDs do índice. O gerador do mapa lê o motivo de `SEM_JUIZ`, e os leitores de produção encontrados usam as chaves. O mapa regenerado bate byte a byte. `app/ponto/tests/test_inventario_escala.py:254`, `app/ponto/tests/test_inventario_ausencia.py:148`, `app/folha/tests/test_inventario_folha.py:221`, `app/folha/tests/test_inventario_competencia.py:430`, `bin/gerar_inventario.py:265`, `app/folha/tests/_inventario_c3_mutantes.py:132`, `bin/relato.sh:175`, `bin/relato.sh:232`, `bin/tests/test_leis_indice.sh:52`, `app/core/juizes.py:1239`, `app/core/management/commands/gerar_diagrama.py:753`, `bin/gerar_mapa_juizes.py:48`

Os três selos passaram na cópia. Em memória, o mutante 01 deu `OK` indevido, o 02 aceitou a duplicata, o 03 caiu por âncora ausente e os mutantes 04–06 acusaram os IDs retirados do índice. Main, banco, produção, logs dos patches e ato das 81 cópias [nao verificado]. `bin/tests/test_inventario_gerador.sh:6`, `bin/tests/test_mapa_juizes.sh:66`, `bin/tests/test_grade_fonte_em_dados.py:738`, `bin/tests/test_grade_fonte_em_dados.py:993`, `bin/gerar_inventario.py:265`, `bin/tests/test_leis_indice.sh:52`

## 13/12 16:58 · sessao e691076e7058 · ACORDA-NA-PORTA-USO · verificador · origem=Code

RESUMO: bloqueia 7 | fila 2 | proximo: corrigir a cadeia e repetir o aceite real | onde: bin/acorda.py:267

**BLOQUEIA**

1. **RED-CERTO.** RED e mutantes recebem o SHA limpo da cura e rodam recortes comuns da suite. A falha esperada sai `1` e interrompe a cadeia antes dos mutantes. O selo da fase A entrega `0` pelo dublê. `bin/acorda.py:67` · `bin/acorda.py:267` · `bin/acorda.py:472` · `bin/suite.sh:799` · `bin/tests/test_acorda.sh:864`
2. **Transição sem devolução.** Em memória, uma fase A ainda sem gatilho deixou publicar C com recibo de outra volta e outro SHA. O token confere o texto anterior, mas a guarda só barra `pendente` e `aguarda_recibo`. `bin/colher_rc.py:87` · `bin/colher_rc.py:121` · `bin/colher_rc.py:139`
3. **I1/I3, juiz aprova plano que a ACORDA recusa.** `--confere` aceita quebra de linha entre elos. A porta grava a cadeia literalmente e pode anunciar `sim`. O leitor pega só a primeira linha de `- cadeia:`. Confirmei a divergência em memória. `bin/acorda.py:142` · `bin/acorda.py:170` · `bin/codex_pergunta.sh:601` · `bin/codex_pergunta.sh:1192`
4. **I6 e diagnóstico incompletos.** Uma chamada encadeada com pergunta ilegível sai antes do trap e fica sem `CODEX_ARMADO`. A recusa inicial da gramática cita a etapa e a causa. Se o lançador mudar depois dessa checagem, a porta ainda pode armar e `_plano` descarta o motivo. `bin/codex_pergunta.sh:127` · `bin/codex_pergunta.sh:557` · `bin/codex_pergunta.sh:587` · `bin/codex_pergunta.sh:1066` · `bin/acorda.py:184`
5. **Trilha pode adotar recibo antigo ou rejeitar recibo novo.** O leitor usa o par de caminhos e trunca a publicação ao segundo, sem conferir o SHA gravado. Em memória, aceitou par anterior à publicação no mesmo segundo. Também rejeitou recibo já pronto quando o `LANCADO`, gravado depois do GO, caiu no segundo seguinte. `bin/acorda.py:283` · `bin/acorda.py:300` · `bin/acorda.py:490` · `bin/rc_sem_colher.py:304`
6. **O teto pode vencer em silêncio.** Sem gatilho, sai `DEVOLVIDO motivo=prazo_publicacao` na trilha, mas `OBRA PARADA` exige o arquivo e a Espera Única volta a consultar por `.rc`. O cron ainda mede o teto antes de reler e revalidar o plano, deixando trabalho entre a checagem e o GO. `bin/acorda.py:272` · `bin/acorda.py:455` · `bin/acorda.py:476` · `bin/rc_sem_colher.py:687` · `bin/disjuntor.py:3929`
7. **A volta troca infra 71 por vermelho 1.** A suite sem pista recusa com `71`, sem VM. A volta converte esse código em `1`. A ACORDA pode recuperar a causa pelo log, mas publica `rc=1`. `bin/suite.sh:829` · `bin/volta_intermediaria.sh:44` · `bin/volta_intermediaria.sh:62` · `bin/acorda.py:230` · `bin/acorda.py:406`

**FILA**

- Trilha sem quebra final trava os disparos seguintes, embora o leitor a ignore. Com dono vivo segurando `lanca.lock`, ACORDA e colheita esperam sem teto. São comportamentos herdados. `bin/acorda.py:439` · `bin/acorda.py:451` · `bin/colher_rc.py:176` · `bin/rc_sem_colher.py:300`
- Meta ocupada faz a sondagem da lease retornar falso e pode listar obra viva como ociosa se faltarem os outros sinais. `bin/rc_sem_colher.py:785` · `bin/rc_sem_colher.py:850`

**Fronteiras e selos.** A porta escreve `estado`, `quem`, `travada por`, `lanca`, `sha` e `cadeia`. A colheita preserva o armado e publica o candidato na transição. `_plano` lê os seis campos. A sessão fornece o gatilho, a ACORDA publica os recibos de etapa e o wrapper escreve o sidecar da resposta. `_recibo`, `_zero` e `_rc_de` interpretam o rc separadamente. A trilha usa caminhos relativos à raiz e hora local em segundos. V6 usa caminho relativo à obra e minuto local do mtime. `_trilha` usa hora, evento e caminhos, e a ACORDA lê o detalhe de `DEVOLVIDO` para deduplicar. PID, geração e SHA da trilha ficam fora da prova de consumo. `bin/codex_pergunta.sh:599` · `bin/codex_pergunta.sh:828` · `bin/colher_rc.py:87` · `bin/colher_rc.py:112` · `bin/acorda.py:164` · `bin/acorda.py:195` · `bin/acorda.py:309` · `bin/acorda.py:451` · `bin/rc_sem_colher.py:219` · `bin/rc_sem_colher.py:293` · `bin/rc_sem_colher.py:319`

O lock serializa passagens, e os caminhos completos distinguem obras com nomes parecidos. Morte entre reserva e lançamento deixa reserva sem prova. Após `LANCADO`, sem recibo, espera até o prazo. O recibo da ACORDA é publicado inteiro por link. Arquivo de plano e marca têm renames separados. Arquivamento da mensagem antes de armar, JUIZ-FECHADA, PROIBIDOS e B3 no merge conferem pelo diff e código. `bin/acorda.py:297` · `bin/acorda.py:404` · `bin/acorda.py:439` · `bin/acorda.py:490` · `bin/colher_rc.py:180` · `bin/codex_pergunta.sh:277` · `bin/codex_pergunta.sh:646` · `bin/disjuntor.py:2400`

Passaram os nove casos de cadeia e a colheita em memória. O positivo da porta perdeu a leitura do plano completo por `_plano`; a junção real confere só a cadeia. O selo novo entra na bateria de host. Selos integrais, mordida dos mutantes, formas atuais em `logs/`, órfãos restantes, cron/F2 em uso e aceite real em 2 h com `armadas > 0`, `LANCADO > 0` e devolução: [nao verificado]. `bin/tests/test_acorda_cadeia_v2.sh:245` · `bin/tests/test_colher_rc.sh:721` · `bin/tests/test_codex_pergunta.sh:1219` · `bin/tests/test_codex_pergunta.sh:1330` · `bin/suite_impacto_host.sh:7` · `app/docs/BACKLOG.md:2539`

## 13/12 16:58 · sessao e5f0b5bc6994 · - · - · origem=Ronald (tmux)

| Blocos | Causa, regra e cura |
|---|---|
| 2 — seleção C30 e E2 | **Regressão de produção no caminho do mensal**, com produtor real da sobreposição [nao verificado]. O adaptador só liga ao envelope os blocos que coincidem por completo com os recortes derivados da pausa. O fragmento 08–10 de C30 tem IDs próprios. O bloco 07–09 de E2 compartilha a entrada, mas termina antes da primeira pausa. Os dois escapam do veto. D4, C06b/C07 e P7 exigem um envelope de 480, com pausa 60 onde julgada. Corrigir o vínculo na seleção do adaptador e manter o veto no mensal. Bloqueia pela prova obrigatória. Dois blocos novos da família já vista na c32. [app/ponto/adaptador_motor.py:59,127,169; app/ponto/motor_calculo_v2.py:2708; app/ponto/tests/test_par_pelo_turno_he_c30.py:247; app/ponto/tests/test_par_pelo_turno_he_c28.py:38; x_triagem_he_c32.md] |
| 1 — B27c | **Teste com fixture incompatível**, herdado. `_B` tem `id`, e o `subTest` acessa `pk` antes de executar. Usar `id` para rotular a permutação, preservando os 24 casos com 540 trabalhados, pausa de 60 e zero indenização/abertos, P10. Resultado após corrigir a fixture [nao verificado]. [app/ponto/tests/test_o280_bateria_da_lei.py:105; app/ponto/tests/test_o287_leg2_absurdos_do_esmeril.py:378] |
| 1 — cobertura B-B27 | **Gerado, catraca da matriz**, herdado. Declarado `mes`, sem exercício reconhecido no corpo da bateria. Exercitar de fato o caso de invariância da ordem no arquivo da matriz. Bloqueia por PRONTO, L-114. [app/ponto/tests/test_o280_bateria_da_lei.py:868,1073; app/docs/LEIS.md:159; app/docs/PROMPTS.md:1250] |
| 1 — hash Partido | **Gerado, composição congelada**, novo. O teste compara o hash do corpo da classe inteira, e o corpo mudou. Após validar D2/F11 e revisar o corpo autorizado, registrar seu hash em `test_ramo2b_c2u_escopo.py`, preservando comportamento L-097/C17. [app/ponto/tests/test_ramo2b_c2u_escopo.py:76; app/ponto/motor_calculo_v2.py:3349; app/docs/LEIS.md:117] |
| 1 — F3b | **Fora do contrato, releitura**, bloco novo. O motor escreve a dobra individual de 480, o mensal deixa o FT fora da soma, e a releitura pula o dia só de FT preservando os campos individuais. Corte de 19/09 e Súmula 146 conforme F3b exigem FT 480 e HE individual 0/0/False na releitura. A cura local distingue a folga comum do F3b da dobra C9 autorizada de 540 que o D6(c) manda preservar. Fila pelo aval da sombra. [app/ponto/motor_calculo_v2.py:3691,3739; app/ponto/calculador/periodo.py:785,825; app/ponto/tests/test_o280_bateria_da_lei.py:4355; app/ponto/tests/test_par_pelo_turno_he_c35.py:109; x_aval.txt:1] |
| 1 — B22 | **Fora do contrato no empacotamento observado da releitura**, herdado. Causa da contagem [nao verificado]. Hipótese verificável é o aberto cair em `periodos_ft` no dia de folga do 12x36, enquanto a métrica conta só `periodos`. Diagnosticar essa passagem antes de mexer na expectativa de um aberto, zero trabalho/FT e identidade da última marca, L-088/L-115. A segunda asserção também acessa `.pk` de uma `_B` que só oferece `id`. [app/ponto/tests/test_o287_leg2_absurdos_do_esmeril.py:232,245; app/ponto/tests/test_o280_bateria_da_lei.py:105,165,1120; app/escala/models.py:1300; app/ponto/motor_calculo_v2.py:2868,2913; app/docs/LEIS.md:122,158] |

## 13/12 16:56 · sessao e89533f73fc2 · PAR-PELO-TURNO · construtor · origem=Code

RESUMO: verde | proximo: Code certifica a suíte e os REDs, opus verifica | onde: app/relatorios/pdf_espelho.py:300

O coletor mensal preserva o aviso sem dia e continua excluindo avisos datados fora da janela. O PDF exibe o rótulo completo publicado pelo motor em um parágrafo próprio, sem o corte de 40 caracteres do cabeçalho. O filtro de sobras usa o ID da batida e já aceita o aviso sem dia. A porta do TXT chama o mesmo coletor. [pdf_espelho.py:300](/home/ronald/wt-codex-par-pelo-turno-165300/app/relatorios/pdf_espelho.py:300) · [pdf_espelho.py:387](/home/ronald/wt-codex-par-pelo-turno-165300/app/relatorios/pdf_espelho.py:387) · [espelho.py:247](/home/ronald/wt-codex-par-pelo-turno-165300/app/ponto/services/espelho.py:247) · [porta_export.py:623](/home/ronald/wt-codex-par-pelo-turno-165300/app/folha/porta_export.py:623) [nao verificado]

**RED-CERTO em memória.** Com substitutos para Django e ReportLab, a base falhou com `TypeError` no coletor e com a ausência do rótulo no desenho. Os dois testes passaram com a cura. Cada mutante reproduziu apenas a falha correspondente e passou em `git apply --check`. Suíte integral, PDF renderizado com ReportLab e execução da porta do TXT [nao verificado]. [Teste do coletor](/home/ronald/wt-codex-par-pelo-turno-165300/app/ponto/tests/test_par_pelo_turno_he_c36.py:24) · [Teste do desenho](/home/ronald/wt-codex-par-pelo-turno-165300/app/ponto/tests/test_par_pelo_turno_he_c36.py:47) [nao verificado]

**Mutantes para o `r.md`**, aplicáveis separadamente sobre a entrega.

1. Remover a guarda `None` restaura a comparação entre `date` e `None`. [pdf_espelho.py:302](/home/ronald/wt-codex-par-pelo-turno-165300/app/relatorios/pdf_espelho.py:302)

```diff
--- a/app/relatorios/pdf_espelho.py
+++ b/app/relatorios/pdf_espelho.py
@@ -301,3 +301,3 @@
             (a for a in resultado.anomalias
-             if a.dia_turno is None or data_ini <= a.dia_turno <= fim_dos_cards), dias),
+             if data_ini <= a.dia_turno <= fim_dos_cards), dias),
         'entradas_turno_aberto': set().union(*(dia['entradas_turno_aberto'] for dia in dias)),
```

2. Remover o parágrafo do aviso sem dia faz a causa publicada sumir do desenho. [pdf_espelho.py:394](/home/ronald/wt-codex-par-pelo-turno-165300/app/relatorios/pdf_espelho.py:394) [nao verificado]

```diff
--- a/app/relatorios/pdf_espelho.py
+++ b/app/relatorios/pdf_espelho.py
@@ -393,5 +393,2 @@
     story.append(_t_tit)
-    for aviso in anomalias:
-        if aviso.dia_turno is None:
-            story.append(Paragraph(escape(getattr(aviso, 'rotulo', str(aviso))), style_alerta))
 
```

## 13/12 16:52 · sessao 2e45585f7135 · TELA-DIZ-TIPO-DO-TOQUE · verificador · origem=Code

RESUMO: verde | fila 3 | proximo: liberar c2 | onde: app/templates/ponto/bater_ponto_v2.html:175

**BLOQUEIA — 0**

- O bloqueio da c1 fechou. “Este toque não foi registrado.” fala da tentativa atual. A frase da API vem intacta e fala da marca anterior. Nas duas views, `ignorada_intervalo` só sai quando a porta recusa a colisão antes do `create`. Uma marca reaproveitada sai como `ja_registrada`. `app/templates/ponto/bater_ponto_v2.html:175` · `app/api/views_core.py:664` · `app/api/views.py:675` · `app/ponto/registro_batida.py:219` · `app/ponto/services/resposta_batida.py:22`
- Sem regressão da volta em `ok`, `ja_registrada`, confirmação indeterminada, erro HTTP ou offline. O rótulo 2xx e o toast HTTP usam `textContent`. O `innerHTML` da confirmação recebe só o ícone. `app/templates/ponto/bater_ponto_v2.html:154` · `app/templates/ponto/bater_ponto_v2.html:169` · `app/templates/ponto/bater_ponto_v2.html:371` · `app/templates/core/_dialogo.html:37`
- O RED fecha nas duas cascas pela leitura do código. A c1 e M1 perdem a recusa. M2 acrescenta recusa à repetição. M3 pinta `E` de laranja. M4 dá check aos três corpos sem mensagem. Na main são sete falhas por casca: cor e texto do sucesso, dois avisos fixos e três status conhecidos sem mensagem. A candidata passou no recorte. O significado de `volta rc=0`, os valores das asserções e a reexecução independente ficam [nao verificado]. `x_red.txt:1` · `x_red.txt:3` · `x_red.txt:18` · `app/ponto/tests/test_tela_diz_o_que_o_servidor_disse.py:141` · `app/ponto/tests/test_tela_diz_o_que_o_servidor_disse.py:153`

**FILA — 3 da main**

- Acentos ausentes na frase de conflito. `app/api/views_core.py:674` · `app/api/views.py:685`
- Replay offline retira a pendência em 2xx sem mostrar o desfecho individual. `app/static/pwa.js:158`
- Confirmação online omite o aviso e os metadados da disputa. `app/api/views_core.py:800` · `app/templates/ponto/bater_ponto_v2.html:173`

## 13/12 16:50 · sessao d428c2d9662e · LIMPEZA-3-DISCO-1212-1318 · verificador · origem=Code

RESUMO: verde | proximo: seco com lista e bytes no RELATO | onde: bin/retencao_disco.py:562

- O diff tira a trava por obra e preserva uso recente, hash desconhecido, chamada aberta com PID vivo, worktrees, mtime e processo legível. Na ação, preserva a igualdade ao Git e `alguem_dentro`. O diff fica restrito ao `codex_ws` e ao selo, sem veto, contagem ou grupo por processo ilegível. `bin/retencao_disco.py:226`, `:228`, `:232`, `:234`, `:293`, `:307`, `:316`, `:535`.
- Só o plano lia `obras_do` e `uso_obra`. A passada usa `fim` e repassa o retorno ao plano. O selo lê `uso`, `abertos` e `fim`. `bin/retencao_disco.py:228`, `:532`, `:534`, `:537`, `bin/tests/test_disco_estado.sh:323`, `:343`.
- O selo exige que `OBRAV` entre no plano e saia no apply. O mutante `ws_obra` repassa a data da chamada recente de outro hash da mesma obra e volta a prender `OBRAV`. A transcrição registra verde na cópia, vermelho na main e três falhas com o mutante. `bin/tests/test_disco_estado.sh:312`, `:315`, `:332`, `:374`, `:707`, `x_resultado.txt:2`, `:3`, `:4`.

Achado à parte

- O mutante depende da ordem das linhas. No caso do selo, a chamada recente vem por último. `bin/tests/test_disco_estado.sh:312`, `:315`, `:707`.

Vínculo Git da cópia ao commit, reexecução local do selo, seco no RELATO, apply e df de produção [nao verificado]. [nao verificado]

## 13/12 16:50 · sessao b92647c02fde · PAR-PELO-TURNO · construtor · origem=Code

RESUMO: vermelho | proximo: Code rodar D4, D5 e a suíte integral, depois verificação do opus | onde: app/ponto/tests/test_par_pelo_turno_he_c35.py:131

Na base `3e7a96c313caaf4be6ab0d58173a2401263694ea`, o ensaio local com dependências do Django substituídas em memória rodou **99 testes sem falhas**. Os seis testes novos de releitura e sombra falharam nas asserções esperadas contra o código da base. M3–M12 também falharam nas asserções esperadas. Os 12 diffs passaram em `git apply --check`. D4, D5 e a suíte integral ficam **[nao verificado]**. A execução direta parou na importação de `django.db`. [app/ponto/tests/test_par_pelo_turno_he_c35.py:35] [app/ponto/tests/test_par_pelo_turno_he_c35.py:131] [app/requirements.txt:13]

### Causas e curas

| Decisão | Causa e cura |
|---|---|
| D4 | O savepoint já isolava a sombra, mas `propagar_falha=True` devolvia a exceção técnica à revisão. A falha da sombra segue registrada com o motivo no log do fechamento. A falha do motor continua marcando rollback. O teste pela porta mensal cobra **240 minutos** no `DiaPago` do motor e no mensal após a falha da sombra, além do rollback de ambos quando falha a lavra do motor. Execução transacional **[nao verificado]**. [app/ponto/services/fechamento.py:1520] [app/ponto/services/fechamento.py:1530] [app/ponto/services/fechamento.py:1572] [app/ponto/tests/test_par_pelo_turno_he_c35.py:146] | [nao verificado]
| D1 | Os 49 blocos da triagem passavam a base sem a pausa correspondente. As chamadas de dia sem cauda passaram a omitir os dois argumentos. A guarda de produção continua exigindo o par, e os gabaritos de efeito foram preservados. [x_vermelhos_c32.txt:6] [app/ponto/calculador/regras.py:726] [app/ponto/tests/test_s5b_regra_pontualidade.py:205] |
| D2 | As chamadas com `cadastro_x_realidade={}` passaram à assinatura atual. O aviso L-084 efetivamente publicado chega à sombra com **zero desconto**. A indenização explícita volta a ser transportada em minutos, distinguindo **zero publicado** de **publicação ausente**. Os testes de base e de períodos leem os argumentos recebidos e o resultado do motor. [app/docs/LEIS.md:115] [app/docs/LEIS.md:118] [app/ponto/calculador/regras.py:708] [app/ponto/calculador/alimentacao.py:594] [app/ponto/tests/test_ramo2b_c2_base_da_he.py:526] | [nao verificado]
| D3 | A releitura conserva **100 trabalhados e 20 descontados**, a indenização **0/30**, a HE automática **0** no C9 retido e a dobra autorizada de **540**. A sombra lê a pausa da partição, visita o bloqueado com **zero** e conserva o veto do C9. O caso de sombra com **810 trabalhados, HE 0 e intra 0** preserva o gabarito existente da sombra. [app/ponto/calculador/periodo.py:756] [app/ponto/calculador/periodo.py:831] [app/ponto/calculador/alimentacao.py:35] [app/ponto/calculador/alimentacao.py:541] [app/ponto/calculador/alimentacao.py:606] [app/ponto/tests/test_par_pelo_turno_p18.py:40] |
| D5 | O rótulo do par sem data perdia `causa`. O fechamento transporta a causa no aviso usado pela linha retida e pela foto. O RED cobra `dia do par`, **480/480** preservados e nenhuma escrita na chamada de leitura. Execução dessa prova **[nao verificado]**. [app/ponto/services/fechamento.py:984] [app/ponto/services/fechamento.py:1195] [app/ponto/tests/test_par_pelo_turno_he_c35.py:131] [app/ponto/tests/test_par_pelo_turno_he_c25.py:374] |
| D6 | O teste de col129 passa a cobrar o par fechado com as duas marcas, o dia julgado e o C9. Pelo PAR-V6, **780 < 26 × 60 = 1.560** fecha o par, e **780 > 492 + 240 = 732** sinaliza C9. Esta foi a mudança de gabarito. [app/docs/PROMPTS.md:2852] [app/ponto/turnos.py:1613] [app/ponto/tests/test_col129_par_separado_pelo_teto.py:56] | [nao verificado]

### Testes alterados [nao verificado]

| Teste ou grupo | Mudança na chamada ou na prova | [nao verificado]
|---|---|
| `test_bob_b2_abono_feriado_guarda`, `test_feriado_um_juiz`, `test_v3_dobra_sem_noturna`, `test_v3_parei_p5_parte_menor_que_todo` | Omitiram base e pausa da base nos dias sem cauda. [app/ponto/tests/test_bob_b2_abono_feriado_guarda.py:225] [app/ponto/tests/test_feriado_um_juiz.py:784] [app/ponto/tests/test_v3_dobra_sem_noturna.py:40] [app/ponto/tests/test_v3_parei_p5_parte_menor_que_todo.py:54] |
| `test_s5b_regra_pontualidade`, `test_s5b_split_noturno_tem_um_dono` | Omitiram o par de argumentos onde a jornada é integral. As chamadas de pontualidade saíram do `cadastro_x_realidade={}` antigo. As chamadas de indenização explícita passaram a usar minutos ou `None`. [app/ponto/tests/test_s5b_regra_pontualidade.py:38] [app/ponto/tests/test_s5b_regra_pontualidade.py:205] [app/ponto/tests/test_s5b_regra_pontualidade.py:434] [app/ponto/tests/test_s5b_split_noturno_tem_um_dono.py:194] |
| `test_o271_pontualidade_no_comercial`, `test_ramo2b_c2h_saida` | O primeiro usa o dia julgado e `intervalo_marcos` na assinatura atual. O segundo conserva **610/60** do mesmo recorte e usa a chamada atual para o caso de pausa integral, cujo gabarito de indenização segue em zero. [app/ponto/tests/test_o271_pontualidade_no_comercial.py:215] [app/ponto/tests/test_ramo2b_c2h_saida.py:184] |
| `test_par_pelo_turno_p27`, `test_par_pelo_turno_p18` | P27 distingue `None` de `0` e usa os períodos do resultado. P18 perdeu um import sem uso e conserva os gabaritos do motor e da sombra. [app/ponto/tests/test_par_pelo_turno_p27.py:23] [app/ponto/tests/test_par_pelo_turno_p27.py:51] [app/ponto/tests/test_par_pelo_turno_p18.py:3] [app/ponto/tests/test_par_pelo_turno_p18.py:40] |
| `test_ramo2b_c2_base_da_he`, `test_ramo2b_c2u_escopo`, `test_motor_partido_dia_do_turno` | A base e o gozo são conferidos nos argumentos de `do_dia`. Os períodos vêm do resultado e do mapa de jornada. A fixture das pontas publica a partição e os efetivos. O semanal continua comparando o resultado inteiro, os subtotais e os insumos da sombra. [app/ponto/tests/test_ramo2b_c2_base_da_he.py:341] [app/ponto/tests/test_ramo2b_c2_base_da_he.py:526] [app/ponto/tests/test_ramo2b_c2_base_da_he.py:827] [app/ponto/tests/test_ramo2b_c2u_escopo.py:55] [app/ponto/tests/test_motor_partido_dia_do_turno.py:209] |
| `test_col129_par_separado_pelo_teto`, `test_par_pelo_turno_he_c35` | Col129 aplica a conta D6. C35 reúne as provas novas de sombra, releitura, backfill e rollback. [app/ponto/tests/test_col129_par_separado_pelo_teto.py:56] [app/ponto/tests/test_par_pelo_turno_he_c35.py:35] [app/ponto/tests/test_par_pelo_turno_he_c35.py:131] |

### Vermelhos e dúvidas

- A confirmar na suíte, pelo caminho original da c32, estão as lavras de `test_motor_publica_desconto_e_indeniza_nas_duas_flags`, `test_RED_pausa_na_cauda_com_declarado_60_HE_0_intra_60_no_oraculo`, os casos A6/A6b da bateria e os testes de sombra da porta de feriado. O ensaio em memória cobriu os gabaritos locais correspondentes. [app/ponto/tests/test_par_pelo_turno_p18.py:14] [app/ponto/tests/test_ramo2b_c2_base_da_he.py:336] [app/ponto/tests/test_o280_bateria_da_lei.py:1275] [app/ponto/tests/test_feriado_um_juiz_porta.py:810] [app/ponto/tests/test_feriado_um_juiz_porta.py:1986] [nao verificado] [nao verificado]
- Seguem em aberto `test_l2_a_resposta_da_lei_caso_a_caso` no B22, `test_RED_c9_antecipacao_noturna_autorizada_conserva_adicional_ate_o_txt` e o F11. Os tracebacks mostram, respectivamente, **zero aberto ante um**, **3 h ante 2 h** na sombra e **zero ante 180 min**. A causa decisiva desses três casos fica **[nao verificado]**. [app/ponto/tests/test_o287_leg2_absurdos_do_esmeril.py:255] [app/ponto/tests/test_feriado_um_juiz_porta.py:161] [app/ponto/tests/test_o280_bateria_da_lei.py:1682]
- Os demais grupos da c32, incluindo crédito único, espelho e férias, porta do TXT, ata, DNA, lista de dono, calendário e selos, aguardam a medição da árvore reunida. Os **161 vermelhos** são da c32. A contagem após esta entrega e o impacto em produção ficam **[nao verificado]**. [x_vermelhos_c32.txt:1] [app/ponto/tests/test_par_pelo_turno_he_c21.py:44] [app/ponto/tests/test_bateria_bo0611_05_ferias_desligado.py:668]

### Mutantes para o `r.md`

Cada bloco se aplica separadamente sobre a entrega. M1 e M2 passaram na checagem de aplicação. O resultado dinâmico deles fica **[nao verificado]**. [app/ponto/tests/test_par_pelo_turno_he_c35.py:131]

**M1** relança a falha da sombra na revisão. [app/ponto/services/fechamento.py:1573]

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -1573,2 +1573,4 @@
                                         colab.pk, mes, ano, _e_or)
+                                    if propagar_falha and falha_lavra is None:
+                                        falha_lavra = _e_or
                 if falha_lavra is None and not somente_leitura and avisar_dp:
```

**M2** suprime a causa no aviso sem dia. [app/ponto/services/fechamento.py:984]

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -983,4 +983,3 @@
         vereditos_ausentes = [a for a in resultado.anomalias if isinstance(a, VereditoAusente)]
-        avisos_sem_veredito = [a.rotulo if a.dia_turno is not None else f'{a.rotulo} ({a.causa})'
-                               for a in vereditos_ausentes]
+        avisos_sem_veredito = [a.rotulo for a in vereditos_ausentes]
         dias_sem_veredito = {a.dia_turno for a in vereditos_ausentes if a.dia_turno is not None}
```

**M3** reabre o desconto legado e troca **100/20** por **85/35**. [app/ponto/tests/test_par_pelo_turno_he_c35.py:89]

```diff
--- a/app/ponto/calculador/periodo.py
+++ b/app/ponto/calculador/periodo.py
@@ -755,3 +755,5 @@
                 # L-032 e L-095. A partição já publica trabalho e desconto.
-                d = DiaV3(minutos_trabalhados=p.minutos_trabalhados, intra_descontada=desconto)
+                d = periodo_do_dia(e, s_, p.intervalos_do_motor, regua, dia)
+                p.minutos_trabalhados = d.minutos_trabalhados
+                p.intra_descontada = d.intra_descontada
             else:
```

**M4** refaz a indenização e troca **30** por **0**. [app/ponto/tests/test_par_pelo_turno_he_c35.py:89]

```diff
--- a/app/ponto/calculador/periodo.py
+++ b/app/ponto/calculador/periodo.py
@@ -756,2 +756,4 @@
                 d = DiaV3(minutos_trabalhados=p.minutos_trabalhados, intra_descontada=desconto)
+                p.minutos_intrajornada_indenizada = periodo_do_dia(
+                    e, s_, intervalos, regua, dia).minutos_intrajornada_indenizada
             else:
```

**M5** torna o C9 retido elegível e gera **120 min de HE**. [app/ponto/tests/test_par_pelo_turno_he_c35.py:109]

```diff
--- a/app/ponto/calculador/periodo.py
+++ b/app/ponto/calculador/periodo.py
@@ -834,3 +834,3 @@
         # PAR v5.2 D1b. A retenção mantém a geometria e veda a HE automática.
-        _elegiveis = [p for p, _ in _trabalho if getattr(p, 'estado_par', 'normal') == 'normal']
+        _elegiveis = [p for p, _ in _trabalho]
         if not _elegiveis:
```

**M6** zera a dobra de **540 min** no período de folga. [app/ponto/tests/test_par_pelo_turno_he_c35.py:109]

```diff
--- a/app/ponto/calculador/periodo.py
+++ b/app/ponto/calculador/periodo.py
@@ -784,2 +784,4 @@
             _tem_dobra |= bool(p.minutos_extra_100_feriado)
+            if _ft:
+                p.minutos_extra_100_feriado = 0.0
             (_folga if _ft else _trabalho).append((p, d))
```

**M7** ignora a publicação explícita e afirma **60 min** onde a indenização está sem publicação. [app/ponto/tests/test_par_pelo_turno_p27.py:51]

```diff
--- a/app/ponto/calculador/regras.py
+++ b/app/ponto/calculador/regras.py
@@ -716,2 +716,3 @@
     """
+    intra_publicada = ...
     trab = float(minutos_trabalhados or 0)
```

**M8** perde o aviso L-084 e cobra **20 min**. [app/ponto/tests/test_par_pelo_turno_he_c35.py:79]

```diff
--- a/app/ponto/calculador/alimentacao.py
+++ b/app/ponto/calculador/alimentacao.py
@@ -593,3 +593,3 @@
                 'tipo_escala declarado pelo chamador', c.pk, k, _e_vd)
-        _cxr = _cxr_por_dia.get(k)
+        _cxr = None
         _pont = [] if _cxr else list(_pont_por_dia.get(k) or ()) or None
```

**M9** volta ao intervalo legado e inclui no trabalho a pausa **08:00–08:20**. [app/ponto/tests/test_par_pelo_turno_he_c35.py:35]

```diff
--- a/app/ponto/calculador/alimentacao.py
+++ b/app/ponto/calculador/alimentacao.py
@@ -37,5 +37,3 @@
     desconto = float(getattr(periodo, 'intra_descontada', 0) or 0)
-    particao = getattr(periodo, 'particao_do_par', ())
-    pausas = (tuple((t.inicio, t.fim) for t in particao if t.pausa_descontada) if particao
-              else getattr(periodo, 'intervalos_do_motor', ()) or ())
+    pausas = getattr(periodo, 'intervalos_do_motor', ()) or ()
     return desconto, pausas if desconto > 0 else ()
```

**M10** trata uma saída integral publicada como cauda. [app/ponto/tests/test_par_pelo_turno_he_c35.py:35] [nao verificado]

```diff
--- a/app/ponto/calculador/alimentacao.py
+++ b/app/ponto/calculador/alimentacao.py
@@ -165,3 +165,3 @@
         _s_he = getattr(p, 'saida_da_base_da_he', None)
-        if _s_he is None or _s_he >= s:
+        if _s_he is None:
             out['pares_base_da_he'].extend(_segs)
```

**M11** deixa de contar e visitar o dia bloqueado. [app/ponto/tests/test_par_pelo_turno_he_c35.py:50]

```diff
--- a/app/ponto/calculador/alimentacao.py
+++ b/app/ponto/calculador/alimentacao.py
@@ -126,5 +126,2 @@
                 tuple(getattr(p, 'intervalos_do_motor', ()) or ()))
-        if getattr(p, 'estado_par', None) == 'bloqueado':
-            _mais('par_bloqueado_sem_previsto')
-            continue
         if s is None:
@@ -540,5 +537,3 @@
         estado = getattr(periodo, 'estado_par', 'normal')
-        if estado == 'bloqueado':
-            _bloq.add(dia)
-        elif estado == 'retido_c9':
+        if estado == 'retido_c9':
             _retidos.add(dia)
```

**M12** perde a retenção na sombra e troca **810/0/0** por **810/60/30** em trabalho, HE50 e indenização. [app/ponto/tests/test_par_pelo_turno_he_c35.py:62]

```diff
--- a/app/ponto/calculador/alimentacao.py
+++ b/app/ponto/calculador/alimentacao.py
@@ -542,4 +542,2 @@
             _bloq.add(dia)
-        elif estado == 'retido_c9':
-            _retidos.add(dia)
     _itens += [(_kd, 0.0) for _kd in sorted(_bloq) if _kd not in _ja]
```

## 13/12 16:49 · sessao 08ea72770d96 · PAR-PELO-TURNO · construtor · origem=Code

RESUMO: bloqueia 4 | proximo: Code medir a suíte integral e conferir os REDs | onde: app/relatorios/pdf_espelho.py:300

### Curas entregues

| Causa | Cura e prova |
|---|---|
| **D1 — HE publicada sumia no espelho e na Gestão** | O motor já publicava a medida líquida, a identidade e o instante do par. O espelho passou a ler essa publicação e a pintar pelo recorte publicado. A Gestão conserva a forma de `pontas` usada pelo calendário e pelo resumo e leva os registros completos em `avisos_he_do_par`. O RED acompanha **240 min** do motor até a Gestão. PDF e porta TXT também leem `he_fora_da_janela`. `app/ponto/motor_calculo_v2.py:2160`, `app/ponto/janela_he.py:197`, `app/ponto/services/espelho.py:419`, `app/ponto/services/he_pendente_lavrado.py:103`, `app/ponto/services/gestao_he.py:147`, `app/relatorios/pdf_espelho.py:628`, `app/folha/porta_export.py:190`, `app/ponto/tests/test_par_pelo_turno_he_c34.py:17` |
| **D2 — Cobertura do dia descartava pares distintos e o mensal creditava envelope e blocos** | O adaptador registra quais IDs de bloco pertencem ao envelope. O mensal usa essa relação para vetar o crédito duplo. Os REDs cobram dois pares de **120 min** no mesmo dia e um envelope de **480 min com pausa de 60**, creditado uma vez. `app/ponto/adaptador_motor.py:129`, `app/ponto/adaptador_motor.py:159`, `app/ponto/motor_calculo_v2.py:2710`, `app/ponto/tests/test_par_pelo_turno_he_c34.py:36` |
| **D3 — Dia desconhecido entrava na comparação e perdia a causa no aviso** | O espelho e os medidores só comparam datas conhecidas. O aviso mensal leva `dia do par` com data ausente. O RED passa pela medição do TXT com uma linha `cadastro_zero` sem data e outro colaborador apto. O fechamento existente consome o rótulo. `app/ponto/services/espelho.py:241`, `app/ponto/services/he_pendente_lavrado.py:83`, `app/ponto/services/ponta_pequena.py:74`, `app/ponto/motor_calculo_v2.py:159`, `app/ponto/services/fechamento.py:1194`, `app/ponto/tests/test_par_pelo_turno_he_c34.py:57` |
| **D4 — O TXT preenchia lacunas com dia civil, trabalhado ou lista vazia** | O motor distingue base ausente de zero medido. A porta usa dia e base publicados e lê as listas por `periodos_do_resultado`. Ausência chega a `par_nao_medido`; zero publicado conserva o valor. O diagnóstico de teto existente usa esses dados publicados. `app/ponto/motor_calculo_v2.py:249`, `app/ponto/motor_calculo_v2.py:2152`, `app/folha/porta_export.py:345`, `app/folha/porta_export.py:398`, `app/folha/porta_export.py:676`, `app/ponto/tests/test_par_pelo_turno_he_c34.py:89` |
| **D5 — Célula sem marcos desaparecia na carga da lista** | O carregador usa o mapa que conserva a célula com quatro bordas nulas. O template preenche os dias sem célula. Os dois subcasos de C9 e o p14 caso 7 passaram no recorte em memória. No p14, a célula sem bordas da véspera deixava o juiz herdar os marcos noturnos do template. `app/ponto/turnos.py:1306`, `app/ponto/turnos.py:1627`, `app/ponto/turnos.py:2142`, `app/ponto/turnos.py:3417`, `app/ponto/tests/test_par_pelo_turno_he_c34.py:116`, `app/ponto/tests/test_par_pelo_turno_p14.py:63` |
| **D6 — O serializador descartava a identidade da lâmpada** | As duas formas de montar a ata agora carregam `['pk', 4]` quando a coluna acesa já traz essa identidade. `app/ponto/services/cartorio.py:750`, `app/ponto/services/cartorio.py:764`, `app/ponto/tests/test_par_pelo_turno_he_c34.py:137` |
| **D7 — F11, primeiro bloco do Partido no feriado** | O juiz geral já reconhecia a marca de meia-noite como fecho parcial. A montagem mantinha o envelope aberto mesmo quando a receita do Partido confirmava o bloco pelos mesmos IDs. A seleção agora leva o bloco fechado à apuração. O RED cobra **180 trabalhados, 180 de dobra, 120 noturnos e 120 de HE100 noturna**. `app/ponto/adaptador_motor.py:142`, `app/ponto/tests/test_par_pelo_turno_he_c34.py:149` |

### Vermelhos e dúvidas que sobram

- **F1/F2 de férias.** A igualdade cobre porta, admin e apuração. O trecho recebido não mostra o primeiro campo divergente. A correção do transporte atende à divergência exibida em F1s/F2s, de **120 e 600 min**. O resultado dos oito blocos após a cura fica [nao verificado]. `app/ponto/tests/test_bateria_bo0611_05_ferias_desligado.py:636`, `app/ponto/tests/test_bateria_bo0611_05_ferias_desligado.py:666`, `app/ponto/tests/test_bateria_bo0611_05_ferias_desligado.py:676`
- **col129, ESTRUTURA × BATIDA.** Com 07h–17h e cadastro 08h–12h, o juiz em memória devolveu par fechado, C9 e **600 contra teto 480**. O predicado de batida solta exige turno aberto e o ramo residual do dono retorna `ESTRUTURA`. A lavra da fixture inteira fica [nao verificado]. `app/ponto/tests/test_col129_teto_vira_lista.py:170`, `app/ponto/turnos.py:204`, `app/ponto/management/commands/e6_oraculo.py:104`, `app/ponto/management/commands/e6_oraculo.py:208`
- **Calendário, 56 consultas para teto 55.** O selo captura a rota inteira. A consulta excedente fica [nao verificado]. `app/core/tests/test_selo_performance.py:340`, `app/core/tests/test_selo_performance.py:409`
- **PDF com aviso sem data.** O filtro do PDF ainda compara `a.dia_turno` diretamente com datas. Esse arquivo está fora da lista autorizada e o TXT também chama o coletor do PDF para linhas aptas. `app/relatorios/pdf_espelho.py:299`, `app/folha/porta_export.py:624`

**Execução local.** Passaram **28 testes em memória**, incluindo os oito REDs novos, C06b/C07, os subcasos P17 da lista, p14 casos 6–7 e a testemunha do TXT. As 14 variantes exercitadas em memória falharam nas respectivas provas. A execução usou substitutos locais para dependências do Django e de I/O. A suíte integral, os 37 blocos da triagem de HE, os selos herdados e as pendências da sombra, do fechamento e dos testes da outra cópia ficam [nao verificado]. A certificação cabe ao Code e ao opus. `app/ponto/tests/test_par_pelo_turno_he_c34.py:16`, `app/ponto/tests/test_par_pelo_turno_he_c21.py:115`, `app/ponto/tests/test_par_pelo_turno_p17.py:49`, `app/ponto/tests/test_ramo2b_porta_7a_testemunha.py:43`, `x_triagem_he_c32.md:1`

### Mutantes para o r.md

Cada bloco é independente e pode ser aplicado com `git apply` a partir de `app/`. Os testes-alvo estão em `app/ponto/tests/test_par_pelo_turno_he_c34.py:17`.

**D1 — Apagar as pontas publicadas no espelho.** [nao verificado]

```diff
--- a/ponto/services/espelho.py
+++ b/ponto/services/espelho.py
@@ -687,2 +687,2 @@
-        _he_pendencias = pontas_publicadas.get(data, [])
+        _he_pendencias = []
         recortes_do_dia = recortes_publicados.get(data, {})
```

**D2 — Voltar a cobrir o dia inteiro na seleção do Partido.**

```diff
--- a/ponto/adaptador_motor.py
+++ b/ponto/adaptador_motor.py
@@ -167,2 +167,4 @@
             if partido:
+                if any(j.data_turno == t.data_turno and j.saida is not None for j in fonte):
+                    continue
                 for par in _blocos_julgados(t, 'segunda_receita'):
```

**D2 — Apagar o vínculo entre fragmento e envelope no mensal.**

```diff
--- a/ponto/motor_calculo_v2.py
+++ b/ponto/motor_calculo_v2.py
@@ -2711,5 +2711,4 @@
         fragmentos = {p.identidade for p in periodos if (
-            envelopes_fechados.intersection(periodos.envelopes_por_fragmento.get(p.identidade, ()))
-            or (p.identidade in turnos_por_par and p.identidade != turnos_por_par[p.identidade].identidade
-                and turnos_por_par[p.identidade].identidade in envelopes_fechados))}
+            p.identidade in turnos_por_par and p.identidade != turnos_por_par[p.identidade].identidade
+            and turnos_por_par[p.identidade].identidade in envelopes_fechados)}
         periodos.descartar(fragmentos, pausas_dos_pares)
```

**D3 — Voltar a comparar a data ausente.**

```diff
--- a/ponto/services/espelho.py
+++ b/ponto/services/espelho.py
@@ -243,2 +243,2 @@
     return {a.dia_turno for a in anomalias
-            if a.dia_turno is not None and data_ini <= a.dia_turno <= data_fim}
+            if data_ini <= a.dia_turno <= data_fim}
```

**D4 — Voltar a usar o trabalhado no lugar da base ausente ou zero.**

```diff
--- a/folha/porta_export.py
+++ b/folha/porta_export.py
@@ -352,5 +352,4 @@
         _base = getattr(_p, 'minutos_base_da_he', None)
-        if _base is None:
-            dias_sem_base.add(_k)
-            continue
+        if _base is None or _base == 0:
+            _base = _p.minutos_trabalhados
         _a = _por_dia.setdefault(_k, [0.0, 0.0, 0.0, []])
```

**D5 — Voltar ao mapa que omite células sem marcos.**

```diff
--- a/ponto/turnos.py
+++ b/ponto/turnos.py
@@ -3416,3 +3416,4 @@
         cels = {d: c for d, c in celulas[cid].items() if min_cel <= d <= max_cel}
-        dna = marcos_dna_do_pareamento(cid, min_cel, max_cel, celulas={(cid, d): c for d, c in cels.items()})
+        from escala.utils import marcos_dna_periodo
+        dna = marcos_dna_periodo(cid, min_cel, max_cel, celulas={(cid, d): c for d, c in cels.items()})
         turnos = _turnos_do_colab_puro(cid, inicio, ultimo, batidas, cels, escalas_ata.get(cid, ()),
```

**D6 — Omitir a identidade da lâmpada na projeção pelo DNA.**

```diff
--- a/ponto/services/cartorio.py
+++ b/ponto/services/cartorio.py
@@ -750,4 +750,2 @@
                   'tipo_real': x.get('tipo_real') if _acesa else None}
-            if _acesa and x.get('identidade_batida') is not None:
-                _l['identidade_batida'] = list(x['identidade_batida'])
             _carimbar_isencao(_l, x)
```

**F11 — Apagar a seleção do fecho confirmado pelas duas receitas.**

```diff
--- a/ponto/adaptador_motor.py
+++ b/ponto/adaptador_motor.py
@@ -146,7 +146,2 @@
                 periodos.fechos_do_aberto.append(fecho)
-        if (partido and fecho is not None and fecho.identidade in identidade_da_segunda
-                and fecho.identidade[1] == identidade_da_batida(t.batidas[-1])):
-            # O fim que o juiz geral já reconheceu é a saída do bloco do Partido.
-            acrescentar(fecho)
-            continue
         if not propostas_para_ata:
```

Também falharam isoladamente os mutantes que esvaziam `avisos_he_do_par` na Gestão, tiram a causa do rótulo mensal, removem a guarda de `None` do medidor da ponta pequena, iniciam a base com `0.0`, tratam lista ausente como limpa e restauram o dia civil de reserva. `app/ponto/services/he_pendente_lavrado.py:106`, `app/ponto/motor_calculo_v2.py:166`, `app/ponto/services/ponta_pequena.py:74`, `app/ponto/motor_calculo_v2.py:249`, `app/folha/porta_export.py:410`, `app/folha/porta_export.py:349`

## 13/12 16:49 · sessao 56b207f54ff1 · SELOS-DE-HOST-VERMELHOS-NO-MAIN · construtor · origem=Code

RESUMO: verde | proximo: certificação pelo Code e verificação pelo opus | onde: app/docs/LEIS.md:487

- **D1 — FOL-07.** A nascente passou para `montar_bloco_falta`, que gera a rubrica e a data conferidas pelo caso. `app/folha/tests/test_inventario_folha.py:221`, `app/folha/tests/test_inventario_folha.py:231`, `app/folha/export.py:215`
- **D2 — FOL-14.** A nascente passou para `competencia_entregue`. O caso consulta a cópia antes e depois da reemissão e confere que o registro novo é o único vigente. `app/folha/tests/test_inventario_folha.py:360`, `app/folha/tests/test_inventario_folha.py:407`, `app/folha/tests/test_inventario_folha.py:437`, `app/folha/export.py:668`
- **D3 — Dono do dia.** O ID remete ao próprio corte, no formato de `RESOLVER-B3-0312-1325`. O corte deixa a escolha da autoridade para o brief de construção. `app/docs/LEIS.md:487`, `app/docs/LEIS.md:512`, `app/docs/CORTES.json:2198`
- **D4 — Revisão das 138 entradas.** Corrigi mais duas referências no mesmo formato. `CORTE-CADERNO-1330-4-FERIADO-SO-SEMANAL` cita 6x1 e 5x2 e manda conferir no brief a cobertura da FERIADO-POR-POSTO. O símbolo apontado também inclui o ciclo distinto `semanal`. `BATERIA-4O-PARAMETRO-2611` registra a meta das quatro famílias em `RESULTADOS`, onde o estado da bateria consta como parcial. `app/docs/LEIS.md:488`, `app/docs/CORTES.json:2206`, `app/escala/models.py:31`, `app/docs/LEIS.md:509`, `app/docs/CORTES.json:2468`, `app/core/placar_estrutural.py:74`
- **D5 — Diff e RED.** O diff contém duas nascentes e três linhas do índice. Em memória, restaurar cada referência antiga fez a respectiva checagem falhar. Renomear cada função-alvo gerou `âncora ausente` no gerador e no censo. Apagar cada uma das três entradas fez o selo acusar o ID ausente. `app/folha/tests/test_inventario_folha.py:221`, `app/folha/tests/test_inventario_folha.py:360`, `app/docs/LEIS.md:487`, `app/docs/LEIS.md:509`, `bin/gerar_inventario.py:265`, `app/folha/tests/_inventario_c3_mutantes.py:132`, `bin/tests/test_leis_indice.sh:52`

Na cópia, passaram os selos do índice e do mapa e os 30 testes do selo do gerador. Suite com banco, main, produção e certificação pelo Code e pelo opus [nao verificado]. `bin/tests/test_leis_indice.sh:92`, `bin/tests/test_mapa_juizes.sh:66`, `bin/tests/test_inventario_gerador.sh:6`

## 13/12 16:42 · sessao 7b3e5f97b3d4 · ESPURIA-TELA-RETRATADA-UM-JEITO · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: autorizar o ajuste do registro da catraca e rodar a régua | onde: app/core/tests/test_medida_turno_do_par.py:130

- **D1 · Grade do Resolver.** `values_list()` devolvia uma lista no dublê da grade, e o `.first()` seguinte quebrava. A busca agora chama `.first()` diretamente sobre a consulta filtrada e ordenada. Seleciona até uma batida na janela, com uma consulta e sem materializar o histórico. As asserções da grade ficaram intactas. O mesmo leitor atende calendário, espelho web e PDF. A rescisão fornece a projeção crua que já carregou. `app/ponto/tests/test_resolver_passa_na_frente.py:41`, `app/ponto/tests/test_resolver_f1a_grade.py:148`, `app/ponto/services/marcacao_exibida.py:20`, `app/colaboradores/services/calendario.py:361`, `app/ponto/services/espelho.py:182`, `app/relatorios/pdf_espelho.py:261`.
- **D2 · Saída das 02h na rescisão.** A porta real sempre acrescenta `saldo_banco` antes de chamar o renderizador. O serviço fornece o campo inclusive quando ainda não há fechamento. O teste agora prepara o campo pelo mesmo serviço, preservando as asserções da virada. `app/folha/views_rescisao.py:100`, `app/relatorios/services.py:110`, `app/relatorios/pdf_espelho.py:741`, `app/folha/services/rescisao.py:71`, `app/ponto/tests/test_retratada_um_jeito.py:64`, `app/ponto/tests/test_retratada_um_jeito.py:186`.
- **D3 · Duas marcas às 08h.** A viva sem previsto sai como sobra vinculada na faixa e no card do espelho. No PDF, ela aparece no texto cinza como `*08:00`, na mesma célula em que a retratada aparece como `08:00 (Marcação retratada)`. O teste procurava a viva entre os triângulos das marcas do turno. Agora confere sua PK na sobra, uma ocorrência de cada marca no texto e a igualdade da apuração. O desenho isolado confirmou as duas ocorrências. `app/escala/utils.py:1981`, `app/ponto/services/espelho.py:774`, `app/templates/ponto/espelho.html:162`, `app/templates/ponto/espelho.html:264`, `app/relatorios/pdf_espelho.py:573`, `app/ponto/tests/test_retratada_um_jeito.py:153`.

**Catraca pendente.** O censo reproduziu a baixa de 55 para 54 derivações e de 52 para 51 em B1. `contexto_calendario` perde uma ocorrência B1 e entra em `B2_menos_B1` após a remoção do agrupamento civil na c1. Os seis testes da catraca passaram com esses ajustes somente em memória. O registro em disco está fora dos arquivos autorizados. A mesma baixa também derruba o selo dependente de `chamados`. `app/core/tests/test_medida_turno_do_par.py:130`, `app/core/tests/test_medida_turno_do_par.py:209`, `app/core/tests/test_medida_turno_do_par.py:275`, `app/core/tests/test_medida_turno_do_par.py:330`, `app/chamados/tests/test_e3_c8c_sem_banco.py:153`.

**Mutante novo · D1.** Restaura `.values_list()` antes de `.first()`. O trecho de carga da grade passou com a cura e reproduziu `AttributeError: 'list' object has no attribute 'first'` com o mutante em memória. Patch conferido com `git apply --check` na raiz. `app/ponto/services/marcacao_exibida.py:23`, `app/ponto/tests/test_resolver_f1a_grade.py:148`.

```diff
diff --git a/app/ponto/services/marcacao_exibida.py b/app/ponto/services/marcacao_exibida.py
--- a/app/ponto/services/marcacao_exibida.py
+++ b/app/ponto/services/marcacao_exibida.py
@@ -20,7 +20,7 @@ def retratadas_por_dia(colab, ini, fim, *, marcacoes_cruas=None):
         candidata = Batida.objects.filter(
             colaborador_id=getattr(colab, 'pk', colab), retratada_em__isnull=False,
             timestamp__gte=inicio, timestamp__lt=limite,
-        ).order_by('pk').first()
+        ).order_by('pk').values_list('pk', flat=True).first()
         if candidata is None:
             return {}
         from ponto.turnos import marcacoes_cruas_por_dia
```

Passaram os 15 testes do Resolver F1-a e os 11 testes estáticos do contrato de data civil, estes com `unittest` no lugar da classe de teste do Django. A grade completa, os testes com banco, o teto de consultas, os seis mutantes da c1 e a régua inteira ficam [nao verificado]. `app/ponto/tests/test_resolver_f1a.py:62`, `app/ponto/tests/test_contract_no_batida_date.py:465`, `app/core/tests/test_selo_performance.py:432`.

## 13/12 16:42 · sessao e4eefb478af7 · ESPURIA-TELA-RETRATADA-UM-JEITO · construtor · origem=Code

RESUMO: verde | proximo: verificação pelo Code e pelo opus verificador | onde: app/core/tests/test_medida_turno_do_par.py:30

Atualizei somente o histórico e os registros da catraca. A lógica dos testes e da medida ficou intacta. [Histórico](/home/ronald/wt-codex-espuria-tela-retratada-um-jeito-163800/app/core/tests/test_medida_turno_do_par.py:30) · [Registros](/home/ronald/wt-codex-espuria-tela-retratada-um-jeito-163800/app/core/tests/test_medida_turno_do_par.py:131) [nao verificado]

### Medida antes da edição

| Item | Base `bb45bd176` | Cópia |
|---|---:|---:|
| Pareadores / ocorrências | 9 / 9 | 9 / 9 |
| Derivações de dia / ocorrências | 55 / 109 | 54 / 108 |
| A1 / ocorrências | 6 / 6 | 6 / 6 |
| A2 / ocorrências | 15 / 16 | 15 / 16 |
| B1 / ocorrências | 52 / 106 | 51 / 105 |
| B2 / ocorrências | 172 / 261 | 172 / 260 |
| Sítios nomeados | 3 | 3 |
| Funções na composição | 54 | 54 |
| `A2_menos_A1` | 9 | 9 |
| `B2_menos_B1` | 120 | 121 |
| Arquivos medidos | 799 | 800 |

[Instrumento da medida](/home/ronald/wt-codex-espuria-tela-retratada-um-jeito-163800/app/core/medida_turno_do_par.py:335)

- A única saída de B1 foi `contexto_calendario`, pela remoção de `localdate(_b.timestamp)` em `bb45bd176:app/colaboradores/services/calendario.py:378`. A função entrou em `B2_menos_B1` porque ainda calcula a data de `hoje`. No espelho, só mudaram as linhas das ocorrências já medidas. [Delegação](/home/ronald/wt-codex-espuria-tela-retratada-um-jeito-163800/app/colaboradores/services/calendario.py:361) · [Data de hoje](/home/ronald/wt-codex-espuria-tela-retratada-um-jeito-163800/app/colaboradores/services/calendario.py:297) · [Espelho](/home/ronald/wt-codex-espuria-tela-retratada-um-jeito-163800/app/ponto/services/espelho.py:1074)
- O arquivo novo entrou no universo sem acrescentar uma derivação. `retratadas_por_dia` usa os limites de instante para buscar candidatas e conserva as chaves de dia do mapa publicado por `marcacoes_cruas_por_dia`. [Leitor](/home/ronald/wt-codex-espuria-tela-retratada-um-jeito-163800/app/ponto/services/marcacao_exibida.py:16) · [Mapa publicado](/home/ronald/wt-codex-espuria-tela-retratada-um-jeito-163800/app/ponto/turnos.py:3126) [nao verificado]

### Receita sem banco e RED

- **Antes da edição:** 43 testes, 6 falhas, rc 1. O registro ainda exigia 55 derivações e uma ocorrência de `contexto_calendario` em B1. A publicação dos candidatos também divergia. [Catracas](/home/ronald/wt-codex-espuria-tela-retratada-um-jeito-163800/app/core/tests/test_medida_turno_do_par.py:532) · [Candidatos](/home/ronald/wt-codex-espuria-tela-retratada-um-jeito-163800/app/core/tests/test_medida_turno_do_par.py:630) [nao verificado]
- **Depois da edição:** 43 testes passaram em 74,419 s, rc 0. [Receita do cabeçalho](/home/ronald/wt-codex-espuria-tela-retratada-um-jeito-163800/app/core/tests/test_medida_turno_do_par.py:44) [nao verificado]
- **Mutante em memória:** reagrupei as retratadas com `timezone.localdate(_b.timestamp)`. Os três testes existentes selecionados falharam, rc 1. O total subiu de 54 para 55, a ocorrência B1 reapareceu e `contexto_calendario` saiu de `B2_menos_B1`. [Ponto da mutação](/home/ronald/wt-codex-espuria-tela-retratada-um-jeito-163800/app/colaboradores/services/calendario.py:362) [nao verificado]

Selo de `chamados`, suíte integral e certificação [nao verificado]. [nao verificado]

## 13/12 16:37 · sessao bd4dadef9291 · SELOS-DE-HOST-VERMELHOS-NO-MAIN · verificador · origem=Code

RESUMO: bloqueia 3 | fila 2 | proximo: corrigir as referências e incluir os três patches no diff | onde: app/docs/LEIS.md:487

**BLOQUEIA**

1. **Entrega.** Os três arquivos `bin/mutantes_m3/NN.patch` exigidos faltam na cópia e no diff. Os hunks do anexo passaram em `git apply --check` pela entrada padrão. `x_brief.md:34`, `x_brief.md:37`, `x_mutantes.txt:1`
2. **Nascentes.** As 65 resolvem e as sete prescritas conferem. **FOL-07** aponta para a pergunta sobre unidade, mas o caso verifica a rubrica e a data produzidas por `montar_bloco_falta`. **FOL-14** aponta para `registrar`, que arquiva bytes já montados. O caso verifica a emissão pela porta e a vigência decidida por `competencia_entregue`. `bin/gerar_inventario.py:265`, `app/folha/tests/test_inventario_folha.py:221`, `app/folha/export.py:215`, `app/folha/tests/test_inventario_folha.py:437`, `app/folha/models.py:174`, `app/folha/views.py:249`, `app/folha/export.py:668`
3. **Índice.** O diff acrescenta 138 entradas e preserva texto e numeração das leis. `RESOLVER-B3` remete ao próprio corte. Já `CORTE-CADERNO-1330-3-DONO-DO-DIA` declara regra viva no oráculo, enquanto o corte deixa a escolha da autoridade para o brief e o backlog registra que o oráculo carece de chamador de produção. `app/docs/LEIS.md:397`, `app/docs/LEIS.md:487`, `app/docs/LEIS.md:512`, `app/docs/LEIS.md:574`, `app/docs/CORTES.json:2198`, `app/docs/BACKLOG.md:1236`

**FILA**

1. O selo acusa ID ausente, inclusive com ponto, espaço ou parênteses, e ignora citação posterior na entrada. Uma entrada inteira dentro de comentário ainda conta, limitação herdada. A validação do destino da seta saiu pelo recorte do laço. `bin/tests/test_leis_indice.sh:37`, `bin/tests/test_leis_indice.sh:52`, `bin/tests/test_grade_fonte_em_dados.py:738`
2. `nascente` rejeita duplicatas no formato usado pelas tabelas. Reproduzi aceitação com um `id` HTML sem aspas, forma sem produtor nas tabelas lidas. Na leitura herdada de `lei`, gerador e censo também aceitaram uma pergunta duplicada na FILA. `app/folha/tests/_inventario_bateria.py:41`, `app/folha/tests/_inventario_bateria.py:80`, `app/folha/tests/_inventario_bateria.py:131`, `app/docs/FILA.md:64`

**Conferido.** As quatro baterias escrevem `nascente`, gerador e censo compartilham o resolvedor, e o `relato` publica a emissão e os docs. O mapa bate byte a byte com o gerador. Os leitores de produção encontrados usam as chaves de `SEM_JUIZ`. O gerador do mapa renderiza o motivo. O filtro e seus auxiliares saíram. Sobrou `PYTHONDONTWRITEBYTECODE` no selo com imports apenas da biblioteca padrão. `app/ponto/tests/test_inventario_escala.py:254`, `app/ponto/tests/test_inventario_ausencia.py:148`, `app/folha/tests/test_inventario_folha.py:257`, `app/folha/tests/test_inventario_competencia.py:430`, `app/folha/tests/_inventario_c3_mutantes.py:132`, `bin/gerar_inventario.py:277`, `bin/relato.sh:175`, `bin/relato.sh:232`, `app/core/juizes.py:1239`, `app/core/management/commands/gerar_diagrama.py:753`, `bin/gerar_mapa_juizes.py:48`, `bin/tests/test_leis_indice.sh:16`

Os três selos passaram na cópia. Em memória, o mutante 01 deu `OK` indevido, o 02 aceitou a duplicata no gerador e no censo, e o 03 caiu por `âncora ausente` nos dois. Main, banco e produção [nao verificado]. `bin/tests/test_leis_indice.sh:92`, `bin/tests/test_mapa_juizes.sh:66`, `bin/tests/test_inventario_gerador.sh:6`, `bin/tests/test_grade_fonte_em_dados.py:738`, `bin/tests/test_grade_fonte_em_dados.py:993`, `app/folha/tests/_inventario_c3_mutantes.py:132`

## 13/12 16:36 · sessao dcf634f2e754 · LIMPEZA-3-DISCO-1212-1318 · verificador · origem=Code

RESUMO: bloqueia 1 | proximo: corrigir (g) ou obter aval explícito para o falso positivo, registrar e reconferir | onde: x_texto_execucao.txt:10–11

**Bloqueio do construtor.** Ronald autorizou a dispensa “nos dois grupos medidos: os de root e os de login do proprio usuario (conexoes SSH e ajudante de login)”. A troca admite um programa alheio se ele satisfizer o filtro, cujo pai exigido é o `Leader` da sessão. Aceitar esse falso positivo cabe ao Ronald. `git archive` repõe os arquivos em outra árvore, deixando o processo no diretório antigo. A L-004 exige fechar a condição literal. A PARADA 3(c) exige registro e, quando aplicável, reconferência verde com recibo. Registro e recibo [nao verificado]. `x_aval_novo.txt:1`, `x_texto_execucao.txt:10–11`, `app/docs/LEIS.md:62`, `CLAUDE.md:212–226`, `bin/codex_pergunta.sh:860–866`, `bin/retencao_disco.py:314–324`

**Sonda principal.** **51 ROOT, 8 LOGIN pelo filtro proposto** (7 SSH e `sd-pam` 1167), **24 FORA** (6 `MainPID` e 18 Postgres, seis por contêiner), **0 RESTO** nesse cruzamento. Com a prova exigida pelo laço, os oito LOGIN ficam em **RESTO**. Excluídos 181 do núcleo, 8 mortos e 14 desaparecidos. PIDs adicionais de outras sondas, 138341, 4096307, 4056013 e 4056020, ficam em RESTO se vivos e opacos sem completar a prova. Contagem conjunta numa passada [nao verificado]. `x_medida_prova.txt:34`, `x_prova_papel.txt:6–43`, `x_laco_8.md:13–15`, `x_medida_exe.txt:2–13`, `x_prova_pertencimento.txt:34–36`

**Prova do papel.** Fonte mais forte legível pelo usuário [nao verificado]. O leitor da cópia usa `readlink` em `/proc/<pid>/exe`, com `starttime` antes e depois. A medida no UID 1001 deu negado. O ensaio mostra `starttime` preservado após `exec`, e os gestores confirmam a sessão ou o pai. `bin/hook_stop_fila1.py:727–742`, `x_medida_exe.txt:1–13`, `x_prova_papel.txt:2–13`

**Detalhes do diff.** O filtro atribuído aos 309 também inclui chamada aberta com PID vivo. A decomposição [nao verificado]. Hoje o seco lista candidatos e bytes, a igualdade é conferida no apply, e a retenção antecede o push. A lista publicada antes da baixa é compatível com a L-109. Hash da cópia [nao verificado]. `x_texto_execucao.txt:4–7,15`, `bin/retencao_disco.py:225–227,301–324,554–568`, `bin/relato.sh:48–50,260–262`, `app/docs/LEIS.md:137`

## 13/12 16:34 · sessao 78852cef8f8e · LIMPEZA-3-DISCO-1212-1318 · leitura · origem=Code

RESUMO: redesenhar | proximo: substituir (g), registrar no RELATO e reconferir | onde: x_texto_execucao.txt:12

**Decisão.** O quarto `1` no mesmo arquivo aciona a PARADA 3(c). Redesenhar só a identificação de LOGIN. Vetar todo opaco fora de ROOT e FORA é a saída conservadora enquanto faltar prova, mas na sonda isso põe os 7 SSH e o `sd-pam` em RESTO e trava `codex_ws`. O corte A permite a baixa com ROOT e LOGIN identificados e pede `remove > 0`. A L-004 mantém a dispensa dentro desses grupos. Construtor só após registro e, quando exigível, reconferência verde com recibo. `CLAUDE.md:212–226` `app/docs/LEIS.md:62` `x_conferencia_v4.md:1–5` `x_aval_novo.txt:1`

**Risco residual.** Dos três casos, nenhum passa pelo filtro completo da linha 12. Um alheio que imitasse `comm` e título, permanecesse opaco e também satisfizesse UID, pai e cgroup ainda passaria por aquele filtro. Ocorrência [nao verificado]. Se usasse a cópia fora da trilha, poderia perder acesso pelo caminho removido. Pelas guardas, a baixa alcança uma cópia recuperável por `git archive`, de hash sem uso registrado nas últimas 48 h. `x_ensaio_troca.txt:2–5` `x_texto_execucao.txt:12` `bin/retencao_disco.py:6–16,225–235,301–324`

**(g) Texto substituto**

> No seco e antes de cada baixa de `codex_ws`, reconferir também sob o nome temporário. Qualquer uso legível em `argv`, `cwd`, `fd` ou `maps` veta a baixa. Excluir apenas núcleo, mortos e desaparecidos confirmados. Vincular as leituras ao PID e ao início na mesma varredura. `argv` vazio é inconclusivo. `x_texto_execucao.txt:8–11` `bin/retencao_disco.py:293–324`
>
> Entre os opacos vivos, contar em **ROOT** UID efetivo 0 confirmado. Para **LOGIN**, confirmar o UID da limpeza e a identidade do executável atual pelo `/proc/<pid>/exe`, comparada ao binário instalado do papel. Para SSH, confirmar pelo logind o `User`, `Service=sshd`, `Scope` do cgroup e `Leader` igual ao pai direto. Para `sd-pam`, confirmar pai direto igual ao `MainPID` de `user@<uid>.service` e cgroup igual ao `ControlGroup` acrescido de `/init.scope`. Revalidar o executável na reconferência. `x_aval_novo.txt:1` `x_prova_papel.txt:3–13` `x_ensaio_troca.txt:2–5`
>
> Em **FORA**, aceitar só as seis units medidas, com PID igual ao `MainPID` e cgroup igual ao `ControlGroup`, e os Postgres dos três contêineres medidos, com UID 70, `comm=postgres`, ID completo do cgroup igual ao ID do contêiner e PID igual ao `State.Pid` ou filho direto dele. Todo opaco vivo sem classificação confirmada é **RESTO** e veta `codex_ws` na passada. Se surgir na reconferência, veta a baixa em curso e as seguintes. `x_texto_execucao.txt:10–12` `x_prova_papel.txt:14–41`
>
> Mostrar os quatro totais no seco e gravá-los no apply, inclusive zeros com `--quieto`. Aplicar (e) e (f), exigir trilha válida e preservar as guardas de hash recente ou inédito, chamada aberta com PID vivo, worktree registrada e mtime de 48 h. Conferir igualdade integral ao Git antes e depois de renomear. `x_texto_execucao.txt:6–7,11` `bin/retencao_disco.py:152–181,225–235,301–324,640–643`

**Verificador do diff.** Medir na unidade real se a leitura identifica os oito LOGIN, conferir o vínculo por PID e início e testar `exec` com início preservado, os três casos do ensaio e o veto após renomear. Leitura do executável dos oito, recibo, baixa em produção e hash da cópia [nao verificado]. `bin/hasner-relato.service:12–15` `x_prova_papel.txt:3–13` `x_ensaio_troca.txt:2–4`

## 13/12 16:33 · sessao 9586505d6f9c · SAIDA-NOTURNA-NO-DIA-CERTO · verificador · origem=Code

RESUMO: achado | proximo: suite inteira e Opus final | onde: app/chamados/management/commands/vigiar_fio_morto.py:237

**BLOQUEIO — 0 demonstrados.** A c57 altera a medição e a cobertura do selo. A c58 altera a preparação do teste plantado. O caminho alterado do Vigia lê perguntas e publica a medição, sem escrita em batida, folha ou exportação. `app/chamados/services/vigia_fio.py:871` · `app/chamados/management/commands/vigiar_fio_morto.py:134` · `app/chamados/tests/test_contract_leitores_vitalidade.py:369`

### 1. Contrato c57

- **D1 — cumprida.** Saiu apenas a dispensa de `_fechar_disputa_se_quitada` no diff da obra. A função conta `perguntas_vivas_de` e delega a decisão de fechar a `pode_fechar`. `app/chamados/tests/test_contract_leitores_vitalidade.py:116` · `app/chamados/services/materializacao.py:2303`
- **D2 — cumprida.** A consulta exclui `data_hora`, pelo mesmo tipo que dispensa a luz na escrita. `False` e `None` continuam contados para as demais perguntas. A docstring, as chaves e o formato VFM conferem. `app/chamados/services/vigia_fio.py:871` · `app/chamados/models.py:3709` · `app/chamados/management/commands/vigiar_fio_morto.py:236`
- **D3 — cumprida.** A mudança reaproveita o contador e o escritor. O total permanece informativo, fora de `esperado` e das listas de alarme. `app/chamados/services/vigia_fio.py:879` · `app/chamados/management/commands/vigiar_fio_morto.py:87` · `app/chamados/management/commands/vigiar_fio_morto.py:108`
- **D4 — cumprida.** O caso do Vigia usa instante fixo e exige só o PK da pergunta `hora`. O outro injeta uma leitura crua e chama o selo existente. As asserções anteriores seguem no diff. `app/chamados/tests/test_saida_noturna_c45_sem_banco.py:253` · `app/chamados/tests/test_saida_noturna_c45_sem_banco.py:275` · `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:16` · `app/chamados/tests/test_contract_leitores_vitalidade.py:364`
- **D5 — cumprida para os três patches anexados.** `git apply --check` aceitou cada um em leitura apenas. O 03 encontrou o trecho duas linhas abaixo após a c58. A localização física em `logs/` fica [nao verificado]. `x_mutantes.txt:8` · `x_mutantes.txt:20` · `x_mutantes.txt:31` · `app/chamados/tests/test_contract_leitores_vitalidade.py:116`

### 2. Âncoras e produtores

A exclusão tira do VFM os PKs de âncoras antigas e novas. A emissão identificada de `data_hora` é para `ancora_ausente`, que fica fora do mapa de marcos. Sua luz `None` já significava ausência de marco próprio. O contador anterior tampouco conferia se a batida oposta do S148 seguia presente. Um terminal real de `data_hora` com marco próprio ou cuja oposta tenha sido retratada fica [nao verificado]. `app/chamados/services/disputa_emissao.py:1416` · `app/chamados/catalogo/perguntas.py:118` · `app/chamados/juizes.py:1031` · `app/chamados/juizes.py:1055` · `app/chamados/services/vigia_fio.py:879`

A supervisão emite a confirmação e o ramo da âncora tenta registrar a primeira entrada. Antes da obra, `_carimbar_recusa` gravava o S148 por `carimbar_identidade`. Depois, a mesma origem grava por `carimbar`, com dispensa da luz para `data_hora` e as demais guardas da porta. A validação chega à âncora pelo lote geral. O ramo direto é de `hora`. O reparo do passivo chama a mesma unidade de plantio. `app/chamados/services/acoes_disputa.py:185` · `app/chamados/services/materializacao.py:1826` · `app/chamados/services/materializacao.py:1940` · `app/chamados/models.py:3709` · `app/chamados/models.py:3827` · `app/chamados/services/validacao.py:204` · `app/chamados/services/validacao.py:865` · `app/chamados/services/passivo_validado.py:617`

Nenhum substituto para a lista de PKs excluídos apareceu na cópia. A via segue visível no fio como recusa, e a sondagem `medir_passivo_slot_celula` continua listando `data_hora` carimbada. Essa sondagem usa o juiz que aceita a via de identidade, portanto também não audita a permanência da oposta. `app/chamados/services/materializacao.py:960` · `app/chamados/services/materializacao.py:978` · `app/chamados/services/fio.py:362` · `app/chamados/management/commands/medir_passivo_slot_celula.py:107` · `app/chamados/juizes.py:774`

`tipo_resposta` é `CharField` sem `null=True`. O catálogo admite `hora`, `escolha`, `posto_dropdown`, `escala_dropdown` e `data_hora`. As `choices` não impõem uma restrição de valores no banco. Qualquer valor diferente de `data_hora` passa pelo filtro de tipo e ainda precisa satisfazer via, carimbo e luz. Valores fora do catálogo em produção [nao verificado]. `app/chamados/models.py:2963` · `app/chamados/models.py:4287` · `app/chamados/catalogo/respostas.py:19` · `app/chamados/services/vigia_fio.py:879`

### 3. Leitores e textos

O leitor de produção é `vigiar_fio_morto`. Ele imprime totais na frota e no recorte por empresa. Só na frota grava o total em `censo` e o mapa de PKs no JSON. `fio_estado` compara as chaves de `esperado`, e `pipeline_placar` consulta `fio_mudo_alvos` e `nunca_bateu_sem_adesao`. Os demais leitores encontrados são testes. `app/chamados/management/commands/vigiar_fio_morto.py:198` · `app/chamados/management/commands/vigiar_fio_morto.py:236` · `app/chamados/management/commands/vigiar_fio_morto.py:277` · `app/chamados/management/commands/vigiar_fio_morto.py:295` · `app/chamados/management/commands/vigiar_fio_morto.py:312` · `bin/fio_estado.py:122` · `app/core/management/commands/pipeline_placar.py:148` · `app/chamados/tests/test_a27_recusa_com_dono.py:649` · `app/chamados/tests/test_o261_vigia_fio.py:925` · `app/core/tests/test_fio_mudo_placar.py:283`

**FILA — texto.** A obra introduziu o rótulo “estoque antigo” antes da c57. Ele permanece na saída de produção e nos testes, embora a consulta tenha filtro de tipo e nenhum corte de idade. O cartório pode relavrar a luz depois de um carimbo, e a porta de desfazer exclui vias de identidade. O comentário herdado do catálogo também segue dizendo que colisão encerra, embora a guarda atual possa recusá-la. O efeito demonstrado é de descrição e medição, sem escrita de dinheiro, alteração de exportada ou corrupção de dado de domínio. `app/chamados/management/commands/vigiar_fio_morto.py:237` · `app/core/tests/test_fio_mudo_placar.py:287` · `app/chamados/services/vigia_fio.py:879` · `app/ponto/services/cartorio.py:2183` · `app/chamados/services/relavra_via.py:181` · `app/chamados/catalogo/recusa.py:28` · `app/chamados/models.py:3712`

### 4. Cobertura do selo

O scanner percorre a função inteira e atribui cada ocorrência ao escopo mais interno. O teste troca uma linha em memória, exige que a troca aconteça e executa o selo real com `os.walk` e `open` simulados. A exceção precisa identificar arquivo, função, linha e campo. `app/chamados/tests/test_contract_leitores_vitalidade.py:315` · `app/chamados/tests/test_contract_leitores_vitalidade.py:334` · `app/chamados/tests/test_contract_leitores_vitalidade.py:369`

**FILA — limite herdado do selo.** A cobertura depende da forma da expressão. Por exemplo, `if not p.materializada_em` escapa aos padrões AST atuais. A função examinada usa `perguntas_vivas_de`. A lacuna é de teste, sem produtor de dado, escrita monetária, alteração de exportada ou corrupção silenciosa demonstrados. `app/chamados/tests/test_contract_leitores_vitalidade.py:350` · `app/chamados/services/materializacao.py:2304`

### 5. Junção com a main

Houve interação de instrumentação. O O20, com teto zero, passou a acusar o `arquivo.read()` auxiliar da c57. A c58 usa `codigo_de` para preparar a injeção e preserva o `ast.parse` do selo real. O efeito está nos testes, sem caminho novo de produção. A cópia veio sem metadados Git. A ancestralidade e o diff integral contra `2a8c89fd` ficam [nao verificado]. `app/core/tests/test_o20_contrato_julga_codigo.py:176` · `app/core/tests/test_o20_contrato_julga_codigo.py:188` · `app/chamados/tests/test_contract_leitores_vitalidade.py:347` · `app/chamados/tests/test_contract_leitores_vitalidade.py:372`

### 6. RED na base e mutantes

| Caso | Falha esperada pelo código |
|---|---|
| Base, Vigia e mutante 01 | Entram os PKs `[1, 2]`, total `2`, quando o caso exige `[2]`, total `1`. `app/chamados/tests/test_saida_noturna_c45_sem_banco.py:288` · `x_mutantes.txt:8` |
| Base, selo e mutante 03 | A dispensa absorve a leitura plantada. O caso falha com `AssertionError not raised`. `app/chamados/tests/test_contract_leitores_vitalidade.py:365` · `app/chamados/tests/test_contract_leitores_vitalidade.py:381` · `x_mutantes.txt:31` |
| Mutante 02 | Some o marco com luz `None`. O código aponta três asserções atingidas, duas em memória e uma no caso ORM de luz indeterminada. `app/chamados/tests/test_saida_noturna_c45_sem_banco.py:273` · `app/chamados/tests/test_saida_noturna_c45_sem_banco.py:288` · `app/chamados/tests/test_a27_recusa_com_dono.py:651` · `x_mutantes.txt:20` |

O anexo registra 945 testes verdes na candidata e **1, 3 e 1** falhas nos mutantes. As contagens batem com a leitura acima. As asserções efetivamente atingidas nas execuções, a suíte inteira e os efeitos em produção ficam [nao verificado]. `x_red_c58.txt:2` · `x_red_c58.txt:3` · `x_red_c58.txt:4` · `x_red_c58.txt:5` [nao verificado]

## 13/12 16:31 · sessao 445f31bfa3e0 · PAR-PELO-TURNO · leitura · origem=Code

RESUMO: vermelho | proximo: conferir o v5.2 e resolver os bloqueios antes de abrir construtor | onde: app/ponto/calculador/regras.py:724

Li **161 vermelhos**, em **75 grupos de traceback**. O anexo recebido fecha com **79 erros + 82 falhas**, traz os 161 blocos e chega ao marcador `FIM DO DADO`. Chegou inteiro para a triagem. Alguns diffs internos e a saída do mypy vieram abreviados. A cópia não tem metadados Git, então `git show 07659dc8a:<arquivo>` falhou. O SHA da árvore efetivamente rodada, o isolamento da execução e a comparação com a base ficam **[nao verificado]**. [x_vermelhos_c32.txt:1–2, app/core/tests/test_contract_mypy.py:23–26]

## Causas e destino

**Critério aplicado.** **Bloqueia** por “bug provado no caminho da fatia” quando a porta de produção reproduz o defeito, por “entrega obrigatoria ou PRONTO da fatia nao cumprido” nos selos obrigatórios, ou por “duvida = bloqueia” quando a origem, o alcance ou a regra decisiva seguem incertos. **Fila** quando a reprodução é “so em memoria sem produtor nas portas de producao”, quando o achado é “fora do marco” ou quando se aplica o aval específico da sombra. **DP** quando o dia fica sem resposta determinística, com motivo, batidas e escala, pela lista existente. A classificação por causa abaixo mantém a exigência global de **inteira verde** para o pouso. [x_emenda_v3.txt:1, x_aval.txt:1, CLAUDE.md:158–172, app/docs/LEIS.md:124]

### 1. Base e pausa da base enviadas separadamente — 49

**`ValueError`, `app/ponto/calculador/regras.py:724`. Testes com chamada antiga ou incompleta. Fila da sombra.** Os 49 enviam `minutos_base_da_he` com `pausa_base_da_he_min=None`. O contrato da função exige os dois valores juntos, a partir do mesmo recorte, ou ambos ausentes, caso em que usa o trabalhado e a pausa do dia. A alimentação da sombra passa o par de argumentos junto. A guarda interrompe cada teste antes da asserção sobre HE, noturno, pontualidade ou indenização. O valor dessas rubricas nesses 49 casos fica **[nao verificado]** pelo resultado da rodada. [app/ponto/calculador/regras.py:684–726, app/ponto/calculador/alimentacao.py:599–604, x_aval.txt:1]

Todos abaixo estão em `app/ponto/tests/`. As variantes entre parênteses são blocos distintos da suíte. [x_vermelhos_c32.txt:6–55] [nao verificado]

- **2**, `test_bob_b2_abono_feriado_guarda.py:227–236` — `test_MORDE_folga_feriado_sai_em_HE100_feriado_e_nao_em_folga`, `test_folga_comum_segue_folga`.
- **19**, `test_s5b_regra_pontualidade.py:209–562` — `test_MORDE_com_pares_a_noturna_SAI`, `test_MORDE_dia_sem_trabalho_tambem_declara_a_causa_DA_CHAMADA`, `test_MORDE_pontualidade_sem_dia_se_DECLARA_em_vez_de_chutar`, `test_MORDE_sem_marcos_o_atraso_NAO_sai_zero_sai_DECLARADO`, `test_MORDE_a_FAIXA_de_100_por_excedente_tambem_sai`, `test_MORDE_no_do_dia_a_dobra_SUBSTITUI_a_HE50_e_nao_soma`, `test_MORDE_sem_o_calendario_a_HE100_sai_DECLARADA`, `test_MORDE_HE_e_pontualidade_NAO_viajam_com_a_folga`, `test_MORDE_nenhuma_rubrica_sai_CALADA_do_ramo_da_folga`, `test_MORDE_o_NOTURNO_viaja_com_a_folga`, `test_MORDE_sem_escala_certa_a_hora_NAO_SOME`, `test_MORDE_sem_saber_da_escala_a_folga_sai_DECLARADA`, `test_RED_intermitente_no_do_dia_SEGUE_como_trabalho_comum`, `test_MORDE_a_classe_que_JULGA_segue_cobrando` (`Motor12x36ComEscala`, `MotorComercial`), `test_MORDE_classe_DESCONHECIDA_nao_e_absolvida_em_silencio`, `test_MORDE_sem_classe_o_comportamento_e_o_de_antes`, `test_RED_as_tres_classes_NAO_cobram_nem_com_o_dado_na_mao` (`Motor12x36`, `MotorIntermitente`).
- **4**, `test_s5b_split_noturno_tem_um_dono.py:196–299` — `test_MORDE_com_as_PONTAS_o_split_SAI_e_a_conta_e_a_do_motor`, `test_MORDE_feriado_em_dobra_x_excedente_dao_METADES_DIFERENTES`, `test_MORDE_sem_as_PONTAS_o_split_CALA_em_vez_de_sair_zero`, `test_MORDE_sem_calendario_a_metade_CALA_junto_com_o_todo`.
- **6**, `test_v3_dobra_sem_noturna.py:57–120` — `test_MORDE_a_dobra_muda_a_HE_e_NUNCA_o_noturno`, `test_MORDE_com_excedente_a_dobra_SEGUE_substituindo_a_HE50`, `test_RED_a_HE100_da_dobra_na_janela_e_HE100_NOTURNA`, `test_RED_a_pontualidade_do_dia_que_dobra_nao_sai_ZERO_afirmado`, `test_RED_a_saida_antecipada_do_dia_que_dobra_nao_sai_ZERO_afirmado`, `test_RED_feriado_em_dobra_PAGA_o_adicional_noturno`.
- **6**, `test_v3_parei_p5_parte_menor_que_todo.py:61–82,400–407` — `test_P5_HE50_noturna_pela_regra`, `test_P5_PROPRIEDADE_parte_nao_passa_do_todo`, `test_P5_noturnas_pela_regra`, `test_MORDE_HE50_noturna`, `test_MORDE_noturnas`, `test_MORDE_parte_nao_passa_do_todo`.
- **10**, `test_feriado_um_juiz.py:787–842,1179,1239` — `test_12x36_avulso_preserva_ft_mesmo_com_clausula_de_dobra`, `test_oraculo_projeta_a_mesma_particao_no_dia`, `test_RED_6x1_feriado_sem_escala_certa`, `test_RED_dia_normal_conserva_regra_com_calendario_injetado`, `test_RED_noturno_promovido`, `test_controle_12x36`, `test_controle_calendario_injetado_vazio`, `test_controle_folga_comum_sem_escala_certa`, `test_controle_intermitente`, `test_controle_vespera_cruza_feriado`.
- **2**, `test_par_pelo_turno_p27.py:52–58` — `test_avulso_comum_e_folga_so_afirmam_a_indenizacao_publicada` (`dia_de_trabalho=True/False`).

### 2. Leitores deixaram de transportar a publicação de HE por par — 37

**`AssertionError`. Regressão de transporte em produção e na sombra. Bloqueia pelo caminho de produção provado.** O motor publica `pendencias_do_par` e `avisos_he_do_par` com identidade do par e, quando há marco, o instante. O espelho ainda lê `dias_sem_previsto_fora_da_janela` e remonta as demais pontas pela grade e pelo relato. A Gestão lê `he_fora_da_janela` desse espelho e só inclui o dia se houver pontas. Isso explica dias que somem do retrato, a perda da identidade, a perda da segunda ocorrência no mesmo horário e a recomposição de 300 minutos onde o teste cobra 240 líquidos. A L-097 manda transportar os minutos pendentes e a decisão pertinente. A testemunha lê a autoridade, conforme LEI-AKITA 2. [app/ponto/motor_calculo_v2.py:2152–2178, app/ponto/janela_he.py:197–207, app/ponto/services/espelho.py:429–435,729–755, app/ponto/services/he_pendente_lavrado.py:74–107, app/docs/LEIS.md:117, CLAUDE.md:14–16]

- **10**, `app/ponto/tests/test_dstl1_espelho_le_a_decisao_de_he.py:111,123,152,162,177,184,192,203,222` — `test_premissa_o_dia_tem_a_pendencia_sem_decisao`, `test_RED_recusa_vigente_o_montador_diz_HE_recusada`, `test_RED_tela_do_admin_diz_HE_recusada_e_nao_sem_decisao_nas_DUAS_cascas`, `test_RED_admin_com_autorizar_he_ve_o_link_para_a_competencia_do_juiz`, `test_MORDE_o_colaborador_nao_ve_o_link_mesmo_com_a_permissao`, `test_MORDE_admin_sem_autorizar_he_nao_ve_o_link`, `test_MORDE_dia_recusado_tem_o_rotulo_e_nao_o_link`, `test_RED_o_tooltip_do_cracha_nao_afirma_sem_decisao_no_dia_recusado`, `test_MORDE_o_papel_sem_decisao_diz_sem_decisao`, `test_RED_o_papel_diz_a_MESMA_palavra_do_espelho_no_dia_recusado`. A premissa comum é a ponta de **330 min** chegar ao espelho.
- **6**, `app/ponto/tests/test_feriado_um_juiz_porta.py:1507` — `test_RED_l097_c5_lavrador_publica_as_pontas_depois_da_revogacao`, `test_RED_l097_c5_revogar_pela_porta_relavra_mensal_dia_pago_e_gestao`, `test_RED_l097_c6_dry_run_projeta_o_mesmo_retrato_do_feriado`, `test_RED_l097_c6_falha_em_dia_pago_desfaz_revogacao_e_permite_repetir`, `test_RED_l097_c6_falha_no_retrato_desfaz_tambem_a_folha_e_permite_repetir`, `test_RED_l097_c6_relavra_parcial_conserva_a_data_da_foto_completa`. Todos param na mesma preparação: os **240 min** existem no motor e o retrato projeta **0 dias**. Revogação, rollback e relavra posteriores ficam **[nao verificado]** nesses blocos. [app/ponto/tests/test_feriado_um_juiz_porta.py:1499–1508]
- **2**, `app/ponto/tests/test_feriado_um_juiz_porta.py:1293` — `test_c11_12x36_em_feriado_publica_240_na_gestao_conforme_decisao_vigente` (`recusa_revogada=False/True`). Nos dois blocos o motor já publicou **240 min** antes de a Gestão devolver zero dias. [app/ponto/tests/test_feriado_um_juiz_porta.py:1288–1294]
- **9**, `app/ponto/tests/test_feriado_um_juiz_porta.py:777,934,1018,1189,1243,1270,1440,1486,1973` — `test_c9_feriado_em_folga_passa_pela_consulta_e_chega_a_gestao` (`recusado=True`), `test_partido_leva_os_11_minutos_do_par_depois_do_marco_a_gestao`, `test_c9_pausa_na_cauda_da_gestao_ate_as_lavras_e_o_txt`, `test_espelho_e_gestao_preservam_as_duas_pendencias_do_dia`, `test_leitores_conservam_a_saida_comum_que_repete_o_horario_da_saida_c9`, `test_RED_motor_e_espelho_publicam_os_60_da_saida_posicional`, `test_RED_l097_c4_foto_menor_bloqueia_o_calculado_e_aparece_na_gestao_he`, `test_RED_l097_c5_falha_em_vigentes_retem_e_consulta_vazia_12x36_publica_240`, `test_RED_c2_pendencia_some_so_do_feriado_liberado_no_motor_e_no_espelho`.
- **3** — `test_RED_o_espelho_mostra_a_pendencia_do_dia`, `test_RED_o_espelho_le_cada_ponta_publicada_sem_rejulgar_o_dia`, `test_caso4b_leitores_publicam_os_mesmos_90_minutos`. Cobram, respectivamente, **330 min** com identidade, as **três ocorrências publicadas** e os **90 min** do segundo par. [app/ponto/tests/test_he100_dia_sem_previsto.py:125, app/ponto/tests/test_feriado_l097_c11.py:343, app/ponto/tests/test_bob_dia_pago_se_contradiz.py:226]
- **4**, `app/ponto/tests/test_bateria_bo0611_05_ferias_desligado.py:166,247,676,743,752` — `test_F1s_situacao_ferias_barrada_pela_api_e_o_efeito_de_tirar_a_barreira` e `test_F2s_situacao_ferias_em_folga_barrada_pela_api_e_o_efeito_de_tirar_a_barreira`, cada um em `CoreJanelaLigadaTest` e `UiJanelaLigadaTest`. O dif mostrado é a pendência vazia no espelho. Os gabaritos são **120 min** depois do marco no F1s e **600 min** com `sentido='dia'` no F2s.
- **3 só da sombra**, com a mesma publicação antiga como entrada — `test_MORDE_dia_bloqueado_e_visitado_com_zero`, `test_MORDE_par_bloqueado_nao_conta_como_invertido`, `test_RED_c2_oraculo_le_o_mesmo_par_por_segmento`. A sombra procura a lista antiga para visitar o dia bloqueado e contar o bloqueio. O contrato desses testes é visitar o dia com zero pago e contar **1** bloqueio. Esses três seguem **fila** pelo aval da sombra. [app/ponto/calculador/alimentacao.py:88–89,133–141,533–545, app/ponto/tests/test_he100_dia_sem_previsto.py:321,337, app/ponto/tests/test_feriado_um_juiz_porta.py:1986, x_aval.txt:1]

### Outras causas com mais de um bloco

Na tabela, `p/` abrevia `app/ponto/` e `f/` abrevia `app/folha/`. Nas asserções e nas falhas de chamada, a referência do teste é o quadro do traceback. A origem de produção aparece quando o código permite localizá-la. [x_vermelhos_c32.txt:4] [nao verificado]

| Blocos | Exceção, origem e testes | Regra e destino | [nao verificado]
|---:|---|---|
| **6** | **`KeyError('minutos_base_da_he')`**, `p/tests/test_ramo2b_c2_base_da_he.py:522`. `test_RED_pausa_que_cruza_o_marco_abate_so_a_parte_da_base` e `test_RED_pausa_que_cruza_o_marco_com_previsto_zero_preserva_a_base_bruta` (`Motor12x36`, `MotorComercial` em cada), `test_a_pausa_que_comeca_ou_termina_no_marco_fica_do_lado_certo` (`07:00–07:20`, `06:40–07:00`). | Transporte antigo da sombra. A base é entrada pareada com a pausa da base. O `detalhe` acessado pelo teste não publica essa chave. A regra do recorte permanece em L-097(b). **Fila** pelo aval da sombra. [p/calculador/regras.py:716–726,767–770, p/calculador/alimentacao.py:599–604, app/docs/LEIS.md:117, x_aval.txt:1] |
| **6** | **`AssertionError`**, releitura em `p/calculador/periodo.py:861–888`. `test_v3_A6_e_A6b_a_base_retida_conserva_o_trabalho_e_veta_he` e `test_v3_A_a_resposta_da_lei_caso_a_caso` (A6 e A6b em cada), `test_releitura_conserva_a_geometria_e_a_he_retida_do_c9`, `test_releitura_he_comum_ignora_a_intra_do_c9_retido`. Quadros em `p/tests/test_o280_bateria_da_lei.py:1275`, `p/tests/test_par_pelo_turno_p5.py:103`, `p/tests/test_par_pelo_turno_p6.py:48`. | Regressão da releitura da sombra. Ela volta a calcular excesso sobre a base e a gravá-lo no período portador. A6/A6b conservam **1.020/840 min de trabalho** e têm **zero HE automática**. P6 conserva os **60 min** da HE comum e **zero** no C9 retido. **Fila** pelo aval da sombra. [app/docs/PROMPTS.md:2852,3667, p/calculador/periodo.py:861–888, x_aval.txt:1] |
| **5** | **`TypeError`**, `p/calculador/regras.py:177`. `test_motor_e_calculador_ancoram_a_volta_noturna_no_dia_julgado` (`03:10`, `03:11`, `02:30`, `00:00`) e `test_RED_col81_25_09_atraso_real_de_2_61_h`. Quadros em `p/tests/test_o271_pontualidade_no_comercial.py:234` e `p/tests/test_s5b_regra_pontualidade.py:38`. | Assinatura antiga, com `cadastro_x_realidade` rejeitado. A assinatura atual recebe `intervalo_marcos`, `ausencia_inteira` e `parciais` entre os argumentos nomeados. L-084 segue julgando contra o dia declarado. O número da pontualidade nesses blocos é **[nao verificado]**. **Fila** da sombra. [p/calculador/regras.py:177, app/docs/LEIS.md:118, x_aval.txt:1] |
| **5** | **`TypeError`**, `p/calculador/regras.py:684–694`. `test_parcial_abate_atraso_com_cauda_pendente_e_base_da_he_recortada` (`sem_parcial`, `com_parcial`, `com_parcial_e_feriado_em_dobra`), `test_MORDE_com_marcos_o_atraso_SAI_e_com_o_numero_da_mao`, `test_MORDE_nenhuma_rubrica_sai_CALADA_do_ramo_NORMAL`. Quadros em `p/tests/test_ramo2b_c2h_saida.py:198` e `p/tests/test_s5b_regra_pontualidade.py:219,449`. | Assinatura incompatível, com `intra_publicada` rejeitado. A L-095 dá à lavra a autoridade sobre o valor publicado. O número que cada chamada esperava conferir fica **[nao verificado]** nessa execução. **Fila** da sombra. [p/calculador/regras.py:684–694, app/docs/LEIS.md:115, x_aval.txt:1] |
| **4** | **`AssertionError`**, `p/tests/test_bateria_bo0611_05_ferias_desligado.py:668`. `test_F1_ferias_em_dia_de_trabalho_com_celula` e `test_F2_ferias_em_dia_de_folga`, em `CoreJanelaLigadaTest` e `UiJanelaLigadaTest`. | **Causa desconhecida. Bloqueia por dúvida.** A igualdade abrange porta, admin e apuração. O anexo termina antes de mostrar o campo divergente. A L-095 exige que os leitores preservem o valor lavrado. Qual campo divergiu, e se a causa coincide com a dos quatro casos barrados, fica **[nao verificado]**. [p/tests/test_bateria_bo0611_05_ferias_desligado.py:666–677, app/docs/LEIS.md:115, x_emenda_v3.txt:1] |
| **4** | **`KeyError('periodos_por_dia')`**, `p/calculador/alimentacao.py:55–79,322–334`. `test_releitura_e_alimentacao_seguem_desconto_do_motor` (`fim=00:00/07:00`), `test_RED_pausa_na_cauda_com_declarado_60_HE_0_intra_60_no_oraculo`, `test_semanal_preserva_demais_rubricas_campos_do_motor_e_insumos`. Quadros em `p/tests/test_ramo2b_c2u_escopo.py:55`, `p/tests/test_ramo2b_c2_base_da_he.py:341`, `p/tests/test_motor_partido_dia_do_turno.py:221`. | Transporte antigo da sombra. A saída contém `pares_por_dia` e segmentos da base. Os períodos são lidos do resultado do motor. As asserções de negócio posteriores ficam **[nao verificado]**. **Fila** da sombra. [p/calculador/alimentacao.py:42–79,322–334, x_aval.txt:1] |
| **4** | **`AssertionError`**, `p/calculador/regras.py:851–873`. `test_motor_publica_desconto_e_indeniza_nas_duas_flags` (`oraculo`, `12x36/comercial`, `fim=22:00`, `flag=False/True`), quadro em `p/tests/test_par_pelo_turno_p18.py:114`. | A sombra calcula o suprimido e lança **0,5 h** onde o caso retido exige **0 h**. Os quatro blocos são da versão `oraculo`. O corte escrito veda HE automática e indenização produzida pelo próprio veto. **Fila** da sombra. [p/tests/test_par_pelo_turno_p18.py:90–115, app/docs/PROMPTS.md:3667, x_aval.txt:1] |
| **3** | **`AssertionError`**, `p/calculador/periodo.py:760–784,861–865`. `test_releitura_preserva_o_desconto_e_a_indenizacao_publicados` (`indenizada=0/30`) e `test_supressao_sem_indenizacao_nao_altera_limite_da_he`. Quadros em `p/tests/test_par_pelo_turno_p18.py:78` e `p/tests/test_par_pelo_turno_he_c10.py:129`. | A releitura sobrescreve a indenização publicada com **60 min** e usa esse valor no limite de HE. Os casos exigem conservar **0/30 min**, e no c10 conservar **60 de HE50 e 0 de indenização**. L-031 e L-095. **Fila** da releitura. [app/docs/LEIS.md:79,115, p/calculador/periodo.py:760–784,861–865, x_aval.txt:1] |
| **3** | **`folha.porta_export.EmissaoTxtRecusada`**, `f/porta_export.py:389–392`, via `f/models.py:179`. `test_RED_5a_entregue_fora_da_guarda_lista_mudancas_e_conserva_txt`, `test_RED_6_calendario_151_em_01_11_pelas_duas_vias_e_k6` (`/escala/plano-folgas/aplicar/`, `entregue=True`), `test_col476_txt_vigente_aparece_na_previa_do_dia_anterior`. | Transporte do teste com preparação antiga. A emissão direta de 11/2026 requer medição vigente e devolveu **sem conferência de hoje**. O bloqueio é a resposta prevista. **Bloqueia pelo PRONTO da prova de emissão e guarda da exportada**. Os três blocos param na preparação, antes de exercitar o comportamento que dão nome. [f/porta_export.py:385–392,904–917,1030, app/docs/LEIS.md:117, x_emenda_v3.txt:1] |
| **2** | **`KeyError` da data `2026-11-05`**, `p/tests/test_ramo2b_c2_base_da_he.py:827`. `test_PROPRIEDADE_dia_sem_cauda_ponta_e_o_efetivo`, `test_RED_ponta_da_he_e_o_marco_no_turno_que_cruza`. | A alimentação só insere a data em `he_pontas_por_dia` depois de ler dia julgado e pontas efetivas carimbadas. Qual condição faltou nos dois casos é **[nao verificado]**. O contrato distingue lista vazia medida de ausência. **Causa desconhecida, fila da sombra**. [p/calculador/alimentacao.py:90–123, x_aval.txt:1] |
| **2** | **`AssertionError`**, `p/calculador/alimentacao.py:169–175,599–604`. `test_grade_de_pausas_dentro_do_par` (`Motor12x36`, `MotorComercial`, `sem_cauda`), quadro em `p/tests/test_ramo2b_c2h_saida.py:141`. | A sombra trata qualquer `saida_da_base_da_he` preenchida como cauda. O motor passou a publicar a saída da base também para par fechado sem cauda. A sombra mandou **700 min** onde seu contrato de entrada antigo deixava o par de argumentos em `None` e usava o trabalhado. **Fila** da sombra. [p/motor_calculo_v2.py:2144–2150, p/tests/test_ramo2b_c2h_saida.py:125–144, x_aval.txt:1] |
| **2** | **`KeyError('identidade_batida')`**, `p/services/cartorio.py:746–765`. `test_RED_c11_B1_a_grade_entrega_uma_coluna_por_ocorrencia_ao_cartorio` (`singular` e `por_turno`, `07:14`), quadro em `p/tests/test_atela_pergunta_sem_par.py:286`. | O serializador de lâmpadas copia hora, luz e tipo, e omite a identidade. O teste exige `['pk', 4]` na ocorrência. LEI-AKITA 2 exige transportar o fato da fonte. **Bloqueia por dúvida** sobre a ata gravada. O teste monta a ata com dependências substituídas e não prova uma gravação. [p/tests/test_atela_pergunta_sem_par.py:252–286, p/services/cartorio.py:746–778, CLAUDE.md:14–16, x_emenda_v3.txt:1] |
| **2** | **`AssertionError`**, transporte de DNA no carregador `p/turnos.py:3413–3417` e em `app/escala/utils.py:85–109`. `test_celula_sem_bordas_chega_ao_motor_e_ao_carregador_do_turno` (`porta='lista'`, célula em 20/11 e 21/11), quadro em `p/tests/test_par_pelo_turno_p17.py:82`. | O mapa omite a célula cujo DNA não tem marcos. Os dois blocos invertem o carimbo C9 que o teste espera, e os subcasos `motor` e `mensal` não constam dos vermelhos. A célula do dia é soberana pela L-020. **Bloqueia**, pelo leitor da fatia com resultado contrário à regra. A origem mais estreita da inversão de cada subcaso é **[nao verificado]**. [p/tests/test_par_pelo_turno_p17.py:49–84, app/docs/LEIS.md:71, x_emenda_v3.txt:1] |
| **2** | **`AssertionError`**, `p/tests/test_col129_teto_vira_lista.py:213,220`. `test_MORDE_vinculo_que_cobre_o_dia_e_turno_aberto_dono_BATIDA`, `test_MORDE_dono_BATIDA_so_a_regularizacao`. | A lista retorna `ESTRUTURA` onde o teste pressupõe uma saída órfã real e cobra `BATIDA`. O dono decide a porta e a L-099 manda BATIDA à lista. A causa da classificação nessa lavra de teste é **desconhecida**. **Bloqueia por dúvida**. Atribuir estes casos ao DP exigiria confirmar o fato que torna o dono BATIDA. [p/tests/test_col129_teto_vira_lista.py:200–224, app/escala/services/cadastro_realidade.py:813–825, app/docs/LEIS.md:124, x_emenda_v3.txt:1] |
| **2** | **`ValueError` e `StopIteration`**, `f/tests/test_porta_do_export.py:616` e `p/tests/test_razao_sobra_c6_txt_sem_banc

[truncado em 20000 de 36775 caracteres]

_3048 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
