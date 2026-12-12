# CODEX-ESTADO

> Ultima resposta processada: **12/12/2026 07:22** · publicado em **12/12/2026 07:22** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 12/12 07:22 · sessao 2fe912172fb9 · CANARIO-MODELO · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: voltar ao chat para conciliar o RED7 com a L-031 | onde: app/docs/LEIS.md:79

**DIVERGE no item (1) do aval 2120.** A troca da fonte do lastro cabe no código vivo. Aplicada isoladamente, ela leva o RED7 a **60 min de indenização**, mas a escala da fixture tem `intervalo_indenizavel=False`. A L-031 manda tratar esse cadastro como pré-assinalado, com **0 min de indenização**. O DOIS-BANG-V3 também exige zero nos dois testes desse caso. `app/ponto/motor_calculo_v2.py:3062–3099` · `app/ponto/tests/test_ramo2b_turno_que_cruza.py:185–190` · `app/escala/models.py:108–110` · `app/docs/LEIS.md:79–80` · `app/docs/PROMPTS.md:3667`

1. **Lastro do piso.** A chamada cabe como `minutos, _ = intervalo_cadastrado(self.escala, dia=dia_jornada)`. O motor já recebe `dia_jornada` do cálculo mensal e já usa esse leitor no construtor, ali sem dia. No veto, `minutos > 0` pode substituir o teste de modo e a comparação com `get_default()`. O leitor devolve `(60, 'duracao declarada')` para a duração padrão e para 60 preenchidos. Com uma única pausa do dia, a implementação atual ainda cai nos campos gerais da escala. `app/ponto/motor_calculo_v2.py:899,942–957,2721–2725,3062–3083` · `app/ponto/juiz_batida.py:109–153` · `app/escala/models.py:110`

2. **RED7 e DiaPago.** Pela troca de lastro pedida, a expectativa passa de **0 para 60 min** no subcaso padrão e fica em **90 min** no subcaso de 90 cadastrados. Essa é a consequência de liberar `_intra_minima` no cálculo atual, com zero minutos de pausa na base. O teste `test_RED7_a_cauda_chega_ao_DiaPago` usa a mesma fixture e exige `horas_intra_indenizada == 0`. O lavrador soma os minutos do período divididos por 60, portanto a troca isolada levaria **1 h** à rubrica. `app/ponto/tests/test_ramo2b_turno_que_cruza.py:114–122,267–275,301–313` · `app/ponto/motor_calculo_v2.py:2089–2096,3055–3099` · `app/ponto/services/dia_pago.py:197–210`

3. **Cadastro de indenização.** `TipoEscala.intervalo_indenizavel` é a flag que a L-031 usa para decidir a rubrica. O motor já chama `periodos_do_dia`, que entrega `resp['intervalo']['indenizavel']`. Há, portanto, um caminho pelo leitor existente para seguir a flag sem criar juiz. Hoje o cálculo da supressão usa os minutos e um teste estrutural veda a leitura direta da flag no motor. `app/escala/models.py:106–110` · `app/docs/LEIS.md:79` · `app/ponto/motor_calculo_v2.py:669,3062–3099` · `app/ponto/juiz_batida.py:405–412` · `app/ponto/tests/test_e3_metade_intervalo_cadastrado.py:156–179`

4. **`PeriodoCalculo.c9`.** O motor já carimba o campo com o sinal do juiz antes de encaminhar o período para `periodos` ou `periodos_ft`. `publicar_c9_nos_periodos` é o segundo escritor hoje. Pode passar a ler com `ler_c9(periodo)`, como o calculador já faz, usando o `None` que o campo já tem. O fechamento já encaminha os próprios objetos da fatia. `app/ponto/motor_calculo_v2.py:212,2633–2636,2721–2725,2758–2760` · `app/ponto/turnos.py:214–221,244–257` · `app/ponto/services/fechamento.py:119–121,413–434` · `app/ponto/calculador/alimentacao.py:93–102`

5. **DIFF na sombra.** `bin/sombra.sh --cobre INI FIM` consulta o carimbo e retorna falha se a janela pedida estiver descoberta. `bin/simular_folha.sh par` tira as duas fotos sob a mesma trava, exige cobertura da competência em cada foto e então compara. Cobertura atual, DIFF da c30 e efeito em competência exportada ou guardada seguem [nao verificado]. `bin/sombra.sh:219–233,596–607` · `app/core/sombra_cobertura.py:32–49` · `bin/simular_folha.sh:67–87,91–101`

A decisão pendente é se o RED7 deve lançar **1 h de indenização apesar da flag `False`**, ou se os **60 min** entram como pausa pré-assinalada e a rubrica fica em **0**. O valor do leitor está determinado nos dois casos. A conferência foi somente leitura. Resultado de execução dos testes e confirmação do hash pelo Git [nao verificado]. `app/ponto/juiz_batida.py:150–153` · `app/docs/LEIS.md:79–80` · `app/ponto/tests/test_ramo2b_turno_que_cruza.py:267–275,301–313`

## 12/12 07:20 · sessao de5c0504dff6 · SELOS-LENTOS · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: corrigir a espera falsa de N-vagas e reconciliar a guarda enc_limpa com o inventario | onde: bin/tests/test_codex_n_vagas.sh:249

A guarda `#V:enc_limpa` já existe no wrapper e falta na tabela atual. A checagem soma uma falha mesmo se os 87 mutantes morrerem. A cura de tempo com inventário idêntico deixa esse bloqueio de base. Os tempos informados no pedido e os tempos após as curas ficam [nao verificado]. `bin/codex_pergunta.sh:638` · `bin/tests/test_codex_n_vagas.sh:1149–1239,1275–1276` · `app/docs/RELATO.md:1476`

### 1. Entrada de obra

- **Já faz.** N-vagas prepara um Git uma vez e já roda só o caso designado por mutante. B3 também recorta por caso e guarda um rastro de controle por caso. Censo roda a família inteira por mutante e já tem seis filhos concorrentes *dentro* da prova de topo. Os despachos de mutantes são seriais. `SO_CASOS` já serve ao diagnóstico em N-vagas, Censo e no vizinho `test_codex_pergunta.sh`. `test_mao_unica.sh` tem o molde de controle e mutante por caso. Cache reutilizável entre selos [nao verificado]. `bin/tests/test_codex_n_vagas.sh:60–72,1138–1146,1242–1267` · `bin/tests/test_b3_solta_sozinho.sh:1852–1903` · `bin/tests/test_censo_antes_da_vaga.sh:1278–1283,1624–1670` · `bin/tests/test_codex_pergunta.sh:1314–1317` · `bin/tests/test_mao_unica.sh:225–240`
- **Raio.** A volta intermediária roda a pasta da candidata mesmo quando o seletor recorta o Django. A inteira chamada por `volta_intermediaria.sh --motivo` também passa pela pasta antes de rodar. A inteira chamada diretamente por `suite.sh --motivo`, sem `--volta`, segue para a rota da suíte. Na bateria de host, `timeout --foreground -k 5 300` vale por arquivo e o primeiro vermelho encerra a bateria. A régua também percorre a pasta, em série e sem esse teto no laço. O pre-push chama três selos pelo nome, usa o carimbo da régua e tem arsenal próprio. `bin/volta_intermediaria.sh:37–50` · `bin/suite.sh:255–277,821–827,886–896` · `bin/vizinhos_da_volta.py:27–33` · `bin/suite_impacto.py:267–285` · `bin/suite_impacto_host.sh:5–23` · `bin/regua.sh:128–149` · `bin/pre-push.sh:13–19,37–38,65–73,142–145`

### 2–3. Custo, cura na origem e prova de identidade

**N-vagas — 57 casos, 87 mutantes.** Cada mutante restaura três arquivos, sobe um `python3 -I` para a troca e roda o caso indicado. As chamadas normalmente criam worktrees no Git já montado. M6 faz também `cp -a` para provar a troca de inode. O gargalo visível é a limpeza. `_roda` cria `cap_*` e guarda o retorno em `RC`, `_bg` grava `rc_bg`, e só `_prende` produz `rc_<obra>`. `_solta_todas` usa a captura como se fosse uma chamada presa e pode pagar `300 × sleep 0.1`, cerca de 30 s por captura sem produtor de `rc_<obra>`. Isso acontece também na limpeza após cada mutante. `bin/tests/test_codex_n_vagas.sh:60–72,217–253,276–288,743–769,843–851,1134–1149,1235–1271`

- **Relógios.** Shims com `1800 × 0.1`, sondagens de `0.05` e `0.1`, saúde com `SONO_X=9` e `timeout 5` mutado para `20`, dois FIFOs com `sleep 20`, tetos `45` e `25` e asserção `<15`. Meta de `30` s por padrão, `1` e `2` em casos, e pares prazo/holder `2/8` e `8/2` com `flock -w 60`. Slot `3`, resposta `2`, sleeps de `1.5` e `1`, TERM `1` e coproc `0.5`. No wrapper, o padrão do construtor é `1929` s, as fatias de `flock` são de `1` s e `_KILL_S=30`. `bin/tests/test_codex_n_vagas.sh:102–171,276–280,383–390,462–477,502–510,663–697,753–827,868–880,1088,1124–1129,1190` · `bin/codex_pergunta.sh:158–161,721,919–987,1069–1074`
- **Cura local.** Registrar cada lançamento de `_prende` e limpar pelas chamadas registradas. Vincular a espera ao lançamento evita que um `rc` antigo da mesma obra masque uma trava viva. Conferir os 57 corpos de caso e as 87 tuplas `(tag, de, para, caso, FALHA esperada)` com multiplicidade, além dos 87 executados, das solturas reais e de `teto_estourado` vazio. `bin/tests/test_codex_n_vagas.sh:233–253,276–288,303–1137,1149–1275`

**Censo — 8 famílias na origem, 8 no controle, 168 mutantes.** São 111 `rc`, 21 `pretool`, 7 `topo`, 1 `papel`, 3 `import`, 6 `linha`, 10 `pertenca` e 9 `caminho`. O total de subcasos em unidade única fica [nao verificado]. Cada mutante copia `bin/` inteiro, sobe Python para aplicar a âncora, roda a família inteira e restaura `esteira_vigia.py` compartilhado. O maior multiplicador visível são as 111 repetições de `rc`. Uma passagem verde dessa família lança 201 `--censo`, 48 `--grava-confere` e 14 `git init`, além das consultas Git do pouso. A divisão do tempo por operação fica [nao verificado]. `bin/tests/test_censo_antes_da_vaga.sh:63–104,136–154,193–356,376–909,1630–1670,1672–1980` · `bin/disjuntor.py:3350–3367`

- **Relógios.** `timeout 20` no pretool, injeções e caminho, `timeout 30` nos três `--linha`, `sleep 1` no wrapper falso e `sleep 0.3` em cada um dos quatro papéis. A trava do RELATO tenta `40 × time.sleep(0.05)` sob contenção, e o Git tem prazo `10` s por consulta. `bin/tests/test_censo_antes_da_vaga.sh:924–925,1049,1067,1078,1195–1204,1325,1362,1386,1529` · `app/core/esteira_vigia.py:850–863` · `bin/disjuntor.py:1388–1407`
- **Cura com cobertura integral.** Distribuir as famílias completas e os mutantes em lotes no `TESTE_CPUSET`, padrão `4-7`, com base Git imutável para as montagens repetidas. Cada lote precisa de raiz, `.git`, recibos, saídas e `../app/core` privados. Dois mutantes escrevem nesse último caminho. Manter juntos os seis filhos que disputam o mesmo RELATO. Provar as 184 execuções por família e tupla `(ID, arquivo, âncora, troca, família)`, com a ordem interna, a mesma falha causal e os controles verdes. Manter o código que cita `confere.rc` no arquivo atual, que tem a exceção nominal da guarda de escritor único. Uma mudança simples suficiente para 300 s [nao verificado]. `bin/recursos.sh:41` · `bin/tests/test_censo_antes_da_vaga.sh:29–37,63–104,903–906,1265–1283,1630–1670,1745–1755`

**B3 — 82 casos, 82 controles, 102 mutantes e 26 chamadas de autoprova.** Cada chamada do executor copia os Python de `bin/`, o wrapper, a fixture e `esteira_vigia.py`. A mutação e a comparação sobem um Python cada, além das portas instrumentadas. Cada `_arv` monta Git com 17 invocações, e há uma reinicialização SHA-256 específica. A repetição de Git, Python e instrumentação é a principal hipótese de custo. Sua participação no tempo fica [nao verificado]. `bin/tests/test_b3_solta_sozinho.sh:37–62,322–337,1351–1359,1636–1645,1755–1778,1852–1903,1905–2298`

- **Relógios e cura local.** Estado sob contenção paga `20 × time.sleep(0.05)` e RELATO paga `40 × time.sleep(0.05)`. O Git tem prazo `10` s, e a autoprova injeta `exit 124`. O orçamento de pretool `30` é exercitado com `touch -d '-1 min'`. Preparar uma vez o esqueleto Git comum e copiá-lo com refs, índice e permissões privados. Preservar o Git real dos passos sob shim e a reinicialização SHA-256. Conferir os 82 casos e 82 controles e todas as 128 chamadas de mutantes e sondas por tupla completa, incluindo passo, regra, eventos esperados e veredito do comparador. `bin/tests/test_b3_solta_sozinho.sh:37–62,334,504,553,613–623,769,1852–1903,2137–2146,2245–2298` · `bin/disjuntor.py:379–386,1388–1407` · `app/core/esteira_vigia.py:850–863` · `bin/hook_stop_fila1.py:1053`

### 4. Censo fechado

- **Arquivos a tocar nas curas de tempo.** `bin/tests/test_codex_n_vagas.sh:233–288`, `bin/tests/test_censo_antes_da_vaga.sh:63–104,1630–1670` e `bin/tests/test_b3_solta_sozinho.sh:37–62`. **Os três são JUIZ-FECHADA, opus constrói.** Os três nomeiam `disjuntor.py` e também nomeiam o wrapper ou o hook. A regra lê o texto da candidata e da base. `bin/tests/test_codex_n_vagas.sh:26–29` · `bin/tests/test_censo_antes_da_vaga.sh:24–26` · `bin/tests/test_b3_solta_sozinho.sh:22–25` · `bin/codex_pergunta.sh:293–302,347–357` · `bin/disjuntor.py:4087–4099`
- **Referências literais em código.** `bin/disjuntor.py:171,3343,3755–3756`, `bin/hook_stop_fila1.py:612` e `bin/tests/test_codex_pergunta.sh:155`. Os três também caem na JUIZ-FECHADA, os dois primeiros diretamente e o último por citar o wrapper. Autorreferências em `bin/tests/test_codex_n_vagas.sh:1275–1276` e `bin/tests/test_censo_antes_da_vaga.sh:905`. `bin/codex_pergunta.sh:297–302` · `bin/tests/test_codex_pergunta.sh:16`
- **Referências literais em skills e documentos.** `.claude/skills/codex-e-agentes/SKILL.md:55`, `.claude/skills/fila-e-dossie/SKILL.md:34`, `app/docs/PROMPTS.md:3113,3185`, `app/docs/BACKLOG.md:810,1984,2424`, `app/docs/RELATO.md:745,1127,1271` e `app/docs/RELATO-ARQUIVO.md:44486,55943,58480`.

## 12/12 07:19 · sessao c5ab92211118 · CANARIO-MODELO · leitura · origem=Code

RESUMO: verde 0 | proximo: construtor_c30 e DIFF na sombra antes do opus | onde: app/ponto/motor_calculo_v2.py:3062

# PAR-PELO-TURNO — confere do aval 21:10

**Veredito: CONFERE o item (1) do BLOCO-CONFERIDO-1012-2110.** Os dois defeitos apontados no laudo existem e admitem a correção autorizada pelos Proibidos. `x_aval.txt:1` · `x_final_laudo_c29.md:4–5`

A árvore recalculada em memória coincide com a do laudo, `91f03d3b87777d866b6c5baeb3f6e2579a32beb0`. `x_final_laudo_c29.md:2`

## 1. Leitor do cadastro — CONFERE

Existe `intervalo_cadastrado(tipo_escala, dia=None)`. Recebe o dia do turno e devolve `(minutos, fonte)`. O registro o identifica expressamente como **leitor único do cadastro**, excluído do rol de juízes. `app/ponto/juiz_batida.py:109–153` · `app/core/juizes.py:1214–1218`

Já existe precedente de chamada com dia, `intervalo_cadastrado(tipo_escala, dia=celula.data)`. `app/ponto/juiz_batida.py:389`

O motor dispõe de ambos os argumentos necessários:

- `self.escala` recebe o tipo de escala. `app/ponto/motor_calculo_v2.py:899`
- `calcular_mes` entrega `data_jornada` a `calcular_periodo`, e o próprio veto exige `dia_jornada is not None`. `app/ponto/motor_calculo_v2.py:2721–2725,3027,3063`

**Cura possível:** consultar `intervalo_cadastrado(self.escala, dia=dia_jornada)` no veto e consumir a resposta, retirando a classificação local por `get_default()`, modo e comparação com o padrão. Preservar a precedência do perfil e as condições geométricas do veto. `app/ponto/motor_calculo_v2.py:969–976,3058–3083`

Não precisa mudar a assinatura para receber o dia. Eventual aperfeiçoamento da leitura dos campos pertence à função existente. Criar outra autoridade para decidir se houve cadastro contrariaria o aval. `app/core/juizes.py:1214–1218` · `x_aval.txt:1`

**Ressalva de implementação:** o leitor soma diretamente as pausas do dia quando há mais de uma. Com uma ou nenhuma, consulta os campos gerais. Além disso, duração positiva de 60 recebe a fonte `duracao declarada`, sem distinguir preenchimento deliberado de valor automático. Essa distinção histórica permanece [nao verificado]. O aval permite consumir a resposta existente sem inventar essa distinção. `app/ponto/juiz_batida.py:132–153` · `app/escala/models.py:110,298–308,790–794`

## 2. Origem do piso — CONFERE pela comparação das cópias

| Árvore | Evidência |
|---|---|
| main `0cf69a849` | Chama `_intra_minima(e, duracao)` diretamente quando `duracao > 360`, sem `piso_sem_lastro`. `0cf69a849/app/ponto/motor_calculo_v2.py:3072–3080` |
| PAR c29 `dee0fb5ec` | Introduz `piso_sem_lastro`, a consulta ao default e o veto ao mínimo. `app/ponto/motor_calculo_v2.py:3058–3087` |

O defeito está na diferença da PAR contra a base. Cabe a cura na própria PAR pela regra de origem. `x_confere_c30_x_leis.txt:4` · `x_aval.txt:1`

**Confirmação por `git show`: [nao verificado].** As tentativas nas duas cópias retornaram `fatal: not a git repository`. A comparação direta confirma a diferença entre as árvores. O primeiro commit exato que introduziu o veto permanece [nao verificado]. [nao verificado]

## 3. PeriodoCalculo.c9 — CONFERE

O censo estático encontrou **dois escritores efetivos**.

| Escritor | Evidência |
|---|---|
| `MotorBase.calcular_mes` | Obtém o sinal pelo índice, passa-o ao cálculo e grava `periodo.c9 = c9`. `app/ponto/motor_calculo_v2.py:2633–2636,2721–2725` |
| `publicar_c9_nos_periodos` | Reconstrói o índice e grava `periodo.c9 = sinal` nos períodos normais e de folga trabalhada. `app/ponto/turnos.py:250–257` · `app/ponto/services/fechamento.py:419–422` |

Outras ocorrências relevantes:

- `PeriodoCalculo.c9` declara `None` com `init=False`. É a inicialização do campo. `app/ponto/motor_calculo_v2.py:207–212`
- `_mk` produz `Turno.c9`, fonte original do sinal. `app/ponto/turnos.py:352,367–380`
- O cálculo auxiliar do dia aberto passa `c9=` como argumento, sem atribuir o campo. `app/ponto/motor_calculo_v2.py:2820–2826`
- O auxiliar dos testes repete a chamada ao publicador. `app/ponto/tests/test_motor_he_c9.py:39–47`

**Escolha recomendada para justificar no commit: manter o motor como escritor único de `PeriodoCalculo.c9`.** [nao verificado]

O motor já possui o sinal quando cria o período, antes de separá-lo entre `periodos` e `periodos_ft`. `app/ponto/motor_calculo_v2.py:2721–2725,2758–2760`

A evidência decisiva é o Comercial. Ele chama `super().calcular_mes()` e já lê `ler_c9(p)` para recalcular a HE diária, antes de retornar ao fechamento. Deixar exclusivamente a publicação posterior chegaria tarde para esse consumidor. `app/ponto/motor_calculo_v2.py:3630,3663–3672` · `app/ponto/services/fechamento.py:413–422`

Para tornar o outro lado leitor, retirar a republicação no fechamento e aposentar a atribuição duplicada do publicador. O fechamento compõe os períodos recebidos, e os consumidores já dispõem de `ler_c9(periodo)`. `app/ponto/services/fechamento.py:423–434` · `app/ponto/turnos.py:214–221` · `app/ponto/calculador/alimentacao.py:100–102,416`

A solução conserva o juiz do turno como fonte, sem constante nova ou default adicional. `app/docs/PROMPTS.md:3658` · `x_confere_c30_x_leis.txt:2` · `app/ponto/turnos.py:214–247`

## 4. DIFF na sombra — CONFERE

Existe `bin/sombra.sh --cobre INI FIM`. A função consulta o carimbo e retorna código zero quando há cobertura. `bin/sombra.sh:9–10,219–233,596`

O fluxo `bin/simular_folha.sh par` exige cobertura da competência, produz as duas fotos e executa a comparação. `bin/simular_folha.sh:68–76,91–101`

O laudo registra somente o DIFF antigo de c2/c3. Cobertura atual, DIFF de c29/c30 e integridade da competência guardada ou exportada permanecem [nao verificado]. `x_final_laudo_c29.md:3`

## 5. Contradição com o aval

Nenhuma contradição impeditiva encontrada no item (1) vigente. A leitura do default e os dois escritores são precisamente os defeitos cuja correção foi autorizada. A conferência anterior examinava o aval substituído. `x_aval.txt:1` · `x_confere_c30_x_leis.txt:6` · `x_final_laudo_c29.md:4–5`

### Arquivos previstos para o construtor

| Arquivo | Intervenção prevista |
|---|---|
| `app/ponto/motor_calculo_v2.py:3058–3083` | Corrigir a leitura diária do cadastro e retirar o predicado sobre o default. |
| `app/ponto/motor_calculo_v2.py:2721–2725` | Preservar o escritor único escolhido. |
| `app/ponto/turnos.py:250–257` | Aposentar a escrita duplicada. |
| `app/ponto/services/fechamento.py:419–422` | Retirar a republicação posterior. |
| `app/ponto/tests/test_motor_he_c9.py:39–47,141–150,360–379` | Retirar a republicação do auxiliar e comprovar o sinal diretamente no resultado do motor, inclusive em folga trabalhada. |
| `app/ponto/tests/test_e3_metade_intervalo_cadastrado.py:181–207` | Reforçar a cobertura estrutural do leitor único no veto. |
| `app/ponto/juiz_batida.py:109–153` | Condicional, somente se necessário aperfeiçoar a leitura diária existente. |

Preservar os resultados exigidos pelo B-I28, inclusive os 60 minutos de intra indenizada, o relato único de quatro minutos e a HE zerada. `app/ponto/tests/test_o280_bateria_da_lei.py:5149–5166`

**VEREDITO FINAL: CONFERE — item (1).** Segue para construtor_c30, com escolha do motor justificada no commit e DIFF na sombra antes do opus. Sem juiz novo, constante nova, default fora do juiz ou intervenção na GUARDA_COMPETENCIA. `x_aval.txt:1` [nao verificado]

## 12/12 07:18 · sessao b7d341021f33 · - · - · origem=Ronald (tmux)

- **Censo.** Oito famílias rodadas na origem, as mesmas oito no controle e 168 mutantes. A distribuição é 111 `rc`, 21 `pretool`, sete `topo`, um `papel`, três `import`, seis `linha`, dez `pertenca` e nove `caminho`. Os alvos são 160 em `disjuntor.py`, seis em `hook_stop_fila1.py` e dois em `esteira_vigia.py`. `bin/tests/test_censo_antes_da_vaga.sh:1630-1649,1653-1672,1745-1755,1980`
- **Subcasos e custo.** Uma execução verde da família `rc` lança 201 avaliações `--censo`, 48 escritas `--grava-confere` e 14 `git init`, além de consultas Git reais do pouso. Cada mutante copia `bin/` inteiro, roda Python para exigir uma única ocorrência da âncora, executa a família inteira e restaura o escritor compartilhado. A amplificação do `rc` é o custo dominante inferido, sem perfil medido. `bin/tests/test_censo_antes_da_vaga.sh:63-104,136-154,193-356,376-909,1653-1670`; `bin/disjuntor.py:3350-3367`
- **Outras unidades.** `pretool` tem 41 chamadas, `topo` tem 13 chamadas `pretool` e dois handoffs, `papel` tem quatro wrappers vivos e uma prova de gramática, `import` tem seis chamadas, `linha` tem três, `pertenca` tem 11 CLI e cinco `pretool` além de duas sondas compostas, `caminho` exige 19 `ok`. `bin/tests/test_censo_antes_da_vaga.sh:982-1162,1196-1208,1217-1283,1302-1318,1323-1390,1406-1522,1546-1620`
- **Prazos.** `timeout 20` em `pretool`, injeções e caminho, `timeout 30` em três `--linha`, `sleep 1` no falso wrapper vivo e `sleep 0.3` nos quatro papéis. `topo` dispara seis negativas simultâneas com `wait`. O escritor tenta a trava 40 vezes com `time.sleep(0.05)` só em contenção. O Git do pouso usa o prazo de 10 s por consulta. Os valores 300 e 600 do juiz do censo são janelas de timestamps. `bin/tests/test_censo_antes_da_vaga.sh:924-925,1049,1067,1078,1195-1204,1278-1283,1325,1362,1386,1529`; `app/core/esteira_vigia.py:850-863`; `bin/disjuntor.py:1388-1407,3315,3547,4488,4572`
- **Cura e isolamento.** `SO_CASOS` já recorta famílias para diagnóstico, sem mutantes e com saída 3. O estado-base já é montado uma vez, vive na raiz mutável e é recomposto pelos casos Git e de recibo. Para preservar a matriz integral, ponha famílias completas e tuplas de mutantes em lotes isolados na mesma origem, com `A`, `.git`, recibos, contador, `mut.out` e layout `../app/core` privados. Preserve o grupo de seis filhos usando o mesmo RELATO na prova concorrente. Uma base Git imutável pode economizar preparação para variantes repetidas. Recortar por caso-alvo muda a matriz de execução por mutante e requer preservar a prova, seus pré-requisitos e todos os controles. Compare os IDs dos casos e a tupla completa `(ID, alvo, âncora, substituição, família)`, mais a falha causal de cada mutante e os controles verdes. O tripwire só exclui este nome e `bin/disjuntor.py`, portanto mantenha os literais `confere.rc` no selo atual. Tempo abaixo de 300 s [nao verificado]. `bin/tests/test_censo_antes_da_vaga.sh:29-37,63-104,116-154,672-733,903-906,1278-1283,1624-1670,1745-1755`; `bin/hook_stop_fila1.py:867-904`

## 12/12 07:17 · sessao 4957b3596495 · - · - · origem=Ronald (tmux)

**B3.** São 82 casos ordinários, repetidos em 82 controles instrumentados, 102 mutantes de produto e 26 chamadas de autoprova com 19 nomes distintos. O argumento opcional `bin` roda só os 82 ordinários. O caminho normal já executa cada mutante no caso que ele mira e compara com o controle gravado uma vez por caso. Os laços são seriais. `bin/tests/test_b3_solta_sozinho.sh:1351–1359,1636–1645,1852–1903,1905–2136,2145–2298`

Cada uma das 210 chamadas ao executor copia `bin/*.py`, `codex_pergunta.sh`, a fixture e `esteira_vigia.py`. As mutações também abrem um Python para substituir a âncora e outro para comparar os rastros. As portas instrumentadas abrem processos Python pelo shim e executam utilitários de log. Cada `_arv` recria o repositório com 17 invocações Git e copia o transcript. Um caso também recria `.git` em SHA-256. A multiplicação de Git, Python e shim é a principal hipótese de custo. A divisão real do tempo é [nao verificado]. `bin/tests/test_b3_solta_sozinho.sh:37–62,322–337,1743–1799,1857–1877`

A trava de estado forçada paga até `20 × time.sleep(0.05)`, e a do RELATO paga até `40 × time.sleep(0.05)`. Git tem `B3_GIT_PRAZO_S = 10`, e a autoprova de prazo injeta `exit 124`. O freio `ORC_PRETOOL_S = 30` é vencido com `touch -d '-1 min'`. `bin/tests/test_b3_solta_sozinho.sh:504,553,613–623,769,2245–2262`; `bin/disjuntor.py:379–386,1388–1407`; `app/core/esteira_vigia.py:853–863`; `bin/hook_stop_fila1.py:1053`

Cura menor no próprio selo: montar uma vez a base Git de `_arv` e copiar a fixture integral para cada uso, com `.git`, índice, refs, permissões e arquivos de sessão privados. Preservar a reinicialização SHA-256. A alternativa com mais margem é paralelizar só os 102 mutantes ordinários no `TESTE_CPUSET`, com controles prontos, ambiente mutável privado e autoprovas em série. Para provar equivalência, comparar os 82 casos, 82 controles e as tuplas de todas as 128 chamadas com mutação ou sonda, incluindo âncora, troca, caso, passo, eventos esperados e regra. Preservar os resultados das autoprovas e o comparador de rastros. Tempo abaixo de 300 s [nao verificado]. `bin/tests/test_b3_solta_sozinho.sh:37–62,322–337,1723–1745,1852–1903,2137–2146,2275–2298`; `bin/recursos.sh:41`

O selo entra na JUIZ-FECHADA por nomear `disjuntor.py` e `hook_stop_fila1.py`. O vizinho `test_mao_unica.sh` tem o mesmo recorte por caso e um controle por caso. O cache incremental de B3 pertence ao código testado. `bin/codex_pergunta.sh:293–303`; `bin/tests/test_b3_solta_sozinho.sh:23–25,1360–1363,1636`; `bin/tests/test_mao_unica.sh:225–240`; `bin/disjuntor.py:1337–1353`

## 12/12 07:17 · sessao 032d8c0aa93c · CANARIO-MODELO · leitura · origem=Code

RESUMO: vermelho | proximo: voltar ao chat sem executar | onde: app/ponto/motor_calculo_v2.py:3062

**Veredito: DIVERGE nos itens 1 e 3.**

1. `intervalo_cadastrado(tipo_escala, dia=None)` existe em `app/ponto/juiz_batida.py:109`. O registro a chama de leitor único do cadastro e explica que ela não é juiz novo (`app/core/juizes.py:1214-1218`). Mas o motor chama essa função sem passar o dia (`app/ponto/motor_calculo_v2.py:942-943`); portanto, o piso atual não lê o cadastro com o dia como pede o aval. Além disso, `piso_sem_lastro` consulta o `get_default()` diretamente no motor (`app/ponto/motor_calculo_v2.py:3062-3079`). Passar `dia_jornada` ao leitor existente seria mudança no leitor/chamada existente, sem exigir juiz novo; essa alteração ainda não está na árvore. (`app/ponto/juiz_batida.py:109-123`; `app/ponto/motor_calculo_v2.py:942-943`)

2. **Nascimento na c29:** `[nao verificado]`. O comando `git show` não pôde ser confirmado porque o diretório atual não é um repositório Git. A cópia viva contém o veto e a leitura do default (`app/ponto/motor_calculo_v2.py:3062-3079`), mas isso não prova se o trecho surgiu na c29 ou já existia na base `0cf69a849`.

3. Há dois escritores de `PeriodoCalculo.c9`: o motor atribui `periodo.c9 = c9` ao calcular o período (`app/ponto/motor_calculo_v2.py:2721-2725`), e `publicar_c9_nos_periodos` também atribui o sinal (`app/ponto/turnos.py:250-257`), função chamada pelo fechamento (`app/ponto/services/fechamento.py:419-422`). O motor já tem `c9` no momento em que cria o período, o que indica que ele poderia ser o escritor natural (`app/ponto/motor_calculo_v2.py:2721-2725`); o código vivo, porém, não elege um escritor único. Para o outro passar a ler, teria de deixar de atribuir `periodo.c9` e consumir o valor publicado pelo escritor escolhido; a implementação dessa mudança é `[nao verificado]`. A evidência examinada mostra leitura de `get_default()` em outro campo, no veto do item 1 (`app/ponto/motor_calculo_v2.py:3069`), mas não confirma default ou constante nova para `c9` `[nao verificado]`.

4. Existe `bin/sombra.sh --cobre INI FIM`: o uso está documentado e a opção é despachada pelo script (`bin/sombra.sh:9-10`, `bin/sombra.sh:596`). Isso confirma a existência do comando, não que um DIFF tenha sido executado.

5. O aval é contradito pelo código vivo: o veto usa `get_default()` fora do leitor (`app/ponto/motor_calculo_v2.py:3062-3079`), e há duas atribuições a `periodo.c9` (`app/ponto/motor_calculo_v2.py:2724-2725`; `app/ponto/turnos.py:255-257`).

A árvore não foi alterada. Como `git show` não foi verificável e os itens 1 e 3 divergem, não listo arquivos para o construtor tocar nem recomendo execução.

## 12/12 07:16 · sessao 0cae5acf1a90 · CANARIO-MODELO · leitura · origem=Code

RESUMO: verde | proximo: construtor preparar cura e DIFF na sombra | onde: app/ponto/motor_calculo_v2.py:3062

**Veredito: CONFERE**, com uma limitação na verificação do item 2: a comparação com a cópia indicada como base sustenta que o veto nasceu na PAR, mas não foi possível confirmá-la por `git show`, pois esta cópia não tem metadados Git. A identidade da base por Git fica **[nao verificado]**. ([Motor da cópia atual](/home/ronald/codex_ws/dee0fb5ec4b999bed2dc196bdfd1112b8c695f5c/app/ponto/motor_calculo_v2.py:3062); [motor da cópia indicada como base](/home/ronald/codex_ws/0cf69a849a0c799e84fa6b66188422678cc8a67e/app/ponto/motor_calculo_v2.py:3075))

1. **Leitor do cadastro.** `intervalo_cadastrado(tipo_escala, dia=None)` já existe, recebe o dia e retorna minutos e fonte. O registro o chama de leitor único do cadastro e diz expressamente que não é um juiz. O veto pode chamar esse leitor com `dia_jornada`, sem `get_default()` e sem criar outro juiz; a assinatura já aceita o dia. Se for necessário mudar a resposta ou a assinatura, a mudança pode ser feita no leitor existente, sem nascer outro juiz. ([Leitor](/home/ronald/codex_ws/dee0fb5ec4b999bed2dc196bdfd1112b8c695f5c/app/ponto/juiz_batida.py:109); [registro](/home/ronald/codex_ws/dee0fb5ec4b999bed2dc196bdfd1112b8c695f5c/app/core/juizes.py:1214); [veto](/home/ronald/codex_ws/dee0fb5ec4b999bed2dc196bdfd1112b8c695f5c/app/ponto/motor_calculo_v2.py:3062))

   Há uma limitação que a cura precisa considerar: o leitor usa diretamente as pausas do dia quando há **mais de uma**; com uma só, passa aos campos gerais. Também retorna `duracao declarada` para duração positiva, inclusive 60. O motor hoje chama o leitor sem dia na inicialização e depois usa `get_default()` no veto. Essas são características do código atual a corrigir ou considerar, não uma contradição com o desenho autorizado. ([Leitor](/home/ronald/codex_ws/dee0fb5ec4b999bed2dc196bdfd1112b8c695f5c/app/ponto/juiz_batida.py:129); [inicialização](/home/ronald/codex_ws/dee0fb5ec4b999bed2dc196bdfd1112b8c695f5c/app/ponto/motor_calculo_v2.py:942); [veto](/home/ronald/codex_ws/dee0fb5ec4b999bed2dc196bdfd1112b8c695f5c/app/ponto/motor_calculo_v2.py:3069))

2. **Origem do veto.** Na cópia indicada como base, a condição chama `_intra_minima` diretamente; na atual existe o bloco `piso_sem_lastro`. Isso sustenta a cura na PAR, sujeita à ressalva sobre `git show` acima. ([Base](/home/ronald/codex_ws/0cf69a849a0c799e84fa6b66188422678cc8a67e/app/ponto/motor_calculo_v2.py:3075); [atual](/home/ronald/codex_ws/dee0fb5ec4b999bed2dc196bdfd1112b8c695f5c/app/ponto/motor_calculo_v2.py:3062))

3. **Escritor de `PeriodoCalculo.c9`.** O censo de atribuições encontrou dois: `calcular_mes` e `publicar_c9_nos_periodos`. A declaração inicial `None` é inicialização do campo; `_mk` grava o sinal em `Turno.c9`, que é a fonte, não uma terceira atribuição a `PeriodoCalculo.c9`. ([Campo](/home/ronald/codex_ws/dee0fb5ec4b999bed2dc196bdfd1112b8c695f5c/app/ponto/motor_calculo_v2.py:212); [motor](/home/ronald/codex_ws/dee0fb5ec4b999bed2dc196bdfd1112b8c695f5c/app/ponto/motor_calculo_v2.py:2721); [publicador](/home/ronald/codex_ws/dee0fb5ec4b999bed2dc196bdfd1112b8c695f5c/app/ponto/turnos.py:250); [fonte](/home/ronald/codex_ws/dee0fb5ec4b999bed2dc196bdfd1112b8c695f5c/app/ponto/turnos.py:352))

   O motor é o escritor natural: ele já tem o índice e o sinal quando cria o período e os usa no cálculo. O outro caminho pode deixar de atribuir o campo e ler o período já carimbado; é preciso verificar a cobertura dos períodos normais e de folga trabalhada ao implementar. A escolha não exige, por si, default fora do juiz nem constante nova. ([Índice](/home/ronald/codex_ws/dee0fb5ec4b999bed2dc196bdfd1112b8c695f5c/app/ponto/motor_calculo_v2.py:2633); [criação e escrita](/home/ronald/codex_ws/dee0fb5ec4b999bed2dc196bdfd1112b8c695f5c/app/ponto/motor_calculo_v2.py:2721); [publicador](/home/ronald/codex_ws/dee0fb5ec4b999bed2dc196bdfd1112b8c695f5c/app/ponto/turnos.py:250))

4. **Sombra.** Existe `bin/sombra.sh --cobre INI FIM`; ele consulta o carimbo e retorna sucesso se houver cobertura. `simular_folha.sh par` tira duas fotos e compara, com guarda de cobertura da competência em cada foto. A realização de DIFF para c29 permanece **[nao verificado]**; o laudo fornecido relata somente DIFF anterior. ([Cobertura](/home/ronald/codex_ws/dee0fb5ec4b999bed2dc196bdfd1112b8c695f5c/bin/sombra.sh:219); [opção](/home/ronald/codex_ws/dee0fb5ec4b999bed2dc196bdfd1112b8c695f5c/bin/sombra.sh:596); [guarda](/home/ronald/codex_ws/dee0fb5ec4b999bed2dc196bdfd1112b8c695f5c/bin/simular_folha.sh:68); [par](/home/ronald/codex_ws/dee0fb5ec4b999bed2dc196bdfd1112b8c695f5c/bin/simular_folha.sh:91); `x_final_laudo_c29.md:3`, dado fornecido)

5. **Contradição com o aval.** A inspeção não encontrou contradição que impeça o desenho do item 1: os dois escritores e o `get_default()` são precisamente situações que o aval manda curar, e o leitor com parâmetro de dia já existe. A nomenclatura “juiz” deve ser lida com a distinção do registro: ele é o **leitor único do cadastro**. ([Registro](/home/ronald/codex_ws/dee0fb5ec4b999bed2dc196bdfd1112b8c695f5c/app/core/juizes.py:1214); `x_aval.txt:1`, dado fornecido)

Arquivos previstos para o construtor: [motor_calculo_v2.py](/home/ronald/codex_ws/dee0fb5ec4b999bed2dc196bdfd1112b8c695f5c/app/ponto/motor_calculo_v2.py:3062), sobretudo o veto a partir de **3062** e a escrita de C9 em **2721–2725**; [turnos.py](/home/ronald/codex_ws/dee0fb5ec4b999bed2dc196bdfd1112b8c695f5c/app/ponto/turnos.py:250) e possivelmente [fechamento.py](/home/ronald/codex_ws/dee0fb5ec4b999bed2dc196bdfd1112b8c695f5c/app/ponto/services/fechamento.py:419), conforme a adaptação do publicador; [juiz_batida.py](/home/ronald/codex_ws/dee0fb5ec4b999bed2dc196bdfd1112b8c695f5c/app/ponto/juiz_batida.py:109) somente se a resposta existente precisar mudar. Arquivos de teste necessários: **[nao verificado]**.

Nenhum arquivo foi criado ou alterado; não executei a obra nem o DIFF. **[nao verificado]** [nao verificado]

## 12/12 07:16 · sessao 76145a9db167 · - · - · origem=Ronald (tmux)

**N-vagas.** São 57 casos e 87 mutantes. A base Git temporária é preparada uma vez. Cada mutante restaura três arquivos, aplica a alteração com um `python3 -I`, roda só o caso indicado e limpa as vagas. As chamadas do caso normalmente fazem `git worktree add`. M6 ainda copia a worktree com `cp -a` para testar a troca de inode. `SO_CASOS` é um recorte diagnóstico que sai 3 quando verde. Há processos concorrentes dentro dos cenários e execução serial entre casos e entre mutantes. `bin/tests/test_codex_n_vagas.sh:43–79,217–219,241–247,743–748,843–851,1134–1146,1149–1275`.

**Gargalo.** `_solta_todas` trata toda captura como chamada presa e chama `_solta`, que espera `300 × sleep 0.1` por `rc_<obra>`. `_roda` grava o status apenas em `RC`, os casos de cpuset fazem chamadas síncronas de leitura sem `rc_<obra>`, e `_bg` usa `rc_bg`. Cada captura dessas ainda presente na limpeza provoca cerca de 30 s de espera sem produtor para o arquivo. Doze ocorrências são demonstráveis no caminho base previsto em reuso, carga, janela, health, health_lento, cpuset (duas), comum, provisao, lease_pid, normaliza e fim_motivo. A limpeza também ocorre entre mutantes. Participação no tempo medido e tempo após a cura [nao verificado]. `bin/tests/test_codex_n_vagas.sh:233–253,284–288,346–351,372–421,448–453,609–635,743–769,1260`.

**Demais literais.** Portão com `SONO_X=9`, `timeout 5` e mutante `timeout 20`. FIFOs com `sleep 20`, `timeout 45`/`25` e asserção `<15`, esperas de 20 s acionadas pelos mutantes bloqueantes. Meta com 30 s padrão, 1 s em meta_ocupada, 2 s em M6, pares prazo 2/holder `sleep 8` e prazo 8/holder `sleep 2` em fecho_meta, com `flock -w 60` no holder. Slot com `TIMEOUT_X=3`, resposta com `TIMEOUT_X=2`, e `sleep 1.5`, `1.5`, `1` e `1`+`1` nos casos M5/pausar. TERM fake usa `sleep 1`, coproc usa `sleep 0.5`. Shims e holders têm 1800 sondagens de `sleep 0.1`, `_livres` tem 100, `_ate_abriu` tem 150 e `_fim_bg` usa 100 por fase. O wrapper construtor tem `TIMEOUT` padrão de 1929 s, fatias de `flock -w 1` em gate/slot/resposta e `_KILL_S=30`. O `time.sleep(30)` de `_ABRE_PY` mantém o fd vivo até reabrir, quando o wrapper mata o helper. `bin/tests/test_codex_n_vagas.sh:102,113,127,139,162,171,194,201,276–280,317–318,383–386,463–477,502–510,663–667,675–697,753–768,772–827,868–880,1088,1124–1129,1190,1202,1213` e `bin/codex_pergunta.sh:158–161,202–216,721,919–921,937–961,981–987,1069`.

**Cura e identidade.** Mexer só no rastreamento de lançamentos de `_prende` e na iteração de `_solta_todas`, associando cada espera ao lançamento que pode gravar seu `rc_<obra>`. Preservar `_fim_bg`, a soltura real, os tetos, a prova das travas e a limpeza antes de reprovisionar. O risco é um lançamento tardio ou um rc antigo para a mesma obra mascarar um processo preso. A prova estática compara a sequência dos 57 casos, deixa seus corpos intactos e compara as 87 tuplas completas `(tag,de,para,caso,FALHA)` com multiplicidade. A prova futura exige cada rótulo de morte, 87 executados, zero falhas de base e ausência de `teto_estourado`. O arquivo está em JUIZ-FECHADA pelos nomes `codex_pergunta.sh`, `disjuntor.py`, `codex_admissao.py` e `codex_vagas.conf`. `bin/tests/test_codex_n_vagas.sh:3–7,27–29,233–253,276–288,303–1133,1134–1275` e `bin/codex_pergunta.sh:293–302`.

## 12/12 07:15 · sessao 9fb0032c7891 · CANARIO-MODELO · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: voltar ao chat sem executar | onde: app/ponto/juiz_batida.py:150

1. **Leitor e piso.** `intervalo_cadastrado(tipo_escala, dia=None)` já recebe o dia, chama `pausas_do_dia(dia)` e tem um chamador que passa `dia=celula.data`. A autoridade é o cadastro. `core/juizes.py` identifica a função como seu leitor único. O veto pode chamar esse mesmo leitor com `dia_jornada`, que já chega a `calcular_periodo`. A assinatura atual aceita a chamada, e eventual ampliação seria no próprio leitor. Hoje o motor lê o cadastro sem dia na inicialização e usa `get_default()` no veto. `app/ponto/juiz_batida.py:109`, `app/ponto/juiz_batida.py:132`, `app/ponto/juiz_batida.py:389`, `app/core/juizes.py:1214`, `app/ponto/motor_calculo_v2.py:942`, `app/ponto/motor_calculo_v2.py:2723`, `app/ponto/motor_calculo_v2.py:3069`

   **A troca direta da chamada deixa o lastro sem resposta.** O leitor só usa diretamente as pausas do dia quando há mais de uma. Com uma ou nenhuma, volta aos campos gerais. Também devolve a mesma resposta, `(60, 'duracao declarada')`, para o `60` informado e para o `60` vindo do default. O cadastro aceita o valor informado e grava o mesmo campo, e o `save()` deriva o modo pela presença de janela. Uma mudança de assinatura pode levar um dado que exista até o leitor. Uma fonte que preserve a origem desses 60 minutos no cadastro atual ficou [nao verificado]. `app/ponto/juiz_batida.py:132`, `app/ponto/juiz_batida.py:135`, `app/ponto/juiz_batida.py:142`, `app/ponto/juiz_batida.py:150`, `app/escala/services/cadastro_tipo.py:240`, `app/escala/models.py:110`, `app/escala/models.py:790`

2. **Origem do veto.** Na cópia da base `0cf69a849`, `duracao > 360` chama `_intra_minima` diretamente. Na cópia c29, `piso_sem_lastro` passa a condicionar a chamada. Isso confirma a diferença entre as duas cópias. O `git show` falhou em ambas com `not a git repository`. A confirmação pelo histórico Git ficou [nao verificado]. [Base, motor:3075](/home/ronald/codex_ws/0cf69a849a0c799e84fa6b66188422678cc8a67e/app/ponto/motor_calculo_v2.py:3075) · `app/ponto/motor_calculo_v2.py:3062`, `app/ponto/motor_calculo_v2.py:3082`

3. **Escritores de `PeriodoCalculo.c9`.** Encontrei duas atribuições no código da cópia. `MotorBase.calcular_mes` lê o sinal, passa `c9=` ao cálculo e grava `periodo.c9` no retorno. `publicar_c9_nos_periodos` refaz a consulta ao índice e grava nos períodos normais e de folga trabalhada depois do cálculo da fatia. O auxiliar de teste chama esse mesmo publicador. A declaração de `PeriodoCalculo.c9` já fornece `None` com `init=False`, e o juiz do turno carimba `Turno.c9`, que é a fonte do sinal. `app/ponto/motor_calculo_v2.py:212`, `app/ponto/motor_calculo_v2.py:2721`, `app/ponto/motor_calculo_v2.py:2725`, `app/ponto/services/fechamento.py:413`, `app/ponto/services/fechamento.py:422`, `app/ponto/turnos.py:250`, `app/ponto/turnos.py:375`, `app/ponto/tests/test_motor_he_c9.py:46`

   **O motor é o escritor natural.** Já tem o índice e o sinal antes de calcular o par, e grava antes de encaminhar o período para `periodos` ou `periodos_ft`. O fechamento pode retirar a chamada de republicação e compor os períodos já carimbados. Quem precisar do sinal lê `ler_c9(periodo)`, como o calculador já faz. Isso usa o `None` existente e dispensa constante nova ou default novo. A duplicidade atual é a condição que o aval manda corrigir. `app/ponto/motor_calculo_v2.py:2636`, `app/ponto/motor_calculo_v2.py:2721`, `app/ponto/motor_calculo_v2.py:2758`, `app/ponto/services/fechamento.py:422`, `app/ponto/services/fechamento.py:427`, `app/ponto/turnos.py:214`, `app/ponto/calculador/alimentacao.py:100`, `x_aval.txt:1`

4. **Sombra.** `bin/sombra.sh --cobre INI FIM` existe e verifica a janela pelo carimbo. `bin/simular_folha.sh par` tira as duas fotos sob a mesma trava e compara. Cada foto exige `--cobre-competencia`. O laudo fornecido registra DIFF de c2/c3. Cobertura atual, DIFF de c29 e hash da competência exportada ou guardada ficaram [nao verificado]. `bin/sombra.sh:219`, `bin/sombra.sh:596`, `bin/simular_folha.sh:68`, `bin/simular_folha.sh:91`, `x_final_laudo_c29.md:3`

5. **Contradição que bloqueia o aval.** A leitura por dia existe, mas o retorno atual não distingue duração declarada de default quando ambos valem 60. A premissa que falta é uma fonte de lastro para essa distinção. Os dois escritores de C9 têm uma resolução indicada pelo código, e a porta da sombra existe. `x_aval.txt:1`, `app/ponto/juiz_batida.py:150`, `app/escala/models.py:110`, `app/ponto/motor_calculo_v2.py:2725`, `bin/sombra.sh:596`

**DIVERGE no item 1.** Voltar ao chat sem executar a obra, conforme o aval. `app/ponto/juiz_batida.py:150`, `x_aval.txt:1`

## 12/12 07:14 · sessao b069e13d691c · CANARIO-MODELO · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: voltar ao chat para decidir o tratamento dos 60 min sem origem comprovada | onde: app/ponto/motor_calculo_v2.py:3069

1. **Intervalo cadastrado.** `intervalo_cadastrado(tipo_escala, dia=None)` existe, recebe o dia do turno e consulta `pausas_do_dia`. O registro o identifica como leitor único do cadastro. O veto já tem `dia_jornada`, então pode chamar `intervalo_cadastrado(self.escala, dia=dia_jornada)` com a assinatura atual, sem `get_default()` no motor. Ajustar a assinatura ou o retorno para expor informações do cadastro seria alterar o leitor existente. `app/ponto/juiz_batida.py:109`, `app/ponto/juiz_batida.py:132`, `app/core/juizes.py:1214`, `app/ponto/motor_calculo_v2.py:3063`

   **A leitura atual é insuficiente para o veto.** Ela usa diretamente as pausas do dia quando há mais de uma e, nos demais casos, cai nos campos gerais. Tanto o `60` informado no cadastro quanto o `60` do default chegam ao leitor como `(60, 'duracao declarada')`. O motor hoje trata ambos como sem lastro. Uma troca direta pela resposta do leitor trataria ambos como declarados. A existência de um dado que distinga a origem dos dois valores para registros já gravados ficou [nao verificado]. `app/ponto/juiz_batida.py:135`, `app/ponto/juiz_batida.py:142`, `app/ponto/juiz_batida.py:150`, `app/escala/services/cadastro_tipo.py:240`, `app/escala/models.py:110`, `app/escala/models.py:790`, `app/ponto/motor_calculo_v2.py:3069`

2. **Origem do piso.** `git show` confirmou que a base `0cf69a849` chama `_intra_minima` diretamente e que `dee0fb5ec` contém o veto. O veto nasceu na própria PAR, na **c21** (`a43124a94`), e a comparação com `get_default()` entrou na **c25** (`7f7bd7510`). A c29 é a cópia conferida. A premissa de que a cura cabe na PAR confere. `0cf69a849:app/ponto/motor_calculo_v2.py:3075`, `a43124a94:app/ponto/motor_calculo_v2.py:3095`, `7f7bd7510:app/ponto/motor_calculo_v2.py:3069`, `app/ponto/motor_calculo_v2.py:3062`, `x_aval.txt:1`

3. **Escritores de `PeriodoCalculo.c9`.** Encontrei duas atribuições ao campo. O motor lê o sinal antes de `calcular_periodo` e o grava no retorno, antes de encaminhar o objeto para `periodos` ou `periodos_ft`. `publicar_c9_nos_periodos` percorre as duas listas depois do cálculo e grava novamente o sinal obtido dos mesmos turnos do juiz. `_mk` produz o sinal em `Turno.c9`. O `None` da dataclass é o estado inicial de `PeriodoCalculo.c9`. `app/ponto/motor_calculo_v2.py:212`, `app/ponto/motor_calculo_v2.py:2721`, `app/ponto/motor_calculo_v2.py:2758`, `app/ponto/turnos.py:250`, `app/ponto/turnos.py:375`, `app/ponto/services/fechamento.py:413`

   **O motor é o escritor natural.** Ele já tem o sinal quando calcula o par. O fechamento pode retirar a republicação e entregar os períodos aos consumidores que já usam `ler_c9(periodo)`. Isso reutiliza o leitor e o estado inicial existentes, sem criar constante ou default. O auxiliar de teste também chama o publicador depois do motor. `app/ponto/motor_calculo_v2.py:2633`, `app/ponto/motor_calculo_v2.py:2721`, `app/ponto/services/fechamento.py:420`, `app/ponto/turnos.py:214`, `app/ponto/calculador/alimentacao.py:100`, `app/ponto/calculador/regras.py:408`, `app/ponto/tests/test_motor_he_c9.py:39`

4. **DIFF na sombra.** `bin/sombra.sh --cobre INI FIM` existe e confere a janela pelo carimbo. `bin/simular_folha.sh par` faz duas fotos sob a mesma trava, exige cobertura em cada foto e compara os resultados. O laudo fornecido registra DIFF de c2/c3. DIFF da c29 e cobertura atual da sombra ficaram [nao verificado]. `bin/sombra.sh:219`, `bin/sombra.sh:596`, `bin/simular_folha.sh:68`, `bin/simular_folha.sh:91`, `x_final_laudo_c29.md:3`

5. **Proibidos.** O `get_default()` no motor é o ponto que contraria o aval na cópia. A comparação Git com a base mostra que a alteração em `fechamento.py` está na publicação de C9, fora da definição de `GUARDA_COMPETENCIA`. A integridade dos dados das competências guardadas ficou [nao verificado]. `x_aval.txt:1`, `app/ponto/motor_calculo_v2.py:3069`, `app/ponto/services/fechamento.py:39`, `app/ponto/services/fechamento.py:419`, `x_final_laudo_c29.md:3`

**Veredito: DIVERGE no item 1.** A chamada com o dia é viável. A cura do veto ainda depende de definir como tratar os 60 minutos cuja origem o leitor atual não distingue. `app/ponto/juiz_batida.py:150`, `app/ponto/motor_calculo_v2.py:3069`, `x_aval.txt:1`

## 12/12 07:01 · sessao 706d263890b7 · CANARIO-MODELO · leitura · origem=Code

RESUMO: achado 10 | proximo: devolver as divergencias ao chat antes da proxima volta do construtor | onde: x_avais.txt:2-6

# PAR-PELO-TURNO — CONFERE-NOITE-1112-0020

**Base da conferência.** Usei o LEIS vivo, que acrescenta as duas linhas da L-031 antes da L-032. A numeração abaixo considera essas inserções. `x_leis_vivo.md:79-83` · `app/docs/LEIS.md:79-81`

A identificação independente do hash pelo Git ficou [nao verificado]. Os resultados da c36 são atribuídos ao laudo anexado, sem reprodução das sondas. `x_logs_PAR-PELO-TURNO_verif_c36_r.md:23`

## 1. COMBOIO-ESCOPO-1112-0015

### CONFERE — substituição e autoria das regras

O 0015 substitui integralmente o 2335 e declara a INTERVALO escritora única das regras de intervalo. A L-007 exige «UM ESCRITOR POR ESTADO». O aval anterior TRES-ESCONDIDAS também atribui o desconto à INTERVALO. `x_avais.txt:1-3` · `x_leis_vivo.md:65` · `app/docs/PROMPTS.md:3651`

O recebimento efetivo dos textos pelos verificadores c44 e pelo construtor ficou [nao verificado].

### DIVERGENCIA 1 — item (a) × invariante (c) do 2130

- **0015:** «batida a menor pela L-031 complemento», com supressão sem tolerância. `x_avais.txt:2`
- **2130:** «indenizacao SO pela flag intervalo_indenizavel». `x_avais.txt:6`
- **L-031 complemento:** «qualquer que seja `TipoEscala.intervalo_indenizavel`; a flag decide so o intervalo NAO BATIDO». `x_leis_vivo.md:80`

Com cadastro de 60, pausa de 59 e flag `False`, o complemento dá **1 minuto**. A leitura irrestrita da invariante (c) dá **zero**. O 0015 declara permanecer dentro das quatro invariantes. `x_avais.txt:1,4,6`

### DIVERGENCIA 2 — item (a) × cálculo da cópia

A lei citada existe e confirma literalmente «SUPRIMIDO = DEVIDO - BATIDO, sem tolerancia». `x_avais.txt:2` · `x_leis_vivo.md:80`

| Cadastro / batido | L-031 complemento | Cópia, com piso de 60 |
|---|---:|---:|
| 30 / 20 | 10 | 40 |
| 60 / 51 | 9 | 0 |
| 60 / 59 | 1 | 0 |

A cópia usa `max(self.intrajornada_cadastrada, piso_intervalo_art71(previsto))` e `TOLERANCIA_INTRA_MIN = 10`. O calculador também conserva piso e tolerância. `app/ponto/motor_calculo_v2.py:69,2082-2084,3080-3085,3286-3290,3540-3542` · `app/ponto/calculador/regras.py:824-829,856-865`

É diferença expressamente reconhecida pelo complemento como trabalho da INTERVALO. `x_leis_vivo.md:80`

### DIVERGENCIA 3 — cadastro de 30/60 × outros valores declarados

O aval e o complemento enumeram **30 ou 60 minutos**. O próprio aval menciona um esperado de **600/0/90** transferido para a INTERVALO. `x_avais.txt:2-3` · `x_leis_vivo.md:80`

A cópia reconhece **90 minutos** de janela cadastrada e admite precedência de perfil com **45 minutos**. `app/ponto/tests/test_e3_metade_intervalo_cadastrado.py:56-59,105-113` · `app/ponto/motor_calculo_v2.py:961-968,2082-2084`

**Ambiguidade:** o texto da batida a menor não declara o tratamento dos cadastros fora de 30/60. Na fixture com template 60 e override 90, a c36 registrou **600/0/60**. `x_logs_PAR-PELO-TURNO_verif_c36_r.md:8,21`

### DIVERGENCIA 4 — item (b) × leitura da flag e pergunta

A L-031 existe e confirma «`True` = indeniza so o suprimido; `False` = pre-assinalado, sem HE e sem indenizacao, e a batida faltante vira PERGUNTA». `x_avais.txt:2` · `x_leis_vivo.md:79`

A mesma linha registra que a leitura foi adiada até cadastro com trilha. O motor declara que não lê a flag, e o teste estrutural exige essa ausência. `x_leis_vivo.md:79` · `app/ponto/motor_calculo_v2.py:925-930` · `app/ponto/tests/test_e3_metade_intervalo_cadastrado.py:156-178`

Há ainda duas respostas distintas quanto à pergunta. A pausa fixa incompleta produz pergunta, enquanto o ramo de duração livre declara «Nao vira `perguntas`». O teste exige **70 minutos cadastrados e zero perguntas**. `app/ponto/juiz_batida.py:390-409` · `app/ponto/tests/test_o62_pausa_sem_marco_no_dia.py:75-88`

A existência da trilha exigida para os cadastros de produção ficou [nao verificado].

### CONFERE — item (c), SDF

A L-031 (SDF) existe e determina «0 min de intrajornada indenizada», batida ou não, mediante cadastro da escala. Sem cadastro, a regra não entra. A L-006 exige cadastro com nome e leitor. `x_avais.txt:2` · `x_leis_vivo.md:64,81`

A origem registrada da linha ainda menciona o 2335 substituído, mas seu conteúdo coincide com o 0015. `x_leis_vivo.md:81` · `x_avais.txt:1-2`

Cadastro SDF vigente, lista de pessoas e incidência efetiva da CCT por empresa [nao verificado].

### DIVERGENCIA 5 — item (d) × L-033

- **Aval:** «pendencia ou cadastro ausente [...] vira "nao sei" visivel no dia e a porta do export barra com a lista». `x_avais.txt:2`
- **L-033:** «FURO SO DE INTERVALO NAO TRAVA A FOLHA», com entrada e saída batidas e pergunta aberta sem bloquear. `x_leis_vivo.md:83`
- **Código:** a retenção reconhece a exceção de `FURO_PARCIAL` exclusivamente de pausa. `app/folha/export.py:1238-1247,1295-1299`

A c36 relata o caso 12×36, **720 trabalhados**, cadastro 60, flag `False`, dia julgado e ausência de ata de intervalo. A pendência levou HE e intra a `nao_decide`. `x_logs_PAR-PELO-TURNO_verif_c36_r.md:13`

**Ambiguidade:** o item (d) não delimita se a pergunta do item (b) integra a pendência que barra a exportação. `x_avais.txt:2`

### DIVERGENCIA 6 — item (d) × referência `folha/views.py:182`

A referência existe. As linhas 182–183 chamam `_recalc` com `somente_leitura=True, retornar_objeto=True`. `app/folha/views.py:182-183`

Entretanto, o aval associa essa referência à garantia de que cadastro ausente «nunca tira o colab do mensal nem do TXT». A porta pode barrar a geração antes da leitura, e a classificação posterior decide quem entra. `x_avais.txt:2` · `app/folha/views.py:136-140,187-191`

Com trabalhado zero, pelo menos duas batidas apuráveis e nenhum previsto na competência, existe a classificação `status = 'fora'`, `motivo = 'cadastro_zero'`. Também existe exclusão por `furo_espelho`. `app/folha/export.py:1018,1040,1058-1089`

**Ambiguidade:** a referência não demonstra a garantia universal do aval nem distingue ausência de cadastro de intervalo da ausência de cadastro de jornada. `x_avais.txt:2` · `app/folha/export.py:1075-1086`

### CONFERE — piso do par interno curto

O piso geométrico é **15 minutos**. O caso `S01:00/E01:02` está literalmente no teste, com **60 minutos indenizados**, em contraposição aos 58 do cálculo antigo. `x_avais.txt:2` · `app/ponto/turnos.py:478-482,525-529` · `app/ponto/tests/test_bug100_intra_da_autoridade.py:81-99`

A execução e o alcance da AUDITA-252 ficaram [nao verificado].

### DIVERGENCIA 7 — escopo da PAR × contrato V6 e resultado c36

O 0015 determina que todo intervalo volte à base na PAR e diz que «A PAR fica so com dia do par, falta/DSR [...] pendencia no partido e publicacao sem veredito». `x_avais.txt:3`

O contrato V6 conserva também o pareamento das antecipações e prorrogações, separador por classe, substituição do corte previsto + 4 h pela C9, limite de 26 h, Gestão de HE, 29 casos e negativos. `x_backlog_linha.txt:1` · `app/docs/PROMPTS.md:2852` · `x_logs_PAR-PELO-TURNO_DOSSIE_dossie_d1.md:97-98,106-115`

**Ambiguidade:** o «só» não explicita se restringe os ajustes desta volta ou redefine a entrega inteira da PAR. `x_avais.txt:3` · `x_backlog_linha.txt:1`

O laudo c36 registra efeitos de intervalo ainda presentes na PAR, incompatíveis com a ordem de retorno à base.

| Caso | Base → c36 | Evidência |
|---|---:|---|
| Partido, HE100 de feriado | 720 → 660 min | `x_logs_PAR-PELO-TURNO_verif_c36_r.md:8` |
| Partido, HE semanal | 360 → 60 min | `x_logs_PAR-PELO-TURNO_verif_c36_r.md:8` |
| Pausa na cauda | 60 → 40 min indenizados | `x_logs_PAR-PELO-TURNO_verif_c36_r.md:10` |
| Comercial agregado | 0 → 20 min indenizados | `x_logs_PAR-PELO-TURNO_verif_c36_r.md:10` |
| Dois vãos de 5 min | 120 → 60 min indenizados | `x_logs_PAR-PELO-TURNO_verif_c36_r.md:11` |

O desconto da pausa para essa obra também diverge da atribuição expressa à INTERVALO no item 3 do TRES-ESCONDIDAS. `app/docs/PROMPTS.md:3651` · `x_avais.txt:2-3`

### DIVERGENCIA 8 — pendência no partido × célula soberana

O aval mantém «pendencia no partido» na PAR, enquanto reserva as regras de intervalo à INTERVALO. `x_avais.txt:2-3`

A L-020 declara «dia + marcos sao DADO com DNA congelado». O leitor do vínculo devolve `()` quando existe célula sem marcos de pausa. Outro teste exige **zero** para o dia fixo sem pausa, mesmo havendo **60** no cadastro geral. `x_leis_vivo.md:71` · `app/escala/models.py:1193-1219` · `app/ponto/tests/test_o62_pausa_sem_marco_no_dia.py:105-116`

O laudo c36 relata que o partido, com vínculo do dia sem pausa e template 12h–14h15, descontou **135 minutos** e publicou **585 trabalhados**. `x_logs_PAR-PELO-TURNO_verif_c36_r.md:15`

**Ambiguidade:** «pendência no partido» não identifica quais ausências de informação constituem pendência e quais correspondem à declaração soberana de dia sem pausa. `x_avais.txt:3` · `app/ponto/juiz_batida.py:412-419`

### CONFERE — reais, Domínio e integração

A proibição de mexer na base em reais coincide com a L-031 complemento. A cópia publica `horas_intra_indenizada` e entrega `intrajornada_diurna` em horas. `x_avais.txt:4` · `x_leis_vivo.md:80` · `app/ponto/services/fechamento.py:1243` · `app/folha/export.py:462`

O caso integrado **60/59 → 1** coincide com a fórmula do complemento. Sua execução e a tabela do verif_c44 item 10 ficaram [nao verificado]. `x_avais.txt:4` · `x_leis_vivo.md:80`

## 2. COMBOIO-PELA-REGRA-1012-2130

### CONFERE — autorização do motor e invariante (a)

O `! motor_calculo_v2.py LIVRE dentro do escopo de cada obra` satisfaz a exigência de aval explícito. A emenda da L-126 retirou o motor dos caminhos proibidos ao construtor. `x_avais.txt:6` · `CLAUDE.md:119` · `x_leis_vivo.md:149`

«Nenhum juiz novo» coincide com a L-002, a L-011 e a autoridade registrada para a pergunta do turno da batida. `x_avais.txt:6` · `x_leis_vivo.md:60,69` · `app/core/juizes.py:216`

### DIVERGENCIA 9 — invariante (b) × data civil na cópia

O aval proíbe «nenhuma data civil como fallback» e declara «sem dia julgado = "nao sei"». A L-085 atribui a jornada ao dia de início, inclusive para DSR e feriado. `x_avais.txt:6` · `x_leis_vivo.md:119`

A cópia conserva três caminhos contrários.

| Sítio | Texto do código |
|---|---|
| Filtro da ata | `_dmap.get(localizar(e), localizar(e).date())` — `app/ponto/motor_calculo_v2.py:730-735` |
| Dia do par avulso | `return (_dia_t or _ent.date()), _dia_t` — `app/ponto/motor_calculo_v2.py:1047-1054` |
| Cálculo mensal | `_dia_turno_juiz.get(entrada_local, entrada_local.date())` — `app/ponto/motor_calculo_v2.py:2660-2663` |

O laudo c36 confirma que o filtro civil pode eliminar o par **06h00–06h30** antes da publicação da pendência. `x_logs_PAR-PELO-TURNO_verif_c36_r.md:6`

### DIVERGENCIA 10 — invariantes (a)/(b) × atribuição posicional e herança

A PAR exige o julgamento pelas duas pontas. O 2130 proíbe juiz novo e dia presumido. `x_avais.txt:3,6`

A L-115 declara a última batida como saída posicional depois de pausa fechada. Seu texto não declara um novo dia para o par formado. `x_leis_vivo.md:155` · `app/ponto/turnos.py:621-625,680-687`

No exemplo `08E 12S 13E 17E`, o laudo c36 registra dois abertos, **13h e 17h**, mas o R3 publica `(13h,17h): D`. Na cópia, o caminho correspondente calcula o crédito e o atribui ao aberto. `x_logs_PAR-PELO-TURNO_verif_c36_r.md:5` · `app/ponto/motor_calculo_v2.py:2811-2822,2835-2848`

Há ainda diferenças de limite e atribuição na herança.

- O corte RAMO2 declara «intervalo menor que 6 h entre pares = mesma jornada» no feriado. `x_cortes_obra.txt:658`
- A cópia usa `0 <= _gap_h <= 6` e admite `data_jornada = _prev_dj`. `app/ponto/motor_calculo_v2.py:2665-2691`
- O laudo relata o segundo par **D+1 08h–12h** julgado em D+1 e contabilizado em D. `x_logs_PAR-PELO-TURNO_verif_c36_r.md:6`

**Ambiguidade:** o aval não individualiza o alcance da herança diante do dia já publicado para as duas pontas. O limite de exatamente **6 h** também difere entre corte e código. `x_avais.txt:3,6` · `x_cortes_obra.txt:658` · `app/ponto/motor_calculo_v2.py:2667`

### CONFERE — falta, DSR e saída órfã

A L-088 distingue falta de furo em aberto. A L-085 vincula o DSR ao dia da jornada. A cópia calcula falta pelo previsto dos dias obrigatórios sem trabalho e sem justificativa. `x_leis_vivo.md:119,122` · `app/ponto/motor_calculo_v2.py:2870-2874,2888-2912`

O laudo c36 registra o contraexemplo da c35 fechado, com **11 h de falta e um DSR perdido**. A saída órfã é anomalia fora dos períodos no adaptador da cópia. `x_logs_PAR-PELO-TURNO_verif_c36_r.md:3` · `app/ponto/adaptador_motor.py:60-70`

O «não sei» da atribuição de dia também é distinto do zero declarado no fechamento para dia sem turno pareado, matéria específica das L-102 e L-103. `x_leis_vivo.md:130-131` · `app/escala/utils.py:2210-2216`

### CONFERE — parte da invariante (c)

A L-032 manda que «o intervalo CADASTRADO sempre sai da jornada». O art. 58 §1º aparece na cópia como referência de tolerância de marcação **5/10**, separada da intrajornada. A regra de tolerância pelo cadastro também proíbe à TOLERANCIA mexer em `TOLERANCIA_INTRA_MIN`. `x_leis_vivo.md:82` · `app/ponto/motor_calculo_v2.py:52-69` · `app/docs/PROMPTS.md:3635`

A restrição da indenização exclusivamente à flag corresponde à **DIVERGENCIA 1**. A confirmação externa do texto legal e da CCT ficou [nao verificado].

### CONFERE — escritor único da C9

O requisito de um escritor para `PeriodoCalculo.c9` coincide com a L-007. O dossiê identifica o escritor da geometria e o caminho de lavratura da C9. `x_avais.txt:6` · `x_leis_vivo.md:65` · `x_logs_PAR-PELO-TURNO_DOSSIE_dossie_d1.md:77`

Na cópia, `PeriodoCalculo` ainda não declara `c9`. O carimbo de separação pelo teto e a lavratura existente estão em outros sítios. `app/ponto/motor_calculo_v2.py:207-266` · `app/ponto/turnos.py:185-195` · `app/ponto/services/teto_na_lista.py:68,110-117`

O escritor único de `PeriodoCalculo.c9` é confirmado pelo laudo c36, sem confirmação independente nessa versão. `x_logs_PAR-PELO-TURNO_verif_c36_r.md:23`

### CONFERE — GUARDA_COMPETENCIA e DINHEIRO

A proibição de tocar a guarda coincide com a L-113 × DINHEIRO 2. A única chave declarada na cópia é **(9, 2026)**, condicionada à exportação da empresa. `x_avais.txt:6` · `x_leis_vivo.md:158` · `app/ponto/services/fechamento.py:39-53,1866-1878`

O dossiê conserva a instrução de Pauta DP sem regravar exportada. A lei viva distingue a exportada guardada da exportada sem guarda, cujo recálculo genérico permanece previsto. O V6 proíbe tocar exportada nesta obra. `x_logs_PAR-PELO-TURNO_DOSSIE_dossie_d1.md:117` · `x_leis_vivo.md:157-158` · `app/docs/PROMPTS.md:2852`

Nenhum dos dois avais contém autorização expressa de apply em competência guardada. `x_avais.txt:1-6`

### CONFERE — invariante (d), ordem e pronto

DIFF na sombra e Opus final antes do pouso coincidem com o contrato de mão única. A TOLERANCIA permanece depois do comboio. `x_avais.txt:4,6` · `x_backlog_linha.txt:1` · `x_leis_vivo.md:149` · `app/docs/PROMPTS.md:3635`

O 0015 nomeia DIFF da competência **11**, empresas **2, 3 e 4**, mais lista SDF. O registro anterior da INTERVALO nomeia **10/11/12** e reversão SHA. A dispensa expressa das demais competências ou da reversão ficou [nao verificado]. `x_avais.txt:4` · `app/docs/PROMPTS.md:3419`

A L-114 distingue certificado pela bateria de impacto pelo DIFF. O contrato da PAR mantém **29 casos**, negativos e antes × depois. `x_leis_vivo.md:156` · `x_backlog_linha.txt:1`

---

**Fechamento: 10 DIVERGENCIAS.** Os pontos de conflito estão nas regras de intervalo, na abrangência da pendência, na referência do TXT, na delimitação da PAR e na autoridade do dia do par. `x_avais.txt:1-6` · `x_logs_PAR-PELO-TURNO_verif_c36_r.md:3-15`

Produção, prova integral dos 29 casos, DIFF integrado, cadastro SDF, Opus final e ordem efetiva de pouso [nao verificado]. `x_logs_PAR-PELO-TURNO_DOSSIE_dossie_d1.md:8` · `x_logs_PAR-PELO-TURNO_verif_c36_r.md:23` [nao verificado]

Entrega exclusivamente nesta resposta, respeitando a restrição de somente leitura. Nenhum `r.md` foi criado.

## 12/12 06:55 · sessao 9110f09e85ae · CANARIO-MODELO · leitura · origem=Code

RESUMO: achado 4 | proximo: devolver as divergencias ao chat antes da proxima volta do construtor | onde: app/docs/LEIS.md:79

## Aval 1 — COMBOIO-ESCOPO-1112-0015

1. **DIVERGÊNCIA — intervalo batido a menor.** O aval define suprimido como devido menos batido, sem tolerância. A LEIS viva também diz isso em L-031 (complemento), mas o BACKLOG vigente da obra INTERVALO diz “batido curto = como hoje”; o código mantém tolerância de 10 minutos. [x_avais.txt:2] [app/docs/LEIS.md:80] [app/docs/BACKLOG.md:2863] [app/ponto/motor_calculo_v2.py:68-69] [app/ponto/motor_calculo_v2.py:3080-3086]

2. **DIVERGÊNCIA — testes e bloqueios de intervalo atribuídos à PAR.** O aval manda retirar da PAR os casos de intervalo. O relatório de verificação c36 ainda registra como bloqueios da PAR deltas de intervalo batido, desconto no partido e pendência de intervalo. Isso também conflita com o próprio escopo do aval, que deixa a PAR apenas com pendência no partido e publicação sem veredito. [x_avais.txt:2] [x_logs_PAR-PELO-TURNO_verif_c36_r.md:2-3] [nao verificado]

3. **DIVERGÊNCIA — referências de código do relatório c36.** O relatório c36 atribui `dia_julgado` e atribuição posicional ao motor e cita `app/ponto/motor_calculo_v2.py:2878,3105,3311`. Na cópia, 2878 está no cálculo de DSR, enquanto 3105 está no tratamento de intrajornada; essas linhas não sustentam, por si, a afirmação de atribuição posicional do dia do par. [x_logs_PAR-PELO-TURNO_verif_c36_r.md:1-2] [app/ponto/motor_calculo_v2.py:2878] [app/ponto/motor_calculo_v2.py:3105]

4. **DIVERGÊNCIA — estado “verde” versus bloqueios.** O BACKLOG declara c36 verde, mas o relatório c36 anexo declara três bloqueios. Os dois registros não concordam sobre o estado da mesma volta. [x_backlog_linha.txt:1] [x_logs_PAR-PELO-TURNO_verif_c36_r.md:1] [nao verificado]

## Aval 2 — COMBOIO-PELA-REGRA-1012-2130

1. **DIVERGÊNCIA — alcance de L-031.** O aval diz que cadastro decide o desconto da pausa pré-assinalada e que indenização depende somente da flag. L-031 viva distingue pausa batida a menor, indenizada pelo suprimido independentemente da flag, de intervalo não batido, decidido pela flag; o aval 1 também preserva essa distinção e a regra SDF. [x_avais.txt:3] [app/docs/LEIS.md:79-80] [x_avais.txt:2]

2. **DIVERGÊNCIA — regra de tolerância no código.** O aval apresenta L-031, L-032 e CLT art. 58, §1º como invariantes para a PAR. A cópia ainda aplica tolerância de 10 minutos ao suprimido nos ramos de cálculo; isso não corresponde à regra de batida curta sem tolerância descrita no complemento vivo de L-031. [x_avais.txt:3] [app/docs/LEIS.md:80] [app/ponto/motor_calculo_v2.py:3080-3086] [app/ponto/motor_calculo_v2.py:3286-3292]

3. **CONFERE — forma de construção e invariantes gerais.** “Nenhum juiz novo”, nenhum default fora do juiz, nenhum fallback por data civil e um escritor para `PeriodoCalculo.c9` são coerentes com o contrato do dossiê, que exige dia julgado, instante e escritor único; o dossiê identifica `PeriodoCalculo.c9` em um ponto escritor. [x_avais.txt:3] [x_logs_PAR-PELO-TURNO_dossie_d1.md:4,6]

**Limite da conferência:** os arquivos anexos `x_avais.txt`, `x_backlog_linha.txt` e `x_logs_PAR-PELO-TURNO_verif_c36_r.md` não existem como arquivos locais nesta cópia; as citações desses anexos apontam para o material fornecido na solicitação. A confirmação independente do hash e do estado Git está [nao verificado].

## 12/12 06:54 · sessao ccad3814ff06 · CANARIO-MODELO · leitura · origem=Code

RESUMO: achado 3 | proximo: devolver as divergencias para conferencia | onde: x_avais.txt:2

Não gravei `r.md`: a instrução de somente leitura impede criar o arquivo. A conferência segue abaixo. A identidade Git da cópia com o hash informado está [nao verificado]: a cópia não contém metadados Git acessíveis. O `x_leis_vivo.md` foi conferido pelo texto fornecido; ele contém dois itens L-031 que não aparecem no LEIS da cópia em [app/docs/LEIS.md:79](/home/ronald/codex_ws/effbd15e44a89011d33a5620407b7ad195525e00/app/docs/LEIS.md:79). A numeração das linhas dos anexos é a do texto fornecido.

1. **DIVERGÊNCIA — bloqueio de exportação por pendência.** O aval de escopo diz que “pendencia ou cadastro ausente” vira “nao sei” e que “a porta do export barra com a lista” (`x_avais.txt:2`). A L-033 diz que, com entrada e saída batidas e faltando somente batida de intervalo, o dia é “PAGAVEL” e a pergunta segue aberta “sem bloquear” (`x_leis_vivo.md:84`). A abrangência de “pendencia” inclui ou exclui esse furo específico: o aval não distingue os casos. [não verificado]

2. **DIVERGÊNCIA — alcance da flag na pausa batida a menor.** O aval 2130 diz “indenizacao SO pela flag intervalo_indenizavel” (`x_avais.txt:6`). O aval de escopo manda aplicar o complemento da L-031 à pausa batida a menor (`x_avais.txt:2`); esse complemento diz que a pausa curta indeniza o suprimido “qualquer que seja” a flag, que decide “so o intervalo NAO BATIDO” (`x_leis_vivo.md:81`). Os dois textos não delimitam igualmente a aplicação da flag.

3. **DIVERGÊNCIA — referência para mensal e TXT.** O aval associa a afirmação de que pendência ou cadastro ausente nunca tira o colaborador do mensal nem do TXT a `folha/views.py:182` (`x_avais.txt:2`). Na cópia, [app/folha/views.py:182](/home/ronald/codex_ws/effbd15e44a89011d33a5620407b7ad195525e00/app/folha/views.py:182) inicia uma chamada de recálculo em leitura; a classificação aparece em [app/folha/views.py:187](/home/ronald/codex_ws/effbd15e44a89011d33a5620407b7ad195525e00/app/folha/views.py:187), e os IDs que entram são selecionados pelo status em [app/folha/views.py:191](/home/ronald/codex_ws/effbd15e44a89011d33a5620407b7ad195525e00/app/folha/views.py:191). A linha citada não demonstra a regra afirmada.

**Aval COMBOIO-ESCOPO-1112-0015**

- **CONFERE — batida a menor.** Cadastro de 30 ou 60 minutos, suprimido igual ao devido menos o batido e ausência de tolerância correspondem ao complemento da L-031 (`x_avais.txt:2`; `x_leis_vivo.md:81`).
- **CONFERE — intervalo não batido.** `True` indeniza o suprimido; `False` significa pré-assinalado, sem indenização, com pergunta pela batida faltante. A L-031 contém essas cláusulas e também diz “sem HE” para `False` (`x_avais.txt:2`; `x_leis_vivo.md:79`).
- **CONFERE — SDF.** Zero minuto indenizado, reconhecimento por cadastro e adiamento quando não há cadastro correspondem à L-031 SDF (`x_avais.txt:2`; `x_leis_vivo.md:82`).
- **CONFERE — divisão de escopo.** O aval tira da PAR as regras e testes de intervalo e os atribui à INTERVALO; preserva na PAR o dia do par, falta/DSR, pendência no partido e publicação sem veredito (`x_avais.txt:3`). A linha viva do backlog registra o V6, os 29 casos, negativos e comparação em sombra (`x_backlog_linha.txt:1`). [nao verificado]
- **CONFERE — piso curto.** O aval explicita que `S01:00/E01:02` continua valendo 60, não 58 (`x_avais.txt:2`). A origem integral de AUDITA-252 e uma prova independente desse exemplo estão [não verificado].
- **Ambíguo [não verificado].** “Esperado 600/0/90” aparece sem identificação dos três campos e da fixture; o verificador c36 registra, em outra fixture descrita, `600 trabalhados, 0 descontados e 60 indenizados` (`x_avais.txt:3`; `x_logs_PAR-PELO-TURNO_verif_c36_r.md:7`). A equivalência entre os cenários está [não verificado].
- **CONFERE — fechamento declarado.** O aval exige verificador sem bloqueio em cada obra, merge integrado, DIFF de sombra por empresa 2, 3 e 4, lista SDF e opus final (`x_avais.txt:4`). A L-114 exige bateria de cenários pela regra e distingue certificado de DIFF de impacto (`x_leis_vivo.md:156`). A aprovação efetiva, o DIFF e o opus final estão [não verificado].

**Aval COMBOIO-PELA-REGRA-1012-2130**

- **CONFERE — juiz e escritor únicos.** O aval proíbe juiz novo e exige um escritor para `PeriodoCalculo.c9` (`x_avais.txt:6`). A L-002 exige que os leitores usem a mesma autoridade; a L-007 exige um escritor canônico por estado (`x_leis_vivo.md:60`; `x_leis_vivo.md:65`). O verificador c36 relata um escritor de C9, porém a identidade dos commits daquela comparação está [não verificado] (`x_logs_PAR-PELO-TURNO_verif_c36_r.md:25`). [nao verificado]
- **CONFERE — dia não julgado.** “Nenhuma data civil como fallback” e “sem dia julgado = nao sei” estão expressos no aval (`x_avais.txt:6`). A L-085 atribui a jornada ao dia de início, inclusive para DSR (`x_leis_vivo.md:119`). O relatório c36 descreve atribuição posicional e efeitos de data civil ainda presentes na implementação examinada; isso é achado sobre a construção, não uma contradição textual do aval (`x_logs_PAR-PELO-TURNO_verif_c36_r.md:5`).
- **CONFERE — L-031 e L-032, com a divergência 2 acima.** A L-031 decide o não batido pela flag; a L-032 diz que o intervalo cadastrado sai da jornada (`x_leis_vivo.md:79`; `x_leis_vivo.md:83`). O texto legal da CLT art. 58 § 1º citado pelo aval não foi fornecido e está [não verificado] (`x_avais.txt:6`).
- **CONFERE — GUARDA_COMPETENCIA e dinheiro.** O aval proíbe tocar a guarda e pede DIFF em sombra e opus final antes do pouso (`x_avais.txt:6`). A L-113 × DINHEIRO 2 distingue competências com linha na guarda das demais e exige DIFF publicado antes de ato de frota (`x_leis_vivo.md:158`). A declaração da guarda no código da cópia está em [app/ponto/services/fechamento.py:39](/home/ronald/codex_ws/effbd15e44a89011d33a5620407b7ad195525e00/app/ponto/services/fechamento.py:39); o estado de produção está [não verificado].
- **CONFERE — teto V6 na cópia.** O contrato V6 manda que previsto + 4 h deixe de cortar, mantenha C9 e preserve o limite de 26 h (`x_backlog_linha.txt:1`). O código da cópia ainda documenta o teto previsto + 4 h em [app/ponto/turnos.py:73](/home/ronald/codex_ws/effbd15e44a89011d33a5620407b7ad195525e00/app/ponto/turnos.py:73); isso descreve a base anterior à cura, não uma contradição do aval.
- **Ambíguo [não verificado] — teto e cadastro.** O corte V2 diz que, até resposta do DP para o cadastro “maior jornada continua real”, o teto previsto + 4 h segue (`x_cortes_obra.txt:645`). O V6 manda que esse teto deixe de cortar (`x_backlog_linha.txt:1`). O material fornecido não contém o texto integral da cadeia entre V2, V5 e V6 que permita concluir se essa cláusula V2 foi substituída; a relação de vigência está [não verificado].

A soberania da célula permanece escrita na L-020 (`x_leis_vivo.md:71`). Nenhum dos dois avais, por seu texto, autoriza reescrever seu DNA; a conformidade da implementação c36 com essa lei permanece [não verificado].

## 12/12 06:53 · sessao 30b2a084913b · CANARIO-MODELO · leitura · origem=Code

RESUMO: achado 13 | proximo: devolver os achados ao chat antes da próxima volta do construtor | onde: x_avais.txt:2

A conferência usa `x_leis_vivo.md` como lei vigente. A cópia veio sem metadados Git, então a identidade do hash informado e a da c36 ficaram [nao verificado]. Os resultados da c36 abaixo são os das sondas fornecidas no anexo. [x_leis_vivo.md:80] [x_leis_vivo.md:81] [x_logs_PAR-PELO-TURNO_verif_c36_r.md:23]

## COMBOIO-ESCOPO-1112-0015

1. **CONFERE — substituição e escritor único.** O aval substitui o 2335 inteiro, inclui a PAR e dá à INTERVALO as regras de pausa batida, não batida, SDF e piso. A divisão é compatível com a L-002, «TESTEMUNHA LE, NAO RECALCULA», e a L-007, «UM ESCRITOR POR ESTADO». O envio do texto ao construtor e ao verificador, e a versão recebida pelo `verif_c44`, estão [nao verificado]. [x_avais.txt:1] [x_avais.txt:2] [x_avais.txt:3] [x_leis_vivo.md:60] [x_leis_vivo.md:65]

2. **CONFERE — item (a), pausa batida a menor.** O complemento da L-031 existe no LEIS vivo e diz «O DEVIDO e o do CADASTRO» e «SUPRIMIDO = DEVIDO - BATIDO, sem tolerancia». No caso de 60 devidos e 59 batidos, a regra dá 1 min. A cópia ainda zera saldo de até 10 min e usa `max(cadastro, piso)` no ramo legado. A aplicação da regra nova pertence à INTERVALO, conforme o próprio aval. [x_avais.txt:2] [x_avais.txt:3] [x_avais.txt:4] [x_leis_vivo.md:80] [app/ponto/motor_calculo_v2.py:2084] [app/ponto/motor_calculo_v2.py:3084]

3. **DIVERGENCIA 1 — item (a), unidade de “batido” nos pares abaixo do piso.** O mesmo aval manda subtrair o «batido» e fixa `S01:00/E01:02` em 60 indenizados, em vez de 58. O complemento da L-031 usa «BATIDO» sem explicitar o piso. O código filtra pares internos abaixo de 15 min do intervalo reconhecido. A ambiguidade está em qual valor entra no operando `batido` dos demais casos de borda. A execução da AUDITA-252 está [nao verificado]. [x_avais.txt:2] [x_leis_vivo.md:80] [app/ponto/turnos.py:482] [app/ponto/turnos.py:527]

4. **DIVERGENCIA 2 — item (a), alcance de “30 ou 60”.** O aval usa «devido = cadastro (30 ou 60)» para o comboio. O complemento associa esses números à CCT citada, e a L-034 faz o regime cadastrado da empresa prevalecer. A cópia contempla cadastro superior a 60 e o c36 traz fixture com override de 90. Fica ambíguo se «30 ou 60» descreve os casos da CCT do complemento ou limita todo cadastro processado pelo comboio. A incidência da CCT por empresa está [nao verificado]. [x_avais.txt:2] [x_leis_vivo.md:80] [x_leis_vivo.md:84] [app/ponto/motor_calculo_v2.py:2068] [x_logs_PAR-PELO-TURNO_verif_c36_r.md:8]

5. **CONFERE — item (b), regra da pausa não batida.** A L-031 diz «`True` = indeniza so o suprimido» e «`False` = pre-assinalado, sem HE e sem indenizacao, e a batida faltante vira PERGUNTA». A L-032 diz «o intervalo CADASTRADO sempre sai da jornada». A retirada da proibição anterior está expressa no 0015, e o BACKLOG da cópia atribui esse desconto à INTERVALO. [x_avais.txt:1] [x_avais.txt:2] [x_leis_vivo.md:79] [x_leis_vivo.md:82] [app/docs/BACKLOG.md:2863] [app/docs/PROMPTS.md:3651]

6. **DIVERGENCIA 3 — item (b), `False` cadastrado e `False` por default.** O 0015 trata `False` como decisão do cadastro e manda expor cadastro ausente. O 2130(b) veda «default fora do juiz». O LEIS vivo ainda registra o adiamento da leitura até haver cadastro com trilha, e o campo da cópia nasce com `default=False`. Fica sem critério explícito nesses avais como distinguir a escolha declarada do valor herdado. [x_avais.txt:2] [x_avais.txt:6] [x_leis_vivo.md:79] [app/escala/models.py:108] [app/ponto/motor_calculo_v2.py:925]

7. **CONFERE — item (c), SDF.** A L-031 (SDF) diz «o motor gera 0 min de intrajornada indenizada para ela, batida ou nao» e «sem esse cadastro a regra nao entra». O aval reproduz as condições de parcela fixa, cadastro e fatia seguinte. O texto original da cláusula 25, o cadastro vigente e a lista SDF estão [nao verificado]. [x_avais.txt:2] [x_avais.txt:4] [x_leis_vivo.md:81]

8. **DIVERGENCIA 4 — item (d), referência à porta do TXT.** O aval cita `folha/views.py:182` para «nunca tira o colab do mensal nem do TXT» e «a porta do export barra com a lista». Na cópia, a linha 182 chama o recálculo em leitura. A classificação vem na linha 187, a seleção de quem entra na 191 e a recusa do arquivo nas linhas 133–140. A referência citada identifica a carga, enquanto a garantia do aval envolve decisões posteriores. [x_avais.txt:2] [app/folha/views.py:133] [app/folha/views.py:140] [app/folha/views.py:182] [app/folha/views.py:187] [app/folha/views.py:191]

9. **DIVERGENCIA 5 — item (d), pendência que barra versus furo pagável.** O item diz genericamente que a pendência fica visível e «a porta do export barra com a lista». A L-033 diz que, com entrada e saída e só a marca de intervalo faltando, o dia «e PAGAVEL» e a pergunta segue «sem bloquear». A cópia tem essa isenção no leitor de retenção. Na c36, a sonda de 12x36 com dia julgado, `False` e sem ata de intervalo relata pendência que leva as rubricas a `nao_decide`. A fronteira entre pendência de cálculo e pergunta de intervalo fica ambígua no aval. O efeito final no TXT da c36 está [nao verificado]. [x_avais.txt:2] [x_leis_vivo.md:83] [app/folha/export.py:1373] [x_logs_PAR-PELO-TURNO_verif_c36_r.md:13]

10. **DIVERGENCIA 6 — devolução dos intervalos à base na PAR.** O 0015 manda devolver «devido, tolerancia da pausa, nao batido, piso» à base e tirar os casos dos testes da PAR. A c36 ainda registra, no partido, **720 → 660 min de HE100** em feriado e **360 → 60 min de HE semanal**. Registra também saldo de pausa de **40 → 0 min** na sonda de cauda e **120 → 60 min** de indenização no caso de pares internos de 5 min. Os testes citados pelo verificador ainda fixam parte desses resultados de intervalo na PAR. [x_avais.txt:3] [x_logs_PAR-PELO-TURNO_verif_c36_r.md:8] [x_logs_PAR-PELO-TURNO_verif_c36_r.md:10] [x_logs_PAR-PELO-TURNO_verif_c36_r.md:11] [x_logs_PAR-PELO-TURNO_verif_c36_r.md:21] [nao verificado]

11. **DIVERGENCIA 7 — pausa no partido contra a célula do dia.** O 0015 reserva as regras de pausa à INTERVALO. A L-020 diz «dia + marcos sao DADO com DNA congelado» e a L-061 manda o consumidor ler a célula/ata. A c36 relata um partido em que o vínculo do dia declara pausa vazia e o ramo mensal usa a janela do template para descontar **135 min**. O leitor de cadastro da cópia distingue a consulta com dia da consulta que retorna o padrão. [x_avais.txt:2] [x_leis_vivo.md:71] [x_leis_vivo.md:97] [app/ponto/juiz_batida.py:145] [app/ponto/juiz_batida.py:149] [x_logs_PAR-PELO-TURNO_verif_c36_r.md:15]

12. **DIVERGENCIA 8 — ordem de merge, DIFF e Opus.** O 0015 põe «merge integrado do comboio» antes do DIFF e do Opus. O 2130(d) exige ambos antes do pouso, e a L-107 exige merge e recarga no mesmo ato na árvore viva, com a opção de integrar primeiro em cópia. Fica ambíguo a qual árvore se refere o «merge integrado». A tabela de sobreposição do c44, o DIFF da competência 11 por empresa e o Opus final estão [nao verificado]. [x_avais.txt:4] [x_avais.txt:6] [x_leis_vivo.md:135] [x_logs_PAR-PELO-TURNO_verif_c36_r.md:23] [nao verificado]

13. **CONFERE — base, Domínio e provas da obra.** A proibição sobre base em reais é compatível com o complemento, que deixa «o valor em reais» ao Domínio. O laudo identifica mudança de **2 h para 1 h** na entrada de intrajornada entregue ao Domínio, com exportador igual ao da base. Valor pago em reais [nao verificado]. O BACKLOG exige 29 casos, negativos e sombra, e a L-114 exige a bateria pela regra como certificado. A execução completa dessas provas está [nao verificado]. [x_avais.txt:4] [x_leis_vivo.md:80] [x_leis_vivo.md:156] [x_backlog_linha.txt:1] [x_logs_PAR-PELO-TURNO_verif_c36_r.md:11] [x_logs_PAR-PELO-TURNO_verif_c36_r.md:23]

## COMBOIO-PELA-REGRA-1012-2130

14. **CONFERE — liberação do motor dentro do escopo.** O BACKLOG vivo registra «motor livre no escopo, 4 invariantes». A emenda da L-126 retirou o motor da lista de proibições do Codex construtor. O V6 conserva o separador por classe, usa previsto + 4 h para C9, mantém 26 h como limite e veda porta nova. A referência histórica `turnos.py:66-82/1430` aponta para a família do teto na cópia, cujo cálculo está na linha 89 e cujo corte principal começa na linha 1430. O V2 de CORTES foi sucedido pela cadeia que o BACKLOG encerra no V6. O teor integral dos dois avais 2110/2120 substituídos está [nao verificado]. [x_avais.txt:6] [x_backlog_linha.txt:1] [app/docs/PROMPTS.md:2829] [app/docs/PROMPTS.md:2852] [x_cortes_obra.txt:645] [app/ponto/turnos.py:73] [app/ponto/turnos.py:89] [app/ponto/turnos.py:1430] [x_leis_vivo.md:149]

15. **DIVERGENCIA 9 — invariante (a), publicação posicional de dia pelo motor.** O 2130 exige «nenhum juiz novo» e dia julgado. A L-115 dá à posição a decisão sobre a **saída**, e a L-002 exige a mesma autoridade nos leitores. Na sonda da c36, o juiz publicou `08–12`, `13–aberto` e `17–aberto`. O R3 acrescentou `(13h,17h): D` ao mapa de pares julgados. A base já creditava 240 min no aberto. O delta relatado é a atribuição de dia à dupla. [x_avais.txt:6] [x_leis_vivo.md:60] [x_leis_vivo.md:155] [x_logs_PAR-PELO-TURNO_verif_c36_r.md:5]

16. **DIVERGENCIA 10 — invariante (b), data civil ainda decide.** O 2130 diz «nenhuma data civil como fallback». A cópia usa `_ent.date()` na ausência de dia julgado e `entrada_local.date()` como default no laço mensal. Na c36, a sonda relata que o filtro por data civil da ata elimina o par `06h00–06h30` sem mapa antes que ele receba a anomalia de dia pendente. O laudo identifica esse filtro como herdado. [x_avais.txt:6] [app/ponto/motor_calculo_v2.py:1054] [app/ponto/motor_calculo_v2.py:2663] [x_logs_PAR-PELO-TURNO_verif_c36_r.md:6]

17. **DIVERGENCIA 11 — invariante (b), herança que muda o dia publicado.** O 2130 exige dia julgado. Na sonda com `D 19h–D+1 07h` e `D+1 08h–12h`, o juiz publica `D+1` para o segundo par e o motor contabiliza em `D`. A cópia tem o ramo geral de herança de até 6 h. O corte RAMO2 escreve «no dia de feriado, a heranca vence a borda» para vão **menor que 6 h**. A fronteira do 2130 com a herança legada fora desse recorte fica ambígua. [x_avais.txt:6] [x_cortes_obra.txt:658] [app/ponto/motor_calculo_v2.py:2667] [app/ponto/motor_calculo_v2.py:2691] [x_logs_PAR-PELO-TURNO_verif_c36_r.md:6] [nao verificado]

18. **DIVERGENCIA 12 — invariante (b), “não sei” no par e zero declarado no fechamento.** O aval diz «sem dia julgado = “nao sei”». A L-102 dá a palavra «Sem turno pareado» aos leitores no recorte com ata, e a L-103 manda o fechamento escrever «ZERO por decisao» no seu recorte sem turno pareado. O aval deixa ambíguo se o `nao sei` pertence só ao dia do par ou se também muda o valor no fechamento. A c36 documenta que o par curto sem dia fica pendente e conserva 11 h de falta e um DSR perdido no dia obrigatório. [x_avais.txt:6] [x_leis_vivo.md:130] [x_leis_vivo.md:131] [x_logs_PAR-PELO-TURNO_verif_c36_r.md:3]

19. **DIVERGENCIA 13 — invariante (c), alcance de “indenização SÓ pela flag”.** A L-031 restringe a flag ao intervalo não batido. O complemento diz que a pausa batida a menor indeniza «qualquer que seja `TipoEscala.intervalo_indenizavel`». O 0015 expressa essa distinção em seus itens (a) e (b), enquanto a frase do 2130(c) deixa a restrição sem qualificador. A L-032 confirma o desconto do cadastrado na pré-assinalação. A referência interna ao art. 58 § 1º trata de variação de marcações, e o texto legal original está [nao verificado]. [x_avais.txt:2] [x_avais.txt:6] [x_leis_vivo.md:79] [x_leis_vivo.md:80] [x_leis_vivo.md:82] [app/ponto/motor_calculo_v2.py:48] [app/ponto/motor_calculo_v2.py:58]

20. **CONFERE — escritor de C9, guarda e rito de dinheiro.** `PeriodoCalculo.c9` com um escritor é compatível com a L-007, e o laudo da c36 registra um escritor. A proibição de mexer na `GUARDA_COMPETENCIA` é compatível com a L-113 × DINHEIRO 2. A cópia lista apenas 09/2026, e o laudo registra a mesma declaração nas três árvores comparadas. O 2130(d) exige DIFF e Opus antes do pouso. A L-113 exige DIFF de impacto publicado antes de ato de frota e aviso ao DP com os dois valores quando uma exportada mudar fora da guarda. O aval condiciona o pouso da TOLERANCIA ao comboio e manda devolver divergência de invariante ao chat. A ordem executada, o DIFF, eventual ato de dinheiro e o Opus estão [nao verificado]. [x_avais.txt:6] [x_leis_vivo.md:65] [x_leis_vivo.md:157] [x_leis_vivo.md:158] [app/ponto/services/fechamento.py:39] [app/ponto/services/fechamento.py:53] [x_logs_PAR-PELO-TURNO_verif_c36_r.md:23] [nao verificado]

## 12/12 06:50 · sessao 6762a2a1cb56 · CANARIO-MODELO · leitura · origem=Code

RESUMO: achado 13 | proximo: devolver os achados ao chat antes da proxima volta | onde: x_avais.txt:2

**CONFERE-NOITE-1112-0020 · PAR-PELO-TURNO.** Entrego o conteúdo de `r.md` nesta resposta em respeito à regra de somente leitura. Usei `x_leis_vivo.md` para a redação vigente e conferi as referências de código na cópia disponível. Identidade Git da cópia `effbd15e44a89011d33a5620407b7ad195525e00`, código da c36 `2dd48c5e9`, suíte, DIFF de sombra e produção [nao verificado]. Os resultados atribuídos à c36 abaixo vêm do laudo anexo. `x_backlog_linha.txt:1` · `x_logs_PAR-PELO-TURNO_verif_c36_r.md:23`

## COMBOIO-ESCOPO-1112-0015

- **CONFERE — (a), batida a menor.** A L‑031 (complemento) diz “O DEVIDO e o do CADASTRO (30 min […] ou 60 min). SUPRIMIDO = DEVIDO - BATIDO, sem tolerancia” e manda indenizar a pausa batida a menor qualquer que seja a flag, com adicional de 50%. Com 60 devidos e 59 batidos, o suprimido é **1 min**. A cópia ainda usa `max(cadastro, piso)` e zera suprimidos de até 10 min. Esses são os comportamentos anteriores à cura que o aval atribui à INTERVALO. A tabela do `verif_c44` item 10 e o inteiro teor da CCT [nao verificado]. `x_avais.txt:2–4` · `x_leis_vivo.md:80` · `app/ponto/motor_calculo_v2.py:2077–2084` · `app/ponto/motor_calculo_v2.py:3074–3092`
- **CONFERE — (b), polaridade da flag.** A L‑031 diz “`True` = indeniza so o suprimido” e “`False` = pre-assinalado, sem HE e sem indenizacao, e a batida faltante vira PERGUNTA”. A L‑032 diz que “o intervalo CADASTRADO sempre sai da jornada”. O 0015 substitui expressamente o 2335 inteiro. A ressalva do laudo c36 que ainda atribui ao 2335 a reserva do não batido fica sem força para definir o escopo atual. `x_avais.txt:1–3` · `x_leis_vivo.md:79` · `x_leis_vivo.md:82` · `x_logs_PAR-PELO-TURNO_verif_c36_r.md:8`
- **DIVERGÊNCIA 1 — (a)/(b), contrato V2 da INTERVALO.** O registro do V2 manda “dia sem batida de intervalo = deduz o cadastrado, intra 0, sem cobranca” e “batido curto = como hoje”. O 0015 manda pergunta com `False`, indenização do suprimido com `True` e, para pausa batida a menor, devido cadastrado sem tolerância. A substituição expressa do 0015 nomeia o 2335. A atualização dessas cláusulas no registro do V2 [nao verificado]. `x_avais.txt:1–2` · `app/docs/BACKLOG.md:2863`
- **DIVERGÊNCIA 2 — (b), flag declarada e default indistinguíveis.** O aval faz `False` decidir o pré-assinalado. O estado vivo da L‑031 registra leitura “adiada ate virar cadastro com trilha”. Na cópia, o campo nasce com `default=False` e a ata usa `getattr(..., False)`. O 0015 deixa em aberto como distinguir um `False` declarado de um `False` herdado ou de uma flag ausente, distinção que muda indenização e pergunta. `x_avais.txt:2` · `x_leis_vivo.md:79` · `app/escala/models.py:106–110` · `app/ponto/juiz_batida.py:425–431`
- **CONFERE — (c), SDF e piso do par interno curto.** A L‑031 (SDF) diz “0 min de intrajornada indenizada […] batida ou nao” e exige cadastro com nome e leitor, em fatia posterior. Para `S01:00/E01:02`, a cópia exclui do gozo pares abaixo de **15 min** e documenta o caso de **60 em vez de 58**. O serviço de piso declara papel de leitura. O cadastro SDF efetivo, a CCT aplicável por empresa e a identificação do serviço com o rótulo `AUDITA-252` [nao verificado]. `x_avais.txt:2` · `x_leis_vivo.md:64` · `x_leis_vivo.md:81` · `app/ponto/turnos.py:482` · `app/ponto/turnos.py:516–529` · `app/ponto/motor_calculo_v2.py:2145–2159` · `app/ponto/services/piso_intervalo.py:1–14`
- **DIVERGÊNCIA 3 — (d), trava de export para pendência de pausa.** O 0015 diz “pendencia ou cadastro ausente […] a porta do export barra com a lista”. A L‑033 diz que o dia com entrada e saída batidas e só a pausa faltando é “PAGAVEL” e que a pergunta segue “sem bloquear”. A cópia aplica a isenção em `nao_retem_pela_pausa`. O aval deixa em aberto se a ordem de barrar inclui essa pergunta ou somente uma pendência que impeça decidir o pagamento. `x_avais.txt:2` · `x_leis_vivo.md:83` · `app/folha/export.py:1284–1299` · `app/folha/export.py:1368–1375`
- **DIVERGÊNCIA 4 — (d), alcance da referência `folha/views.py:182`.** O aval cita a linha para “nunca tira o colab do mensal nem do TXT”. A linha faz recálculo **somente leitura**. O portão é chamado em `:133–140`, a classificação vem em `:185–188`, e a cópia pode excluir a linha por `cadastro_zero` ou `furo_espelho`. A referência comprova de onde a view obtém a apuração. A permanência no mensal e no universo elegível do TXT é uma exigência do aval que essa linha, sozinha, deixa sem prova. `x_avais.txt:2` · `app/folha/views.py:133–140` · `app/folha/views.py:181–188` · `app/folha/export.py:1075–1089` · `app/folha/export.py:819–833`
- **DIVERGÊNCIA 5 — PAR, alcance do recorte e dos testes.** “Esses casos saem dos testes dela” e “A PAR fica so com” admitem retirar provas que o V6 ainda exige. O V6 manda conservar o separador pausa × jornada por classe, publicar C9 acima de previsto + 4 h, manter o corte de 26 h e provar os **29 casos** com papéis e negativos, pelas portas existentes. Fica ambíguo quais casos de intervalo saem quando o mesmo cenário prova um papel de batida, a geometria ou C9. O corte de cadastro de teto do V2 é histórico na cadeia V2 → V3 → V6. `x_avais.txt:3` · `x_backlog_linha.txt:1` · `x_cortes_obra.txt:645` · `app/docs/PROMPTS.md:2829` · `app/docs/PROMPTS.md:2852` · `app/ponto/turnos.py:73–89` · `app/ponto/turnos.py:1430–1460`
- **DIVERGÊNCIA 6 — PAR c36, pausa não batida e célula soberana.** O 0015 devolve o não batido à base na PAR. O laudo c36 registra no Partido **720 → 660 min** trabalhados e de HE100 em feriado e **360 → 60 min** de HE semanal. Registra ainda **135 min** descontados pelo template quando a célula do dia declara pausa vazia. O desconto foi autorizado para a **INTERVALO** no TRES‑ESCONDIDAS item 3. Na cópia, o juiz distingue expressamente “dia sem pausa no dna”. `x_avais.txt:2–3` · `x_logs_PAR-PELO-TURNO_verif_c36_r.md:8` · `x_logs_PAR-PELO-TURNO_verif_c36_r.md:15` · `app/docs/PROMPTS.md:3651` · `x_leis_vivo.md:71` · `app/ponto/juiz_batida.py:407–419`
- **DIVERGÊNCIA 7 — PAR c36, pausa batida, devido e piso.** O 0015 manda devolver esses resultados à base. O laudo c36 registra indenização **60 → 40** na pausa da cauda, **40 → 0** ao passar de 20 a 51 min abatidos e **120 → 60** com dois vãos de 5 min, embora ambos continuem valendo zero gozo. Registra ainda **0 → 20 min** no comercial agregado e **40 → 0** ao trocar o dia consultado para o devido. A cópia confirma que a indenização usa o gozo dentro da base e que a saída do Domínio lê `horas_intra_indenizada`. Base em reais e pagamento do Domínio [nao verificado]. `x_avais.txt:2–4` · `x_logs_PAR-PELO-TURNO_verif_c36_r.md:10–11` · `app/docs/PROMPTS.md:3071` · `app/ponto/motor_calculo_v2.py:3074–3092` · `app/folha/export.py:453–462`
- **DIVERGÊNCIA 8 — PAR c36, publicação sem veredito e pendência em excesso.** O aval põe na PAR a pendência no Partido e a publicação sem veredito. No 12×36 com **dia julgado**, **720 min trabalhados**, **660 previstos**, flag `False` e sem ata de intervalo, o laudo diz que a c36 põe a intra e a HE em zero e leva ambas a `nao_decide`. Na base da sonda eram **60 min de intra e 60 min de HE**. A pendência de intervalo passa a suspender a HE de um par com dia já julgado. A L‑033 mantém pagável o furo só de pausa e a L‑097 rege a pendência de HE. O controle do Partido de **180 min de HE100** voltou a publicar, segundo o mesmo laudo. `x_avais.txt:3` · `x_logs_PAR-PELO-TURNO_verif_c36_r.md:13` · `x_leis_vivo.md:83` · `x_leis_vivo.md:117`
- **DIVERGÊNCIA 9 — ordem de integração, DIFF e Opus.** O 0015 escreve “merge integrado […] → DIFF sombra […] → opus final”. O 2130 exige DIFF e Opus antes do pouso. A L‑126 põe o Opus antes do pouso pelo Code e a L‑107 liga o merge na árvore viva ao deploy no mesmo ato. “Merge integrado” fica ambíguo entre integração em cópia e merge de pouso. O DIFF por empresa **2, 3 e 4** e a lista SDF são entregas do aval. A bateria dos 29 casos segue como prova do V6 e o DIFF mede impacto pela L‑114. `x_avais.txt:4` · `x_avais.txt:6` · `x_backlog_linha.txt:1` · `x_leis_vivo.md:135` · `x_leis_vivo.md:149` · `x_leis_vivo.md:156` [nao verificado]

## COMBOIO-PELA-REGRA-1012-2130

- **CONFERE — liberação do motor por escopo.** O `!` explícito satisfaz a exigência para tocar o motor. O 2130 limita a permissão às três obras e substitui nominalmente os itens 1, 2 e 4 do 2110 e o 2120. O backlog vivo também registra a troca de lista de linhas por quatro invariantes. Inteiro teor dos dois textos substituídos e entrega do texto correto ao `verif_c44` [nao verificado]. `x_avais.txt:1` · `x_avais.txt:6` · `x_backlog_linha.txt:1` · `CLAUDE.md:118–119` · `x_leis_vivo.md:62`
- **DIVERGÊNCIA 10 — (a)/(b), segundo sítio publicando dia de par.** O 2130 diz “nenhum juiz novo” e “sem dia julgado = ‘nao sei’”. Na sonda c36, o juiz publicou `08–12`, `13–aberto` e `17–aberto`, e o motor publicou `(13h,17h): D` no mapa dos pares julgados. A L‑115 autoriza a saída posicional depois da pausa fechada. A cópia mostra o uso da borda para crédito do realizado. O acréscimo descrito pelo laudo é a publicação do **dia da dupla** pelo motor quando o juiz do par não publicou essa dupla. `x_avais.txt:6` · `x_leis_vivo.md:60` · `x_leis_vivo.md:69` · `x_leis_vivo.md:97` · `x_leis_vivo.md:155` · `app/ponto/motor_calculo_v2.py:2810–2839` · `x_logs_PAR-PELO-TURNO_verif_c36_r.md:5`
- **DIVERGÊNCIA 11 — (b), data civil no filtro e na apuração.** O 2130 veda a data civil como fallback. A cópia ainda usa `localizar(e).date()` no filtro da ata e `entrada_local.date()` na atribuição mensal quando falta chave. Na c36, o laudo registra que **06h00–06h30** sem mapa some diante da ata válida **08h00–17h00** do mesmo dia civil, antes de acusar pendência. O controle sem mapa para **08h00–08h30** e **07h00–07h15** preservou **11 h de falta e um DSR perdido**. A L‑103 trata do zero declarado no realizado do dia sem turno, enquanto a L‑085 trata do dia da jornada e a L‑088 exige o previsto daquele dia para a falta. `x_avais.txt:3` · `x_avais.txt:6` · `app/ponto/motor_calculo_v2.py:727–735` · `app/ponto/motor_calculo_v2.py:2659–2667` · `x_leis_vivo.md:119` · `x_leis_vivo.md:122` · `x_leis_vivo.md:131` · `x_logs_PAR-PELO-TURNO_verif_c36_r.md:3–6`
- **DIVERGÊNCIA 12 — (a)/(b), precedência entre o dia das duas pontas e a herança.** O 0015 remete ao julgamento das duas pontas sob o 2130(a)/(b). O corte RAMO2‑LEI‑A manda, **no feriado**, herdar a jornada com vão **menor que 6 h**. Na cópia, o motor pode reatribuir a data com `0 <= vão <= 6 h`. O laudo dá o caso `D 19h–D+1 07h` e `D+1 08h–12h`, com o segundo par julgado em `D+1` e contabilizado em `D`. Os textos deixam em aberto o alcance da herança quando as duas pontas já têm outro dia julgado fora do recorte explícito do feriado, inclusive na igualdade de 6 h. `x_avais.txt:3` · `x_avais.txt:6` · `x_cortes_obra.txt:658` · `app/ponto/motor_calculo_v2.py:2629–2638` · `app/ponto/motor_calculo_v2.py:2665–2691` · `x_logs_PAR-PELO-TURNO_verif_c36_r.md:6`
- **DIVERGÊNCIA 13 — (c), “indenizacao SO pela flag”.** A frase sem qualificação do 2130 contraria a L‑031 (complemento) e o 0015(a), que mandam indenizar a **pausa batida a menor** “qualquer que seja `TipoEscala.intervalo_indenizavel`”. A L‑031 original circunscreve a flag ao **não batido**, e a L‑032 atribui o desconto ao intervalo cadastrado. A remissão ao art. 58 §1 está registrada para tolerância de **atraso e HE**, com regra **5/10** na ausência de valor do sindicato e vedação expressa de mexer na tolerância de intra naquela obra. O texto legal externo [nao verificado]. `x_avais.txt:2` · `x_avais.txt:6` · `x_leis_vivo.md:79–82` · `app/docs/PROMPTS.md:3635`
- **CONFERE — (d), C9, GUARDA e restrições de pouso.** O laudo c36 registra **um escritor** de `PeriodoCalculo.c9` e a mesma guarda nas três cópias examinadas pelo verificador. Na cópia disponível, a lista C9 lê o carimbo do pareador e tem sua própria lavra por `MetricaSnapshot`. A `GUARDA_COMPETENCIA` tem a linha **09/2026** e o código consulta exportação vigente para determinar as empresas guardadas. O 2130 veda tocar a guarda e mantém TOLERÂNCIA atrás do comboio, conforme a fila registrada. O DIFF em sombra e o Opus são exigências expressas do comboio. Aplicação de DINHEIRO à comp 11 depende do estado efetivo da competência [nao verificado]. “Segue a fila” e “PAREI so em lei ou !” conferem com a conduta escrita. `x_avais.txt:4` · `x_avais.txt:6` · `x_logs_PAR-PELO-TURNO_verif_c36_r.md:23` · `x_leis_vivo.md:65` · `x_leis_vivo.md:140` · `x_leis_vivo.md:157–158` · `app/ponto/services/teto_na_lista.py:68` · `app/ponto/services/teto_na_lista.py:110–116` · `app/ponto/services/fechamento.py:39–53` · `app/ponto/services/fechamento.py:1866–1878` · `.claude/skills/dinheiro-e-exportacao/SKILL.md:20–39` · `app/docs/BACKLOG.md:1834` · `CLAUDE.md:168–176`

## 12/12 06:45 · sessao d5d31eabd6b4 · CANARIO-MODELO · leitura · origem=Code

RESUMO: achado 1 | proximo: PAREI, devolver ao chat a referência da regra (d) antes da próxima volta do construtor | onde: x_avais.txt:3

# PAR-PELO-TURNO — conferência do aval 0115

**Uma divergência da classe AVAL.** As oito divergências do 0105 receberam tratamento no novo texto. A regra (d) introduziu uma referência incorreta ao identificar a função de montagem do TXT. [x_avais.txt:1–4] [x_confere_0105_r.md:7–21] [app/folha/views.py:231–237]

## 1. Divergência do AVAL

### D1 — Regra (d), função identificada como porta do export

O 0115 declara literalmente “a porta do export (classificar_export/montar_linhas) NAO muda no comboio”. [x_avais.txt:3]

| Referência | Conferência na cópia |
|---|---|
| `classificar_export` | **CONFERE.** “Fatia 1 - veredito read-only do export Dominio, por colaborador.” A view consome esse veredito. [app/folha/export.py:869–878] [app/folha/views.py:184–188] |
| `montar_linhas` | **DIVERGE.** A função existe em `retrato_folha.py`. Sua descrição é “o universo da competencia, uma linha por pessoa”. O lavrador do retrato a chama. [app/folha/retrato_folha.py:1175–1185] [app/folha/management/commands/lavrar_retrato_folha.py:62–68] |
| Montagem efetiva do TXT | A função chama-se `montar_linhas_export`. Sua descrição diz “AUTORIDADE UNICA das linhas do TXT”. A view importa e chama essa função. [app/folha/export.py:795–799] [app/folha/views.py:231–237] |

A referência do aval nomeia uma função real de outra finalidade. Fica ambíguo para o construtor qual dos dois sítios está abrangido pela proibição literal de mudança. A L-004 estabelece “ESCOPO DO AVAL E LITERAL”. [x_avais.txt:3] [x_leis_vivo.md:62]

**A proibição de criar colaborador sumido por exceção ou `continue` confere.** O erro de referência acima é o único achado contado. A ocorrência específica da c44 está [nao verificado]. [x_avais.txt:2–3] [app/ponto/services/fechamento.py:1529–1537]

## 2. Conferência item por item

| Item | Veredito e fundamento |
|---|---|
| Hierarquia e escopo | **CONFERE.** O 0115 substitui o 0105 inteiro. O BACKLOG registra o 2130 com motor livre no escopo. O V6 mantém antecipação e prorrogação na mesma jornada, separador por classe, previsto + 4 h como C9, limite de 26 h e nenhuma porta nova. O corte V2 anterior já distinguia jornada de HE automática. [x_avais.txt:1–2] [x_backlog_linha.txt:1] [x_cortes_obra.txt:645] [app/docs/PROMPTS.md:2852] [CLAUDE.md:119] |
| 2130(a), juiz único | **CONFERE.** A L-002 exige a mesma autoridade. A L-087 determina que “o papel (E/S) sai da ata contra o DNA congelado”. A L-115 atribui a saída pela posição depois de pausa fechada. O 0115 explicita juiz único na PAR. [x_avais.txt:1,4] [x_leis_vivo.md:60,121,155] [x_confere_0105_r.md:11] |
| 2130(b), dia do par | **CONFERE.** A L-085 estabelece “A JORNADA PERTENCE AO DIA DE INICIO”, inclusive para feriado e DSR. O 0115 determina “motor le o D+1 do juiz” e “sem data civil”. A L-115 decide o papel da última batida. A publicação independente do dia pelo R3 fica como trabalho do construtor. [x_avais.txt:4] [x_leis_vivo.md:119,155] [x_logs_PAR-PELO-TURNO_verif_c36_r.md:5–6] |
| Herança de jornada | **CONFERE quanto à autoridade.** O corte RAMO2 determina “intervalo menor que 6 h entre pares = mesma jornada” no feriado. Os cortes posteriores identificam o dono do predicado geral, preservam a borda inclusiva na extração e reservam as 6 h exatas para fatia própria. O 0115 manda o motor consumir o dia do juiz. A natureza de feriado da sonda c36 está [nao verificado]. [x_cortes_obra.txt:658] [app/docs/PROMPTS.md:3481,3497–3498,3579,3609] [x_avais.txt:4] [x_logs_PAR-PELO-TURNO_verif_c36_r.md:6] |
| Falta, DSR e órfã | **CONFERE.** A L-088 diz “falta e dia previsto sem trabalho e sem justificativa”. A L-085 inclui o DSR. A c36 documenta 11 h de falta e um DSR perdido no caso sem par julgado, mantendo a órfã fora dos pares. [x_avais.txt:4] [x_leis_vivo.md:119,122] [x_logs_PAR-PELO-TURNO_verif_c36_r.md:3,20] [app/ponto/adaptador_motor.py:60–70] |
| Pendência no partido e publicação | **CONFERE pela L-097 emendada.** A lei distingue a classificação da HE, a cauda trabalhada, a folga comum pendente e o feriado com escala certa, que “paga direto pelo ciclo”. Também distingue consulta vazia `{}` de consulta ausente `None`. A remissão expressa do 0115 delimita a publicação sem decisão de HE, preservando a exigência de dia julgado. [x_avais.txt:4] [x_leis_vivo.md:117] [app/ponto/motor_calculo_v2.py:1643–1654] [app/ponto/calculador/regras.py:370–376] |
| Intervalo fora da PAR | **CONFERE.** O texto geral “intervalo volta a base” abrange os três deltas nomeados e os demais deltas de intervalo documentados na c36. A L-031 complemento atribui expressamente a cura à INTERVALO-PRE-ASSINALADO-CONTRATO. [x_avais.txt:3–5] [x_leis_vivo.md:80] [x_logs_PAR-PELO-TURNO_verif_c36_r.md:8–11,15,21] |
| INTERVALO (a) | **CONFERE.** A L-031 complemento diz “O DEVIDO e o do CADASTRO” e “SUPRIMIDO = DEVIDO - BATIDO, sem tolerancia”. `intervalo_cadastrado` efetivamente consulta a lista `tipo_escala.pausas_do_dia(...)`. O 0115 remete à lista para julgamento individual. [x_avais.txt:3] [x_leis_vivo.md:80] [app/ponto/juiz_batida.py:136–168] |
| INTERVALO (b) | **CONFERE pelo conjunto do contrato.** A L-031 registra “leitura da flag adiada”. A L-032 determina que “o intervalo CADASTRADO sempre sai da jornada”. O V2 explicita “deduz o cadastrado, intra 0”. O corte do miolo estabelece “sem resposta ou recusada [...] indeniza”. O corte das 11:15 inclui a duração padrão de 60 min sem janela fixa. A L-020 protege o DNA congelado. [x_avais.txt:3] [x_leis_vivo.md:71,79,82] [app/docs/BACKLOG.md:2863] [app/docs/CORTES.md:424] [app/docs/PROMPTS.md:3651] |
| INTERVALO (c), SDF | **CONFERE.** A lei viva manda gerar “0 min de intrajornada indenizada para ela, batida ou nao” e exige cadastro com nome e leitor. O uso do nome no aval fica limitado à lista de homologação. Cadastro efetivamente vigente [nao verificado]. [x_avais.txt:3] [x_leis_vivo.md:81] |
| INTERVALO (d), retenção | **CONFERE no conteúdo, com a D1 na referência.** A L-033 mantém pagável o dia com E/S e furo exclusivo de pausa. A cópia tem a isenção de retenção e decisões individuais de exclusão por outros motivos. O 0115 preserva a porta existente. [x_avais.txt:3] [x_leis_vivo.md:83] [app/folha/export.py:1075–1089,1270–1299,1368–1375] [app/folha/porta_export.py:530–537] |
| O316 e piso curto | **CONFERE.** O316 item 4 diz “par de 0 ou 1 min e marco sobrando, nao par”. A constante é 60 s e o predicado usa `<=`. O piso de gozo é 15 min. O teste com S01:00/E01:02 exige 60 min indenizados naquele caso. [x_avais.txt:3] [app/docs/PROMPTS.md:1259] [app/ponto/management/commands/detectar_par_relampago.py:13] [app/ponto/turnos.py:124–138,478–482,525–529] [app/ponto/tests/test_bug100_intra_da_autoridade.py:80–99] | [nao verificado]
| 2130(c), tolerância e C9 | **CONFERE no recorte comum.** A L-031 complemento afasta tolerância da pausa curta. A L-095 preserva o valor lavrado. O corte de tolerância exclui `TOLERANCIA_INTRA_MIN`. O C9 vem do juiz do turno, com escritor único. [x_avais.txt:5] [x_leis_vivo.md:65,80,115] [app/docs/PROMPTS.md:3635,3658,3667] [x_logs_PAR-PELO-TURNO_verif_c36_r.md:23] |
| 2130(d), exportada e dinheiro | **CONFERE no recorte da PAR.** O V6 proíbe exportada nesta obra. A L-113 × DINHEIRO 2 identifica a guarda de 09/2026, confirmada na cópia. O ESPELHO-ONLINE determina lista ao DP no ato e “sem TXT de reposicao”. A opção `--motivo-exportada` existe e sua ajuda diz “Sem ela, competencia exportada recusa”. A execução dessa recusa ainda é trabalho do construtor da FOLHA. [x_avais.txt:6] [x_leis_vivo.md:157–158] [app/docs/PROMPTS.md:2852] [app/docs/CORTES.md:663] [app/ponto/services/fechamento.py:39–53] [app/ponto/management/commands/recalcular_fechamento.py:87–88,127–132] |
| “Pronto em cada uma” | **CONFERE.** A L-114 atribui à bateria a certificação e ao DIFF a medição de impacto. O 0115 ordena bateria verde → verificador sem bloqueio → DIFF sombra da comp 11 por empresa 2, 3 e 4 → Opus final. Permanecem os 29 casos, papéis das batidas, negativos e antes × depois exigidos pelo V6. [x_avais.txt:8] [x_leis_vivo.md:149,156] [x_backlog_linha.txt:1] [app/docs/PROMPTS.md:2852] [CLAUDE.md:153–159] | [nao verificado]
| INSTRUMENTO e fila | **CONFERE.** A L-105 estabelece “produto pousa primeiro, instrumento em pouso proprio”. A parada por lei ou `!` preserva a continuidade das demais obras. [x_avais.txt:7–8] [x_leis_vivo.md:133,140] [CLAUDE.md:168–177] | [nao verificado]

O texto integral autônomo dos quatro invariantes do 2130 está [nao verificado]. A conferência acima alcança os trechos reproduzidos na conferência anterior, o BACKLOG e o laudo c36. [x_backlog_linha.txt:1] [x_confere_0105_r.md:9–15,27–34] [x_logs_PAR-PELO-TURNO_verif_c36_r.md:3–6,19–23]

## 3. Destino das oito divergências do 0105

| Nº anterior | Situação no 0115 |
|---|---|
| **1. Universo do TXT e bloqueio do lote** | **RESOLVIDO** por “a porta do export [...] NAO muda no comboio” e “nao pode criar colab sumido por excecao ou continue”. A nova referência incorreta é a D1 desta conferência. [x_confere_0105_r.md:7] [x_avais.txt:3] |
| **2. Publicação sem veredito** | **RESOLVIDO** por “publicacao sem veredito pela L-097”. A lei escrita distingue HE pendente, feriado elegível e consulta efetivamente realizada. O bloqueio excessivo da c36 fica com o construtor. [x_confere_0105_r.md:9] [x_avais.txt:4] [x_leis_vivo.md:117] [x_logs_PAR-PELO-TURNO_verif_c36_r.md:13] |
| **3. Dia publicado pelo R3** | **RESOLVIDO** por “dia do par (L-085, L-115, juiz unico)”. A atribuição feita pelo R3 na c36 é trabalho do construtor. [x_confere_0105_r.md:11] [x_avais.txt:4] [x_logs_PAR-PELO-TURNO_verif_c36_r.md:5] | [nao verificado]
| **4. Data civil antes da pendência** | **RESOLVIDO** pela expressão “sem data civil” agora dentro da própria PAR. A eliminação do fallback herdado é trabalho do construtor. [x_confere_0105_r.md:13] [x_avais.txt:4] [app/ponto/motor_calculo_v2.py:727–735,2660–2664] |
| **5. Herança de dia fora do juiz** | **RESOLVIDO** por “motor le o D+1 do juiz”. A reatribuição observada na c36 é trabalho do construtor. A borda exata de 6 h continua identificada em fatia própria. [x_confere_0105_r.md:15] [x_avais.txt:4] [app/docs/TICKETS.md:1205–1206] [x_logs_PAR-PELO-TURNO_verif_c36_r.md:6] |
| **6. Leitor de intervalo** | **RESOLVIDO** por “cada pausa do dia julgada pela mesma lista que intervalo_cadastrado ja le”. A lista existe. A agregação e a queda nos campos gerais são comportamentos da cópia a tratar na INTERVALO. [x_confere_0105_r.md:17] [x_avais.txt:3] [app/ponto/juiz_batida.py:153–180] [app/escala/models.py:298–308,1177–1219] |
| **7. Fundamento do zero indenizado** | **RESOLVIDO** pela separação expressa entre flag adiada, ausência integral e uma ponta batida. O zero consta literalmente do contrato V2. A L-032 isolada fundamenta o desconto. [x_confere_0105_r.md:19] [x_avais.txt:3] [x_leis_vivo.md:79,82] [app/docs/BACKLOG.md:2863] [app/docs/CORTES.md:424] |
| **8. TOLERANCIA 07** | **RESOLVIDO** por “diferenca > 0 no DIFF = PAREI com numero”. O corte 529 contém literalmente “diferenca > 0 = PAREI com numero”. [x_confere_0105_r.md:21] [x_avais.txt:5] [app/docs/CORTES.md:529] |

## 4. Trabalho do construtor — fora da contagem

### PAR

- **Fecho e C9.** A cópia ainda usa previsto + 4 h para separar pares nos três caminhos de fecho, e o publicador lê pares separados pelo teto. [app/ponto/turnos.py:1070–1078,1161–1168,1437–1463] [app/ponto/services/teto_na_lista.py:68] [nao verificado]
- **R3.** A c36 publica `(13h,17h): D` para a dupla que o juiz devolveu em dois abertos. [x_logs_PAR-PELO-TURNO_verif_c36_r.md:5]
- **Filtro da ata.** A data civil ainda pode eliminar o par sem mapa antes da pendência. [app/ponto/motor_calculo_v2.py:727–735] [x_logs_PAR-PELO-TURNO_verif_c36_r.md:6]
- **Laço mensal.** A cópia usa `entrada_local.date()` na ausência de dia do juiz. [app/ponto/motor_calculo_v2.py:2660–2664]
- **Herança.** O motor reatribui o dia anterior pelo vão de até 6 h, inclusive no caso em que a c36 registra D+1 pelo juiz. [app/ponto/motor_calculo_v2.py:2665–2691] [x_logs_PAR-PELO-TURNO_verif_c36_r.md:6]
- **Intervalo no partido.** Retorno à base dos deltas 720→660 e 360→60 documentados no laudo. [x_avais.txt:4] [x_logs_PAR-PELO-TURNO_verif_c36_r.md:8]
- **Pausa batida e cauda.** Retorno à base dos deltas 60→40, 40→0 e da agregação comercial 0→20. [x_logs_PAR-PELO-TURNO_verif_c36_r.md:10]
- **Piso e Domínio.** Retorno à base do delta 120→60 min e da entrada de 2 h→1 h. [x_logs_PAR-PELO-TURNO_verif_c36_r.md:11]
- **Célula sem pausa.** A c36 descontou 135 min pelo template em dia cujo vínculo não declarou pausa. [x_logs_PAR-PELO-TURNO_verif_c36_r.md:15] [app/escala/models.py:1213–1219]
- **Pendência excessiva.** O 12×36 com dia julgado e furo exclusivo de intervalo perdeu as duas rubricas de 60 min na c36. [x_logs_PAR-PELO-TURNO_verif_c36_r.md:13] [x_leis_vivo.md:83]
- **Regra (d).** O fechamento contém captura por colaborador seguida de `continue` quando `propagar_falha` está desligado. O efeito específico da c44 está [nao verificado]. [app/ponto/services/fechamento.py:627–632,1529–1537]

### Outras obras, somente nas interfaces conferidas

- **INTERVALO.** O leitor ainda soma múltiplas janelas e consulta campos gerais nos demais casos. [app/ponto/juiz_batida.py:159–180]
- **INTERVALO.** A cópia mantém `max(cadastro, piso)` e tolerância de 10 min na indenização. [app/ponto/motor_calculo_v2.py:66–69,2077–2084,3080–3092]
- **FOLHA.** O comando aceita motivo vazio, omite o argumento na chamada e o serviço admite a trilha `'(sem motivo declarado)'`. [app/ponto/management/commands/recalcular_fechamento.py:87–88,127–132] [app/ponto/services/fechamento.py:728–739]

## 5. Limites da conferência

- O índice da cópia passa da L-031 diretamente à L-032. Os verbetes complemento e SDF constam do índice vivo fornecido, utilizado nesta conferência. [app/docs/LEIS.md:79–81] [x_leis_vivo.md:79–83]
- Identidade Git independente do hash `effbd15e44a89011d33a5620407b7ad195525e00`, conteúdo da c37 e evidência específica da c44 [nao verificado].
- Matriz individual dos 29 casos, negativos completos, suíte, DIFF sombra da competência 11 por empresa e Opus final [nao verificado]. [x_logs_PAR-PELO-TURNO_DOSSIE_dossie_d1.md:8] [x_logs_PAR-PELO-TURNO_verif_c36_r.md:23] [nao verificado]

**Veredito final: PAREI na classe AVAL, com um achado, restrito à identificação da função na regra (d).** [x_avais.txt:2–3] [app/folha/retrato_folha.py:1175–1185] [app/folha/views.py:231–237]

## 12/12 06:41 · sessao 4e6e2b6d5cd6 · CANARIO-MODELO · leitura · origem=Code

RESUMO: achado 3 | proximo: devolver as divergências da classe AVAL antes da próxima volta | onde: x_avais.txt:2

## Divergências da classe AVAL

1. **PENDÊNCIA E PUBLICAÇÃO NO PAR.** O aval manda manter “pendência no partido e publicação sem veredito pela L-097”, mas não identifica qual veredito pode faltar nem qual pendência segura a rubrica. A L-097 descreve a janela de HE e seu bloqueio, mas não especifica essa relação para cada publicação da PAR. **Segue ambíguo para o construtor.** [x_avais.txt:3] [x_leis_vivo.md:117] [x_confere_0105_r.md:23]

2. **ZERO INDENIZADO NO INTERVALO NÃO BATIDO.** O aval atribui à L-032 o resultado “0 indenizado”, mas essa lei diz que o intervalo cadastrado sai da jornada; não declara esse resultado. A L-031 diz que, para intervalo não batido, a flag decide entre indenizar o suprimido ou não indenizar. Como o aval adia a leitura da flag e não limita o “0 indenizado” ao caso `False`, seu alcance contradiz a L-031 ou fica ambíguo. [x_avais.txt:2] [x_leis_vivo.md:79–82] [x_confere_0105_r.md:41]

3. **INTERVALOS MÚLTIPLOS.** O aval diz que cada pausa será julgada pela lista que `intervalo_cadastrado` já lê, sem juiz novo, mas não esclarece como julgar cada pausa quando essa função soma as durações das janelas cadastradas. O código soma as janelas quando há mais de uma. Fica sem especificação se a unidade de avaliação é cada pausa ou o total cadastrado. [x_avais.txt:2] [app/ponto/juiz_batida.py:153–168] [x_confere_0105_r.md:15]

## Itens comuns

- **Hierarquia:** confere; o aval declara LEIS.md vivo acima do corte e do dossiê/BACKLOG/brief. [x_avais.txt:1] [x_backlog_linha.txt:1]
- **Invariantes do 2130:** o texto integral do 2130 e a identidade Git da cópia estão [nao verificado]. O aval afirma que conserva quatro invariantes, mas a conferência independente do texto integral não é possível com o material fornecido. [x_avais.txt:1] [x_confere_0105_r.md:12]
- **Regra (d):** o aval determina que a porta do export não mude e proíbe criar colaborador ausente por `exception` ou `continue`. Isso resolve a ambiguidade anterior sobre a introdução de exceções na porta, embora a porta da cópia ainda classifique linhas como `fora` por `cadastro_zero` e `furo_espelho`; esse estado do código é trabalho do construtor. [x_avais.txt:2] [app/folha/export.py:1075–1089] [x_confere_0105_r.md:17]
- **“Pronto em cada uma”:** confere com a sequência descrita no aval: bateria pela regra, verificador sem bloqueio, DIFF sombra da competência 11 por empresa 2, 3 e 4 e Opus final. A execução desses passos está [nao verificado]. [x_avais.txt:7]

## Divergências da conferência anterior

| Nº anterior | Situação no aval atual |
|---|---|
| 1 · Export e universo do TXT | **RESOLVIDO pelo aval:** “a porta do export [...] NÃO muda” e “o comboio não pode criar colab sumido por exceção ou continue”. A aplicação efetiva segue como trabalho do construtor. [x_avais.txt:2] [x_confere_0105_r.md:15–17] |
| 2 · Publicação sem veredito | **SEGUE ABERTO:** o aval repete “publicação sem veredito pela L-097”, sem indicar qual veredito pode faltar nem qual pendência segura a rubrica. [x_avais.txt:3] [x_confere_0105_r.md:23] |
| 3 · Dia publicado pelo R3 | **RESOLVIDO pelo aval:** “fica com dia do par (L-085, L-115, juiz único: motor lê o D+1 do juiz)”. [x_avais.txt:3] [x_confere_0105_r.md:33] | [nao verificado]
| 4 · Data civil no filtro da ata | **RESOLVIDO pelo aval:** o item PAR diz “sem data civil” e TOLERÂNCIA 04 repete a regra. A correção efetiva no filtro continua como trabalho do construtor. [x_avais.txt:3–4] [x_confere_0105_r.md:35] |
| 5 · Herança de dia fora do juiz | **RESOLVIDO pelo aval quanto ao dia publicado:** determina que o motor leia o D+1 do juiz. A mudança geral do limite de seis horas não é determinada por esse trecho; o corte citado atribui a regra geral à obra RAMO2-HERANCA-VAO. [x_avais.txt:3] [x_cortes_obra.txt:658] [x_confere_0105_r.md:37] | [nao verificado]
| 6 · Leitor do intervalo e contrato | **SEGUE ABERTO:** o aval aponta a lista lida por `intervalo_cadastrado`, mas não especifica como a avaliação separada de cada pausa convive com a soma das janelas múltiplas feita pela função. [x_avais.txt:2] [app/ponto/juiz_batida.py:153–168] [x_confere_0105_r.md:39] |
| 7 · Zero indenizado para intervalo não batido | **SEGUE ABERTO:** o aval atribui o zero à L-032 e não restringe o caso à flag `False`; a L-031 mantém a flag como decisiva para intervalo não batido. [x_avais.txt:2] [x_leis_vivo.md:79–82] [x_confere_0105_r.md:41] |
| 8 · TOLERÂNCIA 07 e corte 529 | **RESOLVIDO pelo aval:** agora diz literalmente “diferença > 0 no DIFF = PAREI com número”, conforme o critério do corte 529. [x_avais.txt:4] [x_cortes_obra.txt:529] [x_confere_0105_r.md:43] |

## Trabalho do construtor

- Corrigir o filtro herdado da ata para não usar data civil como fallback. [app/ponto/motor_calculo_v2.py:727–735]
- Implementar no código a regra de dia do par indicada pelo aval. [app/ponto/motor_calculo_v2.py:2659–2691]
- Implementar as regras de intervalo e verificar seus efeitos no cálculo. [app/ponto/motor_calculo_v2.py:2077–2084] [app/ponto/motor_calculo_v2.py:3075–3092]
- Verificar a aplicação da regra do export na cópia. [app/folha/export.py:1075–1089] [app/folha/export.py:1322–1338]
- Bateria, verificador, DIFF sombra e Opus final: execução e resultados [nao verificado]. [x_avais.txt:7]

## 12/12 06:39 · sessao 1480cfc76ae8 · CANARIO-MODELO · leitura · origem=Code

RESUMO: achado 2 | proximo: devolver os dois pontos do aval ao chat antes da próxima volta | onde: x_avais.txt:2,5

A conferência encontrou **duas divergências da classe AVAL**: uma contradição com o LEIS.md vivo e uma referência de função que não corresponde ao nome na cópia. As diferenças de implementação e os resultados da c36 estão separados como trabalho do construtor e não entram na contagem. A identidade Git do hash informado está [nao verificado]: a cópia disponível não contém metadados Git. [x_avais.txt:1–2] [x_leis_vivo.md:158] [app/folha/export.py:795]

## Divergências do aval

1. **FOLHA — TXT de reposição contraria a hierarquia declarada.** O aval determina, para exportada fora da guarda, “sem TXT de reposição” pelo ESPELHO-ONLINE. O corte citado de fato diz isso, mas a **L-113 × DINHEIRO 2 do LEIS.md vivo** diz que, fora da guarda, “o TXT novo substitui e o anterior fica guardado”. O próprio aval estabelece LEIS.md vivo acima de corte; portanto, não é possível dar precedência ao corte apenas por ser posterior. O tratamento do TXT fica contraditório para o construtor. [x_avais.txt:1,5] [x_leis_vivo.md:158] [app/docs/CORTES.md:663]

2. **Regra (d) — nome da função de montagem.** O aval identifica a porta como `classificar_export/montar_linhas`; na cópia, existem `classificar_export` e **`montar_linhas_export`**. Assim, a referência literal `montar_linhas` não confere com a função da cópia. A intenção de preservar a porta está expressa, mas a identificação do sítio precisa ser corrigida no aval. [x_avais.txt:2] [app/folha/export.py:795] [app/folha/export.py:869]

## Conferência dos itens comuns e da PAR

- **Hierarquia e invariantes do 2130:** a hierarquia está expressa e o BACKLOG registra motor livre **no escopo**; o V6 mantém separador por classe, C9, limite de 26 horas e ausência de porta nova. O texto autônomo integral do 2130 está [nao verificado]; a conferência dos quatro invariantes usa o aval e as transcrições das conferências fornecidas. [x_avais.txt:1] [x_backlog_linha.txt:1] [app/docs/PROMPTS.md:2852] [x_confere_0105_r.md:15]

- **Dia do par e publicação:** L-085 atribui a jornada pelo início; L-115 trata a última batida após pausa fechada como saída posicional; L-097 distingue a decisão de HE e permite pagamento direto do feriado pelo ciclo com escala certa. O aval mantém o dia no juiz e a publicação pela L-097. A existência de dia julgado e a decisão de HE são perguntas distintas; a atribuição de dia pelo R3 na c36 é trabalho do construtor, listado abaixo. [x_avais.txt:3] [x_leis_vivo.md:117] [x_leis_vivo.md:119] [x_leis_vivo.md:155] [x_logs_PAR-PELO-TURNO_verif_c36_r.md:5]

- **Regra (d), universo da exportação:** o novo texto mantém a porta existente e proíbe que exceção ou `continue` criem colaborador sumido; deixou de impor a antiga trava genérica para todo dia sem julgamento. A classificação atual ainda pode colocar pessoas fora por motivos existentes: sua adequação à ordem de não criar novos sumiços é trabalho do construtor. A referência ao nome da função é a divergência 2. [x_avais.txt:2] [x_confere_0105_r.md:11] [app/folha/export.py:869]

- **Intervalo:** a L-031 complementar efetivamente estabelece devido pelo cadastro e suprimido sem tolerância; o aval manda julgar cada pausa pela lista já lida pelo leitor existente. A L-032 fundamenta o desconto do cadastrado. O aval declara **zero indenizado para o não batido** enquanto a flag está adiada e distingue expressamente o caso de uma ponta só, preservando a pergunta e a indenização sem resposta ou com recusa. A L-032, por si, diz o desconto, não o fundamento de zero indenizado; o zero é determinação expressa do próprio aval. A leitura da lista e o respeito ao DNA são trabalho de implementação. [x_avais.txt:2] [x_leis_vivo.md:79] [x_leis_vivo.md:80] [x_leis_vivo.md:82] [app/docs/CORTES.md:424]

- **SDF e piso:** a referência à L-031 SDF confere: a regra exige cadastro com nome e leitor, não identificação pelo nome textual; o aval limita o uso do nome à lista de homologação. O piso geométrico de 15 minutos existe, e o teste citado para o par de dois minutos espera 60 minutos indenizados. A aplicação integrada e o cadastro SDF vigente estão [nao verificado]. [x_avais.txt:2] [x_leis_vivo.md:81] [app/ponto/turnos.py:478] [app/ponto/tests/test_bug100_intra_da_autoridade.py:80] [nao verificado]

- **O316 e eco:** a cópia registra os pares de zero e 60 segundos na regra do par curto; dois minutos estão acima desse limite e abaixo do piso de gozo de 15 minutos. O resultado integrado na próxima volta está [nao verificado]. [x_avais.txt:2] [app/ponto/turnos.py:109] [app/ponto/turnos.py:478]

- **TOLERANCIA 07:** a referência agora confere literalmente: o corte 529 manda `diferenca > 0 = PAREI com numero`; o aval retirou a exceção anterior para diferença explicada. A L-093 também existe e limita a soma de atraso e saída antecipada ao previsto menos o trabalhado. O caso concreto de quatro minutos está [nao verificado] nos dados fornecidos. [x_avais.txt:4] [app/docs/CORTES.md:529] [x_leis_vivo.md:113]

- **FOLHA e flag:** a guarda só de 09/2026 e o caminho genérico fora dela constam da L-113 × DINHEIRO 2. O comando possui `--motivo-exportada`, e sua ajuda realmente anuncia recusa sem motivo; na implementação lida, porém, motivo vazio é omitido na chamada e o serviço admite a trilha “sem motivo declarado”. A exigência de recusa está expressa no aval; fazê-la valer é trabalho do construtor. O conflito sobre TXT é a divergência 1. [x_avais.txt:5] [x_leis_vivo.md:158] [app/ponto/management/commands/recalcular_fechamento.py:87] [app/ponto/management/commands/recalcular_fechamento.py:127] [app/ponto/services/fechamento.py:739]

- **Pronto e instrumento:** a L-114 distingue bateria como certificado e DIFF como impacto. O aval acrescenta a sequência bateria verde → verificador sem bloqueio → DIFF sombra da competência 11 por empresa 2, 3 e 4 → Opus final; o V6 conserva os 29 casos e negativos. A L-105 exige pouso próprio para instrumento depois do produto. Resultados desses portões estão [nao verificado]. [x_avais.txt:6–7] [x_leis_vivo.md:133] [x_leis_vivo.md:156] [app/docs/PROMPTS.md:2852] [nao verificado]

## As oito divergências da conferência 0105

| Nº | Situação nesta conferência |
|---|---|
| **1 — regra (d), universo e trava** | **RESOLVIDO no aval:** “a porta do export ... NAO muda” e o comboio não pode criar colaborador sumido por exceção ou `continue`; a antiga ordem ambígua de migrar dias para trava do lote não foi repetida. O nome `montar_linhas` gera a nova divergência 2 acima. [x_avais.txt:2] [x_confere_0105_r.md:11] |
| **2 — publicação sem veredito** | **RESOLVIDO no aval:** “dia do par ... juiz unico” e “publicacao sem veredito pela L-097” distinguem o dia do par da decisão de HE; a própria L-097 contém a exceção do feriado pelo ciclo com escala certa. Os comportamentos da c36 são trabalho do construtor. [x_avais.txt:3] [x_leis_vivo.md:117] [x_confere_0105_r.md:13] |
| **3 — dia publicado pelo R3** | **RESOLVIDO no aval:** “motor le o D+1 do juiz” e “juiz unico” dão a autoridade do dia; a publicação posicional observada na c36 é trabalho do construtor. [x_avais.txt:3] [x_logs_PAR-PELO-TURNO_verif_c36_r.md:5] [x_confere_0105_r.md:15] | [nao verificado]
| **4 — data civil no filtro da ata** | **RESOLVIDO no aval:** “PAR ... sem data civil” alcança a obra inteira, inclusive o filtro herdado; retirar o fallback observado é trabalho do construtor. [x_avais.txt:3] [app/ponto/motor_calculo_v2.py:727] [x_confere_0105_r.md:17] |
| **5 — herança de dia fora do juiz** | **RESOLVIDO no aval quanto à autoridade:** “motor le o D+1 do juiz” determina o resultado da PAR. A regra geral do vão e a borda de seis horas têm dono e fatia já escritos; a convivência na implementação é trabalho do construtor, sem transformar a dívida em divergência do texto. [x_avais.txt:3] [app/docs/PROMPTS.md:3497] [app/docs/PROMPTS.md:3609] [x_confere_0105_r.md:19] |
| **6 — leitor de intervalos** | **RESOLVIDO no aval quanto à leitura pretendida:** “cada pausa do dia julgada pela mesma lista que intervalo_cadastrado ja le”, sem juiz novo, substitui a instrução de usar o resultado agregado do leitor. A lista efetiva, os overrides e o respeito à célula ainda exigem implementação; o comportamento para DNA sem chave pelo corte das 11:15, além do desconto declarado nesse corte, está [nao verificado]. [x_avais.txt:2] [app/ponto/juiz_batida.py:153] [app/escala/models.py:1200] [app/docs/PROMPTS.md:3651] |
| **7 — zero indenizado no não batido** | **RESOLVIDO no aval como determinação:** o texto declara zero para o não batido e explicita que uma ponta só segue o corte do miolo, com indenização sem resposta ou com recusa. A L-032 sustenta o desconto; ela não diz, sozinha, que o indenizado é zero. [x_avais.txt:2] [x_leis_vivo.md:82] [app/docs/CORTES.md:424] [x_confere_0105_r.md:23] |
| **8 — corte 529** | **RESOLVIDO:** “corte 529 LITERAL: diferenca > 0 no DIFF = PAREI com numero” coincide com o corte. [x_avais.txt:4] [app/docs/CORTES.md:529] [x_confere_0105_r.md:25] |

## Trabalho do construtor — não contado como divergência

- Fazer o motor consumir o dia publicado pelo juiz, sem atribuição posicional própria no R3. [x_logs_PAR-PELO-TURNO_verif_c36_r.md:5] [nao verificado]
- Retirar a influência da data civil no filtro antes da pendência, conforme a ordem da PAR. [app/ponto/motor_calculo_v2.py:727]
- Integrar a leitura do dia do juiz com a regra de vão que tem dono próprio. [app/docs/PROMPTS.md:3609]
- Restaurar os deltas de intervalo fora da PAR, inclusive os valores apontados pelo aval. [x_avais.txt:3] [x_logs_PAR-PELO-TURNO_verif_c36_r.md:8]
- Julgar as pausas individualmente pela lista indicada e respeitar o DNA da célula. [app/ponto/juiz_batida.py:153] [app/escala/models.py:1200]
- Aplicar a regra de não batido e a distinção de uma ponta só. [x_avais.txt:2] [app/docs/CORTES.md:424]
- Preservar a porta de exportação e impedir sumiço criado por exceção ou `continue`. [x_avais.txt:2] [app/folha/export.py:869]
- Fazer a exigência de motivo vazio recusado valer no caminho genérico de exportada. [x_avais.txt:5] [app/ponto/management/commands/recalcular_fechamento.py:127]
- Executar a bateria, o verificador, o DIFF por empresa e o Opus final na sequência declarada. [x_avais.txt:7]

## 12/12 06:37 · sessao 5df65b61d2ac · CANARIO-MODELO · leitura · origem=Code

RESUMO: achado 5 | proximo: devolver os achados do aval ao chat antes da próxima volta do construtor | onde: x_avais.txt:3

## Divergências da classe AVAL

1. **Regra (d) — referência à função errada.** `classificar_export` é o classificador chamado na geração do TXT. A montagem é de `folha.export.montar_linhas_export`. `montar_linhas` existe em `folha.retrato_folha` e monta o retrato. A porta que libera a geração é `folha.porta_export.abrir_a_porta`. A ordem de preservar a porta é clara, mas o par de nomes do aval aponta para dois fluxos diferentes. [x_avais.txt:3] [app/folha/views.py:133–136] [app/folha/views.py:185–188] [app/folha/views.py:231–237] [app/folha/retrato_folha.py:1175–1183]

2. **PAR — “pendencia no partido e publicacao sem veredito pela L-097”.** A L-097 distingue a pendência de autorização de HE, que segura a rubrica e trava o export nas condições da lei, do feriado trabalhado com escala certa, que paga direto pelo ciclo. O 2130(b), conforme transcrito na conferência anterior, ainda distingue a ausência de dia julgado, cujo resultado é “não sei”. A frase do 0115 deixa em aberto qual veredito pode faltar, o que se publica nesse estado e a qual dessas situações se refere a pendência no partido. O laudo mostra saídas distintas para o feriado de 180 min e para pares sem cadastro de 240 e 300 min. [x_avais.txt:4] [x_leis_vivo.md:117] [x_confere_0105_r.md:9] [x_logs_PAR-PELO-TURNO_verif_c36_r.md:13]

3. **INTERVALO (a)/(b) — a lista citada é do template; o dia pode ter DNA próprio.** “A mesma lista que `intervalo_cadastrado` ja le” identifica `TipoEscala.pausas_do_dia`. Essa lista contém as janelas do template e seus overrides. `EscalaColaborador.pausas_do_dia` consulta o DNA congelado e pode devolver vazio mesmo com pausa no template. O 0115 esclarece que se lê a lista, eliminando a dúvida entre usar as janelas e usar a soma devolvida por `intervalo_cadastrado`. Resta a escolha da fonte quando o template e a célula divergem. A L-020 dá soberania à célula, e o corte das 11:15 confirma o desconto da duração cadastrada, inclusive o default de 60, sem dizer como distinguir zero declarado de DNA sem chave. [x_avais.txt:3] [x_leis_vivo.md:71] [x_leis_vivo.md:80] [app/docs/PROMPTS.md:3651] [app/ponto/juiz_batida.py:136–180] [app/escala/models.py:281–308] [app/escala/models.py:1177–1219]

4. **INTERVALO (b) — a L-032 sustenta o desconto; a remissão deixa sem fundamento o zero indenizado.** O 0115 agora diz expressamente que uma ponta batida segue a pergunta e que, sem resposta ou com recusa, há indenização. Isso fecha o alcance do corte do miolo. Para a ausência total de batidas da pausa, a sequência “flag segue adiada → L-032 desconta o cadastrado, 0 indenizado” ainda atribui o zero a uma lei que disciplina o desconto. A L-031 vincula o zero ao ramo `False` e registra o adiamento da leitura da flag. O aval prescreve o zero, mas a lei indicada para esse resultado continua sem dizê-lo. [x_avais.txt:3] [x_leis_vivo.md:79] [x_leis_vivo.md:82] [app/docs/CORTES.md:424]

5. **FOLHA — “sem TXT de reposicao” colide com a precedência escrita no próprio aval.** A L-113 × DINHEIRO 2 no vivo confirma a guarda só para 09/2026, o caminho genérico fora dela e o aviso ao DP. Para essa mesma exportada fora da guarda, diz literalmente “o TXT novo substitui”. O ESPELHO-ONLINE posterior diz “sem TXT de reposicao”, e a orientação operacional estende esse corte à exportada fora da guarda. O 0115 adota o corte, embora sua primeira linha ponha o LEIS.md vivo acima dele. A conferência do 0105 aceitou o corte pela data. Pela hierarquia literal do 0115, a incompatibilidade permanece no texto. [x_avais.txt:1] [x_avais.txt:6] [x_leis_vivo.md:158] [app/docs/CORTES.md:663] [.claude/skills/dinheiro-e-exportacao/SKILL.md:25–33]

## Conferência dos demais itens

| Item | Conferência |
|---|---|
| **Hierarquia, escopo e 2130(a)** | **CONFERE** quanto ao aval explícito para o motor dentro do escopo registrado e à autoridade única. O V6 mantém o separador por classe e as portas existentes, desloca previsto + 4 h para C9 e conserva o limite de 26 h. No 0115, a L-115 dá o papel posicional à última batida depois de pausa fechada, e o dia vem do juiz pela L-085. O texto integral autônomo do 2130 está [nao verificado]. [x_avais.txt:1–4] [x_backlog_linha.txt:1] [x_confere_0105_r.md:25] [CLAUDE.md:119] [app/docs/PROMPTS.md:2852] [x_leis_vivo.md:119] [x_leis_vivo.md:155] |
| **2130(b) e PAR** | **CONFERE** quanto a “sem data civil”, leitura de D+1 do juiz, preservação de falta/DSR e devolução dos deltas de intervalo à base. A L-085 inclui DSR no dia da jornada, e a L-088 usa o previsto do dia para a falta. A ressalva de publicação é o achado 2. A ordem de preservar a base no noturno da pausa por duração é expressa. [x_avais.txt:3–4] [x_leis_vivo.md:119] [x_leis_vivo.md:122] [x_logs_PAR-PELO-TURNO_verif_c36_r.md:3–11] |
| **2130(c), TOLERÂNCIA 01, 03–06, 08 e 11–13** | **CONFERE** a separação entre tolerância de marcação e pausa, o alinhamento pelo juiz, “não sei” restrito ao pendente, a preservação da lavra pela L-095, o C9 do juiz sem campo novo e a volta do teto de HE por pausa à base. A L-093 dá o teto `previsto − trabalhado` para a soma de atraso e saída antecipada. Os **4 min** dependem da fixture, e a linha antiga de 13 está [nao verificado]. [x_avais.txt:5] [x_leis_vivo.md:80] [x_leis_vivo.md:113] [x_leis_vivo.md:115] [app/docs/PROMPTS.md:2852] [app/docs/PROMPTS.md:3635] |
| **TOLERÂNCIA 07** | **CONFERE.** O corte 529 diz literalmente “diferenca > 0 = PAREI com numero” no DIFF sombra da comp 11. A explicação no chat vem depois da parada. [x_avais.txt:5] [app/docs/CORTES.md:529] |
| **2130(d), regra (d), piso e SDF** | **CONFERE** a preservação dos critérios vigentes do export e a proibição de fazer um colaborador sumir por exceção ou `continue`, com a ressalva da função no achado 1. A L-033 mantém pagável o dia com E/S e furo só de intervalo. O316 item 4 registra o marco sobrando de 0 ou 1 min, implementado com o limiar de 60 s. O teste do caso `S01:00/E01:02` exige 60 min indenizados, e o piso de gozo é 15 min. O nome da escala pode identificar a lista de homologação SDF. O reconhecimento pelo motor exige cadastro com leitor, conforme a linha 81. O resultado da c44 e o cadastro SDF real estão [nao verificado]. [x_avais.txt:3] [x_leis_vivo.md:81] [x_leis_vivo.md:83] [app/folha/export.py:1368–1375] [app/docs/BACKLOG.md:1787] [app/ponto/turnos.py:124–138] [app/ponto/turnos.py:478–482] [app/ponto/tests/test_bug100_intra_da_autoridade.py:80–99] | [nao verificado]
| **FOLHA, onde toca a PAR** | **CONFERE** a exclusão de exportada do escopo da PAR, a guarda de 09/2026 e a existência da flag com a ajuda citada. O comportamento sem motivo na cópia é trabalho do construtor. A ressalva textual sobre o TXT é o achado 5. O brief, a vez efetiva e o resultado da c27 estão [nao verificado]. [x_avais.txt:6] [app/docs/PROMPTS.md:2852] [x_leis_vivo.md:158] [app/ponto/services/fechamento.py:39–53] [app/ponto/management/commands/recalcular_fechamento.py:87–88] |
| **“Pronto em cada uma”, ORÁCULO e INSTRUMENTO** | **CONFERE.** Bateria pela regra verde → verificador sem bloqueio → DIFF sombra comp 11 por empresa **2, 3 e 4** → Opus final. A L-114 dá à bateria a certificação e ao DIFF a medição do impacto. O V6 acrescenta os 29 casos, papéis das batidas, negativos e antes × depois na sombra. A L-105 põe o instrumento em pouso próprio após o produto. As leis citadas para ORÁCULO existem. A correspondência individual dos itens 3–5 está [nao verificado]. A parada é da obra; a fila segue. [x_avais.txt:7–8] [x_backlog_linha.txt:1] [app/docs/PROMPTS.md:2852] [x_leis_vivo.md:71] [x_leis_vivo.md:82–84] [x_leis_vivo.md:119–121] [x_leis_vivo.md:133] [x_leis_vivo.md:155–156] [CLAUDE.md:168] | [nao verificado]

## As oito divergências do 0105

| Nº | Situação no 0115 |
|---|---|
| **1 · Universo do TXT e trava do lote** | **RESOLVIDO** quanto à regra pelo trecho “a porta do export [...] NAO muda no comboio” e pela vedação a sumiço por exceção ou `continue`. O 0115 retira a ordem de mover exclusões individuais para a trava do lote. **SEGUE ABERTO** o nome da montagem, achado 1. [x_avais.txt:3] [app/folha/export.py:819–827] [app/folha/porta_export.py:530–537] |
| **2 · Publicação sem veredito** | **SEGUE ABERTO.** O trecho “publicacao sem veredito pela L-097” conserva a ambiguidade do achado 2. [x_avais.txt:4] [x_leis_vivo.md:117] |
| **3 · Dia publicado pelo R3** | **RESOLVIDO** pelo trecho “fica com dia do par” e pela exigência de “juiz unico”. Publicar dia para a dupla na c36 é trabalho do construtor. [x_avais.txt:4] [x_logs_PAR-PELO-TURNO_verif_c36_r.md:5] | [nao verificado]
| **4 · Data civil no filtro da ata** | **RESOLVIDO** pelo “sem data civil” na própria cláusula PAR. O filtro herdado é trabalho do construtor. [x_avais.txt:4] [app/ponto/motor_calculo_v2.py:727–735] |
| **5 · Herança de 6 h** | **RESOLVIDO** para o caso da sonda pelo trecho “motor le o D+1 do juiz”. A regra geral da herança já tem dono na VAO-DA-JORNADA-JUIZ, com a borda de 6 h exatas em fatia própria. A aplicação na cópia é trabalho do construtor. [x_avais.txt:4] [x_cortes_obra.txt:658] [app/docs/PROMPTS.md:3481] [app/docs/PROMPTS.md:3497] [app/docs/PROMPTS.md:3609] |
| **6 · Leitor do intervalo** | **SEGUE ABERTO** quanto a template versus DNA. “Cada pausa do dia julgada pela mesma lista” esclarece o julgamento individual, com a lacuna do achado 3. [x_avais.txt:3] [app/ponto/juiz_batida.py:153–168] [app/escala/models.py:1184–1219] |
| **7 · Fundamento do zero indenizado** | **SEGUE ABERTO** quanto à remissão à L-032, achado 4. **RESOLVIDO** quanto ao caso de uma ponta pelo trecho “sem resposta ou recusada indeniza”. [x_avais.txt:3] [x_leis_vivo.md:79] [x_leis_vivo.md:82] [app/docs/CORTES.md:424] |
| **8 · Corte 529** | **RESOLVIDO** pelo trecho “diferenca > 0 no DIFF = PAREI com numero”. [x_avais.txt:5] [app/docs/CORTES.md:529] |

## Trabalho do construtor

- **PAR, R3:** retirar a publicação de dia para a dupla que o juiz deixou aberta, conforme o caso da c36. [x_logs_PAR-PELO-TURNO_verif_c36_r.md:5]
- **PAR, data civil:** retirar a atribuição substituta do filtro da ata e do laço mensal nos casos sem dia julgado. [app/ponto/motor_calculo_v2.py:727–735] [app/ponto/motor_calculo_v2.py:2659–2667]
- **Herança:** respeitar o D+1 publicado no caso da sonda e observar o escopo já atribuído à VAO-DA-JORNADA-JUIZ para a regra geral. [x_logs_PAR-PELO-TURNO_verif_c36_r.md:6] [app/ponto/motor_calculo_v2.py:2663–2691] [app/docs/PROMPTS.md:3609] [nao verificado]
- **PAR, intervalo:** recompor os valores da base nos deltas da c36, inclusive os efeitos sobre a cauda e o partido. [x_avais.txt:4] [x_logs_PAR-PELO-TURNO_verif_c36_r.md:8–11]
- **PAR, pendência em excesso:** conferir o 12×36 com dia julgado e furo só de pausa, que a c36 levou a `nao_decide`. [x_leis_vivo.md:83] [x_logs_PAR-PELO-TURNO_verif_c36_r.md:13]
- **PAR, C9:** o fecho ainda usa previsto + 4 h para separar, e `teto_na_lista` lê o carimbo dessa separação. [app/docs/PROMPTS.md:2852] [app/ponto/turnos.py:1438–1460] [app/ponto/services/teto_na_lista.py:68]
- **INTERVALO:** aplicar o devido cadastrado e remover o teto mínimo e a tolerância legados do cálculo da pausa batida a menor. [x_leis_vivo.md:80] [app/ponto/motor_calculo_v2.py:2077–2084] [app/ponto/motor_calculo_v2.py:3075–3092]
- **FOLHA, motivo obrigatório:** a ajuda anuncia recusa, o comando omite o argumento quando vazio e o serviço registra “sem motivo declarado” e prossegue para a guarda. A recusa pedida pelo 0115 ainda precisa de efeito no caminho genérico. [x_avais.txt:6] [app/ponto/management/commands/recalcular_fechamento.py:87–88] [app/ponto/management/commands/recalcular_fechamento.py:127–132] [app/ponto/services/fechamento.py:728–749]

Identidade Git do hash, árvore efetiva das voltas c37 e c44, conjunto integral dos 29 casos, bateria, DIFF sombra por empresa e Opus final [nao verificado].

## 12/12 06:34 · sessao f5306c3e053a · CANARIO-MODELO · leitura · origem=Code

RESUMO: achado 5 | proximo: devolver os cinco achados ao chat antes da próxima volta do construtor | onde: x_avais.txt:3–6

Conferi o `CONFERE-RESPOSTAS-1112-0115` em somente leitura e entrego o `r.md` no chat. Usei o `x_leis_vivo.md` para a lei vigente e a árvore fornecida para conferir o código. A identidade Git do hash, os bytes da c37, o laudo da c44 e os resultados dos portões estão [nao verificado]. [x_avais.txt:1–8] [x_backlog_linha.txt:1]

## Divergências do AVAL

1. **Regra (d) — a função citada pertence ao Retrato.** O aval chama `classificar_export/montar_linhas` de “porta do export”. A view do TXT chama `abrir_a_porta`, classifica com `classificar_export` e monta o arquivo com `montar_linhas_export`. O símbolo literal `montar_linhas` existe em `retrato_folha.py` e monta uma linha por pessoa para o Retrato. A ordem de preservar a porta e impedir novos sumiços por exceção ou `continue` é clara. A referência nominal alcança outra função. [x_avais.txt:3] [app/folha/views.py:133–140] [app/folha/views.py:185–188] [app/folha/views.py:231–237] [app/folha/export.py:795–803] [app/folha/retrato_folha.py:1175–1187]

2. **PAR — “pendencia no partido e publicacao sem veredito” ainda deixa o veredito indeterminado.** A L-097 manda classificar a HE de ponta como pendente, preserva o trabalhado e o noturno da cauda e manda pagar direto pelo ciclo o feriado com escala certa. O 2130(b), na transcrição anterior, diz “sem dia julgado = ‘nao sei’”. O contrato da PAR também registra a cauda do turno que vira com trabalhado integral, zero HE automática e pendência na Gestão mesmo em dia de dobra. O 0115 nomeia o juiz do dia, mas a cláusula de publicação ainda deixa ao construtor decidir se “sem veredito” significa falta da decisão de HE, falta de dia julgado ou falta de decisão da pausa, e qual publicação a pendência do partido segura. [x_avais.txt:4] [x_leis_vivo.md:117] [x_confere_0105_r.md:9–11] [app/docs/PROMPTS.md:3667] [x_logs_PAR-PELO-TURNO_verif_c36_r.md:13]

3. **INTERVALO (a) — a lista nomeada é do template.** O 0115 passou a mandar julgar cada pausa pela lista de entrada, o que resolve a leitura pelo total devolvido por `intervalo_cadastrado`. A lista que a função efetivamente lê é `TipoEscala.pausas_do_dia`, que consulta o template e seus overrides. A L-020 torna soberano o DNA congelado da célula, e a cópia tem leitores das pausas desse DNA em `EscalaColaborador.pausas_do_dia` e `periodos_do_dia`. Quando a célula declara uma pausa diferente da lista atual do template, o texto de (a) ainda aponta para a lista errada, inclusive para pausas com valor positivo. [x_avais.txt:3] [x_leis_vivo.md:71] [x_leis_vivo.md:80] [app/ponto/juiz_batida.py:136–180] [app/ponto/juiz_batida.py:253–263] [app/escala/models.py:298–308] [app/escala/models.py:1177–1219] [nao verificado]

4. **INTERVALO (b) — a remissão “zero declarado e DNA sem chave” não determina o caso legado.** A L-020 estabelece a soberania da célula. O corte das 11:15 manda descontar `intervalo_duracao_min`, inclusive o padrão de 60, e a pausa declarada sem janela fixa. Nenhum dos dois define o desconto quando falta a chave `intervalo_livre`. A cópia distingue `dna sem modo de intervalo` de `dia sem pausa no dna`. O corte 530 trata de outra chave e outra saída, `dna.marcos` nulo no **previsto**. A remissão do 0115 deixa em aberto qual tratamento vale para o desconto do DNA legado. [x_avais.txt:3] [x_leis_vivo.md:71] [app/docs/PROMPTS.md:3651] [app/docs/CORTES.md:530] [app/ponto/juiz_batida.py:399–419] [app/ponto/tests/test_o62_pausa_sem_marco_no_dia.py:105–130]

5. **FOLHA e hierarquia — há dois comandos escritos para o TXT da exportada fora da guarda.** O 0115 manda “sem TXT de reposicao”, conforme `ESPELHO-ONLINE`. O verbete vivo que o próprio aval cita diz “o TXT novo substitui e o anterior fica guardado”. Ambos sustentam o aviso ao DP e o caminho genérico fora da guarda. Para o TXT, o 0115 adota o corte e ao mesmo tempo declara `LEIS.md vivo > corte`. A divergência é entre os textos aplicáveis ao mesmo caminho. [x_avais.txt:1] [x_avais.txt:6] [x_leis_vivo.md:157–158] [app/docs/CORTES.md:663]

## Conferência dos demais itens

| Item | Veredito |
|---|---|
| Hierarquia, escopo e PAR V6 | **CONFERE**, com a colisão do TXT registrada acima. A autorização do 2130 registrada no BACKLOG libera o motor **no escopo**, como exige a zona inviolável. O V6 mantém antecipação e prorrogação na mesma jornada, separador por classe, previsto + 4 h como C9, limite de 26 h e as portas existentes. O dossiê confirma esses requisitos. O literal integral autônomo do 2130 está [nao verificado]. [x_avais.txt:1–2] [x_backlog_linha.txt:1] [x_logs_PAR-PELO-TURNO_DOSSIE_dossie_d1.md:12] [app/docs/PROMPTS.md:2852] [CLAUDE.md:119] |
| 2130(a)/(b) — juiz, dia, falta e DSR | **CONFERE** quanto à origem do dia e à frequência. A L-085 fixa o início da jornada, inclusive para o DSR. A L-115 dá à última batida o papel de saída após pausa fechada. “Juiz unico: motor le o D+1 do juiz” e “sem data civil” dão a regra para R3 e para o filtro. A falta continua pelo dia obrigatório. O zero declarado do fechamento pela L-103 tem objeto próprio. [x_avais.txt:4] [x_confere_0105_r.md:11–15] [x_leis_vivo.md:119–122] [x_leis_vivo.md:131] [x_leis_vivo.md:155] |
| 2130(c) — intervalo, tolerância e C9 | **CONFERE** para a fórmula `devido − batido`, sem tolerância, e para o adiamento da flag. O contrato V2 de INTERVALO dá desconto do cadastrado e intra zero no dia sem batida de pausa. Para uma ponta só, o corte do miolo manda perguntar e indenizar se a resposta faltar ou for recusada. O C9 vem do juiz, com leitor existente em `teto_na_lista`. A L-095 preserva o lavrado, e a L-093 limita a soma da pontualidade ao tempo que faltou. O gabarito de **4 min** e a referência do item 13 no brief de TOLERANCIA estão [nao verificado]. [x_avais.txt:3–5] [x_leis_vivo.md:79–82] [x_leis_vivo.md:113] [x_leis_vivo.md:115] [app/docs/BACKLOG.md:2863] [app/docs/CORTES.md:424] [app/docs/PROMPTS.md:3667] [app/ponto/services/teto_na_lista.py:68] |
| SDF e piso | **CONFERE** no recorte escrito. A linha 81 exige cadastro para reconhecer SDF e fixa zero indenizado, com ou sem batida. O aval permite o nome na lista de homologação. O316 item 4 registra 0 ou 1 min como marco sobrando. A cópia usa 60 s para o eco, 15 min para o gozo e tem teste que exige 60 min indenizados no caso `S01:00/E01:02`. [x_avais.txt:3] [x_leis_vivo.md:81] [app/docs/PROMPTS.md:1259] [app/ponto/turnos.py:92–109] [app/ponto/turnos.py:478–482] [app/ponto/tests/test_bug100_intra_da_autoridade.py:80–99] | [nao verificado]
| 2130(d) — retenção, guarda e motivo | **CONFERE** quanto a preservar o critério da porta, à guarda exclusiva de 09/2026 e à existência da flag. A L-033 mantém pagável o furo só de pausa com E/S batidas. A ajuda de `--motivo-exportada` diz expressamente que sem o motivo a exportada recusa. A recusa efetiva fica no trabalho abaixo. O V6 veda exportada à PAR. O brief refeito e os bytes da c27 estão [nao verificado]. [x_avais.txt:3] [x_avais.txt:6] [x_leis_vivo.md:83] [x_leis_vivo.md:158] [app/docs/PROMPTS.md:2852] [app/ponto/services/fechamento.py:39–53] [app/ponto/management/commands/recalcular_fechamento.py:87–88] |
| TOLERANCIA 07 | **CONFERE.** O corte 529 manda DIFF na sombra da comp 11 e diz literalmente “diferenca > 0 = PAREI com numero”. O 0115 retirou a exceção para diferença explicada por lei. [x_avais.txt:5] [app/docs/CORTES.md:529] |
| “Pronto em cada uma” e INSTRUMENTO | **CONFERE.** A L-114 dá à bateria pela regra a certificação e ao DIFF a medição de impacto. O 0115 ordena bateria verde → verificador sem bloqueio → DIFF sombra comp 11 por empresa 2, 3 e 4 → Opus final. O V6 exige os 29 casos com papel das batidas, negativos e antes × depois. A L-105 manda produto primeiro e instrumento em pouso próprio. A L-087 dá o papel à ata contra o DNA, e a L-034 dá precedência ao regime da empresa. O enunciado integral dos itens 3–5 do ORÁCULO está [nao verificado]. [x_avais.txt:7–8] [x_backlog_linha.txt:1] [app/docs/PROMPTS.md:2852] [x_leis_vivo.md:84] [x_leis_vivo.md:121] [x_leis_vivo.md:133] [x_leis_vivo.md:156] | [nao verificado]

## Os oito achados do 0105

| Nº | Situação no 0115 |
|---|---|
| 1 | **RESOLVIDO** quanto ao universo e à trava do lote por “a porta do export [...] NAO muda” e pela vedação de **criar** colab sumido. A referência a `montar_linhas` é a divergência nominal nº 1 desta conferência. [x_confere_0105_r.md:7] [x_avais.txt:3] |
| 2 | **SEGUE ABERTO.** “Publicacao sem veredito pela L-097” ainda deixa indeterminado qual veredito pode faltar. Divergência nº 2. [x_confere_0105_r.md:9] [x_avais.txt:4] [x_leis_vivo.md:117] |
| 3 | **RESOLVIDO** como texto por “fica com dia do par” e “juiz unico: motor le o D+1 do juiz”. A publicação do dia pelo R3 relatada na c36 é trabalho do construtor. [x_confere_0105_r.md:11] [x_avais.txt:4] [x_logs_PAR-PELO-TURNO_verif_c36_r.md:5] |
| 4 | **RESOLVIDO** como texto por “sem data civil”, agora escrito na PAR. O filtro herdado é trabalho do construtor. [x_confere_0105_r.md:13] [x_avais.txt:4] [app/ponto/motor_calculo_v2.py:727–735] |
| 5 | **RESOLVIDO** como texto por “motor le o D+1 do juiz”. A reatribuição herdada tem dono escrito em `VAO-DA-JORNADA-JUIZ`. A borda exata tem fatia própria. [x_confere_0105_r.md:15] [x_avais.txt:4] [app/docs/PROMPTS.md:3481] [app/docs/PROMPTS.md:3497] [app/docs/PROMPTS.md:3609] |
| 6 | **SEGUE ABERTO** quanto à fonte. “Cada pausa do dia julgada pela mesma lista” retira o agregado como gabarito, mas ainda nomeia a lista do template. Divergência nº 3. [x_confere_0105_r.md:17] [x_avais.txt:3] [app/ponto/juiz_batida.py:153–168] [x_leis_vivo.md:71] |
| 7 | **RESOLVIDO** quanto ao alcance do zero e da indenização. O 0115 separa “nao batido [...] 0 indenizado” de “uma ponta so batida [...] sem resposta ou recusada indeniza”. O V2 da INTERVALO fundamenta o zero integralmente sem batida, a L-032 fundamenta o desconto e o corte do miolo fundamenta a segunda figura. A remissão ao DNA legado é a divergência nº 4 desta conferência. [x_confere_0105_r.md:19] [x_avais.txt:3] [x_leis_vivo.md:82] [app/docs/BACKLOG.md:2863] [app/docs/CORTES.md:424] |
| 8 | **RESOLVIDO** por “diferenca > 0 no DIFF = PAREI com numero”, literal do corte 529. [x_confere_0105_r.md:21] [x_avais.txt:5] [app/docs/CORTES.md:529] |

## Trabalho do construtor

- **PAR — R3.** A c36 publicou dia para a dupla `13–17` sem veredito do par. Os 240 min no aberto já eram creditados na base. [x_logs_PAR-PELO-TURNO_verif_c36_r.md:5] [app/ponto/motor_calculo_v2.py:2800–2858]
- **PAR — filtro da ata.** A cópia ainda usa data civil como valor de ausência, e a c36 eliminou o par `06h00–06h30` antes da pendência. [app/ponto/motor_calculo_v2.py:727–735] [app/ponto/motor_calculo_v2.py:2659–2667] [x_logs_PAR-PELO-TURNO_verif_c36_r.md:6]
- **VAO-DA-JORNADA-JUIZ — herança.** A c36 contabilizou em D o segundo par julgado D+1. A distinção entre a herança geral `<= 6 h` e o corte de feriado `< 6 h` tem dono e fatia escritos. Feriado nessa sonda [nao verificado]. [x_logs_PAR-PELO-TURNO_verif_c36_r.md:6] [app/ponto/motor_calculo_v2.py:2666–2691] [x_cortes_obra.txt:658] [app/docs/TICKETS.md:1205–1206]
- **PAR — retorno do intervalo à base.** O laudo registra os deltas em trabalhado, HE semanal, pausa batida e cauda, além do caso de piso `120→60` e do desconto de 135 min com célula sem pausa. [x_avais.txt:4] [x_logs_PAR-PELO-TURNO_verif_c36_r.md:8–15]
- **PAR — pendência em excesso.** A c36 levou rubricas a `nao_decide` no 12×36 com dia julgado e furo só de intervalo, classe que a L-033 mantém pagável. [x_logs_PAR-PELO-TURNO_verif_c36_r.md:13] [x_leis_vivo.md:83]
- **PAR — teto e C9.** A cópia ainda corta pelo previsto + 4 h no fecho principal. O contrato V6 manda publicar C9 nesse limiar e manter o limite de 26 h. [app/ponto/turnos.py:1426–1436] [app/ponto/services/teto_na_lista.py:68] [app/docs/PROMPTS.md:2852]
- **INTERVALO — fórmula e flag.** A cópia ainda usa `max(cadastro, piso)` e tolerância no suprimido. A leitura da flag continua adiada. [app/ponto/motor_calculo_v2.py:925–935] [app/ponto/motor_calculo_v2.py:2077–2084] [app/ponto/motor_calculo_v2.py:3073–3092] [x_leis_vivo.md:79–80]
- **FOLHA — motivo e aviso.** O comando segue para o serviço com motivo vazio, e o serviço registra “sem motivo declarado”. O caminho de Pauta DP já compara antes e depois quando o gravado exportado muda. [app/ponto/management/commands/recalcular_fechamento.py:127–132] [app/ponto/services/fechamento.py:728–739] [app/ponto/services/fechamento.py:613–624] [app/ponto/services/fechamento.py:1521–1526]

_12560 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
