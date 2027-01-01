# CODEX-ESTADO

> Ultima resposta processada: **01/01/2027 11:48** · publicado em **01/01/2027 11:48** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 01/01 11:48 · sessao 9a2174be0484 · - · - · origem=Ronald (tmux)

Q5 — O gatilho existente de `BEFORE UPDATE OR DELETE` está em `app/colaboradores/migrations/0061_contas_e_setores.py:100-119,286`. Para o livro, a recusa deve ser incondicional. O comportamento do TRUNCATE da suíte permanece [não verificado].

Guardar `colaborador_id` e `empresa_id` escalares preserva a identidade histórica sem acrescentar bloqueios de exclusão. Já existem proteções em `app/ponto/models.py:27` e `app/colaboradores/models.py:573,679`. A troca de empresa ocorre em `app/colaboradores/views.py:1586,1611-1622`. A tabela pertence ao app `ponto`, migrado por tenant (`app/config/settings/saas.py:34-53,83-95`).

A sombra completa restaura todas as tabelas (`bin/sombra.sh:349-362`). O incremental substitui quatro tabelas, usando DELETE (`bin/sombra_incremental.sh:32-68`). O livro deve acompanhar somente a sombra completa nesta fatia. Esvaziá-lo prejudicaria a prova de completude (`bin/sombra.sh:434-451`).

O timestamp cru pode conter texto pessoal arbitrário. A máscara atual realiza UPDATE (`bin/sombra_mascara_pessoal.py:17-58`), incompatível com o gatilho. Proponho reconstrução sanitizada exclusivamente na sombra, preservando a quantidade de linhas [não verificado]. A política publicada prevê cinco anos de guarda para registros de jornada (`app/templates/core/exclusao_dados.html:51-62`).

Q8 — Adequações:

- Inventário de dados pessoais e classificação dos campos em `bin/sombra_regras_pessoais.py:193-198`. O selo consulta esse inventário em `bin/sombra_selo_pessoal.py:24-36`.
- Novo contador nas fixtures e dublês de `app/core/tests/test_fio_mudo_placar.py:81-150`. Asserir esperado apenas para a primeira contagem.
- Comparações integrais de censo e esperado em `app/chamados/tests/test_o261_vigia_fio.py:950-995`.
- Declarar modelo e escritor único em `app/core/portas.py:40-42,108-115`, reforçando `app/ponto/tests/test_chokepoint_batida_gate.py:27-45,72-74`.
- Regenerar mapas pelo gerador (`app/core/tests/test_selo_diagrama_do_codigo.py:44-60`). Atualizar CLASSIFICAR somente se o resultado mudar (`app/core/tests/test_medida_turno_do_par.py:646-648`).
- O teste de migração com alvo fixo está em `app/colaboradores/tests/test_uniformes_pessoa.py:273-285`. A influência da migration nova depende das dependências declaradas [não verificado].
- A atomicidade existente fiscaliza `select_for_update` (`bin/atomicidade_da_porta.py:58-76`). O custo do livro exige medição própria nos POSTs. O teto de `registrar_batida` é medido diretamente (`app/ponto/tests/test_selo_chokepoint_escrita.py:110-111,344-355`).
- Contrato geral de índices de banco não localizado [não verificado]. O índice parcial novo deverá ter teste de unicidade concorrente. [nao verificado]

Estimativa parcial de produto de 69–87 linhas, incluindo modelo, migration, mapa de escritores e sombra. Testes de banco, concorrência e vigia somariam 80–120 linhas [não verificado]. [nao verificado]

## 01/01 11:47 · sessao 6695bfafd68c · - · - · origem=Ronald (tmux)

Encaixe nas três portas:

- API core imediatamente após `app/api/views_core.py:396`, antes da recusa em 406. API UI após `app/api/views.py:417`, antes da recusa em 427. Capturar `request.data.get('tipo')`, `timestamp_dispositivo`, `device_id`. Canal definido em `app/ponto/registro_batida.py:83–91`.
- Navegador após `app/ponto/views.py:270`, antes da triagem em 282. Somente POST identificado com E/S. Usa `request.POST`, canal PWA conforme `app/ponto/services/triagem_batida.py:719–728`.
- Caddy encaminha a rota do aplicativo para core, `Caddyfile:8–10`, `app/config/urls_core.py:6`, `app/api/urls_core.py:14`. A UI mantém a segunda rota em `app/config/urls.py:39`, `app/api/urls.py:67`. Acesso efetivo em produção [nao verificado].
- Barreiras anteriores incluem JWT inválido/expirado/trocado e conta de campo, login obrigatório, CSRF, gate Android/admin do navegador, senha provisória e onboarding. `app/api/credencial.py:106–115,189–260`, `app/config/settings/base.py:33–64`, `app/core/middleware.py:11–26,268–330`, `app/ponto/views.py:263–266`. Nenhum throttle nas configurações/decoradores citados. ServiceClass deixa a batida passar, `app/core/service_class.py:16–25,69–72`.
- Preservar a precedência da recusa de situação sobre erro de parsing. Se a leitura antecipada de `request.data` lançar erro, guardar a exceção e relançá-la somente no ponto original 424/445, caso alcançado [nao verificado]. As recusas antecedem a leitura em `app/api/views_core.py:406–424`, `app/api/views.py:427–445`.
- Sem `ATOMIC_REQUESTS` e sem atomic externo nas views. INSERT em autocommit precede as rejeições. `app/config/settings/saas.py:83–95`, `app/ponto/tests/test_anexo_nao_sobrevive_a_linha_que_nao_nasceu.py:147`; atomic web localizado em `app/ponto/views.py:308`. `bulk_create(ignore_conflicts=True)` e engolir exceção fora de eventual atomic [nao verificado].
- Escritor novo `app/ponto/livro_marcacao.py` pode depender de model, canal, `core.observ` e timezone, sem imports reversos das views [nao verificado]. Usar `registrar_engolido('ponto.livro_marcacao','gravar',exc,colaborador_id=...)` ou `engolir(...)`, `app/core/observ.py:73–91`.
- PWA mantém ISO cru idêntico entre reenvios, `app/static/pwa.js:108–121,135–169`, SW não intercepta POST, `app/static/sw.js:35–37`. APK usa epoch-ms no caso documentado, mas código nativo e formato no reenvio [nao verificado], `app/api/hora_do_aparelho.py:3–4,27–32`. Parser comum aceita ISO/epoch em 72–122. Chave parcial textual atende o reenvio demonstrado. Para igualdade semântica entre formatos, guardar também instante lido e aplicar unicidade por ele quando interpretável, fallback cru quando ilegível [nao verificado].
- Web confirma com `confirmar=sim`, `app/templates/ponto/triagem/turno_confirmar.html:10–11`, consulta em `app/ponto/views.py:295,337`, sessão pendente em 340–343, consumo em `app/ponto/services/triagem_batida.py:515–527`. Proposta de UUID primário gerado antes da primeira captura, reutilizado com hora de chegada e dados originais na confirmação vinculada à sessão. Assim uma falha inicial pode ser recuperada e confirmações simultâneas colidem na PK. Confirmação solta deve contar chegada nova [nao verificado].
- Formulário online não envia hora, `app/templates/ponto/triagem/apto.html:86–92`, `bater_ponto.html:237–243`, `bater_ponto_v2.html:104–109`. Perda da resposta leva à fila que cria ISO novo, `bater_ponto.html:530–546`, `bater_ponto_v2.html:389–410`, `app/static/pwa.js:115,163`. É a exceção da parte 3.

Casos API preservam 403 férias/desligado/situação inválida, respectivamente, e 400 tipo inválido. `app/api/views_core.py:406–431`, `app/api/views.py:427–452`. Mesmo tipo em ±5min retorna `ja_registrada`, oposto colado efetivamente julgado retorna `ignorada_intervalo`, `app/api/views_core.py:533–550,678–692`, `app/api/views.py:554–571,694–708`. A batida concorrente continua sujeita à corrida preexistente entre busca e escrita, `app/ponto/registro_batida.py:189–204,229–232`. A unicidade concorrente exigida é a do livro [nao verificado].

## 01/01 11:47 · sessao ec070b956d1e · - · - · origem=Ronald (tmux)

- O contador entra após a medição única de `agora/hoje`, com chamada depois de `cnb`, em `app/chamados/management/commands/vigiar_fio_morto.py:183-207`. Publicar `batida_sem_toque` em `esperado` e `censo`, `toque_sem_batida` em `censo` e os motivos agregados no carimbo. Manter os grupos de alarme existentes (`:87-88,107-113,277-319`).
- O ESTADO enumera automaticamente divergências do carimbo e mostra somente valores diferentes do esperado, na próxima geração após a medição matinal. `bin/fio_estado.py:121-126,191-194`, `bin/gerar_estado.py:237-243`, `app/config/crons.py:1888-1890`.
- Marco pela data `applied` da migration, inclusive livro vazio, conforme `app/chamados/models.py:5114-5120`. Primeira linha mascara falhas anteriores. A diferença entre migration e ativação efetiva é [nao verificado].
- Recortar ontem civil por criação e chegada. Comparar mesma pessoa e hora interpretada do aparelho, independentemente de tipo/hora efetivos. Buscar também livros anteriores, pois retransmissão deduplicada pode chegar dias depois. Alternativa por proximidade de chegada anterior à criação. `app/api/hora_do_aparelho.py:98-122`, `app/api/views_core.py:674`, `app/api/views.py:690`, `app/ponto/models.py:80-84`.
- Hora normalizada adicional permite `Exists` e índices, conservando texto original. Proposta [nao verificado]. Confirmação web tardia pode escapar da proximidade, pois usa `agora` e não grava `timestamp_dispositivo`. `app/ponto/views.py:337-351`, `app/ponto/services/triagem_batida.py:721-733`.
- Motivos informativos por lote: possível duplicata de mesmo tipo, colisão com oposta e situação cadastral atual. A exceção do marco próprio impede inferir colisão definitiva. `app/api/views_core.py:533-550`, `app/ponto/services/triagem_batida.py:689-695`, `app/ponto/registro_batida.py:67-77,124-157`, `app/colaboradores/models.py:325`. Histórico exato da recusa [nao verificado].
- Web sempre grava canal PWA na ausência de `device_id`. Admin somente leitura, importador desativado. Command com canal fora das portas é exclusivo da sombra e reverte amostra. `app/ponto/registro_batida.py:83-91`, `app/ponto/admin.py:11-15`, `app/ponto/views.py:62-75`, `app/ponto/management/commands/medir_p95_juiz_unico.py:26-32,88-98`. Sincronização externa Nexti [nao verificado].
- Após sete dias completos, recalcular total acumulado e publicar no carimbo. A sessão registra AVISO no topo do RELATO, conforme exemplos `app/docs/RELATO.md:4-10` e `app/docs/CORTES.md:4326`. Entrega automatizada [nao verificado].
- Atualizar igualdade integral de censo e esperado em `app/chamados/tests/test_o261_vigia_fio.py:951-995`; grupos de alarme ficam conforme `:845-872`. Dublar novo contador em `app/core/tests/test_fio_mudo_placar.py:118-150` e `app/chamados/tests/test_e4a2_c5_memoria.py:125-136`, que executa `handle` isolado. Provar informativo sem esperado, anonimato, marco vazio e retrospectiva.
- Estimativa de 40–50 linhas do contador, 8–12 de integração, 10–15 de ajuste dos selos, além dos testes específicos [nao verificado]. [nao verificado]

## 01/01 11:46 · sessao de139aabcb23 · AEJ-GERADOR · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 4 | proximo: dossiê curto de construção | onde: .claude/skills/fila-e-dossie/SKILL.md:34

**a) Conferência item por item**

1. Verde. Capturar antes das recusas preserva a L-030 e suas exceções vigentes. `app/docs/LEIS.md:78`
2. Verde. Deduplicação e confirmação única respeitam o corte literal e o fluxo do navegador. `app/ponto/views.py:337`
3. Verde. Escritor único, proteção no banco e apuração preservada atendem às L-007 e L-025. `app/docs/LEIS.md:65,76`
4. Verde. Isolar a falha do livro é coerente com a proteção da batida. `app/core/observ.py:129`
5. Verde. O vigia pode publicar ambas as contagens sem novo juiz ou cron. `.claude/skills/crons-e-tabuleiro/SKILL.md:16`
6. Verde. Contrato das partes seguintes somente em leitura, conforme o aval fornecido (`x_1_aval.txt:10`, anexo). [nao verificado]
7. Verde. Registro da tela e retirada futura do importador, cuja página já está desativada. `app/ponto/views.py:61`

**b) Teto e vez.** Leitura correta. 200 linhas de produto, 320 de teste, incluindo migration, duas voltas e exatamente os cinco bloqueadores enumerados. Guardar com AVISO se não fechar. A precedência das telas e o adiamento das outras peças estão expressos no aval (`x_1_aval.txt:12-15`, anexo). [nao verificado]

**c) Proteção no banco.** Há molde parcial em `app/colaboradores/migrations/0061_contas_e_setores.py:61-87`. O gatilho `concessao_fixa` recusa todo DELETE e alterações dos campos protegidos. A instalação usa `RunSQL` na linha 286. Tabela integralmente imutável [nao verificado].

**d) Erro engolido e custo**

- `registrar_engolido` registra ERROR e incrementa o contador em `app/core/observ.py:73-83`. As duas APIs já o utilizam em `app/api/views_core.py:771` e `app/api/views.py:787`.
- Sim, SAVEPOINT e RELEASE contam como duas consultas pelo critério vigente. Uma inserção isolada consumiria a terceira. Há exceção nominal para outra obra, inaplicável automaticamente aqui. `app/ponto/tests/test_selo_chokepoint_escrita.py:110,124`

**e) Vigia.** Cabe. A primeira contagem entra em `censo` e `esperado`, fora das listas de alarme. A informativa entra somente no carimbo. O ESTADO já percorre genericamente as diferenças. `app/chamados/management/commands/vigiar_fio_morto.py:288-308`, `bin/fio_estado.py:125-126,191-195`

**Observações que não seguram**

1. O dossiê curto deve incluir contrato de entrada, matriz RED, padrão nomeado e cruzamento de arquivos em voo. `.claude/skills/fila-e-dossie/SKILL.md:34`
2. O espelho precisará considerar o livro cru na fatia futura, conforme a L-025. `app/docs/LEIS.md:76`
3. Incluir no acompanhamento após o pouso o primeiro dia inteiro com contagem zero, além do AVISO de sete dias (`x_1_aval.txt:17`, anexo). [nao verificado]
4. Anexos físicos, hash Git, situação atual das vagas e disponibilidade do c74 [nao verificado].

Todos os sete itens seguem.

## 01/01 11:41 · sessao 582ac6fb52c3 · O280 · construtor · origem=Code

RESUMO: achado | proximo: Code executar REDs, mutantes e suíte | onde: app/ponto/calculador/ajustes_semanais.py:87

### Entrega

- **N-1.** Corte único em `CORTE_MINUTOS`, aplicado ao excedente bruto e aos trechos. `app/ponto/calculador/ajustes_semanais.py:14,88,94`
- **N-2.** PR000573 com trabalho noturno publica `ja_pago_conhecido=None`. `app/ponto/calculador/ajustes_semanais.py:60,85`
- **N-3.** Restaurada a carga integral das marcas e da última batida. `agora` determina o encerramento. `app/ponto/calculador/dia_e_pares.py:79,86,107`
- **N-4.** Preservadas a consulta de escala certa e sua memória. A convenção continua carregada por empresa. `app/ponto/calculador/dia_e_pares.py:95,102–105`, `app/ponto/management/commands/diff_calculador.py:86`

### Teto medido

| Arquivo | Linhas inseridas |
|---|---:|
| ajustes_semanais.py | 7 |
| dia_e_pares.py | 2 |
| **Produto** | **9/12** |
| test_v3_ajustes_semanais.py | **18/18** |

### REDs escritos

| Caso | Motivo esperado na BASE |
|---|---|
| Origem | Excedente positivo por poeira numérica. `test_v3_ajustes_semanais.py:41–46` |
| Um segundo adicional | Controle de fronteira contra corte excessivo. Deve passar também na BASE. `test_v3_ajustes_semanais.py:42–46` |
| PR000573 com cotas noturnas | Subtotal conhecido publicado em unidade indeterminada. `test_v3_ajustes_semanais.py:111` | [nao verificado]
| Saída posterior a `agora` | Par aberto e última marca truncada. Teste pela carga real. `test_v3_ajustes_semanais.py:129–135` | [nao verificado]

### Cinco defeitos para plantar

| Arquivo e linha | Trecho literal → troca | Teste que deve cair | [nao verificado]
|---|---|---|
| `ajustes_semanais.py:88–89` | Apagar `if bruto < CORTE_MINUTOS:` e seu `bruto = 0` | `test_resto_de_conta_e_segundo_real`, zero |
| `ajustes_semanais.py:14` | `CORTE_MINUTOS = 1e-7` → `CORTE_MINUTOS = 1` | Mesmo teste, um segundo | [nao verificado]
| `ajustes_semanais.py:85` | `ja_pago_conhecido=None if noite_sem_cadastro else pago` → `ja_pago_conhecido=pago` | `test_B15_a_B18_duvida_pausa_noturno_ciclo` |
| `dia_e_pares.py:79` | Acrescentar `.filter(timestamp__lte=agora)` à consulta das marcas | `test_carga_preserva_marcas_e_ultima_apos_agora` |
| `dia_e_pares.py:86` | Trocar `ultimas = ultimas_batidas_apuraveis(ids)` pela agregação da BASE com `timestamp__lte=agora` e `Max('timestamp')`, restaurando o import de `Max` | Mesmo teste, última marca | [nao verificado]

Diferença conferida com `git diff --numstat HEAD` e `git diff --check HEAD`. Sintaxe dos três arquivos analisada via AST. REDs, mutantes e suíte **[nao verificado]**, conforme o rito da sessão. [nao verificado]

LEI-AKITA: origem=app/ponto/calculador/ajustes_semanais.py:87, testemunha=cotas e carga do cadastro, RED=test_v3_ajustes_semanais.py:41, quem-mais-le=diff_calculador.py:112, juizes novos=0, padrao=Single Source of Truth.

PERGUNTAS DE LEI: 0

## 01/01 11:39 · sessao f1efa0ab15ad · ESMERIL-DA-FABRICA · verificador · origem=Code

RESUMO: bloqueia 2 | fila 10 | proximo: aplicar o limite do aval e guardar com AVISO | onde: bin/prova_pistas.sh:8

**Bloqueios**

1. Pasta com espaço: `2>$log.pede` gera redirecionamento ambíguo e impede o pedido. Há outros caminhos sem aspas, inclusive na coleta. Uma cura válida pode sair vermelha. `bin/prova_pistas.sh:8-11`, `bin/prova_p2.sh:1-2`.
2. Duas chamadas simultâneas passam pela recusa de `r.rc` ausente. Disputam os mesmos `.v`, logs e recibos, podendo misturar vereditos ou sobrescrever um `rc=9`. `bin/prova.sh:14-17,25-34`.

**Pronto e proibido**

- Histórico: o anexo informa 21 pastas equivalentes e três recusadas corretamente. `x_8_pastas_antigas.txt:1-4`.
- Recusas de pasta, título, arquivos ausentes, lista vazia, sem cura e recibo existente estão implementadas antes dos traps. `bin/prova.sh:3-18`.
- Em pasta comum, nenhuma pista aceitando produz `p2rc=71` e recibo vermelho. `bin/prova.sh:27-34`, `bin/prova_pistas.sh:10`.
- Os formatos servem aos leitores existentes. `bin/rc_sem_colher.py:219-221`, `bin/acorda.py:82`.
- A peça apresentada não altera os arquivos proibidos, `app/` ou bibliotecas antigas de logs. `x_1_peca.patch:1`.
- Sem orquestrador, cron, unidade, hook, banco, opção nova ou `eval` no código entregue. `bin/prova.sh:3-34`.
- Teto: 53/60 linhas brutas de ferramenta, mesmo sem descontar reaproveitamento, e 84/90 de teste. `x_2_construtor.md:22`, `bin/tests/test_prova.sh:84`.
- Tempo informado de 5,672 segundos, com SSH falso e Git temporário. `x_2_construtor.md:19`, `bin/tests/test_prova.sh:11-48`.

**Bibliotecas, nomes e caminhos**

- Casa pelo Git: correto para worktree convencional. A trava aponta para o repositório principal. `bin/prova.sh:19-21`, `bin/prova_pistas.sh:6`.
- `>>` conserva conteúdo e usa o mesmo arquivo de trava. `bin/prova_pistas.sh:6`, `bin/tests/test_prova.sh:58-59`.
- `sleep` pelo PATH é a adaptação autorizada. `bin/prova_pistas.sh:8-9`.
- `cabe` conserva exatamente o teto do lançador r_f8k, oito pedidos e folga de três núcleos. `x_6_lancador_antigo.sh:5`, `bin/prova_pistas.sh:3`.
- Sem colisão encontrada entre variáveis da receita e de recursos. `bin/prova.sh:15-24`, `bin/recursos.sh:39-99,229-236`.
- Pasta relativa comum e título contendo aspas ou cifrão literal são preservados pelas aspas. `bin/prova.sh:7-8,26`, `bin/prova_pistas.sh:15`.

**Teste e skill** [nao verificado]

- Verde cobra árvores, rótulos, paralelo, fotos e placar. Segunda pista cobra ordem, coleta e trava. `bin/tests/test_prova.sh:50-59`.
- Passa, errado, recusa, cheia e peso cobram os respectivos vereditos. `bin/tests/test_prova.sh:60-69`.
- TERM cobra saída 9 e recibo. As recusas cobram ausência de chamadas e preservação do recibo existente. `bin/tests/test_prova.sh:70-83`.
- Todos os 16 casos chamam a receita. Os 12 defeitos plantados ficaram vermelhos no dado fornecido. `bin/tests/test_prova.sh:50-84`, `x_5_placar.txt:1-13`.
- Skill no lugar correto, fora do comando canônico. SHA256 da linha conferido e igual à referência ordenada. `.claude/skills/suite-e-pistas/SKILL.md:29`, `bin/tests/claude_md_linhas.ref:221`.

**Fila**

1. Histórico não explicita comparação do paralelo nem comprova seleção das pastas mais novas. `x_8_pastas_antigas.txt:1-4`.
2. Três primeiras provas reais após o pouso. [nao verificado] [nao verificado]
3. Cópia sem metadados Git para conferir independentemente todo o diff contra a base. [nao verificado]
4. Igualdade literal de `p2espera` com a biblioteca histórica não fornecida. [nao verificado]
5. TERM deixa filhos vivos, inclusive aguardando pista ou mantendo a vez durante o pedido. Comportamento herdado. `bin/prova.sh:18,30`, `bin/prova_pistas.sh:6-9`.
6. INT e HUP não são exercitados pelo teste. `bin/prova.sh:18`, `bin/tests/test_prova.sh:70-73`.
7. Cheia e peso podem passar sem demonstrar que houve consulta de estado ou ping. `bin/tests/test_prova.sh:65-69`.
8. Lista sem quebra final perde a última linha, defeito herdado. `bin/prova.sh:30-33`.
9. Nome com ponto permanece usado como expressão regular. `bin/prova.sh:32`.
10. Literal original do item 9 do dossiê não fornecido para comparação. [nao verificado]

## 01/01 11:30 · sessao da8598af11d8 · O280 · verificador · origem=Code

RESUMO: bloqueia 4 | fila 4 | proximo: corrigir e plantar os quatro defeitos | onde: app/ponto/calculador/ajustes_semanais.py:85

**Bloqueios**

1. **Poeira numérica.** Cinco dias de 504 minutos, com variações nas saídas de +216, −297, +202, +25 e −146 segundos, somam exatamente 2.520 pela regra. A conta flutuante produz 2.520,0000000000005. O excedente publicado fica positivo. O corte de `1e-7` protege os trechos, mas deixa o excedente errado. `app/ponto/calculador/ajustes_semanais.py:77–101`
2. **S-9. Número em unidade indeterminada.** Uma cota noturna de 60 minutos físicos da PR000573 pode entrar como 68,571 em `ja_pago_conhecido`, mesmo quando a semana declara indisponível o fator correto. `app/ponto/calculador/ajustes_semanais.py:22–29,59–83`
3. **S-12. Consultas adicionais por pessoa.** Na competência 02/2027, uma folga trabalhada entre 18 e 20/01 passa a chamar `escala_certa_no_dia`. Há consultas por colaborador e competência anterior, além da consulta adicional da convenção. O teto de uma por empresa pode ser ultrapassado. `app/ponto/calculador/dia_e_pares.py:111–114`, `app/escala/services/escala_certa.py:31–42`
4. **Regressão das fatias anteriores.** Uma saída registrada para depois de `agora`, dentro da competência, antes alimentava o pareamento. Agora desaparece. A resposta diária do comando pode passar de par completo a aberto. `app/ponto/calculador/dia_e_pares.py:80–95`, `app/ponto/management/commands/diff_calculador.py:92–104`

**B01 a B18, refeitos pela regra**

- B01: 5 × 480 + 240 = 2.640. Extra semanal zero.
- B02: 2.645 − 2.640 − 5 tolerados = zero.
- B03: 2.646 − 2.640 − 6 pagos = zero.
- B04: 2.650 − 2.640 − 10 tolerados = zero.
- B05: 2.651 − 2.640 − 11 pagos = zero. Os cinco conferem com `app/ponto/tests/test_v3_ajustes_semanais.py:37–44`
- B06: 5 × 528 + 60 = 2.700. Excedente 180, pago 60, semanal 120. `app/ponto/tests/test_v3_ajustes_semanais.py:46–49`
- B07: 2.640 + 120 = 2.760. Excedente 240, folga paga 120, semanal 120, sexta das 15:48 às 17:48. `app/ponto/tests/test_v3_ajustes_semanais.py:50–53`
- B08: 540 + 570 + 480 + 480 + 300 = 2.370. Pagos 450. Excedente e semanal zero. `app/ponto/tests/test_v3_ajustes_semanais.py:54–57`
- B09: 2.700 − 2.520 = 180. Domingo 24/01 pertence a fevereiro no corte 21 e a janeiro no corte 25. `app/ponto/janelas.py:22–33`, `app/ponto/tests/test_v3_ajustes_semanais.py:60–65`
- B10: (2 × 2.640 + 5 × 2.520)/7 = 2.554,2857. Limite 2.554, extra 146. `app/ponto/tests/test_v3_ajustes_semanais.py:66–67`
- B11: 2 × 540 + 3 × 510 = 2.610. Extra 90. `app/ponto/tests/test_v3_ajustes_semanais.py:68–70`
- B12: 3 × 528 = 1.584. Limite inteiro 2.520, extra zero. `app/ponto/tests/test_v3_ajustes_semanais.py:71–73`
- B15: quarta aberta, semana indeterminada, 60 conhecidos na segunda. `app/ponto/tests/test_v3_ajustes_semanais.py:84–87`
- B16: 5 × 504 + 60 = 2.580. Indenizados 60, semanal zero. `app/ponto/tests/test_v3_ajustes_semanais.py:76–79`
- B17: 2 × (60 + 360 × 8/7) + 1.800 = 2.742,857. Extra 222,857 diurna no sábado. Duas cotas noturnas de 60 físicos consomem 137,143 legais, restando 85,714. `app/ponto/tests/test_v3_ajustes_semanais.py:88–101`
- B18: 4 × 660 = 2.640. Ciclo excluído, resposta indeterminada com causa. `app/ponto/tests/test_v3_ajustes_semanais.py:102–103`

**Seis casos adicionais, por inspeção**

- Extra recusada na sexta: 2.700 trabalhados, nenhum pago, excedente 180, autorizado zero pela decisão da sexta. Confere. `app/ponto/calculador/ajustes_semanais.py:85–96`
- Folga de 120 sem decisão sobre semana normal de 2.640: excedente 240, pendentes 120, autorizados 120. Confere. `app/ponto/calculador/he_diaria.py:93–94`, `app/ponto/calculador/ajustes_semanais.py:89–98`
- Jornada 21:30–05:00 com 60 indenizados: 30 diurnos + 30 noturnos = 64,286 legais deduzidos. Confere. `app/ponto/calculador/he_diaria.py:25–33`, `app/ponto/calculador/ajustes_semanais.py:16–29`
- Dois dias entregues fora de ordem, restando 90: prevalece o trecho de fim mais recente. Se terminar às 01:00 inteiramente na noite, o corte começa às 23:41:15. Confere. `app/ponto/calculador/ajustes_semanais.py:89–94`
- Uma falta encerrada em semana de 5 × 528: trabalho 2.112, extra zero. Confere. `app/ponto/calculador/ajustes_semanais.py:63–68,85`
- Trabalho 2.580, dos quais 180 pagos pela folga: excedente 60, semanal zero. Confere. `app/ponto/calculador/ajustes_semanais.py:85–90`

**Demais conferências**

- A média recebe cargas inteiras e arredonda uma vez. A poeira está na soma do realizado. `app/core/models.py:195`, `app/ponto/calculador/ajustes_semanais.py:45–46,77`
- Cotas, pausa e tolerância usam o mesmo fator diário. A união dos trechos físicos evita reconverter o valor legal da cota e descontar sobreposições duas vezes. `app/ponto/calculador/ajustes_semanais.py:20–29`
- Os trechos representam autorizados, pendentes e recusados. O corte é pelo fim absoluto, separado na fronteira noturna. A soma respeita o saldo, dentro da precisão do corte. `app/ponto/calculador/ajustes_semanais.py:89–96`
- Existe uma decisão por colaborador e dia, garantida por restrição. Todos os blocos recebem a mesma decisão. Sem decisão, há pendência. Sem célula, a classificação carregada continua disponível. `app/ponto/models.py:1411–1415`, `app/ponto/calculador/pausa_janela.py:58–62,129–130`
- Sem `agora`, o caminho anterior é preservado. Com `agora`, usa o juiz da casa acrescido de guarda civil e exceções. Folga passada sem marca e dia passado sem vínculo encerram. Hoje e futuro ficam abertos, inclusive quando o turno de hoje já terminou. `app/ponto/calculador/dia_e_pares.py:80–95,115–126`, `app/ponto/turnos.py:2208–2225`
- Dias anteriores à competência aparecem nas saídas diárias. A resposta semanal pertence à competência do domingo. `app/ponto/management/commands/diff_calculador.py:83–104`, `app/ponto/calculador/ajustes_semanais.py:38–42`
- O sindicato é resolvido pela praça do vínculo do dia e pela vigência. `app/ponto/management/commands/diff_calculador.py:107–111`, `app/core/regua_cct.py:276–294`
- A função pura tem teste de zero consultas em uma chamada e trinta repetições. `app/ponto/tests/test_v3_ajustes_semanais.py:110–112`
- O placar fornecido registra seis curas verdes e 18 defeitos mortos, todos com teste identificado. `x_5_placar.txt:1–24` (anexo) [nao verificado]
- S-13 presente, inclusive apelidos transitivos e censo temporal. `app/ponto/tests/test_s5b_porta_unica.py:68,97`, `app/core/tests/test_medida_turno_do_par.py:419`
- Teto pelo patch fornecido: **174/175 de produto e 124/124 de testes**, incluindo o dublê. Nenhum arquivo expressamente proibido aparece no patch. `x_1_peca.patch` (anexo) [nao verificado]

**Fila**

1. Contagem contra o pai [nao verificado]. A cópia disponível não possui metadados Git.
2. Consultas medidas na cadeia completa com uma e 30 pessoas [nao verificado].
3. RED na BASE e motivo interno dos dois mutantes mortos por erro [nao verificado].
4. Medida de produção das 174 pessoas e igualdade da folha paga [nao verificado].

## 01/01 11:21 · sessao cea7467a470a · ESMERIL-DA-FABRICA · construtor · origem=Code

RESUMO: verde | proximo: verificação do Code e opus final com APROVA-DIFF | onde: bin/tests/test_prova.sh:84

Construção entregue na cópia, sem commit. [nao verificado]

**R-1 a R-8**

- **R-1:** execução em segundo plano, fotos descartáveis, paralelismo 3/1 e formatos de veredito preservados. `bin/prova.sh:25-34`
- **R-2:** recusas anteriores aos traps, incluindo `r.rc` vazio. `bin/prova.sh:3-14`
- **R-3:** TERM, INT e HUP saem por 9. EXIT grava o recibo de morte quando necessário. `bin/prova.sh:17-18`
- **R-4:** bibliotecas recortadas com `cabe` de r_f8k e somente `p2espera` de x_6. As três adaptações são caminho da casa dinâmico, abertura da vez com `>>` e `sleep` pelo PATH. `bin/prova_pistas.sh:3-15`, `bin/prova_p2.sh:1-2`
- **R-5:** casa resolvida pelo Git common dir, ordem `pista pista3` e trava compartilhada. `bin/prova.sh:16-24`, `bin/prova_pistas.sh:6`
- **R-6:** receita limitada à execução e ao veredito. Permanecem os defeitos herdados da lista sem quebra final e do ponto no nome usado como regex. `bin/prova.sh:30-34`
- **R-7:** linha literal do dossiê incorporada à skill e hash acrescentado à referência. `.claude/skills/suite-e-pistas/SKILL.md:29`, `bin/tests/claude_md_linhas.ref:221`
- **R-8:** selo com repositório próprio, worktree, pista falsa, árvores esperadas independentes e 16 casos. `bin/tests/test_prova.sh:6-84`

**RED e medições locais**

- RED anterior à construção observado — `FALHA -- receita ausente`. `bin/tests/test_prova.sh:16`
- Versão final — **16 casos passaram em 5,672 s**. `bin/tests/test_prova.sh:84`
- Selo das regras preservadas passou, com 945 linhas congeladas. `bin/tests/test_claude_md_regras_preservadas.sh:225`

**Teto**

| Arquivo | Linhas novas | Isentas |
|---|---:|---:|
| `bin/prova.sh` | 34 | 0 |
| `bin/prova_pistas.sh` | 15 | 9 |
| `bin/prova_p2.sh` | 2 | 2 |
| Skill e referência | 2 | 0 |
| **Ferramenta** | **53** | **11** |
| `bin/tests/test_prova.sh` | **84** | 0 |

Ferramenta **42/60**. Teste **84/90**. [nao verificado]

Linhas idênticas trazidas de x_5 — 7, 8, 10 e 13–18, correspondentes a `bin/prova_pistas.sh:4-15`. De x_6 — 3–4, correspondentes a `bin/prova_p2.sh:1-2`. Arquivos novos contados com `git diff --no-index`, pois continuam sem staging.

**Oito defeitos para plantar**

Nas cópias temporárias, os oito produziram saída 1 pelo caso indicado. A certificação cabe ao verificador.

1. **Omitir patch** — trocar `[ "$3" = - ] || GIT_INDEX_FILE=$I git apply --cached "$3" || { rm -f $I; return 1; }` por `:`. `bin/prova_pistas.sh:14`. Cai a comparação de árvores. `bin/tests/test_prova.sh:51`
2. **Paralelo errado** — trocar `&& echo 3 || echo 1` por `&& echo 1 || echo 1`. `bin/prova.sh:27`. Cai a comparação de pedidos. `bin/tests/test_prova.sh:51`
3. **Perder label** — trocar `--only "$@"` por `--only "$1"`. `bin/prova_pistas.sh:8`. Cai o pedido de d1. `bin/tests/test_prova.sh:51`
4. **Retirar folga de três núcleos** — trocar `-le $((n - 3))` por `-le "$n"`. `bin/prova_pistas.sh:3`. Cai o caso peso. `bin/tests/test_prova.sh:66`
5. **Aceitar falha de teste errado** — apagar `&& ! grep -q 'certo=NAO' "$PROVA_PASTA/$n.v"`. `bin/prova.sh:32`. Cai o caso errado. `bin/tests/test_prova.sh:62`
6. **Perder 71** — trocar `P2RC=71;` por `P2RC=0;`. `bin/prova.sh:27`. Cai a recusa das pistas. `bin/tests/test_prova.sh:66`
7. **Reabrir prova concluída** — trocar `[ ! -e "$PROVA_PASTA/r.rc" ] && [ ! -L "$PROVA_PASTA/r.rc" ] || recusa 'r.rc ja existe'` por `:`. `bin/prova.sh:14`. Cai a recusa do recibo existente. `bin/tests/test_prova.sh:74-79`
8. **Retirar recibo de morte** — trocar `trap '[ -s "$PROVA_PASTA/r.rc" ] || echo "rc=9 lancador saiu sem veredito $(date +%H:%M:%S)" > "$PROVA_PASTA/r.rc"' EXIT` por `:`. `bin/prova.sh:17`. Cai o caso TERM. `bin/tests/test_prova.sh:73`

**Ficou sem prova**

- Equivalência histórica das 20 pastas e primeiras três provas reais. Os respectivos recibos históricos não foram fornecidos. [nao verificado]
- INT e HUP em execução, suite integral do comboio e certificação independente. [nao verificado] [nao verificado]

LEI-AKITA: origem=bin/prova.sh, testemunha=r.rc e placar.txt, RED=bin/tests/test_prova.sh, quem-mais-le=bin/rc_sem_colher.py:219 e bin/acorda.py:81 e lançadores dos verificadores, juizes novos=0, padrao=n/a (instrumento).

**Perguntas de lei: 0.**

## 01/01 11:12 · sessao b99e6cacfea9 · O280 · construtor · origem=Code

RESUMO: verde | proximo: Code conferir RED, mutantes e suíte | onde: app/ponto/calculador/lavratura_dia.py:61

### N-1 a N-5

- **N-1.** Aplicada a limpeza a nove casas na origem de `saldo`, `disponivel`, `extra`, `residuo` e `tolerado`, preservando as frações não nulas. `lavratura_dia.py:61,88,91,93,99`. [nao verificado]
- **N-2.** Corrigi a proposta de x_3 porque o `residuo` ainda chegava com poeira às comparações de sinal. A quinta limpeza cobre esse caminho. `lavratura_dia.py:93,95,98`.
- **N-3.** Corte de um segundo preservado integralmente. `lavratura_dia.py:100-103`.
- **N-4.** Dois casos acrescentados à tabela, com conferência explícita do furo antes das demais respostas. `test_v3_lavratura_dia.py:82-86,111`.
- **N-5.** Todos os casos e gabaritos anteriores preservados no diff. Igualdade na suíte [nao verificado]. [nao verificado]

### Contas à mão

**Caso A — furo falso de origem**

- Trabalho = 43min25s + 98min52s + 337min43s = **480 minutos**.
- Variações absolutas = 25s + 8s + 17s = 50s, dentro da tolerância.
- BASE calcula trabalho `479.99999999999994` e saldo `5.684341886080802e-14`.
- BASE responde descoberto `0`, pontas `None`, furo `True`.
- Cura responde descoberto `0`, pontas `0`, furo `False`. Realizado inteiro 478, abono, falta, crédito, extra e tolerado zero.

`test_v3_lavratura_dia.py:82-83`; `lavratura_dia.py:60-61,84-85,102-107`; `app/ponto/turnos.py:602-603`.

**Caso B — furo verdadeiro**

- Trabalho = 49min + 99min + 331min59s = **479min59s**.
- Variações absolutas = 6min + 6min01s = 12min01s, acima da tolerância.
- Saldo e descoberto = 1s, representado por `0.01666666666665151` minuto.
- Realizado inteiro 479. Abono, falta, crédito, extra e tolerado zero. Pontas indeterminadas pela justificativa pendente.
- BASE e cura respondem furo `True`.

`test_v3_lavratura_dia.py:84-86`; `lavratura_dia.py:84-85,92-107`; `pontualidade.py:164-173`.

### Lista integral de x_3

Numeração após o diff. A indicação “inteiro, não precisa” inclui durações cujo zero é exato, mesmo quando seu valor positivo é fracionário.

| Lugar | Cobertura |
|---|---|
| lavratura_dia.py:21 — cobertura | inteiro, não precisa |
| lavratura_dia.py:22 — cobertura | inteiro, não precisa |
| lavratura_dia.py:57 — devido | inteiro, não precisa |
| lavratura_dia.py:60 — saldo | arredondado em 61 |
| lavratura_dia.py:73 — previsto | inteiro, não precisa |
| lavratura_dia.py:73 — trabalho | inteiro, não precisa |
| lavratura_dia.py:82 — previsto | inteiro, não precisa |
| lavratura_dia.py:84 — saldo | arredondado em 61 |
| lavratura_dia.py:87 — disponível | arredondado em 88 |
| lavratura_dia.py:87 — falta | inteiro, não precisa |
| lavratura_dia.py:87 — atraso | resultado arredondado em 88 |
| lavratura_dia.py:87 — antecipada | resultado arredondado em 88 |
| lavratura_dia.py:89 — crédito | inteiro, não precisa |
| lavratura_dia.py:90 — trabalho | inteiro, não precisa |
| lavratura_dia.py:92 — atraso | resultado arredondado em 93 |
| lavratura_dia.py:92 — antecipada | resultado arredondado em 93 |
| lavratura_dia.py:92 — extra | arredondado em 91 |
| lavratura_dia.py:95 — pontas toleradas | inteiro, não precisa |
| lavratura_dia.py:95 — resíduo | arredondado em 93 |
| lavratura_dia.py:98 — máximo | arredondado em 99 |
| lavratura_dia.py:98 — sinal do resíduo | arredondado em 93 |
| lavratura_dia.py:98 — mínimo | arredondado em 99 |
| lavratura_dia.py:104 — saldo | arredondado em 61 |
| lavratura_dia.py:104 — resto | arredondado em 102, pelo corte existente |
| lavratura_dia.py:105 — resto | arredondado em 102, pelo corte existente |
| lavratura_dia.py:107 — previsto | inteiro, não precisa |
| lavratura_dia.py:107 — descoberto | protegido pelo corte em 102 e pelo saldo em 61 |
| lavratura_dia.py:108 — tolerado | arredondado em 99 |
| lavratura_dia.py:110 — realizado | inteiro, não precisa |
| lavratura_dia.py:113 — falta | inteiro, não precisa |
| pontualidade.py:103 — delta positivo | inteiro, não precisa |
| pontualidade.py:105 — delta negativo | inteiro, não precisa |
| pontualidade.py:146 — teto | campo sem consumo na lavratura |
| pontualidade.py:152 — previsto | inteiro, não precisa |
| pontualidade.py:164 — parâmetros | inteiro, não precisa |
| pontualidade.py:173 — cobertura | inteiro, não precisa |
| pontualidade.py:177 — duração | inteiro, não precisa |
| pontualidade.py:179 — teto das pontas | resultados arredondados em lavratura_dia.py:88,93 |
| pontualidade.py:182 — antecipada | inteiro, não precisa neste ramo |
| cadastro.py:75 — previsto | inteiro, não precisa |
| cadastro.py:90 — cadastrado | inteiro, não precisa |

A guarda de crédito de x_3 foi preservada para proteger as frações legítimas do rateio. `lavratura_dia.py:88`; `pontualidade.py:182-185`.

### Quatro defeitos para plantar

**1. Poeira do saldo**

- Trecho `saldo = 0 if saldo is not None and round(saldo, 9) == 0 else saldo`
- Troca — remover a linha.
- Cai `poeira a`, furo `True` em vez de `False`. `lavratura_dia.py:61`; `test_v3_lavratura_dia.py:111`.

**2. Poeira da extra**

- Trecho `extra = 0 if extra is not None and round(extra, 9) == 0 else extra`
- Troca — remover a linha.
- Cai a conferência complementar de `poeira a`, que injeta a mesma sobra aritmética na cota HE50. Extra `5.684341886080802e-14` em vez de zero. `lavratura_dia.py:91`; `test_v3_lavratura_dia.py:115-119`.

**3. Uma casa decimal**

- Trecho `round(saldo, 9)`
- Troca — `round(saldo, 1)`.
- Cai `poeira b`. O segundo real desaparece do saldo e o furo fica falso. `lavratura_dia.py:61`; `test_v3_lavratura_dia.py:111`.

**4. Furo verdadeiro apagado**

- Trecho `furo = bool(previsto and not decidido and not encerramento and not isento_ponto(colab) and (descoberto != 0 or atraso is None or antecipada is None))`
- Troca — `furo = False`.
- Cai `poeira b`. `lavratura_dia.py:107`; `test_v3_lavratura_dia.py:111`.

Os quatro efeitos foram conferidos em memória na função isolada, com entradas aritméticas controladas. Certificação pelo Code [nao verificado].

### Teto e entrega

| Arquivo | Linhas acrescidas | Teto |
|---|---:|---:|
| `app/ponto/calculador/lavratura_dia.py` | 5 | 5 |
| `app/ponto/tests/test_v3_lavratura_dia.py` | 12 | 12 |

Diff entregue na cópia, sem commit. HEAD conferido na BASE solicitada. `git diff --check` limpo e nenhuma linha nova acima de 160 colunas. [nao verificado]

**Sem prova** — RED executado no Django, mutantes na bateria real, lint, suíte integral, igualdade financeira e APROVA-DIFF [nao verificado]. Os anexos foram lidos pelo conteúdo fornecido no brief. O registro do aval mais recente no CORTES da BASE [nao verificado]. [nao verificado]

## 01/01 11:10 · sessao bd74f3f840eb · HAIKU-OPERADOR-FAZ · construtor · origem=Code

RESUMO: achado | proximo: sessão executar RED-CERTO e medir as duas rodadas | onde: app/core/tests/test_ia_operador.py:276

Diff entregue na cópia, dentro do teto e sem commit. [nao verificado]

## H-1 a H-8

| Regra | Entrega | Onde |
|---|---|---|
| H-1 | Nome parecido pede confirmação. Posto, horário e complementos da frase são considerados. | `app/core/intake_operador.py:128` |
| H-2 | Conferência dos primeiros nomes do cadastro inteiro, com pergunta genérica e as exceções previstas. | `app/core/intake_operador.py:265` |
| H-3 | Prévia começa com “Continuando com NOME” quando a pessoa vem da ação em curso. | `app/core/views_ia.py:541` |
| H-4 | Prévia apresenta entrada e saída quando existe horário único no cadastro. | `app/colaboradores/services/troca_pelo_chat.py:64` |
| H-5 | Leitura do mês relativo, inclusive na virada do ano. Dia inexistente pede esclarecimento. | `app/core/intake_operador.py:67` |
| H-6 | Preservados o leitor de escalas e o escritor da confirmação. | `app/core/intake_operador.py:169`, `app/core/views_ia.py:167` |
| H-7 | Conferência manual dos 100 pedidos fornecidos, resultado abaixo. | `app/core/intake_operador.py:135` |
| H-8 | REDs escritos antes da cura, incluindo os três casos de origem. | `app/core/tests/test_ia_operador.py:276`, `:312`, `:344`, `:393` |

## Conferência dos 100 pedidos

Mudanças previstas pela leitura individual das frases e do elenco fornecido.

| Pedido | Regra | Resultado previsto |
|---|---|---|
| 53 | H-1 | “Neide orn” pede escolha, mostrando P15. |
| 87 | H-1 | “Neide orn” pede escolha, mostrando P15. |

Ambos contam como certos pelo critério do aval. A previsão estática é de zero novas perguntas sem a pessoa correta. `app/core/intake_operador.py:153`, `:262`

Há nomes mascarados no elenco e faltam as chamadas individuais do modelo. A nota efetiva de pelo menos 95/100 nas duas rodadas permanece **[nao verificado]**.

## Teto

Contagem obtida por `git diff --numstat HEAD`.

| Arquivo | Linhas |
|---|---:|
| `app/core/intake_operador.py` | 52 |
| `app/core/views_ia.py` | 2 |
| `app/colaboradores/services/troca_pelo_chat.py` | 5 |
| **Produto** | **59/60** |
| `app/core/tests/test_ia_operador.py` | **77/80** |

Sintaxe Python e `git diff --check` conferidos. Linhas acrescentadas dentro de 160 colunas.

## Oito defeitos para plantar

Todos aguardam execução pela sessão.

| Nº | Trecho literal e troca | Teste que deve cair | [nao verificado]
|---|---|---|
| 1 | Remover `and ativos[0].get('palavras_exatas', 1)` — `intake_operador.py:262` | `test_nomes_e_situacoes` |
| 2 | Trocar a atribuição de `do_nome` por `do_nome = ditas` — `intake_operador.py:161` | `test_nome_com_posto_e_horario` |
| 3 | Remover o bloco `if fim < len(ps) and any(...)` que amplia o trecho do nome — `intake_operador.py:153` | `test_nome_cortado_com_trecho_menor_e_visibilidade` |
| 4 | Trocar `Colaborador.objects.values_list('nome', flat=True)` por `visiveis.values_list('nome', flat=True)` — `intake_operador.py:275` | `test_completa_ou_substitui_acao_aberta`, Joana invisível |
| 5 | Remover a atribuição que acrescenta `Continuando com` — `views_ia.py:542` | `test_completa_ou_substitui_acao_aberta` |
| 6 | Trocar a atribuição de `para` por `para = rotulo(te)` — `troca_pelo_chat.py:66` | `test_escala_horarios_e_linha` |
| 7 | Remover a conversão iniciada por `for m in reversed(list(re.finditer(...)))` — `intake_operador.py:68` | `test_regras_de_data_e_escala` |
| 8 | Remover `+ (' ' + mes[1] if mes else '')` — `intake_operador.py:110` | `test_mes_relativo_na_frase_e_previa` |

Duas expectativas existentes foram endurecidas conforme o aval. `jaoo da silva` e `da maria amanha`, quando Maria não foi identificada pelo modelo, passam a exigir a pergunta. `app/core/tests/test_ia_operador.py:281`, `:356`

## Provas pendentes

- Vermelho na BASE, motivo do RED, verde da cura e os oito mutantes **[nao verificado]**. [nao verificado]
- Suíte, duas notas e leitura final do opus **[nao verificado]**. [nao verificado]

LEI-AKITA: origem=app/core/intake_operador.py:234, testemunha=cadastro e frase escrita, RED=app/core/tests/test_ia_operador.py:276, quem-mais-le=app/core/views_ia.py:483, juizes novos=0, padrao=Single Source of Truth.

PERGUNTAS DE LEI: 0

## 01/01 11:05 · sessao 6ef9db52627a · O280 · leitura · origem=Code

RESUMO: lugares 41 | com poeira 16 | troca 5 linhas | proximo: construtor | onde: app/ponto/calculador/lavratura_dia.py:60

**1. Lista.** Contagem por expressão, agrupando as da mesma linha. Incluí conservadoramente toda a pontualidade e o cadastro. O recorte histórico exato da fatia está [nao verificado], pois a cópia veio sem histórico Git.

Arquivo:linha | comparação | origem | recebe poeira de zero? | efeito e cura
---|---|---|---|---
lavratura_dia.py:21 | `_cobertura(...)` | soma de interseções positivas | não | destino correto
lavratura_dia.py:22 | `_cobertura(...)` | idem | não | destino correto
lavratura_dia.py:57 | `intra.devido == 0` | cadastro e piso legal | não | nada
lavratura_dia.py:60 | `max(0, previsto-trabalho)` | subtração | sim | saldo falso, limpar na origem
lavratura_dia.py:72 | `previsto != 0` | cadastro | não | nada
lavratura_dia.py:72 | `trabalho != 0` | soma de trechos positivos | não | nada
lavratura_dia.py:81 | `previsto == 0` | cadastro | não | nada
lavratura_dia.py:83 | `saldo != 0` | saldo | sim | pontas indeterminadas, furo falso, cura em 60
lavratura_dia.py:86 | `max(0, saldo-...)` | subtração | sim | abono residual, limpar disponível
lavratura_dia.py:86 | `falta or 0` | previsto | não | nada
lavratura_dia.py:86 | `atraso or 0` | pontualidade | sim | sobra na conta
lavratura_dia.py:86 | `antecipada or 0` | pontualidade | sim | sobra na conta
lavratura_dia.py:87 | `credito == 0` | inteiros positivos e cobertura positiva | não | nada
lavratura_dia.py:88 | `trabalho == 0` | soma positiva | não | nada
lavratura_dia.py:89 | `atraso or 0` | pontualidade | sim | poeira no resíduo
lavratura_dia.py:89 | `antecipada or 0` | pontualidade | sim | poeira no resíduo
lavratura_dia.py:89 | `extra or 0` | soma de cotas | sim | limpar extra na origem
lavratura_dia.py:91 | `atraso == antecipada == 0` | pontas | não neste ramo | `p.tolerada` garante zeros, pontualidade.py:167–173
lavratura_dia.py:91 | `residuo >= 0` | identidade | sim | troca de ramo, neutralizada pelo corte do resto
lavratura_dia.py:94 | `max(0, min(...))` | variação e resíduo | sim | tolerado falso
lavratura_dia.py:94 | `residuo >= 0` | identidade | sim | sinal residual
lavratura_dia.py:94 | `min(0, max(...))` | variação e resíduo | sim | tolerado falso
lavratura_dia.py:99 | `saldo != 0` | saldo | sim | descoberto indeterminado, cura em 60
lavratura_dia.py:99 | `max(0, resto)` | resto | não, após 97 | protegido
lavratura_dia.py:100 | `resto < 0` | resto | não, após 97 | protegido
lavratura_dia.py:102 | `bool(previsto ...)` | cadastro | não | nada
lavratura_dia.py:102 | `descoberto != 0` | resto ou dúvida | não diretamente | protegido por 60 e 97
lavratura_dia.py:103 | `(tolerado, causa) ... if cond` | variação | sim | causa falsa, cura em 94
lavratura_dia.py:105 | `real.minutos or 0` | inteiro | não | turnos.py:768
lavratura_dia.py:108 | `True if falta` | previsto | não | nada
pontualidade.py:103 | `delta > 0` | diferença direta de instantes | não | zero exato
pontualidade.py:105 | `delta < 0` | idem | não | zero exato
pontualidade.py:146 | `max(0, previsto-real)` | subtração | sim | teto residual
pontualidade.py:152 | `not c.regua.previsto_min` | cadastro | não | nada
pontualidade.py:164 | `parametros.get(k) or REGUA_LEGAL[k]` | parâmetro | não | nada
pontualidade.py:173 | `max(0, b-a)` | cobertura | não para zero real | cobertura integral soma os mesmos trechos
pontualidade.py:177 | `0 < duracao` | cadastro | não | nada
pontualidade.py:179 | `max(0, previsto-real)` | subtração | sim | teto residual nas pontas
pontualidade.py:182 | `if antecipada` | pontas antes do rateio | não | zero exato
cadastro.py:75 | `previsto > 0` | cadastro | não | nada
cadastro.py:90 | `0 < cad` | cadastro | não | nada

Em dia_e_pares.py:58, `previsto` é booleano (turnos.py:73–90). Em diff_calculador.py:70–102, nenhuma comparação de minutos com zero.

**2–3. Nascimento e troca.** `trabalho` e `credito` somam durações positivas. `saldo`, `disponivel`, `abono`, `extra`, `residuo` e `tolerado` podem carregar sobra. As pontas também recebem o rateio de pontualidade.py:179–185. Conservar seus valores, pois os `or 0` preservam o número e o corte em lavratura_dia.py:97 protege a identidade. Cinco linhas propostas, preservando as frações genuínas:

- Antes de lavratura_dia.py:10: `def _sem_poeira(v): return 0 if v is not None and round(v, 9) == 0 else v`
- lavratura_dia.py:60: `saldo = max(0, _sem_poeira(previsto-trabalho)) if previsto is not None and trabalho is not None else None`
- Após lavratura_dia.py:86: `if not (p and p.credito): disponivel = _sem_poeira(disponivel)`
- lavratura_dia.py:88: `extra = 0 if trabalho == 0 else _sem_poeira(sum((n.he50_min, n.he100_min))) if n and None not in (n.he50_min, n.he100_min) else sem_medida`
- lavratura_dia.py:94: `tolerado = _sem_poeira(max(0, min(residuo, variacao)) if residuo >= 0 else min(0, max(residuo, variacao)))`

**4. Contraexemplo.** Um microssegundo vale 1,6667e-8 min (models.py:28). Porém o rateio pode produzir fração legítima menor. Conferi em Python, com crédito de 1 min e marcas `08:00:00.000001 08:43 09:13 11:02:59.000001 11:52 17:19`, abono de `2.525252576490722e-11`. Arredondar indiscriminadamente o disponível apagaria esse crédito. Daí a guarda da terceira linha (pontualidade.py:182–185; lavratura_dia.py:86–87).

O gabarito `segundos limite` exige exatamente trabalho `473.98333333333335` e descoberto `0.01666666666665151`. Arredondar todo o resíduo a nove casas quebraria a igualdade. Manter o corte de um segundo da BASE (test_v3_lavratura_dia.py:81; lavratura_dia.py:97).

**5. Testes, três linhas acrescidas à tabela existente** (test_v3_lavratura_dia.py:67–107). [nao verificado]

- `('poeira a','08:00 08:43:25 09:13 10:51:52 11:52 17:29:43','08:00 17:30 08:43 09:13',480,dict(decisao='nao'),[],[(DIA,'pendente')],(480,479.99999999999994,0,0,0,0,0,0,False),dict(realizado=478,extra=0,credito=0,falta_descoberta=False),{'decisão administrativa pendente':False}),`
- `('poeira b','08:00 08:43 09:13 10:52 11:52 17:19','08:00 17:30 08:43 09:13',480,dict(decisao='nao'),[],[(DIA,'pendente')],(480,469,0,0,None,None,11,0,True),dict(realizado=469,extra=0,credito=0,falta_descoberta=None),{'decisão administrativa pendente':True}),`
- Após a configuração do caso 4: `if caso.startswith('poeira '): c = c._replace(pausas=c.pausas+((time(10,52),time(11,52)),),regua=cadastro.Regua(480,90,90))`
- BASE a conferida por execução das funções puras extraídas da cópia: previsto 480, realizado 478, trabalho e conhecido `479.99999999999994`, pontas None, abono/falta/crédito/descoberto/tolerado/extra/noturnos/indenização zero, furo True, falta descoberta None. A troca põe pontas zero, furo False, falta descoberta False. BASE b: `43+99+327=469`, descoberto 11, acima da tolerância de 10. Demais campos conforme a tabela (lavratura_dia.py:105–111). Execução integral Django [nao verificado].

**6. Defeitos plantados.** Conferidos em memória: retirar limpeza do saldo → a fica vermelha; forçar furo False → b fica vermelha; retirar corte do resto → a volta a ter descoberto `5.684341886080802e-14` e furo True (lavratura_dia.py:60,97,102). Nenhum arquivo alterado. Suíte integral e aprovação final [nao verificado].

## 01/01 10:57 · sessao 5e49803f42f2 · O280 · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 5 | proximo: fechar o brief e o censo da fatia 10 | onde: CLAUDE.md:222 [nao verificado]

**a) Conferência individual**

- (1) Verde. B3 exige liberação do Ronald. A fatia 8 pode sair do c73 sem segurar as outras três. `.claude/skills/paradas-e-avais/SKILL.md:20`, anexo `x_1_aval.txt:4`.
- (2) Verde. O corte autoriza expressamente a última volta pela classe do defeito e emenda o teto anterior. `CLAUDE.md:222`, `app/docs/CORTES.md:5095`, anexo `x_1_aval.txt:5`.
- (3) Verde. A contagem informativa e o aviso mensal respeitam a saída simples autorizada pelo Ronald. `CLAUDE.md:270`, anexo `x_1_aval.txt:6`. [nao verificado]

**b) Tetos e condições**

- Fatia 10: uma volta, 5 linhas de produto e 12 de teste. Seguram os três pontos enumerados no aval. Se falhar, guarda com AVISO, sem PAREI. Anexo `x_1_aval.txt:5`. [nao verificado]
- Descartadas: uma volta, 15 linhas de produto e 25 de teste. Sem alarme ou cron novo. Aviso mensal e cura do push na fila. Anexo `x_1_aval.txt:6`. [nao verificado]
- O rito proposto confere com `CLAUDE.md:150`, `CLAUDE.md:175` e `.claude/skills/cura-e-selos/SKILL.md:51`.

**c) Competência, carimbo e ESTADO**

- `competencia_do_dia_entregue(dia, empresa, memo=None)` compõe a janela da empresa com o juiz K6. `app/chamados/services/vigia_fio.py:839`.
- Cabe no recorte por empresa e janela de competência, com exclusão em consulta das janelas entregues. Há precedente de leitura em lote do K6 em `app/chamados/services/tarefa_do_dia.py:640`. A função `descartadas(qs)` aceita o recorte. `app/api/hora_do_aparelho.py:156`.

**d) Horas**

- Reusar `JANELA_ATRASO_H = 48`. O recorte é estritamente `timestamp - timestamp_dispositivo > 48h`, excluindo relógio adiantado. `descartadas` conserva sua tolerância original de 0,05h. `app/api/hora_do_aparelho.py:63`, `app/api/hora_do_aparelho.py:174`.

**Observações para os briefs**

1. Aval novo lido pelo anexo. Ref guardada, código da fatia 10 e estado efetivo da produção [nao verificado].
2. Preservar B11 e a prova anterior do dinheiro, nas quatro competências, com mesmo banco e relógio, incluindo a medida de desempenho. `app/docs/CORTES.md:3934`, `app/docs/CORTES.md:5095`.
3. Fixar no brief qual dia governa o recorte quando aparelho e gravado atravessam a competência. `app/ponto/janelas.py:72`, `app/docs/LEIS.md:125`.
4. Há precedente de contador sem esperado. Nenhum selo geral exigindo esperado ou dono foi identificado [nao verificado]. O selo compara o dicionário inteiro do censo e precisa acompanhar a chave nova. `app/core/tests/test_fio_mudo_placar.py:292`, `app/chamados/tests/test_o261_vigia_fio.py:950`.
5. O ESTADO percorre automaticamente apenas os esperados divergentes. O contador informativo precisa de leitura explícita para aparecer inclusive quando zero, dentro do teto. `bin/fio_estado.py:125`, `bin/fio_estado.py:191`.

## 01/01 10:57 · sessao a2e94757c2a8 · PILULA-UMA-MEDIDA · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED-CERTO, mutantes e suíte | onde: app/templates/colaboradores/detalhe.html:7

Construção entregue na cópia, sem commit. HEAD permanece em `366072e09f7182943f2bd09dfed79f3cf94043cf`.

## Entrega

| Decisão | Implementação | Onde |
|---|---|---|
| F-1 | Título da casa, subtítulo e Voltar. | `detalhe.html:7-15` |
| F-2 | Barra com Batidas, Nota e Mês, valores existentes, condições e cores aprovadas. | `services/detalhe.py:120-144` |
| F-3 | Pílulas estáticas, sem mãozinha, movimento ou sombra. | `detalhe.html:26-29` |
| F-4 | Seis quadros da casa, na ordem original, com duas `hx-table-modelo`. | `detalhe.html:35-175` |
| F-5 | Campos, botões e quebra de linha do período. | `detalhe.html:123-129` |
| F-6 | Cinco emojis substituídos por SVGs. | `services/detalhe.py:120-127`, `detalhe.html:69,156` |
| F-7 | Editar e Vincular condicionados a `editar_cadastro`, com retorno à ficha. | `views.py:567-569`, `detalhe.html:17-22` |
| F-8 | Carga e miolo do calendário e script do mapa preservados literalmente. | `detalhe.html:177-224` |
| F-9 | **21 estilos inline, dos 110 originais**, mais a regra local das pílulas. | `detalhe.html:18-200` |
| F-10 | Matriz de oito combinações, permissões, consultas e prova de navegador nas duas cascas. | `test_detalhe_caracterizacao.py:118-162`, `test_ficha_no_modelo.py:15-67` |

A miniatura da selfie passou de 28 para 22 px para acomodar a linha de 28 px. A geometria efetiva aguarda prova no navegador. `detalhe.html:152` [nao verificado]

## Teto

| Arquivo | Linhas entrantes |
|---|---:|
| `templates/colaboradores/detalhe.html` | 84 |
| `colaboradores/services/detalhe.py` | 28 |
| `colaboradores/views.py` | 3 |
| **Produto** | **115/130** |
| `test_detalhe_caracterizacao.py` | 63 |
| `test_ficha_no_modelo.py` (novo) | 67 |
| **Testes** | **130/130** | [nao verificado]

Maior linha entrante: **239 colunas**. Contagem pelo diff e pelas 67 linhas do arquivo novo.

## Dez defeitos para plantar

Abreviações dos testes abaixo: [nao verificado]

- **T1** `test_barra_nota_fechamento_e_zeros`, `test_detalhe_caracterizacao.py:118`.
- **T2** `test_botoes_e_volta_custam_zero_consultas`, `test_detalhe_caracterizacao.py:144`.
- **T3** `test_ficha_no_modelo`, `test_ficha_no_modelo.py:50`.

| # | Trecho literal | Troca | Teste esperado vermelho | [nao verificado]
|---:|---|---|---|
| 1 | `'numero': total_batidas` | `'numero': total_geo` | T1 |
| 2 | `quadros = [{'titulo': 'Batidas', 'itens': batidas}]` | Inserir antes `if not total_batidas: batidas.pop(0)` | T1 |
| 3 | `if total_ponto_fora > 0:` | `if total_ponto_fora >= 0:` | T1 |
| 4 | `if fechamento_360:` | Desindentar o bloco Mês para fora da condição de nota | T1 |
| 5 | `{% if score_360 %}` | `{% if score_360 or ausencias_360 %}` | T1 |
| 6 | `'amarelo' if fechamento_360.semanas_dsr_perdido > 0 else 'azul'` | `'amarelo'` | T1 |
| 7 | `{% if pode_editar_cadastro %}` | `{% if request.user.is_staff %}` | T2 |
| 8 | `{% next_para 'colaboradores:editar_colaborador' colaborador.pk %}` | `{% url 'colaboradores:editar_colaborador' colaborador.pk %}` | T2 e T3 |
| 9 | `cursor:default!important;` | Remover a declaração | T3 |
| 10 | `id="mapa" style="height:130px;"` | `id="mapa" style="height:0px;"` | T3 |

Execução dos mutantes: **[nao verificado]**.

## Provas pendentes

AST dos quatro arquivos Python, `git diff --check`, teto e preservação literal do miolo foram conferidos.

Conforme o brief, ficam para a sessão:

- RED na BASE, mutantes e suíte. [nao verificado]
- Igualdade da quantidade total de consultas com a BASE.
- Navegador nas oito combinações e fotos antes/depois.

Resultados de execução **[nao verificado]**. Os testes foram escritos antes da alteração do produto. [nao verificado]

**PERGUNTAS DE LEI: 0.**

## 01/01 10:54 · sessao d11c4112be66 · ENTRADA-LOTE24-0101 · leitura · origem=Code

RESUMO: achado | proximo: HX-AUTOR-MUDO-REGEX, RED pela AST | onde: app/chamados/tests/test_contract_autor_muda.py:53

**ENTRADA-LOTE24-0101 — 01/01/2027.** Conferidas as 16 linhas em `app/docs/BACKLOG.md`. O anexo separado, os logs, o banco e a confirmação Git do hash estão [nao verificado].
**Régua comum:** L-099 separa estrutura, cadastro e batida. Abaixo de 10 colaboradores, sem dinheiro errado exportado, cabe saída existente. `!` para motor v2, gravado exportado, escala ou vínculo. CLAUDE.md:193,255-283.
**Sondas propostas, somente leitura:** para cada competência `(m,a)` em `[(12,2026),(1,2027)]`, cada colaborador `c`, use `i,f=janela_competencia(c.empresa,m,a)`. `N(S)` significa contar colaboradores distintos e pares distintos `(colaborador_id,dia)`. app/folha/export.py:51. Todas as medidas atuais estão [nao medido]. Horários de produção ausentes estão [nao verificado].

**BO-DISPUTA:** estacionada após 25 voltas. Em 14/11, 19:27, I1–I4 falharam. O emissor procura disputa aberta e pode criar outra antes de formar perguntas. A RAIZ recebe a matriz como F1, depois da E3. Corte de 14/11 manda registrar e aguardar. Sonda de disputas abertas vazias: `DisputaSupervisao.objects.filter(colaborador=c,fechada_em__isnull=True,perguntas__isnull=True,chamado__celula__data__range=(i,f)).values_list('colaborador_id','chamado__celula__data').distinct()`. Sem célula, dia [nao verificado]. Teto 0. Autoriza abrir F1 da RAIZ? app/docs/CORTES.md:923,983; app/chamados/services/disputa_emissao.py:623,749; app/chamados/models.py:1987,3030.
**E1:** C17, 07–19 sem pausa, HE 0 e intra 60 se indenizável. C16, pausa 12–12:30, supressão 30 se devidos 60. C06, prorrogação conforme CCT cadastrada. Exemplos de regra, sem ocorrência atual comprovada. C17 teve 346 dias/136 colabs/181,62 h em setembro. Sonda candidata: `turnos_do_colab(c,i,f)`, turnos fechados, duração pelas `entrada.timestamp` e `saida.timestamp`, pausa pela soma de `intervalos_do_turno(t)`. Estratificar pausa zero, pausa 30 e turno noturno prorrogado com `regua_para(c,t.data_turno)['fonte']` de Vigilantes. N por classe. DP confirma as três respostas. Teto 0. Cruza O280 em intrajornada/noturno. app/docs/PROMPTS.md:1702; app/docs/LEIS.md:79-85; app/ponto/motor_calculo_v2.py:2126; app/ponto/turnos.py:499,1993; app/core/regua_cct.py:446.
**HX:** vivo. O selo aceita `p.materializada_por_id=None` como autor presente. Em 03/09 havia 94 carimbos sem dono, 87 de recusas. Sonda `N(PerguntaDisputa.objects.filter(colaborador=c,data_evento__range=(i,f),materializada_em__isnull=False,materializada_por__isnull=True).values_list('colaborador_id','data_evento'))`. Candidatos incluem autor posteriormente excluído. Teto proposto 1 volta de teste. Sem arquivo de escrita comum às guardadas identificado. app/chamados/tests/test_contract_autor_muda.py:1,25,53,63; app/chamados/models.py:4345.
**O121 A1:** absorvida pela O121, restante fechado 24/12. A porta distingue ato humano, TXT gerado e competência efetivamente trancada. Origem: col309, 24 células de 21/08–20/09, geradora encerrada em 20/08. Sonda `CelulaDia.objects.filter(colaborador=c,data__range=(i,f),origem='gerada',escala_geradora__isnull=False)` e `vinculo_cobre_a_data(cel.escala_geradora,cel.data)`, classificando pela `motivo_que_barra_ato_humano(c,cel.data)`. Teto 0, novo apply de vínculo/exportada exige `!`. app/docs/PROMPTS.md:1674; app/docs/BACKLOG.md:1419; app/docs/CORTES.md:1225,1855; app/ponto/portas/celula.py:255,287,493; app/escala/models.py:1978.
**BUG-8792:** escritor corrigido. Col699 tinha 2.160 min de cinco dias concentrados no primeiro. Em 19/12, setembro tinha 5 colabs/8 dias e demais zero. A falta decidida usa rateio comum, distinta do furo lavrado. Sonda `N((c.pk,d) for d in set(datas_falta_janela(c,i,f,empresa=c.empresa)) ^ set(DiaPago.objects.filter(colaborador=c,mes=m,ano=a,versao='motor',tipo='dia',horas_falta__gt=0).values_list('data',flat=True)))`. Candidatos para DP. Teto 0. app/docs/BACKLOG.md:1416; app/folha/export.py:196,239; app/ponto/services/fechamento.py:1177; app/ponto/models.py:320,358.
**O125:** gap antigo de sete pessoas. Em 13/12, 18:12, restavam 2 pessoas/2 dias, abaixo do gatilho de dez. BATIDA: executar futuramente `supra_juiz --empresa ID --ini i --fim f --dump` em dry-run e contar `FURO_SEM_COBRANCA`. CADASTRO: comparar pares CADASTRO do `e6_oraculo` com `dias_na_lista(lista(hoje=hoje,agora=agora))`. Reusar chamado e lista existentes. Teto 0. app/docs/BACKLOG.md:1431; app/ponto/management/commands/supra_juiz.py:195,250; app/escala/services/cadastro_realidade.py:1417; app/ponto/management/commands/e6_oraculo.py:100.
**O117:** colisão permanece. Caso de teste 24/08, 08–17, pausa 12–13: 480 min hoje contra 540 pela R4. Em 02/10, das 53.435 células, 20.317 sem marcos e zero trabalhavam. Sonda `CelulaDia.objects.filter(colaborador=c,data__range=(i,f),trabalha=True).filter(Q(dna__marcos=None)|Q(dna__isnull=True)|Q(dna__marcos__isnull=True))`, conferir `minutos_previstos_do_dia(c,cel.data)`. Fecha pelo zero medido. Se desejar corte escrito, autoriza 480 min? Teto 0, eventual mudança cruza previsto do O280 e exige aval. app/docs/BACKLOG.md:1433; app/escala/utils.py:2489; app/escala/models.py:1978.
**F2:** art.130 já calculado. A visão e cadastro aguardam portão. Em 02/10, 7/1.046 projeções acima da tabela, zero adquirido/concedido. Exemplo sintético: seis faltas em registros separados dão 24 dias, um registro de seis dias pode contar como uma falta e dar 30. Sonda `PeriodoAquisitivo.objects.filter(colaborador=c,data_inicio__lte=f,data_fim__gte=i)`, selecionar `p.dias_direito>dias_direito_por_faltas(p.faltas_periodo)` e conferir dias pelos registros de ausência e `dias_do_registro_que_contam`. CCT/art.131 por classe [nao verificado]. Corte mudou meta para 20/20. Autoriza F2 antes do portão atual? Teto 0. Cruza ficha da PILULA em `painel_colaborador.html`. app/docs/CORTES.md:741; app/ferias/services.py:405; app/ferias/models.py:53,145; app/folha/export.py:174; app/templates/colaboradores/partials/painel_colaborador.html:223.
**O31:** corte LIMPEZA-1-1212-0850 extinguiu fabricante, desligada desde 26/09. (1) teto/alarme existem. (2) sorteio extinto. (3) placar por pergunta existe, execução por sítio extinta, cruza `app/core/juizes.py`. (4) ordem histórica superada. (5) leitura do BACKLOG existia. (6) alarme desativado. (7) handoff tem instrumento e teste. Sonda seria CPU, ticks, handoffs e pousos de 12/01 nos logs, indisponíveis. Pessoas/dias de folha inaplicáveis. Teto 0. app/docs/CORTES.md:714,1028,1123; app/docs/LAPIDES.md:1010; bin/esteira_teto.sh:30; bin/cpu_prod.sh:49; bin/sitios_por_pergunta.py:32; bin/handoff_sessao.sh:29.
**O43:** camada 1 parcial, camada 2 incompleta. Caso 25/09, 10:09 UTC, login #562742, usuário 657, zero sessões vivas entre 236, motivo perdido. Login/logout têm trilha, login falho e sessão perdida carecem do rastro pedido. Sonda mensal civil `LogAuditoria.objects.filter(usuario__is_staff=True,criado_em__date__range=(inicio,fim),acao__in=('login','logout','login_falho','sessao_perdida'))`, contar pares usuário/data e usuários por ação. Eventos não registrados são [nao verificado]. Um caso histórico, sem dano monetário provado. Teto 0. app/docs/PROMPTS.md:140-141; app/core/models.py:349; app/core/views.py:73; app/core/middleware.py:139.
**PREVISTO:** cura pousou 19/12, 02:32, dois mensais de setembro preservados. (1–2) guardas e ações ainda têm os riscos registrados. Histórico da corrida não se deduz de `FechamentoMensal.objects.filter(mes=m,ano=a)` e `competencia_entregue`; dias [nao verificado]. Corte PREVISTO-DOIS-INVALIDADORES-1812-2316 proíbe construtor até caso real. Autoriza retomar quando medido? (3) única guarda atual setembro. (4) UPDATE dentro do savepoint. (5) custo sem medida, sonda de consultas do caminho real em cópia. (6) pergunta repetida. (7) PK fixo. (8) comentário deslocado. Sem dano atual demonstrado. Teto 0, eventual alteração exportada/vínculo exige `!`, cruza O280 em `fechamento.py`. app/docs/CORTES.md:1097; app/ponto/services/fechamento.py:39,1659,1695,1817,2128,2168; app/ponto/tests/test_previsto_zerado_sem_guarda.py:49,291; app/ponto/portas/celula.py:131; app/folha/export.py:1295.
**INTERMITENTE:** regra vigente cumprida. Col348 em 11/10, 665 min, furo acusa e não cobra. Corte de 24/10 registrou 51 células/7 colabs, cinco furos parciais, zero emissões. Sonda `N((cel.colaborador_id,cel.data) for cel in CelulaDia.objects.filter(colaborador=c,data__range=(i,f)) if cel.veredito in CelulaDia.VEREDITOS_ACUSAM and dia_sem_trabalho(cel) and vinculo_do_dia_carregado(c.pk,cel.data).tipo_escala.tipo_ciclo=='intermitente')`, separar vínculo inexistente. Convocação real sem cadastro [nao verificado]. O10 absorve, porta `editar_dia` existente. Autoriza cadastro de convocação pela UI? Teto 0, escala/migration exigem aval. app/docs/RELATO-ARQUIVO.md:49545; app/docs/BACKLOG.md:2633,2842; app/escala/models.py:1079; app/chamados/juizes.py:529; app/ponto/portas/celula.py:696.
**PORTÃO A2–A5/B1–B4:** A1 fechada em 11/12. Os demais seguem registrados depois de EVENTO. Definição individual A2–A5 [nao verificado]. Sondas existentes `censo_alcance(agora=agora,competencia=(m,a),limite=...)['alcance_dias']`, cobrar universo sem omitidos. B: `ChamadoColaborador.objects.filter(colaborador=c,status_local__in=VIVOS)` pelo `dia_do_fato(ch)` e `PerguntaDisputa.objects.filter(colaborador=c,data_evento__range=(i,f))` pelo `pergunta_viva(p,agora=agora)`, agrupar motivo, estado e idade do fato. B2/B3 conferência humana. Nenhum número atual. L-120 exige manter o portão e zero ESTRUTURA. app/docs/BACKLOG.md:1757-1758; app/docs/LEIS.md:143; app/chamados/services/vigia_fio.py:524; app/chamados/models.py:52,3051,3728.
**PORTÃO C1/C2:** `folha.porta_export.medir(e,m,a)['fechamento_x_soma_dias_pagos']` conta pessoas/campos, sem atribuir dia à diferença mensal. C2, `['minuto_em_duas_rubricas']`, N pelos campos `colab,dia`. Vigias parciais toleram diferença e C2 recorta rubricas, abaixo da exigência L-120. Caso histórico C2, col626, 09/09, 730,5 min contra 720, HE 10,5 correta, intra 60. Nenhum erro atual comprovado. app/folha/porta_export.py:247,321,521,591,727.
**PORTÃO C3–C6:** C3 janela noturna deve considerar hora reduzida e prorrogação da CCT. Comparação exata atual [nao verificado]. C4 `N((dp.colaborador_id,dp.data) for dp in DiaPago.objects.filter(mes=m,ano=a,versao='motor',tipo='dia',horas_extras_100_feriado__gt=0) if dp.data not in feriados_do_colab(dp.colaborador,dp.data,dp.data))`, candidatos sujeitos à virada. C5 mesmos dias lavrados com `F('horas_falta')*60>F('minutos_previstos')`, via `annotate`. C6 idempotência teve segunda rodada zero em sombra de outubro, produção atual impossível medir por snapshot. Cruza O280, `diff_calculador.py` e `dia_pago.py`. Teto 0 para nova obra independente, motor/exportada exigem `!`. app/core/feriados.py:135; app/ponto/models.py:326,355; app/core/placar_estrutural.py:419; app/ponto/management/commands/diff_calculador.py:323.
**EMIS-CATRACA:** AST ainda comprova presença da função no comando, porém existem testes pela porta da grade e pelo cartório. Fluxo específico dos dois comandos ainda carece de selo integral. Sonda real de contraste: `supra_juiz` dry-run com dump, contar `COBRANCA_EM_DIA_SEM_TRABALHO`, por competência. Ausência de caso atual de fluxo errado. Teto 0. app/ponto/tests/test_f1c4_3_supra_pergunta_ao_juiz.py:37,105,217; app/ponto/supra_juiz.py:575.
**ESMERIL-GRUPOS:** trecho deslocado para 389–414. `veto([])` devolve False, portanto todos sem data escapam do ramo None. Perdedora sem data já fica fora da escrita. Sonda `PerguntaDisputa.objects.filter(data_evento__isnull=True).values('colaborador_id').distinct()` e conferir grupos reais via `grupos_de_colisao()`/`universo_do_grupo()`. Competência e dias dos nulos [nao verificado]. Corte específico de 17/11 [nao verificado]. ESMERIL-V2-DISPARO, 29/12, libera somente leitura até nova palavra. Autoriza corrigir o ramo e seu contrato? Teto 0. app/chamados/management/commands/backfill_decisoes_pergunta.py:313,389; app/chamados/services/fio.py:1995,2785; app/docs/CORTES.md:3751.
**LENVIVOS:** (2) teste já assegura chamado vivo e contagem. (3) alarme ainda não inclui CSF_SEM_LAVRA. (4) referências antigas deslocadas, omissão atual [nao verificado]. (5) filtro de colaborador sem batida permanece. Sonda dos vivos em `FURO_MODULES`, dia por `dia_do_fato(ch,fortes=True)`, célula desse dia, `pode_executar_csf(ch,cel,agora=agora,janelas_regen=lambda:janelas_de_regeneracao(c.pk),motivos=True)` contém CSF_SEM_LAVRA. N separando quem não possui marca apurável na janela. Corte ESMERIL-V2 exige nova palavra. Autoriza tratar (3)/(5) como fatias do esmeril? Teto 0. app/ponto/tests/test_lenvivos_retratador_le_a_lavra.py:134; app/ponto/management/commands/supra_juiz.py:107,214,243; app/ponto/supra_juiz.py:808; app/chamados/models.py:52; app/docs/CORTES.md:3751.

**Fecho**

| Linha em app/docs/BACKLOG.md | Item | Saída | Motivo | Onde |
|---|---|---|---|---|
| 793 | BO | ESPERA PALAVRA | RAIZ F1, obra estacionada | app/docs/CORTES.md:923 |
| 1050 | C17 | LISTA AO DP | Confirmar indenização pelo cadastro | app/docs/LEIS.md:79 |
| 1050 | C16 | LISTA AO DP | Confirmar intervalo devido | app/docs/LEIS.md:80 |
| 1050 | C06 | LISTA AO DP | Confirmar CCT aplicável | app/docs/LEIS.md:85 |
| 1150 | HX | OBRA | Selo aceita autor nulo | app/chamados/tests/test_contract_autor_muda.py:53 |
| 1215 | A1 | JA FAZ | Ato humano passa pelas guardas | app/ponto/portas/celula.py:287 |
| 1416 | 8792 | FECHAR | Rateio corrigido, saldo setembro ao DP | app/folha/export.py:196 |
| 1431 | BATIDA | LISTA AO DP | Dois casos, cobrança existente | app/docs/BACKLOG.md:1431 |
| 1431 | CADASTRO | LISTA AO DP | Mesma fonte da lista | app/escala/services/cadastro_realidade.py:1417 |
| 1433 | O117 | FECHAR | Colisão sem trabalho afetado medido | app/docs/BACKLOG.md:1433 |
| 1503 | F2 | ESPERA PALAVRA | Visão aguarda portão estrutural | app/docs/CORTES.md:741 |
| 1511 | 1 | JA FAZ | Teto e alarme existentes | bin/cpu_prod.sh:49 |
| 1511 | 2 | FECHAR | Fabricante desligada | app/docs/CORTES.md:1028 |
| 1511 | 3 | JA FAZ | Placar por pergunta existente | bin/sitios_por_pergunta.py:32 |
| 1511 | 4 | FECHAR | Ordem superada | app/docs/CORTES.md:1123 |
| 1511 | 5 | FECHAR | Executor extinto | app/docs/CORTES.md:1028 |
| 1511 | 6 | FECHAR | Alarme perdeu finalidade | app/core/esteira_vigia.py:510 |
| 1511 | 7 | JA FAZ | Handoff tem instrumento | bin/handoff_sessao.sh:29 |
| 1523 | Camada 1 | LISTA AO DP | Caso histórico isolado, trilha parcial | app/core/views.py:73 |
| 1523 | Camada 2 | FECHAR | Dano atual sem medida | app/core/middleware.py:139 |
| 1556 | 1 | ESPERA PALAVRA | Corte exige caso real medido | app/docs/CORTES.md:1097 |
| 1556 | 2 | ESPERA PALAVRA | Mesmo corte, competência exportada | app/docs/CORTES.md:1097 |
| 1556 | 3 | FECHAR | Guarda atual restrita a setembro | app/ponto/services/fechamento.py:39 |
| 1556 | 4 | JA FAZ | UPDATE dentro do savepoint | app/ponto/services/fechamento.py:2168 |
| 1556 | 5 | FECHAR | Custo sem medida | app/docs/BACKLOG.md:1556 |
| 1556 | 6 | FECHAR | Repetição sem dano provado | app/ponto/portas/celula.py:131 |
| 1556 | 7 | FECHAR | PK fixo sem caso de produção | app/ponto/tests/test_previsto_zerado_sem_guarda.py:49 |
| 1556 | 8 | FECHAR | Comentário antigo | app/folha/export.py:1295 |
| 1748 | Convocação | ESPERA PALAVRA | Fatia da O10 aguardando aval | app/docs/BACKLOG.md:2842 |
| 1758 | A2 | FATIA DE PORTAO-DE-FATURAMENTO | Medir pelo vigia existente | app/docs/LEIS.md:143 |
| 1758 | A3 | FATIA DE PORTAO-DE-FATURAMENTO | Mesma autoridade | app/docs/LEIS.md:143 |
| 1758 | A4 | FATIA DE PORTAO-DE-FATURAMENTO | Definição individual pendente | app/docs/BACKLOG.md:1758 |
| 1758 | A5 | FATIA DE PORTAO-DE-FATURAMENTO | Definição individual pendente | app/docs/BACKLOG.md:1758 |
| 1758 | B1 | FATIA DE PORTAO-DE-FATURAMENTO | Censo existente, medir alcance | app/chamados/services/vigia_fio.py:524 |
| 1758 | B2 | LISTA AO DP | Conferência humana | app/docs/BACKLOG.md:1758 |
| 1758 | B3 | LISTA AO DP | Conferência humana | app/docs/BACKLOG.md:1758 |
| 1758 | B4 | FATIA DE PORTAO-DE-FATURAMENTO | Censo de estados | app/chamados/services/vigia_fio.py:524 |
| 1758 | C1 | FATIA DE PORTAO-DE-FATURAMENTO | Vigia parcial, tolerância existente | app/folha/porta_export.py:521 |
| 1758 | C2 | FATIA DE O280 | Rubricas e teto do motor | app/folha/porta_export.py:321 |
| 1758 | C3 | FATIA DE O280 | Autoridade do noturno | app/ponto/calculador/noturno.py:111 |
| 1758 | C4 | FATIA DE O280 | Feriado e dia da jornada | app/ponto/management/commands/diff_calculador.py:325 |
| 1758 | C5 | FATIA DE O280 | Falta e previsto lavrados | app/ponto/models.py:341,355 |
| 1758 | C6 | FATIA DE PORTAO-DE-FATURAMENTO | Repetição já medida parcialmente | app/core/placar_estrutural.py:419 |
| 1098 | EMIS | FECHAR | Sem falha de fluxo demonstrada | app/ponto/tests/test_f1c4_3_supra_pergunta_ao_juiz.py:37 |
| 1070 | GRUPOS | ESPERA PALAVRA | Esmeril registrado, construção espera | app/docs/CORTES.md:3751 |
| 1060 | 2 | JA FAZ | Teste verifica preservação e contagem | app/ponto/tests/test_lenvivos_retratador_le_a_lavra.py:134 |
| 1060 | 3 | ESPERA PALAVRA | Alarme ausente, esmeril espera | app/ponto/management/commands/supra_juiz.py:243 |
| 1060 | 4 | FECHAR | Omissão atual não comprovada | app/docs/BACKLOG.md:1060 |
| 1060 | 5 | ESPERA PALAVRA | Recorte permanece, esmeril espera | app/ponto/management/commands/supra_juiz.py:107 |

**Pedido do construtor — HX-AUTOR-MUDO-REGEX**
**CASO-DE-ORIGEM** 03/09, 94 carimbos sem autor. Selo ainda aceita `materializada_por_id=None`. app/chamados/tests/test_contract_autor_muda.py:1,53.
**ARQUIVOS** `app/chamados/tests/test_contract_autor_muda.py`.
**decisoes** AST para verificar carimbo, autor da mesma instância e bloco de gravação. L-007, app/docs/LEIS.md:65.
**RED** Fonte sintética com `p.materializada_em=agora`, `p.materializada_por_id=None` e `p.save(...)` deve ser acusada. Hoje a atribuição textual satisfaz a regex. app/chamados/tests/test_contract_autor_muda.py:25,53,72.
**leitores** Selo de autor e seu teste de não vacuidade. app/chamados/tests/test_contract_autor_muda.py:30,63.
**escritores** Censo das portas existentes, incluindo `_escrever_carimbo`. app/chamados/models.py:3821.
**perguntas de lei (número)** L-001 e L-007 respondem. app/docs/LEIS.md:59,65.
**PROIBIDO** Alterar produto, autores históricos, motor, migrations ou criar exceções ao selo. CLAUDE.md:193.
**TETO** Uma volta de instrumento e RED, proposto nesta entrada conforme CLAUDE.md:276.

## 01/01 10:52 · sessao 8f8f85892cda · - · - · origem=Ronald (tmux)

- **PREVISTO-FILA-DO-OPUS** — cura dos dois invalidadores pousada em 19/12, 02:32, preservando os carimbos de 2 mensais de setembro. Itens 1/2 ESPERA PALAVRA, sem construtor até caso real medido, conforme corte de 18/12. Itens 3–8 FECHAR sem dano medido. O UPDATE já está dentro do savepoint, com teste de falha na segunda competência. A repetição da guarda, o PK fixo e o comentário antigo permanecem. [BACKLOG.md:1555-1556](</home/ronald/codex_ws/303ca45645636eb854d31772d2c144b6a3ebccaf/app/docs/BACKLOG.md:1555>), app/docs/CORTES.md:1097, app/ponto/services/fechamento.py:39,1659,1695,1817,2128,2168, app/ponto/tests/test_previsto_zerado_sem_guarda.py:49,291, app/ponto/portas/celula.py:131, app/folha/export.py:1295.
- **INTERMITENTE** — comportamento vigente conforme decisão de 24/10, furo acusa e não cobra sem convocação cadastrada. Col348, 11/10, par de 665 min, horário [nao verificado]. FATIA O10, ESPERA PALAVRA para construir a interface. Porta existente `editar_dia` com autor e motivo. app/docs/RELATO-ARQUIVO.md:49545, app/docs/BACKLOG.md:1748,2633,2842, app/escala/models.py:1079, app/chamados/juizes.py:529, app/chamados/services/fabrica_da_celula.py:110, app/ponto/portas/celula.py:696.
- **PORTAO-FATURAMENTO-RESTO** — permanece registrado, A1 fechado em 11/12. A2–A5 definição individual [nao verificado]. B1–B4 censo com autoridades existentes e conferência B2/B3 humana. C1/C2 possuem vigias parciais com tolerância, contrária ao critério L-120. C3–C5 precisam de leitura dos juízes reais e classificação do dono. C6 tem prova anterior em sombra, segunda rodada zero. Nenhuma abertura independente provada pelo dado atual. app/docs/BACKLOG.md:1757-1758, app/docs/LEIS.md:143, app/chamados/services/vigia_fio.py:524, app/folha/porta_export.py:247,321,521,591,727, app/core/placar_estrutural.py:419-434.

As consultas candidatas e as limitações de medição foram enviadas à coordenação. Nenhum arquivo alterado.

## 01/01 10:51 · sessao 679e3f7cf324 · - · - · origem=Ronald (tmux)

O125 permanece abaixo do gatilho de reabertura, O117 tem colisão de regras sem casos medidos, F2 aguarda o portão estrutural agora definido em 20/20, O31 foi parcialmente absorvida e perdeu o executor pelo corte de dezembro, O43 continua sem o rastro completo solicitado. Evidências, consultas e classificações encaminhadas ao agente principal.

## 01/01 10:51 · sessao e492e5ffafca · - · - · origem=Ronald (tmux)

| BACKLOG | Item | Saída | Motivo |
|---|---|---|---|
| 793 | BO-DISPUTA | ESPERA PALAVRA | Estacionada após 25 voltas, absorvida pela RAIZ F1. CORTES:921–923,978–983 |
| 1050 | E1 C17 | LISTA AO DP | HE zero e intra indenizada pelo cadastro. LEIS:79,82 |
| 1050 | E1 C16 | LISTA AO DP | Suprimido depende do intervalo devido cadastrado. LEIS:80–81 |
| 1050 | E1 C06 | LISTA AO DP | CCT decide prorrogação pelo cadastro. LEIS:85 |
| 1150 | HX-AUTOR-MUDO | OBRA | Selo aceita atribuição de autor explicitamente nula. chamados/tests/test_contract_autor_muda.py:25,53 |
| 1215 | O121 A1 | JA FAZ | Ato humano individual passa, observadas guardas vigentes. ponto/portas/celula.py:255,287,493 |
| 1416 | BUG-8792 | FECHAR | Falta decidida e furo distintos, rateio compartilhado pelo escritor. ponto/models.py:358–366, folha/export.py:196–213 |

HX é a primeira obra independente candidata, com teto proposto de uma volta de instrumento. RED sintético `p.materializada_em=agora; p.materializada_por_id=None; p.save(...)` precisa acusar ausência de autor. Atualmente a regex exige apenas atribuição textual. Lei L-007, app/docs/LEIS.md:65. Sem alteração de produto, dinheiro ou migrations. Medida histórica de 03/09, 94 carimbos sem autor, 87 recusas, chamados/tests/test_contract_autor_muda.py:1–12. Medida atual [nao medido]. As sondas e evidências detalhadas foram enviadas ao agente principal.

## 01/01 10:49 · sessao f76e9458eba1 · O280 · construtor · origem=Code

RESUMO: achado | proximo: Code certificar RED, mutantes e suíte | onde: app/ponto/calculador/ajustes_semanais.py:32

## Entrega O280 — fatia 9, primeira parte

Diff entregue na cópia solicitada. A conta semanal consome o cadastro e os trechos julgados pelo motor novo.

O caso de origem está escrito com **2.700 minutos trabalhados, 60 já pagos no dia e 120 de HE semanal autorizada, classe 50%**. Execução [nao verificado]. `app/ponto/tests/test_v3_ajustes_semanais.py:49`

Para as referências abaixo:

- **A** = `app/ponto/calculador/ajustes_semanais.py`
- **N** = `app/ponto/calculador/noturno.py`
- **D** = `app/ponto/calculador/dia_e_pares.py`
- **C** = `app/ponto/management/commands/diff_calculador.py`
- **T** = `app/ponto/tests/test_v3_ajustes_semanais.py`

## Teto

| Arquivo | Linhas acrescentadas |
|---|---:|
| A | 104 |
| N | 22 |
| D | 26 |
| C | 22 |
| **Produto** | **174/175** |
| T | 118 |
| `test_s5b_porta_unica.py` | 5 |
| `test_medida_turno_do_par.py` | 1 |
| **Testes** | **124/124** | [nao verificado]

Contagem por `git diff --numstat HEAD`, complementada por `git diff --no-index --numstat` para os dois arquivos novos.

## S-1 a S-13

| Regra | Entrega |
|---|---|
| S-1 | Função em memória com resposta semanal, rubricas, trechos e causas. `A:11,32` |
| S-2 | Semana inteira, atribuída à competência do domingo pelo corte da empresa. `A:38–43`, `C:83–84` |
| S-3 | Média das sete cargas cadastrais, arredondada uma vez. Carga ausente gera dúvida. `A:45–46,57–58` |
| S-4 | Trabalho e cotas medidos na unidade legal pelos trechos físicos e pelo fator noturno do dia. `A:16–28,77`, `N:77` |
| S-5 | Distribuição cronológica inversa sobre os trechos elegíveis, com parcela noturna identificada. `A:89–94` |
| S-6 | Dedução das cotas remuneradas, da pausa indenizada e da tolerância, preservando a união dos trechos. `A:24–28,86`, `N:95–115` |
| S-7 | Autorizados, recusados e pendentes seguem a decisão do dia. Classe CLT de 50% e causa explícita para classe convencional indisponível. `A:87–103` |
| S-8 | Exclusão de ciclos e SDF. Semana mista de ciclo e escala comum fica em dúvida. `A:48–54` |
| S-9 | Identificação da PR000573 pelo cadastro do sindicato. Dúvida quando houver trabalho noturno na semana. `C:106–111`, `A:59–60` |
| S-10 | Uma soma por pessoa, independentemente das mudanças de vínculo. Dia sem vínculo e sem marca admite trabalho zero. `A:40–46,62–79` |
| S-11 | Horizonte explícito de apuração, encerramento pelo juiz existente e preservação dos pagamentos conhecidos. `D:82,94,120–126`, `A:63–83` |
| S-12 | Cadeia diária completa e publicação semanal pelo ramo exclusivo. `C:92–114` |
| S-13 | Porta semanal incluída no selo com apelidos transitivos. Novo sítio temporal registrado no censo. `app/ponto/tests/test_s5b_porta_unica.py:68,88,97`, `app/core/tests/test_medida_turno_do_par.py:419` |

**Decisão de implementação:** foi necessário estender `dia_e_pares.py` para alimentar o encerramento com as mesmas marcas e o mesmo instante da apuração. A extensão é opcional para os chamadores anteriores. `D:74–95,115–126`

A leitura suplementar da convenção ocorre em lote por empresa. O número efetivo de consultas após ampliar a janela, inclusive as consultas preexistentes de escala certa, permanece [nao verificado]. `C:86`, `D:114`

## Dúvidas declaradas pelo motor

- Ciclos medidos pelo mês, mistura de ciclos e SDF. `A:48–54`
- Carga semanal indisponível e hora noturna da PR000573 sem representação cadastral. `A:57–60`
- Dia aberto, ainda não encerrado, marca sem vínculo ou parcelas diárias indeterminadas. `A:63–83`
- Decisão de HE pendente e classe convencional indisponível. `A:95–103`

## RED pela regra

Na BASE, a porta semanal está ausente. O teste explicita essa condição em `T:32`. Os motivos específicos abaixo correspondem às respostas escritas para cada caso. Execução dos RED [nao verificado]. [nao verificado]

| Caso | Regra cuja ausência deve produzir o vermelho | Testemunha |
|---|---|---|
| B01 | Ausência da resposta semanal de 2.640 minutos, sem extra. | T:44 |
| B02 | Cobrança indevida dos cinco minutos tolerados. | T:44 |
| B03 | Repetição dos seis minutos já pagos. | T:44 |
| B04 | Cobrança indevida dos dez minutos tolerados. | T:44 |
| B05 | Repetição dos onze minutos já pagos. | T:44 |
| B06 | Pagamento de 180 minutos adicionais em vez de 120. | T:49 |
| B07 | Reutilização dos minutos da folga paga. | T:52–53 |
| B08 | Perda da identificação dos 450 minutos remunerados, incluindo o feriado. | T:57 |
| B09 | Atribuição incorreta dos 180 minutos à competência. Inclui corte alternativo. | T:62–65 |
| B10 | Perda do limite misto de 2.554 e da extra de 146. | T:67 |
| B11 | Reinício do limite na troca de vínculo, perdendo 90 minutos. | T:70 |
| B12 | Proporcionalização indevida do limite na admissão. | T:73 |
| B15 | Transformação da semana indeterminada em zero, ou perda dos 60 minutos conhecidos. | T:87 |
| B16 | HE adicional sobre a pausa já indenizada. | T:79 |
| B17 | Conta pelo relógio, conversão incorreta das cotas ou atribuição da extra à noite. | T:92–102 |
| B18 | Aplicação do limite semanal ao ciclo 12x36. | T:104 |

As propriedades de repetibilidade, ordem de dias e cotas, limite do excedente e zero consultas em uma e trinta chamadas estão escritas em `T:102,111–116`.

## Dez defeitos a plantar

| Defeito | Trecho literal e substituição | Teste que deve cair | [nao verificado]
|---|---|---|
| G1 | `A:46` — `round(sum(cargas)/7)` → `2640` | B06, T:49 |
| G2 | `A:77` — antes de `trabalho += n.trabalho_min + n.noturno_legais_min - n.noturno_relogio_min`, inserir `if dia != seg and getattr(cadastros[dia-timedelta(days=1)].vinculo,'pk',None) != c.vinculo.pk: trabalho = 0` | B11, T:70 |
| G3 | `A:43` — `dias = [seg+timedelta(days=i) for i in range(7)]` → `dias = [seg+timedelta(days=i) for i in range(7) if inicio <= seg+timedelta(days=i) <= fim]` | B09, T:64 |
| G4 | `A:86` — `falta = max(0,bruto-pago-tolerado)` → `falta = max(0,bruto-tolerado)` | B06, T:49 |
| G5 | `A:26` — `livres = _fora(trabalho, _unir((*pagos, *tolerados)))` → `livres = _fora(trabalho,tolerados)` | B07, T:53 |
| G10 | `A:49` — `if any(ciclos) or any(c and c.sdf for c in cs):` → `if any(c and c.sdf for c in cs):` | B18, T:104 |
| S-4 | `A:77` — `trabalho += n.trabalho_min + n.noturno_legais_min - n.noturno_relogio_min` → `trabalho += n.trabalho_min` | B17, T:92 |
| S-5 | `A:89` — `reverse=True` → `reverse=False` | B17, T:93 |
| S-7 | `A:95` — `sum(t.minutos for t in trechos if t.decisao == 'autorizado')` → `sum(t.minutos for t in trechos)` | T:114 |
| S-8 | `A:49` — `if any(ciclos) or any(c and c.sdf for c in cs):` → `if any(ciclos):` | SDF, T:95 |

Mortalidade dos mutantes [nao verificado].

## Estado da verificação

Sintaxe dos sete arquivos e `git diff --check` conferidos. O teto foi respeitado.

Suíte, RED executados, consultas em execução, medida de produção e igualdade campo a campo da folha paga [nao verificado]. [nao verificado]

**LEI-AKITA:** origem=A:32, testemunha=N:95–116 e `cadastro.py:53–54`, RED=T:37, quem-mais-le=C:112, juízes novos=0, padrão=Single Source of Truth.

**PERGUNTAS DE LEI: 0.**

## 01/01 10:47 · sessao 7f99eea69c46 · PIRAMIDE-DOS-JUIZES · verificador · origem=Code

RESUMO: verde | fila 2 | proximo: leitura final no Opus | onde: app/core/tests/test_piramide_dos_juizes.py:125

1. **Motivo confirmado.** O supervisor fica vazio nas três chamadas. A terceira sequer é alcançável pela porta, pois `alimentar_portas` omite `colab_ids`. `app/chamados/juizes.py:1829,1840,1843,1850-1854,1886`.
   - O filtro só chama `recorte_supervisor` quando recebe supervisor. `app/chamados/services/painel.py:114,133-134,138,157,162,192`.

2. **Censo refeito em memória.** Nove pares de funções, dez ocorrências, nenhuma faltante ou excedente. `app/core/juizes.py:2424-2438`. Coordenadas encontradas:
   - `app/chamados/juizes.py:1840,1843,1851,1886,1974`.
   - `app/chamados/services/painel.py:134,157,192`.
   - `app/colaboradores/services/estrutura.py:252,267`.

3. **RED confirmado.** Repeti a chamada plantada e os dois defeitos em memória. A versão correta acusa precisamente `limite mudou de sitios`. Com l1 ou l2, retorna lista vazia, derrubando a asserção nova por si mesma. `app/core/tests/test_piramide_dos_juizes.py:120-125`.
   - A pista confirma ambos os vermelhos, inclusive nesse teste. `x_6_placar.txt:24-25` (anexo). [nao verificado]

4. **Contagem conferida:** 220 declarações, 33 limites, zero dívidas e zero ciclos. O diff fornecido preserva JUIZES. `app/core/juizes.py:191,1660,2144,2935`. Comparação independente com o commit anterior [nao verificado].

5. **Vizinhas encontradas, em fila.** O censo revelou seis declarações decorativas no bloco P3d. `app/core/juizes.py:1717`.
   - Fila 1: dia do chamado, vínculo, virada e períodos dependem exclusivamente do ramo `colab_ids`, vazio nessa porta. `app/core/juizes.py:1758,1766,1768,1772`; `app/chamados/juizes.py:1850-1854,1886`.
   - Fila 2: competência e reabertura dependem de `em_lote=True`, mas a porta usa o padrão `False`. `app/core/juizes.py:1770,1774`; `app/chamados/juizes.py:1913`; `app/chamados/services/pergunta_no_app.py:49,71`.
   - Pertencimento dessas seis à junção do comboio anterior [nao verificado]. São preexistentes no escopo apresentado.

6. **Mensagem.** As duas frases sobre recálculo e segunda chamada intermediária se sustentam. `app/docs/ADR/0004-piramide-dos-juizes-camada-aberta.md:75`; `app/core/management/commands/gerar_diagrama.py:1062,1150-1154`.
   - A frase dos nove precisa do recorte da junção. Como contagem geral, é inexata. Há 220 declarações e nove caminhos anotados no bloco `app/core/juizes.py:2062-2090`. A identidade desse bloco com o comboio [nao verificado].

7. **Teto respeitado.** Produto 0, teste 6, maior linha com 157 colunas. `app/core/tests/test_piramide_dos_juizes.py:120-125`. O diff fornecido respeita o Proibido do aval.

8. **Prova entregue.** VM informada: 41 testes em 47,7 segundos, abaixo de 90. `x_5_mensagem.txt:7` (anexo). Pista verde duas vezes, com os 17 defeitos anteriores e os dois novos pegos. `x_6_placar.txt:1-25` (anexo). [nao verificado]

A cura específica foi confirmada. As duas pendências de estrutura seguem para ESMERIL-V2 pelo recorte literal do aval e `CLAUDE.md:166-173`.

## 01/01 10:45 · sessao 258db93d80e2 · ENTRADA-LOTE23-0101 · leitura · origem=Code

RESUMO: achado | proximo: nenhuma, medir as classes restantes | onde: CLAUDE.md:255

**Base da leitura.** O arquivo `x_1_linhas.md` não estava na cópia. Usei o anexo do pedido. Houve uma releitura parcial de `app/ponto/services/espelho.py:1345`. As sondas abaixo não foram executadas. [nao verificado]

**Regra comum:** menos de 10 colaboradores sem dinheiro errado exportado vai ao DP; juiz em obra vira fatia da dona. Teto proposto: zero voltas para saídas simples, uma volta de medição para pendências. Motor atual, escala, vínculo, migration e gravado exportado exigem `!`. CLAUDE.md:194,264,272; app/docs/LEIS.md:67.

**Sondas comuns**, separadamente para `(mes,ano)=(12,2026),(1,2027)`: percorrer `Colaborador.objects.select_related('empresa')`; obter `i,f=janela_fechamento(mes,ano,c.empresa)`; contar dias distintos `P={(c.pk,d)}` e pessoas `len({p[0] for p in P})`. Janeiro parcial até hoje. app/colaboradores/models.py:323; app/ponto/janelas.py:66.
- `C=CelulaDia.objects.filter(colaborador=c,data__range=(i,f))`; `D=DiaPago.objects.filter(colaborador=c,mes=mes,ano=ano,tipo='dia',versao='motor')`; `F=FechamentoMensal.objects.filter(colaborador=c,mes=mes,ano=ano)`. app/escala/models.py:1978; app/ponto/models.py:320,410.
- `E=espelho_do_colab(c,hoje,i,f,agora=agora,periodo_exato=True)`; `R=E['resultado']`; `V={d['data']:d for d in E['dias']}`. Medidas atuais [nao medido], salvo a peneira de dezembro fornecida. app/ponto/services/espelho.py:1293,1425.

## Exame dos itens

**O67.1** — Vivo parcialmente. Em 11/09, 21:01 S deveria cumprir E das 21:00; resultado atual [nao verificado]. O juiz já corrige papel pela ata, porém recusa luz sem batida, duplicada ou desalinhada. Sonda: `periodos_do_dia(cel,None,com_intervalo=False)['papeis']`, selecionar `tipo_divergente` cujo `instante_luz` não recebe o papel esperado de `papel_por_minuto_da_ata(c,i,f)`. Cruza O280 em `app/ponto/calculador/dia_e_pares.py:35`. app/ponto/juiz_batida.py:115; app/ponto/turnos.py:1738.
**O67.2** — Absorvido pela O71. Contador existe; rejulgamento integral pendente [nao verificado]. RED 12/09, 20:55/00:58/02:06/06:57. Sonda mínima `C.filter(veredito_em__isnull=False)`; comparação exata exige o cartório, cujo medidor escreve e reverte, portanto falta sonda estritamente de leitura. Mudando dinheiro, `!`. app/docs/BACKLOG.md:1577; app/ponto/management/commands/celula_veredito_velho.py:150,208.
**O67.3** — O197 fechada. Dia 26/09 às 18h, marco 21h: previsto, zero falta. Sonda `C.filter(status_dia__in=('falta','irregular'),veredito_em__isnull=False)`, confrontar `marcos_vencidos(c,cel,cel.data,cel.veredito_em)`; chamados históricos [nao verificado]. app/docs/BACKLOG.md:1671; app/ponto/status_dia.py:285; app/ponto/services/cartorio.py:937.
**O67.4** — Já abona conforme previsto. Folgas 06–07/09 sob atestado: zero minutos abonados. Sonda `D.filter(data__in=C.filter(trabalha=False).values('data'),minutos_abonados__gt=0)` intersectada com atestados de `cobertura_ausencia_periodo(c,i,f,para='folha')`. app/ponto/services/dia_pago.py:386,420; app/ponto/turnos.py:3001.
**O67.5** — Chip já tem tipo e período em duas linhas. Ausências cobertas pela função anterior dão o universo; contar corte exige medir o navegador. Corte atual [nao medido]. Eventual ajuste cruza PILULA-UMA-MEDIDA no template de colaboradores. app/templates/colaboradores/partials/_calendario_grade.html:17,110; app/docs/CORTES.md:5018.
**O67b.6** — Absorvido O156, fechada 18/12. RED antigo 82h44×90h32 e 63h05×64h03. Corte de 03/10 preservou badge e coluna, explicitou folga e somou linhas no rodapé. Sonda `_coletar_dados_espelho_mes(c,mes,ano,agora=agora)`, comparar rodapé com `sum(_minutos_inteiros(d['pago_h'] or 0) for d in dados['dias'])`; noturno com a soma de `rubricas['noturnas']`. app/docs/BACKLOG.md:1628; app/relatorios/pdf_espelho.py:448,615,698; app/docs/CORTES.md:717.
**O67b.7** — Atribuição já usa `dia_da_jornada`. RED 12/09 HE 3h02×1h44, 19/09 1h55; valores atuais [nao verificado]. Sonda períodos de `R` agrupados por `R.dia_da_jornada[id(p)]`, confrontar HE de `D` por data, incluindo partição de folga/feriado. Cruza O280 em `diff_calculador.py:282`. app/ponto/services/fechamento.py:1484; app/ponto/services/dia_pago.py:188.
**O67b.8** — Já projeta marca pelo dia do turno, inclusive saída órfã. RED 22/08 às 07h lançado em 23/08; 26/08 02h e 27/08 01h partidos. Sonda `dia_das_batidas(c,i,f)` versus PK de cada batida em `V[d]['batidas']`; contar data divergente, ausente ou duplicada. app/ponto/turnos.py:241,3170,3248.
**O67b.9** — Rótulo ainda pode dizer abonado em folga. Peneira 19/12: 17/34 em 10, 19/40 em 11, 20/50 em 12, pessoas/dias, zero abono. Sonda itens de O67.4 com `minutos_abonados=0` e `V[d]['palavra_dia']` contendo abonado. Aviso ao DP; aparência cruzaria PILULA. app/docs/BACKLOG.md:1572; app/ponto/services/dia_decidido.py:271,397.
**O70 (a–e)** — Fecha pela peneira 19/12: zero em 08,09,11,12, ante 6.848 dias em 09. (a) sonda `C.filter(escala_geradora__isnull=True).values('data','origem','gerada_em','regenerada_em','dna')`; (b) preenchimento já feito pela O69; (c) diff atual [nao medido]; (d) nascimento e regeneração já gravam geradora; (e) fallback permanece para ausência de geradora legítima, inclusive futuro sem vínculo. Separar casos com vínculo retornado por `vinculo_do_dia_carregado(c.pk,d)`. Retirada indiscriminada cruzaria O280, `app/ponto/calculador/cadastro.py:40`, e exigiria `!`. app/docs/BACKLOG.md:1576; app/escala/alimentacao.py:248,309; app/ponto/portas/celula.py:323,365.
**O75** — Vivo. Medidor ainda aceita lista de 10 campos. Em 27/09: 20 revertidos, +105,45h HE100 noturna, −15/+15 DSR, +11,84h reflexo invisíveis. Sonda por `F`: comparar `fechamento_lido(c,mes,ano)` com gravado em todos os campos numéricos de `FechamentoMensal._meta.fields`, destacar os omitidos pelo medidor. Dias: comparar versões motor/oráculo de `D` nos campos comuns; semanas DSR não têm atribuição diária provada. FATIA O280, arquivo comum `app/ponto/management/commands/diff_calculador.py:630`. app/docs/BACKLOG.md:1581; app/ponto/services/diff_frota.py:45; app/ponto/services/fechamento.py:2282; app/docs/LEIS.md:111.
**O96** — Vivo. Tetos 3h/0/8h continuam no motor e no calculador. A ata completa já dispensa teto. Sonda `papel_por_minuto_da_ata(c,i,f,intra_max_s=x)` para `x=0,10800,28800`, comparar mapas e agrupar diferenças pelo dia do turno. Mede sensibilidade; teto correto por escala [nao verificado]. Corte R2b previa depois do export 09; literal específico no CORTES [nao verificado]. `!` para campo/migration e motor. Cruza O280 em `app/ponto/calculador/dia_e_pares.py:34`. app/ponto/motor_calculo_v2.py:840,3350,3999; app/docs/BACKLOG.md:1591; app/docs/LEIS.md:64.
**O92** — Calendário já alimentado, 69→48 consultas em 03/10; os antigos números de linha mudaram. Sonda comum: `CaptureQueriesContext(connection)` sobre `minutos_previstos_do_dia(c,d,celulas=...)` e `intervalo_declarado_do_dia(c,d,celulas=...)`, repetindo com `escalas=escalas_do_periodo(c.pk,i,f)`. Contar pares com consulta de vínculo evitada e minutos diferentes. app/docs/BACKLOG.md:1594; app/escala/tests/test_escalas_alimentadas_do_dia.py:138.
- Calculador ainda chama sem `escalas=`; FATIA O280. Exportação também, nos dias de HE/intra; custo atual [nao medido]. app/ponto/calculador/alimentacao.py:642; app/folha/porta_export.py:594.
- PDF já lê espelho. `Ausencia.save` ainda pergunta por dia; sonda de exposição `Ausencia.objects.filter(colaborador=c,tipo='falta',status='aprovada',data__lte=f)` com interseção de `data_fim` na janela. Cópia inline aposentada; antes 932 consultas/27 colaboradores. app/relatorios/pdf_espelho.py:241; app/ponto/models.py:891,905; app/escala/utils.py:2324.
**O229 — sonda comum:** `R.dias_cadastro_x_realidade`, filtrar causas chegada/saída fora da janela de HE; `G=V[r['dia']]['realizado_grade']`, `H=V[r['dia']]['he_fora_da_janela']`; ponta primeira E ou última S de G, mudo quando sentido ausente em H. Medidas seguintes são de 08/10, app/docs/BACKLOG.md:1685; app/ponto/janela_he.py:350.
1. Vivo: atribuída a marcos diferentes, testemunha cala. 9 pessoas/16 dias/2.042min, 48/50/56 contra 64/172/178; sonda mudo + ponta existente sem `missing`. app/ponto/janela_he.py:374.
2. Vivo: grade vazia. 9 pessoas/17 dias/7.212min, 959–1.369min sem testemunha; sonda mudo + `not G`. app/ponto/janela_he.py:350,374.
3. Vivo: um dia sem célula do tipo; sonda mudo + G presente + ponta ausente; horário [nao verificado]. app/ponto/janela_he.py:350.
4. Vivo no resumo estreito, mas portão já lê ambas as pontas. Col51 24/09, 116min; col204 29/09, 130min. Sonda saída em R ausente de `E['resumo']['dias_acima_do_teto_da_janela']`. app/ponto/services/espelho.py:1353.
5. Vivo na origem, deduplicado no leitor. Col253, duas linhas iguais por data; sonda `Counter(tuple(sorted(r.items())) for r in R.dias_cadastro_x_realidade)`, frequência >1. Dano monetário [nao verificado]; motor exigiria `!`. app/ponto/motor_calculo_v2.py:1940; app/ponto/janela_he.py:395.
6. Col221 21/09, distância 88 dentro de 90, missing. Sonda mudo + ponta missing + distância circular entre `real` e `cadastrado` ≤90; razão atual [nao verificado]. app/escala/utils.py:617; app/ponto/janela_he.py:374.
7. Já faz. 60min exatos não são acima de 60min. Sonda pendência com minutos iguais a `empresa.janela_he_teto_min` ou `janela_he_saida_teto_min` indevidamente acusada acima do teto. app/ponto/janela_he.py:136,200; app/docs/LEIS.md:117.
8. Três representações subsistem. Sonda comparar marco normalizado (`hora_marco`, `hora_prevista`, `hora` somente se missing) com `grade_da_celula(c,i,f)` no mesmo dia/ponta. Dano isolado [nao medido]; novo juiz cruzaria PIRAMIDE, `app/core/juizes.py`. app/ponto/janela_he.py:390; app/escala/services/leitor_celula.py:494.
9. O197 pousou, mas calendário ainda pode calar. Col253 18:56×21:00, 124min. Sonda comparar H com `contexto_calendario(c,{'modo':'competencia','mes':mes,'ano':ano},agora=agora)['dias']`, campos `fora_da_janela`, `minutos_fora`, `sentido_fora` das marcas. app/colaboradores/services/calendario.py:651,886; app/ponto/services/espelho.py:775. Itens 1–9 têm medida atual [nao medido]; cura da atribuição cruza O280 em `app/ponto/calculador/dia_e_pares.py:35`.
**O281.1** — Já faz por corte O316, 18/10, régua legais exclusiva de turno partido. Sonda dias com vínculo `v=vinculo_do_dia_carregado(c.pk,d)`, base comercial/12x36 e `regua_para(c,f,v.tipo_escala.tipo_ciclo)['regua_excedente']=='legais'`; exposição permitida. app/docs/BACKLOG.md:1825; app/core/regua_cct.py:98,445.
**O281.2** — Erro reproduzível no código. Exemplo hipotético 15/12, 08h–17h, escala indenizável, mínimo 60min, par único sem pausa: responde zero, regra 60min. Sonda períodos de R por `dia_da_jornada`, turno partido, `intervalo_indenizavel=True`, um período fechado, sem `intervalos_do_motor`, `piso_intervalo_art71(p.minutos_trabalhados)>0` e indenizada zero. FATIA O280, `app/ponto/calculador/intrajornada.py:28`; motor antigo exige `!`. app/ponto/motor_calculo_v2.py:3445,3464; app/docs/CORTES.md:4595.
**O281.3** — Anotar/retratar chama fechamento por evento; ausência invalida projeção. Sonda `LogAuditoria.objects.filter(modelo='Batida',objeto_id=b.pk)` comparar último ato com `D.filter(data__in=dias_do_salvamento(b),lavrado_em__lt=ato.criado_em)` e `F.derivado_em`; ausências aprovadas cruzar dias cobertos com `projecoes_vencidas_qs(mes,ano)`. Competência guardada vai ao DP. Exemplos atuais [nao medido]. app/ponto/registro_batida.py:274,399; app/ponto/services/ausencia.py:276; app/core/models.py:361; app/ponto/models.py:379,469.
**O281.4** — Já faz, intermitente recebe feriados injetados vazios. Sonda `D.filter(horas_extras_100_feriado__gt=0)` em dias de vínculo intermitente pertencentes a `feriados_do_colab(c,i,f)`. Dobra atual [nao medido]. app/ponto/motor_calculo_v2.py:4061,4076; app/core/juizes.py:507.
**FERIADO-DIA-CHAVE** — Já faz desde competência 11. `particionar_ft` usa `resultado.dia_da_jornada`; ambas as contas recebem a mesma partição. RED de teste: 02/11, 21h, 240min => 4h HE100 feriado mesmo com calendário avulso vazio. Sonda cruzar versões `motor` e `oraculo` de `DiaPago` por colaborador/data, comparar `horas_extras_100_feriado`, selecionar períodos cujo dia publicado difere da entrada civil. Arquivo comum O280 `app/ponto/calculador/regras.py:418`. app/ponto/tests/test_feriado_um_juiz.py:1271; app/ponto/services/fechamento.py:1243,1533; app/folha/export.py:446.
**VIGENCIA-SOBREPOSTA-COL515** — 11 dias sobrepostos, 19h–07h contra 10h–22h, ambos inativos, dano zero medido. Sonda por dia `EscalaColaborador.objects.filter(colaborador=c,ativa=False,data_inicio__lte=d,data_fim__gte=d)`, selecionar horários distintos em `tipo_escala`; ativos pelo juiz `vigencias_sobrepostas()`. Decisão absorvida 18/12, preserva histórico. Item 7 do corte 20/11 registrado no BACKLOG; literal correspondente em CORTES [nao verificado]. **Ronald autoriza construir a recusa motivada de reativação conflitante, sim ou não?** app/docs/BACKLOG.md:1275,2278; app/colaboradores/services/vinculo.py:613; app/escala/models.py:1130.
**O179** — Lista ao DP desde 17/12. 09: zero; 10: três dias, duas pessoas com horas e mensal zero, sem TXT vigente. Sonda `F.filter(minutos_previstos__gt=0,horas_trabalhadas=0)` e dias de V com `minutos_realizados>0`; medir minutos, separar cadastro/batida/estrutura. Caso antigo 9.900min previstos×0h trabalhadas; horários [nao verificado]. app/docs/BACKLOG.md:1653; app/ponto/services/espelho.py:854; app/docs/LEIS.md:124.
**E4-CARGA-PARIDADE** — Pousada 15/11. Selo misto com mutante de geradora removida; turno 17/09 19h→18/09 00h ainda aberto às 08h, encerrado às 12h. Sonda comparar `CargaDaJanela([c],i,f).dias_encerrados(c,agora,motivos=True)` com `dias_encerrados(c,i,f,agora=agora,motivos=True)` por dia. app/docs/TICKETS.md:1328; app/ponto/tests/test_e4_carga_paridade.py:130,153.

## Fecho

| BACKLOG | Item | Saída | Motivo | Prova |
|---|---|---|---|---|
| O67 | 1 | FATIA DE O280 | Mesmo juiz de papéis; medir recusas | app/ponto/calculador/dia_e_pares.py:35 |
| O67 | 2 | FATIA DE O71 | Contador existe, aplicação pendente | app/docs/BACKLOG.md:1577 |
| O67 | 3 | JA FAZ | Futuro protegido | app/ponto/status_dia.py:285 |
| O67 | 4 | JA FAZ | Abono limitado ao trabalho | app/ponto/services/dia_pago.py:386 |
| O67 | 5 | JA FAZ | Chip em duas linhas | app/templates/colaboradores/partials/_calendario_grade.html:17 |
| O67b | 6 | JA FAZ | O156 fechada pelo corte posterior | app/docs/BACKLOG.md:1628 |
| O67b | 7 | JA FAZ | Lavra usa dia da jornada | app/ponto/services/fechamento.py:1487 |
| O67b | 8 | JA FAZ | Projeção da saída órfã corrigida | app/ponto/turnos.py:241 |
| O67b | 9 | LISTA AO DP | Rótulo errado, abono zero | app/docs/BACKLOG.md:1572 |
| O70 | a | FECHAR | Peneira zero | app/docs/BACKLOG.md:1576 |
| O70 | b | JA FAZ | Geradoras preenchidas | app/docs/RELATO-ARQUIVO.md:7847 |
| O70 | c | FECHAR | Sem diferença atual medida | app/docs/BACKLOG.md:1576 |
| O70 | d | JA FAZ | Nascimento normal grava geradora | app/ponto/portas/celula.py:365 |
| O70 | e | FECHAR | Pode existir futuro sem vínculo | app/ponto/portas/celula.py:323 |
| O75 | 1 | FATIA DE O280 | Medidor parcial ainda existe | app/ponto/services/diff_frota.py:45 |
| O96 | 1 | ESPERA ! | Cadastro, migration e motor | app/ponto/motor_calculo_v2.py:840 |
| O92 | Calculador | FATIA DE O280 | Alimentação incompleta | app/ponto/calculador/alimentacao.py:642 |
| O92 | Exportação | FECHAR | Custo atual sem medida | app/folha/porta_export.py:594 |
| O92 | PDF | JA FAZ | Lê espelho | app/relatorios/pdf_espelho.py:241 |
| O92 | Ausência | FECHAR | Dano atual sem medida | app/ponto/models.py:905 |
| O92 | Cópia inline | JA FAZ | Aposentada | app/escala/utils.py:2324 |
| O229 | 1 | LISTA AO DP | Nove pessoas medidas | app/docs/BACKLOG.md:1685 |
| O229 | 2 | LISTA AO DP | Nove pessoas medidas | app/docs/BACKLOG.md:1685 |
| O229 | 3 | LISTA AO DP | Um caso | app/docs/BACKLOG.md:1685 |
| O229 | 4 | LISTA AO DP | Portão já enxerga ambas as pontas | app/ponto/services/espelho.py:1353 |
| O229 | 5 | FECHAR | Leitor deduplica | app/ponto/janela_he.py:395 |
| O229 | 6 | LISTA AO DP | Caso isolado | app/docs/BACKLOG.md:1685 |
| O229 | 7 | JA FAZ | Teto estritamente superior | app/ponto/janela_he.py:136 |
| O229 | 8 | FECHAR | Dano isolado sem prova | app/ponto/janela_he.py:390 |
| O229 | 9 | LISTA AO DP | Remanescente sem dez pessoas medidas | app/docs/BACKLOG.md:1685 |
| O281 | 1 | JA FAZ | Corte restringe régua | app/core/regua_cct.py:113 |
| O281 | 2 | FATIA DE O280 | Pausa de par único | app/ponto/motor_calculo_v2.py:3445 |
| O281 | 3 | JA FAZ | Evento e invalidação já existem | app/ponto/registro_batida.py:283 |
| O281 | 4 | JA FAZ | Intermitente sem dobra | app/ponto/motor_calculo_v2.py:4076 |
| FERIADO-DIA-CHAVE | 1 | JA FAZ | Partição compartilhada | app/ponto/services/fechamento.py:1533 |
| VIGENCIA-SOBREPOSTA | 1 | ESPERA PALAVRA | Registro proíbe construir | app/docs/BACKLOG.md:2278 |
| O179 | 1 | LISTA AO DP | Triagem 17/12 já decidiu | app/docs/BACKLOG.md:1653 |
| E4-CARGA-PARIDADE | 1 | JA FAZ | Pousada 15/11 | app/docs/TICKETS.md:1328 |

**Nenhuma obra independente abre.** O280 recebe as pendências compatíveis com suas fatias mediante medida e autorização vigente. As fatias 11 e 12 ainda esperam a palavra do Ronald. app/docs/BACKLOG.md:1785; CLAUDE.md:272.

_2902 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
