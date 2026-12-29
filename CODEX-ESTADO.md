# CODEX-ESTADO

> Ultima resposta processada: **29/12/2026 07:59** · publicado em **29/12/2026 07:59** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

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

## 29/12 07:56 · sessao b354a685171f · - · - · origem=Ronald (tmux)

- O maior posto teve 10 pessoas identificadas em 28/12. Sete origens diferentes tiveram mais de uma pessoa no mesmo dia, somando 18 pares origem-dia. Sucessos do aplicativo sem carimbo ficam fora da contagem. Fonte: x_3.
- Oito pares origem-dia tiveram sucesso em hora posterior à recusa. Outros 17 coincidiram na mesma hora, sem ordem demonstrável. Identidade da conta recusada [nao medido]. Fonte: x_3.
- A origem com 29 recusas em 28/12 teve sete entradas de quatro pessoas após as 13h. Um limite diário de 20 prenderia essas quatro pessoas e possivelmente uma quinta. Fonte: x_3.
- Site apresenta mensagem e dica, HTTP 200. app/core/views.py:77-81; app/templates/login.html:122-126.
- Aplicativo deve receber 401 com `erro_codigo`, `erro_msg`, `erro_dica` e `erro`, conforme app/api/views_core.py:197-211 e app/api/views.py:217-231. O tratamento efetivo pelo aplicativo atual [nao verificado]. O precedente Android com 403 mostrava credenciais inválidas. app/api/tests/test_api_login.py:98-102.
- A trilha atual de sucesso registra o identificador de login na descrição. Substituir por identificação interna e descrição neutra no futuro contrato. app/core/views.py:73-74.

## 29/12 07:55 · sessao bd6492ed4c6b · - · - · origem=Ronald (tmux)

- Porta já compartilhada pelas duas cascas: `autenticar_colaborador`, em app/api/login_helpers.py:130-147. Consumidores em app/core/views.py:55-58, app/api/views.py:222-232 e app/api/views_core.py:202-212.
- O `/admin/` tem autenticação própria. O corte manda unificar as três portas na resolução dos dois identificadores da conta. app/docs/CORTES.md:3194.
- Limite temporal por conta é decisão nova. Proponho corte para um único predicado na autenticação e aproveitamento do escritor de credenciais. app/core/credenciais.py:57-95.
- Limite compartilhado entre processos exige estado compartilhado. O limitador de PDF existente usa memória por processo. app/chamados/views.py:1285-1313.
- Troca e redefinição limpam o contador temporal pelo escritor existente. Permissão administrativa existente, `gerir_usuarios`, com trilha obrigatória por `evento(estrito=True)`. app/core/credenciais.py:99-135,252-261,295-321; app/core/views_usuarios.py:30-31; app/core/observ.py:94-110.
- Registrar PK ou HMAC secreto do identificador desconhecido, hora, resultado e casca. Retenção proposta de 30 dias. Nunca interpolar username na trilha nova, pois pode conter documento. app/core/identifiers.py:81-94; app/core/views.py:73; app/core/credenciais.py:315-318.
- Caddy apenas encaminha as duas cascas. Caddyfile:7-19. O anexo x_4 confirma ausência de limitador de entrada anterior ao sistema.
- ESCOPO-POR-BASE primeiro, incluindo conferência sobre a árvore que efetivamente subiu. app/docs/CORTES.md:3250-3254,3261,3455-3459. Pouso efetivo [nao verificado].

## 29/12 07:55 · sessao e9c6e478ae52 · GESTAO-DE-CAMPO-CELULAR · construtor · origem=Code

Diff entregue em `app/core/tests/test_gestao_campo.py:496`.

**Teto cumprido: 210/210 linhas somadas.** Nesta volta, 37 inserções e 37 remoções, preservando as conferências anteriores.

RED esperado:

- **m1:** incluir `parcial` entre os descobertos faz cair a conferência em `app/core/tests/test_gestao_campo.py:540`.
- **m6:** retirar o recorte da Resolver faz cair a conferência dos argumentos em `app/core/tests/test_gestao_campo.py:559`.
- **m7:** retirar os filtros do painel faz cair a conferência das pessoas retornadas em `app/core/tests/test_gestao_campo.py:532`.

**Ressalva do m1:** o painel normaliza `parcial` em `coberto` (`app/core/services/painel_op.py:260`). O teste confere a cobertura real e depois exercita o rótulo devolvido pelo juiz na fronteira da tela.

Suite, compilação e execução dos mutantes [não verificado], conforme D-4. [nao verificado]

## 29/12 07:54 · sessao aadaa5f89984 · ESMERIL-V2 · leitura · origem=Code

RESUMO: mesma classe sim | decisao: seguir | bloqueia 0 | fila 6 | onde: scripts/backup_all.sh:11

**1. Mesma classe, achado por achado**

- SIM. x_2:5 «A falha intermediária do `tr` pode terminar verde». x_3:5 «se o `printf` emitir parte da lista e morrer». Mesma classe: truncamento silencioso da lista. `scripts/backup_all.sh:11`.
- SIM. x_2:6 «A divisão da lista pode omitir um schema». x_3:6 «Uma lista com `a`, `a\nb` e `b` pode copiar somente `a` e `b`». Mesma classe: divisão indevida de nomes. `scripts/backup_all.sh:17-22`.

**2. Produtores**

- `printf` interno: saída medida inferior a 60 bytes, compatível com uma única escrita atômica no pipe. Se morrer antes dessa escrita, a lista vazia é recusada; depois dela, a lista inteira chegou. Não há produtor demonstrado para a meia lista nesse caminho. `scripts/backup_all.sh:11-15`; `x_5_fatos_medidos.txt:4`.
- Quebra de linha: zero entre os dois clientes medidos. A porta de cadastro recusa esse nome, e tanto a tela quanto o comando de cadastro passam pelo mesmo serviço de criação. Nenhuma outra porta produtora encontrada. `x_5_fatos_medidos.txt:2-3`; `app/tenants/views.py:46-62`; `app/tenants/management/commands/criar_cliente.py:23-32`; `app/tenants/models.py:14-21`.

**3. Decisão**

- Impacto de folha: 0 colabs, 0 minutos, nenhuma competência. `x_1_aval.txt:3`.
- DECIDIDO PELA LEI `CLAUDE.md:162-174`: seguir | contestável. O PRINCIPIO manda passar ao saldo os achados sem produtor.
- Uma volta de uma permitida, 27/60 linhas de produto e 81/100 de teste. Seguir com a cópia atual e seis itens na fila não consome outra volta. `CLAUDE.md:278-281`; `x_5_fatos_medidos.txt:5`. [nao verificado]

**4. Antes do pouso** [nao verificado]

- Comprovar as três recusas previstas no corte e o aviso pelo cron existente. Há testes escritos, mas execução verde e aviso efetivo [nao verificado]. `bin/tests/test_backup_recusa_lista_vazia.sh:44-78`; `bin/cron_run.sh:27-38`.
- RED, mutantes, bateria de host, suite inteira verde e leitura final proporcional ainda [nao verificado]. `CLAUDE.md:150-154,175-178,357-358`. [nao verificado]

## 29/12 07:52 · sessao d3d9c2ded278 · ESMERIL-V2 · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 3 | proximo: seguir os cinco itens, ajustando a coleta do login | onde: CLAUDE.md:326-338 [nao verificado]

**DIVERGENCIA**

- (1) FOLGA — Verde. Os dois bloqueios foram expressamente dispensados. `x_1_aval.txt:5,11`, `app/docs/CORTES.md:3345`.
- (2) ARQUIVOS — Verde. A fatia permanece na obra dona das autoridades de acesso. `CLAUDE.md:273-277`. [nao verificado]
- (3) BIBLIOTECAS — Verde. O agrupamento e a divisão entre construtores respeitam as regras. `.claude/skills/infra-operacional/SKILL.md:21`, `.claude/skills/codex-e-agentes/SKILL.md:36-44`.
- (4) LOGIN — Verde. A correção fechou a divergência de despacho. `CLAUDE.md:326-338`. [nao verificado]
- (5) BATIDA SEM REDE — Verde. A correção fechou a mesma divergência e respeita o limite de dez pessoas. `CLAUDE.md:264-269,326-338`. [nao verificado]

**OBSERVACAO**

- O1. A sonda monta `/app/logs` vazio. Para medir o login, acrescentar `--anexo` com o registro de acesso raspado na mesma chamada, deixando a contagem com o Codex. `bin/sonda_leitura.sh:203,235-240`, `bin/codex_pergunta.sh:940-952`.
- O2. O registro de acesso guarda sete dias. A identificação histórica dos iPhones desde 01/12 depende de registros disponíveis ou de estimativa identificada. `app/core/management/commands/rotacionar_access_log.py:27-32`, `app/colaboradores/models.py:943-950`.
- O3. Nenhuma nova divergência de autorização ou ordem foi encontrada. Os demais requisitos continuam valendo pelos contratos incorporados. `x_1_aval.txt:5-14`.

**NAO VERIFICADO**

- Disponibilidade efetiva dos registros, números das duas medidas e estado atual do segundo comboio. [nao verificado]
- Registro do novo aval e do aval emendado de 06:45 na árvore viva. [nao verificado]

**3, 4 e 5.** Mantidas as respostas da primeira conferência, conforme solicitado. `x_8_primeira_conferencia.md`.

## 29/12 07:51 · sessao 13869d1cb041 · ESMERIL-V2 · verificador · origem=Code

RESUMO: bloqueia 2 | fila 4 | commit 15b5c0d08772221d92db61ac03d77710103de5f0 | proximo: devolver ao corte, teto de uma volta atingido | onde: scripts/backup_all.sh:11

**Bloqueios residuais**

1. O `tr` interrompido agora derruba a cópia. Porém, se o `printf` emitir parte da lista e morrer, o `tr` pode retornar 0, deixando somente os primeiros clientes para copiar. `scripts/backup_all.sh:11-31`.
2. Uma lista com `a`, `a\nb` e `b` pode copiar somente `a` e `b` repetidamente e terminar verde. A admissibilidade e existência desses nomes na base são [nao verificado]. `scripts/backup_all.sh:7-22`.

**Conferência da volta**

- Os dois exemplos de x_2 foram corrigidos, inclusive o nome com espaço. `scripts/backup_all.sh:11-22`.
- `IFS` e `set -f` não afetam o processo próprio de `backup_tenant.sh`. A escolha do Compose antecede ambos. `scripts/backup_all.sh:5-22`, `scripts/backup_tenant.sh:1-10`.
- Teto respeitado pelo diff fornecido. 27 linhas alteradas de produto e 81 adicionadas de teste. `scripts/backup_all.sh:1-31`, `bin/tests/test_backup_recusa_lista_vazia.sh:1-81`.

**Fila**

1. TI — entrega efetiva do aviso e tratamento do rc 2. `bin/cron_run.sh:11-38`.
2. TI — divergência entre o log anunciado e `backup.log`. `app/core/services/crons_quebrados.py:69-70`, `app/config/crons.py:327`.
3. Construtor — item parcialmente fechado. Cobertos arquivo prometido e `mv` falho. Falta preservar uma cópia preexistente **do próprio cliente que falha**. `bin/tests/test_backup_recusa_lista_vazia.sh:26-30,66-78`.
4. TI — colisão preexistente de cópias simultâneas do mesmo schema. `scripts/backup_tenant.sh:9-15`.

Hash independente, execução dos testes, mutantes e comportamento em produção [nao verificado]. [nao verificado]

## 29/12 07:47 · sessao cf739b8e6e7b · ESMERIL-V2 · verificador · origem=Code

RESUMO: vermelho | divergencias 2 | observacoes 7 | proximo: corrigir o despacho das medidas e seguir os itens 1 a 3 | onde: CLAUDE.md:338

**DIVERGENCIA**

- (1) FOLGA — Verde. A dispensa dos dois bloqueios é expressa. Os demais portões continuam valendo. `x_1_aval.txt:5`, `app/docs/CORTES.md:3345`.
- (2) ARQUIVOS — Verde. A fatia pertence à obra que modifica as autoridades de acesso, conforme a ENTRADA-DE-OBRA (4). `CLAUDE.md:273-277`. [nao verificado]
- (3) BIBLIOTECAS — Verde. O agrupamento das trocas respeita a regra de rebuild. `.claude/skills/infra-operacional/SKILL.md:21`.
- (4) LOGIN — Vermelho. O aval diz “por Codex leitura”; o plano atribui a medida à sessão. A regra diz “Sessao principal nao faz sonda [...] nem contagem inline”. Correção: Codex leitura com dados raspados. `x_1_aval.txt:8`, `CLAUDE.md:326-338`.
- (5) BATIDA SEM REDE — Vermelho pelo mesmo motivo. Correção: despachar a medida pelo Codex, usando a porta de sonda existente. `x_1_aval.txt:9`, `CLAUDE.md:328-338`, `.claude/skills/codex-e-agentes/SKILL.md:19-20`.

**OBSERVACAO — conferência do plano**

- O1. Folga: confirmar a dependência AUSENCIA-UMA-VIGENTE no ar, manter os testes de escalas, prova na sombra e AVISO após deploy. `app/docs/CORTES.md:3338,3344-3347`.
- O2. Arquivos: incluir titular, órfãos, quadro neutro, isolamento entre clientes e testes por pasta. `tem_acao` recebe ações alternativas (OU); direitos cumulativos exigem conferências separadas. `x_1_aval.txt:6,14`, `app/colaboradores/mixins.py:322-337`.
- O3. O Dockerfile principal está dentro de `app/`, portanto cabe ao construtor Codex caso precise mudar. Caddyfile e mensageria ficam fora dessa faixa. `app/Dockerfile:37-38`, `.claude/skills/codex-e-agentes/SKILL.md:36-44`.
- O4. Bibliotecas: preservar os grupos 1+3, 4+5 e 2+6, segunda imagem derivada da primeira, teto 180/220 e uma volta por imagem. Falha exclui a biblioteca; AVISO inclui tempo parado e janela. `x_1_aval.txt:7`.
- O5. Login: a medida deve investigar bloqueio anterior ao sistema. O log registra origem, rota e status; a recusa web renderiza HTML, enquanto a API devolve status explícito. `app/gunicorn.conf.py:48-49`, `app/core/views.py:77-81`, `app/api/views_core.py:206-211`.
- O6. PWA: o contrato deve incluir abertura sem rede, identidade da fila, desfecho do 400, 5xx e câmera, com causa da reversão e RED offline. `app/docs/BACKLOG.md:2125,2740,2835`, `x_1_aval.txt:9`.
- O7. A ordem proposta está conforme o corte. Ambos os contratos voltam em AVISO, com teto e uma recomendação. `x_1_aval.txt:10-12`.

**NAO VERIFICADO**

- Registro dos dois cortes de 29/12 na cópia, estado atual do segundo comboio, código final da folga e respectivos resultados de testes. [nao verificado] [nao verificado]
- BACKLOG da folga diverge em atualização temporal do anexo, que traz a parada posterior. `app/docs/BACKLOG.md:2954`; atualização na árvore viva [nao verificado].
- Recusas reais de login, bloqueios externos, população PWA, aparelhos compartilhados, cobertura do aplicativo iPhone e perdas de acesso por setor. [nao verificado]

**3. BIBLIOTECAS**

- Sim. A trava aceita comando arbitrário e mantém o `flock` durante sua execução. `bin/trava_teste.sh:14-20,266-273,328-338`.
- Usar contêiner irmão, `$TESTE_DOCKER`, `teste_envfile`, LABELS da régua, montagem existente e settings CI. `bin/suite.sh:834-895`, `.claude/skills/suite-e-pistas/SKILL.md:45`.
- Um run por banco, com veredito pelo rc do processo. `CLAUDE.md:146-149`, `app/docs/LEIS.md:103`.
- Fora da bateria de host, que voltou a exigir VM exclusiva e carga de um minuto abaixo de 5. `app/docs/CORTES.md:1551,1554,1558,2364`.
- A suite normal e as pistas usam `saas-hasner-core:latest`; o certificado de pouso continua pelas pistas após a troca. `bin/suite.sh:876-895`, `bin/pista_roda.sh:38-49`, `.claude/skills/suite-e-pistas/SKILL.md:46`.
- Core: `app/requirements.txt:12-33`, consumido por `app/Dockerfile:37-38`; serviços core e UI. `app/docs/TICKETS.md:903`, `app/docs/INFRA.md:37-43`.
- Mensageria: `mensageria/requirements.txt:1-5`, consumido por `mensageria/Dockerfile:1-4`; serviço mensageria. `docker-compose.mensageria.yml:1-4,24`.
- Atenção ao teste da mensageria: host `db` fixo, banco configurável. Exige ambiente isolado. `mensageria/config/settings.py:30-36`.
- Compose principal excluído do versionamento. Mapeamento efetivo das imagens na VM [nao verificado]. `.gitignore:40-41`.

**4. ARQUIVOS — portas adicionais**

- Maço de holerites, que lê os PDFs diretamente. `app/holerite/views.py:917-948`.
- ZIP de atestados, que abre os documentos diretamente. `app/relatorios/views.py:350-398`, `app/ponto/services/atestados_lote.py:135-157`.
- Espelho avulso mensal e de período livre. `app/relatorios/views.py:1110-1205`.
- Espelho de rescisão e histórico, já com alcance pessoal. `app/folha/views_rescisao.py:90-111`.
- TXT e PDF de exportação da folha, com guarda de direito. `app/folha/views.py:664-679,957-975`.
- Preservar download nativo pelo titular e link assinado. `app/api/views.py:1233-1272`, `app/holerite/views.py:1416-1439`.
- `/plano/*` contorna a autorização Django. Conteúdo pessoal nessa pasta [nao verificado]. `Caddyfile:34-36`.

**5. O que segura cada entrega**

- (1) Dependência no ar, junção provada, suite certificada, bateria, APROVA-DIFF e deploy. Desconto, falta indevida, abono sem motivo ou trilha e pergunta reaberta continuam bloqueando. `app/docs/CORTES.md:3344-3347`, `x_1_aval.txt:5`.
- (2) Tela que grava e conta de campo prontas; virada autorizada; provas por pasta, contagens e nova certificação da árvore que sobe. `x_1_aval.txt:6,14`, `app/docs/CORTES.md:3316`.
- (3) Provas da imagem candidata, comandos de troca e volta, janela medida e autorização expressa para recriar serviços. `x_1_aval.txt:7`.
- (4) Medida agregada e contrato completo, com recuperação do bloqueio, em AVISO. `x_1_aval.txt:8,10`.
- (5) Medida do risco; abaixo de dez, lista; a partir de dez, contrato completo em AVISO. `x_1_aval.txt:9-10`.

## 29/12 07:40 · sessao 8f886c73253b · PILHA-DA-BATIDA-RECALCULO-INLINE · verificador · origem=Code

RESUMO: bloqueia 1 | fila 1 | commit 721130a1c33ee0468558c08bc3370cf5c4444935 | proximo: corrigir import e rever primeiro passo | onde: app/ponto/services/conta_pendente.py:18

**Bloqueio 1 — incompatibilidade na janela do pouso.** [nao verificado]

1. Worker antigo recebe POST em `/ponto/offline-pendentes/` e carrega `registro_batida` antigo. (app/ponto/views.py:464)
2. O primeiro passo chega ao disco enquanto o worker conserva o módulo antigo em memória. (bin/deploy.sh:4)
3. O mesmo worker abre o espelho pela primeira vez, carregando `espelho.py` novo, que importa `conta_pendente.py`. (app/ponto/views.py:163, app/ponto/services/espelho.py:12)
4. O import de `obrigacoes_excepcionais` encontra o módulo antigo sem esse nome e levanta `ImportError`. (app/ponto/services/conta_pendente.py:18)
5. O checador não alcança essa cadeia porque examina imports dentro de funções. (bin/import_tardio_contra_o_ar.py:64)

**Demais conferências**

- Só soma pelo x_2 fornecido. Imports sem ciclo aparente ou carregamento antecipado de modelos. A declaração do juiz altera intencionalmente o catálogo e o diagrama. (app/ponto/registro_batida.py:1, app/core/juizes.py:330, app/core/management/commands/gerar_diagrama.py:344)
- Nenhum chamador de produção encontrado para executar as funções novas. (app/chamados/reconciliador.py:1585, app/ponto/registro_batida.py:171, app/ponto/services/espelho.py:144, app/relatorios/cartao_pela_celula.py:212)
- Os quatro corpos conferem com x_3, ressalvada a mudança dos imports. (app/ponto/services/conta_pendente.py:24-81)
- Juiz declarado conforme o corte e com função existente. (app/docs/CORTES.md:2286, app/core/juizes.py:330, app/ponto/services/conta_pendente.py:84)
- Proibido preservado no diff fornecido. A chave tem somente leitor novo e nenhuma exposição encontrada na tela de parâmetros. (app/ponto/registro_batida.py:171, app/core/views_config.py:581)

**Fila 1 — dono: construtor da obra.** Completar o cabeçalho `@chama` com `escala/models.py` e `ponto/turnos.py`, dependências efetivas omitidas. (app/ponto/services/conta_pendente.py:10-14,27,69)

Hash e pai sem confirmação independente, pois a cópia não contém metadados Git. Ocorrência em produção, suíte e bateria [nao verificado]. [nao verificado]

## 29/12 07:40 · sessao 20dab1458486 · ESMERIL-V2 · verificador · origem=Code

RESUMO: bloqueia 2 | fila 4 | commit 83469407d562525a45501422c44497f5c06cae18 | proximo: corrigir as duas aceitações indevidas | onde: scripts/backup_all.sh:11

**BLOQUEIOS**

1. A falha intermediária do `tr` pode terminar verde. Reprodução estática: consulta retorna dois schemas; primeiro `tr` entrega apenas o primeiro e é interrompido; segundo `tr` termina com rc 0; somente o primeiro cliente é copiado e o script retorna 0. `scripts/backup_all.sh:11-27`.
2. A divisão da lista pode omitir um schema. Com a lista contendo `a`, `a b` e `b`, o laço copia `a` e `b` repetidamente e pode terminar verde. A admissibilidade desses nomes na base é [nao verificado]. `scripts/backup_all.sh:11-18`.

**CONFERÊNCIA**

- Consulta falha, inclusive depois de emitir resultados, e lista vazia retornam rc 1. `scripts/backup_all.sh:7-15`.
- Falhas detectadas de `pg_dump`, `mv` e `pg_restore -l` acumulam o schema faltante, permitem copiar os demais e retornam rc 1. `scripts/backup_tenant.sh:2-16`, `scripts/backup_all.sh:17-27`.
- O aviso identifica o schema faltante, sem consultar dados pessoais. `scripts/backup_all.sh:7,21-25`.
- Nenhum limite de tamanho foi introduzido. A retenção continua em 14 dias e falhas anteriores à validação impedem sua execução para aquele cliente. `scripts/backup_tenant.sh:4-17`.
- Sintaxe compatível com dash por inspeção. No caso bom, permanece um caminho de arquivo por cliente no `backup.log`. `scripts/backup_all.sh:18-19`, `scripts/backup_tenant.sh:18`, `app/config/crons.py:327`.
- O teste cobre as três recusas com Docker simulado e HOME temporário. `bin/tests/test_backup_recusa_lista_vazia.sh:12-59`.
- O diff fornecido respeita o PROIBIDO e o teto: 23 linhas alteradas de produto e 67 de teste. `scripts/backup_all.sh:1-27`, `bin/tests/test_backup_recusa_lista_vazia.sh:1-67`.

**FILA**

1. TI: abertura efetiva da pauta depende do envelope sobreviver e do Docker responder. Inclui interrupção geral, disco cheio e rc 2 ignorado. `bin/cron_run.sh:11-38`.
2. TI: a pauta usa por padrão `logs/backup_all.sh.log`, enquanto o cron grava `backup.log`. `app/core/services/crons_quebrados.py:69-70`, `app/config/crons.py:327`.
3. Construtor: ampliar teste para retorno 0 sem arquivo, falha de `mv` e preservação de cópia preexistente do cliente que falha. `bin/tests/test_backup_recusa_lista_vazia.sh:29-64`.
4. TI: risco preexistente de colisão entre duas cópias do mesmo schema no mesmo segundo. `scripts/backup_tenant.sh:9-15`.

Hash independente, execução em dash do host, RED, mutantes e aviso efetivo em produção [nao verificado].

## 29/12 07:32 · sessao d972ae6948d6 · GESTAO-DE-CAMPO-CELULAR · construtor · origem=Code

**Cura entregue na cópia.**

- `dias_do_fato` aceita `ids_visiveis` e recorta as perguntas pela âncora autorizada. Sem o parâmetro, preserva a leitura anterior. `app/chamados/juizes.py:197-245`
- Somente `_casos_pessoa` fornece o recorte, sem acrescentar consultas. `app/core/views_gestao_campo.py:93-95`

**RED-CERTO**

- R1 confere data, lista e contagem do titular antes e depois da alteração da pergunta interna. Mutante: retirar o filtro por `ids_visiveis`. `app/core/tests/test_gestao_campo.py:410-424`
- R2 confere a data para o outro supervisor nos dois meses. Mutante: excluir todas as perguntas quando há recorte. `app/core/tests/test_gestao_campo.py:440-445`

**Tetos conferidos por `git diff --numstat`:**

| Categoria | Linhas somadas | Teto |
|---|---:|---:|
| Produto | 220 | 220 |
| Testes | 210 | 210 | [nao verificado]

Suíte, compilação e execução dos mutantes reservadas à sessão, conforme D-4. Resultados [nao verificado]. [nao verificado]

## 29/12 07:27 · sessao 17b3e345b73b · PILHA-DA-BATIDA-RECALCULO-INLINE · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 8 | proximo: juntar a fila e abrir a fatia 1 na vez prevista | onde: bin/codex_pergunta.sh:335

**DIVERGENCIA:** nenhuma. O plano corrigido respeita a cerca de escrita do wrapper e o escopo dos dois itens do aval. `bin/codex_pergunta.sh:335-359`, `x_1_aval.txt:5-10`.

**OBSERVACAO**

1. Trancar depois do TXT tem fundamento expresso. A tranca encerra chamados e perguntas sem alterar ata, célula ou folha. `app/docs/CORTES.md:1137`, `app/ponto/services/fechamento.py:1803-1814`.
2. A parada pela volta curta foi expressamente dispensada. Registrar os dois pontos restantes, com os números fornecidos. `app/docs/CORTES.md:3244`, `x_1_aval.txt:5-7`.
3. Preservar o comboio montado e manter os avisos da Resolver fora do pouso da batida. `app/docs/CORTES.md:3322`.
4. Os dois passos precisam respeitar a árvore certificada, o merge seguido de deploy e o APROVA-DIFF correspondente quando exigível. `.claude/skills/raias-e-pouso/SKILL.md:42-49`, `bin/disjuntor.py:2587`.
5. A fatia 1 deve detectar arquivo faltante da corrida atual, preservar a retenção existente e retornar exit 1 na falha. `scripts/backup_tenant.sh:9-17`, `bin/cron_run.sh:22-38`.
6. Incluir expressamente no plano da cópia a suíte inteira verde, a bateria de host e a certificação antes do pouso. `CLAUDE.md:176-178`, `.claude/skills/suite-e-pistas/SKILL.md:18-23`.
7. A cópia fica concluída quando houver primeiro efeito real medido e registrado. `.claude/skills/raias-e-pouso/SKILL.md:67-72`.
8. Descer a parada como RESPONDIDA pelo aval e registrar as fatias restantes sem vez. `.claude/skills/paradas-e-avais/SKILL.md:54-56`, `x_1_aval.txt:6-8`.

**NAO VERIFICADO**

- Registro dos dois avais mais recentes e atualização de 29/12 do BACKLOG na árvore viva. [nao verificado]
- Conteúdo do commit `6bf415d0c`, provas anteriores e composição efetiva dos comboios. [nao verificado]
- Identificador da pessoa de 09/2026, números do painel e confirmação independente das 39 combinações de produção. [nao verificado]

**3. Condições restantes do BATIDA-RESPONDE-ANTES-2612-1355**

- Caso de origem na sombra, com o pico das 07:00. `app/docs/CORTES.md:2286`.
- TXT com contas pendentes igual, linha a linha, ao TXT posterior. `app/docs/CORTES.md:2286`.
- Provar HE nova, mudança de veredito e empresa sem mensal, conforme o complemento. `app/docs/CORTES.md:2288`.
- Número final igual nos dois caminhos em todas as provas do contrato. `app/docs/CORTES.md:2286`.
- Chave desligada, resposta e consultas iguais às atuais, salvo leitura da chave. `app/docs/CORTES.md:2286`.
- Chave ligada, falha do pedido preserva a batida e dispara a conta na hora. `app/docs/CORTES.md:2286`.
- Tempo de chegada da conta medido. `app/docs/CORTES.md:2286`.
- Preservar as regras de aprovação, conta pendente, alarme e competência guardada. `app/docs/CORTES.md:2286`.
- Manter a marca de conta chegando nos leitores determinados. `app/docs/CORTES.md:2288`.
- Caiu a espera pela entrega da competência 12. A ativação da chave continua reservada ao titular, empresa por empresa. `app/docs/CORTES.md:3314-3321`.
- Permanecem os demais portões obrigatórios, inclusive RED, mutantes, suíte e leitura final. `app/docs/CORTES.md:2286`, `CLAUDE.md:175-178`.

**4. Cópia do banco**

- Comando principal e dump por cliente: `scripts/backup_all.sh:5-8`, `scripts/backup_tenant.sh:9-17`.
- Chamador diário às 04:25: `app/config/crons.py:327`, `app/config/crons.py:2045`.
- Aviso por Pauta de sistema à TI e contador no placar: `bin/cron_run.sh:27-38`, `app/core/services/crons_quebrados.py:48-66`, `bin/placar_code.sh:471-473`.
- Fora da JUIZ-FECHADA e proibido ao Codex construtor. A própria sessão constrói corretamente em cópia. `bin/codex_pergunta.sh:335-359`, `.claude/skills/codex-e-agentes/SKILL.md:43-45`.

## 29/12 07:26 · sessao 75bee786fa27 · ESCOPO-POR-BASE · verificador · origem=Code

RESUMO: verde | fila 4 | commit ca14dd811b8803bd3c5b0c36a3c72928df0096c1 | proximo: suíte inteira no topo do comboio | onde: app/core/tests/test_contract_configuracao_nao_mente.py:254

**1. Retirada da folga**

- Sim, pelo diff fornecido. Mudam as contagens do TXT e uma linha de contexto do miolo. Senha, tela e data têm diferenças vazias. `x_2_diferenca_do_encaixe.txt:1-26`.
- Nenhuma dependência residual dos quatro identificadores procurados no código de produção. O único homônimo em teste trata do botão Cobrar dia. `app/chamados/tests/test_cobrar_dia.py:98-107`.

**2. Contratos — contagens conferidas por leitura estática**

- Configuração: 46 CONSUMIDO, 27 CADASTRO, zero SEM_EFEITO, 73 declarações. `app/core/tests/test_contract_configuracao_nao_mente.py:239-257`.
- Classificação: 9 em A2−A1 e 131 em B2−B1, listas integralmente iguais ao censo recalculado. `app/core/medida_turno_do_par.py:447`, `app/core/tests/test_medida_turno_do_par.py:633-637`.
- Mapa: as dez linhas da tabela de cobertura conferem. Família tela com 12 juízes, uma pergunta sem juiz e 106 pendentes. `app/docs/MAPA.md:95-106`, `app/core/juizes.py:755-774`.

**3. Migrations — ordem compatível**

- Colaboradores: cadeia única 0059 → 0060 → 0061 → 0062 → 0063. `app/colaboradores/migrations/0060_empresa_data_inicio_rescisao.py:5`, `0061_contas_e_setores.py:171`, `0062_nome_reservado_conta.py:8`, `0063_conta_praca.py:6`.
- Core 0019 depende de core 0018 e colaboradores 0059. Folha 0015 depende de folha 0014 e colaboradores 0059. `app/core/migrations/0019_troca_obrigatoria_da_conta.py:42-45`, `app/folha/migrations/0015_rescisao_e_quem_saiu_no_mensal.py:74-78`.
- Nenhuma dependência de ponto 0083. Ponto termina em 0082. A ordem TXT → senha → miolo → tela → data é compatível com as dependências declaradas. Aplicação isolada em banco [nao verificado].

**4. Ponto 5 de x_5 — bloqueio encerrado pelo corte**

- O item (2) determina expressamente: “a marca se le na entrada, por qualquer porta de login, e fica na sessao” e “Quem estava dentro quando eu clico Exigir so e cobrado na proxima entrada”. `app/docs/CORTES.md:3251`.
- A cláusula geral que segura o pouso por acesso de conta marcada deve ser lida junto dessa regra específica. A derrubada de sessões é exigida para Redefinir. `app/docs/CORTES.md:3251-3252,3264`.
- A migration semeia a marca, o login carimba a sessão e o middleware lê esse carimbo. O comportamento corresponde ao corte. `app/core/migrations/0019_troca_obrigatoria_da_conta.py:15-38`, `app/core/signals.py:75-88`, `app/core/middleware.py:13-15`.
- A sonda das 07:14 registra 27 contas, cinco seriam marcadas e zero tinham sessão aberta. `x_7_sessoes_medidas.txt:1`.

**Fila — quatro itens já registrados em x_5**

- Autoria da criação de cliente. `app/core/observ.py:119`.
- Concentração de apresentação. `app/core/views_contas_setores.py:262`.
- Enter seguido da seta do mês. `app/templates/core/_data_digitada.html:1-7`.
- Data da gestão de campo. `app/templates/core/partials/_painel_campo_dia.html:8-9`.

Identidade Git independente, regeneração integral do mapa, suíte inteira e estado de produção posterior à sonda [nao verificado]. [nao verificado]

## 29/12 07:25 · sessao ca205fef592a · GESTAO-DE-CAMPO-CELULAR · verificador · origem=Code

RESUMO: bloqueia 1 | fila 4 | commit 1ae27bc38fe723215ebdef84678a367c6d86963e | proximo: corrigir o recorte da data do fato | onde: app/core/views_gestao_campo.py:96

## Bloqueio

**B1 — Informação do chamado interno altera a data e a contagem dos chamados comuns do titular.**

- `dias_do_fato` consulta todas as perguntas da disputa do chamado comum, inclusive aquelas cujo destino é um interno excluído. A filtragem por âncora acontece depois, quando o mês já foi composto. `app/chamados/juizes.py:234-245`, `app/core/views_gestao_campo.py:96-105`.
- Reprodução pela porta HTTP: na fixture existente, deixar `self.credito` sem data própria e atribuir 03/01/2027 à pergunta destinada a `self.internos[0]`. Entrar como titular e abrir `/webview/gestao-campo/pessoa/<pk>/mes/2026/12/` e depois janeiro. O chamado comum desaparece de dezembro e revela em janeiro a data da pergunta excluída. `app/core/tests/test_gestao_campo.py:318-335`, `app/core/views_gestao_campo.py:99-103`.
- **Teste que falharia:** ampliar R10 e R16 para exigir que alterar exclusivamente uma pergunta ancorada num interno preserve as datas, listas e contagens dos chamados visíveis ao titular. `app/core/tests/test_gestao_campo.py:386`.
- Reprodução demonstrada pelo código. Execução HTTP e ocorrência em produção [nao verificado].

## Conferência dos sete pontos

1. **Recorte:** as quatro portas compartilham a autorização, reconsultam a CAMPO ativa e os donos vigentes, e buscam a pessoa dentro da equipe autorizada. Parâmetros de consulta não ampliam esse universo. `app/core/urls.py:27-30`, `app/core/views_gestao_campo.py:131-145`, `app/colaboradores/services/estrutura.py:349-357`.
2. **Titular:** lista, histórico direto, crédito das perguntas e marca do chamado no calendário têm recorte autorizado. A exceção identificada é B1. `app/core/views_gestao_campo.py:95-108,144-145`, `app/colaboradores/services/calendario.py:647-667`.
3. **Sigilo:** assunto, descrição, opções e respostas livres ficam fora da projeção. Histórico usa rótulos fixos. A frase de entrega ao aparelho contém somente estados e horários. `app/core/views_gestao_campo.py:85-123,167-170`, `app/chamados/services/pergunta_no_aparelho.py:78-88`.
4. **Número:** turno noturno, marcos, horários, batidas retratadas e GPS vêm dos leitores da casa. O calendário utiliza o D4. Não identifiquei cálculo próprio de ponto. `app/core/views_gestao_campo.py:156-173`, `app/chamados/services/resolver.py:360-390`, `app/colaboradores/services/calendario.py:824`.
5. **Só lê:** GET e HEAD são os únicos métodos aceitos. Nenhum escritor funcional identificado no fluxo novo. O telefone utiliza `tel:`, com os dígitos do cadastro. `app/core/views_gestao_campo.py:131-135`, `app/colaboradores/services/ficha.py:230`, `app/templates/core/_gestao_campo_pessoa.html:5`. Escrita indireta em execução [nao verificado].
6. **Custo:** há crescimento por dia com batida e por entrada, inclusive no mês. `app/colaboradores/services/calendario.py:831,916`, `app/ponto/presenca.py:29-80`.
7. **Página que cai:** data inválida é recusada, telefone ausente é tratado e dia sem célula recebe uma estrutura vazia do leitor. `app/core/views_gestao_campo.py:138-140`, `app/templates/core/_gestao_campo_pessoa.html:5`, `app/escala/services/leitor_celula.py:520-532`. Os demais extremos em execução [nao verificado].

## Fila

| Achado | Dono |
|---|---|
| Consultas por dia e por entrada, inclusive para informação geográfica descartada pela projeção. `app/colaboradores/services/calendario.py:831,916` | Calendário |
| Rótulo genérico de dia aberto afirma ausência de saída mesmo quando o D4 informa saída registrada. A indicação específica de feriado também se perde. `app/ponto/status_dia.py:294`, `app/colaboradores/services/calendario.py:898,958`, `app/templates/core/_gestao_campo_pessoa.html:40` | Pessoa |
| Perguntas de conversa são excluídas de Hoje e da alimentação dos verbos, embora o fio administrativo as carregue. `app/chamados/juizes.py:2710`, `app/chamados/services/fio.py:306`, `app/core/views_gestao_campo.py:105-107` | Chamados |
| Ampliar os testes HTTP para perda do posto nas quatro rotas, ausência de escala e telefone, e dia futuro. `app/core/tests/test_gestao_campo.py:352-385` | Testes |

A prova verde de r_6b foi informada no dado fornecido. Conferência independente dos resultados [nao verificado]. [nao verificado]

## 29/12 07:22 · sessao b9d783a88c37 · PILHA-DA-BATIDA-RECALCULO-INLINE · verificador · origem=Code

RESUMO: vermelho | divergencias 1 | observacoes 4 | proximo: juntar a fila da batida e corrigir o despacho da copia | onde: bin/codex_pergunta.sh:335

**DIVERGENCIA**

1. **Cópia, construtor.** O aval libera construção da fatia 1 (x_1_aval.txt:6-7), mas o plano escolhe Codex para alterar `scripts/backup_all.sh`. O wrapper proíbe expressamente arquivos fora de `app/`, `bin/`, `.claude/` e `CLAUDE.md`, com recusa rc 3. Menor correção: “construtor opus em cópia”, mantendo teto, RED e verificação. (bin/codex_pergunta.sh:335,425; .claude/skills/codex-e-agentes/SKILL.md:38)

**OBSERVACAO**

1. Batida liberada. A tranca retira chamados da fila sem alterar folha, ata ou célula. As perguntas saem por leitura, preservando a L-051. O aceite escrito é compatível com a regra do gravado exportado. (app/ponto/services/fechamento.py:1805-1812,1840-1843; app/chamados/services/competencia_trancada.py:202-205; CLAUDE.md:193)
2. Cada passo do pouso deve corresponder à árvore certificada, com merge e deploy no mesmo ato. O comboio respeita o limite de espera de 30 minutos. (.claude/skills/raias-e-pouso/SKILL.md:41-49; app/docs/CORTES.md:3151)
3. Cópia com RED, defeitos plantados, verificador, suíte e leitura final. Aplicar o rito operacional de pouso próprio e primeiro efeito real medido, pois o comando é chamado pelo cron. (.claude/skills/cura-e-selos/SKILL.md:38-41; .claude/skills/raias-e-pouso/SKILL.md:67-72; app/config/crons.py:327)
4. Registro conforme o aval, incluindo os dois achados sem vez. A unidade da medida fornecida é 39 combinações empresa/competência, com zero casos alcançados. (x_1_aval.txt:5; x_6_a_parada_da_fila.md:24; .claude/skills/paradas-e-avais/SKILL.md:54)

**NAO VERIFICADO**

- Commit 6bf415d0c, árvore juntada, resultados das provas, composição do comboio das 09:20 e instalação efetiva dos crons. [nao verificado]
- Identificação da pessoa da competência 09/2026 e avais de 29/12 na árvore disponível. [nao verificado]

**3. Condições restantes do BATIDA-RESPONDE-ANTES**

- Caso de origem na sombra, incluindo o pico das 07:00. (app/docs/CORTES.md:2286)
- TXT com contas pendentes idêntico, linha a linha, ao TXT após as contas chegarem. Nenhuma retenção por pendência. (app/docs/CORTES.md:2286)
- Número final igual em todas as provas do contrato. (app/docs/CORTES.md:2286)
- Chave desligada, resposta e consultas iguais às atuais, salvo leitura da chave. (app/docs/CORTES.md:2286)
- Chave ligada, falha do pedido conserva a batida e executa a conta imediatamente. (app/docs/CORTES.md:2286)
- Tempo de chegada da conta medido. (app/docs/CORTES.md:2286)
- Chave somente após fatia 2 no ar, por ato do titular. A espera pelo TXT da 12 caiu, preservando a autorização empresa por empresa. (app/docs/CORTES.md:2286,3314-3316,3321)

**4. Cópia do banco**

- Comando principal e executor por cliente — scripts/backup_all.sh:5-8; scripts/backup_tenant.sh:9-17.
- Chamador agendado às 04:25 — app/config/crons.py:327,2045.
- Aviso por Pauta de sistema à TI e contador no placar — bin/cron_run.sh:27-38; app/core/services/crons_quebrados.py:57-75; bin/placar_code.sh:471-473.
- Fora da JUIZ-FECHADA, porém proibido ao construtor Codex pela restrição de diretórios — bin/codex_pergunta.sh:335,345-355.

## 29/12 07:15 · sessao 6ec90b04cafb · ESMERIL-V2 · leitura · origem=Code

RESUMO: verde | bibliotecas 11 | passos 6 | teto 180 linhas de produto e 220 de teste, 6 voltas | urgente: certifi, DRF, pdfminer, pypdf, urllib3, PyJWT | proximo: passo 1 | onde: app/requirements.txt:13
RECOMENDACAO: aprovar as trocas em seis fatias, mantendo o login, a leitura de holerites e o recebimento de avisos funcionando para quem usa o sistema. (x_1–x_4)

**AVISO — ESMERIL-V2, contrato do item 2**

Conferência do aval verde para leitura. O anexo x_1 complementa o corte registrado em `app/docs/CORTES.md:3662`. Construção aguarda novo aval. Nenhuma alteração ou teste executado.

## 1. Biblioteca por biblioteca

| Biblioteca | Hoje → alvo | Motivo e possível quebra | Teste da casa | [nao verificado]
|---|---|---|---|
| Django core | 5.2.14 → **5.2.20** | Corrige as falhas da série. A 6.1.4 representa salto maior, sem notas fornecidas. Mudanças em lookups espaciais, `range` e cabeçalhos. Nenhuma quebra nominal localizada. (x_2/x_3; `app/core/busca.py:139-146`) | `app/core/tests/test_busca_pessoa_por_palavras.py:30-58`; `app/tenants/test_isolamento.py:28-63` |
| Django mensageria | 5.1.15 → **5.2.20** | Alinha os dois serviços na série corrigida e elimina `5.1.*`. Incompatibilidades específicas de 5.1 para 5.2 [nao verificado]. (`mensageria/requirements.txt:1`; x_2/x_4) | `mensageria/nucleo/tests/test_api_perguntar.py:39-91` |
| DRF | 3.17.1 → **3.18.3** | A mais nova corrige também a regressão de `order_by_precedence` da 3.18.2. Limites de JSON e formulário podem rejeitar corpos antes tolerados. Mudança de erros `many=True` para dicionário sem consumidor localizado. (x_3; `app/api/corpo_recebido.py:45-77`) | `app/api/tests/test_login_campos.py:34-58`; `app/api/tests/test_corpo_chegou_inteiro.py:69-86` |
| PyJWT | 2.14.0 → **2.15.1** | A mais nova corrige recursão, tipos de claims e padding. As exceções alteradas já são capturadas. Nenhuma quebra identificada em tokens válidos. (x_3; `app/api/credencial.py:228-240`) | `app/api/tests/test_401_diz_qual.py:39-86`; `app/api/tests/test_api_login.py:221-255` |
| urllib3 | 2.7.0 → **2.8.1** | A 2.8.1 acrescenta três correções altas à 2.8.0. Respostas HTTP malformadas passam a ser tratadas mais estritamente. Configuração de proxy que dependesse do comportamento antigo pode falhar. (x_3; `app/chamados/glpi_client.py:61-114`) | `app/chamados/tests/test_glpi_offline.py:43-129` |
| certifi | 2026.7.22 → **2026.11.20** | A mais nova supera a correção mínima 2026.10.18. Certificados retirados podem interromper conexões. Notas específicas ausentes de x_3. Cadeias utilizadas [nao verificado]. (x_2/x_4) | `mensageria/nucleo/tests/test_whatsapp_driver.py:31-38`; `app/chamados/tests/test_push_fcm.py:198-217` |
| pypdf | 6.14.2 → **7.4.2** | Inclui limites de memória adicionais posteriores à 7.2.0. Remoções de APIs depreciadas sem uso identificado. Pode alterar leitura, clonagem e serialização de páginas. (x_3; `app/holerite/motor.py:47-53,94-98`) | `app/holerite/tests/test_selo_c1_parser_vivo.py:70-108`; `app/holerite/tests/test_selo_carona_comunicado.py:69-86` |
| pdfminer.six | 20250506 → **20260107** | Corrige execução de código e desserialização insegura. Novos CMaps e tratamento de erros podem mudar o texto extraído e, consequentemente, o casamento de holerites. (x_3/x_4; `app/holerite/motor.py:98-114`) | `app/holerite/tests/test_selo_c1_parser_vivo.py:70-95` |
| pdfplumber | 0.11.7 → **0.11.11** | Necessário para levar o pdfminer corrigido. Mudanças na extração e nas exceções podem alterar o resultado dos parsers. (x_2/x_3; `app/holerite/motor.py:139-154`) | `app/holerite/tests/test_selo_c1_parser_vivo.py:70-108` |
| Pillow | 11.0.0 → **13.0.0** | Necessária para corrigir as críticas e acompanhar pdfplumber. Remoções de ImageCms, ImageMath e conversões antigas sem consumidor direto localizado. (x_3/x_4; `app/holerite/comprovante.py:82-95`) | `app/holerite/tests/test_selo_comprovante.py:96-105`; `app/holerite/tests/test_selo_verbos.py:201-211` |
| pypdfium2 | 5.13.0 → **5.15.2** | Dependência obrigatória do pdfplumber novo. Versão mínima exigida, sem notas próprias fornecidas. (x_2/x_3) | Mesmo teste real do parser. Cobertura específica da renderização [nao verificado]. | [nao verificado]

## 2. As amarras

- **pdfplumber 0.11.11 + pdfminer 20260107 + Pillow 13.0.0 + pypdfium2 5.15.2** precisam subir juntos. (x_2/x_3)
- SimpleJWT 5.5.1 aceita os alvos Django, DRF e PyJWT pelos mínimos declarados. (`app/requirements.txt:13-15`; x_2)
- django-tenants 4.1.3 aceita Django 5.2 até abaixo de 6.2. As exigências completas da instalada 3.9.0 [nao verificado]. (`app/requirements.txt:16`; x_2)
- ReportLab 5.2.0 exige Pillow 13. A compatibilidade das versões instaladas de ReportLab e qrcode com Pillow 13 deve passar pelo resolvedor e pelos testes de PDF e QR. (`app/requirements.txt:27-28`; x_2)
- Firebase-admin 7.8.0 exige PyJWT ≥2.15.1, cryptography ≥50.0.2, httpx 0.28.1 e novas bibliotecas Google. Preservar 7.4.0 nesta obra. (x_2)
- Requests aceita urllib3 abaixo de 3 na versão mais nova consultada. Os requisitos completos da versão instalada [nao verificado]. (x_2)

## 3. Ordem e fatias propostas

| Passo | Rebuild | Motivo |
|---|---|---|
| 1 | Core, certifi + urllib3 + PyJWT | Corrige confiança TLS, respostas HTTP e leitura de tokens, com alterações pequenas. (x_3/x_4) |
| 2 | Mensageria, certifi | Fecha a mesma crítica no segundo contêiner, isolando o risco TLS. (x_4) |
| 3 | Core, Django + DRF | Protege a entrada pública e permite provar conjuntamente o framework e os parsers. (`app/api/views.py:215-225`; x_3) |
| 4 | Core, bloco obrigatório PDF/Pillow | Corrige execução de código na extração de PDFs externos. (x_2/x_4) |
| 5 | Core, pypdf | Rebuild próprio pelo salto de versão e pela necessidade de atribuir diferenças de leitura e clonagem. (x_3) |
| 6 | Mensageria, Django | Rebuild próprio pelo salto de série e pelas migrações executadas no boot. (`docker-compose.mensageria.yml:24`) |

## 4. O que realmente nos alcança

**Urgente**

- **Certifi CVE-2026-144304, crítica.** Saídas HTTPS para WhatsApp, IA e FCM. Cadeia emSign efetivamente utilizada [nao verificado]. (`mensageria/nucleo/whatsapp.py:55-61`; `mensageria/nucleo/ia.py:79-91`; `app/chamados/fcm_utils.py:88`; x_4)
- **DRF 114136 e 114138.** Login público → negociação de Accept e parser de `request.data`. O caminho existe antes da autenticação. (`app/api/views.py:215-225`; `app/api/login_helpers.py:108-118`; x_4)
- **PyJWT 101918.** Bearer externo → decode sem assinatura em dois sítios. Ambos capturam exceções. Indisponibilidade efetiva [nao verificado]. (`app/api/credencial.py:228-240`; `app/core/middleware.py:187-199`; x_4)
- **urllib3 97689, 141413 e 141414.** Resposta externa do GLPI → requests → leitura JSON/texto. Gatilho interno de streaming [nao verificado]. (`app/chamados/glpi_client.py:61-114`; x_3/x_4)
- **pdfminer 64512 e 70559.** PDF entregue pelo DP → job → pdfplumber → pdfminer. O parser recebe o arquivo externo. Exploração efetiva e acesso a CMap local [nao verificado]. (`app/holerite/views.py:1719-1736`; `app/holerite/motor.py:87-98`; x_4)
- **pypdf 102994–102997, 115572/580/585, 119203–119205, 119207–119209 e 150312.** Mesmo PDF chega à leitura de objetos, fontes, páginas, referências e clonagem. Percurso interno individual [nao verificado]. (`app/holerite/motor.py:47-53,94-98,139-143`; x_4)
- **Django 84429**, moderada, também chega pelos cabeçalhos do login público. (`app/api/views_core.py:195-205`; x_3)

**Demais altas e críticas**

- **Django 132092.** A injeção exige `%` em alias ou transformação de chave, associado a `range` irregular ou `in` bilateral. Na busca, `%` é valor de `contains`, com alias fixo. Nenhum caminho vulnerável localizado. (`app/core/busca.py:139-146`; x_3)
- **Django 15307/124827.** Os usos exigem campos espaciais ou `RasterField`. Os dois serviços usam PostgreSQL comum, sem GeoDjango nos apps configurados. (`app/config/settings/saas.py:22-54,83-94`; `mensageria/config/settings.py:6-10,30-36`)
- **DRF 114137.** A falha de exclusão exige `TokenProxy`. A autenticação da casa usa JWT. (`app/config/settings/base.py:29-51`; x_3)
- **urllib3 97687/141412.** Exigem proxy HTTPS ou redirecionamento de baixo nível. Configuração real [nao verificado]. Endpoint Web Push é fornecido pelo colaborador, mas seu transporte transitivo [nao verificado]. (`app/ponto/views.py:1982-2006`; `app/chamados/push_utils.py:40-47`)
- **pypdf 102993/103000/119206, 102998 e 102999.** APIs de rótulos de página, geração de aparências e anexos embutidos sem chamada direta localizada. Efeito indireto pela clonagem [nao verificado]. (`app/holerite/motor.py:47-53`; x_4)
- **Pillow, decodificadores:** 112398/403/404/897, 96637/39/43/44, 112390/399/400/892, 25990, 42311, 40192, 54058, 59204 e OpenJPEG. As fotos recebidas são guardadas como arquivos; caminho até decodificação vulnerável [nao verificado]. (`app/core/views.py:1060-1074`; `app/ponto/registro_batida.py:460-476`; x_3/x_4)
- **Pillow, encoders:** 112393/896/902, 128067 e 96778 requerem gravação TIFF/JPEG com condições específicas. O QR da casa é PNG gerado localmente. (`app/holerite/comprovante.py:82-95`; x_3/x_4)
- **Pillow, PDF:** 112406/894/895, 96640 e 59200 exigem o parser/escritor PDF da Pillow. Holerites usam pypdf e pdfplumber. (`app/holerite/motor.py:87-98`; x_3/x_4)
- **Pillow, APIs especializadas:** 112392/397/402/893/900, 59197/99, 59205, 54059/60, 55379/80 e 96642. Nenhum uso direto identificado dos filtros, fontes externas, transforms, Ghostscript ou TarIO afetados. Uso transitivo [nao verificado]. (x_3/x_4)
- **cryptography 69247.** Exige decifração PKCS#7 EnvelopedData. A casa usa Fernet, HKDF e assinaturas RSA/EC. Caminho vulnerável transitivo [nao verificado]. Fora das seis fatias. (`app/core/crypto_fields.py:5-27`; `app/api/views.py:180-182`; x_4)
- **aiohttp, msgpack 114613, pyasn1 119194–119197 e sqlparse 54284/59893/71491.** Alcance dos decodificadores vulneráveis por dependência transitiva [nao verificado]. Os 11 avisos altos do aiohttp não vêm detalhados. Permanecem registrados. (x_4)
- A Pillow ainda tem CVE-2026-137940 sem correção indicada. (x_4)

## 5. Como se prova

- Cada fatia exige `pip check`, inventário de versões e suite inteira com a **imagem candidata**, antes da troca. A suite da casa certifica ID, camadas e árvore executada. (`bin/suite.sh:876-895`; `bin/pista_certifica.sh:48-49`)
- Core: `bin/suite.sh --dir <copia> --motivo "pouso ESMERIL-V2"` e control-plane separado com `manage.py test tenants`. (`.claude/skills/suite-e-pistas/SKILL.md:12-26`; `bin/pre-push.sh:198-199`)
- Mensageria: `python manage.py test nucleo` em contêiner irmão com banco isolado, mais prova das rotas compartilhadas. (`mensageria/config/settings.py:30-36,53`; `bin/regua_rotas_mensageria.sh:21-45`)
- Passos 1–3: entrada pelo aplicativo com access e refresh emitidos pela imagem anterior, sem trocar chaves. Validar também token torto, expirado e senha alterada. Adicionar casos de Accept excessivo, charset indevido, JSON acima do limite e JWT aninhado. (`app/api/tests/test_401_diz_qual.py:39-86`; x_3)
- Passos 4–5: mesmo holerite verdadeiro nas duas imagens, localmente, na sombra. Comparar páginas, identificadores, CNPJ, pareamento, tipos, contagem e páginas anexadas usando `dry_run=True`. Nenhum dado pessoal sai da máquina. (`app/holerite/motor.py:312-329,390-395`; x_1)
- Passos 1, 2 e 6: aviso sintético para destinatário de teste, com confirmação de entrega e verificação real do TLS. Os testes existentes simulam o transporte. (`app/chamados/tests/test_push_fcm.py:106-129`; `mensageria/nucleo/runner.py:42-54`)
- A suite pode passar sem o PDF real de bancada, sem rede externa e sem reproduzir os arquivos hostis ou os tokens antigos. Essas são provas adicionais obrigatórias do contrato. (`app/holerite/tests/test_selo_c1_parser_vivo.py:83-95`; `mensageria/nucleo/runner.py:42-54`)

## 6. O ato e a volta

- Construir a imagem candidata em cópia, guardar a imagem anterior por ID e tag, conferir dependências e certificar a candidata. A pista importa a imagem `saas-hasner-core:latest` da VM. A troca dessa tag deverá ocorrer em janela exclusiva, com as cascas antigas ainda rodando. (`bin/pista_roda.sh:36-51`; `bin/suite.sh:876-895`)
- O comando da casa que efetivamente troca a imagem é `docker compose up -d core ui`. Para mensageria, o equivalente é recriar exclusivamente seu serviço com a imagem candidata. O compose principal não está na cópia; invocação exata da mensageria [nao verificado]. (`app/docs/TICKETS.md:903`; `docker-compose.mensageria.yml:1-4`)
- Depois, `bin/deploy.sh --sem-migrate` prova as três cascas, condicionada à conferência das migrações. HUP e restart comum não trocam imagem. (`bin/deploy.sh:20-22,390-396`)
- Indisponibilidade durante a recriação [nao verificado]. Medir em ensaio o intervalo entre a última resposta antiga e a primeira resposta saudável nova, incluindo collectstatic e boot da mensageria. (`app/Dockerfile:44`; `docker-compose.mensageria.yml:24`)
- Reversão proposta: restabelecer a tag da imagem anterior, recriar os mesmos serviços e repetir as provas. Se aparecer migração nova, provar também sua reversibilidade antes do pouso. (`app/docs/INFRA.md:88-97`; procedimento de reversão ainda [nao verificado])
- O rebuild hoje pode atualizar silenciosamente PyJWT, certifi, pdfminer, pdfium, aiohttp, dependências Google, msgpack, pyasn1, sqlparse e outras transitivas. Mensageria também deixa Django, psycopg, gunicorn, httpx e anthropic abertos. (`app/requirements.txt:1-33`; `mensageria/requirements.txt:1-5`; x_2)
- Fixar as dependências transitivas a partir do inventário das duas imagens e permitir diferenças somente pelas amarras acima. As bases Python e pacotes apt também precisam ser conferidos. (`app/Dockerfile:1,30-38`; `mensageria/Dockerfile:1-4`)

## 7. Teto da obra

- **Seis fatias, uma volta por fatia.** Teto proposto de 180 linhas de produto, incluindo os dois requirements, arquivos de constraints e ajustes necessários nos Dockerfiles; 220 linhas de testes. Estimativa [nao verificado], sujeita ao inventário da mensageria. [nao verificado]
- Cruzamentos com obra viva: Contas pela autenticação, arquivos pelo acesso aos holerites e HAIKU-OPERADOR-PERGUNTA pela mensageria. (x_1; `app/docs/BACKLOG.md:3101`)
- O HEIC pendente também depende de janela de rebuild, mas pertence à O30. (`app/docs/BACKLOG.md:3511`)
- O comboio já montado conserva sua vez. Primeiro a cópia externa, depois a permissão dos arquivos, então estas fatias com novo aval. (x_1)

## 29/12 07:15 · sessao 1ed7f3af60c2 · FOLGA-NO-RESOLVER-DIA · leitura · origem=Code

RESUMO: decisao (c) | mesma classe: sim | segura: pontos 1 e 2 | proximo: retirar do comboio e devolver ao autor do corte | onde: app/ponto/services/ausencia.py:1316

**1. Mesma classe: sim.**

- x_2: “Desfazer grava veredito em competência trancada”.
- x_3, ponto 1: “O Desfazer pode passar com mensal aberto e tranca vigente”.
- x_3, ponto 2: “Pode intercalar sua gravação entre o retorno favorável do juiz e `_decidir_no_ato`”.

Os três achados pertencem à classe de escrita em competência protegida.

**2. Ponto 1 — Trancada, sem TXT, mensal aberto**

- O juiz já responde favoravelmente nessa situação, salvo holerite publicado. Sem TXT, a F6 examina o mensal individual. `app/ponto/services/fechamento.py:2079-2111`, `app/ponto/janelas.py:105-114`.
- O defeito do juiz antecede a peça (x_4). Entretanto, o Resolver dia possui também uma consulta à tranca. Portanto, a autorização efetiva de todos os atos humanos não é necessariamente igual. `app/ponto/services/veredito_celula.py:534-539`.
- A volta melhora a proteção do cancelamento onde o juiz veta. Na situação específica examinada, permanece o cancelamento anteriormente permitido e acrescenta-se uma escrita: o veredito `faltou` na célula, quando existe falta aprovada por baixo. `app/ponto/services/ausencia.py:1308-1326`, x_6.
- A peça, portanto, herda a deficiência do juiz e amplia sua consequência sobre a célula.
- Produção possui a condição de competência trancada com mensal aberto sem TXT em nove pares empresa/competência. A coincidência com os abonos candidatos não aparece na sonda. x_5.

**3. Ponto 2 — Corrida**

- A aprovação em lote executa `qs.update()` sem adquirir as mesmas travas do cancelamento. `app/ponto/services/fechamento.py:1647-1656`, `app/ponto/services/ausencia.py:118-145`.
- O problema de sincronização antecede a peça nos cancelamentos e nos atos que consultam a guarda antes de escrever. Sua ocorrência em absolutamente todos os atos [nao verificado]. x_4.
- A volta melhora a proteção antes da consulta favorável, mas permanece a janela concorrente para o cancelamento e a nova lavratura da célula. `app/ponto/services/ausencia.py:1314-1326`.
- A classe já estava registrada no saldo da O121-GERAR-TXT-F2, atualmente encerrada. `app/docs/BACKLOG.md:1419`. Reprodução concorrente executada [nao verificado].

**4. O que segura**

- **Ponto 1: segura.** O corte exige impedir “gravar em competencia que nao aceita ato” (x_1). A nova lavratura fica exposta à deficiência preexistente da guarda.
- **Ponto 2: segura.** A janela concorrente deixa sem garantia a mesma exigência do corte. Aplica-se expressamente “Duvida bloqueia”. `CLAUDE.md:171`.
- Nenhum dos dois constitui regressão introduzida pela volta corretiva em si. Ambos são insuficiências da proteção acrescentada pela volta. x_2, x_3, x_6.
- Dinheiro efetivamente gravado errado ou alteração de competência exportada por esses dois pontos [nao verificado]. O PRINCÍPIO também protege o cumprimento obrigatório do corte. `CLAUDE.md:166-171`.

**5. Decisão (c)**

O teto de uma volta acabou (x_1, x_3). Retirar a relavratura eliminaria parte obrigatória do Desfazer, prevista no item (6) do corte. Redução que preserve o Pronto e resolva os dois bloqueios dentro do teto [nao verificado].

Subir como está conta como **continuar**. A lei não permite continuar dessa forma sem nova palavra do autor do corte. Estourado o teto, permite somente reduzir ou encerrar, sujeitos ao PRINCÍPIO. `CLAUDE.md:277-281`.

**6. Quanto afeta hoje**

- Escrita nova efetivamente alcançada: **0 pessoas, 0 dias, 0 minutos**, pois a marca ainda inexiste em produção. x_5.
- Ponto 1: nove pares empresa/competência, somando 1.895 registros mensais abertos, entre 04 e 08/2026. x_5.
- Exposição potencial após ativação: 192 abonos aprovados, 22 com célula justificada pelo admin, dos quais três com falta aprovada por baixo. Distribuição dos 22: setembro 4, outubro 12, novembro 6. x_5.
- Os candidatos apresentados não coincidem com as competências trancadas apresentadas. x_5.
- Pessoas distintas, dias e minutos do passivo preexistente e impacto efetivo da corrida [nao verificado]. A pergunta (2) permanece parcialmente respondida. `CLAUDE.md:263-269`.

**7. Achado próprio da aprovação selecionada**

Sim. A seleção restringe o conjunto aprovado, mas `_pulados` considera somente impedimentos dentro desse conjunto. Se nenhum selecionado for impedido, a empresa inteira pode ser trancada. `app/ponto/views.py:1302-1304`, `:1347-1358`, `:1390-1395`, x_4.

A dona técnica é a porta de aprovação do Fechamento Mensal, em `app/ponto/views.py:1394`. Obra específica já registrada para esse defeito [nao verificado].

_8357 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
