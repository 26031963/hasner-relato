# CODEX-ESTADO

> Ultima resposta processada: **27/12/2026 19:26** · publicado em **27/12/2026 19:26** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 27/12 19:26 · sessao 9d70de6578a4 · GESTAO-DE-CAMPO-PAGINA-UNICA-F2 · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 8 | proximo: registrar a conferencia e abrir a volta | onde: app/docs/CORTES.md:2824-2826

**DIVERGENCIA**

Nenhuma regra viva contrariada sem autorização expressa identificada. CLAUDE.md:208-242.

**OBSERVACAO**

1. «Opcao (a)»: responde diretamente ao PAREI ! das 19:20 e autoriza a cura de B7, regressão bloqueante pelo PRINCIPIO. x_4_pergunta_do_topo.txt:1; CLAUDE.md:166-171.
2. «Mais uma volta»: emenda suficientemente tanto as duas voltas originais quanto «a ultima» do corte anterior. Nenhuma emenda adicional necessária. app/docs/CORTES.md:2639,2824.
3. «So para essa linha e o teste dela»: preserva o escopo literal e o comportamento previsto para a troca de dia. CLAUDE.md:31-32; app/docs/CORTES.md:2631,2636.
4. «Os tetos [...] continuam»: registrar a soma das voltas 3, 4 e 5, contando somente entradas. Produto 17/40, teste previsto até 100/160. Excesso exclusivamente de teste vira registro no RELATO. app/docs/CORTES.md:2824-2826; x_4_pergunta_do_topo.txt:1.
5. «Bloqueio na leitura volta a mim»: o corte anterior já determina expressamente «sem LACO». A resposta ao `!` tem autoridade nos seus limites, inclusive para renovar o teto de voltas. CLAUDE.md:212-242,277-281; app/docs/CORTES.md:2826.
6. «Com pista e leitura»: cabe o rito proposto, com RED evidenciado primeiro, código certo e vizinhos verdes, contratos e defeitos plantados na cadeia que abre a leitura final. CLAUDE.md:22-23,150-154; app/docs/CORTES.md:900,2826.
7. Pouso: permanece exigida a leitura final por opus do corte original, após a inteira verde, além da bateria de host e da certificação da árvore que pousa. app/docs/CORTES.md:2638; .claude/skills/cura-e-selos/SKILL.md:50-57; .claude/skills/raias-e-pouso/SKILL.md:41-49.
8. «Segue a fila; PAREI so em lei ou !»: conforme a autonomia vigente. Marcar a parada RESPONDIDA, respeitar a precedência e guardar a cópia em caso de bloqueio. CLAUDE.md:191-202; app/docs/CORTES.md:2826-2829; .claude/skills/raias-e-pouso/SKILL.md:75.

**NAO VERIFICADO**

- Registro do novo aval de 19:22 nos documentos da cópia [nao verificado].
- A cópia disponível apresenta `relerHistorico` na linha 495, diferente da versão descrita no laudo. Confirmação independente de B7, do hash fd04bd56e, dos diffs acumulados, das provas de pista e do fechamento da janela [nao verificado]. app/templates/core/partials/_supervisores_script.html:495-503.

## 27/12 19:24 · sessao 7409bcd1d9dc · - · - · origem=Ronald (tmux)

**A7 — Relógio.** Usar `4,14,24,34,44,54 * * * *`, fase que evita a largada simultânea dos crons de minuto zero. Entrada contínua global, `--apply`, log próprio, sem dependência, papel `lavra`. Retirar de `FORA_DE_PIPELINE`, declarar inicialmente 90 s e atualizar `CRONS.md` no mesmo commit do opus. `app/config/crons.py:29-39,131-168,426-429,845-848,2414`; `app/docs/CRONS.md:7-10,24`.

A grade não compara cron contínuo com minutagem múltipla. Os orçamentos vigentes dos contínuos somam 3,379 processos-equivalentes de duração de parede. A reconstrução acrescenta 0,083 pela medida de 49,522 s fornecida, ou 0,15 pelo orçamento de 90 s. Isso não mede CPU. A folga real da VM, especialmente no pico, permanece [nao verificado]. `app/config/orcamento_cron.py:67-82`; `app/config/crons_duracao.json:4,15,18,25,30-31,37,45-47,61-62,71-76,107-110`; `app/config/crons.py:414-450,799-800`.

O comando roda em `saas_core`, disputando os quatro vCPU de produção com UI e banco. `app/config/crons.py:21,2039-2056`; `app/docs/INFRA.md:4-17,34-48`. Não há impedimento de grade que exija pular madrugada. Medir latência e concorrência antes de afirmar capacidade efetiva [nao verificado].

Compartilhar os campos da comparação existente, mapear a chave para a linha anterior, preservar PK e carimbo de linhas invariantes, atualizar diferenças semânticas ou versão/carimbo inválidos, inserir faltantes e excluir excedentes. Renovar sempre o controle integral. `app/chamados/services/lista_resolver_lavrada.py:126-215`.

Ocupação deve retornar RC 0 com JSON `OCUPADO`. Hoje o comando levanta `CommandError`. `app/chamados/management/commands/reconstruir_lista_resolver.py:24-29`. O envelope considera RC 0 e 2 corridas concluídas, podendo inclusive fechar uma pauta anterior. As três voltas do aval devem ser aferidas por JSON `APLICADO`. `bin/cron_run.sh:19-34`; `app/core/services/crons_quebrados.py:76-83`.

**A9 — Diagnóstico.** A divergência entre tipo do marco cobrado e tipo da ata é constatada e registrada mediante uma exceção sintética, distinta de uma exceção real ao carregar a ata. `app/chamados/services/materializacao.py:540-605`. O marco cobrado prevalece, mas a divergência pode impedir derivação do slot de um intervalo vinculado. `app/chamados/services/materializacao.py:742-769`; `app/docs/BACKLOG.md:814-815`.

O material fornecido representa 54.288 registros/dia se repetido 144 vezes. A classe está registrada desde pelo menos 05/10, e a tela Resolver já a disparava em 25/12. `app/docs/BACKLOG.md:1682,1763,1155,1027,3378`. Quantas perguntas efetivamente apresentam resultado incorreto entre as 377 está [nao verificado].

O menor ajuste proposto é agregar exclusivamente a divergência sintética na execução dedicada da reconstrução, conservando o contador de `registrar_engolido`, identificadores técnicos das divergências e distinção por motivo e direção. Publicar contagens agregadas, omitir horários declarados ou respostas, conservar todos os registros de exceções reais e o comportamento dos demais consumidores. `app/core/observ.py:44-84`; `app/chamados/services/materializacao.py:576-605`; `app/docs/BACKLOG.md:3378`.

Os leitores do juiz permanecem íntegros. A sentinela exige a divergência junto do resultado `PLANTIO_SEM_TS`; a mudança de observabilidade não pode alterar esse resultado. `app/chamados/tests/test_sentinela_volta5_sem_banco.py:182-207`. O contador de engolidos também é lido em `app/chamados/management/commands/migrar_data_evento_dia_do_turno.py:198,259` e selos de `app/ponto/tests/test_selo_engolir_conta.py:46-85`.

Leitura concluída sem escritas. As provas de desempenho, concorrência e produção ainda estão [nao verificado].

## 27/12 19:24 · sessao eb6a420e7c2e · TXT-RESCISAO-DOMINIO · leitura · origem=Code

RESUMO: achado | proximo: despachar B1d com a data de início explícita e resolver seu cadastro antes do B1e | onde: app/colaboradores/models.py:40

A cópia já oferece a guarda mensal do B1b e a montagem individual do B1c. O achado é que ainda falta o campo de início da rescisão no cadastro da empresa. É possível construir e provar o veredito sem alterar `app/colaboradores/`, recebendo essa data explicitamente. A integração com o cadastro será uma dependência da emissão. `app/folha/models.py:233-289`, `app/folha/services/rescisao_txt.py:44-125`, `app/colaboradores/models.py:40-175`.

O HEAD declarado foi usado como referência. A cópia não contém `.git`, portanto a identidade do commit por Git está [nao verificado]. [nao verificado]

## 1. A pergunta e quem já responde

| Pergunta | Autoridade existente | O que falta no B1d |
|---|---|---|
| Saiu no mensal vigente? | K6, `competencia_entregue`, com `registro=True`. `app/folha/export.py:670-708` | Cruzar a entrega vigente com `ExportacaoDominioParticipante`, pelo PK da pessoa. |
| Mensal antigo sem lista? | `lista_participantes_em`. `app/folha/models.py:134-142,233-245` | Distinguir lista desconhecida de lista completa sem aquela pessoa. |
| Saiu somente em mensal substituído? | `anotar_vigencia`, `so_vigentes`. `app/folha/models.py:293-330` | Ler a participação nas versões antigas e devolver nome, data e exigência de confirmação e motivo. |
| Mensal invalidado sem sucessor? | A mesma eleição de vigência. O último invalidado deixa a competência sem vigente. `app/folha/export.py:670-708` | Reconhecer a participação histórica sem ressuscitar versão anterior. |
| Marca de paga fora? | `CompetenciaPagaForaDoSistema`. `app/folha/models.py:78-103` | Ler a marca ativa diretamente. K10 prioriza a fonte TXT e, sozinho, não revela a coexistência da marca. `app/folha/services/competencia_paga.py:23-63` |
| Mudou de empresa? | `HistoricoVinculo`, com o marcador de mudança de CNPJ gravado na transferência. `app/colaboradores/models.py:548-589`, `app/colaboradores/views.py:1632-1652` | Consultar a transferência formal na competência. Transferência entre postos da mesma empresa também usa o motivo `transferencia`. `app/colaboradores/tests/test_colab_views_s109.py:152-188` |
| Data de início? | Cadastro da empresa, por determinação de x_1 e L-006. `app/docs/LEIS.md:64` | O campo ainda precisa existir. `app/colaboradores/models.py:40-175` |
| Competência anterior? | K5, `janela_anterior`, e H12, `sai_pela_rescisao`. `app/ponto/janelas.py:78-85`, `app/folha/export.py:54-60,998-1006` | Aplicar a mesma leitura individual e devolver o destino mensal quando cabível. |
| Tem rescisão anterior própria? | `ExportacaoRescisaoParticipante`, por colaborador e data de demissão, com `substituido_por` nulo. `app/folha/models.py:261-289` | Encontrar o episódio vigente e distinguir primeira geração, segunda via e correção. |

A composição dessas respostas é o objeto do B1d. K2 continua classificando o mensal, K4 responde à tranca, K6 à entrega vigente, K9 ao fechamento para a célula e K10 ao pagamento registrado. Nenhum registro novo em `core/juizes.py` é necessário. `app/core/juizes.py:339-367`, `CLAUDE.md:74-76`.

## 2. O momento

O veredito deve devolver separadamente o momento, a possibilidade de gerar e os motivos. Uma prévia temporalmente final ainda pode estar impedida pelas demais condições de x_1. O B1c já devolve linhas, recusas, avisos, data final aplicada e exclusões. `app/folha/services/rescisao_txt.py:44-70,107-125`.

| Situação | Momento pela regra de x_1 e x_3 |
|---|---|
| Saída agendada ou somente data registrada | Parcial. `esta_desligado` lê o estado efetivado. `app/colaboradores/services/desligamento.py:27-49` |
| Hoje é a data da saída | Parcial, até ontem. `app/relatorios/cartao_pela_celula.py:37-39` |
| Saída passada, célula existente com `julgada_em` nulo | Parcial, até a véspera da saída. `app/escala/models.py:2018-2023` |
| Saída passada com batida e sem linha diária lavrada | Parcial, até a véspera. `app/ponto/services/dia_pago.py:917-940` |
| Saída passada em folga julgada | Final quanto ao momento. `app/escala/models.py:2023` |
| Saída passada com falta julgada | Final quanto ao momento. As recusas de cobertura do B1c continuam valendo. `app/folha/services/rescisao_txt.py:89-109` |
| Saída passada, sem célula e sem batida | Final, com o dia informativo. `app/folha/export.py:1488-1500`, ponto da emenda P-5. |
| Turno da saída ainda em curso | Parcial. O recuo aplicado pela montagem continua valendo. `app/folha/services/rescisao_txt.py:71-87` |
| Rescisão vigente do mesmo desligamento | Já gerada, pelo arquivo guardado. `app/folha/models.py:261-289` |

Leituras necessárias:

- `celulas_do_periodo([pk], saída, saída)` fornece a célula. O carimbo `julgada_em` responde se foi julgada. `app/escala/alimentacao.py:54-80`.
- D4, `status_do_dia_lavrado`, também considera relógio, natureza do dia e andamento. P-4 pede especificamente o carimbo de julgamento. `app/ponto/status_dia.py:201-221`.
- A existência de batida pertence ao dia da jornada. O mapa de `CargaDaJanela.dia_das_batidas(ate=agora)` também contempla marcas sem turno reclamante, evitando esquecer uma batida isolada. `app/ponto/turnos.py:3041-3069,3119-3127,3406-3409`.
- A conta é a linha diária da versão motor devolvida por `linhas_do_periodo`. `app/ponto/services/dia_pago.py:917-940`.
- O instante obrigatório vem da borda. `_hoje(agora)` usa a data civil local, com `America/Sao_Paulo` configurado. `app/chamados/veredito_lavrado.py:95-104`, `app/config/settings/base.py:93-96`.

O B1d deve chamar `montar_rescisao_txt` uma vez por prévia, com a data final determinada. Se o próprio montador recuar por turno em curso, o veredito respeita a data efetivamente aplicada. `app/folha/services/rescisao_txt.py:44-58,71-87`.

## 3. A trava

A ordem existente comporta a trava transversal, sem criar outro mecanismo de bloqueio. `app/folha/export.py:601-667`, `app/chamados/models.py:3246-3256,3300-3313`.

1. Dentro do `atomic` do futuro escritor, enumerar as empresas do grupo, inclusive inativas.
2. Adquirir `travar_entrega(empresa_id)` por PK crescente para todas elas.
3. Adquirir a linha da pessoa por `PerguntaDisputa.trava_na_ordem(colaborador_id)`.
4. Reler a pessoa, o cadastro, os mensais, suas listas, marcas, histórico, episódio, momento e montagem.
5. Manter as travas até o fim da futura gravação do B1e.

A aquisição ordenada de empresas tem precedente em `app/ponto/services/fechamento.py:794-800`. A ordem estipula todas as empresas antes do primeiro colaborador. `app/folha/export.py:632-667`.

Os escritores que precisam disputar essas mesmas linhas são:

- Mensal da tela. `app/folha/views.py:214-218`.
- Mensal do comando. `app/folha/management/commands/regerar_txt_dominio.py:66-70,123-136`.
- Marcar e desfazer paga fora. `app/folha/services/competencia_paga.py:93-137`.
- Edição cadastral e transferência formal, pela trava do colaborador em `salvar_inteiro`. `app/colaboradores/services/colaborador.py:72-90,152-162`, `app/colaboradores/views.py:1553-1584,1632-1652`.

Travar apenas a empresa atual deixaria descoberta uma emissão mensal concorrente em outra empresa. As linhas de participantes podem ainda nem existir, motivo pelo qual a trava de entrega é necessária. `app/folha/models.py:248-258`, `app/folha/export.py:601-621`.

Se o conjunto de empresas mudar durante a aquisição, recusar ou recomeçar a transação inteira. Há precedente para recusar uma empresa descoberta depois de adquirir o colaborador. `app/chamados/management/commands/backfill_fio_morto_e4b.py:175-183,467-478`.

A criação de empresa não usa uma trava global de catálogo. Garantias sobre escritores externos às portas examinadas estão [nao verificado]. `app/colaboradores/services/estrutura.py:17-26`.

A leitura da tela chama somente o veredito de leitura. O B1d prepara a entrada travada para o B1e, que será dono da transação completa.

## 4. A saída sem célula — P-5

O silêncio atual tem **duas causas**:

- A data sem célula e sem vínculo é descartada antes de examinar se é a saída. `app/folha/export.py:1488-1489`.
- A condição `not _dia_dem` exclui o dia da demissão do ramo sem célula. `app/folha/export.py:1490-1493`.

A alteração deve acontecer no produtor `_dias_sem_decisao`, usando seu próprio `_retem` para publicar `sem_celula` na saída passada de pessoa efetivamente desligada, inclusive quando não há vínculo naquele dia. O retentor dos ativos e agendados conserva sua regra. `app/folha/export.py:1396-1404,1472-1503`.

Convém importar o módulo `desligamento` no escopo do módulo e preservar os imports existentes dos dois embrulhos. Isso conserva os mocks e a guarda AST das portas. `app/folha/tests/test_lei_desligado_nao_trava.py:202-227`.

A isenção atual da auditoria permanece aplicável aos demais dias. Na saída sem célula e sem batida, o veredito informa a ausência de ato a lavrar, inclusive para o isento. A guarda existente do informativo do isento encontra-se em `app/folha/export.py:1413-1419`.

**Censo dos leitores de `informativo_rescisao`:**

- Raio-X individual, `o_que_segura`. `app/folha/fora_da_folha.py:367-375`.
- Retrato da folha. `app/folha/retrato_folha.py:1490-1518`.
- Posição da gaveta da rescisão. `app/folha/services/rescisao.py:96,136`.
- Montagem do TXT individual. `app/folha/services/rescisao_txt.py:107`.

Um teste existente do B1c deverá acompanhar a mudança aprovada. Ele espera somente `[ONTEM]` no informativo do efetivado e deverá esperar também a data passada da saída sem célula. `app/folha/tests/test_rescisao_txt.py:349-361`.

## 5. A data de início

A regra é comparar a data do desligamento com a data de início da empresa, inclusive ao consultar a competência anterior.

| Início cadastrado | Saída | Resultado pela regra de x_1 |
|---|---|---|
| Nulo | 27/12 | Recusa |
| 28/12 | 27/12 | Recusa |
| 27/12 | 27/12 | Satisfaz a condição inicial |
| 26/12 | 27/12 | Satisfaz a condição inicial |

A decisão precede as demais regras de geração, inclusive na correção. `app/docs/LEIS.md:763`, `app/docs/CORTES.md:2215-2216`.

**Encaixe necessário:** como o campo ainda inexiste e `app/colaboradores/` está expressamente fora do B1d, o serviço recebe uma data explícita, sem valor padrão. A futura porta de emissão terá de obtê-la do cadastro verdadeiro e relê-la sob trava. A criação e integração desse campo continuam pendentes. `app/colaboradores/models.py:40-175`, `app/docs/LEIS.md:64`.

## 6. PEDIDO PRONTO DO CONSTRUTOR

---

PAPEL: construir

OBRA: TXT-RESCISAO-DOMINIO, fatia 1, lote B1d, veredito, momento e trava por pessoa.

APETITE: 1 passada, até 400 linhas que entram, sendo no máximo 180 de produção e 220 de teste. Contar as inclusões separadamente. A fatia 1 inteira tem 2 voltas de correção. Teto proposto nesta leitura, conforme o apetite comum de x_2. [nao verificado]

BASE: @H@ (B1c aceito). COPIA: @W@ (HEAD = BASE, limpa).

x_1: contrato, que manda. x_2: pedido anterior do B1d e matriz vermelha. x_3: emenda da prévia, P-4 a P-6. x_4: decisões da sessão. x_5: entrega do B1c. x_6: modelo de forma. x_7: esta leitura, especialmente o achado de cadastro e os testes vizinhos da seção 7. [nao verificado]

CASO-DE-ORIGEM: pessoa desligada após a data de início, com saída passada sem célula nem batida, 60 minutos de HE lavrados no recorte e demais condições satisfeitas → prévia final, 1,00 h, saída informativa, nenhuma falta criada e geração permitida. `app/folha/export.py:1488-1500`, `app/folha/services/rescisao_txt.py:89-125`.

ARQUIVOS: `app/folha/services/rescisao_veredito.py` (novo), `app/folha/export.py`, `app/folha/tests/test_rescisao_veredito.py` (novo), `app/folha/tests/test_rescisao_txt.py` (ajuste estritamente decorrente de P-5, em `:349-361`). O módulo próprio conserva a importação leve do serviço atual. `app/folha/services/rescisao.py:1-16`, `app/folha/tests/test_rescisao_periodo.py:35-75`.

leitores:
- `app/folha/export.py:670-708`, `app/folha/models.py:293-330` — K6, eleição e vigência do mensal.
- `app/folha/models.py:134-142,233-258` — carimbo da lista e participante pelo cadastro da pessoa.
- `app/folha/models.py:78-103`, `app/folha/services/competencia_paga.py:23-63` — marca externa ativa e precedência da fonte no K10.
- `app/colaboradores/models.py:548-589`, `app/colaboradores/views.py:1632-1652` — transferência formal com mudança de empresa.
- `app/folha/models.py:261-289` — arquivo e participante da rescisão por episódio.
- `app/folha/services/rescisao.py:12-16`, `app/ponto/janelas.py:78-85`, `app/folha/export.py:54-60,998-1006` — competência original, anterior e destino mensal.
- `app/colaboradores/services/desligamento.py:27-49` — desligamento efetivado.
- `app/chamados/veredito_lavrado.py:95-104`, `app/config/settings/base.py:93-96` — dia civil local.
- `app/escala/alimentacao.py:54-80`, `app/escala/models.py:2018-2023` — célula e carimbo.
- `app/ponto/turnos.py:3041-3069,3314-3353,3400-3409` — dia da batida e turno encerrado.
- `app/ponto/services/dia_pago.py:917-940` — linhas diárias lavradas.
- `app/folha/services/rescisao_txt.py:44-125` — montagem única, exclusões e recusas do B1c.
- `app/folha/export.py:1407-1419,1444-1503` — informativo.
- `app/colaboradores/models.py:40-175` — cadastro da empresa, com data de início ainda pendente.

escritores:
- Nenhum escritor novo de dinheiro, cadastro ou arquivo. `app/folha/services/rescisao_txt.py:44-125`.
- `app/folha/views.py:214-218`, `app/folha/management/commands/regerar_txt_dominio.py:66-70,123-136` — mensal.
- `app/folha/services/competencia_paga.py:93-137` — marca externa.
- `app/colaboradores/services/colaborador.py:72-90,152-162`, `app/colaboradores/views.py:1553-1584,1632-1652` — cadastro e transferência.
- `app/folha/export.py:601-667`, `app/chamados/models.py:3246-3256,3300-3313` — portas existentes de trava que o B1d reutiliza.

decisoes:
- D-1. Uma resposta individual em memória, com identidade, saída, competência, momento, `pode_gerar`, motivos, confirmação exigida, referências aos arquivos e montagem do B1c. A leitura será compartilhada pela gaveta e emissão. `app/folha/models.py:261-289`, `app/folha/services/rescisao_txt.py:44-125`.
- D-2. A data inicial explícita da empresa é a primeira condição. Nula ou posterior à saída recusa. Igual satisfaz. Aplica-se à competência anterior e à correção. O campo persistido ainda falta na BASE e sua integração é dependência do B1e. `app/colaboradores/models.py:40-175`, `app/docs/LEIS.md:64,763`.
- D-3. Consultar os mensais da competência transversalmente às empresas. Usar K6 para vigência e a lista guardada para participação por PK. Presença vigente recusa, mesmo após mudança de código ou empresa e mesmo quando a pessoa entrou sem linhas. `app/folha/export.py:670-708`, `app/folha/models.py:233-258`.
- D-4. Lista sem carimbo significa desconhecida. Lista carimbada vazia ou sem a pessoa prova sua ausência apenas naquele arquivo. Regenerar resolve quem consta no vigente e preserva dúvida relativa ao legado antigo para quem ficou fora. `app/folha/models.py:134-142,233-245`.
- D-5. Participação somente em substituído ou invalidado, e mensal legado desconhecido, exigem confirmação e motivo escrito por pessoa. Devolver nome e data dos arquivos pertinentes. Invalidar o último mensal não reativa o anterior. `app/folha/models.py:182-201,293-330`.
- D-6. Marca externa ativa da empresa e competência barra a primeira geração, ainda quando há TXT vigente de outras pessoas. A correção do mesmo episódio conserva a exceção P-6. Participação mensal vigente continua barrando correção. `app/folha/models.py:78-103,270-289`, `app/folha/services/competencia_paga.py:23-63`.
- D-7. Transferência formal entre empresas na competência acrescenta incerteza e exige confirmação e motivo. Usar o histórico e o marcador existente de mudança de CNPJ. Mudança somente de posto não satisfaz esse predicado. `app/colaboradores/views.py:1632-1652`, `app/colaboradores/tests/test_colab_views_s109.py:152-188`.
- D-8. A competência anterior recebe a mesma leitura individual. Quando a pessoa não consta do vigente, indicar o caminho mensal conforme H12, conservando as informações de incerteza e marca de paga pertinentes. Se consta, indicar aquele arquivo. `app/ponto/janelas.py:78-85`, `app/folha/export.py:54-60,998-1006`.
- D-9. A rescisão anterior que habilita correção é a vigente da própria pessoa e do mesmo desligamento. Sem mudança, segunda via do arquivo guardado. A correção exige motivo e uma prévia nova. Outro episódio não habilita correção. `app/folha/models.py:261-289`.
- D-10. P-4. Agendado, somente data registrada ou saída na data civil de hoje são parciais. Usar `esta_desligado`, `_hoje(agora)` e o limite de ontem. `app/colaboradores/services/desligamento.py:27-49`, `app/chamados/veredito_lavrado.py:95-104`, `app/relatorios/cartao_pela_celula.py:37-39`.
- D-11. Passada a saída, célula existente sem julgamento ou batida da jornada sem linha lavrada tornam a prévia parcial até a véspera. Folga ou falta julgada satisfazem a condição de julgamento. Sem célula e sem batida, a saída passada é final e informativa. A inexistência de célula, sozinha, não cria exigência de lavratura. `app/escala/models.py:2023`, `app/ponto/services/dia_pago.py:917-940`, `app/ponto/turnos.py:3406-3409`.
- D-12. P-5. Publicar a saída sem célula pelo produtor `_dias_sem_decisao`, inclusive sem vínculo naquele dia, para desligado efetivado e data passada. Preservar o formato e o motivo `sem_celula`, usando `_retem`. Preservar os retentores e o informativo dos outros dias. `app/folha/export.py:1407-1419,1444-1503`.
- D-13. Chamar exclusivamente `montar_rescisao_txt` para a prévia. Respeitar a data final aplicada, turno ainda em curso, ausência de dia encerrado, recusas de código, número indisponível e arquivo vazio. HE pendente permanece informativa e fora do pagamento. `app/folha/services/rescisao_txt.py:44-125`.
- D-14. A terceira situação é `ja_gerada`, com arquivo, autoria e data guardados. A correção consulta adicionalmente o veredito e montagem atuais. Rescisões históricas de outros episódios continuam identificáveis para o aviso da futura gaveta. `app/folha/models.py:261-289`.
- D-15. Disponibilizar entrada travada para o B1e: dentro do atomic do chamador, `travar_entrega` para todas as empresas do grupo por PK crescente, depois `PerguntaDisputa.trava_na_ordem` para a pessoa e releitura completa. Catálogo alterado durante aquisição exige recomeçar ou recusar a transação. `app/folha/export.py:601-667`, `app/chamados/models.py:3246-3256,3300-3313`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:175-183,467-478`.
- D-16. A entrada de leitura da tela nunca adquire trava nem grava. A operação travada conserva a mesma função de veredito. `app/folha/tests/test_rescisao_txt.py:363-381`.

RED (`app/folha/tests/test_rescisao_veredito.py`):

Cada esperado vem das regras de x_1, x_2 e x_3, pela L-110. `app/docs/LEIS.md:138`.

- R-1. Mensal de outra pessoa vigente, desligado ausente da lista completa, demais condições satisfeitas. Esperado `pode_gerar=True`. Plantar: barrar pelo K10 booleano. `app/folha/services/competencia_paga.py:23-63`.
- R-2. Pessoa entrou no vigente com zero linhas. Esperada recusa com aquele arquivo. Repetir alterando empresa e código posteriormente. Plantar: pesquisar pela empresa atual, pelo código Domínio ou pelo conteúdo do TXT. `app/folha/models.py:233-258`.
- R-3. Duas pessoas com o mesmo código, somente uma participante. Esperada recusa exclusivamente para a participante. Plantar: identificar por código. `app/folha/tests/test_rescisao_esquema.py:105-114`.
- R-4. Mensal legado, regenerado com lista sem P e com Q. Esperado P continuar incerto, Q barrado. Lista completa vazia isolada permite ausência comprovada. Plantar: confundir lista desconhecida com vazia ou apagar a dúvida antiga. `app/folha/models.py:134-142,233-245`.
- R-5. P consta apenas de substituído ou invalidado. Esperada exigência de confirmação e motivo não vazio, com nome e data do arquivo

[truncado em 20000 de 31600 caracteres]

## 27/12 19:24 · sessao 4db177e86a96 · - · - · origem=Ronald (tmux)

**A1 confirmado.** A gaveta utiliza o universo do titular independentemente do perfil gestor. O detalhe veta o carimbo por `not gestor`, apesar de já restringir a escrita ao universo autorizado. O detalhe GLPI também exclui todas as notas locais quando `gestor=True`. Corrigir ambos os pontos para que o titular gestor receba e carimbe exatamente as próprias notas apresentadas. Proteger ausência de vínculo, registro local ausente, internos e outros titulares. `app/chamados/views_arquivar.py:200-223`, `app/chamados/views.py:248-253,257-302`, `app/chamados/services/janela_colab.py:49-53`.

**A2 confirmado.** O serviço atualiza o ticket no objeto local e no banco. A abertura ainda encaminha o PK à rota que exige ticket nulo. A escolha correta está em `_meus_arquivados.html:29`. Extrair essa escolha para uma função compartilhada por abertura e pelas duas gavetas, usando `next_para` para conservar o envelope. `app/chamados/services/abertura.py:112-122`, `app/chamados/services/vinculos.py:106-119`, `app/chamados/views.py:220,395-396`, `app/templates/chamados/partials/_busca_arquivados.html:43`, `app/core/templatetags/nav_extras.py:91-106`.

**REDs próprios A:**

- Titular gestor abre pelo href da própria gaveta, local e GLPI. Nota humana presente no HTML, carimbo preenchido. Replantar `not gestor` e a supressão de notas locais do GLPI. Gestores alheios com e sem vínculo, internos, POST e falha de renderização conservam carimbos nulos. `app/chamados/tests/test_chamado_interno_colab.py:282-300,437-484`.
- Concorrência nos dois detalhes, inclusive titular gestor. Primeira mensagem carimbada, segunda inserida imediatamente antes do escritor permanece nula. Replantar remoção do filtro `pk__in`. `app/chamados/tests/test_chamado_interno_colab.py:398-417`.
- POST de abertura com sucesso GLPI seguido até a conversa correta, 200, inclusive colisão PK/ticket. GLPI indisponível segue para detalhe local 200. Replantar destino fixo local. `app/chamados/tests/test_abrir_chamado_caracterizacao.py:106-130`.
- Link admin com ticket abre o GLPI e preserva Voltar. Replantar destino fixo local. `app/core/tests/test_selo_volta_ao_contexto.py:506-545`.

**Apetite A:** 45 linhas produção, 110 teste, entradas e saídas [nao verificado]. Arquivos de produção mínimos propostos `views.py`, `chamados/utils.py`, `chamados/templatetags/chamados_tags.py` e os dois partials Arquivados. Helper único recebendo PK e ticket distingue as rotas. Tag fina permite chamar o helper com os campos das fixtures dict do selo, mantendo `next_para`.

**Vizinhos:**

- `app/chamados/tests/test_chamado_interno_colab.py:437-484` altera a expectativa de carimbo nulo para próprio titular gestor pela frase do aval “abrir a conversa marca como lida”.
- `app/chamados/tests/test_chamado_interno_colab.py:533-570` conserva poderes administrativos em internos.
- `app/core/tests/test_selo_volta_ao_contexto.py:506-545` usa dict sem ticket nos testes de volta. Incluir as duas gavetas por ticket. `:608-615` inspeciona o primeiro `if` do detalhe GLPI, que deve continuar sendo o alias com `destino_volta`.
- `app/chamados/tests/test_rotulo_do_estado_um_nome.py:402-438` conserva a porta de resposta exclusiva ao titular comum. O ajuste do carimbo não modifica seus controles.
- `app/colaboradores/tests/test_volta_calendario_chamado.py:169-192` conserva alias, query, app e envelope GLPI.
- `app/chamados/tests/test_bo_rotulo_encerrado.py:313-340` conserva conteúdo administrativo com GLPI disponível e indisponível.
- `app/core/tests/test_selo_performance.py:406-417,424-428,538-554` conserva tetos. A seleção da rota utiliza dados já carregados e demanda zero consulta nova.

Nenhum arquivo alterado ou teste executado. Confirmação Git e execução [nao verificado]. [nao verificado]

## 27/12 19:23 · sessao 67bf6e6a287f · - · - · origem=Ronald (tmux)

**Parte B web conferida.**

- Unitária recebe PK do chamado pela URL, aceita GET e atualmente carimba todas as notas DP/RH do chamado autorizado. Deve exigir POST e IDs explícitos das mensagens materializadas. `app/chamados/views.py:1238-1247`
- Lote recebe PKs de chamados por POST e carimba todas as notas DP/RH desses chamados. Deve passar a receber `followup_ids`, conservando o filtro de titularidade e o escritor único. `app/chamados/views.py:1250-1263`, `app/chamados/services/nota.py:132-139`
- O cartão já apresenta as mensagens novas fora da conversa recolhida. Acrescentar seu PK nessa caixa permite ao navegador enviar exclusivamente os IDs apresentados na aba aberta, sem consulta adicional nem novo predicado. `app/templates/chamados/partials/_card_atendimento.html:61-66`, `app/chamados/services/fio.py:587-596`
- Retirar `chamLidos`, confirmar somente mediante POST bem-sucedido e permitir repetição. Preservar compatibilidade JavaScript com Safari antigo e a restauração de aba por URL. `app/templates/chamados/meu_atendimento.html:156-188,206-224`, `app/chamados/tests/test_contract_js_colab_legado.py:12-23`
- Mensagem concorrente possui PK ausente da fotografia enviada e permanece com carimbo nulo. O escritor conserva a idempotência. `app/chamados/services/nota.py:132-139`

Testes diretamente afetados, selos estruturais, dublês, estimativa e REDs detalhados foram encaminhados ao agente principal. Execução dos testes e comportamento em binários antigos [nao verificado]. [nao verificado]

## 27/12 19:23 · sessao c93a32a250eb · - · - · origem=Ronald (tmux)

**GET nativo** — `/api/chamados/v2/` usa o titular autenticado, seleciona a janela e hoje carimba todo DP/RH acessível antes da serialização. Acumular os PKs dos followups efetivamente incluídos e passá-los ao escritor existente após materializar a resposta. Preservar `novo` e `nao_lidos` da fotografia anterior ao carimbo. `app/api/views.py:960-981,1004-1032,1114-1176`, `app/chamados/services/nota.py:132-139`

**RED** — mensagem entregue recebe carimbo, antiga ou arquivada ausente permanece nula, assim como outra nota inserida no mesmo chamado imediatamente antes da escrita. Plantar carimbo global, carimbo por chamado inteiro e carimbo anterior à serialização. `app/chamados/tests/test_chamado_interno_fatia2.py:170-182`, `app/api/views.py:1032`

**Vizinhos** — modificar intencionalmente a expectativa de leitura dos antigos e arquivados ausentes pelo aval B. Preservar os testes de juiz único, idempotência, ordenação, correção e teto de consultas. Adaptar o dublê AST da serialização para receber eventual novo acumulador. `app/docs/CORTES.md:2279`, `app/chamados/tests/test_c2_endpoints_janela.py:59-84`, `app/chamados/tests/test_porta_nota_do_fio.py:235-239`, `app/folha/tests/test_os6_botao_do_dia_c6.py:302-321`, `app/api/tests/test_rotulo_da_espera_no_app.py:261-320,437-450`, `app/ponto/tests/test_contract_no_batida_date.py:149-152`

**App 34/iPhone** — ambos leem chaves antigas de `/api/me/`, mediante os dois kernels. Qual porta de Chamados cada aparelho efetivamente chama e seu percurso físico até Arquivados estão [nao verificado]. Existe a ponte autenticada até Meu Atendimento, cujo destino já é entregue pelo painel 35. A correção do GET v2 beneficia qualquer cliente que o consuma sem exigir atualização. O número e sua supressão legada pertencem ao passo 4. `app/docs/CORTES.md:1812,1906-1913,2279`, `app/api/views.py:323-327,368-383,2997-3023`, `app/api/views_core.py:309-313,354-367`, `app/core/views.py:1241-1276`, `app/api/painel_do_app.py:49-50`

Leitura somente. Execução dos REDs, aplicativos e produção [nao verificado].

## 27/12 19:23 · sessao 30a11838264a · - · - · origem=Ronald (tmux)

Censo A1–A3, A8 e A10 concluído em leitura, com referências e decisões técnicas encaminhadas à sessão principal. Nenhum arquivo foi alterado.

Achados que merecem atenção especial:

- A leitura da HE deve consultar a medição atual, inclusive quando o retrato nasce depois da publicação. `app/ponto/services/he_pendente_lavrado.py:313-346`
- Uma pessoa pode ter HE do mesmo dia em dois retratos legítimos. A chave visual atual colapsa essas identidades. `app/chamados/services/resolver.py:80,284`, `app/chamados/tests/test_reconstruir_lista_resolver.py:491-510`
- A referência e o instante da resposta permitem recuperar texto histórico pelo leitor composto. Recusas empatadas no instante exigem retorno coerente à leitura viva quando a resposta histórica não puder ser recuperada. `app/chamados/models.py:5031-5071,5157-5171`
- O marcador de paginação deve incorporar a origem da leitura. Uma mudança de origem invalida o marcador e reinicia a sequência. `app/chamados/views_resolver.py:86-107,253-267`
- Existe molde para recortar o retrato HE antes de enriquecê-lo, aproveitável na sobreposição das pessoas pendentes. `app/chamados/services/resolver_he.py:20-37`
- O custo resultante para 1, 5 e 20 pessoas pendentes permanece [nao verificado].

## 27/12 19:23 · sessao 7e76127df0b5 · CENTRAL-DE-ACAO-LISTA-F4 · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 10 | proximo: completar dossie da F4 | onde: .claude/skills/fila-e-dossie/SKILL.md:32
ITENS: 1 verde | 2 verde | 3 verde | 4 verde | 5 verde | 6 verde | 7 verde | 8 verde | vez verde | proibido verde | pronto verde [nao verificado]

**DIVERGENCIA**

Nenhuma contradição demonstrada entre o aval e as regras vigentes examinadas.

**OBSERVACAO**

1. **Itens (1) e (3).** A LEI-AKITA 2 exige a mesma autoridade. A tabela já nasce da fonte comum `montar_casos`, e a gaveta consulta os mesmos juízes. A leitura ao vivo é compatível com essa lei. Preservar também o filtro universal e o recorte de permissões. CLAUDE.md:14-16; app/chamados/services/lista_resolver_lavrada.py:83-97; app/chamados/services/resolver.py:266-285; app/docs/LEIS-UI.md:68.

2. **Item (2).** O cron cabe no papel `lavra`, já atribuído ao `lavrar_placar_situacional`. A tabela é projeção reconstruível. O contrato de cinco linhas do rito atende à exigência, complementado pela idempotência, declaração do papel e medida da grade. .claude/skills/crons-e-tabuleiro/SKILL.md:14,31; .claude/skills/fila-e-dossie/SKILL.md:36; app/config/crons.py:426,2414.

3. **Itens (2) e (4).** O escritor já tem trava exclusiva e fotografia `REPEATABLE READ`. Hoje atualiza todas as linhas existentes e devolve `CommandError` quando ocupado. A entrega deve ajustar ambos os comportamentos e confirmar somente os avisos enxergados pela fotografia. app/chamados/services/lista_resolver_lavrada.py:183-200,217-249; app/chamados/management/commands/reconstruir_lista_resolver.py:21-26.

4. **Item (4) e Proibido.** Nem toda decisão passa por `chamados/`. O censo encontrou:
   - Perguntas, GPS e exceção passam pela transação de `chamados/views_resolver.py:405-413`; HE avulsa e coletiva têm transações próprias em `app/chamados/services/resolver_he.py:114,142`.
   - Folga de limbo e régua passam por `app/chamados/views.py:458-482`.
   - Aprovar e rejeitar ausência postam diretamente em `ponto/`. app/chamados/services/resolver_caso.py:252-256; app/ponto/views.py:2801,2902.
   - Resolver o dia, decidir justificativa e confirmar ou desfazer troca também alcançam portas de `ponto/`. app/templates/ponto/partials/_veredito_dia.html:15,47; app/ponto/services/veredito_celula.py:353-387; app/ponto/views_troca_de_plantao.py:92-132.
   - Há encaixe técnico sem editar `ponto/` ou `folha/`: observadores transacionais em `chamados/signals.py`, já carregado pelo aplicativo. Ausência, justificativa e célula têm gravações observáveis dentro do ato. app/chamados/apps.py:8-10; app/ponto/services/ausencia.py:1198; app/ponto/services/justificativa.py:446,791; app/ponto/portas/celula.py:805,1786.
   - O consumidor atual da ausência roda após o commit e, sozinho, seria insuficiente. O dossiê precisa fechar a cobertura dos observadores, dos atos coletivos e do sinal de falha antes de liberar o construtor. app/ponto/signals.py:289-311; CLAUDE.md:25.

5. **Item (5).** As medidas fornecidas sustentam deixar a reconstrução fora da espera do clique. O critério de duração da decisão continua obrigatório. x_1_aval.txt:10.

6. **Item (6).** São 377 ocorrências de divergência entre o marco cobrado e o marco da ATA. A função registra a discordância e conserva a precedência do primeiro. São 54.288 registros por dia em 144 voltas. A correção da medida amplia o trabalho, sem mudar o aval. Preservar erro novo e observar a L-062 caso haja silenciamento. x_7_rito_da_sessao.txt:12; app/chamados/services/materializacao.py:596-605; app/docs/LEIS.md:98.

7. **Item (7).** A prova corresponde à troca de leitura de uma projeção. A conferência da resposta recusada durante a abertura permanece expressamente incluída. app/docs/BACKLOG.md:3059; x_1_aval.txt:12.

8. **Item (8) e Pronto — condição herdada.** Permanece a prova com **5.000 pessoas e 46 mil casos sintéticos**, em passo próprio da pista, incluindo abertura, Ver todos, filtro e página seguinte. O aval emenda as 24 comparações, mas conserva expressamente o restante. Incluir essa medição no rito e no Pronto. app/docs/CORTES.md:2491,2501; x_1_aval.txt:5,13. Os 31 atos e os adicionais continuam pertencendo à F3. app/docs/CORTES.md:2550.

9. **QUEM E COMO e VEZ.** O rito contempla dossiê, RED, mutantes, Opus no cron, inteira certificada, leitura final e pouso. A dependência da F3 e as 24 comparações registradas no BACKLOG estão expressamente emendadas. CLAUDE.md:175-178,333-337; app/docs/BACKLOG.md:3062; x_7_rito_da_sessao.txt:2-11. Mantém-se o exame de arquivos em comum no dossiê. .claude/skills/fila-e-dossie/SKILL.md:34.

10. **Pronto.** As três voltas efetivas satisfazem a exigência de primeiro efeito real do cron, desde que registradas com arquivo e hora. .claude/skills/raias-e-pouso/SKILL.md:68-72.

**NAO VERIFICADO**

- Contrato original `contrato_lista/r.md` e `contrato_lotes.md`, herdados por x_3. Eventuais condições adicionais nesses documentos [nao verificado].
- Registro dos avais das 16:45, 17:40 e 18:00 no CORTES.md, estado do c10 e fechamento efetivo da janela do registro [nao verificado].
- Números de produção, capacidade da grade e cobertura integral dos avisos transacionais dependem das medidas e provas da sessão [nao verificado].

## 27/12 19:22 · sessao c3ea3248041b · - · - · origem=Ronald (tmux)

- P-5 deve conservar a emissão de `sem_celula` pelo `_retem`, dentro de `_dias_sem_decisao`, acrescentando a saída efetivada e passada antes do descarte por ausência de vínculo. O retentor de ativos mantém a regra atual. `app/folha/export.py:1394-1419,1444-1500`.
- Preservar os imports locais existentes dos dois leitores. Mover `esta_desligado` diretamente para o topo quebraria o mutante que substitui a função no módulo de origem. Um import do módulo no topo, consultado pelo novo ramo, preserva o mutante e o selo AST. `app/folha/tests/test_lei_desligado_nao_trava.py:202-227`, `app/colaboradores/services/desligamento.py:28-42`.
- O selo AST exige chamada única do produtor, retorno direto, códigos exatos e ausência de emissão paralela. `app/folha/tests/test_retrato_por_que_por_dia.py:949-984,1088-1105,1207-1227`.
- B1c contém um teste cujo esperado muda pela P-5. O informativo do efetivado passa a incluir a saída sem célula além da pendência anterior. `app/folha/tests/test_rescisao_txt.py:19-23,349-361`.
- Guardas de custo e pureza incluem `app/folha/tests/test_rescisao.py:841-879`, `app/folha/tests/test_export_vigente.py:85-97`, `app/folha/tests/test_he_retem_so_o_colab.py:553-579`, `app/folha/tests/test_gestao_folha.py:347-375`, `app/folha/tests/test_rescisao_txt.py:363-381`, `app/folha/tests/test_retrato_folha_quadros.py:1477-1485`, `app/folha/tests/test_retrato_por_que_por_dia.py:1464-1565`.
- K10 conserva duas consultas individuais ou em lote e prioridade da fonte TXT. `app/folha/tests/test_competencia_ja_paga.py:103-148,281-340`. Foto da lista mensal e selo AST dos dois escritores em `app/folha/tests/test_lista_do_mensal.py:231-271`.
- Guardas de fonte adicionais em `app/core/tests/test_selo_leitores_de_desligamento.py:183-216`, `app/core/tests/test_selo_bolha_nao_importa.py:27-44`, `app/ponto/tests/test_contract_no_batida_date.py:419-435`, `app/ponto/tests/test_tripwire_bocais_apuracao.py:7-35`, `app/core/tests/test_medida_turno_do_par.py:528-572`, `app/folha/tests/test_e4_parte5_dinheiro.py:116-140`, `app/folha/tests/_inventario_c3_mutantes.py:98-165,237-281`.
- A catraca de medição permite deslocamento de linhas se identidade e quantidade de ocorrências permanecem iguais. `app/core/tests/test_medida_turno_do_par.py:558-572`. Outros testes com offsets literais específicos de `export.py` [nao verificado].
- Execução da suíte e contagem real de consultas [nao verificado]. [nao verificado]

## 27/12 19:20 · sessao 6ac1c8de7dd4 · CHAMADOS-NAO-LIDO-FORA-DA-TELA · verificador · origem=Code

RESUMO: bloqueia 2 | fila 1 | commit 18015247e5ecd22d23f2297ad891266997065820 | proximo: corrigir passo 2 | onde: app/chamados/views.py:248

**Bloqueios**

1. O titular que também é gestor consegue abrir seus próprios Arquivados, mas a condição `not gestor` impede o carimbo. A conversa permanece não lida. Viola a entrega obrigatória pelo PRINCIPIO (CLAUDE.md:167; app/chamados/views_arquivar.py:205; app/chamados/views.py:248).
   - RED necessário: titular gestor abre uma mensagem humana pelo link de sua própria gaveta e o carimbo continua nulo. Ampliar app/chamados/tests/test_chamado_interno_colab.py:437.

2. A abertura de uma solicitação com sucesso no GLPI redireciona para o detalhe local, que exige ticket nulo e responde 404. Bug preexistente no caminho da fatia (CLAUDE.md:167; app/chamados/services/abertura.py:117; app/chamados/views.py:220,395).
   - RED necessário: seguir o redirecionamento em `test_glpi_ok_carimba_ticket` e exigir detalhe 200 com a conversa correta (app/chamados/tests/test_abrir_chamado_caracterizacao.py:115).

**Demais verificações**

- Titular comum: detalhe local e GLPI, inclusive encerrados, carimbam somente IDs materializados após renderização bem-sucedida. Mensagem concorrente permanece não lida (app/chamados/views.py:248,289,576).
- Outro titular recebe 404. Gestor e admin conservam a consulta administrativa sem carimbo novo (app/chamados/views.py:260,269,395).
- Casca e notificação conduzem à lista de atendimento. A abertura efetiva nos binários antigos e a exibição física da resposta estão [nao verificado]. (app/api/painel_do_app.py:50; app/chamados/services/acoes_chamado.py:366).
- Colisão PK/ticket: links da gaveta distinguem as rotas, e formulário e retorno do comentário usam o ticket correto (app/templates/chamados/partials/_meus_arquivados.html:29; app/templates/chamados/detalhe.html:131; app/chamados/views.py:338).
- Gaveta e contador compartilham o universo autorizado. Ainda existem `VIVOS`, contagem própria das abas e marcadores pelo predicado antigo (app/chamados/views_arquivar.py:207; app/chamados/services/pergunta_no_app.py:146; app/chamados/views.py:691).
- GET nativo ainda carimba mensagens ausentes da resposta. A porta unitária também aceita GET, e `chamLidos` permanece ativo. Pendências dos passos seguintes (app/api/views.py:1032,1114; app/chamados/views.py:1239; app/templates/chamados/meu_atendimento.html:164).

**RED**

Por inspeção, os novos testes falhariam no código anterior pelos motivos esperados: link incorreto, precedência do PK, action incorreta, ausência de mensagens locais e ausência de carimbo (app/chamados/tests/test_chamado_interno_colab.py:282,303,323,344,361,398). Execução independente [nao verificado].

**Fila 1 — ESMERIL**

- Arquivados administrativo conserva link local para chamados com ticket, sujeito ao mesmo 404 preexistente (app/templates/chamados/partials/_busca_arquivados.html:43; app/chamados/views.py:395).

Identidade Git da cópia e efeitos em produção [nao verificado].

## 27/12 19:20 · sessao 073bf9bacca7 · SMOKE-NAVEGADOR-NAO-FECHA-SALDO · leitura · origem=Code

RESUMO: achado | proximo: corrigir o transporte do vermelho no runner | onde: app/core/runner_quarentena.py:104

## 1. ENTRADA-DE-OBRA — ABRE

1. **Já faz?** Não. O runner delega a execução ao Django e as três falhas raspadas interromperam o transporte do resultado. É defeito da ferramenta de teste. `app/core/runner_quarentena.py:101-107`
2. **Quanto custa?** 13m24s + 12m39s + 13m00s = **39m03s perdidos**, além das repetições na pista3. Duração destas e impacto em produção [nao verificado]. `x_1_quedas.txt`, trechos c7, c9 e inteira_reg9.
3. **Cabe em saída existente?** Sim, no relatório normal do runner e nas portas de espera e encerramento existentes. A classificação de teste vermelho já existe. `bin/suite.sh:799-805`
4. **Depende de obra viva?** As três obras são consumidoras da ferramenta. A cura pode ficar no runner, no driver comum e na sonda da gaveta. Não há dependência de juiz de negócio identificada. Sobreposição efetiva dos arquivos nas cópias em construção [nao verificado]. `app/docs/BACKLOG.md:3062,3075,3081`
5. **Teto proposto:** um pouso, duas voltas, três curas delimitadas aos itens 2, 3 e 4. `CLAUDE.md:277-283` [nao verificado]

## 2. O resultado que não se envia

**O MagicMock nasce no próprio teste.** `CenaDaDecisao.setUp()` guarda `self.push = self.enterContext(patch(PUSH))`. A sonda herda essa classe e executa `self.subTest(casca=casca)`. O subteste transporta a referência ao teste que contém o mock. `app/chamados/tests/test_resolver_decide.py:33-37` e `app/core/tests/test_smoke_gaveta_carrega_uma_vez.py:68,86`

A porta apenas recebe o teste. O traceback já tem tratamento próprio por `tblib`. `app/core/tests/navegador_com_portas.py:44-51` e `app/core/tests/test_contract_tblib_no_paralelo.py:35-49`

### Alcance da mesma combinação de mock e subTest

| Arquivo | Métodos candidatos |
|---|---:|
| `app/core/tests/test_smoke_gaveta_carrega_uma_vez.py:86,125,172,204,271` | 4 |
| `app/core/tests/test_smoke_drawer_resposta_atrasada.py:127,145,156,163` | 3 |
| `app/core/tests/test_smoke_resolver_portas.py:840,926,932` | 3 |
| `app/core/tests/test_smoke_resolver_lista.py:333,385` | 2 |
| `app/chamados/tests/test_resolver_decide.py:109,172,237,338,459,572,896,1015,1120,1135,1179,1205,1218` | 13 |
| `app/chamados/tests/test_resolver_lista.py:112,172,193,218` | 4 |
| `app/chamados/tests/test_resolver_atos.py:80,214,230,254,487,520,534,587` | 8 |
| `app/chamados/tests/test_resolver_lista_autoridades.py:93,268` | 2 |
| **Total** | **39** |

São 39 candidatos da mesma família, sendo 12 smokes. O total de outras famílias vulneráveis e a ocorrência efetiva de falhas nesses 39 métodos são [nao verificado].

**O runner pode preservar o vermelho.** A proposta é transportar a falha por índice do teste, descrição do subteste e informação serializável da exceção. Assim a saída pode concluir com `FAIL/ERROR`, `Ran`, `FAILED` e rc 1, que a pista já reconhece. A implementação interna do resultado remoto do Django está [nao verificado]. `app/core/runner_quarentena.py:101-107` e `bin/suite.sh:799-805`

## 3. Os três segundos

A sonda aguarda uma **nova seção da mesma pessoa e do mesmo caso, com o aviso visível “Dia resolvido”**. Em seguida, exige calendário novo e ausência de pedidos HTMX pendentes. `app/core/tests/test_smoke_gaveta_carrega_uma_vez.py:153-168`

Nesse intervalo:

- O servidor executa o veredito, reconcilia o dia e responde 204. `app/ponto/views.py:3633-3673`
- A Resolver relê os casos, o dia e a escala, renderizando a gaveta. `app/chamados/views_resolver.py:304-369`
- A nova seção dispara `contexto-volta:conteudo`, apresenta o aviso e carrega o calendário por HTMX. `app/templates/chamados/partials/_js_resolver.html:466-501` e `app/templates/chamados/partials/_resolver_pessoa.html:157-161`

**O sinal de conclusão já existe.** A identidade da nova seção e o aviso visível encerram a etapa. A casa já possui espera por predicado semântico com orçamento global de 110s, dentro dos 120s do processo, incluindo testes de resposta após quatro segundos e etapa que nunca termina. `app/core/tests/test_smoke_resolver_portas.py:51-61,85-94,119-143`

Os dois anexos mostram POST 204 e GETs 200 posteriores. O tempo individual das requisições e o instante da atualização do DOM são [nao verificado].

### Censo — sete sondas com teto curto de 10 ms por volta

- 300 — `app/core/tests/test_smoke_gaveta_carrega_uma_vez.py:44`
- 300 — `app/core/tests/test_smoke_resolver.py:128`
- 200 — `app/core/tests/test_smoke_gaveta_do_posto.py:60`
- 200 — `app/core/tests/test_smoke_supervisao_campo.py:69`
- 150 — `app/core/tests/test_smoke_painel_campo.py:43`
- 200 — `app/chamados/tests/test_atalho_he_na_central.py:605`
- 200, recursivo — `app/colaboradores/tests/test_ui_vinculo_mostra_calendario.py:344`

Duas variantes de 50 × 20 ms aparecem em `app/ponto/tests/test_smoke_clique_tipo_ausencia.py:64` e `app/escala/tests/test_smoke_clique_wizard_preview.py:89`.

## 4. O zumbi

O driver publica o veredito, manda SIGTERM ao Chromium e encerra o Node sem aguardar a saída do navegador. O Python aplica SIGKILL ao grupo e espera até cinco segundos pelo encerramento. `app/core/tests/smoke_feriado_chromium.js:56-71` e `app/core/tests/smoke_processo.py:16,65-127`

A terceira queda demonstra que a leitura encontrou um líder em Z com mais de uma thread, condição explícita para incluí-lo entre os vivos. `app/core/tests/smoke_processo.py:92-110`

O mecanismo possível é o líder morrer antes das demais threads, com alguma delas ainda terminando ou retida em espera não interrompível no kernel. Qual dessas situações ocorreu e por que excedeu cinco segundos [nao verificado].

A distinção exige observar os estados e o progresso das threads individuais. A guarda atual descarta o zumbi solitário e mantém vermelho o líder Z com outra thread viva, deliberadamente. `app/core/tests/test_smoke_processo_prazo.py:245-284`

## 5. CURA — em ordem

1. **Transporte:** corrigir o resultado remoto para associar a falha serializável ao teste e ao subteste. `app/core/runner_quarentena.py:104`
2. **RED:** mock em atributo do teste, subteste deliberadamente falho e vizinho verde, exigindo execução paralela completa, identificação da falha e rc 1. `app/core/tests/test_contract_tblib_no_paralelo.py:35-49`
3. **Espera:** reutilizar o orçamento global e o predicado de conclusão da gaveta. `app/core/tests/test_smoke_resolver_portas.py:51-94`
4. **RED:** relógio controlado, resposta retida além de três segundos e liberada com DOM correto. Uma resposta nunca liberada deve vencer o prazo em vermelho. `app/core/tests/navegador_com_portas.py:139-176`
5. **Encerramento:** aguardar a confirmação de saída do Chromium no driver, dentro do orçamento existente, preservando a limpeza forçada do grupo. `app/core/tests/smoke_feriado_chromium.js:56-71`
6. **RED:** controlar o evento `exit` do filho e exigir que o Node o aguarde. Preservar o vermelho para descendente resistente e Z multithread persistente. `app/core/tests/test_smoke_feriado_chromium_encerramento.py:511-543` e `app/core/tests/test_smoke_processo_prazo.py:272-284`
7. **Guarda comum:** preservar os vermelhos de tela travada, resposta incorreta, carga duplicada, erro de console e grupo ainda vivo. `app/core/tests/test_smoke_gaveta_carrega_uma_vez.py:98-113` e `app/core/tests/smoke_processo.py:113-127`

Os REDs propostos ainda não foram executados. Resultado [nao verificado].

## 27/12 19:19 · sessao 552966365b5f · - · - · origem=Ronald (tmux)

A trava cabe na ordem existente. Para a emissão ou correção, no `atomic` do chamador:

1. Enumerar todas as empresas do grupo, inclusive inativas, e chamar `travar_entrega` por PK crescente. A participação mensal atravessa empresas e seus escritores já usam essa trava. `app/folha/export.py:601-621`, `app/folha/views.py:214-218`, `app/folha/management/commands/regerar_txt_dominio.py:66-70`, `app/folha/services/competencia_paga.py:93-137`.
2. Chamar `PerguntaDisputa.trava_na_ordem(colaborador_id)`, travando somente o colaborador. Todas as empresas precedem o primeiro colaborador. `app/chamados/models.py:3246-3256,3300-3313`, `app/folha/export.py:632-667`.
3. Reler cadastro, listas, vigência, marca externa, episódio, momento e montagem. A edição cadastral e a transferência formal usam a trava do colaborador pela porta `salvar_inteiro`. `app/colaboradores/views.py:1553-1584,1632-1652`, `app/colaboradores/services/colaborador.py:72-90,152-162`.
4. Se o conjunto de empresas cresceu ou alguma desapareceu, recusar e repetir a transação inteira. A criação de empresa não usa trava global de catálogo. Há precedente de recusa quando aparece empresa sem trava depois da aquisição do colaborador. `app/colaboradores/services/estrutura.py:17-26`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:175-183,467-478`.
5. O veredito da tela usa leitura simples. O B1d entrega a função de trava reutilizável pelo escritor B1e, mantendo a releitura e futura persistência na mesma transação. `app/folha/models.py:270-289`, `app/folha/export.py:601-621`, x_1 e x_3.

A ordenação deve ser testada com duas empresas, inclusive uma inativa, e o colaborador. Plantar aquisição apenas da empresa atual, inversão Empresa/Colaborador e veredito calculado antes das travas. Os precedentes de concorrência e ordem estão em `app/chamados/tests/test_e4c_f5_c4_red.py:1104-1202` e `app/folha/tests/test_competencia_ja_paga.py:394-411`. A catraca AST de trava única está em `app/chamados/tests/test_e1_v7_catracas.py:387-396`.

`ExportacaoDominio.invalidar` não adquire a trava por si. O chamador de produção localizado é o comando de regeneração que já tem a empresa travada. `app/folha/models.py:182-201`, `app/folha/management/commands/regerar_txt_dominio.py:66-70,136`. Escritores fora dos caminhos normais [nao verificado].

A lei escrita responde. A exceção específica da rescisão ao DINHEIRO item 3 está em `app/docs/CORTES.md:2215-2216`, enquanto a regra geral está em `.claude/skills/dinheiro-e-exportacao/SKILL.md:43-48`. A identidade e o fuso são L-080, o juiz único L-002 e a proteção do gravado L-113. `app/docs/LEIS.md:109,60,160-161`. `CLAUDE.md:194-207` estabelece que a definição técnica de encaixe não é pergunta de lei.

Nenhuma alteração, execução de teste ou concorrência real conferida. [nao verificado] [nao verificado]

## 27/12 19:19 · sessao ae780e0a5a08 · - · - · origem=Ronald (tmux)

### Autoridades existentes

- Mensal vigente: `competencia_entregue(..., registro=True)` (K6) devolve o registro válido. A eleição por `anotar_vigencia` e `so_vigentes` resolve empate por `(gerado_em, pk)` e não reativa o anterior se o último foi invalidado. `app/folha/export.py:670-708`, `app/folha/models.py:293-330`.
- Participação histórica: `ExportacaoDominioParticipante` guarda a identidade pelo cadastro, incluindo quem entrou sem linhas. O serviço novo consulta todas as empresas da competência, por `colaborador_id`. `app/folha/models.py:233-258`.
- Legado: `lista_participantes_em` nulo significa lista desconhecida. Carimbo preenchido, inclusive lista vazia, permite afirmar ausência naquela versão. Regenerar resolve a participação comprovada no vigente, preservando a dúvida relativa aos outros arquivos legados. `app/folha/models.py:134-142,233-245`, `app/folha/tests/test_rescisao_esquema.py:117-134`.
- Marca externa: consultar `CompetenciaPagaForaDoSistema` ativa diretamente, pois K10 escolhe a fonte TXT antes da marca externa. Primeira geração barrada, correção própria permitida salvo participação vigente. `app/folha/services/competencia_paga.py:23-63`, `app/folha/models.py:78-103`, `app/docs/LEIS.md:763`.
- Transferência: `HistoricoVinculo`, no intervalo aplicável, com `motivo='transferencia'` e o marcador existente `[CNPJ mudou: ...]`. Uma transferência entre postos da mesma empresa também grava esse motivo, portanto somente o motivo não prova mudança de empresa. `app/colaboradores/models.py:548-589`, `app/colaboradores/views.py:1632-1652`, `app/colaboradores/services/historico_vinculo.py:20-27`, `app/colaboradores/tests/test_colab_views_s109.py:152-188`.
- Competência anterior: `janela_anterior` (K5) e `sai_pela_rescisao` (H12). Ausência permite a via mensal, participação vigente identifica o arquivo e marca externa informa pagamento. A data de início continua sendo comparada à data da saída. `app/ponto/janelas.py:78-85`, `app/folha/export.py:54-60,988-1006`, `app/docs/LEIS.md:763`.
- Rescisão prévia própria: `ExportacaoRescisaoParticipante` pelo par `(colaborador, data_demissao)`, vigente quando `substituido_por` é nulo, com o arquivo guardado e autoria acessíveis pela FK. Histórico de PDF é outro acervo. `app/folha/models.py:261-289`, `app/folha/services/rescisao.py:56-70`.

### Achado da data de início

O campo aprovado para o cadastro da empresa ainda não existe na classe `Empresa`. O único `DateField` dela é `janela_he_desde`. `app/colaboradores/models.py:40-175`. A integração do Domínio também não contém essa data. `app/folha/models.py:336-347`.

Com `app/colaboradores/` fora do lote, a proposta é o B1d receber explicitamente a data do cadastro como parâmetro, sem valor padrão, recusar nulo ou posterior à demissão antes das demais regras e deixar sua integração ao campo persistido como dependência para o B1e. A integração ao cadastro está [nao verificado]. A lei de cadastro exige que esse campo seja efetivamente criado, com nome e leitor. `app/docs/LEIS.md:64`.

O contrato resolve as perguntas de lei. L-002 preserva fonte única, L-006 exige cadastro, L-080 preserva identidade por pessoa, L-095 dá a autoridade do dinheiro lavrado, L-097 rege HE, L-110 exige esperado pela regra e L-117 reserva lei nova ao corte literal. `app/docs/LEIS.md:60,64,109,115,117,138,140,762-764`. Nenhum juiz novo é necessário. `app/core/juizes.py:339-367`.

## 27/12 19:19 · sessao 02aedd5d52cd · GESTAO-DE-CAMPO-PAGINA-UNICA-F2 · verificador · origem=Code

RESUMO: bloqueia 1 | fila 2 | commit fd04bd56efcac591da8713e0a381a5a25ce97cde | proximo: devolver ao Ronald pelo x_1 | onde: app/templates/core/partials/_supervisores_script.html:767

## BLOQUEIOS

**B7 — A nova releitura pode desmanchar a escolha do dia.** Regressão desta volta, bloqueante pelo `CLAUDE.md:166-174`.

- Pela porta real: transferir um posto → fechar enquanto o POST demora → abrir pela última atividade → escolher ontem → terminar a transferência enquanto a leitura de ontem está pendente. `_gaveta_posto_script.html:171-188`; `_supervisores_script.html:414-416,750-767`.
- A releitura automática pede o dia anterior do campo (`defaultValue`), incrementa `serieAtividade` e invalida a escolha do usuário. A resposta substitui a seção e o endereço do PDF. `_supervisores_script.html:722-737,767`; `_painel_campo_dia.html:8-13`.
- RED proposto: ampliar `test_historico_e_dia_a_dia_releem_a_gravacao_da_gaveta_do_posto`, modo `linha`, prendendo a leitura de ontem e cobrando sua permanência após liberar a transferência. Falharia nesta versão pela sequência acima, execução [nao verificado]. `test_smoke_supervisao_campo.py:1056-1154`.
- Mesma classe de B3, duas releituras concorrentes disputando o conteúdo vigente. `_supervisores_script.html:723-737,762-767`.

## FILA

1. Permanecem o aviso de falha recuperado pelo retorno e a omissão dos nomes dos postos mudados. `_supervisores_script.html:221,574,597-598`.
2. Permanece a perda do Desfazer válido quando falha uma releitura isolada da página. `_supervisores_script.html:140-148,785-790`.

## RESPOSTAS

**1.** A cura alcança a abertura pela última atividade, inclusive durante o carregamento. O comportamento depende da origem registrada. `_supervisores_script.html:607-610,758-775`.

| Origem | Transferência termina antes | Durante a abertura | Depois da abertura |
|---|---|---|---|
| Nome ou carga da linha | GET novo | Pode conservar fotografia antiga | Só página relida |
| Dia a dia | GET novo | Releitura parcial pendente | Releitura parcial, com B7 |
| Nome em Postos | GET novo | Pode conservar fotografia antiga | Só página relida |
| Retorno pelo posto | GET novo | Depende da origem conservada | Depende da origem conservada |
| Histórico ou seu detalhe | GET novo | Releitura pendente | Releitura parcial |

`_supervisores_script.html:412-416,593-610,668-674,758-791`; `_gaveta_posto_script.html:13-23,188,289-295`.
As fotografias antigas das demais origens permanecem no caso raro aceito em x_3. A atividade também pode ficar antiga nelas. `_supervisor_gaveta.html:30-33`; `_supervisores_script.html:762`.

**2.** `guardarFoco` produz o seletor da linha pelo primeiro atributo `data-*`; `ondeEstaOFoco` produz os seletores dos postos. Apenas o botão da última atividade termina em ` [data-dia-a-dia]`. O foco é explicitamente colocado no gatilho. `_supervisores_script.html:78-87,314-335,607-609`; `_supervisores_linha.html:14`.

**3.** B3 retorna na concorrência descrita em B7. Permanecem as proteções de identidade, trava, Desfazer vencido, foco e nomes mudados relativas às leituras anteriores. `_supervisores_script.html:197-233,265,580-585,616-637,726`. Definição original de B1 e B2 [nao verificado].

**4.** As expectativas corrigidas conferem: dois quadros, três postos com supervisor e rota parcial da atividade. As demais cobranças e a comparação integral dos pedidos permanecem. `test_supervisao_campo.py:261-298`; `test_smoke_supervisao_campo.py:523-525,577,1145-1154,1763-1785`. Enter/Espaço e a espera limitada por animações corrigem o acionamento real. A espera ainda exige alvo atingível e resultado funcional. `test_smoke_supervisao_campo.py:71-77,124,892-945`. A prova instrumental fornecida em x_7 sustenta essa correção, sem certificação independente [nao verificado].

**5.** Confere pelos anexos x_3 e x_6: produto 15 + 1 = **16/40**, testes 73 + 6 = **79/160**. Diff acumulado independente [nao verificado]. [nao verificado]

**6.** Os dois itens seguem fila, sem agravamento identificado nesta volta. `_supervisores_script.html:140-148,221,574,597-598,785-790`.

## NAO VERIFICADO

Execução do RED de B7, certificação dos mutantes, HEAD independente, logs da pista e ocorrência em produção [nao verificado].

## 27/12 19:19 · sessao 04a91d34ab31 · ESCOPO-POR-BASE · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 11 | proximo: registrar corte e abrir ultima volta na vez | onde: app/docs/CORTES.md:2393

**DIVERGENCIA**

Nenhuma. A emenda literal prevalece nos limites do corte Ronald (CLAUDE.md:29-30,212-215).

**OBSERVACAO**

1. A opção (a) responde exatamente à pergunta das 16:58 e emenda a gravação prevista na fatia 1 (x_1_aval.txt:1; x_6_pergunta_do_topo.txt:1; app/docs/CORTES.md:2393).
2. “Bloqueio na leitura volta a mim” é decisão literal do Ronald. Dispensa novo LAÇO nesta volta, respeita o teto de duas voltas e mantém os portões de pouso (CLAUDE.md:212-235,277-281). [nao verificado]
3. O impacto zero admite a obra pela exceção expressa do SOLTA-O-QUE-SO-A-ORDEM-SEGURA, que exige proteção antes de conceder a tela (app/docs/CORTES.md:2375-2378).
4. `tem_acao` é o juiz existente de permissão. Cabe nele a recusa de `editar_escalas`, sem corte de juiz novo, preservando a precedência dos perfis e das demais ações (app/docs/JUIZES.md:56; app/colaboradores/mixins.py:145-170,315-325).
5. A recusa deve anteceder consultas ao objeto e travas. As três portas laterais de régua e proposta exigem prova própria, pois consultam `_is_gestor`, que aceita staff (app/escala/views.py:753-821; app/chamados/views.py:42-45).
6. B8 está confirmado estaticamente. A consulta por vínculo pertence a `defeito_folga_nao_definida`; a alimentação mensal em lote já existe. Preservar a resposta dos demais consumidores (app/escala/models.py:1508-1517; app/escala/alimentacao.py:83-103).
7. “O teto conta só as linhas que entram” está autorizado pelo novo corte e coincide com o critério registrado no TRES-RESPOSTAS. Permanece o teto de duas voltas (app/docs/PROMPTS.md:4502; app/docs/CORTES.md:2393).
8. A fatia 2 segue integralmente aprovada pelo QUATRO-RESPOSTAS-2612-2140, item (4), somente leitura, 42 portas fechadas, perfil e permissão concedidos pelo Ronald após ambas no ar. Bases permanecem como fatia 3 registrada (app/docs/CORTES.md:2431-2434,2396).
9. Os dois pré-requisitos originais constam resolvidos. A fila e a janela do registro continuam regidas pelos cortes vigentes (app/docs/BACKLOG.md:3074,3087; app/docs/CORTES.md:2397,2787-2790).
10. O rito anunciado é compatível. Manter RED primeiro, mutantes na cadeia final, caso de origem no navegador, inteira certificada, bateria, opus e merge/deploy (CLAUDE.md:23-24,150-154; app/docs/CORTES.md:897,2398-2400; .claude/skills/raias-e-pouso/SKILL.md:41-49).
11. Nenhuma outra emenda necessária. Permanece obrigatório o IMPORT-TARDIO-ANTES-DA-VM-2612-1815 antes da reserva da VM, além do registro e recibo da conferência (app/docs/CORTES.md:2361-2365; CLAUDE.md:239-242).

**NAO VERIFICADO**

- Registro literal do novo aval e texto integral do TRES-RESPOSTAS no CORTES.md de 27/12 [nao verificado].
- Árvore guardada f4e2cc526, contagem final do diff e encerramento efetivo da janela do registro [nao verificado].
- Igualdade das operações das contas atuais, ausência de gravação pelo perfil recortado e quantidade de consultas após a cura. São provas devidas na última volta [nao verificado].

## 27/12 19:19 · sessao 35bb90e6614f · - · - · origem=Ronald (tmux)

**Item 3.** A espera termina quando a gaveta nova contém a mesma pessoa, o mesmo caso e o aviso visível “Dia resolvido”. Depois exige calendário novo e HTMX sem pendências (`app/core/tests/test_smoke_gaveta_carrega_uma_vez.py:153–168`).

O servidor executa o veredito e reconcilia o restante do trecho (`app/ponto/views.py:3633–3673`), responde 204 com `HX-Trigger` (`app/core/respostas.py:177–181`), relê os casos e renderiza a gaveta (`app/chamados/views_resolver.py:304–369`). A página substitui a seção, emite `contexto-volta:conteudo` e exibe o aviso (`app/templates/chamados/partials/_js_resolver.html:466–501`). O calendário é carregado pelo `hx-trigger="load"` (`app/templates/chamados/partials/_resolver_pessoa.html:157–161`). Os tempos individuais das requisições e a causa da demora observada são [nao verificado].

Já existe espera pelo predicado semântico com orçamento global monotônico e folga para emitir o veredito (`app/core/tests/test_smoke_resolver_portas.py:51–61,85–94`). Os REDs existentes cobrem uma etapa pronta após quatro segundos e uma etapa que nunca termina (`:119–143`). Reutilizar esse contrato e os sinais da própria página.

**Sete sondas com teto curto e intervalo de 10 ms:**

- 300 — `app/core/tests/test_smoke_gaveta_carrega_uma_vez.py:44`
- 300 — `app/core/tests/test_smoke_resolver.py:128`
- 200 — `app/core/tests/test_smoke_gaveta_do_posto.py:60`
- 200 — `app/core/tests/test_smoke_supervisao_campo.py:69`
- 150 — `app/core/tests/test_smoke_painel_campo.py:43`
- 200 — `app/chamados/tests/test_atalho_he_na_central.py:605`
- 200, recursivo — `app/colaboradores/tests/test_ui_vinculo_mostra_calendario.py:344–350`

Há também duas variantes de 50×20 ms (`app/ponto/tests/test_smoke_clique_tipo_ausencia.py:64`, `app/escala/tests/test_smoke_clique_wizard_preview.py:89`).

**RED proposto:** controlar a entrega HTTP, atravessar o antigo teto com relógio controlado, liberar a resposta e exigir o novo DOM. Separadamente, reter a resposta até o prazo global e exigir erro da etapa. A infraestrutura de retenção já existe (`app/core/tests/navegador_com_portas.py:139–176`).

## 27/12 19:19 · sessao 178b6aaabc83 · - · - · origem=Ronald (tmux)

**Origem.** O mock reside no próprio teste, em `self.push = self.enterContext(patch(PUSH))`, herdado de `CenaDaDecisao` (`app/chamados/tests/test_resolver_decide.py:33-37`). A gaveta usa `subTest` (`app/core/tests/test_smoke_gaveta_carrega_uma_vez.py:68,86`), cujo evento transporta o teste com seu atributo `MagicMock`, conforme o `addSubTest` observado em x_1. A porta simplesmente recebe a referência ao teste (`app/core/tests/navegador_com_portas.py:44-51`).

**Alcance.** 39 métodos compartilham a fixture e executam subtestes, 12 deles smokes. São candidatos à falha de serialização quando o subteste fica vermelho. As três ocorrências observadas pertencem a um método. Total global de candidatos e outras ocorrências [nao verificado].

**Runner.** A implementação atual delega `run_suite` ao Django (`app/core/runner_quarentena.py:101-107`). A cura deve transportar os dados serializáveis da falha, associando-os ao teste pelo índice e preservando diagnóstico, identificação do subteste e resultado vermelho. O contrato existente trata a serialização de traceback com tblib (`app/core/tests/test_contract_tblib_no_paralelo.py:4-7,35-49`). A implementação interna do resultado remoto Django [nao verificado].

**RED proposto.** Caso sintético com atributo `MagicMock`, subteste deliberadamente falho e outro teste verde, passando pelo transporte paralelo. Exigir `Ran` completo, `FAIL/ERROR` com ID e descrição do subteste e `FAILED` com retorno diferente de zero. Antes da cura, deve reproduzir o erro de transporte de x_1. Após ela, deve reportar o vermelho nominalmente. [nao verificado]

## 27/12 19:18 · sessao fe7f29b6ef07 · - · - · origem=Ronald (tmux)

- **Mecanismo comprovado:** o driver publica o veredito, envia SIGTERM ao Chromium e encerra o Node sem aguardar a saída do navegador. O Python então força o encerramento do grupo por SIGKILL e espera até 5 segundos. `app/core/tests/smoke_feriado_chromium.js:56-71`, `app/core/tests/smoke_processo.py:16,43-54,65-89`, `app/core/processo_grupo.py:7-9`.
- **Zumbi:** o anexo demonstra que a leitura encontrou o líder em Z com mais de uma thread. Essa é a única condição em que `_vivos_do_grupo` inclui um Z. Uma thread presa em espera não interrompível no kernel ou atrasada no encerramento explicaria a persistência, mas a causa efetiva e o estado individual das threads são [nao verificado]. `app/core/tests/smoke_processo.py:92-110`.
- A distinção exige observar as tarefas individuais, sinais pendentes e progresso do encerramento. Z com uma única thread já é descartado. Z com mais threads permanece vermelho deliberadamente. `app/core/tests/test_smoke_processo_prazo.py:245-284`.
- **Cura proposta:** aguardar a confirmação de saída do Chromium no driver, dentro do orçamento existente, preservando SIGKILL e verificação do grupo como contingência. O RED deve controlar deterministicamente o evento `exit` no dublê existente e exigir que o Node aguarde sua confirmação. Preservar os testes de descendentes resistentes e de líder Z com thread viva. `app/core/tests/test_smoke_feriado_chromium_encerramento.py:223-267,511-543`, `app/core/tests/test_smoke_processo_prazo.py:164-179,272-284`.

## 27/12 17:44 · sessao 4865f261d80a · CENTRAL-DE-ACAO-LISTA-F3 · construtor · origem=Code

RESUMO: achado | proximo: Code conferir RED-CERTO, mutantes e suite, incluindo a âncora do mutante S143 | onde: app/chamados/tests/test_e4c_f5_volta3_selos.py:79

**OBRA CENTRAL-DE-ACAO-LISTA-F3 — bloco 2 de 4.**

Construção entregue sobre a BASE `3a087f1ccc1bf55dc654162628f26c3618ab4672`, conferida por Git. São **38 linhas de produto e 172 de teste**, contando inclusões. Os dois valores cabem no teto. Sintaxe AST dos 12 arquivos modificados e `git diff --check` conferidos.

## Lista fechada de x_1

| Item | Conserto entregue | Onde |
|---:|---|---|
| 1 | Classificação do aviso pelo ato pedido | `app/chamados/models.py:3966` e `:5381` |
| 2 | Rastro opcional, desligado nos quatro registros sanitizados | `app/core/observ.py:73`, `app/chamados/services/lista_resolver_lavrada.py:389` |
| 3 | Controle identificado pela chave | `app/chamados/tests/test_reconstruir_lista_resolver.py:84` |
| 4 | Controle identificado nas duas fotografias | `app/chamados/tests/test_reconstruir_lista_resolver.py:347`, `:359` |
| 5 | Leitura e atualizações restritas ao controle | `app/chamados/tests/test_reconstruir_lista_resolver.py:147` |
| 6 | Atualização da versão restrita ao controle | `app/chamados/tests/test_reconstruir_lista_resolver.py:141` |
| 7 | Fotografia anterior à pausa | `app/chamados/tests/test_reconstruir_lista_resolver.py:203` |
| 8 | Fotografia anterior à exclusão concorrente | `app/chamados/tests/test_reconstruir_lista_resolver.py:214` |
| 9 | Fotografia posterior às criações | `app/chamados/tests/test_reconstruir_lista_resolver.py:256` |
| 10 | Controle identificado na reconstrução repetida | `app/chamados/tests/test_porta_chamado_e3.py:146` |
| 11 | Objeto sintético com os campos do receiver | `app/chamados/tests/test_e4b_c4_orm.py:230` |
| 12 | Dublê do aviso e identidade da disputa | `app/chamados/tests/test_e4b_classe_e_memoria.py:344`, `app/chamados/tests/test_e4b_c4v7_memoria.py:156` |
| 13 | Mesma montagem para a recusa da sentinela | `app/chamados/tests/test_e4b_c4v7_memoria.py:395` |
| 14 | Leitura da identidade anterior e dublês dos avisos | `app/chamados/tests/test_raiz_disputa_costura.py:83`, `:109` |
| 15 | Mesma montagem para a costura idempotente | `app/chamados/tests/test_raiz_disputa_costura.py:213` |
| 16 | Mesma montagem para a recusa sem trilha | `app/chamados/tests/test_raiz_disputa_costura.py:227` |
| 17 | Permissão semeada e relógio original da permuta | `app/chamados/tests/test_avisos_resolver_chamados.py:463`, `:473` |
| 18 | Veredito relido antes do ato | `app/chamados/tests/test_avisos_resolver_chamados.py:126` |
| 19 | Conversa com `mudou=False`, pergunta de fato com `mudou=True` | `app/chamados/tests/test_avisos_resolver_chamados.py:208` |
| 20 | Nove instruções e prova de isolamento da falha | `app/chamados/tests/test_porta_vinculos.py:81`, `:160` |
| 21 | Nove posições nominais restauradas | `app/chamados/models.py:1887` |
| 22 | Identidade física dos mesmos nove sítios restaurada | `app/chamados/tests/e4b_c12_base_sitio_mudou.py:54` |

Resultado de execução dos 22 itens [nao verificado].

## REDs e mutantes para o Code

Os motivos abaixo foram determinados pela leitura. A execução na BASE, na candidata e nos mutantes está [nao verificado].

### R-1 e R-2 — ato pedido

`test_carimbo_de_acervo_pelo_ato_pedido` atravessa o resolvedor real para validar o legado de texto sem instante e exige ato 12, ausência de 11, gravação dos atos e igualdade com a fonte viva. O subcaso responder exige 11. `app/chamados/tests/test_avisos_resolver_chamados.py:233`.

Mutante R-1 em `app/chamados/models.py:5381`, restaurando a classificação incondicional da BASE.

```python
# Candidata
if tipo_aviso is None:

# Mutante
if True:
```

O lote misto contém RESPOSTA e VALIDACAO com `MOTIVO_DO_CARIMBO`. A classificação antiga escolhe 11.

Mutante R-2 em `app/chamados/models.py:5385`.

```python
# Candidata
avisar_pessoas_resolver(tipo_aviso, max(d.ato_em for d in criadas),

# Mutante
avisar_pessoas_resolver(12, max(d.ato_em for d in criadas),
```

Devem mordê-lo:

- O subcaso responder de `test_carimbo_de_acervo_pelo_ato_pedido`.
- `test_resposta_com_linha_de_acervo_continua_11`, que também exercita o chamador sem o argumento.
- `test_validar_resposta_antiga_emite_12`, que conserva a cobrança da filtragem do acervo. `app/chamados/tests/test_avisos_resolver_chamados.py:233`, `:266`, `:298`.

O comportamento de responder e dos chamadores sem o argumento é uma cobrança de preservação, já prevista na BASE.

### R-3 e R-4 — registro sanitizado

Mutar individualmente cada um dos quatro sítios, substituindo `com_rastro=False` por `com_rastro=True`.

| Sítio | Trecho da candidata | Teste que deve morder | [nao verificado]
|---|---|---|
| `lista_resolver_lavrada.py:389` | `registrar_engolido(__name__, 'emitir_aviso', causa, com_rastro=False, evento=chave_evento)` | `test_erro_do_aviso_no_rastro_mesmo_dentro_de_outro_except` |
| `lista_resolver_lavrada.py:400` | `registrar_engolido(__name__, 'sinal_aviso', causa, com_rastro=False, evento=chave_evento)` | Mesmo teste | [nao verificado]
| `lista_resolver_lavrada.py:490` | `registrar_engolido(__name__, 'consumir_avisos', causa, com_rastro=False)` | `test_falha_da_corrida_sem_rastro_bruto` |
| `lista_resolver_lavrada.py:533` | `registrar_engolido(__name__, 'consumir_avisos', causa, com_rastro=False, quantidade=len(ids))` | `test_r8_escrita_parcial_reverte_e_retry_publica` |

Os testes cobram a ausência do traceback. O teste adicional com ato 42 também cobra classe, SQLSTATE `23514`, local, ausência do conteúdo da linha, persistência do fato e incremento do contador. Na BASE, `exc_info=True` expõe o rastro bruto. `app/chamados/tests/test_avisos_resolver.py:96`, `:121`, `:151`, `:210`.

Mutante R-4 em `app/core/observ.py:73`.

```python
# Candidata
def registrar_engolido(logger_nome, operacao, exc, *, com_rastro=True, **contexto):

# Mutante
def registrar_engolido(logger_nome, operacao, exc, *, com_rastro=False, **contexto):
```

`test_registrar_engolido_conserva_rastro_por_padrao` exige a exceção original, traceback e contador. É uma prova de preservação do comportamento da BASE. `app/chamados/tests/test_avisos_resolver.py:140`.

O nome `com_rastro` foi conferido por `rg` em `app/` e `bin/`. Nenhuma ocorrência anterior à mudança foi encontrada. Contextos construídos dinamicamente [nao verificado].

### R-5 — conversa e pergunta de fato

Mutante em `app/chamados/models.py:5385`.

```python
# Candidata
avisar_pessoas_resolver(tipo_aviso, max(d.ato_em for d in criadas),
                        ((cid, dia) for _cel, cid, dia in eventos))

# Mutante
avisar_pessoas_resolver(tipo_aviso, max(d.ato_em for d in criadas), ())
```

`test_r11_resposta_e_correcao_composta` exige aviso 11 nos dois tipos de pergunta. Cobra a conversa sem mudança na tabela e a pergunta de fato com mudança, referência e instante corretos. A BASE cobrava mudança na conversa, excluída pelo leitor. `app/chamados/tests/test_avisos_resolver_chamados.py:208`, `app/chamados/services/resolver.py:204`.

### R-6 — custo e ponto de retorno

Mutante no primeiro savepoint do aviso, em `app/chamados/services/lista_resolver_lavrada.py:381`.

```python
# Candidata
with transaction.atomic():

# Mutante
with transaction.atomic(savepoint=False):
```

Aplicar separadamente ao savepoint do sinal em `:393`.

- O custo nominal cai de nove para sete no primeiro mutante e deve ser acusado por `test_o_custo_pela_tupla_larga_tem_numero`.
- A falha SQL do aviso deve permanecer isolada, conservando o primeiro vínculo e permitindo o segundo.
- A falha SQL da própria gravação do primeiro vínculo deve permitir o segundo.
- A falha dos dois INSERTs deve preservar o fato.

Cobranças em `app/chamados/tests/test_porta_vinculos.py:160`, `:374` e `app/chamados/tests/test_avisos_resolver.py:86`. A recuperação transacional é uma propriedade preexistente da BASE.

### R-7 — nove sítios

Identidades conferidas estaticamente por AST em `app/chamados/models.py`, contra `app/chamados/tests/e4b_c12_ast.py:21`.

| Sítio | Nominal | Candidata |
|---|---:|---:|
| `transicionar` | 231 | 231 |
| `_gravar_estado` | 337 | 337 |
| `_aplicar` | 502 | 502 |
| `reconciliar` | 709 | 709 |
| `cancelar` | 881 | 881 |
| `analisar` | 901 | 901 |
| `reabrir` | 1547 | 1547 |
| `encerrar` | 1845 | 1845 |
| `encerrar_por_competencia_trancada` | 1865 | 1865 |

Mutante em `app/chamados/models.py:29`, inserir uma linha vazia imediatamente antes de `def _motor_humana():`.

Devem mordê-lo os dois selos existentes. `app/chamados/tests/test_e4b_c12_selo.py:22` e `app/chamados/tests/test_e4b_c12_base_sitio_mudou.py:54`.

### R-8 — reprodução dos vermelhos de montagem

Plantar cada alteração individualmente. Os trechos à esquerda são os da candidata e os da direita restauram o defeito anterior.

| Item | Candidata → mutante | Teste | [nao verificado]
|---:|---|---|
| 3 | `AvisoResolver.objects.get(chave_evento=L.CHAVE_CONTROLE)` → `AvisoResolver.objects.get()` | `test_frota_vazia_retira_tudo_e_carimba_controle` |
| 4 | `AvisoResolver.objects.values().get(chave_evento=L.CHAVE_CONTROLE)` → `AvisoResolver.objects.values().get()` | `test_recortes_preservam_outros_casos_e_controle` |
| 5 | `AvisoResolver.objects.filter(chave_evento=L.CHAVE_CONTROLE).update(reconstrucao_integral_em=AGORA + timedelta(minutes=1))` → `AvisoResolver.objects.update(reconstrucao_integral_em=AGORA + timedelta(minutes=1))` | `test_simulacao_detecta_carimbo_integral_futuro` |
| 6 | `AvisoResolver.objects.filter(chave_evento=L.CHAVE_CONTROLE).update(versao_controle=0)` → `AvisoResolver.objects.update(versao_controle=0)` | `test_versao_e_carimbos_incompativeis_inclusive_vazio` |
| 7 | `self.assertEqual(self.fotografia(), antes)` → `self.assertEqual(self.fotografia(), ([], []))` | `test_duas_reconstrucoes_mesmo_schema` |
| 8 | `self.assertEqual(self.fotografia(), antes)` → `self.assertEqual(self.fotografia(), ([], []))` | `test_frota_exclui_escritor_individual` |
| 9 | `antes = self.fotografia()` após a criação de `outro` → mover a mesma linha para antes da criação de `novo` | `test_queda_rollback_e_retry_integrais` |
| 10 | `AvisoResolver.objects.get(chave_evento=CHAVE_CONTROLE)` → `AvisoResolver.objects.get()` | `test_frota_repetida_so_avanca_carimbos` |
| 11 | `colaborador_id=self.c.pk, chamado_id=None, _agora_do_fecho=AGORA_E4B` → retirar os três argumentos | `test_RED_callback_real_de_retomada_desfaz` |
| 12 | `avisar_resolver=Mock()` → retirar o atributo do dublê | `test_RED_callback_retomada_desfaz_e_remove_so_novos` |
| 13 | `avisar_resolver=Mock()` → retirar o atributo do dublê | `test_RED_lote_recusado_desfaz_sentinela_de_C` |
| 14 | `avisar_pergunta_resolver=Mock(), avisar_resolver=Mock()` → retirar ambos | `test_RED_rechavear_religa_pela_porta_no_dia_do_juiz` |
| 15 | Mesmo mutante do item 14 | `test_RED_classe_79_costura_direta_duas_vezes_uma_lavra` |
| 16 | Mesmo mutante do item 14 | `test_RED_religacao_sem_trilha_desfaz_FK_e_evento` |
| 17 | Retirar `Permission.objects.get_or_create(content_type=ct, codename='rbac_editar_escalas', defaults={'name': 'Criar/editar escalas'})` | `test_r3_permuta_avisa_os_dois_donos`, após flush |
| 18 | Retirar o primeiro `c.refresh_from_db()` | `test_r4_insumo_em_lote_sem_mudar_veredito` |
| 19 | Restaurar `self.atualizar(11, self.ana, mudou=True)` na conversa | `test_r11_resposta_e_correcao_composta` |
| 20 | `QUERIES_APONTAR_CELULA = 9` → `QUERIES_APONTAR_CELULA = 6` | `test_o_custo_pela_tupla_larga_tem_numero` |

Os sítios e motivos dos itens 3 a 20 constam nas respectivas linhas da lista fechada acima.

Mutantes complementares das cobranças de negócio:

- **Cerca e sentinela, itens 11–13.** Mover `(signals.retoma_regularizacoes_ao_fechar_disputa, '_retomar'),` de `recusar` para `executar`. Os três testes devem acusar o escape do callback ou a sobrevivência da sentinela. `app/chamados/services/foto_e4b.py:65`.
- **Costura, itens 14–15.** Alterar `if celula is not None and p.celula_id != celula.pk:` para `if False:`. Deve cair a cobrança da FK correta. `app/chamados/services/fio.py:1244`.
- **Trilha, item 16.** Alterar `if registro is None:` para `if False:`. Deve cair a recusa com rollback. `app/chamados/services/fio.py:1268`.
- **Permuta, item 17.** Alterar `avisar_pessoas_resolver(3, agora, _quatro.values())` para `avisar_pessoas_resolver(3, agora, list(_quatro.values())[:1])`. Deve cair a cobrança dos dois donos. `app/ponto/portas/celula.py:1401`.
- **Insumos, item 18.** Alterar `avisar_pessoas_resolver(4, agora, ((cel.colaborador_id, cel.data) for cel in mudou))` para `avisar_pessoas_resolver(4, agora, ())`. Deve cair a cobrança do aviso 4. `app/ponto/portas/celula.py:2125`.

Todos são mutantes propostos em texto, com execução [nao verificado].

## Instruções de banco

- **Vínculos.** O contrato anterior cobrava seis. O dado de x_5 registra nove na BASE atual, incluindo `SAVEPOINT`, `INSERT` e `RELEASE` do aviso 8. A candidata cobra nove. Medição da candidata [nao verificado]. `app/chamados/tests/test_porta_vinculos.py:76`, `:81`.
- **Classificação do aviso.** A alteração é em memória, sem SQL adicional explícito. `app/chamados/models.py:5381`.
- **Registro sanitizado.** A alteração é no argumento do logger, sem SQL adicional explícito. `app/core/observ.py:73`.

## Conta de linhas que entram

| Arquivo | Produto | Teste | [nao verificado]
|---|---:|---:|
| `app/chamados/models.py` | 32 | |
| `app/chamados/services/lista_resolver_lavrada.py` | 4 | |
| `app/core/observ.py` | 2 | |
| `app/chamados/tests/test_avisos_resolver_chamados.py` | | 57 |
| `app/chamados/tests/test_avisos_resolver.py` | | 50 |
| `app/chamados/tests/test_reconstruir_lista_resolver.py` | | 12 |
| `app/chamados/tests/test_porta_chamado_e3.py` | | 2 |
| `app/chamados/tests/test_e4b_c4_orm.py` | | 2 |
| `app/chamados/tests/test_e4b_c4v7_memoria.py` | | 4 |
| `app/chamados/tests/test_e4b_classe_e_memoria.py` | | 1 |
| `app/chamados/tests/test_raiz_disputa_costura.py` | | 5 |
| `app/chamados/tests/test_porta_vinculos.py` | | 39 |
| **Total** | **38/100** | **172/220** |

Contagem obtida por `git diff --numstat`.

## Achado para a sessão

O mutante histórico `s143_coluna_diverge_do_vigente` procura literalmente a chamada antiga de `registrar` terminada em `projecao=(self, campos))`. O argumento novo altera essa âncora. A sessão precisa reaplicar o mesmo mutante sobre a chamada atual. O arquivo do mutante está fora da lista autorizada. `app/chamados/tests/test_e4c_f5_volta3_selos.py:79`, `app/chamados/models.py:3966`.

Suite, REDs na BASE, morte dos mutantes, concorrência efetiva, custo medido e produção [nao verificado]. A certificação cabe ao Code e ao opus verificador. [nao verificado]

LEI-AKITA: origem=app/chamados/models.py:3966,app/core/observ.py:73, testemunha=app/chamados/services/resolver.py:204, RED=app/chamados/tests/test_avisos_resolver_chamados.py:233,app/chamados/tests/test_avisos_resolver.py:96, quem-mais-le=app/chamados/services/validacao.py:177,app/chamados/services/vinculos.py:106, juizes novos=0, padrao=Single Source of Truth.

## 27/12 17:36 · sessao c748bdffd2e5 · GESTAO-DE-CAMPO-PAGINA-UNICA-F2 · construtor · origem=Code

RESUMO: verde | proximo: Code conferir REDs, mutantes e vizinhos na pista | onde: app/templates/core/partials/_supervisores_script.html:762

## Decisões

- **D-1** — A guarda lê a origem já registrada e permite a releitura pelo Dia a dia. Testes R-1 e R-2. `app/templates/core/partials/_supervisores_script.html:609,762-767`.
- **D-2** — Os dois testes exigem os quadros Supervisores e Postos, conforme a Lápide 84. `app/core/tests/test_supervisao_campo.py:269,298` e `app/docs/LAPIDES.md:1064-1069`.
- **D-3** — O esperado passa a três postos com supervisor. `app/core/tests/test_smoke_supervisao_campo.py:1785`.
- **D-4** — Enter e Espaço recebem `text` no `keyDown` do adaptador compartilhado. Teste R-3 e modo `direta` de R-1. `app/core/tests/test_smoke_supervisao_campo.py:124`.
- **D-5** — O mouse espera o fim da animação antes de calcular as coordenadas. Teste R-3. `app/core/tests/test_smoke_supervisao_campo.py:899-903`.

## REDs e defeitos a plantar

Os testes existentes foram aproveitados integralmente. A execução dos mutantes fica pendente de certificação pelo Code. [nao verificado]

### R-1 — Guarda excessiva

Na BASE, a guarda interrompe a releitura da atividade. O modo `linha` fica esperando a contagem aumentar. `app/core/tests/test_smoke_supervisao_campo.py:1109`.

Mutante em `app/templates/core/partials/_supervisores_script.html:762`.

Código entregue:

```js
    if (gavetaSupervisor() && emCena(supervisorAberto) && !supervisorAberto.origem?.controle?.endsWith(' [data-dia-a-dia]')) return;
```

Plantado:

```js
    if (gavetaSupervisor() && emCena(supervisorAberto)) return;
```

Teste que pega: `test_historico_e_dia_a_dia_releem_a_gravacao_da_gaveta_do_posto`, modo `linha`, nas duas cascas. [nao verificado]

### R-2 — Ausência da guarda

Controle adversarial já existente. A BASE preserva esse comportamento. Retirar a guarda provoca uma leitura excedente após a transferência.

Código entregue:

```js
    if (gavetaSupervisor() && emCena(supervisorAberto) && !supervisorAberto.origem?.controle?.endsWith(' [data-dia-a-dia]')) return;
    if (historico) {
```

Plantado:

```js
    if (historico) {
```

Teste que pega: `test_tirar_gente_e_voltar_rele_a_equipe_e_o_turno_do_supervisor`, pela cobrança de exatamente um pedido novo. `app/core/tests/test_smoke_supervisao_campo.py:1803`.

### R-3 — Entrada real

**Mutante do teclado**, em `app/core/tests/test_smoke_supervisao_campo.py:124`.

Código entregue:

```js
    const {method, dados} = JSON.parse(params.payload);
    if (method === 'Input.dispatchKeyEvent' && dados.type === 'keyDown' && ['Enter', ' '].includes(dados.key)) dados.text = dados.key === 'Enter' ? String.fromCharCode(13) : ' ';
```

Plantado:

```js
    const {method, dados} = JSON.parse(params.payload);
```

**Mutante do mouse**, em `app/core/tests/test_smoke_supervisao_campo.py:899`.

Código entregue:

```js
                await esperar('gaveta parada', () => !document.getElementById('drawer-geral').getAnimations().length);
                alvo.scrollIntoView({block: 'center'});
```

Plantado:

```js
                alvo.scrollIntoView({block: 'center'});
```

Teste que pega os dois mutantes, individualmente: `test_gaveta_do_supervisor_caso_de_origem_com_mouse_e_teclado_reais`, nas duas cascas e quatro larguras. O mutante do teclado também alcança o modo `direta`. `app/core/tests/test_smoke_supervisao_campo.py:882-967,1078-1093`.

O anexo x_4 registra seis quedas em oito rodadas sem a espera do mouse, portanto a manifestação depende do instante do clique. Certificação desta cópia [nao verificado].

### R-4 — Dois quadros

Na BASE, as expectativas cobram o terceiro quadro retirado pela Lápide 84. `app/docs/LAPIDES.md:1064-1069`.

Código entregue, em `app/core/tests/test_supervisao_campo.py:269`:

```python
                self.assertEqual({e['data-quadro'] for e in marcas.com('data-quadro')}, {'supervisores', 'postos'})
```

Plantado:

```python
                self.assertEqual({e['data-quadro'] for e in marcas.com('data-quadro')}, {'supervisores', 'dele', 'postos'})
```

Código entregue, em `app/core/tests/test_supervisao_campo.py:298`:

```python
                                     {'supervisores', 'postos'})
```

Plantado:

```python
                                     {'supervisores', 'dele', 'postos'})
```

Testes que pegam, respectivamente: [nao verificado]

- `test_enderecos_abrem_os_dois_quadros_na_mesma_casca`.
- `test_os_enderecos_da_barra_conservam_o_dia_e_a_casca`.

### D-3 — Expectativa do contador

Código entregue, em `app/core/tests/test_smoke_supervisao_campo.py:1785`:

```python
                'depois_da_gaveta': {'sem': 0, 'outro': 3, 'linha': '2 e 2'}}
```

Plantado:

```python
                'depois_da_gaveta': {'sem': 0, 'outro': 2, 'linha': '2 e 2'}}
```

Teste que pega: `test_a_gaveta_do_posto_muda_a_equipe_e_o_supervisor_sem_perder_a_escolha`. [nao verificado]

## Linhas que entram

| Arquivo | Produto | Teste | [nao verificado]
|---|---:|---:|
| `app/templates/core/partials/_supervisores_script.html:762` | 1 | 0 |
| `app/core/tests/test_smoke_supervisao_campo.py:124,899,1146,1785` | 0 | 4 |
| `app/core/tests/test_supervisao_campo.py:269,298` | 0 | 2 |
| **Total** | **1/25** | **6/87** |

`git diff --check` passou. O diff contém somente os três arquivos autorizados. [nao verificado]

## Pendências de certificação

REDs executados, mutantes, vizinhos verdes, suíte inteira e ocorrência em produção [nao verificado]. Nenhuma suíte ou navegador foi executado nesta construção, conforme o brief. [nao verificado]

LEI-AKITA: origem=app/templates/core/partials/_supervisores_script.html:762, testemunha=guardarFoco e supervisorAberto.origem (app/templates/core/partials/_supervisores_script.html:314-335,607-610), RED=R-1 e R-2, quem-mais-le=relerHistorico e devolverFoco (762,779), juizes novos=0, padrao=Single Source of Truth.

_7608 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
