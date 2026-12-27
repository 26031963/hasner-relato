# CODEX-ESTADO

> Ultima resposta processada: **27/12/2026 11:35** · publicado em **27/12/2026 11:34** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 27/12 11:35 · sessao 931b6ed06c51 · PAINEL-APROVA-COM-CONFIRMACAO · verificador · origem=Code

RESUMO: bloqueia 4 | fila 6 | commit 6683d4873a5e407cf510c277f4b4b40933f15d26 | proximo: leitura final dos bloqueios residuais | onde: app/ponto/views.py:2811

## BLOQUEIOS

**B1 — Confirmação vencida aceita quando o novo motivo fica vazio.**
- Aba A: abrir atestado sem documento aguardando decisão. Aba B: editar para falta injustificada, sem anexar documento, podendo também alterar a data. Voltar à aba A e confirmar. `app/ponto/views.py:2996-3027`, `app/ponto/services/ausencia.py:831-846`
- A falta sem documento passa pelo gate. O POST descarta a confirmação antiga porque `motivo` está vazio. Aprova a falta, podendo descontar outro dia, sem trilha de confirmação. `app/ponto/services/ausencia.py:945-963`, `app/ponto/views.py:2810-2833`, `app/ponto/models.py:892-902`
- RED: ampliar `test_RED_confirmacao_da_aba_antiga` com troca de tipo sem anexo, exigindo recusa e linha intacta. Preservar o sucesso legítimo quando somente chega o atestado. Causa da obra, sobrevivente à volta 2. `app/ponto/tests/test_painel_aprova_com_confirmacao.py:98-121`

**B2 — Confirmação continua válida depois de alterar os minutos.**
- Abrir atraso de 30 minutos com comprovante. Em outra aba, editar para 60 minutos, preservando tipo, data e documento. Enviar o formulário antigo, inclusive com período de 30 minutos. `app/templates/ponto/partials/painel_ausencia.html:163,330-334`, `app/ponto/services/ausencia.py:831-846`
- A identidade permanece igual. A porta aprova os 60 minutos e aceita o período antigo, pois sua validação não compara duração e minutos. O rateio financeiro consome os minutos gravados. `app/ponto/services/ausencia.py:983-986,1267-1282,1317-1320`, `app/folha/export.py:121-143`
- RED: ampliar `test_RED_confirmacao_vence_com_outra_peca_ou_linha` com alteração exclusiva dos minutos. Causa anterior à obra, ainda presente na delimitação da confirmação da volta 2. `app/ponto/tests/test_painel_aprova_com_confirmacao.py:155-173`

**B3 — Regressão na aprovação de intervalo com períodos heterogêneos.**
- Sobre intervalo legado, ter raiz atraso de 30 minutos e filha falta de dia inteiro. Aprovar somente a raiz pelo lote, declarar seu período, cancelar e reverter sua rejeição. O período permanece gravado. `app/ponto/views.py:2392-2400,2861-2882,2948-2963`, `app/ponto/services/ausencia.py:1589-1604`
- Abrir o painel da filha e clicar Aprovar. Antes, os campos dependiam da filha inteira. Agora vêm preenchidos com as horas da raiz parcial. O POST aplica essas horas também à filha, cuja validação recusa, desfazendo a aprovação integral. A saída humana exige limpar os campos. `app/templates/ponto/partials/painel_ausencia.html:328-334`, `app/ponto/views.py:2814-2825`, `app/ponto/services/ausencia.py:1267-1276`
- RED: ampliar `test_RED_filha_aberta_depois_do_lote` com raiz reaberta, parcial, e filha inteira. Cobrar aprovação pelo formulário renderizado. Regressão desta volta. `app/chamados/tests/test_resolver_decide.py:858-880`

**B4 — Painel confirma dias que ficaram fora da apresentação do intervalo.**
- Em intervalo legado, editar a filha falta com documento para abranger os dias 2 e 3, mantendo a raiz no dia 1. A edição preserva o vínculo e grava o novo fim. `app/ponto/services/ausencia.py:278-290,831-846`
- O painel apresenta intervalo de 1 a 2, dois dias, e o motivo da filha identificado pelo dia 2. O dia 3 consta somente da identidade oculta e será aprovado e computado na folha. `app/templates/ponto/partials/painel_ausencia.html:50,105-117,338`, `app/ponto/services/ausencia.py:981-986`, `app/folha/export.py:121-143`
- RED: ampliar `test_RED_filha_com_documento_e_confirmacao_legada` com filha que possui `data_fim`, cobrando apresentação dos três dias antes do POST. Defeito anterior à obra que permanece na promessa D-4/D-6. `app/ponto/tests/test_painel_aprova_com_confirmacao.py:123-137`

## FILA

- **F1 — RESOLVER-CONFIRMACAO-VENCIDA.** A gaveta reabilita o formulário vencido após recusa. Reabrir recupera a pergunta. `app/templates/chamados/partials/_js_resolver.html:351-367`
- **F2 — AUSENCIA-ORIENTACAO-CORRIGIR.** A frase ainda cita Corrigir, conforme exceção P-4. `app/ponto/services/ausencia.py:949-950`
- **F3 — AUSENCIA-LOTE-RESULTADO.** A mensagem reúne bloqueios diferentes sob anexo com tipo que desconta. `app/ponto/views.py:2415-2425`
- **F4 — AUSENCIA-PREVIA-FILHA.** Documento próprio permanece inacessível pela prévia e download, que servem a raiz. `app/ponto/views.py:2140-2148`, `app/chamados/services/resolver_caso.py:155-159`
- **F5 — AUSENCIA-C13-TRILHA.** Separar releitura do tipo para notificações da validade da confirmação. O mock ainda aceita descrição referente ao tipo anterior. `app/ponto/tests/test_lost_update_ausencia_c13.py:51-84`
- **F6 — AUSENCIA-CATALOGO-CONCORRENCIA.** Investigar alteração do efeito ou exigência documental durante a decisão. O cadastro tem trava própria e cache de 60 segundos. Garantia temporal entre processos [nao verificado]. `app/ponto/services/ausencia.py:2053-2080`, `app/ponto/catalogo/ausencias.py:259-287`

## RESPOSTAS 1 A 11

**1. Quatro bloqueios anteriores.** Os cenários específicos estão corrigidos por leitura.
- B1 anterior: filha sem documento entra na pergunta com documento efetivo e tipo próprio. `app/ponto/services/ausencia.py:970-980`
- B2 anterior: filha esperando documento impede aprovação integral. Raiz decidida permite decidir pela filha aberta. `app/ponto/services/ausencia.py:970-973`, `app/ponto/views.py:2807-2809`
- B3 anterior: a gaveta retorna antes da consulta para quem somente visualiza. `app/chamados/services/resolver_caso.py:173-175`
- B4 anterior: o teste voltou a renderizar o trecho real com contexto completo e ambas as permissões. `app/folha/tests/test_os6_botao_do_dia_c6.py:349-365`
- A classe de validade da confirmação continua aberta pelos bloqueios deste laudo. Trocas de tipo, data ou nome da peça vencem a identidade enquanto permanece motivo impeditivo. Filha decidida sai do conjunto. Dois cliques no mesmo alvo são protegidos pela releitura do estado. `app/ponto/services/ausencia.py:970-986,1174-1178`, `app/ponto/views.py:2793-2813`

**2. Trava e `None`.** O painel aceita `None`. Na gaveta, a guarda anterior consulta a mesma instância. No POST, `abrir_decisao_individual` atualiza a instância sob trava e recusa estado fechado antes da pergunta. `app/ponto/views.py:2098-2103,2806-2807`, `app/chamados/services/resolver_caso.py:150-175`, `app/ponto/services/ausencia.py:130-142,1174-1178`
- Edição, anexo, decisão e vencimento de prazo das irmãs do mesmo colaborador passam pela trava dos donos. O catálogo possui a ressalva F6. `app/ponto/services/ausencia.py:117-142,379,804,1298,1467`, `app/chamados/models.py:3311`

**3. Conjunto escrito.** A pergunta e o POST usam exatamente a mesma lista, com exclusão das decididas. A ordem mudou, pois agora a raiz vem primeiro, seguida das filhas por PK. O laço anterior usava a ordenação padrão do modelo, por data decrescente. `app/ponto/services/ausencia.py:970-971`, `app/ponto/views.py:2822`, `app/ponto/models.py:834`, `x_3_esta_volta.patch` (trecho removido de `app/ponto/views.py:2809`).

**4. Documento em memória.** A cópia recebe somente o nome. O gate consulta presença do documento, tipo, efeito e autoria. A gravação percorre as instâncias originais e relê cada uma. `app/ponto/services/ausencia.py:926-963,975-983,1298-1316`, `app/ponto/views.py:2822-2825`

**5. Transporte.** JSON serializado com escape Unicode padrão, interpolado em atributo HTML escapado. Ambas as telas enviam o valor do campo, e a gaveta usa `FormData`. Compatível por leitura com acentos e aspas. Execução efetiva no navegador [nao verificado]. `app/ponto/services/ausencia.py:986`, `app/templates/ponto/partials/painel_ausencia.html:326`, `app/templates/chamados/partials/_resolver_pessoa.html:129,145`, `app/templates/chamados/partials/_js_resolver.html:307-311`

**6. Trilha e mensagem.** A descrição aceita texto composto. Auditoria exibe e pesquisa a descrição. Campo lê a transição estruturada do estado. Nenhum consumidor literal da frase antiga encontrado no código de produção pesquisado. `app/core/models.py:299`, `app/core/views.py:720`, `app/templates/core/log_auditoria.html:56-73`, `app/core/atos_de_gestao.py:329`, `app/ponto/views.py:2833`

**7. Chamadores.** Ficha, lista e conversa encaminham ao registro. Gaveta e painel enviam a nova confirmação. Lote conserva o gate sem confirmação. API examinada cria ausências e recebe documentos. `app/templates/colaboradores/partials/_calendario_grade.html:110`, `app/templates/ponto/ausencias.html:149,225-235`, `app/templates/chamados/detalhe_local.html:214-219`, `app/chamados/services/resolver_caso.py:188-189`, `app/ponto/views.py:2392-2400`, `app/api/views.py:1810-1842,3043-3100`

**8. Dinheiro.** A propagação conserva os registros abertos do laço anterior. O caso D-8 permite aprovar pela filha utilizando a peça compartilhada, sem gravá-la na filha. Permanecem os problemas de minutos, período e dias descritos em B1–B4. `app/ponto/services/ausencia.py:970-983`, `app/ponto/views.py:2822-2825`, `app/ponto/tests/test_lost_update_ausencia.py:402-417`

**9. Escritores e leitores.**

| Campo | Escritor | Leitor |
|---|---|---|
| `tipo`, `data`, `data_fim`, `dias_corridos`, `minutos` | `app/ponto/services/ausencia.py:654-664,831-846` | `app/ponto/services/ausencia.py:980-983`; `app/folha/export.py:95-143` |
| `documento` | `app/ponto/services/ausencia.py:1254-1264` | `app/ponto/services/ausencia.py:937-960,977-983` |
| `documento_referencia` | Produtor histórico [nao verificado] | `app/ponto/models.py:806-810`; `app/ponto/services/ausencia.py:969-970` |
| `registrado_por`, `colaborador` | `app/ponto/services/ausencia.py:654-664` | `app/ponto/services/ausencia.py:957-960` |
| `efeito`, `exige_documento` | `app/ponto/views_tipos_ausencia.py:64-76`; `app/ponto/services/ausencia.py:2053-2080` | `app/ponto/catalogo/ausencias.py:298-300,463` |
| `status`, `prazo_documento`, carimbos | `app/ponto/services/ausencia.py:1208-1224,1338-1355` | `app/ponto/models.py:716-746` |
| `hora_ini`, `hora_fim` | `app/ponto/services/ausencia.py:1279-1282` | `app/templates/ponto/partials/painel_ausencia.html:330-334`; `app/ponto/turnos.py:2709-2739` |
| `confirmar_desconto`, `confirmado` | `app/ponto/services/ausencia.py:983-986`; `app/ponto/views.py:2811` | `app/ponto/views.py:2825,2831-2833`; `app/ponto/services/ausencia.py:1311` |

**10. Testes e acerto final.** [nao verificado]
- `lost_update_ausencia` conserva aprovação integral e amplia para ambos os alvos, ausência de cópia persistida e de trilha indevida. `app/ponto/tests/test_lost_update_ausencia.py:402-417`
- C13 conserva foto desatualizada, tipo final, push e FCM. A limitação antiga da cobrança da trilha permanece na F5. `app/ponto/tests/test_lost_update_ausencia_c13.py:51-84`
- C15 condiciona a injeção da corrida à consulta real da porta. Conserva recusa, linhas, trilhas e ausência de notificações. `app/ponto/tests/test_lost_update_ausencia_c15.py:57-85`
- O teste do painel usa uma ausência própria para o leitor, permitindo que a retirada da guarda realmente produza chamada ao gate. `app/ponto/tests/test_painel_aprova_com_confirmacao.py:139-153`
- C16, campo e OS6 conservam respectivamente recusa fora do atomic, histórico de gestão e guarda dos dois formulários. `app/ponto/tests/test_lost_update_ausencia_c16.py:33-77`, `app/core/tests/test_painel_campo.py:346-365`, `app/folha/tests/test_os6_botao_do_dia_c6.py:349-365`
- D-6 pode perder individualmente `data` ou `data_fim` da identidade sem o RED atual detectar. D-4 não tem cobrança do período heterogêneo nem da expansão do range legado. D-2 não cobra explicitamente precedência entre duas peças distintas. `app/ponto/tests/test_painel_aprova_com_confirmacao.py:155-173`, `app/chamados/tests/test_resolver_decide.py:858-880`

**11. Regra repetida e regressão.** A pergunta comum eliminou a duplicação do conjunto consultado e escrito. Permanecem B1–B4, particularmente a regressão de período introduzida nesta volta. `app/ponto/services/ausencia.py:966-987`, `app/ponto/views.py:2806-2825`

## NAO VERIFICADO

- A cópia não contém `.git`. HEAD, igualdade da produção com `b2f9f7a6c`, diff exato dos três acertos e contagem final independente [nao verificado].
- O construtor declarou 178 entradas e 88 saídas, saldo de 90. `x_5_o_que_o_construtor_diz.md` [nao verificado independentemente].
- O anexo x_7 apresenta 13 mutantes nomeados, com o último sobrevivente no commit anterior. Novo recorte, RED contra a base, demais mutantes e suíte integral [nao verificado]. [nao verificado]
- A sonda informa 228 raízes abertas, 92 recusadas em 58 colaboradores, 84 aguardando decisão e oito aguardando documento. Registra 2.170 raízes aprovadas desde 16/09 e nenhuma confirmação na trilha. `x_8_medida.txt:3-17`
- Incidência dos bloqueios em produção, valor monetário realizado, revisão de conteúdo mantendo o mesmo nome de arquivo e aplicativo externo [nao verificado].
- Nenhum teste executado nesta leitura. [nao verificado]

## 27/12 11:30 · sessao cfd2b9023e71 · CENTRAL-DE-ACAO-LISTA-F3 · verificador · origem=Code

RESUMO: bloqueia 5 | fila 3 | commit 6a1d9cb0159ba582356424414befaa2f1b276579 | proximo: corrigir bloco 1 | onde: app/chamados/services/lista_resolver_lavrada.py:402

## Bloqueios

**B1 — Aviso posterior ao relógio recebe baixa prematura.**
- Iniciar `consumir_avisos_resolver --apply` antes da meia-noite de 20/12. Durante a primeira publicação, gravar retrato HE da competência 01/2027 e seu aviso. A segunda fotografia pode confirmar esse aviso usando o dia anterior, quando janeiro ainda está fora da janela. `app/chamados/services/lista_resolver_lavrada.py:99,402-445`, `app/ponto/janelas.py:36-45`.
- RED: duas conexões, virada controlada entre seleções. Exigir aviso pendente ou publicação correta da HE, com confirmação posterior à criação. Hoje o comando captura `agora` uma única vez. `app/chamados/management/commands/consumir_avisos_resolver.py:18-19`.

**B2 — Escopo dia perde HE existente na fonte viva.**
- O alcance procura vínculos, células, perguntas, chamados e linhas anteriormente lavradas. Falta procurar pessoas nos retratos HE daquele dia. `app/chamados/services/lista_resolver_lavrada.py:377-399`.
- RED: reutilizar a montagem de HE real da F2, sem chamado, vínculo, célula ou projeção anterior. Emitir aviso exclusivamente de dia e executar `consumir_avisos_resolver --apply`. Exigir a linha HE publicada junto da confirmação. A montagem de teste e o leitor admitem esse caso. `app/chamados/tests/test_resolver.py:47-61,83-98`, `app/chamados/tests/test_lista_resolver_lavrada.py:81-90`.

**B3 — Perda da sessão permite continuar sem a advisory.**
- Consumidor A seleciona avisos, perde a conexão PostgreSQL durante a publicação e sofre rollback. Se a conexão for restabelecida para contabilizar a falha, A continua o laço sem readquirir a trava. B pode deter a advisory nesse intervalo. A verificação da perda ocorre somente na saída. `app/chamados/services/lista_resolver_lavrada.py:43-64,431-458`.
- RED: terminar o backend de A após a seleção, adquirir a trava em B e exigir que A preserve os demais pendentes sem publicar novamente. Recuperação efetiva da conexão nesse cenário [nao verificado].

**B4 — O orçamento de 45 segundos não limita a corrida inteira.**
- O timeout SQL recebe o saldo no início da fotografia e vale individualmente para cada statement. Além disso, contabilização de falha, purga e diagnóstico executam fora desse timeout. `app/chamados/services/lista_resolver_lavrada.py:248-249,431-467`.
- RED: executar o comando com orçamento reduzido e outra conexão mantendo uma linha elegível à purga travada. Exigir término dentro do orçamento, preservando a linha e as publicações concluídas. `app/chamados/services/lista_resolver_lavrada.py:417-419,461`.

**B5 — R11 incompatível com o backend da suíte normal.** [nao verificado]
- O teste usa `schema_context`, dependente do backend tenant-aware. A suíte utiliza PostgreSQL Django convencional. `app/chamados/tests/test_avisos_resolver.py:191-222`, `app/config/settings/ci.py:8`, `app/config/settings/ci_tenants.py:11`, `bin/suite.sh:896`.
- Prova prevista: executar `AvisosResolverTest.test_r11_schemas_independentes` com `--settings=config.settings.ci`. O teste precisa exercitar os dois schemas no backend efetivamente utilizado. Execução [nao verificado]. [nao verificado]

## Respostas às dez perguntas

1. **Transação:** os dois savepoints isolam falhas recuperáveis do INSERT. Rollback exterior desfaz o aviso. Uma transação previamente condenada continua condenada. Em autocommit, cabe à porta emissora reunir fato e aviso no atomic mínimo dos blocos 2 e 3. `app/chamados/services/lista_resolver_lavrada.py:322-347`.

2. **Baixa:** publicação e confirmação dos IDs selecionados compartilham a mesma transação. Aviso concorrente permanece disponível para outra fotografia. A ressalva é o relógio anterior ao aviso, conforme B1. `app/chamados/services/lista_resolver_lavrada.py:434-448`.

3. **Alcances:** pessoa, HE, chamado e pergunta fecham relações atuais e testemunhadas pela projeção. Empresa e competência incluem cadastro, projeção anterior e retratos HE. Posto, praça, escala e ausência expandem por relações cadastrais. Dia tem a lacuna B2. Frota e conjuntos acima de 500 promovem publicação integral. `app/chamados/services/lista_resolver_lavrada.py:67-93,350-399`. Preservação dos alcances antigos pelos futuros produtores [nao verificado].

4. **Falhas:** primeiro erro marca o lote; retries passam individualmente pela ordem de criação. A quinta tentativa termina em falha. Avisos novos com carimbo posterior não ultrapassam indefinidamente os antigos. Um aviso demorado pode consumir o orçamento das cinco corridas. Erro persistido usa códigos fechados. `app/chamados/services/lista_resolver_lavrada.py:402-414,446-458`, `app/chamados/models.py:5829-5831`.

5. **Trava:** reentrada normal na mesma conexão é recusada. A chave inclui o schema e o desbloqueio conserva a chave adquirida originalmente. Perda da sessão exige a cura B3 e a prova B5. `app/chamados/services/lista_resolver_lavrada.py:33-64`.

6. **Prazo e simulação:** ultrapassar o prazo antes do commit desfaz a fotografia corrente, incluindo suas baixas. Commits anteriores sobrevivem. Simulação usa `READ ONLY` e evita publicação, confirmação, contabilização persistida de falhas e purga. `app/chamados/services/lista_resolver_lavrada.py:241-253,273-277,434-461`.

7. **Migration:** as novas restrições aceitam os registros válidos da 0063. O DDL exige trava exclusiva durante a migration, incluindo validação das restrições e criação do índice. Duração [nao verificado]. A reversão SQL pode falhar após registros dos novos escopos, comparações ou erro `emissao`. A volta do código deve preservar o esquema aditivo. `app/chamados/migrations/0063_lista_resolver.py:148-179`, `app/chamados/migrations/0064_avisos_resolver.py:8-69`.

8. **Testes:** há asserções comportamentais para rollback, savepoints, agrupamento, concorrência, escrita parcial, retries, retenção e promoção integral. Faltam os REDs dos bloqueios acima. `app/chamados/tests/test_avisos_resolver.py:52-189,256-264`.

9. **Refatoramento F2:** preserva montagem, chave, fechamento dos alcances, comparação, persistência, filtros e retornos históricos. Nenhuma alteração de resultado identificada na inspeção estática. `app/chamados/services/lista_resolver_lavrada.py:67-143,256-308`.

10. **Proibido:** declaração manual fora da grade autorizada. Nenhuma alteração identificada de motor, juiz, origem financeira, EventoCelula, leitor da tela ou segundo escritor. `app/config/crons.py:849-852`, `app/core/portas.py:249-250`, `app/chamados/services/lista_resolver_lavrada.py:96-111,322-347`.

## Fila

- **F3/B1:** R12b pode escapar do teste focado porque a última fotografia vazia invalida o cache na entrada. A prova da F2 cobra também a saída normal e excepcional. Incluir essa cobertura no recorte do mutante. `app/chamados/tests/test_avisos_resolver.py:228-246`, `app/chamados/tests/test_reconstruir_lista_resolver.py:300-312`.
- **F3/B2–B3:** conferir ausência de vazamento pelo logger quando a emissão for chamada dentro de um `except` exterior. O erro técnico é sanitizado, mas o logger usa `exc_info=True`. Caminho produtor pertinente [nao verificado]. `app/core/observ.py:73-82`, `app/chamados/services/lista_resolver_lavrada.py:311-347`.
- **F2/F3:** permanece a vinculação incompleta das provas de idempotência à matriz automática. `app/core/contratos_estruturais.py:505-510`.

**[nao verificado]:** identidade Git da cópia, execução dos REDs, resultado dos defeitos plantados, duração da migration, vazão, dados efetivos de produção e portões do pouso. Esta leitura é exclusivamente estática do bloco 1. [nao verificado]

## 27/12 11:30 · sessao 15497a0912ff · CENTRAL-DE-ACAO-LISTA · verificador · origem=Code

RESUMO: bloqueia 2 | fila 5 | commit 871cec559d3619427b09d635af266d6a85a2d8e0 | proximo: voltar ao Ronald pelo teto | onde: app/chamados/services/resolver.py:192

## BLOQUEIOS

**B4 — Ainda podem aparecer lado em Resolver e resposta com traço.**
- Reprodução: um administrador recusa uma resposta. A recusa recebe seu carimbo, mas a transação ainda está aberta. Outro administrador abre a Resolver. A partição encontra a resposta anterior, registra seu instante em `lidas` e classifica em Resolver. A recusa termina antes da consulta de `com_resposta`. Como seu carimbo antecede o `agora` da página, a pergunta pode ficar fora das candidatas. A linha sai com traço. `app/chamados/views_resolver.py:405`, `app/chamados/services/disputa_emissao.py:1858,1871`, `app/chamados/services/raiox.py:167`, `app/chamados/services/resolver.py:189-195`
- RED necessário: ampliar `test_resposta_e_lado_leem_o_mesmo_instante_da_particao` com duas transações, entregando a recusa carimbada antes da abertura somente depois da partição. Cobrar texto e antiguidade anteriores. O teste atual usa recusa carimbada depois da abertura. `app/chamados/tests/test_resolver_lista_autoridades.py:89-128`
- Classificação: bloqueio anterior parcialmente curado. O caso de origem ainda admite dois momentos na mesma linha. `app/chamados/services/resolver.py:192-195`

**B8 — A continuação perdeu a ordem da fotografia atualizada.**
- Reprodução: A é a última pessoa da página e tem dois casos. Com aviso de lista desatualizada, decidir um deles e atrasar a releitura da gaveta. Outra pessoa D ganha um caso posterior. Atualizar a lista, que agora contém A e D. Outro administrador decide o caso restante de A. Entregar a releitura de A, vazia. `reler` conserva os seguintes capturados quando A era a última e anuncia fim de página, embora D esteja depois. `app/templates/chamados/partials/_js_resolver.html:177,291-303,343-358,466-489,752`
- RED necessário: ampliar `test_decisao_durante_busca_coletiva_descarta_a_resposta_velha` com esse percurso, exigindo abertura de D. A volta 2 recalculava a próxima pessoa quando a fotografia mudava, conforme o trecho removido de `reler` em x_4. `app/core/tests/test_smoke_resolver_portas.py:623`, `app/templates/chamados/partials/_js_resolver.html:482`
- Classificação: bloqueio nascido nesta volta. Regressão da continuação após atualização da lista, com pessoa posterior ignorada. `app/templates/chamados/partials/_js_resolver.html:468,488`

## FILA

Conservados os cinco saldos anteriores, com destino CENTRAL-DE-ACAO-LISTA-DEPOIS. Registro no BACKLOG [nao verificado].

- F1. Espera encoberta pela gaveta. `app/templates/chamados/partials/_js_resolver.html:30`
- F2. Recarga atravessando mudança de competência. `app/chamados/views_resolver.py:274`
- F3. Marcador de paginação com PKs dispersas. `app/chamados/views_resolver.py:90`
- F5. Custo crescente por competências e perguntas sem data. `app/chamados/juizes.py:2717,2865`
- F6. C14 coletivo pode ter dia e fonte diferentes na mesma competência. `app/chamados/juizes.py:2742`

## RESPOSTAS

**1.** Com atos imediatamente visíveis e relógio crescente, a primeira resposta e a nova resposta ou correção anteriores à leitura dos créditos entram na composição. Posteriores à leitura ficam fora do horizonte escolhido. Recusa anterior registra `None`, suprimindo a resposta. Recusa posterior conserva a anterior. Durante a partição vale a leitura de `_vivas`, ressalvado B4. Lista e `primeiro` da gaveta usam o mesmo mecanismo. `app/chamados/services/raiox.py:155-167`, `app/chamados/services/resolver.py:189-212,246,269`, `app/chamados/views_resolver.py:250,268`
A gaveta aberta também consulta novamente as perguntas e seus atos para montar a fala e os botões. Essa leitura continua podendo ser posterior à linha. `app/chamados/views_resolver.py:319,340`, `app/chamados/services/resolver_caso.py:97,300,316`

**2.** Uma pergunta validada ou excluída por materialização fica fora de `lidas`. Perguntas cujo destino e container estão fora dos vivos também. O filtro dos créditos antecede a separação por lado e verbo. Uma pergunta de outro lado ou de chamado vivo sem verbo pode portanto estar no dicionário. `app/chamados/services/raiox.py:71,87,150-177`, `app/chamados/models.py:4279`, `app/chamados/services/verbos.py:34-48`
Ausência da chave conserva o horizonte anterior, `agora`. A âncora continua sendo destino ou container. Respostas históricas podem aparecer em Cobrar, comportamento expressamente coberto antes desta volta. `app/chamados/services/resolver.py:192,198`, `app/chamados/services/fio.py:98`, `app/chamados/tests/test_resolver_lista.py:283-304`

**3.** O desempacotamento das seis colunas está restrito a `creditos_perguntas`. Os consumidores continuam recebendo dois conjuntos ou o mapa e as contagens da partição. `app/chamados/services/raiox.py:152-177`, `app/chamados/services/verbos.py:34`, `app/chamados/services/fio.py:756`, `app/chamados/management/commands/medir_passivo_slot_celula.py:206`
A coluna PK entra no mesmo SELECT. Não há consulta adicional introduzida nesse caminho. Plano SQL, custo efetivo e igualdade medida [nao verificado].

**4.** O zero resolve a virada da meia-noite quando chega uma resposta legítima depois da abertura. Também absorve qualquer data futura, inclusive abertura de Pedido e dia de HE. `app/chamados/services/resolver.py:227-232`
Há incompatibilidade estática com o cenário de resposta futura do teste anterior, que exige `Não, 1` antes do carimbo seguinte. O novo horizonte pode escolher `Sim, 0`. `app/chamados/tests/test_resolver_lista.py:260-274` Resultado executado e ocorrência real de datas futuras [nao verificado].

**5.** O B6 original está curado quando sobrevivem os IDs capturados. Removida B, encontra C. B ainda gravando produz aviso. Busca explícita bem-sucedida descarta a continuação. Falha a executa enquanto a gaveta estiver visível. A releitura da gaveta fechada pode atualizar a lista sem trocar a pessoa aberta. `app/templates/chamados/partials/_js_resolver.html:181-184,224-226,337-358,479-488`
Próxima pessoa durante a própria gravação fica travada. A atualização automática durante a releitura tem a regressão B8. `app/templates/chamados/partials/_js_resolver.html:562-565,698-711`

**6.** Uma pessoa só, paginação explícita e recarga conservam o percurso anterior por leitura estática. Atualização no meio admite B8. `app/templates/chamados/partials/_js_resolver.html:20-28,179-188,366-391,482-489`, `app/core/tests/test_smoke_resolver_espera.py:229`

**7. Escritores e leitores**

- `respondida_em`, `resposta_colab`: resposta, correção, carimbos e reabertura escrevem pela sequência e projeção. Crédito lê o par da coluna; composição lê os atos. O carimbo do ato pode anteceder sua visibilidade na consulta, raiz de B4. `app/chamados/services/disputa_emissao.py:1702,1736,1834,1871,1935,1970`, `app/chamados/models.py:3888,3951,5031,5303`, `app/chamados/services/raiox.py:163`
- `lidas`: lista e gaveta inicializam, crédito preenche, `com_resposta` consome. Guarda instante ou `None`, insuficientes para identificar integralmente a resposta lida. `app/chamados/views_resolver.py:250,268`, `app/chamados/services/resolver.py:192,246,269`, `app/chamados/services/raiox.py:167`
- `resposta_em`: composição escreve, apresentação usa para antiguidade. `app/chamados/services/resolver.py:209,229-230`
- `esperando_desde`: apresentação escreve, teste compara. A espera exibida deriva do mesmo `desde`. `app/chamados/services/resolver.py:231-232`, `app/chamados/tests/test_resolver_lista.py:281,303`
- `dataset.seguintes`: releitura escreve, `seguintesDaGaveta` lê para rótulo e botão. `app/templates/chamados/partials/_js_resolver.html:297-299,491,680,711`
- `continuacao`: `avancar` escreve, instalação explícita descarta, `encerrarBusca` consome. Guarda a ordem antiga, causando B8. `app/templates/chamados/partials/_js_resolver.html:181,224-226,340`

**8.** D1-D4 e D8 têm asserções pertinentes para o par, horizonte, lista, gaveta, meia-noite e consultas. Falta a transação tardia de B4. `app/chamados/tests/test_resolver_lista_autoridades.py:89-159`
D5-D7 e D9 cobrem remoção de B, espera por B e fim real. Falta a fotografia substituída de B8. D10 reaproveita testes da gaveta isolada. `app/core/tests/test_smoke_resolver_lista.py:372-433`, `app/chamados/tests/test_resolver_decide.py:1279,1398`

**9.** Pelo diff fornecido, os proibidos de x_1 foram respeitados. A volta altera leitura e continuação, sem escrita persistente nova, ponto novo na tela ou alteração da infraestrutura de smoke. As duas proteções da gaveta isolada são adicionais aos dois consertos. `app/chamados/services/raiox.py:167`, `app/chamados/services/resolver.py:184`, `app/templates/chamados/partials/_js_resolver.html:25,27,337` Identidade e teto efetivo do diff [nao verificado].

## NAO VERIFICADO

REDs, mutantes, recorte, suite inteira, navegador, desempenho, plano SQL, isolamento efetivo e dados atuais de produção [nao verificado]. A leitura foi estática, com uma janela de 141 linhas em `app/chamados/services/raiox.py:45` acima do limite solicitado. Nenhum arquivo foi gravado.

## 27/12 11:29 · sessao 3fbd8d50a178 · RECUSA-DO-ADMIN-DIZ-O-QUE-FAZER · leitura · origem=Code

RESUMO: achado | proximo: reduzir o diff nas três saídas do copiloto | onde: app/core/views_ia.py:959
DECISAO: reduzir | lei: CLAUDE.md:231-234,277-281

## 1. O que cabe no teto

- **(a) Reduzir.** Preservar o enriquecimento nas telas administrativas e restaurar as frases do copiloto cabe numa retirada localizada de 14 linhas, com sete inserções. O corte original autoriza a melhoria das portas administrativas. `app/docs/CORTES.md:696`
- **(b) Encerrar.** É a saída prevista pela lei se a redução também bloquear. `CLAUDE.md:280-283`
- **(c) Subir inteira.** Vedado pelo PRINCIPIO. O diff amplia os fatos expostos pelo histórico compartilhado. `CLAUDE.md:166-171`, `app/templates/core/_copiloto.html:141-166`

DECIDIDO PELA LEI CLAUDE.md:231-234,277-281: reduzir ao que cabe no teto | contestavel.

## 2. Censo das portas

Comparação da cópia, que contém as frases antigas, com o diff x_3 fornecido. Identidade Git da candidata [nao verificado].

| Tela ou consumidor | Chamador | Frase nova com x_3? |
|---|---|---|
| DP — Lançar ausência | `app/ponto/views.py:2572,2604` | Sim |
| DP — Editar ausência | `app/ponto/views.py:3015,3047` | Sim |
| DP — Aprovar individual | `app/ponto/views.py:2821,2854` | Formatador presente, mas o serviço recusa por estado, documento e período. `app/ponto/services/ausencia.py:1260-1308` |
| DP — Aprovar lote | `app/ponto/views.py:2396,2409` | Não |
| DP — Editar período | `app/ponto/views.py:2874-2877` | Não |
| DP — Rejeitar/cancelar individual e lote | `app/ponto/views.py:2441,2478,2910,2950` | Não |
| DP — Reverter rejeição | `app/ponto/views.py:2762-2767` | Formatador presente; reabertura explícita sem veto de sobreposição. `app/ponto/services/ausencia.py:1545-1577` |
| Resolver dia — espelho/calendário/chamados | `app/ponto/views.py:3635-3644`, `app/templates/chamados/partials/_resolver_pessoa.html:155` | Sim |
| Copiloto — prévia | `app/core/views_ia.py:959-962` | Sim |
| Copiloto — confirmação | `app/core/views_ia.py:1017-1022` | Sim |
| Copiloto — declaração de falta | `app/core/views_ia.py:796-807` | Sim, indiretamente |
| PWA — Submeter ausência | `app/ponto/views.py:2713-2722` | Não |
| Aplicativo — API | `app/api/views.py:1810-1836` | Não |
| Gestão de Férias — espelhamento | `app/ponto/services/ausencia.py:1646-1664` | Não |
| Chamados — materialização de respostas | `app/chamados/services/materializacao.py:1131,1170` | Não |
| Regularização de retorno — tela e API | `app/ponto/views.py:3448`, `app/api/views.py:2848`, `app/ponto/services/regularizacao.py:116` | Não |

Chamadores operacionais adicionais: `app/ponto/management/commands/marcar_abandono_provisorio.py:104`, `app/ponto/management/commands/rederivar_minutos_h06_comp11.py:171`.

**O caminho indireto:** `_aplicar_declaracao` → `declarar_dia` → `_escrever_falta` → `veredito_celula` → `criar_ausencia`. A recusa volta por `ValueError`, `recusados` e `frase_do_lote`. `app/core/intake.py:92`, `app/ponto/services/declarar_dia.py:186-189,243-248,277-279`, `app/ponto/services/veredito_celula.py:625-631`

O próprio Resolver já distingue sua chamada da declaração interna pelo parâmetro `motivo`, inclusive quando vazio. Basta usar essa distinção existente para conservar a apresentação administrativa. `app/ponto/services/veredito_celula.py:494-499`, `app/ponto/views.py:3634-3638`

**Outro caminho:** o log recebe o texto enriquecido, mas sua ferramenta Haiku devolve contagem por usuário, sem o motivo. A consulta de ausências do copiloto também é preexistente e independente da recusa. `app/core/respostas.py:164-166,199-201`, `app/core/recusa_critica.py:108-129`, `app/api/views_mensageria.py:764-783,1886-1889`

Após a redução, nenhum outro transporte automático dos fatos acrescentados para o histórico compartilhado foi identificado. Exposição por abas antigas, mensagens pendentes ou outros mecanismos do navegador [nao verificado].

## 3. O que o copiloto já revela

- Prévia: tipo e data inicial da outra ausência. `app/ponto/services/checar_ausencia.py:36-38`
- Confirmação: tipo, data inicial e final, quando existente, e orientação para procurar o DP. `app/ponto/services/ausencia.py:599-603,638-642`
- Veto de precedência: também o nome do colaborador. `app/ponto/precedencia.py:550-554`
- Declaração de falta/folga: o texto antigo desse veto já é transportado integralmente. `app/ponto/services/declarar_dia.py:128-132`

A exposição preexistente permanece. `app/templates/core/_copiloto.html:141-188`

## 4. Quanto afeta

Em oito dias, 21 de 2.481 pares IP+navegador estavam associados a múltiplas contas (0,85%). Sete POSTs HTTP 200 do copiloto, quatro contas usuárias e um de quatro pares associado a múltiplas contas (25%). `x_6_medida.txt:1-6`, conforme x_5.

A sonda de permissões relatada em x_2 registra 745 contas ativas, 26 com as permissões examinadas e zero dessas sem `ver_ausencias`. Conferência independente [nao verificado].

Caso nominal col298, #5209 × #5210. `app/docs/CORTES.md:696`. Colaboradores afetados, dias, minutos por competência, exposição consumada e prova de impacto inferior a dez colaboradores [nao verificado]. Aplica-se `CLAUDE.md:251-267`.

## 5. Pedido pronto para o construtor

**PAPEL:** construir  
**OBRA:** RECUSA-DO-ADMIN-DIZ-O-QUE-FAZER — redução final às saídas administrativas.  
**APETITE:** uma passada de retirada, teto de 21 linhas alteradas de produto (+7/−14) e 60 de testes. Nenhuma volta de desenho. `CLAUDE.md:280-281`   [nao verificado]
**BASE:** @H@  
**COPIA:** @W@  
**CASO-DE-ORIGEM:** col298 #5209 × #5210, 28/10 → DP recebe os fatos do veto e como resolver. Copiloto conserva a frase anterior. `app/docs/CORTES.md:696`

**ARQUIVOS:** `app/core/views_ia.py`, `app/ponto/services/checar_ausencia.py`, `app/ponto/services/veredito_celula.py`, `app/ponto/services/ausencia.py`, `app/ponto/tests/test_recusa_diz_o_que_fazer.py`, `app/ponto/tests/test_veredito_view.py`. Os testes da candidata constam do laudo x_2, sua cópia integral [nao verificado].

**leitores:**

- DP — `app/ponto/views.py:2604,2767,2854,3047,3643`
- Copiloto — `app/core/views_ia.py:807,961,1022`
- Histórico — `app/templates/core/_copiloto.html:153-166,175-178`

**escritores:**

- Juízes existentes — `app/ponto/precedencia.py:166,550`, `app/ponto/turnos.py:2946,2980`
- Porta única — `app/ponto/services/ausencia.py:388,793,1260`
- Texto persistido — `app/templates/core/_copiloto.html:142-146`

**decisoes:**

- D-1. Reverter os hunks de `views_ia.py` do x_3. −4/+2. `app/core/views_ia.py:959,1020-1022`
- D-2. Reverter integralmente o hunk de `checar_ausencia.py`. −4/+2. `app/ponto/services/checar_ausencia.py:15,35-40`
- D-3. No Resolver, aplicar o formatador somente quando `motivo is not None`, distinção já documentada entre POST e declaração interna. −1/+1. `app/ponto/services/veredito_celula.py:494-499,630`
- D-4. Retirar o parâmetro `ausencia=None` e o ramo exclusivo da prévia em `mensagem_recusa_admin`, mantendo os atributos da exceção. −5/+2. `app/ponto/services/ausencia.py:78-88` (x_3). Órfão sai pela L-111. `CLAUDE.md:172`

**RED — trecho literal antes → depois; plantar a inversão de cada correção:**

- Prévia: `erros.append(mensagem_recusa_admin(None, usuario, ausencia=conflito))` → `erros.append('ja existe %s em %s.' % (conflito.get_tipo_display(), conflito.data.strftime('%d/%m/%Y')))`. `app/ponto/services/checar_ausencia.py:38`
- Confirmação: `'Nao lancou: %s' % msg` → `'Nao lancou: %s' % e`. `app/core/views_ia.py:1022`
- Declaração: `erros.append('ausencia: %s' % mensagem_recusa_admin(e, autor))` → `erros.append('ausencia: %s' % (mensagem_recusa_admin(e, autor) if motivo is not None else e))`. `app/ponto/services/veredito_celula.py:630`
- Cobrar as três frases antigas literais pela porta do copiloto, inclusive veto surgido após a prévia. Conservar o RED positivo da criação, edição e Resolver administrativo. `app/core/urls.py:18`, `app/ponto/views.py:3635-3644`

**perguntas de lei:** 0. `CLAUDE.md:197-206,231-234`

**PROIBIDO:** nova consulta de sobreposição, juiz, predicado de negócio, mudança de permissão, estado, código HTTP, contadores, histórico do copiloto ou arquivo fora da lista. `CLAUDE.md:10-12,30-31`, `app/docs/LEIS.md:60`

**ENTREGA:** relato com decisões, contagem do diff, REDs, prova do caso de origem, censo e pendências. Pouso condicionado à bateria verde e revisão obrigatória. `CLAUDE.md:40-42,62-70,166-177` [nao verificado]

LEI-AKITA: origem=`app/ponto/services/ausencia.py:519`, testemunha=`app/ponto/precedencia.py:166`, RED=três recusas do copiloto e telas administrativas, quem-mais-le=censo acima, juizes novos=0, padrao=Single Source of Truth. `app/docs/GLOSSARIO.md:11`

## 27/12 11:29 · sessao 07e27a1532be · COPILOTO-CONVERSA-POR-SESSAO · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 11 | proximo: registrar o corte e preparar o brief | onde: CLAUDE.md:211-215 [nao verificado]
ITENS: 1 verde | 2 verde | 3 verde | proibido verde | pronto verde [nao verificado]

**DIVERGENCIA**

Nenhuma regra viva contrariada fora das autorizacoes expressas do corte (CLAUDE.md:211-215).

**OBSERVACAO**

1. **Item (1).** Cura na origem, eliminando os escritores e leitores de `hxIaFio` e `hxIaAberto`. A limpeza precisa anteceder o `if(!b||!p)return`, para alcancar quem usa somente Pautas. A preferencia de posicao tem chave independente. Conforme LEI-AKITA 1 (CLAUDE.md:11-14; app/templates/core/_copiloto.html:135-157,584-611).
2. **Item (2).** A confirmacao de `proposta_ia` passa exclusivamente por `ia_perguntar`. O botao de lote tem porta independente, recebe referencias diretamente e esta abrangido pelo aceite (3). A proposta tem validade de 10 minutos (app/core/views_ia.py:93-127,893-903; app/chamados/views_cobrar.py:264-337).
3. **Intake.** Proposta pendente e acao incompleta podem coexistir quando outro assunto produz uma proposta de lote. Descartar somente `PROPOSTA_NA_SESSAO`, preservar `INTAKE_NA_SESSAO` e devolver seu lembrete. O HAIKU-CIRURGICO exige essa continuidade (app/core/views_ia.py:473-477,907-944; app/docs/TICKETS.md:1101).
4. **Limite do aviso.** Ele cobre a primeira resposta perdida. Se uma resposta anterior chegou e a proposta seguinte se perdeu na rede, o aviso ja sera verdadeiro. O mesmo vale apos encerrar pelo icone. A outra aba sem resposta recebida fica sujeita a recusa do item (2). Sao limites do desenho autorizado, a explicitar no brief (app/core/views_ia.py:154-156,893-903; app/templates/core/_copiloto.html:182-205).
5. **Voltar pelo navegador.** Pela letra de (1), a navegacao de volta deve comecar vazia, inclusive na restauracao por BFCache. O aceite (3) descreve a pagina deixada aberta. A casa ja possui teste para `pageshow` com `persisted=true`. Cabe incluir esse caso na PROVA (app/core/tests/test_tela_do_colab_navegador_chromium.py:168-175).
6. **Item (3).** Conforme o PRINCIPIO e a LEI-AKITA 6 por excecao expressa e exclusiva desta obra. O corte aceita os riscos enumerados e manda registra-los. Achados novos continuam sujeitos ao portao normal. A leitura final continua devida quando exigida (CLAUDE.md:25-26,166-178,211-215).
7. **Proibido.** Compativel com a guarda central do RBAC, os escritores existentes e o include das Pautas. O aviso de resposta recebida cabe na porta existente (app/docs/CORTES.md:650; app/core/views_ia.py:159-190,881-903; CLAUDE.md:27-32).
8. **Pronto.** Caso de origem e BACKLOG atendem ao contrato. Registrar a reabertura antes da vaga e manter os demais portoes, inclusive smoke das duas cascas (CLAUDE.md:46-49,175-178; app/docs/LEIS.md:68,101; .claude/skills/front-ui/SKILL.md:15-17).
9. **Reabertura.** Sim. O teto anterior vinculava o LACO. Ronald pode reabrir por corte literal, renovar o teto, dispensar expressamente a barreira de impacto e determinar encerramento sem novo LACO. As demais perguntas da ENTRADA continuam devidas (CLAUDE.md:211-215,231-234,255-283).
10. **A VEZ.** Compativel com a precedencia vigente e as vagas ja reservadas. A RECUSA pode seguir pela reducao indicada em x_3, preservando sua mensagem atual no copiloto. A espera registrada no BACKLOG foi expressamente superada pelo novo corte (app/docs/CORTES.md:696,971-975,2526-2529; app/docs/BACKLOG.md:3076).
11. **PROVA.** A alteracao dos testes esta expressamente autorizada. Acrescentar somente o aviso aos pedidos de confirmacao, preservando as assercoes de escrita, recusa, validade e trilha. Vale a anti-vacuidade (CLAUDE.md:23-24,31-32; app/docs/CONDUTAS.md:22-29).

**Testes que enviam o sim pela porta, encontrados em nove arquivos** [nao verificado]

- app/core/tests/test_ia_escreve_com_sim.py:166
- app/core/tests/test_ia_escala_com_sim.py:92
- app/core/tests/test_ia_declarar_dia.py:159
- app/core/tests/test_ia_intake.py:85
- app/core/tests/test_haiku_cirurgico.py:73
- app/core/tests/test_ia_cobrar.py:126
- app/chamados/tests/test_fila_validar_lote.py:488
- app/ponto/tests/test_aviso_abono_dia_trabalhado.py:49
- app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:475

**NAO VERIFICADO**

- Ocorrencias consumadas de exposicao, impacto efetivo em producao e preservacao da candidata anterior [nao verificado].
- Cortes posteriores aos presentes na copia, fila e vagas efetivamente vivas em 27/12 [nao verificado].
- Comportamento real do BFCache, cumprimento do teto de 40 linhas e resultados dos futuros testes e portoes [nao verificado]. [nao verificado]

## 27/12 11:27 · sessao bb01d6199e43 · GESTAO-DE-CAMPO-PAGINA-UNICA · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 12 | proximo: registrar o aval, atualizar a F2 e preparar o comboio | onde: CLAUDE.md:214 [nao verificado]
ITENS: 1 verde | 2 verde | 3 verde | proibido verde | pronto verde [nao verificado]

**DIVERGENCIA**

Nenhuma. O corte literal do Ronald vale nos limites expressamente autorizados. CLAUDE.md:211-215.

**OBSERVACAO**

1. **Item (1), aceite.** A LEI-AKITA 6 manda curar imediatamente o bug provado, e o PRINCIPIO inclui bug no caminho e Pronto descumprido entre os bloqueios. O x_1 dispensa expressamente esses dois achados, exclusivamente nesta obra, inclusive na leitura final. CLAUDE.md:24-25,166-171,214.
2. O aceite também alcança a contagem incorreta de B5, anteriormente excluída pelo x_4, e emenda expressamente o Pronto do x_2. Os demais critérios continuam exigíveis. app/docs/CORTES.md:2227,2663.
3. **B5:** existe a gravação legítima da troca de supervisor. O defeito descrito é a ausência da notificação que atualiza o Histórico. Não há evidência fornecida de gravação errada, dinheiro afetado ou ato irreversível. app/templates/colaboradores/partials/_gaveta_posto_script.html:154,166,215-230,243.
4. **B6:** o temporizador alcança uma raiz nula antes da requisição de busca, que é de leitura. Não há gravação decorrente do defeito descrito. app/templates/colaboradores/partials/_gaveta_posto_script.html:70-76,298; app/colaboradores/views.py:738-758.
5. **Item (2), F2.** A ampliação e a alteração da gaveta do posto estão expressamente autorizadas. Permanece o teto de um pouso e duas voltas. app/docs/CORTES.md:2631-2632; CLAUDE.md:277-281.
6. A ENTRADA-DE-OBRA permanece exigível, com a exceção expressa da pergunta (2) por pedido de produto. O contrato e o censo devem incorporar B5 e B6 antes do construtor. CLAUDE.md:255-281; app/docs/CORTES.md:2620; .claude/skills/fila-e-dossie/SKILL.md:32-35.
7. A F2 pode construir em cópia sobre a página ainda não pousada, por autorização expressa. Deve respeitar o encadeamento dos arquivos comuns e preservar a árvore em prova. app/docs/CORTES.md:2529,2631; .claude/skills/raias-e-pouso/SKILL.md:36-45.
8. **Item (3), teto.** A terceira volta já era a última, sem LACO. A resposta ao PAREI permite prosseguir com os dois achados aceitos. app/docs/CORTES.md:2662-2663; app/docs/BACKLOG.md:3069.
9. **Comboio.** O merge separado da mão única é admissível, preservadas a certificação da árvore, a bateria e a leitura final. .claude/skills/raias-e-pouso/SKILL.md:41-49; .claude/skills/paradas-e-avais/SKILL.md:27-28.
10. **Proibido.** Compatível com o escopo literal. Permanecem as demais proibições dos avais anteriores e a parada da F2 caso a página encerre sem pousar. CLAUDE.md:31-32; app/docs/CORTES.md:2631-2632,2665.
11. **Pronto.** Registrar `RESPONDIDA por CAMPO-SOBE-ASSIM-2712-1045`, atualizar pedido e BACKLOG da F2 e manter as provas anteriores. O smoke pessoal já foi dispensado como bloqueio. .claude/skills/paradas-e-avais/SKILL.md:53-54; app/docs/CORTES.md:2227,2633.
12. **Demais cortes.** Nenhuma emenda adicional identificada. Permanece a espera relacionada à SMOKE-NAVEGADOR-NAO-FECHA e a precedência da lista F2, espera visível e PDF V2 para construir a F2. app/docs/CORTES.md:2631,2639,2669,2659; app/docs/BACKLOG.md:3072.

**NAO VERIFICADO**

- Identidade e conteúdo de `45d8f85dd` e `refs/rescaldo/gestao-campo-l8b`, execução dos casos de origem e ausência efetiva de impacto em produção. [nao verificado]
- Registro dos dois achados de fila F1/F2 do x_5, correção da expectativa `Ana`/`ANA` e cumprimento dos portões de prova e pouso. [nao verificado] [nao verificado]
- Situação atual das dependências, vagas, bateria e eventual corte posterior à cópia. [nao verificado]

## 27/12 11:27 · sessao 80111b596d37 · CENTRAL-DE-ACAO-LISTA-F2 · construtor · origem=Code

RESUMO: verde | proximo: Code executar suite e certificar RED-CERTO [nao verificado] | onde: app/chamados/tests/test_lista_resolver_lavrada.py:159

- **T-1** — Duas respostas da mesma pessoa, publicadas juntas. Mutante `min(ultima.values())` troca a pergunta do último chamado e deve falhar em `test_lista_resolver_lavrada.py:171`. [nao verificado]
- **T-2** — Último chamado recebe a resposta mais antiga. `test_lista_resolver_lavrada.py:163`.
- **T-3** — Terceiro chamado exige ambos os campos vazios. `test_lista_resolver_lavrada.py:173`.
- **T-4** — Reutilizados os ajudantes e horários da Cena. `test_lista_resolver_lavrada.py:159`.
- **T-5** — Remover `lidas=lidas` deve produzir `(None, None)` e falhar em `test_lista_resolver_lavrada.py:183`.
- **T-6** — Alterar a origem do assunto para `None` deve expor o marcador e falhar em `test_lista_resolver_lavrada.py:240`.
- **T-7** — Remover a comparação do carimbo integral deve omitir a diferença esperada e falhar em `test_reconstruir_lista_resolver.py:146`. Carimbo correto conferido na linha 149.

**Diff:** 44 inserções, zero exclusões, dois arquivos autorizados. AST válido e `git diff --check` limpo.

**[nao verificado]** Suite e RED dos quatro mutantes, reservados ao Code e ao verificador. [nao verificado]

LEI-AKITA: padrao=Single Source of Truth | autoridade=app/chamados/services/resolver.py:209 | cobertura=app/chamados/tests/test_lista_resolver_lavrada.py:159

## 27/12 11:26 · sessao 655f55ff2e90 · PAINEL-APROVA-COM-CONFIRMACAO · construtor · origem=Code

RESUMO: achado | proximo: Code conferir suíte e mutante | onde: app/ponto/tests/test_painel_aprova_com_confirmacao.py:144

- T-1. Confirmação construída com o alvo relido pelo PK. `app/ponto/tests/test_lost_update_ausencia_c13.py:46`
- T-2. Mesma releitura, preservadas as verificações existentes. `app/ponto/tests/test_lost_update_ausencia_c15.py:36`
- T-3. Ausência exclusiva do leitor, com documento e sem filhas. Preservados os demais casos e as três conferências. `app/ponto/tests/test_painel_aprova_com_confirmacao.py:141-153`

**Diff:** 3 arquivos, +4/-3 linhas. `git diff --check` limpo.

**RED e mutantes:**

- T-1/T-2: restaurar a chamada com `alvo` em memória reproduz os três vermelhos apresentados em x_1.
- T-3: remover a condição de permissão em `app/ponto/views.py:2098` deve derrubar `gate.assert_not_called()` em `app/ponto/tests/test_painel_aprova_com_confirmacao.py:153`.

Execução da suíte e dos mutantes [nao verificado], conforme o brief. [nao verificado]

LEI-AKITA: origem=app/ponto/tests/test_lost_update_ausencia_c13.py:46, testemunha=app/ponto/services/ausencia.py:966, RED=x_1 e app/ponto/tests/test_painel_aprova_com_confirmacao.py:153, quem-mais-le=app/ponto/views.py:2098,2807 e app/ponto/tests/test_lost_update_ausencia_c16.py:76, juizes novos=0, padrao=Single Source of Truth.

## 27/12 10:38 · sessao cb7c6e8aa092 · CENTRAL-DE-ACAO-LISTA-F3 · construtor · origem=Code

RESUMO: achado | proximo: Code certificar RED-CERTO e declarar a casa do comando | onde: app/chamados/services/lista_resolver_lavrada.py:421

## Entrega — bloco 1 de 4

Implementação na cópia solicitada, sobre `e87dda4bc4bf844c51328bfc20bf11da1d117cf1`.

### Decisões

- **D-1** — Emissão, falha, consumo e retenção na porta proprietária das duas entidades. `app/core/portas.py:249-250`, `app/chamados/services/lista_resolver_lavrada.py:321`.
- **D-2** — Cinco novos escopos, referências escalares e restrições correspondentes. `app/chamados/models.py:5748,5816`.
- **D-3** — Horizonte do relógio, sequência, última comparação observada e registro agregado reservados para o B4. `app/chamados/models.py:5768-5804`.
- **D-4** — UUID fornecido pelo chamador, INSERT idempotente, dois savepoints e registro das duas possíveis falhas. `app/chamados/services/lista_resolver_lavrada.py:321-346`.
- **D-5** — Produtor independente da advisory, da montagem e de callbacks pós-commit. `app/chamados/services/lista_resolver_lavrada.py:321-346`.
- **D-6** — Fotografia `REPEATABLE READ`, relógio recebido e invalidação do catálogo nas duas extremidades. `app/chamados/services/lista_resolver_lavrada.py:240-252`.
- **D-7** — Seleções de 500 avisos, agrupamento de identidades e orçamento de 45 segundos, com timeout SQL e guarda antes do commit. Duração efetiva [nao verificado]. `app/chamados/services/lista_resolver_lavrada.py:26-29,430-446`.
- **D-8** — Tentativa contabilizada após rollback da publicação. Ocorrências anteriormente falhas passam a ser selecionadas individualmente, atingindo estado de falha na quinta tentativa. `app/chamados/services/lista_resolver_lavrada.py:401-414`.
- **D-9** — Retenção de sete dias pela data de confirmação. `app/chamados/services/lista_resolver_lavrada.py:416-418`.
- **D-10** — Censo dos escritores, prova de idempotência, matriz estrutural e inventário pessoal atualizados. `app/core/tests/test_contract_escritores_estado.py:28-38`, `app/chamados/tests/test_porta_chamado_e3.py:44`, `app/core/contratos_estruturais.py:505-510`, `bin/sombra_regras_pessoais.py:187-192`.
- **D-11** — Reutilização da trava, fechamento dos alcances, fonte, comparação, persistência e controle da F2. `app/chamados/services/lista_resolver_lavrada.py:33,66,255-277`.
- **D-12** — Confirmação exclusivamente dos IDs selecionados, dentro da mesma transação da publicação. `app/chamados/services/lista_resolver_lavrada.py:433-446`.
- **D-13** — Limite inicial de **500 pessoas** após fechamento dos alcances. Corresponde a até dez lotes de 50 pessoas da fonte e acompanha o limite inicial de avisos. Acima disso, ou no escopo frota, usa-se a publicação integral. Vazão [nao verificado]. `app/chamados/services/lista_resolver_lavrada.py:25-28,358,398`.
- **D-14** — Comando manual, simulação padrão e aplicação por `--apply`. `app/chamados/management/commands/consumir_avisos_resolver.py:11-26`.

## RED-CERTO

Os doze REDs estão escritos. A BASE carece das portas de emissão e consumo, portanto sua ausência impede alcançar as asserções comportamentais. Execução efetiva do RED na BASE [nao verificado].

| RED | Asserção esperada | Teste | [nao verificado]
|---|---|---|
| R-1 | Três emissões, duas identidades UUID. | `app/chamados/tests/test_porta_chamado_e3.py:44` |
| R-2 | Aviso presente dentro da transação. Fato e aviso ausentes após rollback. | `app/chamados/tests/test_avisos_resolver.py:52` |
| R-3 | Fato confirmado e aviso em `falha`. | `app/chamados/tests/test_avisos_resolver.py:69` |
| R-4 | Fato confirmado, duas operações registradas com SQLSTATE `22012`. | `app/chamados/tests/test_avisos_resolver.py:77` |
| R-5 | Uma chamada à fonte, três UUIDs confirmados e repetição idempotente. | `app/chamados/tests/test_avisos_resolver.py:87` |
| R-6 | Primeiro aviso confirmado. Excedente da seleção e aviso concorrente pendentes. | `app/chamados/tests/test_avisos_resolver.py:104` |
| R-7 | Retorno de ocupação na conexão reaproveitada e na concorrente. Aviso pendente. | `app/chamados/tests/test_avisos_resolver.py:128` |
| R-8 | Fotografia anterior íntegra, tentativa contabilizada e publicação correta no retry. | `app/chamados/tests/test_avisos_resolver.py:135` |
| R-9 | Ocorrência problemática em falha após cinco tentativas. Saudável confirmada. | `app/chamados/tests/test_avisos_resolver.py:160` |
| R-10 | Confirmação antiga excluída. Confirmação recente, falha, pendente e controle preservados. | `app/chamados/tests/test_avisos_resolver.py:176` |
| R-11 | Publicação no segundo schema enquanto o primeiro mantém sua trava e sua fotografia. | `app/chamados/tests/test_avisos_resolver.py:191` |
| R-12 | Catálogo atualizado dentro da nova fotografia e cache invalidado ao sair. | `app/chamados/tests/test_avisos_resolver.py:228` |

## Defeitos a plantar pelo Code

| RED | Trecho atual → mutação proposta |
|---|---|
| R-1 | `chave_evento=chave_evento` → `chave_evento=uuid4()`, importando `uuid4`. `app/chamados/services/lista_resolver_lavrada.py:325` |
| R-2 | `AvisoResolver.objects.bulk_create([aviso], ignore_conflicts=True)` → `transaction.on_commit(lambda: AvisoResolver.objects.bulk_create([aviso], ignore_conflicts=True))`. `app/chamados/services/lista_resolver_lavrada.py:333` |
| R-3 | Remover o primeiro `with transaction.atomic():` e desindentar o INSERT. Segundo mutante, substituir o segundo bloco de INSERT por `return`. `app/chamados/services/lista_resolver_lavrada.py:332-344` |
| R-4 | `registrar_engolido(__name__, 'sinal_aviso', causa, evento=chave_evento)` → `return`. `app/chamados/services/lista_resolver_lavrada.py:346` |
| R-5 | Substituir `pessoas = _pessoas_dos_avisos(avisos, agora)` e a publicação subsequente por um laço `for aviso in avisos:` que chama `_pessoas_dos_avisos([aviso], agora)` e publica a cada iteração. `app/chamados/services/lista_resolver_lavrada.py:439-441` |
| R-6 | `AvisoResolver.objects.filter(pk__in=ids).update(` → `AvisoResolver.objects.filter(colaborador_id__in=pessoas, aviso_estado='pendente').update(`. `app/chamados/services/lista_resolver_lavrada.py:443` |
| R-7 | No ramo `if not pegou:`, inserir antes de `return None` a atualização `AvisoResolver.objects.filter(aviso_estado='pendente').update(aviso_estado='confirmado', aviso_confirmado_em=agora)`. `app/chamados/services/lista_resolver_lavrada.py:428-429` |
| R-8 | Mover o bloco `if aplicar:` com a confirmação para antes de `_publicar_fotografia(agora=agora, pessoas=pessoas, integral=integral, aplicar=aplicar)`. O teste observa o estado dentro da publicação antes de provocar o rollback. `app/chamados/services/lista_resolver_lavrada.py:441-444` |
| R-9 | `return candidatos[:1]` → `return []`. `app/chamados/services/lista_resolver_lavrada.py:405` |
| R-10 | `aviso_confirmado_em__lte=agora - timedelta(days=7)` → `criado_em__lte=agora - timedelta(days=7)`. `app/chamados/services/lista_resolver_lavrada.py:418` |
| R-11 | `chave = (CHAVE_TRAVA_LISTA, cursor.fetchone()[0])` → `chave = (CHAVE_TRAVA_LISTA, 0)`. `app/chamados/services/lista_resolver_lavrada.py:38` |
| R-12 | Substituir `invalidar_cache()` por `pass`, separadamente na entrada e na saída da fotografia. `app/chamados/services/lista_resolver_lavrada.py:249-252` |

Provas adicionais para as restrições dos novos escopos, promoção para reconstrução integral e registro de comparação. `app/chamados/tests/test_avisos_resolver.py:248-270`.

**Queda efetiva dos mutantes [nao verificado].**

## Migration

DDL esperado para `chamados_avisoresolver`, por leitura de `app/chamados/migrations/0064_avisos_resolver.py:8-69`.

- `ALTER TABLE ... ALTER COLUMN escopo TYPE varchar(16)`.
- `ADD COLUMN` de três referências/sequências `bigint`, uma sequência adicional `bigint`, horizonte `timestamp with time zone` e resultado `jsonb`, todos anuláveis.
- Substituição das três restrições de identidade, escopo e erro.
- `CREATE UNIQUE INDEX aviso_resolver_comparacao` sobre `comparacao_sequencia`, condicionado ao estado `comparacao`.

A migration exige trava `ACCESS EXCLUSIVE` na tabela de avisos durante o DDL. A duração da trava e o SQL efetivamente emitido pelo Django estão [nao verificado].

## Contagem do diff

| Grupo | Adições | Remoções |
|---|---:|---:|
| Produção e declarações | 401 | 61 |
| Testes comportamentais | 280 | 0 | [nao verificado]
| **Total** | **681** | **61** |

Nove arquivos alterados ou criados. Contagem obtida por `git diff --numstat` e pelas linhas dos três arquivos novos.

## Achado para a sessão

O comando novo precisa de declaração pela sessão. O selo B6.1 exige que todo comando pertença à grade ou a `FORA_DE_PIPELINE`. A edição de `config/crons.py` está reservada à sessão pelo brief. `app/chamados/tests/test_contract_crons.py:238-246`, `app/config/crons.py:843`.

## Conferência e pendências

- AST dos nove arquivos conferida.
- Quatro restrições da migration conferidas contra as expressões do modelo.
- Censo estático P13 dos seis campos ativos e quatro reservados conferido. `app/core/tests/test_contract_escritores_estado.py:28-38`.
- A declaração automática de idempotência agora alcança o novo R-1. A vinculação automática conjunta das provas anteriores da F2 permanece na fila indicada pelo verificador. `app/core/contratos_estruturais.py:505-510`.
- Suíte, execução dos REDs, mutantes, migration, concorrência efetiva e desempenho [nao verificado]. [nao verificado]

**LEI-AKITA:** origem=app/chamados/services/lista_resolver_lavrada.py:321, testemunha=app/chamados/services/resolver.py:121, RED=app/chamados/tests/test_avisos_resolver.py:52 e app/chamados/tests/test_porta_chamado_e3.py:44, quem-mais-le=app/chamados/services/lista_resolver_lavrada.py:255, juizes novos=0, padrao=Single Source of Truth.

## 27/12 10:24 · sessao 667e4a2f13b7 · CENTRAL-DE-ACAO-LISTA · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED-CERTO, mutantes e suite, seguido do verificador | onde: app/chamados/services/resolver.py:184

Construção da última volta entregue sobre o HEAD `5f53bd00a63bec7d20730e5b2726a2a9dee5e5e2`, dentro dos sete arquivos autorizados. Teto respeitado.

## Decisões

| Decisão | Implementação |
|---|---|
| D-1 | A partição recolhe os instantes pelo juiz existente, inclusive com vitalidade confirmada. `app/chamados/services/raiox.py:151-167` |
| D-2 | A composição usa o instante recolhido e exclui perguntas lidas sem resposta. `app/chamados/services/resolver.py:184-195` |
| D-3 | Lista e gaveta usam seus respectivos dicionários. `app/chamados/views_resolver.py:250-268`, `app/chamados/services/resolver.py:246-269` |
| D-4 | Espera limitada a zero dia. `app/chamados/services/resolver.py:232` |
| D-5 | Os três caminhos de continuação carregam os IDs seguintes na ordem capturada. `app/templates/chamados/partials/_js_resolver.html:291,323,488,711` |
| D-6 | A primeira pessoa restante, se estiver gravando, gera o aviso existente. `app/templates/chamados/partials/_js_resolver.html:343-352` |
| D-7 | O fim é apresentado quando nenhum ID seguinte permanece na lista. `app/templates/chamados/partials/_js_resolver.html:343-358` |
| D-8 | Testes de intercalação temporal, gaveta, meia-noite, compatibilidade e consultas. `app/chamados/tests/test_resolver_lista_autoridades.py:89,132` |
| D-9 | Teste das duas decisões pendentes nas duas cascas. `app/core/tests/test_smoke_resolver_lista.py:372` |
| D-10 | As duas leituras iniciais toleram ausência da lista. `app/templates/chamados/partials/_js_resolver.html:25,27` |

## REDs esperados na base

Previsão por leitura estática. Execução dos REDs [nao verificado].

| Caso | Asserção que deve cair |
|---|---|
| Primeira resposta antes da partição | Resolver deve mostrar `Sim`, instante da resposta e espera zero. `app/chamados/tests/test_resolver_lista_autoridades.py:128` |
| Primeira resposta seguida de recusa depois da partição | A mesma asserção deve preservar a resposta lida. `app/chamados/tests/test_resolver_lista_autoridades.py:128` |
| Recusa antes da partição | Cobrar deve mostrar traço, instante `None` e dois dias. `app/chamados/tests/test_resolver_lista_autoridades.py:128` |
| Primeira resposta na gaveta | A mesma asserção de Resolver, pela porta da gaveta. `app/chamados/tests/test_resolver_lista_autoridades.py:123-128` |
| Meia-noite | Deve mostrar a resposta com zero dia. `app/chamados/tests/test_resolver_lista_autoridades.py:128` |
| Créditos com `lidas` | A base carece do parâmetro. Na implementação, o dicionário e a igualdade dos retornos são cobrados explicitamente. `app/chamados/tests/test_resolver_lista_autoridades.py:146-151` |
| Duas decisões e falha da navegação | Deve abrir C com a mensagem do ato de A. `app/core/tests/test_smoke_resolver_lista.py:427` |

Casos de proteção que, pela leitura, podem passar na base e devem permanecer:

- Resposta somente depois da partição, preservando Cobrar. `app/chamados/tests/test_resolver_lista_autoridades.py:128`
- B ainda gravando, com aviso para aguardar. `app/core/tests/test_smoke_resolver_lista.py:413`
- A e B removidas, com fim efetivo da lista. `app/core/tests/test_smoke_resolver_lista.py:431-433`

D-10 reaproveita os dois vermelhos comprovados no anexo x_3. `app/chamados/tests/test_resolver_decide.py:1279,1398`

## Defeitos a plantar

Cada alteração abaixo é um mutante independente. A morte efetiva dos mutantes [nao verificado].

| Decisão | Antes → depois para plantar | Testemunha |
|---|---|---|
| D-1 | `lidas[p[5]] = p[3] if respondeu else None` → `lidas[p[5]] = p[3]`. `app/chamados/services/raiox.py:167` | Pergunta com carimbo e texto branco deve constar como `None`. `app/chamados/tests/test_resolver_lista_autoridades.py:150` |
| D-2, ignorar leitura | `instante = lidas.get(p.pk, agora) if lidas is not None else agora` → `instante = agora`. `app/chamados/services/resolver.py:192` | Primeira resposta anterior à partição. `app/chamados/tests/test_resolver_lista_autoridades.py:128` |
| D-2, permitir pergunta lida sem resposta | `if instante is None: continue` → `if instante is None: instante = agora`. `app/chamados/services/resolver.py:193-194` | Recusa antes da partição. `app/chamados/tests/test_resolver_lista_autoridades.py:128` |
| D-2, horizonte errado | `agora=max(agora, instante)` → `agora=agora`. `app/chamados/services/resolver.py:195` | Primeira resposta posterior ao início da página. `app/chamados/tests/test_resolver_lista_autoridades.py:128` |
| D-3, lista | Retirar `, lidas=lidas` da chamada de `com_resposta`. `app/chamados/views_resolver.py:268` | Primeira resposta na lista. `app/chamados/tests/test_resolver_lista_autoridades.py:128` |
| D-3, gaveta | Retirar `, lidas=lidas` da chamada de `com_resposta`. `app/chamados/services/resolver.py:269` | Subcaso `gaveta`. `app/chamados/tests/test_resolver_lista_autoridades.py:123-128` |
| D-4 | `max(0, (hoje - (timezone.localdate(desde) if c['chamado'] else desde)).days)` → `(hoje - (timezone.localdate(desde) if c['chamado'] else desde)).days`. `app/chamados/services/resolver.py:232` | Subcaso `meia_noite`, espera zero. `app/chamados/tests/test_resolver_lista_autoridades.py:128` |
| D-5 | Na continuação, `avancar(seguintes, aviso, secao)` → `avancar(seguintes.slice(0, 1), aviso, secao)`. `app/templates/chamados/partials/_js_resolver.html:340` | C deve abrir depois da remoção de B. `app/core/tests/test_smoke_resolver_lista.py:427` |
| D-6 | `const proxima = proximaPessoa(seguintes)` → `const proxima = proximaPessoa(seguintes.filter(id => !gravando.has(id)))`. `app/templates/chamados/partials/_js_resolver.html:343` | Deve aguardar B. `app/core/tests/test_smoke_resolver_lista.py:413` |
| D-7 | `if (proxima?.hasAttribute('data-pessoa'))` → `if (proxima?.hasAttribute('data-pessoa') && seguintes[0] === proxima.dataset.pessoa)`. `app/templates/chamados/partials/_js_resolver.html:344` | C permanece na lista, com abertura obrigatória. `app/core/tests/test_smoke_resolver_lista.py:427-429` |
| D-10 | Retirar independentemente o `?` de cada `telaLista()?.querySelector`, restaurando `telaLista().querySelector`. `app/templates/chamados/partials/_js_resolver.html:25,27` | Os dois testes existentes da gaveta isolada. `app/chamados/tests/test_resolver_decide.py:1279,1398` |

A igualdade da quantidade de consultas é cobrada no teste D-8 tanto para os leitores quanto para a página. `app/chamados/tests/test_resolver_lista_autoridades.py:143-159`

## Quem mais lê

- Painel e sininho. `app/chamados/services/painel.py:230`, `app/core/context_processors.py:90`
- Ficha e arquivamento. `app/colaboradores/services/ficha.py:155`, `app/chamados/views_arquivar.py:137`, `app/chamados/management/commands/arquivar_prescritos.py:50`
- Cobrança, fila e localização na fila. `app/chamados/views_cobrar.py:85`, `app/chamados/services/fila.py:55`, `app/chamados/services/na_fila.py:19`
- Juízes e mensageria. `app/chamados/juizes.py:1837`, `app/api/views_mensageria.py:408,466,1168`
- Medição do passivo com vitalidade confirmada. `app/chamados/management/commands/medir_passivo_slot_celula.py:206`
- Rótulo e botão Próxima pessoa. `app/templates/chamados/partials/_js_resolver.html:680,711`

## Teto

Contagem do diff por linhas adicionadas e removidas.

| Arquivo | + | − |
|---|---:|---:|
| `app/chamados/services/raiox.py:65` | 8 | 5 |
| `app/chamados/services/verbos.py:30` | 2 | 2 |
| `app/chamados/services/resolver.py:184` | 13 | 9 |
| `app/chamados/views_resolver.py:250` | 3 | 3 |
| `app/templates/chamados/partials/_js_resolver.html:25` | 19 | 26 |
| **Produção — teto 45** | **45** | **45** |
| `app/chamados/tests/test_resolver_lista_autoridades.py:89` | 73 | 1 |
| `app/core/tests/test_smoke_resolver_lista.py:372` | 69 | 0 |
| **Testes — teto 150** | **142** | **1** | [nao verificado]

## Verificação pendente

AST dos seis arquivos Python e `git diff --check` conferidos.

REDs executados, mutantes, quantidade efetiva de consultas, navegador, recuperação dos dois testes de x_3, suite e certificação final [nao verificado]. [nao verificado]

LEI-AKITA: origem=app/chamados/services/raiox.py:163 e app/templates/chamados/partials/_js_resolver.html:337, testemunha=app/chamados/juizes.py:1769 e app/chamados/models.py:5157, RED=app/chamados/tests/test_resolver_lista_autoridades.py:89,132 e app/core/tests/test_smoke_resolver_lista.py:372, quem-mais-le=censo acima, juizes novos=0, padrao=Single Source of Truth.

## 27/12 10:23 · sessao ac78e5530c49 · COPILOTO-CONVERSA-POR-SESSAO · leitura · origem=Code

RESUMO: achado | proximo: encerrar sem pouso e guardar a candidata | onde: app/templates/core/_copiloto.html:149-172
DECISAO: encerrar | bloqueiam: B1, B2, B3, B4, B5, B6 | fila: F1, F2, F3, F4 | lei: CLAUDE.md:166-171,231-234,277-283

## 1. Mesma classe

| x_3 | Mesma classe? | Trechos literais dos laudos |
|---|---|---|
| B1 | Sim, x_2 B1 | x_2: “A aba antiga ainda pode expor texto de outra conta”. x_3: “O texto de A permanece no DOM.” (`app/templates/core/_copiloto.html:166-172`) |
| B2 | Sim, x_2 B2 | x_2: “Respostas pendentes do botão de validação escapam de C-8”. x_3: “A conferência também pode envelhecer”. (`app/templates/core/_copiloto.html:156-164,265,288`) |
| B3 | Sim, x_2 B3 | x_2: “A própria invalidação pode destruir uma conversa válida”. x_3: “A destruição mudou de lugar”. (`app/templates/core/_copiloto.html:149-151`) |
| B4 | Sim, x_2 B3 | x_2: “A perda do DOM e da resposta pendente é consequência da volta atual.” x_3: “Perda de resposta e indisponibilidade do painel.” (`app/templates/core/_copiloto.html:219-221`) |
| B5 | Sim quanto à ação vencida, x_2 B2. Não quanto à nova perda de confirmação após escrita | x_2: “exposição residual de texto e ação de outra sessão.” x_3: “O lote pode ser executado e ficar sem confirmação, com o botão travado.” (`app/templates/core/_copiloto.html:283-293`) |
| B6 | Não | x_2: “O arquivo novo de testes tem 182 linhas, acima do teto original de 130.” x_3: “Entrega contratual incompleta e teto integral.” O excesso já fora registrado, mas ainda não era bloqueio. (`app/core/tests/test_copiloto_conversa_por_sessao.py:290`) |

O gatilho por classe disparou. Também disparou por arquivo e aumento da contagem, de três para seis bloqueios. `CLAUDE.md:216-227`

## 2. Quanto afeta

| Medida dos oito dias | Resultado |
|---|---:|
| Pares IP+navegador | 2.481 |
| Pares associados a múltiplas contas | 21 (0,85%) |
| POSTs do copiloto com HTTP 200 | 7 |
| Contas usuárias do copiloto | 4 |
| Pares usuários do copiloto associados a múltiplas contas | 1 de 4 |
| Linhas não lidas | 3 |

Fonte de todos os números: `x_6_medida.txt:1-6`.

- Quantidade de contas de gestão que efetivamente trocaram de dono no mesmo navegador físico: [nao verificado].
- Quantidade de navegadores com conversa guardada: [nao verificado].
- Caso consumado de exposição entre contas: [nao verificado].
- Colaboradores afetados, dias e minutos por competência: [nao verificado].

A associação IP+navegador demonstra possibilidade de compartilhamento. A condição para reduzir automaticamente por impacto inferior a dez colaboradores permanece sem prova. `x_6_medida.txt:6`, `CLAUDE.md:250-267`

## 3. Antes, depois e produtor real

A comparação abaixo usa o lado removido de x_5 como referência anterior à obra. A identidade desse lado com a main `64a3328cf` permanece [nao verificado], pois a cópia não contém metadados Git acessíveis.

**B1 — Melhor, com exposição residual.**

- Antes: armazenamento comum, restauração do histórico e envio das seis últimas mensagens. A mensageria recebia o histórico saneado. `app/templates/core/_copiloto.html:135-179` e `app/core/views_ia.py:926-936` (lado anterior de x_5).
- Depois: marca protege a restauração normal e o repasse à mensageria. A aba antiga pode continuar exibindo e enviando texto ao core antes da conferência. `app/templates/core/_copiloto.html:139-172,201-219`, `app/core/views_ia.py:933-938`.
- Produtor: painel administrativo → outra conta entra pela ponte `/webview/entrar/` → ciência de comunicados com `base_app.html` → aba antiga continua visível. `app/api/views.py:2997-3023`, `app/core/urls.py:24`, `app/core/views.py:1241-1276`, `app/comunicados/views.py:40-54`.
- Também existe retirada de setor pela ficha do usuário. `app/templates/core/config/_ficha_usuario.html:39`, `app/core/urls.py:87`, `app/core/views_usuarios.py:191-214`. Ocorrência efetiva das sequências em produção [nao verificado].

**B2 — Melhor parcialmente.**

- Antes: respostas atrasadas eram desenhadas diretamente, e o lote enviava somente as referências. `app/templates/core/_copiloto.html:185-197,226-262` (lado anterior de x_5).
- Depois: conferência reduz a janela de exposição, mas uma conferência produzida sob A pode chegar depois da troca para B. `app/templates/core/_copiloto.html:156-164,219,265,288`.
- Produtor: painel Haiku → Enviar ou Validar em lote → resposta pendente → troca de conta antes da chegada da conferência. As portas reais existem em `app/core/urls.py:18`, `app/chamados/urls.py:44-48`.
- Uma pergunta vencida também pode confirmar a proposta pendente da sessão vigente ou completar seu intake antes da comparação da marca. Esse caminho já existia. `app/core/views_ia.py:893-938` e lado anterior de x_5. Ordem adversarial efetivamente ocorrida [nao verificado].

**B3 — Pior. Regressão da obra.**

- Antes: a inicialização restaurava a conversa comum, sem substituir incondicionalmente seu conteúdo na chegada da página. `app/templates/core/_copiloto.html:135-158` (lado anterior de x_5).
- Depois: documento de A atrasado encontra a marca de B e grava uma lista vazia de A, apagando o histórico vigente de B. `app/templates/core/_copiloto.html:139-151`.
- Produtor: qualquer página administrativa com o include, por exemplo Glossário → atrasar a entrega do HTML de A → entrar como B e iniciar conversa → executar o HTML atrasado. `app/core/urls.py:30`, `app/templates/base.html:418`.
- O produtor é real. A ordem de entrega específica no navegador [nao verificado].

**B4 — Pior. Regressão da obra.**

- Antes: recebida a resposta da IA, ela era desenhada imediatamente e o envio liberado. `app/templates/core/_copiloto.html:185-197` (lado anterior de x_5).
- Depois: resposta já recebida é descartada se a segunda requisição falhar. Na retomada, o fio e o campo podem permanecer ocultos. Reabrir o painel não os recupera. `app/templates/core/_copiloto.html:156-172,219-235`.
- Produtor: painel Haiku → Enviar → resposta bem-sucedida → falha de rede somente na conferência. Existe também produtor real de HTTP 403 por CSRF. `app/core/urls.py:18`, `app/core/views.py:1227-1237`.
- O próprio teste exige o descarte da resposta. `app/core/tests/test_copiloto_conversa_por_sessao.py:198-204`. Ocorrência em produção [nao verificado].

**B5 — Melhor na guarda da escrita marcada, pior na confirmação.**

- Antes: `executarLote()` enviava `refs`, recebia o resultado e escrevia `Feito`. A porta aceitava as referências sob o usuário vigente. `app/templates/core/_copiloto.html:243-262`, `app/chamados/views_cobrar.py:287-298` (lado anterior de x_5).
- Depois: marca incompatível recebe 409. Pedido legado sem marca continua aceito. `app/chamados/views_cobrar.py:290-296`.
- **Regressão nova:** se a escrita termina e a conferência posterior falha, desaparece a confirmação do resultado e o botão permanece desabilitado. `app/templates/core/_copiloto.html:254,283-293`.
- Produtor: Validar em lote → proposta → Validar os N → escritor efetiva os casos → falha somente na última conferência. `app/chamados/urls.py:44-48`, `app/templates/core/_copiloto.html:260-293`, `app/chamados/services/validacao.py:1255-1279`.
- A aceitação do pedido sem marca também tem testemunha anterior à obra. `app/chamados/tests/test_validar_lote.py:81-106`. Escrita efetivamente ocorrida sem confirmação em produção [nao verificado].

**B6 — Pior como entrega contratual.**

- Teto de 40 linhas de produto, 130 de teste e duas voltas, sem renovação integral. `x_1_contrato.md:4-5`, x_4, item 7. [nao verificado]
- x_3 contabilizou 79 linhas acrescentadas de produto e 290 de testes. A cópia atual tem 290 linhas no teste novo, mais duas adições ao smoke, totalizando 292 de testes. `app/core/tests/test_copiloto_conversa_por_sessao.py:290`, `app/core/tests/test_smoke_clique_ia_perguntar.py:62,156`.
- B6 é bloqueio de contrato. Produtor em tela não se aplica. `CLAUDE.md:168,277-283`.

## 4. Pelo PRINCIPIO

| Bloqueios | Fundamento |
|---|---|
| B1 e B2 | Exposição e ações vencidas no caminho da fatia, com produtores reais. |
| B3 e B4 | Regressões que destroem estado ou resposta de sessão válida. |
| B5 | Regressão que deixa uma escrita consumada sem confirmação. |
| B6 | Teto excedido e entrega obrigatória incompleta. |

Todos bloqueiam a candidata integral conforme `CLAUDE.md:166-171`. Nenhum dos cinco bloqueios funcionais demonstrou ausência de produtor real que permitisse classificá-lo como simples reprodução em memória.

F1 a F4 seguem o saldo, nos termos de `CLAUDE.md:172-175`.

## 5. Decisão de redução ou encerramento

Examinei três reduções possíveis por retirada do restante.

- **Somente armazenamento marcado:** conservar `ler()`, `gravar()`, `guardar()` e `restaurar()`. Mantém B3. Retirar a inicialização também tira a possibilidade de persistir uma nova conversa, pois `guardar()` exige histórico da marca corrente. `app/templates/core/_copiloto.html:139-151,173-188`.
- **Somente C-7:** conservar a derivação e a comparação no servidor. Com armazenamento comum, o documento de B pode enviar a conversa de A com a marca válida de B. Sem adaptação dos consumidores, pedidos legados perdem continuidade. `app/core/views_ia.py:933-938`, `app/templates/core/_copiloto.html:201-209`.
- **Somente guarda do lote:** conservar `marca_conversa()`, a marca no contexto, o campo no JSON de `executarLote()` e a recusa 409. Há ganho real para pedidos marcados, mas documentos legados continuam comandando a mesma escrita sem marca. A cobertura integral desse caminho e a ausência de regressão do recorte independente permanecem [nao verificado]. `app/core/ia_acoes.py:72-78`, `app/core/context_processors_ia.py:32-33`, `app/templates/core/_copiloto.html:282-293`, `app/chamados/views_cobrar.py:290-296`.

Nenhuma dessas reduções está demonstrada como entrega autônoma apta ao pouso pelo PRINCIPIO. `CLAUDE.md:166-171` [nao verificado]

**DECIDIDO PELA LEI CLAUDE.md:231-234,270-283: encerrar sem pouso | contestavel.** [nao verificado]

- Guardar como subsídio o commit `290c12298a151706771be85ec11d491a4c394c32`, os contratos, os laudos, a medida e os testes. Preservação efetiva da referência Git [nao verificado].
- Saída simples: aviso à gestão para utilizar perfis separados de navegador por conta, encerrar a conversa pelo ícone e fechar as abas antes de ceder o navegador. `app/templates/core/_copiloto.html:230-240`, `CLAUDE.md:179-183,270-272`.
- Lista nominal de incidentes consumados [nao verificado].

Menor pergunta ao Ronald, caso queira reabrir a construção: **Autoriza um novo corte exclusivamente para isolamento da conversa entre contas, com novo teto?** O encerramento já está decidido pela lei existente. `CLAUDE.md:197-207,277-283`

## 6. RECUSA-DO-ADMIN-DIZ-O-QUE-FAZER

Precisa da proteção dos fatos administrativos que pretende acrescentar, pois `_aplicar_ausencia()` transforma `AusenciaInvalida` em resposta textual do copiloto, posteriormente persistida no navegador. `app/core/views_ia.py:1004-1026`, `app/templates/core/_copiloto.html:173-199`, `app/docs/BACKLOG.md:833`

- Se houvesse redução capaz de isolar integralmente a conversa, poderia seguir com os fatos adicionais.
- Com o encerramento, fica livre a dependência de arquivo, mas permanece a dependência de privacidade. A menor alternativa é limitar o enriquecimento às telas próprias de ausência e preservar a mensagem atual do copiloto, mediante definição desse escopo. `app/ponto/views.py:2501,2777,2970`, `app/docs/CORTES.md:687`.

## 7. Linhas propostas para o BACKLOG

- **COPILOTO-CONVERSA-POR-SESSAO** — ENCERRADA SEM POUSO; duas voltas gastas, B1–B6; candidata guardada como subsídio; aviso à gestão; reabertura somente por novo corte. `CLAUDE.md:277-283`. [nao verificado]
- **COPILOTO-CONTINUIDADE-ENTRE-ABAS** (F1) — Encerramento e escritas concorrentes entre abas da mesma sessão; medir antes de abrir. `app/templates/core/_copiloto.html:173-183`.
- **IA-DOMINIO-POR-FERRAMENTA** (F2) — Acrescentar o achado de autorização individual por ferramenta à linha existente. `app/docs/BACKLOG.md:832`, `app/core/ia_acoes.py:63-69`.
- **COPILOTO-RECUSA-409** (F3) — Aproveitar a mensagem específica da recusa, se o protocolo de marca voltar. `app/chamados/views_cobrar.py:291-292`, `app/templates/core/_copiloto.html:287-293`.
- **COPILOTO-CUSTO-DA-CONFERENCIA** (F4) — Medir consultas, volume de requisições e latência antes de retomar o desenho guardado. `app/templates/core/_copiloto.html:156-172`, `app/core/views_ia.py:888-892`.

**LEI-AKITA:** origem=`app/core/ia_acoes.py:72`, testemunha=`app/core/views_ia.py:938`, padrao=Single Source of Truth. RED adversarial e suíte da candidata [nao verificado].

## 27/12 10:21 · sessao f1a7ea4f2c00 · SMOKE-NAVEGADOR-NAO-FECHA · leitura · origem=Code

RESUMO: achado | proximo: certificar o escopo reduzido | onde: CLAUDE.md:231-235
DECISAO: reduzir | bloqueiam: nenhum dos tres por regressao comprovada | fila: dez itens de x_3 + B3.1, B3.2, B4-testemunha | lei: CLAUDE.md:166-178,222-235,277-281

## 1. Mesma classe

| Achado | Mesma classe? | Trecho literal de x_2 | Trecho literal de x_3 |
|---|---|---|---|
| B3.1 | SIM | “Perda do binding principal” | “O sinal principal ainda pode ser perdido” |
| B3.2 | SIM | “Documento trocado durante a leitura” | “A leitura ainda pode publicar um estado ultrapassado” |
| B4 | SIM | “Pedido necessário continua podendo ficar verde” | “A prova do pedido necessário retido ainda admite verde indevido” | [nao verificado]

Fontes: `x_2_segunda_leitura.md:29-32,42`, `x_3_terceira_leitura.md:5,25,39`.

O gatilho por CLASSE disparou nos três casos, independentemente da redução na contagem de bloqueios. `CLAUDE.md:222-227`.

## 2. Produtor real

**B3.1**

- O122, `test_recarregar_reabre_o_grupo_guardado`. Primeiro documento pendente → recarga → segundo documento publica → perda hipotética do binding → prazo estourado com a tela correta. `app/escala/tests/test_o122_etapa2_clique.py:28-36,113-121,185-189,219-221`.
- Geofence, `test_MORDE_o_markup_de_antes_da_cura_reprova`. Navegação deliberadamente provocada → desaparecimento da sonda → possível expiração em vez do `None` aceito. `app/core/tests/test_smoke_chromium_fio_geofence.py:181-203`.
- **A ordem denunciada não aconteceu nas 130 aberturas do Chromium real.** Foram 182 documentos, 156 sinais associados ao documento e 130 vereditos corretos, com dois níveis de paralelismo. `x_6_medida_e_provas.txt:1-17`.
- Ocorrência nos demais cenários, versões do Chromium ou durante toda a suíte [nao verificado]. [nao verificado]

**B3.2**

- A corrida é possível pelo código: avaliação → alteração no mesmo contexto → resposta anterior → publicação. `app/core/tests/smoke_feriado_chromium.js:78-95,270-276`.
- O Wizard republica a cada POST e cobra o último preview. É consumidor pertinente, mas a sonda inicia pendente e remove esse estado ao concluir. `app/escala/tests/test_smoke_clique_wizard_preview.py:48-71,178-198`.
- Uma segunda publicação exatamente durante a avaliação, capaz de produzir verde indevido nesse teste, permanece [nao verificado]. [nao verificado]
- A segunda sequência, substituição de documento com resposta CDP antiga definitivamente perdida, também permanece [nao verificado].
- x_6 demonstra a queda do mutante que aceita avaliação antiga (c2). O mutante `c12_contexto_velho_fica` sobreviveu. x_6 não certifica as duas corridas residuais. `x_6_medida_e_provas.txt:25-27`.

**B4**

- Existe um teste cuja prova pode ficar verde por causa errada: `test_MORDE_busca_de_colaborador_sem_resposta_nao_conclui`. Falha no lançamento ou na execução → prazo de oito segundos → exceção esperada → teste verde. `app/pautas/tests/test_smoke_clique_pauta_escrever.py:202-204`, `app/core/tests/smoke_processo.py:19-33,54-77`.
- Contudo, o mutante c9 que faz a busca retida responder caiu precisamente nesse MORDE, no recorte fornecido. `x_6_medida_e_provas.txt:34`.
- Falso verde efetivamente ocorrido por falha de lançamento ou perda de binding [nao verificado]. [nao verificado]

## 3. Julgamento pelo PRINCÍPIO

A lei determina:

- “o corte define a prova da LEI-AKITA 6 como reproducao por porta de producao ou por dado real.” `CLAUDE.md:169`.
- “Reproducao so em memoria, com ausencia de produtor nas portas de producao pertinentes demonstrada, segue o destino do saldo.” `CLAUDE.md:170`.
- “Duvida bloqueia.” `CLAUDE.md:171`.

Para esta ferramenta, a prova pertinente é o navegador real exercitando a porta comum e as sondas das telas. A capacidade de distinguir tela certa de tela quebrada é sua entrega obrigatória. `x_1_contrato.md:5-8`, `CLAUDE.md:167-170`.

| Achado | Destino decidido |
|---|---|
| B3.1 | Saldo. A ordem alegada está ausente da medição real fornecida. `x_6_medida_e_provas.txt:1-17`. |
| B3.2 | Saldo, sujeito à certificação final dos consumidores reais. As corridas residuais são deduções ainda sem reprodução no navegador real [nao verificado]. |
| B4 | Saldo quanto à especificidade da testemunha. A implementação e a prova discriminante de c9 sustentam a garantia no cenário contratado. `app/pautas/tests/test_smoke_clique_pauta_escrever.py:59,89-109,194-204`, `x_6_medida_e_provas.txt:34`. |

A dúvida que persistir sobre uma regressão concreta ou entrega obrigatória na certificação final segura o pouso. `CLAUDE.md:167-171`. [nao verificado]

## 4. Antes e depois

`M` = cópia identificada por `64a3328cf`. `H` = cópia identificada por `35b597cd7`. Identidade Git independente das cópias [nao verificado].

| Achado | Main (M) | Obra (H) | Julgamento |
|---|---|---|---|
| B3.1 | Aguarda o processo e extrai o DOM, independente de binding. `M/app/core/tests/test_smoke_chromium.py:115-125`. | Depende da associação entre contexto e documento. `H/app/core/tests/smoke_feriado_chromium.js:252-275`. | Pior na corrida hipotética. Regressão observada [nao verificado]. |
| B3.2 | Extrai a fotografia do DOM entregue pelo Chromium. `M/app/core/tests/test_smoke_chromium.py:117-125`. | Avalia o documento por CDP e verifica sua identidade antes de publicar. `H/app/core/tests/smoke_feriado_chromium.js:78-95`. | Pior quanto à nova possibilidade de corrida CDP. Regressão observada [nao verificado]. |
| B4 | Esperas fixas, clique e captura dos POSTs mesmo sem confirmação da resposta da busca. `M/app/pautas/tests/test_smoke_clique_pauta_escrever.py:74-95,178-182`. | Espera a mutação produzida pela resposta e conserva o veredito pendente. `H/app/pautas/tests/test_smoke_clique_pauta_escrever.py:72-109`. | Melhor. |

## 5. B4 — A garantia literal

**Cumprida no cenário contratado.**

O stub entrega uma promessa sem resolução. O comentário do datalist permanece, a sonda não chega ao Enviar, o veredito permanece pendente e o driver aguarda até o prazo. `app/pautas/tests/test_smoke_clique_pauta_escrever.py:59,72-109`, `app/core/tests/smoke_feriado_chromium.js:363-377`.

O positivo exige POST com a âncora correta. O defeito plantado c9 derruba o negativo. `app/pautas/tests/test_smoke_clique_pauta_escrever.py:194-204`, `x_6_medida_e_provas.txt:34`.

Falta testemunhar diretamente a chegada do pedido retido com fixture e prazo equivalentes. Essa melhoria segue ao saldo. A fiscalização universal de recursos também permanece no saldo anterior. `app/core/tests/smoke_feriado_chromium.js:345-350`, `CLAUDE.md:169-174`.

## 6. Decisão dentro do teto

**DECIDIDO PELA LEI CLAUDE.md:231-235,277-281: reduzir | contestavel.**

- ENTRADA (2). O impacto medido é de 536 quedas e 17 h 52 min de espera da ferramenta. Impacto em colaboradores ou competências [nao verificado]. `app/docs/BACKLOG.md:3065`.
- ENTRADA (3). A cura cabe na porta comum existente e na bateria de testes existente. `app/core/tests/test_smoke_chromium.py:133-183`.
- **Sobe o commit 35b597cd786e64a9ed4222574076f79ef0268867 como está**, condicionado aos portões abaixo. Nenhuma terceira volta de construção. `CLAUDE.md:231-235,277-281`.
- MENOS-E-MAIS favorece concluir a cura demonstrável e registrar as ampliações residuais. `CLAUDE.md:179-183`.

**Ainda obrigatório antes do pouso:** [nao verificado]

1. Recorte v2/r1 concluído. As quatro baterias de cura registradas somam 310 testes verdes. `x_6_medida_e_provas.txt:35-38`. [nao verificado]
2. Resolver o julgamento de c12 na leitura final. O mutante sobreviveu. Sua exclusão do recorte exige demonstrar que pertence ao saldo reduzido. Enquanto houver dúvida sobre regressão real, o portão fica fechado. `x_6_medida_e_provas.txt:25`, `CLAUDE.md:169-171`.
3. Suíte inteira do comboio verde, incluindo os consumidores reais Geofence e O122. Resultado [nao verificado]. `CLAUDE.md:175-178`. [nao verificado]
4. Bateria de selos verde e leitura final favorável ao escopo reduzido. Resultados [nao verificado]. `CLAUDE.md:175-178`. [nao verificado]
5. Se algum portão revelar regressão comprovada que exija código novo, a alternativa dentro do teto passa a ser encerrar. `CLAUDE.md:280-281`.

## 7. Saldo — linhas propostas

Conservar os dez itens de x_3 e acrescentar três linhas, junto ao registro existente em `app/docs/BACKLOG.md:3065`.

| Item | Texto curto |
|---|---|
| B3.1 | Driver — conservar binding anterior à identificação do documento mediante produtor concreto. `app/core/tests/smoke_feriado_chromium.js:252-275`. |
| B3.2 | Driver — invalidar avaliação ultrapassada no mesmo contexto e tratar resposta antiga perdida. `app/core/tests/smoke_feriado_chromium.js:78-95,257-260`. |
| B4-testemunha | Pautas — testemunhar chegada da busca retida, com mesma fixture e prazo. `app/pautas/tests/test_smoke_clique_pauta_escrever.py:194-204`. |

O mutante c12 sobrevivente fica explicitamente associado à pendência de certificação F5. `x_6_medida_e_provas.txt:25`.

Registro efetivo das novas linhas [nao verificado].

## 27/12 10:21 · sessao 94567d75581d · GESTAO-DE-CAMPO-PAGINA-UNICA · construtor · origem=Code

RESUMO: achado | proximo: Code executar suite e mutantes | onde: app/core/tests/test_smoke_supervisao_campo.py:960

- T-1. Primeira busca `Ana` preservada. Releitura e valor esperado corrigidos para `ANA` (linhas 944, 960 e 962).
- T-2. Demais modos, contagens, prazos e asserções preservados (diff: linhas 960 e 962).
- Diff: 1 arquivo, 2 inserções e 2 remoções.
- RED original: duas falhas no modo pendente, conforme anexo x_1.
- Mutante 1: retirar `form.requestSubmit()` de `relerHistorico` (app/templates/core/partials/_supervisores_script.html:500).
- Mutante 2: retirar a atribuição de `historicoPendente` (mesmo arquivo:502).
- Suite verde e morte dos mutantes: [nao verificado]. Execução reservada ao Code. [nao verificado]

LEI-AKITA: origem=app/core/filtro.py:85, testemunha=app/core/views_painel_campo.py:93-99, RED=app/core/tests/test_smoke_supervisao_campo.py:883, quem-mais-le=ambas as cascas:933, juizes novos=0, padrao=Single Source of Truth.

## 27/12 10:20 · sessao f6aad913ec19 · PAINEL-APROVA-COM-CONFIRMACAO · construtor · origem=Code

RESUMO: achado | proximo: Code executar REDs, mutantes e suite, seguido do opus verificador | onde: app/ponto/services/ausencia.py:966

## Decisões

- **D-1:** pergunta única consumida pelo painel, pela gaveta e pelo POST. `app/ponto/services/ausencia.py:966`
- **D-2:** gate individual com tipo, autor e documento efetivo de cada linha. O empréstimo do documento ocorre em memória. `app/ponto/services/ausencia.py:975`
- **D-3:** estado impeditivo fecha a aprovação integral. `app/ponto/services/ausencia.py:971`, `app/ponto/views.py:2808`
- **D-4:** filha aberta permanece acessível quando a raiz está decidida. Formulários, horas e contagem usam a resposta comum. `app/templates/ponto/partials/painel_ausencia.html:319`
- **D-5:** consulta condicionada à permissão nas duas telas. `app/ponto/views.py:2098`, `app/chamados/services/resolver_caso.py:173`
- **D-6:** confirmação vinculada à identidade das linhas, datas, tipos e documentos. A trilha registra o motivo legível. `app/ponto/services/ausencia.py:983`, `app/ponto/views.py:2833`
- **D-7:** teste B4 adaptado para renderizar os formulários reais com ambos os estados de permissão. `app/folha/tests/test_os6_botao_do_dia_c6.py:349`
- **D-8:** aprovação direta com documento compartilhado preservada e cobrada pelos dois alvos. `app/ponto/tests/test_lost_update_ausencia.py:402`

## REDs e defeitos a plantar

| RED | Trecho correto | Mutante literal | Testemunha |
|---|---|---|---|
| R1 | `.filter(status__in=ABERTAS)` | `.filter(status__in=ABERTAS, documento__isnull=False).exclude(documento='')` | `app/chamados/tests/test_resolver_decide.py:838` |
| R2 | `all(l.pode_aprovar for l in linhas)` | `a.pode_aprovar and raiz.pode_aprovar` | `app/chamados/tests/test_resolver_decide.py:838` |
| R3 | `'ponto:aprovar_ausencia' pergunta.alvo.pk` | `'ponto:aprovar_ausencia' raiz.pk` | `app/chamados/tests/test_resolver_decide.py:858` |
| R4 | Guarda `if not pode_decidir: return True` antes da pergunta | Deslocar a guarda para depois de `pergunta = porta_ausencia.pergunta_aprovacao_intervalo(a)` | `app/chamados/tests/test_resolver_decide.py:929` |
| R5 | `{% if pode_decidir and a.esta_aberta %}` | `{% if a.esta_aberta %}` | `app/folha/tests/test_os6_botao_do_dia_c6.py:349` |
| R6 | `pergunta['motivo'] + ' \| ' + json.dumps(identidade)` | `pergunta['motivo']` | `app/ponto/tests/test_painel_aprova_com_confirmacao.py:154` |
| R7 | `confirmado=confirmado or _irmao.pk in pergunta['cobertas']` | `confirmado=_irmao.pk != a.pk or confirmado` | `app/ponto/tests/test_lost_update_ausencia.py:402` |
| R8 | `<div style="font-size:10px;color:#92400e;margin-bottom:4px;">{{ pergunta.motivo }}</div>` | Retirar esse elemento | `app/ponto/tests/test_painel_aprova_com_confirmacao.py:84` |
| R8, gaveta | `saida['aviso'] = pergunta['motivo']` | `saida['aviso'] = ''` | `app/chamados/tests/test_resolver_decide.py:853` |

Mutantes complementares:

- **D-1:** substituir `for _irmao in pergunta['linhas']:` por `for _irmao in [a]:`. R7 cobra a aprovação integral. `app/ponto/views.py:2822`
- **D-2:** substituir `foto.documento = (linha.documento or raiz.documento).name` por `foto.documento = linha.documento.name`. R7 cobra o documento compartilhado. `app/ponto/services/ausencia.py:977`

## Motivo esperado do RED na BASE

- R1 omitia a filha sem documento.
- R2 oferecia aprovação apesar da filha aguardando documento.
- R3 escondia os formulários da filha.
- R4 consultava o gate para quem somente visualizava.
- R5 corrige a incompatibilidade do teste B4. A guarda de permissão já existia na BASE. [nao verificado]
- R6 aceitava confirmação antiga quando a frase permanecia igual.
- R7 recusava o POST dirigido à filha sem documento próprio.
- R8 reforça uma propriedade já presente nos casos simples da BASE, cobrando agora o texto visível nos casos do intervalo.

Falhas efetivas na BASE e mortes dos mutantes **[nao verificado]**.

## Expectativas adaptadas

O teste de `app/ponto/tests/test_lost_update_ausencia.py:402` passa a exigir sucesso também pelo POST direto à filha, conforme D-2. Mantém a cobrança de aprovação de ambas e acrescenta ausência de documento gravado na filha e ausência de trilha de confirmação.

C13, C15, C16 e o painel de campo passam a enviar a confirmação fornecida pela resposta comum. `app/ponto/tests/test_lost_update_ausencia_c13.py:47`, `app/ponto/tests/test_lost_update_ausencia_c15.py:36`, `app/ponto/tests/test_lost_update_ausencia_c16.py:76`, `app/core/tests/test_painel_campo.py:352`

## Censo conferido por leitura

- `app/folha/tests/test_os6_botao_do_dia_c6.py:349`
- `app/chamados/tests/test_e3_r3_c11_sem_banco.py:370`
- `app/ponto/tests/test_drawer_ausencia_no_molde.py:225`
- `app/ponto/tests/test_painel_aprova_com_confirmacao.py:60`
- `app/ponto/tests/test_a4_espelho_ausencia_aberta.py:144`
- `app/ponto/tests/test_anexar_documento.py:51`
- `app/ponto/tests/test_anexo_pelo_conteudo.py:102`
- `app/ponto/tests/test_ausencia_doc_na_tela.py:33`
- `app/ponto/tests/test_camada2_parcial.py:50`
- `app/ponto/tests/test_editar_minutos.py:50`
- `app/ponto/tests/test_hj091_ferias_derivadas.py:291`
- `app/core/tests/test_smoke_clique_ausencia_efeito.py:157`
- `app/core/tests/test_smoke_resolver_portas.py:326`
- `app/chamados/tests/test_resolver_decide.py:753`

## Contagem e pendências

Contagem local por `git diff --numstat`, relativa à BASE:

| Escopo | Inserções | Remoções | Saldo |
|---|---:|---:|---:|
| Produção | 67 | 47 | +20 |
| Testes | 111 | 41 | +70 | [nao verificado]
| **Total** | **178** | **88** | **+90** |

Adotei o teto de 90 linhas **líquidas adicionais**. A contagem bruta é de 266 linhas alteradas.

`git diff --check` e análise sintática dos 11 arquivos Python concluídos. Suíte, execução dos REDs, mutantes, comportamento do navegador e homologação independente **[nao verificado]**. [nao verificado]

LEI-AKITA: origem=app/ponto/services/ausencia.py:966, testemunha=gate_aprovacao_ausencia:945, RED=R1-R8, quem-mais-le=censo acima, juizes novos=0, padrao=Single Source of Truth.

## 27/12 10:19 · sessao e77b5db70e7e · FOLHA-GESTAO-ETAPA-2 · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 5 | proximo: brief e censo, respeitada a vez | onde: app/docs/CORTES.md:2519
ITENS: 1 verde | 2 verde | 3 verde | proibido verde | pronto verde [nao verificado]

**DIVERGENCIA**

- **(1)** Verde. Formatação da foto gravada, conforme «TESTEMUNHA LE, NAO RECALCULA». A alteração do Fechamento foi expressamente autorizada. CLAUDE.md:14-16, app/docs/CORTES.md:2213.
- **(2) Vez e teto** Verde. Corte Ronald prevalece na ordem e no escopo. Teto escrito, encerramento expresso sem LACO e comboio permitido, respeitado o limite de 30 minutos. CLAUDE.md:212-215, 277-281, .claude/skills/raias-e-pouso/SKILL.md:41-49.
- **(3)** Verde. Registro de achado fora da fatia e posterior ENTRADA-DE-OBRA. O caso cadastral segue ao DP. CLAUDE.md:172-174, 255-283. [nao verificado]
- **Proibido** Verde. Preserva o gravado, o universo, a exportação e o juiz de frescor. CLAUDE.md:193-196, .claude/skills/dinheiro-e-exportacao/SKILL.md:36-50.
- **Pronto** Verde. Entrega de tela e registro no mesmo marco, com o rito de mão única obrigatório. CLAUDE.md:163-178, app/docs/LEIS.md:134.

**OBSERVACAO**

- O1. A construção futura da parte B pode seguir independentemente desta fatia, quando autorizada. O contrato atual da B continua sem construção. app/docs/CORTES.md:2213, app/docs/LEIS.md:764.
- O2. Congelar também os dois testes de `test_retrato_folha_tela2.py`, cujos carimbos são fixos em 25/09/2026. Os testes de frescor já congelam o relógio. app/folha/tests/test_retrato_folha_tela2.py:36-37, app/folha/tests/test_retrato_aviso_de_frescor.py:21-28.
- O3. No teste de todas as empresas, usar fotos de dias distintos e cobrir a virada do ano em hora local. Hoje as duas fotos têm o mesmo dia. app/folha/tests/test_retrato_folha_tela2.py:36-37.
- O4. Conferir também os fragmentos parciais e o espaço ocupado pela frase maior. Há selo Chromium para 1920, 1366 e 1024 pixels e exigência de cobertura das duas cascas. app/templates/folha/_gestao_parcial.html:2, app/templates/folha/_retrato_parcial.html:8, app/folha/tests/test_retrato_folha_smoke_chromium.py:271-280, .claude/skills/front-ui/SKILL.md:16.
- O5. Levar o CASO-DE-ORIGEM literal ao portão do Pronto e a linha do BACKLOG ao commit do marco. CLAUDE.md:46-49, app/docs/LEIS.md:134.

**RESPOSTAS**

**2.** Os seis endereços conferem integralmente na cópia.

- app/templates/folha/_gestao_barra.html:6 e app/templates/folha/_retrato_barra.html:23.
- app/folha/tests/test_retrato_folha_tela2.py:301 e :353.
- app/folha/tests/test_retrato_aviso_de_frescor.py:61 e :66.
- A busca textual encontrou esses quatro leitores da frase. A cobertura exaustiva de leitores indiretos fica [nao verificado].
- A Folha nova já possui teste específico do aviso vermelho. O PDF usa uma porta própria de emissão auditável. app/folha/tests/test_gestao_folha.py:196-201, app/folha/views_retrato.py:499-505.

**3.** Ambas as views usam `_recorte_da_barra`, que lê `timezone.now()` uma vez, converte para o dia civil local e devolve `hoje`. app/folha/views_retrato.py:186-187, 253-254.

- Gestão recebe `rec['hoje']`, mas precisa incluí-lo no contexto do template. app/folha/views_gestao.py:57-63.
- Fechamento recebe `_rec['hoje']`, mas também precisa incluí-lo em `_ctx`. app/folha/views_retrato.py:327, 341-348.
- O carimbo chega como datetime da lavra. A conversão local ocorre na apresentação pelo filtro `date`, com `USE_TZ=True` e fuso `America/Sao_Paulo`. Comparar o ano local da foto com o de `hoje`. app/folha/views_retrato.py:212, app/templates/folha/_retrato_barra.html:23, app/config/settings/base.py:94-96.

**4.** Sim. Dia e hora devem sair do mesmo `min(r.lavrado_em)`, o retrato mais antigo entre os existentes no recorte. app/folha/views_retrato.py:201-212.

**5.** As LEIS-UI L1 a L11 não prescrevem formato de data e hora. A regra transversal exige apresentação em UTC-3. app/docs/LEIS-UI.md:12-200, app/docs/LEIS.md:109.

**6.** Confirmado. `universo_da_competencia` exclui desligados anteriores ao início da janela da empresa. Não impõe limite superior à demissão nem filtro por admissão. app/ponto/services/fechamento.py:511, 561-572.
- Não encontrei registro do mesmo caso no BACKLOG. O48 e UI-RESCISAO-UNIVERSO-FM tratam de outros problemas do universo. app/docs/BACKLOG.md:1523, 2430.

**7.** Há sobreposição prevista em `_gestao_barra.html`, pela inclusão de Raio-X e legenda na parte A. O Fechamento estava excluído do aval anterior. A ordem expressa resolve o encaixe pela cópia posterior à parte A. app/docs/CORTES.md:2213, app/templates/folha/_gestao_barra.html:1-10, .claude/skills/raias-e-pouso/SKILL.md:36-38.

**NAO VERIFICADO**

- Presença do x_1 e do x_3 nos documentos versionados, identidade da cópia com a main atual e estado dos pousos. [nao verificado]
- Os números da sonda de produção, o corte cadastrado da empresa 2 e a data de admissão do col1076 foram fornecidos no anexo. Confirmação independente [nao verificado].

## 27/12 10:17 · sessao ecf1c77fdcb5 · RETRATO-PDF-CORTA-POR-QUE · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 8 | commit 88fb1d77fd7fc43e687226a617135f2ff35010a1 | proximo: concluir provas do marco e seguir ao comboio | onde: app/relatorios/tests/test_pdf_quebra_linha.py:210

**1. Bloqueio anterior: curado.**

- O publicador grava `fio` e `dono` separadamente. A bancada agora reproduz os valores canônicos `nao_sei/sem_leitura_sistema` e `colab/colab`. `app/folha/portas_retencao.py:388-405` · `app/relatorios/tests/test_pdf_quebra_linha.py:210-217`
- O leitor prioriza o rótulo do fio e aplica o vocabulário da Gestão. A expectativa `Sem leitura (19)\nColaborador (1)` está correta. `app/folha/retrato_folha.py:225,624-646,1049`
- A bancada da Inteligência também foi corrigida, preenchendo o campo obrigatório `registrado_por`. `app/ponto/models.py:816-819` · `app/relatorios/tests/test_pdf_quebra_linha.py:298`

**2. Mutantes**

Os 25 morreram, todos declarados `certo=sim`, sem estouro de prazo. As falhas correspondem aos selos esperados. `x_7_provas.txt:5-29`

| Mutantes | Regra atingida | Selo |
|---|---|---|
| P01–P03 | Texto integral e confinamento no Retrato | `app/relatorios/tests/test_pdf_quebra_linha.py:186-229` |
| P04–P07 | Nome, posto, cortes e empresa nas férias | `app/relatorios/tests/test_pdf_quebra_linha.py:246-266` |
| P08–P11, P19 | Texto, aviso e largura fixa da HE | `app/relatorios/tests/test_pdf_quebra_linha.py:268-291` |
| P12–P15 | Inteligência e duas tabelas do Histórico | `app/relatorios/tests/test_pdf_quebra_linha.py:293-335` |
| P16–P17 | Palavra comprida e escape | `app/relatorios/tests/test_pdf_quebra_linha.py:34-38,105-129` |
| P18, P20–P23 | Largura do dono, cores, negrito e paginação | `app/relatorios/tests/test_pdf_quebra_linha.py:135-141,231-266,291` |
| P24–P25 | Totais e integridade das linhas | `app/relatorios/tests/test_pdf_quebra_linha.py:101-111,155-177,284-291` |

P17 produziu seis ERRORs. P22/P23 também têm selos estruturais explícitos. A exceção e a asserção exata que derrubaram cada mutante permanecem [nao verificado].

**3. Fila**

- F1–F7 permanecem na fila da obra. O aval restringe a cura às tabelas selecionadas. KPIs, corpo do Histórico, demais PDFs e escapes externos ficam fora do corte. `x_1_aval.txt:6-9`
- F8 — Lacuna de selos, destinada à mesma obra. Retirar o `select_related` das férias pode introduzir consultas por pessoa sem derrubar os testes apresentados. A regra está cumprida no produto atual. `app/relatorios/services.py:315` · `app/relatorios/tests/test_pdf_quebra_linha.py:246-266`
- Também podem escapar perda de espaços no desenho e perda da cor do cabeçalho da Inteligência. `app/relatorios/tests/test_pdf_quebra_linha.py:27-28,161-177,304-307`

**4. Provas fechadas e pendentes**

- x_7 documenta 672 testes verdes nas quatro baterias e 25 mutantes mortos. A execução dimensional, a paginação e a auditoria têm selos concretos. `x_7_provas.txt:1-29` · `app/relatorios/tests/test_pdf_quebra_linha.py:98-177`
- Construtor — anexar o RED anterior à cura, exercitar o maior posto real do cadastro, confirmar os dois testes obrigatórios nominalmente e completar os mutantes de auditoria. A bancada ainda usa 47 caracteres sintéticos. `CLAUDE.md:22` · `app/relatorios/tests/test_pdf_quebra_linha.py:36,149-156` · [nao verificado]
- Sessão — comprovar na sombra a competência, pessoa mascarada, imagem do caso de origem, totais antes/depois e impacto zero. `CLAUDE.md:46-49` · `x_1_aval.txt:4-11` · [nao verificado]
- Sessão — reabrir BACKLOG, registrar PROXIMO e censo no RELATO. `app/docs/BACKLOG.md:2213` · `x_1_aval.txt:14`
- Comboio e Opus — certificar a inteira na árvore de pouso, conferir o hash e realizar a leitura final obrigatória. `CLAUDE.md:162-178` · `.claude/skills/cura-e-selos/SKILL.md:50-54`

O bloqueio da volta anterior está resolvido. A autorização do pouso continua condicionada às provas pendentes. `CLAUDE.md:166-178` [nao verificado]

## 27/12 10:17 · sessao a7e18579b94b · COPILOTO-CONVERSA-POR-SESSAO · construtor · origem=Code

RESUMO: achado | proximo: Code certificar caso e mutante | onde: app/core/tests/test_copiloto_conversa_por_sessao.py:136

T-1. Campo desabilitado e tentativa sem envio conferidos. `app/core/tests/test_copiloto_conversa_por_sessao.py:136-137`

T-2. Texto artificial retirado antes do segundo evento. `app/core/tests/test_copiloto_conversa_por_sessao.py:138`

T-3. Auxiliar `vencida` preservado integralmente. `app/core/tests/test_copiloto_conversa_por_sessao.py:57`

RED original: `'depois' !== ''`, conforme anexo `x_1_o_vermelho.txt:6`.

Mutante — `app/templates/core/_copiloto.html:163`

Antes:
```js
vencido=env.disabled=txt.disabled=true;if(btLote)btLote.disabled=true;
```

Depois:
```js
vencido=env.disabled=true;if(btLote)btLote.disabled=true;
```

Falha esperada na nova asserção da linha 136.

Diff: exclusivamente 2 inserções, 0 remoções, no arquivo autorizado. `git diff --check` limpo.

Suite e morte do mutante: [nao verificado], conforme proibição de execução. [nao verificado]

LEI-AKITA: origem=teste:132, testemunha=_copiloto.html:163, RED=teste:136, quem-mais-le=auxiliar vencida:57, juizes novos=0, padrao=Single Source of Truth. [nao verificado]

## 27/12 10:17 · sessao 4d54815d1443 · EC141-JORNADA-42H-1012-1110 · sonda · origem=Code

RESUMO: verde | proximo: conferir os demais itens do Pronto | onde: app/escala/views.py:290-305

**1. Vigências** — As quatro leituras da produção conferem com o aval, segundo o envelope. A resolução inclui os limites das vigências. (app/core/regua_cct.py:322-341)

- 15/12/2026 — 44 h, 1 folga.
- 16/12/2026 — 42 h, 2 folgas.
- 15/12/2027 — 42 h, 2 folgas.
- 16/12/2027 — 40 h, 2 folgas.

**2. Totais** — Ambos os comparadores do envelope retornaram IGUAL.

- Pessoas fora da regra — 185 em ambos, com igualdade da contagem por tipo. (app/escala/views.py:205-209)
- Conjunto de tipos — 227 em ambos, dos quais 112 têm pessoas fora da regra do posto. (app/escala/views.py:290-305)
- População — 560 ativos, 6 sem vínculo, 554 com vínculo, 362 dentro, 7 sem medida e 185 fora. (app/escala/views.py:212-243)

**3. Independência** — Suficiente para o Pronto que exige a mesma soma.

- A tela calcula em lote, reaproveita julgamentos por tipo e posto, conta afetados e forma a união dos tipos. A sonda relê cada tipo e julga pessoa a pessoa, podendo detectar divergências na agregação. (app/escala/views.py:186-209,290-305; envelope x_2)
- Ambas compartilham a resolução dos vínculos, a soma nominal e o julgamento. (app/escala/views.py:216; app/escala/models.py:55-76,1008-1070)
- Ambas compartilham também a régua. A consulta individual chama a própria resolução em lote. (app/core/regua_cct.py:303-341)

**4. Número apresentado na tela**

- O contador deve mostrar **185 de 554**. (app/escala/views.py:385; app/templates/core/_filtro_ativos.html:11)
- Cada tipo apresenta corretamente o total de ativos fora da regra do posto. (app/templates/escala/_tipos_resultado.html:19,45,87)
- O contador de pessoas por escala inclui todos os vinculados aos tipos elegíveis, inclusive quem estiver dentro da regra particular do posto. Nesta medida, os totais coincidiram. (app/escala/views.py:293-300,344)
- Os 227 são tipos elegíveis. A árvore pode acrescentar raízes de contexto rotuladas como “Grupo”. (app/escala/views.py:308-330; app/templates/escala/_tipos_resultado.html:21-22)

**5. Limites da prova**

- Correção independente da soma, da régua e dos vínculos, bem como igualdade das pessoas individualmente identificadas [nao verificado].
- Renderização efetiva, filtros combinados, hierarquia e painel de pessoas [nao verificado].
- Trava do cadastro, casos de origem, medidas da competência 12 e ausência de alterações no motor [nao verificado].

## 27/12 10:17 · sessao aca5f9aace01 · TXT-RESCISAO-DOMINIO · sonda · origem=Code

RESUMO: achado | proximo: registrar a contagem no RELATO e discriminar DiaPago nos dias sem batida | onde: app/ponto/services/dia_pago.py:917

**1 e 2. Contagem e prévia prevista pelo corte**

Números do envelope de 27/12/2026, sem verificação independente da produção. [nao verificado]

| Estado | Todos | Desde 21/09 | Desde 21/11 | Prévia |
|---|---:|---:|---:|---|
| **Sem célula (total)** | **154** | **4** | **2** | Conforme abaixo |
| Sem célula, sem batida | 151 | 4 | 2 | Final, informação ao DP |
| Sem célula, com batida, sem conta | 3 | 0 | 0 | Parcial |
| Sem célula, com batida e conta | 0 | 0 | 0 | Final |
| Célula por julgar | 0 | 0 | 0 | Parcial |
| Célula julgada, sem batida | 267 | 110 | 28 | Final |
| Célula julgada, com batida, sem conta | 3 | 0 | 0 | Parcial |
| Célula julgada, com batida e conta | 26 | 19 | 7 | Final |
| Saída hoje ou depois | 1 | 1 | 1 | Parcial |
| Total com data | 451 | 134 | 38 | |

- Dos 154 sem célula, 3 têm batida. Nenhum desses 3 tem conta lavrada. A existência de conta nos 151 sem batida não foi discriminada pelo script. [nao verificado]
- Passariam pelo critério temporal e do dia da saída 444/133/37. O botão depende das demais condições contratuais. Impedimentos mostram o motivo no lugar do botão. [nao verificado — envelope, x_1 e x_2]

**3. Conferência do script**

- `esta_desligado(filtro=True)` é o juiz real e lê a situação gravada. `app/colaboradores/services/desligamento.py:27`
- `dia_das_batidas` é a autoridade de atribuição pelo dia do turno, inclusive na virada da meia-noite. Exclui retratadas e conserva batidas dos turnos do dia solicitado. `app/ponto/turnos.py:3022`, `:3041`, `:3242`
- `julgada_em` é o carimbo de julgamento do cartório. NULL significa célula na fila. `app/escala/models.py:1896`, `app/ponto/portas/celula.py:2053`
- `DiaPago`, tipo dia e versão motor, corresponde à leitura da conta diária lavrada. `app/ponto/services/dia_pago.py:939`
- Reativação limpa a situação e a data de demissão, excluindo a pessoa da medida. Duas células da mesma pessoa no mesmo dia são impedidas pela restrição de unicidade. `app/colaboradores/services/desligamento.py:315`, `app/escala/models.py:1994`
- O desligado com data hoje ou futura ficou corretamente separado para a parcial. Seu estado de célula ficou sem medir. [nao verificado — x_3]

**4. Leitor existente**

- O carimbo exato está disponível por `celulas_do_periodo`. O leitor único de status, `status_do_dia_lavrado`, considera também relógio, precedência e `status_dia`, portanto responde a outra pergunta. `app/escala/alimentacao.py:54`, `app/ponto/status_dia.py:201`, `:298`
- A rescisão já usa o espelho, que lê `grade_da_celula` e `linhas_do_periodo`. O informativo atual exclui a ausência de célula no próprio dia da demissão. `app/folha/services/rescisao.py:106`, `app/ponto/services/espelho.py:464`, `:545`, `app/folha/export.py:1472`

**5. Limites:** a medida exclui um desligado sem data e não prova a atualidade do julgamento, a completude financeira da competência, a elegibilidade contratual nem a quantidade efetiva de botões de geração. [nao verificado]

## 27/12 10:16 · sessao 9980ddcc0f30 · FOLHA-GESTAO-ETAPA-2 · leitura · origem=Code

RESUMO: achado | proximo: ultima volta de correcao | onde: app/templates/folha/gestao.html:56
DECISAO: redesenhar | bloqueiam: B2, B6, B7 | fila: B4, F1 | lei: CLAUDE.md:166-172,223-241,279-281

## 1. Mesma classe

| x_3 | Mesma classe | Trechos literais dos laudos |
|---|---|---|
| B2 | **Sim, B2 de x_2** | x_2: “Empresa ou filtro exibido pode divergir da lista e do atalho TXT.” x_3: “Curado apenas nos exemplos. Ainda há divergência dos filtros e perda da busca.” |
| B4 | **Sim, B4 de x_2** | x_2: “A soma dos motivos diverge de Falta resolver com seleção múltipla de baldes.” x_3: “Soma curada na classe, mas permanece divergência com o Fechamento.” |
| B6 | **Sim, B2 de x_2** | x_2: “Empresa ou filtro exibido pode divergir da lista e do atalho TXT.” x_3: “Voltar/avançar ainda permite endereço e tela divergentes.” |
| B7 | **Não** | x_2, B5: “Recusa de geração pode aprovar fechamento sem produzir arquivo.” x_3, B7: “Erro intermediário da apuração pode gerar TXT incompleto.” |

B6 também compartilha com B1 o percurso de restauração do histórico. O efeito de B1 era duplicação de escrita. A classe de B6 é incoerência do recorte. Já B5 e B7 têm causas e condições de correção independentes. [anexos x_2 e x_3 fornecidos]

O gatilho por classe disparou, independentemente da queda de cinco para quatro bloqueios. CLAUDE.md:223-228.

## 2. Antes e depois

**Limite da prova:** a cópia veio sem metadados Git. O código do main `442d1ab8e` não está disponível para comparação direta. Identidade do HEAD e linhas específicas daquele commit [nao verificado]. O x_4 comprova o antes e depois da primeira volta, e o BACKLOG registra a etapa 1 no ar. app/docs/BACKLOG.md:3056-3059.

| Achado | Antes | Agora | Classificação |
|---|---|---|---|
| B2 | Antes da volta 1, o formulário permanecia fora do alvo, sem receber as opções normalizadas. x_4, diff de `gestao.html` | Recebe opções, mas preserva indevidamente a data focada e restaura a busca de forma incompatível com `changed`. app/templates/folha/gestao.html:56-78 | **A obra melhorou e não fechou.** Dois percursos defeituosos nasceram na volta. |
| B4 | A mesma função `_pilula` produzia o contador da seleção composta. x_4, diff de `retrato_folha.py` | Folha conta especificamente os bloqueados. Fechamento conserva a união. app/folha/retrato_folha.py:956,1094-1096 | **A obra melhorou a soma e introduziu divergência entre telas na seleção composta.** |
| B6 | Antes da volta 1 já existiam `hx-history="false"` e restauração HTMX. x_2, item 7 | Continua existindo restauração de documento por XHR, com tratamento adicional de login. app/templates/folha/gestao.html:7,51-55 | **Já era assim antes da volta 1.** No main [nao verificado]. |
| B7 | A porta mensal já consumia a apuração em leitura. x_4, diff de `views.py`; app/folha/tests/_celulas.py:78-99 | Continua consumindo a apuração parcial, embora aprove somente depois do layout válido. app/folha/views.py:255-261,327-359 | **Defeito herdado**, corroborado pelo histórico do código. Identidade exata com o main [nao verificado]. |

## 3. Produtor real

**B2 — Datas.** O DP escolhe 20/09 no início e 10/09 no fim. Os dois campos enviam GET. O servidor normaliza para 10/09–20/09. A atualização preserva o campo final focado, deixando visível 10/09–10/09. app/templates/core/_filtro_campos.html:43-51; app/core/filtro.py:96-99; app/templates/folha/gestao.html:56-70.

**B2 — Busca.** O DP cola PESSOA, perde a rede, recebe o aviso e o formulário é restaurado. Ao colar PESSOA novamente, `changed` pode suprimir o pedido porque o último valor conhecido pelo HTMX continua sendo PESSOA. app/templates/core/_filtro_campos.html:106-109; app/templates/folha/gestao.html:72-78; app/core/tests/vendor/htmx-1.9.10.min.js:1 (`lastValue`).

**B4 — Baldes compostos.**

- Cada clique numa pílula de Folha substitui o grupo `f` por um único valor ou o desliga. app/folha/retrato_folha.py:901-927.
- Links de competência, motivos e formulários conseguem **transportar** uma seleção composta previamente existente. Nenhum produtor inicial dessa combinação foi encontrado nos caminhos da Folha ou do Fechamento. app/folha/retrato_folha.py:891-898,1080-1088; app/folha/views_retrato.py:268-296; app/templates/folha/gestao.html:21.
- Um endereço digitado com `f=bloqueado,entram` é aceito pela porta. Portanto, a combinação é reproduzível por HTTP. app/folha/retrato_folha.py:716-744.
- Na fixture, os números antigos são Bloqueados 13, Entram 13 e Rescisão 1. Os novos são Falta resolver 10, Entram 13 e Rescisão 1. Os motivos somam 10 e a lista direta contém 13 pessoas. app/folha/tests/test_gestao_folha.py:540-554; app/folha/views_gestao.py:67-83.
- Os números efetivamente vistos pelo DP em produção e o uso de endereços compostos [nao verificado].

**B6 — Histórico.** Empresa A → empresa B por HTMX → Voltar. A URL muda para A. Como o histórico local foi desabilitado para a Folha, o HTMX tenta buscar o documento inteiro por XHR. Se a rede falhar, o documento de B pode permanecer. Dois voltar consecutivos podem produzir duas restaurações sem arbitragem da resposta vencedora. app/templates/folha/gestao.html:7,51-55,72-78; app/core/tests/vendor/htmx-1.9.10.min.js:1 (`ir`, `ar`, `onpopstate`). Reprodução efetiva no navegador [nao verificado].

## 4. B7 — O dinheiro

O caminho inteiro é comum às duas origens.

1. Exportar e a gaveta da Folha montam formulário para a mesma porta `gerar_txt`. app/folha/views.py:552-558.
2. A porta toma a trava da empresa, verifica o carimbo e a integração. app/folha/views.py:215-229.
3. Chama `recalcular_fechamento_mes` em leitura, com `retornar_objeto=True`, no modo padrão `propagar_falha=False`. app/folha/views.py:255-258; app/ponto/services/fechamento.py:654-657.
4. Uma exceção dentro do trecho protegido por colaborador é registrada pelo logger `ponto.services.fechamento`. O laço continua. A pessoa que falhou antes da publicação fica ausente do dicionário. app/ponto/services/fechamento.py:1116,1395,1586-1595.
5. A configuração SaaS encaminha esse erro ao `ponto.log` e ao console. app/config/settings/saas.py:158-183. Quem efetivamente acompanhou esses logs [nao verificado].
6. O retorno entrega apenas os objetos disponíveis. O classificador percorre esses objetos e a montagem gera as linhas dos elegíveis que recebeu. app/ponto/services/fechamento.py:1631-1634; app/folha/export.py:904-909,930,832-854.
7. Havendo linhas válidas dos demais, a porta aprova, audita e registra o arquivo. A auditoria conta os colaboradores restantes. app/folha/views.py:327-359.
8. Na origem antiga, o DP recebe o download e os eventuais avisos de retenção/reexportação. Na nova, também recebe “TXT gerado.” A omissão por falha de apuração não integra esses avisos. app/folha/views.py:360-381; app/templates/folha/gestao.html:102-114.

**O carimbo não protege esse caso.** A medição usa o classificador com o fechamento gravado, compara espelho e PDF e chama o contador `cartao_x_txt_divergentes`, que também trabalha a partir dos elegíveis do gravado. app/folha/porta_export.py:537-565,699-708; app/relatorios/management/commands/cartao_x_txt_divergentes.py:49-76; app/relatorios/cartao_pela_celula.py:240-244. O verde de hoje libera a porta antes da nova apuração do POST. app/folha/porta_export.py:834-847; app/folha/views.py:215-258.

**Conclusão:** o código da cópia permite gerar e registrar um TXT incompleto sem informar ao DP a perda de uma pessoa. A ocorrência efetiva no main ou em produção [nao verificado]. O defeito alcança diretamente o dinheiro exportado e bloqueia pelo PRINCÍPIO, mesmo sendo herdado. CLAUDE.md:166-172.

**A cura cabe em `app/folha`.** Já existe `propagar_falha=True`, que relança a exceção individual. Basta a porta mensal utilizá-lo e converter a falha em recusa explícita, com registro técnico e retorno à origem. Nenhum mecanismo novo no motor é necessário. app/ponto/services/fechamento.py:683,1587-1589; app/folha/views.py:201,255-258; app/core/respostas.py:167-193.

## 5. Histórico — três alternativas

| Alternativa | Linhas que saem e entram | Custo para o DP e contrato |
|---|---|---|
| **A. Documento inteiro ao voltar** | Retirar o ouvinte de histórico de `gestao.html:51-55`. Acrescentar `htmx.config.refreshOnHistoryMiss = true;`. Conservar `hx-history="false"` da linha 7. | Voltar/avançar recarrega o endereço inteiro. Perde o estado transitório de uma gaveta e o foco anterior. Preserva empresa, filtros, motivo, página e pessoa expressos na URL. |
| B. Toda troca desenhada como documento do endereço | Retirar a navegação parcial e sincronização em `gestao.html:7,39-78`, `_gestao_empresa.html:1-2`, `_gestao_lista.html:16-58` e rever `_gestao_parcial.html:1-8`. Entrariam GETs de documento por filtros e links. | A busca contínua perderia foco e cursor a cada navegação, contrariando o contrato do filtro da casa. app/templates/core/_filtro_universal.html:4-17. |
| C. Remendo por percurso | Conservar `gestao.html:39-78` e acrescentar controle de falha, cancelamento, ordem das restaurações, sincronização de datas e busca. | Preserva a navegação parcial do histórico, às custas de outra coordenação de estado e de mais casos para verificar. |

**Escolha A.** O HTMX 1.9.10 já implementa `refreshOnHistoryMiss` com `window.location.reload(true)`. A própria Folha já impede guardar o documento no cache HTMX. app/core/tests/vendor/htmx-1.9.10.min.js:1; app/templates/folha/gestao.html:7. A URL canônica já é produzida e a porta GET sabe reconstruir o documento. app/folha/views_gestao.py:43-83,158-190.

Dessa forma B1 e B6 compartilham uma solução de histórico. As trocas normais por HTMX continuam, e B2 exige somente corrigir a sincronização dos campos.

Quantidade estimada de linhas e funcionamento sob falha real da rede [nao verificado]. A prova será exigida na última volta.

## 6. O mutante v1_09

O transporte do R16 descarta previamente a resposta cancelada com `if (this.cancelado) return;`. O teste termina verde mesmo sem a guarda de `beforeSwap`. app/folha/tests/test_smoke_gestao_folha.py:169,780; app/templates/folha/gestao.html:45.

Menor asserção: depois de registrar dois pedidos no mesmo alvo, disparar deliberadamente o `htmx:beforeSwap` cancelável do pedido antigo e exigir `event.defaultPrevented === true`. Repetir para o vencedor e exigir que ele seja aceito. O mutante fornecido em x_6 cai por essa asserção. Execução [nao verificado].

A entrega artificial do evento é prova da guarda existente. Um produtor real que consiga entregar aquele XHR após abortado [nao verificado].

## 7. O que bloqueia pelo PRINCÍPIO

- **B2 bloqueia.** Regressão da volta, com controles e endereço incoerentes com a lista. app/templates/folha/gestao.html:56-78; CLAUDE.md:166-172.
- **B6 bloqueia.** Voltar é percurso normal da tela, inclusive para recuperar o recorte de uma empresa cujo TXT pode ser gerado. app/templates/folha/gestao.html:7,51-55; CLAUDE.md:166-172.
- **B7 bloqueia.** Omissão silenciosa potencial em arquivo financeiro registrado. app/folha/views.py:255-359; CLAUDE.md:166-172.
- **B4 segue o saldo.** D4 determinou expressamente a soma correta inclusive para baldes compostos, preservando os números antigos. Isso foi realizado. A comparação adicional do segundo laudo envolve uma combinação que a interface não inicia. app/folha/retrato_folha.py:901-927,1094-1096; app/folha/tests/test_gestao_folha.py:540-554.

A decisão sobre B4 considera o Pronto de igualdade entre telas nos recortes produzidos pela interface e a especificação adicional D4 para seleção composta. É uma **redução explícita do alcance da comparação**, contestável pela PARADA 3. A divergência do endereço composto é real e continua registrada. Se o Pronto for interpretado como igualdade também para toda combinação digitável, B4 permanece bloqueante. app/docs/CORTES.md:2212; CLAUDE.md:229-241,279-281.

## 8. Decisão dentro do teto

**DECIDIDO PELA LEI CLAUDE.md:223-241,279-281: redesenhar o histórico pela recarga inteira e aplicar duas correções na origem | contestavel.**

- (2) Impacto da obra declarado no corte: 581 colaboradores, zero minutos, parte A. Incidência individual de B2, B4, B6 e B7 [nao verificado]. Os 581 medem alcance da tela, conforme x_1.
- (3) A saída já existe para B7: recusa pela própria porta. Para B2/B6, aviso sozinho conservaria a divergência. app/core/respostas.py:167-193; CLAUDE.md:272-275.
- (5) Continuar remendando restaurações mantém o mecanismo que originou a classe. Reduzir retirando a geração na gaveta faria perder entrega obrigatória. O redesenho localizado usa a configuração existente do HTMX. CLAUDE.md:179-183,279-281; app/docs/CORTES.md:2212.

A segunda volta é a última. Novo bloqueio encerra a fatia nos termos do corte. app/docs/CORTES.md:2212.

## 9. Destino da fila

Linhas propostas para acrescentar ao saldo da obra, junto de app/docs/BACKLOG.md:3059.

- **B4 — FOLHA-GESTAO-SALDO:** seleção composta digitada na URL apresenta Falta resolver 10 contra Bloqueados 13 na fixture; harmonizar o significado dos contadores quando houver produtor ou necessidade medida. app/folha/retrato_folha.py:956,1094-1096.
- **F1 — FOLHA-GESTAO-SALDO:** empresa oculta aceita por URL ou preferência diverge do seletor visível e do atalho TXT; harmonizar as portas. app/folha/views_retrato.py:161-173; app/folha/views_gestao.py:133.

Incidência em produção dos dois saldos [nao verificado].

## 10. Pedido da volta 2

PAPEL: construir

OBRA: FOLHA-GESTAO-ETAPA-2 — parte A, volta 2.

APETITE: última volta. Teto proposto de 60 linhas de produção e 250 linhas de testes, somando inserções e exclusões. Dentro do limite de app/docs/CORTES.md:2212.

BASE: @H@

COPIA: @W@ (HEAD = BASE, limpa)

CASO-DE-ORIGEM: DP troca empresa, consulta período e nome, volta pelo navegador e gera TXT pela gaveta → cada recorte corresponde ao endereço e às opções exibidas, e uma falha de apuração recusa o arquivo inteiro com aviso. app/templates/folha/gestao.html:39-78; app/folha/views.py:255-359.

ARQUIVOS

- app/templates/folha/gestao.html
- app/folha/views.py
- app/folha/tests/test_smoke_gestao_folha.py
- app/folha/tests/test_gestao_txt.py

leitores:
- Documento, lista, barra, filtros, paginação, gaveta e URL canônica. app/folha/views_gestao.py:61-186.
- Testes que renderizam o template alterado: app/folha/tests/test_gestao_folha.py:75, app/folha/tests/test_gestao_txt.py:165, app/folha/tests/test_smoke_gestao_folha.py:638,681,729,808,844,875,1103 e app/folha/tests/test_retrato_pdf.py:355.
- Apuração, classificador e montagem mensal. app/folha/views.py:255-302.

escritores:
- Histórico e estado dos controles da Folha. app/templates/folha/gestao.html:30-78.
- Aprovação canônica e auditoria da geração. app/folha/views.py:333-352; app/ponto/services/fechamento.py:1646.
- Registro da exportação. app/folha/models.py:204-218.

decisoes:
- D1. Configurar `htmx.config.refreshOnHistoryMiss = true;` somente no documento Folha. Retirar o ouvinte `htmx:historyCacheMissLoad`. Conservar a URL canônica e a guarda de instalação do ouvinte TXT. Adaptar R15 e R8 a navegações completas reais, usando o transporte HTTP existente e fases em `sessionStorage`. app/templates/folha/gestao.html:7,30-55; app/folha/tests/test_smoke_gestao_folha.py:407,529-535,1031,1209.
- D2. Aplicar valores normalizados aos campos de data mesmo focados. Preservar o campo de busca e a digitação em curso. Na Folha, configurar seu `hx-trigger` como `input delay:300ms, search` antes do processamento HTMX, permitindo repetir o valor após recusa. Preservar o componente compartilhado. app/templates/folha/gestao.html:56-78; app/templates/core/_filtro_campos.html:43-51,106-109.
- D3. Conservar a guarda de resposta antiga e comprová-la diretamente no evento cancelável. app/templates/folha/gestao.html:39-49.
- D4. Chamar a apuração com `propagar_falha=True`, dentro de savepoint. Capturar a falha fora dele, registrar a exceção com contexto de empresa/competência e usar a recusa existente, com mensagem clara de arquivo não gerado. Vale para ambas as origens. app/folha/views.py:201,235,255-258; app/ponto/services/fechamento.py:683,1587-1589.
- D5. Atualizar a assinatura da fixture `apuracao` para receber e conferir também `propagar_falha`. Limitar imports novos ao topo do arquivo, conforme app/docs/CORTES.md:2348; app/folha/tests/test_gestao_txt.py:188.

RED:
- R15, histórico: voltar com falha de rede e duas voltas consecutivas. Exigir navegação de documento para a entrada correta, sem instalação de resposta de histórico atrasada. Defeito plantado: trocar `htmx.config.refreshOnHistoryMiss = true;` por `htmx.config.refreshOnHistoryMiss = false;`. app/folha/tests/test_smoke_gestao_folha.py:529-535.
- R16, datas: foco na data final, início 20/09 e fim 10/09. Exigir os dois valores normalizados, URL, barra e lista coerentes. Defeito plantado: recolocar `if (campo !== document.activeElement) campo.value = valor;` no ramo de atualização. app/templates/folha/gestao.html:67.
- R16, busca: falhar PESSOA e repetir PESSOA, exigindo novo GET e recorte correspondente. Defeito plantado: trocar `input delay:300ms, search` por `input changed delay:300ms, search`. app/templates/core/_filtro_campos.html:109.
- R16, resposta antiga: exigir cancelamento do evento referente ao perdedor. Defeito plantado: retirar `if (target.gestaoPedido !== xhr) event.preventDefault();` e substituir `else if (xhr.responseURL` por `if (xhr.responseURL`. app/templates/folha/gestao.html:45-46.
- R8, ouvinte único: após voltar e avançar, executar novamente o script no mesmo documento e exigir um ouvinte, um POST e uma exportação. Defeito plantado: retirar `if (window.gestaoFolhaInstalada) return;`. app/templates/folha/gestao.html:37; app/folha/tests/test_smoke_gestao_folha.py:1090,1297-1308.
- R6 TXT, falha individual: preparar duas pessoas efetivamente elegíveis com eventos, comprovar ambas no arquivo saudável e provocar exceção em `minutos_de_falta_por_dia` de apenas uma delas, dentro da apuração real. Exigir recusa visível nas duas origens, ausência de arquivo e nenhuma aprovação ou auditoria financeira nova. Defeito plantado: trocar `propagar_falha=True` por `propagar_falha=False`. app/ponto/services/fechamento.py:1181-1183; app/folha/tests/test_gestao_txt.py:378-387,413-467.

perguntas de lei: 0

PROIBIDO: tocar motor ou ponto, alterar classificação mensal, corrigir saldo B4/F1 nesta volta, alterar Fechamento ou Exportar, construir parte B, criar segundo juiz, introduzir mecanismo de histórico próprio ou gastar terceira volta. app/docs/CORTES.md:2212; CLAUDE.md:179-183,279-281.

ENTREGA: RED anterior à cura e mutantes mortos pela asserção indicada, todos os leitores do template exercitados, conservação das provas da primeira volta, recorte de contratos, Folha e navegador, checador de imports tardios antes da VM, suíte inteira e leitura final obrigatória de mão única. Relatar o caso no navegador a 1366 e 1920, bytes iguais nas duas origens saudáveis e a recusa integral nas duas origens com falha individual. CLAUDE.md:163-178; app/docs/CORTES.md:2212,2348. Execução e resultados da volta 2 [nao verificado].

_7497 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
