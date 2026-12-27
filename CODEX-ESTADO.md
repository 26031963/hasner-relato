# CODEX-ESTADO

> Ultima resposta processada: **27/12/2026 08:40** · publicado em **27/12/2026 08:44** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 27/12 08:40 · sessao 4f336a188ba1 · CENTRAL-DE-ACAO-LISTA · construtor · origem=Code

RESUMO: verde | proximo: Code executar REDs, mutantes e suite | onde: app/templates/chamados/partials/_js_resolver.html:121

### Decisões

- **D-1:** import de `_tem_hora` adiado para `relogio`. `app/chamados/services/resolver.py:280`
- **D-2:** Voltar e Avançar aposentam a busca pendente pela geração existente e liberam seu indicador. `app/templates/chamados/partials/_js_resolver.html:121`
- **D-3:** falha pelo histórico restaura a entrada atual, incluindo o estado do período automático. `app/templates/chamados/partials/_js_resolver.html:193`
- **D-4:** controle **Tentar de novo** repete o pedido que falhou, preservando o tratamento do período. `app/templates/chamados/partials/_js_resolver.html:189`
- **D-5:** gaveta compartilha `dias_batidas` entre `da_pessoa` e o enriquecimento. `app/chamados/views_resolver.py:316`
- **D-6:** três novos testes e o selo A16 existente cobrem as decisões. `app/core/tests/test_smoke_resolver_espera.py:117`, `app/core/tests/test_smoke_resolver_lista.py:229`, `app/chamados/tests/test_resolver_lista_autoridades.py:134`, `app/core/tests/test_contract_direcao_a16.py:112`

### Defeitos a plantar

| Decisão e sítio | Trecho atual | Mutante | RED esperado [nao verificado] |
|---|---|---|---|
| D-1 — `resolver.py:280` | `from ponto.propositor import _tem_hora` dentro de `relogio` | Mover o mesmo import para o topo do módulo. | `assertEqual(fora, {})` do A16, `test_contract_direcao_a16.py:116`. |
| D-2 — `_js_resolver.html:225` | Listener chama `atualizarListaCompleta` diretamente. | Inserir antes da chamada `if (navegando) { history.replaceState(null, '', enderecoPublicado); return; }` | Prazo de `retida` ao primeiro Voltar, `test_smoke_resolver_espera.py:137`. |
| D-3 — `_js_resolver.html:193` | `history.replaceState({periodoAbertura: Boolean(tela.querySelector('[data-periodo-abertura]:not([hidden])'))}, '', enderecoPublicado);` | `history.replaceState(null, '', enderecoPublicado);` | Falha restaura a entrada atual e seu período automático, `test_smoke_resolver_espera.py:160`. |
| D-4 — `_js_resolver.html:190` | `tentar.href = destino;` | `tentar.href = tela.dataset.urlAtual;` | Pedido perdido disponível, `test_smoke_resolver_lista.py:261`. |
| D-4, período — `_js_resolver.html:191` | `tentar.dataset.manterPeriodo = String(manterPeriodo);` | `tentar.dataset.manterPeriodo = 'true';` | Repetição preserva a escolha explícita do período, `test_smoke_resolver_lista.py:279`. |
| D-5 — `resolver.py:235` | `dias = _com_dia(casos, dias_batidas=dias_batidas)` | `dias = _com_dia(casos)` | `ler.assert_called_once()`, `test_resolver_lista_autoridades.py:145`. |
| D-6, resposta aposentada — `_js_resolver.html:123` | `const vigente = () => geracao === geracaoBusca;` | `const vigente = () => true;` | Erro antigo não libera a busca nova, `test_smoke_resolver_espera.py:144`. |

### Contagem e conferência

- Produção: **23 inserções, 16 exclusões, 39 linhas de diff**.
- Testes: **120 inserções, zero exclusões**. [nao verificado]
- Sete arquivos autorizados alterados, HEAD na base informada. `git diff --numstat` e `git rev-parse HEAD`.
- Sintaxe Python conferida por AST. `git diff --check` sem apontamentos.
- Execução dos smokes, REDs, mutantes, sintaxe JavaScript e suite [nao verificado]. Certificação pendente pelo Code e pelo opus. [nao verificado]

LEI-AKITA: origem=app/templates/chamados/partials/_js_resolver.html:121 e app/chamados/views_resolver.py:316, testemunha=app/chamados/services/resolver_caso.py:360, RED=app/core/tests/test_smoke_resolver_espera.py:117 e app/core/tests/test_smoke_resolver_lista.py:229 e app/chamados/tests/test_resolver_lista_autoridades.py:134, quem-mais-le=app/chamados/services/resolver.py:228 e app/chamados/views_resolver.py:269, juizes novos=0, padrao=Single Source of Truth.

## 27/12 08:39 · sessao 5a47f46f199c · CENTRAL-DE-ACAO-LISTA-F2 · verificador · origem=Code

RESUMO: bloqueia 1 | fila 3 | commit 94996072c5442109abed0775fb27638a172fdc62 | proximo: corrigir recorte parcial e devolver ao verificador | onde: app/chamados/services/lista_resolver_lavrada.py:236

## BLOQUEIOS

**B1 — Reconstrução parcial apaga chamado que continua vivo em outra empresa.**

- Reproduzir: publicar um Pedido da empresa A com `reconstruir_lista_resolver --apply`. Transferir o colaborador para um posto da empresa B pela porta real de transferência. Executar `reconstruir_lista_resolver --empresa A --apply`. `app/colaboradores/views.py:1614-1653`, `app/chamados/services/resolver.py:56-61`.
- A linha anteriormente gravada entra entre os existentes de A. A fonte viva encontra o chamado em B, mas o filtro o descarta. A persistência apaga sua linha, embora o chamado continue acionável. O controle integral permanece completo. `app/chamados/services/lista_resolver_lavrada.py:236-255,185-206`.
- Bloqueia por perda silenciosa de caso e descumprimento da substituição parcial. `CLAUDE.md:166-170`.
- RED necessário: ampliar `test_recortes_preservam_outros_casos_e_controle` com transferência entre empresas, exigindo a conservação do chamado vivo. O teste atual trabalha com empresas e competências estáveis. `app/chamados/tests/test_reconstruir_lista_resolver.py:312-329`.

## FILA

- **F2 — Cobertura da igualdade.** Retirar a gravação de posto e praça pode deixar o comparador verde, pois ambas as leituras passam pela mesma conversão e os campos aceitam nulos. `app/chamados/services/lista_resolver_lavrada.py:94-95,155-159`, `app/chamados/models.py:5632-5633`.
- **F3 — Trava de sessão.** Conferir conexão reaproveitada, falha durante aquisição/liberação e eventual pool transacional. O retorno do desbloqueio é ignorado. `app/chamados/services/lista_resolver_lavrada.py:28-38`.
- **F4 — Identidade na interface.** A chave persistida distingue os recortes de HE, mas a fotografia da tela e a gaveta ainda usam somente a data da HE. `app/chamados/services/resolver.py:80-82`, `app/chamados/views_resolver.py:280-286,321-322`.

## RESPOSTAS

**1. Pedido.** B1, itens 1–10 e 12–14, implementados em código. Item 11 implementado parcialmente quanto à substituição por alcance. `app/chamados/models.py:5625-5815`, `app/chamados/services/resolver.py:122-168,199-229`, `app/chamados/services/resolver_caso.py:152-180,428-447`, `app/chamados/services/lista_resolver_lavrada.py:28-110`.

B2, itens 1–8 e 10, implementados em código. Item 9 parcial pelo B1 acima. Os produtores, retenção, relógio e leitura da tabela ficaram para F3/F4. `app/chamados/services/lista_resolver_lavrada.py:128-260`, `app/chamados/models.py:5695-5701`, `app/config/crons.py:843-848`.

**2. Tela de hoje.** Mesma partição, universo, filtros cadastrais antes do dia, filtro temporal antes de K10. Os pagos conservam identidade internamente e continuam reduzidos ao mesmo contador na tela. HE continua acrescentada depois dos chamados. `app/chamados/services/resolver.py:42-82,122-168`.

Ordenação, agrupamento, pílulas e paginação conservam as operações anteriores. Resposta e frase ganham referências internas, preservando os textos e as consultas existentes. Não há enriquecimento antecipado de toda a lista na GET. `app/chamados/services/resolver.py:171-229`, `app/chamados/services/resolver_caso.py:152-180`, `app/chamados/views_resolver.py:251-270`.

Gaveta continua pela leitura individual. Central e PDF não aparecem entre os leitores alterados pelo diff fornecido. Igualdade efetivamente renderizada [nao verificado]. `app/chamados/services/resolver.py:251-274`, `app/chamados/views_resolver.py:317-349`.

**3. Escritor único.** A porta `lavrar_lista_resolver` concentra inserção, atualização, retirada e controle. O comando a chama diretamente. As duas entidades estão cadastradas na família e na porta, com campos ativos e dormentes no selo de estado. `app/chamados/services/lista_resolver_lavrada.py:175-209`, `app/chamados/management/commands/reconstruir_lista_resolver.py:25`, `app/core/portas.py:73,249-250`, `app/core/tests/test_contract_escritores_estado.py:15-35`.

**4. Fotografia.** Trava antes da transação, `REPEATABLE READ`, invalidação do cache na entrada e saída, comparação e publicação no mesmo atomic. Ato confirmado após a fotografia espera reconstrução seguinte. F3 deverá garantir esse frescor. `app/chamados/services/lista_resolver_lavrada.py:226-260`.

Rollback e liberação por `finally` estão implementados. Queda do processo libera a sessão PostgreSQL quando ela termina. Pool transacional ou troca de conexão pode invalidar a garantia da trava de sessão. Configuração efetiva [nao verificado]. `app/chamados/services/lista_resolver_lavrada.py:28-38`, `app/config/settings/saas.py:83-93`.

**5. Identidade.** Chamado conserva PK mesmo mudando empresa ou competência. HE distingue empresa, ano, mês, pessoa e dia. Dois retratos da mesma pessoa e dia em empresas distintas produzem chaves distintas. `app/chamados/services/lista_resolver_lavrada.py:114-117`, `app/chamados/models.py:5656-5659`.

Uma HE reapurada em outro recorte pode mudar de chave. Colisão da chave completa nos dados reais [nao verificado]. `app/ponto/services/he_pendente_lavrado.py:287-311`, `app/chamados/services/resolver.py:64-82`.

**6. Igualdade dos campos.** Pessoa, empresa, posto, praça, chamado e abertura vêm da montagem viva. Verbo vem da partição, lado da conversão existente, motivo do catálogo, dia do fato do juiz e dia apresentado da regra do Pedido. `app/chamados/services/resolver.py:42-92,128-152`, `app/chamados/services/lista_resolver_lavrada.py:91-110`.

Competência vem de C14 ou do recorte HE, folha paga de K10, minutos do retrato, resposta da composta com desempate por PK, pergunta exibida e frase do enriquecedor. Versão e carimbo são próprios da projeção. `app/chamados/juizes.py:2771-2830`, `app/chamados/services/resolver.py:199-229`, `app/chamados/services/resolver_caso.py:428-447`.

Todas as colunas visuais possuem fonte identificada para F4. Supervisor, nomes, espera, resposta livre e Chegou e viu exigem leitura complementar. A medição HE sem casos também exige sua autoridade independente. `app/chamados/services/resolver.py:231-249`, `app/chamados/services/pergunta_no_aparelho.py:59-78`, `app/chamados/views_resolver.py:140-171`.

**7. Sigilo.** Assunto, ausência e horário livre de exceção ficam por referência. Frases gravadas vêm de minutos, marcos, hora e distância. JSON retorna contagens, campos divergentes e identificadores numéricos do recorte. Ambas as tabelas estão inventariadas na sombra. `app/chamados/services/resolver_caso.py:152-180`, `app/chamados/services/lista_resolver_lavrada.py:88-111,128-173`, `app/chamados/management/commands/reconstruir_lista_resolver.py:23-31`, `bin/sombra_regras_pessoais.py:168-186`. Logs de exceções reais [nao verificado].

**8. Comando.** Simulação padrão em `READ ONLY`, sem escrita da projeção ou controle. Recorte empresarial tem o bloqueio B1. Outra publicação concorrente recebe `OCUPADO`. O comando manual ainda pode coincidir com pouso ou ensaio, pois o tratamento desses sinais pertence à F3. `app/chamados/services/lista_resolver_lavrada.py:226-255`, `app/chamados/management/commands/reconstruir_lista_resolver.py:15-27`, `app/docs/CORTES.md:2505`.

**9. Migration.** Dois `CreateModel`, sem FK física para fontes. Campos, restrições e índices correspondem aos modelos pelo diff apresentado. Reversão descarta as duas projeções reconstruíveis. Travas reais da DDL e ensaio de reversão [nao verificado]. `app/chamados/migrations/0063_lista_resolver.py:4-195`, `app/chamados/models.py:5625-5815`.

**10. Custo.** Com 5.000 pessoas com casos, são 100 lotes de enriquecimento. Montagem, existentes, mapas de julgamentos e linhas novas continuam integralmente em memória. A comparação de 46 mil chaves coincidentes envolve aproximadamente 1,06 milhão de comparações de campos. Todas as linhas persistentes recebem atualização, inclusive iguais. `app/chamados/services/lista_resolver_lavrada.py:74-85,121-159,175-191,239-245`.

A transação longa conserva a fotografia MVCC e segura as travas das escritas até o commit. Tempo, memória, WAL e espera efetiva [nao verificado]. `app/chamados/services/lista_resolver_lavrada.py:230-260`.

**11. Multiempresa e esquema.** Trava usa `current_schema()`, tabelas pertencem às aplicações tenant e controle tem UUID reservado único na tabela de cada esquema. A HE inclui a empresa do retrato, independentemente da empresa cadastral atual. Execução em todos os schemas [nao verificado]. `app/chamados/services/lista_resolver_lavrada.py:20-38`, `app/config/settings/saas.py:34-51,83-93`, `app/chamados/services/resolver.py:77-82`.

**12. Juízes.** Nenhum juiz novo identificado. A versão inicial declara universo, verbo, dia, C14, K10, resposta, apresentação e HE. Sua atualização diante de alteração futura dessas autoridades depende de disciplina de versão. `app/chamados/services/lista_resolver_lavrada.py:1-24`, `app/docs/PLANO-PADROES.md:28-34`.

**13. Testes.** Há provas escritas de simulação, comparação anterior ao conserto, duplicidade, concorrência, queda, cache e idempotência. Falta a mudança de empresa/competência durante reconstrução parcial. O selo de idempotência da matriz ainda aponta à classe antiga, embora a nova esteja citada na nota. `app/chamados/tests/test_reconstruir_lista_resolver.py:82-329`, `app/core/contratos_estruturais.py:501-509`.

Nenhum teste anterior foi removido no diff fornecido. Resultados dos 37 mutantes e da suíte [nao verificado]. [nao verificado]

**14. Proibido.** O bloqueio identificado está na projeção; nenhuma alteração nas fontes, motor, permissões, Central, folha ou agendamento aparece no diff fornecido. A declaração manual em `crons.py` está conforme a atribuição à sessão. `app/config/crons.py:843-848`, `app/docs/CORTES.md:2476-2489,2504-2507`.

## NÃO VERIFICADO

HEAD por metadados Git, dados reais, igualdade em produção e sombra, desempenho, execução dos selos, REDs, mutantes, suíte, pool PostgreSQL e migration aplicada. [nao verificado] [nao verificado]

## 27/12 08:34 · sessao 12fd296beda0 · RETRATO-PDF-CORTA-POR-QUE · verificador · origem=Code

RESUMO: bloqueia 1 | fila 7 | commit 798e60b3ce62ee7c3850d83e0c2080ee05031536 | proximo: corrigir a bancada dos dois donos e concluir as provas | onde: app/relatorios/tests/test_pdf_quebra_linha.py:210

## BLOQUEIOS

**B1 — A prova obrigatória dos dois donos usa uma publicação incompatível com o leitor real.** A bancada grava `dono='nao_sei'`, sem `fio`, e espera 19 dias atribuídos a esse dono. O mapa de donos não contém essa chave. `app/relatorios/tests/test_pdf_quebra_linha.py:210-216` · `app/folha/retrato_folha.py:225-240,620-646`

- Reprodução pela porta `folha:retrato_pdf`, com `origem=gestao` e o retrato preparado pelo teste. O leitor reconhece apenas o segundo dono, impedindo a composição esperada. `app/folha/views_retrato.py:473-483`
- Corrigir a bancada conforme a publicação real, que grava `fio` e `dono` separadamente. O teste que cobra essa composição é `test_RED_retrato_motivos_donos_e_paginacao`. Bloqueia pela prova obrigatória incompleta, conforme `CLAUDE.md:166-170`. Resultado da execução [nao verificado]. `app/folha/portas_retencao.py:388-405` · `app/relatorios/tests/test_pdf_quebra_linha.py:198-228`

## FILA

Dona das sete pendências de apresentação censadas: RETRATO-PDF-CORTA-POR-QUE, conforme `x_1_aval.txt:9`.

- F1. Inteligência — tabela de KPIs excede a largura útil. `app/inteligencia/views.py:553,598`
- F2. Histórico — cortes de assunto, descrição e mensagem, com escape pendente no corpo. `app/relatorios/pdf_chamados.py:129-157`
- F3. Escape de títulos e recortes externos às tabelas. `app/folha/views_retrato.py:462-466` · `app/inteligencia/views.py:587` · `app/relatorios/services.py:331` · `app/ponto/views.py:838-854`
- F4. Espelho — dimensões, escape da identificação e motivo truncado. `app/relatorios/pdf_espelho.py:405,427,681,715`
- F5. PDF do TXT — descrições sem quebra. `app/folha/pdf_export.py:246,266`
- F6. Retidos — detalhe truncado. `app/folha/retidos_pdf.py:92-115`
- F7. Demais tabelas do censo, incluindo colaboradores, gerador comum, propostas, validação, cadastro × realidade e furos. `app/relatorios/views.py:1440-1474` · `app/core/relatorio_pdf.py:86` · `x_2_censo.md:1` (inventário fornecido).

## 1. O PEDIDO

- **Retrato — feito no produto, prova parcial.** Colaborador, Posto, Escala e Por quê quebráveis. Depende de continua `str` colorida e ganha largura. `app/folha/views_retrato.py:459-501`
- **Férias e HE — feito no código.** Cortes retirados, posto integral, cores de férias preservadas, HE com largura fixa, aviso quebrável e TOTAL em negrito. `app/relatorios/services.py:337-374` · `app/ponto/views.py:856-879`
- **Inteligência e Histórico — feito no código.** Três listas da Inteligência quebráveis e duas tabelas superiores do Histórico convertidas, com posto pelo nome. `app/inteligencia/views.py:565-582,619-637` · `app/relatorios/pdf_chamados.py:65-109`

## 2. A CONTA DAS LARGURAS

A4 paisagem: 281 mm entre margens, aproximadamente 276,77 mm após o recuo de 6 pt por lado adotado pelo selo; A4 retrato: 180 e 175,77 mm. Defaults efetivos da biblioteca [nao verificado]. `app/relatorios/pdf_base.py:168-170,195-197` · `app/inteligencia/views.py:551-554` · `app/relatorios/tests/test_pdf_quebra_linha.py:122-139`

| Tabela | Antes → depois (mm) | Resultado nominal |
|---|---:|---|
| Retrato | 264 → 43+68+48+38+60+19 = 276 | Cabe; deslocamento central de 6 mm à esquerda. `app/folha/views_retrato.py:494-495` |
| Férias | 180 → 85+75+40+22+15+26 = 263 | Cabe; deslocamento central de 41,5 mm à esquerda. `app/relatorios/services.py:363` |
| HE | Automática → 65+29+46+12+22+20+32+25+25 = 276 | Cabe; posição anterior dependia do conteúdo. `app/ponto/views.py:871-872` |
| Inteligência, três listas | 175 → 175 cada | Cabe. `app/inteligencia/views.py:619-637` |
| Histórico, duas tabelas | 165 → 165 cada | Cabe. `app/relatorios/pdf_chamados.py:78,101` |

Os deslocamentos pressupõem alinhamento central padrão, cuja configuração efetiva está [nao verificado]. CPF normalizado de 11 dígitos, datas, períodos e contadores usuais têm espaço nominal. Máximos reais dos números e largura efetiva dos rótulos [nao verificado]. `app/core/identifiers.py:24-43` · `app/relatorios/services.py:356-359` · `app/ponto/views.py:863-872` · `app/relatorios/tests/test_pdf_quebra_linha.py:230-238`

## 3. O QUE MUDOU NO TEXTO

Pelo diff fornecido, fórmulas, ordem, filtros, títulos, corpos e cores permanecem. A retirada da empresa do posto foi expressamente autorizada em férias e histórico. Férias já não tinha linha TOTAL. `x_1_aval.txt:7-9` · `app/relatorios/services.py:337-375` · `app/relatorios/pdf_chamados.py:65-73` · `app/ponto/views.py:868-879`

A conta fornecida confirma invasão anterior em 1 nome/56 postos do Retrato, 235 nomes/216 postos de férias, 1 nome/51 postos na largura proposta da HE e 3 postos do Histórico. Inteligência: zero nos cadastros medidos. `x_3_conta_em_producao.txt:3-21`

## 4. ESCAPE

Nas células convertidas, escape único de `&`, `<` e `>`; motivos segmentados recebem `<br/>` depois do escape. A marcação intencional externa continua no Paragraph original. Permanecem interpolações cruas fora das células, conforme F2/F3. `app/relatorios/pdf_base.py:47-59` · `app/folha/views_retrato.py:462-487`

## 5. EXTREMOS E VAZIOS

As oito tabelas da fatia usam `splitInRow=1`. O helper transforma `None` em vazio, números em texto e lista vazia em Paragraph vazio. A divisão real de linha maior que página permanece [nao verificado]. `app/relatorios/pdf_base.py:47-59` · `app/relatorios/tests/test_pdf_quebra_linha.py:217-228`

Retrato conserva ausência de cadastro, dias vazios e mensagem de recorte vazio; motivos diários vazios caem no motivo agregado. Férias conserva `-` e mensagem sem períodos; HE conserva travessão, TOTAL e aviso sem lavratura; Inteligência conserva mensagens sem listas; Histórico conserva `n/d` e filtro `(nenhum)`. `app/folha/views_retrato.py:474-493` · `app/relatorios/services.py:354-364` · `app/ponto/views.py:835-872` · `app/inteligencia/views.py:619-640` · `app/relatorios/pdf_chamados.py:65-101`

## 6. REGISTRO AUDITÁVEL

Retrato, férias, HE e Histórico continuam com duas montagens e uma emissão persistida por geração bem-sucedida. O SHA-256 continua sendo o da primeira passagem; seu valor pode mudar com o desenho. Rodapé e argumentos de total preservados. Inteligência continua com uma montagem e sem emissão. `app/relatorios/pdf_base.py:107-118,164-203` · `app/inteligencia/views.py:645-650`

As montagens recriam os flowables. Nenhum escritor novo nelas foi identificado. A preferência de empresa do Retrato continua sendo gravada pela porta, antes da montagem. `app/folha/views_retrato.py:160-166,459-512`

## 7. TEMPO E MEMÓRIA

Para 560 linhas, nas duas passagens, Retrato cria 4.490 Paragraphs/clones; HE, 3.380; férias, supondo 560 períodos, 2.252 mais 1.120 estilos de linha. Inteligência limita-se a 79; Histórico depende dos filtros. `app/folha/views_retrato.py:469-487` · `app/ponto/views.py:856-868` · `app/relatorios/services.py:338-355` · `app/inteligencia/views.py:539-547,578-582` · `app/relatorios/pdf_chamados.py:77-101`

Os cinco são síncronos nas respectivas portas HTTP. Gunicorn declara timeout de 30 s com `gthread`, o que não estabelece por si só um prazo individual da requisição. Tempo, pico de RAM e configuração efetiva em produção [nao verificado]. `app/gunicorn.conf.py:18-22` · `app/gunicorn.core.conf.py:2-6`

## 8. QUEM MAIS LÊ

Espelho continua consumidor do pipeline auditável; conferência pública pesquisa hash completo ou prefixo; Histórico mantém hash no arquivo e header. Builder e Quem cobrar reutilizam o helper; CSV conserva a montagem própria. `app/relatorios/pdf_espelho.py:819-841` · `app/chamados/views.py:1290-1327` · `app/relatorios/views.py:1017-1020,1536-1558,1746`

Os testes obrigatórios já normalizam `Paragraph` e `str`; Depende de permanece compatível. Outros consumidores externos [nao verificado]. `app/folha/tests/test_retrato_pdf_pacote.py:175-181` · `app/folha/tests/test_retrato_por_que_por_dia.py:288-294` · `app/folha/tests/test_retrato_porta_pelo_motivo.py:467`

## 9. IMPORTS

Nenhum ciclo identificado na cadeia direta. Os imports antecipam ReportLab, configuração de fuso e `core.esteira_vigia`; o modelo de auditoria permanece importado dentro do escritor. Custo de subida [nao verificado]. `app/relatorios/pdf_base.py:22-44,107-118` · `app/relatorios/utils_audit.py:2-8` · `app/core/esteira_vigia.py:27-36`

## 10. TESTES [nao verificado]

Os sete selos cobram origem e vazio; motivos, donos e paginação; largura dos rótulos; férias e cores; HE e TOTAL; três listas da Inteligência; identificação e filtros do Histórico. `app/relatorios/tests/test_pdf_quebra_linha.py:186-333`

O instrumento confere células lógicas, glifos por MCID, dimensões, fontes em casos selecionados, emissões e hash canônico. Pode escapar alteração de rodapé, título, cor do cabeçalho da Inteligência e perda de espaços no desenho. A linha gigante só é exercitada no Retrato. `app/relatorios/tests/test_pdf_quebra_linha.py:98-177,217-228,292-305`

Os dois testes antigos mantêm comparações de nomes, universo, contagem e recorte; substituem a leitura direta pela normalização da célula. `app/folha/tests/test_retrato_pdf.py:382-402` · `app/folha/tests/test_gestao_folha.py:735-745`

## 11. PROIBIDO

Pelos diffs fornecidos, nenhuma alteração proibida de negócio, TXT, espelho, holerite, migration, tamanho de letra ou posição das colunas. A reutilização no relatório de colaboradores estava autorizada. `x_5_diff_sem_testes.patch:1` · `x_6_diff_dos_testes.patch:1` · `x_4b_contrato_da_construcao.md:12`

## 12. OUTRA TABELA

O Resumo Executivo da Inteligência soma 6×35 = 210 mm, excedendo em 34,23 mm a largura útil estimada do quadro. Está expressamente destinado ao BACKLOG pelo aval. `app/inteligencia/views.py:598` · `x_1_aval.txt:9`

## NAO VERIFICADO

- REDs, mutantes, suíte, medidas reais de renderização e integridade durante paginação. [nao verificado]
- Maior posto real do cadastro: o teste usa `W` repetido 47 vezes. Competência e imagem mascarada do caso de origem continuam pendentes. `app/relatorios/tests/test_pdf_quebra_linha.py:36`
- Reabertura do BACKLOG, PROXIMO e censo no RELATO ainda devidos no marco; a cópia apresenta a obra fechada. `app/docs/BACKLOG.md:2213`
- Identidade independente do commit e completude do diff, pois a cópia não contém metadados Git. [nao verificado] [nao verificado]

## 27/12 08:30 · sessao 67b9749a25b1 · CENTRAL-DE-ACAO-LISTA-F3 · leitura · origem=Code

RESUMO: achado | proximo: conferir B2 da F2 e abrir os blocos da F3 | onde: app/chamados/services/lista_resolver_lavrada.py:134

# CENTRAL-DE-ACAO-LISTA-F3

A construção tem quatro blocos. A publicação deve reunir os avisos antes de montar a lista, pois o escritor individual da F2 ainda consulta o universo global de chamados e HE. Publicar separadamente para cada aviso repetiria essa leitura. `app/chamados/services/lista_resolver_lavrada.py:69-76`, `app/chamados/services/resolver.py:121-131`.

Há três achados que precisam entrar nos pedidos.

1. O modelo de aviso já possui referências de posto e praça, mas suas restrições ainda não admitem esses escopos. `app/chamados/models.py:5747-5756,5788-5794`.
2. A fotografia E4B precisa reconhecer as novas escritas de avisos e conferir seu alcance. Hoje ela possui uma relação fechada de tabelas fotografadas. `app/chamados/services/foto_e4b.py:18-29,281-320`.
3. A comparação horária precisa receber um sinal do host. A montagem documentada expõe `/app` ao contêiner, enquanto as travas de ensaio e pouso residem fora dessa montagem. `app/docs/INFRA.md:34-48`, `bin/sombra_trava.sh:16`, `bin/trava.sh:64`.

O B2 da F2 é considerado pelo contrato fornecido em x_6. Seu código efetivo, seus testes e seu resultado de comparação estão [nao verificado]. [nao verificado]

**PERGUNTAS DE LEI abertas: 0.**

---

# PARTE A — CENSO

## A1. Matriz dos 41 atos

Convenções da matriz:

- **T** — transação existente na porta.
- **M** — precisa do menor trecho atômico que reúna a escrita original e o aviso.
- **Herdado** — o ato atravessa uma porta já coberta por outro número.
- As letras e números identificam decisões propostas de construção. Sua execução está [nao verificado].

O produtor será uma função única no módulo que já detém as duas tabelas. As portas abaixo entregam identidade, ato e alcance. A função grava o aviso. `app/core/portas.py:249-250`, `app/chamados/services/lista_resolver_lavrada.py:126-154`.

### Chamado, batida, célula e pergunta

| Nº | Porta e quantidade | Mudança na lista e alcance | Transação e entrada do aviso |
|---|---|---|---|
| 1 | Registrar batida. Uma porta. `app/ponto/registro_batida.py:171-241` | Furo, turno, vida da pergunta, frase e HE da pessoa, inclusive véspera. | Herdado pelos atos 4 e 5. Aproveitar o julgamento existente. A porta da batida recebe zero escrita nova. `app/ponto/signals.py:97-139,168-176`, `app/docs/CORTES.md:2481` |
| 2 | Anotar, retratar, restaurar e apagar. Várias entradas. `app/ponto/registro_batida.py:337-457` | Frase GPS, fato, dia, verbo, presença e HE. Pessoa e dias relacionados. | T. Avisar na alteração efetiva de anotação e retratação e no delete, cobrindo os efeitos que dispensam mudança de veredito da célula. Restaurar já passa pela anotação. `app/ponto/registro_batida.py:354-397,419-457` |
| 3 | Regenerar, editar, trocar e permutar célula. Várias entradas. `app/ponto/portas/celula.py:144,693,866,1262,1407,1486,1524` | Previsto, dia, frase, vida, verbo e HE. Uma ou duas pessoas, todos os dias tocados. | T. Aviso agregado por pessoa no trecho que grava os insumos. Usar as células efetivamente tocadas. `app/ponto/portas/celula.py:367-405,758-831,1376-1398,1459-1476` |
| 4 | Julgar, salvar, emitir evento e carimbar célula. Várias entradas. `app/ponto/portas/celula.py:1638,1726,1780,1869,1981,2040,2100` | Existência, verbo, frase, dia e competência dos chamados e HE. Pessoa e dia. | T/M conforme a escrita. Aproveitar `emitir_evento_celula` e `salvar_e_emitir`. Cobrir também geração e alteração de insumos em lote quando mudarem autoridade da lista. `app/ponto/portas/celula.py:1691-1719,1723-1804,2040-2098` |
| 5 | Abrir chamado. Duas entradas. `app/chamados/models.py:929,1157` | Caso entra com motivo, dia, lado e referências. Pessoa e chamados vinculados. | T. Reaproveitar o `post_save` existente no nascimento, com cobertura de todo chamado relevante, inclusive GPS e dia sem célula. `app/chamados/models.py:998,1069-1080,1156-1201`, `app/chamados/signals.py:203-204` |
| 6 | Transicionar, fechar, cancelar e reabrir. Várias entradas para escrita do estado. `app/chamados/models.py:143,505,866,1468,1830,1848` | Caso entra, sai ou troca verbo/lado. Pode liberar créditos de outro chamado. | T. Avisar após a escrita efetiva em `_gravar_estado`, incluindo reaberturas. `app/chamados/models.py:233,315-350,531-540` |
| 7 | Arquivar e resgatar. Duas portas. `app/chamados/services/arquivo.py:141,177` | Caso sai ou retorna à lista. Pessoa. | M. Reunir gravação do estado e aviso nas duas portas. `app/chamados/services/arquivo.py:141-213` |
| 8 | Contexto, texto e vínculo de chamado. Várias portas. `app/chamados/services/contexto.py:62-164`, `app/chamados/services/texto.py:21-37`, `app/chamados/services/vinculos.py:81-103` | Dia, motivo, frase estruturada, âncora e créditos. Pai, destino antigo e destino novo. | T. Avisar pelas escritas efetivas, levando também as identidades anteriores. Texto residual cuja referência permanece igual é lido na origem. `app/chamados/services/resolver_caso.py:151-180` |
| 9 | Fechar, remover motivo ou reabrir disputa. Várias portas. `app/chamados/models.py:2156,2449,2637,2680,2738` | Caso troca verbo ou sai; referências podem mudar. Pessoa e chamados da disputa. | T. Avisar no salvamento efetivo da disputa, reaproveitando seus sinais. `app/chamados/models.py:2317,2524,2695,2795-2822`, `app/chamados/signals.py:20-21,132-160` |
| 10 | Abrir pergunta ou conversa. Várias entradas que convergem no nascimento. `app/chamados/models.py:3431-3504,3692`, `app/chamados/services/disputa_emissao.py:310,526,720` | Crédito, vida, verbo e pergunta exibida. Pessoa, pai e destino. | T. Avisar após o `force_insert` da pergunta. Cobrir conversa e ausência de célula. `app/chamados/models.py:3692` |
| 11 | Responder e corrigir resposta. Várias entradas. `app/chamados/services/disputa_emissao.py:1636,1801,1896,1944,1987` | Resposta vencedora, instante, verbo, frase e ordem. Pessoa, pai e destino. | T. Ponto comum em `DecisaoPergunta.registrar`, inclusive seu `bulk_create`. `app/chamados/models.py:5303-5364` |
| 12 | Validar, recusar e conferir data. Várias entradas. `app/chamados/services/validacao.py:708,985,1125`, `app/chamados/models.py:3731,3751,3809,3957,4003,4074` | Verbo, vida, dia do fato, competência, referência e instante. Pessoa e destinos. | T. Aproveitar `registrar` e cobrir as escritas adicionais de estado e descarimbo, inclusive lote. `app/chamados/models.py:3934,3957,5303-5364` |
| 13 | Reapontar, rechavear e retratar duplicata. Várias portas. `app/chamados/services/fio.py:1226,1268,1467,1982,2008,2736` | Dia, crédito, verbo, resposta e competência de mais de um chamado. | T. Em `salvar_costura` e nas escritas complementares, entregar dono e destino anteriores e atuais. `app/chamados/services/fio.py:1246-1265,1331,1493,1999-2030` |
| 14 | Relavrar vida da pergunta. Porta individual, lote e vias de relavra. `app/chamados/veredito_lavrado.py:240-289`, `app/chamados/services/relavra_via.py:106,142,188` | Crédito e verbo mudam quando o veredito mudou. Pessoa, pai e destino. | T/M. Avisar quando muda o resultado do juiz; renovar somente o carimbo dispensa aviso. Cobrir `bulk_update`. `app/chamados/services/raiox.py:125-151` |
| 15 | Detectar ausência e alerta de turno/GPS. Várias entradas. `app/ponto/management/commands/detectar_ausencias.py:505,576,705,845-890`, `app/ponto/management/commands/processar_alertas_turno.py:324-354`, `app/ponto/services/geofence.py:344-397` | Entrada, saída, motivo ou frase. Pessoa e dia. | Herdado pelos atos 5, 6 e 8. Os comandos continuam usando as mesmas portas de chamado, inclusive na atualização de ocorrência GPS existente. |

**Limite do ato 4:** a gravação exclusiva de `FuroDiario` está em `app/ponto/portas/celula.py:2100-2128`. Leitor transitivo desse modelo que altere o conteúdo da projeção [nao verificado]. O RED precisa distinguir alteração efetiva de insumo da simples manutenção dessa contagem.

### HE, ausência, cadastro, escala e folha

| Nº | Porta e quantidade | Mudança na lista e alcance | Transação e entrada do aviso |
|---|---|---|---|
| 16 | Decidir HE individualmente, autorizar ou recusar em lote. Uma escrita comum. `app/ponto/portas/he.py:178,254,554` | HE sem decisão sai. Pessoa, dia e recorte. | T. Após `_gravar`, que reúne as decisões. `app/ponto/portas/he.py:44-89,228,622-630` |
| 17 | Recusar ponta pequena e revogar recusa. Duas escritas comuns. `app/ponto/portas/he.py:317,461` | HE sai ou volta a ficar acionável, conforme minutos e decisão vigente. | T. `_gravar` e `_marcar_revogada` após alteração efetiva. `app/ponto/portas/he.py:409-443,540` |
| 18 | Lavrar ou relavrar retrato HE. Duas modalidades. `app/ponto/services/he_pendente_lavrado.py:238,287` | HE entra, sai ou muda minutos. Empresa/competência ou pessoa. | T. Ponto comum em `lavrar`, recebendo o alcance parcial quando chamado por `relavrar_colaborador`. `app/ponto/services/he_pendente_lavrado.py:224-258,286-310` |
| 19 | Criar, editar, decidir, documentar e reverter ausência. Várias portas. `app/ponto/services/ausencia.py:388,793,1156,1214,1260,1519,1590,1711,1732` | Vida da pergunta, frase, dias, competência e HE. Pessoa, inclusive trecho anterior da ausência editada. | T. Reaproveitar sinal síncrono de save/delete antes do trabalho pós-commit. `app/ponto/signals.py:292-324` |
| 20 | Abrir e fechar chamado de ausência. Três entradas. `app/ponto/services/ausencia.py:964-1065` | Caso entra, troca estado ou sai. Pessoa. | Herdado pelos atos 5 e 6. |
| 21 | Criar, alterar, encerrar e reabrir vínculo. Várias escritas. `app/colaboradores/services/vinculo.py:199,478,671,765,917,946,960,1065,1075,1096,1203,1220` | Dia, vida, frase, competência e HE. Pessoa e vigências anteriores e posteriores. | T/M. Avisar no DML canônico. `post_save` sozinho perde `update` e escritas em lote. `app/colaboradores/services/vinculo.py:313-317,489-518,1065-1130,1203-1245` |
| 22 | Alterar folga, template ou agenda. Várias portas. `app/escala/folgas.py:491,601,623,799`, `app/escala/services/cadastro_tipo.py:143,376`, `app/escala/services/agenda.py:11-43` | Folga e template alteram premissas de dia, verbo, frase e HE. Pessoa ou vínculos do tipo. Efeito independente da edição de agenda [nao verificado]. | T/M. Aviso no ajuste real de folga/template; agenda usa pessoa/dia se demonstrada alteração independente. Efeitos já gravados por célula ou chamado herdam os respectivos avisos. |
| 23 | Alterar cadastro, posto ou empresa de colaborador. Várias portas. `app/colaboradores/services/colaborador.py:126-208` | Empresa, posto, praça e premissas da pessoa. Transferência alcança recortes antigos e novos. | T/M. Avisar após DML que altere campo relevante, inclusive `atualizar_em_lote`. `app/colaboradores/views.py:1584-1640` |
| 24 | Alterar posto ou praça. Várias portas. `app/colaboradores/services/estrutura.py:33-109` | Praça, posto ou premissa territorial. Pessoas atualmente vinculadas e pessoas com fotografia antiga nesse local. | T/M. Aviso de posto/praça quando muda relação ou premissa material. Criação vazia e mera renomeação dispensam aviso. `app/chamados/services/lista_resolver_lavrada.py:79-102` |
| 25 | Alterar feriado do posto. Duas entradas. `app/colaboradores/services/feriado_do_posto.py:298,377` | Vida, verbo, dia e possíveis retiradas por mudança de premissa. Posto e data. | T por segmento. Avisar no segmento que grava a marca. Chamados e vínculos dos segmentos posteriores têm seus próprios avisos. `app/colaboradores/services/feriado_do_posto.py:325-375`, `app/colaboradores/services/estrutura.py:92-97` |
| 27 | Desligar ou reativar. Várias entradas. `app/colaboradores/services/desligamento.py:137,208,315` | Casos encerrados saem, vínculos e situação mudam. Pessoa e relacionados. | T. Aviso na gravação da situação, com cobertura dos demais efeitos pelas portas de chamado, pergunta e vínculo. `app/colaboradores/services/desligamento.py:137-267,315-350` |
| 28 | Trancar ou reabrir competência. Duas portas. `app/ponto/services/fechamento.py:1784,1816` | C6, verbo e competência podem mudar mesmo sem nova escrita da pergunta. Empresa/competência. | M. Avisar na gravação da tranca ou reabertura. Preservar os demais limites transacionais. `app/chamados/services/competencia_trancada.py:119-152,188-228` |
| 30 | Registrar, inativar ou regerar TXT. Duas escritas comuns. `app/folha/models.py:173-219` | Folha entregue muda pelo K10; janela de HE muda pelo K6. Empresa/competência. | M, inclusive nos chamadores já atômicos. Aviso após cada registro/inativação real. `app/folha/management/commands/regerar_txt_dominio.py:65,123-127`, `app/ponto/services/gestao_he.py:459-493` |
| 31 | Marcar ou desfazer folha paga externamente. Duas portas. `app/folha/services/competencia_paga.py:94,117` | `folha_paga` muda conservando a identidade do chamado. Empresa/competência. | T. Avisar após o DML, sob a trava existente de entrega. `app/folha/services/competencia_paga.py:93-138` |

**Cuidado no ato 27:** a mudança de situação do colaborador não autoriza inventar um filtro novo da HE. A apuração do retrato procura ativos, mas a leitura de uma fotografia já existente usa seus IDs e a decisão vigente. `app/ponto/services/he_pendente_lavrado.py:156`, `app/ponto/services/gestao_he.py:258-286,428-435`.

### Ampliação do censo, atos 32–41

| Nº | Porta e quantidade | Mudança na lista e alcance | Transação e entrada do aviso |
|---|---|---|---|
| 35 | Alterar empresa. Serviço, tela e admin. `app/colaboradores/services/estrutura.py:15-30`, `app/colaboradores/views.py:597-635`, `app/colaboradores/admin.py:7-19` | Limite HE, competência e universo de empresas visíveis. Empresa e antigos recortes que saem. | M. Serviço comum e encaminhamento da gravação do admin à mesma autoridade. `app/chamados/services/resolver.py:63-81`, `app/chamados/juizes.py:2691-2699`, `app/colaboradores/queries.py:78-87` |
| 36 | Corroborar, desfazer e atualizar régua. Uma autoridade de escrita. `app/escala/regua_defesa.py:645-764`, `app/colaboradores/services/vinculo.py:1149-1182` | Pode mudar a emissão e a transição de chamado. Desfazer corroboração rejulga furos do vínculo. | T na escrita da régua. Avisos dos atos 4, 5, 6 e 10 cobrem efeitos derivados. Alteração direta de linha da Resolver pelo carimbo isolado [nao verificado]. |
| 37 | Alterar catálogo de ausência. Uma porta. `app/ponto/services/ausencia.py:2027-2054` | Cobertura da ausência, vida da pergunta e frase. Pessoas com aquele tipo de ausência, inclusive dias anteriores. | T. Aviso pelo ID do tipo quando muda propriedade relevante. `app/ponto/turnos.py:2616-2628`, `app/escala/servico_jornada.py:315-353` |
| 38 | Registrar chegada de pergunta. Uma porta. `app/chamados/services/pergunta_no_aparelho.py:28,40-56` | Coluna Chegou e viu muda para a pergunta referenciada. | T. Leitura da origem pela referência persistida. Dispensa novo aviso. `app/chamados/services/lista_resolver_lavrada.py:94-99`, `app/chamados/services/pergunta_no_aparelho.py:59-87` |
| 39 | Registrar exibição da pergunta. Mesma família. `app/chamados/services/pergunta_no_aparelho.py:34,40-56` | Mesma coluna, novo instante de visualização. | T. Mesma decisão do ato 38. |
| 40 | Criar, editar, importar e excluir feriado geral. Várias entradas. `app/core/views_config.py:41,83,127,144,156,185` | Premissas de dia, vida, verbo e HE. Pessoas alcançadas nas datas antigas e novas. | T/M. Reaproveitar `pre_save`, `post_save` e `post_delete`, garantindo transação na porta real. `app/core/signals.py:15-43` |
| 41 | Relógio. Mais de uma autoridade temporal. `app/chamados/veredito_lavrado.py:107-148`, `app/escala/servico_jornada.py:385-389`, `app/ponto/services/he_pendente_lavrado.py:330-346` | Vida, verbo, dia e entrada/saída de HE. Pessoas e recortes temporalmente atingidos. | Passo do consumidor, com relógio recebido e horizonte persistido. Detalhamento em A3. |

### Atos retirados da matriz de avisos

| Nº | Escrita, transação e prova da exclusão |
|---|---|
| 26 — Supervisor | `PostoSupervisor` é escrito em lote por `app/colaboradores/services/estrutura.py:250-290`. O supervisor é resolvido na leitura e não ocupa campo na fotografia. `app/chamados/services/resolver.py:230-237`, `app/chamados/services/lista_resolver_lavrada.py:79-102`. |
| 29 — Aprovação mensal | As portas de aprovação e reabertura alteram `FechamentoMensal`. K10 consulta TXT e pagamento externo; a janela HE usa K6 e retrato. `app/ponto/services/fechamento.py:1646-1700`, `app/folha/services/competencia_paga.py:30-65`, `app/ponto/services/gestao_he.py:459-493`. |
| 32 — Nota pura | `nota.py` grava `FollowupChamado`, com ponto de retorno próprio. A última resposta da lista vem de pergunta e decisão composta. A fusão eventual de contexto pela nota pertence ao ato 8. `app/chamados/services/nota.py:75-123`, `app/chamados/services/resolver.py:193-227`. |
| 33 — Recusa de proposta | Registra `DecisaoProposta`; sua leitura determina oferta de atos da gaveta. Aplicar proposta de escala atravessa a porta do vínculo. `app/escala/services/propositor.py:693-741`, `app/chamados/services/resolver_caso.py:278-294`. |
| 34 — Alerta GPS obsoleto | O comando grava `obsoleto_em`. A frase da lista vem da batida e do contexto do chamado; o alerta é lido no espelho da gaveta. `app/ponto/management/commands/reconciliar_alertas_geofence.py:33-52`, `app/chamados/services/resolver.py:311-337`, `app/chamados/services/resolver_caso.py:130-133,172-177`. |

Os atos 26, 29, 32, 33 e 34 recebem provas de exclusão. Os atos 38 e 39 permanecem no contrato de frescor da coluna e serão provados pela leitura da origem. `app/chamados/services/lista_resolver_lavrada.py:79-102`, `app/templates/chamados/resolver.html:73`.

---

## A2. Alcances que atravessam a pessoa ou o dia

| Fato | Como encontrar os atingidos |
|---|---|
| Chamado destino e pai | Capturar destino anterior e novo no ato de costura. Percorrer as relações por PK de chamado, disputa e pergunta, seguindo `_alcances`. `app/chamados/services/fio.py:1246-1265`, `app/chamados/services/lista_resolver_lavrada.py:38-66`. |
| Mudança de dia | Publicar a pessoa inteira. C14 considera perguntas de outros dias e a partição usa créditos. Recortar apenas pelo dia do aviso pode perder o caso vizinho. `app/chamados/juizes.py:2742-2830`, `app/chamados/services/raiox.py:65-82`. |
| Transferência da pessoa | Reunir a identidade atual e anterior, inclusive linhas já lavradas sob empresa ou posto anterior. `app/chamados/services/lista_resolver_lavrada.py:38-66,111-123`. |
| Posto e praça | União das pessoas atualmente ligadas ao local com as pessoas das linhas antigas do local. Usar os índices `resolver_posto_dia` e `resolver_praca_dia`. `app/chamados/models.py:5689-5690`, `app/colaboradores/models.py:322`. |
| Feriado | Capturar as datas anteriores e novas. Selecionar candidatos pelos dias das células e perguntas, pelos vínculos vigentes e pelos casos anteriormente lavrados. Para território, perguntar ao juiz do vínculo do dia, inclusive quando o posto atual é outro. `app/escala/models.py:1996-1998`, `app/core/feriados.py:57-67,124-167`. |
| Competência trancada/reaberta | Selecionar pessoas da tripla, casos anteriores e perguntas da janela daquela empresa. Incluir as âncoras sem dia próprio e destinos associados. `app/chamados/services/competencia_trancada.py:97-152,264-293`, `app/chamados/juizes.py:2793-2830`. |
| Folha entregue e HE | Usar a tripla da entrega, as identidades lavradas anteriormente e os recortes que entram ou saem pela autoridade HE. `app/folha/export.py:670-706`, `app/ponto/services/gestao_he.py:459-493`. |
| Régua | Conhece-se o vínculo e sua pessoa. Os efeitos sobre chamados e perguntas vêm de seu rejulgamento. `app/escala/regua_defesa.py:675-724`, `app/chamados/models.py:1353-1402`. |
| Template | Selecionar vínculos do tipo, inclusive os atingidos pela propagação do cadastro. `app/escala/services/cadastro_tipo.py:334-386`. |
| Catálogo de ausência | Usar a identidade do tipo para selecionar

[truncado em 20000 de 90691 caracteres]

## 27/12 08:28 · sessao e0f780c81815 · CENTRAL-DE-ACAO-LISTA · verificador · origem=Code

RESUMO: bloqueia 5 | fila 8 | commit 4dae2ffd8ed0b8e9f5b74894b94730e1e0bcca8a | proximo: volta 1, corrigir bloqueios, REDs, bateria de selos e suite inteira antes do pouso | onde: app/templates/chamados/partials/_js_resolver.html:184

## 0. Espera visível

O símbolo começa invisível, aparece após 300 ms e acompanha a parte visível da tabela durante a rolagem. Há tratamento para preferência por movimento reduzido. `app/templates/chamados/resolver.html:9`; `app/templates/chamados/partials/_js_resolver.html:23`

A resposta com erro HTTP, redirecionamento de sessão expirada ou erro de transporte passa pela liberação no `finally`. A geração da busca impede que uma resposta automática antiga instale sua fotografia depois da navegação explícita. `app/templates/chamados/partials/_js_resolver.html:121`; `app/templates/chamados/partials/_js_resolver.html:140`; `app/templates/chamados/partials/_js_resolver.html:188`

Existem testes específicos de demora, resposta rápida, rolagem, erros e navegação pelo histórico. Sua execução permanece [nao verificado]. `app/core/tests/test_smoke_resolver_espera.py:63`; `app/core/tests/test_smoke_resolver_espera.py:84`; `app/core/tests/test_smoke_resolver_espera.py:101`; `app/core/tests/test_smoke_resolver_espera.py:117`

**Bloqueio B1 — regressão do contrato A16.** A alteração do relógio da gaveta introduz `from ponto.propositor import _tem_hora` no topo de `resolver.py`. A porta de produção da Resolver importa esse serviço. O selo A16 possui lista de exceções vazia e rejeita precisamente esse import. A incompatibilidade é demonstrável pela leitura do selo. Seu resultado na suite permanece [nao verificado]. `app/chamados/services/resolver.py:25`; `app/chamados/views_resolver.py:23`; `app/chamados/urls.py:31`; `app/core/tests/test_contract_direcao_a16.py:70`; `app/core/tests/test_contract_direcao_a16.py:112`

**Fila F1 — espera e corte das 07:15.** O texto possui `role="status"` e o símbolo `aria-hidden`. O status está dentro do elemento marcado `aria-busy`. A efetiva anunciação durante a espera precisa ser comprovada. A busca automática usa o aviso de atualização, sem acionar o símbolo central. O literal do x_8, inclusive seu Proibido, não consta do material recebido [nao verificado]. `app/templates/chamados/resolver.html:55`; `app/templates/chamados/partials/_js_resolver.html:39`; `app/templates/chamados/partials/_js_resolver.html:124`

## 1. Quem escreve e quem lê

### Dados da linha e autoridades

| Dado | Escritor ou origem | Leitores |
|---|---|---|
| Colaborador, posto, praça e empresa | `_caso`, cadastro relacionado. `app/chamados/services/resolver.py:48` | Recorte, seletores, tabela e gaveta. `app/chamados/services/resolver.py:93`; `app/templates/chamados/resolver.html:83` |
| Supervisor | Vínculos gravados por `_executar_supervisao`. `app/colaboradores/services/estrutura.py:259` | `donos_dos_postos`, Gestão de campo e apresentação da Resolver. `app/colaboradores/services/estrutura.py:146`; `app/core/views_supervisao_campo.py:29`; `app/chamados/services/resolver.py:209` |
| Motivo e lado | Catálogo e partição por verbo. `app/chamados/services/resolver.py:30`; `app/chamados/services/resolver.py:42` | Filtro, agrupamento, pílulas, gaveta e fotografia. `app/chamados/services/resolver.py:100`; `app/chamados/views_resolver.py:216` |
| Dia do fato | Célula, contexto, batida, disputa e contexto fraco, nessa precedência. `app/chamados/juizes.py:92` | `_com_dia`, C14, exclusão de folha paga, ordenação e gaveta. `app/chamados/services/resolver.py:83`; `app/chamados/juizes.py:2675`; `app/chamados/views_resolver.py:333` |
| Frase | `frase_do_caso`. `app/chamados/services/resolver_caso.py:151` | Gaveta de chamado e HE, enriquecedor da lista. `app/chamados/services/resolver_caso.py:329`; `app/chamados/services/resolver_he.py:70`; `app/chamados/services/resolver_caso.py:427` |
| Resposta e instante | `responder_pergunta_disputa_core`, `carimbar`, `DecisaoPergunta.registrar` e reabertura. `app/chamados/services/disputa_emissao.py:1636`; `app/chamados/models.py:3809`; `app/chamados/services/disputa_emissao.py:1871` | Leitura composta, `com_resposta`, `RespostaParaTela` e idade da espera. `app/chamados/models.py:5157`; `app/chamados/services/resolver.py:178`; `app/chamados/services/apresentacao_resposta.py:18`; `app/chamados/services/resolver.py:217` |
| Folha | C14 pelo fato mais recente e janela da empresa. HE pelo recorte lavrado. `app/chamados/juizes.py:2685`; `app/chamados/services/resolver.py:78` | Exclusão de pagos e coluna Folha. `app/chamados/juizes.py:2793`; `app/chamados/services/resolver.py:222` |
| Chegou e viu | `_gravar_a_primeira_vez`. `app/chamados/services/pergunta_no_aparelho.py:40` | `anotar_para_o_admin`, detalhe, fio, retorno de ação e lista. `app/chamados/services/pergunta_no_aparelho.py:59`; `app/chamados/views.py:429`; `app/chamados/services/fio.py:713`; `app/chamados/services/acoes_chamado.py:422`; `app/chamados/services/resolver_caso.py:431` |
| Outros casos | Agrupamento por pessoa e quadro. `app/chamados/services/resolver.py:159` | Tabela, total da gaveta e releitura. `app/templates/chamados/resolver.html:94`; `app/chamados/views_resolver.py:365`; `app/templates/chamados/partials/_js_resolver.html:417` |

Os registros de aparelho chegam pelas portas da API, do aplicativo, dos avisos e da exibição de perguntas. `app/api/views.py:385`; `app/api/views.py:2544`; `app/api/views_core.py:369`; `app/core/views.py:276`; `app/chamados/views.py:660`

### Novas funções e parâmetros

| Função | Chamadores de produção conferidos |
|---|---|
| `carregar_dias_das_batidas` | `dias_do_fato`, `_dias_com_batida`. `app/chamados/juizes.py:211`; `app/chamados/services/resolver_caso.py:363` |
| `perguntas_dos_chamados` | Gaveta singular, C14 coletivo e enriquecedor. `app/chamados/services/resolver_caso.py:53`; `app/chamados/juizes.py:2777`; `app/chamados/services/resolver_caso.py:397` |
| `perguntas_vivas_em_lote` | C14, seleção da frase e seleção das perguntas mais recentes. `app/chamados/juizes.py:2778`; `app/chamados/juizes.py:2860`; `app/chamados/services/resolver_caso.py:374` |
| `ausencias_dos_chamados`, `perguntas_da_competencia_da_pagina` | Enriquecedor e C14 coletivo. `app/chamados/services/resolver_caso.py:400`; `app/chamados/juizes.py:2779` |
| `somente_vida` | Leitura mensal do C6. O caminho normal de `carga_da_tarefa` continua construindo a carga completa. `app/chamados/juizes.py:2874`; `app/chamados/services/tarefa_do_dia.py:1284` |
| `ja_vivas` | Enriquecedor da lista. Os demais leitores continuam consultando a vitalidade. `app/chamados/services/resolver_caso.py:431`; `app/chamados/services/pergunta_no_aparelho.py:69` |

### Endereço, assinatura e navegador

| Valor | Escritor | Leitor |
|---|---|---|
| `de_data`, `ate_data`, `empresa`, `praca`, `posto`, `q`, `lado`, `motivo`, `ver_todos` | `_leitura_get`, `_leitura`, `_busca`, formulário | Fila, gaveta, pílulas, paginação. `app/chamados/views_resolver.py:54`; `app/chamados/views_resolver.py:65`; `app/chamados/views_resolver.py:118`; `app/templates/chamados/resolver.html:31` |
| `depois` | `_marco` | `_vistas`, Anterior e Próxima. `app/chamados/views_resolver.py:86`; `app/chamados/views_resolver.py:96`; `app/chamados/views_resolver.py:255` |
| `contados`, `diferenca` | `_contados`, `_diferenca` | Abertura e atualização incremental da linha e das pílulas. `app/chamados/views_resolver.py:124`; `app/chamados/views_resolver.py:128`; `app/templates/chamados/partials/_js_resolver.html:360`; `app/templates/chamados/partials/_js_resolver.html:437` |
| `data-primeiro-*` | Parcial da gaveta | `atualizarLista`, incluindo nome, URL, posto, praça, supervisor, motivo, frase, resposta, espera, folha, aparelho, dia e abertura. `app/templates/chamados/partials/_resolver_pessoa.html:7`; `app/templates/chamados/partials/_js_resolver.html:408` |
| `data-url-atual`, `data-url-inicio`, `data-lado` | View e template da lista | Coordenador de buscas, atualização manual, fim de página e navegação. `app/templates/chamados/resolver.html:24`; `app/templates/chamados/partials/_js_resolver.html:103`; `app/templates/chamados/partials/_js_resolver.html:140`; `app/templates/chamados/partials/_js_resolver.html:164`; `app/templates/chamados/partials/_js_resolver.html:346` |
| `data-numero`, `data-numero-texto` | Barra de gestão | Deltas numéricos e texto de indisponibilidade. `app/templates/core/_barra_gestao.html:67`; `app/templates/chamados/partials/_js_resolver.html:368`; `app/templates/chamados/partials/_js_resolver.html:389` |
| `data-trava-lista`, `aria-busy`, `inert`, `data-simbolo-espera` | Coordenador | Liberação dos controles e CSS da espera. `app/templates/chamados/partials/_js_resolver.html:39`; `app/templates/chamados/resolver.html:9` |

As datas do filtro têm limites inclusivos. O Pedido usa a abertura civil na lista, mas conserva o dia original do fato para C14. A idade usa a diferença entre datas locais, e os minutos da HE vêm do retrato do recorte. `app/core/filtro.py:193`; `app/chamados/services/resolver.py:83`; `app/chamados/services/resolver.py:217`; `app/chamados/services/resolver.py:73`

A exaustividade do censo contra a base Git e contra x_7 permanece [nao verificado]. A cópia disponível não possui metadados Git acessíveis.

## 2. Quem lê o texto da linha

A busca continua incidindo sobre nome e CPF, pela representação dos casos. As pílulas contam casos e motivos, independentemente da frase apresentada. `app/core/filtro.py:200`; `app/chamados/services/resolver.py:168`; `app/chamados/views_resolver.py:224`

Os leitores de texto encontrados são os moldes, o atualizador da linha e os testes de navegador. A indicação `(parcial)` possui valor numérico separado em `data-numero`. O delta conserva o sufixo ao atualizar o número. `app/templates/chamados/resolver.html:84`; `app/templates/core/_barra_gestao.html:67`; `app/templates/chamados/partials/_js_resolver.html:389`; `app/core/tests/test_smoke_resolver_portas.py:39`

Exportação ou script externo que consuma literalmente os novos textos permanece [nao verificado].

## 3. Uma regra só

A frase possui apresentador comum. A presença de batida consulta o universo apurável pelo dia do turno; a gaveta exibe também as retratadas, mas verifica a presença de alguma marca não retratada. `app/chamados/services/resolver_caso.py:151`; `app/chamados/services/resolver_caso.py:328`; `app/chamados/services/resolver_caso.py:360`; `app/ponto/turnos.py:3131`

O supervisor usa a autoridade da Gestão de campo, que exclui desligados e resolve vínculos ativos duplicados. `app/colaboradores/services/estrutura.py:146`; `app/core/views_supervisao_campo.py:29`

A HE pertence à competência do recorte que a produziu. Quando a gaveta encontra o dia no calendário, utiliza seus minutos; quando não encontra, conserva os do caso. `app/chamados/services/resolver.py:78`; `app/chamados/services/resolver_he.py:67`

**Fila F6 — extensão do resultado C14.** `perguntas_da_competencia_da_pagina` dispensa julgar uma pergunta posterior que permaneça na mesma competência. Isso preserva o mês/ano mostrado, mas pode produzir um objeto `CompetenciaDoChamado` com dia e fonte diferentes dos retornados pelo singular. O leitor atual da coluna consome somente mês e ano. Não encontrei nessa apresentação consumo dos outros dois campos. `app/chamados/juizes.py:2763`; `app/chamados/juizes.py:2789`; `app/chamados/services/resolver.py:222`

Os testes incluem pergunta morta, pergunta legada sem dia, turno noturno, retratada, batida posterior ao corte, GPS com referência alheia e autoridades da competência. `app/chamados/tests/test_resolver_lista_autoridades.py:99`; `app/chamados/tests/test_resolver_lista_autoridades.py:428`; `app/chamados/tests/test_resolver_lista_autoridades.py:469`; `app/chamados/tests/test_resolver_lista_autoridades.py:542`; `app/chamados/tests/test_resolver_lista_autoridades.py:645`; `app/chamados/tests/test_resolver_lista_autoridades.py:661`

Há ainda a divergência temporal B4, detalhada no item 15.

## 4. Período de abertura

| Entrada | Comportamento pela leitura |
|---|---|
| Sem data | Menor início da janela anterior entre empresas visíveis. |
| Só Até | Conserva o limite final isolado. |
| Só De | Conserva o limite inicial escolhido. |
| Data inválida | Descartada antes da aplicação do período. |
| Período invertido | Normalizado pelo filtro comum. |
| `dia` legado na lista | Torna-se De e Até quando não há outro limite válido. |
| `dia` da gaveta | Escolhe o painel interno. |
| `ver_todos=1` | Desliga o período automático quando não há datas válidas. |
| Limpar | Conserva o lado e volta ao período inicial. |

Autoridades desses caminhos. `app/chamados/views_resolver.py:46`; `app/chamados/views_resolver.py:65`; `app/core/filtro.py:98`; `app/chamados/views_resolver.py:291`; `app/chamados/views_resolver.py:332`

O POST de HE utiliza `_leitura`, sem chamar `_leitura_get`. O período automático, portanto, não é introduzido pelo POST. `app/chamados/views_resolver.py:429`; `app/chamados/views_resolver.py:445`

**Fila F2 — origem do período e endereços antigos.** Depois de navegar por uma pílula, a URL contém a data inicial efetiva, mas a origem automática dessa data reside no estado do navegador. Ao recarregar o documento, o servidor considera a data explícita e esconde a frase com o link de ver todos. A origem automática não é transportada pela URL. `app/chamados/views_resolver.py:76`; `app/chamados/views_resolver.py:274`; `app/templates/chamados/resolver.html:65`; `app/templates/chamados/partials/_js_resolver.html:173`

As entradas externas efetivas da Central, sino, espelho e aplicativo que possam trazer links antigos específicos para essas portas permanecem [nao verificado].

## 5. Números

Na leitura inicial, a fila recorta a pessoa, depois o dia, exclui as folhas pagas e agrega a HE. Os agrupamentos por pessoa, os motivos e as pílulas recebem esse universo. Algebricamente, a soma de `1 + outros` por todas as pessoas corresponde ao número de casos do quadro escolhido. `app/chamados/services/resolver.py:135`; `app/chamados/services/resolver.py:159`; `app/chamados/views_resolver.py:216`

O caso sem dia fica fora quando existe limite temporal. O aviso do período inicial indica a possibilidade de ver todos. A Central recebe o clique de Folha já entregue e sua diferença de universo está explicada na dica correspondente. `app/core/filtro.py:193`; `app/templates/chamados/resolver.html:65`; `app/chamados/views_resolver.py:36`

A igualdade com a Central está cobrada em ver todos, com expectativas adicionais para o período de abertura. `app/chamados/tests/test_resolver.py:168`

A comparação efetiva das contagens de produção e a igualdade após todas as decisões concorrentes permanecem [nao verificado].

## 6. Navegação sem recarregar

O coordenador protege a instalação pela geração da busca, revisão dos atos e fotografia. A navegação explícita aguarda os POSTs pendentes, fecha a gaveta após sucesso e bloqueia a instalação de releituras do recorte anterior. `app/templates/chamados/partials/_js_resolver.html:121`; `app/templates/chamados/partials/_js_resolver.html:137`; `app/templates/chamados/partials/_js_resolver.html:158`; `app/templates/chamados/partials/_js_resolver.html:169`; `app/templates/chamados/partials/_js_resolver.html:445`

**Bloqueio B2 — perda do filtro digitado em caso de erro.**

Caminho de produção:

1. Digitar um nome no campo de busca.
2. O evento `change` inicia a navegação.
3. A rede falha ou a sessão expira.
4. O `catch` executa `form.reset()` e apaga o valor digitado.

O teste existente exige expressamente esse apagamento para a busca que falhou. A mensagem diz para tentar novamente, mas o texto precisa ser redigitado. Contraria o critério desta verificação de preservar o que a pessoa digitou. `app/templates/chamados/resolver.html:50`; `app/templates/chamados/partials/_js_resolver.html:199`; `app/templates/chamados/partials/_js_resolver.html:184`; `app/core/tests/test_smoke_resolver_lista.py:213`

**Bloqueio B3 — Voltar novamente durante uma busca destrói uma entrada do histórico.**

Caminho de produção pela lista:

1. Navegar por três recortes A, B e C.
2. Voltar de C para B e manter o GET em curso.
3. Voltar novamente para A antes da resposta.
4. O ramo `if (navegando)` executa `history.replaceState` com o endereço anteriormente publicado de C, sobrescrevendo A. [nao verificado]
5. A primeira busca termina e grava B na posição atual do histórico.

O recorte A é perdido. Não há fila para a última intenção de navegação do navegador. `app/templates/chamados/partials/_js_resolver.html:174`; `app/templates/chamados/partials/_js_resolver.html:216`

Os testes de Voltar e Avançar aguardam cada navegação terminar. A corrida acima não está coberta por esses percursos. `app/core/tests/test_smoke_resolver_lista.py:137`; `app/core/tests/test_smoke_resolver_espera.py:133`

Os listeners principais são delegados ao documento e a instalação substitui os filhos da lista. A acumulação efetiva de listeners do HTMX após muitas trocas permanece [nao verificado]. `app/templates/chamados/partials/_js_resolver.html:92`; `app/templates/chamados/partials/_js_resolver.html:178`; `app/templates/chamados/partials/_js_resolver.html:207`

## 7. Marco da página

A codificação e a decodificação empregam a mesma posição de byte e bit para cada PK. A assinatura inclui a busca efetiva e utiliza salt novo, portanto o marco adulterado, de outra busca ou do formato anterior volta à primeira página. `app/chamados/views_resolver.py:83`; `app/chamados/views_resolver.py:86`; `app/chamados/views_resolver.py:96`

A próxima página exclui os vistos, e o Anterior retira os últimos vistos sobreviventes na ordenação corrente. Uma pessoa inédita entra mesmo quando ganha um caso mais antigo. `app/chamados/views_resolver.py:255`; `app/chamados/views_resolver.py:264`

**Fila F3 — PK acima da faixa medida.** O mapa aloca `max(vistas) // 8 + 1` bytes antes da compressão. O teste usa 5.000 chaves até 10.000. Não estabelece o tamanho do endereço com chaves maiores e dispersas. A distribuição real das chaves [nao verificado]. `app/chamados/views_resolver.py:90`; `app/chamados/tests/test_resolver_lista.py:429`

## 8. Custo

Os dados das novas colunas chegam após a paginação de 50 pessoas. Supervisor, perguntas, decisões, ausências, GPS e registros do aparelho têm cargas coletivas. `app/chamados/views_resolver.py:257`; `app/chamados/views_resolver.py:268`; `app/chamados/services/resolver.py:211`; `app/chamados/services/resolver_caso.py:397`; `app/chamados/services/pergunta_no_aparelho.py:73`

Há testes de igualdade de consultas para 1 e 50 pessoas, página de 51 pessoas, motivos misturados, Cobrar e múltiplos meses. A HE conserva sua consulta por pessoa anterior. `app/chamados/tests/test_resolver_lista.py:345`; `app/chamados/tests/test_resolver_lista.py:378`; `app/chamados/tests/test_resolver_lista_autoridades.py:724`; `app/chamados/tests/test_resolver_lista_autoridades.py:771`; `app/chamados/tests/test_resolver.py:615`

**Fila F5 — crescimento por competências e perguntas legadas.** A quantidade de cargas cresce quando novos meses efetivamente precisam ser julgados. A tranca também consulta por empresa e competência. Perguntas sem dia seguem pelo juiz singular. A porta atual de nascimento exige dia, portanto a existência de uma massa legada capaz de produzir custo por pessoa permanece [nao verificado]. `app/chamados/juizes.py:2721`; `app/chamados/juizes.py:2727`; `app/chamados/juizes.py:1222`; `app/chamados/juizes.py:2865`; `app/chamados/models.py:3443`

O reaproveitamento incompleto da leitura de dias na própria gaveta constitui B5, no item 13.

## 9. Permissão

Lista, gaveta e ambos os POSTs exigem gestor e `ver_saude_sistema`. Os atos seguem pelas portas existentes de chamado e HE, incluindo a recusa por área. `app/chamados/views_resolver.py:40`; `app/chamados/views_resolver.py:310`; `app/chamados/views_resolver.py:397`; `app/chamados/views_resolver.py:431`; `app/chamados/serv

[truncado em 20000 de 31808 caracteres]

## 27/12 08:26 · sessao b182700ef9a1 · FOLHA-GESTAO-ETAPA-2 · verificador · origem=Code

RESUMO: bloqueia 5 | fila 1 | commit 9b2e653eec7bd5e0204abfa5dbba78fa11c4bbd6 | proximo: primeira volta de correcao e RED dos bloqueios | onde: app/templates/folha/gestao.html:43

## BLOQUEIOS

**B1 — Um clique pode enviar dois POSTs de geração após voltar pelo navegador.**
- Reprodução: abrir motivo, voltar pelo navegador, abrir Gerar TXT e enviar uma vez. A restauração HTMX executa novamente os scripts do documento. Cada execução registra outro listener em `document`, com seu próprio `enviando`. Ambos podem enviar o formulário. app/templates/folha/gestao.html:7,42,43,57; app/core/tests/vendor/htmx-1.9.10.min.js:1.
- Cada POST aceito pode registrar uma exportação própria. A trava serializa os pedidos, permitindo reexportação. app/folha/export.py:601; app/folha/models.py:204.
- RED: acrescentar voltar/avançar antes do envio no smoke e exigir exatamente um POST e um registro de exportação. O teste atual verifica os percursos separadamente. app/folha/tests/test_smoke_gestao_folha.py:530,975,1155.

**B2 — Empresa ou filtro exibido pode divergir da lista e do atalho TXT.**
- Reprodução: escolher empresa B e, antes da resposta, abrir um motivo ainda desenhado para A. O pedido do motivo cancela o anterior, leva o endereço de A e atualiza lista e barra. O seletor continua em B. Uma resposta 500 ao primeiro pedido também deixa seletor e lista divergentes. app/templates/folha/gestao.html:7,11,14; app/templates/folha/_gestao_lista.html:16; app/templates/folha/_gestao_parcial.html:1.
- Mesmo após troca bem-sucedida, as opções de praça, posto e escala permanecem as do documento anterior. app/folha/views_retrato.py:258; app/templates/core/_filtro_campos.html:76; app/templates/folha/_gestao_parcial.html:1.
- RED: cruzar troca de empresa com abertura de motivo e simular 500. Conferir empresa selecionada, URL, pessoas, contadores, opções dos filtros e empresa do formulário TXT. app/folha/tests/test_smoke_gestao_folha.py:478,536.

**B3 — Sessão expirada pode colocar a página de login dentro da lista.**
- Reprodução: manter Folha aberta, expirar sessão e abrir motivo ou pessoa. `login_required` redireciona para login, que responde HTML 200. O HTMX recebe esse documento como conteúdo da lista. A barra anterior permanece. app/folha/views_gestao.py:190,197; app/config/settings/base.py:107; app/core/views.py:45; app/templates/folha/_gestao_lista.html:16,29.
- RED: desautenticar entre a abertura do documento e o clique, exigir recuperação explícita da sessão. O R9 atual verifica somente o 302 da porta. app/folha/tests/test_gestao_folha.py:628.

**B4 — A soma dos motivos diverge de Falta resolver com seleção múltipla de baldes.**
- Reprodução: abrir `?f=bloqueado,entram`, sem motivo, responsável ou dias. Na fixture de 14 pessoas, Falta resolver passa a contar 13, enquanto os motivos somam 10. A combinação é aceita pela porta e a pílula ativa conta a união dos baldes. app/folha/retrato_folha.py:716,751,954,956,1087; app/folha/tests/test_gestao_folha.py:135.
- RED: estender R6 com essa combinação e exigir a igualdade determinada pelo aval. Hoje ele exercita a combinação Entram/Rescisão. app/folha/tests/test_gestao_folha.py:520,539.

**B5 — Recusa de geração pode aprovar fechamento sem produzir arquivo. Defeito herdado da porta mensal.**
- Reprodução: carimbo verde, colaborador elegível sem turno aberto e integração Domínio com código `ABC`. A porta aprova primeiro, monta o arquivo e recusa pelo layout inválido. O retorno normal confirma a transação. app/folha/export.py:23,266; app/folha/views.py:289,312,333; app/ponto/services/fechamento.py:1646.
- A mesma sequência existe nas duas origens, conforme x_5. Contraria a aprovação pelo ato de gerar e alcança diretamente o caminho desta obra. app/docs/CORTES.md:2212; CLAUDE.md:165.
- RED: no caso `layout` do R6, exigir ausência de novas aprovações e da respectiva auditoria. Hoje a asserção verifica ausência de `ExportacaoDominio`. app/folha/tests/test_gestao_txt.py:413,458.

## FILA

**F1 — FOLHA-GESTAO:** harmonizar o seletor e a leitura de empresa oculta. A leitura aceita ID de empresa inativa ou de diagnóstico, inclusive pela preferência persistida. O atalho TXT aplica a lista de empresas visíveis. A divergência também existe no Fechamento anterior. app/folha/views_retrato.py:161,169; app/colaboradores/queries.py:78; app/folha/views_gestao.py:133.

## RESPOSTAS

**1. Pedido**
- Feitos: níveis motivo/pessoa/dias, abertura automática por motivo ou busca, Entram/Rescisão diretos, paginação de 50, Escala e detalhe individual. app/folha/views_gestao.py:32,43,61,83; app/templates/folha/_gestao_lista.html:14,25,41,58.
- Feitos: Raio-X integral, legenda, Dias com seleção ativa, quatro horas gravadas, vocabulário do PDF por origem e quebra dos Atalhos. app/folha/views_gestao.py:97,173; app/folha/retrato_folha.py:1101; app/folha/views_retrato.py:438; app/templates/core/_barra_gestao.html:63.
- Em parte: gaveta TXT e igualdade dos motivos, pelos B1–B5. Recalcular/Reavaliar continuam na antiga. Contagem de uso e contrato B [nao verificado]. app/folha/views.py:402,553; app/docs/CORTES.md:2212.

**2. Números.** Retrato gravado → cadastro → filtro universal → período → `recortar`. Cabeçalho copia a pílula do motivo; Falta resolver, Entram e Rescisão usam `_pilula` e os mesmos baldes do Fechamento. Empresa e filtro delimitam o universo, paginação vem depois. A partição dos tipos é exaustiva. Ressalva B4. app/folha/views_retrato.py:132,201,234,239,347; app/folha/retrato_folha.py:954,1036,1087; app/folha/views_gestao.py:72,83.

**3. TXT.** Comparação com x_5: entrada ganhou origem, guardas e volta; depois seguem trava da empresa → carimbo → integração → mensal existente → apuração somente leitura → classificação → aprovação → montagem → validação → conteúdo → auditoria → registro. Mesmos blocos financeiros e mesmos `atomic`. app/folha/views.py:165,215,235,257,289,312,333,354.
- Origem antiga conserva formulário, recusas, arquivo e cookies. Nova origem acrescenta feedback e retorno à Folha. Exceção propagada implica rollback; recusa normal tem o defeito B5. Reenvio aceito cria novo registro histórico. app/folha/views.py:327,358,375,409,532; app/folha/models.py:204.
- Falha de transporte após confirmação do servidor pode deixar arquivo registrado sem download. A nova interface habilita nova tentativa. app/templates/folha/gestao.html:57,87.

**4. Volta.** Envelope de GET/POST aceito somente para o caminho canônico da Folha, sem esquema ou host externo. Campos permitidos são enumerados; empresa/mês/ano válidos do POST prevalecem. A tela aplica sua guarda novamente. O `formdata` da casa recaptura o endereço no envio, sujeito à divergência B2. app/folha/views.py:135,155; app/core/respostas.py:51,80; app/templates/core/_posicao_volta.html:58,99.

**5. Permissão.** Folha, motivos, pessoa e horas exigem `ver_folha` + `ver_saude_sistema`; nome clicável exige `ver_cadastro`. Pessoa fora da página/recorte recebe 404. Nova prévia e geração acrescentam `editar_folha` e empresa visível. app/folha/views_gestao.py:26,92,104,133,171; app/folha/views.py:126,192,413.
- Antigas: Fechamento/PDF/Raio-X/prévia/polling exigem `ver_folha`; página Exportar e POST exigem `editar_folha`. `empresas_visiveis()` é global, não uma ACL por conta. Restrição individual por empresa [nao verificado]. app/folha/views_retrato.py:302,402,548; app/ponto/views.py:998; app/folha/views.py:118,172,389,403; app/colaboradores/queries.py:78.

**6. Conta ao abrir.** Tela, motivo e pessoa leem retrato, cadastro e frescor, sem chamar motor ou classificador de exportação. Na pessoa aberta, consulta mensal por ID/mês/ano. Ausência mostra quatro traços; zero mostra zero; gravado antigo é exibido com a política de aviso do retrato; exportada lê o mensal existente. app/folha/views_gestao.py:97,143; app/folha/views_retrato.py:201,222; app/templates/folha/_gestao_lista.html:44; app/folha/retrato_folha.py:1618.

**7. Troca de pedaços.** Dois pedidos HTMX de motivo usam `replace`; histórico restaura documento inteiro e recarga usa URL canônica. Drawer descarta respostas de aberturas aposentadas. Permanecem B1–B3. app/templates/folha/gestao.html:7,35; app/folha/views_gestao.py:158,179; app/templates/core/_drawer_generico.html:13,48.

**8. Leitores.** Busca lê nome/CPF do cadastro; números, PDF e exportação leem autoridades server-side. Seletores de pessoa/motivo/dias, sete colunas e navegação foram acompanhados pelos testes R1, R4, R15 e R8 TXT. Scripts do Resolver usam raiz própria. app/core/filtro.py:159,200; app/folha/views_retrato.py:65,419; app/folha/views.py:257; app/folha/tests/test_gestao_folha.py:392,830; app/folha/tests/test_smoke_gestao_folha.py:290,913; app/templates/chamados/partials/_js_resolver.html:96.

**9. Compartilhados.** Barra: Resolver, painel situacional, Fechamento, holerite, tipos de escala e painel Campo conservam `nowrap`; somente Folha liga quebra. app/templates/chamados/resolver.html:9; app/templates/colaboradores/partials/painel_situacional.html:228; app/templates/folha/_retrato_barra.html:120; app/templates/holerite/_barra_holerite.html:7; app/templates/escala/tipos_lista.html:20; app/templates/core/painel_campo.html:9.
- Motor de tabelas: carregado nas duas cascas e no painel Chamados. Tabelas completas passam pela mesma inicialização, ordenação, resize e busca; paginação automática permanece independente. A Folha sem `thead` é a exceção encontrada nos templates. app/templates/base.html:84; app/templates/base_app.html:78; app/templates/chamados/painel_gestao.html:293; app/static/js/hasner-table.js:54,132,199,233,361; app/templates/folha/_gestao_lista.html:9.
- Funcionamento efetivo em todas as demais telas [nao verificado].

**10. PDF.** Folha manda `origem=gestao`, troca vocabulário e barra descritiva. Antiga conserva vocabulário. Ambas imprimem `_vis` integral, incluindo Entram/Rescisão quando sem filtro, com mesmo nome canônico e trilha do recorte. app/folha/views_gestao.py:173; app/folha/views_retrato.py:421,438,468,505; app/folha/tests/test_retrato_pdf.py:355.

**11. Escritores/leitores.**
- Retrato: `colab,status,motivo,codigo,dono,tipo,saldo,dias,datas,motivos_por_dia,detalhe` são publicados por `montar_linhas` e lavrados pelo comando; leitores são recorte, Folha, Fechamento, PDF e Raio-X. `dono` gravado é fio; dias são contagem na competência ou janela. app/folha/retrato_folha.py:1392,1450,1528; app/folha/management/commands/lavrar_retrato_folha.py:77; app/folha/views_retrato.py:239.
- Horas: escritor `recalcular_fechamento_mes` publica horas decimais mensais, inclusive DSR; Folha lê quatro campos, Fechamento possui leitor de apuração e TXT usa campos de rubricas. app/ponto/services/fechamento.py:1233,1265,1382,1425; app/ponto/models.py:417,472,490; app/folha/views_gestao.py:97; app/ponto/views.py:1020; app/folha/export.py:437.
- Cadastro e preferência: modelos de colaborador/posto/escala, serviço de cadastro e `PreferenciaUI.set_pref`. Aprovação, TXT e trilha continuam nos escritores respectivos; PDF grava auditoria pelo componente comum. app/folha/views_retrato.py:89,164; app/colaboradores/services/colaborador.py:126; app/colaboradores/models.py:212; app/ponto/services/fechamento.py:1646; app/folha/models.py:204; app/core/auditoria.py:8; app/relatorios/pdf_base.py:95. Censo exaustivo dos escritores de cadastro [nao verificado].

**12. Juízes.** Nenhum novo juiz financeiro, de dia ou de elegibilidade identificado no diff. A apresentação usa os baldes, tipo, saldo, dono, LED e recorte existentes. Funções novas de navegação, projeção e guardas têm chamadores. app/core/juizes.py:339; app/docs/JUIZES.md:124; app/folha/retrato_folha.py:511,542,552,751; app/folha/views_gestao.py:143; app/folha/views.py:135,183.

**13. Testes.** R4 compara bytes, cinco linhas esperadas, CRLF, hash, registro, aprovação, mensal, auditoria e carimbo com rollback entre origens; cobre HE retida, turno aberto, cadastro inválido, rescisão, ausência de código e faltas. Apuração real é exercitada somente pela gaveta. app/folha/tests/test_gestao_txt.py:100,333,378.
- Faltam igualdade com apuração real nas duas portas, exceção intermediária, estados após recusas de montagem/layout e envio depois de restauração do histórico. R6 cobra mensagens e ausência de arquivo, deixando escapar B5. O smoke TXT utiliza resposta do POST previamente calculada pelo Client. app/folha/tests/test_gestao_txt.py:413; app/folha/tests/test_smoke_gestao_folha.py:1024,1129.
- Teste antigo da linha perdeu a cobrança da frase completa, substituída por verificações isoladas; R4 e R15 recuperam boa parte do comportamento. app/folha/tests/test_gestao_folha.py:186,479; app/folha/tests/test_smoke_gestao_folha.py:463.

**14. Proibido.** Pelo diff x_5, motor, `ponto/`, menu, tela antiga de Fechamento e parte B permanecem fora das alterações. A porta compartilhada de Exportar recebeu adaptações de origem e retorno autorizadas. Nenhuma alteração identificada na regra de entrada ou montagem mensal. app/docs/CORTES.md:2212; app/folha/views.py:215,257,312.

## NÃO VERIFICADO

- Produção, números por empresa, uso de Recalcular/Reavaliar, impacto efetivo, tempo de abertura, SQL medido e comportamento real dos bloqueios no navegador [nao verificado].
- x_7 registra provas parciais verdes e mutantes derrubados. Os mutantes ainda correndo e a suite integral do comboio permanecem [nao verificado]. [nao verificado]
- Confirmação independente do hash Git [nao verificado]. A leitura utilizou a cópia fornecida, sem metadados `.git`. Nenhum arquivo foi alterado ou teste executado. [nao verificado]

## 27/12 08:26 · sessao a3433356f162 · GAVETA-CARREGA-UMA-VEZ-SO · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 4 | commit 4c13851b3ff3d2157f1b796f1c39bb4c9423982f | proximo: bateria de selos, suite do comboio e leitura final do pouso | onde: app/templates/core/_drawer_generico.html:135

A leitura sustenta a retirada do ouvinte global. Não encontrei uma porta de produção que dependa exclusivamente dele. A execução da suíte inteira permanece [nao verificado]. A cópia também não contém metadados Git para conferência independente do hash e da base informados. [nao verificado]

## 1. Quem dependia do ouvinte

As duas cascas incluem a gaveta comum. O processamento explícito da abertura foi preservado. `app/templates/base.html:416`, `app/templates/base_app.html:154`, `app/templates/core/_drawer_generico.html:34-40`.

### Censo das trocas pelo HTMX

Todos os caminhos abaixo têm processamento nativo do HTML inserido, pelo ciclo de settle do HTMX. `app/core/tests/vendor/htmx-1.9.10.min.js:1`.

| Família de trocas | Onde |
|---|---|
| Central, lista, paginação e Fio | `app/templates/chamados/painel_gestao.html:148,177,190,200,474,708`, `chamados/partials/_paginacao_chamados.html:6,11`, `chamados/partials/_lista_resumo.html:12,17`, `chamados/partials/modal_fio.html:50,57,141,193,200,302,322,335,346,398,413,437,551,562,573,673,689,702` |
| Perguntas e prévia de lote | `app/templates/chamados/partials/_pergunta_card.html:111,130`, `_lote_preview.html:21` |
| Calendário, Espelho e geolocalização | `app/templates/colaboradores/calendario_partial.html:46-64`, `colaboradores/detalhe.html:215`, `colaboradores/partials/_calendario_grade.html:87-88`, `chamados/partials/_resolver_pessoa.html:158` |
| Painel Situacional e suas abas | `app/templates/colaboradores/partials/botao_painel_situacional.html:29-41`, `painel_situacional.html:306,319,323`, `_ps_lote.html:12`, `disponibilidade.html:4,8` |
| Listas de colaboradores, benefícios e postos | `app/templates/colaboradores/beneficios_lista.html:24`, `partials/_lista_tabela.html:55,59`, `partials/_postos_tabela.html:45,49` |
| Vínculo e fase de escala | `app/templates/colaboradores/partials/painel_vinculo.html:130,154,163,172-173,202`, `_fase_12x36.html:3,22-48`, `_calendario_fase.html:8-9` |
| Wizard e tipos de escala | `app/templates/escala/tipos_lista.html:70`, `_tipos_resultado.html:16-41`, `wizard_tipo_escala.html:139,161,217` |
| Férias | `app/templates/ferias/lista.html:23`, `_secao_colab.html:6,60,84,101,125,130,146,160,162,166` |
| Fechamento e painel operacional | `app/templates/ponto/fechamento.html:281`, `_fech_lote.html:9`, `app/templates/core/painel_operacional.html:147`, `_painel_grid.html:6`, `_painel_lote.html:8`, `_painel_card.html:62` |
| Folha, exportação e rescisão | `app/templates/folha/index.html:97`, `exportar.html:30,56`, `gestao.html:15`, `retrato_folha.html:43`, `_rescisao_drawer.html:5,14,17`, `_rescisao_colaborador.html:2`, `_rescisao_pagina_link.html:3-4`, `_rescisao_posicao.html:4` |
| Holerites e relatórios | `app/templates/holerite/matriz_dp.html:29`, `_drawer_celula.html:14`, `_drawer_modo_lote.html:15-16`, `_drawer_modo_avulso.html:18-19`, `_lote_drawer.html:19`, `_envio_progresso.html:11-13`, `_lote_progresso.html:8-9,120-121`, `app/templates/relatorios/_lote_espelho_progresso.html:12-14` |
| Troca de plantão, inclusive troca de alvo por cabeçalho | `app/templates/ponto/partials/_troca_de_plantao.html:12,24,28,35,46`, `app/ponto/views_troca_de_plantao.py:147` |

As respostas OOB têm o mesmo processamento nativo. Conferi os filtros universais, as barras de gestão e retrato, o salvar vínculo, o placar operacional e os quadrinhos de holerites. `app/templates/core/_filtro_ativos.html:9`, `_filtro_estados.html:14`, `_painel_fragment.html:2`, `app/templates/folha/_gestao_barra.html:1`, `_retrato_barra.html:13`, `app/templates/colaboradores/partials/_salvar_vinculo.html:1`, `app/templates/holerite/_barra_holerite.html:6`, `_quadrinho_celula.html:11`, `app/core/tests/vendor/htmx-1.9.10.min.js:1`.

### Inserções manuais com processamento explícito

| Inserção | Quem processa |
|---|---|
| Gaveta genérica | `htmx.process(corpo)` — `app/templates/core/_drawer_generico.html:40` |
| Espelho da ficha | `htmx.process(cont)` — `app/templates/core/_drawer_generico.html:178` |
| Férias da ficha | `htmx.process(contf)` — `app/templates/core/_drawer_generico.html:191` |
| Dashboard | `htmx.process(c)` e `htmx.process(corpo)` — `app/templates/core/dashboard2.html:23,40` |
| Releitura da Resolver com `replaceWith` | `htmx.process(nova)` — `app/templates/chamados/partials/_js_resolver.html:275-276` |
| Fio da Central | `htmx.process(cont)` — `app/templates/chamados/painel_gestao.html:567,582` |
| Parcial interno do Situacional | `htmx.process(corpo)` — `app/templates/colaboradores/partials/painel_situacional.html:183-184` |
| Painel de vínculo | `htmx.process(p)` — `app/templates/colaboradores/vincular.html:154-163` |

### Inserções manuais sem processamento explícito

| Caminho | Mecanismo encontrado |
|---|---|
| Arquivados e meus arquivados | Fetch e HTML convencional. `app/templates/chamados/partials/_busca_arquivados.html:68-70`, `_meus_arquivados.html:47-50` |
| Agenda, edição do dia e modal do vínculo | Scripts próprios reinstalados pelos carregadores. `app/templates/colaboradores/partials/agenda_edit_dia.html:218-232`, `agenda_modal.html:222-239,257-273`, `app/templates/colaboradores/vincular.html:176-196` |
| Gaveta de posto | Eventos delegados, inclusive para clones e substituições de células. `app/templates/colaboradores/partials/_gaveta_posto_script.html:44,67,78,143,180,197,231,247-280` |
| Supervisores | Clones, `replaceChildren`, `adoptNode` e busca por script próprio. `app/templates/core/partials/_supervisores_script.html:57,66,78,99,109,132,215-233` |
| LiveCell | A própria biblioteca instala o temporizador no novo nó. `app/static/js/live-cell.js:46-51,65-85` |
| Atualização da lista Resolver | HTML lido com DOMParser e instalado com `replaceChildren`. Os gestos da lista usam dados e eventos delegados. `app/templates/chamados/partials/_js_resolver.html:43-51,166,193,221,525`, `app/templates/chamados/resolver.html:37-73` |
| Fechamento, ausências, turnos, tipos e justificativas | Fetches próprios. `app/templates/ponto/fechamento.html:363-365`, `ausencias.html:232-248`, `turnos_abertos.html:137-139`, `tipos_ausencia.html:67-84`, `fila_justificativas.html:148-150` |
| Solicitação de benefício | HTML e formulário convencional. `app/templates/colaboradores/fila_solicitacoes_beneficio.html:125,135-144` |
| Usuários AD | Ficha por fetch e quadro montado por JS, com eventos próprios. `app/templates/core/config/usuarios_ad.html:113-115,350-381` |
| Feed do dashboard | HTML produzido por `core/_d2_feed.html`. `app/templates/core/dashboard2.html:181`, `app/core/views.py:1175` |

A busca também encontrou HTML produzido localmente para mapas, ícones, seleção de pessoas, tabelas, mensagens, folgas, controles de senha e notificações. Nessas inserções, não identifiquei um comando HTMX novo dependente do ouvinte. `app/static/js/geo-colab-map.js:40-54`, `hasner-icons.js:51`, `hasner-table.js:314`, `app/templates/relatorios/espelho_pdf_avulso.html:132-145`, `espelho_lote.html:101-154`, `historico_chamados.html:169`, `app/templates/escala/folga_calendario_editar.html:93,104,117,181`, `plano_folgas.html:149,312,329`, `wizard_tipo_escala.html:316,355,400`, `app/templates/chamados/form_abertura.html:197-226,273-295`, `meu_atendimento.html:236,319,347`, `app/templates/inteligencia/index.html:306,320`, `app/static/pwa.js:195,199,357`.

O `insertAdjacentHTML` encontrado insere um ícone local. O clone do formulário de regularização acrescenta campos ao formulário existente. `app/templates/relatorios/espelho_pdf_avulso.html:142`, `app/templates/colaboradores/partials/_form_regularizar.html:23`.

O HTML guardado no histórico HTMX também passa por `Ue` e pela execução das tarefas, tanto em restauração do cache quanto em cache miss. `app/core/tests/vendor/htmx-1.9.10.min.js:1`, funções `ar`, `ir` e `nr`.

**Fila 1 — hospedeiro legado `#col-painel`.** Se existir, a ficha entra por `innerHTML` sem processamento, apesar de conter formulário `hx-post`. A busca encontrou a consulta ao hospedeiro, mas nenhum elemento que o produza nesta cópia. O caminho também não emitia `afterSwap` na implementação anterior. `app/templates/core/_drawer_generico.html:119-126`, `app/templates/colaboradores/partials/painel_colaborador.html:208-210`. Porta ativa e regressão desta obra [nao verificado].

## 2. O HTMX de casa

**Sim, nos três casos perguntados.**

Na versão local 1.9.10:

- `Ie` implementa `outerHTML` e chama `m`.
- `m` percorre todas as raízes da resposta e agenda `Oe` para cada elemento inserido.
- `Oe` chama `zt`, que processa o próprio elemento mediante `_t` e depois seus descendentes mediante `Pt`.
- `Ht` reconhece `hx-post` e instala os gatilhos correspondentes.

Fonte de todos os quatro passos: `app/core/tests/vendor/htmx-1.9.10.min.js:1`.

Quando o emissor é o próprio alvo, sua remoção não elimina as tarefas agendadas para os elementos novos. O processamento também funciona com múltiplas raízes e OOB. `app/core/tests/vendor/htmx-1.9.10.min.js:1`, funções `Ie`, `m`, `Ee` e `Oe`.

As duas cascas solicitam exatamente `htmx.org@1.9.10`. O navegador de teste substitui essa URL pelo vendor local. `app/templates/base.html:19`, `app/templates/base_app.html:19`, `app/core/tests/navegador_com_portas.py:90,130`. Bytes efetivamente servidos em produção [nao verificado].

## 3. O caso de 27/08

O botão **Corrigir (admin)** continua habilitado para POST após cada troca da seção, pela leitura do código. A primeira instalação vem do processamento explícito da aba Férias. As seguintes vêm do `outerHTML` nativo. `app/templates/core/_drawer_generico.html:191`, `app/templates/ferias/_secao_colab.html:1,146-166`, `app/core/tests/vendor/htmx-1.9.10.min.js:1`.

A confirmação também continua instalada por evento delegado no corpo do documento. `app/templates/core/_dialogo.html:251-260`.

A mesma conclusão vale para criar e excluir período, agendar, vender dias, enviar, editar e cancelar agendamento. `app/templates/ferias/_secao_colab.html:6,60,84,101,125,130,160-166`.

O teste novo executa uma correção de datas e, após a primeira troca, um cancelamento administrativo de outro agendamento. Verifica POSTs, saldo, ausências e auditoria. Após a segunda troca, verifica a presença da mensagem e a retirada do formulário cancelado. `app/core/tests/test_smoke_gaveta_carrega_uma_vez.py:222-267`.

Um terceiro POST sobre a seção resultante da segunda troca ainda não é exercitado por esse roteiro. Execução desse terceiro gesto [nao verificado].

## 4. Ouvintes irmãos

A retirada preserva os mecanismos próprios de inicialização e os eventos nativos emitidos pelo HTMX.

| Ouvinte | Conferência |
|---|---|
| `contexto-volta:conteudo` | Continua emitido após os fetches e a releitura. Os consumidores fazem restauração de posição, rotulagem e atualização de estado. `app/templates/core/_drawer_generico.html:44,179`, `app/templates/chamados/partials/_js_resolver.html:277,464-471`, `app/templates/core/_posicao_volta.html:163-169` |
| Popover | Abre por eventos próprios, observa a retirada do gatilho e devolve o painel ao nó original. `app/static/js/popover-acao.js:105-108,110-142,145-162` |
| Calendário | Navegação HTMX nativa e submissões delegadas na Resolver. `app/templates/colaboradores/calendario_partial.html:46-64`, `app/templates/chamados/partials/_js_resolver.html:422,531-604` |
| LiveCell | `scan` e `wire` próprios, incluindo reinicialização após substituir a célula. `app/static/js/live-cell.js:50-51,65-85` |
| Filtro e paginador situacional | O seu `afterSwap` continua filtrado pela rota de linhas. `app/templates/colaboradores/partials/painel_situacional.html:114-123` |
| Central | Permanecem restauração de rolagem, placar, destaque de linha e movimentação do cabeçalho do Fio. `app/templates/chamados/painel_gestao.html:304-312,369-373,589-598`, `chamados/partials/_lista_chamados.html:185-192` |
| Outros | Reabertura de painéis, filtro operacional e autofill. `app/templates/colaboradores/vincular.html:168-172`, `app/templates/escala/tipos_lista.html:127-129`, `app/templates/core/painel_operacional.html:161-167`, `app/static/js/hasner-ui.js:121` |

Um ponto conferido especificamente foi a movimentação do cabeçalho do Fio antes do settle. O parcial movido não contém emissores HTMX. `app/templates/chamados/painel_gestao.html:589-598`, `app/templates/colaboradores/partials/_cabecalho_ficha.html:6`.

Não encontrei consumidor de produção que precise de uma segunda emissão de `htmx:afterProcessNode` para funcionar. Comportamento integral no navegador [nao verificado].

## 5. Load, revealed e polling

Censo independente dos 13 elementos com `load`.

| Elementos | Comportamento esperado |
|---|---|
| Resolver, contagem da Central, disponibilidade e pendências | Uma carga por instalação de cada elemento. `app/templates/chamados/partials/_resolver_pessoa.html:158`, `app/templates/chamados/painel_gestao.html:17`, `app/templates/colaboradores/partials/painel_situacional.html:319,323` |
| Seis sentinelas de paginação | Uma carga por offset, com atraso de 150 ms e substituição da sentinela. `app/templates/core/_painel_grid.html:6`, `_painel_lote.html:8`, `app/templates/ponto/fechamento.html:281`, `_fech_lote.html:9`, `app/templates/colaboradores/partials/painel_situacional.html:306`, `_ps_lote.html:12` |
| Fase 12x36 | Uma carga inicial, seguida por parcial sem `load`. `app/templates/colaboradores/partials/painel_vinculo.html:172-173`, `_fase_12x36.html:3` |
| Dois seletores de exportação | Uma carga inicial quando há empresa selecionada e nova carga por mudança. `app/templates/folha/exportar.html:30`, `index.html:97` |

Não encontrei produtor de `hx-trigger="revealed"` na aplicação. O vendor possui implementação própria que marca o elemento revelado. `app/core/tests/vendor/htmx-1.9.10.min.js:1`, funções `Lt`, `gt` e `mt`.

Os cinco pontos de polling também usam implementação nativa:

- Operacional, 60 s. `app/templates/core/painel_operacional.html:147`.
- Estado da porta da folha, 5 s. `app/templates/folha/_estado_da_porta.html:1`.
- Lote de holerites, 3 s. `app/templates/holerite/_lote_progresso.html:8-9`.
- Envio de holerites, 2 s. `app/templates/holerite/_envio_progresso.html:11-13`.
- Lote de espelhos, 2 s. `app/templates/relatorios/_lote_espelho_progresso.html:12-14`.

O vendor limita o `load` pelo estado `loaded`; o polling agenda o próximo ciclo e verifica se o elemento continua conectado. Reprocessar um elemento com hash de atributos alterado pode apagar esses estados. A retirada elimina essa fonte de reinicialização. `app/core/tests/vendor/htmx-1.9.10.min.js:1`, funções `qt`, `ot`, `_t`, `Ne` e `Le`.

Contagens individuais de todos os gatilhos em execução [nao verificado].

## 6. O texto digitado

**O dado fornecido sustenta a cura da substituição indevida do calendário.**

O teste abre o menu no primeiro `afterSwap`, digita antes do settle e exige a sobrevivência do mesmo menu, do mesmo campo e do texto. Também exige exatamente um GET e nenhum POST. `app/core/tests/test_smoke_gaveta_carrega_uma_vez.py:269-304`.

O resultado fornecido das 12 repetições sem rolagem foi `OK`. O código do teste continua cobrando o estado desde a primeira resposta, inclusive depois de os pedidos sossegarem. `app/core/tests/test_smoke_gaveta_carrega_uma_vez.py:282-301`.

## 7. Testes e sensibilidade [nao verificado]

| Percurso | Leitura |
|---|---|
| Resolver | A volta do ouvinte deve derrubar a contagem exata de dois calendários, um por abertura e releitura. `app/core/tests/test_smoke_gaveta_carrega_uma_vez.py:124-169` |
| Situacional | A volta do ouvinte deve derrubar a contagem exata das duas rotas automáticas. `app/core/tests/test_smoke_gaveta_carrega_uma_vez.py:171-196` |
| Menu | A resposta excedente retira o nó original, contrariando `det.isConnected`. `app/core/tests/test_smoke_gaveta_carrega_uma_vez.py:269-304` |
| Férias | Protege o funcionamento após a retirada do ouvinte. O mutante pertinente retira o processamento explícito da aba ou o processamento nativo do swap. `app/core/tests/test_smoke_gaveta_carrega_uma_vez.py:202-267` |

O placar fornecido registra queda dos cinco defeitos plantados, inclusive nas duas cascas para os quatro percursos de navegador. `x_5_placar_dos_defeitos.txt:3-7`. A asserção exata atingida em cada mutante, além do selo de abertura, e sua reexecução no commit final [nao verificado]. [nao verificado]

A troca de casca é válida para testar a infraestrutura compartilhada. A Resolver estende `base_tpl` diretamente. Central e Lista declaram `base.html` e recebem a troca do pai durante o teste. A asserção verifica qual template foi efetivamente usado. `app/templates/chamados/resolver.html:1`, `app/templates/chamados/painel_gestao.html:1`, `app/templates/colaboradores/lista.html:1`, `app/core/tests/test_smoke_gaveta_carrega_uma_vez.py:75-98`.

Isso prova o funcionamento dos percursos sob a casca alternativa renderizada pelo teste. Disponibilidade dessas duas telas com a casca alternativa pela renderização normal de produção [nao verificado]. [nao verificado]

**Fila 2 — lacunas da cobertura.** Faltou exercer paginação automática com múltiplos offsets no Situacional e um novo ato após a segunda troca de Férias. O teste de quiescência também não acompanha temporizadores de `load delay:150ms` ainda sem XHR. `app/core/tests/test_smoke_gaveta_carrega_uma_vez.py:39-52,171-196,259-267`, `app/templates/colaboradores/partials/painel_situacional.html:306`.

O selo de prévia do lote conserva a exigência de `htmx.process` após a injeção por fetch. A alteração é textual e não muda a cobrança. `app/holerite/tests/test_selo_previa_lote.py:15-16,43-51`.

## 8. Sobras

Encontrei uma referência que descreve como vigente o reprocessamento pela casca. É o comentário da troca de plantão. `app/templates/ponto/partials/_troca_de_plantao.html:3`.

A nota do selo de prévia e o comentário da gaveta já descrevem corretamente o processamento explícito do fetch. `app/holerite/tests/test_selo_previa_lote.py:15-16`, `app/templates/core/_drawer_generico.html:35-40`.

Outras referências ao ouvinte removido como mecanismo vigente [nao verificado].

## 9. O acerto dos testes [nao verificado]

**Menu:** tirar a rolagem elimina a corrida demonstrada pelo dado raspado. A regra da interface fecha o popover quando ocorre rolagem fora dele. A função de fechamento devolve o mesmo painel ao `details`, sem limpar o valor dos campos. `app/static/js/popover-acao.js:145-157,196-198`.

Nas quatro trilhas fornecidas, houve um único calendário, o menu fechou, o campo continuou no documento e o texto permaneceu intacto. A falha era de abertura e visibilidade, conforme a asserção composta do teste. `app/core/tests/test_smoke_gaveta_carrega_uma_vez.py:301`.

Uma pessoa que rolar fora do menu também pode fechá-lo. A leitura do código indica que poderá reabri-lo com o texto preservado enquanto o calendário continuar instalado. `app/static/js/popover-acao.js:110-119,145-157,196-198`. A reabertura por gesto humano [nao verificado].

Pelo diff fornecido, a regra de fechamento por rolagem já existia na main. Comparação independente do arquivo com o commit-base [nao verificado]. [nao verificado]

**Fila 3 — console do Situacional.** A igualdade integral da lista de erros continua rigorosa para erros inesperados, mas ficou dependente de exatamente dois eventos de recurso inválido. Os dois inicializadores usam a mesma URL `data:image/gif;base64,@@`, e o coletor acrescenta cada evento `Log.entryAdded` recebido. `app/templates/colaboradores/partials/painel_situacional.html:217,327`, `app/core/tests/smoke_feriado_chromium.js:194-198`, `app/core/tests/test_smoke_gaveta_carrega_uma_vez.py:100,197-200`.

A reutilização do recurso pode tornar essa contagem instável. Variação efetiva entre rodadas [nao verificado]. Esse é o risco mais evidente de nova queda da suíte 

[truncado em 20000 de 22314 caracteres]

## 27/12 08:25 · sessao 97edc34f9e9a · CENTRAL-DE-ACAO-LISTA-F2 · construtor · origem=Code

RESUMO: achado | proximo: Code conferir RED-CERTO, mutantes e suíte | onde: app/chamados/services/lista_resolver_lavrada.py:209

## Entrega B2

Reconstrução integral, comparação anterior ao conserto e publicação atômica construídas sobre a porta de B1. O comando simula por padrão e publica mediante `--apply`. (`app/chamados/management/commands/reconstruir_lista_resolver.py:11-31`)

A conferência estática de sintaxe dos cinco arquivos passou. Execução dos testes em PostgreSQL e dos mutantes [nao verificado]. [nao verificado]

## Decisões

| Decisão | Implementação |
|---|---|
| D-1 | Trava advisory compartilhada entre frota, pessoa e caso. `lista_resolver_lavrada.py:28-38,226-228` |
| D-2 | Transação exterior em `REPEATABLE READ`, com modo explícito de leitura. `lista_resolver_lavrada.py:230-233` |
| D-3 | Invalidação do catálogo na entrada e saída da fotografia. `lista_resolver_lavrada.py:234,259-260` |
| D-4 | HE, resposta e enriquecimento recebem o mesmo instante. `lista_resolver_lavrada.py:74-85` |
| D-5 | Montagem única, enriquecimento e publicação em lotes de 50 pessoas. `lista_resolver_lavrada.py:72-85,185-192` |
| D-6 | Comparação de chaves, duplicidades, campos, versão e completude. `lista_resolver_lavrada.py:128-173` |
| D-7 | Comparação anterior à escrita pela porta existente. `lista_resolver_lavrada.py:245-255` |
| D-8 | Transação única abrangendo todos os lotes, retiradas e controle. `lista_resolver_lavrada.py:230-260` |
| D-9 | Comando manual com simulação, aplicação e recortes. `reconstruir_lista_resolver.py:14-31` |
| D-10 | Carimbo integral registrado no selo de escritores. `app/core/tests/test_contract_escritores_estado.py:34` |

## Simulação

`reconstruir_lista_resolver` apresenta JSON com escopo, versão, instante, duração, contagens por tipo e diferenças por campo. Exemplo ilustrativo, conforme `reconstruir_lista_resolver.py:28-31` e `lista_resolver_lavrada.py:128-173`:

```json
{
  "modo": "SIMULACAO",
  "escopo": "frota",
  "versao": 1,
  "agora": "2026-12-23T15:00:00+00:00",
  "duracao_s": 1.234,
  "vivos": {"chamado": 2, "he": 0},
  "gravados": {"chamado": 2, "he": 0},
  "diferencas": {
    "chamado": {
      "faltantes": 1,
      "excedentes": 1,
      "competencia_mes": 1
    }
  }
}
```

Com `--apply`, as diferenças continuam representando o estado anterior à correção. (`lista_resolver_lavrada.py:245-255`)

## Interrupção da publicação

| Ponto da interrupção | Comportamento previsto pelo código |
|---|---|
| Trava ocupada | Termina com `OCUPADO`. `reconstruir_lista_resolver.py:27` |
| Durante leitura ou comparação | Publicação anterior preservada. `lista_resolver_lavrada.py:230-245` |
| Após escrever o primeiro lote | Rollback da transação integral. `lista_resolver_lavrada.py:185-192,230` |
| Após retirar excedentes | Rollback das inserções, atualizações e retiradas. `lista_resolver_lavrada.py:254` |
| Após gravar o controle, antes do commit | Rollback também do controle. `lista_resolver_lavrada.py:255` | [nao verificado]
| Após o commit | Fotografia integral publicada. Próxima execução compara novamente. `lista_resolver_lavrada.py:230-260` | [nao verificado]

A prova de rollback inclui exceção após o primeiro lote e encerramento do processo publicador por `SIGKILL` antes do segundo. (`app/chamados/tests/test_reconstruir_lista_resolver.py:205-255`). Resultado efetivo [nao verificado].

## RED-CERTO e mutantes

Os trechos abaixo identificam o código construído e as alterações a plantar pelo Code. A mordida efetiva na BASE e a morte dos mutantes estão [nao verificado].

| RED | Motivo esperado do vermelho na BASE | Mutante | Teste | [nao verificado]
|---|---|---|---|
| R-1 | A porta exige pessoa ou caso. BASE `lista_resolver_lavrada.py:141-142` | Interromper a enumeração após o primeiro lote. | `test_reconstruir_lista_resolver.py:52` |
| R-2 | Ausência de publicação integral. BASE `lista_resolver_lavrada.py:134-154` | Retornar quando `lotes` estiver vazio. | `test_reconstruir_lista_resolver.py:72` |
| R-3 | Comando e modo de simulação inexistentes. BASE `lista_resolver_lavrada.py:148-154` | Aplicação por padrão. | `test_reconstruir_lista_resolver.py:82` |
| R-4 | Comparador inexistente. BASE `lista_resolver_lavrada.py:111-123` | Calcular o relatório após reparar. Remover também, em mutante independente, a contagem de duplicidades da fonte. | `test_reconstruir_lista_resolver.py:103` |
| R-5 | Comparação de versão e controle inexistente. BASE `lista_resolver_lavrada.py:126-131` | Suprimir individualmente comparação da versão das linhas, do controle ou validade do carimbo. | `test_reconstruir_lista_resolver.py:128` |
| R-6 | Reconstrução em múltiplos lotes inexistente. BASE `lista_resolver_lavrada.py:150-152` | Usar `READ COMMITTED`. | `test_reconstruir_lista_resolver.py:175` | [nao verificado]
| R-7 | Concorrente integral inexistente. BASE `lista_resolver_lavrada.py:141-142` | Dispensar a trava na frota. | `test_reconstruir_lista_resolver.py:186` |
| R-8 | Concorrente integral inexistente. BASE `lista_resolver_lavrada.py:134-154` | Usar chaves advisory diferentes por modalidade. | `test_reconstruir_lista_resolver.py:196` |
| R-9 | Publicação integral inexistente. BASE `lista_resolver_lavrada.py:150-154` | Confirmar cada lote em transação independente. | `test_reconstruir_lista_resolver.py:205` |
| R-10 | Comparação integral inexistente. BASE `lista_resolver_lavrada.py:69-76` | HE consulta o relógio de parede independentemente. | `test_reconstruir_lista_resolver.py:257` |
| R-11 | Invalidação associada à fotografia inexistente. BASE `lista_resolver_lavrada.py:148-154` | Retirar a invalidação inicial ou a limpeza final, separadamente. | `test_reconstruir_lista_resolver.py:269` |
| R-12 | Comando e recorte por competência inexistentes. BASE `lista_resolver_lavrada.py:134` | Buscar excedentes considerando toda a frota. | `test_reconstruir_lista_resolver.py:312` |

### Trechos para plantar os defeitos

**R-1 — Enumeração**

Código construído (`lista_resolver_lavrada.py:81`):

```python
for inicio in range(0, len(ids), LOTE_PESSOAS):
```

Mutante:

```python
for inicio in range(0, min(len(ids), LOTE_PESSOAS), LOTE_PESSOAS):
```

**R-2 — Frota vazia**

Código construído (`lista_resolver_lavrada.py:254-255`):

```python
_persistir(lotes, existentes)
_garantir_controle(agora, controle, integral=integral)
```

Mutante:

```python
if lotes:
    _persistir(lotes, existentes)
    _garantir_controle(agora, controle, integral=integral)
```

**R-3 — Simulação**

Código construído (`reconstruir_lista_resolver.py:15`):

```python
parser.add_argument('--apply', action='store_true')
```

Mutante:

```python
parser.add_argument('--apply', action='store_true', default=True)
```

**R-4 — Comparação anterior à correção**

Código construído (`lista_resolver_lavrada.py:245`):

```python
resultado = _comparar(lotes, existentes, controle, agora)
```

Mutante, substituir o resultado retornado após a publicação por:

```python
resultado = _comparar(
    lotes, list(CasoResolverLavrado.objects.all()),
    AvisoResolver.objects.filter(chave_evento=CHAVE_CONTROLE).first(),
    agora,
)
```

Para a duplicidade, retirar separadamente a linha de `lista_resolver_lavrada.py:150`:

```python
diferentes[linha.tipo]['duplicadas_fonte'] += 1
```

**R-5 — Versão e carimbo**

Retirar individualmente as verificações construídas em `lista_resolver_lavrada.py:139-142,165-166`:

```python
if linha.versao_lista != VERSAO_LISTA:
    diferentes[linha.tipo]['versao_lista'] += 1
if not _carimbo_valido(linha.lista_lavrada_em, agora):
    diferentes[linha.tipo]['lista_lavrada_em'] += 1
```

```python
if controle.versao_controle != VERSAO_LISTA:
    diferentes['controle']['versao_controle'] += 1
```

**R-6 — Isolamento**

Código construído (`lista_resolver_lavrada.py:233`):

```python
cursor.execute('SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, ' + modo)
```

Mutante:

```python
cursor.execute('SET TRANSACTION ISOLATION LEVEL READ COMMITTED, ' + modo) [nao verificado]
```

**R-7 — Trava integral**

Código construído (`lista_resolver_lavrada.py:226`):

```python
with publicacao_exclusiva() as pegou:
```

Mutante, importando `nullcontext`:

```python
with (publicacao_exclusiva() if individual else nullcontext(True)) as pegou:
```

**R-8 — Chave compartilhada**

Código construído (`lista_resolver_lavrada.py:226`):

```python
with publicacao_exclusiva() as pegou:
```

Mutante:

```python
with publicacao_exclusiva(CHAVE_TRAVA_LISTA + int(individual)) as pegou:
```

Adaptar a aquisição e liberação para receber a chave distinta nas linhas 31 e 38 do mesmo arquivo.

**R-9 — Commit intermediário** [nao verificado]

Código construído (`lista_resolver_lavrada.py:189-190`):

```python
for lote in lotes:
    retirar.difference_update(_gravar_lote(lote, antigas))
```

Mutante, retirar a publicação da transação exterior e substituir o laço por:

```python
for lote in lotes:
    with transaction.atomic():
        retirar.difference_update(_gravar_lote(lote, antigas))
```

A prova interrompe antes da segunda escrita, momento em que esse mutante já teria confirmado a primeira.

**R-10 — Relógio**

Código construído (`lista_resolver_lavrada.py:74`):

```python
he = gestao_he.pendentes_na_central(empresas_visiveis(), hoje=timezone.localdate(agora))
```

Mutante:

```python
he = gestao_he.pendentes_na_central(empresas_visiveis(), hoje=timezone.localdate())
```

**R-11 — Cache**

Retirar separadamente cada chamada construída nas linhas 234 e 260:

```python
invalidar_cache()
```

O teste cobre o catálogo aquecido, a alteração por outro processo e a limpeza tanto no sucesso quanto no erro. (`test_reconstruir_lista_resolver.py:269-310`) [nao verificado]

**R-12 — Alcance**

Código construído (`lista_resolver_lavrada.py:239`):

```python
existentes = list(existentes)
```

Mutante:

```python
existentes = list(CasoResolverLavrado.objects.all())
```

### Idempotência da família

A prova adicional verifica que uma segunda publicação integral conserva os campos de negócio e as PKs, avançando os carimbos. (`app/chamados/tests/test_porta_chamado_e3.py:121-135`)

Mutante correspondente em `lista_resolver_lavrada.py:178`:

```python
linha.pk = None
```

## Contagem do diff

| Arquivo | Adições | Remoções |
|---|---:|---:|
| `app/chamados/services/lista_resolver_lavrada.py:260` | 137 | 31 |
| `app/chamados/management/commands/reconstruir_lista_resolver.py:31` | 31 | 0 |
| `app/chamados/tests/test_reconstruir_lista_resolver.py:329` | 329 | 0 |
| `app/core/tests/test_contract_escritores_estado.py:34` | 2 | 2 |
| `app/chamados/tests/test_porta_chamado_e3.py:121` | 17 | 0 |
| **Total** | **516** | **33** |

Código de produção dentro do apetite, com 168 adições. Testes e selos somam 348 adições, 98 acima da estimativa superior, incluindo as provas de concorrência, encerramento do processo e retomada. [nao verificado]

## Pendências

- RED na BASE pelo motivo correto, mutantes, suíte inteira e execução dos selos [nao verificado]. [nao verificado]
- Atomicidade, trava, isolamento e retomada efetivamente demonstrados no PostgreSQL [nao verificado].
- Duração, memória e igualdade da frota em sombra e produção [nao verificado].
- Declaração manual do comando pela sessão em `app/config/crons.py:843`, exigida pelo contrato `app/chamados/tests/test_contract_crons.py:229-255`.

LEI-AKITA: origem=app/chamados/services/resolver.py:121, testemunha=app/chamados/services/resolver_caso.py:392 e app/ponto/services/gestao_he.py:459, RED=app/chamados/tests/test_reconstruir_lista_resolver.py:52, quem-mais-le=app/chamados/views_resolver.py:251-270, juizes novos=0, padrao=Single Source of Truth.

## 27/12 08:23 · sessao 25589edff9e7 · RETRATO-PDF-CORTA-POR-QUE · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED-CERTO, mutantes e prova na sombra | onde: app/relatorios/tests/test_pdf_quebra_linha.py:63

Construção entregue na cópia do hash `4c39d35902080edc4c76fe3b31244008f16e76a7`. A execução dos REDs permanece [nao verificado].

## Decisões aplicadas [nao verificado]

- **D-1.** Retrato com quebra de Colaborador, Posto, Escala, Por quê e cabeçalhos. `app/folha/views_retrato.py:468-494`
- **D-2.** Depende de permanece `str`, com largura de 43 mm e cor do LED. Selo dos rótulos com contagem de 31 dias. `app/folha/views_retrato.py:482-494` · `app/relatorios/tests/test_pdf_quebra_linha.py:230`
- **D-3.** Férias com nomes completos e `posto.nome`, aproveitando o `select_related` existente. `app/relatorios/services.py:314-315,353-354`
- **D-4.** Férias com as cores vermelho, âmbar e cabeçalho branco em negrito. `app/relatorios/services.py:337-369`
- **D-5.** HE com largura fixa, nome e posto completos, aviso quebrável e TOTAL em negrito. `app/ponto/views.py:855-879`
- **D-6.** Inteligência com quebra das células de nome, empresa e cabeçalhos nas três listas. `app/inteligencia/views.py:565-582,619-637`
- **D-7.** Histórico com valores e rótulos quebráveis nas duas tabelas superiores. Posto pelo nome. `app/relatorios/pdf_chamados.py:65-106`
- **D-8.** Saldo para registro pela sessão no BACKLOG, conforme o censo fornecido. Registro efetivo [nao verificado].
- **D-9.** Função compartilhada extraída e reutilizada pelo relatório de colaboradores. `app/relatorios/pdf_base.py:47-59` · `app/relatorios/views.py:1458-1460`
- **D-10.** Escape único dos caracteres especiais, com quebra explícita entre segmentos dos motivos. `app/relatorios/pdf_base.py:47-59` · `app/folha/views_retrato.py:473-486`
- **D-11.** `splitLongWords=1`, altura automática, `splitInRow=1` e repetição dos cabeçalhos aplicáveis. Selo de paginação com dois registros lógicos. `app/relatorios/pdf_base.py:53-59` · `app/relatorios/tests/test_pdf_quebra_linha.py:198-228`
- **D-12.** Contrato dimensional sobre caracteres extraídos do PDF e associados à célula pelo MCID. `app/relatorios/tests/test_pdf_quebra_linha.py:63-173`

## Larguras das tabelas

Todas as medidas em mm, na ordem original das colunas.

| Tabela | Antes | Depois | Soma antes → depois |
|---|---|---|---:|
| Retrato | 26/68/48/38/60/24 | 43/68/48/38/60/19 | 264 → 276 |
| Férias | 45/32/40/22/15/26 | 85/75/40/22/15/26 | 180 → 263 |
| HE | Automática | 65/29/46/12/22/20/32/25/25 | Automática → 276 |
| Inteligência, faltosos | 90/60/25 | 90/60/25 | 175 → 175 |
| Inteligência, scores | 90/60/25 | 90/60/25 | 175 → 175 |
| Inteligência, férias | 90/55/30 | 90/55/30 | 175 → 175 |
| Histórico, identificação | 35/130 | 35/130 | 165 → 165 |
| Histórico, filtros | 40/125 | 40/125 | 165 → 165 |

Fontes das medidas `app/folha/views_retrato.py:493-494` · `app/relatorios/services.py:362-363` · `app/ponto/views.py:870-871` · `app/inteligencia/views.py:619-637` · `app/relatorios/pdf_chamados.py:77-78,100-101`.

## Conta em produção

Conforme a sonda fornecida no anexo `x_3_conta_em_producao.txt:3-22`.

| PDF | Nome | Posto | Empresa |
|---|---:|---:|---:|
| Retrato, acima da coluna original | 1/560 | 56/216 | — |
| Férias, acima da coluna original | 235/560 | 216/216 | — |
| HE, acima da largura proposta | 1/560 | 51/216 | — |
| Inteligência, cada lista | 0/560 | — | 0/4 |
| Histórico, identificação original | 0/560 | 3/216 | 0/4 |

## REDs entregues

Arquivo `app/relatorios/tests/test_pdf_quebra_linha.py`.

| Selo | Motivo esperado do RED |
|---|---|
| Linha 186 | Invasão de nome e posto no Retrato, incluindo o caso ARCOS DOURADOS |
| Linha 198 | Motivo comprido, dois donos, quebra explícita e paginação |
| Linha 230 | Largura insuficiente de Depende de |
| Linha 245 | Cortes e invasão em Férias, cores das linhas |
| Linha 267 | Cortes, aviso comprido, dimensões e TOTAL da HE |
| Linha 292 | Invasão nas três listas da Inteligência |
| Linha 307 | Invasão na identificação e nos filtros do Histórico |

O instrumento exige a presença das tabelas, integridade textual, quantidade de registros, dimensões, limites horizontais dos glifos e número de passagens auditáveis. `app/relatorios/tests/test_pdf_quebra_linha.py:63-173`

## Defeitos a plantar individualmente

Trechos literais da cura e respectivas substituições para a mutação. Execução e mordida [nao verificado].

| Local | Antes de plantar | Depois de plantar |
|---|---|---|
| Retrato:483 | `celula_texto(_l.get('_nome') or '(cadastro ausente)', _cel)` | `_l.get('_nome') or '(cadastro ausente)'` |
| Retrato:484 | `celula_texto(getattr(_l.get('_posto'), 'nome', '') or '', _cel)` | `getattr(_l.get('_posto'), 'nome', '') or ''` |
| Retrato:486 | `celula_texto(_motivo, _cel)` | `_motivo` |
| Férias:353, célula crua | `celula_texto(p.colaborador.nome or '', estilo)` | `p.colaborador.nome or ''` |
| Férias:353, corte | `p.colaborador.nome or ''` | `(p.colaborador.nome or '')[:32]` |
| Férias:354, corte | `p.colaborador.posto.nome if p.colaborador.posto else '-'` | `(p.colaborador.posto.nome if p.colaborador.posto else '-')[:20]` |
| Férias:354, posto com empresa | `p.colaborador.posto.nome if p.colaborador.posto else '-'` | `str(p.colaborador.posto or '-')` |
| HE:862, célula crua | `celula_texto(c['nome'], cel)` | `c['nome']` |
| HE:862, corte | `c['nome']` | `c['nome'][:34]` |
| HE:863, corte | `c['posto'] or '—'` | `(c['posto'] or '—')[:20]` |
| HE:865, aviso cru | `celula_texto(c['he_rotulo'] or ('%.2f' % c['he_lavrada']), cel)` | `c['he_rotulo'] or ('%.2f' % c['he_lavrada'])` |
| Inteligência:580 | `celula_texto(nome, s_normal), celula_texto(empresa, s_normal)` | `nome, empresa` |
| Histórico:77 | `[[celula_texto(k, rotulo), celula_texto(v, valor)] for k, v in ident_data]` | `ident_data` |
| Histórico:100 | `[[celula_texto(k, rotulo), celula_texto(v, valor)] for k, v in filtros_legivel]` | `filtros_legivel` |
| Histórico:67 | `colab.posto.nome` | `str(colab.posto)` |
| `pdf_base.py:59` | `splitLongWords=1` | `splitLongWords=0` |
| `pdf_base.py:50` | `return s.replace('&', '&amp;').replace('<', '&lt;').replace('>', '&gt;')` | `return s` |
| Retrato:494 | `43 * _mm` | `26 * _mm` |
| HE:870-871 | `Table(dados, repeatRows=1, splitInRow=1, colWidths=[w * _mm for w in (65, 29, 46, 12, 22, 20, 32, 25, 25)])` | `Table(dados, repeatRows=1, splitInRow=1)` |
| Férias:351 | `textColor=cor` | `textColor=colors.black` |
| HE:856 | `fontName='Helvetica-Bold'` | `fontName='Helvetica'` |
| Retrato:493 | `repeatRows=1` | `repeatRows=0` |
| Retrato:493 | `splitInRow=1` | `splitInRow=0` |
| HE:868 | `str(vis['totais']['minutos'])` | `str(vis['totais']['minutos'] + 1)` |
| HE:860 | `for c in vis['colabs']:` | `for c in vis['colabs'][:-1]:` |

Mutantes adicionais de auditoria.

- Suprimir a chamada `registrar_emissao_pdf(...)`, atribuindo `registro = None`. `app/relatorios/pdf_base.py:179-189`
- Introduzir na Inteligência uma chamada a `registrar_emissao_pdf` após `doc.build(story)`. O selo exige uma passagem e zero novos registros auditáveis. `app/inteligencia/views.py:645` · `app/relatorios/tests/test_pdf_quebra_linha.py:145-153`

## Consumidores

- O relatório de colaboradores e o ranking Quem cobrar reutilizam o escape compartilhado. `app/relatorios/views.py:1557,1746`
- Os dois testes consumidores foram ajustados exclusivamente na leitura da representação da célula. `app/folha/tests/test_retrato_pdf.py:382-386` · `app/folha/tests/test_gestao_folha.py:735-739`
- A verificação pública continua consumindo o hash da emissão. `app/chamados/views.py:1290-1327` · `app/relatorios/pdf_base.py:176-201`

## Contagem do diff

| Classe | Adições | Remoções | Total |
|---|---:|---:|---:|
| Produto | 81 | 43 | 124 |
| Testes | 341 | 4 | 345 | [nao verificado]

Os dez arquivos da lista fechada compõem o diff. O arquivo novo tem 333 linhas.

**Verificação estática:** análise de sintaxe Python dos dez arquivos e `git diff --check` sem erros.

**Pendente:** execução dos REDs, mutantes, testes obrigatórios, suíte, imagem mascarada da sombra e verificação efetiva da geometria. O Python disponível na cópia não possui ReportLab instalado. [nao verificado] [nao verificado]

O posto de origem foi incluído no selo. Para o maior comprimento informado pela sonda, foi utilizado um posto sintético de 47 caracteres. Identidade do posto efetivamente mais comprido e competência do incidente [nao verificado].

LEI-AKITA: origem=app/relatorios/pdf_base.py:53, testemunha=portas existentes dos cinco PDFs, RED=app/relatorios/tests/test_pdf_quebra_linha.py:63, quem-mais-le=app/relatorios/views.py:1557,1746, juizes novos=0, padrao=contratos estruturais

## 27/12 08:20 · sessao 2277fff6c3f4 · - · - · origem=Ronald (tmux)

Censo dos atos 32–41 enviado à sessão, incluindo portas, transações, efeitos diretos e indiretos, ampliação de alcance, candidatos a RED e relógio.

Achados principais:

- Nota pura, recusa de proposta e obsolescência de alerta GPS dispensam avisos próprios. `app/chamados/services/nota.py:75-123`, `app/escala/services/propositor.py:693-720`, `app/chamados/services/resolver_caso.py:172-180,278-294`.
- Chegada e exibição alteram uma coluna da Resolver, cuja leitura permanece na origem pela referência já projetada. `app/templates/chamados/resolver.html:73`, `app/chamados/services/pergunta_no_aparelho.py:59-87`, `app/chamados/services/lista_resolver_lavrada.py:94-99`.
- Régua influencia a emissão e a transição de chamados. A atualização isolada da régua não demonstrou mudança direta da projeção. `app/escala/regua_defesa.py:675-724`, `app/chamados/models.py:1353-1402`.
- Alterações de empresa, cobertura de ausência e feriado exigem alcance dos fatos antigos e novos. `app/chamados/services/resolver.py:63-81`, `app/ponto/turnos.py:2616-2628`, `app/core/signals.py:15-43`.
- Além da meia-noite e das competências, o instante de fim do turno pode mudar C6 sem escrita. `app/escala/servico_jornada.py:385-389`, `app/chamados/juizes.py:1690-1704`.
- A publicação individual B1 ainda consulta o universo integral antes de recortar pessoas. `app/chamados/services/lista_resolver_lavrada.py:69-76`, `app/chamados/services/resolver.py:121-131`.

Nenhum arquivo alterado. Execução dos REDs e comportamento em produção [nao verificado].

## 27/12 08:20 · sessao 6d0d50168282 · - · - · origem=Ronald (tmux)

Censo 16–31 enviado ao agente principal, incluindo portas, transações, alcance, REDs propostos, exclusões justificadas e choques de arquivo.

Achados que exigem atenção na construção:

- O modelo de aviso contém `posto_id` e `praca_id`, mas a restrição de escopo não admite posto ou praça diretamente. `app/chamados/models.py:5747–5756,5788–5794`.
- As portas de cadastro, vínculo, agenda, tranca e TXT possuem caminhos sem transação própria. O aviso exige transação mínima envolvendo a escrita original e seu ponto de retorno. `app/colaboradores/services/colaborador.py:126–208`, `app/colaboradores/services/vinculo.py:1065–1093`, `app/escala/services/agenda.py:11–43`, `app/ponto/services/fechamento.py:1784–1840`, `app/folha/models.py:173–219`.
- Supervisão do posto e aprovação mensal dispensam aviso novo. Seus campos não compõem a projeção e o K10 consulta entrega ou pagamento externo. `app/chamados/services/resolver.py:230–237`, `app/chamados/services/lista_resolver_lavrada.py:79–102`, `app/folha/services/competencia_paga.py:30–65`.
- O desligamento não retira automaticamente HE ainda presente no retrato. A publicação acompanha a fonte viva, a decisão vigente e a próxima relavra. `app/ponto/services/he_pendente_lavrado.py:156`, `app/ponto/services/gestao_he.py:61–67,428–435`.

Nenhum arquivo alterado. Execução das provas e dados de produção [nao verificado].

## 27/12 08:19 · sessao 19670308bbf0 · - · - · origem=Ronald (tmux)

Censo dos atos 1–15 concluído e enviado à sessão principal.

Achados decisivos:

- A batida já aciona o julgamento pelo sinal existente. O aviso deve aproveitar o julgamento e o nascimento do chamado, conforme `app/ponto/signals.py:97-139,168-176`.
- Os eventos existentes cobrem somente veredito e ata. Regenerações de grade exigem cobertura adicional dentro da transação que efetivamente escreve. `app/ponto/portas/celula.py:367-405,1723-1804`.
- A gravação composta de decisões de pergunta usa `bulk_create`, tornando insuficiente um produtor baseado exclusivamente em `post_save`. `app/chamados/models.py:5303-5364`.
- O consumidor precisa agrupar pessoas antes da montagem, pois mesmo o escritor individual atual obtém inicialmente o universo integral. `app/chamados/services/lista_resolver_lavrada.py:69-76`, `app/chamados/services/resolver.py:121-130`.
- Nota exclusivamente textual pertence à gaveta. Sua eventual fusão de contexto fica coberta pelo ato 8. `app/chamados/services/nota.py:75-113`, `app/chamados/services/resolver_caso.py:342-350,428-448`.

Nenhuma alteração solicitada ao filesystem. Testes, vazão e comportamento transacional observado em produção [nao verificado]. [nao verificado]

## 27/12 08:07 · sessao a852c6848e9d · COPILOTO-CONVERSA-POR-SESSAO · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED, mutantes e suite | onde: app/core/views_ia.py:935

- **C-7:** derivação única da marca, enviada pelo navegador e validada na porta com `constant_time_compare`. `app/core/ia_acoes.py:72`, `app/core/views_ia.py:935`, `app/templates/core/_copiloto.html:195`.
- **C-8:** troca ou remoção do guardado limpa a aba antiga e invalida respostas pendentes. `app/templates/core/_copiloto.html:156`.
- **C-9:** a tela de entrada apaga exclusivamente as duas chaves do copiloto. `app/templates/login.html:152`.
- **C-10:** reaproveitamento das permissões já consultadas pelo predicado existente. Teste de contagem preservado. `app/colaboradores/mixins.py:322`, `app/core/tests/test_copiloto_conversa_por_sessao.py:170`.

### Defeitos a plantar

| Mutante | Trecho correto → defeituoso | RED esperado |
|---|---|---|
| M1 — Ignorar marca | `if marca and constant_time_compare(marca, request.POST.get('marca', '')) else []` → remover a condição | `test_porta_so_repassa_historico_da_marca_atual`, linha 120 |
| M2 — Aceitar marca vazia | `if marca and constant_time_compare` → `if constant_time_compare` | Mesmo teste, caso da marca vazia, linha 142 | [nao verificado]
| M3 — Omitir marca no envio | `fd.append('marca',MARCA);` → remover | `test_aba_velha_nao_envia_nem_sobrescreve`, linha 99 |
| M4 — Ignorar evento | `window.addEventListener('storage',function(e){if(e.key===CHAVE\|\|e.key===null)conferir();});` → remover | `test_evento_storage_limpa_aba_velha_e_descarta_resposta_em_voo`, linha 109 |
| M5 — Desenhar resposta atrasada | `.then(function(d){if(conferir()===vez)bolha(` → `.then(function(d){bolha(` | Mesmo teste, linha 114 | [nao verificado]
| M6 — Omitir limpeza | `try{localStorage.removeItem('hxIaFio');localStorage.removeItem('hxIaAberto');}catch(e){}` → remover | `test_sair_limpa_so_as_chaves_do_copiloto`, linha 145 |
| M7 — Apagar armazenamento inteiro | Mesmo trecho de M6 → `try{localStorage.clear();}catch(e){}` | Mesmo teste, linha 154 | [nao verificado]

Todos os RED acima estão em `app/core/tests/test_copiloto_conversa_por_sessao.py`. Resultado da execução [nao verificado].

### Censo e contagem

- Leitores da marca — `estado_ia` e `ia_perguntar`. `app/core/context_processors_ia.py:33`, `app/core/views_ia.py:930`.
- Leitores do guardado — `guardar`, `restaurar` e `enviar`. `app/templates/core/_copiloto.html:163`, `:174`, `:190`.
- Diff restrito aos seis arquivos autorizados.

| Categoria | Inserções | Remoções | Saldo |
|---|---:|---:|---:|
| Produto | 31 | 16 | +15 |
| Teste | 59 | 5 | +54 | [nao verificado]

Das 31 inserções de produto, quatro correspondem à derivação transferida e duas são linhas em branco. São 25 linhas novas de produto nesse critério.

Conferência estática Python por AST e `git diff --check` concluídas. Node indisponível no ambiente. RED, mutantes, consultas efetivas e suite [nao verificado], pendentes de certificação pelo Code. [nao verificado]

LEI-AKITA: origem=app/core/ia_acoes.py:72, testemunha=app/core/views_ia.py:935, RED=app/core/tests/test_copiloto_conversa_por_sessao.py:99, quem-mais-le=app/core/context_processors_ia.py:33 e app/templates/core/_copiloto.html:139, juizes novos=0, padrao=Single Source of Truth.

## 27/12 08:03 · sessao 4bf4e9b7bb22 · CENTRAL-DE-ACAO-LISTA-F2 · construtor · origem=Code

RESUMO: achado | proximo: Code conferir RED-CERTO, mutantes e suíte | onde: app/chamados/services/lista_resolver_lavrada.py:134

## Entrega B1

Construção entregue na cópia, sobre o HEAD conferido `c3c727e95a904ca64059f86c3196efcdc801af0e`. A migration cria duas tabelas e o escritor publica individualmente pela fonte comum. (`app/chamados/migrations/0063_lista_resolver.py:8`, `app/chamados/services/lista_resolver_lavrada.py:134`)

A validação estática confirmou a sintaxe dos 11 arquivos e a correspondência entre modelos, campos, restrições e índices da migration. Execução PostgreSQL, REDs, mutantes e suíte [nao verificado]. [nao verificado]

## Decisões

| Decisão | Implementação |
|---|---|
| D-1 | `CasoResolverLavrado` com referências escalares, sem FK física. `app/chamados/models.py:5625-5652` |
| D-2 | Unicidades condicionais e restrições de domínio e nulabilidade. `app/chamados/models.py:5656-5683` |
| D-3 | Seis índices de recorte dos casos, além das unicidades. `app/chamados/models.py:5685-5692` |
| D-4 | `AvisoResolver`, UUID por ocorrência e enumeração dos 41 atos. `app/chamados/models.py:5695-5765` |
| D-5 | Controle singleton com UUID zero, inicialmente incompleto. `app/chamados/services/lista_resolver_lavrada.py:126-131` |
| D-6 | Índices parciais e retenção contratual de sete dias após confirmação. `app/chamados/models.py:5695-5701,5800-5815` |
| D-7 | Montagem comum anterior à redução dos entregues a contadores. `app/chamados/services/resolver.py:121-168` |
| D-8 | Universo integral, empresas visíveis e HE no dia local recebido. `app/chamados/services/lista_resolver_lavrada.py:69-76` |
| D-9 | Referência e instante da resposta vencedora pela composta. `app/chamados/services/resolver.py:198-219` |
| D-10 | Pergunta padrão e identificação do ramo da frase no apresentador compartilhado. `app/chamados/services/resolver_caso.py:151-180,428-441` |
| D-11 | Fechamento dos alcances atuais e anteriores, seguido da substituição individual. `app/chamados/services/lista_resolver_lavrada.py:38-66,111-123` |
| D-12 | Trava advisory de sessão por schema, transação própria em `REPEATABLE READ` e liberação em `finally`. `app/chamados/services/lista_resolver_lavrada.py:25-35,134-154` |
| D-13 | `VERSAO_LISTA = 1`, `ESCRITORES`, `FAMILIA_DE`, `PORTAS` e referências às provas na matriz. `app/chamados/services/lista_resolver_lavrada.py:18,100-101`, `app/core/tests/test_contract_escritores_estado.py:15-35`, `app/core/portas.py:73,248-250`, `app/core/contratos_estruturais.py:501-509` |
| D-14 | Inventário explícito das referências, carimbos, códigos e frase calculada na máscara. `bin/sombra_regras_pessoais.py:168-186` |

## Migration

### CasoResolverLavrado

Colunas criadas em `app/chamados/migrations/0063_lista_resolver.py:11-36`.

| Grupo | Colunas |
|---|---|
| Identidade | `id`, `tipo`, `chamado_id`, `colaborador_id`, `empresa_id` |
| Localização | `posto_id`, `praca_id` |
| Classificação | `verbo`, `lado`, `motivo` |
| Tempo | `dia_fato`, `dia`, `abertura`, `competencia_mes`, `competencia_ano` |
| Folha e HE | `folha_paga`, `minutos_he`, `estado_he` |
| Perguntas | `resposta_pergunta_id`, `resposta_em`, `pergunta_exibida_id` |
| Frase | `frase_calculada`, `frase_origem`, `frase_ausencia_id` |
| Fotografia | `versao_lista`, `lista_lavrada_em` |

**Restrições**

| Nome | Impede | Onde |
|---|---|---|
| `resolver_chamado_unico` | Duplicação do chamado original | Migration:40-41 |
| `resolver_he_unica` | Duplicação da HE no mesmo recorte completo | Migration:42-43 |
| `resolver_donos` | Identidades inválidas de pessoa e empresa | Migration:44-45 |
| `resolver_competencia` | Competência parcial ou mês inválido | Migration:46-49 |
| `resolver_tipo_campos` | Mistura de tipos, verbos, lados e campos obrigatórios | Migration:50-59 |
| `resolver_resposta_par` | Referência de resposta sem instante ou vice-versa | Migration:60-62 |
| `resolver_frase_ramo` | Coexistência de frase calculada com ramo de leitura da origem | Migration:63-67 |

**Índices** em `app/chamados/migrations/0063_lista_resolver.py:70-75`.

- Pessoa/dia.
- Lado/dia/pessoa.
- Empresa/lado/dia.
- Posto/dia.
- Praça/dia.
- Empresa/ano/mês da competência.

### AvisoResolver

Colunas criadas em `app/chamados/migrations/0063_lista_resolver.py:82-144`.

| Grupo | Colunas |
|---|---|
| Evento | `id`, `chave_evento`, `tipo_ato`, `escopo` |
| Referências | `chamado_id`, `pergunta_id`, `colaborador_id`, `empresa_id`, `posto_id`, `praca_id` |
| Recorte | `dia`, `competencia_mes`, `competencia_ano` |
| Processamento | `criado_em`, `aviso_estado`, `aviso_tentativas`, `aviso_tentado_em`, `aviso_erro`, `aviso_confirmado_em` |
| Controle | `versao_controle`, `reconstrucao_integral_em` |

**Restrições**

| Nome | Impede | Onde |
|---|---|---|
| Unicidade de `chave_evento` | Duplicação da ocorrência | Migration:83 |
| `aviso_resolver_identidade` | Segundo controle, ato fora de 1–41 e mistura entre controle e evento | Migration:148-161 |
| `aviso_resolver_comp` | Competência parcial ou inválida | Migration:162-165 |
| `aviso_resolver_escopo` | Escopo sem referências obrigatórias | Migration:166-173 |
| `aviso_resolver_confirmacao` | Confirmação sem instante ou instante sem confirmação | Migration:174-177 |
| `aviso_resolver_erro` | Código de erro fora do vocabulário fechado | Migration:178-180 |

Índices parciais de pendentes por criação/PK, pessoa/criação, empresa/competência, confirmados por confirmação e falhas por estado. (`app/chamados/migrations/0063_lista_resolver.py:183-191`)

## RED-CERTO

As razões abaixo foram obtidas por leitura da BASE e do código construído. A mordida efetiva no PostgreSQL e a execução dos mutantes estão [nao verificado].

| RED | Por que cai na BASE | Mutante a plantar | Teste novo | [nao verificado]
|---|---|---|---|
| R-1 | Pago reduzido a contador. `resolver.py:139-143` na BASE | Descartar entregues antes da publicação | `test_lista_resolver_lavrada.py:49` |
| R-2 | Chave HE apresentada contém só o dia. `resolver.py:77-79` | Retirar empresa, mês ou ano da chave condicional, individualmente | `test_lista_resolver_lavrada.py:65` |
| R-3 | Inexistência das novas restrições na BASE | Remover cada unicidade ou restrição correspondente separadamente | `test_lista_resolver_lavrada.py:92` |
| R-4 | Inexistência da projeção separando dia e competência. `resolver.py:82-89` | Derivar competência pelo dia apresentado | `test_lista_resolver_lavrada.py:116` |
| R-5 | `com_resposta` perde a PK vencedora. `resolver.py:195-205` na BASE | Eleger pela coluna crua `respondida_em` ou retirar o desempate por PK | `test_lista_resolver_lavrada.py:127` |
| R-6 | Enriquecimento perde a pergunta escolhida. `resolver_caso.py:407-433` na BASE | Escolher a primeira pergunta cronológica | `test_lista_resolver_lavrada.py:144` |
| R-7 | Inexistência da forma persistível da frase. `resolver_caso.py:151-169` | Ignorar presença de batida ou aceitar batida de outra pessoa | `test_lista_resolver_lavrada.py:157` |
| R-8 | Frases e resposta carregam textos livres na apresentação. `resolver_caso.py:151-169`, `resolver.py:195-204` na BASE | Persistir cada um dos quatro textos protegidos | `test_lista_resolver_lavrada.py:171` |
| R-9 | Escritor individual inexistente na BASE | Retirar a exclusão dos casos excedentes ou a identidade anterior do alcance | `test_lista_resolver_lavrada.py:195` |
| R-10 | Publicação por caso inexistente na BASE | Limitar o universo da partição ao chamado solicitado | `test_lista_resolver_lavrada.py:220` |
| R-11 | Controle e avisos inexistentes na BASE | Marcar controle completo na operação individual ou liberar segunda identidade de controle | `test_lista_resolver_lavrada.py:240` |
| R-12 | Entidades e prova da porta inexistentes na BASE | Enriquecer todos os casos na GET ou retirar entidade de `FAMILIA_DE` | `test_lista_resolver_lavrada.py:265`, `test_porta_chamado_e3.py:122` |

Duas provas complementares foram escritas.

- HE efetivamente lavrada que sai após decisão vigente. O mutante é ignorar a decisão na seleção. `app/chamados/tests/test_lista_resolver_lavrada.py:81`.
- Duas aplicações com a mesma fotografia conservam linhas, PKs e controle. O mutante é substituir por inserções que alteram a identidade física. `app/chamados/tests/test_porta_chamado_e3.py:103-118`.

### Trechos literais da cura

**Identidade dos entregues, R-1**

Antes (`resolver.py:141-142`, BASE)

```python
entregues = Counter(c['lado'] for c in casos if c['chamado'].pk in pagos)
vivos = [c for c in casos if c['chamado'].pk not in pagos] + no_recorte(he, entradas, empresa)
```

Depois (`app/chamados/services/resolver.py:146-149`)

```python
for c in casos:
    c['verbo'] = verbos[c['chamado'].pk]
    c['folha_paga'] = c['chamado'].pk in pagos
```

**Identidade HE, R-2 e R-3**

Antes, a chave de apresentação.

```python
chave=f'he{dia.isoformat()}'
```

Depois (`app/chamados/services/lista_resolver_lavrada.py:105-108`)

```python
return 'he', linha.empresa_id, linha.competencia_ano, linha.competencia_mes, linha.colaborador_id, linha.dia
```

**Dia e competência, R-4**

Depois, a origem da competência e do dia é preservada separadamente. (`app/chamados/services/lista_resolver_lavrada.py:89-90`)

```python
dia_fato=caso.get('dia_do_fato'), dia=caso['dia'], abertura=caso['abertura'],
competencia_mes=comp.mes if comp else None, competencia_ano=comp.ano if comp else None,
```

**Última resposta, R-5**

Antes (`resolver.py:195`, BASE)

```python
c['resposta_em'] = resposta[0][0] if resposta else None
```

Depois (`app/chamados/services/resolver.py:218-219`)

```python
c['resposta_em'] = resposta[0][0] if resposta else None
c['resposta_pergunta_id'] = resposta[0][1] if resposta else None
```

**Pergunta exibida e frase, R-6 a R-8**

Depois (`app/chamados/services/resolver_caso.py:156-158,428`)

```python
referencias.update({'frase_origem': origem, 'frase_ausencia_id': ausencia_id,
                    'frase_calculada': frase if origem is None else None})
```

```python
referencias = {'pergunta_exibida_id': aberta.pk if aberta else None}
```

**Substituição e alcance, R-9 e R-10**

Depois (`app/chamados/services/lista_resolver_lavrada.py:117-123,150-152`)

```python
linha.pk = antigas.pop(chave_caso(linha), None)
```

```python
CasoResolverLavrado.objects.filter(pk__in=antigas.values()).delete()
```

```python
pessoas = _alcances(colaborador_id, chamado_id)
casos = fonte_lista_resolver(agora=agora, pessoas=pessoas)
```

**Controle incompleto, R-11**

Depois (`app/chamados/services/lista_resolver_lavrada.py:129-131`)

```python
controle.versao_controle = VERSAO_LISTA
controle.aviso_estado = 'controle_incompleto'
controle.save(force_insert=True)
```

**Escritor único, R-12**

Depois (`app/core/portas.py:249-250`)

```python
'CasoResolverLavrado': ('chamados/services/lista_resolver_lavrada.py',),
'AvisoResolver': ('chamados/services/lista_resolver_lavrada.py',),
```

## Sigilo

| Possível entrada de texto livre | Proteção na publicação |
|---|---|
| Assunto ou título | Ramo `assunto`, com frase calculada nula |
| Resposta do colaborador | Somente PK e instante |
| Rótulo de ausência | Ramo `ausencia`, com referência validada |
| `hora_tentativa` | Ramo `excecao`, com frase calculada nula |
| Mensagem de erro do aviso | Campo restrito a códigos fechados |

Autoridades e armazenamento em `app/chamados/services/resolver_caso.py:151-180`, `app/chamados/services/lista_resolver_lavrada.py:79-102`, `app/chamados/models.py:5797-5799`. Prova por marcadores em `app/chamados/tests/test_lista_resolver_lavrada.py:171-193`.

## Contagem do diff

Contagem estática da cópia, após conferir HEAD e caminhos modificados.

| Arquivo | Adições | Remoções |
|---|---:|---:|
| `app/chamados/models.py` | 191 | 0 |
| `app/chamados/migrations/0063_lista_resolver.py` | 195 | 0 |
| `app/chamados/services/resolver.py` | 29 | 7 |
| `app/chamados/services/resolver_caso.py` | 24 | 11 |
| `app/chamados/services/lista_resolver_lavrada.py` | 154 | 0 |
| `app/chamados/tests/test_lista_resolver_lavrada.py` | 280 | 0 |
| `app/chamados/tests/test_porta_chamado_e3.py` | 31 | 1 |
| `app/core/portas.py` | 4 | 0 |
| `app/core/contratos_estruturais.py` | 4 | 1 |
| `app/core/tests/test_contract_escritores_estado.py` | 21 | 0 |
| `bin/sombra_regras_pessoais.py` | 20 | 0 |
| **Total** | **953** | **20** |

Código e declarações somam 642 adições. Testes comportamentais somam 311 adições, 11 acima da estimativa superior do apetite. [nao verificado]

## Pendências de verificação

- Motivo efetivo de cada RED, mutantes mortos, suíte inteira e censo estrutural executado [nao verificado]. [nao verificado]
- DDL e restrições no PostgreSQL, concorrência real, máscara em sombra e desempenho [nao verificado].
- Igualdade caso a caso com a frota de produção [nao verificado].
- Reconstrução integral, comparação e isolamento do cache de catálogo pertencem ao B2, conforme o dossiê fornecido.

**CASO-DE-ORIGEM** — a prova reúne dois chamados acionáveis e um entregue, conserva suas identidades e verifica a HE por recorte. (`app/chamados/tests/test_lista_resolver_lavrada.py:49-90`)

LEI-AKITA: origem=app/chamados/services/resolver.py:121, testemunha=app/chamados/services/resolver_caso.py:151 e app/chamados/services/resolver.py:198, RED=app/chamados/tests/test_lista_resolver_lavrada.py:49, quem-mais-le=app/chamados/views_resolver.py:251-270, juizes novos=0, padrao=Single Source of Truth.

## 27/12 07:59 · sessao 78d452fa1337 · CENTRAL-DE-ACAO-LISTA · construtor · origem=Code

RESUMO: verde | proximo: Code certificar RED-CERTO, mutantes e suite | onde: app/templates/chamados/resolver.html:7

### Decisões implementadas

- **E-1.** Símbolo dentro de `#espera-resolver`, com aviso textual imediato e `aria-hidden` no complemento visual. `app/templates/chamados/resolver.html:55`
- **E-2.** SVG inline, `currentColor`, `title` e tokens da casa. `app/templates/chamados/resolver.html:9,56`
- **E-3.** Atraso de 300 ms e esmaecimento por CSS. `app/templates/chamados/resolver.html:14`
- **E-4.** Centro da interseção visível, recalculado na rolagem e no redimensionamento. Centro da janela para lista vazia ou fora da área visível. `app/templates/chamados/partials/_js_resolver.html:23`
- **E-5.** Movimento reduzido desliga a rotação. `app/templates/chamados/resolver.html:20`
- **E-6.** Encerramento pelo indicador existente, inclusive em erro. `app/templates/chamados/partials/_js_resolver.html:44,185,192`
- **E-7.** Abrangência das navegações explícitas pelo ciclo existente. `app/templates/chamados/partials/_js_resolver.html:128,199,216`
- **T-1.** Horários posicionais passam a ser exibidos como “sem horário previsto”, preservando as marcações. `app/chamados/services/resolver.py:279`, `app/templates/chamados/partials/_resolver_pessoa.html:116`
- **T-2.** Quantidade de batidas obtida pela autoridade do chamado. `app/chamados/services/resolver_caso.py:176`, `app/chamados/services/acoes_chamado.py:294`

### REDs escritos

Motivos esperados de falha na BASE, por leitura estática.

| RED | Motivo |
|---|---|
| R1 | Ausência do símbolo, atraso e posicionamento. `app/core/tests/test_smoke_resolver_espera.py:63` |
| R2 | Ausência do componente visual com atraso verificável. `app/core/tests/test_smoke_resolver_espera.py:84` |
| R3 | Ausência do símbolo durante as duas falhas retidas. `app/core/tests/test_smoke_resolver_espera.py:101` |
| R4 | Ausência do símbolo nas demais navegações. `app/core/tests/test_smoke_resolver_espera.py:117` |
| R5 | Rótulos posicionais aparecem no campo previsto, inclusive em HE. `app/chamados/tests/test_resolver.py:539`, `app/chamados/tests/test_resolver_decide.py:621` |
| R6 | Botão singular para chamado com oito batidas distintas. `app/chamados/tests/test_resolver_decide.py:81`, `app/core/tests/test_smoke_resolver_espera.py:148` |

### Mutantes para o certificador

**1. Tirar o desligamento** — `app/templates/chamados/partials/_js_resolver.html:44`

Antes:

```js
indicador.hidden = !ativo;
```

Depois:

```js
if (ativo) indicador.hidden = false;
```

Cai R3, pela permanência do indicador após erro.

**2. Zerar o atraso** — `app/templates/chamados/resolver.html:14`

Antes:

```css
animation:resolver-espera-aparecer 0s .3s forwards;
```

Depois:

```css
animation:resolver-espera-aparecer 0s 0s forwards;
```

Caem R1 e R2, pela quebra da condição de atraso de 300 ms.

**3. Centralizar na tabela inteira** — `app/templates/chamados/partials/_js_resolver.html:33`

Antes:

```js
simbolo.style.top = (x1 < x2 && y1 < y2 && caixa.querySelector('[data-pessoa]') ?
  (y1 + y2) / 2 : innerHeight / 2) - origem.top + 'px';
```

Depois:

```js
const tabela = caixa.querySelector('table').getBoundingClientRect();
simbolo.style.top = (tabela.top + tabela.bottom) / 2 - origem.top + 'px';
```

Cai R1, pela geometria incorreta.

**4. Retirar o recálculo na rolagem** — `app/templates/chamados/partials/_js_resolver.html:36`

Antes:

```js
window.addEventListener('scroll', posicionarEspera, true);
```

Depois: remover essa linha.

Cai R1, pelo centro incorreto depois de rolar e cortar a caixa pela janela.

**5. Contar ocorrências repetidas** — `app/chamados/services/resolver_caso.py:176`

Antes:

```python
quantidade = len(acoes_chamado._batidas_do_chamado(chamado))
```

Depois:

```python
quantidade = 1 + len((chamado.contexto_json or {}).get('ocorrencias') or [])
```

Cai R6, pela quantidade incorreta.

**6. Exibir o rótulo posicional** — `app/chamados/services/resolver.py:283`

Antes:

```python
'previsto': c['hora_prevista'] if _tem_hora(c['hora_prevista']) else '',
```

Depois:

```python
'previsto': c['hora_prevista'],
```

Cai R5, inclusive na prova de HE.

### Diff e verificações

- Código: **45 adições, 4 remoções**, total de 49 linhas de diff.
- Testes: **220 adições**. [nao verificado]
- Oito arquivos alterados, incluindo o smoke novo. Dentro dos tetos e da lista autorizada.
- `git diff --check` passou. AST dos cinco arquivos Python passou. [nao verificado]
- BASE confirmada em `c3c727e95a904ca64059f86c3196efcdc801af0e`.

### Quem mais lê

- Relógio: a gaveta e o enriquecimento das pontas de HE. `app/templates/chamados/partials/_resolver_pessoa.html:114`, `app/chamados/services/resolver_he.py:69`.
- Rótulo GPS: os formulários da gaveta e os testes de decisão. `app/templates/chamados/partials/_resolver_pessoa.html:147`, `app/chamados/tests/test_resolver_decide.py:519`. O texto do fio legado tem escritor próprio em `app/templates/chamados/partials/modal_fio.html:559`.

A referência efetiva do predicado horário é `app/ponto/propositor.py:24`. A materialização possui conversor local em `app/chamados/services/materializacao.py:561`. Reutilizei `_tem_hora`.

### Pendente de certificação

REDs, mutantes, suite e navegador [nao verificado], por restrição expressa do brief. Verificação sintática JavaScript [nao verificado], por ausência de Node no ambiente. Registro da espera futura na etapa 3 da Central e na gaveta comum cabe à sessão, conforme aval x_1. [nao verificado]

**LEI-AKITA:** origem=app/templates/chamados/partials/_js_resolver.html:39, testemunha=app/ponto/propositor.py:24 e app/chamados/services/acoes_chamado.py:294, RED=R1–R6 acima, quem-mais-le=app/chamados/services/resolver_he.py:69 e app/templates/chamados/partials/_resolver_pessoa.html:114, juizes novos=0, padrao=Single Source of Truth.

## 27/12 07:55 · sessao 6698afa1be2b · COPILOTO-CONVERSA-POR-SESSAO · verificador · origem=Code

RESUMO: bloqueia 5 | fila 2 | commit c4e7fa5c207165b1d09b7e6c50d474cda22720c0 | proximo: devolver ao construtor | onde: app/templates/core/_copiloto.html:188

## Bloqueios

**B1 — A aba antiga continua mostrando a conversa de outra conta.**

- `restaurar()` copia o histórico para o DOM. A troca da marca no armazenamento não limpa as bolhas já desenhadas. `app/templates/core/_copiloto.html:166-181`
- Uma resposta atrasada continua aparecendo na aba antiga, mesmo quando `guardar()` recusa sua persistência. `app/templates/core/_copiloto.html:157-160,199-202`
- O teste verifica o armazenamento e a tela da conta nova, mas não verifica se a tela antiga ainda contém o segredo. `app/core/tests/test_copiloto_conversa_por_sessao.py:96-101`

**Bloqueia:** exposição de texto entre contas e descumprimento de C-4. `app/templates/core/_copiloto.html:166-181`

**Menor correção:** invalidar o painel antigo, limpar texto e campo de entrada, descartar respostas pendentes quando sua sessão perder validade.

**B2 — Uma pergunta pode transportar histórico de uma autorização anterior.**

- A comparação é entre duas marcas locais: a do HTML antigo e a do armazenamento. Nenhuma delas consulta a sessão atualmente autenticada. `app/templates/core/_copiloto.html:138-145,188-195`
- Se alguém perder `ver_ausencias`, conservar outra ação da IA e continuar na mesma página, ambas as marcas locais continuam iguais. O histórico anterior segue no POST. `app/core/context_processors_ia.py:34-38`, `app/templates/core/_copiloto.html:185-195`
- A troca de conta também pode ocorrer pelo Django Admin, cuja entrada está fora do template que descarta o histórico. A aba antiga usa o cookie CSRF disponível no momento do envio. `app/config/urls.py:24`, `app/templates/core/_copiloto.html:193-196`
- O servidor exige alguma permissão da IA, mas aceita o histórico recebido sem conferir sua origem, sua sessão ou suas permissões. `app/core/views_ia.py:69-85,879-889,931-933`

**Bloqueia:** C-5 depende de uma nova página já ter atualizado o armazenamento. O caminho de transporte permanece aberto. `app/templates/core/_copiloto.html:149-157,188-195`

**Menor correção:** transportar a marca junto do histórico e validá-la na porta do servidor pela mesma derivação usada no contexto. Exige ampliar os arquivos autorizados pelo contrato.

**B3 — Uma página desatualizada pode apagar a conversa da sessão atual.**

- A inicialização interpreta toda marca diferente como autorização para sobrescrever o guardado. `app/templates/core/_copiloto.html:149-152`
- Sequência possível pelo código: uma página de A demora a executar seu script, B entra e começa uma conversa, o script de A executa e substitui o histórico de B por uma lista vazia com a marca de A. `app/templates/core/_copiloto.html:138-152`
- O middleware de produção impede cache HTTP de HTML. O `pageshow` do PWA também pede recarga quando há restauração pelo BFCache. `app/core/middleware.py:202-212`, `app/config/settings/saas.py:72`, `app/static/pwa.js:431`
- O service worker usa rede primeiro na navegação, mas admite retorno de HTML do cache quando a rede falha. O ramo de GET não navegacional da raiz grava respostas no cache sem verificar seu conteúdo ou o usuário. `app/static/sw.js:30-49,67-79`. Existência efetiva de HTML administrativo nesse cache [nao verificado].

**Bloqueia:** regressão por perda da conversa atual e violação de C-5. `app/templates/core/_copiloto.html:149-152`

**Menor correção:** confirmar a atualidade do documento antes de inicializar ou substituir o histórico.

**B4 — Logout e casca do colaborador deixam o texto anterior no navegador.**

- O logout encerra a sessão e redireciona para o login. A limpeza está exclusivamente no componente do copiloto. `app/core/views.py:82-87`, `app/templates/core/_copiloto.html:149-152`
- `login.html` é servido diretamente. A casca `base_app.html` também fica fora do grafo de inclusão do copiloto. `app/core/views.py:79`, `app/core/tests/test_selo_copiloto_so_na_casca_admin.py:35-40`
- Há caminhos reais que selecionam essa casca, inclusive a ciência de comunicados no aplicativo. `app/comunicados/views.py:40-54,72-77`, `app/templates/comunicados/ciencia.html:1`
- O dashboard convencional do colaborador herda `base.html` e alcança a limpeza. Portanto, esse caminho específico está coberto. `app/core/views.py:273-274`, `app/templates/core/dashboard_colaborador_v2.html:1`, `app/templates/base.html:418`

**Bloqueia:** C-4 exige descartar o texto inclusive quando a conta seguinte não pode usar a IA. A limpeza depende da casca visitada. `app/templates/core/_copiloto.html:149-152`

**Menor correção:** executar a invalidação nas transições de sessão e nas duas cascas.

**B5 — Falha transitória do armazenamento pode deixar a conversa sem persistência até recarregar.**

- Ausência da chave, conteúdo incompatível e erro de leitura produzem o mesmo `null`. Se a inicialização não conseguir gravar o objeto vazio, as gravações seguintes são recusadas por `guardar()`. `app/templates/core/_copiloto.html:139-160`
- Mesmo após o armazenamento voltar a funcionar, a página continua sem conseguir recriar a chave. Antes, a ausência da chave inicializava um array vazio. `x_4_diff.patch` e `app/templates/core/_copiloto.html:157-160`
- A inicialização acrescenta um `catch` vazio, apesar da proibição expressa do contrato de introduzir tratamento que engula erro. `app/templates/core/_copiloto.html:149-152`

**Bloqueia:** regressão na recuperação da persistência e descumprimento do contrato. `app/templates/core/_copiloto.html:149-160`

**Menor correção:** distinguir falha de armazenamento de marca incompatível, permitindo recuperação segura após validar a sessão atual.

## Fila

**F1 — A perda de continuidade precisa ficar explícita para o usuário.**

- O histórico legado, as conversas de sessões encerradas, as conversas anteriores a mudanças de permissões e o estado de painel aberto são descartados. `app/templates/core/_copiloto.html:138-152`
- A mudança está prevista no contrato fornecido. Orientação ao usuário no manual ou na interface [nao verificado].

**Destino:** documentação do copiloto.

**F2 — Continua aberta a autorização por domínio das ferramentas da IA.**

- Basta possuir uma ação da união das permissões da IA para entrar na rota. `app/core/ia_acoes.py:64-69`, `app/core/views_ia.py:885-889`
- A mensageria recebe o cliente, a pergunta e o histórico, sem a identidade ou a lista de permissões do administrador. `app/core/views_ia.py:931-933`

**Destino:** IA-DOMINIO-POR-FERRAMENTA, já registrada em `app/docs/BACKLOG.md:832`.

## Conferências do contrato

**Marca — C-1**

- HMAC-SHA256 truncado a 32 caracteres hexadecimais, incluindo sessão, usuário e permissões ordenadas. Superusuário recebe o conjunto efetivo `['*']`. `app/core/context_processors_ia.py:34-38`
- A derivação é determinística para os mesmos insumos e não publica diretamente a chave da sessão. A qualidade e a estabilidade do segredo em produção [nao verificado].
- A marca pode ser copiada e reaproveitada como valor local. Ela também volta ao valor anterior se o mesmo conjunto de permissões for restabelecido na mesma sessão. `app/core/context_processors_ia.py:38`, `app/templates/core/_copiloto.html:142`
- Não há evidência de apagamento por mera alteração da ordem das permissões. `app/core/context_processors_ia.py:37`

**Censo — C-3**

| Chave | Escritores e leitores |
|---|---|
| `hxIaFio` | `gravar`, `guardar`, `limpar`, inicialização, `ler`, `restaurar`, `enviar`. `app/templates/core/_copiloto.html:138-188` |
| `hxIaAberto` | Inicialização, encerramento, abertura, restauração do estado aberto e X. `app/templates/core/_copiloto.html:149-152,162-163,205-220` |
| Testes | Leitura, plantio de legado e conferência de ambas as chaves. `app/core/tests/test_copiloto_conversa_por_sessao.py:34,86-106` |

A busca pelos dois nomes na cópia inteira, incluindo `app/static`, não encontrou outro consumidor de produto. O formato novo é consistente entre os consumidores encontrados. `app/templates/core/_copiloto.html:138-220`

**Pautas, ausência de sessão e armazenamento**

- O fechamento de Pautas sem botão da IA permanece ligado antes da inicialização do histórico. `app/templates/core/_copiloto.html:130-135`
- Usuário anônimo ou inativo recebe marca vazia. A ausência de sessão é tratada por `getattr`. `app/colaboradores/mixins.py:327-330`, `app/core/context_processors_ia.py:32-39`
- JSON inválido e itens malformados são recusados. Bloqueio de armazenamento e cota cheia não interrompem diretamente o desenho das bolhas ou o envio da pergunta. Subsiste B5. `app/templates/core/_copiloto.html:139-160,170-202`

**Consultas — C-2**

- A marca reutiliza `get_all_permissions()` após o predicado `tem_acao`. Superusuário dispensa essa leitura; anônimo e usuário sem acesso dispensam a derivação. `app/colaboradores/mixins.py:322-332`, `app/core/context_processors_ia.py:32-38`
- O teste compara as consultas para usuário autorizado, superusuário e usuário sem IA. `app/core/tests/test_copiloto_conversa_por_sessao.py:116-128`
- Nenhuma consulta adicional identificada pelo código. Medição independente de todas as páginas [nao verificado].

**Continuidade normal — C-6**

- Permanecem o limite de 40 mensagens guardadas, seis enviadas, continuidade entre páginas com marca válida, encerramento pelo ícone e ocultação pelo X. `app/templates/core/_copiloto.html:157-166,188-220`

## Quem lê a conversa fora do navegador

1. O core saneia o histórico para seis turnos de até 400 caracteres e o encaminha à mensageria. `app/core/views_ia.py:65-85,931-933`
2. A mensageria usa turnos anteriores do administrador para resolver referências a pessoas e datas e selecionar ferramentas. `mensageria/nucleo/views.py:140-147`, `mensageria/nucleo/ferramentas.py:647-670`
3. O histórico integra o prompt enviado ao modelo da Anthropic. `mensageria/nucleo/copiloto.py:349-382,660-673`, `mensageria/nucleo/ia.py:79-88`
4. O diário registra pergunta e resposta. Uma resposta que incorpore fatos do histórico pode, consequentemente, chegar ao diário. `mensageria/nucleo/copiloto.py:637-640`, `mensageria/nucleo/diario.py:136-143`

Essas portas permanecem sem validação da nova marca. `app/core/views_ia.py:931-933`

## Provas x_7

- O teste novo executa o JavaScript efetivamente renderizado pela view, extraído do HTML autenticado. `app/core/tests/test_copiloto_conversa_por_sessao.py:24-29,54-71`
- O navegador é simulado. O `fetch` sempre responde com sucesso, o cookie está vazio e não existem eventos reais de navegação ou troca de sessão. `app/core/tests/test_copiloto_conversa_por_sessao.py:18-32`
- M1 e M3 devem cair na restauração incompatível; M2 na revogação; M4 no legado; M5 na sobrescrita tardia. Os testes correspondentes têm asserções coerentes com esses defeitos. `app/core/tests/test_copiloto_conversa_por_sessao.py:36-39,73-101`
- M6 verifica a chave literal no HTML; M7, o número de consultas; M8, a limpeza sem IA. `app/core/tests/test_copiloto_conversa_por_sessao.py:91-94,110-128`
- O anexo x_7 registra oito mutantes derrotados, RED da tela antiga, 294 testes dos recortes e 22.339 da suite inteira com sucesso. `x_7_provas.txt:2-14` [nao verificado]
- A asserção exata que derrubou cada mutante, os patches efetivamente plantados e a ligação independente da suite com o hash [nao verificado]. [nao verificado]

Faltam provas da invalidação do DOM antigo, do POST sob autorização alterada, de página executada fora de ordem e de recuperação do armazenamento. `app/core/tests/test_copiloto_conversa_por_sessao.py:18-39,96-101`

## Decisão sobre a obra dependente

**RECUSA-DO-ADMIN-DIZ-O-QUE-FAZER continua bloqueada.** O caminho comum entre páginas novas foi curado, mas B1 e B2 ainda permitem exibir ou transportar número, período e situação provenientes da conversa anterior. `app/templates/core/_copiloto.html:166-202`, `app/core/views_ia.py:69-85,931-933`, `app/docs/BACKLOG.md:833`

## Mão dupla de x_3

As afirmações C-4 e C-5 excedem o que o código entrega. O leitor é centralizado, porém responde pela compatibilidade de dois valores locais, sem confirmar a autoridade vigente. `app/templates/core/_copiloto.html:139-152,188-195`

Não identifiquei segundo juiz de RBAC ou de ausência. A permissão continua delegada a `tem_acao`. `app/core/context_processors_ia.py:30-32`, `app/core/ia_acoes.py:66-69`

A sonda fornecida registra 21 pares compartilhados entre 2.481 e um par compartilhado entre os quatro que usaram o copiloto. Trocas efetivas de conta e exposições consumadas [nao verificado]. `x_5_medida.txt:1-6`

A cópia não contém metadados Git acessíveis. A comparação independente entre os dois commits e a contagem efetiva do diff [nao verificado]. O parecer usa o código disponível e os anexos fornecidos. [nao verificado]

## 27/12 07:55 · sessao 7e8e0832fca8 · GESTAO-DE-CAMPO-PAGINA-UNICA-F2 · leitura · origem=Code

RESUMO: verde | proximo: registrar F2 e abrir construtor apos verificador verde da pagina unica | onde: app/docs/BACKLOG.md:3063

# Contrato — GESTAO-DE-CAMPO-PAGINA-UNICA-F2

Aval CAMPO-GAVETA-DO-SUPERVISOR-2712-0740.

## 1. Como é hoje

A cópia examinada contém a implementação da página única, inclusive a exigência de conta de gestão válida e a mudança da equipe para uma leitura compartilhada. A identificação criptográfica do commit `daa3a2ab756bae254e098eda36f0193a65c83cbf` não pôde ser conferida porque a cópia não contém `.git`. `app/core/views_painel_campo.py:83-123`, `app/core/views_supervisao_campo.py:40-98`. [nao verificado]

### A página

| Parte | Comportamento atual | Fonte |
|---|---|---|
| Casca | Página única, largura cheia, barra, aviso de gravação e quadros. | `app/templates/core/painel_campo.html:6-30` |
| Supervisores | Nome, postos, pessoas, conta, última atividade, Excluir e + Supervisor. | `app/templates/core/partials/_supervisores_quadros.html:27-53` |
| Postos do supervisor | Terceiro quadro, preenchido ao escolher um supervisor. Contém Tirar, Excluir e destino dos postos. | `app/templates/core/partials/_supervisores_quadros.html:54-62` |
| Postos | Todos, Sem supervisor, Com supervisor ou Com outro, busca, praça e Com gente. | `app/templates/core/partials/_supervisores_quadros.html:65-87` |
| Escolha do supervisor | Estado exclusivamente do JavaScript, `estado.escolhido`. | `app/templates/core/partials/_supervisores_script.html:8-26` |
| Seleção de postos | Individual ou por praça, limitada aos postos que o recorte apresenta. | `app/templates/core/partials/_supervisores_script.html:33-43,90-105,424-427` |
| + Supervisor | Escolhe conta livre de gestão e depois colaborador ativo. A ligação é gravada na porta existente. | `app/templates/core/partials/_supervisores_script.html:373-389` |

### A gaveta do supervisor

Hoje é a gaveta do **dia a dia**. Clicar na última atividade, inclusive quando consta «sem atividade», abre `painel_campo_dia`. O nome na linha escolhe o supervisor para o terceiro quadro. `app/templates/core/partials/_supervisores_linha.html:2-16`, `app/templates/core/partials/_supervisores_script.html:369-372`.

O dia a dia apresenta a conta, o dia, os atos por hora, os grupos, os registros efetuados pelo sistema e o PDF. Trocar o dia substitui o conteúdo inteiro da gaveta. No Histórico, preserva-se a volta para o dia e a busca da lista original. `app/templates/core/partials/_painel_campo_dia.html:1-36`.

### A gaveta do posto

A página abre a mesma gaveta utilizada no cadastro de Postos. Ela apresenta Equipe, Adicionar colaborador, Semana e Dados do posto. Permite trocar o supervisor conforme a permissão existente. A seleção de supervisores carrega somente quando se clica em trocar. `app/templates/colaboradores/partials/painel_posto.html:6-139`, `app/templates/colaboradores/partials/_gaveta_posto_script.html:24-35,192-213`.

Ao colocar ou retirar colaboradores, o corpo da gaveta pode ser substituído. Quando fecha, o script avisa que os postos mudaram e a página relê seus quadros. `app/templates/colaboradores/partials/_gaveta_posto_script.html:141-187,240-265`.

### Rotas de leitura

As rotas abaixo são as existentes na cópia.

| Rota | Retorno e permissão |
|---|---|
| `/gestao-de-campo/` | Página HTML. Sessão e `gerir_usuarios`. Sem permissão, redireciona ao painel. `app/core/views_painel_campo.py:83-123` |
| `/gestao-de-campo/?aba=historico&parcial=1` | HTML do Histórico filtrado por dia e busca. Mesma permissão. `app/core/views_painel_campo.py:89-101` |
| `/gestao-de-campo/<tipo>/<pk>/` | HTML do dia a dia de pessoa ou conta de gestão. Sessão e `gerir_usuarios`. Alvo inexistente ou tipo inválido, 404. `app/core/views_painel_campo.py:126-162` |
| `/gestao-de-campo/<tipo>/<pk>/pdf/` | PDF do mesmo dia a dia. Mesma permissão e mesma função `_dia_de`. `app/core/views_painel_campo.py:165-186` |
| `/configuracoes/supervisao-campo/busca/` | HTML da busca dos colaboradores ativos ainda sem supervisão, até 30 por vez. Sessão e `gerir_usuarios`. `app/core/views_supervisao_campo.py:127-153` |
| `/configuracoes/supervisao-campo/supervisores/` | JSON com supervisores elegíveis e motivos dos inelegíveis. Sessão e `gerir_usuarios`, com 403 na falta da ação. `app/core/views_supervisao_campo.py:134-144` |
| `/colaboradores/postos/<pk>/painel/` | HTML da gaveta do posto. Sessão, `ver_postos` e `ver_cadastro`. O parâmetro `semana` devolve o parcial da semana. `app/colaboradores/views.py:706-731` |
| `/colaboradores/postos/<pk>/colabs/buscar/` | JSON com colaboradores elegíveis à busca, posto atual e indicação de mais resultados. Sessão, `ver_postos` e `ver_cadastro`. `app/colaboradores/views.py:734-758` |

### Rotas de gravação

As cinco portas de supervisão têm prefixo `/configuracoes/supervisao-campo/`, exigem POST, sessão, CSRF e `gerir_usuarios`. Todas passam por `gravar`, em transação atômica. Devolvem JSON `{aviso, ato}` ou HTTP 409 com `{erro}`. `app/core/urls.py:51-60`, `app/core/views_supervisao_campo.py:249-262`.

| Sufixo | Dados e função existente |
|---|---|
| `por/` | `supervisor`, `visto=posto:dono`. Chama `por_postos_supervisor`. `app/core/views_supervisao_campo.py:189-193` |
| `tirar/` | `visto=posto:dono`. Chama `tirar_posto_supervisor`. `app/core/views_supervisao_campo.py:196-199` |
| `desfazer/` | Identificador `ato`. Chama `desfazer_supervisao`. `app/core/views_supervisao_campo.py:202-204` |
| `ligar/` | `supervisor`, `conta`, `antes`. Liga, troca ou desliga a conta. `app/core/views_supervisao_campo.py:207-221` |
| `desligar/` | `supervisor`, `destino`, `conta`, todos os postos vistos. Exclui o supervisor e desliga a conta. `app/core/views_supervisao_campo.py:224-243` |

As portas da gaveta do posto também permanecem.

| Rota relativa a `/colaboradores/postos/<pk>/` | Retorno |
|---|---|
| `colabs/add/` | POST de colaboradores e seus postos anteriores. HTML atualizado ou 409 com `{erro, mudaram}`. |
| `colabs/remove/` | POST do colaborador. HTML atualizado ou recusa da operação. |

Ambas exigem as permissões de abertura da gaveta e `editar_postos`. `app/colaboradores/urls.py:40-44`, `app/colaboradores/views.py:761-867`.

Editar e desativar o posto são ações do cadastro, com `editar_postos`, pelas portas próprias. `app/colaboradores/views.py:903-963,1064-1084`.

### Aviso, recusa e arrastar

- O aviso e seu Desfazer ficam em um nó estável, que atravessa a releitura da página. `app/templates/core/painel_campo.html:10-14`, `app/templates/core/partials/_supervisores_script.html:140-149`.
- A gravação atual fecha qualquer gaveta aberta, trava a página, faz o POST e relê a página. Distingue falha de gravação e falha somente de releitura. `app/templates/core/partials/_supervisores_script.html:161-218`.
- A porta confere os donos que a tela mostrou. A mudança de um posto pode recusar o lote inteiro. O serviço trava postos e ligações, grava em lote e registra a trilha. `app/core/views_supervisao_campo.py:165-173`, `app/colaboradores/services/estrutura.py:194-245`.
- O arrastar atualmente admite três destinos: linha do supervisor, quadro dele e retorno para Postos. `app/templates/core/partials/_supervisores_script.html:442-492`.

### Endereços antigos

| Endereço | Destino atual e preservação em F2 |
|---|---|
| `?aba=postos` | Quadro Postos. |
| `?aba=supervisores` | Quadro Supervisores. |
| `?aba=historico` | Página com Histórico aberto na gaveta. |
| `?posto=...` ou `?q=...` | Busca de Postos, salvo `q` do Histórico. |
| `?praca=...&estado=...` | Praça e lado inicial, normalizados. |
| `?dia=...&app=1` | Dia solicitado e casca do app. |

Fontes: `app/core/views_painel_campo.py:26-45,89-120`, `app/templates/core/painel_campo.html:23-30`, `app/templates/core/partials/_supervisores_script.html:522-524`.

`/configuracoes/supervisao-campo/` redireciona para `?aba=supervisores`, preservando a casca. Os endereços de dia a dia e PDF continuam válidos. `app/core/views_supervisao_campo.py:101-106`, `app/core/urls.py:45-48`.

Não foi localizado endereço que identifique o supervisor escolhido. Esse estado nasce no navegador. Portanto, nesta cópia, não existe endereço do terceiro quadro que precise de uma conversão adicional. `app/templates/core/partials/_supervisores_script.html:8-26,369-372`.

---

## 2. O que muda, item por item

### (1) Dois quadros na página

**Arquivos:** `app/templates/core/partials/_supervisores_quadros.html:21-87`, `_supervisores_linha.html:2-16`, `_supervisores_script.html:20-136,360-438`.

- Retirar o quadro Postos do supervisor.
- O nome do supervisor e o nome dele em um posto passam a abrir sua gaveta.
- Postos passa a usar duas partições, Sem supervisor e Com supervisor. Todos, busca, praça e Com gente preservam o comportamento de F1.
- Quando houver postos marcados, oferecer os supervisores elegíveis que possam receber pelo menos um daqueles postos.
- Dar conta somente os marcados cujo dono difere do destinatário.
- Tirar conta somente os marcados que têm dono. Independe de haver um supervisor elegível para receber.
- Excluir na linha continua enviando todos os postos para Sem supervisor.
- Preservar + Supervisor, edição e confirmação da conta.

Reaproveitamento de `desenhar`, `preencher`, `praca`, `vistos`, `gravar`, `reler` e do diálogo da casa. `app/templates/core/partials/_supervisores_script.html:29-105,140-218,342-359`.

A regra de ação condicionada ao universo está em `app/docs/LEIS-UI.md:12-29,39-54`.

### (2) Gaveta do supervisor

**Nasce:** rota proposta `GET /gestao-de-campo/supervisor/<pk>/`, nome `core:painel_campo_supervisor`, declarada antes da rota genérica de dia a dia. `app/core/urls.py:45-47`.

A função proposta `supervisor` em `app/core/views_painel_campo.py` deverá reutilizar `postos_com_equipe`, `supervisores`, `ultima_atividade` e `_dia_de`. A nova rota se justifica porque nenhuma leitura atual entrega conjuntamente carga, motivo da conta, postos próprios, candidatos e dia a dia. As leituras existentes estão em `app/core/views_painel_campo.py:106-162`, `app/core/views_supervisao_campo.py:134-153`.

**Retorno:** HTML de um parcial `_supervisor_gaveta.html` com:

1. Nome, conta, motivo quando inelegível, postos e pessoas.
2. Postos próprios por praça, equipe, em turno agora, seleção e Tirar.
3. Dar postos.
4. Dia a dia existente e PDF.
5. Excluir e destino dos postos.

Permissão `gerir_usuarios`, sessão, `never_cache`, somente GET, 403 sem a ação e 404 quando a pessoa não integra mais o universo dos supervisores. Reutilizar a definição do universo de `app/core/views_supervisao_campo.py:69-98`, seguindo a proteção de `app/core/views_supervisao_campo.py:134-144`.

A gaveta é a de `app/templates/core/_drawer_generico.html:12-55`. A última atividade abre a mesma gaveta, posicionada no dia a dia. O Histórico mantém seu fluxo de dia a dia com Voltar ao Histórico. `app/templates/core/partials/_painel_campo_historico.html:34`, `_painel_campo_dia.html:5-12`.

### (3) Dar postos

**Arquivos:** novo `_supervisor_gaveta.html`, `_supervisores_script.html:29-136` e molde comum extraído de `_supervisores_quadros.html:80-86`.

Reutilizar a busca sem acento, o agrupamento por praça e as caixas atuais. Os candidatos se dividem em Sem supervisor e De outro. Os postos já pertencentes ao supervisor ficam na seção dos próprios.

A prévia é atualizada a cada seleção. Mostra a carga inteira resultante, incluindo os postos que não estão no recorte da busca. Para candidatos de outro supervisor, apresentar o dono visto antes da confirmação. A gravação usa `supervisao_campo_por`, com Desfazer pela porta atual. `app/templates/core/partials/_supervisores_script.html:16-105`, `app/core/views_supervisao_campo.py:189-204`.

### (4) Posto e volta

**Arquivo:** `app/templates/colaboradores/partials/_gaveta_posto_script.html:24-29,141-187,222-265`.

Ampliar `abrirPainelPosto` com contexto opcional de retorno. Quando vier da gaveta de A, inserir Voltar para A na gaveta existente. Preservar esse contexto quando o HTML do posto for substituído após gravar ou recusar.

Ao voltar, reler o supervisor. Se houve alteração de posto ou equipe, atualizar a página uma vez pelo mecanismo `postos:mudaram`. Consumir a alteração pendente nesse retorno para evitar outra releitura idêntica ao fechar.

Quem abriu diretamente pelo quadro Postos ou pelo cadastro continua com a abertura atual. Todas as portas de posto e seus contratos permanecem conforme `app/colaboradores/urls.py:37-44`.

### (5) Arrastar

**Arquivo:** `app/templates/core/partials/_supervisores_script.html:442-492`.

Reaproveitar `pego`, `ato`, o destaque `.solta-aqui` e o tratamento de arraste de posto, vários marcados ou praça.

Restringir `ato` ao destino linha de supervisor elegível. Os postos que já são dele saem do pedido. Os demais movimentos são realizados pelos botões da página ou da gaveta.

### (6) Recusa por mudança

**Arquivos:** `_supervisores_script.html:151-218,223-309`, `app/core/views_supervisao_campo.py:249-262`.

A resposta 409 atual contém a mensagem da porta. A gaveta deverá:

- Guardar a fotografia dos IDs, donos e nomes dos postos exibidos.
- Mostrar a recusa dentro da gaveta.
- Reler o estado oficial.
- Comparar fotografia antiga e nova.
- Informar os postos que mudaram.
- Conservar marcados somente os ainda ativos, com o mesmo dono e pertencentes ao recorte.

A mesma comparação vale para a seleção da página durante a releitura.

O motivo da inelegibilidade do supervisor vem de `motivos_para_receber_postos`, já utilizado pela linha e pelo escritor. Sem elegibilidade, a gaveta permite consultar, tirar e excluir conforme os direitos existentes, e a seção Dar não aparece. `app/colaboradores/services/estrutura.py:340-366`, `app/core/views_supervisao_campo.py:89-98`.

### (7) Uma conta só

A mudança fica nas leituras e na apresentação. Os cinco escritores e os serviços de supervisão permanecem intactos. `app/core/views_supervisao_campo.py:189-262`, `app/colaboradores/services/estrutura.py:166-318,340-451`.

A única porta nova proposta é a leitura da gaveta completa.

### Censo L-111

| Elemento atual | Destino em F2 e chamadores |
|---|---|
| Quadro `dele`, `data-titulo-dele`, `data-lista="dele"` | Retirar da página. Consumidos pelo script local e seus testes. `app/templates/core/partials/_supervisores_quadros.html:54-62`, `_supervisores_script.html:45-59`, `app/core/tests/test_smoke_supervisao_campo.py:1090-1099`. |
| `estado.escolhido`, `escolhida`, `escolher`, partição tripla de `repartir` | Retirar. Novo destinatário de Dar pertence à seleção de postos e o supervisor aberto pertence ao contexto da gaveta. `app/templates/core/partials/_supervisores_script.html:8-33,140-145,369-405`. |
| `tr.escolhido` e fundo azul da linha escolhida | Retirar CSS e aplicação da classe. `app/templates/core/partials/_supervisores_quadros.html:16`, `_supervisores_script.html:32`. |
| Destino de Excluir no terceiro quadro | Retirar da página e renderizar no pé da gaveta. `app/templates/core/partials/_supervisores_quadros.html:57-60`, `_supervisores_script.html:116-120,405-406`. |
| Arraste para quadro próprio ou de volta para Postos | Retirar os ramos de `ato`. Preservar `.solta-aqui`, ainda utilizada no destino linha. `app/templates/core/partials/_supervisores_script.html:452-492`. |
| Molde de posto e praça | Extrair para um parcial compartilhado pela página e gaveta. `app/templates/core/partials/_supervisores_quadros.html:80-86`. |
| `_supervisores_pessoas.html`, `quem_pode_ser`, rota `busca` | Preservar. São utilizados por + Supervisor. `app/templates/core/partials/_supervisores_quadros.html:29-43`, `app/core/views_supervisao_campo.py:127-153`. |
| `supervisao_campo_lista` | Preservar. É utilizada pela gaveta do posto. `app/templates/colaboradores/partials/painel_posto.html:10-11`. |
| Atualização da tabela cadastral no script do posto | Preservar. É utilizada pela página de cadastro dos postos. `app/templates/colaboradores/postos.html:61`, `_gaveta_posto_script.html:240-259`. |
| Ramo `data-tabela-postos="refaz"` mencionado em x_4 | Já não existe no script examinado. O ramo restante diferencia o cadastro e a Gestão de campo. `app/templates/colaboradores/partials/_gaveta_posto_script.html:240-265`. |

CSS de aplicação geral, gaveta comum e diálogo da casa continuam com chamadores. Reutilizar `hx-card`, `hx-table`, `hx-btn` e demais componentes existentes. `app/static/css/hasner-ui.css:467-526,712-790,1159`, `app/templates/core/_dialogo.html:153-195`.

Os ramos órfãos saem no mesmo pouso, com lápide e adaptação dos testes que os prendem. O censo deverá ser repetido sobre a árvore da construção antes da remoção. `app/docs/LEIS.md:139`, `app/docs/LAPIDES.md:266-268`.

---

## 3. Matriz de estados da gaveta

Matriz proposta para F2. As bases de cada comportamento estão indicadas abaixo. Sua execução ainda precisa ser provada.

| Ação | Conteúdo e marcações | Foco e página ao fechar |
|---|---|---|
| Abrir pelo nome | Gaveta completa, dia atual, próprios e candidatos desmarcados. | Cabeçalho do supervisor. Volta ao nome que abriu. |
| Abrir pela última atividade | Mesma gaveta, posicionada no dia a dia. | Seção do dia a dia. Volta ao botão de atividade. |
| Abrir pelo supervisor de um posto | Mesmo supervisor, mesmo estado inicial. | Cabeçalho. Volta ao supervisor naquele posto. |
| Marcar/desmarcar posto | Atualiza ações e prévia imediatamente. | A própria caixa continua focada. |
| Marcar/desmarcar praça | Afeta o recorte daquela praça. Seleção parcial fica indicada. | Caixa da praça. |
| Trocar Sem supervisor/De outro | Troca candidatos, elimina marcas que deixaram o recorte. Marcas de próprios independentes. | Controle do lado escolhido. |
| Buscar | Busca cumulativa com o lado. Abre praças dos achados e mantém somente marcas visíveis. | Campo de busca e posição de edição preservados. |
| Dar | Um POST, seguido de releitura. Os novos postos aparecem nos próprios e desaparecem dos candidatos. Marcas consumidas. | Aviso com Desfazer. Página atualizada. |
| Tirar | Um POST para os próprios marcados. Saem dos próprios e passam para Sem supervisor. | Aviso com Desfazer. Página atualizada. |
| Desfazer | Porta atual devolve os postos aos donos anteriores quando possível. | Aviso atualizado, totais relidos. |
| Recusa 409 | Mensagem da porta, nomes dos postos mudados e nova fotografia. Conserva só marcas válidas. | Aviso da recusa dentro da gaveta. Página atualizada. |
| Trocar o dia | Troca exclusivamente a seção de dia a dia, incluindo link PDF. Conserva filtros, marcas, prévia e aviso. | Campo do dia. Página continua mostrando a carga atual. |
| Ir ao posto | Mesmo corpo da gaveta passa a mostrar o posto, com Voltar ao supervisor. Guarda o estado da origem. | Cabeçalho/Voltar. |
| Pôr ou tirar gente no posto | Gaveta do posto segue a resposta atual. Voltar continua disponível depois da operação. | Controle ou aviso da operação. |
| Voltar ao supervisor | Nova leitura completa. Restaura filtros, dia, expansão e marcas ainda válidas. | Nome do posto de origem, se continuar na lista. Caso contrário, cabeçalho. |
| Excluir | Confirma com todos os postos próprios e o destino escolhido. Sucesso fecha a gaveta. Recusa conserva a gaveta e relê. | Quadro Supervisores, porque a linha pode desaparecer. Página sem o supervisor excluído. |
| Fechar no meio da carga | Invalida a abertura e descarta o contexto. | Gatilho original ou quadro correspondente, já existente. |
| Abrir B depois de fechar A | Contexto exclusivamente de B, com sua própria leitura. Nenhuma marca, volta ou resposta de A. | Cabeçalho de B. |
| Fechar durante POST | A operação em andamento conserva seu acompanhamento. O resultado atualiza a página quando chegar. | Foco não é tomado de uma gaveta posteriormente aberta. |

Fontes da matriz:

- A renderização das listas e a recuperação de foco já existem em `app/templates/core/partials/_supervisores_script.html:33-105,223-309`.
- Aviso, trava durante POST e releitura mais recente estão em `app/templates/core/partials/_supervi

[truncado em 20000 de 43873 caracteres]

## 27/12 07:55 · sessao a089af2d98bc · RETRATO-PDF-CORTA-POR-QUE · leitura · origem=Code

RESUMO: achado | proximo: rodar a sonda de contagem e fechar o caso de origem na sombra, depois abrir o construtor | onde: app/folha/views_retrato.py:482-494

## 1. Conferência do aval

**O aval V2 resolve a divergência D1.** A persistência da emissão auditável é parte da porta utilizada por quatro dos cinco PDFs. A Inteligência tem geração própria, sem essa persistência. `app/relatorios/pdf_base.py:95,164-186` · `app/inteligencia/views.py:640-645`

Há quatro achados que precisam entrar no contrato de construção:

- O PDF do retrato também tem consumidores de teste que exigem diretamente uma célula `str` para Colaborador. A conversão para `Paragraph` exige adaptar a leitura desses dois testes, preservando suas asserções. `app/folha/tests/test_retrato_pdf.py:378-388` · `app/folha/tests/test_gestao_folha.py:733-739`
- A HE não tem largura fixa na base. Sua largura efetiva depende dos dados apresentados. `app/ponto/views.py:855-865`
- A porta do retrato pode atualizar a preferência de empresa da interface. A geração da prova deve ocorrer pela porta da sombra, que também admite o registro auditável. `app/folha/views_retrato.py:151-162,505-519`
- A imagem da sombra precisa considerar também o nome do emissor impresso no rodapé, pois a máscara conserva o `username` de usuários não colaboradores. `bin/sombra_mascara.py:65-78` · `app/relatorios/pdf_base.py:151-156`

A referência de reabertura correta é `app/docs/BACKLOG.md:2213`, onde a obra está arquivada como FEITA. A referência `app/docs/CORTES.md:936` do x_2 aponta para PISTA-PESO-1812-1905.

Conferi a compatibilidade do V2 com escopo literal, RED primeiro, caso de origem, mão única, dossiê, mutantes e pouso. Nenhuma pergunta de lei encontrada. `CLAUDE.md:23-49,162-178` · `.claude/skills/fila-e-dossie/SKILL.md:32-34` · `app/docs/CORTES.md:882,890`

A cópia disponibilizada está no diretório do hash solicitado, sem metadados Git para certificar independentemente o commit. A execução dos testes, a competência do caso de origem e as contagens da produção permanecem [nao verificado]. [nao verificado]

## 2. Censo

Encontrei **14 arquivos de produção com 27 instanciações de `Table`**. Algumas instanciações atendem várias tabelas ou portas. O inventário abaixo contempla também as tabelas auxiliares, mesmo sem texto de cadastro. `app/folha/views_retrato.py:493` · `app/folha/validacao_pdf.py:121,137` · `app/folha/pdf_export.py:219,246,266` · `app/ponto/views.py:865` · `app/folha/retidos_pdf.py:71,106` · `app/escala/proposta_pdf.py:109,139,153` · `app/escala/services/cadastro_realidade.py:1502` · `app/core/relatorio_pdf.py:86` · `app/relatorios/services.py:356` · `app/relatorios/pdf_chamados.py:72,91` · `app/relatorios/pdf_espelho.py:405,427,493,505,715` · `app/relatorios/views.py:1465` · `app/relatorios/furos_pdf.py:70,114` · `app/inteligencia/views.py:577,593`

**Convenções dimensionais**

- H = Helvetica. B = Helvetica-Bold. P = Paragraph. Os corpos e paddings estão em pontos tipográficos. As larguras de coluna estão em mm.
- D = padding padrão do ReportLab, esperado em 6/6 pt na horizontal e 3/3 pt na vertical. A fonte padrão esperada é Helvetica. Os defaults internos da biblioteca são [nao verificado] na cópia. A versão declarada é ReportLab 4.5.0. `app/requirements.txt:28`
- A largura nominal é a da folha menos as margens declaradas. Considerando o padding padrão esperado do frame, a largura disponível para a tabela é mais 4,23 mm menor. Esse padding será confirmado no ambiente de teste. [nao verificado] [nao verificado]

### 2.1. Os cinco PDFs que ENTRAM

| Tabela e porta | Colunas e larguras atuais em mm | Fonte e margem interna | Largura útil nominal | Texto de cadastro e situação atual |
|---|---|---|---:|---|
| Retrato — `folha:retrato_pdf`. `app/folha/urls.py:37` · `app/folha/views_retrato.py:493` | Depende de/Responsável 26; Colaborador 68; Posto 48; Escala 38; Por quê 60; Dias que seguram 24. **264** | H7, cabeçalho B7; P7/9 para escala e motivos detalhados; D | 281 | Nome e posto crus, motivo agregado sem detalhe cru. Escala e motivos detalhados já quebram. `app/folha/views_retrato.py:458-501` |
| Férias — `gerar_pdf_ferias_gestao_bytes`. `app/ferias/urls.py:8` · `app/ferias/views.py:761-779` · `app/relatorios/services.py:356` | Colaborador 45; Posto 32; Aquisitivo 40; Limite conc. 22; Saldo 15; Situação 26. **180** | H7,5/B7,5; D | 281 | Nome cortado em 32 caracteres, posto em 20. O posto inclui a empresa por `__str__`. Ambos são strings cruas após o corte. `app/relatorios/services.py:343-366` · `app/colaboradores/models.py:276-277` |
| Gestão de HE — `gestao_he_pdf`. `app/ponto/urls.py:28` · `app/ponto/views.py:865` | Colaborador; CPF; Posto; Dias; Sem decisão; Min fora; HE lavrada (h); Autorizado (min); Não (min). Todas automáticas | H6,5; TOTAL B6,5; D | 281 | Nome cortado em 34, posto em 20. Aviso de HE lavrada cru. A soma das larguras depende do recorte. `app/ponto/views.py:855-872` |
| Inteligência — Top Faltosos. `app/inteligencia/urls.py:10` · `app/inteligencia/views.py:565-577,614-615` | Nome 90; Empresa 60; Ausências 25. **175** | H8/B8; esquerda 6 pt, direita D, vertical 3/3 pt | 180 | Nome inteiro e razão social inteira, crus |
| Inteligência — Melhores Scores. `app/inteligencia/views.py:622-623` | Nome 90; Empresa 60; Score 25. **175** | Mesmo estilo da tabela anterior | 180 | Nome e razão social crus |
| Inteligência — Férias Vencidas. `app/inteligencia/views.py:630-632` | Nome 90; Empresa 55; Venceu em 30. **175** | Mesmo estilo da tabela anterior | 180 | Nome e razão social crus |
| Histórico de chamados — identificação. `app/relatorios/urls.py:21` · `app/relatorios/views.py:929-1021` · `app/relatorios/pdf_chamados.py:72` | Rótulo 35; Valor 130. **165** | Rótulo B9 azul; valor H9; horizontal D, inferior 2 pt | 281 | Colaborador, matrícula, CPF, empresa e posto. Nome, empresa e posto crus. Posto inclui empresa. `app/relatorios/pdf_chamados.py:60-80` |
| Histórico de chamados — filtros. `app/relatorios/pdf_chamados.py:91` | Rótulo 40; Valor 125. **165** | Rótulo B8 cinza; valor H8; horizontal D, inferior 1 pt | 281 | Nome, matrícula e texto de busca podem entrar nos valores. Strings cruas. `app/relatorios/views.py:995-1006` · `app/relatorios/pdf_chamados.py:84-99` |

A folha de 281 mm úteis nominais é A4 paisagem com margens laterais de 8 mm, nas duas passagens auditáveis. A Inteligência usa A4 retrato com margens de 15 mm. `app/relatorios/pdf_base.py:153-155,180-182` · `app/inteligencia/views.py:551-553`

A violação por invasão depende da largura efetiva do texto em cada emissão. As células identificadas como cruas não impõem quebra automática ao texto comprido. A incidência real permanece [nao verificado].

### 2.2. Destino exclusivo no BACKLOG

O item (4) do `x_1_aval.txt` determina esse destino para o espelho, holerite, PDF do TXT, demais PDFs, gerador comum e tabela de números da Inteligência.

| Tabela e porta | Colunas e larguras em mm | Fonte e padding | Útil nominal | Situação atual |
|---|---|---|---:|---|
| Espelho — título. `app/relatorios/pdf_espelho.py:405` | Título 190; emissão/anomalias 90 | P B9/H6,5; esquerda e vertical 0, direita D | 281 auditável / 273 informacional | Já quebra; até 3 anomalias, cada uma cortada em 40 caracteres. `app/relatorios/pdf_espelho.py:369-406` |
| Espelho — identificação. `app/relatorios/pdf_espelho.py:427` | 62/66/62/90. Colaborador/Matrícula/CPF/Admissão; Empresa/Posto/Escala/Cargo; Convenção mesclada | P H5,5, rótulos B; esquerda e vertical 0, direita D | 281/273 | Nome, posto, empresa, escala e cargo já quebram. Interpolação sem escape; posto inclui empresa. `app/relatorios/pdf_espelho.py:407-435` |
| Espelho — badge. `app/relatorios/pdf_espelho.py:493` | Valor/rótulo 24 | P B7,5/H5; horizontal 2/2, vertical 1,5/1,5 | 281/273 | Já quebra. Sem cadastro |
| Espelho — grade de badges. `app/relatorios/pdf_espelho.py:505` | 26 por badge | Tabelas internas; esquerda 0, direita 2, superior 0, inferior 2 | 281/273 | Largura depende da quantidade de badges. `app/relatorios/pdf_espelho.py:440-509` |
| Espelho — dias. `app/relatorios/pdf_espelho.py:715` | Dia 16; Horário 24; Marcações e Motivo cada `(218−15×N)/2`; N rubricas de 15; Trabalhado 22. **280** | H6/B6, P H5,5; horizontal 3/3, vertical 0,2/0,2 | 281/273 | Horário, marcações e motivo quebram. Motivo cortado em 120 caracteres antes de acrescentar período. `app/relatorios/pdf_espelho.py:681-726,740-745` |
| PDF do TXT — capa. `app/folha/pdf_export.py:219` | Rótulo 55; Valor 115 | H8; D | 180 | Gerado por e nome do arquivo crus. `app/folha/pdf_export.py:205-225` |
| PDF do TXT — rubricas. `app/folha/pdf_export.py:246` | Rubrica 22; Descrição 93; Soma bruta 30; Linhas 25 | H8; D | 180 | Descrição do cadastro de rubricas crua, sem corte. `app/folha/pdf_export.py:79-106,236-251` |
| PDF do TXT — por pessoa. `app/folha/pdf_export.py:266` | Rubrica 22; Descrição 103; Valor 45 | H8; D | 180 | Descrições cruas. Nome da pessoa está em Paragraph fora da tabela. `app/folha/pdf_export.py:257-271` |
| Retidos — alarme. `app/folha/retidos_pdf.py:71` | 186 | P B9; horizontal 6/6, vertical 5/5 | 186 | Já quebra. Sem cadastro. `app/folha/retidos_pdf.py:61-82` |
| Retidos — lista. `app/folha/retidos_pdf.py:106` | Colaborador 58; Código 16; Dias 12; Detalhe 100 | H7,5/B7,5; P H8; horizontal D, vertical 2/2 | 186 | Nome já quebra escapado. Detalhe limitado a 220 caracteres, com tratamento próprio para HE sem decisão. `app/folha/retidos_pdf.py:92-115` |
| Validação do export — valores. `app/folha/validacao_pdf.py:121` | Rubrica TXT 20; Rótulo 62; Valor 28; Referência 76 | H7,5/B7,5; P H7,5; horizontal D, vertical 2/2 | 186 | Rótulo e referência já quebram escapados. Nome fora da tabela. `app/folha/validacao_pdf.py:85-89,108-132` |
| Validação do export — alarme. `app/folha/validacao_pdf.py:137` | 186 | P B9; horizontal 6/6, vertical 5/5 | 186 | Já quebra. Sem cadastro |
| Propostas de escala — tarja de grupo. `app/escala/proposta_pdf.py:109` | 186 | P B9,5; horizontal 6/6, vertical 2/2 | 186 | Já quebra. Sem cadastro |
| Propostas de escala — lista. `app/escala/proposta_pdf.py:139` | Colaborador 34; Escala atual 20; Padrão medido 54; Proposta 30; Por que 48 | H7,5/B7,5; P H7,5 e metadado 6,5; D | 186 | Nome, escala, proposta e motivo já quebram escapados. Cabeçalhos crus. `app/escala/proposta_pdf.py:119-147` |
| Propostas de escala — aviso. `app/escala/proposta_pdf.py:153` | 186 | P B9; esquerda 6, direita D, vertical 5/5 | 186 | Já quebra. Sem cadastro |
| Cadastro × realidade. `app/escala/services/cadastro_realidade.py:1502` | Colaborador 40; Posto 28; Batidas sem marco 30; Vínculo 36; Assinatura 62; Ação 40; Destino 41. **277** | P H7; cabeçalho cru B7,5; D | 277 | Nome, posto, escala, assinatura, ação e destino já quebram. `app/escala/services/cadastro_realidade.py:1464-1507` |
| Furos — calendário. `app/relatorios/furos_pdf.py:70` | Seg a Dom: 7×11,5 | H7/B7; horizontal D, vertical 1,5/1,5 | 186 | Datas e estados. Sem cadastro. `app/relatorios/furos_pdf.py:45-70` |
| Furos — cartões. `app/relatorios/furos_pdf.py:114` | 91/91 | P B8,5; H7/H6,8; padding 5 nos quatro lados | 186 | Nome e posto já quebram, sem escape. Lista até 12 descrições de furos, com contador restante. `app/relatorios/furos_pdf.py:33-44,74-79` |
| Colaboradores — gerador próprio. `app/relatorios/views.py:1465` | Larguras proporcionais, fórmula abaixo | P H6,5/B7; horizontal 3/3, vertical 2/2 | 281 | Todas as células já quebram escapadas. `app/relatorios/views.py:1439-1474` |
| Gerador comum — seleção/entrega de holerites. `app/core/relatorio_pdf.py:86` · `app/holerite/views.py:1014-1048` | Nome; Posto; Escala; Situação; Aviso; Ciência; Assinatura e Autenticidade quando aplicáveis. Automáticas | P H7,5, cabeçalho B; horizontal D, vertical 3/3 | 273 | Todo texto já quebra escapado. QR de 16×16 mm. `app/core/relatorio_pdf.py:75-93,108-112` |
| Gerador comum — Gestão de Campo. `app/core/views_painel_campo.py:151-166` | Hora; Grupo; O que fez. Automáticas | Mesmo estilo do gerador comum | 186 | Frase livre com possível conteúdo de cadastro, já quebra. `app/core/atos_de_gestao.py:621-624` |
| Inteligência — resumo executivo. `app/inteligencia/views.py:593` | Seis colunas de 35. **210** | H9/B9; esquerda 8, direita D, vertical 5/5 | 180 | Rótulos e números. A tabela excede 30 mm da largura nominal. `app/inteligencia/views.py:587-608` |

**Portas adicionais conferidas**

- Espelho avulso, anexos, lote e rescisão. `app/relatorios/urls.py:25,29-35` · `app/relatorios/pdf_espelho.py:767-774,795-812,841` · `app/folha/views_rescisao.py:14,90`
- PDF do TXT, retidos e validação do export. `app/folha/views.py:949-1020`
- Propostas de escala possui gerador testado, mas a antiga porta redireciona para Cadastro × Realidade. `app/escala/views.py:663-672,747-765` · `app/escala/tests/test_detector_proposta.py:143-181`
- Furos. `app/relatorios/views.py:1575,1629-1630`
- Relatório de colaboradores permite selecionar Matrícula, Nome, CPF, Empresa, Posto, Escala, Plataforma, Situação, Admissão e Telefone. Ranking Quem cobrar usa o mesmo gerador com Colaborador, Telefone, Posto, Dias com furo, Furados/devidos, %furo, Último furo, Última batida, Chamados e Folha. `app/relatorios/views.py:1395-1406,1495-1507,1560-1562,1745-1751`
- As larguras desse gerador são `281 × peso_da_coluna / soma_dos_pesos`, com peso entre 4 e 40, obtido do maior comprimento entre o cabeçalho e as primeiras 200 linhas. Não há largura fixa independente da seleção. `app/relatorios/views.py:1440-1453`

A busca complementar por desenho manual, geradores alternativos e concatenação encontrou o rodapé auditável, a legenda e os glifos da célula do espelho, além de operações sobre PDFs já existentes. `app/relatorios/pdf_base.py:65-89` · `app/folha/pdf_export.py:196` · `app/relatorios/pdf_espelho.py:81-170` · `app/holerite/motor.py:47-53,519-530` · `app/holerite/views.py:917-945`

### Linhas de BACKLOG a registrar

- Espelho — motivos truncados, escape de identificação e tabelas de 280 mm no espelho informacional de 273 mm. `app/relatorios/pdf_espelho.py:405,427,681,715,795-797`
- PDF do TXT — descrições de rubricas sem quebra. `app/folha/pdf_export.py:246,266`
- Retidos — corte de detalhe em 220 caracteres. `app/folha/retidos_pdf.py:92-115`
- Propostas, validação, cadastro × realidade, furos, colaboradores e gerador comum — conferir cabeçalhos, dimensões automáticas, padding de frame e escapes restantes. `app/escala/proposta_pdf.py:139` · `app/folha/validacao_pdf.py:121` · `app/escala/services/cadastro_realidade.py:1502` · `app/relatorios/furos_pdf.py:33-44,114` · `app/relatorios/views.py:1465` · `app/core/relatorio_pdf.py:86`
- Inteligência — resumo executivo de 210 mm em folha com 180 mm úteis. `app/inteligencia/views.py:551-553,593`
- Histórico de chamados — cortes de assunto em 120, descrição em 1.500 e mensagem em 1.000 caracteres. `app/relatorios/pdf_chamados.py:119,133,146`

## 3. Pedido de construção

PAPEL: construtor

OBRA: RETRATO-PDF-CORTA-POR-QUE

APETITE: 1 pouso e 2 voltas. Estimativa de 130–200 linhas de produto e 220–350 linhas de testes, sujeita à implementação. [nao verificado] [nao verificado]

BASE: @H@

COPIA: @W@

Base solicitada para esta leitura: `4c39d35902080edc4c76fe3b31244008f16e76a7`. Reconferir a árvore da parte A antes de abrir a construção, pela ordem do aval V2. `app/docs/CORTES.md:2212-2217` · `.claude/skills/raias-e-pouso/SKILL.md:36-49`

CASO-DE-ORIGEM: colNN a identificar na sombra, dia não se aplica, competência a medir, grupo Entram, posto ARCOS DOURADOS MC SOU RIO GRANDE DO SUL ou maior nome de posto presente no grupo conforme o aval → posto inteiro dentro da coluna e Escala legível. Identificador e competência [nao verificado]. `app/folha/views_retrato.py:427-443,482-488` · `CLAUDE.md:46-49`

ARQUIVOS: lista fechada para a construção

- `app/folha/views_retrato.py`
- `app/relatorios/services.py`
- `app/ponto/views.py`
- `app/inteligencia/views.py`
- `app/relatorios/pdf_chamados.py`
- `app/relatorios/pdf_base.py`
- `app/relatorios/views.py` — extração mecânica e reutilização da função de apresentação.
- `app/relatorios/tests/test_pdf_quebra_linha.py` — arquivo novo proposto, concentrando REDs dimensionais dos cinco PDFs.
- `app/folha/tests/test_retrato_pdf.py`
- `app/folha/tests/test_gestao_folha.py`

Testes obrigatórios adicionais, somente execução, `app/folha/tests/test_retrato_pdf_pacote.py` e `app/folha/tests/test_retrato_por_que_por_dia.py`.

Os registros do marco cabem à sessão, incluindo `app/docs/PROMPTS.md`, `app/docs/CORTES.md`, `app/docs/RELATO.md`, `app/docs/BACKLOG.md` e o `logs/RETRATO-PDF-CORTA-POR-QUE/PROXIMO.md`, preservando a história. `CLAUDE.md:322-327` · `.claude/skills/relato-e-pendentes/SKILL.md:15-21` · `app/docs/BACKLOG.md:2213`

leitores:

- Retrato, leitor do recorte real da barra, do cadastro anexado às linhas, dos motivos, LED e contadores. `app/folha/views_retrato.py:427-491`
- Férias, leitora dos períodos aquisitivos, colaborador e posto já carregados. `app/relatorios/services.py:313-353`
- HE, leitora do retrato lavrado e do rótulo da HE, com posto entregue pelo serviço. `app/ponto/views.py:831-882` · `app/ponto/services/gestao_he.py:312-322`
- Inteligência, leitora das consultas de faltosos, scores e férias vencidas. `app/inteligencia/views.py:539-547,614-632`
- Histórico de chamados, leitor da identificação e dos filtros do relatório. `app/relatorios/views.py:993-1015` · `app/relatorios/pdf_chamados.py:60-99`
- Verificador público do registro auditável e consumidor do hash do histórico. `app/chamados/views.py:1290-1327` · `app/relatorios/views.py:1017-1020`
- Gerador existente de relatório de colaboradores, consumidor da função de escape e Paragraph a extrair. `app/relatorios/views.py:1456-1465`

escritores:

- A emissão auditável de Retrato, Férias, HE e Histórico continua com o escritor existente `registrar_emissao_pdf`. `app/relatorios/pdf_base.py:92-104,164-174`
- A preferência de interface da porta do retrato já tem seu escritor. `app/folha/views_retrato.py:151-162`
- A Inteligência entrega os bytes em `HttpResponse` pela porta atual. `app/inteligencia/views.py:640-645`
- Escritores novos de negócio: zero. A apresentação lê as autoridades existentes. `CLAUDE.md:11-28`

decisoes:

- **(1) Retrato.** Fixar larguras na ordem existente em **43, 68, 48, 38, 60, 19 mm**, soma **276 mm**, contra 281 nominais e aproximadamente 276,77 disponíveis no frame [nao verificado]. Depende de ganha 17 mm, dos quais 12 vêm da folga e 5 de Dias que seguram. Colaborador, Posto e Por quê passam à função comum de célula. Escala conserva corpo 7 e leading 9. O cabeçalho Dias que seguram quebra em linhas. `app/folha/views_retrato.py:458-501` · `app/relatorios/pdf_base.py:153-155`
- **(1) Depende de.** Preservar `str` e sua cor por `TEXTCOLOR`. Medir cada segmento separado por `\n`, usando os rótulos reais e a contagem máxima da competência, inclusive o vocabulário da Gestão. A largura proposta deve passar essa prova, inclusive no recorte vazio. `app/folha/retrato_folha.py:239-240,640-646,679-682,1049` · `app/folha/views_retrato.py:489-493`
- **(2) Férias.** Fixar **85, 75, 40, 22, 15, 26 mm**, soma **263 mm**. Colaborador e Posto recebem 83 mm da folga existente. Retirar os cortes 32 e 20. Posto utiliza `p.colaborador.posto.nome`, conservando o valor de ausência. O `select_related` existente fornece o posto. `app/relatorios/services.py:314-315,343-366` · `app/colaboradores/models.py:276-277`
- **(2) Cores de férias.** O estilo de Paragraph recebe a cor da linha já decidida, vermelho `#c0392b` ou âmbar `#b9770e`. Cabeçalho mantém branco e Helvetica-Bold. As células que permanecem simples conservam os estilos da tabela. `app/relatorios/services.py:350-366`
- **(2) HE.** Fixar **65, 29, 46, 12, 22, 20, 32, 25, 25 mm**, soma **276 mm**. Como a base é automática, não existe largura anterior fixa de quem possa ceder espaço. Distribuir espaço entre nome, posto, CPF, contadores e aviso HE conforme essa tabela. Retir

[truncado em 20000 de 39523 caracteres]

## 27/12 07:54 · sessao d7f694e502f9 · HE-DECIDE-SO-DA-EMPRESA-DA-CONTA · leitura · origem=Code

RESUMO: achado | proximo: medir em producao pela autoridade real e fechar a entrada | onde: app/ponto/portas/he.py:197-228

## 1. Já faz ou é produção?

**O defeito está confirmado no código.** A porta humana exige `autorizar_he`, mas aceita um colaborador sem verificar se pertence ao universo que a conta pode acessar. `app/ponto/portas/he.py:194-228`.

### Censo das portas

| Porta | Permissão e busca | Confere empresa da conta? |
|---|---|---|
| Individual | Login, POST, `autorizar_he`. Busca colaborador pelo PK recebido. | Não. `app/ponto/views.py:507-544` |
| Ciência em lote, marcados | `autorizar_he`. Busca pelos PKs enviados e chama a porta individual por dia. | Não. `app/ponto/views.py:554-623`, `app/ponto/portas/he.py:280-294` |
| Ciência em lote, todos | `autorizar_he`. Empresa escolhida pelo filtro global; pessoas e dias do retrato. | Não. `app/ponto/views.py:580-603` |
| Período, prévia | `autorizar_he`. Empresa pelo filtro global, colaborador pelo PK, dias do retrato. Executa o ato em transação posteriormente desfeita. | Não. `app/ponto/views.py:652-719`, `app/ponto/services/autorizacao_he_periodo.py:306-327` |
| Período, confirmação | Mesma permissão e busca. Confere o diferencial apresentado e chama a porta individual por dia. | Não. `app/ponto/views.py:734-778`, `app/ponto/services/autorizacao_he_periodo.py:330-357`, `app/ponto/portas/he.py:642` |
| Desfazer autorização humana | O POST individual ou lote marcado pode trocar `AUTORIZADO` por `NAO`, mantendo ciência e trilha. | Não. `app/ponto/portas/he.py:71-99`, `:194-228` |
| Resolver, individual | Login, gestor, `ver_saude_sistema` e `autorizar_he`. Busca global pelo PK e confere dias/minutos do calendário. | Não. `app/chamados/views_resolver.py:38-41`, `:309-331`, `app/chamados/services/resolver_he.py:139-164` |
| Resolver, ciência em lote | Mesma entrada da Resolver, autorização conferida pela porta individual. | Não. `app/chamados/services/resolver_he.py:101-137` |
| Central | Gestor e `ver_folha` ou `autorizar_he`. Exibe pendências e atalhos. | A gravação é delegada às portas anteriores. `app/chamados/views.py:846-868`, `app/templates/chamados/partials/_he_da_central.html:14-19` |

**API e app.** O ranking de HE e a API de decisão da mensageria são leitores. A justificativa `hora_extra` abre uma justificativa pendente. O WebView autentica a mesma conta Django, alcançando as portas web com as permissões dessa conta. `app/api/views_mensageria.py:1153-1186`, `:1636-1662`, `app/api/views.py:1931-1991`, `:2995-3023`, `app/core/views.py:1241-1275`. Cliente nativo [nao verificado].

**Automatismos.** A recusa de ponta pequena e sua revogação são atos do sistema, governados pelo limite cadastrado na empresa. A revogação já recusa decisões de origem administrativa. `app/ponto/portas/he.py:345-348`, `:409-412`, `:520-546`.

### Autoridade real

`get_colaboradores_visiveis(user)` é o juiz existente do universo da conta. Resolve:

- Perfis administrativos amplos, com acesso a todos.
- Supervisão, pelas empresas dos setores ativos vinculados à conta.
- Supervisão de posto e gestão regional, pelos postos visíveis.
- Colaborador, somente a própria pessoa.

`app/colaboradores/mixins.py:200-265`.

Consumidores desse juiz incluem:

- Rescisão e gestão da folha — `app/folha/views_rescisao.py:30-109`, `app/folha/views_gestao.py:86`.
- Troca de plantão — `app/ponto/views_troca_de_plantao.py:49`.
- Resolver de chamados — `app/chamados/services/resolver_caso.py:229`.
- Cadastro, escala e par relâmpago — `app/colaboradores/views.py:3247`, `app/escala/views.py:770`, `app/ponto/services/par_relampago_na_lista.py:434`.

**O alcance do achado é maior que o POST manual descrito no anexo.** A própria Gestão de HE usa `empresas_visiveis()`, que filtra empresas ativas e exclui as de diagnóstico, sem receber a conta. A Central usa o mesmo universo global. Portanto, o código também permite oferecer na tela empresas fora do recorte da conta. `app/colaboradores/queries.py:78-87`, `app/ponto/views.py:927-947`, `app/chamados/views.py:846-858`.

## 2. Quanto afeta?

| Medida de produção | Resultado |
|---|---|
| Contas ativas com `autorizar_he` | [nao verificado] |
| Dessas, contas com recorte de empresa | [nao verificado] |
| Decisões fora desse recorte nos últimos 90 dias | [nao verificado] |
| Colaboradores e dias atingidos | [nao verificado] |

### Sonda proposta

A decisão guarda o último estado por colaborador e dia. A trilha permite contar também as trocas de decisão, embora sua gravação seja best-effort. Por isso, a sonda mede atos auditados e linhas atuais separadamente, usando a visibilidade atual da conta e da pessoa. `app/ponto/models.py:1342-1369`, `:1406-1409`, `app/ponto/portas/he.py:75-105`.

Roteiro para `bin/sonda_leitura.sh`, sem execução nesta leitura. [nao verificado]

```python
from collections import Counter
from datetime import timedelta

from django.contrib.auth import get_user_model
from django.db import connection, transaction
from django.utils import timezone

from colaboradores.mixins import get_colaboradores_visiveis, tem_acao
from colaboradores.models import Colaborador
from core.models import LogAuditoria
from ponto.models import DecisaoHE

cont = Counter(dict.fromkeys((
    "contas_ativas_autorizar_he",
    "contas_com_recorte_empresa",
    "atos_90d_auditados",
    "atos_90d_fora_empresa",
    "atos_90d_fora_pessoa",
    "autorizacoes_90d_fora_empresa",
    "atos_90d_sem_vinculo",
    "linhas_atuais_90d",
    "linhas_atuais_90d_fora_empresa",
    "linhas_atuais_90d_sem_autor",
), 0))

erros = 0
colabs = set()
dias = set()
cache = {}

def visibilidade(user):
    if user.pk not in cache:
        pares = list(get_colaboradores_visiveis(user)
                     .values_list("pk", "empresa_id"))
        cache[user.pk] = (
            {pk for pk, _ in pares},
            {empresa for _, empresa in pares},
        )
    return cache[user.pk]

try:
    with transaction.atomic():
        with connection.cursor() as cursor:
            cursor.execute(
                "SET TRANSACTION ISOLATION LEVEL "
                "REPEATABLE READ, READ ONLY"
            )

        agora = timezone.now()
        inicio = agora - timedelta(days=90)
        universo = set(Colaborador.objects.values_list(
            "empresa_id", flat=True).distinct())

        for user in get_user_model().objects.filter(
                is_active=True).iterator():
            if tem_acao(user, "autorizar_he"):
                cont["contas_ativas_autorizar_he"] += 1
                _, empresas = visibilidade(user)
                if universo - empresas:
                    cont["contas_com_recorte_empresa"] += 1

        atos = LogAuditoria.objects.filter(
            modelo="DecisaoHE",
            acao="decidir_he",
            criado_em__gte=inicio,
            criado_em__lte=agora,
        )

        alvos = {
            pk: (pessoa, empresa, dia)
            for pk, pessoa, empresa, dia in
            DecisaoHE.objects.filter(
                pk__in=atos.values("objeto_id")
            ).values_list(
                "pk", "colaborador_id",
                "colaborador__empresa_id", "data")
        }

        for ato in atos.select_related("usuario").iterator():
            cont["atos_90d_auditados"] += 1
            alvo = alvos.get(ato.objeto_id)
            if alvo is None or ato.usuario_id is None:
                cont["atos_90d_sem_vinculo"] += 1
                erros += 1
                continue

            pessoa, empresa, dia = alvo
            pessoas, empresas = visibilidade(ato.usuario)

            if pessoa not in pessoas:
                cont["atos_90d_fora_pessoa"] += 1

            if empresa not in empresas:
                cont["atos_90d_fora_empresa"] += 1
                colabs.add(pessoa)
                dias.add((pessoa, dia))
                if (ato.valor_depois or {}).get("estado") == "autorizado":
                    cont["autorizacoes_90d_fora_empresa"] += 1

        linhas = DecisaoHE.objects.filter(
            origem=DecisaoHE.ORIGEM_ADMIN,
            atualizada_em__gte=inicio,
            atualizada_em__lte=agora,
        ).select_related("decidida_por", "colaborador")

        for linha in linhas.iterator():
            cont["linhas_atuais_90d"] += 1
            if linha.decidida_por_id is None:
                cont["linhas_atuais_90d_sem_autor"] += 1
                erros += 1
                continue
            _, empresas = visibilidade(linha.decidida_por)
            if linha.colaborador.empresa_id not in empresas:
                cont["linhas_atuais_90d_fora_empresa"] += 1

except Exception:
    erros += 1

finally:
    for chave, valor in sorted(cont.items()):
        print(f"{chave}={valor}")
    print(f"colabs_fora_empresa={len(colabs)}")
    print(f"colab_dias_fora_empresa={len(dias)}")
    print(f"CONCLUIU erros={erros}")
```

A comparação de empresas usa a projeção do juiz real sobre o universo cadastrado de pessoas. A contagem por pessoa identifica também restrições dentro da mesma empresa, como as de posto. `app/colaboradores/mixins.py:238-265`.

O recorte vigente na data histórica do ato, eventuais mudanças de empresa do colaborador e a completude da auditoria permanecem [nao verificado].

## 3. Cabe em saída que já existe?

**Sim, como validação na porta humana existente.** O lugar natural é `decidir_he`, junto da conferência de `autorizar_he`, antes da trava e da idempotência. Todos os escritores humanos identificados convergem nela. `app/ponto/portas/he.py:194-228`, `:285`, `:642`, `app/chamados/services/resolver_he.py:163`.

O período precisa chamar a mesma validação antes de `_medir`, pois a prévia mede e devolve dados da pessoa mesmo quando posteriormente desfaz o ensaio. `app/ponto/services/autorizacao_he_periodo.py:262-289`, `:306-327`.

Estimativa de intervenção [nao verificado]:

| Arquivo | Alteração proposta | Linhas |
|---|---|---:|
| `app/ponto/portas/he.py` | Guarda comum de escopo humano | 6–9 |
| `app/ponto/services/autorizacao_he_periodo.py` | Reutilizar guarda antes da medição | 2–3 |
| **Total produtivo** | | **8–12** |

O escritor `_gravar` já separa a política administrativa da política automática, preservando um único lugar de escrita. `app/ponto/portas/he.py:44-57`.

**Mão única:** há alteração em `ponto/`, sujeita ao rito correspondente. `CLAUDE.md:163-178`.

Uma lista ao DP ou um aviso pode comunicar o problema, mas a gravação continuaria possível pela porta atual. `app/ponto/portas/he.py:197-228`.

## 4. Depende de juiz em obra?

| Obra viva | Encaixe encontrado |
|---|---|
| CENTRAL-DE-ACAO-LISTA | Usa as portas atuais. O contrato proíbe regra nova de HE e permite em `ponto/` somente aviso sem mudar veredito, trava ou retorno. `app/docs/CORTES.md:2156`, `:2476`, `:2481` |
| FOLHA-GESTAO-ETAPA-2, B | Trata do TXT de rescisão e preserva a regra atual da HE. Proíbe alteração em `ponto/`. `app/docs/CORTES.md:2213-2216` |
| PILHA-DA-BATIDA-RECALCULO-INLINE | Altera o momento do cálculo e sua execução em fila. Compartilha a raia de `ponto/`. `app/docs/BACKLOG.md:826`, `app/docs/CORTES.md:2217-2219` |
| ESCOPO-POR-BASE | É a mais próxima. A fatia 1 abrange 12 portas de escala e IA. A fatia 2 estabelece que a conta limitada do supervisor de posto “so le a escala dos postos dele”. `app/docs/CORTES.md:2379-2385`, `:2417` |

Nenhum desses contratos traz a regra de conferência de empresa nas decisões humanas de HE. Pelos contratos disponíveis, não há dona que absorva obrigatoriamente esta fatia. `CLAUDE.md:273-276`, `app/docs/CORTES.md:2156`, `:2213-2219`, `:2379-2385`, `:2417`.

## 5. Apetite e RED

**Teto proposto: uma fatia, duas voltas no máximo**, reutilizando a autoridade de visibilidade existente e a porta humana de HE. Estimativa [nao verificado].

Fixture comum aos REDs: conta com `autorizar_he` e supervisão da empresa A, pessoa da empresa B, dados válidos. Proposta de testes ainda não executados [nao verificado]. [nao verificado]

| Porta | RED esperado | Referência |
|---|---|---|
| Individual | Recusar autorização, ciência e repetição de decisão alheia. | `app/ponto/portas/he.py:194-228` |
| Desfazer | Recusar `NAO` sobre autorização alheia já gravada. | `app/ponto/portas/he.py:71-87` |
| Lote marcado | Aceitar os itens permitidos e recusar os alheios, com erro explícito. | `app/ponto/portas/he.py:280-294` |
| Lote todos | Recusar os dias da empresa alheia. | `app/ponto/views.py:580-623` |
| Prévia por período | Recusar antes da medição. | `app/ponto/services/autorizacao_he_periodo.py:262-289` |
| Confirmação por período | Recusar mesmo com diferencial válido. | `app/ponto/services/autorizacao_he_periodo.py:330-357` |
| Resolver | Recusar autorização individual, ciência individual e ciência em lote. | `app/chamados/services/resolver_he.py:101-164` |
| Central e WebView | Exercitar as mesmas recusas pelas portas de destino. | `app/chamados/views.py:861-868`, `app/core/views.py:1241-1275` |

Em todos os casos recusados, verificar ausência de alteração da decisão, trilha de decisão e relavratura. Em regressão, exercitar empresa permitida, conta de alcance global, recusa automática e revogação automática. `app/ponto/portas/he.py:94-105`, `:228-250`, `:409-412`, `:520-551`.

## 6. Risco

Os perfis administrativos amplos já possuem alcance global pelo juiz. A supervisão depende das empresas dos setores vinculados à conta. `app/colaboradores/mixins.py:248-257`.

- Escritório ou fiscal que decide deliberadamente fora do seu recorte — [nao verificado].
- Supervisor autorizado pelo cliente a atender outra empresa sem o vínculo cadastrado — [nao verificado].
- Dinheiro incorreto já exportado por essas decisões — [nao verificado].

**Texto proposto para a recusa** [nao verificado]:

> Sua conta não tem acesso à empresa desta pessoa para decidir hora extra. Peça a um gestor autorizado dessa empresa para concluir a decisão ou solicite a revisão do seu acesso.

## Veredito

**Candidata a obra própria de uma fatia, pela validação na porta existente**, com abertura pendente da sonda de produção, da conferência dos usos deliberados e da medida de colaboradores, dias e dinheiro já exportado exigida pela ENTRADA-DE-OBRA. `CLAUDE.md:255-282`.

## 27/12 07:52 · sessao 94fc5dfc0dca · - · - · origem=Ronald (tmux)

- **Resolver:** exige login, gestor e `ver_saude_sistema`; individual exige `autorizar_he`, lote ciência chega à mesma permissão pela porta. Busca colaborador por PK sem recorte da conta. O calendário usa empresas globalmente visíveis e rejeita dias ausentes do retrato, mas não aplica a visibilidade por usuário. `app/chamados/views_resolver.py:38-41,309-331`; `app/chamados/services/resolver_he.py:20-34,91-168`; `app/chamados/views.py:42-45,846-858`.
- **Central:** somente leitura e atalhos à Gestão HE. `app/chamados/views.py:861-868`; `app/templates/chamados/partials/_he_da_central.html:14-19`.
- **API/app:** ranking GET, mensageria decidir apenas lista e espelho v2 lê o próprio colaborador. Justificativa `hora_extra` grava justificativa pendente, sem decisão HE. WebView autentica a mesma conta Django e pode acessar as mesmas portas web. `app/api/views_mensageria.py:1153-1186,1636-1662`; `app/api/views.py:1326-1355,1931-1959,1991,2995-3023`; `app/ponto/services/justificativa.py:126-180`; `app/core/views.py:1241-1275`. Cliente nativo [nao verificado].
- **Desfazer:** POST avulso `nao` substitui autorização existente; não há rota de revogação humana específica no inventário de HE. `app/ponto/urls.py:17-28`; `app/ponto/portas/he.py:194-228`.
- **Automatismos:** recusa da ponta pequena e revogação da recusa do sistema independem de conta. A revogação recusa decisões administrativas. `app/ponto/portas/he.py:345-348,409-412,461-551`; `app/ponto/services/he_pendente_lavrado.py:186-220`.
- **Autoridade:** `get_colaboradores_visiveis(user)` resolve o recorte efetivo da conta. `empresas_visiveis()` é filtro global de UI. `app/colaboradores/mixins.py:200-266`; `app/colaboradores/queries.py:78-87`.
- **Encaixe:** guarda em `decidir_he` antes da trava e escrita, preservando a separação da política humana e automática. `_gravar` centraliza criação/troca e `_marcar_revogada` centraliza revogação. `app/ponto/portas/he.py:44-99,194-228,415-459`.

RED proposto para cada porta humana: usuário autorizado, alvo fora do escopo, dados válidos, nenhuma decisão/trilha/recalculo alterado; caso autorizado dentro do escopo permanece funcional. Resolver deve cobrir os três atos, e WebView deve exercitar a sessão autenticada pela ponte. Os automatismos devem permanecer operantes sem conta. Referências das portas acima.

_7448 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
