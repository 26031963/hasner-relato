# CODEX-ESTADO

> Ultima resposta processada: **28/12/2026 02:53** · publicado em **28/12/2026 02:54** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 28/12 02:53 · sessao 651831805d79 · ESCOPO-POR-BASE · construtor · origem=Code

RESUMO: verde | produto 58 de 60, teste 120 de 120 | proximo: Code executar RED-CERTO, mutantes e suíte | onde: app/core/credenciais.py:253

## Entrega

- **P1:** promoção troca a senha na mesma transação, apresenta a provisória ao promotor e invalida tokens WebView pendentes. Rebaixamento conserva a senha. `app/core/views_usuarios.py:99`, `app/core/admin.py:170`, `app/core/credenciais.py:253`
- **P2:** sucesso devolve JSON e o clique apresenta a senha ou recarrega a ficha. `app/core/views_usuarios.py:105`, `app/templates/core/config/usuarios_ad.html:190`
- **P3:** cron consuma a intenção gravada pelo escritor compartilhado de acesso. `app/colaboradores/services/desligamento.py:186`, `app/core/credenciais.py:156`
- **P4:** as quatro portas do Admin travam Colaborador antes de User. `app/core/admin.py:137,154,163,177,185`
- **P5:** CPF relido sob trava, com exceção da alteração expressa pelo cadastro. `app/colaboradores/services/colaborador.py:164`, `app/colaboradores/views.py:1603`
- **P6:** retirado pelo teto de testes, conforme a ordem do brief. `app/templates/colaboradores/partials/painel_colaborador.html:163`

## REDs e mutantes para plantar

Todos os resultados de execução abaixo estão **[nao verificado]**.

| Prova | Trecho da cura | Defeito a plantar |
|---|---|---|
| P1 · Promoção web, teste linha 160 | `senha_temp = credenciais.senha_de_promocao(user, request) if user.is_superuser else None` | `senha_temp = None` | [nao verificado]
| P1 · Promoção Admin, teste linha 160 | `if change and obj.is_superuser and 'is_superuser' in form.changed_data:` | `if False and change and obj.is_superuser and 'is_superuser' in form.changed_data:` | [nao verificado]
| P1 · WebView, teste linha 160 | `atual.tokens_webview.filter(usado_em__isnull=True).update(usado_em=timezone.now())` | Retirar essa linha | [nao verificado]
| P1 · Sigilo, teste linha 160 | `depois={'mecanismo': 'temporaria_gerada'}` | `depois={'mecanismo': 'temporaria_gerada', 'senha': senha_temp}` | [nao verificado]
| P1 · Rebaixamento, teste linha 151 | `senha_temp = credenciais.senha_de_promocao(user, request) if user.is_superuser else None` | `senha_temp = credenciais.senha_de_promocao(user, request)` | [nao verificado]
| P2 · Navegador, teste linha 191 | `return JsonResponse({'ok': True, 'username': user.username, 'senha_temp': senha_temp})` | `return resposta_acao(request, ok=True, msg='Nivel de ' + user.username + ' atualizado.', redirect_url=reverse('core:editar_usuario_admin', args=[uid]))` | [nao verificado]
| P3 · Cron, teste linha 323 | Escolha de `conta` em `desligamento.py:186-187` | `conta = credenciais._travar_alvo(dono.usuario_id, ator)` | [nao verificado]
| P4 · Individual, teste linha 481 | `credenciais._travar_colaboradores_das_contas([obj.pk])` | Retirar a chamada e seu `if obj is not None:` | [nao verificado]
| P4 · Lote, teste linha 481 | Aquisição em `admin.py:186-188` | Substituir as três linhas por `contas = list(queryset.select_for_update().order_by('pk'))` | [nao verificado]
| P5 · CPF antigo, teste linha 546 | `reservados.add('cpf')` | Substituir por `pass` | [nao verificado]
| P5 · CPF intencional, teste linha 677 | `salvar_inteiro(colaborador, 'cadastro', cpf_trocou=_cpf_trocou)` | `salvar_inteiro(colaborador, 'cadastro')` | [nao verificado]

Referências dos testes na tabela relativas a `app/core/tests/test_chave_contas.py`.

## Testes vizinhos [nao verificado]

- RED10 exige agora HTTP 200 no sucesso e conserva 302 na recusa. `app/core/tests/test_chave_contas.py:151`
- RED22 foi ampliado para executar o comando duas vezes na data agendada. `app/core/tests/test_chave_contas.py:323`
- As contraprovas de credenciais comuns, CPF intencional e desligamento/reativação permanecem disponíveis ao Code. `app/core/tests/test_chave_contas.py:650,677,687`

## Conferência

- HEAD conferido na BASE `8af092ee400f28c9513ca0571c6d62b5d15af4d4`. Diff na cópia, sem commit.
- Sintaxe Python conferida por AST. `git diff --check` sem ocorrências.
- Censo de escritas de privilégio com contagens iguais às da base. `app/core/portas.py:548-565`
- Suíte, REDs efetivos, mutantes, Chromium, concorrência de emissão/consumo WebView e troca obrigatória no login nativo do Django Admin **[nao verificado]**. [nao verificado]

Certificação pendente do Code e do opus final.

## 28/12 02:50 · sessao 550825264943 · ESMERIL-DA-FABRICA · verificador · origem=Code

RESUMO: bloqueia 7 | fila 3 | commit 395aee579de17dde6832c2e0eb0bd3c759fc866d | proximo: segunda volta do construtor | onde: bin/runner_bancada/teste.py:186

## 1. Os 12 casos

| Caso | Laudo de origem | Veredito da leitura |
|---|---|---|
| 01 | x_5 §1, `acorda.py:547-559` | **Falha.** O fechamento ocorre antes da primeira leitura da recuperação. A corrida da fotografia antiga fica descoberta. `teste.py:192-200` | [nao verificado]
| 02 | x_5 §2, `acorda.py:582-589` | Passa. Fechamento anterior à confirmação do lançamento. `teste.py:203-211` | [nao verificado]
| 03 | x_5 §3, `rc_sem_colher.py:997-1026` | Passa. Registro inválido, vermelho independente e despacho de terceira obra. `teste.py:214-219` | [nao verificado]
| 04 | x_5 §4, `rc_sem_colher.py:460-485` | **Falha.** Publica verde inicial sem reserva histórica, justamente a condição que provocava a recusa antiga. `teste.py:222-228` | [nao verificado]
| 05 | x_5 §5, `acorda.py:433-449` | Passa. Pausa posterior à criação do processo, anterior à abertura, com recusa 71. `teste.py:231-250` | [nao verificado]
| 06 | x_5 §6, `acorda.py:529-545` | Passa. Falha efetiva do Popen, destino e aviso. `orquestrador.py:255-265`, `teste.py:253-256` | [nao verificado]
| 07 | x_5 §7, `tentativa.py:154-168` | **Falha.** Mata o pai depois da saída da execução, solta imediatamente o fechamento e não sustenta a disputa pela vaga. `trabalho.py:88-90`, `teste.py:259-272` | [nao verificado]
| 08 | x_6 A, `acorda.py:434-442,558-591` | Passa. Filho sem resposta sobrevive à morte do pai, vence e tenta abrir tarde. `teste.py:275-285` | [nao verificado]
| 09 | x_6 B, `acorda.py:444-451` | **Falha.** Inválido e contraditório percorrem a mesma finalização atômica. Inconclusivo simplesmente termina. A recuperação diante de condição persistentemente inconclusiva fica descoberta. `trabalho.py:38-40,74-83`, `teste.py:288-294` | [nao verificado]
| 10 | x_6 C, `rc_sem_colher.py:482-491` | Passa pelo equivalente contratado. Consumo, estrago posterior, reconhecimento e tentativa de reutilização. `teste.py:297-308` | [nao verificado]
| 11 | x_6 D, `acorda.py:536-542` | Passa. Nova autorização sobre o mesmo verde após recusa. `teste.py:311-316` | [nao verificado]
| 12 | x_6 E, `rc_sem_colher.py:276-278,628-638` | Passa. Resultado posterior reconhecido e evidência vermelha anterior preservada. `teste.py:319-333` | [nao verificado]

**Bloqueio 1.** Os casos 01, 04, 07 e 09 admitem implementações com os defeitos equivalentes antigos. A conta de 12 casos demonstrados é indevida. `teste.py:186-200,222-228,259-272,288-294,578-582` [nao verificado]

## 2. Quedas e contagem

**Bloqueio 2.** A descoberta omite as fronteiras particulares de publicação posterior, reconhecimento do estrago, reutilização do verde, retomada após pausa, nova autorização após recusa e concorrência entre dois orquestradores. Exclui expressamente as gravações do ator teste. `teste.py:455-493,601-605` [nao verificado]

**Bloqueio 3.** A máquina pode contabilizar uma queda fora do ponto e aprovar um destino incorreto.

- Se o pai original já terminou, `pulsa` cria outro e o mata sem esperar sua chegada à barreira. Registra o ponto como atingido. `teste.py:95-105` [nao verificado]
- A procura aceita eventos históricos. Uma ocorrência anterior pode satisfazer a próxima queda, e a deduplicação ignora o caminho de recuperação. `teste.py:95,585-589` [nao verificado]
- Uma queda anterior ao commit da reserva pode terminar indevidamente em `ABERTURA_INCERTA` e passar. A mesma tolerância alcança uma autorização independente do cenário misto. `teste.py:478-485` [nao verificado]
- A conferência após quedas encadeadas ocorre somente ao final da cadeia. O aviso de `SEM_FIM` após abertura também escapa à conferência genérica. `teste.py:146-163,477-493` [nao verificado]
- Entre o Popen efetivo e a gravação do rastro existe uma janela sem observação independente da criação. `orquestrador.py:259-266`

Os 173 pontos e zero falhas são a saída fornecida. Quantos correspondem efetivamente à fronteira anunciada [nao verificado]. `x_4_rodada.txt:1`

## 3. Sete regras e banco

**Bloqueio 4 — prazo na abertura.** Suspender o filho em `abrir/antes_commit`, matar o pai, religar, manter a transação suspensa até vencer a reserva e liberar o filho. Ele confirma abertura e consumo vencidos, depois sai sem executar. A recuperação pode ter saído 81 enquanto aguardava a transação. `trabalho.py:21-27,64-68`, `orquestrador.py:131-145,216-220,299-305`

**Bloqueio 5 — erro do banco perdido pelo pai.** Suspender o pai após Popen e o filho no nascimento. Ocupar o banco, liberar o filho e aguardar sua saída 81. Liberar banco e pai. O pai confirma o lançamento, descarta o código de saída do filho, encerra posteriormente a reserva e pode sair zero. A mesma perda de diagnóstico alcança erros 82 e 83 do filho. `trabalho.py:56-59,103-104`, `orquestrador.py:267-293,299-305`

| Regra | Conferência |
|---|---|
| Uma abertura por autorização | Transações e chaves protegem a disputa entre duas cópias. Duplicação pelo caminho normal [nao verificado]. `orquestrador.py:29-37,241-252`, `trabalho.py:12-27` |
| Reserva termina com destino | Bloqueios 4 e 6. `orquestrador.py:206-220` |
| Vermelho sempre avisa | Aviso individual e fechamento atômico. Violação adicional [nao verificado]. `orquestrador.py:194-202`, `trabalho.py:36-44` |
| Verde consumido não volta | Histórico protegido e exclusão da lista. Violação adicional [nao verificado]. `orquestrador.py:117-125,189-191` | [nao verificado]
| Estrago individual não cala outras | O exame continua após registro inválido. Violação adicional [nao verificado]. `orquestrador.py:194-203` |
| Nova autorização após recusa | A exclusividade abrange estados ativos. Violação adicional [nao verificado]. `orquestrador.py:29-31,223-237` |
| Pausado nada abre | Pausa e abertura disputam a mesma escrita transacional. Violação adicional [nao verificado]. `orquestrador.py:177-182`, `trabalho.py:12-27` |

## 4. Prazo após reinicialização

**Bloqueio 6.** Reservar após longa duração da máquina e reiniciá-la antes do fechamento. O prazo monotônico persistido pertence à inicialização anterior. Com o relógio reiniciado, a reserva pode bloquear a vaga por dias, excedendo os três segundos contratados. `orquestrador.py:15,211-220,236-237`, `trabalho.py:58,65`

## 5. ABERTURA_INCERTA

Aceita pelo contrato, seção C, linhas da tabela «Depois do intento, antes do lançamento» e «Limite inevitável». Exige aviso, vencimento e ausência de relançamento. Implementada em `orquestrador.py:218-220,246-252`. O contrato interpreta o corte, cujo item (2) delega essa decisão.

## 6. Mutantes

- M01–M06, M08–M10 têm provas direcionadas às regras contratadas. `teste.py:342-395,507-527` [nao verificado]
- **Fila 1.** M07 combina duas alterações. O RED comprova a falha conjunta, e o M03 usa também um vermelho avulso adicional. A rodada divulga somente o prefixo da falha. A asserção efetivamente atingida [nao verificado]. `teste.py:319-333,520-522,547-549` [nao verificado]

## 7. Proibido

**Bloqueio 7.** `fecha` chama `killpg` mesmo sobre processos anteriormente recolhidos. Se o grupo original desapareceu e seu identificador foi reaproveitado, pode matar processos alheios à bancada. `teste.py:77-80,121-127,165-172` [nao verificado]

Os arquivos operacionais ficam na raiz temporária no percurso nominal. A leitura dos três fontes da cópia é prevista. Um `eventos` preexistente como link simbólico permite escrita externa quando fornecida uma raiz marcada artificialmente. Ocorrência na rodada [nao verificado]. `orquestrador.py:61-81`, `teste.py:177-183,536-544` [nao verificado]

## 8. Tamanho

- **Fila 2.** Sobram a lista `atingidas`, o contador `numero` do rastro e a acumulação de `casos_falha` posteriormente sobrescrita. `teste.py:41,103,581,613`, `orquestrador.py:75-80` [nao verificado]
- **Fila 3.** O teto global depende de chamadas a `pulsa` e da conferência posterior ao lote. O encerramento efetivo aos 600 segundos permanece sem demonstração. `teste.py:107,545-546,552-555,614-617` [nao verificado]

## 9. Conta para Ronald

**Rodada informada:** 12 passaram, 0 falharam, 0 adiados, 173 pontos, 78,832 segundos. `x_4_rodada.txt:1`

**Verificação:** 8 casos aceitos, 4 reprovados, 0 para etapa 3. Código com 424 linhas e teste com 625. `orquestrador.py:320`, `trabalho.py:104`, `teste.py:625` [nao verificado]

Nenhum teste reexecutado. Identidade Git da cópia e comportamento efetivo das sequências apontadas [nao verificado]. [nao verificado]

## 28/12 02:45 · sessao 3da9e40fd305 · CENTRAL-DE-ACAO-LISTA-F4 · construtor · origem=Code

RESUMO: verde | proximo: Code certificar RED-CERTO, mutantes e suite, seguido do opus verificador | onde: app/chamados/services/lista_resolver_lavrada.py:324

### Decisões implementadas

- **D1.** Falha de aviso sem baixa determina leitura viva para qualquer conta. Baixa por UUID preservada. `app/chamados/services/resolver_lavrado.py:114`, `app/chamados/services/lista_resolver_lavrada.py:474`.
- **D2.** Retirados o dicionário da sessão, `_semantica` e os parâmetros associados. `app/chamados/services/resolver_lavrado.py:30,104`, `app/chamados/views_resolver.py:263`.
- **D3.** Marca de emergência individual por UUID, com CRC32 do cliente e validade calculada após o commit. `app/chamados/services/lista_resolver_lavrada.py:324–343`.
- **D4.** As duas consultas de falha compartilham o tratamento de erro que determina leitura viva. `app/chamados/services/resolver_lavrado.py:112–118`.
- **D5.** Tratamento específico de `40P01`, inclusive quando engolido pela regeneração histórica. Estendi o atomic do aceite ao fechamento dos chamados para cumprir a integralidade do ato. `app/escala/services/cadastro_tipo.py:440–444`, `app/chamados/services/limbo_folgas.py:121–144`.
- **D6.** Trava do modelo alterada para `select_for_update(no_key=True)`. `app/chamados/services/limbo_folgas.py:101`.

### RED-CERTO

| RED | Teste e resultado exigido | Trecho correto → mutante a plantar | [nao verificado]
|---|---|---|
| 1 | Duas abas sem trilha, fotografia intermediária, ambos os casos fora da lista. `test_resolver_lavrado.py:459` | `chave.hex[:24]` → `"0" * 24` e `timezone.now() + timedelta(minutes=30)` → `agora + timedelta(minutes=30)` |
| 2 | Novo login com trilha, caso fora da lista. `test_resolver_lavrado.py:439` | `falhas_resolver_pendentes().exists()` → `falhas_resolver_pendentes().filter(objeto_id=user.pk, valor_depois__sessao=chave_sessao_resolver(sessao)).exists()`, restaurando as dependências originais de sessão |
| 3 | Novo login sem trilha, marca sobrevivente. `test_resolver_lavrado.py:456` | `{'resolver': True}` → `{'resolver': True, '_auth_user_id': str(request.user.pk)}` |
| 4 | Marca estrangeira mantém a leitura preparada. `test_resolver_lavrado.py:511` | `session_key__startswith=_prefixo_emergencia()` → `session_key__startswith='resolver'` |
| 5 | Integral posterior encerra a leitura viva. `test_resolver_lavrado.py:456` | `expire_date__gte=geracao + timedelta(minutes=30)` → `expire_date__isnull=False` |
| 6 | `40P01` na futura, recusa íntegra e repetição bem-sucedida. `test_resolver_decide.py:1744` | `return False, 'Outra pessoa estava mudando esta escala. Nada foi gravado. Tente novamente.'` → `raise` |
| 7 | `40P01` histórico engolido, mesma garantia. `test_resolver_decide.py:1762` | `raise falha` → `pass` |
| 8 | `22012` escapa da porta. `test_resolver_decide.py:1765` | `if origem is None or _sqlstate(exc) != '40P01':` → `if origem is None:` |
| 9 | Novo vínculo confirma enquanto o aceite espera Empresa. `test_resolver_decide.py:1771` | `TipoEscala.objects.select_for_update(no_key=True)` → `TipoEscala.objects.select_for_update()` |
| 10 | Transferência concorrente, aceite integral ou recusa integral. `test_resolver_decide.py:1768` | Antes do `try` exterior, inserir `TipoEscala.objects.filter(pk=tipo.pk).update(folga_dia_semana=','.join(map(str, dias)))`, antecipando indevidamente a escrita da folga |

Os REDs 3 e 5 compartilham o mesmo cenário, com asserções antes e depois da integral. Os testes concorrentes B4 usam espera de oito segundos e `deadlock_timeout` local de sete segundos na segunda conexão para favorecer a detecção pelo aceite. `app/chamados/tests/test_resolver_lavrado.py:439–457`, `app/chamados/tests/test_resolver_decide.py:1795–1810`.

### Saldo contra o teto

| Escopo | Entram | Saem | Teto |
|---|---:|---:|---:|
| Produto B1 | 30 | 52 | |
| Produto B4 | 28 | 16 | |
| **Produto total** | **58** | **68** | **60** |
| **Testes** | **200** | **70** | **200** | [nao verificado]

O produto ficou acima do alvo aproximado de 45 linhas pela inclusão do fechamento dos chamados no atomic do aceite. `app/chamados/services/limbo_folgas.py:130–140`.

### Testes vizinhos [nao verificado]

- `test_59`, `test_B1` e `test_69` passaram a verificar a lista apresentada à pessoa, seguindo o item (4) do corte. `app/chamados/tests/test_resolver_lavrado.py:439,459,741`.
- A prova de baixa da ocorrência fotografada permanece no cenário compartilhado das duas abas. `app/chamados/tests/test_resolver_lavrado.py:503–509`.
- O teste do publicador ocupado verifica caso decidido fora da lista, leitura viva e recuperação após integral. `app/chamados/tests/test_avisos_resolver.py:132–176`.
- O leitor tinha **uma consulta de falhas** e passa a ter **duas** quando ambas são necessárias. O teto específico foi ajustado em exatamente uma consulta. Total efetivo do GET [nao verificado]. `app/chamados/tests/test_resolver_lavrado.py:172–175`.

### Conferência

- AST dos oito arquivos alterados e `git diff --check` passaram.
- HEAD permanece em `c053de445c96e85bc260507e6a56b3994ee161ad`.
- Execução dos REDs, morte dos mutantes, permissões efetivas do PostgreSQL de teste, suíte, desempenho e comportamento em produção [nao verificado]. [nao verificado]

LEI-AKITA: origem=app/chamados/services/lista_resolver_lavrada.py:324, testemunha=app/chamados/services/resolver_lavrado.py:104, RED=1 a 10, quem-mais-le=a lista e a integral, juizes novos=0, padrao=Single Source of Truth

Diff entregue na cópia, sem commit. A certificação permanece com o Code e o opus verificador. [nao verificado]

## 28/12 02:42 · sessao 16cfce34020c · ESCOPO-POR-BASE · construtor · origem=Code

RESUMO: verde | produto 149 de 220, teste 488 de 490 | proximo: Code executar RED-CERTO, mutantes e suite | onde: app/chamados/views.py:457

Construção entregue na cópia sobre a base `8af092ee400f28c9513ca0571c6d62b5d15af4d4`. A certificação dos testes permanece **[nao verificado]**.

### Decisões

- Q-1. Guarda conjunta dos três verbos do chamado, inclusive no próprio posto. `app/chamados/views.py:457`
- Q-2. Recusa da folga contestada antes do carimbo. `app/chamados/services/validacao.py:546`
- Q-3. Conferência da resposta reaproveitada sob a trava, antes da abertura ou agregação da disputa. `app/chamados/services/declaracao_texto.py:707`
- Q-4. Permissões nativas do admin combinadas com o recorte. `app/escala/admin.py:25`
- Q-5. Controles condicionados às autoridades existentes, preservando a validação mista. `app/escala/views.py:389`, `app/chamados/services/fio.py:481`, `app/chamados/templatetags/chamados_tags.py:311`
- Q-6. Catálogo considera também o calendário padrão do tipo. `app/escala/escopo.py:22`
- Q-7. Removidos os quatro ramos de posto vazio. `app/escala/escopo.py:13`, `app/escala/views.py:236`
- Q-8. Preservada a recusa pessoal da escala. `app/chamados/services/acoes_chamado.py:177`

### REDs e mutantes a plantar

Cada seta indica o trecho construído → defeito deliberado. A mordida esperada ainda depende da execução pelo Code.

| Teste | Mutante | [nao verificado]
|---|---|
| `test_limbo_recortado` — `app/chamados/tests/test_limbo_folgas.py:97` | Retirar `'aceitar_folga_limbo'` da tupla em `app/chamados/views.py:457`. |
| `test_corroborar_recortado` — `app/chamados/tests/test_resolver_decide.py:982` | Retirar `'corroborar_regua'` da mesma tupla. |
| `test_realocar_recortado` — `app/chamados/tests/test_resolver_decide.py:987` | Retirar `'realocar_regua'` da mesma tupla. |
| `test_folga_contestada_recortado` — `app/chamados/tests/test_o199_aceite_de_folga_decide_o_dia.py:183` | `if recortado_por_posto(autor):` → `if False:` em `app/chamados/services/validacao.py:546`. |
| `test_admin_tipo_recortado` — `app/escala/tests/test_intervalo_piso_art71_cadastro.py:578` | Remover individualmente `and not recortado_por_posto(request.user)` dos três overrides em `app/escala/admin.py:25`. |
| `test_botoes_recortado` — `app/escala/tests/test_escopo_do_supervisor.py:206` | Remover `if ctx['pode_editar'] else []` em `app/escala/views.py:438` e, individualmente, as condições `pode_editar` dos templates de tipos, calendários e plano. |
| `test_calendario_padrao_oculto` — `app/escala/tests/test_escopo_do_supervisor.py:189` | Retirar `associados \|= Q(tipo_escala__folga_calendario_padrao_id=OuterRef('pk'))` em `app/escala/escopo.py:22`. |

### Complementos

- Declaração textual. Trocar a condição de `app/chamados/services/declaracao_texto.py:707` por `if False:`. Teste `test_declaracao_textual_reusada_recortada`, em `app/chamados/tests/test_o199_aceite_de_folga_decide_o_dia.py:295`.
- Folga já existente. O mutante de Q-2 também deve derrubar `test_recortado_nao_carimba_folga_ja_existente`, no mesmo arquivo, linha 341.
- Validação mista. Trocar `return any(not _e_aceite_de_folga(p) for p in perguntas_pendentes_inline(disputa))` por `return True`. Teste `test_inline_misto_e_botoes`, no mesmo arquivo, linha 243. [nao verificado]
- Modal, detalhe e Resolver. Retirar individualmente o argumento `user` ou `usuario` das consultas de validação. Teste `test_botoes_folga_contestada_em_cada_casca`, no mesmo arquivo, linha 218. [nao verificado]
- Troca. Restaurar `perms.colaboradores.rbac_editar_escalas and perms.colaboradores.rbac_editar_ausencias` em `app/templates/ponto/partials/_troca_de_plantao_botao.html:3`. Teste `test_botao_recortado_e_get_forjado`, em `app/ponto/tests/test_o10d_troca_na_tela.py:579`.
- Proposta. Remover `{% if user|pode_editar_escalas %}` em `app/templates/chamados/partials/modal_fio.html:50`. Teste `test_proposta_sem_botoes_para_recortado`, em `app/chamados/tests/test_proposta_no_fio.py:94`.
- Preservação dos perfis amplos e da recusa departamental preexistente. `app/chamados/tests/test_resolver_decide.py:992`.

O retrato dos POSTs recusados inclui escala, células, folgas, calendário, chamados, decisões, followups, batidas e auditorias. `app/chamados/tests/test_o199_aceite_de_folga_decide_o_dia.py:56`

Também ajustei uma fixture existente, fora da lista inicial de testes, para fornecer a conta com a permissão real ao render da proposta. `app/chamados/tests/test_proposta_faixa_na_tela.py:35`

### Conferência pendente

AST dos Python alterados, pares de tags dos templates e `git diff --check` conferidos. RED, verde funcional, mordida dos mutantes, suite inteira, leitura opus e contagem atual do perfil em produção **[nao verificado]**. [nao verificado]

**LEI-AKITA:** origem=portas do chamado; testemunha=`app/colaboradores/mixins.py:192`; RED=tabela acima; quem-mais-le=seção D do x_1; juízes novos=0; padrão=porta/gate do pai.

## 28/12 02:38 · sessao 9c57d25b29ec · ESCOPO-POR-BASE · leitura · origem=Code

[resposta retida: senha_atribuida -- nao se publica credencial nem caminho de segredo]

## 28/12 02:34 · sessao de4bcd6bd99f · CENTRAL-DE-ACAO-LISTA-F5 · leitura · origem=Code

RESUMO: achado | mesma classe: sim | decisao: encerrar | perguntas de lei: 0 | proximo: guardar o item (1) e liberar o segundo pouso | onde: app/templates/chamados/painel_gestao.html:528

### 1. MESMA CLASSE? Sim.

- x_2.1: «Lado ou empresa anteriores durante o HTMX».
- x_1.2: «O caso de origem ainda admite a empresa anterior».
- x_1.3: «Abrir em outra aba pelo menu nativo contorna a espera».

A mesma divergência entre o filtro selecionado e o filtro de destino permanece. `app/templates/chamados/painel_gestao.html:393-445,519-541`.

Há também repetição da classe de indisponibilidade da pílula. x_2.3 dizia «Espera presa quando a navegação é cancelada». x_1.1 diz «Espera sem prazo». Mudou o mecanismo que produz o bloqueio. `app/templates/chamados/painel_gestao.html:410-446`.

O LAÇO dispara também pelo arquivo igual e pela contagem de 3 bloqueios nos dois laudos. `CLAUDE.md:215-227`.

### 2. QUANTO AFETA?

**0 colaboradores, 0 minutos, nenhuma competência**, conforme o corte. Medição independente em produção [nao verificado]. `app/docs/CORTES.md:2929`.

| Achado | O que a pessoa vê e perde |
|---|---|
| x_1.1 | Pílula presa em «Atualizando…». Perde o acesso pela pílula enquanto o pedido permanecer pendente. `app/templates/chamados/painel_gestao.html:410-439` |
| x_1.2 | Seletor B, lista A, Resolver abre A. Precisa selecionar B novamente. `app/templates/chamados/painel_gestao.html:185-195,393-405` |
| x_1.3 | Cobrar aceso, menu nativo abre a Resolver com o lado anterior. Precisa trocar de lado. Reprodução no navegador [nao verificado]. `app/templates/chamados/painel_gestao.html:256,438-445,519-541` |

Os três caminhos envolvem navegação. A abertura consulta os filtros em transação de leitura, e os atos de decisão têm porta POST própria. `app/chamados/views_resolver.py:240-270,420-454`.

A troca de lado é feita com um clique e a de empresa com uma alteração do seletor. `app/chamados/views_resolver.py:224-230`, `app/templates/chamados/resolver.html:43-46`, `app/templates/chamados/partials/_js_resolver.html:237-240,747-755`.

Frequência, pessoas que desistiriam, tempo perdido e eventuais decisões posteriores sobre empresa equivocada [nao verificado].

### 3. BLOQUEIA PELO PRINCÍPIO?

| Achado | Julgamento |
|---|---|
| x_1.1 | **Sim.** «Bloqueiam a regressao criada pela volta». A volta introduziu o `Set` que pode permanecer ocupado indefinidamente. `CLAUDE.md:167-168`, `app/templates/chamados/painel_gestao.html:410-437`, `app/core/tests/vendor/htmx-1.9.10.min.js:1` |
| x_1.2 | **Sim, pela entrega obrigatória do link.** A empresa selecionada pode diferir da empresa levada. A inversão das respostas da lista já era possível antes da volta. `CLAUDE.md:167-168`, `app/docs/CORTES.md:2932`, `app/templates/chamados/painel_gestao.html:185-195,272,519-541` |
| x_1.3 | **Sim, pela entrega obrigatória.** O endereço disponível pode levar o lado anterior. A reprodução real permanece sob «Duvida bloqueia». `CLAUDE.md:168-172`, `app/docs/CORTES.md:2932`, `app/templates/chamados/painel_gestao.html:256,438-445` |

As curas de x_2.2 e x_2.3 existem na cópia. A ausência do marcador tem guarda, e o clique de navegação já não ocupa o conjunto de pedidos. `app/templates/chamados/painel_gestao.html:393-396,410-446`.

### 4. A ESPERA É NECESSÁRIA?

O endereço acompanha o último parcial instalado, pois `aplicarFiltros()` relê `#filtros-efetivos` após a troca. `app/templates/chamados/painel_gestao.html:272,393-405,449-450`.

Se a pílula abrir imediatamente o recorte da lista instalada:

- x_1.1 desaparece, pois deixa de existir o bloqueio por pedidos pendentes.
- x_1.2 permanece como divergência entre seletor e lista.
- x_1.3 e x_2.1 passam a abrir normalmente o recorte anterior enquanto a resposta não chega.

`app/templates/chamados/painel_gestao.html:185-195,393-447,519-541`.

**O dado decisivo é qual lado aparece aceso.** Ao clicar em Cobrar, o código apaga os contornos anteriores e executa:

```javascript
btn.style.outline = '2px solid #0078d4';
```

Isso acontece na linha 528, antes do pedido HTMX da linha 541. Durante a troca, Cobrar já aparece aceso e a lista pode ainda ser de Validar. `app/templates/chamados/painel_gestao.html:519-541`.

Se «lado aceso» significasse o recorte da lista instalada, a abertura imediata atenderia essa interpretação. A indicação visual existente, porém, dá outro resultado. Portanto, tirar a espera ainda deixa descumprida a letra do item (1). `app/docs/CORTES.md:2932`.

### 5. REDUZIR SEM CONSTRUIR DE NOVO?

A retirada mecânica da espera é possível: **37 linhas sairiam, zero entrariam**, de `const pedidos = new Set();` até o registro de `pageshow`, inclusive. Permaneceriam a inicialização do endereço, a guarda do marcador e a atualização após o parcial. `app/templates/chamados/painel_gestao.html:393-450`.

Essa retirada seria uma redução de código, autorizável em princípio. Entretanto, a redução continuaria descumprindo a entrega literal. `CLAUDE.md:231-234,277-281`, `app/docs/CORTES.md:2932`.

A solução que assegurasse o lado aceso e a empresa selecionada exigiria outra alteração de comportamento. O teto está gasto. A autorização de outra volta ou a aceitação de um comportamento diferente é palavra do Ronald. `CLAUDE.md:29-30,277-281`, `app/docs/CORTES.md:2939`.

### 6. ENCERRAR O PRIMEIRO POUSO [nao verificado]

**DECIDIDO PELA LEI CLAUDE.md:273-281: encerrar o item (1) sem pouso | contestavel.** [nao verificado]

- Guardar como referência as duas versões fornecidas, seus laudos, testes e patches. Existência dos commits no Git [nao verificado]. [nao verificado]
- O usuário fica sem o atalho contextual da Central para a Resolver e sua volta com o mesmo filtro.
- A saída existente é abrir a Resolver pela porta atual e escolher seus filtros, orientação que cabe em aviso simples. `CLAUDE.md:270-273`, `app/chamados/urls.py:31`, `app/templates/chamados/resolver.html:24-46`.

**O segundo pouso pode seguir.** Os itens (2) a (7) operam dentro da Resolver e pelas portas existentes. O link da Central é dispensável para essas funcionalidades. `app/docs/CORTES.md:2933-2940`.

O trecho inicial do caso de origem, que exige clicar na nova pílula da Central, fica pendente com o encerramento do item (1). `app/docs/CORTES.md:2930,2942`.

### 7. PERGUNTAS DE LEI: 0.

O PRINCÍPIO determina os bloqueios. O corte determina a entrega literal. A ENTRADA-DE-OBRA determina a saída quando o teto acaba. As três regras respondem ao caso. `CLAUDE.md:166-172,270-281`, `app/docs/CORTES.md:2932,2939`.

Nenhum arquivo alterado. Testes, acesso à produção e identidade Git da cópia [nao verificado]. [nao verificado]

## 28/12 02:32 · sessao c99ae0f9e053 · - · - · origem=Ronald (tmux)

**1 — BLOQUEIA.** Escalada herdada da main, conforme x_4. A promoção mantém o hash anterior em `app/core/views_usuarios.py:96-97`. O administrador nativo também preserva a senha na alteração de privilégio, delegando o formulário em `app/core/admin.py:151-157`. O corte cobre literalmente ambas as portas (`app/docs/CORTES.md:2871`).

Cura proposta, estimada em 25 linhas de produto:

- `app/core/credenciais.py:236` — gerar senha aleatória e reutilizar `resetar_senha_de_sistema`; para conta ligada a colaborador, reutilizar `definir_senha_temporaria`, que grava a flag de troca obrigatória (`:100-114`), mantendo a ordem Colaborador→User (`:62-67`).
- `app/core/views_usuarios.py:97` — acrescentar `senha_temp = credenciais.senha_de_promocao(user, request) if user.is_superuser else None`. Em `:103`, devolver JSON com a senha apenas na promoção.
- `app/templates/core/config/usuarios_ad.html:180-195` — interpretar JSON e renderizar o aviso com a senha gerada, reaproveitando a apresentação existente em `:219-225`.
- `app/core/admin.py:157` — acrescentar `save_model`, chamar a implementação nativa e, quando `change and obj.is_superuser and 'is_superuser' in form.changed_data`, chamar o mesmo escritor e mostrar a senha via `message_user`. Funcionamento nativo em execução [nao verificado].

A sessão web anterior cai na próxima requisição pelo hash da senha (`app/core/credenciais.py:255-262`). JWT carimbado também cai (`app/api/credencial.py:106-117,186-199`). A existência de JWT legado em produção permanece [nao verificado]. A troca obrigatória pelo fluxo web existente depende de `last_login=None` ou da flag do colaborador (`app/colaboradores/mixins.py:269-288`, `app/core/views.py:58-74`). Sua aplicação pelo login nativo do `/admin/` está [nao verificado].

RED10/59 e RED33 (`app/core/tests/test_chave_contas.py:143,352,534`): C redefine senha de T, autentica uma sessão, S promove, senha conhecida e sessão anterior passam a ser recusadas, senha exibida funciona. Revogação conserva a senha. Plantar `senha_temp = None` na promoção web e `if False and change ...:` no Admin. Ambos os REDs devem cair.

Observação: o token WebView pendente sobrevive à troca de senha durante seu TTL de 120 segundos (`app/core/models.py:391`, `app/core/views.py:1253-1258`). A existência concreta desse token em produção está [nao verificado].

## 28/12 02:31 · sessao 6bf0a5632fed · - · - · origem=Ronald (tmux)

- **2 — SALDO, herdado.** EmpresaAdmin conserva a exclusão nativa, que elimina setores e, pelo sinal, seus grupos e vínculos. A sonda mede zero contas comuns com `delete_empresa`. A concessão está protegida nas telas de Usuários, Grupos e quadro. Porta vizinha, com risco condicionado a concessão futura. `app/colaboradores/admin.py:7-19`, `app/colaboradores/models.py:604-607`, `app/colaboradores/signals.py:35-43`, `app/core/admin.py:113-146,185-201`, `app/core/views_quadro.py:15-26`.

- **3 — SALDO, herdado.** A alteração/exclusão administrativa de aparelhos permanece possível mediante permissão nativa. A sonda mede zero comuns com essas permissões e zero colaboradores vinculados diretamente a superusuários. A permissão de adicionar aparelhos permanece [nao verificado]. `app/colaboradores/admin.py:74-97`, `app/colaboradores/models.py:902-904`, `app/core/admin.py:113-146`.

- **6 — BLOQUEIA, regressão criada.** A obra introduziu `User.select_for_update` antes da desvinculação por `SET_NULL`, enquanto o desligamento trava Colaborador antes de User. Existe um staff ligado a colaborador na sonda. A simultaneidade efetiva permanece [nao verificado]. `app/core/admin.py:136-138,168-180`, `app/colaboradores/models.py:351`, `app/colaboradores/services/desligamento.py:160-186`, `CLAUDE.md:166-171`.

Cura proposta para 6, aproximadamente 12 linhas de produto e 25 de teste. Reutilizar `credenciais._travar`, que delega a ordem dos colaboradores ao escritor único, antes de travar contas. Aplicar somente à exclusão individual e em massa. `app/core/credenciais.py:62-67`, `app/colaboradores/services/colaborador.py:72-81`, `app/chamados/models.py:3246-3258,3306-3311`.

RED em `app/core/tests/test_chave_contas.py:384-393`, com usuários efetivamente ligados e POST administrativo individual e coletivo. Capturar SQL conforme `app/colaboradores/tests/test_ligacao_conta.py:153-163`, exigir trava da tabela Colaborador antes da tabela User e comprovar exclusão com `usuario_id=None`. Plantar novamente a chamada individual `_travar_objeto(request, object_id)` sem trava precedente e, no lote, `contas = list(queryset.select_for_update().order_by('pk'))`.

Nenhum arquivo alterado. Uma janela de leitura de `app/core/admin.py:42-205` ultrapassou o limite solicitado.

## 28/12 02:31 · sessao 2b1d1c73359e · - · - · origem=Ronald (tmux)

**4 — BLOQUEIA. Regressão criada pela obra.** O cron diário passa `v=None` e ator ausente. A nova trava recusa o alvo superusuário, interrompendo o lote antes dos próximos colaboradores. A BASE consumava essa intenção sem ator. `app/config/crons.py:497-500`, `app/colaboradores/management/commands/efetivar_desligamentos_agendados.py:34-58`, `app/colaboradores/services/desligamento.py:163-186,233`, `app/core/credenciais.py:53-67`, x_4.

A consumação deve preservar a autorização do agendamento. A intenção já foi conferida, sob trava, pelo dia, motivo e registro histórico. O sistema pode consumá-la sem inventar um ator. `app/colaboradores/services/desligamento.py:163-166,174,194-209`, `app/colaboradores/models.py:580-583`.

**Cura proposta — 18 linhas de produto estimadas [nao verificado].**

- `credenciais.py:53-67,135-158` — propagar parâmetro interno `intencao_confirmada=False` pela trava e pelo escritor de acesso. Conferência `if usuario.is_superuser and not intencao_confirmada and not tem_acao(ator):`. No escritor, permitir a exceção exclusivamente para bloqueio, com `intencao_confirmada=intencao_confirmada and not ativo`.
- `desligamento.py:186-187,211,233` — propagar `intencao_confirmada=proposta is None`, exclusivamente após a comprovação existente da intenção.
- `efetivar_desligamentos_agendados.py:45` — envolver a chamada com `except ContaProtegida as recusa:`, escrever a recusa em `stderr` e executar `continue`.

**RED:** ampliar o teste em `app/core/tests/test_chave_contas.py:250-259`. Agendar alvo superusuário por S e um segundo alvo comum por C. Na data, executar `_rodar({'apply': True})`, comprovar ambos desligados, contas bloqueadas, histórico efetivo com autor ausente e segunda execução com zero atos. Plantar a remoção do argumento `intencao_confirmada` na trava ou no escritor. Provar continuidade do lote simulando uma recusa específica no primeiro alvo e deixando o executor real processar o segundo. Plantar remoção do `except ContaProtegida`.

Preservar a prova de ausência de autor na efetivação e a de DRY. `app/colaboradores/tests/test_desligamento_liquida_fio.py:251-277`, `app/colaboradores/tests/test_selo_bug96_demissao_no_futuro.py:124-151`.

A queda dos testes e a execução em produção permanecem [nao verificado]. O dado raspado registra um agendamento vivo e zero `Colaborador.usuario` superusuário. A identidade do agendamento permanece [nao verificado]. [nao verificado]

## 28/12 02:31 · sessao fb4af10899da · PILHA-DA-BATIDA-RECALCULO-INLINE · censo · origem=Code

RESUMO: achado | perguntas de lei 0 | proximo: construir a fatia 1 em tres lotes sobre a main | onde: app/ponto/registro_batida.py:171

# 1. Conferência antes do construtor

## a) O que mudou desde 26/12

| Âncora do pedido anterior | Situação na main de hoje |
|---|---|
| Cadastro da empresa | `form_empresa` conserva as duas chamadas aos escritores. Continua sendo a porta de entrada da chave. `app/colaboradores/views.py:597-654` |
| Escritores da empresa | Passaram para as linhas 17 e 22. O restante da obra de gestão de campo acrescentou funções de supervisão e contas. `app/colaboradores/services/estrutura.py:17-27,188,340` |
| `ParametroSistema` | Passou para a linha 251, depois do novo cadastro `CargaSemanal`. A representação chave/valor por empresa continua disponível. `app/core/models.py:190-277` |
| `LogAuditoria` | Passou para a linha 349. Conserva identidade do objeto, JSON e instante. `app/core/models.py:349-380` |
| `EventoCelula` | Passou para a linha 2129. Conserva `pedido_recalculo` e `recalculado_em`. `app/escala/models.py:2129-2151` |
| Saúde do Sistema | A âncora antiga, linha 513, agora pertence ao salvamento da carga semanal. O leitor correto é `saude_sistema`, na linha 595. `app/core/views_config.py:484,513,595` |
| Cron do consumidor e do vigia | As âncoras passaram para 446 e 447. As periodicidades continuam sendo um e quinze minutos. `app/config/crons.py:446-447` |
| `calendario_ponto` | Existe na linha 2205, mas é dispensável para esta construção. A chave pertence a `form_empresa`. `app/colaboradores/views.py:597,2205` |
| Julgamento com savepoint | `_julgar_dias` já possui isolamento opcional. Falta utilizá-lo no receiver da criação da batida quando estiver no novo atomic. `app/ponto/signals.py:97-114,168-173` |
| Pedido financeiro da REGEN | Já possui emissão, autoria, baixa financeira e consumidor próprio. Reaproveitar essa estrutura. `app/ponto/portas/celula.py:1740-1768`, `app/chamados/reconciliador.py:1744-1769` |

A main ainda grava a batida antes de agendar sua conta. O reenvio retorna a marca existente antes do agendamento. A perda que originou a obra continua possível pelo desenho do código. `app/ponto/registro_batida.py:189-202,229-236`, `app/ponto/services/fechamento.py:2420-2433`.

## b) BASE

**Recomendação única: construir sobre a main de hoje.** Os pontos de encontro abaixo podem ser reconciliados posteriormente por função. O ingresso das obras x_6 e x_7 continua condicionado à entrega da competência 12/2026, conforme o dado fornecido. A data efetiva desse ingresso está [nao verificado]. `app/docs/CORTES.md:2605`, `app/docs/BACKLOG.md:826`.

### x_6 — Avisos da Tabela

- **Encontro direto:** `emitir_evento_celula`. O patch acrescenta `avisar=True` e uma escrita de aviso dentro da transação. O pedido exclusivamente financeiro da batida deverá usar `avisar=False` quando essa obra pousar. `app/ponto/portas/celula.py:1726-1737`.
- **Encontro direto:** `_emitir_pedido_recalculo`. Ambas as obras alcançam a representação do pedido financeiro. Conservar a distinção entre pedido da REGEN e pedido da batida. `app/ponto/portas/celula.py:1748-1768`.
- **Encontro direto no selo:** o cenário de três chamados vivos que ficam tem teto atual de 225. x_6 propõe 226, além de descontar SQL de avisos comprovados. A leitura da chave precisa ser medida à parte; os deltas dos dois patches não podem ser somados mecanicamente. `app/ponto/tests/test_selo_chokepoint_escrita.py:291,501-534`.
- **Mesmo arquivo:** `regenerar_celulas_vinculo`, `editar_dia`, `permutar_plantoes`, `desfazer_permuta`, `reverter_regeneracao_dia`, `gerar_celulas_periodo`, `_emitir_eventos_das_folgas_reescritas`, `salvar_e_emitir` e `carimbar_insumos_em_lote` recebem avisos em x_6. A alteração financeira desta fatia concentra-se nos dois escritores anteriores. `app/ponto/portas/celula.py:144,693,1262,1407,1524,1638,1771,1780,2079`.
- **Mesmo arquivo, funções distintas no pedido anterior:** x_6 altera `anotar` e `apagar`, enquanto x_2 altera `registrar_batida` e `_fechamento_por_evento`. A proteção da recuperação em caso de exclusão física, proposta adiante, acrescenta um encontro em `apagar`. `app/ponto/registro_batida.py:171,274,337,431`.

### x_7 — TXT de rescisão

- **Encontro direto:** `criar_empresa` e `atualizar_empresa`. x_7 introduz atomic, ator, validação do corte sob trava de entrega e trilha. Ao integrar a chave, conservar essas garantias. `app/colaboradores/services/estrutura.py:17-27`.
- **Encontro direto:** `form_empresa`, tanto na edição quanto na criação. O patch altera os argumentos enviados aos escritores. `app/colaboradores/views.py:624-651`.
- **Mesma declaração:** `DECLARACAO` recebe outro campo consumido. As entradas são independentes. `app/core/configuracao_efeito.py:215-245`.
- **Mesmo formulário:** os campos de rescisão e da chave são independentes. `app/templates/colaboradores/empresa_form.html:40-59`.

### x_8 — Chave das contas

- **Mesmo arquivo:** `ligar_conta`, `desligar_conta` e a proteção das contas em x_8, enquanto esta fatia altera `criar_empresa` e `atualizar_empresa`. `app/colaboradores/services/estrutura.py:17,22,396,435`.
- **Mesmo arquivo:** as proteções de credenciais de x_8 alcançam edição, desligamento, reativação, perfil, senha e onboarding do colaborador. Esta fatia alcança `form_empresa`. `app/colaboradores/views.py:597,1476,1669,1690,1727,1744,1761,1784,1804,1826,1853`.
- Os patches apresentados não estabelecem dependência funcional para construir a chave financeira sobre x_8. `app/colaboradores/services/estrutura.py:17-27`.

## c) Juiz do turno em obra

| Porta | Efeito do candidato x_9 |
|---|---|
| `dia_do_turno_da_batida` | Conserva nome, assinatura e formato de retorno. A resposta do dia pode mudar pelo novo pareamento. `app/ponto/turnos.py:3084-3108` |
| `julgar_evento_da_batida` | Conserva interface. Os dias devolvidos podem mudar quando muda o turno que reivindica a marca. `app/ponto/turnos.py:3260-3293` |
| `dias_do_salvamento` | Conserva interface e reaproveitamento do julgamento. `app/ponto/turnos.py:3295-3307` |
| `competencia_do_fato` | O candidato não altera a função. Ela recebe o dia e resolve a competência pelo cadastro. `app/ponto/services/fechamento.py:2010-2017` |
| `_fechamento_por_evento` | O candidato não altera a função. Conserva a união dos dias julgados, dias lavrados e `data_turno` recebido. `app/ponto/registro_batida.py:274-283` |

A alteração semântica de x_9 está no pareamento, nos limites da classe e no reconhecimento das pausas. A fatia financeira deve consumir a resposta dessas autoridades. Retire do pedido qualquer tentativa de reproduzir o dia do turno, calcular competência pela data civil ou conhecer os limites internos do pareador. `app/ponto/turnos.py:1177,1526,1890,3238`, `CLAUDE.md:273-276`.

O pouso do candidato continua [nao verificado]. A construção financeira pode seguir como consumidora das portas existentes. `app/docs/BACKLOG.md:1949`, `app/ponto/registro_batida.py:274-283`.

## d) Falha tripla

**Escolha: usar a própria batida como testemunha durável, com quitação pela trilha que já existe, recuperada pelo consumidor atual.** `app/ponto/models.py:27-33,84`, `app/core/models.py:349-380`, `app/chamados/reconciliador.py:1654`.

A main não possui um carimbo financeiro individual na batida. `FechamentoMensal.derivado_em` informa quando o mensal foi derivado, mas sozinho não distingue todas as competências atingidas, o veto definitivo da guarda e o mensal inexistente. `app/ponto/models.py:469`, `app/ponto/services/fechamento.py:1402,1452,1608-1625`.

Proposta de implementação sem migration:

1. Reservar `FILA` em `Batida.tipo_registro` como modalidade de registro das novas batidas do app com a chave ligada. Gravá-la no próprio INSERT da batida. O campo já comporta cinco caracteres. A disponibilidade desse valor nas linhas antigas está [nao verificado]. `app/ponto/models.py:33`, `app/ponto/registro_batida.py:229-236`.
2. Usar `LogAuditoria`, pelo escritor estrito existente, para registrar os dias da obrigação quando necessário e sua quitação depois de atendidas todas as competências. A modalidade gravada na batida permanece como informação do nascimento. `app/core/observ.py:94-152`.
3. A tarefa pesquisa batidas dessa modalidade sem quitação. Consulta proposta, usando exclusivamente colunas existentes [nao verificado]. `app/ponto/models.py:27-33`, `app/core/models.py:349-380`.

```python
Batida.objects.filter(
    origem="app",
    tipo_registro="FILA",
).annotate(
    quitada=Exists(LogAuditoria.objects.filter(
        modelo="Batida",
        objeto_id=OuterRef("pk"),
        acao="quitar_recalculo_batida",
    ))
).filter(quitada=False).order_by("criado_em", "pk")
```

4. Sob as travas Empresa e Colaborador, conferir os pedidos existentes. Quando nenhum pedido nem testemunha excepcional tiver sobrevivido, pedir novamente os dias a `julgar_evento_da_batida`, com a versão anterior ausente, e resolver as competências pela autoridade vigente. O RED deve demonstrar a cobertura inclusive quando fatos posteriores mudaram o turno. `app/ponto/turnos.py:3260-3293`, `app/ponto/services/fechamento.py:2010-2017`.
5. Materializar os pedidos faltantes pelo escritor único ou executar a conta quando faltar representante. Quitar somente após a lavra ou veto definitivo. Preservar a obrigação antes de qualquer exclusão física da marca. `app/ponto/portas/celula.py:1726-1745`, `app/ponto/registro_batida.py:431-458`.
6. Conservar a quitação independentemente da retenção de sete dias do `EventoCelula`. A busca deve continuar funcionando depois de desligar a chave ou trocar a pessoa de empresa. `app/chamados/reconciliador.py:1543,1740`, `app/ponto/services/fechamento.py:2457-2476`.

**Condição para aceitar esse desenho:** confirmar no ensaio a disponibilidade da modalidade `FILA`, preservar o significado dos registros antigos e provar que a recuperação cobre todos os dias atingidos. Se falhar qualquer dessas provas, a fatia tem bloqueio técnico. A solução ainda não está construída nem provada [nao verificado].

## e) Nascimento de `conta_pendente`

**Nasce na fatia 2**, junto aos primeiros leitores que fazem a pergunta financeira. A fatia 1 deixa a obrigação identificável por pessoa e competência, inclusive quando esgota as tentativas. `app/escala/models.py:2142-2151`, `app/chamados/reconciliador.py:1579-1599`.

O selo extrai as funções registradas em `app/core/juizes.py`, compara com sua base e procura literalmente no `app/docs/CORTES.md`:

`corte Ronald: juiz conta_pendente nasce`

A frase **já está registrada** em `app/docs/CORTES.md:2244`. Falta, na fatia 2, registrar em `JUIZES` a função que efetivamente responderá à pergunta. `bin/tests/test_juiz_novo_tem_corte.sh:28-44`, `app/core/juizes.py:191`, `CLAUDE.md:74-76`.

# 2. Pedido integral ao construtor

**Padrão:** Transactional Outbox, O-OUTBOX. Fato e pedido comprometidos juntos, consumidor idempotente e escritor financeiro único. `app/docs/GLOSSARIO.md:17`, `app/docs/PLANO-PADROES.md:10-23`, `app/docs/CORTES.md:727`.

**Base:** main `3935de20b16474e7781a46296672be8d99656c94`, conforme o dado fornecido [nao verificado].

**Escopo:** fatia 1 de 2, chave desligada na entrega. Mão única, RED antes, mutantes, suíte inteira, verificador e leitura final opus. O contrato tem duas voltas por fatia. `app/docs/CORTES.md:2244`, `CLAUDE.md:163-178,277-283`.

## Lote 1 — Chave, gravação e obrigação durável

**ARQUIVOS:**

- `app/colaboradores/views.py` — `form_empresa`. `app/colaboradores/views.py:597`.
- `app/colaboradores/services/estrutura.py` — `criar_empresa`, `atualizar_empresa`. `app/colaboradores/services/estrutura.py:17-27`.
- `app/templates/colaboradores/empresa_form.html` — campo da chave. `app/templates/colaboradores/empresa_form.html:34-59`.
- `app/core/configuracao_efeito.py` — declaração do leitor. `app/core/configuracao_efeito.py:65`.
- `app/ponto/registro_batida.py` — `registrar_batida`, `_fechamento_por_evento`, `_proteger_fechamento_por_evento`, `apagar`. `app/ponto/registro_batida.py:171,251,274,431`.
- `app/ponto/portas/celula.py` — `emitir_evento_celula`, `_emitir_pedido_recalculo`. `app/ponto/portas/celula.py:1726,1748`.
- `app/ponto/signals.py`, `app/ponto/realtime.py` — isolamento dos efeitos defensivos. `app/ponto/signals.py:19,97,168,246,269`, `app/ponto/realtime.py:22`.
- `app/ponto/services/fechamento.py` — percurso estrito da conta imediata. `app/ponto/services/fechamento.py:2318-2433`.
- `app/ponto/tests/test_batida_recalculo_fila.py`, `app/colaboradores/tests/test_empresa_recalculo_fila.py` — arquivos novos propostos [nao verificado].
- `app/ponto/tests/test_selo_chokepoint_escrita.py` — prova de custo OFF. `app/ponto/tests/test_selo_chokepoint_escrita.py:314,343,380-414`.

### Construção

- Chave `batida_recalculo_na_fila` em `ParametroSistema`, por empresa, ausência equivalente a desligada. POST antigo sem o campo conserva a escolha existente. Usar a porta da empresa e o precedente `app_solicitacoes`. `app/core/models.py:251-277`, `app/core/configuracao_efeito.py:65`, `app/chamados/services/solicitacoes_no_app.py:10-21`.
- A bifurcação vale exclusivamente para `origem='app'`, pelas duas APIs e pela PWA. OFF conserva o percurso atual, com a leitura adicional da chave. `app/api/views.py:667`, `app/api/views_core.py:656`, `app/ponto/services/triagem_batida.py:721`.
- ON abre atomic externo, adquire Empresa e Colaborador nessa ordem, relê o cadastro e executa a deduplicação sob trava. A batida e os pedidos nascem nessa mesma transação. `app/ponto/registro_batida.py:189-236`, `app/ponto/services/fechamento.py:2457-2476`.
- Transportar a união entregue por `_fechamento_por_evento`. Emitir um pedido por competência, com identidade da batida, pessoa, empresa original, competência original, dias julgados, motivo e autoria no JSON existente. `app/ponto/registro_batida.py:274-283`, `app/escala/models.py:2150`, `app/ponto/portas/celula.py:1748-1768`.
- Usar a célula do dia atingido ou outra da mesma pessoa na competência resolvida pela porta oficial. Sem representante, executar a conta imediata. Os demais pedidos da batida conservam suas identidades. `app/ponto/services/fechamento.py:2010-2017`, `app/ponto/portas/celula.py:1748-1768`.
- Isolar a emissão inteira por savepoint. O erro sobe à fronteira defensiva existente, que preserva a batida. A conta imediata usa a autoridade financeira em modo estrito. Falhando também essa conta, permanece a obrigação descrita em 1.d. `app/ponto/registro_batida.py:251-259`, `app/ponto/services/fechamento.py:1579-1593,2420-2433`.
- Isolar cada efeito defensivo da criação antes de sua captura existente. `_julgar_dias` já oferece o savepoint necessário. Condicionar o custo adicional ao novo percurso. `app/ponto/signals.py:19-33,97-114,168-173,246-276`, `app/ponto/realtime.py:22-46`.

### RED e defeito plantado

Os REDs abaixo pertencem ao novo `app/ponto/tests/test_batida_recalculo_fila.py`, salvo o primeiro, também no teste de cadastro [nao verificado].

| RED — dado, ato e esperado | Defeito plantado |
|---|---|
| Empresa antiga sem parâmetro, empresa recém-criada e duas empresas editadas pela tela. Somente a empresa explicitamente ligada no ensaio entra no caminho ON. `app/core/models.py:251-277` | Default ligado ou chave global. |
| Chave ausente e explicitamente OFF. Executar as três portas reais, nas mesmas condições da main. Mesma resposta, mesmo conjunto e ordem de consultas, mesmos callbacks e mesma conta, admitida a leitura da chave. `app/ponto/registro_batida.py:171-236` | Abrir atomic adicional ou tomar trava financeira em OFF. |
| Chave ON, entrada comum. Observar de outra conexão o commit. Batida e pedido tornam-se visíveis juntos e a conta mensal ainda espera a tarefa. `app/ponto/registro_batida.py:229-236` | Mover a emissão para `on_commit`. |
| Reenvio da mesma marca seguido de segunda marca válida. A primeira conserva o ID e a segunda tem pedido próprio. `app/ponto/registro_batida.py:189-202` | Deduplicar pedidos por célula pendente. |
| Dia sem célula, com outra célula da mesma competência. A nova batida usa a representante e conserva os dias verdadeiros. `app/ponto/portas/celula.py:1748-1768` | Escolher célula de outra competência. |
| Pessoa sem célula na competência. A marca fica e o mensal sai imediatamente. `app/ponto/services/fechamento.py:2318-2383` | Condicionar a conta à existência de célula. |
| Duas competências, INSERT do segundo pedido falha. A tentativa inteira de emissão é desfeita, a batida fica e ambas são atendidas pela conta imediata. `app/ponto/services/fechamento.py:2420-2433` | Um savepoint independente por INSERT. |
| Erro SQL real, separadamente na recomposição, cartório, notificação, reconciliação e adesão. A batida fica e a transação continua utilizável. `app/ponto/signals.py:19-33,97-114,246-276`, `app/ponto/realtime.py:22-46` | Remover um savepoint de cada vez. |
| Falham emissão, conta imediata e gravação da testemunha excepcional. Encerrar a execução. A batida comprometida continua encontrada pela consulta de recuperação. `app/ponto/models.py:27-33,84` | Registrar a modalidade somente depois do INSERT da batida. |
| Empresa ON; registro manual e batida de chão em competência guardada. Preservar as regras atuais do manual, a marca de chão e a guarda financeira. `app/ponto/registro_batida.py:203-236`, `app/docs/LEIS.md:78,160-161` | Aplicar a chave a todas as origens ou transformar veto financeiro em recusa da marca. |

### Testes atuais [nao verificado]

- Os cenários de `test_selo_chokepoint_escrita.py` usam `origem='selo_chk'`. Conservá-los e acrescentar o cenário APP/OFF. A frase autorizadora é “com a chave desligada, a resposta e as consultas da batida são as de hoje, salvo ler a chave”. Aferir o delta real, sem aumento arbitrário do teto. `app/ponto/tests/test_selo_chokepoint_escrita.py:380-414,481-485,521`.
- Preservar deduplicação e colisões de `RegistrarBatidaGuardTest`. Frase do aval “nenhuma batida é barrada”. `app/ponto/tests/test_registrar_batida.py:32-67`.
- Preservar a atomicidade e autoria dos pedidos da REGEN. `app/ponto/tests/test_e4b_c42_recalculo_regen.py:87-125`.
- Conferir os contratos de cadastro após acrescentar a chave, inclusive escrita pela porta e existência de leitor. `app/colaboradores/tests/test_porta_cadastro.py:26-36`, `app/core/tests/test_selo_contratos_estruturais.py:169-182`.

## Lote 2 — Consumidor, recuperação e concorrência

**ARQUIVOS:**

- `app/chamados/reconciliador.py` — `consumir_eventos_celula`, `_consumir_recalculo_da_regen`, `_processar_eventos_do_colaborador`. `app/chamados/reconciliador.py:1654,1744,1772`.
- `app/chamados/management/commands/consumir_eventos_celula.py` — `_rodar`. `app/chamados/management/commands/consumir_eventos_celula.py:25`.
- `app/ponto/services/fechamento.py` — `recalcular_fechamento_mes`, `_colaborador_do_evento_travado`. `app/ponto/services/fechamento.py:654,2457`.
- `app/ponto/portas/celula.py` — `baixar_pedido_recalculo`. `app/ponto/portas/celula.py:1740`.
- `app/ponto/tests/test_o_outbox_celula.py`. `app/ponto/tests/test_o_outbox_celula.py:481-565`.
- `app/ponto/tests/test_ponta_pequena_prazo_evento.py`. `app/ponto/tests/test_ponta_pequena_prazo_evento.py:159-199,342-383`.
- `app/ponto/tests/test_batida_recalculo_fila_concorrencia.py`, `app/ponto/tests/test_batida_recalculo_fila_igualdade.py` — arquivos novos propostos [nao verificado].

### Construção

- Selecionar primeiro as obrigações financeiras vivas e sem baixa, inclusive as da REGEN, por `criado_em, pk`. A prioridade vale entre colaboradores, e os eventos ordinários continuam avançando. `app/chamados/reconciliador.py:1582,1680-1718`.
- Retirar o corte temporal fixo e a saída por fila vazia. Consultar novamente até o prazo da execução, usando relógio monotônico e espera curta quando estiver vazia. Preservar inicialmente o orçamento real de 45 segundos dentro do cron de um minuto. `app/chamados/reconciliador.py:1544,1680-1689,1738-1742`, `app/config/crons.py:446`.
- Atualizar o instante de jul

[truncado em 20000 de 39474 caracteres]

## 28/12 02:24 · sessao 4ff38e5bba6a · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: bloqueia 3 | fila 2 | commit ae495a58908e5a7febc3fe56c7cb5ec8889f7652 | proximo: Ronald (teto da volta atingido) | onde: app/templates/chamados/painel_gestao.html:410

**Bloqueios pelo PRINCIPIO do 7b — CLAUDE.md:166-172**

1. **Espera sem prazo.** Trocar a empresa e perder a comunicação sem receber erro nem cancelamento deixa o pedido no `Set` indefinidamente. O HTMX usa `timeout:0`, e a Central não estabelece prazo. V2 simula manualmente o evento `timeout`, escondendo essa ausência. V2 exigindo prazo efetivo no transporte falharia. `app/templates/chamados/painel_gestao.html:410-437`, `app/core/tests/vendor/htmx-1.9.10.min.js:1`, `app/core/tests/test_setas_voltar_origem.py:180-191`.

2. **O caso de origem ainda admite a empresa anterior.** Acender Cobrar na empresa A, selecionar B, receber primeiro a resposta de B e depois a de A. O último parcial restaura A, embora o seletor continue em B. Resolver libera e abre A. O endereço acompanha corretamente o parcial efetivo, mas o caso de origem permanece descumprido. V1 com a ordem das respostas invertida falharia. `app/templates/chamados/painel_gestao.html:188-190,393-423,519-541`, `app/core/tests/test_setas_voltar_origem.py:165-178`, `app/docs/CORTES.md:2932`.

3. **Abrir em outra aba pelo menu nativo contorna a espera.** Acender Cobrar, antes da resposta abrir o menu de contexto da pílula e escolher outra aba. O `href` anterior continua disponível e os únicos eventos interceptados são `click` e `auxclick`. V1 estendido à abertura pelo menu nativo falharia. Reprodução no navegador [nao verificado]. `app/templates/chamados/painel_gestao.html:256,410-446`, `app/core/tests/test_setas_voltar_origem.py:124-130,165-178`.

**Os três bloqueios anteriores**

- **1 — Cura parcial.** Clique comum durante pedidos em voo é recusado. Permanecem os três caminhos acima. `app/templates/chamados/painel_gestao.html:410-445`.
- **2 — Curado na origem.** Receber parcial sem marcador preserva o endereço e permite atualizar contador e aviso. V4 cobre essa sequência. Login completo no navegador [nao verificado]. `app/templates/chamados/painel_gestao.html:393-396,449-483`, `app/core/tests/test_setas_voltar_origem.py:206-214`.
- **3 — Curado na origem.** Cancelar a navegação e clicar novamente funciona, pois somente pedidos da lista desabilitam o link. V5 cobre a sequência. `app/templates/chamados/painel_gestao.html:411-446`, `app/core/tests/test_setas_voltar_origem.py:216-224`.

**Demais caminhos**

- **Término:** erro, cancelamento, timeout quando emitido e 500 liberam o pedido. Em 204, HTMX conserva a lista e emite `afterRequest`. A origem removida recebe o tratamento local. `app/core/tests/vendor/htmx-1.9.10.min.js:1`, `app/templates/chamados/painel_gestao.html:420-437`.
- **Voltar pelo navegador:** `pageshow` restaura o texto conforme os pedidos restantes. Restauração real com pedido pendente [nao verificado]. `app/templates/chamados/painel_gestao.html:446`.
- **Filtros:** pílula, empresa, praça, urgência, busca, pessoa e paginação convergem no parcial efetivo. `app/templates/chamados/painel_gestao.html:144-201,519-541,749-781`, `app/templates/chamados/partials/_paginacao_chamados.html:6-11`, `app/templates/chamados/partials/_lista_resumo.html:4-17`.
- **Sem pedido:** alterações locais de apresentação conservam o recorte efetivo. Atualização do endereço também ocorre em `aplicarFiltros`. `app/templates/chamados/painel_gestao.html:449-483,595-622`.
- **Ctrl, botão do meio e Enter:** o bloqueio precede a verificação dos modificadores e vale para `click` e `auxclick`. Execução real por teclado [nao verificado]. `app/templates/chamados/painel_gestao.html:438-445`.
- **Permissões:** predicado compartilhado entre a Central e a Resolver. Sem link, o registro dos eventos termina imediatamente. A quebra de linha da faixa também beneficia esses usuários. `app/chamados/views.py:47-54,852-857`, `app/chamados/views_resolver.py:40-43`, `app/templates/chamados/painel_gestao.html:205,253-260,407-408`.
- **Cascas:** Central continua em `base.html`. Resolver conserva `base_tpl`, e ambas as cascas carregam HTMX 1.9.10. `app/templates/chamados/painel_gestao.html:1`, `app/templates/chamados/resolver.html:1`, `app/templates/base.html:19`, `app/templates/base_app.html:19`.
- **Celular:** faixa com quebra de linha e largura máxima. V6 mede excesso horizontal a 390 px. Visibilidade individual dos botões e sobreposição vertical [nao verificado]. `app/templates/chamados/painel_gestao.html:142,205,271`, `app/core/tests/test_setas_voltar_origem.py:226-236`.

**Fila**

1. Dono Central/UI — paginação preexistente perde `colab_id`, modo e pode truncar busca com `&`. `app/templates/chamados/partials/_paginacao_chamados.html:6-11`, `app/templates/chamados/partials/_lista_resumo.html:12-17`.
2. Dono Central/UI — os caminhos antigos de `refresh` da lista apontam para wrapper sem `hx-get`. `app/templates/chamados/partials/_lista_chamados.html:135-137,170`, `app/templates/chamados/painel_gestao.html:272`.

**RED e escopo**

- V1–V5 têm quedas coerentes na BASE pelos motivos declarados no pedido. V6 mede largura, mas não testa todos os estados da faixa. `app/core/tests/test_setas_voltar_origem.py:165-236`.
- O transporte falso injeta os términos, omite cabeçalhos e entrega as respostas de V1 em ordem fixa. Essas limitações deixam escapar os bloqueios identificados. `app/core/tests/test_setas_voltar_origem.py:132-146,172-174`.
- Docstring corrigida. L2 e L3 mantêm a conferência da ida e da volta. `app/chamados/tests/test_resolver.py:125`, `app/core/tests/test_setas_voltar_origem.py:238-267`.
- Os 14 defeitos e a passagem do código certo na pista são dados recebidos. Execução independente e identidade Git da cópia [nao verificado].

## 28/12 02:24 · sessao 595851e2ac5a · ESCOPO-POR-BASE · verificador · origem=Code

RESUMO: bloqueia 6 | fila 5 | commit 8af092ee400f28c9513ca0571c6d62b5d15af4d4 | proximo: voltar ao Ronald | onde: app/core/views_usuarios.py:96

## Bloqueios

1. **Escalada em dois passos.** C redefine a senha de T pela ficha da equipe, depois S promove T. A promoção grava somente `is_superuser`. A senha conhecida por C continua válida, permitindo acesso como superusuário. `app/core/credenciais.py:227-235`, `app/core/views_usuarios.py:96-97`, `app/api/login_helpers.py:145-158`. RED faltante: encadear RED59, RED10 e login, exigindo recusa da credencial anterior.

2. **Exclusão indireta de setor pelo Django Admin.** C com `delete_empresa` exclui empresa sem postos nem colaboradores, mas com setor e membros. A exclusão em cascata alcança Setor, cujo sinal elimina Group e seus vínculos. `app/colaboradores/admin.py:7-19`, `app/colaboradores/models.py:604-607`, `app/colaboradores/signals.py:32-43`. RED faltante: POST em `admin:colaboradores_empresa_delete`, exigindo preservação integral do setor e dos vínculos.

3. **Despareamento de superusuário pelo Django Admin.** C com permissão nativa de dispositivo pode alterar ou excluir aparelho vinculado a U. A proteção do reset de onboarding não alcança essa porta. `app/colaboradores/admin.py:74-97`, `app/core/credenciais.py:189-223`. RED faltante: estender RED19 aos POSTs individuais e em massa de `DeviceColaboradorAdmin`.

4. **Desligamento agendado interrompe o processamento comum.** S agenda desligamento de U, seguido de outro colaborador comum. Na data, o cron passa `user=None`, recebe `ContaProtegida` e interrompe o lote antes do próximo colaborador. `app/colaboradores/services/desligamento.py:174-186`, `app/core/credenciais.py:53-59`, `app/colaboradores/management/commands/efetivar_desligamentos_agendados.py:38-58`. RED22 de agendamento termina antes da efetivação (`app/core/tests/test_chave_contas.py:250`).

5. **CPF antigo regravado silenciosamente.** C inicia transferência de posto de colaborador ligado a U. S altera seu CPF e sincroniza o login. C prossegue com o objeto carregado anteriormente. `salvar_inteiro` restaura o CPF antigo, deixando cadastro e login divergentes. `app/colaboradores/views.py:1601-1606,1634-1662`, `app/colaboradores/services/colaborador.py:159-166`. RED faltante: variante concorrente do RED53 pelas duas portas reais.

6. **Inversão de travas no Admin.** O DELETE de usuário vinculado trava User primeiro e precisa atualizar `Colaborador.usuario` por `SET_NULL`. O desligamento concorrente trava Colaborador primeiro e espera User. Há ciclo possível. `app/core/admin.py:136-138,167-180`, `app/colaboradores/models.py:351`, `app/colaboradores/services/desligamento.py:160-186`. RED faltante: exclusão administrativa concorrente com desligamento comum. Execução do deadlock [nao verificado].

## Conferência dos demais pontos

- As portas diretas de setor, quadro, criação da equipe e perfil receberam a chave. `app/core/views_usuarios.py:215,266,287,386`, `app/core/views_quadro.py:22`, `app/core/credenciais.py:168`.
- A exclusão do supervisor **relê a promoção sob trava**, depois da tentativa de mover postos. A recusa desfaz a transação externa, inclusive as alterações e a trilha dos postos. `app/core/views_supervisao_campo.py:232-264`, `app/colaboradores/services/estrutura.py:241-245,447-459`.
- A ordem posto → ligação → conta e o `FOR NO KEY UPDATE` estão presentes. O teste cobra a ordem ligação → conta. `app/colaboradores/services/estrutura.py:211-220,386,399,447-456`, `app/colaboradores/tests/test_ligacao_conta.py:153-163`.
- Nas portas de senha própria, web e ambos os kernels da API exigem senha atual. Recuperação por e-mail [nao verificado]. `app/core/views.py:286-300`, `app/api/views.py:2880-2916`, `app/api/views_core.py:1203-1239`.
- As contraprovas de leitura, senha, acesso, desligamento imediato, reativação e onboarding comuns continuam com ator comum. `app/core/tests/test_chave_contas.py:527-583,618-635`.
- O preparo superusuário deslocou parte da cobertura dos smokes, mas permanecem provas explícitas de ligação comum e releitura das permissões. `app/core/tests/test_smoke_supervisao_campo.py:1552-1568`, `app/core/tests/test_chave_contas.py:658-673`.

## Fila

1. **Gestão de campo:** antecipar a prova concorrente do RED28. A promoção entre a conferência inicial e a movimentação ainda permite tentar escrever postos, embora a transação seja desfeita. `app/core/views_supervisao_campo.py:232-264`, `app/core/tests/test_chave_contas.py:296-309`.
2. **Cadastro/UI:** a gaveta ainda oferece Reativar para colaborador desligado ligado a U. `app/templates/colaboradores/partials/painel_colaborador.html:163-169`.
3. **Contas/auditoria:** recusas sem trilha específica, edição de dados sem antes/depois e escritas administrativas por escritor distinto. `app/core/credenciais.py:57-58`, `app/core/views_usuarios.py:364`, `app/core/admin.py:157-173`.
4. **Infraestrutura:** seguem escritores de privilégio por comandos e criação direta de sessão pelo crawler. Acesso de conta comum a essas portas [nao verificado]. `app/core/management/commands/setup_grupos.py:16`, `app/core/management/commands/garantir_user_sistema.py:38`, `app/core/management/commands/health_crawl.py:78-99`.
5. **Testes:** RED57/58 repete os GETs já cobrados no RED56. Há oito linhas dispensáveis. O excesso total de 17 linhas e a mordida na BASE permanecem [nao verificado]. `app/core/tests/test_chave_contas.py:464-486,527-534`.

Identidade Git da cópia, matriz real das 27 contas e resultados de execução [nao verificado].

## 28/12 02:22 · sessao c3b95ef53806 · CENTRAL-DE-ACAO-LISTA-F4 · leitura · origem=Code

RESUMO: verde | mesma classe: sim | decisao: reduzir | itens na volta 2: 2 | perguntas de lei: 0 | proximo: pedido fechado da ultima volta | onde: app/chamados/services/resolver_lavrado.py:130

## 1. Mesma classe?

- **B1 — sim.** x_1: “Duas abas podem perder a indicação de leitura viva.” x_2: “A última gravação da sessão pode eliminar a marca de S1.” O novo login é outra manifestação da perda dessa proteção. `app/chamados/services/resolver_lavrado.py:35–63,130–139`.
- **B4 — sim.** x_1: “S1 pode tomar empresa A e esperar B, enquanto S2 [...] toma B e espera A.” x_2: “O universo das empresas pode mudar entre a consulta e a propagação.” Continua sendo inversão de travas. `app/chamados/services/limbo_folgas.py:96–115`.
- O gatilho por classe dispara mesmo com redução da quantidade de bloqueios. `CLAUDE.md:221–234`.

## 2. Quanto afeta?

Números da sonda fornecida, sem conferência independente [nao verificado].

| Medida | Quantidade |
|---|---:|
| Modelos de escala com vínculo | 314 de 409 |
| Modelos em múltiplas empresas, qualquer vínculo | 52 |
| Modelos em múltiplas empresas, vínculo ativo | 29 |
| Edições de modelo em julho e agosto | 9 e 10 |
| Aceites de folga em agosto | 3 |
| Aceites em modelos multiempresa | 0 |
| Chamados de folga vivos | 101 |
| Com sugestão pronta | 25 |
| Em modelo multiempresa | 3 |
| Contas de gestão que entraram em 30 dias | 17 |
| Entradas dessas contas | 291 |
| Duas entradas da mesma conta em até 10 minutos | 7 |

- Sete entradas próximas são oportunidades de exposição ao B1. Três chamados são candidatos ao B4 multiempresa. Quantidade de colaboradores efetivamente afetados, minutos por competência e ocorrências concretas dos defeitos [nao verificado].
- B1, duas abas: quatro operações SQL precisam falhar para a decisão desprotegida, contando dois INSERTs, invalidação e auditoria. Se ambas as decisões percorrem as três tentativas, são pelo menos sete operações falhas no conjunto. `app/chamados/services/lista_resolver_lavrada.py:323–340,378–401`.
- B1, novo login: três operações falhas bastam, com auditoria bem-sucedida. `app/chamados/services/resolver_lavrado.py:130–139`.
- As operações podem compartilhar uma causa. Uma restrição de escrita nas tabelas de aviso e auditoria permite falhas SQL recuperáveis por savepoints e confirmação do ato. Ocorrência dessa condição em produção [nao verificado]. `app/core/observ.py:129–154`, `app/chamados/tests/test_avisos_resolver.py:49–96`.
- A exposição medida recomenda redução. A regra preserva os bloqueios obrigatórios, inclusive com impacto inferior a dez colaboradores. `CLAUDE.md:250–253`.

## 3. Bloqueia pelo princípio do 7b?

| Sequência | Resultado para a pessoa | Julgamento |
|---|---|---|
| B1, duas abas e auditoria falha | Sucesso no ato, seguido do reaparecimento do chamado na lista preparada. | **Bloqueia.** `lista_resolver_lavrada.py:323–340`, `resolver_lavrado.py:35–63` |
| B1, novo login | A decisão está gravada, mas a nova sessão apresenta a lista antiga. | **Bloqueia.** `app/core/signals.py:47–53`, `resolver_lavrado.py:130–139` |
| B4, transferência | Espera cruzada, com possibilidade de erro técnico durante a propagação. | **Bloqueia.** `limbo_folgas.py:96–115`, `app/escala/services/cadastro_tipo.py:440–469` |
| B4, vínculo novo | Espera entre a Empresa e a trava forte do modelo exigida pela FK. | **Bloqueia.** `limbo_folgas.py:96–107`, `app/escala/tests/test_cadastro_tipo_service.py:172–182` |

- **Duração B1:** até a integral que enxergue a decisão ou a rejeição da fotografia com idade superior a 25 minutos. O relógio dispara a cada dez minutos. Prazo efetivo [nao verificado]. `app/config/crons.py:431–432`, `app/chamados/services/resolver_lavrado.py:20–27`.
- B1 mostra informação desatualizada com aparência de atualização. Dinheiro incorreto, alteração de exportada ou perda irreversível pela sequência de leitura [nao verificado]. `app/chamados/views_resolver.py:263–268`, `app/templates/chamados/resolver.html:27–30`.
- **Deadlock:** PostgreSQL escolhe uma vítima e devolve SQLSTATE `40P01`. A outra transação pode prosseguir. A espera efetiva [nao verificado].
- Se a exceção escapar do atomic exterior do Aceitar folga, suas escritas são revertidas. Atualmente não existe tratamento específico de `40P01` nessa porta, podendo resultar em erro HTTP. `app/chamados/services/limbo_folgas.py:95–124`, `app/chamados/views.py:464–467`.
- **Atenção:** há captura abrangente de exceções na regeneração histórica. Um deadlock recuperado por savepoint pode ser engolido, permitindo prosseguir com propagação incompleta. A garantia de ausência de gravação parcial exige RED específico. `app/escala/services/cadastro_tipo.py:431–444`, `app/ponto/portas/celula.py:122–139,274–301`.
- As guardas de competência exportada existem. Dinheiro incorreto efetivamente gravado por essas sequências [nao verificado]. `app/ponto/portas/celula.py:255–258,358`.
- **Main:** a espera cruzada entre empresas já era possível pelo atomic interno de `salvar_tipo`. A trava forte explícita do Aceitar folga acrescentou o caminho pela FK. Comparação independente com a árvore da main [nao verificado]. `app/escala/services/cadastro_tipo.py:388–396,455–469`, `app/chamados/services/limbo_folgas.py:96`.
- **Aval (4): descumprido nos dois B1.** B4 também o descumpre se houver confirmação parcial ou confirmação sem o aviso correspondente. Uma recusa íntegra e explícita cabe no aval. `app/docs/CORTES.md:2851`, `CLAUDE.md:166–172`.

## 4. Menor cura

### B1

Contagem proposta de linhas adicionadas e removidas, incluindo ajustes de assinatura. Diff efetivo [nao verificado].

| Alternativa | Entram | Saem | Resultado |
|---|---:|---:|---|
| A. Consultar falha pendente da conta | 1 | 3 | Cura novo login. |
| B. Consultar qualquer falha pendente, retirar marca e chave da sessão | 16 | 51 | Cura a dependência de sessão enquanto existir ocorrência durável. |

`app/chamados/services/resolver_lavrado.py:30–63,122–141`, `app/chamados/services/lista_resolver_lavrada.py:19,323–345`, `app/chamados/views_resolver.py:263–264`.

- A conserva a corrida quando a auditoria de emergência falha. B isoladamente perde inclusive a proteção de uma única aba nessa condição. `app/core/observ.py:138–154`, `app/chamados/services/lista_resolver_lavrada.py:329–340`.
- **Redução escolhida: B com proteção de emergência independente da sessão autenticada.** Reutilizar o armazenamento de sessões já existente para uma ocorrência de emergência por UUID, exclusivamente quando a auditoria falhar. A integral recolhe e baixa somente as ocorrências fotografadas. Eliminar o dicionário concorrente e o HMAC. Viabilidade e contagem final desse desenho [nao verificado]. `app/config/settings/base.py:143`, `app/chamados/services/lista_resolver_lavrada.py:452–478`.
- A proteção precisa sobreviver à invalidação das sessões de login. Se essa prova falhar, permanece bloqueio do item (4). `app/core/views.py:29–42`, `app/docs/CORTES.md:2851`.
- B2 conserva a releitura da HE pela autoridade atual. Os testes de concorrência e baixa por UUID continuam obrigatórios. Os testes que inspecionam o dicionário de sessão passam a verificar a ausência dos casos decididos e o retorno à tabela após a integral. `app/chamados/services/resolver_lavrado.py:66–75`, `app/chamados/tests/test_resolver_lavrado.py:416–497,719–733`.

### B4

| Alternativa | Julgamento |
|---|---|
| A. Travar e reconferir empresas | Exige estabilizar também colaboradores e vínculos. A igualdade numa releitura ainda permite mudança posterior. `app/colaboradores/services/colaborador.py:72–95`. |
| B. Retirar atomic exterior | Conserva a espera cruzada herdada. Emitir aviso junto de cada vínculo exigiria alcançar a propagação interna de `salvar_tipo`. `app/escala/services/cadastro_tipo.py:388–484`. |
| C. Recusa explícita por deadlock | Cabe no aval, desde que assegure rollback integral do ato da Resolver. `app/docs/CORTES.md:2851,2858`. |

**Escolho C.** Capturar exclusivamente SQLSTATE `40P01` em `limbo_folgas.py`, incluindo sua eventual captura interna pela regeneração, assegurar a reversão do atomic exterior e devolver “Tente novamente. Nada foi gravado.” Uma captura exterior isolada é insuficiente. `app/escala/services/cadastro_tipo.py:440–444`, `app/chamados/services/limbo_folgas.py:95–124`.

Se a vítima for o editor legado e sua regeneração engolir o erro, a integralidade desse outro ato permanece pendente de prova. `app/escala/services/cadastro_tipo.py:440–444`.

## 5. Lista fechada da volta 2

| Item | Arquivos | RED obrigatório | Teto produto/teste | [nao verificado]
|---|---|---|---:|
| B1 | `lista_resolver_lavrada.py:323`, `resolver_lavrado.py:35,130`, `views_resolver.py:263` | Duas abas, integral intermediária, falha SQL também na auditoria e novo login. Ato persistido, ausência do caso decidido, retorno à tabela somente após confirmação. `test_resolver_lavrado.py:440` | 40/100 |
| B4 | `limbo_folgas.py:95` | Transferência e vínculo concorrentes, deadlock escapado e engolido, recusa íntegra, repetição bem-sucedida. `test_resolver_decide.py:1634` | 20/100 |

**Teto proposto: 60 linhas adicionadas de produto e 200 de teste.** Contagem efetiva e execução [nao verificado]. [nao verificado]

- Preservar as provas B2, B3, rollback, exportada, paridade e desempenho. Uma volta restante, exclusivamente em `chamados/`, sem migration. `app/docs/CORTES.md:2854–2859`.
- Se qualquer bloqueio obrigatório sobreviver, encerrar sem pouso. `CLAUDE.md:277–281`. [nao verificado]
- Registrar no RELATO: `DECIDIDO PELA LEI CLAUDE.md, PARADA 3 e ENTRADA-DE-OBRA (5): reduzir | contestavel`, com números, alternativas e reversão. `CLAUDE.md:230–236`.
- Registrar a fila da linha secundária faltante no ESMERIL e atualizar o estado da F4. `app/chamados/tests/test_resolver_lavrado.py:660–670`, `app/docs/BACKLOG.md:3062`.

## 6. Perguntas de lei

**0.** A decisão está respondida pelo princípio, pelo teto e pelo aval específico. `CLAUDE.md:166–182,230–253`, `app/docs/CORTES.md:2851–2859`.

Somente leitura. Identidade independente do HEAD e execução das provas [nao verificado]. Uma janela de leitura excedeu o limite solicitado de aproximadamente 120 linhas.

## 28/12 02:22 · sessao aa8a3f00620d · CENTRAL-DE-ACAO-LISTA-F5 · leitura · origem=Code

RESUMO: achado | procedem 11 de 11 | bloqueiam 10 | conserto 110 linhas de produto, 125 de teste [nao verificado] | proximo: construtor da volta 1, C5 fica na fila do deploy | onde: app/chamados/views_resolver.py:294

## 1. Julgamento dos bloqueios

A cópia não contém metadados Git acessíveis. A comparação exata com `3935de20b` e a execução dos REDs ficam [nao verificado]. A coluna Central distingue a herança indicada pelos anexos e pelas portas legadas presentes na cópia.

| Bloqueio | Julgamento | Central anterior e origem |
|---|---|---|
| V1 | **PROCEDE** | Central já aceita referências diretamente no POST. A obra criou a oferta assinada sem distinguir confirmação. `app/chamados/views_cobrar.py:426-468`; `app/chamados/views_resolver.py:260-309`. |
| V2 | **PROCEDE** | Central não exige identidade assinada. A omissão da data na nova identidade é da obra. `app/chamados/services/validacao.py:1212-1217`. |
| V3 | **PROCEDE** | O desacordo entre a lista lavrada e a nova âncora é da porta de marcação da Resolver. `app/chamados/views_resolver.py:266-284`. |
| V4 | **PROCEDE** | Central usa o executor sem `confirmados`; a impossibilidade de selecionar ambas as metades pela linha da Resolver nasceu nesta obra. `app/chamados/views_cobrar.py:466`; `app/chamados/services/validacao.py:1342-1350`. |
| V5 | **PROCEDE** | Central já tem o mesmo desenho de trilha após o retorno do executor. `app/chamados/views_cobrar.py:458-468`. |
| C1 | **PROCEDE** | A confirmação pelo novo envelope reduz o universo da partição. `app/chamados/views_cobrar.py:146-156,194`. |
| C2 | **PROCEDE** | A substituição dos filtros pelos IDs está no novo envelope. `app/chamados/views_cobrar.py:146-154`. |
| C3 | **PROCEDE** | O envelope introduzido pela obra pode ser reaproveitado em outro dia. `app/chamados/views_cobrar.py:79-92,194`. |
| C4 | **PROCEDE** | Os envelopes novos identificam o usuário pelo PK, sem schema. `app/chamados/views_resolver.py:327-330`; `app/chamados/views_cobrar.py:146-150`. |
| C5 | **PROCEDE MAS NAO BLOQUEIA** | Janela herdada do HUP do deploy e da cobrança anterior sem reserva, conforme x_3. `bin/deploy.sh:302-305,330-338`. |
| C6 | **PROCEDE** | O sumário coletivo obrigatório da obra pode faltar após envios consumados. `app/chamados/views_cobrar.py:175-196`. |

Nenhum dos 11 achados está inteiramente curado na cópia. V1–V5 e C1–C4/C6 atingem a entrega obrigatória dos itens 2, 3 e 6 do corte. `app/docs/CORTES.md:2933-2937`; `CLAUDE.md:166-171`.

### Sequências pelas portas de produção

- **V1.** GET `marcar=1` → formulário de prévia → POST direto em `resolver_validar` → executor. Sem JS, esse formulário envia para o escritor. Há formulários nativos na casa, inclusive login, com processamento do POST no servidor. O defeito é a autorização concedida pelo envelope da oferta, inclusive para uma referência elegível omitida da confirmação. `app/templates/chamados/resolver.html:89-110`; `app/chamados/views_resolver.py:297-309`; `app/templates/login.html:131-147`; `app/core/views.py:45-79`.
- **V2.** Marcar → prévia → `rechavear_data_evento` → confirmar envelope anterior. A identidade compara disputa, âncora, colaborador, instante e resposta, omitindo a data utilizada pelo plantio. `app/chamados/services/fio.py:1650-1721`; `app/chamados/services/validacao.py:1212-1217,1251-1253`; `app/chamados/services/materializacao.py:627,702`.
- **V3.** Lavrar → `reapontar_resolvedora` → GET de marcação sobre a lavra antiga → confirmar. A identidade passa a conter a âncora corrente sem verificar se coincide com o chamado da linha. `app/chamados/services/fio.py:1588-1598`; `app/chamados/services/resolver_lavrado.py:115-145`; `app/chamados/views_resolver.py:273-283`.
- **V4.** Duas metades A → uma pessoa na lista → uma referência marcável → servidor exige a irmã na confirmação. A autoridade já existe em `par_do_intervalo`; falta transportar o par na prévia. `app/chamados/services/resolver.py:198-204`; `app/templates/chamados/resolver.html:110`; `app/chamados/services/materializacao.py:198-265`; `app/chamados/services/validacao.py:1342-1350`.
- **V5.** Confirmar duas respostas → primeira transação concluída → segunda levanta exceção → não chega ao registrador coletivo. O teste existente demonstra a fronteira de rollback por item. `app/chamados/services/validacao.py:1320-1394`; `app/chamados/views_resolver.py:309-311`; `app/chamados/tests/test_a27_recusa_com_dono.py:441-473`.
- **C1.** Prévia com pai e destino vivos → envelope conserva apenas IDs Cobrar → confirmação reparte novamente → crédito do destino ausente pode cair no pai. `app/chamados/views_cobrar.py:152-156,194`; `app/chamados/services/raiox.py:178-187`; `app/chamados/services/disputa_emissao.py:434-479`.
- **C2.** Prévia por praça ou posto → transferência pela porta de cadastro → POST anterior. A seleção por ID sobrevive à mudança do filtro. A interseção por pessoa já existe, mas a segunda seleção está incompleta. `app/colaboradores/views.py:399-436`; `app/chamados/views_cobrar.py:146-154,175-181`.
- **C3.** Prévia → envio → reenvio no dia seguinte. A reserva consulta o novo dia e o envelope continua aceito. `app/chamados/views_cobrar.py:79-92,146-150,172,194`.
- **C4.** Prévia no schema A → autenticação no B com PK coincidente → confirmação anterior. A chave é global e a comparação é pelo PK. A casa já incorpora schema e usuário à identidade do ETag da Central, forma reaproveitável no envelope. `app/config/settings/base.py:7`; `app/config/settings/saas.py:67-74`; `app/chamados/views.py:961-962`; `app/chamados/services/painel.py:79-93`.
- **C6.** Primeira cobrança conclui → segunda reserva → falha na gravação do desfecho → exceção interrompe o laço → sumário ausente. `app/chamados/views_cobrar.py:59-117,175-196`.

### C5 — destino separado

O HUP permite terminar requisições antigas enquanto workers novos importam a árvore publicada. A janela vale para as portas atendidas por esses workers. `bin/deploy.sh:302-305,330-338`.

Segundo x_3, a Central anterior podia cobrar duas vezes pela consulta concorrente à ausência da nota, inclusive com dois cliques. A obra introduziu a reserva antes do push e curou a concorrência entre executores novos. `app/chamados/views_cobrar.py:59-94`; `app/chamados/tests/test_resolver_cobrar_massa.py:260-267`. A corrida contra o código antigo durante a recarga permanece [nao verificado] por execução.

A janela é de publicação de versões, com destino na fila do deploy pelo PRINCIPIO. A cura exigiria compatibilidade de publicação entre versões. `CLAUDE.md:166-178`; `bin/deploy.sh:302-338`. **Zero linhas nesta volta.**

## 2. Curas, na ordem MENOS-E-MAIS

Os trechos novos abaixo são propostas literais para o construtor, com integração e contagem de diff [nao verificado].

### Cura A — uma confirmação para C1, C2, C3 e C4

**Hoje**, `app/chamados/views_cobrar.py:146-156,194`:

```python
usuario, recorte, confirmados = signing.loads(envelope, salt=SALT_COBRANCA)
# ...
ids = [cid for cid, verbo in part['mapa'].items() if verbo == 'cobrar']
# envelope:
[request.user.pk, ids, destinatarios]
```

**Novo:** incorporar os filtros efetivos, o dia, o schema e a origem ao envelope. Conservar o universo necessário à partição e restringir os candidatos depois dela.

```python
usuario, cliente, dia_previa, origem, filtros, recorte, confirmados = signing.loads(
    envelope, salt=SALT_COBRANCA)
if (usuario, cliente, dia_previa, origem) != (
        request.user.pk, schema, hoje.isoformat(), da_resolver):
    return JsonResponse({'ok': False, 'erros': ['Abra a prévia novamente.']}, status=403)
```

Envelope novo:

```python
[request.user.pk, schema, hoje.isoformat(), da_resolver, filtros, ids, destinatarios]
```

Central reconstrói `montar_qs_filtrado(*filtros)`; Resolver usa os vivos das pessoas do recorte assinado para a partição. Em ambas:

```python
if recorte is not None:
    alvos = set(recorte)
    ids = [cid for cid in ids if cid in alvos]
```

Para os filtros da Resolver, reutilizar os leitores existentes:

```python
def _ids_no_recorte(ids, filtros):
    entradas, empresa, motivo = filtros
    casos = resolver.casos_de_chamado(dict.fromkeys(ids, resolver.COBRAR))
    resolver._com_dia(casos)
    return {c['chamado'].pk for c in resolver.do_quadro(
        resolver.no_recorte(casos, entradas, empresa), resolver.COBRAR, motivo)}
```

`app/chamados/services/resolver.py:56-61,86-105`; `app/chamados/services/painel.py:96-132`.

Na entrada `app/chamados/views_resolver.py:327-334,355-358`, assinar e conferir também `getattr(connection, 'schema_name', '')` e `[dados['entradas'], empresa, motivo]`. A origem permanece distinta. Preservar o POST legado da Central.

Em `app/chamados/views_cobrar.py:65-80`, reconferir o filtro da Resolver e o dia sob a trava já existente:

```python
if filtros_resolver is not None and not _ids_no_recorte([ch.pk], filtros_resolver):
    return 'fora_da_fila', 'O chamado saiu do recorte.'
if dia_previa is not None and dia_previa != hoje.isoformat():
    return 'fora_da_previa', 'Abra a prévia novamente.'
```

Preservar `pessoa not in confirmados` de `app/chamados/views_cobrar.py:178`. No fallback vivo, conservar `cobraveis` da mesma forma que a leitura lavrada. `app/chamados/services/resolver.py:172-185`; `app/chamados/services/resolver_lavrado.py:170`.

**Leitores/escritores e risco:** Central, Resolver, nota e reserva diária conservam as portas atuais. Pode aumentar a leitura no clique de prévia/confirmação, especialmente a resolução dos dias. Não chamar a fila inteira nem acrescentar juiz à abertura. `app/templates/chamados/painel_gestao.html:65-78`; `app/chamados/views_cobrar.py:34-118`; `app/chamados/services/resolver.py:86-100`.

| RED pela porta | Defeito literal a plantar |
|---|---|
| C1. Fixture de crédito no destino, prévia anuncia Ana e confirmação envia uma. `self.assertEqual(enviado['enviados'], 1)` | `qs = qs.filter(pk__in=recorte)` antes de `particionar_verbos`. |
| C2. Prévia Central por praça e Resolver por posto; transferir pela porta; ambos os envios com `self.assertEqual(r['enviados'], 0)` e `push.assert_not_called()` | `filtros = ['', '', '', '', '']` na Central; retirar `_ids_no_recorte` na Resolver. | [nao verificado]
| C3. Confirmar hoje e repetir envelope amanhã. `self.assertFalse(r['ok']); self.assertEqual(push.call_count, 1)` | Substituir `dia_previa` por `hoje.isoformat()` na comparação e retirar a guarda sob trava. | [nao verificado]
| C4. Dois tenants com PKs coincidentes. Recusar oferta A→B e confirmação A→B. `push.assert_not_called()` | Substituir `cliente` por `schema` na comparação. | [nao verificado]

Fixtures: `app/chamados/tests/test_creditos_perguntas_recorte.py:145-158`; `app/chamados/tests/test_resolver_cobrar_massa.py:75,99,151,319-347`; `app/tenants/test_isolamento.py:36-67`. Execução dos REDs [nao verificado].

### Cura B — uma prévia assinada para V1, V2, V3 e V4

**Hoje**, `app/chamados/views_resolver.py:273-284,307-309`:

```python
telas.append(t)
return _envelope_validacao(request, url_atual, telas)
# ...
confirmados = {pk: identidade for pk, identidade in itens if str(pk) in escolhidas}
```

**Novo:** separar oferta e confirmação pelo salt existente acrescido de `.oferta`. Vincular ambas ao schema. Na marcação conferir a âncora e transportar a irmã pelo leitor vigente.

```python
if p is None or p.disputa.colaborador_id != c['colab'].pk or not pergunta_viva(p):
    continue
if chamado_que_lista(p) != getattr(c['chamado'], 'pk', None):
    continue
```

Dentro do ramo elegível:

```python
grupo = [t]
q, _, _ = par_do_intervalo(p.disputa, p)
if q is not None and not DecisaoPergunta.composta(q).validada_em:
    if pergunta_viva(q) and validacao.classe_do_lote(q)[0] == validacao.LOTE_A:
        grupo.append(RespostaParaTela(q))
grupos[str(t.pk)] = [(u.pk, validacao.identidade_confirmada(u),
    f'{c["colab"].nome} · {u.data_evento} · {u.pergunta.pergunta} · {u.resposta_display}')
    for u in grupo]
```

Na identidade, `app/chamados/services/validacao.py:1216-1217`:

```python
return [tela.disputa_id, chamado_que_lista(tela.pergunta), tela.disputa.colaborador_id,
        str(tela.respondida_em), resposta_vista(tela), str(tela.data_evento)]
```

Na porta POST, após as guardas atuais:

```python
if previa:
    selecionados = [item for ref in escolhidas for item in itens.get(ref, [])]
    envelope = signing.dumps(
        [usuario, cliente, recorte, None, [(pk, ident) for pk, ident, _ in selecionados]],
        salt=SALT_VALIDACAO, compress=True)
    return JsonResponse({'ok': True, 'previa_validacao': envelope,
                         'texto': '\n'.join(txt for _, _, txt in selecionados)})
```

A confirmação da lista usa `confirmados = dict(itens)` do envelope seletivo. Uma oferta enviada diretamente à fase de escrita falha na assinatura. A gaveta integral conserva seu envelope de conteúdo apresentado, atualizado com schema e data. `app/chamados/views_resolver.py:260-312,471-478`; `app/templates/chamados/partials/_resolver_pessoa.html:143-154`.

Em `app/templates/chamados/resolver.html:91`, acrescentar:

```html
<input type="hidden" name="previa" value="1">
```

Em `app/templates/chamados/partials/_js_resolver.html:545,685-708`, reaproveitar a chamada de prévia da cobrança:

```javascript
if (resposta.ok && dados.previa_validacao)
  return {tipo: 'sucesso', msg: dados.texto, previaValidacao: dados.previa_validacao};
```

Mostrar o texto devolvido pelo servidor. No confirmar, `form.elements.previa.value = '0'` e substituir `envelope_validacao.value` pelo envelope seletivo.

**Leitores/escritores e risco:** marcação, gaveta integral, Central, IA e escritor individual compartilham os seletores existentes. A irmã inelegível continua com a recusa vigente; envelopes antigos serão recusados e a marcação poderá realizar consultas adicionais. `app/chamados/services/validacao.py:1234-1254,1328-1358`; `app/chamados/views_cobrar.py:330,466`; `app/core/views_ia.py:186`.

| RED pela porta | Defeito literal a plantar |
|---|---|
| V1. POST da oferta diretamente ao escritor → `self.assertEqual(r.status_code, 403); self.verificar()`. Prévia A e POST trocando A por B → B continua pendente. | `selecionados = [item for grupo in itens.values() for item in grupo]` |
| V2. Prévia → `rechavear_data_evento(p, DIA + timedelta(days=1), motivo='teste')` → confirmar → `self.verificar()` | Retirar `str(tela.data_evento)` da identidade. | [nao verificado]
| V3. Lavrar → `reapontar_resolvedora(p, outro_chamado)` → marcação → `self.assertNotContains(tela, f'name="refs" value="{p.pk}"')` | Retirar a comparação `chamado_que_lista(p) != getattr(c['chamado'], 'pk', None)`. |
| V4. Marcar uma linha com duas metades A; prévia contém ambas as horas; confirmar → `_assert_par_gravado()` | Retirar `grupo.append(RespostaParaTela(q))`. |

Fixtures: `app/chamados/tests/test_resolver_validacao_lote.py:65-78,127-176,296-309`; `app/chamados/tests/test_bug_par_projetado.py:136-179,265`. Execução [nao verificado].

### Cura C — o mesmo fechamento de trilha para V5 e C6

**Hoje**:

```python
resultado = validacao.validar_lote_classe_a(...)
registrar_validou_lote_tela(request, confirmados, resultado)
```

```python
estado, _ = _cobrar_pessoa(...)
# ... no fim:
evento('cobrar_massa', 'ChamadoColaborador', None, depois=resultado, ator=request.user, estrito=True)
```

`app/chamados/views_resolver.py:309-311`; `app/chamados/views_cobrar.py:181-195`.

**Novo:** um tratamento comum para a interrupção, preservando a exceção original.

```python
def com_trilha_parcial(ato, registrar_interrupcao):
    try:
        return ato()
    except Exception as falha:
        try:
            registrar_interrupcao()
        except Exception as falha_trilha:
            raise falha from falha_trilha
        raise
```

Em `app/chamados/services/validacao.py:1257,1296`, aceitar `parcial=None` e fotografar o resultado antes de cada novo item:

```python
if parcial is not None:
    parcial.update(validadas=len(aceitas | pelo_par), recusados=recusados.copy(),
                   nao_gravados=nao_gravados.copy(), ref_interrompida=ref)
```

Usar o mesmo fechamento para `validar_lote_tela` e `validar_confirmadas`. Em `app/chamados/views_cobrar.py:446-454`, substituir `registrar_log` por `evento(..., estrito=True)`, conservando ação, descrição, ator e resultado.

Na cobrança, extrair o dicionário existente de resultado para `sumario()` e envolver `_cobrar_pessoa` com `com_trilha_parcial`. No erro, registrar `cobrar_massa` com `sumario()`, `interrompido=True`, `pessoa_interrompida=pessoa` e o resultado incerto da tentativa. A reserva existente continua valendo.

**Risco:** falha da própria auditoria ainda pode impedir a linha; ambas as exceções ficam na cadeia. Uma transação global alteraria a fronteira por item e seria inadequada para push já enviado. `app/core/observ.py:94-110,137-152`; `app/chamados/services/validacao.py:1320`; `app/chamados/views_cobrar.py:59-118`.

- **RED V5:** primeiro escritor real, segundo `raise RuntimeError('segundo item')`. Exigir `self.verificar(a)` e `self.assertEqual((r['validadas'], r['interrompido']), (1, True))`. Mutante: retirar `registrar_interrupcao()` do tratamento comum. `app/chamados/tests/test_resolver_validacao_lote.py:176`.
- **RED C6:** primeira cobrança real com push simulado, falha ao registrar o desfecho da segunda. Exigir propagação do erro, duas reservas, uma nota e `self.assertEqual((r['enviados'], r['incertos'], r['interrompido']), (1, 1, True))`. Mesmo mutante. `app/chamados/tests/test_resolver_cobrar_massa.py:293,350`.

## 3. Apetite e fila

| Grupo | Produto | Teste | [nao verificado]
|---|---:|---:|
| A — C1–C4 | 39 | 56 |
| B — V1–V4 | 39 | 44 |
| C — V5/C6, fechamento comum | 27 | 22 |
| Fila barata | 5 | 3 |
| **Total previsto** | **110** | **125** |

Contagem de planejamento, com reaproveitamento dos blocos existentes. O diff efetivo fica [nao verificado]. O desenho com tratamentos de exceção separados ultrapassaria o teto; por isso a cura comum vem nesta volta.

**Entram agora:**

- Histórico. Após calcular `marcando`, publicar `url_atual` com `marcar=1` e reutilizar esse endereço em `url_marcar`. RED `self.assertIn('marcar=1', tela.context['url_atual'])`. `app/chamados/views_resolver.py:396-420`.
- Cobrança vazia. Omitir o botão da Resolver se `cobraveis` estiver vazio; após a prévia ao vivo, usar `if (!aviso.previa || !aviso.previa.a_enviar) return;`. O resultado zero continua visível no status. `app/chamados/views_resolver.py:423-425`; `app/templates/chamados/partials/_js_resolver.html:698-700`.

**Ficam registrados:**

- C5, transição de versões durante o deploy. `bin/deploy.sh:302-338`.
- Avisos redundantes da validação e devolução. Dono F4. `app/chamados/services/validacao.py:180,314`; `app/chamados/services/resolver_lavrado.py:34-66`.
- Prévia concorrente da Central e perda da resposta individual. `app/templates/chamados/painel_gestao.html:65-88`; `app/templates/chamados/partials/_js_cobranca.html:58`.
- Marca diária da Central na virada da meia-noite. `app/chamados/services/painel.py:353-359`; `app/chamados/tests/test_resolver_cobrar_massa.py:334-347`.
- Exceção do teste vizinho fora da raia. `app/core/tests/test_smoke_resolver_portas.py:184-187`.

## 4. PEDIDO DO CONSTRUTOR

**PAPEL: construir**  
**OBRA: CENTRAL-DE-ACAO-LISTA-F5**  
**APETITE: 110 linhas de produto; estimativa de 125 linhas de teste. Volta 1 de 2 dos itens (2) a (7).**   [nao verificado]
**BASE: @H@. COPIA: @W@ (HEAD = BASE, limpa).**

**CASO-DE-ORIGEM:** o admin marca três respostas A na Resolver, vê a prévia exata e confirma. As três saem da lista. Uma dupla de intervalo apresenta ambas as metades. Na cobrança filtrada por posto, somente os destinatários anunciados que continuam elegíveis recebem push. Uma interrupção técnica no segundo item conserva o resultado coletivo parcial. `app/docs/CORTES.md:2930,2933-2938`.

**ARQUIVOS**

- `app/chamados/views_cobrar.py:34-196,446-468`
- `app/chamados/views_resolver.py:260-334,353-425,471-478`
- `app/chamados/ser

[truncado em 20000 de 23319 caracteres]

## 28/12 02:20 · sessao 8b48e17c0bb2 · BOTAO-PRESO-NO-ENVIANDO · leitura · origem=Code

RESUMO: verde | e obra: nao | saida: cura local L5/ESMERIL | lugares iguais: 2 | perguntas de lei: 0 | proximo: RED de navegador nos dois botoes | onde: app/templates/holerite/_celula_lista.html:31

### 0. O mecanismo

- **Defeito confirmado.** No htmx, `or()` incrementa o contador do indicador e `sr()` incrementa o do desabilitado. Quando são o mesmo elemento, `lr()` decrementa de 2 para 1 ao verificar a classe e de 1 para 0 ao retirar `disabled`. A classe `htmx-request` permanece. `app/core/tests/vendor/htmx-1.9.10.min.js:1`.

| Botão | HTTP 500 | Queda de rede | Resposta boa com troca |
|---|---|---|---|
| Validar e enviar | Clicável, preso em **Enviando…** | Mesmo efeito | Botão renovado ou removido; envio grande mostra progresso |
| Reenviar | Clicável, preso em **Reenviando…** | Mesmo efeito | Botão renovado ou substituído pelo progresso |
| Abrir detalhes da Folha | Clicável, carregamento termina | Mesmo efeito | Lista renovada, seta atualizada |

Fontes da tabela: `app/templates/holerite/_celula_lista.html:27-41`, `app/templates/holerite/_drawer_celula.html:59-62`, `app/holerite/views.py:635-649`, `app/templates/folha/_gestao_lista.html:29-32`, `app/templates/folha/gestao.html:7-25`.

- **A Folha já está protegida.** Herda `hx-indicator="#gestao-carregando"` do ancestral. Indicador e botão são elementos distintos. `app/templates/folha/gestao.html:7,24`; `app/core/tests/vendor/htmx-1.9.10.min.js:1`.
- Em ambas as cascas há toast vermelho no 500 e aviso de conexão na queda de rede. `app/templates/core/_dialogo.html:61-77`; `app/templates/base.html:405`; `app/templates/base_app.html:145`.
- O segundo clique nos botões de holerite consegue disparar outro POST. Validar e enviar exclui os já avisados; Reenviar exclui os já lidos e os avisados nas últimas 24 horas. Retentativas continuam permitidas. `app/holerite/servicos.py:17,92-115,145-157`.
- A proteção contra repetição sequencial existe. Requisições concorrentes podem ler o mesmo estado antes do carimbo; a filtragem usa os objetos carregados. Ocorrência de duplicidade em produção [nao verificado]. `app/holerite/views.py:553-581,635-649`; `app/holerite/servicos.py:92-115`.

### 1. Já faz ou é produção?

Defeito de interface presente na cópia, em dois botões ligados às portas de envio. Ambas as cascas carregam htmx 1.9.10. `app/templates/base.html:19`; `app/templates/base_app.html:19`; `app/templates/holerite/_celula_lista.html:27-41`. Ocorrências efetivas do botão preso em produção [nao verificado].

### 2. Quanto afeta?

- Sonda fornecida, 120 dias: **6 registros de `holerite_envio` e 1 de `holerite_envio_job`**. São eventos de serviço e disparo de job, podendo corresponder ao mesmo envio. `app/holerite/servicos.py:134-141`; `app/holerite/views.py:671-678`.
- Usuários distintos da equipe, cliques por botão, colaboradores efetivamente atingidos, falhas e minutos perdidos por competência [nao verificado].
- Efeito direto da cura sobre o cálculo da folha: **0 minutos e 0 colaboradores com valores alterados**, pela natureza da correção de interface. O efeito efetivo sobre entregas e retentativas em produção [nao verificado]. `app/folha/views_gestao.py:142-187`; `app/holerite/servicos.py:98-141`.
- O limite de dez colaboradores permanece sem medição suficiente. `CLAUDE.md:263-269`.

### 3. Cabe em saída existente?

- Sim, cura local. Nos dois botões, apontar o indicador para `#form-celula` e limitar a troca dos rótulos ao botão desabilitado, pois ambos compartilham o formulário. `app/templates/holerite/_celula_lista.html:31,39`; `app/templates/holerite/_drawer_celula.html:42,59-62`.
- O selo existente precisa acompanhar a cura: exige literalmente `hx-disabled-elt="this"` e `hx-indicator="this"`, combinação causadora do defeito. `app/holerite/tests/test_selo_feedback_envio.py:78-96`.
- Reaproveitar esse selo e o percurso navegador do anexo `x_1`, com RED para 204, 500, rede e segundo clique. Contrato geral que fiscalize a coincidência dos seletores em todos os templates [nao verificado].

### 4. Dependência de obra viva

- **FOLHA-GESTAO-ETAPA-3:** cruza a lista da Folha pelo escopo contratado, especialmente a pessoa aberta. O botão existente já usa indicador separado. Nenhuma fatia adicional necessária. `app/docs/BACKLOG.md:3089`; `app/docs/CORTES.md:2959-2960`; `app/templates/folha/gestao.html:7`.
- **HOLERITE:** as obras identificadas no BACKLOG estão pousadas ou fechadas. Outra obra viva escrevendo os dois templates [nao verificado]. `app/docs/BACKLOG.md:2012,2597-2598`.

### 5. Apetite

Sem obra independente. Cura local pelo ESMERIL, usando a L5 e seu selo existente, com zero juízes novos. `CLAUDE.md:172-184,270-284`; `app/docs/LEIS-UI.md:56-66`.

### 6. Censo da classe

**6 declarações de `hx-disabled-elt` e 5 de `hx-indicator`, em sete lugares**, conforme os sítios enumerados abaixo.

| Arquivo:linha | Indicador / desabilitado | Igual ao caso? |
|---|---|---|
| `app/templates/holerite/_celula_lista.html:31` | this / this | Sim |
| `app/templates/holerite/_celula_lista.html:39` | this / this | Sim |
| `app/templates/folha/_gestao_lista.html:30` | Indicador herdado / this | Não |
| `app/templates/folha/gestao.html:7` | #gestao-carregando / — | Não |
| `app/templates/folha/_rescisao_colaborador.html:3` | #rescisao-carregando / — | Não |
| `app/templates/chamados/resolver.html:31` | #espera-resolver / controles | Não |
| `app/templates/ponto/partials/_troca_de_plantao.html:12` | Formulário / #troca-desfazer | Não |
| `app/templates/ponto/partials/_troca_de_plantao.html:24` | Formulário / #troca-trava | Não |

A Resolver lê os dois atributos também em seu coordenador, com controles distintos do indicador. `app/templates/chamados/partials/_js_resolver.html:50-69`.

### 7. Perguntas de lei

**0.** A L5 exige trava e feedback. A MENOS-E-MAIS e a ENTRADA-DE-OBRA permitem encaminhar a cura pela saída existente. `app/docs/LEIS-UI.md:56-66`; `CLAUDE.md:179-184,270-284`.

## 28/12 02:19 · sessao a107c0155a87 · - · - · origem=Ronald (tmux)

C1–C4 **PROCEDEM** e bloqueiam. C5 **PROCEDE MAS NÃO BLOQUEIA**, conforme `CLAUDE.md:167-175`: a janela do HUP pertence ao deploy e a corrida sem reserva já existia na Central, segundo x_3. Ocorrência real [nao verificado]. [nao verificado]

A cura conjunta preserva os filtros assinados, recalcula o universo vivo completo antes de restringir os candidatos e mantém a interseção dos destinatários. Vincula também o envelope ao dia, schema, usuário e porta de origem. `app/chamados/views_cobrar.py:137-196`; `app/chamados/views_resolver.py:320-358`.

O padrão existente para identidade de schema e usuário está em `app/chamados/views.py:961-962` e `app/chamados/services/painel.py:79-93`. A comparação independente com a main 3935de20b permanece [nao verificado], pois a cópia não contém metadados Git.

Enviei ao agente principal os trechos literais propostos, REDs, mutantes, estimativas e referências. Nenhum arquivo foi alterado.

## 28/12 02:19 · sessao f69213f4ffd4 · - · - · origem=Ronald (tmux)

V5 e C6 procedem e bloqueiam a entrega da trilha coletiva (CLAUDE.md:166-171; x_1, item 6). A cura usa o saldo de cada ato e registra a interrupção antes de propagar a exceção. O erro do próprio registrador deve integrar a cadeia da exceção original.

- **V5:** `app/chamados/services/validacao.py:1257-1394`, `app/chamados/views_cobrar.py:446-468`, `app/chamados/views_resolver.py:294-312`. Aproximadamente 28 linhas de produto e 13 de teste.
- **C6:** `app/chamados/views_cobrar.py:175-196`. Aproximadamente 15 linhas de produto e 10 de teste.
- **Fila barata:** preservar `marcar=1` no endereço publicado (`app/chamados/views_resolver.py:396-420`) e evitar confirmação de cobrança com zero destinatários (`app/templates/chamados/partials/_js_resolver.html:698-700`, `app/chamados/views_resolver.py:353-358`). Aproximadamente cinco linhas de produto e duas de teste.

**Subtotal estimado:** 48 linhas de produto, 25 de teste [nao verificado]. Trechos literais e mutantes enviados ao agente principal. [nao verificado]

A identificação da main `3935de20b` permanece [nao verificado], pois esta cópia não possui metadados Git acessíveis. Nenhum arquivo foi alterado.

## 28/12 02:19 · sessao 257162c48b48 · - · - · origem=Ronald (tmux)

V1–V4 procedem e bloqueiam. A cura conjunta reaproveita a assinatura atual, separa oferta e confirmação por salt, assina exclusivamente a seleção exibida, inclui `data_evento`, rejeita a âncora divergente e incorpora a irmã pelo leitor existente `par_do_intervalo`. Estimativa de 43 linhas de produto e 45 de teste, com execução [nao verificado]. [nao verificado]

A Central atual aceita POST direto de validação com referências não assinadas (`app/chamados/views_cobrar.py:458-468`). A identificação da main `3935de20b` permanece [nao verificado], pois a cópia não contém metadados Git. Os trechos, REDs, mutantes e referências foram encaminhados ao agente principal.

## 28/12 02:14 · sessao 8a92f016ce69 · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: bloqueia 5 | fila 2 | commit f3b6fb37b9b7835de2ec94bf749d00594ce23670 | proximo: segunda volta do pedido 2 | onde: app/chamados/views_resolver.py:293

### Bloqueios

**B1 — Validação sem a prévia obrigatória.**
- Com JavaScript desabilitado, abrir «Validar várias», marcar uma resposta e apertar «Prévia da validação». O formulário envia diretamente ao escritor, que pode validar a resposta sem apresentar a confirmação. `app/templates/chamados/resolver.html:89-110`; `app/chamados/views_resolver.py:293-311`.
- O envelope assina todas as respostas elegíveis antes da seleção. Alterar as referências do POST permite validar outra resposta elegível que o modal não apresentou. `app/chamados/views_resolver.py:259-283,306-308`.
- RED faltante: enviar uma referência elegível sem confirmar a prévia e exigir ausência de gravação. V4 cobre referências fora da oferta, mas não esta sequência. `app/chamados/tests/test_resolver_validacao_lote.py:127`.

**B2 — A data apresentada pode mudar sem invalidar a confirmação.**
- Abrir a prévia, re-chavear a pergunta pela porta de reuso e enviar o envelope anterior. O re-chaveamento conserva PK, resposta, instante e carimbos. A identidade assinada omite `data_evento`, embora a prévia a apresente. `app/chamados/models.py:3611-3625`; `app/chamados/services/fio.py:1467-1485`; `app/chamados/services/validacao.py:1212-1217`; `app/templates/chamados/partials/_resolver_pessoa.html:135`.
- Se o novo dia satisfizer as guardas, a confirmação antiga passa e o plantio usa a data nova. `app/chamados/services/validacao.py:1252,1358`; `app/chamados/services/materializacao.py:627,702`.
- RED faltante: estender V5 à mudança de data pela porta real, conservando texto e instante. O resultado material desse cenário permanece [nao verificado].

**B3 — A marcação pode confirmar uma resposta reapontada para outro chamado.**
- Lavrar a lista, reapontar a pergunta para outro chamado do mesmo colaborador pela costura existente, sem aviso da Resolver, e abrir a marcação antes da próxima lavra. `app/chamados/services/fio.py:1406-1412`; `app/chamados/services/lista_resolver_lavrada.py:307-319`.
- A leitura lavrada conserva a associação antiga. A marcação confere colaborador, instante e texto, mas assina a âncora corrente, sem confrontá-la com o chamado apresentado na lista. `app/chamados/services/resolver_lavrado.py:34-45,128-144`; `app/chamados/views_resolver.py:265-283`; `app/chamados/services/validacao.py:1216`.
- RED faltante: lavrar, costurar pela porta existente, GET de marcação e POST. Exigir que o cartão antigo não autorize a validação reapontada. Execução [nao verificado].

**B4 — As duas metades do intervalo não cabem na marcação da lista.**
- A lista oferece uma linha por pessoa e uma pergunta por linha. O escritor recusa a metade cuja irmã não esteja entre as selecionadas. Portanto, mesmo com duas respostas A, é impossível confirmar ambas pela lista. `app/chamados/services/resolver.py:198-203`; `app/templates/chamados/resolver.html:110`; `app/chamados/services/validacao.py:1239,1342-1350`.
- A porta individual já aceita e grava o par inteiro. A prévia deve contemplar a irmã, conforme o contrato fornecido. `app/chamados/tests/test_bug_par_projetado.py:265`.
- RED faltante: levar a fixture de V10 à marcação real da Resolver e confirmar ambas as metades. V10 atualmente chama diretamente o serviço integral. `app/chamados/tests/test_resolver_validacao_lote.py:289-301`.

**B5 — A trilha coletiva pode faltar após gravação parcial.**
- Enviar duas respostas; a primeira comita e a segunda sofre uma exceção inesperada. O laço interrompe antes de registrar `validou_lote_tela`. A primeira decisão pode permanecer gravada com sua trilha individual, mas falta o resultado coletivo do ato. `app/chamados/services/validacao.py:1320-1393,925`; `app/chamados/views_resolver.py:308-310`.
- Além disso, o registrador de auditoria tolera falha da própria escrita. `app/core/auditoria.py:8-25`; `app/core/observ.py:94-150`.
- RED faltante: POST com sucesso no primeiro item e falha técnica no segundo, verificando a correspondência entre gravações, resultado parcial e trilha. V13 cobre recusa declarada, não exceção. `app/chamados/tests/test_resolver_validacao_lote.py:176`.

### Fila

- **F1 — Dono: Resolver/JS.** O endereço publicado no histórico perde `marcar=1`. Voltar ou avançar pode reconstruir a lista sem o modo de marcação. `app/chamados/views_resolver.py:395-398`; `app/templates/chamados/partials/_js_resolver.html:175-187,246`.
- **F2 — Dono: F4/avisos.** A validação seguida de devolução pode emitir dois avisos de decisão, embora o aceite final não tenha ficado. A reconciliação consulta o estado corrente, limitando o efeito à atualização redundante. `app/chamados/services/validacao.py:180,314`; `app/chamados/signals.py:431-438`; `app/chamados/services/resolver_lavrado.py:34-66`.

### Demais conferências

- **Identidade e reenvio.** Texto, instante, disputa, âncora e colaborador são reconferidos sob trava. Uma resposta que permanece validada é recusada no reenvio. `app/chamados/services/validacao.py:1212-1217,1320-1350`.
- **Permissões.** Ambas as modalidades exigem acesso à Resolver. A lista exige a guarda antiga do lote; a integral exige a guarda do inline e sua área. Outra conta é recusada. O recorte assinado é descartado na leitura e o envelope não tem prazo de validade. `app/chamados/views_resolver.py:293-308`; `app/chamados/views_cobrar.py:407-412`.
- **Classes.** A lista reclassifica principal e irmã para A antes da escrita. A integral conserva o universo da disputa aberta eleita e a recusa de implausibilidade. `app/chamados/services/validacao.py:1220-1254,1345-1358`.
- **Par e materialização.** O executor reutiliza a eleição e a ordem de trava existentes e chama o mesmo escritor individual, inclusive sua materialização de respostas anteriormente validadas. `app/chamados/services/materializacao.py:2421-2443`; `app/chamados/services/validacao.py:681-706,904-913,1328-1358`.
- **Resultado normal.** Recusas declaradas conservam motivo e os demais itens prosseguem. Reenvio integralmente já validado gera outra linha coletiva de auditoria, com zero novas validações. A integral conserva trilhas individuais. `app/chamados/services/validacao.py:1334-1393`; `app/chamados/views_resolver.py:309`; `app/chamados/views_cobrar.py:446-454`.
- **F4.** A rota reconhece avisos dentro do ato, a lista consolida os alcances e a reconstrução persistente segue pelo cron. V3 e V14 cobrem respectivamente baixa e aviso. `app/chamados/services/lista_resolver_lavrada.py:296,324-333`; `app/chamados/services/resolver_lavrado.py:34-66`; `app/config/crons.py:431`; `app/chamados/tests/test_resolver_validacao_lote.py:112,186`.
- **Portas antigas.** Fila antiga, lote da Central e IA continuam chamando o executor sem confirmação nova. O fio usa o escritor individual. O inline compartilha os mesmos seletores extraídos. `app/chamados/views_cobrar.py:218-275,330,466`; `app/core/views_ia.py:186`; `app/chamados/services/fio.py:1011`.
- **Custo.** A abertura normal acrescenta a guarda de permissão, sem chamar o classificador. A marcação classifica até 50 respostas principais. Tempos e consultas da página cheia [nao verificado]. `app/chamados/views_resolver.py:371,396-398`.
- **Cascas e volta.** Ambas incluem o diálogo; o JS fixa as caixas efetivamente apresentadas e verifica se continuam conectadas. O contexto de volta atravessa os novos formulários e a gaveta. Comportamento real em celular, teclado e HTMX [nao verificado]. `app/templates/base.html:405`; `app/templates/base_app.html:145`; `app/templates/chamados/partials/_js_resolver.html:693-700`; `app/chamados/views_resolver.py:287-288,478-499`.
- **Acerto da gaveta: procede.** Mantém a exclusão da resposta da Batida fora da caixa integral e exige sua presença dentro dela, coerente com a disputa eleita pelo inline. `app/chamados/tests/test_resolver_gaveta.py:37-53`; `app/chamados/services/validacao.py:1220-1231`.
- **Testes.** Os acertos de permissão e do símbolo importado corrigem preparação de teste. V12 fortalece a asserção do motivo específico. `app/chamados/tests/test_resolver_validacao_lote.py:90,309-315`; `app/chamados/tests/test_fila_validar_lote.py:62`. As quedas RED e a prova r_v3 foram informadas, mas não verificadas nesta leitura [nao verificado].

**Limite da leitura:** a cópia disponibilizada não contém metadados Git acessíveis. O hash não pôde ser confirmado independentemente. Execução de testes e reprodução dos REDs faltantes [nao verificado]. [nao verificado]

## 28/12 02:13 · sessao adb62872c9cf · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: bloqueia 6 | fila 3 | commit f3b6fb37b9b7835de2ec94bf749d00594ce23670 | proximo: devolver ao construtor | onde: app/chamados/views_cobrar.py:150

### Bloqueios

**B1 — A confirmação altera o universo do verbo Cobrar.**
A Central calcula a prévia sobre todos os vivos, mas assina somente os chamados em Cobrar. A Resolver também entrega somente esses chamados. A repartição posterior redistribui ao pai os créditos cujo destino ficou fora do recorte. `app/chamados/views_cobrar.py:150-154,194`; `app/chamados/services/raiox.py:178-187`.
- Reprodução: chamado pai com pergunta pendente e outro chamado-destino com resposta aguardando validação. Sem alteração entre prévia e confirmação, o pai pode passar de Cobrar para Validar. A emissão real admite perguntas destinadas a outros chamados. `app/chamados/services/disputa_emissao.py:434-479`.
- RED: estender C3 com a configuração já demonstrada em `app/chamados/tests/test_creditos_perguntas_recorte.py:145-158`. Prévia e envio devem conservar a mesma pessoa.

**B2 — Confirmação desconsidera filtros que deixaram de valer.**
- Reprodução: prévia da Central por praça, transferência do colaborador para outra praça pela porta `colaboradores:vincular_posto`, confirmação anterior. O envelope substitui os filtros por IDs e permite a cobrança fora da praça original. `app/colaboradores/views.py:399-436`; `app/chamados/views_cobrar.py:143-152`.
- RED: variante de C1/C2 com transferência entre prévia e confirmação, esperando zero push. `app/chamados/tests/test_resolver_cobrar_massa.py:75,99`.

**B3 — Reenvio da confirmação no dia seguinte produz outra cobrança.**
- Reprodução: confirmar uma massa hoje e repetir o mesmo POST amanhã, mantendo os chamados elegíveis. O envelope permanece válido e a reserva consulta o novo dia. `app/chamados/views_cobrar.py:80-93,146,192-194`.
- RED: repetir o envelope de C9 no dia seguinte, exigindo nova prévia para um novo ato. `app/chamados/tests/test_resolver_cobrar_massa.py:319-331`; `app/docs/CORTES.md:2934`.

**B4 — Envelope atravessa contas de tenants distintos com PK coincidente.**
- Reprodução: obter prévia no tenant A e confirmar no B, autenticado com gestor de mesmo PK e chamados/pessoas de IDs coincidentes. A assinatura usa a chave global e identifica a conta somente pelo PK. `app/config/settings/base.py:7`; `app/config/settings/saas.py:34-49,67-74`; `app/chamados/views_resolver.py:326-330`; `app/chamados/views_cobrar.py:146-150,194`.
- RED: variante de isolamento de dois tenants pela porta de cobrança, exigindo recusa e zero push no B. `app/tenants/test_isolamento.py:36-67`. Ocorrência em produção [nao verificado].

**B5 — A recarga permite cobrança duplicada entre worker antigo e novo.**
- Reprodução: worker antigo consulta a ausência da nota e inicia o envio; durante sua drenagem, worker novo reserva a mesma pessoa e envia antes da nota antiga. O antigo desconhece a reserva. `app/chamados/views_cobrar.py:24-63` (BASE, x_1); `app/chamados/views_cobrar.py:80-93`; `bin/deploy.sh:302-305,330-338`.
- RED: variante de C5 com as duas versões atendendo as portas simultaneamente, exigindo um push. `app/chamados/tests/test_resolver_cobrar_massa.py:189,260-267`.

**B6 — Massa interrompida perde o sumário do ato.**
- Reprodução: primeira pessoa recebe push e nota; falha ao gravar o desfecho da segunda. A exceção interrompe os demais destinatários e impede o evento `cobrar_massa`. Os sucessos anteriores permanecem gravados, porém desaparecem da trilha humana do lote. `app/chamados/views_cobrar.py:104-117,176-196`; `app/core/atos_de_gestao.py:350-353`.
- RED: combinar C6 com C10, falhando no segundo destinatário e conferindo o sumário dos envios anteriores e o resultado incerto. `app/chamados/tests/test_resolver_cobrar_massa.py:293,350`.

### Demais conferências

- **Concorrência entre workers novos:** reserva durável antes do push, trava na ordem global e releitura de área e folha. As três corridas têm testes com conexões distintas. `app/chamados/views_cobrar.py:59-93`; `app/chamados/models.py:3237-3259`; `app/chamados/tests/test_resolver_cobrar_massa.py:189-267`.
- **Resultado incerto:** reserva persistida mantém o bloqueio diário. Nota e desfecho compartilham transação. Falha genérica do FCM conserva a reserva, conforme D-4. `app/chamados/views_cobrar.py:34-52,95-117`; `app/chamados/tests/test_resolver_cobrar_massa.py:270-306`.
- **Permissões:** as portas reconferem acesso, usuário e área. O individual conserva a exceção de chamado sem data. A Central aceita POST legado sem envelope. `app/chamados/views_resolver.py:319-333`; `app/chamados/views_cobrar.py:69-78,122-152`.
- **Trilha e leitores:** placar de aceite e marca da Central leem notas reais. A trilha de gestão seleciona regras reconhecidas e a auditoria geral também exibe os registros técnicos. `app/chamados/services/verbos.py:287-311`; `app/chamados/services/painel.py:346-359`; `app/core/atos_de_gestao.py:517-539`; `app/core/views.py:711-746`.
- **Portas antigas:** fio e benefício consomem `ok`, `hora` e `erros`, preservados. A IA utiliza cobrança própria com prazo e retorno distinto. `app/templates/chamados/partials/_js_cobranca.html:46-60`; `app/core/views_ia.py:857-876`; `app/chamados/services/cobranca.py:173-196`.
- **Lista F4:** nota confirmada gera aviso na mesma transação. A Resolver solicita atualização da lista e das pílulas. `app/chamados/views_cobrar.py:104-117`; `app/templates/chamados/partials/_js_resolver.html:713-715`; `app/chamados/services/resolver_lavrado.py:34-62`.
- **Custo:** a abertura acrescenta seleção em memória, assinatura e leitura do texto do push. A cobrança acrescenta consultas à trilha por pessoa, com índice por modelo/objeto, sem índice declarado para os campos JSON consultados. `app/chamados/views_resolver.py:351-357`; `app/comunicados/services.py:85-96`; `app/chamados/views_cobrar.py:34-52`; `app/core/models.py:377-380`. Tempo efetivo [nao verificado].

### Fila

1. **Interface — dono Chamados:** botão aparece com zero destinatários e abre confirmação vazia. Central permite prévias concorrentes e o individual antigo informa falha quando perde a resposta. `app/templates/chamados/resolver.html:76-85`; `app/templates/chamados/painel_gestao.html:65-88`; `app/templates/chamados/partials/_js_cobranca.html:58`.
2. **Marca diária — dono Chamados:** na virada da meia-noite, a reserva pertence ao dia da tentativa, mas a marca da Central pertence ao dia da nota. `app/chamados/tests/test_resolver_cobrar_massa.py:334-347`; `app/chamados/services/painel.py:353-359`.
3. **Escopo do teste vizinho — dono sessão:** o teste E5b conserva cobertura do POST legado. O smoke compartilhado recebeu exceção de transação fora dos arquivos declarados no pedido. `app/chamados/tests/test_e5b_cobrar_massa.py:52-73`; `app/core/tests/test_smoke_resolver_portas.py:184-187`.

### Limites da leitura

Os testes existentes cobrem as corridas, a reserva perdida e a confirmação comum. Os REDs dos seis bloqueios acima são extensões ainda [nao verificado]. Teclado, celular, duração real, certificação C01–C17 e identidade Git da cópia [nao verificado]. [nao verificado]

_7817 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
