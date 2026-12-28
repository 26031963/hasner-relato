# CODEX-ESTADO

> Ultima resposta processada: **27/12/2026 21:33** · publicado em **27/12/2026 21:33** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 27/12 21:33 · sessao 688dd8e08d36 · - · - · origem=Ronald (tmux)

Conferência de leitura concluída, sem alteração de arquivos.

- **Link:** utilizar a rota existente, sem contador, com retorno pelos filtros efetivos publicados nos parciais da Central e pelo envelope de navegação da casa. Preservar o envelope durante as trocas da lista. `app/chamados/urls.py:31`, `app/templates/chamados/partials/_lista_resumo.html:4`, `app/core/templatetags/nav_extras.py:60-103`, `app/chamados/views_resolver.py:118-121,196-200`.
- **Conversa:** POST próprio, sob a guarda da Resolver, restrito ao chamado selecionado. O GET do modal Central marca todas as mensagens do colaborador, portanto não serve à Resolver. Existem também GETs que marcam pelo lado do colaborador na API e na porta individual. `app/chamados/views.py:985-996,1246-1255`, `app/api/views.py:960-1032`, `app/chamados/services/nota.py:126-133`.
- **Telefone:** usar diretamente o telefone cadastrado, seguindo o link `tel:` da Central. Sem telefone, omitir o link. `app/colaboradores/models.py:339`, `app/templates/chamados/partials/_lista_chamados.html:57`.
- **Avisos:** os sinais atuais cobrem os atos sobre perguntas, disputas, chamados e batidas. A nota tem tipo de aviso declarado, mas falta produtor nesta cópia. Acrescentar as portas da F5 ao reconhecimento de origem e cobrir as escritas em lote que não disparam sinais. `app/chamados/signals.py:413-489`, `app/chamados/models.py:5735`, `app/chamados/services/lista_resolver_lavrada.py:280-319`.
- **Frescor:** reaproveitar a diferença devolvida pelo servidor e a reconciliação futura da F4. O escritor da tabela exige transação própria, portanto fica fora do clique. `app/templates/chamados/partials/_js_resolver.html:398-498,573-600`, `app/chamados/services/lista_resolver_lavrada.py:383-436`.

Os resultados detalhados, referências aos testes e REDs correspondentes foram enviados à consolidação. Os blocos 3 e 4 da F4 permanecem [nao verificado]. [nao verificado]

## 27/12 21:33 · sessao 14a6ad98230c · - · - · origem=Ronald (tmux)

Validação em lote e validação integral da disputa têm guardas, universos e critérios distintos. Podem compartilhar o executor mecânico, conservando os leitores e as portas existentes (`app/chamados/views_cobrar.py:159-244,370-424`, `app/chamados/services/validacao.py:1212-1300`).

O cuidado adicional é o par de intervalo. A porta pode validar automaticamente a irmã, mas sua trava estrutural não identifica alterações no conteúdo da resposta. A confirmação precisa abranger as duas respostas quando ambas forem atingidas pelo ato, com releitura sob trava e recusa explícita se o alcance confirmado mudou (`app/chamados/services/materializacao.py:198-255,2388-2443`, `app/chamados/services/validacao.py:662-710`).

Os sete atos de Mais e suas permissões, ofertas, recusas, devolutivas, leitores e REDs foram enviados ao agente principal. Nenhum arquivo foi criado, editado ou apagado. Resultados de execução e comportamento futuro da F4 permanecem [nao verificado].

## 27/12 21:33 · sessao 8e90e2f0f497 · ESMERIL-DA-FABRICA · verificador · origem=Code

RESUMO: bloqueia 5 | fila 1 | commit 6beac8929e55caa924934395091ab3504aedbd94 | proximo: Ronald decidir o destino da obra | onde: bin/acorda.py:444

### Os sete bloqueios anteriores

1. **B19 — fechado na origem.** Releitura depois da exclusão dos escritores e da consulta à unidade, com fotografia da espera protegida. `bin/acorda.py:554-571; bin/rc_sem_colher.py:1028-1033`
2. **B20 — fechado na origem.** A confirmação do PID agora é lida depois da sondagem da trava. `bin/acorda.py:627-634`
3. **B18/B21 — cura parcial.** As listas independentes voltaram, mas consumo anteriormente confirmado pode voltar à lista. Bloqueio C abaixo. `bin/rc_sem_colher.py:482-486,1051-1068`
4. **B22 — fechado na origem.** Recibo histórico válido permite publicar novo plano legado. `bin/rc_sem_colher.py:507-527`
5. **B23 — fechado quanto à recusa 71.** Resta a impossibilidade de nova autorização após a divergência. Bloqueio D. `bin/acorda.py:470-471,536-542,579-581`
6. **B24 — cura parcial.** O ERRO respondido tem teto. A ausência persistente de resposta escapa dele. Bloqueio A. `bin/acorda.py:434-442,558-591`
7. **B25 — cura parcial.** Conserva a lease enquanto a unidade vive, mas pode conservá-la indefinidamente depois do término. Bloqueio B. `bin/acorda.py:444-451`

### Cinco bloqueios da segunda volta

- **A. GO sem resposta.** Relé publica INDEFINIDO, bloqueia em `readline` e conserva a trava. A recuperação encontra o lançador ocupado e pula o teto; o juiz continua calando o gatilho. B24 falharia com executor que permanece sem responder. `bin/acorda.py:434-442,558-591; bin/codex_admissao.py:286-301; bin/rc_sem_colher.py:515-523`
- **B. Vaga presa.** Após RC, registro ilegível, estado derivado `divergencia` ou consulta systemd inconclusiva impedem para sempre a saída do laço, enquanto persistirem. Escritura incompleta tem produtor real. O titular aguarda EOF conservando a lease. Registro ilegível gera aviso global; divergência gera recibo; consulta inconclusiva gera apenas stderr. B25 falharia exigindo destino finito nesses três casos. `bin/acorda.py:362-379,444-451,528-530,558-574; bin/tentativa.py:32-41; bin/codex_admissao.py:301-306`
- **C. Verde consumido reaparece.** Volta verde, sucessor confirmado, outra tentativa corrompe o registro, diagnóstico colhido por V6. `_volta_valida` invalida também o consumo histórico e o antigo `r.rc` volta à lista. B18+B13 falhariam exigindo que apenas o diagnóstico novo acordasse a sessão. `bin/rc_sem_colher.py:276-278,482-491,628-638; bin/tentativa.py:32-41`
- **D. Nova autorização impossível após recusa.** B23 produz divergência 71 sem `resultado`. A sessão publica nova autorização para a mesma etapa. O despachante recusa pela reserva antiga sem resultado, enquanto o juiz considera o novo gatilho utilizável. B23 seguido de nova autorização falharia. `bin/acorda.py:536-542,579-581; bin/rc_sem_colher.py:515-523; bin/colher_rc.py:106-134`
- **E. Vermelho pode perder a evidência na espera.** A volta publica vermelho; antes da consulta, o construtor publica outro `.rc` mais recente na mesma obra. O juiz escolhe somente o último, inclusive depois da marca V6 dele. B14 falharia exigindo a evidência da volta nesse ordenamento. `bin/acorda.py:612-622; bin/codex_pergunta.sh:869-880; bin/rc_sem_colher.py:276-278,628-638`

### Demais perguntas

- **Caso de origem:** nominalmente correto. C permite acordada pelo verde já consumido; E permite silêncio sobre o vermelho. `bin/tests/test_acorda.sh:996-1018`
- **Uma vez só:** exclusão global, reserva durável e trava de abertura protegem contra duplicação na mesma autorização. Quedas recuperáveis cobertas; A e D deixam passos sem abertura. `bin/acorda.py:463-485,535-546,627-645`
- **Registro ilegível:** legado independente e antecedente continuam despacháveis. Recibos registrados antes consumidos podem retornar; diagnóstico V6 é separado. `bin/acorda.py:665-680; bin/rc_sem_colher.py:373-378,482-491,1055-1064`
- **Legados e travas:** caminho legado preservado, sujeito à vaga retida em B. A ordem inversa entre abertura e `lanca.lock` não demonstrou deadlock, pois a sondagem da abertura sob a trava global é não bloqueante. `bin/acorda.py:353-359,465-468,558,669-680`
- **Proibidos:** diff restrito aos três arquivos de código e quatro selos. Cron existente, unidade transitória e juízes existentes. Wrapper, Stop, tentativa e suite fora das alterações. Acesso efetivo da construção à árvore viva [nao verificado]. `x_1_diff.patch; app/config/crons.py:363; bin/tentativa.py:154-162`

### Selos e fila

- B18, B19, B19_espera, B20, B21, B22, B23, B24 e B25 apresentam RED pelo motivo contratado. B21 substitui predicados de listas por dublês; B24 injeta ERRO respondido; B25 simula unidade que termina e responde à consulta. `x_8_red_por_caso.txt:1-9; bin/tests/test_acorda.sh:1504-1535,1582-1638`
- Seis selos completos verdes e 28 defeitos plantados apanhados, conforme dado fornecido. `x_6_selos_na_vm.txt:1-6; x_7_defeitos.txt:26-53`
- **Fila 1 — destino: selos.** Dependência da velocidade permanece em B13/B14_espera, B23 e B25, com cortes temporais e prazos reais. `bin/tests/test_acorda.sh:1304-1310,1426-1431,1575,1625`

**Portão encerrado com bloqueio**, pelo princípio de regressão, entrega obrigatória incompleta e dúvida material. `CLAUDE.md:166-171`

## 27/12 21:33 · sessao 7a03bd671f81 · CENTRAL-DE-ACAO-LISTA-F4 · construtor · origem=Code

RESUMO: achado | proximo: Code executar os REDs e plantar os mutantes | onde: app/chamados/tests/test_resolver_lavrado.py:63

## Decisões implementadas

| Decisão | Onde |
|---|---|
| D-1 | Adaptação da fotografia e reutilização dos filtros e contadores. `app/chamados/services/resolver_lavrado.py:102–169` |
| D-2 | Identidade composta nos contados da lista e compatibilidade com a chave visual do calendário. `app/chamados/services/resolver.py:225,308–311` |
| D-3, D-26 | Escolha da fonte na entrada da lista. A gaveta conserva `da_pessoa`. `app/chamados/views_resolver.py:263,328–341` |
| D-4 | Disponibilidade e atualização dos recortes de HE pela autoridade existente. `app/chamados/services/resolver_lavrado.py:68–99` |
| D-6, D-7 | União dos alcances pendentes e montagem global compartilhada, antes dos filtros. `app/chamados/services/resolver_lavrado.py:34–61,156–169` |
| D-13 | Validade por pedido e transação `REPEATABLE READ, READ ONLY`. `app/chamados/services/resolver_lavrado.py:19–26,147–155`, `app/chamados/views_resolver.py:243–251` |
| D-14 | Origem e geração no marco assinado. `app/chamados/views_resolver.py:86–107,265–284` |
| D-16 | Recuperação da resposta composta e conferência do instante. `app/chamados/services/resolver_lavrado.py:127–145` |
| D-27, D-28 | Horário integral, indicação de leitura viva, aviso de reinício e atualização parcial por seletor de ID. `app/templates/chamados/resolver.html:27–30`, `app/templates/chamados/partials/_js_resolver.html:155` |
| D-29 | Exclusão da HE antes da contagem e retirada da pílula sem permissão. `app/chamados/services/resolver_lavrado.py:72–73`, `app/chamados/views_resolver.py:219–236` |
| D-30 | Imports de `ponto` locais às funções. `app/chamados/services/resolver_lavrado.py:69,174` |

## REDs escritos

Falhas previstas na BASE por leitura estática. Execução e morte dos mutantes **[nao verificado]**.

Todas as referências `T` abaixo correspondem a `app/chamados/tests/test_resolver_lavrado.py`.

| RED | Asserção que deve cair na BASE | Teste | [nao verificado]
|---|---|---|
| 37 | Horário integral presente e fonte global não chamada | T:63 |
| 38 | Igualdade dos recortes pela fonte preparada | T:76 |
| 39 | Navegação e recuo com horário da geração preparada | T:94 |
| 40 | Indicação de leitura viva em cada condição inválida | T:108 |
| 41 | GPS e demais contadores da fonte viva | T:136 |
| 42 | Retorno à primeira página quando a validade muda | T:153 |
| 43 | Dois casos remanescentes após sobreposição | T:167 |
| 44 | Caso transferido para Cobrar e contadores da união | T:181–188 |
| 45 | Principal deslocado para a segunda página | T:433 |
| 46 | Aviso falho seleciona leitura viva | T:190 |
| 47 | Contadores vivos durante aviso falho | T:136 |
| 48 | Aviso falho invalida o avanço anterior | T:153 |
| 49 | Página pela geração confirmada durante publicação ocupada | T:317 |
| 50 | GPS, contador e horário da mesma fotografia durante commit concorrente | T:350–361 | [nao verificado]
| 51 | Reinício após mudança da geração | T:365–369 |
| 52 | HE excluída dos casos, números e pílulas | T:198 |
| 53 | Distinção entre retrato ausente e zero medido | T:212–229 |
| 54 | Novo retrato aparece mantendo a origem preparada | T:218–223 |
| 55 | Duas identidades HE nos contados | T:231 |
| 56 | Resposta histórica coerente e tratamento do empate | T:371 |
| 57 | Supervisor atual e espera avançando à meia-noite | T:248 |
| 58 | Uma partição global e fechamento do alcance do destino | T:263 |
| 59 | Sessão conserva leitura viva após falha das emissões e elimina marcador reconciliado | T:284 |
| 60 | Lista antiga preparada e gaveta pela autoridade atual | T:308 |

## Defeitos para plantar

Fragmentos vigentes → mutantes propostos para certificação.

**R** = `app/chamados/services/resolver_lavrado.py`  
**V** = `app/chamados/views_resolver.py`  
**S** = `app/chamados/services/resolver.py`

| RED | Local e alteração literal |
|---|---|
| 37 | V:266 — `if dados is None:` → `if True:` |
| 38 | V:216 — `vivos = dados['vivos']` → `vivos = resolver.do_quadro(dados['vivos'], lado, motivo)` |
| 39 | V:284 — `vistas_ordenadas[-recuo:]` → `vistas_ordenadas[:recuo]` |
| 40a | R:21 — `controle is None` → `False`, retirando também os acessos ao controle ausente nesse ramo |
| 40b | R:21 — `controle.aviso_estado != 'controle_completo'` → `False` |
| 40c | R:21 — `controle.versao_controle != lavra.VERSAO_LISTA` → `False` |
| 40d | R:24 — `lavra._carimbo_valido(instante, agora)` → `instante is not None` |
| 40e | R:24 — `agora - instante <= timedelta(minutes=25)` → `True` |
| 40f | R:153 — `if not linhas or any(any(lavra._metadados_invalidos(l, agora)) for l in linhas):` → `if any(any(lavra._metadados_invalidos(l, agora)) for l in linhas):` |
| 40g | R:153 — `any(any(lavra._metadados_invalidos(l, agora)) for l in linhas)` → `False` |
| 41, 47 | V:216 — `vivos = dados['vivos']` → `vivos = resolver_lavrado._adaptar(list(resolver_lavrado.CasoResolverLavrado.objects.all()))` |
| 42, 48, 51 | V:101 — `if filtro_anterior == busca and geracao_anterior == geracao:` → `if filtro_anterior == busca:` |
| 43 | R:61 — `return [l for l in linhas if l.colaborador_id not in alcance] + atuais` → `return [l for l in linhas if l.colaborador_id not in alcance]` |
| 44 | R:61 — `return [l for l in linhas if l.colaborador_id not in alcance] + atuais` → `return [l for l in linhas if l.colaborador_id not in alcance] + [l for l in atuais if l.lado == resolver.RESOLVER]` |
| 45 | R:61 — `+ atuais` → `+ atuais[:50]`, conjuntamente deslocando a seleção do universo para antes da sobreposição, conforme M15 |
| 46 | R:37 — `a.aviso_estado == 'falha'` → `False` |
| 49 | R:149 — `geracao = _controle(agora)` → aquisição de `lavra.publicacao_exclusiva()` antes de `_controle(agora)`, devolvendo leitura viva quando ocupada |
| 50 | V:250 — `'SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY'` → `'SET TRANSACTION ISOLATION LEVEL READ COMMITTED, READ ONLY'` | [nao verificado]
| 52 | R:72–73 — `if he_central is None: return chamados` → `if he_central is None: return linhas` |
| 53 | V:298 — `he_medicao, he_ausentes = _medicao_he(he_central, empresas, filtros, timezone.localdate(agora))` → `he_medicao, he_ausentes = ('medida' if any(c['motivo'] == resolver.MOTIVO_HE for c in dados['vivos']) else 'ausente'), []` |
| 54 | R:91 — `if hora > geracao or (relavra is not None and relavra > geracao) or mudou_janela:` → `if False:` |
| 55 | V:306 — `resolver.chave_contada(c)` → `c['chave']` |
| 56 | R:137 — `DecisaoPergunta.composta(p, agora=max(linha.lista_lavrada_em, linha.resposta_em))` → `DecisaoPergunta.composta(p)` |
| 57 | R:192 — `return resolver.apresentar_linhas(casos, agora=agora)` → `return resolver.apresentar_linhas(casos, agora=casos[0]['lavrada'].lista_lavrada_em)` |
| 57, supervisor | S:271 — `donos = estrutura.donos_dos_postos({c['posto'].pk for c in casos if c['posto']})` → `donos = {}` |
| 58 | R:50 — `for lote in lavra.fonte_lista_resolver(agora=agora, pessoas=alcance)` → `for pessoa in pessoas for lote in lavra.fonte_lista_resolver(agora=agora, pessoas={pessoa})` |
| 59 | R:36 — `falhas = sessao.get('resolver_leitura_viva', {})` → `falhas = {}` |
| 59, limpeza | R:58 — `sessao.pop('resolver_leitura_viva')` → `pass` |
| 60 | V:340 — substituir a leitura de `resolver.da_pessoa` pelo recorte preparado da pessoa |

## Apetite

| Categoria | Linhas que entram | Teto |
|---|---:|---:|
| Produção | 292 | 380 |
| Testes | 450 | 450 | [nao verificado]

Contagem dos sete arquivos alterados, por `git diff --numstat` e contagem integral dos dois arquivos novos. Referências principais em `app/chamados/services/resolver_lavrado.py:1–192` e `app/chamados/tests/test_resolver_lavrado.py:1–447`.

## Saldos para certificação

- A sobreposição utiliza uma montagem canônica global compartilhada, com fechamento de alcances individuais. Seu custo para uma, cinco e vinte pessoas permanece **[nao verificado]**. `app/chamados/services/resolver_lavrado.py:44–51`
- A compatibilidade do token da gaveta conserva a chave antiga para HE de identidade visual singular. As colisões recebem chaves compostas. `app/chamados/services/resolver.py:308–311`
- Os mutantes de paginação antecipada do RED 45 e mudança de leitor da gaveta do RED 60 precisam de confirmação experimental da mordida. **[nao verificado]**
- AST dos cinco Python alterados e `git diff --check` passaram. Execução dos REDs, concorrência PostgreSQL, smoke de clique nas duas cascas, suíte e tempos de produção **[nao verificado]**. [nao verificado]

**LEI-AKITA:** origem=app/chamados/views_resolver.py:243, testemunha=app/chamados/services/lista_resolver_lavrada.py:121 e app/chamados/services/resolver.py:141, RED=37–60, quem-mais-le=app/chamados/views_resolver.py:328 e app/core/context_processors.py:59, juizes novos=0, padrao=Single Source of Truth.

## 27/12 21:33 · sessao 30bf00fbeb53 · CENTRAL-DE-ACAO-LISTA-F3 · leitura · origem=Code

RESUMO: achado | cabe no teto: nao | proximo: Ronald decidir o saldo da volta | onde: app/ponto/portas/celula.py:1753

## 1. Censo das quedas

**Ponto — 194 quedas.** A distribuição de x_6 é 120 erros, 59 falhas da catraca do relógio, sete falhas dos contratos SQL e oito falhas do OS6. Os três últimos grupos correspondem aos testes abaixo. [nao verificado]

| Grupo de erros | Quantidade | Causa |
|---|---:|---|
| Cadastro futuro, sem banco e variantes C3, C3 folgas, C4, C5, C5b, C5d, C5e | 81 | Dublê sem os avisos importados em `app/ponto/portas/celula.py:405,809,1603,1688,1753`. |
| Juiz único eventos | 17 | Mesmo problema em anotar e apagar batidas. `app/ponto/registro_batida.py:388,461`. |
| Justificativas C10, C13 e C14 | 10 | Módulo sintético sem o aviso da vinculação. `app/chamados/services/vinculos.py:90-91`. |
| E4b C5 | 8 | Imports novos no nascimento do chamado e nas portas da célula. `app/chamados/signals.py:215`, `app/ponto/portas/celula.py:405,1753`. |
| Razão sobra | 2 | Imports novos na geração e anotação. `app/ponto/portas/celula.py:1688`, `app/ponto/registro_batida.py:388`. |
| Reversão exportada | 2 | Aviso e atributos ausentes na montagem sintética. `app/ponto/portas/celula.py:1603-1604`, `app/ponto/tests/test_reverter_exportada_sem_banco.py:500-521`. |

Os imports ausentes são defeitos dos dublês durante os testes e defeitos de integração do produto perante a trava do pouso. O rastro individual dos casos posteriores ao corte de x_7, assim como os números 118 e 13 atribuídos às exceções, está [nao verificado]. [nao verificado]

**As 59 falhas da catraca são defeito do produto.** Foram acrescentadas três leituras de relógio nos interiores de `regenerar_celulas_vinculo`, `gerar_celulas_periodo` e `salvar_e_emitir`. Todos os mutantes consultam o censo integral e encontram também essas violações. `app/ponto/portas/celula.py:406,1730,1814`, `app/ponto/tests/test_cadastro_futuro_c5e.py:373-386,586-605,624-649`.

**Os sete contratos SQL** são os quatro cenários de batida com furos, gravação de estado, gate da premissa e fronteira da transição. O custo do aviso já tem cobrança própria de INSERT, SAVEPOINT e RELEASE. Os deltas individuais e a atribuição integral dos excessos estão [nao verificado]. `app/ponto/tests/test_selo_chokepoint_escrita.py:343-354,389-405,435-440,468-472,509-552,587-595`.

**Chamados — as 12 quedas de x_6.**

| Queda | Diagnóstico |
|---|---|
| `test_C11_reuso_acorda_origem_depois_do_save_no_trecho_real` | **Teste e produto.** A montagem deixa escapar uma consulta ao ORM real. A nova consulta também contraria a captura anterior em memória, sob trava, que o teste protege. `app/chamados/tests/test_e4_expand.py:387-411`, `app/chamados/models.py:3654-3658`, `app/chamados/services/fio.py:1256`. |
| `test_RED_reapontar_ignora_validacao_da_concorrente_posterior_ao_corte` | **Teste.** Falta o aviso no módulo sintético e a fotografia do alcance anterior. `app/chamados/tests/test_os6_relogio_memoria.py:339-363`, `app/chamados/services/fio.py:1251-1263`. |
| `test_RED_s2_lavra_o_slot_da_resposta_anterior_no_corte` | **Teste.** Falta `veredito_lavrado` na pergunta compartilhada. `app/chamados/tests/duble_pergunta.py:45-50`, `app/chamados/veredito_lavrado.py:290`. |
| `test_custo_do_evento_no_recompute_e_2_queries_e_so_quando_fecha` | O delta 5 em vez de 2 é explicado pelos três SQL do aviso. **Teste com orçamento anterior à obra.** Deve conservar a cobrança dos dois SQL originais e cobrar os três novos separadamente. `app/chamados/tests/test_c20_juiz3_outbox.py:179-194`, `app/chamados/services/lista_resolver_lavrada.py:380-389`. |
| `test_custo_do_evento_queries_e_tempo` | **Regressão de custo do produto.** 340 contra 300. O caminho da religação ganhou avisos. A decomposição dos 40 SQL está [nao verificado]. `app/chamados/tests/test_e2_celula_regenerada_reavalia.py:236-257`, `app/chamados/rejuncao.py:98-108`, `app/chamados/services/vinculos.py:95-106`. |
| `test_MORDE_sem_o_atomic_proprio`, P3 e P4 (2) | **Teste.** O atomic interno de `salvar_costura` mascara a retirada do atomic exterior. Ajustar os positivos e mutantes para conservar a cobrança da transação exterior. `app/chamados/services/fio.py:1255,1335,1493`, `app/chamados/tests/test_e1_v15g_portas.py:119,123,194,200`. |
| `test_nenhuma_funcao_de_modulo_nova` | **Produto.** Três escritores novos nasceram em models, contrariando o contrato. `app/chamados/models.py:1887-1909`, `app/chamados/tests/test_contract_deus_objeto.py:19-28`. |
| `test_RED_zero_escrita_antes_da_trava_na_disputa` | **Produto.** Três blocos atômicos fazem save sem adquirir a trava da ordem. `app/chamados/models.py:2471-2472,2641-2642,2660-2661`, `app/chamados/tests/test_e1_v9.py:532-538`. |
| `test_contagem_dos_asserts_igual_ao_main` | **Teste.** Quatro cobranças de aviso foram acrescentadas. Atualizar a igualdade de 72 para 76 conserva o selo. `app/chamados/tests/test_e4c_f5_duble_conforme.py:34,88-98`, `app/chamados/tests/test_e4b_c4v7_memoria.py:443,518-524`. |
| `test_porta_do_lote_repassa_os_campos_ao_update` | **Teste.** O UPDATE conserva `**outros`, mas seu resultado agora passa pela variável `n` antes do retorno. `app/chamados/models.py:4142-4151`, `app/chamados/tests/test_e4c_f5_selo_par_ato_coluna.py:859-871`. |
| `test_C11_reversao_emite_dentro_do_atomic_do_DNA` | **Teste.** Mudou o argumento da chamada, conforme item 3. `app/chamados/tests/test_e4_expand.py:335-344`. |

**Escala — duas quedas.**

- `test_RED_L3_calendario_sem_foto_confirma_e_grava_pela_edicao`: dublê sem aviso, mesma família do cadastro futuro. `app/escala/tests/test_escala_nao_descreve_c5_sem_banco.py:50,181`, `app/ponto/portas/celula.py:405`. Exceção individual [nao verificado].
- `test_o_censo_e_a_lista_congelada_nos_dois_sentidos`: defeito de produto. O alcance do aviso reproduziu o predicado SQL de vigência. Deve recorrer à autoridade existente, preservando o alcance conservador das pessoas afetadas. `app/chamados/services/lista_resolver_lavrada.py:431-437`, `app/escala/alimentacao.py:227-237`, `app/escala/tests/test_contract_juiz_escala.py:370-381`.

**BASE 952cabf7b:** a cópia não contém metadados Git acessíveis. Nenhuma queda efetivamente reproduzida na BASE [nao verificado]. As causas dependentes dos novos avisos estão identificadas acima. Queda comprovadamente alheia à obra [nao verificado].

## 2. Os oito OS6 — defeito mais grave

1. O teste substitui `chamados.models` por um objeto sem `avisar_resolver`. `app/ponto/tests/test_os6_turno_aberto_saida.py:473-476`.
2. A gravação da saída dispara `_nucleo_post_save_batida`, que chama o recompute. `app/ponto/tests/test_os6_turno_aberto_saida.py:367-373`, `app/ponto/signals.py:19-48`.
3. O recompute detecta o turno que fechou e tenta emitir seu evento no mesmo atomic. `app/ponto/nucleo.py:61-70,90-97`.
4. O **ImportError** acontece antes do INSERT do EventoCelula. O import é incondicional, inclusive com `avisar=False`. `app/ponto/portas/celula.py:1753-1758`.
5. `_recompute_around` captura a exceção, registra `_log.exception` e deixa prosseguir a gravação da batida. A cobrança de `[(12, dia)]` encontra `[]`. `app/ponto/signals.py:19-33`, `app/ponto/tests/test_os6_turno_aberto_saida.py:569`.

A exceção efetivamente registrada em cada um dos oito testes está [nao verificado]. O percurso acima demonstra a falha determinística do ambiente montado. [nao verificado]

**Há também percurso real de produto.** Na janela de pouso, o arquivo novo pode pedir o símbolo ao módulo antigo ainda em memória. A transação do recompute é desfeita, levando consigo o fato da célula, enquanto a batida prossegue. É precisamente a família de incidente documentada pela trava. `bin/import_tardio_contra_o_ar.py:3-17`, `app/ponto/nucleo.py:61-70`, `app/ponto/signals.py:19-33`.

Ocorrência efetiva desta perda em produção [nao verificado].

As falhas ordinárias dos INSERTs do aviso têm savepoints próprios e registro de causa. O defeito acima ocorre antes dessa proteção. `app/chamados/services/lista_resolver_lavrada.py:375-402`.

## 3. C11 — ordem dentro da transação

A reversão conserva a ordem requerida: UPDATE condicional do DNA, aviso 3 e emissão do EventoCelula sem duplicar o aviso. Tudo dentro do mesmo atomic. `app/ponto/portas/celula.py:1584-1605`.

O teste procura literalmente `emitir_evento_celula(cel)` entre as expressões desse bloco. Proponho duas linhas de teste, cobrando a sequência aviso/evento com `avisar=False` e a precedência do UPDATE. Mutantes que retirem, antecipem ou movam o evento para fora do atomic devem cair. `app/chamados/tests/test_e4_expand.py:335-344`.

## 4. Conta das duas curas

**(a) Ensinar os dublês existentes.**

- Uma linha em `duble_pergunta.py` resolve o campo `veredito_lavrado` para as perguntas compartilhadas. `app/chamados/tests/duble_pergunta.py:45-50`.
- Os nomes importados tardiamente exigem cerca de oito linhas nos ambientes do ponto e escala. Existem montagens e substituições independentes de `sys.modules`. `app/ponto/tests/test_cadastro_futuro_sem_banco.py:393,464`, `app/ponto/tests/test_juiz_unico_eventos.py:135`, `app/ponto/tests/test_e4b_c5_sem_banco.py:102`, `app/escala/tests/test_escala_nao_descreve_c5_sem_banco.py:50`.
- Mais quatro ou cinco linhas para completar os objetos sintéticos. `app/ponto/tests/test_justificativa_entrada_c13.py:63-75`, `app/ponto/tests/test_justificativa_celula_c14.py:16-19`, `app/ponto/tests/test_e4b_c5_sem_banco.py:1005-1007`, `app/ponto/tests/test_reverter_exportada_sem_banco.py:500-502`.

**Conta proposta: 0 produto / 12–13 teste**, somente nesses ambientes. Com OS6, reaponte histórico, dublê da pergunta e C11, chega a 20–21 linhas de teste, excedendo o saldo em 8–9, ainda com outros vermelhos pendentes. A trava do pouso também permanece. `bin/import_tardio_contra_o_ar.py:168-203`.

**(b) Serviço próprio dos avisos, com transporte síncrono.**

Mover os três emissores para serviço independente e ligar o escritor real no carregamento de `chamados.signals`, pelo `ready` existente. Os chamadores importam a porta no topo. O sinal explícito conserva também os atos em lote. `app/chamados/apps.py:8-10`, `app/chamados/models.py:1887-1909`, `app/ponto/portas/celula.py:2122-2125`.

Conta proposta de produto:

| Alteração | Inclusões |
|---|---:|
| Serviço com emissores e sinal | até 29 |
| Imports de topo nos 11 chamadores e models | 12 |
| Imports mistos que conservam nomes antigos | 3 |
| Chamada `_modelos.avisar_pergunta_resolver` | 1 |
| Ligação síncrona ao escritor existente | 5 |
| Três ajustes de carimbo de aviso | 3 |
| **Subtotal** | **53/62** |

Referências: `app/chamados/models.py:1887-1909`, `app/chamados/services/fio.py:1251,2012`, `app/chamados/signals.py:135,215,294`, `app/ponto/portas/celula.py:406,1730,1814`. Conta da edição construída [nao verificado].

Essa rota cura também o contrato Deus-objeto e os imports tardios. Os executores AST precisam receber os nomes novos explicitamente, pois omitem imports de topo. Duas inclusões nos pontos compartilhados de montagem, mais o import de `Mock`, atenderiam vários ambientes. `app/chamados/tests/e4_apoio.py:8-19,23-39`.

**Saldo insuficiente para a cura inteira:** mesmo com essa economia, a proposta abaixo consome 12 linhas de teste. Restariam pelo menos outras 16 na estimativa desta rota, além da solução integral do custo SQL e das três travas. Total efetivo [nao verificado]. [nao verificado]

## 5. PEDIDO PARCIAL — condicionado ao corte do Ronald

PAPEL: construir

OBRA: CENTRAL-DE-ACAO-LISTA-F3, bloco 2 de 4, mesma volta.

APETITE: uma passada, até 53 linhas de produto e 12 de teste, contando as que entram. A conclusão integral permanece bloqueada pelas pendências acima. [nao verificado] [nao verificado]

BASE: @H@. COPIA: @W@ (HEAD = BASE, limpa)

CASO-DE-ORIGEM: saída fecha turno, grava o fato da célula e avisa a tabela pronta dentro da transação. `app/ponto/nucleo.py:61-70`.

ARQUIVOS: produto, `chamados/models.py`, `chamados/signals.py`, `chamados/veredito_lavrado.py`, `chamados/services/{avisos_resolver,fio,relavra_via,arquivo,validacao,vinculos,contexto,texto}.py`, `ponto/portas/celula.py`, `ponto/registro_batida.py`, todos sob `app/`. Testes, exclusivamente os de D-3 a D-9.

leitores:
- `app/ponto/nucleo.py:61-97` — fato do turno fechado.
- `app/chamados/tests/test_e4_expand.py:335-344` — atomic do DNA.
- `bin/import_tardio_contra_o_ar.py:64-82,168-203` — imports contra o ar.

escritores:
- `app/chamados/models.py:1887-1909` — emissores a transferir.
- `app/chamados/services/lista_resolver_lavrada.py:370-402` — escritor único do aviso.
- `app/ponto/portas/celula.py:1753-1758` — emissão do fato.

decisoes:
- D-1. Transferir os emissores e ligar síncronamente o escritor existente, preservando escopo, instante, UUID, atomicidade e registro de falhas. `app/chamados/models.py:1887-1909`, `app/chamados/services/lista_resolver_lavrada.py:370-402`.
- D-2. Conservar a autoridade do relógio. Usar carimbo já disponível ou o instante próprio da emissão do aviso. `app/ponto/portas/celula.py:406,1730,1814,2082-2085`.
- D-3. Completar os ambientes AST compartilhados com os três avisos, respeitando dublês explícitos — 3 linhas. `app/chamados/tests/e4_apoio.py:8-39`.
- D-4. Completar o ambiente importado do juiz único — 1 linha. `app/ponto/tests/test_juiz_unico_eventos.py:122-151`.
- D-5. Completar célula e ambiente da reversão — 2 linhas. `app/ponto/tests/test_reverter_exportada_sem_banco.py:500-525`.
- D-6. Completar o veredito no dublê compartilhado e a leitura do alcance anterior no OS6 — 2 linhas. `app/chamados/tests/duble_pergunta.py:45-50`, `app/ponto/tests/test_os6_turno_aberto_saida.py:225`.
- D-7. Completar o instante do evento sintético — 1 linha. `app/ponto/tests/test_e4b_c5_sem_banco.py:1005-1007`.
- D-8. Ajustar o endereço do patch que isola as chaves explícitas — 1 linha. `app/chamados/tests/test_avisos_resolver.py:33`.
- D-9. Cobrar a ordem UPDATE, aviso, evento no atomic da reversão — 2 linhas. `app/chamados/tests/test_e4_expand.py:335-344`.

RED:
- Os oito OS6 devem recuperar o fato 12 e conservar a cobrança de zero engolidos. `app/ponto/tests/test_os6_turno_aberto_saida.py:103-124,569,666-668`.
- Falha do INSERT do aviso conserva o fato e registra a causa. `app/chamados/tests/test_avisos_resolver.py:70-130`.
- Retirar o evento ou deslocá-lo para fora do atomic derruba C11. `app/chamados/tests/test_e4_expand.py:335-344`.

perguntas de lei: 0

PROIBIDO: py_compile, criar `__pycache__`, `except` que engula erro, afrouxar ou pular teste, retirar cobrança, mexer nos selos C12, subir teto do relógio, rodar suite ou migrate, commit. [nao verificado]

ENTREGA: conta das inclusões, mutantes literais, pendências individualizadas e código guardado. O reaponte histórico, C11 reuso, contagem de asserts, selo par ato/coluna, P3/P4, custos SQL, cobertura de escala e travas da disputa ficam fora deste pedido parcial, conforme referências do censo. A leitura do verificador só abre depois de resolvidas as pendências e comprovados os vizinhos verdes [nao verificado].

## 27/12 21:30 · sessao 7f1ccb61043f · - · - · origem=Ronald (tmux)

- **120 erros em ponto**, agrupados: cadastro futuro sem banco 26, C3 8, C3 folgas 6, C4 10, C5 12, C5b 12, C5d 5, C5e 2; juiz único eventos 17; C10 2, C13 5, C14 3; E4b C5 8; razão sobra 2; reversão exportada 2. Os rastros individuais depois do corte de x7 são [nao verificado].
- **74 falhas**: 59 da catraca de relógio, sete dos tetos SQL e oito OS6. As 59 compartilham o censo integral, inclusive durante mutantes de um único arquivo. `app/ponto/tests/test_cadastro_futuro_c5e.py:586-605,624-649`.
- **Relógio, produto:** três novas leituras nos interiores anteriormente congelados. `app/ponto/portas/celula.py:406,1730,1814`. A última pode usar `cel.insumos_em`, gravado por `carimbar`: `:2082-2085`. O restante exige preservar a injeção do relógio e o carimbo do aviso.
- **Escala, produto:** duplicação da forma ORM da vigência em `app/chamados/services/lista_resolver_lavrada.py:432`, detectada por `app/core/censo_pergunta2.py:63-99`. O juiz `app/escala/alimentacao.py:227-237` também exclui vínculo inativo sem fim, diferença a preservar conscientemente no alcance conservador.
- **Sete tetos SQL:** `app/ponto/tests/test_selo_chokepoint_escrita.py:435-440,468-472,509-552,587-595`. Já existe cobrança explícita das três consultas adicionais do aviso `:389-405`. Seus deltas individuais [nao verificado].
- **Dublês:** mínimo estático proposto de oito linhas para nomes dos avisos, quatro ou cinco para atributos e relógio, antes dos demais reparos. `app/ponto/tests/test_cadastro_futuro_sem_banco.py:393,464`, `app/escala/tests/test_escala_nao_descreve_c5_sem_banco.py:50`, `app/ponto/tests/test_juiz_unico_eventos.py:135`, `app/ponto/tests/test_e4b_c5_sem_banco.py:102,1005`, `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:80,276`, `app/ponto/tests/test_justificativa_entrada_c13.py:63-75`, `app/ponto/tests/test_justificativa_celula_c14.py:16-19`, `app/ponto/tests/test_reverter_exportada_sem_banco.py:500-521`. Os auxiliares `app/chamados/tests/duble_pergunta.py:11-15,40-46` e `app/chamados/tests/e4_apoio.py:14-39,51-77` não compartilham a instalação dos módulos falsos.
- **Produto, opção b:** aproximadamente 39 linhas físicas só para transferência das funções e importações, antes das demais curas. Os extratores AST não executam importações de topo. Sinal real de gravação pode eliminar dependência dos dublês, mas não cobre sozinho `bulk_update` ou todos os dias de reavaliação. `app/ponto/portas/celula.py:405-421,2124`, `app/chamados/tests/e4_apoio.py:14-39`. A trava também reprova módulo local novo em import tardio. `bin/import_tardio_contra_o_ar.py:64-82,168-199`.
- A BASE não está disponível em Git nesta cópia. Quedas efetivas nela [nao verificado]. Nenhuma execução de testes nem escrita de arquivos realizada. [nao verificado] [nao verificado]

## 27/12 21:30 · sessao 7b12cc3c1972 · - · - · origem=Ronald (tmux)

- **Deus-objeto:** defeito do produto. Os três emissores novos violam a casa do escritor definida no teste. Movê-los para serviço, preservando reexportações necessárias. `app/chamados/models.py:1887-1909`, `app/chamados/tests/test_contract_deus_objeto.py:19-28`.
- **Censo escala:** defeito do produto. A janela de vigência foi reproduzida. Substituir por `q_vinculo_cobre_a_data(dia)`, com import no topo, duas linhas de produto. `app/chamados/services/lista_resolver_lavrada.py:431-433`, `app/escala/alimentacao.py:227-237`, `app/core/censo_pergunta2.py:64-96`, `app/escala/tests/test_contract_juiz_escala.py:370-380`.
- **C11 reversão:** defeito do teste. O evento permanece no atomic do UPDATE do DNA, depois do aviso 3. Uma linha de teste compara a sequência dos dois calls, incluindo `avisar=False`. `app/ponto/portas/celula.py:1584-1605`, `app/chamados/tests/test_e4_expand.py:335-344`.
- **C11 reuso:** o teste compila a porta real, mas não instala o seu `self.modules`, por isso o SELECT chega ao ORM real. A consulta é também desnecessária no produto: antes da mutação já existe a fotografia em memória da pergunta, sob trava. Preservar o contrato original sem consulta, capturando o alcance anterior antes de alterar a pergunta. `app/chamados/tests/test_e4_expand.py:387-411`, `app/chamados/models.py:3654-3658,3701-3702`, `app/chamados/services/fio.py:1248-1263`. Os outros três chamadores podem capturar o alcance antes da mutação. `app/chamados/services/fio.py:1346,1500`, `app/chamados/rejuncao.py:151-153`.
- **Dois mutantes de atomic:** defeito da medição. O helper `salvar_costura` acrescenta uma profundidade, inclusive com `savepoint=False`. Os dois atomic exteriores continuam presentes. Quatro linhas de teste para comparar `x > ent + 1` nos positivos e mutantes, conservando o número de saves. `app/chamados/services/fio.py:1255,1335,1493,1999`, `app/chamados/tests/test_e1_v15g_portas.py:119,123,194,200`.
- **Travas:** defeito do produto. Três métodos de Disputa agora salvam dentro de atomic sem adquirir a trava da ordem antes da escrita. Corrigir a ordem e avaliar a releitura sob trava. `app/chamados/models.py:2471-2472,2641-2642,2660-2661,3274-3284`, `app/chamados/tests/test_e1_v7_catracas.py:353-384`, `app/chamados/tests/test_e1_v9.py:532-538`.
- **Custo recompute:** aviso acrescenta INSERT, SAVEPOINT e RELEASE, explicando o delta 5 em lugar de 2. Cobrar os dois antigos e os três adicionais, inclusive um único INSERT de aviso. `app/ponto/portas/celula.py:1754-1759`, `app/chamados/services/lista_resolver_lavrada.py:380-389`, `app/chamados/tests/test_c20_juiz3_outbox.py:179-194`.
- **Custo E2:** o callback religa cada chamado vivo, cuja porta passou a emitir aviso. O excesso medido é 40 consultas. Quantidade efetiva de INSERTs e decomposição do excesso [nao verificado]. Preservar o teto original das operações de negócio e cobrar separadamente os avisos, sem simplesmente aumentar 15 para 17. `app/ponto/portas/celula.py:644-659`, `app/chamados/rejuncao.py:98-108`, `app/chamados/services/vinculos.py:95-106`, `app/chamados/tests/test_e2_celula_regenerada_reavalia.py:221-257`.
- **Contagem de asserts:** uma linha de teste, 72 → 76, conservando a igualdade e o mutante de retirada de assert. Os quatro asserts adicionais tratam dos avisos. `app/chamados/tests/test_e4c_f5_duble_conforme.py:34,88-98`, `app/chamados/tests/test_e4b_c4v7_memoria.py:443,518-524`.

A mudança do caminho dos avisos deve considerar que os executores AST isolados não carregam imports de topo e que um emissor real tentaria consultar o banco durante esses testes. `app/chamados/tests/e4_apoio.py:7-19`. O teste das chaves explicitamente emitidas também usa patch no caminho antigo. `app/chamados/tests/test_avisos_resolver.py:33`. A trava acusa inclusive import tardio de módulo novo. `bin/import_tardio_contra_o_ar.py:168-203`.

Comparação com a BASE indisponível na cópia sem metadados Git. Quedas efetivas na BASE [nao verificado].

## 27/12 21:30 · sessao c34736911f5c · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 9 | proximo: registrar as respostas e seguir as tres obras nas respectivas vezes | onde: CLAUDE.md:189 [nao verificado]
ITENS: (1) verde — HAIKU | (2) verde — FOLHA | (3) verde — CENTRAL. Fundamento: CLAUDE.md:29 e CLAUDE.md:193. [nao verificado]

**DIVERGENCIA**

Nenhuma no texto do aval fornecido, consideradas suas emendas expressas (x_1_aval.txt:5-8).

**OBSERVACAO**

1. HAIKU: a emenda resolve a indisponibilidade do diário, que reside na mensageria e opera em best-effort. A medida aceita respeita o limite anterior de 3 s. (mensageria/nucleo/diario.py:128-147; app/docs/CORTES.md:2899).
2. FOLHA: o juiz existente é `frescor_dos_retratos`. Ele já fornece o rótulo, a hora da foto e a comparação com o fechamento. A frase complementar cabe na apresentação. (app/folha/retrato_folha.py:1620-1680).
3. FOLHA: preservar a condição visual anterior de Reabrir. A tela esconde o botão em período trancado, embora a porta aceite o ato. (app/templates/ponto/_fech_linha.html:61; app/ponto/views.py:1474).
4. CENTRAL, linha 2: **não amplia permissões**. Quem abre a Resolver já satisfaz `_is_gestor`, exigido pela Central, além de `ver_saude_sistema`. A Central hoje marca todas as mensagens daquele colaborador. A nova ação restringe ao chamado escolhido, com `lado='dp'` e `autor_tipo='colaborador'`. (app/chamados/views_resolver.py:40; app/chamados/views.py:975-982; app/chamados/services/nota.py:126).
5. CENTRAL, linha 1: existem o seletor `_disputa_do_chamado`, que delega a `disputas_do_chamado_em_lote`, e a porta `validar_inline`, que chama `acao_validar_pergunta` e exige `gerir_chamados` e área. O alcance é a disputa aberta eleita, inclusive por chamado-destino. (app/chamados/services/fio.py:121,165; app/chamados/views_cobrar.py:159-244).
6. CENTRAL, linha 1: o contrato deve aproveitar `resposta_vista`, conferida sob trava na validação individual. A prévia deve contemplar também a irmã que a porta possa validar atomicamente, preservando o par. (app/chamados/services/fio.py:1009; app/chamados/services/validacao.py:659-706).
7. CENTRAL: os dez destinos correspondem à parada fornecida. O telefone já é opcional no cadastro e condiciona o atalho da Central. Os dois lotes informados satisfazem a condição de Regularizar batidas. (x_2_as_tres_paradas.txt:3; app/colaboradores/models.py:339; app/templates/chamados/partials/_lista_chamados.html:57; app/docs/CORTES.md:2936).
8. DINHEIRO: o aval não autoriza alteração de competência exportada, escala, vínculo ou tabela nova. Os atos posteriores do administrador conservam suas portas existentes, inclusive o carimbo de aprovação em competência entregue. (x_1_aval.txt:8; CLAUDE.md:193; app/ponto/services/fechamento.py:1658-1699).
9. RITO: compatível com dossiê, RED, teto, verificador, certificação da inteira, opus final e merge/deploy. (CLAUDE.md:277; .claude/skills/fila-e-dossie/SKILL.md:32-34; .claude/skills/suite-e-pistas/SKILL.md:14-23; .claude/skills/cura-e-selos/SKILL.md:39-55; app/docs/LEIS.md:135).

**NAO VERIFICADO**

Registro do TRES-RESPOSTAS-2712-2125 no CORTES, estado das paradas no RELATO, medições independentes de produção e resultados dos futuros testes. [nao verificado] [nao verificado]

## 27/12 21:29 · sessao 5db540d34fd8 · - · - · origem=Ronald (tmux)

- **Os oito OS6:** `chamados.models` sintético não fornece `avisar_resolver` (`app/ponto/tests/test_os6_turno_aberto_saida.py:473-476`). A gravação chama o receiver real, que executa o recompute (`app/ponto/signals.py:46-48`, `app/ponto/nucleo.py:61-70,90-97`). O import incondicional falha antes do INSERT de EventoCelula (`app/ponto/portas/celula.py:1753-1758`). `_recompute_around` absorve a exceção e registra `_log.exception` (`app/ponto/signals.py:19-33`). Os oito param na primeira cobrança de evento `[(12,dia)]` (`app/ponto/tests/test_os6_turno_aberto_saida.py:569`), antes da cobrança de zero engolidos (`:666-668`).

- **Defeito real de produto:** a janela de implantação com disco novo e módulo antigo carregado reproduz o ImportError, conforme o caso histórico documentado em `bin/import_tardio_contra_o_ar.py:3-17`. Nesse percurso, o fechamento materializado e seu evento são desfeitos juntos, enquanto o receiver deixa a gravação da batida prosseguir. `app/ponto/nucleo.py:61-70`, `app/ponto/signals.py:19-33`. Ocorrência concreta nesta produção [nao verificado]. Falhas ordinárias dos INSERTs do aviso são tratadas com savepoints próprios e rastros (`app/chamados/services/lista_resolver_lavrada.py:375-402`).

- **Outros defeitos de teste que aparecerão após corrigir o import:** falta a leitura `.values().get()` do estado anterior no dublê OS6 (`app/ponto/tests/test_os6_turno_aberto_saida.py:39-58,225`, `app/chamados/services/fio.py:1256`). Uma linha implementando o `values` no gerente sintético resolve essa ausência. Falta `veredito_lavrado` no dublê comum (`app/chamados/tests/duble_pergunta.py:45-50`), lido incondicionalmente em `app/chamados/veredito_lavrado.py:290`. Uma linha `campos.setdefault('veredito_lavrado', '')` antes do `return` atende vários casos e preserva valores explícitos. No reaponte histórico, também faltam `chamado_destino_id=None` e a fotografia explícita do resultado do `values().get()` (`app/chamados/tests/test_os6_relogio_memoria.py:339-350,363`). Duas linhas, além da solução do import.

- **Selo par ato/coluna:** o UPDATE conserva `**outros`, mas passou a ser atribuído a `n` antes do aviso e do retorno. O teste exige pai AST `Return`. Ajustar para cobrar a atribuição ao resultado posteriormente retornado, mantendo a cobrança de todos os campos. Uma a duas linhas propostas. `app/chamados/models.py:4142-4151`, `app/chamados/tests/test_e4c_f5_selo_par_ato_coluna.py:861-871`.

- **Relógio:** as 57 falhas da catraca têm causa comum nas leituras adicionais de relógio em `app/ponto/portas/celula.py:406,1730,1814`. O teste exige lista exata de violações, inclusive em cada mutante (`app/ponto/tests/test_cadastro_futuro_c5e.py:329-393,603-681`). São defeitos do produto perante a catraca. A cura deve receber o instante da borda ou aproveitar carimbo real pertinente, conservando o teto e as cobranças.

- BASE 952cabf7b sem metadados Git acessíveis nesta cópia. Execução e comparação direta [nao verificado].

## 27/12 21:28 · sessao 3ae8308c8061 · HAIKU-OPERADOR-PERGUNTA · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 15 | proximo: fechar o contrato e construir na vez | onde: x_9_tres_respostas_2125.txt:5 [nao verificado]
ITENS: (1) verde | (2) verde | (3) verde | (4) verde | (5) verde | (6) verde | (7) verde | (8) verde | (9) verde | (10) verde | EMENDA verde | VEZ verde | Proibido verde | Pronto verde. x_8_terceira_conferencia.md:2; x_5_texto_corrigido.txt:3-10; x_9_tres_respostas_2125.txt:5. [nao verificado]

### DIVERGENCIA

Nenhuma. D1 e D2 encerradas. CLAUDE.md:26-32,238-243; x_9_tres_respostas_2125.txt:5; app/docs/CORTES.md:2268.

### OBSERVACAO

- **Correção 2 aprovada.** A dispensa agora é expressa e restrita à mensageria antiga ou inacessível. O prazo interno de 2,9 s, a folga de rede e o registro imediato preservam a obrigação nas demais quedas. x_5_texto_corrigido.txt:6-10; x_9_tres_respostas_2125.txt:5.
- O escritor canônico permanece `diario.gravar`. A construção deve evitar duplicação quando o caminho de hoje também chegar a `copiloto.responder`. mensageria/nucleo/diario.py:128-147; mensageria/nucleo/copiloto.py:624-640.
- **Correção 1 permanece aprovada.** Conserva a exceção cadastral e a referência temporal do pedido. app/docs/CORTES.md:2268,2898.
- As correções não introduzem divergência nova. CLAUDE.md:26-32; x_5_texto_corrigido.txt:3-10.
- Incorporar integralmente as doze observações de x_6 e as observações 13 a 15 de x_8 ao contrato. x_6_primeira_conferencia.md:11-22; x_8_terceira_conferencia.md:17-19.
- Na observação 13, provar escrita efetiva, ausência de duplicação e conservação da hora original, respeitando a dispensa de entrega posterior. A demora do modelo deve produzir registro no diário. mensageria/nucleo/diario.py:128-147; mensageria/nucleo/models.py:217; x_5_texto_corrigido.txt:7-10.
- A medida está aceita pelo Ronald, inclusive o prazo de 2,9 s. x_9_tres_respostas_2125.txt:5.
- Registrar `RESPONDIDA por TRES-RESPOSTAS-2712-2125`, fechar o contrato com censo e teto de duas voltas, respeitar a vez atualizada e o encerramento sem LACO. x_9_tres_respostas_2125.txt:9; app/docs/CORTES.md:2902-2903,2940,2961; .claude/skills/fila-e-dossie/SKILL.md:34.

### NAO VERIFICADO

- Execução independente da medida, conteúdo da referência guardada, estado dos pousos e vagas, registro do x_9 no commit, implementação futura, notas e selos [nao verificado]. [nao verificado]

## 27/12 21:20 · sessao cc780b4daca1 · ESMERIL-DA-FABRICA · construtor · origem=Code

RESUMO: achado | proximo: Code conferir RED-CERTO e executar os portoes da VM | onde: bin/acorda.py:554

## Entrega

As sete curas e a fila 1 foram implementadas na cópia autorizada.

| Caso | Sítio da cura |
|---|---|
| B19 — reconciliação do registro e fotografia da espera | `bin/acorda.py:554`, `bin/rc_sem_colher.py:1028` |
| B20 — confirmação do GO | `bin/acorda.py:628` |
| B21/B18 — isolamento do registro ilegível e colheita V6 | `bin/acorda.py:510`, `bin/colher_rc.py:110` |
| B22 — nova autorização sobre resultado histórico | `bin/rc_sem_colher.py:481` |
| B23 — recusa 71 após GO revogado | `bin/acorda.py:463` |
| B24 — recuperação finita do executor | `bin/acorda.py:583` |
| B25 — continuidade da lease até término da unidade | `bin/acorda.py:444` |
| Fila 1 — prazos dos ensaios | `bin/tests/test_acorda.sh:1305,1359,1419,1426` |

[Diff completo](/tmp/tmp.ABG7XlpzUg/orq.diff)

### Contagem

| Arquivo | Linhas acrescentadas | Linhas retiradas |
|---|---:|---:|
| bin/acorda.py | 111 | 66 |
| bin/rc_sem_colher.py | 95 | 51 |
| bin/colher_rc.py | 10 | 4 |
| bin/tests/test_acorda.sh | 253 | 13 |
| bin/tests/test_colher_rc.sh | 8 | 0 |
| bin/tests/test_rc_sem_colher.sh | 2 | 2 |
| **Código** | **216 / 250** | **121** |
| **Testes** | **263 / 270** | **15** | [nao verificado]

Contagem registrada em [orq-numstat.txt](/tmp/tmp.ABG7XlpzUg/orq-numstat.txt:1).

## RED sobre a BASE

| Caso | Falha observada |
|---|---|
| B18 | Registro ilegível cala legado independente e antecedente |
| B19 | Fechamento perdido durante a reconciliação |
| B19_espera | Fotografia permite escritor entre trilha e recibo |
| B20 | PID publicado vira GO incerto | [nao verificado]
| B21 | Registro ilegível cala listas independentes |
| B22 | Verde histórico impede plano novo | [nao verificado]
| B23 | GO revogado sem RC 71 |
| B24 | ERRO persistente sem diagnóstico |
| B25 | Lease solta com unidade viva |

Os nove ensaios retornaram rc 1 sobre a BASE. [Registro dos REDs](/tmp/tmp.ABG7XlpzUg/red-base-final.log:1).

## GREEN local

| Ensaio | Resultado |
|---|---|
| `test_acorda.sh --volta` | 29/29, rc 0, 14 s |
| `test_rc_sem_colher.sh --volta` | 9/9, rc 0 |
| `test_colher_rc.sh` | 23/23, rc 0 |
| Mutantes novos e reancorados | 18/18 deram RED |

Evidências em [ACORDA](/tmp/tmp.ABG7XlpzUg/green-acorda-volta.log:1), [juiz](/tmp/tmp.ABG7XlpzUg/green-juiz.log:1), [colheita](/tmp/tmp.ABG7XlpzUg/green-colher.log:1) e [mutantes](/tmp/tmp.ABG7XlpzUg/orq-mutantes.log:1).

**Pendências de conferência**

- C15 passou. O selo retornou rc 1 na conferência posterior do barramento systemd, indisponível no ambiente. [Saída](/tmp/tmp.ABG7XlpzUg/green-c15.log:1). [nao verificado]
- Os selos legados completos da ACORDA e do juiz criam commits nas fixtures, ação vedada nesta chamada. `bin/tests/test_acorda.sh:69`, `bin/tests/test_rc_sem_colher.sh:113`.
- Prova da cura da lease com systemd real, selos completos na VM, certificação RED-CERTO pelo Code, inteira, bateria, verificador, APROVA-DIFF e semana [nao verificado].

## Defeitos a plantar

Dez defeitos anteriores reancorados, sete novos e um complemento específico para a fotografia da espera. Cada trecho `antes` ocorre uma única vez no código curado. Os 18 mutantes foram exercitados isoladamente. [JSON completo](/tmp/tmp.ABG7XlpzUg/orq-mutantes.json:1) · [Resultados](/tmp/tmp.ABG7XlpzUg/orq-mutantes.log:1).

```json
[
  {
    "n": 2,
    "arquivo": "bin/acorda.py",
    "linha": 544,
    "antes": "                reserva = dict(dados, passo='orq-' + uuid.uuid4().hex)\n                _duravel(trilha, reserva)\n                reservas[identidade] = reserva",
    "depois": "                reserva = dict(dados, passo='orq-' + uuid.uuid4().hex)\n                reservas[identidade] = reserva",
    "caso": "B02",
    "selo": "test_acorda.sh",
    "regra": "Reserva persistida antes de GO."
  },
  {
    "n": 3,
    "arquivo": "bin/acorda.py",
    "linha": 554,
    "antes": "        if estado in ('reservada', 'aberta') or fato == 'tentativa vinculada ausente':\n            if estado == 'aberta' and reserva.get('tentativa') != fato['tentativa']:",
    "depois": "        if estado in ('reservada', 'aberta') or fato == 'tentativa vinculada ausente':\n            if estado == 'aberta':\n                from datetime import datetime\n                idade = time.time() - datetime.fromisoformat(fato['hora']).timestamp()\n                if idade > 180 and em_plano and not pausada:\n                    _duravel(trilha, dict(declaradas[identidade], passo='orq-' + uuid.uuid4().hex))\n                    continue\n            if estado == 'aberta' and reserva.get('tentativa') != fato['tentativa']:",
    "caso": "B03",
    "selo": "test_acorda.sh",
    "regra": "Preservar a identidade apos 180 segundos."
  },
  {
    "n": 4,
    "arquivo": "bin/acorda.py",
    "linha": 558,
    "antes": "            if _ocupada(raiz, reserva, 'lancador') or _ocupada(raiz, reserva, 'abertura'):",
    "depois": "            if _ocupada(raiz, reserva, 'abertura'):",
    "caso": "B02",
    "selo": "test_acorda.sh",
    "regra": "Excluir o lancador atrasado."
  },
  {
    "n": 8,
    "arquivo": "bin/acorda.py",
    "linha": 564,
    "antes": "                if _unidade_viva(raiz, fato['tentativa']) is not False:\n                    continue",
    "depois": "                if _unidade_viva(raiz, fato['tentativa']) is not False:\n                    if em_plano and not pausada:\n                        _duravel(trilha, dict(declaradas[identidade], passo='orq-' + uuid.uuid4().hex))\n                    continue",
    "caso": "B05",
    "selo": "test_acorda.sh",
    "regra": "Unidade viva conserva o passo."
  },
  {
    "n": 10,
    "arquivo": "bin/acorda.py",
    "linha": 298,
    "antes": "        except (ValueError, TypeError, KeyError, AttributeError):\n            return {}, f'registro: linha {numero} ilegivel'",
    "depois": "        except (ValueError, TypeError, KeyError, AttributeError):\n            continue",
    "caso": "B18",
    "selo": "test_acorda.sh",
    "regra": "Integridade global do registro."
  },
  {
    "n": 12,
    "arquivo": "bin/acorda.py",
    "linha": 441,
    "antes": "            if resposta.startswith('PID '):\n                fim = sai.readline().decode()  # RC da porta, a verdade vem do registro",
    "depois": "            if resposta.startswith('PID '):\n                pai = os.getppid()\n                if pai == 1:\n                    return\n                try:\n                    pfd = os.pidfd_open(pai)\n                except ProcessLookupError:\n                    return\n                try:\n                    if pfd in select.select([sai, pfd], [], [], reserva['teto'] + 65)[0]:\n                        return\n                finally:\n                    os.close(pfd)\n                fim = sai.readline().decode()  # RC da porta, a verdade vem do registro",
    "caso": "B03_lease",
    "selo": "test_acorda.sh",
    "regra": "Lease apos morte da ACORDA."
  },
  {
    "n": 13,
    "arquivo": "bin/acorda.py",
    "linha": 604,
    "antes": "            _divergencia(raiz, trilha, reserva, f'sem fim {fato[\"tentativa\"]} {fato[\"evidencia\"]}: {_pista(raiz, reserva)}')",
    "depois": "            _divergencia(raiz, trilha, reserva, f'sem fim {fato[\"tentativa\"]} {fato[\"evidencia\"]}')",
    "caso": "B08",
    "selo": "test_acorda.sh",
    "regra": "Consultar o pedido remoto comprovado."
  },
  {
    "n": 14,
    "arquivo": "bin/acorda.py",
    "linha": 599,
    "antes": "                with _admissao(raiz, raiz/reserva['lanca'], env, filhos) as titular:\n                    if titular is not None:\n                        _despacha_volta(titular, raiz, reserva, filhos, trava_global)",
    "depois": "                with _admissao(raiz, raiz/reserva['lanca'], env, filhos) as titular:\n                    _despacha_volta(titular, raiz, reserva, filhos, trava_global)",
    "caso": "B09",
    "selo": "test_acorda.sh",
    "regra": "Despacho condicionado a admissao."
  },
  {
    "n": 16,
    "arquivo": "bin/acorda.py",
    "linha": 637,
    "antes": "        if 'sucessor' not in reserva:\n            if os.path.lexists((raiz/reserva['depois'][1]).with_name('r.rc')):",
    "depois": "        if reserva.get('sucessor') != 'GO':\n            if os.path.lexists((raiz/reserva['depois'][1]).with_name('r.rc')):",
    "caso": "B11",
    "selo": "test_acorda.sh",
    "regra": "Consumo unico apos LANCADO."
  },
  {
    "n": 18,
    "arquivo": "bin/rc_sem_colher.py",
    "linha": 540,
    "antes": "        return _zero(rc_txt) and (self.consumiu(\n            caminho, mtime, plano_publicado=self.plano_do(caminho), rc_txt=rc_txt,\n        ) or self.vai_consumir(caminho, rc_txt))",
    "depois": "        if (Path(caminho).name == 'r.rc' and not _zero(rc_txt)\n                and str(Path(os.path.relpath(caminho, self.raiz)).with_name('lanca.sh')) in self.reservas_volta):\n            return True\n        return _zero(rc_txt) and (self.consumiu(\n            caminho, mtime, plano_publicado=self.plano_do(caminho), rc_txt=rc_txt,\n        ) or self.vai_consumir(caminho, rc_txt))",
    "caso": "B14_espera",
    "selo": "test_rc_sem_colher.sh",
    "regra": "Vermelho registrado acorda a sessao."
  },
  {
    "n": 21,
    "arquivo": "bin/acorda.py",
    "linha": 560,
    "antes": "            # A ausencia so vale depois de excluir os escritores e, se aberta, a unidade.\n            eventos, erro = _registro_voltas(raiz)\n            estado, fato = _estado_volta(raiz, reserva, eventos)",
    "depois": "            # A ausencia so vale depois de excluir os escritores e, se aberta, a unidade.",
    "caso": "B19",
    "selo": "test_acorda.sh",
    "regra": "Reler registro apos excluir escritores."
  },
  {
    "n": 22,
    "arquivo": "bin/acorda.py",
    "linha": 628,
    "antes": "            ocupado = _ocupada(raiz, reserva, 'sucessor')\n            if go.is_file() and re.match(r'^PID [0-9]+\\n', go.read_text()):",
    "depois": "            confirmado = go.is_file() and re.match(r'^PID [0-9]+\\n', go.read_text())\n            ocupado = _ocupada(raiz, reserva, 'sucessor')\n            if confirmado:",
    "caso": "B20",
    "selo": "test_acorda.sh",
    "regra": "Confirmar GO na foto posterior a exclusao."
  },
  {
    "n": 23,
    "arquivo": "bin/rc_sem_colher.py",
    "linha": 1051,
    "antes": "    vivas = list(_obras_vivas(raiz, agora, ac))  # a UNICA passagem por logs/: as quatro listas leem esta foto",
    "depois": "    if ac.registro_voltas[1]:\n        return 0\n    vivas = list(_obras_vivas(raiz, agora, ac))  # a UNICA passagem por logs/: as quatro listas leem esta foto",
    "caso": "B21",
    "selo": "test_rc_sem_colher.sh",
    "regra": "Erro do registro nao cala listas independentes."
  },
  {
    "n": 24,
    "arquivo": "bin/rc_sem_colher.py",
    "linha": 510,
    "antes": "            if reserva.get('sucessor') != 'LANCADO' and self._volta_consumiu(reserva, rc_txt):\n                return True\n            if reserva.get('sucessor') == 'GO':\n                return False",
    "depois": "            return reserva.get('sucessor') != 'LANCADO' and self._volta_consumiu(reserva, rc_txt)",
    "caso": "B22",
    "selo": "test_colher_rc.sh",
    "regra": "Resultado historico valido permite novo plano."
  },
  {
    "n": 25,
    "arquivo": "bin/acorda.py",
    "linha": 471,
    "antes": "                return 71\n            eventos, erro = _registro_voltas(raiz)",
    "depois": "                return 0\n            eventos, erro = _registro_voltas(raiz)",
    "caso": "B23",
    "selo": "test_acorda.sh",
    "regra": "Revogacao apos GO retorna 71."
  },
  {
    "n": 26,
    "arquivo": "bin/acorda.py",
    "linha": 583,
    "antes": "                if 'primeiro_erro' not in reserva:",
    "depois": "                if True:",
    "caso": "B24",
    "selo": "test_acorda.sh",
    "regra": "Janela de ERRO nao se renova."
  },
  {
    "n": 27,
    "arquivo": "bin/acorda.py",
    "linha": 444,
    "antes": "                if nome == 'lancador':\n                    while True:\n                        eventos, erro = _registro_voltas(raiz)\n                        estado, fato = _estado_volta(raiz, reserva, eventos)\n                        if not erro and (estado == 'reservada' or\n                                estado in ('aberta', 'fechada') and _unidade_viva(raiz, fato['tentativa']) is False):\n                            break\n                        time.sleep(.2)\n",
    "depois": "",
    "caso": "B25",
    "selo": "test_acorda.sh",
    "regra": "Lease ate prova terminal da unidade."
  },
  {
    "n": 28,
    "arquivo": "bin/rc_sem_colher.py",
    "linha": 1032,
    "antes": "                fcntl.flock(arquivo, fcntl.LOCK_SH)\n                return _julga(raiz, relato, min_idade, resumo)",
    "depois": "                return _julga(raiz, relato, min_idade, resumo)",
    "caso": "B19_espera",
    "selo": "test_rc_sem_colher.sh",
    "regra": "Fotografia da espera exclui escritor."
  }
]
```

A certificação permanece com o Code e o opus verificador, conforme `.claude/skills/codex-e-agentes/SKILL.md:22-23`.

## 27/12 21:19 · sessao deb02556b7f3 · CENTRAL-DE-ACAO-LISTA-F4 · construtor · origem=Code

RESUMO: achado | proximo: Code executar os REDs, conferir os mutantes e fechar os saldos de cobertura | onde: app/chamados/tests/test_avisos_resolver.py:204

Construção entregue na cópia autorizada, sobre a BASE `d623bbf8206eae8fb66de9d105f1a175b8fc5df7`.

## Decisões

- **D-5:** marcador `X-Resolver` nos POSTs comuns e HTMX, com delimitação pelas rotas existentes. `app/templates/chamados/partials/_js_resolver.html:529,757` e `app/chamados/services/lista_resolver_lavrada.py:291`
- **D-5a:** emissão síncrona pelos sinais dos escritores efetivos, utilizando o produtor do B1. `app/chamados/signals.py:423`
- **D-5b:** emissão da HE dentro de cada atomic existente, conferindo o resultado da porta. `app/chamados/services/resolver_he.py:118,134,168`
- **D-5c:** alcance dos dois participantes da troca e do desfazer pela trilha da permuta. `app/chamados/signals.py:478–486`
- **D-5d:** alcance dos colaboradores vinculados ao template alterado. `app/chamados/services/limbo_folgas.py:90–102`
- **D-5e:** fotografia E4B inclui os avisos e exige correspondência com o alcance efetivo do fato. `app/chamados/services/foto_e4b.py:155–178,329–339`
- **D-22:** invalidação do controle com `nowait=True`. Na falha dos três sinais, o B3 recebe `request.session['resolver_leitura_viva']`, contendo os identificadores afetados e seus instantes, registrados após o commit. `app/chamados/services/lista_resolver_lavrada.py:307–326`
- **D-23:** saída antecipada dos receivers fora do contexto Resolver. Provas de contagem SQL escritas, execução [nao verificado]. `app/chamados/signals.py:425,480` e `app/chamados/tests/test_avisos_resolver.py:222–263`
- **D-24:** conferência estática dos imports A16 nos arquivos alterados passou. `app/core/tests/test_contract_direcao_a16.py:68–110`
- **D-25:** nenhuma alteração em `ponto/` ou `folha/`. A completude experimental das fronteiras externas permanece [nao verificado].

## REDs

As falhas na BASE abaixo são previstas pela leitura. Execução e morte dos mutantes [nao verificado].

| RED | Asserção que deve cair na BASE | Teste | [nao verificado]
|---|---|---|
| 17 | Aviso 12 pendente dentro do atomic da validação | `app/chamados/tests/test_avisos_resolver.py:106` |
| 18 | Aviso 12 da pergunta recusada | `app/chamados/tests/test_resolver_decide.py:273–274` |
| 19 | Aviso somente após confirmação da data ou correção | `app/chamados/tests/test_resolver_decide.py:284–306` |
| 20 | Alcance após aceitar, advertir e retratar GPS | `app/chamados/tests/test_resolver_decide.py:87,112,135` |
| 21 | Aviso da exceção aprovada e ausência dele no rollback | `app/chamados/tests/test_resolver_decide.py:464,473` |
| 22 | Aviso 6 ao encerrar, zero aviso na nota pura | `app/chamados/tests/test_resolver_decide.py:215,221` |
| 23 | Dois UUIDs próprios na decisão e reautorização HE | `app/chamados/tests/test_resolver_decide.py:761` |
| 24 | Primeiro dia conserva fato e aviso após falha do segundo | `app/chamados/tests/test_avisos_resolver.py:180` |
| 25 | Aviso 33 da proposta recusada | `app/chamados/tests/test_resolver_decide.py:1211` |
| 26 | Avisos dos irmãos aprovados e rollback do conjunto | `app/chamados/tests/test_resolver_decide.py:892,898` |
| 27 | Alcance das duas pessoas vinculadas ao template | `app/chamados/tests/test_resolver_decide.py:1092` |
| 28 | Avisos 36 da régua e 21 da realocação | `app/chamados/tests/test_resolver_decide.py:1108,1149` |
| 29 | Primeiro dia do lote conserva ausência e aviso | `app/chamados/tests/test_avisos_resolver.py:362` |
| 30 | Avisos da devolução de horário e das justificativas | `app/chamados/tests/test_resolver_decide.py:308,1069` |
| 31 | Novos UUIDs no flip, retratação e desfazer | `app/chamados/tests/test_avisos_resolver.py:204` |
| 32 | Ida e volta alcançam ambos, rollback elimina avisos e arquivos | `app/chamados/tests/test_avisos_resolver.py:321,336` |
| 33 | Decisão confirmada com publicação ocupada, avisos pendentes e falhas | `app/chamados/tests/test_avisos_resolver.py:131,170` |
| 34 | Zero aviso externo e emissão no controle positivo Resolver | `app/chamados/tests/test_resolver_decide.py:173` |
| 35 | Mesmo número de consultas com os receivers conectados e desconectados | `app/chamados/tests/test_avisos_resolver.py:222` |
| 36 | Aviso permitido na foto e alcance de terceiro recusado | `app/chamados/tests/test_e4b_c4v7_memoria.py:502` |

## Defeitos para plantar

| RED | Trecho vigente → mutante |
|---|---|
| 17 | `if campos & {'validada_em', 'data_conferida_em'}:` → `if campos & {'data_conferida_em'}:` |
| 18 | `if n and (origem := requisicao_resolver()) is not None:` → `if False:` |
| 19 | Em `conferir_data_do_fato`, emitir antes de `if not just:`, inclusive sem justificativa. |
| 20 | `ato = _Ato.RETRATAR_BATIDA if 'retratada_em' in campos else _Ato.REGISTRAR_BATIDA` → retornar quando `retratada_em` estiver nos campos. |
| 21 | Inserir emissão antes de `limpeza_fotos = ExitStack()` na decisão de exceção. |
| 22 | Em `processar_post_fio`, emitir ato 6 após `_anotar()` mesmo quando só houve resposta livre. |
| 23 | `if not resultado['no_op'] and (origem := requisicao_resolver()) is not None:` → condicionar também a `resultado['criada']`. |
| 24 | Envolver o laço `for dia, visto in dias:` em atomic exterior. |
| 25 | `_Ato.RECUSAR_PROPOSTA if instance.estado == sender.RECUSADA else _Ato.ALTERAR_VINCULO` → `_Ato.TRANSICIONAR_CHAMADO`. |
| 26 | Transferir a emissão do receiver de ausência para depois do retorno da view. |
| 27 | `for cid in ids:` → `for cid in [chamado.colaborador_id]:` |
| 28 | Suprimir `avisar_ato_resolver(origem, AvisoResolver.TipoAto.REGUA_CONFIANCA, _ec.colaborador_id)`. |
| 29 | Envolver o laço de dias de `veredito_celula_view` em atomic exterior. |
| 30 | Suprimir a emissão explícita após `reabrir_para_correcao`. |
| 31 | Na chamada de `emitir_aviso_resolver`, acrescentar `chave_evento=UUID(int=colaborador_id)`. |
| 32 | `for cid in sorted({lado['colaborador_id'] for lado in dados['celulas'].values()}):` → emitir somente para a pessoa do endereço. |
| 33 | Exigir controle completo antes da emissão, reutilizar UUID por pessoa, propagar a falha do produtor ou substituir `nowait=True` por `nowait=False`. |
| 34 | `request = requisicao_resolver()` → `request = REQUISICAO_DA_TRILHA.get()`. |
| 35 | `if request is None or raw:` → `if raw or (request is None and sender._meta.model_name != 'batida'):` |
| 36 | `if not linha['aviso_do_colaborador']:` → `if False:` |

Sítios dos mutantes em `app/chamados/signals.py:423–486`, `app/chamados/services/validacao.py:1090–1094,1125–1187`, `app/chamados/services/resolver_he.py:118–168`, `app/chamados/services/limbo_folgas.py:99–102`, `app/chamados/views.py:475–484`, `app/chamados/services/lista_resolver_lavrada.py:307–326` e `app/chamados/services/foto_e4b.py:155–178`. Os mutantes de fronteira adicionalmente referenciam `app/chamados/views_resolver.py:406–420`, `app/chamados/services/fio.py:1140–1169` e `app/ponto/views.py:3627–3685`.

## Apetite

| Categoria | Linhas que entram | Teto |
|---|---:|---:|
| Produção | 230 | 300 |
| Testes | 420 | 420 | [nao verificado]

Contagem por `git diff --numstat`. AST dos Python alterados e `git diff --check` passaram.

## Saldos

- RED 25 ainda precisa da prova específica de que recusar uma proposta sobre chamado vivo conserva seus fatos.
- RED 30 ainda precisa exercitar individualmente os demais ramos de horário pelo calendário.
- RED 31 ainda precisa completar os cinco estados da matriz.
- RED 36 possui prova da fotografia e da cerca em memória. Falta exercitar o rollback promovido pelo comando E4B para aviso de terceiro.

Esses saldos, os REDs executados, a concorrência PostgreSQL, os números efetivos de consultas e a suíte inteira permanecem [nao verificado]. [nao verificado]

**LEI-AKITA:** origem=app/chamados/views_resolver.py:393, testemunha=app/chamados/signals.py:423 e app/ponto/portas/celula.py:1380, RED=17–36 acima, quem-mais-le=app/chamados/services/lista_resolver_lavrada.py:329, juizes novos=0, padrao=Single Source of Truth.

## 27/12 21:13 · sessao 119056a7f945 · FOLHA-GESTAO-ETAPA-3 · leitura · origem=Code

RESUMO: achado | proximo: decidir as divergencias de situacao e frescor, mantendo os blocos independentes despachaveis na sua vez | onde: app/docs/CORTES.md:2953-2963

# PARTE A — Dossiê FOLHA-GESTAO-ETAPA-3

## Abertura da obra

O corte literal FOLHA-IGUAL-A-ANTIGA-2712-2015 autoriza os itens (1) a (5), com as correções de x_4 incorporadas. A troca do menu é outro pouso. `app/docs/CORTES.md:2948-2964`.

A comparação x_5 é o inventário de referência desta obra, com 173 itens. Seus resultados passam aos pedidos de construção abaixo. A reprodução integral da comparação foi dispensada no pedido.

A cópia contém os arquivos de produto das etapas 1 e 2. O BACKLOG registra a etapa 1 no ar em `6cea42d80` e a parte A da etapa 2 em `b0e567457`. `app/docs/BACKLOG.md:3065-3068`.

O hash informado é `952cabf7ba879fdb5eb5a93b071195bc1ad6bd6e`. A confirmação independente do HEAD está [nao verificado], pois a árvore fornecida não possui o diretório Git.

### Entrada de obra

| Pergunta | Resposta |
|---|---|
| Já faz | Parcialmente. A Folha possui motivos, pessoas, horas gravadas, PDF, Raio-X do recorte, TXT, rescisão e histórico. Faltam as leituras e atos do corte. `app/folha/views_gestao.py:59-179` |
| Quanto afeta | 609 pessoas em dezembro e 661 em novembro, conforme x_6, pela autoridade `app/ponto/services/fechamento.py:511-571`. |
| Cabe em saída existente | Sim. Reutilizar leitores, portas de aprovação e reabertura, filtros, paginação e atalhos existentes. `app/docs/CORTES.md:2953-2957` |
| Depende de juiz em obra | Os juízes necessários já existem, com ressalva da apresentação da situação e da atualização do retrato. `app/ponto/services/fechamento_lista.py:52-143`, `app/docs/BACKLOG.md:2842`. |
| Apetite | Três blocos, um pouso, teto global de três voltas nos itens (1) a (5). `app/docs/CORTES.md:2960-2961`. |

Os números fornecidos satisfazem o limite de impacto da ENTRADA-DE-OBRA. A conferência independente da sonda permanece [nao verificado]. `CLAUDE.md:255-281`.

---

## 1. De onde sai cada dado

A autoridade da lista anterior é `montar_resumos(qs_colab, fech_por_colab, mes, ano, empresa_id)`. Retorna a lista ordenada e o mapa de vínculos de referência. A primeira página e os lotes seguintes usam essa mesma função. `app/ponto/services/fechamento_lista.py:52-59,67-143`, `app/ponto/views.py:1104-1118,1163-1183`.

| Dado | Fonte e representação |
|---|---|
| Colaborador | Cadastro do universo da competência, uma linha por pessoa. `app/ponto/services/fechamento_lista.py:75,94-120` |
| Posto | Posto do cadastro da pessoa. `app/templates/ponto/_fech_linha.html:34` |
| Escala | Vínculo de referência que responde pela janela da competência, com tipo e início. `app/escala/alimentacao.py:346-393` |
| Situação | `FechamentoMensal.status`, existência do mensal e turnos abertos gravados. `app/templates/ponto/_fech_linha.html:59-75` |
| Prontidão | `prontidao(fech, rows=...)`, retorna percentual, previsto, trabalhado e condição de medição. `app/folha/export.py:1203-1285` |
| Entra na folha | `classificar_export`, adaptado por `_folha_do_juiz`. Veredito e motivo. `app/ponto/services/fechamento_lista.py:33-49,85-92` |
| Causa provável | `FechamentoMensal.causa_espelho`, JSON materializado no fechamento. `app/ponto/services/fechamento.py:1347-1360` |
| Evidência | Campo `evidencia` do mesmo JSON. `app/templates/ponto/_fech_linha.html:35-39` |
| Trabalhadas | `horas_trabalhadas`, horas decimais gravadas. `app/ponto/models.py:417` |
| Noturnas | `horas_noturnas`, horas decimais gravadas. `app/ponto/models.py:418` |
| Extras | `horas_extras`, horas decimais gravadas. `app/ponto/models.py:419` |
| DSR | `horas_reflexo_dsr`, horas decimais gravadas. `app/ponto/models.py:472` |
| Turnos abertos | `turnos_abertos`, quantidade inteira de turnos gravada. `app/ponto/models.py:434`, `app/ponto/services/fechamento_lista.py:123` |
| Inconsistências | `inconsistencias`, quantidade gravada. `app/ponto/models.py:474` |
| Banco de horas | `saldo_banco_horas`, horas decimais com sinal. `app/ponto/models.py:473` |
| Aprovado quando | `aprovado_em`, data e hora do carimbo. `app/ponto/models.py:480` |
| Ausências | Registros da pessoa dentro da janela da empresa, de todos os estados, ordenados por data. Quantidade e lista. `app/ponto/views.py:1023-1031` |
| Justificativas | Registros pela data do turno dentro da janela, até dez, mais recentes primeiro. O contador do painel é o comprimento dessa lista limitada. `app/ponto/views.py:1023-1027`, `app/templates/ponto/partials/painel_fechamento.html:62-73` |

### Particularidades do percentual

O percentual é limitado a 100. O numerador usa o relógio realizado acrescido do abono, em minutos, e o denominador usa os minutos previstos. A coluna Trabalhadas expressa as horas líquidas do fechamento. Os valores têm significados diferentes. `app/folha/export.py:1253-1285`, `app/ponto/models.py:445-450`.

Há condições de espelho cego, ausência de vigência, afastamento e falta de cálculo. Devem conservar as apresentações correspondentes da tela anterior, inclusive a ausência de percentual em Todas as empresas. `app/folha/export.py:1203-1258`, `app/templates/ponto/_fech_linha.html:5-28`.

### Decisão técnica da pessoa aberta

Usar o mensal gravado também para banco, inconsistências, situação, causa e turno aberto. As quatro horas já seguem essa fonte na etapa 2. `app/folha/views_gestao.py:92-97`.

O painel anterior usa `fechamento_lido`, que pode derivar valores em memória nas competências sem guarda. Essa é uma diferença existente entre painel e lista anterior. `app/ponto/views.py:1016-1019`, `app/ponto/services/fechamento.py:804-818,2277-2285`.

Para cumprir o item (3), a nova apresentação deve consultar `prontidao` somente para a pessoa aberta, ler sua causa gravada e usar as consultas de ausências e justificativas já praticadas. `app/docs/CORTES.md:2955`, `app/folha/export.py:1203-1285`, `app/ponto/views.py:1023-1031`.

Há uma limitação importante no reaproveitamento integral de `montar_resumos`. Mesmo recebendo uma pessoa, a função chama `classificar_export` para toda a empresa. O juiz já aceita `fechamentos=[fechamento]`, conforme a própria porta individual de aprovação demonstra. Usar essa entrada individual quando necessário é o menor encaixe técnico disponível. `app/ponto/services/fechamento_lista.py:85-92`, `app/folha/export.py:881-917`, `app/ponto/views.py:1530-1533`.

A situação ainda possui um problema de autoridade, tratado no item seguinte.

---

## 2. Os nomes de situação

O modelo admite três valores de fechamento, `aberto`, `aprovado` e `exportado`. A ausência de fechamento constitui uma quarta condição de apresentação. `app/ponto/models.py:403-415`.

### Estado gravado, etiqueta e quadro

| Estado | Turnos | Etiqueta anterior | Quadro pelo corte |
|---|---:|---|---|
| aberto | 0 | Pendente | Pendentes |
| aberto | > 0 | T. Aberto | Turno aberto |
| aprovado | 0 | Aprovado | Aprovados |
| aprovado | > 0 | Aprovado | Aprovados e Turno aberto |
| exportado | 0 | Pendente | Nenhum desses três |
| exportado | > 0 | T. Aberto | Turno aberto |
| Sem fechamento | — | Sem dados | Sem cálculo |

Fonte de todas as linhas: `app/templates/ponto/_fech_linha.html:59-75`, `app/ponto/views.py:1185,1202,1238-1239`, `app/docs/CORTES.md:2954`.

Os demais rótulos são condições independentes.

| Rótulo | Predicado existente |
|---|---|
| Sem escala | Ausência de vínculo de referência na janela. `app/ponto/views.py:1203-1206` |
| Sem âncora | Fechamento aberto cujo `trava_do_grupo(travas)` resulta em `sem_ancora_12x36`. `app/ponto/views.py:43-55,1196-1201` |
| Sem cálculo | Pessoa pertencente ao universo, sem mensal gravado. `app/ponto/views.py:1202` |

Uma pessoa pode pertencer a mais de uma pílula. A soma das pílulas de Situação pode exceder o Total. `app/ponto/views.py:1185-1206,1238-1239`.

### Achado A2.1 — Pendentes

A conta expressa no corte é:

**Pendentes = fechamento existente, status aberto, turnos abertos iguais a zero.**

O filtro `pronto` da tela anterior já usa esse predicado. `app/templates/ponto/fechamento.html:118-134`.

O contador escondido usa outra conta, `len(resumos) - total_aprovados`, e inclui pessoas com turno aberto e sem cálculo. O filtro antigo por etiqueta usa o texto da célula. `app/ponto/views.py:1224`, `app/templates/ponto/fechamento.html:298-312,350-354`.

Portanto, a igualdade exigida com todas as etiquetas Pendente é verdadeira para aberto sem turno e falha para exportado sem turno. A linha exportada pode ainda ficar fora das seis pílulas caso tenha escala e nenhuma outra condição. Nesse caso a tela anterior continua mostrando Pendente. `app/templates/ponto/_fech_linha.html:59-75`.

### Achado A2.2 — Derivador único

Não há função Python única de situação na árvore atual. `montar_resumos` devolve os fatos e o template escolhe a etiqueta. O painel repete a escolha. `app/ponto/services/fechamento_lista.py:118-136`, `app/templates/ponto/_fech_linha.html:59-75`, `app/templates/ponto/partials/painel_fechamento.html:9-13`.

A Folha pode compartilhar uma única projeção entre suas pílulas, colunas e pessoa aberta. Para que também exista uma única implementação do rótulo entre as duas telas, seria necessário extrair a apresentação antiga e fazê-la ler a projeção comum. O corte proíbe alterar a tela anterior e `ponto/`, salvo a volta das ações. `app/docs/CORTES.md:2962`.

Levar as duas divergências às perguntas de lei 1 e 2.

### Medida do caso fornecido

Todos os fechamentos da sonda x_6 estão abertos. Aplicando o predicado acima:

| Competência | Empresa | Universo | Com mensal | Pendentes | Turno aberto | Sem cálculo |
|---|---:|---:|---:|---:|---:|---:|
| 12/2026 | 1 | 3 | 3 | 2 | 1 | 0 |
| 12/2026 | 2 | 484 | 480 | 328 | 152 | 4 |
| 12/2026 | 3 | 102 | 102 | 76 | 26 | 0 |
| 12/2026 | 4 | 20 | 20 | 13 | 7 | 0 |
| **12/2026** | **Total** | **609** | **605** | **419** | **186** | **4** |
| 11/2026 | 1 | 3 | 3 | 3 | 0 | 0 |
| 11/2026 | 2 | 522 | 518 | 404 | 114 | 4 |
| 11/2026 | 3 | 115 | 115 | 86 | 29 | 0 |
| 11/2026 | 4 | 21 | 21 | 17 | 4 | 0 |
| **11/2026** | **Total** | **661** | **657** | **510** | **147** | **4** |

Fonte dos dados: x_6, sonda fornecida. Predicado: `app/docs/CORTES.md:2954`, `app/templates/ponto/fechamento.html:118-134`.

Aprovados são zero nas duas competências medidas. Sem escala, Sem âncora e a existência de exportados em outras competências estão [nao verificado].

---

## 3. O universo e a junção

| Universo | Autoridade |
|---|---|
| Tela anterior | `universo_da_competencia`. Inclui pessoas que não estão desligadas e desligados com demissão a partir do início da janela da empresa. Inclui afastados e férias. `app/ponto/services/fechamento.py:511-571` |
| Retrato | Itens de `classificar_export`, pela chamada `fora_da_folha(com_itens=True)`, gravados pelo lavrador. `app/folha/retrato_folha.py:1394-1487`, `app/folha/export.py:903-911` |

A função anterior ainda inclui admitidos depois do fim da competência. Existe registro específico para essa questão, FECHAMENTO-CONTA-ADMITIDO-DEPOIS. `app/docs/CORTES.md:2727`.

### Diferenças possíveis

| Diferença | Explicação |
|---|---|
| Anterior menos retrato | Pessoas sem fechamento na lavratura, pessoas adicionadas depois da fotografia. `app/folha/export.py:903-911`, `app/folha/retrato_folha.py:1431-1487` |
| Retrato menos anterior | Mensais de pessoas que deixaram o universo da competência e divergências decorrentes de alteração posterior do cadastro. `app/ponto/services/fechamento.py:559-571`, `app/folha/export.py:903-911` |

Os IDs e tamanhos efetivos das duas diferenças estão [nao verificado]. Os quatro sem cálculo de cada competência em x_6 não comprovam a ausência de fotografia anterior dessas pessoas.

### Decisão técnica D-1

Manter os três baldes e motivos com a autoridade do retrato. O modo colunas e o quadro Situação usam o universo da tela anterior.

Juntar por `colaborador_id`, com empresa e competência preservadas no contexto. O registro mensal tem unicidade por colaborador, mês e ano. Pessoas exclusivas do retrato continuam consultáveis nos motivos e pessoas exclusivas do universo anterior aparecem nas colunas. Nenhuma pessoa recebe dois mensais ou dois valores da mesma competência. `app/ponto/models.py:486-493`, `app/folha/views_gestao.py:59-97`, `app/docs/CORTES.md:2954-2955`.

Há diferença adicional em Todas as empresas. A função antiga percorre todas as empresas cadastradas, enquanto a nova utiliza `empresas_visiveis`, que exclui inativas e empresas de diagnóstico. A decisão técnica é conservar o alcance da Folha em sombra e conferir a igualdade por empresa visível, conforme o Pronto. `app/ponto/services/fechamento.py:559-571`, `app/colaboradores/queries.py:78-86`, `app/folha/views_retrato.py:154-173`.

O filtro universal continua usando o recorte existente. No universo acrescentado, filtros cadastrais devem consultar os mesmos atributos. Filtros de motivo, responsável e dias retidos somente têm resposta para quem possui a informação do retrato. `app/folha/views_retrato.py:224-251`, `app/folha/views_gestao.py:59-83`.

---

## 4. Custo e desempenho

### Custo da leitura anterior

A página inicial mostra 30 pessoas; os próximos lotes mostram 100. Cada lote reconstrói e ordena o universo completo antes de cortar a página. `app/ponto/views.py:1085,1104-1118,1183,1211-1214`.

| Operação | Custo |
|---|---|
| Carregar mensais | Uma consulta por recorte. `app/ponto/views.py:1163-1179` |
| Cadastro e escalas históricas | Duas consultas principais em lote. `app/ponto/services/fechamento_lista.py:67-83` |
| Vínculos de referência | Duas a três consultas por passagem, com possível segunda passagem para vínculos sem referência inicial. `app/escala/alimentacao.py:346-393` |
| Prontidão | Uma chamada por mensal, com empresa escolhida. Aritmética com minutos materializados. Fallback para grade quando necessário. `app/folha/export.py:1203-1285` |
| Juiz do TXT | Uma chamada por empresa e requisição, sobre todos os mensais da empresa. `app/ponto/services/fechamento_lista.py:85-92` |
| Insumos do juiz | Mensais, catálogo, rubricas, férias, âncoras e configuração. `app/folha/export.py:903-934,1156-1197` |
| Caminhos condicionais por pessoa | Batidas em férias, verificação de conta zerada, jornada prevista, células e HE. `app/folha/export.py:478-533,1032-1153,1352-1495` |
| Pessoa aberta | Um mensal, uma leitura de ausências, uma de justificativas, além da prontidão individual e dos insumos condicionais. `app/ponto/views.py:1016-1031`, `app/folha/export.py:1203-1285` |

A medição histórica de 0,076 s para 570 resumos precede a inclusão de `classificar_export`. Seu custo atual permanece [nao verificado]. `app/ponto/services/fechamento_lista.py:9-17`.

Pelos tamanhos de x_6, percorrer uma vez todos os lotes antigos de cada empresa produz o seguinte volume teórico de trabalho:

| Competência | Resumos construídos | Chamadas de prontidão | Chamadas do juiz |
|---|---:|---:|---:|
| 12/2026 | 3.131 | 3.107 | 10 |
| 11/2026 | 3.386 | 3.362 | 10 |

Fonte: x_6 e fórmula dos lotes em `app/ponto/views.py:1085,1104-1118,1183`.

Em Todas, os volumes correspondentes são 4.263 e 5.288 resumos, com zero chamadas de prontidão e classificação por esse caminho. `app/ponto/services/fechamento_lista.py:85-101`.

### Decisão técnica D-2

A Folha já pagina 50 pessoas. Manter esse tamanho, com ordenação sobre o conjunto antes de paginar. Evitar a segunda construção do mesmo lote dentro da requisição. `app/folha/views_gestao.py:76-83`, `app/ponto/services/fechamento_lista.py:138-143`.

| Estado da tela | Trabalho autorizado |
|---|---|
| Abertura e lista por motivo | Retrato gravado. Contagens leves em lote do mensal e universo, sem juiz de TXT ou prontidão. `app/docs/CORTES.md:2953-2954` |
| Situação inicial | Aprovados, Pendentes, Turno aberto, Sem cálculo e Sem escala por vínculo de referência em lote. `app/ponto/views.py:1185-1206,1238-1239` |
| Colunas abertas | `montar_resumos`, percentual, veredito do TXT e Sem âncora. `app/ponto/services/fechamento_lista.py:85-143` |
| Pessoa aberta | Leitura individual dos campos adicionais. `app/docs/CORTES.md:2955` |

**Sem âncora é o contador pesado.** Ele precisa do veredito e da precedência de `trava_do_grupo`. A pílula aparece depois da leitura das colunas, quando positiva, e nunca em Todas. `app/ponto/views.py:43-55,1196-1201`.

Sem escala tem carregamento em lote, com fallback de referência na janela. Seu custo efetivo inicial é [nao verificado]. Se a prova demonstrar que esse fallback prejudica a abertura, medir também Sem escala no clique, conforme a autorização expressa para contas pesadas. `app/escala/alimentacao.py:346-393`, `app/docs/CORTES.md:2954`.

### Selo existente e prova exigida

- `test_abrir_nao_calcula` e `test_consultas_nao_crescem_por_pessoa` prendem a abertura. `app/folha/tests/test_gestao_folha.py:361-376`.
- O selo de projeção exige trabalho correspondente à página e à pessoa aberta, inclusive com 5.000 pessoas. `app/folha/tests/test_gestao_folha.py:760-823`.
- `test_A2_R9_sql_e_tempo_por_estado` fixa a leitura de quatro campos e as consultas mensais por estado. A emenda de x_4 requer atualizar esse contrato somente para as novas leituras autorizadas. Devem permanecer as provas de custo independente de N e ausência de cálculo pesado na abertura. `app/folha/tests/test_gestao_folha.py:1002-1076`.
- O selo geral de desempenho da tela anterior fixa 24 consultas. O tempo é informativo nesse teste. `app/core/tests/test_selo_performance.py:162-171,351-372,435-437`.

O tempo antes e depois desta obra está [nao verificado]. O selo SQL é necessário, e a medida real de abertura continua sendo condição do Pronto. `app/docs/CORTES.md:2963`.

---

## 5. Aprovar e reabrir

### Portas vigentes

| Aspecto | Aprovar | Reabrir |
|---|---|---|
| Rota | `ponto:aprovar_colaborador` | `ponto:reabrir_colaborador` |
| Referência | `app/ponto/urls.py:34` | `app/ponto/urls.py:35` |
| Permissão | Login, POST e `editar_folha` | Login, POST e `editar_folha` |
| Guarda | `app/ponto/views.py:1488-1493` | `app/ponto/views.py:1461-1468` |
| Identidade do ato | PK do mensal e competência dessa linha | PK do mensal e competência dessa linha |
| Condição | Mensal lido disponível, sem turno aberto e sem âncora impeditiva, pelo juiz | Status atual aprovado |
| Referência | `app/ponto/views.py:1498-1544` | `app/ponto/views.py:1469-1485` |
| Conta vazia | Dispensada na aprovação individual | Sem condição correspondente |
| Trilha | Status, aprovado_por e aprovado_em | Limpeza do carimbo e auditoria `reabrir_fech_colab` |
| Referência | `app/ponto/services/fechamento.py:1658-1686` | `app/ponto/services/fechamento.py:1694-1700`, `app/ponto/views.py:1480-1482` |
| Resposta | Mensagem de sucesso ou motivo de recusa | Mensagem de sucesso ou mensal não aprovado |
| Referência | `app/ponto/views.py:1513,1541-1544` | `app/ponto/views.py:1476-1485` |

A reabertura não ganhou motivo obrigatório nem trilha integral anterior/posterior. Permanecem O24 e O39, expressamente excluídas desta fatia. `app/docs/CORTES.md:2949`.

### Tranca e guarda

A tranca é uma condição de apresentação na tela anterior. A porta individual de reabrir retirou expressamente a recusa por tranca no corte O44. A aprovação individual também não consulta a tranca. `app/ponto/views.py:1472-1475,1489-1544`.

Aplicar a condição visual por empresa da pessoa, usando `periodo_trancado`. Isso evita a falha antiga de contexto ausente em Todas e nos lotes posteriores. `app/ponto/services/fechamento.py:1848-1855`, `app/ponto/views.py:1111-1118,1154`.

Para a correção 2 de x_4, usar `empresas_com_competencia_guardada`. A função já combina a existência da guarda e a exportação vigente. Mostrar situação e retirar a oferta dos dois atos nas empresas protegidas. `app/ponto/services/fechamento.py:1951-1962`.

**DECIDIDO PELA LEI DINHEIRO 2:** a distinção entre competência entregue e competência guardada permanece. A guarda de apresentação determinada por x_4 preserva a competência de

[truncado em 20000 de 64776 caracteres]

## 27/12 21:08 · sessao 1d8f4c7a0440 · - · - · origem=Ronald (tmux)

**A5–A6 — achado.** As portas atuais podem ser reutilizadas nos limites do aval, mas a cura imediata do frescor exige decisão sobre escopo. `app/docs/CORTES.md:2956,2962`.

- Aprovação individual usa `fechamento_lido` e `classificar_export`, recusa turno aberto, ausência de âncora e ausência de leitura, dispensa conta vazia. `app/ponto/views.py:36,1498-1544`.
- Reabertura exige status aprovado, limpa os três campos do carimbo e registra `reabrir_fech_colab`. O44 removeu expressamente a recusa de servidor por tranca. `app/ponto/views.py:1462-1485`, `app/ponto/services/fechamento.py:1694-1700`.
- A tranca deve ser lida por pessoa/empresa com `periodo_trancado`, inclusive em Todas as empresas. A guarda deve ser lida por `empresas_com_competencia_guardada`, que já combina a guarda cadastrada e exportação vigente. `app/ponto/services/fechamento.py:1848-1855,1951-1962`. Registrar o novo papel visual no selo O44, sem afrouxar sua fiscalização. `app/chamados/tests/test_o44_tranca_nao_barra_o_toque.py:360-405,435-447,465-479`.
- A porta exige `editar_folha`; quem possui somente `ver_folha` e `ver_saude_sistema` pode consultar a Folha e deve ficar sem os atos. `app/folha/views_gestao.py:26-29`, `app/ponto/views.py:1467,1492`, `app/colaboradores/mixins.py:315-326`.
- A segunda aprovação concorrente deve preservar o comportamento atual, inclusive `ValueError` do serviço, verificado por teste específico. Duplo clique local deve gerar uma requisição. Duas reaberturas simultâneas podem registrar duas trilhas, pois inexiste guarda atômica entre leitura e escrita. `app/ponto/tests/test_recalculo_apaga_aprovacao.py:253-269`, `app/folha/tests/test_porta_folha.py:58-72`, `app/ponto/views.py:1469-1485`.
- A menor alteração de retorno utiliza POST normal, mensagem e redirecionamento pelo `destino_volta`, com envelope da nova tela, sanitização e preservação de empresa, mês, filtros, ordenação e pessoa. Hoje o `redirect_url` explícito impede o envelope de prevalecer. `app/core/respostas.py:80-87,185-192`, `app/folha/views.py:136-165`. Preservar a resposta HX legada de 204. `app/ponto/tests/test_porta_de_um_colab_le_o_juiz.py:99`.
- Aprovar pode acender o aviso por alterar `atualizado_em`. Reabrir isoladamente salva apenas status, aprovador e data, sem alterar esse carimbo. `app/ponto/services/fechamento.py:1658-1686,1694-1700`, `app/ponto/models.py:484`, `app/folha/retrato_folha.py:1620-1662`.
- O escritor único é `lavrar_retrato_folha --apply`, na corrente da manhã. Executar dentro do request conflita com desempenho e com a regra da casa sobre trabalhos longos. `app/folha/models.py:326`, `app/folha/management/commands/lavrar_retrato_folha.py:8-25,39-79`, `app/config/crons.py:1797`, `.claude/skills/infra-operacional/SKILL.md:16`. O registro de `RETRATO-POR-EVENTO` exige outbox, consumidor com debounce e mudança do juiz de frescor, fora deste corte. `app/docs/BACKLOG.md:2842`. A cura eventual pela rodada existente é possível. A autorização para aceitar esse prazo ou antecipar um disparo pós-ato do lavrador deve voltar ao Ronald. `app/docs/BACKLOG.md:1715,2842`, `app/docs/CORTES.md:2956`.

A matriz de transições e suas condições, os RED, mutantes e candidatas de lei foram enviados ao agente principal com as referências da árvore. Nenhum arquivo foi escrito. Resultado de execução, concorrência real e tempo efetivo em produção [nao verificado].

## 27/12 21:07 · sessao 68a9aabd9d93 · - · - · origem=Ronald (tmux)

### A7–A9 — integração

**Atalhos e as 14 leituras** estão mapeados nas mensagens enviadas, inclusive o menu que conserva o recorte mediante `gestao-form` (`app/templates/base.html:346-356`), os cinco destinos em Mais (`app/folha/views_gestao.py:126-139`) e a recuperação das leituras ausentes conforme x5.

Para ordenar a visão em colunas, formar a ordem global antes da paginação. O JavaScript anterior ordena as linhas visíveis e poderia deslocar o detalhe da pessoa. O paginador da Gestão já oferece a infraestrutura para utilizar a ordem global. `app/static/js/hasner-table.js:192-219`, `app/folha/views_gestao.py:83-120`.

**Contrato crítico:** o teste A2 R9 impede a classificação inclusive ao abrir a pessoa e exige consulta mensal com quatro campos. A correção x4(1) autoriza ampliar precisamente esse clique. Preservar as provas de abertura e substituir as asserções do detalhe pelo contrato de leitura individual, fonte gravada, igualdade com as colunas e ausência de escrita. `app/folha/tests/test_gestao_folha.py:1002-1072`.

**Choques:** TXT pode tocar `folha/urls.py`, enquanto ESCOPO altera a autoridade por trás de `tem_acao`. F4 e Haiku possuem limites explícitos que excluem mudanças em `ponto/` e `folha/`. Revalidar sobre a base após os pousos definidos pelo corte. `app/docs/BACKLOG.md:1558,2950,3062,3089`, `app/docs/CORTES.md:2858,2872-2873,2904,2961`. Diffs das obras vivas [nao verificado].

**Selos adicionais:** `app/core/tests/test_contract_mypy.py:19-26`, `app/core/tests/test_contract_esmeril.py:22-29` (Ruff e Vulture), `app/core/tests/test_contract_import_local_resolve.py:27-75`, `app/core/tests/test_contract_template_bem_formado.py:162-186,221`.

Nenhum arquivo criado, alterado ou apagado.

## 27/12 21:07 · sessao 2de5da7ca0d5 · - · - · origem=Ronald (tmux)

- Fonte comum das colunas: `montar_resumos`, em `app/ponto/services/fechamento_lista.py:52-143`. Autoridades preservadas para prontidão e elegibilidade: `app/folha/export.py:881-1153,1203-1285`.
- Divergência que exige resolução: `exportado` sem turno recebe etiqueta **Pendente** na anterior, enquanto o corte exige `aberto` sem turno. O filtro antigo por prontidão usa precisamente essa segunda condição. `app/ponto/models.py:403-415`, `app/templates/ponto/_fech_linha.html:59-75`, `app/templates/ponto/fechamento.html:118-134,298-312`.
- Aprovados e Turno aberto podem se sobrepor. Sem escala e Sem cálculo também. O quadro representa filtros independentes. `app/ponto/views.py:1185-1206,1238-1239`.
- Universo da competência e universo do retrato divergem pela existência de fechamento, pela data da fotografia e pelo cadastro. Todas as empresas também diverge pelo filtro de empresas visíveis. `app/ponto/services/fechamento.py:511-571`, `app/folha/retrato_folha.py:1394-1487`, `app/folha/views_retrato.py:154-173`, `app/colaboradores/queries.py:78-86`.
- A paginação anterior constrói todos os resumos a cada lote, inicialmente 30 e depois 100. O percentual e o juiz do TXT só rodam com empresa escolhida. `app/ponto/views.py:1085,1104-1118,1183`, `app/ponto/services/fechamento_lista.py:9-17,87-101`.
- Selos a preservar e complementar: abertura sem cálculo, SQL independente da população, projeção limitada à página e custos por estado. `app/folha/tests/test_gestao_folha.py:361-376,760-778,1002-1076`. A medição efetiva antes/depois permanece [nao verificado].

Os detalhes quantitativos, decisões e mutantes foram encaminhados ao agente principal. Nenhum arquivo escrito.

## 27/12 21:03 · sessao 823178893aeb · ESCOPO-POR-BASE · leitura · origem=Code

RESUMO: achado | proximo: construir o MIOLO apos a CHAVE e o fechamento dos cruzamentos, com RED do caso JSP06 antes do primeiro commit | onde: app/docs/CORTES.md:2872

# ESCOPO-POR-BASE — contrato do MIOLO e da TELA

**BASE declarada:** `952cabf7ba879fdb5eb5a93b071195bc1ad6bd6e`. A cópia contém a árvore de produto, mas não contém os metadados Git necessários para conferir HEAD e limpeza. [nao verificado]

**Veredito:** o Miolo e a Tela têm autorização para construção. A virada continua subordinada à entrega de dezembro de 2026 nas três empresas e ao sim do Ronald. A tabela individual das 27 contas ainda precisa ser levantada. `app/docs/CORTES.md:2872-2883`

**Medida de origem:** 27 contas da equipe, 26 com `gerir_usuarios`, 16 com os mesmos 32 direitos e 27 vendo os 560 colaboradores. São os números fornecidos no corte, sem verificação independente em produção. `app/docs/CORTES.md:2866-2869`

**Hierarquia aplicada:** x₁ consta na própria árvore. As quatro correções de x₂ e as doze observações de x₃ estão incorporadas abaixo. O contrato x₄ conserva as 42 recusas do Campo. O desenho x₅ é referência visual, subordinado ao texto do corte. `app/docs/CORTES.md:2870-2878`, `CLAUDE.md:214-215,236-242`

---

# PARTE A — CENSO

## A1. Quem usa hoje

### A1.1. `gerir_usuarios`

Foram encontradas **19 perguntas literais**, que se desdobram em **37 sítios funcionais** quando se expandem os dois auxiliares utilizados pelas views. A contagem considera sítios de produto e exclui testes, comentários e cadastro do catálogo. `app/core/views_usuarios.py:17`, `app/core/views_config.py:18`, `app/colaboradores/views.py:1714-1836`

| Sítios atuais | Quantidade | Destino |
|---|---:|---|
| `app/colaboradores/views.py:1745,1768,1788,1807,1836` | 5 | DP — Cadastro e admissão, credenciais do app e onboarding |
| `app/colaboradores/views.py:1714` | 1 | DP — Cadastro e admissão, leitura das contas pessoais |
| `app/colaboradores/views.py:1728` | 1 | DP — Cadastro, alteração de perfil sujeita à CHAVE |
| `app/colaboradores/views.py:721,3003` | 2 | GER — Gestão de campo |
| `app/core/views_painel_campo.py:86,153,168` | 3 | GER — Gestão de campo, leitura e histórico |
| `app/core/views_supervisao_campo.py:138,150,255` | 3 | GER — Gestão de campo, busca, leitura e gravação |
| `app/core/views_config.py:25,47,163,191` | 4 | DP — Folha e convenção, feriados |
| `app/core/views_config.py:216,267,379,396` | 4 | DP — Folha e convenção, sindicatos e convenções |
| `app/core/views_config.py:476,485`, `app/core/services/carga_semanal.py:27` | 3 | DP — Folha e convenção, carga semanal |
| `app/core/views_config.py:566` | 1 | TI — Sistema, parâmetros |
| `app/core/views_config.py:39` | 1 | Hub Configurações |
| `app/core/views_usuarios.py:96,151,194,220,242,312,327,360` | 8 | GER — Contas da equipe |
| `app/core/views_quadro.py:14` | 1 | GER — Contas da equipe, quadro antigo |
| **Total** | **37** | |

**Decisão:** Cadastro recebe a listagem dos logins pessoais. Contas da equipe fica com as contas de gestão. A distinção já existe na relação `Colaborador.usuario` e na seleção de contas staff da tela antiga. `app/colaboradores/models.py:351-353`, `app/core/views_usuarios.py:98`, `app/colaboradores/views.py:1714-1739`

### A1.2. Grupos soltos

| Família | Sítios | Tratamento obrigatório na virada |
|---|---|---|
| Sete guardas ou flags de gestor | `app/chamados/views.py:45,52,798,1038`, `app/chamados/views_disputa_admin.py:39`, `app/chamados/services/fio.py:836`, `app/chamados/services/acoes_disputa.py:275` | Perguntar aos juízes existentes pela ação e pelo contexto do chamado |
| Duas formas de identificação de conta administrativa | `app/api/login_helpers.py:94,98` | Preservar a distinção entre conta de equipe e login pessoal. Campo continua impedido de entrar como administrador no celular |
| Dois leitores de destinatários | `app/chamados/push_utils.py:82,107` | Destinatários passam a acompanhar o módulo e o dono do chamado |
| Quatro linhas de diagnóstico | `app/core/management/commands/health_crawl.py:95-97`, `app/colaboradores/management/commands/diagnostico_login.py:53` | Atualizar o diagnóstico para mostrar a origem efetiva |
| Escritor de grupos | `app/core/management/commands/setup_grupos.py:15-17` | Impedir que o comando amplie poderes do Campo |

São **15 linhas leitoras** nessas famílias, além do escritor. Há sobreposição com os leitores de `is_staff`. `app/chamados/views.py:42-52`, `app/api/login_helpers.py:88-99`

Outros leitores da associação antiga de grupos a setores:

| Leitor | Destino |
|---|---|
| `app/colaboradores/mixins.py:101-142,209,246` | Competências, postos e colaboradores pelos setores fixos na virada |
| `app/core/views_usuarios.py:101,154,228` | Ficha legada explicitamente identificada como configuração antiga |
| `app/pautas/services.py:48,53,90,269,504`, `app/pautas/context_processors.py:29` | Departamentos pela autoridade contextual vigente |
| `app/core/management/commands/alarme_arvore.py:48`, `app/core/management/commands/alarme_esteira.py:52` | Destinatários compatíveis com o novo setor |
| `app/ponto/services/cobertura.py:341`, `app/ponto/services/afastado_avisa.py:72` | Destinatários pela origem vigente, preservada a regra do fato operacional |

### A1.3. `is_staff`

**55 linhas leitoras**, das quais 34 participam de guardas, superfícies ou identificação utilizada na autorização e 21 de cadastro, identidade, autoria ou diagnóstico. Há também seis linhas de escrita/serialização de estado e duas referências no scanner da casa. `app/colaboradores/mixins.py:170`, `app/core/portas_da_tela.py:90,92,182`

| Família | Sítios |
|---|---|
| Chamados | `app/chamados/views.py:43,50,798,1038`, `app/chamados/views_disputa_admin.py:39`, `app/chamados/services/fio.py:836`, `app/chamados/services/acoes_disputa.py:275` |
| Pautas | `app/pautas/context_processors.py:18`, `app/pautas/views.py:17` |
| Busca e arquivos | `app/core/views.py:100`, `app/core/media_protegida.py:16` |
| Menu, cascas e navegação | `app/templates/base.html:16,126,206,287`, `app/templates/base_app.html:16`, `app/core/context_processors.py:42`, `app/core/templatetags/url_perfil.py:15,22` |
| Templates individuais | `app/templates/chamados/form_abertura.html:7`, `app/templates/colaboradores/conta_bancaria.html:16`, `app/templates/colaboradores/partials/botao_painel_situacional.html:2`, `app/templates/core/dashboard2.html:76`, `app/templates/ferias/lista.html:8` |
| Relatórios | `app/relatorios/views_pend.py:76,89`, `app/relatorios/views.py:1577,1666` |
| Escala e revisão | `app/escala/views.py:843`, `app/ponto/services/par_relampago_na_lista.py:413` |
| Exportada | `app/ponto/portas/regen_exportada.py:98` |
| Perfil e identificação | `app/colaboradores/mixins.py:170`, `app/api/login_helpers.py:95,97` |

Os 21 leitores de identidade, autoria e diagnóstico são:

| Arquivo | Linhas |
|---|---|
| `app/core/signals.py` | 49 |
| `app/core/portas_da_tela.py` | 182 |
| `app/core/views_usuarios.py` | 77,98,142,153,198,228,230,331 |
| `app/chamados/services/verbos.py` | 266,275 |
| `app/core/credenciais.py` | 137,145 |
| `app/core/management/commands/setup_grupos.py` | 15 |
| `app/core/management/commands/garantir_user_sistema.py` | 36 |
| `app/chamados/management/commands/bug_par_103.py` | 135 |
| `app/chamados/management/commands/materializar_passivo_validado.py` | 196 |
| `app/chamados/management/commands/estoque_l130_instante_sem_texto.py` | 122 |
| `app/colaboradores/management/commands/diagnostico_login.py` | 53 |
| `app/ponto/management/commands/processar_alertas_avancados.py` | 249 |

As escritas observadas estão em `app/core/credenciais.py:139,140,144`, `app/core/views_usuarios.py:295` e `app/core/management/commands/garantir_user_sistema.py:20,37`.

**Decisão:** conservar `is_staff` como identificação técnica da conta de gestão. Nas 34 linhas de guarda ou superfície, conferir antes da virada se a marca está concedendo poder operacional. Cada poder passa pela pergunta pertinente já existente. As regras de identidade da sessão e de autoria conservam sua finalidade. `app/api/login_helpers.py:88-99`, `app/core/signals.py:47-73`, `app/colaboradores/mixins.py:315-325`

### A1.4. Perfil

| Juiz ou fonte | Leitores |
|---|---|
| `get_perfil` — 10 chamadas | `app/colaboradores/mixins.py:202,240`, `app/core/views.py:173,352`, `app/colaboradores/views.py:492`, `app/chamados/models.py:146`, `app/chamados/services/trilha_reabertura.py:40`, `app/escala/regua_defesa.py:311`, `app/core/views_ia.py:984`, `app/colaboradores/services/troca_pelo_chat.py:72` |
| `tem_perfil` — 3 chamadas | `app/chamados/utils.py:49,65`, `app/escala/views.py:422` |
| `competencias_do_user` — 2 chamadas | `app/colaboradores/mixins.py:186`, `app/chamados/utils.py:59` |
| Competências em lote e resolução de perfil | `app/colaboradores/mixins.py:136,146-147`, `app/core/views_supervisao_campo.py:53,64` |
| Perfil cadastral direto | `app/api/views.py:237,352`, `app/api/views_core.py:221,338`, `app/colaboradores/mixins.py:167-168`, `app/templates/base.html:207-208`, `app/templates/core/config/hub.html:16`, `app/templates/colaboradores/gestao_usuarios.html:38`, `app/ponto/utils.py:230`, `app/colaboradores/models.py:651` |
| Escritor de perfil | `app/core/credenciais.py:126-146` |
| Identidade administrativa | `app/api/login_helpers.py:153,170`, `app/core/middleware.py:284`, `app/core/atos_de_gestao.py:595`, `app/colaboradores/services/estrutura.py:331` |

A virada deve separar o perfil funcional da conta de equipe do perfil cadastral da pessoa. O login pessoal continua ligado ao colaborador. O setor da conta passa a ser a fonte de seu papel administrativo. `app/colaboradores/models.py:351-353`, `app/colaboradores/mixins.py:145-174`, `app/docs/CORTES.md:2872-2873`

### A1.5. Permissão lida diretamente

| Leitor direto | Mudança exigida |
|---|---|
| `app/templates/escala/tipos_lista.html:53` | Manter botão de edição pela resposta de `tem_acao` |
| `app/templates/ponto/partials/_troca_de_plantao_botao.html:3` | Preservar a conjunção de Fazer Escala e Fazer Faltas, consumindo as respostas do juiz |
| `app/core/views_usuarios.py:157,159,160,166` | Ficha efetiva do usuário pelo juiz na virada |
| `app/core/views_usuarios.py:223,226` | Ficha do setor antigo identificada como leitura da configuração legada |
| `app/core/views_quadro.py:17,40-47,59-67` | Quadro antigo continua sendo configuração legada, sujeito à CHAVE |
| `app/templates/core/config/usuarios_ad.html:345,361,363` | Consumidor da API do quadro |
| `app/templates/core/config/_ficha_usuario.html:33-79`, `app/templates/core/config/_ficha_setor.html:1` | Apresentação das permissões e origens antigas |
| `app/config/urls.py:24`, `app/config/urls_ci.py:6`, `app/config/urls_public.py:7` | Django Admin, inclusive acessos diretos |
| `app/core/admin.py:59-76`, `app/folha/admin.py:27,34-43` | Conferir permissões nativas delegadas pelo Admin |

Os **dois templates de autorização**, as **duas fichas administrativas** e a **API do quadro** constituem caminhos explícitos fora da consulta uniforme a `tem_acao`. Na tela antiga, o agrupamento manual contém 31 dos 33 direitos. `autorizar_he` e `gestao_campo` estão fora daquele agrupamento. `app/core/views_usuarios.py:127-136`, `app/core/views_quadro.py:17`

### A1.6. Menu e telas que precisam estar coerentes antes de virar

| Superfície | Sítios a conferir |
|---|---|
| Painel, fechamento e vínculos | `app/templates/base.html:129-174` |
| Chamados e relatórios | `app/templates/base.html:178-202` |
| Inteligência e auditoria | `app/templates/base.html:205-218` |
| Cadastro, postos, empresas e praças | `app/templates/base.html:230-235` |
| Justificativas, ausências, turnos, offline, férias, benefícios, comunicados, holerites, folha e configurações | `app/templates/base.html:249-261` |
| Pautas | `app/templates/base.html:287-299` |
| Hub e seus cartões | `app/templates/core/config/hub.html:13-68` |
| Senha e onboarding | `app/templates/colaboradores/editar.html:231,237,253,260`, `app/templates/colaboradores/gestao_usuarios.html:33,60` |
| Supervisor do posto | `app/templates/colaboradores/painel_posto.html:10-12` |
| Supervisores | `app/templates/core/partials/_supervisores_quadros.html:21-24,38` |
| IA | `app/core/context_processors_ia.py:30-31`, `app/core/views_ia.py:885-886`, `app/templates/base.html:300,418`, `app/templates/core/_copiloto.html:47,70,120` |

**Portão da virada:** os 37 sítios de `gerir_usuarios`, os leitores de grupo, os leitores de perfil, as 34 linhas de guarda/superfície e os leitores diretos acima devem estar reconciliados com os juízes existentes. As contagens têm interseções e não podem ser somadas como se fossem portas distintas. `app/docs/CORTES.md:2872-2874`, `app/docs/LEIS-UI.md:23-25`

### A1.7. As 42 portas do contrato Campo

O fechamento contratual de x₄ permanece integral, mesmo para conta com grupo legado, staff ou marca administrativa incompatível. `app/docs/CORTES.md:2398-2406,2870,2877`

| Família | Portas que continuam recusadas ao Campo |
|---|---|
| Core, Escala e Admin — 7 | Busca, media, contador Chamados, corroborar régua, realocar régua, aplicar proposta, Django Admin. `app/core/views.py:92-106`, `app/core/media_protegida.py:6-44`, `app/core/context_processors.py:42-150`, `app/escala/views.py:675-744`, `app/config/urls.py:24` |
| Chamados — 20 | Detalhe GLPI, followup, lista parcial, painel local, detalhe local, fio, Central, placar, modal, atribuir, reabrir disputa, lente, disputas da pessoa, encerrar disputa e seis portas de regularização. `app/chamados/views.py:248,301,338,370,382,750,812,873,971,1113,1489,1599`, `app/chamados/views_disputa_admin.py:55,63`, `app/chamados/views_regularizacao.py:26,42,64,78,141,158` |
| Relatórios — 4 | Furos, ranking, pendências de cadastro, pendências de espelho. `app/relatorios/views.py:1575,1662`, `app/relatorios/views_pend.py:75,88` |
| Ponto — 1 | Espelho por colaborador escolhido. `app/ponto/views.py:100-164` |
| Pautas — 7 | Aba, escrever, lida, feita, responder, cancelar, contexto do dia. `app/pautas/views.py:29,72,93,101,109,120,129` |
| Sessão e APIs — 3 | SSE, token/entrada WebView, troca de senha que emite JWT. `app/sse_server.py:31-95`, `app/api/views.py:2863-2932,2994-3023`, `app/core/views.py:1241-1278` |
| **Total — 42** | **42 recusas, zero aberturas automáticas.** `app/docs/CORTES.md:2398-2406` |

A abertura positiva futura é a leitura de Escala recortada pelos postos, dentro do contrato x₄ e da fatia 1. A lista global de modelos e as portas de escrita de escala continuam fechadas ao Campo. `app/escala/views_plano_folgas.py:25-76`, `app/escala/views.py:419-468`, `app/docs/CORTES.md:2841,2877`

---

## A2. Os 33 direitos

As migrations registram 33 direitos distribuídos em sete inclusões de catálogo. `app/colaboradores/migrations/0034_catalogo_acoes_rbac.py:8-16`, `0035_catalogo_acoes_rbac_2.py:6-12`, `0036_acao_ver_relatorios.py:9`, `0037_acoes_folha_ferias_comunicados.py:6-10`, `0038_acoes_classe2_residuais.py:6-14`, `0055_acao_autorizar_he.py:21`, `0058_acao_gestao_campo.py:9`

O censo encontrou **288 pares direito–linha, em 279 linhas explícitas distintas**, além dos indiretos indicados abaixo. A contagem exclui testes, documentação e definição do catálogo. `app/colaboradores/mixins.py:315-349`

Na tabela seguinte, os caminhos são relativos a `app/`.

| Nº | Módulo | Nível | Direito | Sítios explícitos de produto |
|---:|---|---|---|---|
| 1 | Cadastro | Vê | `ver_cadastro` | `core/views_painel_campo.py:121`, `colaboradores/views.py:318,571,590,663,711,742,763,1105,1146,1242,1915,2415`, `colaboradores/views_fase.py:39,140`, `folha/views_gestao.py:175` |
| 2 | Cadastro | Faz | `editar_cadastro` | `core/views.py:904`, `colaboradores/views.py:35,167,598,671,1335,1477,1671,1692,1874,1881,2445` |
| 3 | Cadastro | Faz | `toggle_acesso` | `colaboradores/views.py:1854` |
| 4 | Faltas | Vê | `ver_ausencias` | `chamados/views.py:1645`, `chamados/services/resolver_caso.py:224`, `relatorios/views.py:353`, `ponto/views.py:2076,2133,3059` |
| 5 | Faltas | Faz | `editar_ausencias` | `core/views_ia.py:1013`, `ponto/portas/carta_permuta.py:25,56`, `ponto/views.py:2080,2159,2370,2425,2465,2503,2758,2862,2943,2980`, `ponto/views_tipos_ausencia.py:20`, `ponto/views_motivos_retratacao.py:28`, `templates/ponto/partials/_troca_de_plantao_botao.html:3` |
| 6 | Férias | Vê | `ver_ferias` | `ferias/views.py:25,116,762,784,858` |
| 7 | Férias | Faz | `editar_ferias` | `ferias/views.py:134,290,350,388,436,500,580,644,711,796,885,916,940,1026` |
| 8 | Benefícios | Vê | `ver_beneficios` | `colaboradores/views.py:1930,2160,2192,2317,2340,2457` |
| 9 | Benefícios | Faz | `editar_beneficios` | `colaboradores/views.py:2038,2089,2146,2351` |
| 10 | Folha | Vê | `ver_folha` | `chamados/views.py:856`, `chamados/services/tarefa_do_dia.py:1183`, `relatorios/views.py:42,352`, `ponto/views.py:798,927,997,1081,1123`, `holerite/views.py:52,349,422,856,923,961,969,1076,1111,1245,1349`, `colaboradores/views.py:1105`, `folha/views_retrato.py:302,402,548`, `folha/views.py:397,411,577,592,651,667,694,838,963,985,1015`, `folha/views_gestao.py:28`, `folha/views_rescisao.py:27,35,43,51,61,88,106` |
| 11 | Folha | Faz | `editar_folha` | `ponto/views.py:1256,1287,1420,1467,1492`, `holerite/views.py:611,727,736,1147,1560,1635,1680,1751,1789`, `folha/views.py:38,122,132,172,599,620,634`, `folha/views_gestao.py:132` |
| 12 | Ponto | Vê | `ver_inconsistencias` | `colaboradores/views.py:3127,3330` |
| 13 | Ponto | Vê | `ver_justificativas` | `ponto/views.py:1659,1696` |
| 14 | Ponto | Faz | `regularizar_batida` | `ponto/views.py:3496,3513,3525,3563,3584`, `chamados/views_cobrar.py:348`, `colaboradores/views.py:3264` |
| 15 | Ponto | Faz | `avaliar_justificativas` | `ponto/views.py:1765,1882,1923,1935`, `colaboradores/views.py:2248` |
| 16 | Ponto | Faz | `materializar_saida` | `ponto/views.py:3347`, `colaboradores/views.py:2249` |
| 17 | Escala | Vê | `ver_escalas` | `escala/views.py:334,435,497,544,596`, `escala/views_plano_folgas.py:28` |
| 18 | Escala | Vê | `ver_agenda` | `colaboradores/views.py:2499` |
| 19 | Escala | Faz | `editar_escalas` | `core/views_ia.py:1042`, `chamados/services/resolver_caso.py:290`, `escala/views.py:453,468,568,628,688`, `escala/views_wizard.py:81,121,168,243`, `ponto/portas/celula.py:893,1299,1432`, `escala/views_plano_folgas.py:32`, `ponto/views.py:3711`, `colaboradores/views.py:242,386,494,2237`, `templates/escala/tipos_lista.html:53`, `templates/ponto/partials/_troca_de_plantao_botao.html:3` |
| 20 | Escala | Faz | `editar_agenda` | `colaboradores/views.py:2575,2623,2653` |
| 21 | Escala | Faz | `editar_cobertura` | `ponto/views.py:3271,3300` |
| 22 | Postos | Vê | `ver_postos` | `core/views_painel_campo.py:121`, `colaboradores/views.py:709,740,763,872` |
| 23 | Postos | Faz | `editar_postos` | `colaboradores/views.py:401,722,788,841,905,1068,1616` |
| 24 | HE | Faz | `autorizar_he` | `chamados/views.py:856`, `chamados/services/tarefa_do_dia.py:1183`, `chamados/views_resolver.py:338`, `chamados/services/resolver_he.py:144`, `relatorios/views.py:42`, `ponto/portas/he.py:197`, `ponto/views.py:177,555,683,735,927,988` |
| 25 | Reabrir período | Faz | `reabrir_periodo` | `ponto/views.py:1552` |
| 26 | Contas da equipe | Faz | `gerir_usuarios` | Os 19 sítios literais e 37 funcionais de A1.1 |
| 27 | Sistema | Vê | `ver_saude_sistema` | `core/views_config.py:596`, `core/views.py:694`, `chamados/views_resolver.py:42`, `folha/views_gestao.py:28` |
| 28 | Minha equipe | Leitura da página | `gestao_campo` | `core/views_gestao_campo.py:10`, `api/painel_do_app.py:58` |
| 29 | Transversal | Vê ou Faz | `gerir_chamados` | `chamados/views_arquivar.py:29,59,110,171`, `chamados/views.py:86,165,1069,1419,1526`, `core/views_ia.py:182`, `chamados/services/fio.py:840`, `chamados/services/trilha_reabertura.py:38`, `chamados/services/resolver_caso.py:361`, `chamados/views_cobrar.py:25,72,163,282,315,373` |
| 30 | Transversal | Vê ou Faz | `gerir_comunicados` | `comunica

[truncado em 20000 de 89535 caracteres]

## 27/12 21:00 · sessao 290954fbde39 · ESMERIL-DA-FABRICA · leitura · origem=Code

RESUMO: achado | cabe em uma volta: sim | proximo: sonda isolada da vaga e segunda volta de construcao | onde: bin/acorda.py:483

Confirmo seis bloqueios pelo código. O sétimo tem caminho demonstrado até a liberação da vaga, condicionado à sobrevivência da unidade real após a morte do cliente. Essa sobrevivência está [nao verificado]. O desenho proposto cabe nos sete arquivos autorizados pelo corte. O tamanho e a execução das curas estão [nao verificado]. `app/docs/CORTES.md:2239-2245`

## 1. Os sete bloqueios

| Bloqueio | Ordem que o produz | Cura na origem |
|---|---|---|
| 1. Fechamento perdido | Fotografa registro → unidade fecha → lançador solta travas → ACORDA encontra travas livres e usa fotografia antiga. `bin/acorda.py:487,524-559` | Confirmado. Provar quiescência, reler registro e classificar novamente antes de decidir ausência de abertura ou fechamento. |
| 2. GO confirmado tomado por incerto | Lê `.sucessor.go` → relé publica PID e RC → relé solta trava → ACORDA declara divergência. `bin/acorda.py:425-430,582-589` | Confirmado. Reler resposta depois da trava livre. PID válido comprova GO. |
| 3. Registro ilegível | Leitura falha → sinal global → retorno antecipado do despachante e do juiz. `bin/acorda.py:483-502,621-622; bin/rc_sem_colher.py:997-1016` | Confirmado. Interditar as decisões dependentes do registro e incluir o diagnóstico nas listas normais do juiz. |
| 4. Verde sem sucessor | Volta fecha → sessão arma novo plano sobre seu `r.rc` → reserva histórica intercepta a consulta ao plano novo. `bin/rc_sem_colher.py:450-485; bin/colher_rc.py:106-113` | Confirmado. Separar prova do resultado histórico e pendência da autorização atual. |
| 5. Pausa depois do GO | Titular cria executor → PID publicado → trava global solta → pausa/pulso → `_abre_volta` retorna normalmente. `bin/codex_admissao.py:295-305; bin/acorda.py:419-449,659-660` | Confirmado. Reconhecer a revogação depois do GO, devolver 71 e colher essa recusa mesmo fora da geração corrente. |
| 6. Executor não subiu | Titular responde ERRO → relé publica uma linha → recuperação admite nova tentativa indefinidamente → juiz conserva pendência. `bin/codex_admissao.py:286-300; bin/acorda.py:425-430,529-545; bin/rc_sem_colher.py:473-485` | Confirmado. Aplicar janela de recuperação de 180 s à recusa efetiva e entregar diagnóstico ao vencer. |
| 7. Vaga perdida | Cliente termina → tentativa devolve 90 sem fechamento → titular publica RC → relé fecha pipe → titular libera vaga. `bin/tentativa.py:154-168; bin/acorda.py:427-430; bin/codex_admissao.py:148-176,301-306` | Confirmado condicionalmente. Conservar o relé e a lease até prova do término da unidade. Sobrevivência real [nao verificado]. |

### Regra comum de 1, 2 e 5

**A prova negativa precisa ser posterior à exclusão do escritor que poderia produzir o fato faltante.** A prova positiva de uma abertura íntegra pode servir para vincular uma tentativa ainda viva. `bin/acorda.py:347-368,547-559,582-589`

Lista fechada dos pontos examinados:

- `_passagem_voltas`, fotografia inicial do registro — válida para vinculação positiva. Para ausência, divergência por falta de abertura ou novo despacho, reler sob exclusão. `bin/acorda.py:487,524-546`
- Resposta `INDEFINIDO` — incorreto tratá-la como definitiva antes de conferir o lançador. Ela é publicada antes da resposta efetiva do titular. `bin/acorda.py:419-429,531-533`
- `r.rc` existente sem abertura — reconferir o registro antes de declarar recibo órfão. `bin/acorda.py:529-539`
- Abertura sem fechamento — sondar as duas travas, consultar a unidade e reler o registro após a resposta de unidade encerrada. Falha de consulta não prova encerramento. `bin/acorda.py:347-368,547-559`
- Fechamento e publicação de resultado — a prova positiva vem do registro. Conservar publicação durável antes do recibo e do GO, com fotografia atualizada para avançar. `bin/acorda.py:560-579,592-601`
- GO do sucessor — PID válido pode confirmar abertura. Ausência de resposta e `INDEFINIDO` exigem nova leitura após a trava livre. `bin/acorda.py:582-589`
- `_despacha_volta` — correto adquirir a trava do lançador antes de criar o relé e transferir-lhe o descritor. `bin/acorda.py:459-477`
- `_go_rele` — correto conservar a exclusão até receber a resposta do titular. A publicação intermediária exige a correção acima em seus leitores. `bin/acorda.py:406-430`
- `_abre_volta` — correta a leitura do registro dentro da trava de abertura. Corrigir a prova de pausa/geração sob `lanca.lock`, liberando-a antes de executar a porta. `bin/acorda.py:433-456; bin/suite.sh:417-430`

No juiz da espera:

- Há corrida adicional da mesma classe. A trilha pode ser lida sem resultado, depois a ACORDA publica resultado e `r.rc`, e o juiz lê esse recibo novo contra a reserva antiga. A sessão acorda indevidamente. `bin/rc_sem_colher.py:258-272,337,355,450-457; bin/acorda.py:566-577`
- Colher a fotografia da espera sob `lanca.lock` compartilhado, desde RELATO e planos. Nos chamadores ACORDA e colheita, aproveitar a exclusão já tomada. Se a trava ainda não existir, conferir sua ausência ao final e repetir a fotografia caso tenha surgido. `bin/rc_sem_colher.py:990-1026; bin/acorda.py:607-620; bin/colher_rc.py:155-168`
- Pausa/geração fotografadas e pausa relida posteriormente permitem misturar gerações. Usar a mesma fotografia em toda a decisão. `bin/rc_sem_colher.py:391-404,462-485`
- `colheu` recebe o conteúdo do recibo, mas `vai_consumir` pode abrir novamente o caminho. Reutilizar texto e mtime da fotografia válida, inclusive na preparação da colheita. `bin/rc_sem_colher.py:465-476,494-504; bin/colher_rc.py:94-113`
- Correto: JSON da vaga lido sob a trava meta, seguido da prova do flock. `bin/rc_sem_colher.py:834-862`
- Corretos: recibos e plano lidos com metadata do próprio descritor, evitando combinar conteúdo novo e stat antigo. `bin/rc_sem_colher.py:258-262,371-385,620-628`
- Corretos quanto a essa classe: provas de espera/processo e filtros de lease das listas de paradas e ociosas. A lease é consultada como filtro independente. `bin/rc_sem_colher.py:735-751,865-895,920`
- Correta: a colheita descarta sua preparação preliminar e repete a conferência sob a trava exclusiva antes da publicação. `bin/colher_rc.py:149-168`

## 2. Registro ilegível — B3

| Leitor | Hoje | Curado |
|---|---|---|
| ACORDA | Publica diagnóstico e interrompe também os legados. `bin/acorda.py:488-502,621-635` | Conserva a interdição das voltas e sucessores dependentes. Despacha os passos legados independentes, inclusive os antecedentes de uma volta. |
| Juiz da espera | Retorna antes das listas, inclusive quando o diagnóstico está colhido ou seu ponteiro ainda está ausente. `bin/rc_sem_colher.py:997-1052` | Soma o diagnóstico V6 às listas. Recibos independentes, avais, paradas, sem próxima, ociosas e defeito de raia seguem julgados. |
| Porta de colheita | `vai_consumir` e `colheu` recusam globalmente; candidato legado armado também pode ser recusado. `bin/rc_sem_colher.py:468-469,496-497; bin/colher_rc.py:104-125` | Admite candidatos independentes. Preserva plano de volta vigente e permite marcar V6 do diagnóstico pela porta real, sem mudar esse plano nem liberar a volta. |

A classe inclui falha de abertura e falha durante a leitura. Nenhuma fotografia parcial deve sobreviver ao erro. O tratamento atual começa em `bin/acorda.py:274-299`.

Um diagnóstico por episódio ilegível, com identidade V6 estável enquanto durar. Leitura íntegra encerra o episódio. Nova corrupção recebe nova chave, inclusive no mesmo minuto. O sinal antigo não entra na seleção comum dos recibos. `bin/acorda.py:489-502; bin/rc_sem_colher.py:1000-1015`

O filtro de dependência deve operar pelo recibo/etapa, pois pode existir um vermelho independente na própria obra de uma volta. A corrupção não torna esse vermelho invisível. `bin/rc_sem_colher.py:355-367,581-600`

**B18 passa a cobrar conjuntamente** duas voltas interditadas, um diagnóstico com a linha ilegível, um legado independente despachado, vermelho independente e demais listas preservadas, colheita V6 pela porta real, silêncio apenas daquele diagnóstico e recuperação única após reparo. Hoje a fixture escreve a própria marca e cobra silêncio global. `bin/tests/test_acorda.sh:1169-1187`

## 3. Verde histórico e autorização nova — B4 [nao verificado]

Separar três perguntas no juiz:

1. O `r.rc` corresponde exatamente ao fechamento íntegro da reserva histórica? `bin/rc_sem_colher.py:450-457`
2. A intenção do sucessor daquela reserva foi consumida, permanece pendente ou nunca existiu? `bin/rc_sem_colher.py:458-463`
3. O plano atual autoriza outra etapa usando esse recibo como gatilho? `bin/rc_sem_colher.py:473-485`

A terceira pergunta deve ser alcançada quando o resultado histórico estiver provado e não houver GO antigo incerto. Ajustar conjuntamente `consumiu`, `vai_consumir`, `colheu` e `plano_util`. Preservar a exclusão da abertura original pela identidade da reserva. `bin/rc_sem_colher.py:429-504; bin/acorda.py:507-518`

A porta real precisa aceitar o plano novo e a ACORDA abrir a etapa autorizada uma vez. Recibo adulterado, identidade antiga e GO incerto continuam interditados. `bin/colher_rc.py:106-125; bin/acorda.py:302-327,582-601`

## 4. Recusa persistente do executor — B6

A régua existente é de **180 segundos**. O legado guarda `RESERVADO` antes do lançamento, exclui a pendência durante a janela e deixa de proteger um plano envelhecido. `bin/acorda.py:633-635; bin/rc_sem_colher.py:76-86,158,394-410,483-485`

Aplicação à volta:

- Primeiro `ERRO executor nao subiu (...)` comprovado, sem abertura, inicia janela durável de 180 s.
- Reconsiderar em passagens posteriores dentro da janela, pela admissão existente e com a mesma reserva.
- Ao vencer, persistir a causa e publicar uma divergência única pelo procedimento existente. O juiz acorda a sessão e reconhece V6. `bin/acorda.py:394-404; bin/rc_sem_colher.py:473-479,1027-1035`

O relógio começa no primeiro ERRO confirmado, pois a reserva pode ter passado mais de 180 s esperando vaga legitimamente. Repetições não renovam esse relógio. A reserva continua válida como identidade histórica, com o despacho automático interditado ao vencer a recuperação. `app/docs/CORTES.md:2239; bin/rc_sem_colher.py:473-485`

Distinguir ausência de resposta recuperável de erro explícito pré-executor, GO incerto e recusa 71 comprovada. Uma linha arbitrária de resposta não autoriza repetição. `bin/acorda.py:419-430,529-545; bin/codex_admissao.py:286-306`

## 5. Vaga e unidade — B7

O titular permanece com os descritores da lease quando entrega o RC do executor e entra em `_segura`, que espera pelo pipe. Logo, a continuidade do relé existente basta para proteger a vaga na morte do cliente `systemd-run`. `bin/codex_admissao.py:166-176,254-269,301-306`

**Menor cura:** no relé, conservar pipe e trava do lançador depois do RC e até prova de término da unidade identificada pela reserva. A trava global e a meta continuam liberadas. A consulta passa a distinguir unidade viva, encerrada/ausente e resposta desconhecida, com recuo entre consultas. Fechamento prova resultado; estado terminal prova liberação da vaga. `bin/acorda.py:302-327,347-368,406-430`

A proteção contra morte simultânea dos próprios guardiões da lease está [nao verificado]. A perda do pipe faz o titular matar o grupo executor, enquanto a unidade tem gerenciamento próprio. `bin/codex_admissao.py:139-165; bin/tentativa.py:154-163`

### Ensaio para a sessão na VM, somente em raiz própria

Executar da cópia, com o mesmo gerenciador `--user` da porta real. O ensaio abaixo tem teto de 45 s mais 5 s de encerramento e conserva a evidência em `/tmp`. Execução [nao verificado]. `bin/tentativa.py:139-168`

```bash
timeout -k 5s 45s bash -s -- bin/tentativa.py <<'SH'
set -eu
r=$(mktemp -d /tmp/orq-b7.XXXXXX)
f="$r/logs/tentativas/registro.jsonl"; p=
id() { python3 -B -c 'import json,sys;print(json.loads(open(sys.argv[1]).readline())["tentativa"])' "$f"; }
limpa() {
  if [[ -s $f ]]; then
    timeout 4s systemctl --user stop "tentativa-$(id).service" || echo 'stop: conferir estado'
  fi
  [[ -z $p ]] || kill "$p" 2>/dev/null || echo 'cliente ja terminou'
}
trap limpa EXIT
mkdir "$r/bin"
cp "$1" "$r/bin/tentativa.py"
printf ': > iniciada\nsleep 12\nexit 0\n' > "$r/bin/volta_intermediaria.sh"
python3 -B "$r/bin/tentativa.py" lanca --obra PROVA --passo lease \
  --tipo volta --pasta "$r" --teto 16 -- & p=$!
for i in {1..60}; do [[ ! -f $r/iniciada ]] || break; sleep .1; done
[[ -f $r/iniciada ]]
u="tentativa-$(id).service"
c=$(ps --ppid "$p" -o pid=,comm= | awk '$2=="systemd-run"{print $1}')
[[ $c =~ ^[0-9]+$ ]]; kill -KILL "$c"
rc=0; wait "$p" || rc=$?; p=; echo "RC=$rc"
systemctl --user show -p LoadState -p ActiveState "$u" || echo 'consulta falhou'
cat "$f"
for i in {1..180}; do [[ $(wc -l < "$f") -lt 2 ]] || break; sleep .1; done
systemctl --user show -p LoadState -p ActiveState "$u" || echo 'consulta falhou'
cat "$f"
SH
```

- RC 90, unidade ativa e apenas abertura — demonstra a janela. Exige conservar a lease até a unidade terminar.
- Unidade deactivation/ativa com fechamento já presente — também exige esperar o término.
- Unidade encerrada antes do RC — a janela não foi reproduzida nessa execução. Conservar a prova terminal como condição de soltura.
- Consulta indisponível ou resultado inconclusivo — manter o bloqueio da prova e a vaga até reconciliação. `bin/tentativa.py:164-168; bin/codex_admissao.py:166-176; bin/acorda.py:360-368`

## 6. Fila 1 — folga dos ensaios

| Ponto | Hoje | Proposta |
|---|---:|---:|
| Espera B13/B14 | 2 s | 6 s |
| Limite verde/vermelho | 1,8 s | 5,5 s, contado após consulta inicial comprovada | [nao verificado]
| `communicate` | 5 s | 9 s |
| `aguarda` da unidade | 8 s | 12 s |
| Reconciliação da unidade | 200 × 0,02 s | prazo monotônico de 8 s |

`bin/tests/test_acorda.sh:1267-1273,1321-1323,1379-1394`

Os prazos são máximos, com saída imediata ao satisfazer o predicado. Preservar a cobrança de espera até o teto no verde e saída antecipada com evidência no vermelho. Medir o selo completo na VM, exigindo menos de 60 s. Duração efetiva [nao verificado]. `bin/tests/test_acorda.sh:1391-1394,1401-1428`

## 7. REDs e defeitos plantados

| Caso novo | Selo | Simulação que deve morder esta cópia |
|---|---|---|
| B19_foto_registro | test_acorda.sh | Publicar abertura/fechamento durante a sondagem das travas e após consulta de unidade encerrada. Exigir verde e sucessor único. Incluir fotografia da espera anterior à publicação do resultado. `bin/acorda.py:524-559; bin/rc_sem_colher.py:450-457` |
| B20_foto_go | test_acorda.sh | Publicar PID+RC entre primeira leitura e comprovação de trava livre, inclusive `INDEFINIDO` intermediário. `bin/acorda.py:582-589` |
| B21_registro_isolamento | test_acorda.sh, test_rc_sem_colher.sh, test_colher_rc.sh | Ampliação de B18 conforme seção 2. `bin/tests/test_acorda.sh:1169-1187` |
| B22_plano_apos_volta | test_colher_rc.sh | Volta verde sem sucessor, publicação do novo plano pela colheita, despacho único e controle com recibo adulterado. `bin/tests/test_colher_rc.sh:606-631` |
| B23_pausa_pre_abertura | test_acorda.sh | Prender abertura, confirmar PID, pausar ou pulsar geração, soltar abertura. Exigir RC 71 do executor, diagnóstico com evidência, nenhuma abertura/pedido/repetição. `bin/acorda.py:433-449,659-660` |
| B24_executor_recusado | test_acorda.sh | Resposta real de formato ERRO, recuperação transitória e outra persistente até 179/180 s, inclusive plano antigo por espera de vaga. Controlar relógio. `bin/acorda.py:529-545` |
| B25_cliente_morto | test_acorda.sh | Dublê com unidade em processo separado. Matar somente cliente; flock ocupado durante unidade viva, livre após término, uma abertura/fechamento e nenhuma promoção pelo RC do cliente. `bin/tests/test_acorda.sh:1226-1245,1299-1313` |

Em B23, propagar `_abre_volta` pela saída da CLI, colher `PID… RC 71` depois das travas e publicar `divergencia.rc` com código 71 e evidência do lançador. Trata-se de recusa pré-unidade, sem fabricar um fechamento registrado. `bin/acorda.py:394-404,425-429,659-660`

**x_7:** reescrever necessariamente os trechos de 2, 4, 8, 12 e 18. Reancorar 3, 10, 13, 14 e 16 nas transições resultantes se mudarem de sítio. O 10 conserva a integridade global e passa a ser pego pelo B18 ampliado. O 19 continua cobrando repasse de geração; B23 recebe mutante próprio. `bin/acorda.py:296-299,427-429,516-559,582-601; bin/rc_sem_colher.py:499-504`

Os demais defeitos conservam suas regras. Correspondência literal futura [nao verificado].

```json
[
  {"arquivo":"bin/acorda.py","antes":"do codigo curado","depois":"usar a fotografia inicial para decidir ausência após as travas livres","caso":"B19_foto_registro","selo":"test_acorda.sh","regra":"Prova negativa posterior à exclusão. bin/acorda.py:524-559"},
  {"arquivo":"bin/acorda.py","antes":"do codigo curado","depois":"retirar a releitura da resposta GO depois da trava livre","caso":"B20_foto_go","selo":"test_acorda.sh","regra":"Confirmação atual do GO. bin/acorda.py:582-589"},
  {"arquivo":"bin/rc_sem_colher.py","antes":"do codigo curado","depois":"retornar antecipadamente ao encontrar erro global do registro","caso":"B21_registro_isolamento","selo":"test_rc_sem_colher.sh","regra":"Diagnóstico isolado das demais listas. bin/rc_sem_colher.py:997-1026"},
  {"arquivo":"bin/rc_sem_colher.py","antes":"do codigo curado","depois":"retornar o julgamento histórico antes de consultar o novo gatilho","caso":"B22_plano_apos_volta","selo":"test_colher_rc.sh","regra":"Nova autorização sobre resultado histórico válido. bin/rc_sem_colher.py:465-485"},
  {"arquivo":"bin/acorda.py","antes":"do codigo curado","depois":"devolver zero quando a pausa revoga despacho com GO confirmado","caso":"B23_pausa_pre_abertura","selo":"test_acorda.sh","regra":"Recusa 71 após GO. bin/acorda.py:433-449,659-660"},
  {"arquivo":"bin/acorda.py","antes":"do codigo curado","depois":"renovar o instante inicial da recusa a cada novo ERRO","caso":"B24_executor_recusado","selo":"test_acorda.sh","regra":"Janela finita de recuperação sem expirar reserva. bin/acorda.py:529-545"},
  {"arquivo":"bin/acorda.py","antes":"do codigo curado","depois":"encerrar o relé logo após RC do executor mesmo com unidade ativa","caso":"B25_cliente_morto","selo":"test_acorda.sh","regra":"Continuidade da lease até término da unidade. bin/acorda.py:427-430; bin/codex_admissao.py:166-176"}
]
```

## 8. Contagem da segunda volta

Estimativa de linhas que entram, incluindo substituições, e retirada de linhas da primeira volta [nao verificado].

| Arquivo | Entram código | Entram teste | Saem código | [nao verificado]
|---|---:|---:|---:|
| bin/acorda.py | 90–135 | — | 25–40 |
| bin/rc_sem_colher.py | 55–90 | — | 15–30 |
| bin/colher_rc.py | 15–25 | — | 0–5 |
| bin/tests/test_acorda.sh | — | 150–190 | — |
| bin/tests/test_rc_sem_colher.sh | — | 10–25 | — |
| bin/tests/test_colher_rc.sh | — | 35–55 | — |
| bin/tests/test_tentativa.sh | — | 0 | — |
| **Total** | **160–250** | **195–270** | **40–75** |

Retirar os ramos de retorno global, as leituras repetidas do GO e a intercepção incondicional pela reserva histórica. Compartilhar a reconciliação negativa. `bin/acorda.py:529-559,582-589,621-622; bin/rc_sem_colher.py:465-504,997-1016`

## 9. PEDIDO

PAPEL: construir  
OBRA: ESMERIL-DA-FABRICA — orquestrador, fatia 1, segunda e última volta.  
APETITE: uma volta de construção. Curar os sete bloqueios e a fila 1, segundo o teto de `app/docs/CORTES.md:2239,2244`.  
BASE: @H@. COPIA: @W@ (HEAD = BASE, limpa).  
CASO-DE-ORIGEM: volta verde com sucessor armado abre uma vez e a sessão continua esperando; vermelha acorda com evidência. `app/docs/CORTES.md:2237`

ARQUIVOS: `bin/acorda.py`, `bin/rc_sem_colher.py`, `bin/colher_rc.py`, `bin/tests/test_acorda.sh`, `bin/tests/test_rc_sem_colher.sh`, `bin/tests/test_colher_rc.sh`, `bin/tests/test_tentativa.sh` (censo C15). Outro arquivo só mediante motivo demonstrado. `bin/tests/test_tentat

[truncado em 20000 de 22806 caracteres]

## 27/12 20:58 · sessao 3f5510072e5b · CENTRAL-DE-ACAO-LISTA-F4 · construtor · origem=Code

RESUMO: verde | proximo: Code conferir RED-CERTO, plantar mutantes e rodar a suite | onde: app/chamados/services/lista_resolver_lavrada.py:345

Construção do bloco 1 entregue na cópia. A conferência é estática, sem certificação dos testes. [nao verificado]

## Decisões

- **D-8:** seleção de avisos pendentes e falhos dentro da fotografia, com confirmação por IDs no mesmo commit. `app/chamados/services/lista_resolver_lavrada.py:378,400`
- **D-9:** retenção de sete dias pela confirmação, com `skip_locked=True`. `app/chamados/services/lista_resolver_lavrada.py:337`
- **D-11:** publicação diferencial, preservando PK e carimbo das linhas iguais e renovando o controle integral. `app/chamados/services/lista_resolver_lavrada.py:229–267`
- **D-12:** resultados distintos `APLICADO`, `SIMULADO`, `OCUPADO` e `ERRO`. `app/chamados/management/commands/reconstruir_lista_resolver.py:60–80`
- **D-13b:** conferência da sessão detentora da advisory e proteção contra reentrada. `app/chamados/services/lista_resolver_lavrada.py:43–87`
- **D-15:** agregação dos diagnósticos sintéticos no comando, preservando as demais operações e o contador original. `app/chamados/management/commands/reconstruir_lista_resolver.py:16–47`
- **D-17:** três tentativas isoladas por savepoints. O produtor retorna `True` quando existe testemunha persistida e `False` quando o chamador precisa indicar leitura viva. `app/chamados/services/lista_resolver_lavrada.py:291–329`
- **D-18:** invalidação concorrente do controle protegida pela serialização do PostgreSQL em `REPEATABLE READ`. `app/chamados/services/lista_resolver_lavrada.py:280–288,368–402`
- **D-19:** simulação padrão preservada. A declaração do relógio fica para o opus. `app/chamados/management/commands/reconstruir_lista_resolver.py:54`
- **D-20:** utilizados os campos e estados existentes. `app/chamados/models.py:5747–5812`
- **D-21:** imports novos agrupados no topo, com os imports de `ponto` locais. `app/chamados/services/lista_resolver_lavrada.py:11–24,352`
- **Censo:** escritores ativos declarados e prova de idempotência vinculada à família chamado. `app/core/tests/test_contract_escritores_estado.py:16–35`, `app/core/contratos_estruturais.py:507–510`

## REDs e defeitos a plantar

Os motivos de RED abaixo são previstos pela leitura do código. Execução na BASE e morte dos mutantes [nao verificado].

| RED | Asserção ou motivo da falha na BASE | Teste | [nao verificado]
|---|---|---|
| 1 | Linha integralmente igual, inclusive carimbo | `app/chamados/tests/test_porta_chamado_e3.py:130` |
| 2 | Somente os IDs alterado e incompatível entram no `bulk_update` | `app/chamados/tests/test_reconstruir_lista_resolver.py:65` |
| 3 | Controle incompleto durante a escrita e aviso confirmado ao final | `app/chamados/tests/test_reconstruir_lista_resolver.py:85` |
| 4 | Primeiro aviso confirmado, segundo pendente e confirmação antiga preservada | `app/chamados/tests/test_reconstruir_lista_resolver.py:108` |
| 5 | Conjunto de UUIDs igual a `{a, b}`. Produtor ausente na BASE | `app/chamados/tests/test_porta_chamado_e3.py:46` |
| 6 | Aviso presente dentro do atomic e ausente após rollback. Produtor ausente na BASE | `app/chamados/tests/test_avisos_resolver.py:40` |
| 7 | Fato persistido e aviso em `('falha', 'inesperado')` | `app/chamados/tests/test_avisos_resolver.py:59` |
| 8 | Fato persistido, controle `('controle_incompleto', None)` | `app/chamados/tests/test_avisos_resolver.py:69` |
| 9 | Retorno falso, fato persistido e três causas registradas | `app/chamados/tests/test_avisos_resolver.py:81` |
| 10 | Aviso falho confirmado e erro limpo | `app/chamados/tests/test_reconstruir_lista_resolver.py:85` |
| 11 | `modo == 'OCUPADO'` com fotografia anterior preservada | `app/chamados/tests/test_reconstruir_lista_resolver.py:332` |
| 12 | Fotografia anterior preservada após queda antes do commit | `app/chamados/tests/test_reconstruir_lista_resolver.py:382` |
| 13 | Somente confirmados antigos e destravados expurgados | `app/chamados/tests/test_avisos_resolver.py:91` |
| 14 | Nenhum lote gravado após perda da advisory ou sessão | `app/chamados/tests/test_reconstruir_lista_resolver.py:141,160` |
| 15 | Um registro agregado com total 8, duas perguntas e duas direções | `app/chamados/tests/test_avisos_resolver.py:156` |
| 16 | Exceção da ata registrada individualmente, resumo emitido e coletor removido | `app/chamados/tests/test_avisos_resolver.py:170` |
| 17 | Publicação incompatível revertida, controle incompleto | `app/chamados/tests/test_reconstruir_lista_resolver.py:122` |

### Mutantes para a sessão plantar

| RED | Trecho vigente → defeito a plantar |
|---|---|
| 1 | `if list(_metadados_invalidos(anterior, linha.lista_lavrada_em)) or next(_campos_divergentes(linha, anterior), None):` → `if True:` |
| 2 | `if linha.versao_lista != VERSAO_LISTA:` → `if False:` |
| 3 | Inverter a ordem de `_persistir(lotes, existentes)` e `_garantir_controle(agora, controle, integral=integral)`. |
| 4 | `filter(pk__in=ids)` → `filter(colaborador_id__in=AvisoResolver.objects.filter(pk__in=ids).values('colaborador_id'))`. A confirmação antiga da mesma pessoa denuncia o alcance indevido. |
| 5 | `chave_evento = uuid4() if chave_evento is None else UUID(str(chave_evento))` → `chave_evento = uuid4()` |
| 6 | Primeiro `AvisoResolver.objects.bulk_create([aviso], ignore_conflicts=True)` → `transaction.on_commit(lambda: AvisoResolver.objects.bulk_create([aviso], ignore_conflicts=True))` |
| 7 | Primeiro `with transaction.atomic():` do produtor → `with transaction.atomic(savepoint=False):` |
| 8 | Segundo `with transaction.atomic():` do produtor → `with transaction.atomic(savepoint=False):` |
| 9 | `return False` no final do produtor → `return True` |
| 10 | `aviso_estado__in=('pendente', 'falha')` → `aviso_estado='pendente'` |
| 11 | `escrever({}, 'OCUPADO')` → `escrever({}, 'APLICADO')` | [nao verificado]
| 12 | `_confirmar_avisos(ids, agora)` → `transaction.on_commit(lambda: _confirmar_avisos(ids, agora))` |
| 13 | `aviso_confirmado_em__lte=agora - timedelta(days=7)` → `criado_em__lte=agora - timedelta(days=7)` |
| 14 | `conferir()` imediatamente antes de `_persistir(lotes, existentes)` → `pass`. |
| 15 | `grupos[motivo, '/'.join(direcao.groups())][int(pergunta)] += 1` → executar essa linha somente quando a pergunta já existe no coletor ou quando o coletor está vazio. |
| 16 | Primeiro `return True` de `coletar` → `return False`, suprimindo operações individuais. |
| 17 | `cursor.execute('SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, ' + modo)` → `cursor.execute('SET TRANSACTION ISOLATION LEVEL READ COMMITTED, ' + modo)` | [nao verificado]

Sítios dos mutantes 1–14 e 17 em `app/chamados/services/lista_resolver_lavrada.py:175–402`, exceto 11, em `app/chamados/management/commands/reconstruir_lista_resolver.py:77–80`. Mutantes 15–16 em `app/chamados/management/commands/reconstruir_lista_resolver.py:21–33`.

Mutantes complementares da trava:

- `if chave not in travadas:` → `if True:`
- Suprimir a conferência `if connection.connection is not sessao or sessao.closed:` de `conferir()`.

Ambos cobrados por `app/chamados/tests/test_avisos_resolver.py:120`.

## Apetite

Linhas que entram, incluindo o arquivo novo.

| Categoria | Linhas | Teto |
|---|---:|---:|
| Produto e contrato estrutural | 218 | 300 |
| Testes e censo | 349 | 350 | [nao verificado]

Contagem obtida por `git diff --numstat` e pelas 183 linhas de `app/chamados/tests/test_avisos_resolver.py`.

## Conferência pendente

- AST válido nos sete arquivos alterados e `git diff --check` sem ocorrências.
- RED executado, mutantes mortos, suíte inteira e OPUS final [nao verificado]. [nao verificado]
- Comportamento concorrente efetivo em PostgreSQL, duração da publicação e resumo dos 377 registros reais [nao verificado].
- Validação e instalação do cron [nao verificado].

**LEI-AKITA:** origem=app/chamados/services/lista_resolver_lavrada.py:345, testemunha=app/chamados/services/resolver.py:128, RED=1–17 acima, quem-mais-le=app/chamados/services/resolver.py:168 e bin/cron_run.sh:19, juizes novos=0, padrao=Single Source of Truth.

## 27/12 20:58 · sessao c1d944c5e1be · ESCOPO-POR-BASE · leitura · origem=Code

RESUMO: achado | proximo: construir A CHAVE com o censo ampliado, na vez do aval, depois de declarar a autoridade existente | onde: app/docs/CORTES.md:2871-2882.

# PARTE A — Dossiê

## 1. Regra da fatia

O corte vigente restringe a escrita das permissões e dos dados da conta superusuária, preserva as demais operações e fixa uma volta depois da primeira leitura. `app/docs/CORTES.md:2871`.

Há três classes de operação:

- **Escrita de privilégio:** exige superusuário.
- **Escrita de credencial ou dados de conta:** exige superusuário quando o alvo é superusuário. Para alvo comum, mantém a autorização atual.
- **Operações ordinárias de colaboradores:** conservam as autorizações atuais, inclusive quando produzem alterações derivadas na conta comum.

Fonte das três classes: `app/docs/CORTES.md:2871,2881`.

### Autoridade existente

A casa já responde à pergunta necessária em `tem_acao(user)` sem argumentos. Um usuário autenticado, ativo e superusuário obtém `True`. Uma conta comum obtém `False`, porque o conjunto de ações procuradas fica vazio. O decorador `acao_required()` reutiliza essa função. `app/colaboradores/mixins.py:315-341`.

Essa será a pergunta da chave. Preserva as 33 ações existentes, dispensa um codename novo e evita tocar `mixins.py`, que está na raia da fatia 1. `app/colaboradores/mixins.py:315-325`, `app/docs/CORTES.md:2841,2881`.

A cópia não contém metadados Git utilizáveis. A identidade entre o HEAD e o hash informado, assim como a limpeza da cópia, ficam **[nao verificado]**.

## 2. Censo dos escritores

O censo seguiu escritas de `User`, `Group`, `Permission`, `Setor`, perfil, relações M2M, credenciais e sessões, incluindo serviços, administração e comandos. O contrato estrutural atual já identifica famílias `Colaborador`, `LigacaoConta` e `Setor`, mas sua cobertura precisa ser ampliada para as escritas nativas de autenticação. `app/core/portas.py:458-468`, `app/core/censo_escritas.py:41-76`.

Nas tabelas seguintes:

- **G** significa a autorização atual por `gerir_usuarios`.
- **S** significa `tem_acao(ator)` verdadeiro.
- **A** significa a autorização atual da operação, acrescida de S quando o alvo for superusuário.

A exigência decorre de `app/docs/CORTES.md:2871` e a implementação da pergunta de `app/colaboradores/mixins.py:315-325`.

### 2.1. Contas, setores e quadro

| Porta | Escrita e autorização atual | Exigência |
|---|---|---|
| E01 | Vincular ou desvincular setor de conta. G, com restrição ao próprio usuário. `app/core/views_usuarios.py:191-215` | S, preservada a restrição ao próprio usuário. |
| E02 | Conceder ou retirar direito no quadro. GET e POST usam G. `app/core/views_quadro.py:13-69` | GET continua G. POST exige S. |
| E03 | Criar setor, com semeadura pelo sinal. G. `app/core/views_usuarios.py:239-260` | S. |
| E04 | Renomear setor. G. `app/core/views_usuarios.py:356-373` | S. |
| E05 | Ativar ou desativar setor. G. `app/core/views_usuarios.py:374-380` | S. |
| E06 | Excluir setor. G. `app/core/views_usuarios.py:381-388` | S, com as recusas existentes. |
| E07 | Criar conta da equipe, gravando senha, grupos, `is_staff` e eventualmente `is_superuser`. G. Hoje há restrição adicional apenas para determinados perfis. `app/core/views_usuarios.py:262-321` | S para todos os perfis. |
| E08 | Conceder ou revogar superusuário. Já exige a marca `is_superuser` e impede alteração de si próprio. `app/core/views_usuarios.py:70-89` | S, mantendo as recusas atuais. Nenhuma revogação de produção pela implantação. |
| E09 | Alterar nome, sobrenome e e-mail da conta. G. `app/core/views_usuarios.py:324-340` | A. |
| E10 | Emitir senha provisória de conta da equipe. G. `app/core/views_usuarios.py:341-346`, `app/core/credenciais.py:185-194` | A. |
| E11 | Bloquear ou desbloquear conta da equipe. G. `app/core/views_usuarios.py:347-353`, `app/core/credenciais.py:196-204` | A. |

As portas de escrita acima devem recusar antes de alterar o objeto, relações, senha ou trilha de sucesso. Nas portas JSON, a recusa é HTTP 403 com mensagem. Nas portas HTML e HTMX, usa-se a resposta de ação existente, observando que o 204 de HTMX pode transportar uma mensagem de erro. `app/core/views_quadro.py:13-15`, `app/core/respostas.py:123-180`.

Os antigos endereços de listagem, edição, reset e criação de usuário redirecionam para a tela atual. Devem continuar sem constituir escritores independentes. `app/core/views_usuarios.py:21-32,64-66`, `app/core/urls.py:82-100`.

### 2.2. Cadastro e aplicativo do colaborador

| Porta | Escrita e autorização atual | Exigência |
|---|---|---|
| E12 | Alterar perfil do colaborador e `User.is_staff`. G. `app/colaboradores/views.py:1727-1737`, `app/core/credenciais.py:126-147` | S, inclusive para colaborador sem conta. |
| E13 | Alterar CPF, sincronizando `User.username`. `editar_cadastro`. `app/colaboradores/views.py:1476-1477,1533-1553,1584-1587` | A para a mudança de login. Cadastro ordinário preservado. |
| E14 | Redefinir senha para CPF. G. `app/colaboradores/views.py:1744-1754`, `app/core/credenciais.py:47-64` | A. |
| E15 | Definir senha provisória manual. G. `app/colaboradores/views.py:1827-1846`, `app/core/credenciais.py:67-81` | A. |
| E16 | Bloquear ou desbloquear acesso do colaborador. `toggle_acesso`. `app/colaboradores/views.py:1852-1861`, `app/core/credenciais.py:84-97` | A. |
| E17 | Resetar onboarding, foto, token e dispositivos. G. `app/colaboradores/views.py:1759-1773`, `app/core/credenciais.py:150-182` | A. |
| E18 | Disparar onboarding individual e em massa. G. `app/colaboradores/views.py:1783-1818` | G para comuns. S para alteração de alvo superusuário. No lote, informar alvos protegidos recusados. |
| E19 | Desligar colaborador e bloquear sua conta por dentro. `editar_cadastro`. `app/colaboradores/views.py:1669-1699`, `app/colaboradores/services/desligamento.py:208-232` | Manter desligamento comum. Proteger previamente a alteração de uma eventual conta superusuária vinculada. |
| E20 | Reativar colaborador e liberar a conta. `editar_cadastro`. `app/colaboradores/services/desligamento.py:315-345` | Manter reativação comum. Mesma proteção do alvo superusuário. |
| E21 | Admitir colaborador e criar conta pessoal com senha inicial. `editar_cadastro`. `app/colaboradores/views.py:1334-1335,1415-1446` | Preservar. A conta nasce sem privilégio de equipe. |
| E22 | Trocar a própria senha na web e nos dois caminhos da API. `app/core/views.py:279-323`, `app/api/views.py:2864-2928`, `app/api/views_core.py:1187-1251` | Preservar autenticação do dono, senha atual e tratamento da sessão. |

**Achado adicional de concorrência:** `salvar_inteiro()` e `salvar_reativacao()` fazem `save()` completo. Um objeto carregado antes de uma alteração autorizada de perfil pode regravar o perfil antigo. O escritor deve preservar no banco os campos de privilégio que a operação ordinária não modifica. `app/colaboradores/services/colaborador.py:152-161,184-200`.

A mesma precaução vale para saves completos de `User` nos escritores de senha. `app/core/credenciais.py:54-55,70-71,222-223`.

### 2.3. Ligação da pessoa à conta

A ligação é dado da conta e aceita contas de gestão superusuárias. A associação, hoje, não concede direitos nem troca senha. `app/colaboradores/services/estrutura.py:325-332,396-419`, `app/core/views_supervisao_campo.py:52-65`, `app/colaboradores/tests/test_ligacao_conta.py:214`.

| Porta | Hoje | Exigência |
|---|---|---|
| E23 | Ligar conta livre a uma pessoa. G. `app/core/views_supervisao_campo.py:212-220,253-263`, `app/colaboradores/services/estrutura.py:396-419` | A sobre a conta escolhida. |
| E24 | Desligar ou trocar conta vinculada. G. `app/colaboradores/services/estrutura.py:435-451` | A sobre a conta atual e sobre a substituta. |
| E25 | Excluir supervisor, redistribuindo postos e encerrando ligação. G. `app/core/views_supervisao_campo.py:224-243,253-263` | A sobre a conta que será desligada, antes da primeira alteração de postos. |

A recusa por postos ainda vinculados, a atomicidade da troca e as unicidades permanecem exigidas. `app/colaboradores/services/estrutura.py:340-366,435-451`, `app/colaboradores/models.py:670-690`, `app/docs/CORTES.md:2235`.

A ocorrência concreta de superusuário ligado a colaborador em produção é **[nao verificado]**.

### 2.4. Django Admin

O `/admin/` está montado nas configurações principal, CI e pública. A aplicação instala `django.contrib.auth`. `app/config/urls.py:24`, `app/config/urls_ci.py:6`, `app/config/urls_public.py:7`, `app/config/settings/base.py:10-11`.

O censo da cópia não encontrou substituição própria de `UserAdmin` e `GroupAdmin`. O funcionamento exato dos formulários e das permissões nativas da dependência instalada fica **[nao verificado]**. A árvore declara Django 5.2.14. `app/requirements.txt:13`.

O contrato precisa provar estas portas reais com o Django carregado na cópia de construção:

| Porta | Escrita abrangida | Exigência |
|---|---|---|
| E26 | Adicionar usuário pelo admin. | S para criação administrativa de conta da equipe. |
| E27 | Alterar `groups`, inclusive setor e grupos soltos. | S. |
| E28 | Alterar `user_permissions`, inclusive permissões administrativas nativas. | S. |
| E29 | Alterar `is_staff`. | S. |
| E30 | Alterar `is_superuser`. | S. |
| E31 | Alterar login, e-mail, nome ou outros dados de alvo superusuário. | S. |
| E32 | Alterar senha, inclusive pela página específica de senha do admin. | A. |
| E33 | Alterar `is_active`. | A. |
| E34 | Excluir usuário, individualmente ou em massa. | S quando houver superusuário ou retirada de relações de privilégio. |
| E35 | Criar, editar ou excluir Group, incluindo permissões e membros. | S. |
| E36 | Inline, M2M reversa ou ação em massa que produza qualquer das escritas anteriores. | Mesma exigência do dado escrito. |

Fundamento das exigências: `app/docs/CORTES.md:2871,2881`. Molde local das recusas de escrita no Django Admin: `app/core/admin.py:46-75`.

A abertura das fichas nativas conserva a autorização de leitura já existente. A fatia não concede acesso administrativo a quem hoje não o possui. Os campos protegidos devem aparecer em leitura, e o POST forjado deve ser recusado. `app/core/admin.py:32-75`, `app/docs/CORTES.md:2871,2881`.

Já existe proteção integral de leitura para `ColaboradorAdmin`, incluindo perfil e usuário relacionado. Deve continuar assim. `app/colaboradores/admin.py:47-71`.

### 2.5. Comandos, sinais, automações e cargas

| Porta | Hoje | Exigência |
|---|---|---|
| E37 | `setup_grupos` cria `dp_rh`, `admin_ti`, `gestor` e acrescenta `admin_ti` a todos os staff, sem ator Django. `app/core/management/commands/setup_grupos.py:8-17` | Autenticação explícita de S antes de qualquer escrita. |
| E38 | `suporte_hasner --instalar` cria setor e acrescenta o usuário indicado ao grupo. `--por` identifica um usuário sem comprovar sua autorização. `app/pautas/management/commands/suporte_hasner.py:41-94` | Autor S autenticado, separado do usuário beneficiário. |
| E39 | `diagnostico_login --reset` chama o escritor de senha. `app/colaboradores/management/commands/diagnostico_login.py:23-35` | Manter comuns. Recusar alvo super sem S autenticado. |
| E40 | `regerar_senhas_iniciais --apply` redefine senhas em lote. `app/colaboradores/management/commands/regerar_senhas_iniciais.py:21-25,40-73` | Mesma proteção por alvo. Informar recusas e preservar o dry-run. |
| E41 | `garantir_user_sistema` cria conta técnica e pode normalizar `is_active`, `is_staff` e `is_superuser` de conta existente. `app/core/management/commands/garantir_user_sistema.py:13-43` | Preservar garantia da conta técnica comum. Recusar normalização que retire superusuário. |
| E42 | `health_crawl` cria sessão diretamente com ID e hash do usuário, escolhendo contas pelos grupos. `app/core/management/commands/health_crawl.py:77-103` | Excluir superusuários da seleção automática e proteger a criação de sessão diretamente. Preservar crawler comum. |
| E43 | Efetivação agendada do desligamento. `app/colaboradores/management/commands/efetivar_desligamentos_agendados.py:45-56` | Manter execução comum e respeitar a autorização do ato original quando houver alvo protegido. |
| E44 | Provisionamento de tenant pela web, criando setores e primeiro superusuário. Já tem guarda de superusuário. `app/tenants/views.py:21,42-67`, `app/tenants/bootstrap.py:13-42` | Conservar guarda e bootstrap atômico. |
| E45 | Provisionamento do tenant vazio pela CLI. `app/tenants/management/commands/criar_cliente.py:7-37`, `app/tenants/bootstrap.py:19-24` | Conservar a inicialização de infraestrutura e a recusa de execução sobre tenant já inicializado. |

Um parâmetro com nome de usuário não autentica o ator do comando. A decisão técnica é reutilizar autenticação Django e entrada protegida da senha, cujo molde de prompt já aparece no provisionamento. `app/api/login_helpers.py:130-165`, `app/tenants/management/commands/criar_cliente.py:21`.

O acesso efetivo de uma conta comum ao shell, ao processo de deploy ou ao banco é **[nao verificado]**. [nao verificado]

#### Escritas derivadas e históricas

- O sinal de `Setor` cria ou atualiza Group, semeia permissões e remove Group na exclusão. Fecha-se a origem que permite a escrita do setor, preservando o sinal como escritor derivado. `app/colaboradores/signals.py:9-43`, `app/colaboradores/mixins.py:347-392`.
- As migrations históricas semeiam permissões e grupos. Algumas reversões excluem permissões. Permanecem intactas. `app/colaboradores/migrations/0034_catalogo_acoes_rbac.py:29-50`, `app/colaboradores/migrations/0035_catalogo_acoes_rbac_2.py:22-41`, `app/colaboradores/migrations/0036_acao_ver_relatorios.py:4-14`, `app/colaboradores/migrations/0037_acoes_folha_ferias_comunicados.py:20-38`, `app/colaboradores/migrations/0038_acoes_classe2_residuais.py:24-38`, `app/colaboradores/migrations/0055_acao_autorizar_he.py:28-43`, `app/colaboradores/migrations/0058_acao_gestao_campo.py:5-16`.
- A criação histórica da conta técnica está em `app/core/migrations/0003_user_sistema.py:9-17`.
- A máscara da sombra altera nomes, login e e-mail. Tem verificação do banco configurado e do banco efetivo. Preservar essa delimitação. `bin/sombra_mascara.py:36-39,60-77`.
- A carga semanal grava regras de jornada com `gerir_usuarios`. Não grava conta, setor ou permissão. `app/core/services/carga_semanal.py:24-31,64-132`.
- O copiloto entrega propostas para aplicação pelo usuário autenticado. Seu despachante atual enumera operações de férias, escala, declarações, cobrança, ausência e lote de chamados. Nenhum escritor da chave foi identificado nesse despachante. `app/core/views_ia.py:7-11,159-174`.
- O smoke de chamados cria usuários de teste e exige banco de teste. Preservá-lo. `app/chamados/management/commands/smoke_chamados.py:31-45,69-72`.

Outras importações externas, fixtures operacionais fora da árvore ou manipulações SQL em produção são **[nao verificado]**.

## 3. O que não muda

| Operação preservada | Sítio em que um corte largo quebraria a operação |
|---|---|
| Lista da equipe, ficha de usuário, ficha de setor e quadro em leitura | Colocar S em `_requer_admin` ou no início de `quadro_setores_api` também fecharia o GET. `app/core/views_usuarios.py:16-17,93-125,148-187,217-236`, `app/core/views_quadro.py:13-69`. |
| Lista de usuários colaboradores | Trocar G por S na leitura da página. `app/colaboradores/views.py:1713-1721`. |
| Dados ordinários, senha e bloqueio de conta comum da equipe | Colocar S antes do despacho inteiro de `ficha_usuario_acao`. `app/core/views_usuarios.py:324-353`. |
| Reset para CPF, senha provisória e bloqueio de conta pessoal comum | Colocar S incondicionalmente em `credenciais.py`. `app/core/credenciais.py:47-123`. |
| Onboarding comum, individual e em massa | Restringir por inteiro as portas atuais de G. `app/colaboradores/views.py:1759-1818`. |
| Admissão e senha inicial do colaborador | Barrar genericamente `User.objects.create_user`. `app/colaboradores/views.py:1415-1446`. |
| Desligamento imediato e agendado | Barrar `definir_acesso` sem considerar alvo e a origem do ato. O desligamento efetivo chama o serviço com `request=None`. `app/colaboradores/services/desligamento.py:231`. |
| Reativação | Barrar `definir_acesso` ou o save de situação. `app/colaboradores/services/desligamento.py:315-345`. |
| Troca da própria senha | Barrar genericamente `set_password`. `app/core/credenciais.py:207-231`. |
| Ligação comum, retirada comum, troca comum e gestão dos postos | Restrição global de G para S na Gestão de campo. `app/core/views_supervisao_campo.py:189-263`. |
| Carga semanal | Redefinir globalmente a resposta de `gerir_usuarios`. `app/core/services/carga_semanal.py:24-31`. |

Na admissão, o escritor cria o login pessoal com CPF e senha inicial, associa o colaborador e marca a troca obrigatória. A chamada exibida não concede grupo, `is_staff` ou `is_superuser`. `app/colaboradores/views.py:1415-1446`.

## 4. Escalada em dois passos

| Caminho | Fechamento |
|---|---|
| Alterar senha de superusuário, autenticar-se com a senha recém-definida | Proteger o alvo em todas as portas de reset, inclusive cadastro e admin. `app/core/views_usuarios.py:341-346`, `app/core/credenciais.py:47-81,185-194`. |
| Alterar e-mail ou login de superusuário, usar recuperação ou autenticação | Proteger ambos os campos, inclusive CPF que sincroniza login. `app/core/views_usuarios.py:334-340`, `app/colaboradores/views.py:1585-1587`. |
| Obter primeiro uma conta pessoal, depois promovê-la | Admissão permanece acessível. A promoção de perfil e `is_staff` exige S. `app/colaboradores/views.py:1415-1446,1727-1737`, `app/core/credenciais.py:126-147`. |
| Conceder a si direito direto ou grupo com permissões administrativas, depois alterar outro usuário | Proteger Group, `user_permissions`, `groups` e flags no admin; testar com permissões nativas de administração já concedidas ao atacante. `app/config/urls.py:24`, `app/docs/CORTES.md:2871`. |
| Obter grupo solto por comando e usar a posição administrativa | Proteger `setup_grupos` e `suporte_hasner --instalar`. `app/core/management/commands/setup_grupos.py:8-17`, `app/pautas/management/commands/suporte_hasner.py:69-94`. |
| Usar sessão comum aberta antes da chave | Perguntar novamente ao ator vigente em cada POST. Uma sessão anterior não dá resposta S. `app/colaboradores/mixins.py:315-325`, `app/config/settings/base.py:57-60`. |
| Produzir sessão de superusuário pelo crawler | Retirar superusuário da seleção e recusar criação direta de sua sessão sem autorização. `app/core/management/commands/health_crawl.py:77-103`. |
| Carregar objeto comum, outro ator promover a conta, salvar objeto antigo por cima | Trava e releitura do alvo antes da escrita protegida, atualização somente dos campos da operação. `app/core/credenciais.py:54-55,70-71,222-223`, `app/colaboradores/services/colaborador.py:152-161`. |

O link WebView encontrado é de autenticação temporária do próprio usuário, com consumo e login. Não é redefinição de senha. `app/api/views.py:2996-3017`, `app/core/views.py:1242-1259`.

Uma porta externa de recuperação de senha por e-mail e sessões superusuárias previamente comprometidas são **[nao verificado]**.

## 5. A tela

A resposta da porta deve alimentar os controles exibidos, usando `tem_acao` como autoridade. `app/docs/LEIS-UI.md:23-25`, `app/colaboradores/mixins.py:315-325`.

| Tela | Para conta comum com G |
|---|---|
| Contas da equipe | Retirar criação de conta e setor. Preservar tabela e gavetas. `app/templates/core/config/usuarios_ad.html:8-42,91-98`. |
| Ficha da conta | Retirar vincular/desvincular setor. Para alvo superusuário, dados em leitura e sem senha provisória ou bloqueio. `app/templates/core/config/_ficha_usuario.html:15-65`. |
| Ficha de setor | Nome, estado, matriz e membros em leitura. Retirar edição, exclusão e alternância do quadro. `app/templates/core/config/_ficha_setor.html:10-39,50-62`. |
| Quadro geral | Manter matriz visível, sem controle editável de direitos. `app/templates/core/config/usuarios_ad.html:361

[truncado em 20000 de 54694 caracteres]

_7670 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
