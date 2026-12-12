# CODEX-ESTADO

> Ultima resposta processada: **12/12/2026 18:20** · publicado em **12/12/2026 18:22** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 12/12 18:20 · sessao 4f74e520db3f · TRIAGEM-TOPO-1212-1820 · leitura · origem=Code

RESUMO: vermelho | bloqueia 7 | proximo: devolver o aval ao Ronald para correcao | onde: x_aval.txt:1, app/docs/LEIS.md:156

### 1. Estado das quinze obras

As referências a `BACKLOG.md` e `CORTES.md` sem prefixo apontam para os anexos do vivo. As referências com `app/docs/` apontam para a cópia.

- **ORACULO-E6-43-DEFEITOS** — Diverge. Congelada às 16:32 de 11/12, fechada às 16:41 pela aposentadoria do oráculo como critério. A remoção ficou para depois do comboio. BACKLOG.md:2884, BACKLOG.md:2885.
- **CUSTO-DE-COORDENACAO-TURNOS-1012-0235** — Diverge. A 0235 é a sucessora da 2305 e consta aberta. O PROXIMO anexado registra a fatia i7 no ar às 18:39, com o primeiro efeito pendente. BACKLOG.md:2932, BACKLOG.md:2933, x_proximos.txt [nao verificado: numeração do trecho].
- **E4C-F8-FILA-POS-POUSO** — Confere. Pousada, com achado fora do marco e passivo do apply em fila. BACKLOG.md:2466, BACKLOG.md:1344, app/docs/RELATO.md:628.
- **EXPIRACAO-DA-ABERTA-COPIA-ANTIGA** — Confere. Pousada em 07/12, retirada da grade em 11/12. BACKLOG.md:1227, app/docs/RELATO.md:62.
- **CRON-NAO-CABE-SOMBRA-87-MIN** — Diverge. Merge, deploy, install e check registrados, com estado **NO AR SEM EFEITO**. O pronto depende da sombra de 13/12 e da manhã na grade nova. BACKLOG.md:875. [nao verificado]
- **CRON-15-SOMBRA-CABE** — Diverge. O vivo ainda registra a c16 reprovada e a c17 em leitura. A grade mudou para 00:13 e a retirada da marca aguarda o efeito da CRON-NAO-CABE. BACKLOG.md:2417, BACKLOG.md:2420, BACKLOG.md:875, app/config/crons.py:241.
- **CLAUDE-MD-ENXUTO-2** — Diverge. A célula conserva o congelamento antigo. O RELATO registra pouso e deploy em 02/12 e a auditoria posterior registra **NO AR SEM EFEITO**. BACKLOG.md:3308, app/docs/RELATO.md:3875, app/docs/RELATO.md:3465.
- **CODEX-FAZ-TUDO-WRAPPER-2** — Confere. Pousada em 29/11. Recibo de merge e fecho transitivo seguem em obra aberta. BACKLOG.md:2034, BACKLOG.md:2036.
- **GUARDA-10-B** — Confere. No ar, com apply da 10 registrado e hash da 09 preservado. A guarda da cópia contém a 09. BACKLOG.md:2147, CORTES.md:671, app/ponto/services/fechamento.py:39.
- **A-TELA-DO-DIA-LE-UM-JUIZ** — Confere. v18 no ar, com itens 2–7 em fila. O corte do juiz único está registrado. BACKLOG.md:2116, BACKLOG.md:2117, CORTES.md:658.
- **PAR-RELAMPAGO-A-LISTA-DO-ADMIN** — Diverge na atribuição. A rota do estoque foi decidida em `RESPOSTAS-2511-0815` e a liberação do merge veio de `PAR-B3-E-BATERIA-RAIZ-2611`. O pouso e a fila residual estão registrados. BACKLOG.md:2638, BACKLOG.md:2315, app/docs/PROMPTS.md:2940, app/docs/RELATO.md:4374.
- **REG33-COMP08-PELA-L113** — Confere quanto à regra do recálculo. A materialização ainda depende do ato humano e a linha exige o aviso ao DP antes do fechamento da disputa. BACKLOG.md:2138, app/docs/LEIS.md:161, app/docs/RELATO.md:4541.
- **LEI-EXPORTADA-B-2511** — Confere quanto à decisão. Fora da guarda, vale o recálculo genérico, com TXT anterior preservado, DIFF prévio para ato de frota e aviso ao DP. app/docs/PROMPTS.md:2957, app/docs/LEIS.md:161.
- **FERIADO-L097-MOTOR** — Confere. No ar, com prova de frota da 10 incompleta e c2 ainda dependente da FUJ. BACKLOG.md:2319, BACKLOG.md:2320, app/docs/LEIS.md:117.
- **FERIADO-POR-POSTO** — Confere. No ar sem apply, com fatia posterior da borda do feriado registrada. BACKLOG.md:2106, CORTES.md:632, app/docs/RELATO.md:4912.

**LEIS.md:156** trata do caso A9 de pareamento, na L-133. A L-113 está em `app/docs/LEIS.md:160` e o cruzamento com DINHEIRO 2 em `app/docs/LEIS.md:161`. O cruzamento responde à regra do recálculo da 08. O fechamento da disputa e a rota do estoque de pares têm decisões próprias. app/docs/RELATO.md:4541, app/docs/PROMPTS.md:2940.

### 2. Triagem por ID

ID b68aa19a98 | MARCAR | CUSTO-DE-COORDENACAO-TURNOS-1012-0235 | Sessão chama wrapper diretamente | app/docs/PROMPTS.md:3658, app/docs/PROMPTS.md:3660

ID a9e2ccadbd | MARCAR | CUSTO-DE-COORDENACAO-TURNOS-1012-0235 | Corte define autoria e cobertura | app/docs/PROMPTS.md:3658, app/docs/PROMPTS.md:3660

ID 23b439667d | FICA | ORACULO-E6-43-DEFEITOS, efeito financeiro do achado de escala | A aposentadoria supera a pergunta sobre R1. A linha também registra alteração de minutos sem DIFF e reversão, com conclusão [nao verificado] | BACKLOG.md:2884, app/docs/RELATO.md:24

ID 618bb5f2a2 | FICA | ORACULO-E6-43-DEFEITOS, segunda pausa fixa no espelho | Restaurar o leitor do main preservou o valor anterior. A decisão sobre descontar a segunda pausa está [nao verificado] | app/docs/RELATO.md:1122, app/docs/BACKLOG.md:1616

ID faa019a456 | FORA | Despacho de comboio e registro da posição da REGEN-09 | - | app/docs/RELATO.md:90, app/docs/RELATO.md:628, app/docs/BACKLOG.md:1522

ID bdadd1a563 | MARCAR | EXPIRACAO-DA-ABERTA-COPIA-ANTIGA | Ronald liberou e obra pousou | app/docs/PROMPTS.md:3571, app/docs/RELATO.md:62

ID 2ad54897d2 | MARCAR | E4C-F8-FILA-POS-POUSO | RED e sonda comprovados | app/docs/RELATO.md:1798, app/docs/RELATO.md:1814, app/docs/RELATO.md:628

ID 2294030943 | FICA | EXPIRACAO-DA-ABERTA-COPIA-ANTIGA, candidatos e níveis 8h/13h | O corte definiu o juiz e a borda da presença. Férias, afastamentos e níveis foram registrados como achados | app/docs/PROMPTS.md:3566, app/docs/PROMPTS.md:3570

ID 1ee4b20504 | MARCAR | EXPIRACAO-DA-ABERTA-COPIA-ANTIGA | Censo entregue e registrado | app/docs/RELATO.md:161

ID 25a774601f | FORA | Pergunta da OBRA-PRONTA-ACORDA sobre a duração do estado pousada | - | app/docs/RELATO.md:187, app/docs/BACKLOG.md:2422

ID afab0f6439 | MARCAR | CRON-NAO-CABE-SOMBRA-87-MIN | B6 e colisões corrigidos | app/docs/RELATO.md:241, app/docs/RELATO.md:249, BACKLOG.md:875

ID f1d3408f6f | FORA | Cinco perguntas do contrato ACORDA v3 | - | app/docs/RELATO.md:4054, app/docs/RELATO.md:3874

ID 16eb2efd75 | MARCAR | CLAUDE-MD-ENXUTO-2 | Critério substituído e obra pousada | app/docs/PROMPTS.md:3353, app/docs/RELATO.md:3875

ID cad81d2f14 | FICA | CRON-15-SOMBRA-CABE, aceite da grade e alarme da sombra | A grade nova aguarda efeito. O código ainda registra rc 2 como alarme e permite carimbo OK na ausência de erros e divergências | BACKLOG.md:875, BACKLOG.md:2417, bin/sombra.sh:514, bin/sombra.sh:568

ID b45e1cd03d | FICA | CODEX-FAZ-TUDO-WRAPPER-2, fecho transitivo e recibo fora do fluxo de merge | A fila do abridor único mantém as duas questões abertas | BACKLOG.md:2036

ID fa5a5db026 | FICA | FERIADO-L097-MOTOR, FT como única rubrica no TXT | O item 2 foi para INCOMPLETO. A resposta do classificador para esse caso está [nao verificado] | app/docs/RELATO.md:4147, app/docs/BACKLOG.md:1342

ID e163f9a097 | FICA | PAR-RELAMPAGO-A-LISTA-DO-ADMIN, itens 2–4 do opus | O DIFF da comp 11 foi publicado para o pouso. Comentário, lock e reapresentação das duas batidas seguem em fila | app/docs/RELATO.md:4374, BACKLOG.md:2315

ID 3888808b32 | FORA | Medida e decisão de ordem do R1, com menção à equivalência com o oráculo | - | app/docs/RELATO.md:4400

ID 576cc98130 | FORA | Despacho de DIA-DA-BATIDA e O30 com nota de andamento do PAR | - | app/docs/RELATO.md:4401

ID 2bdc9b634a | FORA | Despacho de ABONO, R1 e O30 que cita a vaga do PAR | - | app/docs/RELATO.md:4402

ID 92f79f9bfd | FICA | FERIADO-L097-MOTOR c2 e CRON-15-SOMBRA-CABE, dependências da fila | A linha mistura a pergunta do cron com a c2 e outras obras. A c2 ainda espera a FUJ | app/docs/RELATO.md:4423, BACKLOG.md:2320, BACKLOG.md:2417

ID ee73fc488c | FICA | PAR-RELAMPAGO-A-LISTA-DO-ADMIN, dono da Pauta DP e fallback de dia vivo | O handback deixa as duas perguntas registradas. Resposta específica às duas [nao verificado] | app/docs/RELATO.md:4462

ID 8b8c24ba0a | FICA | A-TELA-DO-DIA-LE-UM-JUIZ, contagem de protestos | A fila v18 ainda registra trava por dia e mudança de sentido no dry-run | BACKLOG.md:2117

ID 97cf488b23 | MARCAR | GUARDA-10-B | Vigia ficou só no dry | app/docs/RELATO.md:4538, app/ponto/management/commands/recalcular_fechamento.py:102, BACKLOG.md:2147

ID 450d9665da | FICA | REG33-COMP08-PELA-L113, disputa #5910 e data da saída | O fechamento humano dispara materialização na 08 exportada. Aviso ao DP e confirmação da data da saída [nao verificado] | app/docs/RELATO.md:4541, app/chamados/signals.py:127

ID 5b4efaa088 | FICA | LEI-EXPORTADA-B-2511 e REG33, aviso ao DP da 08 | A regra está escrita. A mesma linha mantém o censo do aviso em curso, com conclusão [nao verificado] | app/docs/LEIS.md:161, BACKLOG.md:2138

ID f20661d8f8 | FICA | A-TELA-DO-DIA-LE-UM-JUIZ e CADEIA-DO-CONTRATO-20, dependências de TIPO e LASTRO | A linha mistura a espera histórica da A-TELA com passos próprios da cadeia | app/docs/RELATO.md:4603, app/docs/BACKLOG.md:2101

ID 79ba0b27ec | FICA | A-TELA-DO-DIA-LE-UM-JUIZ v2c e PONTA, resíduos da revisão | A revisão tem resposta registrada. A mesma linha trata da PONTA, cuja fila ainda inclui folga com batida | app/docs/RELATO.md:4672, app/docs/BACKLOG.md:2225

ID ca66ab727d | FICA | A-TELA-DO-DIA-LE-UM-JUIZ e PONTA, folga com batida | A pergunta própria de sem par pousou. O contraexemplo da PONTA segue na fila | BACKLOG.md:2261, app/docs/BACKLOG.md:2225

ID 1114d8b586 | FICA | A-TELA-DO-DIA-LE-UM-JUIZ v2c, retenção do intermitente | O veto à reabertura foi explicado e a pergunta própria pousou. A linha também carrega a pendência dos 21 dias | app/docs/RELATO.md:4677, BACKLOG.md:2261, app/docs/RELATO.md:4729

ID 41a2dca3af | FICA | A-TELA-DO-DIA-LE-UM-JUIZ, slots do intermitente em dia sem trabalho | Cobrar I3/I4, liberar a retenção ou encaminhar como cadastro segue [nao verificado] | app/docs/RELATO.md:4729

ID 9d20378a1a | FORA | Entrega do VIGIA-DO-TMUX, com menção à marca CRON-15 | - | app/docs/RELATO.md:4831, CORTES.md:656

ID 2128c30c97 | FICA | FERIADO-POR-POSTO, tratamento dos 25 vínculos existentes | A medição resolveu o gatilho NAO_ADMIN. O tratamento dos vínculos gravados ficou para a lista do admin, com conclusão [nao verificado] | app/docs/RELATO.md:5092, app/escala/models.py:919

ID 2e9860e31a | FICA | FERIADO-POR-POSTO, criação de trecho retroativo e ramo existente do vínculo | O corte resolveu os dois defaults de nascimento. A linha também registra copiadores fora do juiz, e o trecho retroativo ainda copia a chave | app/docs/RELATO.md:5101, app/docs/BACKLOG.md:737, app/colaboradores/services/vinculo.py:979

ID 5ee5b5a27c | MARCAR | FERIADO-POR-POSTO | Achado 31 decidido e entregue | app/docs/RELATO.md:5101, app/docs/RELATO.md:4912, app/escala/models.py:905

ID ca4e11049b | MARCAR | FERIADO-POR-POSTO | Lista saiu do portão | app/docs/RELATO.md:4915, app/docs/PROMPTS.md:2784

ID 31ab3042cc | FICA | FERIADO-POR-POSTO A5, apply e invalidação em exportada, com CADEIA-DO-CONTRATO-20 | O pouso registrado foi sem apply. A linha também carrega a invalidação de `previsto_em` e a cadeia aberta | app/docs/RELATO.md:5149, app/docs/RELATO.md:4912, app/docs/BACKLOG.md:2448, app/docs/BACKLOG.md:2101

ID 148872a902 | FORA | Auditoria do PRONTO da E4C-F5 | - | app/docs/RELATO.md:5264

ID 365ca4a49a | MARCAR | FERIADO-POR-POSTO | R7 e C2/A3 respondidos | app/docs/PROMPTS.md:2654

### 3. Travas que uma marca pode afetar

- **450d9665da** é a trava operacional mais direta. Preserva o aviso ao DP antes do ato humano de fechar a disputa #5910. O fechamento chama a retomada das regularizações após o commit e o RELATO associa esse ato à mudança no FM exportado da 08. **5b4efaa088** conserva a pendência do aviso. app/docs/RELATO.md:4541, app/chamados/signals.py:127, BACKLOG.md:2138.
- **618bb5f2a2** e **23b439667d** preservam a questão de escala e o achado financeiro, respectivamente. **2128c30c97**, **2e9860e31a** e **31ab3042cc** preservam o tratamento de vínculos existentes, os caminhos de criação de vínculo e o apply com efeito em competência. **41a2dca3af** preserva a decisão sobre a retenção do intermitente. app/docs/RELATO.md:1122, app/docs/RELATO.md:24, app/docs/RELATO.md:5092, app/colaboradores/services/vinculo.py:979, app/docs/RELATO.md:5149, app/docs/RELATO.md:4729.
- **e163f9a097** registra B3 e exigência de decisão do Ronald. A liberação encontrada valeu para aquele pouso com o pacote FOCO-COMP11. **97cf488b23**, **bdadd1a563** e **ca4e11049b** apontam para travas históricas com liberação ou mudança de condição documentada. app/docs/RELATO.md:4380, app/docs/RELATO.md:4538, app/docs/PROMPTS.md:3571, app/docs/RELATO.md:4915.
- O código de despacho ignora linha com `RESPONDIDA por` em qualquer posição. O leitor do B3 procura a marca no início, exige reconhecer a pergunta, verifica se há outra pergunta aberta e exige aprovação posterior para a árvore. Uma marca no fim pode afetar o despacho sem produzir a resposta que o B3 lê. Trava armada ou efeito automático por ID em produção [nao verificado]. bin/hook_stop_fila1.py:1763, bin/disjuntor.py:1086, bin/disjuntor.py:1187, bin/disjuntor.py:1979.

### 4. Decisão sobre o aval

**O aval inteiro volta ao Ronald.** São sete divergências de premissa: seis nas obras acima e uma no endereço da lei. O próprio aval manda voltar ao chat quando a conferência diverge. Os IDs `MARCAR` indicam elegibilidade para um aval corrigido. x_aval.txt:1, BACKLOG.md:2884, BACKLOG.md:2933, BACKLOG.md:875, BACKLOG.md:2417, app/docs/RELATO.md:3875, app/docs/PROMPTS.md:2940, app/docs/LEIS.md:156.

Os IDs `FICA` aplicam a ressalva que já existe no aval para perguntas ainda úteis a uma fatia aberta. Eles ficam sem marca mesmo após a correção das sete divergências. x_aval.txt:1.

## 12/12 18:19 · sessao 67a60c5e5f2e · INTERVALO-ABAIXO-DO-MINIMO-1112-0912 · leitura · origem=Code

RESUMO: bloqueia 2 | proximo: REDUZIR ESCOPO, fechar a forma do HPD no cadastro e restaurar o leitor de dia da base | onde: app/escala/models.py:890

**DECIDIDO PELA LEI — PARADA 3, LEI-AKITA 1, 2, 6 e 9 | contestável.** Dos três bloqueios da c33, dois são regressões do diff. O conflito de chaves é reproduzível no `save()` direto em Python, sem produtor identificado nas portas de produção lidas. A mudança de trabalho para folga altera um leitor operacional. A escrita parcial já podia separar o modo calculado do modo gravado na base e fica fora da garantia desta guarda. O aval vigente pede a trava no cadastro e uma lista para o DP. `CLAUDE.md:11` · `CLAUDE.md:24` · `CLAUDE.md:31` · `CLAUDE.md:193` · `x_aval_1615.txt:1` · `x_laudo_c33.md:9` · `x_laudo_c33.md:11` · `x_laudo_c33.md:13`

## 1. Os três bloqueios

| Bloqueio | Classificação e conferência |
|---|---|
| **1. `'0'` com 60 e `0` com 59 no mesmo mapa** | **Criado pelo diff.** A base percorria os dois pares explícitos e recusava o de 59. A c33 aceita as duas chaves na validação de forma, pula os dois pares no percurso de até 360 minutos e, no percurso longo, lê apenas `'0'`, que tem precedência sobre `0`. Na serialização, as duas chaves viram o mesmo nome JSON. O laudo reproduziu em memória a sobra do valor de 59 na ordem dada. A gravação desse exemplo no PostgreSQL está [nao verificado]. `x_diff_base_c33.patch:1` · `app/escala/models.py:224` · `app/escala/models.py:609` · `app/escala/models.py:630` · `app/escala/models.py:725` · `x_laudo_c33.md:9` |
| **2. `save(update_fields=['horarios_por_dia'])`** | **Defeito de escrita parcial preexistente, exposto pelo novo contrato.** A base já derivava `intervalo_modo`, chamava `full_clean()` e repassava `update_fields` ao ORM. No exemplo, remover o único par faz a instância validar em `duracao`, com 60, enquanto o banco conserva `fixo`. A base também podia gravar essa combinação e, ao relê-la, pulava o piso do HPD sem par e do padrão fixo sem janela. A c33 passa a ler zero no modo `fixo` e acusa a linha no quadro. O mecanismo é antigo. A divergência entre o aceite da escrita e a nova guarda na releitura é o que a c33 expõe. `x_diff_base_c33.patch:1` · `app/escala/models.py:234` · `app/escala/models.py:816` · `app/ponto/juiz_batida.py:149` · `app/relatorios/pendencias.py:135` · `x_laudo_c33.md:11` |
| **3. `{'0': None}` em personalizada** | **Criado pelo diff e fora da mudança autorizada.** Na base, **segunda é dia de trabalho (`True`)**, porque `'0'` está presente. Na c33, o valor nulo vira `False` no leitor de dia. `marcos_do_dia()` continua usando as pontas do padrão, com a pausa conforme o modo. A forma do HPD já era inválida para gravação. A menor mudança é restaurar `return str(data.weekday()) in m` no leitor operacional e resolver a chave inteira só na guarda de cadastro. O teste atual prova a recusa do `clean()`, mas falta provar o `True` na leitura do legado. `x_diff_base_c33.patch:1` · `app/escala/models.py:338` · `app/escala/models.py:732` · `app/escala/models.py:890` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:259` · `x_aval_1615.txt:1` |

**Portas de produção lidas**

- **Wizard e Admin.** Nenhum produz a mistura do bloqueio 1. O wizard serializa um objeto JSON e o servidor usa `json.loads`. O Admin recebe o `JSONField` pelo `ModelForm`. Os dois fazem gravação completa. Um POST com valor interno `null` pode entregar a entrada inválida do bloqueio 3 à validação. A UI normal do wizard monta um objeto com `hi` e `hf`, e o modelo recusa o valor nulo antes de gravar. Ocorrência real de POST [nao verificado]. `app/templates/escala/wizard_tipo_escala.html:444` · `app/escala/views_wizard.py:53` · `app/escala/views_wizard.py:108` · `app/escala/services/cadastro_tipo.py:309` · `app/escala/admin.py:8` · `app/escala/admin.py:24` · `app/escala/services/cadastro_tipo.py:376` · `app/escala/models.py:732`
- **Derivação, cópia e comandos.** `ajustar_escalas_auto` recarrega o original do banco, ajusta pontas, duração ou folga e faz `save()` completo. Pode carregar um `null` legado para a validação, que o recusa. A cópia do Plano cria sem HPD. O único `save(update_fields=...)` de `TipoEscala` encontrado fora de teste é `reclassificar_base`, para **`['tipo_base']`**, chamado por `diff_reclassificar_partido`. O comando reverte no ensaio e pode gravar com `--aplicar`. O chamador que grava **`['horarios_por_dia']`** está em teste. Nenhuma dessas portas produz os contraexemplos 1 ou 2, nem grava o nulo do 3. `app/core/portas.py:477` · `app/escala/services/cadastro_tipo.py:136` · `app/escala/services/cadastro_tipo.py:391` · `app/escala/services/cadastro_tipo.py:425` · `app/escala/services/escala_auto_executor.py:61` · `app/escala/management/commands/ajustar_escalas_auto.py:95` · `app/ponto/management/commands/diff_reclassificar_partido.py:255` · `app/ponto/management/commands/diff_reclassificar_partido.py:274` · `app/escala/tests/test_grade_personalizada.py:29`
- **Importação e estoque.** O endpoint AEJ retorna 410. O importador desativado criava tipos sem HPD. A view menciona sincronização externa pelo banco, cujo conteúdo está [nao verificado]. A sonda conta 407 tipos, com 304 HPDs `None`, 55 `{}` e 48 mapas. Ela não abre os valores internos dos mapas. A presença de `{'0': None}` está [nao verificado]. Se existir, o vínculo sem célula gravada pode ler a previsão alterada, assim como o propositor. Uma célula existente fornece primeiro seu `trabalha` gravado. `app/ponto/views.py:58` · `app/ponto/legacy/aej_importer.py.disabled:94` · `x_sonda_prod_1606.txt:2` · `app/escala/models.py:1124` · `app/escala/models.py:1354` · `app/escala/models.py:1401` · `app/escala/services/propositor.py:225`

**A chave deve ser decidida na fronteira de validação do HPD de `TipoEscala`.** Num objeto que voltou do `JSONField`, as chaves são texto. O inteiro existe no dicionário Python antes da gravação. Na passagem que já lê a forma do HPD, identifique uma vez cada dia canônico de `'0'` a `'6'`. Para manter o aceite de um inteiro isolado no `save()` direto, trate-o como o mesmo dia textual e recuse a colisão nas duas ordens, antes de escolher a pausa. A guarda usa essa seleção. A leitura operacional conserva a presença da chave textual, inclusive no legado nulo. Esse encaixe é técnico e evita decidir a forma em cada consumidor. `app/escala/models.py:203` · `app/escala/models.py:224` · `app/escala/models.py:717` · `x_laudo_c33.md:3` · `x_laudo_c33.md:9` · `app/docs/LEIS.md:59` · `app/docs/LEIS.md:60` · `.claude/skills/paradas-e-avais/SKILL.md:40`

## 2. Por que o laço reabre e o que sai

A série começou na fábrica, passou pelo relatório e voltou ao modelo. Nas últimas voltas, o alerta migrou da forma do HPD e da geometria para a faixa de 15, o modo no Admin e a seleção de dias. Na c32 → c33, o caminho de `onde` continua `app/escala/models.py` e os bloqueios sobem de dois para três. O motivo técnico é que a guarda passou a usar o leitor de dia operacional. Ajustar esse leitor para alcançar a chave inteira na gravação mudou também a previsão do legado já gravado. `x_serie_verificadores.txt:1` · `x_serie_verificadores.txt:11` · `x_serie_verificadores.txt:16` · `x_serie_verificadores.txt:19` · `x_serie_verificadores.txt:20` · `x_serie_verificadores.txt:21` · `x_serie_verificadores.txt:22` · `CLAUDE.md:193` · `app/escala/models.py:618` · `app/escala/models.py:890`

**MENOS-E-MAIS** dá o tamanho funcional: trava na origem e aviso simples, com o cálculo como estava. O cabeçalho literal **ENTRADA-DE-OBRA** no `CLAUDE.md` está [nao verificado]. A regra escrita de entrada é por classe e padrão. Aqui a classe é cadastro de jornada longa com pausa insuficiente. A sonda justifica uma lista de conferência, com a 157 nomeada no aval, e não demonstra uma obra de saneamento de HPD. `x_aval_menos_e_mais.txt:1` · `x_aval_1615.txt:1` · `CLAUDE.md:61` · `CLAUDE.md:153` · `app/docs/CORTES.md:462` · `app/docs/CORTES.md:628` · `x_sonda_prod_1606.txt:2`

Podem sair a alteração do leitor operacional, a troca da chamada do O62 e a extração de `_intervalo_do_template` com seu registro de composição. Basta pedir **explicitamente** a leitura de cadastro ao próprio `intervalo_cadastrado`, preservando o significado das chamadas históricas com e sem data. Pode sair também o seletor `incluir_padrao` usado pelo validador privado, se sua prova passar pelo `clean()` ou `save()`. Mantenha as asserções de valor e fonte do O62 e o erro isolado por tipo no GET. A investigação geral de CSV e folgas legadas fica na fila. `app/ponto/juiz_batida.py:136` · `app/ponto/juiz_batida.py:161` · `app/ponto/juiz_batida.py:421` · `app/core/tests/test_medida_turno_do_par.py:145` · `app/escala/models.py:596` · `app/escala/models.py:714` · `app/escala/tests/test_w6x1_horario_por_dia.py:43` · `app/ponto/tests/test_o62_pausa_sem_marco_no_dia.py:157` · `x_contrato_laco_c30.md:24`

## 3. Contrato final da próxima volta

**Entregas e alcance.** `app/escala/models.py`, `app/escala/admin.py` e `app/ponto/juiz_batida.py` fecham a escrita completa pelo wizard, Admin, criação e derivação. Jornada cadastrada **acima de 360 minutos brutos** com pausa **abaixo de 60** e sem a flag de indenização recusa com motivo e sem gravar. O padrão entra onde fornece a jornada prevista. O HPD fornece a jornada e a pausa do próprio dia. Em 12x36 e 24x48, qualquer weekday pode receber plantão. Preserve também a recusa da base para um HPD longo com **par explícito** abaixo do piso em folga nominal, observada a dispensa do aval. O Admin pode cadastrar esse par e a troca de plantão pode usar seus marcos. Até 360 minutos, preserve as respostas da base, inclusive o HPD de 5 h com par curto em folga e o fixo de 5 h sem par. Preserve a validação dos dois pares escalares que passam a ser somados. `x_aval_1615.txt:1` · `x_aval_desenho_1225.txt:1` · `x_contrato_laco_c30.md:17` · `x_decisao_laco_c31b.md:15` · `x_diff_base_c33.patch:1` · `app/escala/models.py:17` · `app/escala/models.py:699` · `app/escala/models.py:848` · `app/ponto/portas/celula.py:810` · `app/ponto/management/commands/gerar_celulas.py:88`

**Lista DP.** `app/escala/views.py`, `app/relatorios/pendencias.py` e `app/templates/escala/tipos_lista.html` projetam a mesma resposta de piso 60, usando o modo gravado e uma linha por tipo com vínculo vigente hoje. Início e fim são inclusivos. Informe código e motivo do HPD ilegível sem perder as demais linhas. A 157 do teste é sintética, em `fixo`, zero, flag desligada e dois vínculos. O aval nomeia a 157. A equivalência com o rótulo `590` da sonda está [nao verificado]. `app/escala/views.py:121` · `app/escala/alimentacao.py:227` · `app/relatorios/pendencias.py:135` · `app/templates/escala/tipos_lista.html:30` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:173` · `x_aval_1615.txt:1` · `x_sonda_prod_1606.txt:33`

**Fora do alcance da guarda nova.** Escrita parcial dos insumos de intervalo, `QuerySet.update`, `bulk_create`, SQL e sincronização externa. Também ficam fora o dia real criado por troca, convocação ou edição de célula, a fase do vínculo e a reclassificação da previsão operacional. Mapa ambíguo e valor interno nulo recebem erro de **forma** na gravação, antes do piso. Chave textual não canônica como `'00'` e personalizada vazia ficam fora da seleção nova de dias e seguem na fila de qualidade. O lote sintético dos testes serve para montar estoque legado. `app/escala/models.py:717` · `app/escala/models.py:822` · `app/escala/services/cadastro_tipo.py:136` · `app/ponto/portas/celula.py:711` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:149` · `x_contrato_laco_c30.md:24` · `CLAUDE.md:171`

**Tamanho proposto.** Dezenas de linhas de produção no delta sobre a c33, com saldo menor que o diff atual. Para o patch final contra a base, a estimativa é **100–160 linhas novas de produção** nos seis arquivos acima, mais a linha de inventário se a data fixa continuar necessária. Parametrize os testes nos módulos existentes. É uma meta de revisão. A contagem do patch futuro está [nao verificado]. `x_diff_base_c33.patch:1` · `app/core/datas_cravadas.py:39` · `app/docs/CORTES.md:630` · `x_aval_menos_e_mais.txt:1`

| Aceite | Resposta da regra e mutante que deve morrer |
|---|---|
| **`test_save_piso60_padrao_e_hpd_fixo_0_59_60`**, **`test_save_turno_de_361_minutos_exige_60`** e **`test_save_dispensa_piso60_no_hpd_indenizavel_de_sabado_e_domingo`** | Padrão e HPD recusam 0/59 e gravam 60. Em 360, 14 recusa e 15 aceita. Em 361, 59 recusa e 60 aceita. Flag ligada aceita 59 no sábado e domingo. Mutantes: aceitar 59, pular 361 ou dispensar só em dia útil. `app/escala/tests/test_intervalo_piso_art71_cadastro.py:55` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:116` · `app/escala/tests/test_hpd_art71.py:117` |
| **`test_save_recusa_colisao_hpd_antes_do_json`**, **`test_save_recusa_hpd_personalizado_com_chave_inteira_abaixo_do_piso`** e **`test_leitura_do_hpd_nulo_preserva_dia_previsto`** | Colisão nas duas ordens recusa sem gravar. Inteiro isolado na segunda **e no sábado** recusa 59 e grava 60, relendo chave textual. Legado `{'0': None}` dá `True` na segunda e recusa no `clean()`. Mutantes: escolher um lado da colisão, cobrir inteiro só na segunda ou testar valor em vez de presença no leitor. `app/escala/tests/test_intervalo_piso_art71_cadastro.py:92` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:259` · `x_laudo_c33.md:9` · `x_laudo_c33.md:13` |
| **`test_save_preserva_piso15_do_hpd_em_folga_e_aceita_hpd_fixo_sem_par`**, **`test_hpd_longo_com_par_em_folga_preserva_recusa`**, **`test_save_recusa_hpd_falso_que_nao_e_mapa_e_aceita_hpd_ausente`** e **`test_save_valida_a_geometria_dos_dois_pares`** | Preservar os casos de 15 e o par explícito longo de 59 em folga. `[]`, `False`, `0` e `''` recusam, `None` e `{}` passam. Dois pares de 30 separados ou contíguos na virada passam. Sobreposição e segundo par fora do turno recusam. Mutantes: pular a folga declarada, retornar por falsidade ou ignorar o segundo par. `app/escala/tests/test_hpd_art71.py:91` · `app/escala/tests/test_hpd_art71.py:150` · `app/escala/tests/test_hpd_art71.py:195` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:151` · `x_diff_base_c33.patch:1` |
| **`test_post_admin_hpd_59_mostra_motivo_e_hpd_60_salva`**, **`test_dp_ve_o_quadro_e_uma_linha_157_de_0_para_60`** e provas do GET | Admin devolve erro de formulário para 59 e para fixo sem par com duração zero. Com 60, grava `fixo`. GET prova uma 157, início e fim inclusivos, erros de HPD isolados e supervisor sem quadro. Mutantes: retirar derivação do Admin, duplicar por vínculo ou tornar a vigência exclusiva em qualquer ponta. Preservar número e fonte nas duas provas históricas do juiz. `app/escala/tests/test_intervalo_piso_art71_cadastro.py:221` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:173` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:184` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:188` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:202` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:265` · `app/ponto/tests/test_o62_pausa_sem_marco_no_dia.py:157` · `app/ponto/tests/test_o62_pausa_sem_marco_no_dia.py:231` |

**Fecho e fila.** Code confere a triagem antes de abrir a volta. Registrar REDs por caso contra c30, c31b e c33, GREEN e mutantes identificados. Conferir a reposição exata das fixtures da c14, rodar a suíte inteira e colher Opus final novo sobre a mesma árvore, com o escalonamento do item 5(d) pelas voltas já registradas. O laudo registra 147 testes do recorte, com M1–M3 mortos. A suíte inteira, os REDs individuais anteriores, a reposição exata das fixtures e o Opus final estão [nao verificado]. `CLAUDE.md:193` · `.claude/skills/cura-e-selos/SKILL.md:35` · `x_decisao_laco_c31b.md:51` · `x_aval_desenho_1225.txt:1` · `x_red_recorte.txt:1` · `x_laudo_c33.md:32`

- **SDF automático** vai para `SDF-CADASTRO`, pois depende de cadastro nomeado e leitor. **Mínimos por CCT e a primeira linha da regra na ABRANGÊNCIA** vão para `CCT-CADASTRO-CONTRATO-1112-0915`. A sonda mostra `campos_sdf: []`. Pautas, reacendimento, fecho local e fábrica foram retirados pelo corte. `x_contrato_laco_c30.md:9` · `x_contrato_laco_c30.md:23` · `x_sonda_prod_1606.txt:40` · `app/docs/BACKLOG.md:1745` · `app/docs/BACKLOG.md:1835` · `x_aval_1615.txt:1`
- **Escrita parcial e qualidade do estoque** ficam na fila: coerência de gravação parcial do HPD e modo, `'00'`, personalizada vazia, CSVs e folgas legados, meio par, agregação de erros, geometria de legado no quadro e ampliação da faixa de 15. São problemas de persistência ou diagnóstico fora da trava aprovada. Correção do estoque pelo DP segue pela porta existente e com os avais exigíveis. `app/escala/models.py:822` · `x_contrato_laco_c30.md:24` · `x_decisao_laco_c31b.md:56` · `CLAUDE.md:171` · `app/docs/LEIS.md:122`

## 4. Pergunta de lei

**Nenhuma aberta para esta volta.** As candidatas lidas delimitam o que cada uma responde. `CLAUDE.md:174` · `CLAUDE.md:180` · `app/docs/LEIS.md:138`

- **L-001, L-002, L-007, L-123 e W12X36-HPD** dão a origem, o escritor, a fonte única e a precedência do horário do dia. A representação da chave e o encaixe do Admin são decisões técnicas pela PARADA 5. Esses textos não definem a atualização parcial do ORM. `app/docs/LEIS.md:59` · `app/docs/LEIS.md:60` · `app/docs/LEIS.md:65` · `app/docs/LEIS.md:144` · `app/docs/CORTES.md:352` · `.claude/skills/paradas-e-avais/SKILL.md:40`
- **L-004, L-020, L-061, L-092 e L-099** protegem o escopo, a célula gravada, a leitura pela ata, a competência exportada e a separação entre código e dado. Elas não definem o significado de um HPD nulo. A preservação de `True` decorre da resposta comprovada da base e do limite do aval de cadastro. `app/docs/LEIS.md:62` · `app/docs/LEIS.md:71` · `app/docs/LEIS.md:95` · `app/docs/LEIS.md:125` · `app/docs/LEIS.md:122` · `x_diff_base_c33.patch:1` · `x_aval_1615.txt:1`
- **L-031 e L-032** dão a autoridade da indenização e do intervalo cadastrado. O aval dá a dispensa do piso de 60. Esses textos não identificam um SDF sem cadastro, não fixam o mínimo por CCT e não resolvem o gatilho bruto ou líquido na **apuração** do RAMO2-B. Para esta guarda, o contrato conserva as pontas brutas de cadastro e escreve as respostas de aceite pela L-110. `app/docs/LEIS.md:79` · `app/docs/LEIS.md:80` · `app/docs/LEIS.md:136` · `app/docs/RELATO.md:4318` · `app/docs/BACKLOG.md:1835` · `x_aval_1615.txt:1` · `x_decisao_laco_c31b.md:64`

A conclusão é de leitura estática. A identidade integral da cópia com o hash informado, a execução independente dos testes e a ocorrência dos três contraexemplos em produção estão [nao verificado]. `x_laudo_c33.md:5` · `x_sonda_prod_1606.txt:2` [nao verificado]

## 12/12 18:15 · sessao 0d1dfa9383ba · PAR-PELO-TURNO · verificador · origem=Code

RESUMO: bloqueia 3 | proximo: voltar ao chat com a medida de 08/10, corrigir o escopo e a atribuição da Pauta e publicar o impacto no RELATO | onde: app/pautas/management/commands/pauta_pago_x_devido_exportada.py:130

## BLOQUEIO

1. **A exceção da Pauta da 09 foi aplicada ao comando genérico.** O comando aceita qualquer mês e ano com TXT vigente e sempre força a v6 para o devido novo. A chamada já documentada para a 08 pode, portanto, publicar HE pela fórmula nova fora do horizonte. Na sombra, forçar v6 moveu **+1,39 h de HE na 08** e **+8,19 h na 10**. Esses deltas são da simulação. A publicação de Pauta para esses colaboradores está [nao verificado]. `x_aval_1530.txt:1` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:22` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:74` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:118` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:130` · `x_medida.txt:6` · `x_medida.txt:17`
2. **A parcela “cura” pode incorporar uma mudança de fato entre as duas leituras.** `_medir` compartilha `agora`, mas executa dois fechamentos que consultam as batidas separadamente, sem uma fotografia comum dos insumos. Se um terceiro par de 60 min entrar entre as duas consultas de uma jornada de `240 + 240`, com previsto de 120 e sem outros ajustes, o antigo lê 240 min de HE e o novo lê 420. A Pauta atribui 180 min à cura, embora, sobre os fatos atualizados, a diferença entre fórmulas seja 120 min. A trava posterior confere o hash do mensal gravado. Ocorrência dessa corrida na sombra ou em produção [nao verificado]. `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:115` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:130` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:137` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:207` · `app/ponto/services/fechamento.py:857` · `app/ponto/motor_calculo_v2.py:3330` · `app/ponto/motor_calculo_v2.py:3348`
3. **A medida existe no anexo. A condição de pouso segue aberta.** Pela versão declarada, a sombra voltou com delta mensal zero de 08 a 12. Forçando a fórmula nova, houve movimento na 08, na 09 e na 10. Na 09 foram três colaboradores e **+18,03 h de HE**, com rubricas discriminadas. Na 11 foram zero diferenças em 629 registros. O aval manda voltar ao chat diante do efeito medido fora de 09/11. A publicação dessa medida nominal por rubrica no `RELATO` e uma decisão posterior sobre 08/10 estão [nao verificado]. `x_aval_1505.txt:1` · `x_aval_1530.txt:1` · `x_medida.txt:5` · `x_medida.txt:6` · `x_medida.txt:10` · `x_medida.txt:11` · `x_medida.txt:12` · `x_medida.txt:13` · `x_medida.txt:14` · `x_medida.txt:16` · `x_medida.txt:17` · `x_medida.txt:22` · `x_medida.txt:23` · `x_medida.txt:25` [nao verificado]

## 1. Cláusulas dos avais

| Cláusula | Veredito |
|---|---|
| **1505 — adendo à PAR, V3-HE-ÂNCORA e L-085** | **Entregue no motor.** Usa os pares já julgados pelo percurso mensal e consome o previsto em ordem de entrada. A preservação dos casos 7, 10 e 14 e dos nove controles no hash final está [nao verificado]. `x_aval_1505.txt:1` · `app/docs/RELATO-ARQUIVO.md:48142` · `app/docs/LEIS.md:117` · `app/ponto/motor_calculo_v2.py:2810` · `app/ponto/motor_calculo_v2.py:2910` · `app/ponto/motor_calculo_v2.py:3348` |
| **1505 — restringir a 12x36 e provar Plantão e Intermitente** | **Entregue.** O ramo exige a classe efetiva e o ciclo cadastrado. Há controles de Plantão, Intermitente e geometria 12x36 com ciclo 6x1. `app/ponto/motor_calculo_v2.py:2796` · `app/ponto/tests/test_he_12x36_por_jornada.py:177` · `app/ponto/tests/test_he_12x36_por_jornada.py:187` · `app/ponto/tests/test_he_12x36_por_jornada.py:194` |
| **1505 — guarda da 09, gravado intocado, Pauta com `calcular_devido=True`** | **Entregue quanto à leitura e à proteção do gravado. Parcial quanto à Pauta**, pelo alcance e pela atribuição descritos acima. `app/ponto/services/fechamento.py:39` · `app/ponto/services/fechamento.py:761` · `app/ponto/services/fechamento.py:780` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:130` · `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:418` |
| **1505 — impacto por colaborador e rubrica na 09/11, escrito no RELATO antes do pouso** | **Parcial.** Medição mensal anexada, com a função real segundo o relato da sonda. Publicação no `RELATO` [nao verificado]. `x_aval_1505.txt:1` · `x_leitura_impacto.md:5` · `x_medida.txt:11` · `x_medida.txt:23` | [nao verificado]
| **1505 — preservar as demais regras e sem SKIP** | **Parcial.** O diff mantém as portas de janela, C9, folga e dobra e adiciona controles. A Pauta genérica ganhou um alcance além da exceção. O recorte e o resultado da volta são de versões anteriores ao hash pedido. `app/ponto/motor_calculo_v2.py:2922` · `app/ponto/motor_calculo_v2.py:2930` · `app/ponto/motor_calculo_v2.py:3228` · `app/ponto/motor_calculo_v2.py:3298` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:130` · `x_recorte_he_c3.txt:1` · `x_volta_he_c4.txt:1` |
| **1530 — v6 em `REGRA_VERSOES` a partir de 2026-11, passado inclusive com fato novo** | **Entregue no fluxo normal.** A seleção pela competência vale também no recálculo por evento. **Parcial no conjunto**, pela v6 forçada na Pauta genérica. `app/ponto/services/cartorio.py:163` · `app/ponto/services/cartorio.py:286` · `app/ponto/services/fechamento.py:2203` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:132` |
| **1530 — devido da 09 em memória, atribuição por rubrica e volta ao chat se houver efeito fora** | **Parcial.** A Pauta calcula `novo − antigo`, `antigo − pago` e `novo − pago`, inclusive quando as parcelas se anulam. Falta garantir os mesmos fatos para atribuir a diferença. A medida forçada acionou a volta ao chat. Decisão posterior [nao verificado]. `x_aval_1530.txt:1` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:130` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:137` · `x_medida.txt:6` · `x_medida.txt:17` |
| **Ambos — conferência prévia, divergência ao chat e andamento da fila** | **Entregue como anexo** a conferência contra a PAR e as leis. Horário efetivo da execução, eventual retorno anterior ao chat e andamento operacional da fila [nao verificado]. `x_aval_1505.txt:1` · `x_aval_1530.txt:1` · `x_conferencia.md:1` · `app/docs/LEIS.md:145` |

## 2. Contas por jornada

Na v6, para uma jornada com previsto positivo, o limite é `P + min(pausa suprimida, pausa já abatida no previsto)`. A tolerância incide sobre o excesso total. Passado o limiar, o motor publica o excesso integral, consome o limite em ordem de entrada e usa uma faixa de 120 min de HE50 para todo o grupo. Um único par elegível usa a conta avulsa, que dá o mesmo resultado. Antes da v6, cada par comum aplica seu próprio limite e sua própria tolerância. `app/ponto/motor_calculo_v2.py:2098` · `app/ponto/motor_calculo_v2.py:3330` · `app/ponto/motor_calculo_v2.py:3348` · `app/ponto/motor_calculo_v2.py:3365`

| Caso | Conta pela regra e comparação com o código |
|---|---|
| **Dois pares comuns** | `240 + 240 − 120 = 360 min`. Saem `120 HE50` no primeiro e `240 HE100` na cauda. Antes eram `120 + 120 = 240 min`. Com um dia trabalhado e um repouso no recorte, `360/60 ÷ 1 × 1 = 6 h` de reflexo. `app/ponto/tests/test_he_12x36_por_jornada.py:58` · `app/ponto/motor_calculo_v2.py:3099` · `app/ponto/motor_calculo_v2.py:3348` |
| **Três pares comuns da mesma jornada** | `240 + 240 + 240 − 120 = 600 min`. Saem `120 HE50`, `240 HE100` e `240 HE100`. Antes seriam `3 × 120 = 360 min`. O laço percorre todos os pares do grupo. Exercício dessa conta em Django no material fornecido [nao verificado]. `app/ponto/motor_calculo_v2.py:3321` · `app/ponto/motor_calculo_v2.py:3348` · `app/ponto/motor_calculo_v2.py:3368` |
| **Par aberto** | Um fechado de 240 seguido de um aberto, com `P=120`, dá `120 + 0 = 120 min` de HE. O aberto puro dá zero. Se o juiz recuperar um trecho fechado do aberto pela porta R3, essa porta aproveita trabalhado e base registrada. Ela descarta a HE calculada no período auxiliar. `app/ponto/motor_calculo_v2.py:2867` · `app/ponto/motor_calculo_v2.py:3006` · `app/ponto/motor_calculo_v2.py:3020` · `app/ponto/motor_calculo_v2.py:3218` |
| **Par C9** | Com um comum de 240 e `P=120`, saem `120 HE50` do comum e zero HE automática do C9 retido. Se houver autorização para 240 min de ponta líquida no C9 comum, o caminho do C9 publica `120 HE50 + 120 HE100` próprios. C9 fica fora do consumo do previsto comum. `app/ponto/motor_calculo_v2.py:1645` · `app/ponto/motor_calculo_v2.py:1683` · `app/ponto/motor_calculo_v2.py:2922` · `app/ponto/motor_calculo_v2.py:3321` |
| **Pausa suprimida e tolerância** | `B=(640−20)+180=800`, `P=660`, suprimido de 40 e abatimento cadastrado de 30. O limite é `660+30=690`, e saem `110 HE50` no segundo par. Com tolerância 10, `60+70−120=10` zera e `60+71−120=11` paga 11. A indenização tem sua publicação própria, com selo `0/0/30` para a L-131. `app/ponto/motor_calculo_v2.py:2098` · `app/ponto/motor_calculo_v2.py:3348` · `app/ponto/tests/test_he_12x36_por_jornada.py:128` · `app/ponto/tests/test_he_12x36_por_jornada.py:137` · `app/ponto/tests/test_he_12x36_por_jornada.py:159` |
| **Folga trabalhada** | Em folga real com `P=0`, `240+240` dá zero HE comum. Se liberados pela janela e com escala certa, os 480 min seguem na rubrica de folga trabalhada. Sem escala certa, seguem em trabalhadas. O bloqueio da L-097 pode reter o par. Se somente o dia civil da cauda é folga, a jornada continua em D e dá `480−120=360`, com zero crédito em D+1. `app/ponto/motor_calculo_v2.py:1709` · `app/ponto/motor_calculo_v2.py:2930` · `app/ponto/motor_calculo_v2.py:3330` · `app/ponto/calculador/regras.py:410` · `app/ponto/tests/test_he_12x36_por_jornada.py:92` |
| **Feriado com dobra** | Dois pares elegíveis de 240, liberados e sem suprimido, dão `240+240=480 HE100 feriado`, com zero desconto de previsto e zero desse valor na base do reflexo. O ramo da dobra sai antes do acúmulo. Com dobra desligada, o 12x36 pode entrar no excedente comum se houver previsto. `app/ponto/motor_calculo_v2.py:1124` · `app/ponto/motor_calculo_v2.py:2087` · `app/ponto/motor_calculo_v2.py:3099` · `app/ponto/motor_calculo_v2.py:3298` |
| **Virada de competência ou fatia** | Se a cauda continua a jornada de D, os dois pares ficam na competência de D. Em 20/10, `240+240`, `P=120`: corte 21 dá comp. 10 e `240 HE`; corte 16 dá comp. 11 e `360 HE`. Numa troca em que o juízo abre jornada nova, há um limite para cada jornada. Com `B=240` em D, `B=300` em D+1 e `P=120` em cada, seriam `120+180=300 HE`. O selo da L-132 verifica os **240 e 300 trabalhados** em dias distintos. `app/ponto/janelas.py:35` · `app/ponto/motor_calculo_v2.py:2837` · `app/ponto/motor_calculo_v2.py:2873` · `app/ponto/services/fechamento.py:392` · `app/ponto/tests/test_he_12x36_por_jornada.py:208` · `app/ponto/tests/test_par_pelo_turno_p1.py:401` |

A fixture da janela fecha também em separado. `240 + 210 − 120 = 330 min` elegíveis, em `120 HE50 + 210 HE100`. Os 30 min de ponta ficam pendentes. O teste cobra 480 min trabalhados, 300 noturnos de relógio e os subconjuntos de HE noturna de 60 e 210 min. `app/ponto/tests/test_he_12x36_por_jornada.py:66` · `app/ponto/motor_calculo_v2.py:3228` · `app/ponto/motor_calculo_v2.py:1203`

## 3–6. Chamadores, versões e alimentação

- **Chamadores.** A fábrica CCT atende mensal por fatia, mensal órfão, espelho por fatia e avulso, esmeril, DIFF de alimentação do espelho e DIFF de extrato parcial. O órfão recebe o seletor normal e o mensal aproveita suas horas cruas. O vigia chama `get_motor` diretamente com o seletor da empresa. Há ainda montagens que leem geometria, classe ou régua. `app/core/regua_cct.py:439` · `app/ponto/services/fechamento.py:961` · `app/ponto/services/fechamento.py:1001` · `app/ponto/services/fechamento.py:1044` · `app/ponto/services/espelho.py:1151` · `app/ponto/services/espelho.py:1203` · `app/ponto/services/espelho.py:1223` · `app/ponto/services/esmeril_espelho.py:172` · `app/ponto/management/commands/diff_espelho_alimentacao.py:49` · `app/relatorios/management/commands/diff_extrato_parcial.py:61` · `app/ponto/management/commands/vigiar_motor_autoridade.py:58` · `app/chamados/juizes.py:2250` · `app/ponto/calculador/alimentacao.py:466`
- **Outras classes e ciclos.** Plantão conserva a conta avulsa, sem tolerância de 12x36. `300+300` com `P=480` dá `0+0`. O Plantão de 24 h conserva `120 HE50 + 840 HE100`. Intermitente fica fora do ramo novo e o teste cobra `0 HE`, `0 dobra`, 480 trabalhados e 240 noturnos. Comercial e Partido efetivos seguem seus métodos. Um `6x1` com geometria 12x36 continua com `120+120` no controle. O despacho usa a classe efetiva e o cadastro do ciclo. `app/ponto/motor_calculo_v2.py:2796` · `app/ponto/motor_calculo_v2.py:3330` · `app/ponto/motor_calculo_v2.py:3443` · `app/ponto/motor_calculo_v2.py:3828` · `app/ponto/motor_calculo_v2.py:4059` · `app/ponto/motor_calculo_v2.py:4091` · `app/ponto/motor_calculo_v2.py:4170` · `app/ponto/tests/test_plantao_he_distribuicao.py:23` · `app/ponto/tests/test_he_12x36_por_jornada.py:177`
- **Quem escreve e lê a versão.** A constante da HE é 6 e a declaração de vigência fica em `REGRA_VERSOES`. `versao_para` lê a declaração. A fábrica CCT e o vigia entregam a função ao motor, que a guarda e consulta no dia do grupo. Ata, impressão normal, impressão de `nunca_bateu` e razão da sobra seguem com a versão padrão, v5 da 11 em diante. A v6, por si, não muda a impressão esperada que dispara o rejulgamento. O carimbo de `DiaPago` continua vindo da régua CCT. `app/ponto/motor_calculo_v2.py:866` · `app/ponto/motor_calculo_v2.py:935` · `app/ponto/motor_calculo_v2.py:3365` · `app/core/regua_cct.py:449` · `app/ponto/services/cartorio.py:163` · `app/ponto/services/cartorio.py:305` · `app/ponto/services/cartorio.py:1236` · `app/ponto/services/cartorio.py:1403` · `app/ponto/services/cartorio.py:1482` · `app/ponto/services/cartorio.py:1614` · `app/ponto/services/cartorio.py:1639` · `app/ponto/services/fechamento.py:339`
- **Data e passado.** O grupo leva `data_jornada` do início julgado. O seletor usa o mês do fim da janela no calendário da empresa. A escolha normal da HE é `None`, `1`, `4`, `6`, `6` de 08 a 12. Fato novo pode alterar o número da competência antiga pelos novos fatos, com a fórmula antiga. A 09 guardada com TXT vigente serve o gravado na leitura comum e barra a escrita genérica. A Pauta é a exceção ao seletor por data e hoje força as variantes em qualquer competência entregue. `app/ponto/motor_calculo_v2.py:2810` · `app/ponto/motor_calculo_v2.py:2913` · `app/ponto/services/cartorio.py:302` · `app/ponto/janelas.py:69` · `app/ponto/services/fechamento.py:39` · `app/ponto/services/fechamento.py:780` · `app/ponto/services/fechamento.py:1100` · `app/ponto/services/fechamento.py:2203` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:132`
- **Motor sem versão.** A montagem de produção encontrada sem seletor é `selecao_periodo`, que só chama `montar_periodos`. Dois pares ali devolvem geometria. Nos chamadores estáticos encontrados que apuram HE, há alimentação. Se um motor elegível chegar sem função à apuração, um par, previsto ausente ou faixas coincidentes passam. Com dois ou mais pares e faixas diferentes, levanta `RuntimeError`. Uma função alimentada que devolve `None` para o passado seleciona legitimamente a conta antiga. Despacho dinâmico [nao verificado]. `app/ponto/selecao_periodo.py:36` · `app/ponto/motor_calculo_v2.py:3365` · `app/ponto/tests/test_he_12x36_por_jornada.py:226` · `app/ponto/tests/test_he_12x36_por_jornada.py:284`

**Os testes sem versão listados na he_c3.** A cauda posicional soma `360+300=660` com `P=660`. Na pontualidade, as bases são `720+0` com `P=720`. Na janela, são `0+720` com limite ajustado a 720. Os três dão zero pelas duas fórmulas. A releitura tem um único par comum e cobra os 60 min após `reler` injetar outra régua. As duas ordens da troca e o resumo recortado usam `P=720` com bases que somam 540 e assertam trabalhado. Parte dos controles de herança recebe explicitamente `lambda dia: 0` pelo helper. Nenhuma dessas asserções contradiz a v6 para os fatos da própria fixture. `app/ponto/tests/test_par_pelo_turno_p1.py:275` · `app/ponto/tests/test_par_pelo_turno_p6.py:31` · `app/ponto/tests/test_par_pelo_turno_p6.py:72` · `app/ponto/tests/test_par_pelo_turno_p36.py:67` · `app/ponto/tests/test_ramo2_heranca_vao.py:40` · `app/ponto/tests/test_ramo2_heranca_vao.py:422` · `app/ponto/tests/test_ramo2_heranca_vao.py:458` · `app/ponto/tests/test_ramo2_heranca_vao.py:753`

## 7–10. Leitura, escrita e autoridade

- **O número em cada leitor.** O mensal soma as faixas dos períodos. `DiaPago` na versão `motor` recebe esses períodos, agrupa pelo dia julgado e guarda as faixas em horas. A linha diária do espelho e do PDF lê `DiaPago`. O PDF reaproveita o espelho, cujo resumo da competência lê a folha quando aplicável. A Pauta lê o mensal gravado e duas apurações em memória. Assim, a mesma lavra sustenta mensal e `DiaPago`, enquanto o devido da Pauta e o pago da 09 podem divergir por desenho. Igualdade operacional entre todos os leitores para dois pares no hash pedido [nao verificado]. O teste integrado de mensal e espelho usa um par. `app/ponto/services/fechamento.py:1203` · `app/ponto/services/fechamento.py:1458` · `app/ponto/services/dia_pago.py:204` · `app/ponto/services/espelho.py:496` · `app/ponto/services/espelho.py:1348` · `app/relatorios/cartao_pela_celula.py:56` · `app/relatorios/pdf_espelho.py:238` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:125` · `app/ponto/tests/test_he_12x36_por_jornada.py:247`
- **A medição da Pauta só lê.** Pede `somente_leitura=True`, `calcular_devido=True` e `lavrar_dias_pagos=False`. O fechamento recusa a versão explícita com escrita. `--escrever` grava Pauta e JSON de reversão. O teste da 09 compara o hash do mensal, as linhas de `DiaPago` e o TXT antes e depois. A sonda anexada confirma apenas o hash do mensal no universo medido. `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:130` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:173` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:218` · `app/ponto/services/fechamento.py:732` · `app/ponto/services/fechamento.py:1372` · `app/ponto/services/fechamento.py:1431` · `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:418` · `x_medida.txt:27`
- **A declaração abstrata é inalcançável pelas classes concretas nesse fluxo.** O único chamado ocorre com grupo preenchido, e só as classes exatas `Motor12x36` e `Motor12x36ComEscala` preenchem o grupo. A primeira implementa o método e a segunda o herda. `app/ponto/motor_calculo_v2.py:2796` · `app/ponto/motor_calculo_v2.py:2910` · `app/ponto/motor_calculo_v2.py:2957` · `app/ponto/motor_calculo_v2.py:3194` · `app/ponto/motor_calculo_v2.py:3365` · `app/ponto/motor_calculo_v2.py:4067`
- **Autoridade.** O diff reaproveita a continuidade julgada e chama o seletor existente. Há duas fórmulas versionadas no mesmo motor. Sem seletor, a comparação das fórmulas serve à recusa quando as faixas divergem. As escolhas explícitas `0` e `6` da Pauta atravessam o calendário pelo parâmetro, conforme o bloqueio 1. O diff não acrescenta `except`, juiz de competência ou `if` por mês. `app/ponto/motor_calculo_v2.py:2837` · `app/ponto/motor_calculo_v2.py:3365` · `app/ponto/services/cartorio.py:286` · `app/core/regua_cct.py:449` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:130`

## 11. Força dos testes [nao verificado]

- **Dos 21 mutantes fornecidos, nenhum sobreviveu ao recorte informado.** Foi a he_c3, com 106 testes por mutante. A volta da he_c4 relata 20.097 testes e um vermelho no censo, que esperava 16. A cópia já espera 17 e lista os dois métodos concretos. O resultado da suíte remontada, a repetição dos mutant

[truncado em 20000 de 22826 caracteres]

## 12/12 18:14 · sessao 137df6f616a6 · FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO · construtor · origem=Code

RESUMO: achado | proximo: Code validar o recorte Django e os mutantes | onde: app/ponto/tests/test_folha_online_defasagem.py:245

As cinco falhas da c91 vêm de duas expectativas dos testes. A c92 corrige esses dois testes e mantém o código de produção intacto. [D1](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-180946/app/ponto/tests/test_folha_online_defasagem.py:245) · [D2 e D3](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-180946/app/ponto/tests/test_folha_online_defasagem.py:300) [nao verificado]

- **D1.** O `atomic` da fixture interceptava o pedido explícito antes da admissão. O caso agora chega com a etapa financeira carimbada e exige pendência, `+1`, diagnóstico `vinculo_recusado` e entrega só de B. A sonda lê o diagnóstico por ID. A c42 cobre a execução financeira do pedido de regeneração em competência aberta e guardada. A rejeição financeira do envelope ambíguo antes do carimbo fica **[nao verificado]**. `app/chamados/reconciliador.py:2036`, `app/ponto/tests/test_folha_online_defasagem.py:276`, `app/ponto/tests/folha_c89_sonda.py:197`, `app/ponto/tests/test_e4b_c42_recalculo_regen.py:90`
- **D2.** A origem correta é `publicacao.pk`, a publicação admitida que abriu a frota do fechamento. A porta grava essa origem, e o teste agora exige igualdade exata. Os selos de lastro, despacho, perda do callback e rollback do segundo `INSERT` também leem essa origem. `app/chamados/reconciliador.py:2225`, `app/ponto/portas/celula.py:1252`, `app/ponto/tests/test_folha_online_defasagem.py:358`, `:485`, `:717`, `:748`, `:794`
- **D3.** Nas quatro combinações de guardas, a fixture repete a entrega real dentro da unidade e exige exatamente um pedido para `(publicacao.pk, [11, ANO])`. A segunda entrega consulta a mesma chave no deduplicador da porta. `app/ponto/tests/test_folha_online_defasagem.py:305`, `:351`, `:358`, `app/ponto/portas/celula.py:1245`

| Mutante | Alteração e RED esperado |
|---|---|
| M7 | Dispensa os carimbos no vínculo explícito. O caso `explicito` falharia ao entregar A junto de B. `app/mutantes_92/M7-explicito-sem-carimbos.diff:4`, `app/ponto/tests/test_folha_online_defasagem.py:290` |
| M8 | Usa a publicação mais recente como origem. A igualdade falharia pelo ID posterior. `app/mutantes_92/M8-origem-mais-recente.diff:4`, `app/ponto/tests/test_folha_online_defasagem.py:358` |
| M9 | Remove a deduplicação. A igualdade falharia pelos dois pedidos da mesma origem e competência. `app/mutantes_92/M9-sem-deduplicacao.diff:4`, `app/ponto/tests/test_folha_online_defasagem.py:358` |

Os três diffs passaram em `git apply --check` na raiz e os módulos do comando compilaram em memória. Django, execução dos mutantes e verificação Opus ficam **[nao verificado]**. Os anexos trazem as regras da c91 sem identificar os diffs M1–M6. O relatório registra os testes por regra, com a correspondência numérica **[nao verificado]**. [Relatório c92](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-180946/app/r.md:25) [nao verificado]

Comando a partir de `app/`. A composição exata do recorte de 739 testes fica **[nao verificado]**. [Labels conferidos](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-180946/app/r.md:40) [nao verificado]

```bash
PYTHONDONTWRITEBYTECODE=1 python3 manage.py test \
  ponto.tests.test_folha_online_defasagem \
  ponto.tests.test_folha_online_defasagem_c27_fila \
  ponto.tests.test_folha_online_defasagem_c91 \
  ponto.tests.test_e4b_c42_recalculo_regen
```

```text
FOLHA-ONLINE c92: corrigir a fixture do explícito e provar a origem da relavra

OBRA: FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO
LEI-AKITA: origem=app/chamados/reconciliador.py:1973 e app/ponto/portas/celula.py:1245, testemunha=app/ponto/tests/test_folha_online_defasagem.py:290 e :358, RED=app/mutantes_92/M7-explicito-sem-carimbos.diff:4 e app/mutantes_92/M8-origem-mais-recente.diff:4 e app/mutantes_92/M9-sem-deduplicacao.diff:4, quem-mais-le=app/ponto/tests/folha_c89_sonda.py:197 e app/ponto/tests/test_folha_online_defasagem.py:717, juizes novos=0, padrao=Transactional Outbox
```

## 12/12 18:14 · sessao b6b253039258 · SAIDA-NOTURNA-NO-DIA-CERTO · construtor · origem=Code

RESUMO: achado 1 | proximo: Code certificar D2, D5 e os mutantes com ORM | onde: app/chamados/tests/test_a27_recusa_com_dono.py:524

**D2.** A causa indicada pelo código é a saída ausente na fixture comum aos cinco cenários. Ao plantar a entrada, o turno passa a ter `orfao_14h`. A lavra pode emitir essa pergunta na disputa aberta, e o C7 exige que ela continue aberta enquanto houver pergunta viva. A fixture agora registra a saída das 23h, deixa só a entrada para o Regularizar e mantém a exigência de `fechada_em` preenchido. A confirmação dos cinco cenários no banco está [nao verificado]. `app/escala/servico_jornada.py:467`, `app/ponto/services/cartorio.py:1171`, `app/chamados/services/disputa_emissao.py:540`, `app/chamados/models.py:2078`, `app/chamados/tests/test_a27_recusa_com_dono.py:483`, `app/chamados/tests/test_a27_recusa_com_dono.py:559`

| Arquivo | Mudança |
|---|---|
| `app/chamados/services/materializacao.py:2399` | A decisão usa a face SQL existente `q_com_carimbo_de_materializacao`. |
| `app/chamados/services/vigia_fio.py:871` | O vigia usa a mesma face para selecionar os terminais e mede a luz do próprio marco. |
| `app/chamados/services/becos.py:62` | O beco relê a decisão sob a trava, antes do S128. |
| `app/chamados/tests/test_a27_recusa_com_dono.py:483` | A fixture isola o último marco a plantar e explicita a leitura do C7 na asserção final. |
| `app/chamados/tests/test_e4b_c4v7_memoria.py:263` | O teste exige os dois callbacks e confirma que a disputa com irmã pronta é recusada pelo beco. |
| `app/core/tests/test_fio_mudo_placar.py:128` | O dublê fornece o retorno completo do contador. O teste compara lista, total e linha publicada com `handle` e `_carimbar` reais. |
| `app/chamados/tests/test_o261_vigia_fio.py:924` | O teste captura a medição da própria rodada e cobra o esperado zero que o comando já publica. `app/chamados/management/commands/vigiar_fio_morto.py:108` |

**Ensaios.** Passaram 32 testes dos módulos de callbacks e carimbo. No Python local, Django não importou. Com as bordas dubladas em memória, passaram os 14 testes do placar e o selo de vitalidade. O selo também reproduziu os três usos de carimbo cru da base. A suíte com banco e a certificação ficam pendentes. `app/chamados/tests/test_e4b_c4v7_memoria.py:57`, `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:22`, `app/core/tests/test_fio_mudo_placar.py:59`, `app/chamados/tests/test_contract_leitores_vitalidade.py:362`

**Mutantes.** Os nove patches passaram em `git apply --check -p1` a partir da raiz da cópia. `app/mutantes_33/M1.patch:1` a `app/mutantes_33/M9.patch:1`

| Mutante | Alteração e testemunha |
|---|---|
| M1 | Guarda só na cauda. Rejeitado em memória por `test_RED_callbacks_legitimos_executam_em_cascata_sob_captura`. `app/chamados/tests/test_e4b_c4v7_memoria.py:263` |
| M2 | Guarda só no callback da colisão. O mesmo teste falhou pela ausência da segunda chamada. `app/chamados/tests/test_e4b_c4v7_memoria.py:263` |
| M3 | Guarda depois do S128. O mesmo teste falhou pela chamada indevida ao resolvedor. `app/chamados/tests/test_e4b_c4v7_memoria.py:263` |
| M4 | Guarda continua barrando após a última pronta. Testemunha `test_RED_regularizar_irma_apos_callback_de_outra_pergunta_e_apply_do_beco` [nao verificado]. `app/chamados/tests/test_a27_recusa_com_dono.py:524` |
| M5 | Vigia exclui o legado em disputa fechada. Testemunha `test_RED_d3_post_reabre_com_foto_e_vigia_ve_o_legado` [nao verificado]. `app/chamados/tests/test_a27_recusa_com_dono.py:588` |
| M6 | Vigia exige C6 vivo. Mesma testemunha [nao verificado]. `app/chamados/tests/test_a27_recusa_com_dono.py:588` |
| M7 | Ocorrência perde `autor_user`. Rejeitado em memória por `test_RED_ocorrencia_da_colisao_identifica_o_autor`. `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:132` |
| M8 | Reabertura limpa os campos e grava a trilha sem foto. Testemunha `test_RED_d3_post_reabre_com_foto_e_vigia_ve_o_legado` [nao verificado]. `app/chamados/tests/test_a27_recusa_com_dono.py:588` |
| M9 | Some a chave `fatos_ocupados_sem_lastro` do carimbo. Rejeitado em memória por `test_mesma_funcao_alimenta_a_linha_e_o_carimbo`. O teste D5 também exige essa chave e seu limiar em `esperado` [nao verificado]. `app/core/tests/test_fio_mudo_placar.py:262`, `app/chamados/tests/test_o261_vigia_fio.py:939`, `app/chamados/tests/test_o261_vigia_fio.py:988` |

Comando para o Code, a partir de `app/`:

```bash
PYTHONDONTWRITEBYTECODE=1 python3 manage.py test --settings=config.settings.ci \
  core.tests.test_fio_mudo_placar \
  chamados.tests.test_e4b_c4v7_memoria \
  chamados.tests.test_contract_leitores_vitalidade \
  chamados.tests.test_carimbo_colisao_d2_sem_banco \
  chamados.tests.test_a27_recusa_com_dono.SaidaNoturnaDiaCertoTest \
  chamados.tests.test_o261_vigia_fio.VigiaDoFioMortoTest.test_MORDE_o_carimbo_guarda_os_CONTADORES_que_a_rodada_mediu
```

```text
Reavalia o fecho do beco sob a trava antes do S128

Reusa a face SQL do carimbo na decisão de fecho e na leitura do vigia.
Completa a saída na fixture do Regularizar para isolar o último marco.
Confere os dois callbacks e os fatos ocupados publicados na mesma rodada. [nao verificado]

OBRA: SAIDA-NOTURNA-NO-DIA-CERTO
LEI-AKITA: origem=app/chamados/services/materializacao.py:2399, testemunha=app/chamados/juizes.py:736, RED=app/chamados/tests/test_a27_recusa_com_dono.py:524 e app/chamados/tests/test_e4b_c4v7_memoria.py:263, quem-mais-le=app/chamados/models.py:2279 e app/chamados/services/becos.py:39, juizes novos=0, padrao=Single Source of Truth
```

## 12/12 18:12 · sessao fe42bab7e6d6 · INTERVALO-ABAIXO-DO-MINIMO-1112-0912 · verificador · origem=Code

RESUMO: bloqueia 3 | proximo: alinhar o HPD validado ao gravado e preservar o dia previsto no legado | onde: app/escala/models.py:224

O bloqueio 1 da c32 está **fechado para a chave inteira isolada**. A c33 reconhece `0` e `'0'` pelo mesmo leitor. O teste chama `save()`, exige o motivo e ausência de gravação com 59 min, grava com 60, relê a chave textual e roda `full_clean()`. O teste do leitor também confere segunda, terça e mapa ausente. `app/escala/models.py:224` · `app/escala/models.py:890` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:92` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:259`

Os 13 blobs conferem com os prefixos do diff fornecido. A cópia veio sem metadados Git. A identidade integral do commit e da base `7f73a7391` está [nao verificado]. `x_diff_base_c33.patch:1`

## BLOQUEIO

1. **O mesmo dia pode ter dois valores antes da gravação.** Com `{'0': HPD_de_60, 0: HPD_de_59}`, ambos os pares longos passam pela validação de forma. O percurso datado consulta só o textual, de 60, e deixa a escrita prosseguir. Na ida e volta pelo JSON em memória, as duas chaves viraram `'0'` e sobrou o último valor, 59. A releitura do código acusou a infração que a guarda de escrita deixou passar. Na base, a validação percorria os dois pares explícitos e recusava o de 59. `False` e `0.0` também podem ser encontrados como `0` em memória e virar chaves diferentes no JSON. A gravação desses casos no PostgreSQL está [nao verificado]. `app/escala/models.py:203` · `app/escala/models.py:224` · `app/escala/models.py:609` · `app/escala/models.py:630` · `app/escala/models.py:725` · `app/escala/models.py:822` · `x_diff_base_c33.patch:1`

2. **`save(update_fields=...)` pode gravar um HPD que a própria guarda reprova na releitura.** Parta de uma personalizada de 9 h, em modo `fixo` por um único HPD com pausa de 60, sem par escalar e com duração de campo 60. Retire o par do HPD e grave só `horarios_por_dia`. O `save()` deriva `duracao` em memória e valida 60, mas repassa `update_fields` sem incluir o modo. O cadastro relido fica `fixo` com pausa zero e entra no quadro do DP. A escrita parcial de HPD já existe em teste. O contrato novo de recusar a gravação abaixo do piso fica descoberto nesse caminho. Ocorrência em produção [nao verificado]. `app/escala/models.py:234` · `app/escala/models.py:816` · `app/ponto/juiz_batida.py:149` · `app/relatorios/pendencias.py:135` · `app/escala/tests/test_grade_personalizada.py:29`

3. **O delta muda de trabalho para folga um dia de HPD personalizado legado com valor nulo.** Para `{'0': None}`, a c32 via a presença de `'0'` e devolvia `True`. A c33 devolve `False`. `marcos_do_dia()` continua devolvendo as pontas escalares para esse mapa. A forma já era inválida para cadastro na base. A regressão é mudar a resposta operacional quando o objeto já está gravado. O teste novo usa esse mapa apenas para exigir a recusa de `clean()`. Presença desse legado na sonda [nao verificado]. `x_delta_c32_c33.patch:9` · `app/escala/models.py:338` · `app/escala/models.py:732` · `app/escala/models.py:890` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:273`

## Chamadores e efeito nos números

| Chamador direto de `TipoEscala.eh_dia_trabalho()` | Efeito para o mesmo cadastro |
|---|---|
| Guarda de cadastro | A chave inteira isolada agora entra no percurso longo. O HPD nulo recebe erro de forma antes da seleção datada. Em 12x36 e 24x48, a guarda examina qualquer weekday porque a fase é do vínculo. Em semanal, 5x2 e 6x1, pula a folga do template. Um HPD longo de 59 min nessa folga pode ser salvo e depois usado como trabalho se a troca de plantão gravar `trabalha=True` para aquele dia. A porta usa os marcos do HPD na mesma data. A ocorrência na sonda está [nao verificado]. `app/escala/models.py:609` · `app/escala/models.py:628` · `app/escala/models.py:848` · `app/ponto/portas/celula.py:711` · `app/ponto/portas/celula.py:810` · `app/ponto/management/commands/gerar_celulas.py:88` |
| `EscalaColaborador.eh_dia_trabalho_calculado()` | Consulta o template fora da foto de folga e também quando não há foto. No legado nulo, pode mudar a previsão, o `trabalha` e os marcos de uma célula nova ou regenerada. A leitura de uma célula existente devolve primeiro o `cel.trabalha` gravado. `app/escala/models.py:1124` · `app/escala/models.py:1344` · `app/escala/models.py:1354` · `app/escala/models.py:1401` · `app/ponto/portas/celula.py:337` |
| Propositor | Pode perder a segunda do conjunto previsto e mudar os percentuais de casamento e sobra, além da escolha de candidato. `app/escala/services/propositor.py:175` · `app/escala/services/propositor.py:211` · `app/escala/services/propositor.py:235` |
| `celulas_contra_o_template` | Pode passar a contar uma célula gerada com `trabalha=True` na segunda como divergente. O comando só lê. `app/escala/management/commands/celulas_contra_o_template.py:25` |

**Folha e espelho.** A leitura dos minutos usada pelo motor e pelo calculador continua no corpo histórico. O DNA livre continua recebendo o número e a fonte desse corpo com `celula.data`. O caminho que pode mudar números é o do **dia de trabalho** no legado nulo. Sem célula, ou após regeneração permitida, o motor pode classificar um período batido como folga trabalhada. O fechamento soma essa rubrica, o export a lê e o PDF projeta a apuração do espelho. A regeneração barra datas exportadas e o download do TXT entrega o conteúdo já gravado. Diferença efetiva em folha, espelho ou TXT de produção [nao verificado]. `app/ponto/juiz_batida.py:145` · `app/ponto/juiz_batida.py:161` · `app/ponto/juiz_batida.py:421` · `app/ponto/motor_calculo_v2.py:935` · `app/ponto/motor_calculo_v2.py:2732` · `app/ponto/motor_calculo_v2.py:2776` · `app/ponto/calculador/alimentacao.py:514` · `app/ponto/services/fechamento.py:1215` · `app/relatorios/pdf_espelho.py:238` · `app/folha/export.py:460` · `app/ponto/portas/celula.py:331` · `app/folha/views.py:536`

## Contrato e provas

| Linha do contrato | Resultado |
|---|---|
| **Guarda de cadastro** | **Parcial.** As provas de `save()` cobrem 0/59/60 no padrão e no HPD, dispensa no fim de semana, preservação dos casos de piso 15, os quatro falsos, `None` e `{}`, sobreposição, segundo par fora do turno e contiguidade na virada. Os bloqueios 1 e 2 deixam a guarda incompleta na escrita. `app/escala/tests/test_intervalo_piso_art71_cadastro.py:55` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:163` · `app/escala/tests/test_hpd_art71.py:91` · `app/escala/tests/test_hpd_art71.py:117` · `app/escala/tests/test_hpd_art71.py:150` |
| **Lista única do DP** | **Entregue no aceite do GET.** O filtro por PK deduplica os vínculos. Os testes provam uma 157 sintética `fixo`, zero e flag desligada com dois vínculos, início e fim inclusivos, supervisor sem quadro e HPDs ilegíveis com código e motivo, mantendo a 157. O quadro lê o modo persistido, por isso evidencia a divergência do bloqueio 2. `app/escala/views.py:121` · `app/escala/alimentacao.py:227` · `app/relatorios/pendencias.py:135` · `app/templates/escala/tipos_lista.html:30` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:173` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:184` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:202` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:265` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:286` |
| **Admin** | **Entregue nos POSTs pedidos.** Formulário e modelo usam o mesmo derivador. HPD de 59 e `fixo` sem par com duração zero voltam com motivo no formulário. HPD de 60 grava `fixo`. `app/escala/admin.py:8` · `app/escala/models.py:816` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:221` |
| **Fecho** | **Parcial.** O anexo registra 147 testes verdes na c33 e M1–M3 mortos. As provas do leitor sem data e do DNA livre preservam número e fonte. A restauração exata das fixtures c14 de 09–18, os REDs por caso contra c30/c31b no Django, a conferência do Code, a suíte inteira e o Opus final estão [nao verificado]. Suíte e leitura final vêm depois desta verificação. `x_red_recorte.txt:1` · `x_entrega_c33.md:1` · `x_decisao_laco_c31b.md:51` · `app/ponto/tests/test_o62_pausa_sem_marco_no_dia.py:157` · `app/ponto/tests/test_o62_pausa_sem_marco_no_dia.py:231` · `app/ponto/tests/test_motor_escala_marcos_do_dia.py:18` · `app/ponto/tests/test_noturno_desconta_intervalo.py:140` |

**360 → 361 está provado por `save()` no padrão e no HPD.** Em 360 min brutos, 14 min de pausa recusam e 15 gravam. Em 361, 59 recusam e 60 gravam. As recusas conferem o motivo e a ausência de registro. M3, que pula 361 no percurso datado, morreu no recorte. `app/escala/models.py:17` · `app/escala/models.py:642` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:116` · `x_red_recorte.txt:4`

**Sonda e 500.** A sonda não identifica cadastro anteriormente válido que passe a ser recusado. Ela mostra 407 tipos, nenhum dos quatro falsos e nenhum par sobreposto. O 548 é o único com dois pares e eles estão em ordem. As pontas atuais do 548, os valores internos dos 48 mapas e a associação de `590` à 157 estão [nao verificado]. Uma recusa que surja só depois de o formulário do Admin validar pode escapar de `save_model()` e virar 500. Os POSTs do contrato pegam a recusa no formulário. Wizard, cópia e aceite de folga devolvem mensagem. A derivação automática propaga a exceção no comando. Um novo POST que efetivamente dê 500 está [nao verificado]. `x_sonda_prod_1606.txt:2` · `x_sonda_prod_1606.txt:8` · `x_sonda_prod_1606.txt:24` · `x_sonda_prod_1606.txt:33` · `app/escala/admin.py:24` · `app/escala/services/cadastro_tipo.py:376` · `app/escala/views_wizard.py:108` · `app/escala/views.py:155` · `app/chamados/services/limbo_folgas.py:91` · `app/escala/services/escala_auto_executor.py:101`

## Escritores, leitores e mecanismos

| Campo ou função | Escrita, leitura, unidade e dia |
|---|---|
| `horarios_por_dia`, pontas, dois pares, ciclo e folgas | Wizard/serviço e Admin gravam o cadastro. A derivação clona e salva. A guarda seleciona weekday 0–6 e passa a mesma data a `marcos_do_dia()` e ao juiz. As pontas são horas civis. As pausas e a jornada bruta são medidas em minutos, com virada. `app/escala/services/cadastro_tipo.py:219` · `app/escala/services/cadastro_tipo.py:262` · `app/escala/services/cadastro_tipo.py:425` · `app/escala/admin.py:24` · `app/escala/models.py:338` · `app/escala/models.py:615` · `app/escala/models.py:638` · `app/ponto/juiz_batida.py:152` |
| `intervalo_modo`, `intervalo_duracao_min`, `intervalo_indenizavel` | Admin e `save()` derivam o modo. Wizard e Admin escrevem duração em minutos. A flag do modelo dispensa só o piso de 60. A guarda lê a jornada bruta das pontas. `minutos_jornada` é outro insumo, derivado pelo cadastro nos casos previstos e congelado no DNA. `app/escala/admin.py:9` · `app/escala/models.py:103` · `app/escala/models.py:585` · `app/escala/models.py:816` · `app/escala/services/cadastro_tipo.py:240` · `app/escala/services/cadastro_tipo.py:281` · `app/ponto/management/commands/gerar_celulas.py:103` |
| Vínculo, quadro e célula | A porta do vínculo grava tipo, início, fim e `ativa`. O GET lê vigência na data civil local e o quadro projeta os minutos e o motivo da guarda. A porta da célula grava `trabalha` e DNA na data de início do turno. `app/colaboradores/services/vinculo.py:276` · `app/colaboradores/services/vinculo.py:289` · `app/escala/alimentacao.py:227` · `app/escala/views.py:122` · `app/relatorios/pendencias.py:135` · `app/ponto/portas/celula.py:337` |

Há **uma tabela de piso e um derivador de modo**, com duas leituras de minutos. A datada mede os pares daquele dia. A histórica conserva a precedência escalar e o fallback da base. A prova O62 distingue 15 min declarados no HPD de 60 entregues pelo leitor histórico. No padrão curto em modo duração, a guarda ainda lê o campo diretamente para preservar a resposta da base. O diff acrescenta a tradução de `ValueError` do CSV, a captura de `OverflowError` no horário HPD e a conversão de `ValidationError` em linha no quadro. O `except Exception` e o fallback histórico vieram da base. O patch não acrescenta pautas, fecho local ou alteração na fábrica. `app/escala/models.py:6` · `app/escala/models.py:234` · `app/escala/models.py:620` · `app/escala/models.py:655` · `app/escala/models.py:739` · `app/ponto/juiz_batida.py:136` · `app/ponto/juiz_batida.py:161` · `app/ponto/tests/test_o62_pausa_sem_marco_no_dia.py:157` · `app/relatorios/pendencias.py:149` · `x_diff_base_c33.patch:1`

## Mutantes e FILA

- **Mutante que passa no recorte por inspeção:** aceitar chave inteira no ramo personalizado só na segunda e deixar os demais dias exigirem chave textual. Os dois testes novos com inteiro usam `0`. O teste com inteiro `5` chama `marcos_do_dia()`, fora do ramo mutado. Execução desse mutante [nao verificado]. `app/escala/models.py:890` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:92` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:259` · `app/escala/tests/test_horarios_por_dia.py:53`
- **Verde sem percorrer o piso longo:** o teste de `'00'` prova só o `clean()` e o `test_MORDE_o_validador_por_dia_usa_o_mesmo_juiz` usa 4 h e 5 h. O delta c33 acrescentou testes sem retirar asserções da c32. Contra a base, a aceitação de HPD longo antes coberta por `full_clean()` foi substituída por provas de `save()` e releitura. `app/escala/tests/test_hpd_art71.py:12` · `app/escala/tests/test_w6x1_horario_por_dia.py:36` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:110` · `x_delta_c32_c33.patch:1` · `x_diff_base_c33.patch:1`
- **FILA contratual:** SDF automático, CCT/ABRANGÊNCIA, chave `'00'`, personalizada vazia, ampliação do piso 15, CSVs e folgas legados, meio par escalar, agregação de erros e geometria de legado no quadro. O CSV `'0,7'` pode derrubar a renderização da lista antiga pela indexação de `_WD` em `nome_canonico`. Esse caminho já estava na base. `x_contrato_laco_c30.md:23` · `x_decisao_laco_c31b.md:56` · `app/templates/escala/tipos_lista.html:116` · `app/escala/models.py:419`

## 12/12 18:07 · sessao 0013dc8255a7 · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

RESUMO: verde | proximo: Code verificar os REDs e os mutantes, seguido do opus verificador | onde: app/ponto/supra_juiz.py:227

### O que mudou

- `supra_juiz.py` passou a compartilhar a regra de cadastro por marco faltante fora da parcial aprovada entre o classificador e o marcador. Com previsto zero, fato e turno encerrado, a impressão recebe `pre_adocao:0` quando essa regra emite `PREVISTO_COM_DIA_INDEFINIDO`. `cartorio.py` passa ao marcador os mesmos insumos de cadastro usados na classificação. [ponto/supra_juiz.py:227](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175917/app/ponto/supra_juiz.py:227) · [ponto/supra_juiz.py:481](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175917/app/ponto/supra_juiz.py:481) · [ponto/services/cartorio.py:1683](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175917/app/ponto/services/cartorio.py:1683) [nao verificado]
- `reconciliar_grade.py` usa `data_de_adesao` com o mapa já carregado. A prova do cartório extrai `insumos_do_piso` da produção e volta a exigir `FURO_SEM_COBRANCA`. Na a28, a prova falhava com `NameError`. [ponto/management/commands/reconciliar_grade.py:103](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175917/app/ponto/management/commands/reconciliar_grade.py:103) · [ponto/tests/test_dia_da_batida_resto35a3.py:109](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175917/app/ponto/tests/test_dia_da_batida_resto35a3.py:109)
- `test_dia_da_batida_resto35a8.py` cobre a impressão gravada e o código emitido com 30 minutos realizados, a impressão nominal para parcial sem período e integral aprovada, e o veto da ponta sem par já lavrada. Os extratores de E3, E4B e C7 incluem o predicado compartilhado. [ponto/tests/test_dia_da_batida_resto35a8.py:782](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175917/app/ponto/tests/test_dia_da_batida_resto35a8.py:782) · [ponto/tests/test_e3_nb_impressao_memoria.py:131](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175917/app/ponto/tests/test_e3_nb_impressao_memoria.py:131) · [ponto/tests/test_e4b_c5_sem_banco.py:110](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175917/app/ponto/tests/test_e4b_c5_sem_banco.py:110) · [ponto/tests/test_c7_razao_sobra_sem_banco.py:76](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175917/app/ponto/tests/test_c7_razao_sobra_sem_banco.py:76)
- `test_selo_batida_com_origem.py` cobre os dois casos com relógio fixo. A saída com entrada em D prova a pergunta de D. Sozinha, sem turno que a reclame, fica em D+1 e não prova a pergunta de D. Com a checagem do dia por PK removida em memória, o teste da saída isolada falha. [chamados/tests/test_selo_batida_com_origem.py:99](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175917/app/chamados/tests/test_selo_batida_com_origem.py:99) · [chamados/juizes.py:302](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175917/app/chamados/juizes.py:302) · [ponto/turnos.py:3114](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175917/app/ponto/turnos.py:3114) [nao verificado]

**D3.** Em 193.536 combinações em memória, a única mudança foi de `None` para `False` no recorte do bloqueio 1. Isso inclui a variante em que o fato vem só de batida órfã, com realizado zero. [ponto/supra_juiz.py:263](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175917/app/ponto/supra_juiz.py:263)

### RED-CERTO

Na a28, o teste D1 recebeu o código esperado e falhou no hash, que vinha sem `pre_adocao:0`. D2 e a guarda da ponta já passavam na base e falharam com M2 e M3. Os cinco patches passaram em `git apply --check -p1` a partir da raiz da cópia e provocaram as falhas abaixo em memória. [ponto/tests/test_dia_da_batida_resto35a8.py:782](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175917/app/ponto/tests/test_dia_da_batida-juiz-unico-175917/app/ponto/tests/test_dia_da_batida_resto35a8.py:782) [nao verificado]

| Patch | Mutação | Teste que falhou | [nao verificado]
|---|---|---|
| [M1](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175917/app/mutantes_29/M1.patch:4) | Volta a exigir cobertura não aprovada para o marcador `False` com fato | [test_RED_impressao_cadastro_com_fato_fora_da_parcial](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175917/app/ponto/tests/test_dia_da_batida_resto35a8.py:797) |
| [M2](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175917/app/mutantes_29/M2.patch:4) | Dá `False` também à parcial aprovada sem período | [test_RED_impressao_nominal_com_parcial_sem_periodo_ou_integral](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175917/app/ponto/tests/test_dia_da_batida_resto35a8.py:800) |
| [M3](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175917/app/mutantes_29/M3.patch:4) | Retira a guarda da ponta sem par | [test_RED_ponta_sem_par_lavrada_veta_furo_pre_adocao](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175917/app/ponto/tests/test_dia_da_batida_resto35a8.py:805) |
| [M4](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175917/app/mutantes_29/M4.patch:4) | Retira `falta_batida_exigivel` do marcador `True` | [test_dia_antes_da_admissao](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175917/app/chamados/tests/test_o66_classe_c_memoria.py:230) |
| [M5](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175917/app/mutantes_29/M5.patch:4) | Usa a data civil da primeira viva no cartório | [test_cartorio_classifica_com_o_dia_julgado_da_primeira_viva](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175917/app/ponto/tests/test_dia_da_batida_resto35a3.py:109) |

Os sete módulos somaram **160 testes em memória, todos passando**. O ambiente não tinha `django.test`, então usei um dublê de `SimpleTestCase` apenas para importar o módulo que fornece a função de análise AST. Os dois casos D6 rodaram à parte com dublês de leitura e o código real do juiz. A execução pelo Django, a certificação do Code e do opus e o impacto em produção ficam [nao verificado]. [core/tests/test_tripwire_contagem_de_pendencia.py:40](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175917/app/core/tests/test_tripwire_contagem_de_pendencia.py:40) · [chamados/tests/test_selo_batida_com_origem.py:99](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175917/app/chamados/tests/test_selo_batida_com_origem.py:99) [nao verificado]

### Comando para o Code

```bash
PYTHONDONTWRITEBYTECODE=1 python3 manage.py test \
  ponto.tests.test_ausencia_ata_dispensa \
  ponto.tests.test_dia_da_batida_resto35a8 \
  ponto.tests.test_e3_nb_impressao_memoria \
  ponto.tests.test_e4b_c5_sem_banco \
  ponto.tests.test_c7_razao_sobra_sem_banco \
  chamados.tests.test_o66_classe_c_memoria \
  ponto.tests.test_dia_da_batida_resto35a3 \
  chamados.tests.test_selo_batida_com_origem
```

```text
Alinha a impressão ao juiz do dia e restaura a prova do piso

Compartilha a regra do marco faltante fora da parcial aprovada, levando
pre_adocao:0 à impressão quando o juiz acusa cadastro com previsto zero.

Extrai os insumos do piso na prova do cartório e reaproveita o mapa julgado
na reconciliação. Cobre a guarda da ponta e a saída vinculada isolada em D+1.

OBRA: DIA-DA-BATIDA-JUIZ-UNICO
LEI-AKITA: origem=x_verif_a28.md, testemunha=app/ponto/tests/test_dia_da_batida_resto35a8.py:797, RED=app/mutantes_29/M1.patch:4+app/mutantes_29/M5.patch:4, quem-mais-le=app/ponto/supra_juiz.py:481+app/ponto/services/cartorio.py:1685+app/ponto/management/commands/reconciliar_grade.py:103, juizes novos=0, padrao=Single Source of Truth
```

## 12/12 18:05 · sessao e9cf3cea14d8 · FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO · construtor · origem=Code

RESUMO: achado | proximo: Code executar os selos RED e M1–M6 | onde: app/chamados/reconciliador.py:1947

A c91 admite o legado com `pedido_recalculo is None` quando célula, colaborador e dia conferem na releitura sob trava, no mesmo alias e schema. O anexo registra 16 IDs defasados sem sucessora, em quatro dias de colaborador. O destino efetivo desses IDs e dos demais pendentes em produção é [nao verificado]. (`app/chamados/reconciliador.py:1794`, `:1947`, `x_medida_sucessao.txt:55`, `:71`)

| Item | Causa e cura | Quem mais lê |
|---|---|---|
| D1 — admissão | O veto por carimbo confundia a chave do legado com a foto da publicação. A chave exata admite o legado puro. A publicação passa pela foto canônica e o pedido explícito pela validação financeira. (`app/chamados/reconciliador.py:1947`, `:2025`) | Identidade canônica e escritor da fila. (`app/ponto/portas/celula.py:1156`, `:1176`) |
| D2 — entrega | A recusa tirava o dia do lote. Os IDs admitidos entram na unidade existente. Rejunção, fábrica, CSF e HE recebem cada dia uma vez. A baixa sucede os efeitos e a falha reverte a unidade. (`app/chamados/reconciliador.py:1794`, `:1882`, `:2187`) | Catraca de origens, rejunção, fábrica e ponta pequena. (`app/chamados/reconciliador.py:106`, `app/chamados/rejuncao.py:119`, `app/chamados/services/fabrica_da_celula.py:288`, `app/ponto/services/ponta_pequena.py:110`) |
| D3 — DIFF | O agregado não demonstrava o destino de cada ID. A sonda registra o ramo, a guarda com o ID do chamado ou da pergunta e o estado antes/depois. O DIFF reprova pendência sem causa e exige prova financeira para pedido baixado. O campo `erro` registra presença, sem publicar o texto. (`app/chamados/reconciliador.py:1668`, `app/ponto/tests/folha_c89_sonda.py:186`, `:197`, `app/ponto/tests/folha_c89_juntar_diff.py:101`) | A medição do ato usa os IDs das guardas do alvo para marcar bloqueio. (`app/ponto/tests/folha_c89_sonda.py:301`, `app/ponto/tests/folha_c89_juntar_diff.py:172`) |
| D4 — baixa e 09 | A baixa do legado exige a chave conferida. A sonda exige o hash da 09 antes, durante e após a reversão. (`app/chamados/reconciliador.py:1728`, `:1905`, `:1947`, `app/ponto/tests/folha_c89_sonda.py:49`, `:517`) | Guarda do escritor mensal e recibo da reversão. O hash da 09 em execução é [nao verificado]. (`app/ponto/services/fechamento.py:1586`, `app/ponto/tests/folha_c89_juntar_diff.py:215`) |

**Linhas de produção** — `app/chamados/reconciliador.py`: 15 saem e 69 entram. A sonda e a junção, em `app/ponto/tests/`, têm respectivamente 48 saídas e 96 entradas, e 9 saídas e 60 entradas. (`app/chamados/reconciliador.py:1668`, `app/ponto/tests/folha_c89_sonda.py:170`, `app/ponto/tests/folha_c89_juntar_diff.py:89`)

### RED e fixtures

- **Recarimbo sem sucessora.** Na c90, o carimbo posterior tira o próprio ID do lote. O selo exige que a fábrica receba seu dia e que o ID baixe com zero débito. O selo com IDs repetidos exige uma passagem do dia pela fábrica e pela HE. (`app/ponto/tests/test_folha_online_defasagem.py:213`, `:223`)
- **A e B.** Na c90, A com a chave certa perde a entrega pelo relógio. O selo exige que A leve seu dia e B leve o seu, com baixa dos dois IDs. (`app/ponto/tests/test_folha_online_defasagem.py:234`)
- **Proteções.** Os subcasos de chave e envelope exigem `+1`, diagnóstico e entrega só de B. Os selos de guarda e falha exigem motivo por ID, um pedido por origem e competência após a liberação e reversão de um efeito já executado. Os selos do DIFF cobrem baixa, adiamento, falha, débito, morto, pendência sem causa, prova financeira e reversão da 09. (`app/ponto/tests/test_folha_online_defasagem.py:245`, `:297`, `:352`, `app/ponto/tests/test_folha_online_defasagem_c91.py:34`, `:54`, `:87`)

| Fixture da c90 | Antes | Depois |
|---|---|---|
| `test_RED_despertar_de_outra_celula_nao_leva_o_legado_sem_vinculo` | A com dia correto e evento anterior ao carimbo. | A com dia divergente. B válida. (`app/ponto/tests/test_folha_online_defasagem.py:416`) |
| `test_RED_despertar_valido_nao_admite_celula_do_legado_ambiguo` | A com dia correto e foto posterior à criação do evento. | A com dia gravado divergente do evento. B válida. (`app/ponto/tests/test_folha_online_defasagem_c27_fila.py:242`) |
| `test_RED_lastro_espera_a_lavra_da_celula_que_acendeu_o_marco` | A com dia correto e evento anterior ao carimbo do marco. | A com dia divergente. O evento válido de A continua sendo o que libera seu fecho e sua nota. (`app/ponto/tests/test_folha_online_defasagem.py:437`) |

Os dublês da c90 foram adaptados ao recibo por ID e o mutante anterior de ordem do CSF foi atualizado para localizar a chamada instrumentada. Suas asserções foram preservadas. (`app/ponto/tests/test_folha_online_defasagem_c90.py:31`, `:140`, `app/chamados/tests/e4b_c7_mutantes.py:273`)

Conferi a sintaxe Python, `git diff --check` e a aplicação individual dos seis patches com `git apply --check` na raiz. Resultado da suíte, motivo do RED em execução, morte dos mutantes e verificação pelo Opus são [nao verificado]. (`app/ponto/tests/test_folha_online_defasagem_c91.py:33`, `app/mutantes_91/M1-veto-do-carimbo.diff:1`, `app/mutantes_91/M6-qualquer-pendencia.diff:1`)

Comando para o Code, a partir de `app/`. Os labels estão em `app/ponto/tests/test_folha_online_defasagem.py:46`, `app/ponto/tests/test_folha_online_defasagem_c27_fila.py:109`, `app/ponto/tests/test_folha_online_defasagem_c90.py:30`, `app/ponto/tests/test_folha_online_defasagem_c91.py:33`, `app/ponto/tests/test_o_outbox_celula.py:24` e `app/ponto/tests/test_e4b_c12_conversa.py:34`.

```bash
PYTHONDONTWRITEBYTECODE=1 python manage.py test \
  ponto.tests.test_folha_online_defasagem \
  ponto.tests.test_folha_online_defasagem_c27_fila \
  ponto.tests.test_folha_online_defasagem_c90 \
  ponto.tests.test_folha_online_defasagem_c91 \
  ponto.tests.test_o_outbox_celula \
  ponto.tests.test_e4b_c12_conversa
```

### Mutantes

Cada bloco corresponde a um patch independente em `app/mutantes_91/`. (`app/mutantes_91/M1-veto-do-carimbo.diff:1`, `app/mutantes_91/M6-qualquer-pendencia.diff:1`)

**M1** restaura o veto por carimbo. Testemunha `test_RED_c91_recarimbo_sem_emissao_entrega_o_proprio_id`. (`app/ponto/tests/test_folha_online_defasagem.py:213`)

```diff
diff --git a/app/chamados/reconciliador.py b/app/chamados/reconciliador.py
--- a/app/chamados/reconciliador.py
+++ b/app/chamados/reconciliador.py
@@ -1964,7 +1964,5 @@
     if isinstance(pedido, dict) and 'despacho_suspenso' in pedido:
         return False, False
-    if pedido is None:
-        return True, False
-    if not isinstance(pedido, dict) or not pedido:
+    if pedido is not None and (not isinstance(pedido, dict) or not pedido):
         return False, False
     carimbos = (celula.gerada_em, celula.regenerada_em, celula.editada_em, celula.julgada_em, celula.veredito_em)
```

**M2** admite por colaborador e dia sem conferir `celula_id`. Testemunha `test_c91_cada_chave_ou_envelope_invalido_preserva_so_o_dia_de_b`, subcaso `recriada`. (`app/ponto/tests/test_folha_online_defasagem.py:245`)

```diff
diff --git a/app/chamados/reconciliador.py b/app/chamados/reconciliador.py
--- a/app/chamados/reconciliador.py
+++ b/app/chamados/reconciliador.py
@@ -1825,10 +1825,11 @@
                 lidos.update(ids_da_unidade)
                 celulas = {cel.pk: cel for cel in CelulaDia.objects.using(using).filter(
-                    colaborador_id=colab_id, pk__in={e.celula_id for e in lote},
+                    colaborador_id=colab_id, data__in={e.data for e in lote},
                 ).order_by('data', 'pk').select_for_update()}
                 validos, superados = [], []
                 erros_da_foto = {}
+                por_dia = {cel.data: cel for cel in celulas.values()}
                 for evento in lote:
-                    cel = celulas.get(evento.celula_id)
+                    cel = por_dia.get(evento.data) if evento.pedido_recalculo is None else celulas.get(evento.celula_id)
                     vinculo, superado = _vinculo_da_lavra(evento, cel, banco)
                     if superado:
@@ -1946,7 +1947,6 @@
     from ponto.portas.celula import identidade_da_lavra
 
-    if celula is None or (celula.pk, celula.colaborador_id, celula.data) != (
-        evento.celula_id, evento.colaborador_id, evento.data,
-    ):
+    if (celula is None or (celula.colaborador_id, celula.data) != (evento.colaborador_id, evento.data)
+            or (evento.pedido_recalculo is not None and celula.pk != evento.celula_id)):
         return False, False
     pedido = evento.pedido_recalculo
```

**M3** trata `{}`, `[]` e `0` como `None`. Testemunha `test_c91_cada_chave_ou_envelope_invalido_preserva_so_o_dia_de_b`, subcasos `objeto_vazio`, `lista_vazia` e `zero`. (`app/ponto/tests/test_folha_online_defasagem.py:245`)

```diff
diff --git a/app/chamados/reconciliador.py b/app/chamados/reconciliador.py
--- a/app/chamados/reconciliador.py
+++ b/app/chamados/reconciliador.py
@@ -1964,5 +1964,5 @@
     if isinstance(pedido, dict) and 'despacho_suspenso' in pedido:
         return False, False
-    if pedido is None:
+    if not pedido:
         return True, False
     if not isinstance(pedido, dict) or not pedido:
```

**M4** admite o legado suspenso. Testemunha `test_c91_cada_chave_ou_envelope_invalido_preserva_so_o_dia_de_b`, subcaso `suspenso`. (`app/ponto/tests/test_folha_online_defasagem.py:245`)

```diff
diff --git a/app/chamados/reconciliador.py b/app/chamados/reconciliador.py
--- a/app/chamados/reconciliador.py
+++ b/app/chamados/reconciliador.py
@@ -1963,5 +1963,5 @@
         return conhecida, conhecida and politica['lavra'] != identidade_da_lavra(celula)
     if isinstance(pedido, dict) and 'despacho_suspenso' in pedido:
-        return False, False
+        return True, False
     if pedido is None:
         return True, False
```

**M5** chama a fábrica uma vez por ID do mesmo dia. Testemunha `test_RED_c91_dia_repetido_chega_uma_vez_a_perguntas_e_he`. (`app/ponto/tests/test_folha_online_defasagem.py:223`)

```diff
diff --git a/app/chamados/services/fabrica_da_celula.py b/app/chamados/services/fabrica_da_celula.py
--- a/app/chamados/services/fabrica_da_celula.py
+++ b/app/chamados/services/fabrica_da_celula.py
@@ -299,5 +299,7 @@
     for cel in (CelulaDia.objects.filter(colaborador_id=colab.pk, data__in=dias)
                 .select_related('colaborador', 'colaborador__empresa').order_by('data', 'pk')):
-        total += len(perguntar_pela_celula(cel, hoje=timezone.localdate(agora), agora=agora))
+        for evento in eventos:
+            if evento.data == cel.data:
+                total += len(perguntar_pela_celula(cel, hoje=timezone.localdate(agora), agora=agora))
     return total
 
```

**M6** aceita qualquer pendência na junção. Testemunha `test_RED_c91_diff_reprova_pendencia_sem_causa_por_id`. (`app/ponto/tests/test_folha_online_defasagem_c91.py:48`)

```diff
diff --git a/app/ponto/tests/folha_c89_juntar_diff.py b/app/ponto/tests/folha_c89_juntar_diff.py
--- a/app/ponto/tests/folha_c89_juntar_diff.py
+++ b/app/ponto/tests/folha_c89_juntar_diff.py
@@ -120,18 +120,6 @@
             decisao = 'sem_prova_financeira'
         elif depois and not depois['processado_em']:
-            guardas = foto.get('guardas', [])
-            if (
-                decisao == 'adiamento' and foto['motivo'] == 'guarda_da_unidade' and guardas and antes
-                and depois['tentativas'] == antes['tentativas'] and depois['erro'] == antes['erro']
-                and all(
-                    (g['motivo'] in GUARDAS_CSF and type(g.get('chamado')) is int and g['chamado'] > 0)
-                    or (g['motivo'] == 'teto' and type(g.get('pergunta')) is int and g['pergunta'] > 0)
-                    for g in guardas
-                )
-            ):
-                bloqueios[int(pk)] = foto['alvo']
-                continue
-            if decisao in ('adiamento', 'baixa'):
-                decisao = 'pendencia_sem_causa'
+            bloqueios[int(pk)] = foto['alvo']
+            continue
         recusas[int(pk)] = decisao
     if recusas:
```

```text
OBRA: FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO

Admite legado de célula pela chave do fato sob trava e registra o destino de cada ID no DIFF.

LEI-AKITA: origem=app/ponto/portas/celula.py:1598, testemunha=app/chamados/reconciliador.py:1947, RED=app/ponto/tests/test_folha_online_defasagem.py:213 e app/ponto/tests/test_folha_online_defasagem_c91.py:48, quem-mais-le=app/chamados/services/fabrica_da_celula.py:288 e app/ponto/tests/folha_c89_juntar_diff.py:101, juizes novos=0, padrao=Transactional Outbox
```

## 12/12 17:53 · sessao 4f49ad2a16d3 · INTERVALO-ABAIXO-DO-MINIMO-1112-0912 · construtor · origem=Code

O ciclo personalizado agora consulta `_override_do_dia()` para reconhecer chaves inteiras e textuais. Com isso, a guarda do `save()` examina o HPD de 9 h com chave `0` e recusa a pausa de 59 minutos. [escala/models.py:890](/home/ronald/wt-codex-intervalo-abaixo-do-minimo-1112-0912-174829/app/escala/models.py:890)

A sonda sem banco reproduziu os dois REDs da c32 e passou nas três provas com a c33. M1 restaura a busca apenas pela chave textual no ciclo personalizado. M2 remove a chave inteira de `_override_do_dia()`. Ambos falham nas provas de `save()` e de leitura da chave inteira. M3 eleva de 360 para 361 o corte do filtro datado e falha na prova de `save()` para 6h01, no padrão e no HPD. [r.md:7](/home/ronald/wt-codex-intervalo-abaixo-do-minimo-1112-0912-174829/app/r.md:7) [nao verificado]

O relatório inclui os três patches, os chamadores, o comando com os labels e a mensagem de commit. Execução no Django/PostgreSQL e certificação pelo Code e pelo Opus [nao verificado]. [r.md](/home/ronald/wt-codex-intervalo-abaixo-do-minimo-1112-0912-174829/app/r.md:1) [nao verificado]

## 12/12 17:53 · sessao 655444b409c9 · SAIDA-NOTURNA-NO-DIA-CERTO · construtor · origem=Code

RESUMO: achado 2 | proximo: Code executar os REDs na c31, a suíte na c32 e os mutantes | onde: app/chamados/models.py:2277 · app/chamados/services/vigia_fio.py:871

### O que mudou

- `models.py` aplica a decisão de adiar o fecho automático depois de reler a disputa sob a trava. `materializacao.py` concentra a decisão e usa `perguntas_prontas_da_disputa` para preservar uma irmã distinta da recusada, inclusive quando a colisão deixou a via vazia. [models.py:2260](/home/ronald/wt-codex-saida-noturna-no-dia-certo-172122/app/chamados/models.py:2260) · [materializacao.py:2399](/home/ronald/wt-codex-saida-noturna-no-dia-certo-172122/app/chamados/services/materializacao.py:2399)
- `signals.py` encaminha o callback de qualquer pergunta ao beco. `becos.py` e `fechar_becos_disputa.py` usam a mesma decisão para distinguir quem pode fechar de quem aguarda o Regularizar. `disputa_emissao.py` conta o fecho do S128 pelo retorno da porta. [signals.py:242](/home/ronald/wt-codex-saida-noturna-no-dia-certo-172122/app/chamados/signals.py:242) · [becos.py:26](/home/ronald/wt-codex-saida-noturna-no-dia-certo-172122/app/chamados/services/becos.py:26) · [fechar_becos_disputa.py:37](/home/ronald/wt-codex-saida-noturna-no-dia-certo-172122/app/chamados/management/commands/fechar_becos_disputa.py:37) · [disputa_emissao.py:2312](/home/ronald/wt-codex-saida-noturna-no-dia-certo-172122/app/chamados/services/disputa_emissao.py:2312)
- `juizes.py` compartilha com o Vigia a elegibilidade do falso terminal para reabertura. `vigia_fio.py` inclui terminais validados, distingue `False` de `None` e lista por PK as fechadas, trancadas e sem resposta. `vigiar_fio_morto.py` publica a contagem e guarda os PKs no carimbo de frota. A recuperação continua pelo POST com foto. [juizes.py:1980](/home/ronald/wt-codex-saida-noturna-no-dia-certo-172122/app/chamados/juizes.py:1980) · [vigia_fio.py:871](/home/ronald/wt-codex-saida-noturna-no-dia-certo-172122/app/chamados/services/vigia_fio.py:871) · [vigiar_fio_morto.py:236](/home/ronald/wt-codex-saida-noturna-no-dia-certo-172122/app/chamados/management/commands/vigiar_fio_morto.py:236) · [vigiar_fio_morto.py:313](/home/ronald/wt-codex-saida-noturna-no-dia-certo-172122/app/chamados/management/commands/vigiar_fio_morto.py:313) · [disputa_emissao.py:1730](/home/ronald/wt-codex-saida-noturna-no-dia-certo-172122/app/chamados/services/disputa_emissao.py:1730)
- `test_a27_recusa_com_dono.py` exercita as entradas reais de fecho e o POST de reabertura, além de conferir o autor persistido na ocorrência. `test_carimbo_colisao_d2_sem_banco.py` confere a identidade do autor passado à ocorrência. `test_o261_vigia_fio.py` confere a publicação no carimbo. [test_a27_recusa_com_dono.py:359](/home/ronald/wt-codex-saida-noturna-no-dia-certo-172122/app/chamados/tests/test_a27_recusa_com_dono.py:359) · [test_a27_recusa_com_dono.py:520](/home/ronald/wt-codex-saida-noturna-no-dia-certo-172122/app/chamados/tests/test_a27_recusa_com_dono.py:520) · [test_a27_recusa_com_dono.py:582](/home/ronald/wt-codex-saida-noturna-no-dia-certo-172122/app/chamados/tests/test_a27_recusa_com_dono.py:582) · [test_carimbo_colisao_d2_sem_banco.py:132](/home/ronald/wt-codex-saida-noturna-no-dia-certo-172122/app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:132) · [test_o261_vigia_fio.py:892](/home/ronald/wt-codex-saida-noturna-no-dia-certo-172122/app/chamados/tests/test_o261_vigia_fio.py:892)

### Entradas de fecho

| Entrada | Como chega à decisão |
|---|---|
| Callback e `fechar_becos_disputa --apply` | A classificação consulta a decisão. O fecho final volta a consultá-la sob a trava. `app/chamados/signals.py:247` · `app/chamados/management/commands/fechar_becos_disputa.py:40` · `app/chamados/services/becos.py:61` |
| S128 dentro do beco ou chamado diretamente | O resolver passa pela porta protegida antes de contar o fecho. `app/chamados/services/disputa_emissao.py:2312` |
| Caudas do lote, da validação e do passivo | Convergem em `_fechar_disputa_se_quitada`, que usa a mesma porta. `app/chamados/services/materializacao.py:2318` · `app/chamados/services/materializacao.py:2522` · `app/chamados/services/validacao.py:859` · `app/chamados/services/passivo_validado.py:480` |
| Auto-fecho da emissão | Chama `fechar` pelo fluxo automático, depois do C7. `app/chamados/services/disputa_emissao.py:1323` |
| Fecho por ausência | Chama `fechar` pelo fluxo automático, depois da passagem pelas irmãs. `app/chamados/services/materializacao.py:1265` |
| `encerrar_perguntas_com_fato` | O fecho da disputa passa pela decisão e o comando conta o retorno da porta. `app/chamados/management/commands/encerrar_perguntas_com_fato.py:89` |
| Desligamento, admin e tranca | Cada um chega com o motivo da sua porta. A decisão da irmã é consultada quando `motivo_pedido` é `None`. `app/colaboradores/services/desligamento.py:205` · `app/chamados/models.py:2277` · `app/chamados/models.py:2359` · `app/chamados/services/competencia_trancada.py:232` |

### REDs e mutantes

Os oito patches em `app/mutantes_32/` passaram em `git apply --check -p1` a partir da raiz da cópia.

| Patches | Teste que deve derrubá-los | [nao verificado]
|---|---|
| **M1** guarda só na cauda. **M2** guarda só no callback da própria colisão. **M3** guarda do beco após o S128, com desvio no fecho interno. **M4** veto mantido após a última irmã pronta. `app/mutantes_32/M1_guarda_so_na_cauda.patch:1` · `app/mutantes_32/M2_guarda_so_no_callback_da_colisao.patch:1` · `app/mutantes_32/M3_guarda_depois_do_S128.patch:1` · `app/mutantes_32/M4_impede_fecho_apos_ultima_pronta.patch:1` | `test_RED_regularizar_irma_apos_callback_de_outra_pergunta_e_apply_do_beco` exige disputa aberta antes do POST e batida da irmã e fecho efetivo depois. Na c31, o RED esperado é o fecho prematuro pelo callback da outra pergunta ou pelo `--apply`. `app/chamados/tests/test_a27_recusa_com_dono.py:520` |
| **M5** reaplica o filtro da Relavra no Vigia e esconde o legado. **M6** exige C6 vivo para contar. **M8** limpa a projeção e omite a foto da `fato_ocupado`. `app/mutantes_32/M5_filtro_do_vigia_esconde_o_legado.patch:1` · `app/mutantes_32/M6_vigia_exige_C6_vivo.patch:1` · `app/mutantes_32/M8_reabertura_limpa_sem_foto.patch:1` | `test_RED_d3_post_reabre_com_foto_e_vigia_ve_o_legado` exige publicação positiva e PK antes do POST, uma foto e contador zerado depois. Na c31, o RED esperado é a ausência da medição positiva do terminal validado. `app/chamados/tests/test_a27_recusa_com_dono.py:582` · `app/chamados/tests/test_a27_recusa_com_dono.py:645` |
| **M7** substitui o autor da ocorrência por `None`. `app/mutantes_32/M7_ocorrencia_sem_autor.patch:1` | `test_RED_ocorrencia_da_colisao_identifica_o_autor`, nas versões de integração e sem banco. `app/chamados/tests/test_a27_recusa_com_dono.py:359` · `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:132` |

Conferi a sintaxe dos arquivos alterados. A falha efetiva dos dois REDs na c31, a execução na c32 e a morte dos mutantes ficam **[nao verificado]** para o Code e o verificador. O zero real do Vigia e o desfecho de #51467 e #56641 ficam **[nao verificado]**.

```bash
PYTHONDONTWRITEBYTECODE=1 python3 manage.py test \
  chamados.tests.test_a27_recusa_com_dono.SaidaNoturnaDiaCertoTest \
  chamados.tests.test_carimbo_colisao_d2_sem_banco.CarimboColisaoD2SemBancoTest \
  chamados.tests.test_o261_vigia_fio.VigiaDoFioMortoTest.test_MORDE_o_carimbo_guarda_os_CONTADORES_que_a_rodada_mediu
```

```text
Preserva a irmã pronta da colisão e mede falsos terminais

Consulta a decisão de adiar o fecho automático sob a trava da disputa
e na classificação do beco. Conta os terminais fato_ocupado cujo
próprio marco não confirma o fato e publica o alcance da supervisão.
app/chamados/models.py:2277
app/chamados/services/becos.py:26
app/chamados/services/vigia_fio.py:871

OBRA: SAIDA-NOTURNA-NO-DIA-CERTO
LEI-AKITA: origem=app/chamados/models.py:2277, testemunha=app/chamados/juizes.py:1039, RED=app/chamados/tests/test_a27_recusa_com_dono.py:520 e app/chamados/tests/test_a27_recusa_com_dono.py:582, quem-mais-le=app/chamados/services/becos.py:26 e app/chamados/management/commands/vigiar_fio_morto.py:198, juizes novos=0, padrao=Single Source of Truth
```

## 12/12 17:52 · sessao 14e1a6020c94 · DIA-DA-BATIDA-JUIZ-UNICO · verificador · origem=Code

RESUMO: bloqueia 2 | proximo: corrigir a paridade da impressão e restaurar a prova do piso | onde: app/ponto/supra_juiz.py:254

## BLOQUEIO

1. **A impressão perde `pre_adocao:0` com previsto zero, fato e cobertura parcial aprovada fora do período.** Com turno encerrado, marco faltante, sem âncora indefinida e `sem_vinculo_no_dia=True`, o classificador ainda emite `PREVISTO_COM_DIA_INDEFINIDO`. A a26 extraía `False` desse código quando o previsto era zero. O predicado atual devolve `None` porque vê cobertura aprovada. Reproduzi em memória com 30 minutos realizados e uma célula faltante. Com os mesmos insumos e protestos, a impressão mudou, o D5 mandou a célula para a fila e a lavra seguinte regravou o carimbo. Ocorrência e volume em produção [nao verificado]. [app/ponto/supra_juiz.py:254] [app/ponto/supra_juiz.py:470] [app/ponto/services/cartorio.py:1686] [app/ponto/services/cartorio.py:1692] [app/ponto/services/cartorio.py:2225]
2. **A prova do piso da primeira batida viva quebra com `NameError`.** `test_cartorio_classifica_com_o_dia_julgado_da_primeira_viva` extrai a atribuição de `_classificar`, que agora lê `insumos_do_piso`, e deixa de fora a atribuição desse dicionário. Confirmei a falha ao executar o teste. [app/ponto/tests/test_dia_da_batida_resto35a3.py:114] [app/ponto/tests/test_dia_da_batida_resto35a3.py:131] [app/ponto/services/cartorio.py:1673] [app/ponto/services/cartorio.py:1738] [nao verificado]

## 1. Bloqueios da a26

O laudo `x_laudo_a26.md`, a entrega do construtor e o recorte de mutantes no Django não constam do material acessível. A correspondência abaixo é inferida dos dois reparos do delta fornecido. A cópia está no diretório do hash solicitado, sem metadados Git para autenticar a árvore contra a base. [nao verificado]

| Reparo identificável | Estado | Linha e teste | [nao verificado]
|---|---|---|
| TSV registra a testemunha escolhida pelo juiz e distingue o teto temporal da janela de vínculo | **Fechado** para os slots cobertos. A PK vem do retorno real. A candidata bruta continua identificada como leitura da sonda quando aplicável. | [app/chamados/management/commands/medir_ramo_slot_celula.py:87] [app/chamados/management/commands/medir_ramo_slot_celula.py:110] [app/ponto/tests/test_dia_da_batida_resto35a8.py:661] [app/chamados/tests/test_medir_ramo_slot_celula.py:66] |
| D5 verifica a impressão atual sem chamar `classificar_dia` | **Parcial.** Os testes cobrem nominal vencido, marcador zero vencido, legado e idempotência. A parcial com fato do bloqueio 1 escapa da matriz. | [app/ponto/services/cartorio.py:1680] [app/ponto/services/cartorio.py:1693] [app/ponto/tests/test_dia_da_batida_resto35a8.py:792] [app/ponto/tests/test_dia_da_batida_resto35a8.py:808] [app/ponto/tests/test_dia_da_batida_resto35a8.py:828] | [nao verificado]

## 2–4. Piso, ponta e impressão

| Entrada | Comparação com a26 |
|---|---|
| Com previsto, sem batida nem realizado | `True` continua exigindo turno encerrado, dia anterior ao piso, falta exigível, ausência de justificativa, de fio vivo, de cobertura integral e de protesto da ponta. Parcial com marco dispensado e nenhum faltante continua nominal. [app/ponto/supra_juiz.py:234] [app/ponto/supra_juiz.py:252] [app/ponto/supra_juiz.py:413] |
| Com previsto e batida, órfã ou realizado | A batida ou o realizado impede `True`. No cartório, órfã conta como batida. O marcador `False` exige previsto zero. [app/ponto/supra_juiz.py:241] [app/ponto/supra_juiz.py:254] [app/ponto/services/cartorio.py:1636] |
| Dispensa de falta de batida ou dia justificado | Continua nominal no ramo pré-adoção. A dispensa de falta não desliga a acusação de cadastro com previsto zero. [app/ponto/supra_juiz.py:252] [app/ponto/supra_juiz.py:258] [app/ponto/services/cartorio.py:1676] |
| Dia em curso ou teto da vigia | Turno em curso barra `True`. Com teto, os dois leitores recebem o recorte dos marcos, `hoje + 1` e encerramento simulado. O ramo sem vínculo e sem fato usa a data de referência, inclusive quando o turno está aberto. [app/ponto/services/cartorio.py:962] [app/ponto/services/cartorio.py:1671] [app/ponto/supra_juiz.py:241] [app/ponto/supra_juiz.py:258] |
| Sem previsto, sem vínculo e sem fato | `False` continua exigindo célula de trabalho sem vínculo, dia anterior a `hoje`, no piso ou depois dele, sem fio e sem cobertura integral. Uma batida atribuída com realizado zero e sem órfã ainda pode cair nesse ramo. [app/ponto/supra_juiz.py:214] [app/ponto/supra_juiz.py:254] [app/ponto/tests/test_dia_da_batida_resto35a8.py:808] |
| Sem previsto, com realizado ou órfã, turno encerrado | Sem cobertura aprovada, `False` segue o ramo de cadastro. Com cobertura aprovada parcial `fora`, marco faltante, sem âncora indefinida e sem vínculo, ocorre a divergência do bloqueio 1. [app/ponto/supra_juiz.py:254] [app/ponto/supra_juiz.py:461] [app/ponto/supra_juiz.py:470] |

**Ponta sem par.** O adiantamento mudaria `None` para `True` se uma ponta **já lavrada** protestasse num dia que cumprisse todos os portões de pré-adoção, inclusive zero realizado e zero batidas. O supra aceita essa ponta da ata sem exigir fato novo. No cartório normal, a ata começa sem `batida_sem_par` e a ponta nova só protesta com fato ou batida, condições que já impedem `True`. Assim, a ordem por si só não muda o marcador gravado nesse caminho. [app/ponto/supra_juiz.py:373] [app/ponto/supra_juiz.py:390] [app/ponto/services/cartorio.py:766] [app/ponto/services/cartorio.py:836] [app/ponto/services/cartorio.py:1738]

**Comparação, lavra e D5.** Na lavra normal, o mesmo `imp` comparado é entregue a `carimbar`. O D5 é outro ato. Ele recompõe a impressão com os insumos atuais e, se ela coincidir, entrega à porta o veredito e os protestos já lavrados para completar o status. O comando D5 não solicita o teto da vigia. Há troca de hash sem troca de fato no bloqueio 1 e na introdução dos marcadores para carimbos nominais legados. O alcance em massa no primeiro giro [nao verificado]. [app/ponto/services/cartorio.py:582] [app/ponto/services/cartorio.py:989] [app/ponto/services/cartorio.py:1689] [app/ponto/services/cartorio.py:2225] [app/ponto/management/commands/lavrar_status_competencia.py:56]

## 5. Escritores, leitores e eixo temporal

| Campos | Escritor e leitor |
|---|---|
| Batida `pk`, `timestamp`, `tipo`, `retratada_em`, `pergunta_origem_id` | A porta de batida cria e altera a marca. A materialização vincula a origem. P13 e C6 leem janelas de instantes e conferem o dia por PK em respostas `hora`. `data_hora` usa o instante declarado. A sonda converte instantes para exibição no fuso local. [app/ponto/registro_batida.py:223] [app/ponto/registro_batida.py:315] [app/chamados/services/materializacao.py:1760] [app/chamados/juizes.py:262] [app/chamados/services/carga_pergunta_viva.py:124] [app/chamados/management/commands/medir_ramo_slot_celula.py:134] |
| `saida_sem_entrada.data`, `hora_tentativa`, `data_evento` | Os dois endpoints escrevem o dia julgado da tentativa e confirmam pela batida gravada antes de emitir a disputa. `hora_tentativa` continua sendo a hora local de `agora`. A emissão abre a pergunta com o dia do turno. O plantio e P13 leem `data_evento` ou a data do contexto legado. [app/api/views.py:628] [app/api/views.py:738] [app/api/views_core.py:617] [app/api/views_core.py:727] [app/chamados/services/disputa_emissao.py:454] [app/chamados/services/materializacao.py:634] |
| Mapa `dias_por_pk`, piso, data de abandono e desvio | O juiz de turnos escreve o mapa por PK e atribui a data local às marcas sem turno reclamante. O signal passa o mapa do save ao cartório. Adesão lê o primeiro valor na ordem de instante e PK. Abandono lê `Turno.data_turno`. Desvio usa o dia julgado e mede minutos desde a meia-noite desse dia. [app/ponto/turnos.py:3114] [app/ponto/turnos.py:3170] [app/ponto/signals.py:28] [app/ponto/signals.py:166] [app/ponto/services/adesao.py:28] [app/ponto/management/commands/marcar_abandono_provisorio.py:57] [app/chamados/services/desvio_escala.py:60] |
| `data`, `trabalha`, `dna`, previsto, realizado, células, órfãs, cobertura e justificativa | A porta da célula grava a data do turno, `trabalha` e DNA. A grade fornece os fatos e aplica os efeitos de ausência e justificativa. O cartório lê os fatos pelo dia da célula. Só a janela de batidas vizinhas da impressão usa datas civis. [app/ponto/portas/celula.py:341] [app/escala/utils.py:1332] [app/escala/utils.py:1943] [app/escala/utils.py:2214] [app/ponto/services/cartorio.py:1590] [app/ponto/services/cartorio.py:1636] |
| `ata`, `protestos`, `veredito`, `impressao`, `julgada_em`, status e rótulo | A lavra grava ata, protestos e veredito. `carimbar` grava impressão, instante e insumos. Cartório e D5 leem o carimbo. A porta de folha lê o veredito e os protestos. [app/ponto/portas/celula.py:1197] [app/ponto/portas/celula.py:1282] [app/ponto/portas/celula.py:1374] [app/ponto/services/cartorio.py:1644] [app/folha/export.py:1428] |
| Dia da jornada financeira, partição FT e detalhe | O motor escreve `dia_da_jornada` por identidade do período. A projeção FT e o DIFF leem esse mapa. A regra publica os pares de pontualidade e o dia de trabalho usados no cálculo. O fuso configurado na cópia é `America/Sao_Paulo`, com `USE_TZ=True`. [app/ponto/motor_calculo_v2.py:2744] [app/ponto/calculador/alimentacao.py:370] [app/ponto/management/commands/diff_calculador.py:157] [app/ponto/calculador/regras.py:765] [app/config/settings/base.py:94] |

## 6–7. Autoridade e testes [nao verificado]

- **Sobra decisão paralela.** O marcador antecipa uma regra que ainda pode sair por outro ramo do classificador, como no bloqueio 1. `reconciliar_grade` também escolhe a primeira batida viva para o piso em linha própria, embora use o mesmo mapa julgado. O delta estreita um `except` existente em P13, deixando a seleção e a leitura do mapa fora dele. Acrescenta transporte do mapa pelo signal e reaproveitamento da carga na grade. O patch fornecido não traz hunk em `motor_calculo_v2.py`. Igualdade byte a byte com `main` [nao verificado]. [app/ponto/supra_juiz.py:254] [app/ponto/supra_juiz.py:470] [app/ponto/management/commands/reconciliar_grade.py:94] [app/chamados/juizes.py:833] [app/ponto/signals.py:166] [app/escala/utils.py:1638]
- **Mutante sobrevivente confirmado no recorte executado.** Removi em memória `not protesto_da_ponta` do portão do furo e os 33 testes selecionados passaram. Remover `falta_batida_exigivel` do marcador `True` fez falhar `test_dia_antes_da_admissao`. O recorte maior rodou 58 testes, com a falha do bloqueio 2 e um erro ambiental de importação de `django.test`. A suíte Django completa [nao verificado]. [app/ponto/supra_juiz.py:241] [app/ponto/supra_juiz.py:252] [app/chamados/tests/test_o66_classe_c_memoria.py:242] [app/ponto/tests/test_dia_da_batida_resto35a3.py:131] [app/core/tests/test_tripwire_contagem_de_pendencia.py:40] [nao verificado]
- **Prova alterada e dublês.** O selo da saída vinculada em D+1 ganhou uma entrada em D e deixou de provar a saída isolada da fixture anterior. Há testes C6 que injetam o mapa de dias, inclusive com `create=True`, portanto cobrem a seleção da testemunha sob um mapa fornecido. O teste D5 em memória também simula o retorno da porta na aplicação válida. O teste Django de competência entregue preserva a comparação das fotos e verifica status, rótulos e ausência de classificação. [app/chamados/tests/test_selo_batida_com_origem.py:97] [app/chamados/tests/test_c6_p13_sem_banco.py:67] [app/chamados/tests/test_c6_p13_sem_banco.py:88] [app/ponto/tests/test_dia_da_batida_resto35a8.py:818] [app/ponto/tests/test_e3_status_lavrado.py:287] [nao verificado]

## 8. Folha e TXT

**O diff pode mudar quem entra num TXT futuro.** Se o dia julgado da primeira marca recuar até a data da célula, `FURO_PRE_ADOCAO` pode virar `FURO_SEM_COBRANCA`, como prova o teste do carimbo legado. O primeiro código é dispensado na retenção do espelho. O segundo pode reter o colaborador, e a montagem do TXT só inclui quem passou pela classificação. As rubricas do mensal continuam vindo do fechamento. A projeção FT alterada também tem leitor na lavra de `DiaPago` versão `oraculo`, em sombra. Valor de rubrica alterado, TXT vigente alterado e movimento em competência exportada, inclusive 09/2026, [nao verificado]. [app/ponto/tests/test_dia_da_batida_resto35a8.py:211] [app/ponto/supra_juiz.py:49] [app/folha/export.py:1373] [app/folha/export.py:1084] [app/folha/export.py:822] [app/ponto/services/fechamento.py:747] [app/ponto/services/fechamento.py:1476] [nao verificado]

## FILA

- A cópia registra 30 sítios `J` no censo. Enquanto houver dívida registrada, a célula estrutural segue vermelha. O fallback civil de `_dia_de` e a busca `data_hora` que inspeciona só a primeira candidata bruta também já estavam na base fornecida. [app/ponto/tests/test_contract_no_batida_date.py:413] [app/ponto/tests/test_contract_no_batida_date.py:569] [app/ponto/services/dia_pago.py:109] [app/chamados/juizes.py:897]

## 12/12 17:51 · sessao 6c81fb1092e2 · LIMPEZA-3-DISCO-1212-1318 · censo · origem=Code

RESUMO: bloqueia 37 | proximo: reconferir no host as 40 marcadas SAI e publicar o lote final no RELATO | onde: x_aval_1745.txt:1

ITEM wt-codex-abono-x-saida-antecipada-045441 | FICA | ABONO-X-SAIDA-ANTECIPADA | app/docs/RELATO.md:8080 vincula a volta 15 à cópia; app/docs/RELATO.md:3372 registra a inteira de pouso c23b vermelha | Fecho vigente após o pouso c1d [nao verificado]  
ITEM wt-codex-abono-x-saida-antecipada-204203 | FICA | ABONO-X-SAIDA-ANTECIPADA | app/docs/RELATO.md:2389 vincula a recomposição c23 à cópia; app/docs/RELATO.md:2395–2396 registra aprovação condicionada à inteira de pouso | Fecho da c23 [nao verificado]  
ITEM wt-codex-abono-x-saida-antecipada-235957 | FICA | ABONO-X-SAIDA-ANTECIPADA | app/docs/RELATO.md:3795 vincula a fatia da madrugada D+1 à cópia; app/docs/RELATO.md:3372 registra tentativa de pouso posterior vermelha | Fecho vigente da fatia [nao verificado]  
ITEM wt-codex-classe-d-na-frente-da-e4d-200048 | FICA | CLASSE-D-NA-FRENTE-DA-E4D | app/docs/RELATO-ARQUIVO.md:57931,57941 vincula a c4 residual à cópia; 16630e80c é o pouso anterior | Fecho da c4 residual [nao verificado]  
ITEM wt-codex-codex-constroi-motor-163727 | SAI | CODEX-CONSTROI-MOTOR | app/docs/RELATO-ARQUIVO.md:56750,56762 vincula a P4 à cópia e registra sua incorporação na volta antiga; app/docs/RELATO-ARQUIVO.md:56856,56961 registra a substituição dessa volta pela opção A e o pouso 279aac944 |  
ITEM wt-codex-codigo-dominio-valido-013223 | SAI | CODIGO-DOMINIO-VALIDO | app/docs/RELATO-ARQUIVO.md:57190 vincula a c3 à cópia; app/docs/RELATO-ARQUIVO.md:57079 registra smoke verde e obra no ar em 3545ebc07 |  
ITEM wt-codex-custo-de-coordenacao-obra-pronta-acorda-084809 | FICA | CUSTO-DE-COORDENACAO-OBRA-PRONTA-ACORDA | app/docs/RELATO.md:7690 vincula a c3g à cópia; app/docs/BACKLOG.md:2422 registra reabertura após cef444531 | tf2 reprovada e questão em aberto em app/docs/RELATO.md:187,268  
ITEM wt-codex-custo-de-coordenacao-obra-pronta-acorda-130703 | FICA | CUSTO-DE-COORDENACAO-OBRA-PRONTA-ACORDA | app/docs/RELATO.md:2919,2949 vincula a tv1b à cópia e registra o pouso c5c0b573a | A volta posterior tf2 foi reprovada, com questão em aberto em app/docs/RELATO.md:187,268  
ITEM wt-codex-custo-de-coordenacao-obra-pronta-acorda-161013 | FICA | CUSTO-DE-COORDENACAO-OBRA-PRONTA-ACORDA | app/docs/RELATO.md:3461 vincula a sha_c1 à cópia; app/docs/BACKLOG.md:2422 registra a reabertura | tf2 reprovada e questão em aberto em app/docs/RELATO.md:187,268  
ITEM wt-codex-e4c-f5-82-falta-042408 | SAI | E4C-F5-82-FALTA | app/docs/RELATO.md:8057 vincula a c13 à cópia; app/docs/RELATO.md:3247,3283 confirma obra fechada em c28aaafc6 |  
ITEM wt-codex-e4c-f5-82-falta-063557 | SAI | E4C-F5-82-FALTA | app/docs/RELATO-ARQUIVO.md:58423 vincula a c7 à cópia; app/docs/RELATO.md:3247,3283 confirma obra fechada em c28aaafc6 |  
ITEM wt-codex-e4c-f5-82-falta-225433 | SAI | E4C-F5-82-FALTA | app/docs/RELATO.md:3435 vincula a c26 à cópia; app/docs/RELATO.md:3223,3247 confirma integração da c26e e obra fechada em c28aaafc6 |  
ITEM wt-codex-e4c-f5-instante-101711 | FICA | E4C-F5-INSTANTE [nao verificado] | app/docs/BACKLOG.md:2406 registra o pouso eb3611186 | Vínculo desta cópia com a volta encerrada [nao verificado]  
ITEM wt-codex-e4c-f5-instante-102848 | SAI | E4C-F5-INSTANTE | app/docs/RELATO-ARQUIVO.md:57226,57235 vincula a os6c à cópia; app/docs/BACKLOG.md:2406 registra obra pousada em eb3611186 |  
ITEM wt-codex-e4c-f5-instante-151647 | SAI | E4C-F5-INSTANTE | app/docs/RELATO-ARQUIVO.md:57477 vincula a a6 à cópia; app/docs/RELATO-ARQUIVO.md:57520 registra o pouso da a6 em eb3611186 |  
ITEM wt-codex-e4c-f8-195512 | SAI | E4C-F8 | app/docs/RELATO-ARQUIVO.md:57928 vincula a c1 à cópia; app/docs/BACKLOG.md:2453 registra o pouso 6d43fe48f e o fecho da fila 3 |  
ITEM wt-codex-e4c-f8-fila-pos-pouso-005500 | SAI | E4C-F8-FILA-POS-POUSO | app/docs/RELATO.md:2597 vincula f7e24fe4a à cópia; app/docs/RELATO.md:3022 registra o pouso da c17 em cbbf2c37b |  
ITEM wt-codex-e4c-f8-fila-pos-pouso-015822 | SAI | E4C-F8-FILA-POS-POUSO | app/docs/RELATO.md:1814,519 vincula a c24 1d60ff0ff à cópia e ao comboio; app/docs/RELATO.md:628,1356 confirma pouso afd0dd520 |  
ITEM wt-codex-e4c-f8-fila-pos-pouso-020122 | FICA | E4C-F8-FILA-POS-POUSO, item 5B | app/docs/RELATO.md:1866,1852 vincula a c22 à cópia e registra aprovação com pouso condicionado à sombra | Pouso ou encerramento do item 5B [nao verificado]  
ITEM wt-codex-e4c-f8-fila-pos-pouso-020556 | FICA | E4C-F8-FILA-POS-POUSO, item 5A | app/docs/RELATO.md:1885,1890 vincula a c21 à cópia e registra construção e suite lançada | Pouso ou encerramento do item 5A [nao verificado]  
ITEM wt-codex-e4c-f8-fila-pos-pouso-114210 | SAI | E4C-F8-FILA-POS-POUSO | app/docs/RELATO.md:2872,2876,2894 vincula a c17 certificada à cópia; app/docs/RELATO.md:3022 registra o pouso em cbbf2c37b |  
ITEM wt-codex-e4c-f8-fila-pos-pouso-131838 | SAI | E4C-F8-FILA-POS-POUSO | app/docs/RELATO.md:7926,8230 vincula as voltas da guarda do passivo à cópia; cbbf2c37b pousa a guarda em uma função, com deploy registrado em app/docs/RELATO.md:3022 |  
ITEM wt-codex-e4c-f8-fila-pos-pouso-150316 | SAI | E4C-F8-FILA-POS-POUSO | app/docs/RELATO.md:2501 vincula a c16 5fa0f62d0 à cópia; app/docs/BACKLOG.md:2454 registra a c17 aprovada e pousada em cbbf2c37b |  
ITEM wt-codex-e4d-contrato-rota-b-010240 | FICA | E4D-CONTRATO-ROTA-B | app/docs/RELATO-ARQUIVO.md:57772 vincula a c5 à cópia; app/docs/RELATO-ARQUIVO.md:57874,57881 registra re-pouso, smoke incompleto e marco fechado | Fecho do smoke [nao verificado]; registros de fecho e de pendência coexistem  
ITEM wt-codex-e4d-contrato-rota-b-032509 | FICA | E4D-CONTRATO-ROTA-B [nao verificado] | app/docs/RELATO-ARQUIVO.md:57874,57881 registra re-pouso, smoke incompleto e marco fechado | Vínculo desta cópia e fecho do smoke [nao verificado]  
ITEM wt-codex-e4d-contrato-rota-b-174640 | FICA | E4D-CONTRATO-ROTA-B | app/docs/BACKLOG.md:1976 e app/docs/RELATO-ARQUIVO.md:57127,57131 vinculam a cópia à matriz e ao schema; app/docs/BACKLOG.md:837,1346 registra smoke devido e fatia posterior | Fecho da volta da cópia [nao verificado]  
ITEM wt-codex-e4d-contrato-rota-b-175834 | FICA | E4D-CONTRATO-ROTA-B | app/docs/RELATO-ARQUIVO.md:57546 vincula a c2 à cópia; app/docs/RELATO-ARQUIVO.md:57874,57881 registra re-pouso, smoke incompleto e marco fechado | Fecho do smoke [nao verificado]; registros de fecho e de pendência coexistem  
ITEM wt-codex-feriado-botao-cortado-090709 | FICA | FERIADO-BOTAO-FAIXA, fatia de FERIADO-BOTAO-CORTADO | app/docs/RELATO-ARQUIVO.md:57145,57153 vincula a cópia à faixa e deixa RED e pouso pendentes; app/docs/RELATO-ARQUIVO.md:57407 ainda registra espera pelo RED | Fecho da fatia da faixa [nao verificado]  
ITEM wt-codex-feriado-botao-cortado-112417 | FICA | FERIADO-BOTAO-CORTADO [nao verificado] | app/docs/RELATO-ARQUIVO.md:57170 fecha o smoke do pouso 627303c71 e abre a fatia da faixa | Vínculo desta cópia com a volta encerrada [nao verificado]  
ITEM wt-codex-feriado-sem-limite-do-suprimido-003136 | SAI | FERIADO-SEM-LIMITE-DO-SUPRIMIDO | app/docs/RELATO.md:4470 vincula a c4 à cópia; app/docs/BACKLOG.md:2128 registra pouso 03e430f59, com o restante encaminhado à L097 |  
ITEM wt-codex-feriado-sem-limite-do-suprimido-183443 | SAI | FERIADO-SEM-LIMITE-DO-SUPRIMIDO | app/docs/RELATO-ARQUIVO.md:57575 vincula a c9 à cópia; app/docs/RELATO-ARQUIVO.md:58555 registra a c11p no ar em 03e430f59 |  
ITEM wt-codex-feriado-um-juiz-121621 | SAI | FERIADO-UM-JUIZ | app/docs/RELATO-ARQUIVO.md:56615 vincula a c1 à cópia; app/docs/RELATO-ARQUIVO.md:57293,57301 registra pouso a497c0cce e apply 4/4 com hash das exportadas igual |  
ITEM wt-codex-feriado-um-juiz-152427 | SAI | FERIADO-UM-JUIZ | app/docs/RELATO-ARQUIVO.md:56716 vincula a volta à cópia; app/docs/RELATO-ARQUIVO.md:57293,57301 registra pouso a497c0cce e apply 4/4 com hash das exportadas igual |  
ITEM wt-codex-fim-de-semana-ja-os-6-do-retrato-080355 | SAI | FIM-DE-SEMANA-JA-OS-6-DO-RETRATO | app/docs/RELATO.md:3736 vincula a c1_balde à cópia; app/docs/RELATO.md:3095,1707 registra pouso a062568df e PROXIMO fechado |  
ITEM wt-codex-fim-de-semana-ja-os-6-do-retrato-105023 | SAI | FIM-DE-SEMANA-JA-OS-6-DO-RETRATO | app/docs/RELATO-ARQUIVO.md:58653 vincula a volta à cópia; app/docs/RELATO.md:3095,1707 registra pouso a062568df e PROXIMO fechado |  
ITEM wt-codex-fim-de-semana-ja-os-6-do-retrato-132326 | FICA | FIM-DE-SEMANA-JA-OS-6-DO-RETRATO [nao verificado] | app/docs/RELATO.md:3095 registra o pouso a062568df | Vínculo desta cópia com a volta encerrada [nao verificado]  
ITEM wt-codex-fim-de-semana-ja-os-6-do-retrato-142255 | SAI | FIM-DE-SEMANA-JA-OS-6-DO-RETRATO | app/docs/RELATO-ARQUIVO.md:58517 vincula a r1 reduzida à cópia; app/docs/RELATO.md:3095,1707 registra pouso a062568df e PROXIMO fechado |  
ITEM wt-codex-fim-de-semana-ja-os-6-do-retrato-155051 | SAI | FIM-DE-SEMANA-JA-OS-6-DO-RETRATO | app/docs/RELATO.md:2131 vincula a recomposição c7 à cópia; app/docs/RELATO.md:3095,1707 registra pouso a062568df e PROXIMO fechado |  
ITEM wt-codex-fim-de-semana-ja-os-6-do-retrato-175612 | SAI | FIM-DE-SEMANA-JA-OS-6-DO-RETRATO | app/docs/RELATO.md:2231 vincula a c9b à cópia; app/docs/RELATO.md:3095,1707 registra pouso a062568df e PROXIMO fechado |  
ITEM wt-codex-fim-de-semana-ja-os-6-do-retrato-192108 | SAI | FIM-DE-SEMANA-JA-OS-6-DO-RETRATO | app/docs/RELATO.md:2407,2416 vincula a c13 à cópia; app/docs/RELATO.md:3095,1707 registra pouso a062568df e PROXIMO fechado |  
ITEM wt-codex-fim-de-semana-ja-os-6-do-retrato-225526 | SAI | FIM-DE-SEMANA-JA-OS-6-DO-RETRATO | app/docs/RELATO.md:3435 vincula a c15t à cópia; app/docs/RELATO.md:3095,1707 registra pouso a062568df e PROXIMO fechado |  
ITEM wt-codex-fio-dup-023554 | FICA | FIO-DUP [nao verificado] | app/docs/RELATO.md:3389 registra o pouso da c14 em be537f593 | Vínculo desta cópia com a volta encerrada [nao verificado]  
ITEM wt-codex-fio-dup-084834 | SAI | FIO-DUP | app/docs/RELATO.md:3689,3691 vincula as c3–c4 à cópia; app/docs/RELATO.md:3389,3283 confirma c14 pousada em be537f593 e ancestral do HEAD |  
ITEM wt-codex-fio-dup-143112 | SAI | FIO-DUP | app/docs/RELATO.md:2439 vincula a c13 à cópia; app/docs/RELATO.md:3389,3283 confirma c14 pousada em be537f593 e ancestral do HEAD |  
ITEM wt-codex-fio-dup-225247 | SAI | FIO-DUP | app/docs/RELATO.md:3443 vincula a c14 recomposta à cópia; app/docs/RELATO.md:3389 confirma pouso be537f593 e deploy ok |  
ITEM wt-codex-fio-dup-bug31-pai-001123 | SAI | FIO-DUP-BUG31-PAI | app/docs/RELATO.md:3375 vincula a c1 à cópia; app/docs/RELATO.md:3146 registra o pouso 212742e70 com deploy ok |  
ITEM wt-codex-o30-lote-minima-212251 | FICA | O30-LOTE-MINIMA | app/docs/RELATO-ARQUIVO.md:55992 vincula a cópia; 59600163c registra pouso da c2; app/docs/BACKLOG.md:2412 deixa smoke devido | Fecho do smoke da tela [nao verificado]  
ITEM wt-codex-pista3-na-esteira-131109 | FICA | PISTA3-NA-ESTEIRA | app/docs/RELATO.md:3565 vincula a c20 à cópia; app/docs/RELATO.md:3459,2195 registra d7c36fda1 no ar sem efeito | Primeiro efeito da volta [nao verificado]  
ITEM wt-codex-raiz-da-disputa-17-sem-porta-122356 | SAI | RAIZ-DA-DISPUTA-17-SEM-PORTA | app/docs/RELATO-ARQUIVO.md:58730 vincula a c1 à cópia; app/docs/RELATO-ARQUIVO.md:58993–58994 registra pouso 7313080f5 e encaminha o restante à RAIZ-DA-DISPUTA-FILA |  
ITEM wt-codex-ramo2-heranca-vao-000938 | SAI | RAMO2-HERANCA-VAO | app/docs/RELATO.md:7645 vincula a c20c à cópia; app/docs/RELATO.md:8428,658 registra pouso 54f9b267e e restauração do hash da competência 09 pela REGEN |  
ITEM wt-codex-ramo2-heranca-vao-101859 | SAI | RAMO2-HERANCA-VAO | app/docs/RELATO.md:7756 vincula a recomposição c22 à cópia; app/docs/RELATO.md:8428,658 registra pouso 54f9b267e e restauração do hash da competência 09 pela REGEN |  
ITEM wt-codex-ramo2-heranca-vao-150705 | SAI | RAMO2-HERANCA-VAO | app/docs/RELATO.md:4032 vincula a c7 à cópia; app/docs/RELATO.md:8428,658 registra pouso 54f9b267e e restauração do hash da competência 09 pela REGEN |  
ITEM wt-codex-ramo2-heranca-vao-184823 | SAI | RAMO2-HERANCA-VAO | app/docs/RELATO.md:3194 vincula a c7d à cópia; app/docs/RELATO.md:8428,658 registra pouso 54f9b267e e restauração do hash da competência 09 pela REGEN |  
ITEM wt-codex-retrato-pdf-corta-por-que-012113 | FICA | RETRATO-PDF-CORTA-POR-QUE, c1 | app/docs/RELATO-ARQUIVO.md:57001,57005,57009 vincula a c1 à cópia e registra GREEN com itens incompletos | Fecho da c1 [nao verificado]  
ITEM wt-codex-retrato-pdf-corta-por-que-062609 | SAI | RETRATO-PDF-CORTA-POR-QUE, item 2 | app/docs/RELATO-ARQUIVO.md:57160 vincula o item 2 à cópia; app/docs/RELATO-ARQUIVO.md:57202 registra o item no ar em b82a5ef08 |  
ITEM wt-codex-rota-pista-primeiro-152634 | FICA | ROTA-PISTA-PRIMEIRO [nao verificado] | app/docs/RELATO.md:3256 registra o pouso da c15 em e4dc3c948 | Vínculo desta cópia com a volta encerrada [nao verificado]  
ITEM wt-codex-situacao-leitor-cru-050637 | SAI | SITUACAO-LEITOR-CRU | app/docs/RELATO.md:8086 vincula a c1 à cópia; app/docs/RELATO.md:2350 registra pouso c06ed46c7 com deploy ok |  
ITEM wt-codex-tela-volta-ao-contexto-155630 | FICA | TELA-VOLTA-AO-CONTEXTO [nao verificado] | app/docs/RELATO.md:3283 confirma encerramento após o re-pouso aea235ee5 | Vínculo desta cópia com a volta encerrada [nao verificado]  
ITEM wt-codex-tela-volta-ao-contexto-184835 | SAI | TELA-VOLTA-AO-CONTEXTO | app/docs/RELATO.md:2344 vincula a c3 à cópia; app/docs/RELATO.md:3197,3283 confirma pronto cumprido e obra encerrada em aea235ee5 |  
ITEM wt-codex-tela-volta-ao-contexto-225745 | FICA | TELA-VOLTA-AO-CONTEXTO [nao verificado] | app/docs/RELATO.md:3283 confirma encerramento após o re-pouso aea235ee5 | Vínculo desta cópia com a volta encerrada [nao verificado]  
ITEM wt-codex-vermelho-de-base-0612-2210-050807 | FICA | VERMELHO-DE-BASE-0612-2210 | app/docs/RELATO.md:1412 vincula a c13 à cópia; app/docs/BACKLOG.md:2864 registra pouso 57bd90790 e nova fatia Fatia2RegistroTest | Fecho da fatia posterior [nao verificado]  
ITEM wt-codex-vermelho-de-base-0612-2210-060351 | FICA | VERMELHO-DE-BASE-0612-2210 | app/docs/RELATO.md:1384 vincula a c14 à cópia; app/docs/BACKLOG.md:2864 registra pouso 57bd90790 e nova fatia Fatia2RegistroTest | Fecho da fatia posterior [nao verificado]  
ITEM wt-codex-vermelho-de-base-0612-2210-130625 | FICA | VERMELHO-DE-BASE-0612-2210, Fatia2RegistroTest | app/docs/RELATO.md:1272 vincula a f2c1 à cópia; app/docs/RELATO.md:1252 registra teste da fatia verde e investigação da falha restante | Pouso ou encerramento da f2c1 [nao verificado]  
ITEM wt-codex-vermelho-de-base-0612-2210-144435 | FICA | VERMELHO-DE-BASE-0612-2210 [nao verificado] | app/docs/BACKLOG.md:2864 registra pouso 57bd90790 e fatia posterior | Vínculo e fecho da volta desta cópia [nao verificado]  
ITEM wt-codex-vermelho-de-base-0612-2210-155600 | FICA | VERMELHO-DE-BASE-0612-2210, fav3 | app/docs/RELATO.md:1224–1225 vincula a fav3 à cópia e registra recomposição após reprovação | Pouso ou encerramento da fav3 [nao verificado]  
ITEM wt-codex-vermelho-de-base-0612-2210-183357 | FICA | VERMELHO-DE-BASE-0612-2210 [nao verificado] | app/docs/BACKLOG.md:2864 registra pouso 57bd90790 e fatia posterior | Vínculo e fecho da volta desta cópia [nao verificado]  
ITEM wt-comboio-0412-0350 | FICA | CUSTO-DE-COORDENACAO-B3-POR-EFEITO + ESCALA-NAO-DESCREVE + FIO-DUP-BUG31-PAI + INTERVALO-PRE-ASSINALADO-CONTRATO | app/docs/RELATO.md:3094,3146 vincula a cópia às quatro obras e registra 4/4 pousadas | INTERVALO-PRE-ASSINALADO-CONTRATO segue na ORDEM VIVA em app/docs/BACKLOG.md:8–9  
ITEM wt-comboio-atomicidade-alarme-0201 | FICA | [nao verificado] | x_prova_host.tsv:68 lista a cópia | Composição e encerramento do comboio [nao verificado]  
ITEM wt-comboio-clear-vigia-182704 | FICA | CLEAR-NAO-PARA-A-NOITE + VIGIA-DISCO [nao verificado para esta cópia] | app/docs/RELATO.md:4211 descreve a composição registrada; app/docs/RELATO-ARQUIVO.md:55927–55928 e app/docs/RELATO.md:3464 registram ambos os pousos e efeitos | Vínculo do checkout 182704 com a composição certificada [nao verificado]  
ITEM wt-comboio-fuj-f4-fds-101037 | FICA | FERIADO-UM-JUIZ + CUSTO-DE-COORDENACAO F4 + FDS-FERIAS-COM-BATIDA-PORTA | app/docs/RELATO-ARQUIVO.md:57211,57220 registra composição e separação; app/docs/RELATO-ARQUIVO.md:57293 e app/docs/BACKLOG.md:2343 registram os pousos de FUJ e FDS | Fecho integral da F4 [nao verificado]; app/docs/RELATO-ARQUIVO.md:58920,58952 ainda registra sobra e bloqueios  
ITEM wt-comboio-os6-grade-182903 | FICA | OS6-BOTAO-DO-DIA + GRADE-FONTE-EM-DADOS [nao verificado para esta cópia] | app/docs/RELATO.md:260 registra uma composição das duas obras; app/docs/RELATO.md:399–400 registra os dois pousos | Vínculo do checkout 182903 com a composição 050071d4f [nao verificado]  
ITEM wt-comboio-os6-grade-185720 | SAI | OS6-BOTAO-DO-DIA + GRADE-FONTE-EM-DADOS | app/docs/RELATO.md:273,315 vincula a composição à cópia e registra sua substituição; app/docs/RELATO.md:399–400 confirma ambas pousadas em e9e0f3e0e e 3564c24e1 |  
ITEM wt-e4c-f5-instante-181816 | SAI | E4C-F5-INSTANTE | app/docs/RELATO.md:4219 vincula a c1 à cópia; app/docs/BACKLOG.md:2406 registra obra pousada em eb3611186 |  
ITEM wt-e4c-f8-sobre-main-204121 | SAI | E4C-F8-FILA-POS-POUSO | app/docs/RELATO.md:8438 vincula o ensaio c14q à cópia; app/docs/BACKLOG.md:2454 registra a guarda aprovada na c17 e pousada em cbbf2c37b |  
ITEM wt-e4c-f8-sobre-main-235108 | SAI | E4C-F8-FILA-POS-POUSO | app/docs/RELATO.md:2532 vincula o ensaio c16 à cópia; app/docs/BACKLOG.md:2454 registra a c17 aprovada e pousada em cbbf2c37b |  
ITEM wt-instrumento-so-com-efeito-151429 | FICA | INSTRUMENTO-SO-COM-EFEITO | app/docs/RELATO.md:3491 vincula a cópia; app/docs/RELATO.md:2240,3200 registra 0dc008ed3 no ar sem efeito | Primeiro efeito medido [nao verificado]  
ITEM wt-suite-roteia-f2-200113 | FICA | SUITE-ROTEIA-F2 [nao verificado para esta cópia] | app/docs/RELATO-ARQUIVO.md:55969 registra pouso a6e4ed534; app/docs/RELATO.md:3465 registra no ar sem efeito | Vínculo nominal e primeiro efeito [nao verificado]

TOTAL SAI=40 FICA=37

## 12/12 17:47 · sessao 12569ec2cc85 · FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO · leitura · origem=Code

RESUMO: achado | proximo: construir a c91 com admissão do legado pela chave do fato e DIFF por ID | onde: app/chamados/reconciliador.py:1814

**A menor cura é admitir o legado sem pedido financeiro pela chave do fato, sob as travas da fila, e entregar a célula vigente aos leitores que já existem.** Dos 84 pendentes com célula, 49 têm carimbo posterior. Para 33 deles a sonda achou um evento posterior do mesmo fato, e para 16 ela não achou nenhum. Esses 16 cobrem quatro dias de colaborador. A prova por sucessora deixa esses quatro dias sem entrada nas etapas recortadas pelo lote. (x_medida_sucessao.txt:55, :71; x_sonda_sucessao.py.txt:8; app/chamados/reconciliador.py:1814, :1848, :1864)

## 1. Como o carimbo anda sem evento

- **Main.** `carimbar` atualiza `julgada_em` e `insumos_em` quando muda o que o cartório viu ou quando falta carimbo. Passa `lavrados` separadamente a `salvar_e_emitir`. O `save` ocorre, mas o `INSERT` depende de `veredito` ou `ata` em `lavrados`. O emissor da main grava célula, colaborador, dia e, quando recebido, pedido de recálculo. (x_main_porta_celula.py.txt:1053, :1067, :1094, :1099, :1354, :1367, :1374)
- **c90.** O cartório chama `lavrar_veredito(save=False)` e entrega os campos retornados a `carimbar`. A mesma separação entre carimbo e emissão continua na porta. O selo `test_carimbar_sem_lavra_nao_emite` exige zero eventos nesse caminho. **O carimbo sem emissão é regra. O defeito da c90 é usar o avanço do carimbo para recusar também o legado que só levou a chave do fato.** (app/ponto/services/cartorio.py:1518, :1543, :2184, :2213; app/ponto/portas/celula.py:1155, :1330, :1333, :1339, :1609, :1618; app/ponto/tests/test_o_outbox_celula.py:81; app/chamados/reconciliador.py:1928)
- **O que os 16 demonstram.** A sonda confere a chave e procura outro evento criado a partir do maior dos cinco carimbos. Ela demonstra a ausência desse evento no retrato fornecido. Qual operação moveu o carimbo de cada ID, qual campo mudou e se foi o ramo de `carimbar` em cada caso ficam **[nao verificado]**. A impressão dos horários perde os microssegundos, embora a comparação use os timestamps completos. (x_sonda_sucessao.py.txt:7, :8, :12, :25; x_medida_sucessao.txt:55, :70)

## 2. O que o legado consome

| Efeito | Fonte efetiva |
|---|---|
| Rejunção e perguntas | A rejunção das perguntas usa os dias admitidos e relê as células do colaborador. A fábrica também relê por colaborador e dia, deduplica os dias e usa a ata, o veredito e as perguntas existentes. A absolvição consulta a célula ligada à pergunta e o juiz vigente. (app/chamados/rejuncao.py:119, :130; app/chamados/services/fabrica_da_celula.py:178, :288; app/chamados/reconciliador.py:847, :899, :930) |
| Chamados e órfãs | CSF busca as células vigentes dos dias do lote e consulta `pode_executar_csf`. A absolvição relê a célula do dia estruturado. O lastro cruza os marcos nomeados no chamado com as lâmpadas da ata atual. A premissa comum consulta os fatos atuais. Os efeitos dependentes da admissão continuam sujeitos à catraca da unidade. (app/chamados/reconciliador.py:72, :1317, :1467, :2126, :2147, :2171, :2240; app/ponto/services/lastro.py:181, :442) |
| Ponta pequena | O lote fornece os dias e o instante usado em cada dia. A decisão lê o limite da empresa, o encerramento e os minutos do espelho corrente. A recusa automática tem sua própria deduplicação e não dispara recálculo mensal. (app/ponto/services/ponta_pequena.py:68, :83, :110; app/ponto/portas/he.py:317, :336, :384) |
| Mensal | Pedido explícito passa pela etapa financeira própria. Uma relavra efetiva no consumo pode publicar uma origem nova e entregar pedido durável pela porta. O legado puro fornece o dia, sem fornecer política, opção de despacho ou origem mensal. (app/chamados/reconciliador.py:129, :1723, :1934, :1982; app/ponto/portas/celula.py:1235, :1245, :1344, :1352) |

A prova exigida para o ramo legado é a **identidade do fato**. A fila e a célula precisam ser relidas no mesmo alias/schema sob trava, com igualdade de `celula_id`, `colaborador_id` e `data`. `pedido_recalculo` precisa ser `None` para esse ramo. A foto canônica continua sendo exigida onde existe `politica_lavra`. Um carimbo posterior diz quando a célula mudou. O evento legado carrega a chave que permite encontrar a célula de agora. (app/escala/models.py:1859, :1872; app/ponto/portas/celula.py:123, :1156, :1176; app/chamados/reconciliador.py:1793, :1805, :1908, :1934)

## 3. O que os testes da c90 já exigem [nao verificado]

| Teste | Recusa escrita e resposta da c91 | [nao verificado]
|---|---|
| `legado_sem_celula_identificavel_fica_pendente` | A célula original foi apagada. A nova célula do mesmo dia tem outro ID. Mantém pendência, tentativa `+1`, erro de vínculo e zero pedido da relavra. (app/ponto/tests/test_folha_online_defasagem.py:177) |
| `despertar_de_outra_celula_nao_leva_o_legado_sem_vinculo` e `despertar_valido_nao_admite_celula_do_legado_ambiguo` | O motivo escrito é impedir carona no despertar de **outra célula**. As duas fixtures dão ao legado a chave correta de A e o tornam recusado pelo relógio. Muda essa expectativa. Para preservar o teste de isolamento, usar chave inválida em A e manter B válida. Em um caso positivo separado, A entra pelo seu próprio evento legado. (app/ponto/tests/test_folha_online_defasagem.py:229; app/ponto/tests/test_folha_online_defasagem_c27_fila.py:241; app/chamados/reconciliador.py:1912, :1928) |
| `lastro_espera_a_lavra_da_celula_que_acendeu_o_marco` | O motivo escrito é que A só fecha e ganha nota após sua própria admissão, enquanto B entrega seu pedido. A fixture usa carimbo posterior para recusar uma chave correta. Muda a expectativa dessa fixture. Fica o selo direto de que lastro fora da unidade não fecha nem anota, e de que duas passadas sobre A admitida deixam uma nota. (app/ponto/tests/test_folha_online_defasagem.py:250, :275; app/ponto/tests/test_folha_online_defasagem_c27_fila.py:493, :543) |
| `alias_e_schema_do_evento_precisam_ser_os_da_unidade` | Política publicada de outra conexão ou schema deixa o chamado aberto e o ID pendente com `+1` e erro de vínculo. Mantém. Os demais formatos de política inválida, a presença de `despacho_suspenso` no legado e o pedido explícito sem vínculo vigente devem ganhar casos diretos no RED novo. (app/ponto/tests/test_folha_online_defasagem.py:709; app/chamados/reconciliador.py:1917, :1928, :2001) |

## 4. Destino dos 84 e primeira passada

A base é **34 atuais sem pedido, 1 atual com pedido, 33 defasados com candidato posterior e 16 defasados sem candidato**, todos com zero tentativas. Dos 48 IDs detalhados, dois já tinham baixa e estão fora dos 84. Para a tabela, “entra” significa elegibilidade se a linha ainda estiver pendente no corte e passar pelas guardas. A sonda não expõe o JSON dos 38 pendentes que ficaram só no agregado e usa a verdade booleana do JSON para classificar `sem_pedido`. A c90 distingue `None` dos demais valores. (x_medida_sucessao.txt:4, :35, :36, :53, :54, :71; x_sonda_sucessao.py.txt:21, :29; app/chamados/reconciliador.py:1705, :1934)

| Opção | Destino dos 84 originais e efeitos no primeiro cron |
|---|---|
| **A. Exigir sucessora da foto** | **35** seguem o fluxo ordinário. **49** ficam sem prova canônica no estoque legado observado. Os **33** candidatos são coincidências de chave e tempo, e os **16** nem isso têm. Na c90, os 49 alcançados ganham `+1` se o diagnóstico gravar, ficam sem baixa e ficam fora dos dias que eles próprios levariam às perguntas, ao CSF e à ponta pequena. Se a prova for afrouxada para chave e horário, até **33** poderiam acompanhar a baixa da candidata ou esperar por ela, e os **16** continuariam recusados. (x_medida_sucessao.txt:71; x_sonda_sucessao.py.txt:8; x_main_porta_celula.py.txt:1067; app/chamados/reconciliador.py:1814, :1832, :1848, :1864, :1893) |
| **B. Admitir o legado pelo fato, escolhida** | **34** legados atuais e **49** defasados têm a via de célula, sujeitos à conferência da chave e do envelope. O **1** explícito mantém sua via financeira e segue à unidade de célula quando pronto. Os quatro dias dos 16 chegam aos leitores existentes. Perguntas, chamados e HE são decididos no estado vigente, por dia ou pelo universo próprio do leitor. Os IDs baixam quando a unidade permite. CSF ou teto podem segurar a baixa sem débito, mesmo depois de efeitos elegíveis. Falha real segue o tratamento de erro. (x_medida_sucessao.txt:55, :71; app/chamados/reconciliador.py:1723, :1798, :1848, :1864, :1871, :1893, :2094; app/chamados/services/fabrica_da_celula.py:288; app/ponto/services/ponta_pequena.py:110) |
| **C. Reemitir pela porta da main antes do pouso** | Bastariam **4 novos eventos** para despertar os quatro fatos, totalizando **88** linhas se ninguém drenar e os carimbos ficarem estáveis. Com a c90 sozinha, **35 originais + 4 novos** têm via ordinária, e **49 originais** continuam recusados. Os quatro novos levam os dias a perguntas, chamados e HE, mas o `INSERT` puro não baixa os antigos nem gera pedido financeiro. Se a main também consumir antes do pouso, cada original pode baixar, ficar adiado ou falhar. O primeiro cron pós-pouso só recebe os remanescentes, cujo total é **[nao verificado]**. A semeadura normal pula células com pendente vivo. (x_medida_sucessao.txt:55, :71; x_main_porta_celula.py.txt:1056, :1067; x_cura_c91.md:23; app/chamados/reconciliador.py:1645, :1814, :1871) |

Nas três opções, **há um pedido explícito entre os 84**. Se ainda estiver sem `recalculado_em`, roda antes da unidade de célula e pode ter sua falha debitada individualmente. Os legados puros geram **zero pedidos por sua mera admissão**. Uma relavra de verdade durante um efeito pode publicar pedido novo, deduplicado por origem e competência, com consumo reservado para uma passada posterior ao corte. A quantidade de perguntas abertas, chamados fechados, pedidos derivados e baixas efetivas da primeira passada é **[nao verificado]**. A sombra anterior observou guardas nos chamados `44048`, `44569`, `39967` e `44610`. A permanência dessas guardas no retrato atual é **[nao verificado]**. (x_medida_sucessao.txt:71; x_cura_c91.md:9, :11, :12, :13; app/chamados/reconciliador.py:1705, :1723, :1752, :1765, :1864; app/ponto/portas/celula.py:1245, :1344, :1352)

**09/2026:** em A, B e C, o escritor veta alteração do gravado para as empresas efetivamente guardadas. O veto pode deixar trilha e encerrar a etapa financeira sem gravar `FechamentoMensal` ou `DiaPago`. A competência do pedido explícito, o eventual alcance de efeitos de perguntas e chamados na 09 e o hash do gravado após a rodada são **[nao verificado]**. O DIFF deve mostrar cada destino financeiro e conferir o hash da 09 antes, depois e na reversão. (app/ponto/services/fechamento.py:39, :877, :1586, :1997, :2048; app/chamados/reconciliador.py:2073, :2087; app/ponto/tests/folha_c89_sonda.py:49, :60, :205; app/ponto/tests/folha_c89_juntar_diff.py:87)

## Brief do construtor da c91

### CENSO FECHADO

| Campo ou estado | Escritores | Leitores |
|---|---|---|
| Chave do fato e carimbos | Porta de célula gera, regenera, reverte, edita, lavra e carimba. `gerada_em` é do modelo. O cartório entrega `lavrados` à porta. (app/escala/models.py:1713; app/ponto/portas/celula.py:238, :725, :960, :1070, :1427, :1598, :1637; app/ponto/services/cartorio.py:2213) | Catraca de vínculo, identidade canônica, relavra e CSF. O DIFF lê a chave e o alvo financeiro. (app/chamados/reconciliador.py:88, :1808, :1908, :2147; app/ponto/portas/celula.py:1156; app/ponto/tests/folha_c89_sonda.py:170) |
| Publicação, despertar e pedido | `emitir_evento_celula`, save da lavra, folgas reescritas e pedido da regeneração. Chamados de turno e seu signal, despertar de pergunta, turno fechado, vigia de hora e semeadura chamam o emissor. Entrega de relavra, cadastro e estoque escrevem os pedidos sem célula. (app/ponto/portas/celula.py:1176, :1199, :1219, :1289, :1316, :1344; app/chamados/models.py:1047, :1166, :3901; app/chamados/signals.py:241, :287; app/ponto/nucleo.py:97; app/ponto/services/vigia_de_hora.py:124; app/chamados/reconciliador.py:1647, :1660) | Filtro financeiro, vínculo, origens admitidas e dedup mensal. A unidade entrega os dias à rejunção, ao CSF, à fábrica e à HE, e o mensal lê destino, autoria e motivo. (app/chamados/reconciliador.py:72, :107, :1723, :1848, :1864, :1908, :1982, :2094; app/ponto/portas/celula.py:1235; app/ponto/services/fechamento.py:1608) |
| Baixa, tentativa, erro, recálculo e retenção | Consumidor financeiro e unidade de célula carimbam, debitam e removem processados antigos. (app/chamados/reconciliador.py:1752, :1768, :1874, :1893, :2087) | Fila viva, mortos, idade, vigias de órfãs, absolvição, lastro e prazo, semeadura, comandos, foto E4B e DIFF. (app/chamados/reconciliador.py:1534, :1585, :1596, :1608, :1623, :1645; app/ponto/services/lastro.py:520; app/ponto/services/vigia_de_hora.py:108; app/chamados/management/commands/consumir_eventos_celula.py:62; app/chamados/management/commands/reconciliar_chamados.py:70; app/chamados/services/foto_e4b.py:280; app/ponto/tests/folha_c89_sonda.py:183; app/ponto/tests/folha_c89_juntar_diff.py:168) |

### DECISOES

- D1: Alterar a admissão da unidade em `app/chamados/reconciliador.py`. Para legado com `pedido_recalculo is None`, admitir a chave exata confirmada sob trava, com qualquer ordem dos carimbos. Manter a validação canônica das publicações, a recusa do legado suspenso e o vínculo estrito do financeiro. `padrao=Transactional Outbox`. (app/chamados/reconciliador.py:1793, :1814, :1908, :2001; app/docs/GLOSSARIO.md:17; app/docs/LEIS.md:144)
- D2: Entregar os IDs aceitos pela unidade existente. Deduplicar os dias nos leitores existentes, conservar a catraca de origens, o juiz único de CSF, a baixa após os efeitos e o rollback. Uma nova passada de uma unidade adiada pode consultar de novo os leitores. A escrita repetida deve ser um no-op pelas portas existentes. (app/chamados/reconciliador.py:107, :1848, :1864, :1871; app/chamados/services/fabrica_da_celula.py:288; app/ponto/services/ponta_pequena.py:110; app/ponto/services/lastro.py:442; app/ponto/portas/celula.py:1245)
- D3: Registrar no DIFF o motivo emitido pelo ramo real, inclusive o chamado e a guarda que segurou a unidade. A sonda hoje reprova fila sem progresso. Aceitar como pendência esperada só guarda demonstrada por ID. Se a guarda impedir medir um ato, marcar a medição como bloqueada com os IDs. (app/chamados/reconciliador.py:1871, :1893, :2164; app/ponto/tests/folha_c89_sonda.py:210, :227, :233, :251)

### REDs e mutantes

| RED | Resposta da regra e mutantes a matar |
|---|---|
| Legado do mesmo fato, recarimbo real pela porta, sem sucessora | O carimbo anda sem `INSERT`. O próprio ID antigo entrega o dia e baixa com zero débito se a unidade liberar. O caso com vários IDs antigos e um despertar posterior entrega o dia uma vez por unidade. Matar veto só por carimbo, exigência de sucessora e repetição por ID. (app/ponto/tests/test_o_outbox_celula.py:81; app/chamados/reconciliador.py:1814, :1871; app/chamados/services/fabrica_da_celula.py:297) |
| Chave e envelopes recusados | Cobrir célula ausente ou recriada com outro ID, colaborador/dia divergentes, política malformada ou de outro alias/schema, `despacho_suspenso` presente e pedido explícito ambíguo. Cada ID recusado fica sem baixa, sem efeito próprio, com seu diagnóstico. B íntegra entrega só B. Matar admissão por colaborador, aceitação de envelope falso como `None` e bypass financeiro. (app/chamados/reconciliador.py:1752, :1893, :1912, :2001; app/ponto/tests/test_folha_online_defasagem.py:177, :229, :709) |
| Guarda, repetição, falha e concorrência | Conversa, órfã de regeneração, ambas e teto deixam pendência com motivo e sem novo débito. Liberada a guarda, há uma trilha e um pedido elegível por origem/competência. Falha após um efeito reverte a unidade e a segunda execução relê a pendência sob trava. Matar retirada de guardas, baixa antecipada, releitura fora da trava e pedido duplicado. (app/ponto/supra_juiz.py:671, :681; app/ponto/tests/test_e4b_c12_conversa.py:174; app/ponto/tests/test_folha_online_defasagem.py:301, :316, :619; app/ponto/portas/celula.py:1245) |
| DIFF por ID e guarda da 09 | Distinguir baixa, adiamento comprovado, falha sem incremento, débito, morto e pendência sem causa. Pedido devido exige baixa e prova financeira ou veto autorizado registrado. Conferir hash e reversão da 09. Matar aprovação pelo agregado, tolerância a qualquer pendência e ausência de prova financeira. (app/chamados/reconciliador.py:1871, :1893, :2087; app/ponto/tests/folha_c89_sonda.py:49, :205, :210, :227, :233; app/ponto/tests/folha_c89_juntar_diff.py:87) |

### DIFF por ID de evento

| IDs do dado fornecido | Resultado a conferir |
|---|---|
| col1039 06/12 `114846, 115475`, 08/12 `120624, 121142`, 10/12 `125777, 126404`. col220 10/12 `124118, 124918, 125156, 125173, 125199, 125200, 125207, 125298, 125299, 126051` | **16 IDs, quatro fatos.** Na c91, registrar admissão pela própria chave em cada ID, com sucesso ou guarda real e sem débito por carimbo. Contabilizar cada dia uma vez nas etapas recortadas pelo lote. (x_medida_sucessao.txt:55, :70; app/chamados/reconciliador.py:1848, :1871; app/chamados/services/fabrica_da_celula.py:297) |
| Os 30 pendentes detalhados com candidatos `116960, 122380, 126004, 126007, 128107, 127752, 128143, 128486` | Registrar a admissão pela própria chave de cada ID na c91. O candidato fica como evidência temporal no comparativo com A. (x_medida_sucessao.txt:7, :14, :17, :18, :24, :37, :40, :43, :52, :53; x_sonda_sucessao.py.txt:12) |
| `125931, 125943` e os 38 pendentes restantes | Os dois já baixados ficam fora da rodada. Dos 38 restantes, três são defasados com candidato e 35 são atuais, um deles com pedido. Seus IDs e destinos individuais são **[nao verificado]** no anexo. (x_medida_sucessao.txt:35, :36, :53, :71; x_sonda_sucessao.py.txt:22, :29) |

Por ID, gravar no relatório a chave, os carimbos, o tipo de envelope, o antes/depois de `processado_em`, `tentativas`, `erro` e `recalculado_em`, a decisão e a evidência do ramo. Ligar pedidos novos à origem e à competência. Ligar efeitos e guardas ao chamado ou à pergunta quando observáveis. Publicar o mesmo recorte na fila inicial e nos atos do DIFF, com hash e reversão. Execução dos REDs, suíte, verificador e opus final **[nao verificado]** nesta leitura. (app/ponto/tests/folha_c89_sonda.py:129, :170, :183, :251; app/ponto/tests/folha_c89_juntar_diff.py:134, :168; .claude/skills/cura-e-selos/SKILL.md:16, :38; app/docs/PROMPTS.md:3630)

### Perguntas de lei

**Nenhuma pergunta de lei para esta fatia.** L-001, L-081 e L-099 apontam para corrigir a recusa na admissão, na menor classe que cobre o fato demonstrado. O-OUTBOX determina idempotência pela chave do fato. L-127 descreve a opção de migração em etapas, e a via B usa a fila já existente. L-117 reserva ao corte literal qualquer regra nova, como baixar ID sem chave demonstrada. (app/docs/LEIS.md:59, :108, :122, :138, :148; app/docs/CORTES.md:502; app/docs/PLANO-PADROES.md:10, :88)

**As guardas têm resposta escrita.** E4B-CONTRATO-UNICO e E4B-PERGUNTA-SAI-DO-RECONCILIADOR preservam o juiz de CSF. E4B-RECALCULO-FORA-DA-TRAVA preserva a entrega financeira durável. L-121 e L-124 tratam reconstrução e horizonte. L-113 × DINHEIRO 2 e DESENHO-FOLHA-E-DIA dão à `GUARDA_COMPETENCIA` a decisão sobre o gravado da 09 e exigem DIFF dos atos de frota. Admitir um evento já enfileirado pelo seu fato cabe nesse contrato. (app/docs/PROMPTS.md:3549, :3559, :3572, :3630; app/docs/LEIS.md:142, :145, :155, :156)

## 12/12 17:46 · sessao a03e5a605e4e · INTERVALO-ABAIXO-DO-MINIMO-1112-0912 · verificador · origem=Code

RESUMO: bloqueia 2 | proximo: fechar a gravação de HPD personalizado com chave inteira e completar o fecho na mesma árvore | onde: app/escala/models.py:890

Conferi os 13 blobs alterados pelos prefixos do diff fornecido. A cópia veio sem metadados Git. A identidade integral do commit e da base está [nao verificado]. A execução Django abaixo é a registrada no anexo. `x_diff_base_c32.patch:1` · `x_red_recorte.txt:1` [nao verificado]

## BLOQUEIO

1. **Um HPD personalizado longo com chave inteira escapa da guarda e pode ser gravado abaixo do piso.** Exemplo por leitura estática: `horarios_por_dia={0: {'hi': '08:00', 'hf': '17:00', 'hii': '12:00', 'hfi': '12:59'}}`, sem indenização. A forma aceita `0`, o modo deriva `fixo` e o percurso curto pula as 9 h. Na seleção datada, `eh_dia_trabalho()` só procura `'0'` e descarta o dia antes de `_override_do_dia()`, que já aceita ambas as formas. O `save()` chega à persistência. Na ida e volta por JSON, `0` vira `'0'`, e o mesmo HPD relido passa a ser julgado como 59 de 60. A base julgava o par explícito do mapa e recusava esse caso. O teste de chave inteira só cobre `marcos_do_dia()`, e o teste de `save()` usa chave textual. Gravação e releitura no Django desse contraexemplo [nao verificado]. `app/escala/models.py:203` · `app/escala/models.py:224` · `app/escala/models.py:234` · `app/escala/models.py:609` · `app/escala/models.py:628` · `app/escala/models.py:726` · `app/escala/models.py:816` · `app/escala/models.py:887` · `app/escala/tests/test_horarios_por_dia.py:53` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:55` · `x_diff_base_c32.patch:1`
2. **O fecho continua parcial.** O anexo registra 144 testes verdes na candidata, M1–M5 mortos e o recorte contra a c31b vermelho. A entrega descreve os dois REDs da c30 por sonda isolada. Seus resultados no Django por caso, os diagnósticos individuais do RED contra a c31b, a conferência da triagem pelo Code, a suíte inteira verde e o Opus final novo sobre a mesma árvore estão [nao verificado]. A árvore mostra `PERSO_MT` e `O263_COM/COM2` sem a flag explícita, com padrão 08–17 e duração de campo default 60. A restauração exata das fixtures c14 de 09–18 e a contagem de voltas para o escalonamento estão [nao verificado]. `x_red_recorte.txt:1` · `x_entrega_c32.md:20` · `x_aval_desenho_1225.txt:1` · `app/escala/models.py:110` · `app/ponto/tests/test_motor_escala_marcos_do_dia.py:18` · `app/ponto/tests/test_noturno_desconta_intervalo.py:111` · `app/ponto/tests/test_noturno_desconta_intervalo.py:140` · `app/ponto/tests/test_noturno_desconta_intervalo.py:161` · `.claude/skills/cura-e-selos/SKILL.md:39`

## Laudo c31b, decisão e contrato final

| Item | Estado na c32 |
|---|---|
| **1. Guarda de cadastro e faixa de 15 min** | **Parcial.** Os dois casos do laudo foram fechados: `save()` recusa os 10 min explícitos num HPD de folga de 5 h, pela chave e ordem originais, e aceita o HPD fixo trabalhável de 5 h sem par. O padrão curto usa a duração do modo recebido pelo `clean()` ou mede o primeiro par completo. Para jornadas longas, os testes de `save()` provam 0/59/60 no padrão e no HPD textual, com motivo e ausência de gravação nas recusas. A dispensa está provada no padrão e no HPD, inclusive sábado e domingo. Resta o bloqueio da chave inteira. `app/escala/models.py:579` · `app/escala/models.py:609` · `app/escala/models.py:644` · `app/escala/models.py:652` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:31` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:55` · `app/escala/tests/test_hpd_art71.py:71` · `app/escala/tests/test_hpd_art71.py:91` · `app/escala/tests/test_hpd_art71.py:117` |
| **Forma do HPD e geometria** | **Entregue nos casos pedidos.** Os quatro falsos recebem erro de mapa e `None` e `{}` são gravados e relidos. O `save()` recusa sobreposição, pares fora de ordem e segundo par fora do turno. Os controles gravam duas pausas separadas de 30 min e duas contíguas na virada. `app/escala/models.py:698` · `app/escala/models.py:717` · `app/escala/tests/test_hpd_art71.py:150` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:92` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:104` |
| **2. Lista única do DP** | **Entregue no aceite.** O GET seleciona tipos por PK a partir dos vínculos que cobrem a data civil local e projeta o piso de 60 da mesma guarda. O teste prova a 157 sintética gravada como `fixo`, zero e flag desligada, com dois vínculos e uma linha. Há provas de início e fim inclusivos, exclusões de vigência, supervisor sem quadro e HPDs ilegíveis com código e motivo, mantendo a 157. O perfil aceita `dp` e `dp_rh`. `app/escala/views.py:120` · `app/escala/alimentacao.py:227` · `app/colaboradores/mixins.py:78` · `app/colaboradores/mixins.py:184` · `app/relatorios/pendencias.py:135` · `app/templates/escala/tipos_lista.html:30` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:173` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:184` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:202` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:265` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:286` |
| **3. Admin na origem** | **Fechado para os casos do laudo e da decisão.** O formulário deriva o modo antes da validação do modelo pela mesma função do `save()`. O POST com `duracao=60` e HPD de 59 volta com motivo no formulário, sem gravar. Com HPD de 60, grava `fixo`. O mesmo teste exige que `fixo` sem par e duração zero devolva o erro no formulário como `duracao`. `app/escala/admin.py:8` · `app/escala/admin.py:24` · `app/escala/models.py:816` · `app/escala/services/cadastro_tipo.py:376` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:162` |
| **4. Fecho, leitor histórico e DNA livre** | **Parcial.** O teste O62 preserva número e fonte, 90 na sexta e 60 no sábado, com dois relógios. O sábado agora declara HPD de 15, o que distingue as leituras. O teste sem data também preserva número, fonte e a consulta ao dia do relógio. A parte de certificação permanece no bloqueio 2. `app/ponto/juiz_batida.py:161` · `app/ponto/juiz_batida.py:421` · `app/ponto/tests/test_o62_pausa_sem_marco_no_dia.py:157` · `app/ponto/tests/test_o62_pausa_sem_marco_no_dia.py:231` · `x_entrega_c32.md:34` |

## Limite, sonda e caminhos de escrita

**O percurso datado começa em 361 minutos brutos.** Em 359 e 360, o piso é 15 e vale a declaração que a base julgava. HPD sem par e padrão fixo sem primeiro par completo pulam esse piso. Em 361, um dia selecionado usa as pausas da mesma data, ou a duração cadastrada no modo `duracao`. Sem a flag, 59 recusa e 60 ou 61 satisfazem o piso. Até 240 minutos o piso é zero. Pontas idênticas num dia selecionado entram como 1.440 minutos. Isso confere com o corte fornecido para **acima de 6 h** e com a tabela do art. 71 registrada no código. O caso 390 brutos com 30 de pausa exige 60. A interpretação jurídica geral sobre jornada bruta ou líquida e a dispensa por ciclo ou CCT está [nao verificado]. `app/escala/models.py:6` · `app/escala/models.py:587` · `app/escala/models.py:606` · `app/escala/models.py:638` · `app/escala/models.py:652` · `app/ponto/juiz_batida.py:145` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:29` · `app/escala/tests/test_w6x1_horario_por_dia.py:30` · `x_aval_1615.txt:1` · `app/docs/RELATO.md:4318`

**A sonda não identifica um cadastro válido na base que agora seja recusado.** Ela registra 407 tipos, nenhum dos quatro HPDs falsos e nenhum par sobreposto. O 548 tem os dois pares em ordem. As pontas atuais de seu turno, os minutos efetivos dos 48 HPDs preenchidos e a associação de `590 = (fixo, 0, false)` à 157 estão [nao verificado]. A 157 da prova é sintética. No exemplo longo sem par e com duração zero, o `save()` da base já derivava `duracao` e recusava. `x_sonda_prod_1606.txt:2` · `x_sonda_prod_1606.txt:8` · `x_sonda_prod_1606.txt:24` · `x_sonda_prod_1606.txt:33` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:128` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:17` · `x_diff_base_c32.patch:1`

| Porta | Modo, persistência e recusa |
|---|---|
| `save()` e `objects.create()` | Derivam `fixo` por primeiro par escalar completo ou por par completo em algum HPD. Segundo par escalar isolado deixa `duracao`. Chamam `full_clean()` antes de gravar e propagam a recusa ao chamador. `app/escala/models.py:234` · `app/escala/models.py:816` · `app/escala/services/cadastro_tipo.py:391` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:239` |
| Admin | O `ModelForm` resolve o modo antes do `clean()` e `save_model()` entrega o objeto à porta transacional. O 500 da c31b vinha de `ValidationError` escapando de `save_model()` depois de um formulário válido. A causa foi fechada nos POSTs do contrato. A porta continua propagando uma exceção que surja durante a gravação. Ocorrência efetiva de 500 na c32 [nao verificado]. `app/escala/admin.py:9` · `app/escala/admin.py:24` · `app/escala/services/cadastro_tipo.py:376` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:162` · `x_laudo_c31b.md:11` |
| Telas e comandos | Wizard e aceite de folga chegam a `salvar_tipo()` e devolvem o motivo da recusa. O wizard normaliza JSON que chega sem formato de mapa para `{}`. A cópia do Plano cria via `objects.create()`, omite o HPD e converte a exceção em mensagem. `ajustar_escalas_auto` clona o cadastro, aplica os ajustes e chama `save()` dentro da transação. A recusa da guarda nesse caminho é exceção de comando. Endpoint HTTP para essa derivação [nao verificado]. `app/escala/views_wizard.py:53` · `app/escala/views_wizard.py:108` · `app/escala/services/cadastro_tipo.py:309` · `app/chamados/services/limbo_folgas.py:91` · `app/escala/views.py:155` · `app/escala/services/cadastro_tipo.py:391` · `app/escala/services/cadastro_tipo.py:425` · `app/escala/services/escala_auto_executor.py:101` · `app/escala/management/commands/ajustar_escalas_auto.py:95` |
| Lote, `update()` e `save(update_fields=...)` | `bulk_create()` e `QuerySet.update()` contornam a guarda. Os testes gravam assim o legado `fixo` que o derivador faria `duracao` e HPDs falsos. O `save(update_fields=...)` deriva e valida em memória, mas repassa a seleção de campos ao ORM. Uma escrita parcial de HPD com par completo pode deixar o modo antigo no banco se `intervalo_modo` ficar fora da seleção. A reclassificação grava só `tipo_base`, e há teste com escrita parcial de HPD. Uso produtivo de lote ou `update()` para trocar modo ou HPD [nao verificado]. `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:128` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:149` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:294` · `app/escala/models.py:816` · `app/escala/services/cadastro_tipo.py:136` · `app/escala/tests/test_grade_personalizada.py:31` |

## Escritores, leitores e efeito nos números

| Dado ou função | Autoridade, unidade e dia |
|---|---|
| Pontas, pares, HPD, ciclo e dias | Wizard e Admin escrevem o cadastro, e a derivação clona os campos. `_horarios_por_dia_validados()` entrega as pontas civis parseadas. `eh_dia_trabalho()` seleciona os weekdays de 0 a 6 e `marcos_do_dia()` e `pausas_do_dia()` recebem a mesma data de referência. Para 12x36 e 24x48, a fase é do vínculo, então qualquer weekday pode receber plantão. A segunda de referência está registrada no censo de datas. `app/escala/services/cadastro_tipo.py:219` · `app/escala/services/cadastro_tipo.py:267` · `app/escala/services/cadastro_tipo.py:425` · `app/escala/admin.py:24` · `app/escala/models.py:283` · `app/escala/models.py:328` · `app/escala/models.py:615` · `app/escala/models.py:717` · `app/escala/models.py:840` · `app/core/datas_cravadas.py:39` |
| Modo, duração, flag, jornada e piso | O modelo deriva o modo, que o Admin antecipa. Wizard e Admin escrevem duração em minutos, e o Admin também escreve a flag. `intervalo_cadastrado()` mede os pares selecionados ou lê a duração. `violacoes_intervalo_piso_legal()` aplica a tabela única à jornada bruta em minutos e lê a flag para dispensar o piso de 60. `clean()` consome a primeira violação. O quadro consome as ocorrências de 60. `minutos_jornada` é outro campo, que o cadastro deriva na criação dos ciclos previstos e o DNA congela. `app/escala/models.py:103` · `app/escala/models.py:579` · `app/escala/models.py:596` · `app/escala/services/cadastro_tipo.py:240` · `app/escala/services/cadastro_tipo.py:281` · `app/ponto/juiz_batida.py:136` · `app/ponto/management/commands/gerar_celulas.py:103` · `app/relatorios/pendencias.py:135` |
| Vigência, identidade e quadro | A porta de vínculo grava tipo, início, fim e `ativa`. O GET lê a vigência na data civil local. Um vínculo inativo com fim cobrindo o dia entra, e um inativo sem fim fica fora. O template lê código, descrição e editabilidade do tipo, permissão do usuário e as linhas montadas em memória pela view e pelo relatório. `app/colaboradores/services/vinculo.py:276` · `app/colaboradores/services/vinculo.py:289` · `app/colaboradores/services/vinculo.py:639` · `app/escala/alimentacao.py:207` · `app/escala/alimentacao.py:227` · `app/escala/views.py:120` · `app/templates/escala/tipos_lista.html:41` |
| DNA, apuração, espelho e exportação | `montar_dna()` congela marcos e modo e a porta os grava com `CelulaDia.data`. O DNA livre lê minutos e fonte pelo leitor histórico, usando o dia de início da célula. O C2 consome esse período. Motor e calculador continuam no leitor histórico sem data, com o relógio já usado pela base. O motor continua aplicando o piso em `_intra_minima()`. O PDF projeta a apuração e o download de competência já exportada serve o conteúdo gravado. `app/ponto/management/commands/gerar_celulas.py:73` · `app/ponto/portas/celula.py:341` · `app/ponto/juiz_batida.py:171` · `app/ponto/juiz_batida.py:421` · `app/escala/services/cadastro_realidade.py:300` · `app/ponto/motor_calculo_v2.py:935` · `app/ponto/motor_calculo_v2.py:2058` · `app/ponto/calculador/alimentacao.py:579` · `app/relatorios/pdf_espelho.py:238` · `app/folha/views.py:549` |

**Com os mesmos dados persistidos, a leitura estática indica números preservados.** O corpo histórico foi extraído para `_intervalo_do_template()`, e o ramo O62 foi redirecionado para ele com `celula.data`. O quadro é de leitura. Uma edição que efetivamente grave outro insumo pode chegar à apuração pela regeneração e invalidação mensal já existentes. Diferença numérica em folha, espelho ou TXT de produção [nao verificado]. `x_diff_base_c32.patch:1` · `app/ponto/juiz_batida.py:145` · `app/ponto/juiz_batida.py:161` · `app/ponto/juiz_batida.py:421` · `app/escala/views.py:120` · `app/escala/services/cadastro_tipo.py:309` · `app/escala/services/cadastro_tipo.py:362` · `app/folha/views.py:181` · `app/folha/views.py:237`

**Há uma tabela de piso e uma derivação de modo. Há duas leituras de minutos.** A datada soma as pausas do dia e o caminho curto entrega o par explícito à mesma função. A histórica mantém a precedência e o fallback da base para motor e DNA livre, com aritmética de minutos própria. Por isso um HPD de 15 pode valer 15 na guarda datada e 60 para o DNA livre com janela escalar de 60. O diff acrescenta a tradução de `ValueError` do CSV para `ValidationError`, captura `OverflowError` no parser e converte `ValidationError` em linha no quadro. O `except Exception` da leitura histórica veio da base. Pautas, reacendimento, fecho local e `fabrica_da_celula.py` ficam fora do patch. `app/escala/models.py:6` · `app/escala/models.py:234` · `app/escala/models.py:612` · `app/escala/models.py:620` · `app/escala/models.py:739` · `app/ponto/juiz_batida.py:136` · `app/ponto/juiz_batida.py:161` · `app/ponto/tests/test_o62_pausa_sem_marco_no_dia.py:157` · `app/relatorios/pendencias.py:149` · `x_diff_base_c32.patch:1` · `x_aval_1615.txt:1`

## Mutantes e fila

- **M1–M5 morreram no recorte fornecido.** A entrega os identifica como apagar a faixa curta, limitar a dispensa a dias úteis, trocar início inclusivo por exclusivo, retirar a derivação do Admin e aceitar pausa de 59. Por inspeção, um mutante adicional pode sobreviver: trocar **só** `jornada <= 360` por `jornada <= 361` no filtro datado faria um turno de 6h01 escapar. O teste de 361 chama diretamente a tabela de piso, e o caso integrado próximo usa 390 minutos. Execução desse mutante [nao verificado]. `x_red_recorte.txt:1` · `x_entrega_c32.md:20` · `app/escala/models.py:642` · `app/escala/tests/test_w6x1_horario_por_dia.py:30` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:29`
- **Há verde sem chegar ao percurso longo.** O teste de `'00'` só prova aceitação pelo `clean()`. A chave não é encontrada pelo leitor de weekday e a fixture carece de pontas escalares. O teste privado com nome `test_MORDE_o_validador_por_dia_usa_o_mesmo_juiz` só exerce 4 h e 5 h. A prova positiva da base por `full_clean()` de HPD longo foi substituída por provas de `save()`. Os dois asserts da c31b que exigiam recusa de HPD fixo de 5 h sem par foram invertidos conforme a decisão. `app/escala/tests/test_hpd_art71.py:12` · `app/escala/models.py:224` · `app/escala/tests/test_w6x1_horario_por_dia.py:36` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:55` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:146` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:101` · `x_diff_base_c32.patch:1` · `x_delta_c31b_c32.patch:1`
- **FILA do contrato.** SDF automático e mínimos por CCT/ABRANGÊNCIA seguem para as obras nomeadas. O quadro orienta conferência manual, e a sonda traz `campos_sdf: []`. Também seguem na fila a chave textual `'00'`, a personalizada vazia, a ampliação da faixa de 15, CSVs e folgas legados, meio par escalar, agregação de erros e geometria de legado no quadro. A queda antiga do Plano com `'0,7'` pode ocorrer ao renderizar `nome_canonico` na lista antiga. A mensagem que exibe `6h` para 6h01 usa a divisão inteira já presente na base. `x_contrato_laco_c30.md:23` · `x_decisao_laco_c31b.md:56` · `x_sonda_prod_1606.txt:40` · `app/templates/escala/tipos_lista.html:35` · `app/templates/escala/tipos_lista.html:116` · `app/escala/models.py:419` · `app/escala/models.py:593` · `x_diff_base_c32.patch:1`

## 12/12 17:44 · sessao ff5b53a9b10c · LIMPEZA-3-ATO-1212-1745 · verificador · origem=Code

RESUMO: achado | bloqueia 0 | proximo: reconferir as 77 candidatas e publicar o lote elegível antes do apply | onde: x_laco_c6.md:32–33

1. **O que confere.** A opção **(c)** é o ato único fora do produtor. As **77 linhas** do seco somam **6.141.337.600 bytes alocados**, ou **5,72 GiB** arredondados. A remissão aos itens 1 a 5 confere. O parêntese do aval resume parte deles. **OBSERVACAO:** em (a), a c6 tem **1.722 linhas** de produtor e selo, 22 acima de 1.700, e o tamanho da cura está [nao verificado]. Em (b), **1.413 linhas** é o teto proposto. A imprecisão da faixa aparece na justificativa e a escolha de (c) está expressa no corte. `x_aval.txt:1`, `x_laco_c6.md:22–26,32–36`, `x_seco_c6.txt:4–80`.

2. **Compatibilidade com as regras.** Nenhuma divergência textual bloqueante encontrada. O `corte Ronald` resolve a pendência de escopo das 17:24 no PROXIMO e mantém a publicação antes da baixa. Arquivar a c6 reprovada e só registrar a cura na origem é compatível com o LAÇO, a L-001 e a regra de pouso de raia verde. **OBSERVACAO:** o retorno ao chat se aplica à divergência bloqueante deste ato. O CLAUDE manda corrigir e registrar divergências já resolvidas por lei no rito dos avais 0745/0750 e seguir com a fila independente. Os vetos do 1318 continuam expressos. Na cópia, `wt-comboio-0412-0350` já tem motivo documentado para ficar, pois inclui obra na raia PRODUTO. `x_aval.txt:1`, `x_aval_1318.txt:1`, `x_proximo.md:26–27`, `CLAUDE.md:199–224`, `app/docs/LEIS.md:59,62,131`, `x_laco_c6.md:40`, `app/docs/BACKLOG.md:8–9`, `app/docs/RELATO.md:3094`.

3. **Worktree e branch.** O aval autoriza ambas por remissão expressa ao contrato. Primeiro vem a ref no SHA exato e a remoção da worktree sem `--force`, seguida da confirmação de que caminho e registro sumiram. Só então cabe baixar a branch correspondente, se ainda aponta para o SHA salvo, está livre de checkout e, para ponta não integrada, os commits alcançáveis apenas pelo reflog estão protegidos. Se faltar prova específica da branch, ela fica. O resumo do aval também deixa implícitas a janela exclusiva com trava de disco e `flock` por diretório, a cobertura de acessos fora do Codex, a reconferência imediatamente antes da baixa e a parada antes do próximo item se falhar a remoção, a conferência ou a trilha. `x_aval.txt:1`, `x_aval_1318.txt:1`, `x_laco_c6.md:32–36`, `x_contrato_c4b.md:15–16`. [nao verificado]

4. **O piso continua valendo.** São **10 cópias e 1,00 GiB alocado no mesmo lote final**, com vetadas e adiadas fora da soma. Os dois mínimos precisam fechar antes do apply. Janela efetiva, elegibilidade atual, piso final e publicação no RELATO estão [nao verificado]. `x_contrato_c4b.md:19`, `x_laco_c6.md:3,32–33`, `app/docs/LEIS.md:62`.

5. **`!`.** A baixa de cópias elegíveis e de suas branches, dentro do contrato, dispensa `!` adicional. Apagar arquivo que prod usa exige `!` próprio pela PARADA 2. A elegibilidade de cada caminho no host está [nao verificado]. O `!` em “PAREI so em lei ou !” enuncia a regra de parada. `x_aval.txt:1`, `x_laco_c6.md:28,32–34`, `CLAUDE.md:181–184,199–203`, `app/docs/LEIS.md:67`.

**OBSERVACAO:** o hash da cópia está [nao verificado]. A cópia disponível mostra a retenção anterior sem produtor `wt`. Os números e o comportamento atribuídos à c6 foram conferidos pelos anexos. `bin/retencao_disco.py:520–547`, `x_laco_c6.md:3,16,22–24`, `x_seco_c6.txt:4–80`.

## 12/12 17:27 · sessao 513ac0237e95 · INTERVALO-ABAIXO-DO-MINIMO-1112-0912 · construtor · origem=Code

A cura c32 e as provas estão no [r.md](/home/ronald/wt-codex-intervalo-abaixo-do-minimo-1112-0912-171550/app/r.md:1). A guarda preserva as recusas da base na faixa de 15 min, usa a leitura datada acima de 360 min e compartilha a derivação de modo entre o Admin e o `save()`. O quadro do DP tem provas para a 157 sintética e para o vínculo que começa hoje. [Cura e provas](/home/ronald/wt-codex-intervalo-abaixo-do-minimo-1112-0912-171550/app/r.md:3)

| Mutante | Regra removida | Teste que deve matá-lo | [nao verificado]
|---|---|---|
| [M1](/home/ronald/wt-codex-intervalo-abaixo-do-minimo-1112-0912-171550/app/mutantes_32/M1.patch:4) | Estende a leitura datada a toda jornada | `test_save_preserva_piso15_do_hpd_em_folga_e_aceita_hpd_fixo_sem_par` |
| [M2](/home/ronald/wt-codex-intervalo-abaixo-do-minimo-1112-0912-171550/app/mutantes_32/M2.patch:4) | Retira a dispensa dos HPDs de sábado e domingo | `test_save_dispensa_piso60_no_hpd_indenizavel_de_sabado_e_domingo` |
| [M3](/home/ronald/wt-codex-intervalo-abaixo-do-minimo-1112-0912-171550/app/mutantes_32/M3.patch:4) | Troca início inclusivo por `< hoje` | `test_vinculo_que_comeca_hoje_entra_no_quadro` |
| [M4](/home/ronald/wt-codex-intervalo-abaixo-do-minimo-1112-0912-171550/app/mutantes_32/M4.patch:4) | Faz o Admin validar o modo recebido | `test_post_admin_hpd_59_mostra_motivo_e_hpd_60_salva` |
| [M5](/home/ronald/wt-codex-intervalo-abaixo-do-minimo-1112-0912-171550/app/mutantes_32/M5.patch:4) | Faz o piso de 60 aceitar 59 min | `test_save_piso60_padrao_e_hpd_fixo_0_59_60` |

Os cinco patches passaram em `git apply --check -p1`. As sondas em memória reproduziram os motivos dos REDs. A execução Django e a certificação pelo Code e pelo Opus estão [nao verificado]. [Registro das verificações](/home/ronald/wt-codex-intervalo-abaixo-do-minimo-1112-0912-171550/app/r.md:16)

**Fecho bloqueado pela conferência das fixtures c14.** Três flags explícitas foram revertidas em dois arquivos fora da lista de edição. A correspondência com as fixtures de 09–18 citadas no laço está [nao verificado]. [Pendência de fecho](/home/ronald/wt-codex-intervalo-abaixo-do-minimo-1112-0912-171550/app/r.md:30)

## 12/12 17:26 · sessao a622819ed8f6 · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

RESUMO: bloqueia 2 | proximo: autorizar o ajuste dos dublês O66 e C7 | onde: app/ponto/services/cartorio.py:1680

As quatro provas dirigidas falharam na a26 e passaram na candidata. O D5 da a26 contou carimbo vencido como completável, e o TSV omitiu a testemunha que o juiz devolveu. Na candidata, os seis mutantes provocaram falhas de asserção nos testes indicados abaixo. `app/ponto/tests/test_dia_da_batida_resto35a8.py:661` `app/ponto/tests/test_dia_da_batida_resto35a8.py:781`

**Bloqueio.** Dois testes existentes falham com `ImportError` porque seus dublês de `ponto.supra_juiz` precisam expor o predicado extraído. Parei no limite dos arquivos autorizados. `app/chamados/tests/test_o66_classe_c_memoria.py:108` `app/chamados/tests/test_o66_classe_c_memoria.py:416` `app/ponto/tests/test_c7_razao_sobra_sem_banco.py:117` `app/ponto/tests/test_c7_razao_sobra_sem_banco.py:158`

### Mudanças por arquivo

| Arquivo | Sai | Entra |
|---|---|---|
| `app/ponto/services/cartorio.py` | Reconstrução do marcador com protestos antigos, a26:1583 e a26:1653. | Lavra e D5 usam o predicado com grade, teto e piso do ato. Carimbo vencido ou legado incompatível vai à fila sem escrita. `app/ponto/services/cartorio.py:1672` `app/ponto/services/cartorio.py:1688` `app/ponto/services/cartorio.py:989` |
| `app/ponto/supra_juiz.py` | Condições do marcador embutidas nos ramos da classificação, a26:358 e a26:505. | Predicado puro compartilhado, incluindo a parcial toda dispensada e o marcador `0`. `app/ponto/supra_juiz.py:227` `app/ponto/supra_juiz.py:390` `app/ponto/supra_juiz.py:533` |
| `app/chamados/management/commands/medir_ramo_slot_celula.py` | Descarte do terceiro retorno, a26:109. | `testemunha_id` publica o retorno do juiz e fica vazia quando ele devolve `None`. A candidata bruta conserva sua fonte. A coleta exige ambos os limites para registrar uma janela por filtro de timestamp. `app/chamados/management/commands/medir_ramo_slot_celula.py:89` `app/chamados/management/commands/medir_ramo_slot_celula.py:111` `app/chamados/management/commands/medir_ramo_slot_celula.py:158` `app/chamados/management/commands/medir_ramo_slot_celula.py:235` |
| `app/ponto/tests/test_dia_da_batida_resto35a8.py` | Cenário TSV com uma única candidata, a26:658. | Quatro provas dirigidas, incluindo PK bruta 1 e testemunha 2, carimbos válidos e vencidos, e zero chamadas à classificação no D5. `app/ponto/tests/test_dia_da_batida_resto35a8.py:661` `app/ponto/tests/test_dia_da_batida_resto35a8.py:792` |
| `app/ponto/tests/test_e3_status_lavrado.py` | A prova de entregue verificava só o status, a26:324. | A prova também exige os rótulos e zero classificações no complemento. `app/ponto/tests/test_e3_status_lavrado.py:317` `app/ponto/tests/test_e3_status_lavrado.py:329` |
| `app/chamados/tests/test_medir_ramo_slot_celula.py` | Cabeçalho sem testemunha, a26:70. | A prova do comando exige a PK vinculada e a fonte `sonda` da candidata bruta. `app/chamados/tests/test_medir_ramo_slot_celula.py:70` `app/chamados/tests/test_medir_ramo_slot_celula.py:80` `app/chamados/tests/test_medir_ramo_slot_celula.py:89` |

### Mutantes

| Patch | Regra retirada e teste que acusa | [nao verificado]
|---|---|
| [M1](/home/ronald/wt-codex-dia-da-batida-juiz-unico-171635/app/mutantes_27/M1-aceitar-nominal-vencido.patch:4) | Aceita o hash nominal antigo quando o ato exige `1`. `test_D5_nominal_vencido_vai_para_fila_sem_classificar` · `app/ponto/tests/test_dia_da_batida_resto35a8.py:792` |
| [M2](/home/ronald/wt-codex-dia-da-batida-juiz-unico-171635/app/mutantes_27/M2-aceitar-marcador-zero-vencido.patch:4) | Aceita o hash com `0` depois que o marcador passa a `None`. `test_D5_marcador_zero_vencido_vai_para_fila` · `app/ponto/tests/test_dia_da_batida_resto35a8.py:808` |
| [M3](/home/ronald/wt-codex-dia-da-batida-juiz-unico-171635/app/mutantes_27/M3-reclassificar-no-D5.patch:4) | Chama o classificador dentro do D5. `test_D5_carimbos_validos_e_legados_respeitam_a_lavra` · `app/ponto/tests/test_dia_da_batida_resto35a8.py:828` |
| [M4](/home/ronald/wt-codex-dia-da-batida-juiz-unico-171635/app/mutantes_27/M4-aceitar-legado-vencido.patch:4) | Remove do D5 a guarda do legado vencido com hash nominal igual. `test_D5_carimbos_validos_e_legados_respeitam_a_lavra` · `app/ponto/tests/test_dia_da_batida_resto35a8.py:828` |
| [M5](/home/ronald/wt-codex-dia-da-batida-juiz-unico-171635/app/mutantes_27/M5-publicar-primeira-candidata.patch:4) | Publica a primeira candidata bruta como testemunha. `test_TSV_avulso_publica_a_PK_aceita_pelo_juiz` · `app/ponto/tests/test_dia_da_batida_resto35a8.py:661` |
| [M6](/home/ronald/wt-codex-dia-da-batida-juiz-unico-171635/app/mutantes_27/M6-tratar-teto-como-janela.patch:4) | Aceita o filtro só de teto como janela de vínculo. `test_TSV_avulso_publica_a_PK_aceita_pelo_juiz` · `app/ponto/tests/test_dia_da_batida_resto35a8.py:728` |

Os patches passaram em `patch --dry-run -p1`, e as contagens do selo bateram nos dez módulos. A aplicação com `git apply -p1`, a suíte Django, a reaplicação dos mutantes anteriores, a incidência em produção e os efeitos em folha e TXT ficam [nao verificado]. A certificação fica com o Code e o opus verificador. `app/mutantes_27/M1-aceitar-nominal-vencido.patch:1` `app/chamados/tests/test_e4c_f5_duble_conforme.py:20`

Comando para o Code após ajustar os dublês. `app/manage.py:18`

```bash
PYTHONDONTWRITEBYTECODE=1 python3 manage.py test \
  ponto.tests.test_dia_da_batida_resto35a8 \
  ponto.tests.test_e3_status_lavrado \
  chamados.tests.test_medir_ramo_slot_celula \
  chamados.tests.test_o66_classe_c_memoria \
  ponto.tests.test_c7_razao_sobra_sem_banco \
  chamados.tests.test_e4c_f5_duble_conforme
```

```text
Alinha o carimbo do D5 à lavra e publica a testemunha do P13

Usa o efeito do piso calculado pelo supra-juiz para comparar a impressão
do ato e encaminha o carimbo vencido à fila do Cartório.
Publica no TSV a testemunha devolvida pelo juiz do slot e preserva
a fonte da candidata bruta.

OBRA: DIA-DA-BATIDA-JUIZ-UNICO
LEI-AKITA: origem=ponto/supra_juiz.py:227, testemunha=chamados/juizes.py:839 e chamados/juizes.py:904, RED=ponto/tests/test_dia_da_batida_resto35a8.py:661 e :792 e :808 e :828, quem-mais-le=ponto/services/cartorio.py:989 e chamados/management/commands/medir_ramo_slot_celula.py:111, juizes novos=0, padrao=Single Source of Truth
```

## 12/12 17:23 · sessao 9696f73f328c · LIMPEZA-3-DISCO-1212-1318 · leitura · origem=Code

RESUMO: achado | proximo: vetar o apply c6 e pedir aval para ato unico | onde: CLAUDE.md:203

O LAÇO disparou. Os dois laudos começam com **8 bloqueios no mesmo arquivo**, `bin/retencao_disco.py`. Minha decisão é **redesenhar a primeira baixa como ato único**, condicionado à palavra do Ronald. Se ele mantiver o aval como está, a opção dentro do literal é **podar o produtor**. O seco trouxe **77 candidatas, 6.141.337.600 bytes alocados (5,72 GiB), em 42 s**, acima dos pisos de 10 cópias e 1,00 GiB. Os dois `df` do seco ficaram em 74%. Publicação, apply, espaço efetivamente liberado e estado atual do host ficam [nao verificado]. (`x_verif_c4.md:1`, `x_verif_c6.md:1`, `CLAUDE.md:203–211`, `x_aval_1318.txt:1`, `x_contrato_c4b.md:19`, `x_seco_c6.txt:1–87`)

## Os oito bloqueios da c6

| Nº | Decisão pelo aval e pelo contrato |
|---|---|
| **1. Vínculo e reabertura** | **Veto por autorização, com perda possível fora do rescaldo.** O aval diz “Nunca: [...] obra em ORDEM VIVA”, e o contrato pede “vínculo inequívoco e estado vigente”. O fallback por prefixo pode atribuir `wt-alvo-urgente_123456` a `ALVO` fechada. Um pouso antigo também pode vencer uma reabertura registrada como `ABERTA`. Para uma cópia limpa, a ref salva a árvore do SHA, mesmo se a baixa for indevida. Checkout, índice e reflog próprio ficam fora dessa recuperação. (`x_verif_c6.md:7`, `x_aval_1318.txt:1`, `x_contrato_c4b.md:7,11,15`, `bin/disjuntor.py:3213–3226`, `bin/retencao_disco.py:553–580,895–901`) |
| **2. Uso vivo com evidência incompleta** | **Pode apagar trabalho sem volta.** “Nunca: copia ou sessao com processo vivo” é literal. `PermissionError` em `cwd`, `fd` ou `maps` vira ausência de sinal. A análise das montagens também deixa passar o bind ancestral e o alvo em outro dispositivo num namespace privado. Um operador com sessões conhecidas pode delimitar e conferir esses acessos na hora. A ausência de acesso por root, contêiner ou outra sessão para qualquer item do seco fica [nao verificado]. A ref salva o commit, sem salvar arquivo novo ou trabalho em curso. (`x_verif_c6.md:9`, `x_aval_1318.txt:1`, `x_contrato_c4b.md:15`, `bin/retencao_disco.py:625–747`) |
| **3. Exclusão até a baixa** | **Pode apagar trabalho sem volta; o contrato exige a exclusão, e o meio é técnico.** O `flock` já exclui o Codex admitido. Os `.lock` da c6 barram as escritas Git cobertas, e `worktree remove` sem `--force` já recusa a worktree registrada como travada ou com alterações que o Git considera impeditivas. Ainda ficam a abertura fora do protocolo, o ignorado criado tarde, a troca da ordem e o checkout concorrente da branch. `update-ref` com SHA esperado protege a ponta, mas o último `worktree list` é uma fotografia. Uma janela operacional que impeça novas entradas e mutações resolve o caso de um operador, desde que seja efetiva para os escritores identificados. (`x_verif_c6.md:11`, `x_contrato_c4b.md:15`, `bin/codex_admissao.py:265–268,294–306`, `bin/retencao_disco.py:808–853,963–975`, `bin/tests/test_retencao_copias.sh:325–348`) |
| **4. Retomada da branch** | **Em geral recuperável pela ref; perda possível do reflog.** O TSV comprova a baixa da cópia e pode autorizar indefinidamente a exclusão de uma branch recriada no mesmo SHA. Recriar o nome a partir da ref devolve a ponta, sem devolver o reflog da branch recriada. Se o TSV falhar, a cópia pode já ter saído, a tentativa de branch ainda roda no `finally` e a reavaliação de `codex_ws` pode ficar para depois. O contrato exige baixa e trilha por item. Replay automático de lote velho é uma escolha da c6. (`x_verif_c6.md:13`, `x_contrato_c4b.md:7,15–16,18`, `bin/retencao_disco.py:856–869,982–1006,1055–1066`) |
| **5. Lote e entrega** | **Falha real de entrega, recuperável para o SHA salvo.** O aval pede “dry-run com lista e tamanho por item no RELATO, apply, df antes x depois”; o contrato diz “apply explícito do lote listado”. Aceitar arquivo local bem formado permite aplicar lote jamais publicado. O tamanho recalculado pode divergir. A entrada normal do seco também pode escrever bytecode, contrariando o seco sem escrita. Conferir o bloco publicado e o mesmo lote basta para o contrato. Digest, recibo privado e igualdade com remoto foram cortados. (`x_verif_c6.md:15`, `x_aval_1318.txt:1`, `x_contrato_c4b.md:16–18`, `bin/retencao_disco.py:750–781,1031–1062,1198–1228`) |
| **6. Teto** | **Limite contratado; garantia absoluta de ponta a ponta excede o texto.** Os 120/300 s foram mantidos no contrato. O relógio separado do plano e operações fora do saldo deixam margem concreta para uma passada maior. Cobrar um prazo comum para o trabalho controlável cabe no contrato. Cobrar que toda operação de filesystem já iniciada seja interrompível vai além. Timeout durante `remove` ainda pode deixar baixa parcial; a ref protege o SHA e a conferência de caminho e registro evita contar uma baixa incompleta. (`x_verif_c6.md:17`, `x_contrato_c4b.md:17–18`, `bin/retencao_disco.py:506–538,824–834,1049–1058,1198–1224`) |
| **7. Carimbo** | **Regressão operacional recuperável.** Um apply manual que só grava `df` pode renovar o carimbo de **uma hora** e adiar os produtores antigos. O contrato tirou a entrada `wt` do timer, e o aval manda reavaliar `codex_ws` “pela regra que ja existe”. O efeito demonstrado por leitura é atraso possível, sem baixa adicional. (`x_verif_c6.md:19`, `x_contrato_c4b.md:17`, `x_aval_1318.txt:1`, `bin/retencao_disco.py:78,1055–1065,1126–1157,1191–1197`, `bin/relato.sh:48–50`) |
| **8. Selo e orçamento** | **Quebra do contrato de prova e do orçamento proposto; sem perda direta.** Há **8 `NAO_APLICA`** nos mutantes de uso e **4 `c6-D*` com `rc=1`** sem identificação da regra ou asserção. O caso `mapeada` passa o caminho absoluto, de modo que retirar só a inserção do inode de `maps` pode deixar o selo verde. A c6 excede os tetos propostos em **196 linhas de produtor e 113 de selo**. Cobrar um mutante que morda por guarda mantida está escrito. Cobrar selos de mecanismos retirados do desenho excede esse contrato. (`x_verif_c6.md:21`, `x_red_c6.txt:18–26,58–61`, `x_contrato_c4b.md:17–18`, `bin/retencao_disco.py:705–719,1233`, `bin/tests/test_retencao_copias.sh:236–239,489`) |

## Comparação e autorização

| Opção | Linhas e entrega | Risco restante e volta atrás |
|---|---|---|
| **(a) Curar a c6** | **1.233 + 489 = 1.722 linhas hoje**, **309 acima** do orçamento proposto. O tamanho da cura fica [nao verificado]. Mesmo fechando os oito pontos, a fatia deixa cópias soltas, sujas com patch, prova das 72 h, sessões e volumes para depois. (`x_verif_c6.md:21`, `x_contrato_c4b.md:17–19`, `x_aval_1318.txt:1`) | O mecanismo permanente teria de sustentar as garantias sobre ordem, uso e identidade a cada execução. Reverter o código desfaz o mecanismo. Para desfazer a baixa, resta reconstruir a partir da ref e de qualquer rescaldo auxiliar efetivamente guardado. (`x_verif_c6.md:9–17`, `x_contrato_c4b.md:7,15`) |
| **(b) Podar o produtor** | **Teto de 1.037 + 376 = 1.413 linhas**, uma redução mínima de **309** sobre a c6 para caber. É orçamento, não medição de patch. Manter a entrada explícita para lote publicado, as guardas, a ref e a reavaliação seletiva de `codex_ws`. Retirar o replay antigo e exigir janela operacional comprovada para a baixa. Entrega a fatia em `bin/retencao_disco.py`; as demais frentes do aval seguem pendentes. (`x_contrato_c4b.md:15–19`, `x_aval_1318.txt:1`, `bin/retencao_disco.py:982–1006,1055–1066`) | Se o operador não puder demonstrar exclusão para um item, ele fica. Branch que sobrar exige nova decisão sobre o estado atual. Reverte-se o código separadamente da baixa, e o checkout volta pela ref. (`x_contrato_c4b.md:7,15–16`, `x_verif_c6.md:11–13`) |
| **(c) Ato único** | **0 linhas permanentes de produtor e 0 de selo**, com até **77 conferências nominais**. Entrega lista no RELATO, baixa do subconjunto aprovado, refs e `df` do ato. Ficam pendentes a implementação em `bin/retencao_disco.py`, as outras famílias do aval e a baixa de `codex_ws` até a regra existente voltar a elegê-la. A quantidade liberável fica [nao verificado]. (`x_seco_c6.txt:4–80`, `x_aval_1318.txt:1`, `bin/retencao_disco.py:202–241,307–330`) | O risco é erro de conferência ou mudança durante o ato. A janela exclusiva, a trilha por item e o veto diante de dúvida são condições da baixa. Sem replay, qualquer nova tentativa parte de nova prova. O checkout volta pela ref, e o nome da branch pode voltar se estiver livre. (`x_contrato_c4b.md:7,15–16`, `x_verif_c6.md:11–15`) |

**MENOS-E-MAIS favorece (c)** pelo custo permanente do mecanismo e pela possibilidade de fazer a exclusão na origem, com quem abre sessões, jobs e checkouts. O trecho sobre cadastro, motor, fechamento e fila de pautas tem esse âmbito próprio. O piso de 10 colaboradores de ENTRADA-DE-OBRA tampouco é o piso de disco. Aqui a obra já existe e tem piso próprio em cópias e GiB. (`x_menos_e_mais.txt:1–11`, `CLAUDE.md:167–172,225–230`, `x_contrato_c4b.md:19`)

**Para (c), falta palavra do Ronald.** A frase que decide é **“Objetivo, em bin/retencao_disco.py (regra por produtor, como ja e)”**. “Quando: JA” dá urgência ao objetivo escrito. A L-004 exige o literal, e PARADA 5 dá autonomia para o encaixe técnico dentro dele. A palavra que falta é autorizar que **a primeira baixa de `wt` seja feita em ato único sobre o lote reconferido, fora do produtor**, com as mesmas proibições e provas. Tocar arquivo que prod usa continua sujeito ao `!` da PARADA 2. (`x_aval_1318.txt:1`, `app/docs/LEIS.md:62`, `CLAUDE.md:181–184,203–218`, `.claude/skills/paradas-e-avais/SKILL.md:37–44`)

## Contrato do ato, após o aval

1. **Fechar o lote e a janela.** Partir exclusivamente das 77 linhas. Coordenar com o operador as sessões, jobs, Codex, Git e serviços que possam usar os caminhos ou mudar a ordem, o registro ou as branches. Segurar a trava de disco e o `flock` por diretório até a baixa correspondente. Conferir a cobertura dos processos fora da admissão Codex, inclusive namespaces de contêiner. Se um acesso plausível ficar ilegível ou puder começar durante a baixa, vetar os itens alcançáveis. (`x_aval_1318.txt:1`, `x_contrato_c4b.md:15–16`, `bin/codex_admissao.py:265–268,294–306`, `bin/retencao_disco.py:1160–1172`)
2. **Provar por item e publicar antes de remover.** Registrar caminho canônico, dispositivo/inode, registro e repositório comum, SHA, branch ou detached, bytes alocados, obra e prova vigente do pouso ou fecho. Para comboio, conferir **todas** as obras. Conferir topo e raias no estado atual. Vetar caminho protegido, raiz, `main`, `wt-vigia-tmux-132928`, registro travado ou `prunable`, worktree aninhada, identidade divergente, montagem e uso por caminho ou inode. Admitir árvore limpa ou só `!!` com `.pyc` regular sob componente `__pycache__`, sem links. Publicar pelo escritor existente o lote final e os vetos. Medir `df` antes do apply. Se o lote elegível ficar abaixo de **10 e 1,00 GiB**, respeitar o piso do contrato e conservar. (`x_contrato_c4b.md:9,15–19`, `app/docs/BACKLOG.md:8–9`, `app/docs/CORTES.md:648`, `bin/retencao_disco.py:582–612,768–781,895–912`, `app/core/esteira_vigia.py:919–921`)
3. **Baixar e provar imediatamente.** Sob exclusão, reconferir obra, uso, identidade, limpeza, SHA e branch. Criar `refs/rescaldo/<data>/<wt>` apontando para o SHA exato, sem sobrescrever ref conflitante, e reler antes de `git worktree remove` **sem `--force`**. Confirmar que sumiram caminho e registro. Só então tratar a branch direta, ainda no SHA salvo e livre de checkout. `branch -d` pode recusar uma ponta não integrada. Para as pontas fora da integração, a baixa exige a mesma exclusão, a conferência do SHA e a proteção dos commits que só o reflog alcança. Se essa prova faltar, conservar a branch. Se falhar remoção, conferência ou trilha, registrar o estado real, conservar a ref e parar antes da próxima baixa. (`x_contrato_c4b.md:7,15–18`, `bin/retencao_disco.py:784–804,824–853,963–989`, `x_verif_c6.md:11–13`)
4. **Colher o resultado.** Publicar por item `saiu`, `ficou` ou baixa parcial, com SHA, ref, estado da branch e motivo. Medir `df` depois e distinguir bytes alocados da lista do espaço efetivamente liberado. Em nova tentativa, reconferir também branches com o mesmo nome e SHA. Para voltar, `git worktree add --detach <caminho> <ref>` recupera a árvore do commit; `git worktree add -b <branch> <caminho> <ref>` recupera também o nome livre. Índice, reflogs e conteúdo fora do commit exigem rescaldo próprio. (`x_aval_1318.txt:1`, `x_contrato_c4b.md:7,16,18`, `x_verif_c6.md:13,37`, `bin/retencao_disco.py:824–834,1126–1132`)
5. **Deixar fora deste ato.** Cópias soltas, sujas ou com ignorados além do cache admitido, a via dos três silêncios por 72 h, sessões, `/tmp/claude-1001` e Docker. Para sessões seguem devidas as quatro conferências de leitores. Para Docker seguem devidas a listagem e a prova de que nenhum contêiner usa o volume, com prod, `sombra_db` e `juliani_db_test` protegidos. Deixar `codex_ws` à regra existente e semear a trilha do ato no RELATO sem renovar o carimbo dos produtores antigos. (`x_aval_1318.txt:1`, `x_contrato_c4b.md:3,17`, `bin/retencao_disco.py:213–241,336–363,1191–1197`, `bin/gerar_codex_estado.py:77–84`, `bin/codex_limite_estado.py:99–105`)

**Itens do seco que ficam retidos pela evidência disponível**

- **`wt-comboio-0412-0350`** contém `INTERVALO-PRE-ASSINALADO-CONTRATO`, presente na raia PRODUTO da cópia. Há prova dos quatro pousos do comboio. O veto da ordem vigente ainda incide. (`x_seco_c6.txt:70`, `app/docs/RELATO.md:3094,3145–3146`, `app/docs/BACKLOG.md:8–9`, `x_aval_1318.txt:1`)
- **`wt-codex-custo-de-coordenacao-obra-pronta-acorda-{084809,130703,161013}`**. Há pouso anterior, reabertura explícita, pouso da fatia `tv1b` e uma volta `tf2` reprovada com pergunta em aberto. O estado apto à baixa das três fica [nao verificado]. (`x_seco_c6.txt:10–12`, `app/docs/BACKLOG.md:2422`, `app/docs/RELATO.md:187,268,2949`)
- **`wt-codex-abono-x-saida-antecipada-{045441,204203,235957}`**, **`wt-codex-classe-d-na-frente-da-e4d-200048`** e **`wt-codex-vermelho-de-base-0612-2210-{050807,060351,130625,144435,155600,183357}`**. Há pousos anteriores ou parciais, com trabalho posterior documentado. O fechamento vigente da volta ou da fatia a que cada cópia pertence fica [nao verificado]. (`x_seco_c6.txt:4–7,64–69`, `app/docs/RELATO.md:2395–2396,3372,4265,4673`, `app/docs/RELATO-ARQUIVO.md:57931–57932`, `app/docs/BACKLOG.md:2482,2864`)
- **`wt-comboio-atomicidade-alarme-0201`** tem vínculo [nao verificado]. Para **`wt-comboio-fuj-f4-fds-101037`**, o SHA identifica as três partes, mas o comboio foi separado. O pouso da FUJ e o pouso posterior da FDS estão documentados. A prova vigente das três partes fica [nao verificado]. Para **`wt-comboio-os6-grade-{182903,185720}`**, há registro de pousos das duas obras. Confirmar a composição de cada checkout e a ordem vigente antes de liberar. (`x_seco_c6.txt:71,73–75`, `app/docs/RELATO-ARQUIVO.md:57211,57220,57293–57294`, `app/docs/BACKLOG.md:2343`, `app/docs/RELATO.md:260,273,383,399–400`)
- **`wt-codex-retrato-pdf-corta-por-que-012113`** tem registro de GREEN da c1, e **`wt-codex-retrato-pdf-corta-por-que-062609`** tem pouso documentado do item 2. Confirmar o fechamento e o vínculo vigente do primeiro antes de baixá-lo. Para as demais candidatas, inclusive as que têm pouso documentado, a prova no host de ordem, identidade, limpeza e uso continua [nao verificado]. (`x_seco_c6.txt:4–80`, `app/docs/RELATO-ARQUIVO.md:57009,57202`, `x_contrato_c4b.md:15`)

## Pergunta de lei

**Para a LIMPEZA, nenhuma lei nova é necessária para decidir o LAÇO ou conservar os casos duvidosos.** A pergunta ao Ronald é de **escopo do aval**. Li a L-004 e PARADA 2, que fixam o literal e o `!`; PARADA 3 e 5, que separam lacuna de lei de decisão técnica; L-001, L-002 e L-007, que mandam usar a origem, a autoridade existente e a trilha; L-105 e L-107, que regem pouso de instrumento; L-119, que explica o retorno das interrompidas; e L-117, que reserva lei nova ao corte literal. O corte do vigia veta sua cópia nominalmente. Os avais antigos de rescaldo eram de censo e registro, e o VIGIA-DISCO-V2 dá a regra herdada por produtor. A permissão específica de baixa e seus vetos vêm do aval 1318. (`app/docs/LEIS.md:59–65,131–133,138–140`, `CLAUDE.md:181–224`, `.claude/skills/paradas-e-avais/SKILL.md:37–44`, `app/docs/CORTES.md:648`, `app/docs/PROMPTS.md:2169,2369,3050–3051`, `x_aval_1318.txt:1`)

**Há uma pergunta de lei relacionada já aberta no RELATO**, da ACORDA `tf2`. Ela pergunta se o pouso exclui a obra para sempre da cabeça da OCIOSA ou se vale o instante do encerramento. `TRAVA-VENCIDA-FONTE` escolhe a fonte, sem fixar prazo. `ACORDA-SEM-LACO` manda considerar o depois, mas o próprio registro aponta que o `r.rc` do rito vem depois do commit. `pousos()`, `encerradas()` e `_antes_do_fim()` mostram os dois comportamentos existentes. Para a limpeza, basta conservar quando houver reabertura, estado conflitante ou prova insuficiente. (`app/docs/RELATO.md:187,235,268`, `app/docs/PROMPTS.md:3469,3542`, `bin/rc_sem_colher.py:431–461`, `x_contrato_c4b.md:11,15`)

## 12/12 17:18 · sessao b60e2c5d69f8 · SAIDA-NOTURNA-NO-DIA-CERTO · leitura · origem=Code

RESUMO: bloqueia 2 | proximo: unificar a proteção da irmã no fecho automático e provar a contagem dos falsos terminais | onde: app/chamados/services/becos.py:56 · app/chamados/services/vigia_fio.py:822

## 1. Irmã pronta — bloqueia

**O caminho é herdado.** Pelo diff fornecido, a base já carimbava `fato_ocupado` por identidade e já disparava o `post_save`. O callback de outra pergunta e o `fechar_becos_disputa --apply` já chegavam ao mesmo ato de fecho. D2 restringe o carimbo terminal a `is True`. A c31 acrescenta uma proteção na cauda e outra no callback da própria pergunta carimbada. A outra pergunta e o comando continuam passando. A comparação é pelo patch fornecido, com a árvore Git da base [nao verificado]. `app/chamados/models.py:3701–3706,3745–3747,3830–3835,5150–5155` · `app/chamados/signals.py:241–256` · `app/chamados/services/materializacao.py:2304–2310` · `app/chamados/management/commands/fechar_becos_disputa.py:39–58`

**O cron configurado roda `--alarme` às 07h10.** O comando só aplica quando recebe `--apply` sem `--alarme`. O cron efetivamente instalado e quaisquer execuções avulsas em produção ficam [nao verificado]. `app/config/crons.py:663,2102–2103` · `app/chamados/management/commands/fechar_becos_disputa.py:22–30,52–70`

**Menor cura proposta para a c32.** Tirar a exceção do receiver e reaproveitar a condição de preservação em **um único ponto de decisão dos atos de fecho automático**, com a disputa relida sob a trava e o inventário `perguntas_prontas_da_disputa`. No beco, a decisão precisa valer também para o fecho que pode acontecer **dentro** do resolver S128, antes de o ato retornar à última linha do beco. Aplicar a mesma decisão à cauda do lote, da validação e do passivo, e aos fechos automáticos que alcancem a mesma disputa pela cascata. C7 continua decidindo se a disputa pode fechar. O ato automático decide se já pode retirar a irmã do Regularizar. O alarme do beco pode ler essa mesma decisão de execução para contar o que realmente ficou por fechar. `app/chamados/signals.py:247–256` · `app/chamados/services/becos.py:25–35,43–67` · `app/chamados/services/disputa_emissao.py:2292–2315` · `app/chamados/services/materializacao.py:2290–2325,2394–2402,2510–2511` · `app/chamados/services/validacao.py:859–862` · `app/chamados/services/passivo_validado.py:480`

A condição precisa reconhecer o estado **da disputa**, inclusive uma irmã distinta da pergunta recusada quando `False` ou `None` deixou `COLISAO` com via vazia e a validação pôde continuar no lote ou passivo. Nessa saída, a presença de `fato_ocupado` sozinha perde o caso. O Regularizar depende de `fechada_em` nulo, e o S144 pode carimbar sem plantar depois do fecho. **Bloqueia** porque o contrato c28, §4, exige que a irmã siga alcançável e põe a cura no ato que a retirou da fila. É um requisito da obra mesmo com o caminho herdado. `x_laco_c28_contrato.md:1` · `app/docs/LEIS.md:59,62` · `app/chamados/services/materializacao.py:1933–1949,2304–2310` · `app/chamados/juizes.py:1617–1620` · `app/chamados/services/fio.py:161–181` · `app/chamados/signals.py:153–171` · `app/chamados/tests/test_a27_recusa_com_dono.py:357–374,466–498`

## 2. D3 — a medição bloqueia, a recuperação automática vai para fila

**D3 exige reabertura com trilha pela porta existente.** O aval enumera “D3 reabertura da recusada” e, à parte, “contador vigia esperado 0”. O contrato c28, §3, identifica a elegibilidade na Relavra como trabalho separado. Na c31, o POST reencontra a disputa **aberta** sob trava e inclui a respondida `fato_ocupado` fora da tranca quando o próprio marco retorna algo diverso de `True`. O escritor fotografa resposta e validação antes de limpar a projeção. O RED cobre esse caminho sobre um terminal legado sintético. `app/docs/PROMPTS.md:2161` · `app/chamados/juizes.py:1980–1990` · `app/chamados/services/acoes_disputa.py:105–118` · `app/chamados/views.py:1416–1438` · `app/chamados/services/disputa_emissao.py:1696–1699,1730–1750` · `app/chamados/tests/test_a27_recusa_com_dono.py:518–548`

**O zero atual é cego para essa classe.** `vigiar_fio_morto` publica `VFM|MATERIALIZADA_VIVA` a partir de `materializada_viva` → `carimbos_sem_lastro_por_dono`. A contagem parte de disputas abertas e de `q_carimbo_desfazivel`, que exclui `fato_ocupado` por identidade. Ela ainda exige C6 vivo, e C6 encerra a leitura logo que encontra validação. A Relavra usa o mesmo filtro e preserva a validação ao descarimbar. Abrir o filtro sozinho deixa a pergunta validada fora da contagem e sem a reabertura com foto que D3 pede. No contador atual, o esperado zero é do balde `aberta`; o balde `exportada` tem dono DP e segue sem esperado. `app/chamados/management/commands/vigiar_fio_morto.py:196,231–233` · `app/chamados/services/vigia_fio.py:805–835,864–868` · `app/chamados/services/relavra_via.py:171–184,206–207,236–246` · `app/chamados/models.py:3031` · `app/chamados/juizes.py:1613–1620`

- **Bloqueia o aceite da matriz.** A c32 precisa entregar uma leitura pelo Vigia que encontre o terminal já gravado, inclusive validado, pelo carimbo e pela lâmpada do próprio marco. Provar que o contador sobe com o legado e cai após o POST real. Identificar `False` e `None` na evidência, bem como fechadas e trancadas que a porta de supervisão não alcança. O valor real do contador, a recuperação de #51467 e o estado atual de #56641 ficam [nao verificado]. `app/docs/PROMPTS.md:2161` · `app/docs/BACKLOG.md:2581` · `app/docs/LEIS.md:60–62` · `app/chamados/juizes.py:1039–1047,1980–1990`
- **Fila com dono para a intervenção no acervo fora da porta entregue.** Supervisão trata as corrigíveis em disputa aberta. [nome] é o dono da porta administrativa da fechada. DP é o dono das entregues, com `!` para tocar o gravado. Ampliar a Relavra ou automatizar a recuperação é trabalho separado, conforme o contrato c28, §3. `app/chamados/services/acoes_disputa.py:105–118,242–283` · `app/chamados/services/vigia_fio.py:805–818` · `CLAUDE.md:170–173` · `app/docs/PROMPTS.md:2161`

## Brief do construtor c32

**CENSO FECHADO**

leitores:

- **Dia e texto.** `data_do_fato_de`, slot e instante do plantio, leitura do marco e atribuição T1. App e Fio exibem o texto gravado. `app/chamados/services/fio.py:40,75–94` · `app/chamados/juizes.py:372,1039–1080` · `app/chamados/services/materializacao.py:695,777–795` · `app/ponto/juiz_batida.py:109–133` · `app/ponto/turnos.py:3079` · `app/api/views.py:1136–1138` · `app/templates/chamados/partials/modal_fio.html:163`
- **Colisão, recibo e fila.** S148, catálogo `COLISAO`, lâmpada, C6/C7, recibo de aplicação, inventário de prontas e resolução da disputa aberta pelo Fio. `app/ponto/registro_batida.py:213–228` · `app/chamados/catalogo/recusa.py:85,96` · `app/chamados/models.py:2077,3701–3706` · `app/chamados/juizes.py:1613–1620,1657–1664` · `app/chamados/services/materializacao.py:959–985,2394–2402` · `app/chamados/services/fio.py:121–134,161–181`
- **D3 e acervo.** Contagem de corrigíveis no cartão e reconferência sob trava. Filtro compartilhado pela Relavra, fábrica da célula, migração do dia do turno e Vigia. `app/chamados/templatetags/chamados_tags.py:248` · `app/chamados/juizes.py:1980–1990` · `app/chamados/services/acoes_disputa.py:105–118` · `app/chamados/services/relavra_via.py:171–184` · `app/chamados/services/fabrica_da_celula.py:148–156` · `app/chamados/management/commands/migrar_data_evento_dia_do_turno.py:483–493` · `app/chamados/services/vigia_fio.py:821–835`

escritores:

- **Emissão e batida.** `_criar_pergunta_se_couber` → `PerguntaDisputa.abrir` → `gravar_dia_do_fato` e inserção. O plantio passa o instante e `data_turno` ao registrador. `app/chamados/services/disputa_emissao.py:841,892–901` · `app/chamados/models.py:3542–3561` · `app/chamados/services/fio.py:1067` · `app/chamados/services/materializacao.py:1700–1710` · `app/ponto/registro_batida.py:171,221–254`
- **Validação e recusa.** Unidade, granular e passivo convergem em `_materializar_uma` → `_carimbar_recusa` → `carimbar` → lavra e `DecisaoPergunta.registrar`. A ocorrência tem escritor e autor próprios. A devolução unitária O261 continua na validação. `app/chamados/services/validacao.py:164,844–862,1194–1206` · `app/chamados/services/passivo_validado.py:568,615–630` · `app/chamados/services/materializacao.py:1904–1950,2114,2281,2507–2511` · `app/chamados/models.py:3775–3789` · `app/chamados/services/nota.py:85–111`
- **Fecho.** Cauda, callback e `--apply` do beco, e S128 escrevem pela porta `DisputaSupervisao.fechar`. Conferir as outras entradas no mesmo estado antes de encerrar o censo da c32: auto-fecho da emissão, fecho por ausência e o avulso `encerrar_perguntas_com_fato`, que pode chegar pela terceira pergunta de uma disputa. Desligamento, decisão do admin e tranca têm portas próprias. `app/chamados/services/materializacao.py:1265–1268,2290–2325` · `app/chamados/services/becos.py:56–67,80–94` · `app/chamados/management/commands/fechar_becos_disputa.py:52–58` · `app/chamados/services/disputa_emissao.py:1323–1333,2310–2315` · `app/chamados/management/commands/encerrar_perguntas_com_fato.py:41–51,81–95` · `app/chamados/models.py:2281–2341` · `app/chamados/services/competencia_trancada.py:221–235`
- **Reabertura.** POST de supervisão → `reabrir_para_correcao` → foto em `DecisaoPergunta.registrar` → `descarimbar_em_lote`. A Relavra tem o ato distinto `desfazer_carimbo_sem_lastro` → `descarimbar`. `app/chamados/urls.py:21` · `app/chamados/views.py:1429–1438` · `app/chamados/services/disputa_emissao.py:1730–1751` · `app/chamados/services/relavra_via.py:236–251`

**DECISÕES E ENTREGAS**

- D1: Emitir a data civil do marco e gravar o dia do turno em `data_evento`. Entregar o RED de 28/10 pela emissão e pelo registrador. A c31 cobre o nominal com papel da lâmpada. Para a ponta sem papel e a origem `batida_sem_par`, conferir o alcance do derivador existente. A rota real de #51467 fica [nao verificado]. `app/docs/BACKLOG.md:2581` · `app/chamados/models.py:3549–3559` · `app/chamados/juizes.py:1062–1080` · `app/chamados/tests/test_a27_recusa_com_dono.py:284–297`
- D2: Manter a recusa S148 na origem, com célula relida, `is True`, autor, motivo, ocorrência e lavra atômicos. Entregar a proteção compartilhada dos fechos automáticos sob trava, com recibo real de fecho. Preservar o `atomic` por item classe A e a devolução O261 onde já existe. `app/docs/PROMPTS.md:2161` · `app/chamados/services/materializacao.py:1904–1950,2304–2325` · `app/chamados/models.py:3701–3709,3775–3789` · `app/chamados/services/validacao.py:844–862,1194–1206`
- D3: Entregar o POST de reabertura com foto e uma medição de leitura pelo Vigia para os `fato_ocupado` materializados cujo próprio marco ficou sem `True`. Reusar o leitor do marco e a elegibilidade da porta para identificar os corrigíveis. Provar o contador sobre o estoque sintético antes e depois do POST. Reportar o zero real como [nao verificado] até haver medição na fonte. `app/docs/PROMPTS.md:2161` · `app/docs/LEIS.md:60–61` · `app/chamados/juizes.py:1039–1047,1980–1990` · `app/chamados/services/vigia_fio.py:805–835` · `app/chamados/tests/test_a27_recusa_com_dono.py:518–548`

**REDs e mutantes exigidos**

| RED | Resposta da regra e mutante que deve falhar |
|---|---|
| `test_RED_emissao_28_10_cobra_29_10_e_planta_S_no_turno_28` | Texto `29/10`, `data_evento=28/10`, `S` às 06:46 de 29/10 no registrador real, `data_turno=28/10` e T1=28/10. Matar texto em D, instante em D e `data_turno` em D+1. `app/chamados/tests/test_a27_recusa_com_dono.py:284–297` |
| `test_RED_s148_col999_e_56641_so_termina_com_true_do_proprio_marco` | Reproduções sintéticas dos casos nominais. `False`, `None` e `1` deixam motivo e ocorrência sem terminal. `True` grava via, autor e lavra no mesmo instante, preserva o espelho e deixa uma ocorrência no reenvio. Matar truthiness, lâmpada alheia ou cacheada, retorno à identidade, perda de motivo/autor/lavra, relógio duplo e ocorrência duplicada. `app/docs/BACKLOG.md:2581` · `app/chamados/tests/test_a27_recusa_com_dono.py:299–335` · `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:107–191` |
| `test_RED_ocorrencia_da_colisao_identifica_o_autor` e `test_RED_falha_de_lavra_ou_ocorrencia_reverte_o_ato` | No recorte sem banco, conferir `self.ocorrencia.call_args.kwargs['autor_user'] is self.autor`. Na integração, conferir `FollowupChamado.autor_user_id == autor.pk`, além do autor do carimbo. Matar **`autor_user=None`** com usuário persistido, falha de lavra engolida e rollback parcial após gravar lavra ou ocorrência. O sobrevivente foi relatado no `x_verif_c31.md`, §8. A execução do mutante nesta leitura fica [nao verificado]. `app/chamados/services/materializacao.py:1930–1950` · `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:116–130,193–218` · `app/chamados/tests/test_a27_recusa_com_dono.py:337–355` |
| `test_RED_regularizar_irma_apos_callback_de_outra_pergunta_e_apply_do_beco` | Em cenários independentes, adiar a irmã sob a trava, deixar pai resolvido e C7 liberando, disparar `post_save` real da outra pergunta com callbacks executados e chamar `fechar_becos_disputa --apply` pela CLI Django. Cobrir também a entrada S128 e a recusa sem terminal com irmã pronta onde o D2 a alcança. Antes do POST, disputar aberta e irmã ainda pronta, sem batida. Depois do último POST real `modal_fio` com `regularizar_disputa`, exigir `Batida(pergunta_origem=irma)`, materialização da irmã e **`self.assertIsNotNone(DisputaSupervisao.objects.get(pk=p.disputa_id).fechada_em)`**. Matar guarda só na cauda, só no callback da colisão, só depois de S128 e guarda que continua impedindo fecho depois da última pronta. `app/chamados/tests/test_a27_recusa_com_dono.py:466–498` · `app/chamados/services/becos.py:56–67` · `app/chamados/services/disputa_emissao.py:2310–2315` |
| `test_RED_d3_post_reabre_com_foto_e_vigia_ve_o_legado` | Semear terminal legado **validado**, provar contador positivo e PK presente, fazer o POST anunciado, exigir uma `REABERTURA` com texto, instantes e autor originais, projeção limpa e contador em zero no recorte. Controles com lâmpada `True` e dia trancado. Matar filtro que esconde o legado, dependência de C6 vivo para a medida, abertura de verdadeiro terminal e limpeza sem foto. `app/chamados/tests/test_a27_recusa_com_dono.py:518–548` · `app/chamados/juizes.py:1980–1990` · `app/chamados/services/vigia_fio.py:821–835` |
| REDs de contrato já nomeados no A27 | Colisão diurna no lote/passivo conserva validação sem nova `DEVOLUCAO`. Falha do segundo item classe A desfaz só o segundo. Desligamento fecha a muda. O comando de fato conta só fecho efetivo. Data trocada sob trava dá `DATA_EM_DISPUTA` antes de escrever. Matar devolução genérica, remoção do savepoint por item, veto global, contagem incondicional e memo velho. `app/chamados/tests/test_a27_recusa_com_dono.py:357–464,500–516` |

## Pergunta de lei

**Nenhuma para a c32.** As candidatas lidas resolvem o recorte:

- **L-085 e contrato de turno/marcos** dão a pertença ao dia de início. **L-061 e 4a** dão a autoridade da lâmpada do próprio marco e o papel de leitura do Vigia. `app/docs/LEIS.md:95,117` · `app/core/contratos_estruturais.py:224–231` · `.claude/skills/crons-e-tabuleiro/SKILL.md:11–15`
- **L-001, L-002, L-003 e L-007**, com os contratos de batida e chamado, dão origem da cura, mesma autoridade para leitura e medição, escritor canônico e trilha. **L-070** exige que a prova morda a mudança de regra. `app/docs/LEIS.md:59–65,97` · `app/core/contratos_estruturais.py:91–100,265–275,501–506`
- **L-130, L-051 e o aval D1–D3** resolvem a foto da reabertura, a fronteira da tranca e o alcance da obra. **L-004, MENOS-E-MAIS e PARADA 5** deixam o encaixe do fecho, a trava e a leitura do contador como decisões técnicas dentro desse alcance. `app/docs/LEIS.md:62,92,151` · `app/docs/PROMPTS.md:2161,2167` · `app/docs/CORTES.md:628,638` · `CLAUDE.md:175–200` · `.claude/skills/paradas-e-avais/SKILL.md:40–46`

## 12/12 17:17 · sessao 384858cf110f · FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO · leitura · origem=Code

RESUMO: bloqueia 5 | proximo: provar a sucessão por ID na sombra e fechar os REDs da c91 | onde: app/chamados/reconciliador.py:1820

## 1. O que falhou e o que adiou

A sombra registrou **48 eventos debitados em cinco colaboradores**, todos sem baixa, de `0→1` tentativa, com `sem vínculo demonstrável com a lavra`. O consumidor produziu o diagnóstico na admissão da unidade e o gravou por ID. Nos cinco grupos, a sonda registrou zero exceções capturadas. (x_sonda_falhas.txt:3, :59, :67, :74, :135, :144; app/chamados/reconciliador.py:1814, :1890)

| Colaborador | Falha de vínculo | Adiamento observado no lote |
|---|---:|---|
| col220 | 23 | Chamado `44048`, `COBRANCA_ORFA_REGENERACAO`. (x_sonda_falhas.txt:4, :5, :29) |
| col727 | 2, IDs `125931` e `125943` | Sem guarda registrada. Os IDs `128474` e `128475` baixaram com zero tentativas. (x_sonda_falhas.txt:60, :63, :65) |
| col902 | 1, ID `127751` | Chamado `44569`, `CSF_COM_CONVERSA_PRESERVADO`. (x_sonda_falhas.txt:68, :69, :71) |
| col1039 | 21 | Chamado `39967`, com `COBRANCA_ORFA_REGENERACAO` e `CSF_COM_CONVERSA_PRESERVADO`. As duas guardas produzem um adiamento do lote. (x_sonda_falhas.txt:75, :76, :98; app/chamados/reconciliador.py:2164, :1871) |
| col1086 | 1, ID `128142` | Chamado `44610`, `CSF_COM_CONVERSA_PRESERVADO`. (x_sonda_falhas.txt:136, :137, :139) |

São registros `EventoCelula` **com célula encontrada e sem a chave `politica_lavra`**, no formato legado para a validação de vínculo. Todos têm `julgada_em > criado_em` e 40 também têm `veredito_em > criado_em`. O código confere primeiro `celula_id`, `colaborador_id` e `data`, depois verifica a presença da política e de `despacho_suspenso`. Para o legado que passa essas checagens, qualquer um dos cinco carimbos da célula posterior a `evento.criado_em` basta para devolver `(False, False)`. A sonda mostrou esse retorno e os carimbos, mas a igualdade das datas, o JSON integral, o emissor de cada ID e a existência de sucessora ficaram [nao verificado]. (x_sonda_falhas.txt:6, :28, :61, :70, :77, :97, :138; app/escala/models.py:1872; app/chamados/reconciliador.py:1912, :1928)

Os quatro adiamentos observados vieram do juiz de CSF nos **dias dos eventos admitidos**. A guarda de regeneração protege a cobrança cujo fundamento precisa ser rejulgado pelo emissor. A guarda de conversa protege a resposta sem veredito na origem ou no destino. A sonda registrou chamado e dia, então a associação a cada ID sem débito e o eventual teto de pergunta órfã por ID ficam [nao verificado]. (app/chamados/reconciliador.py:2147, :2164, :1470; app/ponto/supra_juiz.py:681, :754; app/escala/services/regeneracao.py:20; x_sonda_falhas.txt:5, :69, :76, :137)

## 2. Legado, c90 e main

- **Estado legado demonstrado na sombra.** Os registros já estavam pendentes antes da chamada da c90. **Falha da candidata demonstrada.** A admissão da cópia converteu o vínculo recusado em débito. Se a sucessão legítima for demonstrada, debitar esse evento é defeito de compatibilidade. O primeiro commit que passou a debitar e a legitimidade individual dos 48 ficam [nao verificado]. (x_sonda_falhas.txt:29, :63, :71, :110, :139; app/chamados/reconciliador.py:1814, :1893)
- **Guardas corretas.** Conversa sem veredito e cobrança órfã de regeneração têm autoridade escrita. O contrato vigente manda o reconciliador consultar o juiz único antes da relavra. A correção do vínculo deve preservar esse adiamento. (app/docs/PROMPTS.md:3549, :3559; app/ponto/supra_juiz.py:681; app/escala/services/regeneracao.py:20)
- **Main `da8da484c`.** O laudo fornecido descreve a main passando o lote ao processamento, fazendo o financeiro quando há pedido ainda sem recálculo, e chamando fábrica e ponta pequena se o fluxo chegar lá, inclusive com `adiar=True`. Adiamento sem falha conserva baixa, tentativas e erro. Exceção ou falha reportada debita. O laudo relata **46 de 48 listados ainda sem baixa e 77 pendentes no total, todos com zero tentativas e sem erro**. A cópia não disponibilizou o objeto Git da main para conferência. A correspondência entre as duas listas de 48, a passagem de cada ID pelo cron da main e o retorno dos auxiliares naquele hash ficam [nao verificado]. (x_fila_presa.md:5, :7, :14; app/ponto/tests/folha_c89_sonda.py:440)

## 3. Efeito esperado no pouso [nao verificado]

Se os mesmos IDs chegarem vivos com zero tentativas, repetirem a recusa e cada diagnóstico for gravado, cada um acumula **uma tentativa por chamada que o alcançar**. A mesma chamada exclui IDs já lidos. O cron configurado roda a cada minuto, com seleção padrão de 500 por lote e orçamento de 45 segundos checado entre lotes. Na quinta tentativa, o ID segue sem baixa, sai da seleção viva e entra no contador de mortos. Se a gravação do diagnóstico falhar, o placar pode acusar falha sem subir a tentativa. O calendário real dessas passagens em produção fica [nao verificado]. (app/config/crons.py:394; app/chamados/reconciliador.py:1548, :1585, :1596, :1705, :1765, :1807, :1893; app/chamados/management/commands/consumir_eventos_celula.py:54, :74)

O ID recusado fica fora de `validos`, portanto ele próprio deixa de levar seu dia à fábrica de perguntas e à ponta pequena, e deixa de admitir a célula para os efeitos da unidade. Outro evento válido do mesmo dia pode levá-lo. A etapa financeira de um pedido explícito vem antes, e o despacho mensal derivado de uma lavra depende da origem admitida e da entrega pela porta. Nos quatro lotes com CSF, os demais eventos válidos ainda podem executar fábrica e ponta pequena enquanto a guarda segura a baixa. Quais perguntas, pedidos mensais, rubricas ou TXT mudariam para esses IDs em produção fica [nao verificado]. (app/chamados/reconciliador.py:1723, :1829, :1848, :1856, :1871; app/chamados/services/fabrica_da_celula.py:288; app/ponto/services/ponta_pequena.py:110; app/ponto/portas/celula.py:1219)

**Além dos cinco, zero outros grupos com falha nessa chamada.** Os quatro adiamentos do placar são explicados pelos quatro lotes de CSF acima. Entre os IDs detalhados, há **48 débitos, 29 pendências sem débito e duas baixas**. O placar registrou 500 eventos, 13 em `perguntas` e 42 em `ponta_pequena`. `perguntas` soma a retratação de perguntas absolvidas e o consumidor descarta o retorno da fábrica. O total de perguntas novas, o motivo individual das 29 pendências e o estado de toda a fila após a chamada ficam [nao verificado]. (x_sonda_falhas.txt:3, :29, :63, :71, :98, :139; app/chamados/reconciliador.py:1713, :1761, :1847, :1864, :1871, :2105)

## 4. Cura escolhida

**Reaproveitar a baixa por sucessão na unidade de célula**, imediatamente depois de `_vinculo_da_lavra`, sob as travas já usadas para reler fila e célula. Para um legado sem política, sem suspensão e sem pedido financeiro, exigir a mesma chave `(alias, schema, célula, colaborador, dia)` e prova positiva de que uma relavra posterior desse fato publicou a **foto vigente**, pela identidade canônica. Um carimbo posterior, um PK maior isolado ou um simples despertar são insuficientes como prova. O caminho financeiro também chama `_vinculo_da_lavra`, por isso a compatibilidade cabe na admissão da unidade de célula. (app/chamados/reconciliador.py:1793, :1814, :1832, :1908, :1934, :2001; app/ponto/portas/celula.py:1156, :1176, :1344)

Com sucessão provada, o legado entra apenas em `superados`. Se a sucessora já baixou, a prova permite a baixa; se a sucessora for admitida no mesmo lote, ambos podem baixar quando a unidade ganhar baixa; se há sucessora identificada e ainda falta sua baixa ou admissão, o legado espera com motivo e sem novo débito. Célula ausente, chave divergente, política inválida ou sucessão ambígua mantêm a falha. Os efeitos recebem só `validos`. A entrega mensal preserva a deduplicação por origem e competência, e o financeiro preserva a trava e o carimbo de recálculo. (app/chamados/reconciliador.py:1814, :1832, :1848, :1864, :1871, :1893, :1993, :2087; app/ponto/portas/celula.py:1245)

**Alternativas comparadas.** Aceitar qualquer legado com célula encontrada engoliria a ambiguidade e poderia devolver o ID antigo ao lote de efeitos. Drenar na main pela porta operacional poderia baixar IDs que ainda fossem elegíveis, mas a própria main pode devolvê-los adiados. Para usar o dreno como pré-condição, a sessão operadora teria de executar o consumidor canônico da main antes do pouso e provar a baixa efetiva dos IDs, os débitos e mortos, os pedidos mensais e o comparativo do gravado com reversão e hash da 09. Essa execução e sua prova estão [nao verificado]. A cura restrita na admissão é a escolha pela L-001, pela L-081 e pelo contrato de outbox. (app/ponto/tests/test_folha_online_defasagem.py:229; x_fila_presa.md:7, :14; app/chamados/management/commands/consumir_eventos_celula.py:62; app/scripts/folha_c21_sessao.sh:2; app/ponto/tests/folha_c89_sonda.py:412; app/docs/LEIS.md:59, :108; app/docs/CORTES.md:502)

## 5. Brief do construtor da c91

### CENSO FECHADO

Censo estático da cópia para os três alvos da cura, incluindo as portas, os consumidores e os leitores do estado da fila afetado pela baixa. (app/escala/models.py:1859; bin/disjuntor.py:3081)

| Campo ou estado | Escritores | Leitores |
|---|---|---|
| `EventoCelula` com célula | `emitir_evento_celula`. Entradas diretas: save da lavra e folgas reescritas, pedido por regeneração, nascimento de chamado, signal de chamado, despertar de pergunta, turno fechado, vigia do prazo e semeadura. (app/ponto/portas/celula.py:1194, :1208, :1322, :1345; app/chamados/models.py:1047, :1166, :3901; app/chamados/signals.py:241; app/ponto/nucleo.py:97; app/ponto/services/vigia_de_hora.py:124; app/chamados/reconciliador.py:1647, :1660) | Seleção, trava e admissão da fila. Os dias admitidos alimentam rejunção, CSF, fábrica e HE. A unidade delimita as origens que podem produzir efeitos. (app/chamados/reconciliador.py:1585, :1691, :1798, :1848, :2147, :72; app/chamados/rejuncao.py:130; app/chamados/services/fabrica_da_celula.py:297; app/ponto/services/ponta_pequena.py:116) |
| `pedido_recalculo` e `politica_lavra` | O emissor com célula grava a identidade e as opções. A entrega de relavra cria o pedido sem célula, copia a política e grava trilha. O emissor mensal sem célula cria cadastro e estoque. (app/ponto/portas/celula.py:1189, :1199, :1235, :1249, :1256, :1289) | Publicações da foto e opções de efeito, filtro financeiro e revalidação, vínculo e prova de sucessão, classificação de estoque e selos, autoria e motivo do mensal, destino no DIFF. (app/chamados/reconciliador.py:88, :137, :1724, :1802, :1838, :1916, :1934, :1957, :1973, :1998; app/ponto/portas/celula.py:1236; app/ponto/services/fechamento.py:765, :1608; app/ponto/tests/folha_c89_sonda.py:170) |
| Baixa, tentativa, erro, carimbo financeiro e retenção | O consumidor dá baixa financeira e de célula, grava os diagnósticos, carimba recálculo e remove processados antigos. (app/chamados/reconciliador.py:1752, :1768, :1874, :1893, :2087) | Fila viva, mortos, idade, vigias de órfãs, absolvição e lastro, semeadura, vigia de hora, comandos, foto E4B e sonda/relatório do DIFF. (app/chamados/reconciliador.py:1534, :1585, :1596, :1608, :1623, :1645; app/ponto/services/lastro.py:520; app/ponto/services/vigia_de_hora.py:108; app/chamados/management/commands/consumir_eventos_celula.py:68; app/chamados/management/commands/reconciliar_chamados.py:70, :117; app/chamados/services/foto_e4b.py:280; app/ponto/tests/folha_c89_sonda.py:139, :183; app/ponto/tests/folha_c89_juntar_diff.py:168) |

### DECISOES

1. Alterar a admissão em `chamados/reconciliador.py` e a observação no DIFF. Usar a identidade existente e a baixa da unidade. Zero juiz novo, zero escrita de `politica_lavra` retroativa e zero mudança na porta de célula pelo construtor. Padrão `Transactional Outbox`, com idempotência pela chave do fato. (app/chamados/reconciliador.py:1814, :1832; app/docs/GLOSSARIO.md:17, :30; app/docs/LEIS.md:147; CLAUDE.md:58)
2. Obter na sombra, por ID, a chave, a presença de pedido ou suspensão, o ID da sucessora, sua identidade e sua situação de baixa. A prova precisa distinguir a relavra de um mero despertar posterior. Os dois IDs baixados de col727 são candidatos a conferir, com vínculo sucessor [nao verificado]. (x_sonda_falhas.txt:60; app/chamados/reconciliador.py:1838, :1912; app/ponto/portas/celula.py:1193, :1344)
3. Manter as guardas de negócio, a falha financeira individual e o rollback da unidade. Evidenciar os REDs na base, matar os mutantes, rodar a suíte da cópia e passar pela verificação e pelo opus final. Execução dos testes nesta leitura [nao verificado]. (app/chamados/reconciliador.py:1752, :1871, :1877; CLAUDE.md:22, :164; .claude/skills/cura-e-selos/SKILL.md:38)

| RED proposto | Resposta da regra e mutante que deve morrer |
|---|---|
| `test_RED_legado_espera_baixa_da_sucessora_da_mesma_foto` | Antes da baixa da sucessora identificada: pendente com motivo e zero débito. Após baixa comprovada ou baixa conjunta permitida: legado baixado e efeitos da sucessora uma única vez. Matar baixa antecipada, aceitação por carimbo/PK isolado, exclusão da prova já baixada e inclusão do legado em `validos`. (app/chamados/reconciliador.py:1832, :1848, :1871) |
| `test_RED_legado_sem_prova_continua_falhando` | Célula ausente, outra célula do mesmo colaborador, dia divergente, outro banco/schema, hash divergente, política inválida, suspensão e pedido explícito preservam suas recusas. Matar cada retirada de checagem e a conversão genérica de falha em adiamento. (app/chamados/reconciliador.py:1912, :2001; app/ponto/tests/test_folha_online_defasagem.py:177, :229, :709) |
| `test_RED_sucessao_respeita_csf_rollback_e_repeticao` | Exercitar conversa, órfã de regeneração e as duas juntas. Enquanto vigentes, guardar o motivo e preservar chamado e baixa. Depois da liberação pela porta, obter uma única trilha e o despacho elegível uma vez. Forçar falha depois de um efeito e intercalar duas passadas. Matar remoção de guarda, baixa antes do efeito, leitura fora da trava e duplicação de pedido. (app/ponto/tests/test_e4b_c12_conversa.py:174, :197; app/ponto/tests/test_folha_online_defasagem.py:301, :316; app/ponto/portas/celula.py:1245) |
| `test_RED_diff_por_id_conserva_adiado_e_reprova_falha` | No mesmo ensaio, exercitar baixa, adiamento conhecido e falha, inclusive encerrando diagnóstico sem novo débito. Exercitar também morto, pendência sem motivo e pedido mensal sem baixa. Matar o uso exclusivo do agregado, a tolerância a qualquer pendência e a supressão de falha sem incremento. (app/ponto/tests/folha_c89_sonda.py:210, :227, :233; app/chamados/reconciliador.py:1890) |

**DIFF por ID.** Registrar estado anterior e posterior, decisão, motivo emitido pelo ramo real e evidência associada, como chamado, pergunta ou sucessora. **Baixa** exige `processado_em` e, para o mensal devido, prova da etapa financeira. **Adiamento** mantém o ID sem baixa e sem novo débito, com causa observada. **Falha** inclui diagnóstico do consumidor, novo débito, morto, mensal sem baixa ou pendência sem causa demonstrada. Guarda comprovada no estoque inicial pode constar como pendência esperada. Se impedir medir um ato ou comparar o gravado, publicar a medição como **bloqueada**, com os IDs e motivos. Levar o resultado por ID ao relatório da fila e dos atos, preservando as checagens de reversão e da 09. (app/chamados/reconciliador.py:1847, :1871, :1890, :2087; app/ponto/tests/folha_c89_sonda.py:205, :210, :251, :412; app/ponto/tests/folha_c89_juntar_diff.py:134, :168; app/docs/PROMPTS.md:3630)

## 6. Pergunta de lei

**Nenhuma pergunta de lei impede a c91 restrita.** O que falta é evidência da sucessão dos IDs e do impacto, ambos [nao verificado]. As candidatas lidas dão estas respostas:

- **L-001, L-081, L-099 e contrato O-OUTBOX** sustentam corrigir a admissão pela prova mais restrita, com idempotência pela chave do fato. **L-127** descreve a via de migração em etapas caso o estoque exija uma operação própria. (app/docs/LEIS.md:59, :108, :122, :148; app/docs/CORTES.md:502; app/docs/PLANO-PADROES.md:88)
- **E4B-CONTRATO-UNICO e E4B-PERGUNTA-SAI-DO-RECONCILIADOR** já decidem quem julga CSF e a reescrita. A liberação da conversa segue pela porta que acorda as células, e o rejulgamento da cobrança órfã cabe ao emissor. (app/docs/PROMPTS.md:3549, :3559; app/chamados/signals.py:287; app/escala/services/regeneracao.py:20)
- **L-124, L-113 e DINHEIRO 2**, com o **DESENHO-FOLHA-E-DIA**, regem horizonte, fato novo, DIFF de impacto e guarda do gravado. A 09/2026 segue sob `GUARDA_COMPETENCIA`. A **L-117** exige corte literal caso se queira definir uma política nova para dar baixa a registros cuja sucessão permaneça sem prova. (app/docs/LEIS.md:138, :145, :155, :156; app/docs/PROMPTS.md:3630; app/ponto/services/fechamento.py:39)

_2496 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
