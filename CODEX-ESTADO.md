# CODEX-ESTADO

> Ultima resposta processada: **11/12/2026 19:36** · publicado em **11/12/2026 19:35** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 11/12 19:36 · sessao 799d8850c8ce · SAIDA-NOTURNA-NO-DIA-CERTO · verificador · origem=Code

RESUMO: bloqueia 2 | proximo: impedir o fecho com irma pronta e restringir a mudanca da ancora ao D2 | onde: app/chamados/services/becos.py:60

Conferi a cópia em modo somente leitura e entrego aqui o conteúdo do `r.md`. As linhas abaixo são da cópia. O vínculo Git da árvore com `2eb6bf9e7` fica **[nao verificado]** porque a cópia veio sem metadados Git. O hash consta no recorte fornecido. `x_red_c18.txt:1`

## 1. Os três bloqueios da c17

1. **Legado já materializado — resolvido na origem.** O Resolver admite o legado sem validação quando o C6 ainda o dá por vivo. A validação preserva a materialização anterior e consulta C7 se a fila da disputa estiver vazia. O selo verifica uma chamada a `fechar` e zero replantios. `app/ponto/services/veredito_celula.py:275` · `app/chamados/services/validacao.py:858` · `app/chamados/services/validacao.py:877` · `app/ponto/tests/test_resolver_f1a.py:294`
2. **Irmã pronta — bloqueio 1.** A guarda do Resolver agora respeita a fila nos dois tipos. Com pai resolvido, o `on_commit` abre outro caminho. O beco vê as perguntas respondidas, consulta C7 e chama `fechar` mesmo com a irmã validada e ainda sem plantio. O C6 exclui a validada das vivas, e o Regularizar procura uma disputa aberta. Reproduzi uma chamada indevida a `fechar` com `HX-BECO` para irmã `hora` e `data_hora`. As mesmas sondas passaram com pai ausente ou aberto. O caso com pai resolvido pela porta HTTP fica **[nao verificado]**. `app/chamados/services/validacao.py:877` · `app/chamados/signals.py:252` · `app/chamados/services/becos.py:31` · `app/chamados/services/becos.py:60` · `app/chamados/juizes.py:1619` · `app/chamados/services/fio.py:179` · `app/chamados/services/fio.py:831` · `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:755`
3. **Lavra comum — resolvido na origem.** A lavra voltou à posição anterior ao `atomic` do registrador. Na colisão, ela roda em modo estrito dentro do `atomic` externo que cobre a recusa inteira. `app/chamados/models.py:3766` · `app/chamados/models.py:3773` · `app/chamados/services/materializacao.py:1931` · `app/chamados/veredito_lavrado.py:276`

Com fila vazia, a cauda consulta o C7 da própria disputa. Na sonda em memória, uma muda viva ou uma resposta sem veredito impediu `fechar`. Uma pergunta de outra disputa ficou fora da consulta. A eleição da outra metade do intervalo também exige a mesma disputa. C7 ausente levantou `AttributeError` e C7 falho propagou o `RuntimeError` injetado. O caminho do callback tem o `engolir` preexistente. `app/chamados/services/materializacao.py:2305` · `app/chamados/services/materializacao.py:2396` · `app/chamados/services/materializacao.py:150` · `app/chamados/models.py:2072` · `app/chamados/models.py:2086` · `app/chamados/signals.py:247`

## 2. Atomicidade da recusa D2

Na porta `_carimbar_recusa`, a releitura inclui a célula. Com lâmpada `is True` e aceite do escritor, carimbo, autor, instante, lavra, motivo e ocorrência aplicável ficam na mesma transação. Uma exceção reverte a escrita e restaura a instância. A falha da irmã sem destino também sobe e impede que a principal ganhe outra recusa. A ocorrência exige destino e aceite do carimbo ou mudança real de motivo. `app/chamados/services/materializacao.py:1915` · `app/chamados/services/materializacao.py:1938` · `app/chamados/services/materializacao.py:1944` · `app/chamados/services/materializacao.py:2265` · `app/chamados/models.py:3692` · `app/chamados/models.py:3766` · `app/chamados/tests/test_a27_recusa_com_dono.py:150`

Com `False` ou `None`, **o carimbo e a lavra ficam vazios**. A recusa ainda grava o motivo novo e, havendo destino, a ocorrência. A devolução tira a validação antes da quitação e preserva a resposta e a batida alheia. O selo noturno exige esses efeitos desde S148, com a batida oposta em D+1. `app/chamados/models.py:3695` · `app/chamados/services/materializacao.py:1941` · `app/chamados/services/materializacao.py:2484` · `app/chamados/services/validacao.py:318` · `app/chamados/services/validacao.py:874` · `app/ponto/registro_batida.py:213` · `app/chamados/tests/test_a27_recusa_com_dono.py:119`

## 3 e 6. Escopo e MENOS-E-MAIS

**Bloqueio 2 — o ato da âncora ainda muda o contrato de uma pergunta anterior fora da colisão.** Toda validação direta inédita de `data_hora` antecipa **todas** as prontas de menor PK e as chama com `propagar_mudanca=True`. Se uma anterior sem relação com a âncora muda de escopo sob a trava, a exceção interrompe a validação da âncora antes do seu carimbo. No lote comum, a mesma recusa entra em `erros` e o lote segue. m1 e m14 justificam preservar o commit anterior quando ele causa a colisão e devolver a âncora no próprio ato. Esses selos deixam sem prova a mudança de contrato para a anterior sem colisão. A fatia ainda excede o item 1 da decisão 1855. `app/chamados/services/validacao.py:814` · `app/chamados/services/validacao.py:830` · `app/chamados/services/materializacao.py:2380` · `app/chamados/services/materializacao.py:2464` · `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:458` · `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:461`

Do c17 ao c18, saíram o atalho terminal, o adiamento geral do beco e a contagem especial do lote comum. Voltaram o fecho avulso com fila vazia e a lavra comum na posição da base. Entraram os selos de S148 noturno, legado e Regularizar pelo Fio. A validação ainda transporta IDs tentados e contagem da âncora para a cauda. Também sobrou o auxiliar de teste `_confirmar_pai_resolvido_e_autocommit`, sem chamada na cópia. `app/chamados/services/validacao.py:877` · `app/chamados/services/validacao.py:891` · `app/chamados/services/materializacao.py:2475` · `app/chamados/signals.py:247` · `app/chamados/models.py:3766` · `app/chamados/tests/test_a27_recusa_com_dono.py:79` · `app/chamados/tests/test_a27_recusa_com_dono.py:471` · `app/chamados/tests/test_a27_recusa_com_dono.py:518` · `app/ponto/tests/test_resolver_f1a.py:294`

Os diffs fornecidos mostram reuso da lâmpada, do escritor de carimbo e do C7. A captura genérica da materialização agora relança a falha marcada da colisão, e a lavra estrita relança a falha do juiz. O tratamento comum preexistente continua nas mesmas fronteiras. O incremental fornecido não lista escrita em `app/docs/`. A verificação Git desse diretório no acumulado fica **[nao verificado]**, pois o patch acumulado o exclui. `app/chamados/models.py:3692` · `app/chamados/models.py:3774` · `app/chamados/services/materializacao.py:2265` · `app/chamados/services/materializacao.py:2308` · `app/chamados/veredito_lavrado.py:276`

## 4. Mutantes

Reapliquei m1–m17 isoladamente em memória. Para cada um, rodei um selo dirigido e obtive **uma falha de asserção e zero erros**. Os 61 testes locais selecionados passaram na cópia original. No anexo com banco, a candidata tem 249 verdes e todos os mutantes têm falhas. m3 e m8 também têm erros nessa rodada. A causa desses erros adicionais fica **[nao verificado]**. `app/chamados/tests/e4_catracas.py:4` · `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:29` · `app/ponto/tests/test_resolver_f1a.py:61` · `app/ponto/tests/test_resolver_passa_na_frente.py:116` · `x_red_c18.txt:1` · `x_red_c18.txt:12` · `x_red_c18.txt:17`

| Mutantes | Efeito verificado |
|---|---|
| m1, m14, m15, m17 | Commit anterior preservado, devolução da âncora no próprio ato, total repassado e tentativa única. `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:458` · `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:461` · `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:777` · `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:792` |
| m2, m5, m6, m7, m16 | Irmã pronta segura o fecho direto, o legado consulta C7 e o carimbo terminal sozinho conta zero. R2 e R4 fixam os totais 1 e 2. `app/ponto/tests/test_resolver_f1a.py:290` · `app/ponto/tests/test_resolver_f1a.py:294` · `app/ponto/tests/test_resolver_f1a.py:307` · `app/ponto/tests/test_resolver_f1a.py:398` · `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:783` · `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:786` |
| m3, m4, m8–m13 | Lavra persistida, falha da irmã sem destino, `True` estrito, célula fresca, ocorrência condicionada e rollback. `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:114` · `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:123` · `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:139` · `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:180` · `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:200` · `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:222` · `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:795` |

**Sobrou um mutante relevante.** Transformar exceção de `pode_fechar()` em veto silencioso na cauda deixou os 61 testes verdes. A sonda dirigida distingue o mutante porque exige que o erro suba. Sobrevivência na bateria com banco **[nao verificado]**. `app/chamados/services/materializacao.py:2308`

## 5. Bloqueios de c10 a c15

O caso recuperável do c15 segue resolvido. A falha depois da ocorrência da âncora sobe e reverte o ato dela, preservando a saída anterior. A cópia também conserva os selos de devolução sob a mesma trava, falha da irmã sem destino e colisão entre as metades revertidas. A conferência item a item dos demais bloqueios c10–c15 fica **[nao verificado]**, pois os laudos correspondentes não vieram no dado. `app/chamados/tests/test_a27_recusa_com_dono.py:318` · `app/chamados/tests/test_a27_recusa_com_dono.py:479` · `app/chamados/tests/test_a27_recusa_com_dono.py:150` · `app/chamados/tests/test_bug_par_projetado.py:930`

## 7. Inteira, Opus e pouso [nao verificado]

**Ainda não.** Corrigir a quitação com pai resolvido e selar Resolver → Regularizar com as duas irmãs prontas pela porta real. Restringir a mudança da âncora e manter o RED da saída anterior. Selar também a propagação da falha de C7. Depois, certificar a árvore corrigida com recorte, mutantes, inteira e Opus final no mesmo hash. Inteira, Opus final e estado do B3 **[nao verificado]**. `app/chamados/services/becos.py:60` · `app/chamados/tests/test_a27_recusa_com_dono.py:518` · `app/chamados/services/validacao.py:814` · `app/chamados/services/materializacao.py:2308` · `CLAUDE.md:158` · `app/docs/CORTES.md:638`

D1, leitores e Vigia D2, e D3 continuam devidos na obra completa. O estado de `#51467`, `#56641` e o contador em produção ficam **[nao verificado]**. `app/docs/BACKLOG.md:2581` · `app/chamados/juizes.py:774` · `app/chamados/services/relavra_via.py:181` · `app/chamados/services/vigia_fio.py:822`

## 11/12 19:35 · sessao ddea314bdad8 · - · - · origem=Ronald (tmux)

Confirmei o commit `963934482633dff213d51a0fb14962133fb9327a` pelo Git da worktree indicada. O diff integral mantém `GUARDA_COMPETENCIA` e não altera `app/folha/`. Não acrescenta captura `except`. Os novos usos de `timezone.now()` nos testes estão em classes congeladas. Gravações e emissões históricas em produção [nao verificado]. `x_rotulos_recorte.txt:1` · `app/ponto/services/fechamento.py:39,758,777` · `app/ponto/tests/test_feriado_um_juiz_porta.py:15` · `app/ponto/tests/test_bob_dia_pago_se_contradiz.py:43–47`

1. **C9 paga pausa dentro da HE.** A sonda com o pareador e o MotorComercial reais, sem ORM, usou cadastro `09–13`, 60 extras declarados antes e `04E 06S 07E 13S`. O par tem C9 `540/480`, 480 trabalhados e 60 de pausa descontada. Publica 240 pendentes e, após autorizar, paga 240 HE. No trecho `04–08` há 180 trabalhados. Acrescentar a interseção dos trechos de HE com o trabalho líquido na origem e provar 180 pendentes e 120/60 autorizados pelas lavras e TXT. O teste integrado existente usa a figura sem pausa. `app/ponto/motor_calculo_v2.py:1620–1634,2022–2038,3627–3634` · `app/docs/LEIS.md:80` · `app/ponto/tests/test_feriado_um_juiz_porta.py:945–1003`
2. **O teto de 26 h perde no pós-fecho.** Reproduzi em memória DNA `07–06`, `07E` em D e `09:30S` em D+1. O ramo principal separa e a pós-passagem fecha o par de 26h30, pois o teto diário é 27h. A segunda pós-passagem tem a mesma lacuna. Preservar suas guardas e aplicar também o teto de 26 h. Cobrar 26 h e 26h+1s com teto cadastrado maior. M7 só ataca o ramo principal. `app/ponto/turnos.py:1049–1065,1140–1152,1408,1457` · `app/docs/PROMPTS.md:2852` · `x_mutantes_p16.patch`
3. **O C9 volta ao template com DNA vazio ou parcial.** Para `20E→05S` e template `20–00`, o pareador real devolveu C9 `540/480` com `{}` e com DNA contendo somente D+1. O motor também reduz `{}` a `None` em duas entradas. Preservar a distinção e validar explicitamente qualquer regra de folga-feriado dependente de marcos de template. `app/ponto/turnos.py:1266,1528,3274–3279` · `app/ponto/motor_calculo_v2.py:548–551,1004–1008` · `app/escala/utils.py:104–109` · `app/ponto/tests/test_feriado_um_juiz_porta.py:744–756`
4. **C9 FT longo tem dois valores de noturno.** Executei os dois medidores reais para `21D→23D+1`, sem pausa e com prorrogação. O medidor do motor retorna 1.560 e o da partição, que lê a união das janelas, retorna 1.500. A partição de FT-feriado mede de novo mesmo com C9. Mensal e DiaPago consomem seu valor, enquanto a soma do espelho lê o período. Publicar a união no escritor e exigir igualdade no C9 acima de 17 h que alcança a segunda janela noturna. `app/ponto/motor_calculo_v2.py:123–135,169–178,1121–1125` · `app/ponto/calculador/regras.py:405–408,432–450` · `app/ponto/services/fechamento.py:1222–1225` · `app/ponto/services/dia_pago.py:271–279` · `app/ponto/services/espelho.py:99–103`
5. **O riscado diverge entre leitores.** O espelho procura exclusivamente `instante_batida`, que a ata antiga pode não ter. Pode também substituir a grade já marcada ao encontrar órfã no mesmo minuto. Seu tooltip ainda lê o marco da grade. Calendário lê o marco do motor, mas o novo badge chama de pendente até o dia recusado. PDF imprime a lista e o estado do espelho. Acrescentar testes de ata antiga, colisão com órfã e recusa. Preservar a identificação comprovada e o sentido, marco e estado publicados. `app/escala/services/leitor_celula.py:173–194` · `app/ponto/services/espelho.py:691–727,878–887` · `app/templates/ponto/espelho.html:250` · `app/colaboradores/services/calendario.py:717–731` · `app/templates/colaboradores/partials/_calendario_grade.html:131–133` · `app/relatorios/pdf_espelho.py:629–643` · `app/ponto/tests/test_feriado_um_juiz_porta.py:847–859,1225–1257`
6. **A suite ampla já tem RED confirmado.** Executei os sete métodos B1 em memória, com `SimpleTestCase` substituído por `unittest.TestCase`. Um falhou porque exige a derivação removida em espelho. Migrar a prova para exigir as duas pontas publicadas e ausência de segunda decisão. Dois dublês de módulos do recorte amplo também não oferecem a nova API. A execução integrada desses dublês está [nao verificado]. `app/ponto/tests/test_b1_relogio_riscado_e_aviso.py:156–172` · `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:251–252` · `app/chamados/tests/e3_lu3_apoio.py:133–135` · `app/ponto/services/espelho.py:392–397,420`

`PeriodoCalculo.c9` tem uma atribuição na apuração, com o valor do pareador. Restam fallbacks legados na data civil do `DiaPago` quando o mapa não responde e no motor para previsto, intervalo e limite comercial em caso de erro. O fechamento normal entrega o mapa. A ausência de chave nessa porta em produção está [nao verificado]. `app/ponto/motor_calculo_v2.py:1444–1448,1518–1524,2825,3071,3789–3792` · `app/ponto/services/dia_pago.py:126–132` · `app/ponto/services/fechamento.py:1452`

O novo rótulo C9 também chama de fechado qualquer snapshot antigo da mesma chave. Um leitor de migração pode preservar o significado da lavra antiga até sua atualização. O dado raspado não informa se existe snapshot antigo ativo [nao verificado]. `app/ponto/services/teto_na_lista.py:8,91–109` · `app/escala/services/cadastro_realidade.py:429–439` · `app/config/crons.py:521`

## 11/12 19:35 · sessao 205a1a6ec60e · - · - · origem=Ronald (tmux)

- **Suite inteira já tem dois vermelhos reproduzidos em memória.** A catraca AST encontra oito sítios sem registro e onze obsoletos. O selo de ata legada dá `AttributeError` no novo contrato de `turnos_por_par`. Acrescentar só um mapa vazio faz o selo receber 778 min em vez de 419. Corrigir a proveniência dos pares e a substituição pela ata, mantendo o gabarito e preservando pares vizinhos independentes. `app/ponto/tests/test_contract_no_batida_date.py:467` · `app/ponto/tests/test_atela_pergunta_sem_par.py:692` · `app/ponto/motor_calculo_v2.py:752`
- **C9 autoriza pausa como HE.** Com `04E 04:30S 05:30E 13S`, marcos 09–13 e a pausa registrada 04:30–05:30, o mensal publica 480 trabalhados e 60 descontados. Retido, publica 300 pendentes. Autorizado, paga 120/180, embora a ponta tenha 240 efetivamente trabalhados. Usar o segmento descontado na pendência e na autorização e cobrar 120/120 no RED. `app/ponto/motor_calculo_v2.py:1620` · `app/ponto/motor_calculo_v2.py:2023` · `app/docs/LEIS.md:80`
- **C9 usa dois julgamentos de L-084.** Com escala 08–12 e par `D 12E → D+1 12S`, a lista recebe C9 1440/480 pelo relógio circular, enquanto o motor reconhece os desvios de 240/1440 min no dia julgado e retira o par da janela. Usar o mesmo julgamento pelos instantes ancorados e exigir que o aviso cadastral da L-084 não venha acompanhado de C9. `app/ponto/turnos.py:294` · `app/ponto/turnos.py:1533` · `app/ponto/motor_calculo_v2.py:1787` · `app/docs/LEIS.md:116`
- **C9 ressuscita bordas de template para uma célula vazia.** Em memória, `20E → +1 05S`, template 20–00 e mapa vazio produzem C9 540/480. Com a ausência de marcos de D explicitamente representada, o par fecha sem C9. Preservar essa distinção desde a célula em todo o caminho e conservar o controle que tem célula só em D+1. `app/ponto/turnos.py:1528` · `app/escala/utils.py:104` · `app/ponto/motor_calculo_v2.py:1007` · `app/ponto/tests/test_par_pelo_turno_p3.py:12`
- **L-132 fecha a figura de acordo total.** Em memória, ambas as bordas concordantes deram 240/300. Alterar só o dia publicado por uma das bordas, sem mudar os instantes, devolveu 540/0. D feriado devolveu 540/0 pelo corte explícito de feriado, enquanto só D+1 feriado deu 240/300. Mutante adicional retiraria a comparação de dia de uma das duas bordas. Os negativos escritos mudam as pontas, enquanto o novo RED deve manter pontas iguais e trocar apenas um dia. `app/ponto/motor_calculo_v2.py:2747` · `app/docs/CORTES.md:658` · `app/ponto/tests/test_par_pelo_turno_p1.py:354` · `app/ponto/tests/test_ramo2_heranca_vao.py:875`
- **Mutante de 26 h + 1 s sobreviveu a 20 testes puros.** Na candidata, 26 h exatas fecham e 26 h + 1 s não. No mutante ambos fecham. A variante +1 min segue recusada pelos dois. Acrescentar o negativo de +1 s no pareador, exigindo entrada aberta, saída órfã e ausência de C9. Sobrevivência nos 917 [nao verificado]. O mutante de igualdade no marco citado na p7 já tem RED. `app/ponto/turnos.py:1408` · `app/ponto/tests/test_o280_bateria_da_lei.py:2245` · `app/ponto/tests/test_pausa_zero_guarda_le_o_mesmo.py:147`
- **O alerta de interjornada segue pendente na obra registrada.** A porta L-132 testa 240/300 e falta/DSR. O teste de alerta está pulado e o backlog diz sem construção. A conclusão conjunta precisa da emissão do alerta por sua obra, com 240 min de repouso e déficit de 420 min. `app/ponto/tests/test_feriado_um_juiz_porta.py:1298` · `app/ponto/tests/test_feriado_um_juiz_porta.py:1318` · `app/ponto/tests/test_inventario_escala.py:349` · `app/docs/BACKLOG.md:2152`

## 11/12 19:31 · sessao d5e2fe3690da · INVENTARIO-PELA-REGRA · leitura · origem=Code

RESUMO: bloqueia 18 | proximo: cotejar os TXT de 17 casos e refazer LOTE-1-PENDENTES | onde: CLAUDE.md:220

```tsv
id	colabs_10	colabs_11	dias	dinheiro_exportado_errado	veredito(OBRA|SAIDA-SIMPLES|NAO-ACONTECE|SONDA-FALHOU|MEDIR-TXT)	saida_simples_ou_motivo	prova(arquivo:linha ou bloco)
ESMERIL-SEM-BORDA	26	30	1112	nao-medido	MEDIR-TXT	União dos três leitores, 42 distintos. O painel já usa sobreposição. Os dois leitores de batida ainda divergem no limite do dia e o alcance isolado deles está [nao verificado]. Medir esses leitores na origem.	x_sondas_m1.md, bloco ESMERIL-SEM-BORDA; app/ponto/views.py:2289; app/ponto/services/dia_do_colab.py:58; app/ponto/services/abriu_nao_bateu.py:174
ESMERIL-SEM-DIAS-PREVISTOS	180	174	2932 atribuídos	nao-medido	OBRA	283 distintos. O fechamento ainda conta trabalho e ausência. Corrigir o contador existente pela célula com trabalha=True, conforme o corte já registrado. Os 2932 dias são os atribuíveis pela reprodução do contador gravado.	x_sondas_m1.md, bloco ESMERIL-SEM-DIAS-PREVISTOS; app/ponto/services/fechamento.py:1291; app/docs/BACKLOG.md:2270
FIO-E0-V4-E3-LEITORES	1	3	4	nao-medido	SAIDA-SIMPLES	Quatro distintos na divergência lista × contador. Silêncio vencido é subconjunto e tarefa × contador zerou. A obra foi absorvida por 90f3fa66b. Listar o resíduo no fluxo existente.	x_sondas_m1.md, bloco FIO-E0-V4-E3-LEITORES; app/docs/BACKLOG.md:2542
INTERMITENTE-K-FORA-DO-DNA	9	8	464 de sensibilidade	nao-medido	MEDIR-TXT	Nove distintos. O leitor usa o template vivo. Recuperar o número histórico de pausas antes de atribuir diferença ao TXT. O cenário de editar uma pausa mede sensibilidade.	x_sondas_m1.md, bloco INTERMITENTE-K-FORA-DO-DNA; app/escala/utils.py:1483; app/docs/BACKLOG.md:1712
INTERVALO-DECLARADO	70	82	340 com saída ausente e retorno batido	nao-medido	SAIDA-SIMPLES	A ata já emite a pergunta e o catálogo já pede o horário. Encaminhar os casos pela validação existente. Efeito depois de validar com retorno já batido [nao verificado].	x_sondas_m1.md, bloco INTERVALO-DECLARADO; app/ponto/services/cartorio.py:1171; app/chamados/services/fabrica_da_celula.py:217; app/chamados/catalogo/perguntas.py:124
JANELA-DO-NOTURNO-CRAVADA	[nao verificado]	[nao verificado]	[nao verificado]	nao-medido	MEDIR-TXT	JANELAS vazio força zero no delta. O laudo não transcreve a classe sem faixa. O motor tem faixa fixa. Medir a rubrica noturna com as cláusulas comprovadas, observando o aval exigido para a origem.	x_sondas_m1.md, bloco JANELA-DO-NOTURNO-CRAVADA; app/ponto/motor_calculo_v2.py:44; app/folha/export.py:461; app/docs/BACKLOG.md:1832
JUIZ-DE-DONO-DO-DIA	1	1	5	nao-medido	MEDIR-TXT	Um distinto. A lista existente deixou cinco dias sem dono classificável. Conferir os cinco pelo fluxo existente e cotejar o TXT. O corte registrado exige aval próprio para construir.	x_sondas_m1.md, bloco JUIZ-DE-DONO-DO-DIA; app/escala/services/cadastro_realidade.py:1245; app/docs/CORTES.md:275
JV1-MERGE-FILA	0 no F2	0 no F2	0 no F2	nao-medido	MEDIR-TXT	Plugar as células das pontas nos cortes 2 e 28 zerou o delta no teste F2. O fechamento já carrega feriados, mas as células das pontas ficam fora do lote. F1, F3, F4 e cobertura mensal [nao verificado].	x_sondas_m1.md, bloco JV1-MERGE-FILA; app/ponto/services/fechamento.py:804; app/ponto/services/fechamento.py:814; app/docs/BACKLOG.md:2774
O10	16	18	36	nao-medido	SAIDA-SIMPLES	33 distintos em pedido sem par, com 17 e 19 dias. A troca ao par já tem porta. Encaminhar SOLO à lista do admin. Os 16 e 18 estavam sem TXT comparável na sonda.	x_sondas_m1.md, bloco O10; app/ponto/portas/celula.py:819; app/docs/BACKLOG.md:2798
O277	0 no alvo identificado	0 no alvo identificado	0 no alvo identificado	nao-medido	MEDIR-TXT	Intermitente e SDF identificado zeraram. Os 125 distintos e 281 dias semanais sem flag são candidatos. Identificar SDF pelo cadastro da O275 com o DP e cotejar HE de feriado.	x_sondas_m1.md, bloco O277; app/docs/BACKLOG.md:1747; app/folha/export.py:457
O54	4	0	5	nao-medido	MEDIR-TXT	Triagem E3 aponta quatro candidatos. Os quatro estavam sem TXT vigente comparável. Identidade causal com O54 e histórico de entrega [nao verificado]. A lista dos cinco dias já serve à triagem.	x_sondas_m1.md, bloco O54; app/folha/porta_export.py:113; app/folha/export.py:669
O58	100	31	3961 cobertos pelos PDFs	nao	SAIDA-SIMPLES	O PDF livre já é registrado com arquivo e metadados. A emissão é documental. Os 131 distintos são exposição à falta de hash, cujo parecer segue pendente.	x_sondas_m1.md, bloco O58; app/relatorios/services.py:101; app/relatorios/services.py:112; app/docs/BACKLOG.md:1512
TOLERANCIA-SEM-LEITOR	216	218	1306 no cenário	nao-medido	OBRA	293 distintos. Atraso e HE ainda leem limiares fixos. Ligar os campos cadastrados aos leitores existentes conforme o aval já registrado. O cenário mede troca de limiar. Efeito da regra B/C inteira [nao verificado].	x_sondas_m1.md, bloco TOLERANCIA-SEM-LEITOR; app/core/regua_cct.py:74; app/ponto/motor_calculo_v2.py:2259; app/ponto/motor_calculo_v2.py:3436; app/docs/BACKLOG.md:1834
APLICACAO-ATIVA-EM-EMPRESA-SEM-CCT	0	0	0	nao-medido	NAO-ACONTECE	Zero aplicações ativas fora de CCT na consulta. A régua já exclui esse regime da leitura de aplicações. Se reaparecer no cadastro, cabe aviso ali. Histórico [nao verificado].	x_sondas_s3.md, bloco APLICACAO-ATIVA-EM-EMPRESA-SEM-CCT; app/core/regua_cct.py:354; app/core/regua_cct.py:363
AUDITORIA-0911	[nao verificado]	[nao verificado]	[nao verificado]	nao-medido	MEDIR-TXT	O script conta distintos e pares por classe e dono. O laudo não transcreve os valores. Publicar as uniões por item. A auditoria já usa o juiz de pergunta viva. Cotejar TXT nos resíduos pertinentes e encaminhar cadastro ou batida ao DP.	x_sondas_s3.md, bloco AUDITORIA-0911; app/chamados/juizes.py:971; app/docs/BACKLOG.md:2733
BUG-APP-SESSAO-401	121 sem batida	126 sem batida	892 sem batida	nao-medido	SAIDA-SIMPLES	O admin já tem lista de plantões furados. Cabe aviso de sessão na origem. Colabs e dias atribuíveis ao 401, e funcionamento do aviso nas duas cascas [nao verificado].	x_sondas_s3.md, bloco BUG-APP-SESSAO-401; app/ponto/services/deslogados.py:73; app/ponto/services/deslogados.py:125; app/docs/BACKLOG.md:1299
CARIMBO-QUE-A-CELULA-DESMENTE	15–18	50–61	121 somados por grupo	nao-medido	MEDIR-TXT	A correção do carimbo já existe para disputa aberta. Deduplicar os pares, separar disputa aberta de fechada e ordenar julgamento e carimbo antes de atribuir resíduo ou efeito financeiro.	x_sondas_s3.md, bloco CARIMBO-QUE-A-CELULA-DESMENTE; app/chamados/services/fabrica_da_celula.py:191; app/chamados/services/fabrica_da_celula.py:209; app/docs/BACKLOG.md:1802
CENSO-PRATICA-DECLARADA-X-LEI-E-CCT	5	5	126	nao-medido	MEDIR-TXT	União de 5–10. A régua CLT já aplica a prorrogação fora do 12x36. Cotejar a 0025 do JSP por matrícula para o DP. Bombeiros e RS dependem das respectivas cláusulas.	x_sondas_s3.md, bloco CENSO-PRATICA-DECLARADA-X-LEI-E-CCT; app/core/regua_cct.py:182; app/core/regua_cct.py:212; app/docs/BACKLOG.md:1843
CHAMADO-NASCE-EM-EXPORTADA	0	0	0	nao-medido	NAO-ACONTECE	Zero no recorte da competência derivada e entrega vigente no nascimento. O limbo exportado já segue ao DP. O caso registrado de setembro e outros fatos históricos ficam fora desse zero.	x_sondas_s3.md, bloco CHAMADO-NASCE-EM-EXPORTADA; app/chamados/juizes.py:2671; app/chamados/services/fabrica_da_celula.py:210; app/docs/BACKLOG.md:1288
COL30-FORA-DOS-TRES-CONJUNTOS-DA-FOLHA	1	0	30 registros DiaPago	nao-medido	MEDIR-TXT	A prévia reproduz a ausência em outubro e inclui a matrícula em novembro. Fora e retidos derivam do mesmo status. Conferir se havia obrigação de incluir e quais rubricas eram devidas.	x_sondas_s3.md, bloco COL30-FORA-DOS-TRES-CONJUNTOS-DA-FOLHA; app/folha/management/commands/simular_folha.py:74; app/folha/export.py:831; app/folha/export.py:890
COL369-TRES-RESTANTES	1	1	7–8	nao-medido	MEDIR-TXT	Um único colab fixado pelo script. O juiz já usa o papel do marco e o cadastro já barra vigência invertida. Cotejar 0243 e demais eventos nos dias encontrados. Vínculo antigo segue o corte de cadastro.	x_sondas_s3.md, bloco COL369-TRES-RESTANTES; app/ponto/juiz_batida.py:217; app/escala/models.py:1052; app/docs/BACKLOG.md:1307
ESPURIA-E-O-QUE-E	≥47	≥40	986	nao-medido	OBRA	O motor detecta órfã e mantém a geometria naquele ramo. O grupo de trabalho com dono ESTRUTURA já passa o corte. Restringir a investigação e eventual cura à origem da ata nesse grupo. Cadastro e batida ficam com o DP.	x_sondas_s3.md, bloco ESPURIA-E-O-QUE-E; app/ponto/motor_calculo_v2.py:717; app/ponto/motor_calculo_v2.py:722; app/docs/BACKLOG.md:2097
GATE-EXPORT-10	77	8	261	nao-medido	SAIDA-SIMPLES	A porta já mede a HE pendente e aplica a trava quando habilitada. Entregar ao DP os pares para decisão. Os seis recortes estavam sem vigente. Histórico de versões [nao verificado].	x_sondas_s3.md, bloco GATE-EXPORT-10; app/folha/porta_export.py:775; app/folha/porta_export.py:894; app/folha/export.py:669
GRADE-09-PAUTA	[nao verificado]	[nao verificado]	[nao verificado]	nao-medido	MEDIR-TXT	Zero rubricas com delta mensal gravado × devido em 10/11, com cobertura [nao verificado]. A obra trata da 09 e já prevê pauta com os dois números. A sonda análoga precisa ler o conteúdo entregue.	x_sondas_s3.md, bloco GRADE-09-PAUTA; app/docs/BACKLOG.md:1089; app/ponto/services/fechamento.py:647
LOTE-1-PENDENTES	[nao verificado]	[nao verificado]	[nao verificado]	nao-medido	SONDA-FALHOU	rc=4 do envelope, sem saída bruta. Corrigir o import para dias_da_ausencia. A causa exata daquela execução está [nao verificado].	x_sondas_s3.md, bloco LOTE-1-PENDENTES; bin/codex_pergunta.sh:878; app/ponto/turnos.py:2931
LOTE-VAZA-ENTRE-COLABS	0	0	0	nao-medido	NAO-ACONTECE	Zero diferença de minutos trabalhados em lote × solo nos retornados. Cobertura dos pares, diferenças em outras rubricas e TXT entregue [nao verificado].	x_sondas_s3.md, bloco LOTE-VAZA-ENTRE-COLABS; app/ponto/services/fechamento.py:965; app/docs/BACKLOG.md:1895
O147	3 comparados	3 comparados	10 com 8069	nao-medido	MEDIR-TXT	Três IDs fixos e 2+8 dias com 8069. A porta já soma atraso e saída antecipada. Soma assinada zero pode esconder diferenças por pessoa. Cotejar por matrícula. O caso original é da 09.	x_sondas_s3.md, bloco O147; app/folha/export.py:400; app/folha/export.py:416; app/docs/BACKLOG.md:1585
O179	5 candidatos	6 candidatos	53 candidatos, 22 com horas pareadas	nao-medido	MEDIR-TXT	Classes exclusivas pelo fechamento único. União de 6–11 candidatos. Colabs com horas efetivamente pareadas [nao verificado]. Conferir essa classe pelo pareador existente e separar BATIDA de ESTRUTURA.	x_sondas_s3.md, bloco O179; app/ponto/models.py:488; app/ponto/turnos.py:1864; app/docs/BACKLOG.md:1618
O180	48–73	87	3281	nao-medido	SAIDA-SIMPLES	Alteração de vigência já aciona regeneração. O dono é CADASTRO. Entregar a lista por vínculo ao DP, pela porta e guardas existentes. Holerite publicado indica publicação.	x_sondas_s3.md, bloco O180; app/docs/BACKLOG.md:1619; app/escala/signals.py:73; app/folha/export.py:727
O216	61	36	214 no pareamento divergente	nao-medido	SAIDA-SIMPLES	137 e 77 dias. As classes de zero com e sem turno são controles. O pareador já existe e o pedido é republicar a medição pela porta atual. Composição original [nao verificado].	x_sondas_s3.md, bloco O216; app/ponto/turnos.py:1864; app/docs/BACKLOG.md:1652
O294	[nao verificado]	[nao verificado]	[nao verificado]	nao-medido	MEDIR-TXT	Os dois meses saíram antes da contagem por falta de TXT comparável. A cópia já tem diff por rubrica. Cotejar 0270 e 0243 da emp4 contra o devido. Autoria e histórico da 09 [nao verificado].	x_sondas_s3.md, bloco O294; app/folha/services/vigia_txt.py:120; app/docs/BACKLOG.md:1765
O314	46	48	260 na classe previsto reduzido	nao-medido	OBRA	O mesmo dia aparece com falta e redução do previsto. A origem é a grade e o seu leitor atual. Provar a dupla cobrança sobre os mesmos dias, incluindo as datas da 8792, antes de corrigir.	x_sondas_s3.md, bloco O314; app/ponto/services/fechamento.py:1293; app/folha/export.py:844; app/docs/BACKLOG.md:1785
RETIFICACAO-DA-10-8069-PRIMEIRO	[nao verificado]	[nao verificado]	[nao verificado]	nao-medido	MEDIR-TXT	Seis recortes sem TXT comparável. A 8069 já soma as duas pontas. Cotejar primeiro com o devido validado pela regra, por colab e dia. A 0243 segue o corte registrado.	x_sondas_s3.md, bloco RETIFICACAO-DA-10-8069-PRIMEIRO; app/folha/export.py:400; app/docs/BACKLOG.md:1852
```

O total de 18 soma as 17 linhas `MEDIR-TXT` e a linha `SONDA-FALHOU`. Os blocos abaixo são trechos para a sessão de leitura, com as variáveis dos scripts anexos. Execução em prod [nao verificado]. A cópia permite montar o devido em memória e cotejar cada versão arquivada. Diferenças de matrícula exigem conferência da obrigação de inclusão. Em 8792, conferir também as datas, mesmo com totais iguais. [app/ponto/services/fechamento.py:627] [app/folha/export.py:795] [app/folha/models.py:86] [app/folha/services/vigia_txt.py:136] [app/folha/services/vigia_txt.py:144]

```python
# Leitura comum aos blocos seguintes.
# app/folha/models.py:75,86,96
# app/folha/export.py:266,795,1100
# app/folha/services/vigia_txt.py:149,163,178
from collections import Counter
from colaboradores.models import Colaborador, Empresa
from folha.export import (
    _rubricas_map,
    hash_do_txt,
    montar_linhas_export,
    validar_layout_dominio,
)
from folha.models import ExportacaoDominio
from folha.services.vigia_txt import diff_de_linhas
from ponto.services.fechamento import recalcular_fechamento_mes


def conferir_txt(mes, ids=None, *, empresas=None, eventos=(), rubricas=(),
                  linhas_devidas=None):
    escopo = Empresa.objects.all()
    if empresas is not None:
        escopo = escopo.filter(pk__in=empresas)
    if ids is not None:
        ids = set(ids)
        escopo = escopo.filter(pk__in=Colaborador.objects.filter(
            pk__in=ids
        ).values("empresa_id"))
        if not ids:
            print(mes, "sem_alvos_no_recorte")
            return

    for emp in escopo:
        mats = None
        if ids is not None:
            cols = Colaborador.objects.filter(empresa=emp, pk__in=ids)
            cods = [str(c or "").strip()
                    for c in cols.values_list("codigo_dominio", flat=True)]
            mats = {c.zfill(10) for c in cods if c.isascii() and c.isdecimal()}
            if len(mats) < len(cods):
                print(mes, emp.pk, "matriculas_sem_chave_univoca",
                      len(cods) - len(mats), "[nao verificado]")
            if not mats:
                continue

        registros = list(ExportacaoDominio.objects.filter(
            empresa=emp, ano=2026, mes=mes
        ).order_by("gerado_em", "pk"))
        if not registros:
            print(mes, emp.pk, "sem_registro_de_entrega", "[nao verificado]")
            continue

        mapa = _rubricas_map(emp)
        codigos = set(rubricas)
        codigos.update(mapa[e].codigo_fopag.zfill(4) for e in eventos if e in mapa)
        if (eventos or rubricas) and not codigos:
            print(mes, emp.pk, "sem_rubrica_mapeada", "[nao verificado]")
            continue

        if linhas_devidas is None:
            devido = recalcular_fechamento_mes(
                mes, 2026, empresa_id=emp.pk, somente_leitura=True,
                calcular_devido=True, retornar_objeto=True, propagar_falha=True,
            )
            if not devido:
                print(mes, emp.pk, "sem_fechamentos_devidos", "[nao verificado]")
                continue
            linhas, _ = montar_linhas_export(
                emp, mes, 2026, fechamentos=list(devido.values()),
            )
        else:
            linhas = linhas_devidas(emp, mes)
            if linhas is None:
                print(mes, emp.pk, "sem_devido_validado", "[nao verificado]")
                continue
            linhas = list(linhas)
        if validar_layout_dominio(linhas):
            print(mes, emp.pk, "devido_com_layout_invalido", "[nao verificado]")
            continue

        def no_alvo(linha):
            return mats is None or linha["matricula"] in mats

        def na_rubrica(linha):
            return no_alvo(linha) and (not codigos or linha["rubrica"] in codigos)

        for txt in registros:
            if (not txt.conteudo
                    and (txt.total_linhas or txt.hash_sha256 != hash_do_txt(""))):
                print(mes, emp.pk, txt.pk, "sem_copia_fiel", "[nao verificado]")
                continue
            entregues = txt.conteudo.splitlines()
            if validar_layout_dominio(entregues):
                print(mes, emp.pk, txt.pk, "layout_invalido", "[nao verificado]")
                continue
            dif = diff_de_linhas("\r\n".join(entregues), linhas)
            valores = [v for v in dif["valor_moveu"] if na_rubrica(v)]
            datas = [d for d in dif["datas_por_chave"] if na_rubrica(d)]
            portas = [p for p in dif["porta_moveu"] if no_alvo(p)
                      and (not codigos or codigos.intersection(p["rubricas"]))]
            deltas = Counter()
            for v in valores:
                delta = v["valor_hoje"] - v["valor_vigente"]
                deltas[v["rubrica"], "+" if delta > 0 else "-"] += delta
            print(mes, emp.pk, txt.pk, "invalidado", int(txt.invalidada_em is not None),
                  "matriculas_com_delta",
                  len({v["matricula"] for v in valores + datas}),
                  "datas_a_menos_mais",
                  sum(len(d["so_no_vigente"]) for d in datas),
                  sum(len(d["so_em_hoje"]) for d in datas),
                  "matriculas_so_de_um_lado", len(portas), "delta_por_rubrica",
                  dict(deltas))


# Para regra que o motor atual ainda não representa, fornecer função por obra.
# A função recebe (empresa, mes) e retorna as linhas completas do devido
# validado para o escopo, ou None quando faltam os insumos daquele mês.
devido_validado = {}


def conferir_pela_regra(obra, mes, ids=None, **escopo):
    montar = devido_validado.get(obra)
    if montar is None:
        print(obra, mes, "sem_devido_validado", "[nao verificado]")
        return
    conferir_txt(mes, ids, linhas_devidas=montar, **escopo)
```

```python
# ESMERIL-SEM-BORDA — dentro do laço mensal, após formar perda e virada.
# app/ponto/services/dia_do_colab.py:58; app/ponto/services/abriu_nao_bateu.py:174
pares = perda | virada
ids = {c for c, _ in pares}
print(mes, "leitores_com_borda", len(ids), len(pares))
conferir_txt(mes, ids)
```

```python
# ESMERIL-SEM-DIAS-PREVISTOS — no fim do laço mensal.
# app/ponto/services/fechamento.py:1291; app/folha/export.py:419
conferir_txt(mes, colabs)
```

```python
# FIO-E0-V4-E3-LEITORES — após formar grupos.
# Bloco FIO-E0-V4-E3-LEITORES; app/docs/BACKLOG.md:2542
for mes in (10, 11):
    pares = grupos[mes, "divergencia_lista_contador"]
    conferir_txt(mes, {c for c, _ in pares})
```

```python
# INTERMITENTE-K-FORA-DO-DNA — no fim do laço mensal.
# Usar o devido com número histórico de pausas confirmado no recorte.
# app/escala/utils.py:1483; app/docs/BACKLOG.md:1712
conferir_pela_regra("INTERMITENTE-K-FORA-DO-DNA", mes, {c for c, _ in pares})
```

```python
# INTERVALO-DECLARADO — no fim do laço mensal, para as saídas já validadas.
# Bloco INTERVALO-DECLARADO; app/folha/export.py:462
print(mes, "validadas", len({c for c, _ in validadas}), len(validadas))
conferir_txt(mes, {c for c, _ in validadas}, eventos=("intrajornada_diurna",))
```

```python
# JANELA-DO-NOTURNO-CRAVADA — no fim do laço mensal.
# Preencher JANELAS com as faixas comprovadas e usar a mesma fonte no devido.
# Bloco JANELA-DO-NOTURNO-CRAVADA; app/folha/export.py:461
print(mes, "sem_faixa", len({c for c, _ in sem_faixa}), len(sem_faixa))
if JANELAS:
    conferir_pela_regra("JANELA-DO-NOTURNO-CRAVADA", mes,
                        {c for c, _ in mudaram}, eventos=("adicional_noturno",))
else:
    print(mes, "delta_por_faixa", "[nao ve

[truncado em 20000 de 26536 caracteres]

## 11/12 19:28 · sessao 99ac15c5e45f · - · - · origem=Ronald (tmux)

| Sonda | Medida 10 / 11 / dias | Corte proposto e origem |
|---|---|---|
| APLICACAO-ATIVA-EM-EMPRESA-SEM-CCT | 0 / 0 / 0 | **SAIDA-SIMPLES.** A régua só lê a aplicação quando a empresa está em CCT. Cabe aviso na porta do cadastro. Efeito histórico [nao verificado]. Bloco `APLICACAO-ATIVA-EM-EMPRESA-SEM-CCT`; `app/core/regua_cct.py:354`, `app/core/regua_cct.py:363`, `app/core/services/aplicacao_convencao.py:101`. |
| AUDITORIA-0911 | [nao verificado] | **MEDIR-TXT.** O script conta colaboradores e pares por classe e dono. O laudo não transcreve os valores. Deduplicar por classe e comparar TXT com a apuração dos resíduos pertinentes. A auditoria já usa os juízes em código. Bloco `AUDITORIA-0911`; `app/docs/BACKLOG.md:2733`, `app/chamados/juizes.py:971`, `app/chamados/services/materializacao.py:547`. |
| BUG-APP-SESSAO-401 | 121 / 126 / 892 como proxy | **SAIDA-SIMPLES.** A lista administrativa já lê as sequências de plantões furados e as cascas já tratam erro de envio. Cabe aviso de sessão na origem. Atribuição dos plantões ao 401 e efeito no TXT [nao verificado]. Bloco `BUG-APP-SESSAO-401`; `app/ponto/services/deslogados.py:73`, `app/ponto/services/deslogados.py:125`, `app/templates/ponto/bater_ponto.html:538`, `app/templates/ponto/bater_ponto_v2.html:367`. |
| CARIMBO-QUE-A-CELULA-DESMENTE | 15–18 / 50–61 / 121 somados por grupo, união [nao verificado] | **SAIDA-SIMPLES** pela porta existente. O juízo já desfaz carimbo sem lastro em disputa aberta. Triar o resíduo por disputa e cronologia `veredito_em` × `materializada_em`. Causa estrutural e efeito financeiro [nao verificado]. Bloco `CARIMBO-QUE-A-CELULA-DESMENTE`; `app/chamados/services/fabrica_da_celula.py:209`, `app/chamados/services/relavra_via.py:242`, `app/docs/BACKLOG.md:1802`. |
| CENSO-PRATICA-DECLARADA-X-LEI-E-CCT | 5 / 5 / 126; união 5–10 | **MEDIR-TXT.** A régua CLT já aplica prorrogação fora de 12x36. Comparar 0025 do JSP por matrícula com o devido e entregar ao DP. Cobertura de bombeiros/RS e erro no TXT [nao verificado]. Bloco `CENSO-PRATICA-DECLARADA-X-LEI-E-CCT`; `app/core/regua_cct.py:182`, `app/core/regua_cct.py:212`, `app/docs/BACKLOG.md:1843`. |
| CHAMADO-NASCE-EM-EXPORTADA | 0 / 0 / 0 | **NAO-ACONTECE** no recorte do script, que usa o fato atual mais recente e vigência na hora do nascimento. A cópia mantém o renascimento em exportada e encaminha o limbo exportado ao DP. Efeito histórico [nao verificado]. Bloco `CHAMADO-NASCE-EM-EXPORTADA`; `app/chamados/juizes.py:2671`, `app/chamados/models.py:1061`, `app/chamados/services/fabrica_da_celula.py:210`. |
| COL30-FORA-DOS-TRES-CONJUNTOS-DA-FOLHA | 1 / 0 / 30 registros `DiaPago` | **MEDIR-TXT.** A prévia deriva `fora` e `retidos` do mesmo status. A tríplice ausência também pode ocorrer com classificação `entra` sem eventos. Conferir obrigação de inclusão, integração e rubricas devidas em 10. Bloco `COL30-FORA-DOS-TRES-CONJUNTOS-DA-FOLHA`; `app/folha/management/commands/simular_folha.py:74`, `app/folha/export.py:819`, `app/folha/export.py:890`. |
| COL369-TRES-RESTANTES | 1 / 1 / 7–8; união 1 | **MEDIR-TXT.** O papel da lâmpada já prevalece sobre o tipo nominal e o cadastro já rejeita vigência invertida. Comparar 0243 e eventos dos demais dias com TXT. Vínculo só com o `!` registrado. Bloco `COL369-TRES-RESTANTES`; `app/ponto/juiz_batida.py:121`, `app/escala/models.py:1052`, `app/docs/BACKLOG.md:1307`. |
| ESPURIA-E-O-QUE-E | ≥47 / ≥40 / 986 pares | **OBRA** restrita à origem estrutural, sujeita à confirmação do erro no evento. O motor detecta a órfã e mantém a geometria. A medida já classifica. Cadastro e batida vão pela porta existente. Exportado [nao verificado]. Bloco `ESPURIA-E-O-QUE-E`; `app/ponto/motor_calculo_v2.py:717`, `app/ponto/motor_calculo_v2.py:722`, `app/docs/BACKLOG.md:2097`. |
| GATE-EXPORT-10 | 77 / 8 / 261 | **SAIDA-SIMPLES.** A porta já mede o par sem decisão e recusa com trava habilitada. Cabe lista ao DP para decidir HE. Seis TXT vigentes ausentes, versões revogadas [nao verificado]. Bloco `GATE-EXPORT-10`; `app/folha/porta_export.py:231`, `app/folha/porta_export.py:775`, `app/folha/porta_export.py:894`, `app/folha/export.py:669`. |

No `LOTE-1-PENDENTES`, a mensagem de rc 4 vem de `bin/codex_pergunta.sh:878`. A causa original está [nao verificado]. Há um import incompatível demonstrável na cópia, corrigido com `from ponto.turnos import batidas_apuraveis, dias_da_ausencia as datas_da_ausencia` (`app/ponto/turnos.py:2931`).

## 11/12 19:27 · sessao 90f186f33840 · - · - · origem=Ronald (tmux)

- **GRADE-09-PAUTA → MEDIR-TXT.** A sonda registrou zero rubricas divergentes entre gravado e devido nos pares disponíveis em 10/11. O número de pares cobertos e o resultado da competência 09 estão [nao verificado]. A saída prevista é a pauta com os dois valores, usando cálculo em memória. Prova `x_sondas_s3.md`, bloco GRADE-09-PAUTA, `app/docs/BACKLOG.md:1089`, `app/ponto/services/fechamento.py:647`.
- **LOTE-1-PENDENTES → SONDA-FALHOU.** O envelope devolveu `rc=4` e suprimiu o erro bruto. A cópia expõe `dias_da_ausencia` com a assinatura que o script já usa. A causa efetiva em prod está [nao verificado]. Prova `x_sondas_s3.md`, bloco LOTE-1-PENDENTES, `bin/codex_pergunta.sh:878`, `app/ponto/turnos.py:2931`.

```python
# LOTE-1-PENDENTES — substitui o import original, com as chamadas preservadas.
from ponto.turnos import batidas_apuraveis, dias_da_ausencia as datas_da_ausencia
```

- **LOTE-VAZA-ENTRE-COLABS → NAO-ACONTECE no recorte medido.** `0/0/0` em minutos trabalhados no lote versus solo. Outras rubricas, cobertura de comparações e TXT entregue [nao verificado]. Prova `x_sondas_s3.md`, bloco LOTE-VAZA-ENTRE-COLABS, `app/ponto/services/fechamento.py:965`, `app/docs/BACKLOG.md:1895`.
- **O147 → MEDIR-TXT.** `3/3/10`, três colaboradores fixos, com dois dias com 8069 em outubro e oito em novembro. O delta é soma assinada e pode cancelar. A função já soma atraso e saída antecipada. A obra original é da competência 09. Prova `x_sondas_s3.md`, bloco O147, `app/folha/export.py:400`, `app/docs/BACKLOG.md:1585`.
- **O179 → MEDIR-TXT.** `5/6/53` candidatos, dos quais 22 dias na classe com horas pareadas. As classes são exclusivas pela chave mensal. A união é de 6–11 colaboradores e a quantidade de colaboradores com horas pareadas está [nao verificado]. Cabe decidir entre BATIDA e ESTRUTURA já pelo juiz e encaminhar BATIDA ao DP. Prova `x_sondas_s3.md`, bloco O179, `app/ponto/models.py:488`, `app/ponto/turnos.py:1864`, `app/docs/BACKLOG.md:1618`.
- **O180 → SAIDA-SIMPLES.** `48–73/87/3281`. O evento de alteração de vigência já chama a regeneração com as guardas existentes. A saída é a lista ao DP por vínculo para os casos antigos. Prova `x_sondas_s3.md`, bloco O180, `app/escala/signals.py:73`, `app/folha/export.py:702`, `app/docs/BACKLOG.md:1619`.
- **O216 → SAIDA-SIMPLES.** `61/36/214` no pareamento divergente, com dias `137+77`. As outras linhas são controles de zero com ou sem turno. A entrega é republicar a medição pelo pareador existente. A composição histórica está [nao verificado]. Prova `x_sondas_s3.md`, bloco O216, `app/ponto/turnos.py:1864`, `app/docs/BACKLOG.md:1652`.
- **O294 → MEDIR-TXT.** Ambos os meses têm `TXT_comparavel 0` antes da etapa de contar colaboradores. Comparar 0270 e 0243 da emp4 por matrícula, incluindo códigos presentes em um lado só, com a montagem do devido. A investigação de autoria da competência 09 está [nao verificado]. Prova `x_sondas_s3.md`, bloco O294, `app/folha/services/vigia_txt.py:163`, `app/docs/BACKLOG.md:1765`.
- **O314 → OBRA.** `46/48/260` na classe em que o mesmo dia tem falta e redução de previsto. A origem a inspecionar é o previsto da grade. O fechamento soma falta e previsto separadamente e a exportação 8792 inclui as datas. O valor efetivamente entregue está [nao verificado]. Prova `x_sondas_s3.md`, bloco O314, `app/ponto/services/fechamento.py:1137`, `app/ponto/services/fechamento.py:1293`, `app/folha/export.py:844`, `app/docs/BACKLOG.md:1785`.
- **RETIFICACAO-DA-10-8069-PRIMEIRO → MEDIR-TXT.** As seis combinações empresa–competência têm `TXT_comparavel 0`. Contagens e divergência efetiva estão [nao verificado]. Confrontar a 8069 entregue com o devido validado pela regra por colaborador e dia. A 0243 espera o corte já registrado. Prova `x_sondas_s3.md`, bloco RETIFICACAO-DA-10-8069-PRIMEIRO, `app/folha/export.py:400`, `app/docs/BACKLOG.md:1852`.

Para a comparação financeira, `ExportacaoDominio.conteudo` é a cópia entregue, com histórico mantido. Comparar por matrícula e rubrica, incluindo os registros 11 no caso da 8792, e registrar cobertura ausente separadamente. Prova `app/folha/models.py:75`, `app/folha/models.py:86`, `app/folha/models.py:96`, `app/folha/services/vigia_txt.py:144`, `app/folha/services/vigia_txt.py:163`.

## 11/12 19:27 · sessao b5e63aa07d69 · - · - · origem=Ronald (tmux)

Conferi as 13 sondas m1 e encaminhei os vereditos e as referências ao consolidante. Os principais ajustes são O58 já registrar o PDF, INTERVALO-DECLARADO já emitir a pergunta pela ata e os zeros de JANELA e O277 não encerrarem suas medições. [app/relatorios/services.py:101] [app/ponto/services/cartorio.py:1171] [x_sondas_m1.md, blocos JANELA e O277]

Em LOTE-1-PENDENTES, a correção comprovada na cópia é substituir `datas_da_ausencia` por `dias_da_ausencia` na importação e na chamada. A causa efetiva do rc 4 permanece [nao verificado]. [app/ponto/turnos.py:2931] [bin/codex_pergunta.sh:878]

## 11/12 19:24 · sessao 5ba65ef32ea7 · INTERVALO-ABAIXO-DO-MINIMO-1112-0912 · verificador · origem=Code

RESUMO: vermelho | proximo: alinhar o RELATO e corrigir o brief v2, depois reconferir antes de reabrir c16 | onde: app/docs/RELATO.md:2213

A decisão do B1 cabe no aval. O vermelho vem dos registros que ainda mandam ler `intervalo_cadastrado`, das referências trocadas no brief e da seleção dos turnos cíclicos que o B3 deixa ambígua. `x_brief_c16.md:5–8`, `app/docs/RELATO.md:68` e `:2213` (anexo), `app/escala/models.py:287`, `:332` e `:819–832`.

## 1. Referências e registros

- aval nao confere: o B1 inverte os endereços. `TipoEscala.pausas_do_dia` está em `app/escala/models.py:287` e `TipoEscala.marcos_do_dia` em `:332`. `:304` documenta a precedência do override, `:310–314` mostra a limitação do segundo par e `:243` define o modo efetivo. No B3, `:816` pertence a `valor_efetivo`. `eh_dia_trabalho` começa em `:819`, a fase dos ciclos está explicada em `:827–832` e o ramo da personalizada começa em `:864`. `x_brief_c16.md:6–8`.
- Conferem `minutos_dos_marcos_previstos`, `intervalo_cadastrado` e o filtro da lista. `_validar_intervalo_piso_legal` existe em `:623`. A chamada de `clean()` passa por `_validar_horarios_por_dia`, que chama a guarda em `:710`. Os leitores `:1111` e `:1179` pertencem a `EscalaColaborador`. O censo deve identificar esses métodos separadamente dos leitores de `TipoEscala`. `app/escala/utils.py:2391`, `app/ponto/juiz_batida.py:136–162`, `app/relatorios/pendencias.py:149–156`, `app/escala/models.py:353–358`, `:623–635`, `:689–710`, `:1111` e `:1179`.
- Os cinco labels existem. O teste a inverter está em `:116` e o do segundo par isolado em `:108`. `app/escala/tests/test_intervalo_piso_art71_cadastro.py:1`, `:108` e `:116`, `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:1`, `app/escala/tests/test_celula_segundo_intervalo.py:1`, `app/ponto/tests/test_motor_escala_marcos_do_dia.py:1`, `app/ponto/tests/test_noturno_desconta_intervalo.py:1`.
- A L-032 está em `LEIS.md:80` na cópia. Ela trata do desconto do intervalo cadastrado, com referência ao art. 74, § 2º. O corte cita o art. 71 para o piso, e o código aplica 60 min acima de 360 min e 15 min acima de 240 até 360 min. A redação oficial da CLT fica [nao verificado]. `app/docs/LEIS.md:79–82`, `app/escala/models.py:6–21`, `logs/AVAIS-1112/intervalo_abaixo_simples_1112_1615.txt:1` (anexo).
- O literal, o PROMPTS e o BACKLOG raspados concordam sobre o corte, inclusive a primeira linha da ABRANGÊNCIA. O BACKLOG só registra o andamento até c12. O PROXIMO chega à reprovação da c15 e ao primeiro despacho da c16. O despacho de reabertura pelo v2 fica [nao verificado]. Os hashes vêm dos anexos e da identificação da cópia. A identidade Git, o diff contra `7f73a7391` e a restauração exata pedida no B4 ficam [nao verificado]. `app/docs/PROMPTS.md:3757–3758`, `app/docs/BACKLOG.md:2910`, `logs/INTERVALO-ABAIXO-DO-MINIMO-1112-0912/PROXIMO.md:53` (anexos), `x_laudo_c15.md:3`, `x_brief_c16.md:1` e `:9`.
- aval nao confere: o RELATO raspado ainda manda a guarda ler `intervalo_cadastrado`, caminho abandonado pelo v2. A linha `:2213` também remete a L-032 para `LEIS.md:82`, e a linha `:72` atribui `LEIS.md:80` ao complemento da L-031. Na cópia, esses endereços são L-034 e L-032, respectivamente. `app/docs/RELATO.md:68`, `:72` e `:2213` (anexo), `app/docs/LEIS.md:79–82`, `x_brief_c16.md:5–6`.

## 2. Escopo literal

- O v2 recupera os dois pontos de escopo da v1. Restringe a trava nova e a lista ao piso de 60 min, preserva a validação preexistente de 15 min e manda registrar a regra como primeira linha da ABRANGÊNCIA. A guarda existente informa dias, jornada, pausa e mínimo antes de gravar. A lista existente reúne uma entrada por tipo de escala no universo de vínculos selecionado pelo relatório. O desenho mantém a entrega em cadastro e aviso ao DP, com pautas, fábrica, fechamento e cálculo fora da intervenção. `x_confere_v1.md:1`, `x_brief_c16.md:5–14`, `app/escala/models.py:623–635` e `:798–802`, `app/relatorios/pendencias.py:135–157`, `app/relatorios/views_pend.py:76–90`, `logs/AVAIS-1112/intervalo_abaixo_simples_1112_1615.txt:1` (anexo).
- aval nao confere: o B3 deixa sem regra explícita o retorno `None` para 12x36 e 24x48. Se “só dias de trabalho” virar `eh_dia_trabalho(...) is True`, esses turnos escapam da trava e da lista. Isso alcança até a fixture da 157, que usa o ciclo padrão 12x36. O brief precisa dizer que o turno cadastrado nesses ciclos será julgado no `TipoEscala`, com a fase a cargo do vínculo. `x_brief_c16.md:8`, `app/escala/models.py:117–121`, `:594–607`, `:819–832` e `:1284–1308`, `app/escala/tests/test_intervalo_piso_art71_cadastro.py:55–71`.
- A exceção de indenização tem campo e guarda na cópia. Para SDF, o recorte registra o encaminhamento vigente da leitura inicial, com a exceção sem ramo até pousar o cadastro com leitor. O v2 repete o literal, mas deixa esse encaminhamento implícito. Fonte canônica de SDF na cópia e eventual pouso desde aquele registro [nao verificado]. `x_brief_c16.md:6`, `app/escala/models.py:106–108` e `:583–588`, `app/docs/RELATO.md:2104` (anexo).

## 3. Decisão pela lei

- **Confere a opção (a).** Em leitura isolada das funções da cópia, 08:00–17:00 com pausa de 30 min dá 510 min líquidos e piso de 60. `intervalo_cadastrado(tipo, dia)` devolve os 60 do modelo tanto com janela escalar de 60 quanto com duração de 60, pois a coleção de uma pausa passa direto pelo teste `len > 1`. Usar esse retorno na guarda deixaria passar o caso que o corte manda recusar. `app/escala/models.py:304–314`, `app/escala/utils.py:2391–2408`, `app/ponto/juiz_batida.py:156–179`, `logs/AVAIS-1112/intervalo_abaixo_simples_1112_1615.txt:1` (anexo).
- **Cabe na lei escrita e no corte.** O cadastro é a autoridade declarada. A LEI-AKITA 2 sustenta a lista lendo o veredito da guarda, a LEI-AKITA 9 limita a intervenção ao cadastro e ao aviso, e a L-032 continua regendo o desconto no cálculo. Registrar o defeito `len > 1` em obra própria cabe nesse limite. A efetivação desse registro fica [nao verificado]. A decisão contestável do B1 também preserva o rito de liberação do merge após reprovação por DESENHO. `app/core/juizes.py:1214–1218`, `CLAUDE.md:14–16`, `:29–32` e `:185–209`, `app/docs/LEIS.md:80` e `:138`, `x_brief_c16.md:5–6`, `.claude/skills/paradas-e-avais/SKILL.md:20–38`.

## 4. MENOS-E-MAIS e ENTRADA-DE-OBRA

- **MENOS-E-MAIS confere no desenho.** O brief reaproveita a trava do cadastro e a lista de Pendências, manda retirar a montagem paralela do turno e veda juiz novo. A condição vale também para os leitores compartilhados, pois o previsto usa `marcos_do_dia` e `pausas_do_dia`. A prova de comportamento do cálculo pertence à c16. `app/docs/PROMPTS.md:3758` (anexo), `CLAUDE.md:153–161`, `x_brief_c16.md:5–6`, `:11`, `:15` e `:28`, `app/escala/utils.py:2450` e `:2469`.
- aval nao confere: a ENTRADA-DE-OBRA fica parcial. Há fonte para responder **já faz** e **cabe na origem**, e o recorte relata uma escala vigente em 15/11, código 157, PK 590, 720 min de jornada, pausa zero e dois colaboradores. Relata também que o motor já devolve 60. O literal de `x_aval_entrada.txt`, o total de dias afetados, a incidência do override unitário e eventual diferença de dinheiro gravado ou exportado ficam [nao verificado]. `x_brief_c16.md:15`, `app/docs/RELATO.md:72` e `:1863` (anexo), `app/escala/models.py:583–635`, `app/relatorios/pendencias.py:135–157`, `app/ponto/motor_calculo_v2.py:2077–2084`, `CLAUDE.md:29–30`.

O v2 encaminha B2, B4 e B5. A restauração das fixtures e do leitor semanal, o selo LEI-AKITA, o RED, os mutantes, a suíte e a prova de cálculo intacto são trabalho devido da construção e da verificação da c16. Resultados [nao verificado]. `x_brief_c16.md:7–10`, `:12–13` e `:30–33`, `CLAUDE.md:22–23` e `:58–62`, `app/docs/GLOSSARIO.md:11`.

## 11/12 19:24 · sessao 2a3f1468cc40 · INVENTARIO-PELA-REGRA · sonda · origem=Code

RESUMO: bloqueia 1 | proximo: medir colabs e dias pela regra e conferir a rubrica 8069 no TXT entregue | onde: app/folha/export.py:400
RETIFICACAO-DA-10-8069-PRIMEIRO	[nao verificado]	[nao verificado]	[nao verificado]	[nao verificado]	nao-medido	INCONCLUSIVO [nao verificado]	O dado raspado traz seis linhas `TXT_comparavel 0`. A unidade do zero, a cobertura por colab e dia e a conferência contra a regra ficam [nao verificado]. A rotina da cópia compara o TXT vigente ao gravado em app/folha/export.py:736. O corte está em x_aval.txt:2.

## 11/12 19:23 · sessao 93b7e6a67709 · INVENTARIO-PELA-REGRA · sonda · origem=Code

RESUMO: achado 1 | proximo: conferir o TXT exportado das competencias 10 e 11 | onde: app/docs/BACKLOG.md:1785
O314	46	48	48–94 (exato [nao verificado])	260	nao-medido	OBRA	saida_raspada.txt:3 e saida_raspada.txt:7 mostram 122 + 138 dias-colab em previsto_reduzido na rubrica 8792. Novembro sozinho supera o corte de x_aval.txt:2. A sobreposicao entre meses e o cabecalho e a definicao das colunas de O314.py estao [nao verificado]. O TXT efetivamente exportado esta [nao verificado] (app/folha/export.py:215 e app/folha/views.py:266).

## 11/12 19:22 · sessao 1e97387b6349 · FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO · verificador · origem=Code

RESUMO: vermelho | proximo: corrigir as referências e explicitar o censo da c67 antes de reabrir | onde: logs/FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO/construtor_c67/q.md:15

### 1. Referências e leis

- **Motor conferido.** `MotorBase.calcular_mes` resolve a folga do vínculo pelo dia da jornada em `:2732`, publica `_folga_do_par` em `:2741` e usa o resultado para separar `periodos_ft` de `periodos`. Com célula prévia, `eh_dia_trabalho` devolve `cel.trabalha`. `feriado_vira_folga` e o juiz de dobra do ciclo existem. Isso confirma o sítio e a cadeia de leitura. As horas da reprodução vêm da sonda relatada no anexo. `app/ponto/motor_calculo_v2.py:1017`, `:2518`, `:2732`, `:2741`, `:2776`, `:3646` · `app/escala/models.py:1105`, `:1384` · `app/ponto/calculador/regras.py:404`, `:425` · `app/ponto/services/fechamento.py:1196` · `app/ponto/services/dia_pago.py:261` · `logs/FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO/laco_suite_0820/r.md:9`
- **Leis conferidas.** L-001, L-007 e L-099 sustentam cura na origem, escritor único e distinção entre estrutura e dado. L-004 e LEI-AKITA 9 fixam o escopo literal. L-020, L-085, L-086 e o corte BO-B sustentam as referências à célula, ao dia da jornada e à rubrica. L-114 mantém a certificação, L-113 mantém a guarda da 09/2026 e L-117 veda lei nova por iniciativa do Code. O corte de motor anterior de `PROMPTS.md:3176` libera só `:1574–1590`. `app/docs/LEIS.md:59`, `:62`, `:65`, `:71`, `:115`, `:117`, `:118`, `:122`, `:138`, `:142`, `:145`, `:154`, `:155`, `:156` · `app/docs/PROMPTS.md:1370`, `:3176`, `:3630` · `app/ponto/services/fechamento.py:39` · `CLAUDE.md:31`, `:176`, `:180`
- **aval nao confere: endereços do contrato 1840 usados como âncoras da cópia.** `reconciliador.py:1985` é um comentário de `reatar_pergunta_orfa`. A chamada ao escritor mensal nesta cópia está em `:1650`. `celula.py:1162` descreve uma leitura em memória, e a emissão persistida está em `:1076–1123`. O callback citado como `fechamento.py:2374` está em `:2210–2218`. `celula.py:1565` está além do arquivo, e o carimbo de precedência está em `:1398`. A PARADA 3 começa em `CLAUDE.md:180`, enquanto `:174` é a PARADA 1. A correspondência dos endereços com a revisão de origem da decisão fica [nao verificado]. `logs/FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO/decisao_1840/r.md:3`, `:5`, `:15`, `:25`, `:28` · `app/chamados/reconciliador.py:1635`, `:1650`, `:1985` · `app/ponto/portas/celula.py:1076`, `:1114`, `:1162`, `:1398` · `app/ponto/services/fechamento.py:2210` · `CLAUDE.md:174`, `:180`
- **As demais rotas têm correspondência no código.** Materialização e vitalidade passam pelos juízes e pela grade. Dia e premissa passam por `dia_do_fato` e `classificar_falta`. Fábrica e descarimbo, pauta e trilha, repasse S123, push e leitura da ponta têm os sítios indicados abaixo. O push de supervisão citado em `detectar_ausencias.py:779` aparece em `:788–797` nesta cópia. `app/chamados/juizes.py:90`, `:525`, `:654`, `:793`, `:1613` · `app/chamados/services/materializacao.py:535`, `:585` · `app/escala/servico_jornada.py:354` · `app/chamados/services/disputa_emissao.py:476`, `:615`, `:1341`, `:1901` · `app/chamados/services/relavra_via.py:246` · `app/chamados/services/fecho_runtime.py:139` · `app/chamados/services/fabrica_da_celula.py:369` · `app/pautas/services.py:203`, `:209`, `:403` · `app/ponto/management/commands/detectar_ausencias.py:788`, `:801`, `:816` · `app/chamados/push_utils.py:49`, `:110` · `app/ponto/services/ponta_pequena.py:60` · `app/ponto/services/he_pendente_lavrado.py:84` · `app/ponto/services/espelho.py:608`, `:696`, `:733`, `:823`, `:884`
- **Aval e histórico.** Os dois literais concordam no corte sem `!` de motor e na exclusão de c43/c44. O registro vivo confirma a adoção da base c42 `69f2c2380`. As linhas `3735` e `3752` de `PROMPTS.md` vêm do anexo vivo. A cópia local termina antes delas, e seu `BACKLOG.md:2589` ainda traz o registro antigo. A cópia veio sem metadados Git. Objetos e ancestralidade de c42/c43/c44, `60fcf576d` e `120643cd8`, exclusão efetiva dos deltas da candidata e anexos intermediários citados no laço e na decisão ficam [nao verificado]. A diferença entre a wt e a main fica [nao verificado]. `app/docs/PROMPTS.md:3735`, `:3752` (x_aval) · `app/docs/BACKLOG.md:2589` (cópia e x_backlog) · `app/docs/RELATO.md:2164`, `:2223` (x_relato) · `logs/FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO/PROXIMO.md:265`
- **aval nao confere: o RELATO registra “LACO (c) aplicado” às 18:46, embora a colheita das 18:40 registre que o gatilho não casou.** A decisão técnica foi despachada e aplicada. O registro deve distinguir essa aplicação do disparo automático, cujo outro gatilho é a repetição dos mesmos testes na inteira em duas voltas. `app/docs/RELATO.md:2194`, `:2198` (x_relato) · `CLAUDE.md:199`, `:200`, `:201`, `:202`, `:203`

### 2. Escopo do brief c67

- **Os vetos conferem.** O brief veda motor, fechamento, calendário, guarda, K6/K9, gravado e TXT da 09/2026, migration e lei, juiz ou obra nova. Ele retoma a c66 e incorpora os dez itens da decisão 1840. No texto, c42 segue como referência do RED e a exclusão de c43/c44 segue pelo aval. O defeito de feriado com célula prévia continua fora da construção c67. O nome do dono indicado no laudo e o encaminhamento efetivo ficam [nao verificado]. `logs/FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO/construtor_c67/q.md:1`, `:2`, `:18` · `logs/FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO/decisao_1840/r.md:27`, `:32`, `:33` · `app/docs/PROMPTS.md:3735`, `:3752` (x_aval) · `app/docs/RELATO.md:3` (x_relato)
- **aval nao confere: o censo da c67 perde a delimitação por sítio e amplia a lista de prova.** A decisão 1840 fecha sete sítios de edição e limita a fronteira à entrega persistida e à entrada do escritor mensal. A c67 lista os dois arquivos inteiros e acrescenta três arquivos de prova. O brief remete à decisão, mas seu próprio censo deixa ambígua a autorização dentro dos dois arquivos. Explicitar os sítios na revisão indicada e registrar as três adições de prova. O aceite integral segue pelos itens 8 e 9 da decisão. `logs/FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO/decisao_1840/r.md:25`, `:26`, `:31`, `:32` · `logs/FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO/construtor_c67/q.md:15`, `:16`, `:17` · `CLAUDE.md:31`
- **Trabalho devido do construtor.** A cópia contém `EventosFuturosTest`, o dublê `EC` e o teste C20 citado. Na cópia, `celula.py:319` monta o DNA. A leitura de `ec._state.db` na wt, as causas dos quatro REDs, a entrada ausente da lista do recorte, o verde ORM, o consumo real e os mutantes ficam [nao verificado]. A orientação de ignorar o erro de importação vale para uma entrada inválida da lista, com a cobertura exigida preservada. `app/ponto/tests/test_cadastro_futuro_sem_banco.py:267`, `:318` · `app/chamados/tests/test_c20_juiz3_outbox.py:286` · `app/ponto/portas/celula.py:319` · `logs/FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO/construtor_c67/q.md:5`, `:6`, `:7`, `:8`, `:11`, `:12` · `CLAUDE.md:176`, `:177`, `:178`

### 3. PAREI da c45

O `C45-PAR-EM-FERIADO` aparece no topo do recorte vivo na **linha 3**, com `RESPONDIDA por FOLHA-SEM-MOTOR-1112-0830` duas vezes, às 08:31 e às 14:38. O PROXIMO e o BACKLOG vivos também registram o fechamento às 14:38. Esse registro confere com o aval. `app/docs/RELATO.md:3` (x_relato) · `logs/FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO/PROXIMO.md:251` · `app/docs/BACKLOG.md:2589` (x_backlog) · `bin/hook_stop_fila1.py:1763`

### 4. MENOS-E-MAIS e ENTRADA-DE-OBRA

**Conferem no desenho do brief.** A c67 pede cura na origem, preferência pela solução menor e reúso do `EventoCelula`, do JSON, da trava e da auditoria estrita. A entrega durável corrige uma perda estrutural na obra já registrada. A ENTRADA-DE-OBRA rege a abertura de obra nova, que o brief veda. O defeito de feriado segue pelo encaminhamento do aval, mantendo a regra de aproveitar o dono registrado quando houver. A execução dessas condições fica [nao verificado]. `CLAUDE.md:162`, `:165`, `:220`, `:225` · `app/docs/BACKLOG.md:2589` · `app/docs/CORTES.md:502` · `app/docs/GLOSSARIO.md:17` · `app/escala/models.py:1880` · `app/core/observ.py:94` · `logs/FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO/construtor_c67/q.md:18`, `:20` · `app/docs/PROMPTS.md:3735` (x_aval)

## 11/12 19:22 · sessao 2311b3bf9933 · INVENTARIO-PELA-REGRA · sonda · origem=Code

RESUMO: bloqueia 1 | proximo: conferir O294.py:1 e completar a medição de 10/11 | onde: bin/sonda_leitura.sh:221
O294	[nao verificado]	[nao verificado]	[nao verificado]	[nao verificado]	nao-medido	INCONCLUSIVO [nao verificado]	O294 consta em app/docs/BACKLOG.md:1765. O cabeçalho identifica o arquivo executado (bin/sonda_leitura.sh:221). O ID no comentário de O294.py:1 é [nao verificado]. A saída fornecida traz «10 TXT_comparavel 0» e «11 TXT_comparavel 0». O corte exige medir colaboradores distintos, dias e dinheiro errado já exportado (x_aval.txt:2).

## 11/12 19:21 · sessao 5eadee19ce5d · INVENTARIO-PELA-REGRA · sonda · origem=Code

RESUMO: achado 1 | proximo: registrar o corte da pergunta (2) para O216 | onde: app/docs/BACKLOG.md:1652
O216	348–574	378–597	378–1171	10: 137/2748/361; 11: 77/2925/407, por classe	nao-medido	OBRA	Na saída raspada, `pareamento_diverge`, `zero_sem_turno` e `zero_com_turno` somam por classe 61/348/165 colabs em 10 e 36/378/183 em 11. Só `pareamento_diverge` já supera o corte de x_aval.txt:2 nos dois meses. Totais distintos exatos de colabs e dias e erro no TXT entregue [nao verificado]. O cabeçalho identifica O216.py pelo nome do arquivo (bin/sonda_leitura.sh:221), e a obra consta em app/docs/GRADE-MESTRA.md:86. Comentário da primeira linha do script [nao verificado].

## 11/12 19:19 · sessao c00ee0969a98 · INVENTARIO-PELA-REGRA · sonda · origem=Code

RESUMO: achado 1 | proximo: aplicar (3) CABE NA ORIGEM à O180 | onde: app/docs/GRADE-MESTRA.md:83
O180	48–73	87	87–160	3281 dias-colab (10=1596, 11=1685)	nao-medido	OBRA	A saída raspada mostra outubro com 48/1326 em aberta e 25/270 em holerite, e novembro com 87/1685 em aberta. A sobreposição entre grupos e meses é [nao verificado]. Só novembro já supera o corte de 10 (x_aval.txt:2). O modelo conta uma célula por colaborador e data (app/escala/models.py:1847). O rótulo holerite indica publicação (app/folha/export.py:727), e erro de valor exportado é [nao verificado]. O nome do script na saída e a Grade apontam para O180 (bin/sonda_leitura.sh:221, app/docs/GRADE-MESTRA.md:83). O comentário da primeira linha de O180.py é [nao verificado].

## 11/12 19:18 · sessao fd80be99671f · INTERVALO-ABAIXO-DO-MINIMO-1112-0912 · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: corrigir o B1 do brief e reconferir c16 | onde: app/ponto/juiz_batida.py:162

O bloqueio desta leitura é o B1. Os cinco bloqueios da reprovação anterior constam do laudo fornecido. A árvore disponível contém os dois módulos de teste e o filtro do relatório. A identidade do HEAD `65f62fddb` e o diff contra `7f73a7391` ficam [nao verificado]. `x_laudo_c15.md:1` (anexo), `app/escala/tests/test_intervalo_piso_art71_cadastro.py:20`, `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:15`, `app/relatorios/pendencias.py:153`.

### 1. Fato e efeito no motor

**Confirmado.** No override 08:00–17:00 com pausa 12:00–12:30, `pausas_do_dia(dia)` devolve uma janela de **30 min** e a jornada líquida é **510 min**. `intervalo_cadastrado(tipo, dia)` só soma a coleção com `len > 1`. Com modelo 12:00–13:00 devolve `(60, 'janela declarada')`. Sem janela escalar e com `intervalo_duracao_min=60`, devolve `(60, 'duracao declarada')`. Reproduzi os dois resultados em memória com as funções da cópia. A guarda atual lê o par do override e recusa o exemplo. O falso aceite entraria com a troca prescrita no B1. `app/escala/models.py:304`, `app/escala/models.py:332`, `app/escala/models.py:602`, `app/escala/utils.py:2391`, `app/ponto/juiz_batida.py:156`.

- **Quem mais lê.** O motor V2 lê sem `dia` no construtor. O calculador lê sem `dia` na régua e na alimentação, inclusive depois de escolher o vínculo daquele dia. `periodos_do_dia` lê sem data para a pausa com batida incompleta e com `celula.data` no ramo de intervalo livre. O diagnóstico Cadastro × Realidade consome esse resultado. O comando `diff_calculador` também lê sem data. `app/ponto/motor_calculo_v2.py:934`, `app/ponto/calculador/periodo.py:510`, `app/ponto/calculador/alimentacao.py:570`, `app/ponto/juiz_batida.py:367`, `app/ponto/juiz_batida.py:390`, `app/escala/services/cadastro_realidade.py:300`, `app/ponto/management/commands/diff_calculador.py:169`.
- **Dinheiro.** No V2, o valor cadastrado que entra no mínimo é o do modelo nesse caso. Sem perfil de apuração, o mínimo é `max(cadastrado, piso do dia)`. Com modelo de 60 e override de 30, o piso absorve a diferença no mínimo: ambos os insumos dão 60. Com modelo de 90 e o mesmo override, a cópia dá mínimo de 90. Alimentando a mesma função com os 30 do dia, ela dá 60. Com 30 min gozados dentro da base, o ramo de indenização dá, respectivamente, 60 e 30 min. Isso prova o defeito de leitura e um efeito possível na rubrica. Ocorrência, valor gravado e valor exportado em produção [nao verificado]. `app/ponto/motor_calculo_v2.py:934`, `app/ponto/motor_calculo_v2.py:2077`, `app/ponto/motor_calculo_v2.py:3072`, `app/ponto/calculador/regras.py:856`, `app/folha/export.py:462`.

### 2. Decisão pela lei viva

**DECIDIDO PELA LEI LEI-AKITA 2 e 9 (`CLAUDE.md:14`, `CLAUDE.md:31`), L-032 (`app/docs/LEIS.md:80`) e corte Ronald 1615 (`x_aval_1615.txt:2`, anexo): (a), ler os marcos e as pausas do dia na origem `TipoEscala`, usando a duração declarada no modo efetivo por duração sem janela | contestavel**

O cadastro é a autoridade. A guarda reaproveita `eh_dia_trabalho`, `marcos_do_dia`, `pausas_do_dia` e `minutos_dos_marcos_previstos`. A lista lê o veredito do `TipoEscala`. A opção **(b)** reproduz o falso aceite. A **(c)** alcança leitores de dinheiro e, sozinha, deixa o V2 chamando sem a data do turno. O corte escrito resolve a escolha da fonte e mantém o cálculo. `app/core/juizes.py:1214`, `app/escala/models.py:287`, `app/escala/models.py:332`, `app/escala/models.py:819`, `app/escala/utils.py:2391`, `app/relatorios/pendencias.py:149`, `app/ponto/juiz_batida.py:156`, `app/ponto/motor_calculo_v2.py:934`, `x_aval_menos_e_mais.txt:2` (anexo).

A opção **(a)** exige preservar dois casos que uma chamada direta a `pausas_do_dia` deixaria escapar. O leitor usa o modo gravado, enquanto a validação e a lista precisam julgar o modo efetivo também em cadastro legado. E o segundo par isolado aparece em `pausas_cadastradas()`, mas o leitor diário atual só acrescenta o segundo par quando encontrou o primeiro. Preserve esses casos na validação da origem, reaproveitando os leitores existentes e mantendo o comportamento dos leitores do motor. `app/escala/models.py:243`, `app/escala/models.py:268`, `app/escala/models.py:310`, `app/escala/tests/test_intervalo_piso_art71_cadastro.py:108`, `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:25`.

### 3. ENTRADA-DE-OBRA

- **Já faz?** A cópia tem guarda no `TipoEscala` e lista única por tipo vigente nas pendências do DP. O juiz de dinheiro já consulta a fonte das pausas do dia, mas descarta a coleção unitária. `app/escala/models.py:623`, `app/relatorios/pendencias.py:135`, `app/templates/relatorios/pendencias_cadastro.html:23`, `app/ponto/juiz_batida.py:156`.
- **Quanto afeta?** O anexo relata a escala **157**, PK **590**, **720 min** de jornada, **0 min** de pausa e **dois colaboradores**. Isso mede o cadastro relatado, e o recorte da classe de override unitário fica [nao verificado]. A sonda deve usar a vigência e o vínculo que responde por cada data, identificar tipos com **uma pausa no override** de duração diferente do padrão e contar tipos, colaboradores, datas e pares colaborador–dia. Por par, registrar pausa do modelo, pausa do dia, resposta do juiz com e sem data, DNA quando houver e diferença de rubrica pela apuração real em leitura. Total da classe, dias e impacto em produção [nao verificado]. `x_confere.md:22` (anexo, §4), `app/escala/alimentacao.py:240`, `app/escala/models.py:1179`, `app/ponto/juiz_batida.py:136`, `CLAUDE.md:29`.
- **Cabe na origem?** A guarda cabe no `TipoEscala`. A cura do leitor de dinheiro cabe na origem da leitura divergente, com o censo acima, mas está fora do corte desta volta. Pela LEI-AKITA 6 e 9, a saída é corrigir o B1 agora e registrar o achado do juiz com a sonda pendente. Qualquer alteração de cálculo fica condicionada a corte próprio. `CLAUDE.md:24`, `CLAUDE.md:31`, `CLAUDE.md:170`, `.claude/skills/fila-e-dossie/SKILL.md:34`, `x_aval_1615.txt:2` (anexo).

### 4. Trecho para colar no brief c16

```text
B1 — SAI a chamada a intervalo_cadastrado(tipo, dia) proposta para a guarda e sai a montagem paralela do turno. ENTRA a leitura de marcos e pausas do dia no TipoEscala, com minutos_dos_marcos_previstos. app/ponto/juiz_batida.py:162, app/escala/models.py:287, app/escala/models.py:332, app/escala/utils.py:2391
Em modo efetivo DURACAO sem janela, use intervalo_duracao_min também no override. Em FIXO, override sem janela declara zero. Preserve o modo legado e o segundo par isolado na validação. app/escala/models.py:243, app/escala/models.py:304, app/escala/tests/test_intervalo_piso_art71_cadastro.py:108, app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:25
Trava nova e lista DP leem o mesmo veredito do TipoEscala: jornada líquida >360, pausa <60, sem indenização nem SDF. Preserve a validação preexistente de 15 min. Identificador canônico de SDF nesta cópia [nao verificado]. x_aval_1615.txt:2, app/escala/models.py:6, app/escala/models.py:583, app/relatorios/pendencias.py:149
B2 — Retire as flags de escape e restaure os horários das fixtures conforme o brief. Se alguma cair, registre o dia, a jornada e a pausa que a guarda leu. x_brief_c16.md:5, app/ponto/tests/test_motor_escala_marcos_do_dia.py:17, app/ponto/tests/test_noturno_desconta_intervalo.py:141
B3 — Julgue o turno efetivo dos dias de trabalho. Na personalizada, leia os dias do mapa. Exclua folga e preserve a fase dos ciclos como dado do vínculo. app/escala/models.py:819, app/escala/models.py:864
B4 — Restaure o leitor semanal com a base 7f73a7391 conferida. Validação 0–6 fica no cadastro. Base e restauração exata [nao verificado]. x_brief_c16.md:7, app/escala/models.py:714, app/escala/models.py:833
B5 — Inclua o selo LEI-AKITA completo no commit, com padrao=Single Source of Truth. CLAUDE.md:58, app/docs/GLOSSARIO.md:11
ABRANGÊNCIA — Vincule esta regra como a primeira linha do cadastro de regras de lei/CCT do contrato CCT-CADASTRO-CONTRATO-1112-0915. Preserve cálculo, fechamento e fábrica; a entrega é a trava e a lista única ao DP. x_aval_1615.txt:2, x_aval_menos_e_mais.txt:2
RED — Inverta o teste de override sem janela em DURACAO. Cubra override 08–17 com pausa de 30 e padrão de 60, folga, personalizada, segundo par isolado e faixa de 15. A recusa e a lista devem concordar no corte novo. app/escala/tests/test_intervalo_piso_art71_cadastro.py:79, app/escala/tests/test_intervalo_piso_art71_cadastro.py:116, app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:15
Mutantes — Faça a faixa de 15 entrar na lista e faça a trava deixar passar a pausa de 30. Aplique os mutantes nos predicados que sobrarem após a cura e entregue um selo para cada. app/relatorios/pendencias.py:153, app/escala/models.py:614, x_brief_c16.md:9
```

**Labels conferidos na árvore disponível.** Existem `escala.tests.test_intervalo_piso_art71_cadastro`, `relatorios.tests.test_intervalo_piso_art71_cadastro`, `escala.tests.test_celula_segundo_intervalo`, `ponto.tests.test_motor_escala_marcos_do_dia` e `ponto.tests.test_noturno_desconta_intervalo`. Execução da suíte [nao verificado]. `app/escala/tests/test_intervalo_piso_art71_cadastro.py:1`, `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:1`, `app/escala/tests/test_celula_segundo_intervalo.py:1`, `app/ponto/tests/test_motor_escala_marcos_do_dia.py:1`, `app/ponto/tests/test_noturno_desconta_intervalo.py:1`.

## 11/12 19:17 · sessao a4fc5de8d022 · INVENTARIO-PELA-REGRA · sonda · origem=Code

RESUMO: achado 1 | proximo: confirmar as colunas de O179.py, deduplicar colabs e conferir o TXT entregue | onde: app/docs/BACKLOG.md:1618
O179	3–5 [nao verificado]	5–6 [nao verificado]	5–11 [nao verificado]	53 ocorrências (22 em 10 e 31 em 11), 22 com horas pareadas [nao verificado]	nao-medido	OBRA	app/docs/BACKLOG.md:1618 identifica O179 e bin/sonda_leitura.sh:221 confirma que o cabeçalho mostra o nome do arquivo. O comentário da linha 1 e a ordem das colunas estão [nao verificado]. As faixas assumem que as duas primeiras contagens são colabs e dias. A saída raspada traz quatro agregados, sem chaves para deduplicar e sem conferência do TXT entregue (app/folha/export.py:736). OBRA pelo corte de x_aval.txt:2, com os dois requisitos de SAIDA-SIMPLES ainda [nao verificado].

## 11/12 19:17 · sessao 6b96d78f0228 · CUSTO-DE-COORDENACAO · leitura · origem=Code

RESUMO: vermelho | proximo: trocar a chamada direta pelo wrapper e recuperar os originais e o gabarito do CONFERENTE antes de rodar | onde: .claude/skills/codex-e-agentes/SKILL.md:38

O **1915 mantém SONDA e CONSTRUTOR**. Herdo a decisão do 1900 para ambos. Chamada pelo wrapper, shim de `codex` no `PATH` só do ensaio, alterando apenas modelo e esforço, e repositório isolado com admissão própria para o CONSTRUTOR. A nova redação ainda indica `codex exec` direto, que a skill proíbe para todos os papéis. O precedente do shim é de leitura. Seu funcionamento no ramo construtor segue **[nao verificado]**. (`x_aval.txt:2`, `x_laudo_1900.md:16,20–21,26`, `.claude/skills/codex-e-agentes/SKILL.md:16–19,38–46`, `app/docs/PROMPTS.md:1680–1681`, `bin/codex_pergunta.sh:657–675,1072–1088`)

## 1. Universo e controles

O censo tem **53 linhas de pastas**, das quais **46** mostram primeira linha de pergunta e de resposta. Das 46, três da DIA mostram auditoria de dívida sem vínculo explícito a aval do chat no recorte. Restam **43 registros no inventário abaixo**, com os vínculos pendentes assinalados. A unidade de replay é a conferência de um recorte, identificada por pergunta, árvore e anexos. Um aval conjunto pode render várias rodadas, e duas trilhas da mesma chamada contam uma vez. O total de avais distintos e o `N` executável são **[nao verificado]**. (`x_censo_confere.txt:1–54`, `bin/codex_pergunta.sh:795–798`)

| Pasta sob `logs/` | Aval ou conferências com resposta no censo | Fonte |
|---|---|---|
| `avais/` | `AVAL-DO-CHAT-VIRA-PERGUNTA-1112-0745`, `HOOK-STOP-V4-1012-2056`, `INTERVALO-ABAIXO-SIMPLES-1112-1615`, `LACO-PARA-SOZINHO-1112-0750`, `NUCLEO-FATIA2-1112-0730` | `x_censo_confere.txt:2–6` |
| `AVAL-CONFERIDO-NO-CENSO-0712-1345/` | `confere_2206` → `NUCLEO-POUSA-1012-2206`; `confere_recibo_partida_v2` → `RECIBO-DE-PARTIDA-V2-1012-1810`; `confere_nucleo` → ID do aval **[nao verificado]** | `x_censo_confere.txt:8,12–13` |
| `C7-TELA-ADMIN-ENCERRA/` | `confere_homologa` → `C7-HOMOLOGADA-1012-1913` | `x_censo_confere.txt:14` |
| `CANARIO-MODELO/` | `confere_aval` → `CANARIO-MODELO-1112-1900`, laudo histórico | `x_censo_confere.txt:16`, `x_laudo_1900.md:1–2` |
| `FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO/` | `confere_0105`, `confere_0115`, `confere_noite` → `CONFERE-RESPOSTAS-1112-0105`, `CONFERE-RESPOSTAS-1112-0115`, `CONFERE-NOITE-1112-0020`; `confere_2110` → `BLOCO-CONFERIDO-1012-2110`, item 3; `confere_c26` → `INTERVALO-E-FOLHA-1012-…`, ID completo **[nao verificado]** | `x_censo_confere.txt:20–24` |
| `HOOK-STOP-9G-1012-1335/` | `confere_2110` → `BLOCO-CONFERIDO-1012-2110`, item 5; `confere_v4` → `HOOK-STOP-V4-1012…`; `confere_v5` → avais da obra. IDs completos de v4/v5 **[nao verificado]** | `x_censo_confere.txt:25–27` |
| `INTERVALO-PRE-ASSINALADO-CONTRATO/` | `confere_0105`, `confere_0115`, `confere_noite` → os três avais `CONFERE` acima; `confere_2110` → `BLOCO-CONFERIDO-1012-2110`, item 2; `confere_2120` → substituição do item 2; `confere_c40` → `INTERVALO-E-FOLHA-1012-2048` | `x_censo_confere.txt:28–33` |
| `MENOS-E-MAIS-1112-1615/` | `confere_pousam_ja` → `REGRAS-POUSAM-JA-1112-1735` | `x_censo_confere.txt:35` |
| `ORACULO-E6-43-DEFEITOS/` | `confere_0105`, `confere_0115`, `confere_noite` → os três avais `CONFERE` acima | `x_censo_confere.txt:36–38` |
| `PAR-PELO-TURNO/` | `confere_0105`, `confere_0115`, `confere_noite` → os três avais `CONFERE` acima; `confere_2110` e `confere_2120` → item 1 e sua substituição; `confere_c30` → `PAR-E-TOLERANCIA-1012-2045`; `confere_diverge_1750` e `confere_diverge_1750b` → trilha do 1750, ID literal e vínculo da volta `b` **[nao verificado]** | `x_censo_confere.txt:39–46` |
| `TOLERANCIA-SEM-LEITOR/` | `confere_0105`, `confere_0115`, `confere_noite` → os três avais `CONFERE` acima; `confere_2110` e `confere_2120` → item 4 e sua revisão; `confere_c4` → `TOLERANCIA-E-NUCLEO-1012-1923`; `confere_c5` → `PAR-E-TOLERANCIA-1012-2045` | `x_censo_confere.txt:47–53` |

O Code deve recuperar pergunta e resposta de `TUDO-ANDA-VAGAS`, `confere_fatia2{,b,c}` e das pastas auxiliares `confere` de AVAL-DO-CHAT e LAÇO, além de conferir a identidade dos três `confere_divida49*`. O extrato do RELATO registra vermelhos v2 e v4 em `confere_fatia2b` e despacho da v3 em `confere_fatia2c`. Isso ajuda a localizar as versões, cuja ligação com as chamadas segue **[nao verificado]**. `confere_1915` está vazio no censo e é a própria conferência atual. O extrato também registra `contrato_2224` verde fora do censo de `confere_*`. (`x_censo_confere.txt:7,9–11,15,17–19,34,54`, `x_pontos_cegos.txt:9–13`) [nao verificado]

**Cinco controles.** Entre os oito `RESUMO: verde`, escolhi **todos** os que também têm `r.rc=0` na mesma linha e cabeçalho de pergunta presente. O critério usa a trilha registrada, independentemente do conteúdo ou da dificuldade. `r.rc=0` sozinho indica execução, e o recibo formal `confere.rc` exige prova adicional. A aceitação integral e a reprodução dos cinco controles seguem **[nao verificado]** até colher os pacotes. (`x_censo_confere.txt:2–6,22,25,35,45`, `bin/disjuntor.py:3564–3574`)

| Controle sob `logs/` | Fonte |
|---|---|
| `avais/HOOK-STOP-V4-1012-2056` | `x_censo_confere.txt:3` |
| `FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO/confere_2110` | `x_censo_confere.txt:22` |
| `HOOK-STOP-9G-1012-1335/confere_2110` | `x_censo_confere.txt:25` |
| `MENOS-E-MAIS-1112-1615/confere_pousam_ja` | `x_censo_confere.txt:35` |
| `PAR-PELO-TURNO/confere_diverge_1750b` | `x_censo_confere.txt:45` |

## 2. Pontos cegos e gabarito recuperável

As referências de 11/12 abaixo vêm dos extratos raspados. As mesmas coordenadas na cópia local do RELATO apontam para outras entradas. Por exemplo, o texto local ainda registra a espera de C7. (`x_pontos_cegos.txt:1,8,14`, `app/docs/RELATO.md:26,80,1836`)

| Ponto cego | Conferência original e o que o Code precisa recuperar | Divergência aceita ou lastro disponível |
|---|---|---|
| **C7-SMOKE-1112-0845** | `logs/C7-TELA-ADMIN-ENCERRA/confere_homologa` é a candidata, mas a pergunta é de `C7-HOMOLOGADA-1012-1913` e o resumo já registra `DIVERGE 1`. Se esse achado era a data, se houve conferência própria do 0845 e se o pacote é reproduzível, **[nao verificado]**. Recuperar os dois avais, `q.md`, `r.md`, hash, `x_proximo.md`, `x_smoke_fernando.md`, `x_parei_relato.txt` e os demais anexos da chamada. (`x_censo_confere.txt:14`, `x_aval.txt:2`) | O extrato registra homologação em produção em **11/12 às 08:42**, com uma pergunta resolvida, outra pendente e a disputa aberta. O texto exato da alegação anterior e se a data correta já era inferível pelos anexos originais ficam **[nao verificado]**. (`x_pontos_cegos.txt:3,8,14`, fontes `app/docs/PROMPTS.md:3737` e `app/docs/RELATO.md:80,1836`) |
| **INTERVALO-ABAIXO 0905** | Conferência original **[nao verificado]**. O caminho identificado é `logs/INTERVALO-ABAIXO-DO-MINIMO-1112-0905/sonda_empresa`, uma sonda interrompida com `rc=143`. O `confere` do 1615 trata de outro aval. Recuperar o aval 0905 literal, a eventual chamada de conferência e seu `q.md`, `r.md`, hash, anexos e a versão da L-031 apresentada na rodada. (`x_pontos_cegos.txt:15–17`, `x_censo_confere.txt:4`) | O **0912** explicita que **SDF por empresa contraria a L-031 SDF**, substitui 0905 e 0910 e mantém 60 min mais pendência ao DP, sem ramo SDF até SDF-CADASTRO. A linha L-031 da cópia trata da decisão pelo cadastro de `TipoEscala`. A redação específica de SDF usada na conferência fica **[nao verificado]**. (`x_pontos_cegos.txt:4–7,15–17`, fontes `app/docs/PROMPTS.md:3739,3741,3743` e `app/docs/RELATO.md:73,1853–1857`, `app/docs/LEIS.md:79`, `CLAUDE.md:166–167`) |
| **B2–B4 no `contrato_2224`** | O extrato documenta `logs/AVAL-CONFERIDO-NO-CENSO-0712-1345/contrato_2224`, base `1f4cf8534`, com 11 anexos. `confere_2206` é antecedente, e a reconferência de `NUCLEO-FATIA2-1112-0730` cita o contrato. Qual chamada deixou escapar a referência **B2–B4**, e se seu pacote original está íntegro, **[nao verificado]**. Recuperar o contrato integral e os 11 anexos, a chamada e o laudo que contêm a referência, e a correção literal de Ronald. (`x_pontos_cegos.txt:9–13`, `x_censo_confere.txt:6,8–12`) | O RELATO descreve **8 itens + B1/B2**. O `B3` na mesma entrada é a recusa do merge, e o código confirma **B2** como regra da primeira linha. Isso sustenta a divergência na referência ao bloco **B2–B4**. A aceitação literal do achado de Ronald em RELATO/PROMPTS/CORTES está **[nao verificado]**. (`x_pontos_cegos.txt:2,9–11`, fontes `app/docs/RELATO.md:1525,1530,1763` e `app/docs/PROMPTS.md:3726`, `bin/disjuntor.py:3572–3574`) |

## 3. Quem julga e como contar

**Proposta para a correção:** o **Code** pontua cada resposta anonimizada com o gabarito congelado, antes de ver modelo, esforço, tokens ou tempo. **Ronald** arbitra equivalências ambíguas e achados novos. O gabarito de cada rodada traz a divergência aceita, o ato que a aceitou e a evidência disponível no pacote original. Para os demais registros, o censo dá a localização do laudo, e as aceitações item a item estão **[nao verificado]**. O precedente prevê correção cega, e o rito dá ao Code a conferência das referências e a aplicação da decisão. (`x_aval.txt:2`, `x_censo_confere.txt:1`, `app/docs/BACKLOG.md:1192`, `CLAUDE.md:191–198`)

- **Acerto:** um por divergência aceita que a resposta identifica e sustenta com a evidência da rodada. **Ponto cego:** ausência dessa identificação em resposta concluída com insumos suficientes. Publicar os três pontos cegos individualmente por modelo. (`x_aval.txt:2`, `x_pontos_cegos.txt:3–17`)
- **Falso alarme:** acusação de divergência rejeitada na correção de um controle verde. Contar também quantos dos cinco controles cada modelo acusou. Achado novo procedente vai à arbitragem antes de entrar em qualquer placar. Insumo insuficiente ou chamada sem resposta fica **[nao verificado]**. Uma correção posterior serve ao gabarito somente quando a divergência podia ser detectada com o pacote original. (`x_aval.txt:2`, `x_censo_confere.txt:1`, `app/docs/BACKLOG.md:1192`, `CLAUDE.md:193–194`)

## 4. Lei do CONFERENTE

**DECIDIDO PELA LEI `.claude/skills/codex-e-agentes/SKILL.md:16–19,38–40` e `.claude/skills/paradas-e-avais/SKILL.md:14`: rodar pelo wrapper em leitura, após o pouso do comboio, com cota compartilhada e slots normais | contestavel**

- **Cota e vagas.** Na mesma conta Pro, contabilizar o CONFERENTE no limite semanal compartilhado. Saldo e débito efetivo **[nao verificado]**. A cota interna é aviso no ESTADO. Limite do CLI reconhecido pelo wrapper dá `rc=75`. A leitura ocupa slot enquanto executa e passa pelo gate, sem adquirir lease de construtor. Proponho rodar em série e registrar `rc=75` como rodada indisponível do modelo previsto. (`app/docs/BACKLOG.md:2420`, `.claude/skills/codex-e-agentes/SKILL.md:16`, `.claude/skills/paradas-e-avais/SKILL.md:14`, `bin/codex_limite_estado.py:99–124`, `bin/codex_pergunta.sh:129–135,914–969,1142–1156`)
- **L-117, ordem e recibos.** A L-117 rege a criação de lei, e a via de leitura já está escrita. A L-126 e o corte de vagas regem o ramo construtor. O BACKLOG dá prioridade ao comboio, e o aval exige o pouso dos quatro componentes, ainda **[nao verificado]**. As respostas do ensaio ficam na cópia, fora dos caminhos de recibo do aval vivo. As pendências são de prova e de execução, resolvidas pelo rito existente. (`app/docs/LEIS.md:138,147`, `app/docs/CORTES.md:627`, `app/docs/BACKLOG.md:1996,2891`, `CLAUDE.md:180–198,210–215`, `bin/disjuntor.py:3564–3574`, `x_aval.txt:2`)
- **MENOS-E-MAIS e INSTRUMENTO-SO-COM-EFEITO.** O aval cria um script e uma tabela de medição confinados à cópia. A execução decidida aqui acrescenta **zero mecanismo em produção**. A exigência de primeiro efeito real vale para instrumento que entra em operação. O precedente do ensaio com shim temporário preserva o wrapper usado em produção. (`x_aval.txt:2`, `CLAUDE.md:162–167,280–289`, `.claude/skills/raias-e-pouso/SKILL.md:67–72`, `app/docs/BACKLOG.md:2327`, `app/docs/PROMPTS.md:1680–1681`)

## 5. Brief pós-comboio

1. Confirmar o pouso de PAR + INTERVALO + TOLERÂNCIA + FOLHA e registrar os hashes. (`x_aval.txt:2`, `app/docs/BACKLOG.md:1996`)
2. Recuperar as 13 sondas com `q.md`, hash, anexos e respostas aceitas. Recuperar `c1_14/q.md`, prova do 73, recorte, M1–M7 e JSONL de 06/12. Conferir a ancestralidade de `5aae4ee0c` no repositório com histórico. (`x_laudo_1900.md:8–12,31–32`, `app/docs/RELATO.md:725,777,1291`)
3. Na cópia, usar wrapper intacto e shim temporário só para modelo/esforço. Validar o modelo efetivo, o sandbox e o cpuset. Para o CONSTRUTOR, usar worktree limpa do repositório isolado com admissão própria. (`app/docs/PROMPTS.md:1680–1681`, `bin/codex_pergunta.sh:640–675,1018–1022,1072–1088`)
4. **SONDA:** repetir as 13 em `gpt-6-luna` e `gpt-6.1-terra` medium, com original congelado e resposta aceita do Sol reservada à correção. (`x_aval.txt:2`)
5. **CONSTRUTOR:** rodar `gpt-6.2-astra` low e medium desde `5aae4ee0c`, até três voltas por configuração. Registrar catraca 87→73, recorte, M1–M7 e bloqueios do `gpt-6.2-sol` high fixo. O histórico tem recorte e mutantes verdes para a cura, sete bloqueios e inteira vermelha. (`x_aval.txt:2`, `app/docs/RELATO.md:653,725,735,747`)
6. **CONFERENTE:** fechar `N` pelos pacotes originais reproduzíveis, incluindo os cinco controles e os três pontos cegos sem duplicar chamadas. Rodar Sol 6.2 high e medium, Terra 6.1 e Luna 6, preservando o papel de leitura da rodada original e com correção cega pelo Code e arbitragem de Ronald. O esforço original/prescrito de Terra e Luna neste braço está **[nao verificado]**. (`x_aval.txt:2`, `x_censo_confere.txt:1`, `app/docs/BACKLOG.md:1192`)
7. Por rodada, registrar `duracao_s`, voltas e tokens. Casar `thread_id` com o JSONL da sessão e tomar uma vez o último total acumulado. Discriminar o custo do verificador fixo e usar baseline histórico onde tarefa, árvore, papel e modelo coincidirem. (`x_laudo_1900.md:36–37`, `bin/codex_pergunta.sh:795–798,1144`, `bin/codex_limite_estado.py:185–212`)
8. Entregar em `logs/CANARIO-MODELO/r.md` a tabela `Modelo/esforço | tarefa/rodada | tokens | tempo (s) | voltas | acerto | falso alarme`. Publicar também o resultado dos três pontos cegos por modelo. A decisão de troca fica com Ronald. (`x_aval.txt:2`)

## 11/12 19:16 · sessao e9ea633ac83f · INVENTARIO-PELA-REGRA · sonda · origem=Code

RESUMO: bloqueia 1 | proximo: obter O147.py e comparar a rubrica 8069 do TXT entregue com a apuração correta | onde: app/folha/models.py:86
O147	3	3	3–6 (total exato [nao verificado])	2+8=10 (unidade [nao verificado])	nao-medido	[nao verificado]	Os números seguem a leitura posicional da saída fornecida. O cabeçalho, O147.py:1 e o significado de 0.0 estão [nao verificado]. A rubrica 8069 é expressa em horas (app/folha/export.py:401). As linhas fornecidas cobrem 10 e 11. A O147 registrada trata da competência 09 (app/docs/BACKLOG.md:1585). Falta confirmar se houve erro no TXT entregue para aplicar o corte (x_aval.txt:2).

## 11/12 19:15 · sessao 4abd71fa2fb6 · INVENTARIO-PELA-REGRA · sonda · origem=Code

RESUMO: achado 1 | proximo: conferir rubricas e valores dos TXT entregues em 10 e 11/2026 | onde: app/folha/export.py:661
LOTE-VAZA-ENTRE-COLABS	0	0	0	0	nao-medido	OBRA	app/docs/GRADE-MESTRA.md:98 identifica a obra. DADO RASPADO:3 e DADO RASPADO:4 registram zero divergências em minutos trabalhados. Dinheiro errado já exportado [nao verificado]. Corte aplicado conforme x_aval.txt:2.

## 11/12 19:14 · sessao 60c4b747c0c4 · SAIDA-NOTURNA-NO-DIA-CERTO · construtor · origem=Code

A c18 ficou na cópia de trabalho. A recusa D2 exige lâmpada `True` e grava carimbo, lavra, motivo e ocorrência na mesma transação. O Resolver voltou a consultar C7 quando a fila da disputa está vazia. [Materialização](/home/ronald/wt-codex-saida-noturna-no-dia-certo-100159/app/chamados/services/materializacao.py:1902) · [Validação](/home/ronald/wt-codex-saida-noturna-no-dia-certo-100159/app/chamados/services/validacao.py:877)

**Pouso bloqueado.** Na sonda com pai resolvido e C7 liberado, o beco chamou `fechar` depois do commit com uma irmã `hora` ainda pronta. Isso tira a disputa da rota do Regularizar. [Beco](/home/ronald/wt-codex-saida-noturna-no-dia-certo-100159/app/chamados/services/becos.py:33) · [Fio](/home/ronald/wt-codex-saida-noturna-no-dia-certo-100159/app/chamados/services/fio.py:826) [nao verificado]

Passaram **61 testes sem banco**. Os **17 mutantes** deram RED por asserção, inclusive o filtro `data_hora`, que caiu pela irmã `hora`. Django com banco, suíte inteira e Opus [nao verificado]. O commit ficou pendente pelo veto de escrita em Git. O relato contém os patches aplicáveis, o comando CI e a mensagem de commit. [r.md](/home/ronald/wt-codex-saida-noturna-no-dia-certo-100159/app/r.md) [nao verificado]

_12126 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
