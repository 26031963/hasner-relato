# CODEX-ESTADO

> Ultima resposta processada: **28/12/2026 17:19** · publicado em **28/12/2026 17:19** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 28/12 17:19 · sessao c535eeeff7b3 · AUSENCIA-UMA-VIGENTE · leitura · origem=Code

RESUMO: achado | A folha soma registros de falta que perderam na cobertura do dia; há leitores diretos, leitores do gravado e um caminho adicional no cartão de período livre | proximo: unificar a leitura em uma porta de folha, com vigência fixa por empresa | onde: app/folha/export.py:125

## 1. Os leitores

### Folha, rescisão e cartão

| Sítio | O que lê hoje e contexto disponível | Veredito |
|---|---|---|
| app/folha/export.py:71 | Registros aprovados que intersectam o período. | NAO MUDA. Conserva a seleção de registros. |
| app/folha/export.py:125 | Soma minutos dos tipos que descontam. Recebe período, precisa receber empresa e cobertura. | PASSA A LER A REGRA. |
| app/folha/export.py:169 | Expande e lista todas as datas descontáveis. Período livre. | PASSA A LER A REGRA. |
| app/folha/export.py:184 | Converte empresa e competência em janela. | PASSA A LER A REGRA pela porta anterior. |
| app/folha/export.py:215,853 | Monta 8792 com `len(datas)` e uma linha 11 por data. Recalcula datas ao emitir. | PASSA A LER A REGRA. A montagem permanece. |
| app/folha/export.py:1183 | Homologação da rubrica de falta. Empresa e competência disponíveis. | PASSA A LER A REGRA. |
| app/folha/export.py:419,467 | Rubricas de horas do fechamento. O reflexo do DSR é calculado no Domínio. | NAO MUDA. |
| app/folha/services/rescisao.py:103,128 | Datas descontáveis do início da competência até o desligamento, limitadas aos dias encerrados. Empresa disponível. | PASSA A LER A REGRA. |
| app/folha/services/rescisao.py:107,129 | Relação histórica de ausências aprovadas. | NAO MUDA. |
| app/relatorios/cartao_pela_celula.py:73,85 | Datas recalculadas e horas fornecidas pelo fechamento. Empresa e competência disponíveis. | PASSA A LER A REGRA nas datas. |
| app/relatorios/cartao_pela_celula.py:119,140,178 | Datas recalculadas e horas da lavratura diária. Aceita período livre. | PASSA A LER A REGRA nas datas. |
| app/relatorios/cartao_pela_celula.py:419,425,473 | Datas de falta, resumo parcial e dias em aberto. | PASSA A LER A REGRA, preservando os dias decididos. |
| app/relatorios/pdf_espelho.py:241,479 | Recebe o espelho e imprime dias e horas. | PASSA A LER A REGRA por `folha_manda`. |

**Rescisão e TXT:** o TXT mensal exclui quem sai pelo módulo próprio da rescisão. As rotas encontradas na cópia oferecem posição, lista, histórico e PDF. TXT específico da rescisão [nao verificado]. app/folha/export.py:54,985; app/folha/urls.py:13.

### Ponto, telas e app

| Sítio | O que pergunta | Veredito |
|---|---|---|
| app/ponto/services/fechamento.py:933,1181 | Minutos de falta por dia. Já possui empresa, competência, cobertura folha e dias inteiros. | PASSA A LER A REGRA, entregando a cobertura carregada. |
| app/ponto/services/dia_pago.py:149,292 | Recebe o mapa de faltas e grava horas. | LE O GRAVADO nos consumidores. O escritor recebe o mapa corrigido. |
| app/ponto/services/dia_decidido.py:348 | Dias com furo, órfãs ou turno aberto ainda sem decisão. | NAO MUDA o derivador. Corrigir o conjunto recebido. |
| app/ponto/services/efeito_ausencia.py:29 | Dias justificados, suprimidos, inteiros e abono parcial. | JA SEGUE A COBERTURA. |
| app/escala/utils.py:1289 | Classificação do dia pela ausência vencedora. | JA SEGUE A COBERTURA. |
| app/ponto/status_dia.py:288,307 | Estado lavrado da célula e classificação do dia. | LE O GRAVADO ou JA SEGUE A COBERTURA, conforme a entrada. |
| app/colaboradores/services/calendario.py:718,867,1010 | Palavra do dia, rubricas lavradas e contagem de estados. | JA SEGUE A COBERTURA e LE O GRAVADO. |
| app/ponto/services/espelho.py:609,1354,1376 | Cobertura do dia e totais, incluindo caminho de período livre. | PASSA A LER A REGRA por `folha_manda`. |
| app/colaboradores/services/situacional.py:117 | Presença, adesão, turnos, disputas e justificativas pendentes. | NAO MUDA. |
| app/folha/retrato_folha.py:135,1364 | Retrato e causas gravadas. | LE O GRAVADO. |
| app/api/views.py:1560 | Estado do dia e palavra do espelho para o app. | JA SEGUE A COBERTURA e LE O GRAVADO. |
| app/api/views.py:1867 | Últimos registros de ausência, status e minutos originais. | NAO MUDA. Histórico de atos. |
| app/ponto/views.py:2195,2253 | Lista administrativa de ausências e seus efeitos individuais. | NAO MUDA. Permite ao DP localizar os registros. |
| app/ponto/services/dias_em_aberto.py:80 | Conta os dias em aberto publicados pelo espelho/PDF. | PASSA A LER A REGRA indiretamente. |

### Inteligência, comandos e férias

| Sítio | Pergunta e unidade atual | Veredito recomendado |
|---|---|---|
| app/inteligencia/resumo.py:40,44 | Quantidade de registros aprovados que descontam, sem janela de competência. | PASSA A LER A REGRA. Registro continua contado enquanto tiver dia descontável. |
| app/inteligencia/management/commands/calcular_scores.py:7 | Penalidade de assiduidade por registro não rejeitado e não abonado. Inclui pendentes. | PASSA A LER A REGRA para o subconjunto de faltas aprovadas. |
| app/inteligencia/management/commands/calcular_scores.py:24,91 | Horas de falta e atraso para pontualidade. Lê `fechamento_lido`. | PASSA A LER A REGRA indiretamente. |
| app/inteligencia/management/commands/gerar_alertas.py:54 | Recorrência de três ou mais registros não rejeitados e não abonados. | PASSA A LER A REGRA para faltas aprovadas integralmente cobertas. |
| app/inteligencia/views.py:239,539 | Ranking denominado «Top faltosos», atualmente conta todos os registros, inclusive abonos e pendentes. | PASSA A LER A REGRA apenas para retirar faltas aprovadas alcançadas. A correção geral do ranking fica fora. |
| app/inteligencia/views.py:128 | Inventário de registros por tipo. | NAO MUDA. |
| app/relatorios/views.py:206,227 | Absenteísmo por quantidade de registros e dias aprovados, em mês civil. Empresa carregada. | PASSA A LER A REGRA. Retira dias efetivos de falta e mantém ocorrência enquanto sobrar dia. |
| app/api/views_mensageria.py:709,1043 | Copiloto, inventário de ausências por tipo/status. | NAO MUDA. |
| app/colaboradores/services/detalhe.py:104,115 | Histórico 360 e fechamento mensal. | NAO MUDA o histórico. LE O GRAVADO no fechamento. |
| app/ferias/models.py:144 | Registros aprovados de falta no período aquisitivo. | PASSA A LER A REGRA especial do item (4). |
| app/ferias/services.py:405 | Converte quantidade de faltas em dias de direito. | PASSA A LER A REGRA pelo modelo. |
| app/ponto/management/commands/rejulgar_ausencia_em_folga.py:24 | Diagnóstico de ausência em folga. | NAO MUDA. |
| app/ponto/management/commands/ausencias_sem_efeito_na_celula.py:29,51 | Diagnóstico de ausência e efeito na célula. | NAO MUDA. |

Os comandos de score, alerta, ranking e absenteísmo trabalham com registros ou janelas civis. Precisam receber a competência da empresa e cobertura para a parcela alcançada. O impacto nesses indicadores não consta da sonda [nao verificado].

**Lista de juízes:** autoridades de ausência e férias em `app/core/juizes.py:264`, leitores de espelho/cartão em `:885`, score e copiloto em `:979`, relatórios em `:1047`. A obra migra leitores das autoridades existentes.

## 2. O ponto único

Recomendo uma porta interna em `app/folha/export.py:125`, compartilhada pelas funções públicas atuais:

```python
faltas_na_janela(
    colaborador, ini, fim, *,
    empresa=None, competencia=None,
    cobertura=None, dias_inteiros=None,
)
```

A resposta precisa conservar parcelas por registro e dia, com minutos e indicação de desconto efetivo. Isso permite produzir:

- Mapa de minutos somados por dia.
- Lista ordenada de datas descontáveis, inclusive multiplicidade.
- Conjunto de datas originalmente decididas.
- Registros que ainda possuem algum dia descontável.

Hoje os minutos são agregados em mapa e as datas são acrescentadas a uma lista. Transformar diretamente as chaves do mapa em datas alteraria a contagem quando coexistem registros descontáveis no mesmo dia. app/folha/export.py:140,159.

**Consultas**

- Com empresa carregada, `janela_atual` resolve a competência sem SQL por dia. Pode-se percorrer competência por competência, como já faz `competencias_do_intervalo`. app/ponto/janelas.py:48,71; app/ponto/services/dia_pago.py:786.
- Fechamento entrega `_dias_aus_inteira` ou `_cob_folha` já calculados. app/ponto/services/fechamento.py:936.
- Espelho entrega os dias inteiros de `_aut.efeitos` no recorte correspondente. app/ponto/services/espelho.py:1358; app/ponto/services/efeito_ausencia.py:65.
- Para os demais leitores, consultar cobertura somente quando existir falta em dia elegível. `None` significa cobertura ainda não consultada. Um mapa vazio também é resposta. A carga em lote existente faz uma consulta para todos os colaboradores da janela por finalidade. app/ponto/turnos.py:3426.

Meta de custo adicional no fechamento e no cartão com cobertura carregada: **zero consultas de cobertura**. A confirmação por testes de consultas ainda está [nao verificado]. [nao verificado]

## 3. Desde quando

Há três fatos distintos no código.

- Competência do dia é o mês/ano do fim da janela de apuração da empresa. app/ponto/janelas.py:48,71.
- `GUARDA_COMPETENCIA` possui atualmente a linha 09/2026. A guarda efetiva de escrita também exige exportação vigente. app/ponto/services/fechamento.py:39,1951.
- `competencia_entregue` verifica existência de TXT vigente e não invalidado. Possui entrada para exportações previamente carregadas. app/folha/export.py:670,696.

**Decisão recomendada:** declarar a vigência da falta em um único lugar na porta de exportação. No pouso, fixar início em 12/2026 e cadastrar as empresas com início em 01/2027 caso já tenham entregue dezembro. Reaproveitar o precedente do horizonte literal, que permanece independente de quando o TXT é gerado. app/ponto/services/cartorio.py:288; app/docs/LEIS.md:147.

O estado de entrega na hora da leitura não pode determinar novamente o início, pois `competencia_entregue` responde ao estado vigente do arquivo naquele momento. app/folha/export.py:704.

| Dia no cartão livre | Resposta pretendida pelo corte |
|---|---|
| Competência 11/2026 | Conta antiga da falta. |
| Competência 12/2026, empresa elegível | Conta nova, excluindo exclusivamente falta coberta por abono integral vencedor. |
| Competência 12/2026, empresa que entregou antes do pouso | Conta antiga. | [nao verificado]
| Competência 12/2026, empresa que entregar depois do pouso | Mantém a conta nova. | [nao verificado]

A tabela expressa o aval fornecido. A configuração por empresa ainda precisa ser determinada no pouso [nao verificado]. [nao verificado]

## 4. Falta de vários dias

O rateio usa a expansão completa do registro como denominador, mesmo quando o recorte pega apenas parte dele. app/folha/export.py:95,117.

Exemplo proposto para teste: falta de três dias com 1.440 minutos. Um dia coberto deixa de descontar, e os outros dois continuam com 480 minutos cada. [nao verificado]

- O rateio ocorre antes da exclusão.
- A competência é avaliada para cada dia.
- Se o registro cruza 11 e 12, seus dias antigos conservam a parcela original.
- Falta descoberta com zero minutos continua contando como data.

Fundamento: app/folha/export.py:95,125; app/folha/tests/test_bug8792_rateio_da_falta_por_dia.py:70,101.

## 5. O que não muda

O catálogo vigente é consultado em `app/ponto/catalogo/ausencias.py:269,336`. A sonda fornecida informa seis tipos descontáveis em produção [nao verificado independentemente].

| Caso de sobreposição | Conta atual | Conta do corte |
|---|---|---|
| Falta e abono integral vencedor | Desconta falta. | Retira falta no dia elegível. |
| Falta vencedora | Desconta falta. | Conserva o desconto. |
| Falta e abono parcial | Desconta falta. | Conserva o desconto. |
| Falta e vencedora INSS ou feriado em folga com efeito SUPRIME | Desconta o registro de falta. | Conserva o desconto. |
| Atraso, saída antecipada, suspensão, desligamento ou declaração de acompanhante sem abono, com abono integral vencedor | Desconta os registros cujo efeito é DESCONTA. | Conserva esses registros. |

Fundamento: app/folha/export.py:140,181; app/ponto/turnos.py:2678,2808; app/folha/export.py:465.

A suspensão merece RED próprio. Seu valor no catálogo estático é SUPRIME, enquanto a sonda informa DESCONTA no catálogo vigente. app/ponto/catalogo/ausencias.py:89,269.

A porta comum permite lançamento de abono sobre falta. Existe também caminho de criação com `retornar_mesmo_tipo`, e a restrição do modelo diferencia tipo e data inicial. Assim, a coexistência de outros tipos é representável no armazenamento. app/ponto/precedencia.py:136,514; app/ponto/services/ausencia.py:607; app/ponto/models.py:842.

Casos reais em produção envolvendo os outros cinco tipos, INSS, feriado em folga ou parcial sobre a falta [nao verificado].

## 6. Status

`cobertura_ausencia_periodo(..., para='folha')` considera ausências aprovadas. A cobertura para cobrança admite ausências ainda não rejeitadas. app/ponto/turnos.py:2604.

**Pendente não retira falta aprovada.** A retirada exige a vencedora da cobertura folha, efeito ABONA e cobertura integral, segundo `dias_com_ausencia_de_dia_inteiro`. app/ponto/turnos.py:2808,2872.

O desempate continua por data inicial mais recente e PK maior. A falta lançada no meio de um atestado iniciado anteriormente pode continuar vencendo. app/ponto/turnos.py:2880,2912.

## 7. Tela e folha do mesmo dia

**Primeira borda: dias em aberto.** Hoje `datas_falta_janela` também fornece o conjunto de dias decididos que `datas_em_aberto_de` subtrai dos furos, órfãs e turnos abertos. Retirar uma data dos descontos e do conjunto de decisões pode reabrir indevidamente o dia. app/relatorios/cartao_pela_celula.py:419,473; app/ponto/services/dia_decidido.py:348.

Recomendação: conservar no subtraendo as datas de falta retiradas pelo abono. A falta financeira desaparece e a decisão humana permanece.

**Segunda borda: cartão livre.** Fora de uma competência exata, o caminho comum ainda pode publicar `dias_falta` e `horas_falta` vindos do motor, mesmo tendo consultado as datas decididas da folha. app/ponto/services/espelho.py:1354; app/relatorios/cartao_pela_celula.py:380,419,421.

O construtor precisa aplicar a mesma resposta de falta ao trecho elegível do período livre. O RED que cruza 11 e 12 deve provar também a preservação do trecho antigo. Uma diferença adicional nesse trecho bloqueia o pouso pelo aval [nao verificado]. [nao verificado]

**Terceira borda: gravado desatualizado.** Estado da célula e dinheiro do dia podem ser lidos do gravado. Provar após a relavratura a concordância entre calendário, espelho, cartão, PDF, app e fechamento. app/ponto/status_dia.py:288; app/colaboradores/services/calendario.py:867.

**DSR:** já considera datas justificadas e suprimidas obtidas da cobertura. Há teste das duas ordens de lançamento: falta vencedora perde o DSR, abono vencedor preserva. app/ponto/services/fechamento.py:936; app/ponto/motor_calculo_v2.py:3028,3905; app/ponto/tests/test_fechamento_ausencia_pela_autoridade.py:57,67.

## 8. Férias

`faltas_periodo` conta registros cuja data inicial pertence ao período aquisitivo. O registro pode possuir vários dias e vale uma unidade. app/ferias/models.py:144.

`aplicar_art130` converte essa quantidade em 30, 24, 18, 12 ou zero dias de direito. `sincronizar_status_periodo` chama o cálculo e grava o período. app/ferias/models.py:52; app/ferias/services.py:367,405.

Recomendação para o item (4):

1. Preservar a seleção dos registros pela data inicial.
2. Verificar se o início está em competência elegível.
3. Expandir todos os dias do registro, inclusive os que ultrapassam o período aquisitivo.
4. Excluir uma unidade somente se todos os dias estiverem integralmente cobertos pela regra.

Fundamento: app/ferias/models.py:144; app/ponto/turnos.py:2927; app/folha/export.py:95.

**Consultas estimadas**

- Hoje: um `COUNT`.
- Proposta: um `SELECT` de registros.
- Havendo candidatos: uma consulta de cobertura para toda a janela necessária, reaproveitável.
- Colaborador e empresa não carregados: até duas consultas adicionais. Catálogo frio: mais uma leitura.

app/ferias/models.py:147; app/ferias/services.py:490; app/ponto/turnos.py:2893; app/ponto/catalogo/ausencias.py:240. Contagem executada [nao verificado].

Saldo, venda e situação das férias leem `dias_direito` gravado. Também existe edição administrativa desse campo. app/ferias/models.py:219,237; app/ferias/situacao.py:179; app/ferias/services.py:846.

A sonda fornecida encontrou **13 períodos e zero mudanças de faixa** [nao verificado independentemente].

## 9. O gravado

A chamada recomendada para uma pessoa é:

```python
recalcular_fechamento_mes(
    mes, ano,
    empresa_id=empresa_id,
    colaborador_ids=[colab_id],
    propagar_falha=True,
    retornar_barrados=True,
)
```

A porta aceita esse escopo em `app/ponto/services/fechamento.py:654,731`.

Ela regrava:

- Horas trabalhadas, extras, noturnas, atraso, saída, falta e intrajornada.
- DSR, saldo de banco, previsão, abono e realização.
- Inconsistências, causas e carimbos.
- `DiaPago`, versões motor e oráculo.

app/ponto/services/fechamento.py:1423,1465,1540; app/ponto/services/dia_pago.py:381.

A célula é lida pela grade. Escrita direta de célula, cadastro de autorização de HE ou lançamento independente de banco nesta porta [nao verificado]. app/ponto/services/fechamento.py:849,1003; app/folha/export.py:329.

**Antes, depois e reversão**

- Reutilizar `bin/snapshot_o263_comp10.py:98,123` para fotografar o mensal e ambas as versões diárias, inclusive ausências de linha antes da aplicação.
- Ensaiar a restauração conjunta existente em `bin/restore_o263_comp10.py:122,140`. A ferramenta possui transação, conferência e modo DRY.
- Adaptar o escopo para 12/2026 e 01/2027, com veto às empresas já entregues. A restauração recria IDs artificiais de DiaPago e renova o carimbo mensal, comportamento documentado em `bin/snapshot_o263_comp10.py:20`.
- Comparar rubrica por rubrica, dia por dia, TXT, células e hashes das competências protegidas antes e depois. Fundamento: `.claude/skills/dinheiro-e-exportacao/SKILL.md:21,36`.

Há teste de reversão conjunta, remoção de mensal nascido depois da foto e rollback em falha. app/ponto/tests/test_reversao_mensal.py:212,231,268.

Pouso e ensaio de reversão desta obra [nao verificado]. [nao verificado]

## 10. Testes existentes e REDs [nao verificado]

| Teste na cópia | O que afirma | Destino | [nao verificado]
|---|---|---|
| app/folha/tests/test_export_range.py:27,40 | `test_falta_range_expande_todos_os_dias`, `test_range_cruzando_borda_da_janela_recorta` | Preservar e acrescentar exclusão de um dia. |
| app/folha/tests/test_integracao.py:74,92 | `test_bloco_8792_e_datas`, `test_janela_status_tipo_ordem` | Preservar layout, status e ordem. |
| app/folha/tests/test_bug8792_rateio_da_falta_por_dia.py:53,70,82,101 | Rateio completo, cruzamento, frações e data com zero minutos. | Preservar. |
| app/folha/tests/test_inventario_folha.py:219,242 | `test_FOL_07_falta_decidida_na_rubrica`, `test_FOL_08_falta_e_dsr_ficam_em_rubricas_distintas` | Preservar. |
| app/relatorios/test_espelho_ausencia_pela_autoridade.py:43,56 | Falta ou atestado vence conforme ordem. | Acrescentar a prova financeira de 12 em diante. |
| app/ponto/tests/test_fechamento_ausencia_pela_autoridade.py:57,67 | Ordem da cobertura decide DSR. | Preservar DSR e provar a falta zerada. |
| app/relatorios/tests/test_falta_um_significado.py:121 | `test_MORDE_o_furo_sem_decisao_nao_vira_falta_e_nao_some` | Acrescentar abono vencedor sem reabrir decisão. |
| app/ponto/tests/test_h12h06b_parcial_pelo_juiz.py:140 | Abono integral restitui DSR e parcial não restitui. | Preservar. |
| app/folha/tests/test_rescisao.py:287,322 | PDF parcial distingue falta decidida, abono lavrado e furo. | Acrescentar sobreposição. |
| app/ponto/tests/test_aus_espelho_2.py:28,43 | Resumo, score, alertas e absenteísmo. | Adaptar contratos da chamada e manter unidades. |
| app/ferias/test_art130.py:6 | Faixas de direito por quantidade de 

[truncado em 20000 de 25992 caracteres]

## 28/12 17:19 · sessao a196759fa3f8 · CENTRAL-DE-ACAO-LISTA-F3 · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 6 | proximo: abrir construtor | onde: app/docs/CORTES.md:2519

DIVERGENCIA: nenhuma identificada entre o aval fornecido e as regras vivas localizadas.

OBSERVACAO 1: escopo, teto de 15/40, releitura restrita e destino dos novos achados respeitam o aval literal. Permanecem as travas de lei e ! (x_1_aval.txt:1; CLAUDE.md:31).

OBSERVACAO 2: D-2 exige conferir também os receptores externos à lista, especialmente o onboarding e a publicação em tempo real. Se a segurança exigir alterar arquivo fora do aval, aplica-se D-4 (app/colaboradores/signals.py:86; app/ponto/realtime.py:22).

OBSERVACAO 3: V3 pode desfazer o ato ainda não confirmado. Erro recuperável exige preservar a batida e gravar o sinal de falha, conforme V4 e a lei (app/docs/CORTES.md:2519; app/chamados/services/lista_resolver_lavrada.py:379).

OBSERVACAO 4: a prova deve demonstrar também a mudança do caso na tabela pela porta real, conforme o caso de origem (app/docs/CORTES.md:2517).

OBSERVACAO 5: import tardio, volta intermediária, inteira certificada, opus final, APROVA-DIFF e deploy estão contemplados (app/docs/CORTES.md:2385,2522; CLAUDE.md:150; .claude/skills/raias-e-pouso/SKILL.md:47).

OBSERVACAO 6: entrega da competência nas três empresas, pouso separado e limite de 20 ms respeitam integralmente o corte (app/docs/CORTES.md:2519,2616).

NAO VERIFICADO: registro do aval das 17:10, identidade da base 486558267 e alterações específicas dessa base.
NAO VERIFICADO: contagens de produção, resultados da pista e segurança efetiva da futura D-2.

## 28/12 17:19 · sessao 5bbfac4c9446 · AUSENCIA-UMA-VIGENTE · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 9 | proximo: censo de leitores e brief do construtor | onde: x_1_aval.txt:12 [nao verificado]

**DIVERGENCIA**
- Nenhuma regra viva contrariada sem dispensa expressa do corte. (app/docs/LEIS.md:144,161,630)

**OBSERVACAO**
1. Medida confere com o corte: 10 dias, 9 pessoas, 5.540 minutos. Na 12, dois dias e 1.100 minutos. Férias: zero mudanças de faixa. (x_2_a_medida.txt:4-20)
2. POUSO-REGRAVA, L-092, L-113 e L-121 respeitadas. O corte mantém 10 e 11 como foto e preserva a 09. Acrescentar a prova de hash das guardadas e explicitar que o item (7) não alcança a 12 já entregue. (.claude/skills/dinheiro-e-exportacao/SKILL.md:20-44; x_1_aval.txt:9-11)
3. Férias: o art.130 manda contar falta e suspensão, mas o código conta apenas registros de falta. A O157 foi fechada sem obra. O corte preserva expressamente os demais tipos. (app/docs/BACKLOG.md:1627; app/ferias/models.py:144-150; x_1_aval.txt:6-8)
4. Minutos e datas confirmados: ambos percorrem todas as ausências aprovadas dos tipos que descontam. Datas preservam repetições. (app/folha/export.py:86,140-181)
5. Cobertura confirmada: uma ausência por dia, maior data e, no empate, maior PK. Ausência pendente **não pode vencer para folha**, que filtra somente aprovadas. (app/ponto/turnos.py:2604-2613,2872-2897,2906-2923)
6. DSR já recebe as datas abonadas pela cobertura. Basta provar o comportamento. (app/ponto/services/fechamento.py:934-953,992; app/ponto/motor_calculo_v2.py:3910-3925)
7. A regra única precisa alimentar minutos, datas e contagem por registro, preservando o rateio e os demais tipos. Incluir inteligência, férias, rescisão e cartão no censo. (app/folha/export.py:96-181; app/inteligencia/resumo.py:44; app/ferias/models.py:144; app/folha/services/rescisao.py:128; app/relatorios/cartao_pela_celula.py:419)
8. Explicitar no brief os itens (3) a (5) do corte: início da falta para férias, todos os dias cobertos, competência da empresa e reaproveitamento da cobertura carregada. (x_1_aval.txt:7-9; app/ponto/services/fechamento.py:2020)
9. Rito previsto está alinhado. A prova na sombra mede impacto e os testes certificam pela regra, com RED e mutantes. (CLAUDE.md:22-23,39-45,150-154; app/docs/LEIS.md:776)

**NAO VERIFICADO**
- Registro do aval de 28/12 na cópia. [nao verificado]
- Casos do item (2), estratificação sem falsos positivos ou negativos, entrega atual da 12 e dependência de outra obra viva. O dado fornecido não comprova esses pontos. [nao verificado]

## 28/12 17:16 · sessao 84e1c9b10016 · - · - · origem=Ronald (tmux)

- PASSA A LER A REGRA: fechamento `app/ponto/services/fechamento.py:933-951,1181-1183` possui cobertura folha e empresa/competência. Passar cobertura à porta, total gravado em :1288, mapa diário para lavratura em :1474 e :1540.
- JA SEGUE A COBERTURA: `app/ponto/services/efeito_ausencia.py:29-65`, `app/escala/utils.py:1289-1350`. Abono inteiro exige efeito ABONA e não parcial, `app/ponto/turnos.py:2808-2829`. DSR considera dias previstos sem trabalho e sem justificativa, `app/ponto/motor_calculo_v2.py:3028-3058,3905-3930`. Prova existente em `app/ponto/tests/test_fechamento_ausencia_pela_autoridade.py:57-75`.
- LE O GRAVADO: `app/ponto/services/dia_pago.py:149-164,292-294` recebe e grava mapa. `app/ponto/status_dia.py:288-305` prefere status lavrado quando disponível. `app/folha/retrato_folha.py:135-159,1364-1384` lê retrato e causa gravada. `app/ponto/services/fechamento.py:2277-2285` lê fechamento guardado, recalcula os demais.
- PASSA A LER A REGRA: `app/relatorios/cartao_pela_celula.py:418-475` deve manter dias retirados da falta no conjunto de decisões humanas. `app/ponto/services/dia_decidido.py:348-357` subtrai decididas da união de furos, órfãs e turnos abertos. `app/ponto/services/dias_em_aberto.py:80-142` herda resultado do PDF. No período livre, conferir aplicação dos totais em `app/relatorios/cartao_pela_celula.py:324-400`.
- JA SEGUE A COBERTURA/LE O GRAVADO: calendário lê cobertura cobrança para ícone, folha para palavra, D4 para estado e DiaPago para rubrica, `app/colaboradores/services/calendario.py:718-768,867-891,1010-1024`. Espelho repassa totais e decisões, `app/ponto/services/espelho.py:609,909,1376-1395`. API app `app/api/views.py:1560-1617` lê D4 e flag de pendência. Verificar status lavrado dos dois dias, pois pode envelhecer.
- PASSA A LER A REGRA: `app/inteligencia/resumo.py:40-58` conta registros de desconto aprovados, histórico e score gravados. `app/chamados/views.py:799-800`, `app/templates/chamados/fio_colaborador.html:62` apresenta faltas injustificadas. Preservar unidade registro, retirando registro só quando não sobrar dia efetivo. `app/relatorios/views.py:189-231` absenteísmo conta ocorrências e dias aprovados por tipo, janela civil, empresa carregada e cobertura ausente. Filtrar dias efetivos de falta; ocorrência permanece enquanto sobrar dia.
- `app/inteligencia/management/commands/calcular_scores.py:7-26,68-94` penaliza registros não rejeitados e não abonados, incluindo os pendentes. Aplicar porta apenas à falta aprovada coberta, preservando o restante. Pontualidade herda fechamento_lido. `app/inteligencia/management/commands/gerar_alertas.py:51-69` mesmo filtro para recorrência 3+. Confirmar se alerta deve contar ausência efetiva ou inventário de atos.
- NAO MUDA: ranking atual conta todos os tipos/status, coluna Ausências, `app/inteligencia/views.py:239-246,539-540`. Copiloto inventaria por tipo/status, `app/api/views_mensageria.py:709-786,1043-1100`. Lista administrativa por vigência/PK e chips por efeito do registro `app/ponto/views.py:2195-2230,2253-2310`. GET app de últimos registros `app/api/views.py:1867-1895`. Detalhe 360 `app/colaboradores/services/detalhe.py:104-118`. Situacional `app/colaboradores/services/situacional.py:117-216`, supervisor `app/core/views.py:390-410` medem presença, não desconto decidido.
- Pendente jamais retira falta aprovada: `app/ponto/turnos.py:2604-2613`. Vencedor maior (data, pk) em :2872-2924. Lote de cobertura uma query por finalidade para todas as pessoas em :3426-3439.
- Atenção à porta: `app/folha/export.py:140-143,159-162` hoje soma minutos por dia mas lista datas preservando duplicações de diversos registros. Resposta única deve preservar parcelas por registro e dia, inclusive dias de zero minutos e datas repetidas, e o conjunto cru de decididas.
- Testes: `app/relatorios/test_espelho_ausencia_pela_autoridade.py:43-63` vencedor de cobertura; reforçar segunda ordem com zero falta após corte. `app/relatorios/tests/test_falta_um_significado.py:121-142` e `app/relatorios/tests/test_s3_cartao_le_dia_pago.py:292-328` separam furo e falta decidida. `app/ponto/tests/test_aus_espelho_2.py:28-50` resumo, filtros de score/alerta e dias do absenteísmo. `app/ponto/tests/test_h12h06b_parcial_pelo_juiz.py:140-177` DSR com abono 720/0 e parcial 479.
- Contratos: `app/ponto/tests/test_contract_juiz_ausencia.py:38-62,105-112` autoridades, proibição de regra própria, lista e total. `app/ponto/tests/test_s3_leitor_nao_chama_motor.py:234-282` leitores do motor. `app/core/juizes.py:264-292,465-488,885-919,979-1018,1047-1052` autoridades e censo.
- Estimativa, além porta e férias: 2–4 linhas fechamento, 5–12 espelho/cartão, 3–8 decididas, 6–12 resumo, 8–15 absenteísmo, 5–10 score, 8–15 alerta se for penalidade. 45–80 linhas de testes associados [nao verificado]. [nao verificado]

## 28/12 17:16 · sessao 91c5a562bbdb · - · - · origem=Ronald (tmux)

**Férias.** `faltas_periodo` conta registros aprovados cujo início está no período aquisitivo. `aplicar_art130` converte essa contagem em dias de direito e grava quando há mudança. Recomendo preservar a unidade por registro e excluir somente quando o início e todos os dias estiverem alcançados pela regra, com cobertura integral vencedora. Uma seleção de faltas e, havendo candidatas elegíveis, uma consulta de cobertura para toda a janela. `app/ferias/models.py:144-164`, `app/ferias/services.py:367-413`, `app/ponto/turnos.py:2872-2944`.

**Reversão.** Existe instrumento reutilizável. O snapshot O263 guarda mensal, DiaPago motor e oráculo, inclusive ajustes, e identifica mensais inexistentes antes do recálculo. A restauração conjunta é transacional, possui DRY com conferência e precisa receber a proteção adicional contra empresa entregue exigida pelo corte. Os IDs artificiais de DiaPago são recriados e o carimbo mensal é renovado. `bin/snapshot_o263_comp10.py:20-25,98-154`, `bin/restore_o263_comp10.py:122-176`.

**Gravado.** O recálculo regrava todas as rubricas mensais, previsão, abono, realização, DSR, banco e ambas as versões de DiaPago. A célula e a ata são fontes lidas pela grade. `app/ponto/services/fechamento.py:1423-1453,1465-1555`, `app/ponto/services/dia_pago.py:381-382`, `app/folha/export.py:329-339`.

**Testes existentes.** A tabela do art.130 e a idempotência da sincronização permanecem. O teste de reversão conjunta já cobre restauração, linhas nascidas após a foto, isolamento do alvo e rollback. `app/ferias/test_art130.py:6-17`, `app/ponto/tests/test_porta_ausencia_ferias.py:135-143`, `app/ponto/tests/test_reversao_mensal.py:212-283`.

**Cartão e resumo.** O cartão mistura datas recalculadas com horas do fechamento ou da lavratura. No período livre comum ainda publica valores de falta do motor. O resumo de inteligência conta registros aprovados de todos os tipos descontáveis. Esses caminhos precisam consumir a mesma regra, conservando as datas retiradas da falta no conjunto usado para descontar os dias decididos dos dias em aberto. `app/relatorios/cartao_pela_celula.py:85-108,140-178,419-429,473-477`, `app/ponto/services/espelho.py:1354-1378`, `app/inteligencia/resumo.py:41-46`.

## 28/12 17:16 · sessao b4d95920bb29 · - · - · origem=Ronald (tmux)

- **Folha:** `app/folha/export.py:71-92` conserva o seletor de registros aprovados. `:95-122` rateia pelo total de dias do registro. `:125-143` soma minutos e `:146-185` lista datas, preservando multiplicidade. Ambos passam pela mesma porta proposta, que descarta exclusivamente as parcelas de registros `falta` cobertas por abono integral em competência elegível. Chaves com zero minutos continuam válidas.
- **TXT:** `app/folha/export.py:832-857` consulta as datas ao vivo, `:215-221` monta 8792 e registros 11, `:1166-1189` verifica homologação. Todos passam pela porta. Eventos-horas gravados e atraso/saída seguem `:419-475`. DSR reflexo calculado pelo Domínio, `:467-474`.
- **Rescisão:** `app/folha/services/rescisao.py:12-16,103-108,128` usa período até desligamento e datas até ontem. Passa pela porta. Saldo banco gravado `:73-88`; ausências aprovadas listadas como histórico `:107-108,129`, `app/templates/folha/_rescisao_posicao.html:64-72`. PDF via `app/folha/views_rescisao.py:90-102`. TXT próprio [nao verificado]. Mensal exclui rescisão em `app/folha/export.py:54-60`; rotas próprias somente lista, posição, histórico e PDF em `app/folha/urls.py:13-19`.
- **Fechamento e DSR:** `app/ponto/services/fechamento.py:936-954` já tem cobertura e dias abonados integrais. Passa esses mapas à porta chamada em `:1181-1183`. DSR já segue cobertura por datas justificadas/suprimidas. `app/ponto/motor_calculo_v2.py:3008-3055,3909-3928`. Selo de ambas as ordens em `app/ponto/tests/test_fechamento_ausencia_pela_autoridade.py:57-74`.
- **Vigência:** `app/ponto/janelas.py:48-75` resolve corte por empresa. `app/ponto/services/dia_pago.py:786-803` percorre competências, sem consulta por dia com empresa carregada. `app/ponto/services/fechamento.py:39-53` guarda atual apenas 09 e `:1951-1963` guarda efetiva exige linha e entrega. `app/folha/export.py:670-708` responde entrega vigente. Fixar início de regra por empresa no pouso, com exceções janeiro para quem já entregou dezembro. Precedente de horizonte literal em `app/ponto/services/cartorio.py:190-197,288-307`. A futura entrega conserva a regra de desconto. Efeito de futura guarda sobre competência que já aplicou a regra [nao verificado].
- **Consultas:** cobertura somente quando a janela contém falta alcançada; receber mapa já carregado e respeitar `{}` como resposta. `app/ponto/turnos.py:3426-3439` carrega cobertura de lote em uma consulta. Entrega no pouso pode ser fotografada em lote, `app/folha/models.py:222-259` e `app/folha/export.py:696-708`.
- **Tipos:** o catálogo vigente é o banco, `app/ponto/catalogo/ausencias.py:269-286,336-338`, e a lista fornecida pela sonda contém os seis tipos. A regra só retira `falta`. Os demais tipos continuam descontando mesmo com abono vencedor. Suspensão possui efeito SUPRIME no catálogo estático, `:89`, mas DESCONTA no dado raspado. INSS e feriado em folga estáticos SUPRIME, `:92-94`. Abono parcial mantém falta. Critério em `app/ponto/turnos.py:2678-2695,2807-2829`. Pendente não cobre folha, `:2604-2613`. Desempate por início, depois PK, `:2880-2895,2912-2924`.
- **Sobreposição:** porta comum permite abono sobre falta exclusivamente, `app/ponto/precedencia.py:136-178,514-554`. Modo `retornar_mesmo_tipo` permite tipos distintos, `app/ponto/services/ausencia.py:607-616`. Constraint apenas colaborador, tipo e início vivos, `app/ponto/models.py:842-846`. Coexistência dos outros cinco tipos com abono em produção [nao verificado].
- **Testes:** `app/folha/tests/test_export_range.py:27-51` expansão e cruzamento. `test_integracao.py:74-97` 8792, registros 11, status, tipos, ordem. `test_bug8792_rateio_da_falta_por_dia.py:53-119` divisão, janela, frações, zero e fora da janela, `:129-146` contrato do escritor. `test_aus_folha_pelo_juiz.py:14-45` juízes e catálogo. `test_inventario_folha.py:219-267` 240 minutos, uma data e DSR separado, atraso 8069. `test_rescisao.py:287-320` distingue furo de falta e abono gravado. Casos pré-corte continuam válidos. `test_gestao_txt.py:488-523` mock de assinatura precisa encaminhar os novos argumentos. `_inventario_c3_mutantes.py:625-656` mutante AST deve acompanhar a porta conservando a prova de férias fora da 8792.
- **Estimativa:** 45–65 linhas para a porta central e vigência, 5–15 para chamadas folha/fechamento/rescisão, 90–130 testes centrais, [nao verificado]. [nao verificado]

Leis candidatas `app/docs/LEIS.md:89` L-039, `:115` L-095, `:122` L-088, `:127` L-092, `:147` L-124, `:160-161` L-113 e guarda. O novo corte especializa a L-039 e o horizonte deve ser declarado conforme cartório. A questão de guarda introduzida depois do pouso pode requerer decisão se pretenderem voltar à conta antiga.

## 28/12 17:16 · sessao 7af60b2ec312 · DATA-DIGITADA · construtor · origem=Code

RESUMO: achado | produto 58 de 60, teste 120 de 120 | proximo: executar RED, mutantes e diagnóstico do Resolver na pista | onde: app/colaboradores/tests/test_smoke_data_digitada.py:88

### Entrega

**Parte 1**

- D-1 — Tratamento comum de teclado, saída, Enter e calendário. `app/templates/core/_data_digitada.html:1`
- D-2 — Data declarada passa a usar a peça comum. `app/templates/colaboradores/partials/_fase_12x36.html:47`
- D-3 — Intenção de Salvar guardada no formulário, aguardando o settle da projeção correspondente. `app/templates/colaboradores/partials/_fase_12x36.html:59`
- D-4 — Bloqueio e mensagem de data incompleta. `app/templates/colaboradores/partials/_fase_12x36.html:91`
- D-5 — Histórico usa a peça comum. Resolver aguarda diagnóstico no navegador. `app/templates/core/partials/_painel_campo_historico.html:7`

**Parte 2 — integralmente adiada pelo teto de testes.** Zero linhas acrescentadas nos três arquivos: [nao verificado]

- `app/templates/core/partials/_painel_campo_dia.html:8`
- `app/templates/core/partials/_supervisores_script.html:633`
- `app/core/tests/test_smoke_supervisao_campo.py:1057`

### RED-CERTO

Os testes foram escritos antes da cura. A execução dos RED e mutantes permanece [nao verificado]. [nao verificado]

| RED | Trecho anterior | Regra introduzida e mutante proposto |
|---|---|---|
| T1 | `hx-trigger="change"` | `hx-trigger="data-digitada"`. Remover a marca de digitação. Teste: `test_smoke_data_digitada.py:71` | [nao verificado]
| T2 | `hx-trigger="change"` | `event.preventDefault()`. Remover o tratamento de Enter. Teste: `:72` | [nao verificado]
| T3 | `hx-trigger="change"` | `onclick="delete this.dataset.digitando"`. Remover o reconhecimento do calendário. Teste: `:63` | [nao verificado]
| T4 | `var di=f.querySelector('input[name=data_inicio]').value` | Guarda `salvarDataDeclarada()`. Remover a guarda. Teste: `:74` | [nao verificado]
| T5 | `return true;` | Bloqueio por validade e mensagem visível. Remover a condição de data incompleta. Teste: `:67` | [nao verificado]
| T6 | `onclick="var f=this.form;` | `limpar()` após settle. Remover essa limpeza. Teste: `:78` | [nao verificado]
| T7 | `onchange="this.form.requestSubmit()"` | Include da peça comum. Restaurar o onchange direto. Teste: `:42` | [nao verificado]
| T8 | `controle.disabled = true` | Diagnóstico preparado. Cura e mutante pendentes. Teste: `:49` | [nao verificado]
| T9 | `onchange="if(this.value)window.campoTrocarDia(this)"` | Adiado integralmente com D-6. |

### Conferência pendente

- Chromium e Node indisponíveis nesta execução. Resultado dos testes reais nas duas cascas [nao verificado]. [nao verificado]
- Resolver preservado até a medição do cursor. `app/templates/chamados/partials/_js_resolver.html:46`
- O teste de calendário simula a escolha mediante `change`, incluindo clique real após digitação. `app/colaboradores/tests/test_smoke_data_digitada.py:63`
- O teste do vínculo na casca app fornece o alvo do POST na fixture. A gravação pela gaveta original permanece [nao verificado]. `app/colaboradores/tests/test_smoke_data_digitada.py:55`
- AST Python, leitura estática dos atributos da peça e `git diff --check` passaram. Renderização Django e testes vizinhos [nao verificado]. [nao verificado]

**LEI-AKITA:** origem=app/templates/core/_data_digitada.html:1, testemunha=projeção do servidor, RED=T1 a T8 preparados, T9 adiado, quem-mais-le=vínculo, Histórico, Dia a dia e Resolver, juizes novos=0, padrao=Single Source of Truth.

## 28/12 17:16 · sessao c663a9169e94 · CENTRAL-DE-ACAO-LISTA-F3 · verificador · origem=Code

RESUMO: vermelho | divergencias 1 | observacoes 4 | proximo: antecipar o checador de import tardio | onde: app/docs/CORTES.md:2384

**DIVERGENCIA 1** — O plano deixa o checador para a fase do pouso. O aval manda «segue a fila», e a regra exige conferência «logo depois do commit na copia e antes de reservar a VM para bateria de host ou volta». Correção mínima: antecipar o checador para antes da volta intermediária. (x_1_aval.txt:1; app/docs/CORTES.md:2384)

**OBSERVACAO 1** — Escopo, tetos de 15/40, releitura limitada e destino dos achados novos correspondem ao aval literal. (x_1_aval.txt:1; CLAUDE.md:31)

**OBSERVACAO 2** — D-2 exige cuidado especial com o receptor de onboarding, que grava sem captura local de exceção. Se não houver isolamento seguro dentro do teto, aplicar D-4 e devolver a pendência. (app/colaboradores/signals.py:87-102; app/docs/LEIS.md:78)

**OBSERVACAO 3** — V4 deve provar também a persistência do sinal de falha consumido pela tela. O registro do erro sozinho é insuficiente. (app/docs/CORTES.md:2519; app/chamados/services/lista_resolver_lavrada.py:385; app/chamados/services/resolver_lavrado.py:119)

**OBSERVACAO 4** — As condições de pouso, medição de desempenho, suíte certificada, leitura final e APROVA-DIFF respeitam as regras vigentes. (app/docs/CORTES.md:2519-2522; app/docs/CORTES.md:2616; app/docs/LEIS.md:135)

**NAO VERIFICADO** — Base 486558267, registro do aval das 17:10 e código específico dos dois defeitos. A cópia apresenta versão anterior da F3. (app/docs/BACKLOG.md:3064; app/ponto/services/cartorio.py:2446)

**NAO VERIFICADO** — Entrega da competência 12/2026, contagens de produção e resultados das provas informadas. [nao verificado]

## 28/12 17:15 · sessao 047e55502833 · AUSENCIA-UMA-VIGENTE · verificador · origem=Code

RESUMO: vermelho | divergencias 2 | observacoes 7 | proximo: acertar o plano e fazer o censo | onde: app/docs/CORTES.md:1404

**DIVERGENCIA**

1. POUSO-REGRAVA: o passo 6 prevê regravação e RELATO. A regra exige também medir a porta depois e excluir competência com TXT vigente, tranca, guarda ou holerite publicado. Acrescentar essas condições e publicar a medida da porta e a lista ao DP. app/docs/CORTES.md:1404; .claude/skills/dinheiro-e-exportacao/SKILL.md:27-35.
2. IMPORT TARDIO: o passo 5 coloca o checador no pouso. A regra exige rodá-lo logo depois do commit do construtor, antes da reserva da VM. Antecipar essa execução e manter o selo na bateria do pouso. app/docs/CORTES.md:2385-2389.

**OBSERVACAO**

1. L-092, L-113 e L-121: o horizonte, a proteção da 09, as fotos da 10 e 11 e a exclusão da 12 entregue respeitam o corte expresso. app/docs/LEIS.md:127,144,160-161; x_1_aval.txt:9-11.
2. Férias: hoje a contagem é por registro aprovado do tipo `falta`. A tabela do art. 130 permanece intacta. A inclusão de suspensão prevista na O157 é questão anterior, expressamente preservada pelo aval. app/ferias/models.py:52-62,144-150; app/docs/BACKLOG.md:1627.
3. Minutos e datas: confirmado. Ambos leem todos os registros aprovados dos tipos que descontam. A exclusão nova precisa atingir somente o tipo `falta`, preservando os demais descontos e o rateio. app/folha/export.py:85-142,157-181.
4. Cobertura: confirmado. Vence a maior data de início e, no empate, o maior PK. Ausência ainda não aprovada **não pode vencer para folha**, pois o filtro exige aprovação. app/ponto/turnos.py:2604-2613,2893-2920.
5. DSR: confirmado no fechamento. A cobertura alimenta as datas justificadas e suprimidas que entram no motor. Basta provar o comportamento existente. app/ponto/services/fechamento.py:933-992; app/ponto/motor_calculo_v2.py:3028-3033,3922-3923.
6. Explicitar no pedido do construtor os testes dos itens (2) a (5), o caso de origem, a linha de BACKLOG dos dias intermediários do atestado e o aviso final exigido pelo aval. x_1_aval.txt:4-9,16; CLAUDE.md:46-47. [nao verificado]
7. Os números dos anexos fecham: 10 dias, 9 pessoas, 5.540 minutos, dos quais 1.100 na competência 12. Férias: zero mudança de faixa informada. x_2_a_medida.txt:4-20.

**NAO VERIFICADO**

- Registro literal do aval de 28/12 nos documentos da cópia. A obra consta em app/docs/BACKLOG.md:2310.
- Execução em produção, casos adicionais do item (2), censo completo dos leitores e estratificação da ENTRADA-DE-OBRA. [nao verificado]

## 28/12 17:13 · sessao 718b070c2a70 · CENTRAL-DE-ACAO-LISTA-F3 · verificador · origem=Code

RESUMO: vermelho | divergencias 1 | observacoes 5 | proximo: completar portão de pouso e reconferir | onde: app/docs/CORTES.md:2616

**DIVERGENCIA 1** — O aval libera «mais uma volta em cópia, só os dois pontos». A regra vigente exige entrega da 12/2026 nas três empresas pelo juiz `competencia_entregue` e proíbe pouso junto da PILHA-DA-BATIDA-RECALCULO-INLINE. Completar o item 3 do plano com essas condições. app/docs/CORTES.md:2519,2616.

**OBSERVACOES**
- 1. Escopo, tetos, releitura restrita e destino dos achados novos respeitam a autorização literal de x_1:1.
- 2. A D-4 protege a lei da batida. Se a D-2 não fechar com segurança, devolver o ponto pendente antes de autorizar pouso. CLAUDE.md:124. [nao verificado]
- 3. O V3 deve distinguir queda antes da confirmação de erro SQL recuperável. A batida precisa sobreviver ao segundo. app/docs/CORTES.md:2519.
- 4. O V4 precisa preservar também o sinal de falha que a tela consome. O escritor existente já prevê sua gravação. app/chamados/services/lista_resolver_lavrada.py:385.
- 5. O rito previsto está correto. O teto é aumento máximo de 20 ms na mediana, e o APROVA-DIFF é obrigatório nesta fatia. CLAUDE.md:150-154; app/docs/CORTES.md:2519,2522.

**NAO VERIFICADO**
- [nao verificado] O hash 486558267 e a limpeza da cópia. O código disponível ainda retorna sem aviso quando não há célula. app/ponto/services/cartorio.py:2445-2447.
- [nao verificado] Registro do novo aval nos documentos locais, números de produção e resultados das provas futuras.

## 28/12 17:04 · sessao cd273cb300ca · DATA-DIGITADA · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 6 | proximo: escrever pedido do construtor | onde: app/docs/CORTES.md:3019

**DIVERGENCIA**
Nenhuma encontrada na conferência do aval e do plano corrigido.

**OBSERVACAO**

1. O plano respeita o teto, a ordem das vagas, a dispensa de contrato e o rito de pouso. x_1_aval.txt:9-12; app/docs/CORTES.md:3120.
2. B8 ficou corretamente incluído, com RED próprio e leitura final do opus. Se exceder o teto, preservar a gaveta inteira. O censo da concorrência também é obrigatório. app/docs/CORTES.md:3019; CLAUDE.md:175-178.
3. Os três fatos técnicos conferem:
   - `data_declarada` troca o próprio bloco ao mudar. app/templates/colaboradores/partials/_fase_12x36.html:47-49.
   - Histórico reabre a gaveta ao mudar. app/templates/core/partials/_painel_campo_historico.html:2-7.
   - Dia a dia substitui a seção que contém o campo. app/templates/core/partials/_painel_campo_dia.html:8-9; app/templates/core/partials/_supervisores_script.html:736,750-755.
4. O painel de vínculo não tem campo de fim. Existem pares de datas em outras telas, cuja inclusão depende do defeito. app/templates/colaboradores/partials/painel_vinculo.html:145-188; app/templates/relatorios/espelho_lote.html:37-38.
5. FRONT SEM SMOKE NAO SOBE não alcança diretamente os três parciais. Se a peça comum alterar um include das cascas base, o smoke humano passa a ser obrigatório. .claude/skills/front-ui/SKILL.md:15; app/docs/LEIS.md:101.
6. Explicitar no pedido: saída do campo, Enter sem gravar, calendário imediato, Salvar direto e recusa de data incompleta. Se a espera exceder um segundo, travar o botão e mostrar o andamento. x_1_aval.txt:5-6; app/docs/LEIS-UI.md:56-60.

**NAO VERIFICADO**
Registro do corte DATA-DIGITADA na cópia, reprodução no Chromium, impacto em produção, censo completo dos campos e cumprimento futuro do teto. [nao verificado]

## 28/12 17:00 · sessao b8baf1c78733 · DATA-DIGITADA · verificador · origem=Code

RESUMO: vermelho | divergencias 1 | observacoes 5 | proximo: ajustar o item 3 e seguir | onde: CLAUDE.md:177

**DIVERGENCIA**

- O item 3 condiciona o opus final à mão única. Isso vale pelo x_1 para a correção das datas, mas B8 acrescenta uma cura de concorrência, sem dispensa própria. A regra exige opus também por concorrência. Menor correção: acrescentar «ou quando incluir a cura B8». `CLAUDE.md:175-178`, `.claude/skills/cura-e-selos/SKILL.md:54-57`, `app/docs/CORTES.md:3019`.

**OBSERVACAO**

1. A divergência anterior foi sanada. O segundo commit reúne o campo do Dia a dia e B8, conforme `app/docs/CORTES.md:3019` e `app/docs/BACKLOG.md:3078`.
2. Os três campos confirmam o defeito no código.
   - Vínculo: `change` troca o próprio painel. `app/templates/colaboradores/partials/_fase_12x36.html:47-50`.
   - Histórico: `change` envia o formulário e substitui o conteúdo da gaveta. `app/templates/core/partials/_painel_campo_historico.html:2-8`, `app/templates/core/_drawer_generico.html:24-34`.
   - Dia a dia: `change` provoca substituição da seção ou da gaveta. `app/templates/core/partials/_painel_campo_dia.html:8-10`, `app/templates/core/partials/_supervisores_script.html:735-756`.
3. O painel Vincular Escala não tem campo de fim. Existem telas com início e fim em outros pontos, cuja inclusão depende do levantamento do defeito. `app/templates/colaboradores/partials/painel_vinculo.html:150-191`, `app/templates/ponto/submeter_ausencia.html:37-42`.
4. FRONT SEM SMOKE NÃO SOBE não alcança diretamente os três parciais. Alcançará eventual alteração em include das bases. A prova nas duas cascas continua obrigatória pelo aval. `app/docs/LEIS.md:100-101`, `.claude/skills/front-ui/SKILL.md:15-16`, `x_1_aval.txt:12`.
5. O rito de pouso confere. A bateria de host é obrigatória no pouso. Registrar também os minutos da bateria e se o pouso foi conjunto ou sozinho. `.claude/skills/suite-e-pistas/SKILL.md:21-23`, `app/docs/CORTES.md:3120-3129`.

**NAO VERIFICADO**

- Registro do DATA-DIGITADA no CORTES.md, levantamento completo dos campos, reprodução no Chromium, impacto em produção e execução dos testes. [nao verificado] [nao verificado]

## 28/12 16:59 · sessao eb0fdab95929 · DATA-DIGITADA · leitura · origem=Code

RESUMO: achado | 3 campos com defeito em 76 campos de tela, mais 2 declarações de formulário | proximo: RED de teclado e clique direto em Salvar nas duas cascas | onde: app/templates/colaboradores/partials/_fase_12x36.html:47-50

## 1. A lista

Contagem por campo na fonte, independentemente de quantas vezes um template seja renderizado.

| Classificação | Campos |
|---|---:|
| TEM O DEFEITO | 3 |
| TEM MUDANÇA MAS NÃO TROCA O PRÓPRIO CAMPO | 13 |
| NÃO TEM — HTML sem gatilho | 53 |
| NÃO TEM — widgets implícitos do Django admin | 7 |
| Declarações Django sem renderização localizada | 2 |
| **Total inventariado** | **78** |

As referências abaixo sustentam a contagem.

### TEM O DEFEITO — 3

| Arquivo | Campo e tela | Mudança |
|---|---|---|
| app/templates/colaboradores/partials/_fase_12x36.html:47-50 | `data_declarada`, Vincular Escala | GET, `change`, troca `#fase` inteiro |
| app/templates/core/partials/_painel_campo_historico.html:2-7 | `dia`, Histórico | `requestSubmit()` abre novamente a gaveta |
| app/templates/core/partials/_painel_campo_dia.html:8-10 | Dia, sem `name`, Dia a dia | `campoTrocarDia()` substitui a seção ou a gaveta |

### TEM MUDANÇA MAS NÃO TROCA O PRÓPRIO CAMPO — 13

| Arquivo | Campo e tela | Mudança |
|---|---|---|
| app/templates/chamados/partials/_formulario_pergunta.html:79 | `resposta`, pergunta com data/hora | Marca resposta tocada. `_script_formulario_pergunta.html:101-107` |
| app/templates/chamados/resolver.html:40-41 | `de_data`, `ate_data`, Resolver (2) | GET e atualização da lista, preservando formulário. `partials/_js_resolver.html:79-99,228-241` |
| app/templates/core/painel_operacional.html:216,220 | `subst-dt-inicio`, `subst-dt-fim`, substituição (2) | Atualiza disponíveis. `painel_operacional.html:313-314,336-379` |
| app/templates/core/_filtro_campos.html:43,48 | `de_data`, `ate_data`, filtro universal (2) | GET com `change` implícito; alvo herdado da caixa. `core/_filtro_universal.html:20-22` |
| app/templates/ferias/lista.html:41,43 | `de`, `ate`, lista de férias (2) | Formulário com gatilho `change`, alvo `#ferias-tabela`. `ferias/lista.html:23-24,48` |
| app/templates/ferias/_secao_colab.html:65 | `data_inicio`, agendamento | `oninput` atualiza previsão de fim e retorno. `_secao_colab.html:192-205` |
| app/templates/ponto/partials/_troca_de_plantao.html:35 | `outro_dia`, troca de plantão | GET atualiza conferência separada. `_troca_de_plantao.html:43` |
| app/templates/ponto/lancar_ausencia.html:39 | `data`, lançar ausência | `onchange` atualiza validade e duração. `lancar_ausencia.html:112-137` |
| app/templates/colaboradores/partials/painel_vinculo.html:182 | `data_inicio`, início da apuração | `change from:#vinc-inicio-*`, alvo `#fase`, externo ao campo. `_fase_12x36.html:3-5` |

Dois cuidados na classificação:

- O Resolver preserva os inputs, mas os desabilita durante a consulta. Possível perda de foco [nao verificado]. `app/templates/chamados/partials/_js_resolver.html:46-99`.
- A Gestão da Folha intercepta a troca OOB dos filtros e preserva seus elementos. `app/templates/folha/gestao.html:53-67`.

### NÃO TEM — 53 campos HTML sem gatilho de mudança

Prefixo dos arquivos desta lista: `app/templates/`. Cada linha agrupa os campos da respectiva tela. Alterar o campo não dispara consulta ou troca automática.

| Arquivo e linha | Campos | Nº |
|---|---|---:|
| chamados/regularizacao_editar.html:53 | `data` | 1 |
| chamados/partials/_busca_arquivados.html:14,19 | `arq-de`, `arq-ate` | 2 |
| chamados/partials/_meus_arquivados.html:22,27 | `ma-de`, `ma-ate` | 2 |
| chamados/form_abertura.html:150,165 | `data_fato`, `prazo` | 2 |
| colaboradores/admitir.html:67,118 | `data_admissao`, `data_nascimento` | 2 |
| colaboradores/detalhe.html:158,160 | `de`, `ate` — GPS | 2 |
| colaboradores/editar.html:77,94,275 | `data_admissao`, `data_nascimento`, `data_demissao` | 3 |
| colaboradores/partials/_form_regularizar.html:18 | `item_data` | 1 |
| core/_copiloto.html:114 | `hx-pauta-prazo` | 1 |
| core/config/feriado_form.html:16 | `data` | 1 |
| core/config/sindicato_form.html:28,32 | `cct_vigencia_inicio`, `cct_vigencia_fim` | 2 |
| core/log_auditoria.html:35,36 | `data_ini`, `data_fim` | 2 |
| ferias/_secao_colab.html:11,17,27,29,133,150 | Admissão desabilitada, `data_admissao`, `gozo_inicio`, `gozo_fim`, dois `data_inicio` | 6 |
| ferias/agendar.html:18 | `data_inicio` | 1 |
| ferias/agendar_lote.html:18,19 | `vence_ate`, `data_inicio` | 2 |
| ferias/cancelar_admin_massa.html:20,21 | `ini_de`, `ini_ate` | 2 |
| ferias/criar_periodo.html:14,18 | Admissão desabilitada, `data_admissao` | 2 |
| ferias/solicitar.html:14 | `data_inicio` | 1 |
| inteligencia/index.html:30,33 | `data_inicio`, `data_fim` | 2 |
| ponto/ausencias.html:74,75 | `de`, `ate` | 2 |
| ponto/justificativa_form.html:61 | `saida_informada` | 1 |
| ponto/materializar_saida_retroativa.html:43 | `hora_saida` | 1 |
| ponto/partials/painel_ausencia.html:155 | `data` | 1 |
| ponto/regularizar_retorno.html:28 | `hora_saida` | 1 |
| ponto/submeter_ausencia.html:37,42 | `data_inicio`, `data_fim` | 2 |
| relatorios/espelho_lote.html:37,38 | `data_ini`, `data_fim` | 2 |
| relatorios/espelho_pdf_avulso.html:68,73 | `data_ini`, `data_fim` | 2 |
| relatorios/furos.html:13,14 | `data_ini`, `data_fim` | 2 |
| relatorios/historico_chamados.html:33,39 | `data_ini`, `data_fim` | 2 |
| **Total** | | **53** |

### Django — 9 entradas

| Arquivo | Campo | Classificação |
|---|---|---|
| app/colaboradores/admin.py:7-19 | Empresa, `janela_he_desde` | NÃO TEM — 1 |
| app/colaboradores/admin.py:74-97 | Dispositivo, `revogado_em` | NÃO TEM — 1 |
| app/escala/admin.py:19-27 | Tipo de escala, `data_ancora` | NÃO TEM — 1 |
| app/ponto/admin.py:30-34 | Alerta geográfico, `obsoleto_em` | NÃO TEM — 1 |
| app/ferias/admin.py:4-14 | Afastamento, `data_inicio`, `data_retorno_estimada`, `data_retorno_real` | NÃO TEM — 3 |
| app/ponto/forms.py:49-50 | `data`, `data_fim` de `AusenciaForm` | Renderização [nao verificado] — 2 |

Os sete campos do admin são inferidos pelas declarações dos modelos e respectivos registros. `app/colaboradores/models.py:117,951`, `app/escala/models.py:191`, `app/ponto/models.py:253`, `app/ferias/models.py:514-519`.

Nenhum campo adicional `month`, `week` ou criado por JavaScript foi localizado [nao verificado].

## 2. Caminho dos três defeitos

**Vincular Escala — data declarada.**

- `change` → GET `fase_12x36` com data declarada, escala, mês e ano → projeção → `outerHTML` de `#fase`, contendo o próprio campo. `app/templates/colaboradores/partials/_fase_12x36.html:47-50`, `app/colaboradores/urls.py:15`, `app/colaboradores/views_fase.py:37-135`.
- A consulta calcula calendário, âncora, furos e recusa do piso. A gravação acontece pelo POST posterior. `app/escala/services/fase_na_tela.py:188-238`, `app/colaboradores/views.py:524-539`.

**Histórico da Gestão de campo.**

- `change` → `requestSubmit()` → `onsubmit` → `abrirDrawer()` → GET `?aba=historico&parcial=1&dia=...`. `app/templates/core/partials/_painel_campo_historico.html:2-7`.
- A gaveta substitui seu conteúdo por “Carregando...” imediatamente e depois pelo HTML recebido. O campo desaparece antes mesmo da resposta. `app/templates/core/_drawer_generico.html:24-34`.
- A porta lê os atos do dia e renderiza o histórico. `app/core/urls.py:48`, `app/core/views_painel_campo.py:74-82,85-103`.

**Dia a dia da Gestão de campo.**

- `change` → `campoTrocarDia()` → GET do dia escolhido. `app/templates/core/partials/_painel_campo_dia.html:8-9`, `app/templates/core/partials/_supervisores_script.html:710,750-756`.
- Na gaveta do supervisor, `secao.replaceWith(nova)` substitui o campo e tenta devolver o foco a outro elemento. Nas demais entradas, `abrirDrawer()` troca o corpo inteiro. `app/templates/core/partials/_supervisores_script.html:722-747,755`.
- A porta consulta pessoa, conta e atos do dia. `app/core/views_painel_campo.py:127-150,173-183`.

As três mudanças são consultas de leitura. A reprodução de oito dígitos com apenas um aceito está relatada no anexo fornecido, sem nova execução [nao verificado].

## 3. Início e fim

**Nenhuma das três telas com o defeito possui um par de início e fim.** `app/templates/colaboradores/partials/_fase_12x36.html:47-50`, `app/templates/core/partials/_painel_campo_historico.html:7`, `app/templates/core/partials/_painel_campo_dia.html:8-9`.

Nas telas relacionadas à escala do colaborador:

| Tela | Campos |
|---|---|
| Vínculo | Dois modos de informar o início. `app/templates/colaboradores/partials/painel_vinculo.html:182`, `_fase_12x36.html:47` |
| Folgas | Seletor de calendário. `app/templates/colaboradores/partials/painel_vinculo.html:204-228` |
| Calendário | Dias clicáveis. `app/templates/colaboradores/partials/_calendario_grade.html:139-158` |
| Submeter ausência | **Início e fim**, sem defeito de troca. `app/templates/ponto/submeter_ausencia.html:37,42` |
| Lançar ausência | Data e duração. `app/templates/ponto/lancar_ausencia.html:39,64` |
| Lista de ausências | Filtros de e até, sem o defeito. `app/templates/ponto/ausencias.html:74-75` |
| Troca de plantão | Uma data editável, `outro_dia`. `app/templates/ponto/partials/_troca_de_plantao.html:26,35` |
| Admin de vínculo | Início e fim somente para leitura. `app/escala/admin.py:32-46`, `app/core/admin.py:53-75` |

**AVISO:** pedir o print da tela relatada com início e fim. Sua identidade permanece [nao verificado].

## 4. O Salvar do vínculo

| Valor | Origem |
|---|---|
| `data_inicio` | Input externo à fase, preenchido pelo script da projeção. `app/templates/colaboradores/partials/painel_vinculo.html:182`, `_fase_12x36.html:55` |
| `data_ancora` | Hidden dentro da fase. `_fase_12x36.html:20` |
| `modo_inicio` | Rádio da opção escolhida. `_fase_12x36.html:34-44` |
| `data_declarada` | Campo visível da data. `_fase_12x36.html:47` |
| `confirm_txt` | Hidden preenchido pelo `onclick` de Salvar, com datas e furos da projeção. `painel_vinculo.html:178`, `_salvar_vinculo.html:5` |

O formulário envia POST para `colaboradores:vincular_escala`. `app/templates/colaboradores/partials/painel_vinculo.html:151-154`.

O juiz do POST consome `data_inicio`, `data_ancora`, `modo` e `confirm_txt`. `modo_inicio` e `data_declarada` alimentam a projeção GET. `app/colaboradores/views.py:524-539`, `app/colaboradores/services/vinculo.py:96-184`, `app/colaboradores/views_fase.py:86-100`.

A gravação compreende:

- Vigência e âncora em `EscalaColaborador`. `app/colaboradores/services/vinculo.py:297-336`.
- Histórico com de/para, data, vigência, autor, motivo, texto de confirmação e impacto calculado. `app/colaboradores/services/vinculo.py:383-391`, `app/colaboradores/services/historico_vinculo.py:7-17`.
- Auditoria com fotografia dos valores criados ou alterados. `app/colaboradores/services/vinculo.py:402-416`, `app/core/auditoria.py:8-24`.

**Ordem do htmx 1.9.10**

1. Troca OOB do botão Salvar.
2. Troca do bloco da fase.
3. `htmx:afterSwap`.
4. Execução do script durante o settle, com atraso padrão de 20 ms.
5. `htmx:afterSettle`.

Fonte da implementação examinada: `app/core/tests/vendor/htmx-1.9.10.min.js:1`.

Existe, portanto, uma janela em que o botão está atualizado e `data_inicio` ainda contém o valor anterior. `app/templates/colaboradores/partials/_salvar_vinculo.html:1-5`, `_fase_12x36.html:55,61`.

As duas cascas carregam htmx 1.9.10 pela CDN. `app/templates/base.html:19`, `app/templates/base_app.html:19`.

## 5. As duas cascas

- **Vínculo dedicado:** `/colaboradores/vincular/`, estende `base.html` e carrega o painel por `fetch`, executando scripts e `htmx.process`. `app/templates/colaboradores/vincular.html:1,136-163`.
- **Vínculo nas duas cascas:** retrato da folha e portas de retenção abrem pelo drawer comum. `app/folha/retrato_folha.py:1162-1164`, `app/folha/portas_retencao.py:38`, `app/templates/core/_drawer_generico.html:12-40`, `base.html:416`, `base_app.html:154`.
- **Histórico:** `/gestao-de-campo/`, com `base_tpl`, botão Histórico ou endereço antigo com `aba=historico`. `app/core/urls.py:48`, `app/templates/core/painel_campo.html:1,26-32`, `app/core/views_painel_campo.py:36-61`.
- **Dia a dia:** clique no nome do Histórico ou na última atividade do supervisor. `app/templates/core/partials/_painel_campo_abrir.html:1`, `_supervisores_linha.html:14`, `_supervisores_script.html:414-416`.

**Molde para o RED do vínculo 12x36**

- `CaixaAlternaNoNavegadorTest.test_a_caixa_alterna_o_bloco_pelos_carregadores_reais_nas_DUAS_cascas` fornece a fixture e os carregadores. `app/colaboradores/tests/test_ui_vinculo_mostra_calendario.py:388-445`.
- `NavegadorComPortas` serve HTTP local, registra GET/POST reais e permite reter respostas para reproduzir a corrida. `app/core/tests/navegador_com_portas.py:104-174`.
- O molde de teclado e mouse reais já existe em `test_gaveta_do_supervisor_caso_de_origem_com_mouse_e_teclado_reais`, com `com_entrada_chromium`. `app/core/tests/test_smoke_supervisao_campo.py:116-139,883-965`.
- Node/CDP e htmx local estão em `app/core/tests/test_smoke_chromium.py:59,146-185` e `app/core/tests/smoke_feriado_chromium.js:22-25,337-363`.

## 6. Testes que cobram os templates [nao verificado]

| Teste | O que cobra | [nao verificado]
|---|---|
| app/colaboradores/tests/test_fase_12x36_tela.py:320-348,416-432 | Calendário, `hx-target="this"`, âncora, três opções e projeções, script literal do início |
| Mesmo arquivo:535-578,634-648,893-915 | Slot OOB único, um Salvar, `onclick`, `furosAntes`, `vinc-confirm-txt`, zero botão quando há recusa |
| app/colaboradores/tests/test_o207_vinculo_inicio_declarado.py:146-218 | Três rádios, três projeções, data declarada igual ao início e à âncora, vigência gravada |
| app/colaboradores/tests/test_o308_a_reabertura_le_o_gravado.py:66-119 | Uma linha de vínculo gravado, um hidden de âncora, rádio marcado e script literal |
| app/colaboradores/tests/test_ui_vinculo_mostra_calendario.py:125-228,438-461 | Dias de folga, calendário selecionado, padrão, link, `onchange`, mutante e carregadores reais |
| Mesmo arquivo:466-498 | Contrato de fonte dos seis leitores da rota do vínculo |
| app/core/tests/test_painel_campo.py:619-734,768-785 | Permissões, parcial, textos, contagem, atributos de navegação, dia normalizado, PDF e limite de nove consultas |
| app/core/tests/test_painel_campo_postos.py:232-253 | Contagem de `data-dia-a-dia`, script e cascas |
| app/core/tests/test_smoke_painel_campo.py:53-56,133-205 | Abertura nas duas cascas, mudança de data, Enter na busca, volta, PDF e pedidos |
| app/core/tests/test_smoke_supervisao_campo.py:1057-1170,1191-1287,1487-1528 | Respostas atrasadas, releitura, dia vazio, falha, preservação da busca e retorno |
| app/core/tests/test_smoke_gaveta_do_posto.py:294-317 | Formulário de data, tabela e sequência de pedidos |
| app/core/tests/test_largura_cheia_campo_resolver.py:71-79 | Contagem única do painel e largura nas duas cascas |

Contratos transversais de fonte:

- `app/core/tests/test_contract_template_bem_formado.py:140,162-207` — HTML, atributos, comentários e escape.
- `app/core/tests/test_hx_nao_se_captura_no_load.py:67-79` — resolução de funções `window.hx*` na hora do uso.
- `app/core/tests/test_contract_l8_dialogo.py:80-97,116-162` — diálogos da casa.
- `app/core/tests/test_selo_js_por_posicao.py:14-36` — localização de elementos sem depender da posição.
- `app/core/tests/test_tripwire_modo_app.py:50-71` — autoridade da casca.
- `app/holerite/tests/test_selo_csrf_no_drawer.py:54-80` — CSRF nos formulários HTMX POST.

Os testes atuais de mudança de data usam também `change` sintético. O RED novo precisa digitar tecla por tecla. `app/core/tests/test_smoke_painel_campo.py:53-56`, `app/core/tests/test_smoke_supervisao_campo.py:1201-1203,1246-1248`.

Resultado da execução da suíte [nao verificado]. [nao verificado]

## 7. Estilo e regras

- Não foi localizada política proibindo `onchange` ou `hx-on` na configuração examinada. `Caddyfile:7-19`, `app/config/settings/base.py:54-66`, `app/core/selo_js.py:29-31`. Política efetivamente entregue em produção [nao verificado].
- **L2:** tela e ação consultam a mesma função. `app/docs/LEIS-UI.md:23-25`.
- **L4:** botão só existe quando pode agir. `app/docs/LEIS-UI.md:39-55`.
- **L5:** ação lenta trava o botão e informa o progresso; erro recebe mensagem. `app/docs/LEIS-UI.md:56-66`.
- **L6:** campos do filtro universal seguem contrato único. `app/docs/LEIS-UI.md:68-75`.
- **L8:** diálogo nativo por `alert`, `confirm`, `prompt` ou `hx-confirm` é proibido. `app/docs/LEIS-UI.md:87-90`.

Para erro dentro do formulário existe o padrão `.hx-alert.hx-alert-error` com `role="alert"`. `app/templates/colaboradores/partials/painel_posto.html:28`, `app/static/css/hasner-ponto.css:476-480`.

O componente comum também oferece `showToast(texto, 'erro')` e tratamento de erros HTMX nas duas cascas. `app/templates/core/_dialogo.html:26-74`, `app/templates/base.html:405`, `app/templates/base_app.html:145`.

## leitores:

- Projeção do vínculo — `app/colaboradores/views_fase.py:37-135`.
- Calendário e impacto projetado — `app/escala/services/fase_na_tela.py:188-238`.
- Histórico e dia a dia — `app/core/views_painel_campo.py:74-103,127-150,173-183`.
- Fatos da trilha — `app/core/atos_de_gestao.py:517-519,603`.

## escritores:

- POST do vínculo — `app/colaboradores/views.py:524-539`.
- Vigência e âncora — `app/colaboradores/services/vinculo.py:297-336`.
- Histórico — `app/colaboradores/services/historico_vinculo.py:7-17`.
- Auditoria — `app/colaboradores/services/vinculo.py:402-416`, `app/core/auditoria.py:8-24`.

## decisoes:

Proposta técnica para caber no teto de 60 linhas de produto. Tamanho efetivo [nao verificado].

1. Marcar os três campos identificados e usar tratamento comum no JavaScript existente, carregado por ambas as cascas. `app/static/js/hasner-ui.js`, `app/templates/base.html:83`, `app/templates/base_app.html:77`.
2. Durante a digitação, acumular a alteração. Na saída do campo ou Enter, disparar uma única consulta válida. Na seleção pelo calendário, disparar imediatamente. `app/templates/colaboradores/partials/_fase_12x36.html:47-50`, `app/templates/core/partials/_painel_campo_historico.html:7`, `_painel_campo_dia.html:9`.
3. Cancelar o comportamento de submit do Enter no campo de data. Recusar valor incompleto com mensagem da casa. `app/templates/colaboradores/partials/painel_vinculo.html:151-154`, `app/templates/core/_dialogo.html:26-45`.
4. Guardar a intenção de Salvar no formulário estável, inclusive quando o clique começa antes da perda de foco. Aguardar `htmx:afterSettle` da projeção correspondente à data digitada. `app/templates/colaboradores/partials/_salvar_vinculo.html:1-5`, `app/core/tests/vendor/htmx-1.9.10.min.js:1`.
5. Após o settle, conferir início, âncora e data declarada, reler o botão atualizado e gerar a confirmação pelo mecanismo existente. Enviar uma vez, se a projeção estiver válida. `app/templates/colaboradores/partials/_fase_12x36.html:20,55`, `_salvar_vinculo.html:5`.
6. O RED deve reter a resposta GET, clicar diretamente em Salvar e comprovar no POST e na trilha a data de 15/12/2026. Repetir com calendário e data incompleta nas duas cascas. `app/core/tests/navegador_com_portas.py:104-174`, `app/colaboradores/services/vinculo.py:383-416`.

Não há decisão nova de regra de negócio necessária para essa correção. `app/colaboradores/services/vinculo.py:96-184`.

**perguntas de lei: 0**

## 28/12 16:58 · sessao 387caae5f43c · - · - · origem=Ronald (tmux)

Inventário estático consolidado, por definição de campo:

- **81 campos de tela**: 69 tags HTML, cinco widgets em templates Django e sete campos implícitos no admin. Há duas declarações adicionais em `app/ponto/forms.py:49-50` sem renderização encontrada.
- Três campos têm o defeito, 13 apresentam mudança sem troca do próprio campo e 65 não apresentam gatilho.
- A lista completa por arquivo, os caminhos de troca e os cinco widgets descobertos foram enviados ao agente principal.

Nenhuma das três telas com defeito possui um par início/fim. O formulário de ausência tem esse par sem gatilho, em `app/templates/ponto/submeter_ausencia.html:37,42`.

O Resolver preserva os próprios campos, mas os desabilita temporariamente durante o GET. O efeito dessa desabilitação sobre a digitação está [nao verificado]. `app/templates/chamados/partials/_js_resolver.html:46-99,228-241`.

## 28/12 16:57 · sessao ed9cb0c30d63 · - · - · origem=Ronald (tmux)

### 5. Cascas e navegador

- Vínculo dedicado em `/colaboradores/vincular/`, na `base.html`, abre o painel por `carregarPainel`, `fetch`, inserção de HTML, execução dos scripts e `htmx.process`. `app/templates/colaboradores/vincular.html:1,136-163`.
- Nas duas cascas, o retrato da folha abre o vínculo pelo drawer genérico. `app/templates/base.html:416`, `app/templates/base_app.html:154`, `app/templates/core/_drawer_generico.html:12-40`, `app/folha/retrato_folha.py:1162-1164`, `app/templates/folha/_retrato_o_que_fazer.html:79`.
- Gestão de campo usa `/gestao-de-campo/` com `base_tpl` e atalho Histórico. O nome na lista abre o dia a dia e a última atividade do supervisor também abre a gaveta. `app/core/urls.py:48-51`, `app/templates/core/painel_campo.html:1,26-32`, `app/core/views_painel_campo.py:36-61,91-103`, `app/templates/core/partials/_painel_campo_abrir.html:1`, `_supervisores_linha.html:14`.
- Molde do vínculo 12x36 nas três entradas existentes, `CaixaAlternaNoNavegadorTest.test_a_caixa_alterna_o_bloco_pelos_carregadores_reais_nas_DUAS_cascas`. Carrega o painel e fase das views reais, verifica um GET de fase, visibilidade e console. `app/colaboradores/tests/test_ui_vinculo_mostra_calendario.py:388-445`.
- Molde para teclado e mouse reais pelo CDP, `test_gaveta_do_supervisor_caso_de_origem_com_mouse_e_teclado_reais`, com adaptador `com_entrada_chromium`. `app/core/tests/test_smoke_supervisao_campo.py:116-139,883-965`.
- `NavegadorComPortas` usa HTTP local e Client Django na thread do teste, registra GET/POST, campos, status, usuário e templates, permite atrasar respostas. `app/core/tests/navegador_com_portas.py:104-174`. Molde de isolamento e verificação dos POSTs nas duas cascas em `app/core/tests/test_smoke_resolver_portas.py:155-228`.
- Driver Chromium headless via Node/CDP, htmx local 1.9.10. `app/core/tests/test_smoke_chromium.py:59,146-185`, `app/core/tests/smoke_feriado_chromium.js:22-25,337-363`.

### 6. Testes relevantes [nao verificado]

- `test_fase_12x36_tela.py` exige calendário abaixo do select, alvo próprio, âncora, um botão Salvar, três opções/projeções, valor literal do script, slot OOB único, `onclick`, `furosAntes` e `vinc-confirm-txt`. `app/colaboradores/tests/test_fase_12x36_tela.py:320-348,416-432,535-540,634-648,893-915`.
- `test_o207_vinculo_inicio_declarado.py` exige três rádios/projeções, sugestão derivada, data declarada no início e âncora, uma vigência gravada. `app/colaboradores/tests/test_o207_vinculo_inicio_declarado.py:146-218`.
- `test_o308_a_reabertura_le_o_gravado.py` exige linha única do vínculo gravado com datas, âncora hidden única, script literal e rádio marcado. `app/colaboradores/tests/test_o308_a_reabertura_le_o_gravado.py:66-119`.
- `test_ui_vinculo_mostra_calendario.py` verifica dias, calendário selecionado/padrão, link, `onchange` das folgas, mutante e a fonte dos seis carregadores da rota. `app/colaboradores/tests/test_ui_vinculo_mostra_calendario.py:125-228,438-498`.
- `test_painel_campo.py` exige parcial sem cascas, linhas e números, textos de vazio e filtro, atributos/URLs normalizados, retorno, PDF e nome escapado. `app/core/tests/test_painel_campo.py:652-734`. Parcial limitado a nove consultas. `:768-785`.
- `test_smoke_painel_campo.py` verifica ambas as cascas, abertura pelo botão/endereço antigo, troca de data, busca Enter, pessoa/conta/supervisor, volta, PDF, sequência de pedidos e console. Usa mudança sintética de data. `app/core/tests/test_smoke_painel_campo.py:53-56,133-205`.
- `test_smoke_supervisao_campo.py` verifica releitura após gravação, respostas atrasadas, dia vazio, manutenção das marcações e falhas da atualização, preservação do texto digitado e retorno. `app/core/tests/test_smoke_supervisao_campo.py:1057-1170,1191-1287,1487-1528`.
- `test_smoke_gaveta_do_posto.py` abertura do Histórico após cancelar busca, form de data e tabela presentes. `app/core/tests/test_smoke_gaveta_do_posto.py:294-317`.

Contratos de fonte transversais incluem `test_contract_template_bem_formado.py:140,162-207` (markup e escape), `test_hx_nao_se_captura_no_load.py:67-79` (resolução de `window.hx*` no uso), `test_contract_l8_dialogo.py:80-97,116-162` (diálogos da casa), `test_tripwire_modo_app.py:50-71` (autoridade da casca), todos em `app/core/tests/`. Também `app/holerite/tests/test_selo_csrf_no_drawer.py:54-80` (CSRF em todo form HTMX POST).

Leitura realizada sem alterar arquivos; execução dos testes [nao verificado]. [nao verificado]

## 28/12 16:57 · sessao 34149d8ae060 · ESCOPO-POR-BASE · construtor · origem=Code

RESUMO: verde | produto 120 de 120, teste 190 de 190 | proximo: Code certificar RED, mutantes, suíte e smoke | onde: app/core/views_contas_setores.py:205

**Decisões**

- D-1 — Leitor compartilhado por Atividades e Gestão de campo. `app/core/atos_de_gestao.py:586,658`
- D-2 — Atos em ordem decrescente, com conta e pessoa no instante, consultas em lote por tipo. `app/core/atos_de_gestao.py:440,586,598`
- D-3 — Acessos provenientes do LogAuditoria, com assunto, cor e frase próprios. `app/core/atos_de_gestao.py:38,79,606`
- D-4 — Área Atividades na mesma porta de leitura, com atalho ativo. `app/core/views_contas_setores.py:29,48,83,232`
- D-5 — Dia pelo `_dia` existente. `app/core/views_contas_setores.py:237`
- D-6 — Filtros cumulativos pela conta, busca e assunto. `app/core/views_contas_setores.py:206`
- D-7 — Pílulas contadas antes do filtro de assunto. `app/core/views_contas_setores.py:219`
- D-8 — Tabela nas quatro proporções previstas, com empilhamento no celular. `app/templates/core/config/contas_setores.html:23,28`
- D-9 — Textos de vazio e rodapé. `app/core/views_contas_setores.py:227`
- D-10 — Link Atividades na gaveta, preservando a casca. `app/templates/core/config/_contas_setores_conta.html:31`, `app/core/views_contas_setores.py:290`
- D-11 — Formulário GET e envio ao mudar o dia. `app/templates/core/config/_contas_setores_atividades.html:3`

**RED-CERTO**

Mutantes propostos para execução pelo Code. Resultado de cada RED e mutante [nao verificado].

| RED | Trecho correto | Defeito literal a plantar |
|---|---|---|
| A1 | `linhas.extend(Linha(ACESSO, usuario, instante, {}, {}, {}) ...` | Remover o `linhas.extend(...)`. Desaparecem os dois acessos. |
| A2 | `LogAuditoria.objects.filter(ACESSO.quando, usuario_id__in=usuarios, ...)` | `LogAuditoria.objects.filter(usuario_id__in=usuarios, ...)`. Entram registros indevidos. |
| A3 | `atos.atividades(dia, [escolhida] if escolhida else contas)` | `atos.atividades(dia, atos.contas_do_historico())`. Exclui a conta com ficha própria. |
| A4 | `if ligacao.inicio <= instante and (ligacao.fim is None or instante < ligacao.fim):` | `if ligacao.fim is None:`. Atribui os atos à pessoa atual. |
| A5 | `numeros = Counter(a['assunto'] for a in linhas)` | `numeros = Counter(a['assunto'] for a in filtro.aplicar(linhas, {'estado': estado}, leitor=leitor))`. Contadores ficam restritos ao assunto ativo. |
| A6 | `fuso = timezone.get_default_timezone()` | `fuso = timezone.get_fixed_timezone(0)`. O acesso das 23h30 sai do dia civil. |
| A7 | `nomes[dono[1]]` | `LigacaoConta.objects.filter(colaborador_id=dono[1]).first().colaborador.nome`. Introduz consultas por ato. |
| A8 | `'Nenhuma atividade neste dia com esse filtro.' if campos or escolhida else atos.DIA_VAZIO.capitalize()` | `atos.DIA_VAZIO.capitalize()`. Perde o vazio filtrado. |
| A9 | `extra={'app': '1'} if modo_app(request) else {}` | `extra={}`. Perde a casca app. |
| A10 | `onchange="this.form.requestSubmit()"` | Remover o atributo `onchange`. Mudar o dia deixa de navegar. |

A1–A9 estão em `app/core/tests/test_contas_setores_atividades.py:43`. A10 amplia o smoke existente em `app/core/tests/test_smoke_contas_setores.py:66,121`.

**Testes antigos alterados** [nao verificado]

- `test_R9_U9_compara_e_recarrega_nas_duas_cascas`, ampliado para percorrer Atividades em 1440 e 375 px, nas duas cascas. `app/core/tests/test_smoke_contas_setores.py:121`

**Vizinhos**

- Histórico, gaveta e PDF da Gestão de campo continuam consumindo `dia_a_dia`. `app/core/views_painel_campo.py:76,135,188`
- `_ler_atos` conserva sua assinatura. `app/core/atos_de_gestao.py:527`
- Nenhum ajuste adicional identificado nas enumerações consultadas. Compatibilidade integral [nao verificado].

**Conferência pendente**

- AST dos quatro arquivos Python conferido e `git diff --check` sem apontamentos.
- Execução dos RED, mutantes, igualdade das consultas, suíte, navegador real e comparação visual [nao verificado]. [nao verificado]

LEI-AKITA: origem=app/core/atos_de_gestao.py:586, testemunha=leitor compartilhado da Gestão de campo, RED=A1 a A10, quem-mais-le=Histórico, gaveta, PDF e Atividades, juizes novos=0, padrao=Single Source of Truth.

## 28/12 16:57 · sessao 944a626922b9 · CENTRAL-DE-ACAO-LISTA-F3 · verificador · origem=Code

RESUMO: bloqueia 2 | fila 4 | commit 4865582677e5c53dbce7eaca8609793ead0a8063 | proximo: devolver ao Ronald conforme x_1 | onde: app/ponto/signals.py:173

## Bloqueios da volta

1. **Selfie em dia sem célula gera aviso 1 em dobro.** O primeiro INSERT da batida emite 1. A API anexa a selfie, salva novamente a batida e dispara o cartório. O juiz dos dias inclui a própria marca mesmo quando seu dia permanece igual. O segundo aviso recebe outro UUID. `app/api/views.py:667,773`; `app/ponto/registro_batida.py:388,480`; `app/ponto/turnos.py:3272-3275`; `app/ponto/signals.py:113-117,173-178`; `app/chamados/services/avisos_resolver.py:7-11`.
   - RED: ampliar `test_pwa_com_foto_nao_cria_disputa_de_foto`, garantindo dia sem célula, foto gravada e exatamente um aviso 1. `app/api/tests/test_api_bater_pwa.py:98-109`.
   - Regressão da volta, no encontro dos bloqueios anteriores 2 e 3. Acrescenta uma emissão síncrona redundante no chão. `app/chamados/services/lista_resolver_lavrada.py:382-386`.

2. **Aviso 1 da primeira batida pode nascer fora da transação do fato.** O POST real chama `registrar_batida` em autocommit. O contexto `_batida_que_agenda_mensal` apenas manipula um `ContextVar`. O INSERT da batida precede o sinal, cujo aviso abre outra transação. `app/config/settings/saas.py:83-92`; `app/api/views.py:400-402,667`; `app/ponto/registro_batida.py:31-39,230-233`; `app/chamados/services/lista_resolver_lavrada.py:382-386`.
   - RED: ampliar `test_r16_aviso_dentro_da_transacao_do_ato` para executar a porta em `TransactionTestCase`, sem atomic externo, e conferir a transação dos dois INSERTs. O teste atual fornece a transação que falta na porta. `app/chamados/tests/test_avisos_resolver_chamados.py:472-477`.
   - Classe distinta, introduzida na cura do bloqueio 3. Viola a entrega obrigatória de atomicidade do aviso. `app/docs/CORTES.md:2495`; `CLAUDE.md:166-170`.

## Conferência dos três bloqueios anteriores

- **Rótulo fechado na classe.** SILENCIO, REABERTURA, RETRATACAO e ABSORCAO chegam ao escritor comum e recebem 12. RESPOSTA conserva 11. As linhas auxiliares de projeção são excluídas da classificação quando existe ato efetivo. `app/chamados/models.py:2372,2567,3999,5361-5366`; `app/chamados/services/disputa_emissao.py:1871`; `app/chamados/services/materializacao.py:1265`.
- **Selfie:** o aviso 2 indevido foi retirado. A foto recebida que resolve uma pendência continua produzindo resposta e validação pelas respectivas portas. `app/ponto/registro_batida.py:391-393`; `app/api/views.py:848-859`; `app/api/foto_recebida.py:86-97`.
- **Dia sem escala:** o cartório reutiliza a consulta existente. Emite somente no ramo de célula inexistente, para dias do fato, preservando os retornos de futuro e turno aberto. `app/ponto/signals.py:113-142`; `app/ponto/services/cartorio.py:2443-2449,2480-2486`.
- **Falha do aviso:** INSERT e sinal de falha têm isolamento próprio. A guarda escrita provoca erro SQL e exige preservação da retratação e da trilha. `app/chamados/services/lista_resolver_lavrada.py:382-401`; `app/chamados/tests/test_avisos_resolver_chamados.py:154-170`.
- **Trava do consumidor:** consulta, ordem, limite e `skip_locked` preservados. O atomic interno usa `savepoint=False` dentro da fotografia já transacional. A renomeação não altera a tabela travada. `app/chamados/services/lista_resolver_lavrada.py:288-300,459-469,512-518`.

## REDs

- Rótulo cairia com 11 em vez de 12. Selfie cairia pela presença de 2. `app/chamados/tests/test_c7_tela_admin_encerra.py:290-296`; `app/api/tests/test_api_bater_pwa.py:98-109`.
- Dia sem célula cairia pela frase envelhecida e ausência de 1. Retratação, exclusão, falha de emissão e rollback também cobram o novo aviso. `app/chamados/tests/test_avisos_resolver_chamados.py:116-131,154-194,472-477`.
- R4/R5 são guardas negativas, compatíveis com o código antigo. Os selos cobram número de INSERTs, seus três SQL e os tetos restantes. `app/chamados/tests/test_avisos_resolver_chamados.py:133-152`; `app/ponto/tests/test_selo_chokepoint_escrita.py:324-335,403,437,449,564-570`.

## Fila preservada — dono B2

- Atribuição concorrente da fotografia consolidada. `app/chamados/management/commands/backfill_fio_morto_e4b.py:576-580`.
- Cobertura conjunta de conflito, falha, savepoint e dois colaboradores. `app/chamados/tests/test_avisos_resolver_chamados.py:412-484`.
- Devolução de acervo, validação conjunta e rollback da retratação. `app/chamados/tests/test_avisos_resolver_chamados.py:326-383`.
- Agregação de INSERTs, redundâncias entre atos e cobertura dos tipos. `app/chamados/services/avisos_resolver.py:14-22`; `app/chamados/services/fio.py:2009-2012`.

Execução individual dos REDs, latência, produção e identidade Git da cópia [nao verificado].

## 28/12 16:56 · sessao 69190694326b · DATA-DIGITADA · verificador · origem=Code

RESUMO: vermelho | divergencias 1 | observacoes 7 | proximo: conferir saldo da gaveta antes do construtor | onde: app/docs/CORTES.md:3019

**DIVERGENCIA**

- O aval inclui o Dia a dia no conserto. O corte anterior manda a “cura junto da proxima mudanca daquela gaveta”. O saldo continua registrado, e a gaveta inclui justamente o parcial que será alterado. Menor correção: incluir a cura pendente no escopo ou dispensá-la expressamente por corte. app/docs/CORTES.md:3019, app/docs/BACKLOG.md:3078, app/templates/core/partials/_supervisor_gaveta.html:32.

**OBSERVACAO**

1. A dispensa do contrato e do bloqueio pela ENTRADA-DE-OBRA é literal no aval fornecido. CLAUDE.md:255-283.
2. Confirmado: `data_declarada` dispara `change` e substitui o próprio bloco. app/templates/colaboradores/partials/_fase_12x36.html:47-49.
3. Confirmado também no Histórico e no Dia a dia. app/templates/core/partials/_painel_campo_historico.html:2-8, app/templates/core/partials/_painel_campo_dia.html:8-9, app/templates/core/partials/_supervisores_script.html:736-755.
4. O painel de vínculo tem início da apuração e âncora, sem campo de fim. app/templates/colaboradores/partials/painel_vinculo.html:172-189.
5. Há candidato com duas datas na tela Resolver. A mudança dispara busca e desabilita os campos, embora preserve o formulário. Deve entrar na investigação da classe. app/templates/chamados/resolver.html:35-41, app/templates/chamados/partials/_js_resolver.html:63-96,229-239.
6. FRONT SEM SMOKE não alcança os três parciais citados. Alcançará eventual alteração em `static/js/`, service worker, bases ou seus includes. app/docs/LEIS.md:101, .claude/skills/front-ui/SKILL.md:15-16.
7. O rito proposto é compatível. Nomear o padrão antes da construção e respeitar os 30 minutos do comboio, com bateria por árvore certificada. CLAUDE.md:62-70, app/docs/CORTES.md:3120-3129.

**NAO VERIFICADO**

- Registro do novo aval na cópia, reprodução no Chromium, impacto em produção e identidade da tela mencionada com início e fim. [nao verificado]

## 28/12 16:56 · sessao 8dfbe4d5ab01 · - · - · origem=Ronald (tmux)

### Vínculo, gatilho e gravação

- **TEM O DEFEITO** em `data_declarada`. O `change` faz GET com `modo_inicio=declarada`, mês, ano, âncora e template, substituindo o próprio `#fase-PK` por `outerHTML`. `app/templates/colaboradores/partials/_fase_12x36.html:2-5,47-50`.
- O campo externo `data_inicio` dispara o mesmo GET por `change from:#vinc-inicio-PK`, mas permanece fora do alvo. **TEM MUDANÇA MAS NAO TROCA O PROPRIO CAMPO**. `app/templates/colaboradores/partials/painel_vinculo.html:170-185` e `_fase_12x36.html:4`.
- A rota GET apenas lê e projeta. `app/colaboradores/urls.py:15`, `app/colaboradores/views_fase.py:37-135`, `app/escala/services/fase_na_tela.py:188-238`.

### POST e trilha

- `data_inicio` vem do campo externo, atualizado pelo script após a troca. `data_ancora` vem do hidden interno. `confirm_txt` vem do hidden preenchido pelo clique em Salvar. `app/templates/colaboradores/partials/painel_vinculo.html:178-185`, `_fase_12x36.html:20,55`, `_salvar_vinculo.html:4-6`.
- O POST passa esses valores ao juiz. `modo_inicio` e `data_declarada` são consumidos pelo GET, enquanto o POST lê `modo` e as datas já projetadas. `app/colaboradores/views.py:524-539`, `app/colaboradores/services/vinculo.py:96-184`, `app/colaboradores/views_fase.py:86-100`.
- O executor cria ou atualiza a vigência com início e âncora explícitos. O histórico grava de/para, início, turno, autor, motivo, vigência e observações com `confirm_txt` e impacto calculado. A auditoria grava criação ou alteração com fotografia final das datas. `app/colaboradores/services/vinculo.py:297-336,383-416`, `app/colaboradores/services/historico_vinculo.py:7-17`, `app/core/auditoria.py:8-24`.

### Ordem htmx

As duas cascas carregam htmx 1.9.10 da CDN em `app/templates/base.html:19` e `app/templates/base_app.html:19`.

A versão local de teste processa primeiro OOB (`je → Ce → Ee`), depois o alvo principal (`Fe`), e finalmente executa os scripts no settle (`m → Oe → Nt → At`) após `htmx:afterSwap`. O atraso padrão é 20 ms. `app/core/tests/vendor/htmx-1.9.10.min.js:1`.

O botão novo pode aparecer antes de o script atualizar `data_inicio`. `app/templates/colaboradores/partials/_fase_12x36.html:55,61`, `_salvar_vinculo.html:1-6`. A fila de `hx-sync` também pode ser liberada antes desse settle. `app/core/tests/vendor/htmx-1.9.10.min.js:1`.

### Decisões propostas

- Marcar apenas os campos que se substituem. Distinguir teclado de calendário com eventos delegados, disparando a projeção na saída, no Enter ou imediatamente na escolha do calendário.
- Enter cancela o submit e confirma a projeção. Validar a data antes do disparo.
- Preservar a intenção de Salvar no formulário estável enquanto a projeção termina. No `htmx:afterSettle`, reler as datas, o botão OOB e a confirmação e enviar uma única vez, se a projeção válida corresponder à data digitada.
- Data incompleta, erro ou veto impedem o POST e mostram a mensagem da casa.
- Validar a sequência, incluindo clique direto em Salvar, com teclado e calendário no Chromium das duas cascas. Implementação e resultado desses testes [nao verificado]. [nao verificado]

## 28/12 16:53 · sessao b0d956886add · ESCOPO-POR-BASE · leitura · origem=Code

RESUMO: achado | A marca precisa sair de `last_login`, entrar na sessão em toda autenticação e alcançar também o painel público, cuja configuração hoje não instala o core | proximo: fechar o desenho da migration pública e construir pelo escritor único | onde: app/colaboradores/mixins.py:269-288; app/config/settings/saas.py:22-50

## 1. A marca hoje

**Usos como marca de senha provisória, que mudam**

- Juiz `precisa_trocar_senha`, que distingue colaborador de usuário sem colaborador. `app/colaboradores/mixins.py:269-288`.
- Redefinição administrativa apaga `last_login`. Criação de conta também o deixa nulo expressamente. `app/core/credenciais.py:252-261; app/core/views_usuarios.py:308-325`.
- As três portas de troca pelo dono preenchem `last_login` quando vazio. `app/core/views.py:307-315; app/api/views.py:2943-2947; app/api/views_core.py:1249-1253`.
- Testes que usam o campo como prova da obrigação. `app/core/tests/test_criar_usuario_senha.py:33; app/core/tests/test_novo_usuario_admin.py:91; app/core/tests/test_u3c_ficha_acoes.py:32`.

**Usos como data de acesso**

- Lista antiga e tela Contas e setores. `app/templates/core/config/usuarios_ad.html:62,78; app/core/views_contas_setores.py:113`.
- Painel situacional, placar, ficha e vínculo. `app/colaboradores/services/situacional.py:226-227,260,266; app/core/management/commands/lavrar_placar_situacional.py:66-71; app/templates/colaboradores/partials/_ps_linha.html:10; app/templates/colaboradores/partials/painel_colaborador.html:134-137; app/templates/colaboradores/partials/painel_vinculo.html:115-118`.
- Sinal de onboarding por primeiro acesso. `app/colaboradores/signals.py:99-102`.
- Deslogados, pautas e levantamento por comando. `app/ponto/services/deslogados.py:73-89,177-184; app/ponto/services/pautas_dos_deslogados.py:43; app/ponto/management/commands/lavrar_deslogados.py:63`.
- Testes de data continuam válidos. `app/core/tests/test_selo_placar_situacional.py:46-50; app/core/tests/test_contas_setores_sombra.py:56; app/colaboradores/tests/test_situacional_um_montador.py:78; app/ponto/tests/test_lista_viva_dos_deslogados.py:110-116,152,187,232`.
- Implementação interna do Django que atualiza a data no login [nao verificado].

## 2. Portas de entrada

| Porta | Situação e mudança necessária |
|---|---|
| Site | Consulta o juiz antes de `login()`. Passar a usar o resultado guardado na sessão pelo sinal. `app/core/views.py:58-76` |
| `/admin/` do site | Autenticação pelo Django. O sinal é a entrada comum. `app/config/urls.py:24; app/core/signals.py:53-81` |
| `/admin/` público | Entrada também usada para `/painel/` e `/painel/novo/`. Precisa de tratamento no schema público. `app/config/urls_public.py:7-12; app/tenants/views.py:21-43` |
| WebView | Consome token temporário, chama `login()` e grava dados da plataforma na sessão. `app/core/views.py:1247-1287` |
| API saas_ui | Emite JWT também para gestão sem colaborador. Conferir marca antes da emissão. `app/api/views.py:216-260` |
| API saas_core | Mesma mudança. `app/api/views_core.py:197-240` |
| Renovação JWT | Acrescentar a conferência antes da emissão na próxima renovação, nas duas portas. `app/api/views.py:79-144; app/api/views_core.py:129-194` |
| Troca por API | Emite novos tokens depois da troca. Limpar a marca antes dessa emissão. `app/api/views.py:2883-2957; app/api/views_core.py:1189-1263` |
| Emissão de token WebView | Já confere a credencial sob trava. Impedir emissão para gestão marcada. `app/api/views.py:3019-3050` |
| Personificação de diagnóstico | `health_crawl` monta sessão diretamente com usuário, backend e hash. Precisa do mesmo carimbo. `app/core/management/commands/health_crawl.py:78-101` |

- Aproveitar `_guardar_colab_na_sessao`, que já consulta o colaborador no `user_logged_in`. Guardar ali também a marca, inclusive nas entradas pelo admin e WebView. `app/core/signals.py:53-81`.
- Outro receptor existente encerra sessões anteriores de staff. `app/core/signals.py:46-52; app/core/views.py:31-44`.
- Outra personificação oferecida ao usuário ou chamada de `login()` em produção [nao verificado].

## 3. A cobrança

- Hoje, a cobrança por página está no dashboard. Glossário, manual, busca e admin escapam dessa guarda. `app/core/views.py:92-108,142-148,336-343; app/config/urls.py:24`.
- O levantamento estático encontrou 353 funções decoradas com `login_required`, das quais 351 não contêm essa cobrança explícita. Existem 429 declarações de rota nos módulos de tela, incluindo POST, JSON e gavetas. Quantidade exata de páginas HTML acessíveis por determinada conta [nao verificado].
- **Recomendação:** middleware próprio, depois de `AuthenticationMiddleware`, lendo a marca da sessão. O middleware de plataforma tem outra política e isenta API e WebView. `app/config/settings/base.py:54-67; app/core/middleware.py:240-289`.

Passagens permitidas:

- Trocar senha, sair, estáticos, manifesto, service worker e `/hora/`. `app/core/urls.py:23-30; app/core/middleware.py:249; app/core/views.py:17-29`.
- `/admin/logout/` e encaminhamento de `/admin/password_change/` à troca da casa. No public, essa rota precisa nascer. `app/config/urls.py:24; app/config/urls_public.py:7-12`.
- Página comum recebe redirecionamento. HTMX recebe `HX-Redirect`. JSON e POST recebem recusa com motivo, sem executar a ação. Há molde de resposta HTMX em `app/core/respostas.py:176-186`.

**Pedidos de fundo do template base**

| Pedido | Efeito atual da recusa |
|---|---|
| Service worker | Erro no console na instalação ou atualização. `app/static/pwa.js:14-30` |
| `/hora/` | Faz parse de JSON sem conferir status. Resposta sem timestamp pode produzir `NaN`. `app/static/pwa.js:83-96` |
| Sincronização de batidas | Própria de colaborador. HTTP 400 retira da fila, 403 mantém. `app/static/pwa.js:127-177,329-346` |
| Push, inscrição, recusa de push | Falha no console ou tratamento silencioso, conforme pedido. `app/static/pwa.js:239-270` |
| Ping de localização | Falha silenciosa. `app/static/pwa.js:386-422` |
| Copiloto e pautas | Pedidos disparados ao abrir ou agir no painel. Exibem erro em casos de recusa. `app/templates/core/_copiloto.html:173,219,239,328-364,502,560,636` |
| Gaveta | Pode acusar sessão expirada ou erro HTTP em vermelho. `app/templates/core/_drawer_generico.html:25-49` |
| Cobrança por botão | Toast de erro. `app/templates/chamados/partials/_js_cobranca.html:51-59` |

- Menor saída para a tela marcada é aproveitar seu formulário e suprimir menu, copiloto e fundos dispensáveis, deixando sair visível. `app/templates/core/trocar_senha.html:1-86; app/templates/base.html:16-20,405-418`.
- SSE precisa de guarda própria, pois roda fora do middleware Django. `app/sse_server.py:31-47,68-101`.

## 4. Quem é conta de gestão

Há predicados diferentes:

- `is_admin_user` reconhece staff, superusuário ou grupo administrativo. Tem forma `Q` para consulta em lote. `app/api/login_helpers.py:88-99`.
- `contas_de_gestao` acrescenta conta ativa e ausência de `Colaborador.usuario`. É o predicado mais próximo do corte. `app/colaboradores/services/estrutura.py:326-337`.
- Atividades usa universo histórico mais amplo, incluindo contas inativas e anteriormente ligadas. `app/core/atos_de_gestao.py:593-600`.

| Caso | Tratamento recomendado |
|---|---|
| Staff com colaborador próprio | Preservar `deve_trocar_senha`. `app/colaboradores/mixins.py:269-288` |
| Gestão sem LigacaoConta | Entra no universo da marca. `app/colaboradores/services/estrutura.py:326-337` |
| Conta ligada por LigacaoConta | A ligação identifica quem usa a conta de gestão. `app/colaboradores/models.py:670-690` |
| Superusuário sem colaborador próprio | Entra na marca, sujeito à CHAVE. `app/docs/CORTES.md:2886` |
| Admin e sistema | Preservar a proteção especial contra bloqueio. `app/docs/CORTES.md:2893; app/core/management/commands/garantir_user_sistema.py:12-39` |
| Conta public | Gestão sem consulta à tabela de colaboradores. A CHAVE já trata essa ausência. `app/core/credenciais.py:77-80; app/core/tests/test_chave_contas.py:594-612` |

## 5. Escritores de senha e conta

- Criação antiga pela tela embed usa `_criar_usuario_sistema`. Aceita senha digitada de seis caracteres ou gera 12 caracteres alfanuméricos. A porta clássica redireciona. `app/core/views_usuarios.py:78-79,286-346`.
- Criação e alteração pelo Django admin têm caminhos próprios. `app/core/admin.py:114-174`.
- Provisionamento de tenant cria superusuário com senha digitada. Hoje exige senha presente. `app/tenants/services.py:5-19; app/tenants/bootstrap.py:14-40; app/tenants/views.py:43-65`.
- Redefinição pela ficha chama `resetar_senha_de_sistema`. A promoção existente também usa esse escritor quando a conta não tem colaborador próprio. `app/core/views_usuarios.py:368-372; app/core/credenciais.py:252-275`.
- A promoção de conta com colaborador próprio chama o escritor da senha temporária pessoal. Preservar esse caminho. `app/core/credenciais.py:264-275`.

**Validadores atuais**

| Porta | Regra atual |
|---|---|
| Site | Senha atual, mínimo 6, confirmação. Permite repetir. `app/core/views.py:283-305` |
| API ui | Campos, senha atual, mínimo 6, confirmação, diferença da atual. `app/api/views.py:2883-2940` |
| API core | Mesmas regras. `app/api/views_core.py:1189-1246` |
| Criação antiga | Mínimo 6 para senha digitada. `app/core/views_usuarios.py:307-315` |
| Django | Configura mínimo 8, similaridade, senhas comuns e numéricas. Execução interna dos formulários [nao verificado]. `app/config/settings/base.py:148-156` |

- Mensagem do CPF aparece no formulário, na dica do campo e nas recusas do servidor. `app/templates/core/trocar_senha.html:14-22,44-51; app/core/views.py:291-294,304-305; app/api/views.py:2899-2906,2935-2937; app/api/views_core.py:1205-1212,1241-1243`.

## 6. Registro de escritores e selos

- Declarar o modelo em `app/core/models.py`, família `cadastro` e porta exclusiva `core/credenciais.py` no registro. `app/core/portas.py:40,82-90,458-477`.

| Selo | O que cobra |
|---|---|
| `test_chokepoint_cadastro_gate` | Escrita apenas nas portas declaradas. `app/core/tests/test_chokepoint_cadastro_gate.py:27-39,52-72` |
| `test_censo_escritas` | Modelo real, família válida e caminhos existentes no disco. `app/core/tests/test_censo_escritas.py:298-335,354-359` |
| `test_bug116_credencial_deixa_trilha` | Uma porta de escrita de credencial e caminho até `_trilha`. `app/core/tests/test_bug116_credencial_deixa_trilha.py:159-220` |
| `test_contract_trilha` | Escritor único de LogAuditoria. `app/core/tests/test_contract_trilha.py:57-68` |
| `test_contract_settings_herdam` | Middleware herdado pelos perfis de produção. `app/core/tests/test_contract_settings_herdam.py:66-110` |
| `test_selo_log_nao_e_cego` | Middleware de contexto presente e depois da autenticação. `app/core/tests/test_selo_log_nao_e_cego.py:103-137` |
| `test_selo_erro_com_mensagem` | Recusas JSON com mensagem. `app/core/tests/test_selo_erro_com_mensagem.py:31-90` |
| `test_contract_portas` e `test_rota_pede_sessao` | Guardas das portas, POST e rotas públicas declaradas. `app/core/tests/test_contract_portas.py:15-51; app/core/tests/test_rota_pede_sessao.py:255,318,333,339` |
| `test_acesso_nunca_em_lote` | Escrita letal de credencial estreitada por identificador único. `app/core/tests/test_acesso_nunca_em_lote.py:116-157` |
| `test_logauditoria_acao_larga` | Verbos de trilha livres dentro do campo. `app/core/tests/test_logauditoria_acao_larga.py:21-34` |
| Inventário pessoal | Detecta novas colunas pessoais sem regra de tratamento. `bin/inventario_pessoal_dos_modelos.py:52-93; bin/tests/test_inventario_pessoal_no_commit.sh:10-28,52-63` |
| `test_e4b_c12_selo` | Enumera migrations que escrevem `status_local`. A marca fica fora desse campo. `app/chamados/tests/test_e4b_c12_selo.py:120-165` |

- Selo geral que enumere nominalmente todas as tabelas e todas as migrations, além dos controles acima [nao verificado].

## 7. Migration

- Próxima na cópia: **0019**, após `0018_carga_semanal`. Dependência adicional em `colaboradores.0059_ligacao_conta` e no modelo de usuário. `app/core/migrations/0018_carga_semanal.py:37-40; app/colaboradores/migrations/0059_ligacao_conta.py:8-11`.
- Usar `apps.get_model`, alias do schema editor, consulta em lote e `bulk_create`. Há molde de semeadura e reversão em `app/core/migrations/0018_carga_semanal.py:20-33,98`.
- A trilha usa `modelo='User'`, `objeto_id=User.pk`, `criado_em` e os verbos:

  - `criar_usuario_adm`. `app/core/views_usuarios.py:324-329`.
  - `reset_senha_adm`. `app/core/credenciais.py:252-261`.
  - `senha_trocada_pelo_dono`. `app/core/credenciais.py:310-318`.

- Proposta de semeadura: obter o universo ativo sem login pessoal, ordenar seus eventos por data e PK, marcar criação/reset a partir de 10/09/2026 sem troca posterior e unir ao conjunto com `last_login` nulo. Contar contas anteriores separadamente. Os campos e índices permitem essa leitura em lote. `app/core/models.py:349-379; app/api/login_helpers.py:88-99`.

**Impedimento no public**

- `core` e `colaboradores` pertencem somente a `TENANT_APPS`. O public contém auth, admin e sessões. O deploy atualmente migra com `--tenant`. `app/config/settings/saas.py:22-53,93; bin/deploy.sh:166-187,295`.
- Recomendo roteamento seletivo da tabela nova e de seu `RunPython`, além da migration pública pela porta de deploy. A semeadura do public deve dispensar consultas a colaboradores e à trilha indisponível nesse schema. A execução e a presença física das tabelas [nao verificado]. [nao verificado]
- Provar isolamento, aplicar, reverter e reaplicar. `app/tenants/test_isolamento.py:28-38,63-94; app/core/tests/test_carga_semanal.py:487-504`.

## 8. Desligamento

- Ponto único em `_efetivar`, junto ao bloqueio pessoal, dentro da transação usada tanto no imediato como no agendado. `app/colaboradores/services/desligamento.py:156-186,212-232`.
- Ordem recomendada: colaborador, contas em ordem de PK e ligação viva. Reler o vínculo sob trava. `app/colaboradores/services/colaborador.py:72-82; app/core/credenciais.py:64-85; app/colaboradores/models.py:670-690`.
- **Atenção à concorrência:** `ligar_conta` confere a situação antes de travar a conta, enquanto `desligar_conta` trava primeiro a ligação. Harmonizar esses caminhos com a nova ordem. `app/colaboradores/services/estrutura.py:408-433,448-467`.
- Novo escritor de bloqueio absoluto e idempotente em `credenciais.py`, com trilha estrita `evento(..., estrito=True)`. O escritor atual de auditoria aceita falha. `app/core/credenciais.py:91-95,278-287; app/core/observ.py:94-110; app/core/auditoria.py:18-25`.
- Mensagem final nasce na view a partir do resultado do serviço. Acrescentar a conta bloqueada ou poupada ao retorno. `app/colaboradores/views.py:1726-1735; app/colaboradores/services/desligamento.py:185-186`.
- Histórico efetivado e trilha estrita já possuem local próprio. O cron chama o mesmo serviço. `app/colaboradores/services/desligamento.py:259-270; app/colaboradores/management/commands/efetivar_desligamentos_agendados.py:45-61`.
- Reativação trata o login pessoal. Conservar esse alcance. `app/colaboradores/services/desligamento.py:318-339`.

## 9. Derrubar sessões

| Credencial | Efeito da redefinição |
|---|---|
| Sessão Django | Cai na próxima requisição pela mudança do hash da senha. `app/core/credenciais.py:295-321` |
| WebView pendente | Token tem validade temporal própria. A promoção já o inutiliza expressamente. Reutilizar no reset. `app/core/models.py:386-399; app/core/credenciais.py:264-275` |
| SSE aberto | Verifica validade temporal na abertura. Precisa de tratamento para encerrar conexão após redefinição. `app/sse_server.py:31-47,68-101` |
| JWT carimbado | A versão baseada na credencial detecta a mudança. `app/api/credencial.py:105-117` |
| JWT legado | Depende da observação da versão e do `iat`. `app/api/credencial.py:79-137` |

- Para SSE, apagar sessões do alvo na redefinição e conferir sua sobrevivência durante a conexão. Há scanner de sessões existente. `app/core/views.py:31-44; app/sse_server.py:68-101`.
- Publicação do processo SSE precisa entrar no pedido, pois o deploy recarrega três cascas. `bin/deploy.sh:335-338`.
- Replay obrigatório de 50 credenciais reais na sombra, antes e depois. `app/docs/CORTES.md:565; app/config/crons.py:1055-1060`.

## 10. Testes [nao verificado]

| Teste | Mudança e invariantes | [nao verificado]
|---|---|
| `test_u3c_ficha_acoes` | Semear acesso anterior, exigir marca e preservar a data. Manter senha retornada, dados, toggle e guarda da própria conta. `app/core/tests/test_u3c_ficha_acoes.py:17-48` |
| `test_criar_usuario_senha` | Ambas as criações nascem marcadas. Recusar seis e sete caracteres. Senhas gerada e digitada continuam autenticando. `app/core/tests/test_criar_usuario_senha.py:28-45` |
| `test_novo_usuario_admin` | Exigir marca. Preservar grupos, guardas de superusuário e duplicidade. `app/core/tests/test_novo_usuario_admin.py:50-91` |
| `test_contrato_trocar_senha` | Integralmente verde, inclusive mensagens de CPF do colaborador, ordem dos ramos, mínimo atual, tokens novos e antigos recusados. `app/core/tests/test_contrato_trocar_senha.py:63-168` |
| `test_bug116_credencial_deixa_trilha` | Preservar trilha sem segredo, queda de outra sessão e escritor único. Incluir marca e bloqueio na prova de trilha. `app/core/tests/test_bug116_credencial_deixa_trilha.py:65-220` |
| `test_chave_contas` | Preservar todas as guardas de privilégio, concorrência, admin público e revogação na promoção. Adaptar a expectativa de reset pela ficha para conta com login pessoal. `app/core/tests/test_chave_contas.py:165-195,341-344,425-477,524-628,738-754,826-851,928-944` |

## 11. Tamanho

Estimativa por item do aval, incluindo os selos diretamente afetados. **[nao verificado]**

| Item | Produto | Testes | [nao verificado]
|---|---:|---:|
| 1. Marca, escritor e migration | 95–125 | 90–115 |
| 2. Entradas, middleware, tela e SSE | 105–140 | 140–175 |
| 3. Redefinir, Exigir e revogação | 45–65 | 65–85 |
| 4. Validação das senhas | 30–45 | 45–60 |
| 5. Desligamento e concorrência | 65–90 | 90–115 |
| Roteamento e troca no public | 45–75 | 50–75 |
| **Total** | **385–540** | **480–625** |

O teto de 400/550 é apertado. Menor desenho que preserva o Pronto: reaproveitar o sinal, formulário de troca, escritor de credenciais, invalidação WebView existente e histórico de desligamento. Exigir fica como serviço. As telas T1/T2 conservam os itens reservados no aval. `app/core/signals.py:53-81; app/core/credenciais.py:264-275; app/templates/core/trocar_senha.html:1-86; app/colaboradores/services/desligamento.py:259-270`.

Se ultrapassar o teto mesmo com esse desenho, separar a infraestrutura pública em pouso preparatório é o menor corte possível. Autorização para dividir o pouso definido em x_1 [nao verificado]. [nao verificado]

---

**leitores:**

- Juiz da senha. `app/colaboradores/mixins.py:269-288`.
- Entrada e sessão. `app/core/views.py:58-76,1247-1287; app/core/signals.py:53-81`.
- APIs e renovação. `app/api/views.py:79-144,216-260; app/api/views_core.py:129-194,197-240`.
- SSE. `app/sse_server.py:31-47,68-101`.
- Gestão e ligação. `app/api/login_helpers.py:88-99; app/colaboradores/services/estrutura.py:326-337`.
- Trilha de gestão. `app/core/atos_de_gestao.py:376-382,593-600`.

**escritores:**

- Credenciais e promoção. `app/core/credenciais.py:252-321`.
- Criação atual. `app/core/views_usuarios.py:286-329`.
- Django admin. `app/core/admin.py:151-174`.
- Bootstrap. `app/tenants/bootstrap.py:14-40`.
- Ligação e desligamento. `app/colaboradores/services/estrutura.py:408-475; app/colaboradores/services/desligamento.py:212-270`.
- Trilha estrita. `app/core/observ.py:94-110`.

**decisoes:**

- Tabela pequena e independente, com unicidade por conta, autor e instante da marca. Escrita runtime exclusiva em `credenciais.py`. `app/core/portas.py:458-477`.
- Compor o predicado existente de gestão com ausência de login pessoal. A marca persiste entre entradas até troca pelo dono. `app/api/login_helpers.py:

[truncado em 20000 de 21462 caracteres]

_8055 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
