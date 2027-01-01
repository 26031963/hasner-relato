# CODEX-ESTADO

> Ultima resposta processada: **01/01/2027 19:14** · publicado em **01/01/2027 19:14** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 01/01 19:14 · sessao 96b5fd1b864b · AEJ-GERADOR · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 4 | proximo: fechar brief e abrir RED | onde: CLAUDE.md:213 [nao verificado]

**a) Conferência por item**

- (1) Verde. Gravar antes do julgamento respeita o propósito original do livro. `app/docs/CORTES.md:4961`.
- (2) Verde. Retirar o passe e seus testes atende à L-111. `app/docs/LEIS.md:139`.
- (3) Verde. A decisão da numeração fica para a parte 2 e o vigia permanece informativo. `app/docs/CORTES.md:4954`, `.claude/skills/crons-e-tabuleiro/SKILL.md:14`.
- (4) Verde. A hora vazia na confirmação é compatível com o formulário existente. `app/templates/ponto/triagem/turno_confirmar.html:8`.
- (5) Verde. Preserva a hora gravada pela porta única da batida. `app/ponto/registro_batida.py:230`.
- (6) Verde. O desvio anterior à porta está expressamente reservado à parte 3. Anexo `x_4_tres_destravas.txt:9`. [nao verificado]
- (7) Verde. A nova volta e seu teto foram expressamente autorizados. Anexo `x_1_aval.txt:12`, `CLAUDE.md:214`. [nao verificado]

**b) Caso de origem**

- 18:50 — apresenta a confirmação e nenhuma batida nasce. `app/ponto/views.py:337-351`.
- 18:51 — grava uma entrada e devolve a tela de sucesso. `app/ponto/services/triagem_batida.py:721-732`, `app/ponto/services/triagem_batida.py:776-785`.
- 18:53 — devolve `ja_registrada` com o ID da entrada das 18:51. Nenhuma nova batida, pela janela de cinco minutos. `app/ponto/services/triagem_batida.py:685-689`.
- Observação 1. O caso precisa de turno aberto inferior a 14 horas, sem colisão ou outra entrada recente. `app/ponto/views.py:297-337`, `app/ponto/registro_batida.py:190-227`.

**c) Outros caminhos sem linha**

- Não identifiquei outro caminho normal de E/S, desde que o livro grave logo após identificar a pessoa e o tipo, antes da triagem. `app/ponto/views.py:267-294`.
- Tipo ausente ou estranho fica fora do ramo E/S. Desligado com sessão válida passa pela triagem. `app/ponto/views.py:367`, `app/ponto/services/triagem_batida.py:35-126`.
- Comunicado desvia apenas GET. A pergunta de confirmação e as respostas antecipadas ficam depois da gravação proposta. `app/ponto/views.py:274-278`, `app/ponto/views.py:350`, `app/ponto/services/triagem_batida.py:689`.
- Observação 2. Existe também `confirmacao_foto_nome`, usada na recuperação original da foto. Preservar esse comportamento na prova. `app/ponto/views.py:349`, `app/ponto/services/triagem_batida.py:524`.
- Observação 3. Pedido comum reenviado com hora preenchida idêntica merece conferência da unicidade herdada. Produtor desse caso no formulário [nao verificado]. `app/templates/ponto/triagem/apto.html:86-91`.

**d) Hora da batida**

- A prova abrange as três portas. Navegador lê `agora` em `app/ponto/services/triagem_batida.py:645`. APIs leem em `app/api/views_core.py:501` e `app/api/views.py:523`.
- A duração completa da gravação precisa chegar à compensação em cada porta. A brecha do DELETE apontada no anexo era específica do navegador. Anexo `x_2_ultima_volta.txt:7`, `app/ponto/livro_marcacao.py:65-68` [nao verificado na cópia].

**e) Vez, teto e rito**

- Corretos. Vaga fora do motor, comboio posterior ao c76, vigia na subida seguinte. 240/370 no total com migration, uma volta e um acerto. Anexo `x_1_aval.txt:14-16`.
- Seguram somente as classes expressamente enumeradas no TETO, além dos portões obrigatórios do rito. Anexo `x_1_aval.txt:16`, `CLAUDE.md:175-178`.
- Rito compatível com mão única, suite certificada, APROVA-DIFF e merge/deploy no mesmo ato. `CLAUDE.md:163-178`, `app/docs/LEIS.md:135`.
- Observação 4. A cópia não contém o livro guardado nem os arquivos físicos dos anexos. A ref, o tamanho 227/370, as medidas de produção e as provas executadas permanecem [nao verificado].

## 01/01 19:12 · sessao f1fa63621734 · ENTRADA-LOTE58-0101 · leitura · origem=Code

RESUMO: achado | proximo: nenhuma | onde: app/ponto/motor_calculo_v2.py:3325

A numeração do BACKLOG da cópia está deslocada uma linha em relação ao anexo. Uso a numeração do anexo nos itens e a da cópia nas referências. O hash Git, os logs externos e a produção atual estão [nao verificado].

A regra de entrada exige medida pela função real, estratificação, dono e teto. Obras absorvidas não ganham construtor independente. CLAUDE.md:255-283; app/docs/CORTES.md:1094,1208.

## E4D — Projeção e absorção

- **2463 — ATO-DE-CONCLUSAO.** Arquivada em 18/12, absorvida pela E4D. A lista de atos ainda não contém CONCLUSAO, e o materializador pode carimbar sem esse ato. Dano [nao medido]. Sonda Q1. Migration e backfill em exportada exigem `!`. app/docs/BACKLOG.md:2462,850; app/chamados/models.py:4867-4879; app/chamados/services/materializacao.py:2310-2322.
- **2464 — PROJECAO-UM-ESCRITOR, itens 3–5 e complementos.** D3 respondida, construção condicionada à sequência registrada. `resposta_display` lê o ato, mas a composta e o raio-X ainda consomem a coluna. Exemplo sintético, 12/12 às 09h, ato com resposta 08h30 e coluna 09h: duas respostas, quando deveria haver uma. Medida de 20/11: 16 literais, zero comparáveis. D3 tem dois elegíveis e 109 entregues. Sonda Q2. app/docs/BACKLOG.md:2463; app/chamados/models.py:4511-4516,5184-5197; app/chamados/services/raiox.py:162-176.
- **2464 — RAIZ, F0/F1 e pergunta 29.** O desenho pertence à RAIZ-DA-DISPUTA. O corte de 20/11 exige censo fechado e aval próprio após F5, CADEIA e FERIADO. B2b ainda consta condicionada. **ESPERA PALAVRA.** Autoriza retomar a F1 com censo fechado? app/docs/CORTES.md:978-979,983; app/docs/BACKLOG.md:848,2656.
- **2465 — ENSAIO-PARA-O-CONTRATO.** Absorvida. `_resolver` já passa pelo carimbo com validação. A ausência registra ABSORCAO adicional, L-130 devolve por REABERTURA, o limite de reabertura permanece dois e as FKs permanecem SET_NULL. Ensaio registrado: 6.393 eventos, dois consumidores movidos, 5.389 legadas sem absorção e aproximadamente 47 puladas. Resultado atual [nao verificado]. Sonda Q3. app/docs/BACKLOG.md:2464; app/chamados/models.py:2661-2698,3900-3926,4889-4894; app/chamados/services/materializacao.py:1240-1268; app/chamados/services/validacao.py:476-499.
- **2466 — ATO-FUTURO.** Fecha pela peneira de 19/12, zero nas competências 10–12 e na sombra de 22/11. Exemplo sintético, 12/12 às 10h, ato às 10h10: a compensação toma 10h10, a tarefa às 10h ignora e o modal integral lê. A regra sobre nascimento futuro ainda está [nao verificado]. Sonda Q4. app/docs/BACKLOG.md:2465; app/chamados/models.py:4989-4992,5264-5296; app/chamados/services/tarefa_do_dia.py:419-422.
- **2467 — PUREZA-CONSTANTE.** Parcialmente feita. Constante de módulo existe, classe reexporta e juiz ainda lê a classe. Nove harnesses, dano [nao medido]. Sonda mínima é a leitura dos consumidores e a Q2 para divergência. Só registro de 20/11, texto literal do corte em CORTES [nao verificado]. app/chamados/models.py:3017,3148; app/chamados/juizes.py:1617; app/chamados/tests/test_e4c_f5_selo_chamada.py:298-300; app/docs/BACKLOG.md:2466.
- **2507 — CORRIDAS.** Absorvida. Recusa entre irmãs, automático em empate e elegibilidade em validar/recusar/corrigir já relidos sob trava. Exemplo sintético, 12/12 às 09h, resposta humana gravada primeiro: automático retorna False e preserva uma resposta, como deve. Grupo por coluna permanece na dona. Sonda Q2, dano [nao medido]. app/chamados/services/materializacao.py:1210-1268,1337-1347; app/chamados/services/disputa_emissao.py:1908-1953; app/chamados/services/validacao.py:769-792,1062-1085; app/chamados/services/acoes_disputa.py:473-504.
- **2508 — ANCORA-FORA-CONTADA.** Absorvida. O teste cobre duas recusadas, dependente pendente, zero cobranças e uma trilha `sem_grupo_recuperavel`. O chamador descarta a lista devolvida. Sonda Q5, dano [nao medido]. app/chamados/tests/test_e4c_f5_a1c_passagem_da_ausencia.py:241-273; app/chamados/services/materializacao.py:1255-1297; app/chamados/services/disputa_emissao.py:1782.
- **2509 — H4.** Fantasma já relido sob trava. `encerrar_por_fato_no_espelho` e descarimbo ainda têm o resíduo descrito. Estado-alvo registrado zero. O complemento do comando manual foi fechado em 01/01 às 08h27. Sonda Q6. app/chamados/reconciliador.py:1454-1480; app/chamados/models.py:4021-4031,4143-4153,5227-5250; app/docs/BACKLOG.md:2508,3466.

Lei aplicável à família E4D é L-007 e L-130. O contador A/B cruza o livro dos toques em `app/chamados/management/commands/vigiar_fio_morto.py:202-216`. Teto de novas voltas independentes: zero. Teto restante da dona [nao verificado]. app/docs/LEIS.md:65,153; app/docs/CORTES.md:1094.

## DST e E4C

- **2470 — DST-L2-JZ1.** C6/C7 pousadas em 19/11. J3 caiu a zero na matriz de 12 células. Cartório e reconciliador chamam o escritor único, incluindo retenção relida sob trava. Dois escritores de ponteiro persistem, mas o complemento foi fechado pela entrada posterior. Sonda Q7. app/docs/BACKLOG.md:2531-2532,2542; app/ponto/services/justificativa.py:501-637; app/chamados/reconciliador.py:650-665; app/ponto/services/entrada_sincronizada.py:42-48; app/ponto/services/triagem_batida.py:623-632.
- **2471 — F5-CONSTROI, 1.1/1.2/3.3.** Arquivada feita. Slot consulta resposta vigente, irmã é eleita pela composta e a absolvição relê o universo sob trava. Exemplo de 1.2: conjunto antigo de uma pergunta, correto de duas, hoje relido. Medida de 20/11: 15/16 mutantes mortos, impacto de frota [nao medido]. Sondas Q8–Q10. app/docs/BACKLOG.md:2470; app/chamados/juizes.py:394-460; app/chamados/services/materializacao.py:154-175,2400-2441; app/chamados/reconciliador.py:716-760.
- **2471 — 4c.1.** O teste de 15/10 às 12h UTC, ato às 12h10 e relógio voltando às 12h, cobre a ressuscitação: antes zero, correto um, hoje um. app/chamados/models.py:1588-1798; app/chamados/tests/test_e4c_f5_4c1_instante_unico.py:327-342.
- **2474 — F5-INSTANTE.** Pousada 28/11 às 17h55. Exemplo de teste, ato às 10h e coluna às 11h, acusa A=1/B=0. NOVO=0 no registro do laudo. `update_fields` conferido dentro do atomic e estoque tem saída de leitura, com entregues sujeitos a `!`. Sonda Q2. Cruza o vigia do livro dos toques. app/docs/BACKLOG.md:2473; app/chamados/models.py:5123-5155,5321-5368; app/chamados/management/commands/estoque_ato_x_coluna.py:18-82; app/chamados/management/commands/vigiar_fio_morto.py:198-248.
- **2475 — RAJADA.** Arquivada absorvida pela INSTANTE. Existe registro de 19 chamados de uma pessoa, 27/11 entre 16h59 e 17h01. Dano e quantidade de dias atuais [nao verificado]. Sonda Q11. app/docs/BACKLOG.md:2474; app/docs/RELATO-ARQUIVO.md:56771; app/escala/services/regeneracao.py:37-67,108-159; app/ponto/services/cartorio.py:1922-2037.
- **2506 — DUBLE.** Arquivada feita. Helper único com composta e selo de conformidade presentes. Os 114 vermelhos eram testes. Consulta de pessoas/dias não se aplica ao dublê. app/docs/BACKLOG.md:2505; app/chamados/tests/duble_pergunta.py:17-51; app/chamados/tests/test_e4c_f5_duble_conforme.py:51-95.

Teto zero para reabertura independente dessas linhas. DST cruza o livro do toque em `app/api/views.py:801-803`, `app/api/views_core.py:784-786` e `app/ponto/views.py:368-370`. Os cortes literais FOCO-COMP11 e F5 citados não foram localizados em CORTES [nao verificado]. app/docs/CORTES.md:1094.

## Atestados, relógio e HE

- **2480 — O30-LOTE-MINIMA.** No ar em 26/11 às 22h14. Tela usa o serviço existente, prévia, CSV e ZIP. O ZIP abre documentos para leitura; o escritor da ausência fica fora dessa porta. O mutante citado não está na cópia [nao verificado]. Dano atual [nao medido]. Sonda Q12. Arquivos da tela são `app/templates/relatorios/atestados_lote.html` e `app/relatorios/views.py`, sem cruzamento direto com a gaveta de ausência guardada. app/docs/BACKLOG.md:2479; app/relatorios/views.py:350-397; app/ponto/services/atestados_lote.py:46-84,135-173.
- **2482 — CRON-15.** Absorvida pela CRON-NAO-CABE-SOMBRA-87-MIN. Em 27/11 terminou às 05h44, invadindo 05h26 e 05h30. Em 12/12 havia 31 invasões na candidata. A grade atual inicia às 00h13, vizinho às 04h25, orçamento versionado de 11.986 segundos. A recorrência pertence à CRON-NAO-CABE-SOMBRA-155-MIN, liberada em 30/12 com duas voltas. Sonda Q13. app/docs/BACKLOG.md:890,894,2481; app/config/crons.py:230-249,292-312; app/config/crons_duracao.json:91,127; app/docs/CORTES.md:4069-4070.
- **2483 — RETRATO-CAI-NO-LINK.** Pousada 12/12 às 15h18, oito retratos gravados. Antes a resolução de URL derrubava a lavra. Hoje grava endereço simbólico e resolve na apresentação. Sonda Q14. Continuidade atual [nao verificado]. app/docs/BACKLOG.md:2482; app/chamados/services/tarefa_do_dia.py:924-962,1198-1226; app/folha/tests/test_retrato_destinos_no_core.py:66-92.
- **2485 — CRON-15-PRAZO-1412.** Fechada em 12/12 às 14h07. Vencia 14/12 às 23h59. Marca removida e render recusa agenda incompatível. Sonda Q13. Zero nova volta. app/docs/BACKLOG.md:2484,891; app/config/crons.py:257-263,302-312.
- **2489 — HE-12X36-DOIS-PARES. Ainda erra no código.** Exemplo sintético de 10/12, pares já julgados da mesma jornada 06h–13h e 17h–23h, base de 780 min, previsto líquido de 660 e suprimido indenizado de 60. Motor desconta o limite em cada par, HE=0. Pela regra, limite único de 720, HE=60 min. Em semana válida com três dias trabalhados e quatro repousos, reflexo correspondente de 80 min, hoje zero nesse exemplo. app/ponto/motor_calculo_v2.py:2126-2164,2914-2916,3096-3117,3322-3343; app/ponto/calculador/periodo.py:390-421; app/docs/LEIS.md:119.
- **2489 — impacto e corte.** Medido na sombra em 12/12: 09 exportada, 11 colabs/25 dias; 11 aberta, 9 colabs/12 dias. Valor [nao medido]. O `!` de 12/12 foi sucedido pelo encerramento da PAR em 17/12. Cruza motor novo, `app/ponto/calculador/periodo.py`, `app/ponto/management/commands/diff_calculador.py` e bateria O280. Teto de construção agora zero. app/docs/BACKLOG.md:2488,2205; app/docs/CORTES.md:1033.
- **ESPERA PALAVRA — HE.** O corte de 17/12 manda medir antes e voltar ao chat se houver diferença. Se a medida confirmar diferença, autoriza o apurador isolado por jornada? A 09 segue para Pauta DP. app/docs/CORTES.md:1033; CLAUDE.md:193-196.

## Consultas propostas de leitura para dezembro e janeiro

Totais atuais de todas as consultas [nao medido]. Usar `C=[(12,2026),(1,2027)]`. Para perguntas, `P=PerguntaDisputa.objects.exclude(data_evento=None).select_related('colaborador__empresa').prefetch_related('decisoes')`, recortando `ps` pelo `data_evento` dentro de `janela_fechamento(mes,ano,p.colaborador.empresa)`. `D=DecisaoPergunta`. `N(S)=(len({c for c,d in S}),len(S))`, onde `S={(p.colaborador_id,p.data_evento) ...}`. app/chamados/models.py:3048-3077,4886-4888; app/ponto/janelas.py:66-69.

- **Q1:** `N({(p.colaborador_id,p.data_evento) for p in ps if p.materializada_em and not p.decisoes.all()})`. Mede materializadas sem qualquer ato. A conclusão específica ainda não é tipo consultável. app/chamados/models.py:4345,4868-4879.
- **Q2:** `N({(p.colaborador_id,p.data_evento) for p in ps if D.leitura(p).resposta_colab!=(p.resposta_colab or '') or any(n is True for _,_,n in D.divergencia_ato_x_coluna(p,D.marco_do_estoque()))})`. Contar também A/B e indeterminados separadamente. app/chamados/services/vigia_texto_resposta.py:11-24; app/chamados/models.py:5123-5155.
- **Q3:** `N({(p.colaborador_id,p.data_evento) for p in ps if p.validada_em and not any(d.ato==D.VALIDACAO for d in p.decisoes.all())})`. Separar `via_resolucao` nas classes `VIA_AUSENCIA_DIA` e `VIA_DECLARACAO` e presença de `D.ABSORCAO`. app/chamados/models.py:3077,3196,4868-4878; app/chamados/services/materializacao.py:1337-1347.
- **Q4:** `N({(p.colaborador_id,p.data_evento) for p in ps if any(d.ato_em>timezone.now() for d in p.decisoes.all())})`. app/chamados/models.py:4883-4889.
- **Q5:** `N({(p.colaborador_id,p.data_evento) for p in ps if LogAuditoria.objects.filter(modelo='PerguntaDisputa',objeto_id=p.pk,acao='irma_viva_na_ausencia',valor_depois__motivo='sem_grupo_recuperavel').exists()})`. Conta tentativas. app/core/models.py:359-371.
- **Q6:** `N({(p.colaborador_id,p.data_evento) for p in ps if (ds:=[d for d in p.decisoes.all() if d.ato in (D.ABSORCAO,D.REABERTURA,D.RECUSA)]) and max(ds,key=lambda d:d.pk).ato==D.ABSORCAO and not D.absorcao_vigente(p)})`. app/chamados/models.py:5227-5250.
- **Q7:** Justificativas pendentes no intervalo mensal, com `chamado_origem` ou `chamados_relacionados` resolvidos pelo sistema e `criado_em>F('chamado_origem__resolvido_em')` ou `F('chamados_relacionados__resolvido_em')`. Unir os dois conjuntos de `values_list('colaborador_id','data_turno')`, aplicar N. Mede exposição D4. app/ponto/models.py:141-185; app/chamados/models.py:41-89.
- **Q8:** `N({(p.colaborador_id,p.data_evento) for p in ps if p.tipo_resposta in ('hora','data_hora') and p.resposta_colab.strip() and not pergunta_respondida(D.composta(p))})`. app/chamados/models.py:3048-3077; app/chamados/juizes.py:394-460.
- **Q9:** `N({(p.colaborador_id,p.data_evento) for p in ps if p.tipo_resposta=='hora' and p.materializada_em is None and (q:=metade_irma_do_intervalo(p.disputa,p)) is not None and q.respondida_em is None})`. Exposição da projeção, não reprodução de corrida. app/chamados/services/materializacao.py:154-175.
- **Q10:** `N({(p.colaborador_id,p.data_evento) for c in Colaborador.objects.all() for p in perguntas_absolvidas_pela_celula(c) if p in ps})`. app/chamados/reconciliador.py:829-874.
- **Q11:** Para cada `(ts,desde,ate)` de `janelas_de_regeneracao(c.pk)`, consultar `ChamadoColaborador.objects.filter(colaborador_id=c.pk,criado_em__range=(ts-timedelta(minutes=2),ts+timedelta(minutes=2)),resolvido_em__isnull=False)`. Nas janelas com dois ou mais chamados, contar N por `dia_do_fato(ch,fortes=True)` dentro da janela e do mês. Mede correlação. app/escala/services/regeneracao.py:37-67; app/chamados/models.py:41-85; app/chamados/juizes.py:92.
- **Q12:** Para cada empresa e competência, `LOTE.linhas(Colaborador.objects.filter(empresa=e),*LOTE.janela(mes=m,ano=a,empresa=e),tipos=sorted(CAT.TIPOS_MEDICOS),status=['aprovada'])`. Selecionar linhas com `documento` verdadeiro cujo `ausencia.documento.storage.exists(ausencia.documento.name)` seja falso. N dos colaborador-dias cobertos dentro da janela. app/ponto/models.py:758-819; app/ponto/services/atestados_lote.py:31-67.
- **Q13:** Infraestrutura sem unidade colaborador-dia. Medir dias distintos de `ini` em `app/logs/placar.jsonl`, `nome='sombra.sh'`, campos `dur` e `exit`, confrontando duração e grade da data. Não há consulta ORM que atribua essa falha a pessoas. bin/cron_run.sh:3-15; bin/crons_duracao.py:30-36,72-105.
- **Q14:** `N({(l['colab'],r['data']) for ls in RetratoFolha.objects.filter(mes=m,ano=a).values_list('linhas',flat=True) for l in ls for r in l.get('tarefas_retencao',[]) if r.get('data') and any(e.get('rota','').startswith('chamados:') for e in r.get('enderecos',[]))})`. Mede exposição à rota antiga, sem recuperar fotos anteriores. app/folha/models.py:448-472.
- **Q15 — HE:** Para cada `c` de `universo_da_competencia(m,a)`, obter `aut=autoridade_do_periodo(c,*janela_fechamento(m,a,c.empresa),competencia=(a,m))`. Agrupar `aut.resultado.periodos` por `resultado.dia_da_jornada[id(p)]`. Selecionar dias não feriados, dois ou mais pares fechados e vínculo do dia com ciclo/base `12x36` por `vinculo_do_dia_carregado(c.pk,d)`. Comparar `excesso_do_dia(sum(_trabalhado_da_base_da_he(p) for p in ps),sum(p.minutos_intrajornada_indenizada for p in ps),regua_do_dia(c,d,v.tipo_escala)).extra_min` com `sum(p.minutos_extra_50+p.minutos_extra_100 for p in ps)`. Aplicar N aos pares colab-dia divergentes e somar diferenças em minutos. DSR pela semana correspondente. Validação de falsos positivos e negativos [nao verificado]. app/ponto/services/fechamento.py:511-574; app/ponto/services/espelho.py:1057-1288; app/escala/alimentacao.py:309-339; app/ponto/calculador/periodo.py:390-421,515-525.

## Fecho

| BACKLOG | Item | Saída | Motivo | Onde |
|---|---|---|---|---|
| 2463 | Ato de conclusão | FECHAR | Absorvida pela dona | app/docs/BACKLOG.md:2462 |
| 2464 | Projeção, texto e D3 | FATIA DE E4D | Escritor único ainda tem resíduo | app/chamados/models.py:5184 |
| 2464 | RAIZ F1 | ESPERA PALAVRA | Exige aval próprio | app/docs/CORTES.md:978 |
| 2465 | Ensaio | FECHAR | Absorvido pelo contrato | app/docs/BACKLOG.md:2464 |
| 2466 | Ato futuro | FECHAR | Peneira com zero | app/docs/BACKLOG.md:2465 |
| 2467 | Constante | FECHAR | Registro técnico sem dano medido | app/docs/BACKLOG.md:2466 |
| 2470 | C6/C7 | JA FAZ | Escritor único e retenção sob trava | app/ponto/services/justificativa.py:575 |
| 2470 | Segundo escritor | FECHAR | Complemento encerrado | app/docs/BACKLOG.md:2542 |
| 2471 | 1.1/1.2/3.3/4c.1 | JA FAZ | Portas relidas sob trava | app/chamados/models.py:1698 |
| 2474 | Instante | JA FAZ | Comparador e vigia presentes | app/chamados/models.py:5123 |
| 2475 | Rajada | FECHAR | Absorvida pela INSTANTE | app/docs/BACKLOG.md:2474 |
| 2480 | Atestados em lote | JA FAZ | Tela pousada lê serviço existente | app/relatorios/views.py:350 |
| 2482 | Sombra | FECHAR | Grade substituída, recorrência tem dona | app/docs/BACKLOG.md:890 |
| 2483 | Retrato | JA FAZ | Endereço simbólico na lavra | app/chamados/services/tarefa_do_dia.py:942 |
| 2485 | Prazo | FECHAR | Marca retirada | app/config/crons.py:302 |
| 2489 | HE atual | ESPERA PALAVRA | Corte posterior exige medida e decisão | app/docs/CORTES.md:1033 |
| 2489 | Passivo 09 | LISTA AO DP | Competência exportada | app/docs/BACKLOG.md:2488 |
| 2506 | Dublê | JA FAZ | Helper e selos presentes | app/chamados/tests/duble_pergunta.py:17 |
| 2507 | Corridas | FECHAR | Absorvidas pela E4D | app/docs/BACKLOG.md:2506 |
| 2508 | Âncora | FECHAR | Absorvida, trilha existente | app/docs/BACKLOG.md:2507 |
| 2509 | H4 | FECHAR | Absorvida, complemento manual encerrado | app/docs/BACKLOG.md:3466 |

**Nenhuma obra independente abre.** O achado financeiro da HE permanece condicionado à medida e à palavra de Ronald. app/docs/CORTES.md:1033; CLAUDE.md:255-283.

## 01/01 19:09 · sessao cad6aef3f372 · - · - · origem=Ronald (tmux)

- **2470 DST-L2-JZ1** — JA FAZ: C6 e C7 pousadas em 19/11, matriz 3/12→0/12 (BACKLOG.md:2531-2532). A rejeição dos fechos passa pelo escritor único, com vínculo relido e retenção sob trava (app/ponto/services/justificativa.py:501-637; app/chamados/reconciliador.py:562-665). Materialização retroativa também respeita a retenção (justificativa.py:736-804). Dois escritores externos persistem, mas a entrada de 20/12 mediu zero casos afetados entre 78 divergentes (BACKLOG.md:2542).
- **2471 E4C-F5-CONSTROI** — JA FAZ: 1.1 elimina resposta residual como autoridade do slot (chamados/juizes.py:394-460), 1.2 relê irmã e elegibilidade sob trava (chamados/services/materializacao.py:154-175,2400-2441), 3.3 relê universo de absolvição sob trava (chamados/reconciliador.py:716-760), 4c.1 usa instante coerente para ressuscitar (chamados/models.py:1588-1798). Medidas históricas de testes, nenhuma de frota Dez/Jan.
- **2474 E4C-F5-INSTANTE** — JA FAZ: pouso de 28/11 17:55 (RELATO-ARQUIVO.md:57516), comparador temporal e contador NOVO/INDETERMINADO (chamados/models.py:5123-5155; chamados/services/vigia_ato_x_coluna.py:13-35). Projeção salva no atomic (models.py:5321-5368), estoque tem saída DRY com lista entregue sujeita a `!` (chamados/management/commands/estoque_ato_x_coluna.py:18-82). Cruza vigiar_fio_morto.py:198-248.
- **2475 E4C-RAJADA-DA-REGENERACAO** — FECHAR, absorvida. Em 27/11, 19 chamados de uma pessoa entre 16:59 e 17:01 (RELATO-ARQUIVO.md:56771,60472). Dano atual [nao verificado]. Código tem juiz e fila de órfãs da regeneração (escala/services/regeneracao.py:108-185) e porta única de ressuscitar (ponto/services/cartorio.py:1922-2037).
- **2506 E4C-F5-DUBLE** — JA FAZ: helper presente (chamados/tests/duble_pergunta.py:17-51), importado por test_pergunta_viva.py:5-12 e selado por test_e4c_f5_duble_conforme.py:51-95. Os 114 vermelhos eram testes, sem unidade de produção (BACKLOG.md:2505).

Consultas e exemplos específicos foram encaminhados ao agente principal. Nenhum arquivo foi gravado ou teste executado. [nao verificado]

## 01/01 19:09 · sessao a91c008c9166 · - · - · origem=Ronald (tmux)

- **2463 — FECHAR, absorvida** em E4D-PROJECAO-UM-ESCRITOR/E4D-CONTRATO-ROTA-B (app/docs/BACKLOG.md:2462,850). O código ainda não possui ato de conclusão (app/chamados/models.py:4867-4879); o carimbo do materializador pode ficar sem ato (app/chamados/services/materializacao.py:2310-2322; app/chamados/models.py:5330-5346). A incidência de dano é [nao medido]. Sonda de exposição, não de erro: perguntas materializadas sem ato de conclusão, cujo tipo nem existe hoje. Migration e exportada exigem `!`.

- **2464 — FATIA E4D / ESPERA PALAVRA para RAIZ F1.** `resposta_display` já usa ato; texto da composta permanece da coluna; raio-X usa projeção (app/chamados/models.py:4511-4516,5184-5197; app/chamados/services/raiox.py:162-176). Sintético 12/12 09:00, ato texto 08:30, coluna 09:00: display 08:30, composta 09:00; a fonte deve ser única. Medida 20/11, 16 literais, 0 comparáveis; 2 elegíveis e 109 entregues (app/docs/BACKLOG.md:2463). L-130, L-007 (app/docs/LEIS.md:153,65). RAIZ F1 depende de aval próprio e censo após F5/CADEIA/FERIADO (app/docs/CORTES.md:978-979,983). Autoriza retomar a F1 com censo fechado?

- **2465 — FECHAR, absorvida** (app/docs/BACKLOG.md:2464). Ensaio 22/11, 52.881 perguntas com digest igual, 31.948→0, 47 absorvidas puladas, 6.393 eventos moveram 2 perguntas e reversão não desfez consumidor (app/docs/RELATO.md:18629). `_resolver` chama carimbo que já grava validação quando cria o instante (app/chamados/services/disputa_emissao.py:2369, app/chamados/models.py:3900-3926); mesma porta para absorção, com ABSORCAO adicional (materializacao.py:1240-1268). L130 devolve por REABERTURA, não SANEAMENTO (validacao.py:476-499). Reaberturas admin/colab ainda têm contador e teto 2 (models.py:2661-2698,2756-2810). FK autor SET_NULL permanece (models.py:4889,4894). Dano atual e decisão final desses subcasos [nao verificado]. Corte do ensaio só sombra, sem abrir E4D (app/docs/PROMPTS.md:2805-2806); registro encerrado pelo corte geral CORTES.md:1094.

- **2466 — FECHAR por zero.** Peneira 19/12, out–dez zero; sombra 22/11 zero (app/docs/BACKLOG.md:2465). Exemplo sintético 12/12 10:00, resposta com ato 10:10, compensação toma 10:10; leitura da tarefa às 10:00 não vê o futuro, modal integral vê. O max é deliberado; lei de ato de fato futuro [nao verificado]. (models.py:5264-5296,4989-4992,4513; tarefa_do_dia.py:419-422; teste test_e4c_f5_4c1_instante_unico.py:327-338). Sonda `n(P.filter(decisoes__ato_em__gt=timezone.now()))`. I23 específico de compensações/SILENCIO > agora+1min em `auditar_invariantes_chamados.py:1125-1139`.

- **2467 — FECHAR como independente, registro técnico E4D.** Módulo já declara constante (models.py:3017), classe reexporta (3148), juiz permanece lendo classe (juizes.py:1617), isenção test_e4c_f5_selo_chamada.py:16,298-300. Zero query; 9 harnesses; dano [nao medido]. Aval registrado opção A na F5 e B na fila E4D (app/docs/RELATO.md:19700); literal específico em CORTES [nao verificado]. Sem consulta de dano a pessoas para refatoração de constante.

- **2507 — FECHAR absorvida; corrida já guardada, grupo segue na dona.** Absorção relê irmãs e escape sob trava (materializacao.py:1210-1268); automático relê texto e disputa sob trava (disputa_emissao.py:1908-1953); validar (validacao.py:769-792), recusar (1062-1085), corrigir (acoes_disputa.py:473-504). Exemplo sintético 12/12 09:00, colaborador gravou texto antes do automático no mesmo instante: automático devolve False e conserva a resposta. Grupo ainda pela coluna (materializacao.py:1337-1347). Dano [nao medido]. Sonda `n([p for p in ps if D.divergencia_ato_x_coluna(p,D.marco_do_estoque())])` com classe A/B e `novo is True` separados. Vigia lê essa função (vigia_ato_x_coluna.py:19-34), arquivo em comum com livro, `vigiar_fio_morto.py:202-216`.

- **2508 — FECHAR absorvida.** Controle de âncora fora: FALTA_DIA às 09:00 de 12/12, âncora responde 19:02 às 09:00:01, duas recusadas da passagem, dependente pendente, zero cobranças, uma trilha `sem_grupo_recuperavel`. Esse é o resultado esperado do controle (test_e4c_f5_a1c_passagem_da_ausencia.py:241-273). Caminho real materializacao.py:1255-1285,1297, chamador descarta lista disputa_emissao.py:1782. Sonda `n([p for p in ps if LogAuditoria.objects.filter(modelo='PerguntaDisputa',objeto_id=p.pk,acao='irma_viva_na_ausencia',valor_depois__motivo='sem_grupo_recuperavel').exists()])`; mede tentativas, não danos (app/core/models.py:359-371). Medida [nao medido].

- **2509 — FECHAR absorvida com fechamento recente confirmado.** Fantasma atualmente sob trava e relido (reconciliador.py:1454-1480); carimbo por espelho ainda fora da trava (models.py:4143-4153; comando manual encerrar_perguntas_com_fato.py:67-70). Dívida exatamente desse comando fechada 01/01 às 08:27 por falta de dano (app/docs/BACKLOG.md:3466). Descarimbo ainda sem ato (models.py:4021-4031), H4 coteja carimbo e último ato por inserção, API veta sob trava (models.py:5227-5250; disputa_emissao.py:1691-1694). Exemplo sintético absorção 12/12 09:00, novo carimbo 09:01, resposta 09:02 aceita pelo H4, conforme teste test_e4c_f5_h4_resposta_apos_absorcao.py:425-440. Estado-alvo zero, registro de 20/11 (BACKLOG:2508). Sonda `n([p for p in ps if (ds:=[d for d in p.decisoes.all() if d.ato in (D.ABSORCAO,D.REABERTURA,D.RECUSA)]) and max(ds,key=lambda d:d.pk).ato==D.ABSORCAO and not D.absorcao_vigente(p)])`; estado de exposição, corrida [nao verificado].

Consultas usam `D=DecisaoPergunta`, `P=PerguntaDisputa.objects...`, `ps` da competência real por `janela_competencia(p.colaborador.empresa,mes,ano)`, incluindo a data do evento entre os limites. `n(ps)=(len({p.colaborador_id for p in ps}),len({(p.colaborador_id,p.data_evento) for p in ps}))`. Campos confirmados em models.py:3048-3060, colaboradores/models.py:323, folha/export.py:51-55. Para 2464, `n([p for p in ps if D.leitura(p).resposta_colab != p.resposta_colab])`, vigia real em vigia_texto_resposta.py:18-24. Executar para `(12,2026)` e `(1,2027)` somente em ambiente autorizado. Valores atuais [nao verificado].

Nenhum destes itens abre obra independente. Corte geral app/docs/CORTES.md:1094 e CLAUDE.md:255-283.

## 01/01 19:07 · sessao 2520cc3f4576 · - · - · origem=Ronald (tmux)

- **2482 CRON-15-SOMBRA-CABE — FECHAR.** Pousada pela dona CRON-NAO-CABE-SOMBRA-87-MIN em 12/12, 17:53. A cópia agenda 00:13, com vizinho 04:25 e duração versionada de 11.986 s. Recorrência pertence à CRON-NAO-CABE-SOMBRA-155-MIN, com duas voltas autorizadas em 30/12. `app/docs/BACKLOG.md:890,894,2481`, `app/config/crons.py:230-249,292-312`, `app/config/crons_duracao.json:91,127`, `app/docs/CORTES.md:4069-4070`. Produção atual [nao verificado].
- **2483 RETRATO-CAI-NO-LINK — JA FAZ.** O código grava o endereço simbólico e resolve a URL na apresentação. O teste existente cobre a lavra no core. O registro de 12/12 confirma oito retratos gravados e nove carimbos da corrente. `app/chamados/services/tarefa_do_dia.py:928,942-962,1198-1226`, `app/folha/tests/test_retrato_destinos_no_core.py:66-92`, `app/docs/RELATO.md:11623`. Produção atual [nao verificado].
- **2485 CRON-15-PRAZO-1412 — FECHAR.** Prazo pousado em 12/12, 14:07, com vencimento em 14/12, 23:59. A marca foi removida da cópia, e o render voltou a recusar agendas incompatíveis. `app/docs/BACKLOG.md:2484,891`, `app/config/crons.py:257-263,302-312`.

A sonda dos crons usa `nome`, `ini`, `dur`, `exit` do placar, campos definidos em `bin/cron_run.sh:3-15`. O modelo de pauta guarda alertas por cron, sem atribuição a colaborador (`app/core/services/crons_quebrados.py:49-81`, `app/pautas/models.py:75-107`). A sonda do retrato pode contar pessoas e dias expostos à condição antiga por `RetratoFolha.linhas`, usando `tarefas_retencao[].enderecos[].rota` iniciado por `chamados:`. A foto é única por empresa e competência, portanto não recupera o incidente histórico (`app/folha/models.py:448-472`, `app/folha/tests/test_retrato_destinos_no_core.py:91-94`).

## 01/01 19:04 · sessao ee94f1ca1074 · PILULA-UMA-MEDIDA · leitura · origem=Code

RESUMO: achado | entram 3 | proximo: medir e fechar o contrato | onde: app/templates/core/_drawer_generico.html:110

Três entradas propostas, itens 2, 4 e 5. A construção depende da medição da sessão. A regra dos 10 colaboradores continua valendo (CLAUDE.md:255-285). Os tetos abaixo são propostas.

**1. Ciência de HE — número de pessoas errado**

- Existe. A pessoa A tem 2 dias pendentes e B tem todos decididos. O botão anuncia 2 dias de 2 colaboradores, embora o ato alcance somente A (app/ponto/services/gestao_he.py:400-404,461-463).
- Autoridade: `itens_sem_decisao`, que consome os dias julgados por `enriquecer`. Botão e confirmação leem o total de pessoas listadas (app/templates/ponto/gestao_he.html:83,347).
- Há outro cuidado: praça, posto, estado e dono recortam a tela, enquanto o POST global leva empresa, competência e busca (app/ponto/views.py:602-604,967-968). A conta certa precisa corresponder ao ato.
- Impacto atual [nao verificado]. Consulta, para cada `empresas_visiveis()` e competência atual e anterior (`ponto/janelas.py:72-85`):
  - `r,_ = he_pendente_lavrado.ler(e,mes,ano)`
  - `v = gestao_he.enriquecer(r,limite=e.limite_decisao_he_min or 0)`
  - `itens = gestao_he.itens_sem_decisao(e,mes,ano,limite=e.limite_decisao_he_min or 0,so_acima=False)`
  - Comparar `v['totais']['colabs']` com `len({i.split(':')[0] for i in itens})`. Contar dias e somar os minutos dos itens. Repetir com os filtros da tela e a busca do POST (app/ponto/services/gestao_he.py:440-463).
- Vizinhos: cabeçalho da lista, PDF e selos cobram o total de pessoas listadas. Preservar esse campo (app/templates/ponto/gestao_he.html:57; app/ponto/views.py:863; app/ponto/tests/test_selo_gestao_he_leitura_individual.py:245,288).
- Entrada (1–6): ato correto no exemplo, testemunha errada, impacto pendente, aviso insuficiente, dependência viva [nao verificado], teto separado de 20 produto/45 teste, uma volta. **Espera medição e peça própria**, pelo caminho `app/ponto/` (CLAUDE.md:163-178,255-285). [nao verificado]

**2. Chip da falta — cor errada**

- Existe. Uma falta aprovada que desconta 720 minutos pode ganhar ícone laranja `#c2410c` e borda `#fdba74`. O juiz entrega `#dc2626`, vermelho (app/templates/colaboradores/partials/_calendario_grade.html:110; app/ponto/services/dia_decidido.py:46-49).
- Autoridade: `dia_decidido.do_dia`. O calendário já entrega `cor_dia`, mas o chip escolhe sua própria cor pelo booleano `ausencia.falta` (app/colaboradores/services/calendario.py:939,982-1002).
- Alcança três apresentações: perfil, Espelho da ficha e diagnóstico em fita (app/templates/colaboradores/detalhe.html:185; partials/painel_colaborador.html:177; partials/_drawer_diagnostico.html:37).
- Pessoas e dias atuais [nao verificado]. Consulta sobre todos os `Colaborador`, incluindo desligados com histórico, nas duas competências da empresa:
  - `ctx = contexto_calendario(c,{'modo':'competencia','mes':mes,'ano':ano})`
  - Contar pessoas e dias com `d['ausencia'] and d['ausencia']['falta'] and d['veredito_dia']==DESCONTADO` em `ctx['dias']` (app/colaboradores/services/calendario.py:404-424,939-1002).
- Vizinhos: o aplicativo já recebe `cor_dia`; o PDF lê a palavra. Existe HTML antigo congelado em teste, inclusive com laranja (app/api/views.py:1544; app/relatorios/pdf_espelho.py:640-643; app/colaboradores/tests/test_calendario_na_gaveta.py:18,45-58).
- Entrada (1–6): juiz já certo, tela erra, impacto pendente, lista insuficiente, juiz vivo concorrente [nao verificado], teto comum abaixo. **Entra condicionada à medida** (CLAUDE.md:255-285).

**3. Apóstrofo — confirmação perdida**

- Existe em cinco pontos. Um nome fictício como D'Ávila interrompe a string JavaScript da confirmação. O envio pode prosseguir sem diálogo; deveria mostrar o nome inteiro e aguardar o Sim (app/templates/colaboradores/editar.html:234,256,263,288; partials/painel_colaborador.html:25).
- Autoridade: nome do cadastro e situação julgada por `esta_desligado`. A função de confirmação já existe (app/colaboradores/services/desligamento.py:29-49; app/templates/core/_dialogo.html:237-255).
- Dado fornecido: 1 ativo com apóstrofo e 0 entre 453 desligados. Outras situações e uso efetivo dos botões [nao verificado]. Três confirmações de edição alcançam o ativo, conforme a permissão (app/templates/colaboradores/editar.html:230-268).
- Consulta: `q=Colaborador.objects.filter(nome__contains="'")`. Contar `q.filter(esta_desligado(filtro=True))` e agrupar `q.exclude(esta_desligado(filtro=True))` por situação (app/colaboradores/services/desligamento.py:29-49).
- Vizinhos: o selo da ficha confere a presença de `hxConfirmSubmit`, sem conferir o diálogo desse nome (app/colaboradores/tests/test_gaveta_da_ficha.py:51). Outros consumidores do texto exato [nao verificado].
- Entrada (1–6): defeito do sistema, 1 ativo conhecido, registrar no DP sem alterar a grafia legítima, dependência viva [nao verificado], eventual teto de 5 produto/35 teste, uma volta. **Vai à lista pela medida disponível**. Cura futura: `escapejs` nos cinco pontos (CLAUDE.md:267-285). [nao verificado]

**4. Foco perdido ao abrir pela célula comum de Postos**

- Existe. Clicar na cidade, abrir a ficha de alguém da equipe e fechar com Esc pode devolver o foco ao corpo da página. Deveria devolvê-lo ao botão do nome do posto (app/templates/colaboradores/partials/_postos_tabela.html:14-23; painel_posto.html:61).
- A origem é `document.activeElement`. A linha clicada não recebe foco antes da abertura (app/templates/core/_drawer_generico.html:18,107-113; app/templates/colaboradores/partials/_gaveta_posto_script.html:26-32).
- Uma tela. Quantidade de pessoas e operadores [nao verificado]. Consulta: contar postos e pessoas retornadas por `gaveta_posto.equipe_com_escala(p)` para cada `Posto.objects.all()`. Contar contas autorizadas com `tem_acao(u,'ver_postos')` e `tem_acao(u,'ver_cadastro')` (app/colaboradores/views.py:713-729,883-913).
- Vizinhos: o teste atual abre pelo botão do nome. O script também serve Gestão de campo e a gaveta é comum às duas cascas (app/colaboradores/tests/test_gaveta_da_ficha.py:83-87; app/templates/core/painel_campo.html:23; app/templates/base.html:406; base_app.html:154).
- Entrada (1–6): defeito, alcance pendente, aviso insuficiente, nenhum juiz envolvido, teto comum. **Entra condicionada à medida** (CLAUDE.md:255-285).

**5. Foco perdido após regravar o posto — x_1 F7 e x_2 fila 7**

- Existe, com outro passo de origem. Mesmo abrindo pelo botão correto, gravar uma alteração, abrir a ficha e aguardar a atualização da tabela pode destruir aquele botão. Ao fechar, sua referência está desconectada (app/templates/colaboradores/partials/_gaveta_posto_script.html:153-174,251-279).
- A origem certa continua sendo o botão do mesmo posto. `refazerTabela` substitui o conteúdo de todas as células, inclusive a que contém esse botão (app/templates/colaboradores/partials/_gaveta_posto_script.html:260-265).
- Uma tela. Pessoas atingidas [nao verificado]. Repetir a consulta do item 4, entre operadores que também possuem `editar_postos` ou `editar_gestao_de_campo` (app/colaboradores/views.py:724-729).
- Vizinhos: o teste de foco atual cobre o caminho sem regravação (app/colaboradores/tests/test_gaveta_da_ficha.py:83-87). A guarda compartilhada também serve Ausências (app/templates/core/_drawer_generico.html:107-113).
- Entrada (1–6): defeito de retorno ao teclado, alcance pendente, aviso insuficiente, nenhum juiz envolvido, teto comum. **Entra junto com o 4, condicionado à medida** (CLAUDE.md:255-285).

**CONTRATO proposto — uma peça, itens 2, 4 e 5**

| Arquivo | Troca | Caso vermelho e defeito a plantar |
|---|---|---|
| app/templates/colaboradores/partials/_calendario_grade.html:110 | Ler `dia.cor_dia` no chip da falta descontada. | Falta descontada vermelha nas três apresentações. Replantar o laranja. |
| app/templates/colaboradores/partials/_gaveta_posto_script.html:26 | Focalizar o botão do nome antes de abrir pela célula comum. | Clicar pela cidade, abrir ficha, fechar e conferir foco. Retirar a chamada de foco. |
| app/templates/colaboradores/partials/_gaveta_posto_script.html:260 | Preservar o botão de origem durante a atualização das células. | Regravar, abrir ficha, aguardar atualização e fechar. Replantar a substituição do botão. |

Testes: `app/colaboradores/tests/test_chip_ausencia_duas_linhas.py` e `test_gaveta_da_ficha.py`. Conferir nome real do posto, X, fundo, Esc e próximo Tab, nas duas cascas. Usar os casos existentes como base (test_gaveta_da_ficha.py:83-87,120; .claude/skills/front-ui/SKILL.md:16-17).

Teto proposto **25 linhas de produto, 100 de teste, uma volta**. RED, mutantes, verificador e suíte antes do pouso (CLAUDE.md:177-178,278-285). Execução [nao verificado]. [nao verificado]

**Separado — HE:** `app/ponto/services/gestao_he.py:395-406` e `app/templates/ponto/gestao_he.html:83,347`. Entregar a conta do gesto, incluindo os filtros efetivamente recebidos pelo POST, preservando os totais da listagem. Plantar novamente a contagem de todas as pessoas. Mão única, com opus final (CLAUDE.md:163-178).

PERGUNTAS DE LEI: 0

## 01/01 18:58 · sessao 130401748e95 · O280 · construtor · origem=Code

RESUMO: achado | proximo: sessão conferir RED, mutante e limite de colunas | onde: app/ponto/tests/test_v3_lavratura_dia.py:140

Patch `x_1_troca.patch` aplicado integralmente na cópia, com os dois hashes de destino conferidos. [nao verificado]

**Decisões**

- D-1. Reutiliza `sobra` com `minimo=1e-6`. `lavratura_dia.py:90`.
- D-2. Conserva a precisão dos valores retornados. `pontualidade.py:73`.
- D-3. Cobra zero exato em 07/01 e 13/01. `test_v3_lavratura_dia.py:145–149`.
- D-4. Cobra atraso zero quando cumprido o previsto e preserva atraso e descoberto de 0,6 segundo no novo caso. `test_v3_lavratura_dia.py:152–157`.

**Ressalvas**

- A linha 140 do teste tem 218 colunas, excedendo o limite de 200. Preservei a troca literal conforme solicitado. [nao verificado]
- A comparação em `sobra` usa sete casas decimais. Assim, 0,96 microssegundo é comparado como 1 microssegundo. `pontualidade.py:73`. Ocorrência em batida real [nao verificado].

**Teto conferido por `git diff --numstat`**

| Volta | Produto | Teste | [nao verificado]
|---|---:|---:|
| Atual contra HEAD | 2/2 | 12/12 |
| Acumulado contra `5617772a98` | 16/20 | 38/45 |

**Mutante:** retirar a chamada a `sobra` em `lavratura_dia.py:90`, restaurando a expressão original. As conferências nas linhas 140 e 149 devem rejeitar o resíduo positivo.

RED, mutante, suíte e igualdade do dinheiro [nao verificado], conforme atribuição à sessão. Diff entregue sem commit. [nao verificado]

## 01/01 18:58 · sessao 9d03efb2fee0 · ENTRADA-LOTE57-0101 · leitura · origem=Code

RESUMO: achado | proximo: nenhuma obra independente; encaminhar NOME-COM-APOSTROFO à PILULA-UMA-MEDIDA | onde: app/templates/colaboradores/partials/painel_colaborador.html:165

A cópia está sem `.git` e sem o arquivo `x_1_linhas.md`. Usei o anexo apresentado no pedido. Identidade do hash [nao verificado]. Nenhuma escrita, suíte ou acesso à produção foi realizado. [nao verificado]

**Critério:** menos de 10 pessoas sem dinheiro exportado errado, saída existente ou juiz em obra impedem abertura independente. Alterar motor v2, exportada, escala ou vínculo exige `!`. CLAUDE.md:193-196,255-283.

### Conferência das 19 linhas

- **2257 — NOME-COM-APOSTROFO:** vivo no código. Um nome fictício `D'Ávila` quebra a expressão JavaScript de Reativar. O envio padrão do formulário segue sem executar a confirmação. Esperado: uma confirmação, zero envios antes do Sim. Navegador [nao verificado]. Desligar já usa `dataset` e confirmação própria. Os outros três botões de editar também interpolam o nome. Impacto [nao medido]. Teto proposto: uma volta, sem alterar escritor. Cruza diretamente a gaveta da PILULA-UMA-MEDIDA. `app/templates/colaboradores/partials/painel_colaborador.html:165`, `app/templates/colaboradores/editar.html:234,256,263,288`, `app/templates/colaboradores/_desligar_form.html:6`, `app/templates/core/_dialogo.html:228-254`, `app/docs/CORTES.md:5030`.
- **2420 — T1:** o juiz já está explicitamente identificado na documentação da função `_linha_da_ordem_viva`. A referência antiga mudou. R1 parcial em 28/11; produção/dias não se aplicam. Resta conferir o glossário na fatia do inventário. `bin/hook_stop_fila1.py:248-266`.
- **2421 — T2:** a porta `retirar_contexto` existe e o encerramento das órfãs tem vigia próprio. C7 homologada em 11/12. Caso histórico 40588, duas perguntas órfãs em 23/11. Estado atual delas [nao verificado]. Resta a explicação no diagrama, sem nova cura. `app/chamados/services/contexto.py:108`, `app/chamados/reconciliador.py:1515`, `app/docs/BACKLOG.md:1719`.
- **2422 — T3:** L-097 corrigida. A guarda ainda zera e colapsa par bloqueado, mas libera feriado elegível. A versão `dc876f5d1` foi reprovada; pouso posterior em 29/11. Medida histórica: nove pessoas, +62,40 h na comp 10; comps 11/12 zero naquele pouso. A explicação documental cabe no inventário; qualquer mudança de cálculo pertence à O280. `app/ponto/motor_calculo_v2.py:1731-1760`, `app/docs/LEIS.md:117`, `app/docs/RELATO-ARQUIVO.md:57312`.
- **2425 — DOCS:** existem três HANDOFFs. O leitor automático produz `HANDOFF-SESSAO.md`, enquanto `HANDOFF.md` contém contrato de API. R1 parcial em 28/11. Consolidar somente a retomada, preservando o contrato de API. Teto sugerido: uma volta documental. Fim de semana já passou; outro impedimento [nao verificado]. `bin/handoff_sessao.sh:4,18`, `app/docs/HANDOFF.md:1`, `app/docs/HANDOFF_SESSAO.md:1`.
- **2426 — GERADOR:** pousado em 06/12, `9a7f3eb14`. Gerador lê etiquetas, frase e lei, produz lista e nascentes e integra publicação ao RELATO. Publicação atual sem AUSENTE [nao verificado]. Sem construtor adicional. `bin/gerar_inventario.py:253-279,638-647`, `bin/relato.sh:174-196`, `app/docs/RELATO.md:7306`.
- **2427 — CPG:** roteiro e consulta preparados em 06/12; resultado do Joern [nao medido]. Os três sítios atuais são `app/ponto/supra_juiz.py:808`, `app/chamados/reconciliador.py:1691`, `app/escala/admin.py:24-36`. Medida de ferramenta, sem dano de produção provado. `app/docs/RELATO.md:7294`.
- **2429 — REMEDE-BECOS:** a sonda de 06/12 abortou por mudança de marcador. Comparativo final [nao verificado]. A dona da divergência de exportação fechou em 23/12, com uma pessoa na comp 11 e zero TXT entregue errado, encaminhada ao DP. `app/docs/RELATO.md:9686`, `app/docs/BACKLOG.md:1568`, `app/folha/export.py:1278`.
- **2433 (1,5):** erro ainda possível. Col145, saldo em 20/07/2026, 0 h de fechamento aprovado fora do universo. Deveria ler o último fechamento válido; valor correto [nao verificado]. Mesma raiz da linha 2440. `app/folha/services/rescisao.py:108-123`.
- **2433 (2):** calendário continua lendo estado do D4 e pintando dias; não encontrei aplicação direta de `_fora` nesse leitor. Col145, depois do desligamento, dia/horário e cor atuais [nao verificado]. O50 fechada em 23/12 com 214 células de quatro pessoas ao DP. `app/colaboradores/services/calendario.py:929-931`, `app/escala/services/leitor_celula.py:49`, `app/docs/BACKLOG.md:1532`.
- **2433 (3):** cadastro antigo pode exibir Efetivado em 06/07/2027. Hoje a porta recusa futuro superior a 90 dias e distingue agendamento. Corrigir a data da pessoa com DP; guarda específica da admissão anterior ao desligamento [nao verificado]. `app/colaboradores/services/desligamento.py:85-90,108-117`.
- **2433 (4):** acesso direto continua devolvendo partial sem casca. Indicador de carregamento existe; ficar preso hoje [nao verificado]. Cabe na UI-RESCISAO-V2, uma volta sugerida, sem dinheiro ou vínculo. `app/folha/urls.py:13`, `app/folha/views_rescisao.py:46-48`, `app/templates/folha/_rescisao_drawer.html:22`.
- **2434 — CENSO:** entregue em 06/12: 87 sítios J, 62 com caminho atual para dinheiro. Em 29/12 restaram 23 lugares de dívida, com destino nominal. Corte ESMERIL-V2-DISPARO suspende os 14 do v2 até a troca. Cruza diretamente O280: `app/ponto/calculador/` e teste do dia da batida. `app/docs/RELATO.md:7444`, `app/ponto/tests/test_contract_no_batida_date.py:409`, `app/docs/CORTES.md:3750-3753`.
- **2440 — UNIVERSO-FM:** vivo. Seleção filtra PK e permite ignorar conta vazia; aprovação grava o lote; rescisão busca o último aprovado/exportado sem universo. Em 06/12: 8 de 475 FM. Dinheiro errado exportado [nao verificado]. Lista DP, sem alterar gravado. `app/ponto/views.py:1286-1342,1391`, `app/ponto/services/fechamento.py:511,1647`, `app/folha/services/rescisao.py:108`.
- **2447 — VÃO:** juiz já nasceu em `app/ponto/turnos.py:393-403`, com limite inclusivo de 21.600 segundos. V2 conserva a cópia em `app/ponto/motor_calculo_v2.py:2838-2839`. Em 04/12: zero vãos exatos em 44.935 pares. Corte V3-PRIMEIRO-BLOCO entrega a unificação ao motor novo; resto espera palavra após revisão ESMERIL. Teto adicional depende do corte; `!` do v2 suspenso. Ronald, autoriza abrir o restante da VÃO após a revisão? `app/docs/TICKETS.md:1206`, `app/docs/CORTES.md:3751-3753,3930-3935`.
- **2453 — ESPINHA:** feita em 29/11, 77 obras, 12 colunas, 25 estados atualizados, MD=JSON. Conferência do artefato original [nao verificado]. `app/docs/BACKLOG.md:2452`.
- **2455 (1) — ESC-12:** falha documentada em 01/11/2026, 08h–12h: 0 em vez de 240 minutos de repouso trabalhado. Ainda existe retorno aos marcos do template na folga. L-086. Cruzamento O280 pelo juiz de pares. `app/ponto/turnos.py:1232-1254`, `app/ponto/tests/test_inventario_escala.py:424-448`, `app/docs/FILA.md:19`.
- **2455 (2) — AUS-03:** vivo na apresentação. Em 10/11/2026 o atestado sobre folga pode trocar o tipo para ausência; esperado folga, zero previsto e abono. Dano financeiro [nao verificado]. L-089. `app/escala/utils.py:1332-1349`, `app/ponto/tests/test_inventario_ausencia.py:68-90`, `app/docs/LEIS.md:123`.
- **2455 (3) — CMP-14:** vivo no cálculo. Demissão 10/12, recorte 11–13/12: uma semana DSR preservada em vez de zero. O ramo comercial considera ausência de faltas suficiente. `!` motor, caso para O280. As três classes juntas já saíram como aviso na peneira de 19/12: 10=13/30, 11=12/32, 12=18/45; separação individual [nao medido]. `app/ponto/motor_calculo_v2.py:3951-3973`, `app/folha/tests/test_inventario_competencia.py:556-581`, `app/docs/BACKLOG.md:2454`, `app/docs/CORTES.md:1094`.
- **2456 — SEÇÃO TESTES:** gerador atual cobre etiquetas da bateria; inventário de toda a suíte [nao verificado]. Base 28/11: 257 mil linhas produto, 412 mil teste, 74 mil instrumento. ESMERIL-PARECER depende da medida; construção espera palavra, conforme corte de 29/12. Ronald, autoriza a fatia de medida da seção TESTES? `bin/gerar_inventario.py:235-279`, `app/docs/BACKLOG.md:2455`, `app/docs/CORTES.md:3751`.
- **2457 — L130:** ainda duplica acordar a célula. `registrar` já acorda, e o chamador repete. Para uma célula alcançada, 2 em vez de 1; triagem 27/11. Dia/horário real e dano [nao medido]. `app/chamados/services/validacao.py:485-496`, `app/chamados/models.py:5388`.
- **2458 — ABSORÇÃO:** ainda carimba e registra ABSORCAO separadamente. Triagem 27/11: `1+2N` eventos; alvo é um despertar por célula do ato. Dia/horário e dano [nao medido]. `app/chamados/services/materializacao.py:1239-1268`, `app/chamados/models.py:5330-5345,5388`.
- **2459 — RETRATAÇÃO:** ramo coletivo ainda registra RETRATACAO e carimba sem decisão conjunta; ramo individual já usa `decisao=`. 2 em vez de 1 no ramo coletivo, conforme triagem 27/11. Mudar exige preservar RETIDA. Dano [nao medido]. `app/chamados/models.py:2573-2581,3975-4008`. Para as três E4C, teto de construção nesta entrada: zero; falta caso real com dano. L-007, `app/docs/LEIS.md:65`.
- **2461 — E4B:** leitura entregue em 15/11: 14 dias da comp 11, 13 atos e uma recusa; zero dinheiro; sete dias pagos nunca aplicados; três fora do universo. COMPETENCIA-PAGA encerrou sem pouso em 21/12. Existe hoje K10 e guarda no comando, mas aplicação pendente [nao verificado]. Cruza o juiz do vigia `app/chamados/services/vigia_fio.py:524`, também lido por `app/chamados/management/commands/vigiar_fio_morto.py:194`. Ronald, autoriza substituir a espera do pouso por nova leitura do K10? `app/docs/RELATO.md:4454`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:365-400`.

### Consultas somente leitura para 12/2026 e 01/2027

Contar pares distintos `(colaborador_id, data)` e pessoas distintas nesses pares. Para competência, usar `janela_fechamento(mes,ano,empresa)` e limitar janeiro ao observado em 01/01. `app/ponto/janelas.py:66`. Todas as medidas abaixo permanecem [nao medido].

- **2257:** `Colaborador.objects.filter(nome__contains="'").count()`. Para reativações por mês civil: `HistoricoVinculo.objects.filter(colaborador__nome__contains="'",motivo="reativacao",data__year=ano,data__month=mes).values_list("colaborador_id","data").distinct()`. Conta atos registrados com o nome atual; confirmação efetivamente exibida [nao verificado]. `app/colaboradores/models.py:322,572-581`, `app/colaboradores/services/desligamento.py:357-365`.
- **2421:** `PerguntaDisputa.objects.filter(pk__in=orfas_pela_lampada_sem_evento(agora),data_evento__range=(ini,fim)).values_list("colaborador_id","data_evento").distinct()`. Mede a classe atual, não reconstrói novembro. `app/chamados/reconciliador.py:1515`, `app/chamados/models.py:3051-3061`.
- **2422/2447:** chamar `autoridade_do_periodo(c,ini,fim).resultado`, contar dias de `dias_sem_previsto_fora_da_janela` e comparar pares da mesma jornada pelo `vao_da_jornada`. Classificação exata da reprovada 6x1 sem a sonda original [nao verificado]. `app/ponto/services/espelho.py:1057`, `app/ponto/motor_calculo_v2.py:1760`, `app/ponto/turnos.py:393`.
- **2429:** comparar `prontidao(f)` e `classificar_export(empresa,mes,ano)` de cada fechamento. Filtro exato das seis classes da sonda original [nao verificado]. `app/folha/export.py:960,1278`.
- **2433 (1,5)/2440:** `F=FechamentoMensal.objects.filter(mes=mes,ano=ano,status__in=("aprovado","exportado")).exclude(colaborador_id__in=universo_da_competencia(mes,ano).values("pk"))`. Pessoas: `F.values("colaborador_id").distinct().count()`. Dias lavrados: `DiaPago.objects.filter(mes=mes,ano=ano,tipo="dia",versao="motor",colaborador_id__in=F.values("colaborador_id")).values_list("colaborador_id","data").distinct()`. `app/ponto/models.py:320-328,403-415`, `app/ponto/services/fechamento.py:511`.
- **2433 (2):** `CelulaDia.objects.filter(data__range=(ini,fim),colaborador__situacao="desligado",data__gt=F("colaborador__data_demissao")).values_list("colaborador_id","data")`. Confirmar pintura pelo `contexto_calendario`. `app/escala/models.py:1978-1985`, `app/colaboradores/services/calendario.py:404`.
- **2433 (3):** `Colaborador.objects.filter(situacao="desligado",data_demissao__gt=hoje).values_list("pk","data_demissao")`. Contar por data cadastrada; incluir futuro além de janeiro separadamente. `app/colaboradores/models.py:322-327`.
- **2455 (1):** candidatos `CelulaDia.objects.filter(trabalha=False,data__range=(ini,fim))`; confrontar pares fechados e minutos da função `autoridade_do_periodo(c,d,d)`. Filtro exato de absorção indevida pela pausa [nao verificado]. `app/escala/models.py:1982-1985`, `app/ponto/services/espelho.py:1057`.
- **2455 (2):** mesmas células de folga, selecionar aquelas cuja `cobertura_ausencia_periodo(c,d,d,para="folha").get(d)` tem `tipo=="atestado"` e conferir a grade. `app/ponto/turnos.py:3001`, `app/ponto/models.py:753-764`.
- **2455 (3):** selecionar desligados com data de demissão anterior ao fim da janela; executar `autoridade_do_periodo(c,max(ini,c.data_demissao+timedelta(days=1)),fim).resultado`, contar recortes com `semanas_dsr_ok` ou `semanas_dsr_perdido` não zero. `app/colaboradores/models.py:327`, `app/ponto/services/espelho.py:1057`.
- **2457–2459:** `DecisaoPergunta.objects.filter(pergunta__data_evento__range=(ini,fim),ato=ato).values_list("pergunta__colaborador_id","pergunta__data_evento").distinct()`. Usar reabertura com `ato_motivo__startswith="L-130:"`, absorcao e retratacao, respectivamente. Conta casos candidatos; eventos históricos duplicados não são recuperáveis integralmente, pois a fila tem retenção de sete dias e não guarda a origem do ato. `app/chamados/models.py:4886-4907`, `app/escala/models.py:2145-2170`, `app/chamados/reconciliador.py:1543,1740`.
- **2461:** `censo_alcance(agora=agora,competencia=(mes,ano),limite=10**9)`; contar os pares nas posições 1 e 2 de `alcance_dias`, conferir `alcance_dias_omitidos==0`. Aplicação permanece vedada nesta leitura. `app/chamados/services/vigia_fio.py:524,633,716`.
- **2420,2425–2427,2433(4),2434,2453,2456:** são documentação, instrumento, censo estático ou navegação. Dias e horários de ocorrência em produção [nao verificado].

### Fecho

| BACKLOG do anexo | Item | Saída | Motivo | Arquivo:linha |
|---|---|---|---|---|
| 2257 | Apóstrofo | FATIA DE PILULA-UMA-MEDIDA | Confirmação quebrada na ficha já guardada | app/docs/CORTES.md:5030 |
| 2420 | T1 | JA FAZ | Autoridade explicitada na função | bin/hook_stop_fila1.py:248 |
| 2421 | T2 | FATIA DE INVENTARIO-PELA-REGRA | Resta ligação documental | app/chamados/services/contexto.py:108 |
| 2422 | T3 | FATIA DE INVENTARIO-PELA-REGRA | Resta documentar guarda e reprovação | app/docs/LEIS.md:117 |
| 2425 | DOCS | FATIA DE INVENTARIO-PELA-REGRA | Retomada documental pendente | bin/handoff_sessao.sh:18 |
| 2426 | Gerador | JA FAZ | Pousado em dezembro | app/docs/RELATO.md:7306 |
| 2427 | CPG | FECHAR | Medida sem benefício demonstrado | app/docs/RELATO.md:7294 |
| 2429 | Becos | LISTA AO DP | Dona fechou com uma pessoa | app/docs/BACKLOG.md:1568 |
| 2433 | 1 | LISTA AO DP | Mesma classe do FM irregular | app/folha/services/rescisao.py:108 |
| 2433 | 2 | LISTA AO DP | O50 encaminhou passivo | app/docs/BACKLOG.md:1532 |
| 2433 | 3 | LISTA AO DP | Porta recusa data futura absurda | app/colaboradores/services/desligamento.py:85 |
| 2433 | 4 | FATIA DE UI-RESCISAO-V2 | Gaveta direta ainda entrega partial | app/folha/views_rescisao.py:46 |
| 2433 | 5 | LISTA AO DP | Mesma causa do item 1 | app/folha/services/rescisao.py:108 |
| 2434 | Censo | JA FAZ | Censo entregue, saldo destinado | app/docs/RELATO.md:7444 |
| 2440 | FM | LISTA AO DP | Oito pessoas, dano exportado não provado | app/docs/BACKLOG.md:2439 |
| 2447 | Vão | ESPERA PALAVRA | Juiz nasceu, restante condicionado | app/docs/CORTES.md:3751 |
| 2453 | Espinha | FECHAR | Entrega registrada | app/docs/BACKLOG.md:2452 |
| 2455 | 1 | LISTA AO DP | Peneira decidiu aviso | app/docs/BACKLOG.md:2454 |
| 2455 | 2 | LISTA AO DP | Peneira decidiu aviso | app/docs/BACKLOG.md:2454 |
| 2455 | 3 | LISTA AO DP | Peneira decidiu aviso; motor exige aval | CLAUDE.md:193 |
| 2456 | Testes | ESPERA PALAVRA | Revisão ESMERIL condicionada | app/docs/CORTES.md:3751 |
| 2457 | L130 | FECHAR | Duplicação sem dano real medido | app/chamados/services/validacao.py:496 |
| 2458 | Absorção | FECHAR | Dano real não provado | app/chamados/services/materializacao.py:1265 |
| 2459 | Retratação | FECHAR | Dano real não provado | app/chamados/models.py:2573 |
| 2461 | E4B | ESPERA PALAVRA | Condição de aplicação não cumprida | app/docs/RELATO.md:4454 |

**Nenhuma OBRA independente abre.** O achado novo cruza a ficha guardada da PILULA-UMA-MEDIDA. Os demais recebem saída existente, fatia, fechamento ou espera. Não há pedido de construtor independente a emitir. CLAUDE.md:269-283, app/docs/CORTES.md:5030.

## 01/01 18:57 · sessao fb59bf31c053 · AEJ-GERADOR · leitura · origem=Code

RESUMO: mesma classe sim | opcao (a) aguenta | onde: app/ponto/livro_marcacao.py:27-70

**1. Mesma classe**

- Sim. A leitura anterior encontrou consumo concorrente: “Ambas gastam a marca e retornam sem INSERT” (x_2_leitura_anterior.md:7).
- O acerto encontrou outra forma de perder linha: “duas confirmações de A, duas cobertas, duas linhas. Precisava de três” (x_1_leitura_do_acerto.md:8).
- Nas duas leituras, B1–B3 tratam de toque sem linha e B4 trata de alteração da hora da batida. Mesmas classes de bloqueio (x_1_leitura_do_acerto.md:5-15, x_2_leitura_anterior.md:5-10).

**2. A opção (a)**

- **a)** As duas APIs registram antes das recusas. O navegador pode fazer o mesmo diretamente por `registra_toque` (app/api/views.py:423-443, app/api/views_core.py:401-421, app/ponto/views.py:274).
- Atenção ao onboarding: existe um redirecionamento anterior ao livro. Uma página aberta antes do reset de onboarding pode produzir esse caso. Para cumprir literalmente todo POST identificado, a gravação precisa anteceder esse redirecionamento (app/ponto/views.py:265-274, app/core/credenciais.py:256-257).
- Permanecem as falhas de INSERT já contempladas pelo teste. O contrato completo da parte 3 está [nao verificado] (app/ponto/tests/test_livro_da_marcacao.py:255-274).
- **b)** Não. O formulário de confirmação envia `tipo` e `confirmar`, sem hora do aparelho. Hora vazia produz `None` e fica fora das duas restrições de unicidade (app/templates/ponto/triagem/turno_confirmar.html:8-13, app/api/hora_do_aparelho.py:107-109, app/ponto/models.py:131-136).
- Um POST que trouxesse hora preenchida poderia conflitar. Para garantir todo POST do formulário, basta gravar hora do aparelho vazia nessa porta (app/ponto/livro_marcacao.py:34-41).
- **c)** Sim. `registra_toque` devolve a duração depois da saída do `atomic`, incluindo o commit e a recuperação de falha. O desconto chega à hora da batida (app/ponto/livro_marcacao.py:29-43, app/ponto/services/triagem_batida.py:645,721-732).
- **d)** Marcar a confirmação com `nav_conf` (8 caracteres). Na contagem, juntar a confirmação de Entrada quando a linha imediatamente anterior de Entrada do mesmo colaborador, no navegador, for pedido de até cinco minutos. Ordenar por chegada e PK, alcançando também o dia anterior (proposta sobre app/ponto/livro_marcacao.py:86-127).
- Essa regra pode juntar confirmação à página errada, a uma entrada que nunca pediu confirmação ou errar após recuo do relógio. O formulário carece de identificador do pedido (app/templates/ponto/triagem/turno_confirmar.html:8-13).
- O erro fica nos números do vigia. Todas as linhas continuam disponíveis, inclusive para verificar batida sem toque (app/ponto/livro_marcacao.py:99-126).
- **e)** A trava da batida, a recuperação de foto/GPS e a resposta permanecem pelos caminhos atuais. A imutabilidade do livro continua protegida pela migration (app/ponto/services/triagem_batida.py:509-529,681-741, app/ponto/migrations/0084_livro_da_marcacao.py:38-54). Provas executadas da opção (a) [nao verificado].

**3. Tamanho**

- Peça guardada, pela soma das adições do anexo: **227/240 produto e 370/370 teste**, incluindo migration (x_1_leitura_do_acerto.md, seção Demais conferências). Numstat contra o pai [nao verificado]. [nao verificado]
- Estimativa da opção (a): **205–210/240 produto**, retirando aproximadamente 31 linhas do passe e acrescentando 9–14 para a contagem e a chamada (app/ponto/livro_marcacao.py:11-70,86-127, app/ponto/views.py:274,347).
- **365–370/370 teste**, substituindo o bloco de 28 linhas por provas menores de gravação e contagem. Tamanho final [nao verificado] (app/ponto/tests/test_livro_da_marcacao.py:197-224).
- Somem as provas específicas de passe quebrado, relógio monotônico e consumo concorrente do passe. Duas confirmações em curso continuam merecendo conferência das linhas gravadas (app/ponto/tests/test_livro_da_marcacao.py:202-221).
- Origem, dois pedidos, pedidos juntos, limite de cinco minutos, pedido velho e pedido sem linha passam à prova de contagem. Batida anterior continua na prova de resposta (app/ponto/tests/test_livro_da_marcacao.py:200-223).

**4. Saída mais simples**

Gravar todas as confirmações com a marca em `porta` e deixar a junção para o contrato da parte 2. O próprio aval reserva a decisão de qual linha ganha número para essa parte. Ronald pode decidir isso antes de autorizar outra volta (x_3_aval.txt:5,8).

## 01/01 18:53 · sessao 7702b515a5c1 · AEJ-GERADOR · verificador · origem=Code

RESUMO: bloqueia 4 | fila 9 | proximo: guardar com AVISO | onde: app/ponto/livro_marcacao.py:52

### Bloqueios por leitura do código

1. **B1 — Fechou em sequência, falha com concorrência.** A às 18:50 e B às 18:56 deixam a marca zerada. Confirmar A às 18:57 grava a terceira linha. `app/ponto/livro_marcacao.py:52-69`.
   - Produtor: duas abas do formulário de entrada. A e B carregam simultaneamente a sessão sem marca, às 18:50:00 e 18:50:01. Cada pedido cria seu passe. `app/templates/ponto/triagem/apto.html:86-103`.
   - A responde, sua confirmação às 18:50:06 consome o primeiro passe. B termina e grava a segunda marca na sessão. A mesma página A confirma novamente às 18:50:12 e consome o passe de B.
   - Saldo: dois pedidos, duas confirmações de A, duas cobertas, duas linhas. Precisava de três. Reprodução concorrente [nao verificado]. `app/ponto/livro_marcacao.py:52-67`.
2. **B2 — O DELETE único fechou. A falha concorrente ainda deixa toque sem linha.** Pedido às 18:50. Confirmação A às 18:51:00 falha ao apagar e grava linha. Confirmação B às 18:51:06, com a sessão já carregada, consome o passe sobrevivente. `app/ponto/livro_marcacao.py:61-70`.
   - Produtor: botão “Sim, registrar entrada”. Um pedido, duas confirmações, uma coberta, duas linhas. A contagem total bate, mas a linha de B falta e a de A sobra. A regra exige a linha da segunda confirmação. `app/templates/ponto/triagem/turno_confirmar.html:8-17`, `x_4_aval.txt:5`. Reprodução [nao verificado].
3. **B3 — Fechou durante a mesma inicialização da máquina.** O relógio monotônico é compartilhado pelos processos Linux no mesmo host. A reinicialização muda sua origem. `app/Dockerfile:1`, `app/ponto/livro_marcacao.py:29,63`.
   - Produtor: a página de confirmação mantida aberta. Pedido às 18:50, monotônico 3600; máquina reinicia às 19:00; confirmação às 20:01, monotônico 3660. A idade calculada é 60 segundos.
   - Se o passe permanecer no banco, a confirmação vencida fica sem linha. O DELETE sequer consulta `expire_date`. `app/ponto/livro_marcacao.py:56,63-68`. Reprodução [nao verificado].
4. **B4 — Fechou na falha do passe, mas resta uma brecha na hora gravada.** A duração do DELETE bem-sucedido é calculada antes da saída do `atomic`. `app/ponto/livro_marcacao.py:65-68`.
   - Produtor: confirmação de entrada com turno aberto desde 16:50. Pedido às 18:50, confirmação às 18:51. Se o segundo artificial da prova 3b decorrer no commit do DELETE, a batida sai às 18:51:01 em vez de 18:51:00. `app/ponto/services/triagem_batida.py:645,721`, `app/ponto/registro_batida.py:230-232`. Essa variante da prova [nao verificado].

### Demais conferências

- Dois DELETEs concorrentes bem-sucedidos sobre o mesmo passe só conseguem apagar uma linha no total. `app/config/settings/saas.py:83-92`, `app/ponto/livro_marcacao.py:65-69`.
- INSERT que levanta exceção deixa `gravado=None` e impede criar o passe. `app/ponto/livro_marcacao.py:29-56`.
- O passe inclui o colaborador, mas carece de identificador da sessão e da página. Seu conteúdo vazio impede autenticação Django normal. `app/ponto/livro_marcacao.py:46-56`.
- O primeiro pedido sequencial cobre uma confirmação. Pedidos posteriores zeram a marca, produzindo possíveis linhas extras permitidas. `app/ponto/livro_marcacao.py:52-64`.
- Falhas isoladas do banco são capturadas depois do rollback do `atomic`. A duração da tentativa fracassada entra na compensação. `app/core/observ.py:85-91`, `app/ponto/livro_marcacao.py:65-70`.
- `guarda_pedido` roda no ramo que devolve a pergunta, sem gravar batida naquela requisição. `app/ponto/views.py:340-355`.
- APIs preservadas pelo acerto. As recusas, corpo malfeito, repetição, hora e falha do INSERT passaram nas provas fornecidas. `app/api/views_core.py:395-438`, `app/api/views.py:417-460`, `x_5_placar.txt:1-6`.
- Imutabilidade aprovada, inclusive TRUNCATE. As sete baterias passaram e os 43 defeitos plantados foram apanhados. `app/ponto/migrations/0084_livro_da_marcacao.py:5-8,40-46`, `x_5_placar.txt:1-50`.
- C1 ganhou somente `context` e `datetime`. Conservou a conferência de `_sse_pendente`. `app/ponto/tests/test_dia_batida_c1.py:107-115`.
- Teto da peça inteira, pela soma das adições do anexo, **227/240 produto e 370/370 teste**. Numstat direto contra o pai [nao verificado]. [nao verificado]
- Pelos arquivos da peça, o Proibido estrutural foi respeitado. O vigia permanece para a subida seguinte. `x_4_aval.txt:12-16`.

### Fila

1. Limpeza física dos passes expirados e contagem geral de sessões abertas [nao verificado]. A invalidação existente percorre os passes, mas os ignora por ausência de `_auth_user_id`. `app/core/views.py:34-47`.
2. **SSE aceita o passe vazio como sessão válida.** Sua validação exige apenas dicionário decodificável e validade temporal. Alcance em produção [nao verificado]. `app/sse_server.py:35-60`.
3. `ignore_conflicts` pode devolver marca sem INSERT novo. Produtor dessa combinação no formulário atual [nao verificado]. `app/ponto/livro_marcacao.py:34-42`.
4. Passe acrescentou consultas. Faltou medida atual dos 20 ms e das consultas no navegador. `app/ponto/tests/test_livro_da_marcacao.py:306-318`.
5. O teste do livro trocou a falha de `SessionStore.save` pela falha de `_passe` e mudou a expectativa `E,S,E` para `E,S`. A prova temporal injeta demora antes do commit. `app/ponto/tests/test_livro_da_marcacao.py:195,218,236-253`.
6. Rollback externo e falha persistente da sessão [nao verificado]. `app/ponto/livro_marcacao.py:40-42,54-56`.
7. Transição entre versões e reversão da migration [nao verificado]. `app/ponto/migrations/0084_livro_da_marcacao.py:48-54`.
8. Vigia pode associar várias batidas ao mesmo toque. `app/ponto/livro_marcacao.py:99-105`.
9. Campo da hora aceita texto arbitrário. Presença de dado pessoal nesse campo [nao verificado]. `app/ponto/livro_marcacao.py:34-38`.

## 01/01 18:48 · sessao e0c615ab80c3 · ENTRADA-LOTE56-0101 · leitura · origem=Code

RESUMO: achado | proximo: nenhuma, medir os saldos e aguardar as palavras pendentes | onde: CLAUDE.md:255-283

O anexo foi lido pela transcrição do pedido. `x_1_linhas.md` e `.git` estão ausentes na cópia. Identidade do commit [nao verificado]. As 18 linhas foram localizadas em `app/docs/BACKLOG.md:2372-2414`.

A entrada exige causa medida, pelo menos 10 pessoas ou dinheiro errado exportado, saída existente examinada e teto escrito. `CLAUDE.md:261-280`. Todas as medidas abaixo são históricas, salvo indicação expressa. Nenhuma sonda foi executada em produção.

## Leitura dos itens

- **2372 — CODEX-PUXA-PAR-E-RED-E4D.** Absorvida em 18/12. E4D pousou em 29/11; a PAR encerrou sem pouso em 17/12. A reabertura já confere disputa e quantidade sob trava. Os 46 são casos de teste, impacto humano [nao medido]. Erro numérico atual [nao verificado]. Cruzamento histórico `app/api/views.py`, ESMERIL e livro. Teto 0. `app/docs/BACKLOG.md:850,2372,2205`; `app/chamados/views.py:1643-1660`.
- **2376 — RAMO2-B.** Pousada 05/12. Caso do teste, col1010, 05/11 17:58–06/11 06:26: 748 minutos trabalhados, base HE 720, HE 0, conforme L-097 emendada. Antes perdia 26,2 minutos. Apply, reversão e frota [nao verificado]. Teto 0 para nova obra. `app/ponto/tests/test_ramo2b_turno_que_cruza.py:113-122`; `app/ponto/motor_calculo_v2.py:1986-2065`; `app/docs/LEIS.md:117`.
- **2377 — PAUSA-INTERNA-NO-PARTIDO.** Defeito possível permanece. Exemplo sintético 02/12, 08–16, pausa julgada 12–12:30: 480 contra 450 minutos pela L-032. Sonda de 26/11 encontrou zero usuários desse motor. Fechar entrada independente. Se reaparecer, bateria O280, ! para v2. Corte literal específico em CORTES [nao verificado]. `app/ponto/motor_calculo_v2.py:3349-3387`; `app/docs/LEIS.md:82`; `app/docs/BACKLOG.md:2377`.
- **2379(2) — comentário do cron.** Ainda falso, deslocado para o motor:1319. O cron agora publica sinais, sem retratação automática. Em 01/01 às 06:26, horário programado, um candidato elegível gera sinal; minutos alterados pela correção textual = 0. Execução [nao verificado]. ESPERA ! para uma edição documental. `app/config/crons.py:682`; `app/ponto/management/commands/detectar_par_relampago.py:126-129`; `CLAUDE.md:123`.
- **2379(3) — trava da Empresa.** Existe, atualmente em `export.py:662-680`. O POST atômico toma a trava antes da apuração em memória. Em 26/11, emp2, aproximadamente 83 segundos; horário e pessoas efetivamente bloqueadas [nao medido]. A serialização é deliberada; dano adicional [nao verificado]. Fechar, teto 0. `app/folha/views.py:169-170,218-263`.
- **2379(4) — reapresentação.** Em exemplo sintético 02/12, E 07:00 e S 07:02 retratadas, reapresentar isoladamente permite zero pares entre essas duas marcas; juntas permitem um. A projeção crua já reapresenta ambas, enquanto a revisão histórica decide uma por vez. Dano em produção [nao medido]. Fechar; eventual cura cruza livro, `app/ponto/views.py:3570`. `app/ponto/turnos.py:1993-2012,3262-3275,3313-3326`; `app/ponto/services/par_relampago_na_lista.py:350-367`.
- **2381 — feriado com escala incerta.** Superada também na apuração. Testes de 02/11, 07–11, LIMBO/A2/A8, esperam 4h de dobra quando o ciclo permite. Os 75 dias, 42 pessoas e 533,95h da comp11 são históricos. Cadastro continua pela lista do admin, L-099. Teto 0. `app/ponto/calculador/regras.py:390-396,444-469`; `app/ponto/tests/test_feriado_um_juiz_porta.py:99-124`; `app/docs/LEIS.md:120,124`.
- **2383 — FERIADO-L097-MOTOR.** Pousada. Exemplo 6x1 em 02/11, 07–11: 4h HE100-feriado; folga comum sem autorização permanece pendente. Em 10/2026, nove pessoas ganharam 62,40h. Frota posterior incompleta. A sequência de cadastro/exclusão de 09 e 10/11 consta da linha; relavra automática do passado [nao verificado]. Teto 0. `app/ponto/motor_calculo_v2.py:1680-1758`; `app/ponto/tests/test_feriado_um_juiz_porta.py:602-645`; `app/docs/BACKLOG.md:2383`.
- **2384 — feriado herdado D+1.** O teste atual perdeu o expectedFailure. Dia 01/11 18–22, dia 02/11 03–07, vão de cinco horas: zero HE100-feriado e duas pendências de 240 minutos. Regra antiga da exceção caiu em 06/12. Execução [nao verificado], impacto [nao medido]. Teto 0. `app/ponto/tests/test_feriado_um_juiz_porta.py:1215-1275`; `app/ponto/motor_calculo_v2.py:2802-2865`; `app/docs/PROMPTS.md:3579`.
- **2392 — ESPELHO-ONLINE.** Fechada, corte permanente de 03/12. A apuração pode mudar e a Pauta DP recebe pago/devido; em 22/12 o corte acrescentou a regravação das competências elegíveis no pouso. Caso individual atual com horário [nao verificado]. Teto 0. `app/docs/CORTES.md:1020,1522-1528`; `app/ponto/services/fechamento.py:619-630`.
- **2397 — pai fechado com disputa viva.** Registro de 27/11 continua sem vez, embora a dona E2 tenha encerrado em 24/12. C7 e seu signal existem. Caso 33381, disputa 7269, quatro perguntas vivas em 21/10; horário [nao verificado]. Histórico 145, dos quais 34 após E2. Erro atual [nao verificado]. Juiz comum C6/C7, `app/core/juizes.py:302-315`. Teto [nao verificado]. **Ronald, autoriza reabrir a investigação após medir e separar fechamento indevido de pergunta renascida?** `app/docs/BACKLOG.md:2397,856`; `app/chamados/models.py:2165-2195`; `app/chamados/signals.py:23-54`; `app/docs/PROMPTS.md:3178`. Corte específico em CORTES [nao verificado].
- **2399 — limite Comercial.** Ainda usa marcos ou 480 em ramo sem pré-assinalação. Exemplo sintético 02/12, escala 07–19, duas pausas de 85 minutos gozadas, saída autorizada 19:30: líquido 580, teto 635 produz zero HE, teto previsto 550 produz 30 HE. Execução [nao verificado]. O 0/5314 mede ausência de previsto; impacto do erro [nao medido]. Destino O280, carga diária/HE, teto da dona. V2 exige !. `app/ponto/motor_calculo_v2.py:3862-3906`; `app/escala/utils.py:2428-2490`; `app/docs/CORTES.md:3934`.
- **2400(1) — porta do desligado.** Pousada. Criar/abrir recusam desligado, reabertura humana pede motivo, cascata encerra pergunta estrangeira vinculada; S89 informativo. Registro de 24/12: zero vivos novos em 409 de controle. Exemplo individual com horário [nao verificado]. Juiz comum com livro e ESMERIL em `app/api/views.py:132,428` e `app/api/views_core.py:180,406`. Teto 0. `app/docs/BACKLOG.md:749`; `app/chamados/models.py:1000,1164,1444,3769`; `app/colaboradores/services/desligamento.py:229-338`.
- **2400(2) — passivo.** 437 chamados/259 pessoas em 27/11; 48/10 em 18/12. Reversão arquivada sem prova em 18/12, retorno condicionado a caso real. Apply continua recusado. Saldo e horário atuais [nao verificado]. Teto 0. `app/docs/BACKLOG.md:2084,2400`; `app/chamados/management/commands/reparar_passivo_desligamento.py:16-57`; `app/docs/PROMPTS.md:3994`.
- **2401 — herança do vão.** Pousada em 04/12. Fixture de 20/11 22h–21/11 06h e 21/11 11–19: 960/0 está certo sem entrada nova provada; troca de vínculo separa. O caso histórico de 8h por dono tem horários e condição de vínculo [nao verificado]. Sua unificação pertence à fatia 13 da O280, que já recebeu o juiz de seis horas na fatia 2. `app/ponto/tests/test_ramo2_heranca_vao.py:338-395`; `app/docs/CORTES.md:3930-3934`; `app/docs/BACKLOG.md:2446`.
- **2401(a)/(c) — cobertura semanal e borda de feriado.** A regra semanal tem ramo no motor, mas o DIFF da cobertura contado uma vez [nao verificado]. O achado de feriado foi destinado à FERIADO-POR-POSTO; cinco pessoas citadas, incluindo duas em 20/11, minutos [nao medido]. Sem novo ! ou volta independente. `app/ponto/motor_calculo_v2.py:3583-3624`; `app/docs/BACKLOG.md:2401,2157`.
- **2404 K1 — intra em feriado.** Ainda há expectedFailure: 02/11, 10–14 e 14:30–18:20, 470 minutos HE100 e zero intra contra 440+30. O motor Partido percorre `periodos`, deixando FT fora dessa apuração. Impacto [nao medido]. Caso para O280; v2 espera corte próprio. **Ronald, autoriza uma volta no v2 exclusivamente para a intra da folga-feriado no Partido?** `app/ponto/tests/test_feriado_um_juiz_porta.py:386-400`; `app/ponto/motor_calculo_v2.py:3432-3476`; `app/docs/CORTES.md:3701,3934`.
- **2404 G — L-097.** O bloqueio já recebeu a cura da 2383. Exemplo 02/11 07–11: 240 minutos de feriado quando elegível, com a certeza escolhendo a rubrica. Teto 0. `app/ponto/motor_calculo_v2.py:1680-1758`; `app/ponto/calculador/regras.py:444-469`.
- **2407 — ESC12.** Ainda existe fallback de pausa do template. Caso antigo 01/11 08–12, zero contra 240 minutos. Versão atual pode resolver pela marca posterior; execução [nao verificado]. Comp11: 3 pessoas/dias; comp12: 1/1. Lista ao DP, conforme peneira de 19/12. Teto 0. `app/docs/FILA.md:19`; `app/ponto/turnos.py:1105-1188,1232-1241,1417-1435`; `app/docs/BACKLOG.md:2407`.
- **2409 — sem saída, cadastro.** 18 dias/9 pessoas; 14 dos 17 classificados eram cadastro, sendo 11 previstos indefinidos e três parciais sem período. A porta oferece ajuste de escala, agenda ou ausência. S3 de 27/11 registrou 11 CADASTRO e sete ESTRUTURA. Horários [nao verificado]. Lista, teto 0. `app/docs/BACKLOG.md:2409`; `app/folha/portas_retencao.py:17-32,53-58`.
- **2409 — demais causas.** Cobrança indevida: sete dias/4 pessoas/5 chamados, E4B pousada. Fio ninguém: 21/12, Classe D fechada. Dois FURO_PARCIAL absorvidos pela F8, no ar. Férias com batida possui porta desde 29/11. Discordante: 12 dias/9 pessoas/1 chamado com porta, produção. Horários e saldo atual [nao verificado]. Teto 0. `app/chamados/reconciliador.py:618`; `app/docs/BACKLOG.md:2410,2530,2560`; `app/folha/portas_retencao.py:46-51`.
- **2411 — sem ação.** Absorvida em 18/12 pela E4C-F5-82-FALTA, pousada. S4 de 27/11 registrou 38 chamados, 99 pares, dez pessoas. Cartão e ação hoje consultam o juiz. Cruzou `app/api/views.py`, livro/ESMERIL. Saldo e horas [nao verificado]. Teto 0. `app/docs/BACKLOG.md:2261,2411`; `app/docs/RELATO-ARQUIVO.md:56865`; `app/chamados/services/acoes_chamado.py:482-515`.
- **2413 — sem porta.** Oito disputas/oito pessoas em novembro. A dona continua esperando palavra em 01/01, teto proposto de duas voltas. Disputa 7205, cinco perguntas, regen 24/11 15:05; saldo atual [nao verificado]. Caderno de 20/11 exige censo e aval próprio, sem prazo fixo. Juízes comuns `app/core/juizes.py:302-315`, `app/api/views.py:2499-2509`. **Ronald, autoriza reavaliar cada pergunta aberta após regeneração pelo mesmo C6, depois do censo?** `app/docs/CORTES.md:978-983`; `app/docs/BACKLOG.md:2173,2413`.
- **2414 — só desligado.** Absorvida em 18/12 pela 2400. Os 31 são fotografia, não recusas históricas. Porta de desligamento pousada. Horário e saldo [nao verificado]. Teto 0; cruzamentos da 2400. `app/docs/BACKLOG.md:2414,749`.

## Consultas de leitura — 12/2026 e 01/2027

Para todas as sondas, repetir `(m,y)` em `[(12,2026),(1,2027)]`, com `i,f=janela_fechamento(m,y,empresa)`. Contar o conjunto `X` de `(colaborador_id,data)` por `len({cid for cid,d in X}),len(X)`. Pessoas sem dia ficam em contador próprio. Competência pela L-090, `app/ponto/janelas.py:66`; `app/docs/LEIS.md:125`.

- **Motor (2376, 2377, 2381, 2383, 2384, 2399, 2401, 2404).** Para `c in universo_da_competencia(m,y)`, obter `a=autoridade_do_periodo(c,i,f,competencia=(y,m))`, `r=a.resultado`, `P=r.periodos+r.periodos_ft`, `d(p)=r.dia_da_jornada[id(p)]`. Campos gravados conferidos em `DiaPago`, `ano,mes,data,colaborador,versao,tipo` e rubricas. `app/ponto/services/fechamento.py:511`; `app/ponto/services/espelho.py:1057`; `app/ponto/models.py:317-352`.
- **2376/2377.** Selecionar pares com cauda e `minutos_base_da_he` definido, comparar trabalho integral e base HE separadamente. Para Partido, `isinstance(get_motor_cct(c,d(p),tipo_escala=v.tipo_escala),MotorTurnoPartido)`, vínculo real do dia, pausa interna `p.intervalos_do_motor` e `p.intra_descontada==0`. Contagem causal integral [nao verificado]. `app/core/regua_cct.py:511-554`; `app/ponto/motor_calculo_v2.py:1986-2065,3378`.
- **2381/2383/2384.** Em `r.periodos_ft`, selecionar respectivamente feriado em `d(p)` com `motivo_escala_errada(c.pk,d(p)) in ('LIMBO','A2','A8')`; feriado, escala certa, ciclo elegível, previsto zero, sem recusa, trabalho zerado com pendência da própria ponta; e `d(p)` comum com entrada civil em feriado posterior. Conferir rubrica via `particionar_ft(c,r,a.contexto_por_periodo_ft,{},competencia=(y,m))`. O primeiro e o terceiro medem exposição; erro exige comparação do resultado pela lei. `app/escala/services/escala_certa.py:19-51`; `app/ponto/calculador/regras.py:419-470`.
- **2399/2401/2404.** Agrupar `P` por `d(p)`: Comercial sem pré-assinalação, comparar teto velho com `minutos_previstos_do_dia(c,d)` e diferença efetiva de HE; pares consecutivos com vão ≤6h, conferir dia e exceções de vínculo/marco; Partido em feriado FT com marca indenizável, comparar pausa real, `_intra_minima` e rubricas `DiaPago.horas_extras_100_feriado,horas_intra_indenizada`. Filtro causal validado contra universo inteiro [nao verificado]. `app/escala/utils.py:2428`; `app/ponto/motor_calculo_v2.py:2166,2834-2867,3862-3906`; `app/ponto/services/dia_pago.py:126-145,225-227`.
- **2372.** Sonda de projeção, `PerguntaDisputa.objects.filter(colaborador__empresa=empresa,conversa=False,data_evento__range=(i,f))`; incluir em `X` divergência por `DecisaoPergunta.divergencia_ato_x_coluna(p,DecisaoPergunta.marco_do_estoque())` ou texto divergente pela `leitura(p)`. Contagem conjunta dos 46 contratos [nao verificado]. `app/chamados/models.py:3050-3062`; `app/chamados/services/vigia_ato_x_coluna.py:12-29`; `app/chamados/services/vigia_texto_resposta.py:11-25`.
- **2379.** Comentário não gera unidade de impacto. Trava: `ExportacaoDominioParticipante.objects.filter(arquivo__mes=m,arquivo__ano=y)` dá participantes expostos; unir seus IDs a `DiaPago.objects.filter(mes=m,ano=y,tipo='dia',versao='motor')`. Não há duração histórica de espera nesses modelos. Para histórico, `Batida.objects.filter(colaborador=c,retratada_em__isnull=False,pk__in=trilhas_do_cron().values_list('objeto_id',flat=True))`; comparar reapresentação singular com `marcacoes_cruas_por_dia(c,i,f)`. Dano exato [nao verificado]. `app/folha/models.py:106-120,248-256`; `app/ponto/models.py:12-64`; `app/ponto/turnos.py:3213,3260`.
- **2392.** `Pauta.objects.filter(ancora_tipo='competencia',ancora_id__endswith=f'{y}-{m:02d}',pai__isnull=True,texto__startswith='[GRAVADO-EXPORTADO]')`; contar pessoas distintas pelo `colNN` do segundo termo do texto. Dias alterados não estão na âncora mensal. Consulta histórica exata de dias [nao verificado]. `app/pautas/models.py:67-104`; `app/chamados/services/passivo_validado.py:168-184`.
- **2397.** `PerguntaDisputa.objects.filter(colaborador__empresa=empresa,conversa=False,data_evento__range=(i,f),disputa__fechada_em__isnull=True,disputa__chamado__status_local__in=('resolvido','fechado'))`. Incluir em `X` somente `pergunta_viva(p,agora=now)`. Separar escritor de renascimento exige trilha. `app/chamados/models.py:3040-3062`; `app/chamados/juizes.py:963`.
- **2400/2414.** `classificar_vivos_desligados()` fornece IDs por grupo automático, assinado e cronologia desconhecida. Ler cada grupo por `ChamadoColaborador.objects.filter(pk__in=ids,colaborador__empresa=empresa)` e `dia_do_fato(ch,fortes=True)` dentro de `i,f`. Para o passivo completo, usar a leitura `universo_da_liquidacao` e acrescentar os `p.data_evento` das perguntas. `app/chamados/services/trilha_reabertura.py:45-90`; `app/chamados/management/commands/reparar_passivo_desligamento.py:16-57`.
- **2407.** `turnos_do_colab(c,i,f)`: selecionar turno com entrada, sem saída, última marca S com `_intra_dur`, sem pausa cadastrada por `escala_vigente(c,t.data_turno).pausas_do_dia(t.data_turno)`, domingo/folga e sem `_intra_ata`. Contar `(c.pk,t.data_turno)`; confirmar fallback pelo marco. `app/ponto/turnos.py:1232-1241,1417-1435`; `app/escala/models.py:1405-1446`.
- **2409.** `censo_alcance(empresas=[empresa],agora=now,competencia=(m,y),limite=10**9)['alcance_dias']`; usar `(r[1],r[2])` para `r[4]=='sem_porta'`, estratificar `r[5:7]`. Complementar por `dias_que_seguram(empresa,m,y,hoje=localdate(now))`, juiz `porta_da_tarefa(tarefa_do_dia(c,d,now))`, separando competência guardada. `app/chamados/services/vigia_fio.py:524,622-665`; `app/folha/fora_da_folha.py:131-188`.
- **2411/2413.** Perguntas pela mesma janela de 2397, com disputa aberta e sem filtro de pai terminal. Ler `exigencia_das_perguntas([p],now)[p.pk]`, `consulta_do_app(p.colaborador,agora=now)['pendentes']`, tarefa e cartão pelo próprio alvo. Contar viva bloqueante sem ação correspondente. Excluir falso positivo Conferir data. Predicado exato da antiga S1 [nao verificado], pois a sonda original está ausente. `app/chamados/services/tarefa_do_dia.py:508-525,1238`; `app/chamados/services/pergunta_no_app.py:76-86`; `app/chamados/services/acoes_chamado.py:482-515`.

## Fecho

| BACKLOG | Item | Saída | Motivo | Onde |
|---|---|---|---|---|
| 2372 | E4D | FECHAR | Absorvida e dona pousada | `app/docs/BACKLOG.md:850` |
| 2376 | Ramo B | JA FAZ | Trabalho integral separado da classificação HE | `app/ponto/motor_calculo_v2.py:2040` |
| 2377 | Pausa | FECHAR | Zero pessoas na medida disponível | `app/docs/BACKLOG.md:2377` |
| 2379 | 2 | ESPERA ! | Comentário falso em arquivo protegido | `CLAUDE.md:123` |
| 2379 | 3 | FECHAR | Trava prevista, dano adicional sem prova | `app/folha/export.py:662` |
| 2379 | 4 | FECHAR | Projeção conjunta existente, dano sem prova | `app/ponto/turnos.py:3262` |
| 2381 | Dobra | JA FAZ | Feriado elegível pago mesmo com escala incerta | `app/ponto/calculador/regras.py:444` |
| 2383 | L097 | JA FAZ | Cura pousada e caminho presente | `app/ponto/motor_calculo_v2.py:1737` |
| 2384 | Herança D+1 | JA FAZ | Teste atual exige zero dobra indevida | `app/ponto/tests/test_feriado_um_juiz_porta.py:1250` |
| 2392 | Espelho | FECHAR | Corte incorporado à operação | `app/docs/CORTES.md:1020` |
| 2397 | Pai fechado | ESPERA PALAVRA | Registro sem vez, causas ainda por separar | `app/docs/BACKLOG.md:2397` |
| 2399 | E1c | FATIA DE O280 | Limite pertence ao cálculo diário | `app/docs/CORTES.md:3934` |
| 2400 | 1/2 | JA FAZ | Porta comum pousada | `app/docs/BACKLOG.md:749` |
| 2400 | 2/2 | FECHAR | Reversão arquivada até caso real | `app/docs/BACKLOG.md:2084` |
| 2401 | Herança | JA FAZ | Herança de seis horas presente | `app/ponto/motor_calculo_v2.py:2834` |
| 2401 | Unificação | FATIA DE O280 | Juiz já pertence à fatia 13 | `app/docs/BACKLOG.md:2446` |
| 2401 | a | FATIA DE O280 | Cobertura semanal pertence ao motor novo | `app/docs/CORTES.md:5006` |
| 2401 | c | FATIA DE FERIADO-POR-POSTO | Destino já decidido | `app/docs/BACKLOG.md:2157` |
| 2404 | K1 | ESPERA PALAVRA | Intra ainda falha, v2 protegido | `app/docs/CORTES.md:3701` |
| 2404 | G | JA FAZ | Curado pela L097 | `app/ponto/motor_calculo_v2.py:1758` |
| 2407 | ESC12 | LISTA AO DP | Uma pessoa na comp12 | `app/docs/BACKLOG.md:2407` |
| 2409 | Cadastro | LISTA AO DP | Porta de cadastro já existe | `app/folha/portas_retencao.py:17` |
| 2409 | Cobrança/fio | FECHAR | Donas pousada e encerrada | `app/docs/BACKLOG.md:2560` |
| 2409 | Furo/férias | JA FAZ | F8 e porta específica pousadas | `app/docs/BACKLOG.md:2410,2530` |
| 2409 | Discordante | JA FAZ | Produção com porta disponível | `app/docs/BACKLOG.md:2409` |
| 2411 | Sem ação | FECHAR | Absorvida pela F5 | `app/docs/BACKLOG.md:2261` |
| 2413 | Sem porta | ESPERA PALAVRA | Dona exige censo e autorização | `app/docs/BACKLOG.md:2173` |
| 2414 | Desligado | FECHAR | Absorvida pela porta comum | `app/docs/BACKLOG.md:2414` |

**Nenhuma obra independente abre.** As fatias têm donas, os cadastros têm saída e as demais dependem de medida ou palavra. Não há pedido de construtor elegível. `CLAUDE.md:261-283`.

## 01/01 18:46 · sessao 873baec3551a · - · - · origem=Ronald (tmux)

- **2397 — ESPERA PALAVRA.** Registro sem vez de 27/11 permanece, apesar de encerrada a obra mãe em 24/12. Guardas de fechamento e juiz C7 existem. Não está provado saldo atual dos 145 casos históricos. Pergunta de sim/não enviada ao agente principal. `app/docs/BACKLOG.md:2397`, `:856`; `app/docs/PROMPTS.md:3178`; `app/chamados/models.py:176`, `:2154`; `app/chamados/signals.py:23`.
- **2400 — JA FAZ (fatia 1); FECHAR (fatia 2).** A porta comum já recusa nascimentos, exige motivo na reabertura e liquida perguntas na cascata. Passivo exclusivamente dry-run, reversão arquivada sem prova. `app/docs/BACKLOG.md:749`, `:2084`; `app/chamados/services/trilha_reabertura.py:18`; `app/colaboradores/services/desligamento.py:229`; `app/docs/PROMPTS.md:3994`.
- **2409 — LISTA AO DP para cadastro; FECHAR as fatias pousadas; JA FAZ para discordância com porta.** Destinos específicos por motivo existem. `app/folha/portas_retencao.py:17`, `:46`; `app/docs/BACKLOG.md:2409`, `:2410`, `:2530`, `:2560`; `app/docs/RELATO.md:7370`.
- **2411 — FECHAR.** Absorvida pela E4C-F5-82-FALTA, já no ar. `app/docs/BACKLOG.md:2411`, `:2261`; `app/chamados/services/acoes_chamado.py:482`; `app/chamados/services/validacao.py:1583`.
- **2413 — ESPERA PALAVRA.** Dona exige censo e nova autorização, teto proposto de duas voltas. Corte Caderno preserva evento e discussão original, sem construtor pelo próprio aval. `app/docs/BACKLOG.md:2173`; `app/docs/PROMPTS.md:2942`; `app/docs/CORTES.md:978`, `:979`, `:983`.
- **2414 — FECHAR.** Absorvida pela porta de desligamento. `app/docs/BACKLOG.md:2414`, `:749`.

Sondas por competência, referências aos campos e juízes reais, medidas históricas e interseções com obras guardadas foram encaminhadas ao agente principal. Nenhuma execução de produção, teste ou escrita foi realizada. [nao verificado]

## 01/01 18:46 · sessao d0713a2f11d9 · - · - · origem=Ronald (tmux)

- **2381 — JA FAZ.** A dobra de feriado com escala incerta já é paga conforme o ciclo. Testes LIMBO/A2/A8 com 4h em 02/11, 07h–11h. A medida antiga foi 75 dias, 42 pessoas e 533,95h. `app/ponto/calculador/regras.py:390-396`, `app/ponto/tests/test_feriado_um_juiz_porta.py:99-124`, `app/docs/BACKLOG.md:2381-2382`.
- **2383 — JA FAZ.** Pousada. Feriado elegível sem recusa sai do bloqueio, folga comum continua pendente. 9 pessoas, +62,40h em 10/2026, frota posterior [nao verificado]. `app/ponto/motor_calculo_v2.py:1680-1758`, `app/docs/LEIS.md:117`.
- **2384 — JA FAZ.** O teste atual exige 0 HE100-feriado para 01/11 18h–22h e 02/11 03h–07h, com duas pendências de 240min. Execução atual [nao verificado]. `app/ponto/tests/test_feriado_um_juiz_porta.py:1215-1264`, `app/docs/PROMPTS.md:3579`.
- **2404 K1 — ESPERA PALAVRA.** Continua com expectedFailure, 470min de HE100 contra 440min mais 30min de intra. A apuração do turno partido ignora `periodos_ft`. Teto novo [nao verificado]. Ronald autoriza uma volta no v2 exclusivamente para a intrajornada da folga-feriado no partido? `app/ponto/tests/test_feriado_um_juiz_porta.py:386-400`, `app/ponto/motor_calculo_v2.py:3432-3476`, `app/docs/CORTES.md:3701`. Item G já faz pelo pouso da 2383.
- **2407 — LISTA AO DP.** Domingo 01/11/2026, 08h–12h, RED antigo retornou 0 contra 240min. Fallback ainda existe, com cura posterior condicionada à próxima batida. Comp11 3 pessoas/dias, comp12 1/1. `app/docs/FILA.md:19`, `app/ponto/turnos.py:1232-1241`, `:1417-1435`, `:1105-1188`, `app/docs/BACKLOG.md:2407`.

Consultas e detalhes encaminhados ao agente principal.

## 01/01 18:45 · sessao 366146f2cc64 · - · - · origem=Ronald (tmux)

- **2376:** JA FAZ. 05/11 17:58–06/11 06:26, 748 minutos trabalhados, base HE 720, HE 0. Apply/reversão/frota não verificados. `app/ponto/tests/test_ramo2b_turno_que_cruza.py:113`, `app/ponto/motor_calculo_v2.py:2040`.
- **2377:** FECHAR como registro, impacto novembro zero. Partido ainda computa integralmente o período apesar da pausa interna julgada. Se reaparecer dano, fatia O280 ou ! específico do motor. `app/ponto/motor_calculo_v2.py:3378`, `app/docs/CORTES.md:4641`.
- **2379(2):** ESPERA !. Comentário falso permanece, cron gera sinais e não retrata. Teto proposto de uma edição documental. `app/ponto/motor_calculo_v2.py:1320`, `app/config/crons.py:682`, `CLAUDE.md:123`.
- **2379(4):** FECHAR como entrada independente sem dano provado. Histórico da ação reapresenta uma marca por decisão, enquanto projeção crua já reapresenta todas conjuntamente. `app/ponto/services/par_relampago_na_lista.py:350`, `app/ponto/turnos.py:3270`.
- **2399:** FATIA O280. Comercial sem pré-assinalação ainda usa marcos e fallback 480. A grade considera todas as pausas. Impacto da classe não medido. `app/ponto/motor_calculo_v2.py:3862`, `app/escala/utils.py:2460`, `app/docs/CORTES.md:3934`.
- **2401:** JA FAZ herança no motor atual, dívida de unificação é fatia 13 da O280. Teste cobre vão de seis horas inclusive e exceção de vínculo. `app/ponto/tests/test_ramo2_heranca_vao.py:377`, `app/docs/CORTES.md:3930`.

Sondas e detalhes complementares enviados ao agente principal. [nao verificado] em produção.

## 01/01 18:45 · sessao 37704fc1b2a0 · AEJ-GERADOR · construtor · origem=Code

RESUMO: achado | proximo: sessão conferir concorrência e REDs | onde: app/ponto/livro_marcacao.py:52

Troca literal aplicada aos quatro arquivos autorizados, sem commit. Os quatro hashes conferem com `x_1_troca.patch`. Sintaxe e `git diff --check` conferidos. [nao verificado]

**Decisões**

| Decisão | Conferência |
|---|---|
| M-1 | Idade pelo relógio monotônico. `app/ponto/livro_marcacao.py:63` |
| M-2 | Segundo pedido sequencial zera a marca. `app/ponto/livro_marcacao.py:52` |
| M-3 | Passe de cinco minutos, consumido por DELETE. `app/ponto/livro_marcacao.py:56,67` |
| M-4 | Marca zerada antes da tentativa. `app/ponto/livro_marcacao.py:64` |
| M-5 | Demora integral descontada. `app/ponto/livro_marcacao.py:61,70` |
| M-6 | Casos acrescentados e nomes do teste antigo fornecidos. `app/ponto/tests/test_livro_da_marcacao.py:197-223`, `app/ponto/tests/test_dia_batida_c1.py:107` |

Conferi pelo `git diff` a expectativa corrigida para `['E', 'S']`. `app/ponto/tests/test_livro_da_marcacao.py:195`.

**Discordâncias**

Ainda identifico dois caminhos concorrentes capazes de deixar uma confirmação sem linha:

- Dois pedidos simultâneos podem encontrar a sessão sem marca e criar passes distintos. `app/ponto/livro_marcacao.py:52-56`.
- Duas confirmações podem carregar a mesma marca antes de uma delas falhar ao apagar o passe. A segunda ainda pode consumir o passe sobrevivente. `app/ponto/livro_marcacao.py:61-69`.

Os testes `pedidos juntos` e `passe quebrado` exercitam esses casos sequencialmente. `app/ponto/tests/test_livro_da_marcacao.py:201-221`. Reprodução concorrente [nao verificado].

**RED-CERTO — mutantes para a sessão conferir**

- B1 — permitir substituir a marca do primeiro pedido. `app/ponto/livro_marcacao.py:52`.
- B2 — aceitar DELETE com zero linhas removidas. `app/ponto/livro_marcacao.py:67`.
- B3 — restaurar a idade pelo relógio civil. `app/ponto/livro_marcacao.py:29,63`.
- B4 — devolver somente a demora do INSERT. `app/ponto/livro_marcacao.py:70`.
- Passe quebrado — retirar o zeramento anterior ao consumo. `app/ponto/livro_marcacao.py:64`.
- Teste C1 — retirar `context` ou `datetime` do quadro de nomes. `app/ponto/tests/test_dia_batida_c1.py:107`.

Na BASE, `relogio voltou` e `passe quebrado` referenciam símbolos introduzidos pela cura. O motivo semântico desses REDs precisa de conferência. `app/ponto/tests/test_livro_da_marcacao.py:216-218`.

**Teto medido por `git diff --numstat HEAD~1`**

| Categoria | Adições | Teto |
|---|---:|---:|
| Produto, incluindo migration | 227 | 240 |
| Testes | 370 | 370 | [nao verificado]

Maior linha acrescentada: 224 colunas.

Suíte, mutantes, banco e latência [nao verificado]. [nao verificado]

LEI-AKITA: origem=app/ponto/livro_marcacao.py:27, testemunha=passe e linha do livro, RED=app/ponto/tests/test_livro_da_marcacao.py:197, quem-mais-le=três portas e contagem do vigia, juizes novos=0, padrao=Single Source of Truth.

## 01/01 18:44 · sessao 5d5af94f2b70 · PILULA-UMA-MEDIDA · verificador · origem=Code

RESUMO: verde | fila 2 | proximo: suíte do comboio com confirmação nominal da A16 | onde: app/core/tests/test_contract_direcao_a16.py:112

1. **Sim.** Os cinco hashes de blob conferem com x_1. A reversão do deslocamento do import reproduz exatamente `bb94b22615`, hash anterior de x_2. `x_2_so_a_volta.patch:1-20`
2. **Sim.** O único uso de `janela_atual` está imediatamente depois do import local, sob a mesma condição. Nos demais caminhos, `fim` permanece `None`. `app/chamados/services/acoes_chamado.py:564-576`
3. **Sim na cópia.** A função já existe e possui consumidores anteriores à peça. `app/ponto/janelas.py:72-75`, `app/chamados/views.py:1089-1090`. Versão efetivamente implantada [nao verificado].
4. **Nenhum teste encontrado** substituindo `acoes_chamado.janela_atual`. As substituições encontradas apontam para o módulo de origem. `app/chamados/tests/test_e4b_c6_memoria.py:140,273`
5. **Os 14 defeitos foram detectados.** Cura verde com 7.294 testes e dois pulados. `x_5_placar.txt:1-16` [nao verificado]
6. **A16 respeitada pelo código.** O detector exclui imports internos às funções. `app/core/tests/test_contract_direcao_a16.py:85-121`. Resultado nominal da A16 e RED do import no topo [nao verificado].

Fila anterior de dois itens mantida. `x_6_leitura_anterior.md:1`

## 01/01 18:43 · sessao 1a0293f5fd2f · PILULA-UMA-MEDIDA · verificador · origem=Code

RESUMO: verde | fila 10 | proximo: suíte do comboio e leitura final APROVA-DIFF | onde: app/docs/CORTES.md:5041

**1. O ponto que segurava fechou**

- Clicar no nome focaliza `button.pos-nome`. O clique chega à linha e abre o posto, preservando o botão como origem do foco. `app/templates/colaboradores/partials/_postos_tabela.html:14-17`, `app/templates/core/_drawer_generico.html:18`.
- Na gaveta do posto, o foco permanece no botão de origem até clicar em Abrir. Nesse momento, o botão da pessoa recebe foco, mas a guarda preserva a origem externa. `app/templates/colaboradores/partials/painel_posto.html:61`, `app/templates/core/_drawer_generico.html:18`.
- A ficha recebe foco em `[data-colab-painel]`. Esc fecha a gaveta e devolve o foco ao botão do posto. A prova cobra exatamente isso. `app/templates/core/_drawer_generico.html:40-45,100-120`, `app/colaboradores/tests/test_gaveta_da_ficha.py:39,83-87`.
- Pelo teclado, Enter no botão percorre o mesmo caminho. Pela célula comum, falta uma origem focalizável e a volta pode cair no `body`. Fila, pois essa limitação já existia. Percurso completo pelo teclado [nao verificado]. `app/colaboradores/tests/test_postos_no_modelo.py:23-28,53`.

**2. Convivência das peças**

- Os hashes dos cinco arquivos de produto coincidem com os índices de `x_1_peca.patch`. A volta altera somente testes. `x_2_so_a_volta.patch:1-27`. [nao verificado]
- Classes `pos-*` e `colab-*` distintas. O posto usa abas `posto-*`. A moldura depende do painel vigente e o título é decidido centralmente. Nenhum atropelo encontrado. `app/templates/colaboradores/postos.html:5-20`, `app/templates/colaboradores/partials/_gaveta_posto_script.html:5,31-36`, `app/static/css/hasner-ponto.css:413-452`, `app/templates/core/_drawer_generico.html:15-22`.
- Após uma gravação no posto, a atualização das células pode substituir o botão guardado. Cai na pendência já registrada de origem desaparecida. `app/templates/colaboradores/partials/_gaveta_posto_script.html:261-265,273-280`.

**3. Testes** [nao verificado]

- Nenhuma conferência removida. Saiu o `tabIndex` artificial e entrou a conferência do botão verdadeiro. `app/colaboradores/tests/test_gaveta_da_ficha.py:83-87`.
- O `contains` simulado apenas permite executar a cena antiga. A conferência dos três caminhos de retorno permanece. `app/colaboradores/tests/test_volta_calendario_drawer.py:31,74-76`.

**4. Placar**

- Cinco curas verdes, 64 testes contabilizados nas corridas, possivelmente repetidos. Os 23 defeitos caíram com `certo=sim`, inclusive v2 e v5. `x_5_placar.txt:1-28`. [nao verificado]
- Correspondência de cada cura com seu módulo e mensagem exata de cada falha [nao verificado]. O placar fornece contagens e nomes de testes, sem os erros completos. `x_5_placar.txt:1-28`. [nao verificado]

**5. Demais portas**

- Colaboradores, Folha, Benefícios e GPS preservam as conferências anteriores, inclusive os 30 dias da Folha e as respostas atrasadas. `app/colaboradores/tests/test_gaveta_da_ficha.py:30-81,85-86,119`.

**Fila:** nove pendências anteriores (`x_6_leitura_anterior.md`) mais a volta pela célula comum de Postos e sua prova completa pelo teclado. `app/templates/colaboradores/partials/_postos_tabela.html:14-17`. Fotografias e execução independente [nao verificado].

## 01/01 18:42 · sessao af0a00fc9101 · AEJ-GERADOR · construtor · origem=Code

RESUMO: achado | proximo: sessão conferir contraexemplos e REDs | onde: app/ponto/livro_marcacao.py:52

Troca literal aplicada aos quatro arquivos autorizados, sem commit. Sintaxe conferida. [nao verificado]

**Decisões**

| Decisão | Conferência por leitura |
|---|---|
| M-1 | Relógio monotônico adotado. `app/ponto/livro_marcacao.py:29,63` |
| M-2 | Segundo pedido sequencial zera a marca. Concorrência ainda descoberta. `app/ponto/livro_marcacao.py:52` |
| M-3 | Passe criado e consumido por DELETE. `app/ponto/livro_marcacao.py:56,67` |
| M-4 | Marca zerada antes da tentativa de consumo. Ressalva concorrente. `app/ponto/livro_marcacao.py:64-69` |
| M-5 | Demora integral medida na porta. `app/ponto/livro_marcacao.py:61,70` |
| M-6 | Casos acrescentados e nomes do teste antigo fornecidos. `app/ponto/tests/test_livro_da_marcacao.py:197-223`, `app/ponto/tests/test_dia_batida_c1.py:107` |

**Discordâncias**

Ainda existem caminhos capazes de deixar confirmação sem linha.

- Dois pedidos simultâneos podem ler a sessão sem marca e criar passes distintos. A confirmação do segundo pode consumir seu passe. `app/ponto/livro_marcacao.py:52-56`.
- Se duas confirmações carregarem a mesma sessão e a primeira falhar no DELETE, a segunda poderá consumir o passe sobrevivente. `app/ponto/livro_marcacao.py:61-69`.
- O teste antigo de saída com pendência exige `['E', 'S', 'E']`. A saída conserva a marca e a confirmação seguinte pode consumir o passe, produzindo `['E', 'S']`. `app/ponto/tests/test_livro_da_marcacao.py:182-195`, `app/ponto/livro_marcacao.py:61-69`.

Reprodução executada [nao verificado]. Mantive a troca literal conforme determinado.

**RED-CERTO**

Mutantes para a sessão conferir:

- B1: permitir substituir o primeiro pedido. `app/ponto/livro_marcacao.py:52`.
- B2: aceitar DELETE com zero linhas removidas. `app/ponto/livro_marcacao.py:67`.
- B3: restaurar a idade pelo relógio civil. `app/ponto/livro_marcacao.py:29,63`.
- B4: devolver apenas a duração do INSERT. `app/ponto/livro_marcacao.py:69-70`.
- Passe quebrado: retirar o zeramento antes da tentativa. `app/ponto/livro_marcacao.py:64`.

Na BASE, os casos `relogio voltou` e `passe quebrado` referenciam símbolos ausentes. O motivo semântico do RED requer conferência. `app/ponto/tests/test_livro_da_marcacao.py:216-218`.

**Teto medido por `git diff --numstat HEAD~1`**

| Categoria | Adições | Teto |
|---|---:|---:|
| Produto, incluindo migration | 227 | 240 |
| Testes | 370 | 370 | [nao verificado]

Maior linha acrescentada: 224 colunas.

Três hashes conferem com o anexo. O teste do livro resultou em `3ec3497ea1`, enquanto o anexo informa `91df005d00`. A troca textual contém uma substituição por linha idêntica em `app/ponto/tests/test_livro_da_marcacao.py:195`. Origem da divergência [nao verificado].

Suíte, mutantes e banco [nao verificado]. [nao verificado]

LEI-AKITA: origem=app/ponto/livro_marcacao.py:27, testemunha=passe e linha do livro, RED=app/ponto/tests/test_livro_da_marcacao.py:197, quem-mais-le=três portas e contagem do livro, juizes novos=0, padrao=Single Source of Truth.

## 01/01 18:40 · sessao 1f52f6856ea7 · ENTRADA-LOTE55-0101 · leitura · origem=Code

RESUMO: achado | proximo: nenhuma | onde: app/api/views.py:1585

O arquivo x_1_linhas.md não estava na cópia. As 18 linhas fornecidas correspondem ao BACKLOG atual. Hash sem confirmação independente [nao verificado].

**Regra de entrada.** Menos de 10 pessoas afetadas, sem dinheiro errado já exportado, encerra a obra independente. Motor, escala e vínculo exigem aval próprio. Teto das entradas encerradas ou estacionadas: zero voltas de construção. CLAUDE.md:123,194,263,270-283.

### Leitura e consultas propostas

**Base das consultas B.** Para `(m,a)` em `[(12,2026),(1,2027)]`, percorrer `Empresa.objects.all()`, obter `i,f=janela_fechamento(m,a,e)` e `C=Colaborador.objects.filter(empresa=e)`. Para cada conjunto S de pares distintos, contar `N(S)=(len({c for c,d in S}),len(S))`, pessoas e dias-pessoa. Nenhuma consulta foi executada. app/ponto/janelas.py:66, app/colaboradores/models.py:323.
**Abreviações.** `P=PerguntaDisputa.objects.filter(colaborador__empresa=e,data_evento__range=(i,f))`; `DP=DiaPago.objects.filter(mes=m,ano=a,tipo='dia',versao='motor',colaborador__empresa=e)`; `D(c)` são os dias da janela retornados por `espelho_do_colab(c,hoje,i,f,agora=agora)`; fixar `agora=timezone.now()`. app/chamados/models.py:3038-3061, app/ponto/models.py:320-356, app/ponto/services/espelho.py:1293.
As medidas históricas abaixo constam dos registros da cópia. Impacto efetivo nas competências 12/2026 e 01/2027 [nao medido]. Para instrumentos e corridas sem registro persistido, a consulta mede exposição quando possível.

- **2292 — CASO-LITERAL-14.** Fechada e homologada. Em 27/11, 14 pessoas, 43 dias, 99 batidas, classes a/b/c/d com 3/1/25/14 dias. Col1036, 19/11, 18:04:22, batida 159844 retratada, quatro marcações, 440 minutos, TXT idêntico. Porta já existe. B: `N({(x.colaborador_id,x.data) for x in CelulaDia.objects.filter(colaborador__empresa=e,data__range=(i,f)) if sobras_da_ata(x.ata)})`. Classificação literal depende da prova humana. Cruza livro em app/ponto/views.py:3545. RELATO-ARQUIVO.md:56518-56523, ponto/services/retratar_humano.py:159, escala/services/leitor_celula.py:254.
- **2295 — TIPO-ITEM1-DIMENSAO.** Fechada 18/12. Cota inferior, laço, reatribuição, RETURNS e mutantes tratados. A/B de pessoas e dias não aplicáveis ao instrumento. bin/leitores_de_chave.py:24-41, bin/tests/test_leitores_de_chave.sh:150,303,346.
- **2296 — FIO-DUP.** C14 pousou 03/12 23:57. Guarda do pai na origem, recusa com trilha, cartório consulta juiz. Sombra de 17/11 registrou 15 chamados e 113 perguntas a menos. B: contar pares de `DisputaSupervisao.sem_veredito_entre(P,ignorar_tranca=True)` com destino ou chamado pai. RELATO.md:14159, chamados/models.py:754-787,2119-2150, ponto/services/cartorio.py:1876-1905.
- **2297 — BUG31-PAI.** Pousado 04/12. Col331, chamado 16262, 30/08 19:06–19:07, três respostas invisíveis no caso antigo. Hoje pai vai ao O168; demais passam pelo BUG31. B: contar pares das perguntas devolvidas por `perguntas_que_seguram_csf(ch)` e `irmas_respondidas_sem_consumo(ch)`, nos respectivos universos. chamados/reconciliador.py:442-459, chamados/juizes.py:2315-2358, ponto/supra_juiz.py:785.
- **2301 — LASTRO-FAIXA-SEM-DEFAULT.** Pousada 19/12. Tipo desconhecido recebe recusa nomeada. Cadastro pela porta existente. B: `TipoAusencia.objects.filter(ativo=True).exclude(codigo__in=_FAIXA_DE_TIPO).count()` e `N(set(recusas_de_faixa(CelulaDia.objects.filter(colaborador__empresa=e,data__range=(i,f)).values_list('colaborador_id','data'))))`. ponto/precedencia.py:50-109,309-333, ponto/models.py:583,613.
- **2303.1 — RED v6 sem log.** Evidência da execução [nao verificado]. B inaplicável ao instrumento. BACKLOG.md:2303.
- **2303.2 — Juiz selfie.** Foto ausente já tem juiz registrado, prazo PWA zero e APK 90 minutos. Cruza Pirâmide em core/juizes.py:1231-1234. B: contar pares das `Batida` com `canal='pwa',foto_batida__isnull=True` e `Q(foto='')|Q(foto__isnull=True)`, por `timestamp__date__range=(i,f)` e empresa. ponto/registro_batida.py:95-120, ponto/models.py:27-83,1077.
- **2303.3 — Câmera após 3 segundos.** Stream tardio já é encerrado. B de duração da câmera impossível pelos campos persistidos. templates/ponto/bater_ponto_v2.html:268,335-339.
- **2303.4 — Teto 1500 ms.** Literal permanece. Medição de duração [nao medido]. B impossível pelo modelo Batida. templates/ponto/bater_ponto_v2.html:319,339, ponto/models.py:27-83.
- **2303.5 — abrirDB.** `onerror` rejeita. Existência do mutante específico [nao verificado]. B inaplicável. Arquivo comum ao escopo de aparência app/static/pwa.js:48-59.
- **2303.6 — Rótulo do instante.** Pode divergir do registro guardado. Exemplo sintético, 01/01, hora corrigida 07:59, aviso 08:00; certo 07:59. B de exposição: batidas PWA com `timestamp_dispositivo__isnull=False`, excluindo `timestamp_gap_ms=0`; aplicar N sobre pessoa/data. Rótulo exibido não é persistido. templates/ponto/bater_ponto_v2.html:404-419, app/static/pwa.js:107-119.
- **2303.7 — Apto.** Defeito permanece. Exemplo sintético, 01/01 às 08:00, câmera negada, um toque produz zero registros na fila; certo um. Em 01/01, BACKLOG registra zero aberturas da tela antiga em oito dias, 50 contas na nova. B igual à exposição PWA sem foto de 2303.2; toque perdido não chega ao banco. templates/ponto/triagem/apto.html:244-280, LEIS.md:173, BACKLOG.md:2743.
- **2303.8 — Regex.** Guarda estreita permanece; existe selo de forma das duas telas. Dano [nao medido]. B inaplicável. app/scripts/check_a_lei_batida.py:14-25, ponto/tests/test_l030_forma_js.py:138-150.
- **2303.9 — Pendências v5.** Conteúdo integral e dano [nao verificado]. BACKLOG.md:2303. O corte ESMERIL-NA-RUA, 29/12, soltou medida e contrato. A cura reduzida pousou 30/12; saldos ficaram aguardando palavra, sem prazo final. Pergunta: autoriza corrigir a hora exibida para a do registro guardado? CORTES.md:3796, BACKLOG.md:2838-2839. [nao verificado]
- **2304 — C20-JUIZ-3.** Já faz atomicamente. Caso antigo col712, 03/09, 10:01–23:56, turno fechado com cobrança ainda viva. B: `N(set(EventoCelula.objects.filter(data__range=(i,f),processado_em__isnull=True,colaborador_id__in=C.values('pk')).values_list('colaborador_id','data')))`. Mede fila atual; perda histórica de evento não é recuperável. chamados/models.py:1157-1204, ponto/nucleo.py:40-97, chamados/reconciliador.py:246-289,1772-1792, escala/models.py:2157.
- **2306.1 — Reapontamento.** Segundo ponto de atribuição existe, mas ambos persistem pela costura comum. B: `N({(p.colaborador_id,p.data_evento) for p in P if p.chamado_destino_id and pergunta_viva(p,agora=agora) and not resolvedora_valida(p.chamado_destino,p)[0]})`. Dano atual [nao medido]. chamados/models.py:3682, chamados/services/fio.py:1443-1492, chamados/juizes.py:963,2556.
- **2306.2 — Reabrir.** Hoje atômico e relê sob trava. B de corrida passada impossível; a sonda de 2306.1 detecta costura inválida remanescente. chamados/models.py:1471-1473,1565-1572.
- **2307.1 — Corrida.** Guarda e trava presentes. B residual: `N({(p.colaborador_id,p.data_evento) for p in P if pergunta_viva(p,agora=agora) and sum(pergunta_viva(q,agora=agora) for q in universo_da_linha(p))>1})`. chamados/models.py:697-729,789-809, chamados/services/fio.py:2796.
- **2307.2 — Laço de migração.** Laço único, universo revisto sob trava. B residual igual a 2307.1; ordem histórica [nao verificado]. chamados/services/fio.py:2932-3055.
- **2307.3 — Adoção S160.** Emissão e reatamento compartilham derivador. B: pares de `P` vivos, sem `chamado_destino_id`, com `_derivar_chamado_destino(p.disputa,p.motivo,p.data_evento)[0] is not None`. Mede candidatos retidos. chamados/services/disputa_emissao.py:171-259, chamados/reconciliador.py:2003-2028.
- **2307.4 — Trava.** Ordem global presente. B residual igual a 2307.1; interleaving antigo [nao verificado]. chamados/models.py:3264-3367.
- **2307.5 — Relógio.** Vigia captura instante único; falta opção `--agora`. B: `N({(c.pk,d) for c,d,_ in contador_fio_mudo(hoje=hoje,agora=agora,ini=i,fim=f,empresas=[e.pk])['alvos']})`. Cruza livro em chamados/management/commands/vigiar_fio_morto.py:160-206, disparar_perguntas_competencia.py:77-129.
- **2308 — LEI-FIO-MUDO-B.** Absorvida por E4A-2, fechada 17/12. Corte vigente: 284 perguntas vivas em disputas fechadas podem ser validadas, sem reabrir ou enviar push. Em 06/11, alcance registrado do evento 0/494. B: pares de `P.filter(PerguntaDisputa.q_vivas(),disputa__fechada_em__isnull=False)` confirmados por `pergunta_viva`. BACKLOG.md:2644, CORTES.md:834, RELATO-ARQUIVO.md:47752, chamados/tests/test_fio_le_o_juiz.py:276-306.
- **2310(i) — Porta HE.** No ar 23/11. Espelho oferece decisão pela porta da HE; Central já tem gestão por competência. B: `itens_sem_decisao(e,m,a,limite=e.limite_decisao_he_min,so_acima=True)` retorna `colab:data:minutos`; contar pares e somar minutos. Cruza livro em ponto/views.py:173-187, ponto/portas/he.py:187-247, ponto/services/gestao_he.py:410-465, BACKLOG.md:3089.
- **2310(ii) — Três dias sem pendência.** Medidos 18/11: col741 15/11, 718 min; col944 02/11, 275 min; col899 01/11, 122 min. Horários [nao verificado]. B: pares de `D(c)` com célula existente julgada por `dia_sem_trabalho(cel)`, `minutos_realizados>0` e `not he_fora_da_janela`. L-097 ressalva feriados. RELATO-ARQUIVO.md:44906, chamados/juizes.py:529, LEIS.md:117.
- **2311 — Saída de madrugada.** 13 dias registrados; sete com realizado zero por turno aberto, inclusive col130 30/10. B: pares de turnos de `turnos_do_colab(c,i,f,ate=agora)` com `cross_meianoite`, saída presente e `DP.filter(colaborador=c,data=t.data_turno,minutos_realizados=0).exists()`. Motor terminou sem pouso, casos foram à lista DP. Retomar motor antes do v3 exige palavra e !. BACKLOG.md:2589, RELATO-ARQUIVO.md:60181-60185, ponto/turnos.py:1993, CORTES.md:3695-3701,3750.
- **2312 — DiaPago folga/feriado.** Medido 18/11, 54/54 somas coincidentes e zero dias com o campo como causa. B: pares de `D(c)` com folga ou feriado, realizado positivo e `DP.filter(colaborador=c,data=d['data'],minutos_realizados=0).exists()`. Conferir contra `soma_da_competencia`. RELATO-ARQUIVO.md:60192, ponto/services/dia_pago.py:401-421,621-640.
- **2313 — Col741.** 15/11, vínculo terminado 30/10, espelho sem julgamento, folha 718 min. Hoje folha conserva trabalhado cru quando existe vínculo parcial na competência, e espelho lê pago lavrado. B: `N({(p.colaborador_id,p.data) for p in DP.filter(detalhe__o85_dia_sem_vinculo_min__gt=0) if vinculo_do_dia_carregado(p.colaborador_id,p.data) is None})`. Lista C14 existente. Dinheiro exportado errado [nao verificado]. escala/services/cadastro_realidade.py:771-800, ponto/services/fechamento.py:1027-1098, espelho.py:826-880.
- **2313 — Corte.** VESPERA-1800 reteve pousos de folha até 19/11; prazo vencido. Novo corte de 29/12 congelou as peças restantes até outra palavra, levando fechamento ao pacote O280/v3. Pergunta: autoriza retomar a divergência estrutural do dia sem vínculo antes do v3? CORTES.md:964,3695,3701,3750.
- **2317 — Declarada x lançada.** Tela mostra tipo e decisão. Falta autoridade para origem e número da disputa. B: `N({(c.pk,d['data']) for c in C for d in D(c) if d['ausencia'] is not None})`. Separar por `registrado_por_id` e `chamado_origem_id` mede candidatos, sem provar origem literal. Pergunta pendente: autoriza declarar a origem no produtor e apresentar o ID da disputa? Corte integral [nao verificado]. ponto/models.py:796-830, templates/ponto/espelho.html:206-210, RELATO-ARQUIVO.md:44996.
- **2319 — Card feriado.** A opção (a), manter como estava, foi deliberada. B: executar `montar_semanas(D(c),hoje,colaborador=c,agora=agora)` e contar pares com `feriado` e `not tem_card` nos mesmos dias. Incidência [nao medido]. ponto/services/espelho.py:158-190, templates/ponto/espelho.html:181, RELATO-ARQUIVO.md:44981.
- **2321 — Retratada um jeito.** Duas fatias pousadas em 14 e 17/12. Calendário, espelho, PDF e API mostram marcação retratada. Em 17/12, universo de 16 marcas, nove pessoas, sem dano monetário registrado. B: `N({(c.pk,d) for c in C for d,bs in retratadas_por_dia(c,i,f).items() if bs})`. Cruza aparência no calendário de colaboradores e livro/ESMERIL em API. BACKLOG.md:2321,3455, ponto/services/marcacao_exibida.py:4-27, app/api/views.py:1632-1644, relatorios/pdf_espelho.py:599-600.
- **2322(1) — Duas consultas.** Risco permanece. Exemplo sintético, GET de 01/01 às 07:00, marca 1 retratada entre consultas pode aparecer duas vezes; certo uma. B de exposição igual a 2321. Interleaving real não é recuperável pelos modelos. app/api/views.py:1460-1485,1585,1633-1642.
- **2322(2) — Futuro.** Risco permanece. Exemplo sintético, GET de 01/01 às 08:00, marca retratada de 02/01 às 07:00 aparece; certo zero até o dia. B: pares de `retratradas_por_dia` **pela função real `retratadas_por_dia(c,i,f)`**, com `d>hoje`, restringindo batidas aos `batida_alvo_id` de `RegularizacaoItemBatida.objects.filter(acao='corrigir',aplicada_em__isnull=False)`. Confirmar mudança de data na trilha `LogAuditoria` da ação `corrigir_batida`. chamados/models.py:5556-5588, core/models.py:349-371, app/api/views.py:1585-1645.

**Cruzamentos e limites.** 2322 divide app/api/views.py com livro dos toques e ESMERIL-V2. AEJ aguarda nova palavra após dossiê; ESMERIL soltou somente sua leitura. Teto eventual de apresentação, uma volta, sujeito à autorização. Nenhum novo escritor, migration ou alteração monetária autorizado. Outros cruzamentos diretos com obras guardadas [nao verificado]. CORTES.md:3751,4966-4969.

### Fecho

| BACKLOG | Item | Saída | Motivo | Onde |
|---|---|---|---|---|
| 2292 | Caso literal | FECHAR | Homologado, retratação comprovada | BACKLOG.md:2292 |
| 2295 | Dimensão | FECHAR | Instrumento encerrado | bin/leitores_de_chave.py:24 |
| 2296 | Fio DUP | FECHAR | C14 pousou | RELATO.md:14159 | [nao verificado]
| 2297 | BUG31 pai | JA FAZ | Pai delegado ao O168 | chamados/reconciliador.py:442 |
| 2301 | Faixa | JA FAZ | Recusa nomeada vigente | ponto/precedencia.py:104 |
| 2303 | RED v6 | FECHAR | Sem prova adicional | BACKLOG.md:2303 |
| 2303 | Juiz selfie | JA FAZ | Juiz registrado | core/juizes.py:1234 |
| 2303 | Stream tardio | JA FAZ | Câmera encerrada | bater_ponto_v2.html:336 |
| 2303 | Teto 1500 | FECHAR | Dano sem medida | bater_ponto_v2.html:319 |
| 2303 | abrirDB | FECHAR | Erro tratado | app/static/pwa.js:48 |
| 2303 | Instante | ESPERA PALAVRA | Saldo guardado do PWA | BACKLOG.md:2839 |
| 2303 | Apto | FECHAR | Zero uso da tela antiga | BACKLOG.md:2743 |
| 2303 | Regex | FECHAR | Sem dano demonstrado | test_l030_forma_js.py:138 |
| 2303 | V5 | FECHAR | Pendências sem prova disponível | BACKLOG.md:2303 |
| 2304 | Outbox | JA FAZ | Evento transacional presente | ponto/nucleo.py:40 |
| 2306 | 1 | FECHAR | Costura comum, dano sem medida | chamados/services/fio.py:1443 |
| 2306 | 2 | JA FAZ | Reabertura atômica | chamados/models.py:1471 |
| 2307 | 1 | JA FAZ | Releitura sob trava | chamados/models.py:789 |
| 2307 | 2 | JA FAZ | Migração única | chamados/services/fio.py:2932 |
| 2307 | 3 | FECHAR | S160 compartilhado | disputa_emissao.py:171 |
| 2307 | 4 | JA FAZ | Ordem global de travas | chamados/models.py:3264 |
| 2307 | 5 | FECHAR | Instante capturado uma vez | vigiar_fio_morto.py:160 |
| 2308 | Lei B | FECHAR | Absorvida pela E4A-2 | BACKLOG.md:2644 |
| 2310 | i | JA FAZ | Porta HE disponível | ponto/portas/he.py:187 |
| 2310 | ii | FECHAR | Medição concluída | RELATO-ARQUIVO.md:44906 |
| 2311 | Madrugada | LISTA AO DP | Destino determinado pelo corte | CORTES.md:3698 |
| 2312 | DiaPago | FECHAR | Zero divergências atribuídas ao campo | RELATO-ARQUIVO.md:60192 |
| 2313 | Col741 | LISTA AO DP | Cadastro sem vínculo, dano exportado sem prova | cadastro_realidade.py:771 |
| 2317 | Ausência | ESPERA PALAVRA | Pergunta de desenho pendente | RELATO-ARQUIVO.md:44996 |
| 2319 | Feriado | JA FAZ | Opção vigente respeitada | RELATO-ARQUIVO.md:44981 |
| 2321 | Retratada | JA FAZ | Quatro leitores atendidos | marcacao_exibida.py:4 |
| 2322 | 1 | FECHAR | Corrida possível sem caso comprovado | app/api/views.py:1585 |
| 2322 | 2 | FECHAR | Exposição futura sem caso comprovado | app/api/views.py:1632 |

**Nenhuma obra independente abre.** Não há pedido de construtor habilitado nesta entrada. CLAUDE.md:263-283.

## 01/01 18:38 · sessao 93b24536a0ba · ENTRADA-LOTE54-0101 · leitura · origem=Code

RESUMO: achado | proximo: nenhuma | onde: app/core/tests/test_selo_teste_sem_relogio.py:33

**ENTRADA-LOTE54-0101 — 01/01/2027**

O anexo está reproduzido no pedido e corresponde às linhas de `app/docs/BACKLOG.md:2324–2359`. O arquivo avulso não existe na cópia e o HEAD informado não pôde ser confirmado [nao verificado]. Uma janela de leitura do CLAUDE.md excedeu o limite pedido em 14 linhas.

Regra geral: abaixo de 10 pessoas e sem dinheiro errado exportado, lista ao DP ou aviso. Dependência de juiz em obra vira fatia da dona. Teto das entradas encerradas: zero voltas. Motor v2, gravado exportado, escala, vínculo e migrations ficam reservados ao Ronald. CLAUDE.md:123,176,193,259–283; app/docs/LEIS.md:124,127.

**Conferência e sondas de somente leitura**

Nas sondas abaixo, repetir para `(mes,ano)=(12,2026),(1,2027)`. Contar pares distintos pessoa/dia e pessoas distintas. `competencia_do_fato(colaborador,dia)` determina a competência da empresa. Resultados atuais [nao medido]. Os exemplos hipotéticos demonstram o código. Ocorrência em produção [nao verificado]. app/ponto/services/fechamento.py:2015–2023.

- **2324 — Classe D.** Dona encerrada em 18/12. O recorte por empresa já funciona. O teste do carimbo ainda compara com `censo()` sem recorte; com uma célula dentro e outra fora, espera 2, alarme correto 1. Exemplo congelado em 13/11 às 12h. Importação privada e universos distintos permanecem. app/docs/BACKLOG.md:2560; app/chamados/tests/test_o261_vigia_fio.py:204–241,950; app/chamados/management/commands/vigiar_fio_morto.py:81,193–207.
- C11/C12 ainda absorvem exceções com registro. `um_dono_por_dia` ainda não corta a carga em ontem. Dano, tempo de parede e exemplo real [nao verificado]. app/escala/services/cadastro_realidade.py:1105–1129,1350–1388. Cruzamento com livro dos toques pelo `vigiar_fio_morto.py`.
- Sonda Classe D: com o mesmo `agora`, comparar `censo(None,agora=agora,limite=CelulaDia.objects.count())` e `censo(_em_operacao(None),agora=agora,limite=CelulaDia.objects.count())`. Consultar `CelulaDia.objects.filter(pk__in=ids_da_diferenca).values_list('colaborador_id','data')`. Medir também o tempo de `lista(agora=agora)` e comparar suas assinaturas C11/C12 com os respectivos leitores. app/chamados/services/vigia_fio.py:282–304,442–447; app/escala/models.py:1978–1986; app/escala/services/cadastro_realidade.py:1015,1105–1120.
- Corte CORTE-LU2-07-EMPRESA-1: autoriza o vigia a ler o cadastro, registra os demais sítios sem construção. `EMPRESAS=(2,3,4)` permanece. Sem prazo final escrito. **Autoriza migrar os leitores restantes para `Empresa.em_rollout`?** app/docs/CORTES.md:941; app/docs/BACKLOG.md:2580; app/config/crons.py:17.
- **2325 — absorvida.** Os 886 dias de 22/11 motivaram o atalho anterior. Desde 25/12 a Central soma as competências abertas numa pílula. Medida registrada: 1.686 pendências, 581 pessoas, em 25/12. Corte HE-NA-CENTRAL-UMA-PILULA, uma volta, até 26/12 às 18:58. Smoke pessoal pendente. app/docs/BACKLOG.md:2325; app/docs/CORTES.md:2101–2112; app/ponto/services/gestao_he.py:515–565.
- **2326.1–4.** Hoje, `ano=2101` recebe default 2027; carga às 10h com 2 pendências e decisão às 10h01 pode deixar o número antigo, mas a gaveta às 10h02 relê 1; staff sem ambas as permissões alternativas recebe zero atalhos; data do mapa passa pela função canônica. app/core/sanitiza.py:33; app/ponto/views.py:923–944; app/chamados/views.py:921–944; app/ponto/services/gestao_he.py:98–109,528.
- **2326.5–8.** Travessão e revogação têm provas; reemissão específica [nao verificado]. Duas empresas com zero geram uma linha representativa conforme corte. Relatórios anuncia 12/2026 e abre 12/2026. Os 930 dias da comp. 10 continuam destinados ao DP. app/chamados/tests/test_atalho_he_na_central.py:366–394,493–498; app/ponto/services/gestao_he.py:536–553; app/templates/relatorios/index.html:115,128; app/docs/BACKLOG.md:2326.
- Sonda HE: para cada empresa visível, `foto,_=he_pendente_lavrado.ler(e,mes,ano)`; excluir `competencia_entregue(e.pk,mes,ano)`; montar `V=estado_por_dia([c['colab'] for c in foto['colabs']],date.fromisoformat(foto['data_ini']),date.fromisoformat(foto['data_ref']))`; contar `{(c['colab'],d['data']) for c in foto['colabs'] for d in c['dias'] if estado_do_dia(V,c['colab'],d['data'])=='sem_decisao'}`. Somar `d['minutos']` desses mesmos dias. Repetir para comp. 10. app/inteligencia/models.py:81–96; app/ponto/models.py:1327–1374; app/ponto/services/he_pendente_lavrado.py:99–117,313–346.
- **2327.1–4.** `sem_retrato` voltou a ter leitor; recortes alimentam a soma. Exemplo hipotético 01/01 às 10h: selo A=1/B=2 mostra 3, título abre A=1, links individuais resolvem. Foto com um erro e zero linhas mostra 0; Gestão HE já avisa. Área menor de toque permanece; dano [nao verificado]. Medida 20/12: 16 retratos, zero com erros. app/templates/chamados/partials/_he_da_central.html:3; app/ponto/services/gestao_he.py:522–565; app/templates/relatorios/index.html:115–130; app/templates/ponto/gestao_he.html:58; app/docs/BACKLOG.md:2327.
- Para erros da foto, contar `f['erros']` em `he_pendente_lavrado.ler(e,mes,ano)` quando positivo; JSON não identifica os dias dos erros. Histórico de cliques, permissões durante o clique e tamanho da área tocada [nao verificado]. Saldo do cartão aguarda próxima mexida; corte atual exclui o cartão. Central cruza PILULA-UMA-MEDIDA pelo `painel_gestao.html`. app/ponto/services/he_pendente_lavrado.py:146–183; app/docs/CORTES.md:2114,4404.
- **2328 — itens 1 e 2 pousados.** Carga e atualização de 45 segundos usam o mesmo montador; plataforma conta o recorte inteiro. Exemplo 01/01 09h, batida 29/12 09h: linha mantém estado ativo. Medida 25/12: 551/551 iguais, APP 499, iOS 40. Corte cumprido, teto duas voltas; falta smoke do Ronald. app/colaboradores/painel_cell.py:16–28; app/colaboradores/services/situacional.py:50–84; app/docs/BACKLOG.md:2328; app/docs/CORTES.md:2031–2043.
- Sonda 2328: `montar_situacional(colaboradores_em_operacao(),corte_do_periodo('7d',agora),agora)` e `plataformas_do_recorte` no mesmo recorte; comparar montagem integral e individual. Contar batidas por `Batida.objects.filter(colaborador__in=colaboradores_em_operacao(),timestamp__year=ano,timestamp__month=mes)` com `TruncDate('timestamp')`. Estados pretéritos dos aparelhos [nao verificado]. app/colaboradores/services/situacional.py:70–84,126; app/ponto/models.py:26–28.
- **2330 — ainda possível.** Hipótese 01/01 às 08h, motivo sem pergunta, cria zero perguntas e envia um push; correto seria zero push. Medida 13/12: zero casos em três aberturas. Sonda `DisputaSupervisao.objects.filter(aberta_em__date__range=(ini,fim),perguntas__isnull=True).values_list('colaborador_id','aberta_em')`; identifica aberturas candidatas, envio efetivo [nao verificado]. app/chamados/services/disputa_emissao.py:334–388,768–783; app/chamados/models.py:1988–2006,3040–3054; app/docs/BACKLOG.md:2330.
- **2331 — permanece.** Batida hipotética criada 01/11 07h e reaplicada 01/01 08h: vigia dos últimos 45 dias vê zero em vez de uma candidata. Medida 13/12: cinco batidas, cinco pessoas, sem dinheiro. Sonda `Batida.objects.filter(origem='disputa_s84_retro',aprovada=True,retratada_em__isnull=True,pergunta_origem__materializada_em__date__range=(ini,fim),criado_em__lt=F('pergunta_origem__materializada_em'))`; recortar as criadas fora da janela do vigia. Cruzamento livro dos toques deve ser conferido antes de qualquer cura. app/ponto/models.py:84; app/chamados/services/materializacao.py:1815–1819; app/ponto/management/commands/vigia_plantio_overnight.py:74–95; app/docs/BACKLOG.md:2331.
- **2332 — defeito de selo vivo.** Um método congelado às 00h de 01/01 esconde outro método com relógio solto: zero achados em vez de um. Medida 28/12: 72/800 arquivos, mais dois registrados. Não há população de pessoas/dias em produção para esse teste. ESMERIL-V2 só abriu leitura em 29/12; construção depende de outra palavra, sem data final. Teto proposto: uma volta. **Autoriza conferir relógio por método no selo?** app/core/tests/test_selo_teste_sem_relogio.py:32–45; app/docs/BACKLOG.md:2332; app/docs/CORTES.md:3751.
- **2333 — quadro publicado**, cinco classes e aproximadamente 33 campos. Construir tipos e propriedades cruza motor novo (`app/ponto/calculador`) e PIRAMIDE-DOS-JUIZES (`app/core/juizes.py`). Consulta única sem predicado por família [nao verificado]. Corte ESMERIL-V2-PROPRIEDADES registrou Hypothesis em 28/10; 29/12 soltou somente leitura. Teto de construção [nao verificado]. **Autoriza construir os tipos e propriedades após conferir o quadro?** app/docs/BACKLOG.md:2333; app/docs/CORTES.md:840,3751.
- **2335 — absorvida** por DIA-DA-BATIDA-JUIZ-UNICO e MOTOR-LE-O-TURNO. L-085 já determina dia do início. Em 29/12 os 14 lugares do v2 foram destinados à troca pelo v3 e três do fechamento ao pacote correspondente; outros seis aguardam palavra. app/docs/BACKLOG.md:2335; app/docs/LEIS.md:119; app/docs/CORTES.md:3749.
- **2336 — divergência ainda existe.** Hipóteses: 31/12 às 23:59:59.500, `dia_do_colab` inclui zero batidas em vez de uma; 01/01 às 00h, `abriu_nao_bateu` inclui uma no dia anterior em vez de zero. Ausências e férias já têm borda inclusiva. Ordem de substituição tem divergência na igualdade do instante. app/ponto/services/dia_do_colab.py:57–62; app/ponto/services/abriu_nao_bateu.py:169–174; app/ponto/turnos.py:3031–3072,3151–3155; app/ferias/services.py:49–70; app/ponto/models.py:1202–1208.
- Sonda borda: para cada dia `d`, `z` é meia-noite local seguinte. `batidas_apuraveis(None).filter(timestamp__gt=z-timedelta(seconds=1),timestamp__lt=z)` e `.filter(timestamp=z)`; contar pessoa/dia e comparar com os leitores. Para ordens, procurar `Exists` de outra ordem ativa do mesmo `substituto_id` com `data_inicio=OuterRef('data_fim')`, excluindo o próprio PK. Dano [nao medido]. Cruza livro/ESMERIL-V2 pelos leitores `app/api/views.py:582` e `app/api/views_core.py:560`. app/ponto/models.py:26–27,1102–1119; app/ponto/utils.py:223–227.
- **2337 — erro de contador vivo.** Hipótese 01/01, folga com ausência abonadora de zero minutos: soma um dia previsto em vez de zero. `_diferente` ainda equipara zero e `None`. Medida 17/12: 507/1.712 mensais divergentes; zero TXT simulado diferente registrado. app/ponto/services/dia_pago.py:400–419; app/ponto/services/fechamento.py:1363; app/ponto/portas/regen_exportada.py:368–372; app/docs/RELATO.md:1247.
- Sonda O155: `FechamentoMensal.objects.filter(ano=ano,mes=mes).select_related('colaborador__empresa')`; para cada fechamento, `(ini,fim)=janela_fechamento(mes,ano,f.colaborador.empresa)` e `CelulaDia.objects.filter(colaborador_id=f.colaborador_id,data__range=(ini,fim),trabalha=True).count()`; comparar com `f.dias_previstos`, distinguir `None` de zero. Contar pessoas e soma das diferenças em dias; identificação de datas individuais pelo mensal agregado [nao verificado]. app/ponto/models.py:451; app/escala/models.py:1978–1986.
- O155 estacionada pelo O155-B-1712-1120, literal em CORTES [nao verificado]. Em 23/12 a O50 encerrou com 214 células de quatro pessoas em lista ao DP antes do fechamento da 12. Limpeza efetiva [nao verificado]. Teto pendente. **A lista foi limpa e autoriza retomar o contador do O155?** Tocar exportada ou escala exige `!`. app/docs/BACKLOG.md:1627; app/docs/CORTES.md:1615; CLAUDE.md:193.
- **2345/2346 — BO.** Original absorvido em 18/12. V2 registrou zero itens fechados em 06/11. Item 02 sem caso suficientemente identificado; 03 tinha lote síncrono e a obra do job foi encerrada; 05 GPS ausente já permite gravar, preservadas as recusas legais. Dia, hora e resultado individual atuais [nao verificado]. app/docs/BACKLOG.md:2343,2345–2346; app/docs/RELATO-ARQUIVO.md:47532; app/chamados/views_cobrar.py:343–377; app/api/views_core.py:406–426,662–669.
- Sondas BO 03/05: `LogAuditoria.objects.filter(acao='validou_lote_tela',criado_em__date__range=(ini,fim))` conta atos, sem pessoa/dia individualizável; para GPS, `Batida.objects.filter(origem='app').select_related('colaborador__empresa')`, selecionar `not tem_gps(b.latitude,b.longitude)` e agrupar dia local/competência. Recusa sem batida gravada [nao verificado]. Cruza livro dos toques e ESMERIL-V2 em `app/api/views_core.py`. app/core/models.py:349–373; app/ponto/models.py:26–61; app/ponto/geofence.py:126–140.
- **BO 07/09:** continuam na conferência O261/E4B, pela porta existente; 08 teve atestado aprovado sem divergência provada. Sonda 07/09 `censo_alcance(competencia=(mes,ano),limite=10**9,agora=agora)['alcance_dias']`, comparar com `ato_do_dia`; 08 `DiaPago.objects.filter(mes=mes,ano=ano,tipo='dia',versao='motor',minutos_previstos__gt=0,minutos_abonados=0)` com `ausencias_do_periodo(p.colaborador,p.data,p.data,para='folha').filter(tipo='atestado').exists()`. Candidatos, não dano confirmado. app/chamados/services/vigia_fio.py:524–541; app/chamados/management/commands/backfill_fio_morto_e4b.py:85–119; app/ponto/models.py:317–357; app/ponto/turnos.py:2733–2759.
- **BO 10/11/12.** Troca recíproca já tem tela, porta e serviço desde 24/12; tipo da troca original [nao verificado]. Cadastro tem lista existente. Sondas `CartaPermuta.objects.filter(status='aprovada')`, conferir `permuta_viva_do_dia(colaborador_id,data)`; `dias_na_lista(lista(agora=agora,falha_da_c5_sobe=True))`, selecionar dono `CADASTRO`. Corte específico de O10-C/LOTE-VALIDAR em CORTES [nao verificado]. app/ponto/urls.py:60–63; app/ponto/portas/celula.py:1247–1285; app/ponto/models.py:930–958; app/escala/services/cadastro_realidade.py:1417–1440; app/docs/CORTES.md:1920–1933.
- **2348/2349.** Censo encerrado em 06/11, 44 grupos/pares. Duas curas registradas. Férias: exemplo sintético 02/12 às 09h e 09h01, saldo concedido 30; primeira chamada reduz para zero, segunda recusa e mantém zero. Antes reduziria para −30. Sonda `com_soma_agendada(PeriodoAquisitivo.objects.all()).exclude(soma_agendada=F('dias_concedidos'))`, cruzar `AgendamentoFerias` por `periodo_aquisitivo_id`, `data_inicio__lte=fim,data_fim__gte=ini`, contar interseção pessoa/dia. Resíduo não prova duplicação. app/docs/BACKLOG.md:2348–2349,2602; app/ferias/services.py:100–127,636–706; app/ferias/models.py:120–133,310–321.
- **2357 — fechado sem prova nova.** Três dias de outubro de col451, horas [nao verificado]. Vigia e E4B leem o juiz da tarefa; E4B seleciona dias sem porta. Sonda `censo_alcance` acima, selecionar rota `porta_fila` e confrontar `ato_do_dia(...,pela_guarda=True)` com `registrar_decisao`. Cruzamento direto com livro dos toques em `vigiar_fio_morto.py`. app/docs/BACKLOG.md:2357; app/chamados/management/commands/backfill_fio_morto_e4b.py:80–119.
- **2359 — fechado sem prova.** col298 em 31/10 tinha furo e abono positivo no registro. Horário e dano [nao verificado]. Geometria do furo pode coexistir com abono. Sonda `DiaPago.objects.filter(ano=ano,mes=mes,tipo='dia',versao='motor',furo_apurado=True,minutos_abonados__gt=0).values_list('colaborador_id','data').distinct()`; conferir declaração pela cobertura oficial. Cura de dinheiro exportado ou motor exigiria `!`. app/docs/BACKLOG.md:2359; app/ponto/models.py:363–376; app/docs/LEIS.md:89,127.

**Fecho**

| BACKLOG | Item | Saída | Motivo | Arquivo:linha |
|---|---|---|---|---|
| 2324 | Oráculo | FECHAR | Falha de prova, alarme já recorta corretamente | app/chamados/tests/test_o261_vigia_fio.py:950 |
| 2324 | Cadastro/privado | ESPERA PALAVRA | Corte registra leitores restantes | app/docs/CORTES.md:941 |
| 2324 | Carimbo | FECHAR | Universos têm finalidade declarada, dano sem prova | app/chamados/services/vigia_fio.py:282 |
| 2324 | C11/C12 | FECHAR | Falhas registradas, impacto não medido | app/escala/services/cadastro_realidade.py:1109 |
| 2324 | Tempo | FECHAR | Sem tempo medido correspondente | app/docs/BACKLOG.md:2324 |
| 2324 | Dono/dia | FECHAR | Borda suspeita, erro de produção sem prova | app/escala/services/cadastro_realidade.py:1382 |
| 2325 | Competência | JA FAZ | Pílula única soma competências abertas | app/ponto/services/gestao_he.py:515 |
| 2326 | 1 | JA FAZ | Ano higienizado | app/ponto/views.py:944 |
| 2326 | 2 | FECHAR | Gaveta lê situação atual | app/chamados/views.py:937 |
| 2326 | 3 | JA FAZ | Pílula e porta têm guarda | app/chamados/views.py:930 |
| 2326 | 4 | JA FAZ | Chave consultada pela função oficial | app/ponto/services/gestao_he.py:530 |
| 2326 | 5 | FECHAR | Saldo de teste sem dano demonstrado | app/chamados/tests/test_atalho_he_na_central.py:493 |
| 2326 | 6 | JA FAZ | Zero representativo previsto | app/ponto/services/gestao_he.py:536 |
| 2326 | 7 | JA FAZ | Atalho abre competência anunciada | app/templates/relatorios/index.html:128 |
| 2326 | 8 | LISTA AO DP | Competência antiga fora do recorte | app/docs/BACKLOG.md:2326 |
| 2327 | 1 | JA FAZ | Retrato e recorte têm leitores | app/ponto/services/gestao_he.py:556 |
| 2327 | 2 | FECHAR | Links separados disponíveis, próxima mexida prevista | app/docs/BACKLOG.md:2327 |
| 2327 | 3 | FECHAR | Zero retratos com erro na medida | app/docs/BACKLOG.md:2327 |
| 2327 | 4 | FECHAR | Área de toque sem dano medido | app/docs/CORTES.md:2114 |
| 2328 | 1 | JA FAZ | Montador compartilhado | app/colaboradores/painel_cell.py:16 |
| 2328 | 2 | JA FAZ | Contagem integral do recorte | app/colaboradores/services/situacional.py:70 |
| 2330 | Push | FECHAR | Zero ocorrências nas três aberturas medidas | app/docs/BACKLOG.md:2330 |
| 2331 | Reaplicação | FECHAR | Cinco pessoas, sem dinheiro | app/docs/BACKLOG.md:2331 |
| 2332 | Selo | ESPERA PALAVRA | Corte libera leitura do ESMERIL-V2 | app/docs/CORTES.md:3751 |
| 2333 | Semântica | ESPERA PALAVRA | Quadro registrado, ferramenta aguarda autorização | app/docs/CORTES.md:840 |
| 2335 | Dia do turno | FECHAR | Absorvida pela DIA e motor | app/docs/BACKLOG.md:2335 |
| 2336 | Borda | FECHAR | Divergência de código sem dano medido | app/ponto/services/dia_do_colab.py:57 |
| 2337 | Previsto | ESPERA PALAVRA | O155 estacionada, condição pendente | app/docs/BACKLOG.md:1627 |
| 2345 | BO original | FECHAR | Substituída pela V2 | app/docs/BACKLOG.md:2345 |
| 2346 | 02 | FECHAR | Queixa sem caso identificável | app/docs/RELATO-ARQUIVO.md:47532 |
| 2346 | 03 | FECHAR | Obra de lote encerrada | app/docs/BACKLOG.md:2343 |
| 2346 | 05 | JA FAZ | GPS ausente permite gravar | app/api/views_core.py:662 |
| 2346 | 07 | FATIA DE O261 | Conferência E4B permanece na dona | app/docs/BACKLOG.md:2784 |
| 2346 | 08 | FECHAR | Atestado aprovado, divergência não provada | app/docs/RELATO-ARQUIVO.md:47532 |
| 2346 | 09 | FATIA DE O261 | Mesma régua de alcance | app/docs/BACKLOG.md:2346 |
| 2346 | 10 | JA FAZ | Porta de permuta já disponível | app/ponto/urls.py:60 |
| 2346 | 11 | LISTA AO DP | Cadastro tem saída própria | app/escala/services/cadastro_realidade.py:1417 |
| 2346 | 12 | LISTA AO DP | Cadastro tem saída própria | app/escala/services/cadastro_realidade.py:1417 |
| 2348 | Censo | FECHAR | Censo cumprido, achados encaminhados | app/docs/BACKLOG.md:2348 |
| 2349 | Férias 2x | JA FAZ | Segundo cancelamento recusado sob trava | app/ferias/services.py:636 |
| 2357 | Vigia/ato | FECHAR | Arquivado, sem caso atual provado | app/docs/BACKLOG.md:2357 |
| 2359 | Furo/abono | FECHAR | Sem dano atual demonstrado | app/docs/BACKLOG.md:2359 |

**Nenhuma OBRA independente abre.** As duas fatias de O261 aguardam a dona, sem novo teto concedido, e eventual escrita em exportada exige `!`. CLAUDE.md:193,271–283; app/docs/BACKLOG.md:2346,2645.

_3113 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
