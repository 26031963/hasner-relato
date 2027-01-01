# CODEX-ESTADO

> Ultima resposta processada: **01/01/2027 15:31** · publicado em **01/01/2027 15:31** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 01/01 15:31 · sessao d56e9313a45f · ENTRADA-LOTE36-0101 · leitura · origem=Code

RESUMO: achado | proximo: nenhuma | onde: app/docs/BACKLOG.md:1468

O128 já tem consumidor. O lote seletivo de HE continua faltando. A procedência das marcações perdeu apresentação no espelho. Restam 23 derivações de dia declaradas. Nenhuma justifica abrir obra independente agora. `app/templates/escala/_tipos_resultado.html:3`, `app/templates/ponto/gestao_he.html:213`, `app/templates/ponto/espelho.html:248`, `app/ponto/tests/test_contract_no_batida_date.py:173-339`.

O anexo físico `x_1_linhas.md` estava ausente. Conferi as 19 linhas fornecidas contra `app/docs/BACKLOG.md`. A confirmação Git do hash ficou [nao verificado]. Produção atual [nao medido].

### Conferência das 19 linhas

- **1410 O128.** Já faz. A view entrega `quadros_barra` e o template inclui `_tipos_resultado`, que instala a barra. A volta está registrada em `app/docs/RELATO-ARQUIVO.md:50640`. Smoke atual [nao verificado]. `app/escala/views.py:490`, `app/templates/escala/tipos_lista.html:10`, `app/templates/escala/_tipos_resultado.html:3`.
- **1412 O126.** Fechada. Os três leitores recebem três valores. Em 03/10, cron das 07:12 cairia com erro de desempacotamento; tela teve zero requisições afetadas. O problema de aridade acabou. `app/ponto/services/flip_auto.py:211,225,300`, `app/docs/BACKLOG.md:1412`.
- **1414 O130.** No ar desde 04/10 10:02. Exemplo do compositor: em vez de “Em aberto”, “Em aberto (falta saída 19:00)”. Quando o marco é desconhecido, mantém a frase curta. Medidos 621 dias inicialmente e 2.405/16.161 após o ato. `app/ponto/services/dia_decidido.py:89,242`, `app/ponto/services/espelho.py:335`, `app/docs/BACKLOG.md:1414`.
- **1437 O113 A/B/C.** Fechada. Em 02/10 08:45, 130/390/2.150 consultas passaram a 13/13/12; turno 139 contra 37 passou a 144 contra 144; justificativas 31 repetidas passaram a 31 na soma. O lote lê o juiz, recorta adesão e justificativas, pagina IDs. `app/colaboradores/services/situacional.py:170,180,210,258`, `app/colaboradores/views.py:3148`, `app/core/management/commands/lavrar_placar_situacional.py:71-78`.
- **1448 O102.** Fechada em 30/09 22:3x. Ícone de 16px sobre texto de 9px passou a 10px. Espelho e calendário leem o partial; PDF imprime texto. Arquivo comum à aparência: CSS. `app/static/css/hasner-ponto.css:661-663`, `app/templates/core/_relogio_riscado.html:15`.
- **1453 O1.** (1) PDF lê o dia do espelho; caso histórico col788, 21/09 14:53, pertencia a 20/09. (2) Cartão/TXT mediu zero nas duas competências antigas. (3) Hoje existem **23 sítios J**, 14 no motor v2 destinados à O280 e nove restantes. (4) A porta exige carimbo zero e recusa medida divergente. A tentativa de emendar essa regra em 22/12 foi revogada no mesmo dia. `app/relatorios/pdf_espelho.py:245-259`, `app/docs/CORTES.md:692,1522`, `app/ponto/tests/test_contract_no_batida_date.py:173-339`, `app/folha/porta_export.py:1377-1414`.
- **1454 O2.** Fechada. Exemplo pela regra e código em 01/01/2027: final 31/12 aceito, final 01/01 recusado. Avulso e lote consultam a mesma função. `_F6` encerrado conforme registro. `app/relatorios/services.py:15-45`, `app/relatorios/views.py:1153,1254`, `app/docs/BACKLOG.md:1454`.
- **1458 O6.** Já faz. Col712, 07/09 06:56, batida 93752, retratada 23/09 10:58. Porta exige motivo cadastrado e permissão nos dois atos; desfazer em sete dias. Três retratações humanas e um desfazer registrados historicamente. Hoje é ato do admin. Cruza o livro dos toques em `app/ponto/views.py:3545`. `app/ponto/services/retratar_humano.py:140-218`, `app/docs/BACKLOG.md:1458`.
- **1459 O7.** (1) Medição fechada: col857 tinha 22 E/24 S, contra 57 E/9 S do col923. Remedição encontrou três pessoas. (2) Sete marcas antigas tinham pergunta de origem. **Saldo de apresentação:** o serviço fornece procedência, porém o espelho `ponto/espelho.html` imprime horário sem ela; o PDF ainda corta observações em 120 caracteres. Horários individuais das sete [nao verificado]. Caso de dado vai ao DP; apresentação cruza AEJ e calendário. `app/docs/RELATO-ARQUIVO.md:31295-31299`, `app/ponto/services/espelho.py:789-792`, `app/templates/ponto/espelho.html:248-272`, `app/relatorios/pdf_espelho.py:673-681`.
- **1461 O9.** Absorvida em grande parte. PDF usa `espelho_do_colab`, inclusive rubricas e palavra do dia. Lote agora é job; antes, 14 minutos na requisição. Ainda consulta `turnos_do_colab` separadamente e o comparador existente testa minutos e abertura, sem cobrir toda a igualdade pedida. Histórico: zero em seis combinações, 341 pessoas. A dívida de espelho cruza AEJ e O280. `app/relatorios/pdf_espelho.py:245-259,628-641`, `app/relatorios/views.py:1284-1312`, `app/relatorios/management/commands/pdf_x_espelho_divergentes.py:73-109`, `app/docs/BACKLOG.md:1461`.
- **1492 O14.** No ar desde 01/10 15:03. API usa o dia do juiz para cada PK e lê status lavrado. Saíram 1.349 avisos falsos em 126/368 pessoas, entraram 21 corretos. Smoke do celular [nao verificado]. Cruza ESMERIL-V2 e livro em `app/api/views.py:1460-1509`. `app/docs/BACKLOG.md:1492`.
- **1493 O15.** Já faz, lista ao DP. Em 24/09, 292 dias de 23 pessoas; pautas 678/679/680. Classificação, pessoas, dias e orientação saem do passivo real. `app/ponto/services/dias_em_aberto.py:77-134`, `app/pautas/management/commands/pauta_dia_em_aberto.py:46-98`.
- **1497 O19.** Servidor corrigido; log antes do parse, recusa explicada e corpo incompleto identificado. App superado pelo smoke de 16/11 14:59:45, HTTP 200, 2,3 MB, um aparelho. Falha anterior do col878 em 24/09 10:2x. Outros aparelhos [nao verificado]. Cruza ESMERIL-V2 em `app/api/views.py:1701-1780` e `app/api/corpo_recebido.py`. `app/docs/BACKLOG.md:1497`.
- **1500 O22.** Já faz. Reverter rejeição exige motivo e usa escritor único. Com documento retorna a `aguardando_decisao`; sem documento, `aguardando_documento`. Medidos 55 rejeitadas tocando competência 10 e zero cobrindo dia. Cruza gaveta da ausência e livro em `app/templates/ponto/partials/painel_ausencia.html:328` e `app/ponto/views.py:2781`. `app/ponto/services/ausencia.py:1543-1608`, `app/docs/RELATO-ARQUIVO.md:31316`.
- **1482 UI-RESPOSTA.** Fechada com smoke 09/10. Col267, chamado 8954, cinco respostas apagadas 50 minutos depois em 28/09. Col290, 30/09, resposta 19:07 contra marco 19:00: sete minutos, dentro da tolerância de dez. Hoje ambas as cascas leem a frase e o Reabrir anuncia quantidade. Cruza regra de pontualidade da O280 através de `app/chamados/juizes.py:2218`. `app/chamados/rotulos.py:114-155`, `app/templates/chamados/partials/modal_fio.html:288,412`, `app/templates/chamados/partials/_pergunta_card.html:106`, `app/docs/BACKLOG.md:1482`.
- **1467 GESTÃO-HE-FATIA-1.** Já faz calendário e autorização individual. Col616 comp 09 tinha 13 decisões. Seleção múltipla continua faltando; autorização por período existe com prévia. `app/templates/ponto/gestao_he.html:200-216,261-295`, `app/ponto/services/autorizacao_he_periodo.py:256-277`.
- **1468 GESTÃO-HE-FATIA-2.** (1) Barra seletiva ausente. (2) Selos continuam pulados. (3) Limite já existe, default 15, recusa automática com trilha. (a) `?dono=` funciona, controle visual ausente. (b) Cadastro tem gesto no Django Admin, via `EmpresaAdminForm` e `atualizar_empresa`. (c) Quatro leituras do limite em `ponto/views.py`, juiz da comparação único. Exemplo pela regra: duas pontas de oito minutos somam 16, acima de 15, pertencem ao admin. Quantas pessoas ainda precisam marcar dias [nao medido]. `app/ponto/views.py:603,673,819,958-968`, `app/templates/ponto/gestao_he.html:213`, `app/ponto/tests/test_tela_gestao_he_fatia2_lote_limite.py:102,174`, `app/colaboradores/admin.py:9-44`, `app/ponto/portas/he.py:306-326`.
- **1489 COL369.** Medição fechada, cura de dado pendente. 26/09 e 27/09, pausas de 73 e 64 minutos, geraram 60 minutos de intra indevida cada. A inversão explicou 2,29h trabalhadas das 5,07h. Horários desses dois dias [nao verificado]. A lei posterior destina tipo trocado à lista do DP; O280 recebe casos de cálculo. `app/docs/BACKLOG.md:1489`, `app/docs/CORTES.md:3691-3702`, `app/ponto/motor_calculo_v2.py:595-634`.
- **1386 REABERTURA-RECUSADA-DEDUP.** Cancelada em 01/11 19:35 e arquivada 18/12. Veto do dia já deduplica. Outros ramos ainda gravam a cada recusa. Dano a pessoa ou dinheiro [nao verificado]. `app/chamados/models.py:1273-1294,1504-1534`, `app/docs/RELATO-ARQUIVO.md:48103`, `app/docs/CORTES.md:1094`.

### Sondas de produção, somente leitura, propostas e não executadas

Usar `(mes,ano)=(12,2026),(1,2027)`, por empresa, `ini,fim=janela_fechamento(mes,ano,empresa)`. Para cartão, `fim_apurado=min(fim,hoje-1 dia)`. Contagem `N(pares)=(len({p for p,d in pares}),len(set(pares)))`, pessoas e pessoa-dias. `app/ponto/janelas.py:66`, `app/relatorios/services.py:35-45`.

Em cada empresa, `Colaborador.objects.filter(empresa=empresa)`; para universo TXT, `classificar_export(empresa,mes,ano)` com `status=='entra'`, incluindo retenção HE quando o contador correspondente a inclui. `esp=espelho_do_colab(c,hoje,ini,fim,agora=agora,periodo_exato=True)`; `pdf=_coletar_dados_espelho(c,ini,fim,agora=agora,hoje=hoje)`. Todos os resultados 12/01 abaixo [nao medido]. `app/colaboradores/models.py:285-313`, `app/relatorios/management/commands/cartao_x_txt_divergentes.py:44-68`.

| Item | Consulta ou sonda mínima |
|---|---|
| O128 | `N(CelulaDia.objects.filter(colaborador__empresa=empresa,data__range=(ini,fim_apurado),escala_geradora__isnull=False).values_list('colaborador_id','data'))` mede universo. Defeito visual exige render da rota. `app/escala/models.py:1980-1997` |
| O126 | `avaliar_fila(dias=(agora.date()-ini).days+1,agora=agora)`; `N((i['cid'],i['dia']) for i in itens if ini<=i['dia']<=fim_apurado)`. Conta fila atual; simulação em memória. `app/ponto/services/flip_auto.py:258-331`, `app/ponto/services/simular_dia.py:27` |
| O130 | `N((c.pk,d['data']) for d in esp['dias'] if d['veredito_dia']=='em_aberto' and frase_do_que_falta(d['falta_marcos']) and d['palavra_dia']=='Em aberto')`. `app/ponto/services/espelho.py:304-336,892` |
| O113 A/B | Para cada dia já ocorrido, 08:45 local, comparar `turnos_abertos_de(colabs,t)` e `turno_aberto_de(c,t)`; `N` da diferença simétrica. Medir consultas com `montar_situacional` em páginas 30/100. Placar guardado tem uma linha por empresa; histórico de consultas [nao verificado]. `app/ponto/turnos.py:2461-2503`, `app/core/models.py:450-486` |
| O113 C | `N(Justificativa.objects.filter(colaborador__empresa=empresa,status='pendente',data_turno__range=(ini,fim_apurado)).values_list('colaborador_id','data_turno'))`; comparar somas de `justif_pend` por recorte. `app/ponto/models.py:141-168`, `app/colaboradores/services/situacional.py:180,258` |
| O102 | `N((c.pk,d['data']) for d in esp['dias'] if d['he_fora_da_janela'])` mede exposição; comprimento do ícone exige render. `app/ponto/services/espelho.py:845`, `app/static/css/hasner-ponto.css:662` |
| O1(1), O9, O14 | `mapa=dia_das_batidas(c,ini,fim_apurado)`. Comparar conjuntos `(b.pk,b.tipo,d['data'])` de PDF/espelho e mapa de PK/dia usado no aplicativo. Contar diferenças por `N`; comparar também `palavra_dia`, `rubricas`, `realizado_aberto` dos dois dicts, incluindo datas ausentes. `app/ponto/turnos.py:3170`, `app/api/views.py:1470-1485`, `app/ponto/services/espelho.py:880,958` |
| O1(2),(4) | `cartao_x_txt_divergentes --mes M --ano A --ids`; `pdf_x_espelho_divergentes --mes M --ano A --ids`; consultar `estado_da_porta(empresa,M,A)`. O TXT mensal não identifica sozinho o dia divergente. `N` diário pela comparação acima. `app/relatorios/management/commands/cartao_x_txt_divergentes.py:63-76`, `app/folha/porta_export.py:1377` |
| O1(3) | Censo estático `J` de `REGISTRO`, contando os ordinais: 23. Para impacto, comparação por pessoa-dia das autoridades acima; os 23 sítios não equivalem a 23 pessoas. `app/ponto/tests/test_contract_no_batida_date.py:392-409` |
| O2 | `RegistroPDFAuditavel.objects.filter(tipo='espelho_livre',filtros_json__origem='avulso',data_fim__range=(ini,fim))`; contar pares `(r.colaborador_id,r.data_fim)` quando `recusa_por_data_final(r.data_fim,localtime(r.gerado_em).date())` não for vazia. Lote: `LoteEspelho.objects.filter(mes=M,ano=A)` e mesma guarda para `data_fim` declarada, usando `criado_em`. Tentativas recusadas [nao verificado]. `app/relatorios/models.py:48-57,116-140`, `app/relatorios/services.py:101-115` |
| O6 | `Batida.objects.filter(pk__in=dia_das_batidas(c,ini,fim_apurado),retratada_em__isnull=False)`; cruzar `LogAuditoria.objects.filter(modelo='Batida',acao__in=['retratar_batida_admin','desfazer_retratacao_batida'])` por `objeto_id`, contar dias das marcas pelo juiz. Necessidade de retratar demanda decisão humana. `app/ponto/models.py:27-59`, `app/core/models.py:349-370`, `app/ponto/services/retratar_humano.py:26-28` |
| O7 | `bs=Batida.objects.filter(pk__in=dia_das_batidas(c,ini,fim_apurado)).exclude(origem='app')`; `procedencia(bs)`; `N((c.pk,mapa[b.pk]) for b in bs)` e estratos por `pergunta_origem_id`, carimbo e autor devolvidos. Censo E/S com a mesma janela, mínimo dez marcas, razão ≥3. `app/ponto/services/procedencia_batida.py:34-90` |
| O15 | `passivo_da_competencia(empresa,M,A,limite=10)` devolve `colabs`, `dias`, `por_classe`, `top`. `app/ponto/services/dias_em_aberto.py:77-134` |
| O19 | `LogAuditoria.objects.filter(acao='ausencia_recusa_avisada',modelo='Colaborador')`, pares de `objeto_id` e `valor_depois['data']` na competência. Cobre recusas avisadas de sobreposição. Para falha de câmera sem POST, contagem impossível pelo banco [nao verificado]. `app/api/views.py:1858,1914-1955` |
| O22 | `Ausencia.objects.filter(colaborador=c,status='rejeitada',data__lte=fim_apurado)`; expandir com `dias_da_ausencia(a.tipo,a.data,a.data_fim,ini,fim_apurado)`, contar `N` das rejeitadas e das indevidamente devolvidas por `cobertura_ausencia_periodo(c,ini,fim_apurado,para='folha'/'cobranca')`. `app/ponto/models.py:753-819`, `app/ponto/turnos.py:3001,3056` |
| UI-RESPOSTA | `PerguntaDisputa.objects.filter(colaborador__empresa=empresa,data_evento__range=(ini,fim_apurado),tipo_resposta__in=['hora','data_hora'])`; classificar respostas vigentes com `leitura_da_resposta(p)` e contar `N((p.colaborador_id,p.data_evento))` por direção/consequência. Quantidade corrigível: `perguntas_corrigiveis(p.disputa).count()`. `app/chamados/models.py:3051-3081`, `app/chamados/juizes.py:1989`, `app/chamados/templatetags/chamados_tags.py:171` |
| HE 1467/1468 | `retrato,_=he_pendente_lavrado.ler(empresa,M,A)`; `vis=enriquecer(retrato,limite=empresa.limite_decisao_he_min,dono='admin',estado='sem_decisao')`; `N((c['colab'],d['data']) for c in vis['colabs'] for d in c['dias'] if ini.isoformat()<=d['data']<=fim_apurado.isoformat())`. Repetir `dono='sistema'`; conferir `DecisaoHE.objects.filter(colaborador__empresa=empresa,data__range=(ini,fim_apurado),revogada_em__isnull=True)` por origem. Cadastro: `Empresa.objects.values('pk','limite_decisao_he_min','janela_he_piso_min','janela_he_teto_min','janela_he_saida_teto_min')`. `app/ponto/services/he_pendente_lavrado.py:313`, `app/ponto/services/gestao_he.py:234,250-328`, `app/ponto/models.py:1357-1398`, `app/colaboradores/models.py:70-108` |
| COL369 | Para cada dia do `mapa` do juiz, ordenar marcas apuráveis por `timestamp`, selecionar sequência `ESSE` e intervalo entre a segunda e terceira maior que o declarado no DNA de `CelulaDia`. Usar `_marcos_do_dia(c,d)[2]` para a pausa. Contar `N` dos candidatos e confrontar `DiaPago.objects.filter(colaborador=c,data=d,versao='motor')` com a regra e ata (`periodos_do_dia`). Valor errado confirmado exige leitura do caso. `app/ponto/models.py:27-59,320-344`, `app/ponto/services/veredito_celula.py:29-55`, `app/ponto/juiz_batida.py:225-263` |
| DEDUP | `LogAuditoria.objects.filter(acao='reabertura_recusada',modelo='ChamadoColaborador').values('objeto_id','descricao','criado_em__date').annotate(n=Count('pk')).filter(n__gt=1)`; associar `ChamadoColaborador.pk`, `colaborador_id`, `celula.data`. Datas sem célula [nao verificado]. `app/core/models.py:349-370`, `app/chamados/models.py:52-66` |

### Cortes, cruzamentos e tetos

- **HE:** ordem de 01/10 20:5x segura barra e limite até a troca S5b; texto original separado no CORTES [nao verificado]. O motor novo ainda depende da fatia 12 para pagar. Barra e filtro cruzam `app/ponto/views.py` com o livro. **Ronald, libera agora a seleção de dias e filtro de dono, usando a prévia por rubrica da O214?** `app/docs/BACKLOG.md:1468,1785`, `app/docs/CORTES.md:3927-3938`.
- **Dia da batida:** corte DIA-FECHA-PELO-CADASTRO de 29/12 01:45 congela sobra estrutural, manda escala e tipo à lista e guarda casos para O280. **Ronald, libera os nove sítios restantes do juiz do dia?** `app/docs/CORTES.md:3691-3708`.
- **AEJ:** corte 31/12 18:49 autoriza dossiê e dois textos, construção só com outra palavra. **Ronald, inclui a procedência completa e a coerência do espelho na próxima fatia AEJ?** `app/docs/CORTES.md:4950-4970`.
- Teto novo **zero voltas** para fechados, cadastro, listas e esperas. Fatias da dona só dentro do aval dela. Tocar v2, competência exportada, dado de escala/vínculo, migration ou retipagem em lote exige `!`. `CLAUDE.md:123-139,279-283`, `app/docs/LEIS.md:67,127`, `app/docs/CORTES.md:3705`.

### Fecho

| Linha | Item | Saída | Motivo | Prova |
|---:|---|---|---|---|
| 1410 | O128 | JA FAZ | Barra tem consumidor | `app/templates/escala/_tipos_resultado.html:3` |
| 1412 | O126 | JA FAZ | Aridade corrigida | `app/ponto/services/flip_auto.py:300` |
| 1414 | O130 | JA FAZ | Palavra composta na fonte | `app/ponto/services/dia_decidido.py:242` |
| 1437 | A | JA FAZ | Lote e paginação corrigidos | `app/colaboradores/services/situacional.py:210` |
| 1437 | B | JA FAZ | Soma pelo juiz | `app/core/management/commands/lavrar_placar_situacional.py:71` |
| 1437 | C | JA FAZ | Justificativas por recorte | `app/colaboradores/services/situacional.py:259` |
| 1448 | O102 | JA FAZ | Ícone próprio de 10px | `app/static/css/hasner-ponto.css:662` |
| 1453 | 1, 2 | JA FAZ | Espelho comum e contador existente | `app/relatorios/pdf_espelho.py:245` |
| 1453 | 3, motor | FATIA DE O280 | Quatorze sítios destinados à troca | `app/docs/BACKLOG.md:1951` |
| 1453 | 3, saldo | ESPERA PALAVRA | Nove sítios congelados | `app/docs/CORTES.md:3700` |
| 1453 | 4 | JA FAZ | Porta recusa carimbo divergente | `app/folha/porta_export.py:1410` |
| 1454 | O2 | JA FAZ | Guarda compartilhada | `app/relatorios/services.py:15` |
| 1458 | O6 | JA FAZ | Porta humana existente | `app/ponto/services/retratar_humano.py:159` |
| 1459 | 1, 2 dados | LISTA AO DP | Conferir marcas e lastro | `app/docs/CORTES.md:3697` |
| 1459 | Procedência | ESPERA PALAVRA | Saldo do espelho cruza AEJ | `app/templates/ponto/espelho.html:248` |
| 1461 | Fonte e lote | JA FAZ | Espelho comum e job | `app/relatorios/views.py:1292` |
| 1461 | Selos e resíduo | ESPERA PALAVRA | Coerência integral ainda sem prova | `app/docs/CORTES.md:4965-4968` |
| 1492 | O14 | JA FAZ | API lê dia julgado | `app/api/views.py:1461` |
| 1493 | O15 | LISTA AO DP | Pauta existente | `app/ponto/services/dias_em_aberto.py:77` |
| 1497 | Servidor | JA FAZ | Recusas explicadas | `app/api/views.py:1914` |
| 1497 | App | FECHAR | Smoke superou erro relatado | `app/docs/BACKLOG.md:1497` |
| 1500 | O22 | JA FAZ | Rejeição reversível com trilha | `app/ponto/services/ausencia.py:1543` |
| 1482 | UI-RESPOSTA | JA FAZ | Frase e confirmação comuns | `app/templates/chamados/partials/modal_fio.html:412` |
| 1467 | Fatia 1 | JA FAZ | Calendário decide dia individual | `app/templates/ponto/gestao_he.html:261` |
| 1468 | 1, 2, a | ESPERA PALAVRA | Seleção e filtro aguardam troca | `app/docs/BACKLOG.md:1468` |
| 1468 | 3, b | JA FAZ | Limite e cadastro disponíveis | `app/colaboradores/admin.py:9-44` |
| 1468 | c | FECHAR | Comparação centralizada, dano não demonstrado | `app/ponto/portas/he.py:306` |
| 1489 | Medição | FECHAR | Escopo de medição cumprido | `app/docs/BACKLOG.md:1489` |
| 1489 | Correção | LISTA AO DP | Marca invertida recebe tratamento cadastral | `

[truncado em 20000 de 20384 caracteres]

## 01/01 15:29 · sessao ded8a271772c · ENTRADA-LOTE35-0101 · leitura · origem=Code

RESUMO: achado | proximo: nenhuma | onde: app/ponto/turnos.py:2069

**ENTRADA-LOTE35-0101 — 01/01/2027**

O anexo foi lido do texto fornecido. `x_1_linhas.md` não existe na cópia. O hash Git não pôde ser conferido [nao verificado].

A O280 ainda é diagnóstico. Quem paga é o motor atual. Dos 23 pontos restantes da DIA-DA-BATIDA-JUIZ-UNICO, 17 pertencem à troca pela O280 e seis aguardam Ronald. `app/docs/CORTES.md:3746-3753`.

Aplicam-se a estratificação, o limite de dez colaboradores e a exigência de teto por obra. `CLAUDE.md:255-283`, `app/docs/CORTES.md:1045`, `app/docs/CORTES.md:1208`. Todas as medidas atuais da 12/2026 e 01/2027 estão **[nao medido]**.

### Consultas comuns, exclusivamente de leitura

- Para cada `(m,a) in [(12,2026),(1,2027)]`, usar `U=universo_da_competencia(m,a)` e, por colaborador `c`, `i,f=janela_fechamento(m,a,c.empresa)`. `app/ponto/services/fechamento.py:511`, `app/ponto/janelas.py:66`.
- `D(v)={(x.colaborador_id,x.data):x for x in DiaPago.objects.filter(mes=m,ano=a,tipo='dia',versao=v)}`. Para qualquer conjunto de chaves `S`, contar pessoas `len({c for c,d in S})` e dias `len(S)`. `app/ponto/models.py:320-348`.
- `A=autoridade_do_periodo(c,i,f,competencia=(a,m))`, `R=A.resultado`, `P=R.periodos+R.periodos_ft`. Agrupar períodos por `R.dia_da_jornada[id(p)]`, respeitando a janela e o encerramento do dia. Mapa ausente fica separado. `app/ponto/services/espelho.py:997-1057`, `app/ponto/motor_calculo_v2.py:301-326`.
- `DIFF(r)` compara `D('motor')` com `D('oraculo')` por chave e rubrica `r`, contando diferenças de minutos, chaves ausentes e `r in detalhe.get('calculador_nao_decide',[])` separadamente. É medida de impacto. Certificação exige a lei aplicada ao caso. `app/ponto/services/dia_pago.py:350-352`, `app/docs/LEIS.md:138`.

### Respostas por linha

**1401 — O227.** Fechada. A recusa antiga caiu pela L-113. Em 08/10, pedir a leitura da 09 devolvia recusa. Hoje existe leitura do gravado e do devido. Horário, pessoas e dias históricos [nao verificado]. Sonda `R=recalcular_fechamento_mes(m,a,somente_leitura=True,lavrar_dias_pagos=False,calcular_devido=True)`; contar `U` ausente de `R` e respectivas chaves de `D('motor')`, investigando o motivo. Teto zero. `app/ponto/services/fechamento.py:654-773`, `app/docs/LEIS.md:160`.

**1408 — O211.** Fechada em 08/10. Dos 70 da emp2, 67 tiveram redução de 1.190,80 h noturnas. Os sete itens têm implementação e testes. Sonda por dia de `D('motor')` com `regua_para(x.colaborador,x.data)['fonte']`, agrupando regime, vínculo, nível da aplicação, vigência e empate. O cadastro tem `sindicato`, `empresa`, `praca`, `ativo`. `app/docs/BACKLOG.md:1408`, `app/core/models.py:147-160`, `app/core/regua_cct.py:243-294`, `app/core/regua_cct.py:357-447`.
- (1)-(3) Mesma empresa CCT, plantão 19:00–07:00, recebe sua convenção nas duas praças, inclusive sem escala ativa. CLT recebe piso legal. (4)-(5) Regime vazio ou CCT ausente/vencida recebe piso com causa. (6)-(7) Em 20/10, caso de teste, praça específica recebe 30%, demais 20%; duas aplicações empatadas recebem piso legal. `app/core/tests/test_regua_pela_empresa.py:119-277`.
- Saldo da O280 já registrado: quando `regua_cct_ativa` está desligado, fábrica e carregador novo divergem. Ocorrência atual [nao verificado]. Cadastro vai ao admin. Alteração da régua que paga exige `!`. `app/core/regua_cct.py:532-540`, `app/docs/BACKLOG.md:3597`.

**1415 — O140.** Lavratura pousada. `furo_apurado` existe, admite NULL e recebe o resultado composto com teto temporal. Caso de teste 10/09, plantão 19:00–07:00, às 02:00 ainda não pode acusar furo, às 08:00 pode. `app/ponto/models.py:374`, `app/ponto/services/dia_pago.py:365`, `app/ponto/services/fechamento.py:119-124`, `app/ponto/tests/test_o140_furo_lavrado.py:372-404`.
- Saldo vivo: calendário e espelho ainda perguntam ao motor. Medida original de aproximadamente 750 colaboradores por request. Sonda `F={}; recalcular_fechamento_mes(m,a,somente_leitura=True,calcular_devido=True,coletar_furos=F)`; contar chaves de `D('motor')` com `furo_apurado is None` ou discordância de `data in F[cid]`, separando dias em curso e pessoas sem resposta. O fechamento cruza O280. Leitores dependentes da DIA aguardam palavra. `app/ponto/services/espelho.py:374-409`, `app/colaboradores/services/calendario.py:827-838`, `app/docs/CORTES.md:3695-3701`. **Libera medir e retirar as consultas redundantes dos leitores?** Teto sugerido de uma volta. Migration, exportada e motor exigem `!`.

**1434 — O116.** Pousada. Col820, 29/09 às 19:13, antes lavrava dia 29; mapa manda dia 28 e hoje `_dia_de` devolve 28. Em 02/10, 11 períodos de seis colaboradores entre 3.204, além de 3.177 sem mapa. Sonda em `P`, contar mapa ausente e mapa diferente de `timezone.localtime(p.entrada).date()` separadamente. A segunda contagem representa alcance da cura. `app/docs/BACKLOG.md:1434`, `app/ponto/tests/test_o116_lavratura_le_o_dia_do_motor.py:52-63`, `app/ponto/services/dia_pago.py:108-119`. Restantes juízos do motor e fechamento pertencem à O280. `app/docs/CORTES.md:3750`.

**1435 — O115.** As três rubricas já existem. Caso de teste 08/09, 18:00–23:30, 90 min HE50 e 30 min HE100: antes splits zerados, hoje 67,5 e 22,5 min noturnos. Feriado 07/09, 08:00–17:00, toda a HE100 de dobra recebe classificação feriado. Medido em 02/10: 09 com 6,29 + 674,95 + 132,51 h; 10 com 5,30 h em três pessoas. Sonda `DIFF` para `horas_extras_50_noturna`, `horas_extras_100_feriado`, `horas_extras_100_noturna`. `app/ponto/calculador/regras.py:528-565`, `app/ponto/motor_calculo_v2.py:442-487`, `app/ponto/tests/test_s5b_split_noturno_tem_um_dono.py:207-233`, `app/ponto/tests/test_s5b_split_noturno_tem_um_dono.py:292-318`. Teto zero; novas cotas são da O280.

**1436 — O114.** Célula e grade curadas. Col221, 30/09, 06:58 09:18 10:40 14:17 15:40 19:00: antes quatro marcos, hoje seis. Medida de 02/10: um modelo entre 341, dinheiro 9,19 h. A O119 curou também o desconto das duas pausas. `app/docs/BACKLOG.md:1436`, `app/docs/BACKLOG.md:1417`, `app/escala/models.py:1949-1977`, `app/escala/utils.py:28-81`.
- (6) **Contornos vivos.** Leitores ainda consultam template por cima da célula. Exemplo condicional: segunda pausa congelada 14:15–15:40, template alterado para 14:30–15:40, leitor pode deslocar o marco em 15 min. Caso atual [nao verificado]. Sonda `CelulaDia.objects.filter(colaborador=c,data__range=(i,f),trabalha=True).select_related('escala_geradora__tipo_escala')`, comparar seis marcos e lâmpadas do DNA, `tipo_escala.pausas_do_dia(data)` e `p.intra_descontada` contra pausas efetivamente julgadas. `app/ponto/turnos.py:2069-2094`, `app/ponto/services/triagem_batida.py:151-169`, `app/ponto/motor_calculo_v2.py:752-783`. Motor vai à O280; demais contornos aguardam pela DIA. **Libera retirar os contornos de segundo intervalo após a troca?** Teto sugerido de uma volta. `app/docs/CORTES.md:3695-3701`, `app/docs/CORTES.md:3750`.

**1444 — O106.** Fechada. Em 30/09, 252 células de 26 pessoas eram candidatas pela data; 75 foram para rejulgamento, 180 foram puladas pela impressão, quatro diferenças ficaram com dono. Sonda mínima `CelulaDia.objects.filter(data__range=(i,f),veredito_em__lt=F('regenerada_em'))`; confrontar `julgar_colab(...,apply_=False)` normal e `forcar=True`, comparando vereditos e protestos previstos com os gravados. Contar somente diferenças que o normal deixou passar. Horários dos quatro [nao verificado]. `app/ponto/services/cartorio.py:504-520`, `app/ponto/services/cartorio.py:1657-1692`, `app/docs/BACKLOG.md:1444`. Teto zero.

**1445 — O105.** O caminho citado continua vivo: falta do TXT ainda vem de `datas_falta`. Col881, 02/09, um dia virou meio em regeneração de 30/09, com mensal intacto. Hoje o clique lê a apuração inteira; a ocorrência histórica permanece aguardando `!`. Sonda `minutos_de_falta_por_dia(c,i,f,empresa=c.empresa)` versus `60*D('motor')[(c.pk,d)].horas_falta`, confrontando também as datas de `datas_falta(c,c.empresa,m,a)` e preservando multiplicidade. Havendo TXT vigente, usar `diff_de_linhas` e contar datas por matrícula em `datas_por_chave`. Sem TXT, comparação com entregue é inaplicável. `app/folha/export.py:196-245`, `app/folha/export.py:929-936`, `app/folha/services/vigia_txt.py:120-195`, `app/docs/BACKLOG.md:1445`. **Autoriza autopsiar `datas_falta` antes de decidir sobre o TXT da 09?** Teto zero até decisão.

**1446 — O104.** Fechada. Col900, dias 03, 06 e 11/09, tinha zero perguntas e perdeu 9,13 h. Existe emissor retroativo e cartório que emite batida sem par. Sonda `python manage.py emitir_turno_aberto_retroativo --empresa E --ini I --fim F`, uma empresa por janela, sem `--apply`; contar pares distintos pessoa/dia nas linhas `[EMITE]`. Horário original [nao verificado]. A saída existente é o recurso pela pergunta. `app/docs/BACKLOG.md:1446`, `app/ponto/management/commands/emitir_turno_aberto_retroativo.py:59-174`, `app/ponto/services/cartorio.py:2159-2186`. Teto zero.

**1447 — O103.** Porta pousada. Antes, regenerar horizonte estragou oito dias de col438, 300 min. Hoje `regenerar_celulas_dia` limita a operação ao dia. Col900 teve aval para 16 dias; col438 e col309 seguem cadastro. Sonda `python manage.py censo_col900 --mes M --ano A --empresas E`, uma empresa por execução, sem `--json`. Contar `regera` e `cadastro_x_realidade`, conferir separadamente `overnight`. O censo informa candidatos, e a correção continua pela porta existente. `app/docs/BACKLOG.md:1447`, `app/ponto/portas/celula.py:1489-1519`, `app/ponto/management/commands/censo_col900.py:105-179`. Alterar escala ou vínculo exige `!`.

**1471 — L-084-VENCE-O-T8 / 1472 — DOIS-JUIZES.** Cura pousada com recorte. RED de 29/09, 14:32–19:00 contra 07:00–19:00 com intervalo: antigo zero, correto 452 min brutos. Col142, 14:32–14:38, hoje tem guarda de par relâmpago de até 360 segundos; o cálculo histórico de 6,75 h + 1,82 h ficou superado. Medida inicial de 01/10: 12 colaboradores, +10,73 h de atraso. Sonda em `P`, agrupar `p.suspeita_escala=='HORARIO_DESLOCADO'`, alertas e `R.dias_cadastro_x_realidade`, contando minutos de `p.minutos_atraso` e `p.minutos_saida_antecipada`. Separar dia sem intervalo, duas pontas longe e par relâmpago. `app/ponto/tests/test_l084_vence_o_t8.py:69-78`, `app/ponto/motor_calculo_v2.py:1323-1336`, `app/ponto/motor_calculo_v2.py:2545-2573`, `app/docs/LEIS.md:118`. Teto zero.

**1480 — L-093.** Pousada. Col890, 22/09: teto de 639,6 passou a 493,8 min, 10,66 → 8,23 h na cura original. Atualmente turno aberto tem desconto zero. Medido 01/10: 572 fechamentos, 45 campos diminuíram 30,68 h. Sonda por dia de `P`: `teto=max(0,A.motor._previsto_do_dia(d)-(ps[0].pausa_duracao_teto_min or 0)-sum(p.minutos_trabalhados+p.minutos_fora_janela for p in ps))`; contar desconto superior ao teto e desconto positivo em dia aberto ou relâmpago. Previsto `None` separado. `app/ponto/tests/test_l093_trabalhado_real.py:52-71`, `app/ponto/motor_calculo_v2.py:1323-1336`, `app/ponto/motor_calculo_v2.py:1400-1429`, `app/docs/LEIS.md:113`. Teto zero.

**1481 — FOLGA-TRABALHADA-TRES-NUMEROS.** Arquivada sem prova. Em 01/10, motor 595,23 h, gravado 217,64 h, calculador 1.253,31 h. Col882 tinha seis plantões com célula de folga. Hoje existe partição única. Sonda `particionar_ft(c,R,A.contexto_por_periodo_ft,{},competencia=(a,m))`; somar períodos de folga certa por mapa da jornada e comparar com `DiaPago.horas_folga_trabalhada`, depois com mensal. Cadastro errado vai ao admin. Reabertura somente com caso real. `app/docs/BACKLOG.md:1481`, `app/ponto/calculador/regras.py:418-472`, `app/ponto/services/fechamento.py:1241-1271`, `app/docs/CORTES.md:1094`. Teto zero.

**1484 — FECHAMENTO-ZERO-COM-BATIDA.** Arquivada. Em 01/10, sete ativos, 107 batidas. Quatro sem vínculo, três com pares incompletos. Hoje o fechamento recupera buracos parciais de vínculo. Sonda `FechamentoMensal.objects.filter(mes=m,ano=a,colaborador__situacao='ativo',horas_trabalhadas=0,horas_folga_trabalhada=0)`; para cada pessoa, `turnos_do_colab(c,i,f)`, agrupar `t.data_turno` e estratificar falta de vínculo, turno aberto e par fechado sem valor em `D('motor')`. Sonda distingue cadastro de perda efetiva de hora. `app/docs/BACKLOG.md:1484`, `app/ponto/services/fechamento.py:1022-1102`, `app/escala/services/cadastro_realidade.py:818-824`. Lista ao DP pelo caminho existente.

**1486 — S5b-TROCA-NAO-CRIA-DESCONTO / 1465 — PONTUALIDADE-SO-NO-12X36.** Absorvidas pela O271. Comercial passou ao juiz comum. Col406, 27/08, 08:17 contra 07:00: antes zero, correto 77 min. A classe 12x36 sem escala e a intermitente seguem isentas. Em 01/10 eram 223/571, com impacto candidato de +272,67 h atraso e +184,32 h antecipada. Sonda por dia `e=vinculo_do_dia(c.pk,d,A.escalas,A.celulas)` e `motivo_nao_julga_pontualidade(get_motor_cct(c,d,tipo_escala=e.tipo_escala if e else None))`; contar por classe e rubricas de `D('motor')`. Na hipótese de duplicidade da folga, contar pares idênticos de entrada/saída presentes simultaneamente em `R.periodos` e `R.periodos_ft` do mesmo dia. `app/docs/BACKLOG.md:1776`, `app/ponto/motor_calculo_v2.py:3784`, `app/ponto/motor_calculo_v2.py:4049`, `app/ponto/calculador/regras.py:615-645`. Teto zero.

**1487 — S5b-4-REGRAS.** Cinco itens já respondidos no calculador lateral. A substituição do motor continua sendo O280. `app/docs/BACKLOG.md:1487`, `app/docs/CORTES.md:3926-3940`.

- (1) Noturno: col898 01/10, 0,14 h; col331 21/09, 9,82 h. Sonda `DIFF('horas_noturnas')`. `app/ponto/calculador/regras.py:64-89`.
- (2) Pontualidade: col331 21/09, 0,15 e 0,08 h; col81 25/09, 2,61 h. Sonda `DIFF` das duas rubricas. `app/ponto/calculador/regras.py:185-301`.
- (3) HE100: dobra pelo dia da jornada e ciclo. Medida inicial de 28/09, −50,27 h em 12 dias. Sonda `DIFF` de HE100 e HE100 feriado. `app/ponto/calculador/regras.py:344-383`, `app/ponto/calculador/regras.py:557-560`.
- (4) Folga: col898 01/10, 0,12 h; intermitente zero. Medida inicial de 28/09, +257,40 h em 27 dias. Sonda `DIFF` de folga e trabalhadas, conferindo a partição. `app/ponto/calculador/regras.py:386-524`.
- (5) Falta, DSR, banco são ligações declaradas. Falta vem da ausência decidida; DSR e banco ficam em `DiaPago.objects.filter(mes=m,ano=a,tipo='ajuste',data__isnull=True)`, portanto contam pessoas, sem atribuição diária. Sonda de falta como O105. Horários dos exemplos e erro atual [nao verificado]. `app/ponto/calculador/regras.py:554-564`, `app/ponto/services/dia_pago.py:368-377`.

### Fecho

| BACKLOG | Item | Saída | Motivo | Onde |
|---|---|---|---|---|
| 1401 | O227 | JA FAZ | Leitura sem recusa da escrita | `app/ponto/services/fechamento.py:654` |
| 1408 | O211 (1–3) | JA FAZ | Empresa governa a régua | `app/core/regua_cct.py:408` |
| 1408 | O211 (4–5) | LISTA AO DP | Lacunas identificadas pelo juiz | `app/core/regua_cct.py:426` |
| 1408 | O211 (6–7) | JA FAZ | Especificidade e empate tratados | `app/core/regua_cct.py:280` |
| 1415 | O140 lavratura | JA FAZ | Furo gravado com teto | `app/ponto/services/dia_pago.py:365` |
| 1415 | O140 leitores | ESPERA PALAVRA | Dependência da DIA congelada | `app/docs/CORTES.md:3701` |
| 1434 | O116 | JA FAZ | Lavra lê mapa do motor | `app/ponto/services/dia_pago.py:113` |
| 1435 | O115 três splits | JA FAZ | Rubricas implementadas | `app/ponto/calculador/regras.py:528` |
| 1436 | O114 célula | JA FAZ | Seis marcos disponíveis | `app/escala/models.py:1949` |
| 1436 | O114 (6) motor | FATIA DE O280 | Contorno pertence à troca | `app/docs/CORTES.md:3750` |
| 1436 | O114 (6) demais | ESPERA PALAVRA | Contornos restantes guardados | `app/docs/CORTES.md:3695` |
| 1444 | O106 | FECHAR | Cartório rejulga pela impressão | `app/ponto/services/cartorio.py:1657` |
| 1445 | O105 | ESPERA ! | TXT histórico ainda depende de decisão | `app/docs/BACKLOG.md:1445` |
| 1446 | O104 | JA FAZ | Emissor retroativo existe | `app/ponto/management/commands/emitir_turno_aberto_retroativo.py:152` |
| 1447 | O103 | JA FAZ | Porta limitada a um dia | `app/ponto/portas/celula.py:1489` |
| 1471 | L-084/T8 | JA FAZ | Recorte legal implantado | `app/ponto/motor_calculo_v2.py:2545` |
| 1472 | Dois juízes | JA FAZ | Pontualidade compartilha régua | `app/ponto/motor_calculo_v2.py:3784` |
| 1480 | L-093 | JA FAZ | Teto inclui trabalhado real | `app/ponto/motor_calculo_v2.py:1415` |
| 1481 | Três números | FECHAR | Arquivada sem prova atual | `app/docs/CORTES.md:1094` |
| 1484 | Fechamento zero | LISTA AO DP | Vínculo e batida exigem acerto humano | `app/ponto/services/fechamento.py:1022` |
| 1486 | S5b troca | JA FAZ | O271 absorveu | `app/docs/BACKLOG.md:1776` |
| 1487 | (1) Noturno | JA FAZ | Regra incorporada | `app/ponto/calculador/regras.py:64` |
| 1487 | (2) Pontualidade | JA FAZ | Regra incorporada | `app/ponto/calculador/regras.py:185` |
| 1487 | (3) HE100 | JA FAZ | Regra incorporada | `app/ponto/calculador/regras.py:344` |
| 1487 | (4) Folga | JA FAZ | Partição compartilhada | `app/ponto/calculador/regras.py:418` |
| 1487 | (5) Ligação | JA FAZ | Ausência e ajuste mensal têm fonte | `app/ponto/calculador/regras.py:554` |
| 1465 | Pontualidade por classe | JA FAZ | Comercial alcançado pela O271 | `app/docs/BACKLOG.md:1776` |

**Nenhuma obra independente abre.** Arquivos em comum comprovados com O280/DIA são `app/ponto/motor_calculo_v2.py`, `app/ponto/services/fechamento.py`, `app/ponto/turnos.py` e `app/ponto/calculador/regras.py`. Cruzamento adicional com as demais obras guardadas [nao verificado]. O corte vigente libera voltas específicas da O280 e reserva as fatias 11 e 12 para leitura. `app/docs/CORTES.md:3750`, `app/docs/CORTES.md:5093-5105`.

## 01/01 15:27 · sessao e490be865551 · - · - · origem=Ronald (tmux)

- **O114** — seis marcos e ambas as pausas corrigidos. A grade lê `pausas_dna_periodo` (`app/escala/utils.py:28-81`). Os contornos pelo template continuam vivos (`app/ponto/turnos.py:2069-2094`, `app/ponto/services/triagem_batida.py:151-169`, `app/ponto/motor_calculo_v2.py:982-996`). Saldo congelado pela DIA, com motor destinado à O280 (`app/docs/CORTES.md:3695-3701,3750`). Impacto atual [nao medido].
- **O106** — fechada. Impressão inclui DNA e o cartório compara insumos (`app/ponto/services/cartorio.py:504-520,1657-1692`). Os 252 candidatos históricos tinham quatro divergências com dono (`app/docs/RELATO-ARQUIVO.md:31261`). A sonda correta é `julgar_colab` em DRY normal e forçado, comparando protestos e vereditos efetivamente produzidos.
- **O104** — já faz. O comando retroativo seleciona turnos abertos há 24 horas e utiliza a porta normal (`app/ponto/management/commands/emitir_turno_aberto_retroativo.py:59-174`). Em 03, 06 e 11/09 o col900 passou de zero para três chamados (`app/docs/RELATO-ARQUIVO.md:31265`). DIAG atual pelo comando sem `--apply`, contando pessoas e dias distintos em `[EMITE]`.
- **O103** — já faz. A porta delega um dia com extensão de horizonte desligada (`app/ponto/portas/celula.py:1489-1519`). Para 12/2026 e 01/2027, `censo_col900 --mes M --ano A --empresas E`, uma empresa por execução, sem `--json`, retorna candidatos por pessoa e dia; sua própria regra declara a limitação de casos overnight (`app/ponto/management/commands/censo_col900.py:105-179`).
- **Folga três números** — fechada sem prova, só reabre com caso real (`app/docs/CORTES.md:1094`). Escala certa determinística e partição compartilhada do fechamento e calculador (`app/escala/services/escala_certa.py:23-51`, `app/ponto/calculador/regras.py:418-472`, `app/ponto/services/fechamento.py:1241-1271`). Col882 apresenta classe de cadastro. Compare a partição diária por `dia_da_jornada` com `DiaPago.horas_folga_trabalhada` e a soma com `FechamentoMensal`.
- **Fechamento zero com batida** — fechada, saldo de cadastro ao DP. Horas do buraco parcial são recuperadas, enquanto ausência total de vínculo exige atuação humana (`app/ponto/services/fechamento.py:1022-1102`). A O85 também consta fechada em 01/01 (`app/docs/BACKLOG.md:1598`). Consultar `FechamentoMensal` ativo de total zero e distinguir por `turnos_do_colab`, `escala_vigente` e existência de `DiaPago` na competência.

Todas as consultas foram propostas em leitura, sem execução. Medidas de 12/2026 e 01/2027 [nao medido].

## 01/01 15:27 · sessao 37e49a16df00 · - · - · origem=Ronald (tmux)

**1465 / 1471 / 1472 / 1486 — JA FAZ.** O271 ligou o comercial ao mesmo juiz usado pelo 12x36 com escala. Continuam isentos o 12x36 cru sem marco e o intermitente. Referências `app/docs/BACKLOG.md:1776`, `app/ponto/motor_calculo_v2.py:3784`, `:4049`, `app/ponto/calculador/regras.py:615-645`.

- Col406, 27/08, entrada 08:17 contra 07:00, antes 0, correto 77 minutos. T8 com intervalo, entrada 14:32 e saída 19:00, hoje 452 minutos brutos. Sem intervalo, sobrevive a proteção autorizada. `motor_calculo_v2.py:2545-2596`, `test_l084_vence_o_t8.py:70-91`.
- Col142, 29/09, 14:32–14:38, hoje a guarda de par relâmpago de duração até 360 segundos zera o desconto. O antigo cálculo 6,75 + 1,82 h não é gabarito atual. `motor_calculo_v2.py:1323-1336`, `BACKLOG.md:1465`.
- Medida em 01/10, 223/571 colaboradores com zero atraso, +272,67 h atraso e +184,32 h antecipada na troca antiga. `regras.py:584-598`. Hoje [nao medido].

**1480 — JA FAZ.** Teto sobre trabalhado real, com minutos antes da janela recuperados, zerando desconto em turno aberto. Col890, 22/09, 07:34E 10:20S 11:20E, 10,66 → 8,23 h na cura original, hoje 0 pela guarda de turno aberto. Histórico 572 fechamentos, 45 campos com −30,68 h. `motor_calculo_v2.py:1290-1336`, `:1415-1417`, `BACKLOG.md:1480`. Hoje [nao medido].

**1487 — JA FAZ** (itens 1–5). Adicional noturno importado `regras.py:64-89`; pontualidade `:185-301`; feriado `:344-383`; folga e intermitente `:386-447`, `:491-524`; falta e ajustes de competência são ligação declarada `:554-564`, `dia_pago.py:368-377`. Casos históricos e medidas `BACKLOG.md:1487`, `regras.py:557-560`. A O280 tem a troca e os 17 lugares do motor/fechamento, enquanto a DIA aguarda palavra para os seis restantes. `CORTES.md:3746-3753`, `:5087-5105`. Teto zero para reabertura independente.

Medições só leitura e consultas por dia, rubrica e classe já transmitidas ao agente principal, com modelos e autoridades conferidos. Nenhuma medida atual executada.

## 01/01 15:26 · sessao 1cffe65f4d70 · - · - · origem=Ronald (tmux)

- **O227 — JA FAZ.** Leitura pura disponível, inclusive para apuração devida da competência guardada. A antiga recusa caiu pela L-113. `app/ponto/services/fechamento.py:654-773`, `app/docs/LEIS.md:160`.
- **O211 — JA FAZ.** Régua da empresa, praça declarada, empate e ausência de cadastro tratados pelo juiz único. Lacunas vão ao cadastro. `app/core/regua_cct.py:243-294`, `app/core/regua_cct.py:357-447`.
- **O140 — FATIA DE O280.** Coluna e escritor existem, mas calendário e espelho ainda consultam o motor para saber o furo. `app/ponto/models.py:374`, `app/ponto/services/dia_pago.py:365`, `app/ponto/services/espelho.py:393-409`.
- **O116 — JA FAZ.** Lavratura lê o dia publicado pelo motor e recusa mapa incompleto. O restante da unificação pertence à O280. `app/ponto/services/dia_pago.py:108-119`, `app/docs/CORTES.md:3749`.
- **O115 — JA FAZ.** Três rubricas presentes e calculadas, com suas entradas declaradas. O280 também incorpora as cotas na fatia 8, ainda sem substituir quem paga. `app/ponto/calculador/regras.py:528-565`, `app/ponto/calculador/regras.py:914-972`, `app/docs/CORTES.md:4985`.
- **O105 — ESPERA !.** O TXT ainda consulta faltas vivas, mas a geração comum passou a ler a apuração inteira. A ocorrência histórica da competência guardada exige decisão própria. `app/folha/export.py:929-936`, `app/folha/views.py:262-267`, `app/docs/BACKLOG.md:1445`.

Medidas contemporâneas e consultas específicas encaminhadas ao agente principal. Produção de 12/2026 e 01/2027 [nao verificado].

## 01/01 15:23 · sessao 9a8bf0b1df34 · ESMERIL-DA-FABRICA · construtor · origem=Code

RESUMO: verde | proximo: verificador Codex e leitura final opus | onde: bin/tests/test_prova.sh:78

**R-1 aplicada** [nao verificado]

```diff
- rm -r "$P/$item"
+ rm -r "${P:?}/${item:?}"
```

**Teto observado:** `1 inserção, 1 remoção, 1 arquivo`. Diff na cópia, sem commit (`bin/tests/test_prova.sh:78`).

| Selo | Antes | Depois |
|---|---|---|
| `test_rm_com_guarda.sh:67` | rc 1, uma ocorrência | rc 0, zero ocorrências |
| `test_prova.sh:90` | rc 0, 18/18 | rc 0, 18/18 |

**Defeito para plantar:** restaurar `rm -r "$P/$item"` na linha 78. A execução da BASE demonstrou a queda do selo `bin/tests/test_rm_com_guarda.sh:432` pelo motivo esperado.

Certificação final pendente.

## 01/01 15:22 · sessao 8b8cf6a12e55 · AEJ-GERADOR · construtor · origem=Code

RESUMO: verde | proximo: sessão rodar RED, mutantes e suíte | onde: app/chamados/management/commands/vigiar_fio_morto.py:215

Troca aplicada integralmente. Os quatro hashes resultantes coincidem com os do anexo x_1. Nenhuma discordância com a troca. [nao verificado]

**Decisões**

- D-1 — Importação local e chamada da autoridade existente. `vigiar_fio_morto.py:215-216`.
- D-2 — `batida_sem_toque` com esperado 0 e bloco informativo `livro_da_marcacao`. `vigiar_fio_morto.py:113`, `:300`, `:314`.
- D-3 — Ambas as contagens sem alarme. `vigiar_fio_morto.py:87-88`, `:217-223`.

**Teto da peça**

| Arquivo | Linhas adicionadas |
|---|---:|
| vigiar_fio_morto.py:113 | 8 |
| test_e4a2_c5_memoria.py:145 | 1 |
| test_o261_vigia_fio.py:953 | 5 |
| test_fio_mudo_placar.py:157 | 9 |

Produto **8/9**, testes **15/16**. Maior linha adicionada: 148 colunas. [nao verificado]

Como HEAD ainda é BASE, `git diff --numstat HEAD~1` inclui a fatia anterior e soma 203 linhas de produto e 321 de teste. A peça isolada foi medida por `git diff --numstat HEAD`. [nao verificado]

**RED e mutantes propostos**

- Apagar `batida_sem_toque` do censo deve derrubar `test_fio_mudo_placar.py:157` e `test_o261_vigia_fio.py:953`.
- Apagar o esperado ou o bloco informativo deve derrubar as conferências em `test_o261_vigia_fio.py:998-999`.
- Apagar as impressões deve derrubar `test_fio_mudo_placar.py:161-162`.

Execução do RED, mutantes e suíte [nao verificado], reservada à sessão. [nao verificado]

**Quem mais lê:** `bin/fio_estado.py:125-126` compara censo e esperado, e `:191-194` publica as divergências no ESTADO.

Sintaxe dos quatro arquivos conferida. Diff entregue na cópia, sem commit. [nao verificado]

## 01/01 15:22 · sessao e59cd626d8fa · ENTRADA-LOTE33-0101 · leitura · origem=Code

RESUMO: achado | proximo: nenhuma | onde: app/docs/BACKLOG.md:1785

**A O280 absorve a retomada da V3, as diferenças estruturais das rubricas, o intervalo ainda incorreto e a conclusão da troca das fontes do motor.** As fatias 2 a 7 pousaram. A 8 e a 10 estão guardadas, a 9 depende da 8, e as 11 e 12 aguardam autorização para construir. O motor v2 continua pagando. `app/docs/BACKLOG.md:1785` `app/docs/CORTES.md:3937,5093-5099`

**Critério de entrada.** Menos de dez pessoas sem dinheiro errado exportado vai à saída simples. Alteração de motor, competência exportada, escala, vínculo ou migration exige `!`. Entradas fechadas, listas e esperas têm teto de zero voltas de construção. `CLAUDE.md:255-283` `app/docs/LEIS.md:67` `app/docs/CORTES.md:1208`

**Sondas abaixo.** Executar separadamente para `(m,a)=(12,2026)` e `(1,2027)`. `N(S)=(len({c for c,d in S}),len(set(S)))` conta pessoas e dias-pessoa. `J(e)=janela_fechamento(m,a,e)`. `D=DiaPago.objects.filter(mes=m,ano=a,tipo='dia',versao='motor')`. `F=FechamentoMensal.objects.filter(mes=m,ano=a)`. Campos conferidos em `app/ponto/models.py:320-383,410-484` `app/ponto/janelas.py:22-69`. Resultados atuais [nao medido].

## Entrada das 15 linhas

**1133 — V3-RETOMA.** Absorção expressa pela O280. Em 31/10, HE100 feriado +682/+453 h e folga trabalhada −1.918/−722 h nas comps 09/10. Às 15:48, transbordo reverso decidido, −8,14 h em três dias da 09 para Pauta DP. Pela L-086, plantão previsto em feriado não recebe dobra. A diferença atual [nao verificado]. Arquivos comuns `calculador/he_diaria.py:72-102`, `calculador/regras.py:390-399`. Tetos da O280 mantidos, troca com `!`. `app/docs/BACKLOG.md:1133,1785` `app/docs/CORTES.md:3947` `app/docs/LEIS.md:120`
- Sonda de impacto `python manage.py diff_calculador --mes M --ano A --contra-gravado`. Conta por rubrica pessoas e dias divergentes. A porta nova tem diagnóstico separado `--dia-e-pares-v3`. `app/ponto/management/commands/diff_calculador.py:33-97,627-674`

**1152 — E6-POR-DONO.** Já faz a separação ESTRUTURA/CADASTRO/BATIDA. Em 11/12 o E6 deixou de ser critério e a retirada física ficou aguardando palavra. Sem novo caso de cálculo ou medida [nao medido]. Arquivo comum com motor novo, `e6_oraculo.py`, cujo destino está na dívida da DIA. Pergunta: autoriza retirar o E6 junto da dívida guardada? `app/ponto/management/commands/e6_oraculo.py:54-115` `app/docs/PROMPTS.md:3766` `app/docs/CORTES.md:3750`
- Sonda histórica `python manage.py e6_oraculo --mes M --ano A`, sem `--csv`. Conta dias e pessoas por dono. Serve como diagnóstico. `app/ponto/management/commands/e6_oraculo.py:294-318,395-459`

**1197 — COL309.** Espera admin. Em 30/10 às 14:2x, recálculo daria 181,93→178,06 h trabalhadas, previsto 13.020→12.180 min, DSR perdido 0→5 e saldo 0→−29,57 h. Zero linhas no TXT. Decisões dos quatro dias hoje [nao verificado]. Já houve `!` condicionado à lavra. Cruza `services/fechamento.py`, no pacote da O280. `app/docs/RELATO-ARQUIVO.md:48814-48815` `app/docs/BACKLOG.md:1197,1785`
- Condição original `CelulaDia.objects.filter(colaborador_id=309,data__in=[date(2026,8,23),date(2026,9,4),date(2026,9,6),date(2026,9,11)],veredito_via='admin').values('data','veredito','veredito_em')`. Exigir quatro dias. Sonda mensal de pendências `N(CelulaDia.objects.filter(colaborador__empresa=e,data__range=J(e),veredito__in=CelulaDia.VEREDITOS_ACUSAM).exclude(veredito_via='admin').values_list('colaborador_id','data'))`. A mesma origem do col309 [nao verificado]. `app/escala/models.py:1978-1982,2067-2077`

**1254 — O210.** Absorvida pela FOLHA-ESTRATIFICA em 18/12. Col417, 27/10 às 17:2x, 13.200→3.960 min previstos e 30→9 dias. Col931, 14.400→4.800 min, 30→10 dias, saldo −159,41→−39,98 h. Era defasagem do gravado. Em 17/12, quatro pessoas na comp 12 ficaram na lista residual ao DP. A comp 10 ficou fora da regravação de dezembro. Cruza `services/fechamento.py` com O280. `app/docs/BACKLOG.md:1254,1683,2670` `app/docs/CORTES.md:1522-1529`
- Sonda mensal `recalcular_fechamento_mes(m,a,somente_leitura=True,calcular_devido=True,retornar_objeto=True)` contra `F` nos campos `minutos_previstos,dias_previstos,semanas_dsr_perdido,saldo_banco_horas`. Diária: comparar `por_dia_da_grade(grade_do_fechamento(f))` com `D` nos minutos abonados, previstos e realizados. Contar chaves divergentes com `N`. DSR e saldo são ajustes mensais. `app/ponto/services/fechamento.py:654-679` `app/folha/export.py:390-400` `app/ponto/services/dia_pago.py:386-422`

**1255 — GATE10.** Em 22/10, 40 pares pessoa-rubrica, 34 pessoas, ESTRUTURA em 109 dias/26 pessoas. BATIDA em 13 dias/10 pessoas vai ao DP. Sete totais sem dia identificado continuam inconclusivos. L-099 e L-110 mandam julgar pela regra. `app/docs/BACKLOG.md:1255` `app/docs/LEIS.md:124,138`
- 243, 20 divergências de intervalo, absorvida pelas fatias 3/6. 200b, dez de HE/folga, pela 8. an2f, uma, pela 7 quanto ao noturno. 150 teve zero. A resolução individual atual [nao verificado]. `app/docs/BACKLOG.md:1255,1785` `app/docs/CORTES.md:4635-4653,4985-5005`
- 8069 ainda tem resíduo. Col79 em 29/09, entrada 254 min após marco, saída um minuto antes, 465/720 min. Sistema desconta zero, regra 255 min. Hora absoluta [nao verificado]. O antigo gate de `motor_calculo_v2.py:1881` mudou de lugar. Persiste em `:2547-2572`, e a V3 declara T8 indeterminado em `calculador/pontualidade.py:149-157`. Pergunta: autoriza resolver o predicado da entrada efetivamente atrasada na O280? `app/docs/RELATO-ARQUIVO.md:51438-51463`
- Sonda por rubrica: montar `M` e `O` com `DiaPago` das versões motor e oraculo, indexados por `(colaborador_id,data)`. `N({k for k in M.keys() & O.keys() if getattr(M[k],campo)!=getattr(O[k],campo)})`. Campos `horas_extras_100_feriado`, `horas_folga_trabalhada`, `horas_intra_indenizada`, `horas_noturnas`, `horas_atraso`, `horas_saida_antecipada`. Separar ausências de versão. Impacto, não certificação. `app/ponto/models.py:323-348`

**1245 — CONTRATO-20-E2.** (i) Dos 22 originais, 12 voltavam pela porta e dez da 09 iam ao DP. Em 17/12 ainda havia 16 cobranças espúrias, dez pessoas, zero entregue. A classe específica de folga tinha oito dias/quatro pessoas. Detector consulta feriado, faltando cobertura integral da classe. Data/hora individual [nao verificado]. Saída DP. `app/docs/BACKLOG.md:1237,1245` `app/ponto/management/commands/detectar_ausencias.py:617-641`
- (ii) Eventos de regeneração, município e vínculo presentes. Cron rebaixado a VIGIA desde 04/11. A causa histórica por ato permanece [nao verificado]. Juiz compartilhado com a Pirâmide, `app/core/juizes.py:302`. Alterar escala/vínculo exige `!`. `app/ponto/portas/celula.py:628-660` `app/colaboradores/services/vinculo.py:977-1075` `app/config/crons.py:2234-2236`
- Sonda `N({(ch.colaborador_id,d) for ch,d in espurios(universo()) if J(ch.colaborador.empresa)[0]<=d<=J(ch.colaborador.empresa)[1]})`, funções de `app/chamados/services/feriado_reavaliar.py:16-41`. O estado atual permite contar o estoque. O ato causador exige trilha histórica em `app/core/models.py:359-369`.

**1397 — O239.** Diagnóstico fechado. Col49, 30/09 às 22:27, após TXT das 20:07. Col221, 03/10 às 00:55, após TXT de 01/10 às 22:44. Duas escritas sem origem identificada. A regra atual permite recálculo fora da guarda pela L-113. A 09 segue protegida. Valor pago versus devido [nao verificado]. Pauta DP se houver diferença. Cruza `services/fechamento.py` com O280. `app/docs/BACKLOG.md:1397` `app/docs/LEIS.md:160-161` `app/ponto/services/fechamento.py:39-53,1956-1967`
- Sonda: `x=competencia_entregue(e.pk,m,a,registro=True)`. Se existir, `N(D.filter(colaborador__empresa=e,lavrado_em__gt=x.gerado_em).values_list('colaborador_id','data'))`. Acrescentar `F.filter(colaborador__empresa=e,atualizado_em__gt=x.gerado_em)`. São candidatos a escrita posterior, origem indevida [nao verificado]. `app/folha/export.py:731-770` `app/ponto/models.py:380-383,483-484`

**1404 — O222.** A releitura após a fábrica e o descarte da sobra continuam presentes. Caso de teste 23/09, jornada 08–17, lavra em 07/10 às 18:45, `furo`→`cobrado`, zero minutos. Em 17/10, 381 dias mudaram, 516 emissões nos dois lados, zero pessoas mudaram de retenção. Descarte indevido, zero na frota. Os 31/9.008 dias passaram a convergir em uma passada. Juiz comum com Pirâmide. `app/ponto/services/cartorio.py:1167-1171,1190-1232,1265-1270` `app/ponto/tests/test_bateria_lavratura.py:1181-1211,1251-1278` `app/docs/BACKLOG.md:1404`
- Sonda de estoque: células `veredito='furo',veredito_via='cartorio'`, por `J(e)`, com cobrança viva segundo `cobranca_viva_do_dia`. Contar pares célula/pessoa. A primeira passada e a sobra descartada não são reconstruíveis exatamente pelo estado persistido. `app/escala/models.py:1978-2077` `app/chamados/juizes.py:2494`

**1387 — O232.** Pousos A/B em 09/10 e complemento da ata em 26/10. Col1006, 03/10 18:55 E, 22:00 S, 23:00 E, 04/10 08:59 S. A saída pertence ao turno de 03/10, 784 min antes das decisões de HE, sem a órfã seguinte. Em 27/10, 18 células/13 pessoas rejulgadas, zero dinheiro. Código atual inclui a borda e o montador da ata. O280 fatia 2 consome essa autoridade. `app/ponto/turnos.py:635-722,942-1093` `app/escala/utils.py:2143-2229` `app/docs/BACKLOG.md:1387,1919,1946` `app/docs/LEIS.md:158`
- Sonda: `turnos_do_colab(c,*J(e))`. Selecionar turno fechado cruzando meia-noite cuja última lâmpada em `CelulaDia.ata` esteja apagada no dia do turno e cuja saída conste das órfãs na célula seguinte. Contar `(c.pk,t.data_turno)` com `N`. `app/ponto/turnos.py:43,1993` `app/ponto/services/cartorio.py:770-796` `app/escala/models.py:2077`

**1529 — O49.** A afirmação antiga de que o motor ignora a flag caiu. O campo está em `escala/models.py:164` e o leitor em `motor_calculo_v2.py:2194-2255`. Em 13/08 06:56/13:15/15:57 e 18/08 06:52/13:30/15:50, pausa fixa, 440 min trabalhados, zero HE e intra. Em 22/12, nove pessoas/56 dias, 2.267→813 min. A espera de setembro foi revogada. `app/ponto/tests/test_intervalo_pre_assinalado_contrato.py:232-251` `app/docs/CORTES.md:368,1104` `app/docs/BACKLOG.md:2978`
- **Ainda erra por duração.** Caso de teste 13/08, 07–19, pausa cadastrada de 60 sem batida, flag False: sistema 720 trabalhados e 60 intra, regra 660 e zero. Absorvido nas fatias 3/6 da O280, troca com `!`. `app/ponto/tests/test_intervalo_pre_assinalado_contrato.py:29,260-274` `app/docs/LEIS.md:79-82`
- Pausa batida e paga também foi medida em 29/12. Col1102, 20/12, 18:57/01:01/02:01/06:51, deve ter 655 min e zero pausa paga, sistema pagava 60. O botão do admin encerrou sem pouso em 31/12 às 23:58, com 12 pessoas/17 dias para DP. `app/docs/CORTES.md:3749-3752` `app/docs/BACKLOG.md:2956`
- Sonda: cruzar `D.filter(horas_intra_indenizada__gt=0)` com `CelulaDia.objects.filter(trabalha=True,escala_geradora__tipo_escala__intervalo_modo='duracao',escala_geradora__tipo_escala__intervalo_indenizavel=False)` por `(colaborador_id,data)`. Confirmar ausência de pausa com `intervalos_do_turno` e contar por `N`. `app/escala/models.py:159-168,1133,1978-1992` `app/ponto/turnos.py:499-543`

**1561 — O60.** Fontes corrigidas. Motor lê períodos pelo marco, previsto pelo dia e piso de intervalo. Col369, 23/09 07:01/13:00/13:59/14:59, caso registrado de zero→419 min. Col840, 13–19, previsto 720→345 min. Certificação integral dos 26 campos [nao verificado]. Saldo na O280 fatias 2–6. A antiga proibição da flag foi superada pela L-031; 07/08 canceladas, 09 continua esperando `!` de critério. `app/ponto/motor_calculo_v2.py:638-778,1461-1520,2166-2255,3083-3086` `app/ponto/tests/test_e3_completa_o_marco_manda.py:6-16,125-143` `app/docs/BACKLOG.md:1561`
- Sonda `N({(d.colaborador_id,d.data) for d in D.select_related('colaborador') if d.minutos_previstos!=minutos_previstos_do_dia(d.colaborador,d.data)})`. Separar isentos, retratações e diferenças de cadastro antes de declarar erro estrutural. `app/escala/utils.py:2428-2478` `app/docs/LEIS.md:124`

**1519 — O39 (1).** Botão Reabrir existe. A porta exige `editar_folha`, muda aprovado→aberto e registra autor e descrição. Falta motivo obrigatório e antes/depois. O antigo `views.py:872` já é outro trecho. O corte FOLHA-IGUAL-A-ANTIGA de 27/12 deixou essa ampliação registrada, aguardando palavra. Arquivo comum com livro dos toques, `app/ponto/views.py:1483-1507`. Col504, 09/2026, estado atual [nao verificado]. Autoriza completar exclusivamente motivo e trilha da reabertura? `app/docs/CORTES.md:3084` `app/docs/BACKLOG.md:1504`
- Sonda `LogAuditoria.objects.filter(acao='reabrir_fech_colab',modelo='FechamentoMensal',objeto_id__in=F.values('pk'),valor_antes__isnull=True,valor_depois__isnull=True)`. Cruzar objeto com colaborador do FM. Dia de jornada não existe nesse ato mensal. `app/core/models.py:360-371`

**1519 — O39 (2).** K6 recusa antes da materialização, informa competência entregue e conserva a pergunta para DP. Reabrir a linha não derruba a guarda de entrega. Pergunta 25092, col504, hora e resultado atual [nao verificado]. O aviso já existe. Juiz comum com Pirâmide, K6. `app/chamados/services/validacao.py:821-828` `app/chamados/services/materializacao.py:915-917` `app/ponto/services/fechamento.py:2048-2099`
- Sonda `N(PerguntaDisputa.objects.filter(pk__in=LogAuditoria.objects.filter(acao='veto_competencia_do_fato',modelo='PerguntaDisputa').values('objeto_id'),colaborador__empresa=e,data_evento__range=J(e)).values_list('colaborador_id','data_evento'))`. `app/chamados/models.py:3051-3061` `app/core/models.py:360-371`

**1542 — O58.** Registro livre já pousado. Avulso, lote e rescisão guardam autor, período e PDF, com hash nulo por decisão. Em 26/09, 71/75 lotes livres e 1.709/1.720 espelhos sem hash. Hora individual [nao verificado]. Hash espera parecer jurídico. O antigo `folha/services.py:174` não existe mais nesse caminho. Pergunta: o advogado autorizou carimbar hash no período livre? `app/relatorios/services.py:101-116,279-283` `app/relatorios/views.py:1160-1163` `app/folha/views_rescisao.py:366-368` `app/docs/BACKLOG.md:1542,1545`
- Sonda `RegistroPDFAuditavel.objects.filter(tipo='espelho_livre',hash_sha256__isnull=True,data_inicio__lte=fim,data_fim__gte=ini,colaborador_id__in=Colaborador.objects.filter(empresa=e).values('pk')).values_list('colaborador_id','data_inicio','data_fim')`. Expandir cada interseção com `J(e)` em dias e aplicar `N`. PDFs antigos sem registro permanecem [nao verificado]. `app/relatorios/models.py:23-59`

**1544 — K6-SITIOS.** Inventário de 26/11: 64 sítios, 61 fora do cartório. Nenhum dia-pessoa com dano foi provado [nao medido]. RAZAO-DA-SOBRA pousou em 03/12, portanto a espera de dependência terminou. O corte literal RAZAO-LEIS-1-6-2611 em CORTES [nao verificado]. Cruza Pirâmide no registro do K6. Sonda mínima: recensear os 61 chamadores atuais, cruzar `LogAuditoria.ator,modelo,objeto_id,criado_em,valor_antes,valor_depois` com a competência do fato. Não há campo que identifique exatamente o sítio executor. `app/docs/BACKLOG.md:1544` `app/docs/CORTES.md:1020` `app/core/juizes.py:346-354` `app/core/models.py:359-369`

**1157 — PERGUNTA-VIVA-LOGA.** O defeito de log permanece. Exemplo registrado em 05/10, perguntas 36573/38273, resposta 12:00, tipo cobrado S e ata E. O retorno S está correto e o código emite ERROR para situação prevista. Em 17/11, 729 erros/24h, 125 perguntas, zero HTTP 500. Já existe resumo diagnóstico. Cruza juiz C6 da Pirâmide. Saída simples, aviso. `app/chamados/services/materializacao.py:540-605` `app/docs/BACKLOG.md:1157,1684` `app/chamados/management/commands/reconstruir_lista_resolver.py:14-47`
- Sonda: `PerguntaDisputa.objects.filter(tipo_resposta='hora',colaborador__empresa=e,data_evento__range=J(e))`. Para cada `p`, chamar `pergunta_viva(p)` sob `_observar_chamadas()` e incluir `(p.colaborador_id,p.data_evento)` quando `r.get('tipo_pelo_marco',(None,False))[1]`. Aplicar `N`. `app/chamados/management/commands/medir_ramo_slot_celula.py:52-103` `app/chamados/models.py:3051-3075`

## Fecho

| BACKLOG | Item | Saída | Motivo | Prova |
|---|---|---|---|---|
| 1133 | Retoma | FATIA DE O280 | Absorção expressa, troca ainda protegida | `app/docs/CORTES.md:3947` |
| 1152 | Medida | FECHAR | E6 aposentado como critério | `app/docs/PROMPTS.md:3766` |
| 1197 | Recálculo | LISTA AO DP | Quatro decisões do admin antes do ato autorizado | `app/docs/BACKLOG.md:1197` |
| 1254 | Deriva | FECHAR | Absorvida pela estratificação | `app/docs/BACKLOG.md:1683` |
| 1255 | 243/200b/an2f | FATIA DE O280 | Rubricas cobertas pelo desenho novo | `app/docs/CORTES.md:4635,4985` |
| 1255 | 8069 | ESPERA PALAVRA | Predicado T8 continua sem resposta | `app/ponto/calculador/pontualidade.py:149` |
| 1255 | BATIDA | LISTA AO DP | Dono já medido | `app/docs/BACKLOG.md:1255` |
| 1245 | (i) Emissores | LISTA AO DP | Classe residual pequena sem competência entregue | `app/docs/BACKLOG.md:1237,1245` |
| 1245 | (ii) Eventos | JA FAZ | Eventos presentes e cron vigia | `app/config/crons.py:2234` |
| 1397 | Escritas antigas | FECHAR | Diagnóstico fechado, escritor desconhecido | `app/docs/BACKLOG.md:1397` |
| 1404 | A e B | JA FAZ | Releitura e descarte na origem | `app/ponto/services/cartorio.py:1230,1268` |
| 1387 | Borda e ata | JA FAZ | Pousos e complemento presentes | `app/docs/BACKLOG.md:1919` |
| 1529 | Pausa fixa | JA FAZ | Cadastro lido pelo motor | `app/ponto/motor_calculo_v2.py:2216` |
| 1529 | Duração | FATIA DE O280 | Resíduo do cálculo na pausa | `app/ponto/tests/test_intervalo_pre_assinalado_contrato.py:260` |
| 1529 | Pausa batida | LISTA AO DP | Última volta encerrou sem pouso | `app/docs/BACKLOG.md:2956` |
| 1561 | Fontes e saldo | FATIA DE O280 | Fontes migradas, troca pendente | `app/docs/BACKLOG.md:1785` |
| 1561 | Apply 09 | ESPERA ! | Competência protegida | `app/docs/BACKLOG.md:1561` |
| 1519 | (1) Motivo | ESPERA PALAVRA | Corte explícito de só registrar | `app/docs/CORTES.md:3084` |
| 1519 | (2) Recusa | LISTA AO DP | Recusa informada pela porta K6 | `app/chamados/services/materializacao.py:915` |
| 1542 | Registro | JA FAZ | PDF livre recuperável | `app/relatorios/services.py:101` |
| 1542 | Hash | ESPERA PALAVRA | Parecer jurídico pendente | `app/docs/BACKLOG.md:1542` |
| 1544 | 61 sítios | FECHAR | Inventário sem dano demonstrado | `app/docs/BACKLOG.md:1544` |
| 1157 | Log | FECHAR | Aviso simples já contado | `app/docs/BACKLOG.md:1157` |

**Nenhuma obra independente abre.** As fatias de dinheiro ficam na O280, nos tetos autorizados. As demais têm saída existente, cura pousada ou autorização pendente. `CLAUDE.md:264-283` `app/docs/CORTES.md:5093-5099`

Limites da leitura [nao verificado]: o anexo não existia como arquivo, usei o texto fornecido e as linhas do BACKLOG. A cópia não tinha metadados Git para conferir o hash. Uma janela de cartório do explorador excedeu a dieta, com 169 linhas. Nenhuma sonda foi executada em produção, nenhuma suíte foi rodada e nenhum arquivo foi alterado. [nao verificado]

## 01/01 15:21 · sessao 2475d02eb729 · ENTRADA-LOTE34-0101 · leitura · origem=Code

RESUMO: achado | proximo: nenhuma obra independente | onde: bin/disjuntor.py:2507

**Conferência de 01/01/2027**

As 17 linhas estão em `app/docs/BACKLOG.md`, nas posições indicadas. O anexo avulso e a identificação Git do commit estão [nao verificado]. A leitura foi feita sobre a cópia fornecida.

A entrada exige impacto medido, solução existente, dependências e teto. Alterações no motor v2, competência exportada, escala, vínculo e migrations exigem autorização própria. `CLAUDE.md:193,255-283`.

**Moratória:** FOCO-PRODUTO-V2-1312-0225 registra ferramentas até os três pousos previstos. Em 01/01, Ronald abriu exceção exclusivamente para a receita de provas da ESMERIL. O corte original no CORTES está [nao verificado]; seu literal consta em `app/docs/PROMPTS.md:3870` e a emenda vigente em `app/docs/CORTES.md:5156-5157`.

**ESMERIL-DA-FABRICA:** já cobre registro de tentativas, prova por entrada e controle da bateria. O selo da O112 integra seu inventário. Os 149 selos continuam rodando. As curas antigas O11, O20, O56 e O57 antecedem essa obra. Absorção específica das demais linhas [nao verificado]. `app/docs/BACKLOG.md:3062`, `bin/selos_pouso.json:497-505`, `app/docs/CORTES.md:4756`.

### Respostas por linha

- **1048 — O261-E-F5C.** Já faz. O predicado do clique morto distingue carimbo de materialização efetiva; o fio o consome. Em 02/09, 815 de 2.069 materializadas tinham lastro e 1.254 precisavam permanecer visíveis. Erro atual [nao verificado]. Registrar juiz cruzaria PIRAMIDE em `app/core/juizes.py` e exigiria corte L-011. Teto zero. `app/chamados/services/raiox.py:191-227`, `app/chamados/services/fio.py:714-717`, `app/docs/LEIS.md:69`.
- **1120 — TELA-PREFIXO-SEM-GUARDA.** A falha do selo permanece. Compara includes sem prefixos. As duas rotas atuais coincidem. Se `colaboradores/` mudar, três caminhos do diagnóstico ficam órfãos sem vermelho. Ocorrência real [nao verificado]. Sonda mínima: comparar AST dos pares prefixo/include e referências JS. Sem dano provado, fechar. Teto zero. `app/core/tests/test_rota_pede_sessao.py:150-163,307-316`, `app/config/urls.py:28`, `app/ponto/services/diagnostico_escala.py:41-45`.
- **1210 — B3.** Vivo. Em 14/12 às 03:08, opus aprovou com zero bloqueios e 20.277 testes, mas o B3 permaneceu fechado pela reprovação de outra sessão. Ronald liberou às 23:20. O recibo APROVA-DIFF já é permanente, porém o segundo portão continua dependendo do estado B3. Teto proposto: uma volta. **Autoriza corrigir a leitura entre sessões?** `app/docs/RELATO.md:1299`, `bin/disjuntor.py:1450-1468,2493-2516,2636-2694`.
- **1350 — O98.** Parcial. Glossário existente e CLAUDE já aponta para ele. Faltam completar os 21 termos, conferir âncoras, PRIMER e geração do card. Em 10/10, 20 insumos conferidos. Dano atual [nao medido]. Sonda: censo dos 21 termos e comparação do card com sua fonte. Teto proposto: uma volta documental. **Autoriza completar a O98 na vaga de instrumento?** `app/docs/GLOSSARIO.md:3-34`, `mensageria/nucleo/repertorio.py:106-108`, `app/docs/CORTES.md:797`.
- **1391 — O224.** Fechada integralmente. Em 10/10 às 11:0x, Ronald redefiniu o pronto para o número alcançado. Redução de 11.829 caracteres, aproximadamente 5,9 mil tokens conforme registro, 66 selos verdes. Teto zero. `app/docs/RELATO-ARQUIVO.md:39789-39815`, `app/docs/LEIS.md:137`.
- **1407 — O220.** Fechada em 07/10. Redução da carga viva de 275.549 bytes, 21,1%, com 62 selos e delta zero. L-109 continua mandando mover a história e preservar a regra. Sonda: tamanhos e ponteiros atuais. Teto zero. `app/docs/BACKLOG.md:1407`, `app/docs/LEIS.md:33-40,137`.
- **1428 — O122.** Etapa 1 restaurada, etapas seguintes avançaram. Wizard em Atalhos. Em 31/12, 426 escalas, 204 utilizadas e 577 pessoas. Falta clique final registrado. Cruza PILULA-UMA-MEDIDA em `app/escala/tests/test_o122_etapa1_barra_em_tipos.py`; teto zero para a entrada antiga. `app/escala/views.py:475-520`, `app/docs/BACKLOG.md:3040`, `app/docs/CORTES.md:4206,4395`.
- **1438 — O112.** Derivado atualizado depois do push. Foram seis recusas em 02/10, cerca de dez minutos por recusa. A medida da sombra também passou a conservar o último valor e recusar duração ausente. Resta a falha de índice da O57. Teto zero para a cura original. `bin/pos_push.sh:4-37`, `bin/crons_duracao.py:108-118`, `app/config/crons.py:283-309`.
- **1443 — O107.** Fechada. Em 01/10, início às 04:08 mais 1.947 segundos terminava às 04:40:27, invadindo 27 segundos do vizinho. Hoje o início deriva da duração, e a impossibilidade levanta erro. A saturação mais recente pertence à CRON-NAO-CABE-SOMBRA-155-MIN, autorizada em duas voltas. `app/config/crons.py:173-176,276-313,403-405`, `app/docs/CORTES.md:4069`.
- **1456 — O4 (1).** Já faz a guarda contra morte em lote. P0 de 20/09 à meia-noite: 304 ativos sem acesso, 201 previstos no dia seguinte. Censo de 01/10 registrou zero escritores capazes de matar várias credenciais. `app/core/models.py:301-327`, `app/core/tests/test_acesso_nunca_em_lote.py:40-124`.
- **1456 — O4 (2).** A migração por estado existe. O legado aceito ganha carimbo de última observação. Publicação de `tokens_sem_carimbo` no placar [nao verificado]. Cabe consulta ou aviso simples. `app/api/credencial.py:106-168`, `app/core/models.py:329-339`.
- **1456 — O4 (3). ACHADO.** A regra registrada diz acima de 30%; o cron usa 40% e piso de 15 aparelhos. Exemplo sintético, 01/01 às 10h, seis de quinze falhando: código responde OK, regra antiga manda alarmar. Ocorrência real [nao verificado]. Autorização da mudança de limite [nao verificado]. A lista de auth também cita `views_auth.py`, enquanto o login está em `api/views.py`, arquivo do livro e ESMERIL-V2. Teto proposto: uma volta. **Ronald confirma 40% e piso de 15 aparelhos?** `app/docs/BACKLOG.md:1456`, `bin/vigia_logins.sh:28,43,52-60`, `app/config/crons.py:348`, `app/api/views.py:221`.
- **1456 — O4 (4).** Replay equivalente autorizado. Em 01/10 às 01:4x, 55 credenciais comparadas, zero mudanças. A janela horária foi retirada em 06/12; smoke específico de login e batida é a fatia 2 registrada. **Autoriza abrir essa fatia do smoke?** `app/docs/CORTES.md:691,888`, `app/docs/PROMPTS.md:3564`, `bin/deploy.sh:127-130`, `app/docs/BACKLOG.md:776`.
- **1456 — O4 (5).** Já faz. Sete casos de regressão guardam a passagem do relógio e revogação por senha. `app/api/tests/test_regressao_p0_relogio.py:51-95`, `app/docs/RELATO-ARQUIVO.md:31289`.
- **1456 — O4 (6).** Já faz lista e pauta de deslogados. Em 30/09, sete de nove pautas manuais estavam erradas; a origem foi corrigida. Último login antigo, isoladamente, não prova deslogamento. `app/ponto/services/deslogados.py:74-197`, `app/ponto/services/pautas_dos_deslogados.py:8-22,51-84`.
- **1463 — O11.** Fechada em 01/10 às 12:3x. Cinco de oito fatias caíram em 24/09 às 21:5x por contador cravado. Hoje o contador deriva de `len(pend)`. Cruzamento histórico com PIRAMIDE em `app/core/juizes.py`. Sonda: censo dos asserts numéricos. Teto zero. `app/core/registro_baixa.py:141-161`, `app/ponto/tests/test_contract_juiz_feriado.py:96-110`.
- **1464 — O12.** Fechada em 01/10 às 12:4x. Em 24/09, 19 de 196 turnos mudavam de classificação sem consumidor. As três chaves mortas desapareceram; PDF lê feriado do espelho e folga gravada. Horários individuais [nao verificado]. Teto zero. `app/relatorios/pdf_espelho.py:256-259,455-459,575-576`, `app/relatorios/cartao_pela_celula.py:113`.
- **1498 — O20.** Fechada. Dois falsos vermelhos em 24/09. Em 01/10, 36 contratos migrados, 16 imunes por AST, 19 sem leitura e 11 exceções declaradas. Sonda: censo de leitores de fonte. Exceções documentadas permanecem; erro novo [nao verificado]. Teto zero. `app/core/censo_fonte.py:37-67`, `app/core/tests/test_o20_contrato_julga_codigo.py:122-161,179-208`.
- **1501 — O23.** Fechada. Em 24/09, contador deu 1,0 contra 1,5. Hoje filtra usuário e ações e desempata por instante e PK. Cruza HAIKU-OPERADOR-FAZ em `app/core/intake_conversa.py`. Sonda separa empates e universos. Teto zero. `app/core/intake_conversa.py:90-139`, `app/core/tests/test_haiku_contador_ordem.py:26-47`.
- **1515 — O35 F1.** Feita. Exceções derivadas da declaração. A meta de 22 foi substituída por 20 pela L-100. O selo recusa verde com exceção cheia. `app/core/configuracao_efeito.py:297-320`, `app/core/contratos_estruturais.py:1048-1065`, `app/docs/CORTES.md:741`.
- **1515 — O35 F2.** Quatro células declaradas e verdes: batida, escala, fechamento e escritor de chamado. Em 25/09, havia 122 escritas fora de porta em 49 arquivos; em 22/10 o censo do escritor zerou. `app/core/contratos_estruturais.py:360-388,451-457,503-527`.
- **1515 — O35 F3.** A12 e A6 curados em 25/09. A12 corrigiu 81 dias futuros em dez pessoas; A6 tinha zero pessoas em produção. A14 resolvido por corte de 03/10: escrita pela porta, leitura condicionada ao vigia. Medição 11/11, zero nos dois sentidos. Cruza PIRAMIDE em `app/core/juizes.py` e livro em `app/ponto/views.py:2624`. `app/core/juizes.py:465-494`, `app/relatorios/views.py:284-301`.
- **1515 — O35 F4 e proximidade.** Fallback próprio substituído pelo zero declarado da L-103. `_perto` passou a perguntar à autoridade. O saldo real de turno/marcos pertence à DIA-DA-BATIDA-JUIZ-UNICO. Cruza motor v2, que exigiria `!` para nova alteração. Teto zero nesta entrada. `app/escala/utils.py:2234-2248`, `app/ponto/motor_calculo_v2.py:2501-2515`, `app/core/contratos_estruturais.py:227-232`.
- **1540 — O56.** Fechada. Desde a cura, a suíte recebe o commit por `git archive`. A árvore suja não aproveita carimbo de outro commit. Sonda: comparar SHA do push e árvore montada. Impacto atual [nao medido]. `bin/pre-push.sh:27-43,65-74,144`, `bin/arvore_do_push.sh:2-14`.
- **1541 — O57. ACHADO.** Cura original pousou em 26/09, `a8fa5dcf`. Dois selos tinham sido apagados indevidamente. Há tripwire e commit por caminhos, mas `pos_push` ainda commita o índice inteiro. Uma alteração alheia staged pode entrar junto do TICKETS. Ocorrência atual [nao verificado]. Teto proposto: uma volta. **Autoriza corrigir o escritor remanescente da O57?** `app/docs/TICKETS.md:590`, `bin/commit_so_o_declarado.sh:30-54`, `bin/pos_push.sh:28-31`.

### Sondas exatas propostas, sem execução

Para cada mês, `a,b` são respectivamente `2026-12-01,2027-01-01` e `2027-01-01,2027-02-01`. `dias` contém as datas desse intervalo. Para cada conjunto `P` de pares pessoa-dia, a contagem é `len({c for c,d in P}), len(P)`. Resultados atuais de todas as consultas [nao medido].

- **1048:** `P={(p.colaborador_id,p.data_evento) for p in PerguntaDisputa.objects.filter(data_evento__gte=a,data_evento__lt=b,materializada_em__isnull=False) if pergunta_sem_acao_possivel(p)}`. Conta exclusões pela regra atual; divergência histórica [nao verificado]. `app/chamados/models.py:3051-3061,4345`, `app/chamados/services/raiox.py:191-227`.
- **1428:** `P={k for k,v in vinculos_dos_dias((c,d) for c in Colaborador.objects.values_list('pk',flat=True) for d in dias).items() if v is not None}`. Mede utilização, inclusive previsão futura. `app/escala/alimentacao.py:340-362`, `app/escala/models.py:1130-1136`.
- **1456(2):** `P=set(CredencialUsuario.objects.filter(usuario__colaborador__isnull=False,legado_visto_em__date__gte=a,legado_visto_em__date__lt=b).annotate(d=TruncDate('legado_visto_em')).values_list('usuario__colaborador__pk','d'))`. Somente última observação disponível. `app/core/models.py:329-339`, `app/colaboradores/models.py:353`.
- **1456(6):** `R=MetricaSnapshot.objects.filter(chave='app_deslogados',escopo='frota',escopo_id__isnull=True,data_ref__gte=a,data_ref__lt=b).values_list('data_ref','detalhe')`; `P={(i['colaborador_id'],d) for d,x in R for i in x.get('itens',[]) if i['sessao']!='entrou depois'}`. Conta dias fotografados. `app/inteligencia/models.py:81-105`, `app/ponto/services/deslogados.py:169-197`.
- **1464:** Para cada `(mes,ano)`, percorrer `universo_da_competencia(mes,ano)`; obter `ini,fim=janela_competencia(c.empresa,mes,ano)`; para cada turno fechado de `turnos_do_colab(c,ini,fim)`, definir `d=t.data_turno`, `e=t.entrada.timestamp.date()`, `h=feriados_do_colab(c,min(d,e),max(d,e))`; incluir `(c.pk,d)` quando `(d in h)!=(e in h)`. Mede exposição à classificação antiga. `app/ponto/turnos.py:1993-2013`, `app/core/feriados.py:135-168`, `app/folha/export.py:51-55`.
- **1501:** `LogAuditoria.objects.filter(acao='ia_acao_turno',criado_em__date__gte=a,criado_em__date__lt=b).values_list('usuario_id','objeto_id','criado_em','pk','descricao')`. Agrupar pelo primeiro segmento de `descricao`, contar pares objeto-dia positivos com empate de instante entre pergunta e preview. Mede exposição ao flake antigo. `app/core/models.py:349-366`, `app/core/intake_conversa.py:80-85,116-139`.
- **1515 F3:** `P={(x.colaborador_id,d) for x in Ausencia.objects.filter(status='aprovada',data__lt=b) for d in dias_da_ausencia(x.tipo,x.data,x.data_fim,a,b-timedelta(days=1))}`. Mede cobertura. Para A14, `divergencia_situacao_afastado()` mede o cadastro atual; estado cadastral histórico [nao verificado]. `app/ponto/models.py:753-771,819`, `app/ponto/services/afastado_avisa.py:147-173`.
- **1515 F4:** `P={(x.colaborador_id,x.data) for x in CelulaDia.objects.filter(data__gte=a,data__lt=b).select_related('colaborador') if realizado_do_dia(x.colaborador,x.data).sem_turno}`. Mede dias sem par, cujo zero é devido pela regra. `app/escala/models.py:1978-1987`, `app/ponto/turnos.py:771-794`.
- Nas demais linhas de fábrica e documentação, não existe população pessoa-dia correspondente. O4(1,3,4,5) também carece de histórico de tokens emitidos e rejeições 401. Contagem exata por pessoa [nao verificado]. `app/core/models.py:325-327`, `bin/vigia_logins.sh:9-11`.

### Fecho

| BACKLOG | Item | Saída | Motivo | Arquivo:linha |
|---|---|---|---|---|
| 1048 | Clique morto | JA FAZ | Predicado existente | `app/chamados/services/raiox.py:191` |
| 1120 | Prefixos | FECHAR | Risco hipotético sem dano provado | `app/core/tests/test_rota_pede_sessao.py:150` |
| 1210 | B3 | ESPERA PALAVRA | Portão permanece dependente da sessão | `bin/disjuntor.py:2507` |
| 1350 | O98 | ESPERA PALAVRA | Documento incompleto e ferramenta congelada | `app/docs/CORTES.md:797,5157` |
| 1391 | O224 | FECHAR | Pronto redefinido e cumprido | `app/docs/RELATO-ARQUIVO.md:39789` |
| 1407 | O220 | FECHAR | Dieta realizada | `app/docs/BACKLOG.md:1407` |
| 1428 | O122 | JA FAZ | Barra e wizard já restaurados | `app/escala/views.py:513` |
| 1438 | O112 | JA FAZ | Derivado escrito após push | `bin/pos_push.sh:19` |
| 1443 | O107 | JA FAZ | Horário derivado da medida | `app/config/crons.py:283` |
| 1456 | O4.1 | JA FAZ | Guarda contra revogação em lote | `app/core/tests/test_acesso_nunca_em_lote.py:116` |
| 1456 | O4.2 | JA FAZ | Credencial por estado | `app/api/credencial.py:157` |
| 1456 | O4.3 | ESPERA PALAVRA | Limite diverge do registrado | `bin/vigia_logins.sh:28` |
| 1456 | O4.4 | JA FAZ | Replay autorizado | `app/docs/CORTES.md:691` |
| 1456 | O4.4 smoke | ESPERA PALAVRA | Fatia posterior registrada | `app/docs/BACKLOG.md:776` |
| 1456 | O4.5 | JA FAZ | Regressão do relógio coberta | `app/api/tests/test_regressao_p0_relogio.py:51` |
| 1456 | O4.6 | JA FAZ | Lista e pauta existentes | `app/ponto/services/deslogados.py:169` |
| 1463 | O11 | FECHAR | Contador derivado | `app/core/registro_baixa.py:141` |
| 1464 | O12 | FECHAR | Chaves mortas removidas | `app/relatorios/pdf_espelho.py:256` |
| 1498 | O20 | FECHAR | Contratos originais curados | `app/core/censo_fonte.py:37` |
| 1501 | O23 | FECHAR | Universo e ordem corrigidos | `app/core/intake_conversa.py:116` |
| 1515 | O35 F1 | JA FAZ | Exceções derivadas e teto 20 | `app/core/configuracao_efeito.py:297` |
| 1515 | O35 F2 | JA FAZ | Quatro células existentes | `app/core/contratos_estruturais.py:360` |
| 1515 | O35 F3 | JA FAZ | A12, A6 e A14 curados | `app/core/juizes.py:465` |
| 1515 | O35 F4 | JA FAZ | Zero declarado pela lei | `app/escala/utils.py:2247` |
| 1515 | Saldo turno | FATIA DE DIA-DA-BATIDA-JUIZ-UNICO | Dívida já possui dona | `app/core/contratos_estruturais.py:227` |
| 1540 | O56 | FECHAR | Suíte monta commit correto | `bin/pre-push.sh:41` |
| 1541 | O57 | ESPERA PALAVRA | Pos-push ainda carrega índice | `bin/pos_push.sh:31` |

**Nenhuma obra independente abre.** Os achados remanescentes de instrumento esperam a palavra do Ronald. `app/docs/CORTES.md:5156-5157`.

## 01/01 15:20 · sessao 0517d4c62b03 · AEJ-GERADOR · construtor · origem=Code

RESUMO: verde | proximo: sessão rodar a suíte | onde: app/api/views_core.py:402

Diff idêntico ao anexo, aplicado na cópia, sem commit. Nenhuma discordância com a troca. [nao verificado]

- **D-1.** Constantes com os valores originais em `app/api/views.py:25` e `app/api/views_core.py:16`.
- **D-2.** Chamada idêntica em `app/api/views.py:424` e `app/api/views_core.py:402`.
- **D-3.** Gravação, resposta, hora e ordem preservadas conforme `app/ponto/livro_marcacao.py:25-46`.

**Teto conferido** por `git diff --numstat HEAD~1`.

| Categoria | Entradas | Teto |
|---|---:|---:|
| Produto | 195 | 200 |
| Testes | 306 | 320 | [nao verificado]

Maior linha adicionada com 190 colunas (`app/ponto/tests/test_livro_da_marcacao.py:109`).

**RED existente:** `app/api/tests/test_contract_paridade_kernels.py:26`. Mutante descrito: restaurar os literais distintos dentro das duas funções, recriando a divergência. Execução pela sessão [nao verificado].

**Quem mais lê:** teste do livro (`app/ponto/tests/test_livro_da_marcacao.py:79-89`) e contagens destinadas ao vigia da manhã (`app/ponto/livro_marcacao.py:53-93`). Ligação ao vigia ainda [nao verificado].

LEI-AKITA: origem=app/api/views_core.py:402, testemunha=o pedido como chegou, RED=app/api/tests/test_contract_paridade_kernels.py:26, quem-mais-le=o vigia da manhã, juizes novos=0, padrao=Immutable event log + compensating event.

## 01/01 15:20 · sessao 9dcfabe47b24 · - · - · origem=Ronald (tmux)

- **V3-RETOMA — FATIA DE O280.** Absorção expressa em `app/docs/CORTES.md:3947`. Fatias 2–7 no ar, exclusivamente diagnósticas (`app/docs/BACKLOG.md:1785`). Fatias 8–10 em construção/guardadas, 11–12 aguardam palavra e troca exige `!` (`CORTES.md:5093-5099`). A HE reversa foi decidida em 31/10 às 15:48, 3 dias e −8,14 h na 09, destinados à Pauta DP (`RELATO-ARQUIVO.md:48142`).
- **E6-POR-DONO — FECHAR.** A medição por dono existe em `app/ponto/management/commands/e6_oraculo.py:395-459`, mas deixou de ser critério em 11/12 (`PROMPTS.md:3766`). A retirada física espera palavra (`CORTES.md:3750`). Consulta diagnóstica `manage.py e6_oraculo --mes 12 --ano 2026` e `--mes 1 --ano 2027`, sem `--csv`.
- **GATE10 — FATIA DE O280 / ESPERA PALAVRA para 8069.** Col79, 29/09, entrou 254 min depois do marco e saiu um minuto antes. Sistema 0, regra 255 min de desconto (`RELATO-ARQUIVO.md:51444-51456`). V2 mantém o gate (`motor_calculo_v2.py:2547-2572`) e V3 ainda declara T8 indeterminado (`calculador/pontualidade.py:74,149-157`). A 8069 desconta, então menos horas nessa rubrica significam maior pagamento (`RELATO-ARQUIVO.md:51548-51557`). As 4,25h são o achado estrutural confirmado de outubro. Produção atual [nao verificado].
- **O232 — JA FAZ.** Pouso 09/10 e complemento da ata 26/10 (`BACKLOG.md:1387,1919`). Caso 03/10 E18:55 S22 E23 S08:59 em 04/10, turno 784 min, saída sem furo nem órfã, HE conforme decisão do admin (`app/escala/tests/test_saida_valida_cross_meia_noite.py:5-13,72-90`). Rejulgamento de 18 células/13 pessoas em 27/10, zero dinheiro (`BACKLOG.md:1946`). Atualmente `cartorio.py:1393-1396` chama `escala/utils.py:2082-2104,2143-2229`.
- **O49 — JA FAZ pausa fixa; FATIA DE O280 duração residual.** O campo está em `escala/models.py:164`, lido por `motor_calculo_v2.py:2194-2255`. Em 13/08 E06:56 S13:15 S15:57, e 18/08 E06:52 S13:30 S15:50, trabalha 440 min, pausa 90, HE e intra zero (`test_intervalo_pre_assinalado_contrato.py:232-251`). Por duração não marcada, teste vigente caracteriza 07–19, 720 trabalhados e 60 intra, regra 660 e zero (`:293-300`, `LEIS.md:79,82`). B1 no ar em 21/12, 22/12 9 pessoas/56 dias, 2.267→813 min, 2 dias DP, restante do antigo calculador encaminhado à bateria V3 (`BACKLOG.md:2978`).
- **O60 — JA FAZ fontes; FATIA DE O280 saldo da troca.** Motor usa autoridade dos marcos `motor_calculo_v2.py:638-778`, previsto `:1461-1520`, piso `:2166-2192`, falta/abono `:3083-3086`. Col369 23/09 E07:01 S13 S13:59 E14:59, 419 min contra 0. Col840 13–19, 345 contra 720 (`test_e3_completa_o_marco_manda.py:6-16,125-143`). O flag mudou pelo aval de 21/12 (`CORTES.md:368,1104`, `PROMPTS.md:4175`). As pautas 07/08 canceladas e 09 com `!` de critério permanecem registradas (`BACKLOG.md:1561`, `LEIS.md:111`).

**Sondas por competência.** Comparar as duas versões de `DiaPago` por `(colaborador_id,data)` com filtro `ano=a,mes=m,tipo='dia',versao__in=['motor','oraculo']` e campos de horas reais (`app/ponto/models.py:323-348`), contar pares e IDs distintos. Só impacto, pela L-110. Sonda O60: comparar `minutos_previstos` da linha motor com `minutos_previstos_do_dia(d.colaborador,d.data)` (`escala/utils.py:2428-2478`). Sonda O49 duração: cruzar `horas_intra_indenizada__gt=0` com `CelulaDia.trabalha=True`, vínculo gerador com `intervalo_modo='duracao'`, `intervalo_indenizavel=False`, confirmar pelo juiz de turnos ausência de pausa batida. Sonda O232: turno fechado atravessando a meia-noite, última lâmpada apagada em `CelulaDia.ata` no dia do turno e hora da saída na lista `orfas` da célula seguinte (`escala/models.py:2077`, `cartorio.py:770-796`). O comando `diff_calculador --mes M --ano A --dia-e-pares-v3` expõe pela função real as causas da nova pontualidade e da pausa. Para 8069, agrupar causa T8 e confirmar cada caso pela L-084. Evitar `--periodos-do-fechamento` porque chama `lavrar_dias_pagos=True` (`diff_calculador.py:182`, `fechamento.py:755,1600-1616`). Todos os números de dezembro/janeiro dessas sondas [nao medido].

## 01/01 15:19 · sessao 6424a3ec79a2 · O280 · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 5 | proximo: construtor da junção e da receita | onde: CLAUDE.md:29 [nao verificado]

**a) Conferência do aval**

- (1) Verde. O corte autoriza a cura pela classe, a volta conjunta e o novo teto, preservando o motor que paga. As emendas são expressas. `x_1_aval.txt:5-7,11; app/docs/CORTES.md:5005,5095`.
- (2) Verde. Pode abrir descanso e reflexo sobre a árvore aprovada, com teto de 75 linhas de produto, 66 de teste e três voltas. Construção da 11 e da 12 continua fechada. `app/docs/CORTES.md:5005,5097; x_1_aval.txt:8`.
- (3) Verde pelo corte apresentado. Aval anterior do livro e contagem de recusas em produção [nao verificado]. `x_1_aval.txt:9,11`. [nao verificado]
- (4) Verde. A guarda proposta atende literalmente ao selo existente. A exceção para outra volta foi concedida. `bin/tests/test_rm_com_guarda.sh:64-72; app/docs/CORTES.md:5161; x_1_aval.txt:10-11`.

**b) Observação 1 — rito**

- Correto, incluindo os destinos independentes e a liberação dos comboios. Acrescentar a volta intermediária antes do verificador, LEI-AKITA no commit e a suíte verde da árvore que efetivamente pousará. `CLAUDE.md:63-69,150-155,175-178`. [nao verificado]
- A prova do dinheiro abrange 10/2026 a 01/2027, com mesmo banco, mesma hora e comparação campo a campo. Permanece a medida de desempenho. `app/docs/CORTES.md:3933`.
- Se B3 estiver armado, permanece sua porta própria de liberação. `.claude/skills/paradas-e-avais/SKILL.md:19-31`.

**c) Observação 2 — teto**

- **Sim.** As quatro linhas de produto e duas de teste da junção têm texto diferente dos dois pais. Consomem 4/14 e 2/30, deixando 10 e 28. O aval determina contagem desde as guardadas. `x_1_aval.txt:6; x_6_juncao.md:5-17; CLAUDE.md:29-30`. [nao verificado]
- A casa concede expressamente exceções para junção ou deslocamento de linhas quando deseja dispensá-los. `app/docs/CORTES.md:4741,4888,5054`. A regra geral da primeira coluna do `numstat` nesta cópia [nao verificado].

**d) Observação 3 — inventário**

Nas linhas abaixo, P = `app/ponto/calculador/pontualidade.py`, L = `lavratura_dia.py`, S = `ajustes_semanais.py`, N = `noturno.py`, H = `he_diaria.py`, no mesmo diretório. P, L, S e N seguem a numeração do anexo x_7.

Fatia 5:

- P:182, soma das magnitudes. Poeira e excesso de 0,5 s podem derrubar a tolerância. Passar pela conta.
- P:182, máximo por marca. Ambos podem ultrapassar o limite individual. Preservar a comparação individual, pois o aval mantém a distinção entre marca e total diário.
- P:169,195,202, teto. Ambas as sobras positivas aparecem como teto residual. Passar pela conta.
- P:189,196-199, pontas, total e rateio. Ambas podem deixar desconto residual. Limpar o total e preservar a proporção e o teto estrito da L-093. `app/docs/LEIS.md:113`.
- P:203-204, crédito. Ambas podem sobreviver na diferença final depois do abatimento. Conferir a sobra conjunta após o crédito.
- P:173,193, previsto e duração cadastrados. Valores de cadastro em minutos, sem soma flutuante das batidas. Dispensar.
- P:88,103-105,137,143, medidas de uma marca, par ou intervalo. Preservar as fronteiras temporais próprias.

Fatias 7 e 8, lugares próprios para a fila:

- N:85, indenizado diferente de zero. Ambas as sobras podem tornar a dobra mista indeterminada.
- N:35 e H:28, restante da pausa. Ambas podem prolongar o consumo de trechos.
- H:38,45,50,55, cotas. Poeira pode criar cota ou prolongar consumo. 0,5 s também pode provocar incompatibilidade e cota residual.
- H:107,110, previsto cadastral e envelope da grade. Dispensar a limpeza do previsto cadastral.
- H:130, diferença da ponta legal. Poeira abaixo de `1e-7` já some. 0,5 s acende dúvida.
- H:132, total contra tolerância. Ambas podem impedir o retorno sem HE.
- H:134-135, fora, devido e devolução. Ambas podem acender dúvida na intrajornada.
- H:127,129,137,143,145,152, excedente, pendência e degrau. Ambas podem produzir cota, divisão residual ou causa de decisão pendente.
- N:73,107 e H:104,132 acompanham diretamente a tolerância limpa da fatia 5, conforme o aval.
- N:24,111 e H:20,30,47, interseções e instantes. Preservar os limites físicos dos trechos.

Fatia 9:

- S:24, divisor do fator noturno. Dispensar. Precisa conservar a proporção matemática de qualquer trecho mensurado.
- S:61, presença de noturno na semana. Ambas podem acender dúvida PR000573. Passar pela conta do total pertinente.
- S:88-90, excedente. Poeira já some. 0,5 s ainda produz excedente. Passar pela conta.
- S:91,95-99, desconto do já pago e tolerado, consumo dos trechos. Poeira pequena já interrompe o consumo. 0,5 s pode gerar trecho residual. Passar pela conta, testando também a distribuição entre trechos.
- S:102,104, pendente e existência de trechos. Ambas podem acender causas se sobreviverem à alocação. Limpar o total pendente e impedir trechos residuais na origem.

Fatia 10:

- L:21-22, cobertura para atribuição. Ambas representam interseção positiva. Preservar a atribuição física do período.
- L:57,82, previsto e devido igual a zero. Dispensar, por serem valores da régua cadastral.
- L:60-61,84,103, saldo. Poeira já some. 0,5 s pode manter pendência administrativa ou descoberto indeterminado. Passar pela conta na origem.
- L:73, trabalho diferente de zero. Ambas podem gerar conflito e apagar falta decidida. Passar pela conta preservando `None`.
- L:87-89, disponível e abono. Poeira com crédito ainda escapa. 0,5 s pode publicar abono residual. Passar pela conta, inclusive na guarda de crédito zero.
- L:90-91, trabalho e extra. Poeira da extra já some. 0,5 s ainda pode aparecer como extra. Passar pela conta.
- L:94,97, sinal do resíduo e limite do tolerado. Ambas podem trocar o ramo. Passar pela conta na comparação do resíduo.
- L:94, pontas iguais a zero. Com `p.tolerada` verdadeira, já chegam zeradas pela P:183-189. Dispensar nova limpeza.
- L:98,107, tolerado. Poeira já some. 0,5 s pode publicar tolerado e sua causa. Passar pela conta.
- L:99-106, resto, descoberto e furo. Ambas já são protegidas pelo corte de um segundo. Substituir pela conta única.
- L:106,112, previsto e falta. Valores cadastrais e administrativos. Dispensar.
- `app/ponto/calculador/dia_e_pares.py:107-131` compara datas, instantes e classificações. `app/escala/services/escala_certa.py:32-51` e `app/ponto/services/esmeril_espelho.py:81-90` comparam cadastro e contagens inteiras.
- `app/ponto/calculador/cadastro.py:74-81` usa previsto cadastral em minutos. As versões alteradas pela 10 de `cadastro.py` e `escala_certa.py` [nao verificado].

**e) Observação 4 — menor encaminhamento**

Conta em P, com três linhas de produto. O arredondamento abaixo atua exclusivamente na comparação, preservando a diferença devolvida, como no critério de L:101.

```python
def sobra(total, limite=0):
    diferenca = total - limite
    return 0 if round(abs(diferenca)*60, 9) < 1 else diferenca
```

- P:182, aplicar à soma diária. P:169,195,202, aplicar ao teto. P:196-199, limpar o total preservando o rateio. P:203-204, limpar o saldo após crédito.
- S:7, importar. S:61, aplicar ao noturno pertinente. S:88, limpar excedente. S:95, limpar a sobra da alocação. S:102, limpar a condição de pendência. Retirar o corte antigo de S:14-15,89-90.
- L:8, importar. L:60-61, limpar saldo. L:73, limpar comparação do trabalho. L:88, limpar disponível. L:89, limpar condição do crédito. L:90-91, limpar trabalho e extra.
- L:94,97, comparar resíduo limpo. L:98, limpar tolerado na publicação. L:99-102, limpar resto calculado com a diferença original, evitando apagar duas frações antes da soma final.
- **Não cabe em 14.** Mesmo o subconjunto formado pela função (3), importações (2), tolerância (1), excedente e consumo semanal (2), saldo, disponível, extra, tolerado e resto (5) exige 13 linhas além das quatro da junção, totalizando pelo menos 17 nessa proposta. O mínimo de uma implementação alternativa [nao verificado]. Se não couber, guardar com AVISO conforme `x_1_aval.txt:7`.

**f) Observação 5 — turno aberto**

**Sim, pelo caminho da carga.** Às 05:30 a saída das 06:00 fica excluída, inclusive da última batida conhecida. `app/ponto/turnos.py:3154-3156; app/ponto/calculador/dia_e_pares.py:82-91`.

O turno aberto produz rubricas noturnas indeterminadas, que a semana exclui do subtotal conhecido. `noturno.py:51-72; ajustes_semanais.py:66-83`. A execução do teste específico [nao verificado]. [nao verificado]

Vale o corte temporal da 10, preservado na junção e coerente com o último aval. O teste que exigia marcas posteriores a `agora` precisa acompanhar essa decisão. `x_6_juncao.md:19; x_1_aval.txt:5`. [nao verificado]

## 01/01 15:18 · sessao 8cc4cf531d5b · - · - · origem=Ronald (tmux)

- **COL309-09 — LISTA AO DP/admin.** Espera quatro decisões lavradas. Em 30/10 às 14h, o cálculo mudaria 181,93→178,06 horas trabalhadas, DSR perdido 0→5 e saldo 0→−29,57, com zero linhas no TXT. Há guarda específica da competência 09. Estado das decisões hoje [nao verificado]. `app/docs/RELATO-ARQUIVO.md:48814`, `app/docs/PROMPTS.md:1679`, `app/ponto/services/fechamento.py:40`.
- **O210 — FECHAR entrada independente.** Absorvida pelo FOLHA-ESTRATIFICA em 18/12. Os registros de col417/931 divergiam em ambas as árvores em 27/10 às 17h. A competência 10 ficou expressamente fora da regravação de dezembro, paga manualmente. A saída é estratificação e lista ao DP conforme causa, sem construção própria. `app/docs/BACKLOG.md:1683`, `app/docs/RELATO-ARQUIVO.md:49391`, `app/docs/CORTES.md:1045`, `app/docs/CORTES.md:1528`.
- **O239 — FECHAR diagnóstico; LISTA AO DP se houver diferença.** Duas escritas históricas comprovadas, origem desconhecida. A guarda atual protege a 09. L-113 prevalece fora da guarda. Qualquer intervenção na 09 exige `!`. `app/docs/BACKLOG.md:1397`, `app/docs/LEIS.md:161`, `app/ponto/services/fechamento.py:1956`.
- **O39 (1) — ESPERA PALAVRA.** Botão e trilha básica existem, sem motivo obrigatório ou fotografias antes/depois. O corte de 27/12 os deixou expressamente registrados. Autoriza completar a porta de reabertura com motivo e trilha antes/depois? `app/templates/folha/_gestao_pessoa.html:59`, `app/ponto/views.py:1483`, `app/docs/CORTES.md:3084`, `app/docs/BACKLOG.md:1504`.
- **O39 (2) — JA FAZ aviso; LISTA AO DP.** K6 recusa antes do carimbo, apresenta motivo no cartão e preserva pergunta para DP. Reabrir uma linha não derruba guarda de competência, holerite ou tranca. `app/chamados/services/validacao.py:821`, `app/chamados/services/materializacao.py:915`, `app/templates/chamados/partials/_pergunta_card.html:49`, `app/ponto/services/fechamento.py:2080`.
- **O58 registro — JA FAZ. Hash — ESPERA PALAVRA após parecer jurídico.** Avulso, lote e rescisão gravam registro com período, autor e PDF recuperável; hash deliberadamente nulo. Histórico de 26/09: 1.709/1.720 PDFs sem hash. `app/relatorios/services.py:101`, `app/relatorios/views.py:1160`, `app/folha/views_rescisao.py:366`, `app/docs/PROMPTS.md:152`.

Sondas e referências completas encaminhadas ao agente principal.

## 01/01 15:18 · sessao 0795ac2177b9 · - · - · origem=Ronald (tmux)

- **1245 (i)** — LISTA AO DP. Em 17/12, a classe residual de folgas contabilizava 8 faltas em 4 pessoas. O emissor ainda consulta somente a faixa feriado. `app/docs/BACKLOG.md:1237`, `app/ponto/management/commands/detectar_ausencias.py:623-625`.
- **1245 (ii)** — JA FAZ quanto aos eventos e ao rebaixamento. Cron vigia desde 04/11, inclusive regeneração de frota, município, vínculo e reversão. O resíduo de 17/12 permanece sem classificação causal individual [nao verificado]. `app/ponto/portas/celula.py:628-660`, `app/config/crons.py:2234-2236`, `app/docs/BACKLOG.md:1245`.
- **1404 A/B** — JA FAZ. A releitura após emissão e o descarte contado da sobra continuam presentes. O teste de 23/09, julgado em 07/10 às 18:45, exige `cobrado` e descarte, respectivamente. `app/ponto/services/cartorio.py:1167-1171,1190-1232,1265-1270`, `app/ponto/tests/test_bateria_lavratura.py:1181-1211,1251-1278`.
- **1544** — FECHAR entrada sem prova de dano. Há 61 sítios históricos e nenhum censo de pessoas/dias [nao verificado]. O gatilho RAZAO-DA-SOBRA já pousou em 03/12. Juiz K6 cruza `app/core/juizes.py:346-354`. `app/docs/RELATO.md:18197,18966`, `app/docs/CORTES.md:1020`.
- **1157** — FECHAR como aviso já contado. O código ainda registra uma divergência prevista como ERROR, mas prevalece o marco cobrado. Em 17/11, 729 mensagens, 125 perguntas e zero HTTP 500. Classe duplicada fechada em 01/01. `app/chamados/services/materializacao.py:597-605`, `app/core/observ.py:73-83`, `app/docs/BACKLOG.md:1157,1029,1684,3437`.

Sondas, referências detalhadas e limitações encaminhadas ao agente principal. Uma leitura do cartório excedeu a janela pedida (169 linhas). Nenhum arquivo foi alterado.

## 01/01 15:18 · sessao c94f06cab251 · - · - · origem=Ronald (tmux)

- **O122:** JA FAZ. Barra, wizard, filtros, gaveta e PDF implementados. Etapas 3 e 4 no ar em 31/12, com 426 escalas, 204 utilizadas e 577 pessoas. Falta clique final. `app/escala/views.py:475-520`, `app/docs/BACKLOG.md:3040`.
- **O112:** JA FAZ. Atualiza os derivados após push. A vulnerabilidade do índice permanece, pertencente à O57. `bin/push.sh:8`, `bin/pos_push.sh:19-31`.
- **O107:** JA FAZ. Deriva horário e recusa saturação ou medida ausente. Saturação recente pertence à CRON-NAO-CABE-SOMBRA-155-MIN. `app/config/crons.py:276-313`, `app/docs/BACKLOG.md:894`.
- **O4:** itens 1, 5 e 6 implementados. Item 2 observa legado, mas publicação do contador no placar não localizada. Item 3 diverge do limite original de 30%, usando 40% e piso de 15 aparelhos. Item 4 tem replay, com janela de horário retirada em 06/12 e smoke específico registrado. `app/core/tests/test_acesso_nunca_em_lote.py:116-124`, `app/api/credencial.py:157-168`, `bin/vigia_logins.sh:28-60`, `bin/deploy.sh:127-130`, `app/api/tests/test_regressao_p0_relogio.py:51-95`, `app/ponto/services/deslogados.py:118-197`.

Consultas de população, medidas históricas e ressalvas enviadas ao agente principal. Impacto atual em produção [nao verificado].

## 01/01 15:17 · sessao 7254e16f9213 · - · - · origem=Ronald (tmux)

- **1048 — JA FAZ.** Predicado e leitores conferidos em `app/chamados/services/raiox.py:191–227`, `fio.py:714–717`. Autoridade distinta da porta do dia em `app/chamados/juizes.py:1940–1987`.
- **1120 — FECHAR.** Falta guarda de prefixo, porém as rotas atuais coincidem. Dano atual [nao verificado]. `app/core/tests/test_rota_pede_sessao.py:150–163,307–316`.
- **1210 — ESPERA PALAVRA.** B3 ainda limita a leitura à sessão atual. Recibo permanente protege outro portão. Caso medido em 14/12, `app/docs/RELATO.md:1299`. Código `bin/disjuntor.py:1450–1468,2493–2516`. Moratória `app/docs/CORTES.md:5157`.
- **1350 — ESPERA PALAVRA.** Glossário incompleto e card independente. Corte exige completar o arquivo existente na ordem original. `app/docs/CORTES.md:797`, `mensageria/nucleo/repertorio.py:106–108`.
- **1391 — FECHAR.** Ronald redefiniu expressamente o PRONTO, atingido em 10/10. `app/docs/RELATO-ARQUIVO.md:39789–39815`.
- **1407 — FECHAR.** Dieta realizada em 07/10, redução de 275.549 bytes e 62 selos verdes. `app/docs/BACKLOG.md:1407`, `app/docs/LEIS.md:33–40,137`.

Nenhuma dessas seis linhas recebeu a marca de destino ESMERIL. `app/docs/BACKLOG.md:1048,1120,1210,1350,1391,1407`. Cobertura adicional da obra [nao verificado].

## 01/01 15:17 · sessao 3185bb08977b · - · - · origem=Ronald (tmux)

- **O11 (1463) — JA FAZ.** Contadores derivados e tetos substituíram o ajuste manual. Cinco de oito fatias falharam em 24/09, 21:5x. Cruzamento com PIRAMIDE em `core/juizes.py`. `app/core/registro_baixa.py:141-161`, `app/ponto/tests/test_contract_juiz_feriado.py:96-110`. 
- **O12 (1464) — JA FAZ.** PDF lê feriado do espelho e mostra estrela. Folga trabalhada vem do fechamento, com leitor na tela. As chaves mortas desapareceram. Em 24/09, 19 de 196 turnos mudariam de classificação. `app/relatorios/pdf_espelho.py:256-259,455-459,575-576`, `app/relatorios/cartao_pela_celula.py:113`, `app/templates/ponto/espelho.html:51`.
- **O20 (1498) — JA FAZ.** Os dois contratos originais usam o filtro compartilhado. Ainda existem exceções declaradas de varreduras mistas. Dois falsos vermelhos em 24/09. `app/core/censo_fonte.py:37-67,110-148`, `app/core/tests/test_o20_contrato_julga_codigo.py:122-161,179-208`.
- **O23 (1501) — JA FAZ.** Filtros por usuário e ação, ordenação por instante e PK. O teste de outubro demonstrou que a causa real do flake era empate de instante. Histórico 24/09, 1,0 versus 1,5 turnos. Cruzamento com HAIKU em `app/core/intake_conversa.py:90-139`, `app/core/tests/test_haiku_contador_ordem.py:1-47`.

Impacto atual em produção [nao verificado]. As sondas de leitura e referências foram entregues ao coordenador. Nenhuma dessas quatro linhas exige construção ou nova autorização.

## 01/01 15:16 · sessao f4afe14ef037 · PILULA-UMA-MEDIDA · construtor · origem=Code

RESUMO: achado | proximo: sessão roda o selo e confere o teto de colunas | onde: app/colaboradores/tests/test_gaveta_da_ficha.py:71

Apliquei exatamente o anexo, sem divergências e sem commit. [nao verificado]

- **D-1.** Marca no painel, em `app/templates/colaboradores/partials/painel_colaborador.html:2`.
- **D-2.** Seleção pelas duas marcas, em `app/templates/core/_drawer_generico.html:39`.
- **D-3.** Título da ausência condicionado à marca, na linha 41. Título Colaborador definido pela URL na linha 21.

**Teto** (`git diff --numstat HEAD~1`)

| Categoria | Entradas | Limite |
|---|---:|---:|
| Produto | 120 | 120 |
| Testes | 130 | 130 | [nao verificado]

A troca tem máximo de 124 colunas. A peça inteira contém 19 linhas acima de 200 colunas, já presentes na BASE. A maior tem 239, em `app/colaboradores/tests/test_gaveta_da_ficha.py:71`.

**Leitores da marca**

- Moldura — `app/static/css/hasner-ponto.css:413`.
- Devolução do foco — `app/templates/core/_drawer_generico.html:107`.
- Teste da ficha — `app/colaboradores/tests/test_gaveta_da_ficha.py:23`.
- Teste da ausência — `app/ponto/tests/test_smoke_gaveta_ausencia.py:22`.

**RED e mutante:** restaurar `corpo.firstElementChild` na linha 39 deve provocar a reprovação do selo em `app/core/tests/test_selo_js_por_posicao.py:21`.

Execução dos testes pela sessão pendente [nao verificado]. Nenhum teste novo. [nao verificado]

## 01/01 15:15 · sessao 5fe32ed7f9dd · DESCARTADAS-SEM-LEITOR · construtor · origem=Code

RESUMO: verde | proximo: sessão rodar o contrato A16 | onde: app/chamados/services/vigia_fio.py:867

**Troca aplicada, idêntica ao anexo.** Nenhuma divergência. [nao verificado]

- D-1. Import movido para a primeira linha da função. `app/chamados/services/vigia_fio.py:867`.
- D-2. Contagem preservada integralmente. `app/chamados/services/vigia_fio.py:868-871`.

**Teto conferido** pelo `git diff --numstat HEAD~1`

| Categoria | Entram | Teto |
|---|---:|---:|
| Produto | 15 | 15 |
| Testes | 25 | 25 | [nao verificado]

Maior linha adicionada com 193 colunas. Diff sem commit. [nao verificado]

**Leitores**

- Contrato de direção — `app/core/tests/test_contract_direcao_a16.py:112`.
- Vigia — `app/chamados/management/commands/vigiar_fio_morto.py:208`.
- Carimbo — `bin/fio_estado.py:125`.
- Teste existente do atraso de 72 horas — `app/chamados/tests/test_batida_atrasada_no_vigia.py:18`.

**RED:** o mutante recoloca o import no topo, violando o contrato A16. Nenhum teste novo. Resultado da suíte [nao verificado]. [nao verificado]

## 01/01 14:27 · sessao 9998ecd1b7ae · ENTRADA-LOTE32-0101 · leitura · origem=Code

RESUMO: achado | proximo: nenhuma | onde: app/docs/BACKLOG.md:1045

O anexo transcrito contém as 14 linhas, mas nenhuma medição de produção das competências solicitadas. Os arquivos de logs e os metadados Git também não estavam disponíveis nesta cópia. [nao verificado]

## Regra comum e medição

- A dona dos achados D3 é **O261-E-CELULA-20-UM-DONO**, BACKLOG:1045. Dentro deste lote, 1158 concentra a cura da impressão. A 1095 já foi destinada à E2 em 01/01. `app/docs/ADR/0002-celula-e-o-dia.md:16-19`.
- A entrada exige impacto medido pela função real. Menos de dez pessoas, sem dinheiro exportado errado, resulta em lista ou aviso. `CLAUDE.md:264-278`.
- O horizonte é para frente, com backfill único no fim. Pauta DP para diferença exportada. Alterações de escala, vínculo, motor v2, gravado exportado ou migration exigem `!`. `app/docs/CORTES.md:869`, `app/docs/LEIS.md:127,147`, `CLAUDE.md:193-195`.
- **Base das sondas**, não executadas. Para cada empresa `e` e `(m,a)` em `[(12,2026),(1,2027)]`, `i,f=janela_fechamento(m,a,e)`. `C=CelulaDia.objects.filter(colaborador__empresa=e,data__range=(i,f),data__lt=timezone.localdate())`. `J=C.filter(julgada_em__isnull=False).exclude(veredito_via='admin')`. `P=PerguntaDisputa.objects.filter(colaborador__empresa=e,data_evento__range=(i,f))`. Contar pares distintos `(colaborador_id,data)` ou `(colaborador_id,data_evento)` e seus colaboradores distintos. `app/ponto/janelas.py:66`, `app/escala/models.py:1978-2085,2133`, `app/chamados/models.py:3038-3079`.
- Para provar dano e custo D3, comparar julgamento normal e forçado, ambos `apply_=False`, pela função `julgar_celula`, contando `julgadas`, `pulados` e divergência entre `cods` e `protestos`. A comparação de atas completas exige ensaio em sombra. `app/ponto/services/cartorio.py:1778-1782,2423-2542`.

## Impressão digital

**1158 — Trabalha e portas do DNA.** Ainda vivo parcialmente. Regeneração e reversão já acordam o juiz. `recalculo=False` continua sem julgamento imediato genérico. Caso de teste 20/10, 08h–18h, três batidas, trabalho convertido em folga: impressão igual, deveria mudar. Em 23/10 a classe de ordem da regeneração afetou 235 dias, 77 pessoas e 147 lavras antecipadas. Sonda `J.filter(regenerada_em__gt=F('julgada_em'))`, seguida da comparação real acima. Alcance atual [nao medido]. `app/ponto/portas/celula.py:402-407,560-580,1590-1621`, `app/ponto/tests/test_d3_impressao_cobre_insumos.py:172-178`, `app/ponto/tests/test_ordem_regen_julga_antes_do_dinheiro.py:4-24,108-116`.

**1159 — Vínculo.** Perder cobertura já muda o veto. Trocar escala mantendo cobertura ainda deixa a impressão igual. Fixture de 20/10, troca de 08h–18h para 14h–22h. O DNA passado continua soberano pela L-020. O lote 14 já fechou a lacuna de vigência sem dano medido. Sonda, para `x in J`, comparar `(x.dna or {}).get('tipo_escala_id')` com `vinculo_do_dia_carregado(x.colaborador_id,x.data).tipo_escala_id`, considerando apenas vínculo existente e verificando a trilha da alteração. A restauração sem geradora cruza O280 em `app/colaboradores/services/vinculo.py:1147-1160`. [nao medido]. `app/ponto/tests/test_d3_impressao_cobre_insumos.py:180-196`, `app/escala/alimentacao.py:309`, `app/docs/BACKLOG.md:1729,3597`.

**1160 — Feriado.** Continua fora da impressão. Inclusão e exclusão já regeneram futuras, mas o passado permanece descoberto. Fixture 20/10, inclusão de um feriado às 15h do relógio de teste de 23/10, hash igual quando deveria mudar. Sonda `J.filter(trabalha=True)` e, por dia, `x.data in feriados_do_colab(x.colaborador,x.data,x.data)` com a geradora vigente julgando `feriado_vira_folga(x.data)`. Conferir exclusões pela trilha de `Feriado`. [nao medido]. O corte FERIADOS-2027 de 31/12 autorizou apenas os nove nacionais, com os demais em lista. `app/core/signals.py:19-48`, `app/ponto/services/cadastro_futuro.py:70-91`, `app/ponto/tests/test_d3_impressao_cobre_insumos.py:206-214,344-350`, `app/docs/CORTES.md:4797`.

**1161 — CCT.** A dona específica é CADASTRO-DE-CCT-SEM-CARTORIO, BACKLOG:1854. Em 19/10, quatro convenções novas, três desativadas, empresa 2 com 396 colaboradores sob uma régua e 28 sob outra. A trilha de cadastro já existe no código atual. A invalidacão continua pendente. Fixture troca tolerância de 5 para 10 minutos e mantém o hash. Sonda `DiaPago.objects.filter(ano=a,mes=m,tipo='dia',versao='motor').exclude(versao_motor='')`, comparar `versao_motor` com `apurar_por_fatia(...).regua_por_dia[data]` pela alimentação real do fechamento. O carimbo cobre quatro atributos e não mede a tolerância. Cruza O280 em `app/ponto/calculador/pontualidade.py:148`. **Ronald, a troca de CCT em competência aberta deve invalidar a lavra anterior?** O corte decisório completo em CORTES [nao verificado]. `app/core/services/aplicacao_convencao.py:88-157`, `app/core/regua_cct.py:463-485`, `app/ponto/services/fechamento.py:1007-1019`, `app/docs/CORTES.md:4640`.

**1162 — Isenção.** Hash já corrigido pelo ISENTO-H10. Evento ainda vermelho. Fixture 20/10, flag alterada em 23/10 às 15h: zero chamadas imediatas, esperado pelo menos uma. Sonda `J.filter(Exists(LogAuditoria.objects.filter(modelo='Colaborador',acao='editar',objeto_id=OuterRef('colaborador_id'),valor_depois__has_key='isento_ponto',criado_em__gt=OuterRef('julgada_em'))))`. Conferir a ata atual e eventual dano. [nao medido]. `app/ponto/services/cartorio.py:581-582`, `app/chamados/signals.py:305-316`, `app/core/models.py:349-379`, `app/docs/ADR/0002-celula-e-o-dia.md:60-64`.

**1163 — Justificativa.** Evento existe, porém hash igual pode pular o dia. Fixture 20/10, marco das 13h: um marco faltante deveria passar a dispensado após aprovação. A porta avulsa em entregue já força julgamento. Sonda `J.filter(trabalha=True,ata__n_missing__gt=0).filter(Exists(Justificativa.objects.filter(colaborador_id=OuterRef('colaborador_id'),data_turno=OuterRef('data'),status='aprovada',batida_gerada__isnull=True,aprovada_em__gt=OuterRef('julgada_em'))))`. Conferir as demais consequências da aprovação antes de atribuir causa. [nao medido]. `app/ponto/models.py:140-184`, `app/ponto/services/cartorio.py:883-892,1668-1689`, `app/ponto/services/justificativa.py:344-355`, `app/ponto/tests/test_d3_impressao_cobre_insumos.py:248-256`.

**1164 — Batida da véspera.** RED ainda declarado. Em 19/10 às 23h, esperava-se uma chamada para 20/10. Hoje o juiz de pareamento já acrescenta dias atingidos, mas sobra a hipótese de D não estar nessa seleção. Sonda, para `x in J`, `Batida.objects.filter(colaborador_id=x.colaborador_id,timestamp__date=x.data-timedelta(days=1)).filter(Q(criado_em__gt=x.julgada_em)|Q(retratada_em__gt=x.julgada_em)).exists()`. Validar pelo juiz real. [nao medido]. `app/ponto/models.py:27-84`, `app/ponto/signals.py:129-139`, `app/ponto/turnos.py:3389-3437`, `app/ponto/tests/test_d3_impressao_cobre_insumos.py:309-316`.

**1165 — Edição humana.** Já faz desde O10-B, 06/11 às 13h20. Porta grava autor, motivo e DNA, e força lavra. Teste 03/11 19h–04/11 07h exige HE100=0 e folga trabalhada=0 após correção. Sonda de uso `C.filter(origem='editada',editada_em__isnull=False,editada_por__isnull=False)`. [nao medido]. Cruza livro dos toques em `app/ponto/views.py:3744-3781`. `app/ponto/portas/celula.py:695-726,799-835`, `app/escala/tests/test_d3_guarda_da_linha_celula.py:75,197`, `app/ponto/tests/test_o10b_editar_dia_troca.py:173-207`.

**Teto D3 proposto:** duas voltas para impressão e eventos, dentro da E2, condicionadas à medida. Zero voltas agora. CCT espera decisão. Nenhuma alteração de motor, cadastro, migration ou passado autorizado pela entrada. `CLAUDE.md:264-280`, `app/docs/BACKLOG.md:1045,1854`.

## Sobras das leituras finais

- **1074.** Os 37 sítios duvidosos eram parâmetros de origem incerta, nenhum com texto provado. Em 17/11 havia 78 datas garantidas e um caminho textual comprovado, já curado com `date.fromisoformat`. Não há consulta de banco que reconstrua esses argumentos Python. Sonda mínima é o censo estático dos 37, cujas listas estão indisponíveis. [nao medido]. Teto zero. `app/docs/RELATO-ARQUIVO.md:45070,45083`, `app/ponto/management/commands/censo_fase_12x36.py:413-420`.
- **1075.** Já faz e o selo já explica a juíza. Teste de 17/11 às 15h, plantões 07h–19h, vínculo inativo devolvido para a virada: um `NO_OP`, zero novos vínculos. Sonda `C.filter(escala_geradora__ativa=False,escala_geradora__data_inicio=F('data'))`, com `Exists(EscalaColaborador.objects.filter(colaborador_id=OuterRef('colaborador_id'),ativa=True))` e confirmação da proposta pelo censo sem `--curar`. [nao medido]. Teto zero. O corte autoriza somente Ronald a executar a cura da 11/2026. `app/escala/tests/test_cura_de_fase_virada_data.py:259-283`, `app/escala/alimentacao.py:295-305`, `app/docs/CORTES.md:965`.
- **1092.** Produto já correto, falta o caso sem célula. Em 19/10, marco 19h, o esperado para dia indefinido sem célula é zero retratações por essa causa. O dia indefinido entra na fila de âncora. Sonda `ChamadoColaborador.objects.filter(colaborador__empresa=e,modulo_origem__in=FURO_MODULES,status_local__in=OPEN)`, selecionar datas por `_cham_dts(ch)`, cruzar grade real `sem_ancora` com `not CelulaDia.objects.filter(colaborador_id=ch.colaborador_id,data=d).exists()`. [nao medido]. Corte ESMERIL de 29/12 soltou a leitura e reservou construção para nova palavra. **Ronald, acrescenta-se este caso ao ESMERIL em uma volta?** `app/ponto/management/commands/reconciliar_grade.py:138-148,281-282,360-388`, `app/ponto/tests/test_f1c4_3_reconciliar_grade_pergunta_ao_juiz.py:46-75`, `app/docs/CORTES.md:3751`.
- **1108.** Absorvida pela saída existente PAUTA-09-TERCEIRO-LADO, pousada em 18/12. Ensaio 01/11: oito dias da 09 passaram de folga a trabalho sob força, gravado intacto. Em 17/12, a sonda geral da Pauta encontrou 435 colaboradores com diferença e 29 com diferença de HE, −39,40h. São universos distintos. Para 12/01, consultar `FechamentoMensal.objects.filter(mes=m,ano=a,colaborador__empresa=e)`, comparar `valores_do_gravado(c,m,a)` com `recalcular_fechamento_mes(m,a,colaborador_ids=[c.pk],somente_leitura=True,calcular_devido=True).get(c.pk)`. Contar dias da classe GRADE por `C.filter(ata__tipo_dia='folga')` cruzado com grade atual `tipo_dia='trabalho'` e folga de calendário de vínculo diferente do vigente. [nao medido]. Teto zero. `app/ponto/services/cartorio.py:231-251`, `app/ponto/precedencia.py:254-272`, `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:97-145`, `app/docs/RELATO.md:15920,16525`.

## O261-E-F2

Pousos registrados em 01/11 e 05/11. Medida histórica de 01/11: 373 perguntas vivas carimbadas em 34.449, 461 autores sem carimbo e zero meio-estado no universo B de 444. São números da família, não dos defeitos restantes. `app/docs/RELATO-ARQUIVO.md:48112-48120,47875,55054`.

- **1384(2).** Curado. Uma irmã C6 viva, zero carimbo e uma recusa registrada no teste de 15/09. Sonda `P.filter(pk__in=LogAuditoria.objects.filter(modelo='PerguntaDisputa',acao='irma_viva_na_ausencia',valor_depois__motivo='c6').values('objeto_id'))`. [nao medido]. `app/chamados/services/materializacao.py:1277-1300`, `app/chamados/tests/test_o261e_f2_fila.py:241-258`.
- **1384(3).** Memória restaurada, PEP-REENTRADA pousada. Sobra a porta órfã sem trava explícita. MAPA-TRAVAS encerrou a entrada em 20/12, com DIFF 0/0 para f2,f3,f5,f6. Sonda de candidatos `P.filter(via_resolucao='sem_turno_aberto')`. Corrida histórica não é recuperável desse campo. [nao medido]. `app/chamados/models.py:3958-3973,5356`, `app/chamados/reconciliador.py:1979-2001,2089`, `app/docs/BACKLOG.md:2108,2242`.
- **1384(4).** Vivo. Exemplo sintético, corte injetado 31/12 23h59, gravação em 01/01 00h01: pode carimbar o segundo instante. Sonda `P.filter(via_resolucao__in=['fantasma','sem_turno_aberto'])` e `P.filter(via_resolucao__in=PerguntaDisputa.VIAS_DE_IDENTIDADE)`. O relógio original não está persistido. [nao medido]. Uma volta proposta na RELOGIO-INJETADO, BACKLOG:1229. A referência CORTES:369 hoje aponta outra obra, corte integral [nao verificado]. `app/chamados/models.py:3879,4002,4162`, `app/chamados/reconciliador.py:1470-1480`, `app/docs/PROMPTS.md:1624`.
- **1384(5),(8),(9).** Identidades já têm uma fonte. C6 antes e depois do carimbo avalia estados distintos, eliminá-lo perde o caso discriminante. Sonda de candidatos ao custo `P.filter(via_resolucao='sem_turno_aberto')`, sem medida de duplicação temporal. Comentário curado. Sem impacto demonstrado nem arquivo comum que exija alterar `app/core/juizes.py`. Teto zero. `app/chamados/models.py:3144,3809,3927`, `app/chamados/services/relavra_via.py:167`, `app/chamados/reconciliador.py:403-410`, `app/docs/RELATO-ARQUIVO.md:47888`.
- **1385(1),(2),(b),(c),(d).** Em 15/10 às 07h55, fixture com `respondida_em=None`. A prosa ainda chama de resposta por validar. I20 agora cobra PK fora da cicatriz, alcance cobre a causa e, restauração e autor têm selos. Sondas `P.filter(respondida_em__isnull=True).exclude(resposta_colab='').exclude(pk__in=_I20_CICATRIZ)` e `P.filter(materializada_em__isnull=True,materializada_por__isnull=False)`. Para alcance, `censo_alcance(agora=instante,competencia=(m,a))`, pares `(r[1],r[2])` de `alcance_dias` com `r[5]=='e'`. [nao medido]. Teto zero. `app/chamados/tests/test_o261e_f2_ramo_e_i20.py:143-157,196-198,266-293`, `app/chamados/tests/test_o261e_f2_porta_carimbo.py:347-389,545-556`, `app/chamados/services/vigia_fio.py:524,629-635,707`.

## Fecho

| BACKLOG | Item | Saída | Motivo | Arquivo:linha |
|---|---|---|---|---|
| 1158 | Trabalha/DNA | FATIA DE O261-E | Impressão incompleta, medir antes | cartorio.py:504-518 |
| 1159 | Vínculo | FATIA DE 1158 | Mesmo hash, preservar DNA congelado | test_d3_impressao_cobre_insumos.py:188 |
| 1160 | Feriado | FATIA DE 1158 | Futuro corrigido, passado descoberto | cadastro_futuro.py:70 |
| 1161 | CCT | ESPERA PALAVRA | Ronald decide invalidar ou avisar | app/docs/BACKLOG.md:1854 |
| 1162 | Hash | JA FAZ | ISENTO-H10 pousado | cartorio.py:581 |
| 1162 | Evento | FATIA DE 1158 | Falta acordar juiz | ponto/tests/test_d3_impressao_cobre_insumos.py:385 |
| 1163 | Justificativa | FATIA DE 1158 | Evento acorda, impressão pode pular | cartorio.py:1668 |
| 1164 | Véspera | FATIA DE 1158 | Seleção de dias pode omitir D | ponto/signals.py:129 |
| 1165 | Edição | JA FAZ | Porta O10-B disponível | ponto/portas/celula.py:695 |
| 1074 | F1 | FECHAR | Nenhum texto errado comprovado nos 37 | RELATO-ARQUIVO.md:45083 |
| 1075 | F2/R5 | JA FAZ | Selo explica autoridade da juíza | test_cura_de_fase_virada_data.py:259 |
| 1092 | F5 | ESPERA PALAVRA | Teste destinado ao ESMERIL | CORTES.md:3751 | [nao verificado]
| 1108 | Pauta | LISTA AO DP | Saída pago versus devido já disponível | pauta_pago_x_devido_exportada.py:97 |
| 1384 | 2 | JA FAZ | Recusa registrada | materializacao.py:1277 |
| 1384 | 3 memória | JA FAZ | Restauração após erro | chamados/models.py:3958 |
| 1384 | 3 trava | FECHAR | Sobra sem dano medido, mapa encerrado | BACKLOG.md:2242 |
| 1384 | 4 | FATIA DE RELOGIO-INJETADO | Instante não repassado | reconciliador.py:1480 |
| 1384 | 5 | JA FAZ | Lista de identidade unificada | chamados/models.py:3144 |
| 1384 | 8 | FECHAR | Passagens julgam estados distintos | reconciliador.py:403 |
| 1384 | 9 | JA FAZ | Comentário curado | RELATO-ARQUIVO.md:47888 |
| 1384 | 1, 6 DOSSIES, 7 | JA FAZ | Volta 4 entregue | RELATO-ARQUIVO.md:55052 |
| 1384 | 6 bin/ | FECHAR | Pouso específico [nao verificado] | BACKLOG.md:1384 | [nao verificado]
| 1385 | 1 | FECHAR | Rótulo impreciso de teste | test_o261e_f2_ramo_e_i20.py:12 | [nao verificado]
| 1385 | 2 | JA FAZ | PK fora da cicatriz testado | test_o261e_f2_ramo_e_i20.py:266 |
| 1385 | b | JA FAZ | Alcance da causa e selado | test_o261e_f2_ramo_e_i20.py:196 |
| 1385 | c | JA FAZ | Restauração selada | test_o261e_f2_porta_carimbo.py:545 |
| 1385 | d | JA FAZ | Autor protegido pelo selo AST | test_o261e_f2_porta_carimbo.py:377 |

**Nenhuma obra independente abre.** As fatias D3 ficam condicionadas à medição, a CCT e o teste do ESMERIL esperam palavra. Não cabe pedido de construtor agora. `CLAUDE.md:264-283`, `app/docs/BACKLOG.md:1045,1854`, `app/docs/CORTES.md:3751`.

_2979 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
