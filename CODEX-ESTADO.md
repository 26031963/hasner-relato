# CODEX-ESTADO

> Ultima resposta processada: **27/12/2026 09:23** · publicado em **27/12/2026 09:25** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 27/12 09:23 · sessao 90147d4b099e · GESTAO-DE-CAMPO-PAGINA-UNICA · construtor · origem=Code

RESUMO: verde | proximo: Code executar REDs e mutantes, depois verificador | onde: app/templates/core/partials/_supervisores_script.html:494

### Decisões

- C-1 — Histórico e dia a dia reutilizam seus controles de abertura. `_supervisores_script.html:495-501`.
- C-2 — A releitura pendente aguarda o conteúdo da abertura corrente e é consumida uma vez. `_supervisores_script.html:502-508`.
- C-3 — O fechamento impede a releitura e limpa a pendência. `_supervisores_script.html:496,510`.
- C-4 — Sucesso, recusa e falha continuam pelo aviso comum. `_gaveta_posto_script.html:146-167,243`.
- C-5 — O fechamento cancela o temporizador da busca. `_gaveta_posto_script.html:263`.
- C-6 — A trava dos quadros permanece em sua porta original. `_supervisores_script.html:161-195`.

### REDs

Motivos previstos pela leitura estática, execução [não verificado].

- R1 — Na BASE, a contagem permanece antiga após a gravação. `test_smoke_supervisao_campo.py:921`.
- R2 — A lista atrasada permanece antiga quando chega. O teste exige também a preservação da busca. `test_smoke_supervisao_campo.py:910-925`. [nao verificado]
- R3 — Contraprova que deve passar na BASE e reprovar o mutante que atualiza a gaveta fechada. `test_smoke_supervisao_campo.py:915-919,954`.
- R4 — Na BASE, o temporizador executa `buscar()` sobre uma raiz ausente. `test_smoke_gaveta_do_posto.py:289-311`, `_gaveta_posto_script.html:70-74`.

### Mutantes a plantar separadamente

| Defeito | Antes | Depois | Quem pega |
|---|---|---|---|
| Histórico sem atualização | `if (form) form.requestSubmit();` | `if (form) return;` | R1 |
| Sem atualização pendente | `else if (esperar) historicoPendente = numeroAberturaDrawer;` | `else if (esperar) return;` | R2 |
| Atualizar fechada | `if (document.getElementById('drawer-geral-backdrop').style.display === 'none') return;` | `if (document.getElementById('drawer-geral-backdrop').style.display === 'none') {}` | R3 |
| Esquecer detalhe | `else if (dia) dia.dispatchEvent(new Event('change'));` | `else if (dia) return;` | Cenários `detalhe` e `linha` |
| Manter temporizador | `clearTimeout(espera);` | `espera = null;` | R4 |

Sítios dos mutantes em `_supervisores_script.html:496-502` e `_gaveta_posto_script.html:263`.

### Diff e conferência

- Tela — 20 linhas adicionadas.
- Testes — 109 adicionadas, uma removida. [nao verificado]
- Total — quatro arquivos, dentro do teto. `git diff --check` e análise sintática Python passaram.
- JavaScript, navegador, REDs executados, mutantes, suíte e produção [não verificado]. [nao verificado]

LEI-AKITA: origem=_supervisores_script.html:512-519 e _gaveta_posto_script.html:263, testemunha=_painel_campo_historico.html:2 e _painel_campo_dia.html:8, RED=test_smoke_supervisao_campo.py:883 e test_smoke_gaveta_do_posto.py:289, quem-mais-le=_drawer_generico.html:45-46, juizes novos=0, padrao=Single Source of Truth.

## 27/12 09:23 · sessao dee3f2e6c23f · PAINEL-APROVA-COM-CONFIRMACAO · leitura · origem=Code

RESUMO: achado | proximo: redesenhar a pergunta da aprovacao do intervalo na ultima volta | onde: app/ponto/services/ausencia.py:964
DECISAO: redesenhar | bloqueiam: B1, B2, B3, B4, F4 | fila: F1, F2, F3, F5, F6 | lei: CLAUDE.md:166-182,222-235,277-282

## 1. Mesma classe

| x_3 | Mesma classe de x_2 | Trechos literais |
|---|---|---|
| B1 | **Sim, B2.** | x_2: “Na propagação, cada irmã recebe `confirmado=True` independentemente da confirmação humana.” x_3: “A propagação aprova a filha com `confirmado=True`, embora inexista documento na raiz que a cubra.” |
| B2 | **Sim, B2.** | x_2: “Pode oferecer um botão que a porta recusará quando os estados divergirem.” x_3: “Estados divergentes deixam decisões inacessíveis ou oferecem botão que sempre recusa.” |
| B3 | **Não.** | x_2: “Quem somente visualiza não recebe o formulário nem o novo motivo.” x_3: “A gaveta entrega o motivo a quem somente vê.” O primeiro trecho examinava o painel. |
| B4 | **Não.** | x_2: “Os leitores examinados são compatíveis com a mudança”. x_3: “Teste existente incompatível com o template alterado.” | [nao verificado]

O gatilho por CLASSE disparou por B1 e B2, mesmo tendo mudado o arquivo do `onde:`. CLAUDE.md:222-228.

## 2. Antes e depois

**Limite da prova:** a cópia não contém `.git`. A comparação independente com a main `442d1ab8e` e a validação do HEAD são [nao verificado]. O lado anterior abaixo provém de x_1, x_2 e das linhas removidas em x_4, fornecidos no pedido.

| Bloqueio | Antes da obra | Agora | Classificação |
|---|---|---|---|
| B1 | A porta consultava o alvo e dispensava confirmação das irmãs. O painel aprovava pela raiz. A gaveta consultava somente a raiz. x_2, B2, `views.py:2823-2826`, `resolver_caso.py:177`. | As duas telas e o POST consultam o motivo composto, mas omitem filhas sem documento quando o alvo é a raiz. `app/ponto/services/ausencia.py:964-968`, `app/ponto/views.py:2100,2805-2824`, `app/chamados/services/resolver_caso.py:177`. | **Melhorou e não fechou.** |
| B2a | A porta recusava a irmã aguardando documento. O painel verificava a linha consultada e a gaveta verificava linha e raiz. x_2, B2, `painel_ausencia.html:320-345`, `resolver_caso.py:150-175`. | Ambas ainda ignoram o estado das demais irmãs ao oferecer Aprovar. A escrita recusa e desfaz tudo. `app/ponto/views.py:2803-2824`, `app/ponto/services/ausencia.py:1283-1290`. | **Já era assim**, parcialmente melhorado para divergência entre alvo e raiz. |
| B2b | O painel da filha aberta apontava para a raiz decidida, cujo POST recusava. A gaveta já encerrava a montagem pela raiz decidida. x_4, linhas antigas `painel_ausencia.html:320-323`, `resolver_caso.py:150-153`. | O painel esconde inclusive os formulários da filha. A gaveta permanece fechada à decisão. O POST direto da filha aberta é admitido. `app/templates/ponto/partials/painel_ausencia.html:320-323`, `app/chamados/services/resolver_caso.py:150-153`, `app/ponto/views.py:2791-2824`. | **Já era inacessível**, a obra trocou botão inválido por ausência de botão. |
| B3 | A gaveta calculava o motivo antes da guarda de edição. x_4, `resolver_caso.py:174-187`, lado removido. | Continua assim, agora podendo expor também motivos das filhas. O painel ganhou a guarda correta. `app/chamados/services/resolver_caso.py:177-187`, `app/ponto/views.py:2100`. | **Já era assim**, agravado na abrangência da informação. |
| B4 | O teste encontrava literalmente `{% if a.pode_aprovar %}`. x_4, `painel_ausencia.html:322`, lado removido. | A condição mudou e o contexto artificial do teste também ficou insuficiente. `app/folha/tests/test_os6_botao_do_dia_c6.py:349-365`, `app/templates/ponto/partials/painel_ausencia.html:320-322`. | **A obra piorou.** |

A troca de motivo textual e a trilha falsa de x_2 foram corrigidas. A confirmação agora depende da igualdade textual e a trilha contém o motivo confirmado. `app/ponto/views.py:2805-2807,2829-2832`.

## 3. Produtores reais

O vínculo entre raiz e filha é legado. Hoje a submissão cria um registro com range, expressamente em substituição aos registros diários vinculados. O nascimento atual não preenche `documento_referencia`. `app/ponto/views.py:2709-2721`, `app/ponto/services/ausencia.py:654-664`. O produtor histórico exato das duas filhas informadas é [nao verificado].

- **Tipos diferentes.** Sobre intervalo legado, DP abre uma linha, escolhe outro tipo e clica Salvar alterações. A edição altera exclusivamente aquela linha e preserva o vínculo. `app/templates/ponto/partials/painel_ausencia.html:145-176`, `app/ponto/views.py:3016-3027`, `app/ponto/services/ausencia.py:829-846`.
- **Raiz aguardando decisão, filha aguardando documento.** DP anexa à raiz e deixa a filha sem documento, ou edita a filha para tipo que exige documento. Anexo e rejulgamento operam por linha. `app/ponto/views.py:2164-2175`, `app/ponto/services/ausencia.py:862-879,1237-1244`.
- **Ambas aguardando decisão sem documento.** O escalonador passa cada linha cujo prazo venceu para aguardando decisão, preservando o tipo. Depois o DP pode editar somente a raiz para falta. `app/config/crons.py:783`, `app/ponto/services/ausencia.py:1432-1455,829-846`.
- **Raiz decidida, filha aberta.** DP marca os registros na lista, confirma Aprovar lote. A raiz falta sem documento passa. A filha falta com documento é bloqueada. Alternativamente, DP seleciona somente a raiz e anexa posteriormente à filha. `app/templates/ponto/ausencias.html:149-151,329-338`, `app/ponto/views.py:2387-2400,2164-2175`.
- **Documento próprio da filha.** DP abre a filha e clica Anexar. O formulário grava em `a.pk`, mesmo que a prévia leia a raiz. `app/templates/ponto/partials/painel_ausencia.html:71-94`, `app/ponto/views.py:2164-2175`.

São transições por portas de produção sobre vínculos existentes. A ocorrência de cada combinação nas duas filhas abertas informadas é [nao verificado]. O teste que simplesmente cria uma família no ORM prova comportamento, mas não seu nascimento atual. `app/ponto/tests/test_painel_aprova_com_confirmacao.py:121-150`.

## 4. Uma regra só

Proposta de substituir a resposta atual de `motivo_aprovacao_intervalo` pela seguinte pergunta:

1. Escolher o alvo aberto e reunir todas as linhas abertas do intervalo.
2. Se qualquer delas não puder aprovar, responder indisponível e o estado impeditivo.
3. Em cada linha, consultar o gate com seu próprio tipo, autor e documento, usando o documento da raiz quando faltar documento próprio.
4. Retornar alvo, linhas autorizáveis e os motivos identificados pelos registros e dias a que se aplicam.
5. Sob a trava existente, aceitar somente aprovação direta ou confirmação coincidente com a resposta atual, gravando exclusivamente aquelas linhas.

Fundamento da proposta: `app/ponto/services/ausencia.py:943-968,1155-1159,1283-1298`, `app/ponto/views.py:2803-2824`, `CLAUDE.md:11-16`.

| Estado ou documento | Resposta proposta |
|---|---|
| Todas abertas aguardando decisão | Examinar o intervalo inteiro. |
| Alguma aguardando documento | Sem Aprovar, informar a espera. Documento compartilhado não muda estado por conta própria. |
| Raiz decidida, filha aguardando decisão | Alvo é a filha aberta. Examinar as abertas restantes. |
| Linha consultada decidida | Sem decisão sobre ela. |
| Nenhuma com documento | Gate individual de cada linha. Exigir confirmação de cada aprovação sem lastro pertinente. |
| Somente raiz com documento | Documento compartilhado. Examinar o tipo de cada linha, inclusive eventual desconto. |
| Somente filha com documento | Examinar a filha com sua peça. As demais seguem o gate sem documento. |
| Ambas com documento | Documento próprio prevalece em cada linha. |

As combinações decorrem do gate existente e da máquina de estados. `app/ponto/services/ausencia.py:926-961,1102-1112`, `app/ponto/models.py:737-746`.

Preservar a aprovação legítima do intervalo com documento na raiz, hoje protegida em `app/ponto/tests/test_lost_update_ausencia.py:402-418`. A expectativa específica do POST direto à filha sem peça precisa ser explicitamente compatibilizada com a nova pergunta única.

## 5. Segunda hipótese de B2

Hoje, a filha que passa pelo gate individual pode ser aprovada pelo lote. A filha falta com documento não dispõe de aprovação humana pelas telas examinadas. `app/ponto/views.py:2387-2400`, `app/templates/ponto/partials/painel_ausencia.html:320-323`, `app/chamados/services/resolver_caso.py:150-153`.

O menor caminho é abrir a própria filha na lista de ausências e oferecer a decisão apontando para ela quando a raiz estiver decidida. A listagem já oferece acesso por PK individual. `app/ponto/views.py:2222-2228`, `app/templates/ponto/ausencias.html:145-151,225-235`.

A gaveta deve consumir a mesma resposta quando o chamado referenciar aquela filha. `app/chamados/services/resolver_caso.py:138-150`.

## 6. O que bloqueia pelo PRINCIPIO

| Item | Destino e fundamento |
|---|---|
| B1 | **Bloqueia.** Aprovação sem confirmação exigida, com efeito potencial na folha. `app/ponto/views.py:2824`, `app/folha/export.py:138-143,193-206`. |
| B2 | **Bloqueia.** Porta e telas continuam divergindo em estados produzíveis pelos atos existentes. `app/ponto/services/ausencia.py:862-879,1283-1290`, `app/ponto/views.py:2387-2400`. |
| B3 | **Bloqueia.** Entrega obrigatória do RED de permissão de x_5 incompleta na gaveta modificada. `app/chamados/services/resolver_caso.py:177-187`. |
| B4 | **Bloqueia.** Regressão demonstrada por leitura. `app/folha/tests/test_os6_botao_do_dia_c6.py:355-365`. |
| F1 | Fila. Reabrir a gaveta permite obter a confirmação atual. `app/templates/chamados/partials/_js_resolver.html:351-367`. |
| F2 | Fila. Divergência expressamente aceita em P-4 de x_1. `app/ponto/services/ausencia.py:947-948`. |
| F3 | Fila. Comunicação do lote, excluída por P-5. `app/ponto/views.py:2413-2423`. |
| F4 | **Sobe a bloqueio.** Outro dia pode adquirir o mesmo motivo por anexo ou edição, mantendo a confirmação antiga válida pela deduplicação. É a validade incompleta da confirmação de x_2 B1. `app/ponto/services/ausencia.py:829-839,964-968,1237-1244`. |
| F5 | Fila. Defeito preexistente do leitor de documentos, sem filha aberta com documento próprio na medida informada. `app/ponto/views.py:2138-2145`, `app/templates/ponto/partials/painel_ausencia.html:71-94`. |
| F6 | Saldo. A edição injetada pelo mock depois da trava não demonstra uma corrida por porta de produção. Preservar as asserções legítimas já existentes sobre tipo e avisos. `app/ponto/tests/test_lost_update_ausencia_c13.py:50-83`, `app/ponto/services/ausencia.py:128-142`. |

O fundamento comum é `CLAUDE.md:166-174`. A hipótese de corrida de F6 segue especificamente o destino do saldo previsto na linha 170.

## 7. Decisão dentro do teto

**DECIDIDO PELA LEI CLAUDE.md:229-235,277-282: redesenhar | contestavel**

- **Impacto.** x_6_medida.txt:3-17 informa 228 raízes abertas, 92 recusadas em 58 colaboradores, das quais 84 aguardando decisão e oito aguardando documento. São 2.170 raízes aprovadas desde 16/09, nenhuma que hoje pediria confirmação. Minutos por competência, valor exportado errado e estratificação por colaborador [nao verificado].
- **Continuar** repetindo a composição exclusiva de motivos mantém a divergência entre conjunto consultado, estado permitido e conjunto escrito. `app/ponto/services/ausencia.py:964-968`, `app/ponto/views.py:2805-2824`.
- **Reduzir** a obra a uma lista ao DP mantém 84 raízes sem solução no painel e deixa ativa a exceção financeira na propagação. x_6_medida.txt:3-14, `app/ponto/views.py:2824`, `CLAUDE.md:250-272`.
- **Redesenhar** apenas a pergunta existente reúne estado, alvo, abrangência e confirmação. Cabe conceitualmente no MENOS-E-MAIS, sem nova autoridade registrada. `CLAUDE.md:179-184`.

A volta 2 é a última. Mantém-se o limite de 90 linhas adicionais do contrato x_1, com maioria de teste. A viabilidade quantitativa e o diff acumulado desde a main são [nao verificado]. Se o teto for estourado, aplica-se `CLAUDE.md:280-282`. [nao verificado]

## 8. Fila para registro no BACKLOG

Linhas propostas, sem escrita:

- **RESOLVER-CONFIRMACAO-VENCIDA** | Reabrir a decisão com motivo atualizado após recusa. `app/templates/chamados/partials/_js_resolver.html:351-367`.
- **AUSENCIA-ORIENTACAO-CORRIGIR** | Alinhar a orientação da porta ao comando existente. `app/ponto/services/ausencia.py:947-948`.
- **AUSENCIA-LOTE-RESULTADO** | Distinguir motivos de bloqueio e sucesso parcial. `app/ponto/views.py:2413-2423`.
- **AUSENCIA-PREVIA-FILHA** | Mostrar e servir documento próprio antes do compartilhado. `app/ponto/views.py:2138-2145`, `app/templates/ponto/partials/painel_ausencia.html:71-89`.
- **AUSENCIA-C13-TRILHA** | Separar teste de releitura do tipo e validade temporal da confirmação. `app/ponto/tests/test_lost_update_ausencia_c13.py:44-83`.

Há antecedentes relacionados em `app/docs/BACKLOG.md:3371-3372`.

## 9. Pedido da volta 2

PAPEL: construir  
OBRA: PAINEL-APROVA-COM-CONFIRMACAO  
APETITE: lote único, volta 2 de 2, última; teto de 90 linhas de diff adicionais, maioria teste, conforme x_1.   [nao verificado]
BASE: @H@. COPIA: @W@ (HEAD = BASE, limpa)  
CASO-DE-ORIGEM: atestado sem documento aguardando decisão ou falta com anexo → DP vê a decisão realmente disponível para todo o intervalo, confirma o motivo vigente e a porta grava com trilha verdadeira. `app/ponto/views.py:2803-2832`

ARQUIVOS:

- `app/ponto/services/ausencia.py`
- `app/ponto/views.py`
- `app/templates/ponto/partials/painel_ausencia.html`
- `app/chamados/services/resolver_caso.py`
- `app/ponto/tests/test_painel_aprova_com_confirmacao.py`
- `app/chamados/tests/test_resolver_decide.py`
- `app/folha/tests/test_os6_botao_do_dia_c6.py`
- Testes já alterados na volta 1, estritamente para adaptar expectativas à resposta única. x_4. [nao verificado]

leitores:
- Painel. app/ponto/views.py:2085
- Formulários do painel. app/templates/ponto/partials/painel_ausencia.html:320
- Gaveta. app/chamados/services/resolver_caso.py:129

escritores:
- Pergunta única e gate. app/ponto/services/ausencia.py:943-968
- Aprovação sob trava. app/ponto/views.py:2803-2832
- Porta individual de estado. app/ponto/services/ausencia.py:1269-1298

decisoes:
- D1. A pergunta existente devolve alvo, conjunto aberto, possibilidade de aprovar e motivo. Telas e POST consomem essa resposta, sem recompor o conjunto. app/ponto/services/ausencia.py:964-968
- D2. Examinar cada linha escrita, com documento próprio ou compartilhado. Vincular os motivos a seus dias, registros e revisão da peça, usando dados existentes e o mesmo campo de confirmação. app/ponto/services/ausencia.py:943-968,1237-1244
- D3. Raiz decidida permite alvo filha aberta; nenhuma linha decidida volta à escrita. O formulário usa o alvo efetivo, inclusive horas e contagem. app/ponto/views.py:2808-2824
- D4. Quem somente vê não consulta nem recebe motivo de confirmação em ambas as telas. app/ponto/views.py:2100, app/chamados/services/resolver_caso.py:177-187
- D5. Corrigir o teste literal do template, conservando a cobrança dos dois formulários sob permissão. app/folha/tests/test_os6_botao_do_dia_c6.py:349-365
- D6. Manter trilha exclusivamente de confirmação efetiva e a recusa atômica. app/ponto/views.py:2803-2832

RED:

Os trechos plantados abaixo são os mutantes exigidos. O construtor deve registrar também os trechos novos efetivamente substituídos.

- **R1:** filha sem documento, raiz falta, filha atestado. Cobrar motivo nas duas telas, recusa sem confirmação e estados intactos. Plantar o filtro antigo `documento__isnull=False` seguido de `.exclude(documento='')` na seleção das filhas. app/ponto/tests/test_painel_aprova_com_confirmacao.py:121-135
- **R2:** raiz aguardando decisão, filha aguardando documento. Cobrar ausência de Aprovar nas duas telas e recusa do POST. Plantar a condição antiga `a.pode_aprovar and raiz.pode_aprovar` em lugar da resposta do intervalo. app/ponto/views.py:2100
- **R3:** aprovar raiz pelo lote e anexar à filha restante. Cobrar decisão humana da filha, raiz intacta e trilha correta. Plantar `raiz.pk` no lugar do alvo efetivo do formulário. app/templates/ponto/partials/painel_ausencia.html:323
- **R4:** falta com anexo, conta que somente vê. Cobrar ausência do motivo e nenhuma chamada ao gate. Plantar `if not ok:` no lugar da guarda que também exige `pode_decidir`. app/chamados/services/resolver_caso.py:178-180
- **R5:** renderizar o trecho real com e sem permissão e com contexto completo. Plantar a retirada de `pode_decidir and` da condição exterior. app/folha/tests/test_os6_botao_do_dia_c6.py:349-365
- **R6:** mudar o conjunto de dias ou a peça entre GET e POST mantendo a frase de gate. Cobrar recusa da confirmação antiga. Plantar `return ' '.join(dict.fromkeys(msg for _, msg in map(gate_aprovacao_ausencia, linhas) if msg))` como composição da confirmação. app/ponto/services/ausencia.py:968
- **R7:** documento compartilhado legítimo continua aprovando o intervalo, motivo alterado recusa, aprovação direta não gera trilha de confirmação. Plantar `confirmado=_irmao.pk != a.pk or confirmado` sem validação prévia integral. app/ponto/tests/test_lost_update_ausencia.py:402-418, app/ponto/views.py:2824

Censo de testes que leem ou renderizam o template alterado, para conferir e incluir na prova focalizada: [nao verificado]

- `app/folha/tests/test_os6_botao_do_dia_c6.py:349`
- `app/chamados/tests/test_e3_r3_c11_sem_banco.py:370`
- `app/ponto/tests/test_drawer_ausencia_no_molde.py:38,225`
- `app/ponto/tests/test_painel_aprova_com_confirmacao.py:60`
- `app/ponto/tests/test_a4_espelho_ausencia_aberta.py:144`
- `app/ponto/tests/test_anexar_documento.py:51`
- `app/ponto/tests/test_anexo_pelo_conteudo.py:102`
- `app/ponto/tests/test_ausencia_doc_na_tela.py:33`
- `app/ponto/tests/test_camada2_parcial.py:50`
- `app/ponto/tests/test_editar_minutos.py:50`
- `app/ponto/tests/test_hj091_ferias_derivadas.py:291,304,311`
- `app/core/tests/test_smoke_clique_ausencia_efeito.py:157`
- `app/core/tests/test_smoke_resolver_portas.py:326`
- `app/chamados/tests/test_resolver_decide.py:753-925`

perguntas de lei: 0

PROIBIDO: novo juiz registrado, mecanismo novo de confirmação, novo campo, migration, alteração da aprovação em lote, permissões, frases do gate, motor, folha, competência exportada, terceira volta ou novo teste de navegador. Import de ponto em chamados permanece dentro da função. CLAUDE.md:166-184,277-282, app/chamados/services/resolver_caso.py:130-131.

ENTREGA: r.md no formato de x_1, decisões com arquivo:linha, REDs e mutantes com trechos literais, contagem do diff, censo conferido e pendências declaradas. Opus final e suíte verde antes do pouso, pela sessão. LEI-AKITA com `juizes novos=0` e `padrao=Single Source of Truth`. CLAUDE.md:62-63,175-178. [nao verificado]

## 27/12 09:20 · sessao f894ad9d69fd · CENTRAL-DE-ACAO-LISTA-F2 · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 4 | commit e87dda4bc4bf844c51328bfc20bf11da1d117cf1 | proximo: liberar a construcao da F3 em copia | onde: app/chamados/services/lista_resolver_lavrada.py:245

## Respostas

1. **B1 curado na classe.** O alcance considera a união das fotografias gravada e viva, seleciona as pessoas pelo recorte e recompõe seus casos por chave. Funciona inclusive quando a pessoa aparece em somente uma fotografia. `app/chamados/services/lista_resolver_lavrada.py:235-250`
   - Chamado conserva a PK na troca de dono, empresa ou competência. HE conserva todas as chaves vivas, retira as obsoletas e insere as novas, inclusive na mudança de dia. `app/chamados/services/lista_resolver_lavrada.py:113-116,174-190`
   - Pessoa e chamado fecham os vínculos atuais e os testemunhados pela projeção anterior. As combinações aplicam os filtros sobre esse universo. `app/chamados/services/lista_resolver_lavrada.py:39-67,221-250`

2. **Comparação simétrica.** Chamado que entra ou sai do recorte é comparado pela mesma chave. HE que muda de chave conta uma falta e um excesso. A comparação antecede a publicação. Simulação padrão permanece em `REPEATABLE READ, READ ONLY`. `app/chamados/services/lista_resolver_lavrada.py:127-171,232-257`; `app/chamados/management/commands/reconstruir_lista_resolver.py:15-25`

3. **Junta preservada.** A lavratura chama `montar_casos` com entradas vazias, dispensando a consulta de locais visíveis por usuário. A tela continua passando a conta autenticada, com a mesma seleção de locais e guarda da HE. `app/chamados/services/lista_resolver_lavrada.py:70-75`; `app/chamados/services/resolver.py:107-175`; `app/chamados/views_resolver.py:249-252`; `app/chamados/views.py:846-858`

4. **Matriz estrutural.** O item 2 anterior permanece em fila. As provas novas existem e estão nomeadas na nota, mas a referência automática continua apontando para `IdempotenciaDaFamiliaChamado`. `app/core/contratos_estruturais.py:505-509`; `app/core/tests/test_selo_contratos_estruturais.py:119-137`; `app/chamados/tests/test_porta_chamado_e3.py:103-145`

5. **Imports corrigidos.** As duas dependências de ponto são importadas antes do uso nas respectivas funções. O comando manual alcança ambas pela porta única. `app/chamados/services/lista_resolver_lavrada.py:70-75,208-233,262-263`; `app/chamados/management/commands/reconstruir_lista_resolver.py:8,21-25`

6. **Tela.** Nenhuma alteração funcional de texto, número, permissão ou seleção identificada. Permanecem os leitores vivos e as mesmas frases. A F2 sequer consulta a projeção durante a GET. `app/chamados/services/resolver.py:167-175,207-238`; `app/chamados/services/resolver_caso.py:151-180`; `app/chamados/tests/test_lista_resolver_lavrada.py:280-295`

7. **Testes.** Há asserções que cobram transferência de HE nos dois sentidos, coexistência de retratos, troca de dono, comparação anterior ao reparo e desempate nas duas ordens de leitura. `app/chamados/tests/test_reconstruir_lista_resolver.py:404-501`; `app/chamados/tests/test_lista_resolver_lavrada.py:140-157`. Execução e queda efetiva dos mutantes [nao verificado].

8. **Proibido.** Nenhuma violação identificada no diff fornecido. Migration aditiva, escritor único, comando manual, referências de texto livre e leitores vivos preservados. `app/chamados/migrations/0063_lista_resolver.py:8,79`; `app/core/portas.py:249-250`; `app/config/crons.py:844-849`; `app/chamados/services/resolver_caso.py:151-180`

## Fila

- **F2:** vincular automaticamente as novas provas de idempotência à matriz, preservando as anteriores. `app/core/contratos_estruturais.py:505-509`
- **F2:** completar a cobertura dos recortes combinados. Retirar o alcance individual somente quando há filtros adicionais escaparia aos cenários apresentados. Falta também exercitar a mudança efetiva de dia da HE. `app/chamados/services/lista_resolver_lavrada.py:221-250`; `app/chamados/tests/test_reconstruir_lista_resolver.py:314-501`
- **F3:** robustez da trava de sessão com conexão reaproveitada. `app/chamados/services/lista_resolver_lavrada.py:26-36`
- **F4:** chave visual da HE. `app/chamados/services/resolver.py:82-84`; `app/chamados/views_resolver.py:280-286,321`

Os achados B4 e B6 de x_8 permanecem na lista de origem. Nenhum agravamento funcional identificado pela F2. `app/chamados/services/resolver.py:207-238`; `app/templates/chamados/partials/_js_resolver.html:335-575`

**[nao verificado]:** identidade Git da cópia, suíte do comboio, defeitos plantados, igualdade em sombra e produção, desempenho, reversão e portões do pouso. Esta leitura autoriza a sequência de construção prevista em x_1. A leitura final do pouso permanece pendente. [nao verificado]

## 27/12 09:19 · sessao daeb0c9b1402 · COPILOTO-CONVERSA-POR-SESSAO · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED-CERTO, mutantes e suíte | onde: app/templates/core/_copiloto.html:156

## Decisões

| Decisão | Implementação |
|---|---|
| C-11 | Conferência pela porta existente, após o RBAC. `app/core/views_ia.py:891` |
| C-12 | Conferência única pelo servidor. Falha de rede apresenta o aviso existente através de alerta. `app/templates/core/_copiloto.html:156-165` |
| C-13 | Limpeza do documento vencido, bloqueio dos controles e aviso de recarga. `app/templates/core/_copiloto.html:163-164` |
| C-14 | Conferência das três respostas e antes da execução do lote. `app/templates/core/_copiloto.html:219,265,283,288` |
| C-15 | Marca no POST do lote e recusa 409 antes da validação. `app/templates/core/_copiloto.html:286`, `app/chamados/views_cobrar.py:291` |
| C-16 | Ocultação e conferência no retorno à aba e no evento de armazenamento. `app/templates/core/_copiloto.html:166-172` |
| C-17 | Removida a limpeza incondicional do login. `app/templates/login.html:152` (BASE). |
| C-18 | Retiradas `geracao` e `marcaVista`. A validade é conferida pelo servidor. `app/templates/core/_copiloto.html:139-172` |

## Quem mais lê

- A marca continua servindo ao contexto do documento e ao saneamento do histórico. `app/core/context_processors_ia.py:33`, `app/core/views_ia.py:938`
- O escritor de validação continua compartilhado pelo chat, pelo lote e pela tela de consulta. `app/core/views_ia.py:189`, `app/chamados/views_cobrar.py:296,422`
- O guardado continua alimentando restauração e envio. `app/templates/core/_copiloto.html:173-210`

## RED esperado na BASE

| RED | Motivo esperado da falha | Teste | [nao verificado]
|---|---|---|
| R1 | Conversa antiga permanece após troca de conta. | `app/core/tests/test_copiloto_conversa_por_sessao.py:142` |
| R2 | Revogação sem alteração do armazenamento mantém o documento utilizável. | Mesmo teste, com permissão revogada na sessão original. | [nao verificado]
| R3 | As três respostas atrasadas voltam a desenhar conteúdo. | `app/core/tests/test_copiloto_conversa_por_sessao.py:155` |
| R4 | O botão antigo envia o lote. A porta aceita marca vencida. | `app/core/tests/test_copiloto_conversa_por_sessao.py:165,169` |
| R5 | Login atrasado apaga o histórico vigente. | `app/core/tests/test_copiloto_conversa_por_sessao.py:248` |
| R6 | Falta ocultação e conferência na retomada com armazenamento bloqueado. | `app/core/tests/test_copiloto_conversa_por_sessao.py:189` |
| R7 | Resposta é desenhada apesar da indisponibilidade da conferência. | `app/core/tests/test_copiloto_conversa_por_sessao.py:196` |
| R8 | O pedido com `conferir` e pergunta elimina a proposta pendente. | `app/core/tests/test_copiloto_conversa_por_sessao.py:204` |
| R9 | Contraprova de ausência de pedidos com painel vazio. A BASE já satisfaz essa condição por não possuir conferência. | `app/core/tests/test_copiloto_conversa_por_sessao.py:189` |

Os REDs estão escritos. Seus resultados de execução permanecem [nao verificado].

O teste anterior de saída passa a cobrar a preservação das chaves, conforme a retirada de `app/templates/login.html:152` da BASE. A prova está em `app/core/tests/test_copiloto_conversa_por_sessao.py:248`.

## Mutantes para o Code plantar individualmente

### M1 — Conferência pelo armazenamento

`app/templates/core/_copiloto.html:159`

Antes

```javascript
var r=await fetch('{% url "core:ia_perguntar" %}',{method:'POST',body:fd,credentials:'same-origin',headers:{'X-CSRFToken':csrf()}});
```

Depois

```javascript
var r={ok:true,redirected:false,json:()=>({marca:ler()?MARCA:''})};
```

Deve cair em R1, R2 e R6. `app/core/tests/test_copiloto_conversa_por_sessao.py:142,189`

### M2 — Pergunta sem conferência da resposta

`app/templates/core/_copiloto.html:219`

Antes

```javascript
.then(async function(d){if(await conferir())bolha('IA-HASNER',d.resposta||'Sem resposta agora.','#e8f0fe');})
```

Depois

```javascript
.then(function(d){bolha('IA-HASNER',d.resposta||'Sem resposta agora.','#e8f0fe');})
```

Deve cair em R3, subcaso `perguntar`. `app/core/tests/test_copiloto_conversa_por_sessao.py:155`

### M3 e M4 — Proposta e execução sem conferência da resposta

Plantar separadamente em `app/templates/core/_copiloto.html:265` e `app/templates/core/_copiloto.html:288`.

Antes, em cada ponto

```javascript
.then(async function(d){if(!await conferir())return;
```

Depois

```javascript
.then(function(d){
```

Devem cair, respectivamente, nos subcasos `proposta-lote` e `validar-lote` de R3. `app/core/tests/test_copiloto_conversa_por_sessao.py:155`

### M5 — Porta aceita marca vencida

`app/chamados/views_cobrar.py:291`

Antes

```python
if 'marca' in pedido and pedido['marca'] != marca_conversa(request):
```

Depois

```python
if False:
```

Deve cair em R4 da porta. `app/core/tests/test_copiloto_conversa_por_sessao.py:169`

### M6 — Botão antigo envia o lote

`app/templates/core/_copiloto.html:283`

Antes

```javascript
if(!await conferir()){bt.disabled=vencido;return;}
```

Depois

```javascript
if(false){bt.disabled=vencido;return;}
```

Deve cair em R4 do botão. `app/core/tests/test_copiloto_conversa_por_sessao.py:165`

### M7 — Login volta a apagar o guardado

`app/templates/login.html:151-152`

Antes

```html
<script>
  // PATCH_TOGGLE_SENHA - olhinho mostrar/ocultar senha
```

Depois

```html
<script>
  try{localStorage.removeItem('hxIaFio');localStorage.removeItem('hxIaAberto');}catch(e){}
  // PATCH_TOGGLE_SENHA - olhinho mostrar/ocultar senha
```

Deve cair em R5. `app/core/tests/test_copiloto_conversa_por_sessao.py:248`

### M8 — Retorno à aba sem conferência

`app/templates/core/_copiloto.html:169`

Antes

```javascript
if((e.type!=='visibilitychange'||!document.hidden)&&(await conferir()||vencido)&&!document.hidden)fio.style.visibility=txt.style.visibility='';
```

Depois

```javascript
if((e.type==='visibilitychange'||await conferir()||vencido)&&!document.hidden)fio.style.visibility=txt.style.visibility='';
```

Deve cair em R1 e R2. `app/core/tests/test_copiloto_conversa_por_sessao.py:142`

### M9 — Falha de rede invalida o documento

`app/templates/core/_copiloto.html:162`

Antes

```javascript
}catch(e){if(!vencido)window.alert('Nao consegui falar com o assistente agora ('+e.message+').');return false;}
```

Depois

```javascript
}catch(e){if(!vencido)window.alert('Nao consegui falar com o assistente agora ('+e.message+').');}
```

Deve cair em R7. `app/core/tests/test_copiloto_conversa_por_sessao.py:196`

### M10 — Conferência derruba proposta

`app/core/views_ia.py:891`

Antes

```python
if 'conferir' in request.POST:
    return JsonResponse({'marca': ia_acoes.marca_conversa(request)})
```

Depois

```python
if 'conferir' in request.POST:
    request.session.pop(PROPOSTA_NA_SESSAO, None)
    return JsonResponse({'marca': ia_acoes.marca_conversa(request)})
```

Deve cair em R8. `app/core/tests/test_copiloto_conversa_por_sessao.py:204`

### M11 — Histórico de outra marca aceito

`app/core/views_ia.py:938`

Antes

```python
'historico': _fio_do_pedido(request) if marca and constant_time_compare(marca, request.POST.get('marca', '')) else []})
```

Depois

```python
'historico': _fio_do_pedido(request) if marca else []})
```

Deve cair no teste preservado de saneamento. `app/core/tests/test_copiloto_conversa_por_sessao.py:223`

## Teto

Contagem medida pelo `git diff --numstat`.

| Arquivo | Adições | Remoções |
|---|---:|---:|
| `app/core/views_ia.py:891` | 2 | 0 |
| `app/chamados/views_cobrar.py:290` | 3 | 0 |
| `app/templates/core/_copiloto.html:139` | 34 | 21 |
| `app/templates/login.html:152` | 0 | 1 |
| `app/core/tests/test_copiloto_conversa_por_sessao.py:17` | 127 | 21 |
| `app/core/tests/test_smoke_clique_ia_perguntar.py:62` | 2 | 0 |

- Produto: **39/40**, saldo de 1 linha. Contando também a exclusão isolada do login, saldo zero.
- Testes: **129/130**, saldo de 1 linha. [nao verificado]

O smoke continua cobrando o POST original da pergunta. `app/core/tests/test_smoke_clique_ia_perguntar.py:62,156,197`

## Conferência pendente

- AST Python e `git diff --check` passaram.
- Node indisponível na cópia. Sintaxe JavaScript, REDs executados, mutantes, suíte e navegador real [nao verificado]. [nao verificado]
- Uma aba continuamente visível, sem evento nem requisição, continua sem receber notícia imediata de uma revogação remota. `app/templates/core/_copiloto.html:166-172`

**LEI-AKITA:** origem=app/core/ia_acoes.py:72, testemunha=app/core/views_ia.py:891, RED=app/core/tests/test_copiloto_conversa_por_sessao.py:142-223, quem-mais-le=app/core/context_processors_ia.py:33 e app/chamados/views_cobrar.py:291, juizes novos=0, padrao=Single Source of Truth.

## 27/12 09:18 · sessao 59d42c90c759 · SMOKE-NAVEGADOR-NAO-FECHA · construtor · origem=Code

RESUMO: achado | proximo: Code certificar REDs, mutantes e caso de origem | onde: app/core/tests/smoke_feriado_chromium.js:78

## Decisões

- D-1. Documento carregando permanece pendente mesmo sem nó. `app/core/tests/smoke_feriado_chromium.js:365`.
- D-2. Leitura vinculada ao documento e contexto principal, com descarte de resposta obsoleta. `app/core/tests/smoke_feriado_chromium.js:78,89,92`.
- D-3. Desaparecimento do nó completo gera sinal de ausência. `app/core/tests/smoke_feriado_chromium.js:274,374`.
- D-4. Janela de observação contabilizada por documento e contexto. `app/core/tests/smoke_feriado_chromium.js:84,141,149`.
- D-5. Contextos cadastrados independentemente da ordem dos avisos, com filtro do iframe. `app/core/tests/smoke_feriado_chromium.js:253,254,271`.
- D-6. Observação de 4.000 ms nos leitores de envio da folga e do assistente. `app/escala/tests/test_smoke_clique_folga_calendario.py:215` e `app/escala/tests/test_smoke_clique_wizard_preview.py:132`.
- D-7. Sonda da folga exige o envio de 1.500 ms. `app/escala/tests/test_smoke_clique_folga_calendario.py:418,420`.
- D-8. Comentário sobre a cobertura do debounce corrigido. `app/core/tests/test_smoke_chromium.py:61`.
- D-9. Busca de colaborador normal e busca sem resposta reproduzidas pelo stub existente. `app/pautas/tests/test_smoke_clique_pauta_escrever.py:59,194,202`.
- D-10. Docstring declara as formas de argv cobertas pelo selo. `app/core/tests/test_selo_smoke_processo.py:1`.
- D-11. Asserções existentes preservadas. Nos dois casos do dublê com documento novo pendente, a observação passou a 200 ms para distinguir a leitura da conclusão simulada aos 800 ms. O prazo externo permanece em 8 s. `app/core/tests/test_smoke_veredito_encerra.py:115,181,255,263`.

## D-6 — Aberturas

**Folga**, `app/escala/tests/test_smoke_clique_folga_calendario.py`.

| Linha | Observação | Motivo |
|---|---:|---|
| 286 | 4.000 ms | Último POST de criação |
| 367 | 4.000 ms | Ausência de POST após Cancelar |
| 380 | 4.000 ms | Ausência de POST após segundo modal |
| 390 | 4.000 ms | Último POST da grade repetida |
| 402 | 4.000 ms | Ausência de POST sem nome |
| 419 | 4.000 ms | Último envio tardio da sonda |
| 425 | 4.000 ms | Último POST de edição |
| 434 | 4.000 ms | Último POST do modo semana/dia |
| 315, 336, 339, 343, 350, 358 | 0 ms | Estados da grade e do modal de repetição |

**Assistente**, `app/escala/tests/test_smoke_clique_wizard_preview.py`.

| Linha | Observação | Motivo |
|---|---:|---|
| 194 | 4.000 ms | Último preview com folga |
| 201 | 4.000 ms | Último preview sem folga |
| 206 | 4.000 ms | Novo RED do preview tardio |
| 214 | 4.000 ms | Último preview da variante |
| 234 | 4.000 ms | Último preview de horários |
| 242 | 4.000 ms | Último preview com estado da pausa |

## RED-CERTO — Quedas previstas na BASE

Execuções reservadas ao Code. Os motivos abaixo são deduções estáticas.

| RED | Motivo da queda ou contraprova | Teste | [nao verificado]
|---|---|---|
| R1 | Leitura devolve `None` durante carregamento sem nó. | `app/core/tests/test_smoke_veredito_encerra.py:265` |
| R2 | Observador cala a remoção após leitura pendente; vence o prazo. | `app/core/tests/test_smoke_veredito_encerra.py:268` |
| R3 | Avaliação anterior entrega `OK` mesmo após troca de documento. | `app/core/tests/test_smoke_veredito_encerra.py:271` |
| R4 | Contexto anterior ao frame é perdido; vence o prazo. | `app/core/tests/test_smoke_veredito_encerra.py:274` |
| R5 | Contraprova do filtro existente. A BASE tende a passar; retirar o filtro provoca leitura prematura registrada pelo dublê. | `app/core/tests/test_smoke_veredito_encerra.py:146,277` |
| R6 | Captura o envio de 350 ms, perdendo o de 1.500 ms. | `app/escala/tests/test_smoke_clique_folga_calendario.py:417,420` |
| R7 | Cenário com busca retida vence o prazo. O teste que exige essa queda deve passar, inclusive na BASE, se a garantia já funciona. | `app/pautas/tests/test_smoke_clique_pauta_escrever.py:202` |
| Wizard | Observação zero captura a primeira folga, perdendo o preview que a remove. | `app/escala/tests/test_smoke_clique_wizard_preview.py:205` |

## Defeitos a plantar individualmente

**1. D-1 — Ignorar carregamento sem nó.** `app/core/tests/smoke_feriado_chromium.js:365`.

Certo:

```js
pendente: document.readyState !== 'complete' || (!!no &&
    (!no.textContent || no.hasAttribute('data-smoke-pendente') || no.textContent === 'PENDENTE'))
```

Mutante:

```js
pendente: !!no && (document.readyState !== 'complete' ||
    !no.textContent || no.hasAttribute('data-smoke-pendente') || no.textContent === 'PENDENTE')
```

Cai R1, `app/core/tests/test_smoke_veredito_encerra.py:265`.

**2. D-2 — Publicar avaliação obsoleta.** `app/core/tests/smoke_feriado_chromium.js:92`.

Certo:

```js
if (documento !== documentoLido || contextoPrincipal !== contextoLido) return reavalia();
```

Mutante, somente na guarda posterior à avaliação:

```js
if (false) return reavalia();
```

Cai R3, `app/core/tests/test_smoke_veredito_encerra.py:271`.

**3. D-3 — Calar desaparecimento.** `app/core/tests/smoke_feriado_chromium.js:374`.

Certo:

```js
if (pendente) { anterior = undefined; return; }
```

Mutante:

```js
if (veredito === null || pendente) { anterior = undefined; return; }
```

Cai R2, `app/core/tests/test_smoke_veredito_encerra.py:268`.

**4. D-4 — Dispensar segunda observação.** `app/core/tests/smoke_feriado_chromium.js:141`.

Certo:

```js
const jaObservou = documentoObservado === documentoLido && contextoObservado === contextoLido;
```

Mutante:

```js
const jaObservou = documentoObservado !== undefined;
```

Cai R3 pelo retorno de `NOVO` antes de `FINAL`, `app/core/tests/test_smoke_veredito_encerra.py:271`.

**5. D-5 — Exigir frame antes do contexto.** `app/core/tests/smoke_feriado_chromium.js:252`.

Certo:

```js
if (method === 'Runtime.executionContextCreated' && params.context.auxData?.isDefault)
  contextosPadrao.set(params.context.auxData.frameId, params.context);
```

Mutante:

```js
if (method === 'Runtime.executionContextCreated' && params.context.auxData?.isDefault &&
    params.context.auxData.frameId === documento?.id)
  contextosPadrao.set(params.context.auxData.frameId, params.context);
```

Cai R4, `app/core/tests/test_smoke_veredito_encerra.py:274`.

**6. D-5 — Aceitar iframe.** `app/core/tests/smoke_feriado_chromium.js:271`.

Certo:

```js
if (dom && params.executionContextId !== contextoPrincipal?.id) return;
```

Mutante:

```js
if (false) return;
```

Cai R5 pelo diagnóstico de leitura prematura, `app/core/tests/test_smoke_veredito_encerra.py:146,277`.

**7. Assistente — Observação zero.** `app/escala/tests/test_smoke_clique_wizard_preview.py:132`.

- Certo: `observacao_ms=4000`
- Mutante: `observacao_ms=0`

Cai `test_MORDE_ultimo_preview_apos_clique_tardio`, `app/escala/tests/test_smoke_clique_wizard_preview.py:205`.

**8. Folga — Observação de 500 ms.** `app/escala/tests/test_smoke_clique_folga_calendario.py:215`.

- Certo: `observacao_ms=4000`
- Mutante: `observacao_ms=500`

Cai R6, `app/escala/tests/test_smoke_clique_folga_calendario.py:408`.

**9. Busca retida — Resolver artificialmente o pedido.** `app/pautas/tests/test_smoke_clique_pauta_escrever.py:59`.

Certo:

```js
if (corpo === null) return new Promise(() => {});
```

Mutante:

```js
if (corpo === null) return Promise.resolve(new Response('{"itens":[]}', {status: 200}));
```

Cai R7 pela ausência da exceção de prazo esperada. `app/pautas/tests/test_smoke_clique_pauta_escrever.py:202`.

## Conferência e limites

- Diff conferido por `git diff --numstat`: **7 arquivos, 140 inserções e 45 remoções**, total conservador de 185 linhas perante o teto de 220.
- `git diff --check` sem apontamentos. Os seis arquivos Python passaram pela análise sintática AST. O driver e o dublê JavaScript passaram pelo parser V8, sem execução. O executável Node está ausente nesta cópia.
- Caso de origem continua cobrado por `app/core/tests/test_smoke_veredito_encerra.py:210`. Execução dos REDs na BASE, mutantes, recolhimento real, suíte inteira e medida_pista: [nao verificado].

LEI-AKITA: origem=app/core/tests/smoke_feriado_chromium.js:78, testemunha=app/core/tests/smoke_feriado_chromium.js:363, RED=app/core/tests/test_smoke_veredito_encerra.py:265, quem-mais-le=app/core/tests/test_smoke_chromium.py:146 e app/core/tests/test_smoke_chromium_fio_geofence.py:181, juizes novos=0, padrao=Single Source of Truth.

## 27/12 09:16 · sessao 95905d54ee50 · CENTRAL-DE-ACAO-LISTA · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 5 | commit da8de14bb75a928b5b400e7b1c6456fcc6365c47 | proximo: leitura final do opus, bateria de selos e suite do comboio | onde: app/chamados/services/raiox.py:78

Nenhuma regressão concreta identificada nas portas de produção examinadas. A cópia corresponde ao trecho de código fornecido. A confirmação independente do hash e do diff contra a base ficou [nao verificado], pois a cópia não contém `.git`.

## 1. A resposta

Para os querysets de produção encontrados, a equivalência se sustenta pela leitura.

- **Pergunta sem disputa:** o campo `disputa` é obrigatório. A disputa sem chamado é permitida e continua podendo receber crédito pelo destino. `app/chamados/models.py:3022,1991`
- **Destino nulo:** continua admitido pela perna do pai. Os dois caminhos falsos excluem a pergunta. `app/chamados/services/raiox.py:78-81`
- **Pergunta nas duas pernas:** o OU incide sobre uma única linha da tabela de perguntas. O destino pertencente ao primeiro conjunto de vivos continua vencendo o pai. `app/chamados/services/raiox.py:175-184`
- **Anotação, janela e corte:** o recorte permanece nas duas subconsultas. O BR3 exercita esses três elementos conjuntamente. `app/chamados/tests/test_creditos_perguntas_recorte.py:145-174`
- **`select_related` e queryset já avaliado:** as projeções de campos produzem novas consultas, preservando a seleção original. O BR3 contempla a avaliação prévia. `app/chamados/services/raiox.py:78-82`, `app/chamados/tests/test_creditos_perguntas_recorte.py:161-164`

**Fila 1 — projeções e querysets especiais.** Existe uma diferença potencial para `vivo.values('colaborador_id')`. O OU anterior recebia essa projeção no `IN`, enquanto a perna direta nova força `values('pk')`. Também ficam sem cobertura explícita `distinct`, combinações e agregações com agrupamento. Nenhum produtor dessa forma foi encontrado no censo abaixo. A compilação dessas variantes no Django da casa está [nao verificado]. `app/chamados/services/raiox.py:78-82`, `app/chamados/tests/test_creditos_perguntas_recorte.py:145-174`

## 2. Todos os que chamam

Encontrei três chamadores diretos de produção.

| Chamador | Queryset recebido | Referência |
|---|---|---|
| Partição por verbo | Queryset fornecido pelo consumidor | `app/chamados/services/verbos.py:30-34` |
| Fio | Chamados da pessoa, eventualmente recortados pela janela | `app/chamados/services/fio.py:586-598,755-756` |
| Medição de passivo | Todos os vivos, com conferência de vitalidade | `app/chamados/management/commands/medir_passivo_slot_celula.py:205-206` |

Pela partição, o censo de produção é o seguinte.

| Consumidor | Referência |
|---|---|
| Central | `app/chamados/services/painel.py:230` |
| Resolver | `app/chamados/services/resolver.py:39` |
| Juiz da fila do dia | `app/chamados/juizes.py:1813` |
| Balão do topo | `app/core/context_processors.py:90` |
| Ficha do colaborador | `app/colaboradores/services/ficha.py:154-155` |
| Lente do raio-X | `app/chamados/views.py:1613-1616`, `app/chamados/services/verbos.py:205` |
| Copiloto, idade e vazão | `app/api/views_mensageria.py:686`, `app/chamados/services/fila.py:55,141` |
| Mensageria, pendências, sinais e decidir | `app/api/views_mensageria.py:408,466,1168` |
| Inteligência, scores e lavra do placar | `app/chamados/services/na_fila.py:19`, `app/inteligencia/views.py:252`, `app/inteligencia/management/commands/calcular_scores.py:54`, `app/core/management/commands/lavrar_badge_navbar.py:81` |
| Arquivamento em lote | `app/chamados/views_arquivar.py:137` |
| Cobrança em lote | `app/chamados/views_cobrar.py:85` |
| Comando de arquivamento | `app/chamados/management/commands/arquivar_prescritos.py:49-50` |

Nenhum desses produtores usa corte, projeção de valores, `distinct` ou combinação antes da entrada no crédito. O caso mais elaborado é o queryset do painel, com `select_related`, `prefetch_related`, `Case`, duas janelas e ordenação. `app/chamados/services/painel.py:96-132`

O template de `_qualquer` monta a expressão `coluna = ANY(ARRAY(subconsulta))`. `F` entrega a resolução da coluna ao ORM, e `ArraySubquery` entrega a subconsulta com seus parâmetros. A compilação efetiva de nomes de coluna arbitrários permanece [nao verificado]. `app/chamados/services/raiox.py:66-69`

## 3. O plano

O dado x_6 mostra melhora nas duas alternâncias.

| Universo | Mediana anterior | Mediana nova |
|---|---:|---:|
| Todos | 1,308 / 0,737 s | 0,252 / 0,246 s |
| Pessoa com 104 casos | 0,955 / 0,557 s | 0,026 / 0,026 s |
| Pessoa com 5 casos | 1,155 / 0,584 s | 0,031 / 0,028 s |
| Pessoa com 1 caso | 0,714 / 0,672 s | 0,023 / 0,021 s |

Fonte dos números fornecidos: `x_6_medida_em_producao.txt:3-29`. As marcas, contagens e duas consultas coincidem nas quatro fotografias.

Os campos das duas pernas são chaves estrangeiras com os índices padrão do Django. Também existe índice declarado para o status dos chamados. A presença física desses índices em produção está [nao verificado]. `app/chamados/models.py:122-127,1991,3022,4310`

**Fila 2 — desempenho dos demais recortes.** A perna direta mantém a ordenação do queryset recebido, inclusive as duas expressões de janela do painel. Isso pode acrescentar ordenação, cálculo de janela e custo de formação do array em recortes maiores. Arrays maiores também podem alterar a escolha do plano. O tamanho de cruzamento e os tempos por empresa e praça estão [nao verificado]. Não há regressão medida no dado fornecido. `app/chamados/services/raiox.py:78-81`, `app/chamados/services/painel.py:108-132`

## 4. A prova do plano

O BR1 tem fundamento. A fixture cria 620 perguntas, das quais apenas 20 são candidatas para o alvo, distribuídas igualmente pelas duas pernas. O teste exige resposta correta, duas consultas e leitura entre 20 e 200 linhas. `app/chamados/tests/test_creditos_perguntas_recorte.py:53-108`

O retorno ao OU anterior derrubou especificamente o BR1, conforme o placar fornecido. A volta da união derrubou também o R1 de todos. `x_5_placar_dos_defeitos.txt:3-4`

**Fila 3 — estabilidade do selo.** `ANALYZE` melhora a representatividade das estimativas e `SET LOCAL enable_seqscan = off` favorece os caminhos indexados. Ainda existe dependência da versão, das estatísticas e da escolha do planejador. O contador mede linhas dos nós identificados pela relação, incluindo descartes e repetições. Ele é uma aproximação do trabalho e pode sofrer arredondamento nas médias por repetição. A estabilidade em outras fotografias está [nao verificado]. `app/chamados/tests/test_creditos_perguntas_recorte.py:73-116`

## 5. Os dois instantes

A sequência continua sendo:

1. Leitura dos IDs vivos.
2. Leitura das perguntas, com as duas subconsultas executadas dentro dela.
3. Atribuição do crédito pelo conjunto de IDs da primeira leitura.

`app/chamados/services/raiox.py:78-82,159-184`

O BR5 exercita tanto a troca de vivos quanto a entrada de um chamado quando a primeira leitura estava vazia. O mutante que congela os IDs derrubou os dois testes. `app/chamados/tests/test_creditos_perguntas_recorte.py:227-261`, `x_5_placar_dos_defeitos.txt:19`

**Fila 4 — vazio conhecido pelo ORM.** Um conjunto que está vazio no banco é diferente de `none()` ou `filter(pk__in=[])`. Neste último caso, há possibilidade de o `Func` tratar a subconsulta vazia como expressão SQL nula e executar uma consulta que o `IN` anterior dispensava. O teste verifica a resposta vazia, mas não o número de consultas nesse caso. Nenhum produtor de produção dessa forma foi identificado. A compilação efetiva está [nao verificado]. `app/chamados/services/raiox.py:66-82`, `app/chamados/tests/test_creditos_perguntas_recorte.py:159-160`

## 6. As regras de vida

Preservadas pela leitura.

- `q_vivas()` aplicado uma vez, externamente. `app/chamados/services/raiox.py:98`
- Exclusão da pergunta materializada de fato aplicada uma vez. `app/chamados/services/raiox.py:159`
- Mesmas cinco colunas na leitura ordinária. `app/chamados/services/raiox.py:163-164`
- Conferência por `pergunta_viva` e leitura do ato composto no modo exato. `app/chamados/services/raiox.py:52-63`
- Mesma classificação por `pergunta_respondida` e mesma precedência do destino. `app/chamados/services/raiox.py:169-184`

O join da disputa continua necessário para recuperar o chamado-pai. Por ser uma relação obrigatória e singular, sua utilização na projeção conserva a cardinalidade das perguntas persistidas. `app/chamados/models.py:3022`, `app/chamados/services/raiox.py:163-164`

## 7. Testes [nao verificado]

Os defeitos fornecidos encontram testemunhas coerentes no código.

| Defeito | Testemunha |
|---|---|
| União e OU anteriores | BR1 e R1, `app/chamados/tests/test_creditos_perguntas_recorte.py:102-116` |
| Retirar uma das pernas | BR2, `app/chamados/tests/test_creditos_perguntas_recorte.py:119-143` |
| Pai primeiro, crédito duplo, destino fora | BR2 e BR3, `app/chamados/tests/test_creditos_perguntas_recorte.py:119-174` |
| Perder corte ou substituir por status | BR3, `app/chamados/tests/test_creditos_perguntas_recorte.py:145-174` |
| Retirar vitalidade, juiz, ato composto, par de resposta ou clique morto | BR4, `app/chamados/tests/test_creditos_perguntas_recorte.py:176-225` |
| Congelar os vivos | BR5, `app/chamados/tests/test_creditos_perguntas_recorte.py:244-261` |

**Fila 5 — motivo da queda por perda da ordem.** O placar registra `ERROR`, e não uma asserção de resposta divergente. Pode ter sido uma tentativa de reordenar queryset já fatiado. Sem o trecho literal desse mutante e seu traceback, o motivo exato está [nao verificado]. `x_5_placar_dos_defeitos.txt:10`, `app/chamados/tests/test_creditos_perguntas_recorte.py:172-174`

A fixture usa `bulk_create` deliberadamente para representar acervo legado e pares inconsistentes. Isso é adequado à prova do leitor. Os atos de decisão passam por `registrar_na_fixture`, que adquire as travas e chama a porta real. `app/chamados/tests/test_creditos_perguntas_recorte.py:45-51,202-210`, `app/chamados/tests/_ato_da_fixture.py:34-42`

Os seis testes antigos de invariantes continuam presentes com suas asserções. Não há afrouxamento visível no diff fornecido. Igualdade integral com a base [nao verificado]. `app/chamados/tests/test_creditos_perguntas_invariantes.py:28-111`, `x_4_os_testes.diff:1-6`

A inteira pode revelar regressões nas integrações da partição, na concordância entre juiz e projeção, no placar lavrado ou nos tetos de consultas. São pontos a certificar, sem resultado presumido. `app/chamados/tests/test_particionar_verbos.py:37-52`, `app/chamados/tests/test_contract_leitores_vitalidade.py:364-366`, `app/core/tests/test_selo_navbar_preguicosa.py:162-200`, `app/core/tests/test_selo_performance.py:557-570`

## 8. Sobras

Os novos imports e `_qualquer` têm consumidores. `Q` permanece utilizado. `app/chamados/services/raiox.py:5-8,66-81`

A função interna `_ids` está sem chamada, mas já existia antes da mudança, conforme o contexto do diff fornecido. Nenhuma sobra nova identificada. `app/chamados/services/raiox.py:84-91`, `x_3_o_codigo.diff:32-33`

**Próximo:** leitura final do opus, bateria de selos e suite inteira na árvore do comboio. Resultados pendentes [nao verificado]. [nao verificado]

## 27/12 09:14 · sessao 1cba8b19412c · GESTAO-DE-CAMPO-PAGINA-UNICA · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 5 | proximo: registrar conferencia e abrir a ultima volta na vez | onde: CLAUDE.md:214 [nao verificado]
ITENS: 1 verde | 2 verde | 3 verde | proibido verde | pronto verde [nao verificado]

**DIVERGENCIA**

Nenhuma identificada nas regras verificadas.

**OBSERVACAO**

1. **TETO e LACO.** A terceira volta está expressamente autorizada por corte Ronald. Cabe a exceção individual, inclusive porque há precedente de última volta além do teto. O LACO não ganha autorização para uma quarta volta. CLAUDE.md:213-225,277-281; app/docs/CORTES.md:1311-1314.

2. **Aceite do item (2).** Válido nos limites escritos, com precedente praticamente idêntico na CENTRAL-DE-ACAO-GAVETA. O rol de paradas não enumera literalmente todos os bloqueios do PRINCIPIO. Permanecem bloqueantes dúvida, irreversibilidade, competência exportada, entrega obrigatória descumprida e bug provado no caminho fora da exceção expressa. A triagem deve demonstrar que o achado cabe integralmente no aceite. CLAUDE.md:24-25,166-174; app/docs/CORTES.md:2333,2429.

3. **VEZ.** O novo corte altera a prioridade de construção. Permanecem o limite de vagas, a proteção das obras em voo, a restrição por arquivo comum e a janela do registro do ESMERIL, quando aplicável. A LISTA e a página devem respeitar a junção prevista no corte anterior. bin/codex_vagas.conf:1; .claude/skills/fila-e-dossie/SKILL.md:35; .claude/skills/raias-e-pouso/SKILL.md:36-40; app/docs/CORTES.md:2294-2295,2363,2520.

4. **COMBOIO.** Aceita merges separados, com pousos em sequência sobre a árvore certificada. O B3 classifica o diff do próprio merge, portanto a separação é coerente com a regra. A concorrência mantém a leitura final por opus. .claude/skills/raias-e-pouso/SKILL.md:41-48; .claude/skills/paradas-e-avais/SKILL.md:27-28; CLAUDE.md:177-178.

5. **Proibido e Pronto.** Os dois REDs correspondem aos bloqueios B5 e B6 do laudo fornecido. Permanecem os requisitos herdados de origem, permissões, contadores, endereços antigos, desempenho e provas nas duas cascas. A F2 mantém sua própria ordem e teto, conforme o anexo x_3. x_4_laudo_da_volta_2.md:5-16; app/docs/CORTES.md:2218,2010-2011; app/docs/LEIS-UI.md:12-25; x_3_aval_da_gaveta_do_supervisor.txt:14-16.

Não identifiquei outro corte que obrigue encerrar esta obra. PILHA e ESCOPO continuam dependentes da página única, conforme os cortes encontrados. app/docs/CORTES.md:2363,2383.

**NAO VERIFICADO**

- Registro dos cortes CAMPO-VOLTA-CURTA e CAMPO-GAVETA-DO-SUPERVISOR, e da CENTRAL-DE-ACAO-LISTA-F2, na documentação da cópia. [nao verificado]
- Vagas efetivamente livres, arquivos das obras em voo e situação atual da janela do registro. [nao verificado]
- Commit 8afd8c763, reprodução dos bloqueios, cumprimento das provas anteriores e impacto em produção. [nao verificado]

## 27/12 09:12 · sessao 2d4d000dd970 · CENTRAL-DE-ACAO-LISTA · verificador · origem=Code

RESUMO: bloqueia 2 | fila 5 | commit 5f53bd00a63bec7d20730e5b2726a2a9dee5e5e2 | proximo: voltar ao Ronald pelo teto | onde: app/chamados/services/resolver.py:191

## BLOQUEIOS

**B4 — Lado e resposta ainda podem pertencer a instantes diferentes.**
- Abrir a Resolver quando uma pergunta está sem resposta. Entre a captura de `agora` e a partição, o colaborador responde. A partição lê a resposta corrente e põe o caso em Resolver, mas `com_resposta` descarta a resposta posterior ao instante inicial. A linha mostra traço e espera desde a abertura. A base lia a resposta corrente. `app/chamados/views_resolver.py:244,250,268`; `app/chamados/services/raiox.py:150,163`; `app/chamados/services/resolver.py:191,225`
- RED: ampliar `test_resposta_da_lista_sobrevive_a_recusa_e_nova_resposta_apos_particao`, intercalando uma primeira resposta **antes** da partição. Cobrar a coerência entre lado, resposta e espera. O teste existente intercala somente depois. `app/chamados/tests/test_resolver_lista_autoridades.py:62`

**B6 — A continuação pode pular uma pessoa ainda pendente.**
- Com A, B e C na lista, decidir B, fechar sua gaveta com o POST pendente, abrir e decidir A. Iniciar Voltar. Entregar os dois POSTs, a releitura de A primeiro e a de B depois. Fazer falhar a navegação. A continuação guardou B, cuja linha foi removida. Ao procurar novamente B, `avancar` recebe `null` e mostra fim de página, embora C permaneça. `app/templates/chamados/partials/_js_resolver.html:335,340,354,438,469,492,575`
- RED: ampliar `test_continuacao_da_gaveta_apos_navegacao` para essa ordem, exigindo abertura de C e mensagem da decisão de A. O adiamento introduzido nesta volta amplia a janela em que a próxima linha pode desaparecer. `app/core/tests/test_smoke_resolver_lista.py:322`

## FILA

Destino dos cinco saldos: CENTRAL-DE-ACAO-LISTA-DEPOIS. Registro efetivo [nao verificado].

- F1. Símbolo de espera encoberto pela gaveta durante paginação. `app/templates/chamados/partials/_js_resolver.html:30`; `app/templates/core/_drawer_generico.html:4,21`
- F2. A recarga recupera a frase quando a competência de abertura permanece igual. Na mudança de competência, o servidor pode deixar de produzir o elemento que o histórico manda exibir. `app/chamados/views_resolver.py:274`; `app/templates/chamados/resolver.html:64`; `app/templates/chamados/partials/_js_resolver.html:26`
- F3. Marcador de paginação com PKs grandes e dispersas. `app/chamados/views_resolver.py:90`; `app/chamados/tests/test_resolver_lista.py:465`
- F5. Custo crescente por competências e perguntas legadas sem data. `app/chamados/juizes.py:2717,2865`
- F6. C14 coletivo pode devolver dia e fonte diferentes dentro da mesma competência. A coluna consome mês e ano. `app/chamados/juizes.py:2742`; `app/chamados/services/resolver.py:228`

## RESPOSTAS

**1. B3.** No percurso A=0, B=1, C=2, Voltar para B e novamente A aposenta as buscas anteriores. Falhando A com C publicado, `history.go(2)` retorna a C. Tentar novamente usa `history.go(-2)` e conserva B e C. O mesmo cálculo serve para falha ao avançar. `app/templates/chamados/partials/_js_resolver.html:129,200,247,759`

Filtro novo depois de voltar cria a entrada seguinte pelo comportamento normal de `pushState`. A instalação histórica canonicaliza o endereço pelo recorte devolvido. Recarregar durante uma busca recupera o endereço em que o navegador está. A carga inicial usa a posição existente ou zero. Travessia entre documentos durante uma busca pendente [nao verificado]. `app/templates/chamados/partials/_js_resolver.html:20,28,185,187`

**2. B4.** A sequência específica de recusa e nova resposta depois da partição foi curada. Texto e carimbo vêm da mesma composição, com desempate por PK. O subselect de atos posteriores conserva uma linha por pergunta e o prefetch conserva a carga em lote. Permanece o bloqueio temporal acima. `app/chamados/services/resolver.py:179,191,196,212`; `app/chamados/models.py:5157`

**3. B6.** Com uma decisão, sucesso da navegação descarta a continuação, falha ou aposentadoria executa-a, gaveta fechada impede-a e outra abertura desconecta a seção antiga. Os dois caminhos usam `avancar`. Com duas decisões pendentes permanece B6. `app/templates/chamados/partials/_js_resolver.html:181,228,322,335,494`; `app/templates/core/_drawer_generico.html:13,27,88`

**4. B7.** Curado conforme D-8. Toda conta admitida conserva os locais dos casos do universo anterior. Sem caso, supervisão vê postos ativos das suas empresas, supervisor de posto vê os vinculados ativos, colaborador vê o próprio posto e perfis administrativos veem todos os ativos. As praças derivam desses postos. Superusuário conserva o acesso administrativo, inclusive aos locais inativos que ainda tenham caso. `app/chamados/services/resolver.py:105,134,244`; `app/colaboradores/mixins.py:154,200`

A exposição de locais de outras empresas **com casos** e o acesso direto à gaveta por PK já existiam na base fornecida. `app/chamados/services/painel.py:96,135`; `app/chamados/views_resolver.py:310`

**5. Regressões.** Trava, símbolo, aposentadoria, edição do formulário durante releitura automática, aviso de erro preservado e paginação pela gaveta continuam implementados. Ressalvas B6, F1 e F2. Foco efetivo [nao verificado]. `app/templates/chamados/partials/_js_resolver.html:46,79,171,226,373`; `app/templates/chamados/resolver.html:14`

**6. Escritores e leitores.**

- `resolverPosicao`, `periodoAbertura`: inicialização e instalação escrevem; `popstate`, recuperação de falha e recarga leem. `app/templates/chamados/partials/_js_resolver.html:20,28,185,203,247`
- A casca regrava o endereço preservando `history.state`. Ausências escreve e consome suas próprias marcas de retorno. `app/templates/core/_posicao_volta.html:161`; `app/templates/ponto/ausencias.html:205,215,277,321`
- `data-posicao`, `data-manter-periodo`, `href` do retry: falha escreve, clique consome. `app/templates/chamados/partials/_js_resolver.html:197,203,759`
- `continuacao`: `avancar` escreve; instalação descarta; `encerrarBusca` consome. A identidade da seção é compatível, a da próxima linha tem o defeito B6. `app/templates/chamados/partials/_js_resolver.html:181,228,335`
- Trava, geração, revisão, fotografia, recorte e POSTs pendentes: coordenador e conclusão dos atos escrevem; navegação, releitura e controles consomem. `app/templates/chamados/partials/_js_resolver.html:46,129,175,473,575,619`
- `respondida_em`, `resposta_colab`, atos e `ato_em`: resposta e reabertura escrevem pela porta da sequência; composição e partição leem por autoridades distintas, causando B4. `app/chamados/services/disputa_emissao.py:1701,1834,1875`; `app/chamados/models.py:5303`; `app/chamados/services/raiox.py:155`
- `posto`, `praca`, `entradas`: cadastro e vínculos alimentam; `locais_selecionados` normaliza; lista e gaveta consomem. `app/colaboradores/mixins.py:200`; `app/chamados/services/resolver.py:105,134,244`
- `data-url-atual`, `data-url-inicio`, `data-primeiro-*`, `data-contados`, diferenças e números: views e templates publicam; coordenador e atualização incremental consomem. `app/chamados/views_resolver.py:124,279,320`; `app/templates/chamados/partials/_resolver_pessoa.html:4`; `app/templates/core/_barra_gestao.html:67`; `app/templates/chamados/partials/_js_resolver.html:403,444`

**7. Decisões e testes.** Cobrança estática identificada: [nao verificado]
- D-1: posições inicial, seguinte e anterior. `app/core/tests/test_smoke_resolver_espera.py:192`
- D-2 e D-4: duas voltas, falha, marca de C, retry, endereço, formulário e lista. `app/core/tests/test_smoke_resolver_espera.py:117,167,181`
- D-3: aposentadoria sem GET adicional. `app/core/tests/test_smoke_resolver_espera.py:207`
- D-5: recarga no mesmo período. `app/core/tests/test_smoke_resolver_espera.py:229`
- D-6: recusa e resposta depois da partição. Cobertura insuficiente para B4. `app/chamados/tests/test_resolver_lista_autoridades.py:62`
- D-7: sucesso, falha, fechamento e aposentadoria. Cobertura insuficiente para B6. `app/core/tests/test_smoke_resolver_lista.py:322`
- D-8: local próprio, alheio e alheio com caso. `app/chamados/tests/test_resolver_lista.py:179`
- D-9: campos e números desenhados recuperados. `app/core/tests/test_smoke_resolver.py:42,56,95`; `app/core/tests/test_smoke_resolver_portas.py:39`
- D-10: existência dos casos constatada. Queda individual pela causa exigida e recorte plantado [nao verificado].

**8. Corte, item a item.**
- (1) Feito no código. `app/templates/core/painel_campo.html:6`; `app/templates/chamados/resolver.html:24,70`
- (2) Em parte, por B4. Colunas, frase comum, supervisor, folha e consultas em lote presentes. `app/templates/chamados/resolver.html:76`; `app/chamados/services/resolver_caso.py:152,384`; `app/chamados/tests/test_resolver_lista.py:381`
- (3) Em parte, ressalva F2. Período, ver todos, Limpar e soma implementados. `app/chamados/views_resolver.py:65,217,278`; `app/chamados/tests/test_resolver_lista.py:325`
- (4) Feito no código, ressalva B6. `app/chamados/services/resolver.py:105`; `app/chamados/views_resolver.py:140`; `app/core/tests/test_smoke_resolver_lista.py:153`
- (5) Feito no código. `app/templates/chamados/resolver.html:70`
- (6) Contrato registrado e resposta de Ronald registrada. `app/docs/RELATO.md:24460,24462`; `app/docs/CORTES.md:2176`
- (7) Rito em curso. Teto atingido com os bloqueios desta leitura. [nao verificado]
- Proibido: o diff fornecido conserva as portas de decisão e não inclui migrations nem arquivos de `app/ponto/` ou `app/folha/`. Inclui alteração da trava no template compartilhado da troca de plantão. Paridade integral dos números e das autoridades [nao verificado].

## NAO VERIFICADO

Suite, defeitos plantados, REDs executados, desempenho final, geometria real, foco, dados atuais de produção e identidade Git da cópia, que não contém metadados acessíveis do repositório. Nenhum arquivo foi gravado. [nao verificado]

## 27/12 09:07 · sessao 7e7b876af30e · PAINEL-APROVA-COM-CONFIRMACAO · verificador · origem=Code

RESUMO: bloqueia 4 | fila 6 | commit 54b22563e529e68d3270ff89e563f4bffffad11f | proximo: corrigir a abrangencia da confirmacao e os estados divergentes | onde: app/ponto/services/ausencia.py:964

## BLOQUEIOS

**B1 — Filha sem documento aprovada sem confirmação e sem lastro.**

- Considere raiz e filha do próprio colaborador, ambas atestado sem documento, aguardando decisão. Edite somente a raiz para falta. A edição preserva o vínculo e não altera a filha. `app/ponto/services/ausencia.py:829-846`
- Abra o painel da raiz e clique Aprovar. O motivo fica vazio porque a raiz passa pelo gate e a filha sem documento fica fora da consulta. `app/ponto/services/ausencia.py:943-968`
- A propagação aprova a filha com `confirmado=True`, embora inexista documento na raiz que a cubra. Nenhuma trilha de confirmação nasce. `app/ponto/views.py:2805-2832`
- RED necessário: ampliar `test_RED_filha_com_documento_e_confirmacao_legada` para filha sem documento e raiz sem lastro de tipo diferente. Exigir recusa, motivo da filha e linhas intactas. `app/ponto/tests/test_painel_aprova_com_confirmacao.py:121-135`

**B2 — Estados divergentes deixam decisões inacessíveis ou oferecem botão que sempre recusa.**

- Raiz aguardando decisão, filha aguardando documento. Abrir pela raiz oferece Aprovar nas duas telas. O POST tenta decidir a filha, recebe recusa e desfaz o intervalo inteiro. `app/ponto/views.py:2100,2803-2824`; `app/chamados/services/resolver_caso.py:174-187`; `app/ponto/services/ausencia.py:1283-1290`
- Outro caminho: aprovar somente a raiz pelo lote, deixando filha falta com documento aberta. O lote recusa a filha, o painel e a gaveta escondem sua aprovação porque a raiz já foi decidida. A porta individual aceitaria o POST dirigido à filha com o motivo correto. `app/ponto/views.py:2387-2400,2791-2824`; `app/templates/ponto/partials/painel_ausencia.html:320-323`; `app/chamados/services/resolver_caso.py:150-153`
- RED necessário: ampliar o teste de estados divergentes para ambos os caminhos, cobrando ausência de botão impossível e caminho humano para decidir a filha restante. `app/ponto/tests/test_painel_aprova_com_confirmacao.py:137-150`

**B3 — A gaveta entrega o motivo a quem somente vê.**

- Uma conta com acesso à Resolver, mas sem edição de ausências, abre falta com anexo. O motivo é calculado e colocado em `saida['aviso']` antes da guarda `pode_decidir`. O template exibe o aviso. `app/chamados/views_resolver.py:198-225`; `app/chamados/services/resolver_caso.py:177-187`; `app/templates/chamados/partials/_resolver_pessoa.html:109`
- RED necessário: repetir o teste de permissão existente com falta com documento e exigir ausência do motivo, além dos formulários. O cenário atual usa atestado com documento. `app/chamados/tests/test_resolver_decide.py:885-895`

**B4 — Teste existente incompatível com o template alterado.** [nao verificado]

- `test_RED_template_so_renderiza_os_dois_formularios_quando_pode_decidir` procura literalmente `{% if a.pode_aprovar %}`, que deixou de existir. O contexto também não fornece `raiz`, agora obrigatória na condição. Incompatibilidade constatada por leitura. Resultado da execução [nao verificado]. `app/folha/tests/test_os6_botao_do_dia_c6.py:349-365`; `app/templates/ponto/partials/painel_ausencia.html:320-322`

## FILA

- **F1 — Recuperação da gaveta após confirmação vencida.** O erro mostra o novo motivo, mas reabilita o formulário antigo com o valor vencido. É necessário reabrir a gaveta para confirmar novamente. Destino: recuperação após recusa. `app/templates/chamados/partials/_js_resolver.html:306-311,351-367`
- **F2 — Corrigir inexiste com esse nome no painel.** Destino: revisão da orientação da porta, conforme P-4. `app/ponto/services/ausencia.py:947-948`; `app/templates/ponto/partials/painel_ausencia.html:90-94,348-353`
- **F3 — Resultado do lote.** Bloqueados por falta de documento recebem mensagem de anexo com tipo que desconta, podendo retornar `ok=True`. Destino: comunicação do lote. `app/ponto/views.py:2415-2422`
- **F4 — Confirmação identifica frases, sem identificar dias e documentos.** Anexar comprovante a outra filha do mesmo tipo mantém o motivo deduplicado. Alterar datas ou substituir documento também pode preservar o texto. Destino: delimitação da validade da confirmação. `app/ponto/services/ausencia.py:829-839,943-968,1237-1244`
- **F5 — Documento próprio da filha continua inacessível pela prévia.** O anexo grava na filha, mas a visualização e o download consultam a raiz. Destino: leitor de documentos do intervalo. `app/ponto/views.py:2137-2145,2163-2175`; `app/templates/ponto/partials/painel_ausencia.html:71-101`
- **F6 — C13 perdeu parte da proteção original da trilha.** Destino: separar o teste do tipo relido do teste de validade da confirmação. `app/ponto/tests/test_lost_update_ausencia_c13.py:44-83`

## RESPOSTAS 1 A 9

**1. Bloqueios anteriores.**

- B1 anterior está curado para troca de motivo textual. Anexar e trocar atestado para falta invalida a confirmação antiga. Anexar atestado que torna a aprovação direta permite decidir sem trilha de confirmação. `app/ponto/views.py:2804-2807,2829-2832`
- B2 anterior está curado para filha aberta com documento próprio, mas permanece a lacuna descrita no B1 deste laudo. `app/ponto/services/ausencia.py:964-968`
- B3 anterior está curado quanto à descrição falsa do anexo. A trilha registra o motivo efetivamente comparado. `app/ponto/views.py:2829-2832`
- Dois cliques sobre o mesmo alvo são protegidos pela releitura sob trava e pelo estado aberto. Filha decidida antes do segundo clique fica fora da propagação. `app/ponto/services/ausencia.py:128-142,1155-1159`; `app/ponto/views.py:2791,2809-2812`

**2. Motivo do intervalo.**

- Consulta raiz aberta, alvo direto sem documento e filhas abertas com documento próprio. A gravação percorre todas as abertas, inclusive aquelas ausentes da consulta. `app/ponto/services/ausencia.py:964-968`; `app/ponto/views.py:2809-2824`
- Filha decidida fica fora de ambas. Filha aguardando documento pertence a `ABERTAS`, mas não pode chegar a aprovada. `app/ponto/services/ausencia.py:1102-1106,1283-1290`
- A ordem é determinística para o mesmo alvo e conjunto: raiz primeiro, filhas por PK, deduplicação preservando ordem. Datas não entram na frase. Os rótulos fixos e códigos usuais não contêm quebra de linha. Acentos passam pelos valores escapados do formulário. `app/ponto/services/ausencia.py:947-968`; `app/ponto/models.py:666-684`; `app/templates/ponto/partials/painel_ausencia.html:326-327`

**3. Chamadores.**

- Lista e calendário da ficha encaminham ao painel. O fio do chamado também encaminha ao registro. `app/templates/ponto/ausencias.html:149,235`; `app/templates/colaboradores/partials/_calendario_grade.html:110`; `app/templates/chamados/detalhe_local.html:201-219`
- Painel e gaveta enviam o texto. A gaveta transporta os campos por `FormData`. `app/templates/ponto/partials/painel_ausencia.html:327`; `app/chamados/services/resolver_caso.py:185-187`; `app/templates/chamados/partials/_js_resolver.html:306-311`
- A API do aplicativo cria ausências e anexa documentos pela porta existente. `app/api/views.py:1810-1817,3061-3067,3090-3095`

**4. Trilha.** Confirmação efetiva gera `Confirmado pelo DP: {motivo}`; aprovação direta gera somente a trilha normal da transição. A descrição é `TextField`, portanto comporta o motivo composto. O relatório de auditoria exibe e busca a descrição; o painel de gestão lê a transição de estado. `app/ponto/views.py:2829-2832`; `app/ponto/services/ausencia.py:1211-1214`; `app/core/models.py:299`; `app/core/views.py:720`; `app/core/atos_de_gestao.py:329`

**5. Permissões.** Painel protegido quanto à consulta, motivo e botão. Gaveta protegida quanto ao botão, mas vaza o motivo conforme B3. O POST exige edição. `app/ponto/views.py:2080-2081,2100,2788-2789`; `app/chamados/services/resolver_caso.py:177-187`

**6. Escritores e leitores.**

- `tipo`, `data`, `documento`, `registrado_por`, `colaborador`: nascimento em `app/ponto/services/ausencia.py:654-664`; edição em `:829-839`; anexo em `:1237-1244`; leitura pelo gate em `:935-960`; relação usuário-colaborador em `app/colaboradores/models.py:351`.
- `efeito`, `exige_documento`: cadastro em `app/ponto/views_tipos_ausencia.py:61-68`; gravação em `app/ponto/services/ausencia.py:2048-2060`; leitores em `app/ponto/catalogo/ausencias.py:298-300,463` e `app/ponto/services/ausencia.py:938,955`.
- `documento_referencia` e `dias_relacionados`: definição em `app/ponto/models.py:806-810`; leitores em `app/ponto/services/ausencia.py:965-967` e `app/ponto/views.py:2808-2812`. Divergência de abrangência demonstrada no B1.
- `status`, `prazo_documento`, `aprovado_por`, `aprovada_em`: escritores em `app/ponto/services/ausencia.py:1189-1204,1322-1336`; leitores em `app/ponto/models.py:716-746` e `app/ponto/services/ausencia.py:1283-1290`.
- `confirmar_desconto`: escritores dos formulários em `app/templates/ponto/partials/painel_ausencia.html:327` e `app/chamados/services/resolver_caso.py:187`; leitor em `app/ponto/views.py:2805`; booleano entregue à porta em `:2824`; consumidor em `app/ponto/services/ausencia.py:1292`.

**7. Dinheiro.** A aprovação mantém tipo, datas e validação do período existentes. O lote continua individual e sem confirmação. O risco financeiro decorre das decisões indevidas ou inacessíveis em B1/B2. `app/ponto/views.py:2387-2400,2813-2824`; `app/ponto/services/ausencia.py:1248-1257`; `app/folha/export.py:87-92,179-206`

**8. Testes.** Por leitura, os REDs cobram motivo antigo recusado, estado intacto, ausência de trilha, motivo da filha própria, rejeição de `1`, rótulo e consulta condicionada. Faltam os cenários B1–B3 e múltiplos motivos distintos no mesmo intervalo. `app/ponto/tests/test_painel_aprova_com_confirmacao.py:75-150`; `app/chamados/tests/test_resolver_decide.py:806-836`

C13 ganhou documento e passou a exigir na trilha o motivo calculado antes da edição simulada, mesmo quando o tipo relido mudou. A expectativa anterior de descrição coerente com o tipo relido desapareceu. O mock injeta a edição dentro da própria transação, sem demonstrar concorrência real. `app/ponto/tests/test_lost_update_ausencia_c13.py:44-83`

**9. Regra repetida e regressão.** A composição do motivo é compartilhada pelas duas telas e pelo POST. Permanece a autorização indiscriminada das irmãs na propagação, incompatível com o conjunto efetivamente consultado. Há também a regressão do teste B4. `app/ponto/services/ausencia.py:964-968`; `app/ponto/views.py:2100,2805,2824`; `app/chamados/services/resolver_caso.py:177`; `app/folha/tests/test_os6_botao_do_dia_c6.py:355-365`

## NAO VERIFICADO

- A sonda informa 84 raízes recusadas aguardando decisão, oito aguardando documento, 2.170 raízes aprovadas desde 16/09 e nenhuma confirmação registrada. `x_6_medida.txt:3-17` A incidência dos bloqueios em filhas e o efeito monetário realizado são [nao verificado].
- Caminho humano para retirar documento sem substituir ou excluir o registro, escritor histórico de `documento_referencia`, aplicativo externo e comportamento efetivo do navegador [nao verificado].
- Resultados dos 12 defeitos plantados, suíte integral e comparação independente do commit [nao verificado]. Nenhum teste executado nesta leitura. [nao verificado]

## 27/12 09:06 · sessao e78366a554b2 · CENTRAL-DE-ACAO-LISTA-F2 · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED-CERTO, mutantes e suíte | onde: app/chamados/services/lista_resolver_lavrada.py:245

## Decisões

- **D-1:** União das pessoas presentes no recorte gravado ou vivo, abrangendo todos os seus casos. `app/chamados/services/lista_resolver_lavrada.py:246-250`.
- **D-2:** A chave estável acompanha o chamado na troca de dono, preservando os demais casos da outra pessoa. `app/chamados/services/lista_resolver_lavrada.py:114-117,248-250`.
- **D-3:** Comparação e persistência recebem os mesmos conjuntos. `app/chamados/services/lista_resolver_lavrada.py:251-257`.
- **D-4:** Recortes informam a quantidade de pessoas refeitas. Simulação permanece somente leitura. `app/chamados/services/lista_resolver_lavrada.py:233-253`.
- **D-5:** Oito testes novos cobrem os dois sentidos por empresa e competência, coexistência de chaves, entrada de chamado e troca de dono. `app/chamados/tests/test_reconstruir_lista_resolver.py:336,439-501`.

## RED-CERTO

Na BASE, a asserção da linha 432 recebe zero ocorrências de HE ao refazer a origem e duas ao refazer o destino. A expectativa é uma ocorrência de 40 minutos na empresa atual. Resultado deduzido do código, execução [nao verificado].

Na tabela, `L` corresponde a `app/chamados/services/lista_resolver_lavrada.py` e `T` a `app/chamados/tests/test_reconstruir_lista_resolver.py`.

| Defeito plantado | Trecho literal antes | Trecho literal depois | Asserção que deve cair |
|---|---|---|---|
| Recorte só pela linha gravada | `for linha in fotografia if all` | `for linha in existentes if all` | Destino da HE. `L:247`, `T:432,442,448` |
| Recorte só pelo caso vivo | `for linha in fotografia if all` | `for linha in [l for lote in lotes for l in lote] if all` | Origem da HE. `L:247`, `T:432,439,445` |
| Linha antiga fora do recorte permanece | `existentes = [linha for linha in existentes if chave_caso(linha) in chaves]` | `existentes = [linha for linha in existentes if chave_caso(linha) in chaves and all(getattr(linha, c) == v for c, v in filtros.items())]` | HE duplicada ao refazer o destino. `L:250`, `T:432` |
| Comparação antes da incorporação | `resultado = _comparar(lotes, existentes, controle, agora)` | `resultado = _comparar(lotes, [linha for linha in existentes if all(getattr(linha, c) == v for c, v in filtros.items())], controle, agora)` | Chamado transferido contado como faltante. `L:251`, `T:354` |
| Dono anterior esquecido | `existentes = [linha for linha in existentes if chave_caso(linha) in chaves]` | `existentes = [linha for linha in existentes if chave_caso(linha) in chaves and linha.colaborador_id in pessoas]` | Troca de dono contada como faltante. `L:250`, `T:496` |
| Dono novo esquecido | `lotes = [[linha for linha in lote if chave_caso(linha) in chaves] for lote in lotes]` | `lotes = [[linha for linha in lote if chave_caso(linha) in chaves and linha.colaborador_id in pessoas] for lote in lotes]` | Segundo sentido da troca de dono. `L:249`, `T:496` |
| Casos vivos fora do recorte excluídos | `lotes = [[linha for linha in lote if chave_caso(linha) in chaves] for lote in lotes]` | `lotes = [[linha for linha in lote if chave_caso(linha) in chaves and all(getattr(linha, c) == v for c, v in filtros.items())] for lote in lotes]` | Coexistência das duas chaves. `L:249`, `T:461,480` |

Mordida dos mutantes [nao verificado].

## Custo e entrega

- **Consultas adicionais de leitura:** zero por análise estática. O SELECT da projeção passa a carregar a frota inteira e desaparece a consulta complementar de chamados. O volume lido aumenta e as escritas em lote abrangem as pessoas selecionadas. `L:236-257`.
- **Produção:** +10/-10 linhas, total 20.
- **Testes:** +121/-3 linhas, total 124. [nao verificado]
- **Total:** dois arquivos, +131/-13 linhas, conforme `git diff --numstat`.
- Sintaxe AST dos dois arquivos e `git diff --check` conferidos.
- Os testes de HE controlam a entrada pelo espelho e executam o comando real de lavratura, a transferência pela tela e o reconstruir. `T:392-430`. [nao verificado]

RED na BASE, mutantes, suíte, desempenho medido, igualdade em sombra e produção [nao verificado]. Certificação pendente do Code e do opus verificador. [nao verificado]

LEI-AKITA: origem=app/chamados/services/lista_resolver_lavrada.py:245, testemunha=app/chamados/services/resolver.py:62-82, RED=app/chamados/tests/test_reconstruir_lista_resolver.py:439-501, quem-mais-le=app/chamados/management/commands/reconstruir_lista_resolver.py:25, juizes novos=0, padrao=Single Source of Truth.

## 27/12 09:05 · sessao 2a3425eceea6 · SMOKE-NAVEGADOR-NAO-FECHA · leitura · origem=Code

RESUMO: achado | proximo: volta 2 com escopo reduzido | onde: app/core/tests/smoke_feriado_chromium.js:75
DECISAO: reduzir | bloqueiam: B3, B4 na garantia literal, B5 | fila: B2, B4 ampliacao, B7, B6, B8, F1-F5 | lei: CLAUDE.md:166-174,222-235,277-281

## 1. MESMA CLASSE

| Bloqueio | Mesma classe? | Trecho literal de x_2 | Trecho literal de x_3 |
|---|---|---|---|
| B2 | SIM | “Qualquer argv de Chromium entregue ao helper antigo continua permitido.” | “Ainda escapam construções equivalentes” |
| B3 | SIM | “O primeiro sinal autoriza devolver documento ainda incompleto” | “A leitura final ainda pode perder o documento ou seu sinal” |
| B4 | SIM | “Pedido necessário sem resposta ou com erro pode ficar verde” | “Pedido necessário continua podendo ficar verde” | [nao verificado]
| B5 | SIM | “A observação abreviada enfraquece provas de ausência de ação” | “A observação foi recuperada parcialmente” |
| B7 | SIM | “Os erros esperados têm quantidade exata e identidade parcial” | “Identidade dos erros continua parcial” |

Fonte: anexos x_2 e x_3, respectivos blocos B2, B3, B4, B5 e B7. Correspondência confirmada no código em `app/core/tests/test_selo_smoke_processo.py:479`, `smoke_feriado_chromium.js:75,129,309` e `test_smoke_chromium.py:186`.

O gatilho de classe disparou cinco vezes. A redução de oito para cinco bloqueios não o desarma. `CLAUDE.md:222-227`.

## 2. ANTES E DEPOIS

**A obra piorou**

- **B3.** Base 442d1ab8e: aguardava a saída do navegador e extraía o nó do DOM despejado. HEAD: aceita o sinal inicial e avalia posteriormente o documento, podendo concluir durante carregamento sem nó, consumir o sinal ou aceitar uma avaliação obsoleta. A volta 1 corrigiu parte dos documentos pendentes, mas introduziu `observou`, que elimina a observação seguinte. Base `app/core/tests/test_smoke_chromium.py:115-125`; HEAD `app/core/tests/smoke_feriado_chromium.js:75-88,129-133,327-345`.
- **B5.** Base: Folga atualizava o resultado a cada submit durante o orçamento virtual de 4.000 ms; Wizard atualizava a lista a cada POST e selecionava o último. HEAD: Folga observa 0 ou 500 ms; Wizard observa zero. Base `app/escala/tests/test_smoke_clique_folga_calendario.py:60-65,199` e `test_smoke_clique_wizard_preview.py:58-64,116,164-170`; HEAD `app/escala/tests/test_smoke_clique_folga_calendario.py:62-66,215` e `test_smoke_clique_wizard_preview.py:58-71,132,178-184`. Equivalência temporal entre milissegundos virtuais e reais [nao verificado].

**Já era assim**

- **B4.** A busca transformava HTTP malsucedido em lista vazia e Cancelar aceitava ausência do botão após falha da carga. Os stubs devolviam 404 para GET desconhecido e os leitores negativos aceitavam ausência de POST ou botão. Isso permanece nas duas árvores. Base/HEAD `app/templates/core/_copiloto.html:360-364,513-525`; base `app/pautas/tests/test_smoke_clique_pauta_escrever.py:50-94,178-182` e `test_smoke_clique_pauta_cancelar.py:48-77,154-161`; HEAD respectivos arquivos `:50-108,185-189` e `:47-86,160-167`.
- A ausência de fiscalização universal de pedidos também existia no dump antigo. A resposta artificial de `/hora/` é nova, mas o produtor encontrado usa GET. Base `app/core/tests/test_smoke_chromium.py:93-125`; HEAD `app/core/tests/test_smoke_chromium.py:111-125`, `app/static/pwa.js:86`.

**A obra melhorou e não fechou**

- **B2.** Base: o selo exigia o helper de processos e admitia Chromium direto por ele. HEAD: acusa helper, argumentos em variável, aliases e executável literal conhecido. Base `app/core/tests/test_selo_smoke_processo.py:1310-1317,2454-2457`; HEAD `:472-492,1359-1367,2553-2577`.
- **B7.** Base: coletava somente linhas `:ERROR:CONSOLE`, Supervisores cobrava lista vazia e Resolver suprimia explicitamente `htmx:sendError`. HEAD: coleta eventos CDP, exige quantidade, ordem e todos os trechos declarados. Existe uma abertura para substituição de erros nos cenários com exceções esperadas. Base `app/core/tests/test_smoke_chromium.py:123-125`, `test_smoke_supervisao_campo.py:349-353`, `test_smoke_resolver_portas.py:1067-1071`; HEAD `app/core/tests/smoke_feriado_chromium.js:194-205`, `test_smoke_chromium.py:186-196`. Regressão efetiva causada por substituição de erro [nao verificado].

## 3. PRODUTOR REAL

- **B2:** nenhum lançamento atual pelas três construções apontadas foi encontrado. Os lançamentos Node examinados usam o driver existente, inclusive `app/core/tests/test_smoke_clique_rescisao.py:132-135` e `test_smoke_clique_ausencia_efeito.py:193-198`. A fuga do selo é dedução. Tela efetivamente prejudicada [nao verificado].
- **B3:** produtor pertinente é `test_o_clique_NAO_troca_a_URL`, tela do fio de geofence. A sonda mede o clique, publica e o leitor exige documento presente, submit impedido e URL igual. Uma navegação posterior pode tornar a fotografia obsoleta. `app/core/tests/test_smoke_chromium_fio_geofence.py:75-90,156-171`. O verde indevido nesse teste [nao verificado]. A ausência de nó também é resultado legítimo do MORDE, `:181-198`.
- **B4:** `test_MORDE_busca_sem_achado_nao_posta_e_nenhuma_pauta_nasce`, compositor de pautas: busca → HTTP malsucedido → datalist vazio → Enviar → nenhum POST. `app/templates/core/_copiloto.html:513-525`; `app/pautas/tests/test_smoke_clique_pauta_escrever.py:87-108,185-189`. `test_MORDE_pauta_ja_feita_nao_oferece_o_botao_e_nada_cancela`: aba → carga falha → nenhum Cancelar → aceita `SEM-BOTAO`. `app/templates/core/_copiloto.html:360-364`; `app/pautas/tests/test_smoke_clique_pauta_cancelar.py:77-86,160-167`. São deduções sobre testes reais e brechas anteriores à obra. Execução dos mutantes [nao verificado].
- **B5:** `test_MORDE_grade_vazia_e_Cancelar_volta_sem_postar`, tela de calendário de folgas: Salvar → modal → Cancelar → sonda termina → POST indevido atrasado escapa → leitor aceita `SEM-POST`. `app/templates/escala/folga_calendario_editar.html:145-161`; `app/escala/tests/test_smoke_clique_folga_calendario.py:62-100,215,365-373`.
- **B5 também:** `test_o_clique_na_folga_de_quarta_posta_o_preview_com_a_folga`, Wizard: clique → preview correto → preview posterior errado → leitor recebe somente o primeiro. `app/templates/escala/wizard_tipo_escala.html:469-487`; `app/escala/tests/test_smoke_clique_wizard_preview.py:58-71,132,178-198`. O teste da própria sonda Folga exige ignorar o envio de 1.500 ms em `:408-421`. Os verdes indevidos dos testes de tela são deduções, execução [nao verificado].
- **B7:** Supervisores, Gaveta e Resolver são consumidores reais, com falhas deliberadamente provocadas e asserções sobre seus efeitos. `app/core/tests/test_smoke_supervisao_campo.py:460-485,519-542`; `app/core/tests/test_smoke_resolver_portas.py:1158-1218`. Substituição concreta de um erro esperado que encubra uma tela quebrada [nao verificado].

## 4. O QUE O CONTRATO PROMETE

| Bloqueio | Frase de x_1 | Natureza |
|---|---|---|
| B2 | “as portas que montam o proprio comando passam a chamar a mesma” | Migração literal. Reconhecer toda construção Python futura é ampliação do verificador. |
| B3 | “espera o veredito da pagina, e nao a saida do processo”; “pagina que nao conclui” | Garantia literal de conclusão; identidade do documento é condição técnica dela. |
| B4 | “pedido necessario sem resposta” | Literal. Rejeição universal de HTTP 4xx/5xx é ampliação. |
| B5 | “CONTINUA VERMELHO” | Preservar a capacidade dos testes de detectar a tela quebrada decorre da promessa. A duração de observação é escolha técnica. | [nao verificado]
| B7 | “veredito de erro” | Literal para o veredito. Identidade exata de cada mensagem de console é ampliação. |

Fonte: `x_1_contrato.md:6-8`, anexo fornecido.

## 5. JULGAMENTO PELO PRINCIPIO

- **B3 bloqueia:** regressão da porta comum, entrega incompleta do veredito. `CLAUDE.md:166-168`.
- **B5 bloqueia:** redução da cobertura de escritores cujo resultado ainda mudava. O próprio novo teste declara uma ação tardia fora da medição. `app/escala/tests/test_smoke_clique_folga_calendario.py:408-421`; `CLAUDE.md:167-168`.
- **B4 bloqueia somente na garantia literal, até sua comprovação:** R7 retém `Page.navigate`, não um pedido da aplicação. Os pedidos explicitamente retidos pelo servidor de teste continuam cobrados. Base e HEAD `app/core/tests/navegador_com_portas.py:168-178`; HEAD `app/core/tests/test_smoke_veredito_encerra.py:137-140,219-221`. Basta certificar a garantia num pedido necessário de cenário existente. A fiscalização universal de rede e os falsos verdes HTTP preexistentes seguem o saldo.
- **B2 e B7 seguem o saldo:** ampliação de defesas, sem produtor concreto demonstrando regressão nas telas por essas brechas. `CLAUDE.md:169-174,179-183`.
- **Limite honesto do selo:** censo AST das fontes Python elegíveis, com resolução estática das formas explicitamente cobertas e contraprovas dos drivers legítimos. JavaScript já está declarado fora em `app/core/tests/test_selo_smoke_processo.py:1-2,1476-1481`. Registrar também as limitações de resolução de argv na mesma docstring, em `:1-2`, e junto de `_chromium_proprio`, `:479-492`.

## 6. DECISÃO DENTRO DO TETO

**DECIDIDO PELA LEI, CLAUDE.md:222-235,277-281: reduzir | contestavel.**

ENTRADA-DE-OBRA (2): 536 quedas, 16 logs, 17 h 52 min de espera atribuída ao problema. `app/docs/BACKLOG.md:3065`. Trata-se de custo da ferramenta. Impacto em colaboradores, dias e competências [nao verificado].

ENTRADA-DE-OBRA (3): cabe na porta de veredito, nas sondas existentes e no selo atual. `app/core/tests/test_smoke_chromium.py:133-183`; `CLAUDE.md:270-272`.

- Continuar com os cinco bloqueios integrais exigiria ampliar resolução AST, classificação de rede e identidade dos erros. Escopo superior ao necessário para o caso de origem. `CLAUDE.md:179-183`.
- Redesenhar descartaria uma cura já acompanhada de cinco grupos verdes e 14 mutantes derrubados no dado fornecido. `x_5_provas.txt:2-20`.
- Reduzir preserva a cura, fecha regressões e a garantia literal, e dá destino ao saldo. `CLAUDE.md:167-174,231-235`.

O caso de origem tem prova por dublê em `app/core/tests/test_smoke_veredito_encerra.py:189-191`. A medida_pista comparativa e o ganho líquido permanecem [nao verificado]. A inteira ainda pertence ao comboio, `x_5_provas.txt:21-22`.

## 7. PEDIDO DA VOLTA 2

PAPEL: construir

OBRA: SMOKE-NAVEGADOR-NAO-FECHA

APETITE: 1 fatia, volta 2/2, teto proposto de 220 linhas adicionadas ou alteradas, incluindo REDs. `CLAUDE.md:277-281`

BASE: @H@

COPIA: @W@ (HEAD = BASE, limpa)

CASO-DE-ORIGEM: página escreve PASSO fim e navegador continua vivo -> veredito correto do documento final, processo recolhido, demais defeitos continuam vermelhos. `x_1_contrato.md:5-8`

ARQUIVOS: driver, teste de encerramento, porta comum, sondas migradas cuja janela foi reduzida, selo existente apenas para declarar seus limites e BACKLOG para o saldo. [nao verificado]

leitores:
- Porta Python e leitores do documento final, `app/core/tests/test_smoke_chromium.py:146-183`.
- Geofence, documento ausente legítimo, `app/core/tests/test_smoke_chromium_fio_geofence.py:181-198`.
- Folga e Wizard, resultado final e último POST, `app/escala/tests/test_smoke_clique_folga_calendario.py:215-219`, `app/escala/tests/test_smoke_clique_wizard_preview.py:178-198`.
- Pedidos necessários declarados, `app/core/tests/navegador_com_portas.py:168-178`.

escritores:
- Estado, binding e leitura CDP do documento principal, `app/core/tests/smoke_feriado_chromium.js:75-88,216-242,327-345`.
- Vereditos dos cliques e republicação dos envios capturados, `app/core/tests/test_smoke_clique_excluir_feriado.py:46-54`, `app/escala/tests/test_smoke_clique_folga_calendario.py:62-66`, `app/escala/tests/test_smoke_clique_wizard_preview.py:58-71`.
- Dublê CDP existente, `app/core/tests/test_smoke_veredito_encerra.py:48-140`.

decisoes:
- Usar documento, contexto principal e observador existentes; aceitar ausência somente após conclusão e preservar R9, R10 e o MORDE da geofence. `app/core/tests/smoke_feriado_chromium.js:216-242,327-345`.
- Validar a identidade do documento avaliado antes de publicar e assegurar a observação do documento que concluiu. `app/core/tests/smoke_feriado_chromium.js:75-88,129-133`.
- Conservar a capacidade anterior dos escritores vivos de medir ausência ou último envio, usando a observação existente e os orçamentos de cada teste na base. Corrigir a afirmação sobre 250 ms. `app/core/tests/test_smoke_chromium.py:61-62,146-147`.
- Certificar um pedido necessário da aplicação sem resposta usando o cenário e stub existentes. `app/pautas/tests/test_smoke_clique_pauta_escrever.py:87-108`.
- Declarar o limite do selo; seguir o saldo pelo dono. `app/core/tests/test_selo_smoke_processo.py:1-2,479-492`.

RED:
- Documento carregando sem nó, depois com FINAL: plantar `pendente: !!no &&` na condição corrigida. Deve devolver FINAL, nunca None. `app/core/tests/smoke_feriado_chromium.js:329`.
- Nó pendente que desaparece definitivamente: plantar `if (veredito === null || pendente) { anterior = undefined; return; }`. Após sinal anterior legítimo, deve devolver None. `app/core/tests/smoke_feriado_chromium.js:339`.
- Documento substituído durante avaliação: no dublê, intercalar nova navegação antes de `envia({id, result});`. Plantar publicação incondicional `publica({pronto: true, veredito: result.value.veredito});`. Deve devolver FINAL do documento corrente. `app/core/tests/test_smoke_veredito_encerra.py:132-139`; `smoke_feriado_chromium.js:88`.
- Ordem invertida de contexto e frame: trocar a ordem de `evento('Page.frameNavigated', {frame});` e `evento('Runtime.executionContextCreated', ...)` no dublê. Deve receber o binding principal e devolver OK. `app/core/tests/test_smoke_veredito_encerra.py:68-70`.
- Iframe publica primeiro: antecipar `filho.contexto.smokeRegistra(...)` à publicação principal e retirar o filtro `if (dom && params.executionContextId !== contextoPrincipal) return;`. Assertar ausência de conclusão antes do sinal principal. `app/core/tests/test_smoke_veredito_encerra.py:88,114`; `smoke_feriado_chromium.js:238`.
- Pedido necessário pendente: no GET conhecido da busca trocar `return Promise.resolve(new Response(corpo, ...` por `return new Promise(() => {});`. O cenário deve permanecer vermelho por falta de conclusão, com a contraprova do GET normal. `app/pautas/tests/test_smoke_clique_pauta_escrever.py:57-61,87-108`.
- Folga: plantar no template `if (!ok) return;` → `if (!ok) { setTimeout(() => { confirmado = true; form.requestSubmit(); }, 1500); return; }`. O MORDE de Cancelar deve cair por POST capturado. `app/templates/escala/folga_calendario_editar.html:156`; `app/escala/tests/test_smoke_clique_folga_calendario.py:365-373`. Ajustar o teste da sonda para exigir também o último envio de 1.500 ms, `:417-420`.
- Wizard: após `htmx.trigger(document.body, 'refresh-preview');`, plantar segundo preview tardio com a folga de quarta removida. O teste deve cair pela cobrança do último POST. `app/templates/escala/wizard_tipo_escala.html:473`; `app/escala/tests/test_smoke_clique_wizard_preview.py:194-198`.

perguntas de lei: 0

PROIBIDO: mecanismo novo, rastreador universal de rede, expansão do interpretador AST, reabrir navegador, aumentar prazo do processo, afrouxar asserções, escrever produto na entrega ou exceder a última volta. `x_1_contrato.md:4,9`; `CLAUDE.md:175-183,277-281`.

ENTREGA: diff somente dos arquivos declarados, RED antes da cura, código certo verde, cada defeito plantado derrubado pela asserção pertinente, caso de origem e medida_pista certificados, saldo registrado. Inteira verde no comboio antes do pouso. `CLAUDE.md:22-25,175-178`; `x_1_contrato.md:10`. [nao verificado]

## 8. FILA

Linhas propostas para o BACKLOG, vinculadas à obra existente em `app/docs/BACKLOG.md:3065`. Registro efetivo das novas linhas [nao verificado].

| Dono | Texto curto da linha |
|---|---|
| Selo, `app/core/tests/test_selo_smoke_processo.py:479-492` | B2 — formas adicionais de argv; abrir com produtor concreto. |
| Testes de pautas, `app/pautas/tests/test_smoke_clique_pauta_cancelar.py:77-86` | B4/B6 — distinguir falha HTTP de carga vazia e conferir identidade da pauta. |
| Porta comum, `app/core/tests/test_smoke_chromium.py:111-125` | B4 — conferir método da resposta artificial e necessidade dos recursos. |
| Console, `app/core/tests/test_smoke_chromium.py:186-196` | B7 — identidade individual de erros esperados. |
| Helper de processos, `app/core/tests/smoke_processo.py:130-148` | B8 — provar recolhimento de lançamento tardio e vida útil do perfil. |
| Sondas, `app/core/tests/test_smoke_clique_excluir_feriado.py:61-68` | F1 — revisar esperas internas remanescentes. |
| Selo, `app/core/tests/test_selo_smoke_processo.py:1476-1481` | F2 — JavaScript fora do censo atual. |
| Troca, `app/ponto/tests/test_o10d_troca_no_navegador.py:121-137` | F3 — respostas invertidas, erro de rede e acessibilidade. |
| Manutenção, `app/core/tests/test_hx_nao_se_captura_no_load.py:126` | F4 — comentários antigos sobre dump e orçamento virtual. |
| Code, `app/docs/BACKLOG.md:3065` | F5 — limites da certificação; inteira e medida_pista no portão de pouso. |

A fila de ampliações segue o destino do saldo. A certificação do caso de origem, da garantia literal e a inteira verde continuam sendo entregas obrigatórias. `CLAUDE.md:167-178`. [nao verificado]

A análise foi feita em cópias somente leitura. A base 442d1ab8e estava disponível por diretório identificado pelo hash; identidade Git e limpeza das cópias [nao verificado]. Nenhum novo mutante foi executado nesta leitura.

## 27/12 09:02 · sessao 620b3bc1eaac · CENTRAL-DE-ACAO-LISTA · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED-CERTO, mutantes e suite | onde: app/templates/chamados/partials/_js_resolver.html:202

Construção entregue na cópia. Perguntas de lei: 0. Certificação pelo Code e pelo opus [nao verificado].

## Decisões

| Decisão | Entrega | Selo |
|---|---|---|
| D-1 | Posição registrada na carga inicial, na publicação e na travessia do histórico. | `app/core/tests/test_smoke_resolver_espera.py:192` |
| D-2 | Falha retorna à entrada publicada usando `history.go`. | `app/core/tests/test_smoke_resolver_espera.py:117` |
| D-3 | Retorno à posição publicada aposenta a busca pendente e libera os controles. | `app/core/tests/test_smoke_resolver_espera.py:207` |
| D-4 | Tentar de novo percorre o histórico existente. | `app/core/tests/test_smoke_resolver_espera.py:120` |
| D-5 | Recarga recupera a frase do período automático. | `app/core/tests/test_smoke_resolver_espera.py:229` |
| D-6 | Candidatas com ato posterior chegam ao juiz temporal por subconsulta, sem junção multiplicadora. | `app/chamados/tests/test_resolver_lista_autoridades.py:62` |
| D-7 | Os dois caminhos de avanço da gaveta compartilham a continuação. | `app/templates/chamados/partials/_js_resolver.html:322,336,495` |
| D-8 | Lista e gaveta normalizam locais pela mesma função e por `get_postos_visiveis`. | `app/chamados/services/resolver.py:105,136,245` |
| D-9 | Recuperadas as cobranças dos números desenhados e dos campos enviados. | `app/core/tests/test_smoke_resolver.py:42,57,95` e `app/core/tests/test_smoke_resolver_portas.py:39` |
| D-10 | Casos pelos leitores de produção e pelas portas reais, escritos para execução pelo Code. | Selos acima, RED [nao verificado]. |

## Situações de navegação

Resultados esperados pelo código e cobrados pelos selos. Execução no navegador [nao verificado].

| Em curso | Nova ação ou resultado | Endereço, campos e lista | Trava | Gaveta | Selo |
|---|---|---|---|---|---|
| Nenhuma | Busca bem-sucedida | Novo recorte publicado | Liberada | Fecha | `test_smoke_resolver.py:60` | [nao verificado]
| Busca explícita | Falha | Recorte publicado recuperado | Liberada | Preservada | `test_smoke_resolver_espera.py:101` | [nao verificado]
| Busca pendente | Voltar duas vezes | Destino mais recente vence | Mantida | Preservada até publicação | `test_smoke_resolver_espera.py:117` |
| Voltar pendente | Avançar à posição publicada | Fotografia original preservada | Liberada | Preservada | `test_smoke_resolver_espera.py:207` | [nao verificado]
| Voltar para A | Falha | Retorna a C, preservando A e B | Liberada na chegada a C | Preservada | `test_smoke_resolver_espera.py:173` |
| Falha pelo histórico | Tentar de novo | A restaurada, B e C acessíveis | Liberada após publicação | Fecha | `test_smoke_resolver_espera.py:178` |
| POST pendente | Voltar | GET aguarda o POST | Mantida | Resultado do ato aguardado | `test_smoke_resolver_lista.py:320` |
| Navegação e releitura concluída | Falha ou aposentadoria | Recorte publicado, caso decidido retirado | Liberada | Avança para Bia com resultado | `test_smoke_resolver_lista.py:360` | [nao verificado]
| Navegação e releitura concluída | Sucesso | Novo recorte publicado | Liberada | Fecha | `test_smoke_resolver_lista.py:357` | [nao verificado]
| Continuação pendente | Fechar gaveta | Recorte publicado | Liberada | Permanece fechada | `test_smoke_resolver_lista.py:358` | [nao verificado]

## RED-CERTO e defeitos a plantar

Trechos literais para o Code substituir individualmente. Mordida esperada por leitura estática [nao verificado].

| Decisão | Onde | Antes → depois | Asserção que deve cair |
|---|---|---|---|
| D-1 | `_js_resolver.html:129` | `posicaoPublicada + 1` → `posicaoPublicada` | Nova entrada tem posição seguinte, `test_smoke_resolver_espera.py:201`. |
| D-2 | `_js_resolver.html:202` | `if (historico && Number.isInteger(posicaoDestino)) {` → `if (false) {` | Falha volta à entrada C sem sobrescrever A, `test_smoke_resolver_espera.py:174`. |
| D-3 | `_js_resolver.html:247` | `if (evento.state?.resolverPosicao === posicaoPublicada) {` → `if (false) {` | Avançar à lista publicada aposenta sem outro GET, `test_smoke_resolver_espera.py:223`. | [nao verificado]
| D-4 | `_js_resolver.html:759` | `else if (controle.dataset.posicao !== undefined)` → `else if (false)` | Retry conserva as entradas adiante, `test_smoke_resolver_espera.py:181`. |
| D-5 | `_js_resolver.html:26` | `periodoInicial.hidden = false` → `periodoInicial.hidden = true` | Recarga conserva a frase, `test_smoke_resolver_espera.py:237`. |
| D-6 | `resolver.py:190` | `candidatas = q_respondida_com_texto() \| Q(pk__in=posteriores)` → `candidatas = q_respondida_com_texto()` | Lado, resposta e espera devem ser `('resolver', 'Sim', 1)`, `test_resolver_lista_autoridades.py:82`. |
| D-7 | `_js_resolver.html:339` | `continuacao = () => { if (gavetaVisivel(secao)) avancar(proxima, aviso, secao); };` → `continuacao = () => { avancar(proxima, aviso, secao); };` | Gaveta fechada não continua, `test_smoke_resolver_lista.py:358`. |
| D-8 | `resolver.py:113` | `postos = get_postos_visiveis(user)` → `postos = get_postos_visiveis(user).model.objects.all()` | Posto alheio sai do filtro e das opções, `test_resolver_lista.py:200,201`. |

O selo anterior que aceitava a perda da entrada, originalmente em `app/core/tests/test_smoke_resolver_espera.py:158`, agora exige o retorno à entrada C original e percorre A, B e C nos dois sentidos, nas linhas 173–188.

## Contagem do diff

| Categoria | Adições | Remoções |
|---|---:|---:|
| Produção | 70 | 26 |
| Testes | 216 | 10 | [nao verificado]
| Total | 286 | 36 |

Nove arquivos alterados, dentro da lista autorizada.

## Conferência pendente

- Sintaxe Python por AST e `git diff --check` conferidas.
- RED na base, mutantes, suíte, execução do Chromium e contagem efetiva das consultas [nao verificado]. [nao verificado]
- Desempenho e dados de produção [nao verificado].

LEI-AKITA | padrao=Single Source of Truth | Histórico pela posição publicada, resposta por `DecisaoPergunta.composta`, locais por `get_postos_visiveis` e normalização compartilhada, conforme `app/templates/chamados/partials/_js_resolver.html:184,202` e `app/chamados/services/resolver.py:105,192,245`.

## 27/12 09:01 · sessao 4d0ab64fb580 · COPILOTO-CONVERSA-POR-SESSAO · leitura · origem=Code

RESUMO: achado | proximo: redesenhar a validade da aba na ultima volta | onde: app/templates/core/_copiloto.html:157
DECISAO: redesenhar | classe B1 sim | classe B2 sim | classe B3 sim | lei: CLAUDE.md:166-171,222-235,277-281

## 1. Mesma classe

| Bloqueio | Mesma classe | Trechos literais dos laudos |
|---|---|---|
| B1 | **Sim**, x_2 B1 e B2 | x_2: “A aba antiga continua mostrando a conversa de outra conta.” x_3: “A aba antiga ainda pode expor texto de outra conta”. `_copiloto.html:157-188` |
| B2 | **Sim**, x_2 B1 | x_2: “Uma resposta atrasada continua aparecendo na aba antiga, mesmo quando `guardar()` recusa sua persistência.” x_3: “`propor()` pode receber uma resposta depois de `conferir()` apagar o painel.” `_copiloto.html:209-210,249-280` |
| B3 | **Sim**, x_2 B3 | x_2: “Uma página desatualizada pode apagar a conversa da sessão atual.” x_3: “A própria invalidação pode destruir uma conversa válida”. `_copiloto.html:149-162`, `app/templates/login.html:152` |

Em B3 mudou o escritor que provoca a perda. A classe continua sendo documento desatualizado destruindo estado válido. O gatilho por classe dispara apesar da queda de cinco para três bloqueios. `CLAUDE.md:216-227`

## 2. Impacto medido

Em oito dias, a sonda encontrou sete POSTs bem-sucedidos do copiloto, quatro contas usuárias e quatro pares IP+navegador. Um desses quatro pares tinha múltiplas contas. No universo geral, foram 21 de 2.481 pares (0,85%). `x_6_medida.txt:1-6`

Há pelo menos duas contas associadas ao par compartilhado que usou o copiloto. O número de contas efetivamente atingidas e de navegadores físicos permanece [nao verificado].

| Bloqueio | O que a pessoa vê ou perde |
|---|---|
| B1 | Perguntas e respostas da conta anterior. O histórico pode chegar ao core, embora seja descartado antes da mensageria. `app/templates/core/_copiloto.html:157-210`, `app/core/views_ia.py:936` |
| B2 | Nomes, respostas, horários previstos, botão de validação e resultado de execução. `app/templates/core/_copiloto.html:249-280`, `app/chamados/views_cobrar.py:323-336` |
| B3 | Até 40 mensagens guardadas, bolhas, rascunho, estado aberto e resposta em andamento. `app/templates/core/_copiloto.html:157-167,209-210`, `app/templates/login.html:152` |

A medida não identifica trocas efetivas de sessão, abas simultâneas, chamadas de lote, exposições consumadas, perdas de conversa, colaboradores atingidos, dias ou minutos por competência. Três linhas ficaram sem leitura. `x_6_medida.txt:1-6`

Quatro contas usuárias não provam o limite de menos de dez colaboradores afetados. A redução automática por impacto não está demonstrada. `CLAUDE.md:250-253,262-267`

## 3. Produção anterior à obra

Reconstrução pelo lado removido do patch x_5. Identidade independente da cópia com o hash solicitado [nao verificado].

| Sequência | Antes da obra | Efeito da obra |
|---|---|---|
| B1 | A aba antiga mantém o texto e envia as seis últimas mensagens do armazenamento comum. A mensageria recebe o histórico saneado. | Melhora o armazenamento e o transporte à mensageria. A exposição no DOM antigo permanece possível. `x_5_codigo_da_obra.patch`, `app/templates/core/_copiloto.html:139-199`, `app/core/views_ia.py:931-936` |
| B2 | A resposta de proposta já desenhava nomes, horários e botão, mesmo chegando atrasada. A execução enviava as referências com as credenciais vigentes. | A exposição já existia. A volta 1 acrescentou uma invalidação incompleta, que permite repovoar o painel depois de limpá-lo. `app/templates/core/_copiloto.html:234-280`, `app/chamados/views_cobrar.py:279-298` |
| B3 | A tela de entrada não removia o histórico. Uma resposta de login atrasada não destruía a conversa corrente. | **Regressão criada pela volta 1.** A remoção incondicional provoca perda persistida e invalidação do DOM. `x_5_codigo_da_obra.patch`, `app/templates/login.html:152`, `app/templates/core/_copiloto.html:157-162,209-210` |

## 4. Produtores reais

**B1 — Sim.** A emissão do token existe em `app/api/views.py:2997-3023`. A ponte autentica outra conta e redireciona sem passar pela tela de entrada em `app/core/views.py:1241-1276`. A ciência de comunicados pode usar a casca sem copiloto em `app/comunicados/views.py:40-54`. Há ainda uma porta de retirada de setor em `app/core/views_usuarios.py:191-214`, registrada em `app/core/urls.py:87`. Reprodução da troca no mesmo navegador de produção [nao verificado].

**B2 — Sim.** As portas estão registradas em `app/chamados/urls.py:44-48`. A proposta produz os dados pessoais em `app/chamados/views_cobrar.py:305-336`. A execução possui produtor real e RBAC próprio em `app/chamados/views_cobrar.py:264-298`. A ordem efetiva das respostas no navegador [nao verificado].

**B3 — Sim, quanto ao produtor do documento.** A porta entrega HTML de login quando desautenticada e a limpeza executa sem condição. `app/core/views.py:45-79`, `app/templates/login.html:152`. A execução deliberadamente fora de ordem permanece [nao verificado].

Nenhum dos três apresenta ausência demonstrada de produtor. Por isso não cabe despachá-los como reprodução exclusivamente em memória. A dúvida sobre as sequências bloqueia. `CLAUDE.md:166-171`

## 5. Desenho

Estimativas de linhas de produto para a última volta, sujeitas à contagem efetiva [nao verificado].

| Saída | Custo estimado | Cobertura e saldo |
|---|---:|---|
| (a) Remendar três pontos | 20–35 linhas | Cobre eventos e portas enumeradas. Mantém a validade dependente do armazenamento e da cobertura das transições. `_copiloto.html:157-162,249-280` |
| (b) Marca nas respostas das três portas | 20–30 linhas | Fecha o desenho de respostas produzidas sob outra sessão. Retirar a limpeza do login fecha B3. Ainda deixa a resposta produzida antes da troca e a aba que permanece sem fazer pedidos. `app/core/views_ia.py:931-949`, `app/chamados/views_cobrar.py:264-336` |
| (c) Conservar somente armazenamento e histórico validados | 8–12 linhas removidas | Retira a regressão B3 e conserva C-7. Deixa B1 e B2 com exposição residual. `app/templates/core/_copiloto.html:156-162,209-210`, `app/templates/login.html:152` |

**Escolha — (b), complementada por uma única conferência de atualidade no servidor.** A mesma marca já derivada em `app/core/ia_acoes.py:72-78` deve testemunhar a validade das três requisições. Uma consulta leve pela porta existente permite conferir novamente antes de exibir uma resposta produzida antes da troca e ao retomar uma aba.

A conferência deve preceder também a execução do botão de lote. Conferir somente sua resposta seria tarde para a escrita já realizada. `app/chamados/views_cobrar.py:290-298`

A aba perde a exposição visual ao perder foco e recupera o conteúdo somente após confirmação. O armazenamento continua servindo à persistência. A tela de entrada deixa de apagar as chaves. Custo estimado do desenho completo, por substituição das linhas de C-8 e C-9, 30–40 linhas de produto [nao verificado].

Uma aba continuamente visível, sem evento nem requisição, não recebe conhecimento imediato de uma revogação remota. Fechamento universal nessa condição [nao verificado]. O último verificador precisa julgar esse limite expressamente.

## 6. Decisão pela lei viva

**DECIDIDO PELA LEI CLAUDE.md:166-171,222-235,277-281: redesenhar na última volta | contestavel.**

A MENOS-E-MAIS elimina a multiplicação de remendos. A origem da validade já existe no servidor, conforme a LEI-AKITA 1 e 2. `CLAUDE.md:10-14,179-184`, `app/core/ia_acoes.py:72-78`

A redução (c) isoladamente não serve porque deixa exposição de texto com produtores reais no caminho da fatia. Uma lista ao DP ou aviso também não impede essa exposição. `CLAUDE.md:166-171,268-270`

O teto continua mandando. A estimativa não constitui autorização para ampliá-lo. Se o desenho não couber ou o último laudo continuar bloqueando, encerra-se a tentativa ou reduz-se somente ao que satisfizer o PRINCIPIO. `CLAUDE.md:231-234,277-283`

A obra RECUSA-DO-ADMIN-DIZ-O-QUE-FAZER permanece dependente da cura. A volta 2 precisa de `app/core/views_ia.py:881-889` para a conferência da porta, preservando C-7 em `app/core/views_ia.py:931-936`. O trabalho nesse arquivo deve ser serializado com a obra vizinha. `app/docs/CORTES.md:689`, `app/docs/BACKLOG.md:833`

## 7. Pedido da volta 2

PAPEL: construir

OBRA: COPILOTO-CONVERSA-POR-SESSAO, volta 2 de 2.

APETITE: ultima volta, dentro do teto de 40 linhas de produto e do saldo de testes dos contratos x_1 e x_4. Conferir o diff integral e o saldo antes de construir. Sem ampliação de teto. `CLAUDE.md:277-281` [nao verificado]

BASE: @H@. COPIA: @W@ (HEAD = BASE, limpa).

CASO-DE-ORIGEM: outra conta assume o navegador ou muda a autorização enquanto uma aba conserva conversa ou resposta em voo -> a aba perde a validade pelo servidor, limpa seu conteúdo e não desenha nem executa ações da autorização anterior, preservando a conversa vigente.

ARQUIVOS: app/core/ia_acoes.py, app/core/views_ia.py, app/chamados/views_cobrar.py, app/templates/core/_copiloto.html, app/templates/login.html, app/core/tests/test_copiloto_conversa_por_sessao.py

leitores:
- `app/core/views_ia.py:931-936` — histórico recebido pela porta.
- `app/templates/core/_copiloto.html:139-147,174-210` — restauração e envio.
- `app/templates/core/_copiloto.html:249-280` — proposta e execução.
- `app/core/context_processors_ia.py:32-33` — marca entregue ao documento.

escritores:
- `app/core/ia_acoes.py:72-78` — marca canônica da sessão e autorização.
- `app/templates/core/_copiloto.html:149-173` — conversa persistida.
- `app/templates/login.html:152` — remoção incondicional a retirar.

decisoes:
- C-11. Uma conferência comum, nas três portas, usa a marca existente e identifica a autorização da resposta. Documento vencido não comanda ação. Preservar RBAC, saneamento e consumidores existentes. `app/core/ia_acoes.py:72-78`, `app/core/views_ia.py:881-936`, `app/chamados/views_cobrar.py:264-336`
- C-12. Um leitor comum de atualidade protege enviar, propor e executarLote, inclusive antes de desenhar respostas pendentes. Ocultar ao perder foco, conferir antes de restaurar a visibilidade. Marca incompatível limpa DOM, rascunho e ações antigas. `app/templates/core/_copiloto.html:157-162,190-210,249-280`
- C-13. Retirar a limpeza incondicional da tela de entrada. A abertura de documento desatualizado não pode substituir a conversa vigente. `app/templates/login.html:152`, `app/templates/core/_copiloto.html:149-152`
- C-14. Conservar C-7 e a continuidade da sessão válida, inclusive com armazenamento bloqueado. Nenhuma consulta adicional nas páginas comuns. `app/core/views_ia.py:931-936`, `app/core/tests/test_copiloto_conversa_por_sessao.py:117-118,157-182`

RED:
- Troca pela ponte real e retirada de permissão, sem atualizar armazenamento. Plantar conferência apenas local. `app/core/views.py:1241-1276`, `app/core/views_usuarios.py:191-214`
- Resposta atrasada de cada uma das três portas após troca. Plantar ausência da conferência antes de desenhar, separadamente nas três respostas. `app/templates/core/_copiloto.html:209-210,249-280`
- Executar botão produzido pela sessão anterior. Plantar aceitação da marca vencida na porta de execução. `app/chamados/views_cobrar.py:279-293`
- Entregar login desatualizado após iniciar conversa válida. Plantar novamente a remoção incondicional. `app/templates/login.html:152`
- Retomar documento antigo sem alterar armazenamento. Plantar restauração da visibilidade sem conferência do servidor. `app/templates/core/_copiloto.html:157-176`
- Sessão válida com armazenamento bloqueado. Plantar invalidação baseada somente na indisponibilidade local. `app/templates/core/_copiloto.html:139-147`
- Preservar a prova de histórico incompatível descartado pela porta. Plantar retirada da comparação da marca. `app/core/views_ia.py:936`

perguntas de lei: 0

PROIBIDO: arquivo fora de ARQUIVOS; outra volta; ampliar teto; mudar RBAC, regra de lote, resposta da IA ou saneamento do histórico; guardar conversa no servidor; consulta nova nas páginas comuns; apagar armazenamento na tela de entrada; alterar os trechos da recusa administrativa; migration, cache novo, polling, py_compile, suite inteira ou commit pelo construtor. [nao verificado]

ENTREGA: primeira linha do r.md no formato RESUMO. Uma linha por decisão com arquivo:linha, prova pelas portas reais, RED com defeito plantado e trecho literal antes e depois, conferência do navegador nas ordens adversariais, contagem integral do diff, saldo do teto e pontos [nao verificado]. LEI-AKITA com padrao=Single Source of Truth. Sem declarar verde enquanto subsistir bloqueio pelo PRINCIPIO. `CLAUDE.md:166-171,277-281` [nao verificado]

## 27/12 08:58 · sessao a4deb30bfc8b · FOLHA-GESTAO-ETAPA-2 · verificador · origem=Code

RESUMO: bloqueia 4 | fila 1 | commit b6cb061ea9cf3b9e42076d526674704383e72bed | proximo: segunda volta de correcao e RED | onde: app/templates/folha/gestao.html:56

## BLOQUEIOS

**B2 — Curado apenas nos exemplos. Ainda há divergência dos filtros e perda da busca.**

- Escolher início em 20/09 e fim em 10/09, mantendo o segundo campo focado. O servidor inverte as datas, mas o ouvinte preserva o valor do campo focado. A tela mostra 10/09–10/09, enquanto lista, barra e endereço usam 10/09–20/09. app/core/filtro.py:96; app/templates/folha/gestao.html:56–70.
- Buscar PESSOA → rede cai → formulário volta ao estado anterior → colar PESSOA novamente. O HTMX conserva o último valor enviado e pode suprimir o novo pedido pelo `changed`. app/templates/folha/gestao.html:75; app/templates/core/_filtro_campos.html:108; app/core/tests/vendor/htmx-1.9.10.min.js:1.
- RED: ampliar R16 com datas invertidas mantendo foco e repetição da mesma busca após falha. Cobrar campos, endereço, lista, barra e novo pedido. app/folha/tests/test_smoke_gestao_folha.py:729.

**B4 — Soma curada na classe, mas permanece divergência com o Fechamento.**

- Abrir `?f=bloqueado,entram`. Folha mostra Falta resolver 10, motivos somam 10, Fechamento mostra Bloqueados 13. A lista direta contém 13 pessoas. A própria prova estabelece essa diferença. app/folha/retrato_folha.py:954,1094; app/folha/views_gestao.py:67–83; app/folha/tests/test_gestao_folha.py:540–554.
- D4 preserva os números antigos, mas o Pronto do aval exige igualdade entre telas. Conciliar os dois requisitos para seleção múltipla. app/docs/CORTES.md:2212.
- RED: no R6, comparar os três números entre telas também nas combinações múltiplas. app/folha/tests/test_gestao_folha.py:540.

**B6 — Voltar/avançar ainda permite endereço e tela divergentes.**

- Empresa A → empresa B por HTMX → derrubar rede → voltar. O endereço muda para A, mas a restauração fora do cache falha e conserva o documento de B. A recuperação nova cobre pedidos da lista, não pedidos do histórico. app/templates/folha/gestao.html:7,39–55,72–78; app/core/tests/vendor/htmx-1.9.10.min.js:1.
- Duas restaurações consecutivas também podem chegar invertidas: a implementação do histórico não verifica qual venceu antes de instalar o documento. app/core/tests/vendor/htmx-1.9.10.min.js:1; app/templates/folha/gestao.html:30–32.
- RED: ampliar R15 com rede caída durante voltar e dois pedidos de histórico entregues em ordem inversa. Cobrar recorte completo e entrada correta do histórico. app/folha/tests/test_smoke_gestao_folha.py:529–535.

**B7 — Erro intermediário da apuração pode gerar TXT incompleto. Defeito herdado da porta mensal.**

- Carimbo verde, duas pessoas elegíveis com eventos. Uma lança exceção durante a apuração individual. O motor registra o erro e continua, omitindo essa pessoa da leitura. A porta classifica e monta somente os objetos devolvidos, podendo aprovar os restantes e registrar um TXT válido, porém incompleto. app/ponto/services/fechamento.py:657,1395,1586–1595,1631; app/folha/views.py:257–261,299–359; app/folha/export.py:832–854,930.
- RED: provocar exceção individual antes de publicar sua leitura, mantendo outra pessoa com eventos. Exigir ausência de exportação e de novas aprovações nas duas origens. app/folha/tests/test_gestao_txt.py:333,413.

## FILA

**F1 — FOLHA-GESTAO:** permanece a divergência entre empresa oculta aceita pela URL ou preferência e seletor de empresas visíveis. O atalho TXT respeita a visibilidade. app/folha/views_retrato.py:161–173; app/colaboradores/queries.py:78; app/folha/views_gestao.py:133.

## RESPOSTAS

**1. Bloqueios anteriores**
- B1: curado na classe. Guarda única por documento e trava no formulário. app/templates/folha/gestao.html:37–38,85–91.
- B2: curado nos exemplos, permanece aberto pelos percursos acima.
- B3: curado na classe dos quatro pedidos da lista, que compartilham alvo e tratamento do redirecionamento. app/templates/folha/gestao.html:42–49; app/templates/folha/_gestao_lista.html:16,29,58.
- B4: igualdade da soma curada na classe, com ressalva de igualdade entre telas descrita acima. app/folha/retrato_folha.py:1094–1096.
- B5: curado na classe das recusas por HE, ausência de eventos e layout. Aprovação acontece depois delas. app/folha/views.py:303–341.

**2. Aprovação e TXT.** Comparando x_3 com o código, classificação, crivo de aprovação e montagem são os mesmos. Os objetos de apuração chegam à montagem antes da aprovação nas duas versões. A ordem nova preserva os bytes por construção. app/folha/views.py:257–302,327–341; app/folha/export.py:804–854.
- Recusas normais anteriores à aprovação deixam mensais e exportações intactos. Carimbo ausente pode registrar pedido de medição e trilha do job, comportamento anterior. app/folha/views.py:215–229,303–326; app/folha/porta_export.py:1469–1474,1511.
- Exceção propagada durante aprovação ou registro desfaz a transação. Falha engolida pela auditoria pode deixar arquivo e aprovação sem a respectiva trilha. app/folha/views.py:166,235,333–359; app/core/auditoria.py:17–25; app/core/observ.py:104–154.
- Reenvio aceito gera histórico próprio, conforme regra anterior. Para Exportar, a mudança material é deixar de aprovar nas recusas tardias. app/folha/models.py:204–218; app/folha/views.py:303–381.

**3. Tela.** Empresa, praça, posto e escala recebem opções atualizadas. Motivo, pessoa e página usam endereço canônico. Na troca normal, barra e atalho acompanham a resposta. Permanecem B2 e B6. app/folha/views_gestao.py:61–119,162–186; app/templates/folha/_gestao_parcial.html:1–8.
- Durante a digitação, os 300 ms de espera mantêm o recorte anterior visível. A preservação do campo tem os defeitos de B2. app/templates/core/_filtro_campos.html:105–109; app/templates/folha/gestao.html:56–75.

**4. Ouvintes.** Os novos ouvintes são delimitados pelos alvos da Folha, pelo endereço ou pela origem do formulário. Nenhuma interferência direta nas outras gavetas identificada. A guarda impede duplicação após restauração. app/templates/folha/gestao.html:37–85; app/templates/folha/_gestao_historico.html:5; app/templates/folha/_rescisao_drawer.html:5.

**5. Números.** Com seleção simples, os leitores compartilham universo, período e recorte. Com seleção múltipla, a divergência de B4 permanece; os outros baldes ativos continuam contando a união. app/folha/views_retrato.py:222–239; app/folha/retrato_folha.py:751–778,954,1094.

**6. Testes.** R8 cobra ouvinte único, POST único e registro único. R16 cobra a corrida específica e as recusas; R17 cobra navegação inteira ao login. R6/R7 comparam mensais e auditoria após recusas. D6 cobra novo GET da volta. app/folha/tests/test_smoke_gestao_folha.py:1090,1297–1308,729,808; app/folha/tests/test_gestao_txt.py:442–467,498–513.
- Podem escapar a retirada da guarda contra resposta atrasada, pois o transporte descarta respostas canceladas, e a retirada do tratamento de login durante restauração do histórico. app/folha/tests/test_smoke_gestao_folha.py:169,780,808–846; app/templates/folha/gestao.html:45,51–55.

**7. Proibido.** Pelo diff fornecido, motor, ponto, menu e templates antigos ficam fora. A porta compartilhada muda a ordem da aprovação, autorizada por D5. Não identifiquei segundo juiz. app/folha/views.py:299–341; app/folha/views_gestao.py:143–181; app/folha/retrato_folha.py:1094.
- RELATO registra a contagem de uso e suas limitações, além do contrato B submetido ao Ronald. Fontes primárias [nao verificado]. app/docs/RELATO.md:117,23963,23967.

**8. Regressões.** A sincronização nova introduz os problemas de datas e repetição da busca de B2. B6 e B7 permanecem no caminho da obra. app/templates/folha/gestao.html:56–78; app/folha/views.py:257–302.

## NÃO VERIFICADO

Execução dos REDs e mutantes desta volta, suíte do comboio, navegador real, desempenho comparativo, bytes efetivos nas duas origens, números e impacto em produção, fontes primárias dos registros e confirmação independente do hash [nao verificado]. [nao verificado]

## 27/12 08:58 · sessao e28be2b6d74a · SMOKE-NAVEGADOR-NAO-FECHA · verificador · origem=Code

RESUMO: bloqueia 5 | fila 7 | commit 10ad165acee9cc8033b21ea0903975cb26310e76 | proximo: corrigir os bloqueios e certificar os novos REDs | onde: app/core/tests/smoke_feriado_chromium.js:75

## Bloqueios

### B2 — Selo corrigido para os exemplos, ainda aberto para a classe

O selo passou a reconhecer o helper, seus apelidos, comandos em variável e lançamentos sem `--dump-dom`. Os respectivos mutantes caíram. `app/core/tests/test_selo_smoke_processo.py:2558–2577`; `x_7_provas.txt:14–16`.

Ainda escapam construções equivalentes:

- `executa_com_prazo([shutil.which('chromium'), '--dump-dom'], ...)`.
- `executa_com_prazo([chromium()] + argumentos, ...)`.
- `executa_com_prazo(['node', 'outro_driver.js', chromium()], ...)`, mesmo que o outro driver abra Chromium diretamente.

O ճանաչcimento do executável contempla somente lista ou tupla, constante textual e chamada resolvida ao helper `chromium`. `app/core/tests/test_selo_smoke_processo.py:472–492,1358–1367`.

Há também possibilidade de falso positivo para um executável de teste cujo nome seja literalmente `chromium`, porque a classificação olha o nome do arquivo. Acusação indevida concreta na cópia [nao verificado]. `app/core/tests/test_selo_smoke_processo.py:485–488`.

**Bloqueia:** ainda se consegue reintroduzir a porta antiga usando construções ordinárias de Python.

**Menor correção:** reaproveitar o resolvedor de comandos do selo e acrescentar REDs para essas formas, preservando as contraprovas dos drivers legítimos.

### B3 — A leitura final ainda pode perder o documento ou seu sinal

O caso de documento novo com nó pendente foi corrigido. Os dois novos casos exigem `FINAL`. `app/core/tests/test_smoke_veredito_encerra.py:230–241`.

Restam quatro caminhos:

1. **Documento carregando sem nó:** depois de um `OK`, a página navega. A leitura encontra o novo documento antes de o nó existir. `pendente` vale falso porque depende de `!!no`. Publica `None` imediatamente. `app/core/tests/smoke_feriado_chromium.js:75–88,327–332`.
2. **Desaparecimento definitivo do nó:** a primeira leitura encontra o nó pendente e consome `ultima.pronto`. A página depois remove o nó. O observador nunca sinaliza ausência. A porta espera até o prazo externo, embora a navegação sem nó seja um resultado legítimo. `app/core/tests/smoke_feriado_chromium.js:77–86,337–342`; `app/core/tests/test_smoke_veredito_encerra.py:223–228`.
3. **Documento trocado durante a leitura:** o resultado de `Runtime.evaluate` não é validado contra o documento ou contexto corrente antes da publicação. Uma mudança de documento entre a avaliação e o consumo da resposta pode entregar o resultado anterior. `app/core/tests/smoke_feriado_chromium.js:79–88,175–185,216–228`.
4. **Perda do binding principal:** se `executionContextCreated` chegar antes da identificação do frame principal, o contexto não será registrado e o binding válido será descartado. A ocorrência dessa ordem no Chromium real permanece [nao verificado]. O dublê sempre entrega `frameNavigated` primeiro. `app/core/tests/smoke_feriado_chromium.js:216–238`; `app/core/tests/test_smoke_veredito_encerra.py:63–73`.

O R11 também pode passar sem o filtro, pois o documento principal já publicou `OK` antes da chamada indevida do iframe e a leitura final consulta o documento principal. `app/core/tests/test_smoke_veredito_encerra.py:89–115,243–250`. Queda desse mutante [nao verificado].

**Regressão adicional desta volta:** depois de uma leitura pendente, `observou` reduz a próxima observação a zero. O documento novo concluído perde sua janela de observação. `app/core/tests/smoke_feriado_chromium.js:77–86,129–133`.

**Bloqueia:** conclusão prematura, perda do sinal e possibilidade de devolução do documento errado.

**Menor correção:** controlar a identidade do documento e do contexto, concluir ausência somente após o carregamento e assegurar a observação do documento que efetivamente concluiu.

### B4 — Pedido necessário continua podendo ficar verde [nao verificado]

O motivo apresentado para mandar B4 à fila explica sua anterioridade à volta, mas sua existência anterior à obra permanece [nao verificado].

A garantia contratual continua incompleta:

- No modo DOM, `Network.enable` depende de `urlRecarga`, que a porta comum envia vazio. Uma página que publica e deixa um pedido necessário pendente pode concluir normalmente. `app/core/tests/smoke_feriado_chromium.js:129–133,309–315`; `app/core/tests/test_smoke_chromium.py:174–183`.
- O R7 retém a resposta CDP de `Page.navigate`. `app/core/tests/test_smoke_veredito_encerra.py:137–140,219–221`.
- Um erro HTTP na busca de pauta vira lista vazia, que o teste negativo aceita. `app/templates/core/_copiloto.html:513–525`; `app/pautas/tests/test_smoke_clique_pauta_escrever.py:87–108,185–189`.
- A falha da carga de pautas pode satisfazer a ausência do botão Cancelar. `app/templates/core/_copiloto.html:360–364`; `app/pautas/tests/test_smoke_clique_pauta_cancelar.py:77–86,160–165`.
- A resposta artificial de `/hora/` continua independente do método HTTP. `app/core/tests/test_smoke_chromium.py:111–125`.

**Bloqueia:** promessa expressa de x_1, seção CONTINUA VERMELHO. Ser preexistente não comprova o cumprimento dessa promessa.

**Menor correção:** identificar pedidos necessários e cobrar sua conclusão, com RED de fetch pendente e de resposta HTTP malsucedida acompanhada de veredito positivo.

### B5 — A observação foi recuperada parcialmente

O envio tardio de 100 ms após Cancelar e a atualização da lista de pautas ganharam provas específicas. Os mutantes correspondentes caíram. `app/core/tests/test_smoke_clique_excluir_feriado.py:90–95`; `app/pautas/tests/test_smoke_clique_pauta_lida.py:145–175`; `x_7_provas.txt:7–9`.

Entretanto, 500 ms ainda permitem escapar a envios que o orçamento anterior de 4 s poderia capturar. O novo teste da folga exige expressamente que o envio de 1.500 ms fique fora do resultado. `app/escala/tests/test_smoke_clique_folga_calendario.py:408–421`. A execução desse contraexemplo em outras telas permanece [nao verificado].

#### Censo dos cinco sítios que conservaram observação zero

| Arquivo e linha | O que a leitura confirma |
|---|---|
| `app/core/tests/test_smoke_clique_comunicado_confirmar.py:71,133–147` | Cobra o POST correto e a ciência somente do primeiro aviso, mediante reenvio do POST capturado. Um segundo POST tardio diferente pode escapar. |
| `app/core/tests/test_smoke_clique_grupo_salvar.py:47–65,84,137–148` | POST positivo. Cobra membros enviados e preservados. |
| `app/core/tests/test_smoke_clique_sindicato_p5h.py:57–73,86,151–163` | POST positivo, checkbox preservado e trilha sem alteração. |
| `app/core/tests/test_selo_popover_acao.py:145–163,176–192` | Medição geométrica após `toggle`. |
| `app/core/tests/test_smoke_retratar_1366.py:55–85,100,166–181` | Geometria, ações, limites e scroll. |

#### Censo dos 23 sítios que passaram a usar 500 ms

**Escritores que continuam atualizando o próprio veredito ao capturar envio:**

| Arquivo e linha | Escrita / observação |
|---|---|
| `app/chamados/tests/test_smoke_clique_regularizacao_add_item.py:50,83` | Submit |
| `app/chamados/tests/test_smoke_clique_regularizacao_criar.py:51,76` | Submit |
| `app/chamados/tests/test_smoke_clique_regularizacao_del_item.py:52,73` | Submit |
| `app/core/tests/test_smoke_clique_comunicado_criar.py:46,70` | Submit |
| `app/core/tests/test_smoke_clique_comunicado_encerrar.py:46,71` | Submit |
| `app/core/tests/test_smoke_clique_console_sininho.py:47,74` | Submit |
| `app/core/tests/test_smoke_clique_criar_setor_ad.py:48,75` | Fetch |
| `app/core/tests/test_smoke_clique_criar_usuario_ad.py:48,76` | Fetch |
| `app/core/tests/test_smoke_clique_excluir_feriado.py:49,82` | Submit |
| `app/core/tests/test_smoke_clique_feriado_form.py:49,74` | Submit |
| `app/core/tests/test_smoke_clique_ficha_setor_acao.py:61,96` | Fetch |
| `app/core/tests/test_smoke_clique_ficha_usuario_acao.py:59,96` | Fetch |
| `app/core/tests/test_smoke_clique_grupo_criar.py:49,77` | Submit |
| `app/core/tests/test_smoke_clique_quadro_setores_api.py:56,88` | Fetch |
| `app/core/tests/test_smoke_clique_vincular_setor_usuario.py:49,70` | Fetch |
| `app/ponto/tests/test_smoke_clique_tipo_ausencia.py:52,105` | Fetch |

Esses escritores permitem detectar o envio capturado dentro da observação. A cobertura permanece limitada aos eventos e rotas interceptados nas linhas indicadas.

**Os sete escritores que receberam republicação:**

- Cancelar, Feita e Escrever republicam a lista de envios. Lida republica a lista junto ao rótulo. `app/pautas/tests/test_smoke_clique_pauta_cancelar.py:51,72`; `app/pautas/tests/test_smoke_clique_pauta_feita.py:52,74`; `app/pautas/tests/test_smoke_clique_pauta_escrever.py:54,76`; `app/pautas/tests/test_smoke_clique_pauta_lida.py:60,108`.
- IA republica envios, mas conserva fotografias anteriores de `bolhas`, `durante` e `depois`. `app/core/tests/test_smoke_clique_ia_perguntar.py:63,95–100,131–144`.
- Tela do colaborador republica cargas do formulário e pedidos de onboarding. Alguns estados de interface continuam fotografados. `app/core/tests/test_tela_do_colab_navegador_chromium.py:132–135,173–183,238,293,353`.
- Volta ao contexto republica no evento `formdata`. `app/core/tests/test_volta_ao_contexto_chromium.py:54–66`.

#### Os 500 ms cobrem o maior atraso?

A afirmação de 250 ms como maior atraso está incorreta para o conjunto das telas.

- Busca de pauta tem 250 ms. `app/templates/core/_copiloto.html:530`.
- Filtro universal tem 300 ms. `app/templates/core/_filtro_campos.html:109`.
- Wizard tem debounce de 350 ms e preview inicial agendado após 200 + 350 = 550 ms. A sonda aguarda um preview explicitamente, portanto a soma não derruba por si só esse teste. `app/templates/escala/wizard_tipo_escala.html:471–487`; `app/escala/tests/test_smoke_clique_wizard_preview.py:64–71`.
- Os 1.500 ms de onboarding agendam navegação, com temporizador substituído pela sonda. `app/templates/core/onboarding.html:332`; `app/core/tests/test_tela_do_colab_navegador_chromium.py:362–387`.

Que 500 ms constituam um limite seguro para todos os envios relevantes [nao verificado].

**Bloqueia:** permanece demonstrável a redução da capacidade de observar ações indevidas, especialmente nos testes de escala abaixo. [nao verificado]

**Menor correção:** preservar a janela onde a asserção precisa detectar ausência ou último envio e plantar mutantes atrasados além de 500 ms.

### B7 — Identidade dos erros continua parcial

O agrupamento agora exige todos os trechos no mesmo erro. O mutante que aceita um único trecho caiu. `app/core/tests/test_smoke_chromium.py:187–196,211–214`; `x_7_provas.txt:12`.

Ainda escapam:

- Supervisores e Gaveta continuam declarando mensagens sem endereço ou localização exata. `app/core/tests/test_smoke_supervisao_campo.py:481–483,541`.
- Na perda da resposta da troca, somente o terceiro erro recebeu a rota. Os eventos HTMX anteriores continuam aceitando ocorrências de outra origem. `app/core/tests/test_smoke_resolver_portas.py:1215–1218`.
- Até o terceiro erro aceita a rota por substring. Uma rota errada que contenha a esperada satisfaz a comparação. `app/core/tests/test_smoke_chromium.py:194–196`.

**Bloqueia:** permanece a substituição do erro esperado por outro erro que contenha os mesmos trechos.

**Menor correção:** conferir origem, mensagem e localização individualmente, vinculando os três erros da troca ao pedido esperado.

## Pontos fechados e conferência da escala

### B1 — As três portas foram migradas

A migração está fechada para as três portas identificadas. O122, Folga e Wizard usam a porta comum. `app/escala/tests/test_o122_etapa2_clique.py:185–188`; `app/escala/tests/test_smoke_clique_folga_calendario.py:203–215`; `app/escala/tests/test_smoke_clique_wizard_preview.py:131–132`.

A fiscalização da classe de lançamentos ainda tem a brecha B2.

**Asserções dos três testes de escala, comparadas ao diff fornecido:** [nao verificado]

| Teste | Resultado | [nao verificado]
|---|---|
| O122 | Conserva as seis comparações de grupos, pessoas, recarga, pedidos e ausência de painel. A lista de pedidos do cenário `antes-do-settle` continua fotografada, e a observação zero deixa de capturar pedido inesperado posterior ao registro. `app/escala/tests/test_o122_etapa2_clique.py:57–65,106,128,187,194–228`. |
| Folga | Conserva POST, primeiro modal, segundo modal, grades visíveis, repetição, cancelamento, validação, persistência e modo semana/dia. Nos positivos com observação zero, o último POST pode ser lido antes de outro envio tardio. Nos negativos, a janela foi reduzida. `app/escala/tests/test_smoke_clique_folga_calendario.py:62–97,215–219,270–302,314–406,423–441`. |
| Wizard | Conserva rota, cabeçalho HTMX, folga de quarta, ausência de folga, apelido, banco e horários/pausa. A expressão `posts[-1]` passa a selecionar o primeiro preview que encerra a sonda, podendo perder um preview posterior. Isso afrouxa todas as comparações dependentes desse último POST. `app/escala/tests/test_smoke_clique_wizard_preview.py:61–71,132,179–183,192–239`. |

Nenhuma remoção textual de asserção de negócio foi identificada no x_4 desses três arquivos. As perdas são temporais, enquadradas em B5.

### B8 — Resposta retida encobrindo falha do navegador

**Fechado para a classe da inversão identificada.** `resultado.result()` agora precede a asserção sobre respostas retidas. `app/core/tests/navegador_com_portas.py:177–179`.

O teste específico ganhou prova e o mutante caiu. `app/core/tests/test_smoke_resolver_portas.py:94–99`; `x_7_provas.txt:13`.

## Conferência do encerramento e regressões

- **Espera indefinida:** a espera por sinal ou resposta CDP continua limitada externamente. O driver DOM isolado não possui relógio próprio de término. `app/core/tests/smoke_feriado_chromium.js:349–355`; `app/core/tests/smoke_processo.py:54–77`.
- **Publicação dupla:** a guarda `encerrando` é colocada antes da publicação e da rejeição dos comandos pendentes. `app/core/tests/smoke_feriado_chromium.js:55–69`. Não identifiquei caminho de dupla publicação no driver.
- **Documento errado e sinal perdido:** permanecem os caminhos de B3.
- **Processo prematuramente encerrado ou saída inválida:** continuam derrubando a porta. `app/core/tests/smoke_feriado_chromium.js:166–169`; `app/core/tests/test_smoke_chromium.py:178–183`.
- **Resultado de execução anterior:** perfil temporário, lançamento e stdout continuam próprios por chamada. `app/core/tests/test_smoke_chromium.py:169–177`.
- **Regressão desta volta:** perda da janela depois da primeira leitura pendente e dependência nova da ordem dos eventos de contexto principal, conforme B3.

## Fila

### B6 — Desenho intermediário da lista

O motivo é verdadeiro quanto ao desenho atual. `desenhar` limpa e constrói a lista sincronamente dentro da mesma chamada, após a resposta. `app/templates/core/_copiloto.html:361–364,478–495`.

Cancelar e Feita ainda encerram o observador na primeira mutação. A vulnerabilidade concreta atual é a mensagem de falha aceita por Cancelar, já abrangida por B4. `app/pautas/tests/test_smoke_clique_pauta_cancelar.py:77–86`; `app/pautas/tests/test_smoke_clique_pauta_feita.py:79–90`.

**Destino:** teste de conclusão da carga e identidade da pauta. Regressão adicional demonstrada [nao verificado]. [nao verificado]

### B8 — Lançamento tardio

É verdadeiro que o helper pode devolver o prazo com a construção ainda bloqueada. A thread daemon permanece responsável pelo lançamento e recolhimento eventual. `app/core/tests/smoke_processo.py:23–34,130–148`; `app/core/tests/test_smoke_feriado_chromium_encerramento.py:25–54`.

O perfil temporário pode ser removido antes de o construtor terminar. `app/core/tests/test_smoke_chromium.py:169–177`. Processo sobrevivente, perfil efetivamente recriado ou regressão frente à árvore anterior à obra [nao verificado].

**Destino:** dono do helper de processos. Vincular a duração do perfil ao lançamento tardio e provar o recolhimento.

### F1 — Prazos curtos

Continuam as esperas internas de confirmação, tipo de ausência e Supervisores. `app/core/tests/test_smoke_clique_excluir_feriado.py:61–68`; `app/ponto/tests/test_smoke_clique_tipo_ausencia.py:63–65`; `app/core/tests/test_smoke_supervisao_campo.py:46–52`.

**Destino:** construtores respectivos.

### F2 — JavaScript fora do selo

Permanece explicitamente fora do censo, que seleciona arquivos Python. `app/core/tests/test_selo_smoke_processo.py:1–2,1472–1482`.

**Destino:** ampliar o selo para JavaScript.

### F3 — Troca de plantão

Ainda falta a prova de respostas invertidas e acessibilidade registrada na primeira leitura. `app/ponto/tests/test_o10d_troca_no_navegador.py:121–137`; `app/ponto/views_troca_de_plantao.py:98–100`.

**Destino:** bateria da troca.

### F4 — Comentários antigos

Persistem referências ao orçamento virtual. `app/core/tests/test_hx_nao_se_captura_no_load.py:126`; `app/colaboradores/tests/test_ui_vinculo_mostra_calendario.py:353`.

**Destino:** manutenção dos testes. [nao verificado]

### F5 — Limite da certificação e declarações de x_3

O x_3 excede o que o código confirma nos seguintes pontos:

- D-1, maior atraso de 250 ms, conforme B5.
- D-4, condição compartilhada de conclusão, devido à ausência de nó durante carregamento, conforme B3.
- D-6, identidade dos erros, conforme B7.
- E-4, observação reservada aos cenários de ausência de envio, devido ao Wizard e à seleção temporal do último POST, conforme B5.
- E-5, resolução de comandos e apelidos, restrita às formas enumeradas em B2.

O dado fornecido registra cinco grupos de testes verdes e 14 execuções de mutantes com quedas. `x_7_provas.txt:2–20`. A suíte inteira está expressamente reservada ao comboio. `x_7_provas.txt:21–22`. [nao verificado]

**Destino:** Code, após o conserto. Os riscos para a suíte são perda de binding, expiração após documento pendente e leituras antecipadas descritas em B3 e B5. Resultado integral, medida_pista, ganho líquido, identidade Git da cópia e execução dos novos contraexemplos [nao verificado]. [nao verificado]

## 27/12 08:58 · sessao a0c4593b2563 · PAINEL-APROVA-COM-CONFIRMACAO · construtor · origem=Code

RESUMO: verde | proximo: Code certificar RED-CERTO, mutantes e suite | onde: app/ponto/views.py:2805

### Decisões

- **D-1.** Painel e Resolver enviam o motivo exibido. A porta exige igualdade com o motivo relido sob trava. `app/templates/ponto/partials/painel_ausencia.html:327`, `app/chamados/services/resolver_caso.py:187`, `app/ponto/views.py:2804-2807`.
- **D-2.** `motivo_aprovacao_intervalo` reúne os motivos distintos da raiz e das filhas abertas com documento próprio. Preserva a confirmação individual quando o POST aponta diretamente para uma filha sem documento. `app/ponto/services/ausencia.py:964-968`.
- **D-3.** A trilha registra o motivo efetivamente confirmado. O campo `descricao` é `TextField`, comportando o texto integral. `app/ponto/views.py:2829-2832`, `app/core/models.py:299`.
- **D-4.** O painel consulta o motivo somente quando existe possibilidade de aprovação e permissão de decisão. `app/ponto/views.py:2100`.
- **D-5.** O formulário exige que a raiz também esteja aguardando decisão. `app/templates/ponto/partials/painel_ausencia.html:320-322`.

### RED previsto na BASE

| Caso | Asserção que deve cair |
|---|---|
| Painel, motivo trocado | Recusa com motivo atual. `app/ponto/tests/test_painel_aprova_com_confirmacao.py:114` |
| Resolver, motivo trocado | Retorno `('erro', motivo)`. `app/chamados/tests/test_resolver_decide.py:817` |
| Confirmação dos dois motivos | Campo igual ao motivo exibido. `app/ponto/tests/test_painel_aprova_com_confirmacao.py:81` |
| Filha com documento próprio | Recusa com os motivos do intervalo. `app/ponto/tests/test_painel_aprova_com_confirmacao.py:131` |
| Filha com documento próprio na Resolver | Aviso igual ao motivo da filha. `app/chamados/tests/test_resolver_decide.py:827` |
| Documento chega antes do clique | Ausência de trilha de confirmação. `app/ponto/tests/test_painel_aprova_com_confirmacao.py:119` |
| Confirmação legada `1` | Recusa no segundo subcaso. `app/ponto/tests/test_painel_aprova_com_confirmacao.py:129-131` |
| Leitor sem decisão | `gate.assert_not_called()`. `app/ponto/tests/test_painel_aprova_com_confirmacao.py:150` |
| Raiz sem possibilidade de aprovação | Ausência do formulário. `app/ponto/tests/test_painel_aprova_com_confirmacao.py:148` |

### Defeitos a plantar

Cada mutação abaixo é independente.

| Defeito e local | Trecho atual | Substituir por | Asserção que deve derrubar |
|---|---|---|---|
| M1 — Aceitar motivo diferente. `app/ponto/views.py:2805` | `request.POST.get('confirmar_desconto') == motivo` | `bool(request.POST.get('confirmar_desconto'))` | Painel:114,131 e Resolver:817 |
| M2 — Campo legado no painel. `app/templates/ponto/partials/painel_ausencia.html:327` | `value="{{ aviso_aprovacao }}"` | `value="1"` | Painel:80 |
| M3 — Campo legado na Resolver. `app/chamados/services/resolver_caso.py:187` | `{'confirmar_desconto': msg}` | `{'confirmar_desconto': '1'}` | Resolver:796 |
| M4 — Ignorar filhas com documento. `app/ponto/services/ausencia.py:967` | `linhas.extend(raiz.dias_relacionados.filter(status__in=ABERTAS, documento__isnull=False).exclude(documento='').order_by('pk'))` | `linhas.extend([])` | Painel:131 e Resolver:827 |
| M5 — Considerar somente o primeiro motivo. `app/ponto/services/ausencia.py:968` | `return ' '.join(dict.fromkeys(msg for _, msg in map(gate_aprovacao_ausencia, linhas) if msg))` | `return next((msg for _, msg in map(gate_aprovacao_ausencia, linhas) if msg), '')` | Painel:131 |
| M6 — Trilha falsa. `app/ponto/views.py:2832` | `f'Confirmado pelo DP: {motivo}'` | `'Aprovada como %s APESAR do anexo (confirmado pelo DP)' % a.tipo` | Painel:85 |
| M7 — Trilha quando a aprovação se tornou direta. `app/ponto/views.py:2829` | `if confirmado:` | `if request.POST.get('confirmar_desconto'):` | Painel:119 |
| M8 — Consulta incondicional. `app/ponto/views.py:2100` | `motivo_aprovacao_intervalo(raiz) if a.pode_aprovar and raiz.pode_aprovar and pode_decidir_ausencias(request.user) else ''` | `motivo_aprovacao_intervalo(raiz)` | Painel:150 |
| M9 — Botão somente pelo estado da filha. `app/templates/ponto/partials/painel_ausencia.html:322` | `{% if a.pode_aprovar and raiz.pode_aprovar %}` | `{% if a.pode_aprovar %}` | Painel:148 |

Referências da última coluna:

- **Painel** — `app/ponto/tests/test_painel_aprova_com_confirmacao.py`.
- **Resolver** — `app/chamados/tests/test_resolver_decide.py`.

### Conferência

- Os testes existentes passaram a enviar o motivo da porta. No C13, o alvo recebeu documento próprio para exercitar uma confirmação real, mantendo as verificações de estado, push, FCM e auditoria. `app/ponto/tests/test_lost_update_ausencia_c13.py:44-83`, `app/ponto/tests/test_lost_update_ausencia_c15.py:36,101`, `app/ponto/tests/test_lost_update_ausencia_c16.py:76`, `app/core/tests/test_painel_campo.py:352`.
- A aprovação em lote conserva a chamada sem confirmação. `app/ponto/views.py:2390-2391`.

**Diff medido**

| Grupo | Adições | Remoções | Total | Teto |
|---|---:|---:|---:|---:|
| Produção | 20 | 15 | 35 | 35 |
| Testes | 119 | 11 | 130 | 130 | [nao verificado]
| Total | 139 | 26 | 165 | 165 |

`git diff --check` e análise AST dos nove arquivos Python concluídos. HEAD permanece na BASE `b359bf3d0916ec4f68d46ba99cccf978e8795110`.

**[nao verificado]** RED executado na BASE, execução dos mutantes, suíte, comportamento em produção e contagem SQL. A certificação cabe ao Code e ao opus verificador. [nao verificado]

LEI-AKITA: origem=app/ponto/services/ausencia.py:964, testemunha=gate_aprovacao_ausencia, RED=app/ponto/tests/test_painel_aprova_com_confirmacao.py:96 e app/chamados/tests/test_resolver_decide.py:806, quem-mais-le=painel/Resolver/porta individual, juizes novos=0, padrao=Single Source of Truth.

## 27/12 08:57 · sessao 13f01899a7af · GESTAO-DE-CAMPO-PAGINA-UNICA · verificador · origem=Code

RESUMO: bloqueia 2 | fila 1 | commit 8afd8c763f1b8c265ec69b42cdf86f8d715abfd9 | proximo: devolver ao Ronald, teto de voltas atingido | onde: app/templates/colaboradores/partials/_gaveta_posto_script.html:146

## BLOQUEIOS

**B5 — O Histórico ainda pode atravessar uma gravação. Mesma classe de B4.**

- Abra um posto pela Gestão de campo, troque seu supervisor e retenha o POST antes do commit. Feche a gaveta, abra o Histórico e deixe o POST concluir. O Histórico permanece com a contagem de atividades anterior à gravação. [nao verificado]
- A gravação da gaveta trava somente seu botão. Ao terminar, dispara `postos:mudaram`, que substitui exclusivamente a unidade da página. `app/templates/colaboradores/partials/_gaveta_posto_script.html:146-167,215-265`, `app/templates/core/partials/_supervisores_script.html:495-501`.
- A atividade gravada pertence ao Histórico. `app/core/atos_de_gestao.py:365,621-633`.
- RED: ampliar `test_historico_espera_a_gravacao_e_a_releitura_mesmo_quando_falha` para exigir o mesmo comportamento durante uma gravação originada na gaveta. `app/core/tests/test_smoke_supervisao_campo.py:792`.

**B6 — A busca pendente da gaveta pode executar sobre o Histórico.**

- Abra um posto, entre em Adicionar, digite na busca, feche a gaveta e abra Histórico antes dos 250 ms. O temporizador sobrevive e `buscar()` tenta executar `querySelector` sobre uma raiz nula.
- O fechamento não cancela o temporizador. A abertura do Histórico substitui imediatamente o corpo da gaveta. `app/templates/colaboradores/partials/_gaveta_posto_script.html:70-74,262-265,291-295`, `app/templates/core/_drawer_generico.html:23-24`.
- RED: ampliar `test_a_pressa_nao_troca_a_lista_nem_a_gaveta_e_grava_uma_vez` com essa sequência, exigindo zero erros no console. `app/core/tests/test_smoke_gaveta_do_posto.py:276`.

## FILA

- **F2 residual — Cadastro de usuários/RBAC.** O perfil legado `dp_rh` pode descrever uma conta staff sem permissões efetivas. `app/colaboradores/mixins.py:169-172,315-325`.

## RESPOSTAS

**1.** B3 está curado na classe dos controladores da unidade. B4 está curado para gravações iniciadas pelos quadros, mas permanece em B5. O botão antigo pode ainda sobreviver no corpo da gaveta recolhida, conforme a questão 4. `app/templates/core/painel_campo.html:15-29`, `app/templates/core/partials/_supervisores_script.html:161-220`, `app/templates/core/_drawer_generico.html:88-93`.

**2.** Fora da unidade ficam título, Voltar, aviso, Desfazer, controladores e abertura inicial do Histórico. Os primeiros dependem do endereço; aviso e Desfazer acompanham o resultado da gravação; a abertura inicial executa uma vez. O conteúdo efetivo da gaveta, incluindo título, lista, detalhe, filtros e PDF, pode envelhecer em B5. `app/templates/core/painel_campo.html:7-29`, `app/templates/core/partials/_supervisores_script.html:140-148,190-195`, `app/templates/core/partials/_painel_campo_dia.html:2-12`.
- Casca web: navegação, badges de chamados e pautas, IA, conta, rodapé, diálogos e mensagens. Casca app: mensagens, rodapé, diálogos e gaveta. Os badges e menus podem envelhecer por alterações externas; efeito específico das gravações de campo sobre eles [nao verificado]. `app/templates/base.html:113-332,338-418`, `app/templates/base_app.html:89-155`.

**3.** Escolha válida, lado, praça, Com gente, marcações válidas, destino, praças abertas, buscas, criação e quatro rolagens internas são restaurados. Foco e seleção de texto também, quando o controle continua disponível. `app/templates/core/partials/_supervisores_script.html:223-309`.
- Perdem-se a troca de conta ainda sem confirmação, a criação cuja conta deixou de estar livre e a escolha cujo supervisor desapareceu. Essas perdas já ocorriam na substituição regional anterior. A busca pendente é reiniciada. O arrasto mantém referências aos nós antigos, sem restauração explícita; comportamento do gesto real [nao verificado]. `app/templates/core/partials/_supervisores_script.html:234-266,441-492`, `app/core/tests/test_smoke_supervisao_campo.py:1020-1027`, anexo x_5.

**4.** A unidade tem `display:contents`, recebe `inert` e contém barra e quadros. O teste cobra ancestral inerte e impedimento de clique por `elementFromPoint` nas duas cascas. Teclado real e leitor de tela [nao verificado]. `app/templates/core/partials/_supervisores_quadros.html:7`, `app/core/tests/test_smoke_supervisao_campo.py:792-881`.
- Aviso permanece acessível e Desfazer reaparece quando há ato. A gaveta recolhida conserva seus controles no DOM, apenas deslocados por `transform`. Sua indisponibilidade pelo teclado durante a gravação [nao verificado]. `app/templates/core/partials/_supervisores_script.html:140-148,163-195`, `app/templates/core/_drawer_generico.html:88-93`.

**5.** O `finally` libera a unidade após sucesso, recusa, sessão expirada, erro HTTP, prazo vencido e resposta sem unidade. Leituras sobrepostas compartilham a promessa resolvida ou recusada pela última resposta. Cada pedido tem prazo de 60 segundos. Não identifiquei caminho permanente de bloqueio nessas condições. `app/templates/core/partials/_supervisores_script.html:150-220`.

**6.** O script carregado sem permissão registra funções e ouvintes, sem consultar dados na inicialização. A porta da gaveta continua exigindo `ver_postos` e `ver_cadastro`. A outra inclusão é o cadastro de Postos, cujo ramo de atualização por células permanece. `app/templates/colaboradores/partials/_gaveta_posto_script.html:6-37,240-303`, `app/colaboradores/views.py:707-713`, `app/templates/colaboradores/postos.html:61`. Console inicial real [nao verificado].

**7.** Clique, mudança, digitação, teclado e arrasto dos quadros são delegados à unidade. Desfazer tem ouvinte próprio; `postos:mudaram` permanece no documento. Gaveta e Histórico conservam seus próprios controladores. Nenhum leitor externo removido foi encontrado. `app/templates/core/partials/_supervisores_script.html:359-519`, `app/templates/colaboradores/partials/_gaveta_posto_script.html:262-303`, `app/templates/core/partials/_painel_campo_historico.html:2-14`.

**8.** `data-regiao` saiu; `data-molde-postos` alimenta repartição e Exclusão; `data-lista` identifica rolagens e busca de pessoas; `data-barra-campo` identifica o foco; `data-postos` identifica as duas listas; `data-total-postos` governa a disponibilidade do destino. Todos os leitores encontrados acompanharam. `app/templates/core/partials/_supervisores_script.html:22,65,117,125,230-283,327,347,366,445-460`.
- Os leitores de teste acompanham os novos marcadores. Busca e contadores de Postos usam atributos do molde; exportação do Histórico usa sua própria leitura. `app/core/tests/test_smoke_supervisao_campo.py:63-67,667,901,1090-1099`, `app/core/tests/test_painel_campo_postos.py:154-169`, `app/core/views_painel_campo.py:167`.

**9.** As conclusões do laudo anterior sobre perfil e permissão permanecem. A elegibilidade continua derivada de `contas_de_gestao`, a autorização de `tem_acao` e o perfil apresentado da leitura compartilhada de competências. `app/colaboradores/services/estrutura.py:328-367`, `app/colaboradores/mixins.py:110-172,315-325`, `app/core/views_supervisao_campo.py:52-65`.

**10.** `data-conta` ainda tem dois usos: PK da conta na linha do supervisor e marcador do texto da conta no detalhe do Histórico. Os leitores estão restritos aos respectivos componentes. `app/templates/core/partials/_supervisores_linha.html:2`, `app/templates/core/partials/_painel_campo_dia.html:11`, `app/core/tests/test_smoke_painel_campo.py:94-97`.
- Os demais escritores são os templates de quadros, linha e molde; o navegador escreve seleção, filtros, marcações, destino e identificador do ato. Seus leitores compartilham os respectivos significados. `app/templates/core/partials/_supervisores_quadros.html:21-86`, `app/templates/core/partials/_supervisores_script.html:29-148,223-309,340-460`.

**11.** Os testes de substituição, foco, rolagem positiva, destino e colisão de atributos fazem afirmações concretas. Faltam os adversariais B5/B6. O comparador de HTML exclui toda a casca, a gaveta, o aviso e a abertura inicial do Histórico, pois acessa somente `main` e usa `aba=supervisores`. `app/core/tests/test_smoke_supervisao_campo.py:927-1099`, `app/core/tests/test_painel_campo_postos.py:23-63,199-225`.
- **x_11:** afrouxou a medição direta do endereço antigo do Histórico, passando de geometria para presença da classe. A regra de produção permanece, com a mesma classe, template e CSS. O caso inteiro mede ausência de rolagem horizontal com Histórico aberto nas duas larguras e cascas. `app/core/tests/test_largura_cheia_campo_resolver.py:45-81`, `app/templates/core/painel_campo.html:6`, `app/static/css/hasner-ponto.css:292-293`, `app/core/tests/test_smoke_supervisao_campo.py:758-790`.

**12.** Sim. A trava permanece até o encerramento da transação externa. Os três chamadores estão protegidos por `atomic`: `_executar_supervisao`, `desligar_conta` e `_excluir` pela porta `gravar`. Uma falha SQL propaga e provoca rollback; a recusa de negócio conserva a resposta 409. O teste novo exige expressamente a duração da trava e `savepoint=False`. `app/colaboradores/services/estrutura.py:192,219,369-388,437-450`, `app/core/views_supervisao_campo.py:235,257-261`, `app/colaboradores/tests/test_ligacao_conta.py:248-271`.

**13.** B5, **sim**. B1 dizia que “a releitura conserva o seletor antigo”; B4, que o supervisor “permanece ausente do Histórico aberto”. B5 reproduz a mesma fronteira incompleta por outra porta de gravação. `x_3b_decisao_do_laco.md:5-6`, `x_3_o_laudo_anterior.md:9`, `app/templates/core/partials/_supervisores_script.html:495-501`.
- B6, **não**. B3 registrava um botão novo sem controlador. B6 é um temporizador associado a conteúdo já substituído. `x_3_o_laudo_anterior.md:5`, `app/templates/colaboradores/partials/_gaveta_posto_script.html:70-74,291-295`.

## NAO VERIFICADO

- Identidade Git e comparação independente da junção com `33c626ad4`: a cópia não contém `.git`. Os anexos x_7, x_8 e x_9 também não chegaram completos. Na árvore disponível, conferi a classe de largura inteira e as declarações específicas dos erros esperados. `app/templates/core/painel_campo.html:6`, `app/core/tests/test_smoke_supervisao_campo.py:1195-1199,1245,1309`.
- Reprodução executada dos REDs, certificação dos mutantes, tempos comparativos, contas livres por perfil em produção e suíte do comboio [nao verificado]. Esta leitura foi exclusivamente estática. [nao verificado]

## 27/12 08:53 · sessao 52ad49efc777 · CENTRAL-DE-ACAO-LISTA-F2 · verificador · origem=Code

RESUMO: bloqueia 1 | fila 4 | commit 19dc1f54fd29dcf5de833f40b9f2a1fba9f0d6cf | proximo: corrigir recortes cruzados de HE e devolver ao verificador | onde: app/chamados/services/lista_resolver_lavrada.py:246

## BLOQUEIO

**B1 — A cura cobre chamados, mas não a HE que muda de chave.**

- Publicar a lista integral com HE pendente na empresa A. Transferir a pessoa para B e relavrar os retratos das duas empresas, mantendo a HE pendente em B. A apuração seleciona colaboradores pela empresa atual. `app/colaboradores/views.py:1614-1653`, `app/ponto/management/commands/lavrar_he_pendente.py:21-38`, `app/ponto/services/he_pendente_lavrado.py:155-182`.
- Executar `reconstruir_lista_resolver --empresa A --apply`. A chave antiga sai e a nova não entra, deixando a pessoa sem aquele caso na projeção. `app/chamados/services/lista_resolver_lavrada.py:114-117,236-257`.
- Na ordem inversa, refazendo primeiro B, entra a chave nova e permanece a antiga, embora esta já tenha desaparecido da fonte viva. O controle integral permanece completo. `app/chamados/services/lista_resolver_lavrada.py:185-207,236-257`.
- O mesmo mecanismo vale para mudança de competência. Mudança de dia dentro da mesma competência é atendida pela substituição. `app/chamados/services/lista_resolver_lavrada.py:114-117,175-191`.
- **RED necessário:** publicar HE em A, transferir pela porta real, relavrar os retratos e refazer cada lado isoladamente. Exigir a conservação da pendência viva, retirada da chave obsoleta e preservação de duas chaves quando ambas continuam legitimamente vivas. Ampliar `app/chamados/tests/test_reconstruir_lista_resolver.py:314-383`.
- Bloqueia pela classe de perda ou duplicação de caso durante reconstrução parcial. `CLAUDE.md:166-170`. Reprodução deduzida do código, execução [nao verificado].

## FILA

1. **F2 — Comparação assimétrica.** Um chamado que entra no recorte aparece como faltante, embora já esteja gravado fora dele. Sua linha anterior só é incorporada depois da comparação, omitindo as divergências dos campos atualizados. `app/chamados/services/lista_resolver_lavrada.py:249-257`.
2. **F2 — Selo estrutural.** A matriz ainda aponta para a classe antiga de idempotência. As novas provas aparecem na nota, enquanto o selo automático verifica a existência do caminho declarado. `app/core/contratos_estruturais.py:505-509`, `app/core/tests/test_selo_contratos_estruturais.py:119-136`.
3. **F3 — Trava de sessão.** Tratar falha de aquisição/liberação e conexão reaproveitada antes do consumidor contínuo. O retorno do desbloqueio permanece ignorado. `app/chamados/services/lista_resolver_lavrada.py:28-38`.
4. **F4 — Chave visual da HE.** A fotografia e a gaveta ainda agrupam pela chave que contém somente o dia. `app/chamados/services/resolver.py:80-82`, `app/chamados/views_resolver.py:280-286,321-322`.

## CONFERÊNCIA

- **Chamados:** B1 anterior curado para empresa, competência e suas combinações. A PK estável permite atualizar inclusive quem saiu do recorte. Pessoa/chamado resolve alcances atuais e testemunhados pela projeção anterior. `app/chamados/services/lista_resolver_lavrada.py:41-70,236-257`.
- **Simulação:** permanece padrão, com transação `REPEATABLE READ, READ ONLY`. Chamado que sai do recorte passa a ser contado pelas divergências dos campos. `app/chamados/management/commands/reconstruir_lista_resolver.py:15-25`, `app/chamados/services/lista_resolver_lavrada.py:230-250`.
- **F3 e F4:** podem esperar suas respectivas fatias. O defeito de chave visual não interfere na identidade persistida. O comando manual usa processo dedicado e trava anterior à fotografia. `app/chamados/services/lista_resolver_lavrada.py:28-38,114-117,212-234`.
- **Banco:** os perfis SaaS, produção e desenvolvimento não configuram conexão persistente nem pool transacional. SaaS recebe host e porta pelo ambiente. Existência de pool externo em produção [nao verificado]. `app/config/settings/saas.py:83-93`, `app/config/settings/prod.py:9-17`, `app/config/settings/dev.py:7-15`.
- **Migration:** exclusivamente aditiva, dois modelos, referências escalares, restrições e índices próprios. `app/chamados/migrations/0063_lista_resolver.py:5-195`.
- **Escritor único:** publicação, exclusão e controle concentrados na porta, declarada para ambas as entidades. `app/chamados/services/lista_resolver_lavrada.py:175-207`, `app/core/portas.py:249-250`.
- **Esquema:** tabelas tenant, chave da trava derivada de `current_schema()` e controle único por tabela. Eventual colisão do hash causa ocupação indevida, sem misturar linhas. `app/config/settings/saas.py:34-51`, `app/chamados/services/lista_resolver_lavrada.py:20-38`, `app/chamados/migrations/0063_lista_resolver.py:83`.
- **Sigilo:** referências de resposta, ausência e pergunta; frases estruturadas; assunto e horário livre permanecem na origem. Isenções declaradas na sombra. `app/chamados/services/resolver_caso.py:130-180`, `bin/sombra_regras_pessoais.py:168-186`.
- **Tela:** conserva fonte viva, filtros, contadores, apresentação e enriquecimento da página. Nenhuma mudança de texto ou número identificada pela leitura. `app/chamados/services/resolver.py:120-168,199-229`, `app/chamados/views_resolver.py:251-286`.
- **Testes:** os novos REDs cobrem a saída do chamado por empresa e competência, retirada do morto e valores cadastrais independentes. A F2 anterior está coberta. `app/chamados/tests/test_reconstruir_lista_resolver.py:333-383`, `app/chamados/tests/test_lista_resolver_lavrada.py:92-103`.
- **Regra que pode desaparecer sem teste cair:** buscar a linha anterior do chamado que entra no recorte, evitando tentativa de inserção com chave existente. Falta o teste no sentido inverso da transferência. `app/chamados/services/lista_resolver_lavrada.py:253-256`, `app/chamados/tests/test_reconstruir_lista_resolver.py:314-383`.
- **Proibido:** nenhuma violação identificada no diff fornecido quanto a motor, folha, permissões, Central, miolo da gaveta, produtores de aviso ou agendamento. `app/docs/CORTES.md:2476-2489,2504-2507`, `app/config/crons.py:843-848`.

**[nao verificado]:** HEAD por metadados Git, execução dos REDs, 41 defeitos plantados, suíte do comboio, DDL aplicada, reversão, desempenho e igualdade em sombra ou produção. Leitura final do pouso ainda pendente. [nao verificado]

## 27/12 08:53 · sessao 28cd7627d6d3 · COPILOTO-CONVERSA-POR-SESSAO · verificador · origem=Code

RESUMO: bloqueia 3 | fila 4 | proximo: devolver ao construtor para volta 2 | onde: app/templates/core/_copiloto.html:157-162

## 1. As três curas da triagem

| Decisão | Veredito | O que sobra |
|---|---|---|
| C-7 | Curada na porta da mensageria | A marca vencida impede o repasse do histórico, mas permite processar a pergunta. `app/core/views_ia.py:931-949` |
| C-8 | Parcial | A invalidação depende do armazenamento e cobre somente respostas de `enviar()`. `app/templates/core/_copiloto.html:157-162,209-210,249-280` |
| C-9 | Parcial | A tela de entrada limpa as duas chaves quando seu script executa e o armazenamento está acessível. Existem transições de conta por outras portas. `app/templates/login.html:152`, `app/core/views.py:1241-1276` |

### B1 — A aba antiga ainda pode expor texto de outra conta

A autoridade observada por `conferir()` é o valor atualmente guardado no navegador. Uma alteração da sessão autenticada que preserve esse valor deixa as bolhas antigas visíveis. Também deixa passar o histórico antigo no POST até o core, embora C-7 impeça seu encaminhamento à mensageria. `app/templates/core/_copiloto.html:157-162,174-199`, `app/core/views_ia.py:936`

Existe entrada autenticada sem passagem pelo `login.html`, através da ponte WebView. Seu destino pode usar `base_app.html`, que fica fora da inclusão do copiloto. `app/core/views.py:1241-1276`, `app/comunicados/views.py:40-54`, `app/core/tests/test_selo_copiloto_so_na_casca_admin.py:35-40`

**Bloqueia por exposição residual e C-5 incompleto.** Reprodução dessa sequência no navegador de produção [nao verificado].

### B2 — Respostas pendentes do botão de validação escapam de C-8

`propor()` pode receber uma resposta depois de `conferir()` apagar o painel. Ela desenha novamente nomes de colaboradores, respostas, horários previstos e o botão de validação. A conclusão de `executarLote()` também desenha sem verificar a geração. `app/templates/core/_copiloto.html:249-280`

Esses dados têm produtor real na porta de proposta de lote. `app/chamados/views_cobrar.py:305-336`

**Bloqueia por exposição residual de texto e ação de outra sessão.** A porta de execução conserva seu RBAC. `app/chamados/views_cobrar.py:279-293`

### B3 — A própria invalidação pode destruir uma conversa válida

Uma tela de entrada produzida enquanto o navegador estava desautenticado pode executar seu script depois de outra aba estabelecer uma sessão e iniciar uma conversa. A limpeza é incondicional. O evento resultante apaga também as bolhas, o rascunho e invalida a resposta em andamento da sessão vigente. `app/core/views.py:49-79`, `app/templates/login.html:152`, `app/templates/core/_copiloto.html:157-162,209-210`

A perda do DOM e da resposta pendente é consequência da volta atual. **Bloqueia por regressão.** Reprodução com respostas HTTP deliberadamente fora de ordem [nao verificado].

## 2. A porta

A marca válida é o HMAC-SHA256 truncado a 32 caracteres hexadecimais, derivado da chave da sessão, do identificador do usuário e das permissões ordenadas. Superusuário usa `['*']`. `app/core/ia_acoes.py:72-78`

Considerando usuário autorizado, pergunta não vazia e chegada ao ramo da mensageria:

| Marca recebida | Histórico encaminhado | HTTP esperado |
|---|---|---|
| Igual à atual | Histórico saneado | 200 |
| Ausente | `[]` | 200 |
| Vazia | `[]` | 200 |
| De outra conta ou autorização anterior | `[]` | 200 |
| Com caractere não ASCII | `[]` | 200 esperado |
| Repetida no POST | Depende do último valor, segundo a semântica de `QueryDict.get()` | 200 esperado |
| Sessão sem chave | `[]`, inclusive se a marca recebida for vazia | 200 |

Fundamento da comparação e retorno em `app/core/views_ia.py:931-949`. Os casos Unicode e repetição dependem do comportamento da biblioteca Django, cuja implementação não está disponível na cópia [nao verificado]. Devem ser provados com POST real contendo Unicode e campos repetidos nas duas ordens.

Sem permissão para IA, a resposta é 403. Pergunta vazia recebe 400. A marca também não condiciona os caminhos de confirmação de proposta e intake anteriores à chamada da mensageria. `app/core/views_ia.py:882-930`

## 3. A aba antiga e a ordem dos eventos

| Ordem | Resultado pela leitura |
|---|---|
| A pergunta → B abre página administrativa → armazenamento muda → resposta de A chega | A resposta é descartada por `conferir()`. |
| A pergunta → resposta chega → B abre página | A resposta pode aparecer até a invalidação do armazenamento. |
| A pergunta → conta muda por porta que não limpa armazenamento → resposta chega | A resposta continua aparecendo na aba antiga. |
| A pergunta → logout → tela de entrada executa → resposta chega | Limpa a aba antiga e descarta a resposta. |
| A pergunta → logout sem execução da tela de entrada → resposta chega | A invalidação pelo armazenamento pode não ocorrer. |

Essas ordens decorrem de `app/templates/core/_copiloto.html:157-162,190-211`, `app/core/views.py:82-87`, `app/templates/login.html:152`.

Há outro detalhe. Após a invalidação, `marcaVista` assume a marca encontrada, mesmo quando é diferente da marca fixa do HTML antigo. A aba continua utilizável. O teste exige expressamente que ela desenhe uma nova pergunta e resposta depois da troca. `app/templates/core/_copiloto.html:156-160,190-211`, `app/core/tests/test_copiloto_conversa_por_sessao.py:99-118`

A navegação pelo botão Voltar tem duas proteções existentes:

- O middleware de produção impede cache HTTP do HTML. `app/core/middleware.py:202-213`, `app/config/settings/saas.py:72`
- O PWA pede recarga ao restaurar documento do BFCache. `app/static/pwa.js:430-431`

O copiloto não limpa diretamente o DOM no `pageshow`. A possibilidade de o documento restaurado aparecer antes da recarga e a ordem de entrega dos eventos precisam de prova em navegador real [nao verificado]. `app/templates/core/_copiloto.html:157-162`

## 4. Tela de entrada sem saída voluntária

A tela pode aparecer por:

- Expiração da sessão de 18 horas. `app/config/settings/saas.py:108`
- Segundo login do mesmo staff, que invalida sessões anteriores. `app/core/signals.py:46-53`, `app/core/views.py:29-42`
- Invalidação de sessão após alteração de senha. `app/core/credenciais.py:207-215`
- Tentativa de autenticação malsucedida. `app/core/views.py:75-79`

Abrir `/login/` com sessão autenticada normalmente redireciona ao dashboard. `app/core/views.py:49-50`

Quando a tela efetivamente executa, perdem-se o histórico persistido, o estado aberto do painel e, nas abas que observarem a remoção, as bolhas, o rascunho e respostas pendentes. `app/templates/login.html:152`, `app/templates/core/_copiloto.html:157-162,209-210`

## 5. Duas abas da mesma conta

Em condições normais, mesma sessão e mesmas permissões produzem a mesma marca. Uma gravação comum de uma aba não invalida a outra. `app/core/ia_acoes.py:74-78`, `app/templates/core/_copiloto.html:157-167`

Há três ressalvas:

- A recuperação do armazenamento pode mudar `marcaVista` de `undefined` ou `null` para a própria marca da página. Isso pode apagar uma conversa e descartar uma resposta da mesma sessão. Integra B3. `app/templates/core/_copiloto.html:139-159,209`
- Encerrar pelo ícone grava uma lista vazia com a mesma marca. Outra aba mantém seu DOM e pode guardar posteriormente uma resposta que estava pendente. `app/templates/core/_copiloto.html:157-173,209,219-223`
- Leitura, acréscimo e gravação são operações separadas. Escritas concorrentes podem sobrescrever mensagens. A reprodução entre processos reais do navegador [nao verificado]. `app/templates/core/_copiloto.html:163-167`

## 6. Navegador que bloqueia o armazenamento

A conversa visível continua funcionando. A pergunta e a marca do HTML vão no POST, acompanhadas de `historico: []` quando a leitura está bloqueada. `app/templates/core/_copiloto.html:139-147,178-210`

As respostas continuam sendo desenhadas porque `conferir()` ignora o resultado `undefined` da leitura. Essa escolha preserva o funcionamento local, mas também impede detectar uma troca de conta pelo armazenamento bloqueado. `app/templates/core/_copiloto.html:146,158-159,209-210`

O teste confirma apenas a exibição da pergunta e da resposta nesse cenário. Não confere os campos postados nem a recuperação posterior do armazenamento. `app/core/tests/test_copiloto_conversa_por_sessao.py:117-118`

## 7. Censo da árvore

| Elemento | Escritores e leitores |
|---|---|
| Marca | Origem em `app/core/ia_acoes.py:72-78`. Leitura pelo contexto em `app/core/context_processors_ia.py:33` e pela porta em `app/core/views_ia.py:931-936`. |
| Marca no navegador | Recebida no HTML, comparada na leitura, persistida no objeto e enviada no POST. `app/templates/core/_copiloto.html:138-149,195` |
| `hxIaFio` | `gravar()`, inicialização, `guardar()`, `limpar()`, `ler()`, `conferir()`, `restaurar()` e `enviar()`. `app/templates/core/_copiloto.html:138-199` |
| `hxIaAberto` | Inicialização, encerramento, abertura, restauração e X. `app/templates/core/_copiloto.html:150-152,170-171,213-229` |
| Remoção das duas chaves | `app/templates/login.html:152` |
| Plantio e leitura nos testes | `app/core/tests/test_copiloto_conversa_por_sessao.py:37-42,90-118,145-162` |

A busca na árvore inteira não encontrou outro consumidor nominal dessas chaves.

O formato é compartilhado, mas o significado diverge. No servidor, a marca representa a sessão e autorização vigentes. Na aba, `marcaVista` representa a última marca observada no armazenamento, independentemente da validade do documento. Essa diferença funda B1. `app/core/ia_acoes.py:72-78`, `app/templates/core/_copiloto.html:138,156-162`

## 8. Consultas ao banco

Nenhuma consulta tambahanal foi identificada pela leitura.

- Usuário comum autorizado já passa por `get_all_permissions()` antes da derivação. `app/colaboradores/mixins.py:322-332`, `app/core/context_processors_ia.py:32-33`
- Superusuário dispensa a lista de permissões. `app/core/ia_acoes.py:77`
- Anônimo, inativo e usuário sem permissão dispensam a derivação no contexto. `app/colaboradores/mixins.py:327-328`, `app/core/context_processors_ia.py:32-33`

O teste compara consultas de três tipos de conta no context processor. A medição individual em todas as páginas e na rota POST permanece [nao verificado]. `app/core/tests/test_copiloto_conversa_por_sessao.py:170-182`

## 9. Provas de x_7

Os sete mutantes têm asserções capazes de detectar especificamente o defeito anunciado.

| Mutante | O que a asserção detecta |
|---|---|
| V1 | Histórico de marca incompatível chega ao serviço. `app/core/tests/test_copiloto_conversa_por_sessao.py:136-141` |
| V2 | Marca vazia aceita quando a derivação devolve vazio. `app/core/tests/test_copiloto_conversa_por_sessao.py:142-143` |
| V3 | Campo `marca` ausente no envio. `app/core/tests/test_copiloto_conversa_por_sessao.py:100-101` |
| V4 | DOM e rascunho sobrevivem ao evento de armazenamento. `app/core/tests/test_copiloto_conversa_por_sessao.py:111-116` |
| V5 | Resposta atrasada reaparece após invalidação. `app/core/tests/test_copiloto_conversa_por_sessao.py:102,112-113` |
| V6 | Chaves sobrevivem à execução da tela de entrada. `app/core/tests/test_copiloto_conversa_por_sessao.py:153-154` |
| V7 | Uma chave alheia também é apagada. `app/core/tests/test_copiloto_conversa_por_sessao.py:152-154` |

O anexo x_7 registra os sete mutantes derrotados e 297 testes dos dois recortes aprovados. Os patches efetivamente plantados e a asserção exata de cada falha [nao verificado]. `x_7_provas.txt:1-10` [nao verificado]

**Lacunas que importam nesta volta:**

- Troca de conta sem execução da tela de entrada ou de outra página com copiloto.
- Respostas pendentes de `propor()` e `executarLote()`.
- Tela de entrada atrasada.
- BFCache, Voltar e eventos de armazenamento fora de ordem.
- Marca Unicode, repetida e ausência real de chave da sessão.
- Duas abas simultâneas da mesma sessão e recuperação do armazenamento.

O simulador usa eventos disparados manualmente e `fetch` que sempre responde com sucesso. `app/core/tests/test_copiloto_conversa_por_sessao.py:17-42,109-118,142-155`

**Suite inteira:** permanece pendente. Os testes vizinhos de saneamento chamam `_fio_do_pedido()` diretamente. O smoke Chromium existente verifica pergunta, resposta e preservação do próximo rascunho durante espera, sem provocar troca de sessão. `app/core/tests/test_ia_painel.py:92-115`, `app/core/tests/test_smoke_clique_ia_perguntar.py:192-240`

A leitura sugere que os cenários de regressão em B2 e B3 precisam de RED específico. Falha determinada da suite inteira [nao verificado]. [nao verificado]

## 10. RECUSA-DO-ADMIN-DIZ-O-QUE-FAZER

**Continua bloqueada.**

O caminho normal de restauração entre páginas de contas diferentes e o encaminhamento à mensageria com marca anterior foram fechados. `app/templates/core/_copiloto.html:139-152,174-176`, `app/core/views_ia.py:931-936`

Ainda é possível conservar no DOM antigo os fatos administrativos da conversa sem que o armazenamento observe a mudança de conta. É precisamente o caminho que permitiria visualizar número, período e situação da ausência. `app/templates/core/_copiloto.html:157-162,178-188`, `app/docs/BACKLOG.md:833`

A sonda informa 21 entre 2.481 pares compartilhados e um entre quatro pares usuários do copiloto. Trocas reais no mesmo navegador e exposições consumadas [nao verificado]. `x_5_medida.txt:1-6`

## 11. Mão dupla de x_3

- **C-7:** a derivação única está confirmada. `app/core/ia_acoes.py:72-78`
- **C-8:** a alegação de invalidação das respostas pendentes excede o código entregue. `app/templates/core/_copiloto.html:209-210,249-280`
- **C-9:** a limpeza exclusiva das duas chaves está confirmada no script da tela de entrada. A cobertura de todas as transições de sessão permanece incompleta. `app/templates/login.html:152`, `app/core/views.py:1241-1276`
- **C-10:** o reaproveitamento das permissões está sustentado pelo código e tem teste específico. `app/colaboradores/mixins.py:322-332`, `app/core/tests/test_copiloto_conversa_por_sessao.py:170-182`

Não encontrei segundo juiz de RBAC ou de ausência. O juiz de permissão continua sendo `tem_acao()`. Há duas avaliações de validade com informações distintas, a do armazenamento e a do servidor. `app/core/ia_acoes.py:66-78`, `app/templates/core/_copiloto.html:157-162`, `app/core/views_ia.py:936`

O recuo está explícito nos testes. A aba invalidada pode continuar perguntando e desenhando respostas. A porta descarta seletivamente o histórico. `app/core/tests/test_copiloto_conversa_por_sessao.py:105-106,114,132-140`

O arquivo novo de testes tem 182 linhas, acima do teto original de 130. O teto revisto e a autorização literal da ampliação para seis arquivos [nao verificado]. `app/core/tests/test_copiloto_conversa_por_sessao.py:182`, `x_1_contrato.md:4-5`

## Fila — 4 itens

| Item | Destino |
|---|---|
| F1 — Comunicação da perda de continuidade, incluindo armazenamento indisponível | Manual do copiloto. `app/templates/core/_copiloto.html:139-152` |
| F2 — Autorização de leitura por ferramenta | IA-DOMINIO-POR-FERRAMENTA. `app/docs/BACKLOG.md:832` |
| F3 — Inicialização de documento antigo sobrescreve armazenamento corrente | Manter o encaminhamento da triagem para concorrência de páginas. `app/templates/core/_copiloto.html:149-152` |
| F4 — Encerramento e escritas concorrentes entre abas da mesma marca | Continuidade do copiloto entre abas. `app/templates/core/_copiloto.html:163-173,209` |

A cópia fornecida não contém metadados Git acessíveis. Identidade independente com o hash, comparação Git contra a base e contagem efetiva do diff [nao verificado].

**LEI-AKITA:** origem=app/core/ia_acoes.py:72, testemunha=app/core/views_ia.py:936, RED faltante=app/templates/core/_copiloto.html:157-162,249-280, juizes novos identificados=0, padrao=Single Source of Truth.

## 27/12 08:50 · sessao 105b42fa8b32 · FOLHA-GESTAO-ETAPA-2 · construtor · origem=Code

RESUMO: verde | proximo: Code conferir RED-CERTO na BASE, mutantes, volta e opus | onde: app/templates/folha/gestao.html:37

Construção entregue. Certificação por execução [nao verificado].

- **D-1:** ouvinte único por documento e trava por formulário. R8 cobra um POST, uma exportação e um arquivo. `app/templates/folha/gestao.html:37`
- **D-2:** empresa, filtros e lista sincronizados, com restauração após falha. `app/templates/folha/_gestao_parcial.html:3`
- **D-3:** sessão expirada encaminha o documento inteiro ao login. `app/templates/folha/gestao.html:42`
- **D-4:** Falta resolver conta exclusivamente o balde bloqueado. R6 preserva a cobrança dos números do Fechamento. `app/folha/retrato_folha.py:1094`
- **D-5:** aprovação e auditoria após montagem e validação do TXT. `app/folha/views.py:333`
- **D-6:** retirada de `avulso=1` do smoke e cobrança do GET da volta. `app/folha/tests/test_smoke_gestao_folha.py:1299`

### Mutantes

| Decisão | Defeito a plantar |
|---|---|
| D-1 | Apagar a guarda `window.gestaoFolhaInstalada`. |
| D-2 | Apagar os dois OOB e o `gestao-form.reset()`. |
| D-3 | Apagar o ramo que encaminha o XHR redirecionado ao login. |
| D-4 | Apagar a correção de `folha[0]['numero']`. |
| D-5 | Recolocar o bloco `_n_auto` imediatamente antes de `_entra_set`. |
| D-6 | Apagar o ramo `if (volta)` que executa `location.assign(volta)`. |

Os trechos literais, as asserções RED esperadas e as referências estão no [r.md](/tmp/tmp.Z2hvOZjTTt/r.md).

**Diff:** produção 90 linhas (70+/20−), testes 197 linhas (188+/9−). Ambos dentro do teto. `git diff --check` e análise sintática dos Python passaram. [nao verificado]

Suíte, RED executado, mutantes, navegador, sintaxe JS e igualdade efetiva dos arquivos TXT [nao verificado]. [nao verificado]

LEI-AKITA: origem=app/templates/folha/gestao.html:37, testemunha=app/folha/retrato_folha.py:751, app/folha/export.py:804, RED=app/folha/tests/test_smoke_gestao_folha.py:729, quem-mais-le=app/folha/views_retrato.py:347, app/folha/views.py:165, juizes novos=0, padrao=Single Source of Truth.

_7472 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
