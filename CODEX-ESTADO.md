# CODEX-ESTADO

> Ultima resposta processada: **02/01/2027 07:15** · publicado em **02/01/2027 07:15** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 02/01 07:15 · sessao f6ec320e536f · ENTRADA-LOTE94-0201 · leitura · origem=Code

RESUMO: achado | proximo: nenhuma | onde: app/chamados/services/fio.py:538-544

**ENTRADA-LOTE94-0201 — 02/01/2027.** Os números abaixo seguem o anexo. As referências ao BACKLOG seguem a numeração da cópia. A identidade Git do hash e o estado atual de produção estão [nao verificado].

**Convenção das sondas:** executar separadamente para `(m,a) = (12,2026),(1,2027)`. `J(c)=janela_fechamento(m,a,c.empresa)`. Para um conjunto `S` de pares pessoa/dia, `N(S)=(len({p for p,d in S}),len(S))`. Na Gestão de campo, `D` contém as datas do mês civil. Todas as sondas ficam propostas, sem execução. `app/ponto/janelas.py:21-76`, `CLAUDE.md:261-267`.

## Entrada de cada linha

**2964 — FOLGA-NO-RESOLVER-DIA.** Ainda consta EM VOO, mas a cópia já oferece abono, exige motivo, resolve o dia e protege o Desfazer de mês trancado. Caso de teste de 23/12, jornada 08h–17h, falta de 480 minutos, passa a zero desconto com fechamento do fio. Produção [nao verificado]. `app/docs/BACKLOG.md:2959`, `app/ponto/services/veredito_celula.py:510-572`, `app/ponto/services/ausencia.py:1309-1328`, `app/ponto/tests/test_folga_no_resolver_dia.py:23-115`.
- Medida de 28/12 às 16h52: quatro colaboradores, 4.800 minutos na comp. 12. Teto consumido de uma volta, mais uma para Desfazer. Ronald marca o tipo no cadastro. Cruza calendário da PILULA, fechamento da PIRÂMIDE e modelo do AEJ. `app/docs/CORTES.md:3421-3435,3796`, `app/ponto/models.py:611-656`.
- Sonda da oferta atual: `N({(c.pk,d['data']) for c in Colaborador.objects.all() for d in contexto_calendario(c,{'modo':'competencia','mes':m,'ano':a},com_abono=True,datas_em_aberto=NAO_PERGUNTADO)['dias'] if d.get('abono_oferecido_no_dia')})`. `app/colaboradores/services/calendario.py:397-426,1054-1083`.
- **Troca de folga:** três dias na comp. 11, sete na 12. Só registro até novo pedido de Maurício. Sonda: no calendário da competência, ampliado seis dias nas pontas, contar pares com `status=='falta'` e outro dia `status=='folga_trabalhada'` da mesma pessoa a até seis dias. Mede candidatos. Alteração de escala exige `!`. **Ronald autoriza abrir a troca de folga por outro dia após pedido de Maurício?** `app/docs/CORTES.md:3431-3433`, `app/ponto/status_dia.py:142-160`, `CLAUDE.md:193-196`.

**2984 — O199.** O defeito permanece na cópia. A resposta `FOLGA_CONTESTA` pode ficar inválida e sem botão. A porta de aceite da folga já cadastrada também antecede a guarda de entrega. Caso de teste de 04/10, jornada 08h–17h, quatro perguntas, decisão em 07/10 às 15h. Código atual oferece zero botões nesse caminho, quando deveria oferecer uma decisão que resolvesse o dia. `app/chamados/services/fio.py:538-544`, `app/chamados/services/materializacao.py:1031-1034`, `app/chamados/services/validacao.py:555-579,807-813`, `app/chamados/tests/test_o199_aceite_de_folga_decide_o_dia.py:62-126`.
- Medida de 22/12 às 17h50: três botões mortos em 525. Pessoas e dias [nao medido]. Sonda `Q=PerguntaDisputa.objects.filter(conversa=False,resposta_colab='FOLGA_CONTESTA',respondida_em__isnull=False)` e `N({(p.colaborador_id,p.data_evento) for p in Q if p.data_evento and competencia_do_fato(p.disputa.colaborador,p.data_evento)==(m,a) and pergunta_viva(p) and not pode_validar_pergunta_no_fio(p,RespostaParaTela(p),estado_aplicacao_no_fio(p.disputa,p))})`. Sem dia fica em grupo separado. Conferir `checar_declaracao(...,tipo='folga')` para distinguir recusa legítima. `app/docs/BACKLOG.md:2979`, `app/chamados/models.py:3030-3077`, `app/ponto/services/fechamento.py:2015-2022`, `app/ponto/services/declarar_dia.py:135-160`.
- Cruza PIRÂMIDE, CENTRAL-RESOLVER e calendário. Teto de duas voltas mais uma esgotado. Dado de escala e competência entregue exigem `!`. Encerrada pela opção (b), até novo aval. **Ronald autoriza reabrir o Aceitar folga, com a guarda de dia e entrega antes do carimbo?** `app/chamados/services/resolver_caso.py:102-112`, `app/docs/CORTES.md:1469-1478`, `CLAUDE.md:193-196`.

**3009 — FECHAMENTO-ONDE-RESOLVER.** Fechada em 26/12. A Folha Gestão lê o retrato e oferece Resolver ou Ficha conforme permissão. A gaveta apresenta as portas aplicáveis. Ritmo diário dispensado pelo corte. Medida de 25/12 às 18h41: 581 colaboradores, zero minuto. Teto original de uma volta. Erro atual com dia e horário [nao verificado]. `app/docs/BACKLOG.md:3004`, `app/docs/CORTES.md:2137-2152`, `app/folha/views_gestao.py:260-270`, `app/templates/folha/_retrato_o_que_fazer.html:67-85`.
- Sonda do universo bloqueado: `L=recortar([l for ls in RetratoFolha.objects.filter(ano=a,mes=m).values_list('linhas',flat=True) for l in ls],{'f':['bloqueado']}); N({(l['colab'],d) for l in L for d in l.get('datas') or []})`. Pessoas com datas ausentes ficam separadas. Cruza gaveta e Resolver, já absorvido, sem nova volta. `app/folha/models.py:404-452`, `app/folha/retrato_folha.py:782-810`, `app/templates/folha/_gestao_lista.html:35-36`.

**3049 — CADASTRO X REALIDADE.** Atalho no Plano já existe. Conteúdo integrado segue registrado. A lista e o PDF próprios continuam disponíveis pela L-040. Impacto específico [nao medido], erro com dia e horário [nao verificado]. Cruza leitura de escala e motor, sem necessidade demonstrada de escrever vínculo. Teto novo ausente. `app/escala/views.py:521-523,937-958`, `app/docs/LEIS.md:90`, `app/docs/CORTES.md:4182-4204`.
- Sonda da lista atual: `P=set(dias_na_lista(lista()))|set(dias_da_pauta_dp(lista())); C=Colaborador.objects.select_related('empresa').in_bulk({c for c,d in P}); N({(c,d) for c,d in P if c in C and J(C[c])[0]<=date.fromisoformat(d)<=J(C[c])[1]})`. Mede o retrato disponível hoje. **Ronald autoriza integrar Cadastro x realidade ao Plano usando a lista única?** `app/escala/services/cadastro_realidade.py:1015,1417-1447`, `app/colaboradores/models.py:285,323`.

**3050 — CARTÕES EM LOTE.** Geração de PDF já funciona, formulário ainda tem apresentação própria. Dano da UI [nao medido], caso com dia e hora [nao verificado]. Cruza leitor de cartões do motor novo. Teto novo ausente. Registro de 30/12 até outra palavra. **Ronald autoriza adequar Cartões em lote ao padrão da casa?** `app/templates/relatorios/espelho_lote.html:5-80`, `app/relatorios/lote_espelho.py:188-258`, `app/docs/CORTES.md:4180`.
- Sonda `LoteEspelho.objects.filter(ano=a,mes=m).values('alvo','data_ini','data_fim','empresa_id','total','placar')`. Contar pares dos IDs em `alvo` nas datas solicitadas, usando a janela da empresa quando faltam datas. Lotes de empresa inteira têm `alvo=[]`, impossibilitando censo histórico completo. `app/relatorios/models.py:116-142`, `app/relatorios/lote_espelho.py:201-208`.

**3052 — EMOJI VIRA ÍCONE.** Inventário concluído em 31/12 às 10h57: 57 telas, 285 pontos, 71 arquivos. Ainda há emoji literal no fio, contrário à L10 da UI. Não existe medida fornecida de pessoas/dias, nem exemplo de uso com horário. Cruza abas da CENTRAL e supervisor. Cada tela espera sua autorização, sem teto global. Os modelos consultados não demonstram registro de impressão de emoji [nao verificado]. `app/docs/BACKLOG.md:3047`, `app/templates/chamados/fio_colaborador.html:119,130,214`, `app/docs/LEIS-UI.md:121`, `app/docs/CORTES.md:4180`.

**3073 — GESTÃO DE CAMPO PAINEL.** Fechada em 25/12. Painel, ligação, gaveta e PDF existem. O teste de 24–26/12 distingue atos às 09h de pessoa ligada e conta sem ligação, preservando a autoria. Sem erro atual provado nesse contrato. Medida de 24/12: 27 contas ativas, nenhuma ligada, zero minuto de folha. Smoke de Ronald pendente. `app/docs/BACKLOG.md:3068`, `app/docs/CORTES.md:1940-1943`, `app/core/tests/test_painel_campo.py:586-600`.
- Sonda `N({(p,d) for d in D for (t,p),x in dia_a_dia(d).items() if t=='pessoa' and (x['atos'] or x['efeitos'])})`. Cruza estrutura compartilhada com GESTÃO-DE-CAMPO-CELULAR e gaveta do posto. Teto original duas voltas, ampliado para três escritas no dia da conta, dispensa até 26/12 às 18h58. `app/core/atos_de_gestao.py:703-747`, `app/core/views_gestao_campo.py:29-56`, `app/docs/CORTES.md:1950-1952,2002-2009`.

**3074 — APP RECEBE A TELA.** Fechada em 24/12 às 21h46. Ambos os kernels chamam `tela_do_app`. Android 35 reconhecido pelo User-Agent. Em teste com duas batidas em 24/12, a última saída às 12h resulta corretamente em “Última batida: saída às 12:00”. Smoke do app real [nao verificado]. Impacto registrado zero minuto, teto duas voltas, dispensa até 26/12 às 18h58. `app/api/views.py:395-397`, `app/api/views_core.py:373-375`, `app/core/utils.py:68-80`, `app/api/tests/test_painel_do_app.py:214-233`, `app/docs/CORTES.md:1958-1972`.
- Sobra relacionada: o horário no ícone Escala usa o modelo, enquanto Minha Escala lê o dia da célula. A divergência ainda é possível. Sonda `N({(v.colaborador_id,d) for v in EscalaColaborador.objects.filter(ativa=True).select_related('colaborador__empresa','tipo_escala') for d in D if v.eh_dia_trabalho(d) and v.tipo_escala.marcos_do_dia(d)[:2]!=v.marcos_do_dia(d)[:2]})`. Mede candidatos com vínculo atual, uso histórico [nao medido]. Cruza PIRÂMIDE e motor novo. Saldo separado. `app/docs/BACKLOG.md:3070`, `app/api/views_core.py:252-280`, `app/escala/views.py:50-64`, `app/escala/models.py:1368-1404`.

## 3076 — saldo do painel, item por item

Sondas comuns: `V= _com_agendamento(LogAuditoria.objects.filter(modelo='Ausencia',acao='criar',valor_depois__tipo='ferias',criado_em__date__in=D))`. Para cada registro, a pessoa autora vem de `LigacaoConta` pelo mesmo `usuario_id`, `inicio<=criado_em` e `fim` nulo ou maior que `criado_em`. Conta sem titular fica separada. `app/core/models.py:349-370`, `app/colaboradores/models.py:672-705`, `app/core/atos_de_gestao.py:559-575,640-655`.

- **P1 F1:** corrigido, POST gravado e falha de releitura têm mensagens distintas. **F3:** absorvido pela habilitação da conta pela própria tela. **F4:** cartão mostra situação, gaveta ainda pode mostrar somente “Acesso bloqueado” para pessoa afastada. Exposição atual `supervisores(postos_com_equipe())`, filtrando `situacao` e `motivo` preenchidos. Uso e histórico de erros da UI [nao medido]. `app/templates/core/partials/_supervisores_script.html:181-206`, `app/core/views_supervisao_campo.py:46-90,210-254`, `app/templates/core/partials/_supervisor_gaveta.html:5`, `app/docs/CORTES.md:3656-3663`.
- **P1 F5:** quatro provas pendentes na próxima fatia. Conteúdo individual [nao verificado]. **F8:** ligação protegida por trava, restrição e idempotência. Sem produtor mostrado. Sonda de candidatos `LigacaoConta.objects.filter(inicio__date__in=D).values_list('usuario_id','colaborador_id','inicio')`, agrupada por conta e milissegundo. Não detecta cliques absorvidos. **N1:** eventual retirada da tabela em revert exige migration e `!`. `app/docs/BACKLOG.md:3071`, `app/colaboradores/services/estrutura.py:549-568`, `app/colaboradores/models.py:672-705`.
- **P2 exclusão de período:** ainda erra. No cenário de 23/12 às 09h, lançamento de 15 dias de férias, cancelar às 11h preserva um ato. Excluir depois o período cancelado faz a prova do agendamento desaparecer e o ato cair de um para zero. Certo seria preservar um. Produção [nao medido]. Sonda `V.filter(agendamento__isnull=False).exclude(agendamento__in=AgendamentoFerias.objects.values('pk'))`, contando titulares/dias pelo vínculo histórico. `app/core/tests/test_painel_campo.py:446-454,514-519`, `app/ferias/services.py:881-894`, `app/core/atos_de_gestao.py:323-326,559-575`.
- **P2 borda de 30 segundos:** teste lido confirma inclusão aos 30s e exclusão aos 31s. Zero caso informado. Sonda de candidatos: em `V`, comparar `criado_em` com `AgendamentoFerias.criado_em` do mesmo `agendamento` e `agendado_por_id=usuario_id`, filtrando diferença entre 30 e 31 segundos. `app/core/tests/test_painel_campo.py:533-545`, `app/ferias/models.py:313-335`.
- **P2 trilha anterior a 14/11:** ainda encolhe. Teste simula lançamento às 09h de 15 dias, 04–18/01, que cai para 12 e depois sete dias após mudança das ausências. Certo seria conservar os 15. Sonda de oportunidade `LogAuditoria.objects.filter(modelo='AgendamentoFerias',acao='editar',criado_em__date__in=D)` cruzada com `AgendamentoFerias.criado_em__date__lt=date(2026,11,14)`, pelo `objeto_id`. Contagem exata perdida quando a chave antiga desaparece [nao medido]. `app/core/tests/test_painel_campo.py:521-531`, `app/core/atos_de_gestao.py:559-575`, `app/ferias/views.py:708-748`.
- **P2 provas:** solicitação aprovada, lote, gozo histórico, cron e própria conta por `editar_agendamento` seguem para a dona. Há prova de edição por outra conta e pela própria conta em outra porta. Cobertura restante [nao verificado]. `app/core/tests/test_painel_campo.py:496-513`, `app/docs/BACKLOG.md:3071`.
- **Dia F1:** filtro ainda omite férias sem prova. Zero em 645 conta-dias de 120 dias. Sonda `V.filter(do_agendamento=False)` por conta e dia, consultando `dia_a_dia(d,('conta',u))` e contando os casos sem `atos`, `efeitos` nem `por_pessoa`. `app/core/atos_de_gestao.py:323-326,721-740`, `app/docs/BACKLOG.md:3071`.
- **Dia F2:** contagem por conta correta, frase pode ser mais explícita. Em teste, 23/12 às 09h conta uma atividade e às 14h–15h conta duas. Sonda em `dia_a_dia(d,('conta',u))` com `por_pessoa` preenchido. **F3:** há prova parcial de efeitos do sistema, prova do nome com marcação [nao verificado]. Sonda dos dias com `atos` e `efeitos` positivos na mesma pessoa. `app/core/views_painel_campo.py:144`, `app/core/tests/test_painel_campo.py:633-655`, `app/core/atos_de_gestao.py:718-740`.
- **Dia F4:** ainda arredonda. Exemplo lógico, desligar às 00:00:30 apresenta “até 00:00”, embora tenham decorrido 30 segundos. Produção [nao medido]. `N({(l.colaborador_id,timezone.localdate(l.fim)) for l in LigacaoConta.objects.filter(fim__date__in=D,colaborador_id__isnull=False) if time(0)<timezone.localtime(l.fim).time()<time(0,1)})`. `app/core/atos_de_gestao.py:679-685`, `app/colaboradores/models.py:672-686`.
- **F6:** diagnóstico ainda duplica o juiz de perfil e pode classificar conta de campo como admin. Sonda atual `N` não é possível por dias, pois histórico de execução [nao verificado]. Contar usuários de colaboradores cujo resultado da expressão na linha 53 difere de `is_admin_user(u)`. Fatia ESMERIL-V2. `app/colaboradores/management/commands/diagnostico_login.py:53`, `app/api/login_helpers.py:95-105`, `app/docs/BACKLOG.md:3071`.

O saldo cruza GESTÃO-DE-CAMPO-CELULAR pela estrutura, CENTRAL pela gaveta Histórico, PIRÂMIDE pelas férias e AEJ pelo modelo de ligações. O corte de 25/12 permitiu retirar peças de tela enganosas, com teto original de três escritas. Novas escritas de vínculo ou migration exigem `!`. Os demais tetos novos estão [nao verificado]. `app/core/views_gestao_campo.py:29-56`, `app/templates/chamados/painel_gestao.html:373`, `app/docs/CORTES.md:2002-2009`, `CLAUDE.md:193-196`.

**3119 — PERGUNTA CHEGOU E VIU.** Fechada em 26/12. Guarda uma linha por pergunta, primeira chegada e primeira exibição. No caso do corte, chegou às 07h03 e exibição com relógio às 07h02 resulta corretamente nas duas horas às 07h03. A migração já existe. Medida registrada de 25/12 às 19h28: 553 colaboradores, zero minuto. Primeiras duas linhas em 26/12 às 11h22min09s. `app/chamados/models.py:5637-5643`, `app/chamados/services/pergunta_no_aparelho.py:40-56`, `app/docs/CORTES.md:2175-2193,2321-2328`, `app/docs/BACKLOG.md:3114`.
- Sonda por empresa `P=PerguntaDisputa.objects.filter(colaborador__empresa=e,data_evento__range=janela_fechamento(m,a,e)); T=PerguntaNoAparelho.objects.filter(pergunta_id__in=P.values('pk'))`. Aplicar `N` aos pares `pergunta__colaborador_id,pergunta__data_evento` de `T`, de `T.filter(viu_em__isnull=False)` e de `T.filter(viu_em__lt=F('chegou_em'))`. Medir tempo de `/api/me/` com volume permanece [nao medido]. Para isso o corte pede log de acesso. Cruza leitores da CENTRAL e Gestão de campo. Teto original e voltas adicionais já consumidos. `app/chamados/models.py:3030-3077,5637-5643`, `app/core/views_gestao_campo.py:188`, `app/chamados/services/fio.py:769`, `app/docs/CORTES.md:2193,2254-2265,2321-2328`.

## Fecho

| BACKLOG do anexo | Item | Saída | Motivo | Onde |
|---|---|---|---|---|
| 2964 | Abono e Desfazer | JA FAZ | Caminhos implementados na cópia | `app/ponto/services/veredito_celula.py:510` |
| 2964 | Troca de folga | ESPERA PALAVRA | Corte exige novo pedido | `app/docs/CORTES.md:3431` |
| 2984 | Aceitar folga | ESPERA PALAVRA | Encerramento exige aval novo | `app/docs/CORTES.md:1469` |
| 3009 | Onde resolver | JA FAZ | Absorvida pela Folha Gestão | `app/docs/BACKLOG.md:3004` |
| 3049 | Cadastro x realidade | ESPERA PALAVRA | Integração somente registrada | `app/docs/CORTES.md:4182` |
| 3050 | Cartões em lote | ESPERA PALAVRA | Nova autorização de tela | `app/docs/CORTES.md:4180` |
| 3052 | Inventário de emojis | FECHAR | Lista entregue, cura pelas donas | `app/docs/BACKLOG.md:3047` |
| 3073 | Painel | JA FAZ | Implementado, smoke pendente | `app/docs/BACKLOG.md:3068` |
| 3074 | Tela do app | JA FAZ | Servidor implementado, smoke pendente | `app/api/views_core.py:373` |
| 3076 | P1 F1 | JA FAZ | Mensagem distingue gravação de releitura | `app/templates/core/partials/_supervisores_script.html:181` |
| 3076 | P1 F3 | JA FAZ | Absorvido pela habilitação de conta | `app/core/views_supervisao_campo.py:210` |
| 3076 | P1 F4 | FECHAR | Gaveta parcial, dano em produção desconhecido | `app/templates/core/partials/_supervisor_gaveta.html:5` |
| 3076 | P1 F5 | FATIA DE GESTÃO-DE-CAMPO | Provas da próxima fatia | `app/docs/BACKLOG.md:3071` |
| 3076 | P1 F8 | FECHAR | Sem produtor, ligação protegida | `app/colaboradores/services/estrutura.py:549` |
| 3076 | N1 | ESPERA ! | Condicional a revert com migration | `app/colaboradores/models.py:672` |
| 3076 | P2 excluir período | FECHAR | Sem incidência comprovada em produção | `app/core/atos_de_gestao.py:559` |
| 3076 | P2 30 segundos | JA FAZ | Borda testada, zero casos | `app/core/tests/test_painel_campo.py:533` |
| 3076 | P2 trilha antiga | FECHAR | Incidência desconhecida | `app/core/tests/test_painel_campo.py:521` |
| 3076 | P2 cinco provas | FATIA DE GESTÃO-DE-CAMPO | Cobertura pertence à dona | `app/docs/BACKLOG.md:3071` |
| 3076 | Dia F1 | FECHAR | Zero em 645 conta-dias | `app/docs/BACKLOG.md:3071` |
| 3076 | Dia F2 | FECHAR | Contagem correta, sem dano medido | `app/core/atos_de_gestao.py:718` |
| 3076 | Dia F3 | FATIA DE GESTÃO-DE-CAMPO | Completar provas na dona | `app/core/tests/test_painel_campo.py:649` |
| 3076 | Dia F4 | FECHAR | Arredondamento sem incidência medida | `app/core/atos_de_gestao.py:679` |
| 3076 | F6 | FATIA DE ESMERIL-V2 | Juiz duplicado já encaminhado | `app/docs/BACKLOG.md:3071` |
| 3119 | Chegou e viu | JA FAZ | Registro e leitores implementados | `app/chamados/services/pergunta_no_aparelho.py:40` |
| 3119 | Medida de volume | FATIA DE PERGUNTA-CHEGOU-E-VIU | Medição pendente, cura ainda sem indicação | `app/docs/BACKLOG.md:3114` |

**Nenhuma obra independente abre.** Os defeitos demonstrados aguardam palavra, possuem dona ou carecem de incidência em produção que justifique construção. Não há pedido de construtor a emitir pela ENTRADA-DE-OBRA. `CLAUDE.md:261-283`.

## 02/01 07:14 · sessao 551e71f6bb9e · ENTRADA-LOTE96-0201 · leitura · origem=Code

RESUMO: achado | proximo: nenhuma | onde: app/templates/chamados/partials/_resolver_pessoa.html:35

As 12 entradas estão na cópia, deslocadas seis linhas em relação ao anexo. Usei a numeração original abaixo. O hash não pôde ser confirmado por Git [nao verificado].

**Critério comum:** abaixo de dez pessoas, sem dinheiro exportado errado, vale saída simples. Sem medida e sem teto, nenhuma obra independente abre. Alteração de escala, vínculo, motor v2 ou gravado exportado exige `!`. CLAUDE.md:193-195,255-283.

**Sondas B:** executar separadamente para `(mes,ano)=(12,2026),(1,2027)`, respeitando `janela_fechamento(mes,ano,empresa)`. Em cada conjunto `P` de pares `(colaborador_id,dia)`, contar `len({c for c,d in P}), len(P)`. Todos os resultados contemporâneos seguem [nao medido]. app/ponto/janelas.py:66, app/docs/LEIS.md:61.

## Entrada das 12 linhas

**3542 — UI-ESCALA-REQUADRO**

- (0–3/A) A gaveta ganhou a VINCULAR-UI em 31/12, mas ainda mostra plantões, batidas e furos sem distinguir vigências por escala. Exemplo sintético: escala A 08–17 até 09/12, B 07–19 desde 10/12. Hoje zero legendas de períodos, pedido exige duas. Dano real [nao medido]. app/docs/BACKLOG.md:3037,3536, app/templates/colaboradores/partials/_calendario_fase.html:5-25, app/escala/services/fase_na_tela.py:200-234.
- B. Para cada `c` de `universo_da_competencia(mes,ano)`, formar pares `(c.pk,d)` na janela, chamar `vinculos_dos_dias(pares)` e contar pessoas com dois ou mais valores distintos de `e.tipo_escala_id if e else None`, incluindo dias descobertos. Conta exposição potencial. app/ponto/services/fechamento.py:511, app/escala/alimentacao.py:354-380, app/escala/models.py:1131-1140.
- (4–6) Cruza o juiz consumido pelo O280 e calendário da PILULA. N=8 registrado, voltas [nao verificado]. META-18 venceu em 18/11 e o corte posterior do Plano omitiu o requadro. Liberação nominal [nao verificado]. FECHAR pela ausência de dano medido. app/ponto/calculador/cadastro.py:40, app/colaboradores/services/calendario.py:609, app/docs/BACKLOG.md:3526,3536, app/docs/CORTES.md:877,4206.

**3543 — UI-ESCALA-REQUADRO-ESPELHO**

- (0–3/A) Ainda há defeito de projeção. A tela lê o vínculo diário, mas o PDF usa a escala do fim da competência para o previsto das linhas. Exemplo sintético: turno de 01/12 sob A 08–17, escala final B 07–19. PDF imprime 07–19, deveria imprimir 08–17. Faixa e legenda continuam ausentes. Dano real [nao medido]. app/ponto/services/espelho.py:284, app/relatorios/pdf_espelho.py:249,621-627, app/docs/LEIS.md:87.
- B. Usar a sonda de 3542 e restringir `P` aos dias com `turnos` de `espelho_do_colab(c,hoje,ini,fim,agora=agora,periodo_exato=True)['dias']` em que o horário do vínculo diário difere do vínculo final. app/ponto/services/espelho.py:1293, app/relatorios/pdf_espelho.py:242-259.
- (4–6) Cruza a revisão do espelho da AEJ-GERADOR. Complemento somente depois do requadro. Teto próprio [nao verificado], proponho uma volta visual dentro da dona. Corte AEJ-PORTARIA-671-DOSSIE-3112-1855 exige outra palavra. **Autoriza incluir o previsto diário e a faixa de escala na fatia do espelho da AEJ?** app/docs/BACKLOG.md:2940,3537, app/docs/CORTES.md:4962-4966.

**3550 — RAIZ-DA-DISPUTA-F0-CASO-7279**

- (0–3/A) F0 entregue em 11/11 e reconferida em 18/11. Caso histórico: disputa 7279, chamado 33492, seis perguntas de 22/10 a 03/11. A emissão ainda agrega por colaborador. O fechamento consulta o juiz das perguntas vivas e respostas sem veredito. Encerramento correto desse caso e horário [nao verificado]. app/docs/RELATO-ARQUIVO.md:46704, app/docs/BACKLOG.md:2656,3544, app/chamados/services/disputa_emissao.py:579-618, app/chamados/models.py:2154-2163.
- B. `DisputaSupervisao.objects.filter(fechada_em__isnull=True,perguntas__data_evento__range=(ini,fim)).distinct().prefetch_related('perguntas')`. Contar separadamente disputas com múltiplas datas e aquelas para as quais `d.pode_fechar(perguntas=list(d.perguntas.all()))` é verdadeiro. Mapear os pares das perguntas na janela. app/chamados/models.py:1987-2006,2154-2163,3040-3061.
- (4–6) A leitura já faz. Qualquer cura pertence à RAIZ F1, cruza PIRAMIDE em `app/chamados/juizes.py:963`. Zero voltas para F0. F1 espera aval próprio após F5, cadeia e feriado. app/docs/CORTES.md:978-983.

**3554 — HJ-068**

- (0–3/A) Parcialmente resolvido. O contador já usa a fila acionável: no teste, dois ativos e um resolvido dão corretamente 2. O fio ainda desenha chamados encerrados junto dos demais. Dia, horário e dano de produção [nao verificado]. app/chamados/tests/test_fio_contador_ativos_pela_fila.py:43-65, app/chamados/views.py:1088-1096, app/templates/chamados/partials/modal_fio.html:69-80.
- B. `ChamadoColaborador.objects.filter(status_local__in=ENCERRADOS).select_related('colaborador__empresa','celula')`. Recortar pelo `dia_do_fato(ch,estruturado=True)` e comparar com `qs_na_fila()`. Contar pares encerrados que seriam retirados do fio. app/chamados/models.py:52-67, app/chamados/juizes.py:92, app/chamados/services/painel.py:162.
- (4–6) Cruza CENTRAL-DE-ACAO-LISTA-F5 em `app/chamados/views.py:1088`. Zero voltas agora, FECHAR. Aval de 11/11 consta no registro, literal específico no CORTES [nao verificado]. app/docs/PROMPTS.md:2125, app/docs/BACKLOG.md:3548.

**3558 — HJ-074 / FERIADO-ESCALA**

- (0–3/A) Absorvida em 11/12 pela FERIADO-USA-A-LEI-DE-1609. Em 02/11 col148 foi cobrado. Registro de 13/11: 26 cobrados, 16 vínculos 5x2. Hoje vínculo novo comercial nasce com regra de folga, salvo declaração do posto e regra do cargo. Legado exige conferência. Horário e minutos [nao verificado]. app/docs/BACKLOG.md:746,3552, app/escala/models.py:1155-1188.
- B. `qs_vivos(_base=ChamadoColaborador.objects.filter(modulo_origem='batida_ausente'))`. Para cada chamado, obter `d=dia_do_fato(ch,fortes=True)` e vínculo `e` por `vinculos_dos_dias`. Reter `e.tipo_escala.tipo_ciclo=='5x2'`, `e.trabalha_em_feriado`, `not e.padrao_trabalha_em_feriado(e.tipo_escala,e.posto,cargo=ch.colaborador.cargo)` e `eh_feriado(d,lugar_do_vinculo(e))`. Conta cadastro candidato, sujeito à conferência do DP. app/chamados/models.py:52-67, app/escala/models.py:1164, app/core/feriados.py:101,124.
- (4–6) LISTA AO DP pela porta existente. Cruza PIRAMIDE/precedência e O280 se mexer no cálculo. Zero voltas. Gravar correção dos vínculos requer `!`. app/escala/models.py:1190-1204, app/colaboradores/services/vinculo.py:977-1024, app/ponto/precedencia.py:440-446, CLAUDE.md:193.

**3561 — HJ-058 / HEIC**

- (0–3/A) O30-F3 passou a exigir Abrir anexo. Hoje a porta reconhece HEIC pelo conteúdo, serve MIME correto, conserva o arquivo e mostra aviso Abrir/Baixar. O registro de 13/11 traz um caso em 06/11 e quatro no total. Hora e falha atual [nao verificado]. app/docs/BACKLOG.md:2722,3555, app/ponto/services/ausencia.py:893-925, app/ponto/views.py:2156-2173, app/templates/ponto/partials/painel_ausencia.html:112-120.
- B. `Ausencia.objects.filter(data__range=(ini,fim)).select_related('documento_referencia','colaborador__empresa')`. Contar pares para os quais `(a.documento_referencia or a).tipo_real=='heic'`. Mede anexos expostos, sem medir falha do navegador. app/ponto/models.py:781-824,886-896.
- (4–6) JA FAZ pela saída mais recente. Zero voltas. A antiga conversão JPEG dependeria de nova palavra para a parte de tela da UI-ANEXO-AUSENCIA, que cruza PILULA e Resolver. app/docs/CORTES.md:4180, app/templates/chamados/partials/_resolver_pessoa.html:98.

**3573 — JORNADA-FORA-DA-ESCALA**

- (0–3/A) Lei ainda por decidir. No cadastro de teste de 15/11, escala 08–17, expiração às 21h, entradas às 21:36 e 21:49: duas abertas expiradas, realizado zero. Reconhecer uma jornada nova é a decisão pendente. Resposta Y [nao verificado]. app/docs/RELATO-ARQUIVO.md:45611, app/ponto/turnos.py:2100-2134,2672-2702.
- B. `batidas_apuraveis(None).filter(tipo='E',origem='app')`. Recortar pelo `dia_do_turno_da_batida(b.colaborador,b)`. Estratificar a classe devolvida por `detectar_batida_fora_escala(b.colaborador,b.timestamp,b.tipo,batida=b)`. Para expirada ao nascer, ler `turnos_do_colab(c,d,d,ate=b.timestamp)` e comparar a entrada do turno com `expiracao_da_aberta(t,ec.tipo_escala if ec else None)`. app/ponto/models.py:27-50, app/ponto/turnos.py:1993,2116,3126,3213, app/chamados/detector_anomalias.py:126.
- (4–6) Cruza O280 e PIRAMIDE por `app/ponto/turnos.py`. Zero voltas. L-117 e DIA-FECHA-PELO-CADASTRO-2912-0145 mantêm a espera. **Uma entrada fora da escala ou após a expiração deve abrir jornada reconhecida antes da autorização do DP?** app/docs/LEIS.md:140, app/docs/CORTES.md:3691-3705.

**3587 — ORIGEM-DISPUTA-NAO-DECLARADOS-VAZIO**

- (0–3/A) O trecho `NAO_DECLARADOS={}` ainda existe no teste antigo, mas o código atual lê `Batida.ORIGEM_CHOICES`. O teste de 11/09 às 07:00 com origem desconhecida exige mostrar o próprio valor e a procedência. S84 pousou em 13/12; registro anterior de 1.019 batidas de 177 pessoas. Outro valor desconhecido [nao medido]. app/chamados/tests/test_e4c_f8_sem_banco.py:125, app/ponto/services/procedencia_batida.py:28-31, app/ponto/tests/test_procedencia_batida.py:125,173-177, app/docs/BACKLOG.md:1894.
- B. `Batida.objects.exclude(origem__in=dict(Batida.ORIGEM_CHOICES)).select_related('colaborador__empresa')`, recortar pelo dia da batida atribuído pelo juiz; contar as origens desconhecidas por pessoa/dia. app/ponto/models.py:17-50, app/ponto/turnos.py:3213.
- (4–6) FECHAR. Prova equivalente presente. Zero voltas. Mudança do modelo cruzaria AEJ-GERADOR. Corte específico adicional [nao verificado].

**3591 — INTERVALO-RELEITURA-CLASSES-CONSERVADAS**

- (0–3/A) D10 era da cópia f20c: releitura T300 e motor T360. O corte encerrou aquela sequência sem pouso. Os dois testes citados não foram localizados. O teste atual de 06/11, escala 07–19, entrada 10:30 e saída 15:30, exige corretamente 300 min e zero desconto pela L-084. A releitura é caminho de ensaio. app/docs/RELATO.md:6872, app/docs/CORTES.md:1206, app/ponto/tests/test_v3_l084_turno_fechado.py:97-107, app/ponto/calculador/periodo.py:542-550.
- B. Para cada pessoa do universo, `au=autoridade_do_periodo(c,ini,fim,competencia=(ano,mes))`, `r=au.resultado`. Fotografar `minutos_trabalhados` e `intra_descontada` de `r.periodos+r.periodos_ft` pelo mapa `r.dia_da_jornada`. Comparar depois de `reler(r,lambda d:regua_do_dia(c,d,au.tipo_escala),marcos=marcos_por_dia(c,r,ini,fim,celulas=au.celulas),fora_por_lei=motivo_nao_julga_pontualidade(au.motor),parciais_por_dia=parciais_com_ponta_por_dia(c,ini,fim))`. Contar pares divergentes e minutos. app/ponto/services/espelho.py:1057, app/ponto/calculador/periodo.py:515,542, app/ponto/motor_calculo_v2.py:306-325.
- (4–6) FECHAR a D10. O caso vizinho de realizado 240 em vez de 300 fica na bateria O280, fatia da pausa. Zero voltas independentes. Alterar v2 exige `!`. app/ponto/tests/test_v3_l084_turno_fechado.py:144-152, app/docs/CORTES.md:3931, CLAUDE.md:123.

**3595 — ABONO-APAGAR-X-BACKFILL**

- (0–3/A) Risco ainda presente na chamada avulsa. Exemplo hipotético de 15/12 às 12h: apagar encontra zero linhas e retorna 0; backfill vincula uma ausência concorrente; sobra uma linha onde deveriam sobrar zero. Remarcação e cancelamento normais serializam os donos. Caso real [nao verificado]. app/ponto/services/ausencia.py:1735-1753,1929-1975, app/ferias/services.py:636-748.
- B. `D=dict(vincular_ausencias_ferias(aplicar=False)['vincular'])`; `G=set(Ausencia.objects.filter(tipo='ferias',agendamento_ferias_id__in=D.values()).values_list('agendamento_ferias_id',flat=True))`; contar `Ausencia.objects.filter(pk__in=[aid for aid,gid in D.items() if gid not in G])` por pessoa/data. Conferir resíduos por `ferias_espelho_x_agendamento()`. A corrida passada carece de trilha para identificação causal. app/ponto/models.py:781,827, app/ferias/services.py:135-167.
- (4–6) FECHAR sem dano provado. Se houver divergência, lista ao DP já existe. Cruza PIRAMIDE/ferias e fechamento. Zero voltas. O corte de 20/12 liberou o pouso da ABONO, sem autorização específica destes resíduos. app/docs/CORTES.md:1185, app/docs/BACKLOG.md:2360.

**3596 — ABONO-TESTE-CORRIDA-SEM-LAVRA** [nao verificado]

- (0–3/A) Lacuna de teste permanece. Relógio congelado em 15/12 às 12h, férias de 16 a 20/12, cinco dias futuros. A prova verifica travas e invalidação, porém o cartório retorna antes de lavrar dia futuro. Lavra efetiva exercitada: zero. Dano real [nao verificado]. app/ponto/tests/test_abono_a4_portas.py:356,521-531,598-651, app/ponto/services/cartorio.py:2423-2445.
- B. `Ausencia.objects.filter(tipo='ferias',status='aprovada',data__lt=date(2027,1,2))`, recortar pela janela e contar pares com `CelulaDia.objects.filter(colaborador_id=a.colaborador_id,data=a.data,julgada_em__isnull=False).exists()`. Para sintomas, comparar `DiaPago` da competência, `tipo='dia',versao='motor'`, com `por_dia_da_grade(grade_do_fechamento(f))`. Sonda detecta exposição e divergência, autoria da corrida [nao verificado]. app/ponto/models.py:339-383,781, app/escala/models.py:1976-2077, app/folha/export.py:390, app/ponto/services/dia_pago.py:386.
- (4–6) FECHAR. Teste adicional cabe na bateria da dona se houver caso. Cruza PIRAMIDE/ferias/cartório/fechamento. Zero voltas agora. Corte da ABONO já cumprido. app/docs/CORTES.md:1185.

**3599 — RESOLVER-CALENDARIO-SOBRA-NO-CELULAR**

- (0–3/A) Defeito confirmado pelo código e pelo relato de 30/12. Em 375 px, a grade exige 7×58 + 6×2 = 418 px, excedendo a tela em pelo menos 43 px. Deveria caber na gaveta. Dia de HE, horário e quantidade de pessoas afetadas [nao verificado]. app/docs/BACKLOG.md:3593, app/templates/chamados/partials/_resolver_pessoa.html:32-45.
- B. `H=pendentes_por_competencia(Empresa.objects.all(),date(2027,1,2))`; `resolver.casos_de_he(H)`, agrupar por `competencia_he`, contando `(caso['colab'].pk,caso['dia'])`. Para todos os dias apresentados na grade, usar `resolver_he.calendarios(H,c)` e suas chaves `dias`. A consulta mede pessoas potencialmente expostas, uso real a 375 px [nao verificado]. app/chamados/services/resolver.py:73-92, app/chamados/services/resolver_he.py:21-36, app/ponto/services/gestao_he.py:502, app/inteligencia/models.py:81-96.
- (4–6) Cruza CENTRAL-DE-ACAO-LISTA-F5, em `app/chamados/views_resolver.py:613` e sua gaveta. Proponho uma volta, só tela. QUADRO-DAS-TELAS-3012-1506 exige outra palavra, antes de abrir aos supervisores. **Autoriza corrigir o calendário da Resolver a 375 px?** app/docs/CORTES.md:4180.

## Fecho

| Linha anexo | Item | Saída | Motivo | Arquivo:linha |
|---|---|---|---|---|
| 3542 | Requadro | FECHAR | Sem dano medido | app/docs/BACKLOG.md:3536 |
| 3543 | Espelho | ESPERA PALAVRA | Espelho da AEJ aguarda autorização | app/docs/CORTES.md:4966 |
| 3550 | F0 disputa | JA FAZ | Censo entregue | app/docs/BACKLOG.md:2656 |
| 3554 | HJ-068 | FECHAR | Contador corrigido, histórico separado sem dano medido | app/chamados/tests/test_fio_contador_ativos_pela_fila.py:43 |
| 3558 | HJ-074 | LISTA AO DP | Cadastro corrigível pela porta existente | app/colaboradores/services/vinculo.py:977 |
| 3561 | HJ-058 | JA FAZ | HEIC reconhecido e disponível para abrir | app/ponto/services/ausencia.py:893 |
| 3573 | Jornada | ESPERA PALAVRA | Lei de reconhecimento pendente | app/docs/LEIS.md:140 |
| 3587 | Origem | FECHAR | Teste equivalente presente | app/ponto/tests/test_procedencia_batida.py:173 |
| 3591 | Intervalo | FECHAR | Cópia encerrada, T300 já coberto | app/docs/CORTES.md:1206 |
| 3595 | Abono corrida | FECHAR | Chamada avulsa sem dano comprovado | app/ponto/services/ausencia.py:1743 |
| 3596 | Abono teste | FECHAR | Lacuna de teste sem dano demonstrado | app/ponto/tests/test_abono_a4_portas.py:521 |
| 3599 | Calendário | ESPERA PALAVRA | Corte exige autorização expressa | app/docs/CORTES.md:4180 |

**Nenhuma obra independente abre.** Nenhum pedido de construtor cabe nesta entrada. CLAUDE.md:255-283.

## 02/01 07:13 · sessao 236763eb7351 · ENTRADA-LOTE93-0201 · leitura · origem=Code

RESUMO: achado | proximo: nenhuma | onde: app/ponto/management/commands/recalcular_fechamento.py:195

O anexo textual foi usado porque `x_1_linhas.md` não existe na cópia. O hash Git não pôde ser conferido. Nenhuma sonda de produção foi executada. [nao verificado]

**Regra comum:** abaixo de 10 pessoas, sem dinheiro exportado errado, a saída é lista ou cadastro. Dependência de juiz vivo vira fatia da dona. Sem teto em voltas, nenhuma obra independente abre. `CLAUDE.md:255-283`

**Sondas abaixo:** executar separadamente para `(mes,ano) = (12,2026),(1,2027)`, respeitando `janela_fechamento(mes,ano,empresa)`. Contar pessoas distintas e pares distintos `(colaborador_id,data)`. `app/ponto/janelas.py:66`; `app/ponto/models.py:343-367`

## 2464 — RELAVRA-11-DOS-50

- **(0–1/A)** A proteção continua incompleta. O comando captura o antes em memória, aplica o recálculo e depois tenta persistir a foto. Admite falha dessa gravação após o recálculo. A regra exige foto persistida antes do delete e reversão. Caso individual com horário [nao verificado]. `app/ponto/management/commands/recalcular_fechamento.py:195-245`; `app/ponto/services/dia_pago.py:377`
- **(2)** 19/12, sombra, competência 12: 15 dias de furo divergente, 10 pessoas, zero mensal divergente e oito mensais ausentes. Causa, minutos e competência 01 [nao medido]. `app/docs/BACKLOG.md:2459`
- **(3–6)** A classe do envelhecimento pertence à O48. A competência paga teve a K1 reduzida e pousada. O corte posterior POUSO-REGRAVA manda regravar as competências abertas no próprio pouso, com reversão prévia. O apply antigo dos 47 precisa de confirmação de escopo; teto de voltas [nao verificado]. Cruza fechamento/PIRAMIDE. `app/docs/BACKLOG.md:1528,2243,2459`; `app/docs/CORTES.md:1522-1530`
- **ESPERA !:** Ronald autoriza retomar a foto e reversão da relavra dos 47 sob o corte vigente? `CLAUDE.md:194-196`; `app/docs/CORTES.md:1530`
- **(B)** `F={}; L=recalcular_fechamento_mes(mes,ano,somente_leitura=True,coletar_furos=F); _,G=foto(mes,ano)`. Contar `L.keys()-G.keys()` e pessoas comuns com diferença ≥0,005 em `RUBRICAS`. Comparar os pares de `F` com `DiaPago.objects.filter(mes=mes,ano=ano,tipo='dia',versao='motor',furo_apurado=True).values_list('colaborador_id','data')`. Separar nulos e dias sem lavra. `app/ponto/services/fechamento.py:654-704`; `app/ponto/management/commands/recalcular_fechamento.py:58-79`; `app/ponto/models.py:343-406`

## 2466 — CONTADOR-ELEGIVEIS-DA-11

- **(0–2/A)** Registro aberto. N/T já existe no indicador de prontidão; falta o agrupamento específico por dono. Nenhum erro monetário, dia ou horário demonstrado [nao medido]. `app/docs/BACKLOG.md:2461`; `app/inteligencia/calculadores.py:239-295`
- **(3–6)** O contrato revisado prevê donos por dia, pessoas em grupos eventualmente sobrepostos, execução sob demanda e retirada ao entregar a 11. Reaproveitar a lista existente. Cruza o vigia ligado ao AEJ em `app/chamados/services/vigia_fio.py` e o instrumento `eval/golden.py`. Teto em voltas [nao verificado]. FECHAR a entrada independente. `app/docs/RELATO-ARQUIVO.md:45764-45767`; `app/folha/fora_da_folha.py:131-188`; `CLAUDE.md:267-278`
- **(B)** Para cada `Empresa.objects.all()`, usar `u=dias_que_seguram(empresa,mes,ano,hoje=hoje)`. N = itens com `status=='entra'`; T = pessoas distintas em `u['itens']`. Para cada `(cid,(_,dias))` de `u['dias']`, classificar cada data com `InsumosDoDono(u['colabs'][cid],ini,fim,hoje,agora=agora).dono(data)`. Retidos sem dia identificado ficam separados. `app/folha/fora_da_folha.py:131-188`; `app/ponto/management/commands/e6_oraculo.py:118-213`; `app/colaboradores/models.py:40`

## 2569 — PORTA-DO-EXPORT-SEM-BECO

- **(0–1/A)** Pousada 18/12, 08:37. Teste escrito de 04/11/2026: entrada 07:52 e saída 17:08, oito minutos em cada ponta, total 16 frente ao limite 15. A resposta esperada e implementada retém somente aquela pessoa. Decisão sim ou não libera pelo mesmo juiz. `app/docs/BACKLOG.md:2564`; `app/folha/tests/test_he_retem_so_o_colab.py:261-273`; `app/folha/export.py:1186-1227`
- **(2–6)** Alcance atual [nao medido]. Já cabe na Gestão de HE. Corte HE-RETEM-SO-O-COLAB de 17/12 cumprido. Cruza juiz da folha e PIRAMIDE, sem nova intervenção no motor, cadastro ou migration. Teto em voltas [nao verificado]. `app/docs/CORTES.md:1035`; `app/folha/porta_export.py:207-243`
- **(B)** Para cada empresa, `I=classificar_export(empresa,mes,ano); H={(i['colaborador_id'],d['data']) for i in I if i['motivo']=='he_sem_decisao' for d in i['dias_he_sem_decisao']}`. Contar H e pessoas distintas; conferir elegíveis em `I` pelo `status=='entra'`. `app/folha/export.py:960,1186-1227`; `app/colaboradores/models.py:83-90`

## 2572 — S6-INTERMITENTE-FERIADO-CURA-A

- **(0–1/A)** Pousada 18/11. O teste de 21/04/2026, 07:00–19:00, documenta antes zero hora com retenção ou 12 horas em HE100. Hoje o código injeta conjunto vazio de feriados. Esperado: 12 horas trabalhadas, zero HE100 e zero HE100-feriado. S6-DOBRA já foi respondida pelos cortes da O277. `app/ponto/tests/test_s6_intermitente_feriado.py:1-24,55-58`; `app/ponto/motor_calculo_v2.py:4072-4076`; `app/docs/RELATO-ARQUIVO.md:45050`
- **(2–6)** Produção 12/01 [nao medido]. O caso está na bateria. Cruza O280/calculador e PIRAMIDE. O aval de motor de novembro tinha escopo próprio; nova alteração exige !. Teto de nova obra inaplicável. `app/ponto/calculador/regras.py:386-397`; `app/core/juizes.py:507-510`; `CLAUDE.md:123`
- **(B)** Para cada colaborador e janela, percorrer `turnos_do_colab(c,ini,fim)` completos em datas de `feriados_do_colab(c,ini,fim)`. Filtrar vínculo do dia por `escala_vigente(c,data).tipo_escala`, ciclo ou base `intermitente`. Ler `DiaPago` pela pessoa, competência, data, `tipo='dia',versao='motor'`. Contar ausência de linha, zero trabalhado e `horas_extras_100_feriado>0` separadamente. `app/ponto/turnos.py:1993`; `app/core/feriados.py:135`; `app/escala/servico_jornada.py:15`; `app/ponto/models.py:343-367`

## 2587 — COMPETENCIA-PAGA-UM-JUIZ

- **(0–1/A)** Original fechada 21/12 pelo teto. K1 absorvida pela ORDEM-CADASTRO-CELULA, pousos A+B em 23/12. A marca externa tira a cobrança e identifica competência paga. Dia e HE seguem o recorte determinado por Ronald. Exemplo individual com horário [nao verificado]. `app/docs/BACKLOG.md:2582,2243`; `app/folha/services/competencia_paga.py:22-57`; `app/chamados/services/cobranca_folha.py:39-82`
- **(2–6)** Medida antiga de sombra 1.134/620, referente ao cadastro da competência 10. Dezembro e janeiro [nao medido]. Cadastro e lista DP já existem. Cruza PIRAMIDE, fechamento e supervisor. CORTE-LU2-06-PAGA reduzido pela opção A de 23/12, uma volta de retirada e uma leitura. Migration já existente; novo escopo financeiro exige !. `app/docs/CORTES.md:938,1715`; `app/docs/LEIS.md:647`; `app/folha/migrations/0014_competenciapagaforadosistema.py:91`
- **(B)** `qs=ChamadoColaborador.objects.filter(status_local__in=VIVOS)`. Obter IDs com verbo `cobrar` em `particionar_verbos(qs)['mapa']`. Para esses chamados, chamar `muda_a_folha(ch,cache=cache,excluidos=L)`. Contar `L` por `competencia` e `motivo=='paga_fora'`, deduplicando `colaborador_id,dia`. `app/chamados/models.py:51-65`; `app/chamados/services/verbos.py:30`; `app/chamados/services/cobranca_folha.py:39-82`

## 2606 — RESOLVER-F1

- **(0–1/A)** Registro desatualizado. Fatia 2/2 pousada, merge bdf987c09, conforme RELATO. Testes escritos: 09/12, marcas 06:00/18:02 → acrescentar 14:00/S e 15:00/E; 13/12, marcas 06:01/13:01/18:11 → acrescentar 14:01/E. O ensaio atual usa a ponta real mais a duração cadastrada. Clique de produção dos dois casos [nao verificado]. `app/docs/RELATO.md:3812`; `app/ponto/tests/test_veredito_view.py:391-434`; `app/ponto/services/veredito_celula.py:390-469`
- **(2–6)** Anexo: 373 dias/123 pessoas na 12, em 21/12. O registro posterior informa que o filtro original não foi reproduzido. Março de medição atual e competência 01 [nao medido]. Já cabe no Resolver. Cruza CENTRAL-F5, supervisor, PILULA/calendário e PIRAMIDE/turnos. Teto original três voltas. O mapa sem construir foi superado pela reabertura de 21/12. `app/docs/BACKLOG.md:2601`; `app/docs/RELATO.md:3813`; `app/docs/PROMPTS.md:4169`
- **(B)** Para cada colaborador, `contexto_calendario(c,{'modo':'competencia','mes':mes,'ano':ano},com_resolver_f1a=True)['dias']`. Filtrar `resolver_dia_oferecido`; para cada data obter `_,marcos,pausas=_marcos_do_dia(c,data)` e `len(pausas)==1`. Contar dias/pessoas por `trabalhou_impedimento`, `resolver_f1a_impedimento` e erro retornado por `simular_trabalhou(c,data,marcos,pausas,agora=agora)`. `app/colaboradores/services/calendario.py:227-276,404-430`; `app/ponto/services/veredito_celula.py:29-56,390`

## 2955 — MAIN-ESCALA

- **(0–1/A)** Premissa de main vermelha afastada em 04/12, 10:22, um teste verde. O aval seguinte atribuiu o NameError à E4B. Teste e porta corrigida existem. Caso de produção [nao verificado]. `app/docs/BACKLOG.md:2950,2648`; `app/docs/PROMPTS.md:3487`; `app/escala/tests/test_escala_nao_descreve_c5_sem_banco.py:183`; `app/ponto/portas/celula.py:1774`
- **(2–6)** [nao medido]. FECHAR, defeito de teste absorvido. Cruza PIRAMIDE na porta da célula; mudanças efetivas em escala exigiriam !. Aval MAIN-ESCALA substituído em 04/12, 11:26. Teto próprio de nova obra inaplicável. `app/escala/folgas.py:570-599`; `app/docs/PROMPTS.md:3487`; `CLAUDE.md:194`
- **(B)** Sonda da classe cadastral, para `EscalaColaborador.objects.filter(folga_calendario__isnull=False)`: chamar `divergencia_foto_x_calendario(ec,ano_civil,mes_civil)` nos meses que a janela da competência atravessa; contar pares pessoa/data de `falta` e `sobra` dentro da janela. Mede divergência de foto, sem atribuí-la ao antigo NameError. `app/escala/folgas.py:173-213`; `app/escala/models.py:1131-1150`

## 2959 — CONTRASTE-COMP11

- **(0–1/A)** Leitura concluída. S1 excluído pelo aval. S2, L-031, teve cura do contrato de intervalo. Teste escrito de 13/08: 06:56/13:15/15:57, pausa de 90 minutos pré-assinalada, resultado esperado 440 minutos trabalhados, zero HE e zero intra. S3: teste de 07/09, 07:00–12:00 e 13:00–19:00, 11 horas normais, zero HE100-feriado pela regra BUG91. S4 lê o catálogo de faltas que descontam. `app/docs/RELATO.md:14631`; `app/ponto/tests/test_intervalo_pre_assinalado_contrato.py:232-248`; `app/ponto/tests/test_feriado_12x36_art59a.py:149-164`; `app/folha/export.py:239-245`
- **(2–6)** 03/12: S2, 64 pessoas só Hasner; S3, seis casos de 22 horas; S4, cinco pessoas de 25 dias só Domínio. Divergência atual [nao verificado]. A INTERVALO encerrou; saldos seguem bateria V3 ou DP. Cruza O280, calculador, turnos e motor. Aval de leitura sem construtor; título literal em CORTES [nao verificado]. `app/docs/BACKLOG.md:2954,2978`; `app/docs/PROMPTS.md:3412-3415`; `app/docs/CORTES.md:1241-1243`
- **(B/S2)** `Q=DiaPago.objects.filter(mes=mes,ano=ano,tipo='dia',versao='motor')`; contar `Q.filter(horas_intra_indenizada__gt=0)`, destacando valores 1 e 2 horas. Estratificar pelo `intervalo_indenizavel` do vínculo do dia e pausa reconhecida por `intervalos_do_turno`. `app/ponto/models.py:343-367`; `app/escala/alimentacao.py:309`; `app/ponto/turnos.py:499`; `app/docs/LEIS.md:79-81`
- **(B/S3-S4)** S3: contar dias de `Q.filter(horas_extras_100_feriado__gt=0)` com ciclo 12x36 e `feriado_12x36_em_dobra(c,mes,ano)==False`. S4: `datas_falta(c,c.empresa,mes,ano)`, separar pessoas com 25 registros e contar datas distintas. Sem gabarito DP, conta-se estoque interno; divergência externa [nao verificado]. `app/folha/export.py:239-245,424-441`

## 2960 — CONTRAPROVA-10-CASOS-V2

- **(0–6/A)** V2 substituiu 1845 e consta cumprida em 10/12. Cinco casos da rubrica 25 e cinco da 243. Resultado individual, horas e defeito atual pelo anexo [nao verificado]. A leitura não autorizava construção. Cruza DIA-DA-BATIDA/O280 e INTERVALO, já encerrada. Sem obra própria nem teto de construção. `app/docs/PROMPTS.md:3687`; `app/docs/RELATO.md:8173`; `app/docs/BACKLOG.md:2589,2978`; `app/docs/CORTES.md:1243`
- **(B)** Usar Q do item anterior, separadamente `horas_noturnas__gt=0` e `horas_intra_indenizada__gt=0`. A memória do dia pode ser confrontada com `autoridade_do_periodo(c,ini,fim,competencia=(ano,mes)).resultado`. Contar pessoas e dias por rubrica; contraprova externa exige gabarito, ausente do dado fornecido. `app/ponto/models.py:343-367`; `app/ponto/services/espelho.py:1057,1288`

## 2963 — ESCALA-BOTAO-ADMIN

- **(0–1/A)** Pousada 29/12, 10:14. Caso col592: cadastro 14:40–23:00, marcas perto de 08:00–16:20, botão deve acender e acendeu. Dia individual [nao verificado]. Juiz exige oito dias completos, mais de 20% com desvio superior a 60 minutos, na janela de 56 dias desde o vínculo vigente. `app/docs/BACKLOG.md:2958`; `app/docs/CORTES.md:3727-3734`; `app/escala/services/escala_descreve.py:19-62`
- **(2–6)** 29/12: 94/446 antes e 94/559 no pouso; col592 acesa, col219 apagada. Teto duas voltas. Limite 130 respeitado. Quadro já reaproveitado pela gaveta comum da Resolver. Cruza CENTRAL-F5, supervisor, PILULA/calendário e turnos. Corte proíbe motor, migration e troca automática de escala. `app/docs/BACKLOG.md:2958`; `app/docs/CORTES.md:3727-3740,4131-4149`; `app/chamados/views_resolver.py:615`
- **(B)** `Colaborador.objects.filter(situacao='ativo')`; para cada dia `d` da competência até hoje, contar `(c.pk,d)` quando `escala_descreve_a_pessoa(c,d+timedelta(days=1))['aceso']`. Isso mede pessoa-dias com sinal. A função retorna ainda `ruim` e `n` da janela móvel; dias divergentes isolados por competência [nao verificado]. `app/colaboradores/models.py:323-325`; `app/escala/services/escala_descreve.py:19-62`

## Fecho

| BACKLOG anexo | Item | Saída | Motivo | Referência |
|---|---|---|---|---|
| 2464 | Foto e apply | ESPERA ! | Foto prévia ausente; escopo financeiro precisa confirmação | `app/ponto/management/commands/recalcular_fechamento.py:195-245` |
| 2464 | Envelhecimento | FATIA DE O48 | Dona já registrada | `app/docs/BACKLOG.md:2459` |
| 2466 | Contador | FECHAR | N/T disponível; dano adicional sem prova | `app/inteligencia/calculadores.py:265` |
| 2569 | Retenção HE | JA FAZ | Retenção individual e porta humana implementadas | `app/folha/export.py:1217` |
| 2572 | Feriado intermitente | JA FAZ | Conjunto vazio injetado | `app/ponto/motor_calculo_v2.py:4072` |
| 2587 | Juiz integral | FECHAR | Teto estourado; K1 reduzida | `app/docs/BACKLOG.md:2582` |
| 2587 | Cadastro K1 | JA FAZ | Cadastro e cobrança pousados | `app/docs/BACKLOG.md:2243` |
| 2606 | Resolver 1/2 e 2/2 | JA FAZ | Ensaio corrigido e pousado | `app/docs/RELATO.md:3812` |
| 2955 | Main escala | FECHAR | Erro de teste absorvido pela E4B | `app/docs/PROMPTS.md:3487` |
| 2959 | S1 | FECHAR | Excluído pelo aval | `app/docs/PROMPTS.md:3413` |
| 2959 | S2 | FECHAR | Leitura cumprida; contrato de intervalo tratado | `app/docs/BACKLOG.md:2978` |
| 2959 | S3 | JA FAZ | BUG91 respeita regra cadastrada | `app/folha/export.py:424` |
| 2959 | S4 | LISTA AO DP | Divergência externa sem erro atual demonstrado | `app/folha/export.py:239` |
| 2960 | Contraprova V2 | FECHAR | Leitura cumprida, sem construtor | `app/docs/RELATO.md:8173` |
| 2963 | Botão e quadro | JA FAZ | Aviso já presente dentro do limite | `app/docs/BACKLOG.md:2958` |

**Nenhuma obra independente abre.** Não cabe pedido de construtor neste lote. `CLAUDE.md:267-283`

## 02/01 07:13 · sessao a061a4755df0 · ENTRADA-LOTE95-0201 · leitura · origem=Code

RESUMO: achado | proximo: nenhuma | onde: app/chamados/juizes.py:813

O BACKLOG da cópia está seis linhas antes da numeração do anexo. Usei o anexo incorporado à mensagem. O hash por Git ficou [nao verificado].

Nas consultas abaixo, considere `(m,a)` em `[(12,2026),(1,2027)]`, `H=date(2027,1,2)` e, para cada empresa `e`, `i,f=janela_fechamento(m,a,e)`. A contagem de um conjunto `S` de pares pessoa-dia é `len({c for c,d in S}),len(S)`. A competência respeita o corte da empresa (app/ponto/janelas.py:22-69). Nenhuma consulta foi executada.

### 3421 — Par de 1490 minutos

- Marco esclarecido em 20/10. A batida de 13/10 às 09:50 foi plantada pelo lote, pergunta 43631. A lei posterior transformou previsto +4h em aviso e fixou o teto em 1560 minutos. Os 1490 minutos cabem nesse teto. O realizado correto daquele dia é [nao verificado], pois faltam as demais batidas (app/docs/BACKLOG.md:3415, app/docs/CORTES.md:1042).
- O motor antigo conserva o corte pelo previsto. O novo usa o envelope de 26h. A lista de divergências já existe. Uma eventual divergência remediria a entrada da DIA-DA-BATIDA-JUIZ-UNICO e da O280, com `!` para alterar o motor antigo. Zero voltas próprias (app/ponto/turnos.py:1492-1516, app/ponto/calculador/dia_e_pares.py:38-51, app/ponto/services/teto_na_lista.py:38-94, app/docs/CORTES.md:1136-1137).
- **Sonda** [nao medido] para dezembro e janeiro. `ids=list(Colaborador.objects.filter(empresa=e).values_list('pk',flat=True)); R=carga_dia_e_pares(ids,i,min(f,H),empresa=e); S={(c,d) for c,r in R.items() for d,rotulo,*_ in r.pendencias if rotulo=='previsto mais 4h excedido'}`. Para pares acima do teto atual, `S={(c,d) for c,r in R.items() for en,sa,d in r.pares if sa and (sa-en).total_seconds()>93600}` (app/colaboradores/models.py:323, app/ponto/models.py:27-28, app/ponto/calculador/dia_e_pares.py:15-108).

### 3422 — Três órfãos L-111

- Dos três identificados às 03:4x de 20/10, dois têm chamador atualmente. `montar_semanas` e `resumo_escala` alimentam o espelho. O terceiro, `marco_da_competencia`, permanece candidato a órfão (app/docs/BACKLOG.md:3416, app/ponto/views.py:205-223, app/ponto/services/fechamento.py:1951-1953).
- L-111 manda apagar o terceiro quando confirmado pelo censo de chamadas e templates. Cabe na próxima fatia da PIRAMIDE-DOS-JUIZES que tocar `fechamento.py`. Teto proposto de uma volta, sem `!` para retirar função comprovadamente morta (app/docs/LEIS.md:139, CLAUDE.md:172).
- Erro pessoal, dia, horário e dano [nao verificado]. A sonda mínima é AST e referências em templates. Consulta de banco não se aplica a funções sem chamador (app/docs/BACKLOG.md:3416).

### 3426 — O261-b, absolvição por idade

- **Ainda vivo.** A O261 principal fechou em 24/10, mas o juiz continua devolvendo `via_fora_da_janela` antes de ouvir a falta. A pergunta mais antiga medida foi de 21/05, com 153 dias. Em 21/10 às 21:3x foram 3.923 perguntas de 413 pessoas. Pela regra do lote, deveriam ser reavaliadas pela lei. Quantas voltariam efetivamente a cobrar e horário individual [nao verificado] (app/docs/BACKLOG.md:1713,3420, app/chamados/juizes.py:799-824).
- Cruza PIRAMIDE e CENTRAL-DE-ACAO pelo juiz `chamados/juizes.py`. A porta deve reavaliar o passivo. Exige `!` se mover gravado exportado. Teto de construção [nao verificado] (CLAUDE.md:197-199, app/docs/BACKLOG.md:3420).
- O portão literal de 21/10 exige export da 10. A 10 foi declarada paga externamente em 16/11. Export vigente [nao verificado]. **Ronald, o pagamento externo da 10 libera o lote O261-b?** (app/docs/PROMPTS.md:1313,2789, app/docs/CORTES.md:938,1046).
- **Sonda** `q=PerguntaDisputa.objects.filter(colaborador__empresa=e,data_evento__range=(i,min(f,H)),conversa=False,via_resolucao='chamado_encerrado',materializada_em__isnull=False).select_related('disputa__colaborador','celula'); S={(p.colaborador_id,p.data_evento) for p in q if _decisao_materializacao_de_fato(p,hoje=H)[1]=='via_fora_da_janela'}`. Mede a classe, não o dano financeiro. Contagens atuais [nao medido] (app/chamados/models.py:3051-3063,3196,4345, app/chamados/juizes.py:778-824).

### 3441 — Status encerrado

- Superado em 16/11 pela COMPETENCIA-PAGA. Os três status continuam existentes, mas o K10 já lê o cadastro da paga e a exportação vigente. Não cabe criar outro status, migration ou alterar as 624 linhas da 10. Zero voltas. A ampliação da guarda foi destinada à ORDEM-CADASTRO-CELULA (app/docs/BACKLOG.md:3435,2582, app/ponto/models.py:424-436, app/folha/services/competencia_paga.py:23-64, app/ponto/services/fechamento.py:1911-1941).
- Caso atual de aprovação indevida, dia, horário e dano [nao verificado]. **Sonda** `P=FechamentoMensal.objects.filter(mes=m,ano=a,colaborador__empresa=e); S=set(CelulaDia.objects.filter(colaborador_id__in=P.values('colaborador_id'),data__range=(i,f)).values_list('colaborador_id','data'))` quando `competencia_ja_paga(e.pk,m,a,fonte=True)=='paga_fora_do_sistema'`. Mede o universo da paga externa, sem afirmar erro ([nao medido], app/folha/models.py:78-99, app/escala/models.py:1978-1982).

### 3470 — Pauta 09, terceiro lado

- **B7 pousou** em 18/12 às 02:34, `21805b1a9`. O comando calcula o devido em memória. Na fixture, 05/09 tem 123h de DSR gravadas e devido de 0h, conservando o gravado. Horário da batida e impacto em produção [nao verificado] (app/docs/RELATO.md:16525, app/pautas/management/commands/pauta_pago_x_devido_exportada.py:125-142, app/pautas/tests/test_pauta_pago_x_devido_exportada.py:110-135).
- HE por jornada segue o corte de 17/12. Com diferença medida na 11, decide-se um apurador isolado. Sem diferença, bateria v3 e lista DP. Cruza O280 e PIRAMIDE em `fechamento.py`. Zero voltas agora. **Ronald, medida a diferença, autoriza o apurador isolado por jornada?** (app/docs/CORTES.md:1034,1037).
- **Sonda** `ids=sorted(set(FechamentoMensal.objects.filter(mes=m,ano=a).values_list('colaborador_id',flat=True))); p=Command()._medir(m,a,ids); len(p['baldes']['com_diferenca'])`. Dias do universo divergente: `DiaPago.objects.filter(mes=m,ano=a,tipo='dia',versao='motor',colaborador_id__in=p['baldes']['com_diferenca']).values('colaborador_id','data').distinct().count()`. Dias efetivamente responsáveis pela diferença [nao medido], pois existem ajustes mensais sem data (app/pautas/management/commands/pauta_pago_x_devido_exportada.py:97-142, app/ponto/models.py:321-350,424-436).

### 3474 — Órfãos dos censos de host

- Partes 1 e 2 pousadas, a segunda em 17/12 às 12:55. As quatro funções identificadas têm lápides. `_vivas_entre` possui definição e chamadores reais atualmente (app/docs/RELATO.md:15679,15691, app/ponto/turnos.py:2016,2205, app/chamados/services/validacao.py:215, app/chamados/juizes.py:3041, app/chamados/models.py:402-436).
- Saldo do detector de homônimos e definições condicionais cabe no instrumento ESMERIL-DA-FABRICA, uma volta proposta, sem `!`. O corte nominal que vedava cura em `app/` não foi localizado no CORTES.md [nao verificado]. A L-111 continua valendo (bin/esmeril_comum.py:49-72, bin/esmeril_chamado_censo.py:97-126, app/docs/LEIS.md:139).
- Pessoas e dias [nao medido]. Consulta de produção inaplicável. Sonda mínima é uma fixture AST por classe do detector (app/docs/BACKLOG.md:3468).

### 3475 — Teste retratada intermitente [nao verificado]

- Pousado em 17/12 às 02:48. O teste de fuso carrega módulo isolado. A fixture de 08/09 às 22h e 09/09 às 02h verifica a saída retratada no dia anterior, inclusive PDF (app/docs/RELATO.md:15080, app/core/tests/test_contract_fuso_uma_fonte.py:77-87, app/ponto/tests/test_retratada_um_jeito.py:218-249).
- Docstring e importação temporária continuam presentes, sem falha atual demonstrada. Zero voltas, nenhum `!`. Pessoas, dias e dano de produto [nao verificado]. Consulta ao banco não se aplica ao isolamento entre testes (app/core/tests/test_contract_fuso_uma_fonte.py:21-24, app/ponto/tests/test_juiz_unico_eventos.py:151-167).

### 3501 — Endereço de volta

- Absorvido em 03/12 às 22h pelo TELA-JUIZ-DESTINO. O juiz `destino_volta` atende a tag, as pontes WebView e as portas de navegação, com testes dos três caminhos citados. Zero voltas próprias, nenhum `!`. Uma reabertura cruzaria PIRAMIDE em `core/juizes.py` (app/docs/CORTES.md:1021, app/core/juizes.py:770-771, app/core/templatetags/nav_extras.py:44, app/folha/tests/test_volta_do_fechamento.py:149-152,224,232, app/core/tests/test_setas_voltar_origem.py:262-277).
- Caso de uso indevido, dia, horário, pessoas e dias [nao medido]. Os modelos disponíveis não guardam destino de navegação, logo não permitem uma consulta exata desse impacto (app/core/models.py:349-417).

### 3502 — Seta Offline

- Ainda mostra uma seta para Dashboard. O grupo Ponto tem Justificativas, Ausências, Turnos Abertos e Offline, sem pai único. Isso foi confirmado no censo de 17/12 às 04:15. Em qualquer dia, um clique continua levando ao Dashboard. A quantidade de cliques afetados é [nao medido] (app/templates/ponto/batidas_offline_pendentes.html:12, app/templates/base.html:237-241, app/docs/RELATO.md:15146).
- O aval de 21/11 às 15:20 manda parar quando falta pai único. Literal no BACKLOG e PROMPTS, registro correspondente no CORTES.md [nao verificado]. **Ronald, o Painel de Gestão é o pai de Ponto para a seta Up de Offline?** Teto proposto de uma volta, sem `!`, sujeito à ordem da F5 (app/docs/BACKLOG.md:3496, app/docs/PROMPTS.md:2743).
- **Sonda** mensal do universo pendente: `q=Batida.objects.filter(origem='offline_pendente',aprovada=False,timestamp__year=a,timestamp__month=m); S=set(q.annotate(d=TruncDate('timestamp')).values_list('colaborador_id','d'))`. Mede pessoas-dia pendentes. Cliques errados não são registrados nesse modelo (app/ponto/models.py:27-28,50,68, app/ponto/views.py:454-459).

### 3534 — Cadastro que não alcança o futuro

- **Já pousado**, `ea99f0236`. Salvar vínculo, fechar vigência, reabrir e mudar feriado chamam o suplemento futuro dentro da porta. D1 limpa julgamento antigo, D3 atualiza DNA e geradora. Editada e exportada têm guardas. O cron mede antes de gerar (app/docs/RELATO-ARQUIVO.md:46398, app/colaboradores/services/vinculo.py:375-383,765-773,855-860,1028-1032, app/ponto/portas/celula.py:329-386, app/ponto/management/commands/gerar_celulas.py:340-352).
- Resíduo confirmado como pousado em 18/11 às 10:35. O vigia já contém os quatro contadores, com esperado zero. Caso atual com dia, horário e número [nao verificado]. Zero voltas próprias. Uma alteração nos dados de vínculo exigiria `!`. O juiz de vinculação cruza PIRAMIDE e alimenta turnos da O280 (app/docs/BACKLOG.md:3529, app/ponto/services/vigia_cadastro_futuro.py:6-20, app/core/juizes.py:1344-1345,2173, CLAUDE.md:197-199).
- **Sonda** `q=CelulaDia.objects.filter(origem='gerada',data__range=(i,f),colaborador__empresa=e,escala_geradora__isnull=False).select_related('escala_geradora'); S={(c.colaborador_id,c.data) for c in q if vinculo_do_dia(c.colaborador_id,c.data,[c.escala_geradora],celulas={(c.colaborador_id,c.data):c}) is None}`. A condição `c.data>H` limita ao defeito futuro hoje. Dezembro retrospectivo exige a fotografia da época, [nao verificado] (app/escala/models.py:1130-1135,1978-1994, app/ponto/services/vigia_cadastro_futuro.py:51-89).

### Fecho

| Linha do anexo | Item | Saída | Motivo | Arquivo:linha |
|---|---|---|---|---|
| 3421 | Marco 09:50 | FECHAR | Identificada a origem | app/docs/BACKLOG.md:3415 |
| 3421 | Par 1490 | LISTA AO DP | Lei mudou; lista já existente | app/ponto/services/teto_na_lista.py:38 |
| 3422 | montar_semanas | JA FAZ | Chamador vivo | app/ponto/views.py:205 |
| 3422 | resumo_escala | JA FAZ | Chamador vivo | app/ponto/views.py:210 |
| 3422 | marco_da_competencia | FATIA DE PIRAMIDE | Confirmar órfão antes da lápide | app/ponto/services/fechamento.py:1951 |
| 3426 | Passivo por idade | ESPERA PALAVRA | Portão do export ainda sem confirmação | app/docs/BACKLOG.md:3420 |
| 3441 | Status encerrado | FECHAR | Superado pelo cadastro da paga | app/docs/BACKLOG.md:3435 |
| 3470 | B7 | JA FAZ | Devido calculado em memória | app/docs/RELATO.md:16525 |
| 3470 | HE por jornada | ESPERA PALAVRA | Condicionado à medida e decisão | app/docs/CORTES.md:1034 |
| 3474 | Parte 1 | FECHAR | Lápides presentes | app/chamados/juizes.py:3041 |
| 3474 | Parte 2 | FECHAR | Funções removidas | app/ponto/turnos.py:2016 |
| 3474 | Detector | FATIA DE ESMERIL-DA-FABRICA | Saldo exclusivo do instrumento | bin/esmeril_comum.py:49 |
| 3475 | Intermitência | JA FAZ | Isolamento implantado | app/core/tests/test_contract_fuso_uma_fonte.py:77 |
| 3475 | Docstring | FECHAR | Sem falha atual provada | app/core/tests/test_contract_fuso_uma_fonte.py:21 |
| 3475 | Import | FECHAR | Sem falha atual provada | app/ponto/tests/test_juiz_unico_eventos.py:151 |
| 3501 | UI-09/10/11 | JA FAZ | Juiz de destino unificado | app/docs/CORTES.md:1021 |
| 3502 | Seta Offline | ESPERA PALAVRA | Pai não definido | app/templates/base.html:237 |
| 3534 | Cadastro, D1/D3 e vigia | JA FAZ | Cura na porta de origem | app/ponto/portas/celula.py:375 |

**Nenhuma obra independente abre para construtor.** As três esperas dependem de decisão ou medida prevista nos cortes. As demais têm saída existente, pouso comprovado ou dona definida pela ENTRADA-DE-OBRA (CLAUDE.md:258-283). [nao verificado]

## 02/01 07:12 · sessao 2ffe9867c50e · - · - · origem=Ronald (tmux)

**3591 — FECHAR a entrada independente.** A diferença original T300/T360 era da cópia f20c, encerrada sem pouso. O teste atual exige 300 minutos no motor e na releitura, conforme L-084. A divergência vizinha de 240 minutos no realizado pertence à bateria da O280. [nao medido] em produção. `RELATO.md:6872`, `CORTES.md:1206,3931`, `test_v3_l084_turno_fechado.py:97,144-152`. [nao verificado]

**3595 — FECHAR.** O retorno antecipado permanece antes da trava, mas a remarcação serializa agendamento, período e ausência. A corrida avulsa carece de caso comprovado. Sonda DRY pela própria função de backfill e contador de férias órfãs. `ausencia.py:1735-1753,1929-1975`, `ferias/services.py:135-167,636-748`.

**3596 — FECHAR.** A prova de concorrência usa férias futuras e comprova invalidação mensal e ordem das travas. O cartório retorna antes da lavra futura. A lacuna de teste está demonstrada; dano em produção [nao verificado]. Sonda por férias aprovadas passadas, células julgadas e diferença entre `DiaPago` e a grade oficial. `test_abono_a4_portas.py:356,521-531,598-651`, `cartorio.py:2423-2445`, `dia_pago.py:386-421`. [nao verificado]

As consultas e referências detalhadas foram encaminhadas ao agente principal.

## 02/01 07:12 · sessao 5052a967b0a8 · - · - · origem=Ronald (tmux)

- **3073 (BACKLOG atual 3068), JA FAZ.** Painel, ligação, histórico, gaveta e PDF presentes. Caso em teste de 24 a 26/12 comprova autoria pela hora e contagem igual nos leitores. Falta smoke de Ronald. `app/core/views_painel_campo.py:113-215`, `app/core/atos_de_gestao.py:640-747`, `app/core/tests/test_painel_campo.py:586-600`. Teto original duas voltas, ampliado para três escritas no dia da conta, dispensa até 26/12 às 18:58. `app/docs/CORTES.md:1938-1952,2002-2009`.
- **3076 (BACKLOG atual 3071), parte 1.** F1 e F3 JA FAZ, F4 parcial, F5 fatia de gestão de campo, F8 FECHAR, N1 ESPERA ! caso haja reversão. `app/templates/core/partials/_supervisores_script.html:181-206`, `app/core/views_supervisao_campo.py:74-89,210-254`, `app/templates/core/partials/_supervisores_linha.html:5`, `app/templates/core/partials/_supervisor_gaveta.html:5`, `app/colaboradores/models.py:672-705`.
- **3076, parte 2.** Exclusão do período cancelado ainda apaga a prova de ato anterior. A trilha antiga sem FK continua encolhendo após correção. Ambos [nao medido], FECHAR sem caso em produção comprovado. Limite de 30 segundos tem prova escrita, zero casos informados. Testes faltantes são saldo da gestão, sem obra autônoma. `app/ferias/services.py:881-894`, `app/core/atos_de_gestao.py:323-326,559-575`, `app/core/tests/test_painel_campo.py:491-545`.
- **3076, dia da conta.** F1 FECHAR (0/645 conta-dias em 120 dias no anexo), F2 FECHAR (quantidade correta, frase imprecisa), F3 fatia de gestão de campo (provas parciais), F4 FECHAR (arredondamento ainda presente, [nao medido]), F6 fatia de ESMERIL-V2 (regra duplicada). `app/core/views_painel_campo.py:144`, `app/core/atos_de_gestao.py:679-685,703-747`, `app/core/tests/test_painel_campo.py:633-655`, `app/colaboradores/management/commands/diagnostico_login.py:53`, `app/api/login_helpers.py:95-105`.

Sondas, consultas por classe e respectivos campos de modelos encaminhados ao agente principal. Nenhuma consulta executada em produção.

## 02/01 07:12 · sessao 658f362bffd3 · - · - · origem=Ronald (tmux)

- **3542 → BACKLOG atual 3536 — FECHAR**, sem dano medido. A prévia existe, mas o calendário não diferencia vigências (`app/escala/services/fase_na_tela.py:200-234`, `app/templates/colaboradores/partials/_calendario_fase.html:5-25`). META-18 venceu em 18/11 (`BACKLOG.md:3526`), CONGELA-O-20 arquivada (`BACKLOG.md:2885`). Liberação nominal [nao verificado]. O280 e calendário da pessoa consomem o mesmo juiz (`calculador/cadastro.py:40`, `colaboradores/services/calendario.py:609`).
- **3543 → BACKLOG atual 3537 — ESPERA PALAVRA.** PDF usa escala do fim da competência inclusive no previsto das linhas (`app/relatorios/pdf_espelho.py:249,621`), contrariando a projeção solicitada. AEJ-GERADOR prevê leitura do espelho, com construção aguardando palavra (`CORTES.md:4962,4966`). Sonda de ambos os itens: `universo_da_competencia`, `janela_fechamento` por empresa e `vinculos_dos_dias`, contando pessoas e pares pessoa/dia com duas escalas ou ausência de escala (`fechamento.py:511-572`, `janelas.py:66`, `alimentacao.py:354-380`). Impacto [nao medido].
- **3558 → BACKLOG atual 3552 — LISTA AO DP.** Absorvida pela FERIADO-USA-A-LEI-DE-1609 (`BACKLOG.md:746`). Novo vínculo já nasce pelo juiz de feriado (`vinculo.py:344`, `escala/models.py:1164-1188`), e a correção do legado passa pela porta existente (`vinculo.py:977`). 26 cobrados, 16 vínculos 5x2, em 13/11, conforme dado fornecido. Sonda de chamados `batida_ausente`, dia pelo `dia_do_fato`, vínculo pelo `vinculos_dos_dias`, feriado pelo lugar do vínculo, chave True divergente do padrão False. Contar pessoas/dias por competência. A alteração de vínculo exige `!`.
- **3561 → BACKLOG atual 3555 — JA FAZ.** O30-F3 definiu HEIC como Abrir anexo (`BACKLOG.md:2722`). A detecção por conteúdo, MIME e aviso Abrir/Baixar estão presentes (`ausencia.py:893-925`, `ponto/views.py:2156-2173`, `painel_ausencia.html:112-120,255-259`). Converter JPEG ainda inexiste [nao verificado] em produção. A parte de tela aguarda palavra no quadro de telas (`CORTES.md:4180`). Sonda: `Ausencia.objects.filter(data__range=(ini,fim)).select_related('documento_referencia')`, selecionando `(a.documento_referencia or a).tipo_real == 'heic'`, deduplicando pessoa/dia (`ponto/models.py:781-824,886-896`). Quatro anexos até 13/11, conforme dado fornecido. Dano contemporâneo [nao medido].

## 02/01 07:11 · sessao bbee640af22d · - · - · origem=Ronald (tmux)

- **2955 MAIN-ESCALA → FECHAR.** A premissa de erro da main foi afastada em 04/12. O aval substituto atribuiu a cura à E4B. O teste e a porta permanecem no código. Produção afetada [nao verificado]. `app/docs/PROMPTS.md:3487`, `app/escala/tests/test_escala_nao_descreve_c5_sem_banco.py:183`, `app/escala/folgas.py:570`.
- **2959 CONTRASTE → FECHAR.** Leitura concluída segundo `app/docs/RELATO.md:14631`. A L-031 hoje tem leitor de `intervalo_indenizavel`, e BUG91 respeita a CCT. S1 excluído pelo aval. Sem gabarito DP não se comprova divergência atual. `app/ponto/motor_calculo_v2.py:2216`, `app/folha/export.py:424`, `app/docs/PROMPTS.md:3413`.
- **2960 CONTRAPROVA → FECHAR.** V2 cumprida, sem construtor autorizado. A dona dos casos antigos de noturno passou à DIA-DA-BATIDA e a INTERVALO encerrou. `app/docs/RELATO.md:8173`, `app/docs/BACKLOG.md:2589`, `app/docs/BACKLOG.md:2978`, `app/docs/PROMPTS.md:3687`.
- **2963 ESCALA-BOTAO-ADMIN → JA FAZ.** Pousada em 29/12, 94/559 ativos, 592 acesa, 219 apagada, teto de duas voltas. O juiz e o quadro estão presentes, inclusive reaproveitamento pela gaveta comum. `app/docs/BACKLOG.md:2958`, `app/docs/CORTES.md:3727`, `app/escala/services/escala_descreve.py:19`, `app/chamados/views_resolver.py:77`, `app/chamados/views_resolver.py:615`.

As sondas propostas, referências e ressalvas foram encaminhadas ao agente principal. Nenhuma consulta de produção ou teste foi executado. [nao verificado]

## 02/01 07:11 · sessao 2373df00bcb9 · - · - · origem=Ronald (tmux)

- **3421 — FATIA DE DIA-DA-BATIDA-JUIZ-UNICO**, caso a remedida confirme divergência. Marco esclarecido em 20/10: 13/10 09:50 era batida plantada, pergunta 43631. Os 1490 minutos são menores que o teto atual de 1560 minutos. O previsto +4h virou aviso. Cálculo correto desse dia [nao verificado], pois faltam as demais batidas. `app/docs/BACKLOG.md:3415`, `app/docs/CORTES.md:1042,1136-1137`, `app/ponto/turnos.py:1492-1516`, `app/ponto/calculador/dia_e_pares.py:38-51`.
- **3426 — ESPERA PALAVRA.** O261 fechou em 24/10, mas o lote continua condicionado ao export da 10. A absolvição por idade permanece no juiz atual. Medida de 21/10: 3.923 perguntas, 413 colaboradores. A competência foi declarada paga externamente em 16/11, export vigente [nao verificado]. Pergunta: Ronald, o pagamento externo da 10 libera o lote O261-b? `app/docs/BACKLOG.md:1713,3420`, `app/docs/PROMPTS.md:1313,2789`, `app/docs/CORTES.md:938,1046`, `app/chamados/juizes.py:799-824`.
- **3441 — FECHAR.** Status `encerrado` foi superado pelo cadastro de competência paga. O K10 já lê o cadastro ativo ou TXT vigente, compõe os marcos e retira a cobrança. A criação de estado adicional está dispensada. `app/docs/BACKLOG.md:3435`, `app/folha/services/competencia_paga.py:23-64`, `app/ponto/services/fechamento.py:1911-1941`, `app/chamados/services/cobranca_folha.py:70-83`, `app/docs/LEIS.md:647`.

Consultas exatas e referências dos modelos foram enviadas ao agente principal. Nenhuma execução de sonda ou escrita.

## 02/01 07:11 · sessao d9af11335a0e · - · - · origem=Ronald (tmux)

| Original | Cópia | Saída | Motivo |
|---|---|---|---|
| 3550 | BACKLOG:3544 | JA FAZ | F0 entregue em 11/11. Cura pertence à RAIZ F1. RELATO-ARQUIVO:46704 |
| 3554 | BACKLOG:3548 | FECHAR | Contador curado. Histórico separado sem dano medido. chamados/tests/test_fio_contador_ativos_pela_fila.py:43 |
| 3573 | BACKLOG:3567 | ESPERA PALAVRA | Jornada reconhecida fora da escala depende de lei. LEIS:140 |
| 3587 | BACKLOG:3581 | FECHAR | Teste existente cobre origem desconhecida. ponto/tests/test_procedencia_batida.py:173 |

Jornada, pergunta ao Ronald: uma entrada fora da escala ou após a expiração deve abrir jornada reconhecida antes da autorização do DP? O caso de teste registrou duas entradas, 21:36 e 21:49, com término previsto às 17h, expiração às 21h e realizado zero. RELATO-ARQUIVO:45611, ponto/turnos.py:2100. Sem regra decidida, impacto atual [nao verificado].

Consultas, caminhos e cortes detalhados já enviados ao agente principal. Nenhuma escrita, suíte ou acesso à produção. [nao verificado]

## 02/01 07:11 · sessao c4bc34dd738c · - · - · origem=Ronald (tmux)

- **3422** — duas funções têm chamadores em produção, `montar_semanas` e `resumo_escala`. FECHAR esses itens (`app/ponto/views.py:205-210`). `marco_da_competencia` permanece candidato a órfão, sem chamada localizada. FATIA DE PIRAMIDE-DOS-JUIZES, teto proposto de uma volta, certificação AST e lápide no próximo pouso do arquivo (`app/ponto/services/fechamento.py:1951-1953`, `app/docs/LEIS.md:139`, `CLAUDE.md:172`). Sem efeito individual comprovado ou consulta de banco aplicável.
- **3470** — JA FAZ B7, pousada em 21805b1a9 (`app/docs/RELATO.md:16525`). O comando calcula devido em memória e compara com o gravado (`app/pautas/management/commands/pauta_pago_x_devido_exportada.py:125-142`). Fixture 05/09 sem HE, pago 123h DSR, devido 0h, gravado intacto (`app/pautas/tests/test_pauta_pago_x_devido_exportada.py:110-135`). HE por jornada separadamente ESPERA PALAVRA conforme condição da medida e decisão de apurador isolado estabelecida em `app/docs/CORTES.md:1034`.
- Sonda para cada `(m,a)` igual a `(12,2026)` e `(1,2027)`: `ids=sorted(set(FechamentoMensal.objects.filter(mes=m,ano=a).values_list('colaborador_id',flat=True))); p=Command()._medir(m,a,ids); len(p['baldes']['com_diferenca'])` (`app/ponto/models.py:424-436`, comando citado `:97-142`). A consulta `DiaPago.objects.filter(mes=m,ano=a,tipo='dia',versao='motor',colaborador_id__in=p['baldes']['com_diferenca']).values('colaborador_id','data').distinct().count()` conta cobertura dos colaboradores, não dias efetivamente afetados, pois há ajustes sem data (`app/ponto/models.py:321-350`). Dias efetivamente afetados [não verificado].
- **3474** — FECHAR produto, parte 2 feita em 17/12 (`app/docs/RELATO.md:15679,15691`). Lápides em `app/ponto/turnos.py:2016,2205`, `app/chamados/services/validacao.py:215`, `app/chamados/juizes.py:3041`. Saldo do detector FATIA DE ESMERIL-DA-FABRICA, uma volta proposta, sem impacto pessoal demonstrado (`bin/esmeril_comum.py:49-72`, `bin/esmeril_chamado_censo.py:97-126`). Corte específico dos selos não localizado em CORTES.md [não verificado].
- **3475** — JA FAZ isolamento do teste, pousado 17/12 (`app/docs/RELATO.md:15080`). Fuso alternativo usa módulo isolado (`app/core/tests/test_contract_fuso_uma_fonte.py:77-87`). Fixture 08/09 às 22h, saída retratada 09/09 às 02h, aparece na véspera inclusive PDF (`app/ponto/tests/test_retratada_um_jeito.py:29-31,218-249`). FECHAR saldo documental/importação sem falha atual comprovada (`app/core/tests/test_contract_fuso_uma_fonte.py:21-24`, `app/ponto/tests/test_juiz_unico_eventos.py:151-167`). Sem consulta de produção aplicável.

Nenhum construtor independente desses quatro itens.

## 02/01 07:11 · sessao df8773e0b2e4 · - · - · origem=Ronald (tmux)

- **2964, JA FAZ.** O abono num clique, motivo obrigatório, fechamento do fio e Desfazer com recusa de competência trancada estão implementados. Teste de 23/12/2026, escala 08h–17h, exige zero minutos descontados. `app/ponto/tests/test_folga_no_resolver_dia.py:23-48,80-115,254-274`.
- **2964, troca de dia, ESPERA PALAVRA.** O corte deixou apenas registro até novo pedido de Maurício, com 3 dias na competência 11 e 7 na 12. `app/docs/CORTES.md:3431-3433`.
- **2984, ESPERA PALAVRA.** Continua a guarda que oculta Validar para resposta de folga classificada como inválida. O aceite de folga existente também antecede a guarda de entrega. `app/chamados/services/fio.py:538-544`, `app/chamados/services/materializacao.py:1031-1034`, `app/chamados/services/validacao.py:555-579,807-813`. O corte encerrou a última volta e exige novo aval. `app/docs/CORTES.md:1469-1478`.

Consultas e complementos encaminhados ao agente principal. Medidas atuais em produção [nao verificado].

## 02/01 07:11 · sessao d00b570da6b8 · - · - · origem=Ronald (tmux)

- **3009 — JA FAZ.** Fechada em 26/12 com a Folha Gestão. Link na gaveta, filtros, atalhos e ritmo diário dispensado. Medida de 25/12 às 18:41 de 581 colaboradores, zero minuto afetado, competência 12/2026. Teto original uma volta. `app/docs/BACKLOG.md:3004`, `app/docs/CORTES.md:2137-2152`, `app/templates/folha/_gestao_lista.html:35-36`, `app/templates/folha/_retrato_o_que_fazer.html:67-85`.
- **3049 — ESPERA PALAVRA.** Atalho já transferido. Integração do conteúdo segue registrada, preservando lista e PDF únicos pela L-040. Sem impacto específico medido, teto novo ausente. Autoriza integrar Cadastro x realidade ao Plano pela lista existente? `app/docs/BACKLOG.md:3044`, `app/docs/CORTES.md:4190-4199`, `app/escala/views.py:521-523`, `app/escala/views.py:937-958`, `app/docs/LEIS.md:90`.
- **3050 — ESPERA PALAVRA.** Cartões já geram PDF por trabalho em segundo plano, ainda utilizam formulário próprio. Medida de impacto da UI [nao medido]. Autoriza adequar Cartões em lote ao padrão da casa? `app/docs/BACKLOG.md:3045`, `app/docs/CORTES.md:4180`, `app/templates/relatorios/espelho_lote.html:5-80`, `app/relatorios/lote_espelho.py:188-258`.
- **3052 — FECHAR inventário.** Lista concluída em 31/12 às 10:57, 57 telas, 285 pontos, 71 arquivos. L10 ainda contrariada por emojis no fio. Cada cura fica na obra da própria tela, mediante palavra nova. Pessoas e dias [nao medido]. `app/docs/BACKLOG.md:3047`, `app/docs/CORTES.md:4180`, `app/docs/LEIS-UI.md:121`, `app/templates/chamados/fio_colaborador.html:119`.

Sondas e restrições entregues ao agente principal. Nenhum exemplo de erro atual com dia, hora e pessoa foi provado para esses quatro itens. [nao verificado]

## 02/01 07:11 · sessao 6e95f9e46996 · - · - · origem=Ronald (tmux)

- **2464 / cópia 2459 — ESPERA !**. Foto persistida antes da relavra e reversão continuam ausentes. O comando captura o antes em memória, grava após o apply e admite falha da foto. A classe de envelhecimento pertence à O48. `app/ponto/management/commands/recalcular_fechamento.py:195-245`, `app/ponto/services/dia_pago.py:377`, `app/docs/BACKLOG.md:1528`, `app/docs/CORTES.md:1522-1530`.
- **2466 / cópia 2461 — FECHAR**. N/T já disponível, agrupamento adicional por dono sem dano demonstrado e sem teto de voltas. Contrato revisado preserva contagem por pessoa e donos por dia. `app/inteligencia/calculadores.py:239-295`, `app/docs/RELATO-ARQUIVO.md:45764-45767`.
- **2569 / cópia 2564 — JA FAZ**. O juiz retém individualmente HE acima do limite sem decisão. Teste escrito prevê 04/11/2026, 07:52 e 17:08, 16 minutos frente ao limite 15, e emissão para os demais. Resultado de produção atual [nao verificado]. `app/folha/export.py:1186-1227`, `app/folha/tests/test_he_retem_so_o_colab.py:261-273`, `app/docs/CORTES.md:1035`.

Sondas somente leitura e referências completas encaminhadas ao agente principal.

## 02/01 07:10 · sessao 246d2a3fd0ef · - · - · origem=Ronald (tmux)

- **2572 — JA FAZ.** Cura disponível no motor v2; conjunto vazio injetado impede dobra e retenção indevida. Caso de teste de 21/04/2026, 07h–19h: 12h trabalhadas, zero HE100. `app/ponto/motor_calculo_v2.py:4072`, `app/ponto/tests/test_s6_intermitente_feriado.py:55`, `app/core/juizes.py:507`.
- **2587 — JA FAZ, recorte K1.** Obra original fechada em 21/12, cadastro e cobrança pousados em 23/12. Limite posterior preserva dia e HE como estavam. `app/docs/BACKLOG.md:2243`, `app/docs/LEIS.md:647`, `app/folha/services/competencia_paga.py:22`.
- **2606 — JA FAZ.** Segunda fatia pousada e presente no código. Teste de 13/12: saída de intervalo 13h01, retorno correto 14h01. Clique humano em produção [nao verificado]. `app/docs/RELATO.md:3812`, `app/ponto/services/veredito_celula.py:456`, `app/ponto/tests/test_veredito_view.py:429`.

Sondas somente leitura, referências, medidas e cruzamentos transmitidos ao agente principal. Nenhuma obra independente abre por estes três itens.

## 02/01 07:10 · sessao e38c41fe7e0c · - · - · origem=Ronald (tmux)

- **3501 — JA FAZ.** Absorvida pelo corte TELA-JUIZ-DESTINO-0312-2200 em `app/docs/CORTES.md:1021`. O juiz está registrado em `app/core/juizes.py:770-771` e é chamado pela tag de navegação, pelas pontes WebView e pelas portas de volta (`app/core/templatetags/nav_extras.py:44`, `app/core/views.py:1266`, `app/api/views.py:3031`). Impacto em pessoas e dias [nao medido]. Os modelos de auditoria e token não armazenam o destino de navegação (`app/core/models.py:349-417`). Teto adicional de zero voltas.
- **3502 — ESPERA PALAVRA.** O botão permanece direcionado ao Dashboard (`app/templates/ponto/batidas_offline_pendentes.html:12`). O grupo Ponto contém quatro opções, sem endereço próprio (`app/templates/base.html:237-241`). O censo de 17/12 às 04:15 confirmou a falta de pai único (`app/docs/RELATO.md:15146`). A condição de pausa está em `app/docs/BACKLOG.md:3496`, com aval registrado em `app/docs/PROMPTS.md:2743`. Pergunta: Ronald, o Painel de Gestão é o pai de Ponto para a seta Up de Offline? Teto proposto de uma volta, sem migration nem escrita de dados.
- **Sonda 3502.** Para cada `(y,m)` em `((2026,12),(2027,1))`, consultar `Batida.objects.filter(origem='offline_pendente',aprovada=False,timestamp__year=y,timestamp__month=m)`, contar colaboradores distintos e pares colaborador/data mediante `TruncDate('timestamp')`. Mede o universo pendente, sem provar cliques errados (`app/ponto/models.py:27-28,50,68`, `app/ponto/views.py:454-459`). Impacto real [nao medido].

## 02/01 07:07 · sessao 4894948dbdc5 · ENTRADA-LOTE92-0201 · leitura · origem=Code

RESUMO: achado | proximo: nenhuma | onde: app/docs/BACKLOG.md:3130-3148

O anexo físico não estava disponível. Usei o conteúdo fornecido e localizei as dez linhas pelos nomes no BACKLOG da cópia. A identidade Git do commit ficou [nao verificado]. [nao verificado]

**Regra comum:** abaixo de 10 pessoas, sem dinheiro exportado errado, cabe lista ao DP ou aviso. Dependência de juiz em obra vira fatia da dona. Sem teto, não abre. [CLAUDE.md:255-283; app/docs/LEIS.md:124; app/docs/CORTES.md:1208]

**Sondas propostas, nenhuma executada:** para dezembro e janeiro, usar respectivamente os intervalos civis `[01/12/2026,01/01/2027)` e `[01/01/2027,01/02/2027)`. Para fatos de folha, selecionar pela competência retornada por `competencia_do_fato(colaborador,dia)`. [app/ponto/services/fechamento.py:2015-2022]
A função de contagem usada abaixo é `C(S) = (len({p for p,d in S}), len({d for p,d in S}), len(set(S)))`, correspondendo a pessoas, datas distintas e pessoa-dias.

### 3129 — TIPO-ESCALA-EDICAO-SOBRE-TELA-VELHA

- **JA FAZ.** Pousada 27/12 às 15:30. No teste de 23/12, B muda 13:00 para 13:15 e A tenta salvar o nome pela tela velha. A recebe recusa e 13:15 permanece. O wizard envia a marca e o escritor compara sob trava. POST legado sem marca ainda é admitido, com produtor real [nao verificado]. Impacto [nao medido]. Teto adicional zero, dado de escala exige `!`. [app/docs/BACKLOG.md:3124; app/escala/views_wizard.py:134-141; app/escala/services/cadastro_tipo.py:370-405; app/escala/tests/test_wizard_views.py:188-255]
- Sonda de exposição, pois a recusa não deixa histórico próprio: `C(CelulaDia.objects.filter(data__gte=a,data__lt=b,escala_geradora__isnull=False).values_list('colaborador_id','data'))`. Mede universo, não conflitos. [app/escala/models.py:1978-1992]

### 3136 — EVENTO-PRESO-PELA-CONVERSA

- **Principal — JA FAZ.** Pousado 28/12 às 23:48. Fila de 699 para 162, classe medida de 494 eventos/10 pessoas. O teste de 03/12 às 23h e 04/12 às 15h cobre retenção pelo relógio, baixa e reemissão após decisão. Teto de uma volta consumido. Cruza PILHA-DA-BATIDA. [app/docs/BACKLOG.md:3130; app/chamados/reconciliador.py:1837-1846; app/chamados/models.py:4050-4088; app/chamados/tests/test_evento_preso_pela_conversa.py:13-45]
- **Vigia — FECHAR.** `absolvidos_sem_evento` ainda pode acusar falta de evento quando a conversa justifica sua baixa. Caso individual, dia e hora [nao verificado]. Se medido, pertence à PIRAMIDE/PILHA, pelos juízes de turno e conversa. Teto novo zero. [app/chamados/reconciliador.py:1298-1307,1604-1614; app/ponto/supra_juiz.py:719-815]
- **Cobrança órfã — LISTA AO DP.** Em 28/12, uma pessoa com 120 eventos, o mais antigo com 21 dias. A retenção pela cobrança continua prevista. Existe fila própria. [app/docs/BACKLOG.md:3130; app/ponto/supra_juiz.py:679-716; app/escala/services/regeneracao.py:158-198]
- **Teste origem própria + destino cruzado — FECHAR.** Existem testes dos dois ramos isolados. Dano da combinação [nao medido]. Sem volta exclusiva. [app/chamados/tests/test_evento_preso_pela_conversa.py:111-151] [nao verificado]
- Sonda do vigia: `from chamados import reconciliador as r` e `from ponto.supra_juiz import perguntas_que_seguram_csf`. `C({(ch.colaborador_id,x[0]) for ch in r._chamados_de_turno_vivos().iterator() if (x:=r._absolvido_pela_celula(ch)) and a<=x[0]<b and not r.eventos_pendentes().filter(celula_id=x[1].pk).exists() and perguntas_que_seguram_csf(ch)})`. [app/chamados/reconciliador.py:1321-1339,1604-1614]
- Sonda das órfãs: `C({(x['colaborador_id'],x['data_turno']) for x in fila_de_orfas() if a<=x['data_turno']<b})`, usando `escala.services.regeneracao.fila_de_orfas`. Eventos por par: `r.eventos_pendentes().filter(colaborador_id=p,data=d).count()`. Histórico das baixas antigas [nao medido]. [app/escala/models.py:2158-2167; app/chamados/reconciliador.py:1540-1542]

### 3137 — HORA-ESCRITA-LE-O-MES

- **Principal — JA FAZ.** Em 28/12 às 15:22, pouso com zero oferta viva errada. Antes, 283 notas/133 pessoas, quatro ofertas em três chamados. `24/12: 07:00` era 12:07, agora é 07:00. Cruza CENTRAL-F5 e PIRAMIDE. Teto consumido. [app/docs/BACKLOG.md:3131; app/chamados/services/declaracao_texto.py:30-41,166-173,680-683; app/chamados/juizes.py:92-144]
- **Duas batidas gravadas — LISTA AO DP.** Saídas às 12:08, entradas declaradas às 08:00, registros 188125 e 188126. Dia exato e situação atual [nao verificado]. A porta de retratação humana existe. Exportada exige `!`. [app/docs/BACKLOG.md:3131; app/ponto/views.py:3545-3554; CLAUDE.md:194-196]
- **Algarismos arábico-índicos — FECHAR.** Ainda possível pela porta. Exemplo sintético de 24/12, `٠٧:٠٠` pode resultar em 12:07 em vez de 07:00. Em 28/12, zero ocorrência em 21.808 mensagens. [app/chamados/services/declaracao_texto.py:168-173,330,460-466; app/chamados/services/disputa_emissao.py:1616-1634; app/docs/CORTES.md:3278; app/docs/BACKLOG.md:3131]
- **Duas saídas no turno — LISTA AO DP.** Continua escolhendo pela proximidade. Exemplo sintético, saídas previstas às 12:00 e 17:00, declaração 16:50 pode escolher a segunda quando a intenção era a primeira. Medidos cinco de 77 em 28/12, dois abertos de agosto, competência 09/2026 entregue, com guarda de recusa. Caso dezembro/janeiro [nao verificado]. [app/chamados/services/declaracao_texto.py:155-164,680-696; app/docs/BACKLOG.md:3131]
- Sonda das notas: `Q=FollowupChamado.objects.filter(autor_tipo='colaborador',conteudo__startswith='[Declaracao de horario]').select_related('chamado__colaborador')`. Usar `dia_do_fato(f.chamado)` e `dt=chamados.services.declaracao_texto`. Para cada nota, normalizar dígitos com `unicodedata.decimal`, comparar `dt._RE_NOTA_DECLARACAO.fullmatch(texto_normalizado)['hora']` com `dt.extrair_hora(f.conteudo)`. Contar os pares divergentes por `C`. Separar as notas com dígitos normalizados. [app/chamados/models.py:1892-1910; app/chamados/services/declaracao_texto.py:25-41,168-173]
- Sonda das duas saídas: para cada nota canônica, obter `dt._marcos_faltantes(f.chamado.colaborador,dia_do_fato(f.chamado).isoformat())[1]`, selecionar marcos do tipo e dia da nota, contar pares quando há mais de um candidato e `_casar_hora` devolve marco. Mede ambiguidade, intenção [nao verificado]. [app/chamados/services/declaracao_texto.py:91-164,680-685]
- Conferência dos registros conhecidos: `Batida.objects.filter(pk__in=(188125,188126)).values('colaborador_id','timestamp','tipo','retratada_em','pergunta_origem__data_evento')`. Para a classe inteira, cruzar notas divergentes de entrada com batidas `tipo='S'`, origem no mesmo chamado e dia, hora igual à leitura antiga. [app/ponto/models.py:27-70; app/chamados/models.py:3051-3076,4337]

### 3140 — FOLHA-FOTO-MAIS-VEZES

- **JA FAZ, absorvida por RETRATO-POR-EVENTO.** Corte de 29/12 registrava sem construir. Liberada em 30/12, pousada 31/12 às 05:01. Caso de origem: foto 07:57, resolução 09:20 deve aparecer até 09:35. Consumidor a cada cinco minutos, atualiza linhas afetadas. Teto de duas voltas mais terceira curta já autorizado. Cruzamento PILHA-DA-BATIDA. Conferência de duração e atraso prevista para 03/01, resultado [nao verificado]. [app/docs/CORTES.md:3848,4311-4327,4560; app/docs/BACKLOG.md:2848; app/folha/management/commands/lavrar_retrato_folha.py:72-136]
- Sonda: `RetratoFolha.objects.filter(mes=m,ano=y).select_related('empresa')`. Comparar `f.linhas` com `montar_linhas(f.empresa,m,y,agora=t,hoje=timezone.localdate(t))`, indexando por `colab` e comparando `status,motivo,datas`. Contar pessoas divergentes e `C` sobre a união das datas divergentes. Medir tempo com `monotonic()`. Histórico de atraso perdido entre fotografias [nao medido]. [app/folha/models.py:449-465; app/folha/retrato_folha.py:1436-1530]

### 3146 — PERGUNTA-CHEGOU-E-VIU-DEPOIS

- **Cinco estados — ESPERA PALAVRA.** O texto e as horas já aparecem na Gestão de campo e Resolver. O sinal consolidado falta. Corte de 25/12 às 21:30 manda registrar sem construir, sem prazo de soltura. Cruzamento GESTAO-DE-CAMPO-CELULAR e CENTRAL-F5/supervisor escolhido. Impacto específico [nao medido]. **Ronald autoriza construir agora os cinco estados por pessoa?** [app/docs/CORTES.md:2175-2186; app/core/views_gestao_campo.py:189-201; app/templates/chamados/resolver.html:126]
- **Selo de produtores — FECHAR.** Continua cego à chamada pelo módulo importado. Nenhum produtor real conhecido no registro de 25/12. Dano [nao medido]. Sonda mínima estática, sem pessoa-dia associável. [app/chamados/tests/test_pergunta_chegou_e_viu.py:492-506; app/docs/BACKLOG.md:3140]
- **Disputa fechada — JA FAZ.** A API inclui a pergunta viva no histórico, fora das pendentes, e registra chegada apenas para pendentes. A porta do admin já permite resolver. Tela Android [nao verificado]. Cruza PIRAMIDE e vigia do AEJ. [app/chamados/services/pergunta_no_app.py:119-132; app/api/views.py:2504-2506,2568; app/chamados/services/vigia_fio.py:754-776]
- **Linha órfã — FECHAR.** A corrida de exclusão continua possível entre leitura e inserção. Modelo sem restrição de FK. Nenhum produtor real conhecido, nenhuma tela mostra. Dia/hora/número [nao verificado]. [app/chamados/services/pergunta_no_aparelho.py:47-52; app/chamados/models.py:5641; app/docs/BACKLOG.md:3140]
- **Impasse no UPDATE — FECHAR.** Continua sem ordem explícita. Possível erro no log, resposta preservada. Incidência [nao medido]. Teto adicional zero para os três resíduos, migration/FK exige `!` e novo aval. [app/chamados/services/pergunta_no_aparelho.py:34-38,55-56; app/docs/CORTES.md:2254-2263]
- Sonda dos estados: `Q=PerguntaDisputa.objects.filter(disputa__colaborador__empresa=e,data_evento__range=janela_fechamento(m,y,e),conversa=False)`. `V=perguntas_vivas_em_lote(Q,agora=t)`, `P={p.pk for p in particao_do_app(V)['pendentes']}`, `A=PerguntaNoAparelho.objects.in_bulk([p.pk for p in Q],field_name='pergunta_id')`. Classificar por `DecisaoPergunta.composta(p).validada_em`, `pergunta_respondida(...)`, presença em `P`, `A` e `A[p.pk].viu_em`. Contar `C({(p.colaborador_id,p.data_evento) ...})` por classe. Pendente sem chegada exige definição do sinal. [app/chamados/models.py:3030-3063,5184-5197,5637-5643; app/ponto/janelas.py:66; app/chamados/juizes.py:1772,2722-2737]
- Disputa fechada: nos mesmos `V`, contar pares com `p.disputa.fechada_em is not None`, `espera_o_texto_do_colaborador(p)`, `p.pk not in P` e `p.pk not in A`. Órfãs: `PerguntaNoAparelho.objects.filter(chegou_em__year=y,chegou_em__month=m).exclude(pergunta_id__in=PerguntaDisputa.objects.values('pk')).count()`. Pessoa-dia da órfã irrecuperável. Impasse exige log de erro, sem coluna correspondente no modelo. [app/chamados/services/fio.py:266-279; app/chamados/models.py:5641-5643]

### 3150 — HOLERITE-EMPRESA-HISTORICA-SEM-CADASTRO

- **FECHAR.** Em 29/12, duas das sete empresas sem pessoas cadastradas e zero dos 1.699 holerites nelas. O trecho citado na linha 85-91 não existe nesta cópia, cuja porta termina na linha 50. A guarda do titular existe na porta própria. A proteção dos arquivos pertence à ESCOPO-POR-BASE, fato de produção atual [nao verificado]. Teto novo zero. [app/docs/BACKLOG.md:3144; app/core/media_protegida.py:8-50; app/holerite/views.py:1209-1221; app/docs/CORTES.md:3799]
- Sonda: `Holerite.objects.filter(competencia_mes=m,competencia_ano=y,empresa_folha__isnull=False).exclude(empresa_folha_id__in=Colaborador.objects.values('empresa_id'))`. Contar documentos e `C` pelos pares `colaborador_id` e data civil de `publicado_em`. Dia trabalhado não é campo do documento. [app/holerite/models.py:103-123; app/colaboradores/models.py:323]

### 3152–3154 — CONTAS

Corte CONTAS-POR-SETOR-E-ALIAS de 29/12 manda registrar os três pedidos sem construir. Não fixa prazo de soltura. As peças A/B pousaram em 30/12 às 13:14 e a virada depende do sim do Ronald. O universo informado era de 32 contas, sem impacto em minutos de folha, em 29/12 às 16:50. Teto autorizado para estes três pedidos: zero. [app/docs/CORTES.md:3952,3968,3971-3974; app/docs/BACKLOG.md:2961; app/docs/LEIS.md:876]

- **3152 — ESPERA PALAVRA.** Já existe revogação de sessões, mas a tela oferece último acesso, e Encerrar refere-se à cobertura. Exemplo de uma sessão aberta que deveria aparecer e poder ser encerrada [nao verificado]. Cruza ESCOPO-POR-BASE, em `views_contas_setores.py`. **Ronald autoriza mostrar sessões ativas e oferecer Encerrar?** [app/core/views.py:35-47; app/core/views_contas_setores.py:123-132,520-525; app/core/credenciais.py:386-389]
- **3153 — ESPERA PALAVRA.** Login atual verifica senha e condições da conta, sem o segundo fator pedido no caminho lido. Entrada concreta de integral em dezembro/janeiro [nao verificado]. **Ronald autoriza o segundo fator exclusivamente nas contas integrais?** [app/api/login_helpers.py:137-173; app/core/views_contas_setores.py:273; app/docs/CORTES.md:3968]
- **3154 — ESPERA PALAVRA.** `RevisaoContas` guarda contador de concorrência. Data de revisão periódica e autor não estão nesse modelo. Incidência de revisão vencida [nao medido]. **Ronald autoriza o registro da conferência a cada 90 dias?** [app/colaboradores/models.py:819-825; app/docs/CORTES.md:3968]
- Sonda comum: `E=core.views_contas_setores._equipe().filter(is_active=True)` e `L=LogAuditoria.objects.filter(modelo='User',acao='login',usuario_id=F('objeto_id'),usuario_id__in=E.values('pk'),criado_em__date__gte=a,criado_em__date__lt=b)`. Contar contas/dias. Para pessoas, resolver a ligação no instante do acesso por `LigacaoConta.objects.filter(usuario_id=log.usuario_id,inicio__lte=log.criado_em).filter(Q(fim__isnull=True)|Q(fim__gt=log.criado_em))`. Contar `C` pelos colaboradores ligados. Para integrais, restringir E a `is_superuser=True`. Histórico de mudança de perfil [nao verificado]. [app/core/models.py:349-379; app/colaboradores/models.py:672-697; app/core/views_contas_setores.py:123-132]
- Sessões atuais podem ser contadas por `Session.objects.filter(expire_date__gte=t)`, decodificando o identificador do usuário como faz a porta existente. Sessões passadas e revisão de 90 dias não são recuperáveis por essa consulta. Para os dois pedidos, a sonda de acessos acima mede apenas exposição. [app/core/views.py:35-47; app/colaboradores/models.py:819-825]

### 3606 — CENTRAL-ABRE-FILA

- **Arquivado contado como Registro — FECHAR.** Ainda possível pelo filtro direto. Exemplo sintético: um arquivado resulta em Registro 1, em vez de Arquivado 1. Porta normal de Arquivados abre gaveta própria. Dano real [nao medido]. [app/chamados/services/painel.py:350-361,488-509; app/templates/chamados/painel_gestao.html:364-367]
- **Duas leituras — FECHAR.** Exemplo sintético de 31/12 às 12:00, encerramento às 12:00:01 pode deixar pílula 1 e lista 0 até a atualização seguinte de 120 segundos. Ocorrência real [nao medido]. Se comprovada, fatia da CENTRAL-F5. [app/chamados/services/painel.py:251,258-259,331-349,490-497; app/templates/chamados/painel_gestao.html:324-325]
- **Bytes, rolagem e altura — FECHAR como entrada independente.** São três lacunas de prova. Contextos fixos, medição do fim da lista e altura sem todas as variações. Dano real [nao medido]. Ficam na fila da CENTRAL-F5, conforme corte vigente até 03/01 às 21h, sem abrir volta exclusiva. [app/chamados/tests/test_central_filtro.py:16-59,121-139; app/docs/CORTES.md:4936-4940]
- Sonda dos dois primeiros: `B=montar_qs_filtrado(leve=True).filter(status_local__in=COBRANCA)` e `P=particionar_verbos(qs_vivos(_base=B))['mapa']`. Consultar `ChamadoColaborador` por IDs de P cujo verbo é `arquivado` e estado em `COBRANCA`; depois consultar IDs cujo verbo é `validar`, `decidir` ou `cobrar` e estado já em `TERMINAIS`. Contar `C` pela data de `criado_em`. A segunda consulta mede a corrida naquela passada. Para os três testes, sonda mínima no navegador com os contextos reais, `scrollHeight`, `innerHeight` e altura a 1920/1366. [app/chamados/models.py:52-105; app/chamados/services/verbos.py:30-62; app/chamados/tests/test_central_filtro.py:128-156]

### Fecho

| Linha anexo | Item | Saída | Motivo | Arquivo:linha |
|---:|---|---|---|---|
| 3129 | Tela velha | JA FAZ | Marca protege alteração concorrente | app/docs/BACKLOG.md:3124 |
| 3136 | Baixa do evento | JA FAZ | Pousada, fila caiu | app/docs/BACKLOG.md:3130 |
| 3136 | Vigia | FECHAR | Falso positivo possível, sem medida | app/chamados/reconciliador.py:1604 |
| 3136 | Órfã | LISTA AO DP | Uma pessoa, fila existente | app/escala/services/regeneracao.py:158 |
| 3136 | Teste combinado | FECHAR | Dano sem prova | app/chamados/tests/test_evento_preso_pela_conversa.py:111 |
| 3137 | Leitura da hora | JA FAZ | Nota inteira reconhecida | app/chamados/services/declaracao_texto.py:30 |
| 3137 | Batidas erradas | LISTA AO DP | Dois registros indevidos | app/docs/BACKLOG.md:3131 |
| 3137 | Unicode | FECHAR | Zero ocorrências medidas | app/docs/BACKLOG.md:3131 |
| 3137 | Duas saídas | LISTA AO DP | Casos abertos em competência entregue | app/docs/BACKLOG.md:3131 |
| 3140 | Foto | JA FAZ | Absorvida pelo retrato por evento | app/docs/BACKLOG.md:2848 |
| 3146 | Cinco estados | ESPERA PALAVRA | Registro sem construção | app/docs/CORTES.md:2186 |
| 3146 | Selo | FECHAR | Produtor real sem prova | app/docs/BACKLOG.md:3140 |
| 3146 | Disputa fechada | JA FAZ | Histórico e porta do admin | app/api/views.py:2504 |
| 3146 | Órfã | FECHAR | Sem produtor conhecido | app/docs/BACKLOG.md:3140 |
| 3146 | Impasse | FECHAR | Incidência sem medida | app/chamados/services/pergunta_no_aparelho.py:55 |
| 3150 | Holerite | FECHAR | Zero documentos atingidos | app/docs/BACKLOG.md:3144 |
| 3152 | Sessões | ESPERA PALAVRA | Corte manda registrar | app/docs/CORTES.md:3968 |
| 3153 | Segundo fator | ESPERA PALAVRA | Corte manda registrar | app/docs/CORTES.md:3968 |
| 3154 | Revisão periódica | ESPERA PALAVRA | Corte manda registrar | app/docs/CORTES.md:3968 |
| 3606 | Arquivado | FECHAR | Sem caso medido | app/chamados/services/painel.py:509 |
| 3606 | Corrida | FECHAR | Sem ocorrência medida | app/chamados/services/painel.py:490 |
| 3606 | Bytes | FECHAR | Prova complementar na fila | app/chamados/tests/test_central_filtro.py:16 |
| 3606 | Rolagem | FECHAR | Prova complementar na fila | app/chamados/tests/test_central_filtro.py:128 |
| 3606 | Altura | FECHAR | Prova complementar na fila | app/chamados/tests/test_central_filtro.py:135 |

**Nenhuma obra independente abre.** Os casos medidos cabem nas portas existentes, os demais carecem de prova ou aguardam a palavra do Ronald. Nenhum pedido de construtor autorizado. [CLAUDE.md:260-283; app/docs/CORTES.md:2186,3968,4936-4940]

## 02/01 07:06 · sessao 72d04d8662f5 · ENTRADA-LOTE90-0201 · leitura · origem=Code

RESUMO: achado | proximo: E4B-MUTANTES-ANCORA-VELHA, reancorar os dois mutantes | onde: app/chamados/tests/e4b_c7_mutantes.py:249

O arquivo x_1_linhas.md não estava na pasta. Usei o anexo fornecido; a confirmação independente do hash ficou [nao verificado].
**Regra comum:** medir pela fonte, separar cadastro de estrutura, incorporar à dona existente e limitar o teto. Encerramentos têm teto zero. CLAUDE.md:193,255-283; app/docs/LEIS.md:59-61,124.
**Sondas propostas, não executadas:** para cada `(m,a)` em `[(12,2026),(1,2027)]`, contar pessoas distintas e pares pessoa/dia dentro de `janela_fechamento(m,a,colaborador.empresa)`, respeitando o corte da empresa. Chamarei essa contagem de `N(pares)`. app/ponto/janelas.py:62-70; app/colaboradores/models.py:323. Exemplos abaixo são hipotéticos, salvo os números históricos do anexo.

### Leitura das dez linhas

**2413 — Premissa morta.** Continua registrada, sem construção autorizada. Comp 11: 54/1.740 chamados vivos, 48 de turno aberto em 31 pessoas, seis de filhos vivos. Fora: 20+4+1. app/docs/BACKLOG.md:2412.
- Turno: 02/12, 18h, último turno encerrado sem célula pode deixar uma cobrança aberta, quando deveria deixar zero. Emissão condicionada à transição e à célula. app/ponto/nucleo.py:40-97.
- Filhos: 03/12, 09h, último filho encerrado por caminho sem o sinal pode deixar um pai aberto, quando deveria deixar zero. app/chamados/signals.py:386-403. Incidência atual [nao medido].
- Ambos têm a porta comum; cruzam PIRAMIDE e VARREDURA-VIRA-EVENTO. Sonda: `ChamadoColaborador.objects.filter(status_local__in=VIVOS).exclude(colaborador_id__in=eventos_pendentes().values('colaborador_id'))`; selecionar `fato_da_classe(ch.modulo_origem,ch.subcategoria)` em `('turno_aberto','filhos_vivos')`, reproduzir os vetos do vigia e contar `N((ch.colaborador_id,dia_do_fato(ch,fortes=True)))`. app/chamados/management/commands/reconciliar_chamados.py:60-110; app/chamados/models.py:41-83.
- **ESPERA PALAVRA.** Nota Ronald de 27/11 20:50, somente registro. Literal em CORTES.md e prazo de soltura [nao verificado]. Autoriza medir e corrigir os dois ganchos em uma volta cada? app/docs/BACKLOG.md:1725,2412.

**2540 — Rótulos C11.** Pousado. O ícone lê o veredito que já considera cobertura, rejeição, folga e feriado. Cruza PILULA, calendário e precedência. app/ponto/services/dia_decidido.py:400-432; app/ponto/services/espelho.py:317-347; app/colaboradores/services/calendario.py:967-1004.
- 19/11 10:3x: Folga→Feriado 928 (832 sem batida); None→Folga 358 (356 com batida); None→Feriado 38; Folga→None 105. Erros zero em 56.362 dias. Pessoas [nao medido]. app/docs/BACKLOG.md:2535.
- Exemplos: 25/12 07h, um feriado recebe Feriado; 22/12 08h, uma folga julgada recebe Folga; 25/12 08h, feriado sem marca recebe Feriado; 23/12 17h, um dia julgado trabalhado fica sem ícone de folga. Todos correspondem à regra atual. app/ponto/services/dia_decidido.py:207-218,400-432.
- Sonda: para cada pessoa e janela, `espelho_do_colab(c,timezone.localdate(agora),ini,fim,agora=agora,periodo_exato=True)['dias']`; `N((c.pk,d['data']))` quando `(d['classe_dia'] or {}).get('tipo') != (d['veredito_dia'] if d['veredito_dia'] in ('folga','feriado') else None)`. app/ponto/services/espelho.py:1293-1329,1422-1425.

**2548 — Mutantes.** Dois defeitos vivos na bateria. Às 09h de 02/01, em execução hipotética, cada âncora teria zero ocorrências; o esperado é uma. A execução termina em ValueError antes da prova. app/chamados/tests/e4b_c7_mutantes.py:42,231-256,347-370.
- Cartório passou a ler `_ata_agora.ata`; outbox passou a consultar perguntas. Em 20/12, 55/55 mutantes com âncora morreram. Segundo achado de 28/12. A perda da certificação é demonstrável pelo código. app/ponto/services/cartorio.py:2204-2209; app/chamados/reconciliador.py:1842-1845; app/docs/BACKLOG.md:2543.
- Sonda mínima: contar ocorrências das duas âncoras nas fontes carregadas por `fontes_mutadas`. Incidência pessoa/dia inaplicável à bateria. O50 fechada pelo corte de 23/12, liberando o arquivo. Teto uma volta, sem arquivo produtivo compartilhado ou `!`. app/docs/CORTES.md:1612-1617.

**2636 — Raiz da disputa.** F0 e F1 prontos como levantamento, absorvidos na RAIZ. Em 11/11 02:31, três sítios em duas funções e três eleitores divergentes. Pessoas/dias [nao medido]. app/docs/BACKLOG.md:2631,2656.
- F1: 04/12 08h, motivo novo com duas disputas encerradas em 01/12 e 03/12 pode criar uma terceira; a regra manda reabrir a segunda. O eleitor administrativo já escolhe a mais recente, mas a emissão segue outro caminho. app/chamados/services/fio.py:199-211; app/chamados/services/disputa_emissao.py:580-645; app/docs/CORTES.md:983.
- F2: uma emissão às 08h pode deixar uma disputa aberta com zero perguntas. Sonda `DisputaSupervisao.objects.filter(fechada_em__isnull=True,perguntas__isnull=True)`; contar pelo colaborador e `dia_do_fato(d.chamado,fortes=True)`. app/chamados/services/disputa_emissao.py:365-389,773-787; app/chamados/models.py:1961-2009.
- F1, exposição potencial: `PerguntaDisputa.objects.filter(disputa__fechada_em__isnull=False,chamado_destino__isnull=False).values('chamado_destino_id','colaborador_id','data_evento','disputa_id')`; agrupar chamados com pelo menos duas disputas distintas e aplicar N. Ocorrência de motivo novo [nao verificado]. app/chamados/models.py:3030-3077.
- **ESPERA PALAVRA**, cruza PIRAMIDE e CENTRAL pelo fio. Cortes de 14/11 e 20/11 mandam registrar; soltura após F5 e aval próprio. Autoriza construir F1 com a matriz conferida, teto proposto de uma volta? app/docs/CORTES.md:923,983.

**2670 — Relavra de dez pessoas da comp 11.** Fechada. Em 25/11 10:07, oito movimentaram valores, duas já tinham sido relavradas às 09:25; repetição 10/10 sem movimento. A comp 09/10 ficou com hash igual. app/docs/BACKLOG.md:2665.
- Hoje a porta real recalcula o mensal e lavra o dia no mesmo caminho. Exemplo: 22/12 15h, grade com 480 minutos realizados deve refletir 480 no mensal e no dia pago. Divergência atual [nao medido]. Cruza O280 e fechamento; nova aplicação dependeria do aval de dinheiro aplicável. app/ponto/services/fechamento.py:1339-1364,1461-1507; app/docs/CORTES.md:1522-1530.
- Sonda mensal: `R=recalcular_fechamento_mes(m,a,somente_leitura=True,lavrar_dias_pagos=False,calcular_devido=True,retornar_objeto=True)`; comparar `minutos_previstos,minutos_realizados` de R com `FechamentoMensal.objects.filter(mes=m,ano=a)`, por `colaborador_id`. app/ponto/services/fechamento.py:654-680; app/ponto/models.py:455-472.
- Sonda diária: para cada `pk,x` em `R.items()`, `ab,pr,re=por_dia_da_grade(grade_do_fechamento(x))`; contar N dos `DiaPago.objects.filter(colaborador_id=pk,mes=m,ano=a,versao='motor',tipo='dia')` com previsto ou realizado divergente de `pr.get(d.data,0)` ou `re.get(d.data,0)`. A atribuição à classe histórica exclusiva permanece [nao verificado]. app/ponto/models.py:341-378; app/ponto/services/dia_pago.py:386-417; app/folha/export.py:390-400.

**2774 — BO C6.** Itens 1, 2 e 4 pousados em 20/12, com API, PDF, SLA e manual lendo a fonte. Exemplo: 22/12 09h, um chamado `em_analise` aparece como Em apuração. Correspondência individual dos três achados originais [nao verificado]. app/docs/BACKLOG.md:2769; app/chamados/services/verbos.py:114-119; app/chamados/tests/test_rotulo_do_estado_nos_leitores.py:72-172.
- Item 3, alcance zero: fecha. Descrição específica e consulta correspondente [nao verificado]. Item 5, guarda de Reabrir pousada 20/12 05:49; 720 logins potencialmente alcançavam a porta, zero usos gravados em 179. Às 09h de 22/12, uma tentativa sem autorização recebe recusa, conforme a regra. app/docs/BACKLOG.md:2769; app/chamados/views.py:1614-1619.
- Sonda de ocorrências gravadas: `FollowupChamado.objects.filter(conteudo__startswith='[Reabertura do questionario - ').select_related('chamado')`; N por chamado.colaborador_id e data local de criado_em. Acesso sem registro [nao verificado]. app/chamados/models.py:1892-1909; app/chamados/views.py:1692. Cruza supervisor/CENTRAL.

**2775 — BO RF2.** Obra fechada em 21/12. Permanecem resíduos sem medida atual. Teto zero nas saídas simples. app/docs/BACKLOG.md:2770.
- (1) Estado desconhecido ainda vira Encerrado. Exemplo 22/12 10h, um estado inválido deveria aparecer desconhecido. Sonda `C.objects.exclude(status_local__in=[k for k,_ in C.STATUS_CHOICES])`, sendo C `ChamadoColaborador`; N pelo juiz do fato. FECHAR sem caso comprovado. app/chamados/services/verbos.py:162-167; app/chamados/models.py:42-67.
- (2) SLA ainda omite de quem espera resposta. Exemplo 22/12 12h, última resposta DP em 21/12 10h: 26h, faltando nomear a resposta. Sonda `FollowupChamado.objects.filter(autor_tipo='sistema',conteudo__startswith='⚠️ SLA estourado — sem resposta há')`, N por chamado.colaborador_id e data local de criado_em. app/chamados/management/commands/alertar_chamados_sla.py:42-50; app/chamados/models.py:1892-1909.
- (3), (6), (7), (8) Associação individual, exemplo e consulta [nao verificado]. Manual e textos residuais existem; nenhum dano fornecido. app/templates/core/manual.html:203-208; app/templates/chamados/detalhe_local.html:392.
- (4) Seletor oferece movimentos recusados. Em 22/12 10h, um gestor comum vê Reabrir onde a porta recusa; deveria omitir. Sonda potencial `N((c.colaborador_id,dia_do_fato(c)) for c in C.objects.all() if any(not c.pode_transicionar(s,perfil='dp')[0] for s in ('em_analise','resolvido','fechado','aberto')))`. Exposição efetiva [nao medido]. Cruza CENTRAL/supervisor; só retomaria pela dona. app/templates/chamados/detalhe_local.html:367-375; app/chamados/models.py:134-140.
- (5) Já faz. 380 pessoas, 3.687 chamados históricos. Em 22/12 10h, uma pergunta aguardando titular aparece como Falta a sua resposta. Sonda por pessoa: `foto={}; qs=chamados_visiveis_colab(c,hoje=H,fotografia=foto)`; N de `(p.colaborador_id,p.data_evento)` das perguntas de `foto['perguntas_do_fio'].get(ch.pk,())` com `pergunta_viva(p,hoje=H)` e `espera_o_texto_do_colaborador(p)`. Mede classe exposta; divergência atual [nao verificado]. app/api/views.py:1119-1148; app/chamados/services/fio.py:252-279; app/chamados/models.py:3038-3061.
- (9) Dois relógios persistem. Em 31/12 23:59:59→01/01 00h, um silêncio vencido entre consultas pode entrar na segunda foto; deveria valer o primeiro instante. Sonda: diferença simétrica dos PKs de `qs_na_fila(agora=t1)` e `qs_na_fila(agora=t2)`, N pelo juiz do fato. Instantes reais [nao verificado]. app/chamados/management/commands/alertar_chamados_sla.py:25-29; app/chamados/services/painel.py:162-194.
- Corte 21/12 07:45 soltou RF2, opção b, texto pela projeção, uma volta e opus; cumprida. app/docs/CORTES.md:1212.

**2820 — O169.** Idade já não fecha cluster. Exemplo 01/12 08h02/08h04, duas órfãs e assinatura viva: em 17/12 o chamado continua vivo corretamente. O contador mede encerramento sem lastro, não identifica idade; mutante de idade existe. app/ponto/services/cluster_espurio.py:45-151; app/ponto/tests/test_o169_legado_encerrado_por_idade.py:222-225.
- Legado: três medidos em 10/11 09h17, dez legado e quatro admin excluídos. Porta de reabertura existe; v5 registrado como pousado. Ramo trancado ainda retorna PAROU_SEM_PORTA. Resíduo trancado atual [nao verificado]. Corte TRES-ITENS literal [nao verificado]. app/docs/BACKLOG.md:2815; app/docs/CORTES.md:877; app/docs/RELATO-ARQUIVO.md:46806; app/ponto/services/cluster_espurio.py:229-305.
- Sonda: `C.objects.filter(pk__in=contador_cluster_encerrado_sem_lastro()['pks'])`, N por `dia_do_fato(ch,fortes=True)`, estratificando `ch._dia_em_competencia_trancada()`. Cruzamento PIRAMIDE. Eventual escrita em exportada exige `!`. app/ponto/services/cluster_espurio.py:90-151; CLAUDE.md:193-196.

**2835 — Sombra.** Erro ainda possível: espera da trava de 31/12 23h59 até 01/01 00h01, carimbo 20261231 e base 2027-01-01; cobertura pode recusar uma base que deveria aceitar. Sonda mínima com esses relógios e `cobre(carimbo,ini,fim,hoje=date(2027,1,1))`. Incidência [nao medido]; sem modelo de espera da trava. app/core/sombra_cobertura.py:32-45; bin/sombra.sh:83,199,427,573.
- Absorvida em SOMBRA-CARIMBO-MENTE, aguarda SONDA-SEM-GRANT; uma volta proposta. Observar moratória de ferramenta até sua soltura. app/docs/BACKLOG.md:2825,2829,3445; app/docs/CORTES.md:5157.

**2916 — TIPO V5.** Dois helpers ainda consultam relógio próprio. Em 20/12 23h59→21/12 00h01, um caso exclusivo da comp 12 pode resultar zero pela troca de janela; deveria permanecer um. Incidência [nao medido]. app/ponto/management/commands/tripwire_celulas.py:85,249,362,380,391.
- Sonda por empresa e competência: `P=set(Colaborador.objects.filter(empresa=e).values_list('pk',flat=True)); i,f=janela_fechamento(m,a,e)`; N de `{(p,d) for p,d,*_ in fn(i,f)[0] if p in P}` para cada `fn` em `(medir_pausa_faltando,medir_sobra_com_tipo_trocado)`. app/ponto/management/commands/tripwire_celulas.py:70-115,201-300.
- Vigia: turno 20/12 22h→21/12 06h10, uma saída órfã lavrada na ata do dia 20 pode ser perdida pela busca civil. O produtor usa as duas atribuições. Sonda: `V=set(censo(m,a)['casos'])`; confrontar cada borda posicionável de `turnos_do_colab(c,i,f)` com `sobras_da_ata` das células dos dias vizinhos, consultadas por `CelulaDia.objects.filter(colaborador=c,data__range=(i-um,f+um))`, casar `batida_id`, contar N das bordas ausentes de V. Legado sem ID [nao verificado]. app/ponto/services/vigia_pareador_celula.py:76-116; app/escala/services/leitor_celula.py:254-278; app/escala/utils.py:1986-2012.
- **ESPERA PALAVRA**, dívida DIA/PIRAMIDE, turno. Cortes congelam a sobra na grade. Autoriza medir e corrigir o vigia junto à dívida da sobra, em uma volta? app/docs/BACKLOG.md:2899; app/docs/CORTES.md:3691-3700,3750.

### Fecho

| Linha anexo | Item | Saída | Motivo | Onde |
|---|---|---|---|---|
| 2413 | Turno | ESPERA PALAVRA | Registro sem construção | app/docs/BACKLOG.md:2412 |
| 2413 | Filhos | ESPERA PALAVRA | Mesmo corte | app/docs/BACKLOG.md:2412 |
| 2540 | Folga→Feriado | JA FAZ | Ícone pelo veredito | app/ponto/services/espelho.py:347 |
| 2540 | None→Folga | JA FAZ | Ícone pelo veredito | app/ponto/services/espelho.py:347 |
| 2540 | None→Feriado | JA FAZ | Ícone pelo veredito | app/ponto/services/espelho.py:347 |
| 2540 | Folga→None | JA FAZ | Ícone retirado pelo veredito | app/ponto/services/dia_decidido.py:207 |
| 2548 | Cartório | OBRA | Âncora inválida interrompe a prova | app/chamados/tests/e4b_c7_mutantes.py:249 |
| 2548 | Outbox | OBRA | Segunda âncora inválida | app/chamados/tests/e4b_c7_mutantes.py:231 |
| 2636 | F0 | FATIA DE RAIZ | Levantamento já incorporado | app/docs/BACKLOG.md:2656 |
| 2636 | F1 | ESPERA PALAVRA | Aval próprio após F5 | app/docs/CORTES.md:983 |
| 2636 | F2 | ESPERA PALAVRA | Cópia estacionada | app/docs/CORTES.md:923 |
| 2670 | Relavra | JA FAZ | Aplicação encerrada e repetição zerada | app/docs/BACKLOG.md:2665 |
| 2774 | 1 | JA FAZ | Pouso fatia A | app/docs/BACKLOG.md:2769 |
| 2774 | 2 | JA FAZ | Pouso fatia A | app/docs/BACKLOG.md:2769 |
| 2774 | 3 | FECHAR | Alcance zero | app/docs/BACKLOG.md:2769 |
| 2774 | 4 | JA FAZ | Pouso fatia A | app/docs/BACKLOG.md:2769 |
| 2774 | 5 | JA FAZ | Guarda presente | app/chamados/views.py:1614 |
| 2775 | 1 | FECHAR | Sem caso medido | app/chamados/services/verbos.py:166 |
| 2775 | 2 | FECHAR | Aviso simples, alcance desconhecido | app/chamados/management/commands/alertar_chamados_sla.py:42 |
| 2775 | 3 | FECHAR | Dano não demonstrado | app/docs/BACKLOG.md:2770 |
| 2775 | 4 | FECHAR | Exposição real não medida | app/templates/chamados/detalhe_local.html:367 |
| 2775 | 5 | JA FAZ | Espera do titular na API | app/api/views.py:1148 |
| 2775 | 6 | FECHAR | Dano não demonstrado | app/docs/BACKLOG.md:2770 |
| 2775 | 7 | FECHAR | Dano não demonstrado | app/docs/BACKLOG.md:2770 |
| 2775 | 8 | FECHAR | Dano não demonstrado | app/docs/BACKLOG.md:2770 |
| 2775 | 9 | FECHAR | Incidência não medida | app/chamados/services/painel.py:192 |
| 2820 | Idade e contador | JA FAZ | Lastro governa fechamento | app/ponto/services/cluster_espurio.py:90 |
| 2820 | Legado | JA FAZ | Porta presente, sem resíduo comprovado | app/ponto/services/cluster_espurio.py:229 |
| 2835 | Relógio | FATIA DE SOMBRA-CARIMBO-MENTE | Mesmos arquivos e causa | app/docs/BACKLOG.md:2829 |
| 2916 | Relógio 1 | FECHAR | Nenhuma incidência demonstrada | app/ponto/management/commands/tripwire_celulas.py:85 |
| 2916 | Relógio 2 | FECHAR | Nenhuma incidência demonstrada | app/ponto/management/commands/tripwire_celulas.py:249 |
| 2916 | Dia civil | ESPERA PALAVRA | Dívida da sobra congelada | app/docs/CORTES.md:3750 |

### Pedido do construtor — E4B-MUTANTES-ANCORA-VELHA

**CASO-DE-ORIGEM** — 20/12 e 28/12, dois mutantes com âncora obsoleta. app/docs/BACKLOG.md:2543.
**ARQUIVOS** — app/chamados/tests/e4b_c7_mutantes.py.
**decisoes** — Reancorar ambos na fonte atual, preservando a intenção de cada mutação. app/ponto/services/cartorio.py:2204; app/chamados/reconciliador.py:1842.
**RED** — Prova selecionada exige uma ocorrência por âncora; hoje encontra zero e lança ValueError. Depois, controles verdes e mutantes mortos. app/chamados/tests/e4b_c7_mutantes.py:347-370.
**leitores** — Executor dos mutantes. app/chamados/tests/e4b_c7_mutantes.py:339-383.
**escritores** — Nenhum produtivo. app/chamados/tests/e4b_c7_mutantes.py:249.
**perguntas de lei** — 0. Lei da origem e da prova existente. app/docs/LEIS.md:59-61.
**PROIBIDO** — Alterar produto, enfraquecer a asserção, suprimir mutantes ou tocar dinheiro, escala e vínculo. CLAUDE.md:193-196.
**TETO** — Uma volta proposta. CLAUDE.md:277-282.

## 02/01 07:06 · sessao c8bd231281f9 · ENTRADA-LOTE91-0201 · leitura · origem=Code

RESUMO: achado | proximo: nenhuma | onde: app/docs/BACKLOG.md:3099

O anexo está no pedido. Na cópia, as dez linhas recuaram cinco posições. A confirmação independente do hash ficou [nao verificado].

**Regra comum:** nenhuma entrada independente passou pelas cinco perguntas. Teto de novas obras: 0 voltas. Alterações em motor, competência exportada, escala ou vínculo exigem `!`. Fato de cadastro segue ao DP. CLAUDE.md:202-205,255-283; app/docs/LEIS.md:124.

**Medidas e sondas somente leitura** — para cada `(a,m)` em `[(2026,12),(2027,1)]`, `J(c)=janela_fechamento(m,a,c.empresa)` e `N(P)=(len({p for p,d in P}),len(set(P)))`, sendo P os pares pessoa/dia. app/ponto/janelas.py:66-70. Resultados atuais [nao medido].
- **3085:** 26/12, 21:39: zero internos expostos; contador corrigido em 40 pessoas. Antes, 410 pessoas alcançavam internos. Sonda `N({(c.pk,d) for c in Colaborador.objects.filter(usuario__isnull=False) for d in chamados_do_colab(c).filter(modulo_origem__in=MODULOS_INTERNOS,criado_em__date__range=J(c)).dates('criado_em','day')})`. Conta exposição atual pelo leitor real. app/docs/BACKLOG.md:3080; app/docs/CORTES.md:2418; app/chamados/services/janela_colab.py:49; app/chamados/models.py:52-82.
- **3086:** 25/12, 15:23, texto correto em 57/57 pessoas. Caso do corte: entrada 06h, saída 12h, botão **Volta do intervalo**; entrada 06h, toque 06h05, pergunta antes de enviar. Avisos de 45 perguntas mostra 20, 40, 45. Sonda `N({(c.pk,d) for c in Colaborador.objects.all() for d in Batida.objects.filter(colaborador=c,canal='pwa',timestamp__date__range=J(c)).dates('timestamp','day')})`. Para Avisos, `consulta_do_app(c)['pendentes']`, recortando `data_evento` por J(c). Exposição, cliques históricos [nao verificado]. app/docs/CORTES.md:2066-2075; app/ponto/models.py:27-53; app/chamados/models.py:3051-3061.
- **3104:** em 25/12, 315 Decidir sem ação e 156 esperando colaborador. Em 30/12, 08:46, chamado 40541 com 33 batidas, 24 dentro. Sonda `q=qs_vivos(); v=particionar_verbos(q)['mapa']; D=dias_do_fato(q); N({(c.colaborador_id,D[c.pk]) for c in q if v[c.pk]=='decidir' and D.get(c.pk) and (competencia_do_chamado(c).ano,competencia_do_chamado(c).mes)==(a,m) and tarefa_do_dia(c.colaborador,D[c.pk],agora)['fio']==r})`, separando `r='nada'` e `r='colab'`. app/docs/CORTES.md:2130,4084; app/chamados/services/verbos.py:30; app/chamados/juizes.py:197,2678.
- **3104/3105:** `N(CasoResolverLavrado.objects.filter(competencia_ano=a,competencia_mes=m,folha_paga=False,motivo=r,dia__isnull=False).values_list('colaborador_id','dia'))` para cada motivo. Conferir HE pela função `itens_sem_decisao(e,m,a,limite=e.limite_decisao_he_min,so_acima=True,leitura_curta=True)`, que devolve pessoa:data:minutos. Em 25/12: 875 consultas/0,6s, 1.587 dias HE; GPS 224 pessoas/9s; perguntas 5s, lista 23–25s. Tempos atuais [nao medido]. app/chamados/models.py:5652-5676; app/ponto/services/gestao_he.py:412-465; app/docs/BACKLOG.md:3100.
- **3107/3108:** 581 pessoas em 25/12, 18:41; 52/52 recortes conferidos. Sonda `N({(x['colab'],d) for R in RetratoFolha.objects.filter(ano=a,mes=m).values_list('linhas',flat=True) for x in R for d in x.get('datas',[])})`. Rescisões: `N(ExportacaoRescisaoParticipante.objects.filter(ano=a,mes=m,substituido_por__isnull=True).values_list('colaborador_id','data_demissao'))`. Prazo, tipo de aviso e falha visual [nao medido]. app/docs/CORTES.md:2139; app/docs/BACKLOG.md:3101; app/folha/models.py:270-285,389-455.
- **3113/3114:** 553 pessoas, 216 postos, 25/12, 19:28. Por dia civil `d` dos meses pedidos, formar P com `LigacaoConta.objects.filter(especie='campo',inicio__date__lte=d).filter(Q(fim__isnull=True)|Q(fim__date__gt=d)).values_list('colaborador_id',flat=True)` e aplicar N(P). Mede contas expostas; gestos, foco e avisos perdidos [nao medido]. app/docs/CORTES.md:2157; app/colaboradores/models.py:672-685.
- **3121/3123:** três suítes derrubadas em 27/12 pelo item 18; demais falhas individuais em produção [nao verificado]. Sonda de exposição Situacional `N(CelulaDia.objects.filter(data__year=a,data__month=m).values_list('colaborador_id','data'))`. Para Férias, `N(Ausencia.objects.filter(data__year=a,data__month=m,agendamento_ferias__isnull=False).values_list('colaborador_id','data'))`. Falha de navegador exige reprodução controlada; contagem histórica de gestos [nao verificado]. app/docs/BACKLOG.md:3116,3118; app/escala/models.py:1978-1982; app/ponto/models.py:774-781,827.
- **Cortes pendentes:** as esperas abaixo são sem data de liberação. O prazo de 26/12, 18:58, era a dispensa de rito. Limpeza da Central exige outra palavra; F4 já permite medir e corrigir velocidade dentro de uma volta. app/docs/CORTES.md:2146-2147,2168-2169,3801,3912-3913,4055. Exemplos datados de erro **hoje**, além das medidas históricas acima, [nao verificado].

| Linha do anexo | Item | Saída | Motivo | Onde |
|---|---|---|---|---|
| 3085 | Sigilo e GET | JA FAZ | Universo exclui internos; GET monta mensagens antes do carimbo. | app/chamados/services/janela_colab.py:49; app/chamados/views_arquivar.py:219; app/chamados/views.py:418; app/api/views.py:1126,1188; app/docs/BACKLOG.md:3077,3080 |
| 3086 | Botão, última batida, pergunta, Avisos | JA FAZ | Quatro entregas pousadas; pergunta não bloqueia pela L-030. | app/core/views.py:255; app/ponto/services/tela_de_bater.py:17-52; app/templates/ponto/bater_ponto_v2.html:350-382; app/chamados/views.py:683; app/docs/LEIS.md:78 |
| 3104 | GPS individual | ESPERA PALAVRA | Hoje recusa uma e aceita restantes. Autoriza decisão individual? | app/chamados/services/acoes_chamado.py:398-428; app/docs/CORTES.md:4084-4085 |
| 3104 | Etapa 2, botões | JA FAZ | Gaveta utiliza portas existentes de resolução. | app/chamados/services/resolver_caso.py:450-495 |
| 3104 | 315 Decidir sem ação | ESPERA PALAVRA | Autoriza tratar divergências confirmadas na Pirâmide dos Juízes? | app/chamados/juizes.py:197; app/docs/CORTES.md:2130 |
| 3104 | 156 esperando colaborador | ESPERA PALAVRA | Autoriza alinhar Decidir ao juiz onde a divergência persistir? | app/chamados/services/tarefa_do_dia.py:1317; app/docs/CORTES.md:2130 |
| 3104 | Mais, seleção, cobrança, trilha | JA FAZ | Absorvidos pela F5 e pela lista. | app/docs/BACKLOG.md:3125; app/docs/CORTES.md:3062-3070 |
| 3104 | GPS ausente | ESPERA PALAVRA | Autoriza completar a porta de decisão antes da troca? | app/chamados/catalogo/natureza.py:72-76; app/docs/CORTES.md:2370 |
| 3104 | Cobrar duas vezes | JA FAZ | Reserva sob trava impede envio duplicado. | app/chamados/views_cobrar.py:65-151 |
| 3104 | Etapa 3(a) | JA FAZ | Pílula Resolver abre pela Central com contexto. | app/templates/chamados/painel_gestao.html:594-615 |
| 3104 | Etapa 3(b) | JA FAZ | Folha abre caso da pessoa na Resolver. | app/templates/folha/_gestao_lista.html:35 |
| 3104 | Etapa 3(c) | ESPERA PALAVRA | Botão saiu. Autoriza retirar rota antiga na limpeza? | app/chamados/urls.py:28; app/docs/CORTES.md:4873-4884 |
| 3104 | Etapa 3(d) | ESPERA PALAVRA | Equipe abre Histórico. Autoriza sete dias e contagem por assunto? | app/core/atos_de_gestao.py:703-745; app/docs/CORTES.md:4884 |
| 3104 | Etapa 3(e) | ESPERA PALAVRA | Autoriza pousar a permissão da Resolver após seu teste? | app/docs/CORTES.md:3908-3920 |
| 3104 | Responder robusto e aviso | FECHAR | Callback pode falhar após commit; ocorrência real não medida. | app/chamados/services/fio.py:1298-1311,1351 |
| 3104 | Ordem das travas | FECHAR | Ordem divergente; bloqueio real não medido. Reabertura exige `!`. | app/escala/services/propositor.py:730-767; app/colaboradores/services/vinculo.py:510-520; app/ponto/portas/celula.py:275-301 |
| 3104 | HE, minutos e motivo da saída | ESPERA PALAVRA | Autoriza reler minutos sob trava e informar a causa? | app/chamados/services/resolver_he.py:101-165; app/docs/CORTES.md:2585-2593 |
| 3104 | Teste de sigilo pela gaveta | FECHAR | Guarda existente e testada pelo fio; dano não demonstrado. | app/chamados/services/fio.py:1298-1300; app/docs/BACKLOG.md:3099 |
| 3104 | Símbolos de espera | ESPERA PALAVRA | Autoriza símbolo da Resolver e da gaveta comum? | app/templates/core/_drawer_generico.html:29; app/docs/CORTES.md:2719 |
| 3104 | Limpeza, itens 1–4 do mapa | ESPERA PALAVRA | Autoriza construir a limpeza na ordem registrada? | app/docs/CORTES.md:3912-3913,4055 |
| 3105 | 1 | JA FAZ | F4 usa leitura curta da HE, evitando cadastro individual. | app/ponto/services/gestao_he.py:448-465 |
| 3105 | 2 | FATIA DE CENTRAL-DE-ACAO-LISTA-F4 | História GPS ainda custa; cruza geofence e juiz do dia. | app/ponto/services/geofence.py:344-401; app/chamados/juizes.py:197-235 |
| 3105 | 3 | FATIA DE CENTRAL-DE-ACAO-LISTA-F4 | Tabela absorveu leitura; medir velocidade restante dentro do teto. | app/chamados/services/resolver_lavrado.py:122-150; app/docs/CORTES.md:3801 |
| 3105 | 4 | JA FAZ | Preserva posto e praça escolhidos sem casos. | app/chamados/services/resolver.py:117-150 |
| 3105 | 5 | JA FAZ | Texto diz distância do posto; teste com 405 metros. | app/chamados/services/resolver_caso.py:198; app/chamados/tests/test_resolver_decide.py:623 |
| 3105 | 6 | JA FAZ | HE sem leitura recebe indicação própria. | app/chamados/views_resolver.py:230-303 |
| 3105 | 7 | JA FAZ | Teste verifica a dica Aberto em. | app/chamados/tests/test_resolver.py:573-577 |
| 3105 | 8 | JA FAZ | Indicador de espera e data sem envio por dígito. | app/templates/chamados/_js_resolver.html:120-139,228-243 |
| 3105 | 9 | JA FAZ | Finalmente desfaz a marca de folha paga. | app/chamados/tests/test_resolver.py:264-269 |
| 3107 | Desligar, prévia, TXT | JA FAZ | Rescisão pousou parcialmente pela UI-RESCISAO-V2 em 30/12. | app/docs/BACKLOG.md:1546; app/folha/views_rescisao.py:197-223 |
| 3107 | Prazo e tipo de aviso | ESPERA PALAVRA | Autoriza prazo do artigo 477 e tipo de aviso? | app/docs/CORTES.md:3804 |
| 3107 | Fechar e reabrir mês | ESPERA PALAVRA | Autoriza incluir fechamento e reabertura mensal? | app/docs/CORTES.md:3093 |
| 3107 | Conferência contra mês anterior | ESPERA PALAVRA | Autoriza conferência geral contra a competência anterior? | app/docs/CORTES.md:2147 |
| 3107 | Troca no menu | JA FAZ | Folha tornou-se o caminho do menu em 29/12. | app/docs/BACKLOG.md:3132; app/templates/base.html:140-145 |
| 3108 | 1 | JA FAZ | PDF absorveu o vocabulário da Folha. | app/folha/views_retrato.py:446-476 |
| 3108 | 2 | JA FAZ | Filtro Dias agora fica visível e removível. | app/templates/folha/_gestao_barra.html:8 |
| 3108 | 3 | JA FAZ | Barra responsiva comprovada por teste de 500px. Cruza PÍLULA. | app/templates/core/_barra_gestao.html:64-68; app/folha/tests/test_smoke_gestao_folha.py:1127-1154 |
| 3113 | Gestão pelo endereço antigo | ESPERA PALAVRA | Autoriza liberar os quadros administrativos pelo celular? | app/core/views_supervisao_campo.py:95-98; app/docs/CORTES.md:2168,4008 |
| 3114 | 1 | JA FAZ | Releitura concorrente protegida; falha residual sem dano medido. | app/templates/core/partials/_supervisores_script.html:246-265,732-737 |
| 3114 | 2 | FECHAR | Busca exclui desligados; falta de teste sem dano. | app/core/views_supervisao_campo.py:211-225 |
| 3114 | 3 | JA FAZ | Arraste de pessoa inelegível desabilitado. | app/templates/core/partials/_supervisores_script.html:506-519 |
| 3114 | 4 | FECHAR | Fluxo de inclusão mudou; perda de foco não medida. | app/templates/core/partials/_supervisores_script.html:417-425,464-468 |
| 3114 | 5 | JA FAZ | Barra preserva app=1. | app/core/views_painel_campo.py:36-65 |
| 3114 | 6 | FECHAR | Duplicação sem dano; cruza gaveta do posto da PÍLULA. | app/templates/colaboradores/partials/_gaveta_posto_script.html:14-23 |
| 3114 | 7 | JA FAZ | Gaveta fecha quando supervisor desaparece. | app/core/views_painel_campo.py:163-170 |
| 3114 | 8 | JA FAZ | Seletor antigo substituído por habilitação com confirmação. | app/templates/core/partials/_supervisores_script.html:407-413 |
| 3114 | 9 | FECHAR | Supervisor já habilitado fica fora da busca de inclusão. | app/core/views_supervisao_campo.py:211-225 |
| 3114 | 10 | FECHAR | Data da ligação não exibida; dano não demonstrado. | app/templates/core/partials/_supervisor_gaveta.html:4 |
| 3114 | 11 | JA FAZ | Arraste de texto externo ignorado. | app/templates/core/partials/_supervisores_script.html:506-545 |
| 3114 | 12 | JA FAZ | Fluxo antigo substituído por confirmação de habilitação. | app/templates/core/partials/_supervisores_script.html:407-425 |
| 3114 | 13 | FECHAR | Releitura ainda pode fechar inclusão; ocorrência real não medida. | app/templates/core/partials/_supervisores_script.html:271-288,732-737 |
| 3121 | 1 | FECHAR | Outra forma de chamada admitida; caso concreto atual não provado. | app/core/tests/test_selo_smoke_processo.py:1478-1483 |
| 3121 | 2 | FECHAR | Distinção HTTP/carga incompleta; sem dano de produto. | app/pautas/tests/test_smoke_clique_pauta_escrever.py:48-66,158-164 |
| 3121 | 3 | FECHAR | Resposta artificial limitada a GET e recursos fixos. | app/core/tests/smoke_feriado_chromium.js:300-335 |
| 3121 | 4 | FECHAR | Teste já distingue grupos de erros; saldo sem dano. | app/core/tests/test_smoke_chromium.py:188-198 |
| 3121 | 5 | JA FAZ | Navegador lançado tarde recolhido. | app/core/tests/smoke_processo.py:20-60,158-176 |
| 3121 | 6 | FECHAR | Esperas internas presentes; falha concreta não provada. | app/escala/tests/test_smoke_clique_wizard_preview.py:82-91 |
| 3121 | 7 | FECHAR | JavaScript fora do censo; sem dano provado. | app/core/tests/test_selo_smoke_processo.py:1478-1483 |
| 3121 | 8 | FECHAR | Testes de troca existentes; saldo específico não demonstrado. | app/core/tests/test_smoke_feriado_chromium_encerramento.py:554-588 |
| 3121 | 9 | FECHAR | Comentários antigos sem efeito demonstrado. | app/core/tests/smoke_feriado_chromium.js:141-143 |
| 3121 | 10 | FECHAR | Ordem distinta de sinais sem falha real demonstrada. | app/core/tests/smoke_feriado_chromium.js:276-283 |
| 3121 | 11 | FECHAR | Contexto conferido; versão ultrapassada sem ocorrência demonstrada. | app/core/tests/smoke_feriado_chromium.js:83-101 |
| 3121 | 12 | FECHAR | Teste retém busca, sem provar chegada; dano não demonstrado. | app/pautas/tests/test_smoke_clique_pauta_escrever.py:202-204 |
| 3121 | 13 | FECHAR | Testa resultado final, falta etapa intermediária; sem dano. | app/escala/tests/test_smoke_clique_wizard_preview.py:205-210 |
| 3121 | 14 | FECHAR | Identidade do episódio c12 [nao verificado]. | app/docs/BACKLOG.md:3116 |
| 3121 | 15 | FECHAR | Janela curta permanece; falha concreta não demonstrada. | app/core/tests/smoke_feriado_chromium.js:64,149 |
| 3121 | 16 | FECHAR | Três testes citados, identidades [nao verificado]. | app/docs/BACKLOG.md:3116 |
| 3121 | 17 | FECHAR | Cadastro sujo em teste; dano de produção não demonstrado. | app/chamados/tests/test_o44_tranca_nao_barra_o_toque.py:309 |
| 3121 | 18 | JA FAZ | Teto proporcional, encerramento ampliado e resultado serializável. | app/core/tests/smoke_processo.py:138-151; app/core/runner_quarentena.py:70-95 |
| 3121 | 19 | FATIA DE PILULA-UMA-MEDIDA | Anexo registra cura c78; cópia conserva caminho anterior. | app/core/tests/test_smoke_supervisao_campo.py:141-162; app/colaboradores/tests/test_ficha_no_modelo.py:64 |
| 3123 | 1 | FECHAR | Órfão sujeito à L-111; retirada cruza gaveta protegida da PÍLULA. | app/templates/core/_drawer_generico.html:139-146; app/docs/LEIS.md:139; app/docs/CORTES.md:5134-5140 |
| 3123 | 2 | JA FAZ | Paginação Situacional e segunda troca de Férias têm testes. | app/core/tests/test_modelo_da_casa.py:132-157; app/core/tests/test_smoke_gaveta_carrega_uma_vez.py:235-300 |
| 3123 | 3 | FECHAR | Contagem fixa de imagens permanece; dano não demonstrado. | app/core/tests/test_smoke_gaveta_carrega_uma_vez.py:229-233 |
| 3123 | 4 | FECHAR | Comentário ultrapassado sem efeito na execução. | app/templates/ponto/partials/_troca_de_plantao.html:3 |

Nenhuma obra independente abre. Portanto, nenhum pedido de construtor. CLAUDE.md:255-283.

## 02/01 07:06 · sessao f95b24cb4b87 · ENTRADA-LOTE89-0201 · leitura · origem=Code

RESUMO: achado | proximo: nenhuma | onde: app/docs/BACKLOG.md:3074

O erro de autoria na remarcação de férias permanece, mas já tem saída pela lista ao DP. Nenhuma entrada demonstrou condições para abrir obra independente. `app/docs/BACKLOG.md:3074`, `CLAUDE.md:261-283`.

**Base da leitura:** a linha 2653 do anexo passou para 2648. O arquivo `x_1_linhas.md` e os logs citados não estão disponíveis na cópia [nao verificado]. Usei o anexo recebido e os registros versionados. [nao verificado]

**Sondas comuns:** nas consultas abaixo, `S(P)` conta, para cada competência, `len(P)` pares distintos `(colaborador_id,data)` e `len({c for c,d in P})` pessoas distintas. A competência é determinada pelo fim de `janela_atual(d,colaborador.empresa)`, para 12/2026 e 01/2027. Janeiro é medido até 02/01. Campos e juiz em `app/colaboradores/models.py:46,285`, `app/ponto/janelas.py:66-75`. Resultados atuais [nao medido], inclusive a prova de falsos positivos e negativos exigida por `CLAUDE.md:263-269`.

### Leitura das dez linhas

**2012 — V-FASE-FILA-FIO-ADMIN-SEM-PORTA.** JA FAZ. Fechada em 17/12. C10 oferece o Plano de Folgas do vínculo daquele dia mesmo antes do piso. O vigia lê o dono publicado pela lista. Caso de teste 17/10/2026, 07:00–19:00, hoje aparece a porta que faltava. `app/escala/services/cadastro_realidade.py:1176-1183`, `app/chamados/services/vigia_fio.py:204-210`, `app/escala/tests/test_o261_v_fase_na_lista.py:210-245`.
B. Por empresa e competência, chamar `lista(empresas=[e.pk],hoje=h,agora=instante)` com `h=min(fim_da_competencia,hoje)`. `S({(v['colab_id'],date.fromisoformat(x['data'][:10])) for _,ls in dados['postos'] for v in ls for x in v['assinaturas'] if x['codigo']=='C10' and not x['aplicavel'] and x['dono_do_dia']=='CADASTRO' and not x.get('url_folga')})`. A lista tem horizonte próprio, portanto o passado integral [nao verificado]. Cruza CENTRAL-F5 e PIRÂMIDE. Teto 0. `app/escala/services/cadastro_realidade.py:475-488,918-921,1212-1214`.

**2105 — LASTRO-PARTE-2.** JA FAZ. Fechada 24/11, 09:14. O evento fecha pelo marco e o cron somente vigia. Medida de 05/11, 11:3x: zero escapes, cinco retidos, 31 notas, 28 no laço #29292. Casos #35623/#33126/#36045, dias e horas [nao verificado]. `app/docs/BACKLOG.md:2105`, `app/ponto/services/lastro.py:448-524`, `app/config/crons.py:806-807`. L-060/L-061, `app/docs/LEIS.md:96-97`.
B. `r=lastro.julgar(); S({(ch.colaborador_id,d) for ch,marca,d in lastro.com_lastro_sem_evento(r)})`. Contar retidos separadamente com `r['retido_pelo_fechamento']`. Mede sobreviventes atuais da fila. Histórico dos já encerrados [nao verificado]. Cruza PIRÂMIDE em `app/chamados/reconciliador.py:1799-1803`. Teto 0.

**2106 — LASTRO-PARTE-2-FILA-OPUS.** Pouso parcial em 17/12, 22:24. A situação atual de cada achado segue abaixo. `app/docs/BACKLOG.md:2106`, `app/docs/RELATO.md:16359`.

- Hora: FECHAR. `or hora` permanece, mas 00:00 é texto não vazio. A suspeita de col194 foi descartada em 06/11. Nenhum erro demonstrado. `app/ponto/services/lastro.py:398`, `app/escala/utils.py:327`, `app/docs/BACKLOG.md:2107`.
- Isenção: FECHAR. A contagem do cartório diverge do status, mas o juiz devolve absolvição antes de usar essa contagem. Dano [nao medido]. `app/ponto/services/cartorio.py:1700-1703`, `app/ponto/services/status_dia.py:184-191`, `app/ponto/supra_juiz.py:271-274`.
- Leitores da lâmpada: JA FAZ. Isenção às 07:00, `bateu=False`, `acendeu_por=isencao`, `marcou_as=None`. Medida de 17/12, 07:55, 1.268 dias de 234 pessoas. `app/ponto/services/lastro.py:401-405`, `app/ponto/services/dia_do_colab.py:42`, `app/ponto/services/diagnostico_escala.py:162`, `app/docs/RELATO.md:15341`.
- `batida_ausente`: JA FAZ. O signal de nascimento emite evento quando há lastro. Absorvida pela C20-FIO-MUDO em 17/12. Teste das duas portas com marco 07:00 e ata estável. `app/chamados/signals.py:206-234`, `app/ponto/tests/test_o_outbox_celula.py:410-451`, `app/docs/BACKLOG.md:2305`.
- Comentários e docstring: FECHAR. A referência antiga deslocou-se. Sem alteração de comportamento demonstrada. `app/ponto/services/lastro.py:401-405`, `app/ponto/signals.py:190-199`.
- F1–F6, V7/D1: identidade de cada achado nos laudos [nao verificado]. Sem dano demonstrado, fechar a entrada independente. `app/docs/RELATO.md:16345-16359`, `CLAUDE.md:258-275`.
B. `S({(c.colaborador_id,c.data) for c in CelulaDia.objects.all() for l in (c.ata or {}).get('lampadas',[]) if (l.get('isencao') or l.get('dispensada')) and leitura_da_lampada(l)['bateu']})`. Para hora, sondar lâmpada acesa sem `luz`, isenção ou dispensa. Para evento, repetir sonda 2105 filtrando `ch.modulo_origem=='batida_ausente'`. Campo `ata` e chave do dia em `app/escala/models.py:1975-1982,2070`. A ausência histórica do evento não prova omissão, pois há descarte de processados. `app/chamados/reconciliador.py:1740`.
Cruza AEJ-GERADOR e PIRÂMIDE, especialmente `chamados/models.py`, `ponto/supra_juiz.py` e `chamados/reconciliador.py`. Teto 0. Achado estrutural novo fica registrado conforme CONGELA-O-20, vigente desde 11/11, até corte ou prova numérica de quebra de contrato ou fio morto. `app/docs/CORTES.md:877`.

**2108 — PEP-REENTRADA.** JA FAZ. No ar 06/11, 11:4x, suíte histórica 13.816 OK. O materializador mantém sinal de voo no atomic, carimba uma vez e a emissão respeita o sinal. Teste de 26/05/2026, 07:00, matrícula fictícia 86431, um carimbo de declaração. `app/docs/BACKLOG.md:2108`, `app/chamados/services/materializacao.py:2120-2130,2256,2314`, `app/chamados/services/disputa_emissao.py:2338-2343,2459-2463`, `app/chamados/tests/test_pep_reentrada.py:107-159`.
B. `S({(p.colaborador_id,p.data_evento) for p,classe,_ in classificar() if classe!='com_registro' and p.materializada_em is not None})`. É sonda do passivo suspeito, pois a reentrada transitória não é recuperável do estado final. `app/chamados/services/vigia_carimbo.py:82-127`, `app/chamados/models.py:3030-3073,4345-4352`. Cruza PIRÂMIDE e materialização. Teto 0. Fila posterior fechada em 11/12. `app/docs/BACKLOG.md:2109`.

**2110 — OTIMIZA-3-LOADER.** ESPERA PALAVRA. Encerrada sem pouso em 07/11, 11:2x. O caminho dinâmico ainda existe. A reprovação 2/2 registrou falso zero para `find_spec` e `import_module` via argumento. Medida por sítios de código, sem pessoas ou dias mensuráveis. `bin/gerar_estado.py:141-146`, `app/core/espelho_verdade.py:200-229`, `app/docs/BACKLOG.md:2110`. Consulta de produção não aplicável. Teto de duas voltas consumido. Reabre somente por corte, sem data estipulada. Literal em `app/docs/PROMPTS.md:1893` e `app/docs/RELATO-ARQUIVO.md:47422`. Registro específico no CORTES.md [nao verificado].
**Pergunta ao Ronald:** autoriza reabrir OTIMIZA-3-LOADER após o encerramento das duas voltas?

**2139 — C20-O169.** JA FAZ. Fechada 05/11. L-125, cluster conserva assinatura mesmo depois de 15 dias. Fecha quando perde o lastro próprio. Data, hora e número do chamado real [nao verificado]. Em 17/12 havia quatro vivos e zero sem fato. `app/docs/LEIS.md:148`, `app/ponto/services/cluster_espurio.py:15-79`, `app/ponto/tests/test_o169_cluster_nao_fecha_por_idade.py:74-85`, `app/docs/BACKLOG.md:2141`.
B. `S({(c.colaborador_id,dia_do_fato(c,fortes=True)) for c in ChamadoColaborador.objects.filter(pk__in=contador_cluster_encerrado_sem_lastro()['pks'])})`. `app/ponto/services/cluster_espurio.py:90-149`, `app/chamados/models.py:59-78`, `app/chamados/juizes.py:92`. Cruza PIRÂMIDE. Teto 0.

**2144 — F-346.** Remarcar já passa pelo escritor único e limpa as ausências pela origem. No ar 05/11, 23:4x. Col168, 20/10, agendamento 109, ficou para lista do admin. Hora [nao verificado]. `app/docs/BACKLOG.md:2144`, `app/ferias/services.py:711-763`, `app/ponto/services/ausencia.py:1735-1754`.

- Corrida: mesmo agendamento protegido por trava. Entre períodos, zero sobreposições em 109 pessoas medidas. FECHAR o restante. `app/ferias/services.py:636-659`, `app/docs/RELATO.md:7036`.
- Órfãs: contador existe. Em 13/12, 54 pessoas/59 dias sem origem válida e duas pessoas/cinco dias sem ausência aprovada. LISTA AO DP. `app/ferias/services.py:135-165`, `app/docs/BACKLOG.md:767`.
- Veto 500: JA FAZ. A porta devolve erro de negócio. `app/ferias/views.py:749-752`.
- Autoria: ainda erra. Remarca em nome de quem agendou quando o correto é quem remarcou. 33 registros, fechamento como obra em 26/12, 15:53. Dias, horários e agendamentos individuais [nao verificado]. LISTA AO DP. Reabre por medida superior a dez pessoas. `app/docs/BACKLOG.md:3074`, `app/ponto/services/ausencia.py:1669-1675`.
- Relógio, confirmação herdada e selo AST parcial: FECHAR. A remarcação recebe o dia da borda. Preservar confirmação é deliberado no escritor. Dano atual dos três achados [nao medido]. `app/ferias/services.py:719-748`, `app/ferias/test_remarcar_limpa_janela_f346.py:107-118,203-229`.
B. `r=ferias_espelho_x_agendamento(); S(set(Ausencia.objects.filter(pk__in=r['ferias_ausencia_sem_agendamento']).values_list('colaborador_id','data'))); M=dict(AgendamentoFerias.objects.values_list('pk','periodo_aquisitivo__colaborador_id')); S({(M[g],d) for g,d in r['ferias_dia_sem_ausencia']})`. Para sobreposição, buscar `AgendamentoFerias.objects.filter(status__in=STATUS_QUE_ESPELHAM).values_list('periodo_aquisitivo__colaborador_id','data_inicio','data_fim','pk')` e contar a interseção de datas de pares distintos da mesma pessoa. `app/ferias/models.py:311-330`, `app/ponto/models.py:774-827`.
B. Autoria, candidatos: `_com_agendamento(LogAuditoria.objects.all()).filter(agendamento__isnull=False,do_agendamento=False)` e cruzar agendamento com colaborador e dia registrado. O autor real ausente da trilha é irrecuperável por essa consulta. `app/core/atos_de_gestao.py:559-574`, `app/core/models.py:359-371`. Histórico de 500 e relógio [nao verificado].
Cruza PIRÂMIDE (`ferias/models.py` e `ponto/precedencia.py`), GESTÃO-DE-CAMPO no painel de atos. Corte da volta do painel vedou alterar a escrita de férias, `app/docs/CORTES.md:1991-1995`. Teto 0. Gravar retroativamente dinheiro exportado exigiria !.

**2148 — LEI-H12H06-B-A.** Complemento JA FAZ. Atestado de 720 minutos é dia inteiro, crédito parcial zero. O teste de 07/10/2026, jornada 08:00–17:00, conserva o DSR. O limite de parcial é 479 minutos. `app/ponto/tests/test_h12h06b_parcial_pelo_juiz.py:7-17,147-175`, `app/ponto/turnos.py:2807-2825`, `app/ponto/services/fechamento.py:941-953`.
Apply comp11 FECHAR. Em 06/11, 20:01:02, 28 aplicadas, duas rejeitadas após dry, segunda rodada zero. Col444 em 24/10, falta #5198, passou de 720 a 420 minutos. Horário do dia [nao verificado]. `app/docs/RELATO-ARQUIVO.md:48636-48645`.
Comp08 LISTA AO DP. Faixa DSR autorizada 07/08/10/11 = 0/7/12/3. Pauta08 pousou, com seis entregues e uma não entregue. A execução da pauta ficou suspensa pelas três diferenças de previsto. Entrega posterior [nao verificado]. `app/docs/BACKLOG.md:2148-2149`, `app/docs/RELATO-ARQUIVO.md:47585-47587,59814`.
B. Para cada `c` em `universo_da_competencia(m,a)`, obter `cobertura_ausencia_periodo(c,ini,fim,para='folha')`. Contar com `S` os pares cujo registro vencedor satisfaz `a.tipo in Ausencia.TIPOS_PAGOS and a.minutos>0 and not cobre_parte_do_dia(a)`. Essa é a classe do predicado antigo, já curado. Para falta legada, comparar `Ausencia.objects.filter(tipo='falta',status='aprovada')` com a soma de `minutos_previstos_do_dia` nos dias de cada registro. `app/ponto/models.py:691-723,781-799,909-929`, `app/ponto/turnos.py:3001-3086`, `app/escala/utils.py:2428`.
Cruza PIRÂMIDE (`turnos.py`, `fechamento.py`) e O280 (`calculador/pontualidade.py:34`). Teto 0. O ! antigo era específico da faixa autorizada. L-113/L-124 e nova alteração de exportada exigem !. `app/docs/LEIS.md:147,160-161`, `app/docs/PROMPTS.md:1896`, `CLAUDE.md:194-198`.

**2199 — GUARDA-10-B.** JA FAZ. Só a competência 09/2026 permanece na guarda. A 10 tinha zero exportações. Em 25/11, 21:04, foram recalculados 147 mensais, 144 coincidentes com o DIFF. A lista de 155 linhas foi registrada. `app/ponto/services/fechamento.py:39-67,1956-1967`, `app/docs/BACKLOG.md:2199`, `app/docs/RELATO.md:18243`.
B. Para cada competência, `g=empresas_com_competencia_guardada(m,a); S(set(DiaPago.objects.filter(mes=m,ano=a,tipo='dia',versao='motor',colaborador__empresa_id__in=g).values_list('colaborador_id','data')))`. Para lista externa, utilizar `competencias_ja_pagas(triplas,fontes=True)` e selecionar `paga_fora_do_sistema`. O número pago manualmente não é armazenado nesse cadastro. Consulta exata do DIFF contra pagamento externo [nao verificado]. `app/ponto/models.py:340-350`, `app/folha/models.py:78-103`, `app/folha/services/competencia_paga.py:30-63`.
LISTA AO DP para diferenças externas. O aval manda usar o DIFF existente e não inventar o pago. Cruza PIRÂMIDE K6/K10 e fechamento. Teto 0, eventual toque na guarda ou gravado exportado exige !. `app/docs/PROMPTS.md:2967,2970`, `app/docs/CORTES.md:938,1020`, `app/docs/LEIS.md:161`.

**2653 (atual 2648) — E4B-SCA-25.** JA FAZ. Pousada 06/12, 15:50. Caso histórico col246, 01/11, 25 colab-dia medidos em 13/11, horários [nao verificado]. Teste #36424: 10:04, 15:04, 16:06, 22:08, chamado em análise passa a resolvido pelo sistema, uma nota mesmo com replay. `app/docs/RELATO.md:7370`, `app/ponto/tests/test_o_outbox_celula.py:808-934`.
Contrato CSF, helper das folgas e pedido durável de recálculo estão pousados. O juiz lê lavra, marco, relógio e conversa. Regen registra pedido e baixa ou veto explícito. `app/ponto/supra_juiz.py:679-716,808-819`, `app/ponto/portas/celula.py:1751-1792`, `app/chamados/reconciliador.py:1690-1770,1775-1850`.
B. `S(set(CelulaDia.objects.filter(chamados__in=qs_na_fila(agora=agora).filter(modulo_origem__in=FURO_MODULES),veredito='cobranca_indevida').values_list('colaborador_id','data')))`. Conferir também chamados sem FK de célula pelo juiz `dia_do_fato`. Sonda de regen: `S(set(EventoCelula.objects.filter(pedido_recalculo__isnull=False,recalculado_em__isnull=True).values_list('colaborador_id','data')))`, contando pedidos pendentes por competência. `app/chamados/services/painel.py:162,191`, `app/chamados/models.py:65-67`, `app/escala/models.py:2065-2069,2158-2166`. Sonda A2 original [nao verificado].
Cruza PIRÂMIDE (`core/juizes.py:320`, `ponto/turnos.py`, `fechamento.py`) e AEJ. Teto 0. O contrato foi liberado e pousado, inclusive a vedação de trava geral de empresa. Nova intervenção em escala, vínculo ou exportada exige !. `app/docs/CORTES.md:879-880`, `app/docs/PROMPTS.md:3549,3574,3591`.

### Fecho

| BACKLOG | Item | Saída | Motivo | Onde |
|---|---|---|---|---|
| 2012 | C10 | JA FAZ | Porta alcançável pelo vínculo do dia | `app/escala/services/cadastro_realidade.py:1176` |
| 2105 | Fecho pelo marco | JA FAZ | Evento fecha e cron vigia | `app/ponto/services/lastro.py:448` |
| 2106 | Hora | FECHAR | Nenhum escritor produz o defeito | `app/docs/BACKLOG.md:2107` |
| 2106 | Isenção | FECHAR | Juiz absolve antes da contagem | `app/ponto/supra_juiz.py:271` |
| 2106 | Leitores | JA FAZ | Leem a lâmpada comum | `app/ponto/services/lastro.py:401` |
| 2106 | Evento | JA FAZ | Signal específico na abertura | `app/chamados/signals.py:218` |
| 2106 | Comentários e docstring | FECHAR | Dano sem prova | `app/ponto/signals.py:190` |
| 2106 | F1–F6, V7/D1 | FECHAR | Laudos indisponíveis, dano sem prova | `app/docs/BACKLOG.md:2106` |
| 2108 | Reentrada | JA FAZ | Materializador carimba uma vez | `app/chamados/services/materializacao.py:2314` |
| 2110 | 1a/1b | ESPERA PALAVRA | Reprovação consumiu teto | `app/docs/BACKLOG.md:2110` |
| 2110 | 1c/3/4 | ESPERA PALAVRA | Reabertura depende de Ronald | `app/docs/RELATO-ARQUIVO.md:47422` |
| 2139 | Idade do cluster | JA FAZ | Lastro decide o fecho | `app/ponto/services/cluster_espurio.py:55` |
| 2144 | Remarcar | JA FAZ | Escritor único limpa a origem | `app/ferias/services.py:758` |
| 2144 | Corrida | FECHAR | Trava existente, residual sem caso provado | `app/docs/RELATO.md:7036` |
| 2144 | Órfãs | LISTA AO DP | Contador e passivo identificáveis | `app/ferias/services.py:135` |
| 2144 | Veto 500 | JA FAZ | Validação devolvida à porta | `app/ferias/views.py:749` |
| 2144 | Autoria | LISTA AO DP | 33 registros, obra fechada | `app/docs/BACKLOG.md:3074` |
| 2144 | Relógio | FECHAR | Dia fornecido pela borda | `app/ferias/services.py:719` |
| 2144 | Confirmação | FECHAR | Preservação deliberada | `app/ferias/services.py:743` |
| 2144 | Selo AST | FECHAR | Dano sem prova | `app/ferias/test_remarcar_limpa_janela_f346.py:203` |
| 2148 | Complemento | JA FAZ | Leitores perguntam ao juiz parcial | `app/ponto/services/fechamento.py:941` |
| 2148 | Apply comp11 | FECHAR | Aplicação e segunda rodada concluídas | `app/docs/RELATO-ARQUIVO.md:48636` |
| 2148 | Pauta comp08 | LISTA AO DP | Porta existe, conciliação pendente | `app/docs/BACKLOG.md:2149` |
| 2199 | Guarda comp10 | JA FAZ | Guarda retirada e mensal recalculado | `app/ponto/services/fechamento.py:39` |
| 2199 | Pago fora | LISTA AO DP | DIFF existente, pagamento externo desconhecido | `app/docs/PROMPTS.md:2970` |
| 2653 | SC-A e contrato CSF | JA FAZ | Juiz encerra cobrança indevida | `app/ponto/supra_juiz.py:679` |
| 2653 | NameError | JA FAZ | Helper presente na porta | `app/ponto/portas/celula.py:1774` |
| 2653 | Regen | JA FAZ | Pedido explícito com baixa ou veto | `app/chamados/reconciliador.py:1744` |

**Nenhuma obra abre para o construtor.** As curas comprovadas já pousaram, os passivos identificados têm saída existente e a OTIMIZA-3 depende da palavra do Ronald. `CLAUDE.md:258-283`, `app/docs/BACKLOG.md:2110,3074`.

_3513 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
