# CODEX-ESTADO

> Ultima resposta processada: **26/12/2026 09:12** · publicado em **26/12/2026 09:17** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 26/12 09:12 · sessao 25cf54adbf7d · FOLHA-GESTAO-ETAPA-2 · leitura · origem=Code

RESUMO: achado | proximo: aval do contrato e conferencia das divergencias por dia | onde: app/folha/export.py:804

# 1. O que os números dizem

## Universo e emissão

| Medida | Produção (x_4) | Sombra (x_5) |
|---|---:|---:|
| Desligados no universo medido | 138 | 363 |
| Pessoas com linhas no TXT experimental | [nao verificado] | 83 |
| Pessoas cuja montagem terminou sem linhas | [nao verificado] | 274 |
| Pessoas com erro de montagem | 0 informado | 6 |
| Sem código Domínio | 8 | 138 |
| Sem integração | [nao verificado] | 6 |
| Fechamento gravado existente | 137 | 279 |
| Linhas no arquivo conjunto | [nao verificado] | 210 |
| Recusas do validador | [nao verificado] | 0 |

Fontes: x_4 `TOTAL` e `CONCLUIU`, x_5 `B_MONTAGEM`, `B_ARQUIVO`, `A_SEM_COMPARACAO` e `CONCLUIU`.

Dos 363 desligados, **280 ficaram sem linha**, sendo 274 montagens vazias e seis erros de integração. Os seis também estavam sem código Domínio. A montagem registra 132 pessoas com achado cadastral. A distribuição das demais montagens vazias entre ausência de eventos, rubrica sem configuração e outros impedimentos está [nao verificado]. O montador atual omite eventos zerados e eventos sem rubrica configurada. `app/folha/export.py:826-859`.

O arquivo experimental reúne três empresas e passou pelo validador vigente. A conferência da importação efetiva no Domínio está [nao verificado]. Fonte: x_5 `B_ARQUIVO`. [nao verificado]

## Competências 11 e 12

Diferença em minutos, sempre **M menos D**. A contagem abaixo considera os casos comparáveis da sombra.

| Evento que pode sair no TXT | 11/2026 — 52 pessoas | 12/2026 — 37 pessoas |
|---|---:|---:|
| HE 50% | 0 | 0 |
| HE 100% normal | 0 | 0 |
| HE feriado | 0 | 0 |
| Folga trabalhada | 0 | 0 |
| Adicional noturno | 0 | 0 |
| Intrajornada indenizada | 0 | 0 |
| Atraso + saída antecipada | 2 pessoas, +1,20 min | 2 pessoas, +1,20 min |
| Faltas decididas posteriores à demissão | 0 | 0 |
| **Pessoas com diferença em eventos-horas** | **2** | **2** |

Fontes: x_5, linhas individuais, `A par=DM` e `A_EVIDENCIA`. As sete rubricas de horas são as de `app/folha/export.py:453-465`. Faltas são emitidas em dias, conforme `app/folha/export.py:215-221`.

Há também quatro pessoas sem comparação diária nesses meses:

- 11/2026: col090 e col641.
- 12/2026: col741 e col758.

Portanto, os zeros da tabela representam ausência de divergência encontrada entre os comparáveis. Fonte: x_5, `sem_comparacao=D.sem_lavratura`.

## Diferenças ainda sem explicação nas rubricas do TXT

| Pessoa | Competência | Rubrica | M − D | O que falta conferir |
|---|---|---|---:|---|
| col909 | 11/2026 | Atraso | +0,60 min | Valores diários e arredondamento da soma |
| col967 | 11/2026 | Atraso | +0,60 min | Valores diários e arredondamento da soma |
| col924 | 12/2026 | Atraso | +0,60 min | Valores diários e arredondamento da soma |
| col935 | 12/2026 | Atraso | +0,60 min | Valores diários e arredondamento da soma |

Fonte: x_5, linhas individuais e `A_EVIDENCIA tipo=causa_nao_demonstrada`.

Nos quatro casos, G e M concordam. A diferença de precisão entre a lavratura diária e os campos decimais do fechamento é uma hipótese a conferir. A causa efetiva está [nao verificado]. `app/ponto/models.py:330-341,417-431`.

Nas competências anteriores também aparecem divergências M−D de eventos que iriam ao TXT:

| Pessoa | Competência | Rubrica | Minutos | Conferência faltante |
|---|---|---|---:|---|
| col863 | 10/2026 | Atraso | +0,60 | Precisão e soma diária |
| col946 | 10/2026 | Atraso e saída antecipada | +60,00 | Pares, marcos e decisões do dia |
| col963 | 10/2026 | Atraso e intrajornada | +6,60 e −120,00 | Pares, saída antecipada e intervalos |
| col855 | 10/2026 | Intrajornada | −120,00 | Intervalos julgados e lavratura diária |
| col951 | 10/2026 | HE feriado | +441,00 | Feriado, escala, ciclo e lavratura |

As causas desses cinco casos estão [nao verificado]. Fonte: x_5, linhas individuais e `A_EVIDENCIA`.

## Diferenças relacionadas a fatos posteriores à demissão

| Pessoa | Competência | Diferença M−D | Evidência |
|---|---|---:|---|
| col473 | 11/2026 | Trabalho +733,80 min | Coincide com lavratura posterior |
| col726 | 12/2026 | Trabalho +645,00 min | Coexiste com fato posterior |
| col746 | 10/2026 | Trabalho +427,20 min | Coexiste com fato posterior |
| col457 | 10/2026 | Trabalho +4,80 min | Coexiste com fato posterior |
| col954 | 10/2026 | Falta +439,80 min | Falta decidida e lavrada depois da demissão |

Fonte: x_5, linhas individuais e `A_EVIDENCIA`. A correspondência integral da diferença com os fatos de col726, col746 e col457 ainda está [nao verificado].

Horas trabalhadas são informativas para esta comparação, pois não constituem evento próprio no montador mensal. A falta posterior de col954 representa **um dia indevido no recorte mensal usado para rescisão**. `app/folha/export.py:453-474,852-856`.

As outras seis divergências de horas trabalhadas sem causa demonstrada são:

| Pessoa | Competência | M−D |
|---|---|---:|
| col126 | 10/2026 | +6,00 min |
| col576 | 10/2026 | +1,80 min |
| col855 | 10/2026 | −120,00 min |
| col863 | 10/2026 | +20,40 min |
| col946 | 10/2026 | −60,00 min |
| col963 | 10/2026 | −120,60 min |

Falta confrontar os pares por dia de jornada, os minutos lavrados e a origem da apuração mensal de cada pessoa. Fonte: x_5, `A_EVIDENCIA`, `app/ponto/services/fechamento.py:1048-1093`.

Na frota inteira, a sombra encontrou 13 batidas posteriores pela data civil, das quais uma pertence a jornada iniciada até a demissão. Também encontrou sete pessoas com dias lavrados depois da saída. Fonte: x_5 `A_FATOS_POSTERIORES`.

**DECIDIDO PELA LEI L-085:** a cauda da jornada iniciada até a demissão pertence ao dia de início. `app/docs/LEIS.md:119`.

## Competências antigas

| Competência | Pessoas na sombra | Pessoas na janela operacional de x_4 |
|---|---:|---:|
| 11/2023 | 1 | 0 |
| 05/2024 | 1 | 0 |
| 02/2025 | 1 | 0 |
| 07/2025 | 1 | 0 |
| 08/2025 | 1 | 0 |
| 02/2026 | 1 | 0 |
| 03/2026 | 29 | 0 |
| 04/2026 | 44 | 0 |
| 05/2026 | 52 | 1 |
| 06/2026 | 61 | 0 |
| 07/2026 | 30 | 2 |
| 08/2026 | 8 | 2 |
| 10/2026 | 44 | 44 |
| **Total anterior à 11/2026** | **274** | **49** |

Fontes: x_4, linhas por empresa e competência, x_5 `INTERVALO`.

A função `janelas_da_lista` retrocede da competência atual até encontrar a primeira competência entregue pelo K6. Por essa regra, as 49 rescisões antigas de x_4 pertencem à janela operacional. `app/ponto/services/esmeril_espelho.py:38-54`.

As outras 225 aparecem na investigação histórica da sombra. A lista de rescisão existente possui alcance histórico mais amplo, pois consulta pessoas com data de demissão e pagina os resultados. `app/folha/services/rescisao.py:47-51`.

Proponho manter a história consultável e oferecer a geração normal na janela operacional. A inclusão das 225 antigas na geração em lote precisa do corte de produto da pergunta 1.

# 2. A fonte do número

**O TXT de rescisão deve usar D, com cobertura diária comprovada.**

| Fonte | Resultado do confronto | Destino proposto |
|---|---|---|
| D — lavratura recortada | 128 pessoas comparáveis, 151 sem lavratura e 84 sem apuração gravada | Fonte das rubricas rescisórias |
| G — fechamento gravado | 279 existentes, dos quais alguns incluem fatos posteriores | Conferência e histórico |
| M — fechamento em memória | 363 leituras, com divergências contra D e G | Conferência da apuração |

Fonte: x_5 `A`, `A_SEM_COMPARACAO` e `A_ORIGEM_MEMORIA`.

**DECIDIDO PELAS LEIS L-002 e L-095:** o dinheiro do dia é lavrado uma vez. O TXT, o PDF e a tela devem ler a mesma autoridade. `app/docs/LEIS.md:60,115`.

A gaveta de rescisão já possui o caminho adequado:

1. `periodo_da_rescisao()` determina início da competência e dia da demissão inclusive. `app/folha/services/rescisao.py:12-16`.
2. `soma_do_periodo()` soma as rubricas diárias desse intervalo. `app/ponto/services/dia_pago.py:836-872`.
3. A posição e o espelho utilizam essa leitura parcial. `app/folha/services/rescisao.py:103-108`, `app/relatorios/cartao_pela_celula.py:326-339,379`.

O fechamento gravado **não garante o corte integral na demissão**. A coleta de batidas órfãs e a apuração de faltas ainda recebem a janela mensal inteira. `app/ponto/services/fechamento.py:875-892,1048-1055,1182`.

O problema de cobertura é material. **235 dos 363 desligados estão sem comparação D−M.** A ausência de lavratura ou apuração possui significado próprio e não comprova trabalho zero. `app/ponto/services/dia_pago.py:846-849`. Fonte: x_5 `A_SEM_COMPARACAO`.

### Mesma montagem e recorte das faltas

A proposta é alimentar `montar_linhas_export()` com as rubricas provenientes de D e uma janela explícita por pessoa. A função já admite o fornecimento dos fechamentos em memória e concentra a montagem das linhas. `app/folha/export.py:804-859`.

Hoje ela consulta `datas_falta()`, que retorna faltas da competência inteira. A sombra encontrou um dia posterior à demissão e 64 dias no recorte rescisório. `app/folha/export.py:184-185,853`. Fonte: x_5 `B_MONTAGEM`.

Na rescisão, usar `datas_falta_janela(colaborador, inicio, demissao)`. No mensal, conservar a chamada atual. A regra de falta decidida e a montagem dos registros 10 e 11 são compartilhadas. `app/folha/export.py:169-185,215-221`.

### DSR e banco

- **DSR:** a linha de ajuste pertence à competência inteira. O mensal não emite evento de DSR porque o Domínio calcula o reflexo a partir da HE e do adicional noturno. `app/ponto/services/dia_pago.py:836-844`, `app/folha/export.py:467-474`.
- **Banco:** manter na gaveta o saldo gravado do último fechamento aprovado ou exportado, com a data identificada. `app/folha/services/rescisao.py:73-88`.
- **DECIDIDO PELA LEI MARCA-QUATRO-RESCISAO:** o cálculo das verbas, reflexos rescisórios e baixa do banco pertence ao Domínio. `app/docs/PROMPTS.md:3561`.

O procedimento específico de importação e baixa do banco no Domínio está [nao verificado].

# 3. O contrato proposto

## Entrada

A lista de geração apresenta os desligamentos efetivados, com data válida e dentro da janela operacional de cada empresa. A autoridade do estado é `esta_desligado()`. A janela vem de `periodo_da_rescisao()` e `janelas_da_lista()`. `app/colaboradores/services/desligamento.py:27-53`, `app/folha/services/rescisao.py:12-16`, `app/ponto/services/esmeril_espelho.py:38-54`.

Cada pessoa fica numa destas condições propostas:

| Condição | Ação |
|---|---|
| Elegível, com eventos | Permite selecionar e gerar |
| Sem código Domínio válido | Aparece com impedimento de cadastro |
| Sem integração | Aparece com impedimento da empresa |
| Sem lavratura ou apuração comprovada | Aparece com número indisponível |
| Apuração comprovada com zero eventos | Mostra que não há eventos para emitir |
| TXT rescisório já gerado | Oferece acesso à cópia registrada |

A conferência cadastral reaproveita `codigo_dominio_e_numerico()`, o código de integração e o validador de layout. `app/colaboradores/services/cadastro.py:53-60`, `app/folha/export.py:23-45,266-309`.

Agendados, pessoas ativas e desligamentos futuros ficam fora da geração. A distinção entre efetivado e agendado já existe. `app/colaboradores/services/desligamento.py:104-116`.

## Os dois botões

| Local | Contrato |
|---|---|
| Gaveta da pessoa | Gera o TXT daquela rescisão, com a competência da demissão. |
| Lista de desligados | Permite selecionar pessoas de diferentes empresas e reunir suas linhas num único TXT. |

Proposta conforme x_1, parte B, aproveitando as portas da rescisão existentes em `app/folha/views_rescisao.py:27-57`.

Antes de emitir, mostrar quem vai efetivamente produzir linhas e os impedimentos de quem foi marcado. A geração só acontece por POST, conferindo novamente a seleção. Se ninguém tiver linhas, informa o motivo. O precedente de montagem e registro está em `app/folha/export.py:804-859` e `app/folha/views.py:128-154,286-319`.

Cada empresa utiliza sua própria integração e configuração de rubricas. Cada registro conserva sua competência. Os filhos de falta permanecem junto ao registro principal. `app/folha/export.py:34-45,215-221,1156-1164`.

## Competência anterior ainda sem TXT

**DECIDIDO PELA LEI H12:** a competência anterior à demissão segue pelo mensal. `app/folha/export.py:54-60,981-984`.

A dimensão desse caso é conhecida:

- Produção: 83 pessoas com duas competências sem TXT e sem marca de pagamento. Destas, 56 possuem horas lavradas nas duas. Fonte: x_4 `TOTAL`.
- Sombra: 179 pessoas com duas competências sem TXT. Na anterior, 148 entram pela prévia e 164 pelo ato mensal em memória. Fonte: x_5 `C_ANTERIOR`.

A prévia e o ato mensal utilizam fontes diferentes hoje. `app/folha/previa.py:45`, `app/folha/views.py:203-211`.

A gaveta informa a competência anterior pendente e seu destino mensal. O estado de entrega vem do K6, e o estado registrado de pagamento vem do K10. `app/folha/export.py:670-708`, `app/folha/services/competencia_paga.py:23-65`.

A importação e o pagamento efetivos no Domínio estão [nao verificado].

## HE pendente e dias sem batida

**DECIDIDO PELA LEI-DESLIGADO-NAO-TRAVA:** dias sem batida até a saída são informativos ao DP, sem falta automática. `app/folha/export.py:1372-1404`.

**DECIDIDO PELA LEI L-097:** HE de ponta pendente de autorização fica fora da rubrica paga. Feriado devido segue a regra do ciclo. `app/docs/LEIS.md:117`.

A sombra encontrou 32 pessoas com HE sem decisão, somando 6.355 minutos. Destas, 31 têm pendência acima do limite, com 6.346 minutos. Para outras 99 pessoas a cobertura da conferência de HE é parcial. Fonte: x_5 `D_HE_MEDIDA` e `D_HE_EVIDENCIA_PARCIAL`.

A condição de emissão rescisória diante dessa pendência fica na pergunta 2.

## Gravação e controle de duplicidade

Proponho dois modelos próprios em `folha/`: um registro do arquivo e um registro dos itens rescisórios incluídos.

O modelo mensal `ExportacaoDominio` possui vigência por empresa, mês e ano. Utilizá-lo para a rescisão interferiria no K6 e, consequentemente, no K10. `app/folha/models.py:105-169`, `app/folha/export.py:670-708`, `app/folha/services/competencia_paga.py:23-65`.

O novo registro deve guardar:

- Conteúdo integral, nome do arquivo, hash, data, usuário e total de linhas.
- Pessoas incluídas, episódio de desligamento, empresa, competência, recorte e identificação Domínio utilizada.
- Emissão vigente, histórico de correções e respectivos motivos.

Proposta baseada no histórico mensal existente em `app/folha/models.py:105-138,201-220`.

A identidade da emissão deve sobreviver à mudança de cadastro. O desligamento efetivado já registra um evento de histórico, e a readmissão pode limpar a data de demissão do cadastro atual. `app/colaboradores/services/desligamento.py:260-266,315-341`.

A guarda de emissão deve funcionar também com dois pedidos simultâneos. Proponho uma transação e restrição de unicidade por episódio de desligamento, empresa e competência. `CLAUDE.md:24-28`.

Na lista e na gaveta, a indicação será **TXT gerado**, acompanhada de data, usuário e acesso à cópia. A regra de gerar novamente fica na pergunta 3.

## Permissão e auditoria

- Consulta pela permissão `ver_folha`, respeitando os colaboradores visíveis ao usuário. `app/folha/views_rescisao.py:27-57`, `app/colaboradores/mixins.py:238-267`.
- Emissão por `ver_folha` e `editar_folha`. O mensal já exige `editar_folha`. `app/folha/views.py:128-132`.
- Na tela Gestão, continua a exigência adicional de `ver_saude_sistema`. `app/folha/views_gestao.py:21-24`.
- Verificar cada pessoa da seleção no servidor, inclusive quando o arquivo reúne diferentes empresas. As cópias exigem autorização sobre todos os seus integrantes. Proposta baseada em `app/colaboradores/mixins.py:238-267`.
- Registrar emissão, operador, arquivo, integrantes e correções. A trilha crítica deve integrar a mesma transação da emissão. Precedentes em `app/folha/views.py:286-300`, `CLAUDE.md:24-28`.

## Mudança de cadastro depois da geração

A cópia original conserva seus bytes e os dados utilizados na emissão. Uma mudança posterior de código, empresa, rubrica ou demissão chama a conferência de correção e mantém o vínculo com o arquivo original.

Esse comportamento segue a preservação do conteúdo e do hash prevista no DINHEIRO item 3. `.claude/skills/dinheiro-e-exportacao/SKILL.md:46-50`.

## Emendas que o aval do contrato precisa registrar

| Regra | Emenda proposta |
|---|---|
| CRON15-E-RESCISAO, item 2 | Autorizar a porta de TXT rescisório após aprovação deste contrato. x_1 já dispensa esperar o contador. `app/docs/PROMPTS.md:3524`. |
| DINHEIRO, item 3 | Criar a vigência própria da emissão rescisória, inclusive multiempresa, com histórico e regra de correção. `.claude/skills/dinheiro-e-exportacao/SKILL.md:46-50`. |
| Nota de 31/07 do export | Reconhecer o TXT destinado ao módulo de rescisão, preservando a exclusão do desligado no mensal. `app/folha/export.py:975-984`. |
| Descrição do retrato | Identificar o TXT próprio de rescisão. `app/folha/retrato_folha.py:43`. |
| LEI-DESLIGADO-NAO-TRAVA | Escrever o destino da HE pendente na nova porta. `app/folha/export.py:1372-1374`. |
| Limite da etapa anterior | Autorizar a escrita rescisória e sua migration própria. `app/docs/CORTES.md:1966`, x_1 parte B. |

## Provas antes de construir

Matriz RED proposta, com a resposta esperada escrita antes do código:

| Caso | Resposta esperada |
|---|---|
| col473, col726 | Jornada posterior fica fora das horas do recorte. A cauda legítima permanece pelo dia de início. |
| col954 | O dia posterior fica fora do bloco de faltas. |
| col909, col967, col924, col935 | A diferença de precisão tem causa demonstrada antes de fixar o valor esperado. |
| col951 | O feriado tem origem e rubrica comprovadas antes de emitir seus 441 minutos divergentes. |
| Pessoa sem código ou integração | Continua visível, com motivo de impedimento. |
| Pessoa sem lavratura | Número indisponível, com encaminhamento à autoridade. |
| Duas competências sem TXT | A anterior segue H12. |
| Duas empresas com a mesma identificação Domínio de pessoa | Cada evento conserva a identidade da sua empresa. |
| Duplo clique e emissão concorrente | Uma única participação na emissão. |
| Cadastro alterado ou readmissão | Histórico preservado e episódio de desligamento identificado. |
| Dia sem batida | Informativo, sem geração automática de falta. |

Base: x_5, linhas individuais, L-085, L-095, L-097 e H12. `app/docs/LEIS.md:115-119`, `app/folha/export.py:54-60,1372-1404`.

Propriedades fixas:

- Cada linha de dinheiro corresponde à autoridade do recorte.
- O arquivo conjunto equivale à reunião das emissões individuais válidas.
- Todo registro de falta possui os filhos correspondentes e suas datas dentro do recorte.
- O mesmo episódio não participa de duas emissões normais.
- O registro da rescisão não altera K6, K10 ou a vigência mensal.
- O mensal permanece idêntico antes e depois, incluindo elegibilidade e conteúdo linha a linha.

Essas propriedades são propostas de aceite fundamentadas em `app/folha/export.py:215-221,266-309,670-708,804-859`, `app/folha/models.py:150-169`.

Executar novamente a sombra das competências abertas com a fonte aprovada, registrar os minutos por competência e passar todos os arquivos pelo `validar_layout_dominio()`. O ensaio x_5 já passou com 210 linhas, usando M e faltas recortadas. A montagem final com D está [nao verificado]. [nao verificado]

## Fatias e teto

Proponho **duas fatias, com duas voltas de correção por fatia após a primeira leitura do verificador**.

| Fatia | Entrega |
|---|---|
| B1 | Fonte comprovada, recorte, montagem compartilhada, persistência e emissão individual. |
| B2 | Seleção multiempresa, arquivo conjunto, histórico e controle de duplicidade. |

Arquivos previstos:

- `app/folha/export.py`, `app/folha/models.py`, `app/folha/services/rescisao.py`.
- Novo serviço de emissão rescisória em `app/folha/services/`.
- `app/folha/views_rescisao.py`, `app/folha/urls.py`, `app/folha/retrato_folha.py` e templates da rescisão

[truncado em 20000 de 22956 caracteres]

## 26/12 08:52 · sessao 4e0f5a4ec18c · CENTRAL-DE-ACAO-LISTA · censo · origem=Code

RESUMO: verde | perguntas de lei 0 | proximo: RED do lote 1, autoridades das colunas novas | onde: app/chamados/services/resolver_caso.py:231

# CENTRAL-DE-ACAO-LISTA — dossiê atualizado e brief do construtor

Censo da cópia posterior à volta 1 da gaveta. A identificação do hash pelo Git e o estado dos pousos em produção permanecem [nao verificado].

## 1. O que mudou desde o dossiê x_3

| Situação descrita em x_3 | Situação na árvore atual |
|---|---|
| `por_pessoa` ordenava pelo dia e nome. | Agora existe `ordem_pessoa`, cuja chave inclui o PK do colaborador. `_antiguidade` também desempata casos por chamado antes de HE e por PK numérico do chamado. `app/chamados/services/resolver.py:123-140` |
| A paginação usava somente `Paginator` e número da página. | A próxima página usa `depois`, marco assinado contendo busca, chave de ordenação e pessoas já vistas. Conserva a paginação numérica para o acesso direto e para Anterior. `app/chamados/views_resolver.py:148-170,188-189` |
| `com_resposta` carregava diretamente as perguntas respondidas. | Agora compartilha `_perguntas`, que exclui conversas, carrega disputa, célula e decisões e ordena por `respondida_em, pk`. HE e Pedido ainda têm seus textos antigos. `app/chamados/services/resolver.py:147-167` |
| `da_pessoa` devolvia os casos do quadro. | Também acrescenta os diferentes dias das perguntas ao caso, usando `chamado_que_lista`, e conserva a mesma ordenação da lista. `app/chamados/services/resolver.py:170-193` |
| `dia_da_pessoa` lia as batidas do dia. | Lê `marcacoes_cruas_por_dia`, inclusive marcas sem turno reclamante e retratadas. Restringe a resposta ao dia e ao chamado que realmente a lista. `app/chamados/services/resolver.py:225-248` |
| O GPS secundário recebia distância. | `_gps` agora informa o tipo do alerta e a distância existente. Alertas obsoletos ficam fora. `app/chamados/services/resolver.py:235-255` |
| `resolver_caso.do_caso` começava na linha 216. | Começa na linha 231. A seleção padrão usa `RespostaParaTela(p).respondida`. GPS recebe conversa própria e quantidade de ocorrências. Ausência recebe as datas pela grade. Escala restringe a proposta ao chamado que ela resolve. `app/chamados/services/resolver_caso.py:158-162,208-219,231-286` |
| HE tinha sua frase em `resolver_he.do_caso`. | Continua tendo. Usa `resolver.horas` e diz quanto passou da escala. `app/chamados/services/resolver_he.py:64-73` |
| `_contados` e `_diferenca` atuavam principalmente na releitura após decisão. | O retrato assinado já sai na linha inicial e no endereço da primeira abertura. A diferença é conferida mesmo quando outro admin resolveu o caso antes do primeiro clique. `app/chamados/views_resolver.py:68-82,175-180,205-207`; `app/chamados/tests/test_resolver_gaveta.py:117-126` |
| `_quadros` fornecia as pílulas e os motivos zerados. | A pílula Resolver fornece também `data-dica`, `data-dica-resto`, `data-dica-chamados` e `data-dica-he`. A dica é atualizada junto do número. `app/chamados/views_resolver.py:84-136`; `app/templates/chamados/partials/_js_resolver.html:108-121` |
| `atualizarLista` substituía alguns textos da linha depois da decisão. | Também atualiza o token, ambos os lados, a dica da HE, cria motivo novo, diminui o total de pessoas e sinaliza lista possivelmente desatualizada. Continua atualizando apenas as células antigas. `app/templates/chamados/partials/_js_resolver.html:105-147` |
| A releitura podia simplesmente substituir a gaveta após o ato. | Agora há conferência da identidade da pessoa, conexão da linha ao DOM, token e visibilidade da seção. Falha de leitura sinaliza lista mudada. `app/templates/chamados/partials/_js_resolver.html:150-181` |
| A gaveta terminava a página com um link para a próxima. | Clona o link assinado que realmente está na lista e conserva o aviso de lista mudada. `app/templates/chamados/partials/_js_resolver.html:84-103` |
| O aviso de espera era ligado pelo formulário. | Também é ligado pelo clique nas pílulas. Ainda falta a trava do controle exigida por D1. `app/templates/chamados/resolver.html:13,36`; `app/templates/chamados/partials/_js_resolver.html:342-346` |
| A gravação de Chegou e viu ainda precisava da correção de horário. | A árvore já usa `Greatest('chegou_em', agora)` na primeira gravação de `viu_em`. `app/chamados/services/pergunta_no_aparelho.py:55-56` |
| GPS sem localização aparecia entre os cenários RED da lista. | Retirar esse cenário de inclusão. `gps_ausente` pertence à auditoria, recebe verbo `None` e fica fora da Resolver, conforme x_4(1). `app/chamados/catalogo/natureza.py:18-24,41-67`; `app/chamados/services/resolver.py:37-40` |

## 2. O que já está entregue na cópia

Aproveitar os seguintes mecanismos da volta 1 e da etapa anterior.

- Uma ordenação determinística de casos e pessoas, inclusive empate entre chamados e HE. `app/chamados/services/resolver.py:123-140`
- Continuação da página resistente à retirada das primeiras 30 ou 50 pessoas e à mudança de posição de quem ainda tem casos. Os testes correspondentes já existem. `app/chamados/tests/test_resolver_gaveta.py:128-158`
- Recorte comum entre gaveta, linhas, pílulas e folha entregue para datas explicitamente escolhidas. `app/chamados/services/resolver.py:110-120,170-193`; `app/chamados/tests/test_resolver.py:390-415`
- Leitura da resposta pela âncora do fio, exclusão de conversa e proteção contra exibir o identificador interno do dropdown. `app/chamados/services/resolver.py:147-167`; `app/chamados/tests/test_resolver.py:362-364,495-502`
- Fotografia assinada da linha, diferenças de lado e motivo, criação dinâmica de pílulas e atualização da dica de HE. `app/chamados/views_resolver.py:68-82,175-180`; `app/templates/chamados/partials/_js_resolver.html:105-147`
- Aviso de que outras pessoas podem ter mudado, tanto na lista quanto na gaveta. `app/templates/chamados/resolver.html:37`; `app/templates/chamados/partials/_resolver_pessoa.html:15`
- Frases existentes para batida, GPS, ausência, exceção, assunto e HE. São a origem da extração comum pedida pelo aval. `app/chamados/services/resolver_caso.py:57-67,104-119,127-144,231-266`; `app/chamados/services/resolver_he.py:71`
- A dica `Aberto em` já existe no molde. O item (7) da CENTRAL-DE-ACAO-AJUSTES pede o teste correspondente. `app/templates/chamados/resolver.html:56`; `app/docs/BACKLOG.md:3051`

O trabalho pendente continua sendo largura, período inicial, enriquecimento das linhas, apresentação da competência exata, conservação de posto/praça, HE sem retrato, data digitada e D1 completo. `app/docs/CORTES.md:2114-2127`; `app/chamados/views_resolver.py:52-66,117-118`; `app/templates/chamados/resolver.html:6-69`

O conteúdo da referência `refs/rescaldo/central-volta2-larga` permanece [nao verificado]. O BACKLOG confirma que ela guardou código dos itens 4 a 6 de CENTRAL-DE-ACAO-AJUSTES. `app/docs/BACKLOG.md:3051`

## 3. Brief do construtor

Três lotes em ordem de dependência, com propriedade exclusiva dos arquivos. Os caminhos de testes novos abaixo são nomes propostos. [nao verificado] [nao verificado]

### Lote 1 — Autoridades das colunas

**ARQUIVOS**

- `app/chamados/juizes.py`
- `app/chamados/services/resolver_caso.py`
- `app/chamados/services/resolver_he.py`
- `app/chamados/services/pergunta_no_aparelho.py`
- `app/chamados/tests/test_resolver_lista_autoridades.py` (novo)

#### Decisões

**1.1. Frase comum.** Extrair a função de apresentação de `resolver_caso.do_caso` e `resolver_he.do_caso`. Ela recebe os fatos carregados e produz a mesma frase nas duas telas. A leitura dos atos permanece nas funções atuais. `app/chamados/services/resolver_caso.py:231-286`; `app/chamados/services/resolver_he.py:64-88`

**1.2. Perguntas e dia de referência.** Compartilhar a seleção de perguntas vivas pela âncora, a ordem das perguntas e a seleção padrão da pergunta aberta. Para a lista, usar o dia do caso principal. Para a gaveta, continuar usando o dia e a pergunta escolhidos. `app/chamados/services/resolver_caso.py:48-67,245-252`

O fato de existir batida não retratada no dia deve vir de `batidas_apuraveis` e `dias_das_batidas_identificadas` em lote. A equivalência precisa incluir marca interna sem turno reclamante e saída após meia-noite. `app/ponto/turnos.py:2997-3030,3071-3075,3131-3154`; `app/chamados/tests/test_resolver.py:476-483`

**1.3. GPS, ausência e escala.** Cargas coletivas das batidas por ID e ausências por ID, conservando as conferências de pertencimento que a gaveta realiza. Preservar a precedência do ramo de perguntas sobre o GPS e a frase da exceção. `app/chamados/services/resolver_caso.py:104-119,127-144,239-266`

A frase de ausência referenciada aplica-se ao ramo `ausencia_colab`. Férias e outros módulos de ausência conservam a frase que `do_caso` efetivamente produz. `app/chamados/services/resolver_caso.py:239-246`

**1.4. Competência exata em lote.** Origem em `competencia_do_chamado`. Compartilhar a redução do maior `(dia, fonte)` com o singular e alimentar a versão coletiva com o dia original do juiz, ausência e perguntas vivas datadas. `app/chamados/juizes.py:2629-2673`

Há duas relações diferentes de pergunta com chamado que precisam ser conservadas.

- Para a frase e a resposta da linha, vale `chamado_que_lista`. `app/chamados/services/fio.py:98-118`
- Para C14, valem as perguntas do container da disputa, conforme o juiz atual. `app/chamados/juizes.py:2638-2665`

A otimização de `chamados_de_folha_paga` continua válida para excluir pagos. Ela pode dispensar perguntas cuja vitalidade não alteraria o booleano pago, embora essas perguntas possam alterar a competência exata. `app/chamados/juizes.py:2676-2716`

**1.5. Chegou e viu.** Reutilizar `anotar_para_o_admin`, oferecendo a alimentação coletiva de vitalidade quando já disponível. A coluna recebe exclusivamente a frase da pergunta padrão que a gaveta abriria. Se ela não espera texto, a célula fica vazia. Conforme a decisão do enunciado [nao verificado quanto ao registro externo]; implementação de origem em `app/chamados/services/resolver_caso.py:247-252` e `app/chamados/services/pergunta_no_aparelho.py:59-83`.

#### Leitores e escritores

| Valor | Escritor de apresentação | Leitores |
|---|---|---|
| Frase e pergunta padrão | Função comum extraída de `do_caso`. `app/chamados/services/resolver_caso.py:231-252` | Gaveta de chamado, gaveta HE e enriquecedor do lote 2. `app/chamados/views_resolver.py:223-229`; `app/templates/chamados/partials/_resolver_pessoa.html:58` |
| Competência | C14, singular e coletiva. `app/chamados/juizes.py:2651-2673` | Exclusão de pagos e coluna Folha. `app/chamados/services/resolver.py:115-117` |
| Chegou e viu | Leitor do serviço anota `no_aparelho`. O escritor persistente continua `_gravar_a_primeira_vez`. `app/chamados/services/pergunta_no_aparelho.py:40-71` | Fio, detalhe de chamado e nova célula Cobrar. `app/chamados/services/acoes_chamado.py:16`; `app/chamados/services/fio.py:712` |

#### REDs e mutantes

Arquivo novo proposto `app/chamados/tests/test_resolver_lista_autoridades.py`. [nao verificado]

| ID | Dado, ato e esperado | Mutante |
|---|---|---|
| R1.1 | Entrada e saída pendentes, nenhuma batida válida. Comparar frase comum e gaveta. Ambas dizem “Falta o dia inteiro”. Com marca não retratada, dizem “Falta a entrada e a saída”. | Calcular pela ausência de célula. `app/chamados/services/resolver_caso.py:57-67` |
| R1.2 | Marca interna válida sem turno, saída overnight e marca retratada, testar separadamente. A presença usada pela frase acompanha o dia do juiz e a condição de retratação. | Usar dia civil ou contar retratada. `app/ponto/turnos.py:3039-3075,3131-3154` |
| R1.3 | Pergunta apontando para outro chamado da disputa. Abrir os dois casos. Cada frase usa suas próprias perguntas. | Agrupar exclusivamente pelo container. `app/chamados/tests/test_resolver_gaveta.py:22-35` |
| R1.4 | GPS a 405 m, com batida às 08:02. A frase da linha e a da gaveta são iguais. | Escrever apenas “405 m” ou usar batida de outra pessoa. `app/chamados/services/resolver_caso.py:104-119` |
| R1.5 | Ausência válida e referência de outra pessoa. Ler ambas. Rótulo correto na primeira e frase residual na segunda. | Aceitar referência alheia. `app/chamados/services/resolver_caso.py:132-144` |
| R1.6 | HE de 122 minutos, Pedido e Escala com assunto, exceção fora do horário. Comparar as frases literais da gaveta com a função comum. | Manter duas funções independentes de frase. `app/chamados/services/resolver_he.py:71`; `app/chamados/services/resolver_caso.py:239-266` |
| R1.7 | Fato antigo e pergunta viva mais recente, ambos em folhas não pagas. Pedir competência singular e coletiva. Igualdade de dia, mês, ano e fonte. | Reutilizar apenas o resultado booleano de folha paga. `app/chamados/juizes.py:2651-2716` |
| R1.8 | Pergunta viva no container, pergunta morta mais recente, ausência e fato sem data. Comparar C14 completo. | Usar a âncora visual no C14, escolher pergunta morta ou derivar pelo mês civil. `app/chamados/juizes.py:2638-2673` |
| R1.9 | Duas perguntas pendentes com registros diferentes de aparelho. Ler a pergunta padrão e a frase correspondente. Depois tornar a outra respondida e preferida pela gaveta. A célula fica vazia. | Escolher a última pergunta que chegou ou qualquer pergunta pendente do chamado. `app/chamados/services/resolver_caso.py:247-252`; `app/chamados/services/pergunta_no_aparelho.py:59-71` |
| R1.10 | Pergunta sem registro, somente chegada, chegada e exibição e falha de leitura. Conferir as três frases e ausência de afirmação na falha. | Interpretar erro de leitura como ausência de registro. `app/chamados/services/pergunta_no_aparelho.py:59-83` |

**Testes atuais.** Neste lote, conservar as expectativas existentes da gaveta, especialmente `test_o_que_falta_no_dia`, `test_abre_primeiro_a_respondida_e_so_oferece_correcao_para_hora`, `test_o_gps`, `test_a_excecao_troca_o_responder_pelo_aprovar` e `test_o_pedido_responde_e_encerra`. `app/chamados/tests/test_resolver_decide.py:423-459,484-512`

Conservar também os contratos C14 e o escritor único de Chegou e viu. `app/chamados/tests/test_decidir642.py:40-59`; `app/chamados/tests/test_pergunta_chegou_e_viu.py:485-492`

### Lote 2 — Universo, período e dados da página

**Depende do lote 1.**

**ARQUIVOS**

- `app/chamados/services/resolver.py`
- `app/chamados/views_resolver.py`
- `app/chamados/tests/test_resolver.py`
- `app/chamados/tests/test_resolver_lista.py` (novo)

#### Decisões

**2.1. Período inicial.** `_leitura` resolve as datas efetivas usando `janela_anterior` e o menor início entre `empresas_visiveis()`. Usar o mesmo instante da requisição e objetos Empresa carregados. `app/chamados/views_resolver.py:44-59,142-145`; `app/ponto/janelas.py:72-84`; `app/colaboradores/queries.py:78-87`

Proposta técnica de endereço `ver_todos=1`. Propagar pela `_busca`, `ir` das pílulas, paginação, gaveta, releitura e assinaturas. Data explícita válida prevalece. Até isolado conserva De vazio. Limpar conserva o lado e volta ao período inicial. `app/chamados/views_resolver.py:62-82,103-111,148-189`

A leitura do POST de HE requer cuidado específico. `decidir_he` também usa `_leitura`, e há atos individuais que enviam apenas `dias`. Aplicar o padrão somente à leitura da lista e da gaveta, conservando os parâmetros que a porta de HE recebe hoje. `app/chamados/views_resolver.py:313-322`; `app/chamados/services/resolver_he.py:79-86`

**2.2. Posto e praça.** Em `fila`, conservar a seleção de um objeto existente mesmo quando ele deixou de aparecer no conjunto de casos. Carregar a opção pelo cadastro, com ID sanitizado. Objeto inexistente ou ID inválido continua voltando a Todos. `app/chamados/services/resolver.py:99-120`; `app/core/sanitiza.py:11-27`

**2.3. Dados da linha.** Depois da paginação, enriquecer somente os casos principais das até 50 pessoas. Em `pessoa`, enriquecer o primeiro caso sobrevivente para a releitura da linha. `app/chamados/views_resolver.py:165-173,245-253`

| Campo | Origem |
|---|---|
| Praça | `_caso`, relação já carregada. `app/chamados/services/resolver.py:43-54,72-75` |
| Supervisor | `donos_dos_postos` com os IDs da página, incluindo ausência de dono e dono desligado. `app/colaboradores/services/estrutura.py:146-161` |
| O que falta | Função comum do lote 1. `app/chamados/services/resolver_caso.py:231-266` |
| Resposta | Adaptar `com_resposta`. Conservar o texto antigo usado pelo interior da gaveta e fornecer o campo de apresentação da lista. HE e Pedido exibem traço. `app/chamados/services/resolver.py:152-167`; `app/templates/chamados/partials/_resolver_pessoa.html:35-42` |
| Esperando há | Resolver desde a última resposta exibida, sem ela desde abertura. HE desde o dia. Cobrar desde abertura. Texto e instante da resposta devem sair da mesma pergunta e da mesma leitura vigente. `app/chamados/services/resolver.py:53-54,73-74,152-167`; `app/chamados/models.py:5030-5063`; `app/docs/CORTES.md:2122` |
| Folha | Guardar em memória o dia original de `dias_do_fato`, distinto do Dia mostrado para Pedido. HE transporta mês e ano do recorte existente. `app/chamados/services/resolver.py:63-84`; `app/chamados/juizes.py:2657-2673` |
| Chegou e viu | Seleção e leitor do lote 1, para o quadro Cobrar. `app/chamados/services/pergunta_no_aparelho.py:59-83` |

Para nome curto do supervisor, a abreviação é uma decisão de apresentação. A Gestao de campo usa o nome do dono diretamente. `app/templates/core/painel_campo.html:61`; existência de outra convenção de abreviação aplicável [nao verificado].

**2.4. HE não medida.** `_quadros` recebe o estado `pendentes=None` dos recortes pertinentes de empresa e período. Manter o contador dos casos conhecidos e distinguir a indisponibilidade de retrato. Para HE inteiramente não medida, a pílula escolhida deve dizer “não medida”. `app/chamados/views_resolver.py:117-118`; `app/ponto/services/gestao_he.py:482-517`; `app/docs/BACKLOG.md:3051`

**2.5. Conta D3.** Conservar a unidade caso nas pílulas, pessoa na lista e `1 + outros` por linha. Recortar o período antes de folha paga e antes de agrupar as pessoas. Manter a paginação assinada, inclusive o conjunto de vistos. `app/chamados/services/resolver.py:110-140`; `app/chamados/views_resolver.py:113-136,148-180`

#### Leitores e escritores

| Escritor | Leitores |
|---|---|
| `_caso`, `casos_de_he`, `_com_dia`, `com_resposta` | Enriquecedor da página, `fila`, `da_pessoa` e apresentação das linhas. `app/chamados/services/resolver.py:43-84,99-120,152-193` |
| `_leitura`, `_busca` | `pagina`, `pessoa`, `_contados`, `_diferenca` e os endereços de navegação. `app/chamados/views_resolver.py:52-82,139-180,196-207` |
| `_quadros` | Barra de gestão, pílulas zeradas e JS de diferenças. `app/chamados/views_resolver.py:103-136`; `app/templates/chamados/resolver.html:9-10` |
| `pagina` e `pessoa` | Contexto da tabela e pacote do primeiro caso sobrevivente. `app/chamados/views_resolver.py:181-189,245-257` |

Os escritores persistentes das respostas, competências, supervisão e HE continuam nas respectivas portas. A leitura da Resolver tem selo de ausência de INSERT, UPDATE e DELETE. `app/chamados/models.py:5030-5063`; `app/colaboradores/services/estrutura.py:164-185`; `app/chamados/views_resolver.py:282-322`; `app/chamados/tests/test_resolver.py:547-554`

#### REDs e mutantes

Arquivo novo proposto `app/chamados/tests/test_resolver_lista.py`. [nao verificado]

| ID | Dado, ato e esperado | Mutante |
|---|---|---|
| R2.1 | Hoje 26/12/2026, empresa de corte 21, casos em junho, 21/11, dezembro e sem dia. Abrir sem escolha. De 21/11, Até vazio, antigo e sem dia excluídos. | Usar mês civil ou manter a lista sem período. `app/ponto/janelas.py:22-45,78-84` |
| R2.2 | Empresas com cortes distintos. Abrir e escolher uma empresa. O padrão nasce do menor início das empresas visíveis. | Escolher a primeira empresa ou somente a selecionada. `app/colaboradores/queries.py:78-87`; `app/docs/CORTES.md:2126` |
| R2.3 | Clicar ver todos, trocar lado, motivo, página, abrir gaveta e clicar Limpar. A marca acompanh

[truncado em 20000 de 45499 caracteres]

## 26/12 08:51 · sessao c48f15b296da · HAIKU-OPERADOR-PERGUNTA · leitura · origem=Code

RESUMO: achado | proximo: construir a volta 1 pelos lotes abaixo, com RED antes | onde: mensageria/nucleo/views.py:145

| Bloqueio | Veredito | Lote | Mudança |
|---|---|---|---|
| B01 | CONFIRMADO, com limite | A2, M | Eleger a rota do catálogo antes da busca global e fechar sua porta de autorização. `mensageria/nucleo/views.py:145-154` |
| B02 | CONFIRMADO, quanto aos dados acrescentados | A4 | Retirar os resultados do catálogo da persistência no navegador. `app/templates/core/_copiloto.html:142-159` |
| B03 | PARCIALMENTE CONFIRMADO | A1, A2, M | Eliminar a persistência e o transporte redundantes do pedido com CPF, conservando a busca e o diário previstos no aval. `app/core/views_ia.py:895-914` |
| B04 | CONFIRMADO | A1, A2, A3 | Completar a auditoria estrita das consultas e emissões recusadas. `app/core/ia_catalogo.py:819-869` |
| B05 | CONFIRMADO | A1 | Ler os dias da ausência pela autoridade existente e declarar a duração indeterminada. `app/ponto/turnos.py:2927-2944` |
| B06 | CONFIRMADO | A2, M | Conservar o período resolvido e distinguir continuação de pergunta independente. `app/core/views_ia.py:895-904,1033-1037` |
| B07 | CONFIRMADO | A2, M | Restaurar a precedência autorizada das ações, procedimentos, catálogo e chat anterior. `app/core/intake.py:208-243` |
| B08 | CONFIRMADO | A1, A3 | Completar históricos, saldos, projeções e arquivos pedidos. `app/core/ia_catalogo.py:276-389,696-720` |
| B09 | CONFIRMADO | A1 | Julgar a ação de ausência antes de ler colegas e a ação de edição antes de oferecer lançamento. `app/core/ia_catalogo.py:496-508,572` |
| B10 | CONFIRMADO | A1, A2, A4 | Ler saldo e vínculo vigente nas autoridades existentes e oferecer o acesso autorizado à tela. `app/core/ia_catalogo.py:444-481,514-572` |
| B11 | CONFIRMADO na nova exportação | A3 | Entregar células textuais seguras no CSV do catálogo. `app/relatorios/views.py:1495-1512` |
| B12 | CONFIRMADO | A1, A2, M | Exigir os campos do pedido e validar o envelope antes de consultar. `app/core/ia_catalogo.py:731-785` |
| B13 | CONFIRMADO | E | Conferir os pedidos completos e distinguir julgamento ausente de julgamento efetivo. `eval/juiz.py:200-223,353-381` |
| B14 | CONFIRMADO quanto à regressão introduzida | E | Isolar as rodadas, incluindo a publicação parcial agora permitida. `eval/noturno.py:39-62,129-135` |

## 1. Conferência e contrato das curas

O aval vigente está reproduzido em `app/docs/CORTES.md:2087-2112`. Os critérios aplicáveis são os itens 1, 2, 4, 5, 6 e 9 da LEI-AKITA (`CLAUDE.md:11-35`). Cada RED abaixo é uma especificação para o construtor, com montagem sintética. Sua falha atualmente e seu resultado em execução estão [nao verificado].

### B01 — Roteamento e permissão

**B01.1 — CONFIRMADO.** Caminho pela porta de produção:

1. `ia_perguntar` admite o usuário pela união das ações da IA e envia a pergunta ao serviço. `app/core/views_ia.py:958-965,1016-1021`.
2. `api_perguntar` executa `pergunta_de_rota` antes de `catalogo.atender`. `mensageria/nucleo/views.py:145-147`.
3. `_resolver_caixa_alta` procura pessoas por `core_client.pessoa`, usando a credencial do serviço. `mensageria/nucleo/ferramentas.py:628-669`; `mensageria/nucleo/core_client.py:377-393`.
4. A API chama `qs_colaborador(termo)` sem `visiveis`. O recorte do usuário ainda não aconteceu. `app/api/views_mensageria.py:1028`; `app/core/busca.py:119-136`.

A busca global já existia no chat anterior. A regressão consiste em executá-la também para perguntas cuja autorização e identificação de pessoas passaram a pertencer ao catálogo. O diff x3 situa a mudança em `mensageria/nucleo/views.py:145-147`.

**B01.2 — CONFIRMADO.** Quando o catálogo foi eleito e o Haiku devolve `pedido:null`, `atender` executa `return None`. A porta então chama `contexto_do_chat`, que pode carregar ausência e dados pessoais pelas ferramentas antigas. O core entrega o texto sem passar por `consultar`. `mensageria/nucleo/catalogo.py:145-146`; `mensageria/nucleo/views.py:153-154`; `mensageria/nucleo/ferramentas.py:372-432,676-697`; `app/core/views_ia.py:1033-1049`.

O teste `test_modelo_diz_que_nao_cabe_e_o_chat_de_hoje_responde` confirma que essa passagem foi deliberadamente incorporada. `mensageria/nucleo/tests/test_catalogo.py:174-181`.

**FORA DO AVAL:** refazer o RBAC de todas as ferramentas do chat anterior. O item (4) manda conservar os destinos e as respostas antigas de operação, fila, folha, HE, ficha e dia. Uma pergunta efetivamente atendida por essas portas deve continuar nelas. A recusa com os assuntos disponíveis cabe ao pedido que não encontra atendimento válido. `app/docs/CORTES.md:2097-2098,2107`.

**Decisão 01 — Cura.** Em `api_perguntar` e `catalogo.atender`, eleger a rota por texto, intenção e termos sintáticos, antes de resolver pessoa no cadastro. Uma vez eleita a consulta do catálogo, `pedido:null` encerra essa consulta com a recusa apropriada. A passagem ao chat antigo continua disponível pela precedência escrita no aval. `mensageria/nucleo/ferramentas.py:450-514,542-607`; `mensageria/nucleo/catalogo.py:76-91`.

**RED:** usuário com `ver_cadastro`, sem `ver_ausencias`, pergunta “quantos atestados tem maria?”, havendo homônima fora da visibilidade. Com pedido válido, recusa por falta de ação. Com `null`, recusa do catálogo. Em ambos, zero chamadas à busca global e aos blocos gerais. Controle com pergunta antiga atendida, mantendo resposta e motivo. Testes em `mensageria/nucleo/tests/test_catalogo.py:128-181` e `app/core/tests/test_ia_catalogo_chat.py:324-352`.

**Mutantes:** antecipar novamente `pergunta_de_rota`, devolver `None` ao receber `pedido:null` e permitir contexto geral após eleição do catálogo. Leitores afetados são `contexto_do_chat`, `copiloto.responder` e `ia_perguntar`. `mensageria/nucleo/views.py:145-160`; `app/core/views_ia.py:1033-1049`.

### B02 — Persistência no navegador

**CONFIRMADO quanto à ampliação introduzida.** A função `guardar` grava texto e links em `localStorage`, sob a chave `hxIaFio`. `restaurar` reproduz essas bolhas diretamente. O logout encerra a sessão Django e o histórico permanece acessível ao JavaScript na próxima abertura. `app/templates/core/_copiloto.html:142-159,185-199,225-226`; `app/core/views.py:81-86`.

O armazenamento de texto já existia. A obra acrescentou listas pessoais estruturadas e URLs de arquivos a esse armazenamento. O clique no arquivo exige outra verificação de permissão, mas a leitura do texto restaurado dispensa o servidor. `app/relatorios/views.py:1537-1555`.

**Decisão 02 — Cura.** Renderizar pergunta e resposta do catálogo na conversa aberta, conservando a continuidade pelo pedido da sessão do core. Excluir esse par de turnos da gravação e restauração em `localStorage`, inclusive candidatos de desempate e links. A resposta antiga conserva seu comportamento. `app/core/views_ia.py:895-914`; `app/templates/core/_copiloto.html:143-199`.

**RED:** administrador A consulta atestados de uma pessoa e baixa CSV. Recarrega a página após perder `ver_ausencias`, e depois administrador B entra no mesmo navegador. Nenhum dos dois restaura o resultado pessoal anterior. A sessão ainda autorizada aceita “em PDF” e refaz a consulta. Revisar o teste atual que exige restaurar o botão, `app/core/tests/test_smoke_clique_ia_perguntar.py:297-388`.

**Mutante:** recolocar pergunta, resposta ou links do catálogo na chave persistente. Leitores são `restaurar` e a montagem de `historico` em `enviar`. `app/templates/core/_copiloto.html:156-159,197-199`.

### B03 — CPF, texto médico e diário

O laudo reúne comportamentos de alcance diferente.

| Item | Veredito e prova |
|---|---|
| Pergunta original, inclusive CPF, chega ao modelo | **FORA DO AVAL como cura geral.** O chat anterior já encaminhava a pergunta original ao modelo. O aval exige busca por CPF. `mensageria/nucleo/copiloto.py:349-381,652-659`; `mensageria/nucleo/ia.py:79-94`; `app/docs/CORTES.md:2099` |
| Diário guarda a pergunta com eventual telefone, CID ou texto digitado pelo administrador | **FORA DO AVAL como sanitização universal.** A máscara anterior trata CPF, e o aval expressamente manda gravar a pergunta como qualquer outra. `mensageria/nucleo/diario.py:35-38,68-77,129-145`; `app/docs/CORTES.md:2104` |
| Pedido anterior cru com CPF retorna ao modelo | **CONFIRMADO.** A obra acrescenta a serialização de `pedido_anterior` ao prompt e conserva o pedido original após a busca. `mensageria/nucleo/catalogo.py:94-102`; `app/core/views_ia.py:895-904,1018-1019` |
| Sessão guarda CPF já resolvido | **CONFIRMADO.** Além do pedido da continuidade, há o pedido para arquivo e, na escolha, `pedido_original`. `app/core/views_ia.py:895-914,952` |
| Rótulos do diário e conteúdo do pedido antes da validação | **CONFIRMADO.** `catalogo.atender` deriva nomes de ferramentas do texto devolvido pelo modelo e grava o JSON completo como resposta do diário. `mensageria/nucleo/catalogo.py:147-150` |
| CID, documento ou texto médico proveniente dos lançamentos chega ao interpretador estruturado | **NÃO CONFIRMADO.** A projeção da ausência contém tipo, datas, dias, situação e existência de documento. O interpretador recebe pergunta e descritor. `app/core/ia_catalogo.py:169-176`; `mensageria/nucleo/catalogo.py:94-102` |

**Decisão 03 — Cura.** Depois de resolver CPF pelo `qs_colaborador` autorizado, conservar a identidade internamente pela referência escolhida e o pedido canônico, eliminando a duplicação `pedido_original`. Para a continuação enviada ao modelo, usar representação sem CPF já resolvido. O diário conserva sua máscara atual, aceita ferramentas somente dentre os assuntos declarados no descritor e dispensa a cópia integral do JSON do pedido. `app/core/busca.py:119-157`; `app/core/views_ia.py:895-914`; `mensageria/nucleo/diario.py:68-77`.

O pedido do modelo continua aceitando nome completo, parcial e CPF. As referências internas da escolha ficam na sessão e são revalidadas pelo core. `app/docs/CORTES.md:2099`; `app/core/ia_catalogo.py:854-878`.

**RED:** CPF sintético cru e mascarado localiza a mesma pessoa visível, com posterior “em PDF”. O CPF integral já resolvido fica ausente do estado de continuidade, da mensagem seguinte ao modelo e dos parâmetros do arquivo. Um pedido malformado contendo rótulo de assunto livre e texto médico em campo indevido recebe recusa, sem esses valores na lista de ferramentas ou na cópia do pedido no diário. `app/core/tests/test_ia_catalogo_chat.py:179-198,425`; `mensageria/nucleo/tests/test_catalogo.py:149-167`.

**Mutantes:** conservar o CPF em `pedido_original`, transportar novamente o identificador resolvido e aceitar rótulo arbitrário como ferramenta. Leitores do estado alterado são `_escolher_pessoa_catalogo`, `ia_perguntar` e `ia_arquivo`. `app/core/views_ia.py:928-952,1019`; `app/relatorios/views.py:1552-1553`.

### B04 — Auditoria

**CONFIRMADO item a item.** A origem é `consultar` e a porta de arquivo.

| Percurso | Trecho que comprova |
|---|---|
| Pedido, assunto ou coluna inválidos | `_validar` levanta `ValueError` e `consultar` retorna `_recusa` antes de `_auditar`. `app/core/ia_catalogo.py:819-822` |
| Tipo desconhecido ou férias em ausência | Retornos antecipados após a validação do filtro vivo. `app/core/ia_catalogo.py:836-840` |
| Escolha inválida ou visibilidade perdida | Os três caminhos de recusa retornam diretamente. `app/core/ia_catalogo.py:854-869` |
| Arquivo após perda de todas as ações | `ia_arquivo` retorna HTTP 403 antes de chamar `consultar`. `app/relatorios/views.py:1537-1543` |
| Pedido barrado perde identificação do solicitado | `_auditar(user, assuntos, [], ...)`. `app/core/ia_catalogo.py:825-834` |

**NÃO CONFIRMADO quanto a emissão bem-sucedida sem auditoria.** Existe a chamada `observ.evento(..., ator=user, estrito=True)` antes de montar o arquivo. O escritor propaga a falha quando estrito. `app/core/ia_catalogo.py:788-798,909`; `app/relatorios/views.py:1553-1563`; `app/core/observ.py:94-110`.

**Decisão 04 — Cura.** Completar os retornos do catálogo com uma auditoria única por tentativa, inclusive recusa e esclarecimento. Em pedido inválido, registrar os parâmetros reconhecíveis e o motivo, descartando valores arbitrários desconhecidos. Em consulta barrada conservar a identidade saneada dos termos solicitados, sem procurar pessoas para confirmar a recusa. `app/core/ia_catalogo.py:788-798,819-890`.

Na porta de arquivo, auditar a tentativa autenticada recusada antes do retorno antecipado. Quando não há chave reconhecida, registrar a tentativa sem inventar o pedido correspondente. Não copiar o resultado, documentos ou CPF integral. `app/docs/CORTES.md:2103`; `app/relatorios/views.py:1535-1555`.

**RED:** para cada linha da tabela, executar a porta, encontrar uma auditoria com ator correto, parâmetros seguros e motivo, e verificar ausência de resposta pessoal ou arquivo. Forçar falha do escritor em consulta e arquivo e provar que nenhum dado é entregue. `app/core/tests/test_ia_catalogo.py:245-275`; `app/core/tests/test_ia_catalogo_arquivo.py:162-210,289-321`; `app/core/tests/test_ia_catalogo_chat.py:335-342`.

**Mutantes:** suprimir auditoria em cada saída antecipada, trocar `estrito=True` por `False` e escrever a resposta na descrição. O escritor permanece `core.observ.evento(acao, modelo, objeto_id, *, descricao='', antes=None, depois=None, ator=None, ip=None, unica=False, estrito=False)`. `app/core/observ.py:94-142`.

### B05 — Ausência em aberto

**CONFIRMADO.** Caminho pela consulta de produção:

1. O produtor admite a duração indeterminada para os tipos correspondentes e grava `data_fim=None`. `app/ponto/services/ausencia.py:276-286,462,656-663`.
2. O leitor oficial mantém a ausência em aberto na janela posterior. `app/ponto/turnos.py:3473-3522`.
3. `_ler_ausencias` recupera a raiz e, sendo uma linha única sem fim, usa `primeira.dias_corridos or 1`. A interseção em dezembro de uma ausência iniciada em novembro resulta em zero dias. `app/core/ia_catalogo.py:185-229`.

O leitor já existente é:

- `ausencias_do_dp(de, ate, colaborador=None)`. `app/ponto/turnos.py:3500-3522`.
- `dias_da_ausencia(tipo, data, data_fim, ini, fim)`. `app/ponto/turnos.py:2927-2944`.
- `em_aberto_permitido(tipo)`, com o conjunto vivo `EM_ABERTO_VIVOS`. `app/ponto/catalogo/ausencias.py:198-205,469`.

**Decisão 05 — Cura.** Manter a seleção e o agrupamento pela raiz. Ler os dias de ocupação pela função `dias_da_ausencia` dentro da janela finita. Para lançamento indeterminado, informar que a duração definitiva está em aberto e contabilizar no histórico os dias transcorridos até hoje. Preservar a união das datas das raízes legadas. `app/core/ia_catalogo.py:185-242`; `app/ponto/turnos.py:2927-2944`.

**RED:** INSS indeterminado iniciado em 15/11/2026, uma linha, `dias_corridos=1`. Em 26/12, perguntar pelas ausências de 01 a 26/12. Esperado um lançamento, 26 dias no recorte e duração final indeterminada. Sem período, 42 dias transcorridos inclusive. PDF, CSV e chat conferem com o leitor oficial. `app/core/tests/test_ia_catalogo.py:192-225`; `app/core/tests/test_ia_catalogo_arquivo.py:82-141`.

**Mutantes:** voltar a usar `dias_corridos` para a vigência aberta, tratar todo `data_fim=None` como aberto ou usar `date.max` na contagem transcorrida. Leitores da projeção são `texto_da_consulta` e `tabelas_da_consulta`. `app/core/ia_catalogo.py:678-720`.

### B06 — Continuidade

**B06.1 — CONFIRMADO.** `consultar` resolve o período e guarda o absoluto na pendência. `_responder_catalogo` guarda o período absoluto no arquivo, mas conserva o relativo na continuidade, inclusive após resolver homônimo por `pedido_original`. A próxima pergunta volta a resolver com a data corrente. `app/core/ia_catalogo.py:885-890,910-914`; `app/core/views_ia.py:895-904,952,1019,1033-1037`.

**B06.2 — CONFIRMADO.** A igualdade de `pedido['pessoas']` decide a reutilização de `escolhas`. Uma pergunta completa, com o mesmo nome ambíguo, pode herdar a escolha anterior. `app/core/views_ia.py:1033-1037`. A instrução ao modelo já prevê que pergunta completa não herda o pedido. `mensageria/nucleo/catalogo.py:68-70`.

**Decisão 06 — Cura.** Guardar o período resolvido no pedido canônico da continuidade e da pendência. Reutilizar escolhas somente numa continuação explicitamente reconhecida, para as mesmas pessoas, revalidando a visibilidade. Pergunta independente reinicia o desempate. `app/core/views_ia.py:895-952,1033-1037`.

**RED:** duas pessoas homônimas, consulta em 26/12 pelos dias 13–22, escolha da segunda, passagem para 26/01 e pedido “em PDF”. Esperado dezembro e a segunda pessoa. Em seguida, “quantos atestados tem Maria em janeiro?” deve voltar a perguntar qual Maria. `app/core/tests/test_ia_catalogo_chat.py:262-289`; `mensageria/nucleo/tests/test_catalogo.py:224-242`.

**Mutantes:** salvar período relativo e reutilizar escolha pela igualdade textual em pergunta independente. Consumidores são a pendência, o arquivo e o interpretador da continuação. `app/core/views_ia.py:895-952,1018-1019`; `app/relatorios/views.py:1552-1553`.

### B07 — Precedência

Os quatro itens são confirmados, com a seguinte extensão.

| Percurso | Comprovação |
|---|---|
| “Relatório de atestados corrigidos” | `_SEGUE_COMO_HOJE` encontra `corrig` antes do reconhecimento de lista ou relatório. `mensageria/nucleo/catalogo.py:36-38,81-91` |
| “Troque a escala, o arquivo está anexado” | A intenção antiga reconhece `troque`, enquanto `pede_relatorio` não reconhece esse verbo antes de `arquivo`. `app/core/intake.py:150-174,208-243` |
| Palavra isolada “escala” ativa procedimento | O seletor de procedimentos casa palavras dos cards, inclusive `escala`. A obra não retirou esse percurso, embora o item (4) determine sua precedência nova. `mensageria/nucleo/ferramentas.py:429-434,2164-2198`; `mensageria/nucleo/cards/procedimento_vincular_escala.md:2` |
| `passou_de_44h` muda resposta | A mensageria converte `capacidade_ausente` em `fora_do_catalogo`, e o core substitui o texto. O caso já existia no golden. `eval/golden.py:307-308`; `mensageria/nucleo/views.py:155-157`; `app/core/views_ia.py:1038-1040` |

**Decisão 07 — Cura.** Reutilizar os verbos reconhecidos pela intenção existente para distinguir uma ação com anexo de um pedido de arquivo. Exigir intenção explícita para procedimento. Aplicar a precedência do item (4) antes dos termos genéricos e retirar a conversão indiscriminada de `capacidade_ausente`. `app/docs/CORTES.md:2098`; `app/core/intake.py:208-243`.

REDs:

| Cadastro e pergunta | Esperado | Teste e mutante | [nao verificado]
|---|---|---|
| Atendimentos de Maria, “relatório de atestados corrigidos” | Catálogo. Caso o filtro não tenha representação autorizada, recusa explícita | `mensageria/nucleo/tests/test_catalogo.py:76-91,174-181`. Mutante prioridade de `corrig` |
| Escala de Maria, “troque a escala, o arquivo está anexado” | Intenção de correção existente | `app/core/tests/test_ia_catalogo_chat.py:139-178`. Mutante retirar reconhecimento de `troque` |
| Maria com escala, “qual a escala da Maria?” e “não consigo vincular a escala” | Respectivamente ficha existente e procedimento solicitado | `mensageria/nucleo/tests/test_procedimento_responde_primeiro.py:32-69`. Mutante palavra solta do card |
| Perguntas antigas do golden, incluindo 44h | Mesmo destino e contrato de resposta de antes. Pergunta nova fora dos assuntos atendidos recebe a recusa com catálogo | `eval/test_catalogo.py:31-37`; `mensageria/nucleo/tests/test_catalogo.py:182-189`. Mutante remapeamento universal de motivo |

A prova precisa passar pela porta da mensageria, além do teste isolado do roteador. `mensageria/nucleo/views.py:145-160`.

### B08 — Combinações e saídas incompletas

#### B08.1 — Escala coletiva sem período

**CONFIRMADO.** `_ler_escalas` procura o primeiro vínculo somente sob `if not periodo and citadas`. O coletivo sem período começa hoje, contrariando o histórico inteiro. `app/core/ia_catalogo.py:334-342,384-389`; `app/docs/CORTES.md:2099`.

**Decisão 08.1 — Cura.** Retirar a condição `citadas` da descoberta do pri

[truncado em 20000 de 54291 caracteres]

## 26/12 08:45 · sessao 4487bad44102 · - · - · origem=Ronald (tmux)

B05, B08, B09 e B10 têm bloqueios confirmados, com ressalvas sobre a oferta de lançamento de férias, cuja escrita já está protegida pelo gate `editar_ferias` (app/core/intake.py:33-42).

- B05 — usar `dias_da_ausencia(tipo, data, data_fim, ini, fim)` e declarar lançamentos em aberto, preservando a contagem pela raiz (app/ponto/turnos.py:2927-2944,3473-3522).
- B08 — completar histórico coletivo, marcos congelados, projeção de saldo nos recortes previstos e arquivos explicitamente pedidos. Remover o teto de PDF introduzido pela obra (app/core/ia_catalogo.py:303-389,696-720,907-908).
- B09 — conferir `ver_ausencias` antes da contagem dos colegas e `editar_ferias` antes da oferta de lançamento (app/core/ia_catalogo.py:496-508,553-572).
- B10 — ler `PeriodoAquisitivo.dias_saldo`, consultar o vínculo vigente pelo carregador oficial e fornecer link GET autorizado para a tela de escala (app/ferias/models.py:219-220; app/escala/alimentacao.py:332-370; app/escala/views.py:267-305).

Confirmada também a regressão excepcional dos avisos em lote nas portas antigas (app/ferias/situacao.py:92-99,312-344).

C1 precisa explicitar os trechos da segunda pessoa. C2 precisa formular separadamente os dois conjuntos solicitados, ou restringir também as férias aos ativos. C3 está coerente com a regra dos períodos por assunto (app/core/ia_catalogo.py:334-389,393-418,769-778,842-906).

As respectivas curas, REDs, mutantes e assinaturas foram enviados ao agente principal. Nenhuma pergunta de lei necessária. Nenhum arquivo alterado.

## 26/12 08:44 · sessao 6bc413c310f1 · - · - · origem=Ronald (tmux)

**B01, B06, B07 e B12 confirmados. B03 parcialmente confirmado.** As ampliações introduzidas pela obra devem ser curadas. O tratamento universal das perguntas originais e a permissão do chat legado ficam fora do aval. `app/core/views_ia.py:895-904,958-965,1016-1049`, `mensageria/nucleo/catalogo.py:94-150`, `mensageria/nucleo/views.py:145-157`.

Curas e REDs detalhados encaminhados ao agente principal, incluindo o contrato de continuidade, a compatibilidade das versões e os controles dos destinos antigos. Nenhum arquivo alterado ou teste executado [nao verificado]. [nao verificado]

## 26/12 08:44 · sessao 58c658c1a76b · FOLHA-GESTAO-ETAPA-2 · leitura · origem=Code

RESUMO: achado | proximo: executar a sonda na sombra e devolver os quatro placares | onde: app/ponto/services/fechamento.py:2277

Três observações para a execução.

- O recálculo em memória apura a competência inteira. A sonda confronta esse resultado com a lavratura recortada até a demissão. `app/ponto/services/fechamento.py:2277-2285`.
- O montador mensal serve diretamente quando as faltas da competência coincidem com as do recorte e o status permite a montagem. Nos demais casos, a sonda chama suas peças constituintes. `app/folha/export.py:826-859`.
- Dos 138 desligados do anexo x_3, 89 pertencem às competências 11 e 12. O script percorre os desligados de todas as competências sem TXT vigente, pelo K6. `x_3_medida_producao.txt:12-34`, `app/folha/export.py:670-708`.

O funcionamento sob a role `leitor` e os resultados da execução permanecem [nao verificado].

```python
import contextlib
import logging
import multiprocessing as mp
import signal
import sys
import time
from collections import Counter
from datetime import timedelta
from decimal import Decimal
from types import SimpleNamespace

from django.db import connection, transaction
from django.utils import timezone

from colaboradores.models import Colaborador
from colaboradores.services.cadastro import codigo_dominio_e_numerico
from colaboradores.services.desligamento import esta_desligado
from escala.services.leitor_celula import grade_da_celula
from folha.export import (
    STATUS_NO_TXT,
    _rubricas_map,
    classificar_export,
    codigo_no_sistema_dominio,
    competencia_entregue,
    datas_falta,
    datas_falta_janela,
    eventos_do_fechamento_da_competencia,
    minutos_de_falta_por_dia,
    montar_bloco_falta,
    montar_linha_10,
    montar_linhas_export,
    validar_layout_dominio,
)
from folha.porta_export import (
    dias_acima_do_limite_sem_decisao,
    pendencias_he_da_janela,
)
from folha.services.rescisao import periodo_da_rescisao
from ponto.janelas import janela_anterior
from ponto.models import Batida, DiaPago, FechamentoMensal
from ponto.services.dia_pago import (
    CAMPOS_DIA,
    CAMPOS_AJUSTE,
    CAMPOS_GRADE,
    linhas_do_periodo,
    por_dia_da_grade,
    soma_do_periodo,
)
from ponto.services.espelho import espelho_do_colab
from ponto.services.fechamento import (
    fechamento_lido,
    recalcular_fechamento_mes,
)
from ponto.services.gestao_he import estado_por_dia, estado_do_dia
from ponto.services.he_pendente_lavrado import data_do_dia
from ponto.turnos import (
    batidas_apuraveis,
    dia_das_batidas,
    turnos_do_colab,
)


AGORA = timezone.now()
HOJE = timezone.localdate(AGORA)
DIA = timedelta(days=1)
LIMITE_TOTAL = time.monotonic() + 90 * 60
LIMITE_PESSOA = 20

# app/ponto/services/dia_pago.py:33-46
CAMPOS = CAMPOS_DIA + CAMPOS_AJUSTE + ("horas_extras",)

# Nomes dos eventos, sem códigos do Domínio.
# app/folha/export.py:447-477
EVENTOS = (
    "hora_extra_diurna",
    "hora_extra_100_diurna",
    "hora_extra_feriado_diurna",
    "folga_trabalhada_diurna",
    "adicional_noturno",
    "intrajornada_diurna",
    "atraso_diurno",
)

METRICAS = CAMPOS + tuple("evento." + e for e in EVENTOS)
PARES = (("D", "G"), ("D", "M"), ("G", "M"))

# app/folha/export.py:266-309
TIPOS_LAYOUT = (
    "reg10 len",
    "reg10 const",
    "reg10 campo matric",
    "reg10 campo comp",
    "reg10 campo rubrica",
    "reg10 campo valor",
    "reg10 campo cod_sistema",
    "reg11 soma",
    "reg11 len",
    "reg11 malformado",
    "reg11 data invalida",
    "linha desconhecida",
)

# app/folha/export.py:985-1154
MOTIVOS_C = {
    "rescisao_modulo_proprio",
    "sem_codigo_dominio",
    "codigo_dominio_invalido",
    "ferias_com_batida",
    "cadastro_zero",
    "furo_espelho",
    "nao_homologado",
    "he_sem_decisao",
}


# Proteção de saída. Os logs do recálculo podem conter nome.
# app/ponto/services/fechamento.py:1583-1595
class Sumidouro:
    def write(self, texto):
        return len(texto)

    def flush(self):
        pass


def referencia(arquivo, linha):
    if arquivo.startswith("/app/"):
        arquivo = "app/" + arquivo[len("/app/"):]
    elif arquivo.startswith("<"):
        arquivo = "sonda.py"
    elif not arquivo.startswith("app/"):
        arquivo = arquivo.rsplit("/", 1)[-1]
    return f"{arquivo}:{linha}"


def local_erro(exc):
    while exc.__cause__ is not None:
        exc = exc.__cause__

    tb = exc.__traceback__
    ultimo = "sonda.py:0"
    ultimo_app = None

    while tb is not None:
        arquivo = tb.tb_frame.f_code.co_filename
        ultimo = referencia(arquivo, tb.tb_lineno)
        if ultimo.startswith("app/"):
            ultimo_app = ultimo
        tb = tb.tb_next

    return f"{type(exc).__name__}@{ultimo_app or ultimo}"


class RegistroSeguro(logging.Handler):
    def __init__(self):
        super().__init__()
        self.locais = []

    def emit(self, registro):
        if registro.exc_info or registro.levelno >= logging.ERROR:
            self.locais.append(
                referencia(registro.pathname, registro.lineno)
            )


# Os handlers normais incluem arquivos.
# app/config/settings/saas.py:119-183
REGISTRO = RegistroSeguro()
for logger in logging.Logger.manager.loggerDict.values():
    if isinstance(logger, logging.Logger):
        logger.handlers.clear()
        logger.propagate = True

raiz = logging.getLogger()
raiz.handlers.clear()
raiz.addHandler(REGISTRO)
raiz.setLevel(logging.WARNING)


def etapa(erros, nome, funcao):
    """Savepoint próprio e recuperação de erro por fonte."""
    inicio_logs = len(REGISTRO.locais)
    try:
        with transaction.atomic():
            resultado = funcao()
            transaction.set_rollback(True)
        return resultado
    except Exception as exc:
        erros.append(f"{nome}@{local_erro(exc)}")
        return None
    finally:
        erros.extend(
            f"{nome}@falha_interna@{local}"
            for local in REGISTRO.locais[inicio_logs:]
        )


class Prazo(BaseException):
    pass


def estourou_prazo(*_args):
    raise Prazo()


def filho(recebe, envia, funcao, argumentos):
    recebe.close()

    with contextlib.redirect_stdout(Sumidouro()), \
            contextlib.redirect_stderr(Sumidouro()):
        try:
            with transaction.atomic():
                resposta = funcao(*argumentos)
                transaction.set_rollback(True)
            retorno = ("ok", resposta)
        except BaseException as exc:
            retorno = ("erro", local_erro(exc))
        finally:
            connection.close()

    try:
        envia.send(retorno)
    except (BrokenPipeError, EOFError, OSError):
        pass
    finally:
        envia.close()


def executar(funcao, argumentos, segundos):
    """
    Processo descartável, pipe anônimo e prazo externo.
    Permite interromper inclusive uma consulta bloqueada.
    """
    segundos = min(segundos, LIMITE_TOTAL - time.monotonic())
    if segundos <= 0:
        return ("prazo_total", referencia(__file__, sys._getframe().f_lineno)
                if "__file__" in globals() else "sonda.py:0")

    contexto = mp.get_context("fork")
    recebe, envia = contexto.Pipe(duplex=False)
    processo = contexto.Process(
        target=filho,
        args=(recebe, envia, funcao, argumentos),
    )

    try:
        signal.setitimer(signal.ITIMER_REAL, segundos)
        processo.start()
        envia.close()
        return recebe.recv()
    except Prazo as exc:
        return ("prazo", local_erro(exc))
    except Exception as exc:
        return ("erro", local_erro(exc))
    finally:
        signal.setitimer(signal.ITIMER_REAL, 0)
        recebe.close()
        envia.close()

        if processo.pid is not None:
            processo.join(timeout=0.05)
            if processo.is_alive():
                processo.kill()
                processo.join(timeout=0.1)


def descobrir_universo():
    # app/colaboradores/services/desligamento.py:27-53
    base = Colaborador.objects.filter(
        esta_desligado(filtro=True)
    )

    sem_data = base.filter(data_demissao__isnull=True).count()
    futura = base.filter(data_demissao__gt=HOJE).count()

    pessoas = []
    falhas = []
    entregues = 0
    entregas = {}

    for c in base.filter(
        data_demissao__lte=HOJE
    ).select_related("empresa").order_by("pk"):

        erros = []

        def consultar():
            # app/folha/services/rescisao.py:12-16
            ini, dem, fim = periodo_da_rescisao(c)

            # app/ponto/janelas.py:78-84
            ini_ant, fim_ant = janela_anterior(dem, c.empresa)

            chave = (c.empresa_id, fim.month, fim.year)
            if chave not in entregas:
                # app/folha/export.py:670-708
                entregas[chave] = competencia_entregue(*chave)

            return (
                entregas[chave],
                (c.pk, c.empresa_id, ini, dem, fim, ini_ant, fim_ant),
            )

        dados = etapa(erros, "universo", consultar)

        if dados is None:
            falhas.append((c.pk, erros))
        elif dados[0]:
            entregues += 1
        else:
            pessoas.append(dados[1])

    return pessoas, falhas, sem_data, futura, entregues


# A -----------------------------------------------------------------

def ler_gravado(c, mes, ano):
    # app/ponto/models.py:403-490
    return FechamentoMensal.objects.filter(
        colaborador=c, mes=mes, ano=ano
    ).first()


def ler_memoria(c, mes, ano, erros, rotulo):
    # app/ponto/services/fechamento.py:2277-2285
    f = etapa(
        erros, rotulo,
        lambda: fechamento_lido(c, mes, ano, agora=AGORA),
    )

    if f is not None:
        return f, "fechamento_lido"

    # Mesma autoridade, com propagação da exceção eventualmente
    # engolida pela primeira chamada.
    # app/ponto/services/fechamento.py:654-660,755,1583-1595
    f = etapa(
        erros,
        rotulo + "_diagnostico",
        lambda: recalcular_fechamento_mes(
            mes, ano,
            colaborador_ids=[c.pk],
            somente_leitura=True,
            retornar_objeto=True,
            propagar_falha=True,
            agora=AGORA,
        ).get(c.pk),
    )

    return f, "recalculo_diagnostico" if f is not None else "sem_memoria"


def ler_diario(c, ini, dem):
    # app/ponto/services/dia_pago.py:836-914
    somas, sem_lavra, sem_apuracao = soma_do_periodo([c], ini, dem)

    if c.pk in sem_lavra:
        return None, "sem_lavratura"

    if c.pk in sem_apuracao:
        return None, "sem_apuracao"

    if c.pk not in somas:
        return None, "sem_linha_diaria"

    # A cobertura mínima de soma_do_periodo é uma linha no recorte.
    # Conferir também os dias esperados pelas autoridades existentes.
    # app/escala/services/leitor_celula.py:494-533
    grade = grade_da_celula(c, ini, dem)

    # app/ponto/services/dia_pago.py:386-422
    mapas = por_dia_da_grade(grade)
    esperados = set().union(*(set(mapa) for mapa in mapas))

    # app/folha/export.py:169-183
    esperados.update(datas_falta_janela(c, ini, dem))

    # app/ponto/turnos.py:1864-1886
    turnos = turnos_do_colab(c, ini, dem, ate=AGORA)
    esperados.update(
        t.data_turno for t in turnos
        if t.entrada is not None and t.saida is not None
        and not t.aberto
    )

    # app/ponto/services/dia_pago.py:916-940
    presentes = set(linhas_do_periodo(c, ini, dem))

    if esperados - presentes:
        return None, "dia_esperado_sem_lavra"

    return somas[c.pk], None


def em_minutos(campo, valor):
    if valor is None:
        return None

    if campo in CAMPOS_GRADE:
        return Decimal(str(round(float(valor), 2)))

    # Precisão da conferência mensal e do reflexo.
    # app/ponto/services/dia_pago.py:621-640
    # app/ponto/services/fechamento.py:1384-1385
    casas = 4 if campo == "horas_reflexo_dsr" else 2
    return Decimal(str(round(float(valor), casas))) * 60


def projetar_diario(c, mes, ano, soma):
    if soma is None:
        return None

    # Objeto apenas para fornecer os campos à função real dos eventos.
    return SimpleNamespace(
        colaborador=c,
        mes=mes,
        ano=ano,
        **soma,
    )


def valores_da_fonte(f, erros, fonte):
    if f is None:
        return {}

    valores = {
        campo: em_minutos(campo, getattr(f, campo, None))
        for campo in CAMPOS
    }

    # Calcula as rubricas compostas pela autoridade do TXT.
    # app/folha/export.py:388-397,419-477
    eventos = etapa(
        erros,
        "eventos_" + fonte,
        lambda: eventos_do_fechamento_da_competencia(f),
    )

    if eventos is not None:
        por_evento = dict(eventos)
        for evento in EVENTOS:
            # Evento ausente de uma resposta válida significa
            # que aquela função não o emite.
            valores["evento." + evento] = em_minutos(
                evento, por_evento.get(evento, 0)
            )

    return valores


def fatos_posteriores(c, ini, dem, fim):
    n = Counter()
    valores_pos = None

    # A linha de ajuste tem identidade mensal e não tem dia.
    # app/ponto/models.py:316-330
    ajuste = DiaPago.objects.filter(
        colaborador=c,
        mes=fim.month,
        ano=fim.year,
        versao="motor",
        tipo=DiaPago.TIPO_AJUSTE,
        data__isnull=True,
    ).first()

    n["com_ajuste"] = int(ajuste is not None)
    n["sem_linha_ajuste"] = int(ajuste is None)

    if ajuste is not None:
        for campo in CAMPOS_AJUSTE:
            n["ajuste_" + campo + "_min"] = em_minutos(
                campo, getattr(ajuste, campo)
            )

    if dem == fim:
        return n, None

    pos = dem + DIA

    filtro = {
        "timestamp__date__gte": pos,
        "timestamp__date__lte": fim,
    }

    # app/ponto/models.py:28
    cruas = Batida.objects.filter(
        colaborador=c, **filtro
    ).count()

    n["batida_civil_crua_marcas"] = cruas
    n["batida_civil_crua_pessoas"] = int(bool(cruas))

    # app/ponto/turnos.py:2997-3028
    marcas = list(
        batidas_apuraveis(c).filter(
            **filtro
        ).values_list("pk", flat=True)
    )

    n["batida_civil_apuravel_marcas"] = len(marcas)
    n["batida_civil_apuravel_pessoas"] = int(bool(marcas))

    if marcas:
        # App atribui a data do turno ou o dia civil da órfã.
        # app/ponto/turnos.py:3041-3069
        por_batida = dia_das_batidas(c, ini, fim)

        for pk in marcas:
            data = por_batida.get(pk)
            if data is None:
                n["batida_sem_dia_julgado"] += 1
            elif data > dem:
                n["batida_dia_pos_marcas"] += 1
            else:
                n["batida_atribuida_ate_dem_marcas"] += 1

    n["batida_dia_pos_pessoas"] = int(
        n["batida_dia_pos_marcas"] > 0
    )
    n["cauda_ate_dem_pessoas"] = int(
        n["batida_atribuida_ate_dem_marcas"] > 0
    )

    # São faltas referentes a dias posteriores à demissão.
    # app/folha/export.py:169-183
    faltas = datas_falta_janela(c, pos, fim)
    n["falta_decidida_dia_pos_dias"] = len(faltas)
    n["falta_decidida_dia_pos_pessoas"] = int(bool(faltas))

    # A mesma autoridade que alimenta o fechamento.
    # app/folha/export.py:125-142
    # app/ponto/services/fechamento.py:1182-1183
    minutos = minutos_de_falta_por_dia(c, pos, fim)
    n["falta_decidida_dia_pos_min"] = sum(minutos.values())

    # app/ponto/services/dia_pago.py:916-940
    linhas = linhas_do_periodo(c, pos, fim)
    n["dia_lavrado_pos_dias"] = len(linhas)
    n["dia_lavrado_pos_pessoas"] = int(bool(linhas))

    # Contribuição efetivamente registrada pelo caminho O85.
    # app/ponto/services/dia_pago.py:287-290
    n["o85_lavrado_pos_min"] = sum(
        (linha.detalhe or {}).get("o85_dia_sem_vinculo_min", 0)
        for linha in linhas.values()
    )

    if linhas:
        # app/ponto/services/dia_pago.py:836-914
        somas, _, _ = soma_do_periodo([c], pos, fim)
        valores_pos = somas.get(c.pk)

    return n, valores_pos


def causas_observadas(par, campo, delta, fatos, pos):
    if campo in CAMPOS_AJUSTE:
        return ("ajuste_competencia_sem_dia",)

    if fatos is None:
        return ("evidencia_pos_indisponivel",)

    causas = []

    if fatos["batida_dia_pos_pessoas"]:
        causas.append("coexiste_batida_dia_pos")

    if fatos["falta_decidida_dia_pos_pessoas"]:
        causas.append("coexiste_falta_dia_pos")

    if fatos["dia_lavrado_pos_pessoas"]:
        causas.append("coexiste_lavra_pos")

    valor_pos = pos.get(campo)
    if valor_pos is not None and valor_pos != 0:
        causas.append("rubrica_lavrada_pos")

        if par.startswith("D") and delta == valor_pos:
            causas.append("delta_coincide_com_lavra_pos")

    if campo == "horas_falta" and fatos["falta_decidida_dia_pos_min"]:
        valor_falta = em_minutos(
            campo, fatos["falta_decidida_dia_pos_min"] / 60
        )

        if par == "DM" and delta == valor_falta:
            causas.append("delta_coincide_com_falta_decidida_pos")

    return tuple(causas or ["causa_nao_demonstrada"])


def comparar(fontes, motivos, fatos, pos):
    comparados = []
    sem = []

    for a, b in PARES:
        par = a + b

        for campo in METRICAS:
            va = fontes[a].get(campo)
            vb = fontes[b].get(campo)

            ausencias = []

            for fonte, valor in ((a, va), (b, vb)):
                if valor is not None:
                    continue

                if fonte == "D" and campo in CAMPOS_AJUSTE:
                    motivo = "ajuste_sem_dia"
                elif fonte == "D" and campo == "horas_extras":
                    motivo = "total_sem_campo_diario"
                else:
                    motivo = motivos.get(fonte) or "campo_sem_resposta"

                ausencias.append(f"{fonte}.{motivo}")

            if ausencias:
                sem.append((par, campo, "+".join(ausencias)))
                continue

            delta = vb - va

            causas = (
                causas_observadas(par, campo, delta, fatos, pos)
                if delta else ()
            )

            comparados.append((par, campo, delta, causas))

    return comparados, sem


# B -----------------------------------------------------------------

def tipo_layout(mensagem):
    # app/folha/export.py:266-309
    for prefixo in TIPOS_LAYOUT:
        if mensagem.startswith(prefixo):
            return prefixo.replace(" ", "_")
    return "tipo_desconhecido"


def montar_candidato(c, f, ini, dem, fim, erros):
    n = Counter()
    recusas = []

    codigo = (c.codigo_dominio or "").strip()

    # app/colaboradores/services/cadastro.py:53-60
    if not codigo:
        recusas.append("sem_codigo")
    elif not codigo_dominio_e_numerico(codigo):
        recusas.append("codigo_invalido")

    # app/folha/export.py:34-45,273-282
    if len(codigo) > 10:
        recusas.append("codigo_largo")

    for motivo in recusas:
        n["cadastro_" + motivo] += 1

    if f is None:
        n["sem_memoria"] = 1
        return n, [], recusas + ["sem_memoria"], Counter()

    mes, ano = fim.month, fim.year

    # app/folha/export.py:169-185
    recorte = datas_falta_janela(c, ini, dem)
    mensal = datas_falta(c, c.empresa, mes, ano)

    n["faltas_recorte_dias"] = len(recorte)
    n["faltas_fora_recorte_dias"] = len(set(mensal) - set(recorte))
    n["faltas_fora_recorte_pessoas"] = int(mensal != recorte)

    # app/folha/export.py:1156-1164
    rubricas = _rubricas_map(c.empresa)

    # app/folha/export.py:388-397
    eventos = eventos_do_fechamento_da_competencia(f)

    for evento, valor in eventos:
        if valor and evento not in rubricas:
            n["sem_mapa_" + evento] += 1
            recusas.append("sem_mapa_" + evento)

    if recorte and "falta_diurna" not in rubricas:
        n["sem_mapa_falta_diurna"] += 1
        recusas.append("sem_mapa_falta_diurna")

    try:
        # app/folha/export.py:23-32
        cod_sistema = codigo_no_sistema_dominio(c.empresa)
    except ValueError as 

[truncado em 20000 de 40243 caracteres]

## 26/12 08:43 · sessao 65ea3d88541a · - · - · origem=Ronald (tmux)

**B13 confirmado.** Os conselhos omitem campos obrigatórios e `pedido_confere` permite pedidos estruturalmente inválidos, inclusive por campos ausentes e comparação de valores falsos com `None`. Saída contendo objeto provoca `TypeError`. A madrugada também conta IDs sem julgamento e pode declarar ausência de buracos em rodada incompleta. `eval/golden.py:8-19`, `eval/juiz.py:200-223,353-381`, `eval/noturno.py:17-21,39-40,62-79,107-108`.

Cura no juiz existente e no noturno, conforme REDs encaminhados. `eval/test_catalogo.py:45-82`, `eval/test_noturno.py:121-169`.

**B14 confirmado quanto à regressão introduzida pela publicação parcial.** Os nomes compartilhados são anteriores à obra, mas agora uma execução incompleta pode publicar e substituir resultado completo no mesmo nome. O novo histórico por caso aumenta a consequência dessa perda. `eval/harness.py:94-105`, `eval/noturno.py:39-62,129-135`, x_3_diff_producao.patch [linha não verificada].

Isolar cada rodada, inclusive a entrada compartilhada com o gerador. O paralelismo interno da `Future` está correto. `eval/gerador.py:78-86`, `eval/juiz.py:78,269-276`, `eval/harness.py:112-127`, `eval/test_noturno.py:69-83`.

Lote único da sessão em `eval/`, dependente do contrato de pedido acordado entre core e mensageria. Nenhuma pergunta de lei. A execução real e a incidência produtiva permanecem [nao verificado].

## 26/12 08:40 · sessao 208bfebce924 · HAIKU-OPERADOR-PERGUNTA · verificador · origem=Code

RESUMO: bloqueia 14 | fila 1 | commit 9d3929d219a7df71a26eb774bd4450290cb6b4e2 | proximo: volta 1, corrigir os bloqueios e escrever os três REDs adicionais, depois suite inteira, selos de host e madrugada real | onde: mensageria/nucleo/views.py:145

## 1. Bloqueios

### B01 — Permissão contornada pelo roteamento

**Classe:** bloqueio de permissão.

A mensageria resolve pessoas antes de decidir se a pergunta pertence ao catálogo. Esse caminho consulta o cadastro global pela credencial do serviço, sem o usuário que perguntou. `mensageria/nucleo/views.py:145-147`; `mensageria/nucleo/ferramentas.py:628-669`; `app/api/views_mensageria.py:1028`.

Além disso, quando o modelo devolve `{"pedido": null}`, a consulta volta ao chat antigo, que carrega os blocos gerais e pode devolver ausências de pessoas sem o recorte autorizado. O core entrega essa resposta sem julgamento individual da ação do assunto. `mensageria/nucleo/catalogo.py:145-146`; `mensageria/nucleo/views.py:153-154`; `app/core/views_ia.py:1038-1049`.

O próprio teste admite esse percurso para uma pergunta de atestados com filtro desconhecido. `mensageria/nucleo/tests/test_catalogo.py::test_modelo_diz_que_nao_cabe_e_o_chat_de_hoje_responde`.

**Destino:** decidir a entrada no catálogo sem consultar pessoas globalmente. Uma consulta identificada como do catálogo precisa terminar pela sua porta autorizada, inclusive quando o pedido não couber.

### B02 — Respostas pessoais sobrevivem à troca de usuário

**Classe:** bloqueio de permissão.

O histórico do navegador usa a chave fixa `hxIaFio`. Guarda a resposta completa, inclusive os lançamentos e nomes, e a restaura sem consultar o servidor. O logout encerra a sessão Django, mas esse histórico permanece no navegador. `app/templates/core/_copiloto.html:142-159,185-186,225`; `app/core/views.py:81-86`.

Um segundo administrador no mesmo navegador pode receber a lista consultada pelo primeiro. A revogação de uma ação também não impede a restauração das respostas anteriores. `app/templates/core/_copiloto.html:156-159`.

**Destino:** proteger o histórico do catálogo pela identidade e pela autorização vigente, incluindo troca de usuário e perda de permissão.

### B03 — CPF e texto médico chegam ao modelo e ao diário

**Classe:** bloqueio de dado pessoal e de saúde.

A pergunta original entra literalmente no prompt enviado ao Haiku. O pedido anterior também entra literalmente e pode conter CPF. `mensageria/nucleo/catalogo.py:94-102`; `mensageria/nucleo/ia.py:79-94`; `app/core/views_ia.py:1016-1019`.

O diário mascara CPF por expressão regular, mas conserva eventual CID, telefone ou texto médico escrito na pergunta. Também utiliza os nomes de assuntos devolvidos pelo modelo antes da validação do core. `mensageria/nucleo/diario.py:38,68-77,129-145`; `mensageria/nucleo/catalogo.py:147-150`.

O pedido original com CPF permanece na sessão e pode voltar ao modelo na continuidade. `app/core/views_ia.py:895-904,1019`.

**Destino:** tratar os identificadores e dados sensíveis antes do transporte, da persistência e do diário. O CPF deve continuar funcionando para localizar a pessoa, com a resolução dentro do core.

### B04 — Há consultas e tentativas de emissão sem auditoria

**Classe:** bloqueio de entrega obrigatória.

A auditoria das consultas bem-sucedidas usa corretamente `estrito=True`, ator explícito e parâmetros do pedido. Contudo, várias recusas retornam antes da auditoria:

- Assunto, coluna ou pedido inválido. `app/core/ia_catalogo.py:819-822`.
- Tipo desconhecido ou férias pedidas pelo assunto ausência. `app/core/ia_catalogo.py:836-840`.
- Escolha inválida ou pessoa cuja visibilidade mudou. `app/core/ia_catalogo.py:854-869`.
- Download recusado quando o usuário perdeu todas as ações da IA. `app/relatorios/views.py:1537-1543`.

A auditoria de pedido barrado também perde as pessoas solicitadas, gravando `pessoas=[]`. `app/core/ia_catalogo.py:825-834`.

**Destino:** completar a trilha de consulta e emissão, inclusive nas recusas, com parâmetros saneados e autoria. A emissão bem-sucedida já possui a barreira estrita exigida. `app/core/ia_catalogo.py:788-798,909-910`; `app/relatorios/views.py:1553-1563`.

### B05 — Ausência indeterminada entra na conta com zero dias

**Classe:** bloqueio de conta e de segunda regra.

O leitor oficial admite ausência sem data final que permanece vigente durante a janela. O leitor de dias também conhece essa semântica. `app/ponto/turnos.py:2927-2944,3500-3522`.

O catálogo, entretanto, trata uma raiz única sem fim por `dias_corridos or 1` e calcula a interseção a partir desse número. `app/core/ia_catalogo.py:215-229`.

Contraexemplo pela porta existente: afastamento INSS indeterminado iniciado em novembro, com duração cadastrada de um dia, consultado em dezembro. O lançamento pertence à mesa do DP em dezembro, mas o catálogo devolve um lançamento e zero dias. O produtor aceita a ausência indeterminada. `app/ponto/services/ausencia.py:276-286,462,656`; `app/ponto/catalogo/ausencias.py:93`.

**Destino:** ler a duração na janela pela autoridade existente e representar explicitamente o lançamento que ainda está em aberto. O total definitivo de um lançamento indeterminado continua desconhecido.

A conta das faixas fechadas e das raízes legadas homogêneas está coberta pelos casos existentes. `app/core/tests/test_ia_catalogo.py:76-112,192-225`.

### B06 — Continuidade muda período ou escolhe pessoa silenciosamente

**Classe:** bloqueio de mistura silenciosa.

O período resolvido vai para a pendência de escolha e para o arquivo. O pedido guardado para continuidade, porém, conserva o período relativo original. `app/core/ia_catalogo.py:885-890`; `app/core/views_ia.py:895-904,952`.

Exemplo: perguntar pelos dias 13 a 22 em dezembro, resolver o homônimo, atravessar janeiro e pedir «em PDF». O novo pedido pode recalcular janeiro, embora fosse uma continuação da consulta de dezembro. `app/core/views_ia.py:1019,1033-1037`; `app/core/ia_catalogo.py:44-99`.

Há também reutilização automática das escolhas quando a lista textual de pessoas coincide com a anterior, independentemente de a nova frase ser uma pergunta completa. Uma consulta nova pelo mesmo nome ambíguo pode herdar o homônimo escolhido anteriormente. `app/core/views_ia.py:1033-1037`.

**Destino:** conservar a identidade do pedido e seu período resolvido nas continuações. Exigir novo esclarecimento quando a pergunta for independente.

### B07 — A precedência ainda quebra consultas e ações existentes

**Classe:** bloqueio de regressão e entrega obrigatória.

Três percursos concretos:

- «Relatório de atestados corrigidos da Maria» encontra `corrig` em `_SEGUE_COMO_HOJE` e vai ao chat antigo antes de o roteador considerar o pedido de relatório. `mensageria/nucleo/catalogo.py:36-38,76-91`.
- «Troque a escala do João, o arquivo está anexado» correspondia à intenção existente. O novo reconhecimento de relatórios não contempla `troque` como verbo anterior a `arquivo`, podendo retirar a ação do intake. `app/core/intake.py:150-174,208-243`.
- O procedimento antigo continua selecionado pelas palavras declaradas no card, inclusive a palavra isolada `escala`. A entrada do catálogo não alterou essa seleção no caminho antigo. `mensageria/nucleo/ferramentas.py:429-434,2164-2198`; `mensageria/nucleo/cards/procedimento_vincular_escala.md:2`.

Existe ainda alteração expressamente testada de resposta antiga: `passou_de_44h` passa de `capacidade_ausente` para `fora_do_catalogo`, com substituição do texto pelo core. `eval/golden.py:307`; `mensageria/nucleo/views.py:155-157`; `app/core/views_ia.py:1038-1040`.

**Destino:** corrigir a precedência nas origens do roteamento e conservar o contrato dos casos antigos, conforme item (4).

### B08 — Há combinações obrigatórias que não chegam à saída

**Classe:** bloqueio de entrega.

- Escala coletiva sem período consulta somente hoje. O histórico inteiro é carregado exclusivamente quando há pessoas citadas nominalmente. Isso contraria o item (5). `app/core/ia_catalogo.py:334-342,384-389`.
- O histórico de escala agrupa pelo vínculo e imprime o horário atual do template. Se o horário mudou, o passado pode aparecer reescrito, ignorando os marcos congelados da célula. `app/core/ia_catalogo.py:346-369`; `app/escala/models.py:1245-1272`; `CLAUDE.md:129-136`.
- Férias por posto calculam `saldos`, mas os valores ficam fora da frase, das linhas e dos arquivos. A resposta anuncia saldo por pessoa sem entregá-lo. `app/core/ia_catalogo.py:303-324,678-720`.
- Férias por empresa ou praça nem sequer calculam o saldo, embora o aval aceite esses recortes. `app/core/ia_catalogo.py:304-323`.
- Conselho de férias ou escala pedido isoladamente em PDF ou CSV nunca recebe arquivo. O download também recusa expressamente essa combinação. `app/core/ia_catalogo.py:696-704`; `app/relatorios/views.py:1549-1551`.
- Acima de 3.000 linhas, um pedido explícito de PDF vira CSV. O aval fornecido não estabelece esse limite. `app/core/ia_catalogo.py:37-38,696-704,907-908`; `x_1_aval.txt:14`.

**Destino:** completar a saída conforme os leitores autorizados, incluindo a projeção do saldo e o período histórico efetivamente solicitado. Resolver o limite do PDF dentro do contrato aprovado.

### B09 — Conselho de férias ultrapassa ações autorizadas

**Classe:** bloqueio de permissão.

O conselho exige `ver_ferias`, mas consulta ausências dos colegas sem conferir `ver_ausencias`. A quantidade de pessoas fora permite inferir a ausência de outro colaborador quando o posto tem poucas pessoas. `app/core/ia_acoes.py:53-60`; `app/core/ia_catalogo.py:496-508,553-568`.

Além disso, oferece o lançamento de férias mesmo ao usuário que possui somente a ação de leitura. A ação de lançamento exige `editar_ferias`. `app/core/ia_catalogo.py:572`; `app/core/intake.py:33-42`.

**Destino:** aplicar as ações correspondentes às informações adicionais e à oferta de escrita. Informar explicitamente a limitação quando a ação faltar.

### B10 — Conselhos fazem afirmações que o leitor não sustenta

**Classe:** bloqueio de resposta incorreta.

**Férias:** com saldo de cinco dias e pedido de quinze, o catálogo sugere quinze e pode dizer «sem avisos de agendamento». O leitor de avisos não verifica saldo, enquanto a porta existente recusa quantidade superior ao saldo. `app/core/ia_catalogo.py:514,525-527,560-572`; `app/ferias/situacao.py:323-378`; `app/ferias/views.py:246-253`.

**Escala:** na ausência de proposta, o texto chama o template do diagnóstico de «escala de hoje». O diagnóstico escolhe `vinculos[0]` da janela, que pode ser um vínculo já encerrado. Uma pessoa cujo último vínculo encerrou ontem pode receber uma escala vigente inexistente. `app/core/ia_catalogo.py:475-481`; `app/ponto/services/diagnostico_escala.py:191-205`.

**Escala sem template:** a resposta orienta conferir a tela, mas não fornece o acesso solicitado pelo item (7). `app/core/ia_catalogo.py:444-449`.

**Destino:** conferir o saldo pelo leitor existente, obter a escala vigente por `vinculo_do_dia` e entregar o acesso autorizado à tela nas propostas sem aplicação automática.

### B11 — CSV permite fórmula no Excel

**Classe:** bloqueio de segurança do arquivo.

`gerar_csv` escreve diretamente os valores recebidos através de `csv.writer`. O escape estrutural do CSV não impede uma célula iniciada por `=`, `+`, `-` ou `@` de ser interpretada como fórmula. `app/relatorios/views.py:1495-1512`.

Um nome de posto é texto de cadastro e chega diretamente à coluna selecionada. `app/colaboradores/views.py:904-916`; `app/relatorios/views.py:1394-1405`.

**Destino:** neutralizar fórmulas na exportação do catálogo e testar nomes e rótulos com caracteres iniciadores de fórmula. A existência de tal valor em produção está [nao verificado].

### B12 — Pedido incompleto e falhas não possuem contrato fechado

**Classe:** bloqueio de mistura silenciosa e falha de resposta.

O contrato do modelo estabelece os campos `pessoas`, `recorte` e `periodo`, mas o core admite sua omissão. Um pedido incompleto contendo apenas assunto e saída ganha automaticamente todas as pessoas visíveis, sem filtro e com histórico inteiro. `mensageria/nucleo/catalogo.py:48-63`; `app/core/ia_catalogo.py:731-768,893-896`.

Um JSON válido com `{"pedido": {}}` recebe motivo `pedido_catalogo`, mas desaparece do retorno por teste de valor verdadeiro. Assim, nem passa pela validação do core. `mensageria/nucleo/catalogo.py:105-127`; `mensageria/nucleo/views.py:149-152`.

O core também aceita o JSON retornado pelo serviço sem conferir se o objeto externo é um dicionário. Uma resposta JSON como lista pode chegar ao `.get()` e produzir erro. `app/core/views_ia.py:40-50,1021-1049`.

**Destino:** validar o envelope e exigir os campos obrigatórios antes de qualquer ampliação de universo. Responder de forma determinada aos pedidos malformados.

### B13 — A madrugada pode declarar julgamento que não aconteceu

**Classe:** bloqueio de integridade do veredito.

O juiz confere somente os campos presentes no esperado. Nos dois conselhos de origem, faltam validações de campos essenciais, inclusive saída. Um pedido inválido para o core pode ganhar `pedido_certo`. `eval/golden.py:8-19`; `eval/juiz.py:200-223`; `app/core/ia_catalogo.py:731-785`.

Uma saída com objetos dentro da lista `saida` também pode provocar `TypeError` no `set(veio)`. `eval/juiz.py:215-216`.

No julgamento antigo, um ID devolvido sem campo `veredito` é carregado como `?`. O noturno considera o caso presente e deixa de incluí-lo em `faltaram`. Uma rodada parcial com todos os casos restantes verdes ainda escreve «Nenhum buraco. Nada a fazer». `eval/juiz.py:353-354,378-381`; `eval/noturno.py:17-21,62,76-79,107-108`.

**Destino:** exigir pedido estruturalmente válido, distinguir ausência de veredito e acerto, e impedir conclusão de rodada completa quando houver perguntas sem julgamento.

### B14 — Rodadas simultâneas podem compartilhar arquivos

**Classe:** bloqueio de concorrência e mistura de dados.

Dentro de uma execução do harness, a `Future` pertence à pergunta corrente e o resultado é recolhido antes da gravação. Esse percurso está correto. `eval/harness.py:110-127`; `eval/test_noturno.py:69-83`.

Entre duas execuções simultâneas, existem três colisões:

- Nome do JSONL com precisão de minuto e abertura em modo `w`. `eval/harness.py:94,105`.
- Arquivo fixo `/tmp/juiz_entrada.json`, tanto no host como no contêiner. `eval/juiz.py:78,269-276`.
- Relatório com nome correspondente somente à data. `eval/noturno.py:129-130`.

Uma rodada pode sobrescrever o material ou o veredito da outra. Isso também compromete a conservação do último julgamento válido. `eval/noturno.py:39-40,55-62`.

**Destino:** identificar e isolar os arquivos de cada rodada, inclusive a entrada do juiz, e publicar os resultados completos sem sobrescrever o último veredito válido.

## 2. Fila

**F01 — Projeções redundantes.** O catálogo monta `rotulos` no retorno de cadastro, mas tanto a resposta quanto os arquivos leem os rótulos diretamente de `CATALOGO`. O valor adicional é conferido pelo teste sem utilização na saída de produção. Simplificar depois dos bloqueios, na própria obra. `app/core/ia_catalogo.py:398,418,685,710`; `app/core/tests/test_ia_catalogo.py:504-520`.

## 3. Respostas complementares às perguntas do verificador

| Pergunta | Veredito da leitura |
|---|---|
| 1. Permissão | O caminho interno de `consultar` julga todas as ações antes dos leitores, aplica visibilidade e restringe candidatos e parecidos. Os escapes estão em B01, B02 e B09. `app/core/ia_catalogo.py:823-878` |
| 2. Saúde | A projeção de ausência contém tipo, datas, dias, situação e presença de documento. CPF e telefone ficam fora das colunas de cadastro. A entrada e o diário permanecem vulneráveis conforme B03. `app/core/ia_catalogo.py:169-176,617-619` |
| 3. Auditoria | Emissões bem-sucedidas passam pela auditoria estrita antes do gerador. Recusas incompletamente auditadas em B04. `app/core/ia_catalogo.py:788-798,909`; `app/relatorios/views.py:1553-1563` |
| 4. Conta | Faixas fechadas usam interseção inclusiva; raízes legadas são agrupadas. Rejeitadas e férias ficam fora pelo leitor oficial. Esperas aparecem separadamente. Ausência aberta falha conforme B05. `app/core/ia_catalogo.py:185-242,270-274` |
| 5. Segunda regra | Tipos médicos são vivos, por `CAT.TIPOS_MEDICOS`. Os problemas de duração e marcos históricos estão em B05 e B08. `app/core/ia_catalogo.py:182,367`; `app/ponto/catalogo/ausencias.py:472` |
| 6. Ordem | B07. O teste das 68 perguntas antigas verifica o roteador isolado. O comportamento real das respostas permanece [nao verificado]. `eval/test_catalogo.py:31-37` |
| 7. Pessoa e período | Busca direta aceita nome parcial e CPF, recusando matrícula e referência interna. As viradas de mês e ano têm testes. A continuidade falha em B06. `app/core/busca.py:119-157`; `app/core/tests/test_ia_catalogo.py:275-300` |
| 8. Conselhos | A ordenação normal de férias usa menos avisos, menos pessoas fora e data mais próxima. Limite vencido usa ordem de calendário. A escala sem proposta declara nenhuma sugestão aberta. Restam B09 e B10. `app/core/ia_catalogo.py:488,535-568` |
| 9. Arquivo | O clique refaz os leitores e confere ação e visibilidade. Uma sessão diferente não possui a chave. Com dados estáveis, os testes comparam as raízes das três saídas. Alterações posteriores são refletidas no download. B11 continua aberto. `app/relatorios/views.py:1531-1563`; `app/core/tests/test_ia_catalogo_arquivo.py:82-141,181-210` |
| 10. Texto de colaborador | O caminho estruturado não envia descrições, documentos ou linhas ao interpretador. A validação limita o pedido aos leitores declarados. O caminho antigo reaberto em B01 permanece fora dessa garantia. `mensageria/nucleo/catalogo.py:94-102,140-150`; `app/core/ia_catalogo.py:169-176,731-785` |
| 11. Falha | Erro de transporte possui resposta própria. JSON ilegível tem duas tentativas. A compatibilidade das versões existe pelo descritor opcional. Restam os formatos incompletos de B12. `app/core/views_ia.py:1021-1031`; `mensageria/nucleo/catalogo.py:116-137` |
| 12. Tela | Texto por `textContent`, links locais validados e rótulo PDF fixo. A casca admin possui o copiloto. A casca de colaborador, deliberadamente, não o possui. `app/templates/core/_copiloto.html:166-184`; `app/core/tests/test_selo_copiloto_so_na_casca_admin.py:35-39` |
| 13. Madrugada | O paralelismo reduz o tempo do harness, mas os 72 vereditos no prazo permanecem [nao verificado]. O oráculo ainda pode gastar 120 segundos antes do tiro; o juiz faz chamadas sequenciais. B13 e B14 impede certificar a cura. `eval/oraculo.py:107-118`; `eval/harness.py:107-116`; `eval/juiz.py:78-98` |
| 14. Alcance | Ver abaixo. |
| 17. Código simples | F01. Nenhum outro órfão de função foi comprovado nesta leitura. [nao verificado] |

### Alcance dos leitores existentes

- **Férias:** a função singular virou casca da função em lote. Os consumidores continuam sendo a remarcação e a API de situação de férias. O teste compara os avisos em 60 datas. A equivalência em execução está [nao verificado]. `app/ferias/situacao.py:312-378`; `app/ferias/views.py:528`; `app/api/views_mensageria.py:840`; `app/ferias/test_a3_situacao_de_ferias.py::AvisosEmLoteTest`.
- O tratamento de falha mudou. `_dia_de_descanso` absorve exceções do leitor singular; o novo caminho chama `fatos_do_periodo` diretamente. A preservação desse comportamento nas duas portas antigas precisa entrar na volta. `app/ferias/situacao.py:92-99,333-344`.
- **Gerador:** preserva a montagem das colunas e reutiliza PDF e CSV com o título, rodapé e amostra anteriores. Existe teste de equivalência dos bytes do CSV e do texto do PDF, agrupado e simples. `app/relatorios/views.py:1515-1526,1610-1623`; `app/relatorios/tests/test_builder_por_posto.py::test_gerador_compartilhado_preserva_bytes_csv_e_texto_pdf`. Resultado executado [nao verificado].

## 4. Proibido e Pronto do aval

### Proibido

| Item | Situação |
|---|---|
| Escritas além das autorizada

[truncado em 20000 de 25970 caracteres]

## 26/12 08:40 · sessao 68416bc0a4f9 · CENTRAL-DE-ACAO-GAVETA · construtor · origem=Code

RESUMO: verde | proximo: Code certificar igualdade e RED | onde: app/chamados/tests/test_resolver.py:589

G-1/G-2: ambas as aberturas com 1 e 9 casos exigem igualdade exata, teto de 75, caso correto e resposta renderizada (test_resolver.py:590-614).  
Pela leitura, a igualdade é esperada nas duas aberturas (views_resolver.py:218-221, services/resolver.py:193,238-240).  
Mutante proposto: acrescentar uma consulta por caso em `da_pessoa` (services/resolver.py:191).  
G-3: somente o teste indicado mudou. Suite e mutante [nao verificado]. [nao verificado]

## 26/12 08:36 · sessao ffd0a80c5179 · - · - · origem=Ronald (tmux)

D pode medir desligados pela função `dias_na_janela(colaborador, ini, fim, ano, agora)`, passando a demissão como fim do período. O mensal e essa função utilizam o mesmo montador de HE. `app/ponto/services/he_pendente_lavrado.py:76-89`, `app/folha/porta_export.py:537-548`.

```python
dias = dias_na_janela(c, ini, demissao, ano, agora)  # app/ponto/services/he_pendente_lavrado.py:76

pendencias = pendencias_he_da_janela(
    [d for _, d in dias], ini, demissao, c.pk
)  # app/folha/porta_export.py:157

estados = estado_por_dia(
    [c.pk], ini, demissao
)  # app/ponto/services/gestao_he.py:69

sem = {
    p["dia"]: p["minutos_do_dia"]
    for p in pendencias
    if estado_do_dia(estados, c.pk, p["dia"]) == "sem_decisao"
}  # app/ponto/services/gestao_he.py:98

acima = dias_acima_do_limite_sem_decisao(
    pendencias, int(c.empresa.limite_decisao_he_min or 0), estados
)  # app/folha/porta_export.py:207

medida = {
    "pessoas": int(bool(sem)),
    "dias": len(sem),
    "minutos": sum(sem.values()),
    "pessoas_acima": int(bool(acima)),
    "dias_acima": len(acima),
}
```

Usar o fim visual na data da demissão é relevante porque o espelho escolhe o vínculo pela data final e depende desse vínculo para construir a grade de HE. `app/ponto/services/espelho.py:1126, 1307, 516-519`.

Falha da grade pode ser capturada internamente e resultar em espelho sem grade. Convém registrar os respectivos avisos por arquivo e linha, mantendo o texto privado e a medição como indisponível. `app/ponto/services/espelho.py:587-588`.

A execução sob a role `leitor` permanece [nao verificado]. As chamadas examinadas usam leitura e memória. `app/ponto/services/espelho.py:1031-1265`, `app/ponto/services/fechamento.py:2277-2285`.

## 26/12 08:35 · sessao 7b2a96a724b6 · - · - · origem=Ronald (tmux)

Fechamento em memória e lavratura:

- `periodo_da_rescisao(c)` devolve `(início, demissão, fim_competência)`. `app/folha/services/rescisao.py:12-16`.
- `soma_do_periodo([c], início, demissão)` devolve `(somas, sem_lavratura, sem_apuracao)`. A cobertura exige uma linha diária no recorte e não comprova cobertura de todos os dias esperados. `app/ponto/services/dia_pago.py:836-910`.
- `CAMPOS_DIA` contém as rubricas horárias e três campos em minutos. `CAMPOS_AJUSTE` contém DSR e banco, sem data. Estes últimos devem ser classificados como `sem_comparacao` nos pares envolvendo a soma diária. `app/ponto/services/dia_pago.py:32-46, 836-844`.
- `fechamento_lido(c, mes, ano, agora=...)` usa o recálculo mensal em memória. Sua execução efetiva sob `leitor` está [nao verificado]. `app/ponto/services/fechamento.py:2277-2285`.
- O fallback de diagnóstico é `recalcular_fechamento_mes(mes, ano, colaborador_ids=[c.pk], somente_leitura=True, retornar_objeto=True, propagar_falha=True, agora=...)`. Mantém a apuração canônica e propaga falhas internas. `app/ponto/services/fechamento.py:654-660, 755, 1583-1595`.
- `dia_das_batidas(c, ini, fim)` atribui cada batida ao dia julgado do turno ou ao dia civil quando nenhuma jornada a reclama. `app/ponto/turnos.py:3041-3069, 3119-3128`.
- `minutos_de_falta_por_dia(c, ini, fim)` é a fonte dos minutos de falta empregada pelo fechamento. `app/folha/export.py:125-142`, `app/ponto/services/fechamento.py:1182-1183`.
- `soma_da_competencia(c, mes, ano, periodo=(ini_pos, fim_comp))` pode quantificar as rubricas efetivamente lavradas após a demissão. A ausência dessas linhas deve continuar identificada como ausência de evidência. `app/ponto/services/dia_pago.py:621-640`.

As assinaturas e limitações foram encaminhadas ao agente principal. Nenhum arquivo foi alterado.

## 26/12 08:35 · sessao ad42cea9f3eb · - · - · origem=Ronald (tmux)

- **B:** `montar_linhas_export()` aceita fechamento injetado e seleção explícita, mas consulta faltas na competência inteira. Pode ser reutilizada se o recorte produzir as mesmas faltas e o status estiver entre `aberto` e `aprovado`. Nos demais casos, utilizar suas funções constituintes. `app/folha/export.py:804-859`.
- **Validação:** classificar erros por prefixos fixos do validador, validar individualmente para atribuir recusas e validar também a concatenação multiempresa. A ausência de código precisa de conferência própria, pois o montador completa o código vazio com zeros. `app/folha/export.py:34-45,266-309`, `app/colaboradores/services/cadastro.py:53-60`.
- **C:** a prévia corrente chama o classificador sobre o gravado. A geração mensal usa os fechamentos refeitos em memória. Recomendo contagens distintas para ambas as leituras, com ausência de fechamento ou apuração declarada separadamente. `app/folha/previa.py:45`, `app/folha/views.py:203-211`, `app/folha/export.py:881-911`.
- **Batidas posteriores:** `dia_das_batidas()` permite distinguir a data de atribuição do turno da data civil da batida. `app/ponto/turnos.py:3041-3069`.

Assinaturas, detalhes de retorno e referências adicionais enviados ao agente principal. Nenhuma execução em banco [nao verificado].

## 26/12 08:29 · sessao 65d50336dc5b · FOLHA-GESTAO-ETAPA-2 · leitura · origem=Code

RESUMO: achado | proximo: medir na producao, conferir na sombra e devolver o contrato para aval | onde: app/ponto/services/fechamento.py:875

# TXT-RESCISAO-DOMINIO — Dossiê da parte B

**Há quatro achados que precisam entrar no contrato.**

- O fechamento mensal recebe a competência inteira. O fim do vínculo limita parte da apuração, mas existem caminhos de dinheiro que continuam lendo a janela completa. `app/ponto/services/fechamento.py:875-892, 1048-1055, 1182`.
- O desligado com HE pendente está expressamente dispensado da retenção por HE no mensal. `app/folha/export.py:1119-1134`.
- Guardar o TXT de rescisão no acervo mensal atual interferiria na vigência do mensal e nos juízes que consultam a entrega. `app/folha/models.py:150-169`, `app/folha/export.py:670-742`.
- A gaveta de rescisão já lê horas até a data pelo acervo diário. O montador mensal lê o fechamento mensal e consulta as faltas da competência inteira. A igualdade dos valores exige prova. `app/relatorios/cartao_pela_celula.py:326-378`, `app/folha/export.py:826-859`.

**Medida de produção:** os anexos fornecidos contêm avais, conferências e registros de obras. As quantidades de desligados, códigos inválidos, fechamentos, fatos posteriores à demissão e HE pendentes estão [nao verificado].

## 1. De onde sai o número

### Fechamento gravado

O fechamento recebe a janela da empresa.

`app/ponto/services/fechamento.py:875-892`

> `_data_ini, _data_fim = janela_fechamento(mes, ano, colab.empresa...)`

A apuração por fatia recebe o intervalo da competência, e cada vínculo limita sua própria fatia.

`app/ponto/services/fechamento.py:282-286, 1007`

> `min(fim, esc.data_fim)`

No desligamento, o executor grava a demissão e encerra os vínculos ativos.

`app/colaboradores/services/desligamento.py:230-232`

> `fechar_vinculos_ativos(colaborador, dia, ...)`

Portanto, há um corte indireto pelo vínculo. A garantia de que **todas as rubricas** do fechamento estejam cortadas na demissão ainda falta. `app/ponto/services/fechamento.py:1048-1055, 1182`.

| Componente | Comportamento encontrado |
|---|---|
| Apuração do vínculo | A fatia termina na vigência final da escala. `app/ponto/services/fechamento.py:282-316` |
| Célula de trabalho | A leitura da grade trata o período posterior à demissão como `fora_vinculo`. `app/escala/services/leitor_celula.py:39-68, 520-533` |
| Células futuras | O encerramento alcança a regeneração futura. Células geradas sem vínculo podem perder os marcos e passar a `trabalha=False`. Há guardas para células humanas e exportadas. `app/colaboradores/services/vinculo.py:746-755`, `app/ponto/portas/celula.py:308-349` |
| Batida posterior | A coleta de batidas órfãs ainda usa a janela inteira. Seus minutos podem integrar horas trabalhadas. `app/ponto/services/fechamento.py:1048-1055, 1086-1093` |
| Falta decidida | `_faltas_por_dia` consulta o início e o fim da competência. Uma falta aprovada posterior à demissão pode alcançar o cálculo. `app/ponto/services/fechamento.py:1182`, `app/folha/export.py:125-142` |
| DSR | O motor considera previsto, dias e HE na semana. O resultado mensal contém o reflexo. `app/ponto/motor_calculo_v2.py:3000-3084`, `app/ponto/services/fechamento.py:1382-1386` |
| Feriado | Os feriados são carregados para a janela e julgados nas fatias. A exportação aplica a regra de rubrica conforme a competência. `app/ponto/services/fechamento.py:828-839, 895-907`, `app/folha/export.py:342-397` |

Há ainda uma diferença entre o furo apurado e a falta decidida. O primeiro pertence ao julgamento do dia. A segunda vem de ausência com efeito de desconto. `app/ponto/models.py:354-375`.

### Turno que cruza a demissão

Respondido pela **L-085**.

`app/docs/LEIS.md:119`

> A JORNADA PERTENCE AO DIA DE INICIO, inclusive para domingo, feriado, contagem de semana e DSR: hora depois da meia-noite herda o dia em que o plantao COMECOU, e nunca cria trabalho no dia seguinte.

Assim, um turno pertencente ao dia da demissão conserva sua saída na madrugada seguinte. O motor filtra pelo dia da jornada e calcula o par entrada-saída. `app/ponto/motor_calculo_v2.py:2845-2851, 2880-2884`.

Uma batida em data posterior à demissão, isoladamente, ainda não prova trabalho indevido nem dinheiro indevido. `app/ponto/turnos.py:3045-3059`, `app/docs/LEIS.md:119`.

### Autoridade para o TXT

Existem três funções relevantes.

- `periodo_da_rescisao()` determina o recorte correto, do início da competência à demissão inclusive. `app/folha/services/rescisao.py:12-16`.
- `soma_do_periodo()` lê as horas diárias lavradas dentro de um intervalo. `app/ponto/services/dia_pago.py:836-872`.
- `fechamento_lido()` obtém um fechamento pela mesma apuração mensal, em memória. Atualmente recebe mês e ano, sem argumento para um fim de período arbitrário. `app/ponto/services/fechamento.py:2277-2285`.

**Base do contrato:** conferir primeiro se a lavratura diária já contém todas as rubricas necessárias ao TXT no recorte correto. Onde houver divergência da fonte, a cura pertence à autoridade da apuração. `CLAUDE.md:11-16`, `app/docs/LEIS.md:115`.

O montador também precisa receber a janela de rescisão na consulta das faltas. Já existe `datas_falta_janela(colaborador, ini, fim)`, mas o montador chama `datas_falta(colaborador, empresa, mes, ano)`. `app/folha/export.py:169-185, 852`.

O DSR requer conferência no fechamento. A regra mensal já exclui sua emissão como evento de importação.

`app/folha/export.py:466-474`

> DSR NAO E EVENTO DE IMPORT: e REFLEXO, a folha calcula [...] o Dominio reflete sozinho a partir da HE e do adicional noturno.

Respondido por **MARCA-QUATRO-RESCISAO** e pela regra do montador mensal.

## 2. Duas competências ainda não pagas

H12 responde expressamente o destino da competência anterior.

`app/folha/export.py:54-60`

> Demissao DEPOIS do fim nao e rescisao desta competencia.

`app/folha/export.py:981-984`

> o mes trabalhado sai no TXT mensal como o de qualquer ativo

Exemplo para uma empresa com corte no dia 21 e demissão em 26/12:

| Período trabalhado | Competência da linha | Destino pela regra atual |
|---|---|---|
| 21/11 a 20/12 | `202612` | Mensal |
| 21/12 a 26/12 | `202701` | Rescisão |

As competências são determinadas pelo fim da janela, e o montador representa esse fim em `YYYYMM`. `app/ponto/janelas.py:22-45`, `app/folha/export.py:838`.

Se o Ronald decidir reunir as duas competências numa rescisão, cada evento precisa conservar sua competência de origem. Transferir também a anterior exige decidir o que acontece com sua elegibilidade no mensal pela H12. A interpretação desse arquivo pelo Domínio está [nao verificado].

### Como saber se a anterior já saiu

`app/folha/export.py:670-708`

> predicado = existe ExportacaoDominio vigente para empresa+competencia

Esse é o juiz K6. Com `registro=True`, devolve o próprio registro vigente.

Existe uma ressalva expressa no código.

`app/folha/export.py:1119-1128`

> A entrega pode ter sido parcial. Preserva quem consta do TXT vigente

Para conferir se a pessoa saiu, consulta-se `ExportacaoDominio.conteudo` usando `partes_da_linha()`, pela empresa, competência e matrícula normalizada. A cópia do arquivo permite comprovar a presença dos eventos emitidos. `app/folha/export.py:224-256, 1119-1128`, `app/folha/models.py:116`.

Também existe o juiz K10, que considera o TXT vigente ou a marca de pagamento externo.

`app/folha/services/competencia_paga.py:23-65`

> TXT vigente (K6) ou marca externa ativa.

A importação efetiva, o pagamento efetivo e a presença no arquivo antigo sem conteúdo disponível estão [nao verificado].

## 3. HE pendente

### O que o código faz hoje

**O desligado não é retido por HE sem decisão no mensal**, inclusive quando H12 permite sua entrada na competência anterior.

`app/folha/export.py:1126-1134`

> `if linha['colab'] in aptos and linha['colab'] not in desligados`

A porta também exclui o desligado da coleta dessa pendência.

`app/folha/porta_export.py:537-548`

> `if not esta_desligado(c)`

Existe teste específico para o desligado com 27 minutos de HE pendente. O da competência anterior entra e o da competência da demissão sai por `rescisao_modulo_proprio`. `app/folha/tests/test_he_retem_so_o_colab.py:339-351`.

### O que a lei decide sobre dinheiro

`app/docs/LEIS.md:117`, L-097:

> nenhuma HE nasce sozinha.

> Autorizar e porta propria [...] e so ai os minutos passam a contar

> "Nao" tem o mesmo efeito do padrao e grava CIENCIA com trilha.

A mesma lei recebeu três emendas relevantes:

- A cauda após o marco de saída conta como trabalhado e noturno. A classificação em HE permanece sujeita à decisão.
- Feriado trabalhado com escala correta paga pelo ciclo.
- HE fora da janela, acima do limite e sem decisão retém somente a pessoa no mensal.

`app/docs/LEIS.md:117`.

**Respondido pela L-097:** HE de ponta sem autorização permanece fora da rubrica de HE.

**Ainda há decisão de produto:** o TXT de rescisão pode sair com as horas já decididas e o informativo da HE pendente, ou aguardar a decisão individual quando houver pendência relevante. A nova porta precisa dessa definição. `app/folha/export.py:1111-1154`, `app/docs/LEIS.md:117`.

Pagar a HE pendente automaticamente exigiria emenda da L-097.

## 4. Código Domínio

A função real é `codigo_dominio_e_numerico()`.

`app/colaboradores/services/cadastro.py:53-60`

```python
return codigo.isascii() and codigo.isdigit()
```

O chamador remove os espaços das extremidades. A função aceita um ou mais dígitos ASCII. O cadastro comporta até 20 caracteres, enquanto o layout reserva dez posições à matrícula. `app/colaboradores/models.py:311-315`, `app/folha/export.py:34-45`.

O desligado sem código recebe primeiro o motivo da rescisão.

`app/folha/export.py:985-1001`

```python
if sai_pela_rescisao(colab, _fim_cj):
    ...
    out.append(item); continue
if not item['codigo_dominio']:
    ...
if not codigo_dominio_e_numerico(item['codigo_dominio']):
    ...
```

Por isso o problema do código fica encoberto quando a pessoa sai por rescisão na classificação mensal.

A nova porta deverá conferir código ausente, código inválido pela função existente e validade da linha produzida pelo montador. `app/colaboradores/services/cadastro.py:53-60`, `app/folha/export.py:266-309`.

A quantidade hoje afetada está [nao verificado].

## 5. Onde guardar cada TXT gerado

O modelo atual é `ExportacaoDominio`.

`app/folha/models.py:105-138`

```python
empresa
mes
ano
gerado_em
gerado_por
nome_arquivo
hash_sha256
total_linhas
reexportacao
conteudo
invalidada_em
invalidada_motivo
substituida_por
```

A identidade da vigência é a tripla empresa, mês e ano. As versões são linhas distintas, e a vigente é determinada pela maior combinação de `gerado_em` e `pk`. `app/folha/models.py:150-169, 201-259`.

### Quem lê esse acervo

| Leitor | Efeito de uma rescisão inserida no acervo atual |
|---|---|
| Vigia do TXT | Compararia o recorte rescisório com o cálculo mensal. `app/folha/services/vigia_txt.py:200-251` |
| Diff e Haiku Export | Interpretariam a rescisão como outra versão mensal. `app/folha/haiku_export.py:60-139` |
| Regeneração e retificação | Poderiam selecionar a rescisão como registro vigente ou invalidá-la. `app/folha/management/commands/regerar_txt_dominio.py:72-128` |
| Tela Exportar | Apresentaria uma emissão rescisória como exportação da empresa. `app/folha/views.py:380-395, 549-585` |
| Histórico mensal | Misturaria finalidades de arquivo. `app/folha/services/exportacoes.py:6-25` |
| Juiz de entrega K6 | Passaria a considerar entregue a tripla da rescisão. `app/folha/export.py:670-708` |
| Juiz de pagamento K10 e marcos do fechamento | Poderia considerar a competência paga por sua emissão. `app/folha/services/competencia_paga.py:23-65`, `app/ponto/services/fechamento.py:1905-1943` |
| Guarda da célula e portas dependentes da entrega | Receberiam o marco alterado. `app/folha/export.py:711-742`, `app/ponto/portas/he.py:390-400` |

### Alternativas de armazenamento

Proposta de desenho para aprovação, com custo estrutural baseado no modelo atual. `app/folha/models.py:105-259`.

| Alternativa | Custo |
|---|---|
| Campo ou tipo novo no modelo atual | Migration, adaptação do escritor, separação obrigatória em todos os leitores de vigência, entrega, diff, histórico e guarda. Ainda exige representar mais de uma empresa e competência. |
| Tabela própria de emissão rescisória | Migration, escritor e leitores próprios. Registro do arquivo, conteúdo, hash, ator, data, estado e associação aos itens incluídos. Os leitores mensais atuais podem conservar seu contrato. |

A segunda alternativa tem menor interferência nas autoridades mensais identificadas. A decisão de desenho ainda depende do contrato aprovado. `app/folha/export.py:670-742`, `.claude/skills/dinheiro-e-exportacao/SKILL.md:46-50`.

## 6. Várias empresas num arquivo

A linha de evento mensal já contém a identificação da empresa.

`app/folha/export.py:34-45`

```python
return f'10{mat}{comp}{rub}11{val}{cod}'
```

| Campo | Largura |
|---|---:|
| Registro `10` | 2 |
| Código Domínio da pessoa | 10 |
| Competência `YYYYMM` | 6 |
| Código da rubrica | 4 |
| Constante `11` | 2 |
| Valor | 9 |
| Código de integração da empresa | 10 |
| **Total** | **43** |

Fonte das posições e larguras: `app/folha/export.py:266-282`.

`codigo_no_sistema_dominio()` lê a integração ativa da empresa. `_rubricas_map()` resolve as rubricas específicas da empresa sobre as globais. `app/folha/export.py:23-32, 1156-1164`.

A montagem conjunta pode reutilizar o montador por empresa e competência, reunindo os blocos resultantes. Os registros `11` de falta precisam acompanhar imediatamente seu registro `10`, pois contêm somente data e constante. `app/folha/export.py:215-221, 826-859`.

O validador atual:

- Verifica comprimento, constante e campos numéricos.
- Confere a quantidade de registros `11` após a rubrica `8792`.
- Aceita estruturalmente linhas com códigos de empresas diferentes.
- No bloco `8792`, conta os filhos e avança, sem validar individualmente suas datas.

`app/folha/export.py:266-309`.

A aceitação real pelo módulo de rescisão do Domínio, a interpretação de competências distintas no mesmo arquivo, o tratamento da reimportação e o nome exigido para arquivos multiempresa estão [nao verificado].

Outro achado para o histórico futuro. O agregador atual usa somente matrícula e rubrica, podendo juntar pessoas de empresas distintas que tenham a mesma matrícula.

`app/folha/export.py:310-320`

> `d = out.setdefault(L[2:12], {})`

O diff rescisório precisará conservar a identidade da empresa e da competência.

## 7. A mesma pessoa em dois arquivos

Hoje, `ExportacaoDominio.registrar()` sempre cria uma versão e sinaliza se já existia exportação para aquela tripla. Isso controla versões do mensal. `app/folha/models.py:201-220`.

### Contrato de identidade proposto

A emissão rescisória deve identificar o episódio efetivo de desligamento, a pessoa, a empresa e a competência de cada conjunto de eventos, com registro imutável do código Domínio utilizado. Existe fundamentação para essa identidade no histórico de vínculo. `app/colaboradores/models.py:548-591`, `app/colaboradores/services/desligamento.py:260-266`.

| Caso | Guarda proposta |
|---|---|
| Gerar a mesma rescisão duas vezes | Consultar a emissão existente e oferecer o download da mesma cópia. |
| Mensal e rescisão | Conferir os eventos do mensal pela empresa, competência e código; considerar também versões anteriores que possam ter sido importadas. |
| Duas competências | Registrar a participação da pessoa em cada competência incluída no arquivo. |
| Readmissão e nova demissão | Identificar o novo episódio de desligamento. |
| Correção de rescisão já gerada | Emissão de correção com vínculo ao arquivo anterior, motivo e trilha. |

Essas guardas são propostas de contrato. A existência de uma marca rescisória equivalente hoje está [nao verificado]. O modelo mensal fornece o precedente de histórico, invalidação e cópia fiel. `app/folha/models.py:105-220`.

A readmissão exige atenção especial.

`app/colaboradores/services/desligamento.py:315-341`

```python
colaborador.situacao = 'ativo'
colaborador.data_demissao = None
```

O mesmo colaborador pode voltar a ficar ativo. O histórico registra tanto desligamentos efetivos quanto agendamentos, exigindo identificação do episódio correto. `app/colaboradores/services/desligamento.py:193-205, 260-266`.

A tela poderá mostrar **TXT gerado**, quando, por quem, competências incluídas e acesso à cópia. A indicação de importação ou pagamento dependerá de evidência própria, pois a tela mensal já pede que o operador confira se o arquivo anterior foi importado. `app/folha/views.py:287-319`.

## 8. O que o contrato emenda

### CRON15-E-RESCISAO-0512-0050, item 2

`app/docs/PROMPTS.md:3524`

> UI-RESCISAO lei Gerar TXT: SUBSTITUI no 0025 so os trechos do TXT -- DECIDIDO PELA LEI H12 + retrato_folha.py:44 + DINHEIRO item 3: v1 SEM TXT, drawer entrega Preview PDF e resumo das horas ate a data com saldo de banco na data; TXT de rescisao REGISTRADO como obra propria apos layout do contador. PROIBIDO porta nova de export, prorrogar de novo sem aval.

**Emenda:** o aval fornecido em x_1 dispensa a espera pelo layout do contador. A nova porta entra após a aprovação do contrato. O registro literal do novo aval na cópia está [nao verificado].

### DINHEIRO, item 3

`.claude/skills/dinheiro-e-exportacao/SKILL.md:46-50`

> 3. O TXT E FOTOGRAFIA, nao pagamento: UM arquivo VIGENTE por empresa/competencia, gerar de novo SUBSTITUI; nome CANONICO (empresa + mes + ano, sem versao/data/hash); versoes anteriores guardadas em silencio em `folha/models.py::ExportacaoDominio` (conteudo, hash, data, quem, substituida por), invalidadas so pela porta `invalidar` (nunca toca conteudo nem hash), NUNCA apagadas e NUNCA na UI -- consulta pelo HAIKU-EXPORT. Nenhuma trava nem aviso de tela por exportada/trancada/paga: correcao provada entra em qualquer competencia; importacao e pagamento sao do Dominio.

**Emenda:** estabelecer a identidade própria, histórico, nome e regras de emissão e correção dos TXT rescisórios, inclusive multiempresa.

### Nota da exportação

`app/folha/export.py:975-980`

> desligado com demissao na janela NAO trafega no TXT mensal — as verbas dele saem pelo modulo de RESCISAO do Dominio [...] Emitir aqui DUPLICA o acerto. Papel do ponto: espelho integro ate a data da demissao [...] ressalva informativa no export, nunca pendencia.

**Emenda:** autorizar o novo arquivo destinado ao módulo de rescisão, preservando o destino definido pela nota.

Também exige ajustar a descrição literal do retrato.

`app/folha/retrato_folha.py:43`

> Rescisao na janela: sai pelo modulo de rescisao do Dominio, nao pelo TXT.

### H12

`app/docs/PROMPTS.md:1860`

> demissao DEPOIS do fim da janela_competencia nao sai como rescisao_modulo_proprio.

**Emenda condicionada:** somente se Ronald decidir transportar a competência anterior pelo arquivo de rescisão e transferir dela a responsabilidade mensal. A H12 já determina a saída mensal da competência anterior. `app/folha/export.py:981-990`.

### LEI-DESLIGADO-NAO-TRAVA

`app/folha/export.py:1372-1374`

> colaborador desligado NAO retem a folha em NENHUM dia da competencia -- nem antes nem depois da saida. Dias sem batida antes da saida nao travam: aparecem como INFORMATIVO para o DP (rescisao), nunca como trava nem na lista do supervisor

**Emenda necessária:** declarar a condição de emissão da rescisão perante HE pendente. Os dias sem batida já têm destino definido pela lei.

### MARCA-QUATRO-RESCISAO

`app/docs/PROMPTS.md:3561`

> DECIDIDO PELA LEI rescisao_modulo_proprio + H12 (UI-RESCISAO-CONSTROI-0512-0025: verba e do Dominio, o Hasner entrega horas e fatos) -- v1 nao calcula avos de ferias, projecao do aviso nem reflexo de DSR/baixa do banco; registro de aviso trabalhado x indenizado vai para a v2 no BACKLOG.

**Respondido por MARCA-QUATRO-RESCISAO:** o Hasner entrega horas e fatos. As verbas rescisórias pertencem ao Domín

[truncado em 20000 de 38810 caracteres]

## 26/12 08:28 · sessao 2fc7d3efca52 · CENTRAL-DE-ACAO-GAVETA · construtor · origem=Code

RESUMO: verde | proximo: Code certificar RED e mutante | onde: app/chamados/services/resolver.py:125

- Desempate pelo PK numérico, HE ao fim do dia e `ordem_pessoa` preservada (resolver.py:125,128).
- Teste com PKs 99999 e 100000 cobre tela, gaveta, próximo e HE (test_resolver.py:444). [nao verificado]
- Mutante: restaurar o desempate por `caso['chave']`. RED esperado na linha 449.
- Nenhuma outra ordenação pela chave textual encontrada (resolver.py:136,193,261).
- RED, mutante e suíte aguardam certificação do Code. [nao verificado] [nao verificado]

## 26/12 08:26 · sessao 4ad5ad01fa11 · - · - · origem=Ronald (tmux)

**Achado** — a apuração mensal não possui um corte global pela data da demissão. O fechamento normal limita a fatia pela vigência da escala, mas ainda recebe a janela inteira da competência, inclusive para batidas órfãs e faltas decididas. `app/ponto/services/fechamento.py:282`, `:875-892`, `:1007`, `:1050`, `:1182`.

- O desligamento encerra vínculos ativos e regenera células futuras elegíveis. A grade declara dias posteriores como `fora_vinculo`, enquanto o mensal pode preservar valores de fatos posteriores. `app/colaboradores/services/desligamento.py:230-232`, `app/colaboradores/services/vinculo.py:728-755`, `app/ponto/portas/celula.py:308-349`, `app/escala/services/leitor_celula.py:520-533`.
- Turnos que atravessam meia-noite pertencem ao dia de início da jornada, e sua saída posterior pode completar a jornada. `app/docs/LEIS.md:119`, `app/ponto/motor_calculo_v2.py:2845-2851`.
- O cálculo de DSR pertence à apuração, mas o TXT mensal não possui evento de importação de DSR. O Domínio calcula o reflexo. `app/ponto/services/fechamento.py:1382`, `app/folha/export.py:466-474`.
- A UI de rescisão lê o intervalo de `DiaPago` até o último dia encerrado. Essa soma exclui o ajuste mensal de DSR e banco. `app/folha/services/rescisao.py:103-108`, `app/relatorios/cartao_pela_celula.py:326-346`, `app/ponto/services/dia_pago.py:836-844`.
- O desligado não é retido por HE, inclusive na competência anterior em que H12 permite o mensal. Há teste específico para essa condição. `app/folha/export.py:1111-1154`, `app/folha/tests/test_he_retem_so_o_colab.py:339-351`.
- A sonda sem motor só pode contar HE pendente presente no retrato gravado, consultando a decisão vigente. A lavra em lote filtra os ativos, embora a relavra individual possa incluir desligados. Ausência de linha não comprova ausência de pendência. `app/ponto/services/he_pendente_lavrado.py:125-158`, `:287-319`, `app/ponto/services/gestao_he.py:69-106`.
- A sombra pode chamar `fechamento_lido` e `montar_linhas_export` com objetos destacados, sem persistência. Essas portas apuram a competência inteira, e o montador consulta as faltas da janela inteira. O recorte rescisório integral ainda precisa de contrato na autoridade existente. `app/ponto/services/fechamento.py:654-684`, `:753-758`, `:2277-2285`, `app/folha/export.py:804-859`.

Os resultados quantitativos de produção e a paridade por rescisão permanecem [nao verificado].

## 26/12 08:25 · sessao c914abaa0480 · - · - · origem=Ronald (tmux)

### Regras a emendar

- **CRON15-E-RESCISAO-0512-0050**, `app/docs/PROMPTS.md:3524`: “v1 SEM TXT, drawer entrega Preview PDF e resumo das horas ate a data com saldo de banco na data; TXT de rescisao REGISTRADO como obra propria apos layout do contador. PROIBIDO porta nova de export”. O aval x_1 dispensa a espera pelo layout e condiciona a nova porta à aprovação do contrato.
- **DINHEIRO 3**, `.claude/skills/dinheiro-e-exportacao/SKILL.md:46-50`: “O TXT E FOTOGRAFIA, nao pagamento: UM arquivo VIGENTE por empresa/competencia, gerar de novo SUBSTITUI”. A mesma regra mantém versões anteriores, invalidação pela porta própria, preservação de conteúdo/hash e importação/pagamento sob responsabilidade do Domínio. O TXT rescisório exige exceção expressa à unidade de armazenamento vigente.
- **H12**, `app/docs/PROMPTS.md:1860`: “demissao DEPOIS do fim da janela_competencia nao sai como rescisao_modulo_proprio”. Preservar.
- **Retenção**, `app/folha/export.py:1372-1374`: “colaborador desligado NAO retem a folha em NENHUM dia da competencia -- nem antes nem depois da saida. Dias sem batida antes da saida nao travam: aparecem como INFORMATIVO para o DP (rescisao), nunca como trava nem na lista do supervisor”.
- **MARCA-QUATRO**, `app/docs/PROMPTS.md:3561`: “verba e do Dominio, o Hasner entrega horas e fatos” e “v1 nao calcula avos de ferias, projecao do aviso nem reflexo de DSR/baixa do banco”.
- **POUSA-E-RESPONDE**, `app/docs/PROMPTS.md:3527`: “drawer le saldo_banco_horas GRAVADO do ultimo FechamentoMensal fechado”, rotulado pelo fim da competência. “PROIBIDO calcular saldo ate a data e juiz novo.”
- **L-002**, `app/docs/LEIS.md:60`: “TESTEMUNHA LE, NAO RECALCULA: tela, PDF, TXT, badge e contador leem a MESMA autoridade; leitor com funcao propria de derivacao = vermelho”.
- **GRADE-E-O66**, `app/docs/PROMPTS.md:3551`: “Desligado COM batida depois da demissao e cadastro errado, nao codigo”. Encaminhamento ao DP para readmissão, sem barrar batida ou alterar vínculo/demissão por código.
- **TRES-RESPOSTAS**, `app/docs/PROMPTS.md:3552`: “dia da propria demissao sem batida nao trava (pagamento do dia e da rescisao); dia antes da admissao nao tem contrato, nao e exigivel”.
- **L-097**, `app/docs/LEIS.md:117`: HE de ponta depende de autorização, recusa constitui decisão, feriado devido pelo ciclo paga diretamente. A emenda de 17/12 retém somente o colaborador com HE acima do limite sem decisão. A nova emissão rescisória necessita decisão sobre esperar a autorização ou emitir as rubricas decididas e informar a pendência ao DP.

### UI rescisória e fontes

- `app/folha/services/rescisao.py:12-16` determina início pelo corte cadastrado da empresa e fim pela demissão. `:19-70` implementa busca, paginação de 20, lista de datas registradas e histórico dos PDFs. `app/colaboradores/services/desligamento.py:104-112` distingue efetivado, agendado e data registrada.
- `app/folha/views_rescisao.py:27-57` abre a gaveta e a posição com escopo de colaboradores visíveis. `app/templates/folha/_rescisao_posicao.html:8-100` mostra posição, horas, saldo, espelho diário, faltas decididas, ausências, informativos, férias e aviso.
- `app/folha/services/rescisao.py:103-108` chama `_coletar_dados_espelho`. `app/relatorios/pdf_espelho.py:176-240` chama `espelho_do_colab(periodo_exato=True, lavratura_parcial=True)`. A autoridade do espelho utiliza apuração para a evidência diária (`app/ponto/services/espelho.py:1304-1313`), mas o resumo passa por `folha_manda` (`:1373-1379`).
- `app/relatorios/cartao_pela_celula.py:326-380` lê `soma_do_periodo` para recorte parcial. Para competência completa, lê `fechamento_lido`, com fallback para lavratura. `app/ponto/services/dia_pago.py:836-865` soma exclusivamente linhas diárias no intervalo e exclui o ajuste mensal de DSR/banco, indivisível por dia.
- `app/folha/services/rescisao.py:73-88` lê saldo do último fechamento aprovado/exportado, ordenado por ano/mês, e rotula pelo fim da competência. A consulta não limita o saldo pela data de demissão.
- `app/folha/views_rescisao.py:90-102` emite Preview PDF mediante POST, recusando período terminado hoje ou no futuro (`app/relatorios/services.py:15-48`). `app/relatorios/services.py:101-115` registra PDF, período, origem e usuário, sem hash. `app/relatorios/models.py:31-63` guarda autor, data, conteúdo e filtros.
- Há risco demonstrável de fontes diferentes. `app/folha/tests/test_rescisao.py:667-705` testa 7,25 h trabalhadas e 1,50 h HE no drawer e no PDF rescisório, exclui valores posteriores e banco mensal, enquanto o PDF avulso do mesmo recorte resulta em 0 h. Divergência real em produção entre futuro TXT e UI [nao verificado]. O contrato precisa estabelecer fonte comum e verificar a paridade antes de construir.
- A ausência de fechamento e lavratura pode deixar valores de motor sob o rótulo “sem apuracao ainda”. A ausência de lavratura com fechamento limpa as rubricas e usa rótulo “sem lavratura”, conforme `app/relatorios/cartao_pela_celula.py:326-380`.

### HE e limitação relevante à sonda

`app/folha/tests/test_he_retem_so_o_colab.py:339-351` prova com foto de 27 minutos de HE anterior ao desligamento que o desligado cuja demissão é posterior à competência entra no mensal e aquele cuja demissão cai na janela segue `rescisao_modulo_proprio`. `app/folha/export.py:1111-1149` exclui explicitamente desligados da retenção por HE.

A leitura sem motor pode consultar `he_pendente_lavrado.ler` (`app/ponto/services/he_pendente_lavrado.py:313-319`), cruzando a decisão viva por `estado_por_dia` (`app/ponto/services/gestao_he.py:69-107`). A foto completa é apurada somente para ativos (`he_pendente_lavrado.py:155-159`). Uma linha individual pode sobreviver ou ser atualizada pela relavra (`:287-311`). Ausência do desligado na foto não significa ausência de HE. A sonda deve contar separadamente pendências comprovadas e pessoas sem foto disponível. A medida completa fica para a sombra, mediante `dias_na_janela` (`:76-89`), que utiliza o espelho existente e o motor.

## 26/12 08:25 · sessao 5319d3fa8c5f · - · - · origem=Ronald (tmux)

Itens 2, 4, 5, 6 e 7 conferidos e enviados ao agente principal, com trechos e referências.

Achados críticos:

- A entrega mensal é da empresa/competência e pode ser parcial. A presença da pessoa exige conferir o conteúdo do arquivo. `app/folha/export.py:670-708,1119-1128`.
- A montagem aceita fechamentos em memória, mas as faltas continuam consultadas pela competência inteira. `app/folha/export.py:804-859`.
- O layout comporta código da empresa por registro 10. O validador aceita empresas diferentes, enquanto os leitores de diff agregam apenas matrícula e rubrica. `app/folha/export.py:34-45,266-320`.
- Misturar rescisão no `ExportacaoDominio` atual pode substituir o mensal vigente, afetando os juízes de entrega, pagamento e fechamento da célula. `app/folha/models.py:105-259`, `app/folha/export.py:670-742`, `app/folha/services/competencia_paga.py:23-65`.
- A readmissão limpa a data de demissão da mesma pessoa. Existe registro histórico do episódio efetivo, que constitui candidato a lastro da chave de emissão. `app/colaboradores/services/desligamento.py:260-266,315-341`.

Aceitação pelo Domínio e dados efetivos de produção [nao verificado].

## 26/12 08:21 · sessao 42afbb6f2640 · FOLHA-GESTAO-ETAPA-2 · leitura · origem=Code

RESUMO: achado | proximo: decisao do Ronald sobre os dois atalhos | onde: app/ponto/urls.py:32-36

## 1. A contagem procurou nas rotas certas?

**Sim.** As duas rotas são:

- `/ponto/fechamento/recalcular/` — `app/config/urls.py:29`, `app/ponto/urls.py:32`.
- `/ponto/fechamento/reavaliar-vazios/` — `app/config/urls.py:29`, `app/ponto/urls.py:36`.

Há outras formas de executar operações relacionadas.

| Porta | O que faz | Fonte |
|---|---|---|
| Recalcular no painel lateral | Link para a mesma rota, por GET. A view exige POST e redireciona o GET. | `app/templates/ponto/partials/painel_fechamento.html:116`, `app/ponto/views.py:1256` |
| Reabrir colaborador | Retira a aprovação individual e registra `reabrir_fech_colab`. | `app/ponto/views.py:1475-1484` |
| Reabrir período | Reabre os fechamentos aprovados da competência. | `app/ponto/services/fechamento.py:1816-1835` |
| Comando `recalcular_fechamento` | Recalcula por competência, empresa ou colaboradores selecionados, com `--apply`. | `app/ponto/management/commands/recalcular_fechamento.py:111-131` |
| Gerar TXT | Executa a apuração em memória antes de montar o arquivo. | `app/folha/views.py:204-212` |

### Quem recalcula automaticamente

- Batidas, alterações de células, decisões de HE, folgas e respostas validadas. `app/ponto/registro_batida.py:274-284`, `app/ponto/portas/celula.py:1621-1634`, `app/ponto/portas/he.py:249-250`, `app/chamados/services/validacao.py:637-638,864-865`.
- O cron `gerar_celulas`, às 05:50, recalcula os colaboradores tocados. `app/config/crons.py:467`, `app/ponto/portas/celula.py:1715-1716`.
- A fila `EventoCelula` também executa recálculos decorrentes de regeneração, com consumidor a cada minuto. `app/config/crons.py:429`, `app/chamados/reconciliador.py:1744-1770`.

**Desde quando:** o aval de 27/09/2026 estabeleceu o recálculo por evento. O relato de 28/09 registra sua entrada em funcionamento. `app/ponto/services/fechamento.py:2295-2305`, `app/docs/RELATO-ARQUIVO.md:4801-4817`.

O botão continua oferecendo recálculo integral sob demanda. O caminho automático admite falhas e vetos de competências guardadas. `app/ponto/services/fechamento.py:2408-2425,1599-1627`. A atualização efetiva de todos os números em produção hoje permanece [nao verificado].

## 2. Contagem e limites das fontes

| Fonte | Recalcular | Reavaliar vazios |
|---|---:|---:|
| Acesso, 19 a 26/12/2026, até 08:18 | 0 chamadas | 0 chamadas |
| Auditoria, últimos 30 dias até 26/12 | Sem ação própria | 0 registros |
| Auditoria, 21/04 a 26/12/2026 | Sem ação própria | 1 registro, em 31/07 às 21:28, P1 |

Números dos anexos x_2 e x_3 fornecidos. Conferência direta dos registros de produção [nao verificado].

**Registro de acesso**

- Guarda sete dias rotacionados, mais o arquivo corrente. `app/core/management/commands/rotacionar_access_log.py:31-32,63-78`.
- Registra método, rota e resposta HTTP, incluindo chamadas recusadas que chegaram ao Gunicorn. O status HTTP sozinho não comprova que houve recálculo ou reabertura. `app/gunicorn.conf.py:48-49`, `app/gunicorn.core.conf.py:40-41`, `app/ponto/views.py:1420-1448`.
- Escapam os cliques cancelados antes do envio, os comandos e os recálculos internos. `app/templates/ponto/fechamento.html:91-109`, `app/config/crons.py:1239-1249`.
- A janela pega o corte padrão da competência, dia 20/12, mas termina na manhã do dia 26. O corte efetivo de cada empresa e a cobertura da semana real de processamento da folha estão [nao verificado]. `app/ponto/janelas.py:25-33,52-69`.
- O extrato informa três linhas fora do formato e somente uma abertura bem-sucedida da tela antiga. Anexo x_2 [nao verificado].

**Auditoria**

- Reavaliar vazios registra uma linha por lote com resultado. Uma tentativa recusada ou sem aprovados vazios retorna antes do registro. `app/ponto/views.py:1419-1456`.
- Uma falha na própria gravação da auditoria também pode deixar a operação sem registro. `app/core/auditoria.py:16-25`, `app/core/observ.py:94-110`.
- Recalcular chama diretamente o serviço e retorna o resultado, sem ação própria de auditoria. `app/ponto/views.py:1254-1281`.

### Outros rastros do Recalcular

| Rastro | O que permite contar |
|---|---|
| `ponto.log` | Recálculos por evento, falhas, avisos de exportadas e vetos. Cobertura parcial do serviço. `app/config/settings/saas.py:160-181`, `app/ponto/services/fechamento.py:769-775,2415-2425` |
| `FechamentoMensal.derivado_em` | Última apuração de cada pessoa e competência. O carimbo é sobrescrito a cada derivação. `app/ponto/models.py:459-469`, `app/ponto/services/fechamento.py:1452` |
| `DiaPago.evento_origem` | Registros lavrados pelo serviço comum. O rótulo abrange os diferentes chamadores. `app/ponto/models.py:381-385`, `app/ponto/services/fechamento.py:1506` |
| `EventoCelula` | Pedidos de recálculo da regeneração e respectivas baixas, inclusive vetos definitivos. Eventos processados têm retenção de sete dias. `app/escala/models.py:2022-2028`, `app/chamados/reconciliador.py:1543,1740,1764-1766` |
| `/app/logs/recalculo/` | Arquivos de antes/depois das execuções do comando. `app/ponto/management/commands/recalcular_fechamento.py:233-243` |

Nenhum desses rastros permite reconstruir com precisão o total histórico de cliques no botão. Seus números em produção estão [nao verificado].

## 3. Ações parecidas na auditoria

| Ação | Registros em 30 dias (x_3) | Origem no código |
|---|---:|---|
| `recalculo_barrado_guarda` | 82 | Veto do serviço compartilhado pelo botão, eventos, comandos e regenerações. Também pode vir de `DiaPago`. `app/ponto/services/fechamento.py:30-36,1599-1627`, `app/ponto/services/dia_pago.py:522-533` |
| `fechamento_recusado` | 1.514 | Recusas de encerramento de chamados, como dia ainda furado, pergunta viva ou conversa pendente. `app/chamados/models.py:449-484,760-783,858-865` |
| `fechamento_por_dedup` | 16 | Encerramento de chamado duplicado quando outra cobrança do mesmo dia permanece viva. `app/chamados/models.py:747-750,841-854` |

As três contagens são as fornecidas no x_3. A origem individual das 82 recusas de recálculo e sua distribuição por chamador estão [nao verificado].

## 4. Texto para o Ronald

De 19 a 26/12, até 08:18, tivemos zero chamadas aos dois botões no registro de acesso. (x_2, [nao verificado])  
Esse registro guarda sete dias mais o dia corrente e deixa de fora os recálculos automáticos. (`app/core/management/commands/rotacionar_access_log.py:31-32`, `app/config/crons.py:1239-1249`)  
Na auditoria, Reavaliar teve zero registros em 30 dias e um desde 21/04, em 31/07. (x_3, [nao verificado])  
A auditoria deixa de fora tentativas sem resultado e Recalcular não tem registro próprio. (`app/ponto/views.py:1280-1281,1445-1456`)  
Desde 28/09, o recálculo também acontece automaticamente conforme os fatos mudam. (`app/docs/RELATO-ARQUIVO.md:4816-4817`)  
O uso em outras semanas e a cobertura do fechamento efetivo de todas as empresas estão [nao verificado].  
**Você quer trazer os dois atalhos para a Folha nova, trazer apenas um ou manter ambos na tela antiga?**

## 26/12 08:20 · sessao 334e7fe84d5b · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

[resposta retida: senha_atribuida -- nao se publica credencial nem caminho de segredo]

## 26/12 08:17 · sessao 8e9bd17b4b87 · FOLHA-GESTAO-ETAPA-2 · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 10 | proximo: registrar o aval e preparar o dossie na vez | onde: app/docs/BACKLOG.md:3053

## DIVERGENCIA

**Nenhuma confirmada.** O aval preserva as autoridades existentes, mantém o rito de mão única e condiciona a construção da parte B a uma aprovação posterior. Os limites são compatíveis com `CLAUDE.md:14`, `CLAUDE.md:32` e `CLAUDE.md:163-178`.

## OBSERVACAO

### 1. A1 — Cada pessoa conta uma vez

O pedido é possível com a classificação atual.

- Cada linha tem um único tipo principal. A tabela `MOTIVOS_DA_GESTAO` distribui os tipos entre seis motivos exclusivos. `app/folha/retrato_folha.py:542-549`, `app/folha/retrato_folha.py:1034-1044`.
- O número da pílula sai de `recortar`. A própria ajuda explica que uma pessoa com vários motivos conta pelo de maior precedência no retrato. `app/folha/retrato_folha.py:1042-1044`, `app/folha/retrato_folha.py:1077-1082`.
- Já existe teste que exige a soma dos motivos igual a Falta resolver e o número de pessoas igual ao da pílula clicada. `app/folha/tests/test_gestao_folha.py:125-144`.

A paginação deve preservar essa unidade. A quantidade total corresponde ao motivo inteiro, conforme a L1. `app/docs/LEIS-UI.md:12-15`.

### 2. A1 — Fonte gravada e carregamento

O retrato guarda motivo, datas, dias, fio do responsável, tipo e saldo. Os detalhes diários também são lidos do retrato. `app/folha/retrato_folha.py:103-123`, `app/folha/retrato_folha.py:1439-1460`.

Há duas particularidades da leitura atual:

- O responsável **Hoje** depende da comparação das datas gravadas com o dia recebido pela view. `app/folha/retrato_folha.py:511-540`.
- Com período selecionado, o leitor conta as datas gravadas dentro da janela e ajusta o saldo pelo derivador existente. `app/folha/retrato_folha.py:1516-1565`.

Essas duas operações devem ser preservadas.

Hoje a view carrega todos os retratos do recorte e projeta todas as pessoas visíveis. A1 precisa adiar a projeção das linhas e dos detalhes para a abertura paginada do motivo. `app/folha/views_retrato.py:200-237`, `app/folha/views_gestao.py:55-71`.

O PDF deve continuar lendo o recorte completo pela mesma autoridade, independentemente da página aberta. `app/folha/views_retrato.py:418-429`, `app/docs/LEIS-UI.md:12-15`.

### 3. A2 — Escala, Raio-X e Saldo

Os três já têm fontes utilizáveis.

- **Escala:** `_cadastro` fornece `_escala`, que a tela do retrato já apresenta. `app/folha/views_retrato.py:106-122`, `app/folha/views_retrato.py:330`.
- **Raio-X:** a porta adequada é `folha:retrato_raiox`, que lê `_recorte_da_barra`, agrupa por tipo e usa a mesma gaveta. Existe também o Raio-X da exportação, com finalidade diferente. `app/folha/urls.py:30-39`, `app/folha/views_retrato.py:517-565`.
- **Saldo:** existem as faixas 1 dia, 2 a 5, 6 ou mais e Cadastro. A última é necessária para incluir pessoas cujo motivo não tem forma de dia. `app/folha/retrato_folha.py:312-313`, `app/docs/CORTES.md:574`.

O corte O256-RAIO-X-DO-RETRATO e o corte do Saldo continuam atendidos mediante reutilização. `app/docs/CORTES.md:574`, `app/docs/CORTES.md:583`.

### 4. A2 — Horas gravadas e limite de `ponto/`

O `FechamentoMensal` possui os campos pedidos:

| Dado | Fonte |
|---|---|
| Horas trabalhadas | `app/ponto/models.py:417` |
| Horas noturnas | `app/ponto/models.py:418` |
| Horas extras e suas rubricas | `app/ponto/models.py:419-424` |
| Semanas de DSR e horas de reflexo | `app/ponto/models.py:470-472` |

A leitura por pessoa pode acontecer em `folha/` ao abrir a linha. A ausência de fechamento deve ser distinguida de horas gravadas iguais a zero. `app/ponto/models.py:403-424`, `CLAUDE.md:14-16`.

**A parte A altera código Python em `folha/`, além dos templates.** A paginação, o contexto dos quadros, o PDF e o retorno da exportação passam pelas views desse aplicativo. `app/folha/views_gestao.py:55-71`, `app/folha/views_retrato.py:375-505`, `app/folha/views.py:128-319`.

Nenhum dos pedidos identificados exige alterar `ponto/`. O menu Fechamento já aponta para o retrato em `folha/`, com acesso à tela anterior por atalho. `app/templates/base.html:153`, `app/templates/folha/_retrato_barra.html:93`.

### 5. A2 — Gerar TXT na gaveta

É possível reutilizar as portas atuais.

| Operação | Porta existente |
|---|---|
| Prévia de elegíveis e retidos | `app/folha/views.py:340-474` |
| Estado da porta | `app/folha/views.py:322-336` |
| Geração por POST | `app/folha/views.py:128-319` |
| Montagem das linhas | `app/folha/export.py:804-859` |

O atalho atual exige empresa selecionada e `editar_folha`. A tela Folha exige também `ver_folha` e `ver_saude_sistema`. Essas permissões devem ser preservadas na gaveta. `app/folha/views_gestao.py:21-24`, `app/folha/views_gestao.py:40-49`.

**Retorno atual:**

- **Gerado:** resposta de download com `Content-Disposition: attachment`, registro da exportação, auditoria e cookies de aviso. `app/folha/views.py:286-319`.
- **Recusado:** normalmente retorna à página Exportar, com empresa e competência. `app/folha/views.py:141-154`.
- **Recusa especial por HE:** devolve uma página HTML com os casos e o link de volta à exportação. `app/folha/views.py:263-275`.
- O envelope comum trata redirecionamento HTTP e HTMX. `app/core/respostas.py:173-193`.

A construção precisa contemplar também a recusa especial por HE para cumprir o retorno à Folha.

### 6. A2 — As três afirmações sobre o código

| Afirmação do aval | Conferência |
|---|---|
| Gerar TXT aprova quem entra sem turno aberto | **Confere com ressalva.** Também permanece a trava `sem_ancora_12x36`. `conta_vazia` não impede o carimbo. A aprovação alcança fechamentos gravados em aberto. `app/folha/export.py:875`, `app/folha/export.py:949-955`, `app/folha/views.py:213-247`. |
| Os botões de fechar e reabrir estão escondidos | **Confere.** O bloco começa com `display:none` e contém ambos os formulários. `app/templates/ponto/fechamento.html:167`, `app/templates/ponto/fechamento.html:222-249`. |
| A rescisão sai antes de o código Domínio ser olhado | **Confere.** A exclusão por rescisão precede as verificações de código ausente e inválido. `app/folha/export.py:985-1001`. |

O corte LEITURA-LITERAL-DO-CARIMBO, de 12/10, confirma que turno aberto continua impedindo a aprovação. `app/docs/CORTES.md:575`.

### 7. A2 — Recalcular, Reavaliar vazios e Quem cobrar

- **Recalcular:** a view chama o serviço real sem registrar uma ação própria na auditoria. `app/ponto/views.py:1254-1281`.
- **Reavaliar vazios:** só registra a ação de auditoria quando encontra fechamentos aprovados vazios e os reabre. Uma tentativa sem resultado retorna antes desse registro. `app/ponto/views.py:1440-1456`.
- **Access log:** a retenção configurada é de sete dias. A contagem deve distinguir chamadas HTTP de reaberturas efetivamente realizadas. `app/core/management/commands/rotacionar_access_log.py:31-32`, `app/ponto/views.py:1445-1456`.
- **Quem cobrar:** o corte CENTRAL-DE-ACAO-MAPA-DA-TROCA manda levar as ações de cobrança para a Resolver. A tela anterior ainda contém o atalho para a auditoria de espelhos, que pode permanecer conforme o aval. `app/docs/CORTES.md:2015`, `app/templates/ponto/fechamento.html:90`.

A retirada definitiva dos controles do Fechamento pode aguardar a etapa 3, conforme a separação de etapas registrada em `app/docs/BACKLOG.md:3053`.

### 8. Parte B — Emendas necessárias no contrato

A dispensa expressa da ENTRADA-DE-OBRA item (2) vale para B. Os demais itens continuam aplicáveis. `CLAUDE.md:259-281`.

| Regra viva | O que o contrato precisa estabelecer |
|---|---|
| CRON15-E-RESCISAO-0512-0050: “v1 SEM TXT” e “PROIBIDO porta nova de export”. `app/docs/PROMPTS.md:3524` | A exigência de confirmação do layout pelo contador fica dispensada. A autorização da nova porta depende da aprovação do contrato. |
| DINHEIRO item 3: “UM arquivo VIGENTE por empresa/competencia, gerar de novo SUBSTITUI”. `.claude/skills/dinheiro-e-exportacao/SKILL.md:46-50` | Delimitar a exceção para arquivos de rescisão, inclusive de várias empresas, com armazenamento, trilha e controle de duplicidade próprios. |
| Nota de 31/07: “desligado com demissao na janela NAO trafega no TXT mensal” e “Emitir aqui DUPLICA o acerto”. `app/folha/export.py:975-980` | Autorizar expressamente o arquivo destinado ao módulo de rescisão. Preservar a exclusão do mensal. |
| H12: “Demissao DEPOIS do fim da janela nao e rescisao DESTA competencia”. `app/folha/export.py:54-60`, `app/docs/PROMPTS.md:1860` | Preservar H12. Definir como tratar competências anteriores ainda não pagas sem duplicar eventos que já integraram o mensal. |
| LEI-DESLIGADO-NAO-TRAVA: “desligado nao retem a folha em nenhum dia; dias sem batida = INFORMATIVO ao DP”. `app/docs/BACKLOG.md:747` | Definir se HE pendente impede o novo arquivo de rescisão. A regra vigente resolve a retenção da folha e os dias sem decisão, mas não explicita essa condição para a nova emissão. |
| MARCA-QUATRO-RESCISAO: “v1 nao calcula avos de ferias, projecao do aviso nem reflexo de DSR/baixa do banco”. `app/docs/PROMPTS.md:3561` | Preservar a entrega de horas e fatos ao Domínio. Qualquer cálculo rescisório adicional exige emenda expressa. |
| POUSA-E-RESPONDE, item (3): “PROIBIDO calcular saldo ate a data e juiz novo”. `app/docs/PROMPTS.md:3527` | Caso o novo TXT pretenda levar saldo bancário calculado na data do desligamento, será necessária outra emenda. |

Há base técnica para a montagem: o layout contém código da pessoa, competência, rubrica, valor e código da empresa. O montador mensal, porém, recebe uma empresa por chamada e resolve suas rubricas e integração. `app/folha/export.py:23-45`, `app/folha/export.py:826-859`.

O validador atual confere a estrutura das linhas e os blocos de faltas. A prevenção de dupla emissão exige contrato próprio. `app/folha/export.py:266-309`.

### 9. QUEM E COMO, TETO, Proibido e Pronto

O rito normal do Codex, RED, verificador, suite inteira, mutantes e opus final corresponde à mão única. O corte CODEX-VOLTOU encerrou as dispensas anteriores para voltas novas. `CLAUDE.md:163-178`, `app/docs/CORTES.md:2059`.

Antes da construção:

- Continua devido o dossiê técnico de mão única, com censo, contrato de entrada, matriz RED e arquivos em comum. `.claude/skills/fila-e-dossie/SKILL.md:32-35`.
- A dispensa do LACO no teto está expressa no próprio aval. As obrigações de suite e B3 continuam vigentes. `CLAUDE.md:230-235`, `.claude/skills/paradas-e-avais/SKILL.md:20-31`.
- O carregamento lento deve usar o feedback obrigatório da casa. `app/docs/LEIS-UI.md:56-66`.
- O smoke humano posterior é compatível com alterações locais de templates e views. Caso a implementação toque `static/js/`, service worker ou template base, a regra de smoke humano nas duas cascas passa a ser portão. `.claude/skills/front-ui/SKILL.md:15-17`.
- O ajuste de 500 px também integra o aceite, além das larguras 1920 e 1366. `app/docs/BACKLOG.md:3054`.

### 10. ORDEM

O marcador vigente da cópia é ORDEM-VIVA-1912-1012. As precedências estruturais continuam valendo. `app/docs/BACKLOG.md:8-10`, `app/docs/BACKLOG.md:2042`.

Pelos anexos x_1, x_4 e x_5, a precedência adicional da Folha fica:

1. PERGUNTA-CHEGOU-E-VIU.
2. CENTRAL-DE-ACAO-GAVETA.
3. CENTRAL-DE-ACAO-LISTA.
4. Fatia 1 da velocidade.
5. Fatia 1 do Haiku.
6. FOLHA-GESTAO-ETAPA-2.

Os registros anteriores confirmam as dependências da Lista e do Haiku. `app/docs/CORTES.md:2089`, `app/docs/BACKLOG.md:3049`, `app/docs/BACKLOG.md:3059`.

Uma predecessora encerrada sem pouso deixa de segurar a etapa pela exceção expressa do aval. Isso não altera as dependências efetivas de código nem a prioridade estrutural. A leitura antecipada cabe em vaga ociosa. `.claude/skills/fila-e-dossie/SKILL.md:16-29`, `.claude/skills/fila-e-dossie/SKILL.md:35`.

## NAO VERIFICADO

- Registro literal do aval FOLHA-GESTAO-ETAPA-2-2612-0815 e do QUATRO-RESPOSTAS-2612-0620 na cópia. Foram considerados os anexos fornecidos. [nao verificado]
- Os 581 colaboradores, impacto em produção e tempos de abertura atuais e futuros. [nao verificado]
- Quantidade de usos de Recalcular e Reavaliar vazios, cobertura efetiva de 30 dias da auditoria e quantidade de desligados sem código Domínio válido. [nao verificado]
- Se a lavratura mensal de todos os desligados termina exatamente na demissão. O fechamento recebe a janela da competência, enquanto a posição de rescisão já utiliza o período até a demissão. `app/ponto/services/fechamento.py:875-892`, `app/folha/services/rescisao.py:103-108`. A paridade dos valores depende da medida solicitada em B. [nao verificado]
- Aceitação pelo Domínio de arquivos de rescisão envolvendo múltiplas empresas e o estado atual dos pousos das predecessoras. [nao verificado]

_7101 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
