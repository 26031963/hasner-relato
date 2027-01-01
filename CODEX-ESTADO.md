# CODEX-ESTADO

> Ultima resposta processada: **01/01/2027 17:56** · publicado em **01/01/2027 17:56** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 01/01 17:56 · sessao f0338bc78d6b · PILULA-UMA-MEDIDA · verificador · origem=Code

RESUMO: verde | fila 2 | proximo: suíte do comboio | onde: app/chamados/tests/test_chamado_no_modelo.py:88

1. **Quadro a quadro**, comparando com o anexo x_1:
- Cabeçalho, identificação, situação, urgência, datas, Voltar, troca de plantão e Meu Atendimento preservados. `app/templates/chamados/detalhe_local.html:11-68`
- Descrição, atualizações, autores, horários e PDF preservados. `app/templates/chamados/detalhe_local.html:73-114`
- Escala, agenda, horários e folgas continuam disponíveis ao titular nas condições anteriores. `app/templates/chamados/detalhe_local.html:117-182`
- Ausência, comprovante, endereço de validação, exceção, GPS e advertências preservados. `app/templates/chamados/detalhe_local.html:185-253`
- Disputa, perguntas, reabertura, espelho e resposta preservados, com os ajustes autorizados. `app/templates/chamados/detalhe_local.html:256-394`

2. **Formulários.** Mesmos destinos, ações, campos e confirmações. Para gestor de outra área, os dois controles impedidos viraram avisos, sem formulário. `app/templates/chamados/detalhe_local.html:218-229,274-291`

3. **Competência correta.** Usa a data local, empresa do colaborador e mês/ano do fim da janela. A única consulta adicional identificada busca o corte da empresa. `app/chamados/services/acoes_chamado.py:565-576`, `app/ponto/janelas.py:36-75`
- A escolha manual continua chegando ao gerador do PDF. `app/relatorios/views.py:1048-1064`

4. **Disputa.** A frase nova é verdadeira. O cálculo inclui a pessoa e o fechamento pode ser gravado. Furos do espelho ainda podem reter a exportação. `app/ponto/services/fechamento.py:820-823`, `app/ponto/models.py:497-508`

5. **Cores.** Recusas de escala, agenda, GPS e autorização com advertência ficam vermelhas, inclusive no hover. Demais envios azuis. `app/templates/chamados/detalhe_local.html:135,176,245-247`, `app/static/css/hasner-ponto.css:378-410`

6. **Fila 1.** O navegador conferiu larguras, campos, rolagem e ações nas três resoluções. Texto excepcionalmente comprido, cor efetivamente renderizada no hover e toque nativo [nao verificado]. `app/chamados/tests/test_chamado_no_modelo.py:91-137`

7. **Aplicativo.** Meu Atendimento pode encaminhar ao detalhe pelos arquivados. A API entrega situação e rótulo em JSON. Leitura da classe HTML pelo aplicativo nativo [nao verificado]. `app/templates/chamados/partials/_meus_arquivados.html:11-12`, `app/api/views.py:1142-1155`
- **Fila 2.** A prova força a casca do aplicativo no teste. O detalhe continua herdando `base.html`, como antes. `app/chamados/tests/test_chamado_no_modelo.py:88-107`, `app/templates/chamados/detalhe_local.html:1`

8. **CSS.** Todas as regras acrescentadas estão restritas a `#chamado-aberto`. `app/static/css/hasner-ponto.css:406-432`

9. **Teto.** Pelo anexo x_1, 176 linhas brutas de produto, até 174 descontando os dois condicionais deslocados. Teste 139/140. `app/templates/chamados/detalhe_local.html:218,275`, `app/chamados/tests/test_chamado_no_modelo.py:138`, `app/api/tests/test_rotulo_da_espera_no_app.py:85`

**Prova fornecida:** cura verde e 14 defeitos plantados detectados. `x_5_placar.txt:1-15` [nao verificado]

A cópia não contém histórico Git. Comparação realizada pelo patch fornecido. Fotos de antes e depois [nao verificado].

## 01/01 17:55 · sessao 391de602decf · PILULA-UMA-MEDIDA · verificador · origem=Code

RESUMO: verde | fila 3 | proximo: suíte do comboio | onde: app/core/tests/test_configuracoes_no_modelo.py:24

1. Os 21 itens preservam ordem, endereços e condições de acesso, conforme o patch fornecido. app/templates/core/config/hub.html:13-70.
2. Nenhum texto ou link desapareceu. Os quatro emojis ganharam ícones equivalentes. app/templates/core/config/hub.html:11-65.
3. Capítulo 11 e índice removidos. Os demais mantêm seus números e endereços. A busca na cópia não encontrou referências restantes a `#s11`. app/templates/core/manual.html:56-59,305.
4. O placar confirma a grade nas três resoluções, nas duas cascas, com mouse e teclado. Corte de texto e igualdade das alturas sem ajuste de espaçamento [nao verificado]. app/core/tests/test_configuracoes_no_modelo.py:22-45.
5. As três regras novas estão restritas ao identificador exclusivo da capa. app/static/css/hasner-ponto.css:442-444.
6. Teto respeitado. Entram 18 linhas de produto e 50 de teste, pelo patch fornecido. app/templates/core/config/hub.html:5, app/static/css/hasner-ponto.css:442, app/core/tests/test_configuracoes_no_modelo.py:1-49, app/chamados/tests/test_rotulo_do_estado_nos_leitores.py:160.

Fila, sem bloqueio

- A prova de altura comprime as letras em 1px e não confere todos os possíveis encobrimentos. app/core/tests/test_configuracoes_no_modelo.py:22-26.
- O perfil de TI é simulado por injeção de contexto. app/core/tests/test_configuracoes_no_modelo.py:38.
- A casca do aplicativo é forçada pelo teste. Essa limitação já existia na herança do template. app/core/tests/test_configuracoes_no_modelo.py:40-43, app/templates/core/config/hub.html:1.

Placar fornecido verde, com os oito defeitos plantados detectados. Conferência independente do placar, fotos e comparação via Git [nao verificado]. [nao verificado]

## 01/01 17:54 · sessao 488e8f317659 · ENTRADA-LOTE49-0101 · leitura · origem=Code

RESUMO: achado | proximo: VIGIA-RETESTE-SEGURO, contrato de uma volta | onde: app/core/esteira_vigia.py:750

O anexo foi conferido contra `app/docs/BACKLOG.md:2133-2181`. O arquivo avulso `x_1_linhas.md` e a confirmação do hash pelo Git estão [nao verificado].
**Regra de decisão.** Menos de dez pessoas e sem dinheiro exportado errado significa lista ou aviso. Juiz em obra significa fatia. Teto zero para entradas encerradas. CLAUDE.md:260-283. Motor, escala, vínculo e gravado exportado exigem !, CLAUDE.md:193-195.
**Sondas comuns.** Para cada `(m,a)` em `[(12,2026),(1,2027)]` e empresa `emp`, usar `i,f=janela_fechamento(m,a,emp)`. Contar `N(S)=(len({c for c,d in S}),len(set(S)))` sobre pares pessoa/dia. `ponto/janelas.py:66-69`. Resultados em produção [nao medido].
`C=CelulaDia.objects.filter(colaborador__empresa=emp,data__range=(i,f))`. `G=DiaPago.objects.filter(colaborador__empresa=emp,mes=m,ano=a,tipo='dia',versao='motor')`. Campos conferidos em `escala/models.py:1978-2077`, `ponto/models.py:319-355`.
Para sondas do motor, iterar `c` em `universo_da_competencia(m,a,emp.pk)`, obter `A=autoridade_do_periodo(c,i,f,competencia=(m,a))`, `R=A.resultado`, `ps=R.periodos+R.periodos_ft`. Usar `d(p)=R.dia_da_jornada.get(id(p))`. Executar futuramente com conexão somente leitura. `ponto/services/fechamento.py:511`, `ponto/services/espelho.py:1057-1288`.

- **2133.** Vivo em três leitores. Tipo desconhecido em dia previsto de 480 min pode suprimir falta, ficar sem efeito ou aparecer ABONADO. A precedência já recusa tipo sem faixa. Correto, encaminhar ao DP para classificação. 05/11, seis registros, três aprovados, zero em aberta. Sonda `Ausencia.objects.filter(data__lte=f).filter(Q(data__gte=i)|Q(data_fim__gte=i)).exclude(tipo__in=codigos_validos())`, expandir cobertura por dia/status e contar. `ponto/services/fechamento.py:929-954`, `efeito_ausencia.py:52-63`, `dia_decidido.py:521-534`, `ponto/precedencia.py:96-109`, `ponto/models.py:759-819`, `BACKLOG.md:2133`.
- **2142.** Duplicação permanece. Exemplo sintético 01/12, 10:00:01 e 10:15:59, distância 15min58s: grade fora da rajada, cluster aceita 15 min pelo HH:MM. 20/12, zero divergência em 72 pares comparáveis. Sonda em `C`, com lâmpada apagada e órfãs com instante, comparar `bool(_em_rajada(xs,lambda x:x))` com `bool(_leitura_da_celula(cel))`, `xs` são instantes ordenados em minutos. Excluir retorno `None`. `escala/orfa_classe.py:16-24,84-93`, `ponto/services/cluster_espurio.py:16-38`, LEIS.md:148.
- **2146.** Absorvida por 858b5d7a. Atestado de 720 min já sai inteiro pela porta `cobre_parte_do_dia`, que exige `0<minutos<480`. 30 linhas da comp11, dry de 28 mudanças e duas puladas. Apply e segunda rodada [nao verificado]. Sonda `cobertura_ausencia_periodo(c,i,f,para='folha').items()`, contar divergência `bool(a.minutos)!=cobre_parte_do_dia(a)` nos tipos pagos e falta de um dia com `a.minutos!=minutos_previstos_do_dia(c,d)`. `ponto/turnos.py:2807-2824,3001-3039`, `escala/utils.py:2428`, `BACKLOG.md:2146-2148`.
- **2151(1).** Quadro por classe já existe, 477 dias na comp11, medido 17/12. Sonda `N((cel.colaborador_id,cel.data) for cel in C for r in sobras_da_ata(cel.ata or {}))`, estratificar `r['razao']`. Horários individuais [nao verificado]. `escala/services/leitor_celula.py:254-274`, `ponto/services/cartorio.py:818-839`, LEIS.md:124.
- **2151(2).** 175 dias sem trabalho na comp11. A porta Decidir HE já existe. Sonda `N((cel.colaborador_id,cel.data) for cel in C if dia_sem_trabalho(cel) and sobras_da_ata(cel.ata or {}))`. `chamados/juizes.py:529-546`, `templates/ponto/espelho.html:204`, `ponto/portas/he.py:187`.
- **2151(3).** Uma marca com tipo oposto pode ocupar posição legítima. A grade preserva papel e tipo real. A sonda de candidatos é `C` com lâmpada E, `tipo_real=='S'` e `estado_da_lampada(l) is True`. Erro de número [nao medido]. Eventual cura do pareamento pertence ao O280. `escala/utils.py:315-329,648-699`, LEIS.md:158.
- **2151(4).** Tela já pousada. Mostra ação para decidir HE e tratar sobra. Sonda do item 1 por razão. Sem defeito adicional demonstrado. Se alterar a view, cruza o livro em `ponto/views.py`. `templates/ponto/espelho.html:204-210`, BACKLOG.md:2533.
- **2152.** Rótulo ainda usa somente data de demissão. Exemplo sintético, 20/12, demissão futura: uma pessoa ativa aparece desligada. Sonda `u=dias_que_seguram(emp,m,a,hoje=timezone.localdate())`, contar `(cid,d['data'])` para `cid,(_,dias)` em `u['dias'].items()` quando `bool(u['colabs'][cid].data_demissao)!=esta_desligado(u['colabs'][cid])`. O teste citado ainda compara resposta com a função. Sem número errado medido, triagem 17/12. `folha/views.py:706-779`, `colaboradores/services/desligamento.py:29-49`, `api/tests/test_falta_na_resposta.py:48-52`.
- **2157, marca e borda.** A marca única pousou em 22/11, duas cascas verdes. Ramo2 passou a respeitar o dia do turno, com guarda de cobertura e vínculo. Caso do corte 20/11: 240+300=540 min pertencem ao feriado, inclusive 06–11 de 21/11. Sonda nos pares de `turnos_do_colab(c,i,f)`, folga entre pares inferior a seis horas e feriado no vínculo do dia, comparar `G` nos dois dias. A1-A5/R1-R8 individualmente [nao verificado]. `colaboradores/services/feriado_do_posto.py:182-225,307-373`, `ponto/motor_calculo_v2.py:2833-2860`, CORTES.md:1015.
- **2157, P4.** Ainda espera mapa de travas e contrato. Sonda por dia, `vinculos_divergentes_da_marca_do_posto(hoje=d)['pks']`, cruzar com `vinculos_que_seguem_a_marca(hoje=d)` e `eh_feriado_do_posto(ec.posto,d)`, contar `(ec.colaborador_id,d)`. Cadastro atual, história [nao verificado]. Exige ! de vínculo. Corte 20/12, sem prazo fixo, só libera depois de leitura e contrato. Ronald autoriza construir P4 após o mapa e o contrato? `colaboradores/services/feriado_do_posto.py:211-240`, CORTES.md:1192.
- **2158.** Arquivada sem prova em 18/12. Quatro dias, três pessoas, 28/11. Sonda `C.filter(origem='gerada',trabalha=False)`, consultar vínculo histórico, feriado do posto e turno fechado desse dia pela função `turnos_do_colab`. Horas e erro residual [nao verificado]. Cadastro vai ao admin, rubrica ao DP. Proibido editar célula/escala por código. Reabre somente com caso real. BACKLOG.md:2158, CORTES.md:1094.
- **2165, porta e C20.** Feita em 18/12. A porta confere todos os donos antes da gravação, entrega colaborador relido ao juiz, estampa apenas para cache. Censo 23/11, 43 portas e 654 funções. Sonda de alcance `DecisaoPergunta.objects.filter(pergunta__colaborador__empresa=emp,pergunta__data_evento__range=(i,f)).values_list('pergunta__colaborador_id','pergunta__data_evento')`. Trava histórica não persistida, violação [nao medido]. `chamados/models.py:2341-2343,5330-5369`, `chamados/juizes.py:1183-1197,1260-1269`, CORTES.md:1004.
- **2166.** Ainda pode errar. Exemplo sintético 20/12, 10h, reaparece uma resposta sem veredito sob trava. X aborta o lote, Y recusa aquela disputa e continua a pauta. Sonda de alcance `r=medir(emp.pk,m,a)` e `PerguntaDisputa.objects.filter(disputa_id__in=r['disputas'],data_evento__range=(i,f)).values_list('colaborador_id','data_evento')`. Corrida ocorrida [nao medido]. `chamados/models.py:2290-2304,2350-2356`, `chamados/services/competencia_trancada.py:66-108,221-237`, LEIS.md:124.
- **2168(2).** Rotina normal relê sob trava. Chamadores especiais permanecem. `N(C.exclude(protestos=[]).filter(julgada_em__isnull=False).values_list('colaborador_id','data'))` mede alcance, corrida [nao medido]. `ponto/services/cartorio.py:1063-1102,1233-1241`.
- **2168(3).** O `write` no finally ainda pode mascarar exceção original. Exemplo sintético, um ValueError seguido de OSError, sai OSError. Correto preservar a falha original. Ocorrência e pessoa/dia [nao medido], sonda mínima de exceção simulada em sombra. `ponto/services/cartorio.py:2538-2540`.
- **2168(4).** Dry conta protestos gravados conforme decisão B. Dia 22, E08:00, teste distingue dry zero de apply com protesto. Sonda de alcance do item 2. `ponto/tests/test_a_tela_v18_protestos_gravado.py:205-227`.
- **2168(5).** O222 tem contador próprio, duas releituras do dia 22 contam um protesto. Histórico 17/10, 31/9.008 dias, 14 pessoas. Sonda histórica de releitura [nao verificado], contador `relidas_pos_emissao` em sombra. `ponto/services/cartorio.py:1192-1232`, `ponto/tests/test_a_tela_v18_protestos_gravado.py:285-296`.
- **2168(6).** Dedupe e ordem K6 já têm casos de teste. Sonda do item 2, duplicidade ou dinheiro errado [nao medido]. `ponto/tests/test_a_tela_v18_protestos_gravado.py:331-369`.
- **2168(7).** Identidade dos dois mutantes HAND­BACK e respectivos casos [nao verificado]. Sem consulta de afetados definível sem essa descrição. BACKLOG.md:2168.
- **2170.** Pousada. Caso de teste col113, turno 30/10, marcas 31/10 03:00–07:02, antigo zero, atual 242 min. 25 pares, 18 pessoas, 4.370 min em 24/11. Sonda do motor, contar pares cuja entrada civil difere de `d(p)`, conferir janela e rubrica. `ponto/motor_calculo_v2.py:1050-1065,1801-1821`, `ponto/tests/test_noturno_v4_janela_dia_do_turno.py:59-76`, LEIS.md:119.
- **2172.** A véspera ainda tem guarda própria. Contraprova col1010, 05/11, 01:04–05:59 e 17:58–06:26, erro atual de minutos [nao verificado]. 23 pares comp11 e dez comp10. Sonda `J=turnos_do_colab(c,i,f)`, mapa dos pares fechados `(entrada.timestamp,saida.timestamp)→data_turno`, comparar com `d(p)`, separar marcas retratadas. Fatia 2 O280, duas voltas. Motor v2 suspenso até troca. `ponto/turnos.py:1256-1304`, `ponto/motor_calculo_v2.py:2835-2863`, CORTES.md:3746-3755,3929-3943.
- **2174.** Segue texto genérico. Exemplo sintético 24/11, E09:00, previsto 10:00, diferença 60 min. Correto mostrar a fotografia desses fatos no nascimento. Sonda `PerguntaDisputa.objects.filter(colaborador__empresa=emp,data_evento__range=(i,f),motivo='batida_fora_escala_grave',celula__regenerada_em__isnull=False).values_list('colaborador_id','data_evento')`, candidatos apenas. Corte 25/11, só registrar, depois da A-TELA e cadeia do 20, prazo [nao verificado]. Ronald autoriza agora a foto do nascimento pelo juiz único? `chamados/catalogo/perguntas.py:81-86`, `chamados/models.py:3066-3070`, PROMPTS.md:2942. Literal no CORTES [nao verificado].
- **2177(3).** Riscado já lê o recorte efetivo do motor. Sonda `recortes_da_janela_por_dia(R)` contra pontas da grade, divergência atual [nao medido]. Arquivo comum O280 `ponto/calculador/nucleo.py`, leitor `ponto/janela_he.py:203-310`.
- **2177(4), janela e dobra.** Entrada assimétrica curada no 12x36/comercial, Partido conserva saldo. Dobra usa dia da jornada, mas existe fallback sem juiz. 19/12, comp12, 42 dias/35 pessoas sem juiz, nove dias discordantes, zero dobras divergentes. Sonda `M={timezone.localtime(b.timestamp):t.data_turno for t in J if t.entrada for b in t.batidas if b.tipo=='E'}`, contar `p.entrada not in M` e `M.get(p.entrada,p.entrada.date())!=d(p)`. O280 fatias 2/3, duas voltas. `ponto/motor_calculo_v2.py:998-1009,2039-2066,3376,3743`, CORTES.md:3929-3943.
- **2177, F4.** Declaração ainda fala em data local da entrada. Sonda de saldo pela divergência do item 4, efeito próprio [nao medido]. Arquivo comum `app/core/juizes.py:373-379`, PIRAMIDE-DOS-JUIZES.
- **2177, lavra.** Fechamento registra exceção e pode propagá-la. DiaPago e exportação recusam mapa ausente. Sonda `N((c.pk,p.entrada.date()) for p in ps if id(p) not in R.dia_da_jornada)`, ocorrência de exceção [nao medido]. `ponto/services/fechamento.py:1250,1284,1587-1597`, `ponto/services/dia_pago.py:113-119`, `folha/porta_export.py:106-112`.
- **2177, L-084.** Zero recortes em 46 dias na comp12, 19/12. Sonda `d(p)` em `R.dias_cadastro_x_realidade` de causa `l084_do_dia` e ponta efetiva diferente da bruta. `ponto/motor_calculo_v2.py:1824-1899`, LEIS.md:118.
- **2177, 23:59/00:01.** Caso atualizado e número [nao verificado]. Sonda do item 4 restrita às entradas nesses minutos. Destino O280/2, mesmo juiz do dia. CORTES.md:3746-3755.
- **2177, REGEN.** Já guarda campos, hashes antes/depois e campos movidos. Ocorrência de gravado indevidamente movido [nao medido]. Consulta exata histórica sem trilha fornecida [nao verificado]. `ponto/portas/regen_exportada.py:300-330`.
- **2178.** Violação estrutural confirmada. Na execução da porta de reteste, um segredo entra no argv, a L-076 exige zero. Exposição efetivamente acessada por terceiro [nao verificado]. O gerador protegido já existe. Instrumento sem modelo pessoa/dia, sonda mínima por dublê do subprocesso. Nenhum dos arquivos guardados indicados coincide com a cura restrita. `core/esteira_vigia.py:750-761`, `bin/recursos.sh:105-136`, LEIS.md:105.
- **2179.** Partido ainda usa saída bruta para posição da HE. Exemplo matemático, 20/12, 03:00–05:30, marco 04:50, 25,7 min de HE antes do marco: zero contra 25,7. Sonda nos `ps` com vínculo `tipo_escala.tipo_base=='turno_partido'`, `saida_da_base_da_he is None`, `saida>efetivo_saida`, HE positiva, comparar `he_noturna` para saída bruta e efetiva, mesma régua. Em 19/12 universo ausente nas três comps, dano [nao medido]. O280/7, três voltas. `ponto/motor_calculo_v2.py:442-484,1138-1162,3367-3387`, CORTES.md:4635-4650.
- **2180.** A referência mudou. O reteste ainda entrega IDs à interpretação do shell. Correto receber argumentos literais. Dano concreto [nao medido]. Sem modelo pessoa/dia. Sonda defensiva por dublê, junto de 2178, sem executar comandos derivados dos IDs. `core/esteira_vigia.py:729-761`.
- **2181.** Ainda erra no caso F10h, 19:00–04:30 e 05:30–07:00, 660 min trabalhados. X indeniza 60 e paga 600 HE feriado, Y zero e 660. Em 19/12, comp12, seis pessoas/11 dias. Sonda `G.filter(horas_intra_indenizada__gt=0)` cruzada com `ps` do mesmo dia em escala 12x36, pares adjacentes com pausa julgada suficiente (`intervalos_do_turno`, tolerância de 10 min). O280/6, duas voltas. Lista ao DP abaixo de dez. `ponto/tests/test_o280_bateria_da_lei.py:1708-1760`, `ponto/motor_calculo_v2.py:3216-3268`, CORTES.md:3746-3755.

| BACKLOG.md | Item | Saída | Motivo | Prova |
|---|---|---|---|---|
| 2133 | Efeito None | LISTA AO DP | Estoque aberto zero, respostas ainda dissonantes | BACKLOG.md:2133 |
| 2142 | Limiar | FECHAR | Zero divergência medida | BACKLOG.md:2142 |
| 2146 | Backfill e leitores | JA FAZ | Absorvida, leitor central | BACKLOG.md:2146-2148 |
| 2151 | 1 | JA FAZ | Classe disponível | ponto/services/cartorio.py:818 |
| 2151 | 2 | JA FAZ | Porta de decisão existente | ponto/portas/he.py:187 |
| 2151 | 3 | FECHAR | Sem dano de classificação provado | escala/utils.py:315 |
| 2151 | 4 | JA FAZ | Tela pousada | BACKLOG.md:2533 |
| 2152 | Rótulo | FECHAR | Sem dano numérico | folha/views.py:779 |
| 2152 | Teste | FECHAR | Sem defeito de negócio medido | api/tests/test_falta_na_resposta.py:50 |
| 2157 | Marca A/R | JA FAZ | Porta única pousada | BACKLOG.md:2157 |
| 2157 | P4 | ESPERA PALAVRA | Mapa e contrato primeiro | CORTES.md:1192 |
| 2157 | Borda | JA FAZ | Absorvida no Ramo2 | CORTES.md:1015 |
| 2158 | Quatro casos | FECHAR | Arquivada sem prova residual | BACKLOG.md:2158 |
| 2165 | Trava | JA FAZ | Porta exige donos travados | chamados/models.py:5330 |
| 2165 | C20 puro | JA FAZ | Instância entregue ao juiz | chamados/juizes.py:1183 |
| 2166 | C3 | FECHAR | Corrida sem ocorrência medida | chamados/models.py:2350 |
| 2168 | 2 | JA FAZ | Releitura sob trava | ponto/services/cartorio.py:1063 |
| 2168 | 3 | FECHAR | Mascaramento sem ocorrência medida | ponto/services/cartorio.py:2538 |
| 2168 | 4 | JA FAZ | Dry pela coluna vigente | ponto/tests/test_a_tela_v18_protestos_gravado.py:205 |
| 2168 | 5 | JA FAZ | Contador próprio O222 | ponto/services/cartorio.py:1217 |
| 2168 | 6 | JA FAZ | Testes de dedupe e ordem | ponto/tests/test_a_tela_v18_protestos_gravado.py:331 |
| 2168 | 7 | FECHAR | Mutantes sem descrição e dano | BACKLOG.md:2168 |
| 2170 | Janela | JA FAZ | Âncora do turno pousada | BACKLOG.md:2170 |
| 2172 | Dia do par | FATIA DE O280 | Juiz do dia na troca do motor | CORTES.md:3750 |
| 2174 | Foto do cartão | ESPERA PALAVRA | Só registrar | PROMPTS.md:2942 |
| 2177 | 3 | JA FAZ | Grade lê recorte | ponto/janela_he.py:203 |
| 2177 | 4 | FATIA DE O280 | Saldo de janela e Partido | ponto/motor_calculo_v2.py:3376 |
| 2177 | F4 | FATIA DE PIRAMIDE-DOS-JUIZES | Mesmo arquivo do catálogo | core/juizes.py:373 |
| 2177 | Lavra | FECHAR | Exceção registrada, dano sem prova | ponto/services/fechamento.py:1587 |
| 2177 | L-084 | FECHAR | Zero na medida | BACKLOG.md:2177 |
| 2177 | Virada | FATIA DE O280 | Mesmo juiz do dia | CORTES.md:3750 |
| 2177 | REGEN | JA FAZ | Trilha guarda antes e depois | ponto/portas/regen_exportada.py:300 |
| 2178 | Segredo | OBRA | Violação direta da L-076 | core/esteira_vigia.py:756 |
| 2179 | HE Partido | FATIA DE O280 | Caso na bateria do motor novo | CORTES.md:4635 |
| 2180 | IDs | OBRA | Mesma porta de reteste | core/esteira_vigia.py:759 |
| 2181 | Pausa | FATIA DE O280 | Mesmo calculador, lista ao DP | CORTES.md:3752 |

**Pedido do construtor — VIGIA-RETESTE-SEGURO**
**CASO-DE-ORIGEM** — BACKLOG.md:2178,2180, achados de 27/11 ainda presentes em `core/esteira_vigia.py:750-761`.
**ARQUIVOS** — `app/core/esteira_vigia.py`, testes em `app/core/tests/test_esteira_sem_humano.py`. Reusar `bin/recursos.sh:105`.
**decisoes** — Um único reteste com segredo por arquivo protegido e identificadores recebidos como argumentos literais. LEIS.md:105.
**RED** — Dublê de execução captura argumentos. Segredo fictício deve aparecer zero vezes no argv, identificadores permanecem dados. Hoje a primeira propriedade cai na linha 756.
**leitores** — Isolamento, reteste após reversão, relógio congelado e autocura. `core/esteira_vigia.py:744,1337,1387,1474`.
**escritores** — Gerador protegido existente e porta única do reteste. `bin/recursos.sh:105-136`, `core/esteira_vigia.py:750`.
**perguntas de lei** — (1) Violação L-076. (2) Impacto de instrumento, pessoas/dias inaplicáveis. (3) Cura na porta. (4) Sem arquivo comum identificado. (5) Uma volta. (6) Moratória de bin/ respeitada. CORTES.md:5157, CLAUDE.md:255-283.
**PROIBIDO** — Segredo real nos testes, execução de entradas hostis, mudança de orquestração, produto ou produção. [nao verificado]
**TETO** — Uma volta proposta, mão dupla, pouso próprio de instrumento. LEIS.md:133. [nao verificado]

## 01/01 17:53 · sessao 9cf81fd129e4 · PILULA-UMA-MEDIDA · verificador · origem=Code

RESUMO: bloqueia 1 | fila 9 | proximo: guardar com AVISO | onde: app/templates/colaboradores/partials/_postos_tabela.html:14

**Os dois pontos**

- **Folha fechada.** O bloco tem rolagem própria, limitada a 38vh. A prova verifica os 30 dias, o último dia alcançável e as quatro abas nas duas resoluções e cascas. `app/static/css/hasner-ponto.css:451-453`, `app/colaboradores/tests/test_gaveta_da_ficha.py:55-61,119`.
- Sem o bloco, o seletor exclui corretamente o quadro das abas. Nenhuma outra gaveta usa `.colab-acoes`. `app/templates/colaboradores/partials/painel_colaborador.html:47-50`, `app/static/css/hasner-ponto.css:452`.
- **Postos continua bloqueando.** O teste acrescenta `tabIndex=-1` à linha. A linha real não é focalizável e seu chamador não lhe dá foco. A cura preserva a origem capturada, mas não garante a devolução à linha real. `app/colaboradores/tests/test_gaveta_da_ficha.py:83,87`, `app/templates/colaboradores/partials/_postos_tabela.html:14`, `app/templates/colaboradores/partials/_gaveta_posto_script.html:26-32`.

**Vizinhos e celular**

- A origem desconectada é ignorada com segurança. Falta destino alternativo para o foco. `app/templates/core/_drawer_generico.html:107-113,215-221`.
- Ausência, GPS, Conversa e respostas atrasadas têm conferências preservadas. `app/ponto/tests/test_smoke_gaveta_ausencia.py:60-69`, `app/colaboradores/tests/test_gaveta_da_ficha.py:72-78`.
- A rolagem nova não atua abaixo de 769px. A alteração de foco vale também no celular. `app/static/css/hasner-ponto.css:451-461`, `app/templates/core/_drawer_generico.html:18`.

**Fila — seis pontos anteriores e três desta leitura**

1. Lista vazia e paginação no celular. `app/colaboradores/tests/test_lista_no_modelo.py:31-35`.
2. Mensagens extensas. `app/templates/colaboradores/partials/painel_colaborador.html:185`.
3. Rolagem das abas no celular. `app/static/css/hasner-ponto.css:458-461`.
4. Troca para GPS com mapa real. `app/colaboradores/tests/test_gaveta_da_ficha.py:72-76`.
5. Escala vigente e APP positivo pela view real. `app/colaboradores/tests/test_gaveta_da_ficha.py:114`.
6. Comparação automática das consultas com a BASE. `app/colaboradores/tests/test_gaveta_da_ficha.py:109-112`.
7. Destino alternativo quando a origem desaparece. `app/templates/core/_drawer_generico.html:110`.
8. Prova do Tab seguinte usa botão artificial na Folha. `app/ponto/tests/test_smoke_gaveta_ausencia.py:56`.
9. A prova da Ausência perdeu a conferência do nome ao trocar o título por Colaborador. Lista, Folha e resposta atrasada preservam a identidade no corpo. `app/ponto/tests/test_smoke_gaveta_ausencia.py:119`, `app/colaboradores/tests/test_lista_no_modelo.py:25`, `app/folha/tests/test_smoke_gestao_folha.py:480`, `app/core/tests/test_smoke_drawer_resposta_atrasada.py:168`.

**Teto e aval**

- Contagem do anexo da volta: **5/20 de produto, 12/30 de teste**. `x_2_so_a_volta.patch`. [nao verificado]
- Nenhuma mudança de consulta, gravação, migration ou código de Ponto/Folha fora de teste no anexo. A guarda de foco amplia o JavaScript compartilhado previsto no Proibido. `app/docs/CORTES.md:5044`, `app/templates/core/_drawer_generico.html:18`.
- Placar fornecido registra 47 testes verdes. Execução independente, quatro mutantes completos e fotografias [nao verificado]. [nao verificado]
- O teto cabe, mas a volta única acabou. O aval manda guardar a peça com AVISO e seguir a fila. `app/docs/CORTES.md:5042`.

## 01/01 17:53 · sessao d7c3ca26ac07 · PILULA-UMA-MEDIDA · construtor · origem=Code

RESUMO: verde | proximo: sessão roda a suíte | onde: app/core/tests/test_configuracoes_no_modelo.py:24

Concordo com a troca. Ela preserva todas as conferências, inclusive tamanho, peso e igualdade das alturas.

Diff idêntico ao anexo, com uma linha substituída e zero linhas de produto (`app/core/tests/test_configuracoes_no_modelo.py:24`).

Mutantes para verificação:

- Remover a normalização do espaçamento.
- Alterar um item para `font-size:14px`.

Ambos devem cair em `Itens iguais` (`app/core/tests/test_configuracoes_no_modelo.py:24`).

`git diff --check` passou. Suíte e mutantes [nao verificado], conforme solicitado. [nao verificado]

## 01/01 17:52 · sessao a0b28b0299bb · AEJ-GERADOR · construtor · origem=Code

RESUMO: achado | proximo: sessão conferir L-4, L-5 e RED-CERTO | onde: app/ponto/livro_marcacao.py:46

Apliquei integralmente `x_1_troca.patch`. Os quatro hashes resultantes coincidem com os do anexo e a compilação em memória passou. Suíte, RED e mutantes executados [nao verificado]. [nao verificado]

### Conferência das decisões

| Decisão | Resultado |
|---|---|
| L-1 | Retorna chegada e duração. Ressalva: `ignore_conflicts=True` permite retornar chegada sem inserção. `app/ponto/livro_marcacao.py:39` |
| L-2 | Único escritor da marca no ramo que pede confirmação. `app/ponto/views.py:347` |
| L-3 | Consome a marca e verifica o limite inclusivo de 300 segundos. `app/ponto/livro_marcacao.py:46` |
| L-4 | Grava antecipadamente a sessão na confirmação coberta. Outros consumos ficam pendentes de gravação. `app/ponto/livro_marcacao.py:48` |
| L-5 | Desconta a demora no caminho normal. Se a gravação da sessão falhar, perde o desconto do tempo dessa tentativa. `app/ponto/livro_marcacao.py:52` |
| L-6 | Retirada de `confirmacao_ate`. Recuperação de `confirmacao_pendente` preservada. `app/ponto/services/triagem_batida.py:515` e `:645` |
| L-7 | Prova das três portas escrita. `app/ponto/tests/test_livro_da_marcacao.py:246` |

**Há caminho sem linha?** Na sequência normal, somente a primeira confirmação coberta. Em concorrência, uma saída pode consumir a marca localmente e uma confirmação subsequente encontrá-la ainda persistida antes da gravação da sessão. `app/ponto/livro_marcacao.py:46` e `:48`. Reprodução [nao verificado].

Mantive essas linhas exatamente como fornecidas, conforme o escopo literal do brief.

### RED-CERTO e mutantes

- `test_RED_so_a_primeira_confirmacao_e_o_mesmo_toque` — trocar `pop` por `get`, retirar a gravação antecipada ou retirar o limite temporal. `app/ponto/tests/test_livro_da_marcacao.py:199`.
- `test_RED_navegador_confirmacao_e_saida_com_pendencia` — restaurar a supressão pela janela de confirmação antiga. `app/ponto/tests/test_livro_da_marcacao.py:184`.
- `test_RED_com_e_sem_o_livro` — zerar o desconto da demora em cada porta. Ressalva do RED na BASE: o mock devolve uma tupla onde o contrato antigo esperava `timedelta`. `app/ponto/tests/test_livro_da_marcacao.py:228`.

Mordida efetiva dos mutantes [nao verificado].

### Teto

Medido por `git diff --numstat HEAD~1`, incluindo a migration.

| | Entradas | Limite |
|---|---:|---:|
| Produto | 209 | 240 |
| Testes | 370 | 370 | [nao verificado]

A troca acrescentou 20 linhas de produto e 64 de teste. Maior linha introduzida, 224 caracteres. Diff entregue na cópia, sem commit. [nao verificado]

## 01/01 17:52 · sessao f86b4998d905 · PILULA-UMA-MEDIDA · construtor · origem=Code

RESUMO: verde | proximo: sessão executar suíte e mutantes | onde: app/chamados/tests/test_chamado_no_modelo.py:40

- Anexo aplicado integralmente. Nenhuma discordância. [nao verificado]
- Hash do arquivo resultante idêntico ao anexo (`2b3a5b9470`).
- Teto cumprido: produto +0, teste +9, arquivo com 138 linhas. [nao verificado]
- Todas as conferências preservadas (`app/chamados/tests/test_chamado_no_modelo.py:65` e `:81`).

Mutantes propostos para a certificação:

- Usar o mês civil em `espelho_mes` (`app/chamados/services/acoes_chamado.py:575`).
- Forçar `todas_validadas = False` (`app/chamados/services/acoes_chamado.py:554`).

Diff sem commit. Suíte, RED e morte dos mutantes [nao verificado]. [nao verificado]

## 01/01 17:51 · sessao 2ecf6183ab42 · - · - · origem=Ronald (tmux)

- **2170 — JA FAZ.** A janela consulta o dia do turno, e o fechamento e a exportação consomem o mapa publicado. Col113, 30/10, batidas 31/10 03:00–07:02, 242 minutos pela regra e pelo caso de teste. A antiga inversão dava zero. `app/ponto/motor_calculo_v2.py:1801`, `app/ponto/tests/test_noturno_v4_janela_dia_do_turno.py:59`, `app/docs/BACKLOG.md:2170`.
- **2172 — FATIA DE O280/2.** A véspera ainda usa guarda própria e o motor conserva herança de até seis horas; a lavra consome o mapa do motor. `app/ponto/turnos.py:1256`, `app/ponto/motor_calculo_v2.py:2835`, `app/ponto/services/dia_pago.py:113`. Alterar v2 exige nova palavra. `app/docs/CORTES.md:3746–3755`, `:3929–3943`.
- **2177.** Riscado pela grade JA FAZ (`app/ponto/janela_he.py:203–310`); entrada assimétrica corrigida no 12x36 e comercial, saldo Partido FATIA O280/3 (`app/ponto/motor_calculo_v2.py:2039`, `:3376`); dobra pelo dia JA FAZ, saldo sem juiz FATIA O280/2 (`:2835`, `:3285`, `:3743`); declaração SEM_JUIZ FATIA PIRAMIDE (`app/core/juizes.py:373`); exceção do fechamento já registra e pode propagar (`app/ponto/services/fechamento.py:1587`); L-084 sem recorte em 46 dias de 12/2026 FECHAR (`app/docs/BACKLOG.md:2177`, `app/ponto/motor_calculo_v2.py:1824–1899`); descontinuidade sem prova atual FATIA O280/2; trilha REGEN guarda campo e hash dos dois lados, JA FAZ (`app/ponto/portas/regen_exportada.py:300–330`).
- **2179 — FATIA DE O280/7**, três voltas. O Partido recorta o par e o split usa saída bruta. Caso matemático de 25,7 min de HE antes de 04:50 e saída bruta 05:30, sem prorrogação, dá 0 em vez de 25,7. Universo histórico ausente, dano atual [nao medido]. `app/ponto/motor_calculo_v2.py:1138`, `:3367`, `app/docs/BACKLOG.md:2179`, `app/docs/CORTES.md:4635–4650`.
- **2181 — FATIA DE O280/6**, duas voltas; lista DP enquanto não houver medida superior ao limiar. F10h, 19:00–04:30 e 05:30–07:00, 660 min trabalhados, saída caracterizada 60 intra e 600 HE feriado, regra zero intra e 660 HE. `app/ponto/tests/test_o280_bateria_da_lei.py:1708–1760`. Medida sombra 19/12, 6 colabs/11 dias na comp12. `app/docs/BACKLOG.md:2181`. O corte de 29/12 autoriza medir e decide lista DP se abaixo de dez; aguarda Ronald se dez ou mais. `app/docs/CORTES.md:3746–3755`.

Sondas específicas já entregues ao agente principal. Sem acesso a produção, resultados de 12/2026 e 01/2027 [nao verificado].

## 01/01 17:51 · sessao 08a4a4517bdc · - · - · origem=Ronald (tmux)

- **2133 — LISTA AO DP.** Divergência permanece em três leitores, enquanto a precedência eliminou o default de atestado. Seis registros, três aprovados, nenhum aberto. `app/ponto/services/fechamento.py:929–954`, `efeito_ausencia.py:52–63`, `dia_decidido.py:521–534`, `app/ponto/precedencia.py:104–109`.
- **2142 — FECHAR.** Limiar duplicado, divergência zero em 72 pares comparáveis em 20/12. `app/escala/orfa_classe.py:16–24`, `app/ponto/services/cluster_espurio.py:16–38`, `app/docs/BACKLOG.md:2142`.
- **2146 — JA FAZ.** Absorvida em 858b5d7a. Leitores seguem o juiz de ausência parcial. `app/ponto/turnos.py:2804–2824`, `app/docs/BACKLOG.md:2146–2148`.
- **2151 — JA FAZ** nos itens 1, 2 e 4. Item 3 **FECHAR**, sem dano demonstrado, preserva papel e tipo real. `app/ponto/services/cartorio.py:818–839`, `app/templates/ponto/espelho.html:204–210`, `app/escala/utils.py:315–329`.
- **2152 — FECHAR.** Rótulo ainda usa data de demissão, teste ainda compara a própria fonte. Sem dano medido. `app/folha/views.py:779`, `app/api/tests/test_falta_na_resposta.py:48–52`.
- **2157 — JA FAZ** marca e herança de feriado. P4 **ESPERA PALAVRA**, mapa de travas e contrato primeiro. `app/colaboradores/services/feriado_do_posto.py:182–240`, `app/ponto/motor_calculo_v2.py:2833–2860`, `app/docs/CORTES.md:1015`, `app/docs/CORTES.md:1192`.
- **2158 — FECHAR.** Arquivada sem prova; só retorna com caso real. `app/docs/BACKLOG.md:2158`, `app/docs/CORTES.md:1094`.

Consultas propostas e referências dos modelos entregues ao agente principal. Resultados de dezembro e janeiro [nao verificado].

## 01/01 17:51 · sessao 4feccd626065 · PILULA-UMA-MEDIDA · construtor · origem=Code

RESUMO: achado | proximo: sessão roda RED e mutantes | onde: app/colaboradores/tests/test_gaveta_da_ficha.py:55

Anexo aplicado integralmente. Os quatro hashes resultantes coincidem com os do patch. [nao verificado]

- **G-1** — Rolagem interna limitada a `38vh` em telas de 769px ou mais. `app/static/css/hasner-ponto.css:451`
- **G-2** — Origem externa do foco preservada entre gavetas. `app/templates/core/_drawer_generico.html:18`
- **G-3** — Conferências dos 30 dias e do retorno ao posto. `app/colaboradores/tests/test_gaveta_da_ficha.py:55,87`
- **G-4** — Retorno à origem e botão neutro para o Tab seguinte. `app/ponto/tests/test_smoke_gaveta_ausencia.py:53,56`

**Ressalvas da leitura**

- O RED da Folha tende a cair primeiro em `um dia por linha, com rolagem`, pois `confere` lança exceção imediatamente. `app/colaboradores/tests/test_gaveta_da_ficha.py:55`, `app/core/tests/test_smoke_resolver_portas.py:51`
- O teste acrescenta `tabIndex=-1` à linha do posto. O HTML real não possui esse atributo. O retorno à linha real permanece [nao verificado]. `app/colaboradores/tests/test_gaveta_da_ficha.py:83`, `app/templates/colaboradores/partials/_postos_tabela.html:14`

**Mutantes para o Code**

- Remover a regra CSS de rolagem.
- Restaurar a atribuição incondicional de `origemFoco`.

**Leitores compartilhados** — Ausência, posto e conversa, exercitados pelo mesmo `abrirDrawer`. `app/colaboradores/tests/test_gaveta_da_ficha.py:77,105`

**Teto conferido** — 5/20 linhas de produto, 12/30 de teste. Maior linha acrescentada com 200 bytes. `git diff --check` limpo. [nao verificado]

Suíte, RED e mutantes [nao verificado]. Diff entregue sem commit. [nao verificado]

## 01/01 17:50 · sessao ba7f35ccb6b6 · - · - · origem=Ronald (tmux)

- **2165 — JA FAZ**, ambos os itens. A porta confere todos os donos antes da escrita e o C20 recebe a instância relida. A estampa serve exclusivamente ao cache. `app/chamados/models.py:5330-5369,2341-2343`, `app/chamados/juizes.py:1183-1197,1260-1269`, `app/docs/CORTES.md:1004`. Fechada em 18/12, 43 portas e 654 funções censadas. Pessoas e dias [nao medido].
- **2166 — FECHAR por falta de dano medido.** Concorrência ainda pode levantar `RecusaDaPorta` após a trava, interrompendo os demais fechamentos e a pauta. O correto é recusar aquela disputa e continuar. `app/chamados/models.py:2290-2304,2350-2356`, `app/chamados/services/competencia_trancada.py:221-237`. Sonda de alcance pela função `medir` e perguntas das disputas elegíveis, agregadas por colaborador/data_evento. Corrida histórica [nao verificado].
- **2168.2 — JA FAZ** na rotina normal, com releitura sob trava do dono. `app/ponto/services/cartorio.py:1063-1102,1233-1241`.
- **2168.3 — FECHAR.** O `write` no `finally` ainda pode mascarar a exceção original. Dano [nao medido]. `app/ponto/services/cartorio.py:2538-2540`.
- **2168.4 — JA FAZ.** Dry conta a coluna vigente, conforme decisão B. `app/ponto/tests/test_a_tela_v18_protestos_gravado.py:205-227`.
- **2168.5 — JA FAZ.** Releitura O222 tem contador próprio, sem inflar os dias julgados. `app/ponto/services/cartorio.py:1217-1232`.
- **2168.6 — JA FAZ.** Dedupe por conjunto e precedência antes do `write`, com casos de teste. `app/ponto/tests/test_a_tela_v18_protestos_gravado.py:331-369`.
- **2168.7 — FECHAR.** Identidade dos dois mutantes e dano [nao verificado]. `app/docs/BACKLOG.md:2168`.
- **2174 — ESPERA PALAVRA.** O aval de 25/11 08:3x manda registrar sem construtor, depois da A-TELA e cadeia do 20. `app/docs/PROMPTS.md:2942`, `app/docs/BACKLOG.md:2174`. Literal correspondente em CORTES [nao verificado]. A pergunta de batida fora da escala ainda exibe texto genérico. `app/chamados/catalogo/perguntas.py:81-86`, `app/templates/chamados/partials/modal_fio.html:164-188`. Ronald autoriza agora construir a foto do fato no nascimento da pergunta, pelo juiz único?

Consultas e ressalvas detalhadas foram encaminhadas ao agente principal.

## 01/01 17:50 · sessao 839c841637f0 · O280 · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 3 | proximo: abrir construtor Codex | onde: CLAUDE.md:212-215 [nao verificado]

**a) Conferência por item**

- (1) Verde. O corte autoriza expressamente a volta, o acerto e os novos tetos. Mantém os oito casos obrigatórios. `CLAUDE.md:277-281`, `x_1_aval.txt:5,10`. [nao verificado]
- (2) Verde. A exceção ao bloqueio imediato está expressamente autorizada para essa família. `CLAUDE.md:166-171,24`, `x_1_aval.txt:6,10`. [nao verificado]
- (3) Verde. A fila deve ser resolvida depois da 12b e antes da medida final. A 13 continua fechada. A medida não certifica o motor. `app/docs/LEIS.md:138,159`, `x_1_aval.txt:7`.
- (4) Verde. Medida em memória, com autorização expressa e sem alteração da regra de cálculo. `CLAUDE.md:29-30`, `x_1_aval.txt:8`. [nao verificado]
- (5) Verde. A corrente e a prova do dinheiro seguem com as alterações expressamente autorizadas. O encaixe técnico respeita as dependências entre fatias. `app/docs/CORTES.md:3934-3936`, `x_1_aval.txt:9`.

**Os cinco itens seguem.** `CLAUDE.md:212-215`.

**b) Caso de origem**

- Previsto 28.800 s, trabalhado 28.798,8 s. Variação absoluta de 721,2 s, acima da tolerância diária de 600 s. As duas pontas valem 0,6 s cada. `pontualidade.py:183-200` (referência do anexo x_4).
- O resíduo fecha em zero antes da limpeza individual das pontas. Ao apagar ambas, a identidade perde 1,2 s, produzindo furo falso mesmo com descoberto zero. `lavratura_dia.py:89-100` (x_4).
- Preservar as duas parcelas fecha a identidade. O caso já está entre os oito autorizados para conserto. A porta real admite instantes fracionários. `x_1_aval.txt:4-5`, `app/ponto/services/triagem_batida.py:645,721-722`, `app/ponto/registro_batida.py:231`.

**c) Família**

- Leitura correta. Cada parcela ou diferença é menor que um segundo, independentemente da soma ou do efeito final. Exemplos: as duas perdas de 0,6 s do caso de origem e duas noites de 0,6 s cuja soma deve conservar PR000573. `x_4` (`lavratura_dia.py:89-100`, `ajustes_semanais.py:60-62`).
- Fora da família: turno aberto pagando horas ainda não trabalhadas e pendência de minutos inteiros convertida indevidamente em zero. O ponto 6 da fila tem destino expresso na 11a. Número alterado sem autorização da regra e mutante que escapa continuam segurando. `x_2_tres_destravas.txt:5-7`, `x_1_aval.txt:9,14`.

**d)** Sim. Sonda Codex somente leitura, pela função real do motor novo, com cadastro, decisões e batidas verdadeiras das três competências. Deve reproduzir o erro pela regra, por colNN e dia. Ausência só vale após busca completa. `CLAUDE.md:29-30`, `.claude/skills/codex-e-agentes/SKILL.md:19`, `x_1_aval.txt:6`.

**e)** Sim. Zerar segundos e microssegundos na cópia em memória, recalcular pelo motor novo e registrar a diferença por colNN, competência e rubrica. Teto-base da 12a passa a 85/55. Terceira pergunta jurídica antes da 13. `x_1_aval.txt:8`, `x_3_v3_fecha_o_mes.txt:10`.

**f)** Correta. Vaga do motor sem segurar c75. Ensaio informado de 14/33 cabe em 15/35 adicionais. Com acerto, limite conjunto de 20/45. Esgotado, guardar com AVISO e escrever os testes da 11. `app/docs/CORTES.md:3936`, `x_1_aval.txt:5,12-14`.
O rito mantém RED, censo, volta intermediária, verificação independente, suite certificada, bateria, leitura final e pouso num ato. `CLAUDE.md:150-154,175-178`, `app/docs/CORTES.md:3940`, `.claude/skills/raias-e-pouso/SKILL.md:19,41-46`.

**Observações**

1. Anexos disponíveis no texto fornecido. Os módulos das fatias 9 e 10 citados na triagem e os três avais recentes não foram encontrados na cópia. Conferência literal desse código e do hash [nao verificado].
2. Execução do ensaio, contagem efetiva das linhas, 22 mutantes, ocorrência em produção e igualdade do dinheiro [nao verificado].
3. Espelho em HH:MM confirmado em `app/relatorios/pdf_espelho.py:589`. Leiaute do AFD [nao verificado].

## 01/01 17:49 · sessao 36aab74b20d7 · AEJ-GERADOR · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 3 | proximo: fechar brief e abrir construtor apos c75 | onde: CLAUDE.md:211 [nao verificado]

**a) Conferência dos cinco itens**

- (1) Verde. A exceção da confirmação no navegador está expressamente emendada. A prioridade é preservar cada toque. x_1_aval.txt:5,10. [nao verificado]
- (2) Verde. O corte aceita expressamente a demora nas demais leituras do relógio. x_1_aval.txt:6,10. [nao verificado]
- (3) Verde. As duas provas substituem o critério anterior de igualdade, preservando o RED e os defeitos plantados. x_1_aval.txt:7,10,13. [nao verificado]
- (4) Verde. A decisão sobre numeração fica no contrato da parte 2. app/docs/CORTES.md:4954; x_1_aval.txt:8.
- (5) Verde. Mantém o limite de 20 ms em 95% dos toques e condiciona nova medição ao acréscimo de consulta. x_1_aval.txt:9. [nao verificado]
- Os cinco itens podem seguir. O corte literal do Ronald tem autoridade nos limites escritos. CLAUDE.md:211-214.

**b) Caso de origem**

- 18:50 — apresenta confirmação de turno aberto, guarda a pendência e retorna sem criar batida. app/ponto/views.py:337-351.
- 18:51 — consome a pendência, registra entrada com a hora corrente e retorna a tela com sucesso. app/ponto/services/triagem_batida.py:515-516,645,721-732,776-785; app/ponto/registro_batida.py:229-232.
- 18:53 — retorna JSON `ja_registrada` com o ID da entrada das 18:51, pela janela de cinco minutos. Nenhuma batida adicional. app/ponto/services/triagem_batida.py:686-689.
- Observação 1 — o resultado pressupõe turno inferior a 14 horas e ausência de batida conflitante. Execução do cenário [nao verificado].

**c) Identificação da confirmação**

- A sessão guarda latitude, longitude e, separadamente, foto opcional. `_recuperar_confirmacao_sessao` consome esses dados antes do dedup. app/ponto/views.py:340-349; app/ponto/services/triagem_batida.py:515-524,681-689.
- A pendência pode carregar hora do pedido e indicação de escrita bem-sucedida, permitindo reconhecer o fluxo normal e aplicar o vencimento de cinco minutos. x_1_aval.txt:5.
- Observação 2 — identidade inequívoca da página é impossível com os dados atuais. Duas abas compartilham a pendência e enviam a mesma confirmação. app/templates/ponto/triagem/turno_confirmar.html:8-17; app/ponto/views.py:340-343.
- Duas abas — fecha pelo aceite de linha excedente, desde que toda associação duvidosa grave. x_1_aval.txt:5.
- Oposto colado — fecha. A pendência é consumida antes da resposta `ignorada_intervalo`. app/ponto/services/triagem_batida.py:681-682,736-743.
- Retratada — fecha. A retratação deixa de interferir na identidade do toque. app/ponto/turnos.py:3150-3156; x_1_aval.txt:5.
- Batida reaproveitada — fecha. O ID devolvido pela batida fica independente da identificação do toque. app/ponto/registro_batida.py:187-202; x_1_aval.txt:5.
- Pedido vencido ou cuja linha falhou exige nova linha na confirmação. x_1_aval.txt:5.

**d) Clique duplo**

- Sim. Duas linhas decorrentes das confirmações no mesmo segundo também não seguram. A exceção está escrita literalmente. x_1_aval.txt:5,14.

**e) Vez, teto e rito**

- Vez correta. Bateria do comboio montado primeiro, livro no próximo comboio disponível, vigia na subida seguinte. app/docs/CORTES.md:1640,2678; x_1_aval.txt:12.
- Teto correto. 240/370 no total, migration incluída, uma volta e eventual acerto dentro do mesmo teto. Esgotado, guarda com AVISO. x_1_aval.txt:10,14.
- Os bloqueios são exatamente os cinco do novo teto. x_1_aval.txt:14.
- Rito correto, inclusive suite certificada, Opus final, APROVA-DIFF e merge/deploy juntos. CLAUDE.md:150-154,163-179; .claude/skills/codex-e-agentes/SKILL.md:29-35; .claude/skills/raias-e-pouso/SKILL.md:18-19; .claude/skills/suite-e-pistas/SKILL.md:47.
- Observação 3 — estado efetivo do c75/c76, entrega das 16:52, ref guardada, contagem pronta e medições de produção [nao verificado]. Avais de 01/01 conferidos pelos anexos fornecidos.

## 01/01 16:54 · sessao 80c702a7c84e · ENTRADA-LOTE48-0101 · leitura · origem=Code

RESUMO: achado | proximo: R1-ESTADO-FONTE-UNICA, RED da data e do número publicados | onde: bin/gerar_estado.py:32
O anexo não existe como arquivo separado na cópia. Conferi suas linhas em app/docs/BACKLOG.md. Os logs citados não estavam disponíveis. [nao verificado]
Aplicação da entrada: somente dano estrutural abre obra, com teto, medida e análise de dependência. L-099, L-114 e CLAUDE.md:255-283. Nenhuma consulta em produção foi executada. [nao medido]

**Leitura e sondas**

Nas sondas abaixo, executar para `(m,a)=(12,2026),(1,2027)`, usando `J(c)=janela_fechamento(m,a,c.empresa)` e `N(S)=(quantidade de colaboradores distintos, quantidade de pares distintos colaborador/data)`. Janela da competência: app/folha/export.py:51-55. Resultados novos: [nao medido].

- **2013.4:** primeira proposta permanece sequencial e protegida por assinatura. Sem dano demonstrado, fecha. Sonda: para cada `Colaborador`, obter `propostas(hoje=hoje,colaborador_id=c.pk)['propostas'][1:]` e contar com N os `chamados_que_morreriam`, pela chave `dia` dentro de J. app/chamados/services/proposta_no_fio.py:74-117, app/escala/services/propositor.py:617-635.
- **2013.5–6:** `aplicavel` ainda envelhece até a lavra das 08:33. Exemplo sintético, empresa com mês civil, 01/01 07:00: dia 31/12 marcado True, piso corrente exige False. A ação C10 usa dono, data e vínculo, sem consumir essa marca. Sonda: N dos `(x['colab'],x['data'])` em `ultimo_lavrado(hoje)['itens']` cujo `aplicavel` difere de `data>=piso_de_aplicacao(c.empresa,hoje)`, dentro de J. Teste do rótulo continua por substring. Dano atual [nao verificado]. app/escala/services/cadastro_realidade.py:473-489,1176-1182, app/escala/services/propositor.py:597-615, app/escala/tests/test_o261_v_fase_na_lista.py:205-208, app/docs/CRONS.md:102.
- **2013.7:** C9 continua lendo última lavra sem corte retrospectivo. Sonda: comparar conjuntos de itens por colaborador/data de `MetricaSnapshot.objects.filter(chave='par_separado_pelo_teto',escopo='frota')`, ordenados por `-data_ref,-calculado_em`, com e sem `data_ref__lte=hoje`, dentro de J. Pré-filtro de pautas corrigido: caso de teste 25/10, 09:00, uma entrada → BATIDA. Sonda `pautas_discordantes --mes m --ano a --hoje 2027-01-01`, sem `--apply`. O JUIZES.md continua sem nomear a lavra, sobra documental sem dano medido. app/ponto/services/teto_na_lista.py:120-129, app/inteligencia/models.py:81-96, app/ponto/management/commands/pautas_discordantes.py:48-54,86-118, app/escala/tests/test_o261_v_fase_na_lista.py:425-454, app/docs/JUIZES.md:131-145.
- **2014:** fechado em 18/12. Teste sintético demonstra 11/10 com 0% de paridade, CADASTRO em 25/11 às 07:38. Inserção E07:00/S19:00 às 07:00 provoca relavra. Sonda: N de `dias_de_fase_as_of(c.pk,c.empresa_id,*J(c),ate=hoje)` em comparação com os dias do colaborador em `ultimo_lavrado(hoje)['itens']`. app/docs/BACKLOG.md:2014, app/escala/tests/test_vfase_dono_as_of.py:10-75, app/escala/services/fase_12x36.py:117-148, app/ponto/management/commands/e6_oraculo.py:187-193.
- **2015:** falta medir custo, sem defeito provado. Sonda `censo_fase_12x36 --min-plantoes 6 --mes m --ano a`, sem lavrar, curar ou JSON. Cron já cobre anterior, atual e janelas reabertas. Custo de todas as competências [nao medido]. O aval de 30/10 condiciona a opção (c). **Autoriza substituir (a) por (c), caso a medida caiba no cron?** app/docs/BACKLOG.md:2015, app/ponto/management/commands/censo_fase_12x36.py:72-121. Literal do corte no CORTES [nao verificado].
- **2017:** os dez itens estão arquivados. Em 03/11, 345 dias, 246 na comp10 e 99 na comp11. A tabela de tradução do item 7 e o último clique do 10 faltam. Consulta exata da auditoria original indisponível. app/docs/BACKLOG.md:2017, app/docs/RELATO-ARQUIVO.md:48014,59635-59641.
- **2019 A:** medida entregue em 04/11 08:5x, sombra, 3.016 perguntas, 1.178 chamados, 1.285 dias, 255 pessoas, 373 reaberturas aceitas. Sonda: iterar `PerguntaDisputa` com `data_evento` dentro de J, `pergunta_viva(p,hoje=hoje,agora=agora)` e `ChamadoColaborador.objects.filter(pk=chamado_que_lista(p),status_local__in=TERMINAIS).exists()`. Contar N por `colaborador_id,data_evento`. A cutucada real escreve e pertence à sombra. app/docs/RELATO-ARQUIVO.md:48008-48015, app/docs/PROMPTS.md:1830, app/chamados/models.py:3030-3061, app/chamados/services/fio.py:100-120, app/chamados/juizes.py:963.
- **2019 B:** `classificar_dia` retirado. D4 cobra somente irregular. Antes cobrava indevidamente 174 concordes, 24 furos e 14 parciais em curso. Catraca atual zero. Sonda por empresa: `cards=dataset_furos(emp,*janela_fechamento(m,a,emp),agora=agora)` → `len(cards),sum(x['nfuro'] for x in cards)`. Juiz em comum com PIRÂMIDE, app/core/juizes.py:504. app/relatorios/furos.py:61-67,122-171, app/core/medida_leitor_do_dia.py:325-340.
- **2055:** recorte 07/12 10:59, 12 testes OK, pouso a0311aab1 às 11:55. Contrato verde, 19/20. Consulta estática `MATRIZ[('chamado','um juiz por pergunta')]['verde']`. Pessoas/dias não se aplicam ao certificado. Juiz relacionado à PIRÂMIDE em app/core/juizes.py:302. app/docs/RELATO.md:7821,7851, app/core/contratos_estruturais.py:265-275.
- **2073:** desenho A registrado sem vez em 03/12 00:55. Razão da sobra principal pousou posteriormente, mas a cerca A permanece separada. Cruza PIRÂMIDE, app/core/juizes.py:1348. Medida e consulta da cerca [nao verificado]. **Libera a fatia própria A da cerca dos chamados?** app/docs/PROMPTS.md:3377, app/docs/RELATO-ARQUIVO.md:58869-58874, app/docs/CORTES.md:1016-1020. Corte específico do desenho A no CORTES [nao verificado].
- **2107:** pousado 06/11, fechado 24/11. Às 07:40, zero sem evento. Save e evento juntos, reabertura acorda célula. `or hora` permanece após guardas de dispensa/isenção, sem escritor defeituoso demonstrado. Sonda N dos `(ch.colaborador_id,dia)` em `com_lastro_sem_evento(julgar())`, dentro de J. app/docs/BACKLOG.md:2107, app/chamados/signals.py:271-293, app/chamados/services/disputa_emissao.py:1900-1903, app/ponto/services/lastro.py:385-398,512-526.
- **2113:** medida fechada. 06/11 13:4x, comp10 95,95%/303 divergências, comp11 94,82%/201. R1 atualizado em 24/11 05:38, respectivamente 318 e 391 divergências. Sonda `e6_oraculo --mes m --ano a --hoje 2027-01-01`, sem CSV, informa pessoas, dias, donos e minutos. app/docs/BACKLOG.md:2113,851, app/core/placar_estrutural.py:126-136, app/ponto/management/commands/e6_oraculo.py:447-475.
- **2114–2115:** achado de instrumento ainda reproduzível. Em 06/11 17:1x, ESTADO mostrava 91,5% de 27/09 junto a 95,95%. Em 06/12, R1 com 12 dias aparecia EM DIA, correto AMARELO pela L-114. O glob ainda escolhe data máxima, o segundo número ainda pode ser publicado e o selo compara referências textuais. Item 3 corrigido. Item 6 depende da fonte ausente [nao verificado]. Item 7 precisa identificar a SOMBRA junto ao número. Sonda mínima: confrontar fonte citada, data, ambiente e valores renderizados. Pessoas/dias do defeito de publicação não se aplicam. app/docs/BACKLOG.md:2114-2115,2427, bin/gerar_estado.py:32-56,146-175, app/core/espelho_verdade.py:189, app/core/placar_estrutural.py:120-135,661-698, app/core/tests/test_r1_termometro_uma_medicao.py:49-72.
- **2118:** PAR liberada em 17/12. Em 06/11, extras100 P5 71,75h contra 68,61h, P6 81,78h contra 78,35h. Autoridade2 atual [nao verificado]. Sonda mínima: `diff_calculador --mes m --ano a --pares-da-autoridade`, sem CSV nem `--periodos-do-fechamento`, conta colabs e dias comparados por rubrica. O rótulo antigo autoridade2 precisa ser recuperado para comparação exata. Cruza O280 em app/ponto/management/commands/diff_calculador.py:384-399,607-631. app/docs/BACKLOG.md:2118, app/docs/CORTES.md:1033.
- **2119:** ainda pode devolver `{}` sem pares; dias bloqueados já entram no universo. Em 19/12, sombra, comp12 76 pessoas/1.844 dias. Dano monetário [nao verificado]. Consulta de ausência de lavra: `DiaPago.objects.filter(mes=m,ano=a,versao='motor',tipo='dia').exclude(Exists(DiaPago.objects.filter(mes=m,ano=a,versao='oraculo',colaborador_id=OuterRef('colaborador_id'),data=OuterRef('data'))))`, aplicar N. Para confirmar a causa vazia, chamar `autoridade_do_periodo` e `rubricas_por_dia` com os insumos reais e contar `dias_cobertos` de `apurar_por_fatia` quando retorno `{}`. A primeira consulta mede ausência de oráculo. Cruza O280 em app/ponto/calculador/alimentacao.py:445-588. app/docs/BACKLOG.md:2119, app/ponto/models.py:318-346, app/ponto/services/espelho.py:1250-1290, app/ponto/services/dia_pago.py:331-340.
- **2121:** alcance medido 06/11 10:2x, EPERM e módulos ausentes. A saída existente atende leitura de sombra e produção pelo envelope único, credencial 600, raspagem testada e regra 7b. F3-DORMENTE absorvida pelo BACKFILL-UNICO. Pessoas/dias não se aplicam ao instrumento. Acesso direto novo sem necessidade demonstrada. app/docs/BACKLOG.md:1216,2121,2883, app/docs/RELATO-ARQUIVO.md:47677-47679, bin/sonda_leitura.sh:115-139, bin/codex_pergunta.sh:940-952, bin/tests/test_codex_sonda.sh:90-113, .claude/skills/codex-e-agentes/SKILL.md:17-20.
- **2127:** corte de 26/11 00:5x registra até espúrias/E4d, libera a bateria das quatro famílias de dinheiro. Turno/marcos já tinha 16 cenários/64 testes. Cabe no dossiê da O280, cujo arquivo comum é app/ponto/tests/test_o280_bateria_da_lei.py:2021,2110. L-114 determina certificado sintético. Impacto novo [nao medido], consulta de pessoas/dias não se aplica à bateria. app/docs/CORTES.md:1014,3947, app/core/placar_estrutural.py:74-96.
- **2131:** flag atual ainda usada retrospectivamente. Exemplo sintético: trabalho 20/12 08:00, isenção ligada 21/12 09:00. Hoje True, pela vigência False no dia 20. Peneira 19/12: comp11 1 pessoa/3 dias, comp12 1/10. Sonda por colaborador: `LogAuditoria.objects.filter(modelo='Colaborador',acao='editar',objeto_id=c.pk,descricao__startswith='Passe livre (isencao Art.62):').order_by('criado_em','pk')`. Comparar `valor_depois['isento_ponto']` da última mudança anterior ao dia com `isento_ponto(c)` nos `CelulaDia` de J com `trabalha=True`. Sem trilha ou mudança no próprio dia [nao verificado]. Lista DP pelo limiar. Cruza PIRÂMIDE e aparência se houver construção. app/docs/BACKLOG.md:2131, app/core/models.py:349-370, app/escala/models.py:1978-1986, app/core/constants.py:13-18, app/core/juizes.py:1183, app/colaboradores/views.py:196-225, app/docs/PROMPTS.md:1879.
- **2016:** no ar 13/12 08:20. Em 04/11, 2.997/3.000 beacons incompatíveis, 379 usuários. Hoje existe aviso e abertura alternativa, clique real pendente. Sonda: mapear `Holerite.objects.filter(competencia_mes=m,competencia_ano=a).values_list('pk','colaborador_id')` e contar N pelas datas de `LogAuditoria` com `modelo='Holerite',acao='visualizador_falhou',descricao__contains='canShare(files)=false',objeto_id__in=ids`. Mede incompatibilidade; êxito do caminho alternativo [nao verificado]. app/docs/BACKLOG.md:2016, app/holerite/models.py:103-114, app/holerite/views.py:1337-1364,1412-1428, app/templates/holerite/ver.html:254-283.
- **2018 A/B:** no ar. 04/11, 07:34–07:57, quatro POST 400 antes sem motivo visível. Hoje 400 com motivo, toast curto sem `<`. Nome único na origem. Sonda `FolgaCalendario.objects.values('nome').annotate(n=Count('pk')).filter(n__gt=1)`. Recusas HTTP não são persistidas nesse modelo, pessoas/dias [nao medido]. app/docs/BACKLOG.md:2018, app/docs/PROMPTS.md:1828, app/escala/models.py:1831-1846, app/escala/folgas.py:812-829, app/escala/views_wizard.py:204-208,225-227, app/templates/core/_dialogo.html:61-74.

**Fecho**

Teto proposto de uma volta para a única obra nova abaixo. Demais entradas, zero voltas independentes agora. Fatias O280 obedecem à vez e ao teto da dona, ainda sem teto próprio para estes saldos. Mudança de motor v2, dado de escala/vínculo, exportada ou migration exige a autorização aplicável. CLAUDE.md:192-199,275-281, app/docs/CORTES.md:3926-3945.

| BACKLOG | Item | Saída | Motivo | Arquivo:linha |
|---|---|---|---|---|
| 2013 | 4 | JA FAZ | Sequência protegida pela porta | app/chamados/services/proposta_no_fio.py:74 |
| 2013 | 5 | FECHAR | Marca envelhecida sem dano à ação | app/escala/services/cadastro_realidade.py:1176 |
| 2013 | 6 | FECHAR | Substring sem caso de produto | app/escala/tests/test_o261_v_fase_na_lista.py:205 |
| 2013 | 7a | FECHAR | C9 retrospectivo sem dano medido | app/ponto/services/teto_na_lista.py:120 |
| 2013 | 7b | JA FAZ | Pré-filtro consulta fase | app/ponto/management/commands/pautas_discordantes.py:99 |
| 2013 | 7c | FECHAR | Sobra documental | app/docs/JUIZES.md:131 |
| 2014 | As-of | JA FAZ | Lavra cobridora e relavra | app/escala/services/fase_12x36.py:117 |
| 2015 | Todas comps | ESPERA PALAVRA | Medir custo antes da opção c | app/docs/BACKLOG.md:2015 |
| 2017 | 1 | FECHAR | Arquivado, detalhe indisponível | app/docs/BACKLOG.md:2017 |
| 2017 | 2 | FECHAR | Arquivado, detalhe indisponível | app/docs/BACKLOG.md:2017 |
| 2017 | 3 | FECHAR | Arquivado, detalhe indisponível | app/docs/BACKLOG.md:2017 |
| 2017 | 4 | FECHAR | Arquivado, detalhe indisponível | app/docs/BACKLOG.md:2017 |
| 2017 | 5 | FECHAR | Arquivado, detalhe indisponível | app/docs/BACKLOG.md:2017 |
| 2017 | 6 | FECHAR | Arquivado, detalhe indisponível | app/docs/BACKLOG.md:2017 |
| 2017 | 7 | FECHAR | Tradução ausente | app/docs/BACKLOG.md:2017 |
| 2017 | 8 | FECHAR | Arquivado, detalhe indisponível | app/docs/BACKLOG.md:2017 |
| 2017 | 9 | FECHAR | Arquivado, detalhe indisponível | app/docs/BACKLOG.md:2017 |
| 2017 | 10 | FECHAR | Clique ausente | app/docs/BACKLOG.md:2017 |
| 2019 | A | FECHAR | Medida entregue e decisão tomada | app/docs/PROMPTS.md:1830 |
| 2019 | B | JA FAZ | D4 é a fonte | app/relatorios/furos.py:122 |
| 2055 | P4 | JA FAZ | Contrato certificado e pousado | app/docs/RELATO.md:7851 |
| 2073 | A | ESPERA PALAVRA | Desenho separado sem vez | app/docs/PROMPTS.md:3377 |
| 2107 | 1 | FECHAR | Nenhum dano demonstrado | app/docs/BACKLOG.md:2107 |
| 2107 | 3 | JA FAZ | Evento síncrono na origem | app/chamados/signals.py:271 |
| 2113 | Medida | FECHAR | Entregue e atualizada | app/core/placar_estrutural.py:126 |
| 2114 | Número | OBRA | Segunda fonte na mesma página | bin/gerar_estado.py:168 |
| 2115 | 3 | JA FAZ | Exclusões rotuladas | app/core/espelho_verdade.py:189 |
| 2115 | 4 | OBRA | Data diverge da prova | bin/gerar_estado.py:32 |
| 2115 | 5 | OBRA | Selo não confere valores | app/core/tests/test_r1_termometro_uma_medicao.py:49 |
| 2115 | 6 | FECHAR | Fonte indisponível, dano não comprovado | app/docs/BACKLOG.md:2115 |
| 2115 | 7 | OBRA | Ambiente ausente no número SOMA | app/core/placar_estrutural.py:120 |
| 2118 | P5/P6 | FATIA DE O280 | Divergência de autoridade a medir | app/ponto/management/commands/diff_calculador.py:384 |
| 2119 | Vazio | FATIA DE O280 | Autoridade deve declarar cobertura | app/ponto/calculador/alimentacao.py:566 |
| 2121 | 1 | FECHAR | Alcance medido | app/docs/BACKLOG.md:2121 |
| 2121 | 2 | JA FAZ | Envelope de sombra existente | bin/sonda_leitura.sh:5 |
| 2121 | 3 | JA FAZ | Envelope restrito de produção | bin/sonda_leitura.sh:9 |
| 2121 | 4 | JA FAZ | Modo 600 exigido | bin/sonda_leitura.sh:133 |
| 2121 | 5 | JA FAZ | Selo de raspagem existente | bin/tests/test_codex_sonda.sh:90 |
| 2121 | 6 | FECHAR | Absorvida pelo BACKFILL-UNICO | app/docs/BACKLOG.md:2883 |
| 2121 | 7 | JA FAZ | Regra do papel existente | .claude/skills/codex-e-agentes/SKILL.md:17 |
| 2127 | Bateria | FATIA DE O280 | Dossiê antes de casos novos | app/docs/CORTES.md:1014 |
| 2131 | Vigência | LISTA AO DP | Uma pessoa na peneira de dezembro | app/docs/BACKLOG.md:2131 |
| 2016 | Compartilhar | JA FAZ | Alternativa entregue, clique pendente | app/templates/holerite/ver.html:254 |
| 2018 | A | JA FAZ | Veto centralizado | app/escala/folgas.py:812 |
| 2018 | B | JA FAZ | Toast apresenta a recusa | app/templates/core/_dialogo.html:61 |

**Pedido do construtor — R1-ESTADO-FONTE-UNICA**

CASO-DE-ORIGEM — 06/11, 91,5% e 95,95% na mesma página. 06/12, termômetro de 12 dias marcado EM DIA em vez de AMARELO. app/docs/BACKLOG.md:2114,2427.
ARQUIVOS — bin/gerar_estado.py, app/core/placar_estrutural.py, app/core/espelho_verdade.py, app/core/tests/test_r1_termometro_uma_medicao.py. Nenhum dos arquivos guardados enumerados no pedido.
decisoes — Publicar o R1 pela fonte citada, com data e ambiente do próprio número. Retirar o número concorrente. Fazer o selo comparar valores.
RED — Fonte citada de 24/11 e outra de 06/12 no glob. Hoje `_medido_em` escolhe 06/12. Deve escolher 24/11. Segundo caso injeta 91,5% antigo e exige somente o número da fonte vigente. bin/gerar_estado.py:32-56,168-175.
leitores — `_placar_estrutural`, `_placar_espelho_verdade`. bin/gerar_estado.py:61,128.
escritores — Publicador único do ESTADO. bin/gerar_estado.py:398.
perguntas de lei (número) — Zero novas. L-114, L-099 e L-105 respondem. app/docs/LEIS.md:124,133,159.
PROIBIDO — Fonte nova, número inventado, motor, escala, vínculo, exportada, migration. CLAUDE.md:195.
TETO — Uma volta, RED antes, pouso próprio de instrumento. app/docs/LEIS.md:133, CLAUDE.md:275-281.

## 01/01 16:50 · sessao 2cccaeb30ad8 · - · - · origem=Ronald (tmux)

- 2107, LASTRO-PARTE-3 — **JA FAZ**. Fechada em 24/11. O sinal síncrono e a reabertura acordam a célula pela mesma porta. Medida de 06/11 07:40, zero chamados fecháveis sem evento. `app/docs/BACKLOG.md:2107`, `app/chamados/signals.py:271-293`, `app/chamados/services/disputa_emissao.py:1869,1900-1903`.
- 2113, R1-REMEDE — **FECHAR**. Medida entregue em 06/11, posteriormente atualizada em 24/11. `app/docs/BACKLOG.md:2113`, `app/core/placar_estrutural.py:126-136`.
- 2114 e 2115 itens 4–7 — Uma obra de publicação da fonte do R1. A data pode divergir da prova, o número antigo permanece publicável e o selo confere referências textuais. O defeito de data foi confirmado em 06/12. Teto sugerido, uma volta. Item 3 já corrigido, item 6 depende do arquivo de medida ausente. `app/docs/BACKLOG.md:2427`, `bin/gerar_estado.py:32-56,146-175`, `app/core/tests/test_r1_termometro_uma_medicao.py:49-72`, `app/core/espelho_verdade.py:189`.
- 2118 — **FATIA DE O280**. Divergência de horas da comp. 10 medida em 06/11, recorte atual [nao verificado]. `app/docs/BACKLOG.md:2118`, `app/ponto/management/commands/diff_calculador.py:384-399,490-500`.
- 2119 — **FATIA DE O280**. Ainda há possibilidade de mapa vazio sem pares, mas os dias explicitamente bloqueados já passaram a integrar seu universo. Sombra de 19/12 registra 76 pessoas e 1.844 dias na comp. 12; dano ao pagamento [nao verificado]. `app/docs/BACKLOG.md:2119`, `app/ponto/calculador/alimentacao.py:566-588`, `app/ponto/services/dia_pago.py:331-340`, `app/ponto/services/fechamento.py:1517-1565`.

## 01/01 16:50 · sessao 042218ee17ab · PILULA-UMA-MEDIDA · construtor · origem=Code

RESUMO: verde | proximo: RED-CERTO, mutantes e navegador pela sessão | onde: app/chamados/tests/test_chamado_no_modelo.py:45

Diff entregue na cópia, nos cinco arquivos previstos, dentro do teto. Conferência estática concluída. Homologação pela sessão pendente.

### D-1 a D-12

| Decisão | Entrega | Onde |
|---|---|---|
| D-1 | Cabeçalho da casa, metadados abaixo do título. | `app/templates/chamados/detalhe_local.html:31` |
| D-2 | Marcas de situação e urgência, com textos e títulos preservados. | `detalhe_local.html:46`, `app/static/css/hasner-ponto.css:413` |
| D-3 | Dez quadros com `hx-card` e `hx-card-title`, na ordem original. Faixas de 3px. | `detalhe_local.html:74`, `hasner-ponto.css:414` |
| D-4 | Linha do tempo, autoria, datas, conteúdo e PDF. | `detalhe_local.html:82`, `hasner-ponto.css:427` |
| D-5 | Ícones SVG do sprite da casa. | `detalhe_local.html:24`, `detalhe_local.html:108` |
| D-6 | Quatro botões vermelhos, regra local com hover e demais botões próprios azuis. | `detalhe_local.html:135`, `:176`, `:246`, `:247`, `hasner-ponto.css:406` |
| D-7 | Avisos de restrição e formulários condicionados a `pode_agir`. | `detalhe_local.html:218`, `:275` |
| D-8 | Competência pelo fim da janela da empresa da pessoa. | `app/chamados/services/acoes_chamado.py:565`, `detalhe_local.html:330` |
| D-9 | Título, frase e botão da disputa corrigidos. | `detalhe_local.html:258`, `:264`, `:286` |
| D-10 | Cabeçalho e botões com quebra de linha, campos com largura do formulário. | `hasner-ponto.css:416`, `:422` |
| D-11 | **105 → 0 atributos `style=`**. | `detalhe_local.html:9` |
| D-12 | Matriz por conta, competência, PDF auditável e navegador nas duas cascas por mouse e teclado. | `test_chamado_no_modelo.py:45`, `:77`, `:89` |

A competência acrescenta **uma consulta à empresa quando há empresa vinculada**, pela leitura de `corte_da_empresa`. Sem empresa, a função usa o corte padrão. Contagem efetiva em execução [nao verificado]. `app/ponto/janelas.py:48`, `acoes_chamado.py:568`.

A paridade do rótulo com o aplicativo continua cobrando uma única marca de situação e seu texto. `app/api/tests/test_rotulo_da_espera_no_app.py:85`.

### Teto

| Arquivo | Linhas adicionadas |
|---|---:|
| `detalhe_local.html` | 140 |
| `acoes_chamado.py` | 8 |
| `hasner-ponto.css` | 27 |
| **Produto** | **175/175** |
| `test_chamado_no_modelo.py` | 139 |
| `test_rotulo_da_espera_no_app.py` | 1 |
| **Testes** | **140/140** | [nao verificado]

Maior linha adicionada medida com 234 colunas. Conferência por `git diff --numstat HEAD`, incluindo o arquivo de teste novo. [nao verificado]

### RED esperado na base

- `test_quadros_e_restricoes` — faltam os títulos dos quadros no modelo. `test_chamado_no_modelo.py:45`.
- `test_competencia_pelo_fim_da_janela` — o mês e o ano fixos divergem da competência esperada. `test_chamado_no_modelo.py:77`.
- `test_navegador` — a raiz e a aparência exigidas pelo teste ainda não existem. `test_chamado_no_modelo.py:89`. [nao verificado]

### Doze defeitos para plantar

| Nº | Trecho literal e troca proposta | Teste que deve cair | [nao verificado]
|---|---|---|
| 1 | `<h1>{{ chamado.assunto\|default:chamado.titulo }}</h1>` — mover para depois do parágrafo de metadados. `detalhe_local.html:31` | Navegador, metadados (`:130`). |
| 2 | `<h2 class="hx-card-title">Descrição</h2>` — mover o quadro inteiro para depois de Atualizações. `detalhe_local.html:75` | Página, ordem (`:65`). |
| 3 | `<use href="#icon-warning"/>` — substituir o SVG do título da exceção por `⚠️`. `detalhe_local.html:211` | Página, título da exceção (`:65`). |
| 4 | `class="hx-btn hx-btn-danger">Nao, recuso` — trocar `danger` por `primary`. `detalhe_local.html:135` | Navegador, cor da recusa (`:125`). |
| 5 | `value="autorizar_geofence_advertir" class="hx-btn hx-btn-danger"` — trocar `danger` por `primary`. `detalhe_local.html:246` | Navegador, cor da advertência (`:125`). |
| 6 | `#chamado-aberto button[type="submit"].hx-btn-danger` — ampliar para `#chamado-aberto button[type="submit"]:is(.hx-btn-danger,.hx-btn-sm)`. `hasner-ponto.css:406` | Navegador, cor dos botões incluídos (`:125`). |
| 7 | `or chamado.modulo_origem == "gps_ausente"` — trocar por `or is_gestor and chamado.modulo_origem == "gps_ausente"`. `detalhe_local.html:234` | Página, visibilidade do GPS para titular (`:53`). |
| 8 | `{% if pode_agir %}` antes do formulário de regularização — deslocar a condição para antes do botão, deixando o formulário exposto. `detalhe_local.html:275` | Página, ausência de `resolucao` para outra área (`:75`). |
| 9 | `{% if fu.anexo_pdf %}` — trocar por `{% if fu.anexo_pdf and is_gestor %}`. `detalhe_local.html:97` | Página, PDF visível ao titular (`:67`). |
| 10 | `_, fim = janela_atual(timezone.localdate(), chamado.colaborador.empresa_id)` — trocar por `fim = timezone.localdate()`. `acoes_chamado.py:568` | Competência após o corte (`:82`). |
| 11 | `chamado.colaborador.empresa_id` — trocar por `None` na chamada de `janela_atual`. `acoes_chamado.py:568` | Competência da empresa com corte 25 (`:82`). |
| 12 | `onclick="return (hxConfirmSubmit(this, 'Recusar a nova escala? Sua escala volta a como estava antes.'));"` — trocar por `onclick="return true;"`. `detalhe_local.html:134` | Navegador, confirmação da recusa (`:137`). |

### Sem prova nesta volta

- Execução do RED, morte dos mutantes, suíte inteira e comportamento efetivo no Chromium [nao verificado]. [nao verificado]
- Fotografias de antes e depois [nao verificado].
- Contagem real de consultas e dados de produção [nao verificado].

A sessão recebe o diff para executar essas provas e encaminhar ao verificador.

## 01/01 16:49 · sessao 38a05728292b · - · - · origem=Ronald (tmux)

- 2013.4 — FECHAR. Primeira proposta sequencial, aplicação por assinatura e vínculo. Sonda conta dias cobrados nas demais propostas (`chamados_que_morreriam`), sem dano atual medido. `app/chamados/services/proposta_no_fio.py:74-117`, `app/escala/services/propositor.py:617-635`.
- 2013.5 — FECHAR. A marca `aplicavel` envelhece até a lavra das 08:33, porém a ação C10 usa dono, data e vínculo, ignorando essa marca. `app/config/crons.py:718`, `app/escala/services/cadastro_realidade.py:473-489,1176-1182`.
- 2013.6 — FECHAR. Teste ainda usa substring, sem dano provado. `app/escala/tests/test_o261_v_fase_na_lista.py:205-208`.
- 2013.7 — C9 FECHAR (última lavra sem corte retrospectivo, sem dano medido), pautas JA FAZ (pré-filtro pergunta fase antes do motor), documentação FECHAR. `app/escala/services/cadastro_realidade.py:431-443`, `app/ponto/management/commands/pautas_discordantes.py:86-118`, `app/docs/JUIZES.md:131`.
- 2014 — JA FAZ. Teste sintético 11/10 com 0% de paridade permanece CADASTRO em 25/11 07:38. Par E07:00/S19:00 inserido às 07:00 provoca relavra. Consulta por `dias_de_fase_as_of` e janela de competência. `app/escala/tests/test_vfase_dono_as_of.py:10-75`, `app/escala/services/fase_12x36.py:97-195`.
- 2015 — ESPERA PALAVRA. Medir tempo sem `--lavrar`, `--curar` ou `--json`. Censo atual cobre anterior, atual e passado reaberto. Libera opção (c), caso caiba no cron? `app/ponto/management/commands/censo_fase_12x36.py:72-121`, `app/docs/BACKLOG.md:2015`.
- 2017 — FECHAR. Auditoria morta sem mexida; lista original indisponível. 345 dias em 03/11 (246+99). `app/docs/GRADE-MESTRA.md:1558`, `app/docs/RELATO-ARQUIVO.md:48014`.
- 2019 A — FECHAR medida concluída. 04/11 08:5x, sombra, c10 151 pessoas/561 dias, c11 103/206, total 255/1285. 373 chamados aceitam reabrir, mas decisão posterior proíbe reabrir/morrer em massa. `app/docs/RELATO-ARQUIVO.md:48008-48015`, `app/docs/PROMPTS.md:1830`.
- 2019 B — JA FAZ. `classificar_dia` morreu. D4 cobra apenas `irregular`, anteriormente 174 dias concordes e 24 furo/14 parcial em curso eram cobrados. Catraca chegou a zero. `app/relatorios/furos.py:61-67,122-166`, `app/core/medida_leitor_do_dia.py:325-340`.
- 2055 — JA FAZ. Recorte 12 OK às 10:59, pouso a0311aab1 às 11:55 em 07/12, matriz verde 19/20. Consulta estática `MATRIZ[('chamado','um juiz por pergunta')]['verde']`. Pessoas/dias não aplicáveis. `app/docs/RELATO.md:7821,7851`, `app/core/contratos_estruturais.py:265-275`.
- 2073 — ESPERA PALAVRA. Libera a fatia própria do desenho A da cerca dos chamados? Aval de 03/12 registra sem vez, medida desconhecida. Cruzamento potencial com `app/core/juizes.py:1348` (PIRÂMIDE). Corte específico não localizado em CORTES. `app/docs/PROMPTS.md:3377`, `app/docs/RELATO-ARQUIVO.md:58869-58874`, `app/docs/CORTES.md:1016-1020`.

Consultas complementares e detalhes enviados ao agente principal. Nenhum caso real de dezembro/janeiro demonstrado pelos dados fornecidos.

## 01/01 16:48 · sessao 9bc9df3171ae · - · - · origem=Ronald (tmux)

- **2016 — JA FAZ.** Pouso em 13/12 às 08:20. 2.997/3.000 beacons, 379 usuários em 04/11. O navegador incompatível recebe instrução para baixar pelo link existente. Clique real pendente. `app/docs/BACKLOG.md:2016`, `app/templates/holerite/ver.html:254`, `app/docs/RELATO.md:10810`.
- **2018 A/B — JA FAZ.** Veto centralizado, wizard responde 400 com motivo, toast apresenta texto curto. Quatro POSTs em 04/11, 07:34–07:57. Recusas sem persistência no modelo, contagem posterior de pessoas e dias [nao verificado]. `app/escala/folgas.py:812`, `app/escala/views_wizard.py:225`, `app/templates/core/_dialogo.html:61`, `app/docs/PROMPTS.md:1828`.
- **2127 — FATIA DE O280/BATERIA.** Sem vez até espúrias/E4d, sem teto próprio. O teste comum já contém casos de escala e ausência. `app/docs/CORTES.md:1014`, `app/ponto/tests/test_o280_bateria_da_lei.py:2021`, `app/ponto/tests/test_o280_bateria_da_lei.py:2110`.
- **2131 — LISTA AO DP.** O juiz ainda usa a flag atual para todos os dias; peneira em 19/12: 1 pessoa/3 dias na comp11, 1/10 na comp12. Diferença em exportada vai ao DP. `app/core/constants.py:13`, `app/escala/services/leitor_celula.py:502`, `app/docs/BACKLOG.md:2131`, `app/docs/PROMPTS.md:1879`.

As sondas somente leitura, campos dos modelos e limites de validade foram enviados ao agente principal.

## 01/01 16:45 · sessao 18845d35cdf6 · ENTRADA-LOTE48-0101 · leitura · origem=Code

RESUMO: achado | proximo: nenhuma confirmada | onde: BACKLOG.md:2013-2131 [nao verificado na cópia]

A leitura dos arquivos ainda não foi executada. As 18 linhas fornecidas permitem identificar registros de fechamento e medidas históricas, mas a situação no commit, as consultas exatas e a classificação definitiva permanecem [nao verificado]. [nao verificado]

## 01/01 16:44 · sessao 6002ddaff3cc · ENTRADA-LOTE47-0101 · leitura · origem=Code

RESUMO: achado | proximo: GERAR-DIAGRAMA-ESCREVE-NA-ARVORE-VIVA, abrir instrumento em uma volta | onde: bin/gerar_diagrama.py:15

**Entrada e consultas**

O anexo embutido confere com `app/docs/BACKLOG.md:1987–2010`. O arquivo `x_1_linhas.md` não estava disponível. O estado atual de produção e o HEAD git ficam [nao verificado].
As sondas abaixo são propostas somente leitura, sem execução. Usar `(m,a)=(12,2026),(1,2027)`, `W(c)=janela_fechamento(m,a,c.empresa)` e contar cada conjunto `P` de `(colaborador_id,dia)` por `(len({c for c,d in P}),len(P))`. Janeiro ainda incompleto. `app/ponto/janelas.py:22–68`.
Teto zero para itens encerrados. Alterar motor v2, competência exportada, escala, vínculo ou migration exige a autorização indicada na PARADA 2. `CLAUDE.md:193–196,255–283`. Todas as contagens atuais estão [nao medido].

### Entrada dos 18 itens

**1987 — R1-FLIP-NAO-VIROU.** Fechada em 26/10 21h5x. Dos 92 pares aparentes, restaram 12, 18,4 h, 11 pessoas, classificados BATIDA/CADASTRO. A recusa de inverter marca ambígua está correta. Exemplo de teste: 03/08 11h50, marca S a 15 minutos do marco oposto, conserva S. Saída pela fila humana/admin. L-099. `app/docs/BACKLOG.md:1987`, `app/ponto/turnos.py:2619`, `app/ponto/tests/test_flip_estrito.py:26`.
Sonda: `avaliar_fila(dias=(hoje-ini).days+2,agora=agora)` → `P={(i['cid'],i['dia']) for i in itens if i['veredito']=='humano' and CelulaDia.objects.filter(colaborador_id=i['cid'],data=i['dia'],trabalha=True).exists()}`, recortado por W. Mede recusas humanas. Os 12 casos exatos atuais [nao verificado]. Juiz compartilhado com PIRAMIDE. `app/ponto/services/flip_auto.py:258–331`, `app/escala/models.py:1974–1994`, `app/core/juizes.py:220`.
**1988 — ECO-FLUSH.** Pousada. Col478, E de 18/10 18h58 recebida 19/10 19h01m44s, seguida da E verdadeira 18h59 às 19h01m48s. Antes descartava a entrada verdadeira. Correto: pareamento até 20/10 06h55, 716 minutos brutos. Teto de 14 h já implementado. Medida 26/10: 1 eco ≥20h, 7 entre 3–20h, 1 abaixo de 3h. `app/ponto/turnos.py:351–381`, `app/ponto/tests/test_eco_flush_mesmo_turno.py:29–37`, `app/docs/BACKLOG.md:1988`. Compartilha o juiz de pareamento com o calculador (`app/ponto/calculador/dia_e_pares.py:13`).
Sonda por colaborador: `bs=list(batidas_apuraveis(c)); _marca_ecos_flush(bs,cont_max_s=float('inf')); antigos={b.pk for b in bs if b._eco_flush}; _marca_ecos_flush(bs)`. Contar em W as marcas de `antigos` agora sem eco, pelo dia de `dias_das_batidas_identificadas`. `app/ponto/models.py:26–81`, `app/ponto/turnos.py:3126,3200`.
**1989 — EMPRESA-ID-ISDIGIT.** Fechada. Em 26/10 09h5x, `empresa_id=²` dava HTTP 500. Hoje o selo exige 200, com filtro ignorado. Validação `isdecimal()` e `isascii()`. Pessoas/dias de requisições inválidas [nao medido]. O modelo de auditoria não guarda querystring/status HTTP. `app/relatorios/views.py:1597`, `app/relatorios/tests/test_relatorio_janela_da_empresa.py:62–66`, `app/core/models.py:349–377`.
**1993 — FECHAMENTO-REFERENCIA-POR-POSICAO.** Fechada 26/10 23h5x. Teste de 05/10 às 12h: vínculo A termina 05/10, B cobre o fim da competência. Antigo `[-1]` respondia A, correto B. Hoje `vinculo_de_referencia` pergunta ao juiz. Zero empates nas comps 09–11, DIFF 0/588 na 10. Cruza O280 em `app/ponto/services/fechamento.py:133–151,1106`, `app/ponto/tests/test_referencia_pergunta_a_juiza.py:16–51`, `app/docs/BACKLOG.md:1993`.
Sonda: para `c` em `universo_da_competencia(m,a)`, carregar `C=celulas_do_periodo([c.pk],ini,fim)` e `S=sorted(escalas_do_periodo(c.pk,ini,fim,mais={x.escala_geradora_id for x in C.values() if x.escala_geradora_id}),key=lambda e:e.data_inicio)`. Comparar `S[-1] if S else None` com `vinculo_de_referencia(c.pk,ini,fim,S,C)`. Para divergentes, contar dias de `DiaPago.objects.filter(colaborador=c,mes=m,ano=a,tipo='dia',versao='motor')`. Mede exposição da referência. `app/ponto/services/fechamento.py:511,753`, `app/ponto/models.py:315–329`.
**1994 — CATRACA-DA-PERGUNTA-2.** Pousada 26/10 03h0x com 10 cópias; depois chegou a zero. `copias(APP)` e selo exigem o mapa vazio. Fechamento, exportação e prévia delegam. Medida de código, pessoas/dias inaplicáveis. Registro compartilhado com PIRAMIDE. `app/core/censo_pergunta2.py:33–37`, `app/escala/tests/test_contract_juiz_escala.py:351–385`, `app/docs/CORTES.md:794`, `app/core/juizes.py:1346`, `app/folha/export.py:1529`, `app/folha/previa.py:63`.
**1995 — DOIS-DESTINOS-NA-LINHA.** Ainda existem duas fontes. Em 25/10 21h1x, duas pessoas recebiam PAI-12x36.4 e simultaneamente “sem proposta”. Correto: uma autoridade. Destino individual correto [nao verificado]. `app/escala/services/regua_na_lista.py:23–38`, `app/ponto/services/esmeril_espelho.py:253–306`, `app/templates/escala/cadastro_x_realidade.html:31,51`. Corte original `app/docs/PROMPTS.md:1461`, reforçado em `app/docs/CORTES.md:3739,4181–4197`. Registrada até outra palavra. **Autoriza unificar as duas sugestões de Cadastro x Realidade?**
Sonda por dia `d`: `s(k)=MetricaSnapshot.objects.filter(chave=k,escopo='frota',data_ref__lte=d).order_by('-data_ref','-calculado_em').first()`. Contar IDs com algum `destino` em `s('termometro_regua').detalhe['por_colab']` e texto iniciado por `sem proposta:` em `s('esmeril_espelho').detalhe['destino']`. Dias são fotografias da lista. `app/inteligencia/models.py:81–104`.
**1996 — BUG-LASTRO-VAI-E-VOLTA.** Absorvida. Col868, #29292, 173 trocas em sete dias desde 23/10 23h17. Antes fechava e reabria na rodada, correto zero troca sem fato novo. Hoje a reabertura consulta `recusa_da_reabertura`. `app/docs/BACKLOG.md:1996`, `app/chamados/models.py:1442–1468,1497–1516`.
**1997 — BUG-LASTRO-CLASSE-2.** Absorvida pela mesma cura. Em 25/10 17h5x, 16 chamados, #27920 às 07h02 e #34592 a cada cinco minutos. Registro de 17 trocas/24h e 229/7d. Correto zero. A premissa governa fechamento e reabertura. `app/docs/BACKLOG.md:1997`, `app/docs/RELATO-ARQUIVO.md:59597`, `app/chamados/signals.py:41–43`. Ambas compartilham o juiz registrado em `app/core/juizes.py:2509–2514`.
Sonda 1996/1997: `LogAuditoria.objects.filter(acao='estado_chamado',modelo='ChamadoColaborador',objeto_id__in=ChamadoColaborador.objects.filter(modulo_origem='batida_ausente').values('pk')).order_by('objeto_id','criado_em','pk')`. Aplicar aos pares consecutivos o predicado de `trocas_de_estado_em_loop`, excluindo `houve_fato_novo`; separar pelos atores dos respectivos crons e contar `(ch.colaborador_id,dia_do_fato(ch))` em W. Atribuição sem ator [nao verificado]. `app/chamados/services/vigia_loop.py:19–57`, `app/core/models.py:349–373`, `app/chamados/models.py:51–86`.
**1998 — SETE-CRONS.** O plano foi absorvido. Seis viraram vigia, um virou prazo. A classificação antiga hoje está superada. `app/config/crons.py:2196–2258`. Sondas específicas, sempre agrupadas por pessoa/dia do fato em W:
- **Disparar perguntas:** vigia desde 09/11. `contador_fio_mudo(ini=ini,fim=fim,hoje=hoje,agora=agora)['alvos']` e `motivos_que_o_evento_deixou` nas `CelulaDia` da janela, respeitando `_ontem_em_janela`. Esperado zero. `app/chamados/management/commands/disparar_perguntas_competencia.py:77–126,177–197`.
- **Fechar becos:** vigia desde 26/10. Contar `(d.colaborador_id,dia_do_fato(d.chamado))` para `DisputaSupervisao.objects.filter(fechada_em__isnull=True)` com `becos.classificar(d)==becos.FECHAVEL`. Esperado zero. `app/chamados/management/commands/fechar_becos_disputa.py:27–70`.
- **Fechar lastro:** vigia desde 06/11. `P={(ch.colaborador_id,d) for ch,marca,d in com_lastro_sem_evento(julgar())}`. Outubro: fila 2.887, (a)1, (b)0, (c)0, 13 sem marco. `app/ponto/management/commands/fechar_cobranca_com_lastro.py:49–83`, `app/docs/BACKLOG.md:1998`.
- **Reconciliar chamados:** vigia desde 05/11. Em `ChamadoColaborador.objects.filter(status_local__in=VIVOS)`, excluir colaboradores com evento pendente, aplicar `_veredito_premissa`, CSF, `retencao_da_retratacao` e `reconciliaria`, conforme o bloco real 68–96. Acrescentar pares de perguntas absolvidas, rejunção, células absolvidas sem evento e `EventoCelula` morto pelos predicados 99–119. `app/chamados/management/commands/reconciliar_chamados.py:68–142`.
- **Reconciliar fantasmas:** vigia desde 26/10. Filtrar `ChamadoColaborador` por `modulo_origem__in=MODULOS_FANTASMAS,status_local__in=VIVOS`; incluir dia estruturado sem turno aberto quando `premissa_avaliar` responde escopo verdadeiro e premissa morta. Os dois casos antigos, sem identificação [nao verificado]. `app/ponto/management/commands/reconciliar_fantasmas.py:157–222`.
- **Reconciliar órfãs:** vigia desde 29/10. `PerguntaDisputa.objects.filter(pk__in=orfas_pela_lampada_sem_evento()).values_list('colaborador_id','data_evento')`. Esperado zero. `app/ponto/management/commands/reconciliar_perguntas_orfas.py:29–36`, `app/chamados/models.py:3048–3058`.
- **Termômetro:** prazo desde 27/10. Para cada `CelulaDia.objects.filter(data__range=W).select_related('escala_geradora')`, incluir se `deve_vetar_regua(c.escala_geradora)` e contar pessoa/dia. Mede exposição ao escore atual. Cadastro vai à lista. `app/escala/regua_defesa.py:635–645`, `app/escala/models.py:1141–1144`.
1998(a) evento atômico, antirrecursão e selos já existem. (b) S143 consulta `pode_fechar`. (c) prazo L-101. (d) pausa de emissor tem dono, saída e tripwire, L-062. (e) escore tem escritor único e leitores declarados. `app/ponto/portas/celula.py:1783–1793`, `app/ponto/signals.py:102–114`, `app/ponto/tests/test_c3_ordem_dos_receivers_da_batida.py:83–112`, `app/chamados/signals.py:100–137`, `bin/pausar.sh:66–72`, `app/docs/LEIS.md:98,129`. Cruzamento de juiz com PIRAMIDE registrado em `app/core/juizes.py:2509–2514`.
**1999 — LASTRO-DEGRAU-2.** Ainda tem comparação linear. O fechamento pelo evento já exige lâmpada. Teste 12/12, E07h05/S19h01 com cobrança E07h00 e sem ata: vigia conta um escape, fechamento permanece impedido. Medida 28/10: 0/2.154 mudariam, 13 sem marco. Sonda dos escapes: `P={(ch.colaborador_id,d) for ch,marca,d in com_lastro_sem_evento(julgar()) if marcos_acesos_do_dia(ch,d) is None}`. A migração continua nominalmente no grupo congelado em 29/12. `app/ponto/services/lastro.py:354–369,512–524`, `app/ponto/tests/test_lastro_parte2_fecho_no_evento.py:235–264`, `app/docs/RELATO-ARQUIVO.md:49233`, `app/docs/BACKLOG.md:963`, `app/docs/CORTES.md:3695–3707`. **Autoriza retomar o degrau 2 pelo juiz do papel do par?**
**2000 — GERAR-DIAGRAMA.** Achado vivo. Em 25/10 14h3x, o comando regenerou na árvore viva e deixou a cópia com diagrama antigo e suíte vermelha. Hoje continua fixo em `saas_core`. Correto: regenerar a cópia solicitada. Pessoas/dias inaplicáveis, dano de instrumento documentado. Considero atendida a exceção da moratória para bug que trava pouso de produto. Nenhum arquivo guardado precisa mudar. `bin/gerar_diagrama.py:15–16`, `app/core/tests/test_selo_diagrama_do_codigo.py:47`, `app/docs/RELATO-ARQUIVO.md:50364,51178`, `app/docs/BACKLOG.md:3445`, `app/docs/PROMPTS.md:3870`, `app/docs/CORTES.md:5157`.
**2001 — CRON-SOMBRA-65-MIN.** Fechada. 25/10 14h5x, 65 min contra corredor de 63 min, render recusava. Hoje piso 00h13, vizinho 04h25, duração versionada 11.986 s, cabe. Duração real atual [nao verificado]. Sonda mínima: render da configuração sem instalação; pessoas/dias inaplicáveis. `app/config/crons.py:248–249,276–313`, `app/config/crons_duracao.json:91`.
**2002 — DEPLOY-AGENDADO-OCTAL.** Fechada. 25/10 14h5x, disparo 06h08 aparecia como 06h00. Conversão decimal já implementada. Sonda mínima: fixture de minuto `08`, saída `06:08`. Pessoas/dias inaplicáveis. `bin/deploy_agendado.sh:90–92`, `app/docs/BACKLOG.md:2002`.
**2004 — GESTÃO HE.** Já faz. 25/10 16h3x, quatro usuários antes recebiam 404; correto 200 para `autorizar_he`. A tela aceita ambas as permissões. Sonda atual `len([u.pk for u in User.objects.filter(is_active=True) if tem_acao(u,'autorizar_he') and not tem_acao(u,'ver_folha')])`. Dias de acesso histórico [nao verificado]. Cruza livro em `app/ponto/views.py:924–930`, `app/ponto/tests/test_bo_gestao_he_acesso.py:29–40`, `app/colaboradores/mixins.py:348–365`.
**2005 — R1-ESTRUTURA-91.** 25/10 16h39, 91 dias/444,9h/38 pessoas; 26/10 13h20, 33/91,7h/16. Em 04/12 constam dois deltas −60 e pares +11/+13. Hora e resposta correta individual [nao verificado]. O oráculo e a retomada da DIA estão congelados. Sonda proposta, condicionada à palavra: `e6_oraculo --mes 12 --ano 2026` e `e6_oraculo --mes 1 --ano 2027`, sem opções de gravação. Cruza motor v2 e fechamento da O280. Casos de cadastro/batida vão ao DP. `app/docs/BACKLOG.md:2005`, `app/ponto/management/commands/e6_oraculo.py:291–350,445–470`, `app/docs/CORTES.md:3695–3707,3750`. **Autoriza retomar a medição de uma família R1 pela regra?**
**2006 — CARIMBO CCT.** Fechada. Teste: 21/09–05/10 CCT A, 06–14/10 CCT B. Correto dois carimbos, já exibidos no PDF e tela. Sonda: para `FechamentoMensal.objects.filter(mes=m,ano=a)`, obter `R=autoridade_do_periodo(f.colaborador,*W(f.colaborador)).regua_por_fatia`; contar pares das fatias com fonte ausente e comparar `carimbo_da_convencao(R,ini,fim)` aos leitores. Cruzamento O280 no fechamento. `app/ponto/models.py:410–414`, `app/ponto/services/espelho.py:1021–1054`, `app/ponto/services/fechamento.py:349–354`, `app/relatorios/pdf_espelho.py:425`, `app/ponto/tests/test_carimbo_da_convencao.py:152–196`.
**2007 — RÉGUA VIGILANTES.** Fechada. Em 25/10 18h35, seis atos, seis trilhas; antes zero. Motivo novo obrigatório, parâmetros iguais e zero dinheiro alterado. Sonda `AplicacaoConvencao.objects.filter(empresa_id__in=[1,2,4]).values_list('pk','sindicato_id','ativo','motivo')`; para cada fechamento/dia em W dessas empresas, agrupar `regua_para(c,d)['fonte']` e contar pessoas/dias fora da fonte Vigilantes. Trilha: `LogAuditoria.objects.filter(modelo='AplicacaoConvencao',criado_em__date__range=(ini,fim))`. A porta existente resolve. `app/core/models.py:122–168,349–373`, `app/core/services/aplicacao_convencao.py:67–156`, `app/core/regua_cct.py:357–446`, `app/docs/RELATO-ARQUIVO.md:50296–50301`.
**2010 — V-FASE-FILA-PENDENTE.** Registro ainda existente, agora na linha 1006. View já lê `ultimo_lavrado`. Caso antigo: 30/10, comp 11 omitida; medida de 11/341 vínculos, erro atual da view [nao verificado]. Sonda `censo_fase_12x36 --mes 12 --ano 2026` e correspondente janeiro, sem `--lavrar` nem `--curar`; contar pares retornados por `dias_de_fase_as_of`. Falta comprovar condição literal, universo não vazio, contador com RED e reversão pela L-118. Cruza PIRAMIDE em `app/core/juizes.py:1006–1007`, `app/api/views_mensageria.py:1687–1710`, `app/escala/services/fase_12x36.py:117–148`, `app/docs/CORTES.md:768`, `app/docs/LEIS.md:141`. **Autoriza baixar o pendente pela leitura da lavra, com contador e reversão?**

### Fecho

| BACKLOG.md | Item | Saída | Motivo | Arquivo:linha |
|---:|---|---|---|---|
| 1987 | Flip | LISTA AO DP | Causa de batida e cadastro | app/docs/LEIS.md:124 |
| 1988 | Eco flush | JA FAZ | Teto de 14 horas | app/ponto/turnos.py:351 |
| 1989 | Empresa ID | JA FAZ | Validação decimal ASCII | app/relatorios/views.py:1597 |
| 1993 | Referência | JA FAZ | Consulta vínculo do dia | app/ponto/services/fechamento.py:133 |
| 1994 | Catraca | JA FAZ | Zero cópias declaradas | app/core/censo_pergunta2.py:35 |
| 1995 | Dois destinos | ESPERA PALAVRA | Tela preservada por corte | app/docs/CORTES.md:4181 |
| 1996 | Lastro vai e volta | JA FAZ | Guarda de reabertura | app/chamados/models.py:1442 |
| 1997 | Classe 2 | JA FAZ | Mesma premissa | app/chamados/models.py:1497 |
| 1998 | Disparar | JA FAZ | Vigia | app/config/crons.py:2209 |
| 1998 | Becos | JA FAZ | Evento fecha | app/config/crons.py:2213 |
| 1998 | Lastro | JA FAZ | Evento fecha | app/config/crons.py:2217 |
| 1998 | Reconciliar | JA FAZ | Consumidor do evento | app/config/crons.py:2235 |
| 1998 | Fantasmas | JA FAZ | Evento da batida | app/config/crons.py:2239 |
| 1998 | Órfãs | JA FAZ | Evento da lâmpada | app/config/crons.py:2243 |
| 1998 | Termômetro | JA FAZ | Papel prazo | app/config/crons.py:2255 |
| 1998 | a–e | JA FAZ | Guardas, prazo e escritores existentes | app/ponto/portas/celula.py:1783 |
| 1999 | Degrau 2 | ESPERA PALAVRA | Grupo nominal congelado | app/docs/BACKLOG.md:963 |
| 2000 | Diagrama | OBRA | Ainda escreve na árvore errada | bin/gerar_diagrama.py:15 |
| 2001 | Sombra | JA FAZ | Corredor comporta duração versionada | app/config/crons.py:248 |
| 2002 | Octal | JA FAZ | Conversão decimal | bin/deploy_agendado.sh:90 |
| 2004 | Gestão HE | JA FAZ | Permissões alternativas | app/ponto/views.py:924 |
| 2005 | R1 | ESPERA PALAVRA | Oráculo e DIA congelados | app/docs/CORTES.md:3750 |
| 2006 | Carimbo | JA FAZ | Fonte por fatia | app/ponto/services/espelho.py:1021 |
| 2007 | Vigilantes | JA FAZ | Porta auditada | app/core/services/aplicacao_convencao.py:67 |
| 2010 | Fase | ESPERA PALAVRA | Condição de baixa pendente | app/docs/LEIS.md:141 |

### Pedido do construtor — GERAR-DIAGRAMA-ESCREVE-NA-ARVORE-VIVA

**CASO-DE-ORIGEM** — 25/10 14h3x, diagrama da cópia continuou antigo após regeneração. `app/docs/RELATO-ARQUIVO.md:50364`.
**ARQUIVOS** — `bin/gerar_diagrama.py`, `app/core/tests/test_selo_diagrama_do_codigo.py`, selo de host específico para o atalho.
**decisoes** — Aceitar `--dir <copia>`, conferir destino e usar a montagem de cópia existente. Preservar os chamadores da árvore viva. L-105. `bin/molde_fatia/rodar.sh:19`, `app/docs/LEIS.md:133`.
**RED** — Invocar o atalho de uma cópia com subprocesso simulado. Exigir montagem daquela cópia e recusa de `docker exec saas_core`. Hoje cai pela constante `CMD`. `bin/gerar_diagrama.py:15–16`.
**leitores** — Selo do diagrama e cadeias de marco. `app/core/tests/test_selo_diagrama_do_codigo.py:47`, `bin/molde_fatia/cadeia.sh:41`.
**escritores** — O gerador existente de ARQUITETURA.mmd e MAPA.md. `app/core/management/commands/gerar_diagrama.py:1539–1563`.
**perguntas de lei (0)** — A exceção do instrumento está escrita. `app/docs/BACKLOG.md:3445`.
**PROIBIDO** — Tocar produção durante a prova, motor, juízes, crons, dados e migrations. `CLAUDE.md:158,193–196`.
**TETO** — Uma volta proposta, prova isolada e pouso próprio de instrumento. `app/docs/LEIS.md:133`, `CLAUDE.md:277–281`.

_3067 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
