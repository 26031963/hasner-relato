# CODEX-ESTADO

> Ultima resposta processada: **18/12/2026 10:27** · publicado em **18/12/2026 10:31** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 18/12 10:27 · sessao b41d273ebd15 · NOTURNO-NAO-APURADO · leitura · origem=Code

RESUMO: achado | proximo: conciliar as 128 linhas e confirmar motor, CCT e rubrica antes do lançamento | onde: x_1_sonda.csv:2-129

## 1. Rubrica e unidade

**Rubrica 25 — adicional noturno (`0025` no TXT).** O campo exportado é `FechamentoMensal.horas_noturnas`, em horas legais decimais, com precisão de centésimos de hora. `app/folha/export.py:34-44,447-461`.

O caminho do cálculo é:

| Etapa | Campo ou operação | Onde |
|---|---|---|
| Motor | Desconta pausas julgadas e calcula `minutos_noturnos_legais` | `app/ponto/motor_calculo_v2.py:1089-1125` |
| Resultado mensal | Soma minutos legais, inclusive de folgas, e divide por 60 | `app/ponto/motor_calculo_v2.py:324-342` |
| Fechamento | Arredonda `horas_noturnas` para duas casas | `app/ponto/services/fechamento.py:1188` |
| Exportação | Emite `adicional_noturno` | `app/folha/export.py:461` |
| TXT | Multiplica as horas decimais por 100 | `app/folha/export.py:42` |

A coluna `delta_min_legal` da sonda contém a mesma grandeza antes da conversão em horas e do arredondamento mensal. `x_2_roteiro.txt:176-181`.

**Conversão para minutos de relógio**

- Hora reduzida de 52min30s: `delta_min_legal × 7/8`.
- CCT que afasta a redução no 12x36: `delta_min_legal × 1`.

`app/ponto/motor_calculo_v2.py:1112`, `app/core/regua_cct.py:129-151,458-472`.

Por exemplo, 420 minutos legais correspondem a 7h00 legais e, com redução, a 6h07min30s de relógio. `app/ponto/motor_calculo_v2.py:1112`.

O código da rubrica admite configuração por empresa, prevalecendo sobre a global. A régua CCT pode variar conforme regime e praça do posto. Os cadastros efetivos de cada colaborador estão [nao verificado]. `app/folha/export.py:1154-1161`, `app/core/regua_cct.py:329-375`.

## 2. Folga trabalhada

O aval 1505 determina o pagamento do adicional noturno mesmo com HE recusada ou pendente. A lista desta obra deve conter exclusivamente a diferença da rubrica 25. `app/docs/PROMPTS.md:3969`, `x_3_avais.txt:1,9`.

- **HE:** a folga comum autorizada alimenta `horas_folga_trabalhada`, correspondente à rubrica 200 (100%). Continua sujeita à decisão de HE. `app/ponto/motor_calculo_v2.py:1624-1626`, `app/folha/export.py:458-460`.
- **DSR:** o Domínio calcula o reflexo sobre HE e adicional noturno a partir dessas rubricas. O TXT não emite evento próprio de DSR. `app/folha/export.py:467-474`.
- **Intrajornada:** existe previsão de indenização quando suprimida em folga trabalhada. A existência e o valor dessa diferença nas 22 jornadas estão [nao verificado]. `app/docs/PROMPTS.md:299`.

**Existe risco de duplicidade.** Uma autorização posterior pode liberar o par inteiro e recalcular seu adicional noturno. O DP deve conciliar a rubrica 25 recalculada com o complemento manual já lançado. A rubrica 200 remunera componente distinto. `app/ponto/motor_calculo_v2.py:324-342,1624-1626`, `app/ponto/portas/he.py:231-250`, `app/docs/LEIS.md:160-161`.

## 3. Exclusões D+1

| Colaborador | Jornada | Entrada excluída | Destino |
|---|---|---|---|
| col516 | 23/10 | 01h00 | Fora da lista desta obra |
| col727 | 11/11 | 01h00 | Fora da lista desta obra |

`x_1_sonda.csv:66,77`, `x_2_roteiro.txt:21-25,157-158`.

A medida anterior encontrou os pares atribuídos a D+1 pelo motor e a D pela sonda. O aval 1505 proíbe intervir nesses pares e atribui expressamente o caso à **MOTOR-LE-O-TURNO**, responsável pela atribuição do dia da jornada conforme L-085. `x_4_julga_dif.md:12`, `x_3_avais.txt:1`, `app/docs/LEIS.md:119`, `app/docs/BACKLOG.md:2538`.

O valor devido permanece [nao verificado]. Existe ainda col37 no mapa de exclusões, sem linha correspondente em x_1. O motivo dessa ausência está [nao verificado]. `x_2_roteiro.txt:24`, `x_1_sonda.csv:2-129`.

## 4. Pares abertos e repetidos

**Destino admin confirmado para os 13 casos**, conforme aval 1025 e L-099. O dono BATIDA aplica-se quando a causa está nas marcações reais. `x_3_avais.txt:10`, `app/docs/LEIS.md:124`.

| Caso | Correção pelo admin |
|---|---|
| 12 pares abertos | Conferir as marcações reais, recuperar a saída faltante com justificativa ou regularizar a marca órfã correspondente. |
| col200, 30/10, par repetido/sobreposto | Conferir ambos os pares e retratar a marca excedente se comprovadamente espúria. |

`app/ponto/services/regularizacao.py:19-34,50-96`, `app/ponto/services/retratar_humano.py:159-194`.

As 12 jornadas abertas são col81, col130, col137, col334, col502, col515, col789, col829 (duas datas), col903, col932 e col934. `x_1_sonda.csv:2,4,5,20,64,65,78-80,87,109-110`.

**Ressalva sobre col200:** a medida anterior encontrou duas cópias do mesmo período na mesma fatia. Se a duplicação tiver sido produzida pelo motor, o dono será ESTRUTURA pela L-099. A origem concreta da repetição está [nao verificado]. `x_4_julga_dif.md:15`, `app/ponto/calculador/periodo.py:720-746`, `app/docs/LEIS.md:124`.

## 5. Alcance do aval 1915

A contagem de x_5 confirma as 91 jornadas classificadas como cruzando a meia-noite, em nove colaboradores. O total calculado em x_1 é 862,625023 minutos legais, compatível com os 862,62 publicados em x_5. `x_1_sonda.csv:2-129`, `x_5_cruza.txt:3-7`. [nao verificado]

**O alcance por tipo de motor ainda precisa ser confirmado.** A sonda intercepta também `MotorTurnoPartido`. O anexo x_5 informa horários e quantidades, sem identificar a classe de motor utilizada. A fábrica distingue jornada partida pela geometria dos intervalos. `x_2_roteiro.txt:87`, `app/ponto/motor_calculo_v2.py:3959-3994`, `app/escala/servico_jornada.py:130-164`.

Assim, nenhuma linha positiva está comprovadamente fora do alcance por turno não cruzado ou Partido. A confirmação individual de 12x36 ou Comercial permanece [nao verificado]. `app/docs/PROMPTS.md:3980`, `x_5_cruza.txt:3-7`.

### Deltas inferiores a um minuto

| Colaborador | Data | Minutos legais | Horas decimais, arredondadas isoladamente |
|---|---|---:|---:|
| col382 | 11/11 | 0,043143 | 0,00 |
| col382 | 15/11 | 0,607410 | 0,01 |
| col923 | 04/11 | 0,101524 | 0,00 |

`x_1_sonda.csv:34-35,94`, `app/folha/export.py:42`.

O centésimo de hora equivale a **0,6 minuto legal**. Descartar automaticamente as três linhas abaixo de um minuto pode alterar o total mensal. Só as duas de col382 somam 0,650553 minuto legal. Devem permanecer na conferência do DP até verificar a diferença mensal efetiva. Caso não produzam diferença financeira, o destino é fora, conforme aval 1025. `app/ponto/services/fechamento.py:1188`, `x_1_sonda.csv:34-35`, `x_3_avais.txt:10`.

## Fechamento do contador

| Destino | Jornadas | Delta legal |
|---|---:|---:|
| DP a conferir — entrada | 91 | 862,625 min |
| DP a conferir — folga | 22 | 6.205,751 min |
| Admin — pares abertos | 12 | Indeterminado |
| Admin — par repetido | 1 | Indeterminado |
| Fora — D+1 | 2 | Indeterminado |
| **Total** | **128** | **7.068,376 min apurados** |

`x_1_sonda.csv:2-129`.

**Divergência de contador:** o raspado contém 128 linhas de dados, ou 129 incluindo o cabeçalho. O aval menciona 131 linhas e exige 129 de dados. O paradeiro de eventual registro faltante está [nao verificado]. `x_3_avais.txt:8-10`, `x_1_sonda.csv:1-129`.

O fechamento definitivo da lista depende dessa conciliação e da confirmação cadastral das candidatas. O Domínio fará a valoração em reais. `x_3_avais.txt:9-11`.

## 18/12 10:26 · sessao 8c062f994b8a · DESLIGADO-PORTA-DO-CHAMADO · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 2 | proximo: certificar m1 | onde: app/colaboradores/services/vinculo.py:425

## BLOQUEIO — 0

Nenhuma regressão bloqueante demonstrada nos caminhos examinados. A certificação executada da união m1 permanece [nao verificado].

### 1. Vínculo

- `julgar_vinculo` conserva a extração do piso feita pela main e usa `timezone.localdate()`. (`app/colaboradores/services/vinculo.py:64-102`)
- `_executar_aceite` conserva a transação, a releitura sob trava, a recusa de `None` e o push após commit introduzidos pela obra. (`app/colaboradores/services/vinculo.py:416-467`)
- O wizard entrega ao piso o mesmo colaborador e o mesmo dia civil usados na prévia. (`app/colaboradores/views_fase.py:58-106`)
- A equivalência integral dos corpos com os commits originais permanece [nao verificado]. As alterações descritas em x_1 e x_2 estão presentes. [nao verificado]

A identidade temporal entre julgamento e execução tem uma ressalva, registrada na FILA 1.

### 2. Chamadores e portas

| Caminho examinado | Resultado |
|---|---|
| O10-D | `permutar_plantoes` chama `_trocar_plantao`, que chama `editar_dia`. Os donos são relidos e consultados por `esta_desligado`. `app/ponto/portas/celula.py:1012-1024,1169,1224,892` |
| Efeitos da permuta | `_rabo_no_commit` chama `_o_chao_do_dia_mudou`, que chama o cartório. A emissão continua pela porta existente, cuja recusa vira `VETO_NA_PORTA`. `app/ponto/portas/celula.py:795-797,536; app/ponto/management/commands/detectar_ausencias.py:749` |
| Wizard de fase | `fase_12x36` calcula a prévia. O salvamento utiliza `julgar_vinculo` e `executar_vinculo`. `app/colaboradores/views_fase.py:100-132; app/colaboradores/views.py:466-478` |
| Export | `publicacao_do_bloqueio` publica endereços de atendimento. A classificação de HE exclui desligados desse motivo de retenção. `app/chamados/services/tarefa_do_dia.py:1230-1257; app/folha/export.py:1126-1134` |
| Resposta tardia | `receber` exige sucesso de `_renascer_por_premissa_viva` para anunciar reabertura. `app/chamados/services/resposta_tardia.py:45-49` |
| Triagem | A solicitação de anuência recusa o desligado e trata chamado `None`. A sinalização recusada permite prosseguir com o registro da batida. `app/ponto/services/triagem_batida.py:332-356,451-481,672-715` |
| API | `api_bater_ponto` determina `em_disputa` pelo retorno efetivo da emissão. `app/api/views.py:758-762,812-813` |

As portas centrais conservam as guardas de nascimento, reabertura e emissão de pergunta. (`app/chamados/models.py:1003,1165,1440-1441,3504; app/chamados/services/disputa_emissao.py:684-689`)

A identificação exaustiva de quais chamadas indiretas nasceram exclusivamente na main permanece [nao verificado].

### 3. Ordem das travas

- **O10-D:** colaboradores por PK, cartas por PK e células por colaborador/data. As edições reencontram as travas do ato composto. (`app/ponto/portas/celula.py:859-895,1147-1167`)
- **Recálculo:** Empresa antes de Colaborador. O escritor recusa aquisição fora da ordem e reconfere a empresa carregada. (`app/ponto/services/fechamento.py:1083-1112,2287-2291`)
- **Pauta de competência exportada:** Colaborador antes de FechamentoMensal. (`app/pautas/management/commands/pauta_pago_x_devido_exportada.py:202-205`)
- **Desligamento:** donos, disputas, chamados e perguntas, com reconferência do universo. (`app/colaboradores/services/desligamento.py:157-185`)

Esses caminhos respeitam a ordem declarada da porta de atendimento. (`app/chamados/models.py:3239-3339`) A aquisição tardia de trava no vínculo merece a FILA 1. A ausência global de deadlocks em PostgreSQL permanece [nao verificado].

### 4. Migrations

- **Chamados:** folha única `0061_via_desligamento`, dependente de `0060`. A operação é exclusivamente `AlterField` nas escolhas de `via_resolucao`, estruturalmente reversível. (`app/chamados/migrations/0061_via_desligamento.py:5-33`)
- **Ponto:** folha única `0081_cartapermuta`, dependente de `0080` e do modelo de usuário. Os campos e a restrição de unicidade correspondem ao modelo. (`app/ponto/migrations/0081_cartapermuta.py:8-39; app/ponto/models.py:925-952`)

Apply e rollback efetivos [nao verificado].

### 5. Catálogos e contratos

- **Escritor único:** `CartaPermuta` consta da família escala e tem sua porta cadastrada. (`app/core/portas.py:53,484`)
- **Crons:** `reparar_passivo_desligamento` consta uma vez em `FORA_DE_PIPELINE`. (`app/config/crons.py:827-830`)
- **Medida do turno do par:** as três entradas da união estão presentes, uma vez cada. (`app/core/tests/test_medida_turno_do_par.py:347,432,434`)
- **Testes sem relógio:** as oito retiradas indicadas pelos dois deltas estão aplicadas, com congelamento presente nos arquivos correspondentes. (`app/api/tests/test_dia_do_colab.py:41; app/api/tests/test_diagnostico_escala.py:28; app/colaboradores/tests/test_fase_12x36_tela.py:43; app/escala/tests/test_escala_roster.py:13; app/chamados/tests/test_reg_externa_disputa_beco.py:184; app/colaboradores/tests/test_desligar_guards.py:13; app/colaboradores/tests/test_selo_bug95_vinculo_de_desligado.py:96; app/colaboradores/tests/test_selo_bug96_demissao_no_futuro.py:139`)
- **Lápide:** as duas remoções da main estão presentes e o selo de `legado_sem_lastro` continua definido. (`app/chamados/juizes.py:2851; app/chamados/services/validacao.py:211; app/chamados/tests/test_selo_lapide_legado.py:37-58`)

Execução integral dos selos na união [nao verificado].

### 6. Exportada, GUARDA_COMPETENCIA e batida de chão

- A permuta consulta a guarda de competência lavrada antes das edições. (`app/ponto/portas/celula.py:1027-1040,1217-1224`)
- A competência 09/2026 permanece na `GUARDA_COMPETENCIA`, com veto reconferido na escrita do mensal. (`app/ponto/services/fechamento.py:39-45,1083-1104`)
- Existe alcance indireto ao mensal pela retomada de regularização previamente confirmada após o desligamento. Esse comportamento já tem selo na k16. (`app/chamados/signals.py:145-156; app/chamados/tests/test_reg_externa_disputa_beco.py:172-200; app/ponto/registro_batida.py:254-263`)
- A batida de chão continua sendo registrada quando a sinalização é recusada. Há teste específico dessa situação. (`app/ponto/tests/test_desligado_recusa_sinalizacao.py:99-115`)

Alteração efetiva de competência exportada pela união [nao verificado].

## FILA — 2

**1. Piso e aquisição tardia da trava no vínculo.**

O piso é julgado sobre o colaborador carregado antes da execução. O veredito não conserva o dia civil utilizado. O executor lê outro `localdate()` e a releitura explícita do dono acontece somente no ramo de aceite, após as escritas anteriores. (`app/colaboradores/services/vinculo.py:99,173-177,224,412,425`)

Há também uma possibilidade de espera circular entre o vínculo, que atualiza a escala antes dessa releitura, e o desligamento, que trava o colaborador antes de fechar a escala. (`app/colaboradores/services/vinculo.py:244-251,425,670; app/colaboradores/services/desligamento.py:158,232`)

A posição tardia da trava já consta da obra anterior à união, conforme x_1 e x_2. Classifico a deficiência como FILA. Reprodução concorrente [nao verificado].

**2. Docstring do juiz de reabertura.**

Permanece o achado do laudo x_4. A enumeração documental omite `desligado`, embora seja o primeiro motivo de recusa possível. (`app/chamados/models.py:1422-1423,1440-1441`)

## Limites

Hash, igualdade integral com os commits, suite m1 e estado de produção [nao verificado]. O comando de passivo permanece em dry-run, com apply bloqueado até existir reversão. (`app/chamados/management/commands/reparar_passivo_desligamento.py:19-25`)

## 18/12 10:26 · sessao 92b180faeef7 · - · - · origem=Ronald (tmux)

**D+1, col516 23/10 e col727 11/11.** A exclusão foi expressamente programada na sonda, pelo colaborador e horário de entrada. A medida anterior mostrou o par atribuído a D+1 pela main e a D pela sonda. A L-085 atribui a jornada ao dia inicial. Destino **fora da lista desta obra**, encaminhado à MOTOR-LE-O-TURNO. O devido depende da atribuição correta. `x_1_sonda.csv:66,77`, `x_2_roteiro.txt:21–25,157–158,172–174`, `x_4_julga_dif.md:12`, `x_3_avais.txt:1`, `app/docs/LEIS.md:119`, `app/docs/BACKLOG.md:2538`.

**12 pares abertos.** Destino admin, BATIDA pela classificação do aval. Conferir horários reais, completar marca faltante mediante justificativa ou retratar marca excedente comprovadamente espúria. A causa individual dos furos fica [nao verificado]. `x_1_sonda.csv:2,4,5,20,64,65,78,79,80,87,109,110`, `x_3_avais.txt:10`, `app/docs/LEIS.md:124`, `app/ponto/management/commands/e6_oraculo.py:100–107,201–213`, `app/ponto/services/regularizacao.py:19–34,50–96`, `app/ponto/services/retratar_humano.py:159–194`.

**Col200 30/10, par repetido/sobreposto.** Destino admin conforme aval. Conferir as marcações e retratar a duplicação se a origem estiver nas batidas reais. A medida anterior encontrou duas cópias do mesmo período na mesma fatia. Caso a repetição seja produzida pelo motor, o dono é ESTRUTURA pela L-099. A origem efetiva está [nao verificado]. `x_1_sonda.csv:8`, `x_4_julga_dif.md:15`, `x_3_avais.txt:10`, `app/docs/LEIS.md:124`, `app/ponto/calculador/periodo.py:720–746`.

**Contagem conferida:** 128 linhas de dados, sendo 91 entrada, 22 folga, 12 abertas, uma repetida e duas D+1. Há divergência com os totais 131 e 129 do aval. `x_1_sonda.csv:2–129`, `x_3_avais.txt:8–10`.

## 18/12 10:24 · sessao 16dde112cac6 · - · - · origem=Ronald (tmux)

Rubrica usual **0025 — adicional noturno**. O TXT exporta horas legais centesimais, arredondadas em duas casas, conforme `app/folha/export.py:34-44`, `:447-461`, `:841-849`.

- O motor transforma minutos de relógio em minutos legais, desconta pausas julgadas e aplica o fator 8/7, ou 1 quando afastada a hora reduzida. `app/ponto/motor_calculo_v2.py:46`, `:1089-1125`.
- `ResultadoMes.horas_noturnas` soma minutos legais de períodos normais e folgas, dividindo por 60. O fechamento mensal arredonda para duas casas. `app/ponto/motor_calculo_v2.py:324-342`, `app/ponto/services/fechamento.py:1188`, `:1212-1215`.
- O código de rubrica pode variar por empresa, cuja configuração prevalece sobre a global. Cadastro efetivo [nao verificado]. `app/folha/export.py:1154-1161`, `app/folha/models.py:46-67`.
- A conversão em relógio depende da régua CCT da fatia, que considera regime da empresa, praça do posto e ciclo. Minutos legais × 7/8 na hora reduzida, ou × 1 na CCT que afasta a redução no 12x36. `app/core/regua_cct.py:255-276`, `:329-375`, `:458-472`, `app/ponto/services/fechamento.py:935-952`.
- `delta_min_legal` está na grandeza anterior à divisão por 60 e ao arredondamento. Um centésimo de hora corresponde a 0,6 minuto legal. Não cabe excluir automaticamente diferenças inferiores a um minuto. O valor monetário efetivamente devido por essas linhas permanece [nao verificado]. `x_2_roteiro.txt`, `app/folha/export.py:34-44`.

## 18/12 10:24 · sessao c2eda3b5cc1d · - · - · origem=Ronald (tmux)

- Folga comum comprovada com HE recusada ou pendente deve receber o adicional noturno pelo aval 1505. Os 100% da folga permanecem condicionados à autorização. A lista desta obra contém exclusivamente a diferença da rubrica 25. `app/docs/PROMPTS.md:299,3969`; `app/ponto/motor_calculo_v2.py:1612-1675`.
- Quando autorizada, a folga comum com escala certa alimenta `horas_folga_trabalhada`, rubrica 200. As HE50/100 comuns excluem os períodos de FT. Adicional noturno e FT100 remuneram componentes distintos. `app/ponto/calculador/regras.py:370-376,398-453`; `app/ponto/services/fechamento.py:1216-1217`; `app/ponto/motor_calculo_v2.py:324-364`; `app/folha/export.py:451-461`.
- DSR sobre HE e adicional noturno é calculado pelo Domínio, sem evento próprio no TXT. A intrajornada suprimida também é indenizável pela regra de 30/09. Sua existência nessas jornadas está [nao verificado]. `app/folha/export.py:462,467-473`; `app/docs/PROMPTS.md:299`.
- Há risco de pagar novamente o adicional noturno lançado manualmente caso aprovação posterior faça o DP usar valores recalculados cumulativamente. A decisão aprovada libera o par e relavra a competência do fato. A guarda atual cobre a competência 09 e as alterações de competência exportada geram pauta DP pelo antes/depois do gravado. O DP deve conciliar a rubrica 25 e seus reflexos com o que efetivamente lançou. `app/ponto/motor_calculo_v2.py:1624-1626,324-342`; `app/ponto/portas/he.py:231-250`; `app/ponto/services/fechamento.py:39-54,613-624,1187,1531-1532,2210-2235`. A ocorrência efetiva de duplicação está [nao verificado].

## 18/12 10:24 · sessao fe1dcc75fd41 · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: corrigir a classificacao da HE liquida e sua publicacao | onde: app/ponto/motor_calculo_v2.py:1935

### 1. Por que os 40 minutos são pagos?

O predicado da **L-084 por jornada deslocada** é verdadeiro nas duas datas.

- Entrada aproximadamente 280 minutos antes das 14:40.
- Saída aproximadamente 278–279 minutos antes das 23:00.
- Ambas ultrapassam os 180 minutos exigidos pelo predicado. (`x_1_caso.txt:1-2,6-7`; `app/ponto/motor_calculo_v2.py:2184-2202`).

O ramo em `app/ponto/motor_calculo_v2.py:1746-1758` retorna `None`. As duas pontas efetivas preservam as batidas, com zero minutos fora da janela. O teto da janela sequer chega a ser examinado. (`app/ponto/motor_calculo_v2.py:1875-1877,1927-1929`).

A base da HE fica `None`, portanto o cálculo mensal usa todo o trabalhado líquido e subtrai o previsto de 440 minutos. Nasce a HE50 de 39,9 minutos. (`app/ponto/motor_calculo_v2.py:1987-1992,281-285,3625,3695-3710`).

**Ressalva:** o ramo é determinístico se a janela estiver ativa e vigente. Essas configurações e o caminho efetivamente executado em produção estão [nao verificado]. (`app/ponto/motor_calculo_v2.py:1561-1567,1719-1733`).

### 2. A t10 resolve?

**Não.** A t10 mantém a janela no dia L-084, mas desloca o marco de saída pela duração **bruta** cadastrada de 500 minutos. (`x_3_diff_t10_motor.patch`, hunk de `app/ponto/motor_calculo_v2.py:1919`).

O marco deslocado fica aproximadamente às 18:20:07 no dia 06 e às 18:20:05 no dia 12. Toda a cauda posterior ao marco está dentro da pausa de 18:00–19:00. A c64 desconta essa pausa tanto do trabalhado quanto da base da HE. (`x_1_caso.txt:1-2`; `x_4_diff_c64_motor.patch`, hunk de `app/ponto/motor_calculo_v2.py:2055`).

Resultado calculado da composição c64+t10:

| Data | Trabalhado | Base líquida HE | HE50 paga | Pendência possível |
|---|---:|---:|---:|---:|
| 06/11 | 479,8769 | 479,8769 | 39,8769 | 0–1 |
| 12/11 | 479,9003 | 479,9003 | 39,9003 | 0–2 |

Derivação pelos anexos x_1, x_3 e x_4 e pelo recálculo mensal em `app/ponto/motor_calculo_v2.py:3625,3695-3710`.

Com piso zero, sem extra declarada, saída ativa e célula de saída faltante, a t10 pode publicar apenas 1 e 2 minutos, respectivamente, correspondentes à cauda **bruta** arredondada. A publicação efetiva depende dessas configurações [nao verificado]. (`app/ponto/motor_calculo_v2.py:1853-1856`; `app/ponto/janela_he.py:368-409`; `app/ponto/services/espelho.py:741-762`).

### 3. Menor cura e autorização

A cura de origem deve integrar a pausa já apurada à classificação da HE da L-084, antes de `_gravar_base_da_he`. O ponto de intervenção é o marco deslocado introduzido pela t10, em conjunto com a medida líquida introduzida pela c64. (`app/ponto/motor_calculo_v2.py:1935-1948,1987-1992,3509-3553`).

Para o caso dado, o marco líquido fica aproximadamente às 17:20. A base deve ser **440**, o trabalhado **479,9**, a HE paga **0** e a pendência publicada **40 minutos**, arredondados. A publicação deve consumir o excedente líquido da mesma apuração. (`x_2_aval.txt:3`; `app/docs/LEIS.md:117`; `app/ponto/motor_calculo_v2.py:1853-1856`).

Quanto ao `!`:

- A integração restrita à consequência da pausa parcial está coberta pelo COMBOIO-PELA-REGRA e pelo aval x_2, item 2. (`app/docs/PROMPTS.md:3700`; `app/docs/BACKLOG.md:2903`).
- A correção geral do classificador de HE da L-084 exige ampliação expressa do `!`, pois o escopo vigente da INTERVALO exclui HE por jornada. (`app/docs/CORTES.md:702`; `CLAUDE.md:189-192`).

A dependência deve apontar para a **cura completa** da MOTOR, caso ela seja feita nessa obra. O pouso da t10 apresentada é insuficiente para destravar a INTERVALO. (`.claude/skills/fila-e-dossie/SKILL.md:35`; diff x_3).

### 4. Pode pousar a c64 antes?

**Não. A c64 introduz HE50 indevida que a main não gera.**

Na main, a ausência de pausa batida produz indenização de 60 minutos. `_limite_com_suprimido` recompõe o limite diário de 440 para 500 minutos. O excedente residual fica abaixo da tolerância de 10 minutos. (`app/ponto/motor_calculo_v2.py:3530-3551,2038-2056,3695-3710,51`).

| Data | Trabalhado main | HE50 main | Intra indenizada main | HE50 c64 |
|---|---:|---:|---:|---:|
| 06/11 | 500,8402 | 0 | 60 | 39,8769 |
| 12/11 | 501,9694 | 0 | 60 | 39,9003 |

Valores da main derivados do código acima e das batidas de `x_1_caso.txt:1-2`, considerando o mínimo cadastrado de 60 minutos.

São **79,7772 minutos novos de HE50 indevida** nos dois dias. O valor financeiro em reais e o gravado de produção estão [nao verificado].

## 18/12 10:23 · sessao 106740f625dd · - · - · origem=Ronald (tmux)

O predicado da L-084 é verdadeiro para as duas datas, pois ambas as pontas distam mais de 180 minutos dos marcos cadastrados. A main retorna `None` antes de examinar os tetos da janela, mantém as pontas reais e não distingue a base da HE. A configuração efetiva de ativação e vigência da janela está [nao verificado]. `app/ponto/motor_calculo_v2.py:1746-1758,1875-1877,1927-1929,1987-1992,2199-2202`.

A composição x3+x4 mantém o problema. O marco traduzido pela L-084 usa 500 minutos brutos. A pequena cauda que ultrapassa esses 500 minutos está inteiramente dentro da pausa descontada pela c64. Assim:

| Data | Trabalhado | Base líquida HE | HE50 |
|---|---:|---:|---:|
| 06/11 | 479,8769 | 479,8769 | 39,8769 |
| 12/11 | 479,9003 | 479,9003 | 39,9003 |

Derivação dos anexos x1, x3 e x4 e da recomposição mensal em `app/ponto/motor_calculo_v2.py:3625,3695-3710`. Com piso zero e sem autorização ou extra declarada, x3 poderia acusar somente 1 e 2 minutos brutos, respectivamente. Publicação efetiva [nao verificado], pois depende da configuração e da célula da grade. `app/ponto/janela_he.py:72-82,359-395`.

A cura restrita deve calcular o saldo líquido de 440 minutos dentro da apuração da pausa, antes da escrita da base, preservando o trabalhado e publicando o excedente líquido de aproximadamente 40 minutos na via existente. O `!` COMBOIO-PELA-REGRA-1012-2130 permite alterações no motor dentro desse escopo, com suas quatro invariantes. `app/ponto/motor_calculo_v2.py:2058,3509-3553`, `app/docs/PROMPTS.md:3700`, `app/docs/BACKLOG.md:2903`, aval x2 item 2.

A main calcula aproximadamente 501/502 minutos trabalhados, 60 minutos de intra indenizada e zero HE50/100. O limite diário recebe de volta os 60 minutos indenizados, tornando-se 500, e o excedente residual cai na tolerância de 10 minutos. A c64 cria, portanto, uma rubrica nova de HE50 indevida nas duas datas. `app/ponto/motor_calculo_v2.py:2018-2056,3530-3553,3695-3710`.

## 18/12 10:23 · sessao 03b6f4d55c4f · - · - · origem=Ronald (tmux)

**A t10 fornecida não cura os 39,9 minutos.** Ela desloca a saída pelo intervalo bruto de 500 minutos. O trecho posterior ao marco deslocado permanece inteiramente dentro da pausa declarada, logo o desconto da c64 deixa a base líquida igual ao trabalhado. (x_3, hunk `motor_calculo_v2.py:1919`; x_4, hunk `motor_calculo_v2.py:2055`.)

| Data | Trabalhado c64+t10 | Base líquida | HE50 paga | Pendente possível |
|---|---:|---:|---:|---:|
| 06/11 | 479,8769 | 479,8769 | 39,8769 | 0 ou 1 |
| 12/11 | 479,9003 | 479,9003 | 39,9003 | 0 ou 2 |

O motor soma a base em `motor_calculo_v2.py:3625`, aplica o limite de 440 em `:3695–3701` e paga a HE50 em `:3706–3710`.

A publicação depende da configuração de saída, piso, autorização e atribuição da grade. A t10 pode registrar apenas 0,8402 e 1,9694 minutos brutos, arredondados para 1 e 2. O leitor exige saída ativa, célula faltante e marco coincidente. (`janela_he.py:368–409`, `services/espelho.py:741–768`.) Valores efetivos desses cadastros na produção [nao verificado].

Na main, sem pausa batida, o trabalhado calculado é 500,8402 e 501,9694 minutos. Com mínimo de 60 minutos, a indenização é de 60 minutos e o limite da HE sobe de 440 para 500. Os excedentes ficam abaixo da tolerância diária de dez minutos, portanto HE50/100 zero. (`motor_calculo_v2.py:3533–3551`, `:2038–2056`, `:3695–3710`, `:51`.)

A c64 introduz cerca de 40 minutos de HE50 paga em cada dia. A cura precisa limitar a base líquida ao previsto, preservar o trabalhado e publicar o excedente líquido pelo motor. O marco necessário seria aproximadamente 17:20, com a pausa posterior reduzindo a cauda bruta para 39,9 minutos líquidos. (`motor_calculo_v2.py:1987–1992`, `:3695–3701`; x_2, item 2.)

## 18/12 10:22 · sessao f9cca2b65e67 · - · - · origem=Ronald (tmux)

**O t10 não resolve integralmente.** A saída deslocada pela L-084 usa os 500 minutos brutos cadastrados. A c64 desconta a pausa alcançada também da base da HE, mantendo-a em 479,8769/479,9003 minutos. A HE50 continua em 39,8769/39,9003. A sobra bruta de aproximadamente 1/2 minutos pode chegar à pendência, condicionada ao cadastro e às células da grade. (`x_3`, `x_4`, `app/ponto/motor_calculo_v2.py:1853-1855`, `app/ponto/janela_he.py:366-396`).

A cura requer limitar a base líquida da HE a 440 minutos e publicar o excedente líquido pelo escritor existente. O marco correspondente seria aproximadamente 17:20, antes da pausa, mas publicar sua cauda bruta incluiria minutos descontados da pausa. (`app/ponto/motor_calculo_v2.py:1976-1992`, `x_4`, `LEIS.md:117`).

**O `!` precisa ser ampliado.** O COMBOIO-PELA-REGRA libera o motor dentro do escopo de cada obra (`app/docs/PROMPTS.md:3700`). O REAPONTA-SEM-PAR redefine a INTERVALO sem HE por jornada (`app/docs/CORTES.md:702`, `app/docs/BACKLOG.md:2903`). O `!` precedente da pontualidade também tem escopo delimitado (`app/docs/PROMPTS.md:3672`). A PARADA 2 exige aval literal para modificar o motor (`CLAUDE.md:189-192`). A dependência deve apontar para a cura completa, conforme `.claude/skills/fila-e-dossie/SKILL.md:35`.

**A main não paga esses 40 minutos de HE50.** Com a pausa ausente, indeniza 60 minutos e recompõe o limite de HE de 440 para 500. A sobra inferior a 10 minutos é zerada no recálculo diário (`app/ponto/motor_calculo_v2.py:2038-2056`, `:3531-3549`, `:3701-3707`). A c64 altera as rubricas, portanto não pode alegar ausência de dinheiro errado novo. Valores monetários em reais e configurações empresariais da janela [nao verificado].

## 18/12 10:21 · sessao 58cfe4ddaec8 · MOTOR-LE-O-TURNO · verificador · origem=Code

RESUMO: verde | proximo: abrir construtor da t11 pelo encaixe x_4 | onde: .claude/skills/paradas-e-avais/SKILL.md:40-45

## 1. Escopo do aval — verde [nao verificado]

**O x_4 resolve a divergência do laudo v1.** A publicação da pendência está expressamente dentro do resultado exigido pelo Ronald em `x_1_aval.txt:2`.

- **PARADA 2:** o `!` complementar alcança `app/ponto/motor_calculo_v2.py:3625` e `:3701`. O Partido permanece fora. (`CLAUDE.md:189-192`)
- **PARADA 5:** adequar o leitor para publicar o resultado decidido pelo motor é encaixe técnico de competência do Code. (`.claude/skills/paradas-e-avais/SKILL.md:40-45`)
- **LEI-AKITA 2, 4 e 9:** o leitor deve traduzir a autoridade existente, cumprir a lei escrita e respeitar o alcance literal do aval. (`CLAUDE.md:14-20`, `:31-32`)

A própria documentação de `pontas_do_relato` estabelece sua função de traduzir a classificação publicada pelo motor. A L-097 exige que o excedente apareça como pendência decidível. (`app/ponto/janela_he.py:323-328`, `app/docs/LEIS.md:117`)

**DECIDIDO PELA LEI L-097 e PARADA 5: incluir `pontas_do_relato` no encaixe técnico | contestavel.** Cai a exigência de aval complementar para esse leitor levantada no laudo v1.

## 2. Guardas e caminho mínimo — verde [nao verificado]

Os itens 3 e 4 preservam os contratos existentes.

| Guarda | Sítio na cópia |
|---|---|
| Saída desligada | `app/ponto/janela_he.py:368-369` |
| Célula `missing` | `app/ponto/janela_he.py:372-374` |
| Igualdade do marco | `app/ponto/janela_he.py:390-392` |
| Deduplicação | `app/ponto/janela_he.py:399-408` |

A referência `:375` do x_4 está deslocada. O cadastro da saída desligada também precisa ser respeitado na origem do cálculo. (`app/ponto/motor_calculo_v2.py:1922-1929`)

**Caminho mais curto:**

1. No sítio autorizado `:3701`, publicar o excedente adicional pelo escritor existente `_acusa_cadastro_x_realidade`, com causa inequívoca do segundo turno. (`app/ponto/motor_calculo_v2.py:1839-1856`)
2. Reutilizar `_escrever_base_da_he` para conservar a coerência entre minutos e instante da base, inclusive para o banco semanal. (`app/ponto/motor_calculo_v2.py:1976-1992`, `:3734-3749`)
3. Em `pontas_do_relato`, traduzir essa publicação específica, preservando as guardas das pontas geométricas e evitando duplicidade. O escritor atual registra dia, causa, horas em HH:MM e minutos, cuja suficiência para identificar inequivocamente a pendência deverá ser provada pelo construtor. (`app/ponto/janela_he.py:356-410`, `app/ponto/motor_calculo_v2.py:1854-1856`)

O espelho, o retrato lavrado e o portão já consomem essa cadeia de publicação. (`app/ponto/services/espelho.py:760-762`, `app/ponto/services/he_pendente_lavrado.py:98-115`, `app/folha/porta_export.py:190-201`)

## 3. INTERVALO separado — verde [nao verificado]

O item 5 pode seguir na obra INTERVALO. Seu escopo próprio já está registrado em `app/docs/CORTES.md:702`, `:708` e `app/docs/BACKLOG.md:2903`. A PARADA 5 permite esse encaixe por dependência de código. (`.claude/skills/paradas-e-avais/SKILL.md:40-45`)

O x_4 corrige o dado do col1023: escala até 23:00, saída às 18:20, e zero de 49 colaboradores com pausa além da própria escala. (`x_4_encaixe_do_code.md:6`, anexo fornecido)

A equivalência desse universo de 49 com os 45 pedidos no aval e o destino efetivo dos 40 minutos na c64 permanecem [nao verificado]. Eventuais cadastros divergentes seguem pela lista do admin, conforme `app/docs/LEIS.md:124`.

## Aceite da t11

- Col988: zerar os 472 minutos residuais de HE paga sem decisão e demonstrar sua publicação como pendência adicional. (`x_2_relato_topo.txt:3`, `x_4_encaixe_do_code.md:7`)
- RED, impacto antes do pouso e opus final pelo rito de mão única. (`CLAUDE.md:22-23`, `:160-174`) [nao verificado]
- Resultado da construção e impacto definitivo [nao verificado].

**Nenhum bloqueio de escopo à abertura do construtor**, satisfeita a conferência pelo recibo exigível. (`CLAUDE.md:223-226`)

Registro da leitura: a janela `app/ponto/motor_calculo_v2.py:1798-1949` excedeu o limite solicitado de aproximadamente 120 linhas.

## 18/12 10:19 · sessao ab6b27dae153 · O317 · verificador · origem=Code

RESUMO: bloqueia 2 | fila 3 | proximo: corrigir a publicacao e a validade da chave na aberta | onde: app/ponto/services/fechamento.py:1554

## BLOQUEIO

### 1. A lavra com grade incompleta publica a chave na aberta

A b11 introduz uma regressão recuperável na b10. Sequência demonstrável pelo código:

- A primeira lavra falha ao montar a grade e grava `minutos_previstos`, `minutos_abonados` e `minutos_realizados` como `None`. `app/ponto/services/fechamento.py:1367-1373`
- Se motor e oráculo terminarem, o escritor publica a chave mesmo com esses campos nulos. `app/ponto/services/fechamento.py:1552-1559`
- A segunda batida encontra janela e feriados iguais, aproveita a chave e perde a oportunidade de recuperar a grade. `app/ponto/services/fechamento.py:636-645,2233-2239`

A própria REGEN exige os três campos preenchidos antes de publicar a chave. Essa proteção falta na publicação feita diretamente pelo callback. `app/ponto/portas/regen_exportada.py:300-305`

O produtor existe no caminho operacional do mensal, pela leitura de `grade_do_fechamento`. A ocorrência efetiva dessa falha em produção está [nao verificado]. `app/ponto/services/fechamento.py:1286-1287`

**RED faltante:** versão aberta do R7, com falha transitória da primeira grade, recuperação pela segunda batida e aproveitamento pela terceira. `app/chamados/tests/test_o317_b1_lavra_unica.py:276-311`

### 2. Uma decisão de ausência entre callbacks pode tornar a chave inválida

A prova contém exclusivamente janela e feriados. O mensal também depende de ausências, justificativas, batidas, vínculos e CCT. `app/ponto/services/fechamento.py:869-900,972-988,1556-1559`

Há um produtor operacional concreto:

1. O primeiro callback lavra e libera as travas. `app/ponto/services/fechamento.py:2240-2242,2302-2311`
2. O DP aprova uma ausência da mesma competência pela tela. A porta modifica o insumo financeiro e invalida `derivado_em`. `app/ponto/views.py:2877-2879` · `app/ponto/services/ausencia.py:1285-1286` · `app/ponto/services/fechamento.py:2035-2041`
3. Escolhendo um dia sem célula, o cartório retorna sem lavrar. `app/ponto/signals.py:179-184` · `app/ponto/services/cartorio.py:2418-2420`
4. O segundo callback encontra os mesmos feriados e a mesma janela, descarta a própria reapuração e deixa a projeção vencida. Na b10, esse callback da aberta chegava ao escritor. `app/ponto/services/fechamento.py:636-645,2233-2239`

A edição de CCT pela tela oferece outra manifestação do mesmo defeito. A edição grava a régua e o motor a consulta na apuração. A chave continua válida mesmo quando muda uma rubrica financeira. `app/core/views_config.py:309-324` · `app/ponto/services/fechamento.py:972-978,1556-1559`

A existência das portas operacionais está comprovada. A ocorrência dessa intercalação em produção está [nao verificado].

**RED faltante:** variante do R16 com decisão real de ausência ou edição de CCT entre callbacks, exigindo reapuração dos números alterados. `app/chamados/tests/test_o317_b1_lavra_unica.py:786-817`

## 1. Demais caminhos de supressão

| Situação | Verificação |
|---|---|
| Batida posterior ainda sem commit | Todos os dias do par estão dentro do mesmo atomic. Os callbacks aguardam o commit externo. `app/chamados/services/passivo_validado.py:431-449,536-538` · `app/ponto/services/fechamento.py:2259-2264` |
| Dia ou pergunta recusada | A geometria desfaz o savepoint do dia. A reprovação da pergunta também desfaz seu plantio dentro do atomic. `app/chamados/services/passivo_validado.py:618-662` · `app/chamados/services/materializacao.py:2201-2224` |
| Falha do motor diário | Marca rollback e impede publicação. `app/ponto/services/fechamento.py:1490-1494,1552-1559` |
| Falha do oráculo | `falhou_oraculo=True` impede publicação, inclusive quando o mensal motor sobrevive. `app/ponto/services/fechamento.py:1536-1549,1554` |
| Falha ao sair do atomic da trava | O tratamento da exceção remove a chave publicada. `app/ponto/services/fechamento.py:2242,2251-2253` |
| Mudança de empresa | A empresa é relida sob trava e integra a chave. Uma transferência A → B exige outra chave. `app/ponto/services/fechamento.py:2233,2298-2311` |
| Decisão de HE | A decisão possui despacho próprio. A revogação recalcula dentro do ato, com `apos_lavra`. Ambas chegam sem mapa. `app/ponto/portas/he.py:250,549-550` |

## 2. Vida do mapa

O mapa nasce com `{}` por par. `ExitStack` restaura o atributo anterior ou remove o atributo introduzido, inclusive na saída excepcional. A recursão da irmã recebe a mesma instância de disputa. `app/chamados/services/passivo_validado.py:534-536` · `app/ponto/registro_batida.py:255-264` · `app/chamados/services/materializacao.py:1985`

O callback recebe a referência capturada no agendamento da batida nova. A execução posterior consulta o parâmetro da própria chamada. R17 verifica dois atos consecutivos e o reúso da instância fora do contexto. `app/ponto/registro_batida.py:274-277` · `app/ponto/services/fechamento.py:2232-2239` · `app/chamados/tests/test_o317_b1_lavra_unica.py:819-837`

Não encontrei vazamento pelo caminho operacional examinado. `app/ponto/registro_batida.py:255-277`

## 3. Chamadores sem mapa

O caminho `lavras_do_ato=None` conserva a chamada habitual do escritor, o conjunto local de competências, o tratamento de exceções e os retornos. O parâmetro adicional só afeta a execução dentro do ramo condicionado à presença do mapa. `app/ponto/services/fechamento.py:2198-2267`

Censo dos chamadores operacionais:

| Chamador | Local |
|---|---|
| Folga aceita | `app/chamados/services/validacao.py:635` |
| Resposta validada | `app/chamados/services/validacao.py:816` |
| Evento de batida | `app/ponto/registro_batida.py:276` |
| Exclusão de batida | `app/ponto/registro_batida.py:446` |
| Decisão de HE | `app/ponto/portas/he.py:250` |
| Revogação de HE | `app/ponto/portas/he.py:549` |
| Agendamento por reescrita de células | `app/ponto/portas/celula.py:1411` |
| Lavra individual de célula | `app/ponto/portas/celula.py:1577` |

Somente o evento da batida nova no contexto e o agendamento de células que receberam explicitamente o mapa o propagam. `app/ponto/registro_batida.py:274-277` · `app/ponto/portas/celula.py:1408-1411`

## 4. Exportada, GUARDA e contratos

- **Exportada:** a b11 também passa a publicar chaves nas reapurações dos callbacks de recuperação. O BLOQUEIO 1 alcança esse caminho quando a REGEN deixou a chave livre. `app/ponto/portas/regen_exportada.py:300-305` · `app/ponto/services/fechamento.py:2239`
- **GUARDA_COMPETENCIA:** os vetos continuam anteriores à publicação pelo escritor. Não identifiquei autorização nova de escrita protegida. `app/ponto/services/fechamento.py:855-857,1106-1139`
- **Pedido durável:** a baixa permanece condicionada à chave coberta na emissão e à condição anterior de lavra ou veto definitivo no consumidor. `app/ponto/portas/celula.py:1538-1545` · `app/chamados/reconciliador.py:1655-1659`
- **`apos_lavra` e `pautas_dp`:** o aproveitamento da chave pula esses efeitos juntamente com a escrita. O produtor operacional de `apos_lavra`, na revogação de HE, segue sem mapa. `app/ponto/services/fechamento.py:2234-2247` · `app/ponto/portas/he.py:549-550`
- **Retornos:** permanecem o contador ou o dicionário de leitura, com vetos quando solicitados. `app/ponto/services/fechamento.py:1609-1612`

## 5. Rename e selos antigos

A busca em `app/` e `bin/` não encontrou os nomes antigos `lavras_regen`, `_lavras_regen_do_plantio` ou `acompanhar_lavra_da_regen`. Os pontos renomeados são coerentes. `app/ponto/registro_batida.py:255-277` · `app/ponto/portas/regen_exportada.py:211` · `app/ponto/services/fechamento.py:2181`

Não identifiquei afrouxamento das asserções antigas no delta fornecido. A alteração do teste anterior acompanha o rename. `app/chamados/tests/test_dia_batida_c1.py:109-131`

## 6. R14–R18 e mutantes

| RED | Parecer pela leitura |
|---|---|
| R14 | Adequado. Comando real, commit real, contagem mensal/diária e comparação posterior do hash mensal. `app/chamados/tests/test_o317_b1_lavra_unica.py:747-761` |
| R15 | Adequado para falha do `DiaPago motor`. Distingue tentativa revertida de lavra concluída. `app/chamados/tests/test_o317_b1_lavra_unica.py:763-784` |
| R16 | Adequado para feriado alterado. Intercalação explícita e confirmada por asserção. `app/chamados/tests/test_o317_b1_lavra_unica.py:786-817` |
| R17 | Adequado para independência entre atos e reúso da instância. `app/chamados/tests/test_o317_b1_lavra_unica.py:819-837` |
| R18 | Adequado para duas competências e para distinguir chaves dentro de um mapa compartilhado. `app/chamados/tests/test_o317_b1_lavra_unica.py:839-868` |

Os testes usam `TransactionTestCase`, relógio congelado e preparação própria por teste. R16 força deliberadamente a ordem dos callbacks que pretende verificar. `app/chamados/tests/test_o317_b1_lavra_unica.py:41-58,800-813`

O anexo informa 194 testes verdes na candidata e seis `FAIL` no RED combinado, incluindo R14–R18. `x_9_red.txt:1-8` [nao verificado]

| Mutante | Asserção que deve mordê-lo |
|---|---|
| `b11_mapa_so_exportada` | R14, contagem de lavras. `app/chamados/tests/test_o317_b1_lavra_unica.py:755` |
| `b11_chave_sem_lavra` | R15, número de tentativas. `app/chamados/tests/test_o317_b1_lavra_unica.py:779` |
| `b11_sem_conferencia_insumos` | R16, segunda lavra. `app/chamados/tests/test_o317_b1_lavra_unica.py:814` |
| `b11_mapa_sobrevive_ato` | R17, lavra do segundo ato. `app/chamados/tests/test_o317_b1_lavra_unica.py:829` |

A morte **individual por asserção** dos quatro mutantes na b11 está [nao verificado]. O `b3_m_e` consta como `ERROR` no parecer anterior e sua correção permanece [nao verificado].

## FILA

1. **Recusa tardia do emissor sem `agora`.** As entradas operacionais recusam antes dessa situação. `app/ponto/portas/celula.py:1520,1545` · `app/ponto/portas/regen_exportada.py:212-213` · `app/chamados/services/passivo_validado.py:349`
2. **Consumidor pode baixar pedido com grade incompleta.** Condição anterior preservada no diff fornecido. `app/chamados/reconciliador.py:1655-1656`
3. **Certificação individual dos mutantes pendente**, incluindo `b3_m_e`. [nao verificado]

## Limites da verificação

Nenhuma ocorrência nova em produção pode ser afirmada com o dado fornecido. [nao verificado]

A revisão foi somente leitura. O hash por Git e a execução independente dos testes estão [nao verificado]. Uma janela de leitura excedeu o limite solicitado (`app/chamados/services/passivo_validado.py:521-675`) e houve sobreposição de trechos em leituras posteriores. Nenhum arquivo foi criado ou alterado.

## 18/12 10:18 · sessao 309c346c0995 · O317 · verificador · origem=Code

RESUMO: verde | proximo: registrar DESENHO e colher opus final novo da b11 | onde: .claude/skills/paradas-e-avais/SKILL.md:35

**1. B3 e pouso** [nao verificado]

- A linha literal do Ronald satisfaz `linhas_libera_b3`: obra O317, `lei=escritor unico`, pergunta textual e sítio existente. Deve entrar no topo do RELATO, com a pergunta marcada `RESPONDIDA por O317-B11-1812-1020`. (`bin/disjuntor.py:155`, `bin/disjuntor.py:1122`, `.claude/skills/paradas-e-avais/SKILL.md:35`)
- **Atenção à diferença entre as duas portas:** o DESENHO literal libera mecanicamente o B3 sem amarrar árvore. A solta por `_desenho_respondido` exige resposta posterior ao disparo e à última reprovação de desenho, opus independente aberto e aprovado depois do aval, e handback com `ERRO-BOBO O317` e `arvore=<hex>`. (`bin/disjuntor.py:1282`, `bin/disjuntor.py:2007`, `bin/disjuntor.py:2094`, `bin/disjuntor.py:795`)
- A condição restritiva do Ronald continua obrigatória pela LEI-AKITA 9. O aval permite pousar somente a árvore aprovada pelo novo opus. A árvore efetivamente gravada pelo merge deve coincidir com ela fora de `app/docs/`. (`CLAUDE.md:31`, `bin/disjuntor.py:1518`, `bin/disjuntor.py:2517`)

**Até o merge faltam comprovar** registro da resposta, inteira verde da árvore candidata, opus final novo APROVADO com `arvore=`, APROVA-DIFF exigido pelo aval e ensaio verde do dia para o deploy. O anexo relata a cadeia da b11 desde 09:53, mas seus resultados e hashes estão [nao verificado]. (`.claude/skills/cura-e-selos/SKILL.md:50`, `.claude/skills/codex-e-agentes/SKILL.md:30`, `.claude/skills/raias-e-pouso/SKILL.md:18`)

**2. Desenho da lavra**

Correto. Uma lavra efetiva por colaborador e competência no mesmo ato atende ao escritor único e ao caso B1 registrado no BACKLOG. A célula permanece soberana. (`CLAUDE.md:26`, `app/docs/LEIS.md:71`, `app/docs/BACKLOG.md:1809`)

O sítio `app/ponto/portas/regen_exportada.py:264` está correto: inicia o atomic que regenera as células, recalcula o mensal à linha 274 e retrata a exportada à linha 283. O caminho concorrente nasce em `app/ponto/registro_batida.py:254` e agenda recalculo após o commit em `app/ponto/services/fechamento.py:2247`.

O mapa deve publicar a chave da competência efetivamente lavrada, preservando a guarda da exportada e a trilha. A L-113 rege as competências fora da guarda. O gravado da guardada continua protegido, e o corte anterior proíbe expressamente aplicar o passivo ou mexer no gravado exportado. (`app/ponto/services/fechamento.py:1085`, `.claude/skills/dinheiro-e-exportacao/SKILL.md:30`, `app/docs/CORTES.md:701`)

A redução de 3, 4 e 2 para 1 com valores iguais consta do anexo. Sua reprodução e a implementação da b11 estão [nao verificado].

**3. Se reprovar**

O recorte em fatias 1/2 exportada e 2/2 aberta é compatível com o corte Ronald e com o princípio que permite enfileirar saldo estrutural elegível. (`CLAUDE.md:169`, `CLAUDE.md:208`)

A fatia 1/2 precisa cumprir seu próprio RED, verificação, inteira e opus final, mantendo a aberta igual à main e o gravado protegido. Reprovação posterior de desenho exige nova resposta. (`CLAUDE.md:22`, `.claude/skills/cura-e-selos/SKILL.md:50`, `.claude/skills/paradas-e-avais/SKILL.md:32`)

**Aval verde. Autorização de merge ainda condicionada às provas acima.** (`CLAUDE.md:31`) [nao verificado]

## 18/12 10:17 · sessao 5e2e213549cb · MOTOR-LE-O-TURNO · verificador · origem=Code

RESUMO: vermelho | proximo: complementar o escopo da publicacao da HE pendente | onde: app/ponto/janela_he.py:375

As duas opções (A) são coerentes com a intenção dos cortes. A divergência está na publicação da pendência e na afirmação de que os 40 minutos do col1023 já seguem a regra normal da janela. (`app/docs/CORTES.md:708`, `:710`; `app/ponto/janela_he.py:282-295`)

## 1. MOTOR-LE-O-TURNO

**Aval dos dois sítios: verde.** O `!` complementar nomeia expressamente ambos, satisfazendo a LEI-AKITA 9. (`x_1_aval.txt:2`, anexo fornecido; `CLAUDE.md:31-32`, `:189-192`) [nao verificado]

| Sítio | O que faz |
|---|---|
| `app/ponto/motor_calculo_v2.py:3625` | Acumula as bases de HE dos períodos pelo mesmo dia pago. |
| `app/ponto/motor_calculo_v2.py:3701` | Subtrai da soma o limite de uma única jornada, acrescido do suprimido cabível, produzindo o excedente diário. |

**A opção (A) bate com a lei.** A jornada longa permanece reconhecida, o previsto + 4h vira aviso, o corte de 26h permanece e a HE exige decisão. (`app/docs/LEIS.md:117`; `app/docs/CORTES.md:710`; `app/ponto/turnos.py:390`)

### Cura mínima

- Em `:3625`, identificar o segundo turno efetivo pelo juiz existente e pelo mapa do dia pago. A existência de dois períodos, isoladamente, é insuficiente, pois uma jornada pode conter vários períodos. (`app/ponto/motor_calculo_v2.py:2656-2691`, `:2742-2744`)
- Em `:3701`, obtido o limite diário pela autoridade atual, aplicar ao segundo turno abrangido pela janela, sem autorização do dia pago:

  ```
  saldo = max(0, limite_com_suprimido - bases_anteriores)
  base_admitida = min(base_segundo_turno, saldo)
  pendente_adicional = base_segundo_turno - base_admitida
  ```

  O acumulador diário deve refletir essa base admitida. Gravar conjuntamente os minutos líquidos e o instante correspondente pelo escritor existente, preservando o trabalhado e o noturno integral. (`app/ponto/motor_calculo_v2.py:1976-1992`, `:3676-3701`; `app/docs/LEIS.md:117`)

A autorização continua sendo do dia pago. A recusa conserva o efeito financeiro do padrão, com ciência registrada. (`app/ponto/portas/he.py:214-223`; `app/docs/LEIS.md:117`)

### Caminho existente da pendência

1. Relato do motor em `dias_cadastro_x_realidade`. (`app/ponto/motor_calculo_v2.py:1839-1856`, `:3013`)
2. Tradução por `pontas_do_relato` e publicação em `he_fora_da_janela` no espelho. (`app/ponto/janela_he.py:313-328`; `app/ponto/services/espelho.py:760-762`, `:810`)
3. Retrato lavrado, Gestão de HE e portão do export. (`app/ponto/services/he_pendente_lavrado.py:98-115`; `app/ponto/services/gestao_he.py:9`; `app/folha/porta_export.py:190-201`)

**O escopo ainda é insuficiente.** O leitor atual rejeita uma segunda pendência do mesmo sentido, exige célula `missing` e igualdade do marco. Portanto, publicar o excedente adicional pelo motor pode deixá-lo invisível. É necessário completar o aval para `pontas_do_relato`, especialmente suas guardas de publicação e deduplicação, garantindo a leitura do excedente efetivamente decidido pelo motor. (`app/ponto/janela_he.py:356-410`; `CLAUDE.md:14-16`, `:31-32`)

### Invariantes

- **Feriado** — preservar a classificação pelo ciclo, a dobra cabível e o tratamento do feriado previsto. (`app/docs/LEIS.md:117`, `:120`; `app/ponto/motor_calculo_v2.py:3646-3674`)
- **Suprimido** — conservar `_limite_com_suprimido`, devolvendo ao limite somente o intervalo indenizado que o previsto descontou. Conferir também o leitor que recalcula a intra pela base. (`app/ponto/motor_calculo_v2.py:2018-2056`; `app/ponto/calculador/periodo.py:759-771`)
- **Tolerância** — manter os 10 minutos diários para a HE pagável, com pagamento integral quando ultrapassados. (`app/ponto/motor_calculo_v2.py:3704-3715`)
- **Banco semanal** — preservar a fórmula das 44h, a proporcionalidade pelo vínculo e a exclusão das extras pagas. O excedente pendente também precisa sair da base que alimenta o banco. (`app/ponto/motor_calculo_v2.py:3734-3749`)
- **Saída desligada e Partido** — preservar o contrato cadastral da saída desligada e respeitar a delimitação literal do aval ao Comercial. (`app/ponto/motor_calculo_v2.py:1922-1929`; `x_1_aval.txt:2`, anexo fornecido)

## 2. INTERVALO-PRE-ASSINALADO-CONTRATO

**Desconto parcial: verde.** A L-032 determina o desconto do intervalo cadastrado. O corte posterior limita esse desconto à pausa que a pessoa teve possibilidade de usufruir. A L-031 mantém a distinção entre pausa pré-assinalada sem batida e pausa efetivamente batida a menor. (`app/docs/LEIS.md:79-82`; `app/docs/CORTES.md:708`)

No col1023, pelo dado fornecido, são 500 minutos de presença, menos 20 de pausa alcançada, resultando em 480 trabalhados e 40 excedentes sobre os 440 previstos. (`x_2_relato_topo.txt:4`, anexo fornecido)

**Os 40 minutos já nascem pendentes pela regra normal? Não.** A janela atual identifica antecipação da entrada e prorrogação da saída. O excedente líquido decorrente exclusivamente da pausa parcialmente alcançada pode existir inteiramente dentro dos marcos. O código da janela não publica pendência por essa diferença de duração. (`app/ponto/janela_he.py:282-295`; `app/ponto/motor_calculo_v2.py:3701-3715`)

Há ainda uma delimitação expressa da obra INTERVALO **sem HE por jornada**. Para cumprir integralmente a decisão nova, precisa ficar explícito o encaixe dessa pendência no escopo autorizado. (`app/docs/CORTES.md:702`; `app/docs/BACKLOG.md:2903`)

**Lista existente do admin:** Cadastro x Realidade, assinatura **C12**, alimentada por `resultado.dias_cadastro_x_realidade`, pela lavra `cxr_na_lista` e pelo juiz de dono existente. É o destino dos cadastros de pausa que ultrapassam o fim da própria escala. (`app/docs/LEIS.md:124`; `app/ponto/services/cxr_na_lista.py:7-18`; `app/escala/services/cadastro_realidade.py:129-134`, `:447-466`)

## Lastro

- Col988: 196 + 276 = **472 minutos**, conforme o relato fornecido. (`x_2_relato_topo.txt:3`, anexo fornecido)
- Quantos dos 45 colaboradores têm pausa cadastrada além do fim da própria escala: [nao verificado].
- Resultado da cura, impacto definitivo na frota e publicação efetiva das pendências: [nao verificado].

O próximo passo é complementar o alcance da publicação, escrever os REDs pela regra e medir o impacto antes do pouso com opus final. (`CLAUDE.md:22-23`, `:31-32`, `:162-174`; `x_1_aval.txt:2`, anexo fornecido) [nao verificado]

## 18/12 10:07 · sessao bb20d3a64e33 · DESLIGADO-PORTA-DO-CHAMADO · leitura · origem=Code

RESUMO: achado 1 | proximo: rodar a sonda na sombra isolada [nao verificado] | onde: app/colaboradores/services/desligamento.py:57

```python
"""
CASO-DE-ORIGEM — DESLIGADO-PORTA-DO-CHAMADO
Arvore 16eb92d15b7424a165f3f9ccbe6592b084cdb741.

Executar em processo exclusivo da sombra, com a arvore acima montada
somente para leitura. Referencia do envelope: bin/sombra.sh:183-191.
O isolamento efetivo de rede externa e precondicao [nao verificado].

A PORTA REAL:
    colaboradores.services.desligamento._efetivar
    app/colaboradores/services/desligamento.py:208-271

ACHADO:
    executar_desligamento consulta julgar_desligamento, que recusa
    cadastro ja desligado. A sonda chama o executor real da liquidacao,
    reproduzindo a aquisicao de travas da entrada publica.
    app/colaboradores/services/desligamento.py:57-62,157-185

MIGRATION 0061:
    A via 'desligamento' tem 12 caracteres. A coluna anterior admite 24.
    A 0061 acrescenta uma choice, conservando o tamanho.
    app/chamados/migrations/0051_decisao_pergunta.py:109-113
    app/chamados/migrations/0061_via_desligamento.py:7-36

    Os indices unicos parciais anteriores excluem duplicata e
    motivo_retratado. A nova via cabe no schema previsto.
    app/chamados/migrations/0053_pergunta_unica_por_familia.py:27-66

    Portanto, nenhuma migration e necessaria para este ensaio.
    A sonda confere a coluna e os CHECKs efetivamente instalados.
    Schema instalado na sombra [nao verificado].

LIMITES DA PROVA:
    - Os IDs dos 4 donos e 31 chamados historicos nao vieram no x_4.
      A identidade individual com a foto de novembro [nao verificado].
    - O juiz atual e a passagem do tempo podem alterar a selecao C5.
      app/chamados/juizes.py:1633-1652
    - Zero candidatos atuais significa caso de origem nao exercitado.
    - A sonda exercita o executor interno da liquidacao.
      Um novo POST de desligamento de pessoa ja desligada continua
      recusado pelo juiz. app/colaboradores/services/desligamento.py:57-62
    - Reabertura humana assinada, corrida entre transacoes, efeitos
      pos-commit, toda a frota e producao [nao verificado]. [nao verificado]
    - Contagens iguais demonstram igualdade da quantidade de linhas.
      A igualdade integral do conteudo de todas as tabelas
      [nao verificado]. A sonda verifica tambem o estado dos fios
      exercitados e as sequencias depois do rollback.
    - O comportamento transacional de ALTER SEQUENCE RESTART sera
      conferido na propria execucao [nao verificado].

A sonda inteira ainda nao foi executada [nao verificado].
"""

import sys

sys.dont_write_bytecode = True

import json
import logging
import os
from collections import Counter, defaultdict
from contextlib import contextmanager, redirect_stdout, redirect_stderr
from datetime import date
from functools import lru_cache
from html.parser import HTMLParser
from types import SimpleNamespace

from django.conf import settings
from django.db import connection, transaction


NV = "[nao verificado]"
OUT = sys.stdout

EMPRESA_ID = 2
MES, ANO = 11, 2026
HIST_DONOS, HIST_CHAMADOS = 4, 31  # x_4_caso.txt:1
SCHEMAS = ("public", "juliani")


class FalhaDaSonda(BaseException):
    pass


def exigir(condicao, mensagem):
    if not condicao:
        raise FalhaDaSonda(mensagem)


def emitir(evento, **dados):
    print(
        evento,
        json.dumps(dados, ensure_ascii=False, sort_keys=True, default=str),
        file=OUT,
        flush=True,
    )


class SaidaLivreProibida:
    def write(self, texto):
        if texto.strip():
            raise FalhaDaSonda("saida livre interceptada")
        return len(texto)

    def flush(self):
        pass


class ErroSemDadosPessoais:
    def __enter__(self):
        return self

    def __exit__(self, tipo, erro, quadro):
        if tipo is None:
            return False

        if isinstance(erro, FalhaDaSonda):
            raise SystemExit(f"PAREI: {erro}") from None

        while quadro.tb_next is not None:
            quadro = quadro.tb_next

        arquivo = quadro.tb_frame.f_code.co_filename
        raise SystemExit(
            f"PAREI: {tipo.__name__} em "
            f"{os.path.basename(arquivo)}:{quadro.tb_lineno}"
        ) from None


@contextmanager
def vigiar_logs():
    # Envelope S1. Erros best-effort tambem derrubam a sonda.
    # app/core/observ.py:73-94
    anterior = logging.getLogRecordFactory()
    avisos = Counter()

    def fabrica(*args, **kwargs):
        r = anterior(*args, **kwargs)
        if r.exc_info or r.levelno >= logging.ERROR:
            raise FalhaDaSonda(f"erro registrado em {r.filename}:{r.lineno}")

        if (
            r.name == "chamados.materializacao"
            and isinstance(r.args, tuple)
            and r.args
            and r.args[0] == "tipo_marco_divergente"
        ):
            avisos["tipo_marco_divergente"] += 1

        r.levelno = logging.NOTSET - 1
        return r

    logging.setLogRecordFactory(fabrica)
    try:
        yield
    finally:
        logging.setLogRecordFactory(anterior)
        emitir("AVISOS", contagens=dict(avisos))


def guardas():
    # Guardas do x_1. Settings literais da sombra:
    # app/config/settings/sombra.py:49-60
    exigir(
        getattr(settings, "HASNER_SOMBRA", False) is True,
        "HASNER_SOMBRA ausente",
    )
    exigir(
        settings.SETTINGS_MODULE == "config.settings.sombra",
        "settings fora da sombra",
    )
    db = connection.settings_dict
    exigir(
        (db.get("NAME"), db.get("HOST")) == ("sombra", "sombra_db"),
        "conexao fora da sombra",
    )
    exigir(
        set(settings.DATABASES) == {"default"},
        "alias adicional de banco",
    )
    exigir(
        not connection.in_atomic_block and connection.get_autocommit(),
        "a sonda exige transacao propria",
    )

    with connection.cursor() as cur:
        cur.execute("SELECT current_database()")
        exigir(cur.fetchone() == ("sombra",), "banco efetivo incorreto")

    # O DB ja esta conectado. Impede novas conexoes de rede pelo Python.
    # O isolamento de rede do processo continua sendo precondicao.
    def guardar_rede(evento, argumentos):
        if evento in {
            "socket.connect",
            "socket.getaddrinfo",
            "socket.gethostbyname",
            "socket.gethostbyname_ex",
            "socket.gethostbyaddr",
            "socket.sendto",
            "socket.sendmsg",
            "subprocess.Popen",
            "os.system",
        }:
            raise FalhaDaSonda("tentativa de comunicacao externa")

    sys.addaudithook(guardar_rede)


with ErroSemDadosPessoais(), vigiar_logs():
    guardas()

    with redirect_stdout(SaidaLivreProibida()), redirect_stderr(
        SaidaLivreProibida()
    ):
        from django.contrib.auth.models import User
        from django.db.models import Q
        from django.db.migrations.recorder import MigrationRecorder
        from django.template import Context, engines
        from django.utils import timezone
        from django_tenants.utils import schema_context

        from api.login_helpers import is_admin_user
        from chamados.catalogo.motor import (
            COBRANCA,
            ENCERRADOS,
            NAO_FECHADOS,
            TERMINAIS,
            VIAS_ENCERRAMENTO,
            VIA_CASCADE,
            VIA_SISTEMA,
            VIVOS,
            decidir,
        )
        from chamados.juizes import (
            competencia_do_chamado,
            pergunta_respondida,
            pergunta_viva,
            perguntas_vivas_de,
        )
        from chamados.models import (
            ChamadoColaborador,
            DecisaoPergunta,
            DisputaSupervisao,
            FollowupChamado,
            PerguntaDisputa,
            motivo_implausivel_validacao,
        )
        from chamados.services.acoes_chamado import montar_contexto_detalhe
        from chamados.services.disputa_emissao import (
            criar_ou_atualizar_disputa,
            fecho_do_repasse,
        )
        from chamados.services.fio import (
            chamado_que_lista,
            contexto_parcial_fio,
            disputas_do_chamado_em_lote,
            espera_o_texto_do_colaborador,
            montar_chamados_fio,
        )
        from chamados.services.materializacao import (
            _data_em_disputa,
            estado_aplicacao_pergunta,
            espera_declarado_x_gravado,
        )
        from chamados.services.pergunta_no_app import consulta_do_app
        from chamados.services.tarefa_do_dia import (
            aguarda_admin_pela_tarefa,
            exigencia_das_perguntas,
        )
        from chamados.services.trava_do_colaborador import (
            donos_relidos_sob_a_trava,
        )
        from chamados.services.validacao import (
            _e_aceite_de_folga,
            _resposta_de_hora,
            entrega_que_barra_a_validacao,
            fila_validar_classificada,
        )
        from chamados.services.verbos import particionar_verbos
        from chamados.utils import pode_agir_chamado, pode_agir_departamento
        from chamados.views import _is_gestor
        from chamados.views_cobrar import _pode_validar_lote
        from colaboradores.mixins import tem_acao
        from colaboradores.models import Colaborador, Empresa, HistoricoVinculo
        from colaboradores.services.desligamento import (
            _efetivar,
            esta_desligado,
            universo_da_liquidacao,
        )
        from core.models import LogAuditoria
        from ponto.janelas import janela_fechamento
        from ponto.services.declarar_dia import (
            checar_declaracao,
            o_dia_ja_e_folga,
        )

        AGORA = timezone.now()
        HOJE = timezone.localdate(AGORA)
        VIA = PerguntaDisputa.VIA_DESLIGAMENTO

        VERBOS = {
            "validar_pergunta",
            "recusar_pergunta",
            "corrigir_resposta",
        }

        # --------------------------------------------------------------
        # C5 da S1 — mesmos leitores e testemunhas de acao do DP.
        # app/chamados/catalogo/motor.py:26-33
        # app/chamados/juizes.py:2689
        # app/chamados/models.py:426,462
        # --------------------------------------------------------------

        class Forms(HTMLParser):
            def __init__(self, html):
                super().__init__()
                self.forms = []
                self.locais = set()
                self.form = None
                self.feed(html)
                self.close()

            def handle_starttag(self, tag, attrs):
                a = dict(attrs)
                prefixo, _, ref = (a.get("id") or "").partition("-")
                if prefixo == "pergunta" and ref.isdecimal():
                    self.locais.add(int(ref))

                if tag == "form":
                    self.form = {}
                elif (
                    tag == "input"
                    and self.form is not None
                    and a.get("type") == "hidden"
                    and a.get("name") in {
                        "acao",
                        "chamado_id",
                        "pergunta_id",
                        "confirmar_implausivel",
                    }
                ):
                    self.form[a["name"]] = a.get("value", "")

            def handle_endtag(self, tag):
                if tag == "form" and self.form is not None:
                    if self.form.get("acao") in VERBOS:
                        self.forms.append(self.form)
                    self.form = None


        @lru_cache(maxsize=None)
        def card(pk):
            return ChamadoColaborador.objects.select_related(
                "colaborador__empresa"
            ).filter(pk=pk).first()


        def validar_em_leitura(p, confirma):
            # Predicado literal do x_1.
            # app/chamados/services/validacao.py:218-234,755-784
            if (
                not p.respondida
                or DecisaoPergunta.composta(p).validada_em is not None
            ):
                return False

            if not confirma and motivo_implausivel_validacao(p):
                return False

            if _e_aceite_de_folga(p):
                dia, colab = p.data_evento, p.disputa.colaborador
                return bool(dia and (
                    o_dia_ja_e_folga(colab, dia)
                    or checar_declaracao(
                        colaborador=colab, dias=[dia], tipo="folga"
                    )["aceitos"]
                ))

            if entrega_que_barra_a_validacao(p):
                return False

            if _resposta_de_hora(p):
                if espera_declarado_x_gravado(p):
                    return False
                aplicacao = estado_aplicacao_pergunta(p.disputa, p) or {}
                return aplicacao.get("estado") in (
                    "aplicavel", "ja_satisfeita", "aplicada", [nao verificado]
                )

            if p.tipo_resposta == "data_hora" and _data_em_disputa(p):
                return False

            return True


        class PortasDP:
            """
            Reducao do PortasGestor da S1 para sua testemunha de acao.
            Conserva formularios, RBAC, inline, lote e colisao GLPI.
            app/chamados/services/fio.py:161,697
            app/chamados/services/acoes_chamado.py:341
            app/chamados/views_cobrar.py:356
            """

            def __init__(self, user, verbos):
                self.user = user
                self.req = SimpleNamespace(user=user, GET={})
                self.pode_inline = tem_acao(user, "gerir_chamados")
                self.verbos = verbos
                self.lote = (
                    set(fila_validar_classificada()["refs_lote"])
                    if _pode_validar_lote(self.req) is None else set()
                )
                e = engines["django"].engine
                self.tf = e.get_template("chamados/partials/modal_fio.html")
                self.tl = e.get_template("chamados/partials/_pergunta_card.html")

            @lru_cache(maxsize=None)
            def modal(self, colab):
                ctx = contexto_parcial_fio(self.req, colab)
                ctx.pop("pode_conferir_data", None)
                ctx["cor_disputas_map"] = (
                    DisputaSupervisao.cor_map_por_colaborador(colab)
                )
                cards = {ch.pk: ch for ch in ctx["chamados"]}
                eleitas = disputas_do_chamado_em_lote(cards)
                forms = defaultdict(list)
                html = self.tf.render(Context(ctx, use_l10n=False))

                for f in Forms(html).forms:
                    pid, cid = int(f["pergunta_id"]), int(f["chamado_id"])
                    forms[pid].append((cards[cid], eleitas.get(cid), f))

                return forms

            @lru_cache(maxsize=None)
            def local(self, pk):
                ch = card(pk)
                if ch is None or ch.ticket_id_glpi is not None:
                    return set(), defaultdict(list)

                ctx = montar_contexto_detalhe(self.req, ch, True, ())
                visiveis, forms = set(), defaultdict(list)

                for p in ctx["perguntas_disputa"]:
                    html = self.tl.render(
                        Context({**ctx, "perg": p}, use_l10n=False)
                    )
                    tela = Forms(html)
                    visiveis.update(tela.locais)
                    for f in tela.forms:
                        forms[int(f["pergunta_id"])].append(f)

                return visiveis, forms

            @lru_cache(maxsize=None)
            def inline(self, pk):
                ch = card(pk)
                if not (
                    self.pode_inline
                    and self.verbos.get(pk) == "validar"
                    and pode_agir_chamado(self.user, ch)
                ):
                    return set()

                d = disputas_do_chamado_em_lote([pk]).get(pk)
                if d is None or d.colaborador_id != ch.colaborador_id:
                    return set()

                return {p.pk for p in perguntas_vivas_de(d) if p.respondida}

            def tem_acao(self, p, ch):
                pid, d = p.pk, p.disputa
                ancora = chamado_que_lista(p)
                pks = {d.chamado_id, ancora, ch.pk} - {None}
                cards = [card(pk) for pk in sorted(pks)]
                colabs = {d.colaborador_id: d.colaborador}
                acoes = []

                for c in cards:
                    colabs[c.colaborador_id] = c.colaborador
                    if c.ticket_id_glpi is not None:
                        alvo = card(c.ticket_id_glpi)
                        if (
                            alvo is not None
                            and alvo.ticket_id_glpi is None
                            and pid in self.local(alvo.pk)[0]
                        ):
                            pks.add(alvo.pk)

                def aceito(f, c, canal, eleita=None):
                    if c.pk != ancora or not pode_agir_chamado(self.user, c):
                        return False
                    if canal == "local" and not d.aberta:
                        return False

                    acao = f["acao"]
                    if acao == "validar_pergunta":
                        if canal == "fio" and (
                            c.colaborador_id != d.colaborador_id
                            or (
                                not d.aberta
                                and not pergunta_viva(p, hoje=HOJE)
                            )
                        ):
                            return False
                        return validar_em_leitura(
                            p, f.get("confirmar_implausivel") == "1"
                        )

                    if not d.aberta or (canal == "fio" and eleita is None):
                        return False
                    if DecisaoPergunta.composta(p).validada_em is not None:
                        return False
                    if acao == "recusar_pergunta":
                        return p.respondida and not p.fora_do_fato()
                    return p.tipo_resposta == "hora"

                for pk in sorted(pks):
                    for f in self.local(pk)[1].get(pid, ()):
                        acoes.append(aceito(f, card(pk), "local"))
                    acoes.append(
                        pid in self.inline(pk)
                        and validar_em_leitura(p, False)
                    )

                for colab in colabs.values():
                    for c, eleita, f in self.modal(colab).get(pid, ()):
                        acoes.append(aceito(f, c, "fio", eleita))

                acoes.append(pid in self.lote and validar_em_leitura(p, False))
                return any(acoes)


        @lru_cache(maxsize=None)
        def portas_colab(colab):
            # Predicado literal do x_1.
            # app/chamados/services/pergunta_no_app.py:70
            # app/chamados/services/tarefa_do_dia.py:504,525
            # app/chamados/services/fio.py:448
            pendentes = consulta_do_app(colab, agora=AGORA)["pendentes"]
            exigencias = exigencia_das_perguntas(pendentes, AGORA)
            app = set()

            for p in pendentes:
                razao, acoes = exigencias[p.pk]
                if not aguarda_admin_pela_tarefa(
                    razao, acoes, conservado=p.estado == p.RESPONDIDA
                ):
                    app.add(p.pk)

            web = {
                p.pk
                for c in montar_chamados_fio(colab, so_janela=True)
                for p in c.perguntas_disputa
                if p.viva
            }

            user = colab.usuario
            conta_ativa = bool(user and user.is_active)
            app_login = bool(
                conta_ativa
                and colab.situacao == "ativo"
                and colab.empresa.a

[truncado em 20000 de 56217 caracteres]

## 18/12 10:01 · sessao 6090b977c8bf · - · - · origem=Ronald (tmux)

O predicado C5 pode ser repetido com os mesmos leitores da S1, incluindo RBAC da conta DP 654, formulários efetivamente renderizados, validação seca, ações inline/lote e disponibilidade app/web. A versão compacta equivalente foi encaminhada ao agente principal. `app/chamados/services/fio.py:697`, `app/chamados/services/acoes_chamado.py:341`, `app/chamados/views_cobrar.py:356`.

A seleção deve preservar inclusive chamados sem dia conhecido. A competência trancada pode alterar o total observado hoje, pois exclui perguntas vivas antes da avaliação da resposta. `app/chamados/juizes.py:2689`, `app/chamados/juizes.py:1633`, `app/chamados/models.py:426`.

O resultado histórico de 4/31 não identifica os colaboradores e chamados individualmente. A correspondência histórica individual permanece [nao verificado]. A ausência de candidatos atuais exige informar que o caso não foi exercitado.

## 18/12 10:01 · sessao 62bafff08c85 · - · - · origem=Ronald (tmux)

- `ChamadoColaborador.criar(...)` recusa com `None` e `ChamadoColaborador.abrir(...)` com `(None, False)`, ambos registrando `nascimento_desligado_recusado` com porta e módulo. `app/chamados/models.py:1157`, `app/chamados/models.py:998`, `app/chamados/services/trilha_reabertura.py:18`.
- `ch.reabrir()` recusa com `False`. `ch.recusa_da_reabertura()[0]` fundamenta a recusa como `desligado`. `app/chamados/models.py:1438`, `app/chamados/models.py:1468`.
- `criar_ou_atualizar_disputa(dono, ['saida_sem_entrada'], {'data_evento': dia.isoformat()})` recusa com `None`. `app/chamados/services/disputa_emissao.py:684`, `app/chamados/services/disputa_emissao.py:700`, `app/chamados/tests/test_desligado_porta_do_chamado.py:207`.
- A liquidação efetiva ocorre em `_efetivar`, enquanto a porta pública recusa o desligado existente. A liquidação também registra histórico e programa notificação com `on_commit`. `app/colaboradores/services/desligamento.py:57`, `app/colaboradores/services/desligamento.py:208`, `app/colaboradores/services/desligamento.py:267`.
- Contagem igual após rollback não certifica preservação das sequências PostgreSQL. Para impedir seu avanço persistente, é necessário proteger previamente as sequências com reinício transacional ou declarar essa limitação. [nao verificado]

## 18/12 10:01 · sessao 2141c70f8f9a · - · - · origem=Ronald (tmux)

A via `desligamento` cabe no schema previsto antes da 0061. Tem 12 caracteres, enquanto a coluna já comportava 24. A 0061 acrescenta apenas uma opção em `choices`, mantendo tamanho e demais parâmetros. Nenhuma migração cria CHECK enumerando essas opções. Os índices únicos existentes preservam sua condição de incidência. `app/chamados/migrations/0051_decisao_pergunta.py:109-113`, `app/chamados/migrations/0061_via_desligamento.py:7-36`, `app/chamados/migrations/0053_pergunta_unica_por_familia.py:27-33,55-66`.

O schema efetivamente instalado na sombra permanece [nao verificado]. A sonda deve inspecioná-lo e deixar qualquer incompatibilidade falhar alto. A migration 0061 pode permanecer pendente.

A porta pública `executar_desligamento` recusa quem já consta desligado. Para exercitá-la nesses donos, a alteração preparatória de situação deve ficar no mesmo rollback e ser explicitada. `app/colaboradores/services/desligamento.py:57-62,137-185`.

A trilha gera inserções e pode consumir sequências. Contagens iguais demonstram a restauração da quantidade de linhas, enquanto a restauração de sequências exige verificação adicional [nao verificado]. `app/colaboradores/services/desligamento.py:260-269`, `app/core/observ.py:137-153`.

## 18/12 09:52 · sessao bdab669498ac · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

RESUMO: achado 2 | proximo: validar RED, cura e mutantes | onde: app/ponto/motor_calculo_v2.py:745

Cura e testes entregues em arquivos separados. [nao verificado]

- [D9](ponto/motor_calculo_v2.py:745) — prevalece o dia da ata aceita, inclusive com mapa vazio.
- [D10](ponto/motor_calculo_v2.py:2157) — exige a fonte `janela declarada`.
- [D11](ponto/tests/test_intervalo_pre_assinalado.py:1040) — testa desconto parcial de 30 minutos e o controle com entrada já julgada.

O [r.md](r.md:28) contém os gabaritos e os cinco mutantes em blocos diff aplicáveis.

Em D11, a ata é produzida e lavrada pelas funções reais sobre colunas previamente atribuídas. O reconhecimento automático desse caso pela grade está [nao verificado].

Sintaxe e hunks conferidos em memória. Execução dos REDs, suíte e morte dos mutantes [nao verificado]. [nao verificado]

## 18/12 09:51 · sessao 4e2ab1e019e0 · O156 · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 3 | proximo: Code conferir os mutantes c2 e fechar O156 | onde: app/ponto/tests/test_razao_sobra_c11_sem_banco.py:368

## BLOQUEIO — 0

**1. Corte (c) cumprido.** A coluna e o total usam `_minutos_inteiros` sobre o mesmo `pago_h`. O acumulado é inteiro e sua formatação final é feita por `divmod`, sem novo arredondamento. A projeção anterior em duas casas permanece. `app/ponto/services/espelho.py:849`, `app/relatorios/pdf_espelho.py:327-348,618,692,703`

O badge conserva sua fonte, as rubricas conservam seus valores e o TXT continua lendo o fechamento. `app/relatorios/pdf_espelho.py:448,457-470,628-632`, `app/folha/export.py:419-464,828-846`

**2. Origem única preservada.** `folga_paga_do_dia` centraliza a folga trabalhada e a folga-feriado. `pago_do_dia` conserva inclusive a ordem original das somas. `app/ponto/services/dia_pago.py:913-953`

| Leitor | Verificação |
|---|---|
| Tela | Mesmas rubricas e resumo. `app/templates/ponto/espelho.html:39-55,290-314` |
| App | Mesma derivação por `horas_do_dia`. `app/ponto/services/espelho.py:134-139` |
| Ficha | Mesmo resumo. `app/colaboradores/services/ficha.py:200-210` |
| Rescisão | Mesmo coletor. `app/folha/services/rescisao.py:104-124` |
| Lote e avulso | Ambos chegam ao construtor alterado. `app/relatorios/services.py:72,110,267-282`, `app/relatorios/pdf_espelho.py:793,845` |

Os contadores `diff_pdf_x_espelho`, `pdf_x_espelho_divergentes` e `selo_leitores_no_mesmo_numero` operam sobre os dados coletados. As novas linhas existem exclusivamente no desenho da tabela. `app/relatorios/management/commands/diff_pdf_x_espelho.py:85-108`, `app/relatorios/management/commands/pdf_x_espelho_divergentes.py:76-104`, `app/folha/porta_export.py:547-564`

**3. Bordas.**

| Caso | Resultado |
|---|---|
| `pago_h=0` | Travessão e contribuição zero. `app/relatorios/pdf_espelho.py:342,618` |
| Sem lavratura | Travessão e contribuição zero. `app/ponto/services/dia_pago.py:949-952` |
| Somente HE, sem parcela de trabalho | Rubrica HE preservada, contribuição zero. `app/ponto/services/dia_pago.py:907-923,951-953` |
| Cartão sem dias | Conserva a mensagem anterior. `app/relatorios/pdf_espelho.py:695-696` |
| SPAN com rubricas vazias | Quantidade correta de células, última coluna livre para o valor. `app/relatorios/pdf_espelho.py:706,743` |
| Paginação | Cabeçalho repetido e SPAN horizontal. `app/relatorios/pdf_espelho.py:715,743` |

Renderização efetiva de cartão longo com os dois totais atravessando uma quebra de página e o acento em Helvetica-Bold [nao verificado].

**4. Arredondamento da folga.** Com horas normais não negativas, a parcela jamais ultrapassa o total. As duas conversões são monotônicas. Os ramos do motor limitam os minutos trabalhados a zero como mínimo. `app/ponto/services/dia_pago.py:923,953`, `app/ponto/motor_calculo_v2.py:3093,3205,3550`, `app/relatorios/pdf_espelho.py:327-330`

Contraexemplo sintético com normais negativas: −0,01 h de normais mais 1,00 h de folga resulta em 59 minutos trabalhados e 60 minutos de folga. O modelo admite esses valores numericamente. Ocorrência em lavratura legítima ou histórica [nao verificado]. `app/ponto/models.py:331-338,389-394`

**5. RED e c2.** A exigência anterior de quantidade de linhas foi fortalecida. A c2 exige todas as datas publicadas, na ordem, e exatamente uma linha final de total nesse cenário. Duplicar um dia ou omitir o total viola as asserções. `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:364-370`

Os esperados correspondem ao corte, incluindo 153h58, 13h30, 15h45 e 0h02. A fixture de col37 declara expressamente sua natureza sintética e exercita a tabela real. `app/docs/BACKLOG.md:1605`, `app/relatorios/tests/test_janela_exata.py:21-24,80-105`, `app/relatorios/tests/test_pdf_linha_do_dia_e_o_pago.py:191-242`

O anexo x_9 registra 906 testes na candidata com rc=0 e cinco falhas no RED. Os cinco testes possuem asserções capazes de detectar a ausência da cura. Tracebacks exatos e execução efetiva dos mutantes c2 [nao verificado]. [nao verificado]

**6. Escrita e guarda.** A cura acrescenta derivação, projeção e apresentação em memória. A leitura do fechamento continua com `somente_leitura=True`. A emissão conserva seu registro de auditoria preexistente. `app/ponto/services/dia_pago.py:913-953`, `app/ponto/services/espelho.py:798-851`, `app/ponto/services/fechamento.py:2135-2143`, `app/relatorios/pdf_base.py:92-103`

## FILA — 3

1. **Divergência de origem entre coluna e badge.** A O156 resolve a soma apresentada. A causa da divergência monetária continua pendente, conforme o corte. `app/docs/BACKLOG.md:1605`

2. **Diferença preexistente entre leitores.** O detalhe HTML exibe `rubricas.trabalhadas`, enquanto o PDF usa `pago_h` e o app possui sua regra de apresentação para ausência de lavratura. A O156 preserva esses comportamentos. `app/templates/ponto/espelho.html:296-298`, `app/relatorios/pdf_espelho.py:692`, `app/ponto/services/espelho.py:134-139`

3. **Extrator de teste admite chaves de total.** `linhas_do_pdf` pode incluir as chaves `Total` e `Folga`. Seus consumidores atuais consultam datas específicas, portanto não identifiquei regressão nas verificações. `app/ponto/tests/test_razao_sobra_leitores.py:121-129,203-210`

**Limite da verificação:** a cópia contém as alterações examinadas. A autenticação independente do hash Git e o estado da produção ficam [nao verificado].

## 18/12 09:47 · sessao 7c0195f5b2d6 · O317 · construtor · origem=Code

RESUMO: achado 1 | proximo: certificar R14-R18 e os quatro mutantes | onde: app/ponto/services/fechamento.py:2233

## Cura entregue

- D1–D2. O mapa nasce também na competência aberta e recebe a prova produzida pelo escritor no pós-commit. `app/chamados/services/passivo_validado.py:536` · `app/ponto/services/fechamento.py:2239`
- D3. A reutilização exige a conferência dos insumos sob trava. A publicação continua condicionada à lavra completa. `app/ponto/services/fechamento.py:636,1554,2234`
- D4. O mapa permanece restrito ao ato, com restauração dos atributos ao sair do contexto. `app/ponto/registro_batida.py:255-264`
- D5. Renomeação para `lavras_do_ato`, incluindo os repasses da célula, da REGEN e o teste correspondente. `app/ponto/portas/celula.py:1400` · `app/ponto/portas/regen_exportada.py:211` · `app/chamados/tests/test_dia_batida_c1.py:110`

LEI-AKITA: origem=app/chamados/services/passivo_validado.py:536, testemunha=app/ponto/services/fechamento.py:1554, RED=app/chamados/tests/test_o317_b1_lavra_unica.py:747-868, quem-mais-le=app/ponto/registro_batida.py:274 e app/ponto/services/fechamento.py:2234, juizes novos=0, padrao=Single Writer Principle (app/docs/GLOSSARIO.md:12).

## RED-CERTO

| RED | Expectativa | Onde |
|---|---|---|
| R14 | Uma lavra e mensal igual ao recálculo completo | `test_o317_b1_lavra_unica.py:747` |
| R15 | Segunda tentativa recupera a falha e cobre a terceira batida | `test_o317_b1_lavra_unica.py:763` |
| R16 | Feriado alterado exige nova lavra | `test_o317_b1_lavra_unica.py:786` |
| R17 | Uma lavra por ato e nova lavra fora dele | `test_o317_b1_lavra_unica.py:819` |
| R18 | Uma lavra por competência, inclusive compartilhando o mapa | `test_o317_b1_lavra_unica.py:840` |

Sintaxe Python e `git diff --check` conferidos. Os quatro patches passaram em `git apply --check`. Suite, RED e morte efetiva dos mutantes [nao verificado]. [nao verificado]

## Mutantes

**b11_mapa_so_exportada** — R14 deve falhar por duas lavras efetivas. `app/chamados/tests/test_o317_b1_lavra_unica.py:755`

```diff
--- a/app/chamados/services/passivo_validado.py
+++ b/app/chamados/services/passivo_validado.py
@@ -533,7 +533,7 @@
 
     dias_do_par = _dias_do_par(itens)
     titulares = [p.disputa.colaborador for _dia, grupo in dias_do_par for p, _ts, _ in grupo]
-    with acompanhar_lavras_do_ato([colab, *titulares], {}):
+    with acompanhar_lavras_do_ato([colab, *titulares] if exportada else (), {}):
         for dia, grupo in dias_do_par:
             _plantar_o_dia(colab, dia, grupo, user, local, disputas, n_por_disputa)
         if not exportada or not local['plantada']:
```

**b11_chave_sem_lavra** — R15 deve falhar porque a publicação indevida impede a segunda tentativa. `app/chamados/tests/test_o317_b1_lavra_unica.py:779`

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -1549,14 +1549,14 @@
                                         falha_lavra = _e_or
                 if falha_lavra is None and not somente_leitura and avisar_dp:
                     pauta = _publicar_movimento_exportado(colab, mes, ano, motivo_exportada, hash_antes, antes)
+            if lavras_completas is not None and not somente_leitura and not falhou_oraculo:
+                janela = (_data_ini, _data_fim)
+                lavras_completas[(colab.empresa_id, colab.pk, mes, ano)] = {
+                    'janela': [d.isoformat() for d in janela],
+                    'feriados': _feriados_da_lavra(janela, _feriados_lote),
+                }
             if falha_lavra is None:
                 processados += 1
-                if lavras_completas is not None and not somente_leitura and not falhou_oraculo:
-                    janela = (_data_ini, _data_fim)
-                    lavras_completas[(colab.empresa_id, colab.pk, mes, ano)] = {
-                        'janela': [d.isoformat() for d in janela],
-                        'feriados': _feriados_da_lavra(janela, _feriados_lote),
-                    }
                 if pauta is not None and pautas_dp is not None:
                     pautas_dp.append({'mes': mes, 'ano': ano, 'pauta_id': pauta.pk})
             elif propagar_falha:
```

**b11_sem_conferencia_insumos** — R16 deve falhar pela ausência da segunda lavra após a alteração do feriado. `app/chamados/tests/test_o317_b1_lavra_unica.py:814`

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -2231,8 +2231,7 @@
                     opcoes = {'pautas_dp': pautas_do_evento} if serializar or pautas_dp is not None else {}
                     if lavras_do_ato is not None:
                         chave_da_lavra = (atual.empresa_id, colaborador_id, _m, _a)
-                        if lavras_do_ato and _insumos_da_lavra_conferem(
-                                atual, _m, _a, lavras_do_ato.get(chave_da_lavra)):
+                        if lavras_do_ato and chave_da_lavra in lavras_do_ato:
                             competencias.add(chave)
                             continue
                         lavras_do_ato.pop(chave_da_lavra, None)
```

**b11_mapa_sobrevive_ato** — R17 deve falhar porque a prova do primeiro ato impede a lavra do segundo. `app/chamados/tests/test_o317_b1_lavra_unica.py:829`

```diff
--- a/app/chamados/services/passivo_validado.py
+++ b/app/chamados/services/passivo_validado.py
@@ -519,7 +519,7 @@
 
 
 def _trabalhar_o_par(colab, mes, ano, itens, exportada, user, local, disputas, n_por_disputa,
-                     causa=None, *, hoje, agora=None):
+                     causa=None, *, hoje, agora=None, lavras_do_ato={}):
     """UM par (colaborador, competencia) dentro de UM atomic: plantio -> regen -> pauta.
 
     Os tres juntos ou nenhum. Consertar o `FechamentoMensal` e deixar a Pauta de fora e a
@@ -533,7 +533,7 @@
 
     dias_do_par = _dias_do_par(itens)
     titulares = [p.disputa.colaborador for _dia, grupo in dias_do_par for p, _ts, _ in grupo]
-    with acompanhar_lavras_do_ato([colab, *titulares], {}):
+    with acompanhar_lavras_do_ato([colab, *titulares], lavras_do_ato):
         for dia, grupo in dias_do_par:
             _plantar_o_dia(colab, dia, grupo, user, local, disputas, n_por_disputa)
         if not exportada or not local['plantada']:
```

Construção entregue na cópia, sem commit e sem execução do Django. Certificação pendente pela sessão. [nao verificado]

_4166 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
