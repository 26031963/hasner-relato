# CODEX-ESTADO

> Ultima resposta processada: **01/01/2027 15:52** · publicado em **01/01/2027 15:52** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 01/01 15:52 · sessao ee528fef6148 · AEJ-GERADOR · construtor · origem=Code

RESUMO: achado | proximo: sessão rodar RED e mutantes | onde: app/ponto/services/triagem_batida.py:647

Apliquei exatamente `x_1_troca.patch`. Os seis hashes resultantes coincidem com o anexo. [nao verificado]

### Teto

Medido por `git diff --numstat HEAD~1`.

| Categoria | Entraram | Teto |
|---|---:|---:|
| Produto | 200 | 200 |
| Testes | 318 | 320 | [nao verificado]

Maior linha da peça com 190 colunas. Sintaxe e paridade das APIs conferidas estaticamente.

### Decisões

- D-1. Retorno da duração do livro e do par erro/duração. `app/ponto/livro_marcacao.py:25`
- D-2. Desconto nas quatro leituras do relógio. `app/api/views.py:530`, `app/api/views_core.py:508`, `app/ponto/services/triagem_batida.py:128,645`
- D-3. Prazo da confirmação calculado no ramo de entrada. `app/ponto/services/triagem_batida.py:646`
- D-4. Normalização do zero para texto. `app/ponto/livro_marcacao.py:32`
- D-5. Ordem das recusas preservada. `app/api/views_core.py:403-438`

**Ressalva:** a linha 647 estabelece o prazo antes da consulta de duplicidade da linha 689. Se a confirmação reutilizar uma batida anterior, o prazo será calculado pela hora da tentativa. A ocorrência desse caso está [nao verificado]. Mantive a troca literal solicitada.

### RED-CERTO

| Conferência | Mutante a executar |
|---|---|
| Zero numérico e textual — `test_livro_da_marcacao.py:126` | Restaurar a leitura do valor cru sem normalização. |
| Hora nas APIs e navegador — `test_livro_da_marcacao.py:139` | Restaurar a captura antecipada ou retirar o desconto do livro. |
| Confirmação aos 299 segundos — `test_livro_da_marcacao.py:196` | Restaurar a escrita do prazo na visão. |

O vigia da manhã também lê a chegada e a hora interpretada em `app/ponto/livro_marcacao.py:69-77`.

Diff entregue na cópia, sem commit. Suíte, RED e morte dos mutantes [nao verificado], reservados à sessão certificadora. [nao verificado]

## 01/01 15:50 · sessao a0388770dc34 · ENTRADA-LOTE39-0101 · leitura · origem=Code

RESUMO: achado | proximo: nenhuma | onde: app/ponto/views.py:1324

**Alcance.** O arquivo `x_1_linhas.md` não estava na cópia. Usei o anexo da mensagem. O BACKLOG está em `app/docs/BACKLOG.md`. Hash conferível, implantação atual e incidência em dezembro/janeiro [nao verificado]. Nenhuma consulta de produção ou suíte executada.

**Convenção das sondas.** Todas são propostas de leitura, sem execução.

- Para cada empresa `e` em `Empresa.objects.filter(ativa=True,em_rollout=True)` e `(m,a)` em `[(12,2026),(1,2027)]`, usar `ini,fim=janela_competencia(e,m,a)`. O corte é cadastral. `app/colaboradores/models.py:40`, `app/folha/export.py:51`.
- `C=CelulaDia.objects.filter(colaborador__empresa=e,data__range=(ini,fim))`; `P=PerguntaDisputa.objects.filter(colaborador__empresa=e,data_evento__range=(ini,fim),conversa=False)`; `F=FechamentoMensal.objects.filter(colaborador__empresa=e,mes=m,ano=a)`; `D=DiaPago.objects.filter(colaborador__empresa=e,mes=m,ano=a,tipo='dia',versao='motor')`. Campos conferidos em `app/escala/models.py:1978`, `app/chamados/models.py:3051`, `app/ponto/models.py:320` e `:410`.
- `N(S)` conta colaboradores distintos e pares distintos `(colaborador_id,dia)`. Para aberta, excluir `competencia_fechada_para_celula(e.pk,m,a,cid)` e separar competências trancadas por `competencia_trancada(e.pk,m,a)`. `app/folha/export.py:772`, `app/ponto/services/fechamento.py:1862`.
- Impactos atuais de todas as sondas [nao medido]. Casos sintéticos demonstram comportamento do código. Teto dos itens cumpridos ou fechados: zero voltas. Alterações futuras seguem L-009, L-094, L-092 e L-113. `app/docs/LEIS.md:67`, `:114`, `:127`, `:160`.

## Leitura dos 20 registros

- **1697 — O246.** Arquivada sem prova, 18/12. O aceite atual passa por `checar_declaracao` e `declarar_dia`, com rollback se recusado. O caso antigo col951, 24/09, quatro perguntas e nenhuma folga, tem porta hoje. Residual validado que acusa vai para Cadastro x Realidade. Em 10/10, 112 dias/60 pessoas, 103 aceitos, nove vetados. Sonda `N((p.colaborador_id,p.data_evento) for p in P if p.estado==p.VALIDADA and p.resposta_colab=='FOLGA_CONTESTA' and not o_dia_ja_e_folga(p.colaborador,p.data_evento))`, separar pelo resultado de `checar_declaracao`. Lista ao admin. Cruza o vigia do fio. Reabertura somente com caso real, conforme `app/docs/CORTES.md:1094`. `app/chamados/services/validacao.py:520`, `:584`, `app/chamados/services/vigia_fio.py:109`, `app/docs/BACKLOG.md:1697`.
- **1698 — O247.** Fechada 12/10. A porta aceita janela opcional e exclui retratadas. Os três consumidores migraram. B5-j exige zero universos crus e limita copiadores a oito. Medida de 12/10: órfãs 463→440. Exemplo sintético, entrada retratada em 10/12 às 08h, antigo universo podia abrir um turno, atual exclui a marca. Sonda por colaborador, diferença dos dias `t.data_turno` com `t.aberto` entre `parear_turnos(Batida.objects.filter(colaborador=c))` e `parear_turnos(batidas_apuraveis(c))`, recortada à janela. Dívida futura de geometria pertence à DIA. L-025. `app/ponto/turnos.py:3126`, `app/ponto/utils_turno_orfao.py:28`, `app/ponto/management/commands/reconciliar_fantasmas.py:95`, `app/ponto/services/triagem_batida.py:172`, `app/ponto/tests/test_tripwire_b5j_universo_de_apuracao.py:206`.
- **1703 — O252(1). ACHADO.** O botão consulta o juiz, mas usa somente `travas_aprovacao`. Exemplo sintético: demissão em 07/12 às 17h, oito horas gravadas, zero turnos abertos e nenhuma trava de âncora. Juiz responde `fora/rescisao_modulo_proprio`; botão pode aprovar. O corte de 12/10 manda ficar fora. Medida histórica: 524/993 discordantes, 352 passavam indevidamente, 95 rescisões; às 16h40, 28 contas vazias liberáveis e 53 com turno aberto. Sonda `I=classificar_export(e,m,a,fechamentos=F.filter(status='aberto'))`; comparar `not trava_do_grupo(i['travas_aprovacao'])` com `i['status']=='entra' and not set(i['travas_aprovacao'])&{'turno_aberto','sem_ancora_12x36'}`; repetir modo selecionado com `IGNORA_NO_SELECIONADO`. Contar pessoas por motivo, dias causais de furo por `motivos_retencao_celula(...,com_dias=True)`; carimbo mensal sem dia próprio. Cruza **livro dos toques**, `app/ponto/views.py`. Teto a definir após medida. `app/folha/export.py:1016`, `:1061`, `app/ponto/views.py:1324`, `:1389`, `app/ponto/services/fechamento.py:1647`, `app/docs/BACKLOG.md:1703`.
- **1703 — O252(2).** Carimbo do TXT conforme: quem entra, dispensada conta vazia, preservadas demais travas. Corte 12/10 às 18h50, 157/202 carimbáveis. Sonda sobre `I`, contar os `entra` cujas travas restantes após retirar `conta_vazia` sejam vazias. Dias não se aplicam ao carimbo mensal. `app/folha/views.py:269`, `app/docs/CORTES.md:755`.
- **1705 — O254 A/B.** A matriz tem leitor, teste e pendentes vazios. B executa L-033: furo somente de pausa não retém. Em 12/10, 58 pessoas-competência liberadas, 545 dias. Sondas `len(PENDENTES_BATIDA)` e a de O259(2). Registro em comum com PIRAMIDE; cálculo futuro com O280. `app/core/contratos_estruturais.py:381`, `app/core/juizes.py:1305`, `app/folha/export.py:1409`, `app/docs/BACKLOG.md:1705`.
- **1706 — O257.** Absorvida por K6/K9. TXT vigente e holerite publicado da própria pessoa são julgados pelas autoridades atuais. As três funções de `gerar_celulas` leem delas. Medida histórica de 24/10: sete triplas, zero mudança de janela. Sonda sobre C inteira, comparar `(ini,fim,m,a) in _competencias_exportadas(e.pk,c.colaborador_id)` com `competencia_fechada_para_celula(e.pk,m,a,c.colaborador_id)`; `N` das divergências. Cruzamento PIRAMIDE, `app/core/juizes.py:354`. `app/folha/export.py:731`, `:772`, `app/ponto/management/commands/gerar_celulas.py:137`, `:194`, `:219`, `app/docs/CORTES.md:782`, `:783`.
- **1707 — O258(1).** No ar desde 13/10, DIFF zero. `flip_auto` pergunta `dia_encerrado`. Caso do teste: 15/06, entrada 19h, às 06h de 16/06 ainda aberto; regra antiga encerrava pela data, atual responde falso. Sonda `N((c.colaborador_id,c.data) for c in C if dia_encerrado(c.colaborador,c.data,agora=t)!=(c.data<timezone.localdate(t)))`. Cruza DIA, `turnos.py`. `app/ponto/services/flip_auto.py:292`, `app/ponto/tests/test_juiz_dia_encerrado.py:99`, `app/docs/CORTES.md:758`.
- **1707 — O258(2–3).** Par completo no ar desde 27/10, ambas as portas consultam o juiz. Teste de 20/07: marcas 07h,12h,12h01,12h03,13h,19h; às 18h zero candidato, no dia seguinte às 12h um. Sonda `N((c.pk,d) for c in Colaborador.objects.filter(empresa=e) for d,_ in varrer_pares_embutidos(c,fim,(fim-ini).days,agora=t) if ini<=d<=fim)`; candidatos são sinais ao admin. Os demais crons saíram da varredura e as duas listas do contrato zeraram. Sonda estrutural `len(JUIZES_POR_VARREDURA),len(PENDENTES_CHAMADO)`. `app/ponto/management/commands/detectar_par_relampago.py:169`, `:240`, `app/ponto/tests/test_par_relampago_pelo_turno.py:55`, `app/config/crons.py:2201`, `app/core/contratos_estruturais.py:265`.
- **1708 — O259(1–2).** Fechada 13/10. PAR declarado em `MotorBase.calcular_periodo`; troca pelo v3 pertence à O280. A retenção isenta a pausa pela L-033, com baixa pela L-118. Em 13/10, zero barrados somente pela pausa, 580 dias isentos. Sonda `folha.services.vigia_pausa.censo(empresas=[e],competencias=[(m,a)])`, conferir `barrados_so_por_pausa` e `dias_retidos_que_sao_pausa`. Para pessoas/dias, cruzar os `celula_id` retornados por `motivos_retencao_celula(...,com_dias=True)` com `nao_retem_pela_pausa(c)`. `app/core/juizes.py:1227`, `:1279`, `app/folha/services/vigia_pausa.py:100`, `app/docs/LEIS.md:83`, `:141`.
- **1709 — O260.** Corrigida na origem. Isento e janela colapsada devolvem `([],[])`. Em 12/10, 90 retornos malformados, 14 isentos e 298/312 janelas colapsadas. Sonda para cada `f in F`: verificar `isinstance(r,tuple) and len(r)==2`, com `r=motivos_retencao_celula(f.colaborador,ini,fim,com_dias=True)`. Contar pessoas com retorno inválido; janela colapsada tem zero dias. `app/folha/export.py:1454`, `:1510`, `app/docs/BACKLOG.md:1709`.
- **1710 — LINHA-X-BADGE.** Fechada, carimbo da régua por dia e vigia existentes. Caso col418, 22/08: 9,05h contra 5,92h. Comp.10 zerada em outubro; 72 casos da 09 entregues tinham dona O269. Sonda `r=folha.porta_export.medir(e,m,a)`; pessoas distintas em `r['linha_x_badge_divergentes']`; dias de trabalhadas em `N((x['colab'],x['dia']) for x in r['espelho_x_dia_pago'])`. Para noturnas/atraso, agrupar `D` dessas pessoas por `versao_motor`; dias causais exatos [nao verificado]. L-095/L-099. `app/ponto/services/dia_pago.py:357`, `app/folha/porta_export.py:260`, `:288`, `:744`.
- **1713 — O261 fases 1–3.** Fechada 24/10, registrado zero fio morto. Medida de origem 12/10: 94 pessoas, 133 dias; 73 de hoje, três sem emissão e 57 com pergunta morta. O vigia atual distingue porta viva, cadastro, ausência pendente, admin e DP. Sonda `r=censo(empresas=[e],agora=t,limite=10**9)`; `N(C.filter(pk__in=r['celulas_do_fio_morto']).values_list('colaborador_id','data'))`; estratificar pelas `classes_do_fio_morto` e `P.via_resolucao`. Complementar `censo_alcance(competencia=(m,a),agora=t)` e contar `(x[1],x[2])` dos `alcance_dias` com `x[4]=='sem_porta'`. Reparos somente pelas portas. Cruza livro, `vigiar_fio_morto.py`. L-039/L-061/L-110. `app/chamados/services/vigia_fio.py:296`, `:423`, `:524`, `app/docs/CORTES.md:760`.
- **1714 — BO-FERIADO(1–4).** Arquivada feita em 18/12. Os 11 colaboradores de 12/10 eram cadastro. Porta de alterar vínculo e reavaliar ausência existe, exige `!` para nova alteração. Sonda de efeito `N((ch.colaborador_id,d) for ch,d in espurios(universo(e.pk)) if ini<=d<=fim)`, cruzar vínculo vigente, `trabalha_em_feriado` e `posto.opera_em_feriado`; divergência cadastral vai ao DP. Sem caso atual comprovado. `app/chamados/services/feriado_reavaliar.py:15`, `:24`, `app/escala/models.py:1164`, `app/colaboradores/services/vinculo.py:977`, `app/docs/BACKLOG.md:1714`.
- **1721 — BO-B.** Curas autorizadas feitas. Caso col349, 07/10, 07h02–12h59 e entrada 13h53 sem saída: antes zero, regra 357 min. Origem 1.305 dias/268 pessoas/56.293 min. Há casos residuais na bateria, destinados à O280 e DIA. Sonda `N((d.colaborador_id,d.data) for d in D if abs(d.minutos_realizados-60*d.horas_trabalhadas)>10)`, somar diferença em minutos, estratificar ZERO/ATE_PREVISTO e confrontar `realizado_do_dia`. Divergência bruta não prova dano. Motor v2 exige `!`. `app/ponto/tests/test_bob_dia_pago_se_contradiz.py:18`, `:166`, `app/ponto/tests/test_o280_bateria_da_lei.py:3338`, `app/docs/CORTES.md:784`.
- **1725 — VARREDURA A/B/C/D.** Lista de juízes por varredura vazia. A virou vigia; B migrou para evento, porta ou prazo; C e D ganharam delegação de prazo. O registro de cada saída está em `app/config/crons.py:2201-2331`. Sonda estrutural `len(JUIZES_POR_VARREDURA)`; pessoas/dias não se aplicam a esse contador. Para o resíduo D+7, `N((u.colaborador_id,d) for u in Ausencia.objects.filter(colaborador__empresa=e,status='aguardando_documento',prazo_documento__lt=hoje).exclude(tipo='ferias') for d in dias_da_ausencia(u.tipo,u.data,u.data_fim,ini,fim))`. Vencimento vai ao DP. Variação de prazo entre empresas [nao verificado]. `app/ponto/models.py:792`, `app/ponto/services/ausencia.py:1452`, `app/docs/LEIS.md:129`.
- **1726(1) — E1.** Migração feita e contrato verde. Ressalva: sem geradora, `vinculo_do_dia` escolhe o mais recente, enquanto `vinculo_que_cobre` admite ambiguidade. Exemplo sintético, 25/12 às 08h, dois vínculos inativos com vigência sobreposta, inícios 01/10 e 01/11: primeiro juiz escolhe 01/11, segundo devolve `ambiguo`. Sonda `N((c.colaborador_id,c.data) for c in C if not c.escala_geradora_id and vinculo_que_cobre(c.colaborador_id,c.data)[1]=='ambiguo' and vinculo_do_dia_carregado(c.colaborador_id,c.data) is not None)`. Lista de inconsistências já existe. Dano atual [nao verificado]. `app/escala/alimentacao.py:305`, `app/escala/folgas.py:674`, `app/escala/services/vinculos_inconsistentes.py:16`, `app/docs/CORTES.md:791`.
- **1726(2–3) — E2 e K6/Folha.** E2 usa `vinculo_cobre_a_data`; sonda por C com geradora, comparar `_outro_vinculo_cobre(c.escala_geradora,c.data)` com existência de outro vínculo aceito pelo juiz. K6 cumprido, sonda O257. Quanto ao TXT sem tranca, O121 teve F1 no ar e restante encerrado. Sonda por C inteira, `motivo_que_barra_ato_humano(c.colaborador,c.data)`, separar TXT vigente, holerite e tranca. Corte 21/12, teto três voltas, `!` limitado ao ato individual; legado genérico protegido. `app/ponto/management/commands/gerar_celulas.py:271`, `app/docs/CORTES.md:794`, `:1225-1240`, `app/docs/BACKLOG.md:1419-1421`.
- **1726(4–5).** Escritor de chamado C7 tem teste e idempotência; sonda `trilha_x_banco()['chamados']`, consultar `ChamadoColaborador` por esses PKs, contar com `dia_do_fato`. Os dois selos por efeito existem: `vigia_pareador_celula.censo(m,a,empresas=[e])['casos']` e `vigia_ausencia_veredito.censo(empresas=[e])['casos']`; contar pares pelos dias da janela. Futuro desvio do pareador segue DIA. `app/core/contratos_estruturais.py:501`, `app/chamados/services/vigia_loop.py:102`, `app/ponto/services/vigia_pareador_celula.py:42`, `app/ponto/services/vigia_ausencia_veredito.py:30`.
- **1727 — E6-NONE.** Feita 24/10, R1 312 (92/74/146). Sem vínculo é CADASTRO. Sonda `N((c.colaborador_id,c.data) for c in C if cadastro_do_dia_carregado(c.colaborador_id,c.data)['sem_vinculo_no_dia'])`. Saída existente é lista do cadastro. `app/ponto/supra_juiz.py:195`, `:244`, `app/ponto/management/commands/e6_oraculo.py:92`, `app/docs/BACKLOG.md:1727`.
- **1728 — GRADE-E1.** Feita, arquivada. As duas grades leem a juíza. Caso histórico col309, comp.09, previsto onde a juíza calava. Sonda anterior, trocando a chave por `sem_vinculo_em_dia_de_trabalho`. Revisão cadastral pela porta. `app/escala/utils.py:1083`, `:1447`, `app/ponto/supra_juiz.py:244`.
- **1731 — AUSÊNCIA X VEREDITO.** Curada 25/10, falta decidida evita `nunca_bateu`, L-039. Oito casos de origem; frota dez, quatro em exportada. Sonda `vigia_ausencia_veredito.censo(empresas=[e])['casos']`, recortar competência e contar pares. Exportadas para DP e eventual `!`. `app/ponto/services/cartorio.py:1480`, `:1537`, `app/ponto/services/vigia_ausencia_veredito.py:30`.
- **1736 — CONCORDE B.** Fechada 24/10. De 255 dias/66 pessoas, 183/44 para cadastro. Sonda `N((c.colaborador_id,c.data) for c in C.filter(veredito='concorde') if (c.ata or {}).get('n_missing',0)>0 and (c.ata or {}).get('minutos_realizados',0)>0 and cadastro_do_dia_carregado(c.colaborador_id,c.data)['folga_nao_definida'])`. Lista do admin já contempla dono CADASTRO. `app/ponto/management/commands/e6_oraculo.py:77`, `:104`, `app/docs/BACKLOG.md:1736`.
- **1738 — VIVA-DELEGA.** Arquivada feita. Caso col549, 14h40, capturou divergência temporal. `.viva` delega, SQL é pré-filtro abrangente. Sonda `N((p.colaborador_id,p.data_evento) for p in P.exclude(PerguntaDisputa.q_vivas()) if pergunta_viva(p))`; esperado zero. Cobrança e escritor refinam pelo juiz; eventual novo leitor divergente pertence à PIRAMIDE/ESMERIL. `app/chamados/models.py:4266`, `:4317`, `app/chamados/services/cobranca.py:238`, `app/ponto/services/veredito_celula.py:215`.
- **1744 — CÉLULA SEM VEREDITO (a/b).** Cancelada. Os 25 dias sem veredito e os 14 após demissão eram colaboradores de teste; frota real zero em 24/10. Sondas `N((c.colaborador_id,c.data) for c in C.filter(veredito__isnull=True) if dia_encerrado(c.colaborador,c.data,agora=t))` e `N((c.colaborador_id,c.data) for c in C if c.colaborador.data_demissao and c.data>c.colaborador.data_demissao)`. `app/docs/BACKLOG.md:1744`, `app/escala/models.py:2069`, `app/ponto/turnos.py:2135`.

## Fecho

| BACKLOG | Item | Saída | Motivo | Prova |
|---|---|---|---|---|
| 1697 | O246 | LISTA AO DP | Passivo cadastral, reentrada somente com prova | `app/docs/CORTES.md:1094` |
| 1698 | O247 | JA FAZ | Universo e tripwire existentes | `app/ponto/turnos.py:3126` |
| 1703 | 1 | FATIA DE LIVRO DOS TOQUES | Botão ainda admite fora do TXT; medir | `app/ponto/views.py:1324` |
| 1703 | 2 | JA FAZ | Carimbo conforme ao juiz | `app/folha/views.py:269` |
| 1705 | A | JA FAZ | Matriz ganhou leitor | `app/core/contratos_estruturais.py:381` |
| 1705 | B | JA FAZ | Pausa isolada não retém | `app/folha/export.py:1409` |
| 1706 | O257 | JA FAZ | K6 e K9 absorveram | `app/folha/export.py:772` |
| 1707 | 1 | JA FAZ | Fato encerrado rege flip | `app/ponto/services/flip_auto.py:292` |
| 1707 | 2 | JA FAZ | Par completo rege ambas as portas | `app/ponto/management/commands/detectar_par_relampago.py:240` |
| 1707 | 3 | JA FAZ | Varredura e pendentes zerados | `app/core/contratos_estruturais.py:265` |
| 1708 | 1 | JA FAZ | Juiz do par declarado; sucessor O280 | `app/core/juizes.py:1227` |
| 1708 | 2 | JA FAZ | Isenção e contador da pausa | `app/folha/services/vigia_pausa.py:100` |
| 1709 | O260 | JA FAZ | Retorno com dois elementos | `app/folha/export.py:1454` |
| 1710 | Linha/badge | JA FAZ | Régua lavrada e contador | `app/ponto/services/dia_pago.py:357` |
| 1713 | Fase 1 | JA FAZ | Censo pela autoridade | `app/chamados/services/vigia_fio.py:296` |
| 1713 | Fase 2 | JA FAZ | Portas e donos identificados | `app/chamados/services/vigia_fio.py:423` |
| 1713 | Fase 3 | JA FAZ | Vigia de alcance existente | `app/chamados/services/vigia_fio.py:524` |
| 1714 | 1 | LISTA AO DP | Divergência de vínculo mensurável | `app/chamados/services/feriado_reavaliar.py:24` |
| 1714 | 2 | LISTA AO DP | Cadastro é dono | `app/docs/LEIS.md:124` |
| 1714 | 3 | JA FAZ | Porta existente; novo apply exige ! | `app/colaboradores/services/vinculo.py:977` |
| 1714 | 4 | FECHAR | Registro arquivado feito | `app/docs/BACKLOG.md:1714` |
| 1721 | BO-B | FATIA DE O280 | Resíduos de cálculo na bateria | `app/ponto/tests/test_o280_bateria_da_lei.py:3338` |
| 1725 | A | JA FAZ | Vigias declarados | `app/config/crons.py:2201` |
| 1725 | B | JA FAZ | Eventos e portas migrados | `app/config/crons.py:2201` |
| 1725 | C | JA FAZ | Prazo delegado | `app/config/crons.py:2271` |
| 1725 | D | JA FAZ | Prazo gravado e decisão do DP | `app/ponto/services/ausencia.py:1452` |
| 1726 | 1 | LISTA AO DP | Ambiguidade cadastral sem dano atual medido | `app/escala/folgas.py:674` |
| 1726 | 2 | JA FAZ | Cobertura centralizada | `app/escala/alimentacao.py:221` |
| 1726 | 3 Folha | JA FAZ | Ato individual pela O121 | `app/docs/CORTES.md:1225` |
| 1726 | 3 K6 | JA FAZ | TXT vigente é autoridade | `app/folha/export.py:731` |
| 1726 | 4 | JA FAZ | C7 com teste e idempotência | `app/core/contratos_estruturais.py:501` |
| 1726 | 5 par 1 | JA FAZ | Vigia de pareamento existe | `app/ponto/services/vigia_pareador_celula.py:42` |
| 1726 | 5 par 2 | JA FAZ | Vigia de ausência existe | `app/ponto/services/vigia_ausencia_veredito.py:30` |
| 1727 | E6 | JA FAZ | Vínculo ausente vira cadastro | `app/ponto/supra_juiz.py:244` |
| 1728 | Grade | JA FAZ | Leitura da juíza | `app/escala/utils.py:1083` |
| 1731 | Contador | JA FAZ | Falta decidida e vigia | `app/ponto/services/cartorio.py:1537` |
| 1736 | Concorde | LISTA AO DP | Folga indefinida é cadastro | `app/ponto/management/commands/e6_oraculo.py:104` |
| 1738 | Viva | JA FAZ | Property delegada | `app/chamados/models.py:4328` |
| 1744 | a | FECHAR | Caso de teste | `app/docs/BACKLOG.md:1744` |
| 1744 | b | FECHAR | Caso de teste após desligamento | `app/docs/BACKLOG.md:1744` |

**Cortes vigentes.** DIA congelada em 29/12, 14 locais do motor e três do fechamento aguardam v3; seis aguardam outra palavra. PIRAMIDE reabriu mapa e guarda, P4 segue fechada. O280 fatias 11/12 liberadas somente para contrato em papel em 01/01. Pergunta para eventual retomada desses resíduos: Ronald libera sua construção após a medida de dezembro e janeiro, sim ou não? `app/docs/CORTES.md:3748`, `:4693`, `:5087-5101`.

**Nenhuma obra independente abre.** O achado prioritário é O252(1), ainda sem medida atual e cruzando arquivo do livro dos toques. O próximo passo é a sonda de divergência do botão, antes de qualquer construtor. `CLAUDE.md:259-279`, `app/ponto/views.py:1324`.

## 01/01 15:49 · sessao 78a180569b90 · ENTRADA-LOTE40-0101 · leitura · origem=Code

RESUMO: achado | proximo: nenhuma | onde: app/ponto/turnos.py:1510

**ENTRADA-LOTE40-0101 — 01/01/2027**

Encontrei três classes de defeito ainda reproduzíveis pelo código: hora do PDF, largura histórica do intermitente e separação de turnos pelo teto antigo. Nenhuma tem abertura independente liberada. (app/folha/views_retrato.py:515, app/escala/utils.py:1516, app/ponto/turnos.py:1510, app/docs/CORTES.md:3701,4329)

**Convenções das sondas:** executar separadamente para `(m,a)=(12,2026),(1,2027)`. `U=Colaborador.objects.select_related('empresa')`; `J(c)=janela_fechamento(m,a,c.empresa)`; `D(c)=CelulaDia.objects.filter(colaborador=c,data__range=J(c))`; `P(c)=DiaPago.objects.filter(colaborador=c,mes=m,ano=a,versao='motor',tipo='dia')`. Contar pessoas distintas e pares distintos `(colaborador_id,data)`. (app/colaboradores/models.py:323, app/ponto/janelas.py:66, app/escala/models.py:1978, app/ponto/models.py:320)
Nenhuma sonda foi executada. Incidência atual e minutos nas duas competências [nao medido]. Para datas futuras de janeiro, ocorrência efetiva [nao verificado].
Teto das entradas encerradas ou em espera: zero voltas liberadas. Alteração do v2, gravado exportado, escala, vínculo ou migration exige autorização correspondente. Cadastro e batida seguem pela lista ao DP. (CLAUDE.md:195,255–282, app/docs/LEIS.md:124,127)

**Leitura por item**

- **1704 O253 (1)** — Pousada 12/10, absorvida pela UI-RETRATO-TRIAGEM. Barra precede filtro. (app/docs/BACKLOG.md:1704, app/templates/folha/retrato_folha.html:33). Ordem visual se verifica no HTML; pessoas/dias afetados [nao medido].
- **1704 O253 (2)** — Situação retirada; Dono fixo. As palavras do aval antigo foram alteradas por cortes posteriores, inclusive Sem ação disponível. (app/folha/retrato_folha.py:1053, app/docs/CORTES.md:772,903)
- **1704 O253 (3)** — LED pergunta ao dono. Sonda dos itens 1–3: `RetratoFolha.objects.filter(mes=m,ano=a)`; para cada `r`, aplicar `quadros_barra_retrato(r.linhas,hoje=r.lavrado_em.date())`, conferir números com `recortar` e chaves de `led_da_linha`. Contar divergentes pelos campos JSON `colab`, `datas`. (app/folha/models.py:449, app/folha/retrato_folha.py:585,963,995)
- **1704 O253 (4)** — Abertura corrigida por `janela_atual`. Exemplo de teste em 01/01, corte 21: dezembro → janeiro. Sonda `Empresa.objects.filter(ativa=True)` e `janela_atual(date(2027,1,1),empresa)`, confrontar competência selecionada. (app/folha/views_retrato.py:177–192, app/ponto/janelas.py:72) Cruzamento com aparência somente se reabrir.
- **1718 PDF** — Ainda imprime hora da emissão sem identificar a hora da foto. Col967, 27/11, foto 06:49: pendente versus rescisão. Hora efetiva da emissão [nao verificado]. Registro de 27/11 mantido em 30/12, sem vencimento indicado. **Você libera acrescentar a hora da foto ao PDF?** Sonda `RegistroPDFAuditavel.objects.filter(tipo='outro',filtros_json__mes=m,filtros_json__ano=a,filtros_json__recorte__isnull=False)`; conta emissões, mas não preserva os IDs/dias da foto emitida. (app/folha/views_retrato.py:214,515–519, app/relatorios/pdf_base.py:72, app/relatorios/models.py:48, app/docs/CORTES.md:2793,2863,4329)
- **1720 BO (1–3)** — Backend registrado no ar 23/10. Mesmo fato devolve 200, veto real 409 com aviso deduplicado; selo cobre ambos. Caso do teste 20/10: dois envios → uma ausência. Sonda duplicidade `Ausencia.objects.exclude(status='rejeitada').values('colaborador_id','tipo','data').annotate(n=Count('pk')).filter(n__gt=1)` recortada por J; vetos `LogAuditoria.objects.filter(acao='ausencia_recusa_avisada',modelo='Colaborador')`, pares `objeto_id`/`valor_depois['data']`. Reenvio real, 48h e diálogo APK [nao verificado]. Cruzaria livro e ESMERIL em `app/api/views.py`; saldo HAIKU pertence à dona. (app/ponto/services/ausencia.py:542, app/api/views.py:1840,1914,1934, app/api/tests/test_bo_atestado_409_mudo.py:47, app/core/models.py:349, app/ponto/models.py:756)
- **1743 VARREDURA** — Os 21 juízes de varredura viraram tupla vazia. Em 24–25/10, reconciliar tinha residual 7→0. Vínculo divergente virou cadastro C8; termômetro virou prazo. Sonda `LogAuditoria.objects.filter(ator__startswith='sistema:',criado_em__date__range=J(c),modelo='ChamadoColaborador')`; juntar `objeto_id` a `ChamadoColaborador.pk`, contar `colaborador_id,celula.data` por ator; sem célula, dia [nao verificado]. Cruzamento potencial PIRAMIDE em registro de juízes. (app/config/crons.py:2201–2268, app/chamados/models.py:52–70, app/core/models.py:349, app/ponto/services/vinculo_na_lista.py:33)
- **1745 FOLGA-COM-MARCOS** — Arquivada FEITA em 18/12. Gerador retira marcos na folga. Em 24/10 havia 52 células/8 pessoas; os cinco furos tinham dono. Regra: `trabalha=False` → zero marcos. Sonda `folga_com_marcos()` de `escala.management.commands.celulas_contra_o_template`, filtrar cada célula por J. DNA passado exigiria `!`; resíduos de cadastro/batida seguem ao admin. (app/docs/BACKLOG.md:1745, app/ponto/management/commands/gerar_celulas.py:73–108, app/escala/management/commands/celulas_contra_o_template.py:43)
- **1747 INTERMITENTE** — Vivo. Exemplo sintético 10/12, E08 S12 E13 S17: retirar pausa do modelo troca quatro colunas históricas por duas; correto é conservar quatro. Sonda `D(c).filter(dna__tipo_ciclo='intermitente')`; chamar `montar_grade_prevista_periodo_por_turno` para cada dia com `CargaDaJanela`, comparar quantidade de marcos `·I` com e sem intervalo no objeto em memória. Histórico de k original [nao verificado]. Espera ESPELHO-VERDADE, guardada em 29/12 até nova palavra. **Você libera medir e corrigir a largura histórica antes da ESPELHO-VERDADE?** DNA/escala exigiriam `!`. (app/escala/utils.py:1410,1501–1550, app/ponto/management/commands/gerar_celulas.py:87, app/docs/BACKLOG.md:1747, app/docs/CORTES.md:3701)
- **1751 FERIADO-DOBRA** — No ar 24/10. Sete divergências, seis em 12/10; col439 era outra classe. A lavra guarda `folga_feriado_min` e testemunha lê `pago_do_dia`. Sonda, elegíveis do TXT, `dias_fora_do_dia_pago(c,m,a,*J(c))`, pares `colab,dia` retornados, estratificar por `P(c).filter(data=dia).first().detalhe`. Hora exata do caso [nao verificado]. Cruzaria motor novo em `app/ponto/calculador/regras.py:824`. (app/ponto/services/dia_pago.py:248,951, app/folha/porta_export.py:120, app/docs/BACKLOG.md:1751)
- **1753 BUG-117** — Absorvida pela PERGUNTA-RESPONDIDA-E-MARCO-ACESO. 51 perguntas em 24/10, todas do cartório; pk16429. Agora resposta materializada com fato concordante morre. Sonda `PerguntaDisputa.objects.filter(materializada_em__isnull=False,respondida_em__isnull=False,data_evento__isnull=False)`; selecionar J, `fato_do_marco_no_espelho(p) is True`, resposta concordante e `pergunta_viva(p,agora=agora)`. (app/chamados/juizes.py:1646–1675, app/chamados/models.py:3042, app/docs/BACKLOG.md:1753)
- **1755 O137(1)** — Cadeia 8932 ainda existe, sem chamador externo de produção encontrado. Os três testes permanecem. Sem dano atual provado, fecha entrada de produto; retirada integral fica como dívida L-111 do esmeril. Universo exposto, caso necessário: `{(c.pk,d) for c in U for d in datas_abonadas(c,c.empresa,m,a)}`. A limpeza depende de nova palavra se entrar pelo ESMERIL-V2. **Pode retirar a cadeia e seus três testes?** (app/folha/export.py:235–267, app/ponto/catalogo/ausencias.py:295, app/docs/LEIS.md:139, app/docs/CORTES.md:3751)
- **1756 O137(2)** — Arquivada FEITA. `_esta_exportada` delega ao K6. Exemplo: um TXT revogado sem substituto → falso, como manda a regra. Sonda `ExportacaoDominio.objects.filter(empresa_id=c.empresa_id,mes=m,ano=a).exists()` e `not competencia_entregue(c.empresa_id,m,a)`; contar pares de D para essa classe, confrontando `_esta_exportada(c.empresa,m,a,{})`. Cruzaria competência entregue e PIRAMIDE em `app/core/juizes.py:354`. (app/chamados/services/passivo_validado.py:132, app/folha/export.py:731, app/folha/models.py:106)
- **1760 FALTA ACIMA DO PREVISTO** — C5 arquivada SEM PROVA. Caso 17/10: 480 minutos de ausência sobre 240 previstos. A rota ainda pode lavrar os 480 cadastrados. Sonda `{(p.colaborador_id,p.data) for p in P(c) if 60*p.horas_falta>minutos_previstos_do_dia(c,p.data)}`; confrontar `minutos_de_falta_por_dia(c,*J(c),empresa=c.empresa)`. Cadastro divergente vai ao DP; erro estrutural depende de caso atual. (app/docs/BACKLOG.md:1949, app/folha/export.py:99,196, app/escala/utils.py:2428, app/ponto/services/dia_pago.py:292, app/docs/CORTES.md:1094)
- **1761 GEOFENCE** — Juiz migrado, vigia e evento do posto. Histórico 24/10: 66 vivos, 261 ocorrências, zero mudança; cinco dos 11 pings fora tinham accuracy>100. Exemplo sintético: distância 350m, raio 200m, accuracy 120m → sinal_ruim. Sonda `PingGeo.objects.filter(colaborador=c,timestamp__date__range=J(c),dentro_geofence=False,accuracy__gt=100)` e `classificar_posicao(p.distancia_metros,p.accuracy,raio_do_posto(c.posto))`; para chamados, `reavaliar_chamados_geofence(vivos,aplicar=False)` e respectivas Batida.pk das ocorrências. Cruzaria livro, ESMERIL e PIRAMIDE em `app/api/views.py`, `views_core.py`, `app/ponto/views.py`, `app/core/juizes.py`. (app/ponto/models.py:1046, app/ponto/services/geofence.py:95,417, app/ponto/signals.py:327, app/docs/CORTES.md:789)
- **1762 FOTO AUSENTE** — Autoridade declarada, suspensão levantada 27/10. Exemplo: APK às 08:00, sem foto às 09:00 ainda aguardando; após 90 minutos cabe cobrança. PWA no ato. Sonda `Batida.objects.filter(colaborador=c,timestamp__date__range=J(c),retratada_em__isnull=True,origem__in=ORIGENS_DE_APARELHO)`; aplicar `selfie_ausente` com canal, `FotoBatida.objects.filter(batida=b).exists() or bool(b.foto)` e minutos decorridos; conferir pergunta viva por `batida_origem`. Cruzaria APIs do livro/ESMERIL e PIRAMIDE. (app/ponto/registro_batida.py:110, app/api/views.py:475, app/api/views_core.py:453, app/ponto/models.py:27,1077, app/docs/CORTES.md:790)
- **1763 PILULAS** — Feita 24/10. Col29, 15/10: dois elementos fora → zero no selo. Ambos os grupos têm wrap. Sonda candidatos `contexto_calendario(c,{'modo':'competencia','mes':str(m),'ano':str(a)},agora=agora)['dias']`, selecionar `resolver_dia_oferecido` e `ticket_falta`, sem `resolver_f1a_impedimento`. Dano em pixels exige DOM, não consulta ao banco. Cruzaria aparência no template. (app/templates/colaboradores/partials/_calendario_grade.html:84,160, app/colaboradores/services/calendario.py:1014,1067, app/docs/BACKLOG.md:1763)
- **1766 O262** — Declaração 13/10; migração posterior da família completa, sem pendentes. Outubro 1.256 dias/47 pessoas; setembro 1.329/68, zero minutos diferentes na medida antiga. Sonda: para cada x em D, comparar `_esc_vigente_do_dia` com `vinculo_do_dia`, alimentados pelos mesmos `EscalaColaborador.objects.filter(colaborador=c)` e `{(c.pk,x.data):x}`. Geradora fora de vigência é cadastro. Cruzaria PIRAMIDE em `app/core/juizes.py`. (app/escala/utils.py:2367, app/escala/alimentacao.py:288, app/core/juizes.py:1344,1391)
- **1768 O263-FT** — Curada 13/10 e regra alterada em 26/10. Seis pessoas/2,45h em setembro. Teste 01/10, 06:30–12:00: 330 reais; atualmente, folga comum sem decisão = zero pago, 330 pendentes. Sonda `r=autoridade_do_periodo(c,*J(c)).resultado`; pares `(c.pk,x['dia'])` para `x in r.dias_sem_previsto_fora_da_janela`; conferir decisões em `DecisaoHE.objects.vigentes().filter(colaborador=c,data__range=J(c))`. Saída Gestão HE. Cruzaria O280 e exige `!` do v2. (app/ponto/tests/test_o263ft_folga_nao_tem_marco.py:68–92, app/ponto/models.py:1320, app/ponto/motor_calculo_v2.py:3186)
- **1771 O266(1)** — Juiz `vinculo_do_dia` no ar 26/10, corte posterior registra 38/38 alvos iguais e zero tomador externo. Sonda igual à O262. **(2)** `vinculo_cobre_a_data` unificou as cópias; comparar `_outro_vinculo_cobre(e,x.data)` com `any(vinculo_cobre_a_data(o,x.data) for o in EscalaColaborador.objects.filter(colaborador=c).exclude(pk=e.pk))`, para x em D e vínculos e da pessoa. Cadastro quando inválido. (app/docs/CORTES.md:791,794, app/escala/alimentacao.py:221,288, app/ponto/management/commands/gerar_celulas.py:281, app/escala/models.py:1130)
- **1772 O267** — Coluna já lê os dias da célula. Retrato mantém “Dias que seguram”; Folha nova usa “Dias” com explicação. 1.546 dias em outubro. Sonda `RetratoFolha.objects.filter(mes=m,ano=a)` e `{(l['colab'],d) for r in qs for l in linhas_do_retrato(r) for d in (l.get('datas') or [])}`. Motivos cadastrais sem datas permanecem sem dias. (app/templates/folha/_retrato_lista.html:31,66, app/templates/folha/_gestao_lista.html:25,42, app/folha/export.py:1427, app/folha/retrato_folha.py:1436)
- **1773 O268(1)** — Absorvida pelos juízes de instante QUATRO-PRAZOS. Teste ilustrativo, turno 31/12 19h–01/01 07h: 01h ainda aberto dentro do prazo; 07:05 vence N3. Sonda `TurnoMaterializado.objects.filter(colaborador=c,data_turno__range=J(c),aberto=True,entrada__isnull=False)` com `turno_aberto_ha`, `nivel_turno_aberto` e `lembrete_fim_turno`. (app/ponto/turnos.py:3673–3722, app/ponto/models.py:1254)
- **1773 O268(2)** — Prazo documental delega à autoridade da ausência. Sonda `Ausencia.objects.filter(colaborador=c,data__range=J(c),status='aguardando_documento',prazo_documento__isnull=False).exclude(tipo='ferias')`, selecionar `_acao_da_fila_de_documento(ausencia,hoje)=='vencidos'`. (app/ponto/services/ausencia.py:1452, app/ponto/models.py:792)
- **1773 O268(3)** — Detector delega teto por instante. Sonda em D, `detectar_ausencias.Command()._hora_de_cobrar(c,x.data,agora)`. Os quatro crons constam no papel prazo; nomes originais foram substituídos. Medida de dano atual [nao medido]. Cruzaria PIRAMIDE na declaração. (app/ponto/management/commands/detectar_ausencias.py:465, app/config/crons.py:2307–2323, app/docs/CORTES.md:792–793)
- **1777 O272** — No ar 14/10. Col889, 01/09, E15:09 S16:09 E23:00 S23:08, janela até 22h: 411−411=0 antes; 411−351=60 pela regra então vigente. Agora recorte centralizado; emendas posteriores da L-097 regem a cauda. Sonda no resultado de `autoridade_do_periodo`, períodos com `efetivo_saida>efetivo_entrada`, selecionar intervalos de `intervalos_do_motor` que ultrapassam as bordas efetivas. Cruzaria O280 e v2, exige `!`. (app/ponto/motor_calculo_v2.py:2270–2313, app/ponto/tests/test_o272_intra_fora_da_janela.py:81, app/docs/LEIS.md:117)
- **1781 O276** — A cura antiga entrou no pareador, mas o corte de 17/12 mudou a lei: previsto+4h vira aviso, 26h continua corte. O código ainda separa pelo primeiro teto. Exemplo sintético 10/12, escala 07–15h, E07 S00h: separa 17h porque excede 12h; deveria conservar o par válido e avisar. Em 14/10, oito dias/seis pessoas. Sonda `pares_separados_pelo_teto(turnos_do_colab(c,*J(c)))`, pares `(c.pk,x['data_turno'])`, minutos `vao_min,teto_min`. MOTOR encerrada sem pouso; DIA congelada em 29/12. Destino atual DP e bateria O280. **Você libera retomar o teto como aviso após a DIA congelada?** (app/ponto/turnos.py:190,1488–1519, app/docs/CORTES.md:1042,3701, app/docs/BACKLOG.md:2589)
- **1797 O288** — No ar 15/10. Emissor e comparador chamam `rubrica_atraso_parcial`. Cinco de 210 divergentes; col919, 0,32→3,77h de diferença. Sonda elegíveis do TXT, `divergencia(c,m,a,_coletar_dados_espelho_mes(c,m,a,agora=agora)['resumo'])`, selecionar chave `atraso_diurno`; dias expostos `P(c).filter(Q(horas_atraso__gt=0)|Q(horas_saida_antecipada__gt=0))`. A divergência medida é mensal, dia exato [nao verificado]. (app/folha/export.py:461,526, app/relatorios/cartao_pela_celula.py:270, app/relatorios/management/commands/cartao_x_txt_divergentes.py:50)
- **1798 O289** — No ar 16/10. Exceção agora devolve `([],motivo)`; carimbo conta. A impressão faltante também foi curada pela O290. Sonda elegíveis, `ls,nm=dias_fora_do_dia_pago(c,m,a,*J(c))`; contar `c.pk` por `nm`, dia da exceção [nao verificado]. Cruzaria motor novo em `app/ponto/calculador/nucleo.py`. (app/folha/porta_export.py:78–109,733,821, app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:309,355)

**Fecho**

| BACKLOG | Item | Saída | Motivo | Prova |
|---|---|---|---|---|
| 1704 | 1 | JA FAZ | Barra antes do filtro | app/templates/folha/retrato_folha.html:33 |
| 1704 | 2 | JA FAZ | Dono fixo, vocabulário atualizado | app/folha/retrato_folha.py:1053 |
| 1704 | 3 | JA FAZ | LED lê dono | app/folha/retrato_folha.py:585 |
| 1704 | 4 | JA FAZ | Abre competência corrente | app/folha/views_retrato.py:190 |
| 1718 | PDF | ESPERA PALAVRA | Hora da foto segue registrada para depois | app/docs/CORTES.md:4329 |
| 1720 | 1 | JA FAZ | Reenvio idempotente | app/api/views.py:1867 |
| 1720 | 2 | JA FAZ | Veto avisado e deduplicado | app/api/views.py:1934 |
| 1720 | 3 | JA FAZ | Selo existente | app/api/tests/test_bo_atestado_409_mudo.py:47 |
| 1743 | Triagem | JA FAZ | Varredura eliminada | app/config/crons.py:2201 |
| 1743 | Cadastro | LISTA AO DP | Vínculo divergente encaminhado | app/ponto/services/vinculo_na_lista.py:33 |
| 1745 | Marcos | JA FAZ | Folga nasce sem marcos | app/ponto/management/commands/gerar_celulas.py:87 |
| 1747 | Régua | ESPERA PALAVRA | Histórico depende do modelo vivo | app/escala/utils.py:1516 |
| 1751 | Feriado | JA FAZ | Testemunha lê valor composto | app/folha/porta_export.py:125 |
| 1753 | Pergunta | JA FAZ | Fato concordante encerra cobrança | app/chamados/juizes.py:1673 |
| 1755 | O137(1) | FECHAR | Sem dano; retirada órfã permanece registrada | app/folha/export.py:262 |
| 1756 | O137(2) | JA FAZ | K6 decide entrega | app/chamados/services/passivo_validado.py:132 |
| 1760 | Falta | FECHAR | C5 arquivada sem prova atual | app/docs/BACKLOG.md:1949 |
| 1761 | Geo | JA FAZ | Juiz único e evento | app/ponto/services/geofence.py:417 |
| 1762 | Foto | JA FAZ | Prazo do canal centralizado | app/ponto/registro_batida.py:110 |
| 1763 | Pílulas | JA FAZ | Ambas as fileiras quebram | app/templates/colaboradores/partials/_calendario_grade.html:160 |
| 1766 | O262 | JA FAZ | Família declarada sem pendentes | app/core/juizes.py:1391 |
| 1768 | FT | JA FAZ | Lei posterior rege autorização | app/ponto/tests/test_o263ft_folga_nao_tem_marco.py:81 |
| 1771 | 1 | JA FAZ | Juiz de vínculo declarado | app/docs/CORTES.md:791 |
| 1771 | 2 | JA FAZ | Cobertura unificada | app/docs/CORTES.md:794 |
| 1772 | Dias | JA FAZ | Lê datas publicadas | app/folha/retrato_folha.py:1436 |
| 1773 | 1 | JA FAZ | Prazo do turno centralizado | app/ponto/turnos.py:3673 |
| 1773 | 2 | JA FAZ | Prazo documental centralizado | app/ponto/services/ausencia.py:1452 |
| 1773 | 3 | JA FAZ | Detector delega prazo | app/config/crons.py:2307 |
| 1777 | Intra | JA FAZ | Intervalo recortado na origem | app/ponto/motor_calculo_v2.py:2270 |
| 1781 | Par | ESPERA PALAVRA | Lei alterada, obra dona congelada | app/docs/CORTES.md:3701 |
| 1797 | 8069 | JA FAZ | Composição única da rubrica | app/relatorios/cartao_pela_celula.py:270 |
| 1798 | Medição | JA FAZ | Motivos contados e impressos | app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:355 |

**Nenhuma obra independente abre.** Falta medida atual para os defeitos remanescentes e há cortes de espera vigentes. Portanto, nenhum pedido de construtor nesta entrada. (CLAUDE.md:255–283, app/docs/CORTES.md:3701,4329)

## 01/01 15:45 · sessao db6310bbed24 · - · - · origem=Ronald (tmux)

- **O252(1):** permanece divergência de regra no botão, que lê apenas `travas_aprovacao`, sem exigir `status='entra'`. Histórico de 993 abertos, 313 passa×fora; 12/01 [nao medido]. Fatia da obra que guarda `ponto/views.py`. `app/ponto/views.py:1324-1341,1389`, `app/docs/PROMPTS.md:1169`, `app/docs/RELATO-ARQUIVO.md:958-962`.
- **O252(2):** JA FAZ. Carimbo considera quem entra, desconsiderando conta vazia, mantendo turno aberto como veto. 157/202 carimbados em 12/10. `app/folha/views.py:269-301`, `app/docs/CORTES.md:755,757`.
- **O257 e K6:** JA FAZ. Autoridades de TXT vigente e lavra por holerite separadas, conforme cortes de 23–24/10. `app/folha/export.py:731,772`, `app/core/juizes.py:354,364`, `app/docs/CORTES.md:782-783`.
- **O259:** JA FAZ. Par registrado no motor; vigia da pausa com autoridade compartilhada. Consulta `censo(empresas=[e],competencias=[(m,a)])`. `app/core/juizes.py:1227,1279`, `app/folha/services/vigia_pausa.py:103-145`, `app/docs/LEIS.md:83,141`.
- **O260:** JA FAZ. Ambas as saídas devolvem tupla vazia quando `com_dias=True`. `app/folha/export.py:1454-1461,1510-1523`.
- **BUG-LINHA-X-BADGE:** JA FAZ. Lavra carimba régua, vigia confronta soma e badge. Consulta `medir(e,m,a)['linha_x_badge_divergentes']`. `app/ponto/services/dia_pago.py:357-375`, `app/folha/porta_export.py:260-281,511-518,744-746`.
- **BO-B:** causas autorizadas curadas; resíduos pertencem a DIA-DA-BATIDA-JUIZ-UNICO/O280. Após apply histórico, 700 dias/173 pessoas ainda divergiam. Teste noturno fixa 360 motor/300 juiz/660 regra; execução atual [nao verificado]. `app/docs/RELATO-ARQUIVO.md:51004-51007`, `app/ponto/tests/test_bob_dia_pago_se_contradiz.py:166-191`.
- **1726(3):** O121 fatia 1 no ar; demais encerradas. Guarda do ato humano distingue entrega, holerite e tranca. `app/docs/BACKLOG.md:1419-1421`, `app/docs/CORTES.md:1225-1240`, `app/ponto/services/fechamento.py:2048-2100`.

Nenhuma consulta a produção, execução de teste ou alteração de arquivo. [nao verificado]

## 01/01 15:45 · sessao 1c325028385d · - · - · origem=Ronald (tmux)

- **1714 — JA FAZ / LISTA AO DP.** A porta de vínculo rege e relavra feriados em competência aberta, com trilha. Alteração cadastral exige `!`. Medida de 12/10: 11 colaboradores. Atual [nao medido]. `app/colaboradores/services/vinculo.py:977-1032`; `app/chamados/services/feriado_reavaliar.py:15-39`.
- **1726 (1–2) — JA FAZ.** Ambos os juízes registrados, contrato verde desde 26/10. Migração E1 alterou previsto de 809 dias/44 colaboradores, sem alterar totais. E2 delega à autoridade única. `app/core/juizes.py:1345-1393`; `app/core/contratos_estruturais.py:449-484`. Permanece a ressalva de sobreposição sem geradora, caso real atual [nao verificado]. A lista de cadastro já existe. `app/escala/services/vinculos_inconsistentes.py:16-39`.
- **1726 (4) — JA FAZ.** C7 arquivada como feita, escritor único com teste e idempotência. `app/docs/BACKLOG.md:1715`; `app/core/contratos_estruturais.py:501-518`.
- **1726 (5), 1731 — JA FAZ.** Vigias de pareador e ausência implementados. Exata sonda de divergências: `ponto.services.vigia_pareador_celula.censo(mes,ano,empresas)['casos']` e `ponto.services.vigia_ausencia_veredito.censo(empresas)['casos']`. `app/ponto/services/vigia_pareador_celula.py:42-115`; `app/ponto/services/vigia_ausencia_veredito.py:30-60`. Ausência aprovada integral, incluindo falta, evita `nunca_bateu`. `app/ponto/services/cartorio.py:1480,1537-1540`; L-039 `app/docs/LEIS.md:89`.
- **1727 — JA FAZ.** Cadastro sem vínculo tem precedência sobre paridade. `app/ponto/supra_juiz.py:195-253`; `app/ponto/management/commands/e6_oraculo.py:92-105`.
- **1728 — JA FAZ.** As duas grades delegam à juíza. `app/escala/utils.py:1083-1084,1447-1448`.
- **1736 — LISTA AO DP.** Folga indefinida precede paridade, dono CADASTRO. 183 dias/44 colaboradores em 24/10. `app/ponto/management/commands/e6_oraculo.py:77-105`; `app/escala/models.py:1524-1536`; `app/docs/BACKLOG.md:1736`.
- **1744 — FECHAR.** Os 25 dias sem veredito e 14 pós-demissão eram fixtures; frota real medida em zero em 24/10. `app/docs/PROMPTS.md:1432`. Sonda futura por `CelulaDia.objects.filter(veredito__isnull=True)` e `dia_encerrado(c.colaborador,c.data)`, recortada pelas competências e excluindo empresa 1. `app/escala/models.py:2065-2073`; `app/ponto/turnos.py:2135-2180`.

Em todos, a incidência em dezembro/janeiro permanece [nao medido]. Não executei consultas de produção, testes ou alterações. [nao verificado]

## 01/01 15:45 · sessao 37cc7e0b7201 · - · - · origem=Ronald (tmux)

- 1747 INTERMITENTE-K — **ESPERA PALAVRA**. A régua lê o modelo vivo e altera a largura de dias passados. Medição histórica pendente. A ESPELHO-VERDADE está sem vez. `app/escala/utils.py:1501-1516`, `app/docs/CORTES.md:3701`.
- 1766 O262 — **JA FAZ**. A família escala possui os juízes declarados e não possui pendentes. `app/core/juizes.py:1344-1356,1391`.
- 1768 O263-FT — **JA FAZ**, com regra posterior. Em 01/10, 06:30–12:00, são 330 minutos reais. Sem autorização, zero pago e 330 pendentes pela decisão de 26/10. `app/ponto/tests/test_o263ft_folga_nao_tem_marco.py:81-92`.
- 1771 O266(1)(2) — **JA FAZ**. Ambos os juízes possuem consumidores migrados. `app/docs/CORTES.md:791,794`.
- 1773 O268(1)(2)(3) — **JA FAZ**, absorvida pelas autoridades efetivamente declaradas e pelos quatro crons que delegam aos juízes. `app/config/crons.py:2307-2323`.
- 1777 O272 — **JA FAZ**. Recorta o intervalo antes do carimbo. Caso col889: 411−351=60 minutos. `app/ponto/motor_calculo_v2.py:2270-2313`.
- 1781 O276 — **ESPERA PALAVRA**. O corte posterior manda usar previsto+4h como aviso. O pareador ainda separa. MOTOR encerrada, DIA congelada, casos destinados à lista do DP e bateria O280. `app/ponto/turnos.py:1488-1519`, `app/docs/CORTES.md:1042,1136-1140,3701`.

Sondas, campos dos modelos e evidências complementares encaminhados ao agente principal. Nenhuma medida nova de produção foi executada. Dezembro e janeiro [nao verificado].

## 01/01 15:45 · sessao 3ba439c7590e · - · - · origem=Ronald (tmux)

| BACKLOG | Saída | Evidência |
|---|---|---|
| 1745 | JA FAZ | Gerador somente escreve marcos quando trabalha=True. Quatro resíduos corrigidos em 24/10; cinco furos seguem para BATIDA/CADASTRO. `ponto/management/commands/gerar_celulas.py:73-108`, `RELATO-ARQUIVO.md:50591-50603`. |
| 1751 | JA FAZ | Folga-feriado compõe o pago. Em 12/10, col43 passou de zero para 3,94h. `ponto/services/dia_pago.py:248-261,951-992`. |
| 1753 | JA FAZ | Absorvida pela regra da pergunta respondida. No ar 25/10, 670→654 vivas na sombra. `BACKLOG.md:1902`, `chamados/juizes.py:1646-1675`. |
| 1755 | FATIA DE ESMERIL-V2 | Cadeia 8932 continua inteira, sem consumidor externo de produção. Retirada já autorizada em outubro, mas esmeril atualmente sujeito a palavra para novas fatias. `folha/export.py:235-267`, `LEIS.md:139`, `RELATO-ARQUIVO.md:49553`, `CORTES.md:3751`. |
| 1756 | JA FAZ | Cache delega ao K6. TXT revogado sem substituto responde falso. `chamados/services/passivo_validado.py:132-145`, `folha/export.py:731-769`. |
| 1760 | FECHAR | C5 fechada sem prova atual. Ainda possível cadastro de ausência 480min sobre dia previsto 240min. `BACKLOG.md:1949`, `folha/export.py:99-127,196-215`, `ponto/services/dia_pago.py:292-295`. |
| 1762 | JA FAZ | `selfie_ausente` centraliza as três portas. PWA imediatamente, APK após 90min. `ponto/registro_batida.py:102-122`, `api/views.py:475`, `api/views_core.py:453`, `core/juizes.py:1234`. |
| 1797 | JA FAZ | Comparador e emissor compõem 8069 pelo mesmo leitor. Col919 0,32→3,77h em 15/10. `folha/export.py:461-478,526`, `relatorios/cartao_pela_celula.py:270-274`. |
| 1798 | JA FAZ | Exceção produz motivo explícito preservado no carimbo. `folha/porta_export.py:78-109,733,821`. |

Sondas e referências complementares encaminhadas ao agente principal. Incidência em dezembro/janeiro [nao verificado]. Nenhuma execução de sonda ou alteração de arquivo.

## 01/01 15:45 · sessao aca8087170b4 · - · - · origem=Ronald (tmux)

- **O258, itens 1–3 — JA FAZ.** Juízes registrados e consumidores migrados. As duas listas de pendências estão vazias e a célula verde. `app/core/juizes.py:247,256,497`, `app/config/crons.py:2201-2266`, `app/core/contratos_estruturais.py:265-276`.
- **O261 — JA FAZ.** Fechada em 24/10 com contador zero e 3.006 lâmpadas. O vigia atual verifica também a existência de porta alcançável. `app/docs/BACKLOG.md:1713`, `app/chamados/services/vigia_fio.py:296-475,524-714`. Residual atual independentemente comprovado [nao verificado].
- **VARREDURA, grupos A–D — JA FAZ.** A lista foi esvaziada. Eventos, vigias e autoridades de prazo têm destinos declarados. D+7 permanece prazo gravado por ausência e encaminha vencimento ao DP. `app/config/crons.py:2201-2331`, `app/ponto/services/ausencia.py:1452-1473`. Dano por falta de prazo configurável [nao verificado].
- **VIVA-DELEGA — JA FAZ.** A propriedade delega ao juiz. A consulta SQL é pré-filtro abrangente. `app/chamados/models.py:4266-4328`, `app/chamados/juizes.py:963-998`.

Sondas exatas e exemplos históricos encaminhados ao agente principal. Nenhuma execução em produção, suíte ou edição de arquivo. [nao verificado]

## 01/01 15:45 · sessao c8f422c68e29 · - · - · origem=Ronald (tmux)

- O253 (1–4) JA FAZ, absorvida pela O256, com vocabulário posterior LU-05. `app/docs/PROMPTS.md:1172`, `app/templates/folha/retrato_folha.html:33`, `app/folha/retrato_folha.py:585,734,1053`, `app/folha/views_retrato.py:190`, `app/docs/CORTES.md:903`.
- RETRATO-PDF-HORA ainda apresenta a hora de emissão sem identificar a hora da foto. Registro mantido em 30/12, sem prazo de liberação indicado. `app/folha/views_retrato.py:214,515`, `app/relatorios/pdf_base.py:74,145`, `app/docs/CORTES.md:2793,2863,4329`. ESPERA PALAVRA pela nota de registro de 27/11 (`app/docs/PROMPTS.md:3165`). Em 19/12 houve registro histórico de zero acessos ao PDF (`app/docs/RELATO.md:6999`).
- BO-ATESTADO (1–3) JA FAZ no servidor. `app/api/views.py:1840,1867,1914,1934`, `app/ponto/services/ausencia.py:542`, `app/api/tests/test_bo_atestado_409_mudo.py:47`. Release nativo, recontagem e caso real posterior [nao verificado].
- VARREDURA-TRIAGEM JA FAZ. A tupla de juízes por varredura está vazia. `app/config/crons.py:2201–2268`. Vínculo e termômetro encaminham cadastro à lista C8/C7. `app/ponto/services/vinculo_na_lista.py:3`, `app/escala/management/commands/termometro_regua.py:5,60`.
- GEOFENCE JA FAZ. Juiz único, evento do posto e vigia. `app/docs/CORTES.md:789`, `app/ponto/services/geofence.py:95,417`, `app/ponto/signals.py:327`, `app/ponto/management/commands/reconciliar_geofence.py:22`. Os três pings delegam em `app/ponto/views.py:3236`, `app/api/views.py:2367`, `app/api/views_core.py:936`.
- UI-PILULAS JA FAZ, ambas as fileiras com quebra. `app/templates/colaboradores/partials/_calendario_grade.html:84,160`, `app/colaboradores/tests/test_ui_pilulas_quebram_linha.py:76`.
- O267 JA FAZ. Coluna original com rótulo literal, nova Folha abrevia para Dias e explicita significado no tooltip. `app/templates/folha/_retrato_lista.html:31,66`, `app/templates/folha/_gestao_lista.html:25,42`. Fonte `app/folha/export.py:1427`, `app/folha/fora_da_folha.py:121`.

Todas as consultas e as limitações dos dados de dezembro e janeiro foram encaminhadas ao agente principal. Nenhuma consulta executada em produção.

## 01/01 15:43 · sessao 1a63bc2e024d · AEJ-GERADOR · leitura · origem=Code

RESUMO: mesma classe sim | seguram B1a,B2,B3 | fila B1b | continuar | produto 195 de 200 | teste 306 de 320 | proximo: última volta com vermelhos discriminantes | onde: app/ponto/views.py:275

### 1. Mesma classe dos bloqueios anteriores?

- **B1a — Sim.** Antes: “Confirmar o mesmo pedido em duas abas, sucessivamente”. Agora: “o mesmo pedido abre outra linha”. A diferença está no vencimento da proteção. x_2_leitura_anterior.md:7, x_1_leitura_agora.md:5.
- **B1b — Sim, quanto à classe alegada.** Confirmação duplicada depois de perder a sessão. A possibilidade de chegar à função ainda precisa ser demonstrada. x_1_leitura_agora.md:7.
- **B2 — Sim.** Antes: “Batida que pode mudar”. Agora: “A hora da batida mudou”. A primeira cura deslocou o instante da captura. x_2_leitura_anterior.md:11, x_1_leitura_agora.md:9.
- **B3 — Sim.** Mesma classe de duplicidade do livro, por outra causa. x_2_leitura_anterior.md:7, x_1_leitura_agora.md:12.

### 2. Impacto e classificação

**B1a — SEGURA pela dúvida.** Um colaborador pode reenviar a confirmação da mesma pergunta, mantendo a sessão. O formulário contém `confirmar=sim`, sem identificador próprio do pedido. app/templates/ponto/triagem/turno_confirmar.html:8-17.

Um segundo gesto independente merece outra linha, inclusive quando recebe `ja_registrada`. Isso já está provado nas APIs. O reenvio da confirmação original está sujeito à exceção expressa do aval. O relógio sozinho não distingue os dois casos. x_3_aval.txt:6, app/ponto/tests/test_livro_da_marcacao.py:101-111.

Na fresta apontada, nenhuma chegada desaparece. A dúvida é se a segunda linha corresponde ao pedido original. Pessoas afetadas e frequência em produção [nao verificado].

**B1b — FILA, parte 3.** O formulário antigo conserva seu CSRF. Login e logout passam pelas funções do Django, e o middleware CSRF precede a visão. app/core/views.py:63,90, app/config/settings/base.py:59, app/templates/ponto/triagem/turno_confirmar.html:9.

Aceita a rotação de CSRF informada na pergunta, o formulário antigo será recusado. Produtor normal de uma confirmação antiga com token novo [nao verificado].

**B2 — SEGURA.** Qualquer colaborador que bata pelo navegador com selfie ou sincronize uma fila pelo celular atravessa os pontos cuja ordem temporal mudou. app/templates/ponto/bater_ponto_v2.html:386-399, app/static/pwa.js:153-175. Quantos tiveram efetivamente a hora alterada [nao verificado].

**B3 — SEGURA pela dúvida.** O PWA offline produz ISO e envia multipart. O formulário online não contém esse campo. Logo, esses produtores conhecidos não geram o zero numérico. app/static/pwa.js:115,163, app/templates/ponto/bater_ponto_v2.html:104-109.

O código do APK está ausente desta cópia, conforme registrado em app/api/hora_do_aparelho.py:3-4. A ausência de produtor nas três portas, portanto, permanece [nao verificado].

A trilha também não resolve a dúvida. `0` numérico é tratado como ausência, sem aviso. `"0"` é interpretado como epoch e descartado por antiguidade. app/api/hora_do_aparelho.py:107-113,135-153,211-220.

**Medida geral.** Os anexos trazem resultados de ensaio, sem censo real dos quatro casos. Colaboradores, dias e minutos por competência [nao verificado]. A regra dos dez colaboradores respeita os bloqueios vigentes e a dúvida bloqueia. CLAUDE.md:169-172,250-270.

### 3. Trocas mínimas e vermelhos

- **B1a.** Simplificar a condição de entrada em `views.py:274-277` e estabelecer `confirmacao_ate = agora.timestamp() + 300` em `triagem_batida.py:645`, quando existir confirmação pendente. Fecha especificamente a fresta relatada. RED pelo navegador com relógio avançando durante a primeira confirmação e reenvio imediatamente antes de completar cinco minutos da batida.
- **B3.** Em `livro_marcacao.py:33`, substituir `hora_lida(cru)` por `hora_lida(str(cru if cru is not None else ''))`. RED nas APIs enviando `0` e `"0"` para a mesma pessoa e tipo, exigindo uma linha. A leitura usada pela batida permanece no ponto original. app/api/views_core.py:518-520.
- **B2.** A troca ensaiada pode ser enxugada. No auxiliar, retornar `(exc, None)` na falha de leitura e `(None, agora)` após registrar o toque, capturando `agora` imediatamente antes do registro. app/ponto/livro_marcacao.py:40-46. Essa troca fecha a antecipação provocada pela leitura do corpo.

Conta manual projetada para essas trocas, incluindo os vermelhos de B1a e B3, com a simplificação de B2: **196/200 de produto e 317/320 de teste**. Aplicação e execução [nao verificado]. A cura integral de B2 permanece pendente. [nao verificado]

### 4. Conferência de x_5

| Caso | Resultado pela leitura |
|---|---|
| Corpo lento | Corrige a antecipação da captura durante a leitura. app/ponto/livro_marcacao.py:40-46 |
| Corpo ilegível | Preserva a relançada posterior e a recusa de cadastro. app/api/views_core.py:414-431 |
| Foto grande | A captura passa a ocorrer depois da leitura dos dados. Igualdade integral do tratamento da foto [nao verificado]. |
| Cadastro recusado | Mantém a prioridade das três recusas sobre o erro de leitura. app/api/views_core.py:414-431 |
| Fila do celular | Conserva a hora original enviada. Continua sensível às bordas de futuro e 48 horas. app/static/pwa.js:163, app/api/hora_do_aparelho.py:141-153 |
| Paridade | As duas alterações nas cascas são estruturalmente iguais. app/api/tests/test_contract_paridade_kernels.py:25-37 |
| Relógio simulado | O teste ensaiado cobre a demora do corpo e do livro. As verificações intermediárias continuam descobertas. x_5_troca_ensaiada.patch (anexo). | [nao verificado]

**Há um restante de B2.** A BASE capturava a hora depois das verificações de cadastro, afastamento, assinatura e liveness. X_5 ainda a captura antes delas. RED adicional: atrasar a verificação de assinatura e exigir a hora que a BASE produziria. app/api/views_core.py:423-509.

**No navegador, existe risco real de deslocamento.** O INSERT precede tanto o relógio da triagem quanto o relógio que determina a hora e a janela de repetição da batida. A duração efetiva e o custo de 20 ms estão [nao verificado]. app/ponto/views.py:277-289, app/ponto/services/triagem_batida.py:128,645,686,721.

Uma troca literal que feche integralmente esse restante de B2 dentro do teto [nao verificado]. A igualdade em todas as portas ainda carece de prova.

### 5. Decisão

**DECIDIDO PELA LEI CLAUDE.md:167-172,279-281 — continuar | contestável.**

Usar a última volta para as correções pequenas e os vermelhos que exercitem as portas reais. Com x_5 sozinho, a próxima leitura teria fundamento para segurar novamente B2. Se a última volta não fechar os bloqueios dentro do teto, guardar com AVISO, conforme x_3_aval.txt:15.

Perguntas de lei: **zero**. CLAUDE.md:234-240.

## 01/01 15:41 · sessao eb788a6bf5a3 · ENTRADA-LOTE39-0101 · leitura · origem=Code

RESUMO: achado | proximo: nenhuma confirmada | onde: [nao verificado]

A classificação precisa de conferência na cópia do código. O anexo contém registros históricos, mas a execução atual e os modelos necessários às sondas de dezembro e janeiro permanecem [nao verificado].

## 01/01 15:41 · sessao 9d6810c0d0e6 · ENTRADA-LOTE37-0101 · leitura · origem=Code

RESUMO: achado | proximo: nenhuma | onde: app/ponto/services/cartorio.py:1654

**ENTRADA-LOTE37-0101 — 01/01/2027**

O194 ainda apresenta defeito de código. A O280 absorve parte das dívidas de cálculo e a DIA está congelada desde 29/12, esperando palavra do Ronald. Nenhum item reúne condições para abrir obra independente. `app/docs/BACKLOG.md:1785,1951`; `app/docs/CORTES.md:3691-3701,3750`.

O arquivo físico `x_1_linhas.md` e os metadados Git estão indisponíveis. Usei a raspagem fornecida e os arquivos da cópia. Hash efetivo e incidência atual em produção [nao verificado].

**Régua comum das sondas, todas somente leitura**

- Para cada `(m,a)` em `[(12,2026),(1,2027)]`, percorrer `universo_da_competencia(m,a)`. Para cada colaborador `c`, usar `i,f=janela_fechamento(m,a,c.empresa)`. Separar as empresas por `marcos_da_competencia(c.empresa_id,m,a)`, identificando exportação, tranca e pagamento. `app/ponto/services/fechamento.py:511-573,1910-1940`; `app/ponto/janelas.py:66`.
- `C={x.data:x for x in CelulaDia.objects.filter(colaborador=c,data__range=(i,f))}`. `L={x.data:x for x in DiaPago.objects.filter(colaborador=c,mes=m,ano=a,tipo='dia',versao='motor')}`. Campos conferidos em `app/escala/models.py:1978-2000,2069-2077`; `app/ponto/models.py:320-357`.
- `T=turnos_do_colab(c,i,f,ate=agora)`. `R=autoridade_do_periodo(c,i,f,competencia=(a,m)).resultado`. `P=R.periodos+R.periodos_ft`. `D(p)=R.dia_da_jornada.get(id(p))`. `app/ponto/turnos.py:1993`; `app/ponto/services/espelho.py:1057,1258`; `app/ponto/motor_calculo_v2.py:306-325`.
- Cada predicado abaixo produz um conjunto `S={(c.pk,d)}` restrito à janela e aos dias até hoje. Contagem de pessoas `len({pk for pk,d in S})`, contagem de dias-pessoa `len(S)`. Dia indeterminado fica em contador próprio. L-003, L-025, L-026, `app/docs/LEIS.md:61,76-77`.
- Valores atuais dessas sondas nas duas competências [nao medido]. Os exemplos históricos abaixo vêm da raspagem, dos registros ou dos selos identificados.

**Leitura dos itens**

- **O62 — 1563.** Curada em 23/11. RED de 30/08, 10:01–18:19, cadastro de 70 min sem marcos, antes 0, correto 70. Col87 tinha 17/20 dias em 26/09. Sonda: para `x` em `C.values()` com DNA `intervalo_livre=True`, comparar `periodos_do_dia(x,x.escala_geradora.tipo_escala)['intervalo']['minutos']` com `intervalo_cadastrado(x.escala_geradora.tipo_escala,dia=x.data)[0]`, excluindo fonte `batido`. Resíduo do DNA sem modo no v3 pertence à O280. Teto próprio 0. `app/ponto/juiz_batida.py:408-426`; `app/ponto/tests/test_o62_pausa_sem_marco_no_dia.py:59-89`; `app/docs/BACKLOG.md:3597`.
- **O63(a,b) — 1564.** Curadas. Em 26/09, 8 pessoas, até 134,71 h, col203 84,65→0 h. O ensaio ainda tem tmpfs, porém a decisão financeira hoje pergunta pela escala e pelas assinaturas da competência. Sonda para ambos: `S={(x.colaborador_id,x.data) for x in L.values() if x.horas_folga_trabalhada>0 and not escala_certa_no_dia(x.colaborador_id,x.data,cache)}`. Mede o dano financeiro, não a antiga falha de infraestrutura. Horários individuais [nao verificado]. O280 cruza `calculador/regras.py`, teto 0. `bin/simular_folha.sh:54`; `app/escala/services/escala_certa.py:20-49`; `app/ponto/services/fechamento.py:1240-1266`.
- **O65 — 1566.** Fechada. Col736, 11/09, 08:47–16:23, antes dois abertos, correto turno fechado de 420 min. Sonda: dias com `periodos_do_dia` apresentando entrada, saída e algum `papeis[*]['tipo_divergente']`, mas `T` apresenta somente turnos abertos nesse dia. Conferir recusa da ata. Saldo geral da L-087 pertence à DIA/O280. Teto 0. `app/ponto/turnos.py:1356-1362,2039-2040`; `app/docs/LEIS.md:184`.
- **O69 — 1575.** Dinheiro e espelho curados. Col277 257h04→149h45, aplicação registrada de 654,74 h em setembro. Sonda: comparar `C[d].escala_geradora_id` com `escala_vigente(c,d).pk` nos dias com célula geradora. Conferir períodos pagos pela data `D(p)`. Horários dos nove casos [nao verificado]. O280 recebe cadastro por dia. Teto 0. `app/escala/alimentacao.py:248-308`; `app/ponto/services/fechamento.py:233-335`; `app/ponto/services/espelho.py:284`; `app/relatorios/pdf_espelho.py:249`.
- **O69 A1.** Crédito duplicado entre fatias. Em 17/12, zero casos nas 303 sobreposições com célula. Sonda: agrupar períodos fechados de `P` por `(D(p),p.entrada,p.saida)` e selecionar contagem maior que 1, verificando vigências sobrepostas com `vinculo_cobre_a_data`. Corte registra sem construtor até caso medido. Teto 0. `app/docs/CORTES.md:1037`; `app/ponto/services/fechamento.py:167-185`; `app/escala/alimentacao.py:221-247`.
- **O71(a,c) — 1577.** Contador e DIFF já existem. Setembro mediu 158 dias/56 pessoas, dois ingressos no TXT, nenhuma saída. O ensaio integral usa escrita revertida. Consulta parcial permitida: `julgar_colab(c,list(C.values()),hoje=hoje,agora=agora,apply_=False,emissor=Command(),out=contadores(),forcar=True)` capturando em memória o retorno de `veredito_que_a_lavra_escreve` e contando quando retorna veredito diferente de `x.veredito`. Para export, comparar a foto de `classificar_export(c.empresa,m,a)`. DIFF integral dos dois estados em produção somente leitura [nao verificado]. `app/docs/TICKETS.md:599`; `app/ponto/management/commands/celula_veredito_velho.py:41-69,157-194`; `app/ponto/services/cartorio.py:1513-1540,1808-1815`.
- **O71(b,d).** A condição original de aplicação parou: −6,33 h fora dos alvos. A 09 está guardada e o comando atual recusa aplicá-la. Dia e horário dos deltas [nao verificado]. Saída pela pauta DP e eventual ato excepcional com `!`. Cruzamento cartório/export/DIA. Teto 0 até decisão. Ronald autoriza excepcionalmente rejulgar a 09, com DIFF e trilha? `app/docs/PENDENTES_RONALD.json:445-453`; `app/ponto/management/commands/celula_veredito_velho.py:63-69`; `CLAUDE.md:191-195`.
- **O72 — 1578.** Curada. Col704, marco 23:00, saída 00:10, antes 1.370 min de antecipação, correto zero de antecipação e saída 70 min depois do marco. Data exata [nao verificado]. Sonda: períodos fechados com `hi,hf,*_=escala_vigente(c,D(p)).marcos_do_dia(D(p))`, `not turno_cruza_meia_noite(hi,hf)`, `localizar(p.saida).date()>D(p)` e `p.minutos_saida_antecipada>0`. Teto 0, família absorvida pela O280. `app/ponto/motor_calculo_v2.py:2614-2639`.
- **O73 — 1579.** Curada no v2 e contemplada na fatia 5 da O280, no ar em 31/12. RED 01/09: 15:56–17:24, 18:27–23:55, antes 147 min de atraso e 396 de antecipação indevidos nas pontas internas, correto zero nessas pontas. Em setembro 3/9 pessoas afetadas, 44,42/0,98/0,19 h, dano gravado zero. Sonda: agrupar `P` por `D(p)` em dias com `hii=hfi=None`, dois ou mais blocos ordenados; contar atraso nos blocos posteriores ao primeiro ou antecipação nos anteriores ao último. R1 do intervalo também registrava 126 dias/500,7 h em outubro, baldes P e A com curas próprias. Teto 0. `app/ponto/motor_calculo_v2.py:3154-3183`; `app/ponto/calculador/pontualidade.py:47-50`; `app/docs/BACKLOG.md:1579,1785`.
- **O76 — 1582.** Curada na origem histórica. Col382, plantão de 20/09 às 23:50, entrou 21/09 às 00:00, antes falta e DSR perdido, correto dia 20 com 389 min. Sonda: `t` fechado de `T` com `data_local(t.entrada.timestamp)>t.data_turno`; erro quando período correspondente em `P` tem `D(p)!=t.data_turno`. Contar falta de período separadamente. Migração integral do motor é O280. Teto 0. `app/ponto/motor_calculo_v2.py:2772-2774,2835`; `app/docs/RELATO-ARQUIVO.md:6997`; `app/docs/CORTES.md:3750`.
- **O77 — 1583.** Selo existe. RED 10/09, 14:53–22:59 contra horário distante, correto zero de desconto e acusação CXR. Controle de 12:10 contra 08:00, com pausa declarada, cobra 250 min. Medida histórica L-084: 46 pessoas/110 dias. Sonda: selecionar registros de `R.dias_cadastro_x_realidade` com ambos `abs(delta_entrada_min)>180` e `abs(delta_saida_min)>180`, conferir atraso/antecipação positiva no par correspondente em `P`. Teto 0, O280 pontualidade. `app/ponto/tests/test_s5b_regra_pontualidade.py:74-136`; `app/docs/LEIS.md:118`.
- **O78 — 1584.** Selo existe, mas a formulação original da regra foi alterada. Col491, 07/09 22:50–06:50 e 08/09 22:51–06:50, 7,01 e 6,98 h de dobra são cabíveis quando o ciclo prevê dobra. Sonda: `cadastro_dos_dias([c],i,f)`, cruzar feriado e `cct.feriado_em_dobra=False` com `p.minutos_extra_100_feriado>0` em `D(p)`. Controle de dobra positiva quando devida. Teto 0, O280 HE. `app/ponto/calculador/regras.py:333-383`; `app/docs/LEIS.md:120`; `app/ponto/tests/test_selo_l086_feriado_previsto_nao_dobra.py:47-94`.
- **O87 — 1588.** Guarda já existe. Col206, turno 07:30–11:00, pausa 12:00–13:00, antes par impossível 14:00→10:58 e 64,55 h afetadas. Hoje cadastro recusa. Em 27/09 eram 7/338 templates, dez vínculos, um ativo. Sonda de passivo: para cada `x` de `C`, ler `x.dna['marcos']`, converter horas em minutos relativos a `hi` módulo 1440 e selecionar `not 0<rel(hii)<rel(hfi)<=(rel(hf) or 1440)`. Conferir template atual com `_validar_intervalo_dentro_do_turno()`. Validação teto 0, correção dos dados exige `!`. `app/escala/models.py:684-728`; `app/docs/LEIS.md:67`.
- **O88 — 1587.** Absorvida por ATA-X-TURNO e ESCALA-NAO-DESCREVE. Col599, setembro, 11:26–18:02 e 19:05–23:32, antes aberto, fato de dois pares somando 663 min antes das regras financeiras. O problema de cadastro segue ao DP. Sonda: `x.ata['n_orfas']>0 and x.ata['n_missing']>0` e turno aberto em `T` no dia. Conferir pares pelas marcas apuráveis e `dia_das_batidas`. Universo histórico 476 dias/118 pessoas com órfã e apagado. Teto 0. `app/ponto/turnos.py:1802-1833,3126,3170`; `app/docs/BACKLOG.md:1919,2932`; `app/docs/CORTES.md:3696-3698`.
- **O89 — 1597.** Curada com aval. Col375, 22/08 07:00–11:00, antes 4 h na primeira passada e zero na segunda, correto 4 h nas duas. Em 27/09, zero mutações em 77 objetos e DIFF zero em 607 pessoas. Sonda: instrumentar em memória `calcular_mes` durante `autoridade_do_periodo`, comparar atributos de cada `Batida` antes/depois, excluindo `_state`. Chave do dia por `dia_das_batidas`. O280 também trabalha com cópias. Teto 0. `app/ponto/motor_calculo_v2.py:2660-2693`; `app/ponto/tests/test_o89_motor_nao_escreve_na_batida.py:84-131`; `app/ponto/calculador/dia_e_pares.py:17-39`.
- **O93 — 1593.** Curada com aval posterior. Col616, 14/09 05:53–18:00, antes 11,13 h normais em folga, correto classificá-las como folga trabalhada, observado o juiz da escala certa. Em 27/09 o resultado mensal de FT passou de 14,67 h para 81,59 h. Sonda: comparar par fechado em `T`, `C[t.data_turno].trabalha=False`, com período normal correspondente em `R.periodos` atribuído a outro dia. Separar cauda cujo período anterior real terminou até seis horas antes. O280 recebe a regra pelo juiz do vão. Teto 0. `app/ponto/motor_calculo_v2.py:2833-2879`; `app/ponto/turnos.py:393-404`; `app/docs/RELATO-ARQUIVO.md:6261-6276`.
- **O94 — 1592.** Arquivada sem prova. Setembro: 14 pessoas perderiam 283,01 h na comparação antiga. A regra atual paga os pares completos mesmo com pendência. Caso posterior col349, 07/10, 07:02–12:59 e retorno 13:53, antes zero, correto 357 min do par fechado. Sonda: dias com turno aberto em `T`, `realizado_do_dia(c,d).minutos>0` e `pago_do_dia(L.get(d))` ausente ou inferior ao valor devido pelos períodos do motor. Separar HE não autorizada. Teto 0. `app/ponto/motor_calculo_v2.py:2952-3032`; `app/ponto/services/dia_pago.py:964`; `app/docs/CORTES.md:1094`.
- **O83(A) — 1600.** Cadastro/DP. Em 27/09, quatro pessoas, 217,7 h, fechamento zero e ausência de vínculo/célula. Sonda: selecionar `colaborador_id` de `classificar_export(c.empresa,m,a)` com `motivo=='cadastro_zero'` e contar os respectivos dias de `dia_das_batidas(c,i,f).values()`. Teto 0. Correção cadastral exige `!`. `app/folha/export.py:1139-1173`; `app/ponto/services/fechamento.py:1038-1048`.
- **O83(B).** Classe curada pelo pareamento. Em 27/09, 27 pessoas/733,7 h, col788 com 63 abertos. Sonda: pessoas com `sum(t.aberto for t in T)>=5`, dias dos turnos abertos e confronto com valor efetivamente devido dos pares completos. Hora individual do RED [nao verificado]. Teto 0. `app/ponto/turnos.py:2041-2044`; `app/ponto/motor_calculo_v2.py:2952-3032`.
- **O83(C,D).** C, 32 pessoas/376,4 h, já compartilha a apuração por fatia da folha. D, 21 pessoas/274,3 h, selos col904 22/08 18:50–07:00, 730 min brutos, e col85 21/08 18:56–07:02, 726 min. Sonda: `ep=espelho_do_colab(c,hoje,i,f,agora=agora)` e `o=InsumosDoDono(c,i,f,hoje,espelho=ep,agora=agora)`. Por dia comparar `o.oraculo.minutos.get(str(d),0)`, `minutos_do_espelho(de)[0]` e `pago_do_dia(L.get(d))`. C é diferença folha/espelho, D é diferença fato/espelho. Classificar por `o.dono(d)` e excluir janela de HE declarada. Dias sem lavra separados. Teto 0, dívida civil restante da O280/DIA. `app/ponto/services/espelho.py:1140-1180`; `app/ponto/management/commands/e6_oraculo.py:118-197,260-289,380-407`; `app/ponto/tests/test_o68b_papel_da_ata_no_motor.py:105-120,349-374`.
- **O81 — 1352.** Curada em 28/09, 96/205 pessoas no builder→0, dinheiro zero movido. Sonda: `espelho_do_colab(c,hoje,i,f,agora=agora)['resumo'].get('grade_pelo_builder')` e células da janela com `ata__n_celulas__gt=0,ata__lampadas=[]`, para localizar dias candidatos. Horários do caso de agosto [nao verificado]. Teto 0. `app/ponto/services/espelho.py:518,549-611`; `app/folha/porta_export.py:570`.
- **O194 — 1668. Ainda erra no caminho de código.** Exemplo deduzido em 01/01: folga com template 07:00–15:00, par 08:00–12:00. Às 12:00 pode gravar `concorde`; depois, se a impressão permanecer igual, pula o julgamento. Pela regra do fato encerrado, deve reconhecer `fato_sem_previsao`, 240 min. Em 04/10 eram 13 dias-pessoa/6.146 min. Sonda: `C` com `trabalha=False,veredito='concorde',veredito_via='cartorio'` e `timezone.localdate(x.julgada_em)==x.data`. Rodar `julgar_colab` em leitura como na O71 e selecionar `'FATO_SEM_PREVISAO' in out.get('cods',{}).get(x.data,[])`. Cruza DIA/cartório e juiz de encerramento da PIRAMIDE. Teto proposto 1 volta, sem motor ou migration. Ronald autoriza descongelar especificamente a lavra temporal de folga, após medir a incidência atual? `app/ponto/services/cartorio.py:1654-1685,2477-2484`; `app/ponto/turnos.py:2208-2225`; `app/ponto/supra_juiz.py:330-335,463-501`; `app/docs/CORTES.md:3694,3700`.
- **O195 — 1669.** Curada a guarda original. Col382, 01/10 01:01:26–07:50:17, turno de 30/09 às 23:50, antes dia 01/10, correto 30/09. Em 05/10, 58/12.362 turnos reconsiderados, zero na direção errada. Sonda como O76, incluindo caudas que o envelope de `turnos_do_colab` atribui à véspera e confronto com `DiaPago.data`. R25, 364 min em 30/09, permanece na família da chave civil E6, guardada pela DIA. Teto 0. Ronald autoriza retomar esse saldo do E6? `app/ponto/turnos.py:255-332`; `app/ponto/tests/test_o195_dia_do_turno_por_envelope.py:52-107`; `app/docs/CORTES.md:3750`.
- **O209(a,b,c) — 1682.** Ato fechado em 05/10, relavrados 564, 92/92 conferidos, +61.457 min. Nasceram ch14, dp7, pg59. O `!` foi para outubro. A ata nova lê o realizado do juiz, mas o mecanismo ainda admite deriva após mudança de regra. Sonda: `C` com `veredito='fato_sem_previsao',ata__minutos_realizados=0` e `realizado_do_dia(c,d).minutos>0`. Para emissão potencial, `julgar_colab(...,apply_=False,forcar=True)` e contador `emitidos`. Horários históricos [nao verificado]. Teto 0, novo caso passa pela DIA e entrada de obra. `app/escala/utils.py:2230-2249`; `app/ponto/services/cartorio.py:1663-1685,770-792`; `app/docs/BACKLOG.md:1682`.
- **O210 — 1683.** Absorvida pela FOLHA-ESTRATIFICA, encerrada em 18/12. Outubro histórico 174/572 fechamentos, +55.507 min realizados, +20.200 abonados. O corte de 17/12 registrou quatro pessoas na competência 12, depois enviadas às donas. Sonda: `r=recalcular_fechamento_mes(m,a,empresa_id=c.empresa_id,somente_leitura=True,calcular_devido=True)` e comparar campos retornados com `FechamentoMensal.objects.filter(mes=m,ano=a,colaborador=c)`. Para dias, `A,V,R=por_dia_da_grade(grade_do_fechamento(fech))`, comparar os três mapas com `L[d].minutos_abonados`, `minutos_previstos`, `minutos_realizados`. Demais rubricas diárias de uma nova lavra integral em leitura [nao verificado]. Teto 0, causa do motor vai à O280 e cadastro ao DP. `app/ponto/services/fechamento.py:654-680,1301-1341`; `app/ponto/services/dia_pago.py:386-422`; `app/docs/CORTES.md:1045`; `app/docs/BACKLOG.md:2670`.

**Cruzes e travas comuns**

A O280 já tem as fatias 2–7 no ar. Recebe 14 locais do motor antigo e três do fechamento. A troca financeira segue esperando `!`. Os seis locais restantes da DIA esperam palavra, com contrato 19/20. `app/docs/BACKLOG.md:1785,1951`; `app/docs/CORTES.md:3750,3926-3943`.
Os cruzamentos encontrados são principalmente `turnos.py`, `motor_calculo_v2.py`, `services/fechamento.py`, `services/cartorio.py`, `calculador/` e as autoridades registradas em `core/juizes.py:217,234,1226`. Cruzamentos adicionais com livro dos toques, AEJ, PILULA, aparência, HAIKU ou ESMERIL-V2 que exijam edição nesta entrada [nao verificado]. A AEJ espera os juízes e palavra própria. `app/docs/BACKLOG.md:2940`.
Tocar motor v2, dado de escala/vínculo ou gravado exportado exige `!`. Nenhum item abaixo demonstrou necessidade de migration. `CLAUDE.md:191-195`; `app/docs/LEIS.md:67`; necessidade adicional de migration [nao verificado].

**Fecho**

| BACKLOG | Item | Saída | Motivo | Onde |
|---|---|---|---|---|
| 1563 | O62 | JA FAZ | Duração sem marco reconhecida | `app/ponto/juiz_batida.py:408` |
| 1563 | O62 saldo v3 | FATIA DE O280 | DNA sem modo já registrado | `app/docs/BACKLOG.md:3597` |
| 1564 | O63a | JA FAZ | Sombra dispensa arquivo antigo | `app/escala/services/escala_certa.py:36` |
| 1564 | O63b | JA FAZ | Dinheiro usa juiz determinístico | `app/ponto/services/fechamento.py:1240` |
| 1566 | O65 | JA FAZ | Geometria consulta papel da ata | `app/ponto/turnos.py:2039` |
| 1575 | O69 | JA FAZ | Vínculo soberano pela célula | `app/escala/alimentacao.py:248` |
| 1575 | O69 A1 | FECHAR | Zero casos, reabertura só medida | `app/docs/CORTES.md:1037` |
| 1577 | O71a | JA FAZ | Contador existente, leitura parcial | `app/ponto/management/commands/celula_veredito_velho.py:41` |
| 1577 | O71b | ESPERA ! | Setembro guardado | `CLAUDE.md:191` |
| 1577 | O71c | JA FAZ | DIFF disponível no ensaio | `app/ponto/management/commands/celula_veredito_velho.py:157` |
| 1577 | O71d | ESPERA ! | Condição original falhou | `app/docs/PENDENTES_RONALD.json:449` |
| 1578 | O72 | JA FAZ | Marco pela data de início | `app/ponto/motor_calculo_v2.py:2614` |
| 1579 | O73 | JA FAZ | Pontas internas não são pontualidade | `app/ponto/motor_calculo_v2.py:3154` |
| 1582 | O76 | JA FAZ | Plantão preserva dia do juiz | `app/ponto/motor_calculo_v2.py:2835` |
| 1582 | O76 saldo | FATIA DE O280 | Unificação na troca do motor | `app/docs/CORTES.md:3750` |
| 1583 | O77 | JA FAZ | Selo tem controle positivo | `app/ponto/tests/test_s5b_regra_pontualidade.py:111` |
| 1584 | O78 | JA FAZ | Dobra conforme regra vigente | `app/docs/LEIS.md:120` |
| 1588 | O87 guarda | JA FAZ | Cadastro rejeita intervalo impossível | `app/escala/models.py:684` |
| 1588 | O87 passivo | ESPERA ! | Corrigir escala existente exige aval | `app/docs/LEIS.md:67` |
| 1587 | O88 | LISTA AO DP | Cadastro divergente, pareamento já tratado | `app/docs/CORTES.md:3696` |
| 1597 | O89 | JA FAZ | Motor copia objetos | `app/ponto/motor_calculo_v2.py:2693` |
| 1593 | O93 | JA FAZ | Herança exige período real | `app/ponto/motor_calculo_v2.py:2879` |
| 1592 | O94 | FECHAR | Arquivada sem prova atual | `app/docs/CORTES.md:1094` |
| 1600 | O83 A | LISTA AO DP | Cadastro zero | `app/folha/export.py:1139` |
| 1600 | O83 B | JA FAZ | Crédito dos pares fechados | `app/ponto/motor_calculo_v2.py:2952` |
| 1600 | O83 C | JA FAZ | Folha e espelho compartilham fatias | `app/ponto/services/espelho.py:1140` |
| 1600 | O83 D | JA FAZ | Pareamento curado com selos | `app/ponto/tests/test_o68b_papel_da_ata_no_motor.py:349` |
| 1352 | O81 | JA FAZ | Builder fora da competência | `app/ponto/services/espelho.py:549` |
| 1668 |

[truncado em 20000 de 20710 caracteres]

## 01/01 15:40 · sessao e06afb7a8d8b · ENTRADA-LOTE38-0101 · leitura · origem=Code

RESUMO: achado | proximo: nenhuma obra independente, aguardam palavra ou medida | onde: app/docs/CORTES.md:3698

**Entrada:** 21 linhas examinadas. O anexo não existia como arquivo, foi usada a transcrição fornecida. Hash Git e estado atual de produção [nao verificado].
**Regra comum:** abaixo de 10 pessoas, sem dinheiro exportado errado, cabe cadastro ou DP. Teto de abertura exigido. Motor, escala, vínculo, migration e competência exportada exigem `!`. CLAUDE.md:255-283,123; app/docs/LEIS.md:67,111.

### Julgamento

- **F1:** absorvida pela O30 F3. Prévia, CSV e ZIP existem, faltam PDF com fotos e seleção individual. Dano [nao medido]. Aparência compartilha `templates/relatorios/atestados_lote.html`. Corte de 30/12 registra AUSENCIAS-UI até outra palavra. Autoriza abrir essa tela com o saldo da F3? app/relatorios/views.py:350-400; app/docs/BACKLOG.md:2722; app/docs/CORTES.md:4180.
- **O27, O33, O156:** decisão conjunta cumprida. Col37, setembro: coluna 153h58, badge 153h56. O156 manda preservar badge e somar o exibido no rodapé, incluindo folga trabalhada. Em 18/12, 48 cartões conferidos, sete com folga, zero divergência. Antes, 325/520, 1.757,97h. O cartão corrente termina ontem. app/relatorios/pdf_espelho.py:314-323,617-621,694-706; app/docs/BACKLOG.md:1628.
- **O28:** catálogo padrão já DESCONTA e porta recusa SUPRIME parcial. Corte posterior, no ar em 30/12 às 22:35: saída antecipada de 04/12 às 15h, jornada 08h–17h, pausa 1h, resulta em 2h na 8069 e zero na 8792. Medidos em 30/12 cinco colabs, 887min nas competências 10–12, zero na 01. Outros SUPRIME são revisão cadastral. Alterar efeito financeiro exige `!`. app/ponto/catalogo/ausencias.py:91; app/ponto/services/ausencia.py:77-90; app/folha/export.py:130-174; app/docs/CORTES.md:4210-4222.
- **O38:** (a) pousou 21/12 03:55. Col504, 25/09 10:45:54, pergunta 25092, toast de gravação sem batida. Hoje a porta distingue recusa e ausência de marcação. (b) Fio mostra marco e validação pendente. PK literal visível ainda falta. (c) Agrupamento dos nove toasts encerrado pelo corte de 21/12, uma volta, fatia 2 proibida. Medida de 19/12: 64 escolhas, 13 pessoas. Cruzamento livro pela materialização. app/chamados/services/validacao.py:933-968; app/templates/chamados/partials/_pergunta_card.html:24-54; app/chamados/services/materializacao.py:1816-1821; app/docs/CORTES.md:1209.
- **O45:** arquivada 18/12. Cartão e tela leem `espelho_do_colab`, cartão restringe abertos às datas impressas. Histórico: 1.411 dias alegados, outra medida 239 dias/110 pessoas e 1.775=1.775 após cura. Erro atual [nao verificado]. app/relatorios/pdf_espelho.py:239-255,289-299; app/docs/BACKLOG.md:1525.
- **O47:** middleware já fornece request ao escritor da trilha, inclusive aos serviços que omitem o argumento. Ato automático recebe ator próprio. Histórico 25/09: 272/693 sem IP. Resíduo confirmado pertence à O43, RASTRO-ADMIN. app/core/middleware.py:85-110; app/core/observ.py:94-152; app/docs/BACKLOG.md:1527.
- **O48:** (1) juiz da competência existe, relatórios ainda adotam mês civil por default. Exemplo lógico, corte 21, 21/12 às 00h: seletor 12/2026, correto 01/2027. (2) leitura pura existe. (3) quatro leitores migrados, ficha 360 e fio ainda gravados. (4) `--lido` existe, wrapper usa `--recalcular`. (5) TXT principal lê online. (6) universo e projeção existentes, status encerrado ausente, exigiria migration. Medida 25/11: 0/607 divergentes após relavra. Congelada pelo corte de 29/12, sem prazo. Autoriza retomar os leitores restantes da O48? app/ponto/janelas.py:35-78; app/ponto/services/fechamento.py:511,2282; app/relatorios/views.py:72; app/colaboradores/services/detalhe.py:114; app/inteligencia/resumo.py:35; bin/simular_folha.sh:73; app/folha/views.py:262; app/ponto/models.py:403-409; app/docs/CORTES.md:3691-3707.
- **O50:** (a) vínculo futuro ainda pode escapar ao desligamento. Caso histórico col373, 31/10, 20 dias e seis cobranças. Em 23/12, corte encerrou 214 células/4 pessoas em lista ao DP, sem construção. (b) censo de 13/11: 260 sítios crus, migração integral [nao verificado]. (c) constraint e selo existem. (d) cascata de desligamento pousada, 24/12 zero novos vivos em 409 controles, passivo na DESLIGADO-PORTA-DO-CHAMADO 2/2. app/colaboradores/services/vinculo.py:963-973; app/ponto/portas/celula.py:1680-1699; app/core/tests/test_selo_leitores_de_desligamento.py:186; app/colaboradores/services/desligamento.py:245-297; app/docs/BACKLOG.md:749,1534,2400; app/docs/CORTES.md:1615.
- **O51b:** ambas as colunas existem e leem rubricas de dia. Col39, 24/08, exemplo de 300min = 5h. Diferença visual de formatação entre tela e PDF existe. Dano atual [nao medido]. app/templates/ponto/espelho.html:310-314; app/relatorios/pdf_espelho.py:548-559,629-632; app/ponto/services/dia_pago.py:994-1019.
- **O53:** F0 medida em setembro, 10.311 células. F1 juiz existe. F2 motor ainda possui caminhos de pareamento alternativo. F3 leitores migraram parcialmente. F4 absorvida pela O48. F5 passado ao DP/`!`. Em 29/12, col1102, dia 20/12, marcas 18:57, 01:01, 02:01, 06:51: registro aponta 60min de pausa pagos indevidamente, regra 655min trabalhados e zero de pausa paga. Estado de hoje [nao verificado]. Quatorze sítios do motor e três do fechamento pertencem à O280. app/ponto/juiz_batida.py:225; app/ponto/motor_calculo_v2.py:513-555,638-681; app/docs/CORTES.md:3745-3757.
- **O54:** E0 situação Git/produção [nao verificado]. E1 cadastro e vínculos parcialmente resolvidos. E2 isenção de furo exclusivamente de pausa existe. E3 saldo da O280. E4 colunas e cartão resolvidos. E5 O48. E6 oráculo deixou de ser critério de certificação. Setembro: 832 furos, 293 somente pausa, 49 pessoas então bloqueadas exclusivamente por ela. Em 29/12, 40/46 dias fecharam corrigindo cadastro/marca. Corte das 01:45 congela ESPELHO-VERDADE até palavra nova, sem data. Autoriza retomar os saldos do O53/O54 fora da O280? app/folha/export.py:1414-1468; app/core/espelho_verdade.py:35-199; app/docs/BACKLOG.md:1538,2981; app/docs/CORTES.md:3691-3707,3750.
- **TXT-RESCISAO-DOMINIO:** prévia, emissão e recusa motivada no ar em 29/12, 173 desligados, 72 recusas. Casos 4/5 ficam na lista. O veredito consulta competência da saída e marca paga daquela competência. A exigência de marcar dezembro pago previamente em todas as empresas [nao verificado]. app/folha/views_rescisao.py:290-321; app/folha/services/rescisao_veredito.py:112-221; app/docs/BACKLOG.md:1560; app/docs/CORTES.md:3306.
- **O149:** constraint impede novo vínculo impossível, lista C1 expõe passivo. Três históricos, ec1187/1296/1194. Correções individuais [nao verificado]. app/escala/models.py:1308-1313; app/escala/services/cadastro_realidade.py:330-348.
- **O154:** já busca texto canônico e faz fallback numérico. Medida histórica em 310 modelos: 6x1 73→130, 12x36 42→125, noturno 3→48. `47` coberto por fixture. app/escala/views.py:601-645.
- **O155:** ainda existe diferença conceitual. Uma célula de trabalho com SUPRIME pode contribuir zero dias ao mensal, embora a regra O155 conte um. Em 17/12, 507/1.712 mensais divergentes. A opção b esperava remover células posteriores à demissão, agora remetidas ao DP. Texto literal do aval O155-B no CORTES [nao verificado]. Autoriza trocar somente o contador, mantendo passivo no DP e setembro guardado? app/ponto/services/dia_pago.py:386-418; app/ponto/services/fechamento.py:1339-1365; app/docs/BACKLOG.md:1627; app/docs/CORTES.md:707,1615.
- **O159:** H06 curou novos lançamentos de dia inteiro. Passivo `720` positivo continua preservado. Exemplo lógico: jornada 08h–16h com pausa de 1h, falta integral deveria ser 420min, registro antigo pode representar 720min. Histórico 90/1.826, 53 pessoas, 25 descontando. `!` original dado, passivo ao DP. app/ponto/models.py:896-908; app/chamados/services/materializacao.py:1170-1178; app/docs/BACKLOG.md:1631,2124.
- **O162:** dois defeitos ainda reproduzíveis. `12x36` + descrição `12x36` imprime duplicado. Fim nulo imprime “dia único ou em aberto”, embora a regra saiba pelo tipo. Mede-se exposição, uso real [nao medido]. Cruza PILULA-UMA-MEDIDA no próprio `painel_ausencia.html`. Corte 31/12 15:46, uma volta de 55 linhas, proíbe texto novo e código de ponto. Autoriza acrescentar os dois rótulos à fatia da gaveta? app/colaboradores/views.py:1103-1114; app/templates/ponto/partials/painel_ausencia.html:159; app/ponto/turnos.py:3056-3071; app/docs/CORTES.md:4847-4871.
- **O167:** os quatro admins já usam `SoLeitura`, sem inclusão, edição ou exclusão. Selo existente. app/core/admin.py:67-87; app/ponto/admin.py:38; app/escala/admin.py:32; app/colaboradores/admin.py:58,73; app/core/tests/test_admin_so_leitura.py:73-132.
- **O181:** trilha INFO configurada. Registro de 13/12: 2.857 linhas nominais. Eventos continuam em código. Dias individuais irrecuperáveis pelo logger quando só registra quantidade. app/config/settings/saas.py:160-181; app/ponto/services/fechamento.py:1100,1273; app/docs/BACKLOG.md:1655.

### Sondas exatas propostas, nenhuma executada

Para cada `(m,y)` em `[(12,2026),(1,2027)]`, `J(c)=janela_fechamento(m,y,c.empresa)`, `F=FechamentoMensal.objects.filter(mes=m,ano=y).select_related('colaborador__empresa')`, `C=universo_da_competencia(m,y)`. Para conjunto `S` de pares `(id,data)`, contar `len({id for id,d in S}),len(S)`. Resultado atual [nao medido]. app/ponto/janelas.py:66; app/ponto/models.py:410-451; app/ponto/services/fechamento.py:511.
- **F1:** por pessoa, `atestados_lote.linhas([c],*J(c),tipos=sorted(TIPOS_MEDICOS),status=['aprovada'])`. Para linhas com documento, expandir `dias_da_ausencia(a.tipo,a.data,a.data_fim,*J(c))`. Conta exposição à falta do PDF. app/ponto/services/atestados_lote.py:45-67; app/ponto/models.py:751-792.
- **O27/33/156:** por `f in F`, `p=_coletar_dados_espelho_mes(f.colaborador,m,y,agora=t)` e `_build_story(f.colaborador,m,y,p)` em memória. Extrair tabela/badge pelo mesmo método do teste. Comparar datas impressas com `J(c)` limitada a ontem, soma dos minutos impressos com Total Trabalhado, badge com `_minutos_inteiros(f.horas_trabalhadas)`. app/relatorios/tests/test_janela_exata.py:48-59; app/relatorios/pdf_espelho.py:314-327.
- **O45/O51b:** comparar `p['resumo']['datas_em_aberto']` com `espelho_do_colab(c,hoje,*J(c),agora=t,ano=y,modo_gestor=True)['resumo']['datas_em_aberto']` nas datas impressas. Para atraso/antecipada, `DiaPago.objects.filter(mes=m,ano=y,tipo='dia',versao='motor').filter(Q(horas_atraso__gt=0)|Q(horas_saida_antecipada__gt=0))`, comparar `rubricas_do_dia(linha)` com `dia['rubricas']` dos dois leitores. app/ponto/models.py:320-341; app/ponto/services/dia_pago.py:994-1019.
- **O28/O159:** `Ausencia.objects.filter(status='aprovada').select_related('colaborador__empresa')`. O28 selecionar `efeito_vigente(a.tipo)==SUPRIME`, exceto INSS/feriado, e expandir `dias_da_ausencia`. Conferir `TipoAusencia.objects.filter(codigo='saida_antecipada').values('efeito','parcial','ativo')`. O159 selecionar `tipo='falta',minutos=720`, dia único, e comparar `minutos_previstos_do_dia(c,d)` com minutos descontados em `_parcelas_de_falta(c,*J(c),registros=(a,))`. app/ponto/models.py:581-600,751-774; app/folha/export.py:149-174.
- **O38:** `Q=PerguntaDisputa.objects.filter(data_evento__range=J(c),colaborador=c)`. (a) `Q.filter(validada_em__isnull=False,materializada_em__isnull=True)` e `Q.filter(tipo_resposta='escolha',validada_em__isnull=False,batidas_plantadas__isnull=True)`. (b) respondidas sem validação, passando por `pergunta_viva(p)`. (c) histórico de toasts [nao verificado]. app/chamados/models.py:3030-3077,4329-4349; app/chamados/juizes.py:963.
- **O47/O167/O181:** `LogAuditoria.objects.filter(criado_em__year=y,criado_em__month=m,acao__in=('materializar_batida','criar','pos_vinculo','regenerar_celulas_vinculo','veredito_celula','estado_chamado'),ip__isnull=True,ator__isnull=True)`. Contar atos e usuários/dias distintos com `TruncDate('criado_em')`. O167 filtrar quatro modelos e ações criar/editar/deletar. Canal Django admin não identificável com certeza. O181 exige `ponto.log`, sem consulta ORM equivalente. app/core/models.py:349-379; app/config/settings/saas.py:160-181.
- **O48:** comparar `fechamento_lido(f.colaborador,m,y)` com `f`, pelos campos `CAMPOS`. Dias de divergência de dinheiro por `dias_fora_do_dia_pago(c,m,y,*J(c))`. Defaults civis: contar células onde `janela_atual(data,c.empresa)[1]` tem mês/ano diferente da data. Exposição, não acessos reais. app/ponto/management/commands/aplicar_09_corte_b.py:71-81; app/ponto/services/fechamento.py:2282; app/folha/porta_export.py:26-124.
- **O53/O54:** `CelulaDia.objects.filter(colaborador=c,data__range=J(c),trabalha=True).select_related('escala_geradora__tipo_escala')`. Aplicar `periodos_do_dia(cel,cel.escala_geradora.tipo_escala)` quando houver geradora, contar `desalinhado`, `em_aberto`, `orfas` por classe. E1 conferir `vinculo_do_dia_carregado(c,d)`. E2 executar apenas `vigia_pausa.censo(competencias=[(m,y)])`. E4 `folha.porta_export.medir(e,m,y)`, observar divergências e motivos não medidos. app/escala/models.py:1979-1992; app/ponto/juiz_batida.py:225-318; app/folha/services/vigia_pausa.py:100-143; app/folha/porta_export.py:378.
- **Delta TXT O54:** para cada empresa, `R=recalcular_fechamento_mes(m,y,empresa_id=e.pk,somente_leitura=True,retornar_objeto=True)`. `I=classificar_export(e,m,y,fechamentos=list(R.values()))`, `T=montar_linhas_export(e,m,y,itens=I,fechamentos=list(R.values()))[0]`. Comparar por `diff_de_linhas(x.conteudo,T,I)` para `ExportacaoDominio` vigente. `diff_calculador --mes m --ano y` fornece divergência v2/v3, cuja correção exige julgamento pela regra. app/folha/models.py:106-132; app/folha/services/vigia_txt.py:120-180; app/folha/export.py:871-906; app/ponto/management/commands/diff_calculador.py:32-60.
- **O50:** contar `CelulaDia.objects.filter(trabalha=True,data__gt=F('colaborador__data_demissao')).filter(esta_desligado(filtro=True,relacao='colaborador'))` na janela. Vínculos futuros por `EscalaColaborador.objects.filter(ativa=True,data_inicio__gt=F('colaborador__data_demissao'))` com mesmo juiz. Perguntas de desligados por `PerguntaDisputa` e `pergunta_viva`, usando `data_evento`. app/escala/models.py:1130-1136,1979-1992; app/colaboradores/services/desligamento.py:29-48; app/chamados/models.py:3030-3061.
- **TXT rescisão:** para desligados com `data_demissao` na competência de `periodo_da_rescisao(c)[2]`, chamar `veredito_rescisao(c,data_inicio=c.empresa.data_inicio_rescisao,agora=t)`. Contar `motivos` e dias nas recusas de `montagem`, quando disponíveis. app/colaboradores/models.py:47; app/folha/services/rescisao_veredito.py:112-221.
- **O149/O154:** `vigencias_impossiveis()` retorna vínculos, pessoas e datas-limite impossíveis. Dias válidos inexistem. Para busca, `TipoEscala.objects.filter(is_template=True)` e `nome_canonico_dropdown()` pelos quatro termos. Uso por `CelulaDia.escala_geradora.tipo_escala`, na janela. Histórico de buscas [nao verificado]. app/colaboradores/services/vinculo.py:590-610; app/escala/models.py:600-629.
- **O155:** para cada `f`, `D=set(CelulaDia.objects.filter(colaborador=f.colaborador,data__range=J(f.colaborador),trabalha=True).values_list('data',flat=True))`. Comparar `len(D)` com `f.dias_previstos`. Dias da diferença de regra: `D ^ set(por_dia_da_grade(grade_do_fechamento(f))[1])`. app/ponto/models.py:451; app/ponto/services/dia_pago.py:386-418; app/folha/export.py:390-399.
- **O162:** `Ausencia.objects.filter(colaborador=c,data__range=J(c)).filter(Q(data_fim__isnull=True)|Q(data_fim=F('data')))`. Para duplicidade, vincular aos `EscalaColaborador` ativos com `tipo_escala__descricao=F('tipo_escala__tipo_ciclo')`. Contam-se pessoas/dias expostos ao rótulo. app/ponto/models.py:751-774; app/escala/models.py:1130-1136.

### Fecho

Nenhuma obra independente passou pela entrada. Teto novo zero. Os saldos de cálculo cruzam O280 em `motor_calculo_v2.py`, `calculador/` e `fechamento.py`. Saldos de autoridade cruzam PIRAMIDE e AEJ pelo juiz. Construtor depende dos cortes citados. app/docs/CORTES.md:3750,4965; CLAUDE.md:268-283.

| BACKLOG | Item | Saída | Motivo | Arquivo:linha |
|---|---|---|---|---|
| 1502 | F1 | FECHAR | Absorvida O30 F3 | app/docs/BACKLOG.md:1502 |
| 1507 | O27 | JA FAZ | Janela e corte c resolvidos | app/relatorios/pdf_espelho.py:314 |
| 1508 | O28 saída | JA FAZ | Parcial descontado pela pontualidade | app/docs/CORTES.md:4210 |
| 1508 | O28 SUPRIME | LISTA AO DP | Conferir cadastro vigente antes de alterar efeito | app/ponto/catalogo/ausencias.py:89 |
| 1513 | O33 | JA FAZ | Rodapé soma minutos exibidos | app/relatorios/pdf_espelho.py:694 |
| 1518 | O38(a) | JA FAZ | Recusa e gravação distinguíveis | app/chamados/services/validacao.py:964 |
| 1518 | O38(b) | FECHAR | Aviso existente, mudança literal fora do corte | app/docs/CORTES.md:1209 |
| 1518 | O38(c) | FECHAR | Agrupamento de avisos expressamente encerrado | app/docs/CORTES.md:1209 |
| 1525 | O45 | JA FAZ | Mesma fonte, recorte declarado | app/relatorios/pdf_espelho.py:289 |
| 1527 | O47 | JA FAZ | Contexto de auditoria entregue ao escritor | app/core/observ.py:94 |
| 1528 | O48(1) | ESPERA PALAVRA | Defaults civis restantes | app/relatorios/views.py:72 |
| 1528 | O48(2) | JA FAZ | Leitura pura disponível | app/ponto/services/fechamento.py:2282 |
| 1528 | O48(3) | ESPERA PALAVRA | Dois leitores ainda gravados | app/docs/CORTES.md:3701 |
| 1528 | O48(4) | ESPERA PALAVRA | Wrapper antigo persiste | bin/simular_folha.sh:73 |
| 1528 | O48(5) | ESPERA PALAVRA | TXT principal migrado, saldo congelado | app/docs/CORTES.md:3701 |
| 1528 | O48(6) | ESPERA PALAVRA | Status encerrado exige migration | app/ponto/models.py:403 |
| 1531 | O50(a) | LISTA AO DP | Corte fecha passivo de quatro pessoas | app/docs/CORTES.md:1615 |
| 1531 | O50(b) | FATIA DE PIRAMIDE-DOS-JUIZES | Censo feito, cobertura integral sem prova | app/docs/BACKLOG.md:1531 |
| 1531 | O50(c) | JA FAZ | Constraint e selo presentes | app/escala/models.py:1308 |
| 1531 | O50(d) | FATIA DE DESLIGADO-PORTA-DO-CHAMADO | Cascata pousada, passivo na segunda fatia | app/docs/BACKLOG.md:2400 |
| 1574 | O51b | JA FAZ | Colunas leem rubricas lavradas | app/relatorios/pdf_espelho.py:548 |
| 1537 | O53 F0 | FECHAR | Censo histórico realizado | app/docs/BACKLOG.md:1537 |
| 1537 | O53 F1 | JA FAZ | Juiz dos períodos existe | app/ponto/juiz_batida.py:225 |
| 1537 | O53 F2 | FATIA DE O280 | Motor e fechamento com destinos expressos | app/docs/CORTES.md:3750 |
| 1537 | O53 F3 | FATIA DE O280 | Resíduo de autoridade comum | app/docs/CORTES.md:3750 |
| 1537 | O53 F4 | ESPERA PALAVRA | Absorvida O48 congelada | app/docs/CORTES.md:3701 |
| 1537 | O53 F5 | LISTA AO DP | Competências históricas, setembro guardado | app/docs/BACKLOG.md:1537 |
| 1538 | O54 E0 | ESPERA PALAVRA | Programa congelado | app/docs/CORTES.md:3701 |
| 1538 | O54 E1 | LISTA AO DP | Previsão e vínculo têm porta cadastral | app/docs/CORTES.md:3698 |
| 1538 | O54 E2 | JA FAZ | Pausa isolada possui isenção e vigia | app/folha/services/vigia_pausa.py:100 |
| 1538 | O54 E3 | FATIA DE O280 | Saldo do motor novo | app/docs/CORTES.md:3750 |
| 1538 | O54 E4 | JA FAZ | Colunas e soma do cartão pousadas | app/docs/BACKLOG.md:1628 |
| 1538 | O54 E5 | ESPERA PALAVRA | Saldo O48 congelado | app/docs/CORTES.md:3701 |
| 1538 | O54 E6 | FECHAR | Oráculo superado como critério de certificação | app/docs/BACKLOG.md:2980 |
| 1560 | TXT rescisão | JA FAZ | Prévia e recusa motivada | app/folha/views_rescisao.py:290 |
| 1622 | O149 | LISTA AO DP | Passivo nominal, constraint já existente | app/escala/services/cadastro_realidade.py:330 |
| 1626 | O154 | JA FAZ | Busca canônica com fallback | app/escala/views.py:601 |
| 1627 | O155 | ESPERA PALAVRA | Condição do aval b pendente | app/docs/BACKLOG.md:1627 |
| 1628 | O156 | JA FAZ | Pousada, smoke sem divergência | app/docs/BACKLOG.md:1628 |
| 1631 | O159 | JA FAZ | Novos lançamentos derivam previsto, passivo ao DP | app/ponto/models.py:896 |
| 1635 | O162(1) | ESPERA PALAVRA | Ró

[truncado em 20000 de 20330 caracteres]

## 01/01 15:37 · sessao 5200a8941f7d · - · - · origem=Ronald (tmux)

- O94 **FECHAR**. Turno realmente aberto sem par fechado vale zero. Pares fechados são creditados, mantendo a pendência. Caso posterior col349, 07/10, 07:02–12:59, retorno às 13:53, 357 minutos. `app/ponto/motor_calculo_v2.py:2952-3032`, `app/docs/LEIS.md:122`, `app/docs/CORTES.md:1094`.
- O83A **LISTA AO DP**. Cadastro inexistente, 4 pessoas e 217,7 h em 27/09. `app/folha/export.py:1139-1173`. O83B/C/D **JA FAZ**, com resíduos da atribuição civil em `app/ponto/services/fechamento.py:1049-1096` pertencentes à DIA/O280. A tela usa o mesmo fatiamento da folha em `app/ponto/services/espelho.py:1140-1180`. D tem selos de col904 e col85 em `app/ponto/tests/test_o68b_papel_da_ata_no_motor.py:105-120,349-374`.
- O81 **JA FAZ**. Queda de 96 para zero entre 205 em 28/09, sem alteração numérica. `app/ponto/services/espelho.py:518,549-611`, `app/folha/porta_export.py:570`.
- O194 **ESPERA PALAVRA**. A cura do encerramento não abrange a impressão do dia corrente antes de fechar a janela prevista. `app/ponto/services/cartorio.py:1654-1664,1680-1685,2477-2484`, `app/ponto/turnos.py:2208-2225`. Sonda pelo cartório em leitura, verificando `FATO_SEM_PREVISAO` nos códigos reais do julgamento. Teto sugerido de uma volta, condicionado à dona do juiz e ao impacto atual [nao medido].
- O195 **JA FAZ** pela forma histórica. Envelope de jornada e selos em `app/ponto/turnos.py:255-332,1256-1307`, `app/ponto/tests/test_o195_dia_do_turno_por_envelope.py:52-107`. R25 é resíduo absorvido pela DIA, com O280 no leitor.
- O209 **FECHAR** o ato aplicado em outubro. A ata nova nasce pelo realizado do juiz, mas a impressão ainda pode manter projeções antigas após mudança de código. `app/escala/utils.py:2230-2249`, `app/ponto/services/cartorio.py:504-545,1663-1685`. Incidência atual [nao verificado].
- O210 **FATIA DE FOLHA-ESTRATIFICA**, já absorvida e arquivada. `app/docs/CORTES.md:1045`. Mensal em leitura comparável pelo escritor real `app/ponto/services/fechamento.py:654-680,1390-1396`. Trio diário comparável pelo mesmo mapa em `app/ponto/services/dia_pago.py:386-422`.

Sondas e referências detalhadas encaminhadas ao agente principal. Nenhuma escrita ou execução de suíte. [nao verificado]

## 01/01 15:37 · sessao cad0c8000269 · - · - · origem=Ronald (tmux)

- O62 já curada no juiz em 23/11 (RELATO.md:18623, juiz_batida.py:408-426). O resíduo no v3, DNA sem modo, está na fila da O280 (BACKLOG.md:3597). Exemplo RED 30/08 10:01–18:19, 0→70 min (test_o62_pausa_sem_marco_no_dia.py:59-89).
- O63(a,b) já curadas. A fonte do dinheiro hoje é a competência do dia, pelo juiz da escala certa (escala/services/escala_certa.py:20-46, calculador/regras.py:418-451, fechamento.py:1240-1266). A lavra do Esmeril já lê snapshot do banco (esmeril_espelho.py:405-423).
- O65 original já curada, caso col736 (11/09 08:47–16:23), 2 abertos→par fechado, 420 min. Turnos consultam ata (turnos.py:2039-2040,1356-1362). Resíduo geral L087 pertence à DIA congelada/O280 (LEIS.md:184).
- O69 original curada, testemunhas leem o vínculo da célula (alimentacao.py:248-308, fechamento.py:233-335, espelho.py:284, pdf_espelho.py:249). A1 é latente sem construtor, 0 casos nas 303 sobreposições (CORTES.md:1037).
- O71(a,c) ferramentas existentes; 158 dias, 56 colabs, 2 entradas, 0 saídas (TICKETS.md:599). O71(b,d) parou por dinheiro −6,33h fora dos alvos (PENDENTES_RONALD.json:445-453). Competência 09 guardada impede apply, diferenças vão à Pauta DP (LEIS.md:127, celula_veredito_velho.py:63-69). Sonda parcial somente leitura usa `julgar_colab(apply_=False,forcar=True)` e captura `veredito_que_a_lavra_escreve` (cartorio.py:1808-1815,1234-1243, portas/celula.py:1808). Não alcança ramo nunca_bateu e efeitos das outras passadas, respectivamente cartorio.py:1513-1540,1140-1166.
- O72 curada no v2 (motor_calculo_v2.py:2614-2639), 1.370 min antecipados→0; saída col704 00:10 contra 23:00, 70 min depois. Sobra geral do dia vai O280.
- O73 curada v2 (motor_calculo_v2.py:3154-3183); v3 fatia 5 no ar 31/12 (BACKLOG.md:1785, calculador/pontualidade.py:47-50). Caso RED 01/09, 15:56/17:24/18:27/23:55, 147/396 min nas pontas internas→0, controle em 03/09 (test_o73_volta_do_intervalo.py:29-30,62-118). Complementos R1 e números estão em BACKLOG.md:1579.

Sondas por competência e detalhes encaminhados ao agente principal. Ocorrência em produção 12/2026 e 01/2027 [nao verificado].

## 01/01 15:36 · sessao 2a6e6754695f · - · - · origem=Ronald (tmux)

- **O76 — JA FAZ.** Col382, 20/09, entrada 00:00 contra 23:50: hoje juiz preserva o dia anterior, 389 min sem furo. Dívida de unificação absorvida pela O280. `motor_calculo_v2.py:2835`, `RELATO-ARQUIVO.md:6997`, `CORTES.md:3750`.
- **O77 — JA FAZ.** Selo prova as duas pontas distantes com desconto zero e acusação CXR. Uma ponta distante, com intervalo declarado, desconta 250 min. `test_s5b_regra_pontualidade.py:74-136`.
- **O78 — JA FAZ.** Regra do feriado foi corrigida. Col491, 07/09 22:50–06:50, 7,01 h e 08/09 22:51–06:50, 6,98 h de HE100 noturna são legítimas quando o ciclo prevê dobra. `LEIS.md:120`, `RELATO-ARQUIVO.md:8087-8104`.
- **O87 — JA FAZ; passivo ESPERA !.** Guarda recusa geometria impossível desde 27/09. Sete templates congelados, 64,55 h históricas do col206. `escala/models.py:684-728`, `RELATO-ARQUIVO.md:7059-7072`.
- **O88 — LISTA AO DP.** Absorvida pelas obras ATA-X-TURNO e ESCALA-NAO-DESCREVE. A atribuição indevida de papéis pela ata incompleta é recusada. Col599, dois pares, 663 min líquidos pelo fato. Resultado atual [nao verificado]. `turnos.py:1802-1833`, `BACKLOG.md:1919,2932`, `CORTES.md:3691-3707`.
- **O89 — JA FAZ.** Motor protege objetos com cópia rasa. Em 27/09, três passadas iguais, zero objetos alterados de 77, nenhuma mudança em 607 fechamentos. `motor_calculo_v2.py:2660-2693`, `RELATO-ARQUIVO.md:6706-6743`.
- **O93 — JA FAZ.** Duas origens curadas. Col616 14/09, 11,13 h reconhecidas como folga trabalhada, total mensal de 14,67 para 81,59 h. Juiz de vão já absorvido pela O280. `motor_calculo_v2.py:2879`, `turnos.py:255-311,393-404`, `RELATO-ARQUIVO.md:6261-6276`.

Sondas específicas, universo por competência, campos verificados, referências e ressalvas foram enviados ao coordenador. Medidas de 12/2026 e 01/2027 [nao medido]. Nenhuma dessas sete entradas abre obra independente.

## 01/01 15:35 · sessao 0ddaeba682c8 · - · - · origem=Ronald (tmux)

- **O28 — JA FAZ / LISTA AO DP.** A validação está na porta `app/ponto/services/ausencia.py:77` e `:2051`. A regra vigente de 30/12 exclui saída antecipada e atraso da falta integral, mantendo a rubrica 8069. Foram medidos 5 colaboradores, 887 minutos, em outubro a dezembro e zero em janeiro. O caso de 04/12, saída às 15h de jornada 08–17h, deve gerar 2h na 8069 e zero na 8792. Suspensão ainda usa SUPRIME no catálogo congelado, cabendo revisão cadastral. `app/docs/CORTES.md:4210`, `app/folha/export.py:130`, `app/ponto/catalogo/ausencias.py:89`.
- **O50(a) — LISTA AO DP.** Ainda há caminho latente de geração após desligamento mediante vínculo futuro ativo. `app/colaboradores/services/vinculo.py:963`, `app/ponto/portas/celula.py:1680`. Corte de 23/12 encerrou com 214 células de 4 colaboradores ao DP, sem construção. `app/docs/CORTES.md:1615`.
- **O50(b)(c) — JA FAZ parcialmente.** Juiz `esta_desligado`, selo AST e constraint de vigência presentes. Cobertura integral dos 260 leitores crus censados em 13/11 [nao verificado]. `app/colaboradores/services/desligamento.py:29`, `app/core/tests/test_selo_leitores_de_desligamento.py:186`, `app/escala/models.py:1308`.
- **O50(d) — JA FAZ.** Cascata encerra perguntas, disputas e chamados. Em 24/12, zero vivos novos em 409 controles. Passivo pertence à DESLIGADO-PORTA-DO-CHAMADO 2/2. `app/colaboradores/services/desligamento.py:245`, `app/docs/BACKLOG.md:749`.
- **TXT-RESCISAO-DOMINIO — JA FAZ.** Prévia, recusa motivada e emissão presentes. Registro de 29/12 aponta 173 desligados, 72 recusas. Exigência operacional da marca paga da 12 na empresa [nao verificado]. O veredito usa a competência da própria saída e a data inicial cadastrada. `app/docs/BACKLOG.md:1560`, `app/folha/views_rescisao.py:290`, `app/folha/services/rescisao_veredito.py:112`, `:191`.
- **O149 — JA FAZ / LISTA AO DP.** Restrição de vigência e lista nominal C1, com identificação do vínculo. Três casos históricos, resolução individual [nao verificado]. `app/escala/models.py:1308`, `app/escala/services/cadastro_realidade.py:330`.
- **O154 — JA FAZ.** Pesquisa pelo rótulo canônico e fallback numérico. Medição de 03/10, 310 modelos, `6x1` 73→130, `12x36` 42→125, `noturno` 3→48. `47` provado em fixture. `app/escala/views.py:601`.
- **O159 — JA FAZ / LISTA AO DP.** H06 removeu 720 fixo do nascimento. Falta nova sem minutos deriva da jornada. Positivos históricos continuam preservados e rateados. Medição antiga 90/1826 registros, 53 pessoas, 25 com desconto. `app/chamados/services/materializacao.py:1170`, `app/ponto/models.py:896`, `app/folha/export.py:99`, `app/docs/BACKLOG.md:1631`.
- **O167 — JA FAZ.** Os quatro registros usam `SoLeitura`, que veda inclusão, alteração, exclusão e deriva campos somente leitura do modelo. Selo existente. `app/core/admin.py:67`, `app/ponto/admin.py:38`, `app/escala/admin.py:32`, `app/colaboradores/admin.py:58`, `:73`, `app/core/tests/test_admin_so_leitura.py:73`.

Sondas exatas, referências adicionais e ressalvas de competência foram transmitidas ao agente principal. Nenhuma execução de produção ou escrita foi realizada.

## 01/01 15:35 · sessao bd32837c8977 · - · - · origem=Ronald (tmux)

- **F1 — FECHAR, absorvida pela O30 F3.** Prévia, CSV e ZIP existem. PDF com imagens, seleção individual e filtro por posto continuam ausentes. O30-F3-CONSTRUIR permanece aberta. `app/docs/BACKLOG.md:1502,2722`; `app/relatorios/views.py:350-400`.
- **O27/O33/O156 — JA FAZ.** O156 preserva o badge da folha e imprime rodapé somando os minutos exibidos, incluindo a parcela de folga. Smoke de 18/12: 48 cartões, sete com folga, zero divergência. `app/docs/BACKLOG.md:1628`; `app/relatorios/pdf_espelho.py:448,618-620,698-706`. Janeiro em andamento termina ontem. `app/relatorios/cartao_pela_celula.py:41-43`.
- **O45 — JA FAZ.** Ambos leem `espelho_do_colab`; o cartão restringe as datas abertas às linhas impressas. `app/ponto/services/espelho.py:1401-1422`; `app/relatorios/pdf_espelho.py:239-255,289-299`.
- **O51b — JA FAZ.** Colunas de atraso e antecipada leem `DiaPago`, com arredondamento visual diferente entre PDF e tela. Divergência atual de produção [nao verificado]. `app/ponto/services/dia_pago.py:994-1019`; `app/templates/ponto/espelho.html:310-314`; `app/relatorios/pdf_espelho.py:548-559,629-632`.
- **O155 — ESPERA PALAVRA.** Contagem atual usa a grade e pode divergir de `CelulaDia.trabalha`. O aval de 17/12 condicionava a troca à limpeza das células posteriores à demissão, mas o corte de 23/12 remeteu 214 células de quatro pessoas ao DP. Autoriza retomar somente o contador, mantendo o passivo no DP? `app/ponto/services/dia_pago.py:386-418`; `app/ponto/services/fechamento.py:1339-1365`; `app/docs/BACKLOG.md:1627`; `app/docs/CORTES.md:707,1615`.
- **O162 — ESPERA PALAVRA.** Ambos os rótulos ainda têm o defeito: `12x36 12x36` e `dia unico ou em aberto`. A fatia da gaveta em 31/12 proíbe texto novo e código de `app/ponto`. Autoriza acrescentar os dois rótulos à fatia da gaveta? `app/colaboradores/views.py:1103-1114`; `app/templates/ponto/partials/painel_ausencia.html:159`; `app/docs/CORTES.md:4847-4871`.

Sondas individuais comunicadas ao agente principal. Produção em dezembro e janeiro [nao verificado].

## 01/01 15:35 · sessao ee206ebb39bf · AEJ-GERADOR · verificador · origem=Code

RESUMO: bloqueia 3 | fila 11 | proximo: segunda volta do construtor | onde: app/ponto/views.py:274

**Bloqueios**

- **B1 — A confirmação ainda pode virar duas linhas.** A marca vence cinco minutos depois do início da confirmação. A janela da batida começa no horário colhido posteriormente pela triagem. Entre esses dois vencimentos, o mesmo pedido abre outra linha e pode receber `ja_registrada`. `app/ponto/views.py:275`, `app/ponto/services/triagem_batida.py:645,686`.
- A primeira confirmação, mesmo depois de cinco minutos, conserva o toque enquanto houver pendência. Duas abas simultâneas da mesma sessão com pendência também conservam. Depois do vencimento, a mesma página abre outra linha, comportamento expressamente confirmado pelo teste. `app/ponto/views.py:274-277`, `app/ponto/tests/test_livro_da_marcacao.py:188-190`.
- Sair e entrar novamente perde a marca da sessão. Reenviar a confirmação com CSRF válido abre outra linha para o pedido original. Reprodução completa [nao verificado]. `app/core/views.py:90`, `app/ponto/views.py:276`, `app/templates/ponto/triagem/turno_confirmar.html:8-13`.

- **B2 — A hora da batida mudou.** Colher `agora` antes do livro resolveu a demora artificial testada, mas antecipou também a hora em relação à leitura do corpo e às verificações anteriores da BASE. Um relógio de aparelho situado entre a captura nova e a antiga passa de hora válida para hora futura, mudando o timestamp efetivo. `app/api/views_core.py:401,519`, `app/api/views.py:423,540`, `app/api/hora_do_aparelho.py:141-153`.
- Isso pode mudar minuto, janela de repetição e timestamp devolvido. No navegador, a espera pelo INSERT continua anterior à captura de `agora`, podendo deslocar a batida e sua triagem. `app/api/views_core.py:540,816`, `app/ponto/views.py:277,289`, `app/ponto/services/triagem_batida.py:645`. Reprodução temporal [nao verificado].

- **B3 — Mesmo timestamp em duas chaves.** O valor JSON numérico `0` vira `hora_aparelho='0'` com `hora_lida=None`. Reenviado como texto `"0"`, vira epoch de 1970. As restrições são distintas e admitem as duas linhas. A janela de 48 horas não limita o livro. `app/api/hora_do_aparelho.py:75-80,107-121`, `app/ponto/livro_marcacao.py:33`, `app/ponto/models.py:132-136`. Reprodução no banco [nao verificado].

**O que fechou na volta**

- TRUNCATE recusado fora do banco de ensaio. UPDATE e DELETE continuam recusados pelo ORM e SQL. `bulk_update` passa pelo mesmo gatilho. `app/ponto/migrations/0084_livro_da_marcacao.py:5-8,40-46`, `app/ponto/tests/test_livro_da_marcacao.py:213-241`.
- Confirmação sucessiva imediata e captura da hora antes do livro passaram nos casos executados. Restam B1 e B2. `app/ponto/tests/test_livro_da_marcacao.py:130-143,172-190`.
- Férias, desligado, situação inválida, repetido, oposto colado, ISO/epoch e duas chegadas sem hora passaram. A chave única protege também entre processos. Teste simultâneo específico [nao verificado]. `app/ponto/tests/test_livro_da_marcacao.py:79-128`, `app/ponto/models.py:132-136`.
- As constantes preservam as portas e a paridade das funções. `app/api/views.py:25,424`, `app/api/views_core.py:16,402`.
- Placar fornecido: 716 testes nas cinco curas, um pulado. Os 28 defeitos plantados foram apanhados, incluindo o de paridade. `x_5_placar.txt:1-33` (anexo). [nao verificado]

**Fila**

- **F1 — Portas anteriores à função.** Além dos portões já destinados à parte 3, a credencial JWT revogada pode recusar um usuário já localizado. O limitador interno poupa as rotas críticas. A fila PWA reenvia a hora original pela API. A porta aposentada devolve 410. Uso residual e limites externos [nao verificado]. `app/api/credencial.py:190-202`, `app/core/service_class.py:16,70`, `app/static/pwa.js:153-187`, `app/ponto/views.py:439-449`.
- **F2 — Dois toques reunidos.** Relógio parado, mesma precisão temporal e horas ilegíveis com os mesmos primeiros 64 caracteres colidem pela chave aprovada. `app/ponto/livro_marcacao.py:33`, `app/ponto/models.py:132-136`.
- **F3 — Corpo e foto.** JSON malfeito preservou 400 e 403 na prova. JSON não dicionário continua alcançando o `.get` original. Corpo cortado, multipart, igualdade integral da foto e limites de tamanho [nao verificado]. `app/ponto/livro_marcacao.py:40-46`, `app/api/views_core.py:430-436`, `app/ponto/tests/test_livro_da_marcacao.py:152-162`.
- **F4 — Transação externa.** O atomic interno isola erros do INSERT, mas uma reversão externa também desfaz o toque. Ocorrência em produção [nao verificado]. `app/ponto/livro_marcacao.py:36-37`.
- **F5 — Exclusões e restauração.** IDs inteiros evitam cascata pelo livro. A reversão da migration remove a tabela. Ensaio de restauração com o gatilho e rotinas reais de mesclagem [nao verificado]. `app/ponto/models.py:121-122`, `app/ponto/migrations/0084_livro_da_marcacao.py:14,49-54`, `bin/sombra.sh:350-359`.
- **F6 — Falha e custo.** INSERT quebrado preservou a batida nas três portas e registrou ERROR. Três consultas comprovadas. O INSERT pode esperar pela transação concorrente. Tabela ausente, duração da trava e limite de 20 ms [nao verificado]. `app/ponto/tests/test_livro_da_marcacao.py:192-211,243-255`, `app/ponto/livro_marcacao.py:36-37`.
- **F7 — Contagens.** Um toque pode explicar várias batidas, ocultando faltas. Uma confirmação após 14 horas pode gerar falta aparente. Motivos usam o cadastro atual. São consultas em conjunto, mas o recorte diário não tem índice próprio de chegada. Custo com 30 mil batidas [nao verificado]. `app/ponto/livro_marcacao.py:62-87`, `app/ponto/models.py:138`.
- **F8 — Dado pessoal.** A linha possui IDs internos e canal. O campo de hora aceita texto arbitrário. A exceção inteira vai ao log com o ID do colaborador. Conteúdo pessoal efetivamente registrado [nao verificado]. `app/ponto/livro_marcacao.py:26-34`, `app/core/observ.py:73-91`.
- **F9 — Subida e volta.** A migration precede o HUP. Processos velhos ainda podem receber toques sem registrá-los durante a transição. Reverter apenas o código conserva a tabela. Ensaio efetivo de subida e volta [nao verificado]. `bin/deploy.sh:295,338`, `app/ponto/migrations/0084_livro_da_marcacao.py:14`.
- **F10 — Vigia.** Primeira meia-noite local após a migration comprovada na pista. Nesta peça as contagens ainda não chegam ao carimbo. Quando chegarem, o ESTADO comparará o censo com o esperado. Primeiro dia inteiro e aviso de sete dias [nao verificado]. `app/ponto/livro_marcacao.py:56-58`, `app/ponto/tests/test_livro_da_marcacao.py:298-305`, `app/chamados/management/commands/vigiar_fio_morto.py:288-314`, `bin/fio_estado.py:125-126`.
- **F11 — Teto e proibidos.** Pelo diff fornecido, 195 linhas de produto e 306 de teste. Dentro de 200/320. Nenhuma alteração nos arquivos proibidos aparece na peça anexada. Numstat contra o pai [nao verificado], pois a cópia não contém metadados Git. `x_1_peca.patch:1` (anexo), `x_2_construtor.md` (anexo). [nao verificado]

Produção, banco e logs [nao verificado].

## 01/01 15:35 · sessao 5e8250d8d083 · DESCARTADAS-SEM-LEITOR · verificador · origem=Code

RESUMO: verde | fila 4 | proximo: conferir publicação no ESTADO | onde: bin/fio_estado.py:191

1. **Número:** relógio adiantado, 47 horas, 48 horas exatas, retratada e competência entregue ficam fora. Três dias de atraso em competência aberta contam. Provado pelo placar e pelo teste em app/chamados/tests/test_batida_atrasada_no_vigia.py:18.
   - Sem hora do aparelho, a comparação SQL exclui a linha. app/chamados/services/vigia_fio.py:868.
   - Entrega revogada volta a contar. app/folha/export.py:766.
   - Empresa sem corte informado usa 21. app/ponto/janelas.py:62.
   - Na virada da competência e na saída da madrugada, prevalece o dia do turno reconhecido pelo juiz. app/ponto/turnos.py:3248, app/chamados/services/vigia_fio.py:871.

2. **None:** nenhuma batida apurável do recorte deve recebê-lo em uma leitura estável. O mapa começa com o dia civil de cada batida e recebe o dia do turno quando reclamado. Se vier None, `not None` inclui a batida. app/ponto/turnos.py:3250, app/chamados/services/vigia_fio.py:853,871.

3. **Custo:** uma consulta seleciona o recorte no banco, mais 3–4 consultas por batida candidata, 1–2 por competência distinta e até uma contagem final. Para 12 candidatas, até 74 consultas pela cadeia examinada. app/ponto/turnos.py:3301,3345,3358, app/escala/alimentacao.py:162, app/folha/models.py:305.
   - **Fila 1:** o histórico completo da pessoa é recarregado por candidata. O custo cresce com o recorte e com os históricos. Tempo real e plano SQL [nao verificado]. app/ponto/turnos.py:3301.

4. **ESTADO:** número positivo aparece em FORA DO ESPERADO. Zero fica registrado no carimbo e implícito no ESTADO. Cumpre a publicação pela convenção atual. **Fila 2:** tornar o zero explícito. bin/fio_estado.py:125,191.
   - Sem alarme novo, sem mudança no código de saída e sem identificação pessoal na nova saída ou no carimbo. app/chamados/management/commands/vigiar_fio_morto.py:88,256,304,325.

5. **Imports:** direção A16 respeitada. Os dois nomes de `ponto.turnos` existem na cópia. O módulo `hora_do_aparelho` carrega somente dependências padrão e Django no topo, sem ciclo novo identificado. app/chamados/services/vigia_fio.py:139,867, app/api/hora_do_aparelho.py:56, app/ponto/turnos.py:3126,3213. Versão efetivamente no ar [nao verificado].

6. **Dublês:** ambos executam o `handle` verdadeiro com o nome novo dublado. app/chamados/tests/test_e4a2_c5_memoria.py:132,139, app/core/tests/test_fio_mudo_placar.py:132,138,150.
   - Quatro pistas verdes e nove defeitos plantados pegos. Nenhum escape no placar. x_5_placar.txt:1–13.
   - **Fila 3:** d8 caiu pela catraca. Prova numérica específica do contador na virada e na revogação [nao verificado]. x_5_placar.txt:12.

7. **Teto:** anexo soma 15/15 linhas de produto e 25/25 de teste. Nenhuma alteração proibida aparece no patch fornecido. **Fila 4:** a cópia não possui metadados Git, portanto o numstat contra o pai e o teto de colunas independente ficam [nao verificado]. [nao verificado]

Número real das competências ainda abertas e publicação efetiva em produção [nao verificado].

_3000 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
