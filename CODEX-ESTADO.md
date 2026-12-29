# CODEX-ESTADO

> Ultima resposta processada: **29/12/2026 09:14** · publicado em **29/12/2026 09:16** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 29/12 09:14 · sessao 4e2fe6300d7f · ESCOPO-POR-BASE · leitura · origem=Code

RESUMO: mesma classe sim | decisao: volta | bloqueia 1 | fila 3 | onde: app/core/middleware.py:11

1. **Mesma classe.** x_2 diz “Conta Campo com sessão anterior consegue entrar no site”. x_3 diz “A sessão pode renascer entre a migration e a recarga”. Ambos tratam da aceitação de sessão de conta Campo.

2. **Impacto.** Hoje, 0 contas e 0 colaboradores. No instante do pouso, também 0, pois nenhuma conta Campo nasce automaticamente. Após criações manuais, quantidade [nao verificado]. Zero minutos de folha e nenhuma competência afetada (x_5_fatos.txt:1,6; x_1_corte.txt:3,8; CLAUDE.md:250-269). [nao verificado]

3. **Produtor.** A sequência literal de x_3 exige:
   - Criar Campo, ato permitido após o pouso (app/colaboradores/services/contas_setores.py:315-330).
   - Desfazer a migration manualmente, sem porta de tela ou cron (x_5_fatos.txt:4-5).
   - Voltar o código, habilitar a conta, dar senha, entrar e emitir token, usando as portas antigas (x_4; app/core/admin.py:163-229).
   - Reaplicar a migration e consumir o token antes da recarga, em 120 segundos (bin/deploy.sh:294-305; app/core/models.py:398).
   - Há, porém, outra possibilidade: a volta normal conserva a migration aplicada. O código anterior pode habilitar uma Campo já criada, e a volta ao código novo pode conservar sua sessão sem repetir o UPDATE. Reprodução [nao verificado] (x_5_fatos.txt:4; x_4; app/colaboradores/migrations/0064_conta_campo.py:98-105).

4. **DECIDIDO PELA LEI CLAUDE.md:169-171: volta | contestável.** A reversão manual isoladamente iria para a fila. A possibilidade pela volta normal impede demonstrar ausência de produtor. Cabe no teto, com 27 linhas de produto disponíveis e uma volta (x_5_fatos.txt:3).
   - Cura proposta em até 10 linhas: na recuperação do usuário da sessão pelo backend Django, aplicar `exclude(conta_de_campo(filtro=True))` à consulta já existente e encaminhar as sessões do backend antigo ao mesmo leitor. Preserva uma única consulta e recusa qualquer sessão Campo (app/colaboradores/mixins.py:340-345; app/config/settings/base.py:60-61). Implementação e prova [nao verificado].
   - A guarda atual lê a marca de troca obrigatória e libera `/hora/`. A marca é gravada na entrada pelo signal. Acrescentar apenas outra marca deixaria descobertas sessões nascidas pelo código anterior (app/core/middleware.py:11-15; app/core/signals.py:75-88).

5. **Segundo item da fila.** Mesma dúvida sobre a reversão normal. O UPDATE conserva os privilégios apontados, e o desligamento preserva superusuários. Mantenho o saneamento na fila, conforme os bloqueios expressos no corte. (app/colaboradores/migrations/0064_conta_campo.py:100-104; app/core/credenciais.py:422-435; x_1_corte.txt:14).

## 29/12 09:08 · sessao ebb9612f12f7 · ESCOPO-POR-BASE · verificador · origem=Code

RESUMO: bloqueia 1 | fila 3 | commit bd2e70329dfc6b550ba095e60daf7387a58f23d3 | proximo: fechar a guarda de sessão Campo | onde: app/core/middleware.py:11

**BLOQUEIO 1 — A sessão pode renascer entre a migration e a recarga.**

- A 0064 invalida as sessões anteriores pela mudança da senha, mas conserva os tokens WebView ainda não consumidos. `app/colaboradores/migrations/0064_conta_campo.py:100-104`.
- Sequência reproduzível pelas portas de produção: criar CAMPO01, voltar à 0063 e ao código anterior, habilitar a conta pelo `/admin/`, entrar e concluir a troca obrigatória de senha. Emitir um token por `/api/webview/token/`. Reaplicar a 0064 e, antes da recarga, consumir o token pelo `/webview/entrar/`, dentro dos 120 segundos de validade. O código anterior cria uma sessão com o hash da senha já alterada pela migration. Após a recarga, `GET /hora/` continua autenticado. `app/core/admin.py:162,211`, `app/api/views.py:3022-3056`, `app/core/models.py:398`, `app/core/views.py:1285-1295,19-30`, `app/core/middleware.py:11-24`, x_4.
- RED que falharia: estender `MigrationTest.test_r7_ida_volta_e_ida_conservam_periodos_e_unicidades` para consumir um token legado entre migrate e recarga e exigir recusa em `/hora/`. O teste atual consulta apenas a sessão anterior à migration. `app/colaboradores/tests/test_contas_setores_catalogo.py:444-466`.
- Reprodução executada e ocorrência em produção [nao verificado].

**Conferência da volta 1**

1. Sessões anteriores ao UPDATE perdem validade. JWT, renovação, novos logins e consumo WebView pelo código novo recusam Campo. Contas comuns, superusuários internos e titulares externos de contas internas ficam fora do UPDATE. Nenhum gatilho declarado na cópia impede essa atualização. `app/colaboradores/migrations/0064_conta_campo.py:100-104`, `app/colaboradores/migrations/0061_contas_e_setores.py:101-147`, `app/api/credencial.py:114,190`, `app/core/views.py:1287`.
2. Compatibilidade do escritor interno antigo resolvida. O `db_default='interna'` permanece no banco e coincide com a espécie esperada pelo gatilho. Há teste de inserção sem a coluna. `app/colaboradores/migrations/0064_conta_campo.py:16-20,96-97`, `app/colaboradores/tests/test_contas_setores_catalogo.py:456-458`.
3. Frase e Soltar ajustados. Nenhuma referência executável obsoleta localizada na busca. A gaveta e a linha ocultam Soltar quando a carga é zero. `app/colaboradores/services/contas_setores.py:91`, `app/templates/core/partials/_supervisor_gaveta.html:34-43`, `app/templates/core/partials/_supervisores_linha.html:9`.
4. Compactação sem enfraquecimento identificado nas asserções de recusa, tuplas, permissões, desligamento e preparação das corridas. A classificação recusada ganhou conferência do estado do banco. `app/colaboradores/tests/test_contas_setores_escritor.py:416-422`, `app/colaboradores/tests/test_ligacao_conta.py:551-637`, `app/core/tests/test_contas_setores_tela.py:104-117`, `app/colaboradores/tests/test_desligamento_bloqueia_conta.py:39-44`.
5. As duas famílias de regras de `estrutura.py` coexistem. Os imports, a guarda da entrega da folha e as regras da espécie estão presentes. `app/colaboradores/services/estrutura.py:14-59,443-461,501-618`.
6. A 0064 depende corretamente da 0063, que cria somente `ContaPraca`. O SQL da 0064 opera sobre tabelas anteriores. `app/colaboradores/migrations/0063_conta_praca.py:6-19`, `app/colaboradores/migrations/0064_conta_campo.py:74-116`.
7. Nos demais arquivos indicados, nenhuma perda, duplicação ou inversão de regra identificada contra x_4. Equivalências de direitos, escritores, quadro, desligamento e proteções administrativas estão presentes. `app/colaboradores/mixins.py:349-365`, `app/colaboradores/services/contas_setores.py:269-429`, `app/core/views_contas_setores.py:466-520`, `app/colaboradores/services/desligamento.py:187-197,244-245`, `app/core/admin.py:140-258`.
8. Comparação independente contra o commit-base e os testes do diagrama [nao verificado]. A cópia está sem metadados Git. [nao verificado]

**Fila — três registros**

- **Construtor:** repor as provas concorrentes de Soltar com chegada de posto e Soltar cruzado nas duas ordens. A recusa permanece implementada. `app/core/views_supervisao_campo.py:159-169`, `app/core/tests/test_supervisao_campo.py:604-625`.
- **Construtor:** ampliar o saneamento e a prova de reaplicação. O UPDATE conserva `is_superuser`, grupos e marca obrigatória eventualmente adquiridos por Campo durante uma reversão. O desligamento ainda preserva contas superusuárias. `app/colaboradores/migrations/0064_conta_campo.py:100-102`, `app/core/credenciais.py:422-435`.
- **Coordenação:** a escolha do juiz derivado está registrada no RELATO. Registro específico do teclado alfanumérico no BACKLOG [nao verificado]. `app/docs/RELATO.md:27961`.

Da fila anterior, compatibilidade do escritor interno, acabamento e numeração foram resolvidos. Nenhum dos itens 2 a 5 virou bloqueio. `app/colaboradores/migrations/0064_conta_campo.py:92-97`, `app/colaboradores/services/contas_setores.py:91`, `app/templates/core/partials/_supervisor_gaveta.html:34-43`.

Suíte, bateria, 62 defeitos plantados, sonda dos donos dos postos e leitura final [nao verificado]. [nao verificado]

## 29/12 09:07 · sessao ecb4f9740426 · FOLGA-NO-RESOLVER-DIA · verificador · origem=Code

RESUMO: verde | fila 1 | commit 35c06abfcc09bb49998f736d571c0a637ee6dc4b | proximo: suíte inteira e leitura final | onde: app/chamados/tests/test_o44_tranca_nao_barra_o_toque.py:382

**1. Ponto de x_2 fechado.** A licença acrescenta exclusivamente o par `ausencia.py` e `competencia_trancada`. Os demais leitores continuam sujeitos ao O44. O selo trabalha por arquivo e nome do juiz. `app/chamados/tests/test_o44_tranca_nao_barra_o_toque.py:382,445`

A recusa acontece dentro da transação, depois da guarda anterior e antes da escrita, exclusivamente no caminho do Desfazer do abono marcado. `app/ponto/services/ausencia.py:1262,1308-1324`

**2. Teste encurtado.** As duas operações reunidas na linha 255 preservam a preparação e a conferência do sucesso. Permanecem as verificações de mensal aberto, ausência de TXT, recusa exata, preservação do abono e da célula, cancelamento da falta comum e Desfazer após reabertura. `app/ponto/tests/test_folga_no_resolver_dia.py:254-271`
Comparação integral com a versão anterior à volta: [nao verificado].

**3. Selos vizinhos.** Nenhuma regressão identificada nos contratos localizados.

- Competência pelo fato, sem mês civil: `app/ponto/tests/test_contract_competencia_nao_e_mes_civil.py:92-115`.
- Leitura da tranca pelo juiz, sem consulta paralela ao ORM: `app/ponto/tests/test_marco_da_competencia.py:128-135`.
- Autoridade única do fechamento: `app/core/juizes.py:1416-1451`.
- Composição da competência restrita aos quatro sítios declarados: `app/chamados/tests/test_e4c_f8_competencia_guardada_do_dia.py:62-80`.
- Recusas: o selo da API fiscaliza as respostas HTTP, e o contrato de texto do admin consta encerrado. `app/api/tests/test_ausencia_4xx_com_motivo.py:172-194`, `app/docs/BACKLOG.md:834`.

**4. Teto cumprido.** Produto: 6 inserções e 1 remoção. Testes: 19 inserções mais 1 no O44, total 20. `x_3_diff.patch`, `app/ponto/services/ausencia.py:1315-1323`, `app/ponto/tests/test_folga_no_resolver_dia.py:254-272`.

**Prova fornecida:** 111 testes verdes e ambos os defeitos plantados detectados pelos testes esperados. `x_4_prova.txt:2-4`. [nao verificado]

**Fila (1):** aprovação no mesmo segundo, já remetida à fila pelo corte. Dono: construtor da obra FOLGA-NO-RESOLVER-DIA. `x_1_aval.txt:5`

Autenticidade do hash e suíte inteira: [nao verificado]. A cópia não possui metadados Git acessíveis. [nao verificado]

## 29/12 08:57 · sessao ab8067710f2e · ESCOPO-POR-BASE · construtor · origem=Code

**Volta 1 construída na cópia. Teto atendido.**

| Linhas adicionadas | Medido | Teto |
|---|---:|---:|
| Produto | 423 | 450 |
| Testes | 550 | 550 | [nao verificado]

Medição pelo `git diff --numstat 28c6384d6 -- app`. As conferências existentes foram compactadas para acomodar os REDs.

**RED-CERTO — mutantes para a sessão conferir**

| RED | Mutante que deve fazê-lo falhar |
|---|---|
| R1 | Retirar o `UPDATE auth_user` da migration. A sessão anterior continua válida. `test_contas_setores_catalogo.py:446` |
| R2 | Retirar o `db_default` da migration. O INSERT sem espécie falha. `test_contas_setores_catalogo.py:458` |
| R3 | Restaurar a frase antiga. `test_contas_setores_escritor.py:420` |
| R4 | Voltar a renderizar Soltar quando há zero postos. `test_supervisao_campo.py:566` |

A cura da sessão e da senha está em `app/colaboradores/migrations/0063_conta_campo.py:100`. A busca estática não encontrou gatilho impeditivo em `auth_user`. Banco real [nao verificado].

`git diff --check` passou. Suíte, REDs e mutantes ficaram para certificação pela sessão, conforme solicitado [nao verificado]. [nao verificado]

LEI-AKITA: origem=0063_conta_campo.py:100, testemunha=setor CAMPO da ContaEquipe, RED=R1 a R4, quem-mais-le=portas de autenticação, juízes novos=0, padrão=Single Source of Truth.

## 29/12 08:51 · sessao 24e5477f245a · FOLGA-NO-RESOLVER-DIA · construtor · origem=Code

Correção aplicada nos dois arquivos da cópia. [nao verificado]

- Leitor declarado em `PERMITIDO`, com motivo e corte, em 120 colunas. `app/chamados/tests/test_o44_tranca_nao_barra_o_toque.py:382`
- Caso reduzido em uma linha, preservando todas as conferências. `app/ponto/tests/test_folga_no_resolver_dia.py:255`

**Teto conferido pelo `git diff --numstat 4c0b29d8a -- app`**

| Arquivo | Linhas somadas |
|---|---:|
| `ausencia.py` | 6 |
| `test_o44_tranca_nao_barra_o_toque.py` | 1 |
| `test_folga_no_resolver_dia.py` | 19 |
| Total de testes | **20/20** | [nao verificado]

**Mutantes para o RED**

- R1: remover a entrada da linha 382. O selo deve acusar o leitor de `competencia_trancada`.
- R2: remover a guarda de `ausencia.py:1322-1323`. O teste deve falhar pela ausência da recusa esperada. [nao verificado]

Suíte, compilação e mutantes reservados à sessão. Resultados [não verificado]. [nao verificado]

## 29/12 08:43 · sessao 7f673003afc3 · ESCOPO-POR-BASE · verificador · origem=Code

RESUMO: bloqueia 1 | fila 5 | commit 2a247dcdb894cc473192e2bbe30bbca860b3c5d9 | proximo: corrigir a guarda de sessão existente | onde: app/core/middleware.py:11

**BLOQUEIO 1 — Conta Campo com sessão anterior consegue entrar no site.**

- Sequência reproduzível pelas portas de produção: criar CAMPO01 vaga, reverter para 0062 e recarregar o código anterior. Pelo `/admin/` anterior, marcar staff, definir senha e entrar pelo site. Reaplicar 0063 e recarregar conservando a sessão. A migration preserva o usuário e sua credencial. `app/colaboradores/migrations/0063_conta_campo.py:94`, `app/core/admin.py:155,211`, conforme as alterações de x_4.
- A sessão existente passa pelo middleware de autenticação. `GET /hora/` exige somente usuário autenticado e devolve JSON. Não há guarda de espécie nesse percurso. `app/config/settings/base.py:57-67`, `app/core/middleware.py:11`, `app/core/views.py:19-30`.
- RED que falharia: acrescentar à fixture com sessão Campo já aberta um GET em `/hora/`, exigindo recusa. O teste existente verifica apenas a troca de senha dessa sessão. `app/core/tests/test_chave_contas.py:911-922`. Execução e existência de sessão Campo em produção [nao verificado].

**Conferência dos seis itens do corte**

1. **Cumprido.** Unicidade por pessoa e espécie, titular único por conta, recusa de externo em Campo e identidade imutável protegida pelo banco. `app/colaboradores/models.py:688-703`, `app/colaboradores/migrations/0063_conta_campo.py:6-51`, `app/colaboradores/migrations/0060_contas_e_setores.py:101-119`.
2. **Parcial.** CAMPO nasce ativa, sem senha utilizável, sem staff e sem concessão de acesso integral. Atos próprios e desligamento das duas contas fecham. Ressalva do bloqueio acima. `app/colaboradores/services/contas_setores.py:315-330`, `app/core/credenciais.py:345-365,422-502`, `app/colaboradores/services/desligamento.py:187-197,244-245`.
3. **Cumprido.** O juiz deriva `gestao_campo` da ligação Campo viva e ativa pelo login pessoal. Direito direto, grupo e permissões legadas tornam-se inertes para essa ação. Superusuário ativo permanece autorizado. `app/colaboradores/mixins.py:349-365`.
4. **Cumprido.** Quadro, destinos, gaveta, Soltar e Desfazer seguem a espécie Campo. A liberação de conta interna independe dos postos. `app/core/views_supervisao_campo.py:48-72,91-101,153-169`, `app/colaboradores/services/estrutura.py:231-244,495-523`.
5. **Cumprido na configuração atual.** Campo fica com Minha equipe. SUP e GER perdem essa concessão na sombra. As demais permissões efetivas continuam pela fonte legada. `app/colaboradores/migrations/0063_conta_campo.py:74-81`, `app/core/views_contas_setores.py:281-295,318-328`, `app/colaboradores/queries.py:114-117`.
6. **Cumprido na dependência de acesso.** Ícone e página consultam `tem_acao`. A implementação das três novas telas e seu recorte ainda são [nao verificado]. `app/api/painel_do_app.py:58`, `app/core/views_gestao_campo.py:9-16`.

**Caso de origem e independência**

- As duas ordens de bloqueio fecham pela leitura do código e pelas asserções dos testes. A espécie interna conserva credenciais, direitos e ligação, enquanto a Campo determina acesso móvel e elegibilidade para postos. DP isolada não entra no universo Campo. `app/colaboradores/tests/test_contas_setores_escritor.py:457-489`, `app/core/tests/test_gestao_campo.py:82-107`.
- Criar, atribuir, trocar, liberar, praças, bloquear e reativar operam sobre a conta indicada. As consultas de titular distinguem espécies. As travas transacionais alcançam ambas as ligações quando necessário para serializar atos. `app/colaboradores/services/contas_setores.py:269-290,334-429`, `app/colaboradores/services/estrutura.py:428-493`.
- Desligamento bloqueia ambas na mesma transação. Readmissão restaura somente o login pessoal. `app/colaboradores/services/desligamento.py:187-197,244-245,333-350`.
- Histórico reúne os períodos por pessoa e identifica o código de cada conta no detalhe. `app/core/atos_de_gestao.py:678-722`.

**Portas e direitos**

- Site, login API nos dois kernels, JWT antigo e renovação, emissão e consumo de token webview possuem recusa explícita. `/admin/` recusa login, edição, senha e exclusão individual ou em lote. `app/api/login_helpers.py:156`, `app/api/views.py:121,227,3043`, `app/api/views_core.py:170,206`, `app/api/credencial.py:114`, `app/core/views.py:1269`, `app/core/admin.py:140-154,211-258,283`.
- `is_admin_user` exclui Campo individualmente e em lote. `contas_de_gestao` herda a exclusão. Os destinatários de avisos examinados selecionam grupos administrativos ou staff, que Campo nasce sem possuir. `app/api/login_helpers.py:95-106`, `app/colaboradores/services/estrutura.py:327-333`, `app/chamados/push_utils.py:81-110`.
- Demais direitos de `tem_acao` preservados, inclusive equivalências e recorte de escalas. `app/colaboradores/mixins.py:349-365`, `app/core/tests/test_chave_contas.py:935-955`.

**Postos, migration e concorrência**

- A 0063 conserva postos e usuários. A troca de restrição é atômica, e a alteração do padrão de fábrica desativa e restaura o gatilho sob trava exclusiva. O teste cobre ida, volta e recusa de reversão com duas ligações vivas. `app/colaboradores/migrations/0063_conta_campo.py:65-113`, `app/colaboradores/tests/test_contas_setores_catalogo.py:437-458`.
- Duas atribuições da mesma espécie são barradas pelo banco. Atribuição e bloqueio, desligamento e reativação passam pelas travas dos respectivos escritores. `app/colaboradores/tests/test_ligacao_conta.py:410-415`, `app/colaboradores/services/estrutura.py:221-238,371-395`, `app/colaboradores/services/contas_setores.py:269-290`. Prova concorrente específica destes últimos casos [nao verificado].
- A sonda fornecida registra 216 postos ativos, cinco com dono, um dono distinto, uma ligação, um direito direto pessoal e dez superusuários ativos. `x_3_producao_hoje.txt:3-9`. Identidade comum entre esses conjuntos [nao verificado].

**Fila — cinco registros**

1. **Construtor — compatibilidade durante a recarga.** A 0063 acrescenta campo obrigatório com `default` de modelo, sem `db_default` persistente. O escritor antigo insere sem espécie. A inserção pode falhar nesse intervalo. RED com modelo histórico 0062 após migrate. `app/colaboradores/migrations/0063_conta_campo.py:96-97`, `app/colaboradores/services/estrutura.py:446-447`, x_4.
2. **Construtor — testes retirados.** Repor prova de Soltar concorrendo com chegada de outro posto e de Soltar cruzado nas duas ordens. A proteção permanece relevante. O teste sequencial de tela vencida cobre apenas parte desse universo. `app/core/views_supervisao_campo.py:159-169`, `app/core/tests/test_supervisao_campo.py:602-625`, x_5.
3. **Construtor — acabamento.** A mensagem de classificação ainda diz que Campo não recebe contas. A gaveta oferece Soltar mesmo com zero postos. `app/colaboradores/services/contas_setores.py:86-91`, `app/templates/core/partials/_supervisor_gaveta.html:34-42`.
4. **Coordenação — numeração.** A cópia contém 0063 dependente de 0062. Colisão com migration de outra obra viva [nao verificado]. `app/colaboradores/migrations/0063_conta_campo.py:91-92`.
5. **Coordenação — registros.** Formalizar a escolha do juiz derivado no RELATO e o teclado alfanumérico no BACKLOG. Registro final desses dois pontos [nao verificado].

Leitura exclusivamente estática. Confirmação independente do hash Git, resultados de r_tc8m e r_tc9, suíte, bateria e sonda de pouso [nao verificado]. [nao verificado]

## 29/12 08:36 · sessao 559caf682937 · PILHA-DA-BATIDA-RECALCULO-INLINE · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 3 | commit 3acf8396c6d468c045d9ebc69b1cdf7f28ef1aec | proximo: suíte inteira | onde: app/colaboradores/services/estrutura.py:95

### 1. Funções transferidas

- As quatro conservam os predicados e retornos de x_7, inclusive o limite de cinco tentativas. `app/ponto/services/conta_pendente.py:50-107`.
- Consumidor, recuperação, vigia e tela de saúde usam os endereços novos. Nenhum chamador encontrado no endereço antigo. `app/chamados/reconciliador.py:1784,1818`, `app/chamados/management/commands/reconciliar_chamados.py:59`, `app/core/views_config.py:611`.
- O teste acrescentado exige que a obrigação excepcional da saída noturna pertença à competência do turno. `app/ponto/tests/test_conta_pendente.py:64-83`.

### 2. Folga e abono

- Conservados o veto da folga lançada, a oferta de abono e o juiz do Resolver dia. `app/colaboradores/services/calendario.py:114-138,1072-1088`.
- A falta coberta por abono integral continua excluída do desconto, respeitando a vigência de 12/2026, no TXT, mensal e cartão. O leitor pendente conserva essa autoridade. `app/folha/export.py:130-160,924-930`, `app/ponto/services/fechamento.py:1181-1184`, `app/relatorios/cartao_pela_celula.py:70-102,370-412`.
- Espelho conserva o número lavrado com a marca de pendência. ADMIN e Folgas permanecem disponíveis pelos respectivos predicados. `app/ponto/services/espelho.py:178-188`, `app/chamados/views_resolver.py:70-103`.

### 3. Cadastro e chave desligada

- Na edição, data, corte e chave participam da mesma transação, com trilhas próprias. A chave exige superusuário ativo. `app/colaboradores/services/estrutura.py:66-122`.
- As portas de perfil, setor e senha conservam seus controles de acesso. `app/colaboradores/views.py:1790-1818,1899-1918`, `app/core/views_usuarios.py:204-231`. Equivalência integral das telas anteriores [nao verificado].
- Chave desligada segue pelo escritor anterior. O selo compara consultas, resposta, callbacks e mensal nas três portas, exigindo exatamente uma leitura adicional. `app/ponto/registro_batida.py:171-188`, `app/ponto/tests/test_selo_chokepoint_escrita.py:588-632`. Execução [nao verificado].

### 4. Troca de código e proibidos

- Os dois suspeitos importam nomes do retrato no topo, mas ambos são carregados pelo registro das URLs da Folha. `app/folha/views_gestao.py:20-29`, `app/folha/views_retrato.py:49-55`, `app/folha/urls.py:2`, `app/config/urls.py:36`. Presença desses nomes na memória do processo anterior [nao verificado].
- As transferências usam imports locais e a guarda financeira continua sendo consultada pelo escritor. `app/chamados/reconciliador.py:1784,1818`, `app/ponto/services/fechamento.py:1128-1149`.
- A chave exige gravação explícita para ficar ligada. `app/colaboradores/services/estrutura.py:81-91`, `app/ponto/registro_batida.py:171-174`. Estado em produção, ausência de alteração integral do motor e identidade Git independente [nao verificado].

### 5. Fila

1. **Code:** contador de referência ausente omitido pelo painel, aceito em x_3. `bin/placar_code.sh:330-332`.
2. **Ponto:** corrida entre reabertura individual e tranca, aceita em x_3. `app/ponto/views.py:1450-1453,1549-1568`.
3. **Cadastro:** na criação da empresa, o corte é gravado sem trilha explícita própria. É uma lacuna anterior à junção, conforme x_6. `app/colaboradores/services/estrutura.py:95-99,117-119`.

Nenhum bloqueio novo demonstrado pelos seis pontos examinados. A suíte inteira, a sombra e a leitura final permanecem posteriores [nao verificado]. [nao verificado]

## 29/12 08:33 · sessao 8cf50433ab57 · PILHA-DA-BATIDA-RECALCULO-INLINE · verificador · origem=Code

RESUMO: verde | proximo: rodar a medida | onde: app/folha/export.py:864

- A e D ficam com a chave desligada. B recebe a chave por SQL em todas as empresas do lateral (app/ponto/registro_batida.py:171-187, app/core/models.py:251-274).
- Duas rodadas completas de cada jeito, em ordem ADBBDA, com teto de 2.400 s. A medida anterior gastou 597 s somente no preparo. Caberem nove rodadas está [nao verificado].
- O cron chama `consumir_eventos_celula` a cada 60 s, com seu prazo original de 45 s (app/chamados/management/commands/consumir_eventos_celula.py:18-31, app/chamados/reconciliador.py:1545).
- A chegada da conta é medida após o commit do consumidor, pois o instante entregue ao escritor antecede o recálculo (app/chamados/reconciliador.py:1780-1813).
- O TXT usa uma fotografia transacional consistente, com o recálculo de leitura e os mesmos objetos entregues ao classificador e ao montador pelo botão (app/folha/views.py:265-317).
- A fila medida inclui todos os eventos novos e as obrigações financeiras das pessoas da rajada. O estoque ordinário herdado é informado separadamente (app/chamados/reconciliador.py:1581-1587).
- A comparação abrange os campos do mês e do dia, incluindo JSON e status, excluídos IDs e carimbos (app/ponto/models.py:286-484).
- Para a equivalência temporal de D, adotei como limite superior a variação observada nas duas rodadas A, descontado o tempo da consulta da chave. Tolerância previamente avalizada [nao verificado].
- O tempo medido continua sendo o da porta Python, como em x_1. Tempo HTTP, disponibilidade das duas árvores, execução e resultados da medida [nao verificado].

```python
<<<<<<< VELHO
TETO = 5700
PRAZO_PREPARO = 2700  # 986 pedidos herdados da copia da noite
=======
TETO = 2400
PRAZO_PREPARO = 650
>>>>>>> NOVO

<<<<<<< VELHO
RODADAS = os.environ.get("PILHA_RODADAS", "ABABAB")
=======
RODADAS = "ADBBDA"
>>>>>>> NOVO

<<<<<<< VELHO
    exigir(jeito in ("P", "A", "B"), "jeito invalido")
=======
    exigir(jeito in ("P", "A", "D", "B"), "jeito invalido")
>>>>>>> NOVO

<<<<<<< VELHO
    from colaboradores.services.estrutura import atualizar_empresa
=======
    from django.core.management import call_command
    from io import StringIO
    from types import SimpleNamespace
>>>>>>> NOVO

<<<<<<< VELHO
    from django.contrib.auth.models import User
    chefe = User.objects.filter(is_superuser=True, is_active=True).order_by("pk").first()
    exigir(chefe is not None, "sem administrador ativo")
    for empresa in empresas.values():
        # 7c4ae140b, estrutura.py:18-24: a chave so muda por administrador ativo e a partir do estado visto
        atualizar_empresa(empresa, batida_recalculo_na_fila=jeito == "B", ator=chefe,
                          fila_mostrada="1" if registro.batida_recalculo_na_fila(empresa.pk) else "0")
        exigir(registro.batida_recalculo_na_fila(empresa.pk) == (jeito == "B"),
               "chave nao gravada")
=======
    # app/core/models.py:251-274
    # app/ponto/registro_batida.py:171-174
    with transaction.atomic(), db.cursor() as c:
        c.execute("SELECT current_database(), current_schema()")
        exigir(c.fetchone() == (banco, "juliani"), "alvo da chave errado")
        c.execute("""
            INSERT INTO core_parametrosistema
                (empresa_id, chave, valor, descricao, atualizado_em)
            SELECT id, 'batida_recalculo_na_fila', %s, '', now()
              FROM colaboradores_empresa
            ON CONFLICT (empresa_id, chave)
            DO UPDATE SET valor = EXCLUDED.valor,
                          atualizado_em = EXCLUDED.atualizado_em
        """, ["1" if jeito == "B" else "0"])
        c.execute("""
            SELECT count(*)
              FROM colaboradores_empresa e
             WHERE NOT EXISTS (
                SELECT 1 FROM core_parametrosistema p
                 WHERE p.empresa_id = e.id
                   AND p.chave = 'batida_recalculo_na_fila'
                   AND p.valor = %s
             )
        """, ["1" if jeito == "B" else "0"])
        exigir(c.fetchone()[0] == 0, "chave incompleta")
>>>>>>> NOVO

<<<<<<< VELHO
    evento_real = registro._fechamento_por_evento
=======
    evento_real = registro._fechamento_por_evento
    dias_real = turnos.dias_do_salvamento

    def dias_observados(*args, **kwargs):
        dias = dias_real(*args, **kwargs)
        alvo = getattr(local, "dias_evento", None)
        if alvo is not None:
            dias = tuple(dias)
            alvo.update(dias)
        return dias

    turnos.dias_do_salvamento = dias_observados
>>>>>>> NOVO

<<<<<<< VELHO
    def evento_observado(colaborador, quando, motivo, **kwargs):
=======
    def evento_observado(colaborador, quando, motivo, **kwargs):
        original = getattr(local, "original", None)
        if original is None or not kwargs.get("criada"):
            return evento_real(colaborador, quando, motivo, **kwargs)

        dias = set(kwargs.get("dias_lavrados", ()))
        if kwargs.get("data_turno") is not None:
            dias.add(kwargs["data_turno"])
        local.dias_evento = dias
        try:
            return evento_real(colaborador, quando, motivo, **kwargs)
        finally:
            local.dias_evento = None
            with mutex:
                dias_esperados[original] = (colaborador.pk, dias)

    def _antes_evento_observado(colaborador, quando, motivo, **kwargs):
>>>>>>> NOVO

<<<<<<< VELHO
            jeito == "A"
            and original is not None
=======
            original is not None
>>>>>>> NOVO

<<<<<<< VELHO
        retorno, vetos = mensal_real(
            mes, ano, *args, retornar_barrados=True, **kwargs)
=======
        queria_vetos = kwargs.pop("retornar_barrados", False)
        retorno, vetos = mensal_real(
            mes, ano, *args, retornar_barrados=True, **kwargs)
>>>>>>> NOVO

<<<<<<< VELHO
        transaction.on_commit(confirmar)
        return retorno
=======
        transaction.on_commit(confirmar)
        return (retorno, vetos) if queria_vetos else retorno
>>>>>>> NOVO

<<<<<<< VELHO
    def registrar_observado(*args, **kwargs):
=======
    def registrar_observado(*args, **kwargs):
        local.consultas = 0
        local.consultas_chave = 0
        local.chave_s = 0.0

        def capturar(execute, sql, params, many, context):
            chave = (
                "core_parametrosistema" in sql.lower()
                and "batida_recalculo_na_fila" in str(params)
            )
            local.consultas += 1
            local.consultas_chave += int(chave)
            t0 = time.monotonic()
            try:
                retorno = execute(sql, params, many, context)
            finally:
                if chave:
                    local.chave_s += time.monotonic() - t0
            if sql.lstrip().upper().startswith('INSERT INTO "PONTO_BATIDA"'):
                transaction.on_commit(
                    lambda: setattr(local, "commit_em", timezone.now()) [nao verificado]
                )
            return retorno

        with connections["default"].execute_wrapper(capturar):
            return registro.registrar_batida(*args, **kwargs)

    def _antes_registrar_observado(*args, **kwargs):
>>>>>>> NOVO

<<<<<<< VELHO
                    finalmente_placeholder
=======
>>>>>>> NOVO
```

```python
<<<<<<< VELHO
                        fim_porta = time.monotonic()
                    finally:
                        with mutex:
                            ativos -= 1
=======
                    finally:
                        fim_porta = time.monotonic()
                        resultado.update(
                            segundos=fim_porta - inicio,
                            consultas=local.consultas,
                            consultas_chave=local.consultas_chave,
                            chave_s=local.chave_s,
                        )
                        with mutex:
                            ativos -= 1
>>>>>>> NOVO

<<<<<<< VELHO
                        atraso_disparo=max(0, inicio - previsto),
=======
                        atraso_disparo=max(0, inicio - previsto),
                        resposta=digest((
                            nova.colaborador_id, nova.timestamp,
                            nova.tipo, nova.origem,
                            getattr(nova, "tipo_registro", None),
                            conflito is None,
                        )),
>>>>>>> NOVO

<<<<<<< VELHO
    def executar_cron():
=======
    conta_commit = {}
    consumir_real = reconciliador.consumir_eventos_celula

    if jeito == "B":
        # app/chamados/reconciliador.py:1780-1813
        consumir_pedido_real = reconciliador._consumir_recalculo_da_regen

        def consumir_pedido_observado(evento_id, agora):
            resultado = consumir_pedido_real(evento_id, agora)

            def confirmar():
                with mutex:
                    conta_commit.setdefault(evento_id, timezone.now())

            transaction.on_commit(confirmar)
            return resultado

        reconciliador._consumir_recalculo_da_regen = consumir_pedido_observado

    def consumir_observado(*args, **kwargs):
        r = consumir_real(*args, **kwargs)
        with mutex:
            cron["disparos"] += 1
            cron["falhas"] += r["falhas"]
            cron["eventos"] += r["eventos"]
        return r

    reconciliador.consumir_eventos_celula = consumir_observado

    def executar_cron():
        # app/config/crons.py:451
        # app/chamados/management/commands/consumir_eventos_celula.py:18-31
        conexao = None
        try:
            conexao = abrir("cron")
            pronta.wait(timeout=30)
            partida.wait()
            tick = 0
            while tick < JANELA and not parar.is_set():
                if parar.wait(max(0, inicio_monotono + tick - time.monotonic())):
                    break

                antes = cron["disparos"]
                call_command("consumir_eventos_celula",
                             stdout=StringIO(), stderr=StringIO())
                if cron["disparos"] == antes:
                    cron["pulou_trava"] += 1

                tick += 60
                while tick < JANELA and inicio_monotono + tick < time.monotonic():
                    cron["pulou_atrasado"] += 1
                    tick += 60
        except Exception:
            errar("cron")
            pronta.abort()
        finally:
            if conexao is not None:
                conexao.close()

    def _antes_executar_cron():
>>>>>>> NOVO

<<<<<<< VELHO
            "pedido_recalculo", "recalculado_em",
=======
            "pedido_recalculo", "criado_em", "recalculado_em",
>>>>>>> NOVO

<<<<<<< VELHO
    threads = [
        threading.Thread(target=executar_batidas, daemon=True)
=======
    def fila_viva():
        return reconciliador.eventos_pendentes(
            EventoCelula.objects.filter(pk__gt=ultimo_evento)
        ).count()

    def recorte_contas():
        colabs_lote = Colaborador.objects.in_bulk(
            {b.colaborador_id for b in lote}
        )
        chaves_lote = set()
        for cid, dias in dias_esperados.values():
            for d in dias:
                m, a = fechamento.competencia_do_fato(colabs_lote[cid], d)
                chaves_lote.add((cid, m, a))
        return colabs_lote, chaves_lote

    def pendencias_lote():
        from ponto.services.conta_pendente import conta_pendente
        colabs_lote, chaves_lote = recorte_contas()
        mapa = conta_pendente(
            pessoas=list(colabs_lote),
            competencias={(m, a) for _, m, a in chaves_lote},
        )
        return set(mapa) & chaves_lote

    def montar_txt():
        # app/folha/views.py:226-317
        # app/folha/export.py:864-932,955-1032
        from folha.export import (
            codigo_no_sistema_dominio, classificar_export,
            montar_linhas_export, validar_layout_dominio,
        )
        from ponto.services.conta_pendente import conta_pendente

        blocos = []
        pessoas_pendentes = set()
        pendentes_com_linha = set()
        pendentes_da_rajada = set()
        emitidas = set()

        with transaction.atomic():
            with db.cursor() as c:
                c.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ READ ONLY")

            colabs_lote, chaves_lote = recorte_contas()
            recortes = {
                (colabs_lote[cid].empresa_id, mes, ano)
                for cid, mes, ano in chaves_lote
            }
            exigir(bool(recortes), "TXT sem competencia")

            for eid, mes, ano in sorted(recortes):
                empresa = empresas[eid]
                empresa.refresh_from_db()
                codigo_no_sistema_dominio(empresa)

                gravados = FechamentoMensal.objects.filter(
                    colaborador__empresa_id=eid, mes=mes, ano=ano,
                    status__in=("aberto", "aprovado"),
                )
                exigir(gravados.exists(), "TXT sem fechamento gravado")

                fechs_lido = list(fechamento.recalcular_fechamento_mes(
                    mes, ano, empresa_id=eid,
                    somente_leitura=True, retornar_objeto=True,
                    propagar_falha=True,
                ).values())

                pendentes = conta_pendente(
                    pessoas=[f.colaborador_id for f in fechs_lido],
                    competencias={(mes, ano)},
                )
                itens = classificar_export(
                    empresa, mes, ano, fechamentos=fechs_lido,
                    abertos_gravados=dict(gravados.values_list(
                        "colaborador_id", "turnos_abertos"
                    )),
                    contas_pendentes=pendentes,
                )
                emissores = {}
                linhas, _ = montar_linhas_export(
                    empresa, mes, ano, itens=itens,
                    fechamentos=fechs_lido, emissores=emissores,
                )
                exigir(not validar_layout_dominio(linhas), "layout TXT invalido")

                com_linha = {
                    cid for por_matricula in emissores.values()
                    for cid in por_matricula
                }
                pend_ids = {cid for cid, _, _ in pendentes}
                pessoas_pendentes.update(pend_ids)
                pendentes_com_linha.update(pend_ids & com_linha)
                emitidas.update(com_linha)

                novos_pendentes = set(EventoCelula.objects.filter(
                    pk__gt=ultimo_evento,
                    colaborador_id__in=pend_ids,
                    pedido_recalculo__tipo="batida",
                    recalculado_em__isnull=True,
                ).values_list("colaborador_id", flat=True))
                pendentes_da_rajada.update(
                    novos_pendentes & com_linha & set(colabs_lote)
                )

                # A ordem retornada pelo montador e preservada.
                blocos.append((eid, mes, ano, tuple(linhas)))

        resumo = {
            "competencias": len(blocos),
            "linhas": sum(len(bloco[3]) for bloco in blocos),
            "pessoas_com_linha": len(emitidas),
            "pessoas_pendentes": len(pessoas_pendentes),
            "pendentes_com_linha": len(pendentes_com_linha),
            "pendentes_da_rajada_com_linha": len(pendentes_da_rajada),
            "sha256": digest(blocos),
        }
        return blocos, resumo

    txt_antes = None
    txt_depois = None
    txt_igual = False

    threads = [
        threading.Thread(target=executar_batidas, daemon=True)
>>>>>>> NOVO

<<<<<<< VELHO
        inicio_monotono = time.monotonic() + 61 - (time.time() + 1) % 60
=======
        inicio_monotono = time.monotonic() + 1
>>>>>>> NOVO

<<<<<<< VELHO
            time.sleep(.02)
=======
            if indice == n and len(respostas) == n:
                todas_gravadas = all("pk" in r for r in respostas)
                if jeito == "B" and txt_antes is None and todas_gravadas:
                    txt_antes = montar_txt()
                    if not txt_antes[1]["pendentes_da_rajada_com_linha"]:
                        errar("txt_sem_pendente_da_rajada")

                if fila_viva() == 0:
                    if jeito != "B":
                        break

                    novas_ids = [r["pk"] for r in respostas if "pk" in r]
                    sem_pedido = registro.batidas_sem_pedido_recalculo(
                        agora=timezone.now()
                    ).filter(pk__in=novas_ids).exists()
                    if not sem_pedido and not pendencias_lote():
                        break

            time.sleep(.02)
>>>>>>> NOVO

<<<<<<< VELHO
    boas = [r for r in respostas if "pk" in r]
=======
    exigir(not vivas, "threads residuais")
    observar_eventos()
    verificar_sessoes(db)

    fila_restante = fila_viva()
    if fila_restante:
        erros["fila_nova_viva"] += fila_restante

    contas_restantes = len(pendencias_lote()) if jeito == "B" else 0
    if contas_restantes:
        erros["contas_restantes"] += contas_restantes

    if jeito == "B" and txt_antes is not None:
        if not fila_restante and not contas_restantes:
            txt_depois = montar_txt()
            txt_igual = (
                txt_antes[0] == txt_depois[0]
                and txt_antes[1]["pendentes_da_rajada_com_linha"] > 0
                and txt_antes[1]["linhas"] > 0
            )
        if not txt_igual:
            errar("txt_divergente_ou_incompleto")

    boas = [r for r in respostas if "pk" in r]
>>>>>>> NOVO

<<<<<<< VELHO
        if jeito == "A":
=======
        if jeito in ("A", "D"):
>>>>>>> NOVO

<<<<<<< VELHO
        realizados = {
            (e["pedido_recalculo"]["mes"], e["pedido_recalculo"]["ano"])
            for e in pedidos
        }
        if not realizados <= comps or len(pedidos) != len(realizados):
            erros["cobertura_B"] += 1

        quitada = quitacoes_visiveis.get(r["pk"])
        if not comps or quitada is None or any(
            e["pk"] not in baixas_visiveis for e in pedidos
        ):
            censuradas += 1
            continue

        atrasos_visiveis.append((quitada - r["commit_em"]).total_seconds()) [nao verificado]
        if pedidos:
            atrasos.append((max(e["recalculado_em"] for e in pedidos)
                            - r["commit_em"]).total_seconds()) [nao verificado]
        else:
            sem_carimbo += 1
=======
        # app/ponto/services/conta_pendente.py:86-90
        from ponto.services.conta_pendente import dias_do_pedido

        realizados = {
            fechamento.competencia_do_fato(colabs[r["cid"]], d)
            for e in pedidos
            for d in dias_do_pedido(SimpleNamespace(**e))
        }
        inline = {
            (m, a) for m, a, ok, _ in mensais_a[original] if ok
        }
        quitada = quitacoes_visiveis.get(r["pk"])

        completas = (
            bool(comps)
            and realizados <= comps
            and (realizados | inline == comps or quitada is not None)
            and all(
                e["recalculado_em"] is not None
                and e["pk"] in conta_commit
                and e["processado_em"] is not None
                for e in pedidos
            )
            and (bool(pedidos) or quitada is not None)
        )
        if not completas:
            censuradas += 1
            continue

        for e in pedidos:
            segundos = (
                conta_commit[e["pk"]] - e["criado_em"]
            ).total_seconds()
            atrasos.append(segundos)
            atrasos_visiveis.append(
                (baixas_visiveis[e["pk"]] - e["criado_em"]).total_seconds()
            )

        if not pedidos:
            sem_carimbo += 1
>>>>>>> NOVO

<<<<<<< VELHO
    # Hash dos números finais para comparação entre os jeitos.
=======
    exigir(not any(t < 0 for t in atrasos), "tempo de conta negativo")

    # app/ponto/models.py:286-484
    # Cada campo recebe seu próprio resumo para localizar divergencia

[truncado em 20000 de 31760 caracteres]

## 29/12 08:28 · sessao 5bfcaecebc8c · ESCOPO-POR-BASE · construtor · origem=Code

Acerto entregue na cópia, com alterações apenas nos três arquivos de teste. [nao verificado]

| RED | Cobertura e mutante |
|---|---|
| R1 | Recusa do não superusuário. Desativar a guarda e18 deve derrubar o teste. [test_ligacao_conta.py:144](colaboradores/tests/test_ligacao_conta.py#L144) |
| R2 | Troca entre espécies nos dois sentidos. Desativar a guarda e17 deve derrubar o teste. [test_ligacao_conta.py:146](colaboradores/tests/test_ligacao_conta.py#L146) |
| R3 | Quatro operações recusadas para quem só pode ver. Substituir `editar_gestao_de_campo` por `ver_gestao_de_campo` deve derrubar o teste. [test_supervisao_campo.py:657](core/tests/test_supervisao_campo.py#L657) |
| R4 | Permissões faltantes recriadas com `get_or_create`. [test_contas_setores_catalogo.py:390](colaboradores/tests/test_contas_setores_catalogo.py#L390) |

**Teto aferido pelo `git diff --numstat 28c6384d6 -- app` — 550/550 linhas de teste.**

Alterações de produto desde a BASE: **zero**.

Suíte, RED e mutantes ficam para certificação pela sessão [nao verificado]. [nao verificado]

## 29/12 08:26 · sessao d4252c9d8dd7 · PILHA-DA-BATIDA-RECALCULO-INLINE · construtor · origem=Code

Diff entregue em `app/ponto/tests/test_conta_pendente.py:64`, com 22 adições e 1 remoção.

- Turno noturno de 20/12, com saída em 21/12 às 10h UTC (`:75–81`).
- Pendência esperada exclusivamente em 12/2026 (`:83`).

**RED R1:** substituir `set(julgar_evento_da_batida(batida, None).dias)` por `{batida.timestamp.date()}` em `app/ponto/services/conta_pendente.py:100`. A competência indevida 01/2027 deverá derrubar a asserção.

RED e GREEN [não verificado]. Execução reservada à sessão, conforme solicitado.

## 29/12 08:24 · sessao 64fb3c581440 · ESMERIL-V2 · verificador · origem=Code

RESUMO: bloqueia 6 | fila 0 | commit f570172472e117508684034a8a587e1e03ace58d | proximo: completar as provas e corrigir o roteiro de troca e volta | onde: bin/suite.sh:876

**1. Versões e teto — verde pelo diff** [nao verificado]

- Imagem 1: Django 5.2.20, DRF 3.18.3, urllib3 2.8.1, PyJWT 2.15.1 e certifi 2026.11.20. Todas aprovadas. (`app/requirements.txt:13-14,35-38`)
- Imagem 2: pdfplumber 0.11.11, pdfminer.six 20260107, pypdfium2 5.15.2, Pillow 13.0.0 e pypdf 7.4.2. Todas aprovadas. (`app/requirements.txt:20-25`)
- Imagem 3: Django 5.2.20 e certifi 2026.11.20. As 23 dependências estão numeradas. O teste compara o inventário instalado com o declarado, excetuando pip, setuptools e wheel. Execução verde [nao verificado]. (`mensageria/requirements.txt:1-24`, `mensageria/nucleo/tests/test_versoes_escritas.py:12-20`, diff x_3)
- Teto respeitado: 35 adições + 11 remoções = 46 linhas de produto; 111 + 65 + 20 = 196 linhas de teste. (`x_3_diff.patch`, hunks fornecidos) [nao verificado]

**2. Bloqueio 1 — a troca deixa a certificação na imagem velha**

O comando de x_4 muda as cascas para `saas-hasner-libs2:2912`, mas conserva `saas-hasner-core:latest` apontando para a velha.

- **Suíte:** continua executando pelo ID da velha. Depois da entrada dos requirements na main, o teste de versões ficará vermelho. (`bin/suite.sh:876-896`, `app/api/tests/test_bibliotecas_da_entrada.py:19-25`)
- **Pistas:** importam a velha. O certificador também compara contra a velha, portanto pode aceitar uma prova de imagem diferente daquela em produção. (`bin/pista_roda.sh:38-52`, `bin/pista_certifica.sh:48-52`)
- **Sombra:** continua fazendo ensaios com a velha, inclusive o cron diário. (`bin/sombra.sh:77,182-191`, `app/config/crons.py:403-404`)
- **Crons:** os executados por `docker exec` passam à nova automaticamente. O vigia da árvore e a parte de teste do placar continuam na velha. (`app/config/crons.py:21,341`, `bin/vigia_arvore.sh:84-85,132-133`, `bin/placar_code.sh:138-143`)
- **Demais consumidores da velha:** pre-push, régua, simulador, isolamento, sondas, moldes de cura e vigia da esteira. (`bin/pre-push.sh:186,198`, `bin/regua.sh:167`, `bin/simular_folha.sh:41`, `bin/isolamento.sh:32`, `bin/sonda_leitura.sh:239`, `bin/molde_autocura/rodar.sh:20`, `app/core/esteira_vigia.py:760`)
- A prova de casca acompanha a imagem declarada na UI, com fallback para a velha. (`bin/prova_de_casca.sh:27-34`)

O aviso precisa incluir a atualização coordenada das tags canônicas, preservação das imagens anteriores e recertificação das pistas após a troca. (`bin/pista_certifica.sh:48-52`)

**3. Bloqueio 2 — comandos e volta incompletos**

- Os comandos selecionam corretamente `core ui` juntos e `mensageria` separadamente, com `--no-deps --no-build`. O banco fica fora da recriação. (`x_4_provas.txt:70-92`)
- Falta o comando da imagem 1. A volta depende de tags mutáveis, sem IDs registrados das três imagens atualmente em execução. A identidade das imagens de retorno [nao verificado].
- O override precisa continuar valendo em futuras recriações. O compose principal está ausente da cópia [nao verificado].

**4. Bloqueio 3 — provas do core incompletas**

- O login testa formatos e respostas reais da API. A batida pelo aplicativo atualmente distribuído [nao verificado]. (`app/api/tests/test_bibliotecas_da_entrada.py:44-64`)
- O teste de pedido hostil aceita qualquer 4xx, inclusive recusa por outra causa. JSON inválido já podia ser recusado pela versão antiga. (`app/api/tests/test_bibliotecas_da_entrada.py:66-74`, `app/api/corpo_recebido.py:28`)
- O token é assinado artesanalmente dentro do teste. A rejeição de tokens tortos também aproveita tratamentos de exceção existentes. O resultado diferencial na biblioteca velha [nao verificado]. (`app/api/tests/test_bibliotecas_da_entrada.py:76-111`, `app/api/credencial.py:223-240`, `app/core/middleware.py:190-199`)
- X_4 registra positivamente a compatibilidade de token, sessão, senha e cookie nos dois sentidos. (`x_4_provas.txt:46-49`)
- O PDF sintético exercita extração, clonagem e PNG. O teste hostil aceita qualquer exceção exceto RecursionError e MemoryError, inclusive defeitos alheios à segurança. A construção do PDF torto pode falhar antes dessa verificação. (`app/holerite/tests/test_bibliotecas_do_pdf.py:26-65`)
- A comparação do mesmo holerite real entre imagens [nao verificado]. O teste de bancada existente pode ser pulado. (`app/holerite/tests/test_selo_c1_parser_vivo.py:83-93`)

**5. Bloqueio 4 — provas da mensageria**

Os testes de WhatsApp, IA e GLPI simulam transporte. O runner da mensageria bloqueia rede real. Conversas reais, TLS, `pip check`, suíte inteira na candidata 2 e suíte da mensageria na candidata 3 com banco isolado [nao verificado]. (`mensageria/nucleo/tests/test_whatsapp_driver.py:35-38`, `mensageria/nucleo/tests/test_ia.py:33-34`, `app/chamados/tests/test_glpi_offline.py:43-68`, `mensageria/nucleo/runner.py:46-54`)

**6. Bloqueio 5 — efeitos persistentes do boot**

- A UI roda `collectstatic` na partida e grava no diretório compartilhado com o host. Voltar a imagem não restaura automaticamente esses arquivos. (`bin/deploy.sh:242-255`, `app/docs/INFRA.md:35`, `app/config/settings/base.py:100`)
- A mensageria executa obrigatoriamente `migrate --noinput` antes do Gunicorn, inclusive na volta. Usa o banco persistente `mensageria`. (`docker-compose.mensageria.yml:12,24-27`)
- Falta provar o plano de migrações do Django 5.2, inclusive das aplicações internas do framework, e a reversibilidade sobre o banco existente [nao verificado].

**7. Bloqueio 6 — janela operacional**

X_4 registra partida da imagem 2 em 1,389–1,473 s no core e 4,148–4,881 s na UI. Isso mede tempo até responder. Indisponibilidade integral, partida da mensageria e janela sem turno, cron ou comboio em curso [nao verificado]. (`x_4_provas.txt:50-68`)

**8. Proibidos**

O diff fornecido não altera `bin/` nem apaga arquivos. Nenhuma ação de escrita ou execução operacional foi realizada nesta verificação. Integridade do commit completo e estado efetivo da produção [nao verificado]. [nao verificado]

## 29/12 08:23 · sessao 38cb3c95e1d3 · FOLGA-NO-RESOLVER-DIA · verificador · origem=Code

RESUMO: verde | fila 2 | commit 4efd9053246d121fc4f909d4a96f735d0c4636f7 | proximo: suite inteira e leitura final | onde: app/ponto/services/ausencia.py:1321

1. **Caso de origem fechado.** A tranca viva é consultada mesmo sem TXT e com mensal aberto. A recusa antecede a gravação da ausência e da célula. `app/ponto/services/ausencia.py:1314-1329`, `app/ponto/services/fechamento.py:1858-1865`.
   - Individual: recusa pelo envelope existente. `app/ponto/views.py:2970-2986`.
   - Lote: recusa o registro e segue os demais. `app/ponto/views.py:2498-2517`.
   - Chamado: rejeição restrita às ausências abertas. `app/chamados/services/resolver_caso.py:217-256`.

2. **Competência correta.** Usa a data da ausência e o corte cadastrado da empresa atual da pessoa, inclusive após transferência, pela mesma autoridade da guarda anterior. Com corte 21, o próprio dia 21 pertence à competência seguinte. `app/ponto/services/fechamento.py:2011-2018`, `app/ponto/services/ausencia.py:1321-1322`, `app/ponto/janelas.py:36-75`. Teste específico de transferência [nao verificado].

3. **Escopo preservado.** A guarda adicional exige cancelamento de ausência aprovada, tipo marcado e célula justificada pelo admin. Aprovação, rejeição de aberta e edição de período conservam o caminho anterior. `app/ponto/services/ausencia.py:1267-1325`. O teste confirma cancelamento da falta sem marca e Desfazer após reabertura. `app/ponto/tests/test_folga_no_resolver_dia.py:265-272`.

4. **Teto cumprido.** Pelo diff fornecido, 6 adições e 1 remoção de produto, 20 adições de teste. Motor e gravado de competência entregue fora do diff. `app/ponto/services/ausencia.py:1315-1323`, `app/ponto/tests/test_folga_no_resolver_dia.py:254-273`.

**Prova:** 96 testes verdes e defeito plantado capturado por `test_desfaz_com_tranca_sem_txt`. `x_4_prova.txt:1-2` (anexo fornecido). [nao verificado]

**Fila**

- Corrida com aprovação simultânea. Já destinada à fila pelo corte. Dono proposto: fechamento. `app/ponto/services/fechamento.py:1647-1656`, `app/ponto/views.py:1390-1395`.
- Desfazer abre painel sem cancelamento próprio. Cancelamento disponível pela seleção da lista. Dono proposto: FOLGA-NO-RESOLVER-DIA. `app/templates/colaboradores/partials/_calendario_grade.html:156`, `app/templates/ponto/ausencias.html:123`, `app/templates/ponto/partials/painel_ausencia.html:293-352`.

Hash independente, execução própria dos testes, suíte inteira e produção [nao verificado]. [nao verificado]

## 29/12 08:16 · sessao 30807421c248 · FOLGA-NO-RESOLVER-DIA · construtor · origem=Code

Cura entregue na cópia, dentro do teto. O Desfazer consulta `competencia_trancada` antes da escrita e recusa com “Competência 01/2027 trancada.”. `app/ponto/services/ausencia.py:1314-1324`.

| Diff contra a BASE | Linhas somadas | Teto |
|---|---:|---:|
| Produto | 7 | 10 |
| Teste | 20 | 20 | [nao verificado]

**Cobertura escrita** em `app/ponto/tests/test_folga_no_resolver_dia.py`:

- R1 — Tranca vigente, sem TXT e mensal aberto, preservando ausência e dia. Linhas 254-264.
- R2 — Desfazer após reabertura. Linhas 270-272.
- R3 — Cancelamento de tipo sem marca durante a tranca. Linhas 265-269.

**Mutante RED-CERTO:** remover a consulta e a recusa das linhas 1321-1323 de `ausencia.py`, restaurando o import original. R1 deve falhar na exceção esperada na linha 261 do teste. [nao verificado]

**Pendente de certificação:** RED, mutante, suíte e execução funcional [nao verificado]. Conforme D-5, nenhuma suíte ou compilação foi executada. [nao verificado]

LEI-AKITA: origem=app/ponto/services/ausencia.py:1321, testemunha=app/ponto/services/fechamento.py:1858, RED=R1, quem-mais-le=0, juizes novos=0, padrao=Single Source of Truth.

## 29/12 08:14 · sessao 8df178e5c297 · ESMERIL-V2 · construtor · origem=Code

RESUMO: diff entregue | proximo: RED e suíte nas duas imagens | onde: app/requirements.txt:20

As cinco versões foram fixadas conforme D-1 e incluídas no teste de versões existente (`app/api/tests/test_bibliotecas_da_entrada.py:22`).

**Teto cumprido**

| Arquivo | Linhas somadas | Teto |
|---|---:|---:|
| `app/requirements.txt` | 8 | 10 |
| Testes | 70 | 70 | [nao verificado]

O arquivo novo foi contabilizado por `git diff --no-index`.

**Mutantes para o RED-CERTO**

- R1 — restaurar as versões da imagem 1 (`app/api/tests/test_bibliotecas_da_entrada.py:25`).
- R2 — `_juntar_pdfs` devolver somente o primeiro pedaço (`app/holerite/motor.py:517`).
- R3 — `_fatiar_pagina` devolver a página seguinte, circularmente (`app/holerite/motor.py:47`).
- Arquivo torto — deixar escapar `RecursionError` (`app/holerite/tests/test_bibliotecas_do_pdf.py:51`).
- Imagem — devolver PNG vazio em qualquer gerador (`app/holerite/tests/test_bibliotecas_do_pdf.py:55`).

**Prova pendente:** resultados dos três PDFs tortos, RED, mutantes e suíte nas duas imagens [nao verificado]. Execução reservada à sessão conforme D-7. [nao verificado]

## 29/12 08:07 · sessao 0d36dd00dc0a · ESMERIL-V2 · construtor · origem=Code

RESUMO: verde no diff e no teto | proximo: provar RED e mutantes nas duas imagens | onde: `app/api/tests/test_bibliotecas_da_entrada.py:20`

### Entrega

| Arquivo | Adições | Remoções | Teto |
|---|---:|---:|---:|
| `app/requirements.txt` | 6 | 3 | 9/14 |
| `app/api/tests/test_bibliotecas_da_entrada.py` | 110 | 0 | 110/110 |

As cinco versões solicitadas foram fixadas. Nenhum outro arquivo foi alterado. `app/requirements.txt:13-36`

### RED e mutantes

| Prova | Mutante e vermelho esperado |
|---|---|
| R1/R3 — versão | Trocar qualquer uma das cinco versões fixadas. A comparação com a instalada deve falhar. `test_bibliotecas_da_entrada.py:20` |
| Entrada de hoje | Retirar o suporte multipart. O login deve falhar na exigência de 200. `test_bibliotecas_da_entrada.py:43` |
| R2 — pedido hostil | Retirar a proteção de Accept excessivo ou de charset não textual. Espero vermelho na imagem antiga pelos 5.000 tipos com JSON ao final ou pelos charsets `hex` e `zlib`, conforme x_4. `test_bibliotecas_da_entrada.py:65` |
| R4 — token anterior | Retirar `cred` do payload assinado. O relógio congelado no mesmo segundo permite que o legado sobreviva pela condição `iat >= desde`, contrariando o 401 exigido. `app/api/credencial.py:132-135`, `test_bibliotecas_da_entrada.py:84` |
| Token torto | Retirar o tratamento de recursão do PyJWT. O payload profundamente aninhado deve reprovar a exigência de 401. `test_bibliotecas_da_entrada.py:100` |

**Pendente de prova:** RED, mutantes, instalação das bibliotecas e suíte nas duas imagens [nao verificado]. Nenhum teste ou compilação executado, conforme D-7. [nao verificado]

LEI-AKITA: origem=app/requirements.txt, testemunha=versão instalada na imagem, RED=app/api/tests/test_bibliotecas_da_entrada.py, quem-mais-le=app/Dockerfile:37-38 e suíte, juizes novos=0, padrao=n/a (instrumento). [nao verificado]

## 29/12 08:01 · sessao 71369598e0ba · FOLGA-NO-RESOLVER-DIA · verificador · origem=Code

RESUMO: verde | fila 9 | commit 92f6d489e3ab31acdbaca9a5d740c943906c21c2 | proximo: acertar a classificação da fila da batida e seguir as provas | onde: app/ponto/services/espelho.py:189

**1. Encaixe e contratos**

- O x_3 registra somente o ajuste das contagens da Folga e nenhuma diferença no MENU. Comparação independente dos commits [nao verificado]. [nao verificado]
- Configuração conferida: 47 consumidos e 74 declarações, contados na árvore. `app/core/configuracao_efeito.py:39-248`, `app/core/tests/test_contract_configuracao_nao_mente.py:255-258`.
- **Censo estático executado:** A2−A1 bate em 9/9. B2−B1 declara 132 e encontra 133. Falta classificar `apuracao_sem_lavratura`, da fila da batida. `app/core/tests/test_medida_turno_do_par.py:633-635`, `app/ponto/services/espelho.py:189`.
- Calendário tem teto 56, com consulta dos tipos fora do laço. Medição na árvore juntada [nao verificado]. Os dois juízes novos constam do mapa. `app/core/tests/test_selo_performance.py:260-262`, `app/colaboradores/services/calendario.py:1044-1053`, `app/docs/MAPA.md:218,246`.

**2. Migrations**

- Cadeias compatíveis: colaboradores 0059→0060→0061→0062→0063; ponto 0082→0083. `app/colaboradores/migrations/0060_empresa_data_inicio_rescisao.py:5`, `0061_contas_e_setores.py:170-173`, `0062_nome_reservado_conta.py:7-10`, `0063_conta_praca.py:6`, `app/ponto/migrations/0083_tipo_ausencia_botao_no_resolver_dia.py:5-8`.
- Core 0019 e folha 0015 dependem de colaboradores 0059. A ordem proposta satisfaz as dependências declaradas. Aplicação efetiva isolada [nao verificado]. `app/core/migrations/0019_troca_obrigatoria_da_conta.py:42-46`, `app/folha/migrations/0015_rescisao_e_quem_saiu_no_mensal.py:74-78`.

**3. Contas e permissões**

- A classificação da conta conserva a autorização vigente. Justificado e Folga compartilham `regularizar_batida`. `app/colaboradores/mixins.py:334-348`, `app/colaboradores/tests/test_contas_setores_catalogo.py:78-87`, `app/ponto/views.py:3600-3605,3641-3663`.
- Desfazer exige também `editar_ausencias`, e a abertura da lista exige `ver_ausencias`. Conta com troca obrigatória tem os POSTs recusados enquanto a sessão estiver marcada. `app/ponto/views.py:2095-2099,2217,2485,2963`, `app/core/middleware.py:13-26`. Direitos das contas reais [nao verificado].

**4. TXT da rescisão**

- Sim. Consome as faltas efetivamente descontáveis e as parcelas lavradas, independentemente do botão que originou o abono. A falta coberta no horizonte vigente deixa de descontar. `app/ponto/services/veredito_celula.py:649-663`, `app/folha/export.py:134-166`, `app/folha/services/rescisao_txt.py:145-206`.

**5. MENU**

- Aponta para `gestao_folha`, exige `ver_folha` e conserva Tela anterior em Mais. `app/templates/base.html:150-154`, `app/folha/urls.py:8`, `app/folha/views_gestao.py:31-34,271-294`.
- A rota já prevista no primeiro pouso permite a troca sem endereço novo. Na janela de publicação, leitor exclusivo pode encontrar a guarda antiga se receber o menu novo antes da recarga. Ocorrência efetiva e comparação em produção [nao verificado]. `app/docs/CORTES.md:3357-3362`, `app/folha/views_gestao.py:31-34`, `bin/deploy.sh:297-306`.

**6. Fila da batida**

- O primeiro passo disponibiliza funções financeiras ainda sem consumidores nos caminhos da Folga ou do MENU. A interferência encontrada é a classificação do leitor em B2−B1. `app/ponto/registro_batida.py:171-174`, `app/ponto/services/espelho.py:152-196`.

**Fila (9), com donos**

1. Construtor da fila — classificar `apuracao_sem_lavratura`. `app/ponto/services/espelho.py:189`.
2. Construtor da Folga — tranca sem TXT, na fatia seguinte autorizada pelo x_1. `app/ponto/services/ausencia.py:1314-1320`.
3. Obra Folga — corrida da aprovação, dispensada pelo x_1. `app/ponto/services/ausencia.py:1316-1320`.
4. Construtor da Folga — cancelamento pelo painel do Desfazer. `app/templates/ponto/ausencias.html:116-151`.
5. Construtor da Folga — conferir acesso à lista para conta com edição sem leitura. `app/ponto/views.py:2095-2099,2217`.
6. Construtor MENU — teste do envelope adulterado. `app/folha/views.py:150-163`.
7. Construtor MENU — item visível ao staff sem `ver_folha`. `app/templates/base.html:126-154`, `app/folha/views_gestao.py:33-34`.
8. Sessão — histórico, reversão isolada e comparação dos pares em produção [nao verificado].
9. Sessão de pouso — conferir janela da guarda antiga do MENU e dos imports da Folga durante a recarga. `app/ponto/services/dia_decidido.py:26`, `bin/deploy.sh:297-306`. Ocorrência [nao verificado].

## 29/12 07:59 · sessao b44639738919 · PILHA-DA-BATIDA-RECALCULO-INLINE · verificador · origem=Code

RESUMO: verde | fila 0 | mesma classe nao | commit f7324faa7f3c1de1e3de9eb2b97f32a4cd7efde5 | proximo: segundo passo | onde: app/ponto/services/conta_pendente.py:20

1. **Bloqueio de x_4 fechado.** O módulo antigo satisfaz o novo import. A resolução de `obrigacoes_excepcionais` ficou dentro das funções ainda sem chamador ativo. Espelho e cartão passam pelo import. `app/ponto/services/conta_pendente.py:20,53,110`.
2. Nenhum outro nome novo exigido no topo dos arquivos do passo. Nenhum ciclo ou carregamento antecipado de modelo introduzido. `app/ponto/registro_batida.py:1-3`, `app/ponto/services/espelho.py:12`, `app/relatorios/cartao_pela_celula.py:21`.
3. Cabeçalho completo, incluindo as duas dependências antes omitidas. Juiz registrado conforme o corte, com função existente. `app/ponto/services/conta_pendente.py:7-16,86`, `app/core/juizes.py:330`, `app/docs/CORTES.md:2286`.
4. **Folga:** nenhuma incompatibilidade nas interfaces lidas identificada. O clique pode alterar ausência e célula pelas portas existentes. `app/ponto/services/veredito_celula.py:654-657,248`, `app/ponto/turnos.py:3216`.

**LACO — mesma classe: não.**

- x_4: «ImportError» por incompatibilidade entre versões durante o pouso. `app/ponto/services/conta_pendente.py:18` (versão anterior).
- x_5: «placar omite esse resultado» (`bin/placar_code.sh:330-332`) e «grava a tranca com uma conta aberta» (`app/ponto/services/fechamento.py:1834-1844`, versão anterior). Classes distintas, respectivamente omissão de indicador e concorrência.

Identidade Git, comparação independente com o pai, execução dos cliques, produção, suíte e bateria [nao verificado]. [nao verificado]

## 29/12 07:58 · sessao e68e1bb39384 · SENHA-ERRADA-MEDE-O-LIMITE · leitura · origem=Code

RESUMO: verde | origens 41 | recusas 174 | maior origem num dia 29 | teto 450/550/2 | recomendacao: Medir contas antes de bloquear | onde: app/api/login_helpers.py:130

## MEDIDA

Dia | Site recusou/entrou/403 | App recusou/entrou | Origens recusadas | Máximo | >5/>10/>20 | Fonte
---|---:|---:|---:|---:|---:|---
22/12 | 2/58/4 | 26/13 | 7 | 9 | 3/0/0 | x_3:4
23/12 | 2/52/0 | 2/8 | 3 | 2 | 0/0/0 | x_3:124
24/12 | 8/44/2 | 51/12 | 18 | 15 | 3/1/0 | x_3:191
25/12 | 1/36/4 | 16/3 | 4 | 10 | 1/0/0 | x_3:318
26/12 | 5/41/1 | 24/16 | 9 | 6 | 2/0/0 | x_3:378
27/12 | 1/33/0 | 1/5 | 2 | 1 | 0/0/0 | x_3:465
28/12 | 14/56/0 | 20/6 | 3 | 29 | 1/1/1 | x_3:505
29/12 | 1/29/0 | 0/1 | 1 | 1 | 0/0/0 | x_3:602

- Total de 629 pedidos, 266 origens, 413 entradas, 174 recusas, 11 formulários vencidos. Trocas separadas: 12 concluídas e 19 recusadas. x_3:4–632.
- Das 41 origens recusadas, 9 passaram de 5, duas de 10 e uma de 20 no mesmo dia. São 10, 2 e 1 pares origem-dia, respectivamente. x_3:4–632.
- Rajadas dentro de uma hora: 13 recusas em 24/12, 10 em 25/12 e 12 em 28/12. Minutos exatos [nao medido]. x_3:191–601.
- Rede compartilhada: máximo de 10 pessoas identificadas no mesmo dia. Sete origens tiveram mais de uma pessoa, em 18 pares origem-dia. x_3:4–632.
- Oito pares origem-dia tiveram sucessos em hora posterior à recusa. Recusas anteriores comprovadas: 22/12: 2; 24/12: 2 e 1; 26/12: 3, 2 e 3; 27/12: 1; 28/12: 28. Outros 17 pares coincidem na mesma hora. x_3:4–601.
- A mesma pessoa ter errado e depois entrado [nao medido]. As recusas não identificam a conta tentada. x_3:1.
- Antes do sistema: fail2ban cobre SSH, UFW controla portas e Caddy encaminha pedidos. Nenhum limite de entrada identificado. x_4:2–5; Caddyfile:7–19.
- [nao medido] Tentativas por conta, motivo individual das recusas, pessoas nos sucessos do aplicativo, ordem dentro da hora e conteúdo das 36 linhas ilegíveis. x_3:1–3.

## CONTRATO PROPOSTO

**1. Porta única.** Site e aplicativo já chamam `autenticar_colaborador`. O limite deve morar na autenticação comum, aproveitando o escritor `core/credenciais.py` e alcançando também `/admin/`. Uma conta, um contador compartilhado no banco, entre as cascas e os processos. app/api/login_helpers.py:130; app/core/views.py:58; app/api/views_core.py:204; app/api/views.py:225; app/docs/CORTES.md:3194.

**Pergunta de lei:** autorizar o predicado de bloqueio temporário por conta. Essa decisão ainda precisa de dono registrado. CLAUDE.md:74–77.

**2. Números propostos para medir na sombra.** Dez falhas de credencial em 60 minutos, com espera de 30 minutos após a décima. Por origem, somente alerta acima de 20 recusas diárias. x_3:191–601.

- Bloqueio por origem proposto: zero origens e zero pessoas presas. Uma trava diária de 20 teria atingido um posto com 10 pessoas e impedido entradas posteriores de pelo menos quatro delas. x_3:505–601.
- Bloqueio por conta com dez falhas: origens e pessoas afetadas [nao medido]. Há três rajadas candidatas dentro de uma hora. x_3:191–601.

**3. Saída.** Decurso do prazo, troca ou redefinição da senha limpa a marca temporária. Pedidos barrados não renovam o prazo. O admin libera pela ficha existente, com direito já conferido e trilha obrigatória de autor, conta, instante e motivo. app/core/credenciais.py:91–135,295–321; app/core/views_usuarios.py:351–378; app/core/observ.py:94.

**4. Medição.** Tabela própria no app `core`, por empresa e conta interna, com instante, casca, resultado e origem pseudonimizada. Identificador desconhecido recebe HMAC secreto. Retenção proposta de 30 dias. Excluir CSRF, troca de senha, renovação de token e recusas de situação cadastral do contador. app/config/settings/saas.py:83; app/api/login_helpers.py:130–175.

A trilha atual de sucesso e troca usa `username` na descrição. Substituir por identificador interno nas portas tocadas e provar ausência de valores sensíveis nos registros. app/core/views.py:73–74; app/core/credenciais.py:315–318.

**5. Tela e aplicativo.** Site mantém HTTP 200 e apresenta mensagem e dica. Aplicativo recebe HTTP 401, `erro_codigo`, `erro_msg`, `erro_dica` e `erro`. Mensagem proposta: “Muitas tentativas. Aguarde 30 minutos ou procure a administração.” app/templates/login.html:122–126; app/api/views_core.py:197–212.

O contrato do aplicativo manda apresentar mensagem e dica. O comportamento do aplicativo instalado diante dessa resposta [nao verificado]. Exigir prova nas versões atuais de Android e iPhone. app/docs/HANDOFF.md:49.

**6. Ninguém que entra hoje deixa de entrar.** x_1:8,13.

- Fatia 1, medição sem recusa nova. Testar alternância entre cascas, aliases da mesma conta, empresas distintas, simultaneidade, exclusões e sigilo. Teto 180 linhas de produto, 250 de teste, uma volta. app/api/login_helpers.py:130; app/docs/CORTES.md:3194.
- Fatia 2, limite e liberação, após novo aval. Testar expiração, troca, liberação com trilha, permissão, `/admin/`, ausência de recusa indevida e aplicativo atual. Teto 270 linhas de produto, 300 de teste, uma volta. app/core/credenciais.py:295; app/core/views_usuarios.py:351.
- Seguram o pouso: sucesso que seria barrado na sombra, contador dividido, bloqueio permanente, vazamento, trilha ausente ou aplicativo sem saída compreensível. RED, defeitos plantados, suíte inteira, verificador, leitura final e smoke das duas cascas. .claude/skills/cura-e-selos/SKILL.md:16,38–57.

**7. Ordem.** ESCOPO-POR-BASE primeiro. Ela altera senha, bloqueio e entrada. Refazer a conferência sobre a árvore que subir, incluindo a futura resolução dos dois identificadores. Pouso efetivo [nao verificado]. app/docs/CORTES.md:3194,3250–3261,3455–3459.

**AVISO:** medir por conta antes de bloquear. A amostra prova rajadas e redes compartilhadas, mas não permite calcular quantas contas legítimas seriam presas. Construção depende de novo aval. x_1:8–13; app/docs/BACKLOG.md:2957.

## 29/12 07:58 · sessao efef35577e2c · - · - · origem=Ronald (tmux)

Medida de x_3, linhas 4–632: 174 recusas de entrada, 413 sucessos e 11 formulários vencidos. 41 origens recusantes distintas, 47 pares origem-dia. Maior origem-dia: 29 recusas.

Dez pares origem-dia passam de 5, dois passam de 10 e um passa de 20. Três concentram pelo menos 10 recusas na mesma hora. Minutos exatos [nao medido].

Há 18 pares origem-dia com múltiplas pessoas carimbadas, em 7 origens distintas. Máximo de 10 pessoas identificadas no mesmo dia. O bloqueio diário acima de 20 recusas atingiria uma origem com pelo menos quatro pessoas que entraram posteriormente.

Há 25 pares origem-dia com recusas e sucessos na mesma hora ou em hora posterior. Oito têm ordem posterior demonstrável. Identidade da conta recusada [nao medido].

## 29/12 07:57 · sessao 5ad25c8a8877 · PWA-FILA-OFFLINE-400 · leitura · origem=Code

RESUMO: verde | pelo site 56 | iphone 46 | no risco 55 | teto 500/650/3 | recomendacao: Aprovar três fatias com RED | onde: app/docs/BACKLOG.md:2835

### MEDIDA

- **Pessoas por semana:** 01/12: 48; 07/12: 47; 14/12: 50; 21/12: 50; 28/12: 42 (semana parcial). Total distinto: 56. Dado raspado, linhas 4–9.
- **iPhone:** cadastro indica 38 PWA-iOS e 1 iOS. O registro de acesso confirma 46 pessoas pelo navegador do iPhone entre 22 e 29/12, sendo 40 entre 28 e 29/12. Dado raspado, linhas 12–67; x_3:5 em diante.
- Cadastro `app`, mas site pelo iPhone: 204, 276, 302, 468, 475, 575, 829, 873, 879, 908, 1012. Cadastro `ios`, mas navegador: 950. x_3:5 em diante.
- Cadastro PWA-iOS, mas computador: 61, 137. O 390 usa ambos. O login web só preenche a plataforma quando vazia. app/core/views.py:63–71.
- Aplicativo iPhone na casa inteira: zero aparelhos ativos, zero pessoas e zero batidas identificadas. Dado raspado, linha 68.
- O servidor aceita cadastro `ios`, token WebView e assinatura ECDSA P-256. A disponibilidade efetiva do aplicativo ao colaborador é [nao verificado]. app/colaboradores/models.py:896; app/api/views.py:3019–3045; app/api/views_core.py:59–68.
- **12 pessoas usam site e aplicativo:** 302, 392, 398, 468, 476, 549, 551, 552, 575, 950, 1012, 1057. Dado raspado, linhas 12–67.
- **44 usam exclusivamente o site:** 39, 61, 98, 110, 112, 118, 125, 137, 151, 202, 204, 272, 274, 276, 347, 348, 360, 364, 390, 428, 444, 475, 496, 502, 570, 709, 829, 835, 838, 845, 850, 852, 873, 879, 908, 953, 978, 986, 999, 1007, 1040, 1068, 1097, 1116. Dado raspado, linhas 12–67.
- Aparelho compartilhado: não medido. Identidade física do aparelho [nao verificado].
- Fila offline: zero chegadas identificadas, zero atrasos de cinco minutos ou mais e zero `offline_pendente`. Dado raspado, linhas 9–67.
- HTTP 400: zero pedidos do site observados. Um do Android, em 28/12 às 13h. HTTP 500: um do site pelo iPhone, número 1097, em 28/12 às 02h. x_3:5 em diante.
- O registro cobre 22–29/12 e tem 36 linhas não interpretadas. Perda efetiva de batidas e desfecho do 500 [nao verificado]. x_3:2–4.
- **Risco potencial atual: 56 − 1 desligado = 55 pessoas.** Dessas, 43 dependem exclusivamente do site e 40 têm uso exclusivo do site pelo iPhone confirmado. A fila defeituosa também expõe quem alterna canais. Dado raspado, linhas 12–67; app/static/pwa.js:107–179.

### CONTRATO

**1. O que acontece hoje**

- Sem rede: a navegação retorna antes de guardar a página. Sem cópia, recebe `Response.error()`. A v2 ainda recarrega após cinco minutos. app/static/sw.js:29–79; app/templates/ponto/bater_ponto_v2.html:368–373.
- Troca de pessoa: a fila não guarda o colaborador. O envio usa a sessão atual e a API grava para o colaborador autenticado. app/static/pwa.js:107–155; app/api/views_core.py:387–390, 657–669.
- HTTP 400: apaga a pendência com aviso apenas no console. HTTP 200 também apaga sem examinar o desfecho. app/static/pwa.js:158–179.
- HTTP 500: a v2 mostra erro e sai sem enfileirar. A tela antiga já enfileira falhas HTTP. A triagem envia formulário diretamente. app/templates/ponto/bater_ponto_v2.html:391–410; app/templates/ponto/bater_ponto.html:529–553; app/templates/ponto/triagem/apto.html:231–238.
- Sem câmera: a triagem offline esconde o botão; a v2 impede o envio. O servidor já aceita batida PWA sem foto e sinaliza a ausência. app/templates/ponto/triagem/apto.html:242–256; app/templates/ponto/bater_ponto_v2.html:332–337; app/api/views_core.py:436–452.

**2. Causa escrita da reversão**

- A leitura de 12/11 nomeou a classe C1: o SW nunca guardava documentos de navegação. Defeito anterior à v6. Reversão de `d14450fff` registrada. app/docs/RELATO-ARQUIVO.md:46621,46629.
- A causa específica de uma regressão exclusiva da v6 é [nao verificado]. O teste inicial deve reproduzir o clique morto e a recarga branca. app/docs/BACKLOG.md:3499.

**3. Invariantes da cura**

- Reaproveitar IndexedDB. Guardar identidade de origem, instante do toque, tipo, foto opcional e GPS. Conferir identidade também no servidor. Pendência antiga sem dono comprovado permanece para identificação segura. app/static/pwa.js:107–155; app/api/views_core.py:387–390.
- Manter a marca diante de 400, 5xx, troca de sessão ou resposta inconclusiva. Mostrar o desfecho e garantir reenvio sem duplicação. app/static/pwa.js:158–179; app/ponto/registro_batida.py:188–205.
- Sem câmera, guardar a marca com foto ausente. Escrita exclusivamente pela porta existente. CLAUDE.md:124–125.

**4. Três fatias — teto proposto de 500 linhas de produto, 650 de teste e 3 voltas** [nao verificado]

- **F1 — RED primeiro e identidade (160/230/1):** navegador real, HTTP real, `sw.js` e `pwa.js` reais. Abrir com rede, cortar, tocar e recarregar. Reproduzir troca de conta A→B, fila antiga sem dono e envio duplicado. app/core/tests/test_sw_offline_fallback.py:11–14,79–97; app/static/pwa.js:107–179; app/api/views_core.py:387.
- **F2 — Casca offline (200/220/1):** guardar casca neutra, sem HTML pessoal, alcançar a tela v2 e impedir recarga destrutiva. Testar vazamento entre contas, cache antigo e atualização do SW. app/static/sw.js:10–85; app/templates/ponto/bater_ponto_v2.html:368–373; app/docs/PROMPTS.md:1876.
- **F3 — Desfecho e câmera (140/200/1):** testar 400 retido e visível, 500 antes e depois da escrita, reconexão repetida, câmera recusada, ausente ou sem resposta. app/static/pwa.js:158–179; app/templates/ponto/bater_ponto_v2.html:332–425; app/templates/ponto/triagem/apto.html:242–282.
- Pouso conjunto após RED, defeitos plantados, GREEN, suite inteira, verificação Codex, leitura final e clique nas duas cascas, incluindo iPhone em modo avião. Classe A. app/docs/CORTES.md:785–787; app/docs/LEIS.md:101.
- Preservar aparência e posição do botão, código do aplicativo e porta única de escrita. app/templates/core/dashboard_colaborador_v2.html:30–39; CLAUDE.md:124–125; x_1_aval.txt, item 5 e Proibido.

**5. Desligamento**

Preparar chave reversível para desativar a nova casca offline, servir versão compatível do SW e preservar IndexedDB e a proteção de autoria. Reversão ensaiada antes do pouso, com deploy e smoke. O aparelho isolado receberá a mudança ao reconectar. app/core/views.py:544–586; app/docs/RELATO-ARQUIVO.md:46629.

**Motivo da recomendação:** 43 pessoas dependem do site, sem alternativa de uso demonstrada no período. Há falhas concretas de perda silenciosa e um 500 observado. Dado raspado, linhas 12–67; app/static/pwa.js:166–179.

_8373 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
