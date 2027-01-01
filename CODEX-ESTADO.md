# CODEX-ESTADO

> Ultima resposta processada: **01/01/2027 20:39** · publicado em **01/01/2027 20:39** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 01/01 20:39 · sessao 8b9650abb8b1 · O280 · verificador · origem=Code

RESUMO: bloqueia 5 | fila 7 | proximo: corrigir a composição das extras e a contagem dos repousos | onde: app/ponto/calculador/ajustes_semanais.py:141

## Bloqueios

1. **D-5 — Espera subestimada.** Semana antiga de 6x1, cinco dias previstos de 528 min e sábado de 60, limite 2.640. Segunda com 120 extras pendentes, sexta com decisão negativa e sábado pendente. Excedente semanal 180. Os últimos 60 esperam e os 120 anteriores são recusados. O motor responde `max(120,60)/6 = 20`. Autorizando as pendências, entram 120 diários mais 60 semanais, dando **30**. A sexta cumpriu exatamente o previsto. `ajustes_semanais.py:94-105,144,156`.
2. **D-5 — Espera noturna superestimada.** Cinco dias de 504 min, sexta prevista até 22h, saída às 23h pendente. A diária espera 60 min de relógio, a semanal espera 68,571 min legais. Reflexo pendente publicado de 11,429. Autorizando, a cota diária vale 60 e elimina todo o excedente semanal. Reflexo efetivo **10**. `he_diaria.py:120-152`, `noturno.py:77`, `ajustes_semanais.py:28-39,144`. [nao verificado]
3. **D-5 — Folga pendente apaga extra comum autorizada.** Cinco dias de 528 min, sábado de folga trabalhada com 120 pendentes. Excedente 240, sendo 120 autorizados na sexta e 120 pendentes no sábado. O motor publica base zero e espera 20. Deveria publicar base 120, reflexo 20 e espera zero. `ajustes_semanais.py:118-144`.
4. **D-4 — Folga mensal coincidente com feriado desaparece.** 6x1, domingo registrado em `FolgaDia`, feriado nesse domingo, seis dias trabalhados e base 120. Esperado 120/6 = **20**. O template sem folga semanal fixa responde `True`; o multiplicador fica zero. `ajustes_semanais.py:153-156`, `escala/models.py:1094-1108,1524-1536,1598-1606`.
5. **D-4 — Repouso anterior à admissão entra na conta.** Vínculo desde segunda, admissão quarta, folgas segunda e domingo, quatro dias trabalhados e base 120. Esperado 120/4 = **30**; publicado 120×2/4 = **60**. O comando filtra a admissão na lavratura, mas entrega o cadastro inteiro ao descanso. `diff_calculador.py:95,106,116`, `ajustes_semanais.py:153`, `escala/alimentacao.py:221-234`, `colaboradores/services/vinculo.py:75-98`.

## Contrato, decisão por decisão

- **D-1 — Cumpre.** Nove campos, uma resposta por semana, competência herdada. Teste repete a chamada com mapas invertidos. `ajustes_semanais.py:16,129,162-163`, `test_v3_ajustes_semanais.py:54-59`. [nao verificado]
- **D-2 — Cumpre.** Cadastro do domingo determina a fórmula. Sem cadastro, resultado nulo. Teste com `repousos=None`. `ajustes_semanais.py:137-146`, `test_v3_ajustes_semanais.py:216`. [nao verificado]
- **D-3 — Cumpre.** Caso de origem, terça com 120 extras, 120/6 = 20. `ajustes_semanais.py:149,156`, `test_v3_ajustes_semanais.py:203-204`.
- **D-4 — Bloqueios 4 e 5.** Gabaritos existentes corretos: 120×2/5 = 48; abono integral, 120×2/4 = 60. `test_v3_ajustes_semanais.py:205,211-212`.
- **D-5 — Bloqueios 1 a 3.** Gabarito simples correto: 60 diários + 120 semanais = 180; reflexo 30. `test_v3_ajustes_semanais.py:222`.
- **D-6 — Cumpre.** Falta na quinta, suspensão ou duas faltas: uma perda, base 120, reflexo zero. Atraso de seis minutos conserva. `ajustes_semanais.py:135-147`, `test_v3_ajustes_semanais.py:206-210`.
- **D-7 — Cumpre nos casos cobertos.** Sumiço e turno aberto conservam a base conhecida de 120, descanso e reflexo nulos. Falta decidida prevalece. `ajustes_semanais.py:145-148`, `test_v3_ajustes_semanais.py:210,214-216`.
- **D-8 — Cumpre para SDF e ciclo puro.** Ambos devolvem todos os valores nulos. Ciclo misto mantém a causa própria. `ajustes_semanais.py:19-24,132-134`, `test_v3_ajustes_semanais.py:146,229-230`.
- **D-9 — Cumpre nos gabaritos.** Horista: 2.400/6 = 400; (2.700−180)/6 = 420. Um repouso ou vínculo misto deixa o horista nulo. `ajustes_semanais.py:157-161`, `test_v3_ajustes_semanais.py:231-235`.
- **D-10 — Cumpre no caso vazio testado.** Trabalho zero, base zero, reflexo zero e descanso conservado. `ajustes_semanais.py:145-156`, `test_v3_ajustes_semanais.py:213`.
- **D-11 — Cumpre.** Uma linha nova de descanso por semana. Porta incluída no selo. `diff_calculador.py:114-117`, `test_s5b_porta_unica.py:68-91`.
- **D-12 — Parcial.** Comparações diretas em `if espera` e `max(0,...)` escapam de `sobra`. FAMILIA abaixo. `ajustes_semanais.py:119,141,144,156`.

## Demais conferências

- **Origem pela conta antiga:** 120/5×2 = 48. Com falta na quinta, zero em ambas as fórmulas. `motor_calculo_v2.py:3964-3989`, `ajustes_semanais.py:146-156`.
- **Espera isolada:** 120 diários pendentes, com todos os dias sem decisão, dão 20. Apenas 120 semanais pendentes também dão 20. Folga pendente isolada dá zero. `ajustes_semanais.py:104-105,118-144`, `test_v3_ajustes_semanais.py:223-226`.
- **Posição e combinação:** com todas as decisões pendentes, cinco dias de 528, extra comum 60, folga 120 e feriado 120, o resultado de papel é (420−240)/6 = 30, independentemente da posição. Com decisões diferentes, a posição altera indevidamente a composição, como nos bloqueios 1 e 3. `ajustes_semanais.py:98-105,138-144`.
- **Feriado pendente:** o silêncio com escala certa permite a dobra. Falha da consulta permite pendência. Escala incerta pode deixar a semana inteira em dúvida. `he_diaria.py:88-102`, `pausa_janela.py:59-67`, `intrajornada.py:76-91`.
- **Base:** cotas autorizadas de folga e feriado ficam fora. A indenização é retirada dos trechos disponíveis à extra semanal. Caso existente: 2.580 trabalhados, 60 indenizados, excedente semanal autorizado zero. `ajustes_semanais.py:31-39,118`, `test_v3_ajustes_semanais.py:131-134`.
- **Divisão antiga:** dia trabalhado e folga trabalhada entram no divisor. Feriado trabalhado: 150×2/5 = 60; feriado parado em dia previsto: 150×2/4 = 75. Domingo feriado que já era repouso permanece no multiplicador, salvo bloqueio 4. `ajustes_semanais.py:151-156`, `test_v3_ajustes_semanais.py:205,219-221`.
- **Virada:** mesma seleção e ordem das linhas diárias por leitura estática. Cadastros, faltas, abonos e justificativas já são carregados desde `lo`; teste de duas faltas anteriores à competência. `diff_calculador.py:85-105`, `pontualidade.py:22-68`, `lavratura_dia.py:45-47`, `test_v3_ajustes_semanais.py:209`. [nao verificado]
- **Troca da causa:** equivalente à versão anterior fornecida no patch. Ciclo puro, ciclo misto e SDF mantêm a precedência. `ajustes_semanais.py:19-24,59-62`.
- **Consulta e uso em produto:** tipo de escala já carregado, feriados passados em conjunto; teste exige zero consultas. Único chamador de produto localizado é o comando. `cadastro.py:21-22,82`, `escala/models.py:1690-1694`, `test_v3_lavratura_dia.py:30`, `diff_calculador.py:116`.
- **Teto:** anexo informa produto 64+8 = **72/75**, teste 64+2 = **66/66**. `x_7_construtor.md:9-14` (anexo). Numstat independente [nao verificado], pois a cópia está sem metadados Git. [nao verificado]

## FILA — 7

1. D-2: testar segunda com um repouso e domingo com dois. `test_v3_ajustes_semanais.py:47`.
2. D-1: testar várias semanas, ordem e competência devolvida. `test_v3_ajustes_semanais.py:59,199`.
3. D-11: o captador recompõe a lavratura. Entregar `{}` pelo comando escaparia dessa asserção. `test_v3_ajustes_semanais.py:52-55`.
4. Selo: chamada direta, importação com apelido e apelido de apelido são detectados. Atribuição anotada (`AnnAssign`) escapa da análise de aliases. `test_s5b_porta_unica.py:98-100,685-706`.
5. D-8: semana parcialmente SDF fica nula, mas recebe causa de parcela fixa sem identificar a mistura. `ajustes_semanais.py:24,132-134`.
6. D-10: acrescentar férias integrais, afastamento e semana inteiramente anterior à admissão. O teste atual usa apenas folgas. `test_v3_ajustes_semanais.py:44,213`. [nao verificado]

**FAMILIA**
7. Restos inferiores a um segundo nas comparações de espera e base. `ajustes_semanais.py:119,141,144`; `pontualidade.py:73`.

O placar fornecido registra os 22 mutantes derrubados. `x_5_placar.txt:4-25` (anexo). Execução independente dos testes e reprodução dos contracasos [nao verificado]. [nao verificado]

## 01/01 20:38 · sessao 160653022a69 · - · - · origem=Ronald (tmux)

**FIO e E4B** — anexo deslocado em uma linha na cópia (`app/docs/BACKLOG.md:2634-2647`).

- **2635 — JA FAZ parcialmente.** E4a preserva projeção e grava decisões atomicamente. E4d consta no ar em 29/11, porém a leitura ainda sintetiza legado. `app/chamados/models.py:5058-5093,5330-5369`, `app/docs/BACKLOG.md:850`. Sonda de divergência real em `models.py:5123-5154`.
- **2639 — FECHAR entrada.** A03 sem DP próprio permanece exceção, mas reabertura gera nova conversa, nota e auditoria. `models.py:2661-2694`, `acoes_disputa.py:353-397`.
- **2641 — FECHAR entrada.** A06 ainda carimba identidade sem decisão obrigatória, preservando a canônica. `fio.py:2204-2220`, `models.py:3975-4008`.
- **2642 — FECHAR entrada.** A17 pendência técnica tem escritor e aviso ao admin. `materializacao.py:1599-1604`, `templates/chamados/partials/modal_fio.html:232-236`.
- **2643 — FECHAR entrada.** A18 recusa técnica guarda motivo e ocorrência no fio. `materializacao.py:1959-2006`.
- **2644 — FECHAR entrada, medir prioritariamente.** A20 pode conservar conferência de par antigo. O carimbo não nulo libera plantio, inclusive se o par mudar. `materializacao.py:189-193,2220`, `validacao.py:1180-1196`. LU-08 exige conferência do par específico (`CORTES.md:906`). Caso de produção atual [nao verificado].
- **2646 — ESPERA !.** E4B 18–19 aguardam DIFF e apply no fim do programa (`BACKLOG.md:2645`, `CORTES.md:869`, `LEIS.md:147`). Sombra novembro 253→1, outubro 132→0. Pouso 12/11 08:46. `backfill_fio_morto_e4b.py:426-462`. [nao verificado]
- **2648 — LISTA AO DP/admin.** Comp10 1 pessoa/1 dia em 19/12 (`BACKLOG.md:2647`). Pauta ancorada em p, exportação de qualquer q ou limbo acionam coleta (`disputa_emissao.py:2141-2174,2330-2333`, `fecho_runtime.py:119-141`). Complemento ainda lê data civil crua (`backfill_fio_morto_e4b.py:241-286`). Selo AST já corrigido, inclusive mutante de chamado diferente (`test_selo_reconciliar_le_o_retorno.py:92-100,146-155`). Comentário antigo permanece (`test_e4b_c12_uma_entrada.py:9`), chamador atual `cartorio.py:1147`.

Cortes: E4-EXPAND-CONTRACT de 09/11 consta em `PROMPTS.md:2034`, não localizado nominalmente em CORTES. Espera E4d, que pousou. Exceções persistem até fato próprio, sem exigência textual de nova palavra. `CORTES.md:877,1094`, `CLAUDE.md:255-283` sustentam a saída simples na ausência de dano medido. [nao verificado]

Sondas exatas e campos conferidos foram encaminhados ao agente principal. Nenhuma medida nova de produção foi executada.

## 01/01 20:37 · sessao 1df34139fc02 · - · - · origem=Ronald (tmux)

- 2698 JA FAZ. Arquivada em 18/12. A porta lê o dia publicado pelo juiz tanto na comparação com DiaPago quanto na classificação de HE. Medida de pessoas e dias [nao medido]. app/docs/BACKLOG.md:2697, app/folha/porta_export.py:101-125,321-356.
- 2703 ESPERA PALAVRA. A grade possui portão, dependência e destrava, mas falta a coluna específica. Registro de 15/11 diz sem construir. Autoriza construir a classificação cruza espinha? app/docs/BACKLOG.md:2702, bin/placar_grade.py:33-48,443-457.
- 2706 D04 ainda erra. Contadores de equipe leem a projeção e contam uma pergunta validada duas vezes como uma atividade. Sem ocorrência medida, FECHAR entrada até sonda. app/chamados/services/painel.py:289-314, app/chamados/services/verbos.py:252-283.
- 2706 D05 parcialmente pousado. Fases e aguarda_admin conservados. Campo aditivo explicitamente identificável de exigibilidade ausente. Cruza ESMERIL-V2 em app/api/views.py:2522-2537. app/chamados/services/tarefa_do_dia.py:513-540.
- 2707 JA FAZ para sinais registrados e decisões humanas. A recusa pré-registro permanece e já tem dona DIA-CHAO-S148-APP. ESPERA PALAVRA pelo corte AEJ que proíbe tocar a batida e exige aval novo de construção. app/ponto/registro_batida.py:220-229, app/config/crons.py:682, app/docs/BACKLOG.md:1961, app/docs/CORTES.md:4961-4969.

## 01/01 20:37 · sessao 6ffbe074d571 · - · - · origem=Ronald (tmux)

- **2722 PROGRAMA — FECHAR.** Absorvido em 18/12. Fases P0–P4 registradas, retomada mediante palavra expressa. Pergunta: “Autoriza lançar PROGRAMA-ATESTADOS-O30?” app/docs/BACKLOG.md:2721, app/docs/PROMPTS.md:2890, app/docs/RELATO-ARQUIVO.md:61014.
- **2723 F3 — aberta, parcialmente pousada.** LOTE-MINIMA já tem CSV, ZIP, prévia, empresa, competência e documentos faltantes. PDF, busca universal, colaborador e tipo seguem ausentes. Campos `atestado_*` inexistem no modelo atual. Tela aguarda AUSENCIAS-UI, dados novos exigem `!`. app/docs/BACKLOG.md:2479,2722, app/relatorios/views.py:350, app/ponto/models.py:670, app/docs/CORTES.md:4180.
- **Borda comprovada — LISTA AO DP.** Afastamento iniciado 20/12 às 08h, sem fim, aparece zero vezes na competência 01/2027, deveria aparecer uma vez. Na comp11, lavra 26/11, 11 registros e um documento ficaram fora do lote. Pessoas e dias [nao medido]. app/ponto/services/atestados_lote.py:57, app/ponto/turnos.py:3027, app/docs/RELATO-ARQUIVO.md:56092.
- **HEIC — parcialmente resolvido.** Detecta conteúdo e permite abrir/baixar, conversão não comprovada. Quatro casos até 13/11. app/ponto/services/ausencia.py:893, app/templates/ponto/partials/painel_ausencia.html:112, app/docs/BACKLOG.md:3555.
- **D — ESPERA PALAVRA.** Anexo órfão após rollback externo. Registro de 01/01 08:27 manda esperar. “Autoriza acrescentar o produtor de órfãos ao retencao_disco?” app/docs/BACKLOG.md:2723, app/docs/PROMPTS.md:3103.
- **Alcance — FATIA DE ESCOPO-POR-BASE.** Cruzamento de `app/ponto/views.py`, direito e alcance, já contemplado em corte de ESMERIL. app/docs/CORTES.md:3796,3799,3982.
- **2725 LOST-UPDATE — JA FAZ.** Pousou 14/12 23:17. Releitura sob trava, campos explícitos e rejeição prevalecente. Descrição de cancelamento/rejeição composta depois da trava. app/docs/BACKLOG.md:2724, app/ponto/services/ausencia.py:131,796,1159,1263,2033. Testes com dois retratos, 120/960 minutos e preservação de anexo em app/ponto/tests/test_lost_update_ausencia.py:140–211.

## 01/01 20:37 · sessao 3cef769b035b · - · - · origem=Ronald (tmux)

### Folha e telas

As referências do anexo estão deslocadas em uma linha frente ao BACKLOG desta cópia.

| Anexo | Saída | Motivo | Referência atual |
|---|---|---|---|
| 2671 | FECHAR | Encerrada pelas donas, resíduos encaminhados ao DP | BACKLOG.md:2670 |
| 2684 | FECHAR | Texto técnico persiste, zero recortes afetados | BACKLOG.md:2683 |
| 2685 | FECHAR | Omissão no instrumento, sem dano de produto provado | BACKLOG.md:2684 |
| 2686 | FATIA DE ESMERIL-7-ACHADOS | Órfão confirmado, limpeza obrigatória pela L-111 | BACKLOG.md:1943 |
| 2689 | FECHAR | Erro latente, zero divergência de janela medida | BACKLOG.md:2688 |
| 2690 | FECHAR | Erro latente, zero empresa sem foto medida | BACKLOG.md:2689 |
| 2691 | FECHAR | Erro latente, zero pessoas e preferências afetadas | BACKLOG.md:3595 |

**2671.** Encerrada em 18/12, 17 resíduos enviados ao DP (13 da 10 e 4 da 12), causas anteriores cauda 133, feriado 8 e L-097 11. Corte CORTES.md:1045 veda reabrir FOLHA-ONLINE ou tocar gravado exportado. RELATO.md:16676-16679 fecha pelos anexos, sem instrumento histórico novo. Sonda atual compara `FechamentoMensal.objects.filter(mes=m,ano=a)` com `recalcular_fechamento_mes(m,a,somente_leitura=True,calcular_devido=True,retornar_objeto=True,agora=agora)` por `colaborador_id` e `CAMPOS` em ponto/management/commands/aplicar_09_corte_b.py:71-78. Dias financeiros exatos da diferença mensal [nao verificado]. A porta de leitura está em ponto/services/fechamento.py:654-704 e 1390-1396. Os modelos estão em ponto/models.py:286-493. Teto zero. Toque futuro em exportada exige `!`.

**2684.** Texto ainda em templates/folha/_retrato_lista.html:17-20. Exemplo hipotético, 01/01 às 08h, um recorte sem retrato exibe comando de terminal quando deveria orientar o admin [nao verificado]. Nova Folha mostra “Sem retrato” (templates/folha/_gestao_colunas.html:19). Em 17/12, 0/8 recortes. CORTES.md:4329 exclui esta tela antiga da RETRATO-POR-EVENTO. Teto zero.

**2685.** `projecoes()` omite `acao` (chamados/management/commands/diff_e3_sombra.py:46-68). C17 sequer possui essa chave (chamados/juizes.py:1983-1986), C19 a publica (chamados/services/tarefa_do_dia.py:1238-1259). Sonda sob o `somente_leitura` e `tranca_em_lote` do próprio comando, linhas 101-123, conta pares `(c.pk,d)` para os quais `porta_da_tarefa(tarefa_do_dia(c,d,agora))` possui `acao`; a omissão no instrumento não comprova erro no produto. [nao medido]. Teto zero.

**2686.** Ainda existe em folha/retrato_folha.py:1747-1755. Chamadores somente em folha/tests/test_frescor_do_retrato.py:124-156 e referências de selo em chamados/tests/test_e3_r3_c15_sem_banco.py:112,205. Zero chamador de produção, nenhum dia/pessoa atingido pelo código. L-111 (LEIS.md:139) determina remoção da função e dos testes pertinentes, no marco da família, que já tem dona (BACKLOG.md:1943). Teto sugerido uma volta, sem `!`, sem sobreposição comprovada com os arquivos guardados indicados.

**2689–2691.** Mesmo recorte usado pelo Fechamento antigo e pela nova Folha (folha/views_gestao.py:259-264,323-342). Os exemplos são hipotéticos [nao verificado]:

- 21/12/2026 08h, corte 21 e corte 25: primeira empresa está em 01/2027, segunda em 12/2026. Tela escolhe 01/2027 para ambas (folha/views_retrato.py:189-192, ponto/janelas.py:22-76, LEIS.md:125). 4 empresas, zero diferença em 365 dias em 17/12.
- 01/01/2027 08h, uma entre duas empresas sem foto: aviso zero quando deveria avisar uma falta. A autoridade fornece `nunca lavrado`, mas o recorte filtra somente retratos existentes (folha/retrato_folha.py:1688-1727, folha/views_retrato.py:225-228). Zero empresa sem foto em 17/12.
- 01/01/2027 08h, uma empresa fora do seletor acessada pela PK: aceita uma empresa e grava preferência, quando o seletor permitiria zero (folha/views_retrato.py:162-177, colaboradores/queries.py:83-92). Em 17/12 foram três empresas ocultas, zero preferências e retratos. BACKLOG.md:3595 registra 31/12 12:43 zero pessoas e preferências, sem obra.

Sondas das quatro telas, por `(m,a)` em `((12,2026),(1,2027))`, usam `V=list(empresas_visiveis())`, `J=janela_fechamento(m,a,e)` e `U=universo_da_competencia(m,a,e.pk)`. Contagem de pessoas/pares pelos campos reais:

- `CelulaDia.objects.filter(colaborador__in=U,data__in=ds).values_list('colaborador_id','data').distinct()`, sendo `ds` a janela inteira para empresa sem `RetratoFolha.objects.filter(empresa=e,mes=m,ano=a).exists()` ou apenas `d` onde `janela_atual(d,e)!=janela_atual(d,V[0])`.
- Empresa oculta: `E=Empresa.objects.exclude(pk__in=empresas_visiveis().values('pk'))`, `PreferenciaUI.objects.filter(dados__retrato_folha_empresa__in=[str(e.pk) for e in E])`, `RetratoFolha.objects.filter(empresa__in=E,mes=m,ano=a)`. Contar pessoas e pares pelas chaves `colab` e `datas` de `linhas_do_retrato(r)`; datas ausentes ficam desconhecidas.

Modelos verificados: colaboradores/models.py:40-47,198-216, escala/models.py:1978-1982, folha/models.py:389-474. As sondas medem universo potencial afetado, cliques históricos [nao verificado]. Nenhuma construção proposta para as telas, teto zero. Corte POS-REDEFINICAO registrado em RELATO-ARQUIVO.md:45654, texto nominal em CORTES.md [nao verificado].

## 01/01 20:37 · sessao a3ccd3f63ac9 · - · - · origem=Ronald (tmux)

- **2708 — JA FAZ.** Guarda somente pai de disputa persistido, pela origem e destino, quando existe resposta sem veredito. A regularização depende da disputa aberta, não do pai. `app/chamados/models.py:696-773`, `app/ponto/supra_juiz.py:754-789`, `app/chamados/services/regularizacao_ext.py:118-125`, `app/docs/CORTES.md:879-880`.
- **2709 — FECHAR.** Face SQL reproduz o trim do juiz, inclusive brancos Unicode. `app/chamados/juizes.py:1754-1826`, `app/chamados/models.py:4289-4296`, `app/chamados/tests/test_e3_forma_sql_do_juiz.py:89-148`.
- **2710 — FECHAR.** L-129 prevalece. O fio publicado pela tarefa prioriza resposta devida pelo colaborador. R2 registrada fechada em 24/12. `app/docs/LEIS.md:151`, `app/chamados/services/tarefa_do_dia.py:848-872`, `app/folha/fora_da_folha.py:75-95`, `app/docs/BACKLOG.md:780`.
- **2711 — FECHAR.** A1–A3 absorvidos e medidos historicamente, R3 pousada em 16/11. B corrigido, C concluído como censo, novas obras dependem de corte. `app/docs/RELATO-ARQUIVO.md:46338`, `app/docs/BACKLOG.md:789`, `app/docs/BACKLOG.md:2912-2913`.

Sondas exatas e medidas históricas já encaminhadas ao agente principal. Quantidades de dezembro e janeiro [nao medido]. Teto zero voltas para os quatro registros.

## 01/01 20:36 · sessao 4c6a50207b32 · - · - · origem=Ronald (tmux)

- **2651 → BACKLOG:2650 — ESPERA PALAVRA.** Disputa sem pergunta ainda pode nascer, embora a emissão agora seja atômica. A invariante I7 cobre apenas pai ausente ou cancelado. O corte de 14/11 estacionou a obra após 25 voltas, incorporando-a à Raiz F1/F2. Autoriza a F1 após conferir a matriz e o RED? `app/chamados/services/disputa_emissao.py:719-779`, `app/chamados/juizes.py:2915`, `app/chamados/management/commands/auditar_invariantes_chamados.py:814`, `app/docs/CORTES.md:921-923,978-979,983`.

- **2656 → BACKLOG:2655 — JA FAZ.** A obra principal fechou em 30/11. Validação das duas metades ocorre atomicamente, com teste do caso col960 em 25/09, E18:30, pausa S01:00/E02:00, S06:30. Estoque exportado segue lista e cortes próprios. `app/docs/BACKLOG.md:2823`, `app/chamados/services/materializacao.py:140-265`, `app/chamados/services/validacao.py:663-709`, `app/chamados/tests/test_bug_par_projetado.py:251-281`, `app/docs/CORTES.md:929,939,1232`.

- **2659 → BACKLOG:2658 — FATIA DE RAIZ-DA-DISPUTA.** Três derivadores permanecem. A confirmação da batida deve aparecer inclusive com perguntas pendentes. Cruza livro dos toques e ESMERIL-V2 em `app/api/views.py:768-830,1362,1693,2570`; `app/api/views_core.py:751-814`; juiz da apresentação `app/chamados/services/pergunta_no_app.py:119`. Registro sem construtor em 15/11, `app/docs/PROMPTS.md:2378-2381`. Histórico exato do JSON emitido [nao verificado].

- **2664 → BACKLOG:2663 — MEDIR antes de obra; LISTA AO DP para passivo.** Com célula, o plantio já preserva a resposta e recusa marco oposto. Sem célula, ainda troca pela hora do marco. Teste legado de 01/06/2026 declara E02:00 e grava E03:00. Lei prospectiva determina conservar a declaração válida. `app/chamados/services/materializacao.py:759-772`, `app/chamados/tests/test_s139.py:31-66`, `app/docs/PROMPTS.md:2175`. Passivo comp.11 fechado em `app/docs/BACKLOG.md:2664`, corte `app/docs/CORTES.md:1012`. Dezembro/janeiro [nao medido]. Sondas, campos dos modelos e recortes por competência encaminhados ao coordenador.

## 01/01 20:36 · sessao 25e8d9cae501 · ENTRADA-LOTE63B-0101 · leitura · origem=Code

RESUMO: achado | proximo: [nao verificado] | onde: [nao verificado]

Análise inconclusiva. Não consegui abrir os arquivos da cópia. Sem a leitura das funções reais, os modelos e os cortes vigentes, não há base para determinar as saídas nem formular consultas exatas de produção.

## 01/01 20:34 · sessao ea61116e4bb2 · ENTRADA-LOTE63-0101 · leitura · origem=Code

RESUMO: achado | proximo: nenhuma confirmada | onde: BACKLOG.md:2741

A análise de entrada permanece pendente. O anexo registra PERGUNTA-DUPLICATA-1110 como fechada em 12/12 e F4-PAR-PELA-CELULA como absorvida em 18/12. [BACKLOG.md:2741, BACKLOG.md:2734]

A vigência desses registros no código, as consultas de produção e os cruzamentos com obras vivas estão [nao verificado].

## 01/01 20:32 · sessao 04611691756d · O280 · construtor · origem=Code

RESUMO: achado | proximo: Code conferir os RED e os mutantes adicionais | onde: app/ponto/calculador/ajustes_semanais.py:119

**O280 — troca x_4 aplicada integralmente.** Os quatro hashes resultantes coincidem com os destinos do anexo. BASE confirmada em `31d15ffa114f84235bd050e89ce1f7c9eb7b171d`.

### Teto

| Arquivo | Linhas acrescentadas |
|---|---:|
| `app/ponto/calculador/ajustes_semanais.py` | 64 |
| `app/ponto/management/commands/diff_calculador.py` | 8 |
| `app/ponto/tests/test_v3_ajustes_semanais.py` | 64 |
| `app/ponto/tests/test_s5b_porta_unica.py` | 2 |

**Produto 72/75. Teste 66/66.** Contagem por `git diff --numstat HEAD`. Os quatro arquivos passaram pela análise sintática e pelo `git diff --check HEAD`. [nao verificado]

### Conferência das decisões

| Decisão | Resultado da leitura | Fonte |
|---|---|---|
| D-1 | Resposta por semana, na ordem recebida, com os nove campos e competência herdada. | `ajustes_semanais.py:16,124,129,162` |
| D-2 | Regime extraído do cadastro do domingo, sem data fixa. | `ajustes_semanais.py:137,140` |
| D-3 | Um sexto. Caso de origem 120/6 = 20. | `ajustes_semanais.py:149,156` |
| D-4 | Divisor por dias trabalhados, multiplicador por repousos. Há ressalva sobre feriado e grade. | `ajustes_semanais.py:151-156` |
| D-5 | HE50 e HE100 das cotas, exclusão da dobra e folga, composição semanal e pendência separada. Há ressalva sobre a dedução por totais. | `ajustes_semanais.py:116-144` |
| D-6 | Uma perda semanal, inclusive diante de outra falta ou dúvida. Reflexo zero. | `ajustes_semanais.py:135-148` |
| D-7 | Dúvida preservada com causa e base conhecida. A falta decidida tem precedência. | `ajustes_semanais.py:135-147` |
| D-8 | SDF e ciclos excluídos. Ciclo misto identificado, com ressalva sobre SDF misto. | `ajustes_semanais.py:19-24,132-134` |
| D-9 | Horista identificado pela autoridade existente. Conta de um sexto e causa para regime antigo ou vínculo misto. | `ajustes_semanais.py:157-161` |
| D-10 | Semana vazia conservada, reflexo zero, nos casos cobertos pelo ensaio. | `test_v3_ajustes_semanais.py:213` |
| D-11 | Lavratura ampliada, publicação diária restrita à competência e publicação semanal acrescentada. Selo atualizado. | `diff_calculador.py:102-117`, `test_s5b_porta_unica.py:68,98` |
| D-12 | Cumprimento parcial. Há comparações de minutos com zero sem `sobra`. | `ajustes_semanais.py:119,141,144,151,156` |

### Ressalvas à troca ensaiada

- **D-12.** `if espera` e os dois `max(0, ...)` passam ao largo de `sobra`. A regra expressa exige sua aplicação nessas comparações. `app/ponto/calculador/ajustes_semanais.py:119,141,144`.
- **D-4.** A identificação do feriado em dia obrigatório consulta o desenho do template. Uma folga mensal de 6x1 coincidente com feriado pode ser excluída indevidamente dos repousos, pois o template sem folga semanal cadastrada responde `True`. `app/ponto/calculador/ajustes_semanais.py:153`, `app/escala/models.py:1096-1108`.
- **D-5.** A dedução da pendência e da rubrica própria ocorre por totais. Falta provar a combinação de HE diária pendente e HE semanal autorizada em trechos distintos. `app/ponto/calculador/ajustes_semanais.py:141-144`.
- **D-8.** Semana parcialmente SDF recebe a causa `SDF: parcela fixa`. A mistura deveria ser identificada expressamente. `app/ponto/calculador/ajustes_semanais.py:24`.

Mantive essas linhas conforme o anexo, por determinação de reproduzir exatamente x_4.

### RED-CERTO

Os três testes novos têm, respectivamente, 16, 10 e 9 linhas. Na BASE, o comando não chama a porta nova. O motivo esperado do vermelho é a asserção `o comando não responde o descanso da semana`, em `app/ponto/tests/test_v3_ajustes_semanais.py:59`. Execução local [nao verificado].

| RED | Mutante proposto |
|---|---|
| `test_RED_descanso_falta_e_abono`, linha 201 | Substituir a atribuição de `descanso` na linha 146 do motor por `descanso = None if duvida else 'conservado'`. A falta e a suspensão deixam de produzir perda. |
| `test_RED_reflexo_base_e_pendencia`, linha 217 | Trocar `q.origem not in ('folga','feriado')` por `q.origem != 'folga'`, na linha 118 do motor. F12 passa de base 150 para 450 e de reflexo 60 para 180. |
| `test_RED_fora_da_semana_e_horista`, linha 227 | Trocar `/6` por `/5` na linha 159 do motor. O horista de 2.400 minutos recebe 480 em lugar de 400. |

O selo da porta também cobra a chamada nova dentro de `_dia_e_pares_v3`. `app/ponto/tests/test_s5b_porta_unica.py:68-85`.

O ensaio fornecido em x_5 registra 14, 49 e 224 testes verdes e 22 mutantes derrubados. A correspondência individual dos mutantes k1–k22 com suas alterações está [nao verificado]. [nao verificado]

### Lacunas de cobertura e defeitos a plantar

| Lacuna | Trecho literal → troca |
|---|---|
| Cadastro variável dentro da semana | `cs[-1].parametros` → `cs[0].parametros`. Todos os dias do teste recebem o mesmo número de repousos. `ajustes_semanais.py:137`, `test_v3_ajustes_semanais.py:47`. | [nao verificado]
| Transmissão da lavratura real | `descanso_e_reflexo(semanas,cadastro,noturno,lavrados)` → `descanso_e_reflexo(semanas,cadastro,noturno,{})`. O teste recompõe o terceiro mapa dentro do captador. `diff_calculador.py:116`, `test_v3_ajustes_semanais.py:52-54`. | [nao verificado]
| Competência devolvida | `Descanso(*s[:3],descanso` → `Descanso(*s[:2],(12,1999),descanso`. A asserção verifica somente os campos posteriores à competência. `ajustes_semanais.py:162`, `test_v3_ajustes_semanais.py:199`. |
| Ordem de várias semanas | `return tuple(resposta)` → `return tuple(reversed(resposta))`, na função nova. O captador exige exatamente uma semana. `ajustes_semanais.py:163`, `test_v3_ajustes_semanais.py:59`. |
| Restos inferiores a um segundo | `if sobra(v) else 0` → `if v else 0`. Falta caso fracionário específico do reflexo. `ajustes_semanais.py:156`. |

Sobrevivência desses mutantes [nao verificado].

### Fechamento

- `except` novos = **0**.
- Fallback de fonte cadastral ou consulta novo = **0**. Existe a ressalva aritmética `len(trabalhados) or 1` e normalizações `or 0`. `app/ponto/calculador/ajustes_semanais.py:118,141,144,155`.
- Repetição, inversão da ordem dos mapas e ausência de consultas são cobradas em `app/ponto/tests/test_v3_ajustes_semanais.py:54-58` e `app/ponto/tests/test_v3_lavratura_dia.py:30`.
- As duas pendências reservadas à fatia 11 permanecem na base. `app/ponto/calculador/ajustes_semanais.py:89-108`, `app/ponto/calculador/lavratura_dia.py:88`.

Diff entregue na cópia, sem commit. Suíte, banco e aprovação final [nao verificado]. [nao verificado]

**PERGUNTAS DE LEI: 0.**

## 01/01 20:28 · sessao 24896e332c8d · PILULA-UMA-MEDIDA · verificador · origem=Code

RESUMO: bloqueia 3 | fila 3 | proximo: corrigir cor e retorno do foco | onde: app/templates/core/_drawer_generico.html:108

**Bloqueios**

1. O Espelho de Ponto ainda mostra o crachá da falta em laranja fixo, embora o juiz entregue `cor_dia`. A regra continua descumprida nessa tela. `app/templates/ponto/espelho.html:206`, `app/ponto/services/espelho.py:336`.
2. A grade também muda a cor de atrasos e saídas antecipadas quando classificados como desconto integral. A regra exigia preservar as demais ausências. `app/colaboradores/services/calendario.py:939`, `app/ponto/catalogo/ausencias.py:90`, `app/folha/export.py:144`.
3. Fechar diretamente a gaveta do posto pelo X, após usar um controle interno, perde o foco. O fechamento só devolve foco quando encontra painel de colaborador ou ausência. `app/templates/core/_drawer_generico.html:108`, `:218`.
   - Na Gestão de campo, gravar e abrir a ficha também pode perder a origem: a atualização substitui os elementos da lista enquanto a ficha está aberta. `app/templates/core/partials/_supervisores_script.html:279`, `:730`.

**Conferências**

- O chip da grade aparece no calendário, na ficha, no diagnóstico e no relatório de furos. Todos recebem `cor_dia`. `app/colaboradores/services/calendario.py:997`, `app/colaboradores/services/drawer.py:142`, `app/relatorios/furos.py:184`, `app/templates/colaboradores/partials/painel_colaborador.html:177`.
- A borda hexadecimal com `66` é válida para toda cor da tabela do juiz. Para cor vazia, há fallback laranja. O teste cria falta aguardando, mas só confere a descontada e o atestado. `app/ponto/services/dia_decidido.py:46`, `app/colaboradores/tests/test_chip_ausencia_duas_linhas.py:224`.
- Abrir pelo nome ou cidade, abrir a ficha e fechar por Esc, inclusive após gravação, está provado. `app/colaboradores/tests/test_gaveta_da_ficha.py:91`, `:94`, `:98`, `x_5_placar.txt:1`.
- Trocar de posto passando a linha atualiza a origem com `preventScroll`. Rolagem efetiva e fechamento pelo fundo no navegador [nao verificado]. `app/templates/colaboradores/partials/_gaveta_posto_script.html:31`.
- `refazerTabela` preserva o botão, atualiza o nome e substitui o selo. Células sem botão seguem pela atualização comum. `app/templates/colaboradores/partials/_gaveta_posto_script.html:269`, `:275`.
- As dez correções de apóstrofo conferem. A mensagem chega como texto legível ao diálogo. Nenhum outro nome, razão social ou título cru foi encontrado na varredura. Cobertura universal [nao verificado]. `app/templates/core/_dialogo.html:190`, `app/colaboradores/tests/test_gaveta_da_ficha.py:114`.
- As conferências antigas foram preservadas no patch. Nenhuma alteração de consulta ou gravação encontrada no produto. Medição em produção [nao verificado]. `x_1_peca.patch:1`, `app/templates/colaboradores/partials/_gaveta_posto_script.html:165`.
- **Prova:** 1.420 testes verdes e os 11 defeitos plantados detectados. `x_5_placar.txt:1-18`. [nao verificado]
- **Teto:** produto 23/25, teste 35/100, conforme numstat informado pelo construtor. Reexecução independente do numstat [nao verificado]. `x_7_construtor.md:29-32`. [nao verificado]

**Fila**

1. Contraste sobre branco: vermelho 4,83:1, laranja aberto 3,56:1, cinza 2,56:1. Conferir legibilidade das cores mais claras. `app/ponto/services/dia_decidido.py:46`.
2. Nome visível atualizado, mas atributos usados na busca e ordenação podem conservar o nome antigo. Limitação anterior à cura. `app/static/js/hasner-table.js:194`, `:238`.
3. Linha de 247 caracteres, ressalva do construtor fora do teto de linhas solicitado. `app/templates/colaboradores/editar.html:263`.

## 01/01 20:26 · sessao 25635dd98c26 · O280 · verificador · origem=Code

RESUMO: verde | familia 2 | fila 6 | proximo: registrar a família e abrir 9b e 11a | onde: app/ponto/calculador/lavratura_dia.py:99

**Os oito pontos da triagem**

1. Fechou. 6,999999 ÷ 7 = 0,999999857 s, abaixo de 1 s. Com 7 s, resulta 1 s. `pontualidade.py:73; test_v3_ajustes_semanais.py:65–68`.
2. Fechou. As duas pontas de 0,6 s somam 1,2 s e são conservadas. O resíduo é zero exato. `lavratura_dia.py:90–103; test_v3_lavratura_dia.py:146–149`.
3. Fechou. Duas noites de 0,6 s somam 1,2 s, acionando PR000573 e deixando a semana indeterminada. `ajustes_semanais.py:60–62,84–86; test_v3_ajustes_semanais.py:63–64`.
4. Fechou. Crédito de 0,5 s com trabalho indeterminado resulta em abono zero. `lavratura_dia.py:87; test_v3_lavratura_dia.py:160–161`.
5. Fechou. O excedente de 9/7 s é distribuído em 8/7 + 1/7 s. `ajustes_semanais.py:92–96; test_v3_ajustes_semanais.py:69–74`.
6. Fechou pela conta. Tolerado de 0,6 s e resto de 0,6 s permanecem escritos. `lavratura_dia.py:92–99; test_v3_lavratura_dia.py:156–159`.
7. Fechou. Trabalho de 0,6 s fica abaixo do limiar de conflito, mantendo a falta de 60 min. `lavratura_dia.py:72; test_v3_lavratura_dia.py:162–164`.
8. Fechou. Trabalho de 0,6 s resulta em extra zero. `lavratura_dia.py:88; test_v3_lavratura_dia.py:165`.

**Origem, precisão e partes**

- Origem de 13/01. Trabalho = 479,97999999999996 min. Subtraindo as duas pontas de 0,01 min, sobra 3,8653e-14 min, agora convertido em zero. Furo falso, nenhuma frase de identidade. O teste cobra zero exato. `lavratura_dia.py:90–104; test_v3_lavratura_dia.py:145–149`.
- O mínimo de um milionésimo resolve a origem. A hora reduzida pode produzir informação de 1/7 de microssegundo legal. Existência de resíduo diário verdadeiro abaixo do mínimo ou poeira acima dele em produção [nao verificado]. `noturno.py:77; lavratura_dia.py:90`.
- O primeiro teste alterado está certo. A jornada de 08:00:00,6 até 17:00:00,9, com pausa de uma hora, entrega 480,005 min. O teto do atraso é zero. `pontualidade.py:198–205; test_v3_lavratura_dia.py:152–153`. [nao verificado]
- O segundo reproduz a conta de 1,2 s, mas usa carga artificial de 480,01 min. O cadastro verdadeiro calcula previsto em minutos inteiros. A grade original com segundos ainda merece teste pela porta real. `escala/utils.py:2473–2516; cadastro.py:74–81; test_v3_lavratura_dia.py:156–159`.
- A limpeza conjunta apaga menos de um segundo em valor absoluto. Pode conservar poeira em outra parcela, conforme a família 2 abaixo. `lavratura_dia.py:96–100`.

**FAMILIA**

- **1. Trecho fisicamente vazio.** Semana 04–10/01/2027, CLT, carga 2.520 min, janela desativada. Segunda a quarta, batidas 08:00, 12:00, 13:00, 17:24. Quinta e sexta, grade 12:36–22:00, pausa 16–17. `x_6_leitura_anterior.md:19–24`.
- Quinta, HE recusada: 12:35:59.000001, 16:06, 17:06, 22:00:00.000001. Sexta, autorizada: 12:36:01, 16:06, 17:06, 22:00:01. Após distribuir 8/7 s, sobram 1/7 de microssegundo. O motor escreve trecho de duração física zero. A regra exige conservar o total sem trecho vazio. `ajustes_semanais.py:92–96`.
- **2. Abono com poeira.** 13/01/2027, CLT, grade 08–17, pausa 12–13, janela desativada, HE recusada. Batidas 08:01:00.600000, 12:07, 13:06, 16:59:59.400000. Declaração aprovada de 08:00 a 08:01, crédito de 1 min.
- Pela aritmética conferida, trabalho = 479,97999999999996 min, atraso líquido e antecipada de 0,6 s cada. O disponível resulta em 3,8644e-14 min de abono, preservado pela soma das parcelas. A regra pede abono zero. `pontualidade.py:190–205; lavratura_dia.py:86–99`. Execução integral do caso [nao verificado].
- A sonda chama as funções originais pelo comando de comparação e verifica tanto trechos positivos de duração zero quanto abono positivo abaixo de 1 s. `x_9_script_da_sonda.txt:79–112,180–240; diff_calculador.py:102–119`.
- Foram examinados 51.433 dias, 13.364 semanas e 194 trechos, com 1.028 pessoas completas por competência e zero ocorrências ou erros. As duas famílias podem seguir para a fila pelo critério do aval. `x_8_sonda_da_familia.txt:1–3; x_4_aval.txt:6–7`.

**Demais conferências**

- Laço finito. Com trechos válidos e fator positivo, cada consumo é positivo e limitado pela falta restante. A duração física pode zerar, conforme família 1. `ajustes_semanais.py:23–30,91–96`.
- Sete casas conferidas também sobre 12.480 min. Para ±0,999999 s e ±1 s, a comparação produz respectivamente 0, 0, +1 e −1. `pontualidade.py:73; test_v3_lavratura_dia.py:130–131`.
- Comparei todas as trocas de produto do x_2. Nenhuma mudança numérica fora da família identificada. Comparação integral em execução [nao verificado]. `lavratura_dia.py:72–104; ajustes_semanais.py:60,87–96`.
- Causa completa do turno aberto restaurada. Nenhuma conferência antiga retirada no x_2. `test_v3_ajustes_semanais.py:171–172; x_2_so_a_volta.patch`.

**Defeitos e teto**

- As duas curas passaram, com 18 e 273 testes. Os 25 defeitos plantados falharam. `x_5_placar.txt:1–27`. [nao verificado]
- x1/x2/x4/x5/x12 atingem os testes de fronteira e precisão. x7 atinge o saldo com poeira; x10, a pendência de 0,5 s; x13/x14, as dúvidas de extra e almoço. `x_5_placar.txt:3–12; test_v3_lavratura_dia.py:63–65,82–94; test_v3_ajustes_semanais.py:143`. [nao verificado]
- y1–y12 e z1–z3 têm testemunhas compatíveis com as respectivas alterações. Código dos mutantes e asserções individuais que falharam [nao verificado]. `x_5_placar.txt:13–27`.
- x3 agora cai pelo teste certo. 4 × 504 + 505 + 1/7 − 2.520 = 8/7 min, em um único trecho. `test_v3_ajustes_semanais.py:75–77`. [nao verificado]
- y8 agora cai pelo teste certo. 479,99 − 480,01 = −1,2 s, composto por tolerado de −0,6 s e resto de −0,6 s. Sem frase de identidade. `test_v3_lavratura_dia.py:154–155; lavratura_dia.py:101`. [nao verificado]
- Teto conferido por contagem das adições do x_2, 16/20 de produto e 43/45 de teste. Os cinco hashes dos arquivos coincidem. Nenhuma alteração proibida identificada no patch. `x_7_construtor.md:24–29; x_4_aval.txt:14–15`. [nao verificado]
- Fila total de seis pontos, os quatro anteriores mais as duas famílias. Hash do commit completo, igualdade do dinheiro e leitura final [nao verificado]. `x_6_leitura_anterior.md; x_4_aval.txt:7,16`. [nao verificado]

## 01/01 20:24 · sessao c7c67e402e41 · QUARENTENA-VENCIDA · verificador · origem=Code

RESUMO: verde | fila 4 | proximo: integrar a cura | onde: app/colaboradores/views.py:570

1. **Lista correta.** A âncora de pessoa usa igualdade e a de dia usa prefixo com dois-pontos. `1:` não casa com `11:`. Só entram pautas sem pai. `app/pautas/services.py:492-496`

2. **Permissão preservada.** Abrem a ficha usuários ativos autenticados com `ver_cadastro` e superusuários ativos. `app/colaboradores/views.py:558-570`, `app/colaboradores/mixins.py:348-362`

   Esses usuários passam a ler texto, departamentos, data e estado da pauta. A restrição ao destinatário governa a marcação de lida e feita. Sigilo obrigatório do texto [nao verificado]. `app/templates/colaboradores/detalhe.html:81-84`, `app/pautas/services.py:245-284`

3. **Tela.** Escape padrão do Django, texto limitado a 180 caracteres, até 20 pautas e rolagem vertical com altura máxima de 160px. `app/templates/colaboradores/detalhe.html:79-86`, `app/pautas/services.py:492-496`

4. **Import.** Sem retorno circular nos imports examinados. `app/colaboradores/views.py:32`, `app/pautas/services.py:23-32`, `app/pautas/models.py:22-25`, `app/colaboradores/mixins.py:7-13`

5. **Relógio e testes.** O congelamento da classe alcança `setUpTestData`, que monta as datas relativas. As verificações de A4, A8, donos, contador e lavra permanecem. `app/ponto/tests/test_esmeril_espelho.py:20-69`

   A quarentena ficou vazia e o runner conserva a suíte quando não há entradas. `app/core/testes_em_quarentena.txt:1-5`, `app/core/runner_quarentena.py:115-123`

   As três curas passaram e os três defeitos plantados foram derrubados. `x_5_placar.txt:1-6`

6. **Teto respeitado pelo patch.** Produto 2/3, testes 5/15. `x_7_construtor.md:12` [nao verificado]

**Fila**

- Cobrir pauta própria de pessoa e dia alheio com IDs `1` e `11`. `app/pautas/tests/test_pauta_do_dia.py:47-57`
- Conferir visualmente vinte pautas longas. [nao verificado]
- Confirmar o numstat diretamente no Git, indisponível na cópia. [nao verificado]
- Certificar a suíte completa além dos lotes apresentados. [nao verificado] [nao verificado]

## 01/01 20:23 · sessao 5d67d69f68e6 · PILULA-UMA-MEDIDA · construtor · origem=Code

RESUMO: achado | proximo: Code conferir teto de colunas, REDs e mutantes | onde: app/templates/colaboradores/editar.html:263

**Troca aplicada integralmente.** Os nove hashes de destino coincidem com `x_1_troca.patch`. [nao verificado]

Concordo com a cura funcional. Há uma ressalva contratual em `app/templates/colaboradores/editar.html:263`, que passa de 238 para 247 caracteres. Preservei o anexo literalmente.

### Decisões

- **T-1:** chip lê `cor_dia`, preservando o roxo do atestado. `app/templates/colaboradores/partials/_calendario_grade.html:110`.
- **T-2:** foco no nome do posto com `preventScroll`. `app/templates/colaboradores/partials/_gaveta_posto_script.html:31`.
- **T-3:** preservação do botão durante a atualização da tabela. Mesmo arquivo, linhas 269–275.
- **T-4:** dez ocorrências corrigidas com `escapejs`. `editar.html:234,256,263,288`, `gestao_usuarios.html:65,73`, `painel_colaborador.html:25`, `_fech_linha.html:3,63` e `flip_fila.html:17`.

A varredura estática de `templates/` encontrou **zero confirmações restantes com nome cru interpolado em string JavaScript**. Nomes em atributos HTML `data-confirmar` são lidos como texto (`app/templates/core/_dialogo.html:271–276`).

### RED-CERTO

| RED | Mutante a plantar |
|---|---|
| `test_chip_ausencia_duas_linhas.py:222` | Restaurar a cor laranja fixa. |
| `test_gaveta_da_ficha.py:94` | Retirar a chamada de foco anterior à abertura. |
| `test_gaveta_da_ficha.py:98` | Restaurar a substituição integral da célula. |
| `test_gaveta_da_ficha.py:103` | Retirar individualmente cada `escapejs` introduzido. |

### Teto

| Categoria | Entram | Limite |
|---|---:|---:|
| Produto | 23 | 25 |
| Teste | 35 | 100 | [nao verificado]

Contagem conferida por `git diff --numstat HEAD`. `git diff --check HEAD` sem apontamentos.

REDs, mutantes, suíte e comportamento no navegador: [nao verificado]. A execução cabe à sessão. Diff entregue sem commit. [nao verificado]

**PERGUNTAS DE LEI: 0**

## 01/01 20:23 · sessao adf3a2e90c4a · AEJ-GERADOR · verificador · origem=Code

RESUMO: bloqueia 1 | fila 9 | proximo: acerto do relógio das decisões e nova prova | onde: app/ponto/services/aviso_da_batida.py:67

**BLOQUEIO — A demora do livro ainda pode mudar a resposta.**

- Produtor real: botão de bater ponto do navegador V2, que envia diretamente à API. `app/templates/ponto/bater_ponto_v2.html:389-399`.
- Pessoa com licença-maternidade aprovada a partir de 02/01 bate em 01/01 às 23:55. Sem o livro, recebe resposta antes da meia-noite. Com os 11 minutos de demora usados na prova, chega às 00:06 e recebe o aviso da licença do dia seguinte, mesmo com a hora da batida compensada. `app/ponto/services/aviso_da_batida.py:55-89`, `app/api/views_core.py:811-822`, `app/api/views.py:828-839`.
- A prova com demora compara somente tipo e timestamp. A comparação integral das respostas ocorre com demora zero. Reprodução da virada [nao verificado]. `app/ponto/tests/test_livro_da_marcacao.py:242-250`.

**Conferências**

1. Os quatro bloqueios anteriores perderam suas causas. Saíram passe, reconhecimento da primeira confirmação, relógio monotônico e DELETE do passe. `app/ponto/livro_marcacao.py:25-48`, `x_2_so_a_volta.patch:1`.
2. O formulário grava antes da triagem. Confirmações simultâneas ou com hora idêntica ficam com hora vazia, fora das duas restrições de unicidade. `app/ponto/views.py:265-285`, `app/ponto/models.py:132-136`.
3. Origem, duas abas, confirmação tardia, hora repetida e saída confirmada passaram. `app/ponto/tests/test_livro_da_marcacao.py:206-223`, `x_5_placar.txt:1`.
4. GPS, foto e nome do arquivo da foto continuam nas chaves antigas da sessão. `app/ponto/views.py:343-352`, `app/ponto/services/triagem_batida.py:509-529`.
5. A duração é medida depois da saída do `atomic`, inclusive após falha tratada. A compensação chega às três portas. Dentro de transação externa, mede a saída do savepoint. `app/ponto/livro_marcacao.py:28-40`, `app/api/views.py:530`, `app/api/views_core.py:508`, `app/ponto/services/triagem_batida.py:645`.
6. Nas APIs, recusas, corpo malfeito, repetição, reenvio e falha do INSERT passaram nos casos executados. `app/ponto/tests/test_livro_da_marcacao.py:98-184,252-271`, `x_5_placar.txt:1`.
7. A conferência anterior de `_sse_pendente` permanece. A classificação da função nova também preservou a comparação do censo. `app/ponto/tests/test_dia_batida_c1.py:107-115`, `app/core/tests/test_medida_turno_do_par.py:421,648`.
8. A tabela guarda identificadores numéricos, tipo, canal, porta e horas. A imutabilidade passou para UPDATE, DELETE e TRUNCATE. `app/ponto/models.py:120-138`, `app/ponto/tests/test_livro_da_marcacao.py:273-301`, `x_5_placar.txt:1`.
9. Sete baterias verdes, com uma omissão declarada, e os 37 defeitos plantados apanhados. `x_5_placar.txt:1-44`.
10. **Teto dentro: 199/240 produto e 370/370 teste**, incluindo a migration. O diff fornecido respeita o Proibido estrutural. Numstat direto indisponível nesta cópia sem `.git`. `x_7_construtor.md:16-21`, `x_4_aval.txt:16-17`. [nao verificado]

**Fila**

1. Contagem informativa: pedido às 18:50 e confirmação às 18:51 ficam ambos explicados pela mesma batida. Confirmação tardia funciona conforme a prova. `app/ponto/livro_marcacao.py:72-86`, `app/ponto/tests/test_livro_da_marcacao.py:328-348`.
2. Janela de cinco minutos: toque às 10:00 sem hora do aparelho, livro demora 11 minutos, batida criada às 10:11 com timestamp compensado. O vigia acusa falta indevida. `app/ponto/models.py:84`, `app/ponto/livro_marcacao.py:71-77`.
3. POST comum com hora de aparelho repetida pode perder linha pela unicidade. Os formulários atuais examinados enviam sem esse campo. Outro produtor [nao verificado]. `app/templates/ponto/triagem/apto.html:86-103`, `app/ponto/livro_marcacao.py:33-39`.
4. Página antiga diante de novo primeiro acesso e recuperação offline ficam na parte 3. `x_4_aval.txt:10`, `app/ponto/views.py:265-267`.
5. Sessões persistidas de versão anterior e limpeza de passes antigos [nao verificado].
6. Rollback da transação externa desfaz o INSERT. Produtor normal que envolva a requisição inteira nessa transação [nao verificado]. `app/ponto/livro_marcacao.py:38-39`.
7. Privacidade: o contexto explícito do erro contém somente o identificador. A hora crua aceita texto arbitrário e o log inclui a exceção original. Presença efetiva de dado pessoal [nao verificado]. `app/ponto/livro_marcacao.py:29-35`, `app/core/observ.py:73-83`.
8. Três consultas passaram na prova. Medição dos 20 ms em 95% das confirmações [nao verificado]. `app/ponto/tests/test_livro_da_marcacao.py:303-315`, `x_4_aval.txt:11`.
9. Ligação das contagens ao vigia permanece destinada à subida seguinte. Carimbo em produção [nao verificado]. `x_4_aval.txt:7`.

## 01/01 20:22 · sessao c0c74172a120 · GESTAO-HE-FORMA · verificador · origem=Code

RESUMO: verde | fila 2 | proximo: encaminhar para leitura final | onde: app/ponto/services/gestao_he.py:400

**1. Botão global e recortes**

- Sem recorte ou com busca, anuncia todos os dias pendentes e somente as pessoas com pendências. `app/ponto/services/gestao_he.py:400-404`
- Praça, posto, dono válido e pessoa individual ocultam o botão global, inclusive quando combinados. `app/ponto/services/gestao_he.py:400`
- Estado `sem_decisao` preserva o botão quando há pendências. `autorizado` e `nao` zeram o contador e ocultam o botão. `app/ponto/services/gestao_he.py:371-383`
- Acima do limite corresponde a `dono=admin`, que oculta o botão. `app/ponto/services/gestao_he.py:36,373,400`
- Botão e confirmação usam os mesmos números. `app/templates/ponto/gestao_he.html:83,347`

**2. Universo do gesto**

- GET e POST leem o mesmo retrato, passam o mesmo limite e aplicam a mesma busca. A ciência usa `so_acima=False`, abrangendo ambos os donos. `app/ponto/views.py:601-604,967-968`
- A contagem e a seleção dos itens usam os mesmos dias julgados e o estado da decisão vigente. `app/ponto/services/gestao_he.py:317-318,462-465`
- A gravação continua pela porta, como `NAO`, dia por dia. `app/ponto/views.py:624`, `app/ponto/portas/he.py:294`

**3. Contrato e consumidores**

- Sem retrato, devolve `ciencia_alcanca=0`. `app/ponto/services/gestao_he.py:279`
- PDF conserva os totais anteriores. A Resolver consome somente `colabs`. `app/ponto/views.py:863-865`, `app/chamados/services/resolver_he.py:33`

**4. Prova e teto**

- O RED passa pela lavratura, GET real e POST real. Confere 12 dias, uma pessoa, botão, pergunta e gravações. `app/ponto/tests/test_tela_gestao_he_forma_b.py:179-197`
- Conferências antigas preservadas, inclusive 13 recusas e zero autorizações. `app/ponto/tests/test_tela_gestao_he_forma_b.py:163-177`
- Ambas as curas passaram. Todos os 12 defeitos plantados foram detectados. `x_5_placar.txt:1-14`
- Numstat conferido sobre o patch fornecido. Produto **8/20**, teste **20/45**. `x_1_peca.patch:1` [nao verificado]

**Fila**

1. Na ciência por pessoa, um recorte por dono pode anunciar menos dias que o POST alcança. Exemplo hipotético com dois dias pendentes de donos diferentes. A questão pertence ao gesto individual preexistente. `app/templates/ponto/gestao_he.html:135-154`, `app/ponto/views.py:604`
2. Complementar o RED com combinações de filtros, demais estados e POST global sem busca após a ciência do EVENTO. Execução desses casos específicos [nao verificado]. `app/ponto/tests/test_tela_gestao_he_forma_b.py:179-197`

## 01/01 20:22 · sessao 2ef0314eaffa · QUARENTENA-VENCIDA · construtor · origem=Code

RESUMO: verde | proximo: Code rodar RED, mutantes e suíte | onde: app/colaboradores/views.py:570

Troca aplicada. Os quatro hashes resultantes coincidem com o anexo, inclusive o da fixture com CPF mascarado. Concordo com todas as linhas. [nao verificado]

**Decisões implementadas**

- Q-1 — Contexto da ficha recebe `pautas_do_colab(colaborador)`. `app/colaboradores/views.py:570`
- Q-2 — Três entradas retiradas da quarentena, cabeçalho preservado. `app/core/testes_em_quarentena.txt:1`
- Q-3 — Relógio do `EsmerilTest` congelado no instante acordado. `app/ponto/tests/test_esmeril_espelho.py:20`
- Q-4 — Teste exige a presença da pauta própria e a ausência da alheia. `app/pautas/tests/test_pauta_do_dia.py:51-57`

**Teto** — produto **2/3**, testes **5/15**, conforme `git diff --numstat HEAD`. [nao verificado]

**RED e mutantes**

- Retirar a entrega do contexto deve derrubar a conferência da pauta própria.
- Retirar o filtro por colaborador em `app/pautas/services.py:495` deve derrubar o `assertNotIn` em `app/pautas/tests/test_pauta_do_dia.py:57`.

**Quem passa a ler:** usuários autenticados com `ver_cadastro` passam a visualizar o texto das pautas da pessoa cuja ficha abriram. `app/colaboradores/views.py:558-570`, `app/templates/colaboradores/detalhe.html:84`.

Diff conferido, sem commit. Suíte, RED e mutantes aguardam certificação pelo Code. [nao verificado] [nao verificado]

## 01/01 20:21 · sessao 6df40004e2de · O280 · construtor · origem=Code

RESUMO: verde | proximo: sessão rodar suíte e mutantes | onde: app/ponto/tests/test_v3_ajustes_semanais.py:75

Troca aplicada literalmente. Os dois hashes dos arquivos resultantes coincidem com o anexo `x_1_troca.patch`. Concordo com as cinco linhas. [nao verificado]

**E-1 — Semana** (`app/ponto/tests/test_v3_ajustes_semanais.py:75-77`)

- Quatro dias × 504 = 2.016 minutos.
- Sexta-feira = 204 + 301 = 505 minutos.
- Com a redução noturna, o total semanal é 2.521 + 1/7 minutos.
- Excedente sobre 2.520 = 8/7 minuto, em um único trecho.

**Mutante `x3_laco_sem_a_conta`** — substituir a guarda de `sobra(falta,minimo=1e-7)` pela comparação literal com zero produziria um segundo trecho residual. A conferência receberia `[8,0]` em vez de `[8]`. (`app/ponto/calculador/ajustes_semanais.py:87-96`)

**E-2 — Dia** (`app/ponto/tests/test_v3_lavratura_dia.py:154-155`)

- Carga = 479,99 minutos.
- Trabalho = 480,01 minutos.
- Excesso = 0,02 minuto = 1,2 segundo.
- Tolerado = −0,6 segundo. Resto = −0,6 segundo.
- As parcelas juntas atingem 1,2 segundo e são preservadas. O resto isolado fica abaixo de um segundo.

**Mutante `y8_identidade_literal`** — substituir `sobra(resto) < 0` por `resto < 0` produziria indevidamente a causa de identidade, derrubando a última conferência. (`app/ponto/calculador/lavratura_dia.py:90-104`)

**Contagem medida pelo Git**

| Recorte | Produto | Teste | [nao verificado]
|---|---:|---:|
| Esta volta | 0/0 | 5/5 |
| Acumulado contra `5617772a98` | 16/20 | 43/45 |

Maior linha acrescentada: 134 colunas. `git diff --check` limpo. Sintaxe conferida em memória nos dois arquivos alterados.

Suíte e morte efetiva dos dois mutantes: [nao verificado]. Certificação a cargo da sessão. Diff entregue na cópia, sem commit. [nao verificado]

## 01/01 20:20 · sessao 6fb9ff866aa3 · QUARENTENA-VENCIDA · construtor · origem=Code

RESUMO: achado | proximo: conferir os arquivos e aplicar a troca | onde: app/colaboradores/views.py:566

A alteração ainda não foi aplicada. A conferência na cópia está [nao verificado]. [nao verificado]

## 01/01 19:33 · sessao 2da5c63c7c6a · - · - · origem=Ronald (tmux)

RESUMO: achado | proximo: nenhuma obra independente; medir os resíduos pelas donas existentes | onde: app/docs/BACKLOG.md:2627-2695

**Conferência:** as 22 entradas correspondem às linhas do anexo menos um na cópia. `x_1_linhas.md` estava ausente, portanto usei o anexo incorporado à mensagem. A identidade do commit por Git ficou [nao verificado]. [nao verificado]

**Regra comum:** menos de 10 pessoas sem dinheiro exportado errado leva à saída existente. Dependência de juiz leva à dona. Teto desta entrada: zero voltas de construção independente. Motor, exportadas, escala, vínculo e migrations exigem autorização própria. CLAUDE.md:193-195,255-283.

### Sondas de leitura para 12/2026 e 01/2027

Todas as sondas abaixo são propostas, sem execução. Resultado atual [nao medido]. Convenções:

- Para cada `(m,a)` em `[(12,2026),(1,2027)]`, usar `janela_fechamento(m,a,empresa)`, limitando os fatos ao dia da leitura. Janeiro está incompleto. app/ponto/janelas.py:66-78.
- `N(S) = (len({c for c,d in S}), len(set(S)))`, contando pessoas e dias-pessoa. `P` = `PerguntaDisputa`. `Pm` = perguntas com `conversa=False` e `data_evento` dentro da competência da empresa do colaborador. app/chamados/models.py:3037-3077.
- Nas sondas sobre `Pm`, contar `N({(p.colaborador_id,p.data_evento) ...})`. Separar registros sem dia ou sem testemunha. app/chamados/juizes.py:373-378.

### Leitura das 22 entradas

**2628 — E3-CADASTRO-ADMIN.** Lista viva. Em 11/11, P=8, X3=16, além dos três cadastros citados. A parcial sem período já vai à lista, o desligado não retém e a vigência impossível tem validador próprio. Erro estrutural atual [nao verificado]. L-099. app/ponto/services/cartorio.py:428-459, app/folha/export.py:1427-1464, app/colaboradores/services/vinculo.py:656-674.

- Sonda P: para cada colaborador, `cobertura_ausencia_periodo(c,ini,fim,para='folha').items()`, filtrar `cobre_parte_do_dia(a) and periodo_da_parcial_no_dia(a,[])=='sem_periodo'`. X3: dias retidos de `dias_que_seguram`, tarefa `fio=='nada'` e `InsumosDoDono.dono(d)=='CADASTRO'`. Desligados: `informativo_rescisao`. Vigências: `vigencias_impossiveis()` e células cuja `escala_geradora_id` consta na resposta. TESTE12X36: `escala_geradora__tipo_escala__codigo='TESTE12X36'`, literal do código [nao verificado]. app/ponto/turnos.py:2807,2838,3001, app/chamados/services/tarefa_do_dia.py:1317, app/ponto/management/commands/e6_oraculo.py:195, app/escala/models.py:1130,1979.

**2630 — E3-COL962-C6-X-LAMPADA.** Registro vivo. Em 25/10, uma pergunta de intervalo permanecia viva com quatro marcos acesos, classificada depois como BATIDA. Horário [nao verificado]. Hoje C6 ainda pode manter pergunta sem materialização quando o dia acusa. Medir pelo juiz, sem mudar a lâmpada. app/docs/RELATO-ARQUIVO.md:46947-46953, app/chamados/juizes.py:1668-1689. Sonda `p in Pm` com `pergunta_viva(p)` e `fato_do_marco_no_espelho(p) is True`, estratificando respondidas e mudas pela L-130. Cruza a família C6 registrada em app/core/juizes.py:302.

**2635 — E4-ESCRITORES.** E4a pousou em 09/11 e E4d em 29/11. A porta de registro e a comparação ato/coluna existem. Os 16 escritores históricos não demonstram 16 erros atuais. app/docs/BACKLOG.md:2634,850, app/chamados/models.py:5123-5153,5330. Sonda `Pm` com `DecisaoPergunta.divergencia_ato_x_coluna(p,DecisaoPergunta.marco_do_estoque())`, separar `novo is True` de indeterminado. Vigia existente, também arquivo do livro dos toques, `app/chamados/management/commands/vigiar_fio_morto.py:239-253`.

**2639 — A03.** Reabrir administrativamente ainda altera a disputa sem fato próprio da reabertura. A exceção declarada continua. app/chamados/models.py:2645-2696. Sonda `Pm.filter(disputa__reaberturas_admin__gt=0)` mede exposição, não a data exata da reabertura. Caso danoso [nao verificado]. app/chamados/models.py:2013.

**2641 — A06.** Duplicata continua pela porta de identidade com projeção. app/chamados/services/fio.py:2204-2222, app/chamados/models.py:3975-4008. Sonda `Pm.filter(via_resolucao__in=P.VIAS_DE_IDENTIDADE)`. Caso danoso e momento histórico [nao verificado].

**2642 — A17.** Pendência técnica ainda usa `pendencia_admin` e `recusa_motivo`. app/chamados/services/materializacao.py:1599-1605. Sonda `Pm.exclude(pendencia_admin='')`. Impacto e divergência em produção [nao verificado].

**2643 — A18.** Recusa técnica ainda tem carimbo e nota, sem fato específico. app/chamados/services/materializacao.py:1959-2006. Sonda `Pm.exclude(recusa_motivo='')`, discriminando as recusas técnicas pela porta. Histórico sobrescrito e alcance exato [nao verificado].

**2644 — A20.** Achado de código: conferência antiga pode liberar um par que mudou. A regra exige validade apenas para o par conferido, LU-08. app/docs/CORTES.md:906, app/chamados/services/validacao.py:1180-1199, app/chamados/services/materializacao.py:2214-2220. Sonda: para `Pm.filter(data_conferida_em__isnull=False)`, comparar o par de `fio.data_do_fato_de(p)` com o último `LogAuditoria.objects.filter(acao='conferir_data',modelo='PerguntaDisputa',objeto_id=p.pk)` pelos campos `valor_antes['data_turno']` e `valor_depois['data_evento']`. Sem trilha, indeterminado. app/core/models.py:349-370. Caso atual [nao medido].

- **Corte comum A03/A06/A17/A18/A20:** E4-EXPAND-CONTRACT de 09/11 mandava esperar E4d, que pousou em 29/11. Literal em CORTES [nao verificado], resumo em app/docs/PROMPTS.md:2034. Condição temporal cumprida. Eventual cura comprovada pertence à E4D, ainda com fatia em 01/01. app/docs/BACKLOG.md:850,1368. A alteração das ligações de registro também cruza a Pirâmide. app/core/juizes.py:2384-2385,2515-2518.

**2646 — E4B.** Pousou em 12/11. Restam itens 18–19, DIFF e ação nas exportadas no fim do programa. A sombra histórica deu 253→1 na comp 11 e 132→0 na comp 10. app/docs/BACKLOG.md:2645. Sonda existente: `censo_alcance(agora=agora)` mais `_complemento_classe_e(None,hoje)`, filtrar `x[3]` pela competência, `x[4]=='sem_porta'` e contar `N({(x[1],x[2])})`. A lista não cobre necessariamente todas as exportadas. DIFF integral [nao verificado]. app/chamados/services/vigia_fio.py:524-595, app/chamados/management/commands/backfill_fio_morto_e4b.py:241-284,408-446. APPLY espera `!`.

**2648 — FILA OPUS C14.** Credor pode recusar por outra pergunta guardada e limbo pode encaminhar ao DP sem exportada. Isso permanece implementado e testado, sem erro de lei comprovado. app/chamados/services/disputa_emissao.py:2113-2186, app/chamados/services/fecho_runtime.py:95-145, app/chamados/tests/test_e4b_c6_orm.py:110-145. Medida 19/12, comp 10: 1 pessoa/1 dia. Sonda `Pm` com `reabrir_credor_de_pergunta_viva(p,executar=False,pela_guarda=True)` retornando `recusa:credor_...`.

- Classe E ainda usa `data_evento` cru, inclusive possibilidade de conversa. Sonda complementar `P.objects.filter(conversa=True,data_evento__isnull=False)` submetida ao mesmo leitor, sem atribuir dia do fato. Selo AST continua sem conferir a identidade do chamado no argumento `ato`. Comentário C8 envelheceu de 987 para 1011. Dano funcional desses três achados [nao verificado]. app/chamados/management/commands/backfill_fio_morto_e4b.py:241-284, app/chamados/tests/e4b_c12_ast.py:249-258, app/ponto/services/cartorio.py:1011.

**2651 — BO-DISPUTA-SEM-PERGUNTA.** O atomic já engloba a emissão, mas permanece caminho que devolve disputa sem nenhuma pergunta. X: disputa aberta vazia. Y: recusa ou encerramento pelo agregado. Sete casos em 10/11 15h0x, horas individuais [nao verificado]. app/chamados/services/disputa_emissao.py:719-783, app/chamados/juizes.py:2915-2932. Sonda `DisputaSupervisao.objects.filter(fechada_em__isnull=True,perguntas__isnull=True,aberta_em__date__range=(ini,fim))`, filtrando `batida_fora_escala_grave in d.motivos`. Contar colaborador e dia local de abertura. Dia do fato nem sempre recuperável. app/chamados/models.py:1990-2009.

- Corte 14/11: c25 guardada, matriz e aval antes de nova volta. Soltura condicionada à RAIZ e dependências. **Autoriza a construção da F1 da RAIZ após conferir a matriz e cumprir F5, CADEIA e FERIADO?** app/docs/CORTES.md:921,923,978-983.

**2656 — BUG-PAR-FROTA.** Mãe fechada e par conjunto já implementado. Teste: turno 25/09, S01h e E02h de 26/09, grava ambas juntas. Passivo medido em 10/11 15h0x: 77 dias, 48 pessoas, 18 na comp 11. app/chamados/tests/test_bug_par_projetado.py:265-290, app/docs/BACKLOG.md:2655,2823. Sonda `Pm` de motivos `intervalo_saida/intervalo_volta`, pares por `sao_metades_irmas_do_intervalo(p,q)` com `DecisaoPergunta.composta(p).validada_em` preenchido e `pergunta_viva(q)` sem validação. app/chamados/services/materializacao.py:140-179. Fatia RAIZ F3/F4. Exportadas esperam `!`. app/docs/CORTES.md:929,939,1232.

**2659 — EM-DISPUTA.** Três derivações permanecem. X: disputa existe, resposta manda à lista vazia. Y: abrir perguntas quando a partição contém pendências. Ocorrências do APK 3.9.3 registradas em 15/11, número e horário individuais [nao verificado]. app/api/views_core.py:751-763, app/api/views.py:768-780,1360-1362,2570. Sonda `Batida.objects.filter(canal__in=('apk','pwa'),timestamp__date__range=(ini,fim))`, comparar `colaborador_em_disputa(b.colaborador)` com `bool(consulta_do_app(b.colaborador,agora=agora)['pendentes'])`, contar pessoa e `dia_do_turno_da_batida`. Mede desacordo atual, não a resposta histórica. app/ponto/models.py:26-54, app/chamados/services/pergunta_no_app.py:76-131. Cruza livro dos toques e ESMERIL-V2 em `app/api/views.py`. Corte sem construtor autônomo registrado em BACKLOG:2658, literal CORTES [nao verificado].

**2664 — DECLARADO-X-GRAVADO.** Cura parcial. Teste de 01/06/2026 declara E02:00 e espera uma E03:00. Hoje o ramo sem célula ainda substitui a hora declarada pela nominal. Regra para frente: respeitar declaração ou recusar marco oposto. app/chamados/tests/test_s139.py:37-66, app/chamados/services/materializacao.py:758-768, app/docs/PROMPTS.md:2175. Em 12/11 13:17: 152 com batida, 62 horas diferentes, 31 acima de 30 minutos, 52 pessoas. Passivo 11 encerrado. app/docs/BACKLOG.md:2663-2664.
- Sonda: `Batida.objects.filter(pergunta_origem__motivo__in=('intervalo_saida','intervalo_volta'),retratada_em__isnull=True)` com pergunta em `Pm` e `divergencia_declarado_x_gravado(p,b.timestamp,b.tipo)` não vazio. Para novos plantios, `_ts_tipo_do_plantio(p.disputa,p,[],pendencia=[])` e o mesmo comparador. Separar sem célula, recusas e delta no dia do turno. app/chamados/services/materializacao.py:689-790,820-843. FATIA RAIA-INTERVALO, arquivo comum `materializacao.py` com RAIZ/BUG-PAR. app/docs/BACKLOG.md:2946,2984.

**2671 — FOLHA-ESTRATIFICA.** Encerrada 18/12 08h0x. 165 pessoas: 161 comp 10, quatro comp 12. Causas: 133 caudas, oito dobras, 11 L-097 e 17 resíduos encaminhados conforme registro. app/docs/BACKLOG.md:2670, app/docs/CORTES.md:1045. Sonda atual: para `universo_da_competencia(m,a,e.pk)`, ler `dias_fora_do_dia_pago(c,m,a,*janela_fechamento(m,a,e))`, contar `(x['colab'],x['dia'])` e somar `60*(x['espelho_h']-x['dia_pago_h'])`. Separar motivos sem medição. app/folha/porta_export.py:26-129. Reconstruir os 17 históricos está proibido.

**2684 — TEXTO TÉCNICO RETRATO.** Ainda existe. Se faltar uma foto, X: instrução `manage.py` ao administrador. Y: aviso administrativo. Em 17/12, zero de oito recortes sem foto. app/templates/folha/_retrato_lista.html:17-20, app/docs/BACKLOG.md:2683. Caso atual [nao verificado]. Sonda Qfoto abaixo. Corte de retrato trata o texto antigo separadamente. app/docs/CORTES.md:4329.

**2685 — DIFF SOMBRA SEM AÇÃO.** Instrumento ainda omite `acao`; produto possui leitura da ação. Dano [nao verificado]. app/chamados/management/commands/diff_e3_sombra.py:46-69, app/chamados/services/tarefa_do_dia.py:1238-1262. Sonda: células na competência, contar as que têm `porta_da_tarefa(tarefa_do_dia(c.colaborador,c.data,agora)).get('acao')` preenchida. Mede omissão do instrumento, sem exigir mudança de juiz.

**2686 — RETRATOS ORFÃOS.** Função ainda existe, com zero chamador de produção no censo estático. A L-111 manda retirar função e testes. Já consta em ESMERIL-7-ACHADOS. app/folha/retrato_folha.py:1747-1753, app/folha/tests/test_frescor_do_retrato.py:125-156, app/docs/LEIS.md:139, app/docs/BACKLOG.md:1943. Sonda é censo de chamadores, inaplicável a pessoas/dias. Execução em produção [nao medido].

**2689 — TODAS USA JANELA DA PRIMEIRA.** Ainda possível. Exemplo condicional: 10/12 às 09h, cortes 21 e 2, a primeira empresa indica 12 e a segunda 01. X: tela usa 12 nas duas. Y: janela de cada empresa. app/folha/views_retrato.py:155-208, app/docs/LEIS.md:125. Medida 17/12: quatro empresas, zero dias divergentes em 365. Sonda: para cada empresa visível e dia da sua competência, `janela_atual(d,e)[1]!=janela_atual(d,E[0])[1]`, contar pares de `CelulaDia.objects.filter(colaborador__empresa=e,data=d)`. Caso real atual [nao verificado].

**2690 — FRESCOR SOME.** Ainda possível. Se houver três fotos frescas em quatro empresas, X: atualizado. Y: nomear a falta da quarta. app/folha/views_retrato.py:224-229, app/templates/folha/_retrato_barra.html:23. Medida 17/12: zero empresa sem retrato. Sonda Qfoto, alcance efetivo da tela [nao verificado].

- **Qfoto:** `E=list(empresas_visiveis())`, `falta=[e for e in E if not RetratoFolha.objects.filter(empresa=e,mes=m,ano=a).exists()]`. Para essas empresas contar `N` dos pares de `CelulaDia.objects.filter(colaborador__empresa=e,data__range=janela_fechamento(m,a,e)).values_list('colaborador_id','data')`. Exposição potencial, não visitas à página. app/folha/models.py:450-466, app/escala/models.py:1979-1985.

**2691 — EMPRESA OCULTA.** Divergência de escopo permanece no código. A autorização e o universo do seletor devem concordar. Acesso indevido efetivo [nao verificado]. Em 17/12, três empresas excluídas, zero preferências e retratos. Nova medida registrada em 31/12: zero pessoas/preferências. app/folha/views_retrato.py:155-177,304-315, app/colaboradores/queries.py:83-92, app/docs/BACKLOG.md:3595. Sonda defensiva: agregar pessoas e datas gravadas nas linhas de `RetratoFolha` das empresas fora de `empresas_visiveis()`, por `mes,ano`, e contar preferências correspondentes em `PreferenciaUI.dados`. app/folha/models.py:404-466, app/colaboradores/models.py:198-203.

**2696 — L2-BACKFILL.** Retirado em 15/11 19h3x até o corte JUIZ-RESPONDIDA, já ocorrido pela L-130. Backfill específico continua ausente e juiz ainda lê trilha auditada. app/docs/BACKLOG.md:2695, app/docs/CORTES.md:927, app/docs/LEIS.md:153, app/chamados/juizes.py:321,771-774. Sonda `Pm.filter(pk__in=LogAuditoria.objects.filter(acao='retratar_pergunta_obsoleta',modelo='PerguntaDisputa').values('objeto_id'),materializada_em__isnull=False).exclude(decisoes__ato=DecisaoPergunta.RETRATACAO)`. Os atos de outro motivo ficam indeterminados. [nao medido]. APPLY espera `!`.

### Fecho

| Linha anexo | Item | Saída | Motivo | Fonte |
|---:|---|---|---|---|
| 2628 | Cadastro | LISTA AO DP | Cadastro e vigência têm portas próprias | LEIS.md:124 |
| 2630 | C6/lâmpada | LISTA AO DP | Um caso classificado como BATIDA | RELATO-ARQUIVO.md:46953 |
| 2635 | Escritores | JA FAZ | Registro e vigia de divergência existentes | chamados/models.py:5123 |
| 2639 | A03 | FECHAR | Exceção declarada sem dano medido | chamados/models.py:2661 |
| 2641 | A06 | FECHAR | Exceção de identidade sem dano medido | chamados/models.py:3975 |
| 2642 | A17 | FECHAR | Pendência técnica sem alcance medido | materializacao.py:1599 |
| 2643 | A18 | FECHAR | Recusa técnica sem alcance medido | materializacao.py:1959 |
| 2644 | A20 | FECHAR | Defeito potencial, medir antes de fatia E4D | CORTES.md:906 |
| 2646 | E4B 18–19 | ESPERA ! | Exportadas reservadas ao fim do programa | BACKLOG.md:2645 |
| 2648 | Credor/limbo | LISTA AO DP | Porta existente e alcance medido pequeno | fecho_runtime.py:95 |
| 2648 | Classe E, AST, comentário | FECHAR | Limitações instrumentais sem dano comprovado | backfill_fio_morto_e4b.py:241 |
| 2651 | Disputa vazia | ESPERA PALAVRA | Matriz e aval da RAIZ pendentes | CORTES.md:921 |
| 2656 | Frota | FATIA DE RAIZ-DA-DISPUTA | Par já atômico, passivo na dona | BACKLOG.md:2655 |
| 2659 | Em disputa | FATIA DE RAIZ-DA-DISPUTA | Três derivações, arquivo comum com ESMERIL | BACKLOG.md:2658 |
| 2664 | Declarado/gravado | FATIA DE RAIA-INTERVALO | Medir ramo residual sem célula | materializacao.py:758 |
| 2671 | Estratificação | LISTA AO DP | Encerrada com 17 resíduos históricos | BACKLOG.md:2670 |
| 2684 | Texto técnico | FECHAR | Zero recorte atingido | BACKLOG.md:2683 |
| 2685 | DIFF | FECHAR | Omissão instrumental sem dano provado | diff_e3_sombra.py:57 |
| 2686 | Órfão | FATIA DE ESMERIL-7-ACHADOS | Remoção já atribuída pela L-111 | BACKLOG.md:1943 |
| 2689 | Janela | FECHAR | Zero divergência medida | BACKLOG.md:2688 |
| 2690 | Frescor | FECHAR | Zero empresa sem foto | BACKLOG.md:2689 |
| 2691 | Escopo | FECHAR | Registro posterior sem alcance real | BACKLOG.md:3595 |
| 2696 | L2 | FECHAR | Corte cumprido, dano atual sem prova | BACKLOG.md:2695 |

**Nenhuma obra independente abre.** As três telas de empresa ficam fechadas pela medida disponível. As fatias seguem nas respectivas donas, sem teto novo concedido nesta leitura. CLAUDE.md:265-283. Nenhum pedido de construtor emitido.

_3147 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
