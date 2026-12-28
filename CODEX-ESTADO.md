# CODEX-ESTADO

> Ultima resposta processada: **28/12/2026 10:19** · publicado em **28/12/2026 10:20** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 28/12 10:19 · sessao 7ce16aa72d9a · EVENTO-PRESO-PELA-CONVERSA · verificador · origem=Code

RESUMO: bloqueia 1 | fila 2 | commit 0eeda51c557ae9da203b8b8a41dbf60400f8522f | proximo: corrigir a reentrega no reuso da pergunta | onde: app/chamados/models.py:3630

**1. Comportamento do evento**

- Conversa sozinha, aguardando decisão humana: baixa o evento, preserva o chamado. A decisão emite novo evento. `app/chamados/reconciliador.py:1842`, `app/chamados/models.py:5361`
- Conversa com relógio, cobrança órfã, marco pendente ou dia não encerrado: retém. O consumidor repete a avaliação a cada minuto até cessarem os impedimentos. `app/ponto/supra_juiz.py:698`, `app/config/crons.py:446`
- Vários chamados no grupo: basta um impedimento que exija reentrega para reter o lote inteiro. `app/chamados/reconciliador.py:1842`
- Várias perguntas no mesmo chamado: basta uma ainda depender de decisão humana para permitir a baixa, desde que a conversa seja o único impedimento. Se todas tiverem decisões adiantadas, retém até o relógio alcançá-las. `app/chamados/reconciliador.py:1843`

**2. BLOQUEIO — perda do aviso ao reutilizar pergunta com destino em outro dia**

- O juiz admite que uma pergunta do dia D resolva um chamado do dia D+1 quando a jornada atravessa a meia-noite. `app/chamados/juizes.py:2629`
- Considere esse chamado antigo impedido exclusivamente pela resposta pendente. A mudança baixa seu evento de D+1. `app/chamados/reconciliador.py:1842`
- A porta de produção `PerguntaDisputa.abrir`, chamada pelo emissor, pode reutilizar a pergunta e transferir seu destino para outro chamado do dia D. `app/chamados/services/disputa_emissao.py:471`, `app/chamados/models.py:3664`
- O reuso captura somente a célula anterior da **pergunta**, deixando de capturar a célula do **chamado-destino anterior**. O receiver acorda os destinos posteriores à transferência. Assim, nenhum desses dois caminhos emite para D+1. `app/chamados/models.py:3630,3674`, `app/chamados/signals.py:291`, `app/chamados/models.py:4025`
- A passada seguinte restringe o CSF aos dias do lote. Um chamado de intervalo sem lastro aceso pode escapar também das demais varreduras. Antes da alteração, seu evento continuaria pendente. `app/chamados/reconciliador.py:1822,1837,303,1911`, `app/ponto/services/lastro.py:488`
- O comando diário `supra_juiz --executar` pode resgatá-lo dentro da janela examinada. A reentrega pelo outbox ficou descoberta. `app/ponto/management/commands/supra_juiz.py:84,219`
- RED faltante: baixar D+1, reutilizar a pergunta pela porta `abrir`, exigir evento novo para D+1 e retirada única. Ocorrência desse cenário nos 617 eventos [nao verificado].

**Demais portas**

- Central, Resolver e fio convergem em `validar_pergunta`, cuja validação chama `registrar`. `app/chamados/views_cobrar.py:240`, `app/chamados/views_resolver.py:411`, `app/chamados/services/fio.py:1011`, `app/chamados/services/validacao.py:177,854`
- Aplicativo e comando de validação também chegam ao escritor que emite. `app/api/views.py:2604`, `app/chamados/services/disputa_emissao.py:1736`, `app/chamados/management/commands/validar_classe_a.py:132`
- Pergunta retirada ou unida: retratação/identidade gera ato ou save que acorda a célula. `app/chamados/models.py:2564,3990`, `app/chamados/services/fio.py:2008`
- Transferência normal pelo fio captura os destinos anteriores e posteriores. Transferência direta entre disputas por porta de produção [nao verificado]. `app/chamados/services/fio.py:1410,1420`
- Reabertura consulta a premissa e pode ressuscitar perguntas. O retorno a vivo de chamado de turno também emite evento. `app/chamados/models.py:1453,1557,1793`, `app/chamados/signals.py:215`
- Desligamento suprime eventos das perguntas alcançadas porque a própria cascata encerra perguntas, disputas e chamados. `app/chamados/models.py:5358`, `app/colaboradores/services/desligamento.py:235`
- Regeneração: o evento sobrevive à troca de célula e o consumidor relê pelo dia. A reescrita emite pela porta existente. `app/escala/models.py:2139`, `app/chamados/reconciliador.py:1822`, `app/ponto/portas/celula.py:1771`

**3. Estoque de 28/12**

A baixa esperada das dez pessoas depende de haver conversa exclusivamente humana e nenhuma retenção adicional do lote. Relógio, órfã, marco, dia não encerrado, ato adiantado, falhas e teto das perguntas órfãs preservam eventos pendentes. `app/chamados/reconciliador.py:1727,1798,1842`. Divisão dos 617 por impedimento e quantidade residual [nao verificado].

**4. Concorrência**

O comando possui advisory lock por schema. A leitura ocorre sob trava do colaborador. A baixa atualiza exclusivamente os PKs selecionados anteriormente, enquanto uma decisão insere outro evento, no mesmo atomic do ato. A baixa do lote antigo não consome o aviso novo. `app/chamados/reconciliador.py:1557,1700,1724`, `app/chamados/models.py:5333,5361`, `app/ponto/portas/celula.py:1737`

**5. Leitura sem `agora`**

- Reduz toda a sequência de atos, incluindo passivo sintetizado, por instante e PK. Usa texto e materialização da projeção. A resposta deve ter instante e texto, sem validação nem materialização, inclusive em competência trancada. `app/chamados/models.py:5031,5056,5157,2110`
- Sem instante: reavaliação de feriados, cobertura e comandos de detecção/reparo leem o estado integral. `app/chamados/services/feriado_reavaliar.py:50`, `app/ponto/services/cobertura.py:126,326`, `app/ponto/management/commands/detectar_intervalo_ausente.py:141`, `detectar_ausencias.py:863`, `curar_residuo_bug115.py:157`, `reconciliar_fantasmas.py:263`
- Com instante: CSF, premissa morta, silêncio, triagem, cartório e lastro leem o estado no corte do ato. `app/ponto/supra_juiz.py:714`, `app/chamados/reconciliador.py:1936`, `app/chamados/services/silencio_ausencia.py:102`, `app/ponto/services/triagem_batida.py:614`, `app/ponto/services/cartorio.py:1146,1876,1905`, `app/ponto/services/lastro.py:234,375,499`
- Os gates também aceitam os dois modos via `**corte`. `app/chamados/models.py:767`, `app/chamados/reconciliador.py:1305`

**6. Contadores**

- `adiados` e `falhas` são impressos pelo comando. O tabuleiro registra duração e código de saída. Os alarmes consultam pendentes, mortos e resíduos por suas próprias autoridades. `app/chamados/management/commands/consumir_eventos_celula.py:31`, `bin/cron_run.sh:13`, `app/chamados/management/commands/reconciliar_chamados.py:115,138`
- **Fila 1 — dono: manutenção do comando.** A expressão “adiado pelo teto” continua imprecisa para os demais impedimentos. `app/chamados/management/commands/consumir_eventos_celula.py:35`

**7. Custo**

Uma consulta adicional por grupo com conversa isolada, compartilhada entre chamados enquanto o memo permanecer válido. No pior caso de invalidações sucessivas, até uma consulta adicional por chamado com conversa isolada. Medição efetiva [nao verificado]. `app/ponto/supra_juiz.py:736,780,792`, `app/chamados/juizes.py:1287`

**8. Testes** [nao verificado]

- As três alterações posteriores são coerentes: expectativa de baixa, filtro pela célula pertinente e constante fornecida ao dublê. O teste sem banco continua exigindo preservação do chamado. `app/ponto/tests/test_e4b_c5_sem_banco.py:1408`, `app/chamados/tests/test_evento_preso_pela_conversa.py:21`, `app/ponto/tests/test_os6_turno_aberto_saida.py:535`
- E3/E5 e E6 também passam com a retenção antiga, isoladamente. E1 e E7 exigem efetivamente a baixa nova. `app/ponto/tests/test_e4b_c5_sem_banco.py:362`, `app/chamados/tests/test_evento_preso_pela_conversa.py:30,61,74,77`
- **Fila 2 — dono: testes E4B.** Faltam testemunhas específicas para conversa mais marco pendente e dia não encerrado. `app/ponto/tests/test_e4b_c5_sem_banco.py:362`, `app/ponto/supra_juiz.py:698`
- A constante nova tem escritor e leitor. Código de produto novo sem uso não identificado. `app/ponto/supra_juiz.py:675,715`, `app/chamados/reconciliador.py:1842`

**9. Padrão e lei**

A alteração modifica a política de baixa do Transactional Outbox existente. L-001, L-002, L-007 e L-130 protegem a origem, autoridade única, escritor e predicado de resposta. O contrato de atomicidade do outbox exige corrigir também o aviso perdido no reuso. `app/docs/LEIS.md:59,60,65,153`, `app/docs/CORTES.md:727`

Certificação dos oito defeitos, identidade Git independente da cópia e efeito em produção [nao verificado].

## 28/12 10:19 · sessao c119628e18f1 · CHAMADOS-NAO-LIDO-FORA-DA-TELA · verificador · origem=Code

RESUMO: achado | bloqueia 1 | fila 0 | commit c74c2ec6b3769af80615511c47ee34a7ef024bca | proximo: conferir a cópia da junção | onde: app/chamados/views_cobrar.py:63

1. **Isenção correta.** A porta aceita somente `pessoa`, `sistema` ou nulo. Nenhum escritor encontrado grava fala nessa coluna (app/chamados/services/nota.py:90-95).
2. **Bloqueante.** A cópia ainda contém duas gravações, ambas com origem `sistema` (app/chamados/views_cobrar.py:63-65,147-149). A unificação em `_cobrar_pessoa` e a preservação dos dois lados permanecem [nao verificado]. A dúvida bloqueia (CLAUDE.md:170).
3. A única coluna acrescentada pela migração 0064 está inventariada (app/chamados/migrations/0064_origem_mensagem_dp.py:8-14, bin/sombra_regras_pessoais.py:188).

O selo e o mutante apresentados confirmam a eficácia da isenção (x_3_prova.txt:1-5). Identidade do commit da cópia [nao verificado]. [nao verificado]

## 28/12 10:19 · sessao 62fd60c6cb82 · PILHA-DA-BATIDA-RECALCULO-INLINE · censo · origem=Code

RESUMO: achado | perguntas de lei 0 | proximo: construir os dois lotes com RED primeiro | onde: app/relatorios/cartao_pela_celula.py:255

## 1. Lista fechada

B2, B3, B4, B5 e B6 procedem. O reaproveitamento do mapa, autorizado em B7, também entra. A pergunta única permanece `conta_pendente`, inclusive para pedidos esgotados e de regeneração. app/ponto/services/conta_pendente.py:8,48-73; app/docs/CORTES.md:2244.

### B2 — Medida das contas esgotadas

| Origem | Mudança |
|---|---|
| app/relatorios/cartao_pela_celula.py:221 — `divergencia` | Para a conta esgotada, comparar a apuração atual com o mensal gravado, usando o mapeamento de rubricas existente. |
| app/relatorios/management/commands/cartao_x_txt_divergentes.py:63-78 — `handle` | Continuar excluindo recuperáveis e entregar ao comparador o estado já consultado e o instante da medida. |
| app/ponto/services/fechamento.py:2326 — `fechamento_lido` | Autoridade existente a utilizar em leitura. Dispensa alteração neste arquivo. |

O defeito está confirmado. `_ler_folha` entrega o gravado enquanto houver pendência de qualquer estado. `divergencia` compara esse resumo com o próprio gravado. A quinta falha recupera a pessoa para o universo, mas pode deixar a comparação cega. app/relatorios/cartao_pela_celula.py:69-83,255-278.

### B3 — Os dois alcances da medida

| Origem | Mudança |
|---|---|
| app/folha/porta_export.py:538,709,744 — `medir` | `contas_chegando` passa a contar todos os IDs recuperáveis da empresa, inclusive sem mensal e sem `DiaPago`. |
| app/relatorios/management/commands/cartao_x_txt_divergentes.py:55-87 — `handle` | Publicar `contas_chegando_competencia`, abrangendo as empresas ativas da competência. |
| app/folha/porta_export.py:719-724,775-809 — `medir` | Receber o segundo contador e declarar os dois alcances. |
| app/folha/porta_export.py:821-839 — `lavrar` | Gravar os dois números no detalhe do mesmo carimbo. |
| app/folha/porta_export.py:1464-1468 — `bloco_do_estado` | Entregar os dois números da tentativa vigente. Carimbo antigo sem o segundo número conserva essa ausência. |
| app/templates/folha/_estado_da_porta.html:1 | Exibir a quantidade da empresa e a quantidade da competência inteira, com os respectivos alcances. |
| app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:142-154 — `handle` | Registrar o novo contador em `DA_COMPETENCIA`, evitando multiplicá-lo pelo número de empresas. |

**Achado adicional de B3:** o selo soma automaticamente contadores novos. O próprio código exige declarar os que pertencem à competência inteira. app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:142-154.

### B4 — Aprovação em lote

| Origem | Mudança |
|---|---|
| app/ponto/views.py:1299-1338 — `aprovar_fechamento` | No lote da competência inteira, carregar o juiz pelo alcance da empresa, abrangendo também as pessoas ausentes de `_fechs`. Repassar o mapa ao classificador. |
| app/ponto/views.py:1361-1387,1411-1434 — `aprovar_fechamento` | Incorporar os nomes das pendentes sem mensal antes das saídas antecipadas. Conservar os nomes quando houver outros impedimentos e apresentar os nomes das novas pendências descobertas pelo escritor. |

A seleção explícita continua limitada às pessoas selecionadas. A conferência sob trava continua em `aprovar_lote` e `trancar_periodo`. app/ponto/views.py:1316-1318; app/ponto/services/fechamento.py:1658-1688,1820-1840.

### B5 — Leitores que ainda precisam de correção

| Leitor | Função de origem e sítio | Resultado exigido |
|---|---|---|
| Validação do TXT em PDF | `gerar_pdf_validacao_bytes`, app/folha/validacao_pdf.py:65-66,105-115 | Rubricas gravadas e referência existentes, acompanhadas da marca junto à pessoa. |
| Retidos em PDF | `gerar_pdf_retidos_bytes`, app/folha/retidos_pdf.py:94-105 | Pessoa marcada, coluna de quantidade de dias vazia, motivo e porta de ação disponíveis. |
| Retidos na prévia HTML | `preview_exportacao`, app/folha/views.py:537-549 | A mesma apresentação da pessoa retida no PDF. Hoje o aviso geral existe, mas a linha conserva sua quantidade. |
| Raio-X do export | `raiox_export`, app/folha/views.py:777-815 | Marca também na linha da pessoa. Preservação dos motivos, datas e evidências de retenção. |
| Prévia de propostas | `previa_proposta`, app/folha/views.py:884-895,940-957 | Quantidade de dias da linha pendente em branco no HTML e CSV. Preservar a classificação e as propostas existentes. |
| Pendências do espelho | `pendencias_espelho_view`, app/relatorios/views_pend.py:88-96; app/templates/relatorios/pendencias_espelho.html:50 | Contador de pessoas pendentes, marca e quantidade de dias vazia na linha. |
| Pendências de cadastro | `pendencias_cadastro_view`, app/relatorios/views_pend.py:75-85; app/templates/relatorios/pendencias_cadastro.html:50 | A mesma projeção para as pessoas pendentes presentes neste relatório. |
| Espelho individual e do gestor | `espelho_do_colab`, app/ponto/services/espelho.py:1436-1446; app/templates/ponto/espelho.html:40-68 | Marca abrangendo também noturnas, extras e demais totais do bloco mensal. |
| Calendário e gaveta | `contexto_calendario`, app/colaboradores/services/calendario.py:1024-1045; app/templates/colaboradores/partials/_calendario_grade.html:179-221 | Marca também no resumo do período quando ele inclui dia lavrado pendente. |
| Auditoria de espelhos em HTML | `dataset_furos` e `furos_espelho`, app/relatorios/furos.py:147-196; app/relatorios/views.py:1651-1676; app/templates/relatorios/furos.html:20,45 | Contador separado e marca no cartão da pessoa, sem publicar a quantidade irregular como número dela enquanto pendente. O calendário diário conserva a sua leitura. |
| Auditoria de espelhos em PDF | `_card_flow`, app/relatorios/furos_pdf.py:74 | Receber a mesma marca do cartão HTML e omitir a quantidade irregular da pessoa pendente. |
| Rescisão, demonstrativo individual | `posicao`, app/folha/services/rescisao.py:117-120; app/templates/folha/_rescisao_posicao.html:30-39,52-54 | Marca cobrindo também extras, abonos e colunas diárias do demonstrativo. |
| Cartão e PDF individual | `_build_story`, app/relatorios/pdf_espelho.py:452-495,522-529,698-723 | A marca do cabeçalho deve qualificar todo o resumo, inclusive o saldo mensal. A marca diária continua junto da linha lavrada. |

Os leitores adicionais confirmados são a prévia HTML de retidos, a prévia de propostas, pendências de cadastro, o resumo do calendário, a auditoria de espelhos e as parcelas da posição de rescisão. app/folha/views.py:537,940; app/templates/relatorios/pendencias_cadastro.html:50; app/templates/colaboradores/partials/_calendario_grade.html:183; app/relatorios/furos_pdf.py:74; app/templates/folha/_rescisao_posicao.html:32.

### B6 — Gestão de HE

| Origem | Mudança |
|---|---|
| app/ponto/services/gestao_he.py:234,259-273 — `enriquecer` | Receber o alcance empresa/competência da abertura. Incluir as pessoas pendentes ausentes da fotografia, inclusive quando a fotografia inteira faltar. |
| app/ponto/services/gestao_he.py:379-403 — `enriquecer` | Projeção marcada da pessoa. Quantidades de apresentação vazias, exclusão das somas financeiras e da ordenação por número. Preservar os dias e decisões necessários aos atos. |
| app/ponto/views.py:815 — `gestao_he_pdf` | Entregar o alcance ao produtor compartilhado. |
| app/ponto/views.py:831-864 — `_story` | Mesmo universo da tela, inclusive quando o retrato faltar. Linha pendente sem as quantidades de dias, decisões e minutos. |
| app/ponto/views.py:970-986 — `gestao_he` | Entregar empresa, competência e instante da abertura ao produtor. |
| app/templates/ponto/gestao_he.html:37-61,98-130,223-224 | Mostrar pessoas pendentes mesmo sem fotografia. Retirar os números e a tira quantitativa da linha resumida pendente. Conservar o acesso aos dias e às decisões existentes. |

`itens_sem_decisao` continua lendo os dias da fotografia e as decisões pela mesma autoridade. A inclusão de uma pessoa sem fotografia produz uma linha de apresentação, sem inventar dias ou decisões. app/ponto/services/gestao_he.py:407-444.

O contador de dias que podem receber uma decisão continua sendo uma informação operacional necessária aos atos coletivos e ao atalho da Central. app/ponto/services/gestao_he.py:469-533; app/templates/ponto/gestao_he.html:61-83.

---

## 2. Reconferência dos demais leitores

Leitores já alcançados pela marca, considerados na lista de regressão:

| Leitor | Conferência |
|---|---|
| Espelho dentro do app | Página servida pelo mesmo espelho, recebendo a correção do template compartilhado. app/api/painel_do_app.py:44; app/templates/ponto/espelho.html:40. |
| Dia lavrado, inclusive zero | A projeção distingue existência da linha e valor zero. app/ponto/services/espelho.py:178-188. |
| Dia sem lavratura | Usa `horas_do_dia` e o rótulo `sem apuração ainda`. app/ponto/services/espelho.py:178-186. |
| PDF individual, avulso, chamado e lote | Já passam pelo coletor e gerador compartilhados. app/relatorios/services.py:72,110,267; app/relatorios/pdf_espelho.py:176,365. |
| Fechamento e paginação | Linha sem número e marca. app/ponto/services/fechamento_lista.py:122-146; app/templates/ponto/_fech_linha.html:49-54. |
| Painel lateral de fechamento | Marca em lugar do mensal numérico. app/ponto/views.py:1028; app/templates/ponto/partials/painel_fechamento.html:27. |
| Retrato e Folha nova | Incluem pessoa sem fotografia. app/folha/retrato_folha.py:155-168; app/folha/views_retrato.py:211-214; app/folha/views_gestao.py:68-103. |
| Retrato PDF e Raio-X | Número retirado da apresentação. app/folha/views_retrato.py:475-497,580-597. |
| Horas do mês, HTML e CSV | Linha pendente sem valores financeiros. app/relatorios/views.py:65-86,119-146. |
| Inconsistências, HTML e CSV | Linha marcada e valores vazios. app/relatorios/views.py:192-217. |
| Extrato parcial | Linha sem número e exclusão da soma. app/relatorios/views.py:606-658. |
| Ranking de furos, HTML e PDF | Marca nas linhas e exclusão numérica anterior às pílulas. A correção adicional de x_3 está presente. app/relatorios/views.py:1754-1768,1797-1807. |
| Ranking de HE e mensageria | HE e posição vazias, pendentes contadas fora do limite do ranking. app/folha/services/ranking_he.py:134-197; app/api/views_mensageria.py:1657. |
| Apuração individual por mensageria | Retorna marca antes da leitura numérica. app/folha/services/ranking_he.py:238-245. |
| Ficha do copiloto | Transporta a marca junto aos totais do resumo. app/colaboradores/services/ficha.py:199-213. |
| Detalhe 360 | Marca em lugar da HE mensal. app/colaboradores/services/detalhe.py:120-124; app/templates/colaboradores/detalhe.html:48. |
| Fio da pessoa | Inclui inclusive competência corrente pendente sem mensal. app/inteligencia/resumo.py:48-54; app/templates/chamados/fio_colaborador.html:52. |
| Dashboard supervisor | Pessoa sem mensal incluída e números ocultados. app/core/views.py:429-454; app/templates/core/dashboard_supervisor.html:115-123. |
| Inteligência, JSON e PDF | Pendentes excluídas do agregado, com números nulos nas linhas detalhadas. app/inteligencia/views.py:54-82,397-418,595. |
| Prévia de autorização de HE | Marca presente, com a evidência do ato preservada. app/ponto/services/autorizacao_he_periodo.py:329-332; app/templates/ponto/gestao_he_periodo_previa.html:21. |

**Outro achado de apresentação:** a ordenação comum transforma campo numérico vazio em zero. Corrigir a comparação dos vazios na ordenação, conservando a distinção entre zero lavrado e ausência de número. app/static/js/hasner-table.js:194-196,210-214.

### Ficam fora pelo contrato

- Holerite publicado e seu download. app/api/views.py:1181,1215.
- TXT já gerado e sua tradução em PDF. app/folha/views.py:681,980.
- Aplicativo nativo e apresentação do JSON nativo. A página servida pelo servidor continua dentro do alcance. app/api/views.py:1314,1328,1578,1664; app/api/painel_do_app.py:44.
- Contadores de fatos independentes da conta mensal, como registros de batidas, ausências cadastradas e tarefas efetivamente pendentes de decisão. app/templates/colaboradores/partials/_drawer_diagnostico.html:29-30; app/relatorios/views.py:224-259; app/ponto/services/gestao_he.py:469-533.

O alcance dessas exclusões decorre de x_1, **O que cada tela mostra enquanto isso**, aprovado em app/docs/CORTES.md:2244,2246.

## 3. O jeito único

### Transporte da marca

- Autoridade da pendência: `conta_pendente`, que entrega o mapa `(colaborador_id, mes, ano) → RECUPERAVEL/ESGOTADA`. app/ponto/services/conta_pendente.py:4-13.
- Autoridade da apresentação: `marca_da_conta()`, com `conta_chegando` para texto, PDF e JSON, e `marca_conta` para HTML. app/ponto/services/espelho.py:145-150.
- Para intervalos, reutilizar `conta_no_intervalo`. Para dia individual, reutilizar `conta_do_dia`. app/ponto/services/espelho.py:169-188.
- Nas apresentações do TXT que já receberam `travas_aprovacao`, reutilizar `contas_dos_itens`. Isso custa zero novas perguntas ao banco. app/folha/previa.py:29-31; app/folha/export.py:961-974.
- Em relatórios e listas, projetar os campos numéricos como ausentes, preservando internamente os fatos que alimentam as decisões. O Retrato já oferece esse padrão. app/folha/retrato_folha.py:155-168.

### Cura mínima de B2

A correção cabe no comparador existente e na sua chamada pelo comando.

Em `divergencia`, receber o estado e o instante. Se o estado for `ESGOTADA`, ler `fechamento_lido`, passar o resultado pelo `_totais_do_fechamento` e usar esse dicionário como a primeira ponta da comparação. A segunda ponta continua usando `fe_gravado`. A comparação por rubrica permanece a existente. app/ponto/services/fechamento.py:2326-2333; app/relatorios/cartao_pela_celula.py:87,255-282.

Caso a apuração atual não responda, a medida deve acusar a impossibilidade de comparar pelo caminho de erro existente. app/folha/porta_export.py:725-730.

Assim `_ler_folha` continua mostrando o gravado com a marca. A apuração mensal continua sendo uma só. app/relatorios/cartao_pela_celula.py:69-83; app/ponto/services/fechamento.py:2326-2333.

---

## 4. Brief para o construtor

### LOTE 1 — B2, B3 e transporte do mapa na medida

**ARQUIVOS**

Produto

- app/relatorios/cartao_pela_celula.py:221
- app/relatorios/management/commands/cartao_x_txt_divergentes.py:55
- app/relatorios/pdf_espelho.py:316
- app/folha/porta_export.py:538
- app/templates/folha/_estado_da_porta.html:1
- app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:142

Testes [nao verificado]

- app/folha/tests/test_porta_conta_pendente.py:35
- app/folha/tests/test_porta_do_export.py:589
- app/folha/tests/test_he_retem_so_o_colab.py:115
- app/ponto/tests/test_ramo2b_porta_7a_testemunha.py:24
- app/relatorios/tests/test_selo_leitores_no_mesmo_numero.py:176
- app/relatorios/tests/test_o48_passo3_cartao_le_online.py:122

**Implementação**

1. Acrescentar ao comparador a leitura da apuração atual somente para o estado esgotado, reaproveitando o mapeamento de rubricas. app/relatorios/cartao_pela_celula.py:255-282.
2. Contar recuperáveis da empresa pelo mapa e cadastro vigente, independentemente das linhas financeiras existentes. Manter a exclusão dos laços estruturais. app/folha/porta_export.py:538-566,699-744.
3. Publicar no comando o contador da competência inteira, com o alcance das empresas ativas. Transportar esse resultado até o carimbo, o estado da porta e o somador. app/relatorios/management/commands/cartao_x_txt_divergentes.py:55-87; app/folha/porta_export.py:719,830,1464; app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:148.
4. Passar `contas=pendencias` para `espelho_do_colab` e para `_coletar_dados_espelho_mes`. Este último ganha o argumento e o entrega ao coletor que já o aceita. app/folha/porta_export.py:560,569; app/relatorios/management/commands/cartao_x_txt_divergentes.py:73; app/relatorios/pdf_espelho.py:176,239-244,316-326.

**RED e defeitos literais**

| RED — dado, ato, esperado | Defeito literal a plantar |
|---|---|
| Mensal com 2h de HE, escala e batidas que pela regra resultam em 3h, pedido com cinco falhas. Executar a medida real. Esperado: uma divergência de 1h, cartão ainda com 2h e marca. app/folha/tests/test_porta_conta_pendente.py:35; app/relatorios/tests/test_o48_passo3_cartao_le_online.py:122. | Remover o ramo `ESGOTADA` de `divergencia`, deixando o resumo de apresentação como primeira ponta. |
| Mesmo cenário com pedido recuperável. Esperado: pessoa fora da medida de divergência. Após baixa, comparação normal. app/folha/tests/test_porta_conta_pendente.py:50. | `== RECUPERAVEL` → `== ESGOTADA`. |
| Empresa A com uma recuperável sem mensal/DiaPago, outra recuperável com mensal e uma esgotada. Empresa B ativa com uma recuperável. Medir A. Esperado: `contas_chegando=2`, competência inteira `=3`. app/folha/tests/test_porta_conta_pendente.py:50. | Restabelecer `len(excluidos)` formado apenas pelos dois universos com dado financeiro. |
| A mesma pendência com dois pedidos. Esperado: contar uma pessoa. app/folha/tests/test_porta_conta_pendente.py:23-30. | Trocar o conjunto de IDs pela quantidade de pedidos. |
| Carimbo concluído com contadores 2 e 3. Abrir a porta. Esperado: os dois números com alcance escrito e vinculados à tentativa. app/folha/tests/test_porta_do_export.py:589. | Omitir a chave da competência em `lavrar` ou entregar o contador da empresa nos dois campos. |
| Somador recebe a mesma quantidade global 3 das duas empresas. Esperado: quantidade global 3, sem participar das divergências. app/relatorios/tests/test_selo_leitores_no_mesmo_numero.py:176. | Retirar `contas_chegando_competencia` de `DA_COMPETENCIA`. |
| Medida com 1 e 300 pessoas. Espelho e PDF recebem o mesmo mapa e instante. app/folha/tests/test_porta_conta_pendente.py:32-49. | Remover `contas=pendencias` em cada chamada, individualmente. |

No primeiro RED, a montagem das batidas deve produzir efetivamente as 3h pela autoridade real. O teste de hoje pode dar verde com qualquer comparador porque substitui `divergencia` por uma resposta fixa. app/folha/tests/test_porta_conta_pendente.py:39-42; app/docs/LEIS.md:138.

**Testes de hoje que mudam** [nao verificado]

- `test_recuperavel_fora_denominador_morto_medido` ganha a comparação financeira verdadeira, pela frase **“Se a conta falhar as 5 vezes, ela volta a contar.”** app/folha/tests/test_porta_conta_pendente.py:50.
- `test_cartao_com_mesma_exclusao` passa a exigir o contador com alcance da competência, pela frase **“a tela diz quantas ficaram para medir.”** app/folha/tests/test_porta_conta_pendente.py:56.
- `test_carimbo_guarda_exclusao_e_bloco_mostra` e o teste do carimbo verde conferem os dois alcances, pela mesma frase. app/folha/tests/test_porta_conta_pendente.py:67; app/folha/tests/test_porta_do_export.py:589.
- Os dublês do comando passam a fornecer a segunda quantidade da resposta medida, conservando as asserções originais. app/ponto/tests/test_ramo2b_porta_7a_testemunha.py:24; app/folha/tests/test_he_retem_so_o_colab.py:115.
- O teste O48 conserva o número gravado na apresentação pendente, pela frase **“mostra o gravado até a conta chegar (L-095, sem exceção)”**. app/relatorios/tests/test_o48_passo3_cartao_le_online.py:122; app/docs/CORTES.md:2246.

**Consultas adicionais previstas em relação à cópia**

| Leitor | 1 pessoa | 300 pessoas |
|---|---:|---:|
| Abertura da porta com carimbo | 0 | 0 |
| Medida, contagem dos dois alcances | até +2 fixas | até +2 fixas |
| Perguntas repetidas do juiz no espelho/PDF da medida | eliminadas | eliminadas |
| Apuração atual das esgotadas | uma leitura por esgotada | uma leitura por esgotada |

Estimativa estática. A quantidade efetiva das consultas de `fechamento_lido` e a economia líquida são [nao verificado]. app/folha/porta_export.py:538-724; app/ponto/services/conta_pendente.py:33-42; app/ponto/services/fechamento.py:2326.

**Tamanho estimado:** 55–70 linhas de produto, 130–180 de teste. [nao verificado] [nao verificado]

### LOTE 2 — B4, B5 e B6

**ARQUIVOS**

Produto

- app/ponto

[truncado em 20000 de 36286 caracteres]

## 28/12 10:16 · sessao 8b3a83851642 · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: so A 16 | so B 12 | as duas 1 | nenhuma 0 | sem resposta 1 | proximo: conferir a chave | onde: app/docs/CORTES.md:916

```json
[
  {"i":1,"dia":"col876 2026-10-15","certa":"A","trab":422.0,"paga":0,"perto":null,"motivo":"18:58:00–02:02:00; pausa pré-assinalada de 2 min. L-032 app/docs/LEIS.md:82; entrada real app/docs/CORTES.md:916."},
  {"i":2,"dia":"col198 2026-09-24","certa":"B","trab":722.7,"paga":60,"perto":null,"motivo":"18:56:17–06:58:58; pausa suprimida integralmente. L-031 app/docs/LEIS.md:79; L-097/V2 app/docs/CORTES.md:916."},
  {"i":3,"dia":"col852 2026-09-22","certa":"B","trab":668.2,"paga":0,"perto":null,"motivo":"18:56:36–07:00:07; pausa 01:00:06–01:55:28, 55,4 min. L-031 app/docs/LEIS.md:80; app/docs/CORTES.md:916."},
  {"i":4,"dia":"col907 2026-09-28","certa":"B","trab":690.8,"paga":18.5,"perto":null,"motivo":"18:53:56–07:06:13; pausa 02:58:13–03:39:43, 41,5 min. L-031 app/docs/LEIS.md:80; app/docs/CORTES.md:2208."},
  {"i":5,"dia":"col972 2026-11-14","certa":"A","trab":723.8,"paga":60,"perto":null,"motivo":"18:57:09–07:00:59; pausa integralmente suprimida. L-031 app/docs/LEIS.md:79; L-097/V2 app/docs/CORTES.md:916."},
  {"i":6,"dia":"col249 2026-10-31","certa":"A","trab":721.7,"paga":60,"perto":null,"motivo":"18:48:24–06:50:07; pausa integralmente suprimida. L-031 app/docs/LEIS.md:79; L-097/V2 app/docs/CORTES.md:916."},
  {"i":7,"dia":"col084 2026-12-26","certa":"B","trab":720.1,"paga":60,"perto":null,"motivo":"18:55:05–06:55:11; pausa integralmente suprimida. L-031 app/docs/LEIS.md:79; L-097/V2 app/docs/CORTES.md:916."},
  {"i":8,"dia":"col999 2026-11-07","certa":"B","trab":719.0,"paga":60,"perto":null,"motivo":"18:56:09–06:55:10; pausa integralmente suprimida. L-031 app/docs/LEIS.md:79; L-097/V2 app/docs/CORTES.md:916."},
  {"i":9,"dia":"col511 2026-09-21","certa":"A","trab":667.9,"paga":0,"perto":null,"motivo":"18:53:22–07:01:13; pausa pré-assinalada 23:00–00:00. L-031/032 app/docs/LEIS.md:79-82; app/docs/CORTES.md:916."},
  {"i":10,"dia":"col094 2026-11-07","certa":"B","trab":724.3,"paga":60,"perto":null,"motivo":"18:51:22–06:55:38; pausa integralmente suprimida. L-031 app/docs/LEIS.md:79; L-097/V2 app/docs/CORTES.md:916."},
  {"i":11,"dia":"col464 2026-11-24","certa":"A","trab":720.7,"paga":60,"perto":null,"motivo":"18:28:24–06:29:06; pausa integralmente suprimida. L-031 app/docs/LEIS.md:79; L-097/V2 app/docs/CORTES.md:916."},
  {"i":12,"dia":"col149 2026-10-23","certa":"B","trab":667.3,"paga":0,"perto":null,"motivo":"18:56:05–07:04:46; pausa 02:00:24–03:01:46, 61,4 min. L-031 app/docs/LEIS.md:80; app/docs/CORTES.md:916."},
  {"i":13,"dia":"col1004 2026-11-26","certa":"B","trab":659.8,"paga":0,"perto":null,"motivo":"18:50:29–06:50:19; pausa 01:00:09–02:00:12, 60,1 min. L-031 app/docs/LEIS.md:80; app/docs/CORTES.md:916."},
  {"i":14,"dia":"col982 2026-12-09","certa":"B","trab":726.8,"paga":60,"perto":null,"motivo":"17:53:19–06:00:08; pausa integralmente suprimida. L-031 app/docs/LEIS.md:79; app/docs/CORTES.md:916."},
  {"i":15,"dia":"col231 2026-12-04","certa":"A","trab":676.5,"paga":0,"perto":null,"motivo":"18:57:15–07:13:40; pausa 02:00:16–03:00:10, 59,9 min. L-031 app/docs/LEIS.md:80; L-097 app/docs/LEIS.md:117."},
  {"i":16,"dia":"col125 2026-10-20","certa":"A","trab":719.7,"paga":60,"perto":null,"motivo":"18:57:41–06:57:24; pausa integralmente suprimida. L-031 app/docs/LEIS.md:79; L-097/V2 app/docs/CORTES.md:916."},
  {"i":17,"dia":"col115 2026-11-16","certa":"A","trab":713.8,"paga":60,"perto":null,"motivo":"18:56:36–06:50:21; pausa integralmente suprimida. L-031 app/docs/LEIS.md:79; L-097/V2 app/docs/CORTES.md:916."},
  {"i":18,"dia":"col515 2026-10-21","certa":"A","trab":675.2,"paga":0,"perto":null,"motivo":"18:52:53–07:04:19; pausa 02:03:01–02:59:17, 56,3 min. L-031 app/docs/LEIS.md:80; app/docs/CORTES.md:916."},
  {"i":19,"dia":"col095 2026-12-08","certa":"A","trab":660.1,"paga":0,"perto":null,"motivo":"18:55:15–06:55:23; pausa 01:00:13–02:00:15, 60,0 min. L-031 app/docs/LEIS.md:80; app/docs/CORTES.md:916."},
  {"i":20,"dia":"col253 2026-09-30","certa":"A","trab":720.2,"paga":60,"perto":null,"motivo":"18:55:58–06:56:09; pausa suprimida. Antecipação de 124 minutos abrangida pelo V2 app/docs/CORTES.md:916; L-031 app/docs/LEIS.md:79."},
  {"i":21,"dia":"col654 2026-12-24","certa":"B","trab":719.9,"paga":60,"perto":null,"motivo":"18:55:37–06:55:30; pausa integralmente suprimida. L-031 app/docs/LEIS.md:79; L-097/V2 app/docs/CORTES.md:916."},
  {"i":22,"dia":"col747 2026-11-16","certa":"A","trab":725.8,"paga":60,"perto":null,"motivo":"18:49:53–06:55:40; pausa integralmente suprimida. L-031 app/docs/LEIS.md:79; L-097/V2 app/docs/CORTES.md:916."},
  {"i":23,"dia":"col824 2026-12-01","certa":"A","trab":665.5,"paga":0,"perto":null,"motivo":"16:55:27–05:00:58; pausa 22:00:02–23:00:04, 60,0 min. L-031 app/docs/LEIS.md:80; app/docs/CORTES.md:916."},
  {"i":24,"dia":"col163 2026-10-18","certa":"A","trab":662.6,"paga":0,"perto":null,"motivo":"18:53:19–06:55:39; pausa deslocada 03:37:24–04:37:11, 59,8 min. L-031 app/docs/LEIS.md:80; app/docs/CORTES.md:2208."},
  {"i":25,"dia":"col154 2026-10-18","certa":"B","trab":661.0,"paga":0,"perto":null,"motivo":"18:55:19–06:56:17; pausa pré-assinalada 02:00–03:00. L-031/032 app/docs/LEIS.md:79-82; app/docs/CORTES.md:916."},
  {"i":26,"dia":"col820 2026-09-07","certa":"cadastro","trab":null,"paga":null,"perto":null,"motivo":"Dois vínculos incompatíveis sobrepostos, entrada 19:59:50 sem saída. Geradora [nao verificado]. L-132 app/docs/LEIS.md:155; app/escala/alimentacao.py:240."},
  {"i":27,"dia":"col157 2026-12-05","certa":"A","trab":720.8,"paga":60,"perto":null,"motivo":"18:56:30–06:57:20; pausa integralmente suprimida. L-031 app/docs/LEIS.md:79; L-097/V2 app/docs/CORTES.md:916."},
  {"i":28,"dia":"col1010 2026-11-09","certa":"as duas","trab":765.8,"paga":60,"perto":"A","motivo":"17:58:58–06:44:47; pausa suprimida. Ambas dentro de um minuto na precisão de décimos. app/docs/LEIS.md:79; app/docs/CORTES.md:916."},
  {"i":29,"dia":"col1031 2026-12-01","certa":"B","trab":661.2,"paga":0,"perto":null,"motivo":"18:53:17–06:56:53; pausa 23:00:43–00:03:10, 62,5 min. L-031 app/docs/LEIS.md:80; app/docs/CORTES.md:916."},
  {"i":30,"dia":"col819 2026-12-17","certa":"A","trab":490.3,"paga":0,"perto":null,"motivo":"14:49:39–00:00:04; pausa 20:00:05–21:00:15, 60,2 min. L-097/V2 app/docs/CORTES.md:916; app/docs/LEIS.md:80."}
]
```

### O que separa as contas

- **Entrada:** nos 29 dias calculáveis, a diferença decorre da inclusão dos minutos anteriores ao marco. O V2 determina a inclusão no trabalhado dos turnos que cruzam a meia-noite. `app/docs/CORTES.md:916`.
- **Dias 20 e 30:** a antecipação superior a 60 minutos também integra o trabalhado pela emenda que iguala as duas pontas. `app/docs/CORTES.md:916`.
- **Saída:** conta até a batida real, inclusive depois do marco, pela RAMO2. A decisão de HE conserva sua finalidade remuneratória. `app/docs/LEIS.md:117`.
- **Dias 3, 4, 12, 13, 15, 18, 19, 23, 24, 29 e 30:** pausa descontada entre as batidas efetivas. A última batida fecha a jornada após a pausa. L-031, L-115. `app/docs/LEIS.md:80`, `app/docs/LEIS.md:158`.
- **Dias 4 e 24:** pausa deslocada continua sendo pausa efetivamente tirada. Somente o dia 4 ultrapassa os 10 minutos de supressão indenizável. `app/docs/CORTES.md:2208`, `app/docs/LEIS.md:80`.
- **Dias 1, 9 e 25:** pausa pré-assinalada dentro do período realizado, respectivamente 2, 60 e 60 minutos. `app/docs/LEIS.md:79-82`.
- **Dias 2, 5–8, 10–11, 14, 16–17, 20–22, 27–28:** pausa integralmente suprimida, indenização de 60 minutos pelo cadastro. `app/docs/LEIS.md:79-80`.

### Pertencimento das marcações e pontualidade

- Cada turno calculado pertence à data do item. As batidas posteriores à meia-noite integram essa jornada. L-085, `app/docs/LEIS.md:119`.
- Mesmo quando a entrada real acontece após a meia-noite, vale o dia do marco previsto de início mais próximo. `app/docs/CORTES.md:562`.
- As marcas matinais anteriores ao turno-alvo ficam fora dele. Sua jornada de origem exata, sem as células anteriores necessárias, é [nao verificado].
- Dia 24: o período de 17/10 às 18:53:50 até 18/10 às 06:55:52 pertence à jornada de 17/10. L-085, `app/docs/LEIS.md:119`.
- Dia 30: os quatro registros iniciados em 16/12 pertencem ao dia 16; os quatro iniciados em 18/12 pertencem ao dia 18. L-085, `app/docs/LEIS.md:119`.
- Atraso de entrada zero nos 29 dias calculáveis. As saídas antecipadas dos dias 2, 6–8, 10–11, 13, 16–17, 19–22, 24–25, 27 e 29 estão dentro da tolerância de 10 minutos. `app/ponto/motor_calculo_v2.py:60`.
- Dia 1: saída 298 minutos antes de `hf`. Se for saída definitiva, teto de 238 minutos (660 − 422). O papel definitivo dessa batida é [nao verificado]. L-093, `app/docs/LEIS.md:113`.
- Dia 30: o previsto líquido da pausa por duração é 420 minutos para o teto da pontualidade. `app/docs/CORTES.md:1122`.

### Ressalvas

- **Dias 14 e 28:** vínculo desativado sem data de fim não é candidato ordinário à vigência. Os dois cadastros apresentam marcos idênticos. `app/escala/alimentacao.py:262`.
- **Dia 20:** os marcos descrevem 600 minutos brutos, embora o cadastro informe 720. O previsto decorre dos marcos. `app/escala/utils.py:2427`.
- **Dia 28:** o resultado exato é 765 minutos e 49 segundos. Em décimos, A difere 0,0 minuto e B difere 1,0 minuto. Em segundos, B difere 61 segundos. Comparação realizada na precisão final solicitada.
- **Dia 26:** há 168 minutos e 46 segundos no primeiro par fechado, mas dois vínculos vigentes incompatíveis e uma entrada sem saída impedem determinar a jornada completa. A L-132 exige conhecer a troca efetiva de vínculo. `app/docs/LEIS.md:155`. Geradora e término da jornada [nao verificado]. Este é o caso computado em **sem resposta** no resumo.

## 28/12 10:16 · sessao 3b2489fa9cba · HORA-ESCRITA-LE-O-MES · construtor · origem=Code

RESUMO: verde | produto 12 de 14, teste 30 de 45 | proximo: Code executar RED-CERTO e mutantes | onde: app/chamados/services/declaracao_texto.py:33

| RED | Defeito literal antes → depois | Falha esperada por leitura |
|---|---|---|
| H1 | Remover `nota = _RE_NOTA_DECLARACAO.fullmatch(texto)`<br>`if nota:`<br>`    return nota.group(1)` | `07:08` em vez de `08:03`. `app/chamados/tests/test_declaracao_texto.py:139` |
| H2 | `MOTIVOS_DECLARACAO` → `MOTIVOS_DECLARACAO[1:]` na expressão | O motivo removido volta a produzir `12:07` em vez de `07:00`. `app/chamados/services/declaracao_texto.py:170`, `app/chamados/tests/test_declaracao_texto.py:42` |
| H3 | `.fullmatch(texto)` → `.match(texto)` | Nota seguida de texto ou quebra de linha devolve indevidamente `07:00`. `app/chamados/tests/test_declaracao_texto.py:54` |
| H3 | `'(?:%s)' % '\|'.join(re.escape(rotulo) for rotulo in (*dict(MOTIVOS_DECLARACAO).values(), _SEM_MOTIVO_DECLARACAO))` → `r'\D*'` | O sufixo livre devolve `07:00` em vez de `12:07`. `app/chamados/tests/test_declaracao_texto.py:52` |
| H4 | `return achados[0] if len(achados) == 1 else None` → `return None` | A tabela existente perde as horas válidas. `app/chamados/tests/test_declaracao_texto.py:32` |

**D-1 e D-2 cumpridas por inspeção do diff.** Formato compartilhado entre escritor e leitor, motivos derivados da lista fixa e leitor de texto livre preservado. `app/chamados/services/declaracao_texto.py:33,165,462`

**Produção:** 0 das 282 notas ficam fora pelo motivo, conforme `x_4_motivos_em_producao.md:1`.

**Pendente de certificação:** execução da suíte, RED e mutantes [nao verificado]. H3 e H4 são controles de preservação do comportamento da base. `app/chamados/tests/test_declaracao_texto.py:32,51`

## 28/12 10:15 · sessao ab1c12c8cbb8 · PILHA-DA-BATIDA-RECALCULO-INLINE · verificador · origem=Code

RESUMO: bloqueia 1 | fila 1 | commit 7c4ae140bf791525109514b708d6e6df380b23ea | proximo: volta 2 da fatia 1 | onde: app/chamados/reconciliador.py:1807

## BLOQUEIO B4 — A chegada contínua de regenerações pode impedir o término da passada

Regressão criada nesta volta, bloqueável pelo PRINCÍPIO. `CLAUDE.md:167-171`.

**Sequência reproduzível por porta de produção**

1. O consumidor lê dois grupos ordinários e vence seu prazo durante a primeira entrega.
2. Uma correção de vínculo de outro colaborador, com cobrança viva e célula alterada, gera pedido financeiro de regeneração. A porta de produção permite essa sequência. `app/colaboradores/management/commands/corrigir_escala_retroativa.py:231`, `app/ponto/portas/celula.py:303,430-437`.
3. A reconsulta incorpora esse novo colaborador a `por_colab`. Repetindo a chegada antes de cada entrega, o conjunto nunca esvazia e o prazo nunca encerra a passada. `app/chamados/reconciliador.py:1724-1755,1807-1808`.
4. Enquanto isso, outras execuções do cron são recusadas e nenhuma recuperação sem pedido é descoberta. `app/chamados/management/commands/consumir_eventos_celula.py:18-31`, `app/chamados/reconciliador.py:1730`.

**RED necessário:** ampliar P1 com regenerações sucessivas para colaboradores fora dos grupos inicialmente lidos, prazo vencido e produtor ainda ativo. Exigir término da passada e preservação das obrigações restantes. O código atual falharia nessa condição. `app/ponto/tests/test_batida_recalculo_fila_igualdade.py:80-98`. Execução [nao verificado].

**Cura menor:** limitar a expansão dos grupos após o prazo, preservando a prioridade financeira e a entrega ordinária devida.

## FILA

1. **Construtor — fortalecer a prova das trilhas.** F8 verifica que houve registro de erro, mas não exige o texto do erro original. F7 verifica a auditoria bem-sucedida, mas não injeta falha para provar o rollback da chave. `app/ponto/tests/test_batida_recalculo_fila.py:189-211`, `app/colaboradores/tests/test_empresa_recalculo_fila.py:34-36`.

## CONFERÊNCIA

**1. B1 fechado.** Censo dos sete leitores de cobertura ordinária:

- Órfãs, absolvidos e os dois caminhos de semeadura. `app/chamados/reconciliador.py:1529,1653,1675,1688`.
- Prazo da HE, lastro, premissa/pergunta/rejunção. `app/ponto/services/vigia_de_hora.py:107`, `app/ponto/services/lastro.py:522`, `app/chamados/management/commands/reconciliar_chamados.py:69`.

Os demais leitores tratam consumo, saúde, retenção, quitação, recuperação ou fotografia integral. Nenhum leitor de cobertura ordinária esquecido foi identificado. `app/chamados/reconciliador.py:1583-1641,1721,1795,1809,1821-1826`, `app/ponto/portas/celula.py:1755`, `app/ponto/registro_batida.py:363`, `app/chamados/services/foto_e4b.py:281`, `app/chamados/management/commands/consumir_eventos_celula.py:36`.

Regenerações com ou sem `tipo` continuam contando. O `exclude` do Django sobre o campo anulável preserva o NULL SQL no Postgres. A semeadura e o teste F4 cobrem essa distinção. `app/escala/models.py:2149`, `app/chamados/reconciliador.py:1586-1588`, `app/chamados/tests/test_recalculo_nao_e_entrega.py:12-27`.

**2. HE fechada.** Pedido de batida pendente ou baixado não cobre o prazo. As duas provas exigem emissão às 18h50 e decisão às 18h51. `app/ponto/services/vigia_de_hora.py:107-124`, `app/ponto/tests/test_ponta_pequena_prazo_evento.py:216-237`.

**3. B2 fechado.** Criação e edição exigem superusuário ativo para mudar a chave. O formulário velho não a religa e o DP salva os demais campos. Mudança e auditoria estrita estão no mesmo atomic. `app/colaboradores/services/estrutura.py:18-47`, `app/core/observ.py:94-140`, `app/colaboradores/tests/test_empresa_recalculo_fila.py:14-67`.

Nenhuma porta alternativa de escrita foi encontrada na API, no admin ou nos comandos. A configuração genérica recusa POST; a chave reside em `ParametroSistema`, fora dos campos editáveis de Empresa. `app/core/views_config.py:565-581`, `app/core/models.py:251-271`, `app/colaboradores/admin.py:7-20`, `app/chamados/management/commands/marcar_corte_sla.py:30-32`. Permissões reais de shell e banco [nao verificado].

**4. Recuperação fechada.** Falhando recuperação e auditoria, o tratador externo recebe a exceção encadeada, registra o erro e continua. A obrigação permanece descobrível pela batida ou pela trilha de exclusão. `app/chamados/reconciliador.py:1766-1806`, `app/ponto/registro_batida.py:354-395`, `app/ponto/tests/test_batida_recalculo_fila.py:189-211`.

**5. OFF.** O percurso direto da batida conserva a bifurcação anterior. O consumidor compartilhado ganha consultas financeiras entre grupos também com a chave desligada. `app/ponto/registro_batida.py:171-190`, `app/chamados/reconciliador.py:1724-1731`. Igualdade histórica integral [nao verificado].

**6. Regressão e chamadores.** O consumidor é chamado pelo comando do cron. Semeadura, órfãs, absolvidos e lastro conservam seus respectivos comandos. `app/chamados/management/commands/consumir_eventos_celula.py:26-31`, `app/ponto/management/commands/reconciliar_perguntas_orfas.py:30-31`, `app/chamados/management/commands/reconciliar_chamados.py:115`, `app/ponto/management/commands/fechar_cobranca_com_lastro.py:77`. Os dois dublês de lastro somente trocaram o leitor simulado. `app/ponto/tests/test_e4b_c5_sem_banco.py:175`, `app/ponto/tests/test_o231_lastro_mede_uma_vez.py:46`. Nenhum órfão novo identificado.

**7. Proibido.** Nos diffs fornecidos, nenhum toque em motor, migration, app, guarda, retenção do TXT ou segunda função mensal. A conta continua usando `recalcular_fechamento_mes`. `app/chamados/reconciliador.py:1830-1845`. A ativação continua dependendo de ação explícita autorizada. `app/colaboradores/services/estrutura.py:21-28`.

**8. Laço.**

- Uma seleção por evento por passada, inclusive adiados e falhos, preservada por `lidos`. `app/chamados/reconciliador.py:1739-1743`.
- Regeneração espera sua etapa financeira. `falhas_regen` atravessa as voltas e impede a entrega ordinária correspondente. `app/chamados/reconciliador.py:1719,1759-1793`.
- Chegada contínua de pedidos exclusivamente de batida não amplia os grupos ordinários. Regenerações ampliam, conforme B4. `app/chamados/reconciliador.py:1745-1755`.
- A baixa usa instante igual ou posterior à criação de todos os eventos do grupo. Pode superar a criação de evento ainda não lido, pois não representa uma fronteira global da fila. `app/chamados/reconciliador.py:1722-1729,1749-1758,1802`.
- Sem prazo explícito, continua saindo no vazio e usando o teto padrão de 45 segundos, sujeito ao B4. `app/chamados/reconciliador.py:1545,1714-1715,1732-1738`.
- `eventos` conta seleções uma única vez. `colabs` conta trabalhos concluídos segundo a convenção anterior do comando. `app/chamados/reconciliador.py:1743,1803-1806`, `app/chamados/management/commands/consumir_eventos_celula.py:32-36`.
- Recuperação chegada durante o lote aguarda a próxima leitura integral. Com B4, essa espera pode ser indefinida. `app/chamados/reconciliador.py:1730-1731`.

Identidade Git independente, resultados individuais dos mutantes, medida da sombra, suíte inteira e pouso [nao verificado]. [nao verificado]

## 28/12 10:14 · sessao adb7f739da53 · CHAMADOS-NAO-LIDO-FORA-DA-TELA · construtor · origem=Code

RESUMO: verde | proximo: Code rodar selo e mutante, Opus verificar | onde: bin/sombra_regras_pessoais.py:188

D-1. Incluída a isenção com o motivo exato. Os escritores gravam apenas pessoa, sistema ou nulo (app/chamados/models.py:1897, app/chamados/services/nota.py:90-95).

D-2. Nenhuma outra coluna criada ou alterada pela obra ficou fora do inventário (app/chamados/migrations/0064_origem_mensagem_dp.py:8, bin/sombra_regras_pessoais.py:164-188).

RED. Mutante: retirar exclusivamente a linha 188. O selo deverá acusar a coluna ausente (bin/inventario_pessoal_dos_modelos.py:78-92, bin/tests/test_inventario_pessoal_no_commit.sh:44-48). Execução do selo, mutante e ensaio da sombra [nao verificado].

Entrega: uma linha de produto, zero de teste. [nao verificado]

## 28/12 10:13 · sessao 811c3cc08a69 · CHAMADOS-NAO-LIDO-FORA-DA-TELA · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 6 | proximo: seguir a ordem avalizada | onde: CLAUDE.md:31-32 [nao verificado]
ITENS: 1 verde | 2 verde | 3 verde | 4 verde | 5 verde | 6 verde | 7 verde | 8 verde | 9 verde | 10 verde [nao verificado]

**DIVERGENCIA**

Nenhuma encontrada. As dez escolhas correspondem às opções do aval fornecido.

1. **Hora:** a cura menor respeita o formato integral produzido pelo formulário. O sufixo livre do contraexemplo fica excluído. app/chamados/services/declaracao_texto.py:160-161,452-454.
2. **F4:** pouso autorizado com os dois bloqueios aceitos. O desempenho abaixo do alvo também tem saída prevista. x_2_as_dez_paradas.txt:7, app/docs/CORTES.md:2859-2864.
3. **F5:** cobrança primeiro, uma volta dos botões limitada aos casos (3) e (4), pouso posterior à F4. x_2_as_dez_paradas.txt:1, app/docs/CORTES.md:2943-2944.
4. **Chamados:** a linha do inventário acompanha a migration que introduz o campo, conforme a cura avalizada. x_2_as_dez_paradas.txt:10, bin/sombra_regras_pessoais.py:164-168.
5. **Contas:** cinco casos, tetos e leitura final preservados. x_2_as_dez_paradas.txt:4, app/docs/CORTES.md:2875,2883.
6. **Quatro pontos:** depois da chave, com nova contagem de contas antes dos pousos. x_2_as_dez_paradas.txt:3, app/docs/CORTES.md:3009.
7. **Rescisão:** somente os três casos, mantendo a espera da competência 12. x_2_as_dez_paradas.txt:8, app/docs/BACKLOG.md:1558.
8. **F3:** escopo, tetos e espera da competência 12 respeitados. x_2_as_dez_paradas.txt:6, app/docs/CORTES.md:2835-2838.
9. **Dia da batida:** leitura cega primeiro, construção limitada às causas dos 14 dias, sem pouso. x_1_aval.txt:10, x_2_as_dez_paradas.txt:5, CLAUDE.md:123. [nao verificado]
10. **Esmeril:** bancada limitada aos sete itens, em cópia, atrás do produto. x_1_aval.txt:11, x_2_as_dez_paradas.txt:9.

**OBSERVACAO**

1. **APROVA-DIFF:** a correção das 09:25 está certa. Os itens 2, 3, 4 e 5 estão cobertos pelo rito corrigido. app/docs/CORTES.md:2860,2943,2883, bin/disjuntor.py:2587-2605.
2. **Dinheiro:** nenhum dos quatro bloqueios aceitos de F4 e F5 demonstra gravação de dinheiro errado ou alteração de competência exportada. Há perda de trilha e aviso duplicado que o revert não desfaz. São consequências expressamente aceitas. x_2_as_dez_paradas.txt:1,7.
3. **Hora:** incluir entre os sufixos fixos o literal `sem motivo informado`, também produzido pelo formulário. app/chamados/services/declaracao_texto.py:454.
4. **Chamados:** conferir a liberação do B3 por aprovação independente da árvore curada e atualizar o resumo antigo que ainda acusa um bloqueio. .claude/skills/paradas-e-avais/SKILL.md:24-34.
5. **F3:** explicitar a prova e a releitura dos três casos na ordem do construtor, como exige a opção aceita. x_2_as_dez_paradas.txt:6.
6. **Construtores:** Codex pode escrever o inventário e os arquivos comuns de app/ e migrations. São exclusivos do opus `app/config/crons.py`, caminhos com segmento `models/` e os residuais do wrapper. O motor exige aval explícito. bin/codex_pergunta.sh:317-359, CLAUDE.md:123.

**NAO VERIFICADO**

- Contratos de 28/12 ausentes da cópia, listas completas de arquivos das voltas futuras e identidade dos commits citados. [nao verificado] [nao verificado]
- Motivos das 282 notas, contagem atual de supervisores, entrega da competência 12, recibos finais e resultados das provas futuras. [nao verificado]

## 28/12 10:13 · sessao 573ce1d3df99 · FOLHA-GESTAO-ETAPA-3 · leitura · origem=Code

RESUMO: achado | mesma classe sim | decisao continuar | proximo: REDs da volta 2 | onde: app/folha/services/gestao_fechamento.py:62

**B3 — mesma classe? nao**

- x_1 B3: “conserva o contador Pendentes da página”. `app/folha/views_gestao.py:213-235` (1ccff5778).
- x_2 B3: “substitui esse filtro por Aprovados”. `app/folha/views_gestao.py:163-178` (425afd1a7).
- Antes, a atualização parcial deixava o contador velho. Agora, o redirecionamento atualiza a página, mas aciona a substituição incondicional do filtro, que já existia no retorno dos atos. São erros de desenho distintos. `app/folha/views_gestao.py:164-168,213-235` (x_1) e `:162-167,224-227` (x_2).
- A cura fica em `_lista_colunas`, preservando o filtro quando a pessoa ainda pertence a ele. `app/folha/views_gestao.py:163-167`.

**B4 — mesma classe? sim**

- x_1 B4: “a pessoa só pode ser filtrada pelo balde da fotografia”. `app/folha/services/gestao_fechamento.py:18-24` (1ccff5778).
- x_2 B4: “A Folha exclui a empresa inativa”. `app/folha/services/gestao_fechamento.py:61-63` (425afd1a7).
- Origem comum: subordinar a leitura vigente ao universo da fotografia. Os dois commits restringem o universo da competência às empresas visíveis no seletor. `app/folha/services/gestao_fechamento.py:58-60` (x_1) e `:61-63` (x_2).
- A cura fica em `ler_fechamentos`, usando o universo da competência e as janelas das empresas efetivamente presentes nele. O detalhe individual também precisa respeitar esse universo. `app/folha/services/gestao_fechamento.py:57-103,108-113`; `app/ponto/services/fechamento.py:561-572`.

**Impacto**

- B3: afeta quem abre uma pessoa cujo estado mudou em outra sessão e permanece no filtro escolhido. `app/folha/views_gestao.py:163-167,224-227`.
- B4: afeta quem consulta Rescisão em Todas, quando há desligados na janela pertencentes a empresas inativas. `app/folha/services/gestao_fechamento.py:61-63,91-103`.
- Atualmente a Folha exige `ver_folha` e `ver_saude_sistema`. Usuários efetivos, quantidade de afetados, dias, minutos por competência e existência atual do cenário B4 [nao verificado]. `app/folha/views_gestao.py:31-34`.

**DECIDIDO PELA LEI PARADA 3 — continuar | contestavel**

A regressão B3 e a igualdade obrigatória B4 impedem o pouso. A redução por impacto inferior a dez colaboradores carece de medição. Ambas as correções cabem no desenho existente e no teto de três voltas. `CLAUDE.md:166-171,221-235,250-281`; `app/docs/CORTES.md:2964-2967`; `app/docs/LEIS.md:59-60,813`.

**Contrato da volta 2**

1. B3 — corrigir `_lista_colunas` para conservar o filtro vigente quando a pessoa ainda pertence a ele. `app/folha/views_gestao.py:163-167`.
2. RED B3 — ampliar V6 com Sem escala: aprovação em outra sessão, mesma pessoa aberta, filtro conservado, etiqueta Aprovado e contador atualizado. `app/folha/tests/test_gestao_volta1.py:78-98`.
3. B4 — corrigir `ler_fechamentos` para usar o universo anterior em Todas, carregando as janelas por empresa em lote. `app/folha/services/gestao_fechamento.py:57-103`.
4. Garantir que a seta individual abra também a pessoa admitida nesse universo. `app/folha/views_gestao.py:212-227`; `app/folha/services/gestao_fechamento.py:108-113`.
5. RED B4 — ampliar V7, desligando e desativando pelas portas cadastrais. Contador e identidades iguais aos da tela anterior, inclusive no detalhe. `app/folha/tests/test_gestao_volta1.py:100-109`; `app/colaboradores/views.py:597-638,1690`.
6. Preservar os juízes existentes, atos, permissões, fotografia, PDF, Raio-X, TXT, motor e telas antigas. `app/docs/CORTES.md:2960-2966,2978`.
7. RED primeiro, defeitos plantados, verificador, suíte inteira e leitura final. Pouso somente após a entrega da 12/2026. `app/docs/CORTES.md:2964-2965`.

Código conferido nas duas cópias. Hash Git independente e execução dos testes [nao verificado]. [nao verificado]

## 28/12 09:25 · sessao 981ed7d1135b · CHAMADOS-NAO-LIDO-FORA-DA-TELA · verificador · origem=Code

RESUMO: vermelho | divergencias 1 | observacoes 9 | proximo: explicitar o APROVA-DIFF nos itens exigidos | onde: app/docs/CORTES.md:2860
ITENS: 1 verde | 2 vermelho | 3 vermelho | 4 verde | 5 vermelho | 6 verde | 7 verde | 8 verde | 9 verde | 10 verde [nao verificado]

**DIVERGENCIA**

- **2, 3 e 5:** o rito apresentado explicita APROVA-DIFF somente no item 4. Os contratos anteriores exigem expressamente esse aval final nos três itens. A autorização de hoje não dispensa essa exigência. Correção mínima: acrescentar «leitura final com APROVA-DIFF conforme o contrato de cada obra». app/docs/CORTES.md:2860,2943,2883.

**OBSERVACAO**

- **1:** cura menor autorizada. O reconhecimento integral deve incluir os três motivos cadastrados e a expressão `sem motivo informado`. O contraexemplo de x_3 fica excluído. app/chamados/services/declaracao_texto.py:160-161,452-454.
- **2:** os dois bloqueios foram expressamente aceitos. A perda de trilha merece registro, pois o aceite de folga também alcança a regeneração de células. Dinheiro errado ou alteração de competência exportada causada especificamente pelo bloqueio [nao verificado]. x_2_as_dez_paradas.txt:7; app/escala/services/cadastro_tipo.py:425-472.
- **3:** a cobrança duplicada tem efeito irreversível sobre o aviso já enviado, expressamente aceito no aval. Os dois defeitos dos botões continuam sujeitos à cura. Nenhum erro de dinheiro demonstrado. x_2_as_dez_paradas.txt:1; app/chamados/views_cobrar.py:137-146.
- **4:** a linha de inventário pode acompanhar a migration, pois o selo exige cobertura no próprio commit. A nova leitura final deve liberar o B3 com `ERRO-BOBO` para a árvore aprovada. bin/tests/test_inventario_pessoal_no_commit.sh:2-14; .claude/skills/paradas-e-avais/SKILL.md:24-28.
- **5 e 6:** voltas e tetos autorizados. Continua obrigatório manter zero contas com o perfil Supervisor de Posto até ambos os pousos e repetir a contagem. x_2_as_dez_paradas.txt:3-4; app/docs/CORTES.md:3009.
- **7 e 8:** voltas autorizadas, com prova dos casos delimitados e pouso condicionado à entrega da 12/2026. x_2_as_dez_paradas.txt:6,8; app/docs/BACKLOG.md:3062.
- **9:** ordem correta, leitura cega primeiro, construção depois, motor excluído. A amostra serve à investigação, conforme a lei de certificação. x_1_aval.txt:10; CLAUDE.md:37-46.
- **10:** a volta excepcional da bancada está expressamente autorizada, em cópia, pelos sete itens e no fim da fila. x_1_aval.txt:11; x_2_as_dez_paradas.txt:9.
- **Construtor e rito:** Codex pode escrever `bin/sombra_regras_pessoais.py` e arquivos comuns de app/ e testes. Permanecem reservados ao opus `app/config/crons.py`, pacotes `models/` e os caminhos residuais do wrapper. Preservar também a conferência de import tardio, o `cmp` antes do commit e a sonda do caso de origem. bin/codex_pergunta.sh:317-359; app/docs/CORTES.md:2374-2375; .claude/skills/raias-e-pouso/SKILL.md:41-45; CLAUDE.md:46-49.

**NAO VERIFICADO**

- Os avais de 28/12 anteriores citados nos anexos, a lista física dos sete itens da bancada e a identidade dos commits candidatos [nao verificado]. [nao verificado]
- A lista completa dos arquivos das próximas voltas dos itens 5 a 9 [nao verificado].
- A execução das provas, a situação do link da F5 e os efeitos efetivos em produção [nao verificado].

## 28/12 09:19 · sessao 07a326298846 · PILHA-DA-BATIDA-RECALCULO-INLINE · verificador · origem=Code

RESUMO: achado | bloqueia 8 | fila 1 | commit 51016562c2e700e45ce14148d263787c2f95f4f8 | proximo: corrigir e reconferir | onde: app/ponto/services/conta_pendente.py:33

## BLOQUEIOS

**1. CLASSE — regressão com a chave desligada.**

- **Contra-exemplo:** alterar a vigência de um vínculo com cobrança existente. A regeneração emite um pedido financeiro antigo, independentemente da chave. O novo juiz considera esse pedido pendente e o botão passa a recusar a aprovação da pessoa. [app/escala/signals.py:73](/home/ronald/codex_ws/51016562c2e700e45ce14148d263787c2f95f4f8/app/escala/signals.py:73), app/ponto/portas/celula.py:303,437,1793, app/chamados/reconciliador.py:1603, app/ponto/services/fechamento.py:1681.
- O teste novo cristaliza essa mudança usando um pedido de regeneração. O aval fornecido não autoriza expressamente esse novo impedimento. app/folha/tests/test_porta_folha.py:43.
- **Cura menor:** delimitar no juiz o alcance autorizado do pedido financeiro, preservando as obrigações de batidas anteriormente enfileiradas.

**2. CLASSE — medida financeira falsamente verde depois da quinta falha.** [nao verificado]

- **Contra-exemplo:** mensal gravado com 2h de HE, apuração atual com 3h e pedido esgotado. O contador volta a incluir a pessoa, mas o cartão passa a ler as mesmas 2h gravadas que o comparador usa como referência. A diferença de 1h desaparece da comparação. app/relatorios/management/commands/cartao_x_txt_divergentes.py:63, app/relatorios/cartao_pela_celula.py:70-83,255-278.
- O teste da quinta falha substitui o comparador por uma resposta artificial. Por isso, não detecta o defeito. app/folha/tests/test_porta_conta_pendente.py:35-54.
- **Cura menor:** manter a apresentação marcada e devolver à medição das esgotadas a comparação entre as duas fontes existentes.

**3. CLASSE — medida incompleta das pessoas que aguardam conta.**

- **Contra-exemplo:** empresa com mensais existentes e uma nova pessoa com batida enfileirada, ainda sem mensal e sem `DiaPago`. A pessoa fica fora do universo medido e também do contador de exclusões. app/folha/porta_export.py:542-550,699-709,744.
- O contador cartão × TXT abrange todas as empresas ativas. A quantidade publicada de excluídos abrange somente a empresa medida. Uma pendência em outra empresa pode, portanto, reduzir a cobertura do contador sem aparecer no aviso. app/folha/porta_export.py:719-724,780,809, app/relatorios/management/commands/cartao_x_txt_divergentes.py:58-66.
- **Cura menor:** contabilizar as exclusões pelo mesmo universo de cada medida e publicar seu alcance.

**4. CLASSE — aprovação em lote omite pessoa pendente sem mensal.**

- **Contra-exemplo:** A aguarda sua primeira conta, B tem turno aberto e C pode ser aprovado. O lote aprova C e informa B. A não aparece na mensagem porque o universo inicial contém somente mensais abertos e a presença de B dispensa a conferência final da tranca. app/ponto/views.py:1312-1338,1361-1387,1411-1434.
- **Cura menor:** no lote da competência inteira, incluir na mensagem as pessoas pendentes sem mensal consultando o mesmo juiz.

**5. CLASSE — leitores de produção sem a marca obrigatória.**

| Porta | Contra-exemplo |
|---|---|
| Validação do TXT em PDF | Uma pessoa pendente tem rubrica gravada diferente da apuração atual. O PDF monta o TXT pelo gravado e apresenta seus valores sem a marca. app/folha/urls.py:35, app/folha/validacao_pdf.py:65-66,110-115, app/folha/export.py:832-836. |
| Retidos em PDF | Uma pessoa retida por furo e com conta pendente continua aparecendo com o número de dias retidos. app/folha/retidos_pdf.py:94-105. |
| Relatório de pendências do espelho | Uma pessoa pendente com furos existentes continua aparecendo com a quantidade de dias, sem marca. app/relatorios/views_pend.py:14-33,88-96, app/templates/relatorios/pendencias_espelho.html:50. |
| Espelho individual | A marca acompanha o total de trabalhadas. Os totais de noturnas e extras continuam em cartões próprios sem a marca. app/templates/ponto/espelho.html:40,60,64. |

- **Cura menor:** transportar a resposta do juiz até esses leitores e aplicar a apresentação prevista para cada um.

**6. CLASSE — gestão de HE incompleta.**

- **Contra-exemplo:** uma pessoa tem conta pendente, mas ainda não consta do retrato de HE. A tela e o PDF sequer perguntam por ela. Com retrato vazio, o serviço retorna antes de consultar o juiz. app/ponto/services/gestao_he.py:259-273, app/ponto/views.py:815,958-986.
- Quando a pessoa consta do retrato, a marca aparece, mas a linha ainda publica quantidades de dias e decisões. app/templates/ponto/gestao_he.html:123-130, app/ponto/views.py:861-864.
- **Cura menor:** completar o universo da apresentação com as pessoas pendentes e ocultar seus números nas linhas, preservando as portas de decisão.

**7. CLASSE — custo cresce com as obrigações excepcionais e com os leitores da medida.**

- **Contra-exemplo:** várias batidas sem pedido materializado após falha dupla. O juiz chama o julgador individualmente para cada batida, e cada julgamento carrega históricos, células e vínculos. app/ponto/services/conta_pendente.py:65-69, app/chamados/reconciliador.py:1812, app/ponto/turnos.py:3268,3154-3235.
- Na medida da porta, mesmo com o mapa já carregado, o espelho de cada pessoa volta a consultar o juiz. app/folha/porta_export.py:538,560,568, app/ponto/services/espelho.py:1369-1370.
- **Cura menor:** compartilhar o mapa carregado entre as testemunhas e alimentar em lote o julgamento das obrigações excepcionais pela autoridade existente.

**8. CLASSE — prova insuficiente para encerrar a fatia.**

- O teste dos dois TXT contempla igualdade de conteúdo, mudança de veredito, HE nova, isolamento entre cliques e conservação do carimbo. app/folha/tests/test_txt_conta_pendente.py:116-182.
- Os resultados da pista, os mutantes e as declarações dos construtores, anexos x_5 e x_6, não constam do dado recebido. A cópia também não contém metadados Git para confirmar o hash. [nao verificado].
- **Cura menor:** fornecer essas evidências para conferir a execução dos testes, as regressões plantadas e a identidade da cópia. [nao verificado]

## FILA

**1. Código sem leitor de produção encontrado.** `_dias_compactos` ainda possui testes, mas a busca encontrou somente sua definição e referências de teste. É código preexistente, sem porta de produção encontrada, por isso fica em fila. app/relatorios/services.py:146, app/relatorios/tests/test_pdf_realizado_do_dia.py:132-136, app/relatorios/tests/test_resumo_espelho_morto.py:38-48.

## RESPOSTAS ÀS DEZ PERGUNTAS

1. **Uma pergunta só — parcial.** Os leitores implementados centralizam a pendência em `conta_pendente`. O esgotado entra e o recuperável prevalece. Há leitores que ignoram a resposta ou sequer consultam o juiz, conforme B5 e B6. app/ponto/services/conta_pendente.py:48-73, app/chamados/reconciliador.py:1543,1603-1604.

2. **Chave desligada — regressão.** Pedidos antigos de regeneração passam a impedir aprovação, conforme B1. app/ponto/portas/celula.py:1793-1807, app/ponto/services/fechamento.py:1681-1688.

3. **Aprovar — parcial.** Individual e lote consultam novamente sob trava e pulam as pendentes com mensal. O lote pode omitir a pendente sem mensal, conforme B4. app/ponto/services/fechamento.py:1668-1716, app/ponto/views.py:1411-1434.

4. **TXT — caminho principal coerente, prova integral pendente.** O gerador recalcula em leitura, monta o arquivo pelos mesmos objetos e usa a pendência como trava do carimbo. A exceção da empresa sem mensal está implementada. Não encontrei alteração direta na decisão de entrada provocada pela nova trava. app/folha/views.py:248-315,345, app/folha/export.py:958-974. Igualdade executada na pista [nao verificado].

5. **Medida — falha.** Recuperáveis são retiradas do denominador principal, mas há perda da capacidade de detectar divergência nas esgotadas e lacunas na contagem das exclusões. app/folha/porta_export.py:538-566,709,744, app/relatorios/cartao_pela_celula.py:70-83,255-278.

6. **Telas, PDF e cartão — incompleto.** Calendário, espelho, cartão e retrato receberam a marca. Permanecem as portas de B5 e B6. A retirada da marca após baixa decorre do filtro `recalculado_em__isnull=True` e está contemplada no teste do retrato. app/chamados/reconciliador.py:1603, app/folha/tests/test_retrato_conta_pendente.py:31-42.

7. **Competência guardada/exportada — leitura financeira preservada no gerador.** A autoridade de leitura continua usando o gravado da guardada. As projeções de tela podem ocultar números enquanto houver pendência. A relavra da entregue fica sob a decisão L-113 fornecida. app/ponto/services/fechamento.py:663,804-806,2326-2334, app/ponto/services/fechamento_lista.py:122-131. Integridade efetiva dos arquivos anteriores na pista [nao verificado].

8. **Custo — parcial.** Três consultas sem obrigações, quatro com pedidos materializados comuns. O caminho excepcional cresce por batida e a medida volta a perguntar por pessoa, conforme B7. app/ponto/tests/test_conta_pendente.py:81-111, app/ponto/services/conta_pendente.py:33-69.

9. **Proibido — sem infração demonstrada no diff fornecido quanto a motor, migration, nova função mensal, aplicativo ou acionamento automático da chave.** A nova apuração auxiliar do calendário reutiliza a autoridade existente. app/ponto/services/espelho.py:191-197, app/ponto/registro_batida.py:171-189. Conferência independente do diff completo [nao verificado].

10. **Testes e juiz — parcial.** O teto 58 é o já autorizado. O teste da medida esgotada não protege contra o comparador tautológico. O novo juiz cadastrado é `conta_pendente`, e seus auxiliares têm consumidores identificados. app/core/tests/test_selo_performance.py:260-264, app/folha/tests/test_porta_conta_pendente.py:35-54, app/core/juizes.py:330, app/chamados/reconciliador.py:1837,1870.

**Dependência da fatia 1:** a igualdade do TXT depende de a decisão de HE e o veredito já estarem efetivos enquanto o mensal aguarda a fila. A fatia 2 lê essas respostas existentes. app/folha/export.py:1118-1134, app/folha/tests/test_txt_conta_pendente.py:137-182. Resultado após a correção da fatia 1 [nao verificado].

## 28/12 09:17 · sessao 9b7158f54c5d · FOLHA-GESTAO-ETAPA-3 · verificador · origem=Code

RESUMO: bloqueia 2 | fila 4 | commit 425afd1a7468da68406759168c6a67155d9dddd2 | proximo: volta 2, corrigir B3 e completar B4 | onde: app/folha/views_gestao.py:163

## Bloqueio por bloqueio

- **B1 — Fechou a classe.** Guarda e alcance cadastral deixaram de impedir a oferta. Permissão e tranca permanecem. V1, V2 e a matriz das guardas cobram essas condições. `app/folha/services/gestao_fechamento.py:130-142`, `app/folha/tests/test_gestao_volta1.py:31-46`, `app/folha/tests/test_gestao_atos.py:321`
- **B2 — Fechou a classe.** Oferta e porta consultam `fechamento_lido`. V4 cobre as duas direções da divergência entre gravado e lido. V5 cobre ausência de leitura. `app/folha/services/gestao_fechamento.py:139-142`, `app/ponto/views.py:1528-1558`, `app/folha/tests/test_gestao_volta1.py:47-77`
- **B3 — Fechou o caso original, criou outro defeito de navegação.** V6 exige atualização do contador, etiqueta e pessoa aberta após aprovação em outra sessão. `app/folha/tests/test_gestao_volta1.py:78-98`
- **B4 — Fechou o juiz e o filtro no universo comum.** V7 distingue rescisão vigente da fotografia e demissão posterior à janela. Falta igualdade em Todas quando existe empresa inativa. `app/folha/services/gestao_fechamento.py:57-103`, `app/folha/tests/test_gestao_volta1.py:100-109`
- **B5 — Fechou a oferta enganosa.** V8 derruba a retirada da condição que esconde PDF e Raio-X nas colunas. `app/templates/folha/_gestao_barra.html:7-13`, `app/folha/tests/test_gestao_volta1.py:111-121`

## Dois bloqueios restantes

**B3 — Recarregar elimina um filtro que continua válido.**

- Reprodução pelas portas: abrir Sem escala na Folha, aprovar por outra sessão uma pessoa sem escala e clicar na seta da primeira sessão. A pessoa continua pertencendo a Sem escala, mas `retorno_ato=1` substitui esse filtro por Aprovados. `app/folha/views_gestao.py:163-178,224-227`, `app/folha/services/gestao_fechamento.py:34-45`
- RED que falharia: ampliar V6 com Sem escala, exigindo depois do `HX-Redirect` a mesma pessoa, contador atualizado e conservação de `situacao=sem_escala`. O V6 atual cobre somente Total e Pendentes. `app/folha/tests/test_gestao_volta1.py:78-98`
- Bloqueia por regressão criada nesta volta. `CLAUDE.md:166-171`

**B4 — Todas pode omitir rescisões que a tela anterior conta.**

- Reprodução pelas portas: desligar uma pessoa dentro da janela, desativar sua empresa pelo formulário cadastral e consultar a mesma competência em Todas nas duas telas. A anterior inclui essa pessoa no universo. A Folha exclui a empresa inativa. `app/colaboradores/views.py:1690,597-638`, `app/colaboradores/services/estrutura.py:22-26`, `app/ponto/views.py:1141,1243`, `app/folha/services/gestao_fechamento.py:61-63`, `app/colaboradores/queries.py:78-86`
- RED que falharia: ampliar V7 com a desativação pela porta cadastral e comparar o contador e as identidades em Todas. Hoje V7 cobre empresas ativas. `app/folha/tests/test_gestao_volta1.py:100-109`, `app/folha/tests/test_gestao_folha.py:45-48`
- Bloqueia pela igualdade obrigatória da leitura. Ocorrência desse cenário em produção [nao verificado]. `app/docs/CORTES.md:2967`, `CLAUDE.md:166-171`

## Demais perguntas

- **Oferta e porta:** permanece a recusa por 12x36 sem âncora, que a tela anterior também permitia tentar. Conta vazia continua dispensada no ato individual. A tranca mantém a diferença expressamente determinada pelo corte. `app/templates/ponto/partials/painel_fechamento.html:80-104`, `app/ponto/views.py:1492-1494,1547-1564`, `app/docs/CORTES.md:2960`
- **Custo:** uma leitura online por pessoa aberta elegível, zero por linha fechada. Reabrir dispensa essa leitura. O recalculador recebe somente o PK individual e `somente_leitura=True`. `app/folha/views_gestao.py:190`, `app/folha/services/gestao_fechamento.py:134-142`, `app/ponto/services/fechamento.py:2277-2284`
- **Seta:** conserva empresa, competência, filtros cadastrais, grupos e ordenação. Reencontra a página da pessoa. Pode substituir Situação, conforme B3. Não há laço de redirecionamento, pois o destino é a tela inteira, sem `vista`. `app/folha/views_gestao.py:158-198,224-227,312-321`
- **Rescisão:** contador e filtro consultam o mesmo predicado e o fim da janela da empresa. Igualdade demonstrada por inspeção para o universo comum. Ressalva B4. `app/folha/export.py:54-60`, `app/ponto/services/fechamento_lista.py:122`, `app/folha/services/gestao_fechamento.py:91-103`
- **PDF e Raio-X:** perde-se a emissão direta em colunas. Recupera-se a fotografia por Ver por motivos, conservando os filtros comuns. O Raio-X dia a dia continua em Mais, com empresa escolhida. `app/templates/folha/_gestao_barra.html:7-15`, `app/folha/views_gestao.py:283-284,355-361`

## Itens da tabela

| Item | Conferência |
|---|---|
| R08 | Retorno ao endereço canônico recuperado. `app/folha/views_gestao.py:294`, `app/folha/tests/test_gestao_volta1.py:129-132` |
| A49/A50 | Explicações e indicação de Reavaliar recuperadas. `app/templates/folha/_gestao_pessoa.html:7-9`, `app/templates/folha/_gestao_colunas.html:28-31` |
| A74 | Empresa recuperada no detalhe, com ressalva de grafia na fila. `app/templates/folha/_gestao_pessoa.html:25` |
| A83–A85 | Vermelho no saldo negativo e etiquetas coloridas recuperados. `app/templates/folha/_gestao_pessoa.html:41-43` |
| A87/A88 | Destaques por estado recuperados. `app/templates/folha/_gestao_pessoa.html:47-52` |
| A91 | Carimbo com destaque verde recuperado. `app/templates/folha/_gestao_pessoa.html:27` |

## Regressões e fila

- Retrato, PDF e Raio-X conservam o leitor compartilhado. Seus corpos ficaram fora do diff da volta. `app/folha/views_retrato.py:306,418,552`
- Os leitores de escala conservam carga completa por padrão. A equivalência dos cinco vínculos ganhou asserção explícita. `app/escala/alimentacao.py:155-168,382-403`, `app/escala/tests/test_carregadores_contrato.py:164`
- Nenhum afrouxamento material identificado nos testes vizinhos. O selo SQL isola o leitor individual e o teste TXT cobra duas leituras reais, somente de leitura. `app/folha/tests/test_gestao_folha.py:1021,1075-1078`, `app/folha/tests/test_gestao_txt.py:273-277`
- A retirada da condição redundante de HE permanece equivalente pelos produtores atuais. Fotografias históricas divergentes [nao verificado]. `app/folha/views_gestao.py:55-66`, `app/folha/portas_retencao.py:67-68`

**Fila — quatro itens**

1. A49 — cores do percentual e da etiqueta de vigência. Construtor Folha. `app/templates/ponto/_fech_linha.html:7-13`
2. A74 — o detalhe pode apresentar nome fantasia onde o anterior mostrava razão social. Construtor Folha. `app/colaboradores/models.py:165`, `app/templates/ponto/partials/painel_fechamento.html:7`
3. V10 — custo com crescimento da própria fotografia ainda sem medição. Construtor, testes. `app/folha/tests/test_gestao_volta1.py:143-163`
4. A65 — persistência da preferência de ordenação. Ronald. `app/static/js/hasner-table.js:192-219`

**Limite:** execução independente dos testes, hash Git, tempos efetivos e dados de produção [nao verificado]. Os portões posteriores ficam fora dos dois bloqueios. [nao verificado]

## 28/12 09:17 · sessao bed2bc6ac2f7 · EVENTO-PRESO-PELA-CONVERSA · construtor · origem=Code

RESUMO: verde | produto 6 de 8, teste 110 de 110 | proximo: Code certificar RED-CERTO e opus conferir diff | onde: app/chamados/reconciliador.py:1842

A cura foi construída. A conversa exclusivamente dependente de decisão humana libera o evento. Os demais impedimentos continuam adiando a baixa. `app/chamados/reconciliador.py:1842-1844`

### REDs para certificação

| RED | Trecho correto → mutante | Testemunha esperada |
|---|---|---|
| E1 | `adiar |= (...)` → `adiar = True` | Baixa do evento, chamado vivo, conversa intacta e zero nota. `test_evento_preso_pela_conversa.py:30` |
| E2 | `PerguntaDisputa.acordar_celulas(eventos)` → `pass` | A validação deixa de emitir o novo evento. `test_evento_preso_pela_conversa.py:39` |
| E3 | `impedimentos != [CSF_COM_CONVERSA_PRESERVADO]` → `CSF_COM_CONVERSA_PRESERVADO not in impedimentos` | Baixa indevida na presença de relógio ou órfã. `test_e4b_c5_sem_banco.py:362` |
| E4 | `adiar = adiar_csf or _orf['adiadas'] > 0` → `adiar = _orf['adiadas'] > 0` | Perda da reentrega na virada. `test_e4b_c5_sem_banco.py:449` |
| E5 | `adiar \|= (...)` → `adiar = (...)` | O último chamado libera indevidamente o grupo. `test_e4b_c5_sem_banco.py:362` |
| E6 | Remover `or not perguntas_que_seguram_csf(ch)` | Baixa prematura diante de decisão adiantada. `test_evento_preso_pela_conversa.py:74` |
| E7 | `not perguntas_que_seguram_csf(ch)` → `set(perguntas_que_seguram_csf(ch)) != set(perguntas_que_seguram_csf(ch, agora=agora))` | Retenção indevida enquanto outra pergunta ainda depende de decisão humana. `test_evento_preso_pela_conversa.py:77` |

### Selos existentes ajustados

- `app/ponto/tests/test_e4b_c5_sem_banco.py:339,360` — passam a exigir a baixa do evento.
- `app/ponto/tests/test_e4b_c12_conversa.py:188` — exige baixa após o teto.
- `app/chamados/tests/e4b_c7_mutantes.py:82,231` — âncoras atualizadas.

As afirmações existentes sobre a preservação dos chamados foram mantidas.

### Conferência

Os seis arquivos autorizados estão no diff. A análise sintática AST, a unicidade das âncoras alteradas e o `git diff --check` passaram.

Suíte, execução dos REDs, morte dos mutantes e efeito em produção [nao verificado]. Diff entregue sem commit. [nao verificado]

## 28/12 09:07 · sessao 03827bf34e92 · EVENTO-PRESO-PELA-CONVERSA · construtor · origem=Code

RESUMO: parou | produto 0 de 6, teste 0 de 80 | proximo: resolver a reativação pelo relógio | onde: app/chamados/models.py:5265

## Passo 0 — censo

| Verificação | Resultado | Fonte |
|---|---|---|
| Histórico `git log -S` | Encontrei a origem da retenção na E4B, commit `02323526d`. O corte exige preservar o chamado diante da conversa. Obrigação independente de preservar o evento [nao verificado]. | `app/docs/PROMPTS.md:3504` |
| Resposta validada | Emite pelo `registrar`. | `app/chamados/services/validacao.py:177`, `app/chamados/models.py:5361` |
| Resposta recusada ou apagada | Emite por `reabrir_para_correcao`. | `app/chamados/services/disputa_emissao.py:1871,1891` |
| Resposta trocada | Emite pelo `registrar`. | `app/chamados/services/disputa_emissao.py:1736` |
| Resposta materializada | Emite pelo `registrar` ou pelo signal do save. | `app/chamados/models.py:3938`, `app/chamados/signals.py:291` |
| Pergunta repassada | Emite para o destino anterior e o atual. | `app/chamados/services/fio.py:1415-1422,2859` |
| Pergunta encerrada | Emite pela porta do carimbo. | `app/chamados/models.py:3990,5361` |
| Disputa encerrada | Recusa resposta sem veredito. O encerramento das perguntas admitidas emite. | `app/chamados/models.py:2287,2371` |
| Desligamento | Não emite na cascata. A própria cascata encerra os chamados. | `app/chamados/models.py:5358-5361`, `app/colaboradores/services/desligamento.py:251-254` |
| Pergunta ou disputa apagada | Nenhuma porta operacional encontrada. Perguntas com atos possuem proteção contra exclusão. Exclusão de legado em produção [nao verificado]. | `app/chamados/models.py:3022,4859,4967` |
| Dia reapontado | Emite pelo save e acorda a célula anterior quando vinculada. | `app/chamados/services/fio.py:1532-1534` |
| Chamado reaberto | Emite pelo signal para chamado de turno vinculado à célula. A ressuscitação de perguntas também emite. | `app/chamados/signals.py:216-232`, `app/chamados/models.py:1793` |
| Competência trancada | Não emite diretamente. A guarda da conversa usa `ignorar_tranca=True`. | `app/ponto/services/fechamento.py:1804-1812`, `app/ponto/supra_juiz.py:758` |
| Competência destrancada | As reaberturas de perguntas e chamados passam pelas respectivas portas de emissão. | `app/chamados/services/competencia_trancada.py:283,294` |
| **Relógio alcança ato compensador ou carimbo futuro** | **Não emite na passagem do instante.** | `app/chamados/models.py:5056,5265`, `app/chamados/juizes.py:1608-1616` |

## Impedimento à construção — passo 0(c)

O código de produção admite expressamente carimbos adiantados que aguardam o relógio alcançá-los. `app/chamados/models.py:1777-1778`

O cenário de perda é dedutível por leitura:

1. Uma compensação pode receber instante futuro pela regra `max(agora, ultimo ato)`. `app/chamados/models.py:5265`
2. Seu evento é emitido imediatamente. `app/chamados/models.py:5361`
3. O consumidor pode ler esse evento antes de a compensação se tornar vigente. A conversa ainda impede a retirada. `app/chamados/reconciliador.py:1682-1684`, `app/chamados/models.py:5056,2140`
4. Se o evento receber baixa, alcançar o instante futuro não provoca nova emissão. `app/chamados/reconciliador.py:1732`, `app/chamados/juizes.py:1596-1616`

A função que decide adiar recebe apenas a lista de impedimentos. O mesmo `CSF_COM_CONVERSA_PRESERVADO` representa a espera por decisão humana e a espera pela vigência de uma decisão já gravada. Não há informação suficiente nessa lista para distinguir os casos em uma condição. `app/chamados/reconciliador.py:1836-1841`, `app/ponto/supra_juiz.py:713-715`

Ocorrência desse cenário entre os 617 eventos da sonda [nao verificado].

## REDs

Pela parada obrigatória do passo 0(c), nenhum RED foi escrito ou executado.

| RED | Defeito literal a provar |
|---|---|
| E1 | `adiar = True` — `app/chamados/reconciliador.py:1841` |
| E2 | Suprimir `PerguntaDisputa.acordar_celulas(eventos)` — `app/chamados/models.py:5361` |
| E3 | Adiar somente quando a conversa estiver ausente da lista — `app/chamados/reconciliador.py:1840-1841` |
| E4 | Suprimir `adiar_csf` da composição do adiamento — `app/chamados/reconciliador.py:1798` |
| E5 | Substituir a acumulação do adiamento pela atribuição do resultado do último chamado — `app/chamados/reconciliador.py:1831-1841` |

## Selos existentes

- `app/ponto/tests/test_e4b_c5_sem_banco.py:338,359` — esperam evento pendente exclusivamente pela conversa.
- `app/ponto/tests/test_e4b_c5_sem_banco.py:446-447` — preservam a reentrega pela virada.
- **Fora da lista autorizada:** `app/ponto/tests/test_e4b_c12_conversa.py:188` também exige evento pendente depois do teto, enquanto aguarda a conversa. A linha precisaria acompanhar a nova regra.

A cópia termina sem alterações. Suite, REDs, mutantes e incidência efetiva da saída temporal em produção [nao verificado]. [nao verificado]

## 28/12 09:06 · sessao b7ce0122a6f9 · HOLERITE-UM-ENVIO-POR-VEZ · leitura · origem=Code

RESUMO: não é obra | envios cruzados 0 | pessoas 0 | saída: só registro | onde: app/holerite/servicos.py:92-115

**1. Portas e proteções existentes**

- **Validar e enviar** — A corrida existe. Dois POSTs podem ler `avisado_em=None` e ambos disparar o push antes do carimbo. O `transaction.atomic` não serializa essa leitura. `app/holerite/views.py:605-619`, `app/holerite/servicos.py:92-115,144-157`.
- **Reenviar** — Exclui quem já leu e aplica trava de 24 horas, mas usa o carimbo previamente carregado. Dois reenvios simultâneos podem passar. `app/holerite/views.py:734-747`, `app/holerite/servicos.py:17,96-115`.
- **Envio em lote** — Acima de 50 alvos, cada requisição cria seu próprio `EnvioHolerite`. O estado em curso controla o progresso, sem exclusão por empresa e competência. `app/holerite/views.py:600-649`, `app/holerite/models.py:237-298`.
- **Histórico de lotes** — Também permite duplicação. Verifica o carimbo do lote antes de enviar e grava depois. `forcar=1` permite reenvio deliberado. `app/holerite/views.py:1748-1783`, `app/holerite/urls.py:39`.
- **Tarefa** — `lembrar_holerites` seleciona, envia e carimba depois. Pode cruzar com envio manual quando executada com `--apply`. Está fora da programação automática na cópia. `app/holerite/management/commands/lembrar_holerites.py:77-105`, `app/config/crons.py:1518`.
- **Botão** — Desabilita o elemento durante o POST. Filtrar ou reabrir a gaveta recria o botão, permitindo outro disparo. `app/templates/holerite/_celula_lista.html:20-42`, `app/templates/core/_filtro_universal.html:20-24`, `app/templates/core/_drawer_generico.html:24-40`.

**2. Cinco perguntas da ENTRADA-DE-OBRA**

1. **Já faz ou é produção?** Existe caminho de produção capaz de duplicar o aviso. Ocorrência efetiva [nao verificado]. `app/holerite/urls.py:14-17`, `app/holerite/servicos.py:92-115`.
2. **Quanto afeta?** Sonda fornecida — 1 envio concluído, 105 alvos, competência 08/2026, duração de 1 segundo, 0 pares simultâneos, 0 pessoas nos dois, 6 linhas na trilha e 419 holerites avisados. Linha da sonda [nao verificado]. Cruzamentos envolvendo requisições diretas, histórico e tarefa, assim como minutos de impacto, [nao verificado].
   - Dois disparos bem-sucedidos representam um aviso adicional no celular e atualização do carimbo. Uma corrida com falha também pode afetar os metadados do aviso. Não há cálculo ou alteração de valores do holerite nesse caminho. `app/holerite/servicos.py:109-140`.
3. **Cabe em saída existente?** Sim, manter o registro do risco, diante do impacto medido abaixo de 10 colaboradores. `CLAUDE.md:268-272`.
4. **Depende de juiz em obra?** O caminho de envio não exige alteração do juiz da folha. Dependência com outra obra viva [nao verificado]. `app/holerite/servicos.py:76-140`.
5. **Apetite?** Zero fatias e zero voltas de construção neste momento. `CLAUDE.md:277-283`.

**3. Saída**

Só registro. Reavaliar a abertura se forem comprovados avisos duplicados involuntários atingindo pelo menos 10 colaboradores, medidos por competência, e o caso superar as demais perguntas da entrada. `CLAUDE.md:263-283`.

## 28/12 08:57 · sessao 64abb3f6d791 · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: bloqueia 4 | fila 1 | commit b8fd71ad6f317b567636067e5fcf814a362acc0a | proximo: encerrar a obra e devolver ao responsável | onde: app/chamados/views_cobrar.py:208

### 1. Os 14 bloqueios

**Laudo x_3**

1. **Fechou a classe — validação parcial.** Releitura dentro do atomic, união das metades gravadas e retirada das recusas superadas pelo par. `app/chamados/services/validacao.py:1318,1393-1404`. REDs P1 e P2, `app/chamados/tests/test_resolver_validacao_lote.py:254,409,430`.
2. **BLOQUEIA — convivência de versões.** A nota durável protege após sua gravação. Durante o HUP, o processo antigo ainda pode enviar enquanto o novo tem somente a reserva. C8 demonstra essa duplicidade e a aceita. `bin/deploy.sh:302-305,335`; `app/chamados/tests/test_resolver_cobrar_massa.py:416-425`. Versão efetivamente anterior ao pouso [nao verificado].
3. **BLOQUEIA — cobrança parcial.** Fecharam os três cenários testados, mas permanece a classe de atribuição incorreta do resultado. O leitor da interrupção consulta a pessoa e o dia corrente, sem identificar a tentativa interrompida. `app/chamados/views_cobrar.py:208-226`. REDs `app/chamados/tests/test_resolver_cobrar_massa.py:338,361,379`.

**Laudo x_4**

4. **Fechou a classe — conversa entre contas, clientes e chamado encerrado.** Identidade vinculada ao usuário e schema, com releitura sob trava. `app/chamados/views_resolver.py:523,544-552`. REDs P3/P4, `app/chamados/tests/test_resolver_conversa.py:98,107`; `app/tenants/test_isolamento.py:67`.
5. **Fechou a classe — telefone.** Exige `ver_cadastro`. RED P5. `app/chamados/views_resolver.py:521`; `app/chamados/tests/test_resolver_conversa.py:145`.
6. **BLOQUEIA — leitura sem exibição.** O carimbo continua confirmado antes de entregar a resposta ao navegador. `app/chamados/views_resolver.py:552-558`. R9 cobre somente falha anterior ao commit. `app/chamados/tests/test_resolver_conversa.py:177`.
7. **Fechou a classe — fotografia da resposta administrativa.** Estado anterior relido sob trava e posterior relido antes da auditoria. RED Q6, controle legado Q7. `app/chamados/services/fio.py:1281,1324`; `app/chamados/tests/test_resolver_repasse_sem_reenvio.py:92,106`.

**Laudo x_5**

8. **Fechou a divergência entre declaração apresentada e resposta vigente.** Recusa sob trava e segunda conferência na validação. REDs H1–H3. `app/chamados/services/declaracao_texto.py:747-757`; `app/chamados/services/validacao.py:787`; `app/chamados/tests/test_resolver_mais_fio.py:197,202,211,218`.
9. **Fechou a classe das notas automáticas do retorno.** Exclusão pelo prefixo do produtor, preservando a nota humana comum. RED H4/H5. `app/ponto/services/regularizacao.py:137`; `app/chamados/services/declaracao_texto.py:641`; `app/chamados/tests/test_resolver_mais_fio.py:228`.
10. **Fechou o repasse repetido de marcos já perguntados.** Oferta filtrada e push condicionado ao nascimento efetivo. REDs Q1–Q3. `app/chamados/services/disputa_emissao.py:1461,1609-1645`; `app/chamados/tests/test_resolver_repasse_sem_reenvio.py:45,50,68`.

**Laudo x_6**

11. **Fechou a classe — resposta posterior ao Reenviar.** A identidade inclui conteúdo, instante, destino e data. RED Q4. `app/chamados/services/fio.py:922`; `app/chamados/services/validacao.py:1219`; `app/chamados/tests/test_resolver_repasse_sem_reenvio.py:73`.
12. **BLOQUEIA — conferência de data.** Fecharam a troca de pergunta, reapontamento e mudança dos dias com o formulário completo. Ainda se pode omitir a confirmação pela própria origem Resolver. `app/chamados/views.py:1455-1466`; `app/chamados/tests/test_resolver_mais_portas.py:150,166,177`.
13. **Fechou a classe — contagem da recobrança.** Oferta e escritor usam as mudas vivas. RED Q5. `app/chamados/services/disputa_emissao.py:2053`; `app/chamados/tests/test_recobrar_questionario.py:144`.
14. **Fila — números internos nas recusas.** Permanece a frase com PK da disputa. M20 verifica apenas o tipo de resultado. Defeito de apresentação, sem violação demonstrada de escrita ou autorização. Dono Chamados. `app/chamados/models.py:2224-2228`; `app/chamados/services/acoes_disputa.py:295-309`; `app/chamados/tests/test_resolver_mais_portas.py:256`.

### Reprodução dos quatro bloqueios restantes

- **Recarga.** Cobrar individual no processo antigo, pausar antes da nota, recarregar e cobrar em massa pelo novo. Ambos enviam. C8 já contém a sequência. Um RED exigindo um único push falharia. `app/chamados/tests/test_resolver_cobrar_massa.py:416-425`.
- **Trilha parcial.** Cobrar em massa antes da meia-noite, reservar a segunda pessoa e interromper seu push após a virada. A trilha consulta o novo dia e omite a reserva incerta do anterior. RED derivado de V2_interrupcao_no_segundo_push com o relógio de C9, exigindo um incerto. `app/chamados/views_cobrar.py:92-108,208-214`; `app/chamados/tests/test_resolver_cobrar_massa.py:379,481`.
- **Conversa.** Clicar em Ver a conversa e perder a resposta HTTP após o commit. O destaque desaparece sem a conversa aparecer. RED derivado de R9 exigindo preservação do não lido após perda da resposta. `app/chamados/views_resolver.py:552-558`; `app/chamados/services/painel.py:365-370`; `app/templates/chamados/partials/_js_resolver.html:537-549`.
- **Conferir data.** Abrir uma oferta, trocar a URL para outra pergunta divergente e retirar os três campos de identificação, mantendo `X-Resolver: 1` e a justificativa. A porta entra no caminho de confirmação opcional e pode carimbar a outra pergunta. RED derivado de P6, exigindo recusa sem carimbo. `app/chamados/views.py:1461-1466`; `app/chamados/services/validacao.py:1180-1189`.

Os quatro atingem entrega obrigatória, fidelidade da trilha ou identidade do ato, conforme `CLAUDE.md:167-172`.

### 2–7. Conferências transversais

- **Cobrança.** Falha comprovada libera, timeout e resultado desconhecido reservam. Dois cliques na mesma versão estão cobertos pelos três C5. C3 compara destinatários das duas telas, inclusive empresa e praça. `app/chamados/fcm_utils.py:59-105`; `app/chamados/tests/test_resolver_cobrar_massa.py:184,293-299,427,447`.
- **Hora confirmada.** A divergência passa a impedir gravação. O defeito do mês permanece e pode produzir uma recusa adicional onde antes se validava silenciosamente outra hora. A guarda reduz aplicações divergentes. O leitor permanece intocado, e H1 substitui deliberadamente o texto automático no preparo. `app/chamados/services/declaracao_texto.py:29-40,453-455,747-757`; `app/chamados/tests/test_resolver_mais_fio.py:178-188`. Alcance em produção [nao verificado]. Fora da contagem de bloqueios.
- **Lote.** Contagem parcial deduplicada pelo conjunto de perguntas validadas. Retorno completo legado continua usando `validadas` e `recusados` anteriores. `app/chamados/services/validacao.py:1318-1324,1397-1424`.
- **Mais.** Reenviar distingue correção de recobrança, mostrando quantidade e dias. Perguntar anuncia atendimentos. Repasse sem nascimento fica sem push. `app/chamados/services/resolver_caso.py:323-336,364-369`; `app/chamados/services/disputa_emissao.py:1461`.
- **Central e demais consumidores.** Lote legado e IA preservam a entrada comum. Fio antigo sem envelope continua conferindo data. Chamadores do repasse compartilham a supressão de push autorizada. `app/chamados/views_cobrar.py:371`; `app/core/views_ia.py:186`; `app/chamados/tests/test_resolver_mais_portas.py:177`; `app/chamados/services/cobrar_dia.py:49`; `app/chamados/services/pergunta_no_app.py:299`.
- **Testes vizinhos.** O teste de declaração divergente foi fortalecido. O teste de carimbo composto conserva suas asserções. O teste sem banco passou a usar um dublê da prévia, perdendo a execução do leitor real naquele sítio, coberta agora por Q4. `app/chamados/tests/test_e4c_f5_voltaB_sitios.py:224`; `app/chamados/tests/test_e4c_f5_voltaD_portas.py:123-136`; `app/chamados/tests/test_saida_noturna_c45_sem_banco.py:380,518`; `app/chamados/tests/test_resolver_repasse_sem_reenvio.py:73`.

Identidade criptográfica da cópia, execução independente dos testes e ocorrência em produção [nao verificado]. [nao verificado]

## 28/12 08:56 · sessao 095f34687ef2 · PILHA-DA-BATIDA-RECALCULO-INLINE · construtor · origem=Code

RESUMO: verde | produto 29 de 35, teste 90 de 90 | proximo: Code conferir RED-CERTO e mutantes | onde: app/chamados/reconciliador.py:1695

## Laço novo

- A primeira leitura conserva a prioridade financeira e guarda os grupos ordinários.
- Cada volta executa os pedidos, as recuperações e um grupo ordinário.
- Antes do próximo grupo, consulta novamente as obrigações financeiras.
- Uma regeneração recém-chegada é incorporada ao grupo do colaborador. Sua falha permanece registrada durante a passada inteira.
- Vencido o prazo, termina os grupos já lidos.
- Cada pedido recebe a hora de sua leitura. Os grupos guardam a hora correspondente à última leitura que os compôs.

`app/chamados/reconciliador.py:1718-1810`

## Custo

**Três consultas de descoberta por grupo**, enquanto houver prazo.

Uma de pedidos financeiros e duas de recuperação. A consulta de pedidos vem primeiro, com filtro financeiro e sem ordenar por `Case` entre grupos. As recuperações conservam as consultas existentes. O custo delas com centenas de grupos ainda precisa ser medido.

P6 exige exatamente 12 consultas para três grupos, incluindo a leitura final vazia.

`app/chamados/reconciliador.py:1723-1733`, `app/ponto/registro_batida.py:383-395`, `app/ponto/tests/test_batida_recalculo_fila_igualdade.py:134-142`

## RED e mutantes

| RED | Defeito e cura em trechos literais | Mutante a executar pelo Code |
|---|---|---|
| P1 | Antes `for cid, lote in por_colab.items()`. Depois `por_colab.pop(proximo)`. | Restaurar o despacho de todos os grupos na mesma volta. A conta ficará depois do terceiro grupo. `reconciliador.py:1755`, `test_batida_recalculo_fila_igualdade.py:80` |
| P2 | `obrigacoes_sem_pedido_recalculo(...)` passa a ser consultada entre grupos. | Substituir por `[] if por_colab else obrigacoes_sem_pedido_recalculo(...)`. A recuperação perderá a prioridade. `reconciliador.py:1733`, `test_batida_recalculo_fila_igualdade.py:84` |
| P3 | Antes `falhas_regen = {}` dentro da volta. Depois, inicialização fora do laço. | Reinserir `falhas_regen = {}` antes de `trabalhos = chain(...)`. O terceiro grupo será entregue indevidamente. `reconciliador.py:1719`, `test_batida_recalculo_fila_igualdade.py:88` |
| P4 | Mantidos `lidos.update(...)` e `recuperacoes_lidas.update(...)` entre todas as voltas. | Remover cada atualização separadamente. Haverá repetição de eventos ou tentativas de recuperação. `reconciliador.py:1742-1743`, `test_batida_recalculo_fila_igualdade.py:103` |
| P5 | Antes `agora` do lote inteiro. Depois `instante = horas_grupos.pop(colab_id) if etapa == 'comum' else agora`. | Substituir o último `agora` por `min(horas_grupos.values(), default=agora)`. O pedido novo receberá a hora antiga. `reconciliador.py:1760`, `test_batida_recalculo_fila_igualdade.py:121` |
| P6 | Antes leitura integral. Depois `pendentes.filter(pedido_recalculo__isnull=False, recalculado_em__isnull=True)` entre grupos. | Substituir esse filtro por `pass`. A asserção das consultas financeiras falhará. `reconciliador.py:1729`, `test_batida_recalculo_fila_igualdade.py:134` |

A mordida de cada RED e mutante está especificada, mas sua execução permanece [nao verificado].

## Testes atuais [nao verificado]

Nenhum teste anterior foi alterado. A comparação por AST confirmou a preservação dos métodos existentes de `ContaNaFila` e a inclusão dos seis RED. [nao verificado]

`app/ponto/tests/test_batida_recalculo_fila_igualdade.py:40-147`

## Conferência pendente

- RED no código-base, GREEN na cura, mutantes e suíte pelo Code [nao verificado]. [nao verificado]
- Plano das consultas e nova medida A/B no pico [nao verificado].
- Leitura final pelo opus [nao verificado].

Diff entregue na cópia, sem commit. Sintaxe por AST e `git diff --check` conferidos nos dois arquivos autorizados. [nao verificado]

## 28/12 08:51 · sessao 25dc2c8faa40 · PILHA-DA-BATIDA-RECALCULO-INLINE · leitura · origem=Code

RESUMO: CSF com conversa preservada | pessoas 12 | eventos 617 | alguém perde algo: não | destino: fatia | onde: app/chamados/reconciliador.py:1938

Perda efetiva em produção [nao verificado]. Números da sonda raspada fornecida.

**1. Impedimentos**

| Impedimento | Pessoas | Eventos retidos no grupo | Passa sozinho? |
|---|---:|---:|---|
| `CSF_COM_CONVERSA_PRESERVADO` | 11 | 613 | Não. Aguarda decisão sobre resposta já recebida. `app/chamados/models.py:2140-2148` |
| `COBRANCA_ORFA_REGENERACAO` | 1 | 120, incluídos nos 613 | Não. A reescrita é posterior à cobrança. `app/escala/services/regeneracao.py:108-155` |
| Outro, col556 | 1 | 4 | [nao verificado] |

- Conversa exclusivamente, em 10 pessoas. Eventos/dias informados: col1086 98/14, col902 95/13, col814 73/14, col874 60/12, col1067 49/14, col392 48/6, col161 30/5, col1099 26/5, col109 9/3, col575 5/2.
- Ambos os impedimentos: col1039, 120 eventos/34 dias. Outro: col556, 4 eventos/1 dia. A sonda não individualiza o impedimento por evento. `app/chamados/reconciliador.py:1786-1793`
- Só o `CSF_AGUARDA_RELOGIO` e o `TETO` das perguntas órfãs podem desaparecer exclusivamente pela passagem do tempo. `app/ponto/supra_juiz.py:698-710`; `app/chamados/reconciliador.py:1403-1420`

**2. O que acorda novamente a tarefa**

- **Resposta ou decisão do DP:** `DecisaoPergunta.registrar` chama `PerguntaDisputa.acordar_celulas`, incluindo os dias das cobranças de origem e destino. O save avulso também emite pelo signal. `app/chamados/services/disputa_emissao.py:1735-1737`; `app/chamados/services/validacao.py:166-180`; `app/chamados/models.py:4025-4071,5361`; `app/chamados/signals.py:279-291`.
- **Célula refeita:** regeneração, edição e reversão têm portas de emissão. A alteração de ata/veredito também emite. `app/ponto/portas/celula.py:405,827,1594,1810-1828`. A mera reescrita posterior mantém a cobrança órfã. `app/escala/services/regeneracao.py:118-127`.
- **Ressalva da órfã:** uma alteração exclusivamente no contexto que esvazie `marcos_faltantes` libera o impedimento sem emitir evento pela própria porta. Dar baixa antecipadamente poderia perder essa retratação. Alcance desse caminho em produção [nao verificado]. `app/escala/services/regeneracao.py:148-155`; `app/chamados/services/contexto.py:90-105`; `app/chamados/signals.py:204-209`.
- **Competência entregue:** registrar o TXT não emite `EventoCelula`. A conversa continua protegida mesmo sob tranca (`ignorar_tranca=True`). Trancar tem sua própria porta de encerramento e encaminhamento ao DP. `app/folha/models.py:204-217`; `app/ponto/supra_juiz.py:757`; `app/chamados/services/competencia_trancada.py:209-240`.

**3. Efeito sobre pessoas e admin**

- O adiamento impede a baixa após executar retratações, perguntas, fábrica e decisão de HE. A conta possui despacho financeiro próprio. O desperdício de processamento está comprovado. `app/chamados/reconciliador.py:1739-1749,1769-1793,1883-1901`.
- O admin possui a Central de Chamados, com **Validar** e **Decidir**, e a lista diagnóstica de respondidos aguardando decisão. A localização individual dos chamados da sonda nessas telas depende de filtros e créditos das perguntas [nao verificado]. `app/chamados/views.py:812-839`; `app/chamados/catalogo/natureza.py:41-64`; `app/chamados/services/fila_por_causa.py:214-227`.
- Para cobranças órfãs existe `fila_de_orfas`; sua exposição numa tela [nao verificado]. `app/escala/services/regeneracao.py:158-195`.

**4. ENTRADA-DE-OBRA**

1. **Já faz ou é produção?** Defeito de produção na baixa da fila, comprovado pela sonda. `app/chamados/reconciliador.py:1937-1939`; `CLAUDE.md:259-261`.
2. **Quanto afeta?** 12 colaboradores, 617 eventos. O detalhamento contém 21 chamados em 21 pares colaborador/dia, distribuídos por 11 datas. O total declarado de 22 conversas diverge dos 21 detalhados. Também há divergência entre os 21 dias do cabeçalho e os 34 de col1039. Minutos por competência, universo completo e competência anterior [nao verificado]. `CLAUDE.md:262-269`.
3. **Cabe em saída existente?** As decisões humanas cabem na Central. A retenção repetida exige cura no consumidor. `app/chamados/views.py:812-839`; `CLAUDE.md:270-273`.
4. **Depende de juiz em obra?** A cura usa os impedimentos existentes. O brief preserva os juízes de dia e competência. `app/docs/RELATO.md:24554`.
5. **Apetite:** segunda volta da fatia 1, dentro do contrato de duas voltas. Bug provado no caminho bloqueia o pouso. `app/docs/BACKLOG.md:826`; `CLAUDE.md:167-169,278-282`.

**5. Menor conserto demonstrável**

- Uma linha em `app/chamados/reconciliador.py:1938`: `adiar |= any(m != 'CSF_COM_CONVERSA_PRESERVADO' for m in impedimentos)`. Autoriza a baixa quando só a conversa impede, mantendo-a preservada. As portas de decisão já acordam a cobrança novamente. Potencial de liberar 493 eventos de 10 pessoas pela sonda.
- Manter relógio, TETO e os demais impedimentos até provar suas portas de reativação, especialmente a alteração isolada do contexto da órfã. `app/chamados/reconciliador.py:1895`; `app/ponto/supra_juiz.py:692-712`.
- **Quem mais lê:** o consumidor, o contador `adiados` do comando e os selos existentes. `app/chamados/reconciliador.py:1883-1895`; `app/chamados/management/commands/consumir_eventos_celula.py:31-35`; `app/ponto/tests/test_e4b_c5_sem_banco.py:344-365`.
- **RED:** consumir um grupo com conversa preservada, exigir baixa com chamado vivo, decidir pela porta real, exigir evento novo e retratação na rodada seguinte. Preservar o teste da virada e acrescentar o caso misto com relógio. Os selos atuais esperam retenção da conversa e precisam ser ajustados a essa prova. `app/ponto/tests/test_e4b_c5_sem_banco.py:346-365,430-454`; `app/chamados/tests/e4b_c7_mutantes.py:231-233`. RED executado [nao verificado].

## 28/12 08:45 · sessao 69b33a727a96 · PILHA-DA-BATIDA-RECALCULO-INLINE · leitura · origem=Code

RESUMO: confirmada | conta espera: minuto 0–15 s (ideal), lote [nao verificado], conta [nao verificado] | presos 620 de 16 pessoas (contagem do log) | conserto: ~25–40 linhas em app/chamados/reconciliador.py:1749 | destino: volta 2

### 1. De onde vêm os 30 s e os 72,6 s

- **Confirmada.** A prioridade é aplicada no SELECT de até 500 eventos. O consumidor monta os trabalhos financeiros, recuperações e grupos ordinários, executa todos e somente depois verifica o prazo e consulta novamente a fila. Uma conta recém-chegada espera o lote corrente. (`app/chamados/reconciliador.py:1722-1749,1798`)
- A medida B registra fila p50 **27,2–27,9 s** e pior **71,0 s**. A conta efetivamente visível tem p50 **30,0–31,2 s** e pior **72,622 s**. (`x_1_medida_f1.txt:3,5,7`)
- Há uma particularidade importante: `recalculado_em` recebe o instante de abertura do lote. Portanto, a medida da fila representa aproximadamente a espera até a seleção. O restante inclui execução, travas e observação após commit. A diferença entre as medianas é de 2,3–3,3 s, mas a duração isolada da conta é [nao verificado]. (`app/chamados/reconciliador.py:1721,1766,1833`; `app/ponto/portas/celula.py:1747`)
- **Virada do minuto:** pelo perfil das 27 batidas, considerando somente disparos a cada 60 s, a espera teórica seria p50 42 s e máximo 58 s. Com consulta contínua nos primeiros 45 s, 19 das 27 chegam durante a janela ativa e oito fora dela, com espera teórica p50 0 s e máximo 12 s. (`x_1_medida_f1.txt:3`; `app/chamados/reconciliador.py:1545,1726-1733`)
- O roteiro reproduz a cadência de 60 s, a trava exclusiva, o prazo de 45 s e o salto de disparos atrasados. Nas seis rodadas houve três disparos e um salto por rodada. A produção também registra execuções concorrentes recusadas. (`x_2_roteiro.py:executar_cron`; `x_1_medida_f1.txt:2-7`; `app/config/crons.py:446`; `app/chamados/management/commands/consumir_eventos_celula.py:18-31`)
- A sombra limita o runner a uma CPU e exclui sessões externas. Sua equivalência de capacidade com produção e a decomposição exata dos 72,6 s entre virada, lote e cálculo são [nao verificado].

### 2. Por que os eventos ficam presos

Existem **dois caminhos de adiamento**, reunidos no mesmo contador. (`app/chamados/reconciliador.py:1895`)

- **Órfãs:** `veredito_orfa` devolve `TETO` quando o dia é atual/futuro ou o relógio ainda impede seu encerramento. Sem previsto ou turno sem expiração, devolve `None`, permitindo baixar o evento. (`app/chamados/reconciliador.py:1403-1422,1471-1473`)
- **CSF (cobrança sem furo):** qualquer impedimento devolvido por `pode_executar_csf` provoca `adiar=True`. Isso inclui conversa preservada, falta de código reconhecido, regeneração e outros impedimentos que podem persistir indefinidamente. (`app/chamados/reconciliador.py:1933-1939`; `app/ponto/supra_juiz.py:678-715`)
- Um único adiamento mantém pendentes **todos os eventos daquele grupo do colaborador**, sem gastar tentativa. Só recebem `processado_em` quando não há adiamento nem falha. (`app/chamados/reconciliador.py:1744,1785-1793`)
- O defeito independe da chave. Na sombra havia 615 eventos que permaneceram em 615 após nova passada, com 11 grupos adiados. Em produção, a sonda encontrou 625 eventos de 18 pessoas, 591 com mais de um dia, 589 com zero tentativas e nenhum pedido financeiro. (`x_1_medida_f1.txt:1`; sonda:3-5; `app/ponto/registro_batida.py:171-187`)
- O log termina com 620 pendentes, 16 grupos adiados e o mais velho com 1.820.727 s, aproximadamente 21,1 dias. O impedimento específico e a identidade distinta dos 16 grupos são [nao verificado]. (`x_5_log_da_tarefa.txt:trecho final`; `app/chamados/reconciliador.py:1790-1797`)
- **Custo atual:** entre lotes, das 06h às 08h, p50 62 s, p95 300 s e pior 481 s, em 223 intervalos. Os demais eventos esperam p50 45 s e p95 121 s no pico, em 3.320 eventos. A parcela exclusivamente atribuível aos presos é [nao verificado]. (sonda:6-9)
- Já houve encerramentos de órfãs apesar do estoque preso. O consumidor executa perguntas, retratações e demais efeitos mesmo quando adia a baixa. Alguém efetivamente privado de conta, pergunta ou retirada de chamado por esse defeito é [nao verificado]. (`app/chamados/reconciliador.py:1769-1793,1869-1902`; `x_5_log_da_tarefa.txt`, advertências às 06:39 e 07:07)

### 3. Menor conserto da prioridade

- Inserir a reconsulta financeira **entre grupos ordinários**, antes de iniciar o próximo, reaproveitando o despacho existente. Buscar pedidos novos de batida e respectivas recuperações, executá-los e retomar os grupos restantes. Estimativa de 25–40 linhas de produção. (`app/chamados/reconciliador.py:1722-1749`)
- Preservar `lidos` e `recuperacoes_lidas`, contabilizar cada evento uma vez, manter juntas as duas etapas da regeneração e suas falhas. Verificar o prazo entre unidades completas, mantendo a semântica dos chamadores sem prazo explícito. (`app/chamados/reconciliador.py:1714-1718,1734-1753,1782-1800`)
- A ordem permanece Empresa → Colaborador → pedido, com releitura do dono sob trava. Interromper apenas após a unidade transacional terminar. (`app/ponto/services/fechamento.py:2475-2495`; `app/chamados/reconciliador.py:1812-1833`)
- O chamador operacional direto é o comando do cron. Há referências em 26 arquivos de teste, inclusive testes de prioridade, prazo, transferência e falha entre lavra e baixa. O vigia apenas consulta a saúde da fila. (`app/chamados/management/commands/consumir_eventos_celula.py:31`; `app/chamados/management/commands/reconciliar_chamados.py:131-132`; `app/ponto/tests/test_batida_recalculo_fila_concorrencia.py:90-135`)
- **RED necessário:** ampliar `test_prioridade_global_e_ordinarios_avancam` para inserir uma conta durante o primeiro de três grupos ordinários, com barreira e commit independente. Exigir que sua quitação ocorra antes do segundo grupo e todos terminem. Os testes existentes cobrem chegada antes do lote ou durante o vazio. (`app/ponto/tests/test_batida_recalculo_fila_igualdade.py:40-51`; `app/ponto/tests/test_batida_recalculo_fila_concorrencia.py:107-119`)
- **Estimativa nova:** supondo grupo corrente de até 5 s e conta mais visibilidade de até 3 s, mediana de até 8 s e pior perto de 23 s numa janela regular de 45/60 s. Essas duas durações são hipóteses [nao verificado]. (`app/chamados/reconciliador.py:1545,1726-1733`)

### 4. O estoque preso e a ENTRADA-DE-OBRA

É um defeito preexistente no caminho da fatia. A cura pertence à mesma volta, com RED próprio. O sítio provável é `adiar=True` indiscriminado no CSF. Deve-se aproveitar o motivo de relógio existente, provar quais impedimentos exigem nova passada e conferir as portas de reativação antes de baixar os eventos. (`app/chamados/reconciliador.py:1937`; `app/ponto/supra_juiz.py:674-715`; `CLAUDE.md:24-25,167-169`)

1. **Já faz ou é produção?** Produção apresenta a retenção repetida. A baixa indiscriminadamente adiada é reproduzível pelo código; a distribuição por impedimento dos 620 é [nao verificado]. (`app/chamados/reconciliador.py:1937-1939`)
2. **Quanto afeta?** 625 eventos, 18 pessoas na sonda, 620 pendentes e 16 grupos adiados no log. Dias distintos, minutos por competência e estratificação por impedimento são [nao verificado]. (`CLAUDE.md:263-270`; sonda:3-5)
3. **Cabe em saída existente?** A decisão humana já tem porta própria. O desperdício de processamento exige corrigir o consumidor. As mudanças de perguntas já emitem eventos pela porta existente. (`app/chamados/signals.py:279-291`; `app/chamados/models.py:4050-4071`)
4. **Depende de juiz em obra?** A correção usa os vereditos existentes. O brief da própria fatia registra que os juízes de dia e competência seguem como estão. (`app/docs/RELATO.md:24554`; `CLAUDE.md:274-276`)
5. **Apetite:** cabe na segunda volta da fatia 1. O contrato prevê duas voltas por fatia e retorno ao responsável se a segunda bloquear. (`x_3_contrato.md:49-52`; `CLAUDE.md:278-282`)

### 5. Destino da fatia 1

**Volta 2.** O número de 20 s era uma estimativa, mas a prioridade da conta é compromisso expresso do contrato. A medida mostrou que esse comportamento está incompleto. A entrega obrigatória não cumprida e o bug provado no caminho bloqueiam o pouso. (`x_3_contrato.md:37-38`; `CLAUDE.md:167-169`) [nao verificado]

Cabe corrigir e repetir a mesma medida A/B, mantendo as 27 batidas, a igualdade dos resultados e a conferência das baixas. (`x_1_medida_f1.txt:2-7`; `CLAUDE.md:22-23,28-29`)

## 28/12 08:04 · sessao 9245962a05c6 · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: verde | testes 5 | proximo: Code executar nas duas cascas e conferir os mutantes | onde: app/core/tests/test_smoke_resolver_massa.py:149

- **N1** (linha 149) — Marca três caixas, confere três respostas na prévia, confirma, exige lista vazia, pílula 3→0, três validações e uma trilha. Mutante em `app/templates/chamados/partials/_js_resolver.html:722`, `await atualizarListaCompleta();` → `await Promise.resolve();`.
- **N2** (linha 152) — Marca duas caixas, confere duas respostas na prévia e exige que a terceira permaneça na lista e sem validação. Mutante em `app/chamados/views_resolver.py:301`, `selecionados = [item for ref in escolhidas for item in itens.get(ref, [])]` → `selecionados = [item for grupo in itens.values() for item in grupo]`.
- **N3** (linha 220) — Filtra pelo campo Posto, clica em Cobrar todos, confere duas pessoas na prévia e exige dois envios, duas reservas e duas notas. Mutante em `app/core/filtro.py:181`, `for campo in ('praca', 'posto', 'escala'):` → `for campo in ('praca', 'escala'):`.
- **N4** (linha 223) — Clica duas vezes em confirmar, exige dois envios únicos e nova prévia com zero a cobrar. Mutante em `app/chamados/views_cobrar.py:52`, `return estados` → `return {}`.
- **N5** (linha 226) — Marca três caixas, altera uma resposta após a prévia e confirma. Exige recusa visível na linha alterada, nenhuma validação ou materialização dela e validação das outras duas. Mutante em `app/chamados/services/validacao.py:1253`, `if not tela.respondida or identidade_confirmada(tela) != confirmados.get(perg.pk):` → `if not tela.respondida:`.

[Arquivo entregue](core/tests/test_smoke_resolver_massa.py), 227 linhas, sintaxe Python conferida. Execução no Chromium, RED e morte dos mutantes [nao verificado].

LEI-AKITA: origem=app/templates/chamados/partials/_js_resolver.html, testemunha=a tela e o banco, RED=N1 a N5, quem-mais-le=n/a, juizes novos=0, padrao=n/a (medida)

_7928 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
