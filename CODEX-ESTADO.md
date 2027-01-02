# CODEX-ESTADO

> Ultima resposta processada: **02/01/2027 09:48** · publicado em **02/01/2027 09:48** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 02/01 09:48 · sessao 0e576d91de61 · SOMBRA-MEMORIA-COMPARTILHADA · verificador · origem=Code

RESUMO: vermelho | divergencias 2 | proximo: fechar D1 e D2 | onde: x_3_o_que_vai_rodar.txt:41-46,65-70

**a) Regra viva**

O aval cobre a recriação. As duas divergências restantes ferem o cumprimento literal do aval (app/docs/LEIS.md:62).

**b) Cumprimento do aval**

- D1: uma sonda pode entrar após a segunda contagem, perder uma conexão durante a parada e sair antes da terceira contagem. A proteção ainda permite interrompê-la (x_3:32-44, bin/sonda_leitura.sh:30,191-193).
- D2: a conferência da lavra melhorou. Porém, se `rm -f` falhar, um marcador verde anterior pode ser aceito, pois a remoção não tem retorno conferido (x_6:9-20, x_3:65-70). [nao verificado]

**c) Proteções**

- Volume preservado, inclusive na falha de login (x_3:46-47, x_5:82-88).
- O `saas_db` recebe somente as leituras exigidas pelo ensaio (bin/sombra.sh:335-336).
- O ensaio inteiro depende do marcador verde, com a ressalva D2 (x_3:70-74). [nao verificado]

**d) Recriação antes do merge**

Compatível com a main da cópia. Os ajustes existentes preservam o tamanho da memória compartilhada (bin/sombra_db.sh:98-99, bin/recursos.sh:181-183).

[nao verificado] Anexos físicos, estado do banco, crontab instalado, lançador do c78, publicação do AVISO e composição do c81. Anexos conferidos pelo texto raspado.

## 02/01 09:46 · sessao 3848370a84eb · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 4 | proximo: seguir a fila autorizada | onde: CLAUDE.md:277 [nao verificado]

**a) Conferência item por item**

- Supervisor: volta e teto autorizados. Sobram 8 linhas de produto e 22 de teste. x_1_aval.txt:2, x_4_pedido_do_supervisor.md:39. [nao verificado]
- Motor novo: volta compatível com a L-097, preservando o motor que paga. x_1_aval.txt:3, CLAUDE.md:123.
- Import: três curas autorizadas, último da fila, em pouso próprio. x_1_aval.txt:4, app/docs/LEIS.md:133.
- Rito compatível com RED, verificação, suíte inteira e pouso. CLAUDE.md:150-178,352-358. [nao verificado]

**b) Pedido do supervisor**

- V-2 corrigido: retransmite somente escolha explícita pendente. x_4_pedido_do_supervisor.md:31.
- V-3 e RED corrigidos: cobrem os três atos, na prévia e no envio. x_4_pedido_do_supervisor.md:32,35.
- Pronto e Proibido preservados, inclusive a exceção restrita ao teste da folha. x_4_pedido_do_supervisor.md:35-39, x_1_aval.txt:5-8. [nao verificado]
- Observação 1. A expressão «a única» merece ajuste editorial, pois o X também grava a escolha. x_4_pedido_do_supervisor.md:26,31.
- Observação 2. Incluir expressamente no RED o supervisor fora da lista, já exigido em V-3. x_4_pedido_do_supervisor.md:32,35.

**c) Motor novo — contas pela L-097**

- 07:00/12:00/16:40/20:20 → 460 + 2.112 − 2.520 − 20 = **32 min**. app/docs/LEIS.md:117.
- 07:00/12:00/16:10/21:00 → 530 + 2.112 − 2.520 − 60 = **62 min**. app/docs/LEIS.md:117.
- 08:00/12:00/16:40/21:00 → 500 + 2.112 − 2.520 − 60 = **32 min**. app/docs/LEIS.md:117.
- Feriado com recusa expressa: mesmas contas. A dobra automática permanece para o feriado elegível. app/ponto/calculador/pausa_janela.py:72-74.
- Observação 3. Os exemplos de 27 e 2 minutos do estudo são adicionais. O RED deve provar os casos literais e a entrada antecipada recusada, inclusive noturna. x_6_estudo_do_motor.md:9-11, x_1_aval.txt:3,8.

**d) Conferente de import**

- A ferramenta está fora da lista fechada. Seu selo pertence ao residual por nomear exclusivamente `bin/deploy.sh`. bin/codex_pergunta.sh:345-356, bin/tests/test_import_tardio_contra_o_ar.sh:14,28.
- **Opus constrói a peça**, com leitura final e APROVA-DIFF. CLAUDE.md:296-298,348-353.

Observação 4. Anexos conferidos pelo texto fornecido. Hash independente, árvores posteriores, registros ausentes e execução das provas [nao verificado].

## 02/01 09:44 · sessao c4c95556839c · SOMBRA-MEMORIA-COMPARTILHADA · verificador · origem=Code

RESUMO: vermelho | divergencias 2 | proximo: fechar D1 e D2 | onde: x_3_o_que_vai_rodar.txt:26,47

**a) Regra viva**

- O `pgrep` saiu. A trava respeita `bin/sombra_trava.sh:2-7`. As duas divergências restantes ferem a L-004 (`app/docs/LEIS.md:62`).

**b) Cumprimento do aval**

- **D1:** a parada espera conexões abertas, mas a sonda usa várias conexões sucessivas. Pode ser interrompida entre elas. `bin/sonda_leitura.sh:143-193`, `x_3_o_que_vai_rodar.txt:26`.
- **D2:** a lavra separada confere o retorno, mas `--rodar` repete a lavra e prossegue mesmo se ela falhar. O retorno do contêiner continua mascarado pelo `echo`. `bin/sombra.sh:624-628`.

**c) Proteções**

- Nenhum comando de remoção de volume é executado. `x_3_o_que_vai_rodar.txt:28-29`.
- O `saas_db` recebe as leituras previstas pelo ensaio obrigatório. `bin/sombra.sh:329-336`.
- O ensaio depende do marcador verde do vigia, com a ressalva D2. `x_3_o_que_vai_rodar.txt:50-55`. [nao verificado]

**d) Recriação antes do merge**

- Compatível com a main da cópia. O ajuste preserva o ShmSize. `bin/sombra_db.sh:98-99`, `bin/recursos.sh:181-183`.

**[nao verificado]** Anexos físicos, identidade do commit aprovado, estado real do banco, lançador do c78 e publicação do AVISO. Os anexos foram conferidos pelo texto raspado. [nao verificado]

## 02/01 09:43 · sessao a2085b967e0e · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: vermelho | divergencias 2 | proximo: acertar x_4; demais itens seguem pela fila | onde: x_4_pedido_do_supervisor.md:31

**a) Conferência item por item**

- Supervisor: teto e volta autorizados, com 8 linhas de produto e 22 de teste restantes. Duas divergências no pedido, abaixo. CLAUDE.md:28-29,277-281; x_1_aval.txt:2. [nao verificado]
- Motor novo: nenhuma divergência encontrada. A volta respeita a L-097 e a zona inviolável do motor que paga. app/docs/LEIS.md:117; CLAUDE.md:123.
- Import: nenhuma divergência encontrada. As três curas têm autorização expressa. Instrumento exige pouso próprio. x_1_aval.txt:4; app/docs/LEIS.md:133.
- Rito compatível com a regra vigente. CLAUDE.md:150-176,344-358.

**b) Pedido do supervisor**

- **Divergência 1:** V-2 manda marcar outro pedido pela simples diferença entre campo e lista. Limitar à retransmissão de uma escolha explícita ainda pendente. O aval anterior conserva somente dois gestos que gravam a escolha. x_4_pedido_do_supervisor.md:31; x_9_avais_emendados.txt:8.
- **Divergência 2:** V-3 e RED exigem prova somente da prévia de Cobrar todos. Faltam Validar em lote, Arquivar em lote e o alcance efetivo dos três atos. x_4_pedido_do_supervisor.md:32,35; x_1_aval.txt:8.
- O Proibido cabe nos dois arquivos indicados. A exceção autorizada para o teste de folha deve ser preservada, caso necessária. x_4_pedido_do_supervisor.md:15-16,37; x_1_aval.txt:2,5. [nao verificado]

**c) Motor novo**

- Primeiro caso confirmado: 460 + 4×528 − 2.520 − 20 = **32 minutos**. app/docs/LEIS.md:117; x_5_leitura_do_motor.md:7-9.
- Os demais fecham aritmeticamente em 72−10=62 e 72−40=32. As batidas originais desses dois casos estão [nao verificado].
- No feriado com recusa expressa, a mesma retenção se aplica aos mesmos trechos. A dobra automática permanece para o feriado elegível. app/ponto/calculador/pausa_janela.py:72-74; app/ponto/calculador/he_diaria.py:86-90.
- Atenção: os exemplos adicionais do estudo dão 27 e 2. É preciso provar também os casos literais do AVISO. x_6_estudo_do_motor.md:9-11.

**d) Quem constrói o import**

- A ferramenta está fora da lista fechada. O selo pertence ao residual porque nomeia exclusivamente `bin/deploy.sh`. bin/codex_pergunta.sh:344-356; bin/tests/test_import_tardio_contra_o_ar.sh:14,28.
- **Opus constrói a peça**, pela presença do selo residual, com leitura final e APROVA-DIFF. CLAUDE.md:296-298,348-353.

Os anexos foram conferidos pelo dado fornecido. Hash da cópia, árvores posteriores, execução dos testes e registros ausentes de 31/12 a 02/01 [nao verificado]. [nao verificado]

## 02/01 09:41 · sessao 877bd1fc0500 · SOMBRA-MEMORIA-COMPARTILHADA · verificador · origem=Code

RESUMO: vermelho | divergencias 2 | proximo: corrigir roteiro e reconferir | onde: x_3_o_que_vai_rodar.txt:17

**a) Regra viva**
- A espera usa `pgrep`, contrariando a exclusão por arquivo determinada em `bin/sombra_trava.sh:2-12`.

**b) Cumprimento do aval**
- D1. A sonda de leitura não adquire a trava. Pode entrar entre a segunda contagem zero e o `docker stop`. O item (2) exige ausência de usuários. `bin/sonda_leitura.sh:94-108`, `x_3_o_que_vai_rodar.txt:17-25`.
- D2. `--rodar` pode prosseguir após falha na lavra e mascarar o retorno do contêiner. O roteiro aceita o marcador mesmo assim, contrariando a condição de parada. `bin/sombra.sh:624-628`, `x_3_o_que_vai_rodar.txt:44-46`, `app/docs/LEIS.md:62`.
- O rc 2 do vigia é corretamente aceito como alarme de negócio. `vigiar_fio_morto.py:326`, `app/config/crons.py:1883`.

**c) Proteção dos dados**
- Nenhum comando executado pelo roteiro apaga o volume. `x_3_o_que_vai_rodar.txt:21-27`.
- O acesso ao `saas_db` é a leitura prevista pelo comando obrigatório de ensaio. `bin/sombra.sh:329-336`.
- O ensaio inteiro depende do marcador verde do vigia, ressalvada D2. `x_3_o_que_vai_rodar.txt:46-50`. [nao verificado]

**d) Recriação antes do merge**
- Compatível com o código da cópia. O ajuste existente preserva o ShmSize. `bin/sombra_db.sh:98-99`, `bin/recursos.sh:181-183`.

**Pendências de confirmação**
- Comboio c78, publicação do AVISO em caso de queda, estado real do banco e identidade dos arquivos aprovados [nao verificado].
- Anexos conferidos pelo texto fornecido. Arquivos físicos e registro do novo aval na cópia [nao verificado].

## 02/01 09:35 · sessao d05e5a0d8150 · ESMERIL-V2 · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 2 | proximo: aprovar a peça | onde: app/folha/tests/test_gestao_folha.py:1025

1. Sim. Uma consulta extra por linha produziria 49 consultas de diferença entre 1 e 50 pessoas. Cairia `self.assertEqual(*medidas)` em `app/folha/tests/test_gestao_folha.py:1052`. A comparação de 1 com 5.000 linhas também permanece na linha 1062.

2. A carga permanece igual. Datas das pessoas, início das escalas, competência, lavra e quantidade de linhas são preservados (`app/colaboradores/models.py:327-331`, `app/folha/tests/test_gestao_folha.py:657-671`, `:1027-1034`).

3. O `setUp` já fixava `timezone.now` no mesmo `LAVRADO`, com limpeza por `addCleanup`. O novo decorador vale apenas para R14. Não há conflito aparente (`app/folha/tests/test_gestao_folha.py:629-633`, `:1025`). A restauração do relógio foi conferida por leitura. Execução do teste seguinte [nao verificado].

4. Fila para o mesmo risco dos 30 segundos (`app/pautas/context_processors.py:13-33`):
   - `CustoTest.test_consultas_nao_crescem_por_pessoa` (`app/folha/tests/test_gestao_folha.py:615-623`).
   - `RecolherTest.test_A2_R9_sql_e_tempo_por_estado` (`app/folha/tests/test_gestao_folha.py:1327-1332`).

5. Sim. A mensagem corresponde à única linha acrescentada e ao resultado da prova apresentada. Duas falhas sem a cura e quatro sucessos com ela, nas duas imagens (anexos `x_1_diff.txt:5-28`, `x_2_prova.txt:1-7`). A identificação individual das duas consultas extras [nao verificado].

## 02/01 09:27 · sessao efc0401f13a7 · ESMERIL-V2 · construtor · origem=Code

RESUMO: achado | proximo: prova RED pelo Code | onde: app/folha/tests/test_gestao_folha.py:1025

- **Cura aplicada:** `@freeze_time(LAVRADO)`. Diff de uma linha adicionada, nenhuma removida. [nao verificado]
- **R2 preservada:** igualdade exata das consultas em `app/folha/tests/test_gestao_folha.py:1052,1062`.
- **R3:** o freezegun congela `time.time()`, utilizado pelo `LocMemCache` para calcular e verificar a expiração. Assim, os 30 segundos do selo não transcorrem durante a medida (`app/pautas/context_processors.py:13,24-33`). Código-fonte das duas bibliotecas indisponível localmente [nao verificado].
- **Mutante RED:** remover o decorador da linha 1025 e inserir a pausa de 31 segundos após o aquecimento. Resultado esperado de 18 contra 16 [nao verificado].

Diff conferido e sintaxe válida. Sem execução da suíte, acesso ao banco ou commit. [nao verificado]

PERGUNTAS DE LEI: 0

## 02/01 09:25 · sessao 9c39f6a08af9 · ESMERIL-V2 · leitura · origem=Code

RESUMO: achado | proximo: congelar o relógio do R14 | onde: app/folha/tests/test_gestao_folha.py:1025

**1. De onde podem vir as duas consultas**

- O teste mede a página inteira, incluindo middlewares e processadores de contexto. `app/folha/tests/test_gestao_folha.py:78-83,1054-1061`, `app/config/settings/base.py:54-86`.
- **Selo de pautas — 30 segundos**, em memória por processo e usuário. `app/pautas/context_processors.py:13-33`, `app/core/models.py:509-511`.
- Quando vence, consulta `ContadorPauta` e `Setor`. O superusuário do teste não tem grupos e `remetentes_de` retorna diretamente. **Soma exatamente +2.** `app/pautas/services.py:42-48,418-422,499-505`, `app/folha/tests/test_gestao_folha.py:73`.
- Estado da IA — 60 segundos. O vencimento provoca HTTP, sem SQL direto. `app/core/context_processors_ia.py:13-29`, `app/core/views_ia.py:39-63`.
- Catálogo de ausências — 60 segundos, uma consulta quando vence. Participação nesta abertura [nao verificado]. `app/ponto/catalogo/ausencias.py:247-286`.
- `lru_cache` da criptografia — sem prazo, máximo de 64 entradas, zero SQL. `app/core/crypto_fields.py:10-29`.
- Sessão no banco e autenticação por requisição. Carimbo gravado no login. `app/config/settings/base.py:144`, `app/core/signals.py:77-98`.
- Placar de chamados — leitura por requisição, lavra a cada cinco minutos. `app/core/context_processors.py:106-120`, `app/core/models.py:514-520`.
- Consultas internas de tipos do Django (`ContentType`, `pg_type`), seus caches e eventual carimbo periódico de presença [nao verificado].

**2. O relógio**

- Sim. R14 fixa somente `timezone.now`. O selo de pautas pode vencer mesmo após o aquecimento, pois uma leitura válida não renova seus 30 segundos. `app/folha/tests/test_gestao_folha.py:629-633`, `app/pautas/context_processors.py:24-33`.
- O runner permite congelamento global por `CONGELAR_EM`. Sua ativação na queda e o relógio interno do cache [nao verificado]. `app/core/runner_quarentena.py:137-144`.

**3. Bibliotecas**

- Django 5.2.20 é a biblioteca alterada diretamente envolvida em sessão, ORM e renderização. Mudança efetiva na quantidade de consultas pela atualização [nao verificado]. `app/requirements.txt:13`, `app/folha/views_gestao.py:331-356`.

**4. Conclusão**

- A expiração do selo de pautas explica precisamente 18 → 16. A ocorrência efetiva desse vencimento na suíte permanece [nao verificado]. [nao verificado]
- Cura mínima proposta — acrescentar `@freeze_time(LAVRADO)` ao R14, preservando a igualdade exata das consultas. `app/folha/tests/test_gestao_folha.py:1025,1061`. Validação da cura [nao verificado].

PERGUNTAS DE LEI: 0

## 02/01 09:25 · sessao ea1cd406de76 · - · - · origem=Ronald (tmux)

O vencimento do selo de pautas em 30 segundos explica exatamente duas consultas extras para o superusuário sem grupos (`app/pautas/context_processors.py:13-33`, `app/pautas/services.py:42-48,418-422,499-505`).

A biblioteca Django participa diretamente do caminho. Mudanças internas de SQL, OIDs e `ContentType` entre versões permanecem [nao verificado].

A menor correção proposta é congelar o relógio do método R14, em `app/folha/tests/test_gestao_folha.py:1025`, preservando a igualdade das medidas.

## 02/01 09:24 · sessao 93ef9f82a679 · - · - · origem=Ronald (tmux)

O cache de `badge_pautas` explica exatamente duas consultas adicionais. Tem prazo de 30 segundos, por usuário, em memória do processo. O superusuário sem setores paga um SELECT em `ContadorPauta` e outro em `Setor`, enquanto `remetentes_de` retorna sem SQL. `app/pautas/context_processors.py:13-33`, `app/pautas/services.py:42-47,418-422,499-505`, `app/core/models.py:509-511`.

A confirmação da causa da falha exige o SQL capturado ou o relógio da execução [nao verificado]. O teste só simula `timezone.now`; o runner pode congelar a suíte inteira por `CONGELAR_EM`. `app/folha/tests/test_gestao_folha.py:629-633`, `app/core/runner_quarentena.py:137-144`.

Sugestão local: estabilizar o prazo da cache durante o R14, mantendo seu `assertEqual` integral. `app/folha/tests/test_gestao_folha.py:1025,1061`.

## 02/01 09:24 · sessao 0efa32059ca0 · - · - · origem=Ronald (tmux)

- Cache de selo de pautas de 30 segundos, por usuário e processo. Em falta do cache, +2 SQL no superusuário sem grupos do teste, uma leitura de `ContadorPauta` e uma de `Setor`. `remetentes_de` retorna imediatamente para superusuário. `app/pautas/context_processors.py:13-35`, `app/pautas/services.py:42-48`, `418-422`, `499-505`, `app/folha/tests/test_gestao_folha.py:45-76`.
- IA tem cache de 60 segundos, vencimento provoca HTTP GET, sem SQL diretamente. `app/core/context_processors_ia.py:13-29`, `app/core/views_ia.py:39-63`.
- Badge de chamados consulta `PlacarNavbar` uma vez por request, com lavra a cada cinco minutos, sem cache TTL. `app/core/context_processors.py:104-120`, `app/core/models.py:509-520`.
- R14 congela somente `timezone.now`, permitindo vencer TTL real. `app/folha/tests/test_gestao_folha.py:629-633`. Runner pode também congelar tudo por `CONGELAR_EM`, desconhecido na queda. `app/core/runner_quarentena.py:137-144`.
- Cura mínima sugerida: `@freeze_time('2026-12-30 12:00:00')` antes de `app/folha/tests/test_gestao_folha.py:1025`, mantendo a igualdade exata. O SQL específico da queda permanece [nao verificado].

## 02/01 09:00 · sessao 337334de5446 · EVENTO-ADIADO-SEM-FIM · sonda · origem=Code

RESUMO: achado | proximo: lista ao DP e medir guardas no vigia | onde: app/chamados/reconciliador.py:1843

Usei os anexos reproduzidos no pedido. Os arquivos avulsos não estavam na cópia. [nao verificado]

**1. O que adia o evento**

- Órfã com marco aceso, ainda viva e sem resposta, aguardando o fim do turno. O relógio libera. `app/chamados/reconciliador.py:1394-1411`
- CSF com lavra fora do cartório ou sem código reconhecido. O cartório precisa produzir lavra aplicável, ou o chamado ser resolvido pela porta humana. `app/ponto/supra_juiz.py:685-696`
- Marco pendente ou prazo ainda em curso. A passagem do tempo e a nova lavra liberam. `app/ponto/supra_juiz.py:698-709`
- Dia sem encerramento, turno aberto sem prazo ou sem previsto. Depende de batida ou correção do cadastro pelo DP. `app/ponto/turnos.py:2216-2226`
- Cobrança órfã de regeneração. O emissor deve rejulgar contra a escala corrigida. `app/escala/services/regeneracao.py:21-26`
- Conversa preservada. Quando é a única guarda, só adia se existe resposta redirecionada de outro dia, fora da origem, sem caráter de conversa. Validação, devolução ou reuso da pergunta podem liberar. `app/chamados/reconciliador.py:1842-1849`
- A baixa ocorre quando nenhuma guarda devolve adiamento e nenhuma etapa falha. `app/chamados/reconciliador.py:1725-1732`
- 1039 e 382 podem cair nas guardas de CSF ou no relógio da órfã. O motivo exato não consta da sonda. [nao verificado]
- 822 e 474 têm respostas antigas sem decisão. Falta verificar o redirecionamento exigido para adiar. O chamado resolvido de 923 está fora das candidatas vivas do CSF. `app/chamados/reconciliador.py:1828-1849`

**2. O que deixa de funcionar**

- Rejunção, retratação, premissa, órfãs, lastro, emissão de perguntas e decisão de HE continuam rodando. `app/chamados/reconciliador.py:1700-1718,1782-1804`
- O recálculo financeiro tem baixa própria. O retrato da folha só espera pedido financeiro ainda não recalculado ou fecho não derivado. `app/chamados/reconciliador.py:1753-1765`; `app/folha/management/commands/lavrar_retrato_folha.py:58-66`
- Uma guarda permanente pode impedir indefinidamente o fecho específico. A fábrica só revisita datas do lote. O vigia de reconciliação também exclui pessoas que têm evento pendente. `app/chamados/services/fabrica_da_celula.py:290-304`; `app/chamados/management/commands/reconciliar_chamados.py:69-108`
- Correção efetiva das perguntas, HE e valores da folha dessas cinco pessoas. [nao verificado]

**3. O DP enxerga?**

- Resolver, lado **Resolver**, verbo **Validar**. Chamados vivos com crédito da resposta entram nessa fila. `app/chamados/services/resolver.py:27-58`; `app/chamados/catalogo/natureza.py:41-64`
- Na fila por causa, gaveta **Respondido, esperando decisão**, dono DP. `app/chamados/services/fila_por_causa.py:98,243`
- A resposta de 02/11, referente a agosto, fica fora do período inicial da Resolver se ancorada naquele dia. Existe **Ver todos**. Sua presença efetiva hoje é [nao verificado]. `app/chamados/views_resolver.py:155-170`; `app/templates/chamados/resolver.html:72`
- Competência trancada tem Pauta própria ao DP. Chamado encerrado pode perder a porta da fila viva. `app/chamados/services/competencia_trancada.py:241-263`; `app/chamados/services/raiox.py:72-89`

**4. Texto do log**

- Correto seria **“colaborador(es) com baixa adiada por guarda”**, discriminando o motivo. O teto de execução de 45 segundos é outra condição. `app/chamados/reconciliador.py:1544,1727-1738`; `app/chamados/management/commands/consumir_eventos_celula.py:37`

**5. Custo**

- Mantido o estoque informado por 24h, são 7.200 passadas por pessoa agrupada e 531.360 visitas a eventos. Tempo de CPU e consultas reais [nao verificado].
- As 1.448 inserções recusadas informadas podem ser evitadas consultando primeiro `evento_chave`. Na ausência, manter INSERT, restrição única, savepoint e recuperação por `IntegrityError`. Preservar a fusão do contexto. `app/chamados/services/nota.py:102-118`; `app/chamados/models.py:1934-1935`

**6. Entrada de obra**

- Já executa as etapas. A decisão sobre respostas continua sendo do DP. Impacto informado: 5 pessoas, 100 pessoas-dia, 369 eventos e 20 respostas segurando. Dinheiro errado exportado [nao verificado].
- **Registro na fila**, com lista ao DP e discriminação das guardas no vigia existente. A dependência de juiz em obra ainda não foi demonstrada. `CLAUDE.md:260-285`; `app/chamados/management/commands/reconciliar_chamados.py:129-130`

PERGUNTAS DE LEI: 0

## 02/01 08:44 · sessao 88acdcfadbe5 · PILULA-UMA-MEDIDA · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 3 | proximo: colher a prova na pista | onde: app/colaboradores/views.py:405

**1. Os Status APP concordam nos sete casos.**

| Caso | Gaveta e Vincular | Prova |
|---|---|---|
| Sem conta | Sem login, vermelho | painel_colaborador.html:137, painel_vinculo.html:98 |
| Conta ligada | Nome, verde | painel_colaborador.html:130-133, painel_vinculo.html:93-94 | [nao verificado]
| Conta bloqueada | Bloqueado + nome, vermelho | painel_colaborador.html:134-135, painel_vinculo.html:95-96 |
| Celular com token válido, sem navegador | Instalado | canal.py:22-23, painel_vinculo.html:111-112 |
| Navegador ativo, sem aparelho | desde dd/mm/aaaa | views.py:340,405 |
| Inscrição desligada, sem token | Não instalado | views.py:340,405 |
| Token só com espaços, sem navegador ativo | Não instalado | canal.py:22-25 |

**2.** Zero consultas adicionais. A inscrição já foi lida e o juiz recebe sempre um conjunto ou uma tupla. `views.py:333-340,405`, `core/canal.py:22-30`.

**3.** Os dois leitores de produção encontrados passam o contexto correto. `views.py:393-405,1233-1235`.
- O teste sintético da fase omite `tem_app` e `colab_user`. Exibe Sem login e Não instalado. `test_fase_12x36_tela.py:897-898`. [nao verificado]
- **Fila 1.** O teste de situação cria contas reais, mas omite esses campos e exibe Sem login. Isso já ocorria na BASE. `test_selo_situacao_e_lampada.py:63-66,119-130`. [nao verificado]
- A renderização sintética da ficha foi corrigida com `is_active=True`. Sem esse atributo, exibiria Bloqueado. `test_gaveta_da_ficha.py:167`, `painel_colaborador.html:130-137`.

**4.** Onboarding, instalação e último acesso podem coexistir com a conta bloqueada. O desligamento bloqueia a conta e preserva esses registros. `desligamento.py:250-253`, `credenciais.py:192-208`.
- **Fila 2.** A aba Mensagens ainda pode dizer “No app dele agora” por mensagens não lidas, mesmo com acesso bloqueado. Condição anterior à peça. `painel_colaborador.html:188-189`, `pergunta_no_app.py:143-166`. Ocorrência entre os 310 desligados [nao verificado].

**5.** O teste novo exige texto e marcação vermelha para Bloqueado nas duas respostas. `test_gaveta_da_ficha.py:134-143`, `hasner-ponto.css:475`. [nao verificado]
- Na BASE, o caso do celular falha em `painel_vinculo.html:109-112`; os dois bloqueados falham em `painel_colaborador.html:130-133` e `painel_vinculo.html:93-94`. Os outros dois casos já passariam.
- **Fila 3.** O `replace('✓ ', '')` esconde sinais de certo indevidos. A comparação textual também aceita cores erradas nos casos comuns. `test_gaveta_da_ficha.py:131-132`.

**6.** A mensagem do commit confere com o diff fornecido. A mudança de produto é de leitura e apresentação. `views.py:405`, `painel_colaborador.html:130-137`, `painel_vinculo.html:93-115`. [nao verificado]

Hash e execução dos testes [nao verificado]. [nao verificado]

## 02/01 08:40 · sessao 416b16cbac24 · PILULA-UMA-MEDIDA · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED-CERTO na pista | onde: app/colaboradores/tests/test_gaveta_da_ficha.py:132

Diff entregue na cópia, com 9 linhas de produto e 15 de teste adicionadas, dentro do teto. `git diff --check` limpo. [nao verificado]

**RED e mutantes**

| Afirmação nova | Linha da BASE que causa o RED | Mutante |
|---|---|---|
| Vincular mostra «Instalado» para Bia | `painel_vinculo.html:109-112` | Restaurar a condição `if push_sub`. | [nao verificado]
| Ficha mostra conta bloqueada em vermelho | `painel_colaborador.html:130-132` | Restaurar o bloco original do login. |
| Vincular mostra conta bloqueada em vermelho | `painel_vinculo.html:93-94` | Restaurar o bloco original do login. |

O juiz existente é reutilizado com a inscrição já consultada (`app/colaboradores/views.py:405`).

Suíte, RED e morte dos mutantes [não verificado]. Nenhum teste executado, acesso ao banco ou commit realizado. [nao verificado]

## 02/01 07:37 · sessao b45ee05edf0e · IMPORT-TARDIO-PREMISSA-DO-TOPO · leitura · origem=Code

RESUMO: achado | proximo: encerrar pela saída do item (3) | onde: CLAUDE.md:280-281

**1. Teto e volta**

- A frase decisiva é “toda obra nasce com o teto escrito no contrato (quantas fatias ou voltas ela vale)”. CLAUDE.md:277-281.
- As três curas cabem nas linhas, 90/90 e 38/45, mas constituem uma nova volta. A única autorizada já foi consumida. x_2_contrato.md:43, x_5_ensaio.txt:11.
- Há precedente expresso de autorização de volta exclusivamente de teste. O corte é específico para outras obras. app/docs/CORTES.md:4973-4978, app/docs/LEIS.md:911.
- A pergunta de impacto permanece sem medida de colabs e minutos [nao verificado]. O caso de origem é instrumental, sem competência indicada. CLAUDE.md:250-253, x_2_contrato.md:9.

**2. Gatilho por classe**

- Leitura 1, “o corpo velho do módulo já lido”, tecnicamente ACHADO. Laudo original e classificação formal [nao verificado].
- Leitura 2, “0 bloqueio”. A sequência foi interrompida por aprovação. x_5_ensaio.txt:11.
- Final, “CLASSE-REPROVACAO: ACHADO”, com três bloqueios. x_1_laudo_final.md:5-8.
- **Gatilho não disparou.** A lei exige que o verificador imediatamente anterior também tenha bloqueado. CLAUDE.md:222-225, app/docs/CORTES.md:1150.

**3. Bloqueio 2**

- É um limite operacional a declarar, com falso verde demonstrado fora da premissa de rotas carregadas. O código inclui as rotas no fecho inicial. bin/import_tardio_contra_o_ar.py:206-216.
- A declaração basta para delimitar o uso sob essa premissa. O verde isolado continua insuficiente, inclusive pelo dono carregado anteriormente por outra porta. bin/import_tardio_contra_o_ar.py:215-218.
- A trava está no molde do pouso, identificada como `c2/pouso/base.sh::aquece`. O registro posterior confirma a condição de não abrir merge com processo frio. app/docs/RELATO.md:27351,30843. Implementação da trava [nao verificado].
- O registro dos 500 está na linha 27351 da cópia. O nome que provocou o ImportError [nao verificado].

**4. Redação proposta para bin/import_tardio_contra_o_ar.py:15-17**

```text
POR QUE SO O IMPORT TARDIO: o TOPO do modulo lido tarde pode pedir nome a memoria velha. --lidos-tarde supoe as
rotas ja lidas (so no primeiro pedido). Nao ve processo frio, dono ja lido tarde por outra porta, chamada com
argumento novo, metodo novo em objeto velho nem import montado por texto.
```

Número correto da mensagem: **8**. x_1_laudo_final.md:8.

**5. Prova da cura**

- Nenhum defeito funcional novo identificado nas curas propostas. bin/import_tardio_contra_o_ar.py:15-17, x_5_ensaio.txt:2-5.
- O caso novo prova especificamente a conservação do corpo velho. Eliminado o import do arquivo novo, somente a aresta antiga alcança `telas.tarde`. bin/import_tardio_contra_o_ar.py:208, bin/tests/test_import_tardio_contra_o_ar.sh:53.
- O ensaio fornecido confirma que o código certo passa e o mutante cai. x_5_ensaio.txt:2-5.

**6. DECIDIDO PELA LEI ENTRADA-DE-OBRA (5) — ENCERRA PELA SAÍDA DO ITEM (3).**

A volta está esgotada e existe a conferência manual por elo. CLAUDE.md:231-233,270-281, app/docs/BACKLOG.md:3034.

Ficam na fila as três curas, os nove itens do laudo e a integração futura na montagem. Mantém-se o medidor manual. x_1_laudo_final.md:6-19, x_5_ensaio.txt:12-13. Os quatro itens de `fila.txt` [nao verificado].

## 02/01 07:32 · sessao 975c22b99ede · VINCULAR-UI · sonda · origem=Code

RESUMO: achado | proximo: construir uma fatia com RED no navegador | onde: agenda_edit_dia.html:217

## A. ENTRADA-DE-OBRA

1. **Já faz?** Parcialmente. Os quatro defeitos têm fundamento no código, com uma ressalva no quarto pedido de leitura do defeito (2). `agenda_edit_dia.html:217-227`, `agenda_modal.html:220-279`, `vincular.html:253-282`, `painel_vinculo.html:264`.
2. **Quanto se usa?** Sonda fornecida: 89 dias, 12 pessoas, 130 blocos, 46 dias com dois ou mais blocos. Criações em 30/90/180 dias: 0/2/6 dias, de 0/2/5 pessoas. Dois registros de `aceitar_agenda`. Pessoas efetivamente atingidas pelos defeitos, minutos e dinheiro [nao verificado].
3. **Saída existente?** Sim, a releitura do editor, o aviso da casa e o carregador da gaveta comportam a cura. `agenda_edit_dia.html:217`, `vincular.html:103`, `_drawer_generico.html:13-68`.
4. **Juiz em obra?** Nenhum juiz novo necessário. A cura está na apresentação e no transporte das respostas. Dependências externas vivas [nao verificado]. `CLAUDE.md:273-276`.
5. **Teto proposto:** 70 linhas de produto, 145 de teste, duas voltas. Estimativa de construção [nao verificado]. `CLAUDE.md:277-283`. [nao verificado]

## B/C. Defeitos e mapa da cura

**(1) Horas digitadas — REAL.**

- O botão × chama `removerBlocoAgenda`, que faz DELETE e chama `recarregarModalEditDia`. Esta substitui integralmente o editor. Os dois campos novos nascem vazios. `agenda_edit_dia.html:52-57,88-91,196-227`.
- Contraexemplo: digitar 14:00–18:00, remover o bloco 08:00–12:00. O bloco desaparece junto com as horas digitadas. `agenda_edit_dia.html:210-227`.
- Cura: imediatamente antes de `old.replaceWith`, transferir os dois valores do editor antigo aos campos correspondentes do novo, quando existirem. Cerca de seis linhas. `agenda_edit_dia.html:224-227`.
- Outros leitores: Adicionar, Remover e Colar. Adicionar já limpa os campos após sucesso e antes da releitura, portanto a transferência preservará o vazio. `agenda_edit_dia.html:187-189,211,281`.

**(2) Sessão vencida — REAL em três inserções, parcial na quarta.**

- Ambas as portas GET têm `@login_required`. Um redirecionamento seguido de HTTP 200 passa pela guarda atual. `app/colaboradores/views.py:2545-2546,2765-2766`.
- Abrir agenda: Ver agenda completa → `abrirModalAgenda` → `r.ok` → insere os elementos recebidos no body. Pode inserir login. `painel_vinculo.html:264`, `vincular.html:253-278`.
- Navegar semana: setas → `navegarSemana` → `r.text()` sem conferir status → fecha agenda anterior → insere resposta. Pode substituir a agenda pelo login. `agenda_modal.html:60-66,257-279`.
- Abrir editor: botão do dia → `abrirModalEditDia` → verifica apenas `r.ok` → insere resposta. Pode inserir login. `agenda_modal.html:138,220-244`.
- Reler editor: o login passa por `r.ok`, mas a ausência de `#agenda-edit-modal` provoca erro antes da substituição. **Neste caminho o login já é barrado.** `agenda_edit_dia.html:218-227`.
- Cura: conferir `redirected` nas quatro leituras, antes da inserção ou retirada do modal; em navegar, conferir também `ok` e tratar a rejeição. Reusar “Sem permissão ou sessão vencida”. `vincular.html:103,174,256`, `agenda_modal.html:223,261-264`, `agenda_edit_dia.html:218-225`.
- Outros leitores: `recarregarModalAgenda` chama `navegarSemana` ao concluir a edição do dia. `agenda_edit_dia.html:154-160`, `agenda_modal.html:249-254`. Molde da casa: `_drawer_generico.html:36-38`.

**(3) Erro da pessoa anterior — REAL.**

- Abre A, pede agenda, fecha a gaveta, abre B e chega a falha do GET de A. O sucesso verifica `vinculo !== dono`, mas o `catch` mostra o toast incondicionalmente. `vincular.html:110,138-147,254,261,279-281`.
- Cura: aplicar a mesma verificação de dono antes de mostrar o erro. Se o carregador mudar de lugar pelo item seguinte, usar o número da abertura da gaveta para ambos os caminhos. `_drawer_generico.html:12-24,104-108`.

**(4) Agenda completa fora do Vincular — REAL.**

- Retrato da Folha e Raio-X: pessoa → ficha → O que fazer → Vínculo da escala → Ver agenda completa. O último clique encontra função indefinida. `_retrato_lista.html:61`, `_retrato_raiox.html:68-70`, `_retrato_o_que_fazer.html:66-85`.
- Gestão da Folha: mesmo caminho pela ficha, nas duas cascas quando autorizado. `_gestao_lista.html:36`, `_gestao_colunas.html:18`, `test_ui_vinculo_mostra_calendario.py:433-441`.
- Lista de Colaboradores e ficha aberta por Postos: também alcançam O que fazer quando existe retrato com essa porta. Mesmo erro. `_lista_tabela.html:17`, `painel_posto.html:70`, `painel_colaborador.html:47`.
- Existe ainda o endereço do painel no push de desligamento. A URL direta entrega um fragmento sem casca. O service worker desta cópia abre `/` ou focaliza janela existente. `app/colaboradores/services/desligamento.py:292-294`, `app/colaboradores/views.py:393`, `sw.js:102-108`. Outros consumidores do push [nao verificado].
- **Cura preferida:** mover a única implementação de `abrirModalAgenda` para `_drawer_generico.html`, carregado pelas duas cascas, usando `numeroAberturaDrawer` para aposentar respostas antigas. `vincular.html:253-282`, `base.html:406`, `base_app.html:154`.
- Colocá-la no script do painel exigiria ativação explícita nas gavetas comuns. Vincular já ativa scripts na abertura e nos blocos relidos. O script atual do painel fica depois da raiz, fora da releitura por filhos. `painel_vinculo.html:271-299`, `vincular.html:106,127,174-184`, `_drawer_generico.html:40-55`.
- Conferir também Esc nas novas hospedeiras: a gaveta genérica fecha antes dos listeners dos modais. Vincular possui tratamento próprio em captura. `_drawer_generico.html:139-146`, `vincular.html:242-250`.

## D. Testes [nao verificado]

- `test_vincular_gaveta.py:42-52,148-170,247-254` já cobre adicionar, falhar releitura, remover, colar, Esc, aceite e editor direto na Folha.
- `test_vincular_linha.py:50-97` cobre medidas, ordenação, mouse e teclado, com resposta de painel simulada no teste de clique. [nao verificado]
- Molde principal: `NavegadorComDelete`, `navegar`, `esperar`, `confere`, portas reais e entrega controlada. `test_vincular_gaveta.py:172-201`, `navegador_com_portas.py:139-174`.

| RED novo | Antes → depois | Estimativa |
|---|---|---:|
| (1) Estender CAMADAS | Digitar, remover, aguardar editor novo, conferir horas, clicar Adicionar, conferir bloco e campos vazios. `test_vincular_gaveta.py:153-156` | 15 linhas |
| (2) Quatro leituras | Expirar sessão antes de cada GET; conferir aviso, ausência de login inserido e conservação do modal anterior. Molde de logout em `test_vincular_gaveta.py:229-241`; para releitura, expirar após escrita bem-sucedida. | 50 linhas |
| (3) Erro atrasado | Reter GET de A com erro, fechar A, abrir B, liberar A; toast indevido → ausência do toast. Controle positivo com erro de B. `test_vincular_gaveta.py:216-220` | 25 linhas |
| (4) Gaveta comum | Abrir painel pela Folha, clicar Ver agenda completa, navegar semana, abrir dia e fechar por camadas; antes erro JS, depois agenda correta. `test_vincular_gaveta.py:166-170`, `test_ui_vinculo_mostra_calendario.py:388-441` | 35 linhas |

## E. Sobreposição e selos

- Se adotada a cura compartilhada, `_drawer_generico.html` cruza a PILULA-UMA-MEDIDA, peça da ficha e gaveta da ausência. `app/docs/CORTES.md:4854-4855,5030-5032`. Diferenças ainda em construção [nao verificado].
- Censo fechado dos carregadores em `test_ui_vinculo_mostra_calendario.py:464-481`. Acusa mudança na lista de arquivos que chamam a rota do painel.
- Guardas de texto em `test_agenda_modal.py:50-60`, `test_agenda_edit_dia.py:36-64`, `test_retrato_porta_pelo_motivo.py:269-282` e `test_ui_painel_mostra_o_app.py:127-133`. Preservar seus contratos.
- Selos de sítio de `_agdToMin` e da condição do posto em `app/core/juizes.py:934-937`. Falha inevitável desses selos com a cura proposta [nao verificado].

## F. Perguntas de lei

**0.** Cura de comportamento da interface pelas portas existentes. `CLAUDE.md:197-204,273-280`.

## 02/01 07:30 · sessao 41d194204124 · TEXTO-CRU-EM-COMANDO · sonda · origem=Code

RESUMO: achado | proximo: construtor c79 | onde: app/templates/inteligencia/index.html:313

### A. ENTRADA-DE-OBRA

1. **Já faz?** Parcialmente. Existe escape único, mas faltam aplicações nas duas telas indicadas. `app/static/js/hasner-ui.js:81`.
2. **Quanto afeta?** Pela sonda fornecida, 0 de 1.318 valores cadastrais examinados contêm sinal de marcação. Dias, minutos e impacto financeiro [nao verificado].
3. **Saída existente?** Sim, reutilizar `hxEsc` e `textContent`. `app/static/js/hasner-ui.js:81`, `CLAUDE.md:269`.
4. **Juiz em obra?** A correção de apresentação dispensa juiz novo. Dependência de outra obra viva [nao verificado]. `CLAUDE.md:273`.
5. **Apetite.** Manter o teto do anexo x_1, 45 linhas de produto, 90 de teste, uma fatia, duas voltas. [nao verificado]

### B. Conferência do saldo

- **(1) Real.** Os dois botões chamam `abrirMapaGeo`. Colaborador e posto vêm do cadastro vinculado. `app/templates/chamados/fio_colaborador.html:120,130,318,328`; `app/chamados/views.py:825`.
- **(2) Real.** Abertura, busca, paginação e modal financeiro convergem em `renderizarModal`. `app/templates/inteligencia/index.html:282,296,327,328,370`.
- Cadastro de origem da Inteligência inclui colaborador, empresa, posto e descrição de transporte. `app/inteligencia/views.py:242,314,469`.
- Responsáveis pela gravação são os editores autorizados dos respectivos cadastros, conforme anexo x_1. Permissões efetivas [nao verificado].
- **(3) Real.** O `?.` antecede a definição de `hxEsc`, e a TV importa esse arquivo. `app/static/js/hasner-ui.js:66,87`; `app/templates/core/painel_tv.html:7`. Execução em Chrome 57 [nao verificado].
- **(4) Divergência do saldo.** Nesta cópia, o desenho está na linha 339 e o agendamento na 343. Antecipá-lo é melhoria de recuperação diante de falha durante a inicialização. `app/templates/core/painel_tv.html:339-343`.
- **(5) Real.** O teste desenha artificialmente o posto após a carga. `app/core/tests/test_smoke_texto_cru.py:17,47-48`.

### C. Censo das tabelas montadas por script

Seis modelos encontrados na busca por construção de `tr`, `td` e `insertCell`.

**Números ou texto fixo**

- `app/templates/escala/folga_calendario_editar.html:173-180` — semanas, dias e seleção.
- `app/templates/escala/wizard_tipo_escala.html:247,413-429` — dias fixos e semanas numeradas.

**Texto variável**

- `app/templates/escala/plano_folgas.html:168-185` — diferenças e usuário, com `textContent`.
- `app/templates/core/config/usuarios_ad.html:360-371` — empresa e setor escapados, famílias fixas definidas em `app/core/views_usuarios.py:138`.
- `app/templates/relatorios/espelho_lote.html:100-103` — colaborador e empresa com `hxEsc`.
- `app/templates/inteligencia/index.html:303-320` — cabeçalho escapado, células pendentes.

Censo além das construções explícitas de tabela [nao verificado].

### D. Mapa da cura

- `app/templates/chamados/fio_colaborador.html:318,328` — aplicar `hxEsc` aos textos apresentados no subtítulo e no balão.
- `app/templates/inteligencia/index.html:313` — normalizar a célula com `hxEsc` uma vez, preservando o travessão e o link construído pela tela.
- `[nao verificado]` Marcação deliberada não foi encontrada nos produtores examinados. As 18 tabelas KPI e duas financeiras retornam dados, números, datas e valores formatados. `app/inteligencia/views.py:242-420,465-487`.
- `app/static/js/hasner-ui.js:66` — substituir encadeamento opcional por verificação convencional de existência.
- `app/templates/core/painel_tv.html:343` — antecipar o agendamento para antes da linha 339.
- `app/core/tests/test_contract_template_bem_formado.py:127,200` — declarar o alcance da guarda. Ela reconhece padrões textuais por linha, sem demonstrar o fluxo completo dos valores.

### E. Testes e custo [nao verificado]

Estimativas de linhas adicionais [nao verificado].

| Caso | Molde existente | Linhas |
|---|---|---:|
| Mapa, ambos os nomes literais | `app/core/tests/test_smoke_texto_cru.py:17,32` | 25 |
| Modal, células com e sem link | Mesmo molde | 15 |
| Compatibilidade sintática da TV | `app/core/tests/test_contract_template_bem_formado.py:224` | 8 |
| TV com posto gravado antes do GET, sem redesenho artificial | `app/core/tests/test_smoke_chromium.py:248` | 18 |
| Inicialização e agendamento da recarga | `app/core/tests/test_smoke_texto_cru.py:47` | 8 |
| Alcance documentado da guarda | `app/core/tests/test_contract_template_bem_formado.py:206` | 4 |

**Total estimado:** 12 linhas de produto e 78 de teste [nao verificado]. Cabe no teto do anexo x_1. [nao verificado]

Arquivos simultaneamente alterados por outra obra viva [nao verificado]. Testes executados [nao verificado]. [nao verificado]

### F. Perguntas de lei

**0.** A regra de apresentação já está escrita em `app/core/tests/test_contract_template_bem_formado.py:115` e o rito em `CLAUDE.md:197-206`.

## 02/01 07:27 · sessao d4b9817c5350 · TEXTO-CRU-EM-COMANDO · sonda · origem=Code

RESUMO: achado | proximo: conferir a cópia em leitura | onde: [nao verificado]

- **A.** A sonda informa zero nomes com sinal de marcação em todos os sete campos examinados. [nao verificado na cópia]
- **B–E.** A confirmação dos trechos, cadastros, permissões, cobertura da guarda e testes depende da leitura do código. [nao verificado] [nao verificado]
- **F.** Número de perguntas de lei pendente de conferência da `CLAUDE.md`. [nao verificado]

## 02/01 07:26 · sessao 20ae8e31c5b6 · TEXTO-CRU-EM-COMANDO · sonda · origem=Code

RESUMO: achado | proximo: conferir os itens de padronização | onde: app/templates/chamados/fio_colaborador.html:318 [nao verificado]

A sonda fornecida registra **0 ocorrências de sinais de marcação em 1.318 registros de cadastro**. [nao verificado]

A conferência do código desta cópia, dos chamadores, das permissões de cadastro e dos testes permanece pendente. [nao verificado] [nao verificado]

## 02/01 07:23 · sessao 66593ed667fc · ENTRADA-LOTE97-0201 · leitura · origem=Code

RESUMO: achado | proximo: nenhuma obra independente | onde: app/docs/CORTES.md:2589

**ENTRADA-LOTE97-0201 — 02/01/2027**

As 11 linhas continuam identificáveis no BACKLOG, com numeração deslocada na cópia. O hash não pôde ser confirmado, pois a cópia não contém `.git` [nao verificado]. O anexo foi lido pelo texto fornecido. Os logs não estavam disponíveis. Uma janela de leitura de um explorador excedeu o limite em 29 linhas.

Pela ENTRADA-DE-OBRA, caso sem dano demonstrado não abre obra independente. Aplicam-se a origem, o juiz único, a medição real e o escritor único. `CLAUDE.md:255-283`, `LEIS.md:59-65`.

## Leitura das 11 linhas

**3089 — Gaveta do posto (HEAD 3084).** JA FAZ. Gaveta compartilhada, equipe, semana, busca e gravação atômica. A troca passou também a levar o vínculo ao posto novo a partir de amanhã. `app/colaboradores/views.py:715-850`, `app/colaboradores/services/vinculo.py:1238`. A: 25/12, 19:27, 216 postos e 553 pessoas conferidos, conforme BACKLOG:3084. Erro atual [nao verificado]. B: Q1.
- Restam as extensões por período, desfazer, casos, histórico e celular. ESPERA PALAVRA, sem data de liberação. Cruzam a gaveta de Postos, PILULA-UMA-MEDIDA e GESTAO-DE-CAMPO-CELULAR. Teto original duas voltas, nenhuma nova. `CORTES.md:2082-2095,5113-5124`.
- Os 71 casos anteriores de divergência ficha/escala têm tratamento próprio, com lista fechada e autorização `!` para gravar. Medida de 30/12, 22:08, 18 com diferença de feriado/localidade, dinheiro [nao medido]. `CORTES.md:4455-4467`.

**3094 — Pílula HE (HEAD 3089).** JA FAZ. Pílula única, linhas por empresa/competência, travessão quando falta retrato. A: 25/12, 20:00, responde 1.686, soma correta 1.686. `BACKLOG.md:3089`, `app/templates/chamados/painel_gestao.html:126-137`, `app/ponto/services/gestao_he.py:502-562`. B: Q2.
- Cabeçalho cortado já curado. Retirar a pílula pertence à F5 e espera palavra. Teto original uma volta. `BACKLOG.md:3091`, `CORTES.md:2110-2111,4055,4884`.

**3097 — Resolver leitura (HEAD 3092).** JA FAZ, absorvida pela F4/F5. A: 25/12, 23:20, 2.449 para resolver e 3.596 para cobrar, iguais à Central. `BACKLOG.md:3092`, `app/chamados/services/resolver.py:42-103,208-220`. B: Q3. Cruza F5 e PIRAMIDE, pelos juízes de chamados e turnos.
- A abertura para DP/Supervisão ainda espera a palavra para pousar. Teto dessa porta uma volta, nenhuma nova por esta entrada. `app/colaboradores/mixins.py:368-371`, `CORTES.md:3907-3919`.

**3098 — Resolver gaveta (HEAD 3093).** JA FAZ as decisões pelas portas existentes e o avanço à próxima pessoa. `app/chamados/views_resolver.py:531-620,681-740`. A: permanecem dois pontos aceitos de HE. Exemplo hipotético, 16/12 às 10h, retrato muda de 122 para 137 minutos entre leitura e trava. A foto pode guardar 122, a leitura dentro da trava obteria 137. Ocorrência real [nao verificado]. Quando o dia desaparece, a recusa informa o dia e ainda falta o motivo específico. `app/chamados/services/resolver_he.py:101-165`.
- Medida de 25/12, 23:30, 5.337 casos. Impacto dos dois pontos [nao medido]. A foto da decisão não determina o pagamento. B: Q3/Q4. Cruzam F5, `app/ponto/portas/he.py` e fechamento. ESPERA PALAVRA, zero novas voltas. `CORTES.md:2216,2585-2591`, `app/ponto/models.py:1357-1386`.

**3101 — Tabela pronta F2 (HEAD 3096).** JA FAZ. Identidades, chave composta da HE, escritor único, reconstrução e leitura pela F4. A: 27/12, 17:39, 7.739 casos iguais à fonte viva. `BACKLOG.md:3096`, `app/chamados/models.py:5652-5708`, `app/chamados/services/lista_resolver_lavrada.py:138-205,420-475`. B: Q3. Cruza F5. Teto histórico duas voltas por fatia, migration `0063_lista_resolver.py` já entregue. `CORTES.md:2730-2743`.

**3102 — Avisos F3 (HEAD 3097).** FECHAR. A: exemplo sintético, 29/12, batida externa às 10:05 resolve um caso. A tabela pode mostrar 1 até 10:14, quando passa a 0, conforme a regra aprovada. Atos da Resolver atualizam na hora. Após 25 minutos de atraso, leitura viva. `app/config/crons.py:434`, `app/chamados/services/resolver_lavrado.py:20-27,122-150`.
- Encerrada em 29/12, 01:28, custo de 787 linhas. Demora efetivamente sofrida [nao medido]. B: Q3/Q6. Cruza F5. Zero voltas. Só reabre com reclamação real ou demora medida. Os dez dias identificados na leitura dos botões já tiveram saída LISTA AO DP. `CORTES.md:3675-3685,3712-3721`.

**3112 — Supervisores (HEAD 3107).** JA FAZ, absorvida pelos três quadros e pela conta de campo própria. A: 26/12, 03:34, 216 postos conferidos, 211 sem supervisor. `BACKLOG.md:3107`, `app/templates/core/partials/_supervisores_quadros.html:31-59`, `app/colaboradores/services/estrutura.py:465-484`. B: Q5. Teto original duas voltas.
- Gerência pelo endereço antigo no celular segue registrada. Cruza GESTAO-DE-CAMPO-CELULAR. ESPERA PALAVRA, sem data para construir. `CORTES.md:2166-2167,3983-3999`.

**3115 — Página única (HEAD 3110).** JA FAZ. As abas saíram. Com gente e Em turno agora foram retirados por decisão posterior. A: a ausência dessas duas peças é autorizada. Erro atual [nao verificado]. Impacto original, 26/12, 216 postos e zero minutos. `CORTES.md:2376,3989-3999`. B: Q5.
- Cobertura temporária de supervisor com devolução automática segue sem construir. ESPERA PALAVRA, sem prazo. Cruza gestão de campo, `app/core/views_supervisao_campo.py` e o escritor de supervisão. Teto novo [nao verificado]. `CORTES.md:2376`.

**3116 — Página única F2 (HEAD 3111).** JA FAZ, absorvida pela F3. A: teste escrito para 23/12, 18h, duas transferências enquanto a leitura está presa. O Dia a dia recebe mais dois atos, como deve. `app/core/tests/test_smoke_supervisao_campo.py:690-728`. Produção [nao medido]. B: Q5/Q6. Teto original duas voltas mais uma, já encerrado. `CORTES.md:2780,3000,3997`.

**3118 — Página única F4 (HEAD 3113).** JA FAZ os três pontos.
- Férias: teste de 29/12, 12h local, três pessoas em férias aparecem sem Habilitar. `app/core/views_supervisao_campo.py:74-85`, `app/core/tests/test_supervisao_campo.py:804-828`.
- Clique tardio: teste de 23/12, 18h, Vincular 1 deixa zero postos livres naquele lado e nenhum pedido indevido. Destinatário desaparecido deixa zero postos no quadro central e botões desabilitados. `app/core/tests/test_smoke_supervisao_campo.py:540-593`.
- A fila posterior foi fechada em 01/01. Medida de 31/12, 12:43, um usuário em 30 dias, 57 cliques próximos, 35/36 postos com o dono gravado. Dano [nao medido]. B: Q5/Q6. Zero voltas novas. `BACKLOG.md:3615`.

**3122 — Gaveta carrega uma vez (HEAD 3117).** JA FAZ. A: antes três GET, agora um por abertura/releitura, conforme teste escrito. Dia, hora e pessoas da ocorrência original [nao verificado]. Pouso 27/12, 14:05. `app/templates/core/_drawer_generico.html:32-57`, `app/core/tests/test_smoke_gaveta_carrega_uma_vez.py:141-214`, `BACKLOG.md:3117`. B: Q6.
- Quatro sobras de manutenção registradas, sem dano provado. A espera visual comum também está registrada sem construir. Cruza PILULA-UMA-MEDIDA e F5 pela moldura compartilhada. Zero voltas novas. `BACKLOG.md:3118`, `CORTES.md:2721,5069`.

## Sondas somente leitura — propostas, sem execução

`N(P)` abaixo representa a contagem de pessoas distintas e pares pessoa/dia distintos. Janeiro fica limitado aos dados já existentes. Para competência de folha, usar `janela_competencia(empresa,mes,ano)`, cuja janela pode variar por empresa. `app/folha/export.py:51-55`.

- **Q1 — Atos da gaveta.** Para cada mês civil `[a,b)`, `N(HistoricoVinculo.objects.filter(data__gte=a,data__lt=b,motivo__in=('vinculo','desvinculo')).values_list('colaborador_id','data'))`. Mede atos registrados, não falhas de tela. `app/colaboradores/models.py:550-586`, `app/colaboradores/views.py:840-878`.
- **Q2 — HE.** `G = ponto.services.gestao_he`. Obter `G.pendentes_na_central(empresas_visiveis(),date(2027,1,2))['atalhos']`. Para cada recorte 12/2026 e 01/2027 com retrato, chamar `G.itens_sem_decisao(e,mes,ano,limite=int(e.limite_decisao_he_min or 0),so_acima=False,leitura_curta=True)`. Cada retorno é `colab:dia:minutos`. Aplicar `N` aos dois primeiros campos e somar minutos por competência. `app/ponto/services/gestao_he.py:412-466,490-562`, `app/colaboradores/models.py:83`, `app/colaboradores/queries.py:83-92`.
- **Q3 — Resolver, tabela e divergências.** Usando `L = chamados.services.lista_resolver_lavrada`, `t=timezone.now()`, construir as duas leituras e comparar pela chave verdadeira.

```python
F = {L.chave_caso(r): r for lote in L.fonte_lista_resolver(agora=t)
     for c in lote for r in [L._linha(c,t)]}
V = {L.chave_caso(r): r for r in CasoResolverLavrado.objects.all()}
K = {k for k in F.keys() | V.keys()
     if k not in F or k not in V or any(L._campos_divergentes(F[k],V[k]))}
```

Para cada competência, aplicar `N` sobre `(r.colaborador_id,r.dia)` de `F` e sobre as linhas das chaves `K` em ambos os lados, filtrando `competencia_ano,competencia_mes`. Somar `minutos_he` de cada lado. Mede divergência presente. `app/chamados/models.py:5652-5679`, `app/chamados/services/lista_resolver_lavrada.py:138-205`.

- **Q4 — Decisões HE expostas.** Para empresa e competência, `ini,fim=janela_fechamento(mes,ano,e)` e `N(DecisaoHE.objects.filter(origem='admin',colaborador__empresa=e,data__range=(ini,fim)).values_list('colaborador_id','data'))`. Considera a empresa atual. A corrida durante a trava não é recuperável desse modelo [nao medido]. `app/ponto/models.py:1380-1395`, `app/ponto/janelas.py:66`.
- **Q5 — Supervisores.** Para cada mês, consultar `LogAuditoria.objects.filter(modelo='PostoSupervisor',criado_em__date__gte=a,criado_em__date__lt=b).values_list('valor_antes','valor_depois','criado_em__date')`. Aplicar `N` aos IDs `supervisor` dos dois JSON, excluindo nulos. Para férias, obter `S={c['dono'].pk for c in supervisores(postos_e_donos(),com_situacao=False)}` e, por dia `d`, consultar `ferias_na_janela(d,d,colaborador_ids=S).values_list('periodo_aquisitivo__colaborador_id',flat=True)`. Aplicar `N` aos pares `(id,d)`. Mede supervisores atuais e atos registrados. `app/core/models.py:349-371`, `app/colaboradores/services/estrutura.py:411-425`, `app/core/views_supervisao_campo.py:24-85`, `app/ferias/services.py:49-57`.
- **Q6 — Corridas de interface.** Consulta histórica de GET, clique e estado do DOM indisponível no modelo de auditoria. Sonda mínima em navegador, registrar abertura, pessoa, dia exibido, hora e quantidade de GET/atos, contar pares afetados por mês. `app/core/models.py:349-375`. Resultado [nao medido].

## Fecho

| BACKLOG (anexo) | Item | Saída | Motivo | Prova |
|---|---|---|---|---|
| 3089 | Gaveta e lote | JA FAZ | Porta compartilhada e transação única | `colaboradores/views.py:796` |
| 3089 | Extensões | ESPERA PALAVRA | Desenho depende de Ronald | `CORTES.md:2093` |
| 3089 | Lista anterior de vínculos | ESPERA ! | Gravação dos 71 exige autorização | `CORTES.md:4460` |
| 3094 | Pílula | JA FAZ | Uma conta e um total | `gestao_he.py:502` |
| 3094 | Retirada | ESPERA PALAVRA | Limpeza condicionada à aprovação | `CORTES.md:4055` |
| 3097 | Resolver | JA FAZ | Leitura absorvida pela F4 | `views_resolver.py:433` |
| 3097 | Porta ampliada | ESPERA PALAVRA | Pouso condicionado ao teste de Ronald | `CORTES.md:3911` | [nao verificado]
| 3098 | Decisões | JA FAZ | Usa as portas existentes | `views_resolver.py:681` |
| 3098 | Dois pontos HE | ESPERA PALAVRA | Aceitos expressamente e registrados | `CORTES.md:2589` |
| 3101 | Projeção | JA FAZ | Escritor e leitor implantados | `lista_resolver_lavrada.py:420` |
| 3102 | Avisos externos | FECHAR | Relógio mantido por corte | `CORTES.md:3675` |
| 3102 | Conferência dos botões | FATIA DE CENTRAL-DE-ACAO-LISTA-F5 | Pertence à dona dos atos | `CORTES.md:3681` |
| 3112 | Quadros | JA FAZ | F3 substituiu o desenho | `CORTES.md:3983` |
| 3112 | Celular | ESPERA PALAVRA | Extensão registrada | `CORTES.md:2166` |
| 3115 | Página | JA FAZ | Desenho atual autorizado | `CORTES.md:3999` |
| 3115 | Cobertura temporária | ESPERA PALAVRA | Registro sem construir | `CORTES.md:2376` |
| 3116 | Dia a dia | JA FAZ | F3 absorveu a cura | `test_smoke_supervisao_campo.py:690` |
| 3118 | Três defeitos | JA FAZ | Guardas e agendamento presentes | `test_smoke_supervisao_campo.py:540` |
| 3118 | Fila posterior | FECHAR | Sem dano medido | `BACKLOG.md:3615` |
| 3122 | Carregamento | JA FAZ | Processamento único | `_drawer_generico.html:52` |
| 3122 | Espera visual | ESPERA PALAVRA | Registro sem construção | `CORTES.md:2721` |

**Perguntas ao Ronald**, cada uma limitada ao respectivo corte:

- Autoriza desenhar as extensões da gaveta do posto? `CORTES.md:2093`
- Autoriza pousar a ampliação da porta Resolver e preparar a retirada da HE? `CORTES.md:3911-3913,4055`
- Autoriza reabrir os dois pontos aceitos de HE? `CORTES.md:2589`
- Autoriza a gestão dos supervisores pelo celular? `CORTES.md:2166`
- Autoriza desenhar a cobertura temporária dos supervisores? `CORTES.md:2376`
- Autoriza incluir a espera visual da gaveta comum? `CORTES.md:2721`

**Nenhum pedido de construtor independente abre.** As sobras têm dona, corte de espera ou fechamento por ausência de dano demonstrado. `CLAUDE.md:255-283`.

_3545 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
