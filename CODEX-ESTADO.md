# CODEX-ESTADO

> Ultima resposta processada: **06/12/2026 19:12** · publicado em **06/12/2026 19:12** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 06/12 19:12 · sessao aa95e589e04a · PIRAMIDE-DOS-JUIZES · leitura · origem=Code

RESUMO: vermelho | proximo: recuperar a lista nominal da c2 e fechar os censos de leitores por pergunta | onde: app/docs/MAPA.md:80

O P0 tem **dois bloqueios de cobertura**. A triagem dos 4.313 candidatos não pode ser reconciliada com a c2 sem a lista nominal ou o predicado exato que a gerou **[nao verificado]**. O censo de rederivações avançou em leitura, mas a cobertura por pergunta segue parcial. A tabela consolidada chega a **200 perguntas localizadas, 168 com caminho de código para dinheiro e 32 sem caminho no fluxo examinado**. Isso inclui três perguntas novas e a correção de uma soma da c2. O aval exige uma lista fechada para concluir P0. `app/docs/PROMPTS.md:3602`, `app/docs/MAPA.md:75`, `app/docs/MAPA.md:80`, `app/folha/export.py:400`, `app/folha/export.py:478`, `app/ponto/motor_calculo_v2.py:1089`

## 1. Triagem semântica

O anexo informa 4.266 corpos selecionados por estrutura, 287 por nome e 4.313 na união. Ele não identifica os membros por `arquivo:linha` e símbolo qualificado **[nao verificado]**. A cópia fornece a seleção dos arquivos de produção e o detector de ligação a juízes. A identidade da união da c2, as contagens **a / b / c** e a classificação candidato a candidato ficam **[nao verificado]**. `app/core/medida_turno_do_par.py:231`, `app/core/management/commands/gerar_diagrama.py:435`, `app/core/management/commands/gerar_diagrama.py:555`

O critério aplicado foi comparar **o que se decide, para quais entradas e com qual resposta**. Uma composição entra em **a** quando responde a uma pergunta existente, inclusive por delegação. Entra em **b** quando decide um fato ou efeito distinto, ainda que a c2 já tenha citado o código na cadeia de outra pergunta. Entra em **c** quando a função só localiza, transporta ou apresenta dados e nenhuma escolha de domínio depende dela. A mesma função pode servir a mais de uma pergunta, como as saídas `status`/`motivo` e `travas_aprovacao` de `classificar_export`. `app/docs/PROMPTS.md:3602`, `app/folha/export.py:902`, `app/folha/export.py:943`, `app/core/management/commands/gerar_diagrama.py:475`

| Classe | Funções classificadas na leitura da c3, com pertença à união da c2 **[nao verificado]** |
|---|---|
| **a — 3 exemplos** | `checar_fracionamento` → **A13**, chama `clean()` no agendamento proposto, `app/ferias/services.py:321`, `app/ferias/services.py:331`. `motivos_retencao_espelho` → **K2**, encaminha a retenção ao juiz da célula, `app/folha/export.py:1435`, `app/folha/export.py:1441`. `_folha_do_juiz` → **TT6**, traduz o motivo já julgado e preserva a chave original, `app/ponto/services/fechamento_lista.py:25`, `app/ponto/services/fechamento_lista.py:32`. |
| **b — 3 perguntas localizadas** | `dias_ferias_com_batida` → **NF4**, `app/folha/export.py:478`. `rubrica_atraso_parcial` → **NK6**, `app/folha/export.py:400`. `MotorBase.calcular_noturnas` → **NK7**, `app/ponto/motor_calculo_v2.py:1089`. |
| **c — 2 exemplos** | `_base_do_from` resolve o caminho de import relativo, `app/core/management/commands/gerar_diagrama.py:475`. `_pontilhado` extrai um nome pontilhado da AST, `app/core/management/commands/gerar_diagrama.py:487`. |

### Linhas novas da c3

| ID | Pergunta | Família | Camada | Juiz atual | JUIZES? | Lê de quais camadas, pula? | Consumidores | Leitores paralelos | Dinheiro? | Tamanho sítios/arquivos |
|---|---|---|---:|---|---|---|---|---|---|---|
| **NF4** | Que dias de férias têm batida apurável na competência e a que turnos pertencem? | ausência/férias | 2 | `dias_ferias_com_batida`, `app/folha/export.py:478` | Fora da entrada A08, que responde gozo hoje. `app/core/juizes.py:280` | 0/1, cruza faixas e batidas apuráveis por dia civil e usa o dia do turno para encaminhar. `app/folha/export.py:507`, `app/folha/export.py:517`, `app/folha/export.py:527` | Classificador do TXT, `app/folha/export.py:899`. Retrato e destinos leem os campos, `app/folha/retrato_folha.py:1244`, `app/folha/portas_retencao.py:138`. | Aviso por agendamento e comando por ausência diária, com universos descritos abaixo. `app/ferias/situacao.py:271`, `app/ferias/management/commands/listar_ferias_com_batida.py:41` | **Sim**, retém no TXT. `app/folha/export.py:988` | 1 chamada nominal em 1 arquivo e 2 variantes em 2 arquivos no recorte. `app/folha/export.py:899`, `app/ferias/situacao.py:271`, `app/ferias/management/commands/listar_ferias_com_batida.py:41` |
| **NK6** | Quantas horas entram na rubrica de falta parcial quando há atraso e saída antecipada? | fechamento/folha/export | 2 | `rubrica_atraso_parcial`, `app/folha/export.py:400` | Fora da entrada TT5, que registra o conjunto de eventos. `app/core/juizes.py:755` | 3 → 2, combina duas horas já apuradas para responder uma rubrica. `app/folha/export.py:416`, `app/folha/export.py:465` | Emissão por mensal e conferência cartão × mensal. `app/folha/export.py:465`, `app/relatorios/cartao_pela_celula.py:261`, `app/relatorios/cartao_pela_celula.py:262` | Os três sítios delegam. O espelho apresenta as parcelas separadas. `app/templates/ponto/espelho.html:53`, `app/templates/ponto/espelho.html:54` | **Sim**, evento `atraso_diurno` passa pelo catálogo e entra na montagem. `app/folha/export.py:465`, `app/folha/export.py:836` | 3 chamadas em 2 arquivos, incluindo alias de módulo. `app/folha/export.py:465`, `app/relatorios/cartao_pela_celula.py:244`, `app/relatorios/cartao_pela_celula.py:261` |
| **NK7** | Quantos minutos noturnos de relógio e legais vale um par com intervalo julgado? | fechamento/folha/export | 2 | `MotorBase.calcular_noturnas`, `app/ponto/motor_calculo_v2.py:1089` | Fora da entrada B02, que registra o contrato de cálculo do período inteiro. `app/core/juizes.py:1223` | 1/2, usa janela local, prorrogação, intervalos julgados e fator da CCT. `app/ponto/motor_calculo_v2.py:82`, `app/ponto/motor_calculo_v2.py:1103`, `app/ponto/motor_calculo_v2.py:1110` | Escritor do período, chamado em três implementações do motor. `app/ponto/motor_calculo_v2.py:1123`, `app/ponto/motor_calculo_v2.py:3101`, `app/ponto/motor_calculo_v2.py:3208`, `app/ponto/motor_calculo_v2.py:3555` | O calculador compartilha a janela e o desconto do motor, mas recompõe a agregação. A face por par está em `app/ponto/calculador/periodo.py:482` e a face por lista está em `app/ponto/calculador/regras.py:66`. | **Sim**, horas no mensal, adicional no TXT e cálculo por rubrica na lavra do oráculo. `app/ponto/services/fechamento.py:1187`, `app/ponto/services/fechamento.py:1388`, `app/ponto/services/fechamento.py:1480`, `app/folha/export.py:461` | 1 chamada à face do motor e 3 chamadas à face do calculador em 2 arquivos. `app/ponto/motor_calculo_v2.py:1123`, `app/ponto/calculador/periodo.py:504`, `app/ponto/calculador/regras.py:810`, `app/ponto/calculador/regras.py:948` |

## 2. Censo de leitores com caminho para dinheiro

A leitura usou ligações AST de nome, classe ou módulo, inclusive alias, e busca dos campos em HTML e JS seguida de inspeção do produtor e do destino. Chamadas ao juiz, exibição de saída, rederivações parciais e decisões sobre a mesma pergunta têm efeitos diferentes no censo. Os recortes confirmados seguem abaixo. Para os demais IDs, valem as coordenadas do anexo c2 como cobertura parcial. A lista exaustiva por ID permanece **[nao verificado]**. `app/core/management/commands/gerar_diagrama.py:475`, `app/core/management/commands/gerar_diagrama.py:533`, `app/core/management/commands/gerar_diagrama.py:555`, `app/docs/MAPA.md:78`, `app/docs/MAPA.md:80`

### B06 — universo apurável

O juiz aceita colaborador ou todos, com bordas opcionais, ou um lote já recortado. O filtro em memória preserva a ordem do lote e o ORM ordena por `timestamp`. A AST localizou **44 sítios em 34 arquivos** com o filtro literal `retratada_em__isnull=True` fora do corpo do juiz. São cópias do predicado, com os seguintes universos e usos. `app/ponto/turnos.py:2907`, `app/ponto/turnos.py:2926`, `app/ponto/turnos.py:2932`, `app/ponto/tests/test_tripwire_b5j_universo_de_apuracao.py:29`

| Sítios | Universo e uso |
|---:|---|
| 4 | **Registro.** Janela em torno da tentativa. A porta usa a lista para deduplicar o mesmo tipo e detectar o tipo oposto. As duas APIs escolhem a oposta mais recente para explicar a colisão. `app/ponto/registro_batida.py:138`, `app/ponto/registro_batida.py:165`, `app/api/views.py:683`, `app/api/views_core.py:672` |
| 2 | **Sequência e tipo.** Marcas criadas desde um corte para aferir a sequência. Última marca em 14 horas para decidir o próximo tipo no ramo intermitente. `app/ponto/turnos.py:2387`, `app/ponto/turnos.py:2472` |
| 8 | **Plantio e lastro da pergunta.** Batidas associadas à pergunta, ou perto do instante do slot, para provar plantio, excluir pergunta já materializada, carimbar coincidência, sondar, migrar ou vigiar. O vigia overnight exige ainda origens específicas, aprovação e pergunta de hora. `app/chamados/juizes.py:838`, `app/chamados/juizes.py:839`, `app/chamados/services/materializacao.py:1248`, `app/chamados/services/vigia_carimbo.py:77`, `app/chamados/management/commands/carimbar_por_batida_coincidente.py:73`, `app/chamados/management/commands/medir_ramo_slot_celula.py:122`, `app/chamados/management/commands/migrar_data_evento_dia_do_turno.py:139`, `app/ponto/management/commands/vigia_plantio_overnight.py:73` |
| 8 | **Adesão e primeira presença.** Vida inteira ou janela opcional, reduzida a primeira marca, última ou existência. Alimenta cobrança de adesão, corte de furo, ficha e vigia. A senha provisória conta somente marcas de origem `app` desde o corte. `app/chamados/services/adesao.py:62`, `app/chamados/services/adesao.py:147`, `app/ponto/services/adesao.py:35`, `app/ponto/services/adesao.py:58`, `app/ponto/services/cartorio.py:1309`, `app/ponto/services/faltas_de_hoje.py:55`, `app/colaboradores/services/ficha.py:145`, `app/colaboradores/services/senha_provisoria.py:25` |
| 7 | **Painel e vigia.** Cinco seleções de IDs com marcas nas últimas 24 h, usadas antes de consultar turno vivo. Dois sítios do vigia de deslogados consultam existência na vida e hora da última marca. `app/core/services/painel_op.py:76`, `app/core/services/painel_op.py:93`, `app/core/views.py:173`, `app/core/views.py:376`, `app/core/views.py:779`, `app/core/views.py:1185`, `app/ponto/services/deslogados.py:161`, `app/ponto/services/deslogados.py:174` |
| 5 | **Cobrança e folga.** Janela civil de entradas para sugerir folga, janela civil para testar silêncio, carga desde a borda inicial para particionar fila ou conferir lastro e seleção de retroativas S84 vivas sem pergunta. `app/chamados/services/limbo_folgas.py:38`, `app/chamados/services/limbo_folgas.py:157`, `app/chamados/services/fila_por_causa.py:191`, `app/ponto/services/lastro.py:280`, `app/ponto/services/passivo_s84.py:54` |
| 6 | **Diagnóstico, escala e férias.** Desvio de marcos, observação de meio período, propostas de escala, dias com marca na correção retroativa, intervalo abaixo do piso e aviso por férias sobrepostas. Cada destino acrescenta a sua própria janela ou seleção. `app/chamados/services/desvio_escala.py:60`, `app/escala/services/meio_periodo.py:160`, `app/escala/services/propositor.py:478`, `app/colaboradores/management/commands/corrigir_escala_retroativa.py:95`, `app/ponto/services/piso_intervalo.py:41`, `app/ferias/situacao.py:279` |
| 4 | **Comandos.** Amostras de batidas por janela para diff do calculador, diff de HE e autópsia do piso. A marcação retroativa de foto acrescenta origens de aparelho e conferência de `FotoBatida`. `app/ponto/management/commands/diff_calculador.py:270`, `app/ponto/management/commands/diff_janela_he.py:94`, `app/ponto/management/commands/e6_piso_autopsia.py:72`, `app/ponto/management/commands/marcar_foto_ausente_retro.py:68` |

Fora do predicado ORM literal, o motor filtra **em memória** marcas com timestamp dentro de um par e usa o total para decidir se a ata pode substituir os períodos. O calendário reaplica a guarda sobre marcas de turnos para compor a exibição. O HTML da rescisão lê `retratada_em` para rotular evidência crua. A equivalência do universo completo de cada sítio com B06 fica **[nao verificado]**. `app/ponto/motor_calculo_v2.py:717`, `app/ponto/motor_calculo_v2.py:721`, `app/colaboradores/services/calendario.py:447`, `app/templates/folha/_rescisao_posicao.html:51`

### E04 — grade da célula e três perguntas vizinhas

A grade percorre a janela inteira, inclusive dias sem célula. Antes da admissão e no próprio dia da demissão, minutos ou marcas lavradas na ata podem prevalecer sobre o cadastro. Depois da demissão, o dia fica fora. O mensal usa `fora_vinculo` e `sem_celula` para decidir se tem base para apurar o previsto. A AST ligou 22 chamadas em 17 arquivos à face da grade. `app/escala/services/leitor_celula.py:431`, `app/escala/services/leitor_celula.py:465`, `app/escala/services/leitor_celula.py:470`, `app/ponto/services/fechamento.py:1288`, `app/chamados/services/tarefa_do_dia.py:690`, `app/folha/export.py:338`

| Vizinho | Universo, precedência e uso |
|---|---|
| **Retenção do TXT** | Corta a janela por admissão e demissão antes de carregar as células. Um dia sem célula e sem vínculo que o cubra sai do laço. Dia passado dentro do vínculo pode reter por `sem_celula`, com tratamento próprio para o dia da demissão, veredito e protestos. As linhas `1382` e `1417` são dois degraus do mesmo leitor. `app/folha/export.py:1382`, `app/folha/export.py:1395`, `app/folha/export.py:1417`, `app/folha/export.py:1430` |
| **Status lavrado do calendário, Q09** | Parte de pares colaborador–data e testa turno aberto e andamento antes da lavra. Depois lê `status_dia` ou usa a natureza do fato para compor o rótulo. A saída alimenta a oferta de resolver dia, que tem porta de escrita. `app/ponto/status_dia.py:271`, `app/ponto/status_dia.py:287`, `app/ponto/status_dia.py:308`, `app/colaboradores/services/calendario.py:731`, `app/colaboradores/services/calendario.py:903`, `app/templates/colaboradores/partials/_calendario_grade.html:145`, `app/ponto/views.py:3583` |
| **Prévia da proposta** | Percorre somente células existentes, de dias passados cobertos por vínculo, e seleciona lâmpadas explicitamente apagadas com hora. Usa isso para propor dias. Quando testa se a proposta cobre toda a retenção, delega ao juiz da folha por import local. `app/folha/previa.py:77`, `app/folha/previa.py:81`, `app/folha/previa.py:86`, `app/folha/previa.py:117`, `app/folha/previa.py:170` |

### Demais recortes confirmados

| IDs | Rederivação, universo e uso do resultado |
|---|---|
| **B03, B05** | **B03.** A estatística de vínculo compara distância ao raio sobre as últimas marcas com par de coordenadas não nulo. O juiz unitário também considera a precisão antes de classificar `fora`. O cliente usa a própria geometria para a captura. `app/ponto/services/geofence.py:51`, `app/ponto/services/geofence.py:58`, `app/ponto/services/geofence.py:114`, `app/templates/ponto/bater_ponto_v2.html:235`. **B05.** Drawer e dois trechos JS testam a veracidade do par para exibir selo, mapa ou pino. Os três filtros SQL aceitam zero, com recortes de histórico, vínculo e evidência com precisão. Filtros de template e a chave `b.tem_gps` no drawer leem respostas já produzidas. `app/ponto/services/geofence.py:145`, `app/colaboradores/services/drawer.py:68`, `app/templates/core/dashboard2.html:250`, `app/templates/core/dashboard2.html:295`, `app/chamados/views.py:693`, `app/ponto/services/geofence.py:51`, `app/ponto/services/vinculo_na_lista.py:50`, `app/core/templatetags/hasner_filters.py:38`, `app/templates/colaboradores/partials/_drawer_diagnostico.html:51` |
| **B07, B08, B10** | **B07/B08.** O evento de recálculo acrescenta o dia civil; par-relâmpago compõe suas próprias bordas com os dias julgados. **B10.** Chaves de período divergem em finalidade entre crédito parcial, lavra de `DiaPago`, correção de evidência e mensal. O fallback civil pertence a esses recortes. `app/ponto/services/fechamento.py:1892`, `app/ponto/services/fechamento.py:2283`, `app/ponto/services/par_relampago_na_lista.py:336`, `app/ponto/services/par_relampago_na_lista.py:504`, `app/ponto/services/credito_parcial.py:77`, `app/ponto/services/dia_pago.py:132`, `app/ponto/services/esmeril_espelho.py:179`, `app/ponto/services/fechamento.py:1051` |
| **A13** | A validação da proposta chega a `AgendamentoFerias(...).clean()` por `checar_fracionamento` antes da criação. A situação de férias lê a mesma regra pura para frações existentes e publica aviso. A checagem antecipada `dias < FRACAO_MINIMA` é outro recorte: usa só a fração proposta e orienta o usuário. `app/ferias/views.py:259`, `app/ferias/services.py:321`, `app/ferias/services.py:331`, `app/ferias/services.py:578`, `app/ferias/models.py:264`, `app/ferias/situacao.py:223`, `app/ferias/situacao.py:341` |
| **F2, F5** | **F2.** A fila classifica `feriado_nao_lido` por pertença da data ao conjunto. O juiz considera a precedência da célula. `app/chamados/services/fila_por_causa.py:228`, `app/ponto/precedencia.py:242`. **F5.** O arquivador deriva mês/ano com corte sem clamp. O painel sem empresa usa corte comum quando existe e mês civil nos demais casos. O formulário faz o clamp para persistir o cadastro. O HTML lê e envia o parâmetro. `app/chamados/management/commands/arquivar_competencia_encerrada.py:178`, `app/api/views_mensageria.py:725`, `app/colaboradores/views.py:525`, `app/ponto/janelas.py:36`, `app/templates/colaboradores/empresa_form.html:54` |
| **K1, K2, TT6** | **K1.** O atributo `data-vazio` recompõe `horas_trabalhadas == 0` com a condição adicional de zero turnos. O JS usa isso para filtrar abertos e pode selecionar os visíveis para aprovação. A porta lê `travas_aprovacao` pelo alias `_classificar_export` e reaplica o modo da operação. **K2/TT6.** O bloco de inclusão usa o resultado do juiz. O serviço traduz a chave para a tela e conserva `motivo_juiz`. `app/templates/ponto/_fech_linha.html:2`, `app/templates/ponto/fechamento.html:122`, `app/templates/ponto/fechamento.html:138`, `app/templates/ponto/fechamento.html:149`, `app/ponto/views.py:1321`, `app/ponto/views.py:1340`, `app/folha/export.py:934`, `app/ponto/services/fechamento_lista.py:32`, `app/ponto/services/fechamento_lista.py:104`, `app/templates/ponto/_fech_linha.html:12` |
| **K15, K16** | **K15.** A escrita dos números apurados está em `app/ponto/services/fechamento.py:1385`. Os outros sítios confirmados aqui alteram carimbo, estado de aprovação ou validade do previsto. `app/ponto/services/fechamento.py:1641`, `app/ponto/services/fechamento.py:1754`, `app/ponto/services/fechamento.py:1956`. **K16.** A lavra do motor parte dos períodos e mapas do mesmo cálculo mensal. O recorte de exportada atualiza campos específicos e o backfill de furo grava só o carimbo e `furo_apurado`. O HTML da rescisão lê as rubricas retornadas. `app/ponto/services/fechamento.py:1425`, `app/ponto/services/dia_pago.py:571`, `app/ponto/services/dia_pago.py:710`, `app/templates/folha/_rescisao_posicao.html:53` |
| **K17, Q08, TT3, TT4** | **K17.** O espelho recompõe previsto na janela exata e, quando o resumo ainda não traz o valor, soma turnos abertos dos dias da apuração. O portão compara espelho e PDF. **Q08/TT4.** No portão, a soma de `minutos_realizados` nos dias da competência confere a coluna contra o topo em horas. **TT3.** O espelho conta inconsistências dos períodos do dia, respeita isenção e usa a contagem na conferência com o PDF. `app/ponto/services/espelho.py:665`, `app/ponto/services/espelho.py:679`, `app/ponto/services/espelho.py:1317`, `app/ponto/services/espelho.py:1356`, `app/folha/porta_export.py:537`, `app/folha/porta_export.py:558`, `app/folha/porta_export.py:570` |
| **H01, H02, H04, H08, H09** | **H01/H02.** A marcação recompõe pontas pelo delta da primeira entrada e da última saída prevista, com saída habilitada e sem marco `missing`. O HTML lê os minutos por ponta. **H04/H08/H09.** O portão delega a soma do dia e o limiar ao código de HE, deduplica dia–colaborador e só soma a falha quando a configuração da empresa a habil

[truncado em 20000 de 31956 caracteres]

## 06/12 19:10 · sessao 1ba8db28985f · PAR-PELO-TURNO · construtor · origem=Code

**PAREI no RED. A cura ficou pendente.** As classes 01 e 05 pedem minutos trabalhados à função que mede o desconto de pausa. Com as pontas corretas e sem pausa, ela devolve `0`. O cálculo bruto já devolve os valores esperados. A linha inviolável é `app/ponto/motor_calculo_v2.py:196`. [Prova isolada](/home/ronald/wt-codex-par-pelo-turno-190242/app/evid_red_recomp.txt:377) · [Retorno do motor](/home/ronald/wt-codex-par-pelo-turno-190242/app/ponto/motor_calculo_v2.py:196)

A matriz foi gravada byte a byte de `56dd88bac`. O recorte sem banco mediu **9 classes vermelhas pela regra, 1 pelo oráculo e 5 verdes**. A execução Django parou no import de `django.core`. As sete classes ORM, a prova das 8 h em DiaPago, os vizinhos e os mutantes da cura ficam **[nao verificado]**. [Evidência do RED](/home/ronald/wt-codex-par-pelo-turno-190242/app/evid_red_recomp.txt:1) · [Tabela e censo](/home/ronald/wt-codex-par-pelo-turno-190242/app/r.md:9)

O mutante candidato restaura o teto diário como veto ao fecho no laço principal. As classes 01, 02 e 10 devem cair pelo pareamento **[nao verificado]**. O diff dos arquivos rastreados está vazio. [Registro de mutantes](/home/ronald/wt-codex-par-pelo-turno-190242/app/evid_mutantes_recomp.txt:3) · [Mensagem da volta](/home/ronald/wt-codex-par-pelo-turno-190242/app/msg_recomp.txt:1)

## 06/12 19:09 · sessao d30638e61c2b · ATELA-PERGUNTA-PROPRIA-SEM-PAR · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: corrigir a reserva CSF na origem e selar a transição de cobranca_indevida para furo | onde: app/ponto/services/cartorio.py:1712

## A. Lei

**Para o efeito final, a lei escrita responde.** Quando a lavra aplicável ao chamado é `furo` de batida sem par, ATELA tem fundamento para a pergunta e o CSF recusa a retratação. **Para a reserva antes da lavra, os textos consultados deixam o encaixe em aberto.** A precedência do efeito sai da aplicação conjunta dos contratos existentes. `app/docs/CORTES.md:650`, `app/docs/PROMPTS.md:3578`, `app/docs/CORTES.md:523`, `app/ponto/supra_juiz.py:651`, `app/ponto/supra_juiz.py:655`.

| Candidata | Responde à precedência? |
|---|---|
| **Escritor único, LEI-AKITA 7 e L-007** | Não responde porque exige uma porta canônica por campo de estado e trilha para o ato crítico. A regra incide sobre a escrita e deixa a seleção de candidatos a cargo do fluxo. `CLAUDE.md:26`, `app/docs/LEIS.md:65`. |
| **Juiz único e L-002** | Não responde porque exige uma autoridade por pergunta. «Há furo que pede resposta?» e «o sistema pode retratar esta cobrança?» são perguntas distintas. `app/docs/LEIS.md:60`, `app/core/contratos_estruturais.py:264`, `app/docs/CORTES.md:523`. |
| **Célula soberana, L-020** | Não responde porque fixa a autoridade sobre dia, marcos e DNA, inclusive a porta de reescrita. O contrato da célula deixa a composição dos dois encaminhamentos a cargo do cartório. `app/docs/LEIS.md:71`. |
| **Lâmpada 4a, L-061 e O261-E-F1** | Responde quanto à leitura e à ordem porque o consumidor lê a ata e o corte manda lavrar → E2 → reconciliar. O corte também manda ler os marcos deste julgamento ao decidir se a cobrança ainda está viva. A reserva pré-lavra fica sem regra explícita nesses textos. `.claude/skills/crons-e-tabuleiro/SKILL.md:11`, `app/docs/LEIS.md:95`, `app/docs/PROMPTS.md:1691`, `app/docs/PROMPTS.md:1696`. |
| **ATELA, L-088 + corte de 24/11 + aval de 06/12** | Responde pelo lado ATELA porque o dia encerrado que satisfaz o corte lavra `FURO_PARCIAL` e a pergunta devida nasce dessa lavra. O aval trata da pergunta própria, com a exceção do dia cheio e a guarda de competência no corte. `app/docs/LEIS.md:120`, `app/docs/CORTES.md:650`, `app/docs/PROMPTS.md:3578`, `app/docs/BACKLOG.md:2242`. |
| **E4B, O168-JUIZ-CSF e contrato vigente** | Responde pelo lado da execução porque `pode_executar_csf` é a autoridade para retratar, pela lavra aplicável ao chamado. O aval de 05/12 substitui integralmente o desenho de 04/12 citado no relato. O complemento de 06/12 mantém a pergunta de execução no juiz e atribui a reescrita à regeneração. Esses cortes deixam a reserva baseada no veredito anterior sem regra explícita. `app/docs/CORTES.md:523`, `app/docs/PROMPTS.md:3504`, `app/docs/PROMPTS.md:3549`, `app/docs/PROMPTS.md:3559`, `app/ponto/supra_juiz.py:610`, `app/ponto/supra_juiz.py:643`. |
| **L-092/L-113, L-124 e L-117** | Não respondem porque tratam, respectivamente, do gravado e do recálculo em exportada, do horizonte de rejulgamento e da criação de lei. Essas regras delimitam a aplicação e o rito. `app/docs/LEIS.md:125`, `app/docs/LEIS.md:155`, `app/docs/LEIS.md:145`, `app/docs/LEIS.md:138`. |

## B. Código

**O diff mantém a interseção na própria origem.** `_nao_protestam` alimenta o fecho por marco imediato ou adiado. A seleção de `_protestam` e a de `_csf` já aconteceram quando esse filtro roda. `app/ponto/services/cartorio.py:1628`, `app/ponto/services/cartorio.py:1710`, `app/ponto/services/cartorio.py:1715`, `app/ponto/services/cartorio.py:1723`.

1. No caso do anexo, o dia de trabalho está encerrado, tem 320 de 540 minutos, lâmpadas acesas, competência não entregue e um `batida_ausente` vivo cujo `batida_sem_par` coincide com o da ata em curso. `marcos_acesos` devolve `False` para esse marco e `_protesta` inclui o chamado em `_protestam`. O juiz acrescenta `FURO_PARCIAL`. `app/ponto/tests/test_atela_pergunta_sem_par_lote.py:29`, `app/ponto/services/lastro.py:172`, `app/ponto/services/cartorio.py:1594`, `app/ponto/services/cartorio.py:1623`, `app/ponto/supra_juiz.py:505`.
2. Com `cel.veredito == 'cobranca_indevida'` na entrada e a nova lavra `furo`, a condição de `_csf` ainda é verdadeira pelo veredito anterior. Como `_csf` recebe `list(vivos)`, **o mesmo PK entra nos dois conjuntos**. O filtro de `_nao_protestam` preserva essa dupla seleção. `app/escala/models.py:1622`, `app/ponto/services/cartorio.py:1684`, `app/ponto/services/cartorio.py:1712`, `app/ponto/services/cartorio.py:1715`.
3. No caminho do sem par, o cartório carimba, pode espelhar e repassar o mesmo chamado, e enfileira o CSF. Depois roda E2 e consulta `pode_executar_csf`. Na recomposição, `supra_juiz.py:651` lê a lavra aplicável e `:655` devolve `CSF_LAVRA_SEM_COBRANCA_INDEVIDA` para `furo`. O contraexemplo prova dupla seleção e recusa do CSF antes da escrita da retratação. `app/ponto/services/cartorio.py:2040`, `app/ponto/services/cartorio.py:2092`, `app/ponto/services/cartorio.py:2101`, `app/ponto/services/cartorio.py:2106`, `app/ponto/services/cartorio.py:2112`, `app/ponto/services/cartorio.py:1241`, `app/ponto/supra_juiz.py:655`.

- **`processar_cartorio`** alcança diretamente o contraexemplo por `julgar_colab`. A captura de `UniversoMudouSobATrava` trata a recusa do repasse. O julgamento avulso também chama `julgar_colab`. `app/ponto/management/commands/processar_cartorio.py:67`, `app/ponto/services/cartorio.py:2311`.
- **`detectar_ausencias`** tem o caminho de entrada com turno ainda aberto. Para fechar por batida, consulta o lastro gravado e cede a execução se o juiz reconhecer uma lavra CSF aplicável. No caminho especial, o cartório passa o marco ao emissor, que chama a porta de repasse. Essa porta exige a célula acusadora com o mesmo marco e competência não entregue. Esses caminhos alcançam a emissão, o repasse ou o fecho, enquanto a dupla seleção do caso já está demonstrada no cartório. `app/ponto/management/commands/detectar_ausencias.py:404`, `app/ponto/management/commands/detectar_ausencias.py:463`, `app/ponto/services/lastro.py:191`, `app/ponto/services/cartorio.py:2097`, `app/ponto/management/commands/detectar_ausencias.py:822`, `app/chamados/services/disputa_emissao.py:1115`.
- **O comando `supra_juiz --executar` e o consumidor de eventos** são outras entradas do CSF. Ambos consultam `pode_executar_csf` pela célula carregada. Depois de gravado `furo` no caso demonstrado, vale a mesma recusa. Ocorrência antes do novo carimbo, concorrência efetiva e dupla escrita em produção [nao verificado]. `app/ponto/management/commands/supra_juiz.py:213`, `app/chamados/reconciliador.py:1708`, `app/chamados/reconciliador.py:1725`, `app/ponto/supra_juiz.py:651`.

## C. Sonda de incidência

Sonda para o shell Django da **recomposição c5**, entregue sem execução. Mede a primeira passada ordinária do lote, com um único instante, todas as células passadas do colaborador e `forcar=False`. Em memória, abre em modo seco somente o trecho de leitura que forma `_csf` e observa os dois conjuntos antes do fecho. Conta PKs distintos por empresa, inclusive zero, com os únicos recortes pedidos: módulo `batida_ausente` e veredito anterior `cobranca_indevida`. Para esse veredito, `_csf` já contém todos os vivos, então intersectar com `_reservadas_csf` dá a mesma contagem. `app/ponto/management/commands/processar_cartorio.py:39`, `app/ponto/management/commands/processar_cartorio.py:50`, `app/ponto/services/cartorio.py:1628`, `app/ponto/services/cartorio.py:1687`, `app/ponto/services/cartorio.py:1710`, `app/ponto/services/cartorio.py:2335`.

```python
import ast
import inspect
from unittest.mock import patch

from django.db import connection, transaction
from django.utils import timezone

from colaboradores.models import Colaborador, Empresa
from escala.models import CelulaDia
from ponto.management.commands.detectar_ausencias import Command as Emissor
from ponto.services import cartorio


def medir_sobreposicao():
    por_empresa = {}

    def observar(colab, cel, protestam, csf):
        if cel.veredito != "cobranca_indevida":
            return
        ids_csf = {ch.pk for ch in csf}
        por_empresa[colab.empresa_id].update(
            ch.pk for ch in protestam
            if ch.modulo_origem == "batida_ausente" and ch.pk in ids_csf
        )

    corpo = cartorio._julgar_colab_corpo
    arvore = ast.parse(inspect.getsource(corpo))

    def alvos_do_inicio(bloco):
        return [
            ast.unparse(instrucao.targets[0])
            for instrucao in bloco.body[:3]
            if isinstance(instrucao, ast.Assign)
        ]

    [bloco_csf] = [
        bloco for bloco in ast.walk(arvore)
        if isinstance(bloco, ast.If)
        and ast.unparse(bloco.test) == "apply_ and vivos"
        and alvos_do_inicio(bloco) == [
            "(_reescrita, _legadas, _fora_da_fila)", "_csf", "_reservadas_csf",
        ]
    ]
    bloco_csf.test = ast.Name(id="vivos", ctx=ast.Load())
    bloco_csf.body[3:] = [
        ast.parse("_observar(c, cel, _protestam, _csf)").body[0],
        ast.Continue(),
    ]
    ambiente = dict(vars(cartorio), _observar=observar)
    exec(compile(ast.fix_missing_locations(arvore),
                 inspect.getfile(corpo), "exec"), ambiente)

    agora = timezone.localtime(timezone.now())
    hoje = agora.date()

    with transaction.atomic(durable=True):
        with connection.cursor() as cursor:
            cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")

        por_empresa.update(
            (empresa_id, set())
            for empresa_id in Empresa.objects.values_list("pk", flat=True)
        )
        passadas = CelulaDia.objects.filter(
            data__lt=hoje, colaborador__empresa_id__in=por_empresa,
        )
        fila = passadas.order_by().values_list("colaborador_id", flat=True).distinct()
        emissor = Emissor()

        with patch.object(cartorio, corpo.__name__, ambiente[corpo.__name__]):
            for colab_id in fila.iterator():
                colab = Colaborador.objects.get(pk=colab_id)
                celulas = list(passadas.filter(colaborador=colab).order_by("data"))
                cartorio.julgar_colab(
                    colab, celulas, hoje=hoje, agora=agora, apply_=False,
                    emissor=emissor, out=cartorio.contadores(),
                    write=lambda _: None, forcar=False,
                )

    return {empresa_id: len(ids) for empresa_id, ids in sorted(por_empresa.items())}


print(medir_sobreposicao())
```

A sonda conta **seleção simultânea**, antes de repasse, E2 e autorização de retratação. Releituras após escrita e totais por empresa em produção [nao verificado]. `app/ponto/services/cartorio.py:1712`, `app/ponto/services/cartorio.py:2092`, `app/ponto/services/cartorio.py:2108`.

## 06/12 18:58 · sessao adeef7aebea9 · ACORDA-FATIA2-0612 · construtor · origem=Code

A cura c4 está na cópia. Cinco casos falharam na base `b5a3c5c72` pelos motivos esperados. Com a cura, os 18 casos de `test_colher_rc.sh` passaram. [RED](/home/ronald/wt-codex-acorda-fatia2-0612-145521/bin/evid_red-c4.txt:32) · [Verde](/home/ronald/wt-codex-acorda-fatia2-0612-145521/bin/evid_verde-c4.txt:61)

- **B1.** Porta e disparo passaram a consultar `Acorda`. Reserva sem `LANCADO` mantém o rc em cobrança e permite rearme após o teto. O caso invertido foi `armada_sem_reserva_extra`, agora `reserva_de_outro_lancador`. [Juiz](/home/ronald/wt-codex-acorda-fatia2-0612-145521/bin/rc_sem_colher.py:331) · [Caso invertido](/home/ronald/wt-codex-acorda-fatia2-0612-145521/bin/tests/test_colher_rc.sh:344)
- **B2.** Publicar `ENCERRADA` antes da V6 deixa o rc visível. O selo cobre a interrupção entre `PROXIMO` e `RELATO` e exige o par exato para o recibo de etapa tardia. [Interrupção](/home/ronald/wt-codex-acorda-fatia2-0612-145521/bin/tests/test_colher_rc.sh:397) · [Etapa tardia](/home/ronald/wt-codex-acorda-fatia2-0612-145521/bin/tests/test_colher_rc.sh:373)
- **B3.** A ACORDA reutiliza o titular da vaga e a função de saúde do wrapper. A consulta vale também na primeira vaga. O selo cobre vaga ocupada, `/health` 503 e disparo admitido. [Portão](/home/ronald/wt-codex-acorda-fatia2-0612-145521/bin/acorda.py:116) · [Selo](/home/ronald/wt-codex-acorda-fatia2-0612-145521/bin/tests/test_colher_rc.sh:527)

**Mutantes que caíram**

| Mutante | Falha observada |
|---|---|
| m1 — restaurar a recusa local por reserva histórica | `reserva_orfa_vence` perdeu o rearme. [Prova](/home/ronald/wt-codex-acorda-fatia2-0612-145521/bin/evid_mutantes-c4.txt:3) |
| m2 — aplicar o corte de `ENCERRADA` antes da V6 | `terminal_interrompido_antes_da_v6` perdeu o rc. [Prova](/home/ronald/wt-codex-acorda-fatia2-0612-145521/bin/evid_mutantes-c4.txt:12) |
| m3 — disparar com `Popen` direto, sem o portão | `dispara` executou com vaga ocupada e `/health` 503. [Prova](/home/ronald/wt-codex-acorda-fatia2-0612-145521/bin/evid_mutantes-c4.txt:20) |
| m4 — percorrer só `[primeiro]` em `Acorda.consumiu` | `recibo_de_etapa_tardia` perdeu o recibo exato. [Prova](/home/ronald/wt-codex-acorda-fatia2-0612-145521/bin/evid_mutantes-c4.txt:28) |

**Pendências de entrega.** A PÉTREA passou em `bash -n`. A execução integral ficou bloqueada pelas operações proibidas nas fixtures, incluindo criação de `.git`, commits e `sitecustomize.py`. Registrei as reâncoras propostas no `r.md` e deixei a mensagem com `OBRA` e a linha `LEI-AKITA` de seis campos. O commit, a certificação pelo Code e pelo opus e o efeito em produção ficam [nao verificado]. [r.md](/home/ronald/wt-codex-acorda-fatia2-0612-145521/bin/r.md:1) · [Mensagem de commit](/home/ronald/wt-codex-acorda-fatia2-0612-145521/app/msg_c4.txt:1) [nao verificado]

## 06/12 18:56 · sessao 602293a2c1da · ATELA-PERGUNTA-PROPRIA-SEM-PAR · construtor · origem=Code

Recompus a c4 sobre `be75caed6` na cópia. O `r.md` registra os quatro conflitos, os vereditos por módulo e o censo de 682 módulos leitores. O merge e o commit ficaram pendentes pela vedação do brief. [r.md](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-184532/app/r.md:1)

**Bloqueio de regra.** Reproduzi em memória um chamado que protesta pelo marco sem par e, pelo veredito anterior `cobranca_indevida`, também entra na fila CSF. O executor releu a nova lavra `furo` e recusou a retratação nesse caso. Preservei os dois encaminhamentos e deixei a precedência em aberto. [cartorio.py:1712](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-184532/app/ponto/services/cartorio.py:1712) [supra_juiz.py:651](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-184532/app/ponto/supra_juiz.py:651)

**Testes locais.** 275 testes passaram em 22 módulos. Dez módulos falharam no carregamento ou na preparação por falta de componentes do Django. Casos ORM, estoque em sombra e hash das exportadas [nao verificado]. [Vereditos](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-184532/app/r.md:48) [nao verificado]

**Mutantes da c4.** Relançar a recusa abortou o lote. Avaliar o protesto antes de completar a ata reduziu `chamados_vivos` de 1 para 0. Retirar cada um dos dois pulos fez o cartório avançar indevidamente. Retirar a restauração de `_tl.atas` expôs a ata temporária. O relatório traz também os mutantes do classificador, do lastro e da E4B. [Evidência dos REDs](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-184532/app/r.md:26)

## 06/12 18:53 · sessao 6996852a2ba6 · PIRAMIDE-DOS-JUIZES · leitura · origem=Code

RESUMO: vermelho | proximo: fechar a triagem semântica dos candidatos e os censos de leitores por pergunta antes do P1 | onde: app/docs/MAPA.md:80

A c2 conserva as **162 perguntas da c1** e acrescenta **35 perguntas localizadas**, chegando a **197 linhas de inventário**, das quais **103** têm entrada em `JUIZES`. A leitura encontrou **165 linhas com caminho de código para dinheiro** e **32 sem caminho no fluxo examinado**. As tabelas dão os caminhos e os recortes. A lista fechada exigida pelo aval ainda está **[nao verificado]**. `app/docs/PROMPTS.md:3602`, `app/core/juizes.py:190`, `app/core/juizes.py:750`, `app/core/juizes.py:1074`, `app/core/juizes.py:1221`, `app/core/juizes.py:1341`, `app/docs/MAPA.md:75`

## Como ler a medição

- **Consumidores** preserva a unidade da c1, escopos Python ou o recorte indicado. **Tamanho** usa `D sítios/arquivos` para ocorrências AST de referências às faces nomeadas, `R` para rederivações ou desdobramentos confirmados no recorte descrito, `P` para o registro `PENDENTES` e `L` para ocorrências lexicais ou receptores candidatos. `D` pode incluir referência a uma classe, constante ou função passada como valor. As parcelas podem sobrepor-se. O tamanho semântico além das parcelas demonstradas fica **[nao verificado]**. `app/core/management/commands/gerar_diagrama.py:520`, `app/core/management/commands/gerar_diagrama.py:533`, `app/core/management/commands/gerar_diagrama.py:555`, `app/docs/MAPA.md:76`
- O censo de referências analisou **790 Python, 5.686 `def`/`async def` e 434 lambdas**, com `ast.parse`, no recorte de `fontes_de_producao`. Contou coordenadas AST e arquivos, resolveu `import` e `from … import` com `as`, caminhos relativos, imports locais e reexportações nominais. Em método, a coluna distingue ligação à classe ou ao módulo de mero atributo homônimo. A resolução nominal ainda pode perder sombreamento, receptor obtido por relação ORM ou despacho por string. C27 e NA5 mostram dois desses caminhos tratados por leitura direta. `app/core/management/commands/gerar_diagrama.py:43`, `app/core/management/commands/gerar_diagrama.py:435`, `app/core/management/commands/gerar_diagrama.py:475`, `app/core/management/commands/gerar_diagrama.py:533`, `app/chamados/models.py:5408`, `app/ponto/views.py:2131`
- Em **284 HTML e 15 JS**, usei `rg -n` com fronteira de palavra para campos, nomes de filtros e chaves de saída, excluindo `tests/` e `migrations/`. O JS inline entra pelo HTML. Contei correspondências por linha ou por ocorrência conforme indicado e li o trecho para distinguir chamada de filtro, exibição e regra própria. Por exemplo, B05 tem quatro chamadas de filtro em quatro arquivos e duas expressões JS que recompõem o predicado em um arquivo. `app/core/templatetags/hasner_filters.py:38`, `app/templates/chamados/partials/modal_fio.html:523`, `app/templates/chamados/partials/_relatorio_geo.html:31`, `app/templates/core/_d2_feed.html:16`, `app/templates/ponto/batidas_offline_pendentes.html:96`, `app/templates/core/dashboard2.html:250`
- **Dinheiro** significa que a resposta participa de cálculo, escrita, invalidação, guarda ou conferência do mensal, `DiaPago`, folha ou export. Uma ação humana intermediária conta quando a rota e a porta de escrita estão encadeadas no código. `Não` vale para o fluxo indicado. Frequência, alteração efetiva de valores e execução em produção ficam **[nao verificado]**. Nas tabelas, os caminhos começam em `app/`. `J:n` é `app/core/juizes.py:n`, `FM:n` é `app/ponto/services/fechamento.py:n`, `EX:n` é `app/folha/export.py:n` e `ME:n` é `app/ponto/motor_calculo_v2.py:n`. `app/ponto/services/fechamento.py:1384`, `app/ponto/services/fechamento.py:1425`, `app/folha/views.py:187`

## Batida e dia

| ID | Pergunta | Família | Camada | Juiz atual | JUIZES? | Lê de quais camadas, pula? | Consumidores | Leitores paralelos | Dinheiro? | Tamanho sítios/arquivos |
|---|---|---|---:|---|---|---|---|---|---|---|
| R-B | Quais marcas e retrações estão gravadas? | batida | 0 | `ponto/models.py:11`, `:70` | não | origem | 146 escopos da c1, `api/hora_do_aparelho.py:173` | B06 e B12 | sim, `FM:252` | D 179/95 pelo modelo |
| B01 | Que períodos e intervalo teve o dia? | batida | 2 | `periodos_do_dia`, `ponto/juiz_batida.py:190` | J:1222 | 0/1, abre ata e DNA | 5, `chamados/juizes.py:1077` | DB08–09 medem 3/1 na atribuição da ata | sim, `ME:659` → `FM:413` | D 5/5 |
| B02 | Quantas horas vale o par? | batida | 2 | `MotorBase.calcular_periodo`, `ME:3020` | J:1223 | 1/2, fallback de DB10 | 1 escopo ligado, `ME:2742` | Implementações concretas do contrato, `ME:3032`, `ME:3833` | sim, `FM:413` | D 2/1 e L 2/1 de receptor adicional |
| B03 | A posição está dentro do geofence? | batida | 1 | `classificar_posicao`, `ponto/services/geofence.py:95` | J:1226 | 0, não | 7, `api/views.py:2373` | R 2/2 para classe geométrica com critérios próprios, `ponto/services/geofence.py:58`, `templates/ponto/bater_ponto_v2.html:235` | sim, `ponto/services/geofence.py:292`, `:319`, `:361` → `chamados/services/fio.py:790`, `:802` → `chamados/services/acoes_chamado.py:277` → `FM:2173` | D 7/5, R 2/2 |
| B04 | A selfie está ausente para efeito de cobrança? | batida | 2 | `selfie_ausente`, `ponto/registro_batida.py:110` | J:1230 | 0/1, testa foto e prazo | 3, `api/views.py:456`, `api/views_core.py:440`, `ponto/management/commands/marcar_foto_ausente_retro.py:74` | Seletor em `templates/chamados/partials/modal_fio.html:446`; exigência pré-envio em `templates/ponto/bater_ponto_v2.html:323` | sim, `api/views.py:767` → `chamados/services/disputa_emissao.py:670` → disputa aberta guarda a regularização em `chamados/services/regularizacao_ext.py:118`; fecho dispara `chamados/signals.py:135` → `regularizacao_ext.py:222`, `:67` → `FM:2173` | D 3/3 |
| B05 | A marca tem GPS válido para a leitura? | batida | 1 | `tem_gps`, `ponto/services/geofence.py:126` | J:1236 | 0, não | 5 Python, `core/templatetags/hasner_filters.py:42`, `:49`; 4 usos HTML | R 3/2 de par *truthy*, `colaboradores/services/drawer.py:68`, `templates/core/dashboard2.html:250`, `:295`; mais 3/3 filtros SQL de não nulo, `chamados/views.py:693`, `ponto/services/geofence.py:51`, `ponto/services/vinculo_na_lista.py:50` | sim, `ponto/services/geofence.py:269` e `chamados/services/fio.py:396`, `:417`, `:790` → `chamados/services/acoes_chamado.py:277` → `FM:2173` | D 5/4, HTML 4/4, R 3/2 e variantes SQL 3/3 |
| B06 | Quais batidas entram no universo apurável? | batida | 1 | `batidas_apuraveis`, `ponto/turnos.py:2907` | não | 0, não | 58, `FM:252` | R 44/34 do predicado NULL por ORM fora do juiz; há teste em memória em `ME:718` e cargas cruas em `ponto/management/commands/emitir_furo_retroativo.py:53`, `supra_juiz.py:106`, `ponto/services/flip_auto.py:35`. Equivalência de janela e finalidade **[nao verificado]** | sim, `FM:252`, `FM:413` | D 64/48, R 44/34 no ORM |
| B07 | Qual é o dia civil local do instante? | batida | 1 | `data_local`, `ponto/turnos.py:52` | não | 0, não | 16, `FM:253` | DB21 confirma 2/1 em `_so_a_data`; o inventário de 232 conversões inclui outros universos, `ponto/tests/test_contract_no_batida_date.py:487` | sim, `FM:253`, `FM:413` | D 17/6, R 2/1 focal |
| B08 | Que dias são afetados pela revisão de uma batida? | batida | 2 | `julgar_evento_da_batida`, `ponto/turnos.py:3137` | não | 0/1/2, compõe civil em `:3159` | 5 diretos, `ponto/registro_batida.py:413`; 10 chamadas unindo as faces de evento e salvamento | R 3/2 unem dia civil à face de evento, `ponto/services/par_relampago_na_lista.py:336`, `:504`, `FM:2283`; mais 4 composições de escopo próprio em `ponto/signals.py:129`, `ponto/registro_batida.py:246`, `:393`, `:418` | sim, `FM:2173`, `FM:2283` | D 10/4 nas faces, R 7/4 nas composições |
| B09 | Em que dia mostrar marcas cruas, inclusive retratadas? | batida | 3 | `marcacoes_cruas_por_dia`, `ponto/turnos.py:3009` | não | 0/1/2, L-025 permite evidência crua | 1, `relatorios/pdf_espelho.py:261` | R 1/1 parcial, calendário por data civil, `colaboradores/services/calendario.py:378` → `templates/colaboradores/partials/_calendario_grade.html:138` | não nessa publicação, `relatorios/pdf_espelho.py:261` | D 1/1, R 1/1 |
| B10 | Qual dia o motor atribuiu ao período calculado? | batida | 3 | `ResultadoMes.dia_da_jornada`, `ME:3011` | não | 1/2, fallback em `ME:2663` | 9 escopos de atributo na c1, `ponto/services/espelho.py:352` | DB14, 6/5 | sim, `FM:1425` | R 6/5 no censo; L 23/10 pelo nome do campo |
| B11 | A nova batida pode ser aceita e gravada? | batida | 3 | `registrar_batida`, `ponto/registro_batida.py:148` | não | 0/1/2, guarda em `:191` | 12, `api/views.py:661` | BN1 e NB1; crivo de foto no cliente em `templates/ponto/bater_ponto_v2.html:323` | sim, `ponto/registro_batida.py:204`, `:212` → `FM:2173` | D 12/10, duas criações no corpo |
| B12 | Como efetivar a retratação da marca? | batida | 3 | `retratar_batida`, `ponto/registro_batida.py:365` | não | 0/2, lê marca e julga dias | 4, `ponto/services/retratar_humano.py:172` | Escrita inversa em `ponto/services/retratar_humano.py:204`; reapresentação em `ponto/turnos.py:3132` | sim, `ponto/registro_batida.py:374` → `FM:2173` | D 4/4 |
| B13 | A batida é espúria por cluster? | batida | 2 | SEM JUIZ comum, J:1239; guarda de marca `escala/utils.py:583`, assinatura do dia `ponto/services/cluster_espurio.py:15` | não | 0/2, compara marcas, marcos e ata | 3 da assinatura, `ponto/services/cluster_espurio.py:47`, `:74`, `:122` | 2/2 pontos em universos distintos, marca e assinatura | sim, `escala/utils.py:586`, `:632` → `ME:3353` → `FM:1384`; assinatura transita chamado em `ponto/services/cluster_espurio.py:187`, `:190`, `:196` → `chamados/signals.py:227` | D 3/1 para assinatura, R 2/2 no recorte original |
| B14 | O par é relâmpago? | batida | 2 | SEM JUIZ comum, J:1241; detectores em `ponto/management/commands/detectar_par_relampago.py:18`, `:153` | não | 0/1/2, compara tipo e vão | 2 escopos das faces, comando em `:244`, `:260` | 2/1 ramos do mesmo comando | não no par novo, `ponto/services/par_relampago_na_lista.py:159`, `:328`, `:511`; restauração histórica tem guardas próprias em `:335`, `:482` | D 3/2, R 2/1 |
| BN1 | A que dia pertence a tentativa sem PK nem aberto? | batida/dia | 1 | SEM JUIZ, `docs/LEIS.md:117`, `docs/CORTES.md:644` | não | 0 direto | 5 escopos, `api/views.py:591`, `ponto/services/triagem_batida.py:669` | 7/4, `api/views.py:629`, `api/views_core.py:618`, `ponto/registro_batida.py:58` | sim, `api/views.py:661`, `ponto/registro_batida.py:191` | 7/4 |
| BN2 | Slot validado sem célula ou dia forte pode usar competência civil? | batida/dia | 1 | SEM JUIZ, `docs/LEIS.md:71`, `:123` | não | 0/1, fallback civil | 1, `chamados/services/passivo_validado.py:119` | 1/1 no mesmo sítio | sim, `chamados/services/passivo_validado.py:361`, `:499` | 1/1 |
| BN3 | Como delimitar jornada observada independentemente da régua? | batida/dia | 2 | SEM JUIZ, `escala/regua_defesa.py:157`, `docs/LEIS.md:154` | não | 0 direto | 1, `escala/regua_defesa.py:157` | 1/1 no mesmo sítio | sim, `ponto/services/furos_vetados.py:45`, `ponto/services/cartorio.py:1514` | 1/1 |
| BN4 | Movimento para “sumiu” é registro físico ou presença apurável? | batida/dia | 2 | SEM JUIZ, `docs/LEIS.md:76`, `:77` | não | 0 direto | 1, `escala/services/furos_diarios.py:267` | 2/1, `escala/services/furos_diarios.py:267`, `:268` | não, `relatorios/views.py:1705` | 2/1 |
| BN5 | Onde começa a jornada intermitente sem âncora nem turno reconhecido? | batida/dia | 2 | SEM JUIZ, `escala/utils.py:1649`, `docs/CORTES.md:644` | não | 0/1, agrupa por data civil | 1, `escala/utils.py:1649` | 1/1 no mesmo sítio | sim, `escala/utils.py:2228` → `FM:608` | 1/1 |
| BN6 | Texto legado de `pendentes` basta para retratar cobrança? | batida/dia | 2 | SEM JUIZ, `ponto/management/commands/reconciliar_fantasmas.py:66`, `:179` | não | 0/1, texto substitui âncora | 1, `ponto/management/commands/reconciliar_fantasmas.py:66` | 1/1 no mesmo sítio | sim, `ponto/management/commands/reconciliar_fantasmas.py:285` → `ponto/services/cartorio.py:2037` | 1/1 |
| BN7 | Os cinco dias de “parou no meio” partem de qual dia? | batida/dia | 2 | SEM JUIZ, `ponto/services/dias_em_aberto.py:123`, `:131` | não | 0/1, carimbo civil | 1, `ponto/services/dias_em_aberto.py:123` | 1/1 no mesmo sítio | não, `pautas/management/commands/pauta_dia_em_aberto.py:106` | 1/1 |
| NB1 **nova** | Quais marcas e projeções colidem com a tentativa oposta? | batida | 2 | `colisoes_tipo_oposto`, `ponto/registro_batida.py:124` | não | 0/1, confronta marca, janela e marco próprio | 3, `ponto/registro_batida.py:194`, `chamados/services/materializacao.py:969`, `:1666` | Os dois fluxos de materialização delegam; demais equivalentes NV | sim, `ponto/registro_batida.py:194`, `:212` → `FM:2173` | D 3/2 |
| NB2 **nova** | Quem pode desfazer uma retração humana pelo prazo e quando ele vence? | batida | 2 | `ponto/services/retratar_humano.py:38`, `:52`, `:101` | não | 0/1, lê dono e carimbo da trilha | 3, `ponto/services/retratar_humano.py:104`, `:196`, `colaboradores/services/calendario.py:383` | R 2/2 de comparador, `ponto/services/retratar_humano.py:200`, `colaboradores/services/calendario.py:387`; HTML lê a oferta em `templates/colaboradores/partials/_calendario_grade.html:138` | sim, `ponto/services/retratar_humano.py:204` → `ponto/registro_batida.py:353` → `ponto/signals.py:158` | D 3/2, R 2/2, HTML 1/1 |
| NB3 **nova** | Como repor à apuração uma marca retratada por decisão humana? | batida | 3 | `desfazer`, `ponto/services/retratar_humano.py:187` | não | 0/2, consulta marca e NB2 | 1, `ponto/views.py:3484` | A porta histórica de par tem outro dono, `ponto/services/par_relampago_na_lista.py:482`; equivalentes NV | sim, `ponto/services/retratar_humano.py:204` → `ponto/registro_batida.py:353` → `ponto/signals.py:158` | D 1/1 |
| NB4 **nova** | O recálculo agendado pela batida cobre esta lavra de célula? | batida | 2 | `batida_agendada_cobre_celula`, `ponto/registro_batida.py:38` | não | 0/1, compara colaborador e janela do evento | 1, `ponto/portas/celula.py:1129` | Furto de duplicação de agenda por lote tem guarda própria em `ponto/portas/celula.py:1122`; equivalentes NV | sim, `ponto/portas/celula.py:1130` | D 1/1 |

`NV` nas tabelas significa **[nao verificado]**. Para B06, o detector mais estreito da casa foi executado à parte. Pré-filtrou **37 arquivos**, achou **zero cargas cruas e quatro cópias em quatro arquivos** no seu universo. São `chamados/services/fila_por_causa.py:190`, `escala/services/meio_periodo.py:158`, `ponto/services/lastro.py:279` e `ponto/services/piso_intervalo.py:39`. Os 44 sítios do censo c2 incluem consultas de outros escopos, por exemplo `api/views.py:681`, `ponto/turnos.py:2471` e `chamados/juizes.py:838`. `app/ponto/tests/test_tripwire_b5j_universo_de_apuracao.py:29`, `app/ponto/tests/test_tripwire_b5j_universo_de_apuracao.py:112`, `app/ponto/tests/test_tripwire_b5j_universo_de_apuracao.py:167`

### Recortes DB da c1

Os **44 sítios** abaixo continuam como detalhe de perguntas já inventariadas. Para DB03, DB20 e DB22, o caminho foi examinado até a condição de entrada ou o destino do valor. `app/ponto/tests/test_contract_no_batida_date.py:487`, `app/ponto/tests/test_contract_no_batida_date.py:506`, `app/docs/PROMPTS.md:3601`

| ID | Pergunta do recorte | Família/camada | Juiz efetivo ou resposta aplicável, registro | Leitura e salto | Sítios medidos e consumidores do recorte | Dinheiro? | Tamanho |
|---|---|---|---|---|---|---|---|
| DB01 | Dia provisório da saída sem entrada? | batida/dia, 3 | T01 após a gravação | 0 direto | `api/views.py:632`, `api/views_core.py:621` | não, substituído em `api/views.py:755`, `api/views_core.py:747` | 2/2 |
| DB02 | Dia da retroativa na auditoria de tipo? | batida/dia, 3 | B09 para histórico | 0 direto | `chamados/management/commands/auditar_disputas.py:111` | não, relatório em `:239` | 1/1 |
| DB03 | Dia do plantio sem pergunta? | batida/dia, 2 | guarda civil, `chamados/services/materializacao.py:452` | 0 direto | 1 fallback; três chamadas em `:236`, `:958`, `:1533` | não no fluxo estático, as três passam a pergunta e `:451` exige `None`; execução observada NV | 1/1 no ramo |
| DB04 | Linha da sobra sem reclamante? | batida/dia, 2 | T01 | 0 direto | `escala/utils.py:1945` | sim, `FM:608` | 1/1 |
| DB05 | Dia da primeira apurável para o piso? | batida/dia, 1 | B06/T01 | 0 direto | `ponto/management/commands/emitir_furo_retroativo.py:75`, `reconciliar_grade.py:90`, `supra_juiz.py:128` | sim no emissor, `ponto/management/commands/emitir_furo_retroativo.py:154` | 3/3 |
| DB06 | Quantas apuráveis no dia em classificação? | batida/dia, 2 | B06/T01 | 0 direto | `ponto/management/commands/emitir_furo_retroativo.py:100`, `supra_juiz.py:196` | sim no emissor, `ponto/management/commands/emitir_furo_retroativo.py:154` | 2/2 |
| DB07 | Quais marcas sustentam o veto de dia completo? | batida/dia, 2 | `ponto/propositor.py:341` | 0 direto | `ponto/propositor.py:364` | sim, `chamados/reconciliador.py:109` | 1/1 |
| DB08 | Quais dias de ata entram na construção dos períodos? | batida/dia, 2 | T01 delimita, B01 lê | 0 direto | `ME:626` | sim, `ME:659`, `FM:413` | 1/1 |
| DB09 | Quais pares e intervalos a ata substitui? | batida/dia, 2 | mapa do motor e B01 | 0 direto | `ME:734`, `ME:735` | sim, `ME:736`, `FM:413` | 2/1 |
| DB10 | Dia do par sem entrada no mapa? | batida/dia, 2 | `ME:1039`, `ME:2663` | 0 direto | `ME:1054`, `ME:2663` | sim, `ME:1719`, `ME:2744` | 2/1 |
| DB11 | Dia do previsto e intervalo já descontado? | batida/dia, 2 | T01/Q02, `escala/utils.py:2338` | 0 direto na chave | `ME:1399`, `ME:1485` | sim, `ME:3146`, `ME:3578` | 2/1 |
| DB12 | Em que dia ancorar os marcos de pontualidade? | batida/dia, 2 | T01/T05, tolerância T07 | 0 direto | `ME:2306`, `ME:2346`, `ME:2371`, `ME:2451`, `ME:2453`, `ME:2463` | sim, `ME:2470`, `ME:3856` | 6/1 |
| DB13 | Quando o vão herda o dia anterior? | batida/dia, 2 | `ME:2665` | 0/1/2, herança local | `ME:2691` | sim, `ME:2713`, `ME:2744` | 1/1 |
| DB14 | Dia do período para crédito, rubrica, evidência ou lavra? | batida/dia, 3 | B10 | 0/3, fallbacks | `ponto/management/commands/diff_calculador.py:244`, `ponto/services/credito_parcial.py:77`, `ponto/services/dia_pago.py:132`, `ponto/services/esmeril_espelho.py:179`, `:186`, `FM:1051` | sim em crédito, DiaPago e mensal, `FM:1237`, `FM:1425` | 6/5 |
| DB15 | Que marcas a fatia pode apurar na virada? | batida/dia, 2 | `FM:253`, B06/T01/E01 | 0/1/2, civil seleciona a fatia | `FM:253` | sim, `FM:393`, `FM:413` | 1/1 |
| DB16 | Qual dia governa o flip? | batida/dia, 2 | T01/T05/T13 | 0 direto antes das guardas | `ponto/services/flip_auto.py:63`, `:140` | sim, `ponto/services/flip_batida.py:47` | 2/1 |
| DB17 | Qual entrada pertence ao turno escolhido para justificar? | batida/dia, 2 | T01, opção por data em `templates/ponto/justificativa_form.html:27` | 0 direto | `ponto/views.py:1633` | sim, `ponto/services/justificativa.py:188` | 1/1 |
| DB18 | Houve marca apurável nos sete dias de silêncio? | batida/dia, 2 | B06 e `chamados/services/limbo_folgas.py:145` | 0/1, bordas civis | `chamados/services/limbo_folgas.py:158` ×2 | sim, `ponto/management/commands/detectar_ausencias.py:761`, `:795` | 2/1 |
| DB19 | Plantio caiu fora do raio físico? | batida/dia, 2 | `chamados/services/passivo_validado.py:593` | 0/1, geometria | `chamados/services/passivo_validado.py:605` | sim, desfaz em `:607` | 1/1 |
| DB20 | Qual borda física cerca o par completo? | batida/dia, 2 | `ponto/management/commands/detectar_par_relampago.py:181`, dia por T14 | 1/2, usa a chave julgada | `ponto/management/commands/detectar_par_relampago.py:181` | não no ramo que usa a borda, `:260` → `ponto/services/par_relampago_na_lista.py:159`, `:328`, `:511` | 1/1 |
| DB21 | Qual dia civil a invalidação acrescenta? | batida/dia, 1 | `FM:1892`, composição B08 | 0, conversão civil | `FM:1892` ×2 | sim, `FM:2273`, `FM:2283` | 2/1 |
| DB22 | Como datar amostra sintética do oráculo sem dia? | batida/d

[truncado em 20000 de 91171 caracteres]

## 06/12 18:52 · sessao 8c1f2f09e4bf · ORACULO-E6-43-DEFEITOS · leitura · origem=Code

RESUMO: achado 18 | proximo: conferir o contrato e validar as chaves por cadastro, ata e batidas | onde: app/docs/RELATO.md:646

# DOSSIE-ANTES-DO-CONSTRUTOR · ORACULO-E6-43-DEFEITOS

A obra é **INSTRUMENTO**, com vaga no aval `ORDEM-VIVA-0612-1845`. O dossiê segue abaixo como conteúdo de `r.md`, entregue em texto pela regra de só leitura. `app/docs/GRADE-MESTRA.md:303` · `app/docs/PROMPTS.md:3606` · `logs/ORACULO-E6-43-DEFEITOS/dossie_c1/q.md:1`

O relato arquivado registra **43 dias de defeito próprio em 16/11**, distribuídos em **17 de madrugada, 11 de pareamento posicional, 3 de corte por vão e 12 de pausa L-032**. O item 4 do aval ficou registrado na grade. A lista nominal dos 43 e o texto integral das duas fontes primárias, `V0/causas.md` e `espelho_verdade_na_brecha_1611.txt`, ficam [nao verificado]. O registro de 04/12 documenta a limpeza dos logs com mais de sete dias. `app/docs/RELATO-ARQUIVO.md:45487–45489` · `app/docs/PROMPTS.md:2446,3476` · `app/docs/GRADE-MESTRA.md:303`

## 1. Mapa das quatro classes

A entrada comum é `InsumosDoDono.__init__`. Ele lê timestamps locais de `batidas_apuraveis`, com margem de 12 h antes da janela e 14 h depois, e chama `minutos_do_oraculo(ts)` sem `pares` nem `envelopes`. O mesmo objeto já lê `turnos_do_colab` para julgar o **dono** da divergência. Essa leitura chega ao dono, enquanto o piso e o teto do E6 saem do ramo de timestamps. `app/ponto/management/commands/e6_oraculo.py:128–159,182–195,328–330,359–378` · `app/docs/LEIS.md:76`

| Classe de 16/11 | Onde o E6 erra | Lei e autoridade que responde | Re-deriva pela LEI-AKITA 2? |
|---|---|---|---|
| **Madrugada no dia do turno · 17** | `minutos_do_oraculo` usa a data civil da primeira marca do bloco. O ramo de pares já aceita o dia fornecido como terceiro elemento. `app/ponto/calculador/nucleo.py:119–145,239–243` | **L-085** e **L-020**. Ler `turnos_do_colab().data_turno`. `_data_do_turno` resolve a véspera pelo envelope do turno e `_mk` publica o dia. `app/docs/LEIS.md:71,117` · `app/core/juizes.py:215–216` · `app/ponto/turnos.py:255,292–325` | **Sim.** A chave civil volta a decidir o pertencimento que `turnos_do_colab` já entrega. `CLAUDE.md:14–16` · `app/ponto/calculador/nucleo.py:123–141,240–242` |
| **Pareamento posicional · 11** | `minutos_do_oraculo` fecha marcas adjacentes e descarta a última quando o bloco é ímpar. `app/ponto/calculador/nucleo.py:244–251` | **L-087**, célula soberana **L-020** e **BUG-144**. Ler `turnos_do_colab` / `parear_turnos` com os papéis da ata lidos de `periodos_do_dia`. **L-115** dá à última marca o papel de saída na hipótese específica de pausa fechada, pela resposta de `_borda_posicional` lida pelo realizado. `app/docs/LEIS.md:71,119,153` · `app/docs/TICKETS.md:1006` · `app/core/juizes.py:216,1222` · `app/ponto/turnos.py:621,705–715,1177,1906–1910` | **Sim.** A sequência substitui os papéis e os pares julgados pela casa. O núcleo já tem um caminho que recebe os pares e faz a soma. `CLAUDE.md:14–16` · `app/ponto/calculador/nucleo.py:64–85,109–159,249–251` |
| **Corte por vão · 3** | `minutos_do_oraculo` corta com gap ≥ 8 h se o bloco acumulado é par, gap > 14 h ou vão acumulado > 14 h. Se o bloco cortado é ímpar, marca `cortes`. Sem envelope, a guarda do meio do vão sai com `False`. `app/ponto/calculador/nucleo.py:177–195,219–230` | Ler `turnos_do_colab` / `parear_turnos`. No fecho, o juiz usa o teto da jornada declarada mais 4 h, com envelope de 26 h na falta de bordas válidas e na exceção das duas pontas da **L-084**. A guarda de continuidade perto de marco de intervalo tem condições próprias. `app/core/juizes.py:216` · `app/ponto/turnos.py:65–89,390,1349–1362,1428–1460` · `app/docs/LEIS.md:116` · `app/docs/PROMPTS.md:1484,1486` | **Sim.** O E6 redetermina a separação com limiares próprios. O CSV carimba que o corte produziu um bloco ímpar, mas o carimbo sozinho deixa [nao verificado] qual dos três testes disparou e qual é o minuto correto. `CLAUDE.md:14–16` · `app/ponto/calculador/nucleo.py:219–230` · `app/ponto/management/commands/e6_oraculo.py:395–404` |
| **Pausa curta com pré-assinalação · 12** | `minutos_do_oraculo` retira do piso todo vão entre pares adjacentes. `diferenca_e_a_janela_declarada` só exclui o dia se o delta inteiro equivale à janela carimbada, com tolerância de 10 min. Com janela de 60 min e vão de 14 min, o delta de 46 min passa ao comparador. `app/ponto/calculador/nucleo.py:249–257` · `app/ponto/management/commands/e6_oraculo.py:215–239,350–365` | **L-032** e **L-020**. Ler `intervalos_do_turno`, que distingue pausa marcada de descanso reconhecido pelo piso de 15 min, e `realizado_dos_turnos`, que aplica a janela fixa cadastrada quando cabe e carimba o desconto. `intervalo_cadastrado` é o leitor do cadastro. A autoridade para o cadastro é a própria escala do dia. `app/docs/LEIS.md:71,80` · `app/core/juizes.py:224,1216–1222` · `app/ponto/juiz_batida.py:109–128` · `app/ponto/turnos.py:482–529,739–749` | **Sim**, na derivação da pausa que reduz o piso. O comparador já lê `realizado_janela_descontada` publicado pelo espelho. `CLAUDE.md:14–16` · `app/ponto/calculador/nucleo.py:249–257` · `app/ponto/services/espelho.py:837` · `app/ponto/management/commands/e6_oraculo.py:236–239` |

## 2. Censo por classe

Datas em 2026. As saídas publicam o dono R1 e, em outra coluna, a origem da paridade. Os scripts suprimem os horários das batidas na listagem e preservam sua contagem. Por isso o censo usa **assinatura de pausa** e **carimbo de corte** como evidências distintas. `app/ponto/management/commands/e6_oraculo.py:401–404,442–451` · `logs/REMEDE-R1-0612/c11/script.py:17–26` · `logs/REMEDE-R1-0612/c12/script.py:17–26`

| Rodada | Pausa L-032 por assinatura | Corte carimbado | Total registrado para a obra |
|---|---|---|---:|
| **06/12 · comp. 11** | **col252** em 09, 10, 11, 13, 17, 18 e 19/11. `logs/REMEDE-R1-0612/c11/s.r:34–40` | **col909** 11/11, `831 / 245 / 374` min, `FORA`. **col922** 02/11, `419 / 282 / 479`, `faixa`. Ordem dos valores: espelho, piso, teto. `logs/REMEDE-R1-0612/c11/s.r:51,54` | **9** · `app/docs/RELATO.md:646` |
| **06/12 · comp. 12 parcial** | **col252** em 23, 24, 25, 26 e 27/11 e 01, 03 e 04/12. `logs/REMEDE-R1-0612/c12/s.r:28–35` | **col218** 01/12, `421 / 381 / 632` min, `faixa`. `logs/REMEDE-R1-0612/c12/s.r:27` | **9** · `app/docs/RELATO.md:646` |
| **04/12 · comp. 10** | **col252** em 23, 24, 25 e 28/09 e 01, 02, 06 e 09/10. `logs/REMEDE-FIM-DE-FESTA-0412/r1_dono_20261204.txt:14–21` | Zero no recorte atribuído. `logs/REMEDE-FIM-DE-FESTA-0412/dono_obra/r.md:8–28` | **8** · `app/docs/RELATO.md:1508` |
| **04/12 · comp. 11** | **col252** em 09, 10, 11, 13 e 17/11. `logs/REMEDE-FIM-DE-FESTA-0412/r1_dono_20261204.txt:58–62` | **col909** 11/11 e **col922** 02/11. `logs/REMEDE-FIM-DE-FESTA-0412/r1_dono_20261204.txt:75,78` | **7** · `app/docs/RELATO.md:1508` |

**O que mudou entre as rodadas.** Os **15 de 04/12** são 13 por assinatura de pausa e 2 por carimbo. A comp. 11 manteve as mesmas 37 chaves ESTRUTURA. `col252` em 18 e 19/11 já estava na saída de 04/12 como candidatura e entrou na conta de 06/12 pela assinatura. A comp. 12 só aparece na rodada de 06/12. A causa por chave dos casos novos de `col252` fica [nao verificado]. `logs/r1remede/r1_sem_dono_20261204.md:15–17,84–85` · `logs/REMEDE-R1-0612/dono_15/dono_obra.md:24,127` · `app/docs/RELATO.md:645–646`

**Classes históricas ausentes do recorte de 18.** Madrugada e pareamento posicional têm zero atribuições explícitas nesse recorte. O desaparecimento na frota fica [nao verificado]. O complemento de 04/12 já trazia `col112` 21 e 22/10 e `col746` 24/09 como candidatos a pareamento. A leitura dos 15 sem dono aponta pareamento ou corte para `col114` 15/11, `col130` 29/10, `col220` 10/11, `col874` 22/10 e `col996` 10/11, e assinatura de pausa para `col202` 26/11. O nexo por chave fica [nao verificado]. O pedido `dono_15/q.md` trata dos 15 sem obra dona do R1, universo distinto dos 15 atribuídos ao instrumento em 04/12. `app/docs/BACKLOG.md:829` · `logs/REMEDE-R1-0612/dono_15/q.md:1–3` · `logs/REMEDE-R1-0612/dono_15/r.md:7–29` · `app/docs/RELATO.md:646,1508`

## 3. Leitores e chamadores

| Leitor | O que lê ou chama |
|---|---|
| **Placar R1 e ESTADO** | `Command.handle` publica tabela e CSV. R1 lê a fonte declarada `logs/r1remede/r1_dono_*.txt`. `gerar_estado._medido_em` extrai a data do nome do arquivo, e o placar mantém o número em campo próprio. Isso permite que a data indique 04/12 enquanto a prosa do número ainda cite 24/11. O painel E6 no ESTADO também lê `logs/e6_placar.json`. `app/ponto/management/commands/e6_oraculo.py:425–451` · `app/core/placar_estrutural.py:126–136` · `bin/gerar_estado.py:32–58,79–85,146` · `app/docs/RELATO.md:647,1494` |
| **`dono_da_divergencia`** | `InsumosDoDono.dono` passa horas do E6, aberto com órfã real, cadastro do dia, fase lavrada e Cadastro × Realidade. O juiz consulta a paridade das horas do E6 após as guardas de cadastro e de batida fora de turno. `app/ponto/management/commands/e6_oraculo.py:53,98–110,182–212` |
| **Consumidores do dono** | Pautas discordantes, lavra Cadastro × Realidade, lista do teto, censo de fase, férias com batida e lista do admin C5/C11 e resolução de dono. `app/ponto/management/commands/pautas_discordantes.py:70,118` · `app/ponto/services/cxr_na_lista.py:56,103` · `app/ponto/services/teto_na_lista.py:46,86` · `app/ponto/management/commands/censo_fase_12x36.py:280–289` · `app/ferias/management/commands/listar_ferias_com_batida.py:31,57` · `app/escala/services/cadastro_realidade.py:219–242,533–597,1194–1227` |
| **REMEDE** | 04/12 chamou o comando nas comps. 10 e 11. 06/12 chamou nas comps. 11 e 12, uma execução por competência, com tabela e CSV da mesma chamada. `app/docs/BACKLOG.md:838,2341` · `logs/REMEDE-FIM-DE-FESTA-0412/c10/script.py:8–26` · `logs/REMEDE-R1-0612/c11/script.py:8–26` · `logs/REMEDE-R1-0612/c12/script.py:8–26` |
| **Calculador e DIFF** | Leem o núcleo compartilhado com `pares=`. `app/ponto/calculador/periodo.py:350` · `app/ponto/calculador/alimentacao.py:518–523` · `app/ponto/management/commands/diff_calculador.py:413` |
| **Selos** | Origem em batidas apuráveis e derivação num sítio, dia de turno com par fornecido, corte, janela declarada, ausência de lavratura, precedência do dono e cadência do R1. `app/ponto/tests/test_e6_oraculo_le_a_retratacao.py:51–62` · `app/ponto/tests/test_e6_oraculo_julga_impar.py:110–130,151–184` · `app/ponto/tests/test_e6_turno_nao_cresce_sem_fim.py:83–118` · `app/ponto/tests/test_e6_janela_declarada_nao_e_divergencia.py:90–114,126–174` · `app/ponto/tests/test_e6_nao_lavrado_nao_e_zero.py:35–65` · `app/core/tests/test_l114_placar_papel_e_termometro.py:51–77` |

## 4. Casos RED descritos

A comparação abaixo usa a função pura do E6 em memória e os resultados legais documentados nos selos ou no relato. As reproduções nominais dos três cortes de 06/12 ficam [nao verificado], pois os recortes trazem contagem e carimbo, mas omitem as marcas e a célula. `app/ponto/calculador/nucleo.py:42,219–258` · `logs/REMEDE-R1-0612/c11/script.py:23–26` · `logs/REMEDE-R1-0612/c12/script.py:23–26`

- **Madrugada · col382.** Cadastro da véspera `23:50–07:50`. Marcas de 01/10 `01:01:26` e `07:50:17`. O E6 puro põe **408,85 min em 01/10**. O juiz dá o par a **30/09** pela L-085. Controle do selo: saída às `12:00` excede o envelope da véspera e fica em 01/10. `app/ponto/tests/test_o195_dia_do_turno_por_envelope.py:55–75` · `app/ponto/calculador/nucleo.py:240–251` · `app/docs/LEIS.md:117`
- **Pareamento posicional · col600 em 02/09.** A ata dá a `21:00` o papel de saída. Marcas `12:38`, `17:00`, `21:00`. O E6 fecha `12:38–17:00` e dá **262 min**. A resposta documentada pelo marco fecha `12:38–21:00` e dá **502 min**. Os demais marcos do cadastro ficam [nao verificado]. Controle da BUG-144 e da L-115: última E solta sem pausa fechada continua fora da soma. `app/ponto/calculador/nucleo.py:64–76,244–251` · `app/docs/LEIS.md:119,153` · `app/ponto/tests/test_bateria_lavratura.py:1454–1456`
- **Corte por vão · cenário sintético.** Cadastro `07:00–21:30`, com pausa fixa `12:00–13:00`. Marcas `07:00`, `12:00`, `13:00`, `21:30`. Na última marca o gap é 8h30 com três marcas acumuladas. O vão total é 14h30 e dispara o corte. O E6 dá **300 min** e carimba o dia. Pelo teto da casa, a jornada declarada dá **18h30 de limite** ao fecho. Com a saída vinculada ao turno e a pausa marcada, o esperado é **810 min**. Controle existente do juiz: o par de 21h27 de `col879` excede o teto de 13 h do caso e fica aberto. `app/ponto/calculador/nucleo.py:219–230,240–251` · `app/ponto/turnos.py:73–89,739–749,1428–1460` · `app/ponto/tests/test_h_portao_teto_do_dia.py:28–42`
- **Pausa L-032 · col252 em 21/08, caso do selo.** Cadastro `07:00–17:00`, pausa fixa `12:00–13:00`. Marcas `06:59:50`, `12:40:52`, `12:55:12`, `17:05:35`. O E6 puro dá **591,42 min**, retirando o vão de **14m20s**. O selo do realizado espera **546 min** com **60 min** de janela carimbada. Controle: intervalo livre sem pausa reconhecida dá **606 min** e carimbo zero. `app/ponto/tests/test_pausa_zero_guarda_le_o_mesmo.py:91–98,147–153,175–188` · `app/ponto/calculador/nucleo.py:249–257` · `app/docs/LEIS.md:80`

## 5. Rascunho do CONTRATO-DE-INSTRUMENTO

1. **Quem chama.** A sessão chama o E6 pelo REMEDE, uma vez por competência aberta, semanalmente e após pouso de cálculo. `app/docs/LEIS.md:154` · `logs/REMEDE-R1-0612/aval_remede_r1_0612_1320.txt:1`
2. **Quem espera.** O leitor do R1 aguarda tabela, CSV e `rc_sombra` da mesma rodada. A esteira segue durante a espera pela sombra carimbada. `logs/REMEDE-R1-0612/cadeia.sh:8–17` · `logs/REMEDE-R1-0612/aval_remede_r1_0612_1320.txt:1`
3. **Falha e limite.** Usar o limite de 2.400 s registrado no REMEDE. Tratar timeout, `rc_sombra` diferente de zero, erro de espelho ou total incompatível como medição incompleta. A ausência de lavratura tem contador próprio. `logs/REMEDE-R1-0612/cadeia.sh:9–11` · `app/ponto/management/commands/e6_oraculo.py:315–319,342–347,406–408,425–439`
4. **Medida.** Conferir os donos contra o total e o CSV, com diferença esperada **zero**. Cobrar os vereditos legais nos quatro REDs e medir o R1 pela cadência da L-114. `app/ponto/management/commands/e6_oraculo.py:425–451` · `logs/REMEDE-R1-0612/c12/script.py:17–22` · `app/docs/LEIS.md:154`
5. **Quem desliga.** No rascunho, a sessão encerra a rodada ao colher a saída ou constatar falha. Suspender o termômetro obrigatório depende de corte explícito do Ronald. Corte de desligamento vigente [nao verificado]. `app/docs/PISTA.md:174–180` · `app/docs/LEIS.md:154` · `app/config/crons.py:1082–1093`

## 6. Perguntas de lei

**0 — Abre pela lei dos quatro casos.** L-085 e L-020 respondem o pertencimento. L-087, BUG-144 e L-115 respondem os papéis e a borda posicional. A L-084 e os cortes de 26/10 respondem o teto do fecho. L-032 responde a pausa cadastrada. Batidas, ata e cadastro ausentes nas saídas são pendências de evidência. O contrato segue como pré-requisito registrado. `app/docs/LEIS.md:71,80,116–119,138,153` · `app/docs/TICKETS.md:1006` · `app/docs/PROMPTS.md:1484–1486` · `app/docs/GRADE-MESTRA.md:303` · `CLAUDE.md:174–184`

**1 — Se o contrato mudar o significado do número publicado, qual comparação continua sendo o R1 em série histórica?** A **L-002** não responde porque fixa a autoridade do fato, sem definir o destino da série baseada em batidas cruas. A **L-114** não responde porque fixa papel, cadência e destino dos achados, sem definir o insumo do piso. O corte anterior do oráculo independente não responde porque descreve o instrumento anterior à obra dos 43. O aval de 16/11, no registro disponível, encaminha o item 4 para a grade sem explicitar essa transição. A pergunta vale para eventual troca do significado da série e não muda os quatro vereditos legais acima. `app/docs/LEIS.md:60,138,154` · `app/docs/PROMPTS.md:351,2446` · `app/ponto/calculador/nucleo.py:177–180` · `app/docs/GRADE-MESTRA.md:303`

## 06/12 18:51 · sessao ec34657c313f · MOTOR-LE-O-TURNO · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: recompor, certificar e pousar PAR-PELO-TURNO | onde: logs/PAR-PELO-TURNO/PROXIMO.md:2-4

=== BRIEF ===

**1. DEPENDÊNCIA — HEAD `d24cb5ff4149eb59c9cf739b6225caffcfbb0f6d`**

- **DIA-DA-BATIDA-JUIZ-UNICO está pousada.** Confirmei que o merge `0747ffc92` é ancestral do HEAD solicitado. O deploy foi registrado em 05/12 às 18:24. `app/docs/BACKLOG.md:1910`; `app/docs/RELATO.md:162`.
- **PAR-PELO-TURNO ainda não pousou.** A matriz RED foi aceita em 22 de 22 classes na cópia `56dd88bac`, que não é ancestral do HEAD solicitado. CATRACA, DIA, RAZAO, E4B e OS6 já estão no HEAD. Falta recompor a PAR sobre essa base, incluindo `app/ponto/turnos.py`, aplicar a cura pela matriz e passar por RED-CERTO, mutantes, suíte inteira, DIFF de sombra e opus final antes do pouso. `app/docs/RELATO.md:2008`; `app/docs/RELATO.md:957`; `app/docs/RELATO.md:162`; `app/docs/RELATO.md:788`; `app/docs/RELATO.md:503`; `app/docs/RELATO.md:307`; `logs/PAR-PELO-TURNO/DOSSIE/dossie_d2.md:64-70`; `logs/PAR-PELO-TURNO/PROXIMO.md:2-4`.

**DEPENDENCIA-PUXA** — `PUXA MOTOR-LE-O-TURNO -> PAR-PELO-TURNO`. O pré-requisito herda a vez porque a fatia 1 precisa da geometria e da atribuição de dia da PAR na base de `app/ponto/turnos.py`. `.claude/skills/fila-e-dossie/SKILL.md:35`; `logs/MOTOR-LE-O-TURNO/DOSSIE/r.md:3`; `logs/MOTOR-LE-O-TURNO/PROXIMO.md:9`.

travada por: PAR-PELO-TURNO

=== FIM BRIEF ===

## 06/12 18:44 · sessao bb28b7eebb56 · MOTOR-LE-O-TURNO · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: levar :2691 ao Code como PAREI ! e encaminhar os 13 sítios cobertos à fatia 1 PAR | onde: app/ponto/motor_calculo_v2.py:2691

## Aval de motor

O aval está na linha **MOTOR-LE-O-TURNO**. Na cópia, `BACKLOG.md:2447` é `COMBOIO-1911-D` e `DP-LOTE-SEM-TRAVA` está em `:2448`. A trava é literal: “ponto/motor_calculo_v2.py: so com aval explicito do Ronald.” `app/docs/BACKLOG.md:2447`, `app/docs/BACKLOG.md:2448`, `app/docs/BACKLOG.md:2490`, `CLAUDE.md:119`.

Trechos literais do aval registrado no `BACKLOG.md`:

> “padrao=juiz unico; aval motor so ESTE escopo”
>
> “motor e DiaPago leem par e dia SO de core/juizes.py::turnos_do_colab.”
>
> “FATIA 1 PAR: MOTOR-PASSA-O-TURNO-A-VOLTA (573), col882 TURNO-ABERTO-DIA-CHEIO, JUIZ-DO-PAR-DUAS-ENTRADAS.”
>
> “RED casos pela regra antes; DIFF 10+11 por dono; exportada so Pauta DP; col865 com o DP.”

`app/docs/BACKLOG.md:2490`. O `PROMPTS.md` registra o mesmo aval em 07/11 às 08:15. No código, `core/juizes.py` aponta `ponto/turnos.py::turnos_do_colab` como autoridade da pertença da batida. `app/docs/PROMPTS.md:1941`, `app/core/juizes.py:216`.

Apliquei o aval à **leitura do par e do dia julgados**. A ordem das 18:45 põe na fatia 1 os sítios do anexo que passam nessa conferência, inclusive leitores de dia. A volta do intervalo já está nomeada na fatia 1, a pontualidade foi remetida à obra e o dia do par tem complemento próprio. A linha `MOTOR-LE-O-TURNO-INSTRUMENTO` registra a medição por AST. `app/docs/PROMPTS.md:3606`, `app/docs/BACKLOG.md:945`, `app/docs/PROMPTS.md:3160`, `app/docs/PROMPTS.md:2928`, `app/docs/BACKLOG.md:2100`, `app/docs/BACKLOG.md:2491`.

O `RELATO-ARQUIVO.md` registra a colheita do `DOSSIE` e a localização do `PROXIMO.md`. O conteúdo desses dois arquivos e do original `logs/motor_turno/aval.txt`, a identidade Git da cópia e os efeitos em produção ficam [nao verificado]. `app/docs/RELATO-ARQUIVO.md:58620`, `app/docs/PROMPTS.md:1941`.

## Conferência dos 14 sítios

**Feriado** na última coluna significa arquivo em comum no escopo registrado de `FERIADO-L097-HERANCA-D1`, preservada em voo pela ordem das 18:45. O relato registra a etapa em curso como prova e frota, com **diff de produção zero**. Edição concorrente do motor nessa etapa [nao verificado]. `app/docs/BACKLOG.md:2299`, `app/docs/PROMPTS.md:3606`, `app/docs/RELATO.md:646`, `app/docs/RELATO.md:659`.

| Sítio e função | O que muda | Cabe no aval? | Arquivo comum com outra obra em voo? |
|---|---|---|---|
| `app/ponto/motor_calculo_v2.py:626` `_periodos_pelo_marco` | Escolher as células de ata pelo dia atribuído às marcas apuráveis. `periodos_do_dia` segue lendo a ata da célula escolhida. `:645`, `:659`, `:664`. | **SIM** — “motor e DiaPago leem par e dia SO de core/juizes.py::turnos_do_colab.” `app/docs/BACKLOG.md:2490`. | Feriado. |
| `app/ponto/motor_calculo_v2.py:734` `_periodos_pelo_marco` | Na substituição pela ata, retirar os pares do dia julgado. No mensal, tratar a chave ausente pelo julgamento do par. O caminho avulso tem degradação civil documentada. `:727`, `:730`, `:2594`. | **SIM** — “motor e DiaPago leem par e dia SO de core/juizes.py::turnos_do_colab.” Há antecedente explícito para o filtro de períodos. `app/docs/BACKLOG.md:2490`, `app/docs/BACKLOG.md:1882`. | Feriado. |
| `app/ponto/motor_calculo_v2.py:735` `_periodos_pelo_marco` | Retirar os intervalos pela mesma atribuição usada para os pares substituídos pela ata. `:730`, `:734`, `:735`. | **SIM** — “motor e DiaPago leem par e dia SO de core/juizes.py::turnos_do_colab.” O antecedente nomeia também o filtro de intervalos. `app/docs/BACKLOG.md:2490`, `app/docs/BACKLOG.md:1882`. | Feriado. |
| `app/ponto/motor_calculo_v2.py:1054` `MotorBase._dia_do_turno_do_par` | Entregar o dia julgado da entrada crua à janela de HE quando faltar a chave no mensal. O **SIM** cobre essa integração; o cálculo genuinamente avulso tem degradação civil declarada. `:1043`, `:1047`, `:1719`. | **SIM** — “dia do par = juiz do turno (L-085)”. O corte da janela tem escopo próprio: “so na ancora da janela de HE”. `app/docs/PROMPTS.md:2928`, `app/docs/CORTES.md:653`. | Feriado. O auxiliar também serve ao feriado no avulso. `app/ponto/motor_calculo_v2.py:3105`, `app/ponto/motor_calculo_v2.py:3559`. |
| `app/ponto/motor_calculo_v2.py:1399` `MotorBase._previsto_do_dia` | Passar o dia julgado aos chamadores de período que hoje entregam um instante; usar esse dia na consulta do previsto e do piso de intrajornada. `:1425`, `:2078`, `:3076`, `:3146`. | **SIM** — “motor e DiaPago leem par e dia SO de core/juizes.py::turnos_do_colab.” A mudança coberta é a chave da consulta. `app/docs/BACKLOG.md:2490`, `CLAUDE.md:125`. | Feriado. |
| `app/ponto/motor_calculo_v2.py:1485` `MotorBase._intervalo_descontado_no_dia` | Consultar, pelo dia julgado, quanto intervalo o previsto daquele período já deduziu. `:1499`, `:2056`, `:3151`, `:3578`. | **SIM** — “motor e DiaPago leem par e dia SO de core/juizes.py::turnos_do_colab.” A leitura da grade continua em `intervalo_declarado_do_dia`. `app/docs/BACKLOG.md:2490`, `app/ponto/motor_calculo_v2.py:1494`. | Feriado. |
| `app/ponto/motor_calculo_v2.py:2306` `MotorBase._julgar_pontualidade` | Carregar os marcos de pontualidade pelo dia julgado, hoje tirado de `e.date()`. `:2276`, `:2301`, `:2306`. | **SIM** — “pontualidade->MOTOR-LE-O-TURNO” e “motor e DiaPago leem par e dia SO de core/juizes.py::turnos_do_colab.” `app/docs/PROMPTS.md:3160`, `app/docs/BACKLOG.md:2490`. | Feriado. |
| `app/ponto/motor_calculo_v2.py:2346` `MotorBase._julgar_pontualidade` | Ancorar o instante previsto de entrada no dia julgado, antes de medir a diferença. `:2344`, `:2346`, `:2350`. | **SIM** — “pontualidade->MOTOR-LE-O-TURNO”. `app/docs/PROMPTS.md:3160`, `app/docs/BACKLOG.md:2490`. | Feriado. |
| `app/ponto/motor_calculo_v2.py:2371` `MotorBase._julgar_pontualidade` | Entregar o turno julgado à régua da volta do intervalo. Hoje a chamada recebe `e.date()`, marcos e pontas do período. `:2370`, `:2372`. | **SIM** — “O motor passa o turno a `escala/regua_defesa.py::cumpriu_a_volta_do_intervalo`”. É item literal da fatia 1. `app/docs/BACKLOG.md:945`, `app/docs/BACKLOG.md:2490`. | Feriado. |
| `app/ponto/motor_calculo_v2.py:2451` `MotorBase._julgar_pontualidade` | Na entrada de madrugada de turno que cruza, usar o dia de início já julgado. Hoje o ramo deduz a véspera pela hora da entrada. `:2440`, `:2450`, `:2454`. | **SIM** — “pontualidade->MOTOR-LE-O-TURNO” e “cauda = dia de inicio do plantao”. `app/docs/PROMPTS.md:3160`, `app/docs/BACKLOG.md:2490`. | Feriado. |
| `app/ponto/motor_calculo_v2.py:2453` `MotorBase._julgar_pontualidade` | No outro ramo do turno que cruza, usar o mesmo dia de início julgado como base para o marco de saída em D+1. `:2450`, `:2453`, `:2454`. | **SIM** — “pontualidade->MOTOR-LE-O-TURNO”. A obra cobre a origem do dia que ancora o marco. `app/docs/PROMPTS.md:3160`, `app/docs/BACKLOG.md:2490`. | Feriado. |
| `app/ponto/motor_calculo_v2.py:2463` `MotorBase._julgar_pontualidade` | No turno que não cruza, fixar o marco de saída no próprio dia julgado. Hoje vem da data civil da entrada crua. `:2441`, `:2463`, `:2465`. | **SIM** — “pontualidade->MOTOR-LE-O-TURNO”. `app/docs/PROMPTS.md:3160`, `app/docs/BACKLOG.md:2490`. | Feriado. |
| `app/ponto/motor_calculo_v2.py:2663` `MotorBase.calcular_mes` | Onde falta a entrada no mapa mensal, transportar ou recompor o dia do par pelo juiz antes do corte da competência. O ramo de herança vem depois. `:2663`, `:2665`, `:2713`. | **SIM** — “dia do par = juiz do turno (L-085)” e “motor e DiaPago leem par e dia SO de core/juizes.py::turnos_do_colab.” `app/docs/PROMPTS.md:2928`, `app/docs/BACKLOG.md:2490`. | Feriado, no mesmo laço mensal. `app/docs/BACKLOG.md:2299`. |
| `app/ponto/motor_calculo_v2.py:2691` `MotorBase.calcular_mes` | Rever a atribuição que sobrescreve o dia do par com `_prev_dj` depois do crivo do vão, da cobertura e da virada de vínculo. O predicado inclusivo está em `:2667`; a sobrescrita está em `:2691`. `:2665`, `:2670`, `:2678`, `:2688`. | **NÃO** — o aval específico destina a extração do predicado, com valor igual, ao `ACHADO-MOTORBASE-VAO-6H`. A borda exata tem fatia própria no mesmo ticket. Alterar a sobrescrita em `:2691` na PAR exige aval específico para esse efeito. `app/docs/PROMPTS.md:3481`, `app/docs/PROMPTS.md:3497`, `app/docs/PROMPTS.md:3498`, `app/docs/TICKETS.md:1205`. | Feriado, no mesmo laço. `VAO-DA-JORNADA-JUIZ` também compartilha o motor e está registrada como fatia da `ESMERIL-V2`, sem vez antes do 20/20. `app/docs/BACKLOG.md:2299`, `app/docs/BACKLOG.md:2359`, `app/docs/PROMPTS.md:3545`. |

Há também registro histórico de arquivo em comum com `PAR-PELO-TURNO`. O dossiê antigo a lista como pré-requisito, junto com `DIA-DA-BATIDA-JUIZ-UNICO`, cujo pouso está registrado. O diff e o estado de voo atuais da `PAR-PELO-TURNO` ficam [nao verificado]. `app/docs/RELATO-ARQUIVO.md:56044`, `app/docs/RELATO-ARQUIVO.md:58620`, `app/docs/BACKLOG.md:1910`.

## Listas para o Code

- **NÃO-CABE — `PAREI !` (1).** `app/ponto/motor_calculo_v2.py:2691`. Levar a sobrescrita do dia pelo ramo de herança para decisão explícita de escopo, com o ticket `ACHADO-MOTORBASE-VAO-6H` e seu aval próprio. `app/docs/PROMPTS.md:3497`, `app/docs/PROMPTS.md:3498`, `app/docs/PROMPTS.md:3606`.
- **CABE — fatia 1 PAR (13), em `app/ponto/motor_calculo_v2.py`.** `:626`, `:734`, `:735`, `:1054`, `:1399`, `:1485`, `:2306`, `:2346`, `:2371`, `:2451`, `:2453`, `:2463`, `:2663`. O escopo é transportar o par e o dia julgados às atas, à janela, à grade e à pontualidade, com os REDs e o DIFF por dono do aval. `app/docs/BACKLOG.md:2490`, `app/docs/PROMPTS.md:3160`, `app/docs/PROMPTS.md:3606`.

## 06/12 18:44 · sessao 09d561fa4220 · REMEDE-R1-0612 · leitura · origem=Code

RESUMO: achado 15 | proximo: Code registrar os enquadramentos por classe e conferir os nexos por chave | onde: app/docs/BACKLOG.md:2340

São **7 dias da competência 11 e 8 da competência 12 parcial**. A tabela final conta a obra que cobre o padrão de cada dia. O vínculo nominal é registrado como candidatura para os dois dias de `col112`. Nas demais chaves, o enquadramento é por mecanismo relatado ou por assinatura, com a causa exata [nao verificado]. `app/docs/RELATO.md:642,3430`, `app/docs/BACKLOG.md:829`, `c11_s.r:23–24,28–29,33,49,57`, `c12_s.r:24–26,36–40`.

**Rubrica comum aos 15:** minutos de trabalho do dia na comparação E6 × espelho. O comparador lê `minutos_realizados` e, se ausente, `pago_h`. A fonte usada em cada linha e a rubrica específica de folha ficam [nao verificado]. Nos quadros, **Esp. / piso / teto** estão em minutos e **Δ** é piso menos espelho. `app/ponto/management/commands/e6_oraculo.py:242–269,362–372,401–404,445–451`.

### Pareamento e agrupamento do E6 · 7 dias

**Obra** `ORACULO-E6-43-DEFEITOS`, via `EV-NA-BRECHA-1611`. O BACKLOG cita `col112` no complemento de pareamento posicional. Para as outras cinco chaves, o RELATO aponta pareamento ou corte do E6 frente ao juiz de turnos e à pausa declarada do realizado. A equivalência por chave com os defeitos da obra fica [nao verificado]. `app/docs/BACKLOG.md:829`, `app/docs/GRADE-MESTRA.md:303`, `app/docs/RELATO.md:3430,3444`.

**Origem no código.** O E6 passa só timestamps ao núcleo, que separa sequências pelo vão, usa a data da primeira marca como chave e soma pares pela posição. No espelho, a soma usa os turnos atribuídos ao dia pelo juiz e pode descontar a pausa declarada. `app/ponto/management/commands/e6_oraculo.py:149–154`, `app/ponto/calculador/nucleo.py:219–230,239–257`, `app/ponto/turnos.py:702–724,739–754`.

| Colab | Dia | Esp. / piso / teto | Δ | Sintoma | Fonte |
|---|---|---:|---:|---|---|
| col112 | 2026-10-21 | 546 / 838 / 838 | +292 | 2 batidas reportadas, piso acima do espelho | `c11_s.r:23` |
| col112 | 2026-10-22 | 541 / 835 / 835 | +294 | Mesmo padrão com 2 batidas reportadas | `c11_s.r:24` |
| col114 | 2026-11-15 | 499 / 440 / 499 | −59 | Feriado com 4 batidas reportadas, espelho igual ao teto | `c11_s.r:28` |
| col130 | 2026-10-29 | 335 / 672 / 730 | +337 | 1 batida civil no E6 e `n_batidas=4`, piso acima do espelho | `c11_s.r:29` |
| col220 | 2026-11-10 | 337 / 430 / 486 | +93 | 1 batida civil no E6 e `n_batidas=4`, piso acima do espelho | `c11_s.r:33` |
| col874 | 2026-10-22 | 667 / 383 / 383 | −284 | 3 batidas civis no E6 e `n_batidas=2`, espelho acima do teto | `c11_s.r:49` |
| col996 | 2026-11-10 | 443 / 1.026 / 1.116 | +583 | Dia em aberto, `n_batidas=6`, piso de 17h06 | `c11_s.r:57` |

### Pausa curta no E6 frente à janela declarada · 1 dia

**Obra por assinatura** `ORACULO-E6-43-DEFEITOS`, via `EV-NA-BRECHA-1611`. O E6 soma os pares posicionais, deixando o vão entre eles fora do piso. O realizado filtra pausas batidas pelo piso de 15 min e, nas condições do ramo de intervalo fixo, desconta a janela declarada. Os números são compatíveis com 12 min fora do piso do E6 e 60 min abaixo do teto no espelho. O intervalo cadastrado e o ramo executado ficam [nao verificado]. `app/docs/BACKLOG.md:829`, `app/docs/GRADE-MESTRA.md:303`, `app/ponto/calculador/nucleo.py:240–257`, `app/ponto/turnos.py:482–527,739–747`, `c12_s.r:24`.

| Colab | Dia | Esp. / piso / teto | Δ | Sintoma | Fonte |
|---|---|---:|---:|---|---|
| col202 | 2026-11-26 | 481 / 529 / 541 | +48 | Divergência de até 60 min com 4 batidas reportadas | `c12_s.r:24` |

### E6 zero e espelho com trabalho na mesma data · 5 dias

**Obra por assinatura** `MOTOR-LE-O-TURNO`. O complemento cobre o E6 sem minutos na chave em que o espelho tem realizado positivo. O E6 consulta sua soma pela data e assume zero quando a chave não tem valor. O espelho consulta `turnos_do_colab` e soma pelo `data_turno`, que pode ser o da véspera. O dia efetivo de cada par e a fonte do número do espelho ficam [nao verificado]. `app/docs/BACKLOG.md:2490`, `app/ponto/management/commands/e6_oraculo.py:331–350,370–372`, `app/ponto/calculador/nucleo.py:239–251`, `app/ponto/services/espelho.py:614–619,683–684`, `app/ponto/turnos.py:292–325,702–704`.

| Colab | Dia | Esp. / piso / teto | Δ | Sintoma | Fonte |
|---|---|---:|---:|---|---|
| col218 | 2026-11-21 | 98 / 0 / 0 | −98 | Em aberto, 3 batidas civis no E6 e `n_batidas=0` | `c12_s.r:25` |
| col218 | 2026-11-30 | 91 / 0 / 0 | −91 | Em aberto, 3 batidas civis no E6 e `n_batidas=0` | `c12_s.r:26` |
| col272 | 2026-12-03 | 252 / 0 / 0 | −252 | Em aberto, contagem civil e `n_batidas` em zero | `c12_s.r:36` |
| col601 | 2026-11-22 | 576 / 0 / 0 | −576 | `trabalhou`, contagem civil e `n_batidas` em zero | `c12_s.r:39` |
| col857 | 2026-11-28 | 303 / 0 / 0 | −303 | `trabalhou`, 1 batida civil no E6 e `n_batidas=0` | `c12_s.r:40` |

### Espelho acima do envelope do E6 com dois registros · 2 dias

**Obra por assinatura** `O54 · ESPELHO-VERDADE`, E3-geometria. O complemento cobre a diferença entre turnos somados, turnos exibidos e pares do E6. O teto é o envelope dos grupos do próprio E6. Do outro lado, `realizado_dos_turnos` soma os turnos do dia e o espelho publica esse valor. Para as duas chaves, a composição dos turnos e a origem exata da diferença ficam [nao verificado]. O registro de `INTERMITENTE-SEM-CONVOCACAO` para `col348` é de 11/10. O vínculo com 21/11 fica [nao verificado]. `app/docs/BACKLOG.md:1507,2534`, `app/ponto/calculador/nucleo.py:239–251`, `app/ponto/turnos.py:702–754`, `app/ponto/services/espelho.py:802–808`.

| Colab | Dia | Esp. / piso / teto | Δ | Sintoma | Fonte |
|---|---|---:|---:|---|---|
| col348 | 2026-11-21 | 750 / 694 / 694 | −56 | `folga`, 2 batidas reportadas, espelho 56 min acima do teto | `c12_s.r:37` |
| col516 | 2026-11-29 | 667 / 245 / 245 | −422 | `trabalhou`, 2 batidas reportadas, espelho 422 min acima do teto | `c12_s.r:38` |

### Total por obra

| Obra | Dias dos 15 | Registro |
|---|---:|---|
| `ORACULO-E6-43-DEFEITOS` via `EV-NA-BRECHA-1611` | 8 | `app/docs/BACKLOG.md:829`, `app/docs/GRADE-MESTRA.md:303` |
| `MOTOR-LE-O-TURNO` | 5 | `app/docs/BACKLOG.md:2490` |
| `O54 · ESPELHO-VERDADE` / E3-geometria | 2 | `app/docs/BACKLOG.md:1507` |
| **SEM OBRA** | **0** | Cobertura por escopo nas três linhas acima. `app/docs/BACKLOG.md:829,1507,2490` |
| **Total** | **15** | `app/docs/RELATO.md:642` |

## 06/12 18:43 · sessao e4703e9c8bb3 · - · - · origem=Ronald (tmux)

Fechei as lacunas de Dinheiro nos caminhos estáticos abaixo. `Sim` inclui controle de escrita, aprovação ou retenção e as ações humanas explicitamente ligadas a essas portas. Aplicação e valores observados em produção ficam [nao verificado].

| IDs | Dinheiro | Cadeia ou término |
|---|---|---|
| B03, B05 | Sim | A classificação ou a presença de GPS governa o chamado e a oferta de recusa. A recusa retrata a marca e aciona recálculo. `app/ponto/services/geofence.py:269`, `:292`, `:361`, `app/chamados/services/fio.py:396`, `:802`, `app/chamados/services/acoes_chamado.py:277`, `app/ponto/registro_batida.py:374`, `app/ponto/services/fechamento.py:2173` |
| B04 | Sim, condicional | Selfie ausente pode abrir disputa. Disputa aberta impede materializar regularização confirmada. Seu fecho retoma o lote, que grava batidas. A resposta de escolha sobre foto, isoladamente, termina no fio. `app/api/views.py:456`, `:775`, `app/ponto/management/commands/marcar_foto_ausente_retro.py:74`, `:96`, `app/chamados/services/disputa_emissao.py:582`, `:676`, `app/chamados/services/regularizacao_ext.py:118`, `:228`, `:67`, `app/chamados/signals.py:135`, `app/chamados/services/materializacao.py:1817` |
| B13 | Sim | A guarda do marco altera o pareamento usado pelo motor para atraso e saída antecipada. A assinatura da ata também abre ou fecha cobrança de dia forte, cujo sinal julga a célula. `app/escala/utils.py:586`, `:632`, `app/ponto/motor_calculo_v2.py:3353`, `:3371`, `app/ponto/services/fechamento.py:1384`, `app/ponto/services/cluster_espurio.py:47`, `:74`, `:190`, `:196`, `app/chamados/signals.py:227` |
| B14, T14, DB20 | Não nos usos do par novo | A candidatura chega à decisão de lavrar snapshot e a manter as marcas. O ramo histórico que restaura a marca usa `dia_do_turno_da_batida`. O outro consumidor de T14 classifica uma prévia desfeita por rollback. `app/ponto/management/commands/detectar_par_relampago.py:178`, `:187`, `:244`, `:260`, `app/ponto/services/par_relampago_na_lista.py:159`, `:246`, `:327`, `:334`, `:482`, `:511`, `app/colaboradores/services/feriado_do_posto.py:418`, `:423`, `:483` |
| DB03 | Não no recorte estático | Os três chamadores de produção passam `pergunta=p`. O fallback civil depende de `pergunta is None`. `app/chamados/services/materializacao.py:236`, `:451`, `:452`, `:958`, `:1533` |
| DB22 | Não para os três fallbacks | O cálculo que lavra DiaPago passa dia da jornada nos pares e exclui períodos sem dia. Os fallbacks com instantes chegam aos comandos de comparação. `app/ponto/calculador/nucleo.py:110`, `:141`, `:241`, `app/ponto/calculador/alimentacao.py:92`, `:102`, `:146`, `:175`, `:518`, `:522`, `app/ponto/calculador/periodo.py:298`, `:350`, `app/ponto/services/fechamento.py:1478`, `:1488`, `app/ponto/management/commands/e6_oraculo.py:153`, `:403`, `app/ponto/management/commands/e6_piso_autopsia.py:91`, `:141` |
| Q09, TT11, C19 | Sim | Status e tarefa governam a oferta do Resolver. A ação envia veredito ou valida a hora, que materializa no espelho e no mensal. `app/colaboradores/services/calendario.py:125`, `:130`, `:163`, `:791`, `:903`, `app/templates/colaboradores/partials/_calendario_grade.html:145`, `app/templates/ponto/partials/_veredito_dia.html:15`, `:43`, `app/ponto/views.py:3567`, `:3583`, `app/ponto/services/veredito_celula.py:236`, `:310`, `app/chamados/services/materializacao.py:1630`, `app/ponto/portas/celula.py:1130` |
| T11 | Sim | Geometria escolhe motor que apura e grava mensal. `app/escala/servico_jornada.py:163`, `app/ponto/motor_calculo_v2.py:3939`, `:3964`, `app/ponto/services/fechamento.py:413`, `:1384` |
| T12 | Não nos fluxos rastreados | Motor lê hora, tipo e falta do marco. A cor de gravidade também alimenta o detector cujo ramo termina em snapshot e trilha de manutenção. `app/escala/utils.py:327`, `:1191`, `app/ponto/motor_calculo_v2.py:3356`, `:3371`, `app/ponto/management/commands/detectar_par_relampago.py:102`, `:187`, `:260`, `app/ponto/services/par_relampago_na_lista.py:159`, `:511` |
| D04 | Tela de folha, sem caminho medido para cálculo ou export | A anotação produz o rótulo nos templates de rescisão. `app/colaboradores/services/desligamento.py:113`, `app/folha/views_rescisao.py:55`, `app/templates/folha/_rescisao_lista.html:12`, `app/templates/folha/_rescisao_posicao.html:9` |
| A08 | Sim | Abre chamado com `data_inicio`, chave forte que o sinal usa para lavrar a célula. `app/ponto/utils.py:89`, `:103`, `:123`, `app/chamados/catalogo/modulos.py:123`, `app/chamados/juizes.py:116`, `app/chamados/signals.py:227`, `app/ponto/services/cartorio.py:2037`, `app/ponto/portas/celula.py:1130` |
| A09 | Sim | Afastamento consultado decide a emissão de cobrança no cartório. `app/ponto/services/afastado_avisa.py:39`, `app/ponto/services/cartorio.py:1465`, `:1920`, `:1972`, `:2037`, `app/ponto/portas/celula.py:1130` |
| A10, A11, A12 | Sim | Saldo e venda governam a gravação do agendamento. O status do período é gravado e seleciona o período para materializar outro agendamento. O export consulta os gozos para retenção. `app/ferias/services.py:393`, `:399`, `:538`, `:544`, `:547`, `:764`, `:786`, `app/folha/export.py:507`, `:988` |
| A14 | Não no fluxo do aviso | A antecedência preenche `aviso_emitido`. A seleção financeira da janela usa datas e exclusão de canceladas. `app/ferias/services.py:53`, `:566`, `:584`, `:717`, `:729`, `:781`, `app/folha/export.py:507` |
| C04 | Sim | Permissão antecede aprovação de exceção, que registra batida. `app/chamados/views.py:422`, `:429`, `app/chamados/services/acoes_chamado.py:36`, `:51`, `app/ponto/registro_batida.py:212`, `app/ponto/services/fechamento.py:2173` |
| C09 | Não para os consumidores de SLA | A conclusão gera pauta, push e carimbo de escalonamento, cujo save sem transição é filtrado pelo sinal. `app/chamados/services/cobranca.py:256`, `:267`, `app/ponto/management/commands/escalonar_chamados_supervisao.py:97`, `:104`, `app/chamados/models.py:638`, `app/chamados/signals.py:200` |
| C13 | Sim | `--apply` lê o diagnóstico, filtra `fabrica_nao_rodou` e emite perguntas que podem materializar batida. `app/chamados/services/pergunta_no_app.py:244`, `:284`, `:289`, `app/chamados/management/commands/perguntar_chamados_sem_pergunta.py:20`, `:29`, `app/chamados/services/validacao.py:711`, `app/chamados/services/materializacao.py:1630` |
| C22 | Não no fluxo rastreado | Existência da pauta governa apenas escrever outra pauta ao DP. Mudança posterior humana de cadastro [nao verificado]. `app/chamados/services/fabrica_da_celula.py:317`, `:367`, `:369` |
| C29, C31 | Sim, condicional | A via escrita aciona evento da célula. O consumidor consulta lastro e conversa para fechar cobrança, cujo sinal volta ao cartório. `app/chamados/services/relavra_via.py:125`, `:246`, `app/chamados/models.py:3830`, `:3842`, `app/chamados/signals.py:267`, `:275`, `:227`, `app/chamados/reconciliador.py:1675`, `:1692`, `app/ponto/services/lastro.py:425`, `:444`, `app/ponto/services/cartorio.py:2037` |
| F7 | Não no valor do prazo | A fila usa o resultado nos cartões e o comando para notificação. `app/ponto/views.py:1763`, `:1789`, `app/ponto/management/commands/alertar_justificativas_sla.py:20`, `:32` |
| F8 | Sim | Prazo grava `silenciado_ate`, que muda a fila lida pelo fecho com lastro e, se houver transição, o sinal do cartório. `app/chamados/services/arquivo.py:118`, `:160`, `:172`, `app/chamados/services/painel.py:190`, `app/ponto/services/lastro.py:425`, `:444`, `app/chamados/signals.py:227` |
| F9 | Não para mensal, DiaPago, folha ou export nos ramos medidos | Entra no custo exibido de transporte e no aviso da janela comercial. `app/colaboradores/models.py:825`, `app/colaboradores/views.py:2235`, `app/templates/colaboradores/linhas_transporte.html:59`, `app/ponto/management/commands/escalonar_chamados_supervisao.py:169`, `:179` |
| TT3, TT4 | Sim em leitores identificados | Inconsistências do espelho e minutos diários entram em divergências que o portão usa. A referência do PDF de validação termina na conferência. O filtro de vazio pode determinar os IDs enviados à aprovação. `app/ponto/services/espelho.py:679`, `app/folha/porta_export.py:564`, `:574`, `:724`, `:1286`, `app/folha/validacao_pdf.py:38`, `app/templates/ponto/_fech_linha.html:2`, `app/templates/ponto/fechamento.html:122`, `:139`, `:154`, `app/ponto/views.py:1289` |
| TT6 | Sim para aprovação e no caminho de seleção de inconsistentes | JS filtra, seleciona linhas visíveis e envia IDs para a aprovação. O registro P inclui também contadores de outra pergunta. `app/templates/ponto/fechamento.html:139`, `:154`, `:330`, `app/ponto/views.py:1328`, `app/core/juizes.py:779`, `:785`, `:890` |
| TT9 | Sim para os controles | O formulário envia minutos e período ao escritor de ausência. A prévia textual do fim tem uso de apresentação. `app/templates/ponto/lancar_ausencia.html:132`, `:155`, `app/templates/ponto/partials/painel_ausencia.html:159`, `app/ponto/views.py:2584`, `:2992`, `app/ponto/services/ausencia.py:614`, `app/ponto/signals.py:170`, `app/ponto/services/fechamento.py:1429` |
| TT0 | Não nos quatro sítios registrados | Score, cor, atraso e faixa se encerram em apresentação ou filtro. `app/inteligencia/resumo.py:14`, `:28`, `app/templates/chamados/fio_colaborador.html:22`, `app/templates/ponto/batidas_offline_pendentes.html:79`, `app/static/js/hasner-filter.js:8`, `:26` |
| PT1 | Não no censo | Uso humano depende de banco e log. `app/core/portas_da_tela.py:134`, `:156`, `app/core/management/commands/gerar_diagrama.py:424` |

## 06/12 18:43 · sessao 31b36e9b0469 · - · - · origem=Ronald (tmux)

Censo estático executado em 790 arquivos Python de produção, sem falhas de AST, e busca textual em 284 HTML e 15 JS. Resolvi imports locais, relativos e com `as`, incluindo reexportações confirmadas nas fontes. Equivalência semântica fora dos padrões medidos e despacho em produção ficam [nao verificado]. `app/core/management/commands/gerar_diagrama.py:435`, `app/core/management/commands/gerar_diagrama.py:475`, `app/core/management/commands/gerar_diagrama.py:533`, `app/docs/MAPA.md:80`

| ID | Resultado no recorte medido |
|---|---|
| B03 | Dois leitores do dentro/fora geométrico em dois arquivos. A contagem de vínculo compara distância com raio. A tela faz a mesma comparação, com padrão de raio e limite de acurácia próprios. `app/ponto/services/geofence.py:58`, `app/ponto/services/geofence.py:95`, `app/templates/ponto/bater_ponto_v2.html:140`, `app/templates/ponto/bater_ponto_v2.html:235`, `app/templates/ponto/bater_ponto_v2.html:245` |
| B05 | Três cópias exatas do predicado truthy em dois arquivos, três seleções SQL com critérios diferentes em três arquivos e quatro filtros HTML canônicos em quatro arquivos. `app/colaboradores/services/drawer.py:68`, `app/templates/core/dashboard2.html:250`, `app/templates/core/dashboard2.html:295`, `app/chamados/views.py:693`, `app/ponto/services/geofence.py:51`, `app/ponto/services/vinculo_na_lista.py:50`, `app/core/templatetags/hasner_filters.py:38` |
| B06 | 44/34 rederivações SQL explícitas do predicado NULL, além de seleção em memória e casos de carga sem a guarda. O selo específico, reexecutado em 37 arquivos pré-filtrados, encontrou quatro cópias e zero carga crua no recorte que alimenta o pareador. `app/api/views.py:681`, `app/ponto/motor_calculo_v2.py:718`, `app/ponto/management/commands/emitir_furo_retroativo.py:53`, `app/ponto/management/commands/supra_juiz.py:106`, `app/ponto/services/flip_auto.py:35`, `app/ponto/tests/test_tripwire_b5j_universo_de_apuracao.py:112`, `app/ponto/tests/test_tripwire_b5j_universo_de_apuracao.py:167` |
| B08 | 10/4 chamadas unindo juiz de evento e faces de save. Três composições em dois arquivos acrescentam o dia civil. Quatro composições em dois outros arquivos acrescentam véspera, dias lavrados ou versões de save e exclusão. `app/ponto/services/par_relampago_na_lista.py:336`, `app/ponto/services/par_relampago_na_lista.py:504`, `app/ponto/services/fechamento.py:2283`, `app/ponto/signals.py:129`, `app/ponto/registro_batida.py:246`, `app/ponto/registro_batida.py:393`, `app/ponto/registro_batida.py:418` |
| B09 | Uma chamada ao leitor histórico no PDF e uma atribuição paralela parcial que agrupa retratadas por dia civil no calendário. `app/relatorios/pdf_espelho.py:261`, `app/colaboradores/services/calendario.py:378`, `app/templates/colaboradores/partials/_calendario_grade.html:138` |
| B11/B12 | O detector de escritas acha 5/1 para `Batida`. Duas criações no registro, uma gravação parametrizada usada pela retratação, uma exclusão e uma semeadura. `app/core/censo_escritas.py:720`, `app/ponto/registro_batida.py:204`, `app/ponto/registro_batida.py:212`, `app/ponto/registro_batida.py:353`, `app/ponto/registro_batida.py:371`, `app/ponto/registro_batida.py:415`, `app/ponto/registro_batida.py:465` |
| Q11 | 10/10 chamadas à face singular, 5/5 à face de lote e duas rederivações parciais do furo fora do cartório. `app/chamados/services/cobrar_dia.py:41`, `app/ponto/services/cartorio.py:2237`, `app/ponto/management/commands/processar_cartorio.py:65`, `app/ponto/management/commands/emitir_furo_retroativo.py:101`, `app/ponto/management/commands/supra_juiz.py:197` |
| Q12 | 16/12 chamadas à porta, sete por reexportação, e 2/2 à face de um dia. O comando de correção faz crivo de lavra na prévia. Edição, reversão e geração ordinária aplicam guardas próprias. `app/ponto/management/commands/gerar_celulas.py:13`, `app/colaboradores/services/vinculo.py:331`, `app/colaboradores/management/commands/corrigir_escala_retroativa.py:81`, `app/ponto/portas/celula.py:681`, `app/ponto/portas/celula.py:868`, `app/ponto/portas/celula.py:915`, `app/ponto/portas/celula.py:1029` |
| Q13 | Um paralelo parcial usa a lâmpada e, sem ela, casa batida por tipo e proximidade. A face de lastro da lâmpada devolve `None` na falta do marco. `app/ponto/services/lastro.py:170`, `app/ponto/services/lastro.py:306`, `app/ponto/services/lastro.py:326` |
| E04 | 33 ocorrências literais em 12 arquivos. Três escopos externos reavaliam parcelas do domínio para retenção, status ou prévia. A regra de fato superando data cadastral está no leitor da grade. `app/escala/services/leitor_celula.py:465`, `app/folha/export.py:1382`, `app/folha/export.py:1417`, `app/ponto/status_dia.py:291`, `app/folha/previa.py:81` |
| T13 | 16/12 chamadas das quatro faces. Fora do corpo canônico, há comparação civil para caso sem vínculo, reprodução parcial do braço temporal na falta e atalho do vigia com recuo de dois tetos. `app/ponto/turnos.py:2049`, `app/ponto/turnos.py:2127`, `app/ponto/turnos.py:3268`, `app/ponto/supra_juiz.py:293`, `app/escala/servico_jornada.py:388`, `app/ponto/services/vigia_de_hora.py:61` |
| C12/C27 | C12 tem 11 chamadas em oito arquivos unindo face nominal e booleana. C27 tem 4/4, três pela reexportação do modelo. `app/chamados/models.py:5407`, `app/chamados/models.py:5412`, `app/chamados/services/disputa_emissao.py:810`, `app/chamados/services/pergunta_no_app.py:176`, `app/chamados/services/fio.py:942`, `app/chamados/services/acoes_disputa.py:146`, `app/chamados/services/validacao.py:865`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:235` |
| K15/K16/K17 | O detector de escrita encontra 11/1 ocorrências atribuídas a `FechamentoMensal` e 11/1 a `DiaPago`, contando construção e persistência. `espelho_do_colab` tem 15/13 chamadas e `autoridade_do_periodo` 7/6. A folha lê as duas faces, o espelho delega à autoridade e tem cálculos de saldo e quantidade para apresentação. `app/core/censo_escritas.py:720`, `app/ponto/services/fechamento.py:1369`, `app/ponto/services/fechamento.py:1385`, `app/ponto/services/dia_pago.py:395`, `app/ponto/services/dia_pago.py:571`, `app/folha/porta_export.py:77`, `app/folha/porta_export.py:537`, `app/ponto/services/espelho.py:1279`, `app/ponto/services/espelho.py:1317`, `app/ponto/services/espelho.py:1356` |
| F3 | Cinco comparações de ciclo em quatro arquivos. Quatro ramos do motor pedem o mesmo juiz antes de escrever dobra. O sítio registrado em `:3400` só emite alerta depois da decisão de `:3383`. A impressão de `:3557` é comentário. `app/ponto/motor_calculo_v2.py:1653`, `app/ponto/motor_calculo_v2.py:3121`, `app/ponto/motor_calculo_v2.py:3383`, `app/ponto/motor_calculo_v2.py:3400`, `app/ponto/motor_calculo_v2.py:3557`, `app/ponto/motor_calculo_v2.py:3564`, `app/ponto/motor_calculo_v2.py:3646`, `app/ponto/motor_calculo_v2.py:3996`, `app/ponto/calculador/regras.py:321`, `app/core/regua_cct.py:477`, `app/folha/export.py:439` |

## 06/12 18:40 · sessao 77cad076a545 · - · - · origem=Ronald (tmux)

Inventariei 795 arquivos Python de produção, 5.734 funções e métodos e 434 lambdas. A triagem estrutural marcou 4.313 funções e métodos. O universo aplica a seleção do repositório e exclui também os três arquivos `tests.py`. `app/core/medida_turno_do_par.py:231`

Entreguei ao agente principal 27 perguntas candidatas com evidência de código, incluindo a janela de HE, a vigência da decisão, a posse administrativa da pendência e a validação estrutural do TXT. Uma delas, sobre desfazer retratação humana, coincide com a apuração do agente principal. `app/ponto/janela_he.py:107`, `app/ponto/models.py:1282`, `app/ponto/portas/he.py:297`, `app/folha/export.py:266`, `app/ponto/services/retratar_humano.py:38`

A equivalência semântica de todos os candidatos, o fechamento exaustivo das perguntas e o efeito observado em produção ficam [nao verificado].

## 06/12 18:36 · sessao 1736771e125c · ACORDA-FATIA2-0612 · verificador · origem=Code

RESUMO: bloqueia 3 | proximo: unificar a decisão sobre reservas, preservar a cobrança até a V6 e exigir o portão no disparo | onde: bin/rc_sem_colher.py:328

### A. Achados do c2

1. **Relógio curado na origem.** `Acorda.vai_consumir` vence aos 180 s desde o `st_mtime` do `PROXIMO.md`. O passo retornado por `_passo`, inclusive o tardio, herda o instante do plano inteiro. A porta usa `agora` para candidato novo e preserva `st_mtime` no retry idêntico. `sem_colher` herda a decisão pela seleção de `colheu`, e `paradas` chama o mesmo `vai_consumir`. `bin/rc_sem_colher.py:305–331`, `:353–362`, `:244–246`, `:571–576`; `bin/colher_rc.py:104–111`.
2. **Cópia de `ja_publicado` removida na origem.** `proximo_colhido` delega a `Acorda.consumiu`, que percorre a cadeia, consulta o par exato `(gatilho, lançador)` e aplica o corte no segundo do mtime do rc. A consulta legada por caminho continua em `colheu` e `paradas`. `bin/rc_sem_colher.py:334–362`, `:479–483`, `:571–576`.

### B. Contraexemplos

1. **Reserva faz a porta e o juiz divergirem, e a ACORDA nunca lança enquanto a reserva persistir.** Às 17:20 existe `red/r.rc=0`, mtime 17:20, com `inteira/lanca.sh` regular e sem `inteira/r.rc`. Às 18:00 a porta publica o `PROXIMO.md`, mtime 18:00, e cai antes da V6. Às 18:01 a ACORDA grava `SHA_PLANO` e `RESERVADO` para `red/r.rc → inteira/lanca.sh` em `disparos.tsv` e cai antes de `Popen`. Fica sem `LANCADO`. `bin/colher_rc.py:167–173`; `bin/acorda.py:104–108`, `:143–152`.

   Às 18:02 o juiz retira o rc da seleção como pendente. A porta recusa um candidato com os mesmos campos e apenas um comentário a mais, pela reserva, mas aceita o retry byte a byte e grava V6. A próxima passagem real pula o par reservado. O selo exige expressamente o falso positivo do juiz para uma reserva do mesmo gatilho com outro lançador. `bin/rc_sem_colher.py:244–246`, `:325–331`, `:353–362`; `bin/colher_rc.py:104–118`, `:132–138`; `bin/acorda.py:45–51`, `:128–142`; `bin/tests/test_colher_rc.sh:312–321`.

2. **LISTA-LIMPA pode perder um rc sem V6.** Às 17:20 existe um único `red/r.rc=1`, mtime 17:20, sem marca, sem pouso no HEAD e com `disparos.tsv` vazio. Às 18:00 a porta recebe `ENCERRADA` com `superado` válido, publica o `PROXIMO.md` e cai antes de gravar o `RELATO`. Às 18:20, `RC SEM COLHER` corta o rc pelo mtime do terminal, e `RC SEM PROXIMA` exige marca. O rc some das duas listas sem o `superado` exigido pela LISTA-LIMPA. `bin/colher_rc.py:167–173`; `bin/rc_sem_colher.py:365–414`, `:439–453`, `:471–474`, `:505–524`, `:833–838`; `app/docs/PROMPTS.md:3585`.

### C. Limites do aval

- **Juiz e serviço.** A porta reutiliza `rc_sem_colher` no mesmo Bash da sessão, sem serviço novo. A decisão local sobre reserva em `colher_rc.py` é um segundo veredito efetivo sobre se o gatilho pode lançar, como mostra B.1. As escritas diretas da porta ficam em `PROXIMO.md`, `RELATO.md` e na trava, fora de `ponto/` e `folha/`. `app/docs/RELATO.md:445`; `bin/colher_rc.py:104–118`, `:142–173`.
- **Portão.** A porta só publica. A ACORDA existente executa via Bash qualquer `lanca.sh` regular aceito pelo primeiro passo. O próprio selo publica um lançador cujo conteúdo é `true` e espera `LANCADO`, portanto o caminho aceito pode disparar sem vaga e `/health`. Uso do portão pelos lançadores de produção [nao verificado]. `bin/acorda.py:88–100`, `:143–152`; `bin/tests/test_colher_rc.sh:82–86`, `:181–188`; `app/docs/RELATO.md:445`.

### D. Selos

- `test_colher_rc.sh` distingue 179/180/181 s, testa publicação com rc de 40 min, idade herdada na cadeia e delegação pelo par exato. `test_rc_sem_colher.sh` exige que a espera volte a consultar o juiz e acorde quando a publicação passa de 179 para 181 s. `bin/tests/test_colher_rc.sh:181–188`, `:236–309`; `bin/tests/test_rc_sem_colher.sh:1053–1073`, `:1286–1293`.
- **Mutante que sobreviveria aos dois, por inspeção:** em `Acorda.consumiu`, iterar só sobre `[primeiro]` eliminaria a prova por `LANCADO` de uma etapa tardia. O teste tardio só cobre pendência e expiração, e o teste de recibo só cobre o primeiro lançador. O selo de interrupção também repete a colheita sem consultar as listas no intervalo em que já existe `PROXIMO` e ainda falta V6. `bin/rc_sem_colher.py:343–351`; `bin/tests/test_colher_rc.sh:259–309`, `:346–361`; `bin/tests/test_rc_sem_colher.sh:1045–1073`.

A cópia registra os dois selos verdes após a reâncora. Reexecução independente, inteira da c3 e efeito em produção [nao verificado]. `app/docs/RELATO.md:598`.

## 06/12 18:35 · sessao 803e898b6fe7 · - · - · origem=Ronald (tmux)

**D.** O selo de colheita cobre a publicação com rc de 40 min, a fronteira 179/180/181 s, a idade herdada pelo passo tardio e a delegação do recibo exato no retry da primeira etapa. O selo do juiz exige nova consulta no laço entre 179 e 181 s, mas sozinho deixaria sobreviver `<` → `<=`. [bin/tests/test_colher_rc.sh:181–188] [bin/tests/test_colher_rc.sh:236–309] [bin/tests/test_rc_sem_colher.sh:1065–1073]

Ambos deixariam sobreviver, por inspeção, a troca do laço de recibos por `for lanca in [primeiro]`. O teste de cadeia tardia consulta apenas pendência e o teste de recibos usa um plano de etapa única. Um retry idêntico tardio com `LANCADO` correto passaria a ser recusado após o teto. [bin/rc_sem_colher.py:334–351] [bin/tests/test_colher_rc.sh:259–309] [nao verificado]

O selo de colheita cristaliza a divergência de reserva. Grava `RESERVADO` com o mesmo rc e outro lançador e exige `vai_consumir=True`; o despachante real pula o mesmo gatilho. A porta recusa esse estado na primeira publicação, porém o aceita em retry idêntico fresco. [bin/tests/test_colher_rc.sh:312–321] [bin/acorda.py:121–142] [bin/colher_rc.py:104–118]

O caso de interrupção imediatamente após o rename demonstra o estado sem V6 e repete a porta de imediato, sem consultar as listas no intervalo. Nesse estado, com trava nomeada, `sem_colher` cala por mtime do PROXIMO e `sem_proxima` cala por ausência de marca. [bin/tests/test_colher_rc.sh:346–361] [bin/rc_sem_colher.py:445–452] [bin/rc_sem_colher.py:505–517]

Execução dos selos e efeitos em produção [nao verificado].

## 06/12 18:35 · sessao d7be5fc1f0ba · - · - · origem=Ronald (tmux)

Dois contraexemplos estáticos bloqueiam a c3.

1. `red/r.rc=0`, mtime 17:50, tem apenas `RESERVADO` para `outra/lanca.sh` em `disparos.tsv`. Às 18:00, a porta recusa um candidato novo para `inteira/lanca.sh`. Se o mesmo plano já está no `PROXIMO.md`, o juiz trata o rc como pendente, retira-o da lista e a porta aceita o retry idêntico. A ACORDA pula o gatilho reservado em todas as passagens. O selo exige a resposta incorreta do juiz para esse plano. [bin/colher_rc.py:104-118] [bin/rc_sem_colher.py:244-246] [bin/rc_sem_colher.py:319-362] [bin/acorda.py:123-152] [bin/tests/test_colher_rc.sh:312-321]

2. `red/r.rc=1`, mtime 17:50, sem marca V6 nem pouso no HEAD. Às 18:00 a porta publica `POUSADA` e é interrompida antes de gravar `superado`. O terminal sozinho retira o rc de `SEM COLHER`, e `SEM PROXIMA` exige a marca ausente. O par exigido pela LISTA-LIMPA ficou incompleto. A janela de interrupção já é injetada no selo com `TRAVA`, que só confere o retry imediato. [bin/colher_rc.py:167-173] [bin/rc_sem_colher.py:365-374] [bin/rc_sem_colher.py:400-414] [bin/rc_sem_colher.py:445-452] [bin/rc_sem_colher.py:510-520] [app/docs/PROMPTS.md:3585] [bin/tests/test_colher_rc.sh:346-356]

Há uma divergência independente no sentido inverso. Com o `PROXIMO` armado às 17:00, `red/r.rc=0` às 17:05 e a ACORDA pausada, o juiz lista o rc às 17:06. A porta recusa uma trava nomeada válida porque consulta `_passo` diretamente para impedir a troca do plano atual. Essa consulta ignora a pausa e o teto. [bin/rc_sem_colher.py:319-325] [bin/rc_sem_colher.py:445-453] [bin/colher_rc.py:111-130] [bin/acorda.py:88-100] [bin/acorda.py:111-115]

Um mutante que sobrevive por inspeção aos dois selos solicitados remove apenas `rc_rel in rcs or` da ACORDA. O disparo repetido do selo usa o mesmo lançador e continua bloqueado pela outra metade da guarda. A fixture com lançador diferente só chama a porta, que possui guarda própria. [bin/acorda.py:141] [bin/tests/test_colher_rc.sh:169-178] [bin/tests/test_colher_rc.sh:436-447] [bin/tests/test_rc_sem_colher.sh:84]

A porta grava os arquivos e a ACORDA passa ao Bash qualquer lançador regular aceito no primeiro passo. O selo demonstra o disparo de `true` e testa um portão de fixture. Uso do portão real pelos lançadores publicados em produção [nao verificado]. [bin/colher_rc.py:160-173] [bin/acorda.py:88-100] [bin/acorda.py:147-151] [bin/tests/test_colher_rc.sh:82-86] [bin/tests/test_colher_rc.sh:181-188] [bin/tests/test_colher_rc.sh:419-447] [nao verificado]

## 06/12 18:34 · sessao 91c1e02e01aa · PIRAMIDE-DOS-JUIZES · leitura · origem=Code

RESUMO: vermelho | proximo: fechar o censo dos leitores fora dos universos medidos antes do P1 | onde: app/docs/MAPA.md:80

# PIRÂMIDE-DOS-JUÍZES — P0

O inventário abaixo fecha **162 perguntas no recorte identificado**. São **103** com autoridade em `JUIZES`, **36** com implementação localizada fora de `JUIZES`, **12** `SEM JUIZ` e **11** sobre fatos gravados. A lista de `JUIZES` e `SEM_JUIZ` fecha integralmente. A exaustividade dos julgamentos implícitos e dos leitores fora dos detectores existentes fica **[nao verificado]**. O conteúdo de `r.md` segue nesta resposta, em atendimento à regra de somente leitura. A cópia consultada não tem metadados Git acessíveis. A identidade do `HEAD` com o hash informado fica **[nao verificado]**. `app/core/juizes.py:190`, `app/core/juizes.py:367`, `app/core/juizes.py:750`, `app/core/juizes.py:1074`, `app/core/juizes.py:1221`, `app/core/juizes.py:1341`, `app/docs/MAPA.md:75`

## Fontes e medidas

| Fonte | O que entrou no P0 |
|---|---|
| `app/core/juizes.py` | Perguntas, autoridades, `SEM_JUIZ`, `PENDENTES` e limites dos detectores. A leitura dos dicionários retornou **103 perguntas com juiz, 90 referências distintas, 5 SEM JUIZ e 243 entradas em PENDENTES**. As 243 entradas ocupam **72 arquivos**. São **11/9** em feriado/prazo, **109/57** em tela e **123/17** em portas, em ordem sítios/arquivos. As 123 são dívida de smoke de clique, conforme o próprio registro. `app/core/juizes.py:190`, `app/core/juizes.py:367`, `app/core/juizes.py:494`, `app/core/juizes.py:770`, `app/core/juizes.py:1070`, `app/core/juizes.py:1513` |
| `app/docs/MAPA/`, `app/docs/MAPA.md` e `app/docs/MAPA-JUIZES.md` | `MAPA/` dá as inscrições e os imports entre bolhas. `MAPA.md` dá as portas, os eventos e os limites da cobertura por família. `MAPA-JUIZES.md` tem **100/5/244**. A cópia tem **103/5/243**. As três perguntas a mais são turno aberto descontada a sobra, razão da sobra e destino de volta. A diferença de um pendente está em portas. `app/docs/MAPA/README.md:8`, `app/docs/MAPA.md:12`, `app/docs/MAPA.md:25`, `app/docs/MAPA.md:74`, `app/docs/MAPA-JUIZES.md:184`, `app/core/juizes.py:221`, `app/core/juizes.py:764`, `app/core/juizes.py:1344`, `app/docs/MAPA.md:93` |
| `GLOSSARIO.md` e `PLANO-PADROES.md` | Distinção entre autoridade, escritor, projeção, vigência histórica e universo de batidas. A classificação de camada usa essa distinção e a pirâmide do pedido. Os seis cortes preservados de 14/11 orientam a leitura das perguntas sobre documento, vencimento de férias, fracionamento, tolerância, previsto e filtro do TXT. `app/docs/GLOSSARIO.md:11`, `app/docs/GLOSSARIO.md:24`, `app/docs/PLANO-PADROES.md:7`, `app/docs/PLANO-PADROES.md:28`, `app/docs/CORTES.md:525` |
| `bin/gerar_mapa.py` e `mapa_vivo_1818` | Reproduzi em memória **38 bolhas, 74 módulos no universo do gerador, 38 sem contrato completo, 81 vazamentos, 1 decorativo, 97 arestas e 17 famílias de inscrição**. Em relação a `MAPA/` na cópia, eram **27/63/38/19/0/34/12**. São **62 pares de import adicionais** no conjunto de vazamentos. Todos os **19** pares antigos reaparecem. O decorativo é `ponto/status_dia.py` → `escala/models.py`. O parser efetivo está em `app/core/mapa/contrato.py`. Uma aresta é um par de módulos ligados por import reconhecido pelo parser. `bin/gerar_mapa.py:19`, `bin/gerar_mapa.py:28`, `bin/gerar_mapa.py:67`, `bin/gerar_mapa.py:124`, `app/core/mapa/contrato.py:91`, `app/core/mapa/contrato.py:157`, `app/docs/MAPA/README.md:8`, `app/docs/MAPA/GRAFO.md:43`, `app/docs/MAPA/VAZAMENTOS.md:10` |
| `censo_87` | Reexecutei `_sitios`, `_registro` e `_diferencas` na cópia, em **798 arquivos**. Resultado **232 ordinais vivos em 68 arquivos**, **0 novos**, **0 obsoletos**, **87 J em 40 arquivos**. O anexo comprova **64 J registrados** com caminho a dinheiro e **62 J pelo papel observado**, no universo ampliado das 232 expressões. A diferença vem de seis reclassificações no recorte de dinheiro, detalhadas abaixo. `app/core/medida_turno_do_par.py:231`, `app/ponto/tests/test_contract_no_batida_date.py:110`, `app/ponto/tests/test_contract_no_batida_date.py:487`, `app/ponto/tests/test_contract_no_batida_date.py:513`, `app/ponto/tests/test_contract_no_batida_date.py:527` |
| `agrupa_87` | Cruzei os endereços do anexo com os ordinais vivos. **K 8/4**, **M 21/17**, **C 58/28**. Em C, as **7 perguntas de lei** ocupam **14/10**, as decididas por lei **35/17** e as técnicas **9/6**. M ∪ C tem **79/37**. As contagens de arquivos usam união de caminhos. A cópia confirma os cinco ordinais do fechamento nas linhas atualizadas. `app/ponto/tests/test_contract_no_batida_date.py:487`, `app/ponto/tests/test_contract_no_batida_date.py:506`, `app/ponto/services/fechamento.py:253`, `app/ponto/services/fechamento.py:1005`, `app/ponto/services/fechamento.py:1051`, `app/ponto/services/fechamento.py:1892` |
| `cpg_confere_c1` | O anexo contém uma conferência de fonte e um roteiro condicional. Resultado do grafo, tempo e memória **[nao verificado]**. Na cópia, `pode_executar_csf` está na linha **736**, delega a `impedimento_csf` e a carga da conversa usa `sem_veredito_entre`. O censo de referências encontrou **10 escopos**. A docstring de elegibilidade das órfãs está em `perguntas_orfas_reatavies`, hoje na linha **1840**. A linha **1691** pertence ao fecho por lastro. `save_model` chama `salvar_tipo_no_admin`, que propaga futuras dentro de `atomic`, até `regenerar_celulas_vinculo`. `app/ponto/supra_juiz.py:607`, `app/ponto/supra_juiz.py:678`, `app/ponto/supra_juiz.py:736`, `app/chamados/reconciliador.py:1691`, `app/chamados/reconciliador.py:1840`, `app/escala/admin.py:15`, `app/escala/services/cadastro_tipo.py:372`, `app/escala/services/cadastro_tipo.py:378`, `app/ponto/services/cadastro_futuro.py:58` |
| `MAPAS-DOS-RIOS` e `COERENCIA-*`, 14/11 | **[fonte ausente]** para as saídas de `logs/` e seus sítios individuais. Usei o índice dos rios para cobrir batida, vínculo, desligamento, ausência, férias, feriado, competência, chamado, disputa, pergunta, justificativa, HE e eventos. Reconstituí trechos pelo código nas linhas abaixo. As contagens históricas de L1/L2/L3 e os resultados dos ensaios ficam **[nao verificado]**. Para Coerência, os seis cortes têm fonte preservada. `app/docs/RELATO.md:7040`, `app/docs/PROMPTS.md:2264`, `app/docs/PROMPTS.md:2271`, `app/docs/PROMPTS.md:2311`, `app/docs/CORTES.md:525` |

Para reproduzir os indicadores de mapa em leitura, usei `python3 -B`, `runpy.run_path('bin/gerar_mapa.py')['coletar']()` e os conjuntos `imports_de(origem) ∩ inscritas − {origem} − @chama`. Comparei os pares com as duas primeiras células de cada linha da tabela antiga. Para a dívida do dia da batida, executei as funções do teste por AST, retirando o import de `django.test` e a classe de teste, e iterei `producao(APPS)` como em `test_registro_por_sitio`. `bin/gerar_mapa.py:28`, `bin/gerar_mapa.py:48`, `bin/gerar_mapa.py:67`, `app/ponto/tests/test_contract_no_batida_date.py:527`

**Como ler as tabelas.** Caminhos relativos a `app/`. `J:n` aponta para `app/core/juizes.py:n`. `?` significa **[nao verificado]**. Na coluna de consumidores, `n` conta escopos Python com referência ao símbolo, com exemplos `arquivo:linha::função`. Usei `fontes_de_producao`, `_base_do_from`, `_ligacoes` e AST de `Name`/`Attribute` em leitura, com deduplicação por `(arquivo, escopo)`. Para métodos de receptor inferido, `atr.` conta escopos com o atributo de mesmo nome e deixa a resolução do receptor em `?`. Contagens por símbolo se repetem quando o juiz responde a duas perguntas. Elas incluem referências dentro do módulo e, nas linhas indicadas, as faces em lote. Templates, JS, despacho dinâmico e o uso efetivo de cada retorno ficam `?`. `app/core/management/commands/gerar_diagrama.py:435`, `app/core/management/commands/gerar_diagrama.py:475`, `app/core/management/commands/gerar_diagrama.py:533`, `app/core/management/commands/gerar_diagrama.py:555`

**Sítios e arquivos.** `P n/a` significa `n` entradas de `PENDENTES` em `a` arquivos, agrupadas por `(família, pergunta)`, com exemplos localizados por `arquivo` e `impressao`. `P 0/0` é zero no registro daquela família. `?` no tamanho significa que a migração semântica completa segue sem medida. Há **3 impressões** que aparecem no texto bruto e são removidas pelo analisador de código, **1** de feriado e **2** de tela. Onde há um só sítio ou dois medidos, a tabela dá todos. Para portas, o tamanho mede o recorte de smoke. Para dinheiro, `sim` exige caminho de código a mensal, DiaPago, folha ou export. Efeito observado em produção **[nao verificado]**. `app/core/censo_fonte.py:36`, `app/core/censo_fonte.py:110`, `app/core/management/commands/gerar_diagrama.py:587`, `app/core/juizes.py:506`, `app/core/juizes.py:770`, `app/core/juizes.py:1070`, `app/core/juizes.py:1513`

**Camadas.** A camada da linha é a da resposta pedida. Nas leituras, `sim` identifica um caminho observado que atravessa um degrau ou reconstrói a resposta em outro leitor. `não` vale para o caminho indicado. Uma projeção que só apresenta uma evidência crua aparece explicitamente como leitura `0`, com a exceção de exibição da L-025. As entradas de camada `0` são fatos armazenados. `app/docs/GLOSSARIO.md:11`, `app/docs/GLOSSARIO.md:25`, `app/docs/LEIS.md:60`, `app/docs/LEIS.md:76`

## Batida

| ID | Pergunta | Família | Camada | Juiz atual | JUIZES? | Lê de quais camadas, pula? | Consumidores, contagem e exemplo | Leitores paralelos, contagem e exemplos | Dinheiro? | Tamanho sítios/arquivos |
|---|---|---|---:|---|---|---|---|---|---|---|
| R-B | Quais marcas e retrações estão gravadas? | batida | 0 | `ponto/models.py::Batida`, fonte em :11 e :70 | não | origem | 146 refs ao modelo, `api/hora_do_aparelho.py:173::descartadas` | ver T01 e B06 | sim, `ponto/services/fechamento.py:252` | ? |
| B01 | Que períodos e intervalo teve o dia? | batida | 2 | `ponto/juiz_batida.py::periodos_do_dia` :190 | sim J:1222 | 0/1, sim na leitura direta da ata e DNA em :190 | 5, `chamados/juizes.py:1077::fato_do_marco_no_espelho` | P 0/0, ver DB08 e DB09 | sim, `ponto/motor_calculo_v2.py:659` | ? |
| B02 | Quantas horas vale o par? | batida | 2 | `ponto/motor_calculo_v2.py::MotorBase.calcular_periodo` :3020, contrato abstrato | sim J:1223 | 1/2, sim nos fallbacks de dia, ver DB10 | 1 ligado à base, 2 escopos `atr.`, `ponto/motor_calculo_v2.py:2742::MotorBase.calcular_mes` | P 0/0, os métodos concretos são implementações do contrato | sim, `ponto/services/fechamento.py:413` | ? |
| B03 | A posição está dentro do geofence? | batida | 1 | `ponto/services/geofence.py::classificar_posicao` :95 | sim J:1226 | 0, não | 7, `api/views.py:2373::api_ping_geo` | P 0/0, ? | ? | ? |
| B04 | A selfie está ausente para efeito de cobrança? | batida | 2 | `ponto/registro_batida.py::selfie_ausente` :110 | sim J:1230 | 0/1, sim no teste local da presença da foto e prazo | 3, `api/views.py:456::api_bater_ponto` | P 0/0, ? | ? | ? |
| B05 | A marca tem GPS válido para essa leitura? | batida | 1 | `ponto/services/geofence.py::tem_gps` :126 | sim J:1236 | 0, não | 5 Python, `core/templatetags/hasner_filters.py:49::par_tem_gps` | P 0/0, censo histórico referido em J:1235 **[fonte ausente]** | ? | ? |
| B06 | Quais batidas entram no universo apurável? | batida | 1 | `ponto/turnos.py::batidas_apuraveis` :2907 | não | 0, não | 58, `ponto/services/fechamento.py:252::apurar_por_fatia` | total ?, `ponto/management/commands/emitir_furo_retroativo.py:53`, `ponto/management/commands/supra_juiz.py:106`, `ponto/services/flip_auto.py:31` | sim, `ponto/services/fechamento.py:413` | ? |
| B07 | Qual é o dia civil local do instante? | batida | 1 | `ponto/turnos.py::data_local` :52 | não | 0, não | 16, `ponto/services/fechamento.py:253::apurar_por_fatia` | O censo inclui conversões físicas e usos de jornada. Ver DB21. | sim, `ponto/services/fechamento.py:253` | ? |
| B08 | Que dias são afetados pela revisão de uma batida? | batida | 2 | `ponto/turnos.py::julgar_evento_da_batida` :3137 | não | 0/1/2, sim na composição direta do dia físico da anotação em :3159 | 5, `ponto/registro_batida.py:413::apagar` | total ?, ver DB21, `ponto/services/fechamento.py:1892` | sim, `ponto/services/fechamento.py:2173` | ? |
| B09 | Em que dia mostrar cada marca crua, inclusive a retratada? | batida | 3 | `ponto/turnos.py::marcacoes_cruas_por_dia` :3009 | não | 0/1/2, sim estrutural na exibição autorizada pela L-025 | 1, `relatorios/pdf_espelho.py:261::_coletar_dados_espelho` | ?, o calendário exibe a evidência física em `colaboradores/services/calendario.py:378`, universo civil | não na publicação citada, `relatorios/pdf_espelho.py:261` | ? |
| B10 | Qual dia o motor atribuiu a um período já calculado? | batida | 3 | `ponto/motor_calculo_v2.py::MotorBase.calcular_mes`, publicação `ResultadoMes.dia_da_jornada` :3011 | não | 1/2, sim no fallback civil de :2663 | 9 escopos `atr.` de `dia_da_jornada`, `ponto/services/espelho.py:352`, `ponto/motor_calculo_v2.py:3241` | 6 J do DB14, `ponto/services/credito_parcial.py:77`, `ponto/services/dia_pago.py:132`, `ponto/services/fechamento.py:1051` | sim, `ponto/services/fechamento.py:1425` | 6/5 no censo |
| B11 | A nova batida pode ser aceita e gravada? | batida | 3 | `ponto/registro_batida.py::registrar_batida` :148 | não | 0/1/2, sim via dia civil pré-PK em :58 e guarda em :191 | 12, `api/views.py:661::api_bater_ponto` | ver BN1, total próprio ? | sim, `ponto/registro_batida.py:212`, `ponto/services/fechamento.py:2173` | ? |
| B12 | Como efetivar a retratação da marca? | batida | 3 | `ponto/registro_batida.py::retratar_batida` :365 | não | 0/2, sim estrutural na leitura da marca, dias pelo juiz de evento | 4, `ponto/services/retratar_humano.py:172::retratar` | ?, `ponto/registro_batida.py:365` | sim, `ponto/registro_batida.py:374`, `ponto/services/fechamento.py:2173` | ? |
| B13 | A batida é espúria por cluster? | batida | 2 | **SEM JUIZ**. Lei candidata L-125 rege a morte da cobrança por lastro. A classificação da marca e a assinatura do dia têm universos diferentes. J:1239, `app/docs/LEIS.md:146` | não | 0/2, sim na comparação local de marcas e marcos | 3 leitores da assinatura de ata, `ponto/services/cluster_espurio.py:74::_vivos_que_a_premissa_matou` | 2 pontos identificados, `escala/utils.py:583`, `ponto/services/cluster_espurio.py:15`, equivalência ? | ? | 2/2 pontos a conferir, migração ? |
| B14 | O par é relâmpago? | batida | 2 | **SEM JUIZ**. CORTES `JUIZ-PAR-COMPLETO-NASCE` responde completude. A classificação da assinatura curta fica nos detectores. J:1241, `app/docs/CORTES.md:394` | não | 0/1/2, sim no teste local de tipos e vão em `ponto/management/commands/detectar_par_relampago.py:172` | 2 escopos para `pares_relampago`, 1 para o embutido, `ponto/management/commands/tripwire_celulas.py:293::medir_sobra_com_tipo_trocado` | 2 ramos do comando, `ponto/management/commands/detectar_par_relampago.py:18`, `ponto/management/commands/detectar_par_relampago.py:153` | caminho de C13 e tratamento da exportada em :244 e :260, mudança no valor ? | 2/1 ramos, migração ? |

### Batida/dia — as sete perguntas de lei de `agrupa_87`

| ID | Pergunta | Família | Camada | Juiz atual | JUIZES? | Lê de quais camadas, pula? | Consumidores, contagem e exemplo | Leitores paralelos, contagem e exemplos | Dinheiro? | Tamanho sítios/arquivos |
|---|---|---|---:|---|---|---|---|---|---|---|
| BN1 | A que dia pertence a tentativa inédita sem PK nem aberto que a ancore? | batida/dia | 1 | **SEM JUIZ**. L-085 parte de início conhecido. L-087 e CORTES COL200/PAR V2 ancoram marcos e pares, deixando sem resposta geral a tentativa avulsa. L-030 define a porta. `app/docs/LEIS.md:78`, `app/docs/LEIS.md:117`, `app/docs/LEIS.md:119`, `app/docs/CORTES.md:336`, `app/docs/CORTES.md:644` | não | 0, sim nos consumidores que escolhem vínculo, furo ou colisão direto da data civil | 4 escopos, `api/views.py:591::api_bater_ponto`, `ponto/services/triagem_batida.py:669::ramo_registrar_es`, mais `_janela_oposto` e `_bloqueio_horario_clt` e a rota core perfazem **5 escopos** pelos 7 endereços | 7, `api/views.py:591`, `api/views_core.py:618`, `ponto/registro_batida.py:58` | sim, `api/views.py:661`, `ponto/registro_batida.py:191` | 7/4 |
| BN2 | Um slot de pergunta validada sem célula nem dia forte pode escolher a competência pela data civil? | batida/dia | 1 | **SEM JUIZ**. L-020 exige a âncora. L-026/L-090 convertem o dia em competência. TRAVA-E-SITIO-1911 cobre o plantio **sem** pergunta. `app/docs/LEIS.md:71`, `app/docs/LEIS.md:77`, `app/docs/LEIS.md:123`, `app/docs/CORTES.md:573` | não | 0/1, sim no fallback civil | 1 escopo do sítio, `chamados/services/passivo_validado.py:119::_dia_do_plantio` | 1, `chamados/services/passivo_validado.py:119` | sim, `chamados/services/passivo_validado.py:361`, `chamados/services/passivo_validado.py:499` | 1/1 |
| BN3 | Como delimitar a jornada observada independentemente da régua que está sob teste? | batida/dia | 2 | **SEM JUIZ**. L-085/L-087 e COL200 dependem dos marcos. L-040/L-041/L-099/L-114 definem o papel do diagnóstico. C16 decide o veto depois de formada a amostra. `app/docs/LEIS.md:88`, `app/docs/LEIS.md:117`, `app/docs/LEIS.md:119`, `app/docs/LEIS.md:154`, J:310 | não | 0, sim na agregação civil das entradas | 1 escopo, `escala/regua_defesa.py:157::diagnostico_regua` | 1, `escala/regua_defesa.py:157` | sim, `ponto/services/furos_vetados.py:45`, `ponto/services/cartorio.py:1514` | 1/1 |
| BN4 | Movimento na competência para “sumiu” significa registro físico ou presença apurável por turno? | batida/dia | 2 | **SEM JUIZ**. L-025 dá os dois universos. L-026/L-090 dão a janela e PDF-SEM-REGRA-PRÓPRIA rege a publicação por jornada. A métrica de desaparecimento fica sem escolha. `app/docs/LEIS.md:76`, `app/docs/LEIS.md:77`, `app/docs/LEIS.md:123`, `app/docs/CORTES.md:335` | não | 0, sim nas duas bordas civis do teste de existência | 1 escopo, `escala/services/furos_diarios.py:267::universo_empresa` | 2, `escala/services/furos_diarios.py:267`, `escala/services/furos_diarios.py:268` | não para o caminho de relatório em `relatorios/views.py:1705` | 2/1 |
| BN5 | Qual início tem a jornada intermitente na virada sem âncora nem turno reconhecido? | batida/dia | 2 | **SEM JUIZ**. L-085 pressupõe início. L-087/L-091 e COL200/PAR V2 dão geometria, proximidade ou âncora do par. A varredura sem âncora ainda tem regra própria. `app/docs/LEIS.md:117`, `app/docs/LEIS.md:119`, `app/docs/LEIS.md:124`, `app/docs/CORTES.md:644` | não | 0/1, sim no agrupamento posicional civil | 1 escopo, `escala/utils.py:1649::montar_grade_prevista_periodo_por_turno` | 1, `escala/utils.py:1649` | sim, `escala/utils.py:2228`, `ponto/services/fechamento.py:608` | 1/1 |
| BN6 | Texto legado de `pendentes` basta para ancorar a retratação da cobrança? | batida/dia | 2 | **SEM JUIZ**. C5 já devolveu vazio nesse ramo. L-073 e o CORTES do fato encerrado pressupõem fato identificado. L-020 exige célula do fato. `app/ponto/management/commands/reconciliar_fantasmas.py:179`, `app/docs/LEIS.md:71`, `app/docs/LEIS.md:100`, `app/docs/CORTES.md:397` | não | 0/1, sim quando o parser do texto substitui a âncora | 1 escopo, `ponto/management/commands/reconciliar_fantasmas.py:66::_parse_pendentes` | 1, `ponto/management/commands/reconciliar_fantasmas.py:66` | sim, retratação em :285 e lavra em `app/ponto/services/cartorio.py:2037` | 1/1 |
| BN7 | Os cinco dias de “parou no meio” começam no dia físico ou no dia do turno da última apurável? | batida/dia | 2 | **SEM JUIZ**. L-025 dá o universo. L-073/L-085 dão encerramento e pertença. A distância exigida pela pauta fica sem âncora definida. `app/docs/LEIS.md:76`, `app/docs/LEIS.md:100`, `app/docs/LEIS.md:117`, `ponto/services/dias_em_aberto.py:131` | não | 0/1, sim quando o carimbo físico decide a classe | 1 escopo, `ponto/services/dias_em_aberto.py:123::passivo_da_competencia` | 1, `ponto/services/dias_em_aberto.py:123` | não no caminho da pauta, `pautas/management/commands/pauta_dia_em_aberto.py:106` | 1/1 |

**Reconciliação do 6

[truncado em 20000 de 82950 caracteres]

## 06/12 18:27 · sessao b0d66540cf4a · JULGA-B3-INCREMENTAL · censo · origem=Code

RESUMO: achado 1 | proximo: provar o append no mesmo JSONL entre T1 e T2 e a recuperação de posição inválida | onde: bin/disjuntor.py:1562

# JULGA-B3-INCREMENTAL

**O B3 lê 0 bytes do transcript principal.** Na sessão medida, os JSONLs dos agentes e seus metadados somaram **231.644.022 bytes em duas varreduras**. Com a terceira varredura, a estimativa sobe para **347.466.033 bytes**. O PREPARA-CLEAR, em outro ramo do mesmo hook, pode ler o principal inteiro. A causa das travadas de 16:51 e 18:15 segue [nao verificado]. `bin/disjuntor.py:456`, `bin/disjuntor.py:1139`, `bin/disjuntor.py:1545`, `bin/disjuntor.py:1562`, `bin/disjuntor.py:1709`, `bin/disjuntor.py:3468`, `bin/hook_stop_fila1.py:1341`, `bin/orcamento_contexto.py:265`

Censo no HEAD `d446727cebe0bb0c3323d1af230b11ebf6e0596a`. Conferi os arquivos centrais do snapshot contra o objeto Git na raiz original. A entrega do `r.md` está nesta resposta, em modo somente leitura. A execução das suítes de regressão segue [nao verificado]. `bin/disjuntor.py:1494`, `bin/tests/test_disjuntor.sh:1846`, `bin/tests/test_b3_solta_sozinho.sh:1353`

## 1. Caminho real e número de leituras

| Etapa | O que abre ou lê |
|---|---|
| `_pretool` → `julga_b3` → `decide_b3` | Um `git commit` simples que chega ao ramo chama `julga_b3` uma vez. A mesma expressão também reconhece `git merge`. `julga_b3` chama `decide_b3` uma vez. `bin/disjuntor.py:1978`, `bin/disjuntor.py:3355`, `bin/disjuntor.py:3365`, `bin/disjuntor.py:1815` |
| `dir_subagentes` → `_reprovacoes_finais` | Deriva `<sessão>/subagents` da string `<sessão>.jsonl`, testa o diretório e enumera `agent-*.jsonl` uma vez por varredura. `None`, caminho sem `.jsonl` ou diretório ausente rende varredura vazia. O arquivo principal pode inclusive estar ausente. `bin/disjuntor.py:456`, `bin/disjuntor.py:1139` |
| `_papel_b3` → `_meta` | Tenta abrir uma vez o `.meta.json` correspondente a **cada** JSONL enumerado. `json.load` lê o meta inteiro. Papel válido diferente de `verificador` exclui o agente antes de abrir seu JSONL. Papel ausente, inválido ou ilegível ainda manda ler o JSONL. `bin/disjuntor.py:474`, `bin/disjuntor.py:1115`, `bin/disjuntor.py:1142` |
| `_veredito_e_obra` → `_linhas` | Abre uma vez cada JSONL elegível, em UTF-8 com `errors='replace'`, itera linha a linha e descarta JSON inválido e valores que não são objetos. Sai cedo se o primeiro `user` descaracteriza a leitura final. Para os demais, percorre até EOF. `_abre` usa arquivo regular, sem seguir symlink e com abertura não bloqueante. `bin/disjuntor.py:210`, `bin/disjuntor.py:463`, `bin/disjuntor.py:715`, `bin/orcamento_contexto.py:68` |
| `_le_transcripts` e as transações | **Duas varreduras no fluxo normal**. A primeira vem antes da trava e participa do recibo inicial “nada a gravar”. A segunda roda em `_fn`, dentro de T1. Havendo prova Git aceita, T2 roda o mesmo `_fn` e faz a **terceira** varredura. A prova entre T1 e T2 roda fora da trava. Uma falha anterior a `_fn` pode deixar só a primeira varredura. `bin/disjuntor.py:1538`, `bin/disjuntor.py:1557`, `bin/disjuntor.py:370`, `bin/disjuntor.py:389`, `bin/disjuntor.py:1709` |

Cada transação também lê o `disjuntor_estado.json` inteiro e a `logs/codex/triagem.log` inteira. `_topo_consistente` lê o `app/docs/RELATO.md` inteiro duas vezes por tentativa, com até três tentativas. `_fotografa` repete essa observação quando há disparo ou outra fotografia pendente. O reconhecedor de `DESENHO` pode abrir os arquivos citados para contar linhas, inclusive quando é chamado para extrair um selo de aprovação. A prova pode consultar objetos e histórico Git via `rev-parse`, `diff-tree` e `log --all`. `bin/disjuntor.py:136`, `bin/disjuntor.py:149`, `bin/disjuntor.py:380`, `bin/disjuntor.py:698`, `bin/disjuntor.py:754`, `bin/disjuntor.py:817`, `bin/disjuntor.py:984`, `bin/disjuntor.py:1024`, `bin/disjuntor.py:1073`, `bin/disjuntor.py:1211`, `bin/disjuntor.py:1253`, `bin/disjuntor.py:1325`, `bin/disjuntor.py:1425`

**Fora do B3**, um commit admitido da sessão principal pode chegar ao PREPARA-CLEAR. A medição comum lê até 4 MiB da cauda e, sem marco, procura o primeiro timestamp. Com piso pendente, `piso_do_ciclo` lê o principal inteiro. A guarda de agentes sem entrega também pode fazer `read()` integral. No Stop, essa mesma guarda aparece após `julga_b3`. Um commit de subagente pode ainda acionar a leitura do seu próprio JSONL pelo B1. `bin/disjuntor.py:487`, `bin/disjuntor.py:534`, `bin/disjuntor.py:3371`, `bin/disjuntor.py:3468`, `bin/hook_stop_fila1.py:1197`, `bin/hook_stop_fila1.py:1341`, `bin/hook_stop_fila1.py:1546`, `bin/hook_stop_fila1.py:1637`, `bin/orcamento_contexto.py:64`, `bin/orcamento_contexto.py:114`, `bin/orcamento_contexto.py:161`, `bin/orcamento_contexto.py:265`, `bin/orcamento_contexto.py:346`

## 2. Bytes por commit [nao verificado]

Sonda somente leitura na sessão indicada, com **1.333.181.315 B** no principal no momento da coleta. Em `subagents/`, havia 256 JSONLs com **229.380.740 B** e 256 metas com **77.223 B**. A varredura abriu os 256 metas e 222 JSONLs. A soma dos tamanhos dos JSONLs abertos foi **156.089.109 B**. Pelo avanço dos descritores, incluindo o buffer de leitura, ela leu **115.744.788 B** dos JSONLs e **77.223 B** dos metas. A diferença vem da saída cedo na leitura de agentes cujo primeiro `user` não identifica leitura final. Os valores medem bytes entregues ao leitor, com ou sem cache do sistema operacional. `bin/disjuntor.py:463`, `bin/disjuntor.py:474`, `bin/disjuntor.py:715`, `bin/disjuntor.py:1142`

| Parcela | Duas varreduras, T1 | Três varreduras, T1 + T2 |
|---|---:|---:|
| Principal, dentro do B3 | 0 B | 0 B |
| Soma dos tamanhos dos JSONLs e metas abertos | 312.332.664 B | 468.498.996 B |
| Estimativa pelos bytes efetivamente lidos na sonda | 231.644.022 B | 347.466.033 B |
| Incluindo estado, triagem e uma observação estável do RELATO por transação | 245.696.204 B | 375.570.397 B |

A última linha usa estado de **145.948 B**, triagem de **0 B** e RELATO de **6.953.117 B**. Cada observação estável adicional para fotografia soma **13.906.234 B** nesse retrato. Consultas Git, arquivos citados em `DESENHO`, novas tentativas do RELATO e PREPARA-CLEAR ficam fora da conta. `bin/disjuntor.py:380`, `bin/disjuntor.py:754`, `bin/disjuntor.py:1024`, `bin/disjuntor.py:1073`, `bin/disjuntor.py:1425`, `bin/disjuntor.py:1561`, `bin/disjuntor.py:1709`, `bin/disjuntor.py:3468`

## 3. Estado necessário por JSONL

- **Identidade e posição.** Vincular o resumo à sessão e ao caminho do agente, com dispositivo/inode do descritor, tamanho já observado e posição em bytes até o último `\n` confirmado. Posição e resumo precisam corresponder ao mesmo prefixo. Arquivo novo, substituição, encolhimento e posição/resumo inválidos pedem leitura desde o início. Para detectar encolhimento, comparar também com o tamanho observado, pois uma cauda parcial pode deixar a posição abaixo desse tamanho. Reescrita no mesmo inode seguida de crescimento entre observações pode passar por uma verificação só de inode e tamanho. A equivalência nesse cenário depende de verificar o prefixo ou de uma garantia de escrita por acréscimo. `bin/disjuntor.py:463`, `bin/disjuntor.py:715`, `bin/disjuntor.py:1139`
- **Primeiro `user`, `obra` e `ini`.** Distinguir “ainda sem primeiro `user`”, “primeiro `user` fora de leitura final”, “final sem obra” (`''`) e “final com obra”. `ini` vem do timestamp desse primeiro `user`, inclusive `None` quando a forma não casa. Preservar o processamento em ordem, inclusive para handbacks anteriores ao primeiro `user`. `bin/disjuntor.py:715`, `bin/disjuntor.py:727`, `bin/disjuntor.py:1151`
- **`ver`, `reps`, `apr` e `n_apr`.** `ver` é o último **handback reconhecido** em ordem de arquivo e de blocos, por prefixo `REPROVADO` ou `APROVADO` na primeira linha. `reps` guarda **cada** reprovação em ordem, com `ver`, `ts`, `opus`, `classe`, `arvore`, `erro_bobo`. `apr` guarda o selo da última aprovação e seu `k`, igual a `n_apr`, que conta todas as aprovações. Um agente continuado pode terminar `APROVADO` e manter todas as reprovações, com chaves `aid`, `aid#2`, etc. O modelo e o timestamp vêm do próprio registro do handback. `bin/disjuntor.py:681`, `bin/disjuntor.py:729`, `bin/disjuntor.py:1153`, `bin/disjuntor.py:1161`
- **Papel e composição da saída.** Reenumerar os arquivos nas observações e revalidar os metas independentemente de o JSONL ter crescido. Para cada arquivo presente, reconstruir `achados`, `sem_obra`, `selos` e `selos.ilegiveis` do papel e do resumo atuais. Um arquivo removido sai da varredura atual, enquanto a decisão ainda dispõe do histórico gravado. Papel ilegível conta contra e não fornece aprovação para solta. A prova Git continua vinculada à candidata reconstruída na própria T2. `bin/disjuntor.py:1134`, `bin/disjuntor.py:1142`, `bin/disjuntor.py:1596`, `bin/disjuntor.py:1646`, `bin/disjuntor.py:1752`
- **Cauda parcial.** O iterador atual entrega o último fragmento mesmo sem `\n`. Se for JSON inválido, descarta. Se já for um objeto válido, pode produzir handback. Para equivalência nos dois casos, o resumo persistido termina no último `\n` confirmado e o fragmento pode ser avaliado provisoriamente naquela observação. O próximo passe relê a cauda a partir da última posição confirmada. `bin/disjuntor.py:463`, `bin/disjuntor.py:729`

## 4. Estado persistido e precedentes

`logs/sessao/disjuntor_estado.json` é um lugar adequado para guardar a posição **junto com** o resumo que ela representa. `_com_estado` já oferece o escritor compartilhado sob `flock` exclusivo no `.lock`, com publicação por temporário e `os.replace`. A varredura prévia pode observar, mas a publicação da posição cabe à transação sob a trava. Um campo de leitura ausente ou inválido pode recomeçar do zero. O JSON **inteiro** do estado ilegível continua levantando exceção, como hoje, para preservar disparos, rearmes e contagem. `bin/disjuntor.py:136`, `bin/disjuntor.py:358`, `bin/disjuntor.py:1538`, `bin/disjuntor.py:1562`, `bin/disjuntor.py:1710`

Na busca em `bin/`, não encontrei leitor de transcript com posição persistida reaproveitável. `ultima_fala` e `medir_contexto` usam `seek/tell` para ler uma cauda fixa. O cache de B1 guarda a última checagem do agente, e a foto do RELATO compara inode, mtime, tamanho e conteúdo dentro da observação. A triagem guarda número de linhas, mas relê a trilha inteira. O exemplo mais próximo de leitura por byte é `hash12_depois`, de `chamadas.log`, que recebe a posição do chamador. `bin/disjuntor.py:594`, `bin/disjuntor.py:1024`, `bin/disjuntor.py:1421`, `bin/disjuntor.py:2412`, `bin/orcamento_contexto.py:114`, `bin/retencao_disco.py:184`

## 5. Chamadores e contratos

| Função | Chamadores encontrados e o que usam |
|---|---|
| `julga_b3` | `_pretool` no commit exige `registrada == [True]`; no Bash que abre Codex verificador com obra e no `Agent` verificador final com obra, usa o efeito da varredura. `estado_b3` usa `paradas`, desconhecimento global e por obra, soltas e registros quando ainda não recebeu um julgamento. `estados_b3` coleta esses dados uma vez e os repassa para cada obra. O Stop usa as contagens `(n, nc)` e os motivos global e por obra para avisos. `bin/disjuntor.py:3365`, `bin/disjuntor.py:3376`, `bin/disjuntor.py:3389`, `bin/disjuntor.py:1829`, `bin/disjuntor.py:1844`, `bin/hook_stop_fila1.py:1627` |
| `decide_b3` | `julga_b3` lê `DecisaoB3`, extrai os atributos e devolve `(dict de paradas, motivo global ou None)`. Exceção vira `({}, motivo)` e trilha `FALHA`. Em `test_disjuntor.sh`, `b3_atomico` faz quatro chamadas diretas para testar presença de obra parada e fronteira da fotografia. `b3_v4` chama pelo helper `parada`, também por presença. Todas essas chamadas de teste passam `transcript_path=None`. `bin/disjuntor.py:1723`, `bin/disjuntor.py:1807`, `bin/tests/test_disjuntor.sh:978`, `bin/tests/test_disjuntor.sh:984`, `bin/tests/test_disjuntor.sh:988`, `bin/tests/test_disjuntor.sh:1020`, `bin/tests/test_disjuntor.sh:1060` |
| `estados_b3` | `merge_obra` na decisão final, sem `transcript_path`. Espera `{obra: (estado, motivo, solta)}`, recusa `PARADA` com rc 3 e recusa estado diferente de `LIVRE` ou registro alterado com rc 4. A primeira fase também chega ao B3 sem transcript, via `estado_b3`. `bin/disjuntor.py:1829`, `bin/disjuntor.py:2171`, `bin/disjuntor.py:2208`, `bin/commit_msg.sh:39` |
| `_reprovacoes_finais` | `_le_transcripts`, dentro de `decide_b3`, espera `(achados, sem_obra)` e o preenchimento de `SelosB3`. `test_hook_stop_borda.sh::casos_b3` substitui a fonte por uma função de mesma assinatura, devolvendo `({}, [])` ou `({'aid-1': 'OBRA-X'}, [])`. As outras referências a essas APIs nos testes são comentários ou âncoras de mutantes. `bin/disjuntor.py:1535`, `bin/tests/test_hook_stop_borda.sh:244`, `bin/tests/test_disjuntor.sh:2151`, `bin/tests/test_disjuntor.sh:2171`, `bin/tests/test_b3_solta_sozinho.sh:1748`, `bin/tests/test_b3_solta_sozinho.sh:1757` |

## 6. Selos a preservar

- **`test_disjuntor.sh`** — `b3`, `b3_topo`, `b3_limiar`, `b3_atomico`, `b3_v4`, `b3_codex`, `b3_final_sem_obra`, `b3_sem_obra_historico` e os `b3cx_*` da lista `CASOS`. A varredura no commit é coberta pelo mutante `v2-commit-nao-varre`. `bin/tests/test_disjuntor.sh:1839`, `bin/tests/test_disjuntor.sh:2171`
- **`test_b3_solta_sozinho.sh`** — manter a lista `CASOS` completa. Para a leitura incremental, os casos mais diretos são `c_t2_le_transcript_fresco`, `c_reprovacao_continuada`, `c_reprovacoes_acumulam`, `c_independente`, `c_aprovador_aberto_antes`, `c_reprovada_de_outro_transcript`, `c_meta_ilegivel_conta_contra`, `c_meta_ilegivel_guarda_arvore`, `c_meta_sem_papel_conta_contra`, `c_sem_obra_ilegivel_recusa`, `c_estado_ilegivel_recusa`, `c_arquivada_nao_trava` e `c_pretool_sh_efeito_da_chamada`. `foto-velha-no-t2` precisa continuar a derrubar o controle que congela a fotografia de T1. `bin/tests/test_b3_solta_sozinho.sh:1343`, `bin/tests/test_b3_solta_sozinho.sh:1756`
- **Bordas** — `test_hook_stop_borda.sh::casos_b3`, com `b3-par` e `b3-trilha-identidade`, e `test_mao_unica.sh::casos_merge`, que força `PARADA` para testar a porta. `bin/tests/test_hook_stop_borda.sh:244`, `bin/tests/test_mao_unica.sh:153`

## 7. REDs propostos e comportamento atual

| Caso | O que provar |
|---|---|
| **(a) Append entre leituras** | Anexar um `REPROVADO` Opus com `\n` ao **mesmo inode** depois de T1, durante a prova Git. T2 deve gravar a ocorrência nova e reavaliar a candidata. Repetir na fronteira entre a pré-varredura e T1 para preservar o recibo. Hoje as releituras cobrem ambos. `c_t2_le_transcript_fresco` cobre a chegada de **outro arquivo** em T2. `c_reprovacao_continuada` usa reescrita da fixture, então vale acrescentar o controle de append no mesmo inode. `bin/disjuntor.py:1545`, `bin/disjuntor.py:1562`, `bin/disjuntor.py:1716`, `bin/tests/test_b3_solta_sozinho.sh:70`, `bin/tests/test_b3_solta_sozinho.sh:338`, `bin/tests/test_b3_solta_sozinho.sh:1062` |
| **(b) Posição corrompida ou ilegível** | Cobrir tipo errado, posição negativa, além de EOF, dentro de linha e posição incompatível com o resumo. Em cada caso, começar no byte zero e achar uma reprovação anterior à posição adulterada. Hoje toda abertura começa do zero. O selo de estado global ilegível cobre um contrato diferente. `bin/disjuntor.py:380`, `bin/disjuntor.py:463`, `bin/tests/test_b3_solta_sozinho.sh:756` |
| **(c) Encolhimento ou inode novo** | Depois de ler um agente, truncar o arquivo ou substituí-lo no mesmo caminho por outro de tamanho igual ou maior. Conferir a saída da fonte contra leitura integral, inclusive remoção dos selos anteriores da fotografia atual. Hoje reabrir do início já observa a troca. `bin/disjuntor.py:463`, `bin/disjuntor.py:1142`, `bin/disjuntor.py:1538` |
| **(d) Linha parcial** | Dividir um handback JSON entre duas leituras. A primeira posição fica no último `\n`. A segunda conta o handback concluído uma vez. Incluir um JSON já válido sem `\n` para verificar a saída provisória que o HEAD hoje aceita. O HEAD recupera o fragmento inválido na releitura, pois sempre volta ao início. `bin/disjuntor.py:463`, `bin/disjuntor.py:729` |
| **(e) Agente novo** | Criar o par JSONL/meta entre duas observações com posição já aquecida. Deve aparecer na próxima enumeração. Hoje está coberto pelo `glob` a cada passe e por `c_t2_le_transcript_fresco`. `bin/disjuntor.py:1142`, `bin/tests/test_b3_solta_sozinho.sh:1062` |
| **(f) Meta muda ou chega depois** | Com o JSONL intacto, provar ausente → `verificador` e outro papel válido → `verificador`, além da transição inversa. Conferir `achados` e a passagem entre `selos.ilegiveis` e `selos`. Hoje o meta é relido a cada passe. `c_meta_sem_papel_conta_contra` já cobre papel inválido → `verificador` sem reescrever o JSONL. `bin/disjuntor.py:1115`, `bin/disjuntor.py:1142`, `bin/tests/test_b3_solta_sozinho.sh:793` |

## 8. Medida PRONTO sem commit real [nao verificado]

A sonda com estado em memória mediu **1,802–2,175 s**, mediana **1,832 s**, em cinco chamadas, com duas varreduras por chamada e nenhum commit executado. Use o comando abaixo a partir de cada versão, com o mesmo transcript e os mesmos insumos da raiz. Compare a primeira amostra com as chamadas seguintes, que carregam o estado da chamada anterior. A sonda mede `pretool`, incluindo o B3 e suas consultas Git, com persistência simulada em memória. Trava de disco, publicação do estado e PREPARA-CLEAR ficam fora. O resultado depois da mudança está [nao verificado]. `bin/disjuntor.py:358`, `bin/disjuntor.py:1183`, `bin/disjuntor.py:3337`, `bin/disjuntor.py:3365`, `bin/disjuntor.py:3468`

```bash
HOOK_STOP_RAIZ=/home/ronald/saas-hasner PYTHONPATH="$PWD/bin" python3 -B - \
  /home/ronald/.claude/projects/-home-ronald-saas-hasner/5337e17f-eea4-4a20-bdaf-df9d13c1e5be.jsonl <<'PY'
import json
import sys
import time

import disjuntor as d

estado = json.dumps(d.ler_estado())

def com_estado(fn, raiz=None, gravou=None, anuncia=None):
    global estado
    copia = json.loads(estado)
    resultado = fn(copia)
    estado = json.dumps(copia)
    if gravou is not None:
        gravou.append(True)
    if anuncia is not None:
        anuncia(True)
    return resultado

d._com_estado = com_estado
d.trilha = lambda *args, **kwargs: None

payload = {
    'tool_name': 'Bash',
    'transcript_path': sys.argv[1],
    'cwd': d.RAIZ,
    'tool_input': {'command': 'git commit -m medicao'}, [nao verificado]
}

agora = time.time()
for amostra in range(1, 6):
    inicio = time.perf_counter()
    negativa = d.pretool(payload, agora)
    print(amostra, f'{time.perf_counter() - inicio:.3f}s', 'negativa=', negativa)
PY
```

## 06/12 18:12 · sessao 45b5e0af1c13 · UI-RESCISAO · sonda · origem=Code

RESUMO: bloqueia 1 | proximo: localizar o anexo sonda_txt.py | onde: app/folha/export.py:247

`python3 -B sonda_txt.py` retornou `[Errno 2] No such file or directory`. A saída raspada informa zero em `linhas_com_codigo` para os cinco FMs. O critério aplicado pela sonda e a presença de cada matrícula no TXT vigente ficam [nao verificado]. [nao verificado]

| FM | `codigo_dominio` | Exportação | Linhas no TXT | `linhas_com_codigo` informado | Presença, linhas, rubricas e valores |
|---:|---:|---:|---:|---:|---|
| 2782 | `273` | 14 | 15 | 0 | [nao verificado] |
| 2790 | `386` | 14 | 15 | 0 | [nao verificado] |
| 3321 | `396` | 14 | 15 | 0 | [nao verificado] |
| 3830 | `1532` | 19 | 261 | 0 | [nao verificado] |
| 4957 | `336` | 25 | 9 | 0 | [nao verificado] |

O layout exige igualdade do campo inteiro `linha[2:12]` com `codigo_dominio.strip().zfill(10)` em um registro `10` de 43 caracteres. Uma busca pelo código curto na linha inteira pode casar por acaso com a competência, a rubrica ou o valor. A rubrica fica em `linha[18:22]` e o valor bruto em `linha[24:33]`, em dias inteiros ou centésimos conforme o tipo da rubrica. O registro `11` traz apenas a data vinculada ao lançamento de falta. [app/folha/export.py:834](/home/ronald/codex_ws/676e5b7efe4be624375422df7d1a265fac629412/app/folha/export.py:834) · [app/folha/export.py:247](/home/ronald/codex_ws/676e5b7efe4be624375422df7d1a265fac629412/app/folha/export.py:247) · [app/folha/export.py:34](/home/ronald/codex_ws/676e5b7efe4be624375422df7d1a265fac629412/app/folha/export.py:34) · [app/folha/export.py:215](/home/ronald/codex_ws/676e5b7efe4be624375422df7d1a265fac629412/app/folha/export.py:215)

Uma igualdade nesse campo comprovaria a presença da matrícula no arquivo. O registro `10` não carrega o ID do FM. A importação efetiva no Domínio fica [nao verificado]. [app/folha/export.py:34](/home/ronald/codex_ws/676e5b7efe4be624375422df7d1a265fac629412/app/folha/export.py:34)

## 06/12 18:10 · sessao de71257c0699 · UI-RESCISAO · sonda · origem=Code

RESUMO: achado 5 | proximo: conferir as matrículas no TXT vigente | onde: app/docs/RELATO.md:590

A reexecução local ficou bloqueada na localização de `sonda_envelope.py` com `No such file or directory`. Faltaram o arquivo da sonda e o acesso à base para uma nova leitura [nao verificado]. O envelope abaixo usa a saída raspada fornecida.

| FM / colaborador | Empresa / competência | Admissão → demissão | Gravado no FM, em horas | `ExportacaoDominio` / CPF no TXT vigente | DINHEIRO |
|---|---|---|---|---|---|
| 2782 / col35 | 4 / 07/2026 | 13/02/2023 → 14/06/2026 | Trabalhadas 0,00 · intra indenizada 0,00 · banco 0,00 | Sim, IDs 12, 13, 14. Vigente 14, 15 linhas. `cpf_no_txt=False` | **DINHEIRO 1 / L-113**, exportada sem linha na GUARDA |
| 2790 / col47 | 4 / 07/2026 | 23/09/2025 → 15/06/2026 | Trabalhadas 0,00 · intra indenizada 0,00 · banco 0,00 | Sim, IDs 12, 13, 14. Vigente 14, 15 linhas. `cpf_no_txt=False` | **DINHEIRO 1 / L-113**, exportada sem linha na GUARDA |
| 3321 / col510 | 4 / 07/2026 | 27/04/2026 → 06/02/2026, demissão anterior à admissão | Trabalhadas 7,00 · intra indenizada 0,00 · banco −177,80 | Sim, IDs 12, 13, 14. Vigente 14, 15 linhas. `cpf_no_txt=False` | **DINHEIRO 1 / L-113**, exportada sem linha na GUARDA |
| 3830 / col393 | 2 / 08/2026 | 15/09/2025 → 13/05/2026 | Trabalhadas 0,00 · intra indenizada 0,00 · banco 0,00 | Sim, IDs 18, 19. Vigente 19, 261 linhas. `cpf_no_txt=False` | **DINHEIRO 1 / L-113**, exportada sem linha na GUARDA |
| 4957 / col41 | 4 / 09/2026 | 01/02/2024 → 12/11/2023, demissão anterior à admissão | Trabalhadas 12,73 · intra indenizada 1,00 · banco −177,94 | Sim, IDs 22, 25. O 22 foi invalidado. Vigente 25, 9 linhas. `cpf_no_txt=False` | **GUARDA / DINHEIRO 2** |

- **Fechamento e vigência.** Os cinco FMs estão `aprovado`. Nos cinco, estão zeradas as horas noturnas, extras totais e suas cinco subdivisões, folga trabalhada, atraso, saída antecipada, falta e reflexo DSR. A sonda anterior registrou os cinco fora do universo da competência. O corte exato de cada empresa [nao verificado]. `app/ponto/models.py:408–431`, `app/ponto/models.py:470–471`, `app/colaboradores/models.py:319–325`, `app/ponto/janelas.py:48–69`, `app/ponto/services/fechamento.py:555–565`, `app/docs/RELATO.md:590`.
- **Leitura da rescisão.** A tela formata o `saldo_banco_horas` em duas casas e usa o FM aprovado ou exportado mais recente do colaborador. Os saldos da tabela são os que aparecem se esses FMs forem os selecionados. A seleção efetiva e os totais exibidos no resumo do espelho [nao verificado]. `app/folha/services/rescisao.py:71–85`, `app/folha/services/rescisao.py:101–125`, `app/relatorios/pdf_espelho.py:237–245`, `app/templates/folha/_rescisao_posicao.html:27–39`.
- **TXT e guarda.** A exportação vigente é a mais recente por empresa e competência, com desempate por ID, e conta como entregue no sistema se estiver válida. A GUARDA exige essa exportação e uma entrada para a competência, que existe para 09/2026. O TXT identifica os lançamentos por `codigo_dominio`. O dado fornecido traz apenas `cpf_no_txt=False` para a checagem individual. Presença de rubrica por matrícula, importação no Domínio e dinheiro efetivamente enviado por colaborador [nao verificado]. `app/folha/models.py:75–102`, `app/folha/models.py:134–137`, `app/folha/export.py:693–699`, `app/folha/export.py:834–843`, `app/ponto/services/fechamento.py:39–53`, `app/ponto/services/fechamento.py:1866–1878`, `app/docs/LEIS.md:156`.

_11001 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
