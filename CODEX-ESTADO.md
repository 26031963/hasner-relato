# CODEX-ESTADO

> Ultima resposta processada: **20/12/2026 17:30** · publicado em **20/12/2026 17:30** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 20/12 17:30 · sessao 72015ee29732 · MAPA-TRAVAS · leitura · origem=Code

RESUMO: achado | proximo: fechar a cobertura dos escritores e conferir a minuta de ordem antes de autorizar as fatias | onde: app/colaboradores/services/vinculo.py:313,425; app/ponto/portas/celula.py:267-279; app/ponto/services/regularizacao.py:87-116

# MAPA-TRAVAS — Síntese e minuta de contrato

Hash informado: `72b4c4691afdf64a6b251ba2bb031d450b4493fe`. Identidade independente pelo Git [nao verificado].

**Parecer: há fundamento estrutural para a MAPA-TRAVAS.** A ordem de atendimento e a ordem de entrega da folha já existem. Há escritores de cadastro e ponto que adquirem linhas antes de entrar nessas ordens, permitindo esperas circulares e decisões baseadas em cadastro anterior. `app/chamados/models.py:3239-3340`, `app/folha/export.py:599-618`, `app/colaboradores/services/vinculo.py:313-425`.

A conclusão da ENTRADA-DE-OBRA por fatia depende da medida de colaboradores, dias e dinheiro efetivamente atingidos. O dado fornecido ainda não contém essas medidas. `CLAUDE.md:233-238`.

Entrega parcial dentro dos 14 comandos. Nenhum arquivo foi criado, editado ou apagado.

## 1. Cobertura

A lista fechada de todos os escritores ainda sem leitura até a última trava **não pôde ser certificada**. Os anexos omitem as tabelas integrais dos escritores e registram lacunas transitivas. [nao verificado]

A lista abaixo delimita as pendências identificadas que ainda precisam entrar no censo. Inclui escritores localizados nos anexos e cadeias cuja conferência nesta consolidação ficou incompleta.

| Escritor ou família | O que falta conferir |
|---|---|
| `app/chamados/models.py` | Escritores terminais de DisputaSupervisao e PerguntaDisputa, incluindo saves, deleções e projeções posteriores ao registro da decisão. `:4338-4376,5305-5358` |
| `app/chamados/services/declaracao_texto.py` | Chamadas até o escritor terminal e universo inicial de donos. [nao verificado] |
| `app/chamados/services/regularizacao_ext.py` | Atomic externo das três entradas de confirmação e relação entre UPDATE inicial e materialização. `:359-368` |
| `app/chamados/services/fio.py` | Aquisições de novos donos durante costura, reuso e migração. `:1093-1111,2626-2627` |
| `app/chamados/services/materializacao.py` | Escritores de ausência e batida anteriores ou posteriores à aquisição do universo de plantio. `:1123-1183,2347-2368` |
| `app/chamados/reconciliador.py` | Travas alcançadas pelo consumidor financeiro depois de travar EventoCelula. `:1753-1762` |
| `app/chamados/services/vinculos.py` | Releitura da condição de apontamento de célula na transação escritora. `:96-101` |
| `app/chamados/management/commands/reatar_beco_folga_ao_limbo.py` | Aquisição posterior de Disputa depois do chamado pai. `:110-112` |
| `app/chamados/management/commands/relavrar_via_i6.py` | Signals disparados pelos saves de Pergunta durante o lote. `:101-102` |
| `app/colaboradores/admin.py` | Escritores herdados do admin de Empresa e Posto e seus signals. [nao verificado] |
| `app/colaboradores/services/vinculo.py` | Ordem interna de `_copiar_folga_padrao`, `_nasce_pela_marca` e demais cascatas disparadas por save de vínculo. `:314,330,1148-1154` |
| `app/colaboradores/services/pos_vinculo.py` | Fronteira transacional de todos os chamadores da reconciliação. `:80` |
| `app/colaboradores/services/colaborador.py` | Chamadores completos das escritas parciais, matrícula e signals de aparelho. `:126-181` |
| `app/escala/services/cadastro_tipo.py` | Atomic completo do wizard e universo Empresa/Colaborador/TipoEscala da propagação. `:309-372` |
| `app/escala/regua_defesa.py` | Escrita da régua seguida de rejulgamento sob travas herdadas. `:684-691,723` |
| `app/ponto/portas/celula.py` | Todos os chamadores de `salvar_e_emitir`, `lavrar_veredito`, carimbos e julgamento posterior às reescritas. `:465-470,1557-1577` |
| `app/ponto/services/cartorio.py` | Ramos diretos de `julgar_colab` sem o contexto da seleção unitária. `:1064-1102` |
| `app/ponto/services/cobertura.py` | Seletores das pautas a confirmar, identidade do contador e conjunto completo dos donos dos chamados. `:312-327` |
| `app/ponto/services/fechamento.py` | Publicação do movimento exportado e efeitos sobre Pauta, DiaPago e contador. `:613-625,1750-1751` |
| `app/ponto/management/commands/` | Escritores indiretos dos comandos de detecção, reconciliação, relavra e reparação enumerados em x_b5. [nao verificado] |
| `app/ferias/services.py` | Materialização do espelho depois das travas de período e agendamento, cruzada com os escritores de cadastro. `:724-748` |
| `app/folha/porta_export.py` | Aquisições transitivas da medição e da publicação da porta de exportação. `:970-1068` |
| `app/holerite/motor.py` e `app/holerite/servicos.py` | Ordem das FKs e dos colaboradores no envio e publicação em lote. `app/holerite/motor.py:424-511`, `app/holerite/servicos.py:110-156` |
| `app/pautas/management/commands/` | Escritores de pautas compostas que conservam o contador enquanto produzem outras pautas. `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:198-220` |

Também falta certificar as escritas implícitas das FKs, inclusive o instante em que as constraints são verificadas no banco implantado. [nao verificado]

## 2. Inversões

Abreviações utilizadas:

- E = Empresa, C = Colaborador, V = EscalaColaborador, P = Posto, CD = CelulaDia.
- D = DisputaSupervisao, Ch = ChamadoColaborador, Q = PerguntaDisputa.
- J = Justificativa, A = Ausencia, FM = FechamentoMensal.
- Pta = Pauta, CP = ContadorPauta.
- PA = PeriodoAquisitivo, AG = AgendamentoFerias.

A trava central de C é `FOR NO KEY UPDATE`. As de D, Ch e Q são `FOR UPDATE`. A trava de E também é `FOR NO KEY UPDATE`. `app/chamados/models.py:3304,3315,3331,3338`, `app/folha/export.py:612`.

### 2.1. Tabela única de pares conferidos

Cada linha agrupa as portas com o mesmo par de entidades. A concorrência indicada é a possibilidade estrutural extraída do código. Execução simultânea efetiva em produção [nao verificado].

| Par | Sequência 1 | Sequência 2 | Mesmas linhas? | Concorrência possível | Resultado possível hoje |
|---|---|---|---|---|---|
| **E × C** | Plano de folgas: E → C, `app/escala/views_plano_folgas.py:121-123`; fechamento por evento: `app/ponto/services/fechamento.py:2324-2325` | Declaração de folga: C, `app/ponto/services/declarar_dia.py:190` → relavra, `app/escala/folgas.py:358,308-311` → E, `app/ponto/portas/celula.py:278`. Também normalização: UPDATE C → UPDATE E, `app/colaboradores/management/commands/normalizar_identificadores.py:106-112` | Sim, mesma empresa e colaborador | Pessoa × pessoa; pessoa × processamento derivado de batida; comando × pessoa | Espera circular e possível aborto de uma transação. A relavra de folga depende de cobrança viva. |
| **E × V** | Plano: E → V, `app/escala/views_plano_folgas.py:121-124` | Foto de folgas: V `FOR UPDATE`, `app/escala/folgas.py:174` → relavra, `:231-234,308-311` → E, `app/ponto/portas/celula.py:278`. Propagação da marca também segue V UPDATE → E, `app/colaboradores/services/vinculo.py:930,943` | Sim, mesmo vínculo e sua empresa | Pessoa × cron de foto, declarado em `app/config/crons.py:466`; pessoa × aplicação de marca | Deadlock possível no ramo com cobrança viva. |
| **C × V** | Desligamento: C, `app/colaboradores/services/desligamento.py:158` → fechamento do vínculo, `:232`, `app/colaboradores/services/vinculo.py:890-892,669` | Vínculo com aceite: V UPDATE, `app/colaboradores/services/vinculo.py:313` → C, `:411-425,57`. Marca e sync: V UPDATE `:930` → E → C, `:943`, `app/ponto/portas/celula.py:278-279`. Encerramento: V UPDATE `:873` → signal `app/escala/signals.py:72-75` → C | Sim | Pessoa × pessoa; pessoa × cron de desligamento, `app/config/crons.py:481`; comando × cron | Espera circular. A releitura tardia do aceite ainda pode recusar um desligado, mas ocorre depois da aquisição de V. |
| **C × CD** | Editar dia: C → CD `FOR UPDATE`, `app/ponto/portas/celula.py:728,737`. Desligamento: C → V → CD futura, `app/colaboradores/services/desligamento.py:158,232`, `app/colaboradores/services/vinculo.py:669,690`, `app/ponto/services/cadastro_futuro.py:31-33` | Vínculo futuro com aceite: CD `FOR UPDATE`, `app/colaboradores/services/vinculo.py:364-366`, `app/ponto/services/cadastro_futuro.py:54-57,32` → C, `app/colaboradores/services/vinculo.py:411-425,57`. Outro ramo: CD UPDATE, `app/ponto/portas/celula.py:356` → marcador de cobrança `:373` → `app/ponto/management/commands/gerar_celulas.py:264` → C, `app/chamados/services/contexto.py:103`, `app/chamados/models.py:540` | Sim. Segundo ramo exige que uma cobrança elegível apareça depois da consulta inicial | Pessoa × pessoa; pessoa × regeneração automática | Deadlock possível. Separadamente, regeneração desprotegida pode usar cadastro antigo e gravar DNA incorreto, `app/ponto/portas/celula.py:268-285,341-357`. |
| **E × CD** | Regeneração com cobrança: E → CD UPDATE, `app/ponto/portas/celula.py:278,356` | REGEN sem cobrança inicial: CD UPDATE `:356` → recálculo no atomic externo, `app/ponto/portas/regen_exportada.py:271-286` → tentativa de E, `app/ponto/services/fechamento.py:1106-1127` | Condicional. A guarda da competência pode eliminar o segundo pedido de trava | Pessoa × regeneração | Espera circular se o recálculo alcançar efetivamente E. Alcançabilidade na mesma competência guardada [nao verificado]. |
| **C × J** | Envio de justificativa: C → D → Ch → J `FOR UPDATE`, `app/ponto/services/justificativa.py:71-73,132-134`; aprovação DP: `:319,332-335` | Regularização de órfão: J UPDATE, `app/ponto/services/regularizacao.py:87-104` → criação de ausência, `:116`, `app/ponto/services/ausencia.py:788,503,125` → C. O signal de J também alcança o cartório, `app/ponto/signals.py:197-204,114`, `app/ponto/services/cartorio.py:1093-1100` | Sim, mesma justificativa pendente do mesmo colaborador | Colaborador × DP | Deadlock possível. A regularização também pode repor `pendente` a partir de uma justificativa anteriormente lida. |
| **C × C** | Edição integral: C(A), `app/colaboradores/services/colaborador.py:159,90` → C(B), maior matrícula, `app/colaboradores/models.py:429-438` | Adicionar ao posto: C(B) pela matrícula → UPDATE C(A), `app/colaboradores/views.py:708-710`, `app/colaboradores/services/colaborador.py:130-136`, `app/colaboradores/models.py:436-439` | Sim, se A ainda estiver sem matrícula e B for o mesmo gerador | Pessoa × pessoa | Deadlock possível. Existência dessa população em produção [nao verificado]. |
| **C × User** | Desligamento: C → User UPDATE, `app/colaboradores/services/desligamento.py:158,231`, `app/core/credenciais.py:114` | Regenerar senhas: User UPDATE → C UPDATE, `app/colaboradores/management/commands/regerar_senhas_iniciais.py:64-70`, `app/core/credenciais.py:55-57`, `app/colaboradores/services/colaborador.py:136` | Sim, mesmo usuário e colaborador | Comando × cron de desligamento | Deadlock possível se o acesso precisar ser desligado. |
| **C × D** | Desligamento: todos C → todas D, `app/colaboradores/services/desligamento.py:157-179`, `app/chamados/models.py:3304,3315` | Revalidação pelo posto: C₁ → D₁ → Ch₁ → Q₁ → C₂, `app/colaboradores/services/estrutura.py:66-78`, `app/colaboradores/signals.py:71-82`, `app/chamados/models.py:2516-2524` | Pode haver interseção entre os donos e disputas | Pessoa × pessoa ou cron | Deadlock se os universos cruzarem. Interseção real [nao verificado]. |
| **C × Ch** | Desligamento: todos C → todos Ch, `app/colaboradores/services/desligamento.py:157-179`, `app/chamados/models.py:3304,3331` | Arquivamento em lote: C₁ → Ch₁ → C₂ → Ch₂, `app/chamados/views_arquivar.py:146-159`, `app/chamados/services/arquivo.py:170`, `app/chamados/models.py:540` | Possível entre donos e chamados do mesmo lote | Pessoa × pessoa ou cron | Deadlock possível. A interseção e a ordenação concreta de dois lotes [nao verificado]. |
| **P × V** | Aplicar marca: P `FOR NO KEY UPDATE` → V UPDATE, `app/colaboradores/services/feriado_do_posto.py:366-372`, `app/colaboradores/services/vinculo.py:930` | Criação de vínculo: INSERT V → FK P, `app/colaboradores/services/vinculo.py:317-329`, `app/escala/models.py:1009` | Mesmo P. O V inserido é novo | Pessoa × pessoa ou cron | O ciclo histórico com P `FOR UPDATE` foi tratado. O `KEY SHARE` da FK é compatível com o modo atual de P, conforme `app/colaboradores/services/feriado_do_posto.py:321-324`. |
| **PA × AG** | Exclusão: PA `FOR UPDATE` → DELETE AG, `app/ferias/services.py:888-894,499`, `app/ferias/models.py:451-454` | Cancelar, remarcar e confirmar: AG `FOR UPDATE` → PA `FOR UPDATE`, `app/ferias/services.py:646-650,669,724,904,922` | Sim nominalmente. A exclusão recusa AG ativo e as outras portas recusam AG cancelado | Pessoa × pessoa | A guarda de estado elimina o ciclo direto demonstrável entre esses ramos. `app/ferias/services.py:889-891,647-654`, `app/ferias/models.py:305-308`. |
| **Pta × CP** | INSERT ou UPDATE Pta → UPDATE CP, `app/pautas/services.py:203-211,238,270,295,317,392` | E4B: CP `FOR UPDATE` → advisory → INSERT Pta, `app/chamados/services/fecho_runtime.py:130-142,92`, `app/pautas/services.py:375` | Mesmo CP do DP, quando o destinatário coincide. Pta do E4B é linha nova | Pessoa × máquina; cron de contador em `app/config/crons.py:417` | Espera pelo CP. Deadlock sobre a mesma Pta [nao verificado]. Há possibilidade independente de contador obsoleto gravado em silêncio, pois os COUNTs antecedem o UPDATE. `app/pautas/services.py:390-395`. |
| **Pta × Ch** | Cobertura passada com substituto: UPDATE Pta → transição Ch, `app/ponto/services/cobertura.py:312-327`, `app/pautas/services.py:295` | Sem substituto: transição Ch → INSERT Pta, `app/ponto/services/cobertura.py:318-347`, `app/pautas/services.py:203` | Mesmo dia e titular, mas Pta nova no segundo ramo | Pessoa × pessoa | Inversão de entidades demonstrada. Ciclo sobre a mesma linha de Pta [nao verificado]. |
| **CP × C** | Cobertura com substituto: UPDATE Pta → CP → transição de Ch que adquire C, `app/ponto/services/cobertura.py:312-327`, `app/pautas/services.py:295-299,392`, `app/chamados/models.py:325-337` | Cobertura sem substituto: C na transição → Pta de supervisão → CP, `app/ponto/services/cobertura.py:318-347`, `app/pautas/services.py:203-211,392` | A identidade departamental das pautas fechadas no primeiro ramo [nao verificado] | Pessoa × pessoa | Deadlock possível se disputarem o mesmo CP e C, conservando as travas em ambos os atos. |

### 2.2. Candidatos que ficam fora da tabela de inversões confirmadas

| Candidato | O que falta |
|---|---|
| V × CD por FK | V `FOR UPDATE` → CD está em `app/escala/folgas.py:668-671`. CD → FK V está em `app/ponto/portas/celula.py:352-356`, `app/escala/models.py:1850-1854`. Falta estabelecer a aquisição efetiva de `KEY SHARE` do mesmo vínculo durante a reescrita. [nao verificado] |
| Ch × J | Regularização escreve J e depois chama `ch.analisar()`, `app/ponto/services/regularizacao.py:104,135`. Falta fechar a chamada de `analisar` até a trava de Ch. [nao verificado] |
| C × RegularizaçãoExterna | Materializador adquire C antes de UPDATE da regularização, enquanto confirmação escreve a regularização antes de chamar o materializador. Falta atomic externo dos três chamadores, `app/chamados/services/regularizacao_ext.py:110,204,367-368`. [nao verificado] |
| D × Ch | Reatar beco depois de travar chamado pai. Falta a aquisição de uma D nova na mesma transação. [nao verificado] |
| A × TipoAusencia | A precede a validação travada do catálogo, `app/ponto/services/ausencia.py:541-564`. A aquisição inversa de A pelo escritor de tipo [nao verificado]. |
| AG/PA × C | Remarcação trava AG e PA e chega à aquisição dos donos, `app/ferias/services.py:724,742`, `app/ponto/services/ausencia.py:1722`. O sentido inverso [nao verificado]. |
| FM × CP | Publicação financeira posterior à trava do mensal e eventual caminho inverso [nao verificado]. |
| EventoCelula × C | A etapa financeira conserva EventoCelula no próprio atomic. A sequência contrária sobre a mesma linha do evento [nao verificado]. |
| C × Batida | O flip antigo tinha ordem invertida segundo x_b5. A implementação atual e os dois sentidos restantes [nao verificado] nesta consolidação. |
| C × Holerite | Faltam os modos das FKs e a ordem integral dos lotes. [nao verificado] |

### 2.3. Quais já derrubaram obra

O anexo x_d classifica **85 laudos causais, 80 defeitos distintos e 92 incidências por porta**, dos quais 10 defeitos seriam interceptados pela guarda existente de Colaborador e 33 dependem de ordem interentidades. São resultados fornecidos pelo anexo x_d, tabela 2.1. Numeração dos laudos originais [nao verificado].

| Classe | Obras bloqueadas segundo x_d | Situação na cópia conferida |
|---|---|---|
| C → E na declaração de folga | FT ft5, ORF or8_b | Caminho ainda presente. `app/ponto/services/declarar_dia.py:190-193`, `app/ponto/portas/celula.py:278` |
| C → E na reparação do passivo | INTERV c1, c3 | O plantio segura C antes da REGEN, que pode solicitar E. `app/chamados/services/passivo_validado.py:431-449,542-551`, `app/chamados/services/materializacao.py:2353`, `app/ponto/portas/celula.py:278` |
| V → E/C na correção retroativa | O317 f5 | x_d refere-se ao atomic externo da candidata. A cópia atual chama o escritor e depois a regeneração sem demonstrar esse atomic externo. `app/colaboradores/management/commands/corrigir_escala_retroativa.py:164-234` |
| J → C e J → Ch | DP c2, c5, c11, c6a | Regularização ainda começa por J. O envio comum de justificativa já adquiriu C, D e Ch antes de J. `app/ponto/services/regularizacao.py:87-135`, `app/ponto/services/justificativa.py:71-73,132` |
| Ordem do admin de justificativa | DP c7, c9, c10 | Admin atual herda `SoLeitura`. `app/ponto/admin.py:19-23` |
| A → E/C | LOST c2b, c3b | Correção e rejeição de férias atualmente adquirem os donos antes de A. `app/ponto/services/ausencia.py:138-142,1750-1755` |
| C → E e ordem de PK do abandono | ABAND ab2, LOST c4, c6 | Comando atual toma E do lote antes da criação de ausências e ordena C por PK. Releitura de cadastro do lote ainda necessária. `app/ponto/management/commands/marcar_abandono_provisorio.py:41-45,71-112` |
| Ordem da decisão HE | PAR v6_5b | Helper passou a adquirir E antes de C quando a entrada chega sem C registrado e requer a guarda da competência. `app/ponto/portas/he.py:151-167` |
| Ordem no espelho de férias | ABONO a8g_a | Remarcação ainda conserva AG/PA durante a aquisição dos donos. `app/ferias/services.py:724-742`, `app/ponto/services/ausencia.py:1722` |
| Cadastro futuro e propagação de template | O50 c3, c15b, c15d | Persistem aquisições condicionais da regeneração e geração por objetos anteriormente carregados. `app/ponto/portas/celula.py:267-285,1435-1471`, `app/escala/services/cadastro_tipo.py:325-372` |

Para ORDEM-GLOBAL-CONTADORPAUTA não foi apresentado em x_d um laudo causal que demonstre deadlock do mesmo par de linhas. [nao verificado]

**O que esses números provam é bloqueio de obra pelo verificador.** A quantidade de transações reais abortadas ou de trabalhadores atingidos pelos mesmos defeitos em produção permanece [nao verificado].

## 3. Cadastro lido antes da trava

Os resultados abaixo são consequências possíveis das sequências de código. Sua ocorrência efetiva em produção permanece [nao verificado].

| Porta | Dado errado possível | Guarda posterior |
|---|---|---|
| `executar_vinculo` | Vínculo criado ou reativado para desligado, posto ou template anterior, chave de feriado antiga | Aceite relê C e recusa desligado; execução direta continua sem essa conferência demonstrada. `app/colaboradores/services/vinculo.py:209-218,304-329,425,53-61` |
| `reverter_para_snapshot` | Restaurar vigência, tipo e demais atributos de retrato ultrapassado | Protege a célula editada contra exclusão. Não reconfirma o retrato do chamado. `app/chamados/services/acoes_chamado.py:138-149`, `app/colaboradores/services/vinculo.py:1056-1071` |
| `regenerar_celulas_vinculo` | `trabalha`, DNA e vínculo gerador antigos | Trava C condicionada à cobran

[truncado em 20000 de 44874 caracteres]

## 20/12 17:18 · sessao d8b32412dc8f · - · - · origem=Ronald (tmux)

RESUMO: achado | proximo: fechar cobertura dos escritores restantes e medir incidência dos ciclos por porta | onde: app/colaboradores/services/vinculo.py:244,425

# MAPA-TRAVAS — Síntese e minuta de contrato

**Hash solicitado:** `72b4c4691afdf64a6b251ba2bb031d450b4493fe`.

**Entrega parcial.** O material recebido termina no meio de x_c6, que inclusive declara outro hash. Os laudos x_c7 e x_c8 estão ausentes. A identidade independente do hash da cópia e a concordância integral dos 11 laudos ficam [nao verificado].

O achado central é a existência de ciclos entre escritores de cadastro e de ponto, mesmo com a ordem de atendimento já implementada. `app/chamados/models.py:3239-3342`, `app/colaboradores/services/vinculo.py:244,425`, `app/ponto/services/regularizacao.py:87-139`.

## 1. COBERTURA

### Escritores cuja cobertura terminal falta demonstrar

Lista dos grupos identificados nesta conferência. O caráter exaustivo perante os 11 laudos permanece [nao verificado].

| Escritores | O que falta ler até a trava |
|---|---|
| Plano de Folgas, confirmação individual e coletiva | Aquisição inicial Empresa → Colaborador → vínculo conferida. Descendência integral da correção, inclusive escrita de células e efeitos mensais. `app/escala/views_plano_folgas.py:115-124,154,214` |
| Cadastro de tipo de escala, inclusive admin | Travas mantidas pelo escritor do template antes da propagação retroativa e futura. `app/escala/services/cadastro_tipo.py:143,334,362,376` |
| Geração de células por período, reversão de regeneração, atualização de insumos em lote | Universo de donos, UPDATE/INSERT, FK e chamada posterior ao cartório. `app/ponto/portas/celula.py:1303,1415,1468,1873` |
| Decisão e revogação de HE, autorização e recusa em lote | Ordem completa do retrato HE, Empresa, Colaborador, DecisaoHE, célula e mensal, inclusive lotes. `app/ponto/portas/he.py:151-167,178,254,461,554` |
| REGEN exportada | Travas posteriores ao mensal e restituição dos carimbos. `app/ponto/portas/regen_exportada.py:146-177,186` |
| Exportação TXT e sua porta de medição | Trava de Empresa conferida. Relação com MetricaSnapshot, mensal, células, tentativa e entrega ainda incompleta. `app/folha/views.py:157`, `app/folha/porta_export.py:784,970,1038,1125,1257` |
| Cadastro de Empresa e Posto | INSERT, UPDATE, exclusões, signals e propagação de município até seus efeitos. `app/colaboradores/services/estrutura.py:13-28,43-106` |
| Férias | Agendamento, cancelamento, remarcação, alteração e exclusão de período, até Colaborador e Ausencia. `app/ferias/services.py:563,636-649,661,758,846,881` |
| Demais escritores de colaboradores por admin, signals e comandos | Fronteiras transacionais e cascatas. Cobertura pelo x_c7/x_c8 [nao verificado]. |
| Consumidor de EventoCelula e materialização de decisões | Universo completo adquirido antes das escritas de célula, ausência, Pauta e mensal. `app/chamados/reconciliador.py:1713,1760`, `app/chamados/services/materializacao.py:2353,2473` [nao verificado]. |

A lacuna mais relevante está em **escala, portas de ponto e folha**. Essas famílias contêm escritores próprios que ultrapassam a ordem das quatro entidades do atendimento. `app/escala/views_plano_folgas.py:115-124`, `app/ponto/portas/celula.py:267-279,737`, `app/ponto/portas/regen_exportada.py:148-153`.

## 2. INVERSÕES

Convenções usadas nesta seção:

- C = Colaborador.
- V = VinculoEscala, implementado por `EscalaColaborador`. `app/escala/models.py:1007`.
- CD = CelulaDia.
- E = Empresa.
- D = DisputaSupervisao.
- Ch = ChamadoColaborador.
- J = Justificativa.
- CP = ContadorPauta.

A aquisição central utiliza `FOR NO KEY UPDATE` para C e `FOR UPDATE` para D, Ch e PerguntaDisputa. `app/chamados/models.py:3304,3315,3331,3338`.

### 2.1. Tabela consolidada dos pares conferidos no código

As consequências descritas são resultados possíveis dos entrelaçamentos indicados. A ocorrência efetiva de qualquer deles em produção está [nao verificado].

| Par | Sequência 1 | Sequência 2 | Mesma linha? | Concorrência em produção | Resultado possível hoje |
|---|---|---|---|---|---|
| **C × V** | Desligamento: C `app/colaboradores/services/desligamento.py:158` → V UPDATE `app/colaboradores/services/desligamento.py:232`, `app/colaboradores/services/vinculo.py:669`. | Vínculo com aceite: V UPDATE `app/colaboradores/services/vinculo.py:244,313,669` → C `:425,57`. Alteração de feriado também faz V UPDATE `:930` → E → C `app/ponto/portas/celula.py:278-279`. | Sim, possível sobre o mesmo vínculo ativo e seu dono. | Pessoa × pessoa ou cron de desligamento, `app/colaboradores/views.py:478,1574`, `app/config/crons.py:481`. Sobreposição real [nao verificado]. | Espera e, fechado o ciclo, erro de deadlock para uma transação. |
| **C × CD** | Edição humana: C → CD `FOR UPDATE`, `app/ponto/portas/celula.py:728,737`. Desligamento também conserva C durante o suplemento futuro, `app/colaboradores/services/desligamento.py:158,232`, `app/colaboradores/services/vinculo.py:690`. | Vínculo com aceite, ramo futuro: CD `FOR UPDATE` `app/ponto/services/cadastro_futuro.py:32,54-57`, chamado por `app/colaboradores/services/vinculo.py:364` → C `:425,57`. | Sim, célula gerada futura do mesmo dono, alcançada pelas duas portas. | Pessoa × pessoa ou cron de desligamento. `app/ponto/views.py:3651`, `app/config/crons.py:481`. Sobreposição real [nao verificado]. | Deadlock possível quando a célula foi adquirida antes do dono. |
| **E × V** | Plano de Folgas confirmado: E → C → V `FOR NO KEY UPDATE`. `app/escala/views_plano_folgas.py:119-124,154`, `app/folha/export.py:612`. | Alteração de feriado do vínculo: V UPDATE `app/colaboradores/services/vinculo.py:930` → E `FOR NO KEY UPDATE` `app/ponto/portas/celula.py:278`, `app/folha/export.py:612`. | Sim, vínculo e empresa do mesmo colaborador, havendo cobrança viva no ramo regenerado. | Pessoa × pessoa ou comando de sincronização. `app/colaboradores/services/feriado_do_posto.py:365-372`, `app/colaboradores/management/commands/sincronizar_feriado_admin.py:70-74`. Execução real [nao verificado]. | Ciclo bloqueante entre duas travas incompatíveis. |
| **E × C** | Plano de Folgas: E → C `app/escala/views_plano_folgas.py:120-123`. Mensal serializado: E → C `app/ponto/services/fechamento.py:2324-2325`. | Declaração ordinária de folga: C `app/ponto/services/declarar_dia.py:190` → lançamento `app/escala/folgas.py:353-360` → regeneração `:305-311` → E, se houver cobrança viva, `app/ponto/portas/celula.py:268-279`. | Sim, mesmo colaborador e sua empresa. | Pessoa × pessoa ou efeito mensal de batida, `app/ponto/registro_batida.py:267-277`. Ocorrência simultânea [nao verificado]. | Deadlock possível. Em ramo distinto, o fechamento guardado reconhece a ordem incompatível e pula a escrita, `app/ponto/services/fechamento.py:1115-1125`. |
| **C × J** | Envio de justificativa: C → D → Ch `app/ponto/services/justificativa.py:71-72` → J `FOR UPDATE` `:132-134`. | Regularização de turno: J UPDATE `app/ponto/services/regularizacao.py:104` → C pela ausência intermediária `:116`, `app/ponto/services/ausencia.py:788,503,125`. Alternativamente, `ch.analisar()` em `app/ponto/services/regularizacao.py:135` chega a C em `app/chamados/models.py:896-897,798`. | Sim, justificativa pendente do mesmo colaborador e turno, com entrada correspondente. | Pessoa × pessoa, desde `app/api/views.py:1938,2828` e `app/ponto/views.py:1642,3391`. Simultaneidade real [nao verificado]. | Deadlock possível. |
| **D × J** | Envio: D `app/ponto/services/justificativa.py:72`, `app/chamados/models.py:3315` → J `app/ponto/services/justificativa.py:132`. | Regularização: J UPDATE `app/ponto/services/regularizacao.py:104` → análise de chamado `:135` → D `app/chamados/models.py:897,798,3315`. | Sim, quando a disputa aberta pertence ao universo do mesmo colaborador. | Mesmas portas do par C × J. | Ordem invertida adicional do mesmo ato. O conflito pode manifestar-se primeiro em C. |
| **Ch × J** | Envio: Ch `app/ponto/services/justificativa.py:72`, `app/chamados/models.py:3331` → J `app/ponto/services/justificativa.py:132`. | Regularização: J UPDATE `app/ponto/services/regularizacao.py:104` → Ch `:135`, `app/chamados/models.py:897,798,3331`. | Sim, quando o chamado pertence ao conjunto vivo comum. | Mesmas portas do par C × J. | Ordem invertida adicional, abrangida pela mesma cura. |
| **C × Ch** | Aquisição conjunta dos donos e atendimento: C do conjunto → Ch. `app/chamados/models.py:3277-3282,3304,3331`, usada no desligamento `app/colaboradores/services/desligamento.py:157-179`. | Arquivamento em lote: C₁ → Ch₁ → C₂ → Ch₂ no mesmo atomic. `app/chamados/views_arquivar.py:146-159`, `app/chamados/services/arquivo.py:170-172`, `app/chamados/models.py:540`. | Ch₁ e C₂ pertencem a donos diferentes. Ciclo concreto entre os mesmos registros [nao verificado]. | Porta humana × atos coletivos. Uso efetivo do arquivamento em lote [nao verificado]. | Espera possível. Deadlock específico depende do universo e da ordem efetiva dos lotes. |
| **C × C, PKs distintos** | Atualização coletiva de situação: todos C por PK crescente. `app/colaboradores/services/colaborador.py:174-181,81`, `app/chamados/models.py:3304`. | Edição inteira de C sem matrícula: trava o C alvo → trava o C da maior matrícula. `app/colaboradores/services/colaborador.py:158-160,90`, `app/colaboradores/models.py:427-439`. | Sim, condicional a ambos os PKs estarem no lote e à ordem da matrícula divergir da ordem de PK. | Escritores de cadastro. Existência dessa combinação na frota [nao verificado]. | Deadlock possível entre dois colaboradores. |
| **Pauta × CP** | Pauta INSERT/UPDATE → CP UPDATE. `app/pautas/services.py:203,238,270,295,317,392`. | E4B: CP `FOR UPDATE` → advisory da competência → INSERT Pauta. `app/pautas/services.py:375`, `app/chamados/services/fecho_runtime.py:130-142,92`. | Mesmo CP departamental, sim. Mesma Pauta, o E4B cria linha nova. | Pessoa × máquina, incluindo cron de contador `app/config/crons.py:417`. Incidência real [nao verificado]. | Espera pelo contador. Contagem obsoleta pode ser gravada silenciosamente, pois o COUNT precede a aquisição no UPDATE, `app/pautas/services.py:390-395`. Deadlock por este par isolado [nao verificado]. |
| **Posto × V, por FK** | Marca do posto: Posto `FOR NO KEY UPDATE` → V UPDATE. `app/colaboradores/services/feriado_do_posto.py:366-372`, `app/colaboradores/services/vinculo.py:930`. | Vínculo novo ou modificado referencia Posto. `app/colaboradores/services/vinculo.py:305,313,317-329`, `app/escala/models.py:1009`. | Mesmo Posto possível. | Pessoa × pessoa ou comando, `app/colaboradores/management/commands/sincronizar_feriado_admin.py:70-74`. | O `KEY SHARE` da FK é compatível com `NO KEY UPDATE`. O código documenta a correção desse ciclo histórico em `app/colaboradores/services/feriado_do_posto.py:321-324`. Momento efetivo da FK implantada [nao verificado]. |

**Resultado decisivo:** os quatro pares C × V, C × CD, E × V e E × C têm sequências incompatíveis abertas no código. A cura do cadastro precisa considerar simultaneamente as quatro relações. As três primeiras compartilham escritores de vínculo e regeneração nas referências acima.

### 2.2. Pares ainda pendentes

- V × CD por restauração de snapshot, DELETE e FK da geradora. `app/colaboradores/services/vinculo.py:1056-1068`, `app/escala/models.py:1850-1854` [nao verificado].
- CD × C em regeneração ordinária que só descobre cobrança depois da primeira escrita da célula, e no comando `celula_veredito_velho`. `app/ponto/portas/celula.py:356,547`, `app/ponto/management/commands/celula_veredito_velho.py:155,172` [nao verificado].
- Ch × D no comando `reatar_beco_folga_ao_limbo`. `app/chamados/services/fio.py:1215-1222` [nao verificado].
- PerguntaDisputa × C nos carimbos avulsos, ramo vazio de decisões e relavratura em lote. `app/chamados/models.py:5305-5310` [nao verificado].
- E × C pelos chamadores diretos de `julgar_colab` que já carregam C. `app/ponto/services/cartorio.py:1064-1100` [nao verificado].
- C × Ausencia em DELETE seguido de signal de julgamento com atomic externo. `app/ponto/signals.py:186-188` [nao verificado].
- AgendamentoFerias/PeriodoAquisitivo × Ausencia ou C. `app/ferias/services.py:646-649` [nao verificado].
- FechamentoMensal × C/E pelas portas de restauração e publicação. `app/ponto/services/fechamento.py:1741-1751` [nao verificado].
- CP × C/Ch nos chamadores que continuam escrevendo após o E4B, inclusive aquisição de outros contadores na mesma transação. `app/chamados/services/fecho_runtime.py:164-171` [nao verificado].

## 3. CADASTRO LIDO ANTES DA TRAVA

| Porta | Dado errado possível | Guarda posterior |
|---|---|---|
| `executar_vinculo` direto | Vínculo criado com posto anterior ou após desligamento concorrente. `app/colaboradores/services/vinculo.py:209-218,304-329` | Conferência do dono na entrada [nao verificado]. |
| `executar_vinculo` com aceite | Veredito de vínculo e snapshot anteriores à transferência ou correção concorrente. `app/colaboradores/services/vinculo.py:209-218,425,449-455` | A releitura tardia já veta desligado em `:53-61`. A recomposição do veredito permanece pendente. |
| `sincronizar_feriado_admin` | Flag de feriado correspondente a cargo ou marca antiga. `app/colaboradores/management/commands/sincronizar_feriado_admin.py:45-73` | O escritor compara o valor da instância recebida em `app/colaboradores/services/vinculo.py:926-930`. |
| `fechar_vigencia` | Foto de auditoria e alcance da regeneração calculados pela vigência anterior. `app/colaboradores/services/vinculo.py:666-692` | O UPDATE repete o filtro de início admissível em `:669`. |
| `salvar_inteiro`, `salvar_reativacao` | Campos de cadastro antigos sobrescrevendo edição concorrente. `app/colaboradores/services/colaborador.py:158-160,194-200` | A situação possui guarda própria. A instância inteira segue para o save. |
| Criação e edição de ausência | Ato protegido pela Empresa anterior à transferência. `app/ponto/services/ausencia.py:135-142,503-509` | Confere o proprietário da ausência. Conferência posterior da empresa [nao verificado]. |
| Criação de ausência | Data final calculada segundo configuração antiga de TipoAusencia. `app/ponto/services/ausencia.py:462,564` | Admissão relida em `FOR SHARE`, `:91-103`. Recomputação do fim após essa leitura [nao verificado]. |
| Declaração de folga | Folga associada ao vínculo anteriormente vigente. `app/ponto/services/declarar_dia.py:182-193` | O vínculo é escolhido antes da trava de C. |
| Regularização de turno | Justificativa criada para entrada que deixou de ser órfã durante a corrida. `app/ponto/services/regularizacao.py:52-66,87-104` | Nova conferência do pareamento antes da escrita [nao verificado]. |
| Recálculo mensal | Resultado produzido com insumos ou cadastro anteriores. | A guarda mensal identifica troca de Empresa e pula a escrita, `app/ponto/services/fechamento.py:1133-1138`. O callback serializado relê e repete a aquisição em `:2318-2330`. Proteção de todos os insumos [nao verificado]. |
| Abertura pelo DP | Contexto com Empresa, Posto ou nome antigos. `app/chamados/services/abertura.py:166-198` | Recusa de nascimento e dedup em `:168-175`. Releitura integral do cadastro usado no contexto [nao verificado]. |
| `anotar_contexto` e `renovar_contexto` | Perda de chave concorrente ou restauração de informação anteriormente removida. `app/chamados/services/contexto.py:70-78,97-104` | A trava vem depois da composição do JSON. |
| Arquivamento em lote | Silenciamento determinado por verbo ou estado anterior. `app/chamados/views_arquivar.py:135-159` | O filtro de elegibilidade do queryset e a permissão são reaplicados. A eleição do verbo continua anterior ao atomic. |
| Pauta e contador | Horários sobrescritos, cancelamento de pauta já realizada, contador desatualizado. `app/pautas/services.py:236-241,263-274,311-320,390-395` | Há guarda de autoria, destinatário e estado anterior. O refresh posterior à escrita pode chegar tarde. |

A incidência de cada gravação silenciosamente incorreta na frota ou em dinheiro exportado fica [nao verificado].

## 4. ORDEM

**Uma ordem única respeitada por todos os escritores atuais é impossível.** Basta o ciclo:

```text
Colaborador → VinculoEscala → CelulaDia
      ↑                           │
      └───────────────────────────┘
```

O desligamento fornece C → V → CD. O vínculo com aceite pode conservar V e CD antes de solicitar C. `app/colaboradores/services/desligamento.py:158,232`, `app/colaboradores/services/vinculo.py:669,690,364,425`, `app/ponto/services/cadastro_futuro.py:32`.

Existe também o ciclo E → C → E entre o Plano de Folgas/mensal e a declaração de folga com regeneração de cobrança viva. `app/escala/views_plano_folgas.py:120-123`, `app/ponto/services/declarar_dia.py:190`, `app/escala/folgas.py:308`, `app/ponto/portas/celula.py:278`.

### Ordem de referência para o contrato

A ordem de atendimento já escrita é:

**MetricaSnapshot HE, quando aplicável → Colaborador por PK → DisputaSupervisao → ChamadoColaborador → PerguntaDisputa**, com aquisição por conjunto no topo do ato. `app/chamados/models.py:3239-3342`.

Como ordenação candidata dos demais escritores examinados, proponho à minuta:

**Posto → Empresa → Colaborador → Disputa → Chamado → Pergunta → VinculoEscala → CelulaDia → Justificativa → Ausencia → FechamentoMensal → ContadorPauta → Pauta.**

A ordenação é técnica e provisória. Compatibilidade com todas as cascatas e FKs [nao verificado]. A precedência de E sobre C e V já exemplificada no Plano de Folgas sustenta parte dela. `app/escala/views_plano_folgas.py:119-124`.

### Contagem conferida

No recorte de **22 portas ou ramos distintos**, usando somente as sequências de aquisição examinadas:

| Classificação | Quantidade | Portas |
|---|---:|---|
| Seguem a ordem candidata no trecho examinado | 11 | Desligamento, Plano confirmado, edição de dia, envio de justificativa, análise de chamado, julgamento ordinário, mensal guardado, criação de ausência, E4B, anotação e renovação de contexto. `app/colaboradores/services/desligamento.py:158-232`, `app/escala/views_plano_folgas.py:119-124`, `app/ponto/portas/celula.py:728-737`, `app/ponto/services/justificativa.py:72-132`, `app/chamados/models.py:798,897`, `app/ponto/services/cartorio.py:1093-1100`, `app/ponto/services/fechamento.py:1127-1192`, `app/ponto/services/ausencia.py:503,542`, `app/chamados/services/fecho_runtime.py:130-142`, `app/chamados/services/contexto.py:77-104` |
| Violam a ordem candidata | 11 | Vínculo com aceite, mudança de feriado, declaração de folga, regularização de turno, arquivamento em lote, save inteiro sem matrícula no ramo invertido, escrever Pauta, marcar lida, marcar feita, marcar feita pelo sistema e cancelar. Referências e condições na tabela do item 2. |

O total global e a existência de uma ordem seguida pela maioria de **todos** os escritores permanecem [nao verificado].

### Batida de chão

A batida insere o fato em `app/ponto/registro_batida.py:223`. O julgamento pode ser acionado pelo signal em `app/ponto/signals.py:167-171`. O efeito mensal serializado tem proteção contra falha e reutiliza E → C. `app/ponto/registro_batida.py:244-251,267-277`, `app/ponto/services/fechamento.py:2324-2328`.

A aceitação do fato de chão continua regida pela zona inviolável de `CLAUDE.md:118-121`. A guarda de ordem pertence aos atos derivados que podem ser repetidos com segurança. A cobertura de todas as cascatas síncronas da batida fica [nao verificado].

## 5. MINUTA DE CONTRATO

A autoridade existente registra os donos adquiridos e permite conferi-los com `exigir_colaboradores_travados`. `donos_relidos_sob_a_trava` entrega a instância relida. `trava_do_colaborador` delega à aquisição central. `app/chamados/services/trava_do_colaborador.py:74-143`, `app/chamados/models.py:3230-3236`.

O contrato técnico candidato determina a aquisição no topo do ato, antes dos dados que decidem a escrita, seguida de conferência do universo e releitura. A guarda existente confere C e precisa ser utili

[truncado em 20000 de 30913 caracteres]

## 20/12 17:13 · sessao 3d43e1a41f3e · O50-CELULA-APOS-DESLIGAMENTO · leitura · origem=Code

RESUMO: achado | proximo: encaminhar o julgamento monetario a DIA-DA-BATIDA-JUIZ-UNICO e selar a protecao da entrega antes de abrir a fatia 2 | onde: app/ponto/motor_calculo_v2.py:1621

# O50-CELULA-APOS-DESLIGAMENTO — fatia 2/4

**PAPEL: leitura**

**PARECER: nenhuma das três opções demonstrou cumprir integralmente o contrato.** Existe um contraexemplo monetário mesmo quando `eh_dia_trabalho` permanece como está e apenas o previsto numérico passa a zero. `app/ponto/motor_calculo_v2.py:1612-1675`.

## 1. Contrato de leitura

O contrato vigente da função aritmética distingue três estados, e o leitor da célula preserva esses estados. `app/escala/models.py:1216-1243,1399-1402`.

| Resposta | Significado vigente |
|---|---|
| `True` | Trabalho previsto. |
| `False` | Folga prevista. |
| `None` | Âncora desconhecida. |

Fonte dos três significados: `app/escala/models.py:1401`.

O desligamento efetivado é uma informação cadastral adicional. Sua autoridade existente é `esta_desligado`, e a classe posterior já é reconhecida por `_fora`. `app/colaboradores/services/desligamento.py:27-55`, `app/escala/services/leitor_celula.py:38-59`.

### 1.1. Consumidores determinantes

Considere o dia posterior à demissão efetivada, com vínculo vigente e célula antiga `trabalha=True`.

| Consumidor | `True` | `False` | `None` | Efeito com e sem batida |
|---|---|---|---|---|
| `minutos_previstos_do_dia` | Calcula pelos marcos | Zero | Zero | Independente de batida. `app/escala/utils.py:2421-2456` |
| `intervalo_declarado_do_dia` | Calcula intervalo | Zero | Zero | Independente de batida. `app/escala/utils.py:2373-2392` |
| Motor, previsto do dia | Previsto calculado | Zero | Zero | Alimenta o cálculo monetário. `app/ponto/motor_calculo_v2.py:1375-1449` |
| Motor, partição de períodos | Período comum | Período de FT, salvo intermitente | Período comum | Com período trabalhado, `False` pode criar FT. Sem período, esse ramo não cria FT. `app/ponto/motor_calculo_v2.py:2729-2778` |
| Motor, banco semanal | Conta dia previsto | Exclui dia | Exclui dia | Altera a composição dos dias previstos, inclusive sem batida. `app/ponto/motor_calculo_v2.py:3743-3749` |
| Calculador, alimentação | Trabalho | Folga | Trabalho | A conversão `is not False` ocorre independentemente de batida. `app/ponto/calculador/alimentacao.py:503-516,604-619` |
| Calculador, regras de FT | Período ordinário | Candidato a FT | Trabalho pela alimentação anterior | Com minutos trabalhados, a rubrica depende de feriado, ciclo, escala certa e demais condições. Sem minutos, não nasce valor de FT. `app/ponto/calculador/regras.py:370-455,768-836` |
| Regra auxiliar `folga_trabalhada_do_dia` | Sem FT | FT | Consulta a folga semanal | Exige realizado positivo. Chamador efetivo da regra auxiliar [nao verificado]. `app/ponto/calculador/regras.py:471-503` |

### 1.2. Fechamento dos consumidores diretos adicionais

A busca nominal identificou os sítios produtivos abaixo. Excluí da tabela as chamadas identificadas como pertencentes ao método homônimo de `TipoEscala`, cuja distinção pode ser observada em `app/escala/models.py:816,1469,1516`. A conferência integral das referências em testes e eventuais chamadas dinâmicas permanece [nao verificado].

**Legenda:** T = `True`, F = `False`, N = `None`.

| Sítio | T | F | N | Relação com a batida |
|---|---|---|---|---|
| `app/api/views.py:266-286,913-930` | Horários | Sem horários | Sem horários, âncora ausente | A resposta da escala independe da batida. |
| `app/api/views_core.py:252-270` | Horários | Sem horários | Âncora ausente | Idem. |
| `app/api/views.py:1550-1587` | Marcos se dentro do vínculo | Marcos vazios | Marcos vazios | Ramo de preenchimento sem batidas. Resultados existentes seguem `_por_data`. |
| `app/colaboradores/views.py:296-301,2384-2396` | Marcos previstos | Sem marcos | Sem marcos | Leitura de agenda, independente de batida. |
| `app/colaboradores/views.py:3045-3056` | Possível retorno após F | Folga inicial | Não caracteriza folga inicial | Universo de ativos, conforme `:3021-3022`. |
| `app/ferias/management/commands/alertar_retornos.py:28-35` | Retorno | Folga inicial | Não caracteriza folga inicial | Universo de ativos. |
| `app/escala/views.py:56-59` | Marcos | Marcos vazios | Marcos vazios | Rótulo final [nao verificado]. |
| `app/escala/alimentacao.py:431` | Inclui a data | Exclui | Exclui | Efeito posterior com batida [nao verificado]. |
| `app/escala/utils.py:802` | Atribui T | Atribui F | Atribui N | Corpo subsequente [nao verificado]. |
| `app/escala/utils.py:1757` | Não reconhece folga | Reconhece folga | Não reconhece folga | Consequência integral [nao verificado]. |
| `app/escala/utils.py:1906` | Sem flag de indefinição | Sem flag de indefinição | Flag de indefinição | Consequência integral [nao verificado]. |
| `app/escala/regua_defesa.py:143,168` | Calculável, salvo defeito independente | Idem | Limbo | Resultado completo com batida [nao verificado]. |
| `app/escala/regua_defesa.py:191` | Não conta folga | Conta folga | Não conta folga | Resultado agregado [nao verificado]. |
| `app/escala/services/furos_diarios.py:321` | Não satisfaz o teste de indefinição | Idem | Satisfaz | Resultado final do diagnóstico [nao verificado]. |
| `app/escala/services/fase_na_tela.py:68` | T | F | N | Transporta previsto cru. |
| `app/escala/services/fase_na_tela.py:185,205-219` | Inclui plantão | Exclui | Exclui | T sem par pode contar furo previsto. F/N retiram essa ocorrência. |
| `app/escala/services/impacto_troca.py:39-48` | Examina furo | Descarta | Descarta | T sem turno completo pode contar furo. |
| `app/escala/services/escala_auto.py:144-155` | Candidato a proposta de folga | Descarta | Candidato em limbo | Depende do padrão de dias sem batida. |
| `app/escala/services/previsto_cego.py:95-114` | Previsto zero pode virar `CAUSA_MARCOS` | Segue caminho de causa anterior | `CAUSA_FASE` | Zero novo pode alterar diagnóstico. |
| `app/escala/views_plano_folgas.py:82-110` | Dia calculável | Folga projetada | Sem previsão | Independente de batida. |
| `app/chamados/detector_anomalias.py:143-171` | Analisa desvio | `batida_em_folga` grave | OK | Com batida, F pode criar anomalia atualmente inexistente. |
| `app/chamados/services/disputa_emissao.py:911-918` | Tem base | Sem base | Tem base | Com batida própria, já responde que há base. Sem batida, T/N mantêm base. |
| `app/escala/servico_jornada.py:532-557` | Falta real | Improcedente | Ambíguo | Com batidas, decide saldo antes dessa consulta. |
| `app/core/views.py:382-401` | Ausente hoje se sem entrada | Exclui | Exclui | Com entrada, pula a consulta de escala. |
| `app/core/services/painel_op.py:34-35` | Previsto | Folga | Escala suspeita | Independente de batida. |
| `app/core/services/painel_op.py:131-138` | Examina horário previsto | Exclui | Exclui | Independente de batida nessa condição. |
| `app/ponto/portas/celula.py:977-987` | Marcos | Sem turno | `_NaoSei` | Insumo do dia vizinho de permuta. |
| `app/ponto/portas/celula.py:998-1001` | Booleano T | Booleano F | Erro | Insumo de permuta. |
| `app/ponto/portas/celula.py:1058-1067` | Pode ceder | Pode assumir | Erro | Desligados vetados antes, em `:1032-1040`. |
| `app/ponto/precedencia.py:614-623` | Prossegue | Veta falta sem jornada | Prossegue como limbo | N conserva possibilidade de exigibilidade. |
| `app/ponto/services/diagnostico_escala.py:153` | Atribui T | Atribui F | Atribui N | Efeito posterior [nao verificado]. |
| `app/ponto/services/dia_pago.py:486` | Passa `is not False` | Toma outro ramo | Passa `is not False` | Efeito monetário integral [nao verificado]. |
| `app/ponto/services/fechamento.py:968` | Inclui previsto se elegível | Exclui | Exclui | Composição da competência. |
| `app/ponto/services/cartorio.py:2111-2112` | Examina marco para emissão | Não entra | Não entra | O veto ao desligado antecede esse sítio, em `:2089-2090`. |
| `app/ponto/services/cartorio.py:2302-2305` | Prossegue | Barra | Barra | Consequência integral [nao verificado]. |
| `app/ponto/services/espelho.py:234` | Inclui dia da semana | Exclui | Exclui | Efeito subsequente [nao verificado]. |
| `app/ponto/services/faltas_de_hoje.py:40` | Habilita condição | Depende do limbo | Depende do limbo | Resultado integral [nao verificado]. |
| `app/ponto/management/commands/censo_fase_12x36.py:179` | Conta previsto | Exclui | Exclui | Com turno real, F/N podem aumentar folga trabalhada na medida. |
| `app/ponto/management/commands/vigia_plantio_overnight.py:37-55` | Sem achado nesse teste | Achado | Sem achado nesse teste | Exige batida materializada aprovada. |
| `app/ponto/management/commands/detectar_ausencias.py:144-188` | Calculável, salvo defeito | Idem | Limbo | Passadas posteriores de emissão [nao verificado]. |
| `app/ponto/management/commands/emitir_furo_retroativo.py:144-157` | Pode emitir mediante demais condições | Conta limbo e pula | Conta limbo e pula | Depende do furo elegível. |
| `app/ponto/management/commands/diff_calculador.py:438` | Trabalho | Folga | Trabalho | Alimenta a medida monetária. |
| `app/ponto/management/commands/processar_alertas_avancados.py:49` | Prossegue | Pula | Pula | Resultado integral [nao verificado]. |
| `app/relatorios/furos.py:77-87` | Pula limbo | Pula limbo | Pode reconhecer limbo | Universo de ativos. |
| `app/relatorios/management/commands/diff_extrato_parcial.py:53-69` | Inclui dia previsto | Exclui | Exclui | Previsto e batidas alimentam motor. |

O fechamento nominal acima é mais abrangente que a verificação dos corpos. As linhas marcadas com `[nao verificado]` permanecem pendentes de leitura integral.

## 2. Escolha

### Opção A — devolver `False`

**Reprovada.**

Com par apurado, `False` pode transformar o período ordinário em folga trabalhada. A classificação posterior pode destiná-lo a FT, HE100 de feriado ou trabalho comum, conforme a régua aplicável. `app/ponto/motor_calculo_v2.py:2732-2753`, `app/ponto/calculador/regras.py:370-454`.

Além disso, `False` pode criar a anomalia grave `batida_em_folga` na detecção de anomalias. `app/chamados/detector_anomalias.py:143-171`.

Sem batida, o previsto fica zero e o ramo monetário de FT carece de realizado. `app/escala/utils.py:2431`, `app/ponto/calculador/regras.py:494-503`.

### Opção B — devolver `None`

**Reprovada.**

Zera previsto e intervalo, mas a alimentação do calculador interpreta `None` como trabalho possível. Outros consumidores interpretam a mesma resposta como limbo, fase indefinida ou base de cobrança. `app/escala/utils.py:2381,2431`, `app/ponto/calculador/alimentacao.py:514`, `app/ponto/precedencia.py:614-623`, `app/escala/services/previsto_cego.py:106`, `app/chamados/services/disputa_emissao.py:918`.

A alteração também alcança a composição dos dias previstos no cálculo semanal. `app/ponto/motor_calculo_v2.py:3743-3749`.

### Opção C — conservar a função e zerar na autoridade dos minutos

**É a candidata que conserva a semântica do vínculo, mas está reprovada para pouso isolado.** A autoridade numérica existente alimenta diretamente o motor, inclusive seu julgamento da janela de HE. `app/escala/models.py:1216-1243`, `app/ponto/motor_calculo_v2.py:1425,1612-1675`.

#### Contraexemplo decisivo

Caso de código a ser reproduzido por porta:

- Dia posterior com célula `trabalha=True`, feriado e previsto originalmente positivo. `app/escala/models.py:1242`, `app/escala/utils.py:2431-2456`.
- Par com minutos trabalhados, empresa sob janela de HE e ausência de autorização aplicável. `app/ponto/motor_calculo_v2.py:1612-1629`.
- Com previsto positivo, o bloqueio de dia sem previsto retorna sem aplicar sua transformação. `app/ponto/motor_calculo_v2.py:1625`.
- Com previsto zero, mantendo `True`, o feriado satisfaz a condição do bloqueio. Os minutos trabalhados e componentes de HE, intervalo e noturno podem passar à pendência da janela. `app/ponto/motor_calculo_v2.py:1621-1675`.

A execução desse contraexemplo e sua ocorrência em produção estão [nao verificado]. O caminho causal está identificado no código.

**Portanto, o zero numérico também pode mover dinheiro pela opção C**, mesmo sem criar FT pela resposta booleana. `app/ponto/motor_calculo_v2.py:1612-1675`.

Quanto à falta sem batida, o zero reduz a soma de minutos de falta que consulta `_jornada_do_dia`. A preservação integral do veredito, contador e demais caminhos de cobrança está [nao verificado]. `app/ponto/motor_calculo_v2.py:1451-1468`.

### 2.1. Sítio pertencente à DIA-DA-BATIDA-JUIZ-UNICO

| Sítio | Pergunta que precisa ser resolvida pela dona |
|---|---|
| `app/ponto/motor_calculo_v2.py:2729-2753` | Como o período atribuído ao dia posterior entra na partição monetária sem adquirir significado de folga prevista? |
| `app/ponto/motor_calculo_v2.py:1594-1675` | Como o previsto posterior zero conserva a classificação monetária anterior sob janela de HE? |
| `app/ponto/motor_calculo_v2.py:3743-3749` | Como preservar a composição semanal aplicável? |
| `app/ponto/calculador/alimentacao.py:514` e `app/ponto/calculador/regras.py:370-454` | Como o calculador recebe o mesmo julgamento sem interpretar o fato posterior como FT ou indefinição de escala? |

O motor está em zona inviolável. Uma dependência de juiz ainda em unificação segue a obra dona. `CLAUDE.md:119`, `app/docs/CORTES.md:854-855`.

### 2.2. O que sobra para a O50

Existem dois contratos de leitura distintos ainda pertinentes à O50.

- O leitor da célula já apresenta previsto zero nas classes posteriores. Sua classe DP/CURA precisa continuar respeitando a O66, inclusive quando existe batida apurável em outro dia. `app/escala/services/leitor_celula.py:26-31,38-59,514-521`, `app/chamados/tests/test_o66_classe_c_memoria.py:279,296`.
- A célula excepcional posterior precisa ficar fora das assinaturas A8/A2. Hoje o esmeril lê diretamente `trabalha is False`, turno e quantidade de batidas. A resposta de `eh_dia_trabalho` por si só não modifica esse sítio. `app/ponto/services/esmeril_espelho.py:81-91,122-132,178`.

A atribuição temporal do fato deve aproveitar o mapa de dias das batidas da autoridade existente. O uso da meia-noite civil por `_fora` pode confundir a saída do último turno noturno com fato posterior. `app/ponto/turnos.py:3341-3383`, `app/escala/services/leitor_celula.py:53-57`.

A fatia 1 fornecida encaminha o fato atribuído ao juiz do dono pelo novo insumo em `cadastro_do_dia` e `dono_da_divergencia`. Seu pouso efetivo está [nao verificado]. `app/ponto/supra_juiz.py:162-224`, `app/ponto/management/commands/e6_oraculo.py:98-110`, anexo `x_3_fatia1.patch`.

## 3. Competência entregue

**Não existe guarda demonstrada que garanta igualdade integral das três saídas dinâmicas após a alteração pretendida.**

| Saída | Guarda ou fonte existente | Resultado da conferência |
|---|---|---|
| Tela do espelho | `folha_manda` pode aplicar totais da folha ou da lavratura. | Proteção parcial. O serviço alimenta previsto e intervalo vivos e devolve dias e resultado apurados. `app/ponto/services/espelho.py:1211-1218,1295-1328,1369-1394`, `app/relatorios/cartao_pela_celula.py:353-396` |
| PDF reemitido | Consulta o mesmo espelho com `periodo_exato=True`. | Herda a leitura dinâmica dos dias. O serviço soma previsto vivo nesse modo. `app/relatorios/pdf_espelho.py:239-259,289-323`, `app/ponto/services/espelho.py:1337-1345` |
| Cartão, totais mensais | Fechamento gravado. | O previsto do cabeçalho pode permanecer protegido. A igualdade integral dos dias permanece [nao verificado]. `app/relatorios/cartao_pela_celula.py:110-114,325-328,353-396` |
| TXT reemitido | Porta de exportação, classificação e recálculo em somente leitura. | Há nova montagem das linhas e novo conteúdo. Igualdade após a mudança do previsto vivo [nao verificado]. `app/folha/views.py:155-162,177-210,254-260,282-303` |
| TXT original | Download de `ExportacaoDominio.conteudo`. | Preserva o conteúdo registrado. `app/folha/views.py:590-605` |

A autoridade que deve responder pela condição de entrega já existe:

- `competencia_entregue`, pela empresa, mês e ano do TXT vigente. `app/folha/export.py:668-700`.
- `competencia_fechada_para_celula`, que também contempla holerite publicado. `app/folha/export.py:709-740`.
- A competência de um dia corresponde à janela definida pelo corte da empresa, identificada pelo mês e ano do fim da janela. `app/ponto/janelas.py:22-45,66-75`.

A proteção dos escritores por estado aprovado/exportado existe em outra porta. Sua existência não prova congelamento da leitura dinâmica. `app/ponto/janelas.py:87-104`, `app/ponto/services/espelho.py:1337-1345`.

A L-113 permite recálculo fora da guarda especial. A restrição adicional desta obra é literal no aval x_2, itens 2 e 7 do texto fornecido, em conjunto com a preservação da versão entregue e do passivo. `app/docs/LEIS.md:160-161`, `app/docs/BACKLOG.md:1513`.

### Evidência fornecida

| Competência | Estado | Colaboradores | Dias | Previsto positivo posterior |
|---|---|---:|---:|---:|
| 10/2026 | Entregue | 1 | 1 | 660 min |
| 10/2026 | Não entregue | 4 | 91 | 41.250 min |
| 11/2026 | Não entregue | 4 | 76 | 38.550 min |
| 12/2026 | Não entregue | 4 | 74 | 37.430 min |

Transcrição de `x_1_censo.md`, seção 5. Execução independente e cobertura integral da sonda [nao verificado].

A proteção precisa demonstrar igualdade do conteúdo das saídas reemitidas para o caso entregue, além da igualdade dos registros históricos. O espelho e o PDF ainda possuem caminhos vivos de previsto. `app/ponto/services/espelho.py:1337-1345`, `app/relatorios/pdf_espelho.py:239-259`.

## 4. Ordem de pouso em relação à fatia 3 [nao verificado]

**O pouso antecipado sem regressão está impedido pelo contrato monetário e pela ausência de prova de proteção integral da entrega.** `app/ponto/motor_calculo_v2.py:1612-1675`, `app/ponto/services/espelho.py:1337-1345`, `CLAUDE.md:162-167`.

Os escritores vigentes demonstram ainda que mudar somente o leitor não materializa a regra de nascimento.

| Escritor | Comportamento vigente |
|---|---|
| `regenerar_celulas_vinculo` | Pode estender até o horizonte da competência. Nos dias cobertos, consulta `eh_dia_trabalho_calculado`, cria célula ausente e reescreve DNA de célula gerada conforme o cálculo. `app/ponto/portas/celula.py:223-229,282-285,336-365` |
| Regeneração fora da vigência | Pode converter célula gerada existente em F, alterar DNA e desfazer julgamento futuro nas condições da porta. `app/ponto/portas/celula.py:307-334` |
| `gerar_celulas_periodo` | Consulta diretamente a função aritmética e materializa célula. `app/ponto/portas/celula.py:1465-1480` |
| `editar_dia` | Aceita trabalho, folga e, sob condições, indefinição. Pode criar ou modificar célula. `app/ponto/portas/celula.py:705-725,749-753` |
| Reversão | Restaura DNA e determina trabalho pelos marcos do alvo. `app/ponto/portas/celula.py:1350,1366-1370` |
| Encerramento de vínculo | Vínculos futuros podem sobreviver ao desligamento. `app/colaboradores/services/vinculo.py:883-893` |
| Cartório e fechamento | Possuem escritas de ata e do previsto mensal. `app/ponto/services/cartorio.py:781`, `app/ponto/services/fechamento.py:1243,1343,1426` |

As duas portas de geração usam a função aritmética separada do leitor da célula. Alterar a leitura deixa essas escritas possíveis com as regras atuais. `app/escala/models.py:1242-1243,1399-1402`, `app/ponto/portas/celula.py:341-359,1465-1480`.

Isso demonstra a necessidade da fatia 3 para o nascimento. A possibilidade de uma etapa intermediária independente depois de resolvido o contrato monetário permanece [nao verificado].

## 5. Condição exata de abertura da fatia 2

Em substituição ao brief do construtor, ficam os seguintes portões.

**perguntas de lei: 0 para reconhecer o bloqueio atual.** A restrição de preservar entrega, passivo e julgamento da O66 consta do aval fornecido. A classificação monetária universal do fato posterior permanece [nao verificado]. `app/docs/BACKLOG.md:1513,1548`, anexo `x_2_aval.txt`, itens 2–4.

### DECISOES:

1. A DIA-DA-BATIDA-JUIZ-UNICO preci

[truncado em 20000 de 25010 caracteres]

## 20/12 17:11 · sessao d6a7191a7535 · - · - · origem=Ronald (tmux)

Grep produtivo fechado em 55 linhas de chamada fora de `motor_calculo_v2.py` e `calculador/alimentacao.py`. A tabela nominal foi encaminhada ao agente principal. A leitura de parte dos corpos ficou [nao verificado] por truncamento das saídas.

Os principais riscos adicionais são:

- `False` transforma batida posterior em anomalia grave de folga trabalhada. `app/chamados/detector_anomalias.py:153-165`.
- `False` projeta FD no plano de folgas. `None` caracteriza previsão indeterminada. `app/escala/views_plano_folgas.py:95-110`.
- Sem batida, `True` e `None` conservam a base de emissão de disputa. `False` a elimina. Com batida, a base subsiste independentemente do valor. `app/chamados/services/disputa_emissao.py:911-918`.
- Sem batida, `True` implica falta real, `False` improcedência e `None` ambiguidade. Com batida, o saldo E/S decide previamente. `app/escala/servico_jornada.py:532-557`.
- `None` pode alimentar diagnósticos de limbo e fase indefinida. `app/escala/regua_defesa.py:143,168`, `app/escala/services/previsto_cego.py:106-110`.
- A permuta já veta desligados antes de interpretar os três estados. `app/ponto/portas/celula.py:1032-1040`.

Quatro comandos utilizados, somente leitura. Nenhum teste executado ou arquivo alterado. [nao verificado]

## 20/12 17:10 · sessao 12207859f27d · MAPA-TRAVAS · leitura · origem=Code

RESUMO: achado | proximo: completar as cadeias de trava dos escritores de colaborador, vinculo e regeneracao | onde: app/ferias/services.py:646-650,888-894; app/colaboradores/services/estrutura.py:74-78

Há uma inversão demonstrável entre **PeriodoAquisitivo e AgendamentoFerias**. A existência de uma ordem global entre Colaborador, Vínculo, Posto e CelulaDia permanece [nao verificado]. A materialização de férias chega à aquisição dos donos depois de travar o período ou agendamento. (`app/ferias/services.py:575-594,646-650,888-894`; `app/ponto/services/ausencia.py:115-125,1626`).

## 1. Mapa dos escritores

Referências utilizadas nas tabelas, relativas à raiz da cópia.

| Referência | Arquivo |
|---|---|
| S | `app/ferias/services.py` |
| V | `app/ferias/views.py` |
| M | `app/ferias/models.py` |
| A | `app/ponto/services/ausencia.py` |
| C | `app/colaboradores/views.py` |
| E | `app/colaboradores/services/estrutura.py` |
| F | `app/colaboradores/services/feriado_do_posto.py` |
| K | `app/colaboradores/services/vinculo.py` |
| T | `app/chamados/services/trava_do_colaborador.py` |
| H | `app/chamados/services/fecho_runtime.py` |

A coluna de ordem inclui escritas de linhas existentes por UPDATE e DELETE. Onde a FK está identificada, seu modo e momento efetivos de aquisição permanecem [nao verificado].

### 1.1. Férias

Três sequências verificadas são utilizadas na tabela.

- **PA** — `PeriodoAquisitivo.select_for_update()` (S:499).
- **AG → PA** — `AgendamentoFerias.select_for_update()`, seguido de `PeriodoAquisitivo.select_for_update()` quando o status admite a operação (S:646-654).
- **Espelho** — grava AgendamentoFerias → lê Colaborador e Empresa → compara dias → chama `travar_entrega(empresa_id)` se necessário → `PerguntaDisputa.trava_na_ordem(colaborador_id)` se necessário → DELETE Ausencia → chama criação de Ausencia → chama invalidação de fechamento → eventual escrita de Pauta. As implementações finais das travas de Empresa, Colaborador, FechamentoMensal e ContadorPauta estão [nao verificado]. (M:444-449; A:115-125,1609-1662,1670-1693).

Quando o espelho já corresponde ao agendamento, existe retorno anterior à aquisição das travas dos donos (A:1623-1626).

| Porta | Entidades travadas na ordem real | Atomic | Relê cadastro sob trava? | Efeitos externos | Guarda | Origem |
|---|---|---|---|---|---|---|
| `agendar_ferias_porta` | PA → INSERT AG → Espelho → UPDATE PA; eventual novo PA e abono (S:300-316,588-594) | S:297,574 | Parcial, saldo sob PA | Espelho na transação; eventual Pauta (A:1670-1693) | Saldo, fracionamento e colisão (S:301,347-354,585-587) | Pessoa (S:277-281) |
| `executar_agendamento` | PA → INSERT AG → Espelho → UPDATE PA (S:575-594) | S:574 | Parcial | Espelho | Duplicata, saldo e colisão (S:576-587) | Pessoa (V:315,690) |
| View `agendar_ferias` | Chama escritor acima (V:289,315) | S:574 | Parcial | Espelho | S:576-587 | Pessoa (V:289) |
| View `agendar_lote` | Agendamentos por item (V:639,675,690) | S:574; atomic geral do lote [nao verificado] | Parcial | Espelho | S:576-587 | Pessoa (V:639) |
| `registrar_gozo_historico` | PA → INSERT AG → Espelho → UPDATE PA (S:527-558) | S:526 | Parcial, saldo e venda sob PA | Espelho | Datas, teto de venda, saldo (S:524-552) | Pessoa (S:512-519) |
| `garantir_periodo_aquisitivo` | Advisory por Colaborador → PAs em ordem de pk → INSERT PA ou PA → UPDATE PA (S:424-434,482-487). FK Colaborador (M:119-121) | S:423,483 | Parcial, defaults recebidos (S:425-426) | [nao verificado] | Advisory e sobreposição (S:471-487; M:193-206) | Serviço público (S:416) |
| View `criar_periodo_aquisitivo` | Cadeia [nao verificado] | V:169 | [nao verificado] | [nao verificado] | [nao verificado] | Pessoa (V:133) |
| `sincronizar_status_periodo` | PA → UPDATE PA (S:383-399) | S:382 | Parcial, faltas consultadas sob PA (M:144-150) | Nenhum explícito no corpo (S:382-402) | Juiz de status (S:385-399) | Cron/tela (M:152-158) |
| View `saldo_ferias` | Possível sincronização de PA (M:152-158); chamada específica [nao verificado] | S:382, quando chamada | Parcial | [nao verificado] | S:385-399 | Pessoa (V:108) |
| View `secao_ferias_colab` | Possível sincronização de PA (M:152-158); chamada específica [nao verificado] | S:382, quando chamada | Parcial | [nao verificado] | S:385-399 | Pessoa (V:852) |
| `aplicar_art130` | UPDATE PA opcional (S:405-412) | Sem atomic próprio (S:405-413) | Não, na chamada direta | Nenhum explícito (S:405-413) | Comparação de direito (S:409) | Serviço público (S:405) |
| `cancelar_agendamento_dp` | AG → PA → UPDATE PA → UPDATE AG → Espelho (S:669-674) | S:668 | Parcial | Espelho | Status terminal (S:669; M:305-308) | Pessoa (S:661) |
| View `cancelar_agendamento` | Cancelamento DP (V:349; S:668-674) | S:668 | Parcial | Espelho | Status terminal (S:669) | Pessoa (V:349) |
| `executar_cancelamento_admin` | AG → PA → UPDATE PA → rejeição de Ausencia → UPDATE AG → Espelho (S:696-706). UPDATE de Ausencia localizado (A:1763); cadeia completa [nao verificado] | S:691 | Parcial | Espelho | Status (S:695-696) | Pessoa (S:679) |
| View `cancelar_agendamento_admin` | Cancelamento administrativo acima (V:398) | S:691 | Parcial | Espelho | S:695-696 | Pessoa (V:372) |
| View `corrigir_concluida_admin` | Cancelamento administrativo permissivo (V:452) | S:691 | Parcial | Espelho | Permite concluído (S:695-696) | Pessoa (V:421) |
| View `cancelar_admin_massa` | Cancelamento administrativo por item (V:618) | S:691 | Parcial | Espelho | S:695-696 | Pessoa (V:575) |
| `corrigir_datas_agendamento` | AG → PA → apagar Ausencia → UPDATE AG → Espelho → UPDATE PA (S:724,742,746,748). Cadeia de apagar Ausencia [nao verificado] | S:723 | Parcial | Espelho | Status e saldo (S:724-731) | Pessoa (S:753-755) |
| View `editar_datas_admin` | AG → PA → correção de datas (V:537,542) | V:535; S:723 | Parcial | Espelho | S:724-731 | Pessoa (V:471) |
| `remarcar_agendamento` | AG → PA → apagar Ausencia → UPDATE AG → Espelho → UPDATE PA (S:724-748,762) | S:723 | Parcial | Espelho | Status, início e saldo (S:724-731) | Pessoa (S:758) |
| View `editar_agendamento` | Remarcação acima (V:744) | S:723 | Parcial | Espelho | S:724-731 | Pessoa (V:708) |
| `aprovar_solicitacao` | UPDATE Solicitação → PA escolhido pelo limite de concessão → INSERT AG → Espelho → UPDATE PA (S:773-806) | S:772,791 | Parcial, período e saldo relidos; solicitação recebida | Espelho | Saldo, `full_clean` (S:785-788,802) | Pessoa (S:765) |
| `rejeitar_solicitacao` | UPDATE Solicitação (S:818); FK Colaborador (M:510-512) | Sem atomic próprio (S:812-819) | Não na chamada direta (S:812-818) | [nao verificado] | Guarda de trava [nao verificado] | Pessoa (S:812) |
| View `avaliar_solicitacao` | Solicitação FOR UPDATE (V:802); sequência dos ramos [nao verificado] | V:801 | [nao verificado] | [nao verificado] | [nao verificado] | Pessoa (V:795) |
| `editar_periodo_aquisitivo` | Advisory por Colaborador → PAs por pk → PA alvo → UPDATE PA (S:482-487,859-872) | S:854 | Parcial, PA relido; admissão sem trava Colaborador comprovada (S:866-867) | Nenhum explícito (S:854-878) | Direito cobre consumidos e sobreposição (S:861-874) | Serviço público (S:846) |
| View `editar_periodo` | [nao verificado] (V:884) | [nao verificado] | [nao verificado] | [nao verificado] | [nao verificado] | Pessoa (V:884) |
| `excluir_periodo_aquisitivo` | PA → verificação de agendamentos ativos → apagar Ausencia e DELETE AG → DELETE PA (S:888-894; M:451-454) | S:887 | Parcial | Invalidação derivada [nao verificado] | PA sem agendamento ativo (S:889-891) | Serviço público (S:881) |
| View `excluir_periodo` | [nao verificado] (V:915) | [nao verificado] | [nao verificado] | [nao verificado] | [nao verificado] | Pessoa (V:915) |
| `pedir_confirmacao` | AG → PA → UPDATE AG, sem alteração dos campos que disparam espelho (S:904-907; M:442-449) | S:903 | Sim, estado de AG | Nenhum explícito (S:903-909) | Recusa cancelado (S:904) | Pessoa/DP (S:897-899) |
| View `agendamento_enviar` | [nao verificado] (V:938) | [nao verificado] | [nao verificado] | [nao verificado] | [nao verificado] | Pessoa (V:938) |
| `registrar_resposta_do_colab` | AG → PA → UPDATE AG, sem campos do espelho (S:922-929; M:442-449) | S:921 | Sim, estado de AG | Nenhum explícito (S:921-931) | Status e ação (S:919-922) | Pessoa (S:912-914) |
| View `agendamento_colab_responder` | [nao verificado] (V:983) | [nao verificado] | [nao verificado] | [nao verificado] | [nao verificado] | Pessoa (V:983) |
| `vender_dias_do_periodo` | PA → UPDATE PA (S:939-952) | S:938 | Sim, saldo do PA | Nenhum explícito (S:938-954) | Teto e saldo (S:940-949) | Pessoa (S:938-952) |
| View `vender_dias` | Venda acima (V:1036) | S:938 | Sim, saldo do PA | Nenhum explícito (S:938-954) | S:940-949 | Pessoa (V:1024) |
| `alinhar_status_por_data` | AG FOR UPDATE → UPDATE AG → Espelho, quando muda status (S:969-973) | S:968 | Parcial | Espelho | Cancelado terminal (S:971) | Cron (S:957-964) |
| `realinhar_concedidos` | PA → UPDATE PA → auditoria (S:192-206) | S:191 | Sim, PA e soma | Trilha dentro do atomic (S:202-206,460-468) | Soma maior que concedidos (S:194) | Serviço público (S:191-206) |
| `reverter_realinhamento` | PA → UPDATE PA → auditoria (S:229-238) | S:228 | Sim, PA e último ato | Trilha dentro do atomic (S:237-238) | Identidade e último ato (S:230-232) | Serviço público (S:228-238) |
| Admin `AfastamentoAdmin` | CRUD com FK Colaborador (M:510-512). Aquisição efetiva [nao verificado] | [nao verificado] | [nao verificado] | [nao verificado] | [nao verificado] | Pessoa (`app/ferias/admin.py:4-15`) |

### Comandos de férias

| Porta | Entidades travadas na ordem real | Atomic | Relê cadastro sob trava? | Efeitos externos | Guarda | Origem |
|---|---|---|---|---|---|---|
| `realinhar_concedidos_ferias --apply` | PA → UPDATE PA (S:192-206) | `app/ferias/management/commands/realinhar_concedidos_ferias.py:175` | Sim, PA | Arquivo de aplicação gravado e `fsync` antes do commit (mesmo arquivo:175-182) | S:194 | Pessoa, argumento `--por` (mesmo arquivo:96-106) |
| `realinhar_concedidos_ferias --reverter` | PAs em ordem de pk → PA reentrante por item (mesmo arquivo:123-133) | Mesmo arquivo:123 | Sim, PA | Auditoria (S:237-238) | S:230-232 | Pessoa |
| `listar_ferias_dp --simular` | Cancelamento administrativo → consultas dos demais PAs (`app/ferias/management/commands/listar_ferias_dp.py:98-111`) | Mesmo arquivo:98 | Parcial | [nao verificado] | Banco sombra e rollback (mesmo arquivo:52-53,109-111) | Pessoa; restrito à sombra |
| `alertar_ferias_vencendo` | PA → UPDATE PA, por período (`app/ferias/management/commands/alertar_ferias_vencendo.py:26-32`; S:383-399) | S:382 | Parcial, status anterior e Colaborador carregados antes (comando:22-32) | Push depois das portas (comando:48-85) | S:385-399 | Cron (comando:2) |
| `sincronizar_status_ferias` | Alinhamento de status descrito em S:957-973; corpo do comando [nao verificado] | S:968 | Parcial | Espelho | S:971 | Cron (S:957-959) |
| `pautas_de_ferias` | Consulta Pauta viva → `escrever` (`app/ferias/management/commands/pautas_de_ferias.py:145-170`). Trava Pauta/ContadorPauta [nao verificado] | [nao verificado] | [nao verificado] | Pauta com `--aplicar` (comando:161-170) | Duplicidade (comando:151-157) | [nao verificado] |
| `alertar_retornos` | Consulta e push DP (`app/ferias/management/commands/alertar_retornos.py:20-45`); escrita interna do push [nao verificado] | [nao verificado] | [nao verificado] | Push (comando:20-45) | [nao verificado] | [nao verificado] |

### 1.2. Cadastros de Empresa e Posto

O código lido utiliza `EscalaColaborador` para o vínculo consultado pelas regenerações (K:989-990). Sua equivalência integral à entidade denominada VinculoEscala no aval permanece [nao verificado].

| Porta | Entidades travadas na ordem real | Atomic | Relê cadastro sob trava? | Efeitos externos | Guarda | Origem |
|---|---|---|---|---|---|---|
| `form_empresa`, criação | INSERT Empresa (C:540-597; E:13-15) | Sem atomic próprio em E | Não, consulta de unicidade anterior (C:584) | [nao verificado] | CNPJ único (`app/colaboradores/models.py:43`) | Pessoa (C:540-597) |
| `form_empresa`, edição | UPDATE Empresa, save inteiro (C:543; E:18-22) | Sem atomic próprio em E | Não | [nao verificado] | Guarda de trava [nao verificado] | Pessoa (C:540-597) |
| `criar_empresa` | INSERT Empresa (E:13-15) | Sem atomic próprio | [nao verificado] | [nao verificado] | Unicidade do CNPJ (`app/colaboradores/models.py:43`) | Serviço público |
| `atualizar_empresa` | UPDATE Empresa, save inteiro (E:18-22) | Sem atomic próprio | Não (E:18-22) | [nao verificado] | Guarda de trava ausente no corpo (E:18-22) | Serviço público |
| `normalizar_cnpj_empresa` | UPDATE Empresa (E:25-28) | Atomic do comando abaixo | [nao verificado] | [nao verificado] | [nao verificado] | Serviço público |
| `form_posto`, criação | INSERT Posto (E:43-45). FKs Empresa, Praça, Município (C:899-915) | Sem atomic próprio em E | [nao verificado] | Nominatim/ViaCEP antes do serviço (C:858-872) | Validações do formulário (C:781-935) | Pessoa |
| `form_posto`, edição | UPDATE Posto → evento de mudança de município → consulta vínculos → regenerações (E:53-78; K:989-998). Travas internas das regenerações [nao verificado] | E:66 | Parcial, município anterior antes de UPDATE (E:74) | Nominatim/ViaCEP antes do atomic (C:858-872) | Recusa alteração de marca de feriado por essa porta (E:71-73) | Pessoa (C:781-935) |
| `criar_posto` | INSERT Posto (E:43-45), FKs acima | Sem atomic próprio | [nao verificado] | [nao verificado] | [nao verificado] | Serviço público |
| `atualizar_posto` | UPDATE Posto → regenerações condicionais (E:74-78; K:989-998) | E:66 | Parcial | Regenerações chamadas dentro do atomic (E:78) | E:71-73 | Serviço público |
| `toggle_posto` | UPDATE Posto (E:82-87) após contar Colaboradores ativos (C:951-953) | Sem atomic próprio em E | Não (C:947-960) | [nao verificado] | Validação de ativos antes da escrita (C:951-953) | Pessoa (C:943-961) |
| `gravar_posto_ativo` | UPDATE Posto (E:82-87) | Sem atomic próprio | Não (E:82-87) | [nao verificado] | Guarda de trava ausente no corpo (E:82-87) | Serviço público |
| `definir_municipio_posto` | UPDATE Posto → releitura Posto → regenerações condicionais (E:102-106; K:989-998) | E:98 | Parcial, município anterior antes do UPDATE | Regenerações dentro do atomic (E:106) | Comparação do município (E:102-106) | Serviço público |
| `aplicar_marca` | Três segmentos separados, detalhados abaixo (F:325-374) | F:325,347,365 | Parcial | Auditoria e chamadas de transição/regeneração dentro dos respectivos atomics (F:340-343,355-360,373-374) | Releitura Posto, revalidação marca e motivo (F:314-320,331-334,349,367) | Comando (`app/colaboradores/management/commands/marcar_feriado_do_posto.py:122`) |
| `reaplicar_marca` | Mesma sequência de `aplicar_marca` (F:377-379) | F:325,347,365 | Parcial | Mesmos efeitos (F:377-379) | Marca relida (F:327-330) | Serviço público |
| `previa_da_marca` | Simulação da alteração (F:390-428) | F:418-424 | Parcial | Rollback (F:418-424) | `HASNER_SOMBRA` (F:398-402) | Sombra; produção barrada por F:399-401 |
| Serviço de retomada do vínculo | UPDATE EscalaColaborador (K:930) → auditoria (K:932-934) → regenerações (K:943-952) | K:896 | Parcial, vínculo/cargo lidos antes da escrita (K:926-939) | Auditoria e regenerações no atomic (K:932-952) | Data de hoje e idempotência (K:924-926) | Chamado por F:373-374 |
| Serviço de regeneração por mudança de município | Consulta vínculos por `colaborador_id,pk` → `regenerar_celulas_vinculo` → `regenerar_futuras_do_cadastro` (K:989-998). Travas internas [nao verificado] | Chamadores E:66,98 | [nao verificado] | Regenerações durante o atomic do chamador | Vigência do vínculo (K:991) | Serviço público (K:962) |
| `form_praca` | INSERT/UPDATE Praça (C:613-642; E:31-40) | Sem atomic próprio em E | [nao verificado] | [nao verificado] | [nao verificado] | Pessoa |
| Comando `marcar_feriado_do_posto` | Chama `aplicar_marca` (`app/colaboradores/management/commands/marcar_feriado_do_posto.py:122`) | F:325,347,365 | Parcial | F:340-343,355-360,373-374 | F:349,367 | Cron/pessoa [nao verificado] |
| Comando `backfill_municipio_posto` | Chama `definir_municipio_posto` (`app/colaboradores/management/commands/backfill_municipio_posto.py:93`) | E:98 | Parcial | E:106 | E:102-106 | Cron/pessoa [nao verificado] |
| Comando `normalizar_identificadores` | UPDATE Empresa via `normalizar_cnpj_empresa` (comando:112; E:25-28); demais escritas [nao verificado] | `app/colaboradores/management/commands/normalizar_identificadores.py:106` | [nao verificado] | [nao verificado] | [nao verificado] | Cron/pessoa [nao verificado] |
| Comando `sincronizar_feriado_admin` | Porta localizada (`app/colaboradores/management/commands/sincronizar_feriado_admin.py:50`), cadeia [nao verificado] | [nao verificado] | [nao verificado] | [nao verificado] | [nao verificado] | [nao verificado] |
| `EmpresaAdmin` | Classe localizada (`app/colaboradores/admin.py:8`), permissões e escritas [nao verificado] | [nao verificado] | [nao verificado] | [nao verificado] | [nao verificado] | Pessoa |
| `PostoAdmin` | Declarado `SoLeitura` (`app/colaboradores/admin.py:33`) | — | — | — | Classe `SoLeitura` | Pessoa |

#### Ordem interna da marca de feriado

| Segmento | Ordem observada |
|---|---|
| Alteração da marca | Posto `FOR NO KEY UPDATE` (F:326) → releitura/plano (F:331-334) → UPDATE `opera_em_feriado` (E:90-96) → auditoria (F:340-343) |
| Tratamento de cada chamado | Posto `FOR NO KEY UPDATE` (F:348) → releitura de marca, candidato e dono (F:349-353) → `transicionar_com_pauta` (F:355) → `nota.anexar_ocorrencia` (F:356-360). Transição e escrita de pautas dentro de atomic (H:164-172); travas finais [nao verificado] |
| Tratamento de cada vínculo | Posto `FOR NO KEY UPDATE` (F:366) → releitura de marca e vínculo (F:367-370) → UPDATE EscalaColaborador (K:930) → auditoria (K:932-934) → regenerações (K:943-952) |

A trava de Posto protege a marca relida. A releitura dos chamados, vínculos e cargos ocorre sob Posto, sem prova de que as linhas de Colaborador e vínculo já estejam travadas nesse momento (F:349-353,367-370; K:926-939).

### 1.3. Colaboradores, signals e admin

| Porta | Entidades travadas na ordem real | Atomic | Relê cadastro sob trava? | Efeitos externos | Guarda | Origem |
|---|---|---|---|---|---|---|
| `passe_livre` | Colaborador via `gravar` (C:164-184). Trava interna [nao verificado] | [nao verificado] | Não na view | Auditoria depois da gravação (C:191-210) | Motivo obrigatório (C:171-180) | Pessoa (C:152-161) |
| `vincular_folga` | Vínculo via `trocar_calendario_de_folga` → histórico → foto de folgas (C:232-253). Travas internas [nao verificado] | [nao verificado] | Não na view | Histórico e foto depois do serviço (C:247-253) | Permissão `editar_escalas` (C:228-231) | Pessoa |
| `vincular_posto` | Escritor `salvar_inteiro` de Colaborador → HistoricoVinculo (C:377-379). Trava interna e FK Posto [nao verificado] | C:376 | Não na view (C:350-376) | Histórico dentro do atomic (C:378-379) | Permissão `editar_postos` (C:344-347) | Pessoa |
| `ColaboradorAdmin` | Declarado `SoLeitura` (`app/colaboradores/admin.py:48,65-71`) | — | — | — | Classe `SoLeitura` | Pessoa |
| `DeviceColaboradorAdmin` | Edição de Device com FK Colaborador/Posto (`app/colaboradores/admin.py:75-97`). Aquisição efetiva dos pais [nao verificado] | [nao verificado] | [nao verificado] | Signal candidato (`app/colaboradores/signals.py:105-106`) | [nao verificado] | Pessoa |

### Portas localizadas cuja cadeia de escrita ficou pendente

Estas linhas completam o inventário **localizado** de candidatos. Sua condição de escritor de entidade-alvo, quando ainda não demonstrada, está [nao verificado].

| Porta | Entidades e ordem | Atomic | Relê cadastro? | Efeitos externos | Guarda | Origem |
|---|---|---|---|---|---|---|
| `vincular_escala` (C:428) | [nao verificado] | [nao verificado] | [nao verificado] | [nao verificado] |

[truncado em 20000 de 40045 caracteres]

## 20/12 17:10 · sessao 8b1f29003ca7 · - · - · origem=Ronald (tmux)

**Item 3 — proteção das entregas ainda insuficiente para abrir a fatia.**

| Saída | Guarda existente | Resultado |
|---|---|---|
| Tela do espelho | `folha_manda` aplica os totais da folha ou lavratura, quando disponíveis. | Proteção parcial. A autoridade do período recebe previsto e intervalo vivos, e devolve dias e resultado apurados. `app/ponto/services/espelho.py:1211-1218,1295-1328,1369-1394`; `app/relatorios/cartao_pela_celula.py:353-396`. |
| PDF reemitido | Mesma autoridade da tela, com `periodo_exato=True`. | Herda a leitura dinâmica dos dias e a soma de previsto. Os totais mensais podem ser sobrescritos pela folha. `app/relatorios/pdf_espelho.py:239-259,289-323`; `app/ponto/services/espelho.py:1337-1345`. |
| TXT reemitido | Porta de exportação, classificação e recálculo em modo somente leitura. | Nova montagem a partir dos fechamentos lidos. Igualdade dos resultados [nao verificado]. `app/folha/views.py:155-162,177-210,254-260,282-303`. |
| TXT original | Download de `ExportacaoDominio.conteudo`. | Cópia fiel do registro gravado. `app/folha/views.py:590-605`. |

A autoridade existente da entrega é `competencia_entregue`, pela tripla empresa, mês e ano do TXT vigente. Sua extensão `competencia_fechada_para_celula` contempla também o holerite publicado. `app/folha/export.py:668-740`.

Qualquer proteção por dia deve consultar a competência pela ponta final de `janela_atual(data, empresa)`, que incorpora o corte da empresa. A data civil isolada é insuficiente. `app/ponto/janelas.py:22-45,66-75`.

Não foi demonstrada guarda de leitura integral comum às três saídas. A guarda atualmente existente em `competencia_fechada` protege escrita pelo estado aprovado/exportado. `app/ponto/janelas.py:87-104`.

**Saldo [nao verificado]** — corpo de `_ler_folha`, porta `abrir_a_porta` e comportamento integral do fechamento em `somente_leitura`, além da igualdade concreta dos documentos referentes aos 660 minutos entregues. Três comandos de shell utilizados. Nenhum arquivo alterado.

## 20/12 17:10 · sessao 1dbbcce27a35 · - · - · origem=Ronald (tmux)

**Nenhuma das três opções satisfaz integralmente o contrato.** O zero na fonte numérica já entra no julgamento monetário do motor, inclusive quando `eh_dia_trabalho` conserva `True`. `app/ponto/motor_calculo_v2.py:1425,1612-1675`.

| Consumidor | True | False | None |
|---|---|---|---|
| `minutos_previstos_do_dia`, `intervalo_declarado_do_dia` | Calculam pelos marcos | Zero | Zero |
| Motor, partição de períodos | Comum | FT, exceto intermitente | Comum |
| Motor, banco semanal | Conta dia previsto | Exclui | Exclui |
| Calculador, `_dia_de_trabalho` | True | False | True |
| Regra auxiliar `folga_trabalhada_do_dia` | Sem FT | FT | Consulta folga semanal |

Fontes respectivamente `app/escala/utils.py:2373-2392,2421-2456`, `app/ponto/motor_calculo_v2.py:2729-2778,3743-3749`, `app/ponto/calculador/alimentacao.py:503-516`, `app/ponto/calculador/regras.py:494-503`.

Com batida e período trabalhado, `False` pode criar FT, HE100 de feriado ou horas comuns conforme escala certa, feriado e ciclo. Sem minutos, inexiste valor de FT. `app/ponto/calculador/regras.py:370-376,398-455,494-503,795-796`.

**Contraexemplo para manter True ou devolver None.** Célula posterior True, previsto hoje positivo, feriado, período com minutos trabalhados, empresa na janela de HE e autorização ausente. O zero novo aciona o bloqueio de jornada sem previsto mesmo sem `_por_folga`, zera trabalhado, HE, intra e noturno e transfere os minutos para pendência. A resposta positiva atualmente impede esse bloqueio. `app/ponto/motor_calculo_v2.py:1612-1629,1637-1675,2732-2745`.

O sítio dependente da DIA-DA-BATIDA-JUIZ-UNICO é `app/ponto/motor_calculo_v2.py:2729-2745`, associado ao bloqueio em `1594-1675`. O banco semanal também requer conservação de comportamento, pois exclui `False` e `None` dos dias previstos. `app/ponto/motor_calculo_v2.py:3743-3749`.

Para falta sem batida, a soma de minutos pela fonte numérica passa a zero, mas a conservação da contagem e do veredito está [nao verificado]. `app/ponto/motor_calculo_v2.py:1451-1468`.

Três consultas de shell realizadas, exclusivamente de leitura. Execução dos casos, rubricas concretas em produção e chamadores efetivos da regra auxiliar `folga_trabalhada_do_dia` permanecem [nao verificado].

## 20/12 17:09 · sessao 889982483a77 · FURO-APURADO-FALSE-EM-VEZ-DE-NONE · leitura · origem=Code

RESUMO: achado | proximo: construir após o pouso da ABONO-LE-O-CATALOGO | onde: app/ponto/services/dia_pago.py:378

## A — ENTRADA

| Pergunta | Resposta |
|---|---|
| Já faz? | **Não.** O código registra expressamente a dívida e continua gravando `False` para o dia em voo. `app/ponto/services/fechamento.py:481-485`, `app/ponto/services/dia_pago.py:378`. |
| Quanto afeta? | 328 linhas, 296 colaboradores, segundo a medição de 19/12 declarada no anexo `x_1_backlog.txt:1`. |
| Cabe na origem com validação ou aviso? | A cura cabe na origem, mediante correção do contrato de lavratura. Validação cadastral não resolve esse estado incorreto. `CLAUDE.md:175-179,233-238`. |

**Entrada aprovada pelo critério de dimensão.** Os 296 colaboradores superam o corte de dez estabelecido em `CLAUDE.md:233-238`.

### As 328 linhas se corrigem na lavra seguinte?

Por desenho, sim, quando o dia passa a ser afirmado encerrado e o colaborador volta ao universo do recálculo. A lavratura substitui atomicamente as linhas anteriores da competência. `app/ponto/services/fechamento.py:481-485`, `app/ponto/services/dia_pago.py:391-396`.

A resposta da lavra seguinte depende do encerramento efetivo do turno. Um turno ainda vivo ou sem encerramento afirmável pode continuar sem resposta. `app/ponto/turnos.py:2074-2091`.

Os anexos não individualizam as 328 linhas por data, encerramento, competência ou corrida seguinte. Portanto:

- Quantas já foram corrigidas — [nao verificado].
- Quantas permanecem em competência aberta — [nao verificado].
- Quantas chegaram a uma competência entregue — [nao verificado].
- Dinheiro incorreto efetivamente exportado — [nao verificado].

A sonda de divergência compara os valores conhecidos com a pertinência à lista dos afirmáveis. Um `False` indevido em dia fora dessa lista passa nessa comparação. `logs/REGISTRO-LIMPO/nove_sombra/r.md:796-809`, fornecido em x_2.

A dependência da ABONO-LE-O-CATALOGO está declarada em x_1 e sua construção consta em `app/docs/BACKLOG.md:2326`. Seu pouso efetivo está [nao verificado].

## B — MAPA DO FLUXO

| Etapa | Autoridade ou operação | Local |
|---|---|---|
| 1 | Motor produz `resultado.datas_falta`. | `app/ponto/services/fechamento.py:1467-1475` |
| 2 | `_furos_encerrados` filtra essa lista usando a juíza do encerramento. | `app/ponto/services/fechamento.py:447-502` |
| 3 | Fechamento entrega os furos afirmáveis à lavratura. | `app/ponto/services/fechamento.py:1441-1476` |
| 4 | `lavrar` transforma pertinência à lista em booleano. | `app/ponto/services/dia_pago.py:160-185,378` |
| 5 | Substituição atômica das linhas. | `app/ponto/services/dia_pago.py:391-396` |
| 6 | Vigia O140 procura linhas diárias com `NULL`. | `app/ponto/services/dia_pago.py:656-679` |
| 7 | Porta de exportação publica o contador estrutural. | `app/folha/porta_export.py:485-505,726-728` |

O ponto de perda da informação está entre as etapas 2 e 4. A lista filtrada reúne somente os furos afirmáveis e já perdeu a distinção entre dia limpo e dia ainda inap urável. `app/ponto/services/fechamento.py:481-502`, `app/ponto/services/dia_pago.py:378`.

### Autoridade única para a cura

`ponto.turnos.dia_encerrado` é a autoridade. Seu resultado depende do encerramento pelo fato e pelo instante previsto, incluindo turnos vivos que atravessam a meia-noite. `app/ponto/turnos.py:2001-2046,2074-2091`.

Já existe a operação em lote **`dias_encerrados`**, que devolve o mapa por data, carrega a janela de turnos e vínculos e aplica o mesmo predicado. `app/ponto/turnos.py:2094-2143`.

A candidata de construção é colher esse mapa para a janela inteira do colaborador, no mesmo instante da apuração, combinar com `resultado.datas_falta` na origem e entregar a resposta diária pronta ao escritor. Isso aproveita as autoridades existentes e elimina a consulta individual atualmente empregada no filtro. `app/ponto/services/fechamento.py:487-502`, `app/ponto/turnos.py:2094-2143`.

## C — LEITORES

Lista fechada dos consumidores explícitos encontrados na busca do campo no código de produção.

| Leitor | Resposta atual | Efeito da cura |
|---|---|---|
| `lavratura_sem_furo` — `app/ponto/services/dia_pago.py:656-679` | Qualquer linha diária nula denuncia competência sem apuração. | **Muda.** Deve reconhecer o `None` legítimo lavrado. |
| `_medir_dia_pago` — `app/folha/porta_export.py:485-505` | Acrescenta o colaborador à lista de lavraturas sem furo apurado. | A troca isolada para `None` produziria falso alarme. |
| Publicação da medida — `app/folha/porta_export.py:726-728,746,813` | Expõe e carimba o contador estrutural. | Recebe a classificação corrigida do vigia. |
| Selo — `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:152` | Apresenta o contador esperado zero. | Recebe a mesma classificação corrigida. |
| Backfill — `app/ponto/services/dia_pago.py:739-748` | Seleciona todos os `NULL` existentes para apuração. | Precisa reconhecer os nulos legítimos para preservar seu significado. |
| Inventário do backfill — `app/ponto/management/commands/apurar_furo_da_exportada.py:58-70` | Conta linhas nulas por versão e colaboradores. | Precisa distinguir nulo legítimo de candidato ao backfill histórico. |

### Exportação, prontidão e tela

**A porta de exportação dispararia um alarme falso com a alteração isolada do escritor.** Ela pressupõe que `NULL` em competência não exportada represente lavratura anterior à O140. `app/folha/porta_export.py:486-495`.

Esse contador é estrutural e está fora de `falhas`. Portanto, seu aumento isolado não constitui veto ao TXT por esse caminho. `app/folha/porta_export.py:726-728,795-813`.

Nenhum outro leitor explícito do campo foi encontrado decidindo prontidão, tela ou rubrica pelo `False`. Consumidores indiretos ou dinâmicos [nao verificado].

As listas `datas_furo_apurado` do espelho possuem origem própria no resultado do motor. `app/ponto/services/espelho.py:384`, `app/ponto/services/dia_decidido.py:351`, `app/relatorios/pdf_espelho.py:295`.

## D — ESCRITORES

| Escritor | Contrato | Efeito da obra |
|---|---|---|
| Lavratura normal | `app/ponto/services/dia_pago.py:160-185,378,391-396` | Passar a receber respostas por dia. |
| Retrato da exportada | `app/ponto/services/dia_pago.py:491-570` | Preservar a porta histórica dos três campos de grade. |
| Backfill O140 | `app/ponto/services/dia_pago.py:682-774` | Preservar a restrição às linhas históricas elegíveis e existentes. |
| Modelo e migração | `app/ponto/models.py:374-376`, `app/ponto/migrations/0073_diapago_furo_apurado.py:21` | A coluna já comporta os três estados. |

A lavratura normal tem dois chamadores declarados. Um foi localizado em `app/ponto/services/fechamento.py:1441-1476`. O segundo é referido em `app/ponto/services/fechamento.py:684-696`; sua localização exata está [nao verificado].

A saída `coletar_furos` possui consumidor próprio no comando histórico de backfill. Seu contrato de lista filtrada deve ser preservado. `app/ponto/services/fechamento.py:684-696`, `app/ponto/management/commands/apurar_furo_da_exportada.py:109-116`.

## E — LEIS HERDADAS

| Lei ou corte | Consequência nesta obra |
|---|---|
| L-073 — `app/docs/LEIS.md:102` | O teto é o encerramento pelo fato ou instante. |
| L-099 — `app/docs/LEIS.md:124` | O erro estrutural deve ser corrigido na estrutura. |
| L-092 — `app/docs/LEIS.md:127` | Gravado da exportada intocável. Diferença encaminhada ao DP. |
| L-110 — `app/docs/LEIS.md:138` | O gabarito é a regra sobre cadastro e batidas. |
| L-111 — `app/docs/LEIS.md:139` | Derivação órfã deve ser removida no ato da cura. |
| L-117 — `app/docs/LEIS.md:140` | Lei nova depende de corte literal. |
| L-121 — `app/docs/LEIS.md:144` | Reconstrução pela porta das não exportadas, com DIFF anterior e reversão, quando aplicável à cura. |
| L-123 — `app/docs/LEIS.md:146` | Nomear padrão existente e curar a classe. |
| L-124 — `app/docs/LEIS.md:147` | Horizonte para frente e preservação da fotografia histórica. |
| L-114 — `app/docs/LEIS.md:159` | Certificação pela bateria de cenários baseada na regra. |

O corte **CHAMADO-X-JUIZ-CORRIGIDO** estabelece a autoridade única do encerramento do turno e revoga o teto pela simples data civil. `app/docs/CORTES.md:55,62,465`.

Precedentes relevantes do backlog:

- ABONO-LE-O-CATALOGO em construção. `app/docs/BACKLOG.md:2326`.
- Caso histórico da competência 09, com dias fora do universo e preservação da lavratura. `app/docs/BACKLOG.md:3327`.
- Item específico desta obra, fornecido em `x_1_backlog.txt:1`. Linha correspondente no backlog da cópia [nao verificado].

Regras de obra:

- MÃO ÚNICA e RED primeiro. `CLAUDE.md:159-173`.
- Validação e aviso na origem quando o problema é de cadastro. `CLAUDE.md:175-179`.
- Paradas e perguntas de lei. `CLAUDE.md:189-203`.
- Entrada de OBRA. `CLAUDE.md:233-238`.

O `CLAUDE.md` encontrado está na raiz da cópia. `app/docs/CLAUDE.md` [nao verificado].

## F — CONTRATO DE ENTRADA

| Elemento | Contrato proposto | Lastro |
|---|---|---|
| Fonte do furo | `resultado.datas_falta` | `app/ponto/models.py:358-366` |
| Fonte do encerramento | `ponto.turnos.dias_encerrados`, pela autoridade existente | `app/ponto/turnos.py:2094-2143` |
| Instante | O mesmo `agora` da apuração | `app/ponto/services/fechamento.py:487-502` |
| Unidade | Colaborador, data do turno, competência e versão | `app/ponto/models.py:390-393`, `app/ponto/turnos.py:2127-2143` |
| Universo | Linhas diárias que a lavratura efetivamente produz | `app/ponto/services/dia_pago.py:191-210,320-324,372-379` |
| Exclusões | Linha de ajuste, ausência de linha e portas históricas de exportadas | `app/ponto/services/dia_pago.py:380-390,682-774` |

### Resposta por dia

| Estado | Valor |
|---|---|
| Encerrado e presente nos furos do motor | `True` |
| Encerrado e ausente dos furos do motor | `False` |
| Encerramento ainda não afirmado pela juíza | `None` |
| Chamador sem apuração de furo | `None` |
| Ajuste sem data | `None` |

Contrato derivado de `app/ponto/models.py:368-376`, `app/ponto/services/fechamento.py:481-485`, `app/ponto/services/dia_pago.py:378-390`.

A exclusão explícita dos isentos já pertence à origem e deve ser preservada. `app/ponto/services/fechamento.py:447-502`.

### Lastro do desconhecido

Os dois motivos de `None` precisam ser distinguíveis pelo leitor. Minha candidata técnica é gravar, no `detalhe` existente da linha, um marcador explícito de encerramento não afirmado, somente quando a informação vier da apuração corrente. `app/ponto/models.py:383-386`, `app/ponto/services/dia_pago.py:378`.

O vigia passa a identificar `NULL` sem esse lastro, incluindo as linhas legadas sem marcador. Assim, sua resposta continua baseada na lavra, inclusive quando todos os dias de uma lavra forem legitimamente nulos. `app/ponto/services/dia_pago.py:656-679`, `app/docs/GLOSSARIO.md:34`.

Consultar novamente a juíza na leitura introduziria a diferença entre o instante da lavratura e o instante do vigia. `app/ponto/turnos.py:2074-2091`, `app/ponto/services/dia_pago.py:378`.

## G — MATRIZ DE CASOS

Cada linha é uma asserção candidata da bateria. O vermelho de hoje está classificado por inspeção do código. Execução dos testes [nao verificado]. [nao verificado]

| RED | Cadastro e batidas | Resposta da regra | Vermelho hoje? |
|---|---|---|---|
| R01 | Diurno previsto, durante o turno, sem batidas | `None` | Sim, nasce `False`. `dia_pago.py:378`, `turnos.py:2074-2091` |
| R02 | Diurno previsto, entrada registrada, ainda aguardando saída | `None` | Sim. `fechamento.py:481-502`, `dia_pago.py:378` |
| R03 | Diurno com par registrado antes do instante previsto de encerramento | `None` enquanto a juíza calar | Sim. `turnos.py:2074-2091`, `dia_pago.py:378` |
| R04 | Noturno 19h–7h, na manhã seguinte às 6h, sem encerramento | `None` | Sim. `turnos.py:2001-2046`, `dia_pago.py:378` |
| R05 | Dia passado com turno ainda vivo | `None` | Sim. `turnos.py:2074-2091`, `dia_pago.py:378` |
| R06 | Dia encerrado, furo presente em `datas_falta` | `True` | Controle verde. `fechamento.py:487-502`, `dia_pago.py:378` | [nao verificado]
| R07 | Dia encerrado, par completo e sem furo pelo motor | `False` | Controle verde. `dia_pago.py:378` | [nao verificado]
| R08 | R01 seguido de encerramento sem par | Transição `None → True` | Vermelho na primeira lavra. `fechamento.py:481-485`, `dia_pago.py:378,391-396` |
| R09 | R02 seguido de encerramento com par completo | Transição `None → False` | Vermelho na primeira lavra. `fechamento.py:481-485`, `dia_pago.py:378,391-396` |
| R10 | Isento de ponto, excluído pela origem | Sem furo afirmado pela exclusão existente | Controle. `fechamento.py:447-502` |
| R11 | Dia sem previsto, havendo linha diária e juíza sem afirmar encerramento | `None` no contrato diário | Sim, se a linha existir. `turnos.py:2034-2037`, `dia_pago.py:378`. Existência da linha [nao verificado]. |
| R12 | Chamador sem apuração, linha diária nula legada | `None` com denúncia O140 | Controle verde. `dia_pago.py:178,679` | [nao verificado]
| R13 | Nova lavra com `None` legítimo, inclusive todos os dias nulos | Vigia sem denúncia O140 | Sim após a troca isolada do escritor. `dia_pago.py:679`, `porta_export.py:491-495` |
| R14 | Linha de ajuste da competência | `None`, fora do vigia diário | Controle verde. `dia_pago.py:380-390,679` | [nao verificado]
| R15 | Exportada com dinheiro e lavratura existentes | Fotografia preservada | Controle obrigatório. `app/docs/LEIS.md:127`, `porta_export.py:457-490` |

Nos caminhos abreviados da matriz, `dia_pago.py` e `fechamento.py` pertencem a `app/ponto/services/`, `turnos.py` a `app/ponto/` e `porta_export.py` a `app/folha/`.

Acrescentar ao certificado o controle de independência entre furo geométrico e falta decidida por ausência cadastrada. Os dois fatos têm autoridades e campos diferentes. `app/ponto/models.py:358-366`.

## H — PADRÃO NOMEADO

**Tagged union / sum type (TIPO-SOMA)** — `app/docs/GLOSSARIO.md:34`.

É o padrão principal. A apuração positiva, a apuração negativa e o desconhecido são estados distintos.

**Single Writer Principle** — `app/docs/GLOSSARIO.md:12`.

A origem transmite a resposta da autoridade existente e o escritor a lavra no ato já estabelecido. `app/ponto/turnos.py:2094-2143`, `app/ponto/services/dia_pago.py:372-396`.

## I — ARQUIVOS E MUTANTES

### ARQUIVOS a tocar

Menor lista candidata, preservando os contratos dos consumidores identificados.

| Arquivo | Alteração |
|---|---|
| `app/ponto/services/fechamento.py:447-502,684-696,1441-1476` | Colher encerramento em lote, montar respostas diárias e alimentar ambos os chamadores. |
| `app/ponto/services/dia_pago.py:160-185,378,656-679,739-748` | Lavrar o estado diário, distinguir a origem do `None` no vigia e proteger o backfill. |
| `app/ponto/models.py:368-386` | Atualizar o contrato documentado dos três estados e do lastro utilizado. |
| `app/folha/porta_export.py:486-495` | Corrigir a premissa documentada sobre a nulidade. |
| `app/ponto/management/commands/apurar_furo_da_exportada.py:58-70` | Ajustar o universo de candidatos ao backfill histórico. |
| `app/ponto/tests/test_inventario_ausencia.py:143` | Bateria da regra e das transições da lavratura. |
| `app/folha/tests/test_porta_do_export.py:165` | Controles de legado, `None` legítimo e exportação. |

A coluna existente já aceita `None`. A candidata dispensa migração de esquema. `app/ponto/models.py:374-376`.

### Sete mutantes

| Mutante | Deve morrer em |
|---|---|
| M1 — Trocar `None` legítimo por `False`. `dia_pago.py:378` | R01–R05 |
| M2 — Entregar a lista crua do motor e afirmar furo antes do encerramento. `fechamento.py:487-502` | R01, R04 |
| M3 — Encerrar usando data anterior a hoje. `app/docs/CORTES.md:55,62` | R04, R05 |
| M4 — Tratar uma lista apurada vazia como ausência de pergunta. `dia_pago.py:178` | R07 |
| M5 — Denunciar todo `NULL`, inclusive o legítimo. `dia_pago.py:679` | R13 |
| M6 — Calar todo `NULL`, inclusive o legado sem lastro. `dia_pago.py:679` | R12 |
| M7 — Incluir `None` legítimo na atualização histórica do backfill. `dia_pago.py:739-763` | R13, R15 |

Certificar também que a carga do encerramento ocorre por janela e mantém a paridade com a juíza individual. `app/ponto/turnos.py:2094-2143`.

## J — DINHEIRO

### Competência aberta

A correção isolada do estado de furo não altera rubricas nem somatórios. O campo representa a geometria do dia, enquanto a falta decidida reside nos campos monetários próprios. `app/ponto/models.py:358-376`, `app/ponto/services/dia_pago.py:174-185`.

A próxima lavra normal pode substituir o estado pelo resultado afirmável, usando a porta atômica existente. `app/ponto/services/dia_pago.py:391-396`.

Para o pouso, comprovar o DIFF monetário e a reconstrução pela porta comum das competências abertas abrangidas, conforme o contrato aplicável de `app/docs/LEIS.md:144` e `app/docs/PLANO-PADROES.md:29-31`.

### Competência entregue

**Gravado da exportada intocável.** L-092, `app/docs/LEIS.md:127`.

A exceção histórica O140 possui autorização e porta próprias, para apuração aditiva em linhas existentes. `app/ponto/services/dia_pago.py:682-774`. Esta obra não autoriza novas escritas sobre o passado exportado.

A porta de exportação já preserva a fotografia e restringe o retrato aos campos de grade previstos. `app/folha/porta_export.py:427-435,457-484`.

O efeito monetário efetivo das 328 linhas é [nao verificado]. A medição fornecida não contém valores exportados nem DIFF financeiro dessas linhas.

## K — PERGUNTAS DE LEI

**0.**

| Candidata examinada | Resolução |
|---|---|
| Qual autoridade diz encerrado? | Respondida por L-073 e pelo corte. `app/docs/LEIS.md:102`, `app/docs/CORTES.md:55,62,465`. |
| Como representar desconhecido? | Respondida pelo contrato de três estados e pelo TIPO-SOMA. `app/ponto/models.py:368-376`, `app/docs/GLOSSARIO.md:34`. |
| Como preservar a exportada? | Respondida por L-092. `app/docs/LEIS.md:127`. |
| Como distinguir os dois motivos de `None`? | Decisão técnica de representação do lastro e leitura do estado existente. `CLAUDE.md:195-203`. |

A política de exportação permanece a já estabelecida, com o vigia estrutural fora de `falhas`. `app/folha/porta_export.py:726-728`.

## L — BRIEF DO CONSTRUTOR

**PAPEL: construir**

OBRA FURO-APURADO-FALSE-EM-VEZ-DE-NONE. Curar o contrato diário na origem, depois do pouso da ABONO-LE-O-CATALOGO. `x_1_backlog.txt:1`, `app/ponto/services/fechamento.py:481-485`.

**ARQUIVOS:**

- `app/ponto/services/fechamento.py:447-502,684-696,1441-1476`
- `app/ponto/services/dia_pago.py:160-185,378,656-679,739-748`
- `app/ponto/models.py:368-386`
- `app/folha/porta_export.py:486-495`
- `app/ponto/management/commands/apurar_furo_da_exportada.py:58-70`
- `app/ponto/tests/test_inventario_ausencia.py:143`
- `app/folha/tests/test_porta_do_export.py:165`

**leitores:**

`lavratura_sem_furo`, porta de exportação, selo do contador e inventário/backfill O140. `app/ponto/services/dia_pago.py:679,739-748`, `app/folha/porta_export.py:491-495,728,813`, `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:152`, `app/ponto/management/commands/apurar_furo_da_exportada.py:58-70`.

**escritores:**

Lavratura normal, retrato histórico e backfill O140. `app/ponto/services/dia_pago.py:378,491-570,761-763`.

**perguntas de lei: 0**

`app/docs/LEIS.md:102,127`, `app/docs/GLOSSARIO.md:34`.

**DECISOES:**

1. Empregar TIPO-SOMA e Single Writer Principle. `app/docs/GLOSSARIO.md:12,34`.
2. Colher encerramento pela janela inteira, usando `dias_encerrados` e o mesmo instante da apuração. `app/ponto/turnos.py:2094-2143`.
3. Compor a resposta diária na origem e alimentar a lavratura. `app/ponto/services/fechamento.py:481-502`, `app/ponto/services/dia_pago.py:378`.
4. Registrar o lastro do `None` legítimo no ato existente. Candidata técnica baseada em `app/ponto/models.py:383-386`.
5. Preservar o alarme de ausência de apuração histórica e o contrato de `coletar_furos`. `app/ponto/services/dia_pago.py:656-679`, `app/ponto/services/fechamento.py:684-696`.
6. 

[truncado em 20000 de 21011 caracteres]

## 20/12 17:09 · sessao 1d31fcd38d1f · PAR-NAO-ADJACENTE · leitura · origem=Code

RESUMO: achado | proximo: construir volta 5 pela LEI-PAR-ANINHADO, apos conferencia de sobreposicao | onde: app/escala/utils.py:480

# PAR-NAO-ADJACENTE — dossiê da volta 5

## A. ENTRADA

**Já faz?** Parcialmente. O juiz reconhece pares declarados com pontas não adjacentes, mas `_papeis_do_turno` exige `_iz == _i + 1` para transcrevê-los. A divergência pertence à ESTRUTURA. `app/ponto/turnos.py:791`, `app/escala/utils.py:480`, `app/docs/LEIS.md:124`.

**Quanto afeta?**

| Competência | Universo | Colabs | Dias | Exportada errada | Fonte |
|---|---:|---:|---:|---|---|
| 08/2026 | 779 | 13 | 14 | Não medido | x_2, d2.out:3 |
| 09/2026 | 737 | 3 | 4 | Não medido | x_2, d2.out:7 |
| 10/2026 | 698 | 3 | 4 | Não | x_2, d2.out:12 |
| 11/2026 | 654 | 3 | 3 | Não | x_2, d2.out:18 |
| 12/2026 | 603 | 0 | 0 | Não | x_2, d2.out:24 |

Total de 25 dias e 22 ocorrências colaborador-competência. Quantidade de colaboradores distintos entre competências e minutos afetados na frota [nao verificado]. `x_2, d2.out:3,7,12,18,24`.

**Decisão de entrada — obra.** Agosto ultrapassa o limite de dez colaboradores. Outubro, novembro e dezembro, considerados individualmente, cabem no critério de saída simples. A classificação consolidada como obra já consta da peneira. `CLAUDE.md:233`, `app/docs/CORTES.md:744`, `app/docs/BACKLOG.md:1372`.

**Cabe na origem?** Sim, mediante correção da transcrição da geometria existente. Validação de cadastro ou aviso são insuficientes para recuperar o par que o juiz já reconheceu. `app/escala/utils.py:450`, `app/ponto/turnos.py:781`.

## B. MAPA DO FLUXO

| Etapa | Autoridade |
|---|---|
| Ler ata, DNA e batidas | `app/ponto/turnos.py:1562` |
| Extrair pares marcados, com prioridade ao declarado | `app/ponto/turnos.py:781` |
| Distinguir intervalo e pausa abaixo do piso | `app/ponto/turnos.py:485`, `:532` |
| Transcrever papéis sobre os índices das batidas | **`app/escala/utils.py:450`** |
| Assentar bordas, pares e soltas nos marcos | `app/escala/utils.py:524` |
| Produzir células e órfãs | `app/escala/utils.py:617` |
| Montar ata em memória e reparear | `app/escala/utils.py:2042`, `:2053` |
| Obter realizado da autoridade | `app/escala/utils.py:2207` |
| Formar e lavrar ata | `app/ponto/services/cartorio.py:770`, `:2206` |

O circuito fecha pela leitura da ata produzida. Portanto, uma mudança de lâmpada pode alterar o papel entregue na próxima leitura e, consequentemente, o turno utilizado no cálculo. `app/escala/utils.py:2018`, `app/ponto/turnos.py:1562`.

## C. LEITORES

### C.1. Lista fechada dos chamadores diretos do alinhamento encontrados

| Leitor | Recebe a mudança diretamente? |
|---|---|
| `_match_marcos`, único chamador de `_papeis_do_turno` | Sim. `app/escala/utils.py:628` |
| Builder por turno, alinhamento definitivo | Sim, recebe `turno=`. `app/escala/utils.py:1853` |
| Builder por turno, pré-passagem | Não, usa `derivar=False`. `app/escala/utils.py:1802` |
| Builder single | Não, usa `derivar=False`. `app/escala/utils.py:818` |
| `marco_ocupado_pela_batida` | Não diretamente. `app/escala/utils.py:440` |
| Zona 5 do motor | Não diretamente. `app/ponto/motor_calculo_v2.py:3353` |
| Detector de anomalias | Não, usa `derivar=False`. `app/chamados/detector_anomalias.py:200` |

`cumpriu_a_volta_do_intervalo` consulta `marco_ocupado_pela_batida`, portanto herda o caminho sem turno explícito. `app/escala/regua_defesa.py:487`.

### C.2. Qual leitor da ata muda de resposta?

**`papel_por_minuto_da_ata`**. A lâmpada interna reconhecida entrega papel de pausa. A batida interna sem marco pode entregar `X`. No caso do anexo, a cura troca quais instantes são as pontas reconhecidas da pausa. `app/ponto/turnos.py:1562`, `:1639`, `app/docs/BACKLOG.md:1372`.

Leitores subsequentes identificados:

- `periodos_do_dia`, autoridade que interpreta a ata. `app/ponto/juiz_batida.py:240`, `app/ponto/turnos.py:1565`.
- Pareador alimentado pela ata. `app/ponto/turnos.py:1905`.
- Motor. `app/ponto/motor_calculo_v2.py:548`.
- Fechamento. `app/ponto/services/fechamento.py:404`.

### C.3. Leitores identificados do realizado

| Arquivo | Linha |
|---|---:|
| `app/escala/services/leitor_celula.py` | 552 |
| `app/escala/folgas.py` | 758 |
| `app/ponto/services/cartorio.py` | 782 |
| `app/ponto/services/espelho.py` | 929 |
| `app/ponto/supra_juiz.py` | 249 |
| `app/colaboradores/services/calendario.py` | 484 |
| `app/folha/causas.py` | 108, 174, 195 |
| `app/folha/validacao_pdf.py` | 48 |
| `app/ponto/status_dia.py` | 190 |
| `app/folha/porta_export.py` | 560 |
| `app/ponto/services/bordas_realizado.py` | 87 |
| `app/escala/orfa_classe.py` | 52 |
| `app/ponto/services/dia_pago.py` | 423 |

A varredura de referências alcançou esses sítios. Fechamento transitivo de todos os consumidores de ata e de realizado [nao verificado].

## D. ESCRITORES

| Sítio | Efeito |
|---|---|
| `app/escala/utils.py:2042` | Ata provisória em memória para realimentar o juiz |
| `app/escala/utils.py:2219` | Número realizado no resultado do builder |
| `app/ponto/services/cartorio.py:770` | Formação da ata |
| `app/ponto/services/cartorio.py:2206` | Encaminhamento da ata para lavratura |
| `app/ponto/portas/celula.py:1646` | Porta canônica `lavrar_veredito` |
| `app/ponto/portas/celula.py:1698`, `:1725` | Atribuições à ata pela porta |

O modelo declara `lavrar_veredito(ata=)` como escritor único. Foi localizada outra atribuição em `app/ponto/portas/celula.py:1850`, cuja natureza não foi conferida. Exclusividade efetiva dos escritores [nao verificado]. `app/escala/models.py:1936`.

## E. LEIS HERDADAS

| Lei | Consequência para a volta 5 |
|---|---|
| LEI-PAR-ANINHADO | Externa declarada prevalece, interna absorvida, contador `aninhado_absorvido` e trilha. Outros intervalos em conflito conservam HEAD. `app/docs/PROMPTS.md:2003` |
| L-007 | Escritor único e trilha. `app/docs/LEIS.md:65` |
| L-032 | Intervalo cadastrado e reconhecimento da pausa. `app/docs/LEIS.md:82` |
| L-084 | Guarda das duas pontas superiores a três horas. `app/docs/LEIS.md:118` |
| L-085 | Jornada pertence ao dia de início. `app/docs/LEIS.md:119` |
| L-087 | Papel vem da ata e do DNA, instante vem da batida. `app/docs/LEIS.md:121` |
| L-099 | Coerência determinística, idempotência e classificação por dono. `app/docs/LEIS.md:124` |
| L-092 | Gravado de exportada protegido. `app/docs/LEIS.md:127` |
| L-110 | Casos respondidos pela regra, RED primeiro. `app/docs/LEIS.md:138` |
| L-123 | Padrão nomeado obrigatório. `app/docs/LEIS.md:146` |
| L-124 | Horizonte, fotografia do passado e backfill. `app/docs/LEIS.md:147` |

Cortes aplicáveis:

- ESPELHO-ONLINE-0312-1810 — recomposição operacional e lista das diferenças ao DP. `app/docs/CORTES.md:726`.
- LACO-MEDE-IMPACTO-1712-1530 — alcance medido antes da decisão do laço. `app/docs/CORTES.md:744`.
- Registro da obra e rejeição expressa da volta 4. `app/docs/BACKLOG.md:1372`.
- Origem, testemunha, juiz existente, RED, escritor único e escopo literal. `CLAUDE.md:11`, `:12`, `:17`, `:20`, `:24`, `:28`, `:38`.

## F. CONTRATO DE ENTRADA

- **Fonte:** turno fechado e pares reconhecidos pelo juiz, com identificação da pausa declarada. `app/ponto/turnos.py:781`, `app/escala/utils.py:450`.
- **Unidade:** ocorrência de batida identificada pelo instante completo em `locs`. A saída é uma lista `(k, papel)` na ordem cronológica das batidas. `app/escala/utils.py:460-487`.
- **Universo:** turno transcrevível, com entrada e saída presentes, todas as suas batidas localizáveis e disponíveis. `app/escala/utils.py:458-466`.
- **Exclusões:** turno aberto, ausência de borda, batida ausente ou consumida. Permanecem os caminhos de alinhamento existentes. `app/escala/utils.py:456`, `:661`.
- **Bordas:** entrada e saída são exclusivas dos papéis `ent` e `sai`. `app/escala/utils.py:471`, `:480`, `:486`.
- **Identidade de pausa:** número crescente para cada par aceito, em ordem cronológica. `app/escala/utils.py:482-483`, `:552`.
- **Precisão:** instante completo na transcrição, minuto local na leitura da ata. Ambiguidade de duas batidas no mesmo minuto continua sujeita às guardas do leitor. `app/escala/utils.py:464`, `app/ponto/turnos.py:1614`, `:1749`.

A absorção exige distinguir efetivamente a externa declarada. `_pares_marcados` dispõe dos carimbos `_intra_declarado`, enquanto as duas consultas atualmente entregam tuplas de instantes. `app/ponto/turnos.py:521`, `:548`, `:791`.

## G. MATRIZ DE CASOS

Resultados estáticos esperados. Execução efetiva dos REDs neste hash [nao verificado].

| Caso | Cadastro e batidas | Resposta pela regra | Vermelho hoje? | Fonte |
|---|---|---|---|---|
| R1 | 08/12/13/17, E08 S12 E12:20 E13 S17 | Par 12–13 inteiro, 12:20 solta | Sim | `app/escala/utils.py:480`, x_4 |
| R2 | Noturno, bordas 14:51–02:50, pausa declarada 20–22, duas soltas internas | Par 20–22, 599 min | Sim, papéis | `app/escala/utils.py:480`, x_4 |
| R3 | Mesmo noturno, pausa declarada 21:01–22, soltas 20 e 21:02 | Par 21:01–22, 660 min, órfãs 20 e 21:02 | Sim | `app/docs/BACKLOG.md:1372`, x_4 |
| R4 | Duas pausas cadastradas, 10–11 e 14–15, uma solta dentro de cada | Pares 0 e 1, quatro pontas assentadas | Sim | `app/escala/utils.py:480`, x_4 |
| R5 | Três pausas, 10–11, 13–14, 16–17, soltas internas | Pares 0, 1 e 2 | Sim | `app/escala/utils.py:480`, x_4 |
| R6 | 08/12/13/17, externa declarada 12–13, interna 12:10–12:30 | Só externa, absorvido=1, trilha | Sim | `app/docs/PROMPTS.md:2003` |
| R7 | Externa declarada 20–22, interna de oito segundos | Externa preservada, absorvido=1, trilha | Sim | `app/docs/PROMPTS.md:2003`, x_4 |
| R8 | Intervalos cruzados 12–12:30 e 12:10–13 | Resposta adjacente do HEAD | Controle | `app/docs/PROMPTS.md:2003`, `app/escala/utils.py:480` |
| R9 | Pausa 10–11, pausa curta separada 14–14:02 | Ambas conservam seu papel | Controle | `app/escala/utils.py:468`, x_4 |
| R10 | Par curto cruzando intervalo reconhecido | Intervalo prevalece na transcrição, caso isolado com mock | Sim, segundo x_4 | `app/ponto/turnos.py:485`, `:781`, x_4 |
| R11 | Par adjacente regular | Mesmos papéis e lâmpadas | Controle | `app/escala/utils.py:480` |
| R12 | `locs` fora de ordem e timestamps repetidos | Ordem de `_bats`, primeiro índice de `locs` conforme contrato atual | Controle | `app/escala/utils.py:460-464`, x_4 |
| R13 | Par cuja segunda ponta coincide com a última batida | Última batida exclusivamente `sai` | Controle | `app/escala/utils.py:480`, `:486` |
| R14 | Turno aberto, batida ausente ou consumida | `None` | Controle | `app/escala/utils.py:458-466` |
| R15 | R3, reler a ata curada e montar novamente | Mesmo par, mesmas lâmpadas, mesmas órfãs e 660 min | Provar em integração | `app/escala/utils.py:2042`, `:2207` |

R4 e R5 precisam também verificar o alinhador, pois a numeração dos pares determina o casamento com as pausas do cadastro. `app/escala/utils.py:550-585`.

## H. PADRÃO NOMEADO

**`padrao=fonte unica`**, alias estabelecido de Single Source of Truth. A transcrição deve conservar a resposta do juiz e a ata resultante deve realimentar a mesma autoridade. `app/docs/GLOSSARIO.md:11`, `app/docs/PLANO-PADROES.md:49`, `app/docs/LEIS.md:146`.

## I. ARQUIVOS, REAPROVEITAMENTO E MUTANTES

### Aproveita-se do x_4

- Casamento não adjacente de pares independentes, conservação das bordas e numeração crescente.
- Retorno ordenado pela posição em `_bats`, preservando o índice `k` original.
- Casos com uma, duas e três pausas, noturno, timestamps repetidos, desordem de `locs` e ponta final.
- Distinção entre testes com pareador real e testes com consultas simuladas. [nao verificado]

Fonte dos quatro itens: x_4, hunks de `app/escala/utils.py:451` e `app/escala/tests/test_juiz_do_par_ata_casa_pelo_turno.py:47`.

### O que a lei derruba

- O teste que conserva o intervalo interno adjacente e veta a externa declarada. `x_4, app/escala/tests/test_juiz_do_par_ata_casa_pelo_turno.py:166`, `app/docs/PROMPTS.md:2003`.
- O controle de aninhamento que mantém ambas as pausas soltas quando realmente existe externa declarada. `x_4, app/escala/tests/test_juiz_do_par_ata_casa_pelo_turno.py:266`, `app/docs/PROMPTS.md:2003`.
- A aplicação da guarda de conflitos antes de distinguir o caso legal de absorção. `x_4, app/escala/utils.py:452`, `app/docs/PROMPTS.md:2003`.

**A alteração da catraca do x_4 ficou superada.** Hoje existe `CONTAGENS_REGISTRADAS` e teste que aceita deslocamento de linhas. O ajuste de `LINHAS_REGISTRADAS` do patch antigo perdeu sua finalidade. `app/core/tests/test_medida_turno_do_par.py:249`, `:562`, `app/docs/BACKLOG.md:2555`.

### Menor lista de arquivos

| Arquivo | Finalidade |
|---|---|
| `app/escala/utils.py` | Correção de `_papeis_do_turno`, linha 450 |
| `app/escala/tests/test_juiz_do_par_ata_casa_pelo_turno.py` | REDs e controles na família existente, linha 114 |

**Ponto obrigatório de integração:** `app/ponto/turnos.py::_pares_marcados`, linha 781. Se a absorção permanecer apenas na transcrição, o realizado ainda pode receber os dois intervalos e descontá-los cumulativamente. A execução de R6 com o pareador real deve determinar a alteração necessária nesse arquivo para cumprir integralmente a lei. `app/ponto/turnos.py:739-742`.

Sítio existente adequado para emitir a trilha e o contador [nao verificado].

### Conferência de sobreposição com INTERVALO-PRE-ASSINALADO-CONTRATO

| Função a conferir | Local |
|---|---|
| `_papeis_do_turno` — alteração principal desta obra | `app/escala/utils.py:450` |
| `_alinhar_por_papel` — contrato consumido | `app/escala/utils.py:524` |
| `_match_marcos` — entrada da transcrição | `app/escala/utils.py:617` |
| `montar_grade_prevista_periodo_por_turno` — ata e realizado | `app/escala/utils.py:1409`, `:1853`, `:2042`, `:2219` |
| `_pares_marcados`, `intervalos_do_turno`, `realizado_dos_turnos` — efeitos da absorção | `app/ponto/turnos.py:781`, `:485`, `:690` |

O corte da INTERVALO estabelece a autoridade `periodos_do_dia` e a leitura do cadastro pelo juiz existente. A lista de funções efetivamente modificadas na cópia externa [nao verificado]. `app/docs/CORTES.md:794`.

### Oito mutantes

| Mutante | Caso que deve matar |
|---|---|
| Restaurar a exigência de adjacência | R1 |
| Escolher a solta mais próxima em lugar da ponta declarada | R3 |
| Fixar o número de par em 0 ou 1 | R5 |
| Permitir que o interno vete a externa declarada | R6 |
| Absorver intervalo cruzado como se fosse aninhado | R8 |
| Apagar pausa curta independente | R9 |
| Ordenar a saída por `k` em vez da cronologia | R12 |
| Admitir segunda ponta na última batida | R13 |

Mutantes propostos a partir de `app/escala/utils.py:460-487`, `app/docs/PROMPTS.md:2003` e x_4. Resultado de execução [nao verificado].

## J. DINHEIRO

Há três efeitos distintos a conferir.

**1. Transcrição de um turno já julgado.** O cálculo de `realizado_dos_turnos` usa as bordas e os intervalos do próprio turno. A correção isolada de `_papeis_do_turno` preserva essa aritmética. Para o caso de 21:01–22, são 719 − 59 = 660 minutos. Com pausa de 20–22, são 719 − 120 = 599 minutos. `app/ponto/turnos.py:723-752`, x_4.

**2. Remontagem da ata.** A ata entra novamente no pareador antes do cálculo do realizado. Por essa rota existe possibilidade concreta de mudança de minuto, e o caso histórico registra diferença de 61 minutos. `app/escala/utils.py:2042`, `:2053`, `:2207`, `app/docs/BACKLOG.md:1372`.

**3. Aninhamento acima do piso.** Para R6, se o juiz entregar simultaneamente 12–13 e 12:10–12:30, o somatório atual desconta 80 minutos de 540, produzindo 460. A regra da externa única corresponde a 480 minutos. É necessário provar a absorção também nessa passagem antes de declarar a propriedade de conservação dos minutos. `app/ponto/turnos.py:739-742`, `app/docs/PROMPTS.md:2003`.

| Estado da competência | Tratamento |
|---|---|
| Aberta | Rejulgar pela porta existente, conferir diferenças de ata e minutos e encaminhar alterações ao DP. `app/docs/CORTES.md:726` |
| Entregue/exportada | Preservar gravado, registrar divergência para o DP conforme a lei. `app/docs/LEIS.md:127` |

A comp09 de col211 consta no relato histórico como já gravada com 660 minutos. `app/docs/RELATO-ARQUIVO.md:47282`. Quantidade atual de minutos ou valores financeiros incorretos exportados [nao verificado], conforme x_2.

## K. PERGUNTAS DE LEI

**0.**

A precedência da externa declarada, absorção, contador, trilha e tratamento dos intervalos em conflito estão respondidos pela LEI-PAR-ANINHADO. A rota técnica da absorção e emissão da trilha deve ser definida pela autoridade e pelo escritor existentes. `app/docs/PROMPTS.md:2003`, `app/docs/LEIS.md:65`, `CLAUDE.md:200-204`.

## L. BRIEF DO CONSTRUTOR

**PAPEL: construir**

Obra PAR-NAO-ADJACENTE, volta 5, MÃO ÚNICA. Rebase sobre a árvore posterior ao pouso da INTERVALO-PRE-ASSINALADO-CONTRATO, conferindo as funções indicadas em I. `app/docs/BACKLOG.md:1372`, `app/docs/CORTES.md:794`.

**ARQUIVOS:**

- `app/escala/utils.py:450`
- `app/escala/tests/test_juiz_do_par_ata_casa_pelo_turno.py:114`
- `app/ponto/turnos.py:781` — incluir se necessário à absorção demonstrada pelo RED integrado R6.

**leitores:** `_match_marcos`, builder por turno, cartório, `papel_por_minuto_da_ata`, retorno ao pareador e leitores do realizado descritos em C. `app/escala/utils.py:628`, `:1853`, `:2042`, `app/ponto/turnos.py:1562`.

**escritores:** ata pela porta `lavrar_veredito`; realizado pelo builder consultando a autoridade. `app/ponto/portas/celula.py:1646`, `app/escala/utils.py:2219`.

**perguntas de lei: 0**

**DECISOES:**

1. Transportar as duas pontas do par reconhecido através das batidas soltas. `app/escala/utils.py:450`.
2. Preservar a externa declarada quando houver pausa inteiramente aninhada. Emitir `aninhado_absorvido` e trilha. `app/docs/PROMPTS.md:2003`.
3. Conservar a resposta adjacente nos demais conflitos entre intervalos. `app/docs/PROMPTS.md:2003`.
4. Conservar ordem cronológica, índices, bordas, guardas de transcrição, L-084 e cluster-guard. `app/escala/utils.py:460`, `:480`, `:602`, `:631`.
5. Conferir R6 na autoridade do realizado, incluindo a possível dupla subtração. `app/ponto/turnos.py:739`.
6. Preservar o gravado exportado e respeitar o horizonte. `app/docs/LEIS.md:127`, `:147`.
7. `padrao=fonte unica`. `app/docs/GLOSSARIO.md:11`.

**TESTES:** [nao verificado]

- Matriz R1–R15, RED primeiro, controles e oito mutantes de I.
- Selo integrado de relavratura e convergência, com pareador real.
- Conferência de minutos do caso noturno e do aninhamento acima do piso.
- Contagem da catraca AST vigente e suíte inteira. [nao verificado]

Fundamento: `CLAUDE.md:20`, `app/docs/LEIS.md:138`, `app/core/tests/test_medida_turno_do_par.py:562`.

---

**Limites da leitura:** conferência do hash Git indisponível na cópia sem metadados Git [nao verificado]. Permanecem pendentes o censo transitivo integral de leitores, a identificação exata da porta da trilha, o número de aninhados na frota, a execução dos REDs e a comparação com a cópia externa da INTERVALO [nao verificado]. Nenhum arquivo foi construído, editado ou apagado.

## 20/12 17:08 · sessao 0aaec650107b · MAPA-TRAVAS · leitura · origem=Code

RESUMO: achado | proximo: consolidar a ordem Vínculo × Empresa × Colaborador com as demais partes do mapa | onde: app/colaboradores/services/vinculo.py:896-950 e app/ponto/portas/celula.py:267-280

## 1. Mapa das portas

Leitura parcial realizada no limite de oito comandos. O conteúdo dos signals e algumas etapas das cascatas ficaram pendentes. [nao verificado]

Para leitura da tabela:

- **V** = `EscalaColaborador`, o vínculo de escala (`app/escala/models.py:1007-1010`).
- **C** = Colaborador, **E** = Empresa, **P** = Posto, **CD** = CelulaDia.
- **R** = DisputaSupervisao → ChamadoColaborador → PerguntaDisputa, quando presentes no universo solicitado (`app/chamados/models.py:3308-3340`).
- **FK** indica referência ao pai sujeita à trava de integridade referencial. O momento exato da aquisição depende das constraints efetivas do banco. [nao verificado]
- **NV** = [nao verificado].

### A. Feriado, vínculo e estrutura

| Porta | Entidades travadas na ordem real identificada | Atomic | Relê cadastro sob trava? | Efeitos | Guarda | Cron ou pessoa |
|---|---|---|---|---|---|---|
| `aplicar_marca` | ① P `select_for_update(no_key=True)` e UPDATE da marca. ② P → transição do chamado. ③ P → V UPDATE → E → C, quando há cobrança viva na regeneração → CD INSERT/UPDATE. Futuras também travadas por `(colaborador_id,data)`. `app/colaboradores/services/feriado_do_posto.py:326,337,348,355,366,371`; `app/colaboradores/services/estrutura.py:94`; `app/colaboradores/services/vinculo.py:930,943,949`; `app/folha/export.py:612`; `app/chamados/models.py:3304`; `app/ponto/portas/celula.py:278-280,345-357`; `app/ponto/services/cadastro_futuro.py:32`. | Três segmentos, com um atomic por chamado e por vínculo. `feriado_do_posto.py:325,347,365` | **Parcial.** Relê P e candidatos, inclusive vínculo, cargo e dono do dia, sob P. O plano inicial limita os candidatos dos segmentos seguintes. `feriado_do_posto.py:224-225,254-259,332,346-371` | Trilha da marca, transição, nota e propagação dentro dos respectivos segmentos. Regeneração com pedido mensal durável no ramo de cobrança. `feriado_do_posto.py:340-360`; `app/ponto/portas/celula.py:407-422` | Autor, motivo, município, marca ainda vigente, pertencimento ao posto e feriado. Trava de C condicional na regeneração. `feriado_do_posto.py:275-285,315-320,349-370`; `app/ponto/portas/celula.py:271-280` | Ato humano. `app/colaboradores/management/commands/marcar_feriado_do_posto.py:3-6,121-124` |
| `reaplicar_marca` | Mesma sequência da propagação acima, P → V → E → C → CD no ramo com cobrança. `feriado_do_posto.py:327-332,365-379`; `app/colaboradores/services/vinculo.py:930-950`; `app/ponto/portas/celula.py:267-280,345-357` | Segmentos de `aplicar_marca`. `feriado_do_posto.py:325,365` | **Parcial.** A própria marca desejada vem do posto relido. `feriado_do_posto.py:327-330,366-371` | Regeneração e trilha do vínculo. `app/colaboradores/services/vinculo.py:931-952` | Marca declarada e vínculo divergente. `feriado_do_posto.py:329-330,369-370` | Serviço público. Chamador em produção NV. |
| `previa_da_marca` | Mesmas travas da porta real, acumuladas sob atomic externo. `feriado_do_posto.py:418-424` | `feriado_do_posto.py:418` | Parcial, conforme `aplicar_marca`. `feriado_do_posto.py:419-421` | Executa porta real e desfaz a transação. Efeitos externos internos às dependências NV. `feriado_do_posto.py:422-426` | Exige `HASNER_SOMBRA=True`. `feriado_do_posto.py:399-403` | Prévia humana, fora de produção por guarda explícita. |
| Comando `marcar_feriado_do_posto` | Delega a `aplicar_marca` ou `previa_da_marca`. `app/colaboradores/management/commands/marcar_feriado_do_posto.py:121-124` | Conforme serviço chamado | Parcial, conforme serviço chamado | Conforme serviço chamado | `--apply`, escolha explícita OPERA/FECHA, autor e motivo. `marcar_feriado_do_posto.py:27-39,71-75,118-124` | Pessoa |
| Comando `sincronizar_feriado_admin` | V UPDATE em cada `marcar_trabalha_em_feriado` → E → C condicional à cobrança → CD. Futuras com trava CD. Nenhuma trava explícita de P no trecho executável do comando. `app/colaboradores/management/commands/sincronizar_feriado_admin.py:45-73`; `app/colaboradores/services/vinculo.py:896,930-950`; `app/ponto/portas/celula.py:267-280,345-357`; `app/ponto/services/cadastro_futuro.py:32` | Por vínculo, `vinculo.py:896`; regeneração, `celula.py:267`; futuras, `cadastro_futuro.py:52` | **Não.** Lista, cargo, marca, template e valor desejado são decididos antes da chamada escritora. `sincronizar_feriado_admin.py:45-73`; `vinculo.py:924-930` | Trilha e regeneração no atomic do vínculo. Pedido mensal durável no ramo de cobrança. `vinculo.py:931-952`; `celula.py:407-422` | Predicado administrativo e exclusão do universo da marca, ambos na leitura inicial. `sincronizar_feriado_admin.py:54-65` | Comando sob ordem, `app/config/crons.py:1519`. Agendamento efetivo NV. |
| `criar_empresa` | E INSERT. `app/colaboradores/services/estrutura.py:13-15` | Sem atomic explícito local | Não | Criação direta | Nenhuma local identificada. `estrutura.py:13-15` | Cadastro, chamador NV |
| `atualizar_empresa` | E UPDATE por `save()` completo. `estrutura.py:18-22` | Sem atomic explícito local | Não | Gravação direta | Nenhuma local identificada. `estrutura.py:18-22` | Cadastro, chamador NV |
| `normalizar_cnpj_empresa` | E UPDATE por PK. `estrutura.py:25-28` | Herda do chamador | Não | Gravação direta | Filtro por PK. `estrutura.py:28` | Comando de normalização. `app/colaboradores/management/commands/normalizar_identificadores.py:110-112` |
| `criar_posto` | P INSERT; FK E (`app/colaboradores/models.py:221`). `estrutura.py:43-45`. Signal de P identificado, ordem adicional NV. | Sem atomic explícito local | Não | Signal existente. `app/colaboradores/signals.py:49-51` | Nenhuma local identificada | Cadastro, chamador NV |
| `atualizar_posto` | P UPDATE → regeneração de vínculos do posto, E → C quando há cobrança viva → CD. Futuras com trava CD. `estrutura.py:74-78,59-63`; `vinculo.py:989-998`; `celula.py:267-280,345-357`; `cadastro_futuro.py:32`. Possíveis travas adicionais do signal de P NV. | `estrutura.py:66` | **Parcial.** Lê município anterior antes do UPDATE, lê vínculos depois. `estrutura.py:74-78`; `vinculo.py:989-998` | Regeneração durante a transação, com `recalculo=False`. Demais efeitos NV. `vinculo.py:992-998` | Recusa alteração de marca por esta porta, restringe `update_fields`. `estrutura.py:68-77` | Tela do posto. `estrutura.py:68` |
| `definir_municipio_posto` | P UPDATE → E → C condicional → CD, pelo evento do município. `estrutura.py:98-106,59-63`; `vinculo.py:989-998`; `celula.py:267-280,345-357`; `cadastro_futuro.py:32` | `estrutura.py:98` | **Parcial.** Município anterior antes do UPDATE, P depois do UPDATE. `estrutura.py:102-106` | Regeneração dentro do atomic. `estrutura.py:106`; `vinculo.py:992-998` | Teste de município alterado. `estrutura.py:59` | Backfill. `estrutura.py:100` | [nao verificado]
| `gravar_posto_ativo` | P UPDATE. `estrutura.py:82-86`. Signal de P, efeitos adicionais NV. | Sem atomic explícito local | Não. Conferência de colaboradores ativos atribuída ao chamador. `estrutura.py:83` | Grava `ativo`. `estrutura.py:86` | Restrição aos campos gravados. `estrutura.py:86` | Pessoa, chamador NV |
| `marcar_opera_em_feriado` | P UPDATE. `estrutura.py:90-95` | Herda o atomic de `aplicar_marca`. `feriado_do_posto.py:325-337` | Sim, no caminho da marca. `feriado_do_posto.py:326,337` | Gravação da marca dentro do segmento | Depende da guarda do serviço chamador. `estrutura.py:91-94` | Pessoa |
| Comando `backfill_municipio_posto` | P → regeneração, pela porta `definir_municipio_posto`. `app/colaboradores/management/commands/backfill_municipio_posto.py:90-93`; `estrutura.py:98-106` | Por posto, no serviço | **Não para a decisão do município.** Praça, cidade, UF e ausência de FK são lidas antes. `backfill_municipio_posto.py:48-68` | Trilha do backfill depois da chamada escritora. `backfill_municipio_posto.py:93-100` | `--apply`, posto inicialmente sem município. `backfill_municipio_posto.py:58-68,87-89` | Pessoa |
| Serviço `trocar_escala_porta` | Chama executor que fecha vigências e depois faz UPDATE/INSERT de V. INSERT referencia C e P. `app/colaboradores/services/troca_pelo_chat.py:67-75`; `vinculo.py:244-249,271-287,313,317-329`; `app/escala/models.py:1008-1009`. Posteriormente regenera CD. `vinculo.py:358-366`. Travas completas iniciais e dos signals NV. | Executor, `vinculo.py:226`; regenerações com atomic próprio, `celula.py:267`; `cadastro_futuro.py:52` | **Parcial/NV.** O juiz roda antes do executor, que recebe seu veredito. `troca_pelo_chat.py:72-75`; `vinculo.py:209-218` | Regeneração posterior à escrita, efeitos adicionais NV. `vinculo.py:339-366` | Juiz de vínculo e ramo `no_op`. `troca_pelo_chat.py:72-74` | Pessoa pelo chat |
| Comando `corrigir_escala_retroativa` | UPDATE V ou INSERT V com FK C/P → regeneração com E → C condicional → CD → pós-vínculo → futuras CD. `app/colaboradores/management/commands/corrigir_escala_retroativa.py:194-212,231-245`; `vinculo.py:1005-1009,1018`; `celula.py:267-280,345-357`; `cadastro_futuro.py:32`. Travas dos signals NV. | Comando sem atomic abrangente nos trechos lidos. Serviços de regeneração têm atomic próprio | **Não para os valores passados à escrita.** `corrigir_escala_retroativa.py:63-68,172-192` | Auditoria, regeneração e reconciliação em chamadas sucessivas. `corrigir_escala_retroativa.py:198-219,231-245` | Validação de âncora e vigência, proteção de lavra com exceção motivada. `corrigir_escala_retroativa.py:81-86,185-189,233`; `vinculo.py:1004,1014` | Pessoa, `--apply`. `corrigir_escala_retroativa.py:158-162` |
| Comando `fechar_vinculo_de_desligado` | V UPDATE. Signals de vigência podem alcançar regeneração de CD. `app/colaboradores/management/commands/fechar_vinculo_de_desligado.py:56-61`; `vinculo.py:870-873`; `app/escala/signals.py:34-35,71-81`. Ordem completa dos signals NV. | `vinculo.py:870` | **Não.** Situação e data de demissão vêm da seleção inicial. `fechar_vinculo_de_desligado.py:35-57` | Trilha no atomic, sinais de regeneração. `vinculo.py:855-859,873-879` | Validação da vigência. `vinculo.py:863` | Comando de backfill, `fechar_vinculo_de_desligado.py:52-61` |
| Comando `efetivar_desligamentos_agendados` | C → R → UPDATE C → User → fechamento dos V ativos → encerramento dos atendimentos → eventual Pauta. `app/colaboradores/services/desligamento.py:158-184,230-254`; `app/chamados/models.py:3304,3315,3331,3338`; `vinculo.py:883-893`. Linha da escrita final de V em `fechar_vigencia` NV. | `desligamento.py:156` | **Sim para a intenção, data, situação e universo de atendimento.** `desligamento.py:159-184` | Trilha dentro do atomic e push ao DP em `on_commit(robust=True)`. `desligamento.py:260-269` | `donos_relidos_sob_a_trava`, conferência do universo antes/depois das travas, até três tentativas. `desligamento.py:154-188` | Cron 06:06, `app/config/crons.py:481` |

### B. Pós-vínculo, chamados e pauta

| Porta | Entidades travadas na ordem real identificada | Atomic | Relê cadastro sob trava? | Efeitos | Guarda | Cron ou pessoa |
|---|---|---|---|---|---|---|
| `fechar_adesao_com_batida` | Transição de chamado → eventual ContadorPauta DP → advisory de âncora → Pauta. Travas iniciais internas ao fechamento NV. `app/colaboradores/services/pos_vinculo.py:36-51`; `app/chamados/models.py:695-710`; `app/chamados/services/fecho_runtime.py:164-172,130-141,92`; `app/pautas/services.py:375` | `fecho_runtime.py:164`, `app/chamados/models.py:705` | **Parcial/NV.** Testa existência de batida antes da transição. `pos_vinculo.py:36-48` | Pauta dentro do atomic da transição, nota depois do retorno. `fecho_runtime.py:164-172`; `pos_vinculo.py:48-51` | Resultado verdadeiro do reconciliador para registrar fechamento. `pos_vinculo.py:48-51` | Sistema, pós-vínculo e caminho de batida declarado em `pos_vinculo.py:28-30`. Chamador efetivo da batida NV. |
| `reconciliar_apos_vinculo` | Cartório por dia → FuroDiario (FK C nas criações) → fechamento de adesão. Ordem final do cartório NV. `pos_vinculo.py:68-97`; `celula.py:1892-1904`; `app/escala/models.py:2044` | Sem atomic abrangente local. Furos em `celula.py:1892` | **Parcial.** Solicita `forcar=True`, mas seleciona dias humanos antes da chamada. `pos_vinculo.py:68-80` | Cartório pode adiar lavra por `on_commit` quando encontra ordem inversa E/C. Trilha posterior e tratamento de falhas. `app/ponto/services/cartorio.py:2444-2470`; `pos_vinculo.py:83-102` | Pula decisões humanas e dias já julgados. `pos_vinculo.py:68-76` | Sistema após vínculo |
| Comando `pauta_aparelhos_compartilhados` | Pauta INSERT → ContadorPauta de supervisão, criação se faltar ou UPDATE. `app/colaboradores/management/commands/pauta_aparelhos_compartilhados.py:107-110`; `app/pautas/services.py:203-211,390-395`. Âncora do posto é passada como ID textual. | Por pauta, `app/pautas/services.py:175` | **Não.** Disputas, aparelho, dono e posto são lidos antes da escrita. `pauta_aparelhos_compartilhados.py:47-72,96-110` | Pauta e trilha dentro do atomic. `app/pautas/services.py:203-211` | Autor existente, validações da porta de pauta. `pauta_aparelhos_compartilhados.py:89-94`; `app/pautas/services.py:180-188` | Comando com `--apply`. Cron efetivo NV. |

### C. Escritas diretas de cadastro

| Porta | Entidades travadas na ordem real identificada | Atomic | Relê cadastro sob trava? | Efeitos | Guarda | Cron ou pessoa |
|---|---|---|---|---|---|---|
| Comando `normalizar_identificadores` | **C por ID crescente → E por ID crescente**, UPDATE de cada linha. `app/colaboradores/management/commands/normalizar_identificadores.py:32,45,106-112`; `app/colaboradores/services/colaborador.py:169-173`; `estrutura.py:28` | Um atomic para toda a operação. `normalizar_identificadores.py:106` | Não. Planos completos anteriores ao atomic. `normalizar_identificadores.py:31-55` | UPDATE direto e saída no terminal depois do atomic. `normalizar_identificadores.py:108-118` | Validação dos identificadores e `_conferir` dos campos. `normalizar_identificadores.py:35-55,89-97`; `colaborador.py:169` | Comando de manutenção |
| Comando `regerar_senhas_iniciais` | User UPDATE → C UPDATE. `app/core/credenciais.py:53-57`; `colaborador.py:126-136` | Um atomic para todo o lote. `app/colaboradores/management/commands/regerar_senhas_iniciais.py:64-73` | Não. Seleção dos elegíveis, CPF e usuário antes do atomic. `regerar_senhas_iniciais.py:22-48` | Trilha por usuário dentro do atomic. `credenciais.py:58-63` | `--apply`, elegibilidade inicial, `_conferir`. `regerar_senhas_iniciais.py:22-48,59-70`; `colaborador.py:129` | Comando de manutenção |
| Comando `backfill_plataforma_fossil` | C UPDATE por PK, sem signal. `app/colaboradores/management/commands/backfill_plataforma_fossil.py:73-74`; `colaborador.py:164-173` | Sem atomic explícito abrangente | Não. Último aparelho ativo e plataforma atual são lidos antes. `backfill_plataforma_fossil.py:48-56` | Evento posterior ao UPDATE. `backfill_plataforma_fossil.py:73-79` | `--apply` e conferência dos campos. `backfill_plataforma_fossil.py:62-74`; `colaborador.py:169` | Comando de manutenção |
| Comando `importar_telefones_nexti` | C UPDATE via `salvar_campos`. `app/colaboradores/management/commands/importar_telefones_nexti.py:110-113`; `colaborador.py:140-148` | Sem atomic explícito abrangente | Não. CPF e contatos examinados antes de gravar. `importar_telefones_nexti.py:74-108` | Gravação direta | Match inicial por CPF, opção de sobrescrita e `_conferir`. `importar_telefones_nexti.py:74-108`; `colaborador.py:143` | Pessoa, comando de importação |

### D. Escritores de entidades auxiliares com FK para as entidades do mapa

As travas de FK abaixo têm momento de aquisição efetivo NV. Signals e ações em cascata ainda podem ampliar as sequências.

| Porta | Escrita e FK relevante | Atomic | Relê cadastro sob trava? | Efeitos | Guarda | Cron ou pessoa |
|---|---|---|---|---|---|---|
| `registrar_aparelho` | DeviceColaborador `get_or_create`/UPDATE; FK C na criação. `app/colaboradores/services/aparelho.py:28-55`; `app/colaboradores/models.py:875` | Atomic interno de ORM NV | Não para o cadastro C. | Signal de onboarding identificado. `app/colaboradores/signals.py:105-106` | Aparelho pessoal com outro dono. `aparelho.py:39-42` | Login/pareamento segundo `aparelho.py:17-24`; entrada concreta NV |
| `desparear_todos` | DeviceColaborador DELETE. `aparelho.py:66-70`. Outras travas NV. | Sem atomic explícito local | Não | Trilha atribuída ao chamador. `aparelho.py:63-64` | Seleção por colaborador. `aparelho.py:67` | Chamador NV |
| `registrar_mudanca` | HistoricoVinculo INSERT com referências C e P. `app/colaboradores/services/historico_vinculo.py:13-17`. Constraints e travas efetivas NV. | Herda chamador | Não | Histórico direto | Retorna quando valores iguais. `historico_vinculo.py:10-11` | Serviço de cadastro |
| `registrar_evento_de_vinculo` | HistoricoVinculo INSERT com C e posto recebido. `historico_vinculo.py:25-27`. Constraints NV. | Herda chamador | Não localmente | Histórico direto | Nenhuma local identificada. `historico_vinculo.py:20-27` | Serviço de cadastro |
| `salvar_conta_bancaria` | Histórico INSERT (FK C) → ContaBancaria UPDATE, ou ContaBancaria INSERT (OneToOne C). `app/colaboradores/services/conta_bancaria.py:13-44`; `app/colaboradores/models.py:675,699` | Sem atomic explícito local | Não | Histórico anterior à atualização. `conta_bancaria.py:13-32` | Nenhuma local identificada | Tela de conta, `conta_bancaria.py:3-4` |
| `criar_beneficio` | Beneficio INSERT, FK C. `app/colaboradores/services/beneficios.py:9-11`; `app/colaboradores/models.py:733` | Sem atomic explícito local | Não | Escrita direta | Nenhuma local identificada | Cadastro |
| `cancelar_beneficio_lancado` | Beneficio UPDATE completo. `beneficios.py:14-17`. Eventual FK C, NV. | Sem atomic explícito local | Não | Escrita direta | Nenhuma local identificada | Cadastro |
| `registrar_solicitacao_beneficio` | SolicitacaoBeneficio INSERT, FK C. `beneficios.py:20-22`; `app/colaboradores/models.py:775` | Sem atomic explícito local | Não | Escrita direta | Nenhuma local identificada | Pedido do colaborador, `beneficios.py:5` |
| `concluir_solicitacao_beneficio` | SolicitacaoBeneficio UPDATE completo. `beneficios.py:25-32`. Eventual FK C, NV. | Sem atomic explícito local | Não | Escrita final da avaliação. `beneficios.py:26` | Nenhuma local identificada | DP |
| `criar_linha_transporte` | LinhaTransporte INSERT, FK C. `beneficios.py:36-38`; `app/colaboradores/models.py:803` | Sem atomic explícito local | Não | Escrita direta | Nenhuma local identificada | Cadastro |
| `desativar_linha_transporte` | LinhaTransporte UPDATE de `ativa`. `beneficios.py:41-44` | Sem atomic explícito local | Não | Escrita direta | Filtro por C e PK. `beneficios.py:44` | Cadastro |
| `salvar_configuracao_va` | ConfiguracaoVA `update_or_create`, FK E na criação. `beneficios.py:47-60`; `app/colaboradores/models.py:831` | Atomic interno de ORM NV | Não para Empresa | Escrita direta | Chave empresa/mês/ano. `beneficios.py:50-53` | Configuração do VA |

Também há `criar_praca`, `atualizar_praca`, `criar_setor`, `renomear_setor`, `gravar_setor_ativo` e `excluir_setor`. As escritas diretas são de Praça/Setor e não pude fechar eventuais travas indiretas das entidades do mapa. `app/colaboradores/services/estrutura.py:31-39,110-129`. [nao verificado]

## 2. (a) Pares com ordem invertida

| Par | Sequência de cada porta | Concorrência em produção |
|---|---|---|
| **Propagação da marca × desligamento agendado** | Marca: **P → V → E → C**, quando há cobrança viva. `feriado_do_posto.py:366-372`; `vinculo.py:930,943`; `celula.py:267-280`. Desligamento: **C → R → fechamento de V**. `desligamento.py:158-184,230-232`; `vinculo.py:883-893`. A linha final de UPDATE de fechamento de V ficou NV. | Potencialmente alcançável entre ato humano de marcação e cron das 06:06. `marcar_feriado_do_posto.py:121-124`; `app/con

[truncado em 20000 de 33970 caracteres]

## 20/12 17:08 · sessao acecf2621abc · O50-CELULA-APOS-DESLIGAMENTO · leitura · origem=Code

RESUMO: achado | proximo: fechar o contrato de leitura do previsto zero e da folga prevista, com proteção da entrega e sem regenerar o passivo | onde: app/escala/models.py:1242

# O50-CELULA-APOS-DESLIGAMENTO — dossiê da fatia 2/4

**PARECER: há divergência na origem.** O leitor do vínculo devolve o trabalho gravado na célula, mesmo após o desligamento efetivado. O leitor da célula lavrada já reconhece o desligamento e apresenta previsto zero. O esmeril, por sua vez, interpreta diretamente `trabalha=False` como insumo de folga trabalhada. `app/escala/models.py:1233-1243`, `app/escala/services/leitor_celula.py:38-59,514-540`, `app/ponto/services/esmeril_espelho.py:81-91`.

A construção da fatia precisa preservar três respostas distintas.

- Jornada prevista posterior igual a zero, conforme o item 2 do aval.
- Batida própria posterior como fato encaminhado ao DP, conforme os itens 3 e 4.
- Veredito de furo preservado quando a O66 assim exige. `app/docs/BACKLOG.md:1513,1548,1599`; aval fornecido em x_2, itens 2–4.

## 1. Censo dos leitores

Para a tabela, considere um colaborador efetivamente desligado, no dia seguinte à demissão, com vínculo ainda cobrindo a data e uma célula anterior que declara trabalho.

| Leitor | Sem batida hoje | Com batida própria hoje | Destino na fatia |
|---|---|---|---|
| `EscalaColaborador.jornada_prevista_no_dia` | [nao verificado] | [nao verificado] | A busca pelo nome não identificou esse método em `app/escala/models.py`. A autoridade localizada para os minutos é `minutos_previstos_do_dia`. `app/escala/utils.py:2395`. |
| `EscalaColaborador.eh_dia_trabalho` | Retorna o `trabalha` gravado, potencialmente `True`. | Mesma resposta. A função não consulta batidas. | **Origem a corrigir.** `app/escala/models.py:1216-1243`. |
| `EscalaColaborador.eh_dia_trabalho_calculado` | Calcula pela escala quando não existe célula. | Mesmo caminho de cálculo. | Conferir o contrato do fallback e dos geradores. `app/escala/models.py:1243,1399-1516`. |
| `EscalaColaborador.marcos_do_dia` | Marcos do DNA e, na ausência deles, do template. | Mesma resposta. | Preservar o contrato dos marcos, inclusive o uso legítimo na atribuição de turnos. `app/escala/models.py:1245-1280,1298-1307`. |
| `intervalo_do_dia`, `pausas_do_dia` | Pausas declaradas pela célula ou pelo template. | Mesma resposta. | Leitores distintos dos minutos efetivamente previstos. `app/escala/models.py:1282-1338`. |
| `minutos_previstos_do_dia` | Pode resultar em previsto positivo. | Pode resultar no mesmo previsto positivo. | Lê trabalho e marcos na origem. A cura desses insumos deve produzir zero. `app/escala/utils.py:2395-2486`. |
| `intervalo_declarado_do_dia` | Pode devolver intervalo positivo. | Mesma resposta. | Deve acompanhar o zero previsto, pois exige `eh_dia_trabalho is True`. `app/escala/utils.py:2362-2392`. |
| `leitor_celula._fora` | `POS_DEMISSAO_CURA` se inexiste batida apurável posterior em todo o período considerado. | `POS_DEMISSAO_DP`. | Reutilizar a classificação existente, corrigindo a identificação temporal da batida. `app/escala/services/leitor_celula.py:38-68`. |
| `leitor_celula.grade_da_celula` | Fora do vínculo, previsto zero. | Também fora do vínculo, previsto zero. O ramo devolve uma linha vazia de realizado. | Já responde zero. Conferir a exposição do fato posterior e do veredito sem perda do lavrado. `app/escala/services/leitor_celula.py:514-557`. |
| `esmeril_espelho._escala_do_colab` | Sem turno e duas batidas, o dia não entra em A8. | Uma célula com `trabalha=False` pode entrar nas assinaturas A8/A2. | **Origem a corrigir** para excluir o significado excepcional posterior das assinaturas de folga prevista. `app/ponto/services/esmeril_espelho.py:81-91,122-132,178`. |
| `calculador.periodo` e `calculador.alimentacao` | Recebem o previsto do juiz dos minutos. | Recebem esse previsto e os insumos do realizado. | Herdam a cura numérica. Conferir o insumo de trabalho que converte a resposta com `is not False`. `app/ponto/calculador/periodo.py:512-515`, `app/ponto/calculador/alimentacao.py:442,514,604`. |
| `calculador.regras` | Sem minutos trabalhados, inexiste fato para classificar como FT. | Pode classificar FT pelos insumos de folga, escala certa e autorização. | Demonstrar correção pela entrada da regra. `app/ponto/calculador/regras.py:370-454,471-500`. |
| Motor mensal | Pode receber previsto positivo. | Pode interpretar `eh_dia_trabalho(...) is False` como folga. | Sítio protegido. Correção de regra interna pertence à DIA-DA-BATIDA-JUIZ-UNICO. `app/ponto/motor_calculo_v2.py:1425,2732-2753`, `CLAUDE.md:119`. |
| `fechamento.recalcular_fechamento_mes` | Pode incluir o previsto posterior no fechamento elegível. | Pode incluir previsto posterior e classificação monetária derivada. | Deve receber a resposta correta da origem. `app/ponto/services/fechamento.py:563,968,1243,1343`. |
| `espelho.espelho_do_colab` | O resumo consulta os minutos previstos. | Também consulta os minutos previstos, junto ao cálculo do realizado. | Herdará a mudança da leitura viva. `app/ponto/services/espelho.py:1214,1260,1338-1344`. |
| Exportação | A contagem de dias previstos consulta a autoridade dos minutos. | A mesma leitura coexiste com as rubricas do fechamento. | Conferir a guarda de entrega e rescisão. `app/folha/export.py:460,982-989,1065-1070`. |
| `folha.porta_export` | Consulta previsto por dia. | Consulta previsto por dia no contexto das verificações monetárias. | Já lê a autoridade numérica. `app/folha/porta_export.py:388,409,589`. |
| Cartão/PDF | Pode apresentar totais gravados e leituras do espelho. | Idem, incluindo realizado. | Conferir a fonte usada em cada modalidade. `app/relatorios/cartao_pela_celula.py:110,160-183`, `app/docs/LEIS.md:87-88`. |
| Holerite | Valor efetivamente publicado [nao verificado]. | Valor efetivamente publicado [nao verificado]. | A condição publicada integra a proteção da entrega. `app/folha/export.py:709-740`. |
| API | As consultas de escala usam `eh_dia_trabalho` e marcos. | Os mesmos leitores são usados quando o cálculo chega ao dia em questão. | Herdam a cura, mas é necessário conferir rótulos e elegibilidade da rota. `app/api/views.py:266-267,912-918,1550-1552`, `app/api/views_core.py:252-253`. |
| Telas de escala e colaborador | Podem apresentar trabalho previsto. | A declaração de trabalho permanece baseada no vínculo/célula. | Herdam a cura da origem. `app/escala/views.py:56-59`, `app/colaboradores/views.py:296-299,2384-2394`. |

### Outros leitores localizados

| Família | Sítios | Consequência |
|---|---|---|
| Grade e jornada | `app/escala/utils.py:802-810,1757-1759`; `app/escala/servico_jornada.py:77,439,548` | Conferir os caminhos que usam trabalho e marcos separadamente. |
| Alimentação e precedência | `app/escala/alimentacao.py:431`; `app/ponto/precedencia.py:434,623` | Uma mudança em `True/False/None` alcança esses consumidores. |
| Diagnósticos de escala | `app/relatorios/furos.py:86`; `app/escala/regua_defesa.py:143,168,191,357` | Conferir limbo, contagem de folgas e previsto. |
| Chamados e faltas | `app/chamados/detector_anomalias.py:153`; `app/ponto/services/cartorio.py:2111-2112,2302-2305`; `app/ponto/services/faltas_de_hoje.py:40` | A resposta de trabalho é insumo da exigibilidade. |
| Painel operacional | `app/core/services/painel_op.py:34,131` | Lê previsão pelo vínculo. |
| Retornos de folga | `app/colaboradores/views.py:3045-3049`; `app/ferias/management/commands/alertar_retornos.py:34` | Interpretam diretamente as transições entre `False` e `True`. |
| Pareamento e seleção | `app/ponto/turnos.py:2288`; `app/ponto/selecao_periodo.py:138` | Consomem marcos, inclusive para delimitação da jornada. |
| Verificadores e emissores | `app/ponto/management/commands/detectar_ausencias.py:144,188,491`; `app/ponto/management/commands/emitir_furo_retroativo.py:144-147` | A exigibilidade depende da resposta de trabalho. |

A conferência integral dos corpos desses consumidores adicionais está [nao verificado].

## 2. Escritores do previsto gravado

| Escritor | O que alcança |
|---|---|
| `regenerar_celulas_vinculo` | Calcula `trabalha`, cria célula ou modifica trabalho e DNA existentes. `app/ponto/portas/celula.py:140,341-359`. |
| Porta de edição | Cria célula editada e modifica `trabalha` e `dna`. `app/ponto/portas/celula.py:749-753`. |
| Porta de reversão | Restaura DNA e trabalho anteriores. `app/ponto/portas/celula.py:1370`. |
| `gerar_celulas_periodo` | Materializa célula pelo resultado calculado e completa DNA ausente. `app/ponto/portas/celula.py:1415,1465-1480`. |
| `montar_dna` | Materializa a declaração de jornada correspondente à geração. `app/ponto/management/commands/gerar_celulas.py:73-106`. |
| Cartório e portas da ata | Gravado do dia, inclusive `minutos_previstos`. `app/ponto/services/cartorio.py:781`; `app/ponto/portas/celula.py:1698,1725,1850`. |
| `recalcular_fechamento_mes` | Grava o previsto mensal e rubricas derivadas. `app/ponto/services/fechamento.py:1243,1343,1415-1426`. |
| Portas de vínculo | A sobrevivência do vínculo futuro e sua eventual exclusão alcançam a relação entre célula, geradora e DNA. `app/colaboradores/services/vinculo.py:893-903,1190-1204`; `app/docs/BACKLOG.md:1512,2867`. |

A guarda dos escritores pertence à fatia 3/4. A existência de previsto gravado positivo exige preservar seus campos e sua trilha até a autorização específica sobre o passivo. `app/docs/BACKLOG.md:1513`.

## 3. Autoridade única

Há duas perguntas já respondidas por autoridades existentes.

| Pergunta | Autoridade |
|---|---|
| O desligamento foi efetivado? | `esta_desligado`, pelo estado cadastral gravado em `situacao`. `app/colaboradores/services/desligamento.py:27-55`. |
| O dia está depois do desligamento efetivado? | `_fora(colab)(data, ata).apos_demissao`, que combina a data com `esta_desligado` e retorna a classe correspondente. `app/escala/services/leitor_celula.py:30-59`. |

A função `esta_desligado` aceita objeto, mapa, lote e filtro. Um aviso prévio agendado conserva a resposta relativa ao estado vigente até a efetivação. `app/colaboradores/services/desligamento.py:27-55,91-101`.

### Quem já lê essas autoridades

- Leitor da célula, pela classificação `_fora`. `app/escala/services/leitor_celula.py:502,517`.
- Cartório, inclusive para dispensa de falta de batida e veto de cobrança ao desligado. `app/ponto/services/cartorio.py:1639,1750,2090,2155`.
- Turnos, pela seleção unitária e em lote de desligados. `app/ponto/turnos.py:2342-2344,2395-2398`.
- Fechamento, na seleção de colaboradores da competência. `app/ponto/services/fechamento.py:556-563`.
- API, no controle de situação. `app/api/views.py:121,408`, `app/api/views_core.py:175,392`.
- Cadastro e vigência, nas portas de vínculo. `app/colaboradores/services/vinculo.py:59,120-124`.

### Onde existe resposta divergente

- `EscalaColaborador.eh_dia_trabalho` lê a célula e responde trabalho independentemente do desligamento efetivado. Viola o item 2 do aval no caso posterior positivo. `app/escala/models.py:1233-1243`.
- `minutos_previstos_do_dia` herda essa resposta e pode retornar minutos positivos. `app/escala/utils.py:2422-2439`.
- `_escala_do_colab` usa diretamente `x.trabalha is False` para reconhecer a folga que participa de A8/A2. Viola o significado exigido para a célula excepcional quando o novo estado alcança esse leitor. `app/ponto/services/esmeril_espelho.py:81-91`.
- `_fora` usa a existência de batida apurável a partir da meia-noite civil posterior. Essa consulta pode incluir a saída do último turno noturno. `app/escala/services/leitor_celula.py:53-57`.

**Atenção à O66:** `POS_DEMISSAO_DP` atualmente é uma classificação do colaborador reutilizada na janela. Existe inclusive um RED nominal sobre batida apurável em outro dia. Torná-la simplesmente uma classificação de batida própria por dia pode alterar a O66. `app/escala/services/leitor_celula.py:40-59`, `app/chamados/tests/test_o66_classe_c_memoria.py:279,296`.

Deve-se conservar essa semântica da O66 e consultar o dia atribuído pela autoridade de turnos para determinar o fato posterior. `app/ponto/turnos.py:3295-3407`, `app/docs/BACKLOG.md:1548,1929`.

## 4. Escopo mínimo

### Arquivos candidatos

| Arquivo | Função | Responsabilidade |
|---|---|---|
| `app/escala/models.py` | `eh_dia_trabalho` | Resolver o trabalho posterior na fonte lida pelos consumidores. Linha 1216. |
| `app/escala/services/leitor_celula.py` | `_fora`, `grade_da_celula` | Usar a atribuição correta das batidas e preservar a resposta da O66 e os fatos lavrados. Linhas 38 e 487. |
| `app/ponto/services/esmeril_espelho.py` | `_escala_do_colab`, `assinaturas_do_colab` | Excluir a célula excepcional posterior das assinaturas de folga prevista nos dois caminhos do esmeril. Linhas 81, 94, 132 e 178. |
| `app/escala/utils.py` | `minutos_previstos_do_dia`, `intervalo_declarado_do_dia` | Conferir se a resposta da origem basta para garantir zero nos dois leitores. Linhas 2362 e 2395. |
| Testes da O50/O66 | REDs do item 6 | Selar previsto, significado da célula, último turno, passivo e veredito. `app/chamados/tests/test_o66_classe_c_memoria.py:200,258,279,296,306`. |

**O ponto crítico é o contrato de `eh_dia_trabalho`.** Devolver `False` posteriormente pode acionar FT no motor. Devolver `None` também exige prova, pois há consumidores que interpretam `is not False` como trabalho possível. A escolha da representação precisa passar pelos REDs antes de fechar esse escopo. `app/ponto/motor_calculo_v2.py:2732-2753`, `app/ponto/calculador/alimentacao.py:514`.

Uma alteração geral de `marcos_do_dia` tem risco comprovável pelo contrato documentado, que conserva os marcos do template em dias de folga. `app/escala/models.py:1298-1307`.

**Sítio que sai para DIA-DA-BATIDA-JUIZ-UNICO:** se os insumos existentes não permitirem distinguir a folga legítima do fato posterior no cálculo de FT, a mudança necessária no motor ou na atribuição pelo juiz de turno pertence à obra dona. `CLAUDE.md:119`, `app/docs/CORTES.md:854-855`, `app/docs/BACKLOG.md:1929,2553`.

### Dependência da fatia 3

- A fatia 2 pode estabelecer o significado da leitura para células já existentes.
- O nascimento de célula excepcional, a edição subsequente, a regeneração e a preservação física do passivo dependem das portas da fatia 3. `app/ponto/portas/celula.py:341-359,749-753,1370,1465-1480`.

**Pode pousar antes da fatia 3? Condicionalmente.** É necessário demonstrar que os leitores novos preservam entregas e que os escritores atuais não violam o contrato intermediário. A independência técnica dessas condições está [nao verificado]. O princípio impede pouso com regressão ou entrega obrigatória faltando. `CLAUDE.md:162-169`. [nao verificado]

## 5. Dinheiro e competências

### Medida fornecida

Transcrição do x_1, seção 2. A execução independente da sonda está [nao verificado].

| Competência | Estado | Colabs | Dias | Previsto positivo posterior | Redução teórica do previsto se todo o grupo passasse a zero |
|---|---|---:|---:|---:|---:|
| 10/2026 | Entregue | 1 | 1 | 660 min | 11 h, sujeito à proteção da entrega |
| 10/2026 | Não entregue | 4 | 91 | 41.250 min | 687 h 30 min |
| 11/2026 | Não entregue | 4 | 76 | 38.550 min | 642 h 30 min |
| 12/2026 | Não entregue | 4 | 74 | 37.430 min | 623 h 50 min |

Os valores positivos observados coincidem integralmente com os valores classificados como passivo. A identidade dos quatro colaboradores e sua coincidência entre competências estão [nao verificado].

### Rubricas e campos alcançados

| Campo/rubrica | Efeito |
|---|---|
| `FechamentoMensal.minutos_previstos` | É o campo diretamente atingido pela mudança numérica, caso o fechamento seja recalculado. `app/ponto/services/fechamento.py:1343,1426`. |
| `horas_folga_trabalhada` | Pode mudar pela interpretação da folga e pela classificação da escala certa. `app/ponto/calculador/regras.py:370-454`, `app/ponto/services/fechamento.py:1243`. |
| `horas_extras_100_feriado` | Pode mudar na classificação de folga que também é feriado. `app/ponto/calculador/regras.py:375`. |
| `folga_trabalhada_diurna` | Rubrica consumida pela exportação. `app/folha/export.py:460`. |
| Horas comuns, HE, faltas e atraso | Diferença individual e monetária [nao verificado]. O previsto integra os insumos do cálculo por dia. `app/ponto/motor_calculo_v2.py:1425`. |

A sonda mede 7.560 minutos previstos nos dias posteriores com batida e vínculo em outubro aberto, e 2.940 em novembro aberto. A rubrica efetivamente errada, se existente, está [nao verificado].

O efeito monetário pode alcançar uma folga legítima anterior à demissão, dentro da competência, pela contaminação das assinaturas A8/A2. A escala certa utiliza esse julgamento para a rubrica de FT. `app/ponto/services/esmeril_espelho.py:81-91,122-132`, `app/escala/services/escala_certa.py:19-51`, `app/ponto/calculador/regras.py:398-454`.

### Competência entregue e nova leitura

| Saída | O que acontece se mudar apenas a leitura |
|---|---|
| Tela do espelho | O resumo dinâmico pode mudar, pois consulta `minutos_previstos_do_dia`. `app/ponto/services/espelho.py:1338-1344`. |
| Tela pela célula lavrada | Já suprime o previsto posterior pela classe fora do vínculo. `app/escala/services/leitor_celula.py:514-521`. |
| PDF reemitido | A lei exige a mesma fonte do espelho. Uma emissão que consulte dados vivos pode acompanhar a nova leitura. `app/docs/LEIS.md:87-88`. |
| Cartão baseado no mensal | O campo de horas previstas provém do fechamento gravado. `app/relatorios/cartao_pela_celula.py:110`. |
| TXT reemitido | Pode consultar leituras novas de previsto em sua geração. Existe exclusão da rescisão no TXT mensal. Alteração concreta do TXT para o colaborador entregue [nao verificado]. `app/folha/export.py:982-989,1065-1070`. |
| TXT entregue | Deve conservar a versão anterior intacta. `app/docs/LEIS.md:160-161`. |
| Holerite publicado | Fonte e comportamento exato da reemissão [nao verificado]. | [nao verificado]

A proteção precisa alcançar a reinterpretação do acervo na leitura, além dos escritores. A igualdade do banco antes e depois é insuficiente para provar igualdade de uma saída dinâmica. `app/ponto/services/espelho.py:1338-1344`, `app/docs/LEIS.md:87-88`.

### Preservação do passivo

A lei geral L-113 permite recálculo fora da guarda especial. O aval x_2 estabelece a restrição adicional da O50 para competências exportadas e a preservação do passivo. O BACKLOG reserva a regeneração do estoque a etapa com DIFF por empresa e competência e `!` próprio. `app/docs/LEIS.md:160-161`, `app/docs/BACKLOG.md:1513`.

Portanto, para esta fatia:

- A correção da resposta viva deve ser demonstrada sem reescrita de `trabalha`, DNA, ata, veredito e fechamento histórico.
- Os 660 minutos de outubro entregue entram na lista de proteção e conferência ao DP.
- O eventual rejulgamento monetário passa pelo DIFF e pelo `!` específico do Ronald. `app/docs/BACKLOG.md:1513,1548`.

O DIFF contemporâneo de produção está [nao verificado].

## 6. REDs e mutantes

Datas abaixo são casos de prova propostos para o contrato. A execução dos testes está [nao verificado]. A coluna final apresenta a consequência demonstrável ou suspeita pela leitura. [nao verificado]

| Caso | Cadastro e batidas | Resposta da regra | Vermelho hoje? |
|---|---|---|---|
| R1 — Posterior com vínculo, sem batida | Demissão efetivada 30/11, vínculo cobre 01/12, célula antiga `trabalha=True` | Previsto zero e ausência de cobrança | **Sim**, pela resposta positiva possível. `app/escala/models.py:1233-1243`, `app/escala/utils.py:2422-2439`. |
| R2 — Posterior com vínculo e batida | Mesmo cadastro, batidas próprias em 01/12 | Previsto zero, fato DP, preservação do veredito | **Sim**, quanto ao previsto positivo possível. `app/escala/models.py:1242`, `app/docs/BACKLOG.md:1548`. |
| R3 — Posterior sem vínculo e sem célula | Demissão efetivada, nenhum vínculo cobre o dia, nenhuma batida | Previsto zero e nenhum nascimento | Zero já respondido pelo juiz dos minutos. O veto de

[truncado em 20000 de 29715 caracteres]

## 20/12 17:06 · sessao 715ca46efaae · - · - · origem=Ronald (tmux)

Leitura concluída em três comandos, sem escrita.

- **Entrada de obra** — `CLAUDE.md:233-238`. As 296 pessoas declaradas em x_1 superam o limiar. A representação incorreta de estado é estrutural, portanto a validação cadastral não resolve a classe (`app/docs/LEIS.md:124`, `CLAUDE.md:175-179`).
- **Autoridade** — `app/docs/CORTES.md:55,62,465` e `app/docs/LEIS.md:102` (L-073). `dia_encerrado` decide pelo fato encerrado, inclusive no turno que cruza a meia-noite.
- **Padrões** — `app/docs/GLOSSARIO.md:12` Single Writer Principle e `:34` Tagged union / sum type (TIPO-SOMA). Este último exige distinguir desconhecido de vazio.
- **Competência aberta** — `app/docs/LEIS.md:144` (L-121), `app/docs/PLANO-PADROES.md:29-31`. Reconstrução pela porta, DIFF antes e reversão quando aplicável.
- **Exportada** — `app/docs/LEIS.md:127` (L-092). Gravado imutável, diferença encaminhada ao DP. `app/docs/BACKLOG.md:3327` registra precedente da 09 permanecer NULL.
- **Verificação** — `app/docs/LEIS.md:138,146,159` (L-110, L-123 e L-114). Certificado pela regra aplicada a cadastro e batidas. Padrão existente nomeado. `CLAUDE.md:159-173` exige mão única, RED, censo e mutante.
- **Perguntas de lei** — 0 para a correção semântica restrita. O significado da chave e a representação do lastro pertencem à decisão técnica (`CLAUDE.md:195-203`). Alterar a política de exportação exigiria investigação adicional [nao verificado].
- **Dependência** — `app/docs/BACKLOG.md:2326` registra ABONO-LE-O-CATALOGO em construção em 19/12. A linha exata da obra FURO não ficou disponível na saída truncada [nao verificado].

`CLAUDE.md` está na raiz da cópia. `app/docs/CLAUDE.md` não foi encontrado.

## 20/12 17:06 · sessao 2486063561f5 · - · - · origem=Ronald (tmux)

- **Autoridade:** `dia_encerrado` é o juiz único, cuja resposta resulta do turno vivo e da passagem do fim previsto. Sem previsto, não afirma encerramento. O carregador `dias_encerrados` resolve a janela usando o mesmo predicado e uma carga de turnos e vínculos por colaborador. `app/ponto/turnos.py:2001-2046`, `2074-2143`.
- **Defeito confirmado:** `_furos_encerrados` consulta somente os dias presentes em `datas_falta`, exclui isentos e descarta os dias ainda sem encerramento afirmado. O próprio código registra a dívida. `app/ponto/services/fechamento.py:447-502`.
- **Proposta:** usar o mapa de encerramento da janela inteira, compor o resultado diário de furo na origem e entregá-lo ao escritor. Preservar `coletar_furos` como lista filtrada para o backfill existente. `app/ponto/turnos.py:2094-2143`, `app/ponto/services/fechamento.py:684-696`.
- **Escrita normal:** a assinatura é atualmente por colaborador, e a linha recebe `None` ou o resultado de pertinência à lista. Somente linhas já determinadas pela lavratura recebem o campo. A linha de ajuste é separada. A substituição é atômica. `app/ponto/services/dia_pago.py:160-185`, `372-396`.
- **Autocorreção:** prevista pelo desenho de lavratura diária. A execução real da próxima corrida e a distribuição das 328 linhas entre estados temporários e estados dependentes de novos fatos permanecem [nao verificado]. `app/ponto/services/fechamento.py:481-485`, `app/ponto/turnos.py:2049-2058`.
- **Vigia:** `lavratura_sem_furo` sinaliza qualquer linha diária nula, sustentado pela premissa atual de nulidade uniforme por competência. O contrato futuro precisa distinguir falta de apuração da resposta diária legítima `None`. `app/ponto/services/dia_pago.py:656-679`.
- **Exportada:** `apurar_furo_da_exportada` altera somente linhas nulas existentes, atribui `True` ou `False`, grava carimbo e trilha. `retratar_exportada` escreve três campos da grade e pode criar a linha ausente. Ambas são portas históricas distintas. `app/ponto/services/dia_pago.py:491-570`, `682-774`.
- **Dinheiro:** o campo de furo fica fora de rubricas e somatórios. A alteração isolada do contrato diário dispensa uma relavração extraordinária da competência entregue. `app/ponto/services/dia_pago.py:174-185`, `693-703`.

Quatro comandos de leitura utilizados. Segundo call site exato e implementação do cron diário [nao verificado].

## 20/12 17:06 · sessao e1b398434308 · - · - · origem=Ronald (tmux)

**Leitores do campo `DiaPago.furo_apurado`, identificados por busca global no código de produção**

- `app/ponto/services/dia_pago.py:679` — consulta existência de linhas de dia com `NULL`.
- `app/ponto/services/dia_pago.py:739` — consulta estado anterior para backfill.
- `app/ponto/management/commands/apurar_furo_da_exportada.py:61` — levantamento do estado por versão e colaborador.
- `app/folha/porta_export.py:491–495` — consumidor da consulta de `NULL`, exclusivamente em competência não exportada e com lavratura disponível.
- `app/folha/porta_export.py:726–728,813` — publica e carimba a lista de colaboradores, fora de `falhas`.
- `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:152` — apresenta o contador estrutural esperado zero.

**Muda a resposta do vigia O140.** Um `None` legítimo produziria atualmente um falso alarme de lavratura sem pergunta. A porta presume `NULL` anterior à O140. `app/folha/porta_export.py:486–495`.

O alarme não impede o TXT, pois está fora de `falhas`, cujo valor é carimbado separadamente. `app/folha/porta_export.py:726–728,795–813`. Nenhum consumidor explícito do `False` para decidir prontidão, tela ou export foi identificado na busca. Consumidores indiretos ou dinâmicos [nao verificado].

As listas homônimas `datas_furo_apurado` têm origem no resumo do motor, conforme `app/ponto/services/espelho.py:384`, sendo consumidas por `app/ponto/services/dia_decidido.py:351` e `app/relatorios/pdf_espelho.py:295`.

**Escritores**

- Lavra normal em `app/ponto/services/dia_pago.py:378`.
- Backfill especial, somente sob autorização O140, em `app/ponto/services/dia_pago.py:761,763` e `app/config/crons.py:931–939`.

A competência exportada está fora do vigia. Seu gravado permanece imutável pela L-092, enquanto o retrato reproduz os três campos de grade. `app/folha/porta_export.py:427–435,457–484,485–490`. Dinheiro efetivamente exportado incorretamente [nao verificado].

O contrato do vigia precisa distinguir ausência de pergunta e impossibilidade legítima de responder na hora da lavra. A proveniência persistida na própria linha é candidata de implementação, sujeita à verificação das leis e dos modelos. `app/ponto/services/dia_pago.py:378,679`.

Executados três comandos de leitura. Nenhum arquivo alterado.

## 20/12 17:06 · sessao dc454a7dc192 · - · - · origem=Ronald (tmux)

### Férias — mapa parcial de escritores

Referências abreviadas usadas na tabela:

- S = `app/ferias/services.py`
- V = `app/ferias/views.py`
- M = `app/ferias/models.py`
- A = `app/ponto/services/ausencia.py`

**Sequência E (espelho)**. O `save` do agendamento grava primeiro o AgendamentoFerias, depois chama a sincronização quando altera status, datas ou período. O espelho lê o Colaborador do período e compara datas antes de adquirir os donos. Se o espelho já coincide, retorna sem adquirir as travas dos donos. Caso contrário, chama `travar_entrega(empresa_id)` quando nenhuma trava de colaborador ou entrega correspondente existe, depois `PerguntaDisputa.trava_na_ordem(colaborador_id)` se necessário. Seguem DELETE de Ausencia, criação via `criar_ausencia`, chamada de invalidação de FechamentoMensal e eventual Pauta pelo serviço `escrever`. As implementações finais dessas travas e de ContadorPauta não foram lidas. M:444-449, A:1609-1662, A:115-125, A:257-273, A:1670-1693.

**Trava P** = `PeriodoAquisitivo.select_for_update`, S:499. **Trava G** = `AgendamentoFerias.select_for_update`, S:646; seguida da trava P quando o status admite a operação, S:649-650.

| Porta | Travas/escritas em ordem | Atomic | Relê cadastro? | Efeitos externos | Guarda | Origem |
|---|---|---|---|---|---|---|
| `agendar_ferias_porta` | P → `executar_agendamento` → INSERT Agendamento → E → UPDATE PA; eventual novo P e UPDATE abono, S:300-316,588-594 | S:297,574 | Parcial: saldo, abono e agendamento sob P; donos no E | E, emissão Pauta condicional na transação A:1670-1693; outros [nao verificado] | Juízes de S:301,347-354,585-587 | Pessoa, S:277-281 |
| `executar_agendamento` | P → INSERT agendamento → E → UPDATE PA, S:575,588-594 | S:574 | Parcial, S:576-587 e E | E | Duplicata, saldo, fracionamento, colisão S:576-587 | Pessoa, V:279-283,315,690 |
| `agendar_ferias` | Executa porta acima, V:289,315 | S:574 | Parcial | E; restantes [nao verificado] | S:576-587 | Pessoa V:289 |
| `agendar_lote` | Cada execução agendamento acima, V:639,675,690; abrangência da transação do lote [nao verificado] | S:574 | Parcial | E | S:576-587 | Pessoa V:639 |
| `registrar_gozo_historico` | P → INSERT agendamento → E → UPDATE PA, S:527-558 | S:526 | Parcial, saldo e dias vendáveis sob P, S:545-552 | E | Coerência de datas, teto venda e saldo, S:524-552 | Pessoa, S:512-519 |
| `garantir_periodo_aquisitivo` | Advisory por identificador do colaborador → PAs existentes por pk → INSERT PA ou novo P e UPDATE PA, S:424-434,482-487. FK Colaborador M:119-121; modo/momento [nao verificado] | S:423,483 | Parcial, status relido se PA existente; `defaults` recebidos S:425-426 | [nao verificado] | Serialização ciclos S:471-487 e guarda sobreposição M:193-206 | Serviço público S:416 |
| `criar_periodo_aquisitivo` | Atomic V:169 (anexo x_2); demais chamadas [nao verificado] | V:169 | [nao verificado] | [nao verificado] | [nao verificado] | Pessoa V:133 |
| `sincronizar_status_periodo` | P → UPDATE PA, S:383-399 | S:382 | Parcial, PA relido e faltas consultadas sob P, M:144-150 | Nenhum efeito externo explícito no corpo S:382-402 | Juiz status S:385-399 | Cron e tela M:152-158 |
| `saldo_ferias` / `secao_ferias_colab` | Chamadas à sincronização descritas em M:152-158; escopo exato das chamadas nas views [nao verificado] | S:382 | Parcial PA | [nao verificado] | S:383-399 | Pessoa V:108,852 |
| `aplicar_art130` | UPDATE PA opcional, S:405-412 | Sem atomic explícito S:405-413 | Não, lê `pa.faltas_periodo` e `pa.dias_direito` recebidos S:408-412; chamado com PA travado e `salvar=False` em S:390 | Nenhum explícito S:405-413 | Comparação S:409 | Serviço público S:405; chamadas diretas externas [nao verificado] |
| `cancelar_agendamento_dp` | G → P → UPDATE PA → UPDATE agendamento → E, S:669-674 | S:668 | Parcial | E | Recusa cancelado/concluído S:669, M:305-308 | Pessoa V:349, S:661 |
| `executar_cancelamento_admin` | G → P → UPDATE PA → rejeitar ausências → UPDATE Agendamento → E, S:696-706. Travas internas de rejeitar ausências [nao verificado] | S:691 | Parcial | E; rejeição A:1732, UPDATE A:1763 localizado, restante [nao verificado] | S:695-696 | Pessoa S:679 |
| `cancelar_agendamento_admin` | Serviço cancelar admin V:398 | S:691 | Parcial | E | S:695-696 | Pessoa V:372 |
| `corrigir_concluida_admin` | Serviço cancelar admin permissivo V:452 | S:691 | Parcial | E | S:695-696, permite concluído | Pessoa V:421 |
| `cancelar_admin_massa` | Serviço cancelar admin por item V:618 | S:691 | Parcial | E | S:695-696 | Pessoa V:575 |
| `corrigir_datas_agendamento` | G → P → apagar Ausencia → UPDATE Agendamento → E → UPDATE PA, S:724,742,746,748. Travas internas de apagar Ausencia [nao verificado] | S:723 | Parcial | E, apagamento A:1711,1725 localizado | Status e saldo S:724-731 | Pessoa S:753-755 |
| `editar_datas_admin` | G → P V:537, depois corrigir datas V:542 | V:535, S:723 | Parcial | E | S:724-731 | Pessoa V:471 |
| `remarcar_agendamento` | G → P → apagar Ausencia → UPDATE Agendamento → E → UPDATE PA, S:724-748,762 | S:723 | Parcial | E | Status, não iniciado e saldo S:724-731 | Pessoa S:758 |
| `editar_agendamento` | Remarcar V:744 | S:723 | Parcial | E | S:724-731 | Pessoa V:708 |
| `aprovar_solicitacao` | UPDATE Solicitacao → P por menor limite de concessão → INSERT Agendamento → E → UPDATE PA, S:773-806 | S:772,791 | Parcial, período/saldo relidos, solicitação recebida; view trava solicitação V:802 (anexo x_2) | E | Saldo S:785-788, `full_clean` S:802 | Pessoa, S:765 |
| `rejeitar_solicitacao` | UPDATE Solicitacao S:818 | Sem atomic próprio S:812-819 | Não, instância recebida S:812-818 | [nao verificado] | [nao verificado] | Pessoa S:812 |
| `avaliar_solicitacao` | Trava Solicitacao V:802; ramo aprovar/rejeitar [nao verificado] | V:801 | [nao verificado] | [nao verificado] | [nao verificado] | Pessoa V:795 |
| `editar_periodo_aquisitivo` | Advisory por colaborador → PAs pk ascendente → P alvo → UPDATE PA, S:859-872,482-487 | S:854 | Parcial, PA sob P e admissão lida via relação sem trava Colaborador comprovada, S:866-867 | Nenhum explícito S:854-878 | Direito cobre consumidos, guarda sobreposição S:861-874 | Serviço público S:846 |
| `editar_periodo` | View V:884; chamada exata [nao verificado] | [nao verificado] | [nao verificado] | [nao verificado] | [nao verificado] | Pessoa |
| `excluir_periodo_aquisitivo` | P → contagem de agendamentos ativos → delete de cada agendamento (apagar Ausencia antes) → DELETE PA, S:888-894, M:451-454 | S:887 | Parcial | Invalidação derivada [nao verificado] | PA sem agendamentos ativos S:889-891 | Serviço público S:881 |
| `excluir_periodo` | View V:915; chamada exata [nao verificado] | [nao verificado] | [nao verificado] | [nao verificado] | [nao verificado] | Pessoa |
| `pedir_confirmacao` | G → P → UPDATE Agendamento sem campos de espelho, S:904-907, M:442-449 | S:903 | Sim para estado do agendamento, S:904 | Nenhum explícito no serviço S:903-909 | Recusa cancelado S:904 | Pessoa DP S:897-899 |
| `agendamento_enviar` | View V:938; chamada exata [nao verificado] | [nao verificado] | [nao verificado] | [nao verificado] | [nao verificado] | Pessoa |
| `registrar_resposta_do_colab` | G → P → UPDATE Agendamento sem campos de espelho, S:922-929, M:442-449 | S:921 | Sim para estado do agendamento | Nenhum explícito S:921-931 | Recusa cancelado e ação inválida S:919-922 | Pessoa S:912-914 |
| `agendamento_colab_responder` | View V:983; chamada exata [nao verificado] | [nao verificado] | [nao verificado] | [nao verificado] | [nao verificado] | Pessoa |
| `vender_dias_do_periodo` / `vender_dias` | P → UPDATE PA, S:939-952; view V:1036 | S:938 | Sim para saldo do PA | Nenhum explícito S:938-954 | Teto e saldo S:940-949 | Pessoa V:1024 |
| `alinhar_status_por_data` | G → UPDATE Agendamento → E, S:969-973 | S:968 | Parcial, datas e status sob G, S:969-971; cadastro de donos no E | E | Cancelado terminal S:971 | Cron S:957-964 |
| `realinhar_concedidos` | P → UPDATE PA → auditoria, S:192-206 | S:191 | Sim para PA e soma | Trilha dentro atomic S:202-206,460-468 | Soma maior que concedidos S:194 | Serviço público |
| `reverter_realinhamento` | P → UPDATE PA → auditoria, S:229-238 | S:228 | Sim PA, identidade e último ato | Trilha dentro atomic S:237-238 | S:230-232 | Serviço público |
| Comando `realinhar_concedidos_ferias --apply/--reverter` | Apply P por período; reversão PAs ordenados pk e P reentrante por item, `app/ferias/management/commands/realinhar_concedidos_ferias.py:123-133,175-176` | Mesmo arquivo:123,175 | Sim na porta, embora snapshot de candidatos seja anterior | Arquivo .aplicado.jsonl escrito e fsync antes do commit, mesmo arquivo:175-182 | Guardas S:194,230-232 | Pessoa `--por`, mesmo arquivo:96-106 |
| Comando `listar_ferias_dp --simular` | Cancelamento admin permissivo, depois consulta outros PAs; rollback, `app/ferias/management/commands/listar_ferias_dp.py:98-111` | :98 | Parcial | [nao verificado] | Só banco sombra :52-53; rollback :109-111 | Pessoa; não alcançável em prod pelo critério :52-53 |
| Cron `alertar_ferias_vencendo` | P → UPDATE PA por período, `app/ferias/management/commands/alertar_ferias_vencendo.py:26-32`, M:158, S:383-399 | S:382 | Parcial: PA relido, mas `antes` e relação Colaborador carregados antes, comando:22-32 | Push DP e Colaborador após portas, comando:48-85 | Juiz S:385-399 | Cron, comando:2 |
| Comando `sincronizar_status_ferias` | Porta de alinhar status descrita em S:957-969; demais chamadas [nao verificado] | S:968 | Parcial | E quando muda status | S:971 | Cron S:957-959 |
| Comando `pautas_de_ferias` | Consulta Pauta viva → `escrever`, `app/ferias/management/commands/pautas_de_ferias.py:145-170`; trava interna [nao verificado] | [nao verificado] | Não comprovado sob trava | Pauta criada com `--aplicar`, mesmo arquivo:161-170 | Checagem duplicidade :151-157 | Cron/pessoa [nao verificado] |
| Django admin `AfastamentoAdmin` | CRUD herdado; FK Colaborador, `app/ferias/admin.py:4-15`, M:510-512, modo/momento [nao verificado] | [nao verificado] | [nao verificado] | [nao verificado] | Guarda específica [nao verificado] | Pessoa, admin registrado :4 |

### Inversões e cadastro anterior

- Possível ciclo com portas que travam Colaborador primeiro e depois PA, pois férias trava PA antes dos donos na materialização (S:575, M:447-449, A:1626,115-125). A porta inversa precisa ser demonstrada pelos trechos de colaboradores. Simultaneidade em produção [nao verificado].
- Dentro de férias, exclusão toma P antes de DELETE de Agendamento (S:888-894, M:451-454), enquanto demais escritoras existentes tomam G antes de P (S:646,649-650). Contudo, exclusão só avança sem agendamentos ativos e os demais escritores recusam cancelados (S:889-891,646-654, M:305-308). Ciclo de espera alcançável [nao verificado].
- `garantir_periodo_aquisitivo` incorpora os `defaults` recebidos sem releitura do cadastro Colaborador demonstrada, portanto datas/direito derivados antes da trava podem ser persistidos se o chamador os calculou de uma admissão antiga (S:425-426; origem dos defaults [nao verificado]).
- `espelhar_ferias` resolve `colab` e seu `empresa_id` antes de adquirir donos (A:1609,1626). Mudança concorrente da empresa pode fazer a porta travar a entrega antiga. Efeito definitivo sobre folha e gravação [nao verificado].
- `aplicar_art130(salvar=True)` calcula e grava sem trava própria do PA (S:405-413). Sob chamada direta, pode usar direito anterior. Chamadores diretos de produção [nao verificado].
- `editar_periodo_aquisitivo` usa admissão via PA relido, mas sem prova de trava da linha Colaborador (S:859-867). A gravação de datas pode não representar admissão alterada simultaneamente.
- `alertar_ferias_vencendo` usa status `antes` e Colaborador da consulta anterior (comando:22-36); efeitos sobre envio de alertas duplicados ou para cadastro antigo [nao verificado].

### Guardas

Nenhum uso explícito de `exigir_colaboradores_travados` nas funções S lidas, S:180-975. As guardas de férias comprovadas protegem estado/saldo/período; garantias de ordem global não foram demonstradas. Em A:115-125 a própria porta adquire donos condicionalmente, dispensando a aquisição quando já travados. 

A guarda exigiria já existir a trava de Colaborador antes da chamada. Nas portas que fazem E essa condição não vale universalmente, pois dono pode ser adquirido somente depois de G/P, e pode nem ser adquirido quando o espelho coincide (A:1623-1626). Assim, impor a guarda na entrada de agendar/cancelar/remarcar/cron de status mudaria a aceitação atual. Nas portas exclusivamente PA (realinhamento, abono, edição, sincronização) não existe prova de aquisição de trava Colaborador (S:191-206,854-872,938-952,382-399). Onde caberia sem alteração no comportamento depende dos chamadores que já tomem a trava de Colaborador [nao verificado].

### Cobertura e lacunas

- Lidos `app/ferias/services.py` (até 975), `models.py` (janelas 108-158,185-207,291-327,415-525), `admin.py` (1-18), `app/ponto/services/ausencia.py` (115-150,232-275,1590-1693).
- Lidos `app/ferias/management/commands/realinhar_concedidos_ferias.py:93-187`, `listar_ferias_dp.py:39-116`, `alertar_ferias_vencendo.py:1-88`, `alertar_retornos.py:1-46`. Este último apenas lê e chama push DP (:20-45), persistência interna de push [nao verificado].
- `app/ferias/views.py`, `management/commands/pautas_de_ferias.py`, `management/commands/sincronizar_status_ferias.py` sofreram truncamento de saída do terceiro comando; referências das views são do índice `rg`, do anexo ou de chamadas comprovadas em S/M.
- Restaram `urls.py`, `situacao.py`, `apps.py`, `management/commands/listar_ferias_com_batida.py`, `tripwire_status_ferias.py`, implementações de `criar_ausencia`, `apagar_ausencias_de_ferias`, `rejeitar_ausencias_de_ferias`, `travar_entrega`, `PerguntaDisputa.trava_na_ordem`, `invalidar_fechamento`, `pautas.services.escrever`, `_sync_ausencia`, triggers/migrations de FKs, demais arquivos e testes [nao verificado]. Não houve quarto comando.

## 20/12 17:05 · sessao f7fbc3323d0b · - · - · origem=Ronald (tmux)

### Evidência confirmada

| Porta | Entidades e sequência | Atomic | Releitura | Efeitos externos | Guarda | Origem |
|---|---|---|---|---|---|---|
| `passe_livre` | Colaborador, chamada a `gravar` (app/colaboradores/views.py:164-184). Trava interna [nao verificado] | [nao verificado] | Não na view (app/colaboradores/views.py:164-184) | Auditoria após gravação (app/colaboradores/views.py:191-210). Outbox [nao verificado] | Motivo obrigatório (app/colaboradores/views.py:171-180). Guarda de trava [nao verificado] | Pessoa (app/colaboradores/views.py:152-161) |
| `vincular_folga` | EscalaColaborador, chamada a `trocar_calendario_de_folga`, histórico, materialização de folgas (app/colaboradores/views.py:232-253). Travas internas [nao verificado] | [nao verificado] | Não na view (app/colaboradores/views.py:232-246) | Histórico e foto chamados após serviço (app/colaboradores/views.py:247-253) | Autorização `editar_escalas` (app/colaboradores/views.py:228-231). Guarda de trava [nao verificado] | Pessoa (app/colaboradores/views.py:228-231) |
| `vincular_posto` | Colaborador via `salvar_inteiro`, seguido de HistoricoVinculo (app/colaboradores/views.py:377-379). FK e travas internas [nao verificado] | app/colaboradores/views.py:376 | Não na view. C e Posto lidos antes do atomic (app/colaboradores/views.py:350-376) | Histórico dentro do atomic (app/colaboradores/views.py:378-379). Outros efeitos [nao verificado] | Autorização `editar_postos` (app/colaboradores/views.py:344-347). Guarda de trava [nao verificado] | Pessoa (app/colaboradores/views.py:344-347) |
| Admin `DeviceColaborador` | Campos incluem colaborador e posto (app/colaboradores/admin.py:75-97). Travas FK, momento e modo [nao verificado] | [nao verificado] | [nao verificado] | Signal candidato (app/colaboradores/signals.py:105-106), efeito [nao verificado] | [nao verificado] | Pessoa (app/colaboradores/admin.py:74-97) |

ColaboradorAdmin e PostoAdmin são declarados `SoLeitura` (app/colaboradores/admin.py:33,48,65-71).

### Guarda existente

- `exigir_colaboradores_travados` confere os identificadores presentes no registro da transação e recusa os ausentes (app/chamados/services/trava_do_colaborador.py:92-100).
- O registro deriva da fila `run_on_commit` da conexão, fica vazio fora de atomic e sua alimentação está reservada a `trava_na_ordem` após a aquisição (app/chamados/services/trava_do_colaborador.py:55-62,74-84).
- `donos_relidos_sob_a_trava` exige o registro e relê o cadastro do proprietário com Empresa, conforme contrato documentado (app/chamados/services/trava_do_colaborador.py:103-118).
- Aplicação sem mudança de comportamento exige que todos os proprietários já estejam registrados na mesma transação (app/chamados/services/trava_do_colaborador.py:92-100). Nos caminhos acima essa condição é [nao verificado].

### Decisões antecipadas

- `passe_livre` compara o estado de isenção antes da gravação, podendo registrar um valor anterior desatualizado (app/colaboradores/views.py:164-194).
- `vincular_folga` escolhe vínculo ativo e calendário padrão antes da chamada ao escritor. Pode operar sobre vínculo ou calendário que mudou nesse intervalo (app/colaboradores/views.py:232-246).
- `vincular_posto` captura o posto anterior antes do atomic. O valor anterior registrado no histórico pode estar desatualizado (app/colaboradores/views.py:350-379).

Ordens invertidas e concorrência efetiva em produção [nao verificado].

### Cobertura pendente

Identificadas por `rg`, com corpos ainda [nao verificado] em app/colaboradores/views.py:

- `vincular_escala`:428, `admitir_colaborador`:1211, `editar_colaborador`:1353, `transferir_posto`:1491, `reativar_colaborador`:1546, `desligar_colaborador`:1567.
- `alterar_perfil`:1604, `resetar_senha`:1621, `resetar_onboarding`:1638, `disparar_onboarding`:1661, `disparar_onboarding_massa`:1681, `definir_senha_manual`:1703, `toggle_acesso`:1730.
- `conta_bancaria`:1748, `lancar_beneficio`:1914, `lancar_beneficio_lote`:1965, `cancelar_beneficio`:2022, `solicitar_beneficio`:2120, `avaliar_solicitacao_beneficio`:2206.
- `linhas_transporte`:2269, `remover_linha_transporte`:2301, `configuracao_va`:2310, `agenda_bloco_criar`:2422, `agenda_bloco_deletar`:2476, `agenda_enviar_aceite`:2501, `agenda_edit_dia_view`:2566, `colab_regularizar`:3119.

Signals identificados com corpo [nao verificado]: app/colaboradores/signals.py:49-51,86-87,105-106.

Serviços localizados e pendentes de leitura: app/colaboradores/services/colaborador.py, app/colaboradores/services/vinculo.py, app/colaboradores/services/desligamento.py.

Dois comandos consumidos. A saída do segundo foi truncada, limitando a leitura verificável dos corpos.

## 20/12 17:05 · sessao 4e38b6c4474b · - · - · origem=Ronald (tmux)

Cadastro Empresa/Posto e feriado do posto entregues à consolidação, com dois comandos de leitura.

Achados principais:

- Concorrência na desativação de Posto, pois a contagem de colaboradores ativos precede a escrita (`app/colaboradores/views.py:947-960`).
- Município anterior lido antes da aquisição da trava de escrita, com possibilidade de omitir regeneração em atualizações concorrentes (`app/colaboradores/services/estrutura.py:74-78,102-106`).
- Marca de feriado serializa Posto com `FOR NO KEY UPDATE`, seguida de escrita de vínculo ou transição de chamado em segmentos atômicos distintos (`app/colaboradores/services/feriado_do_posto.py:325-374`).
- Travas internas das regenerações, transições e notas, configuração dos comandos em produção e efeitos observados em produção [nao verificado].

A lista de portas, referências, guardas e lacunas foi encaminhada ao agente principal. Nenhum arquivo foi alterado.

## 20/12 17:02 · sessao 7cfc2ce12439 · MAPA-TRAVAS · leitura · origem=Code

RESUMO: achado | proximo: completar as cadeias de trava pendentes e conferir a inversão envolvendo ContadorPauta | onde: app/pautas/services.py:367-376

## 1. Ordem de travas comprovada

O helper `PerguntaDisputa.trava_na_ordem` adquire as seguintes travas, conforme os argumentos recebidos.

| Ordem | Entidade | Trava | Referência |
|---|---|---|---|
| 0 | MetricaSnapshot, quando solicitado | `select_for_update` | `app/chamados/models.py:3299` |
| 1 | Colaborador | `select_for_update(no_key=True)`, por PK crescente | `app/chamados/models.py:3304` |
| 2 | DisputaSupervisao | `select_for_update`, por PK crescente | `app/chamados/models.py:3313-3316` |
| 3 | ChamadoColaborador | `select_for_update`, por PK crescente | `app/chamados/models.py:3329-3332` |
| 4 | PerguntaDisputa | `select_for_update(of=('self',))`, por PK crescente | `app/chamados/models.py:3336-3339` |

O registro da trava de Colaborador ocorre em `app/chamados/models.py:3305-3306`. A guarda `exigir_colaboradores_travados` consulta esse registro e recusa a escrita se faltar algum dono em `app/chamados/services/trava_do_colaborador.py:92-100`. A função `donos_relidos_sob_a_trava` também confere a existência do dono e entrega Colaborador com Empresa relida em `app/chamados/services/trava_do_colaborador.py:103-123,135-143`.

A consulta de Empresa nesse helper é uma leitura por `select_related`, sem trava explícita sobre Empresa (`app/chamados/services/trava_do_colaborador.py:138`).

## 2. Mapa das portas

Para facilitar a leitura das referências, os nomes dos comandos abaixo são relativos a `app/chamados/management/commands/` ou `app/pautas/management/commands/`, conforme a tabela.

Abreviações das entidades: **C** = Colaborador, **D** = DisputaSupervisao, **Ch** = ChamadoColaborador, **P** = PerguntaDisputa, **CP** = ContadorPauta, **FM** = FechamentoMensal.

As sequências C → D → Ch → P remetem às linhas exatas do helper na seção 1. Nas gravações de FK identificadas, o momento da aquisição da trava sobre o pai permanece [nao verificado].

### Chamados

| Porta | Entidades travadas na ordem observada | Atomic onde | Relê cadastro sob trava? | Efeitos externos | Guarda usada | Cron ou pessoa |
|---|---|---|---|---|---|---|
| `arquivar_competencia_encerrada` | Chama `trava_a_ordem_para_escrever` → UPDATE Ch → INSERT Followup com FK Ch. Ordem interna do helper [nao verificado]. `app/chamados/services/arquivo.py:170-173`, `app/chamados/services/nota.py:88-103` | `arquivar_competencia_encerrada.py:286-299` | **Não.** Empresa, corte e motivo anteriores à trava, `:279-285` | Evento e nota dentro do atomic, `:286-299`. Destino externo [nao verificado] | Autor e idempotência, `arquivo.py:156-169` | Pessoa, `app/config/crons.py:1472-1475` |
| `arquivar_prescritos` | Mesmo serviço de arquivo, repetido para vários Ch no mesmo atomic. Ordenação global do lote [nao verificado]. `arquivar_prescritos.py:91-101`, `arquivo.py:170-173` | Atomic do lote, `:91` | **Não.** Relê filtro de silêncio, `:92-93`, após seleção de status, verbos e resgate, `:49-62` | Evento dentro do atomic, `arquivo.py:173` | Filtro de silêncio e guarda do serviço, `:92-94`, `arquivo.py:156-169` | Cron desligado, `app/config/crons.py:1566` |
| `backfill_decisoes_pergunta` | Todos C → D → P, `:247,261-264`. INSERT DecisaoPergunta com FK P, `app/chamados/models.py:5335`. Retratação subsequente C → D → P, `app/chamados/services/fio.py:1845-1850` | `:240`. Segundo atomic `:618` consta do anexo x_2, corpo [nao verificado] | **Sim**, ramo principal. Empresa, horizonte, competência e mérito, `:268-320,329-350` | Acorda células, `models.py:5354`. Auditoria `:367-377`. Execução efetiva externa [nao verificado] | `exigir_colaboradores_travados`, `models.py:5329`, veto `:286` | Pessoa, execução em produção [nao verificado] |
| `backfill_fio_morto_e4b` | Chamada de `travar_entrega` por Empresa, `:473-474`, trava efetiva [nao verificado]. Todos C, `:327` → D → Ch, `:338-339` → P por ato, `:229`. INSERT Decisão, `models.py:5335`. Fábrica e materialização, `:232-235`. Ordem completa posterior [nao verificado] | `:467`, savepoint `:538` | **Parcial.** Refresh de C, `:476-477`, empresa, competência e replanejamento, `:496-536` | Push silenciado, arquivo de reversão dentro do atomic, `:467-486`. Manipulação de callbacks, `:547-576,594-609` | Universo adquirido, `:343-350`, conferência de SQL/efeitos, `:547-565`, guarda pré-commit, `:586-589`, `exigir_colaboradores_travados` no registro da decisão, `models.py:5329` | Pessoa, execução em produção [nao verificado] | [nao verificado]
| `carimbar_por_batida_coincidente` | Contexto: helper do Ch → UPDATE Ch. Vínculo: helper do Ch → UPDATE Ch incluindo FK CelulaDia. `app/chamados/services/contexto.py:97-104`, `app/chamados/services/vinculos.py:95-101` | `carimbar_por_batida_coincidente.py:96-99` | **Não.** Batida e CelulaDia lidas antes, `:59-86` | Log após atomic, `:100-107` | Checagem de célula nula, `vinculos.py:95-101` | Pessoa, `app/config/crons.py:1419-1424` |
| `consumir_eventos_celula` | Advisory por schema declarado em `:1-6`, wrapper exclusivo `:18-23` → consumidor `:31`. Implementação da trava e demais entidades [nao verificado] | [nao verificado] | [nao verificado] | Consumo de eventos do outbox, `:1-6`, stdout `:32-37` | Exclusividade, `:19-22` | Cron a cada minuto, `:1` |
| `consumir_eventos_celula --semear` | Mesmo wrapper exclusivo, `:18-23` → `semear_eventos_celula`, `:29`. Demais travas [nao verificado] | [nao verificado] | [nao verificado] | stdout, `:29` | Exclusividade, `:19-22` | Pessoa, semeadura única, `:14-15` |
| `encerrar_perguntas_com_fato` | Primeiro laço: UPDATE P, `models.py:4109-4118`. Segundo laço: `Disputa.fechar`, `encerrar_perguntas_com_fato.py:89`. Aquisições internas [nao verificado] | `:68-77,88-91` | **Não**, primeiro laço. Seleção de fato/via, `:31-44`, teste em instância, `models.py:4109-4118` | Evento dentro do atomic, `:68-77` | Predicados de via e fato, `models.py:4109-4118` | Pessoa, `app/config/crons.py:1450-1455` |
| `estoque_l130_instante_sem_texto` | Todos C → D → Ch → P, `:78-82`. Serviço de devolução chamado em `:105`, ordem subsequente [nao verificado] | `:73` | **Sim**, universo e elegibilidade relidos, `:91-102` | Arquivo de reversão antes do atomic, `:61-68` | Comparação de donos/FKs, `:91-96`, elegibilidade, `:97-102`, conferência do lote, `:111-113` | Pessoa, `app/config/crons.py:877-881` |
| `materializar_passivo_validado` | Serviço de reparo, `:113-114`. Sítios de trava localizados em `app/chamados/services/passivo_validado.py:433,521`. Cadeia efetiva [nao verificado] | Ensaio com rollback, `:102-110`. Atomic do apply [nao verificado] | [nao verificado] | Relatório após o serviço, `:117-130` | Ensaio restrito à sombra, `:72-78`. Guardas do apply [nao verificado] | Pessoa, `app/config/crons.py:950-955` |
| `medir_passivo_slot_celula` | SQL `READ ONLY`, `:182-184`. Porta de leitura | `:182`, durable | Inaplicável | TSV, `:225-234` | Transação read-only, `:184` | Invocação [nao verificado] |
| `medir_ramo_slot_celula` | SQL `READ ONLY`, `:264-266`. Porta de leitura | `:264`, durable | Inaplicável | TSV, `:282-285` | Transação read-only, `:266` | Invocação [nao verificado] |
| `migrar_data_evento_dia_do_turno`, ida | Todos C → D → Ch → P, `:397-400`, reentrada `:411-412` → UPDATE P com FK CelulaDia, `fio.py:1367-1378,1105` | `:237,403`, `fio.py:1339` | **Parcial.** Relê pergunta e data, `:413-415`. Empresa vem da fotografia inicial, `:149-150,326-328`. Revalidação do dia da origem condicionada à existência de batida, `:430-435` | Arquivo de reversão dentro da transação, `:278-279`. Outbox da célula antiga, `fio.py:1326,1380` | Veto do grupo, `:416`, dedup, episódio, conversa e resolvedora, `fio.py:1346-1376` | Pessoa, execução em produção [nao verificado] |
| `migrar_data_evento_dia_do_turno`, reversão | Todos C → D → Ch → P, `:517-520`, reentrada `:529-531` → rechaveamento de P, `:559-560` | `:512` | **Sim**, objeto, data e dono relidos, `:525-543`, veto `:549-555` | Outbox e auditoria, `fio.py:1380-1383` | Conferência de escrita original, `:534-539`, FK esperada `:564`, rollback por falha `:568-569` | Pessoa, execução em produção [nao verificado] |
| `nomear_marco_por_lampada` | Helper do Ch → UPDATE Ch/contexto, `contexto.py:97-104` | `nomear_marco_por_lampada.py:107-118` | **Não.** CelulaDia e marcos lidos antes, `:47-87` | Evento dentro do atomic, `:107-118` | Predicado sobre marcos, `:47-87` | Pessoa, `app/config/crons.py:1466-1471` |
| `reatar_beco_folga_ao_limbo` | C → Ch pai, `:110-112` → serviço de limbo, `limbo_folgas.py:231-238` → reentrada C, `fio.py:1177-1186`. Existe ramo subsequente D → Ch → P em `fio.py:1215-1222`, alcance pelo apply [nao verificado] | `:107`, `fio.py:1177` | **Parcial.** Seleção inicial de beco, `:54-68`, releitura de fila, `:113`, refresh na porta interna, `fio.py:1186` | Arquivo de reversão antes do atomic, `:94-99` | Releitura da fila e resolvedora, `:113`, `fio.py:1223-1225` | Pessoa. Apply em produção bloqueado até corte, `app/config/crons.py:922-925` |
| `relavrar_via_i6` | UPDATE P por item, `app/chamados/services/relavra_via.py:127-128`. Travas internas do save [nao verificado] | Atomic do lote, `relavrar_via_i6.py:101-102` | **Não.** Via e destino anteriores ao atomic, `:49-69`, instâncias reaproveitadas em `relavra_via.py:117-138` | Evento dentro do atomic, `relavra_via.py:132-138` | Guarda de trava [nao verificado] | Pessoa, `app/config/crons.py:1498-1502` |
| `validar_classe_a` | C, `:124` → `travar_o_ato_do_plantio`, `validacao.py:756-760` → carimbo P, `:809` → materialização, `:810-819`. Ordem completa [nao verificado] | `validar_classe_a.py:118`, `validacao.py:756` | **Parcial.** Relê pergunta e decisões e reclassifica, `:125-132`. Releitura integral de cadastro [nao verificado] | Materialização/recalcular, `validacao.py:810-819`. Externalização [nao verificado] | Desligamento, resposta, ato, implausibilidade e entrega, `validacao.py:761-804` | Pessoa, `app/config/crons.py:1456-1460` |
| `smoke_chamados` | Escritas de Empresa, Posto e C pelos serviços, `:65-80`, emissão D/P, `:99-105`, criação/transição Ch, `:125-141`. Travas internas [nao verificado] | `:40-46`, rollback | [nao verificado] | [nao verificado] | Recusa banco sem `test` no nome, `:31-36` | Pessoa, `app/config/crons.py:1549`. Produção excluída pelo predicado do comando, `:33-36` |

### Pautas

A gravação comum de Pauta acontece em `app/pautas/services.py:203-208`, seguida da trilha em `:209-210` e da atualização de CP em `:390-395`. A referência ao pai da Pauta é FK em `app/pautas/models.py:101-102`. As âncoras de empresa, colaborador, posto e dia são campos textuais em `app/pautas/models.py:83-87`.

| Porta | Entidades travadas na ordem observada | Atomic onde | Relê cadastro sob trava? | Efeitos externos | Guarda usada | Cron ou pessoa |
|---|---|---|---|---|---|---|
| `lavrar_pautas --apply` | CP `get_or_create` → UPDATE, `app/pautas/services.py:390-395` | Comando sem atomic abrangente, `lavrar_pautas.py:23-52` | **Não.** Alvos pré-lidos, `:24-32`, contagens anteriores ao UPDATE, `services.py:394-395` | stdout, `:38-40` | Sem guarda de Colaborador no serviço, `services.py:382-397` | Cron, `:1-8` |
| `pauta_dia_em_aberto` | INSERT Pauta → CP, repetido para filhas, `services.py:203-208,390-395`. FK Pauta pai, `models.py:101-102` | Comando sem atomic abrangente, `:76-146`. Atomic próprio de `escrever` [nao verificado] | **Não.** Empresa, passivo e dedup, `:96-119` | stdout, `:120-145`, trilha `services.py:209-210,407-411`. `on_commit` [nao verificado] | Dedup, `:107-119`, validações de Pauta, `services.py:180-188` | Pessoa, deploy, `:7-12,67-74` | [nao verificado]
| `pauta_folga_nao_definida_exportada`, escrita | INSERT Pauta → CP → repete para filhas, `:134-140`, `services.py:203-208,390-395` | `:133` | **Não.** Empresa/competência exportada, `:92-93`, dias `:104-105`, nomes `:112`, dedup `:125-131` | JSON de reversão dentro da transação, `:137,142,149-155`. Trilha `services.py:407-411` | Juiz de competência, predicado e dedup, `:92-131`, validações `services.py:180-188` | Pessoa, `:12-21,41-46` |
| `pauta_folga_nao_definida_exportada --reverter` | UPDATE Pauta → CP, `services.py:317-320,390-395` | `services.py:303` | **Não.** Pauta pré-lida, `:56-62`, checagens anteriores ao UPDATE, `services.py:311-316` | stdout, `:64`, trilha `services.py:319` | Autor, feito e cancelado, `services.py:311-316` | Pessoa, `:46-51` |
| `pauta_pago_x_devido_exportada`, escrita | C, `:202` → FM `select_for_update`, `:205` → INSERT Pauta, `:216,220` → CP, `services.py:390-395`. Repete escrita das filhas | `:198` | **Parcial.** Hash e dedup relidos, `:208-215`. C, Empresa, entregue, pago, devido, âncora e filhas pré-lidos, `:102-137,163-172` | JSON antes e dentro do atomic, `:160,226,298-314`. Trilha `services.py:407-411` | Trava de C, `:202`, hash e dedup, `:208-215` | Pessoa, `:23-26,64-71` |
| `pauta_pago_x_devido_exportada --reverter` | UPDATE Pauta → CP, `services.py:317-320,390-395` | `services.py:303` | **Não.** Pauta pré-lida, `:284-293`, checagens `services.py:311-316` | stdout, `:295-296`, trilha `services.py:319` | Marca/schema, `:276-281`, autor, feito e cancelado, `services.py:311-316` | Pessoa, `:71-75` |
| `suporte_hasner --responder [--fechar]` | INSERT Pauta com FK pai → CP, `services.py:203-208,390-395`. Fechamento opcional em chamada separada, `:136` → UPDATE Pauta → CP, `services.py:270-274,390-395` | Atomic de `escrever` [nao verificado]. `marcar_feita`, `services.py:255` | **Não.** Pauta/destino pré-lidos, `:119-125`, âncora reaproveitada, `services.py:215-223` | stdout, `:139-141`, trilha `services.py:209,273,407-411` | Destino, `:122-125`, texto `:129`, remetente e destinatário, `services.py:180,263-266` | Pessoa, `:41-50` |
| `suporte_hasner --feita` | UPDATE Pauta → CP, `services.py:270-274,390-395` | `services.py:255` | **Não.** Pauta pré-lida, `:119-125,145-147`, feito/lido antes do UPDATE, `services.py:267-271` | stdout, `:150`, trilha `services.py:273` | Destinatário, `services.py:263-266` | Pessoa, `:46` |
| `suporte_hasner --instalar` | Empresa ativa lida, `:75` → criação de Setor, `:79`, `app/colaboradores/services/estrutura.py:110` → inclusão em grupo, `:91`. Trava efetiva da FK Empresa [nao verificado] | [nao verificado] | **Não.** Empresa escolhida previamente, `:72-85` | stdout, `:92-94` | Existência de setor, Empresa e grupo, `:72-89` | Pessoa, `:43,59-61` |
| `suporte_hasner --fila` | Leitura de Pautas, `:97-114` | Inaplicável | Inaplicável | stdout, `:97-114` | [nao verificado] | Pessoa, `:97-114` |

## 3. Pares com ordem invertida

**Nenhum ciclo de espera entre duas transações ficou integralmente demonstrado nesta leitura.** A principal lacuna é a cadeia posterior às entradas de materialização e de Pauta do E4B [nao verificado].

| Par de portas | Sequências | Resultado | Alcançáveis simultaneamente em produção? |
|---|---|---|---|
| E4B × cancelamento ou fechamento de Pauta pelos comandos | E4B: CP primeiro, conforme comentário de `app/pautas/services.py:370-371` e trava implementada em `:373-376`. Demais comandos: UPDATE Pauta → CP, `:270-274,317-320,392-395` | Candidato a inversão **CP/Pauta**. Caminho efetivo de E4B de CP até uma Pauta preexistente, com conflito na mesma linha, [nao verificado] | [nao verificado] |
| `reatar_beco_folga_ao_limbo` × portas da ordem completa | Reatar: C → Ch pai, `reatar_beco_folga_ao_limbo.py:110-112`, possível D posterior, `fio.py:1215-1222`. Ordem completa: C → D → Ch → P, `models.py:3304,3315,3331,3338` | Candidato a inversão **Ch/D**. Alcance do ramo posterior pelo apply [nao verificado] | Apply de reatar bloqueado até corte, `app/config/crons.py:922-925` |
| `arquivar_prescritos` × `estoque_l130_instante_sem_texto` | Arquivar percorre chamados no mesmo atomic, com helper de escrita por item, `arquivar_prescritos.py:91-101`, `arquivo.py:170`. Estoque adquire todos C antes de D/Ch/P, `estoque_l130_instante_sem_texto.py:73-82` | Possível aquisição de novo C após Ch anterior. Implementação e universo efetivo da primeira sequência [nao verificado] | Cron de arquivar desligado, `app/config/crons.py:1566`. Execução manual [nao verificado] |
| `relavrar_via_i6` × portas de lote | Relavrar: UPDATE P por item no atomic do lote, `relavrar_via_i6.py:101-102`, `relavra_via.py:127-128`. Lote do estoque: todos C → D → Ch → P, `estoque_l130_instante_sem_texto.py:78-82` | Aquisições internas do save de P e eventual inversão P/C [nao verificado] | [nao verificado] |

A criação de cabeça e filhas de Pauta também intercala INSERT Pauta → CP → INSERT de outra Pauta na mesma transação em `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:133-140` e `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:198-220`. A existência de conflito entre essas inserções e outra transação sobre linhas preexistentes permanece [nao verificado].

## 4. Decisões por dados lidos antes da trava

Os efeitos abaixo são consequências possíveis do código sob alteração concorrente. A ocorrência concreta em produção permanece [nao verificado].

| Porta | Dado potencialmente errado gravado | Evidência |
|---|---|---|
| `arquivar_competencia_encerrada` | Silenciamento motivado por situação de competência desatualizada | `arquivar_competencia_encerrada.py:279-299` |
| `arquivar_prescritos` | Silenciamento de chamado resgatado ou cujo status mudou após seleção | `arquivar_prescritos.py:49-62,91-94` |
| `carimbar_por_batida_coincidente` | CelulaDia incorreta ou contexto antigo sobrescrevendo informação atual | `carimbar_por_batida_coincidente.py:59-99`, `contexto.py:97-104`, `vinculos.py:95-101` |
| `nomear_marco_por_lampada` | Identificação de marco que mudou após a leitura inicial, inclusive sobrescrita de outras chaves do JSON | `nomear_marco_por_lampada.py:47-87,107-118`, `contexto.py:97-104` |
| `encerrar_perguntas_com_fato` | Via de encerramento baseada em fato que mudou ou sobrescrita de decisão posterior | `encerrar_perguntas_com_fato.py:31-44,68-77`, `models.py:4109-4118` |
| `relavrar_via_i6` | Via ou veredito baseados na instância anterior | `relavrar_via_i6.py:49-69,101-102`, `relavra_via.py:117-138` |
| `migrar_data_evento_dia_do_turno`, ida | Veto ou liberação pela Empresa antiga. Data/CelulaDia do turno antigo em pergunta sem batida de origem | `migrar_data_evento_dia_do_turno.py:149-150,326-328,413-435`, `fio.py:1367-1378` |
| `lavrar_pautas` | Contador gravado com contagens anteriores à aquisição da trava pelo UPDATE | `app/pautas/services.py:390-395` |
| `pauta_dia_em_aberto` | Dias, classificação, nomes ou Posto desatualizados no texto. Duplicação por dedup concorrente | `pauta_dia_em_aberto.py:96-119,126-143`, `app/ponto/services/dias_em_aberto.py:104-131` |
| `pauta_folga_nao_definida_exportada` | Pauta correspondente a estado de exportação, classificação ou dias que mudaram. Duplicação por dedup concorrente | `pauta_folga_nao_definida_exportada.py:92-133` |
| `pauta_pago_x_devido_exportada` | Pauta de Empresa anterior, estado de entrega ou valor devido desatualizado, inclusive quando o hash do gravado permanece íntegro | `pauta_pago_x_devido_exportada.py:102-137,163-172,198-215` |
| Reversões de Pauta e fechamento pelo Hasner | Cancelamento ou fechamento baseado em estado anterior de feito, lido ou cancelado | `app/pautas/services.py:263-275,311-321` |
| Resposta pelo Hasner | Resposta com destino ou âncora reaproveitados da Pauta anteriormente lida | `suporte_hasner.py:119-125,133-134`, `app/pautas/services.py:215-223` |

## 5. Portas sem guarda

No sentido específico da guarda de Colaborador, a ausência foi constatada nos seguintes corpos de escrita examinados.

- Escrita de Pauta e respostas, `app/pautas/services.py:176-223`.
- Marcação de feita e cancelamento de Pauta, `app/pautas/services.py:255-321`.
- Atualização do ContadorPauta, `app/pautas/services.py:382-397`.

Essas portas têm validações funcionais de destinatário, autor, texto ou es

[truncado em 20000 de 28104 caracteres]

## 20/12 17:01 · sessao 90593f31831b · MAPA-TRAVAS · leitura · origem=Code

RESUMO: achado | proximo: consolidar os pares invertidos e conferir sua incidência em produção | onde: app/colaboradores/models.py:429-439

## MAPA-TRAVAS — colaboradores

Hash informado `4c2c73a300a90d77f6fb5e2a9665cf974fbfa660`. Leitura parcial, encerrada no oitavo comando.

**Achado principal:** existe ordem explícita para Colaborador → Disputa → Chamado → Pergunta. Entretanto, a geração de matrícula pode adquirir a trava de outro Colaborador depois de o primeiro já estar travado. A composição com os escritores de cadastro permite uma inversão entre duas linhas de Colaborador. `app/chamados/models.py:3304-3338`, `app/colaboradores/models.py:429-439`, `app/colaboradores/services/colaborador.py:84-91`.

### 1. Mapa das portas

Convenções para leitura da tabela:

- **C, D, Ch, P** representam Colaborador, DisputaSupervisao, ChamadoColaborador e PerguntaDisputa. As travas efetivas são adquiridas, respectivamente, em `app/chamados/models.py:3304`, `:3315`, `:3331`, `:3338`.
- C usa `select_for_update(no_key=True)`. `app/chamados/models.py:3304`.
- FK indica uma referência ao pai que pode exigir trava para verificação da integridade referencial. O instante e a modalidade efetivamente empregados pelo banco de produção estão [nao verificado].
- `EscalaColaborador` é a entidade de vínculo examinada nesta leitura. `app/escala/models.py:1007-1010`.

| Porta | Entidades travadas na ordem real | Atomic | Relê cadastro sob trava? | Efeitos externos | Guarda | Origem |
|---|---|---|---|---|---|---|
| `desligar_colaborador` | Agendamento: C → UPDATE C → histórico com FK para C e Posto. Efetivação conforme executor abaixo. `app/colaboradores/views.py:1574`, `app/colaboradores/services/desligamento.py:158-175`, `:201-203` | Executor `desligamento.py:156` | Sim, quanto à situação e intenção. `desligamento.py:159-170` | Conforme executor | `donos_relidos_sob_a_trava`, juiz do desligamento | Pessoa, POST. `app/colaboradores/views.py:1565-1575` |
| `executar_desligamento` | C de todos os donos por PK → D → Ch → P → UPDATE C → usuário → UPDATE vínculo → CelulaDia futura → fechamento de P/D/Ch já travados → histórico com FK C/Posto. `app/colaboradores/services/desligamento.py:158-185`, `:230-262`, `app/colaboradores/services/vinculo.py:669`, `app/ponto/services/cadastro_futuro.py:32` | `desligamento.py:156`, até três tentativas `:154-189` | Sim, dono principal e universo dos chamados. Parcial quanto às demais entidades. `:159-183` | Push DP em `on_commit`. Histórico e auditoria dentro. `:259-269` | Dono relido, juiz, conferência de crescimento do universo e contexto da cascata. `:159-185`, `:227-228` | Serviço público |
| `efetivar_desligamentos_agendados --apply` | Mesma sequência do executor de efetivação, por colaborador. `app/colaboradores/management/commands/efetivar_desligamentos_agendados.py:34-45` | Executor `desligamento.py:156` | Sim. Confere novamente data, motivo e intenção vencida. `desligamento.py:160-170` | Mesmo `on_commit` do executor | Mesmas guardas do executor | Cron cadastrado às 06:06. `app/config/crons.py:481` |
| `reativar_colaborador` | C → UPDATE C inteiro → UPDATE usuário → histórico com FK C/Posto. `app/colaboradores/views.py:1551-1557`, `app/colaboradores/services/colaborador.py:194-200`, `app/colaboradores/services/desligamento.py:321-339` | `desligamento.py:321` | Parcial. Relê somente PK e situação antes de salvar o objeto inteiro. `colaborador.py:195-200` | Trilha e alteração de acesso dentro. Signal de isento em `on_commit`, quando aplicável. `app/core/credenciais.py:114-124`, `app/chamados/signals.py:302-313` | `DesligadoSemReadmissao` | Pessoa |
| `executar_reativacao` | Mesma sequência da view anterior. `app/colaboradores/services/desligamento.py:321-339` | `:321` | Parcial, pela porta `salvar_reativacao` | Conforme linha anterior | Guarda de retorno de desligado. `app/colaboradores/services/colaborador.py:195-200` | Serviço público |
| `Colaborador.save`, sem matrícula | C da maior matrícula elegível → INSERT/UPDATE do objeto. `app/colaboradores/models.py:433-439` | Bloco interno `:429` termina antes do `super().save()` em `:439` | Parcial. Relê maior matrícula após a trava, usando a mesma consulta da faixa. `:436-438` | Signal de isentos após commit. `app/chamados/signals.py:302-313` | Unicidade da matrícula. `models.py:302-305` | Model |
| `Colaborador.save`, com matrícula | UPDATE C existente ou INSERT C novo. FK Empresa/Posto quando aplicável. `app/colaboradores/models.py:321-322`, `:415-439` | Dependente do chamador | Não. Usa atributos do objeto, inclusive para decidir onboarding. `:418-426` | Signal de isentos em `on_commit`. `app/chamados/signals.py:313` | Normalização de CPF. `models.py:416-417` | Model |
| `gravar` | Com `situacao`: C explícito → UPDATE C. Sem `situacao`: UPDATE C, sujeito ao ramo de matrícula do model. `app/colaboradores/services/colaborador.py:126-136`, `app/colaboradores/models.py:427-439` | `colaborador.py:107`, `:131` somente com situação | Parcial com situação. Não nos demais campos. `:84-91`, `:126-136` | Signal conforme o model | Campos autorizados e, quando aplicável, `DesligadoSemReadmissao`. `:110-115`, `:134` | Serviço público |
| `salvar_campos` | Mesma ordem condicional de `gravar`. `app/colaboradores/services/colaborador.py:140-148` | `:145` | Parcial com situação. Não nos demais campos | Signal conforme o model | Mesmas guardas de `gravar` | Serviço público |
| `salvar_inteiro` | C alvo → eventual C da maior matrícula → UPDATE C inteiro. `app/colaboradores/services/colaborador.py:159-160`, `app/colaboradores/models.py:429-439` | `colaborador.py:159` | Parcial, somente a guarda de situação consulta o banco. `:84-91` | Signal conforme o model | `DesligadoSemReadmissao` | Serviço público |
| `salvar_reativacao` | C alvo → eventual C da maior matrícula → UPDATE C inteiro. `app/colaboradores/services/colaborador.py:193-200`, `app/colaboradores/models.py:429-439` | `colaborador.py:193` | Parcial, PK e situação | Signal conforme o model | Exige desligado gravado e destino ativo. `:195-199` | Serviço público |
| `atualizar_em_lote` | Com situação: C do lote, PK crescente → UPDATE das linhas selecionadas. Sem situação: UPDATE diretamente, ordem física [nao verificado]. `app/colaboradores/services/colaborador.py:164-181` | `:174`, quando escreve situação | Parcial com situação. Sem situação, nenhuma releitura explícita | UPDATE sem signal. `:165` | Campos autorizados, proíbe posto e protege retorno de desligado | Serviço público |
| `criar_colaborador` | INSERT C, passando pela geração de matrícula quando necessária, e FKs Empresa/Posto. `app/colaboradores/services/colaborador.py:204-206`, `app/colaboradores/models.py:321-322`, `:427-439` | Depende do chamador | Parcial quanto à matrícula | Signal conforme o model | Unicidade e normalização no model | Serviço público |
| `admitir_colaborador` | INSERT usuário → C da maior matrícula → INSERT novo C, FK Empresa/Posto. Depois, UPDATE de códigos e histórico quando aplicáveis. `app/colaboradores/views.py:1291-1341` | `:1292`, bloco de criação | Parcial quanto à matrícula | Histórico subsequente à criação. Signal em `on_commit` | Validações e unicidade. `:1278-1289` | Pessoa |
| `editar_colaborador` | C → eventual C da matrícula → UPDATE C inteiro → UPDATE usuário se CPF mudou. `app/colaboradores/views.py:1458-1464` | `:1460` | Parcial, situação | Signal conforme o model. Efeito de armazenamento de foto [nao verificado] | Guarda de `salvar_inteiro` | Pessoa |
| `vincular_posto` | C → UPDATE C inteiro → histórico com FK Posto/C. `app/colaboradores/views.py:376-379` | `:376` | Parcial, situação. Posto anterior vem da leitura inicial. `:349-370` | Histórico dentro | Guarda de `salvar_inteiro` | Pessoa |
| `transferir_posto` | C → UPDATE C inteiro, incluindo empresa e posto → histórico com FK Posto/C. `app/colaboradores/views.py:1514-1528` | `:1514` | Parcial, situação. Empresa e posto lidos antes em `:1496-1513` | Histórico dentro | Guarda de `salvar_inteiro` | Pessoa |
| `posto_add_colab` | UPDATE C → histórico com FK C/Posto, com ramo eventual da matrícula antes do UPDATE. `app/colaboradores/views.py:708-718` | `:708` | Não. `:701-706` | Histórico dentro | Autorização da view e campos permitidos. `:695`, `app/colaboradores/services/colaborador.py:129` | Pessoa |
| `posto_remove_colab` | UPDATE C → histórico com FK C/Posto, com ramo eventual da matrícula. `app/colaboradores/views.py:735-743` | `:735` | Não. Pertencimento ao posto conferido em `:732` | Histórico dentro | Autorização da view e campos permitidos | Pessoa |
| `Empresa.save` | INSERT/UPDATE Empresa. `app/colaboradores/models.py:172-175` | Dependente do chamador | Não | [nao verificado] | Normalização CNPJ | Model |
| `form_empresa` | INSERT/UPDATE Empresa pela estrutura. `app/colaboradores/views.py:575-595`, `app/colaboradores/services/estrutura.py:13-22` | Sem bloco local nas funções examinadas | Não | [nao verificado] | Validações de formulário, regime e CNPJ. `views.py:562-585` | Pessoa |
| `criar_empresa` | INSERT Empresa. `app/colaboradores/services/estrutura.py:13-15` | Dependente do chamador | Não aplicável à linha nova | [nao verificado] | Normalização no model | Serviço público |
| `atualizar_empresa` | UPDATE Empresa inteiro. `app/colaboradores/services/estrutura.py:18-22` | Dependente do chamador | Não | [nao verificado] | Normalização no model | Serviço público |
| `normalizar_cnpj_empresa` | UPDATE Empresa direto. `app/colaboradores/services/estrutura.py:25-28` | Dependente do chamador | Não | [nao verificado] | [nao verificado] | Serviço de comando |
| `form_posto` | INSERT Posto e FK Empresa, ou UPDATE Posto → revalidação síncrona de chamados → eventual regeneração de células pela troca de município. `app/colaboradores/views.py:927-932`, `app/colaboradores/services/estrutura.py:67-78`, `app/colaboradores/signals.py:49-82` | Atualização em `estrutura.py:66` | Parcial. Município anterior lido antes do UPDATE. `:73-77` | Reavaliação geofence em `on_commit`. `app/ponto/signals.py:331-346` | Proibição de editar marca de feriado por essa porta. `estrutura.py:70-72` | Pessoa |
| `criar_posto` | INSERT Posto → FK Empresa. `app/colaboradores/services/estrutura.py:43-45`, `app/colaboradores/models.py:221` | Dependente do chamador | Não aplicável à linha nova | Geofence em `on_commit`; signal de revalidação retorna se criado. `app/colaboradores/signals.py:58-59`, `app/ponto/signals.py:346` | [nao verificado] | Serviço público |
| `atualizar_posto` | UPDATE Posto → C/D/Ch/P da revalidação, quando ativa → eventual regeneração de células. `app/colaboradores/services/estrutura.py:73-78`, `app/chamados/models.py:2516-2525`, `app/colaboradores/services/vinculo.py:989-998` | `estrutura.py:66` | Parcial | Geofence em `on_commit`; revalidação síncrona | Recusa marca de feriado no dict | Serviço público |
| `toggle_posto` | UPDATE Posto → possível revalidação de chamados em transação própria do receiver. `app/colaboradores/views.py:950-960`, `app/colaboradores/services/estrutura.py:81-85` | Sem atomic local demonstrado; receiver abre em `app/chamados/models.py:2516` | Não. Contagem de ativos anterior ao UPDATE. `views.py:950-953` | Geofence em `on_commit` | Contagem de ativos e autorização | Pessoa |
| `definir_municipio_posto` | UPDATE Posto → releitura Posto → regeneração de CelulaDia. `app/colaboradores/services/estrutura.py:96-103`, `app/colaboradores/services/vinculo.py:989-998` | `estrutura.py:94` | Parcial. Município anterior lido antes do UPDATE | Efeitos da regeneração | [nao verificado] quanto à guarda de ordem | Comando backfill. `app/colaboradores/management/commands/backfill_municipio_posto.py:90` |
| `aplicar_marca` | Posto `FOR NO KEY UPDATE` → UPDATE Posto ou, em outros segmentos, Posto → chamado ou vínculo → regeneração. `app/colaboradores/services/feriado_do_posto.py:325-374` | Por segmento, `:325`, `:347`, `:365` | Sim para marca do posto. `:326`, `:348`, `:366` | Signal de Posto; transição com pauta quando aplicável | Relê marca, recusa autor/motivo ausentes. `:315-329` | Serviço público |
| Signal `posto_post_save_revalida_disputas` | Se chamado sob atomic de edição: Posto já travado → C → D → Ch → P, repetido por disputa. `app/colaboradores/signals.py:49-82`, `app/chamados/models.py:2516-2525` | Atomic da remoção de motivo, acrescido do atomic externo quando existente | Parcial. Relê disputa; fato originário vem do signal. `chamados/models.py:2525-2534` | Síncrono | Motivo presente e disputa aberta | Signal |
| Signal `_isentos_post_save_colaborador` | Após commit, porta de silêncio chama `trava_a_ordem_para_escrever` antes do UPDATE Ch. `app/chamados/signals.py:302-313`, `app/chamados/services/arquivo.py:170-172` | `app/chamados/services/silencio_isentos.py:41` | Parcial. Seleciona isentos atuais em `:25-31`; releitura sob trava [nao verificado] | `on_commit` | Autor e idempotência. `arquivo.py:156-164` | Signal |
| Signal `batida_marca_onboarding` | UPDATE C via `gravar`, eventual trava de matrícula. `app/colaboradores/signals.py:87-102`, `app/colaboradores/models.py:427-439` | Dependente da transação da batida, [nao verificado] | Não. Usa `instance.colaborador`. `signals.py:97-100` | Signal síncrono | Condições de onboarding; nenhuma guarda explícita de C nessa escrita | Batida de chão |
| Signal `device_marca_onboarding` | UPDATE C via `gravar`, eventual trava de matrícula. `app/colaboradores/signals.py:105-119` | Dependente do chamador | Não | Signal síncrono | Condição de onboarding | Pareamento de aparelho |

### 2. Travas adicionais alcançadas pelo desligamento

| Entidade | Comportamento comprovado |
|---|---|
| Vínculo | UPDATE de `ativa=False, data_fim=data_fim` após travar C/D/Ch/P. O UPDATE contém o predicado `data_inicio__lte=data_fim`. `app/colaboradores/services/vinculo.py:669`, `:890-893` |
| CelulaDia | Seleção das futuras geradas com `select_for_update`, em ordem de colaborador e data, após o UPDATE do vínculo. `app/colaboradores/services/vinculo.py:687-692`, `app/ponto/services/cadastro_futuro.py:31-32`, `:52-65` |
| Empresa | O dono é relido com `select_related('empresa')`. Essa consulta é uma leitura simples. `app/chamados/services/trava_do_colaborador.py:135-142` |
| Posto | O histórico referencia Posto. O executor também usa o posto do dono relido. `app/colaboradores/models.py:570-576`, `app/colaboradores/services/desligamento.py:259-260` |
| Pauta/ContadorPauta | Quando a transição coleta recusas ancoradas, adquire ContadorPauta DP → advisory por âncora ordenada → INSERT Pauta → UPDATE contador. `app/chamados/services/fecho_runtime.py:130-143`, `app/pautas/services.py:373-395`. Ocorrência desse ramo durante desligamento [nao verificado]. |
| Ausencia e FechamentoMensal | A regeneração alcança outras portas de ponto. A sequência integral de escritas nessas entidades durante o desligamento permanece [nao verificado]. |

## (a) Pares de portas com ordem invertida

### A1. Colaborador × Colaborador — geração de matrícula

**Inversão demonstrável pelo código.**

Considere um colaborador A existente, sem matrícula, e um colaborador B com a maior matrícula válida.

- `editar_colaborador` / `salvar_inteiro`: **C(A) → C(B)**. Primeiro a guarda trava A, depois `Colaborador.save` trava B para obter a matrícula. `app/colaboradores/services/colaborador.py:159-160`, `app/colaboradores/models.py:429-438`.
- `posto_add_colab`: **C(B) → UPDATE C(A)**. A escrita somente de posto dispensa a trava explícita de A na porta `gravar`, passa pelo mesmo ramo de matrícula e grava A posteriormente. O atomic externo mantém a trava de B. `app/colaboradores/views.py:708-718`, `app/colaboradores/services/colaborador.py:130-136`, `app/colaboradores/models.py:429-439`.

As duas portas podem ser acionadas por pessoas sobre o mesmo colaborador. As respectivas funções aceitam essa identidade por PK. `app/colaboradores/views.py:702`, `:1353`.

Existência de colaboradores sem matrícula e ocorrência simultânea desse par em produção [nao verificado].

### A2. Posto × Colaborador

- `form_posto`: **UPDATE Posto → C → D → Ch → P**, através do signal síncrono de revalidação. `app/colaboradores/services/estrutura.py:66-78`, `app/colaboradores/signals.py:49-82`, `app/chamados/models.py:2516-2525`.
- `executar_desligamento` / `transferir_posto`: **C → histórico com FK Posto**. `app/colaboradores/services/desligamento.py:158`, `:259-260`, `app/colaboradores/views.py:1514-1528`, `app/colaboradores/models.py:573-576`.

A ordem das entidades é invertida. A incompatibilidade das modalidades de trava precisa ser distinguida. O código de aplicação da marca do posto já usa `no_key=True` expressamente para preservar a compatibilidade com o KEY SHARE da FK. `app/colaboradores/services/feriado_do_posto.py:321-326`.

As portas existem em caminhos operacionais concorrentes. Ocorrência de espera circular entre elas em produção [nao verificado].

### A3. Colaborador × Disputa em revalidação de vários donos

- `executar_desligamento`: **todos os C → todos os D → todos os Ch → todos os P**. `app/colaboradores/services/desligamento.py:157-183`.
- `form_posto` com múltiplas disputas: pode manter **C₁ → D₁ → Ch₁ → P₁ → C₂** dentro da transação externa, porque o receiver percorre disputas e executa a remoção individualmente. `app/colaboradores/services/estrutura.py:66-78`, `app/colaboradores/signals.py:71-82`, `app/chamados/models.py:2516-2525`.

Há possibilidade de inversão quando o universo do desligamento incluir os donos e disputas alcançados pela revalidação. Interseção real desses universos e concorrência em produção [nao verificado].

### A4. Colaborador × Vínculo

- Desligamento: **C → vínculo**, por UPDATE de vigência. `app/colaboradores/services/desligamento.py:158`, `:232`, `app/colaboradores/services/vinculo.py:669`.
- Propagação de feriado: **Posto → UPDATE vínculo → regeneração que, havendo cobrança, solicita C**. `app/colaboradores/services/feriado_do_posto.py:365-374`, `app/colaboradores/services/vinculo.py:930`, `:943-947`, `app/ponto/portas/celula.py:267-279`.

**Par candidato.** Falta confirmar se o segundo caminho já possui C antes do UPDATE do vínculo. A inversão completa e a concorrência efetiva ficam [nao verificado].

### A5. Colaborador × CelulaDia

O desligamento tem a ordem **C → vínculo → CelulaDia futura**. `app/colaboradores/services/desligamento.py:158`, `app/colaboradores/services/vinculo.py:669`, `:687-692`, `app/ponto/services/cadastro_futuro.py:32`.

A regeneração futura adquire CelulaDia antes de chamar a porta de regeneração. Contudo, a aquisição explícita de C nessa porta depende de cobrança envolvendo dia até hoje. O suplemento do desligamento trabalha com `data__gt=hoje`. `app/ponto/services/cadastro_futuro.py:25-32`, `:52-65`, `app/ponto/portas/celula.py:264-279`.

O caminho inverso completo permanece [nao verificado].

### A6. ORDEM-GLOBAL-CONTADORPAUTA

- Agrupamento de recusas: **ContadorPauta → advisory de âncora → Pauta**. `app/chamados/services/fecho_runtime.py:130-143`, `app/pautas/services.py:373-376`.
- Escrita ordinária: **INSERT Pauta → UPDATE ContadorPauta**. `app/pautas/services.py:175`, `:207-216`, `:390-395`.

Existe inversão na ordem das entidades. A Pauta ordinária é uma linha nova, portanto falta demonstrar conflito circular sobre as mesmas linhas. Ocorrência em produção [nao verificado].

## (b) Portas que podem decidir por cadastro anterior à trava

| Porta | Dado que pode ficar incorreto |
|---|---|
| `executar_reativacao` | Empresa, posto, campos pessoais e demais atributos de uma instância antiga podem ser regravados pelo save inteiro, apesar da situação devidamente conferida. `app/colaboradores/services/colaborador.py:195-200` |
| `editar_colaborador`, `vincular_posto`, `transferir_posto` | O save inteiro guarda a situação contra retorno indevido, mas pode repor outros atributos alterados concorrentemente. `app/colaboradores/services/colaborador.py:84-91`, `:159-160` |
| `transferir_posto` | Empresa do posto de destino e d

[truncado em 20000 de 28697 caracteres]

## 20/12 17:00 · sessao b3ce572ac8ea · MAPA-TRAVAS · leitura · origem=Code

RESUMO: achado | proximo: fechar a ordem das travas descendentes de cadastro_futuro e das pautas do fechamento | onde: app/ponto/services/cadastro_futuro.py:54-66

## 1. Mapa de travas

**Achado principal:** o fechamento mensal possui um ramo que trava Empresa → Colaborador → FechamentoMensal. A regeneração do cadastro futuro começa travando CelulaDia, antes de consultar os vínculos donos dos dias. A existência de uma ordem global entre essas entidades permanece [nao verificado]. (`app/ponto/services/fechamento.py:1106-1194`, `app/ponto/services/cadastro_futuro.py:31-66`)

### Convenções da tabela

- **E** = Empresa, **C** = Colaborador, **V** = VinculoEscala (`EscalaColaborador`), **CD** = CelulaDia, **FM** = FechamentoMensal.
- **S4U** = `select_for_update`.
- **M** = sequência da porta `recalcular_fechamento_mes`, detalhada na primeira linha.
- **CF** = sequência da porta `regenerar_futuras_do_cadastro`, detalhada na seção de cadastro futuro.
- **NV** = [nao verificado].
- `fechamento.py` e `cadastro_futuro.py` referem-se aos arquivos de `app/ponto/services/`.

### Fechamento mensal e seus escritores

| Porta | Entidades travadas na ordem real | Atomic | Relê cadastro sob trava? | Efeitos | Guarda | Cron/pessoa |
|---|---|---|---|---|---|---|
| **M — `recalcular_fechamento_mes`** | No lote guardado, E em ordem crescente (`fechamento.py:773-791`; `app/folha/export.py:611-613`). No ramo guardado, E → C (`fechamento.py:1106-1132`; `app/chamados/models.py:3304-3306`). FM por S4U no ramo `avisar_dp` (`fechamento.py:1186-1194`); demais casos por `get_or_create`, `save` ou UPDATE (`:1198-1200`, `:1385`, `:1405-1435`). | `:1104`, `:1191`, `:1500` | Parcial. Confere empresa do C em `:1133-1138`; insumos vêm de `:749-877`. | DiaPago dentro do atomic (`:1441-1491`); pautas DP previstas no mesmo atomic (`:677-679`), ordem concreta NV. | Competência guardada e exportação (`:773-791`, `:1106-1138`); estado do FM (`:1436-1440`). | Serviço público |
| `recalcular_fechamento_frota` | M, repetido por empresa conforme chamadas em `fechamento.py:569-583`. Travas anteriores NV. | M | M | M | M | Serviço público |
| `aprovar_lote` | FM por UPDATE dos abertos (`fechamento.py:1624-1630`). | Externo NV | Não (`:1621-1630`) | UPDATE no próprio ato (`:1624-1630`) | Estado aberto (`:1624-1626`) | Serviço público |
| `aprovar` | FM por `save` no ramo exportado (`fechamento.py:1639-1643`); UPDATE no outro ramo (`:1651-1654`). | `:1650`, para o segundo ramo | Não. Empresa consultada antes (`:1639`). | Gravação síncrona (`:1643`, `:1651-1654`). | Exportação; condição de estado; recusa se nenhuma linha atualizada (`:1639`, `:1651-1660`). | Serviço público |
| `reabrir_lote` | FM por UPDATE (`fechamento.py:1664-1666`). | Externo NV | Não (`:1664-1666`) | Síncrono (`:1666`) | Guarda de C ausente no corpo (`:1664-1666`). | Serviço público |
| `reabrir` | FM por `save(update_fields=...)` (`fechamento.py:1669-1674`). | Externo NV | Não (`:1669-1674`) | Síncrono (`:1674`) | `FechamentoMensal.save` verifica estado (`app/ponto/models.py:501-508`). | Serviço público |
| `restaurar_previsto_exato` → `_repor_previsto_da_regen` | UPDATE FM (`fechamento.py:1686-1695`). Travas anteriores da REGEN NV. | Externo NV | Não na função auxiliar (`:1686-1695`). | Síncrono (`:1695`). | Universo e identidade do chamador (`:1682-1683`, `:1692-1693`). | Serviço |
| `restaurar_fechamento` | FM S4U `of=('self',)` → UPDATE FM (`fechamento.py:1741`, `:1749`). Descendência da publicação NV. | `:1739` | Parcial. Relê C relacionado e exportação sem travar C/E (`:1741-1745`). | `_publicar_movimento_exportado` dentro do atomic (`:1750-1751`); log depois (`:1752-1754`). | Campos, motivo e competência guardada (`:1719-1729`). | Serviço público |
| `trancar_periodo` | PeriodoFechado `get_or_create`/`save` → disparo de chamados (`fechamento.py:1767-1778`, `:1784-1787`). Travas dos chamados NV. | Externo NV | Não (`:1759-1788`) | Disparo síncrono com captura de falha (`:1784-1787`). | Estado do período (`:1767-1778`) | Pessoa, parâmetro `por` |
| `reabrir_periodo` | PeriodoFechado por `save` → reabertura da fila → FM por UPDATE (`fechamento.py:1800`, `:1804-1807`, `:1808-1811`). | Sem novo atomic próprio (`:1794`) | Não (`:1791-1811`) | Reabertura síncrona da fila (`:1804-1807`). | Estado do período e FM aprovado (`:1791-1811`) | Pessoa, parâmetro `por` |
| `invalidar_previsto` | FM por UPDATE (`fechamento.py:2019`). | `:2014` | Não. Consulta de guarda sem trava E/C (`:2015-2017`). | `previsto_em=NULL` no ato (`:2019`). | Exportação/competência guardada (`:2015-2017`). | Serviço de escala (`:2008`) |
| `invalidar_fechamento` | FM por UPDATE (`fechamento.py:2063-2069`). | `:2057`, `:2060` | Não. Competências derivadas da empresa do objeto recebido (`:1976`, `:2057-2058`). | Invalidação síncrona, captura e log de erro (`:2063-2069`, `:2076-2080`). | Guarda de exportação (`:2061-2062`). | Serviço público |
| `recalcular_por_evento`, serializado | E → C (`fechamento.py:2324-2325`; `app/folha/export.py:611-613`; `app/chamados/models.py:3304-3306`) → M (`fechamento.py:2263-2264`). | `:2322`, depois M | Sim para C/E (`:2326-2328`); insumos conferidos em `:2258-2260`. | `on_commit` (`:2279-2284`); captura de falhas (`:2273-2287`). | Empresa trocada, conferência de insumos e guardas de M (`:2327-2328`, `:2258-2264`). | Evento de batida/célula (`:2217-2218`) |
| `recalcular_por_evento`, sem serialização | M. Objeto recebido através de `nullcontext` (`fechamento.py:2249-2250`, `:2263-2264`). | M | Não (`:2249-2253`). | `on_commit` (`:2279-2284`). | Guardas de M | Serviço público |
| `recalcular_por_evento`, `no_atomic_do_ato` | M, sob transação do chamador (`fechamento.py:2226-2238`). Travas anteriores NV. | Do ato | Não no corpo desse ramo (`:2226-2238`). | Callback no ato; falha propagada (`:2231-2238`). | Guardas de M | Serviço público |
| `lavrar_efeito_mensal_no_ato` | E/C adquiridos pelo chamador segundo contrato da função (`fechamento.py:2291`) → M (`:2304-2306`). | Do chamador | Não no corpo (`:2290-2307`). | Dentro do ato (`:2304-2306`). | Mesma pessoa/competência, exportação e período trancado (`:2294-2302`). | Serviço público |
| `recalcular_na_revisao` | E → C → Batida, conforme contrato do chamador (`fechamento.py:2337-2340`) → M (`:2357`). | Do ato | Sim. Relê C/E (`:2349-2350`). | Síncrono, falha desfaz revisão (`:2337-2340`, `:2357`). | Competência exportada (`:2352-2356`). | Revisão administrativa |
| `apagar_em_ensaio` | DELETE FM (`fechamento.py:2177-2181`); cascatas NV. | Externo NV | Não aplicável | DELETE no ato (`:2181`) | `exigir_banco_de_ensaio` (`:2177-2181`) | Ensaio; implementação da restrição NV |

**Detalhe importante:** a chamada de `PerguntaDisputa.trava_na_ordem` em `fechamento.py:1132` está dentro do ramo `if grava and (mes, ano) in GUARDA_COMPETENCIA`, em `:1106`. A chamada recebe apenas o PK do colaborador. Nesse formato, a trava adquirida é a de C, pois as travas de Disputa, Chamado e Pergunta dependem dos argumentos opcionais (`app/chamados/models.py:3293-3340`).

### Chamadores do fechamento identificados

As referências M e às demais portas remetem às sequências de travas acima. Travas próprias adicionais dos chamadores estão indicadas quando verificadas.

| Porta | Ordem | Atomic | Relê? | Efeitos | Guarda | Cron/pessoa |
|---|---|---|---|---|---|---|
| View de recálculo (`app/ponto/views.py:1278`) | M | M | M | M | M | Pessoa |
| View de aprovação em lote (`app/ponto/views.py:1388-1393`) | Aprovação FM → tranca do período quando acionada | Externo NV | NV | Síncronos (`:1388-1393`) | FM aberto (`:1388`) | Pessoa |
| View de reabertura em lote (`app/ponto/views.py:1449`) | `reabrir_lote` | NV | NV | UPDATE | NV | Pessoa |
| View de aprovação individual (`app/ponto/views.py:1532-1541`) | `aprovar` | NV | Classificação anterior à escrita | Síncrono | Travas de aprovação (`:1532-1539`) | Pessoa |
| View `reabrir_periodo` (`app/ponto/views.py:1546-1574`) | `reabrir_periodo` | NV | Consulta período antes (`:1566`) | Log posterior (`:1570-1573`) | Permissão, motivo e período (`:1550`, `:1561-1568`) | Pessoa |
| Lote de justificativas (`app/ponto/views.py:1784-1798`) | `travar_origem_antes` NV → Justificativa S4U (`:1786`) → FM UPDATE por `invalidar_fechamento` | `:1784` | Relê justificativa (`:1786`); C/E NV | Invalidação no ato (`:1797-1798`) | Justificativa pendente (`:1786`) | Pessoa |
| Batida de chão, efeito mensal (`app/ponto/registro_batida.py:267-277`) | Ramo serializado de `recalcular_por_evento` | Do callback | Sim no callback | `on_commit`; proteção inclusive contra falha de import (`:244-251`) | Conferências do callback | Evento |
| `anotar` Batida (`app/ponto/registro_batida.py:375-388`) | Batida salva (`:380`) → efeito mensal serializado | Atomic anterior NV | NV | Efeito após commit | NV | Serviço |
| `retratar_batida` (`app/ponto/registro_batida.py:392-401`) | `anotar` → efeito mensal | Conforme `anotar` | Relê a linha conforme contrato (`:395-396`) | `on_commit` | Idempotência documentada (`:395-397`) | Serviço |
| `restaurar_batida` (`app/ponto/registro_batida.py:404-420`) | E → C → Batida declarados pelo chamador (`:407-410`) → revisão mensal (`:419`) | Do ato | Sim no recálculo | Dentro do ato | Batida retratada (`:415`) | Administração |
| `apagar` Batida (`app/ponto/registro_batida.py:424-450`) | C (`:434`, `app/chamados/models.py:3304-3306`) → Batida S4U (`:435`) → DELETE (`:442`); após commit E → C → M (`:446-447`) | `:433` | Relê Batida (`:435`); C/E no callback | Efeito mensal após commit | Existência da linha (`:436-437`) | Serviço |
| Comando `recalcular_fechamento --apply` (`app/ponto/management/commands/recalcular_fechamento.py:121-132`) | M | M | M | M | `--apply`, guardas de M | Comando |
| Comando `simular_folha`, ramo gravador (`app/folha/management/commands/simular_folha.py:122-123`) | M | M | M | M | M | Comando |
| Reconciliador (`app/chamados/reconciliador.py:1760`) | M; travas anteriores NV | NV | NV | NV | NV | Serviço |
| Foto E4b (`app/chamados/services/foto_e4b.py:78`) | `lavrar_efeito_mensal_no_ato` | Do chamador NV | NV | Dentro do ato | Guardas da porta | Serviço |
| Validação de folga (`app/chamados/services/validacao.py:636`) | `recalcular_por_evento` | NV | NV | Conforme ramo | NV | NV |
| Outra validação (`app/chamados/services/validacao.py:820`) | `recalcular_por_evento` | NV | NV | Conforme ramo | NV | NV |
| Decisão HE (`app/ponto/portas/he.py:250`) | `recalcular_por_evento` | NV | NV | Conforme ramo | NV | NV |
| Revogação HE (`app/ponto/portas/he.py:549`) | `recalcular_por_evento` | NV | NV | Conforme ramo | NV | NV |
| REGEN exportada (`app/ponto/portas/regen_exportada.py:286`) | M; travas anteriores NV | NV | NV | NV | NV | Serviço |
| Invalidação por célula (`app/ponto/portas/celula.py:132`) | `invalidar_fechamento` | NV | NV | Síncrono | Guarda da competência | Serviço |
| Efeito por célula (`app/ponto/portas/celula.py:1411`) | Ramo serializado → E → C → M | Callback | Sim no callback | `on_commit` | Guarda do callback | Serviço |
| Lavra de célula (`app/ponto/portas/celula.py:1577`) | Ramo serializado → E → C → M | Callback | Sim no callback | `on_commit` | Guarda do callback | Serviço |
| Ausência (`app/ponto/services/ausencia.py:273`) | `invalidar_fechamento` | NV | NV | Síncrono | Guarda da competência | Serviço |
| Justificativa (`app/ponto/services/justificativa.py:406`) | `invalidar_fechamento` | NV | NV | Síncrono | Guarda da competência | Serviço |
| Justificativa (`app/ponto/services/justificativa.py:737`) | `invalidar_fechamento` | NV | NV | Síncrono | Guarda da competência | Serviço |
| Signal de escala (`app/escala/signals.py:146`) | `invalidar_previsto` | NV | NV | NV | Guarda da competência | Signal |

Cron efetivamente instalado, frequência, identidade do processo e execução concorrente em produção: [nao verificado].

### Cadastro futuro e seus chamadores

| Porta | Entidades travadas na ordem real | Atomic | Relê cadastro sob trava? | Efeitos | Guarda | Cron/pessoa |
|---|---|---|---|---|---|---|
| `alcance_celulas_geradas(travar=True)` | CD S4U por `(colaborador_id, data)` (`cadastro_futuro.py:23-33`), sem JOIN (`:11-17`). | `:31`, `savepoint=False` | Relê CD | Nenhum efeito externo no corpo (`:8-35`). | Origem gerada e data futura (`:23-29`). | Serviço público |
| **CF — `regenerar_futuras_do_cadastro`** | CD (`cadastro_futuro.py:31-33`, `:54-57`) → consulta de V donos (`:58-62`) → porta `regenerar_celulas_vinculo` (`:64-66`), travas descendentes NV. | `:52` | Parcial. Donos consultados depois da trava CD se `substitui_dono=False`; instância `ec` original continua em uso. | Descendência NV | Origem/data/dono (`:23-29`, `:58-62`). | Serviço público |
| `regenerar_futuras_por_feriado` | Seleciona células e vínculos → CF por grupo (`cadastro_futuro.py:81-96`). | CF por grupo | Parcial. V pré-carregado em `:81-92`; CF confere dono. | `recalculo=False` (`:94-96`); demais efeitos NV. | Data futura e dono (`:78`, `:94-96`, `:58-62`). | Serviço público |
| Feriado `post_save` (`app/core/signals.py:28-36`) | Feriado já salvo → regeneração por feriado → CF | CF | Parcial | Síncrono (`:35-36`) | Datas afetadas | Signal |
| Feriado `post_delete` (`app/core/signals.py:39-43`) | Feriado removido → regeneração por feriado → CF | CF | Parcial | Síncrono (`:43`) | Data afetada | Signal |
| Signal de vigência (`app/escala/signals.py:34-83`) | V já salvo → regeneração retroativa (`:69-78`) → CF (`:80-83`). Travas da retroativa NV. | Externo NV; CF | Não relê dono em CF (`substitui_dono=True`, `:83`). | Síncrono (`:69-83`). | Mudança de vigência (`:54-63`). | Signal |
| Signal de âncora (`app/escala/signals.py:131-132`) | CF; anteriores NV | CF | NV | NV | NV | Signal |
| Alteração de tipo (`app/escala/services/cadastro_tipo.py:365-372`) | CF, travas anteriores NV | NV | NV | NV | NV | Serviço |
| Geração de folgas (`app/escala/folgas.py:292-313`) | CF, travas anteriores NV | NV | NV | NV | NV | Serviço |
| Geração de folgas (`app/escala/folgas.py:391-418`) | CF, travas anteriores NV | NV | NV | NV | NV | Serviço |
| Geração de folgas (`app/escala/folgas.py:663-688`) | CD S4U (`:671`) → CF (`:688`). | NV | NV | NV | NV | Serviço |
| Escritor de vínculo (`app/colaboradores/services/vinculo.py:363-364`) | CF; travas anteriores NV | NV | NV | NV | NV | Serviço |
| Escritor de vínculo (`app/colaboradores/services/vinculo.py:685-690`) | CF; travas anteriores NV | NV | NV | NV | NV | Serviço |
| Escritor de vínculo (`app/colaboradores/services/vinculo.py:777-778`) | CF; travas anteriores NV | NV | NV | NV | NV | Serviço |
| Regeneração por vínculo (`app/colaboradores/services/vinculo.py:948-952`) | CF; anteriores NV | CF | NV | NV | NV | Serviço |
| `reavaliar_pela_troca_de_municipio` (`app/colaboradores/services/vinculo.py:962-998`) | Leitura de V do posto (`:989-994`) → CF (`:995-998`). | CF | Parcial | `recalculo=False` (`:995-998`) | Cobertura/ dono (`:991-994`; `cadastro_futuro.py:58-62`) | Serviço |
| `reverter_para_snapshot` (`app/colaboradores/services/vinculo.py:1039-1073`) | V S4U (`:1056-1057`) → CD S4U (`:1061-1062`) → DELETE/UPDATE V (`:1065-1068`) → CF (`:1071`). | `:1053` | Relê vínculos (`:1070`); CF substitui dono (`:1071`). | Agenda mensal (`:1072-1073`); mecanismo NV. | Recusa célula editada (`:1063-1064`). | Serviço |
| Comando `corrigir_escala_retroativa` (`app/colaboradores/management/commands/corrigir_escala_retroativa.py:194-245`) | CREATE/UPDATE V (`app/colaboradores/services/vinculo.py:1005-1018`) → regeneração retroativa (`:229-239` do comando) → CF (`:242-245`). | NV | NV | NV | Piso da regeneração (`:225-234`) | Comando |

**FKs:** a prova dos pontos de aquisição de travas de pai por FK, incluindo CREATE de FM, V, CD e pautas, ficou [nao verificado]. Os pontos de escrita identificados estão nas tabelas. A ordem não pode ser completada apenas pelas chamadas de `save` e `get_or_create`.

## (a) Pares de portas com ordem invertida

**Nenhum par integralmente invertido foi comprovado nesta parte da leitura.** Os seguintes cruzamentos estão abertos.

| Portas confrontadas | Sequência da primeira | Sequência da segunda | Inversão e simultaneidade |
|---|---|---|---|
| Snapshot × cadastro futuro | V → CD (`vinculo.py:1056-1062`) | CD → leitura de V (`cadastro_futuro.py:54-62`) | A leitura de V não comprova aquisição de trava. Trava posterior de V e simultaneidade em produção [nao verificado]. |
| Fechamento por evento × cadastro futuro | E → C → M (`fechamento.py:2324-2325`, `:2263-2264`) | CD → regeneração descendente (`cadastro_futuro.py:54-66`) | CD → C e C → CD precisam de prova adicional. Simultaneidade [nao verificado]. |
| Fechamento exportado × restauração | E → C → FM (`fechamento.py:1106-1194`) | FM → publicação (`fechamento.py:1741-1751`) | Eventual retorno a E/C pela publicação [nao verificado]. |
| Fechamento × reabertura de período | FM e possíveis pautas (`fechamento.py:1192`, `:677-679`) | PeriodoFechado → fila → FM (`fechamento.py:1800-1811`) | Travas efetivas de chamados e Pauta/ContadorPauta [nao verificado]. |

Há uma proteção explícita da ordem E → C no ramo guardado do fechamento. O código verifica as travas previamente registradas antes de tentar a entrega da Empresa (`fechamento.py:1111-1138`).

## (b) Decisões tomadas com cadastro anterior à trava

| Porta | Leitura anterior | Possível dado gravado incorretamente |
|---|---|---|
| Recálculo mensal direto | Universo, empresa, posto, feriados, células, janela, batidas e ausências (`fechamento.py:749-877`). | Mensal ou DiaPago calculado com insumos anteriores a uma alteração. A eficácia de toda revalidação do escritor permanece [nao verificado]. |
| Cadastro futuro | `ec` recebido; relê os donos, mas envia o mesmo `ec` (`cadastro_futuro.py:54-66`). | CD regenerada com atributos anteriores do vínculo. Campos concretos afetados [nao verificado]. |
| Feriado | Seleção de células e vínculos anterior às travas de CF (`cadastro_futuro.py:81-96`). | Universo desatualizado de células a regenerar. |
| Mudança de vigência | Vigência anterior consultada no `pre_save` (`app/escala/signals.py:18-31`); CF substitui dono (`:80-83`). | Seleção de células baseada em vigência anterior. Ocorrência efetiva [nao verificado]. |
| Troca de município | Vínculos e cobertura consultados previamente (`vinculo.py:989-994`). | Universo de regeneração incompatível com cadastro alterado concorrentemente. |
| Aprovação individual | Empresa/exportação consultadas antes da escrita (`fechamento.py:1639-1643`). | Escolha do ramo incorreta e possível sobrescrita de campos pelo `save()` integral com instância antiga. |
| Invalidação de previsto | Guarda consultada sem trava E/C (`fechamento.py:2015-2019`). | Carimbo de previsto invalidado durante uma entrega concorrente. A própria função registra essa corrida em `:2010`. |
| Invalidação de fechamento | Competência calculada pela empresa do objeto recebido (`fechamento.py:1976`, `:2057-2058`). | `derivado_em` invalidado na competência errada, sobrevivendo o carimbo da correta (`:2063-2069`). |
| Evento sem serialização | Objeto anterior no `nullcontext` (`fechamento.py:2249-2253`). | Recálculo de competência determinada por cadastro antigo. |
| Restauração de fechamento | FM travado, C/E sem trava correspondente durante consulta de exportação (`fechamento.py:1741-1751`). | Restauração de campos com decisão de publicação baseada em entrega ou empresa anterior. |

Esses efeitos são possibilidades decorrentes dos caminhos de código citados. Ocorrências reais, colaboradores afetados, dias e dinheiro exportado incorretamente [nao verificado].

## (c) Portas sem guarda

A ausência de guarda geral de ordem deve ser distinguida das guardas de estado, competência e propriedade.

- `reabrir_lote` executa UPDATE direto sobre o queryset recebido (`fechamento.py:1664-1666`).
- `alcance_celulas_geradas` e CF possuem filtros de origem, data e dono, sem `exigir_colaboradores_travados` no corpo (`cadastro_futuro.py:8-6

[truncado em 20000 de 26765 caracteres]

_5812 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
