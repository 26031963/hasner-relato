# CODEX-ESTADO

> Ultima resposta processada: **28/12/2026 14:16** · publicado em **28/12/2026 14:15** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 28/12 14:16 · sessao 9d0b936cedb8 · ESCOPO-POR-BASE · leitura · origem=Code

RESUMO: E | mesma classe: B1 sim, B2 nao | regressao da volta: 1 | ja no ar hoje: 1 | perguntas de lei: 0 | onde: app/core/views.py:1259

### 1. Mesma classe?

- **B1 — Sim.** x_2: “S promove T depois da conferência da senha atual e antes da gravação.” x_3: “A primeira requisição prossegue e grava a flag como falsa.” Nos dois casos, um pedido iniciado antes da promoção altera credenciais depois dela. (`x_2_leitura_anterior.md:5`, `x_3_releitura_de_agora.md:5`)
- **B2 — Não.** x_2: “O bridge autentica com a conta já promovida.” x_3: “recebe `User.DoesNotExist` sem tratamento.” São, respectivamente, passagem indevida de privilégio e falha durante exclusão. (`x_2_leitura_anterior.md:7`, `x_3_releitura_de_agora.md:8`)

### 2. Comparação com o ar

| Achado | Ar (`db3409176`) | Volta (`7de94606`) |
|---|---|---|
| B1 | **Não existe pela promoção.** A promoção conserva a senha anterior. (`app/core/views_usuarios.py:82-89`) | Grava a provisória e marca a troca obrigatória. A requisição anterior apaga essa marca. (`app/core/credenciais.py:119-125,262-272`, `app/core/views.py:300-309`) |
| B2 | **Igual quanto ao erro 500.** A janela fica depois de marcar o link como usado. (`app/core/views.py:1255-1260`) | A janela passa a existir antes de marcar o link como usado. (`app/core/views.py:1255-1266`) |

**B1, passo a passo**

- Ar: troca a senha, promoção altera o nível, troca termina limpando a marca. A promoção nunca gravou provisória. Existe uma falha equivalente quando uma redefinição de senha ocorre nesse intervalo. (`app/core/credenciais.py:67-81,222-230`, `app/core/views_usuarios.py:82-83`, `app/core/views.py:300-307`)
- Volta: a senha é gravada sob trava, a trava termina, ocorre a promoção com provisória, a requisição antiga limpa a marca. As três portas conservam essa janela. (`app/core/credenciais.py:293-318`, `app/core/views.py:300-309`, `app/api/views.py:2917-2925`, `app/api/views_core.py:1239-1247`)

**B2, passo a passo**

- Ar: se a exclusão antecede a marcação, nenhuma linha é encontrada e o link é recusado. Se ocorrer depois da marcação, desaparece também o token. A consulta seguinte pode lançar `TokenAcessoWeb.DoesNotExist` ou, na leitura do usuário, `User.DoesNotExist`. Ambas ficam sem tratamento. (`app/core/views.py:1255-1260`, `app/core/models.py:394-396`)
- Volta: encontra o token, o Admin exclui a conta e seus tokens, a tentativa de travar o usuário desaparecido lança a exceção. A sequência anterior à marcação regrediu. (`app/core/views.py:1255-1266`, `app/core/admin.py:176-182`, `app/core/credenciais.py:57-62`)

### 3. Impacto

| | Frequência e produtor | Janela necessária |
|---|---|---|
| B1 | Uma promoção em 180 dias. Uma conta da equipe ligada a colaborador, nenhuma superusuária ligada. O titular inicia a troca e um superusuário promove. (`x_4_producao_hoje.txt:11-15`, `app/core/views_usuarios.py:84-105`) | Entre o retorno do escritor e a limpeza da marca. Duração [nao verificado]. (`app/core/views.py:300-309`) |
| B2 | Zero exclusões de contas pelo Admin no levantamento. Nenhuma conta comum tem `delete_user`. O aplicativo abre o link enquanto um superusuário exclui a conta. (`x_4_producao_hoje.txt:5,16`, `app/core/admin.py:131-135,176-182`) | Entre encontrar o token e travar a conta. O link válido dura 120 segundos. Duração da janela [nao verificado]. (`app/core/views.py:1255-1266`, `app/core/models.py:391`) |

Colaboradores efetivamente atingidos, frequência das coincidências e minutos por competência [nao verificado]. Os caminhos examinados gravam credenciais e tokens. (`app/core/credenciais.py:308-315`, `app/core/views.py:1263-1266`)

### 4. Classificação pelo PRINCÍPIO

- **B1 — Bloqueia.** O item obrigatório protege também os dados da conta promovida. A requisição antiga altera sua marca de segurança. O defeito já era alcançável em x_2, portanto antecede a última volta. Aplica-se “a entrega obrigatoria ou o PRONTO da fatia nao cumpridos”. (`app/docs/CORTES.md:2871`, `CLAUDE.md:167-168`, x_2 `app/core/views.py:299-305`)
- **B2 — Bloqueia.** Aplica-se “a regressao criada pela volta”. A exclusão antes da marcação recebia recusa em x_2 e agora pode produzir 500. (`CLAUDE.md:167`, x_2 `app/core/views.py:1253-1258`, x_3 `app/core/views.py:1255-1266`)

Os dois laudos indicam sequências pelas portas de produção, mas os novos REDs ainda são propostos. Reprodução executada [nao verificado]. A lei exige reprodução pela porta de produção ou dado real e determina **“Duvida bloqueia”**. Nenhum dos dois está liberado como saldo de ESTRUTURA. (`CLAUDE.md:169-174`)

### 5. Decisão — E, parar com a cópia guardada

- **S:** vedada pelos bloqueios. O limite de impacto respeita os portões vigentes. (`CLAUDE.md:166-174,250-253`)
- **R:** o diff bruto entre x_2 e x_3 soma 96 linhas de produto acrescentadas, seis acima das 90 autorizadas. Retirar a última proteção economizaria sete em `app/core/credenciais.py:57-67` e cinco em `app/colaboradores/services/estrutura.py:399-403`, deixando seis disponíveis, mas retiraria a proteção comprovada pelo teste de transação. (`app/core/tests/test_chave_contas.py:982-990`). Redução segura [nao verificado].
- **E:** o teto de voltas terminou. A lei manda encerrar ou reduzir dentro do teto, sujeitos ao PRINCÍPIO. A decisão está respondida pela lei escrita. (`CLAUDE.md:231-236,277-283`, `x_5_a_parada_e_a_resposta.txt:1`)

### 6. As duas opções

**(a) Recomendada:** autorizar mais uma volta, limitada aos dois defeitos.  
B1 pede cerca de 12–18 linhas novas, B2 cerca de 4. Estimativa [nao verificado].  
O risco é mexer novamente na troca de senha e na entrada pelo aplicativo. (`app/core/credenciais.py:293-318`, `app/core/views.py:1255-1266`)  
**(b)** Encerrar com a cópia guardada, sem gastar mais linhas.  
As 16 contas comuns continuam com os poderes atuais. (`x_5_a_parada_e_a_resposta.txt:1`)

## 28/12 14:14 · sessao 42e5e3f8baa9 · ESCOPO-POR-BASE · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 3 | commit 7afde45e448a9af28c2c32a44d06b48ec8671655 | proximo: suite inteira, bateria e leitura final | onde: app/colaboradores/mixins.py:341

**1. Acesso igual**

- Os 14 direitos convergem para a mesma permissão legada. As guardas de superusuário ativo, inativo e anônimo conservam a resposta. `app/colaboradores/mixins.py:323-355`
- As permissões nativas, a ficha de usuários, o quadro e os templates continuam consumindo o catálogo antigo. As tabelas novas não geram permissões Django. `app/core/views_usuarios.py:177`, `app/core/views_quadro.py:17-19`, `app/templates/escala/tipos_lista.html:53`, `app/colaboradores/models.py:713-793`
- As perguntas indiretas da IA, das células vivas e das operações de ponto conservam seus direitos anteriores. `app/core/ia_acoes.py:24-71`, `app/core/live_cell.py:13-29`, `app/ponto/views.py:3610-3611`

**2. Recorte**

- `editar_escalas` continua sendo retirado das permissões efetivas para o recortado. A interseção seguida de `bool` preserva o OU, inclusive ao misturar direitos antigos e novos. `app/colaboradores/mixins.py:350-355`
- A revisão de batida conserva suas duas exigências cumulativas. `app/ponto/services/par_relampago_na_lista.py:413`

**3. Migration**

- Três idas entre 847 e 939 ms, com trava da ligação entre 374 e 584 ms. Três voltas entre 611 e 666 ms. `x_7_tempo_da_migration.txt:3-8`
- Toda ligação admitida pela 0059 satisfaz a nova restrição de titular, pois o colaborador era obrigatório e o nome externo nasce nulo. `app/colaboradores/migrations/0059_ligacao_conta.py:21-24`, `app/colaboradores/migrations/0060_contas_e_setores.py:265-280`
- A volta preserva as ligações antigas e descarta o catálogo novo. Depois de gravar titulares externos, a volta à 0059 encontrará a exigência de colaborador obrigatório. `app/colaboradores/migrations/0060_contas_e_setores.py:265-288`
- A semente usa a conexão da migration, com colaboradores entre os aplicativos de cada cliente. Um segundo esquema vazio recebe a mesma fábrica pelo código. Prova em segundo esquema e espera sob concorrência real [nao verificado]. `app/config/settings/saas.py:34-49`, `app/colaboradores/migrations/0060_contas_e_setores.py:29-44`

**4. Travas**

- Restaurar a fábrica, retirar empréstimo, trocar titular encerrando seu período e registrar outra cobertura são compatíveis com as restrições. `app/colaboradores/migrations/0060_contas_e_setores.py:61-147,245-252`
- A proteção adicional contra excluir usuário depende de existir `ContaEquipe`. A semente registra zero contas classificadas. `app/colaboradores/models.py:751-764`, `x_7_tempo_da_migration.txt:9`

**5. Fila com dono**

- **F1 — M2, titular externo.** Uma ligação externa derruba a lista de supervisores, pode causar `KeyError` no histórico, derruba o detalhe da conta e a mensagem de conta ocupada. A identidade histórica também converge indevidamente para `('pessoa', None)`. `app/core/views_supervisao_campo.py:85-96`, `app/core/views_painel_campo.py:74-80`, `app/core/atos_de_gestao.py:565-569,611,635-637`, `app/colaboradores/services/estrutura.py:439-444`
  - A porta atual de ligação exige colaborador ativo e grava seu identificador. O Admin não registra `LigacaoConta`. O defeito fica sem produtor demonstrado no M1. `app/colaboradores/services/estrutura.py:408-425`, `app/colaboradores/admin.py:7-74`
- **F2 — M2, escritor.** Inserção direta permite um 15º módulo, código de conta incompatível com setor/número e reclassificação mediante exclusão e recriação de conta sem cobertura. Também permite alterar a ligação de uma cobertura existente para outra válida. Nenhum produtor dessas operações foi encontrado no M1. `app/colaboradores/migrations/0060_contas_e_setores.py:89-136,191-252`
- **F3 — M2, censos.** Registrar entidades, escritor administrativo e ampliar o retrato da CHAVE quando nascerem suas gravações. O censo atual exige que as entidades declaradas existam. A LEI-AKITA 12 cobra cadastro com leitor para regra variável, e o corte autoriza expressamente o catálogo em paralelo. `app/core/tests/test_censo_escritas.py:312-334`, `app/core/tests/test_chave_contas.py:76-85`, `CLAUDE.md:37-38`, `app/docs/CORTES.md:2872`

**6. Testes** [nao verificado]

- R8 compara a resposta com duas perguntas distintas ao juiz vigente. No ramo legado substitui a pergunta esperada por `gerir_usuarios`. A asserção da primeira chamada faz o código antigo falhar pela pergunta incorreta. É uma comparação da fonte legada simulada dentro da porta atual. `app/colaboradores/tests/test_contas_setores_catalogo.py:290-325`
- R2 e R3 testam equivalência e OU. R7 compara períodos, unicidades e fotografia legada. O código antigo também falha pela ausência dos modelos novos. `app/colaboradores/tests/test_contas_setores_catalogo.py:98-151,381-431`

**7. Corte conferido, módulo por módulo**

Dono → módulo → setores Vê, todos concordantes com `app/docs/CORTES.md:2873-2875` e `app/colaboradores/migrations/0060_contas_e_setores.py:6-26`.

- DP — Cadastro: SUP/GER; Faltas e Férias: SUP/CAMPO; Benefícios e Folha: GER.
- SUP — Ponto e Hora extra: DP/GER; Escala e Postos: DP/GER/CAMPO.
- GER — Gestão de campo: SUP; Reabrir período: DP; Contas da equipe: TI.
- TI — Sistema: GER. CAMPO — Minha equipe: SUP/GER.
- Os demais níveis nascem em Nada. Contas da equipe, Sistema e Minha equipe têm empréstimo vedado. `app/colaboradores/migrations/0060_contas_e_setores.py:23-44`

**Conclusão:** nenhum bloqueio demonstrado segundo `CLAUDE.md:166-171`. Equivalência conta a conta em produção e identidade Git da cópia [nao verificado]. Revisão realizada somente por leitura.

## 28/12 14:10 · sessao b3eded854d11 · ESCOPO-POR-BASE · verificador · origem=Code

RESUMO: bloqueia 2 | fila 1 | commit 7de94606ee4177720879f239418ea930c820a590 | proximo: voltar ao aval | onde: app/core/views.py:309

**Bloqueios pelo PRINCÍPIO — CLAUDE.md:166–173**

1. **Senha própria — a promoção ainda perde a troca obrigatória.** A conta comum troca sua senha. O escritor termina o atomic. Antes de a view limpar `deve_trocar_senha`, o superusuário promove a conta, grava a provisória e marca a troca obrigatória. A primeira requisição prossegue e grava a flag como falsa. A provisória permanece, mas o próximo login deixa de exigir sua troca. As três portas permitem essa sequência. `app/core/credenciais.py:119–125,293–318`, `app/core/views.py:300–309`, `app/api/views.py:2917–2925`, `app/api/views_core.py:1239–1247`, `app/colaboradores/mixins.py:269–285`.
   - Mesma classe de restauração silenciosa dos bloqueios 4 e 5 de x_4. RED que falharia: variante de `test_r1_promocao_entre_conferencia_e_troca_do_dono`, intercalando a promoção imediatamente depois do retorno do escritor e exigindo a sobrevivência da flag. `app/core/tests/test_chave_contas.py:228–258`. Execução [nao verificado].

2. **WebView — exclusão concorrente da conta.** O bridge encontra o token. Pelo Admin, um superusuário exclui a conta sem vínculos impeditivos, levando seus tokens em cascata. O bridge tenta travar o usuário desaparecido e recebe `User.DoesNotExist` sem tratamento. A sequência introduz uma saída 500 onde o consumo deveria recusar o link. `app/core/views.py:1255–1265`, `app/core/credenciais.py:57–62`, `app/core/admin.py:176–182`, `app/core/models.py:394–396`.
   - Classe distinta dos cinco bloqueios de x_4. RED que falharia: variante intercalada de `test_consume_token_ruim_rejeita`, exigindo redirecionamento ao login após exclusão real pelo Admin. `app/core/tests/test_webview_bridge.py:59`, `app/core/tests/test_chave_contas.py:582–585`. Execução [nao verificado].

**Conferência dos cinco casos**

- **1. Senha:** promoção entre conferência e gravação da senha agora preserva a provisória e retorna “Senha atual incorreta.” nas três portas. Troca comum e primeiro acesso têm contraprovas. `app/core/credenciais.py:308–311`, `app/core/tests/test_chave_contas.py:228–258,908–925`, `app/core/tests/test_contrato_trocar_senha.py:97–112`.
- **2. Link:** emissão compara o hash sob trava. Consumo trava o usuário antes de reivindicar o token. Promoção invalida os pendentes. Dois consumos concorrentes disputam a mesma linha e somente um pode reivindicá-la. TTL de 120 segundos preservado. `app/api/views.py:3022–3027`, `app/core/views.py:1259–1266`, `app/core/credenciais.py:271`, `app/core/models.py:391`.
- A ordem encontrada é User → token; promoção e exclusão seguem essa ordem quanto ao token. Os sinais do login consultam o colaborador e invalidam sessões. Ciclo adicional demonstrado nenhum. Concorrência efetiva [nao verificado]. `app/core/admin.py:137–141,176–191`, `app/core/signals.py:46–53,72–81`.
- **3. Tela:** promoção e reset passam pelo mesmo `mostrarSenha`. Titular e senha passam por `hxEsc`. A ficha atrasada é descartada enquanto a provisória está sendo exibida. `app/templates/core/config/usuarios_ad.html:111–130,201,230`, `app/static/js/hasner-ui.js:81–87`.
- **4. Agendamento:** conferidos os três chamadores de produção de `salvar_inteiro`: vincular posto, editar cadastro e transferir posto. Nenhum atribui data ou motivo de desligamento. Agendamento, efetivação e reativação conservam suas gravações próprias. `app/colaboradores/views.py:430–438,1606,1663–1666`, `app/colaboradores/services/desligamento.py:205,233,325–331`.
- **5. CPF:** formulário antigo sem intenção de troca preserva o valor atual. Troca intencional sincroniza pessoa e conta no mesmo atomic. Conflito com os valores confirmados recebe a frase de recarga. `app/colaboradores/services/colaborador.py:164–178`, `app/colaboradores/views.py:1603–1611`.
- CPF digitado com pontos é normalizado antes da comparação com o valor canônico mostrado. Formulário sem campo novo aceita CPF igual ao gravado, recusa CPF diferente e preserva CPF omitido. `app/core/identifiers.py:24–41`, `app/colaboradores/views.py:1549–1572`, `app/colaboradores/services/colaborador.py:170–178`.
- **5b. Recusa:** os dados cadastrais ficam intactos. Os valores digitados e o CPF originalmente mostrado voltam ao formulário. Arquivo de foto precisa ser selecionado novamente. O registro da recusa segue o envelope habitual. `app/colaboradores/views.py:1509–1520,1603–1611`, `app/core/reexibir.py:36–46`, `app/core/respostas.py:164–171`.
- **Travas:** todos os chamadores de produção encontrados têm atomic externo. Incluem credenciais, Admin, desligamento, reativação, edição, onboarding, WebView e gestão de campo. A conferência preliminar de exclusão usa `travar=False`. `app/core/credenciais.py:57–85,96,118,136,153,184,212,249,275,292`, `app/core/admin.py:153–191`, `app/colaboradores/services/desligamento.py:157,324`, `app/colaboradores/views.py:1603,1823,1849`, `app/colaboradores/services/estrutura.py:414–460`, `app/core/views_supervisao_campo.py:232`.
- **Regressão:** as operações ordinárias de conta comum, DP e aplicativo possuem contraprovas. As regressões e lacunas encontradas são as explicitadas nesta leitura. `app/core/tests/test_chave_contas.py:806–869,908–925`, `app/core/tests/test_webview_bridge.py:22–66`.

**Provas**

- R1, R2a, R2b, R3, R4 e R5 têm testemunhas pertinentes à falha antiga: sobrevivência da provisória, emissão recusada, sessão recusada, identificação e preservação da senha na tela, agendamento preservado e CPF preservado, respectivamente. `app/core/tests/test_chave_contas.py:228–336,675–721`.
- O navegador condiciona a entrega às promessas e ao DOM. Os temporizadores fazem polling e sinalizam a entrega, sem decidir a ordem da intercalação. `app/core/tests/test_chave_contas.py:305–329`.
- Os dois testes vizinhos conservam suas asserções. O campo mostrado exercita a troca intencional; o CPF da própria pessoa permite testar a remoção do telefone. O import no topo restaura a paridade exigida pelo contrato. `app/colaboradores/tests/test_editar_cpf.py:29–53`, `app/colaboradores/tests/test_obrigatorios_cadastro.py:109–116`, `app/api/tests/test_contract_paridade_kernels.py:26–37`.
- **m33:** explicação confirmada. A promoção passa por `senha_de_promocao`, que chega à releitura protegida da conta; a recusa desfaz a promoção pelo atomic do Admin. Retiradas ambas as proteções, `test_red33_admin_super` deve detectar a alteração no retrato. `app/core/admin.py:153–174`, `app/core/credenciais.py:70–85,119–125,250–272`, `app/core/tests/test_chave_contas.py:83–87,550–554`.

**Fila 1 — dono Cadastro/DP.** Pessoa com CPF gravado vazio não consegue preenchê-lo pela edição, pois o valor mostrado vazio vira `None`. Valor antigo gravado com pontuação também merece conferência. A admissão valida e normaliza; o comando de normalização pode produzir vazio a partir de dado malformado preexistente. Existência desse dado e produtor original em produção [nao verificado]. Outra porta enviando esse formulário sem o campo novo [nao verificado]. `app/colaboradores/views.py:1360–1375,1550`, `app/colaboradores/services/colaborador.py:170–175`, `app/colaboradores/management/commands/normalizar_identificadores.py:30–43,109`.

Resultados efetivos de `n4a`, `m33b`, suíte e mutantes, identidade Git da cópia e exploração em produção [nao verificado]. [nao verificado]

## 28/12 13:40 · sessao e1ec678fd2ea · ESCOPO-POR-BASE · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 2 | proximo: registrar a conferencia e aguardar aval para a fatia de bases | onde: x_1_aval.txt:8-10 [nao verificado]
ITENS: 1 verde | 2 verde | 3 verde | 4 verde | 5 verde | 6 verde [nao verificado]

1. Cadastro próprio de Bases cumpre TUDO-TEM-CADASTRO. Praça como etiqueta respeita o corte de 28/12. `CLAUDE.md:37-38`, `x_2_dois_nomes_1115.txt:7`, `app/docs/BACKLOG.md:2950`.
2. Praça exclusiva de uma base complementa o cadastro original e evita sobreposição. `x_4_escopo_por_base_1118.txt:1`, `CLAUDE.md:29-30`.
3. Exigir ambas as bases é coerente com a autoridade dos dois juízes. A lista da gerência também é compatível. `app/escala/escopo.py:8-15`, `app/docs/BACKLOG.md:2950`.
4. O histórico acompanha a visibilidade atual da pessoa, preservando os fatos gravados. Compatível com o item 3. `app/colaboradores/mixins.py:258-260`, `CLAUDE.md:130-135`.
5. Autorização adicional para Folha complementa expressamente a regra de empréstimo. `app/docs/CORTES.md:2879`.
6. Edição de modelos pela conta SUP de base respeita o módulo Escala e a recusa de edição do perfil pessoal Supervisor de Posto. `app/docs/CORTES.md:2877,2845`.

DIVERGENCIA: nenhuma encontrada nos seis itens.

OBSERVACAO 1: as seis respostas escritas em x_5, seção 6, correspondem ao aval integralmente. O resumo inicial e a frase “Restam cinco decisões” ficaram desatualizados. `x_1_aval.txt:2-7`.

OBSERVACAO 2: o item 5 só terá efeito quando existir conta SUP com alcance por base. O miolo segue com empréstimo de módulo inteiro por setor. Convém explicitar que a fatia de bases aguarda novo aval, pois as demais fatias já estão autorizadas. `app/docs/CORTES.md:2876,2879,2881`, `x_1_aval.txt:6,8`.

NAO VERIFICADO: incorporação dos registros de 28/12 aos documentos, atualização do BACKLOG e marcação do AVISO como RESPONDIDA. A cópia contém o registro anterior em `app/docs/BACKLOG.md:2950`. Ausência dos documentos novos não constitui divergência.

## 28/12 12:53 · sessao 531e0059bbdc · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

RESUMO: achado | dias curados 14 de 14 | produto 65 de 90, teste 170 de 170 | proximo: Code certificar RED-CERTO, mutantes, suite e medida dos acertos | onde: app/ponto/turnos.py:1466

Os **14 dias tiveram a geometria corrigida** em memória, com atas reconstruídas. A validação financeira permanece [nao verificado].

Diff entregue na cópia, com HEAD na BASE `df1dfea4f83fc0026eb044364be8a94c38e077a5`.

- [Relatório completo r.md](/tmp/tmp.Bat6SxkTur/r.md)
- [Produto](ponto/turnos.py:907)
- [Testes](ponto/tests/test_cirurgia_juiz_do_turno.py:253)

## Curas

| Causa | Alteração | Onde |
|---|---|---|
| G1 | A L-084 considera a saída definitiva quando existe continuidade comprovada. | `turnos.py:1466` |
| G2 | A luz sem papel deixa de interromper uma pausa interna. O retorno reconhecido conserva a jornada. | `turnos.py:1342` |
| G3 | A pós-passagem considera o separador da classe ao julgar a entrada seguinte em dia sem marcos. | `turnos.py:979` |
| G4 | A vigência antecede a propriedade da ata. O carimbo de ata incompleta preserva os pares recuperados na folha. | `turnos.py:1199`, `:1575` |

### Guardas identificadas em G2

| Dia | Guarda de BASE |
|---|---|
| col516 23/11 | `outra_entrada`, quando a S01:31 recebe papel interno `Ei`. `turnos.py:1361` |
| col992 03/11 | L-084 aplicada à S01:07 antes do retorno 02:03. `turnos.py:1467` | [nao verificado]
| col922 04/11 | `outra_entrada` na E04:00, após vão de 288 minutos. `turnos.py:1361` |
| col922 07/11 | A mesma guarda, após vão de 277 minutos. `turnos.py:1361` |

As lâmpadas históricas não constam de x_4. A identificação de G2 foi reproduzida com atas reconstruídas a partir das marcas e células fornecidas. `test_cirurgia_juiz_do_turno.py:335`. Publicação histórica exata [nao verificado].

## Os 14 dias

Valores em minutos trabalhados / pausa paga. O traço indica rubrica ausente de x_4 [nao verificado].

| Dia | BASE | Lei | Esperado | Linha do RED |
|---|---:|---:|---:|---:|
| col288 22/10 | 60 / — | 351 / 0 | 351 / 0 | 378 |
| col288 23/12 | 61 / — | 337 / 0 | 337 / 0 | 383 |
| col465 21/09 | 391 / 60 | 360 / 0 | 360 / 0 | 388 |
| col355 25/10 | 54 / — | 352 / 0 | 352 / 0 | 393 |
| col320 18/12 | 61 / — | 355 / 0 | 355 / 0 | 398 |
| col898 30/11 | 358 / — | 298 / 0 | 298 / 0 | 403 |
| col1074 09/12 | 554 / 70 | 300 / 0 | 300 / 0 | 408 |
| col516 23/11 | 711 / 60 | 651 / 0 | 651 / 0 | 414 |
| col992 03/11 | 368 / 60 | 368 / 0 | 368 / 0 | 419 |
| col922 04/11 | 458 / 60 | 398 / 0 | 398 / 0 | 425 |
| col922 07/11 | 459 / 60 | 399 / 0 | 399 / 0 | 432 |
| col934 16/10 | 1378 / — | 420 / 0 | 420 / 0 | 439 |
| col489 27/08 | 419 / — | Sem rubrica | S órfã, sem período | 452 |
| col489 28/08 | 420 / — | 839 / 0 | 839 / 0 | 455 |

Os REDs estão em `app/ponto/tests/test_cirurgia_juiz_do_turno.py`, com asserções financeiras nas linhas 375–376.

## Mutantes para o Code

**G1** — `turnos.py:1466`.

BASE:

```python
cadastro_descreve = not (
    _dist_marco(cur["entrada"].timestamp, [hi]) > MotorBase.CADASTRO_NAO_DESCREVE_MIN
    and _dist_marco(b.timestamp, [hf]) > MotorBase.CADASTRO_NAO_DESCREVE_MIN)
```

Cura:

```python
fim = proxima if saida_seguinte else b
cadastro_descreve = retorno_seguinte or not (
    _dist_marco(cur["entrada"].timestamp, [hi]) > MotorBase.CADASTRO_NAO_DESCREVE_MIN
    and _dist_marco(fim.timestamp, [hf]) > MotorBase.CADASTRO_NAO_DESCREVE_MIN)
```

Mutante G1 troca `fim.timestamp` por `b.timestamp`, mantendo a correção G2.

**G2** — `turnos.py:1358,1362,1467`.

Mutante remove os trechos acrescidos:

```python
if perna_interna and _pa_b is None and b._dono_ata != dia_cur:
    b._dono_ata = None
```

```python
and not perna_interna
```

Para col992, restaura `cadastro_descreve = not (`. O teste suplementar da luz sem papel está na linha 253. [nao verificado]

**G3** — `turnos.py:979`.

BASE:

```python
_mc = marcos_por_dia.get(data_local(cand.timestamp))
if _mc and _mc[0]:
```

Cura:

```python
_mc = marcos_por_dia.get(data_local(cand.timestamp))
if (intra_max_s > 0 and _m[0] != _m[1] and not (_mc and _mc[0])
        and (cand.timestamp - t.batidas[-1].timestamp).total_seconds() > intra_max_s):
    _mc = _m
if _mc and _mc[0]:
```

Mutante suprime o `if` acrescido.

**G4** — `turnos.py:1199`.

BASE:

```python
b._dono_ata = donos.get(minuto, luzes[minuto]) if intra_max_s and minuto in luzes else None
```

Mutante restaura essa atribuição isolada, removendo a guarda de vigência acrescentada e o veto da véspera em `turnos.py:1256`. Para a substituição financeira, remove também o bloco de `atas_curtas` iniciado em `turnos.py:1575`.

A morte financeira dos mutantes permanece [nao verificado].

## Contraprovas

As quatro reconstruções de acertos de x_7 conservaram os pares.

| Causa | Acerto preservado na geometria | Lei | Linha do teste | [nao verificado]
|---|---|---:|---:|
| G1 | col947 05/12 | 602 / 0 | 459 |
| G2 | col992 22/12 | 505 / 0 | 463 |
| G3 | col468 21/11 | 418 / 0 | 467 |
| G4 | col474 24/12 | 509 / 0 | 471 |

O cadastro completo e as marcas intermediárias dessas contraprovas foram reconstruídos como fixtures. Seus resultados financeiros permanecem [nao verificado].

**Caso de origem preservado.** col922 20/12 apresentou uma jornada única, do dia 20, com 525,2 minutos líquidos na geometria em memória. A expectativa de pausa paga zero está no teste do fechamento. `test_cirurgia_juiz_do_turno.py:58,475`. [nao verificado]

## G5

col988 16/10 apresenta outra figura. A fixture existente contém uma saída órfã, quatro entradas consecutivas e a saída pertencente ao dia seguinte. Cada entrada consecutiva abre outro turno, produzindo cinco turnos na reconstrução geométrica. `test_cirurgia_juiz_do_turno.py:204`; `turnos.py:1509,1525,1048`.

O pareamento definitivo e a composição financeira dos 925 minutos informados em x_6 estão [nao verificado]. G5 fica reservado.

## Catracas

Contagens pelos instrumentos AST existentes, sem execução de métodos de teste. [nao verificado]

| Medida | BASE | Cura |
|---|---:|---:|
| Dívida dia da batida (J) | 23 | 23 |
| Sítios totais | 164 | 164 |
| Sítios novos / obsoletos | 0 / 0 | 0 / 0 |
| Pareadores | 9 | 9 |
| Derivações de dia | 45 | 45 |
| Universo cru | 0 | 0 |
| Copiadores | 4 | 4 |

Fontes: `app/ponto/tests/test_contract_no_batida_date.py:406`, `app/core/medida_turno_do_par.py:335`, `app/ponto/tests/test_tripwire_b5j_universo_de_apuracao.py:112`.

**Pendente de certificação:** suíte, RED financeiro, mutantes, 54 acertos e 28 dias da leitura cega [nao verificado]. [nao verificado]

Diff pronto para o Code, sem commit e sem fecho. Apenas os dois arquivos autorizados foram alterados. [nao verificado]

## 28/12 12:52 · sessao 699b8699b48a · PILHA-DA-BATIDA-RECALCULO-INLINE · construtor · origem=Code

RESUMO: achado | produto 160, teste 278 | proximo: Code executar RED, mutantes e suite, depois opus | onde: app/relatorios/management/commands/pdf_x_espelho_divergentes.py:58

Diff entregue na cópia, sem commit, dentro dos dois tetos. [Relato completo — r.md](/tmp/tmp.JFkpXe5Cv3/r.md). [nao verificado]

### Construído

- **R1.** Terceiro estado da medida para esgotadas sem referência gravada, com contador na empresa e na competência. `app/folha/porta_export.py:538,825,1495`
- **R2.** Aprovação selecionada respeita o recorte do clique e a empresa vigente, preservando a reconferência sob trava. `app/ponto/views.py:1368,1441`
- **R3.** Identificação dos emissores efetivos no PDF, com aviso de ambiguidade. `app/folha/export.py:858` e `app/folha/validacao_pdf.py:103`
- **R4.** Primeira conta incluída na prévia e no Raio-X. O botão depende da existência de elegíveis. `app/folha/views.py:461,579,730`
- **R5.** Aviso agregado no PDF dos retidos, quantidade individual vazia e evidência preservada. `app/folha/retidos_pdf.py:53,74,99`
- **R6.** Aviso e agregados qualificados na prévia da proposta, em HTML e CSV. `app/folha/previa.py:68` e `app/folha/views.py:889,937`

### RED entregues

| RED | Teste | Mutante | [nao verificado]
|---|---|---|
| R1 | `app/folha/tests/test_porta_conta_pendente.py:143` | Tornar `return []` de `referencias_ausentes` incondicional. |
| R2 | `app/ponto/tests/test_aprovacao_conta_pendente.py:108,126,144` | Retirar `and not _sel`, retirar o filtro de empresa ou restaurar `_contas = recusa.nomes`. |
| R3 | `app/folha/tests/test_pdf_export_conservacao.py:360` | Restaurar o mapa por matrícula com todos os itens, inclusive retidos. |
| R4 | `app/folha/tests/test_txt_conta_pendente.py:105` | Retornar somente `presentes` em `contas_da_competencia` ou restaurar o botão fixo. |
| R5 | `app/folha/tests/test_classificar_export.py:198,240` | Apagar o agregado do PDF. |
| R6 | `app/folha/tests/test_retrato_conta_pendente.py:192,215` | Retornar somente `presentes` ou omitir o resumo CSV. |

A tabela completa, com trechos literais antes/depois, testes existentes modificados e estimativa de consultas para 1 e 300 pessoas, consta no [r.md](/tmp/tmp.JFkpXe5Cv3/r.md). Execução dos RED e mutantes [nao verificado]. [nao verificado]

### Achados fora da lista

- O comando isolado PDF x espelho ainda mede o universo do mensal sem declarar as pessoas sem referência. `app/relatorios/management/commands/pdf_x_espelho_divergentes.py:58,113`
- A pauta do dia em aberto ainda agrega pessoas e dias sem aviso de conta chegando. `app/ponto/services/dias_em_aberto.py:107,133`
- O varredor retornou rc 1 por uma ocorrência em `app/chamados/reconciliador.py:1849`, arquivo da base sem alteração neste lote. O contexto chamado possui `atomic` em `app/ponto/services/fechamento.py:2531`.

**Verificação estática concluída:** AST válida e `git diff --check` sem achados. Suíte, RED executados, mutantes, igualdade efetiva dos TXT, conservação do histórico e custo SQL efetivo permanecem [nao verificado]. [nao verificado]

## 28/12 12:33 · sessao b3597ed9cabe · ESCOPO-POR-BASE · verificador · origem=Code

RESUMO: bloqueia 3 | fila 5 | commit 1a31896b3e80fcf40c7df3a28fad9246f7a30486 | proximo: decisão sobre o alcance do aval | onde: app/static/pwa.js:326

**1. Bloqueador 4 fechado.** A ressalva aparece exclusivamente em Faltas e atestados do Campo. Nenhuma outra ressalva dos itens (3) e (4) ficou ausente. app/core/regra_contas_setores.py:7-32; app/templates/core/config/_contas_setores_setores.html:13; app/docs/CORTES.md:2877-2878.

**2. Gravações.** Não identifiquei gravação adicional própria desta tela em relação às páginas existentes. O hub também executa `render()` e compartilha os processadores globais. app/core/views_config.py:41; app/core/views_contas_setores.py:124-175; app/config/settings/base.py:82-85.

- B1. IA grava cache por 60 segundos. app/core/context_processors_ia.py:12-29.
- B2. Pautas grava cache por 30 segundos, sem alterar o contador no banco. app/pautas/context_processors.py:16-33; app/pautas/services.py:418-422.
- B3. Ambas as cascas gravam configuração NTP no IndexedDB, inclusive para superusuários staff. app/templates/base.html:20; app/templates/base_app.html:20; app/static/pwa.js:63-93,323-328.
- A ausência de superusuários fora da equipe, informada em x_5, afasta os disparos de colaborador, mas não a gravação NTP. app/static/pwa.js:128,326-338,396,419-422.

**A decisão contraria o texto do aval? Sim, literalmente.** A expressão «gravar qualquer coisa» não excepciona cache ou IndexedDB. A origem compartilhada sustenta a decisão da sessão pelo critério de impacto incremental, mas o aval fornecido não explicita esse critério. Mantenho B1–B3 até decisão sobre essa interpretação. x_3_aval.txt:14-15.

**3. Volta restrita à coluna.** Pelo patch fornecido, lista, gaveta, filtro e guarda permanecem iguais. app/core/views_contas_setores.py:25-41,100-175.

**4. R10.** Falha com a ressalva retirada ou duplicada conforme os dois mutantes fornecidos. Uma resposta vazia também falha. app/core/tests/test_contas_setores_sombra.py:265-275.

**5. Filas**

- F1. Descoberta da rota por respostas distintas. app/core/views_contas_setores.py:27-39.
- F2. Filtro remove parâmetros da gaveta do endereço. app/core/views_contas_setores.py:145-148.
- F3. Custo real do juiz não coberto pelo teste de consultas. app/core/tests/test_contas_setores_sombra.py:170-184.
- F4. R1 e R9 têm cobertura parcial das gravações. app/core/tests/test_contas_setores_sombra.py:45-48; app/core/tests/test_smoke_contas_setores.py:62-77.
- F5. R10 pode aceitar uma ressalva adicional com texto diferente em outro módulo. Limitação do teste, sem ocorrência na regra atual. app/core/tests/test_contas_setores_sombra.py:265-275.

Hash Git independente, igualdade dos 33 direitos em produção e execução dos testes nesta leitura [nao verificado]. [nao verificado]

## 28/12 12:30 · sessao 1a6b20350e56 · CENTRAL-DE-ACAO-LISTA-F3 · construtor · origem=Code

RESUMO: verde | produto 21 de 21, teste 55 de 55 | proximo: Code conferir REDs, mutantes e suite | onde: app/ponto/services/cartorio.py:2446

### Cura

| Decisão | Antes | Depois |
|---|---|---|
| D-3a | Célula inexistente retornava `None`. | Chama `ao_faltar_celula(data)` quando fornecida e retorna `None`. `cartorio.py:2446` |
| D-3b | O sinal apenas julgava o dia. | Criação, retratação e exclusão passam a função que emite o aviso 1. `signals.py:173,181` |
| D-3c | A janela incluía a véspera. | A janela continua igual. O aviso usa os dias efetivamente afetados, já disponíveis em memória, sem consulta adicional. `signals.py:114,133` |
| D-4 | Trava sem bloco atômico explícito. | Trava dentro de `transaction.atomic(savepoint=False)`. O chamador já abre a transação em `_fotografia`. `lista_resolver_lavrada.py:288,459,512` |

### REDs e defeitos literais

| RED | Mutante | Teste | [nao verificado]
|---|---|---|
| R3 | Retirar `ao_faltar_celula(data)`. | `test_avisos_resolver_chamados.py:116` |
| R3, véspera | Retirar `if d in dias_do_fato else {}`. | Mesmo teste, agora exigindo exatamente `[DIA]`. | [nao verificado]
| R4 | Inserir `if ao_faltar_celula is not None: ao_faltar_celula(data)` no ramo do turno aberto. | `test_avisos_resolver_chamados.py:133` |
| R5 | Substituir `if d in dias_do_fato else {}` por passagem incondicional da função. | `test_avisos_resolver_chamados.py:143` |
| Guarda | Retirar `ao_faltar_celula(data)`. | Falha de emissão e rollback do ato em `test_avisos_resolver_chamados.py:154,472`. |

Os selos dos dias com célula exigem igualdade de avisos e SQL. Os três cenários sem célula contabilizam exatamente o novo aviso pela função existente `sql_sem_avisos`, mantendo os tetos. `test_selo_chokepoint_escrita.py:324,403,437,449,559,564,570`

### S1 — varredor executado

```text
select_for_update: total=74 sob_atomic=74 arquivos=31 VIOLACAO=0
```

`bin/atomicidade_da_porta.py:84`

**Pendente de certificação:** execução dos REDs, mutantes, vizinhos, contagem efetiva de SQL e caso de origem [nao verificado].

LEI-AKITA: origem=app/ponto/services/cartorio.py::julgar_celula, testemunha=app/chamados/services/avisos_resolver.py::avisar_resolver, RED=R3, quem-mais-le=consumidor dos avisos, juizes novos=0, padrao=Single Source of Truth.

## 28/12 12:29 · sessao c4928476acbc · HORA-ESCRITA-LE-O-MES · verificador · origem=Code

RESUMO: achado | bloqueia 1 | saldo 0 | onde: app/chamados/services/declaracao_texto.py:665-668

1. Para notas reconhecidas pelo `fullmatch`, sim. Tipo e dia são filtrados antes do casamento por proximidade, respeitada a tolerância de quatro horas. (`declaracao_texto.py:154-162,665-668`)

   **Bloqueio:** o formulário aceita dígitos Unicode pelo POST, mas a expressão que ativa o filtro exige dígitos ASCII. Uma nota de ENTRADA às `٠٨:٠٣`, em 08/07, pode cair no leitor livre como 07:08 e oferecer uma SAÍDA às 11:00. A porta real aceita e conserva essa grafia. (`chamados/views.py:1190-1196`; `declaracao_texto.py:25-43,148-149,167-171,329,463-465,665-668`; `disputa_emissao.py:1621-1622`)

2. Sim. Escritor e leitor usam o dia do marco, inclusive na saída noturna. Os faltantes vêm do dia do chamado ou da véspera, impossibilitando dois DD/MM iguais de anos distintos na mesma lista. (`declaracao_texto.py:105-146,463-465,667`). Mudança do ano do próprio chamado [nao verificado].

3. Sim, para texto livre que não reproduza integralmente o formato da nota. O caminho anterior permanece. (`declaracao_texto.py:29-43,665-668`)

4. A medida registra 78 ofertas com hora e tipo corretos. Todas permanecem se o dia também coincidir. Perdas por divergência de dia [nao verificado]. (`x_5_medida_em_producao.txt:5-34`; `declaracao_texto.py:665-668`)

5. Sim. A aplicação recalcula as propostas antes e sob a trava. Fio e modal usam a mesma porta. A validação direta da pergunta é outro caminho, baseado na resposta já registrada. (`declaracao_texto.py:694-708`; `acoes_disputa.py:13-30`; `views.py:503-505`; `fio.py:952-954`)

6. Pela leitura, sim. T1 mata a retirada do tipo; T2, o filtro tardio; T3, a retirada do dia; T4, a comparação pelo dia do chamado; T5, a exclusão do texto livre. Todos têm controles positivos. (`app/chamados/tests/test_declaracao_texto.py:92-139`). Execução independente dos mutantes e identidade Git [nao verificado].

## 28/12 12:29 · sessao ffaf1419009a · PILHA-DA-BATIDA-RECALCULO-INLINE · verificador · origem=Code

RESUMO: verde | fila 0 | commit 164b772bec14f053fd798058fe5ffc76ac6cfed5 | proximo: medida na sombra | onde: app/chamados/reconciliador.py:1728

**1. B4 fechado — a passada termina.**

- Vencido o prazo, cada volta retira um grupo ordinário e nenhum novo grupo entra. `app/chamados/reconciliador.py:1724-1756`.
- Mesmo com batidas contínuas, cada releitura admite até 500 eventos. Retirado o último grupo, a passada termina. O prazo limita as releituras, sem interromper trabalhos já selecionados. `app/chamados/reconciliador.py:1695,1732,1753,1810-1811`.
- Os produtores reais, correção retroativa e batida pelo app, perderam a capacidade de prolongar indefinidamente o laço por novas chegadas. `app/colaboradores/management/commands/corrigir_escala_retroativa.py:231`, `app/api/views_core.py:656`, `app/chamados/reconciliador.py:1728-1755`.

**2. Preservação confirmada.**

- Regenerações tardias ficam com todos os campos intactos, fora de `lidos` e das atualizações por ID. P7 exige essa preservação integral e P9 exige a entrega na passada seguinte. `app/chamados/reconciliador.py:1727-1743,1795-1812`, `app/ponto/tests/test_batida_recalculo_fila_igualdade.py:168-193`.
- Pedido de batida entra exclusivamente na etapa financeira. P8 exige sua prioridade entre as duas entregas ordinárias. `app/chamados/reconciliador.py:1749-1755`, `app/ponto/tests/test_batida_recalculo_fila_igualdade.py:176-182`.

**3. Antes do prazo.** Preservada a seleção da volta anterior. `prazo_s=None` recebe 45 segundos antes da comparação, mantendo a saída imediata no vazio. P10 cobre a regeneração admitida antes do prazo. `app/chamados/reconciliador.py:1545,1714-1741`, `app/ponto/tests/test_batida_recalculo_fila_igualdade.py:194-199`.

**4. Tipo confirmado.**

- O escritor dos pedidos de batida sempre grava `tipo='batida'`. A recuperação calcula diretamente e registra a quitação. `app/ponto/registro_batida.py:327`, `app/ponto/portas/celula.py:1770-1790`, `app/chamados/reconciliador.py:1850-1880`.
- Pedido sem tipo segue como regeneração e permanece elegível na seleção integral seguinte, ordenada por criação e PK. `app/ponto/portas/celula.py:1796-1803`, `app/chamados/reconciliador.py:1730-1753`.

**5. F7 e F8 fechados.**

- F7 injeta falha no escritor da auditoria, exige propagação da exceção e relê a chave para confirmar o rollback. `app/colaboradores/tests/test_empresa_recalculo_fila.py:53-62`, `app/colaboradores/services/estrutura.py:18-47`.
- F8 exige o texto exato `RuntimeError: falha na recuperacao` na trilha persistida. `app/ponto/tests/test_batida_recalculo_fila.py:212-219`.
- P1 a P6 conservam seus valores padrão e asserções, conforme o diff fornecido. `app/ponto/tests/test_batida_recalculo_fila_igualdade.py:53-142`.

**6. Regressão e Proibido.** Nenhuma violação identificada no delta fornecido. A mudança está na seleção dos pedidos, preservando a função mensal existente. `app/chamados/reconciliador.py:1724-1729,1833-1846`. Bloqueios pelo PRINCÍPIO: zero. `CLAUDE.md:166-171`.

Identidade Git independente, alterações fora dos diffs fornecidos, resultados individuais dos mutantes, suíte inteira, medida da sombra e pouso [nao verificado]. [nao verificado]

## 28/12 12:27 · sessao cc55d2c93e55 · ESCOPO-POR-BASE · construtor · origem=Code

RESUMO: verde | produto 450 de 550, teste 446 de 450 | proximo: Code executar RED-CERTO, mutantes, migration em sombra, suíte e opus com APROVA-DIFF | onde: app/colaboradores/mixins.py:341

## Decisões

- **D-1.** Seis modelos novos, com unicidades, CHECKs e restrições entre tabelas no PostgreSQL. `app/colaboradores/models.py:706`, `app/colaboradores/migrations/0060_contas_e_setores.py:49`
- **D-2.** Ligação aceita colaborador ou nome externo, preservando as restrições anteriores. `app/colaboradores/models.py:670`
- **D-3.** Catálogo inicial de cinco setores, 14 módulos e 70 concessões, com semeadura idempotente. `app/colaboradores/migrations/0060_contas_e_setores.py:6,11,29`
- **D-4.** Os 14 direitos próprios convergem para `gerir_usuarios`, pela fonte de permissões existente. `app/colaboradores/mixins.py:323,341`
- **D-5.** Portas redistribuídas conforme a tabela abaixo, preservadas as guardas de superusuário. `app/core/views_usuarios.py:217,268,289,388`
- **D-6.** Os leitores de autorização continuam nas permissões legadas. `app/colaboradores/mixins.py:350`

## Portas

A pergunta anterior era `gerir_usuarios` em todos os sítios abaixo. O censo atualizado encontrou 38 sítios, incluindo o PDF de Gestão de campo.

| Porta e localização | Pergunta nova |
|---|---|
| Posto, escolha de supervisor — `app/colaboradores/views.py:725` | `editar_gestao_de_campo` |
| Gestão de usuários pessoais — `app/colaboradores/views.py:1742` | `ver_contas_app` |
| Alterar perfil — `app/colaboradores/views.py:1758` | `gerir_usuarios` |
| Resetar senha — `app/colaboradores/views.py:1775` | `gerir_credenciais_app` |
| Resetar onboarding — `app/colaboradores/views.py:1798` | `gerir_credenciais_app` |
| Disparar onboarding — `app/colaboradores/views.py:1818` | `gerir_credenciais_app` |
| Onboarding em massa — `app/colaboradores/views.py:1839` | `gerir_credenciais_app` |
| Senha manual — `app/colaboradores/views.py:1876` | `gerir_credenciais_app` |
| Atalho do painel situacional — `app/colaboradores/views.py:3042` | `ver_gestao_de_campo` |
| Lista de feriados — `app/core/views_config.py:21` | `ver_feriados` |
| Hub — `app/core/views_config.py:35` | `ver_configuracoes` |
| Formulário de feriado — `app/core/views_config.py:43` | GET `ver_feriados`, POST `editar_feriados` |
| Importar feriados — `app/core/views_config.py:160` | `editar_feriados` |
| Excluir feriado — `app/core/views_config.py:188` | `editar_feriados` |
| Lista de sindicatos — `app/core/views_config.py:213` | `ver_sindicatos_convencao` |
| Formulário de sindicato — `app/core/views_config.py:264` | GET `ver_sindicatos_convencao`, POST `editar_sindicatos_convencao` |
| Lista de aplicações — `app/core/views_config.py:377` | `ver_sindicatos_convencao` |
| Formulário de aplicação — `app/core/views_config.py:394` | GET `ver_sindicatos_convencao`, POST `editar_sindicatos_convencao` |
| Lista de cargas semanais — `app/core/views_config.py:475` | `ver_carga_semanal` |
| Formulário de carga semanal — `app/core/views_config.py:484` | GET `ver_carga_semanal`, POST `editar_carga_semanal` |
| Escritor de carga semanal — `app/core/services/carga_semanal.py:27` | `editar_carga_semanal` |
| Parâmetros — `app/core/views_config.py:566` | GET `ver_parametros`, POST `editar_parametros` |
| Painel do campo — `app/core/views_painel_campo.py:87` | `ver_gestao_de_campo` |
| Gaveta do supervisor — `app/core/views_painel_campo.py:156` | `ver_gestao_de_campo` |
| Dia a dia — `app/core/views_painel_campo.py:176` | `ver_gestao_de_campo` |
| PDF — `app/core/views_painel_campo.py:191` | `ver_gestao_de_campo` |
| Destinos elegíveis — `app/core/views_supervisao_campo.py:139` | `editar_gestao_de_campo` |
| Busca para atribuição — `app/core/views_supervisao_campo.py:151` | `editar_gestao_de_campo` |
| Gravação de campo — `app/core/views_supervisao_campo.py:258` | `editar_gestao_de_campo` |
| Lista de contas — `app/core/views_usuarios.py:112` | `ver_contas_equipe` |
| Ficha de usuário — `app/core/views_usuarios.py:168` | `ver_contas_equipe` |
| Ficha de setor — `app/core/views_usuarios.py:241` | `ver_contas_equipe` |
| Vincular setor — `app/core/views_usuarios.py:213` | `gerir_usuarios` |
| Criar setor — `app/core/views_usuarios.py:264` | `gerir_usuarios` |
| Criar conta — `app/core/views_usuarios.py:337` | `gerir_usuarios` |
| Gravação na ficha do usuário — `app/core/views_usuarios.py:353` | `gerir_usuarios` |
| Gravação na ficha do setor — `app/core/views_usuarios.py:384` | `gerir_usuarios` |
| Quadro de direitos — `app/core/views_quadro.py:14` | GET `ver_contas_equipe`, POST `gerir_usuarios` |

## RED e mutantes para o Code

Os testes estão escritos. A execução e a morte dos mutantes estão [nao verificado]. [nao verificado]

| RED | Testemunha | Trecho correto → defeito a plantar |
|---|---|---|
| R1 | `app/colaboradores/tests/test_contas_setores_catalogo.py:70` | Após as guardas de `tem_acao`, inserir `if ContaEquipe.objects.filter(usuario=user).exists(): return False`. O teste também inspeciona as consultas às tabelas novas. |
| R2 | `app/colaboradores/tests/test_contas_setores_catalogo.py:98` | Remover `'ver_feriados': 'gerir_usuarios'` do mapa. Repetir para cada nome. Segundo mutante, criar `Permission` com `codename='rbac_ver_feriados'` na migration. |
| R3 | `app/colaboradores/tests/test_contas_setores_catalogo.py:146` | `return bool(permitidas)` → `return bool(alvo) and alvo <= permitidas`. |
| R4 | `app/colaboradores/tests/test_contas_setores_catalogo.py:153` | No laço da fábrica, inserir `if codigo == 'cadastro' and setor == 'GER': continue`. Segundo mutante, trocar o dono de `cadastro` de `'DP'` para `'SUP'`. |
| R5 | `app/colaboradores/tests/test_contas_setores_catalogo.py:170` | Trocar `False` por `True` em cada um dos três módulos vedados, individualmente. |
| R6 | `app/colaboradores/tests/test_contas_setores_catalogo.py:175` e `app/colaboradores/tests/test_ligacao_conta.py:223` | Remover individualmente `unique=True` de `ContaEquipe.codigo`, a condição do dono sem Faz, `OR proprio = NEW.setor_coberto_id`, `cobertura_uma_aberta_por_ligacao` e a restrição de titular da ligação. |
| R7 | `app/colaboradores/tests/test_contas_setores_catalogo.py:381` | Inserir `migrations.RemoveConstraint` para cada uma das três restrições antigas de `LigacaoConta`, individualmente. |
| R8 | `app/colaboradores/tests/test_contas_setores_catalogo.py:251,327,350` | Trocar os direitos próprios pelas ações antigas dos módulos de destino, conforme detalhado abaixo. |
| R9 | `app/colaboradores/tests/test_contas_setores_catalogo.py:358` | Na gravação de Contas da equipe, trocar `'gerir_usuarios'` por `'ver_contas_equipe'`. |

**Mutantes específicos de R8**

| Direito próprio | Substituição literal |
|---|---|
| `ver_contas_app` | `ver_cadastro` |
| `gerir_credenciais_app` | `editar_cadastro` |
| `ver_feriados`, `ver_sindicatos_convencao`, `ver_carga_semanal` | `ver_folha` |
| `editar_feriados`, `editar_sindicatos_convencao`, `editar_carga_semanal` | `editar_folha` |
| `ver_parametros`, `editar_parametros` | `ver_saude_sistema` |
| `ver_gestao_de_campo`, `editar_gestao_de_campo`, `ver_contas_equipe`, `ver_configuracoes` | `gerir_usuarios` |

Aplicar cada substituição em uma porta por vez. O teste verifica a pergunta efetivamente feita e compara a resposta com a fonte legada. `app/colaboradores/tests/test_contas_setores_catalogo.py:298`

## Travas da migration

| Tabela | Restrição |
|---|---|
| `SetorAcesso` | Código entre os cinco setores, contador positivo e monotônico. `app/colaboradores/models.py:706`, `app/colaboradores/migrations/0060_contas_e_setores.py:50` |
| `ModuloAcesso` | Código único, dono protegido e identidade estável. `app/colaboradores/models.py:722`, `app/colaboradores/migrations/0060_contas_e_setores.py:89` |
| `ConcessaoModulo` | Par módulo/setor único, níveis válidos, fábrica imutável, dono sempre Faz e vedação de empréstimo. `app/colaboradores/models.py:734`, `app/colaboradores/migrations/0060_contas_e_setores.py:61` |
| `ContaEquipe` | Usuário e código únicos, par setor/número único e identidade estável. `app/colaboradores/models.py:751`, `app/colaboradores/migrations/0060_contas_e_setores.py:101` |
| `CoberturaSetor` | Período válido, uma cobertura aberta por ligação, setor coberto diferente do próprio. `app/colaboradores/models.py:766`, `app/colaboradores/migrations/0060_contas_e_setores.py:121` |
| `RevisaoContas` | PK restrita a 1 e revisão inicial zero. `app/colaboradores/models.py:788` |
| `LigacaoConta` | Titular exclusivo, nome externo válido, preservação das unicidades e do período, índice usuário/início. `app/colaboradores/models.py:686` |

As comparações entre tabelas empregam triggers que levantam `check_violation`. A cobertura trava as linhas da ligação e da conta utilizadas na validação. `app/colaboradores/migrations/0060_contas_e_setores.py:121`

A tabela existente `LigacaoConta` recebe DDL de alteração de campos, validação de restrição e criação de índice. A duração da trava na sombra permanece [nao verificado]. `app/colaboradores/migrations/0060_contas_e_setores.py:265`

## Guarda dos vizinhos

- O inventário de entidades e escritores deverá receber os seis modelos no M2, quando nascer o escritor administrativo. `app/core/portas.py:86,467`
- O retrato das recusas da chave deverá acompanhar essas tabelas quando houver gravações nelas. `app/core/tests/test_chave_contas.py:76`
- A enumeração dos 33 direitos Django permanece necessária como prova de compatibilidade. `app/core/tests/test_chave_contas.py:959`
- Os leitores de titular externo ficam para M2, conforme o brief. `app/colaboradores/services/estrutura.py:335`, `app/core/atos_de_gestao.py:608`
- A conferência dos diagramas gerados permanece pendente. `app/core/tests/test_selo_diagrama_do_codigo.py:44`

## Conferência e pendências

- Os 12 arquivos autorizados passaram pela leitura sintática AST e pela conferência estática do diff.
- No caso sintético JSP06, o teste assume `gestao_campo` como o direito ausente entre os 33. O direito efetivamente ausente em produção está [nao verificado]. `app/colaboradores/tests/test_contas_setores_catalogo.py:70`
- RED, mutantes, suíte, execução da migration, tempo de trava e equivalência em produção estão [nao verificado], reservados ao rito do Code. [nao verificado]

LEI-AKITA: origem=app/colaboradores/mixins.py::tem_acao, testemunha=permissões legadas, RED=R1 a R9, quem-mais-le=38 sítios inventariados acima, juizes novos=0, padrao=Parallel Change.

## 28/12 12:26 · sessao 45c7afc9f849 · PILHA-DA-BATIDA-RECALCULO-INLINE · leitura · origem=Code

RESUMO: achado | mesma classe sim | decisao continuar | proximo: ultima volta de correcao pelo censo | onde: app/ponto/services/conta_pendente.py:33

## 1. Comparação dos laudos e classificação

| Bloqueio x_2 | Classe em x_1 e trechos dos laudos | Conferência e classificação |
|---|---|---|
| 1 | B2/B3. «medida financeira falsamente verde» / «conta esgotada invisível à medida» | Confere. Os universos exigem mensal ou DiaPago. Entrega obrigatória incompleta. app/folha/export.py:904, app/folha/porta_export.py:699-712 |
| 2 | B4. «aprovação em lote omite pessoa» / «aprovação relata pessoa fora da seleção» | Confere. A volta acrescentou nomes sem conferir empresa e conservou a recusa abrangente da tranca. Regressão da volta e entrega incompleta. app/ponto/views.py:1374,1431-1448 |
| 3 | B5. «leitores de produção sem a marca obrigatória» / «total mensal gravado sem marca» | Confere. Entrega obrigatória da fatia incompleta. app/templates/ponto/espelho.html:86-89 |
| 4 | B5. «leitores de produção sem a marca obrigatória» / «evidência truncada silenciosamente» | Confere. A volta retirou o aviso de truncamento e conservou o limite. Regressão da volta. app/templates/relatorios/furos.html:46, app/relatorios/furos_pdf.py:76-78 |
| 5 | B5. «leitores de produção sem a marca obrigatória» / «marca financeira vinculada à pessoa errada» | Confere. A associação por matrícula pode atribuir a marca a outro cadastro. Regressão da volta e entrega incompleta. app/folha/validacao_pdf.py:68-75,105-113 |
| 6 | B6. «gestão de HE incompleta» / «Gestão de HE desrespeita filtros operacionais» | Confere. A ampliação da fotografia introduziu pessoas sem dias no universo operacional. Regressão da volta. app/ponto/services/gestao_he.py:285-286,375-419 |

São seis bloqueios pertencentes a cinco classes distintas do primeiro laudo, contando B2 e B3 separadamente. Todos bloqueiam pelo PRINCÍPIO, CLAUDE.md:166-171.

## 2. Produtores reais e chave desligada

| Bloqueio | Porta de produção |
|---|---|
| 1 | Pedido financeiro pelo escritor de eventos. app/ponto/portas/celula.py:1785,1803 |
| 2 | Aprovação coletiva e alteração cadastral da empresa. app/ponto/urls.py:33, app/colaboradores/views.py:1562,1591 |
| 3 | Espelho individual, inclusive página servida dentro do app. app/ponto/urls.py:11, app/api/painel_do_app.py:44 |
| 4 | Auditoria de espelhos, com lista completa de evidências no produtor. app/relatorios/urls.py:36, app/relatorios/furos.py:156-177 |
| 5 | PDF de validação e cadastro de código Domínio sem unicidade. app/folha/urls.py:35, app/colaboradores/models.py:313-315 |
| 6 | Gestão de HE e PDF alimentados pela mesma função. app/ponto/views.py:818,977 |

- **Pedido que falhou cinco vezes: aparece, sim**, enquanto estiver sem baixa. É `ESGOTADA`, inclusive com a chave desligada. Atualmente pode desaparecer da medida quando não existe mensal. app/chamados/reconciliador.py:1604-1609, app/ponto/services/conta_pendente.py:48-60.
- **Pedido de regeneração: aparece, sim**, enquanto estiver sem baixa. O escritor produz esse pedido independentemente da chave. app/ponto/portas/celula.py:1793-1807, app/chamados/reconciliador.py:1815-1819.
- O próprio teste de aprovação demonstra o impedimento por regeneração com a chave desligada. Seu encerramento na triagem de x_2 permanece registrado. app/folha/tests/test_porta_folha.py:43-49.
- A chave controla o enfileiramento da batida do app. A consulta financeira alcança também obrigações anteriores. app/ponto/registro_batida.py:171-189, app/ponto/services/conta_pendente.py:33-60.

## 3. Causa comum

A volta corrigiu a apresentação em consumidores individuais, deixando cada consumidor decidir como contar, selecionar, marcar e truncar. Isso explica a repetição das classes. app/folha/validacao_pdf.py:105-113, app/ponto/services/gestao_he.py:375-419, app/templates/relatorios/furos.html:46.

Existe um ponto comum para a **resposta financeira**, `conta_pendente`, em app/ponto/services/conta_pendente.py:48-73. Não existe um único ponto de apresentação que governe todos esses universos.

Os pontos existentes para fechar cada família são `folha_manda` para totais financeiros, `linhas_com_conta` para retrato, `enriquecer` para HE e `dataset_furos` para auditoria. app/relatorios/cartao_pela_celula.py:354-420, app/folha/retrato_folha.py:153-168, app/ponto/services/gestao_he.py:267-419, app/relatorios/furos.py:169-193.

## 4. Censo dos leitores identificados na cópia

| Lugar | Marca ou recorte correto | Falta |
|---|---|---|
| Calendário individual e gaveta, app/templates/colaboradores/partials/_calendario_grade.html:164-181 | Sim | — |
| Espelho, cartões superiores, app/templates/ponto/espelho.html:40-68 | Sim | — |
| Espelho, alertas separados, app/templates/ponto/espelho.html:86-94 | Não | Intrajornada e turnos abertos. |
| PDF/cartão, resumo e saldo, app/relatorios/pdf_espelho.py:450-529 | Sim | — |
| PDF/cartão, linhas e rodapé, app/relatorios/pdf_espelho.py:696-725 | Sim | — |
| App, página servida pelo servidor, app/api/painel_do_app.py:44 | Não | Mesmos alertas do espelho. |
| App, resumo nativo, app/api/views.py:1647-1664 | Sim | Ausência da marca autorizada pelo aval. |
| Detalhe 360, app/templates/colaboradores/detalhe.html:48-58 | Sim | — |
| Ficha do copiloto, app/colaboradores/services/ficha.py:201-213 | Sim | — |
| Fechamento, lista e contadores, app/ponto/views.py:1222-1260 | Sim | — |
| Fechamento, gaveta individual, app/templates/ponto/partials/painel_fechamento.html:27-42 | Sim | — |
| Aprovação individual, app/ponto/services/fechamento.py:1668-1688 | Sim | — |
| Aprovação coletiva, app/ponto/views.py:1374,1431-1448 | Não | Recorte dos nomes e empresa vigente. |
| Painel supervisor, app/core/views.py:428-454 | Sim | — |
| Inteligência, painel e PDF, app/inteligencia/views.py:145-158,544-600 | Sim | — |
| Inteligência, gavetas de jornada, app/inteligencia/views.py:393-418 | Sim | — |
| Fio individual, app/templates/chamados/fio_colaborador.html:52 | Sim | — |
| Retrato da folha, app/folha/views_retrato.py:210-214,341-351 | Sim | — |
| Retrato, PDF, app/folha/views_retrato.py:497 | Sim | — |
| Retrato, Raio-X, app/folha/views_retrato.py:580-597 | Sim | — |
| Gestão da folha e gaveta pessoal, app/folha/views_gestao.py:68-103,180 | Sim | — |
| Rescisão, tela/PDF, app/templates/folha/_rescisao_posicao.html:30-54, app/folha/views_rescisao.py:90-103 | Sim | — |
| Ranking HE e apuração pelo copiloto, app/folha/services/ranking_he.py:134-197,238-245 | Sim | — |
| Gestão HE, tela/PDF, app/ponto/services/gestao_he.py:375-419 | Não | Filtros operacionais e totais de apresentação. |
| Gestão HE, botão coletivo e confirmação, app/templates/ponto/gestao_he.html:85,349 | Não | Contagem pelo universo efetivo do ato. |
| HE, prévia individual, app/templates/ponto/gestao_he_periodo_previa.html:21 | Sim | — |
| Central HE e gaveta, app/ponto/services/gestao_he.py:484-542, app/chamados/views.py:855-869 | Não | Aviso de pessoas pendentes, inclusive sem fotografia. |
| Atalho HE em Relatórios, app/relatorios/views.py:52 | Não | Mesma falta da Central. |
| Horas mensais, HTML/CSV, app/relatorios/views.py:65-161 | Sim | — |
| Inconsistências, HTML/CSV, app/relatorios/views.py:190-217 | Sim | — |
| Extrato parcial, HTML/CSV, app/relatorios/views.py:595-682 | Sim | — |
| Auditoria de espelhos, HTML, app/templates/relatorios/furos.html:46 | Não | Evidências truncadas. |
| Auditoria de espelhos, PDF, app/relatorios/furos_pdf.py:76-78 | Não | Evidências truncadas. |
| Ranking de furos, HTML/PDF, app/relatorios/views.py:1753-1831 | Não | Composição e filtro incoerentes com a marca. |
| Pendências do cadastro, app/relatorios/views_pend.py:84-96 | Sim | Nas linhas classificadas. |
| Pendências do espelho, app/relatorios/views_pend.py:97-106 | Não | Pessoa pendente sem fotografia ou furo desaparece. |
| Prévia TXT, app/folha/views.py:412-422,577-590 | Não | Primeira conta ausente do aviso. |
| Raio-X TXT, app/folha/views.py:780-822 | Não | Mesmo universo incompleto da prévia. |
| Retidos PDF, app/folha/retidos_pdf.py:70-107 | Não | Falta aviso agregado da competência. |
| Prévia de proposta HTML/CSV, app/folha/previa.py:50-57,119-151 | Não | Universo incompleto e agregados sem qualificação. |
| Validação TXT em PDF, app/folha/validacao_pdf.py:68-113 | Não | Identidade ambígua da linha emitida. |
| Gerador TXT e carimbo, app/folha/views.py:248-315,345 | Sim | Igualdade executada [nao verificado]. |
| Medida da empresa, app/folha/porta_export.py:537-712 | Não | Esgotada sem referência. |
| Medida da competência, app/relatorios/management/commands/cartao_x_txt_divergentes.py:57-80 | Não | Mesma exclusão indevida. |
| Estado da porta, app/folha/porta_export.py:1469-1476 | Não | Consequência da medida incompleta. |
| Prontidão da folha, API e fotografia, app/api/views_mensageria.py:265-319, app/inteligencia/calculadores.py:208-291 | Sim | Elegibilidade preservada. Obrigatoriedade de aviso adicional [nao verificado]. |

## 5. Decisão pela lei viva

**Continuar**, empregando a última volta para corrigir os produtores compartilhados e todos os consumidores faltantes. Retirar essas entregas contrariaria os avais. CLAUDE.md:166-171,220-234,277-281, app/docs/CORTES.md:2244,2246.

Impacto medido exigido pela ENTRADA-DE-OBRA (2), em pessoas, dias e minutos por competência, [nao verificado]. Os dois pedidos informados não permitem deduzir esse universo. CLAUDE.md:262-269.

O teto continua sendo duas voltas. Novo bloqueio encerra a obra e devolve a decisão ao titular do aval. app/docs/BACKLOG.md:826, app/docs/CORTES.md:2244.

## 6. Contrato da volta 2

Cada RED abaixo deve passar pela porta real correspondente, conforme CLAUDE.md:166-171.

| Item | Condição e RED esperado |
|---|---|
| B1. Medidas, app/folha/porta_export.py:699-712, app/relatorios/cartao_pela_celula.py:255-269 | Primeira conta, sem mensal nem DiaPago. Antes da quinta falha, 1 esperando. Depois, 0 esperando, 1 sem referência, medida não verde. Pega exclusão silenciosa. |
| B2. Aprovação, app/ponto/views.py:1374,1431-1448 | Selecionar apenas A limpa, B pendente fora da seleção. Resultado 1 aprovado, período destrancado, zero menções a B. Trocar B de empresa antes da leitura do nome, zero menções indevidas. |
| B3. Espelho e app, app/templates/ponto/espelho.html:86-94 | Intrajornada gravada de 1h e 1 turno aberto. Ambos aparecem com marca. Após baixa, zero marcas. |
| B4. Auditoria, app/relatorios/furos.py:169-177, app/relatorios/furos_pdf.py:76-78 | Pendente com 13 evidências. HTML e PDF exibem 13, marca presente e contador individual vazio. Limpa conserva 12 e aviso +1. |
| B5. Validação PDF, app/folha/export.py:830-855, app/folha/validacao_pdf.py:68-113 | Mesma matrícula em emissora pendente e retida. Marca e referência pertencem à emissora. Duas emissoras efetivas exigem ambiguidade expressa. Bytes do TXT idênticos. |
| B6. Gestão HE, app/ponto/services/gestao_he.py:375-419 | Pendente sem dias, filtros `estado=autorizado` e `dono=admin`: zero linhas vazias de pendentes. HTML e PDF iguais. |
| Botão coletivo, app/templates/ponto/gestao_he.html:85,349 | Uma pessoa com dia decidível e outra pendente sem dias. Anúncio e confirmação contam 1 pessoa, 1 dia, conforme alcance efetivo do POST. |
| Central e gaveta HE, app/ponto/services/gestao_he.py:484-542 | Sem fotografia, 1 pendente. Atalho disponível, aviso de 1 pessoa, zero dias para decidir. |
| Atalho Relatórios, app/relatorios/views.py:52 | Mesmo cenário e mesmos contadores da Central. |
| Ranking furos, app/relatorios/views.py:1753-1831 | Uma limpa e uma pendente. Composição distingue 1 apurada e 1 chegando. Filtros HTML/PDF coerentes, sem classificação pelo número pendente. |
| Pendências espelho, app/relatorios/views_pend.py:97-106 | Uma pendente sem fotografia, uma limpa sem furo. Só a primeira aparece, marcada, sem quantidade. |
| Prévia TXT, app/folha/views.py:577-590 | Empresa sem mensal com 1 pedido. GET informa conta chegando, zero elegíveis, botão indisponível. Depois da conta, botão disponível. |
| Raio-X TXT, app/folha/views.py:780-822 | Mesmo universo da prévia: aviso de 1 pessoa ausente do mensal, sem alterar retenções. |
| Retidos PDF, app/folha/retidos_pdf.py:70-107 | Uma pessoa pendente e retida. Aviso agregado de 1, quantidade individual vazia, evidências preservadas. |
| Prévia proposta, app/folha/previa.py:119-151 | Uma pendente sem mensal. Aviso de 1 pessoa, agregados qualificados, HTML/CSV coerentes. |
| Estado da porta, app/folha/porta_export.py:1469-1476 | Quinta falha sem referência. Estado jamais anuncia conferência verde. |
| Fila 2, tela, app/ponto/tests/test_tela_gestao_he.py:100-116 | Restaurar cenário sem fotografia e sem pedido. HTTP 200, nada lavrado, zero linhas, zero marcas, sem botão coletivo. |
| Fila 2, PDF, app/ponto/tests/test_tela_gestao_he_filtros.py:299-325 | Restaurar cenário sem fotografia e sem pedido. PDF válido, nada lavrado, zero linhas e marcas. |

**Estimativa da volta:** 180–330 linhas de produto e 300–550 de testes [nao verificado]. O custo excepcional permanece na fila enquanto não houver regressão medida, app/ponto/services/conta_pendente.py:65-73.

Portão final obrigatório: RED, verificador, suíte, mutantes, igualdade dos dois TXT, conservação do histórico e leitura final. app/docs/CORTES.md:2244,2246, CLAUDE.md:175-179. Execução e identidade independente do commit [nao verificado].

Nenhum arquivo alterado, nenhuma suíte executada, nenhum acesso à produção. [nao verificado]

## 28/12 12:25 · sessao 81465aa474f4 · - · - · origem=Ronald (tmux)

- **B2, mesma classe de B4:** confirmado. A aprovação respeita o recorte, a recusa da tranca substitui a mensagem por nomes da empresa inteira e os nomes faltantes são buscados sem conferir empresa. Porta real `app/ponto/urls.py:33`, `app/ponto/views.py:1344-1347,1373-1375,1431-1448`, `app/ponto/services/fechamento.py:1834-1840`. Troca real pelo cadastro `app/colaboradores/urls.py:50`, `app/colaboradores/views.py:1562,1591`.
- **B3, mesma classe de B5:** confirmado. Alerta de intrajornada e de turnos abertos sem marca, embora os números venham do gravado. `app/templates/ponto/espelho.html:86-94`, `app/relatorios/cartao_pela_celula.py:48-83,109-123`. Página compartilhada pelo app `app/api/painel_do_app.py:44`.
- **B6, mesma classe de B6:** confirmado. Linhas vazias passam filtros e contaminam contagem do ato. `app/ponto/services/gestao_he.py:285-286,375-386,413-419`; botão e confirmação `app/templates/ponto/gestao_he.html:85,349`. POST efetivo lê dias da foto `app/ponto/views.py:591-604`, `app/ponto/services/gestao_he.py:453-460`.

**Censo adicional**

- Sim, fechamento lista e paginação `app/ponto/services/fechamento_lista.py:78-139`, `app/ponto/views.py:1202-1260`, `app/templates/ponto/_fech_linha.html:4-69`.
- Sim, gaveta de fechamento `app/ponto/views.py:1034-1060`, `app/templates/ponto/partials/painel_fechamento.html:27-42`.
- Sim, painel supervisor `app/core/views.py:425-454`, `app/templates/core/dashboard_supervisor.html:106-123`.
- Sim, calendário e gaveta diagnóstico `app/colaboradores/services/calendario.py:1046`, `app/colaboradores/services/drawer.py:142`, `app/templates/colaboradores/partials/_calendario_grade.html:164,181`.
- Sim, ficha 360 e ficha do copiloto `app/colaboradores/services/detalhe.py:120-124`, `app/templates/colaboradores/detalhe.html:48-58`, `app/colaboradores/services/ficha.py:201-213`.
- Sim, painel inteligência, gavetas de jornada e PDF `app/inteligencia/views.py:54-82,147-158,393-418,544-545,596`.
- Sim, histórico do fio `app/inteligencia/resumo.py:36-54`, `app/templates/chamados/fio_colaborador.html:52`.
- Não, aviso de pessoas na pílula HE, gaveta da pílula e resumo Relatórios. `app/ponto/services/gestao_he.py:484-541`, `app/templates/chamados/painel_gestao.html:119-121`, `app/templates/chamados/partials/_he_da_central.html:3,14-18`, `app/templates/relatorios/index.html:115`. Contagem de dias reais deve permanecer. Aviso de pessoas pendentes deve acompanhar a competência mesmo quando a foto for vazia.

O ponto comum dos totais financeiros é `app/relatorios/cartao_pela_celula.py:354-420`, que já tem o mapa e escolhe a fonte. Contagem e seleção exigem seus recortes próprios em `app/ponto/services/gestao_he.py:375-419`, `app/ponto/services/fechamento_lista.py:78-139` e `app/ponto/views.py:1344`.

A chave controla apenas emissão app. Pedido financeiro esgotado e regeneração sem baixa aparecem no juiz mesmo desligada, pelas chaves de competência e cadastro vigente. `app/ponto/registro_batida.py:171-189`, `app/ponto/services/conta_pendente.py:33-60`, `app/chamados/reconciliador.py:1604-1609,1815-1819`. Identidade e competência dos pedidos existentes [nao verificado].

REDs e estimativas encaminhados à coordenação. Testes sem foto e sem pedido devem voltar em `app/ponto/tests/test_tela_gestao_he.py:100-116`, `app/ponto/tests/test_tela_gestao_he_filtros.py:299-325`.

## 28/12 12:24 · sessao 082b8a012358 · ESCOPO-POR-BASE · construtor · origem=Code

RESUMO: verde | produto 15 de 15, teste 15 de 15 | proximo: Code certificar RED-CERTO e opus verificar diff | onde: app/core/credenciais.py:57

### Cura

- As três travas exigem transação aberta e executam dentro de `transaction.atomic(savepoint=False)`.
- Preservados os casos sem trava, a ordem das consultas e as mensagens existentes, por leitura do diff.

Referências: `app/core/credenciais.py:57–67`, `app/colaboradores/services/estrutura.py:397–405`.

### Varredor

Antes, rc 1.

```text
select_for_update: total=76 sob_atomic=73 arquivos=32 VIOLACAO=3
```

Depois, rc 0.

```text
select_for_update: total=76 sob_atomic=76 arquivos=32 VIOLACAO=0
```

Testemunha: `bin/atomicidade_da_porta.py:97`.

### Chamadores

| Chamador | Transação |
|---|---|
| `_travar_alvo` — `app/core/credenciais.py:71` | Herdada dos chamadores abaixo |
| `trocar_senha_do_dono` — `app/core/credenciais.py:308` | Decorador:292 |
| `executar_desligamento` — `app/colaboradores/services/desligamento.py:186` | Bloco:157 |
| `ContasAdmin._travar_objeto` — `app/core/admin.py:141` | Decoradores:153,162,176 |
| `api_webview_token` — `app/api/views.py:3023` | Bloco:3022 |
| `entrar_webview` — `app/core/views.py:1259` | Decorador:1244 |
| `ContasAdmin.delete_queryset` — `app/core/admin.py:188` | Decorador:184 |
| `ligar_conta` — `app/colaboradores/services/estrutura.py:419` | Bloco:414 |
| `desligar_conta` — `app/colaboradores/services/estrutura.py:460` | Bloco:450 |
| `_excluir` — `app/core/views_supervisao_campo.py:232` | `travar=False`; `gravar` abre transação:261 |

Chamadores indiretos de `_travar_usuario` via `_travar_alvo` e `_travar_alvo_colaborador`:

| Chamador | Transação |
|---|---|
| `resetar_para_cpf` — `app/core/credenciais.py:103` | Decorador:96 |
| `definir_senha_temporaria` — `app/core/credenciais.py:121` | Decorador:118 |
| `alternar_acesso` — `app/core/credenciais.py:139` | Decorador:136 |
| `definir_acesso` — `app/core/credenciais.py:161` | Decorador:153 |
| `alterar_perfil` — `app/core/credenciais.py:193` | Decorador:184 |
| `resetar_onboarding` — `app/core/credenciais.py:219` | Decorador:212 |
| `resetar_senha_de_sistema` — `app/core/credenciais.py:252` | Decorador:249 |
| `alternar_ativo_de_sistema` — `app/core/credenciais.py:278` | Decorador:275 |
| `ficha_usuario_acao` — `app/core/views_usuarios.py:361` | Decorador:350 |
| `executar_desligamento` — `app/colaboradores/services/desligamento.py:174,187` | Bloco:157 |
| `executar_reativacao` — `app/colaboradores/services/desligamento.py:325` | Bloco:324 |
| `editar_colaborador` — `app/colaboradores/views.py:1605` | Bloco:1603 |
| `disparar_onboarding` — `app/colaboradores/views.py:1824` | Bloco:1823 |
| `disparar_onboarding_massa` — `app/colaboradores/views.py:1850` | Bloco:1849 |

Nenhum chamador de produção sem transação na leitura estática acima.

### RED-CERTO

T1 em `app/core/tests/test_chave_contas.py:981–989`.

**Mutante literal:** retirar esta linha de `app/core/credenciais.py:59`.

```python
if not transaction.get_connection().in_atomic_block: raise RuntimeError('A trava das contas exige uma transação aberta.')
```

Queda esperada na asserção de `RuntimeError`, linha 986, porque o `atomic` interno passaria a permitir a chamada fora de transação. [nao verificado]

### Pendências de certificação

- T1, RED na base, morte do mutante e selo completo `bin/tests/test_atomicidade_da_porta.sh:27`. [nao verificado]
- Contagem efetiva de consultas e comportamento das telas em execução. [nao verificado]

Diff restrito aos três arquivos autorizados, com 12 adições e 3 remoções de produto, 13 adições e 2 remoções de teste. [nao verificado]

## 28/12 12:24 · sessao d3598947dd8c · - · - · origem=Ronald (tmux)

B1 e B5 conferem. Ambos são entregas obrigatórias incompletas, com produtor de produção. B5 também é regressão da volta 1. CLAUDE.md:166-171.

- B1. A pessoa sem mensal e sem `DiaPago` sai dos dois universos. O comparador devolve `{}` se falta mensal, antes de examinar `ESGOTADA`. app/folha/export.py:904-909, app/folha/porta_export.py:537-566,699-712, app/relatorios/cartao_pela_celula.py:255-269. RED: recuperável = 1 esperando; quinta falha = 0 esperando, 1 sem referência, medida FALHOU. app/folha/porta_export.py:1282-1287. Estimativa 25–40 linhas de produto, 25–45 de teste [nao verificado].
- B5. O PDF sobrescreve o ID por matrícula, inclusive com retidos. O parser também sobrescreve o nome pelo último cadastro. app/folha/validacao_pdf.py:68-75,105-113, app/folha/pdf_export.py:120-124,149-154. A edição aceita código numérico sem unicidade. app/colaboradores/views.py:1512-1514,1581-1590, app/colaboradores/models.py:311-315. RED: pendente emissora e retida com mesma matrícula, marca e referência da emissora; duas emissoras, ambiguidade declarada. Transportar proveniência de quem efetivamente produziu linhas, app/folha/export.py:830-855. Estimativa 25–45 linhas de produto, 35–60 de teste [nao verificado].

Censo adicional:

- Retrato, PDF, Raio-X, gestão e gaveta pessoal, sim. app/folha/views_retrato.py:210-214,341-351,497,580-597, app/folha/views_gestao.py:68-83,100-103,180.
- Ranking HE e apuração individual, sim. app/folha/services/ranking_he.py:134-197,238-245.
- Rescisão HTML/PDF, sim. app/templates/folha/_rescisao_posicao.html:30-39,52-54, app/folha/views_rescisao.py:90-103.
- Horas, inconsistências, extrato parcial HTML/CSV, sim. app/relatorios/views.py:65-84,116-161,192-217,595-663.
- Ranking furos HTML/PDF, sim. app/relatorios/views.py:1757-1808,1825-1831.
- Pendências cadastro/espelho, sim para linhas existentes. A seleção antecede a marca, portanto omite pendentes sem outro motivo. app/relatorios/views_pend.py:35-47,84-105, app/relatorios/pendencias.py:123-134,169-180.
- Prévia TXT/Raio-X/retidos, não para primeira conta. O universo só contém mensais. app/folha/fora_da_folha.py:147-151, app/folha/views.py:412-422,505,780. A tela sem mensal recusa genericamente, sem botão que alcance o POST com a frase correta. app/folha/views.py:248-253,577-590. RED: GET da empresa sem mensal, aviso conta chegando, zero elegíveis, botão ausente; após baixa, botão disponível.
- Prévia de proposta tem marca na linha/CSV, mas inclui os números no agregado e omite pendente sem mensal. app/folha/previa.py:50-57,119-151, app/folha/views.py:886-903,929-937,949-961.
- Central e relatórios, contador HE e gaveta, não. A fotografia ignora `conta_pendente`. app/ponto/services/gestao_he.py:484-542, app/chamados/views.py:846-869. Manter o recorte do ato de decidir pelo produtor real, app/ponto/services/gestao_he.py:422-452.
- Prontidão API e inteligência contam elegibilidade do TXT como antes, sem aviso de espera. app/api/views_mensageria.py:265-319, app/inteligencia/calculadores.py:208-231,269-291. Alcance contratual de novo aviso nesses leitores [nao verificado].

## 28/12 12:24 · sessao 6b47116abc6a · - · - · origem=Ronald (tmux)

B4 confirmado. A rota `app/relatorios/urls.py:36` carrega todas as evidências em `app/relatorios/furos.py:156-177`, mas HTML e PDF cortam após 12 e omitem o aviso na pendência (`app/templates/relatorios/furos.html:46`, `app/relatorios/furos_pdf.py:76-78`). Regressão da volta 1 demonstrada pelo x_5. RED com 13 evidências exige todas publicadas, marca e quantidade individual vazia.

Outras faltas verificadas:

- Ranking de furos. Composição e indicadores de escala incompatíveis com o recorte pendente (`app/relatorios/views.py:1753-1769,1829`, `app/escala/services/furos_diarios.py:286-295`). Filtro HTML diverge do recorte servidor (`app/templates/relatorios/ranking_furos.html:106`, `app/relatorios/views.py:1770-1771`).
- Relatório de pendências do espelho. O mapa existe antes da seleção, mas pessoa pendente sem fotografia ou furo não entra (`app/relatorios/views_pend.py:34-50,97-106`, `app/relatorios/pendencias.py:169-176`).

Estimativa dos três reparos: 36–72 linhas de produto e 75–120 de testes [nao verificado]. [nao verificado]

Os relatórios mensais, inconsistências e extrato CSV/HTML, painel supervisor, painel inteligência, gavetas inteligência, fio individual e PDF individual/livre apresentam a marca ou recorte financeiro conforme as referências já transmitidas à consolidação.

## 28/12 12:20 · sessao 0df1692fd5a1 · CENTRAL-DE-ACAO-LISTA-F4 · construtor · origem=Code

RESUMO: verde | produto 13 de 25, teste 15 de 15 | proximo: Code confere RED e mutantes, opus verifica | onde: bin/atomicidade_da_porta.py:97

### Antes e depois

| Trava | Antes | Depois | Consultas antes → depois |
|---|---|---|---|
| Tipo de escala | Atomic condicional | `atomic(savepoint=False)` | 1 → 1 |
| Controle | Atomic do chamador | `@transaction.atomic` na função | 1 SELECT + 1 UPDATE → iguais |
| Vínculos | Atomic condicional | `atomic(savepoint=False)` com `.first()` dentro | 1 → 1 |

Referências: `app/chamados/services/limbo_folgas.py:101`, `app/chamados/services/lista_resolver_lavrada.py:354`, `app/chamados/views.py:487`.

**Ordem e consultas preservadas por leitura estática.**

- Empresas do template: 1 → 1. `limbo_folgas.py:104`
- Trava da primeira empresa: 1 → 1. `limbo_folgas.py:109`
- Trava `nowait` das demais: 1 → 1, com o mesmo savepoint e a mesma mensagem de recusa. `limbo_folgas.py:111`
- Trava das demais empresas: 1 → 1 por empresa. `limbo_folgas.py:120`
- Fora da Resolver, permanecem as consultas sem as travas condicionais. `limbo_folgas.py:99`, `views.py:483`

### Varredor

Antes (rc 1):

```text
select_for_update: total=77 sob_atomic=74 arquivos=33 VIOLACAO=3
```

Depois (rc 0):

```text
select_for_update: total=77 sob_atomic=77 arquivos=33 VIOLACAO=0
```

Testemunha: `bin/atomicidade_da_porta.py:97`.

### RED e mutantes

- **S1:** retirar individualmente cada novo `atomic` deve devolver a respectiva violação ao varredor.
- **Teste Django:** simula uma escrita seguida de recusa da trava, exige o desfazer e verifica que a emissão devolve `False`. Retirar o decorador de `_invalidar_controle` deve fazer a versão alterada sobreviver e reprovar o teste. `app/chamados/tests/test_lista_resolver_lavrada.py:320`

### Pendências de verificação

Execução do teste Django, mutantes, selo integral, contagem de consultas em execução e comportamento concorrente real: [nao verificado]. [nao verificado]

Certificação reservada ao Code e ao opus verificador.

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

_7986 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
