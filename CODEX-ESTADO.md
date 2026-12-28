# CODEX-ESTADO

> Ultima resposta processada: **28/12/2026 12:18** · publicado em **28/12/2026 12:17** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 28/12 12:18 · sessao 78a012befebb · CENTRAL-DE-ACAO-LISTA-F3 · construtor · origem=Code

RESUMO: achado | produto 4 de 25, teste 25 de 80 | proximo: devolver D-3 ao Ronald | onde: app/ponto/services/cartorio.py:2475

- **D-1 — implementado.** Aviso 11 exclusivamente quando há RESPOSTA, 12 nos demais casos. `app/chamados/models.py:5364`
- **D-2 — implementado.** Aviso 2 condicionado aos quatro campos relevantes em `mudaram`. `app/ponto/registro_batida.py:391`
- **D-3 — bloqueado.** O cartório retorna `None` também quando existe célula e o julgamento é adiado ou o turno ainda está aberto. Distinguir esses casos exige alterar o contrato do cartório ou acrescentar consultas. Ambas as soluções excedem o aval. `app/ponto/services/cartorio.py:2475,2484,2537`

### RED e mutantes

| RED | Cura → defeito literal | Teste | [nao verificado]
|---|---|---|
| R1 | `11 if cls.RESPOSTA in atos else 12` → `12 if cls.RESPOSTA not in atos and atos & {cls.VALIDACAO, cls.RECUSA, cls.DEVOLUCAO} else 11` | `app/chamados/tests/test_c7_tela_admin_encerra.py:290` |
| R2 | `if mudaram & {'tipo', 'origem', 'timestamp', 'retratada_em'}:` → `if True:` ou `if marcou_retratacao:` | `app/api/tests/test_api_bater_pwa.py:98` e `app/chamados/tests/test_avisos_resolver_chamados.py:130` |
| R3 | Cura pendente. Defeito atual `cartorio.julgar_celula(colab, d)` sem emissão de aviso 1. RED escrito. | `app/chamados/tests/test_avisos_resolver_chamados.py:114` |
| R4 | Acrescentar indevidamente `avisar_resolver(1, None, colaborador_id=colab.pk, dia=d)` após o julgamento. Selo reforçado para igualdade exata. | `app/ponto/tests/test_selo_chokepoint_escrita.py:559,569` |

### Campos da batida

- `timestamp` — hora exibida e dia atribuído. `app/chamados/services/resolver_caso.py:48`, `app/ponto/turnos.py:3197`
- `tipo` — pareamento das batidas. `app/ponto/turnos.py:1389`
- `retratada_em` — inclusão no universo apurável. `app/ponto/turnos.py:3019`
- `origem` — incluída conforme D-2. Leitura direta pela lista [nao verificado].

**Pendente:** cura do D-3. O RED R3 ficou preparado para essa cura. Execução da suíte, mutantes, vizinhos, contagem efetiva de SQL e certificação [nao verificado]. [nao verificado]

## 28/12 12:17 · sessao 4e9b023f3d8e · ESCOPO-POR-BASE · leitura · origem=Code

RESUMO: achado | decisao encerrar | muda x_6 nao | proximo: guardar a copia e manter o perfil fechado | onde: CLAUDE.md:280

**1. Carimbo de leitura**

- x_7 confirma que carimbar uma mensagem mesmo quando o POST é recusado corresponde à decisão escrita de 13/07. Esse comportamento já existia no ar (`app/chamados/views.py:983`).
- A regressão verdadeira é carimbar depois da ação, incluindo mensagens criadas durante o próprio POST (`app/chamados/views.py:992`, `app/chamados/services/declaracao_texto.py:755`).

**2. Permissão vencida**

- Há dois valores guardados distintos. x_7 mostra `_competencias_do_request` no ar, mas `recortado_por_posto` chama diretamente `get_perfil`. A cópia acrescenta `_recortado_por_posto_do_request` (`app/colaboradores/mixins.py:132`, `app/colaboradores/mixins.py:197`).
- A existência do defeito específico no ar permanece [nao verificado]. Na cópia, a guarda da permuta reutiliza o recorte guardado (`app/ponto/portas/celula.py:1299`, `app/colaboradores/mixins.py:342`).
- O dado fornecido informa zero contas com esse perfil em 27/12. A ausência de contas cujo setor administrativo possa esconder esse perfil permanece [nao verificado] (`app/colaboradores/mixins.py:160`).
- **Bloqueio.** A lei exige ausência de produtor demonstrada para classificar como saldo e determina que dúvida bloqueia (`CLAUDE.md:167–171`).

**3. Retirada conferida contra x_3**

- `app/chamados/views.py:987–992,1064` — retirar a função auxiliar, suas chamadas e o argumento adicional. Restaurar `marcar_lidas` na entrada.
- `app/chamados/services/fio.py:861–877` — retirar o parâmetro `antes_do_parcial`, sua documentação e sua chamada.
- `app/chamados/services/validacao.py:547–548` — retirar o sinalizador. Conservar `sem_cache=True`.
- `app/chamados/services/declaracao_texto.py:710–711` — mesma retirada. Conservar a reconsulta.
- `app/chamados/tests/test_o199_aceite_de_folga_decide_o_dia.py:283–285` — deixam de valer as exigências de mensagem não lida, contador preservado e retrato integral idêntico.
- Permanecem válidas as verificações de GET, resposta comum, aceite autorizado e perda de setor durante o pedido (`app/chamados/tests/test_o199_aceite_de_folga_decide_o_dia.py:225–259,286–304`).
- Permanecem o recorte dos calendários, o admin de tipos, a economia de consultas e as reconsultas nas guardas alteradas (`app/escala/tests/test_escopo_do_supervisor.py:206,264,290`, `app/chamados/views.py:457`).
- A entrega perde a proteção do aviso de mensagem não lida na recusa e conserva a falha da permuta. Cumprimento integral dos quatro pontos [nao verificado] (`app/chamados/views.py:988`, `app/colaboradores/mixins.py:342`).

**4. Lei e provas**

- A retirada pura cabe como redução, sem nova volta, incluindo a eliminação do código órfão (`CLAUDE.md:172,280`).
- Antes do pouso seriam exigidos diff conferido contra o ar, REDs pertinentes, testes adversariais, suíte verde, conferência dos perfis amplos e resolução do bloqueio restante. Provas executadas [nao verificado] (`CLAUDE.md:21,166–178`, `app/docs/CORTES.md:2841`).

**5. DECIDIDO PELA LEI — ENCERRAR | contestável.** x_7 muda a classificação do carimbo, mas deixa sem prova a equivalência dos dois caches. O teto foi gasto e a redução proposta conserva um bloqueio (`CLAUDE.md:171,280`).

## 28/12 12:16 · sessao b69c2530590b · PILHA-DA-BATIDA-RECALCULO-INLINE · verificador · origem=Code

RESUMO: achado | bloqueia 6 | fila 2 | commit 6855bafea8d27d15a5a1e055bebb87b935196785 | proximo: corrigir na volta 2 e reconferir | onde: app/ponto/views.py:1431

## BLOQUEIOS

**1. CLASSE — conta esgotada invisível à medida. MESMA CLASSE de B2/B3.**

- **Contra-exemplo:** primeira conta da pessoa, ainda sem mensal nem `DiaPago`. Enquanto recuperável, ela entra no contador de espera. Na quinta falha, sai desse contador, mas continua fora dos universos medidos. A porta pode ficar verde sem tê-la comparado. app/folha/export.py:904-909, app/folha/porta_export.py:539-541,699-712, app/relatorios/management/commands/cartao_x_txt_divergentes.py:57-69.
- **Cura menor:** incluir as esgotadas sem mensal na conferência e declarar a impossibilidade de comparação quando faltar a referência gravada. Preservar o alcance atual do TXT.

**2. CLASSE — aprovação relata pessoa fora da seleção. MESMA CLASSE de B4.**

- **Contra-exemplo:** selecionar somente uma pessoa limpa quando outra, fora da seleção, aguarda sua primeira conta. A selecionada é aprovada. A tentativa de trancar consulta a empresa inteira e devolve o nome da pessoa não selecionada. O RED atual seleciona também uma pendente, impedindo que esse ramo seja alcançado. app/ponto/views.py:1344-1347,1431-1448, app/ponto/services/fechamento.py:1834-1840, app/ponto/tests/test_aprovacao_conta_pendente.py:91-106.
- Há ainda uma janela para troca de empresa entre a consulta da pendência e a busca do nome, pois a segunda consulta usa somente os IDs. Existe produtor de troca pelo cadastro. app/ponto/views.py:1374-1375, app/colaboradores/views.py:1562,1587-1591.
- **Cura menor:** preservar a recusa da tranca sob trava, limitar os nomes ao recorte do clique e conferir a empresa na busca dos nomes faltantes.

**3. CLASSE — total mensal gravado sem marca. MESMA CLASSE de B5.**

- **Contra-exemplo:** pessoa com intrajornada indenizada gravada e conta pendente. O cartão superior recebe a marca, mas o alerta separado de intrajornada continua exibindo o total sem qualificação. A página servida ao app usa esse mesmo espelho. app/templates/ponto/espelho.html:40,86-89, app/api/painel_do_app.py:44.
- **Cura menor:** aplicar `resumo_mes.marca_conta` também nesse alerta e conferir o total gravado positivo no RED.

**4. CLASSE — evidência truncada silenciosamente na auditoria. MESMA CLASSE de B5.**

- **Contra-exemplo:** pessoa pendente com 13 marcos irregulares publicados. HTML e PDF continuam limitados aos primeiros 12, mas retiram o aviso de que existem outros. O PDF deixa de informar a existência do décimo terceiro marco. app/templates/relatorios/furos.html:46, app/relatorios/furos_pdf.py:76-78.
- **Cura menor:** disponibilizar todas as evidências da pessoa pendente, sem restaurar o contador individual. O teste atual prova apenas uma evidência. app/relatorios/tests/test_furos_pdf_vocabulario.py:172-200.

**5. CLASSE — marca financeira vinculada à pessoa errada no PDF de validação. MESMA CLASSE de B5.**

- **Contra-exemplo:** duas pessoas da mesma empresa com código Domínio igual. A pendente entra no arquivo de validação e a outra fica retida. O mapa de identificação é preenchido com todos os itens, inclusive os retidos, permitindo que o segundo ID substitua o primeiro e suprima a marca. O cadastro permite informar esse código. app/folha/validacao_pdf.py:68-75,105-113, app/colaboradores/models.py:313-315, app/colaboradores/views.py:1512-1514,1582.
- **Cura menor:** transportar a pendência dos emissores efetivos até a seção do PDF e declarar eventual ambiguidade de identificação. A ocorrência de códigos duplicados em produção é [nao verificado].

**6. CLASSE — Gestão de HE desrespeita filtros operacionais. MESMA CLASSE de B6.**

- **Contra-exemplo:** abrir `estado=autorizado` ou `dono=admin` quando há uma pendente ausente da foto. Ela nasce com `dias=[]`. O filtro somente elimina a linha quando reduz a quantidade de dias, portanto essa pessoa atravessa ambos os filtros. app/ponto/services/gestao_he.py:285-286,375-386.
- O botão coletivo também usa `totais.colabs`, que agora inclui pessoas sem nenhum dia para decidir. Pode anunciar duas pessoas quando somente uma participa do ato. app/ponto/services/gestao_he.py:413-419, app/templates/ponto/gestao_he.html:80-81.
- **Cura menor:** excluir linhas vazias dos recortes operacionais e contar no botão somente as pessoas com dias alcançados pelo ato existente.

## FILA

1. **Custo excepcional de B7.** A pergunta por obrigação excepcional permanece. Além disso, a inclusão das pendentes sem furo amplia as chamadas ao calendário da auditoria. O mapa financeiro é reaproveitado, mas o calendário ainda realiza outras consultas por cartão. Custo efetivo [nao verificado]. app/ponto/services/conta_pendente.py:65-73, app/relatorios/furos.py:169-193, app/colaboradores/services/calendario.py:444,542.

2. **Cobertura dos testes sem fotografia.** Os testes anteriores passaram a criar pedidos pendentes. Convém conservar também os cenários originais sem fotografia e sem pedidos. Uma regressão nesses cenários não foi demonstrada. app/ponto/tests/test_tela_gestao_he.py:100-115, app/ponto/tests/test_tela_gestao_he_filtros.py:299-325.

## RESPOSTAS ÀS NOVE PERGUNTAS

1. **B2 — parcial.** A comparação real foi recuperada para esgotadas com mensal. Falta a esgotada sem mensal. app/relatorios/cartao_pela_celula.py:255-269.
   
   **B3 — fechou na classe das recuperáveis.** Os dois alcances incluem pessoas sem dado financeiro, deduplicadas por ID. app/folha/porta_export.py:538-541, app/relatorios/management/commands/cartao_x_txt_divergentes.py:57-59.
   
   **B4 — parcial.** Fechou o lote cego estável. A seleção ainda tem o caminho do bloqueio 2. app/ponto/views.py:1373-1383,1431-1435.
   
   **B5 — parcial.** Permanecem os bloqueios 3, 4 e 5.
   
   **B6 — parcial.** A ampliação da fotografia funciona, mas os filtros operacionais ficaram incompletos. app/ponto/services/gestao_he.py:267-286,375-386.
   
   **B7 — fechou no transporte autorizado.** Espelho e PDF recebem o mapa e o instante compartilhados. app/folha/porta_export.py:559,568, app/relatorios/pdf_espelho.py:325.

2. **Aprovar — parcial.** A pendente sem mensal aparece mesmo com outra trava e no segundo clique. A seleção e a troca concorrente de empresa ainda têm as lacunas do bloqueio 2. A reconferência sob trava permanece. app/ponto/views.py:1373-1383,1431-1448, app/ponto/services/fechamento.py:1668-1688,1832-1840.

3. **Medida — parcial.** Recuperável excluída e contada uma vez, cartão mostrando o gravado, esgotada com mensal comparada à apuração atual. Falta o caso do bloqueio 1. app/relatorios/cartao_pela_celula.py:70-83,258-269, app/relatorios/management/commands/cartao_x_txt_divergentes.py:57-80.

4. **Telas e PDF — incompletos.** Persistem total sem marca, evidência truncada e identificação ambígua nos bloqueios 3 a 5. As quantidades principais dos retidos e da prévia passaram a ficar vazias. app/folha/retidos_pdf.py:103-107, app/folha/views.py:961.

5. **Gestão de HE — parcial.** As novas pessoas são recortadas pela empresa vigente e competência solicitada, com busca, praça, posto e pessoa aplicados. Os filtros de estado e dono falham conforme bloqueio 6. Os botões individuais continuam condicionados aos dias reais existentes. app/ponto/services/gestao_he.py:267-286,358-386, app/templates/ponto/gestao_he.html:137,239.

6. **Tabela — nenhuma ordenação errada demonstrada em outra tela.** Zero explícito continua numérico. Ausências vão ao final nos dois sentidos. A reprodução com atributo vazio e texto numérico contraditório existe somente no teste, sem produtor real identificado. app/static/js/hasner-table.js:194-218, app/ponto/tests/test_fechamento_lista_conta_pendente.py:99-127. Comportamento efetivo no navegador [nao verificado].

7. **Proibido — nenhuma infração identificada no diff fornecido.** A nova comparação reutiliza a apuração existente em leitura, inclusive sua guarda de competência. app/relatorios/cartao_pela_celula.py:266, app/ponto/services/fechamento.py:2326-2333. Igualdade executada dos TXT e integridade dos registros históricos [nao verificado].

8. **Custo — pergunta financeira em lote nos caminhos corrigidos.** Existe uma apuração por esgotada, prevista em x_4, e o custo adicional dos cartões da auditoria apontado na fila. app/ponto/services/gestao_he.py:267, app/relatorios/views_pend.py:35-36, app/relatorios/cartao_pela_celula.py:266. Consultas efetivas [nao verificado].

9. **Testes e juiz — parcial.** O RED financeiro passou a chamar a medida real. O dublê final encaminha os novos argumentos. Os testes deixam escapar os contra-exemplos acima e perderam a cobertura original mencionada na fila. Nenhum auxiliar novo sem consumidor identificado. O juiz continua sendo `conta_pendente`. app/folha/tests/test_porta_conta_pendente.py:61-119, app/ponto/tests/test_botao_aprovar_le_o_juiz.py:250-251, app/core/juizes.py:330.

A cópia disponibilizada não contém metadados Git nem os diretórios de pista informados. Identidade independente do commit, placares, execução dos 44 defeitos plantados e resultados da suíte [nao verificado]. B1 e B8 permanecem encerrados conforme a triagem fornecida. [nao verificado]

## 28/12 12:13 · sessao 89eaf3b04e7e · FOLHA-GESTAO-ETAPA-3 · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 3 | commit cc1e1bce31d1d00efe763f2864edd0b43b451289 | proximo: suíte inteira e leitura final | onde: app/docs/CORTES.md:2964

### 1. B3 — Filtro conferido por inspeção

| Situação | Resultado no retorno do ato ou da seta |
|---|---|
| Sem escala | Conservada enquanto faltar escala. |
| Rescisão | Conservada enquanto pertencer à rescisão. |
| Pendentes | Conservada enquanto aberto sem turno aberto. |
| Aprovados | Ao reabrir, passa à situação vigente. |
| Turno aberto | Conservado enquanto houver turno aberto. |
| Sem âncora | Conservada enquanto persistir a trava. |
| Sem cálculo | Conservado até existir fechamento. |

As sete situações obedecem ao mesmo teste de pertinência, inclusive quando sobrepostas. `app/folha/services/gestao_fechamento.py:28-54`, `app/folha/views_gestao.py:163-178`

Pessoa desaparecida do recorte conserva o filtro, fecha o detalhe e apresenta a lista atualizada. `app/folha/views_gestao.py:164-198,224-227`

### 2. Segunda sessão

- Total e Pendentes continuam levando a Aprovados após aprovação externa, conforme V6. Contadores, linha e detalhe são reconstruídos. `app/folha/tests/test_gestao_volta1.py:78-98`, `app/folha/views_gestao.py:319-325`
- Sem escala conserva o filtro e atualiza os mesmos elementos. `app/folha/tests/test_gestao_volta1.py:111-135`
- F5 no endereço canônico conserva o filtro e relê os dados. A troca automática de situação pertence ao retorno do ato e da seta. `app/folha/views_gestao.py:162-198`

### 3. Empresa e cores

- Razão social e traço iguais aos da tela anterior. Empresa é vínculo obrigatório, e o leitor também protege o detalhe ausente. `app/templates/folha/_gestao_pessoa.html:25`, `app/templates/ponto/partials/painel_fechamento.html:7`, `app/colaboradores/models.py:321`, `app/folha/services/gestao_fechamento.py:123-125`
- Limites conferidos: 0 vermelho, 50 âmbar, 80 verde-lima, 100 verde. Espelho cego recebe roxo, ausência de cálculo conserva sua apresentação. `app/templates/folha/_gestao_pessoa.html:6-14`, `app/templates/ponto/_fech_linha.html:6-28`
- O parcial atende às colunas e ao detalhe por motivo da própria Folha. `app/templates/folha/_gestao_colunas.html:25,53`, `app/templates/folha/_gestao_lista.html:45`

### 4. Empresa inativa

A exclusão em Todas permanece. Existe o registro relacionado FOLHA-EMPRESA-ESCONDIDA. A medição de zero pessoas nas quatro competências foi fornecida pelo solicitante. Comprovação independente [nao verificado]. `app/docs/BACKLOG.md:3071`, `app/folha/services/gestao_fechamento.py:61-63`

### 5. Testes e fila [nao verificado]

W1, W2, W4 e W5 acusariam a retirada das respectivas curas. V6 acusa a supressão da troca necessária. `app/folha/tests/test_gestao_volta1.py:78-159`

1. **Construtor, testes:** uma condição que preservasse exclusivamente Sem escala ainda satisfaria W1, W2 e V6. Falta selar as demais sobreposições e o desaparecimento da pessoa. `app/folha/tests/test_gestao_volta1.py:78-135`
2. **Construtor, testes:** W5 cobre 49%, 50%, 80%, 100% e espelho cego. Faltam 0% e ausência de cálculo. `app/folha/tests/test_gestao_volta1.py:146-159`
3. **Sessão:** vincular ao registro a dispensa específica de B4 em Todas. Registro dessa dispensa na cópia [nao verificado].

**Limites:** hash independente, execução da pista, suíte, navegador e produção [nao verificado]. [nao verificado]

## 28/12 12:13 · sessao d6547e5deed1 · ESCOPO-POR-BASE · leitura · origem=Code

RESUMO: achado | mesma classe sim | decisao encerrar | proximo: guardar a copia e manter o perfil fechado | onde: CLAUDE.md:280

**1. Mesma classe entre os laudos**

- Bloqueio 1 — **sim**. x_2: “a mensagem recebida permanece não lida”. x_1: “Outra ação proibida passa a carimbar leitura”. São erros no mesmo carimbo. `app/chamados/views.py:988`.
- Bloqueio 2 — **sim**. x_2: “Cache permite autorização vencida durante o pedido”. x_1: “Permissão vencida ainda utilizável”. A segunda leitura encontrou outra porta da mesma classe. `app/colaboradores/mixins.py:342`.

**2. Carimbo de leitura**

- `71b1eccb7` — recusas em POST do supervisor não carimbavam. Para o DP, o carimbo ocorria antes da ação. Anexo x_3, trecho removido de `app/chamados/views.py:987`.
- `84434f72a` — carimba também nas recusas, salvo quando o sinalizador específico de folga foi preenchido. `app/chamados/views.py:988`.
- `0b4fe795c` — o comportamento histórico indicado é carimbar ao abrir o modal. A comparação exata do POST no commit em produção ficou [nao verificado]. `app/chamados/tests/test_selo_modal_pior_caso.py:18`.
- A regressão da recusa do supervisor está provada contra a cópia anterior. Contra o AR, [nao verificado].
- O DP também sofre uma mudança de comportamento. Uma nota criada durante o POST pode sair carimbada, pois a leitura agora acontece depois da ação. `app/chamados/services/declaracao_texto.py:755`, `app/chamados/views.py:992`.
- O DP perde o aviso de mensagem não lida. A mensagem continua no histórico, mas sai da contagem compartilhada. Se alguém efetivamente a leu, [nao verificado]. `app/chamados/services/painel.py:368`.

**3. Permissão vencida**

- A janela demonstrada pelo código é de um mesmo pedido HTTP, entre a guarda inicial e a escrita. `app/ponto/views_troca_de_plantao.py:42`, `app/ponto/views_troca_de_plantao.py:104`, `app/ponto/portas/celula.py:1299`.
- O cache já existia em `71b1eccb7`, conforme x_3. Sua existência no AR e a persistência entre pedidos estão [nao verificado].
- O caso específico do recorte exige uma conta cujo perfil efetivo passe a Supervisor de Posto. O dado fornecido informa zero dessas contas em 27/12. `app/colaboradores/mixins.py:145`, `app/colaboradores/mixins.py:200`.

**4. Classificação pelo PRINCÍPIO**

- **Bloqueio 1.** Regressão da volta e alteração silenciosa do estado de leitura. `CLAUDE.md:166`.
- **Bloqueio 2.** A cura ficou incompleta e contraria a exigência de recusar edição pelo servidor. Reprodução executada [nao verificado]. A dúvida bloqueia. `CLAUDE.md:168`, `CLAUDE.md:171`, `app/docs/LEIS.md:805`.
- Impacto atual dos quatro pontos em produção, segundo o dado fornecido, é zero. Minutos e competências afetáveis [nao verificado].

**5. DECIDIDO PELA LEI — ENCERRAR | contestável**

- O teto gasto permite reduzir ou encerrar pela saída existente. `CLAUDE.md:231`, `CLAUDE.md:271`, `CLAUDE.md:280`.
- Reduzir retirando o novo carimbo e seus sinalizadores poderia restaurar o comportamento anterior, mas deixaria a recusa com gravação de leitura. A permissão vencida na troca também continuaria aberta. `app/chamados/views.py:988`, `app/colaboradores/mixins.py:342`.
- A retirada pura cabe como redução, sem nova volta de construção, sujeita aos bloqueios e às provas exigidas. `CLAUDE.md:176`, `CLAUDE.md:280`.
- O restante não cumpriria integralmente o pedido de somente leitura. Encerrar pela trava de cadastro, mantendo o código guardado e o perfil indisponível. `app/docs/CORTES.md:2841`, `CLAUDE.md:271`.
- A chave das Contas segue sua ordem própria. `app/docs/LEIS.md:809`.

**6. Em português simples**

O aviso de mensagem não lida pode desaparecer após uma ação recusada. `app/chamados/views.py:988`.
Reduzir preservaria parte do trabalho, mas deixaria a proteção incompleta. `app/colaboradores/mixins.py:342`.
Encerrar adia a entrega dos quatro pontos e impede a exposição pelo perfil. `CLAUDE.md:271`.
A chave das Contas segue adiante. `app/docs/LEIS.md:809`.

## 28/12 12:12 · sessao eeb7ff2d9f9b · ESCOPO-POR-BASE · construtor · origem=Code

RESUMO: verde | produto 5 de 8, teste 12 de 20 | proximo: Code conferir RED, mutantes e suíte | onde: app/core/regra_contas_setores.py:32

A ressalva foi declarada na regra e aplicada exclusivamente à coluna Campo, conforme app/docs/CORTES.md:2878.

**Defeitos para contraprova**

1. Tirar a ressalva do template (app/templates/core/config/_contas_setores_setores.html:13).

   Antes: `<li>{{ nome }}{% if ressalva %} ({{ ressalva }}){% endif %}</li>`

   Mutante: `<li>{{ nome }}</li>`

   R10 deve falhar pela ausência do texto.

2. Estender a ressalva à Supervisão (app/core/regra_contas_setores.py:32).

   Acrescentar ao dicionário a entrada `('SUP', 'Faltas e atestados'): 'só os dias, sem motivo médico'`.

   R10 deve falhar pela ocorrência duplicada.

**Guarda**

R7 compara as listas de Só vê em app/core/tests/test_contas_setores_sombra.py:215. A estrutura original foi preservada em app/core/views_contas_setores.py:119, sem alterar R7.

R10 cobre ambas as cascas (app/core/tests/test_contas_setores_sombra.py:265).

LEI-AKITA: origem=app/core/regra_contas_setores.py:32, testemunha=app/core/views_contas_setores.py:116, RED=app/core/tests/test_contas_setores_sombra.py:265, quem-mais-le=só esta tela, juizes novos=0, padrao=Single Source of Truth

`git diff --check` passou. RED executado, mutantes, suíte e navegador [nao verificado], conforme o rito do construtor. [nao verificado]

## 28/12 12:09 · sessao ce9c51e587ee · ESCOPO-POR-BASE · leitura · origem=Code

RESUMO: achado | portas de login 4 | comandos que acham conta pelo nome 38 | perguntas de lei 0 | proximo: incorporar E1–E7 ao contrato e aos pedidos ainda fechados | onde: app/docs/CORTES.md:2876-2882

## E1. DOIS NOMES — B5.1, trecho novo do login

A virada troca o identificador da conta de equipe pelo código aprovado, conservando a mesma PK, senha, titular e histórico. Durante 90 dias, tanto o nome anterior quanto o código novo identificam essa mesma conta. Nos dois identificadores, maiúsculas e minúsculas são equivalentes. As demais contas continuam com a identificação vigente. `x_1_aval.txt:5`, `app/docs/CORTES.md:2882`, `app/core/identifiers.py:81-95`

### Portas de entrada

| Porta | Função que resolve o nome hoje |
|---|---|
| Site `/login/` | `login_view` → `autenticar_colaborador` → `username_para_login`. `app/core/urls.py:23`, `app/core/views.py:45-60` |
| API `/api/auth/login/`, casca UI | `api.views.api_login` → `autenticar_colaborador` → `username_para_login`. `app/api/urls.py:60`, `app/api/views.py:212-219` |
| API `/api/auth/login/`, núcleo | `api.views_core.api_login` → `autenticar_colaborador` → `username_para_login`. `app/api/urls_core.py:9`, `app/api/views_core.py:196-203` |
| Django `/admin/login/` | Autenticação nativa do Django, pela rota `admin.site.urls`. `app/config/urls.py:24`, `app/config/urls_ci.py:6`, `app/config/urls_public.py:7` |

São quatro implementações de entrada com nome e senha. As duas APIs possuem o mesmo endereço em configurações distintas. `app/config/urls.py:37`, `app/config/urls_core.py:6`

A WebView reaproveita o login do site quando precisa pedir nome e senha. Sua entrada direta utiliza token associado à conta. Deve receber prova própria do aviso após a entrada. `app/core/views.py:1241-1258`, `app/api/views.py:2994-3024`

### Fonte única

O resolvedor dos dois nomes ficará em `app/core/identifiers.py`, junto à normalização existente. Ele consulta a chave da virada, a reserva dos nomes e o prazo. O resultado é o identificador vigente da mesma conta.

- Site e duas APIs chegam ao resolvedor por `autenticar_colaborador`. `app/api/login_helpers.py:130-145`
- O Admin recebe um formulário de autenticação que chama o mesmo resolvedor antes da autenticação Django, preservando suas guardas. Arquivo proposto `app/core/admin.py`. `app/config/urls.py:24`
- O formulário do Admin público conserva o comportamento anterior, pois seu esquema possui configuração distinta das tabelas de negócio do cliente. `app/config/settings/saas.py:22-53`
- A validação de senha permanece na autenticação existente. `app/api/login_helpers.py:145`

**DIVERGÊNCIA — entrada administrativa pelo celular.** A API recusa contas administrativas no aplicativo nativo e no navegador móvel. O corte anterior também estabelece essa recusa. A expressão «toda porta» do novo aval deve ser aplicada à equivalência dos identificadores, observadas as admissões já existentes. Uma autorização de entrada administrativa no aplicativo contrariaria a lei vigente. `app/api/login_helpers.py:153-174`, `app/core/middleware.py:240-285`, `app/docs/CORTES.md:2403`

---

## E2. O PRAZO

A mesma linha persistida que guarda o estado da virada recebe `primeira_ativacao_em`, uma data civil local. O escritor da chave preenche esse campo somente na primeira ativação confirmada. Desligar e religar altera o estado da chave, preservando a data original. `x_1_aval.txt:5`, `app/docs/CORTES.md:2882`, `app/config/settings/base.py:94-96`

A aceitação temporária do nome antigo resulta da comparação:

`primeira_ativacao_em ≤ hoje < primeira_ativacao_em + 90 dias`

A comparação acontece na entrada. A projeção para a tela utiliza a mesma regra. Não haverá cron. `CLAUDE.md:12-14,26-29`, `x_1_aval.txt:5`

### Caso de origem

| Data, virada ligada | JSP01 | SUP01 |
|---|---|---|
| 28/12/2026, dia 1 | Entra | Entra |
| 27/03/2027, dia 90 | Entra | Entra |
| 28/03/2027, dia 91 | Recusa | Entra |

Datas calculadas pelo prazo de 90 dias do caso fornecido. `x_1_aval.txt:4-5`

Com a chave desligada, JSP01 volta a ser o identificador vigente, com o comportamento legado. Se a chave for religada depois de 27/03/2027, somente SUP01 ingressa pelo mecanismo novo. `x_1_aval.txt:5`, `app/docs/CORTES.md:2882`

### Aviso

Após uma entrada bem-sucedida, enquanto durar a transição:

> Seu login agora é SUP01. O antigo vale até 27/03/2027.

O aviso web utiliza o evento de login bem-sucedido e as mensagens das cascas existentes. Nas APIs, o aviso integra exclusivamente a resposta de sucesso. O cliente nativo que apresenta esse retorno está [nao verificado]. `app/core/signals.py:47-76`, `app/templates/base.html:338`, `app/templates/base_app.html:92`, `app/api/views.py:221-257`, `app/api/views_core.py:205-241`

### Coluna da lista de contas

**Ainda entra pelo antigo**

| Situação | Apresentação |
|---|---|
| Virada ligada, prazo válido e conta admitida | Sim — até DD/MM/AAAA |
| Prazo vencido | Não — prazo encerrado |
| Conta impedida de entrar | Não — conta impedida |
| Virada desligada | Vigente — Legado |
| Conta cujo nome permanece igual | — |

A coluna consulta a projeção do resolvedor de entrada e o estado vigente da conta. Seu significado é possibilidade de entrada pelo identificador antigo, independentemente de alguém ter usado esse identificador recentemente. `x_1_aval.txt:5`, `app/api/login_helpers.py:130-174`, `CLAUDE.md:12-14`

---

## E3. NOMES QUE NÃO SE REPETEM

A unicidade de `ContaEquipe.codigo` prevista no contrato é necessária. Hoje a tela antiga consulta `username__iexact` e cria o usuário em operações distintas, deixando uma janela de concorrência. `app/core/views_usuarios.py:275,291`

### Reserva permanente

Acrescentar ao M2 uma tabela `NomeReservadoConta`, com:

- Identificador normalizado, único no banco.
- Grafia de apresentação.
- Conta proprietária.
- Indicação de nome anterior ou código gerado.

O código e o nome anterior ficam reservados à mesma identidade. A reserva sobrevive ao prazo, ao retorno ao Legado e à exclusão eventual da conta. Nesse último caso, permanece como reserva histórica sem possibilidade de nova atribuição. `x_1_aval.txt:5`, `CLAUDE.md:26-29`

### Trava no banco

A migration própria da reserva instala a restrição de unicidade e uma proteção PostgreSQL sobre inserções e alterações de `auth_user.username`, inclusive aquelas feitas fora da Tela nova.

A proteção consulta a reserva e impede apropriação por outra conta. A criação de uma reserva também verifica os usernames atuais, incluindo contas inativas, com a comparação normalizada correspondente. A aplicação apresenta a recusa amigavelmente. O banco garante a integridade. `app/config/settings/prod.py:9-21`, `app/config/settings/saas.py:83-94`, `CLAUDE.md:26-29`

A necessidade de proteger a tabela de usuários diretamente decorre destes escritores:

- Criação da conta de equipe. `app/core/views_usuarios.py:262-309`
- Criação e alteração do identificador pessoal. `app/colaboradores/views.py:1409-1416,1549,1586`
- Admin nativo. `app/config/urls.py:24`
- Criação do usuário técnico. `app/core/utils.py:19`
- Criação do primeiro administrador do cliente. `app/tenants/bootstrap.py:34-37`

### Duas contas nascendo juntas

O escritor do M2 trava a linha do contador e da revisão, verifica o candidato, reserva o nome e cria a conta na mesma transação. As operações concorrentes de reserva e de escrita em `auth_user` usam a mesma trava do espaço de nomes do cliente.

A segunda criação espera a primeira finalizar e recebe o próximo código livre. Se houver colisão numa conversão obrigatória da tabela da virada, a ativação fica impedida até sua resolução na tabela aprovada. `app/colaboradores/services/estrutura.py:370-462`, `app/core/services/carga_semanal.py:39`, `CLAUDE.md:26-29`

Uma eventual diferença de caixa entre nomes legados alheios à migração deve conservar seu comportamento atual. Existência dessas colisões em produção [nao verificado].

**A sessão mede:** quais nomes antigos e códigos novos colidem, inclusive quando comparados sem distinção de maiúsculas, com qualquer outra conta ativa, inativa ou pessoal? Entregar os identificadores raspados das contas envolvidas. [nao verificado]

---

## E4. A TABELA DA VIRADA

### Conversões obrigatórias

| Nome anterior | Código novo |
|---|---|
| JSP seguido de número | SUP com o mesmo número |
| JDP seguido de número | DP com o mesmo número |
| GERENCIAJULIANI | GER01 |
| admin | admin |
| sistema | sistema |

`x_1_aval.txt:6`, `app/docs/CORTES.md:2882`

A tabela individual conserva a PK e acrescenta nome anterior, código reservado, pessoa ligada, setor, praças, direitos perdidos e ganhos, comandos dependentes, substituição da referência e estado da prova de cada comando. A classificação dos demais nomes integra a aprovação individual. `app/docs/CORTES.md:2876,2882`, `x_1_aval.txt:6-7`

### Comandos que procuram contas

Foram identificados 38 comandos, sendo 26 com procura direta e 12 que consultam a identidade técnica pelos auxiliares existentes. Os 20 comandos parametrizados podem receber o nome de uma conta que venha a mudar. `app/core/utils.py:7-19`, `app/pautas/services.py:72-93` e respectivos sítios abaixo.

Nos comandos a seguir, trocar o argumento de autoria baseado em username por PK estável. Preservar a validação de atividade, departamento e demais requisitos do autor. Os valores padrão de contas técnicas ficam ligados a suas identidades protegidas. `CLAUDE.md:26-29`

#### Procura por argumento digitado ou valor padrão

| Arquivo:linha | Nome procurado hoje | Mudança anterior à renomeação |
|---|---|---|
| `app/pautas/management/commands/suporte_hasner.py:50,55` | `admin`, padrão, ou `--por` digitado | PK do autor |
| `app/pautas/management/commands/pauta_dia_em_aberto.py:68,84` | `admin`, padrão, ou `--por` digitado | PK do autor |
| `app/colaboradores/management/commands/pauta_aparelhos_compartilhados.py:34,89` | `admin`, padrão, ou `--por` digitado | PK do autor |
| `app/colaboradores/management/commands/marcar_feriado_do_posto.py:34,118` | Identificador TI literal raspado ou `--por` digitado | PK aprovada do autor |
| `app/chamados/management/commands/arquivar_sem_dia_irrecuperavel.py:40,84` | Identificador TI literal raspado ou `--autor` digitado | PK aprovada do autor |
| `app/chamados/management/commands/arquivar_competencia_encerrada.py:71,86,98` | Identificador TI literal raspado ou `--autor` digitado | PK aprovada do autor |
| `app/chamados/management/commands/encerrar_perguntas_com_fato.py:24,64` | Identificador TI literal raspado ou `--por` digitado | PK aprovada do autor |
| `app/chamados/management/commands/bug_par_103.py:34,134` | `--autor` digitado | PK do autor |
| `app/chamados/management/commands/estoque_l130_instante_sem_texto.py:26,121` | `--autor` digitado | PK do autor |
| `app/chamados/management/commands/materializar_passivo_validado.py:53,193` | `--autor` digitado | PK do autor |
| `app/chamados/management/commands/validar_classe_a.py:51,105` | `--por` digitado | PK do autor |
| `app/folha/management/commands/pre_fechamento.py:38,82` | `--autor` digitado, padrão superusuário | PK do autor, conservando o padrão |
| `app/folha/management/commands/regerar_txt_dominio.py:39,57` | `--usuario` digitado | PK do autor |
| `app/ponto/management/commands/aplicar_janela_he_total.py:57,115` | `--usuario` digitado | PK do autor |
| `app/ponto/management/commands/rederivar_minutos_h06_comp11.py:203,214` | `--por` digitado | PK do autor |
| `app/core/management/commands/semear_aplicacao_convencao.py:43,87-88` | `--usuario` digitado, padrão `sistema` | PK ou identidade técnica |
| `app/ferias/management/commands/realinhar_concedidos_ferias.py:99,106` | `--por` digitado | PK do autor |
| `app/ferias/management/commands/pautas_de_ferias.py:44-45,102` | `--autor` digitado, padrão superusuário | PK do autor, conservando o padrão |
| `app/escala/management/commands/propostas_de_escala.py:20,53` | `--por` digitado | PK do autor |
| `app/escala/management/commands/corrigir_vinculo_vigencia.py:41,67` | `--usuario` digitado | PK do autor |

#### Procura por nome técnico fixo

| Arquivo:linha | Nome literal | Tratamento |
|---|---|---|
| `app/chamados/management/commands/backfill_fio_morto_e4b.py:458` | `sistema` | Identidade protegida |
| `app/chamados/management/commands/diff_e3_sombra.py:113` | `sistema` | Identidade protegida |
| `app/chamados/management/commands/smoke_chamados.py:69-71` | `sistema`, `_smoke_admin` | Identidade técnica e conta de teste |
| `app/ponto/management/commands/flip_automatico.py:60` | `sistema` | Identidade protegida |
| `app/ponto/management/commands/marcar_abandono_provisorio.py:36-39` | `sistema_bot` | Conferir identidade técnica na tabela antes de qualquer mudança |
| `app/core/management/commands/garantir_user_sistema.py:14` | `sistema` | Identidade protegida |

#### Procura pelos auxiliares de identidade técnica

Cada comando abaixo chega ao nome literal `sistema` por `get_user_sistema` ou `autor_sistema`. O segundo também pode selecionar um superusuário ativo conforme a regra de autoria existente. `app/core/utils.py:7-19`, `app/pautas/services.py:72-93`

| Arquivo:linha | Tratamento |
|---|---|
| `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:197` | Preservar auxiliar |
| `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:132` | Preservar auxiliar |
| `app/chamados/management/commands/dedup_perguntas_fato.py:106` | Preservar auxiliar |
| `app/chamados/management/commands/backfill_veredito_lavrado.py:161` | Preservar auxiliar |
| `app/chamados/management/commands/arquivar_prescritos.py:89` | Preservar auxiliar |
| `app/chamados/management/commands/migrar_data_evento_dia_do_turno.py:444,510` | Preservar auxiliar |
| `app/chamados/management/commands/silenciar_chamados_isentos.py:49` | Preservar auxiliar |
| `app/chamados/management/commands/fechar_becos_disputa.py:31` | Preservar auxiliar |
| `app/ponto/management/commands/reconciliar_vinculo.py:64` | Preservar auxiliar |
| `app/ponto/management/commands/reconciliar_fantasmas.py:172` | Preservar auxiliar |
| `app/core/management/commands/alarme_arvore.py:47` | Preservar auxiliar |
| `app/core/management/commands/alarme_esteira.py:51` | Preservar auxiliar |

### Outros consumidores de identificadores

Estes sítios ficam na conferência da virada, além dos 38 comandos de procura de conta.

| Arquivo:linha | O que faz |
|---|---|
| `app/chamados/management/commands/auditar_invariantes_chamados.py:1089` | Filtra autoria pelos nomes técnicos `sistema` e `sistema_bot`. Conferir por identidade estável. |
| `app/colaboradores/management/commands/diagnostico_login.py:56-57` | Testa o identificador pessoal. Preservar comportamento. |
| `app/ponto/management/commands/testar_pwa.py:135-145,403` | Testa credencial pessoal. Preservar comportamento. |
| `app/chamados/services/painel.py:262` | Filtra autoria de `sistema`. Preservar identidade técnica. |
| `app/chamados/services/verbos.py:267,276` | Filtra autoria de `sistema`. Preservar identidade técnica. |
| `app/colaboradores/queries.py:17-44` | Distingue logins pessoais por formato do identificador. Os novos códigos continuam textuais. |

### Crons e scripts

| Arquivo:linha | Consumidor e tratamento |
|---|---|
| `app/config/crons.py:444` | `reconciliar_fantasmas`, identidade técnica pelo auxiliar |
| `app/config/crons.py:465` | `pre_fechamento`, seleção padrão do autor |
| `app/config/crons.py:549` | `reconciliar_vinculo`, identidade técnica pelo auxiliar |
| `app/config/crons.py:600` | `auditar_invariantes_chamados`, autoria técnica |
| `app/config/crons.py:679` | `silenciar_chamados_isentos`, identidade técnica pelo auxiliar |
| `app/config/crons.py:737` | `fechar_becos_disputa`, identidade técnica pelo auxiliar |
| `app/config/crons.py:774` | `flip_automatico`, `sistema` |
| `app/config/crons.py:779` | `pautas_de_ferias`, seleção padrão do autor |
| `app/config/crons.py:827` | `suporte_hasner`, modo de leitura da fila |
| `app/config/crons.py:935,941,1305,1314,1543,1589` | Registro dos comandos manuais e técnicos correspondentes |
| `bin/placar_code.sh:229-231` | Consulta de leitura `suporte_hasner` |
| `bin/vigia_arvore.sh:173,182` | Executa `alarme_arvore` |
| `bin/sombra_mascara.py:60-76,97` | Trata identificadores pessoais e temporários. Conferir compatibilidade da reserva em prova futura. |
| `ops/smoke_migracao.sh:43` | Entrada de teste por credencial pessoal |

A sessão deve medir quais agendamentos instalados e operadores passam nomes aos 20 comandos parametrizados. A configuração real fora da cópia está [nao verificado].

### Telas

| Arquivo:linha | Tratamento |
|---|---|
| `app/core/views_usuarios.py:262-295` | Criação pelo nome digitado. Submeter à reserva permanente. |
| `app/templates/core/config/usuarios_ad.html:19,289-296` | Campo de nome da criação antiga. Preservar até a limpeza contratada. |
| `app/colaboradores/views.py:1409-1417,1549,1586-1587` | Identificador pessoal vindo do cadastro. Submeter à proteção do banco. |
| `app/config/urls.py:24` | Admin nativo. Submeter criação e edição à proteção do banco. |
| `app/core/views_usuarios.py:98,228,230` | Ordena por username e identifica membros por PK. |
| `app/templates/core/config/_ficha_usuario.html:25,28,39,59` | Ações identificadas pela PK. Username como apresentação. |
| `app/templates/core/config/_ficha_setor.html:50,59` | Conta identificada pela PK. |
| `app/templates/core/log_auditoria.html:20` | Filtro por ID da conta. |
| `app/core/atos_de_gestao.py:430-431` | Username na apresentação do histórico. Preservar identidade do registro. |

**A sessão mede:** quais PKs correspondem aos quatro valores padrão TI raspados, a `admin`, `sistema` e `sistema_bot`? Quais contas da tabela aprovada dependem de algum desses comandos? [nao verificado]

---

## E5. A PRAÇA DA CONTA

### Cadastro e fonte

A lista será a devolvida por `colaboradores.queries.pracas_visiveis()`, excluídas as praças chamadas `A definir` e `T`. É a fonte de praças ativas usada pelos filtros atuais. `app/colaboradores/queries.py:90-94`, `app/relatorios/views.py:129`, `app/chamados/services/painel.py:439,545`, `x_1_aval.txt:7`

A relação verdadeira de praças ativas em produção [nao verificado].

### Banco e escrita

No M2, em migration própria posterior à do M1, criar `ContaPraca`, com:

- FK protegida para `ContaEquipe`.
- FK protegida para `Praca`.
- Restrição única para o par conta/praça.

A praça pertence à conta. Trocar a pessoa ligada conserva as praças da conta. `x_1_aval.txt:7`, `app/colaboradores/models.py:177-193,670-690`

O escritor coordenador `contas_setores.py` substitui o conjunto de praças em uma única transação, sob revisão. Aceita uma ou mais praças cadastradas e elegíveis, por PK. Registra conta, ator, instante, conjunto anterior e posterior em auditoria estrita. `app/core/observ.py:94-145`, `app/core/models.py:349-380`, `CLAUDE.md:26-29`

A migration nasce sem atribuições inventadas às contas atuais. Durante a preparação, a ausência de escolha aparece como **A escolher**. A configuração completa exige uma ou mais praças válidas. Praça posteriormente inativada conserva sua referência histórica, com indicação de inativa. `app/colaboradores/services/estrutura.py:40-44`, `x_1_aval.txt:7`

### Tela T1

Exemplo de apresentação:

**SUP07 — colNN — Curitiba**

O código é gerado e imutável. O nome vem da ficha da pessoa da ligação viva ou do nome externo registrado nessa ligação. Conta sem pessoa apresenta **Vaga**. As praças vêm da relação cadastrada da conta. `app/colaboradores/models.py:320,670-692`, `app/colaboradores/services/estrutura.py:334-337`, `x_1_aval.txt:7`

O filtro Praça é cumulativo com os demais. Uma conta associada a duas praças aparece no resultado de cada uma e uma única vez na relação geral. Estender a pertinência por PK no aplicador universal, que hoje compara um valor escalar. `app/core/filtro.py:145-205`, `app/templates/core/_filtro_campos.html:75-79`, `app/docs/LEIS-UI.md:64-73`

**Texto obrigatório 

[truncado em 20000 de 37031 caracteres]

## 28/12 12:09 · sessao e9efb9f80fa5 · TXT-RESCISAO-DOMINIO · construtor · origem=Code

RESUMO: achado | produto 68 de 70, teste 157 de 170 | proximo: Code executar RED-CERTO, mutantes e suíte | onde: app/folha/services/rescisao_txt.py:119

## Decisões construídas

- **D-1 (B1)** — Guarda do corte alcança participantes de mensais de outras empresas, arquivos legados e pagamentos externos da origem. `app/colaboradores/services/estrutura.py:34`
- **D-2 (B2)** — Montagem recusa dia duplicado, informa a data, as competências e o caminho para refazer a conta antiga. `app/folha/services/rescisao_txt.py:119`
- **D-3 (B3)** — Montagem recusa HE gravada acima da parcela legítima e reconhece HE autorizada já lavrada em retrato. `app/folha/services/rescisao_txt.py:38`
- **D-4 (B3)** — Fotografia inclui `he_dias` e admite a segunda via do recibo anterior. `app/folha/services/rescisao_veredito.py:82`, `app/folha/services/rescisao_emissao.py:63`

## RED e mutantes

| RED | Defeito literal a reintroduzir | Sítio do teste | [nao verificado]
|---|---|---|
| R1 | Restaurar `ExportacaoDominio.objects.filter(empresa_id=empresa.pk)` como universo dos mensais. | `app/colaboradores/tests/test_empresa_corte_com_arquivo.py:58` |
| R2a | Retirar `or (a.empresa_id in origens and a.lista_participantes_em is None)`. | `app/colaboradores/tests/test_empresa_corte_com_arquivo.py:79` |
| R2b | Trocar `empresa_id__in=empresas` por `empresa_id=empresa.pk` na consulta da marca externa. | `app/colaboradores/tests/test_empresa_corte_com_arquivo.py:79` |
| R3 | Retirar o bloco `if repetidos:` que recusa antes da soma. | `app/folha/tests/test_rescisao_txt.py:394` |
| R4a | Retirar `recusas.append({'motivo': 'he_conta_por_refazer', 'data': data})`. | `app/folha/tests/test_rescisao_gaveta_he.py:63` |
| R4b | Retirar `he_dias=montagem.get('he_dias', {})` da fotografia. | `app/folha/tests/test_rescisao_emissao.py:121` |
| R5 | Substituir a comparação das horas gravadas com as devidas por `decisao.atualizada_em > linha.lavrado_em` para a decisão negativa. | `app/folha/tests/test_rescisao_txt.py:412`, `app/folha/tests/test_rescisao_emissao.py:146` |
| R6 | Restaurar `elif linha.evento_origem == 'retrato':`. | `app/folha/tests/test_rescisao_txt.py:429` |

Execução dos RED e dos mutantes [nao verificado].

## Três conferências

- **D-2 — Refazer resolve pela leitura do código.** O fechamento usa a janela vigente, o motor exclui os períodos de fora dela e a lavratura substitui as linhas da competência antiga. `app/ponto/services/fechamento.py:875`, `app/ponto/motor_calculo_v2.py:2848`, `app/ponto/services/dia_pago.py:380`. Execução pelo teste [nao verificado].
- **D-3 — Parcela legítima.** A extra declarada desloca o marco mesmo sem autorização da ponta excedente. A comparação usa as rubricas dos períodos já calculados pelo espelho. `app/ponto/motor_calculo_v2.py:1958`, `app/ponto/services/espelho.py:816`, `app/folha/services/rescisao_txt.py:53`.
- **D-4 — Recibo antigo.** A repetição reconhecida recompõe a versão guardada e admite a fotografia anterior ao campo. O download continua lendo o conteúdo armazenado. `app/folha/services/rescisao_emissao.py:63`, `app/folha/services/rescisao_emissao.py:87`, `app/folha/views_rescisao.py:326`.

## Achados nos vizinhos

Há seis expectativas antigas de emissão com HE gravada no mesmo dia excluído. Pela nova regra, passam a receber recusa. Previsão por leitura [nao verificado].

- `app/folha/tests/test_rescisao_txt.py:499`
- `app/folha/tests/test_rescisao_veredito.py:284`
- `app/folha/tests/test_rescisao_emissao.py:75`
- `app/folha/tests/test_rescisao_gaveta_he.py:127`
- `app/folha/tests/test_rescisao_gaveta_txt.py:159`
- `app/folha/tests/test_rescisao_previa.py:44`

A identificação da empresa de origem no histórico depende do nome textual registrado pelo cadastro. Alterações históricas desse nome não são comprováveis por PK nesse campo. `app/colaboradores/views.py:1661`, `app/colaboradores/services/estrutura.py:38`

O RED da autorização revogada usa uma fixture direta. A porta existente limita a revogação à recusa do sistema. `app/ponto/portas/he.py:521`

## Conferência da entrega

- AST dos nove arquivos modificados e `git diff --check` passaram.
- Acréscimo estimado por leitura de até duas consultas no corte e uma na prévia. `app/colaboradores/services/estrutura.py:34`, `app/folha/services/rescisao_txt.py:55`. Medição [nao verificado].
- Igualdade byte a byte do mensal prevista no teste `app/colaboradores/tests/test_empresa_corte_com_arquivo.py:58`. Execução [nao verificado].
- Certificação da cura, suíte e incidência na produção [nao verificado]. [nao verificado]

LEI-AKITA: origem=app/folha/services/rescisao_txt.py::montar_rescisao_txt, testemunha=DiaPago e DecisaoHE vigente, RED=R1 a R6, quem-mais-le=gaveta, fotografia, recibo e telas da empresa, juizes novos=0, padrao=Single Source of Truth

## 28/12 12:08 · sessao 789a6ed41596 · ESCOPO-POR-BASE · leitura · origem=Code

RESUMO: achado | leitores 76 | obedecem 5 | faltam 71 | pousos 7 | perguntas 5 | proximo: medir as sondas e levar o contrato ao Ronald | onde: app/colaboradores/mixins.py:198

## 1. Os leitores na main de hoje

Os 69 leitores anteriores continuam localizáveis. Outros sete passaram a ter portas próprias na main depois de 26/12. A base propriamente dita ainda não existe nos dois juízes de visibilidade. `app/colaboradores/mixins.py:198-265`, `app/docs/BACKLOG.md:3058,3069,3076`, `app/docs/CORTES.md:2331-2335`

**Como ler a classificação:**

- **SIM** — consulta os juízes existentes para determinar as pessoas ou os postos visíveis.
- **NÃO** — consulta sem esses juízes, usa somente uma parte deles ou possui outro universo autorizado.
- **FECHADO** — já recusa o Supervisor de Posto pessoal. Conta como NÃO no censo literal de consumidores dos dois juízes.

As cinco consultas protegidas da escala ainda condicionam o recorte ao perfil pessoal `supervisor_posto`. A futura conta SUP de base precisará entrar no recorte de leitura, preservando a diferença entre suas permissões de edição e as do Campo. `app/escala/escopo.py:8-24`, `app/colaboradores/mixins.py:192-194,322-335`, `app/docs/CORTES.md:2845,2877`

A coluna de destino descreve o contrato proposto para uma conta de uma base, quando ela tiver permissão para abrir a respectiva tela.

### Core — 12 leitores

| Nº | Tela ou leitor | Hoje | Destino para uma base | Onde |
|---:|---|---|---|---|
| 1 | Painel Operacional — indicadores de cobertura | NÃO | Postos cobertos, descobertos e sem escala da base | `app/core/views.py:627-656` |
| 2 | Painel Operacional — TV | NÃO | Postos, turnos, equipe e cobertura da base | `app/core/views.py:845-897` |
| 3 | Painel Operacional — grade e lotes | NÃO | Grade, presença e alertas da base | `app/core/services/painel_op.py:232-282`, `app/core/views.py:595-624` |
| 4 | Busca | NÃO | Pessoas, postos e chamados autorizados | `app/core/busca.py:116-177,207-216` |
| 5 | Saúde do Sistema | NÃO | Porta administrativa com universo geral | `app/core/views_config.py:595-618` |
| 6 | Gestão de Campo — Supervisores e Postos | NÃO | Equipes e postos da base, conforme módulo | `app/core/views_painel_campo.py:86-124` |
| 7 | Gestão de Campo — busca de candidatos | NÃO | Cadastro e atribuição pela gerência autorizada | `app/core/views_supervisao_campo.py:127-133,149-154` |
| 8 | Gestão de Campo — escolha de supervisor | NÃO | Gerência autorizada; transferência protegida | `app/core/views_supervisao_campo.py:136-145` |
| 9 | Gestão de Campo — Histórico | NÃO | Atos relativos aos alvos autorizados | `app/core/views_painel_campo.py:66-101` |
| 10 | Gestão de Campo — Dia a dia e PDF | NÃO | Histórico autorizado; recusa de alvo externo | `app/core/views_painel_campo.py:127-149,173-211` |
| 11 | Painel de Gestão | NÃO | Pessoas, empresas, turnos, batidas e alertas da base | `app/core/views.py:141-220,1152-1197` |
| 12 | Painel de Gestão — detalhe da batida | NÃO | Detalhe autorizado; ID externo recusado | `app/core/views.py:971-1020` |

### Colaboradores — 22 leitores

| Nº | Tela ou leitor | Hoje | Destino para uma base | Onde |
|---:|---|---|---|---|
| 13 | Vínculos — gaveta | NÃO | Pessoas e postos autorizados | `app/colaboradores/views.py:316-325,363-397` |
| 14 | Postos | NÃO | Postos e respectivos efetivos da base | `app/colaboradores/views.py:871-902` |
| 15 | Postos — gaveta e semana | NÃO | Equipe, posto e escala autorizados | `app/colaboradores/services/gaveta_posto.py:28-68` |
| 16 | Admitir colaborador | NÃO | DP autorizado; destino validado pelo juiz quando houver edição limitada | `app/colaboradores/views.py:1334-1338` |
| 17 | Editar colaborador | NÃO | Pessoa e destino autorizados | `app/colaboradores/views.py:1476-1481` |
| 18 | Benefícios VA/VT | NÃO | Pessoas e totais da base, se autorizado | `app/colaboradores/views.py:1929-1965,2017-2035` |
| 19 | Empresas | NÃO | Empresas presentes na base e respectivas contagens | `app/templates/colaboradores/empresas.html:40-41` |
| 20 | Praças | NÃO | Praças e postos da base | `app/colaboradores/views.py:662-667`, `app/templates/colaboradores/pracas.html:31` |
| 21 | Administração Django — Postos | NÃO | Administração global autorizada | `app/colaboradores/admin.py:33-44` |
| 22 | Administração Django — Aparelhos e autocomplete | NÃO | Administração global autorizada | `app/colaboradores/admin.py:75-93` |
| 23 | Revisão semanal — cercas dos postos | NÃO | Diagnóstico técnico geral, preservado para o serviço | `app/colaboradores/services/geofence_raios.py:35-101` |
| 24 | Vínculos — lista | NÃO | Pessoas, pendências e postos autorizados | `app/colaboradores/views.py:33-66,94-150` |
| 25 | Colaboradores | NÃO | Cadastro nominal da base | `app/colaboradores/views.py:1241-1315` |
| 26 | Postos — adicionar colaborador | NÃO | Candidatos autorizados para aquele posto | `app/colaboradores/views.py:738-759` |
| 27 | Administração Django — Colaboradores | NÃO | Administração global autorizada | `app/colaboradores/admin.py:48-51` |
| 28 | Gestão de Usuários | NÃO | Cadastro de contas reservado ao módulo correspondente | `app/colaboradores/views.py:1713-1724` |
| 29 | Painel Situacional — Saúde da Frota | NÃO | Pessoas e indicadores da base, incluindo os lotes seguintes | `app/colaboradores/views.py:2865-3115` |
| 30 | Disponibilidade | NÃO | Pessoas disponíveis, afastadas e voltando da base | `app/colaboradores/views.py:3118-3238` |
| 31 | Pendências de disputas | NÃO | Pessoas e pendências da base | `app/colaboradores/views.py:3304-3323` |
| 32 | Lançar Benefício | NÃO | Seletor de pessoas autorizadas | `app/colaboradores/views.py:2037-2083` |
| 33 | Benefícios — exportar CSV | NÃO | Arquivo do DP preservado; eventual relatório de base identificado | `app/colaboradores/views.py:2159-2187` |
| 34 | Solicitações VA/VT | NÃO | Pedidos e pessoas autorizados, inclusive na gaveta | `app/colaboradores/views.py:2315-2345` |

### Escala — 15 leitores

| Nº | Tela ou leitor | Hoje | Destino para uma base | Onde |
|---:|---|---|---|---|
| 35 | Plano de Folgas | **SIM** | Postos, vínculos, pessoas e folgas autorizados | `app/escala/views_plano_folgas.py:40-90` |
| 36 | Plano de Escalas | **SIM** | Escalas visíveis e contagens da base | `app/escala/views.py:214-257,352-450` |
| 37 | Plano de Escalas — pessoas por escala | **SIM** | Pessoas e total autorizado | `app/escala/views.py:455-465` |
| 38 | Plano de Escalas — busca de candidatos | **SIM** | Pessoas visíveis, aptas ao vínculo | `app/escala/views.py:567-591` |
| 39 | Calendários de Folga | **SIM** | Calendários visíveis, pessoas e contagens da base | `app/escala/views.py:624-651` |
| 40 | Excluir escala | FECHADO | Exclusão compartilhada protegida; nenhuma contagem externa revelada | `app/escala/views.py:488-511` |
| 41 | Plano de Folgas — alteração individual | FECHADO | Somente ação autorizada sobre vínculo da base | `app/escala/views_plano_folgas.py:150-193` |
| 42 | Plano de Folgas — aplicar em lote | FECHADO | Lote misto recusado integralmente | `app/escala/views_plano_folgas.py:197-271` |
| 43 | Plano de Escalas — desvincular pessoa | FECHADO | Somente pessoa e vínculo autorizados | `app/escala/views.py:595-619` |
| 44 | Calendários — aplicar | FECHADO | Recusa se alcançar vínculos externos | `app/escala/views.py:716-765` |
| 45 | Calendários — editar | FECHADO | Cadastro compartilhado protegido | `app/escala/views.py:656-712` |
| 46 | Plano de Escalas — editor | FECHADO | Recusa de alteração que alcance outra base | `app/escala/views_wizard.py:121-156` |
| 47 | Semana do posto — ranking | NÃO | Ranking da base quando consultado por conta limitada; serviço geral preservado | `app/escala/services/semana_do_posto.py:232-259` |
| 48 | Cadastro x Realidade — tela e PDF | NÃO | Relatório operacional de base, se autorizado, com universo explicitado | `app/escala/views.py:853-878` |
| 49 | Administração Django — Escalas de colaboradores | NÃO | Administração global autorizada | `app/escala/admin.py:32-48` |

As portas 40 a 46 já recusam o perfil pessoal pelo tratamento de `editar_escalas`. Para SUP de base, que poderá ter o nível Faz na Escala, é necessário validar o alcance do ato pelos juízes existentes. `app/colaboradores/mixins.py:322-335`, `app/docs/CORTES.md:2845,2877`

### Ponto — dois leitores

| Nº | Tela ou leitor | Hoje | Destino para uma base | Onde |
|---:|---|---|---|---|
| 50 | Inconsistências por posto | NÃO | Postos, lacunas, pessoas e chamados autorizados | `app/ponto/worklist.py:38-78`, `app/colaboradores/views.py:3326-3343` |
| 51 | Painel Operacional — disponíveis para cobertura | NÃO | Posto de destino e candidatos autorizados | `app/ponto/views.py:3283-3331` |

### Demais aplicativos — 18 leitores

| Nº | Tela ou leitor | Hoje | Destino para uma base | Onde |
|---:|---|---|---|---|
| 52 | Comunicados | NÃO | Pessoas, postos e destinatários autorizados | `app/comunicados/views.py:105-135` |
| 53 | Gestão de Férias | NÃO | Pessoas, saldos, agenda e indicadores da base | `app/ferias/views.py:24-104` |
| 54 | Inteligência Operacional | NÃO | Indicadores operacionais da base | `app/inteligencia/views.py:55-137` |
| 55 | Inteligência Operacional — gavetas dos indicadores | NÃO | Listas e números correspondentes à base | `app/inteligencia/views.py:202-319` |
| 56 | Cartões-ponto — busca de postos e escalas | NÃO | Opções e pessoas autorizadas | `app/relatorios/views.py:865-921` |
| 57 | Gerador de relatório — seletor de postos | NÃO | Postos autorizados | `app/relatorios/views.py:1563-1568` |
| 58 | Gerador de relatório — CSV e PDF | NÃO | Relatório com universo e totais da base | `app/relatorios/views.py:1495-1562` |
| 59 | Quem cobrar — furos no espelho | NÃO | Ranking e percentuais da base | `app/relatorios/views.py:1637-1715` |
| 60 | Cartões-ponto — busca de pessoa | NÃO | Somente pessoas autorizadas | `app/relatorios/views.py:841-862` |
| 61 | Retrato da folha — tela e PDF | NÃO | Documento integral por empresa e competência | `app/folha/views_retrato.py:199-246,297-353` |
| 62 | Folha | NÃO | Universo integral da empresa e competência | `app/folha/views_gestao.py:26-29,59-101,142-185` |
| 63 | Holerite — gaveta da competência | NÃO | Universo oficial e documentos individuais preservados | `app/holerite/views.py:252-295,415-487` |
| 64 | Meu atendimento — pergunta sobre posto | NÃO | Mantém as opções do atendimento pessoal | `app/chamados/services/disputa_emissao.py:353-362` |
| 65 | Resolver — lista | NÃO | Casos, pessoas, postos e contadores da base | `app/chamados/views_resolver.py:242-300` |
| 66 | Resolver — gaveta | NÃO | Caso e pessoa autorizados | `app/chamados/views_resolver.py:304-370` |
| 67 | IA — saúde | NÃO | Diagnóstico geral do serviço, com acesso administrativo próprio | `app/api/views_mensageria.py:596-667` |
| 68 | IA — pendências de cadastro | NÃO | Consulta limitada quando houver autorização por ferramenta | `app/api/views_mensageria.py:1221-1326` |
| 69 | IA — semana do posto | NÃO | Somente posto autorizado na consulta de uma conta | `app/api/views_mensageria.py:2082-2155` |

A Resolver chega a consultar `get_postos_visiveis`, mas somente para uma opção de filtro. O universo dos casos continua sem o recorte completo. Por isso o nº 65 permanece NÃO. `app/chamados/services/resolver.py:107-175`

### Os sete leitores adicionais

| Nº | Tela ou leitor | Hoje | Destino | Onde |
|---:|---|---|---|---|
| 70 | Gestão de Campo — gaveta do supervisor | NÃO | Supervisor e postos autorizados; gerência mantém a gestão geral | `app/core/views_painel_campo.py:154-168` |
| 71 | Carga semanal — lista de vigências | NÃO | Cadastro administrativo das regras | `app/core/views_config.py:475-480` |
| 72 | Carga semanal — vigência, encerramento e desativação | NÃO | Cadastro administrativo, com validação do alvo | `app/core/views_config.py:455-471,484-496` |
| 73 | Folha — abrir motivo | NÃO | Detalhamento do retrato integral autorizado | `app/folha/views_gestao.py:196-197` |
| 74 | Folha — abrir pessoa | NÃO | Detalhamento autorizado do retrato | `app/folha/views_gestao.py:200-205` |
| 75 | Resolver — decidir | NÃO | Validar pessoa e caso antes do ato | `app/chamados/views_resolver.py:393-421` |
| 76 | Resolver — decidir HE | NÃO | Validar pessoa e dias antes do ato | `app/chamados/views_resolver.py:425-446` |

Os nº 71 e 72 pertencem à carga semanal construída anteriormente e incorporada depois do censo. Os nº 70, 73 a 76 pertencem às novas apresentações de Gestão de Campo, Folha e Resolver. `app/docs/CORTES.md:2331-2335,2636`, `app/docs/BACKLOG.md:3058,3069,3076`

### Leitores que mudaram de lugar e outras portas

- A Gestão de Campo virou uma página com os quadros Supervisores e Postos. O endereço antigo de configuração redireciona para a nova apresentação. Os leitores 6 a 10 permanecem e a gaveta nº 70 foi acrescentada. `app/core/views_supervisao_campo.py:103-106`, `app/docs/BACKLOG.md:3075-3076`
- A IA geral já recusa o perfil pessoal Supervisor de Posto. Essa porta era tratada separadamente dos 69 na fatia 1. `app/core/ia_acoes.py:69-71`
- O Dashboard do Supervisor, o diagnóstico da gaveta, as rescisões e a troca de plantão continuam consumindo os juízes. Já estavam fora da contagem original. `app/core/views.py:342-358`, `app/colaboradores/views.py:3246-3247`, `app/folha/views_rescisao.py:29-109`, `app/ponto/views_troca_de_plantao.py:49`
- A busca de modelos de escala também passou a usar o recorte de catálogo. Era uma porta adicional conhecida no contrato da conta limitada. `app/escala/views.py:518-562`, `app/escala/escopo.py:18-24`

**Achado adicional.** O censo de 26/12 já deixava portas laterais de fora. Entre elas estão a gaveta cadastral de colaborador, Turnos abertos, Gestão de HE, Justificativas, Ausências, PDF de Férias, PDF de Inteligência e Raio-X da folha. Todas precisam entrar nas provas da fatia correspondente. A data de nascimento de cada uma após 26/12 está [nao verificado]. `app/colaboradores/views.py:1144-1169`, `app/ponto/views.py:382-421,782-975,1694-1748,2195-2358`, `app/ferias/views.py:761-791`, `app/inteligencia/views.py:496-608`, `app/folha/views_retrato.py:523-588`

### Fechamento da conta

| Grupo | Leitores | Obedecem aos juízes | Faltam |
|---|---:|---:|---:|
| Core | 12 | 0 | 12 |
| Colaboradores | 22 | 0 | 22 |
| Escala | 15 | 5 | 10 |
| Ponto | 2 | 0 | 2 |
| Demais aplicativos | 18 | 0 | 18 |
| Adicionais | 7 | 0 | 7 |
| **Total** | **76** | **5** | **71** |

Dos 71, sete já estão fechados ao perfil pessoal. Há, portanto, cinco leitores recortados, sete portas de edição protegidas pela recusa e 64 outros leitores a tratar. A conta resulta das tabelas acima.

Para o perfil futuro de base, a ativação ainda precisa chegar aos cinco leitores que já consomem os juízes. `app/escala/escopo.py:8-24`, `app/colaboradores/mixins.py:192-194`

## 2. Quem fica sem base

| Caso | Resposta de hoje | Contrato proposto |
|---|---|---|
| SUP sem base | Vê as empresas dos setores de supervisão | Aviso **Sem base cadastrada**, sem acesso operacional geral |
| Campo sem ligação viva ou sem posto | O perfil pessoal sem posto de supervisão recebe universo vazio | Campo recebe universo vazio e aviso |
| DP | Juiz de colaboradores integral | DP conserva o universo necessário ao cadastro, folha e contadores oficiais |
| Gerência | Todos os postos ativos; pessoas dos postos visíveis | Geral, incluindo pendências de atribuição |
| Financeiro | Juízes gerais | Preservar até a definição de sua conta na virada. O catálogo futuro não tem setor financeiro próprio |
| Sistema e TI | Juízes gerais | Saúde, auditoria e funcionamento técnico preservados no universo administrativo |
| Posto sem praça | A praça é obrigatória no modelo | Tratar eventual inconsistência cadastral pela gerência |
| Posto em A definir ou T | Pode aparecer no universo amplo | Destaque para gerência. Fora da atribuição de uma base |
| Pessoa sem posto | DP pode vê-la; o recorte por posto a exclui | Cadastro e pendência do DP; gerência acompanha a atribuição |
| Pessoa com vínculos em duas bases | Tem um posto cadastral e pode ter vínculos de escala em postos distintos | A regra de escala existente exige pessoa autorizada e posto do vínculo autorizado |

Fontes `app/colaboradores/mixins.py:145-265`, `app/colaboradores/models.py:230,321-322`, `app/escala/models.py:1127-1135`, `app/escala/escopo.py:8-15`, `app/docs/CORTES.md:2877-2882`, `x_1_aval.txt:7`, `x_2_escopo_por_base_1118.txt:1`.

Vale distinguir uma pessoa que **trabalha** em postos de duas bases de um supervisor que **supervisiona** postos de duas bases. A atribuição do Campo vem dos postos de que aquela pessoa é dona efetiva. A atribuição de SUP de base virá das bases cadastradas na conta. `app/colaboradores/services/estrutura.py:148-162`, `app/colaboradores/models.py:646-664`, `x_2_escopo_por_base_1118.txt:1`

Quantas pessoas e contas caem em cada situação [nao verificado].

## 3. Os totais que mudam de sentido

A mesma consulta autorizada precisa alimentar a lista, a paginação, a gaveta, o contador e a exportação. `CLAUDE.md:19-20,31-32`

| Tela ou arquivo | Números que passam a ser da base | Rótulo proposto e fonte |
|---|---|---|
| Painel Operacional e TV | Postos, cobertos, descobertos, sem escala, turnos, previsto, presente, alertas e percentuais | **Cobertura da base**. `app/core/views.py:627-656,845-897` |
| Painel de Gestão | Colaboradores, empresas, batidas, justificativas, turnos e alertas | **Movimento da base no período**. `app/core/views.py:182-220,1152-1197` |
| Gestão de Campo | Supervisores, postos, equipes, pessoas em turno e carga | **Equipe da base**. `app/core/views_painel_campo.py:86-124` |
| Postos, Empresas e Praças | Quantidades de postos e colaboradores | **Postos e colaboradores da base**. `app/colaboradores/views.py:871-902`, `app/templates/colaboradores/empresas.html:40-41` |
| Vínculos e Cadastro | Total cadastral, pessoas sem vínculo, sem escala e completos | **Cadastro visível da base**. `app/colaboradores/views.py:33-66,1241-1315` |
| Saúde da Frota | Ativos, logaram, fora do posto, push, dormentes, em turno e justificativas | **Situação da base**. `app/colaboradores/views.py:2865-3115` |
| Disponibilidade | Disponíveis, parados, voltando e dias | **Disponibilidade da base**. `app/colaboradores/views.py:3118-3238` |
| Benefícios VA/VT | Com lançamento, sem lançamento, cancelados, solicitações e valores exibidos | **Benefícios da base**. `app/colaboradores/views.py:1929-1965,2017-2035` |
| Disputas | Pessoas, casos e dias | **Pendências da base**. `app/colaboradores/views.py:3304-3323` |
| Plano de Escalas | Pessoas por tipo, total em uso, filhos e pessoas afetadas | **Pessoas da base nesta escala**. `app/escala/views.py:352-465` |
| Calendários de Folga | Pessoas vinculadas | **Pessoas da base neste calendário**. `app/escala/views.py:624-651` |
| Semana do posto | Buracos, extras, explicados e pares | **Semana dos postos da base**. `app/escala/services/semana_do_posto.py:232-259` |
| Cadastro x Realidade | Pessoas, ocorrências, ranking, anomalias e previsto sem explicação | **Cadastro x Realidade da base**. `app/escala/services/cadastro_realidade.py:949-967,1261-1285` |
| Inconsistências por posto | Lacunas, postos, chamados e sem classificação | **Inconsistências da base**. `app/ponto/worklist.py:38-78` |
| Cobertura | Quantidade de candidatos | **Disponíveis da base**. `app/ponto/views.py:3283-3331` |
| Comunicados | Destinatários e leituras | **Destinatários da base**, quando houver recorte. `app/comunicados/views.py:105-121` |
| Gestão de Férias e PDF | Em gozo, começam em 30 dias, avisos, vencendo, vencidas, sem agendar, gozadas e solicitações | **Férias da base**. `app/ferias/views.py:33-43`, `app/relatorios/services.py:298-318` |
| Inteligência Operacional e PDF | Pessoas por situação, postos sem equipe/GPS, inconsistências, HE, DSR, alertas, médias, rankings e benefícios | **Indicadores da base**. `app/inteligencia/views.py:64-155,496-608` |
| Gerador de relatório — PDF/CSV

[truncado em 20000 de 35399 caracteres]

## 28/12 12:06 · sessao 08a24c55de2e · ESCOPO-POR-BASE · construtor · origem=Code

RESUMO: verde | produto 84 de 90, teste 165 de 165 | proximo: Code conferir RED-CERTO e suíte | onde: app/colaboradores/views.py:1611

- D-1 — Acrescentado `reexibir=_reexibir()` à recusa do CPF. `app/colaboradores/views.py:1611`.
- D-2 — Liberado o banco de teste e dublada a trava da conta. Preservados os 16 candidatos e todas as asserções. `app/core/tests/test_destino_volta.py:16,31-35,92-116`.
- D-3 — A recusa exige que o campo nome contenha o valor digitado. `app/core/tests/test_chave_contas.py:711`.
- D-4 — Retiradas cinco linhas exclusivamente vazias da BASE, nas linhas 264, 284, 292, 683 e 688 de `app/core/tests/test_chave_contas.py`. A comparação da AST confirmou que a única mudança sintática foi a nova asserção.

**Mutante literal** — retirar `, reexibir=_reexibir()` de `app/colaboradores/views.py:1611`. A resposta HTMX voltaria a ser 204, atingindo o contrato e a nova asserção. `app/core/respostas.py:169-183`.

Teto conferido pelo `git diff --numstat` solicitado. Apenas os três arquivos autorizados foram alterados.

Execução da suíte, RED e morte do mutante [nao verificado]. Certificação pendente pelo Code. [nao verificado]

## 28/12 12:05 · sessao e9e5be465afb · - · - · origem=Ronald (tmux)

E4 conferido na cópia.

- **38 comandos** com procura explícita de conta por nome: 26 diretamente e 12 pelo auxiliar de identidade técnica.
- Entre os 26 diretos, 20 aceitam nome digitado em argumento, inclusive sete com padrões `admin` ou uma conta TI.
- Os seis restantes procuram identificadores técnicos fixos, incluindo `sistema_bot`, cuja identidade precisa ser preservada. `app/ponto/management/commands/marcar_abandono_provisorio.py:36-39`
- O inventário completo, com referências individuais, crons, scripts, telas, propostas de substituição por PK e perguntas para a sonda, foi enviado ao agente principal.

A criação antiga confere `username__iexact` antes de criar o usuário. Isso exige proteção transacional e reserva persistente também nas demais portas de gravação. `app/core/views_usuarios.py:275,291`

Nenhuma produção, sombra, suíte ou contêiner foi acessado. Nenhum arquivo foi alterado. [nao verificado]

## 28/12 12:05 · sessao 651f00329a0a · ESCOPO-POR-BASE · verificador · origem=Code

RESUMO: bloqueia 4 | fila 4 | commit 4f0919a47f2926f27484881390f23f55abd5a46e | proximo: uma volta de cura e contraprova | onde: app/config/settings/base.py:84

**Bloqueadores**

1. **Cache da IA.** Todo `render()` das novas rotas executa `estado_ia`. Com cache vazio, consulta o serviço e grava estado compartilhado por 60 segundos. `never_cache` não impede essa escrita interna. app/core/views_contas_setores.py:144,154,167; app/config/settings/base.py:84; app/core/context_processors_ia.py:23-29.
2. **Cache de pautas.** O mesmo caminho executa `badge_pautas`. Para superusuário staff, cache vazio provoca gravação do contador compartilhado por 30 segundos, inclusive na gaveta. app/config/settings/base.py:85; app/pautas/context_processors.py:16-33.
3. **Efeitos da casca.** Ambas carregam `pwa.js`, que grava configuração NTP no IndexedDB ao abrir. Superusuário sem `is_staff` também recebe a marca de colaborador, podendo disparar sincronização de batidas, inscrição push e ping geográfico automaticamente. Há escritores nessas portas. app/templates/base.html:16,20; app/templates/base_app.html:16,20; app/static/pwa.js:92,128,153,246,324-338,404,419; app/ponto/views.py:1998,3214.
4. **Regra de Campo incompleta.** O corte restringe Faltas aos dias, sem motivo médico. A coluna apresenta Faltas e atestados em Só vê sem essa restrição. x_4_corte_com_a_regra.txt, item (4); app/core/regra_contas_setores.py:30; app/templates/core/config/_contas_setores_setores.html:13-15.

**1. Gravação**

- As views novas diretamente consultam contas, ligações e direitos. Último acesso é leitura de `last_login`. Não há escritor próprio nem chamada de trilha. app/core/views_contas_setores.py:44-114.
- O middleware de trilha estabelece contexto temporário. O registro operacional de acesso continua configurado. app/core/middleware.py:76-82,111-120; app/gunicorn.conf.py:42,48.
- Efeitos do backend Django sobre sessão inválida ou expirada e sinais em execução [nao verificado].

**2. Quem entra**

- Ambas exigem usuário ativo e superusuário. Inativo com sessão identificável recebe 404. Colaborador e conta comum recebem 404. Superusuário sem equipe pode entrar, mas a gaveta só aceita contas staff ativas. app/core/views_contas_setores.py:25-45,158-161.
- `app=1` escolhe casca. HTMX passa pela mesma guarda. POST, PUT, PATCH, DELETE, HEAD e OPTIONS encontram `require_GET` antes da view. O `csrf_exempt` não libera esses métodos. app/core/utils.py:84-92; app/core/views_contas_setores.py:27-41,143.
- `never_cache`, middleware `NoStoreHTML` e `hx-history="false"` protegem a resposta. app/core/views_contas_setores.py:28; app/core/middleware.py:202-214; app/templates/core/config/contas_setores.html:4.
- Na saas_ui, o gate de plataforma antecede a guarda. Não encontrei escape para leitura dos dados. app/config/settings/saas.py:67-77; app/core/middleware.py:253-288.

**3. Direitos de hoje**

- Os 33 são consultados individualmente por `tem_acao`, inclusive a exceção de editar escalas para recortado por posto. O cache de permissões fica no objeto da conta durante a leitura. app/core/views_contas_setores.py:63-68; app/colaboradores/mixins.py:322-335.
- O catálogo da cópia tem 33 direitos, conforme migrations 0034:7, 0035:5, 0036:6, 0037:5, 0038:5, 0055:20 e 0058:9 de `app/colaboradores/migrations/`. Existe também a pergunta sem direito cadastrado `ver_escala`, expressamente tratada pelo corte. app/escala/views.py:25,864.
- Igualdade dos 33 nas contas reais de produção [nao verificado].

**4. Conferência da regra**

- DP — Cadastro, Faltas, Férias, Benefícios e Folha conferem, incluindo `gerir_usuarios` em Cadastro e Folha. app/core/regra_contas_setores.py:8-12.
- SUP — Ponto, Escala, Postos e Hora extra conferem integralmente nos direitos enumerados. app/core/regra_contas_setores.py:13-17.
- GER — Gestão de campo, Reabrir período e Contas da equipe conferem na projeção dos direitos atuais. app/core/regra_contas_setores.py:18-20.
- TI — Sistema confere. Auditoria e saúde usam `ver_saude_sistema`. app/core/regra_contas_setores.py:21; app/core/views.py:692-695; app/core/views_config.py:595-596.
- CAMPO — Minha equipe confere. A ressalva de Faltas é a diferença do bloqueador 4. app/core/regra_contas_setores.py:22,30.
- As cinco listas de Só vê conferem nos módulos enumerados. Os cinco acompanhantes e os cinco usos de `gerir_usuarios` também conferem. app/core/regra_contas_setores.py:24-32,68-74.

**5. Níveis, ganhos e perdas**

- Todos os direitos de fazer dão Faz, alguns dão Em parte, algum de ver dá Vê, demais dão Nada. Módulo sem ver ou com fazer único funciona pela mesma regra. app/core/views_contas_setores.py:53-60.
- A ordem da comparação está correta. Superusuário e A decidir ficam sem contagem na lista. A gaveta permite comparação hipotética. app/core/views_contas_setores.py:20,71-114,162-173.
- No caso de teste JSP06, com 32 direitos e sem `gestao_campo`, resulta SUP, um ganho e nove perdas. A distribuição exata dos direitos dessa conta em produção [nao verificado]. app/core/tests/test_contas_setores_sombra.py:23-38,56-57,113.

**6–8. Pessoas, filtro e regressão**

- JSP e JDP definem SUP e DP, sem distinguir maiúsculas de minúsculas. Outros prefixos ficam em A decidir. app/core/regra_contas_setores.py:3; app/core/views_contas_setores.py:48-50.
- Ligação encerrada fica fora. Pessoa desligada com ligação ainda viva permanece. Sem ligação aparece Vaga. Duas ligações vivas para a mesma conta são impedidas pela constraint. app/colaboradores/services/estrutura.py:334-337; app/colaboradores/models.py:685-688; app/core/views_contas_setores.py:100-111.
- Setor é opt-in no leitor e na apresentação. app/core/filtro.py:70-81,175-188,245-249; app/templates/core/_filtro_campos.html:73,100.
- Telas que usam filtro e campos compartilhados — Tipos de escala, Holerite, Retrato da folha, Gestão da folha e Contas e setores. app/templates/escala/tipos_lista.html:71; app/templates/holerite/_drawer_celula.html:49; app/templates/folha/retrato_folha.html:52; app/templates/folha/gestao.html:22; app/templates/core/config/contas_setores.html:18.
- Outros leitores do filtro incluem Painel de campo e Resolver. app/core/views_painel_campo.py:94,110; app/chamados/views_resolver.py:56; app/chamados/services/resolver.py:99.
- Rotas novas específicas, sem colisão identificada. Hub e tela antiga mantêm a guarda por `gerir_usuarios`. app/core/urls.py:45-104; app/core/views_config.py:17,37; app/core/views_usuarios.py:16,93-98.

**9. Testes e fila da obra** [nao verificado]

- ORIGEM é matriz escrita à mão, independente da tela. R4 compara com o juiz real. app/core/tests/test_contas_setores_sombra.py:23-38,136-144.
- **F1.** Login e 405 permitem descobrir a existência da rota. O 404 da guarda não garante indistinguibilidade do 404 do resolver. Na saas_ui, o gate pode antecipar um 403. app/core/views_contas_setores.py:27-41; app/core/middleware.py:283-288.
- **F2.** Filtrar enquanto a gaveta está aberta remove `conta` e `ver_como` do endereço, comprometendo a reabertura após recarga. app/core/views_contas_setores.py:145; app/templates/core/config/contas_setores.html:30-59.
- **F3.** Duas consultas em lote para contas e ligações. Estimativa adicional de duas a quatro por conta comum pelas permissões e pelo perfil. Superusuário tem retorno imediato. R6 substitui o juiz por mock, portanto não comprova o custo real com 40 contas. Tempo e contagem efetiva [nao verificado]. app/core/views_contas_setores.py:129-132; app/colaboradores/mixins.py:145-172,322-335; app/core/tests/test_contas_setores_sombra.py:170-184.
- **F4.** R1 e R9 podem passar com as escritas apontadas. O instantâneo não cobre sessão, cache, IndexedDB nem registros de ponto e push. O navegador verifica métodos apenas das rotas novas. app/core/tests/test_contas_setores_sombra.py:45-48,55,85-107; app/core/tests/test_smoke_contas_setores.py:62-77.

Certificação independente dos 18 mutantes, suíte, hash Git da cópia e sonda individualizada de produção [nao verificado]. [nao verificado]

## 28/12 12:05 · sessao 9ad296690607 · - · - · origem=Ronald (tmux)

E1–E3 conferidos. Quatro implementações de login com nome e senha, incluindo as duas variantes da API. A ponte WebView emprega token vinculado à conta e deve ser testada separadamente. `app/core/urls.py:23-24`, `app/api/urls.py:60-65`, `app/api/urls_core.py:9`, `app/config/urls.py:24`

O prazo inclusivo do caso de origem termina em 27/03/2027. Em 28/03/2027, somente SUP01 continua aceito na virada. A data inicial e as reservas sobrevivem ao retorno ao Legado. Proposta baseada no aval fornecido e no fuso declarado em `app/config/settings/base.py:94-96`.

A reserva exige proteção no banco que alcance tanto a criação pelo escritor novo quanto os escritores existentes. A verificação antecipada por `username__iexact` é insuficiente para impedir corridas e colisões entre tabelas. `app/core/views_usuarios.py:275,291`, `app/colaboradores/views.py:1409-1416,1549,1586`

As guardas administrativas no aplicativo e celular permanecem exigíveis. A equivalência dos nomes permite autenticar a mesma identidade dentro das portas que atualmente admitem aquela conta. `app/api/login_helpers.py:153-173`, `app/core/middleware.py:240-285`

Nenhum arquivo foi alterado.

## 28/12 12:05 · sessao 74105ab5e065 · - · - · origem=Ronald (tmux)

**Escala e Ponto, 17 leitores do contrato:** 5 já usam os juízes, 7 escritores estão fechados ao supervisor de posto pelo corte de 27/12 e 5 continuam sem recorte suficiente. `app/escala/escopo.py:8-24`, `app/colaboradores/mixins.py:322-335`, `app/docs/CORTES.md:2845`.

Nenhum leitor comprovadamente nascido depois de 26/12 nesses aplicativos. A revisão de par-relâmpago precede o censo, conforme `app/docs/BACKLOG.md:2701`. A cobertura de campo móvel permanece registrada, conforme `app/docs/BACKLOG.md:3052-3053`.

O predicado que ativa o recorte da escala também bloqueia a edição. A futura conta SUP por base precisa preservar os direitos definidos em x_6 e as recusas específicas do setor Campo. `app/colaboradores/mixins.py:192-194,322-335`.

Censo individual, omissões anteriores, totais e estimativas encaminhados ao agente principal. Nenhuma gravação ou suíte executada. [nao verificado]

## 28/12 12:04 · sessao 2eb8a09cdcc4 · - · - · origem=Ronald (tmux)

**E5 — Praça da conta.** A seleção provém de `pracas_visiveis()`, fonte dos filtros atuais, acrescentando a exclusão de `A definir` e `T` em uma única consulta compartilhada pela Tela e pelo escritor. `app/colaboradores/queries.py:90-94`, `app/chamados/services/painel.py:439,545`, `app/relatorios/views.py:129`

Criar `ContaPraca` em migration própria do M2, posterior à M1, com FKs protegidas para `ContaEquipe` e `Praca` e unicidade do par. Validar uma ou mais praças elegíveis por conta configurada, na gravação e no portão da virada. A migration começa sem atribuir praças às contas existentes. As praças posteriormente inativadas conservam seu histórico, com indicação de inativa. `app/colaboradores/models.py:177-193`, `app/colaboradores/services/estrutura.py:40-44`, `app/docs/CORTES.md:2876`

O coordenador `contas_setores.py` proposto grava o conjunto inteiro em uma transação, sob a revisão da configuração. Registra ator, instante, conta, PKs anteriores e posteriores mediante `evento(estrito=True)`. Registrar o modelo e seu escritor na família cadastro. `app/core/observ.py:94-145`, `app/core/models.py:349-380`, `app/core/portas.py:86,461-471`

A lista apresenta código imutável, nome da ficha da pessoa ligada ou nome externo, e todas as praças. Sem ligação, mostra Vaga. Sem praça atribuída na preparação, mostra A escolher. Texto da tela: **“A praça é uma etiqueta da conta. Ela ainda não limita o que esta conta vê.”** Onde alcança permanece Empresa toda. `app/colaboradores/models.py:320,670-692`, `app/colaboradores/services/estrutura.py:334-337`, `app/docs/CORTES.md:2880-2882`, x₁(3) fornecido.

Reutilizar o filtro universal por pertinência do PK de praça à coleção da conta, estendendo seu aplicador atual, que usa igualdade escalar. Cada conta aparece uma vez na lista geral, e aparece no resultado de cada praça à qual está ligada. Preservar filtros cumulativos e contadores pelo mesmo universo. `app/core/filtro.py:34-48,145-205`, `app/templates/core/_filtro_campos.html:75-79`, `app/docs/LEIS-UI.md:64-73`

**Prova dos juízes.** Perfil lê grupo, setor, colaborador e staff. Postos visíveis leem setor/empresa, postos efetivamente supervisionados ou posto pessoal. Colaboradores visíveis leem empresa, postos ou pessoa. `tem_acao` lê permissões e o recorte por posto. Escala consome esses juízes, e Chamados lê competências e dono do assunto. `app/colaboradores/mixins.py:101-174,192-263,315-329`, `app/colaboradores/services/estrutura.py:148-163`, `app/escala/escopo.py:8-25`, `app/chamados/utils.py:31-72`. O seletor territorial do Resolver recebe praças dos postos visíveis. `app/chamados/services/resolver.py:108-124`. A dívida dos leitores globais fica na obra futura registrada. `app/core/views.py:654-658,845-847`, `app/docs/BACKLOG.md:2950`

**E6 — M2.** Acrescentar `app/colaboradores/models.py`, migration própria, `app/colaboradores/queries.py`, `app/colaboradores/services/contas_setores.py`, `app/core/portas.py` e os testes de escritor/migration. RED para praça inexistente, digitada, inativa, excluída ou conjunto vazio, concorrência/duplicação, falha da trilha, troca de pessoa preservando a etiqueta e alteração da etiqueta mantendo todas as ações e universos de alcance. Plantar, respectivamente, supressão da validação, trava/constraint, trilha estrita, FK errada para pessoa e filtro territorial indevido no juiz. Estimativa adicional de 90–150 linhas de produto e 100–170 de teste. Total M2 590–950/500–820 [nao verificado]. Cabe tecnicamente na volta ainda disponível, mantendo o escopo restrito à etiqueta. `app/docs/CORTES.md:2876`, `CLAUDE.md:277-281`.

**E6 — T1.** Acrescentar `app/core/views_contas_setores.py`, `_contas_setores_contas.html`, `_contas_setores_conta.html`, `app/core/filtro.py`, componente universal se necessário, `test_contas_setores_tela.py`, `app/core/tests/test_contract_filtro_universal.py` e smoke nas duas cascas. RED para filtro pela segunda praça de uma conta, contagem sem duplicação, AND com outros filtros, nome da ficha, código imutável e presença do aviso. Plantar igualdade escalar, duplicação por join, OR, uso do username como nome, permitir alteração do código ou omitir aviso. Estimativa adicional de 55–100 linhas de produto e 75–125 de teste. Total T1 505–750/325–575 [nao verificado], sem a coluna do login antigo, entregue na virada. Cabe na primeira das duas voltas previstas para a Tela. `app/core/filtro.py:159-205`, `app/core/tests/test_contract_filtro_universal.py:113-121,175-196`, `app/docs/CORTES.md:2880`

**Medição para a sessão.** Quais são os pares PK/nome das praças ativas devolvidas por `pracas_visiveis()`, excetuadas `A definir` e `T`, e quais contas da equipe ainda precisam de atribuição aprovada? [nao verificado]

O cadastro Base, com vínculo de conta a bases e postos automaticamente incluídos pela praça, continua pertencendo ao contrato futuro. `app/docs/BACKLOG.md:2950`, `app/docs/CORTES.md:2408,2881`, x₁(4) fornecido.

## 28/12 12:04 · sessao c0edcfdf1a01 · - · - · origem=Ronald (tmux)

**Demais aplicativos:** 18 leitores originais localizados, 0 obedecem integralmente aos juízes, 18 faltam. Referências individuais enviadas à coordenação.

Quatro portas adicionais identificadas após 26/12:

- Folha — motivo e pessoa, `app/folha/views_gestao.py:196-205`, etapa entregue em 27/12, `app/docs/BACKLOG.md:3069`.
- Resolver — decidir e decidir HE, `app/chamados/views_resolver.py:393-446`, gaveta entregue em 27/12, `app/docs/BACKLOG.md:3058`.

As quatro devem negar alvos externos ao alcance. Os documentos oficiais de folha e holerite conservam o universo da empresa e competência. Quantidades efetivas de produção [nao verificado].

Nenhum arquivo alterado. Uma janela de leitura excedeu inadvertidamente o limite pedido, com 162 linhas em `app/chamados/services/resolver.py:1-162`.

## 28/12 12:04 · sessao 29de99f533be · HORA-ESCRITA-LE-O-MES · construtor · origem=Code

RESUMO: verde | produto 7 de 10, teste 59 de 60 | proximo: Code executar RED, mutantes e suíte | onde: app/chamados/services/declaracao_texto.py:665

Implementado o filtro de tipo e dia antes de `_casar_hora`, usando a expressão existente. (app/chamados/services/declaracao_texto.py:167,665-668)

### RED-CERTO — mutantes propostos

| Teste | Trecho correto → mutante | Falha esperada | [nao verificado]
|---|---|---|
| T1 | `tipo == declarado and dia == declarado` → somente comparação do dia | Oferece saída para nota de entrada. (test_declaracao_texto.py:92) |
| T2 | `_casar_hora(candidatos, hora)` → `_casar_hora(faltantes, hora)` seguido de `if casado not in candidatos: continue` | Perde a entrada na escala 08–15. (test_declaracao_texto.py:102) |
| T3 | `m[0].strftime('%d/%m') == nota.group('dia')` → `True` | Aceita declaração de outro dia. (test_declaracao_texto.py:113) |
| T4 | `m[0].strftime('%d/%m')` → `_d.strftime('%d/%m')` | Rejeita a saída noturna legítima. (test_declaracao_texto.py:120) |
| T5 | `if not nota or (` → `if nota and (` | Suprime a proposta do texto manual. (test_declaracao_texto.py:134) |

Todos os testes incluem guarda de existência do marco faltante. O relógio da classe foi fixado. (test_declaracao_texto.py:20,92-139) [nao verificado]

**Pendente de certificação pelo Code:** execução da suíte, motivo dos RED, morte dos mutantes e resultado em produção. [nao verificado] [nao verificado]

LEI-AKITA: origem=app/chamados/services/declaracao_texto.py::propostas_do_chamado, testemunha=nota de declarar_hora_colab, RED=T1 a T5 em app/chamados/tests/test_declaracao_texto.py, quem-mais-le=Central e aplicação do admin, juizes novos=0, padrao=Single Source of Truth

## 28/12 12:04 · sessao 7ade57d00fee · - · - · origem=Ronald (tmux)

**34 leitores de Core e Colaboradores conferidos, todos ainda sem aplicação dos dois juízes nas consultas correspondentes.** A tabela individual foi enviada ao agente principal.

Três leitores adicionais confirmados na main após o censo:

- Gestão de Campo — gaveta do supervisor. `app/core/views_painel_campo.py:154-168`
- Carga semanal — lista de vigências. `app/core/views_config.py:475-480`
- Carga semanal — formulário de vigência e operações associadas. `app/core/views_config.py:455-471,484-496`

Os três também precisam de tratamento de alcance ou fechamento conforme o papel autorizado. As provas de nascimento estão em `app/docs/CORTES.md:2331-2335,2636`.

O caminho antigo de Supervisão de Campo passa a redirecionar para a página unificada. `app/core/views_supervisao_campo.py:103-106`

A IA geral já recusa o perfil pessoal Supervisor de Posto, por guarda anterior à consulta. `app/core/ia_acoes.py:69-71`, `app/core/views_ia.py:881-888`

A praça de um posto é obrigatória no modelo atual. Postos efetivamente sem praça em produção estão [nao verificado]. `app/colaboradores/models.py:230`

## 28/12 12:02 · sessao aa71f8607d80 · EVENTO-PRESO-PELA-CONVERSA · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 1 | commit 19667588721b921ca6b43bdc3074383fcfc9ffd1 | proximo: leitura final do pouso | onde: app/chamados/reconciliador.py:1842

**1. Bloqueio anterior — fechado**

- A pergunta de D segura exclusivamente o chamado de D+1 pelo destino. A condição nova mantém seu evento pendente. `app/chamados/reconciliador.py:1842-1845`
- O reuso por `PerguntaDisputa.abrir` continua emitindo somente para D nesse cenário. Na passada seguinte, o evento original de D+1 permanece disponível e permite a retratação. R1 exige exatamente essa sequência e uma única retratação. `app/chamados/models.py:3630,3664,3674`, `app/chamados/tests/test_evento_preso_pela_conversa.py:111-128`

**2. Matriz da conversa como único impedimento**

| Condição | Evento | Quem acorda depois |
|---|---|---|
| Origem própria | Baixa | Decisão ou escrita da pergunta |
| Só destino, mesmo dia | Baixa | Decisão ou reuso |
| Só destino, outro dia | Mantém | Próxima passada |
| Só destino, dia nulo | Mantém | Próxima passada |
| Várias perguntas | Mantém se qualquer uma satisfizer a guarda nova | Consumidor ou decisão humana |
| Vários chamados no grupo | Mantém o grupo se qualquer chamado exigir adiamento | Próxima passada |

Fundamento da matriz: `app/chamados/reconciliador.py:1724-1732,1842-1845`, `app/chamados/models.py:4025-4068,5361`.

- Se todas as decisões já estiverem registradas, mas adiantadas em relação ao relógio, o evento permanece pendente. `app/chamados/reconciliador.py:1842`, `app/chamados/tests/test_evento_preso_pela_conversa.py:75`
- Perguntas `conversa=True` ficam fora da guarda nova. Sua porta sempre cria uma pergunta, sem reuso por identidade de fato. `app/chamados/models.py:3450-3458,3555`

**3. Escritores**

- `abrir`: reaponta o destino mantendo a disputa original. A guarda nova cobre a perda do aviso anterior. `app/chamados/models.py:3630-3675`
- `reapontar_resolvedora`: captura os destinos anteriores; o receiver acorda os posteriores. A variante de religação do C2 parte do seletor de perguntas sem destino. `app/chamados/services/fio.py:1357-1424`, `app/chamados/reconciliador.py:1955-1976`, `app/chamados/signals.py:291`
- `rechavear_data_evento`: acorda a célula anterior e preserva o aviso aos destinos ligados. `app/chamados/services/fio.py:1526-1539`
- Migração de resolvedoras usa a costura; duplicatas passam pela retratação. `app/chamados/services/fio.py:2859-2867`
- A origem da disputa é atribuída no nascimento. Não localizei escritor de produção que transfira uma pergunta existente entre disputas. `app/chamados/services/disputa_emissao.py:643,1275,1534` Transferências fora dessas portas [nao verificado].
- Nenhuma outra sequência bloqueante demonstrada nas portas examinadas.

**4. Medida fornecida**

- 498 eventos de 11 colaboradores têm baixa prevista pelas duas versões. Os 120 restantes pertencem ao grupo com impedimento de cobrança órfã. Nenhuma retenção adicional aparece na medida. `x_6_medida.txt:7,16`
- Baixa efetivamente realizada em produção [nao verificado].

**5. Concorrência**

- A leitura das perguntas e o `exists()` ocorrem sob a trava da linha do colaborador, compartilhada pelos escritores examinados. `app/chamados/reconciliador.py:1704`, `app/chamados/models.py:3309,3510`
- A baixa ocorre depois, em atomic próprio, limitada aos PKs selecionados inicialmente. Uma escrita concorrente que emita novo evento fica fora dessa baixa. `app/chamados/reconciliador.py:1694,1724-1732`, `app/ponto/portas/celula.py:1737`

**6. Testes** [nao verificado]

- R1 e R4 falham com a condição anterior. R2 e R3 passam com ela, mas detectam retenção excessiva introduzida pela redução. `app/chamados/tests/test_evento_preso_pela_conversa.py:111-147`
- Os dublês representam os campos consultados. O teste isolado da guarda verifica somente a preservação do chamado; os REDs com banco verificam também a baixa. `app/ponto/tests/test_e4b_c5_sem_banco.py:209-213,507-526`, `app/chamados/tests/test_evento_preso_pela_conversa.py:26-29`
- **Fila 1 — dono: testes E4B.** Acrescentar testemunha combinando origem própria e destino cruzado entre perguntas do mesmo chamado, para provar a precedência do `exists()`. `app/chamados/reconciliador.py:1843-1845`

Identidade Git independente, logs da pista e execução dos mutantes [nao verificado].

## 28/12 12:01 · sessao 93c99f72d507 · ESCOPO-POR-BASE · verificador · origem=Code

RESUMO: bloqueia 2 | fila 4 | commit 84434f72aeef763a8d83e3523a0fb20a9428b53f | proximo: devolver ao Ronald | onde: app/chamados/views.py:988

**BLOQUEIOS**

1. **Outra ação proibida passa a carimbar leitura.** O POST `aplicar_proposta_escala` é recusado por falta de permissão, mas o envelope grava `lido_dp_em`. A recusa contextual de um aceite de folga também pode ocorrer antes da criação do sinalizador. Regressão desta volta. `app/chamados/services/proposta_no_fio.py:136`, `app/chamados/services/fio.py:904`, `app/chamados/services/fio.py:963`, `app/chamados/views.py:988`.

2. **Permissão vencida ainda utilizável.** Em `/ponto/troca-de-plantao/confirmar/`, a guarda inicial preenche o cache do recorte. Retirado o setor administrativo, a guarda de `permutar_plantoes` reutiliza o mesmo cache por `tem_acao`. A cura da autorização vencida ficou incompleta. `app/ponto/views_troca_de_plantao.py:42`, `app/ponto/services/troca_de_plantao.py:35`, `app/ponto/portas/celula.py:1299`, `app/colaboradores/mixins.py:342`.

**RESPOSTAS**

1. Calendários exclusivos alheios saíram do catálogo e dos blocos HTML. Direto e padrão próprios permanecem disponíveis. As ausências são tratadas por `.get()`. `app/escala/escopo.py:12`, `app/colaboradores/views.py:363`, `app/colaboradores/views.py:375`, `app/templates/colaboradores/partials/painel_vinculo.html:213`.

2. Resposta comum grava a mensagem e carimba antes da construção do contexto. Aceite recusado especificamente pela guarda de perfil preserva a leitura. `app/chamados/services/fio.py:1129`, `app/chamados/views.py:991`, `app/chamados/services/validacao.py:546`.

3. Reconsultam explicitamente as competências:
   - Aceite de folga. `app/chamados/services/validacao.py:546`.
   - Declaração textual. `app/chamados/services/declaracao_texto.py:707`.
   - Aceite limbo, corroborar e realocar régua. `app/chamados/views.py:457`.
   - Lista do termômetro e aplicação de proposta consultam na entrada, usando o cache quando preenchido. `app/escala/views.py:790`, `app/escala/views.py:832`.
   - Admin e RBAC de edição continuam consumindo o cache. A regra central de perfil permanece única. `app/escala/admin.py:30`, `app/colaboradores/mixins.py:192`, `app/colaboradores/mixins.py:342`.

4. Perfis amplos conservam catálogo e autorização de escala. O instante do carimbo mudou também para eles. Uma declaração textual pode criar nota durante o POST e agora essa nota já sair lida. `app/escala/escopo.py:18`, `app/chamados/services/declaracao_texto.py:755`, `app/chamados/services/disputa_emissao.py:1784`, `app/chamados/views.py:991`. Consultas adicionais medidas [nao verificado].

5. Correto pelo recorte decidido. O cadastro próprio conserva sua visibilidade, mas o vínculo em posto alheio fica fora do catálogo. `app/escala/escopo.py:12`, `app/escala/tests/test_escopo_do_supervisor.py:250`.

6. Os três REDs principais têm asserções capazes de detectar os defeitos indicados. `app/escala/tests/test_escopo_do_supervisor.py:243`, `app/chamados/tests/test_o199_aceite_de_folga_decide_o_dia.py:238`, `app/chamados/tests/test_o199_aceite_de_folga_decide_o_dia.py:278`.

**FILA — dono Code**

- A agenda do painel ainda expõe dias de folga efetivamente materializados de vínculo alheio, por caminho anterior à volta. `app/colaboradores/views.py:349`, `app/escala/models.py:1582`, `app/templates/colaboradores/partials/painel_vinculo.html:243`.
- Admin de EscalaColaborador mantém listagem alheia. `app/escala/admin.py:46`.
- Botão de vincular escala e consulta de fase irrestrita permanecem. `app/templates/colaboradores/partials/painel_vinculo.html:151`, `app/colaboradores/views_fase.py:50`.
- Falta mordida específica para o cache nas guardas irmãs e o carimbo da recusa textual pelo modal. O teste textual usa a porta de detalhe. `app/chamados/tests/test_o199_aceite_de_folga_decide_o_dia.py:384`.

Identidade Git da cópia, execução dos REDs, suíte e prova da pista informada [nao verificado]. [nao verificado]

_7969 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
