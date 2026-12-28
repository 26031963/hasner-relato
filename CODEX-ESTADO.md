# CODEX-ESTADO

> Ultima resposta processada: **28/12/2026 07:26** · publicado em **28/12/2026 07:25** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 28/12 07:26 · sessao 095ea539b16d · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: achado | produto 10 de 30, teste 80 de 80 | proximo: alinhar dois testes legados, executar REDs, mutantes e suite pelo Code | onde: app/chamados/services/declaracao_texto.py:747

**Curas entregues na cópia**

- V2-C: divergência entre a hora confirmada e a resposta vigente provoca recusa integral sob a trava, com estado `declaracao_divergente`. `app/chamados/services/declaracao_texto.py:745-754`.
- V2-D: o leitor exclui a nota automática do retorno pelo prefixo literal do produtor. `app/chamados/services/declaracao_texto.py:26,641`; `app/ponto/services/regularizacao.py:137`.

**RED-CERTO**

| RED | Defeito literal a plantar | Prova esperada |
|---|---|---|
| H1 | Manter `aceita = perg.resposta_colab or ''` e retirar a comparação e a recusa subsequentes. | Central e Resolver recusam 08:03, preservando 08:12 sem validação nem nova batida. `test_resolver_mais_fio.py:195,200`. |
| H2 | Trocar `if hora_vigente != p['hora']:` por `if True:`. | A confirmação de 08:12 precisa gravar 08:12. `test_resolver_mais_fio.py:209`. |
| H3 | Trocar a condição por `if hora_vigente and hora_vigente != p['hora']:`. | Resposta ilegível recebe a recusa específica. `test_resolver_mais_fio.py:216`. |
| H4 | Remover `.exclude(conteudo__startswith=_PREFIXO_NOTA_RETORNO)`. | A nota produzida pelo retorno reaparece indevidamente nas propostas do dia anterior. `test_resolver_mais_fio.py:226-239`. |
| H5 | Substituir a exclusão por `.exclude(criado_em__date__in=ch.followups.filter(conteudo__startswith=_PREFIXO_NOTA_RETORNO).values_list('criado_em__date', flat=True))`. | A exclusão excessiva esconde a nota humana do mesmo dia. `test_resolver_mais_fio.py:240-242`. |

H2 e H5 são os controles positivos contra os respectivos mutantes. Execução dos REDs e mutantes [nao verificado].

**Dois testes legados exigem alinhamento fora da lista autorizada** [nao verificado]

- `app/chamados/tests/test_e4c_f5_voltaB_sitios.py:224-236` confirma 07:14 e espera validar 07:13. A proposta deve passar a 07:13, preservando a prova da resposta vigente.
- `app/chamados/tests/test_e4c_f5_voltaD_portas.py:123-136` confirma 07:18 diante da resposta corrigida para 07:14. Ajustar a nota para 07:14 preserva a prova do carimbo composto.

**Conferência**

Diff restrito aos dois arquivos autorizados. Sintaxe AST e `git diff --check` conferidos. Suíte, mutantes, navegador e impacto em produção [nao verificado]. [nao verificado]

A porta de IA indicada no brief encaminha declarações de dias por outro escritor. `app/core/views_ia.py:775-797`.

LEI-AKITA: origem=app/chamados/services/declaracao_texto.py:641,747, testemunha=resposta vigente da pergunta, RED=H1 a H5, quem-mais-le=app/chamados/services/fio.py:696,959,1103, juizes novos=0, padrao=Single Writer Principle.

## 28/12 07:18 · sessao 8c176d555f7b · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: verde | produto 40 de 70, teste 170 de 170 | proximo: Code conferir REDs, mutantes e suíte, depois opus verificador | onde: app/chamados/views_cobrar.py:35

Diff entregue nos seis arquivos autorizados, sem commit. Análise sintática Python e `git diff --check` concluídos. Node indisponível nesta cópia. Execução dos testes e certificação [nao verificado]. [nao verificado]

### Cinco curas

1. **Não envio comprovado:** credencial, montagem e recusa HTTP 4xx liberam nova tentativa. Resultado incerto conserva a reserva. `app/chamados/fcm_utils.py:59-105`, `app/chamados/views_cobrar.py:110-117`.
2. **Nota durável:** nota e aviso confirmam juntos antes do desfecho estrito. `app/chamados/views_cobrar.py:118-134`.
3. **Meia-noite:** a nota do dia prevalece, eliminando a consulta que descontava notas de reservas anteriores. `app/chamados/views_cobrar.py:35-52`.
4. **Interrupção:** a trilha conta o estado efetivamente encontrado pelo leitor diário. `app/chamados/views_cobrar.py:208-225`.
5. **Compatibilidade:** o botão aceita as duas respostas de prévia, conserva os filtros e apresenta zero nas contagens ausentes. `app/templates/chamados/painel_gestao.html:58-83`.

### RED-CERTO

Motivos esperados das quedas abaixo. Execução dos REDs e dos mutantes [nao verificado].

| RED | Teste | Mutante literal e queda esperada | [nao verificado]
|---|---|---|
| V2-1 | `test_V2_nao_envio_comprovado_libera`, `app/chamados/tests/test_resolver_cobrar_massa.py:427` | `estado, msg = 'falhas', 'Falha no envio: ' + motivo` → `estado, msg = 'incertos', 'Falha no envio: ' + motivo`. Credencial e 400 deixam de liberar a pessoa. |
| V2-1 | `test_V2_envio_incerto_conserva_reserva`, mesmo arquivo:447 | `recusado = resposta is not None and 400 <= resposta.status_code < 500` → `recusado = True`. Timeout e 503 passam indevidamente a falhas. |
| V2-1 | `test_V2_montagem_e_falhas_durante_envio`, `app/chamados/tests/test_push_fcm.py:234` | `tentado = False` → `tentado = True` antes da montagem. O não envio comprovado deixa de ser reconhecido. |
| V2-2 | `test_C6_desfecho_perdido`, `app/chamados/tests/test_resolver_cobrar_massa.py:326` | Recolocar `evento('cobranca_desfecho', 'Colaborador', ch.colaborador_id, depois=resultado,` dentro do `with transaction.atomic(durable=True):` da nota. O desfecho perdido desfaz a nota. |
| V2-3 | `test_C9_meia_noite_conserva_dia_da_tentativa`, mesmo arquivo:481 | Restaurar `notas` como dicionário de PK para pessoa e substituir `estados.update(dict.fromkeys(notas, 'ja_cobrados'))` por `estados.update({pessoa: 'ja_cobrados' for pk, pessoa in notas.items() if pk not in notas_novas})`, com a consulta anterior de `notas_novas`. A segunda cobrança envia novamente. |
| V2-4 | `test_V2_interrupcao_antes_da_segunda_reserva`, mesmo arquivo:361 | Acrescentar `'incertos': contagens['incertos'] + 1` incondicionalmente ao sumário. Produz um incerto sem reserva. |
| V2-4 | `test_C6_interrupcao_massa`, mesmo arquivo:338 | `contagens['enviados'] += 1` → `contagens['incertos'] += 1` no ramo `ja_cobrados`. Produz trilha de 1 enviado e 1 incerto, em vez de 2 enviados. |
| V2-4 | `test_V2_interrupcao_no_segundo_push`, mesmo arquivo:379 | `contagens['incertos'] += 1` → `pass` no ramo `incertos`. Omite a tentativa interrompida. |
| V2-5 | `test_C8_nota_legada`, mesmo arquivo:397 | Substituir `estados.update(dict.fromkeys(notas, 'ja_cobrados'))` por `pass`, ou `'[COBRANCA] Push de cobranca'` por `'[COBRANCA_V2] Push de cobranca'`. Rompe uma das direções da convivência. | [nao verificado]
| V2-6 | `test_V2_previa_dos_dois_servidores`, `app/chamados/tests/test_e5b_cobrar_massa.py:93` | `if (!p.ok)` → `if (!p.ok \|\| !p.envelope_cobranca)`. A prévia antiga deixa de chegar à confirmação. |

A corrida existente entre processos antigo e novo está explicitada no C8, mediante o envio antigo durante a tentativa nova, enquanto ainda inexiste nota. `app/chamados/tests/test_resolver_cobrar_massa.py:78,416-425`.

O POST legado filtrado também ganhou conferência da identidade do destinatário. `app/chamados/tests/test_e5b_cobrar_massa.py:70-77`.

### Censo dos consumidores de FCM

A chave `nao_envio_comprovado` é aditiva. Os contratos anteriores de `ok`, `motivo`, `token_invalido` e `message_id` permanecem disponíveis. `app/chamados/fcm_utils.py:49-113`.

| Consumidor | Campos utilizados |
|---|---|
| `app/chamados/services/cobranca.py:107-118` | `ok`, `motivo` |
| `app/ponto/services/cobertura.py:176-185` | `ok`, `motivo` |
| `app/holerite/views.py:1767-1778` | `ok` |
| `app/holerite/servicos.py:38-48,109-132` | `ok`, `motivo` |
| `app/api/views.py:1925-1928` | `ok` |
| `app/api/views_mensageria.py:508-533` | `ok`, `motivo`, `token_invalido` |

Os demais chamadores descartam o retorno.

- Chamados — `app/chamados/views_regularizacao.py:182`, `app/chamados/views.py:1633`, `app/chamados/services/fio.py:1304`, `app/chamados/services/acoes_disputa.py:163,387`, `app/chamados/services/disputa_emissao.py:2027,2084`, `app/chamados/services/acoes_chamado.py:369`, `app/chamados/services/validacao.py:1114`.
- Ponto e férias — `app/ponto/views.py:1870,2842,2924`, `app/ponto/services/justificativa.py:488,712`, `app/ponto/management/commands/processar_alertas_turno.py:267`, `app/ferias/views.py:970`.

Placar, fio e atos de gestão conservam suas testemunhas. `app/chamados/services/verbos.py:300`, `app/chamados/services/painel.py:355-362`, `app/core/atos_de_gestao.py:350-353`.

### Recorte do primeiro pouso sobre x_5 [nao verificado]

| Arquivo e linhas finais | Trecho necessário |
|---|---|
| `app/chamados/views_cobrar.py:4-21,29` | Imports da cobrança |
| `app/chamados/views_cobrar.py:32` | `SALT_COBRANCA` |
| `app/chamados/views_cobrar.py:35-52` | `_estado_diario` |
| `app/chamados/views_cobrar.py:55-64` | `_ids_no_recorte` |
| `app/chamados/views_cobrar.py:66-134` | `_cobrar_pessoa` |
| `app/chamados/views_cobrar.py:137-149` | Porta `cobrar_chamado` |
| `app/chamados/views_cobrar.py:152-237` | Porta `cobrar_massa` |
| `app/chamados/services/validacao.py:1257-1265` | Adaptador `com_trilha_parcial`, que propaga a exceção original |
| `app/core/atos_de_gestao.py:350-351` | Leitor do ato individual |
| `app/core/atos_de_gestao.py:352-353` | Leitor do ato coletivo |

Completam o pouso `app/chamados/fcm_utils.py:49-113` e `app/templates/chamados/painel_gestao.html:58-88`. A composição contra o servidor publicado e a drenagem dos processos permanecem [nao verificado].

**LEI-AKITA:** origem=app/chamados/views_cobrar.py:35, testemunha=a nota do dia e a reserva, RED=V2-1 a V2-6, quem-mais-le=placar, fio e atos de gestão, juizes novos=0, padrao=Transactional Outbox (`app/docs/GLOSSARIO.md:17`).

## 28/12 07:07 · sessao 7a69b1089355 · FOLHA-GESTAO-ETAPA-3 · verificador · origem=Code

RESUMO: bloqueia 5 | fila 8 | commit 1ccff577855bda0921c43df67cd8bb4a4a993e1b | proximo: corrigir os cinco achados e devolver a divergência sobre a guarda ao Ronald | onde: app/folha/services/gestao_fechamento.py:127

## Bloqueios

**B1 — A61, A90 e b20. Condições adicionais para oferecer os atos.**

- Competência guardada, sem tranca. A linha antiga oferece Reabrir quando aprovado. O painel oferece Aprovar quando existe leitura e o fechamento está aberto. A Folha oculta ambos. As portas continuam aceitando os atos, observadas as condições anteriores. `app/templates/ponto/_fech_linha.html:61`, `app/templates/ponto/partials/painel_fechamento.html:80`, `app/folha/services/gestao_fechamento.py:125-129`, `app/ponto/views.py:1482-1564`.
- Existe fundamento escrito para preservar o gravado guardado na regra DINHEIRO (2) e na L-113 x DINHEIRO 2. A sessão decidiu ocultar os atos, de maneira contestável. A extensão dessa proibição aos carimbos individuais conflita com o corte atual. **Volta ao Ronald.** `app/docs/LEIS.md:161`, `.claude/skills/dinheiro-e-exportacao/SKILL.md:36-41`, `app/docs/RELATO.md:26192`, `app/docs/CORTES.md:2960-2966`.
- Pessoa fora de `get_colaboradores_visiveis`. Um supervisor com as permissões necessárias consegue abrir a pessoa na tela anterior e executar o ato pelo PK. A Folha retira o botão. Lei escrita específica que sustente essa restrição [nao verificado]. O recorte adicional deve sair, conforme a pergunta 13b. `app/colaboradores/mixins.py:238-263,322-335`, `app/ponto/views.py:992-1019,1482-1518`, `app/folha/services/gestao_fechamento.py:128`.
- Mês trancado. O painel anterior já ocultava Aprovar. Reabrir desaparecia na primeira página com empresa escolhida, mas podia aparecer em Todas e nos lotes seguintes. O item (4) decide expressamente a oferta de Reabrir. Ambas as portas continuam sem recusa por tranca, conforme O44. `app/ponto/views.py:1111-1118,1154,1492-1494`, `app/templates/ponto/partials/painel_fechamento.html:80`, `app/docs/CORTES.md:2960`.
- **RED:** comparar as ofertas e os POSTs individuais nas duas telas com usuário fora do alcance cadastral e competência guardada. `test_2_9_guarda_por_empresa` e a matriz atual exigem a restrição da guarda. O b20 escapou porque falta o primeiro cenário. `app/folha/tests/test_gestao_atos.py:198,309`.

**B2 — A89. O botão pode impedir um ato que a porta aceita.** Com turno aberto gravado e turno fechado no lido, o painel anterior permite Aprovar e a Folha desabilita. No sentido inverso, a Folha habilita e a porta recusa. A divergência reproduz justamente o defeito que O48 havia corrigido. RED pela abertura da Folha usando os dados dos testes antigos e conferindo o botão. `app/templates/folha/_gestao_pessoa.html:69-72`, `app/ponto/views.py:1520-1558`, `app/ponto/tests/test_o48_passo3_painel_le_online.py:142-185`. A decisão sobre a oferta do ato volta ao Ronald.

**B3 — Situação diverge dentro da própria tela.** Sessão A abre colunas sem filtro, com uma pessoa pendente. Sessão B aprova essa pessoa pela porta existente. A clica na seta. A resposta atualiza linha e detalhe para Aprovado, mas conserva o contador Pendentes da página. RED de duas sessões conferindo contador, etiqueta e filtro depois desse clique. `app/folha/views_gestao.py:213-235,318-326`, `app/templates/folha/_gestao_colunas.html:14`; `app/folha/tests/test_gestao_atos.py:117,338`.

**B4 — A14. Perda do contador e filtro vivos de rescisões.** A data de desligamento aparece nas colunas, mas a pessoa só pode ser filtrada pelo balde da fotografia. O contador anterior lê `rescisao` do resumo vigente. RED com desligamento na janela posterior à foto, comparando contador e pessoas filtradas. Entra na próxima volta como leitura obrigatória. `app/ponto/views.py:1243`, `app/templates/ponto/fechamento.html:80`, `app/folha/services/gestao_fechamento.py:18-24`, `app/folha/tests/test_gestao_atalhos.py:109`, `app/docs/CORTES.md:2964`.

**B5 — PDF e Raio-X perdem o recorte de Situação.** Abrir Aprovados e clicar em PDF ou Raio-X devolve o recorte da fotografia, incluindo pessoas fora de Aprovados e omitindo aprovados sem retrato. Os botões prometem as pessoas do recorte exibido. RED comparando identidades da lista filtrada com as duas saídas. `app/folha/views_gestao.py:305,359-360`, `app/folha/views_retrato.py:418-420,552-554`, `app/templates/folha/_gestao_barra.html:7-11`, `app/folha/tests/test_gestao_folha.py:735`.

## Conferência das perguntas

1. **Caso de origem:** Aprovados → seta → POST Reabrir → projeção Pendente → POST Aprovar → projeção Aprovado. Carimbos e auditoria permanecem pelas portas anteriores. Recusa online retorna à Folha. Sem permissão, ambas redirecionam ao painel. Ressalvas B1 e B2. `app/folha/views_gestao.py:160-193`, `app/ponto/views.py:1482-1564`, `app/folha/tests/test_gestao_atos.py:138-168`.

2. **Projeção:** etiqueta, pertinência e contagem usam `projetar_situacao`. Pendentes corresponde a aberto sem turno aberto, inclusive em Todas. Sem âncora só é medido nas colunas da empresa. A exceção é a atualização parcial B3. Nenhum segundo cálculo de percentual ou causa encontrado. `app/folha/services/gestao_fechamento.py:27-50,83-114`, `app/ponto/services/fechamento_lista.py:94-136`.

3. **Portas:** o diff x_2 altera os destinos dos retornos. Sem `origem=gestao`, devolve o endereço anterior e conserva mensagem, status HTTP e trilha. Igualdade byte a byte executada [nao verificado]. O envelope externo é rejeitado e empresa, mês, ano e pessoa do retorno vêm do mensal. `todas` é aceito como recorte. `app/ponto/views.py:1461-1478`, `app/core/respostas.py:49-121,172-196`.

4. **Identidade e concorrência:** o formulário envia o PK gravado e a porta relê sua identidade. O duplo clique local é impedido. A segunda reabertura sequencial é recusada, e a segunda aprovação aberta pode levantar `ValueError` preexistente. O teste que muda o mês diretamente no banco confirma que a porta segue a identidade atual do PK. Produtor dessa mudança de identidade [nao verificado]. Concorrência efetivamente simultânea e tela de ontem [nao verificado]. `app/templates/folha/_gestao_pessoa.html:65-68`, `app/templates/folha/gestao.html:128-146`, `app/ponto/services/fechamento.py:1671-1700`, `app/folha/tests/test_gestao_atos.py:249-259,338`.

5. **Horas e números:** o detalhe e as colunas usam o mensal gravado, a mesma prontidão e a causa materializada. O fragmento individual repinta a linha junto com o detalhe. Ressalva B3 para a barra. `app/folha/services/gestao_fechamento.py:101-143`, `app/templates/folha/_gestao_pessoa.html:32-42`, `app/folha/tests/test_gestao_atos.py:74,117`.

6. **Peso:** para recorte não vazio, a abertura acrescenta aproximadamente 5–9 consultas de universo, pessoas, mensal e vínculos, podendo acrescentar duas de cadastro para ausentes filtrados. O frescor economiza duas consultas por par empresa/competência, menos duas consultas do lote novo. Nenhuma dessas cargas cresce em quantidade de consultas por pessoa. O montador pesado só entra nas colunas. `app/folha/services/gestao_fechamento.py:54-90`, `app/ponto/services/fechamento.py:561-570`, `app/escala/alimentacao.py:376-403`, `app/folha/retrato_folha.py:1643-1662`. Medianas efetivas e saldo SQL medido [nao verificado].

7. **Comparação:** os 15 itens excluídos têm destino no item (6). Recalcular e Reavaliar continuam na Tela anterior, conforme item (5). Os atalhos preservam empresa e competência nos destinos que as recebem, com perda de contexto em R08. As perdas funcionais encontradas estão em B1–B5 e na fila abaixo. Conferência independente dos demais 173 itens [nao verificado]. `app/docs/CORTES.md:2961-2964`, `app/folha/views_gestao.py:276-294`.

8. **Cascas:** o molde usa `base_tpl`, conserva o estado do filtro via OOB, desativa o cache HTMX e contém a tabela em rolagem horizontal. Os testes abrangem as duas cascas, retorno, filtro digitado e geometria a 1366/1920. O placar foi fornecido pelo solicitante. Execução independente e WebView nativa [nao verificado]. `app/templates/folha/gestao.html:1-9`, `app/templates/folha/_gestao_parcial.html:9-12`, `app/templates/folha/_gestao_colunas.html:60-61`, `app/folha/tests/test_smoke_gestao_atos.py:118-137`, `app/folha/tests/test_smoke_gestao_folha.py:679,737`.

9. **Testes:** os REDs principais cobram comportamento novo por rota, contagem, escrita e resposta. Os testes de conservação podem legitimamente passar na base. A guarda cadastral e o filtro redundante de HE são as exceções discutidas. `app/folha/tests/test_gestao_situacao.py:76-196`, `app/folha/tests/test_gestao_atos.py:138-259`, `app/escala/tests/test_carregadores_contrato.py:159`.

10. **Somente_vigencia:** seleção equivalente por inspeção. A carga conserva PK, colaborador, ativa, início e fim. O carimbo prevalece dentro da vigência; sem geradora, vale o vínculo vigente pelo desempate existente; geradora encerrada fora do intervalo devolve None. Os cinco casos permanecem possíveis com os campos carregados. `app/escala/alimentacao.py:155-168,205-231,288-306,374-403`.

11. **Demais leitores:** os carregadores conservam a carga completa por padrão. Somente a abertura por motivos pede `somente_vigencia`. `_cadastro` continua devolvendo nome, CPF, posto, praça e tipo de escala completos para retrato, PDF e Raio-X. Nenhum campo retirado é acessado nesses caminhos. `app/escala/alimentacao.py:78-83,155-168`, `app/folha/views_gestao.py:320-321`, `app/folha/views_retrato.py:103-125,485-486,552-572`.

12. **R06:** nenhuma perda comprovada para quem usa o retrato antigo. O vocabulário novo depende de `origem=gestao`. A alteração veio da etapa 2, construção A2.1 em `08c888fe0`, registrada no pouso anterior `b0e567457`. O teste distingue os dois documentos. A divergência nova é B5. `app/folha/views_retrato.py:361,439-455`, `app/docs/RELATO.md:25149-25167,26057`, `app/folha/tests/test_retrato_pdf.py:354-390`.

13. **c15:** equivalente pelos produtores atuais. O endereço `gestao_he`, com dia e minutos, é publicado exclusivamente para `he_sem_decisao`. A condição redundante pode sair. Fotos históricas divergentes [nao verificado]. **b20:** resolvido em B1. `app/folha/portas_retencao.py:68`, `app/chamados/services/tarefa_do_dia.py:1255-1276`, `app/folha/views_gestao.py:64`.

## Fila — oito itens

| Item | Destino e dono |
|---|---|
| R08 — perda real do retorno ao recorte de origem | Próxima volta, construtor Folha. `app/templates/folha/_retrato_barra.html:93`, `app/folha/views_gestao.py:293` |
| A49/A50 — perda real das explicações de vigência, percentual e veredito | Leitura, construtor Folha. `app/templates/ponto/_fech_linha.html:5-26`, `app/templates/folha/_gestao_pessoa.html:5-14` |
| A74 — falta a empresa na pessoa aberta em Todas | Leitura, construtor Folha. `app/templates/ponto/partials/painel_fechamento.html:7`, `app/templates/folha/_gestao_pessoa.html:18-30` |
| A83–A85, A87–A88 e A91 — destaque visual perdido; valores permanecem | Leitura, construtor Folha. `app/templates/ponto/partials/painel_fechamento.html:36-73,107-110` |
| c15 — condição redundante | Construtor Folha, retirar na volta. `app/folha/views_gestao.py:64` |
| Clique individual relê a carga leve do universo inteiro, com vínculos completos | Construtor Folha, peso. `app/folha/views_gestao.py:216` |
| Teste dos cinco casos de vínculo não compara explicitamente `somente_vigencia=True` com carga integral | Construtor, testes. `app/escala/tests/test_carregadores_contrato.py:159` |
| A65 — preferência anterior de ordenação deixou de persistir localmente | Ronald, gravação de preferência. `app/static/js/hasner-table.js:192-219`, `app/folha/views_gestao.py:175-185` |

**x_98:** nenhum afrouxamento material identificado nas três alterações. A composição registrada acrescenta a função interna de carga. O selo SQL reconhece o MAX agrupado e limita sua frequência, conservando as asserções de campos. O seletor do smoke distingue os links dos nomes das novas setas. `app/core/tests/test_medida_turno_do_par.py:142,504`, `app/folha/tests/test_gestao_folha.py:1004-1087`, `app/folha/tests/test_smoke_gestao_folha.py:229`.

**Limite da leitura:** hash Git independente [nao verificado]. Suíte, navegador, sombra, junção, leitura final e pouso permanecem nas etapas posteriores determinadas pelo solicitante. Nenhum desses portões entrou na contagem dos cinco bloqueios. [nao verificado]

## 28/12 07:07 · sessao 23e7468fc22a · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: verde | produto 68 de 70, teste 130 de 130 | proximo: Code conferir RED-CERTO, mutantes e suíte | onde: app/chamados/services/fio.py:882

Diff entregue na cópia, sem commit. [Relatório r.md](/tmp/tmp.JU0hlClBHM/r.md). [nao verificado]

### Quatro curas

- Perguntar exclui os atendimentos com todos os marcos já perguntados. O repasse avisa somente quando nasce pergunta. `app/chamados/services/disputa_emissao.py:1461,1609`.
- Reenviar e encerrar mudas conferem também a identidade da resposta vigente. `app/chamados/services/fio.py:922`.
- Recobrança conta pelo leitor das perguntas pendentes vivas. `app/chamados/services/disputa_emissao.py:2053`.
- A auditoria da resposta registra o estado relido sob trava, preservando a resposta pelo fio legado. `app/chamados/services/fio.py:1280,1323`.

### RED e mutantes

| RED | Teste | Defeito literal a plantar | [nao verificado]
|---|---|---|
| Q1 | [Oferta repetida](chamados/tests/test_resolver_repasse_sem_reenvio.py:45) | Trocar `return orfaos_com_marcos_a_perguntar(colaborador, orfaos)` por `return orfaos`. |
| Q2 | [Marco faltante](chamados/tests/test_resolver_repasse_sem_reenvio.py:50) | Trocar o filtro final por `return [ch for ch in orfaos if ch.pk not in fatos or not vivas[fatos[ch.pk][0]]]`. |
| Q3 | [Repasse direto](chamados/tests/test_resolver_repasse_sem_reenvio.py:68) | Restaurar `if notificar_repasse:`. |
| Q4 | [Resposta alterada](chamados/tests/test_resolver_repasse_sem_reenvio.py:73) | Restaurar `return _confirmacao_mais(sorted((p.pk, p.data_evento) for p in perguntas))`. |
| Q5 | [Quantidade viva](chamados/tests/test_recobrar_questionario.py:144) | Restaurar `PerguntaDisputa.objects.filter(q_nao_respondida(), disputa=disputa).count()`, com o respectivo import. |
| Q6 | [Estado concorrente](chamados/tests/test_resolver_repasse_sem_reenvio.py:92) | Restaurar `anterior = chamado.status_local` antes do `atomic` e reler o estado somente em `if tipo == 'erro':`. |
| Q7 | [Terminal legado](chamados/tests/test_resolver_repasse_sem_reenvio.py:106) | Inserir antes da nota `if chamado.status_local in ENCERRADOS: return resp_final('erro', 'Este chamado já foi decidido.')`. |

Q2 e Q7 são contraprovas de preservação, com falha esperada nos respectivos mutantes. Execução e motivo efetivo das quedas [nao verificado].

### Chamadores do repasse

Permanecem a ação manual, Cobrar dia, o passivo, os alertas e o detector de ausências. A geração conserva seus caminhos existentes e o delta sob trava governa o aviso. `app/chamados/services/acoes_disputa.py:260`, `app/chamados/services/cobrar_dia.py:49`, `app/chamados/services/pergunta_no_app.py:299`, `app/ponto/management/commands/processar_alertas_turno.py:385`, `app/ponto/management/commands/detectar_ausencias.py:818,830`, `app/ponto/management/commands/processar_alertas_avancados.py:192`.

### Conferência

- Dublê existente adaptado. `app/chamados/tests/test_saida_noturna_c45_sem_banco.py:380`.
- AST dos cinco arquivos e `git diff --check` sem erros.
- Suíte, REDs executados, mutantes, concorrência real e custo das consultas [nao verificado]. [nao verificado]

LEI-AKITA: origem=app/chamados/services/disputa_emissao.py, testemunha=a pergunta viva do dia, RED=Q1 a Q7, quem-mais-le=gaveta, fio e fábrica, juizes novos=0, padrao=Single Source of Truth.

## 28/12 06:55 · sessao 7c1544c92e55 · ESCOPO-POR-BASE · verificador · origem=Code

RESUMO: bloqueia 3 | fila 3 | commit 71b1eccb73351e8cce3cef680e4de4b8268de52d | proximo: devolver ao Ronald (teto de 1 volta) | onde: app/colaboradores/views.py:364

**BLOQUEIOS**

1. **Calendário alheio continua exposto.** Supervisor com `ver_cadastro` solicita `/colaboradores/vincular/<cid-alheio>/painel/`. A busca irrestrita pelo PK permite abrir o colaborador alheio. A união acrescentada pela volta reincorpora seus calendários direto e padrão, exibindo nomes e dias. `app/colaboradores/views.py:327`, `app/colaboradores/views.py:364`, `app/templates/colaboradores/partials/painel_vinculo.html:213`.
   - Falharia `test_painel_vinculo_recorta_calendarios_e_so_le_folgas` estendido ao GET de `self.ecs[5].colaborador_id`. `app/escala/tests/test_escopo_do_supervisor.py:206`.

2. **Regressão no POST autorizado do supervisor.** Abra o modal, receba outra mensagem do colaborador e envie uma resposta normal. A resposta é gravada, mas a mensagem recebida permanece não lida. A condição nova abrange qualquer POST do supervisor. `app/chamados/views.py:987`, `app/chamados/services/fio.py:1117`, `app/chamados/services/painel.py:365`.
   - Falharia `test_modal_recusa_sem_carimbar_e_preserva_a_leitura` ampliado com POST autorizado de resposta comum. `app/chamados/tests/test_o199_aceite_de_folga_decide_o_dia.py:218`.

3. **Cache permite autorização vencida durante o pedido.** Supervisor acumulando setor DP inicia POST de aceite de folga no modal. Após a primeira consulta do recorte, outro admin remove seu setor pela porta `vincular_setor_usuario`. Retomado o primeiro pedido, a guarda de escrita reutiliza `False`, embora o perfil efetivo já seja supervisor de posto. `app/chamados/views.py:987`, `app/core/views_usuarios.py:210`, `app/colaboradores/mixins.py:197`, `app/chamados/services/validacao.py:546`.
   - Falharia `test_folga_contestada_recortado` com os dois POSTs intercalados antes da guarda de escrita, exigindo recusa e ausência de folga nova. `app/chamados/tests/test_o199_aceite_de_folga_decide_o_dia.py:183`.

**DEMAIS RESPOSTAS**

- O POST recusado do modal deixa de carimbar a leitura. GET e carimbo dos perfis amplos conservam o comportamento anterior. `app/chamados/views.py:987`.
- A recusa ainda emite a trilha obrigatória de log e o aviso da resposta. Sem HTMX, encaminha também mensagem Django. Persistência efetiva em sessão e emissão de push [nao verificado]. `app/core/respostas.py:199`, `app/core/recusa_critica.py:83`.
- O calendário direto e o padrão do vínculo próprio continuam disponíveis. A lista e o objeto de TipoEscala no admin recebem o recorte. Os perfis amplos conservam o catálogo e os controles anteriores. `app/colaboradores/views.py:362`, `app/escala/admin.py:25`, `app/escala/escopo.py:18`.
- A repetição da consulta de perfil por cartão foi eliminada. O teste entregue confirma deliberadamente que o mesmo objeto mantém a resposta velha após mudança de grupo. Produtor equivalente em comando ou cron [nao verificado]. `app/colaboradores/mixins.py:197`, `app/escala/tests/test_escopo_do_supervisor.py:277`, `app/chamados/tests/test_resolver_decide.py:1182`.

**FILA — dono Code**

- Admin de EscalaColaborador conserva a listagem e o filtro de tipos alheios, fora do cadastro TipoEscala alterado nesta fatia. `app/escala/admin.py:46`.
- Painel conserva o botão de vincular escala recusado pelo servidor e a consulta de fase por `template_id` irrestrito, anteriores à volta. `app/templates/colaboradores/partials/painel_vinculo.html:151`, `app/colaboradores/views.py:508`, `app/colaboradores/views_fase.py:50`.
- Saldo do RED textual registrado em x_1. Mordida específica contra a base [nao verificado]. `app/chamados/tests/test_o199_aceite_de_folga_decide_o_dia.py:324`.

Classificação pelo `CLAUDE.md:166`. Identidade Git da cópia, execução dos testes e contagem atual de contas [nao verificado]. [nao verificado]

## 28/12 06:54 · sessao e3abb4b52d7e · FOLHA-GESTAO-ETAPA-3 · leitura · origem=Code

RESUMO: achado | itens 173 | sumiu 0 | na escrita diferente 84 | commit 1ccff577855bda0921c43df67cd8bb4a4a993e1b | proximo: resolver as diferenças que retiram leitura ou impedem gravação | onde: app/folha/services/gestao_fechamento.py:125-129
| Nº e nome | Na nova: arquivo:linha | Comparação |
|---|---|---|
| R01 Competência anterior | app/templates/folha/_gestao_barra.html:3 | igual |
| R02 Competência atual | app/templates/folha/_gestao_barra.html:4 | igual |
| R03 Competência seguinte | app/templates/folha/_gestao_barra.html:5 | igual |
| R04 Atualizado | app/templates/folha/_gestao_barra.html:6 | igual |
| R05 Aviso de retrato desatualizado | app/folha/views_gestao.py:344-347 | na escrita diferente, acrescenta situação atual e hora da foto, conforme resposta x_3(3) |
| R06 PDF | app/folha/views_retrato.py:439-455 | na escrita diferente, termos da Folha e responsáveis com zero omitidos |
| R07 Raio-X | app/templates/folha/_gestao_barra.html:8-11 | igual |
| R08 Tela anterior | app/folha/views_gestao.py:276-293 | na escrita diferente, em Mais > Tela anterior, item (5), preserva empresa e competência, perde contexto de retorno |
| R09 Folha — total | app/folha/retrato_folha.py:1099 | igual |
| R10 Entram | app/folha/retrato_folha.py:1090-1093 | igual |
| R11 Bloqueados | app/folha/retrato_folha.py:1090-1095 | na escrita diferente, Falta resolver, com subtotal isolado dos bloqueados |
| R12 Rescisão | app/folha/retrato_folha.py:1093 | igual |
| R13 Admin | app/folha/retrato_folha.py:1097-1098 | igual |
| R14 Colab | app/folha/retrato_folha.py:1049,1097 | na escrita diferente, Colaborador |
| R15 Hoje | app/folha/retrato_folha.py:1097-1098 | na escrita diferente, aparece se positivo ou selecionado |
| R16 Sem ação disponível | app/folha/retrato_folha.py:1097-1098 | na escrita diferente, aparece se positivo ou selecionado |
| R17 Sem leitura (sistema) | app/folha/retrato_folha.py:1097-1098 | na escrita diferente, aparece se positivo ou selecionado |
| R18 1 dia | app/folha/retrato_folha.py:1103-1107 | na escrita diferente, aparece também com saldo selecionado pelo endereço |
| R19 2 a 5 | app/folha/retrato_folha.py:1103-1107 | na escrita diferente, aparece também com saldo selecionado pelo endereço |
| R20 6 ou mais | app/folha/retrato_folha.py:1103-1107 | na escrita diferente, aparece também com saldo selecionado pelo endereço |
| R21 Cadastro | app/folha/retrato_folha.py:1103-1107 | na escrita diferente, aparece também com saldo selecionado pelo endereço |
| R22 Tipo | app/folha/retrato_folha.py:716-740,1036-1043,1079-1089 | na escrita diferente, Motivo com tipos agrupados |
| R23 Legenda das cores | app/folha/retrato_folha.py:1049; app/templates/folha/_gestao_barra.html:20 | na escrita diferente, Colaborador |
| R24 Empresa / Todas as empresas | app/templates/folha/_gestao_empresa.html:1-6 | igual |
| R25 Dias que seguram, de | app/templates/core/_filtro_campos.html:43; app/templates/folha/gestao.html:34 | igual |
| R26 Dias que seguram, até | app/templates/core/_filtro_campos.html:48; app/templates/folha/gestao.html:34 | igual |
| R27 Nomes de A a Z, de | app/templates/core/_filtro_campos.html:59; app/templates/folha/gestao.html:34 | igual |
| R28 Nomes de A a Z, até | app/templates/core/_filtro_campos.html:65; app/templates/folha/gestao.html:34 | igual |
| R29 Praça | app/templates/core/_filtro_campos.html:75; app/templates/folha/gestao.html:34 | igual |
| R30 Posto | app/templates/core/_filtro_campos.html:84; app/templates/folha/gestao.html:34 | igual |
| R31 Escala | app/templates/core/_filtro_campos.html:93; app/templates/folha/gestao.html:34 | igual |
| R32 Nome ou CPF | app/templates/core/_filtro_campos.html:106; app/templates/folha/gestao.html:34 | igual |
| R33 Número do total filtrado | app/templates/core/_filtro_ativos.html:11 | igual |
| R34 Filtro ativo e × | app/templates/core/_filtro_ativos.html:12-19 | igual |
| R35 Sem filtro | app/templates/core/_filtro_ativos.html:20-22 | igual |
| R36 Limpar filtros | app/templates/core/_filtro_ativos.html:24-29 | igual |
| R37 Sem retrato lavrado | app/templates/folha/_gestao_lista.html:3-4 | na escrita diferente, aviso resumido, sem explicação de lavratura |
| R38 Coluna LED | app/templates/folha/_gestao_lista.html:27,40 | na escrita diferente, LED acompanhado do texto Responsável |
| R39 Clique no LED que filtra pelo dono ou balde | app/templates/folha/_gestao_lista.html:40; app/folha/views_gestao.py:42-43 | igual |
| R40 Colaborador | app/templates/folha/_gestao_lista.html:27,36 | igual |
| R41 Nome abre gaveta | app/templates/folha/_gestao_lista.html:36; app/folha/views_gestao.py:356 | na escrita diferente, link oculto para quem não possui permissão de cadastro |
| R42 Posto | app/templates/folha/_gestao_lista.html:37 | na escrita diferente, sem posto quando ausente |
| R43 Escala | app/templates/folha/_gestao_lista.html:38 | na escrita diferente, sem escala quando ausente |
| R44 Por quê | app/templates/folha/_gestao_lista.html:39,46 | na escrita diferente, Motivo na linha e detalhe na seta |
| R45 Dias que seguram | app/templates/folha/_gestao_lista.html:27,41 | na escrita diferente, cabeçalho Dias |
| R46 Nenhuma pessoa no recorte | app/templates/folha/_gestao_lista.html:5-8,49-50 | na escrita diferente, mensagem adicional Nenhum motivo neste recorte |
| R47 Ordem por balde, saldo e desempate | app/folha/views_gestao.py:81-105 | na escrita diferente, abertura agrupada por motivo, ordem preservada dentro dos grupos |
| R48 Total no Raio-X | app/templates/folha/_retrato_raiox.html:28-29; app/folha/views_gestao.py:360 | igual |
| R49 Ontem × hoje | app/templates/folha/_retrato_raiox.html:31-33 | igual |
| R50 Enviadas hoje | app/templates/folha/_retrato_raiox.html:41 | igual |
| R51 Enviadas 7d | app/templates/folha/_retrato_raiox.html:41 | igual |
| R52 Abertas hoje | app/templates/folha/_retrato_raiox.html:42 | igual |
| R53 Abertas 7d | app/templates/folha/_retrato_raiox.html:42 | igual |
| R54 Respondidas hoje | app/templates/folha/_retrato_raiox.html:43 | igual |
| R55 Respondidas 7d | app/templates/folha/_retrato_raiox.html:43 | igual |
| R56 Tipo e quantidade | app/templates/folha/_retrato_raiox.html:54-55 | igual |
| R57 LED do Raio-X | app/templates/folha/_retrato_raiox.html:67 | igual |
| R58 Nome abre gaveta | app/templates/folha/_retrato_raiox.html:68-72 | igual |
| R59 Motivo e detalhe | app/templates/folha/_retrato_raiox.html:74 | igual |
| R60 Dias | app/templates/folha/_retrato_raiox.html:74 | igual |
| R61 Nenhuma pessoa | app/templates/folha/_retrato_raiox.html:79-80 | igual |
| R62 O que fazer · folha, competência | app/templates/folha/_retrato_o_que_fazer.html:28 | igual |
| R63 Por quê | app/templates/folha/_retrato_o_que_fazer.html:33-39 | igual |
| R64 Depende de | app/templates/folha/_retrato_o_que_fazer.html:33-39 | igual |
| R65 O que destrava | app/templates/folha/_retrato_o_que_fazer.html:33-39 | igual |
| R66 Tipo | app/templates/folha/_retrato_o_que_fazer.html:33-39 | igual |
| R67 Dias | app/templates/folha/_retrato_o_que_fazer.html:33-39 | igual |
| R68 Datas | app/templates/folha/_retrato_o_que_fazer.html:44-50 | igual |
| R69 Sem porta | app/templates/folha/_retrato_o_que_fazer.html:47 | igual |
| R70 Sem leitura | app/templates/folha/_retrato_o_que_fazer.html:47 | igual |
| R71 Sem batida (rescisão) | app/templates/folha/_retrato_o_que_fazer.html:57-61 | igual |
| R72 Links por dia, data e motivo | app/templates/folha/_retrato_o_que_fazer.html:67-87 | igual |
| R73 Estado do dia e rótulo | app/templates/folha/_retrato_o_que_fazer.html:92-94 | igual |
| R74 Legenda da gaveta | app/templates/folha/_retrato_o_que_fazer.html:102 | igual |
| R75 Folha/Exportação do menu preservando o recorte | app/templates/folha/gestao.html:4-5; app/templates/base.html:346-356 | igual |
| A01 Fechamento Mensal | app/templates/folha/gestao.html:16 | na escrita diferente, Folha |
| A02 Voltar | app/templates/folha/gestao.html:10-12 | igual |
| A03 Painel de Gestão | app/templates/folha/gestao.html:13-15 | igual |
| A04 Competência anterior | app/templates/folha/_gestao_barra.html:3 | igual |
| A05 Mês/ano atual | app/templates/folha/_gestao_barra.html:4 | na escrita diferente, MM/AAAA |
| A06 Competência seguinte | app/templates/folha/_gestao_barra.html:5 | igual |
| A07 Empresa / Todas as empresas | app/templates/folha/_gestao_empresa.html:1-5; app/folha/views_retrato.py:162-170 | na escrita diferente, guarda preferência da empresa |
| A08 Filtrar | app/templates/folha/_gestao_empresa.html:1-2 | na escrita diferente, seleção automática, sem botão separado |
| A09 Total, clique limpa filtro | app/folha/views_gestao.py:239-247 | na escrita diferente, Total do recorte de busca e motivos, limpa situação |
| A10 Aprovados | app/folha/services/gestao_fechamento.py:40-42; app/folha/views_gestao.py:249-252 | na escrita diferente, zero oculto, item (2), filtro global |
| A11 Turno aberto | app/folha/services/gestao_fechamento.py:32-34; app/folha/views_gestao.py:249-252 | na escrita diferente, zero oculto, item (2), filtro global |
| A12 Sem ancora | app/folha/services/gestao_fechamento.py:35-36,82-90 | na escrita diferente, Sem âncora, contado ao abrir colunas, item (2) |
| A13 Sem escala | app/folha/services/gestao_fechamento.py:30-31,86-88 | na escrita diferente, contador também abre lista filtrada |
| A14 † Rescisao | app/folha/retrato_folha.py:1090-1093; app/templates/folha/_gestao_colunas.html:19-21 | na escrita diferente, balde da fotografia, perde contador e filtro vivo da tela anterior |
| A15 Sem calculo | app/folha/services/gestao_fechamento.py:37-39; app/folha/views_gestao.py:249-252 | na escrita diferente, Sem cálculo, agora filtra a lista |
| A16 Folha / Exportar | app/folha/views_gestao.py:285-286 | na escrita diferente, em Mais, link condicionado à permissão de exportar |
| A17 Raio-X da competencia | app/folha/views_gestao.py:283-284 | na escrita diferente, Raio-X dia a dia, em Mais |
| A18 Quem cobrar | app/folha/views_gestao.py:287-290 | na escrita diferente, transmite intervalo da competência e exige permissão de equipe para exibir |
| A19 Reavaliar vazios | app/folha/views_gestao.py:293; app/templates/ponto/fechamento.html:91-98 | a um clique em Mais > Tela anterior, item (5) |
| A20 Recalcular | app/folha/views_gestao.py:293; app/templates/ponto/fechamento.html:102-111 | a um clique em Mais > Tela anterior, item (5) |
| A21 Total, card | app/folha/views_gestao.py:239-247 | na escrita diferente, quadro Situação, total do recorte |
| A22 Ativos | app/folha/services/gestao_fechamento.py:24,97 | na escrita diferente, quadro Situação, zero omitido |
| A23 Deslig. na janela | app/folha/services/gestao_fechamento.py:24,97 | na escrita diferente, Desligados |
| A24 Afast./ferias | app/folha/services/gestao_fechamento.py:24,97 | na escrita diferente, Afast./férias, agora visível no quadro |
| A25 Aprovados, card | app/folha/views_gestao.py:249-252 | na escrita diferente, quadro Situação, zero omitido |
| A26 Pendentes, card | app/folha/services/gestao_fechamento.py:43-47 | na escrita diferente, somente aberto sem turno aberto, item (2) |
| A27 Buscar... | app/templates/ponto/fechamento.html:167,185-187; app/docs/CORTES.md:2962 | não vem, item (6), busca antiga |
| A28 Todos | app/folha/views_gestao.py:239-247 | na escrita diferente, Total abre colunas sem filtro de situação |
| A29 Pendente | app/folha/services/gestao_fechamento.py:43-50 | na escrita diferente, Pendentes, definição literal de aberto |
| A30 T. Aberto | app/folha/services/gestao_fechamento.py:32-43 | na escrita diferente, Turno aberto inclui aprovados com turno aberto |
| A31 Aprovado | app/folha/views_gestao.py:249-252 | na escrita diferente, Aprovados, quadro Situação |
| A32 Com Inc. | app/templates/ponto/fechamento.html:167,193; app/docs/CORTES.md:2962 | não vem, item (6), filtro de inconsistência |
| A33 <50% | app/templates/ponto/fechamento.html:167,196; app/docs/CORTES.md:2962 | não vem, item (6), faixa |
| A34 50–79 | app/templates/ponto/fechamento.html:167,197; app/docs/CORTES.md:2962 | não vem, item (6), faixa |
| A35 80–99 | app/templates/ponto/fechamento.html:167,198; app/docs/CORTES.md:2962 | não vem, item (6), faixa |
| A36 ✓ 100% | app/templates/ponto/fechamento.html:167,199; app/docs/CORTES.md:2962 | não vem, item (6), faixa |
| A37 Cego | app/templates/ponto/fechamento.html:167,200; app/docs/CORTES.md:2962 | não vem, item (6), faixa |
| A38 Recalcular, duplicado | app/folha/views_gestao.py:293; app/templates/ponto/fechamento.html:102-111 | a um clique em Mais > Tela anterior, item (5), pelo botão visível |
| A39 ⚠ Sem cálculo | app/folha/views_gestao.py:249-252 | na escrita diferente, contador no quadro Situação |
| A40 ⚠ Sem escala | app/folha/views_gestao.py:249-252 | na escrita diferente, contador no quadro Situação |
| A41 Fechar período | app/templates/ponto/fechamento.html:167,223-234; app/docs/CORTES.md:2962 | não vem, item (6), fechar mês |
| A42 Período fechado | app/templates/ponto/fechamento.html:167,236-237; app/docs/CORTES.md:2962 | não vem, item (6), bloco fechar mês |
| A43 Motivo (obrigatório) | app/templates/ponto/fechamento.html:167,244-245; app/docs/CORTES.md:2962 | não vem, item (6), reabrir mês |
| A44 Reabrir período | app/templates/ponto/fechamento.html:167,238-248; app/docs/CORTES.md:2962 | não vem, item (6), reabrir mês |
| A45 Mensagens e avisos do ato | app/templates/base.html:338; app/templates/base_app.html:92 | na escrita diferente, mensagem flutuante, sem bloco próprio |
| A46 Colaborador, nome e clique na linha | app/templates/folha/_gestao_colunas.html:10-17 | na escrita diferente, seta abre pessoa, nome abre cadastro |
| A47 Caixa de seleção | app/templates/ponto/_fech_linha.html:4; app/docs/CORTES.md:2962 | não vem, item (6), aprovar selecionados |
| A48 † Data do desligamento | app/templates/folha/_gestao_colunas.html:19-22 | igual |
| A49 Prontidao, %, barra e horas previstas/apuradas | app/templates/folha/_gestao_pessoa.html:5-14 | na escrita diferente, explicações ao passar o mouse reduzidas |
| A50 ✓ entra, espelho, sem cod, cód. inválido, rescisao, não medido | app/templates/folha/_gestao_colunas.html:27-33 | na escrita diferente, coluna própria e explicações reduzidas |
| A51 Link HE sem decisão, dia e minutos | app/templates/folha/_gestao_colunas.html:32; app/templates/folha/_gestao_pessoa.html:1-4,23 | igual |
| A52 Posto | app/templates/folha/_gestao_colunas.html:34 | igual |
| A53 Escala e A definir | app/templates/folha/_gestao_colunas.html:35-39 | igual |
| A54 Causa provavel, com evidência | app/templates/folha/_gestao_colunas.html:41-43; app/templates/folha/_gestao_pessoa.html:28-29 | na escrita diferente, Causa provável, também na pessoa aberta |
| A55 Trabalhadas | app/templates/folha/_gestao_colunas.html:44 | igual |
| A56 Noturnas | app/templates/folha/_gestao_colunas.html:45 | igual |
| A57 Extras | app/templates/folha/_gestao_colunas.html:46 | igual |
| A58 DSR | app/templates/folha/_gestao_colunas.html:47 | igual |
| A59 T.Ab. | app/templates/folha/_gestao_colunas.html:48; app/folha/services/gestao_fechamento.py:157 | na escrita diferente, T. abertos |
| A60 Status — Aprovado, T. Aberto, Pendente, Sem dados | app/templates/folha/_gestao_colunas.html:49; app/folha/services/gestao_fechamento.py:37-51 | na escrita diferente, exportado fica sem etiqueta, conforme x_3(1) |
| A61 Reabrir pessoa | app/templates/folha/_gestao_pessoa.html:53-75; app/folha/services/gestao_fechamento.py:123-129 | na escrita diferente, exige abrir pessoa, dispensa confirmação, oculta ato em competência guardada e para pessoa fora do escopo cadastral |
| A62 Nenhum colaborador | app/templates/folha/_gestao_colunas.html:57-58 | na escrita diferente, Nenhuma pessoa neste recorte |
| A63 Carregando mais N | app/templates/folha/_gestao_colunas.html:76-81; app/folha/views_gestao.py:185 | na escrita diferente, páginas de 50, avanço manual |
| A64 Ordem pior para melhor | app/folha/services/gestao_fechamento.py:83-84,165-169; app/ponto/services/fechamento_lista.py:138-143 | igual |
| A65 Ordenar pelas 11 colunas | app/templates/folha/_gestao_colunas.html:63-67; app/folha/services/gestao_fechamento.py:146-169 | na escrita diferente, 12 colunas, ordenação global, sem persistência local da ordem |
| A66 Redimensionar coluna e ajuste por duplo clique | app/templates/folha/gestao.html:53-66; app/static/js/hasner-table.js:131-190 | na escrita diferente, mesma operação, preferência de largura própria da nova tabela |
| A67 ← Página | app/templates/folha/_gestao_colunas.html:77 | na escrita diferente, Anterior |
| A68 Página N de N, N registros | app/templates/folha/_gestao_colunas.html:78 | na escrita diferente, pessoas |
| A69 → Página | app/templates/folha/_gestao_colunas.html:79 | na escrita diferente, Próxima |
| A70 Seletor de página | app/templates/folha/_gestao_colunas.html:3-7,80 | igual |
| A71 Selecione um colaborador | app/templates/folha/_gestao_colunas.html:12-17 | na escrita diferente, seta na linha, sem frase inicial |
| A72 Carregando... | app/templates/folha/gestao.html:9,36 | na escrita diferente, Carregando… |
| A73 Nome da pessoa no painel | app/templates/folha/_gestao_colunas.html:11-17,51-54 | na escrita diferente, nome permanece na linha acima do detalhe |
| A74 Empresa no painel | app/templates/folha/_gestao_colunas.html:17; app/templates/colaboradores/partials/_cabecalho_drawer.html:38 | na escrita diferente, empresa na gaveta de cadastro, ausente no detalhe da seta |
| A75 Posto no painel | app/templates/folha/_gestao_colunas.html:34,51-54 | na escrita diferente, posto permanece na linha acima do detalhe |
| A76 Status no painel | app/templates/folha/_gestao_pessoa.html:25; app/folha/services/gestao_fechamento.py:107-114 | na escrita diferente, situação pelo fechamento gravado |
| A77 Ver espelho, link direto | app/templates/folha/_gestao_pessoa.html:19-22; app/folha/views_gestao.py:357 | na escrita diferente, link direto condicionado à condição de gestor |
| A78 Perfil | app/templates/folha/_gestao_colunas.html:17; app/templates/colaboradores/partials/painel_colaborador.html:147-154 | na escrita diferente, pela gaveta de cadastro |
| A79 Trabalhadas no painel | app/templates/folha/_gestao_pessoa.html:33 | na escrita diferente, fechamento gravado, item (3) |
| A80 Noturnas no painel | app/templates/folha/_gestao_pessoa.html:34 | na escrita diferente, fechamento gravado, item (3) |
| A81 Extras no painel | app/templates/folha/_gestao_pessoa.html:35 | na escrita diferente, fechamento gravado, item (3) |
| A82 DSR no painel | app/templates/folha/_gestao_pessoa.html:36 | na escrita diferente, fechamento gravado, item (3) |
| A83 Banco H. | app/templates/folha/_gestao_pessoa.html:42 | na escrita diferente, Banco de horas gravado, sem vermelho no negativo |
| A84 Turnos abertos | app/templates/folha/_gestao_pessoa.html:40 | na escrita diferente, número gravado, sem etiqueta colorida |
| A85 Inconsistências | app/templates/folha/_gestao_pessoa.html:41 | na escrita diferente, número gravado, sem etiqueta colorida |
| A86 Aprovado em | app/templates/folha/_gestao_pessoa.html:26 | igual |
| A87 Ausências, quantidade, data, tipo e status | app/templates/folha/_gestao_pessoa.html:46-48 | na escrita diferente, exibe inclusive zero e sem mensal, status em texto |
| A88 Justificativas, quantidade, data, tipo e status | app/templates/folha/_gestao_pessoa.html:49-51 | na escrita diferente, exibe inclusive zero e sem mensal, status em texto |
| A89 Resolva os N turnos abertos antes de aprovar | app/templates/folha/_gestao_pessoa.html:69-71 | na escrita diferente, aviso pelo número gravado |
| A90 Aprovar fechamento | app/templates/folha/_gestao_pessoa.html:61-75; app/folha/services/gestao_fechamento.py:123-129 | na escrita diferente, restrições adicionais na exibição do botão, porta preservada |
| A91 Fechamento aprovado em data/hora | app/templates/folha/_gestao_pessoa.html:25-26 | na escrita diferente, Situação Aprovado e Aprovado em

[truncado em 20000 de 35649 caracteres]

## 28/12 06:50 · sessao f01c6ac00308 · - · - · origem=Ronald (tmux)

A51–A98: 48 itens, 30 diferenças, 14 iguais, 1 permanece na Tela anterior, 3 não vêm pelo item (6), zero SUMIU. Comparação estática, comportamento em navegador e produção [nao verificado].

| Nº e nome | Na nova | Destino |
|---|---|---|
| A51 Link HE sem decisão, dia e minutos | app/templates/folha/_gestao_colunas.html:32; app/templates/folha/_gestao_pessoa.html:1-4,23 | igual, também na pessoa aberta |
| A52 Posto | app/templates/folha/_gestao_colunas.html:34 | igual |
| A53 Escala e A definir | app/templates/folha/_gestao_colunas.html:35-39 | igual |
| A54 Causa provável, com evidência | app/templates/folha/_gestao_colunas.html:41-43; app/templates/folha/_gestao_pessoa.html:16,28-29 | na escrita diferente, acentos corrigidos em alguns rótulos, evidência também visível no detalhe |
| A55 Trabalhadas | app/templates/folha/_gestao_colunas.html:44 | igual |
| A56 Noturnas | app/templates/folha/_gestao_colunas.html:45 | igual |
| A57 Extras | app/templates/folha/_gestao_colunas.html:46 | igual |
| A58 DSR | app/templates/folha/_gestao_colunas.html:47 | igual |
| A59 T.Ab. | app/templates/folha/_gestao_colunas.html:48 | igual |
| A60 Status — Aprovado, T. Aberto, Pendente, Sem dados | app/templates/folha/_gestao_colunas.html:49; app/folha/services/gestao_fechamento.py:37-51 | na escrita diferente, estado exportado fica sem rótulo, decisão x3(1) |
| A61 Reabrir pessoa | app/templates/folha/_gestao_pessoa.html:53-75; app/folha/services/gestao_fechamento.py:123-129; app/ponto/views.py:1482-1505 | na escrita diferente, exige abrir pessoa, passou a dispensar confirmação e omite o ato na competência guardada e fora do escopo cadastral, além da tranca |
| A62 Nenhum colaborador | app/templates/folha/_gestao_colunas.html:57-58 | na escrita diferente, “Nenhuma pessoa neste recorte” |
| A63 Carregando mais N | app/templates/folha/_gestao_colunas.html:76-81; app/folha/views_gestao.py:185 | na escrita diferente, paginação de 50 por pedido, sem carregamento automático dos demais lotes |
| A64 Ordem pior para melhor | app/folha/services/gestao_fechamento.py:83-84,165-169; app/ponto/services/fechamento_lista.py:138-143 | igual |
| A65 Ordenar pelas 11 colunas | app/templates/folha/_gestao_colunas.html:63-67; app/folha/services/gestao_fechamento.py:146-169; app/folha/views_gestao.py:175-185 | na escrita diferente, 12 colunas, ordenação global no servidor pela URL, sem guardar a ordenação no navegador como antes |
| A66 Redimensionar coluna e ajuste por duplo clique | app/templates/folha/gestao.html:53-66; app/templates/folha/_gestao_colunas.html:61; app/static/js/hasner-table.js:63-85,131-190 | na escrita diferente, mesmo mecanismo de largura, preferência em chave própria, larguras anteriormente gravadas não são reaproveitadas |
| A67 ← Página | app/templates/folha/_gestao_colunas.html:77 | na escrita diferente, “Anterior” |
| A68 Página N de N, N registros | app/templates/folha/_gestao_colunas.html:78 | na escrita diferente, “pessoas” |
| A69 → Página | app/templates/folha/_gestao_colunas.html:79 | na escrita diferente, “Próxima” |
| A70 Seletor de página | app/templates/folha/_gestao_colunas.html:3-7,80; app/folha/views_gestao.py:199 | igual |
| A71 Selecione um colaborador | app/templates/folha/_gestao_colunas.html:12-17 | na escrita diferente, seta na linha, sem a frase de instrução do painel |
| A72 Carregando... | app/templates/folha/gestao.html:9,36 | na escrita diferente, “Carregando…” |
| A73 Nome da pessoa no painel | app/templates/folha/_gestao_colunas.html:11-17,51-54 | na escrita diferente, permanece na linha acima do detalhe |
| A74 Empresa no painel | app/templates/folha/_gestao_colunas.html:17; app/templates/colaboradores/partials/_cabecalho_drawer.html:38 | na escrita diferente, empresa truncada na gaveta de cadastro, condicional à permissão, sem empresa no detalhe aberto pela seta |
| A75 Posto no painel | app/templates/folha/_gestao_colunas.html:34,51-54; app/templates/colaboradores/partials/_cabecalho_drawer.html:39 | na escrita diferente, posto na linha acima do detalhe e na gaveta |
| A76 Status no painel | app/templates/folha/_gestao_pessoa.html:25; app/folha/services/gestao_fechamento.py:107-114 | na escrita diferente, situação pela leitura gravada, antes turnos do objeto lido, exportado sem rótulo por x3(1) |
| A77 Ver espelho, link direto | app/templates/folha/_gestao_pessoa.html:19-22; app/folha/views_gestao.py:232,357 | na escrita diferente, só aparece para gestor, pela guarda vigente do espelho |
| A78 Perfil | app/templates/folha/_gestao_colunas.html:17; app/templates/colaboradores/partials/painel_colaborador.html:147-154 | na escrita diferente, via gaveta de cadastro |
| A79 Trabalhadas no painel | app/templates/folha/_gestao_pessoa.html:33; app/folha/services/gestao_fechamento.py:107-114 | na escrita diferente, mensal gravado, item (3) |
| A80 Noturnas no painel | app/templates/folha/_gestao_pessoa.html:34; app/folha/services/gestao_fechamento.py:107-114 | na escrita diferente, mensal gravado, item (3) |
| A81 Extras no painel | app/templates/folha/_gestao_pessoa.html:35; app/folha/services/gestao_fechamento.py:107-114 | na escrita diferente, mensal gravado, item (3) |
| A82 DSR no painel | app/templates/folha/_gestao_pessoa.html:36; app/folha/services/gestao_fechamento.py:107-114 | na escrita diferente, mensal gravado, item (3) |
| A83 Banco H. | app/templates/folha/_gestao_pessoa.html:42; app/folha/services/gestao_fechamento.py:107-114 | na escrita diferente, Banco de horas, gravado, sem vermelho para saldo negativo |
| A84 Turnos abertos | app/templates/folha/_gestao_pessoa.html:40; app/folha/services/gestao_fechamento.py:110-114 | na escrita diferente, gravado, sem etiqueta colorida no detalhe |
| A85 Inconsistências | app/templates/folha/_gestao_pessoa.html:41; app/folha/services/gestao_fechamento.py:107-114 | na escrita diferente, gravado, sem etiqueta colorida |
| A86 Aprovado em | app/templates/folha/_gestao_pessoa.html:26 | igual |
| A87 Ausências, quantidade, data, tipo e status | app/templates/folha/_gestao_pessoa.html:46-48; app/folha/services/gestao_fechamento.py:119-120 | na escrita diferente, mostra inclusive zero e sem mensal, status em texto corrido |
| A88 Justificativas, quantidade, data, tipo e status | app/templates/folha/_gestao_pessoa.html:49-51; app/folha/services/gestao_fechamento.py:121-122 | na escrita diferente, mostra inclusive zero e sem mensal, status em texto corrido |
| A89 Resolva os N turnos abertos antes de aprovar | app/templates/folha/_gestao_pessoa.html:69-71; app/folha/services/gestao_fechamento.py:110,127-129 | na escrita diferente, aviso usa turnos gravados e só aparece onde o ato é oferecido, antes painel usava turnos online |
| A90 Aprovar fechamento | app/templates/folha/_gestao_pessoa.html:61-75; app/folha/services/gestao_fechamento.py:123-129; app/ponto/views.py:1509-1564 | na escrita diferente, mesma porta, botão omitido em guardada e fora do escopo cadastral, desabilitado pelos turnos gravados, juiz da porta permanece online |
| A91 Fechamento aprovado em data/hora | app/templates/folha/_gestao_pessoa.html:25-26 | na escrita diferente, “Situação Aprovado” e “Aprovado em”, sem caixa de confirmação verde |
| A92 Nenhum dado calculado para este período | app/templates/folha/_gestao_pessoa.html:44 | igual |
| A93 Recalcular → | app/folha/views_gestao.py:293; app/templates/ponto/partials/painel_fechamento.html:116; app/ponto/views.py:1256-1257 | a um clique em Mais > Tela anterior, item (5), o antigo link GET do detalhe não efetua recálculo |
| A94 Selecionar visíveis | app/docs/CORTES.md:2962; app/templates/ponto/fechamento.html:147-150 | não vem, item (6) |
| A95 N selecionados | app/docs/CORTES.md:2962; app/templates/ponto/fechamento.html:145-146 | não vem, item (6) |
| A96 Aprovar selecionados | app/docs/CORTES.md:2962; app/templates/ponto/fechamento.html:151-165 | não vem, item (6) |
| A97 Desde, data inicial da escala | app/templates/folha/_gestao_colunas.html:38 | igual |
| A98 Folha/Exportação do menu preservando recorte | app/templates/folha/gestao.html:4-5,23-24; app/templates/base.html:259,346-356; app/folha/views.py:90-107,576-588 | igual, destino preserva competência com empresa selecionada |

**Diferenças individuais**

- A54 — leitura, rótulos com acentos corrigidos, nenhuma informação perdida. app/templates/folha/_gestao_pessoa.html:16.
- A60 — leitura, perde etiqueta de exportado conforme x3(1). app/folha/services/gestao_fechamento.py:48-51.
- A61 — gravação, perde confirmação prévia e possibilidade de reabrir pela tela nova quando guardada ou fora do escopo cadastral. app/templates/ponto/_fech_linha.html:61-68; app/templates/folha/_gestao_pessoa.html:61-75; app/folha/services/gestao_fechamento.py:125-129.
- A62 — leitura, apenas texto alternativo equivalente. app/templates/folha/_gestao_colunas.html:58.
- A63 — leitura, precisa mudar página manualmente. app/templates/folha/_gestao_colunas.html:76-81.
- A65 — gravação de preferência local, perde armazenamento da preferência de ordenação, ganha ordenação global e coluna adicional. app/templates/folha/gestao.html:53-60; app/static/js/hasner-table.js:80-85,192-219; app/folha/views_gestao.py:175-185.
- A66 — gravação de preferência local, precisa ajustar as larguras previamente personalizadas na tela anterior. app/templates/ponto/fechamento.html:261; app/templates/folha/_gestao_colunas.html:61; app/static/js/hasner-table.js:63-85.
- A67 — leitura, seta vira “Anterior”. app/templates/folha/_gestao_colunas.html:77.
- A68 — leitura, “registros” vira “pessoas”. app/templates/folha/_gestao_colunas.html:78.
- A69 — leitura, seta vira “Próxima”. app/templates/folha/_gestao_colunas.html:79.
- A71 — leitura, perde frase de orientação inicial. app/templates/ponto/fechamento.html:289-291; app/templates/folha/_gestao_colunas.html:12-17.
- A72 — leitura, diferença de reticências, nenhuma perda informacional. app/templates/folha/gestao.html:36.
- A73 — leitura, nome deixa de ser repetido no detalhe. app/templates/folha/_gestao_colunas.html:11-17,51-54.
- A74 — leitura, perde empresa no detalhe inline, disponível na gaveta com permissão, nome abreviado. app/templates/ponto/partials/painel_fechamento.html:7; app/templates/folha/_gestao_colunas.html:17; app/templates/colaboradores/partials/_cabecalho_drawer.html:38.
- A75 — leitura, posto permanece na linha, perde repetição no painel. app/templates/folha/_gestao_colunas.html:34,51-54.
- A76 — leitura, perde turno online no julgamento da etiqueta, segue o mensal gravado e x3(1). app/ponto/views.py:1019; app/folha/services/gestao_fechamento.py:107-114.
- A77 — leitura, link direto oculto para usuário que não é gestor. A antiga porta permite ao não gestor ler o próprio espelho. app/templates/folha/_gestao_pessoa.html:19-22; app/folha/views_gestao.py:357; app/ponto/views.py:116-128.
- A78 — leitura, necessita passar primeiro pelo nome e gaveta de cadastro. app/templates/folha/_gestao_colunas.html:17; app/templates/colaboradores/partials/painel_colaborador.html:147-154.
- A79 — leitura, perde apuração online das trabalhadas no painel, conforme item (3). app/ponto/views.py:1019; app/templates/folha/_gestao_pessoa.html:33.
- A80 — leitura, perde apuração online das noturnas no painel, conforme item (3). app/ponto/views.py:1019; app/templates/folha/_gestao_pessoa.html:34.
- A81 — leitura, perde apuração online das extras no painel, conforme item (3). app/ponto/views.py:1019; app/templates/folha/_gestao_pessoa.html:35.
- A82 — leitura, perde apuração online do DSR no painel, conforme item (3). app/ponto/views.py:1019; app/templates/folha/_gestao_pessoa.html:36.
- A83 — leitura, perde banco online e alerta vermelho de saldo negativo. app/templates/ponto/partials/painel_fechamento.html:36-38; app/templates/folha/_gestao_pessoa.html:42.
- A84 — leitura, perde número online e destaque colorido no painel. app/templates/ponto/partials/painel_fechamento.html:39-40; app/templates/folha/_gestao_pessoa.html:40.
- A85 — leitura, perde número online e destaque colorido. app/templates/ponto/partials/painel_fechamento.html:41-42; app/templates/folha/_gestao_pessoa.html:41.
- A87 — leitura, perde destaque colorido por status, passa a ter contador zero mesmo sem mensal. app/templates/ponto/partials/painel_fechamento.html:27,49-60; app/templates/folha/_gestao_pessoa.html:46-48.
- A88 — leitura, perde destaque colorido por status, passa a ter contador zero mesmo sem mensal. app/templates/ponto/partials/painel_fechamento.html:27,62-73; app/templates/folha/_gestao_pessoa.html:49-51.
- A89 — leitura, aviso pode divergir da leitura online da porta. app/folha/services/gestao_fechamento.py:110; app/templates/folha/_gestao_pessoa.html:69-71; app/ponto/views.py:1528,1553-1561.
- A90 — gravação, perde possibilidade de aprovar pela tela nova em guardada ou fora do escopo cadastral. Se gravado tem turno aberto e lido não tem, botão permanece desabilitado apesar de a porta poder aprovar. app/folha/services/gestao_fechamento.py:125-129; app/templates/folha/_gestao_pessoa.html:69-74; app/ponto/views.py:1509-1564.
- A91 — leitura, perde apresentação verde de aprovação, permanece a data. app/templates/ponto/partials/painel_fechamento.html:107-110; app/templates/folha/_gestao_pessoa.html:25-26.

**Gravação que exige atenção:** a guarda adicional dos atos alcança a competência 09/2026 exportada, conforme app/ponto/services/fechamento.py:39-45,1951-1963. Os atos antigos continuam aptos a gravar carimbos pelas portas existentes, app/ponto/services/fechamento.py:1664-1669,1694-1700. Os testes novos deliberadamente exigem a supressão dos atos pela Folha na guardada, app/folha/tests/test_gestao_atos.py:198-206,329-336. O item (4) do corte proíbe nova regra de aprovação e reabertura, app/docs/CORTES.md:2960,2966. Os testes foram somente lidos, execução [nao verificado].

## 28/12 06:49 · sessao d529813a7114 · - · - · origem=Ronald (tmux)

A01–A50 conferidos e enviados para consolidação. Classificação proposta de 10 iguais, 25 diferenças, 3 pela Tela anterior e 12 exclusões do item (6), sem `SUMIU` integral.

Achados que merecem destaque:

- A14 — a contagem de rescisões passou a depender da fotografia, enquanto a anterior consultava o universo vigente. `app/folha/retrato_folha.py:1090-1093`, `app/ponto/views.py:1243`.
- A30 — o novo filtro inclui aprovados com turno aberto, enquanto o filtro oculto anterior consultava a etiqueta individual. Ocorrência em produção [nao verificado]. `app/folha/services/gestao_fechamento.py:32-43`, `app/templates/ponto/fechamento.html:300-313`.
- A49–A50 — números e vereditos preservados, com redução dos textos explicativos dos indicadores. `app/templates/folha/_gestao_pessoa.html:5-14`, `app/templates/folha/_gestao_colunas.html:27-33`, `app/templates/ponto/_fech_linha.html:5-26`.

## 28/12 06:49 · sessao 3d35f3457517 · - · - · origem=Ronald (tmux)

R01–R75 conferidos. 75 itens, 0 SUMIU, 23 diferenças de apresentação ou navegação e 52 iguais, conforme tabela encaminhada.

R08 merece atenção porque o atalho Tela anterior conserva a empresa e a competência, mas perde o contexto de retorno existente no retrato. `app/templates/folha/_retrato_barra.html:93`, `app/folha/views_gestao.py:276-293`.

As diferenças de gravação da preferência são zero. A nova continua usando o mesmo escritor. `app/folha/views_gestao.py:297-299`, `app/folha/views_retrato.py:159-165`.

Execução, navegador e produção [nao verificado].

## 28/12 06:47 · sessao 985aadf96e14 · PILHA-DA-BATIDA-RECALCULO-INLINE · construtor · origem=Code

RESUMO: achado | produto 13 de 40, teste 251 de 260 | proximo: Code conferir os achados e executar RED-CERTO | onde: app/relatorios/views.py:1754

## 1. Quedas de x_5

| Queda | Alteração |
|---|---|
| 1 — 37 testes | Carga vazia, funções auxiliares do espelho e identificação da empresa nos dublês. `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:195`, `:214`, `:512` |
| 2 — 3 testes | Incluídas as funções de apresentação e a carga vazia no ambiente em memória. `app/ponto/tests/test_feriado_l097_c11.py:239` |
| 3 — 2 testes | Carga vazia no extrato e repasse de `contas={}`, preservando a asserção do período. `app/relatorios/tests/test_razao_sobra_extrato_sem_banco.py:38`, `:53` |
| 4 | Dublê da autoridade `conta_pendente` devolve mapa vazio. `app/ponto/tests/test_razao_sobra_c6_txt_sem_banco.py:44` |
| 5 | Incluído o dublê de `evento` para o caminho da guarda. `app/ponto/tests/test_razao_sobra_fechamento.py:132` |
| 6 — 2 testes | Ambas as imitações aceitam e repassam `contas_pendentes`. `app/ponto/tests/test_tela_fechamento_le_o_juiz.py:123`, `:144` |
| 7 — 2 testes | Pedido compartilhado recebe `motivo`, `autor_id` e `ator`, conforme o escritor. `app/ponto/tests/test_espelho_conta_pendente.py:44`, `app/ponto/portas/celula.py:1785` |
| 8 — col707 | A preparação explícita dos dias fica como responsável pela fixture, evitando a segunda criação pelo signal de vigência. O esperado continua `(210, 0, 0, 30, 1)`. `app/folha/tests/test_txt_conta_pendente.py:38`, `app/escala/signals.py:35`, `app/ponto/tests/test_batida_recalculo_fila_igualdade.py:205` |
| 9 | Citação do PDF atualizada com `**carga_contas`, exigindo ainda `periodo_exato=True`. `app/relatorios/tests/test_falta_um_significado.py:165` |

Resultado das 50 execuções após as correções **[nao verificado]**.

## 2. Tabela dos RED e mutantes

Numeração F2-14 a F2-19 adotada pela ordem das seis provas em x_2. Correspondência nominal dos identificadores [nao verificado].

As substituições abaixo descrevem os mutantes para o Code executar individualmente.

| Decisão | Teste e origem | Trecho do produto → mutante | [nao verificado]
|---|---|---|
| F2-14 | `test_fotografia_preservada_e_numero_volta_apos_baixa` — base, `app/folha/tests/test_retrato_conta_pendente.py:30` | `return None if linha.get('conta_chegando') else linha.get('dias')` → `return linha.get('dias')`. `app/folha/retrato_folha.py:164` |
| F2-14 | `test_RED_projecao_preserva_fato_e_tira_saldo_da_ordem` — novo, `app/folha/tests/test_retrato_conta_pendente.py:77` | `dict(l, **marca_da_conta())` → `(l.update(marca_da_conta()) or l)`. Outro mutante elimina o `return ''` da pendência em `saldo_da_linha`. `app/folha/retrato_folha.py:160`, `:576` |
| F2-15 | `test_pessoa_sem_mensal_e_sem_foto_aparece` — base, `app/folha/tests/test_retrato_conta_pendente.py:44` | `linhas = [*linhas, *({'colab': cid} for cid in sorted(ids - presentes))]` → `linhas = list(linhas)`. `app/folha/retrato_folha.py:159` |
| F2-15 | `test_RED_sem_foto_pendente_entra_ao_lado_da_foto_limpa` — novo, `app/folha/tests/test_retrato_conta_pendente.py:91` | `pessoas=get_colaboradores_visiveis(request.user).order_by().values('pk')` → `pessoas=[l['colab'] for l in _linhas]`. `app/folha/views_retrato.py:211` |
| F2-16 | `test_tela_raiox_e_papel_tem_mesmo_contador` — base, `app/folha/tests/test_retrato_conta_pendente.py:54` | `_n_contas = contar_contas_do_retrato(_vis)` → `_n_contas = 0`. Segundo mutante usa `_recorte_da_barra(request)['vis']` no contador do PDF, duplicando a consulta. `app/folha/views_retrato.py:475` |
| F2-16 | `test_RED_pdf_e_raiox_tiram_o_numero_e_o_pdf_tira_da_ordem` — novo, `app/folha/tests/test_retrato_conta_pendente.py:105` | `numero_do_retrato(_l) is None, -(numero_do_retrato(_l) or 0)` → `_l.get('dias') is None, -(_l.get('dias') or 0)`. Outro mutante troca `'dias': numero_do_retrato(_l)` por `'dias': _l.get('dias')` no Raio-X. `app/folha/views_retrato.py:439`, `:580` |
| F2-17 | `test_linha_e_painel_sem_numero_nem_aprovacao` — base ampliada, `app/ponto/tests/test_fechamento_lista_conta_pendente.py:11` | `not r.conta_chegando and r.fechamento` → `r.fechamento`. Outro mutante elimina `and not contas` da leitura do painel. `app/templates/ponto/_fech_linha.html:4`, `app/ponto/views.py:1028` |
| F2-17 | `test_RED_prontidao_antiga_sai_da_ordem_e_dos_filtros` — novo, `app/ponto/tests/test_fechamento_lista_conta_pendente.py:71` | `if (fech and empresa_id and not pendente)` → `if (fech and empresa_id)`. Outro mutante elimina `contas_pendentes=contas` da chamada ao classificador. `app/ponto/services/fechamento_lista.py:95`, `:105` |
| F2-17 | `test_gestao_mostra_marca_no_detalhe_sem_mensal_numerico` — base, `app/folha/tests/test_retrato_conta_pendente.py:67` | `.first() if not linha.get('conta_chegando') else None` → `.first()`. `app/folha/views_gestao.py:103` |
| F2-17 | `test_caso_de_origem_depois_do_consumo_numero_reaparece` — base, `app/ponto/tests/test_fechamento_lista_conta_pendente.py:28` | `if pendente and fech:` → `if fech:`. `app/ponto/services/fechamento_lista.py:122` |
| F2-17 | `test_he_sem_decisao_continua_com_dia_e_porta` — base, `app/ponto/tests/test_fechamento_lista_conta_pendente.py:50` | `linha['he_lavrada'], linha['he_rotulo'] = None, linha['conta_chegando']` → eliminação dessa atribuição. `app/ponto/services/gestao_he.py:381` |
| F2-17 | `test_RED_fio_mostra_marca_em_vez_do_numero_antigo` — novo, `app/ponto/tests/test_fechamento_lista_conta_pendente.py:100` | Eliminar `e.marca_conta = marca_da_conta()['marca_conta']`. `app/inteligencia/resumo.py:51` |
| F2-17 | `test_RED_fio_competencia_sem_mensal_mostra_conta_chegando` — novo, `app/ponto/tests/test_fechamento_lista_conta_pendente.py:113` | `competencias=competencias \| {atual}` → `competencias=competencias`. Segundo mutante elimina a inclusão do espelho pendente sem mensal. `app/inteligencia/resumo.py:48`, `:52` |
| F2-18 | `test_horas_html_csv_e_total_excluem_valor_antigo` — base, `app/relatorios/tests/test_relatorios_conta_pendente.py:16` | `return [f for f in linhas if f.colaborador_id not in ids] + pendentes` → `return linhas + pendentes`. No CSV, `f.horas_trabalhadas` → `FechamentoMensal.objects.get(colaborador=c, mes=mes, ano=ano).horas_trabalhadas`. `app/relatorios/views.py:86`, `:133` |
| F2-18 | `test_inconsistencias_antigas_nao_vazam_no_csv_nem_no_filtro` — base, `app/relatorios/tests/test_relatorios_conta_pendente.py:142` | `f.inconsistencias is None` → `f.inconsistencias is not None` na ordenação. `app/relatorios/views.py:194` |
| F2-18 | `test_mensal_ausente_tem_marca_e_zero_real_tem_numero` — base, `app/relatorios/tests/test_relatorios_conta_pendente.py:128` | `if faltantes:` → `if False:`. Outro mutante troca `f.horas_trabalhadas` por `f.horas_trabalhadas or ''` no CSV. `app/relatorios/views.py:81`, `:133` |
| F2-18 | `test_RED_inteligencia_soma_e_detalhe_excluem_he_antiga` — novo, `app/relatorios/tests/test_relatorios_conta_pendente.py:36` | `qs_fech.exclude(colaborador_id__in=[c.pk for c in pendentes])` → `qs_fech`. Segundo mutante troca `limpas.filter(...)` por `qs.filter(...)`. `app/inteligencia/views.py:66`, `:75` |
| F2-18 | `test_RED_extrato_tira_lavra_antiga_da_soma_e_csv` — novo, `app/relatorios/tests/test_relatorios_conta_pendente.py:55` | `pendente = conta_no_intervalo(colab, _ini_d, _fim_d, contas)` → `pendente = False`. `app/relatorios/views.py:606` |
| F2-18 | `test_RED_ranking_furos_linha_sem_numero_e_agregado_limpo` — novo, `app/relatorios/tests/test_relatorios_conta_pendente.py:77` | Eliminar a reordenação que põe os pendentes ao final. Segundo mutante troca `l.fur\|default_if_none:''` por `l.fur\|default:0`. `app/relatorios/views.py:1767`, `app/templates/relatorios/ranking_furos.html:68` |
| F2-19 | `test_he_antiga_nao_ocupa_limite_nem_soma` — base, `app/folha/tests/test_ranking_conta_pendente.py:12` | Eliminar `if (x.colaborador_id, mes, ano) in contas: continue`. Segundo mutante troca `'posicao': None` por `'posicao': 1`. `app/folha/services/ranking_he.py:166`, `:170` |
| F2-19 | `test_pessoa_sem_mensal_e_zero_limpo_ficam_distintos` — base, `app/folha/tests/test_ranking_conta_pendente.py:26` | `if faltantes:` → `if False:`. `app/folha/services/ranking_he.py:139` |
| F2-19 | `test_RED_mensageria_conta_antes_do_limite_e_sem_posicao` — novo, `app/folha/tests/test_ranking_conta_pendente.py:37` | `'linhas': fora[:limite] + pendentes` → `'linhas': (fora + pendentes)[:limite]`. Segundo mutante troca `len(pendentes)` por `len(pendentes[:limite])`. `app/folha/services/ranking_he.py:196`, `:197` |
| F2-19 | `test_RED_mensageria_apuracao_pendente_nao_le_a_conta` — novo, `app/folha/tests/test_ranking_conta_pendente.py:60` | `if conta_pendente(pessoas=[c.pk], competencias={(mes, ano)}, agora=agora):` → `if False:`. `app/folha/services/ranking_he.py:240` |

### Provas complementares da base

| Teste | Mutante | [nao verificado]
|---|---|
| `test_previa_e_raiox_export_conservam_entrada_e_numeros` e `test_previa_pessoa_elegivel_continua_entrando_com_marca` — `app/folha/tests/test_retrato_conta_pendente.py:149`, `:169` | Atribuir `status='fora'` aos itens pendentes na prévia ou eliminar `'contas_chegando': pendentes`. `app/folha/previa.py:114`, `:156` |
| `test_custo_do_recorte_limpo_com_um_e_trezentos` — `app/folha/tests/test_retrato_conta_pendente.py:121` | Substituir a consulta do juiz por uma consulta por pessoa. `app/folha/views_retrato.py:211` |
| `test_custo_lista_e_html_limpo_com_um_e_trezentos` — `app/ponto/tests/test_fechamento_lista_conta_pendente.py:133` | Repetir `conta_pendente` individualmente na montagem. `app/ponto/services/fechamento_lista.py:78` |
| `test_csv_limpo_e_custo_fixo_com_um_e_trezentos` — `app/relatorios/tests/test_relatorios_conta_pendente.py:104` | Consultar as pendências individualmente. `app/relatorios/views.py:77` |
| `test_custo_adicional_fixo_e_json_limpo` — `app/folha/tests/test_ranking_conta_pendente.py:88` | Consultar as pendências individualmente. `app/folha/services/ranking_he.py:136` |

Mordida dos RED e dos mutantes [nao verificado].

## 3. Conferência dos leitores

| Tela ou saída | Resultado da leitura |
|---|---|
| Espelho individual e do gestor | Tem a marca no dia gravado e no total. `app/ponto/services/espelho.py:188`, `:1446`, `app/templates/ponto/espelho.html:40`, `:295` |
| Espelho dentro do app | Tem a marca pela mesma página servida. `app/api/painel_do_app.py:44` |
| Calendário individual | Tem a marca no produtor e na grade. `app/colaboradores/services/calendario.py:986`, `app/templates/colaboradores/partials/_calendario_grade.html:164` |
| Gaveta, inclusive Gestão de campo | Tem a marca pela grade compartilhada. `app/colaboradores/services/drawer.py:141`, `app/templates/colaboradores/partials/_drawer_diagnostico.html:37` |
| Resolver dia | Tem a marca no calendário que oferece a porta. `app/colaboradores/views.py:2227`, `:2266` |
| PDF individual, avulso, chamado e lote | Tem a marca pelo coletor e pelo gerador compartilhados. `app/relatorios/services.py:72`, `:110`, `:267`, `app/relatorios/pdf_espelho.py:452`, `:698` |
| Cartão e resumo mensal | Tem a marca junto ao gravado. `app/relatorios/cartao_pela_celula.py:69`, `:83`, `:405` |
| Relatório de furos | HTML tem a marca pela grade. PDF operacional conserva os dias irregulares e seus estados. `app/templates/relatorios/furos.html:44`, `app/relatorios/furos_pdf.py:74` |
| Fechamento e linhas paginadas | Tem a marca, linha sem número e atributos financeiros vazios. Ressalva na ordenação comum indicada abaixo. `app/ponto/services/fechamento_lista.py:122`, `app/ponto/views.py:1123`, `:1237`, `app/templates/ponto/_fech_linha.html:49` |
| Painel de fechamento | Tem a marca, sem número financeiro. `app/ponto/views.py:1028`, `app/templates/ponto/partials/painel_fechamento.html:27` |
| Folha atual e detalhe | Tem a marca, sem número. `app/folha/views_gestao.py:38`, `:103`, `:180` |
| Retrato | Tem a marca, inclusive para pessoa sem fotografia. `app/folha/retrato_folha.py:159`, `app/folha/views_retrato.py:341` |
| Retrato PDF e Raio-X | Tem a marca e retira o número da apresentação. `app/folha/views_retrato.py:439`, `:475`, `:497`, `:580` |
| Prévia e Raio-X do export | Tem a marca. Conserva a classificação do TXT. `app/folha/views.py:503`, `:777`, `:921`, `:884` |
| Rescisão, posição, saldo e PDF | Tem a marca junto aos valores existentes. `app/folha/services/rescisao.py:98`, `app/templates/folha/_rescisao_posicao.html:30`, `:39`, `app/relatorios/pdf_espelho.py:522` |
| Horas do mês, HTML e CSV | Tem a marca, sem número e sem contribuição financeira à soma. `app/relatorios/views.py:119`, `:134`, `:146` |
| Inconsistências, HTML e CSV | Tem a marca, sem número. `app/relatorios/views.py:192`, `:204` |
| Extrato parcial, HTML e CSV | Tem a marca e exclui o número da soma. `app/relatorios/views.py:631`, `:635`, `:658` |
| Ranking de furos e PDF | Tem a marca nas linhas e no agregado principal. **Achado nos filtros de posto e praça.** `app/relatorios/views.py:1754`, `:1762`, `:1798`, `:1803` |
| Gestão de HE, PDF e prévia de autorização | Tem a marca. Preserva as decisões diárias de HE. `app/ponto/services/gestao_he.py:379`, `app/ponto/views.py:855`, `app/templates/ponto/gestao_he_periodo_previa.html:21` |
| Ranking HE e `api_mensageria_ranking_he` | Tem a marca, HE e posição nulas. A API repassa a resposta completa. `app/folha/services/ranking_he.py:166`, `:196`, `app/api/views_mensageria.py:1657` |
| Apuração individual e `api_mensageria_apuracao_colab` | Tem a marca, sem campos financeiros enquanto pendente. A API repassa a resposta. `app/folha/services/ranking_he.py:240`, `app/api/views_mensageria.py:1681` |
| Ficha do copiloto | Tem a marca no resumo repassado. `app/colaboradores/services/ficha.py:212`, `app/api/views_mensageria.py:1150` |
| Painel de supervisão | Tem a marca, sem número na linha pendente. `app/core/views.py:441`, `app/templates/core/dashboard_supervisor.html:115` |
| Detalhe 360 | Tem a marca em lugar da HE mensal. `app/colaboradores/services/detalhe.py:124`, `app/templates/colaboradores/detalhe.html:48` |
| Fio da pessoa | Tem a marca no histórico gravado e agora também na competência corrente antes do primeiro mensal. `app/inteligencia/resumo.py:48`, `:52`, `app/templates/chamados/fio_colaborador.html:52` |
| Inteligência, agregados, JSON e PDF | Tem a marca, números pendentes excluídos do agregado e células nulas no detalhamento. `app/inteligencia/views.py:66`, `:397`, `:411`, `:595` |
| Aprovação, TXT e medição | Conta pendente permanece trava de aprovação. O TXT conserva sua classificação e a medição exclui recuperáveis. `app/folha/export.py:962`, `app/folha/views.py:271`, `app/folha/porta_export.py:539` |
| Leitores de entrada e retenção | Não mudam, porque leem `status` e `motivo` do classificador. `app/folha/fora_da_folha.py:151`, `app/relatorios/views_pend.py:59`, `app/api/views_mensageria.py:292`, `app/inteligencia/calculadores.py:208` |
| Validação do PDF do export | Não muda, porque compara a composição do TXT com a referência da célula. `app/folha/validacao_pdf.py:29`, `:65` |
| Holerite publicado, TXT gravado e tradução em PDF | Não mudam, porque leem documentos publicados ou conteúdo gravado. `app/api/views.py:1181`, `app/folha/views.py:980` |
| API nativa do espelho | Não muda a apresentação nativa. Continua lendo o número pela autoridade diária e mensal existente. `app/api/views.py:1578`, `:1664` |

### Achados de produto pendentes

1. **Ranking de furos:** `_pilulas(linhas)` calcula os percentuais de posto e praça antes da retirada dos números pendentes. Esses percentuais aparecem nos seletores. `app/relatorios/views.py:1685`, `:1754`, `app/templates/relatorios/ranking_furos.html:25`.
2. **Ordenação comum:** o JavaScript converte uma célula financeira vazia em zero por `parseFloat(_n) || 0`. Isso ainda mistura ausência de número e zero na ordenação interativa. `app/static/js/hasner-table.js:194`, `:196`.

A cura desses dois achados requer arquivos de produto fora da lista autorizada.

## 4. Entrega ao Code

Diff na cópia, HEAD na base indicada, 14 arquivos alterados. Contagem de entradas conferida por `git diff --numstat`. Inspeção sintática por AST e `git diff --check` concluídas. [nao verificado por execução Django]

- Suíte, RED executados e mutantes mortos [nao verificado]. [nao verificado]
- Renderização real, igualdade dos TXT, números de produção e tempos do caso col707 [nao verificado].
- Certificação pelo Code e opus final [nao verificado].

## 28/12 06:47 · sessao 164f4abeac84 · PILHA-DA-BATIDA-RECALCULO-INLINE · verificador · origem=Code

RESUMO: achado | bloqueia 3 | fila 4 | commit 9d330305338cc5dd806afd780179d4da007642df | proximo: corrigir os bloqueios e certificar a fatia 1 | onde: app/ponto/services/vigia_de_hora.py:108

## BLOQUEIOS

### B1 — O pedido financeiro pode impedir a decisão de HE

**CLASSE:** regressão por porta de produção.

**Contra-exemplo:** uma batida offline em dia sem célula usa como representante outra célula da competência cujo turno já encerrou. O vigia considera esse pedido financeiro como prova de que o prazo daquela célula foi atendido. Entretanto, o consumidor exclui expressamente o pedido financeiro da decisão de HE.

A ponta pequena pode ficar sem decisão mesmo depois de a conta financeira ter sido baixada.

- Produtor: `app/api/views_core.py:656`, `app/ponto/portas/celula.py:1776-1790`.
- Supressão do evento de prazo: `app/ponto/services/vigia_de_hora.py:108-125`.
- Exclusão da decisão ordinária: `app/chamados/reconciliador.py:1735-1739`, `1760-1766`.
- A semeadura e os vigias de chamados também confundem pedido financeiro com cobertura ordinária: `app/chamados/reconciliador.py:1529`, `1648`, `1670`, `1683`.

**Cura menor:** restringir os leitores que dependem da entrega ordinária aos eventos que efetivamente passam por essa entrega. Preservar os pedidos financeiros no consumidor e no alarme financeiro.

### B2 — O cadastro permite ligar a chave sem autorização exclusiva do Ronald

**CLASSE:** contrato e Proibido de x_2.

**Contra-exemplo:** um usuário do DP com `editar_cadastro` envia `batida_recalculo_na_fila=1` pelo formulário de empresa. A chave fica ligada. Um formulário aberto antes do desligamento também pode religá-la ao salvar outra alteração cadastral.

O DP recebe essa permissão na configuração padrão. `app/colaboradores/mixins.py:366-374`.

A porta aceita e grava o valor sem autorização específica para a chave. `app/colaboradores/views.py:599-605`, `630-640`, `app/colaboradores/services/estrutura.py:29-37`, `app/templates/colaboradores/empresa_form.html:58-61`.

**Cura menor:** exigir autorização específica para alterar a chave e impedir que uma atualização cadastral comum reaplique um valor desatualizado.

### B3 — A fila escreve em competência exportada fora da guarda

**CLASSE:** bloqueio pelo critério expresso desta revisão.

**Contra-exemplo:** uma batida retroativa alcança competência com TXT vigente, fora da guarda de setembro de 2026. O consumidor chama o fechamento mensal, que pode atualizar o gravado daquela competência.

- Porta retroativa: `app/api/views_core.py:546`, `656`.
- Consumidor: `app/chamados/reconciliador.py:1812-1826`.
- Guarda: `app/ponto/services/fechamento.py:39-53`, `1955-1967`.
- Escrita: `app/ponto/services/fechamento.py:1423`.
- O próprio teste exige lavra em outubro exportado: `app/ponto/tests/test_batida_recalculo_fila_igualdade.py:106-114`.

Há uma distinção importante. A escrita fora da guarda segue a L-113 já descrita na função existente. `app/ponto/services/fechamento.py:705-719`. O critério desta revisão determina bloquear competência exportada mexida.

**Cura menor:** resolver com Ronald essa divergência de alcance antes de alterar a guarda financeira existente.

## FILA

1. **Certificação do contrato.** O teste de col707 emprega cadastro sintético e relógio congelado. A medida efetiva do pico, o tempo de chegada da conta, os REDs, os mutantes e a suíte permanecem [nao verificado]. O tempo medido continua sendo condição para fechar a fatia 1. `app/ponto/tests/test_batida_recalculo_fila_igualdade.py:199-249`.
2. **Falha na gravação da tentativa excepcional.** Se a recuperação falha e sua trilha estrita também falha, a exceção pode interromper o lote antes das demais pessoas. Fila porque falta demonstrar um produtor concreto dessa segunda falha em produção, além da reprodução por injeção. `app/chamados/reconciliador.py:1767-1785`.
3. **Cobertura OFF incompleta.** O selo novo compara o escritor público com o corpo extraído da própria versão atual. Os ensaios dedup e OS6 também conseguem contornar a nova bifurcação. Falta comparação histórica e cobertura das portas menos comuns. Fila porque a lacuna de teste, isoladamente, não demonstra regressão em produção. `app/ponto/tests/test_selo_chokepoint_escrita.py:589-634`, `app/ponto/tests/test_dedup_retratada_c1.py:45-58`, `app/ponto/tests/test_os6_turno_aberto_saida.py:413`.
4. **Custo operacional.** Durante a espera, o consumidor consulta também as obrigações excepcionais a cada nova passada. O custo real dessas consultas sobre o estoque de batidas e auditoria permanece [nao verificado]. `app/chamados/reconciliador.py:1714-1728`, `app/ponto/registro_batida.py:354-394`.

## RESPOSTAS ÀS NOVE PERGUNTAS

| Pergunta | Veredito |
|---|---|
| **1. Chave desligada** | O percurso normal conserva o escritor anterior, acrescentando uma leitura da chave nas origens `app`, inclusive retroativas. Manual e regularização seguem pelo corpo comum. Foto e retratação continuam pelas respectivas portas. A exclusão de uma batida anteriormente marcada `FILA` ganha tratamento adicional mesmo após desligar. Igualdade histórica integral [nao verificado]. `app/ponto/registro_batida.py:177-187`, `295-311`, `509-518`, `559-572`, `577-588`. |
| **2. Chave ligada** | Batida e pedidos ficam juntos no percurso normal. Falha de emissão desfaz os pedidos do savepoint e tenta a conta imediata. Se ambos falharem, a batida pode permanecer gravada sem pedido e sem conta, mas a marca `FILA` permite descobrir a obrigação posteriormente, inclusive sem a testemunha excepcional. `app/ponto/registro_batida.py:181-185`, `249-255`, `314-370`. |
| **3. Mesmo número** | A fila usa `recalcular_fechamento_mes`, com os dias julgados e as competências resolvidas pelo cadastro vigente. A janela e as batidas apuráveis continuam na autoridade existente. Segunda função de cálculo mensal no diff fornecido: nenhuma identificada. Igualdade numérica executada [nao verificado]. `app/chamados/reconciliador.py:1812-1826`, `app/ponto/services/fechamento.py:654`, `750-765`, `877-886`. |
| **4. Concorrência** | Batida e consumidor financeiro seguem Empresa → Colaborador → pedido. A baixa financeira acompanha a transação da lavra. Regeneração da célula não elimina o evento, cujo identificador é inteiro. O consumidor continua após desligamento, e cinco falhas tornam o pedido alarmável. Há o defeito de cobertura ordinária de B1. Ordem universal e intercalações efetivas [nao verificado]. `app/ponto/services/fechamento.py:2475-2498`, `app/chamados/reconciliador.py:1804-1828`, `app/escala/models.py:2141-2151`. |
| **5. Guardada ou exportada** | A guarda vigente impede a lavra financeira de setembro de 2026 quando há exportação. Competências exportadas fora da guarda podem receber escrita, conforme B3. `app/ponto/services/fechamento.py:39-53`, `1124-1149`, `app/ponto/tests/test_batida_recalculo_fila_igualdade.py:106-114`. |
| **6. Fila atrasada** | Vigia e Saúde usam `contas_paradas`, com limite de idade superior a 600 segundos ou cinco tentativas. O vigia imprime IDs e a tela autorizada acrescenta nomes. Falha financeira ordinária fica localizada na pessoa, com a ressalva da F2. `app/chamados/reconciliador.py:1599-1632`, `1767-1789`, `app/chamados/management/commands/reconciliar_chamados.py:116-150`, `app/core/views_config.py:595-615`. |
| **7. Empresas e clientes** | A chave é filtrada por empresa e possui unicidade por empresa/chave. Em SaaS, `core` pertence aos aplicativos do tenant. Vazamento entre empresas não identificado nesses caminhos. Ensaio real de dois clientes [nao verificado]. `app/ponto/registro_batida.py:171-174`, `app/core/models.py:251-271`, `app/config/settings/saas.py:34-51`. |
| **8. Proibido** | Motor, migration, segunda função mensal, código do app e retenção do TXT por conta pendente não aparecem como alterações no diff fornecido. Os pontos de ativação e competência exportada estão em B2 e B3. A integridade completa do diff histórico [nao verificado]. |
| **9. Testes e código sem uso** | Outbox fortalece a prova da ordem de travas. Ponta pequena conserva a asserção da decisão de HE, mas não cobre B1. OS6 adapta o relógio e reserva eventos posteriores. Juiz único força OFF na fixture. Chokepoint tem a limitação de F3. Código de produto órfão não identificado nas funções examinadas. `app/ponto/tests/test_o_outbox_celula.py:498-525`, `app/ponto/tests/test_ponta_pequena_prazo_evento.py:159-192`, `app/ponto/tests/test_os6_turno_aberto_saida.py:628-632`, `app/ponto/tests/test_juiz_unico_eventos.py:838-843`, `app/ponto/tests/test_selo_chokepoint_escrita.py:589-634`. |

**Limite da verificação:** a cópia não contém metadados Git acessíveis. A identidade do commit e a comparação independente com a main ficam [nao verificado]. A análise foi estática, sem execução da suíte, gravação de arquivos ou acesso à produção. [nao verificado]

## 28/12 06:41 · sessao cea1023ec0f1 · CENTRAL-DE-ACAO-LISTA-F5 · leitura · origem=Code

RESUMO: CONTINUA | item 5: fica | item 3: fica | dois pousos fecham a recarga: nao | produto 264 teste 492 | perguntas de lei: 0 | onde: CLAUDE.md:167-173 [nao verificado]

**DECIDIDO PELA LEI PRINCIPIO e LEI-AKITA 13 — CONTINUA | contestável.** Estimativas de linhas [nao verificado]. Os dois pousos são viáveis como desenho, mas o primeiro precisa de correções adicionais para fechar o bloqueio.

### Ponto 1 — Regularizar batidas

**Não há outra razão para retirar o item (5).** A sonda registra dois lotes em 90 dias. O corte manda incluir o link havendo uso. A implementação já conserva a guarda da porta original. `logs/CENTRAL-DE-ACAO-LISTA-F5/comparacao/r.md:194-195` (dado fornecido), `app/docs/CORTES.md:2936`, `app/chamados/services/resolver_caso.py:356-360`, `app/chamados/views_regularizacao.py:21-37`.

### Ponto 2a — Corrida existente

**Sim.** Individual/individual, massa/massa ou individual/massa podem enviar duas cobranças se ambas lerem a ausência da nota antes do primeiro envio. `x_4_views_cobrar_no_ar.txt:43-65,128-154`.

Na convivência antigo/novo, permanece a mesma possibilidade de duplicação. A duração da janela pode aumentar, pois a nota nova somente fica visível após a transação do desfecho. `app/chamados/views_cobrar.py:117-135`.

### Ponto 2b — Conferência adversarial do primeiro pouso [nao verificado]

- **Reserva nova ignorada pelo antigo.** Confirmado. O antigo consulta exclusivamente notas. `x_4_views_cobrar_no_ar.txt:43-65,128-154`.
- **Nota antiga reconhecida pelo novo.** Confirmado. Uma nota legada do dia prevalece inclusive sobre uma reserva incerta. `app/chamados/views_cobrar.py:35-53`.
- **Regressão concreta 1.** Falha na inicialização do FCM, antes de `messaging.send`, pode deixar a pessoa reservada pelo dia inteiro. Hoje a falha permite nova tentativa. Distinguir não envio comprovado de resultado genuinamente incerto. `app/chamados/fcm_utils.py:59-98`, `app/chamados/views_cobrar.py:109-115`.
- **Regressão concreta 2.** Falha exclusiva na gravação do desfecho desfaz também a nota de um push bem-sucedido. O worker antigo poderá cobrar novamente. Preservar a evidência compatível com o antigo mesmo quando falhar a auditoria. `app/chamados/views_cobrar.py:117-135`, `app/chamados/tests/test_resolver_cobrar_massa.py:314-321`.
- **Regressão concreta 3.** Envio atravessando a meia-noite. A nota gravada no novo dia é desconsiderada porque pertence à reserva anterior. O próprio C9 exige dois envios nesse cenário. No ar, o segundo clique encontraria a nota do novo dia. Retirar esse caso da fila e curá-lo no primeiro pouso. `app/chamados/views_cobrar.py:35-53`, `app/chamados/tests/test_resolver_cobrar_massa.py:378-392`, `x_4_views_cobrar_no_ar.txt:43-65`.
- **Trilha falsa.** B6 soma um incerto mesmo quando falha a reserva antes do push. Cura obrigatória no primeiro pouso. `app/chamados/views_cobrar.py:107-109,214-219`.
- **Botão incompatível durante a recarga.** A Central nova exige envelope que o servidor antigo não devolve. A confirmação precisa aceitar ambos os formatos durante o primeiro pouso, mantendo os filtros. `app/templates/chamados/painel_gestao.html:65-78`, `x_4_views_cobrar_no_ar.txt:117-127`.

**Conclusão B5.** Os dois pousos resolvem a incompatibilidade do antecessor no segundo. A afirmação de que o primeiro jamais piora o ar é falsa no código atual. As correções acima e o RED cruzado são condições do primeiro pouso. `CLAUDE.md:167-173`, `app/chamados/tests/test_resolver_cobrar_massa.py:281-289`.

Exigir a confirmação positiva da troca dos workers. O deploy pode prosseguir com aviso quando não consegue listar os PIDs anteriores. `bin/deploy.sh:330-352`.

### Ponto 2c — Caso de origem

**Sim. Retirar o item (3) deixa o caso de origem e o PRONTO incompletos.** `app/docs/CORTES.md:2930,2934,2942`.

A LEI-AKITA 13 conserva o caso de origem como portão até o pouso. A ENTRADA-DE-OBRA (5) permite reduzir dentro do teto, sujeita ao PRINCIPIO, que bloqueia entrega obrigatória incompleta. Portanto, essa redução não fecha a obra. `CLAUDE.md:46-49,167-171,278-282`. [nao verificado]

### Ponto 2d — Divisão dos construtores e dos pousos

**O primeiro pouso pode ser isolado por hunks.** A cobrança e a validação compartilham `views_cobrar.py` e o adaptador de trilha em `validacao.py`. Um único construtor deve ser dono desses arquivos e preparar dois commits. `app/chamados/views_cobrar.py:209-219,480-505`, `app/chamados/services/validacao.py:1257-1265`.

Numeração das 12 curas conforme os achados de x_2.

**Lote A — 236 produto / 430 teste [nao verificado].** Curas x_4.1–3, x_5.1–2, x_5.4, x_6.3 e x_7.1–3. [nao verificado]

Primeiro pouso, arquivos e trechos: [nao verificado]

- `app/chamados/views_cobrar.py:32-230` — reserva, cobrança individual e coletiva, B5/B6 e correções de compatibilidade.
- `app/chamados/fcm_utils.py:49-106` — distinguir não envio comprovado.
- `app/chamados/services/validacao.py:1257-1265` — adaptador de trilha parcial.
- `app/templates/chamados/painel_gestao.html:65-88` — confirmação compatível com ambos os servidores.
- `app/core/atos_de_gestao.py:350-353` — leitor da auditoria de cobrança.
- `app/chamados/tests/test_resolver_cobrar_massa.py:229-392` — provas pela Central, corrida cruzada, falhas e meia-noite.
- `app/chamados/tests/test_e5b_cobrar_massa.py:52-90` — prévia, filtros e deduplicação.
- `app/chamados/tests/test_push_fcm.py:198-225` — classificação dos desfechos.

Segundo pouso, restante do mesmo lote: [nao verificado]

- `app/chamados/views_cobrar.py:480-505` e `app/chamados/services/validacao.py:1131-1397` — x_4.1 e x_7.2.
- `app/chamados/views_resolver.py:459-551` — x_5.1–2.
- `app/chamados/views.py:1453-1463,1594-1623` — x_7.2–3.
- `app/chamados/services/fio.py:882-938,1267-1348` — x_5.4, x_6.3, x_7.1.
- `app/chamados/services/disputa_emissao.py:1150-1459,1989-2036` — x_6.3, x_7.3.
- `app/chamados/services/resolver_caso.py:339-360` — confirmação da data e conservação do item (5).
- `app/chamados/urls.py:32`, `app/chamados/services/lista_resolver_lavrada.py:297`, `app/templates/chamados/resolver.html:76-85`, `app/templates/chamados/partials/_js_resolver.html:681-715` — integração do item (3).
- `app/chamados/tests/test_resolver_cobrar_massa.py` — restante das provas da Resolver.
- `app/chamados/tests/test_resolver_validacao_lote.py:213,369`
- `app/chamados/tests/test_resolver_conversa.py:74,120,167`
- `app/chamados/tests/test_resolver_mais_portas.py:119,136,200`
- `app/tenants/test_isolamento.py:45`
- `app/chamados/tests/test_resolver_repasse_sem_reenvio.py` — teste novo proposto, derivado de M4 [nao verificado].

**Lote B — Segundo pouso — 28 produto / 62 teste [nao verificado].** Curas x_6.1–2. [nao verificado]

- `app/chamados/services/declaracao_texto.py:623-749`
- `app/chamados/tests/test_resolver_mais_fio.py:170-185`

### Portão final

Continuam as 12 curas. Os dois saldos de x_2, x_5.3 e x_7.4, seguem para a fila. A correção da meia-noite entra no primeiro pouso pelo PRINCIPIO. `CLAUDE.md:167-173`. [nao verificado]

Antes de cada pouso, suíte verde. Antes do segundo, comprovação da drenagem do primeiro; antes do encerramento, caso de origem completo no navegador. A composição exata contra o hash publicado e as provas executadas permanecem [nao verificado]. `CLAUDE.md:176-179`, `bin/deploy.sh:330-352`, `app/docs/CORTES.md:2939-2942`.

## 28/12 06:35 · sessao 2ee040cd522d · CENTRAL-DE-ACAO-LISTA-F5 · leitura · origem=Code

RESUMO: REDUZ | mesma classe: sim | bloqueiam: 12 de 14 | ja no ar hoje: 0 confirmados [nao verificado] | produto 297 teste 442 [nao verificado] | perguntas de lei: 0 | onde: CLAUDE.md:233-234 [nao verificado]

**Limite da conferência:** a cópia contém o código, mas não contém `.git` acessível. `git show 3935de20b` fica [nao verificado]. As referências à tela antiga abaixo são aos caminhos legados presentes na cópia. Dez achados têm evidência de antecedente nesses caminhos, sem confirmação do hash publicado.

### 1. Mesma classe? Sim.

- x_2 B5: «A primeira decisão pode permanecer gravada com sua trilha individual, mas falta o resultado coletivo do ato» (`app/chamados/services/validacao.py:1320-1393`, conforme laudo).
- x_4 B5: «A trilha incompleta ainda pode divergir dos fatos gravados» (`app/chamados/services/validacao.py:1309,1393`).

Também permanece a divergência entre envio efetivo e trilha coletiva da cobrança, de x_3 B6 para x_4 B6. Dispara o LAÇO por classe. `CLAUDE.md:223-228`.

### 2, 3 e 4. Achados, impacto e cura

Classificação pelo PRINCIPIO (`CLAUDE.md:167-173`): **R** = regressão, **B** = bug provado no caminho, **E** = entrega obrigatória incompleta, **D** = dúvida bloqueante, **S** = saldo. P/T são linhas estimadas de produto/teste. Reprodução é por leitura estática. Execução [nao verificado]. [nao verificado]

| Achado | Tela antiga → cópia atual e classificação | Impacto e contagem necessária | Cura na origem, RED e defeito plantado literal |
|---|---|---|---|
| x_4.1 — Trilha da validação parcial | Antiga provavelmente pior, pela falta do resultado parcial (x_2 B5). Reproduz na Central: a irmã pode ser gravada, mas `pelo_par` depende de `confirmados`. A releitura legada ocorre após commit. `app/chamados/services/validacao.py:1309,1373-1397`. **E**. | 57 lotes/60 dias, universo de exposição. Contar lotes interrompidos com par e diferença de perguntas efetivamente gravadas [nao verificado]. | `app/chamados/services/validacao.py::validar_lote_classe_a:1268`. Apurar o resultado do item e irmã dentro da transação existente e incorporar ao parcial após commit. V5 Central e Resolver (`app/chamados/tests/test_resolver_validacao_lote.py:213,369`). Plantar `if confirmados is not None` na contagem da irmã e devolver o refresh para depois do commit. **30/55**. |
| x_4.2 — Recarga | Corrida antiga documentada em x_3 B5, BASE `app/chamados/views_cobrar.py:24-63`. Reproduz **se** o antecessor desconhece a reserva. Nova reserva em `app/chamados/views_cobrar.py:107-109`, convivência em `bin/deploy.sh:302-345`. **D**. | Pessoas cobradas por dois workers durante recarga. Contar pares pessoa/dia de pushes na janela do HUP [nao verificado]. | Sem cura segura exclusivamente no produto para o antecessor incompatível. C5 cruzada (`app/chamados/tests/test_resolver_cobrar_massa.py:287`). Plantar o emissor anterior consultando notas e enviando antes de registrar a nota. Redução do item (3). |
| x_4.3 — Incerto falso | Antiga sem sumário, conforme x_3 B6. A atribuição falsa nasce nesta fatia. Reproduz: falha na reserva precede o push, porém o sumário soma um incerto. `app/chamados/views_cobrar.py:107-109,214-219`. **R/E**, item (6). | Gestores de cobrança e destinatários. Contar interrupções antes do push e divergência do sumário [nao verificado]. | `app/chamados/views_cobrar.py::cobrar_massa:153`. Na trilha conservada após redução, distinguir interrupção anterior ao envio de resultado efetivamente incerto. C6+C7 (`app/chamados/tests/test_resolver_cobrar_massa.py:323,346`). Plantar `incertos = contagens['incertos'] + 1` antes de qualquer tentativa. **20/27**. |
| x_5.1 — Envelope da conversa | Fio antigo abre diretamente pelo colaborador (`app/chamados/views.py:1010-1021`). Reutilização de envelope nasce nesta fatia. Reproduz: assinatura sem usuário/schema e sem guarda do chamado vivo. `app/chamados/views_resolver.py:523,537-551`. **R**. | Contas com acesso à Resolver, inclusive tenants com PK coincidente. Contar confirmações de outra conta/schema ou após encerramento [nao verificado]. | `app/chamados/views_resolver.py::pessoa,conversa:523,537`. Reusar vinculação usuário/schema de `:262-265` e guarda `app/chamados/services/acoes_chamado.py:47`. R3 e isolamento (`app/chamados/tests/test_resolver_conversa.py:74`, `app/tenants/test_isolamento.py:45`). Plantar `signing.dumps([colab.pk, ch.pk, caso['chave']])` e omitir guarda de terminal. **18/42**. |
| x_5.2 — Telefone | Central antiga já mostra telefone de pessoas com chamados (`app/templates/chamados/partials/_lista_chamados.html:57`). Exposição direta de pessoa sem casos pela Resolver é nova. Reproduz: acesso por PK e telefone incondicional. `app/chamados/views_resolver.py:459-460,521`. **R**. | Contas sem `ver_cadastro`, pessoas sem casos com telefone. Contar interseção desses universos e acessos [nao verificado]. | `app/chamados/views_resolver.py::pessoa:521`. Condicionar telefone à guarda existente `tem_acao(..., 'ver_cadastro')` (`app/colaboradores/views.py:569-577`). R5 (`app/chamados/tests/test_resolver_conversa.py:120`). Plantar `'telefone': colab.telefone` incondicional. **3/16**. |
| x_5.3 — Leitura sem exibição | Sequência reproduz, mas o fio antigo carimba toda a pessoa antes de renderizar e traz a decisão expressa «abrir o modal = DP viu». `app/chamados/views.py:1018-1021`. Nova porta carimba somente mensagens materializadas do chamado. `app/chamados/services/resolver_caso.py:305-310`. **S**. | Contar aberturas com resposta perdida após commit [nao verificado]. | Saldo. O corte conserva a semântica da porta existente. Exigir confirmação posterior do navegador ampliaria o contrato. **0/0**. `app/docs/CORTES.md:2085,2935`. |
| x_5.4 — Estado falso na trilha | Antiga sem essa trilha administrativa (`app/docs/CORTES.md:2067`). Reproduz: leitura antes da transação, estado legado somente relido na recusa. `app/chamados/services/fio.py:1267-1281,1316-1348`. **R/E**, item (6). | Gestores respondendo enquanto outro encerra. Contar respostas concorrentes com transição de estado [nao verificado]. | `app/chamados/services/fio.py::processar_post_fio:1267`. Usar ordem de trava existente e reler o estado sob ela antes da nota e da auditoria, preservando respostas permitidas no fio legado. R7 (`app/chamados/tests/test_resolver_conversa.py:167`). Plantar leitura única anterior ao atomic e refresh somente em erro. **12/28**. |
| x_6.1 — Hora diferente | Mesmo escritor na antiga (`app/templates/chamados/partials/modal_fio.html:140-149`). Reproduz: declaração 08:03, correção 08:12, escolha da primeira nota, reaproveitamento da segunda resposta. `app/chamados/services/declaracao_texto.py:446-455,732-749`. **B**. | Administradores aplicando horário já declarado. Contar escolhas em que nota e resposta vigente divergem, pessoas/dias/minutos por competência [nao verificado]. | `app/chamados/services/declaracao_texto.py::aplicar_declaracao:670`. Sob trava, recusar divergência entre proposta e resposta reaproveitada. M16 (`app/chamados/tests/test_resolver_mais_fio.py:170`). Plantar `aceita = perg.resposta_colab or ''` sem comparar `p['hora']`. **16/30**. |
| x_6.2 — Hora no dia errado | Mesmo leitor na antiga (`app/templates/chamados/partials/modal_fio.html:140-149`). Reproduz condicionalmente: nota de retorno distribuída aos vivos, parser descarta a data e encontra marco faltante de outro dia. `app/ponto/services/regularizacao.py:127-140`, `app/chamados/services/declaracao_texto.py:633-664`. **B**. | Pessoas com múltiplos turnos abertos. Contar notas de retorno replicadas a dias distintos e propostas indevidas, com minutos por competência [nao verificado]. | `app/chamados/services/declaracao_texto.py::propostas_do_chamado:623`. Excluir do conjunto de declarações aplicáveis o relato de retorno já regularizado, identificado pela frase efetivamente produzida na origem. M16 pela porta de retorno. Plantar inclusão de `Colaborador retornou e regularizou.` entre as notas candidatas. **12/32**. |
| x_6.3 — Perguntar repetido | Antiga chama o mesmo repasse (`app/chamados/services/fio.py:1059`). Reproduz: marco da ata passa antes da guarda de pergunta existente, dedup conserva a pergunta e `notificar_repasse` pode continuar verdadeiro. `app/chamados/services/disputa_emissao.py:859-862,930-935,1245,1459`. **B/E**, oferta deve corresponder à porta. | 8 atos/60 dias. Contar repasses sem nenhuma pergunta nova com push, e pessoas atingidas [nao verificado]. | `app/chamados/services/fio.py::orfaos_para_perguntar:882` e `app/chamados/services/disputa_emissao.py::criar_disputa_a_partir_de_chamados_orfaos:1150`. Reusar identidade viva de `_ja_perguntou:1566` e marcos de `_complementar_marcos_faltantes:956`, preservando complementação de irmã faltante. M4 (`app/chamados/tests/test_resolver_mais_fio.py:69`). Plantar oferta de marco já perguntado e notificação sem pergunta criada. **40/50**. |
| x_7.1 — Reenviar confirmação velha | Antiga confirma PK e quantidade (`app/templates/chamados/partials/modal_fio.html:413-419`). Reproduz: mesma pergunta muda de 08:00 para 09:00 sem alterar assinatura. `app/chamados/services/fio.py:921`, `app/chamados/views.py:1591-1605`. **B**. | 24 reenvios/60 dias. Contar respostas alteradas entre oferta e reabertura, pessoas/dias/minutos [nao verificado]. | `app/chamados/services/fio.py::previa_perguntas:921`. Incorporar identidade vigente de `identidade_confirmada` (`app/chamados/services/validacao.py:1212-1217`). M9 (`app/chamados/tests/test_resolver_mais_portas.py:119`). Plantar assinatura somente por `(p.pk, p.data_evento)`. **7/24**. |
| x_7.2 — Conferir outro atendimento | Antiga permite POST pela PK isolada (`app/templates/chamados/partials/modal_fio.html:178-182`). Reproduz na nova: chamado anunciado ignorado, outra PK carimbada. `app/chamados/views.py:1455-1463`, `app/chamados/services/validacao.py:1168-1189`. **B/R**. | 2 conferências/60 dias. Contar divergências conferidas fora do atendimento apresentado, pessoas/dias/minutos [nao verificado]. | `app/chamados/services/validacao.py::conferir_data_do_fato:1131`. Na origem Resolver, conferir envelope usuário/schema/chamado/pergunta/dias e pertinência por `perguntas_para_conferir_data` sob a trava que já existe (`app/chamados/services/fio.py:924-938`). M13 (`app/chamados/tests/test_resolver_mais_portas.py:136`). Plantar omissão da âncora confirmada. **18/25**. |
| x_7.3 — Quantidade falsa | Mesmo descompasso na antiga: retorno usa vivas, escritor conta todas as mudas. Reproduz com duas perguntas e encerramento seletivo de uma. `app/chamados/views.py:1607-1623`, `app/chamados/services/disputa_emissao.py:2012-2036`. **B/E**. | Parte dos 24 reenvios/60 dias. Contar recobranças com `não respondidas − não respondidas vivas > 0` [nao verificado]. | `app/chamados/services/disputa_emissao.py::recobrar_questionario:1989`. Consumir o mesmo leitor `pendentes_do_questionario` (`app/chamados/services/fio.py:913-918`) e seu resultado. M19+M7 (`app/chamados/tests/test_resolver_mais_portas.py:55,200`). Plantar `.filter(q_nao_respondida(), disputa=disputa).count()`. **8/23**. |
| x_7.4 — Número interno na recusa | Reproduz, mas a antiga já apresenta explicitamente os números e a mesma recusa. `app/templates/chamados/disputa_admin.html:10-22`, `app/chamados/models.py:2223-2228`, `app/chamados/views_disputa_admin.py:69`. **S**. | Contar recusas por seleção vazia/alheia [nao verificado]. Sem efeito na gravação pela guarda existente. | Saldo de apresentação. O corte manda conservar a porta e mudar seu retorno (`app/docs/CORTES.md:2935`). Obrigação específica de esconder esses números [nao verificado]. **0/0**. |

**Origens comuns:** x_6.1 e x_6.2 pertencem ao leitor/escritor da declaração em texto. x_7.1 e x_7.3 pertencem ao questionário, mas exigem correções distintas, respectivamente identidade e universo. x_4.1 e x_5.4 exigem retrato fiel do ato na transação de origem. `app/chamados/services/declaracao_texto.py:623-749`, `app/chamados/services/fio.py:913-921,1278-1281`, `app/chamados/services/validacao.py:1373-1397`.

A sonda mede **uso das funções**, sem medir incidência dos defeitos. Os 0 colaboradores e 0 minutos do corte são impacto declarado do pouso. O impacto dos achados por competência segue [nao verificado]. Aplicar o limiar de dez pessoas sem a contagem seria contrariar `CLAUDE.md:250-270` e `app/docs/CORTES.md:2928-2929`.

### 5. Fronteiras proibidas

- x_6.1, x_6.2 e x_6.3 encostam nas ofertas antigas do fio. A alternativa restrita à Resolver é reutilizar as guardas no caminho `estado_primeiro`, preservando a possibilidade legítima de complementar perguntas. `app/chamados/services/fio.py:1042-1059,1086-1103`.
- x_7.1 e x_7.2 corrigem a confirmação da Resolver. x_7.3 corrige a contagem no escritor compartilhado. Nenhum exige editar os botões antigos. `app/chamados/views.py:1597-1615`, `app/chamados/services/disputa_emissao.py:2012-2036`.
- As demais curas são de autorização, identidade, transação e auditoria. Nenhuma exige ponto novo, cálculo em `ponto/` ou `folha/`, migration ou novo critério de validação. `app/docs/CORTES.md:2941`.

### 6. Convivência durante a recarga

O HUP permite terminar requisições antigas enquanto workers novos recebem outras. A espera pelos PIDs ocorre **depois** do sinal. `bin/deploy.sh:302-305,330-352`.

O worker novo pode adquirir a reserva, mas o antigo não a consulta se usa o escritor descrito em x_3 B5. A trava nova não consegue retroativamente proteger o envio antigo (`app/chamados/views_cobrar.py:76-109`).

Nem o restart manual garante o resultado de um push interrompido antes de sua nota. O código da versão antecessora efetiva [nao verificado]. A lei exige cobrança única como PRONTO e determina que dúvida bloqueia. Portanto, não há fundamento para converter este achado em simples aviso de pouso. `app/docs/CORTES.md:2934,2942`, `CLAUDE.md:167-171`.

### 7. Decisão do LAÇO — REDUZ

**DECIDIDO PELA LEI CLAUDE.md:233-234, 279-282: reduzir | contestável.**

A volta 2 comporta as curas locais estimadas em **184 linhas de produto e 352 de teste**. A retirada integrada dos itens abaixo acrescenta aproximadamente **113/90**, total **297/442** [nao verificado]. O teto do corte é de voltas (`app/docs/CORTES.md:2939`).

Saem inteiros:

- **(3) Cobrar todos na Resolver**, incluindo a mudança de protocolo de cobrança única entre versões. Ficam as cobranças pelas portas antigas, com a trilha do item (6). `app/docs/CORTES.md:2934,2937`.
- **(5) Regularizar batidas.** A contagem obrigatória dos lotes em 90 dias não veio no dado fornecido. Contar `RegularizacaoExterna.criada_em` nos últimos 90 dias [nao verificado]. O link fica na Central, com a ausência da medida registrada. `app/chamados/models.py:5490-5514`, `app/docs/CORTES.md:2936`.

| Arquivo | Redução e conteúdo conservado |
|---|---|
| `app/chamados/views_resolver.py:331-350,443-445` | Retirar recorte e envelope exclusivos da massa. Conservar validação, gaveta e conversa. |
| `app/chamados/urls.py:32` | Retirar rota exclusiva da massa. |
| `app/templates/chamados/resolver.html:76-85` | Retirar formulário inteiro de Cobrar todos. |
| `app/templates/chamados/partials/_js_resolver.html:681-715` | Retirar os ramos da massa, conservar prévia da validação. |
| `app/chamados/views_cobrar.py:32-230` | Recompor protocolo legado da cobrança, conservar auditoria fiel do item (6) e validação coletiva. Diff exato contra antecessor [nao verificado]. |
| `app/templates/chamados/painel_gestao.html:65-78` | Recompor confirmação legada compatível com sua porta. |
| `app/chamados/services/lista_resolver_lavrada.py:297` | Retirar reconhecimento da rota removida. |
| `app/chamados/services/resolver_caso.py:356-360` | Retirar oferta de Regularizar batidas. Conservar os sete atos de Mais. |
| `app/chamados/tests/test_resolver_cobrar_massa.py` e `app/tenants/test_isolamento.py:45` | Retirar provas exclusivas do protocolo retirado e conservar provas pertinentes à trilha e ao isolamento. |

Ficam **(2), (4), (6) e (7)**, sujeitos às curas da tabela. A comparação terá linhas explícitas para as duas ações retiradas, indicando suas portas na Central e o motivo do adiamento. `app/docs/CORTES.md:2933-2939`.

Passagem efetiva do restante, equivalência da Central, navegador, mutantes e suíte inteira [nao verificado]. Bloqueio após esta última volta encerra a obra, conforme o teto informado. [nao verificado]

### 8. Lotes da volta 2

Arquivos abaixo constituem a lista estimada pelo código da cópia. A exatidão do conjunto diante do diff do antecessor permanece [nao verificado].

**Lote 1 — Redução, confirmações e trilhas. 269 produto / 380 teste.** [nao verificado]

- `app/chamados/views_cobrar.py`
- `app/chamados/views_resolver.py`
- `app/chamados/views.py`
- `app/chamados/urls.py`
- `app/chamados/services/validacao.py`
- `app/chamados/services/fio.py`
- `app/chamados/services/acoes_disputa.py`
- `app/chamados/services/disputa_emissao.py`
- `app/chamados/services/resolver_caso.py`
- `app/chamados/services/lista_resolver_lavrada.py`
- `app/templates/chamados/resolver.html`
- `app/templates/chamados/painel_gestao.html`
- `app/templates/chamados/partials/_js_resolver.html`
- `app/chamados/tests/test_resolver_validacao_lote.py`
- `app/chamados/tests/test_resolver_cobrar_massa.py`
- `app/chamados/tests/test_e5b_cobrar_massa.py`
- `app/chamados/tests/test_resolver_conversa.py`
- `app/chamados/tests/test_resolver_mais_portas.py`
- `app/chamados/tests/test_resolver_repasse_sem_reenvio.py` — novo teste derivado de M4.
- `app/tenants/test_isolamento.py`

**Lote 2 — Identidade da declaração de horário. 28 produto / 62 teste.** [nao verificado]

- `app/chamados/services/declaracao_texto.py`
- `app/chamados/tests/test_resolver_mais_fio.py`

RED antes de cada cura, verificador único da volta integrada, suíte inteira e leitura final. `app/docs/CORTES.md:2939,2942`.

## 28/12 06:28 · sessao 2a7a49491311 · FOLHA-GESTAO-ETAPA-3 · construtor · origem=Code

RESUMO: verde | produto 0, teste 238 de 240 | proximo: Code executar RED-CERTO e mutantes | onde: app/folha/tests/test_smoke_gestao_atos.py:127

Entregue [test_smoke_gestao_atos.py](folha/tests/test_smoke_gestao_atos.py), sem commit.

**D-1.** Escolhi `TestCase` com fila HTTP atendida na thread principal, para conservar a conexão do banco e executar os pedidos pelo Client autenticado. (`app/folha/tests/test_smoke_gestao_atos.py:148-224`)

### RED e mutantes propostos

| RED | Trecho literal a retirar | Falha esperada |
|---|---|---|
| 7.1 | `history.replaceState(history.state, '', '{{ canonica\|escapejs }}');` — `app/templates/folha/gestao.html:45` | Situação incorreta no endereço após o ato. |
| 7.2 | `botao.disabled = true;` — `app/templates/folha/gestao.html:136` | Segundo envio destravado. |
| 7.3 | `if(msg) showToast(msg, tipo);` — `app/templates/core/_dialogo.html:52` | Recusa ausente da tela. |
| 7.4 | `overflow-wrap:anywhere;` — `app/templates/folha/_gestao_pessoa.html:18` | Evidência cortada na pessoa aberta. |

**Conferência:** sintaxe Python validada. Chromium, execução dos REDs, mutantes e comportamento efetivo do produto [nao verificado].

LEI-AKITA: origem=app/templates/folha/gestao.html, testemunha=fechamento gravado e tela devolvida, RED=7.1 a 7.4, quem-mais-le=n/a, juizes novos=0, padrao=n/a (medida).

## 28/12 06:25 · sessao d01f871243be · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: bloqueia 4 | fila 2 | commit b6d7926c52ccf3c32fb01cf06ebad42172f60f66 | proximo: volta 2 do segundo pouso | onde: app/chamados/services/fio.py:921

### Bloqueios

**B1 — Reenviar apaga resposta posterior à confirmação.**

- A prévia identifica perguntas somente por PK e dia. Uma resposta nova na mesma pergunta conserva a assinatura e a contagem. `app/chamados/services/fio.py:921`, `app/chamados/views.py:1591-1605`.
- Reprodução pela porta de produção. Colaborador responde 08:00, gestor abre Mais, colaborador corrige para 09:00 pela porta `responder_pergunta_disputa`, gestor confirma a oferta antiga. A resposta de 09:00 volta a pendente. `app/chamados/views.py:1376-1433`, `app/chamados/services/disputa_emissao.py:1700-1738`.
- RED derivado de M9 deve exigir recusa, preservação de 09:00 e ausência de push. O M9 atual muda dia e quantidade, deixando esse caso descoberto. `app/chamados/tests/test_resolver_mais_portas.py:119`.

**B2 — Conferir data aceita pergunta de outro atendimento.**

- A oferta identifica o chamado, mas a porta ignora `chamado_id` e entrega somente a PK da pergunta ao escritor. `app/chamados/services/resolver_caso.py:338-345`, `app/chamados/views.py:1455-1463`.
- Reprodução. Abrir uma divergência da pessoa A e postar o formulário na URL de uma pergunta divergente da pessoa B, conservando o chamado anunciado de A. O escritor carimba B e registra a justificativa. `app/chamados/services/validacao.py:1159-1189`.
- RED derivado de M13 deve exigir recusa e ausência de carimbo nas duas perguntas. `app/chamados/tests/test_resolver_mais_portas.py:136`.

**B3 — Recobrança anuncia um universo e registra outro.**

- A oferta conta somente perguntas mudas vivas. O escritor da recobrança conta todas as não respondidas, inclusive encerradas. `app/chamados/services/fio.py:913-918`, `app/chamados/services/disputa_emissao.py:2012-2036`.
- Reprodução. Duas mudas, encerrar somente uma pelo Mais e reenviar o questionário. A prévia e o retorno dizem uma pergunta, enquanto a ocorrência e a auditoria registram duas. `app/chamados/models.py:2360-2394`, `app/chamados/views.py:1608-1615`.
- RED composto de M19 e M7 deve exigir igualdade entre quantidade anunciada, retorno e trilha. `app/chamados/tests/test_resolver_mais_portas.py:55,200`.

**B4 — A tela nova expõe números de registro nas recusas.**

- O formulário permite enviar seleção vazia. A porta devolve a frase com número interno da disputa, literalmente reapresentada pela Resolver. `app/templates/chamados/partials/_resolver_pessoa.html:201-210`, `app/chamados/models.py:2223-2228`, `app/chamados/views_disputa_admin.py:69`.
- RED derivado de M20 deve conferir também a frase recebida na gaveta. O teste atual confere somente o tipo `erro`. `app/chamados/tests/test_resolver_mais_portas.py:217-226`.

### Fila

1. **ESMERIL — Guarda TI duplicada pela volta 1.** Oferta e porta de encerramento possuem predicados equivalentes, escritos separadamente. Divergência funcional [nao verificado]. `app/chamados/services/acoes_disputa.py:272`, `app/chamados/views_disputa_admin.py:36`.
2. **ESMERIL — Aviso em acervo com donos divergentes.** A volta 1 retirou o aviso explícito ao dono da disputa. A criação normal exige igualdade dos donos. O código contempla legado divergente, mas ocorrência real e produtor pelas portas pertinentes [nao verificado]. `app/chamados/models.py:4123-4129,4408-4413`, `app/chamados/services/disputa_emissao.py:1052-1061`.

### Demais conferências

- **1. Reenviar.** A eleição, contagem e guarda de desligamento são relidas sob trava. Mudança de disputa, quantidade ou dia recusa antes da reabertura. B1 e B3 permanecem. `app/chamados/services/acoes_disputa.py:120-131`, `app/chamados/views.py:1587-1615`.
- **2. Conferir data.** Conserva permissão, justificativa, carimbo único e auditoria dos dois dias. A identidade anunciada falha em B2. `app/chamados/services/validacao.py:1159-1189`.
- **3. Encerrar.** O `atomic` externo mantém a conferência e o encerramento juntos. Recusa de negócio propaga até fora dele. Seleção vazia, alheia e resposta superveniente têm guardas. A devolutiva discrimina as efetivamente carimbadas e recusadas. `app/chamados/services/acoes_disputa.py:277-312`, `app/chamados/models.py:2222-2228,2285-2295,2382-2394`.
- **4. Reabertura TI.** A fechada mais recente, com desempate por PK, usa o mesmo seletor. Eleição, instante, limite e desligamento são conferidos sob trava na Resolver. O cartão antigo conserva a seleção anterior. `app/chamados/services/fio.py:196-229,649-663`, `app/chamados/services/acoes_disputa.py:337-357`, `app/chamados/models.py:2636-2668,2710-2715`.
- **5. Regularizar batidas.** Oferta e tela usam `_gate`. A abertura consulta os lotes e renderiza, sem criar lote. `app/chamados/services/resolver_caso.py:356-360`, `app/chamados/views_regularizacao.py:19-37`.
- **6. Permissões.** As três portas compartilhadas conferem a origem antes do ato. A reabertura TI pela Resolver passa por `_exige_acesso`. `app/chamados/views.py:56-71,1455,1547`, `app/chamados/views_disputa_admin.py:51`, `app/chamados/views_resolver.py:578-580`.
- **7. Avisos.** Há um aviso por pergunta escrita, dentro da transação do escritor. Duas perguntas da mesma pessoa produzem dois avisos distintos. A reconciliação reúne os donos em conjunto. Fora da origem Resolver, o lote conserva a escrita anterior. `app/chamados/models.py:4122-4132`, `app/chamados/services/disputa_emissao.py:1848-1894`, `app/chamados/services/resolver_lavrado.py:34-50`.
- **8. Tela antiga.** As devolutivas legadas de reenviar, reabrir TI e encerrar permanecem nas respectivas ramificações. Equivalência integral de renderização [nao verificado]. `app/chamados/views.py:1555-1564,1614-1649`, `app/chamados/services/acoes_disputa.py:295-312,398`.
- **9. Tela nova.** O JS trava novos cliques durante o envio e exige confirmação de reenvio incerto. Os envelopes com origem Resolver atendem HTMX e redirecionamento. Celular no navegador [nao verificado]. `app/templates/chamados/partials/_js_resolver.html:589-674`, `app/core/respostas.py:175-191`.
- **10. Custo.** No caminho com TI, disputa própria aberta e corrigíveis, há oito consultas adicionais de carregamento quando existem candidatas à conferência. Três das corrigíveis, duas das divergências, duas das mudas e uma nova eleição. Somam-se guardas e juízes avulsos por pergunta. O pedido 7 troca o `exists` por chamado por um prefetch único, com predicado equivalente na mesma fotografia. Total medido [nao verificado]. `app/chamados/services/resolver_caso.py:321-382`, `app/chamados/juizes.py:1725,1986`, `app/chamados/services/fio.py:884-894,902-938`, `app/chamados/services/disputa_emissao.py:860-862`.

### Testes e alcance da leitura [nao verificado]

- M21 passou a escolher a irmã ainda muda. Assim distingue a recusa por mudança da prévia da recusa antiga por resposta sem veredito. `app/chamados/tests/test_resolver_mais_portas.py:238-249`.
- M26 verifica multiplicidade com uma pergunta por dono, por chamada direta ao escritor. Equivalência de um lote misto por porta de produção [nao verificado]. `app/chamados/tests/test_resolver_mais_portas.py:305-325`.
- Os ajustes vizinhos examinados acompanham os adaptadores introduzidos. O selo AST permite as novas delegações sem retirar a exigência de chamar `admin_encerra` e capturar somente `RecusaDaPorta`. `app/chamados/tests/test_c7_tela_admin_encerra.py:786-810`, `app/chamados/tests/test_saida_noturna_c45_sem_banco.py:349-381`, `app/folha/tests/test_os6_botao_do_dia_c2.py:183`.
- Motivo efetivo das quedas na BASE, mutantes e identidade Git da cópia [nao verificado]. A leitura foi feita sobre os arquivos disponibilizados, sem executar suíte. [nao verificado]

Os quatro bloqueios têm sequência por porta de produção e correspondem a defeitos no caminho da fatia ou requisito obrigatório de entrega. `CLAUDE.md:167-173`, `app/docs/CORTES.md:2935-2938`.

## 28/12 06:25 · sessao 9e31d5147636 · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: bloqueia 3 | fila 0 | commit b6d7926c52ccf3c32fb01cf06ebad42172f60f66 | proximo: volta 2 do segundo pouso | onde: app/chamados/services/declaracao_texto.py:744

### Bloqueios

**B1. A hora aplicada pode ser diferente da confirmada.** O colaborador declara 08:03 pelo formulário de horário e depois corrige para 08:12. Ambas as declarações ficam na conversa. O admin confirma 08:03 na Resolver, mas a porta reaproveita a resposta vigente de 08:12 e valida essa hora. `app/chamados/views.py:1228-1243`, `app/chamados/services/declaracao_texto.py:446-455,732-749`.

RED derivado de M16, pelas duas portas reais: confirmar a primeira declaração e exigir 08:03 gravada ou recusa integral. O teste atual começa com duas notas sem resposta previamente declarada. `app/chamados/tests/test_resolver_mais_fio.py:166-184`.

**B2. A hora da conversa pode ser atribuída ao dia errado.** Com dois turnos abertos, o colaborador regulariza o mais recente pela porta de retorno. Essa porta copia a nota com data e hora da saída para todos os chamados vivos dos módulos selecionados. Ao abrir o chamado do turno anterior, a proposta extrai somente a hora e a associa ao dia desse outro atendimento. `app/ponto/views.py:3417-3455`, `app/ponto/services/regularizacao.py:127-140`, `app/chamados/services/declaracao_texto.py:29-39,633-664`.

RED derivado de M16: regularizar o turno mais recente e exigir ausência de oferta daquela declaração no turno anterior. A batida indevida é bloqueio pelo PRINCIPIO. `CLAUDE.md:166-171`.

**B3. Perguntar permite repetir o encaminhamento já executado.** Emitir a pergunta de um furo passado com marco nomeado na ata. Sem resposta do colaborador, abrir novamente o Mais. O chamado continua elegível, a pergunta existente é deduplicada e o repasse pode retornar sucesso e enviar outro push. A confirmação também desconsidera a existência da pergunta. `app/chamados/services/fio.py:882-899`, `app/chamados/services/disputa_emissao.py:859-860,930-935,1245,1335-1344,1458-1461`.

RED derivado de M4: confirmar o repasse, repetir o mesmo POST e exigir recusa sem novo push. Conferir novamente a oferta após o primeiro sucesso. `app/chamados/tests/test_resolver_mais_fio.py:69-83`.

### Demais conferências

- **Perguntar:** desligamento conferido novamente sob trava. O dia reservado à lista do admin passa pelo mesmo leitor na oferta e no repasse. O filtro em lote do pedido 7 equivale ao `exists()` anterior sobre a mesma fotografia. `app/chamados/services/fio.py:882-893,1042-1054`, `app/chamados/services/disputa_emissao.py:861-863,1171-1186`.
- **Regularizar:** oferta e ato compartilham as prontas. A confirmação contém a identidade da disputa eleita, respostas, dias, universo da trava e destinos do fecho direto. O POST recusa disputa de outra pessoa. `app/chamados/services/fio.py:941-952,1203-1227`, `app/chamados/services/materializacao.py:2450-2458,2534-2565`.
- **Alcance residual da regularização:** a cascata contribui com dias, enquanto as identidades confirmadas são as das prontas e seu fecho direto. Equivalência integral dos demais atendimentos alcançados e ausência de ciclos entre portas concorrentes [nao verificado]. `app/chamados/services/materializacao.py:2402-2440,2461-2501`, `app/chamados/services/fio.py:941-952`.
- **Autor da hora:** confere chamado, identidade da mensagem e `autor_tipo='colaborador'`. A igualdade entre `autor_user` e o usuário do colaborador [nao verificado]. `app/chamados/services/fio.py:955-963,1086-1102`.
- **Tela antiga:** os três despachos conservam as chamadas e as frases antigas no caminho sem `estado_primeiro`. Equivalência integral dos demais controles [nao verificado]. `app/chamados/services/fio.py:1055-1059,1097-1103,1246-1259`.
- **Recusa:** a transação externa cobre trava e ato, com rollback para `erro`. A regularização parcial conserva sua devolutiva de `aviso`. Os pushes existentes são síncronos e anteriores ao commit externo. `app/chamados/views_resolver.py:589-609`, `app/chamados/services/fio.py:1243-1259`, `app/chamados/services/acoes_disputa.py:139-163`.
- **Tabela pronta:** a rota está reconhecida e os sinais registram avisos por fato. Os testes com `alcance()` verificam conjuntos de pessoas, portanto não certificam emissão exatamente uma vez. `app/chamados/services/lista_resolver_lavrada.py:296-333`, `app/chamados/signals.py:423-468`, `app/chamados/tests/test_resolver_decide.py:58-63`.
- **Tela:** Mais pode aparecer em chamado encerrado ou de outra área para o repasse coletivo da pessoa. HE usa outro leitor. Regularização e hora passam pelo filtro de área. `app/chamados/services/resolver_caso.py:360-394,447-458`, `app/chamados/views_resolver.py:485-489`.
- **Dois cliques e resposta perdida:** o JS trava a gaveta durante o envio e sinaliza reenvio incerto para Perguntar. O bloqueio B3 permanece no servidor. `app/templates/chamados/partials/_js_resolver.html:589-673`.
- **Custo:** o lote de órfãos acrescenta duas consultas de carga, com leitura adicional por atendimento elegível no filtro do admin. A regularização cresce com perguntas, candidatas e destinos. A hora consulta mensagens e memoriza o julgamento por fato distinto. Número total de consultas e tempo [nao verificado]. `app/chamados/services/fio.py:882-893,941-963`, `app/chamados/services/disputa_emissao.py:1023-1049`, `app/chamados/services/declaracao_texto.py:640-669`.
- **REDs:** os nove testes cobrem os caminhos previstos nos anexos, com as lacunas demonstradas acima. O preparo alterado nos pedidos posteriores silencia os emissores e afirma inexistência inicial de perguntas. Execução dos REDs e mutantes [nao verificado]. `app/chamados/tests/test_resolver_mais_fio.py:46-220`.

Conferência estática. Identidade do HEAD [nao verificado], pois a cópia disponibilizada não contém metadados Git acessíveis.

## 28/12 06:25 · sessao 96395884d6ca · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: bloqueia 3 | fila 5 | commit b6d7926c52ccf3c32fb01cf06ebad42172f60f66 | proximo: volta 2 de 2 | onde: app/chamados/services/validacao.py:1309

### Os 11 bloqueios

**Pedido 2 — Validar várias**

- **B1 — Fechou a classe.** Oferta e confirmação têm assinaturas distintas. A confirmação contém somente a seleção apresentada e suas irmãs elegíveis. `app/chamados/views_resolver.py:262-325`. REDs `app/chamados/tests/test_resolver_validacao_lote.py:87,94`.
- **B2 — Fechou a mudança de data_evento.** A data integra a identidade reconferida sob trava. `app/chamados/services/validacao.py:1216,1252,1348`. RED em `app/chamados/tests/test_resolver_validacao_lote.py:103`.
- **B3 — Fechou a classe de reapontamento da âncora.** A marcação confronta o chamado apresentado com o atual. `app/chamados/views_resolver.py:276`. RED em `app/chamados/tests/test_resolver_validacao_lote.py:117`.
- **B4 — Fechou o caso e a classe de pares elegíveis.** A irmã entra na prévia e ambas são reconferidas pelo seletor existente. `app/chamados/views_resolver.py:286-293`; `app/chamados/services/validacao.py:1351-1363`. REDs em `app/chamados/tests/test_resolver_validacao_lote.py:369,396`.
- **B5 — BLOQUEIA.** Fechou o cenário de três respostas independentes. A trilha incompleta ainda pode divergir dos fatos gravados. `app/chamados/services/validacao.py:1309,1393`. REDs em `app/chamados/tests/test_resolver_validacao_lote.py:232,235`.

**Pedido 3 — Cobrar todos**

- **B1 — Fechou.** A partição antecede o corte dos IDs confirmados e considera os demais chamados vivos das pessoas selecionadas. `app/chamados/views_cobrar.py:172-180`. RED em `app/chamados/tests/test_resolver_cobrar_massa.py:154`.
- **B2 — Fechou a classe dos filtros assinados.** Central conserva seus filtros e Resolver reaplica os seus, inclusive sob trava. `app/chamados/views_cobrar.py:56-64,76-95,166-180`. RED em `app/chamados/tests/test_resolver_cobrar_massa.py:77`.
- **B3 — Fechou.** A confirmação vence na mudança do dia local, inclusive na conferência individual da massa. `app/chamados/views_cobrar.py:96-98,169`. RED em `app/chamados/tests/test_resolver_cobrar_massa.py:428-439`.
- **B4 — Fechou.** Oferta e confirmação vinculadas ao schema e usuário. `app/chamados/views_resolver.py:344-348`; `app/chamados/views_cobrar.py:169`. RED em `app/tenants/test_isolamento.py:45`.
- **B5 — BLOQUEIA por dúvida.** A convivência entre versões durante o HUP permanece possível. O fechamento depende de qual versão estará atendendo imediatamente antes do pouso. `bin/deploy.sh:302-305,330-345`. Compatibilidade do worker anterior com a reserva [nao verificado].
- **B6 — BLOQUEIA.** O cenário de falha no segundo desfecho fechou. A trilha ainda atribui um envio incerto a qualquer exceção da cobrança individual. `app/chamados/views_cobrar.py:214-219`. RED em `app/chamados/tests/test_resolver_cobrar_massa.py:323`.

### Reprodução dos três bloqueios restantes

1. **Validação parcial.** Pela Central, validar um par elegível, seguido de outro item que estoura. As duas metades podem ficar gravadas, porém `pelo_par` só é preenchido com `confirmados`. Além disso, uma falha na releitura posterior ao commit omite o próprio item já gravado. `app/chamados/services/validacao.py:694-698,1373-1397`. RED faltante: variantes de V5 Central com par e com falha na releitura pós-commit, exigindo a contagem das gravações reais. `app/chamados/tests/test_resolver_validacao_lote.py:213,369`.
2. **Recarga.** Worker anterior consulta ausência de cobrança e demora no envio. Durante a drenagem, worker novo reserva a mesma pessoa e envia. RED faltante: C5 cruzando as duas versões pelas portas individual e massa. `bin/deploy.sh:302-305,330-338`; `app/chamados/tests/test_resolver_cobrar_massa.py:287`. A versão anterior efetivamente presente no pouso [nao verificado].
3. **Cobrança parcial.** Confirmar três destinatários, gravar o primeiro e falhar na reserva do segundo. A exceção ocorre antes do push, mas a trilha acrescenta um incerto. `app/chamados/views_cobrar.py:107-109,219`. RED faltante: combinar C6 com C7, exigindo um enviado, zero incertos e uma interrupção. `app/chamados/tests/test_resolver_cobrar_massa.py:323,346`.

Os três enquadram-se no PRINCIPIO, pela entrega obrigatória da trilha fiel, pela cobrança única ou pela dúvida expressa. `CLAUDE.md:166-171`.

### Prévia, trilha e Central

- Validação da Resolver assina usuário, schema, disputa, chamado, colaborador, data, instante e identidade do texto. A lista assina também a seleção expandida do par. `app/chamados/views_resolver.py:262-293`; `app/chamados/services/validacao.py:1216`; `app/chamados/services/acoes_chamado.py:40-45`.
- Envelope de validação de ontem ainda passa se a identidade e as guardas permanecerem válidas. O recorte da validação é transportado, sem reconferência dos filtros. A Central conserva suas referências legadas. `app/chamados/views_resolver.py:307-325`; `app/chamados/views_cobrar.py:502-503`.
- Cobrança rejeita confirmação de ontem, outro usuário, outro schema ou outra tela. `app/chamados/views_cobrar.py:166-170`.
- A exceção original sobe mesmo se o registro da interrupção falhar. A trilha bem-sucedida sai uma vez por interrupção tratada, com as lacunas dos bloqueios acima. `app/chamados/services/validacao.py:1257-1265`; `app/chamados/views_cobrar.py:488-504`.
- A Central mantém o formato normal das respostas. O registro coletivo da validação ficou estrito e detalhado, conforme B5. O POST legado e o contador de chamados permanecem disponíveis. `app/chamados/views_cobrar.py:159-180,200-230,480-505`.
- Equivalência de destinatários nas três prévias exigidas é coberta por C3. Igualdade integral do JSON permanece [nao verificado]. `app/chamados/tests/test_resolver_cobrar_massa.py:172-190`.

### Encerrar e demais consumidores

- Encerrar conserva a transação, a trava inicial do colaborador, a releitura, a eleição e as frases. Sem origem Resolver, usa `nullcontext` e segue diretamente para `admin_encerra`, sem consulta adicional de conferência. `app/chamados/views_disputa_admin.py:51-97`; `app/chamados/services/acoes_disputa.py:277-311`.
- Lote legado e IA continuam usando o executor sem confirmação ou trilha parcial nova. Cobrar um continua usando a reserva comum. `app/chamados/views_cobrar.py:143,364`; `app/core/views_ia.py:186`.
- Os outros três consumidores de `descarimbar_em_lote` conservam os campos e o retorno do update. O dono único do aviso é coerente com a identidade do modelo. `app/chamados/models.py:1790,4125-4133,4408-4413`; `app/chamados/services/disputa_emissao.py:1892`; `app/chamados/services/validacao.py:488`.
- A chave `encerrada_quando` tem produtor e consumidor correspondentes. `app/chamados/services/resolver_caso.py:377`; `app/templates/chamados/partials/_resolver_pessoa.html:196`.

### Testes [nao verificado]

- V1 direto, âncora, transferência, crédito no destino, vencimento, isolamento e interrupção da cobrança têm asserções pertinentes aos respectivos defeitos. `app/chamados/tests/test_resolver_validacao_lote.py:87,117`; `app/chamados/tests/test_resolver_cobrar_massa.py:77,154,323,428`; `app/tenants/test_isolamento.py:45`.
- V2 data, V4 par e V5 Resolver, contra o produto antigo integral, podem cair antes da causa específica pela ausência do protocolo `previa_validacao`. Os mutantes individuais isolam essas causas. `app/chamados/tests/test_resolver_validacao_lote.py:66-74,103,213,369`. Motivo efetivo das quedas em r_v11 [nao verificado].
- M21 foi fortalecido. M26 exige multiplicidade, mas o conjunto de donos do código anterior já eliminava duplicatas quando ambos coincidiam. `app/chamados/tests/test_resolver_mais_portas.py:238-249,305-321`.
- O selo C7 ampliou somente os dois adaptadores autorizados. Os dublês e o cadastro de `TipoAusencia` ajustam a preparação dos testes. X99 recompõe o contador declarado. `app/chamados/tests/test_c7_tela_admin_encerra.py:802`; `app/chamados/tests/test_saida_noturna_c45_sem_banco.py:349,378`; `app/folha/tests/test_os6_botao_do_dia_c2.py:183`; `app/chamados/tests/test_avisos_resolver.py:377`; `app/chamados/views_cobrar.py:200`.

### Fila — 5

- **F4/avisos:** atualização redundante após validação devolvida. `app/chamados/services/validacao.py:180,314`.
- **Chamados/UI:** Central conserva confirmação vazia e concorrência das prévias. Resolver já impede a confirmação com zero destinatários. `app/templates/chamados/painel_gestao.html:65-88`; `app/templates/chamados/partials/_js_resolver.html:699`.
- **Chamados:** diferença entre dia da reserva e dia da nota na virada da meia-noite. `app/chamados/tests/test_resolver_cobrar_massa.py:378`; `app/chamados/services/painel.py:356`.
- **Chamados/Comunicados:** texto do push pode mudar pelo console entre apresentação e envio. Condição anterior à volta, comum às duas telas. `app/comunicados/views.py:207-220`; `app/chamados/views_cobrar.py:109`; `app/templates/chamados/resolver.html:77-78`.
- **Sessão:** permanece a ressalva de escopo sobre o smoke vizinho e sua exceção transacional. `app/core/tests/test_smoke_resolver_portas.py:184-187`.

**Limite:** identidade Git da cópia, execução dos testes e ocorrência em produção [nao verificado]. [nao verificado]

## 28/12 06:25 · sessao 2354a6c94168 · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: bloqueia 4 | fila 3 | commit b6d7926c52ccf3c32fb01cf06ebad42172f60f66 | proximo: volta 2 | onde: app/chamados/views_resolver.py:537

**Bloqueios — CLAUDE.md:165-172**

1. **Envelope reutilizável entre contas e tenants.** A conta A abre a gaveta, guarda o envelope e a conta B, com acesso à Resolver, repete o POST. A assinatura contém apenas colaborador, chamado e chave do caso. Entre tenants com IDs coincidentes, pode carimbar a conversa de outra pessoa. Também aceita envelope antigo depois de encerrado o chamado. `app/chamados/views_resolver.py:523,537-551`, `app/config/settings/saas.py:34-38`. RED que falharia: ampliar R3 para outra conta e reproduzir o isolamento de schema de `app/tenants/test_isolamento.py:45`.

2. **Telefone fora da autorização de cadastro.** Conta staff com apenas `ver_saude_sistema` abre diretamente a gaveta de pessoa sem chamados e recebe seu telefone. A consulta exige somente o acesso à Resolver e o PK da pessoa. O cadastro exige `ver_cadastro`. `app/chamados/views_resolver.py:459-460,521`, `app/templates/chamados/partials/_resolver_pessoa.html:18-21`, `app/colaboradores/views.py:569-577`. RED que falharia: R5 com essa conta e pessoa sem casos, exigindo ausência do telefone (`app/chamados/tests/test_resolver_conversa.py:120`).

3. **Leitura sem exibição.** Clicar em Ver a conversa, concluir o POST e perder sua resposta antes de chegar ao navegador deixa mensagens carimbadas e o destaque da Central removido, embora a conversa integral nunca tenha aparecido. R9 cobre falha de renderização no servidor, anterior ao commit. `app/chamados/views_resolver.py:546-551`, `app/templates/chamados/partials/_js_resolver.html:528,656-657`, `app/chamados/services/painel.py:364-370`. RED que falharia: R9 com perda da resposta após commit, exigindo preservação dos não lidos (`app/chamados/tests/test_resolver_conversa.py:148`).

4. **Trilha administrativa pode registrar estado posterior falso.** No fio legado, A começa Só responder em chamado aberto. B encerra o chamado enquanto A está entre a consulta e a gravação da nota. A grava a mensagem e registra `aberto` antes e depois, embora o banco esteja resolvido. A releitura ocorre somente na Resolver ou na recusa. `app/chamados/services/fio.py:1267-1281,1316-1348`. RED que falharia: ampliar R7 com dois POSTs intercalados e confrontar `valor_depois` com o estado persistido (`app/chamados/tests/test_resolver_conversa.py:167`).

**Conferência dos demais pontos**

- **Quem lê:** o filtro por IDs materializados, chamado e autor colaborador preserva as mensagens concorrentes posteriores à seleção. GET, navegação entre casos e releitura da gaveta não chamam o carimbo novo. `app/chamados/services/resolver_caso.py:305-310`, `app/chamados/services/nota.py:126-133`, `app/chamados/views_resolver.py:452-534`.
- **Quem pode:** perda da permissão Resolver impede novo POST. Área restringe decisão, enquanto a visualização é permitida ao gestor. Posto e praça funcionam como filtros da gaveta. O envelope não reconfere esse recorte vivo. `app/chamados/views_resolver.py:45-48,537-545`, `app/chamados/utils.py:68-73`, `app/chamados/services/resolver.py:289-308`.
- **Central:** preserva a nota na recusa de encerramento por `ValueError` ou `UniversoMudouSobATrava`. Falha estrita da nova trilha desfaz nota e transição. O push ocorre após o atomic. `app/chamados/services/fio.py:1316-1351`.
- **Resolver:** ações reconhecidas continuam nos seus caminhos anteriores, sob atomic externo, inclusive quando recebem conteúdo. A limpeza de fotos conserva o `ExitStack` e o cancelamento após commit. `app/chamados/services/fio.py:996-1263`, `app/chamados/views_resolver.py:589-612`.
- **Trilha:** a recusa inicial por área registra quantidade zero. O leitor humano reconhece `responder_admin`; o canal textual continua filtrando `responder`, e o vigia de estado continua filtrando `estado_chamado`. `app/chamados/services/fio.py:1312-1315`, `app/core/atos_de_gestao.py:354-357`, `app/chamados/canal.py:19-35`, `app/chamados/services/vigia_loop.py:28-32`. Demais efeitos na IA [nao verificado].
- **Tabela pronta:** NOTA nasce dentro da transação do efeito. Repetição da leitura sem novos carimbos não emite outro aviso. A reconciliação alcança a pessoa e o chamado. `app/chamados/views_resolver.py:546-551`, `app/chamados/services/fio.py:1283-1288`, `app/chamados/services/resolver_lavrado.py:34-52`.
- **Tela:** conteúdo usa escape do template e a inserção da conversa verifica o ID do chamado. A releitura imediatamente posterior preserva a conversa no mesmo caso. `app/templates/chamados/partials/_resolver_pessoa.html:3-6`, `app/templates/chamados/partials/_js_resolver.html:468-501`. Celular e navegador real [nao verificado].
- **Custo:** telefone e assinatura não acrescentam consultas próprias ao GET. Conversa integral materializa todas as notas e atualiza os IDs selecionados. A leitura em lote do x_8 mantém o predicado de existência de pergunta materializada para o mesmo conjunto de destinos. `app/chamados/views_resolver.py:521-523`, `app/chamados/services/resolver_caso.py:305-310`, `app/chamados/services/fio.py:884-892`, `app/chamados/services/disputa_emissao.py:860-862`. Tempos e equivalência medida [nao verificado].
- **Testes:** R1–R9 têm expectativas pertinentes. A mudança vizinha de Só responder decorre do aviso NOTA aprovado. Faltam os quatro casos dos bloqueios acima. `app/chamados/tests/test_resolver_conversa.py:48-213`, `app/chamados/tests/test_resolver_decide.py:217-222`, `app/docs/CORTES.md:2938`.

**Fila — dono CENTRAL-DE-ACAO-LISTA-F5**

1. Telefone não vazio com formato inválido produz `tel:` inválido; o campo aceita texto livre. `app/colaboradores/models.py:339`, `app/templates/chamados/partials/_resolver_pessoa.html:21`.
2. Leitura da conversa em modo de marcação remove o checkbox da pessoa mesmo sem alterar a elegibilidade. `app/templates/chamados/partials/_js_resolver.html:440-442`.
3. Releitura posterior por outro ato perde a conversa integral anteriormente aberta. `app/templates/chamados/partials/_js_resolver.html:468-501`.

A cópia não contém metadados Git acessíveis. Identidade criptográfica da árvore, execução dos REDs, mutantes e prova r_v11 [nao verificado].

## 28/12 06:21 · sessao 18d75dfd8e6c · ESCOPO-POR-BASE · construtor · origem=Code

RESUMO: achado | produto 33 de 45, teste 127 de 130 | proximo: Code executar RED-CERTO, suite e verificação final | onde: app/chamados/views.py:987

## Bloqueios tratados

- **D-1.** POST do supervisor recortado deixa de carimbar mensagens como lidas. GET e demais perfis preservam o comportamento anterior. `app/chamados/views.py:987`.
- **D-2.** Painel recorta calendários e projeções, preserva os calendários ligados ao vínculo aberto e apresenta as folgas em leitura. `app/colaboradores/views.py:362`, `app/templates/colaboradores/partials/painel_vinculo.html:200`.
- **D-3.** Admin de TipoEscala consulta o catálogo autorizado pelo juiz existente. `app/escala/admin.py:25`.
- **D-4.** Resultado de `recortado_por_posto` guardado no objeto do usuário durante o pedido. `app/colaboradores/mixins.py:192`.

## RED e mutantes para o Code

| RED | Teste | Mutante a plantar | [nao verificado]
|---|---|---|
| 1.1 | `test_modal_recusa_sem_carimbar_e_preserva_a_leitura` — `app/chamados/tests/test_o199_aceite_de_folga_decide_o_dia.py:218` | Retornar à chamada incondicional `_nota.marcar_lidas(...)`. |
| 2.1 | `test_painel_vinculo_recorta_calendarios_e_so_le_folgas` — `app/escala/tests/test_escopo_do_supervisor.py:206` | Substituir o recorte por `calendarios = catalogo`. Separadamente, remover a união do calendário vinculado ou fixar `'folgas_somente_leitura': False`. |
| 2.2 | `test_admin_tipo_escala_recorta_lista_e_objeto` — `app/escala/tests/test_escopo_do_supervisor.py:251` | `return super().get_queryset(request)` |
| 3.1 | `test_fio_dp_consultas_a_setores_constantes_com_cartoes_de_celula` — `app/chamados/tests/test_resolver_decide.py:1182` | Restaurar `return user is not None and get_perfil(user) == 'supervisor_posto'`. O mesmo mutante alcança o teste de releitura do grupo em `app/escala/tests/test_escopo_do_supervisor.py:277`. |

## Achados fora da cura

- O admin de EscalaColaborador ainda lista tipos de escala sem recorte próprio, para contas com permissão nativa de visualização. `app/escala/admin.py:46-55`. Exposição efetiva [nao verificado].
- O painel do vínculo aceita o identificador do colaborador mediante `ver_cadastro`; a resolução por PK ainda permite solicitar outro vínculo. `app/colaboradores/views.py:322-328`. Exposição efetiva [nao verificado].

## Conferência

Diff entregue nos oito arquivos autorizados, sem commit. `git diff --check` e análise sintática AST dos sete arquivos Python passaram. [nao verificado]

RED, mutantes, suite, contagem efetiva de consultas e regressões anteriores [nao verificado]. A certificação fica com o Code e o opus verificador. [nao verificado]

LEI-AKITA: origem=app/colaboradores/mixins.py e app/escala/escopo.py, testemunha=get_postos_visiveis, RED=1.1 a 3.1, quem-mais-le=o fio, a Resolver e as portas de escala, juizes novos=0, padrao=Policy Enforcement Point

## 28/12 06:08 · sessao b49b1b32a5b1 · ESCOPO-POR-BASE · verificador · origem=Code

RESUMO: bloqueia 3 | fila 1 | commit 02748b72ccd53d86fb05061e91036639f60ad5d6 | proximo: devolver ao Ronald | onde: app/chamados/views.py:986

**BLOQUEIOS**

1. **Recusa com gravação.** Deixe uma mensagem do colaborador não lida e mande `validar_pergunta` para uma folga contestada pelo POST de `/chamados/modal/<id>/`. Antes da recusa, a view grava `lido_dp_em` em todos os followups correspondentes. Viola a entrega de banco igual ao anterior. `app/chamados/views.py:986`, `app/chamados/services/nota.py:126`.
   - Falharia `test_folga_contestada_recortado` com uma mensagem não lida na preparação do caso. `app/chamados/tests/test_o199_aceite_de_folga_decide_o_dia.py:183`.

2. **Nome do calendário alheio ainda exposto por duas portas.**
   - Supervisor com `ver_cadastro` abre `/colaboradores/vincular/<id>/painel/`. Recebe todos os calendários no seletor, inclusive os exclusivos de outros postos, e o botão Salvar folgas, que o servidor recusa. `app/colaboradores/views.py:322`, `app/colaboradores/views.py:359`, `app/templates/colaboradores/partials/painel_vinculo.html:209`, `app/templates/colaboradores/partials/painel_vinculo.html:228`, `app/colaboradores/views.py:246`.
   - Supervisor staff com permissão nativa de visualizar TipoEscala abre `/admin/escala/tipoescala/<id>/change/` de tipo alheio. O cadastro permanece consultável sem recorte e inclui o calendário padrão, cujo rótulo é o nome. `app/escala/admin.py:21`, `app/escala/models.py:145`, `app/escala/models.py:1836`.
   - Falharia `test_calendario_padrao_oculto` estendido aos dois GETs. O teste entregue cobre somente a lista de calendários. `app/escala/tests/test_escopo_do_supervisor.py:189`.

3. **Regressão de consultas no fio para perfis amplos.** Com DP autorizado, abra o modal de uma pessoa com vários chamados vinculados a células. Cada botão Trocar volta a consultar os setores do usuário. `tem_acao` chama `recortado_por_posto`, que usa `get_perfil` sem aproveitar o cache das competências. O mesmo ocorre nas novas guardas de folga contestada. `app/templates/chamados/partials/modal_fio.html:94`, `app/ponto/services/troca_de_plantao.py:32`, `app/colaboradores/mixins.py:115`, `app/colaboradores/mixins.py:145`, `app/colaboradores/mixins.py:333`, `app/chamados/services/fio.py:483`.
   - Falharia uma conferência de consultas constantes com 1 e 20 cartões, ampliando `test_troca_no_mesmo_lugar_e_botao_legado_identico`. `app/chamados/tests/test_resolver_decide.py:1155`. Medição executada [nao verificado].

**DEMAIS PONTOS**

- **1.** As três gravações diretas estão barradas. O aceite contestado chega à guarda comum antes de materializar. A declaração textual verifica a resposta reaproveitada antes da emissão. `app/chamados/views.py:457`, `app/chamados/services/validacao.py:546`, `app/chamados/services/declaracao_texto.py:707`.
- Lote classe A exclui folga contestada. IA exige `editar_escalas`. O app encaminha a contestação para decisão humana. `app/chamados/services/validacao.py:1331`, `app/chamados/services/validacao.py:1383`, `app/core/intake.py:80`, `app/core/views_ia.py:785`, `app/chamados/services/disputa_emissao.py:1719`.
- **2.** Fora o carimbo de leitura do modal, as guardas examinadas antecedem os escritores. A casca devolve aviso quando `ok=False`. Push efetivamente emitido [nao verificado]. `app/chamados/services/validacao.py:546`, `app/chamados/services/acoes_disputa.py:62`.
- **3.** Administração de TipoEscala fecha inclusão, alteração e exclusão, inclusive a ação nativa em massa. Preserva as permissões nativas dos perfis amplos. EscalaColaborador já é somente leitura. `app/escala/admin.py:25`, `app/escala/admin.py:42`, `app/core/admin.py:66`, `app/escala/tests/test_intervalo_piso_art71_cadastro.py:578`.
- **4.** Validação mista conserva o botão quando há resposta diferente de folga. Troca usa o mesmo gate da rota. Superusuário ativo continua autorizado. `app/chamados/templatetags/chamados_tags.py:320`, `app/ponto/views_troca_de_plantao.py:38`, `app/colaboradores/mixins.py:329`.
- **5.** A lista considera calendário direto e padrão. Wizard e edição exigem autorização de escrita. PDF e demais textos de recusa [nao verificado]. `app/escala/escopo.py:21`, `app/escala/views_wizard.py:81`, `app/escala/views.py:658`.
- **6.** Posto obrigatório desde a migration inicial. Os ramos retirados são inalcançáveis em vínculos persistidos sob esse schema. Estado efetivo do banco [nao verificado]. `app/escala/migrations/0001_initial.py:43`, `app/escala/models.py:1129`.
- **7.** Lista de chamados consulta o recorte uma vez e retorna cedo para perfis amplos. O fio tem a regressão do bloqueio 3. `app/templates/chamados/partials/_lista_chamados.html:30`, `app/chamados/templatetags/chamados_tags.py:314`.
- **8.** Os testes dos quatro POSTs exigem recusa e igualdade do retrato, com controle positivo autorizado. Mordida efetiva [nao verificado]. `app/chamados/tests/test_limbo_folgas.py:97`, `app/chamados/tests/test_resolver_decide.py:982`, `app/chamados/tests/test_o199_aceite_de_folga_decide_o_dia.py:183`.
- **9.** Escritores principais preservados e recusa pessoal da escala mantida. `app/chamados/views.py:462`, `app/chamados/services/validacao.py:602`, `app/chamados/services/acoes_chamado.py:177`.

**FILA — 1, dono Code**

- RED textual contra a base falha primeiro pela chave `folga` inexistente na proposta, antes de alcançar o POST. A mordida específica da guarda depende do mutante entregue. `app/chamados/tests/test_o199_aceite_de_folga_decide_o_dia.py:326`, `app/chamados/services/declaracao_texto.py:707`.

Classificação conforme `CLAUDE.md:166–171`. Identidade Git da cópia, execução dos testes e contagem atual de contas em produção [nao verificado]. [nao verificado]

_7891 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
