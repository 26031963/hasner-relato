# CODEX-ESTADO

> Ultima resposta processada: **29/12/2026 15:16** · publicado em **29/12/2026 15:20** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 29/12 15:16 · sessao 6079dd5f9371 · ESMERIL-DA-FABRICA · verificador · origem=Code

RESUMO: bloqueia 6 | fila 4 | commit 982f7d24e9ff2e7f099b59fc237bd92029208671 | proximo: encerrar e voltar ao Ronald | onde: bin/runner_bancada/teste.py:950

### Os sete itens de x_7 e as decisões do pedido

1. **FECHADO — casos / D3.** O caso 07 disputa a vaga antes da saída do trabalho. M13 caiu em A07. `teste.py:345-366`, `defeitos_1.log:12-13`. [nao verificado]
2. **ABERTO — descoberta / D4.** Entraram preparo, escritas externas, pausa tardia e fases distintas. Ainda há caminhos de recuperação excluídos. Bloqueio 1. `teste.py:608-715,950`. [nao verificado]
3. **ABERTO — contagem e conferência / D5.** Melhoraram as conferências intermediárias e o destino ABERTURA_INCERTA. Restam problemas na identidade da morte e na abrangência das conferências finais. Bloqueios 1 e 2. `teste.py:171-199,225-239,942-950`. [nao verificado]
4. **FECHADO — abertura vencida / D1.** A transação exclusiva fecha a sequência do leitor SQLite. M17 e M24 caíram pelas asserções previstas. `trabalho.py:15-44`, `teste.py:477-505`, `defeitos_1.log:16-17`, `defeitos_2.log:23-24`. [nao verificado]
5. **FECHADO — erro do filho / D2.** O pai recolhe antes da recuperação e antes da reserva. A prova exige B ainda NOVA e sem lançamento. `orquestrador.py:300-333`, `teste.py:507-538`; M18 RED em `defeitos_2.log:17-18`. [nao verificado]
6. **FECHADO — reinicialização normal.** O identificador da inicialização continua determinando o vencimento. Reinicialização física [nao verificado]. `orquestrador.py:71-76,244-246`.
7. **FECHADO — grupo já recolhido.** Permanece a consulta a `poll()` antes da sinalização. M20 caiu em D7. `teste.py:200-208,553-558`, `defeitos_2.log:19-20`. [nao verificado]

- **D6 ABERTO.** M01 falhou no controle verde. Bloqueio 3. `teste.py:844-848`, `defeitos_1.log:1`. [nao verificado]
- **D7 ABERTO.** A prova do órfão passou, mas a limpeza alcança processos pela identidade ambiental herdada. Bloqueio 5. `teste.py:241-262,764-778`. [nao verificado]
- **D8 ABERTO.** O limite de 300 saiu. Os grupos foram separados, mas a descoberta e o encerramento ainda têm lacunas. Bloqueios 1 e 6. `teste.py:895-986`. [nao verificado]

### Os seis bloqueios

**1. Descoberta incompleta.** Em `misto`, derrubar A após o commit da abertura. A termina SEM_FIM e B prossegue. Os pontos de B já presentes na descoberta inicial são descartados, mesmo com o estado anterior diferente. As conferências finais genéricas também deixam F5–F7 para verificações específicas de alguns cenários. `teste.py:604-606,650-655,683-715,950`. [nao verificado]

**2. Contagem pode aceitar morte errada.** Uma saída antiga por SIGKILL, seguida de reutilização do PID de um filho do mesmo orquestrador, satisfaz `morte_confirmada` sem conferir o início daquele processo. O contador passa a aceitar a morte anterior. `teste.py:114-127,225-237`. Ocorrência efetiva [nao verificado]. [nao verificado]

**3. M01 sem controle verde.** A prova cria deliberadamente um segundo processo de trabalho. A conferência genérica rejeita seus dois nascimentos, inclusive com uma única abertura correta. O defeito anunciado fica sem RED válido. `teste.py:174-178,432-438,844-848`, `defeitos_1.log:1`. [nao verificado]

**4. Concorrência sem prova de sobreposição.** Se o primeiro orquestrador concluir enquanto o segundo aguarda execução, o grupo ainda passa. A asserção exige destinos e entradas únicas, sem testemunhar a disputa simultânea. `teste.py:468-475`. [nao verificado]

**5. Limpeza pode atingir outra rodada.** `BANCADA_GRUPO` aceita valor herdado. Duas chamadas com essa mesma identidade podem ter os processos de uma atingidos pelo encerramento da outra. A limpeza consulta todos os ambientes acessíveis em `/proc`. `teste.py:25-26,241-262,981`. [nao verificado]

**6. Teto incompleto.** Uma limpeza que demora além da margem de três segundos continua fora da vigilância do prazo. O laço não tem limite próprio e a conferência dos 600 segundos acontece depois dele. As duas partes também terminaram com milhares de provas pendentes. `teste.py:217-223,241-262,919,977-986`, `x_4_rodada.txt:2-3`. [nao verificado]

### Os 12 casos

- 01, 02, 03 e 04 passaram. `quedas_1.log:1-4`, `teste.py:274-317`. [nao verificado]
- 05, 06, 07 e 08 passaram. `quedas_1.log:5-8`, `teste.py:319-380`. [nao verificado]
- 09, 10, 11 e 12 passaram. `quedas_1.log:9-12`, `teste.py:382-425`. [nao verificado]
- O defeito antigo de liberação imediata da vaga agora cai no caso 07. Os demais defeitos antigos sem mutante correspondente [nao verificado]. `teste.py:816-817`, `defeitos_1.log:12-13`. [nao verificado]

### Contagem e grupos

- **Descoberta inicial:** 356 pontos anunciados em cada parte. A divisão depende da lista descoberta novamente em cada chamada. Igualdade das listas completas [nao verificado]. `quedas_1.log:13-30`, `quedas_2.log:1-18`, `teste.py:925-932`. [nao verificado]
- **FALTARAM:** 759 + 924 = **1.683 conhecidos faltantes**, com 1.684 ramos informados como não explorados. Os pontos excluídos pelo filtro do bloqueio 1 ficam fora dessa conta. `x_4_rodada.txt:2-3`, `teste.py:950-952,982-985`. [nao verificado]
- **Dois:** OK informado, prova insuficiente pelo bloqueio 4. `teste.py:468-475`, `dois_1.log:1`. [nao verificado]
- **Sem espaço:** OK, limite SQLite, erro 82, restauração e consumo histórico conferidos. `orquestrador.py:122-124`, `teste.py:560-596`, `sem_espaco_1.log:1`. [nao verificado]
- **Ocupado:** OK, disputa de escrita e erro 81 conferidos. Prazo estrito de um segundo ainda sem prova. `teste.py:568-577`, `ocupado_1.log:1`. [nao verificado]
- **Estragado:** OK nos dois modos, truncamento e alteração estrutural, erro 83 e restauração. `teste.py:581-596`, `estragado_1.log:1-2`. [nao verificado]

### Defeitos, regressões e proibido

- **27/28 defeitos pegos.** M02–M28 apresentaram o RED anunciado após controle verde. M01 falhou antes da mutação. `teste.py:842-875`, `defeitos_1.log:1-27`, `defeitos_2.log:1-28`. [nao verificado]
- A prova de F4 no cenário de reuso perdeu a exigência explícita de ausência de abertura de B. O destino RECUSADA sozinho não a substitui. `teste.py:692-696`, `x_8_esta_volta.patch` [nao verificado quanto à execução desse defeito]. [nao verificado]
- Violação operacional nova das sete regras, além das lacunas de prova descritas, [nao verificado].
- Os bancos e fontes mutantes ficam em pastas temporárias. Há leitura dos fontes da cópia e de `/proc` fora delas. Acesso efetivo à árvore viva ou sinalização de processo alheio [nao verificado]. `teste.py:241-267,849-871`, `orquestrador.py:62-87`. [nao verificado]

### Fila 4

- M03 pode cair pelo vermelho antigo de B sem chegar à conferência específica de A. `teste.py:412-425`. [nao verificado]
- M08 admite margem superior ao segundo contratado. `teste.py:573-574`. [nao verificado]
- Um hard link preexistente numa raiz artificialmente preparada permanece sem guarda. `orquestrador.py:62-68,96-98`.
- Ruff informou 12 ocorrências pendentes. `x_4_rodada.txt` [nao verificado independentemente].

**AVISO AO RONALD —** 651 pontos contabilizados, 650 OK, duas tentativas de ponto falhas e dois estouros de teto. 12 casos passaram, 0 falharam, 0 adiados. Cinco das oito chamadas verdes. 27/28 defeitos pegos. Código 489 linhas, teste 1.000, total 1.489. **Encerrar.** `x_4_rodada.txt:1-9`, `orquestrador.py:367`, `trabalho.py:122`, `teste.py:1000`. [nao verificado]

Identidade Git da cópia [nao verificado]. Nenhum teste executado nesta leitura. [nao verificado]

## 29/12 15:06 · sessao 6d581683043f · ESCOPO-POR-BASE · censo · origem=Code

RESUMO: censo | leitores 4 | escritores 6 | perguntas de lei 0 | cabe no teto sim | onde: app/core/media_protegida.py:52

O defeito central está nas sete entradas de sistema da tabela `_PASTAS`. Elas exigem o direito correto, mas ainda dispensam a comprovação da origem. (`app/core/media_protegida.py:66,108-111`)

O teto cabe como estimativa de construção. A contagem efetiva de linhas é [nao verificado].

## 1. Escritores

### Registros operacionais

| Pasta | Escritor e nome | Registro possível no banco |
|---|---|---|
| `envios/` | `disparar_job_envio`, `<envio.pk>.log` | `EnvioHolerite.pk` e `LogAuditoria`, ação `holerite_envio_job`, `objeto_id` e `descricao`. (`app/holerite/views.py:653-676`) |
| `lotes/` | `disparar_job_lote`, `<lote.pk>.log` | `LoteHolerite.pk` e `LogAuditoria`, ação `lote_holerite_job`, `objeto_id` e `descricao`. (`app/holerite/views.py:1641-1671`) |
| `cartoes_lote/` | `disparar`, `<lote.pk>.log` | `LoteEspelho.pk` e `LogAuditoria`, ação `cartao_lote_job`. O campo `arquivo` aponta para o PDF. (`app/relatorios/lote_espelho.py:116-146`, `app/relatorios/models.py:135`) |
| `porta_export/` | `disparar`, `emp<empresa>_<ano>-<mes>.log` | `MetricaSnapshot.chave`, `escopo_id`, `detalhe` e evento `porta_export_job`. (`app/folha/porta_export.py:953-955,1115-1121,1495-1514`) |
| `competencia_trancada/` | `disparar_no_ato`, `<empresa>_<mes>_<ano>.log` | `PeriodoFechado.empresa_id`, `mes`, `ano` e evento `disparar_encerramento_competencia_trancada`. (`app/ponto/models.py:962-987`, `app/chamados/services/competencia_trancada.py:305-332`) |
| Raiz | Comando `auditar_invariantes_chamados --html`, `invariantes_chamados.html` | Nenhum registro de origem do arquivo produzido pelo comando. (`app/chamados/management/commands/auditar_invariantes_chamados.py:1882-1892`) |
| `plano/` | Escritor [nao verificado] | Registro [nao verificado]. |

Os cinco escritores de logs abrem os arquivos em modo de acréscimo. Essa característica importa para o isolamento entre clientes. (`app/holerite/views.py:666,1660`, `app/relatorios/lote_espelho.py:131`, `app/folha/porta_export.py:1498`, `app/chamados/services/competencia_trancada.py:324`)

### Todos os nomes do x_4

| Nomes | Registro correspondente possível |
|---|---|
| `envios/1.log` | `EnvioHolerite.pk=1`. (`app/holerite/views.py:662`) |
| `lotes/6.log` até `21.log`, inclusive | `LoteHolerite.pk` igual ao número de cada arquivo. (`app/holerite/views.py:1654`) |
| `cartoes_lote/8.log`, `9.log`, `90.log` até `99.log` | `LoteEspelho.pk` igual ao número de cada arquivo. (`app/relatorios/lote_espelho.py:125`) |
| `porta_export/emp2_2026-11.log` | Pedido de medição da empresa 2, 11/2026. (`app/folha/porta_export.py:953-955,1497`) |
| `porta_export/emp3_2026-11.log` | Pedido da empresa 3, 11/2026. (`app/folha/porta_export.py:1119,1497`) |
| `porta_export/emp4_2026-05.log`, `emp4_2026-06.log`, `emp4_2026-10.log`, `emp4_2026-11.log`, `emp4_2026-12.log` | Pedidos da empresa 4 nas respectivas competências. (`app/folha/porta_export.py:1119,1497`) |
| `competencia_trancada/` | Nenhum arquivo no levantamento. (`x_4_pastas_em_producao.txt:28`) |

A existência desses registros em produção e a correspondência com todos os bytes dos arquivos são [nao verificado].

| Nomes restantes | Origem |
|---|---|
| `plano/corte.html`, `deck.html`, `gantt2.html`, `gantt3.html`, `gantt4.html`, `gantt.html`, `gantt_print.html`, `mapa.html`, `plano.html` | Nenhum registro identificado. [nao verificado] |
| `invariantes_chamados.html` | Escritor identificado, sem referência gravada no banco pelo escritor. (`app/chamados/management/commands/auditar_invariantes_chamados.py:1891`) |
| `perseguicao.html`, `smoke_lote_faltas.pdf`, `furos_preview.html`, `pendencias_ja_2026-07-18.csv`, `prontidao_ra.html`, `evolucao.html`, `painel.html`, `auditoria_folha_jun2026.html`, `auditoria_ra.csv`, `furos_batidas_2026-07-18.csv`, `adocao.html`, `teste_espelho.pdf`, `img_test.png`, `mapa_chamados_v1.html` | Escritor e referência no banco [nao verificado]. |

## 2. Leitores

A contagem de quatro inclui a porta comum e três pontos que apresentam endereços de arquivos de sistema. (`app/config/urls.py:40`, `app/templates/core/log_auditoria.html:73`, `app/chamados/management/commands/auditar_invariantes_chamados.py:1888-1892`)

| Pasta | Consumidor encontrado |
|---|---|
| `envios/` | A auditoria apresenta em texto o caminho do log. A tela de progresso consulta o registro do envio. (`app/holerite/views.py:671-699`, `app/templates/core/log_auditoria.html:73`) |
| `lotes/` | Caminho em texto na auditoria. (`app/holerite/views.py:1667-1671`, `app/templates/core/log_auditoria.html:73`) |
| `cartoes_lote/*.log` | Caminho em texto na auditoria. A porta de download do caderno entrega o PDF. (`app/relatorios/lote_espelho.py:141-146`, `app/relatorios/views.py:1372-1379`) |
| `porta_export/` | Endereço HTTP consumido por tela, comando ou API [nao verificado]. |
| `competencia_trancada/` | A descrição da auditoria informa a pasta e a competência. (`app/chamados/services/competencia_trancada.py:328-332`) |
| `plano/` | A porta pública consta na cópia, mas foi retirada no ar pelo patch fornecido. (`Caddyfile:34-36`, `x_5_caddy_no_ar.patch:5`) |
| Raiz | O comando anuncia `/media/invariantes_chamados.html`, cujo HTML aponta para `/media/mapa_chamados_v1.html`. (`app/chamados/management/commands/auditar_invariantes_chamados.py:1888-1892`) |

Existência de outros consumidores externos [nao verificado].

## 3. Clientes

**Sim, números de clientes diferentes podem coincidir.** Os registros de negócio estão em schemas separados, enquanto o armazenamento usa a mesma raiz de mídia. (`app/config/settings/saas.py:34-50,68,109-112`, `app/config/settings/base.py:104`)

- O registro de um envio, lote ou caderno comprova que aquele pedido existiu no cliente consultado. Outro cliente pode ter produzido um log com o mesmo nome. (`app/holerite/views.py:662-666,1654-1660`, `app/relatorios/lote_espelho.py:125-131`)
- O mesmo vale para empresa e competência. O schema é passado ao processo, mas falta no nome do arquivo. (`app/folha/porta_export.py:1488-1498`, `app/chamados/services/competencia_trancada.py:318-324`)
- Um arquivo antigo pode conter acréscimos de dois clientes. Ocorrência efetiva desse caso em produção [nao verificado].

**Decisão proposta:** criar os próximos logs em caminhos exclusivos por disparo, por exemplo `envios/<uuid>/1.log`, e registrar o caminho completo em `LogAuditoria.valor_depois`, dentro do evento que o escritor já emite. A porta exige correspondência exata desse campo, da ação esperada e do cliente corrente. (`app/core/models.py:349-369`, `app/core/observ.py:94-106`)

Os logs antigos sem comprovação ficam recusados e preservados. A mera existência de um número correspondente no banco não resolve a origem compartilhada. (`app/holerite/views.py:662-666`, `app/core/media_protegida.py:93-111`)

## 4. Foto

### Censo das telas

| Tela ou script | Pode aparecer para conta recusada pela porta? |
|---|---|
| Feed do dashboard, inclusive HTML devolvido pelo polling | Sim. Dashboard exige `ver_dashboard_gestao`, enquanto a selfie exige `ver_inconsistencias`. (`app/core/views.py:1170,1187,1205`, `app/templates/core/_d2_feed.html:6`, `app/core/media_protegida.py:57`) |
| Gaveta da batida no dashboard | Sim, pela mesma diferença de direito. (`app/core/views.py:983-1020`, `app/templates/core/dashboard2.html:247-249`) |
| Ampliação da selfie no dashboard | Sim. Usa o endereço recebido pela gaveta. (`app/templates/core/dashboard2.html:202-203,327-329`) |
| Ficha do colaborador, tabela de batidas | Sim. A ficha exige `ver_cadastro` e a foto exige `ver_inconsistencias`. (`app/colaboradores/views.py:577-587`, `app/templates/colaboradores/detalhe.html:186`) |
| Edição cadastral | Sim, por diferença de direito ou alcance. (`app/colaboradores/views.py:1514-1518`, `app/templates/colaboradores/editar.html:32-35`) |
| Cabeçalho da gaveta cadastral | Sim, por alcance. A gaveta busca o colaborador por número. (`app/colaboradores/views.py:1169-1178`, `app/templates/colaboradores/partials/_cabecalho_drawer.html:19-22`) |
| Cabeçalho cadastral dentro da gaveta de ausência | Sim. A gaveta exige `ver_ausencias` e a foto cadastral exige `ver_cadastro`. (`app/ponto/views.py:2104-2116`, `app/templates/ponto/partials/painel_ausencia.html:24`) |
| Prévia do documento na gaveta de ausência | Sim, por alcance ou ausência de referência válida. (`app/ponto/views.py:2104-2113,2147-2160`, `app/templates/ponto/partials/painel_ausencia.html:80`) |
| Histórico de documentos na mesma gaveta | Sim. A miniatura consulta a porta do documento por número. (`app/templates/ponto/partials/painel_ausencia.html:228-234`) |
| Lightbox genérico de documentos | Sim. A imagem recebe o endereço solicitado pela gaveta. (`app/templates/core/_drawer_generico.html:59-81`) |
| Documento no Resolver | Sim, por alcance. A projeção exige `ver_ausencias` antes de fornecer a URL, mas a porta ainda confere os titulares. (`app/chamados/services/resolver_caso.py:223-227`, `app/templates/chamados/partials/_resolver_pessoa.html:94-98`) |

### Endereços oferecidos sem imagem exibida

- Cobertura oferece `foto_url`, porém os cartões atuais desenham nome, matrícula e posto. (`app/ponto/views.py:3341-3347`, `app/templates/core/painel_operacional.html:361-372`)
- O serviço da ficha fornece a URL da selfie no JSON do mapa. O código do mapa desenha tipo, horário e origem. (`app/colaboradores/services/detalhe.py:79-88`, `app/templates/colaboradores/detalhe.html:225-250`)
- O aplicativo recebe atalhos de telas e usa APIs de envio de foto e documento. Consumidor nativo de imagem protegida, sua autenticação e cache [nao verificado]. (`app/api/painel_do_app.py:41-60`, `app/api/urls.py:59,83`)

### Menor solução comum

| Caminho | Custo estimado | Efeito |
|---|---:|---|
| Responder imagem neutra pela porta quando `Sec-Fetch-Dest: image` | 15–25 linhas | Exige tratar `/media/` e documento de ausência. Um `200` substituto altera o contrato de recusa. Cliente antigo sem esse cabeçalho fica sem o tratamento. Leitor de tela conserva o texto original da foto. (`app/core/media_protegida.py:126-138`, `app/ponto/views.py:2147-2160`) |
| Manipulador único de erro nas duas cascas | 18–24 linhas | Preserva os códigos HTTP, atende imagens inseridas depois por AJAX e permite ajustar `alt` para “Imagem indisponível”. (`app/templates/base.html:83`, `app/templates/base_app.html:77`, `app/templates/core/dashboard2.html:181,248`) |
| Tratamento em cada imagem | 30–45 linhas | Repete o tratamento entre templates e scripts, inclusive as ampliações. (`app/templates/core/dashboard2.html:203,248`, `app/templates/core/_drawer_generico.html:70-79`) |

Custos e comportamento efetivo em navegador [nao verificado].

**Escolha:** manipulador comum instalado cedo no `<head>` das duas cascas, capturando erros de `<img>` de `/media/` e da porta do documento de ausência. Substituir a imagem por quadro neutro local, com texto alternativo e sem repetir a requisição recusada. A miniatura histórica já tem um `onerror` que esconde a imagem e precisa ser adaptado ao mesmo tratamento. (`app/templates/base.html:83`, `app/templates/base_app.html:77`, `app/templates/ponto/partials/painel_ausencia.html:230-234`)

## 5. Entrega e cache

- **Caddy.** Aplicar `header >Cache-Control "private, no-store"` dentro de `handle_response @accel`, onde ocorre a entrega final pelo `file_server`. Aplicar a mesma política às respostas normais das portas protegidas, incluindo recusas. O middleware atual abrange HTML, enquanto o handoff entrega os bytes pelo Caddy. (`Caddyfile:11-16`, `app/core/middleware.py:231-241`)
- **Plano.** Incorporar à cópia a retirada da porta pública já informada no x_5. (`Caddyfile:34-36`, `x_5_caddy_no_ar.patch:5`)
- **Service worker.** A mídia cai hoje no ramo de rede primeiro, com possibilidade de recuperar uma cópia antiga quando a rede falha. Acrescentar antes dos demais ramos o tratamento das portas de arquivos protegidos, com busca de rede usando `cache: 'no-store'` e sem recuperação do CacheStorage. (`app/static/sw.js:29-48,80-84`)
- **Cache anterior.** A ativação do novo service worker já elimina caches das versões anteriores. Existência de imagens guardadas fora desse mecanismo [nao verificado]. (`app/static/sw.js:17-23`)
- **Aplicativo.** As imagens abertas pelas cascas web recebem o tratamento comum. O comportamento do armazenamento nativo [nao verificado]. (`app/templates/base_app.html:77`, `app/api/painel_do_app.py:41-60`)

## 6. Teto e o que fica de fora

| Parte | Produto | Teste | [nao verificado]
|---|---:|---:|
| Origem e recusa na mídia | 32 | 25 |
| Cinco escritores e prova do caminho | 35 | 45 |
| Quadro neutro nas cascas | 24 | 27 |
| Service worker | 8 | 12 |
| Isolamento entre clientes | 0 | 18 |
| Entrega pelo Caddy | 10 | 8 |
| **Total estimado** | **109** | **135** |

Estimativa [nao verificado]. A faixa proposta respeita o teto de 120/140 e deixa 11/5 linhas de margem.

Ficam de fora:

- A recuperação de arquivos antigos cuja origem não possa ser comprovada, inclusive os relatórios soltos. Os arquivos ficam guardados e a porta os recusa. (`app/core/media_protegida.py:93-111`)
- A auditoria completa das leituras documentais autorizadas, reservada pelo contrato para outra obra. (`app/core/observ.py:94-106`)
- Alterações no aplicativo nativo e na fila offline da batida. Seus contratos são independentes do tratamento da imagem protegida. (`app/static/sw.js:109-115`, `app/api/views.py:847-868`)
- Migration. O campo JSON `LogAuditoria.valor_depois` já comporta o caminho exato. (`app/core/models.py:363`)

## 7. Testes existentes [nao verificado]

| Teste | Cobertura atual | [nao verificado]
|---|---|
| `app/core/tests/test_media_protegida.py:169-173` | Direito de Sistema. Atualmente aceita caminhos fictícios sem origem. Precisa ser corrigido nesta fatia. |
| `app/core/tests/test_media_protegida.py:192-220` | Órfão recusado ao superusuário, trilha única, preservação do arquivo, retirada de direito e conta inativa. |
| `app/core/tests/test_media_protegida.py:81-108` | Selfies e foto cadastral, incluindo acesso próprio. |
| `app/core/tests/test_media_portas_diretas.py:94-149` | Portas por número, titular autorizado, link assinado e alcance dos documentos coletivos. |
| `app/holerite/tests/test_selo_job_envio.py:80`, `app/holerite/tests/test_selo_job_lote.py:72` | Disparo dos jobs de holerite. |
| `app/relatorios/tests/test_selo_job_lote_espelho.py:165` | Disparo do caderno. |
| `app/folha/tests/test_porta_sem_beco.py:71,167` | Disparo e falha da medição de exportação. |
| `app/chamados/tests/test_competencia_trancada.py:78` | Processo próprio para competência grande. |
| `app/tenants/test_isolamento.py:28-39` | Isolamento dos registros entre schemas. |
| `app/ponto/tests/test_drawer_ausencia_no_molde.py:135-168`, `app/chamados/tests/test_resolver_decide.py:949` | Endereços e prévias dos documentos. |
| `app/core/tests/test_sw_offline_fallback.py:79-98` | Comportamento de rede e cache. |
| `app/core/tests/test_smoke_chromium.py:278-294` | Infraestrutura de teste das duas cascas no navegador. |

Prova específica de origem isolada dos logs, quadro neutro e cabeçalho efetivo do Caddy [nao verificado].

## decisoes:

- **A-1.** Completar o ramo reservado de `_PASTAS`. Exigir origem comprovada e `_direitos` com `ver_saude_sistema`. Manter `get_colaboradores_visiveis` na guarda dos documentos pessoais. (`app/core/media_protegida.py:53-90,100-123`)
- **A-2.** Fazer os cinco escritores criarem caminhos exclusivos por disparo e incluírem o caminho relativo completo no evento existente de auditoria. Conferir ação e caminho exatos no schema corrente. (`app/holerite/views.py:662,1654`, `app/relatorios/lote_espelho.py:125`, `app/folha/porta_export.py:1497`, `app/chamados/services/competencia_trancada.py:318`)
- **A-3.** Recusar e registrar arquivos de sistema sem referência comprovada, inclusive para superusuário, usando `_anotar_orfao`. Preservar os arquivos e os eventos de auditoria. (`app/core/media_protegida.py:93-98`, `app/core/observ.py:104-106`)
- **A-4.** Distinguir os logs dos PDFs de `cartoes_lote/`, inclusive nos caminhos exclusivos novos. (`app/core/media_protegida.py:64,103-104`)
- **A-5.** Instalar o tratamento visual único nas duas cascas, preservando as recusas HTTP atuais e o texto alternativo acessível. (`app/templates/base.html:83`, `app/templates/base_app.html:77`, `app/core/tests/test_media_protegida.py:45`, `app/ponto/tests/test_servir_documento.py:54`)
- **A-6.** Retirar as portas protegidas do fallback de cache do service worker. (`app/static/sw.js:29-48,80-84`)
- **A-7.** Entregar à sessão a política de cache do Caddy e incorporar a retirada de `/plano/*` já realizada no ar. (`Caddyfile:11-16,34-36`)
- **A-8.** Preservar acesso próprio, link assinado e anexo autorizado do chamado. (`app/core/tests/test_media_protegida.py:81-108`, `app/core/tests/test_media_portas_diretas.py:115-137`)

## ARQUIVOS:

Produto:

- `app/core/media_protegida.py:52`
- `app/holerite/views.py:650`
- `app/relatorios/lote_espelho.py:116`
- `app/folha/porta_export.py:1475`
- `app/chamados/services/competencia_trancada.py:305`
- `app/templates/base.html:83`
- `app/templates/base_app.html:77`
- `app/templates/ponto/partials/painel_ausencia.html:230`
- Novo partial comum de quadro neutro, incluído pelas duas cascas. (`app/templates/base.html:83`, `app/templates/base_app.html:77`)
- `app/static/sw.js:33`

Testes: [nao verificado]

- `app/core/tests/test_media_protegida.py:169`
- `app/holerite/tests/test_selo_job_envio.py:80`
- `app/holerite/tests/test_selo_job_lote.py:72`
- `app/relatorios/tests/test_selo_job_lote_espelho.py:165`
- `app/folha/tests/test_porta_sem_beco.py:71`
- `app/chamados/tests/test_competencia_trancada.py:78`
- `app/tenants/test_isolamento.py:28`
- `app/core/tests/test_smoke_chromium.py:278`
- `app/core/tests/test_sw_offline_fallback.py:79`

Com a sessão:

- `Caddyfile:11-16,34-36`

## leitores:

- Porta comum de mídia. (`app/config/urls.py:40`)
- Tela de auditoria, que apresenta os caminhos operacionais em texto. (`app/templates/core/log_auditoria.html:73`)
- Endereço anunciado pelo comando de invariantes. (`app/chamados/management/commands/auditar_invariantes_chamados.py:1892`)
- Link do relatório de invariantes para o mapa. (`app/chamados/management/commands/auditar_invariantes_chamados.py:1888`)

## escritores:

- Cinco escritores de logs operacionais. (`app/holerite/views.py:653,1641`, `app/relatorios/lote_espelho.py:116`, `app/folha/porta_export.py:1475`, `app/chamados/services/competencia_trancada.py:305`)
- Um escritor de relatório HTML solto, sem registro de origem do arquivo. (`app/chamados/management/commands/auditar_invariantes_chamados.py:1891`)

## RED:

| Prova proposta | Defeito que deve pegar |
|---|---|
| Sistema com origem comprovada, três contas | Liberar sem direito ou exigir alcance pessoal para o registro operacional. (`app/core/media_protegida.py:72-90,108-111`) |
| Cada escritor grava caminho e referência correspondentes | Voltar ao nome compartilhado ou deixar de registrar o caminho exato. (`app/holerite/views.py:662,1654`, `app/relatorios/lote_espelho.py:125`, `app/folha/porta_export.py:1497`, `app/chamados/services/competencia_trancada.py:318`) |
| Dois schemas, mesmo número de pedido | Autorizar os bytes do outro cliente pelo número coincidente. (`app/tenants/test_isolamento.py:28-39`) |
| Legado, raiz e plano sem origem, inclusive superusuário | Liberar por prefixo, apagar o arquivo ou perder a trilha. (`app/core/media_protegida.py:93-111`) |
| Foto recusada nas duas cascas, inicial e inserida dinamicamente | Mostrar imagem quebrada, manter texto alternativo enganoso ou alterar a recusa HTTP. (`app/templates/core/dashboard2.html:181,248`, `app/core/tests/test_media_protegida.py:45`) |
| Imagem própria autorizada | Substituir por quadro neutro uma imagem que deveria abrir. (`app/core/tests/test_media_prote

[truncado em 20000 de 20572 caracteres]

## 29/12 14:59 · sessao db3bd108f9d2 · ESCOPO-POR-BASE · verificador · origem=Code

RESUMO: bloqueia 1 | fila 4 | proximo: ajustar o teto de testes | onde: app/core/tests/test_crons_na_documentacao.py:28

**1. Troca de cliente durante o pedido**

- As três cascas usam o middleware de tenant antes do middleware da trilha, com uma única conexão Django configurada. app/config/settings/saas.py:67-95; app/config/settings/base.py:60-62.
- A troca dentro de uma requisição encontrada é justamente o provisionamento pelo painel. O `tenant_context(cliente)` envolve a criação do administrador. app/tenants/views.py:52; app/tenants/bootstrap.py:20-40.
- As demais trocas encontradas pertencem a comandos, crons e conexões independentes de leitura. app/tenants/cron.py:25; app/sse_server.py:39-44.
- Nenhum caminho de clique comum que perderia o autor foi encontrado. A igualdade em produção permanece [nao verificado].

**2. Requisição sem tenant**

- Continua recuperando o usuário autenticado quando `schema` é `None`. app/core/observ.py:120-125.
- Admin público passa pelo middleware de tenant. O app por token autentica dentro da view, e o middleware guarda a requisição inteira. app/config/urls_public.py:7; app/core/middleware.py:96-110; app/api/credencial.py:186-199.
- Comando sem requisição conserva o ator do processo. Comportamento efetivo de views assíncronas [nao verificado]. app/core/observ.py:126-127.

**3. Leitores da trilha**

- **Fila 1:** a tela de auditoria mostra `—` para usuário vazio, ocultando `sistema:painel`. app/templates/core/log_auditoria.html:58.
- O relatório de atos de gestão reconhece o prefixo `sistema:` e seleciona atos por usuário. app/core/atos_de_gestao.py:316,534-543.
- O censo de portas e a tranca de atos humanos exigem usuário preenchido. app/core/portas_da_tela.py:179-181; app/chamados/juizes.py:1463-1465.
- O vigia de estados aceita o ator textual. O contador de crons seleciona somente atores correspondentes aos comandos cadastrados. app/chamados/services/vigia_loop.py:33,84-91.

**4. Duplicidade**

- **Fila 2:** sim, `unica=True` compara usuário e ator. Uma linha antiga com autoria diferente pode gerar outra. O provisionamento em questão usa o valor padrão `unica=False`. app/core/observ.py:94-95,143-158; app/core/credenciais.py:115-116.

**5. Outros escritores**

- A gravação permanece centralizada em `evento`. app/core/observ.py:158.
- **Fila 3:** `registrar_log` e `_trilha` de credenciais recuperam o usuário da requisição e o passam explicitamente. A célula também guarda o autor recuperado da requisição para uso posterior na trilha. app/core/auditoria.py:19-22; app/core/credenciais.py:112-119; app/ponto/portas/celula.py:1757-1759; app/ponto/services/fechamento.py:1618-1624.
- Uso desses caminhos com usuário de outro schema [nao verificado].

**6. Prova**

- M1 e M4 caíram no teste do provisionamento. M2 caiu no clique comum e M3 na precedência do autor explícito. x_4_prova.txt:2-5,10-11; app/tenants/test_control_plane.py:53; app/core/tests/test_trilha_com_contexto.py:66,81.
- M5 reproduziu as 12 falhas e erros. M6 e M7 caíram no selo dos horários. Os detalhes individuais das exceções permanecem [nao verificado]. x_4_prova.txt:6-8.
- O caso de origem passa pela view real, middleware da trilha, provisionamento e consulta dentro do cliente criado. O teste monta `request.tenant` manualmente e confere usuário vazio, ator e IP. A coincidência dos dois IDs não é afirmada pelo teste. app/tenants/test_control_plane.py:12,40-53.

**7. Teto — BLOQUEIA**

- Produto: **14/16** linhas.
- Testes: **22/20** linhas. São 10 da trilha, 10 do painel e 2 do selo de horários. x_1_cura.patch; app/docs/CORTES.md:3680.
- Contagem pelo diff fornecido. Conferência independente por `git diff --numstat` [nao verificado], pois a cópia está sem metadados Git.

**8. Importação e CORTES**

- A importação tardia evita acessar `connection` nos testes sem requisição. Em produção, a conexão já está configurada; nenhum efeito novo identificado. app/core/observ.py:109-127; app/config/settings/saas.py:83-93.
- **Fila 4:** a isenção abrange documentos com horários ainda vigentes, como o corte da madrugada de 26/12. A consulta oficial continua coberta pelo selo. app/docs/CORTES.md:2468-2469; app/docs/CRONS.md:35-42; app/core/tests/test_crons_na_documentacao.py:64-85,103-104.

## 29/12 14:54 · sessao 3a1d5e742958 · - · - · origem=Ronald (tmux)

RESUMO: bloqueia 6 | fila 4 | commit 982f7d24e9ff2e7f099b59fc237bd92029208671 | proximo: Ronald decidir o destino da obra | onde: bin/runner_bancada/teste.py:981

**AVISO AO RONALD:** 326 pontos OK informados, 2 falhas contabilizadas e 885 faltantes na parte 2. Parte 1 sem conta disponível. Quatro grupos com OK interno, oito chamadas sem saída verde, 27/28 defeitos pegos. Código 489 linhas, teste 1.000. Recomendação: encerrar. `x_4_rodada.txt:1-9`, `teste.py:1000`, `orquestrador.py:367`, `trabalho.py:122` [nao verificado]

### Os sete bloqueios anteriores

1. **FECHADO — caso 07.** Disputa a vaga com o trabalho vivo e sem saída da execução. M13 caiu em A07. `teste.py:345-366`, `defeitos_1.log` [nao verificado]
2. **ABERTO — descoberta.** Incluiu preparo, escritas e concorrentes distintos. A cobertura inteira continua sem demonstração. `teste.py:608-720` [nao verificado]
3. **ABERTO — contagem.** Melhorou a confirmação da morte e a conferência intermediária. Ainda há situações de contagem incorreta. `teste.py:114-128,225-239,942-954` [nao verificado]
4. **FECHADO — leitor impedindo commit da abertura.** A transação exclusiva precede a abertura e a conferência final do prazo. M24 caiu em D4_LEITOR. `trabalho.py:15-44`, `defeitos_2.log` [nao verificado]
5. **FECHADO — erro do filho.** O pai recolhe antes da recuperação e antes de reservar novamente. M18 caiu em D5. `orquestrador.py:318-333`, `defeitos_2.log`
6. **ABERTO — mutantes.** M01 falhou no próprio controle verde. `teste.py:432-438,177-178`, `defeitos_1.log:1` [nao verificado]
7. **ABERTO — limpeza.** O órfão anterior ao registro ganhou prova, mas a limpeza pode sinalizar processos de outra rodada. `teste.py:26,241-262,764-778` [nao verificado]

Reinicialização normal e grupo já recolhido continuam **FECHADOS**, pelas provas D6 e D7. Reinicialização física [nao verificado]. `teste.py:540-558`, `defeitos_2.log` [nao verificado]

### D1 a D8

| Pedido | Veredito | Evidência |
|---|---|---|
| D1 | FECHADO | `trabalho.py:15-44`, `orquestrador.py:148-159` |
| D2 | FECHADO | `orquestrador.py:300-333`, `teste.py:507-527` | [nao verificado]
| D3 | FECHADO | `teste.py:345-366` | [nao verificado]
| D4 | ABERTO | Descoberta interrompida e equivalência dos caminhos sem prova completa. `teste.py:704-715,925-954` | [nao verificado]
| D5 | ABERTO | Contagem e identidade da morte ainda vulneráveis. `teste.py:225-239,942-954` | [nao verificado]
| D6 | ABERTO | M01 sem controle verde. `teste.py:432-450,844-848` | [nao verificado]
| D7 | ABERTO | Identidade compartilhável e limpeza sem prazo próprio. `teste.py:26,241-262` | [nao verificado]
| D8 | ABERTO | Divisão implementada, cobertura e encerramento incompletos. `teste.py:925-986` | [nao verificado]

### Os seis bloqueios desta volta

- **B1 — descoberta incompleta.** Cada parte refaz sua descoberta independentemente. A parte 1 terminou rc=75 sem resumo. A parte 2 deixou 885 pontos conhecidos. Igualdade das listas iniciais [nao verificado]. `teste.py:925-933`, `x_4_rodada.txt:2-3` [nao verificado]
- **B2 — conta incorreta.** Se SIGALRM chegar após incrementar PONTOS e antes de retirar o ponto da fila, esse mesmo ponto entra também em FALTARAM. Se chegar após incrementar faltaram, pode contá-lo duas vezes. `teste.py:942-954,977-985` [nao verificado]
- **B2 — identidade da morte.** Um PID reutilizado por outro filho da mesma rodada pode aproveitar a saída SIGKILL anterior. A primeira conferência ignora o instante de nascimento e a identidade da autorização. `teste.py:225-228`, `orquestrador.py:306` [nao verificado]
- **B3 — M01.** O controle lança A normalmente e depois cria deliberadamente outro processo com o mesmo token. A conferência genérica reprova os dois nascimentos, mesmo quando a segunda abertura foi recusada corretamente. `teste.py:177-178,432-438,740-748` [nao verificado]
- **B4 — processo alheio.** Duas chamadas que herdem o mesmo BANCADA_GRUPO compartilham a identidade. Quando uma termina, sua limpeza pode matar a outra e seus descendentes. A leitura de `/proc/*/environ` também alcança processos alheios. `teste.py:25-26,241-262,981` [nao verificado]
- **B5 — teto.** Uma chamada pode ultrapassar 600 segundos durante a limpeza, pois SIGALRM fica bloqueado no fechamento e a última limpeza roda fora da vigia, sem limite de espera. `teste.py:217-223,241-262,919,980-986` [nao verificado]
- **B6 — provas incompletas.** O grupo dois pode passar com execuções sucessivas. Basta o primeiro terminar antes de o segundo disputar a vaga. A conferência final genérica também deixa F5, F6 e F7 dependentes de cenários específicos. `teste.py:171-199,468-475,693-700` [nao verificado]

### Casos, contagem e grupos

- **Caso 07:** pega a liberação imediata da vaga. Uma liberação indevida posterior às primeiras consultas dos recuperadores ainda pode escapar, porque a barreira é liberada logo depois delas. `teste.py:357-366` [nao verificado]
- **Doze casos:** controles verdes demonstrados para 01, 03, 04, 05, 07, 08, 09, 10, 11 e 12. Casos 02 e 06 [nao verificado]. Zero adiados. A conta formal da parte 1 [nao verificado]. `teste.py:792-839,844-874`, `x_4_rodada.txt:2,8-9` [nao verificado]
- **Quedas:** descoberta inicial da parte 2 soma 356 pontos. Seus 326 OK, uma tentativa com Prazo e uma falha de teto foram registrados. FALHARAM mistura falha de ponto e falha da rodada. O total das duas partes [nao verificado]. `quedas_2.log:1-23`, `teste.py:985` [nao verificado]
- **FALTARAM:** inclui a fila conhecida. Uma interrupção durante a descoberta inicial deixa modos ainda inexplorados apenas em RAMOS_SEM_EXPLORAR. `teste.py:916,926-933,982-985` [nao verificado]

| Grupo | Resultado informado | Conferência |
|---|---|---|
| dois | OK interno, rc137 | Simultaneidade insuficientemente provada. `teste.py:468-475` | [nao verificado]
| sem_espaco | OK interno, rc137 | Exige 82, diagnóstico e consumo preservado. `teste.py:565-596` | [nao verificado]
| ocupado | OK interno, rc137 | Exige 81 e nenhuma abertura nova. `teste.py:568-589` | [nao verificado]
| estragado | Dois OK internos, rc137 | Truncamento e alteração, restauração e abertura posterior. `teste.py:582-596` | [nao verificado]
| defeitos | 27/28, rc137 nas duas partes | 27 REDs aceitos após controle verde. `teste.py:842-875` | [nao verificado]

Saídas dos grupos em `x_4_rodada.txt:4-9`. Causa dos rc137 [nao verificado].

### Regressões, proibido e fila

A conferência de ABERTURA_INCERTA melhorou: exige ausência de abertura, consumo correspondente e execução. Regressão operacional adicional das sete regras [nao verificado]. `teste.py:183-195` [nao verificado]

**Fila 4**

- Prazo ocupado aceito pela prova até 1,5 segundo, acima do segundo contratado. `teste.py:569-574` [nao verificado]
- Reutilização explícita do boot-id antigo continua possível. `orquestrador.py:75-85,358`
- Hard link preexistente em raiz artificialmente marcada ainda permite escrita externa. `orquestrador.py:62-68,96`
- Ruff reportou 12 erros. `x_4_rodada.txt`, `teste.py:358,685,746,867` [nao verificado]

Identidade Git da cópia [nao verificado], pois não há metadados Git disponíveis. Nenhum teste executado ou arquivo alterado nesta verificação. [nao verificado]

## 29/12 14:52 · sessao 2128a31cf6fb · CENTRAL-DE-ACAO-LISTA-F4 · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED-CERTO, mutantes e volta intermediária | onde: app/ponto/services/gestao_he.py:446

## Construção

- **A-1 e A-2:** extraídos `_dias_julgados`, `_maior_espiga` e `_ordem_espiga`, compartilhados com `enriquecer`. (app/ponto/services/gestao_he.py:234-247,317,339,385,392)
- **A-3 a A-5:** a Resolver solicita leitura curta na lista geral. O caminho lê o retrato, consulta decisões e conserva minutos, ordem e ocorrências. (app/chamados/services/resolver.py:84-85, app/ponto/services/gestao_he.py:441-463)
- **A-6 a A-8:** a busca por CPF e os demais consumidores continuam usando o enriquecimento completo. O julgamento consulta as decisões vigentes a cada leitura. (app/ponto/services/gestao_he.py:92-107,410-463)

## RED e contraprovas

Todos os quatro testes estão em `app/chamados/tests/test_resolver_he_leitura_lista.py`.

| Selo | Resultado esperado na BASE | Evidência exigida |
|---|---|---|
| A-R1, linha 34 | Vermelho | Duas consultas dentro do leitor, custo constante entre 1 e 3 pessoas, nenhuma montagem de calendário. |
| A-R2, linha 67 | Verde | Pílulas e casos seguem a decisão real e sua revogação. A foto permanece fixa. | [nao verificado]
| A-R3, linha 91 | Verde | Espiga decidida, empates, nomes do retrato, repetições, limite exato, retrato vazio e ausência de cadastro. | [nao verificado]
| A-R4, linha 115 | Verde | POST de ciência com CPF parcial pontuado, ambos os donos e composição com pessoa. | [nao verificado]

A causa do RED de A-R1 está na BASE, que chama `enriquecer` e executa consultas de cadastro, decisões, lavratura e montagem de calendário. (BASE, app/ponto/services/gestao_he.py:267-279,327-329,432-435)

Execução do RED e das contraprovas pelo Code. [nao verificado]

## Defeitos a plantar

Trechos literais do código entregue e suas substituições:

| Onde | Antes | Depois | Selo |
|---|---|---|---|
| resolver.py:85 | `leitura_curta=colab_id is None` | `leitura_curta=False` | A-R1 |
| gestao_he.py:456 | `dias = _dias_julgados(c, vivo, limite=limite)` | Mesma linha seguida de `_calendario(_tira(c['dias'], ini, fim))` | A-R1 |
| gestao_he.py:237 | `estado=estado_do_dia(vivo, c['colab'], d.get('data'))` | `estado=d.get('estado')` | A-R2 |
| gestao_he.py:93 | `DecisaoHE.objects.vigentes()` | `DecisaoHE.objects.all()` | A-R2 |
| gestao_he.py:238 | `acima=acima_do_limite(d.get('minutos') or 0, limite)` | `acima=int(d.get('minutos') or 0) >= int(limite)` | A-R3 |
| gestao_he.py:457 | `maior=_maior_espiga(dias)` | `maior=_maior_espiga([d for d in dias if d['estado'] == 'sem_decisao'])` | A-R3 |
| gestao_he.py:247 | `return (-linha['maior'], linha['nome'])` | `return (-linha['maior'], linha['colab'])` | A-R3 |
| gestao_he.py:446 | `if leitura_curta and not _busca:` | `if leitura_curta or _busca:` | A-R4 |
| gestao_he.py:446 | `if leitura_curta and not _busca:` | `if not _busca:` | Selo individual R1 e R4 |

Mutante de deduplicação para A-R3, em `app/ponto/services/gestao_he.py:461-463`.

Antes:

```python
return ['%s:%s:%s' % (c['colab'], d['data'], d['minutos'])
        for c in _vis['colabs'] for d in c['dias'] if d.get('estado') == 'sem_decisao'
        and (d.get('acima') or not so_acima)]
```

Depois:

```python
return list(dict.fromkeys([
    '%s:%s:%s' % (c['colab'], d['data'], d['minutos'])
    for c in _vis['colabs'] for d in c['dias'] if d.get('estado') == 'sem_decisao'
    and (d.get('acima') or not so_acima)]))
```

Mordida efetiva dos mutantes. [nao verificado]

## Contagem do diff

| Arquivo | Inclusões | Remoções |
|---|---:|---:|
| app/ponto/services/gestao_he.py | 38 | 10 |
| app/chamados/services/resolver.py | 1 | 1 |
| app/chamados/tests/test_resolver_he_leitura_lista.py | 131 | 0 |

**Produto: 50/50 linhas alteradas. Testes: 131/150 linhas.** [nao verificado]

Validação sintática por AST dos três arquivos e `git diff --check` concluídos sem erros.

## Pendências de certificação

- RED na BASE, GREEN, mutantes, selos existentes, suíte inteira, bateria e APROVA-DIFF. [nao verificado] [nao verificado]
- Igualdade campo a campo na sombra, com todos os filtros. [nao verificado]
- Medição de desempenho posterior em produção. [nao verificado]

**LEI-AKITA:** origem=`gestao_he.py::_dias_julgados`, testemunha=`estado_do_dia`, `acima_do_limite`, retrato lavrado, RED=A-R1, quem-mais-le=Resolver, Gestão de HE, PDF, gaveta, ciência e período, juizes novos=0, padrao=Single Source of Truth. (app/ponto/services/gestao_he.py:234-247, app/docs/GLOSSARIO.md:11)

Perguntas de lei: **0**. (CLAUDE.md:185-213, aval x_1 fornecido)

## 29/12 14:50 · sessao a244e958430d · CENTRAL-DE-ACAO-LISTA · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED-CERTO, mutantes e verificação | onde: app/core/tests/test_smoke_resolver_proxima_guardada.py:53

Construção entregue dentro dos dois tetos do aval. A confirmação comportamental permanece [nao verificado].

### Decisões

| Decisão | Implementação |
|---|---|
| A-1 | Uma resposta HTML guardada em memória, usando a próxima identidade e o endereço da linha. `_js_resolver.html:318-343` |
| A-2 | Captura de identidade, filtro, marca, instante e pedido. `_js_resolver.html:314-342` |
| A-3 | Argumento opcional de HTML pronto, aproveitando a instalação comum. `_drawer_generico.html:13-53` |
| A-4 | Consumo no avanço, com descarte anterior à instalação. `_js_resolver.html:380-399` |
| A-5 | Antecipação pelo evento de conteúdo, conservando o orçamento na mesma pessoa. `_js_resolver.html:318-332,734-742` |
| A-6 | Invalidação por navegação, fotografia e fechamento. `_js_resolver.html:134,180,230,346` |
| A-7 | Gravações pendentes impedem antecipar a pessoa afetada. A conclusão invalida sua guarda. `_js_resolver.html:329,604-639` |
| A-8 | Coletivos invalidam a guarda antes da atualização integral. `_js_resolver.html:629-632,674,856` |
| A-9 | Comparação literal de `contados`. `_js_resolver.html:316` |
| A-10 | Prazo de 60 segundos, três buscas por permanência e suspensão em aba oculta. `_js_resolver.html:310-345` |
| A-11 | Rejeição silenciosa de respostas inválidas e abertura normal quando necessário. `_js_resolver.html:334-343,387-397` |
| A-12 | Conservados os caminhos de continuação, próxima pessoa gravando e fim de página. `_js_resolver.html:380-442` |
| A-13 | Frescor limitado pelo prazo e pelas invalidações locais. `_js_resolver.html:314-316,629` |
| A-14 | Chamadas existentes continuam pelo GET do componente comum. `_drawer_generico.html:24-32` |
| A-15 | Tetos respeitados, conforme contagem abaixo. |

Os caminhos `_js_resolver.html` e `_drawer_generico.html` correspondem respectivamente a `app/templates/chamados/partials/` e `app/templates/core/`.

### REDs preparados

Arquivo [test_smoke_resolver_proxima_guardada.py](core/tests/test_smoke_resolver_proxima_guardada.py).

| RED | Motivo previsto da falha na BASE |
|---|---|
| A-R1 | A espera pelo GET antecipado de Bia vence sem resposta. Linha 53. |
| A-R2 | A primeira guarda exigida inexiste. A prova também confere a gravação retida e o caso restante. Linha 82. |
| A-R3 | A guarda anterior ao ato coletivo inexiste. Linha 97. |
| A-R4 | Inexiste pedido antecipado para reter e aposentar. Linha 111. |
| A-R5 | Inexiste consumo antecipado com a marca intacta. Linha 133. |
| A-R6 | Inexistem a primeira busca e o temporizador de renovação. Linha 154. |
| A-R7 | Inexiste GET antecipado para simular as falhas HTTP e de transporte. Linha 133. |
| A-R8 | Inexiste avanço pela guarda até o fim da lista. Linha 53. |

Todos os REDs efetivos permanecem [nao verificado].

### Defeitos plantados para o Code aplicar

| Defeito | Trecho original → mutante | RED esperado |
|---|---|---|
| Ignorar guarda | `abrirPessoa(proxima, aviso, html)` → `abrirPessoa(proxima, aviso, undefined)` | A-R1 |
| Aceitar marca alterada | `pedido.contados === linha.dataset.contados` → `true` | A-R5 |
| Ignorar identidade do pedido | `!(guardada === pedido)` → `!true` | A-R4 |
| Ignorar gravação individual | Retirar `\|\| gravando.has(linha.dataset.pessoa)` da linha 329 e `\|\| guardada?.pessoa === secao.dataset.resolverPessoa` da linha 629 | A-R2 |
| Ignorar coletivo | `if (coletivo \|\| guardada?.pessoa === secao.dataset.resolverPessoa)` → `if (guardada?.pessoa === secao.dataset.resolverPessoa)` | A-R3 |
| Invalidar por saída local | `linha.remove();` → `linha.remove(); descartarGuardada();` | A-R1 |
| Contar idade pela entrega | `guardada = {...pedido, html};` → `guardada = {...pedido, inicio: Date.now(), html};` | A-R6 |
| Buscar indefinidamente | Retirar `\|\| tentativas >= 3` da linha 329 | A-R6 |
| Ignorar fechamento | Retirar o ouvinte `drawer:fechou` da linha 346 | A-R4 |
| Instalação incompleta | `if (window.htmx)` → `if (window.htmx && htmlPronto === undefined)` em `_drawer_generico.html:40` | A-R8 |

A-R2 usa um mutante composto porque a proteção individual foi implementada tanto na autorização da busca quanto na conclusão da gravação. A morte do mutante isolado da conclusão permanece [nao verificado].

### Contagem do diff

| Produto | Postas + tiradas |
|---|---:|
| `_js_resolver.html` | 56 + 6 |
| `_drawer_generico.html` | 4 + 4 |
| **Total** | **70/70** |

| Testes | Postas + tiradas | [nao verificado]
|---|---:|
| `test_smoke_resolver_proxima_guardada.py` | 173 + 0 |
| `test_smoke_resolver.py` | 2 + 1 |
| `test_smoke_resolver_lista.py` | 2 + 1 |
| `test_smoke_resolver_portas.py` | 1 + 0 |
| **Total** | **180/180** |

Conferências estáticas de AST dos arquivos Python e `git diff --check` realizadas. REDs executados, mutantes, navegador, JavaScript, suíte inteira, bateria, desempenho em produção e APROVA-DIFF [nao verificado]. [nao verificado]

Perguntas de lei: 0.

LEI-AKITA: origem=abertura da Resolver, testemunha=GET pessoa e contados da linha, RED=A-R1 a A-R8, quem-mais-le=componente comum e ouvintes da Resolver, juizes novos=0, padrao=Single Source of Truth

## 29/12 14:36 · sessao a0919690686e · ESCOPO-POR-BASE · construtor · origem=Code

RESUMO: verde | proximo: Code rodar R1, R2 e conferir mutante | onde: app/core/tests/test_media_protegida.py:64

- **Cura:** hora fixa UTC acrescida de `timedelta(minutes=Batida.objects.count())`. Sem relógio real ou estado novo. `app/core/tests/test_media_protegida.py:67`.
- **Teto:** 220 inserções, 0 exclusões de teste desde `ac1a481a`. Delta desta volta: +3/-2. Zero linhas de produto.
- **Mutante:** retirar o acréscimo de `timedelta` na linha 67. R1 deve voltar a falhar por duplicidade, conforme a restrição em `app/ponto/models.py:111` e as chamadas repetidas nas linhas 88 e 98 do teste.

`git diff --check` passou. R1, R2 e mutante aguardam certificação pelo Code [nao verificado]. [nao verificado]

## 29/12 14:35 · sessao df3e51639b5f · CENTRAL-DE-ACAO-LISTA · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 9 | proximo: passos 1, 2 e 4 | onde: app/chamados/services/resolver_lavrado.py:48

**DIVERGENCIA**

Nenhuma. D1 fechada, sem nova divergência. O limiar de 0,3 s agora abrange `_he_atual` inteiro, inclusive o trabalho posterior a `casos_de_he`. A conta da Central é medida separadamente. Leitura fiel ao aval. `x_1_aval.txt:6`, `CLAUDE.md:31`, `app/chamados/services/resolver_lavrado.py:48-56`, `app/chamados/views_resolver.py:322`.

**OBSERVACAO**

- O1 — Passo 1. Conforme às letras a) e d). O diff fornecido respeita o local do corte. Manter os oito testes intactos, duas voltas, sem LACO e medida antes do pouso. A espera pela competência 12 caiu. `app/docs/CORTES.md:2604-2607`, `:3317`, `CLAUDE.md:150-153`.
- O2 — Passo 2. Envelope e alternância autorizados. Aplicar o limiar de ≥ 0,3 s na mediana com a cura aplicada. Na gaveta, cumprir distribuição 4/3/3, três filtros, três voltas, excluir respostas vazias e conferir mediana e 90% abaixo de 1 s, com a pergunta do miolo se errar o alvo. `bin/sonda_leitura.sh:225-238`, `app/docs/CORTES.md:2606`, `x_1_aval.txt:6`.
- O3 — Passo 3. Condição, dependência, teto 50/150 e uma volta corretos. Preservar os dois juízes, a busca por CPF e a ordem dos atos em lote. `x_1_aval.txt:7`, `:13`, `app/ponto/services/gestao_he.py:302-303`.
- O4 — Passo 4. Pode abrir sem esperar a medida. Teto 70/180, uma volta, validade de 60 s, três buscas no máximo, todas as invalidações e provas de navegador. Aplicar os selos de front pertinentes. `x_1_aval.txt:8`, `:10`, `:13`, `.claude/skills/front-ui/SKILL.md:15`.
- O5 — Passo 5. Condição e teto 80/200 corretos. Preservar respostas no recorte inteiro, contagens, paginação e retorno à leitura viva. `x_1_aval.txt:9`, `:13`, `app/chamados/services/resolver_lavrado.py:123-130`.
- O6 — Passo 6. Igualdade integral, na mesma fotografia, com ordem, minutos, filtros, pílulas e páginas, zero diferença. `x_1_aval.txt:10`, `app/docs/CORTES.md:2903`.
- O7 — Passo 7. Ordem autorizada. Mantém-se a regra de comboio de até 30 minutos, ressalvada a vez expressa do item (1). `.claude/skills/raias-e-pouso/SKILL.md:41-45`.
- O8 — Passo 8. Registro correto. Retirar o item (8) somente quando abrir o item (3). Aviso final com mediana e pior tempo das quatro ações. `app/docs/BACKLOG.md:3070`, `app/docs/LEIS.md:134`, `:140`, `x_1_aval.txt:15`.
- O9 — ENTRADA-DE-OBRA. Cabem nas duas obras existentes, com tetos escritos. Cumprir dossiê, perguntas aplicáveis, recibo da reconferência e rito comum de prova. `app/docs/BACKLOG.md:3069-3073`, `CLAUDE.md:239-241`, `:255-289`, `.claude/skills/fila-e-dossie/SKILL.md:32-34`.

**NAO VERIFICADO**

- Hashes, junção, patch-id, dez defeitos plantados, resultados dos testes, estado dos comboios e medidas de produção. [nao verificado] [nao verificado]
- Registro local do novo aval e recibo da reconferência. [nao verificado]

## 29/12 14:31 · sessao 58914ea32103 · CENTRAL-DE-ACAO-LISTA-F4 · censo · origem=Code

RESUMO: verde | perguntas de lei 0 | proximo: conferir a medida do item (2) | onde: app/ponto/services/gestao_he.py:432

A leitura curta cabe no aval e pode conservar uma única conta de HE. O caminho escolhido é a adesão explícita da lista da Resolver à leitura curta, preservando inclusive os selos da leitura individual. (app/ponto/services/gestao_he.py:397-435; app/ponto/tests/test_selo_gestao_he_leitura_individual.py:95-136,191-205)

A mediana específica de `itens_sem_decisao` pedida pelo item (2) ainda não consta do dado fornecido. A autorização para iniciar a construção depende desse número. [nao verificado]

## 1. Censo dos chamadores

| Chamador de produção | O que passa | O que consome |
|---|---|---|
| `resolver.casos_de_he` | Pessoa opcional, sem busca, `so_acima=True` | Cada ocorrência de `colab:data:minutos`, convertida em caso, com empresa e competência do recorte. app/chamados/services/resolver.py:73-91 |
| `views.recusar_he_em_lote` | Busca, pessoa opcional, `so_acima=False` | Itens na ordem recebida, para montar as tuplas entregues à porta. app/ponto/views.py:580-635 |
| `views._pedido_de_periodo` | Busca, pessoa obrigatória, `so_acima=True` | Dias e minutos na ordem recebida, para prévia e confirmação. app/ponto/views.py:655-679,709-730,751-765 |
| `gestao_he.itens_sem_decisao` | Retrato eventualmente recortado por pessoa, busca | De `enriquecer`, lê somente `colabs`, seus dias, estado e marca `acima`. app/ponto/services/gestao_he.py:427-435 |
| `resolver_he.calendarios` | Retrato de uma pessoa, `dono='admin'` | Primeira linha, semanas, dias, pontas, estados e minutos. app/chamados/services/resolver_he.py:25-36,44-87 |
| `views.gestao_he_pdf` | Busca, praça, posto, estado e dono | Linhas ordenadas, cadastro, minutos, lavratura e totais. app/ponto/views.py:817-823,849-891 |
| `views.gestao_he` | Busca, praça, posto, estado, dono e pessoa | Catálogos, linhas, totais, calendário e expansão. app/ponto/views.py:957-988 |

### Quem chama `casos_de_he`

- `resolver_lavrado._he_atual`: recompõe a HE viva da lista, substituindo as linhas anteriores de HE. Chama sem pessoa. (app/chamados/services/resolver_lavrado.py:48-56,125-130)
- `resolver.montar_casos`: chama sem pessoa na leitura geral, inclusive na fonte utilizada pela reconstrução da tabela. (app/chamados/services/resolver.py:151-177; app/chamados/services/lista_resolver_lavrada.py:138-146)
- `resolver.da_pessoa`: chama com a pessoa aberta e pode chamar sem pessoa para conferir opções de localização. Depois organiza os casos da gaveta. (app/chamados/services/resolver.py:301-334)

A ordem da saída da HE também chega aos leitores que reordenam posteriormente. A tabela da Resolver possui sua própria ordem de antiguidade e nome do cadastro. (app/chamados/services/resolver.py:198-214; app/chamados/views_resolver.py:314-343)

### Chamadores nos testes [nao verificado]

- `itens_sem_decisao`: app/ponto/tests/test_selo_gestao_he_leitura_individual.py:89-91; app/ponto/tests/test_o214_item4_dia_do_admin.py:209-217; app/ponto/tests/test_atos_he_exigem_acao_na_entrada.py:33-44; app/core/tests/test_volta_ao_contexto.py:137; app/chamados/tests/test_lista_resolver_lavrada.py:74; app/chamados/tests/test_resolver_lavrado.py:379.
- `casos_de_he`: app/chamados/tests/test_resolver_decide.py:468; app/chamados/tests/test_resolver_lavrado.py:814.
- `enriquecer`: app/ponto/tests/test_selo_gestao_he_leitura_individual.py:146,158,194,238,282; app/ponto/tests/test_feriado_um_juiz_porta.py:828,863,887,920; app/ponto/tests/test_o214_item4_dia_do_admin.py:158-159; app/ponto/tests/test_o214_ponta_pequena.py:416-420.

## 2. O que cada parte de `enriquecer` alimenta

| Parte | Finalidade | Necessária à leitura curta |
|---|---|---|
| `_cadastro` | CPF, posto, praça e opções de filtro | Somente quando há busca ou apresentação. app/ponto/services/gestao_he.py:61-66,285-315,341-353 |
| `_decisoes` | Minutos e quantidades autorizados e recusados | Não. app/ponto/services/gestao_he.py:110-129,335-339 |
| `estado_por_dia` | Mapa das decisões vigentes | Sim. app/ponto/services/gestao_he.py:69-107,272,302 |
| `acima_do_limite` | Dia pertencente ao universo do administrador | Sim. app/ponto/services/gestao_he.py:302-304; app/ponto/portas/he.py:306-322 |
| `soma_do_periodo` e `he_lavrada_do_colab` | HE lavrada, cobertura e rótulos | Não. app/ponto/services/gestao_he.py:273-279,321-322 |
| `_tira` | Pontas, alturas e eixo de dias | Não. app/ponto/services/gestao_he.py:132-177 |
| `_calendario` | Grade semanal | Não. app/ponto/services/gestao_he.py:180-202 |
| `_padrao_em_palavras` | Frase sobre frequência e intensidade | Não. app/ponto/services/gestao_he.py:205-231 |
| Contadores e filtros de apresentação | Totais, opções e recorte da Gestão de HE | Não. app/ponto/services/gestao_he.py:305-310,341-394 |
| Maior espiga e ordenação | Ordem das pessoas antes de extrair os itens | **Sim.** app/ponto/services/gestao_he.py:326,379,433-435 |

**A maior espiga considera todos os dias da linha, inclusive os já decididos.** O recorte dos itens pendentes ocorre depois da ordenação. Calcular a espiga somente sobre os dias que serão devolvidos mudaria a ordem. (app/ponto/services/gestao_he.py:302-326,379,433-435)

O nome usado nessa ordenação vem do **retrato**. `linha = dict(c)` conserva `nome`, e o cadastro acrescenta CPF, praça e posto. O lavrador registra `colaborador.nome` na fotografia. (app/ponto/services/he_pendente_lavrado.py:98-117; app/ponto/services/gestao_he.py:294,311-315,379)

Devem permanecer a estabilidade nos empates de maior espiga e nome, a sequência original dos dias e todas as ocorrências repetidas. A extração atual percorre listas, inclusive quando falta cadastro. (app/ponto/services/gestao_he.py:285-304,379,433-435; app/ponto/tests/test_selo_gestao_he_leitura_individual.py:166-189)

## 3. Desenho mínimo

Extrair três pequenas funções compartilhadas em `gestao_he.py`.

| Função proposta | Responsabilidade |
|---|---|
| `_dias_julgados(c, vivo, *, limite)` | A compreensão existente que copia cada dia e acrescenta `estado` e `acima`. |
| `_maior_espiga(dias)` | O cálculo existente de `maior`. |
| `_ordem_espiga(linha)` | A chave existente `(-linha['maior'], linha['nome'])`. |

Essas extrações correspondem às expressões atuais, preservando os dois juízes. (app/ponto/services/gestao_he.py:302-304,326,373,379)

`enriquecer` passa a usar essas funções. `itens_sem_decisao` ganha um parâmetro opcional `leitura_curta=False`. No caminho curto, lê o mesmo retrato, consulta `estado_por_dia`, julga os dias, calcula a espiga e ordena. Ambos os caminhos chegam à compreensão final existente que produz as strings. (Desenho proposto sobre app/ponto/services/gestao_he.py:234-435)

**Escolha técnica: caminho curto somente para a lista.** `casos_de_he` solicita-o quando `colab_id is None`. Busca preenchida conserva o enriquecimento completo.

Isso atende ao item (3) e preserva o contrato de consultas da cura individual do item (1), cujo selo exige explicitamente duas consultas a `DiaPago`, uma a `FechamentoMensal` e a chamada de `enriquecer` com o retrato recortado. (app/ponto/tests/test_selo_gestao_he_leitura_individual.py:95-136,191-205)

Consequências por leitor:

- Lista pronta, lista viva, reconstrução e catálogo geral da Resolver usam o caminho curto. (app/chamados/services/resolver_lavrado.py:48-56; app/chamados/services/resolver.py:162,311; app/chamados/services/lista_resolver_lavrada.py:138-146)
- Gaveta individual conserva o recorte e a leitura atual. (app/chamados/services/resolver.py:309; app/ponto/services/gestao_he.py:427-432)
- Gestão de HE, PDF, calendário da gaveta, ciência e autorização por período conservam seus contratos. (app/ponto/views.py:600-603,671-679,817-823,966-988; app/chamados/services/resolver_he.py:25-36)

## 4. Consultas e tempo

Contagem deduzida do código, para um retrato preenchido, com cadastros encontrados.

| Consultas dentro de `itens_sem_decisao` | Hoje | Leitura curta |
|---|---:|---:|
| Retrato | 1 | 1 |
| Cadastro com posto e praça | 1 | 0 |
| Agregação das decisões | 1 | 0 |
| Decisões vigentes | 1 | 1 |
| Soma `DiaPago` | 1 | 0 |
| Cobertura `DiaPago` | 1 por empresa | 0 |
| `FechamentoMensal` | 1 por empresa | 0 |
| Cadastro do corte da empresa | 1 por janela percorrida com PK de empresa | 0 |

Fontes da contagem: app/ponto/services/he_pendente_lavrado.py:261-266,313-319; app/ponto/services/gestao_he.py:61-129,268-279; app/ponto/services/dia_pago.py:786-805,869-897; app/ponto/janelas.py:50-74.

No caso habitual de uma empresa e uma janela, são **8 → 2 consultas**, seis eliminadas. Retrato vazio dispensa a consulta de decisões. A execução SQL efetiva ainda deve ser conferida pelo selo. (app/ponto/services/gestao_he.py:258-279; app/ponto/tests/test_selo_gestao_he_leitura_individual.py:116-122; [nao verificado])

Continuam crescendo com a quantidade de pessoas e dias o JSON lido, os IDs das decisões vigentes, o julgamento dos dias, a ordenação e a montagem dos casos. Sai o trabalho de construir calendário para todas as pessoas e de agregar suas lavraturas. (app/ponto/services/gestao_he.py:92-95,167-177,267-279,302-339,379-435)

Fora dessa função, permanecem as leituras de empresas e colaboradores feitas por `casos_de_he` e a conta da pendência da Central. (app/chamados/services/resolver.py:79-91; app/ponto/services/gestao_he.py:460-528)

Ganho efetivo em segundos e cumprimento do gatilho de 0,3 s em produção. [nao verificado]

## 5. Testes existentes [nao verificado]

### Selo da leitura individual

Todos permanecem intactos.

- R1 cobra a quantidade exata de consultas e os IDs do recorte individual.
- R2 cobra a avaliação preguiçosa dos nomes reserva.
- R3 cobra universo literal, ordem, repetições, busca e os dois gestos.
- R4 cobra metadados, imutabilidade da foto e campos completos de `enriquecer`.

(app/ponto/tests/test_selo_gestao_he_leitura_individual.py:95-205,237-290)

### Oito testes de porta do GAVETA-E-RESCISAO [nao verificado]

Todos passam sem alteração, conforme app/docs/CORTES.md:2601.

| Arquivo | Contrato |
|---|---|
| app/ponto/tests/test_o214_item2_autorizar_periodo.py:579-642 | Prévia, cinco itens, confirmação e adulteração recusada |
| app/ponto/tests/test_o214_item4_dia_do_admin.py:164-217 | Dono, contadores e universo de ambos os gestos |
| app/ponto/tests/test_o214_ponta_pequena.py:393-421 | Ponta pequena recusada e retirada das pendências |
| app/ponto/tests/test_atos_he_exigem_acao_na_entrada.py:26-104 | Permissão antes da leitura e do ato |
| app/ponto/tests/test_tela_gestao_he_filtros.py:146-209 | Catálogos, filtros, estado e lavratura |
| app/ponto/tests/test_tela_gestao_he_calendario.py:602-641 | Estados e calendário |
| app/ponto/tests/test_feriado_um_juiz_porta.py:828-924 | Pontas, minutos, decisão vigente e revogada |
| app/core/tests/test_volta_ao_contexto.py:125-150 | Preservação dos itens e retorno ao contexto |

### Resolver e desempenho

- Custo constante com 3 e 12 pessoas de HE, gaveta constante com 1 e 9 casos e teto de 75 consultas. app/chamados/tests/test_resolver.py:615-655.
- Ordem de abertura e calendário de HE. app/chamados/tests/test_resolver.py:441-483.
- Uma chamada de cada leitor na gaveta, custo constante e teto de 75. app/chamados/tests/test_resolver_decide.py:456-476.
- Reconstrução individual conserva HE, leitura da tela ocorre uma vez, decisões desaparecem e consultas permanecem constantes. app/chamados/tests/test_resolver_lavrado.py:800-858.
- Retrato ausente, retrato novo, permissões e fotografia concorrente. app/chamados/tests/test_resolver_lavrado.py:302-370.
- Ordem, pílulas e página seguinte. app/chamados/tests/test_resolver_lavrado.py:698-744.
- Todos os tetos existentes de `test_selo_performance.py` permanecem. O arquivo não estabelece um teto específico para `itens_sem_decisao`. app/core/tests/test_selo_performance.py:104,364-447,497-575.

Execução desses testes nesta cópia. [nao verificado] [nao verificado]

## 6. Perguntas de lei

**Zero.**

| Candidata lida | Resolução |
|---|---|
| L-097 | Determina o significado da pendência e da decisão. O mecanismo de leitura fica a cargo da implementação. app/docs/LEIS.md:117 |
| L-081 e contrato O214 | Determinam os universos dos atos e a necessidade da prévia. Não determinam quais campos de apresentação devem ser construídos para obter os itens. app/docs/LEIS.md:110; app/docs/DOSSIES.md:233-251 |
| Juiz da decisão vigente | Já determina a exclusão das decisões revogadas. app/docs/CORTES.md:839; app/ponto/models.py:1306-1325 |
| GAVETA-E-RESCISAO | Protege a leitura individual e os oito testes. O novo caminho explícito permite conservar integralmente essa cura. app/docs/CORTES.md:2597-2607 |
| CENTRAL-DE-ACAO-LISTA-5000 e QUATRO-RESPOSTAS | Restringiam a alteração de `ponto/`. A emenda específica consta do aval fornecido. app/docs/CORTES.md:2207-2230,2245 |
| RESOLVER-NUMA-PISCADA | Protege autoridades e leitura viva. app/docs/CORTES.md:2541-2554 |
| RESOLVER-LE-A-TABELA-JA | Protege a recomposição, a gaveta e a igualdade da lista. app/docs/CORTES.md:2889-2910 |
| RESOLVER-RELE-SO-A-PESSOA | Protege a reconstrução que grava HE e registrava esta leitura para fatia seguinte. app/docs/CORTES.md:3392-3408 |
| LEI-AKITA e autonomia técnica | A extração compartilhada realiza fonte única. A escolha do parâmetro e do caminho é decisão técnica. CLAUDE.md:11-46,185-213; .claude/skills/paradas-e-avais/SKILL.md:40-46 |

O aval RESOLVER-PISCA-2912-1345 foi fornecido no anexo x_1. Seu registro na cópia de `CORTES.md` não foi localizado. [nao verificado]

---

# PEDIDO DO CONSTRUTOR

**PAPEL:** construir.

**OBRA:** CENTRAL-DE-ACAO-LISTA-F4, aval RESOLVER-PISCA-2912-1345, item (3), a hora extra da lista.

**APETITE:** uma fatia, 50 linhas de produto, 150 de teste, uma volta depois da primeira leitura do verificador. Mão única. (CLAUDE.md:161-179; teto conforme x_1 fornecido.) [nao verificado]

**CONDIÇÃO DE ABERTURA:** construir exclusivamente se a medida do item (2), em produção, com a cura do item (1) aplicada, demonstrar mediana de pelo menos 0,3 s dentro de `itens_sem_decisao`. A medida ainda está pendente de comprovação. [nao verificado] [nao verificado]

**BASE:** @H@, por cima do item (1). Referência deste censo `dce06dabbea8b974330fd590a8460e49c8037922`.

**COPIA:** @W@, com HEAD igual à BASE, a conferir pelo despachante. [nao verificado]

**CASO-DE-ORIGEM:** em 29/12/2026, comp 01/2027, a lista da Resolver pede os casos de HE sem decisão. Devolve os mesmos colaboradores, dias, minutos, ocorrências e ordem, lendo somente o necessário à formação dos casos. A decisão gravada ou revogada aparece no clique seguinte. (app/chamados/services/resolver.py:73-91; app/chamados/services/resolver_lavrado.py:48-56)

**ARQUIVOS:**

- `app/ponto/services/gestao_he.py`
- `app/chamados/services/resolver.py`
- `app/chamados/tests/test_resolver_he_leitura_lista.py` (novo)

## Decisões

**A-1.** Extrair `_dias_julgados(c, vivo, *, limite)` da compreensão atual de `enriquecer`, conservando literalmente o uso de `estado_do_dia` e `acima_do_limite`. Os minutos continuam vindos de cada dia do retrato. (app/ponto/services/gestao_he.py:302-304)

**A-2.** Extrair `_maior_espiga(dias)` e `_ordem_espiga(linha)` das expressões existentes. `enriquecer` usa a primeira também ao recompor a linha filtrada. Ordens e empates conservam o comportamento do `sort` estável e o nome do retrato. (app/ponto/services/gestao_he.py:294,326,373,379)

**A-3.** Acrescentar `leitura_curta=False` à assinatura de `itens_sem_decisao`, conservando `limite` e `so_acima` obrigatórios. `casos_de_he` passa `leitura_curta=colab_id is None`. A opção só entra em efeito sem busca normalizada. (app/ponto/services/gestao_he.py:397,427-435; app/chamados/services/resolver.py:84-85)

**A-4.** Depois do recorte individual existente, usar a seguinte estrutura no leitor de itens:

- Normalizar a busca como hoje.
- Quando `leitura_curta and not _busca`, obter as linhas do retrato e devolver `[]` se vazias.
- Consultar `estado_por_dia` uma vez, com os IDs das linhas, `data_ini` e `data_ref` da própria foto.
- Formar as linhas com `_dias_julgados`, calcular `maior` sobre todos os dias e ordenar por `_ordem_espiga`.
- No outro caminho, obter as linhas do `enriquecer` completo.
- Manter uma única compreensão final de `colab:data:minutos`, com a seleção existente por estado e `so_acima`.

(app/ponto/services/gestao_he.py:258-272,302-304,326,379,427-435)

**A-5.** Conservar a normalização textual de `colab`, o recorte raso do retrato, as datas e metadados, os dias exclusivos de cada pessoa, as linhas sem cadastro e todas as repetições. A leitura curta copia os dados necessários sem modificar o retrato. (app/ponto/services/gestao_he.py:427-435; app/ponto/tests/test_selo_gestao_he_leitura_individual.py:166-205)

**A-6.** Conservar a busca da ciência em lote, inclusive CPF parcial ou pontuado, a composição com pessoa e a diferença entre os dois gestos. Ciência mantém `so_acima=False`. Período e Resolver mantêm `so_acima=True`. (app/ponto/services/gestao_he.py:341-353,415-424; app/ponto/views.py:600-603,671-679)

**A-7.** Consultar a decisão vigente em toda leitura curta. Preservar a porta `vigentes()` e a interpretação de ausência de decisão por `estado_do_dia`. Nenhum cache de resultado ou novo estado. (app/ponto/models.py:1320-1325; app/ponto/services/gestao_he.py:69-107)

**A-8.** Atualizar a descrição de `itens_sem_decisao` para declarar as funções comuns de julgamento. A Gestao de HE conserva a montagem completa, inclusive opções de filtros e cobertura de competência. (app/ponto/services/gestao_he.py:234-394,397-405)

Tamanho previsto do desenho dentro dos tetos. Contagem efetiva será apresentada pelo construtor. [nao verificado]

## Leitores

- `resolver.casos_de_he`: lista de strings, posteriormente convertidas em casos com empresa, competência, pessoa, dia e minutos. app/chamados/services/resolver.py:73-91.
- `_he_atual`, `montar_casos` e `da_pessoa`: lista pronta, leitura viva, reconstrução, gaveta e catálogo geral. app/chamados/services/resolver_lavrado.py:48-56; app/chamados/services/resolver.py:151-177,301-334; app/chamados/services/lista_resolver_lavrada.py:138-146.
- `recusar_he_em_lote`: busca e pessoa opcionais, ambos os donos, ordem e ocorrências. app/ponto/views.py:580-635.
- `_pedido_de_periodo`: busca, pessoa obrigatória, dias acima do limite; prévia e confirmação. app/ponto/views.py:655-679,709-730,751-765.
- `resolver_he.calendarios`: semanas, dias, pontas, decisões e formulários da gaveta. app/chamados/services/resolver_he.py:25-87.
- `gestao_he_pdf` e `gestao_he`: linhas completas, filtros e totais. app/ponto/views.py:817-891,966-988.
- Templates da Gestão e da prévia: contadores, calendário e itens dos atos. app/templates/ponto/gestao_he.html:57-130,224-311; app/templates/ponto/gestao_he_periodo_previa.html:79-94.

## Escritores

- Retrato: formação da linha com nome, dias e minutos, gravação integral e relavra individual. app/ponto/services/he_pendente_lavrado.py:98-117,238-258,287-310.
- Decisão humana: `_gravar` e `decidir_he`. app/ponto/portas/he.py:46-109,187-260.
- Ciência e autorização em lote: portas existentes. app/ponto/portas/he.py:263-294,563-642.
- Recusa automática e revogação: portas existentes, incluindo `_marcar_revogada`. app/ponto/portas/he.py:326-422,424-559.
- Prévia e confirmação de período: ensaio e gravação pelas autoridades existentes. app/ponto/services/autorizacao_he_periodo.py:249-277,306-357.
- Limite cadastrado na empresa. app/colaboradores/models.py:80-91; app/colaboradores/admin.py:9-23.

A fatia atua exclusivamente na leitura dos itens e seu chamador da Resolver. (app/ponto/services/gestao_he.py:397-435; app/chamados/services/resolver.py:73-91)

## REDs e contraprovas

Usar retrato efetivamente gravado, consultas reais e expectativas literais. A infraestrutura de teste de `Cena` já permite gravar retratos e abrir a lista. (app/chamados/tests/test_resolver.py:35-105)

**A-R1 — `test_lis

[truncado em 20000 de 28596 caracteres]

## 29/12 14:31 · sessao dd4332c11bc2 · CENTRAL-DE-ACAO-LISTA · censo · origem=Code

RESUMO: achado | perguntas de lei 1 | proximo: construir item (4), com a ressalva da gravacao externa | onde: app/templates/chamados/partials/_js_resolver.html:569

O encaixe principal está em `abrirPessoa`, com invalidação em `concluir`, na troca da fotografia da lista e no fechamento da gaveta. A abertura antecipada pode aproveitar a mesma leitura e o mesmo caminho de instalação do HTML. (app/templates/chamados/partials/_js_resolver.html:124-190,311-335,569-592; app/templates/core/_drawer_generico.html:13-53,87-93)

A cópia não contém metadados Git para confirmação independente do hash. O desempenho e a execução dos testes estão [nao verificado]. A primeira localização do JavaScript excedeu a janela de leitura solicitada. [nao verificado]

## 1. Caminho de hoje

| Etapa | Caminho |
|---|---|
| Endereço | O servidor monta `busca`, assina `contados` e entrega o endereço de cada pessoa com filtro, marca e primeiro caso. (app/chamados/views_resolver.py:178-185,365-370; app/templates/chamados/resolver.html:86-87) |
| Clique na lista | O ouvinte delegado encontra `data-abrir-pessoa` e chama `abrirPessoa` com a linha. (app/templates/chamados/partials/_js_resolver.html:703-708) |
| Avanço manual | O botão `data-proxima-pessoa` chama `avancar`, que procura a próxima identidade ainda existente na lista. (app/templates/chamados/partials/_js_resolver.html:291-304,337-353,709-712) |
| Endereço direto com pessoa | A página aceita `pessoa`, monta `pessoa_admin_url` e abre diretamente pelo componente comum no `DOMContentLoaded`. (app/chamados/views_resolver.py:316,384-386; app/templates/chamados/resolver.html:115-120) |
| Abertura | `abrirPessoa` guarda a marca da linha e a fotografia corrente, passando título, URL, largura 1260 e callback a `abrirDrawer`. (app/templates/chamados/partials/_js_resolver.html:311-335) |
| Recepção | `abrirDrawer` faz GET com credenciais da origem, confere sucesso e redirecionamento, verifica se a abertura continua vigente e instala o HTML. (app/templates/core/_drawer_generico.html:13-36) |
| Reconciliação | O callback confere a identidade da pessoa e a marca original, aplica a diferença dos contadores e atualiza a linha. Se a pessoa já acabou, avança. (app/templates/chamados/partials/_js_resolver.html:317-330,398-464) |
| Gravação | `enviar` chama `gravar`, trava a seção e entrega a resposta a `concluir`. A troca de plantão entrega seu XHR ao mesmo `concluir`. (app/templates/chamados/partials/_js_resolver.html:524-552,612-649,800-812) |
| Releitura | `concluir` chama `reler`, que busca a pessoa com a marca corrente da linha e aplica a diferença enviada pelo servidor. (app/templates/chamados/partials/_js_resolver.html:569-592,466-495) |
| Último caso | `reler` captura os seguintes antes de retirar a linha. Com zero casos e resultado certo, chama `avancar`. Resultado incerto conserva a conferência da pessoa. (app/templates/chamados/partials/_js_resolver.html:467-491) |
| Última pessoa | `avancar` monta o fim da página e `preencherFim` oferece início ou próxima página conforme a fotografia corrente. (app/templates/chamados/partials/_js_resolver.html:355-396) |
| Fechamento | Botão, backdrop, Escape ou navegação explícita chamam `fecharDrawer`. Ele aposenta a abertura pendente e emite `drawer:fechou`. (app/templates/core/_drawer_generico.html:3-7,87-101; app/templates/chamados/partials/_js_resolver.html:179-183) |

## 2. O que a guardada precisa passar

A instalação de HTML antecipado deve entrar pelo componente comum, aceitando o HTML já recebido como argumento opcional. A sequência existente constitui o contrato. (app/templates/core/_drawer_generico.html:13-53)

1. Aposentar a abertura anterior, atualizar título, backdrop e largura.
2. Instalar o HTML no corpo da gaveta.
3. Executar `htmx.process(corpo)`.
4. Executar o callback de `abrirPessoa`, inclusive reconciliação de contadores e eventual avanço.
5. Disparar `contexto-volta:conteudo`, respeitando a vigência da abertura entre as etapas. (app/templates/core/_drawer_generico.html:13-46)

O preparo posterior inclui:

- **Contexto e posição:** restauração da posição também por `contexto-volta:conteudo`. (app/templates/core/_posicao_volta.html:145-167)
- **Espelho:** o `hx-trigger="load"` inicia a leitura do calendário. Os ouvintes registram o XHR e `prepararEspelho` instala os gestos dos formulários e revela os controles disponíveis. (app/templates/chamados/partials/_resolver_pessoa.html:170-174; app/templates/chamados/partials/_js_resolver.html:662-675,765-777,826-837)
- **Rótulos, reenvios e mapa:** o evento existente executa `mostrarEstadoLista`, `rotularProxima`, `marcarReenvios` e o desenho GPS. (app/templates/chamados/partials/_js_resolver.html:685-692)
- **Foco:** a abertura comum não chama `focus()`. A abertura de formulário coloca foco no campo, e o popover possui seu próprio manejo de foco. (app/templates/core/_drawer_generico.html:13-53; app/templates/chamados/partials/_js_resolver.html:736-744; app/static/js/popover-acao.js:141,159)
- **Título e tamanho:** permanecem sob o componente comum, inclusive a fórmula de largura e o limite visual existente. (app/templates/core/_drawer_generico.html:18-22)

### Formulários e identidade

A senha CSRF e os dados de conferência do ato vêm dentro dos formulários emitidos pelo servidor. O HTML guardado precisa conservar esses campos, e o POST continua com `FormData`, credenciais da origem e as guardas atuais. (app/templates/chamados/partials/_resolver_pessoa.html:143-160; app/templates/chamados/partials/_js_resolver.html:524-529)

Existem identificadores reutilizados entre gavetas, como `ato-0`, `troca-de-plantao` e `troca-conferencia`. O armazenamento antecipado deve ser uma string de HTML, fora do DOM. Isso preserva a resolução por `document.getElementById` e impede o disparo antecipado do calendário. (app/templates/chamados/partials/_resolver_pessoa.html:143,161,173; app/templates/ponto/partials/_troca_de_plantao.html:4,18,43; app/templates/chamados/partials/_js_resolver.html:740)

### Efeitos da leitura no servidor

- `pessoa` é GET autenticado, sem cache, com a trava de acesso da Resolver. Monta os casos vivos, calendário, atos, permissões, marcas e diferença de contadores. Não encontrei gravação de visto ou contador de abertura nessa view. (app/chamados/views_resolver.py:389-462)
- A montagem individual consulta casos, respostas, HE e folha entregue. O dia usa a grade e as batidas existentes. (app/chamados/services/resolver.py:301-335,369-391)
- A proposta de escala é lida por pessoa e sua aplicação volta a ser conferida pela porta. (app/chamados/services/proposta_no_fio.py:59-93; app/escala/services/propositor.py:382-403)
- O middleware de acesso acrescenta contexto à resposta para o access log. Uma busca antecipada aumenta o número de GETs observáveis na infraestrutura. (app/core/middleware.py:113-153)
- A configuração de cache proíbe armazenamento normal de HTML dinâmico. A retenção de uma resposta em memória durante a própria tela é a autorização específica do x_1, item (4). (app/core/middleware.py:230-241; autorização no anexo, [nao verificado] quanto ao registro na cópia)

**Conclusão:** há caminho para antecipar a leitura sem introduzir escrita de negócio. Efeitos transitivos de toda a cadeia de serviços e ausência de escrita comprovada por captura SQL permanecem [nao verificado]. A prova deve conferir que a antecipação não altera os registros do caso.

## 3. Invalidação

| Caso exigido | Ponto de passagem atual | Decisão para a construção |
|---|---|---|
| Troca de filtro, lado, motivo, paginação, histórico | `atualizarListaCompleta`, acionada por formulário, links e `popstate`. (app/templates/chamados/partials/_js_resolver.html:124-137,229-254,746-755) | Descartar imediatamente na navegação explícita. |
| Fechar gaveta | Evento `drawer:fechou`. (app/templates/core/_drawer_generico.html:87-93) | Descartar resposta, pedido pendente e temporizador. |
| Lista recebida novamente do servidor | Reconciliação seguida de `fotografia++`. (app/templates/chamados/partials/_js_resolver.html:173-178) | Invalidar nesse ponto, inclusive atualização automática. Recalcular a próxima pessoa da fotografia instalada. |
| Linha decidida retirada | `atualizarLista` executa `linha.remove()` e `listaMudou()`. (app/templates/chamados/partials/_js_resolver.html:435-441) | Preservar a guardada válida. A retirada local é justamente a condição de avanço desejada. |
| Gravação da pessoa guardada | `travar` identifica a pessoa em `gravando`, e `concluir` recebe a seção original, mesmo desligada do DOM. (app/templates/chamados/partials/_js_resolver.html:559-592) | Invalidar por identidade, inclusive resposta de gravação incerta. Considerar pedido ainda em voo. |
| Ato coletivo | `concluir(..., coletivo, ...)`. (app/templates/chamados/partials/_js_resolver.html:569-585) | Invalidar qualquer guardada antes da atualização automática e da releitura. |
| Marca `contados` alterada | A marca é instalada na linha por `atualizarLista`. (app/templates/chamados/partials/_js_resolver.html:435) | Comparar a string capturada no começo da busca com a string da linha no consumo. |
| Resposta tardia | O componente comum já possui geração de abertura. (app/templates/core/_drawer_generico.html:12-17,26-46) | A antecipação precisa também de identidade própria para rejeitar uma resposta descartada. |
| Duas buscas | A lista utiliza `geracaoBusca` para aposentar respostas concorrentes. (app/templates/chamados/partials/_js_resolver.html:128-130,147-169) | Uma única guardada vigente, com identidade capturada antes do GET. A resposta anterior não pode ocupar o lugar da nova. |

### Censo dos atos coletivos

| Ato | Alcance e passagem |
|---|---|
| Aceitar folga | Coletivo explícito em `enviar`. A porta grava o template e percorre os colaboradores vinculados e chamados afetados. (app/templates/chamados/partials/_js_resolver.html:623-640; app/chamados/services/limbo_folgas.py:80-145) |
| Confirmar troca de plantão | Sempre passa `coletivo=true` a `concluir`. A porta recebe titular e contraparte. (app/templates/chamados/partials/_js_resolver.html:778-783,800-812; app/ponto/views_troca_de_plantao.py:92-110) |
| Desfazer troca de plantão | Mesmo caminho HTMX. A porta percorre as pessoas da permuta. (app/templates/chamados/partials/_js_resolver.html:800-812; app/ponto/views_troca_de_plantao.py:114-132) |
| Ciência coletiva de HE | Lote de dias da própria pessoa. `decidir_he` recebe uma única pessoa na URL. (app/chamados/views_resolver.py:520-539) |
| Confirmar cadastro errado | Escreve a régua do vínculo da pessoa. (app/chamados/views.py:475-491; app/escala/regua_defesa.py:648-675) |
| Realocar escala | Realoca o vínculo da pessoa para template existente. (app/escala/regua_defesa.py:324-335) |
| Aplicar/recusar proposta | Atos com alvo na própria pessoa, montados com assinatura e vínculo. (app/chamados/services/resolver_caso.py:282-295; app/chamados/services/fio.py:889-897) |
| Demais decisões, mensagens, cobrança e espelho | Passam pelo gesto delegado e pelo `concluir`, com identidade da seção de origem. (app/templates/chamados/partials/_js_resolver.html:612-649,662-665) |

A abertura administrativa especial contém também formulário nativo para aplicar escala e links de vinculação. Eles não fazem parte do gesto `data-decidir`. Antecipar somente quando a pessoa aberta possui linha correspondente no recorte. (app/templates/chamados/partials/_resolver_pessoa.html:20-28; app/templates/chamados/partials/_js_resolver.html:287-300,643-649)

### A marca assinada

`_contados` assina pessoa, filtro e mapa dos casos contados. `_diferenca` lê o mapa anterior e calcula sua diferença frente aos casos vivos. (app/chamados/views_resolver.py:184-197; app/chamados/services/resolver.py:337-351)

O token devolvido pelo GET antecipado é uma assinatura emitida novamente, inclusive com a característica temporal indicada no pedido. Compará-lo com o token original da linha seria incorreto. A comparação válida é:

**Marca da linha no início do GET = marca da mesma linha no consumo.**

O HTML guardado conserva a diferença calculada em relação à marca que foi enviada na URL. (app/templates/chamados/resolver.html:86-87; app/chamados/views_resolver.py:454-455)

## 4. Tempo e limite

Decisões técnicas propostas para implementar o x_1, item (4):

- Contar os 60 segundos desde o início do GET, incluindo o tempo da resposta.
- Contar no máximo três GETs antecipados durante a permanência na mesma pessoa, incluindo o primeiro.
- Mudar de caso ou reler a mesma pessoa conserva o orçamento.
- Ao vencer, procurar novamente a próxima identidade, enquanto a pessoa atual estiver aberta.
- Em aba escondida, suspender novos GETs. No retorno, conferir a idade real e renovar se houver orçamento.
- Falha de transporte, HTTP, redirecionamento ou parcial inválido perde a guardada silenciosamente. O avanço normal continua disponível.
- Resposta ainda pendente no momento do avanço é descartada e o caminho normal de abertura prossegue.

Esses mecanismos serão novos. Os pontos de encaixe são `gavetaVisivel`, `abrirPessoa`, `avancar`, `encerrarBusca` e o evento de conteúdo. (app/templates/chamados/partials/_js_resolver.html:218-227,257-259,311-364,685-692)

O teste deve controlar o relógio e a execução do temporizador específico da antecipação. A infraestrutura existente já oferece espera por predicado e retenção de respostas reais. (app/core/tests/test_smoke_resolver_portas.py:51-63,161-178; app/core/tests/test_smoke_resolver_lista.py:20-49)

## 5. Testes existentes [nao verificado]

### Caminhos e contagens

| Teste | Diagnóstico | [nao verificado]
|---|---|
| `test_smoke_resolver.py` | O smoke de abertura conta dois GETs da mesma pessoa e duas listas. Sua cena contém apenas uma pessoa com casos nesse percurso. (app/core/tests/test_smoke_resolver.py:29-46) |
| `SmokeDecisaoResolverTest` | Usa respostas previamente preparadas. GET ausente da fixture é considerado erro. `test_so_responder_mantem_a_pessoa_e_os_numeros` precisa disponibilizar também a resposta da próxima pessoa, caso ela exista na cena. (app/core/tests/test_smoke_resolver.py:108-128,264-279,380-393) |
| `test_smoke_resolver_lista.py` | **Conflito confirmado por leitura:** `test_continuacao_da_gaveta_apos_navegacao` exige ausência absoluta de GET da seguinte quando a gaveta fecha. A antecipação já terá feito esse GET. A prova precisa continuar exigindo ausência de nova abertura após o fechamento. (app/core/tests/test_smoke_resolver_lista.py:322-370) |
| `test_continuacao_com_duas_decisoes_pendentes` | Exercita a pessoa seguinte ainda gravando e a escolha da próxima identidade sobrevivente. Deve permanecer válido. (app/core/tests/test_smoke_resolver_lista.py:372-440) |
| `test_smoke_resolver_espera.py` | Exercita espera visível, erro, histórico e navegação aposentada. (app/core/tests/test_smoke_resolver_espera.py:63,84,101,117-120,192,207,251) |
| `test_smoke_resolver_portas.py` | Possui contagens por pessoa, contagens de POST, releitura, coletivo, fechamento e atraso. As contagens por pessoa precisam ser preservadas quando essa pessoa é a única candidata da cena. (app/core/tests/test_smoke_resolver_portas.py:217-236,452-486,500-595,712-719) |
| `test_abertura_automatica_aposentada_nao_entrega_aviso_na_outra_gaveta` | A retenção hoje pega qualquer GET da seguinte. Deve continuar provando a rejeição de resposta aposentada, agora distinguindo a antecipação da abertura efetiva se necessário. (app/core/tests/test_smoke_resolver_portas.py:1003-1043) |
| `test_smoke_gaveta_carrega_uma_vez.py` | Conta exatamente dois GETs da própria pessoa e dois GETs de calendário por abertura e releitura. A cena tem caso de uma única pessoa. Preservar as contagens e a ordem. (app/core/tests/test_smoke_gaveta_carrega_uma_vez.py:139-201) |
| `test_smoke_drawer_resposta_atrasada.py` | Prova resposta aposentada na Resolver, Central e painel do colaborador. (app/core/tests/test_smoke_drawer_resposta_atrasada.py:145-171) |
| `test_resolver_gaveta.py` | Exercita recorte, retrato inicial, paginação, espelho e casos oferecidos pela porta. (app/chamados/tests/test_resolver_gaveta.py:37-134,149-266) |
| Teste de consultas da gaveta | `test_uma_leitura_e_custo_constante_com_1_e_9_casos` exige uma leitura de chamados, uma de HE e no máximo 75 consultas. É custo de uma resposta individual e permanece íntegro. (app/chamados/tests/test_resolver_decide.py:456-477) |
| Testes de consultas da lista | Medem consultas da view e reconciliação. Permanecem íntegros. (app/chamados/tests/test_resolver_lista.py:395-433; app/chamados/tests/test_resolver_lavrado.py:719-755,826-848) |

O aval novo permite o GET adicional inerente à antecipação. A adaptação de testes deve limitar-se à fixture que precisa fornecê-lo e às expectativas de pedidos alteradas pela nova funcionalidade. As provas de gravação única, calendário, diferença de pilulas e isolamento entre gavetas continuam exigíveis. (app/docs/CORTES.md:2125-2145; app/core/tests/test_smoke_gaveta_carrega_uma_vez.py:156-201; x_1, itens (4) e (6) [nao verificado na cópia])

### Porta de navegador

Usar `Percursos.nas_cascas`, de `test_smoke_resolver_portas.py`, junto da cena `CenaDaDecisao`. O helper usa `NavegadorComPortas`, que atende o Chromium com o `Client` do próprio teste e captura os callbacks de commit. Inclui as duas cascas. (app/core/tests/test_smoke_resolver_portas.py:161-211; app/chamados/tests/test_resolver_decide.py:41; app/core/tests/navegador_com_portas.py:43-83,111-139)

## 6. Perguntas de lei

| Candidata | Resultado da leitura |
|---|---|
| GAVETA-E-RESCISAO-2712-0700 | O item (1) f) proibia antecipação. A emenda explícita do x_1 resolve essa proibição. (app/docs/CORTES.md:2597-2610) |
| RESOLVER-NUMA-PISCADA-2712-0015 | Preserva autoridades, porta viva e regras da lista. O novo item (4) autoriza antecipação sem nova matriz. (app/docs/CORTES.md:2541-2561) |
| MATRIZ-UNICA-DA-RESOLVER-2712-0030 | Seu item (1) d) já previa estudar antecipação. A autorização veio no x_1. (app/docs/CORTES.md:2562-2579) |
| CENTRAL-DE-ACAO-LISTA-5000-2612-0110 e QUATRO-RESPOSTAS-2612-0620 | Restringem o universo, a espera e as leituras autorizadas. O x_1 emenda o necessário. (app/docs/CORTES.md:2207-2246) |
| RESOLVER-LE-A-TABELA-JA-2712-1800 | Aceita atraso de uma volta do relógio para acontecimentos externos à Resolver, referente à **lista**. Preserva leitura viva na gaveta. (app/docs/CORTES.md:2889-2906) |
| RESOLVER-RELE-SO-A-PESSOA-2812-1805 | Estabelece releitura individual e preserva o relógio. O item (5) refere-se à HE da lista. (app/docs/CORTES.md:3392-3409) |
| CENTRAL-DE-ACAO-GAVETA-RESOLVE-2512-2355 | Determina filtro, ordem de avanço, porta de gravação e contadores. (app/docs/CORTES.md:2125-2145) |

**L-1 — Uma pergunta que sobra.** A frase do x_1, “essa pessoa nao tiver gravacao depois do comeco da busca”, exige invalidação imediata também para gravação em outra sessão, outro navegador ou outra tela?

Hoje o navegador observa suas próprias gravações e alterações da fotografia. Não existe nesses caminhos um sinal imediato de toda escrita externa. O aval anterior aceita algum atraso externo na lista, mas não resolve expressamente o prazo de frescor da gaveta antecipada. (app/templates/chamados/partials/_js_resolver.html:124-177,569-592; app/docs/CORTES.md:2893-2894)

O mecanismo local pode seguir. A extensão da garantia para gravações externas exigiria decisão sobre o alcance e possivelmente outro mecanismo de comunicação, cuja existência não foi verificada. [nao verificado]

As escolhas de relógio, temporizador, retenção em memória e argumento opcional do componente comum são decisões técnicas. (.claude/skills/paradas-e-avais/SKILL.md:38-43)

# PEDIDO DO CONSTRUTOR

PAPEL: construir

OBRA: CENTRAL-DE-ACAO-LISTA, aval RESOLVER-PISCA-2912-1345, item (4), a próxima pessoa já carregada.

APETITE: 1 fatia, 70 linhas de produto e 180 linhas de teste, uma volta depois da primeira leitura do verificador. RED antes, defeitos plantados, v

[truncado em 20000 de 35239 caracteres]

## 29/12 14:28 · sessao 4fa417e66773 · CENTRAL-DE-ACAO-LISTA · verificador · origem=Code

RESUMO: vermelho | divergencias 1 | observacoes 9 | proximo: passos 1, 2 e 4, esclarecer limiar antes do 3 | onde: CLAUDE.md:31

**DIVERGENCIA**

- D1 — Passo 2, itens (2) e (3). O aval diz “se a hora extra levar 0,3 s ou mais desse clique”. O plano restringe o limiar a `itens_sem_decisao`, embora `_he_atual` faça trabalho adicional. A LEI-AKITA 9 exige escopo literal. Correção mínima: medir o bloco inteiro de HE da lista, discriminando a conta da Central e o trecho interno. Confirmar qualquer limiar mais restrito. `x_1_aval.txt:6`, `CLAUDE.md:31`, `app/chamados/services/resolver_lavrado.py:48`, `app/chamados/views_resolver.py:322`.

**OBSERVACAO**

- O1 — Passo 1: o diff fornecido atende à letra a). O corte fica em `itens_sem_decisao` e o teste alterado está fora dos oito protegidos. A espera pela competência 12 caiu expressamente. Manter duas voltas, encerramento sem LACO e medida antes do pouso. `app/docs/CORTES.md:2604`, `:2607`, `:3317`, `app/chamados/tests/test_resolver.py:615`.
- O2 — Passo 2: envelope e alternância de árvores permitidos. Cumprir integralmente a letra c): dez pessoas na distribuição 4/3/3, três filtros, três voltas, excluir gavetas vazias, conferir mediana e 90% abaixo de 1 s. Se errar o alvo, devolver também a pergunta do miolo. `bin/sonda_leitura.sh:225-238`, `app/docs/CORTES.md:2606`.
- O3 — Passo 3: escopo, teto e dependência corretos. Preservar os dois juízes, a busca por CPF e a ordenação dos atos em lote. `x_1_aval.txt:7`, `app/ponto/services/gestao_he.py:98`, `:302-303`, `:341-344`, `:379`.
- O4 — Passo 4: autorizado independentemente da medida. O contrato inclui validade de 60 s, limite de três buscas, todas as invalidações e conferência na gravação. Aplicar também os selos de front pertinentes. `x_1_aval.txt:8`, `.claude/skills/front-ui/SKILL.md:15-16`.
- O5 — Passo 5: condição e teto corretos. Preservar contagens, conferência das respostas no recorte inteiro, paginação e retorno à leitura viva. `x_1_aval.txt:9`, `app/chamados/services/resolver_lavrado.py:123-130`.
- O6 — Passo 6: igualdade exigida corretamente. Incluir ordem, minutos, filtros, pílulas e páginas na mesma fotografia, com zero diferença. `x_1_aval.txt:10`, `app/docs/CORTES.md:2604`.
- O7 — Passo 7: ordem autorizada. Entender pousos independentes como ausência de dependência artificial. Continua valendo a regra do comboio de até 30 minutos, ressalvada a vez expressa do item (1). `.claude/skills/raias-e-pouso/SKILL.md:41-45`.
- O8 — Passo 8: registro correto, sem lei nova. O aviso final deve trazer mediana e pior tempo das quatro ações. Documentação acompanha o marco. `x_1_aval.txt:15`, `app/docs/LEIS.md:134`, `:140`.
- O9 — ENTRADA-DE-OBRA: cabem nas duas obras existentes, com tetos escritos. Registrar as perguntas aplicáveis, preparar dossiê e cumprir o rito comum de RED, volta intermediária, mutantes, verificador, inteira, bateria e leitura final. `app/docs/BACKLOG.md:3069-3073`, `CLAUDE.md:150-153`, `:255-289`, `.claude/skills/fila-e-dossie/SKILL.md:32-34`.

**NAO VERIFICADO**

- Hashes, junção, patch-id, dez mutantes, resultados dos testes, estado dos comboios e medidas de produção. [nao verificado] [nao verificado]
- Registro local do novo aval. [nao verificado]

## 29/12 14:27 · sessao f547b8897b0d · ESCOPO-POR-BASE · construtor · origem=Code

RESUMO: verde | proximo: Code certificar R1, R2, R3 e mutantes | onde: app/core/media_protegida.py:96

- **D-1 cumprida.** `_travar_usuario(user.pk)` dentro da transação existente (`app/core/media_protegida.py:93-97`).
- **Importação sem ciclo na leitura estática.** As dependências de `core/credenciais.py:48-71` não retornam ao módulo de mídia (`app/api/credencial.py:28-29`, `app/colaboradores/services/colaborador.py:31-33`).
- **D-2 cumprida.** Batida fixada em 29/12/2026, às 12h UTC (`app/core/tests/test_media_protegida.py:66`).

**Teto conferido por `git diff --numstat`**

| Categoria | Total | Teto |
|---|---:|---:|
| Produto | 152 | 180 |
| Teste | 219 | 220 | [nao verificado]

**Mutantes para certificação**

- R1 — Restaurar a consulta própria com `select_for_update()` e seu import. Deve derrubar a catraca (`app/chamados/tests/test_e1_v7_catracas.py:387-390`).
- R2 — Restaurar `timezone.now()` e o import Django. Deve derrubar o selo (`app/core/tests/test_selo_teste_sem_relogio.py:67-71`).

R3 preservado no código, inclusive a assertiva de trilha única (`app/core/tests/test_media_protegida.py:191-203`).

`git diff --check` passou. Somente os dois arquivos autorizados foram alterados. R1, R2, R3 e mutantes aguardam execução pelo Code [nao verificado]. [nao verificado]

LEI-AKITA: origem=app/core/media_protegida.py::_anotar_orfao, testemunha=app/core/credenciais.py::_travar_usuario, RED=R1 e R2, quem-mais-le=1, juizes novos=0, padrao=Single Source of Truth

## 29/12 14:27 · sessao 4443b5d49ea5 · ESCOPO-POR-BASE · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 5 | proximo: aguardar a vez da construção | onde: app/docs/CORTES.md:3710

**DIVERGENCIA**

Nenhuma identificada nas regras vivas aplicáveis e nos limites do aval fornecido. (CLAUDE.md:31-33,213-215)

**CONFERÊNCIA ITEM A ITEM**

1. Segue. Respeitada também a prontidão da tela que grava e da conta de campo. (app/docs/BACKLOG.md:2957)
2. Segue. A construção pela sessão está expressamente autorizada pelo x_1, com as emendas necessárias. (CLAUDE.md:325-337, app/docs/LEIS.md:149)
3. Segue. Os tetos de 60 linhas de produto, 180 de teste e uma volta correspondem ao aval, incluindo a D-7. (CLAUDE.md:31-34) [nao verificado]
4. Segue. A D-7 corrigida contempla compilação, RED, defeitos plantados, volta intermediária e inteira. (CLAUDE.md:22,151-154, .claude/skills/raias-e-pouso/SKILL.md:24)
5. Segue. A substituição excepcional do verificador está expressamente autorizada pelo x_1. (app/docs/CORTES.md:1756-1759)
6. Segue. Inteira verde e leitura final independente obrigatórias. (.claude/skills/cura-e-selos/SKILL.md:50-57)
7. Segue. Virada autorizada, prova refeita e medida das perdas antes do pouso. (app/docs/CORTES.md:3710)
8. Segue. A dispensa termina nesta fatia, conforme x_1(4). (CLAUDE.md:325-337)

**OBSERVACAO**

- Item 2. Os cinco acertos da D-7 cabem no teste autorizado. As contas de teste e o caminho do anexo justificam a previsão, preservadas as conferências existentes. (app/ponto/tests/test_servir_documento.py:14, app/holerite/tests/test_selo_matriz_dp.py:219, app/holerite/tests/test_contract_lapide_nao_vaza.py:100, app/holerite/tests/test_selo_ver_visualizador.py:48, app/chamados/tests/test_chamado_interno_colab.py:524)
- Item 2. Nenhuma tela ou arquivo proibido está previsto. O censo corrigido do holerite contempla a guarda compartilhada e a gravação da entrega. (app/holerite/views.py:1281,1343,1373,1451,1463)
- Item 4. Qualificar R4 como titular comum, conforme D-4. O teste antigo exige que o titular gestor continue abrindo seus anexos internos. (app/chamados/tests/test_chamado_interno_colab.py:529-545)
- Item 4. Em R7, interpretar igualdade como decisão de acesso, preservando as respostas próprias de cada porta. (app/ponto/views.py:2153, app/relatorios/views.py:1095,1374)
- Item 5. Continua obrigatória a triagem dos achados pela sessão. (.claude/skills/cura-e-selos/SKILL.md:42-49)

**NAO VERIFICADO**

- Commit e guarda da fatia 1, dossiê completo, estado dos comboios e medida de produção. [nao verificado] [nao verificado]
- Registro do x_1 nos documentos da cópia. A conferência utiliza o anexo fornecido. [nao verificado]

## 29/12 14:26 · sessao dfc3335cec85 · ESCOPO-POR-BASE · construtor · origem=Code

RESUMO: verde | proximo: Code conferir REDs, mutantes e suíte | onde: app/core/observ.py:109

**Correções entregues na cópia**

- D-1 — `connection` importada somente no ramo de autoria implícita da requisição. `app/core/observ.py:109` e `:119`.
- D-2 — `CORTES` incluído nos documentos históricos. `app/core/tests/test_crons_na_documentacao.py:28`.

**Teto acumulado (`git diff --numstat`)**

| Arquivo | Adições | Remoções | Total |
|---|---:|---:|---:|
| app/core/observ.py:109 | 10 | 4 | 14/16 |
| app/core/tests/test_trilha_com_contexto.py:64 | 9 | 1 | 10 |
| app/tenants/test_control_plane.py:40 | 9 | 1 | 10 |

Produto **14/16**. Testes **20/20**. D-2 à parte, uma linha substituída. [nao verificado]

**Mutantes a plantar**

- D-1 — Restaurar `from django.db import connection, transaction` na linha 109 e remover a importação da linha 119. R1 deve reproduzir os quatro erros e oito falhas do anexo x_2. `app/ponto/tests/test_regen_previsto_exato.py:106` e `app/ponto/tests/test_os6_turno_aberto_saida.py:467`.
- D-2 — Trocar `HANDOFF|CORTES` por `HANDOFF`. R2 deve voltar a acusar `ensaio (06:53` nos dois registros históricos. `app/core/tests/test_crons_na_documentacao.py:122`.
- Contraprova R2 — Inserir a mesma frase em um documento comum de `app/docs/` deve reprová-lo. `app/core/tests/test_crons_na_documentacao.py:103` e `:122`.

A cópia contém somente as duas alterações solicitadas. `git diff --check` passou. [nao verificado]

Execução dos REDs, mutantes e suíte reservada ao Code **[nao verificado]**. [nao verificado]

## 29/12 13:36 · sessao 9a9b01b7dbcb · ESCOPO-POR-BASE · verificador · origem=Code

RESUMO: vermelho | divergencias 1 | observacoes 6 | proximo: corrigir D-7 e seguir a vez | onde: CLAUDE.md:151

**DIVERGENCIA**

- Item 4, pedido x_4 D-7. Diz «Nao rodar suite nem compilar», mas x_1(2) exige suite inteira e a casa exige compilação antes de gravar o patch. Correção mínima: «A sessão compila e executa as provas do item 4». (CLAUDE.md:151-154, .claude/skills/raias-e-pouso/SKILL.md:24)

**CONFERÊNCIA ITEM A ITEM**

1. Segue. A vez respeita x_1. A prontidão da tela que grava e da conta de campo continua exigida. (app/docs/BACKLOG.md:2957)
2. Segue. A construção pela sessão está expressamente dispensada nesta fatia. (CLAUDE.md:325-337, app/docs/LEIS.md:149)
3. Segue. Os tetos de 60/180 e uma volta correspondem a x_1(2). (CLAUDE.md:32-35)
4. Corrigir a divergência acima. A sequência das provas está correta. (CLAUDE.md:22,151-154)
5. Segue. A substituição excepcional do verificador está expressamente autorizada em x_1(3). (.claude/skills/cura-e-selos/SKILL.md:38-54)
6. Segue. Mão única, inteira verde antes da leitura final e aprovação independente. (CLAUDE.md:163-164, .claude/skills/cura-e-selos/SKILL.md:50-57)
7. Segue. A espera pela virada está autorizada e a prova deve corresponder à árvore do pouso. (app/docs/CORTES.md:3710)
8. Segue. A dispensa termina nesta fatia, conforme x_1(4). (CLAUDE.md:329-337)

**OBSERVACAO**

- Item 2. O pedido declara «escritores: nenhum», mas o holerite possui gravação de entrega existente. Completar o censo sem ampliar a cura. (app/holerite/views.py:1281-1304)
- Item 2. Nenhum arquivo listado é expressamente vedado. A guarda compartilhada do holerite também atende ao visualizador, ao registro de erro e à geração de link. Conferir os limites no diff. (app/holerite/views.py:1343,1373,1451,1463)
- Item 3. Acrescentar ao pedido x_4 o teto explícito de uma volta nesta fatia. (CLAUDE.md:32-33)
- Item 4. Usar a porta canônica `bin/volta_intermediaria.sh`. Explicitar no RED o caso do próprio colaborador nas quatro telas, preservando o acesso existente. (CLAUDE.md:151-154, app/docs/CORTES.md:3710)
- Item 5. Continua obrigatória a triagem dos achados pela sessão. (.claude/skills/cura-e-selos/SKILL.md:42-49)
- Item 7. Explicitar a medida das perdas por número e setor, com os nomes guardados na VM, conforme x_2(2). (app/docs/CORTES.md:3710)

**NAO VERIFICADO**

- Estado dos comboios, commit da fatia 1, dossiê completo e medida de produção. [nao verificado] [nao verificado]
- O aval x_1 não foi localizado nos documentos da cópia. A conferência dele usa o anexo fornecido. [nao verificado]

## 29/12 13:36 · sessao 8cd9d3caba2b · O280 · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 4 | proximo: primeira leitura na vez autorizada | onde: CLAUDE.md:208-215 [nao verificado]

**DIVERGENCIA:** nenhuma encontrada.

**Conferência item por item**

1. VEZ — segue. A prioridade respeita o corte e a ordem das vagas. CLAUDE.md:214-215.
2. PRIMEIRA LEITURA — segue. O inventário de regras é compatível com a L-110. CLAUDE.md:39-57.
3. SEGUNDA LEITURA — segue. Desenho e planejamento técnico autorizados. .claude/skills/paradas-e-avais/SKILL.md:44-48.
4. PAPEL — segue. Documentação no próximo marco, conforme L-106. app/docs/LEIS.md:134.
5. FIM — segue. Teto e entrega parcial correspondem ao aval. x_1_aval.txt:12-16.
6. O QUE NÃO MUDA — segue. Preserva a troca condicionada, a DIA congelada e o placar 19/20. app/docs/BACKLOG.md:1795,1950.

**OBSERVACAO**

- Item 1: registrar DESPACHO e usar o wrapper nas duas leituras. CLAUDE.md:326-329, .claude/skills/codex-e-agentes/SKILL.md:17-20.
- Item 2: incluir todas as fontes do item (1) do aval e as quatro classificações previstas. x_1_aval.txt:5-8.
- Item 3: prever impacto por rubrica uma única vez, na troca, com cada divergência classificada pela L-099. CLAUDE.md:50-57.
- Item 6: explicitar também a publicação do esmeril entre as condições da troca. app/docs/BACKLOG.md:1795.

**Escopo e caminhos**

- Os seis passos respeitam o aval literal. x_1_aval.txt:5-16.
- Os 17 lugares conferem: 14 no motor (dez linhas, cinco ocorrências na linha 304) e três no fechamento. app/ponto/tests/test_contract_no_batida_date.py:298-309,334-339.
- Os seis restantes completam os 23 e permanecem sem vez. app/docs/CORTES.md:3664.
- Fontes documentais presentes: app/docs/RELATO-ARQUIVO.md:372, BACKLOG.md:1784, PROMPTS.md:1242-1245 e GRADE-MESTRA.md:1851.
- Código presente: app/ponto/motor_calculo_v2.py:1, services/dia_decidido.py:1, services/dia_pago.py:2, services/fechamento.py:1554, calculador/periodo.py:2, app/core/juizes.py:1 e app/folha/export.py:1.
- Bateria e testes V3 presentes. app/ponto/tests/test_o280_bateria_da_lei.py:2, test_v3_pausa_l084.py:1.

**NAO VERIFICADO**

- Existência atual da cópia bb3a588d6, embora registrada em app/docs/GRADE-MESTRA.md:1851. [nao verificado]
- Pastas de logs, arquivo de destino do mapa e registro integral do novo aval no repositório original. [nao verificado]

## 29/12 13:15 · sessao c3164a340476 · ESMERIL-DA-FABRICA · construtor · origem=Code

RESUMO: verde | codigo 489, teste 1000 | proximo: Code executar os grupos e conferir os REDs | onde: bin/runner_bancada/teste.py:896

Construção entregue nos três arquivos autorizados, dentro dos tetos estabelecidos. A execução permanece [nao verificado].

## Decisões

- **D1** — abertura com `BEGIN EXCLUSIVE`, conferência final do prazo e prova com leitor SQLite. `orquestrador.py:148`, `trabalho.py:15`, `teste.py:477` [nao verificado]
- **D2** — recolhimento dos filhos antes da recuperação e da reserva, com prova usando duas autorizações. `orquestrador.py:312`, `teste.py:507` [nao verificado]
- **D3** — caso 07 disputa a vaga com o trabalho vivo e suspenso na entrada da execução. `teste.py:345` [nao verificado]
- **D4** — descoberta das gravações de preparo, pausa tardia e fases distintas dos concorrentes. `teste.py:608`, `teste.py:628` [nao verificado]
- **D5** — contagem condicionada à morte confirmada, conferência intermediária e destino incerto sem abertura nem consumo. `teste.py:102`, `teste.py:171`, `teste.py:722` [nao verificado]
- **D6** — controle verde seguido do RED pela asserção prevista, com mutação restrita ao trecho executável. `teste.py:842`, `teste.py:844` [nao verificado]
- **D7** — limpeza por identidade da rodada, inclusive órfão anterior ao registro do lançamento. `orquestrador.py:293`, `teste.py:200`, `teste.py:764` [nao verificado]
- **D8** — seis grupos, divisão por partes, teto individual e resumo com pontos faltantes. `teste.py:880`, `teste.py:896`, `teste.py:985` [nao verificado]

## Defeitos plantados

Trocas novas ou alteradas, com suas asserções previstas.

| Mutante | Antes → depois | Asserção |
|---|---|---|
| M09 | `agora = time.monotonic()` → acrescido de renovação do prazo | D2 |
| M13 | Condição de vencimento da abertura → `if True:` | A07 |
| M17 | `if vencida(a, rastro.boot):` → `if False:` antes do rollback | D4 |
| M18 | Recolhimento antes da reserva → recolhimento depois do lançamento | D5 |
| M21 | `if i > ultimo and (` → `if not fase.startswith(('preparo', 'teste')) and i > ultimo and (` | D2_DESCOBERTA | [nao verificado]
| M22 | `exige(not self.quedas, ...)` → `pass` | D3_IDENTIDADE |
| M23 | `if ctrl['pausa'] or a['geracao'] != ctrl['geracao']:` → `if False:` | F7_ABERTURA |
| M24 | `ultimo, exclusiva=True` → `ultimo, exclusiva=False` | D4_LEITOR |
| M25 | `limpa('BANCADA_BANCO', self.identidade)` → `pass` | ORFAO |
| M26 | `signal.setitimer(signal.ITIMER_REAL, segundos)` → `signal.setitimer(signal.ITIMER_REAL, 0)` | TETO_GRUPO |
| M27 | `return resultado.returncode == 1 and` → `return resultado.returncode == 0 or` | RED_ACEITO |
| M28 | `return CORTES - antes == len(prefixo)` → `return True` | D3_IDENTIDADE |

O catálogo completo contém os 28 defeitos, com os literais integrais e as respectivas asserções. `bin/runner_bancada/teste.py:792`

## Conferência pendente

- Sintaxe dos três fontes e encaixe estático dos mutantes conferidos.
- Execução dos grupos, controles verdes, REDs efetivos, prazos e limpeza real de processos [nao verificado].
- Nenhum teste executado, conforme o brief. [nao verificado]

LEI-AKITA: origem=bin/runner_bancada/orquestrador.py, testemunha=o banco da rodada, RED=bin/runner_bancada/teste.py, quem-mais-le=ninguem, juizes novos=0, padrao=n/a (instrumento) [nao verificado]

## 29/12 12:52 · sessao eb2c8a6b6342 · ESMERIL-DA-FABRICA · leitura · origem=Code

RESUMO: achado | trocas 7 | partes quedas 2? defeitos ? | proximo: corrigir pedido | onde: bin/runner_bancada/teste.py:614

**1. Decisões e frases para troca**

- **D1 — incompleta.** A abertura adquire `BEGIN EXCLUSIVE` antes de conferir o prazo, limita a espera pelo banco a 1 s, reconfere o prazo antes do commit e, se vencido, desfaz abertura e consumo, grava ABERTURA_INCERTA e sai 75. Se o banco impedir a gravação, sai 81 e deixa o destino para a recuperação. `trabalho.py:19-44`, `orquestrador.py:147-158,245` [nao verificado]
- **D2 — incompleta.** O pai recolhe as saídas antes da recuperação e novamente antes de reservar, sem reservar nem lançar outra autorização enquanto houver filho local vivo. Ao encontrar 81–83, sai com esse código. O RED usa duas autorizações. `orquestrador.py:305-321`, `teste.py:451-477` [nao verificado]
- **D3 — fecha.** A barreira deve estar na entrada da execução, com saída ainda ausente, e a disputa da vaga deve preceder sua liberação. `teste.py:292-310`, `trabalho.py:89-107` [nao verificado]
- **D4 — incompleta.** Todas as gravações de preparo e teste passam por processos derrubáveis registrados na rodada, mantendo as provas de pausa anterior e acrescentando pausa tardia. A confirmação tardia mantém sua barreira durante quedas, os concorrentes recebem fases distintas e a descoberta distingue caminhos de recuperação, eliminando apenas repetições equivalentes. `teste.py:100-127,552-615,742-747` [nao verificado]
- **D5 — incompleta.** PONTOS conta somente mortes confirmadas no alvo. Tentativa sem atingir o alvo é FALHA. Após cada queda, conferem-se as sete regras aplicáveis ao estado intermediário e, após recuperação, todas as condições finais. ABERTURA_INCERTA exige aviso, ausência de abertura e de consumo. `teste.py:100-127,168-191,754-759` [nao verificado]
- **D6 — incompleta.** Cada mutante exige controle verde e RED pela asserção prevista. M21 e M22 atingem exclusivamente o trecho executável atualizado. M07 conserva a prova atual e ganha prova própria da abertura com INTENTO ativo, pausa e geração divergente. Acrescentam-se REDs para a limpeza de órfãos, o teto por grupo e a aceitação indevida de mutante. `teste.py:658-705`, `trabalho.py:31-35` [nao verificado]
- **D7 — incompleta.** A limpeza identifica todos os descendentes da rodada, inclusive os de pai morto antes de registrar o filho e os dos mutantes, confirma sua identidade antes de sinalizar e espera seu encerramento antes de remover a pasta. Conserva a prova do grupo recolhido. `teste.py:64-68,193-219,700` [nao verificado]
- **D8 — incompleta.** Retira-se o limite de 300, repartem-se os grupos deterministicamente e cada caso pertence a uma única parte. O teto inclui encerramento e limpeza dos processos. A lista apresenta os pontos planejados sem execução, distinguindo os ainda dependentes de descoberta. A parada informa faltantes conhecidos e ramos ainda inexplorados, com saída diferente de zero. `teste.py:708-776` [nao verificado]

**2. Citações a corrigir**

- Escritores do orquestrador, `orquestrador.py:225` → `orquestrador.py:161-188,224-290`.
- Escritores do trabalho, `trabalho.py:19` → `trabalho.py:12-58`.
- Escritores do teste, `teste.py:221` → `teste.py:47-55,266-276,342-343`. [nao verificado]
- Referências aos chamadores, `teste.py:1` e `trabalho.py:1` → `teste.py:64-68`, `orquestrador.py:270-280`. [nao verificado]
- X_8 corresponde à leitura x_4. X_9 corresponde ao aval x_1. [nao verificado]

**3. Teto**

Orçamento estimado de acréscimos por decisão, código/teste [nao verificado]. [nao verificado]

| D1 | D2 | D3 | D4 | D5 | D6 | D7 | D8 |
|---|---|---|---|---|---|---|---|
| 20/20 | 14/15 | 0/6 | 0/48 | 0/30 | 0/38 | 0/30 | 0/100 |

- Código: 478 + 34 = **512/550**. Teste: 789 + 287 = 1.076. [nao verificado] [nao verificado]
- Substituir o executor antigo economiza 69 linhas. Fundir a prova de prazo inalterado com o caso 08 economiza aproximadamente 10. Preservar ambas as asserções. `teste.py:312-322,406-419,708-776` [nao verificado]
- Resultado estimado: **997/1.000**. Cabe no orçamento, ainda sem confirmação. [nao verificado]

**4. Grupos**

- 301/220 × 300 = **410 pontos por parte**, pela velocidade informada.
- D4 acrescenta 72 pontos de preparação em `teste/` e 31 de `preparo/`. A descoberta inicial passa de 221 para **324**, antes da pausa tardia. `teste.py:531-595,614` [nao verificado]
- Acrescentando uma pausa tardia com 14 pontos, seriam 338 iniciais. Com os 80 caminhos adicionais contabilizados na rodada anterior, seriam 418. **Duas partes provisórias**. A quantidade final de recuperações permanece [nao verificado].
- Defeitos: 22 atuais, mais pelo menos quatro conforme as correções acima. A duração desses REDs não foi medida. Número de partes [nao verificado]. `teste.py:646-705` [nao verificado]

**5. SQLite**

- O diário esperado na criação é DELETE, padrão do SQLite. O modo efetivo não foi consultado. `orquestrador.py:110-137` [nao verificado]
- `BEGIN IMMEDIATE` já existe e permite que o commit espere por leitores. `BEGIN EXCLUSIVE` resolve essa espera adquirindo a exclusividade antes da conferência final. A garantia absoluta de durabilidade antes do vencimento, inclusive diante de atraso de disco ou suspensão do processo, permanece [nao verificado]. `orquestrador.py:147-158` [nao verificado]

**6. Contradições**

- A GUARDA deve citar o item (3) de RUNNER-BANCADA-2812-0035. As sete regras estão em `app/docs/CORTES.md:3129`.
- D5 precisa distinguir condições intermediárias das finais, pois exigir F2 final imediatamente após a queda condenaria recuperações válidas. `teste.py:119,179` [nao verificado]
- D8 precisa resolver a contagem dinâmica antes de prometer uma lista exata e faltantes exatos. `teste.py:742-759` [nao verificado]
- Outra divergência com o Proibido [nao verificado].

Nenhum teste executado e nenhum arquivo alterado. [nao verificado]

## 29/12 12:48 · sessao bf748d7b4aec · ESMERIL-DA-FABRICA · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 5 | proximo: leitura que fecha o pedido do construtor | onde: app/docs/CORTES.md:3135

**DIVERGENCIA**

Nenhuma. A correção fecha integralmente a divergência anterior, sem abrir outra (app/docs/CORTES.md:3135).

**OBSERVACAO**

- Item 1 — Segue. Sete itens, provas adicionais, volta única e tetos expressamente autorizados (x_1_aval.txt:5-8).
- Item 2 — Segue. Precedência e construção em cópia própria autorizadas (x_1_aval.txt:5-9; .claude/skills/codex-e-agentes/SKILL.md:43-59).
- Item 3 — Segue. Rodadas separadas, respeitando as vagas e os limites autorizados (x_1_aval.txt:7-10; app/docs/CORTES.md:3127-3130).
- Item 4 — Corrigido. As quatro entregas faltantes foram incorporadas: tamanho do código, lista caso a caso, contrato de cinco linhas e quadro das três etapas. O Pronto anterior está completo (app/docs/CORTES.md:3135). O contrato deve refletir uma volta e dez minutos por grupo (x_1_aval.txt:6-8).
- Item 5 — Segue. Todo o Proibido anterior permanece vigente, inclusive a proteção da trilha da ACORDA e a proibição de abrir trabalho real (x_1_aval.txt:8-10; app/docs/CORTES.md:3133-3134).

**NAO VERIFICADO**

- Condições efetivas de disponibilidade da vaga, do comboio, da bateria e dos produtos [nao verificado].
- Contrato, brief, referência da cópia e conteúdo dos três arquivos da bancada [nao verificado].
- Registro do aval de 29/12 e recibo desta reconferência pelo escritor existente [nao verificado].

## 29/12 12:46 · sessao 61d286ca9c3f · ESMERIL-DA-FABRICA · verificador · origem=Code

RESUMO: vermelho | divergencias 1 | observacoes 4 | proximo: completar o item 4; demais itens seguem | onde: app/docs/CORTES.md:3135

**DIVERGENCIA**

- Item 4 — O aval diz «O resto vale» (x_1_aval.txt:8). O Pronto anterior exige também tamanho do código, lista caso a caso em arquivo, contrato de cinco linhas no RELATO e quadro das três etapas (app/docs/CORTES.md:3135). Correção mínima: acrescentar essas quatro entregas ao item 4.

**OBSERVACAO**

- Item 1 — Sem divergência. Os sete itens, a volta única e os tetos estão autorizados expressamente (x_1_aval.txt:6-8).
- Item 2 — Sem divergência. A nova precedência está autorizada, com construção em cópia própria e preservação das obras em voo (.claude/skills/codex-e-agentes/SKILL.md:43-59; x_1_aval.txt:5-9).
- Item 3 — Sem divergência. Rodadas separadas, banco próprio, trabalhos fictícios e falta de espaço simulada pelo limite do banco (app/docs/CORTES.md:3127-3130).
- Item 5 — Sem divergência. Continua valendo todo o Proibido anterior, inclusive quanto à trilha da ACORDA e à abertura de trabalho real (app/docs/CORTES.md:3134). A sombra continua condicionada à medida das acordadas (app/docs/CORTES.md:3133).

**NAO VERIFICADO**

- Segundo comboio efetivamente no ar, disponibilidade da vaga, bateria parada e ausência de produto apto a largar [nao verificado].
- Existência e conteúdo do contrato e brief atualizados, da referência a2aa39ebb e dos três arquivos da bancada [nao verificado].

_8432 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
