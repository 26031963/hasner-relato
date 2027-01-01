# CODEX-ESTADO

> Ultima resposta processada: **01/01/2027 13:21** · publicado em **01/01/2027 13:22** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 01/01 13:21 · sessao a38db2187a6e · PILULA-UMA-MEDIDA · construtor · origem=Code

RESUMO: achado | proximo: executar RED-CERTO, comparar consultas da BASE e validar no navegador | onde: app/colaboradores/tests/test_gaveta_da_ficha.py:89

A construção está entregue na cópia, dentro dos dois tetos e sem commit. A certificação fica com a sessão. [nao verificado]

### G-1 a G-11

| Item | Entrega |
|---|---|
| G-1 | Título Colaborador e classificação pelo endereço da ficha em `app/templates/core/_drawer_generico.html:15-21`. |
| G-2 | Moldura compartilhada com a ausência e rolagem da aba em `app/static/css/hasner-ponto.css:413-434`. Proteção para janela baixa em `:452-458`. |
| G-3 | Proteção contra resposta atrasada estendida à ficha, inclusive na troca para GPS, em `app/templates/core/_drawer_generico.html:16` e `app/static/js/geo-colab-map.js:35`. |
| G-4 | Caminho de foco compartilhado, com uma linha dedicada à devolução do foco em `app/templates/core/_drawer_generico.html:108`. |
| G-5 | Quatro ações no alto, com ícones, letra 12 e Reativar condicional em `app/templates/colaboradores/partials/painel_colaborador.html:10-30`. |
| G-6 | Quadro branco com os sete campos na ordem solicitada em `app/templates/colaboradores/partials/painel_colaborador.html:73-166`. |
| G-7 | Cores preservadas em `app/static/css/hasner-ponto.css:443-450`, `:556` e `:558`. |
| G-8 | Quatro símbolos substituídos pelos ícones da casa em `app/templates/colaboradores/partials/painel_colaborador.html:120`, `:132`, `:142` e `:152`. |
| G-9 | Regra compartilhada de quebra do nome comprido em `app/static/css/hasner-ponto.css:423-426`. |
| G-10 | Rolagem da tabela em `app/templates/colaboradores/lista.html:10-12`, reservando espaço para a paginação. |
| G-11 | Prova nova com 60 colaboradores, duas cascas, duas alturas, quatro portas, mouse e teclado em `app/colaboradores/tests/test_gaveta_da_ficha.py:89-124`. |

As expressões e condições Django da ficha foram comparadas antes e depois. O conjunto de expressões é idêntico. O cabeçalho comum, `rotulo_escala`, o bloco O que fazer e o conteúdo das três outras abas foram preservados. `app/templates/colaboradores/partials/painel_colaborador.html:8`, `:47`, `:97`, `:172-218`.

### Teto

| Arquivo | Linhas que entram |
|---|---:|
| `app/static/css/hasner-ponto.css` | 34 |
| `app/static/js/geo-colab-map.js` | 1 |
| `app/templates/colaboradores/lista.html` | 3 |
| `app/templates/colaboradores/partials/painel_colaborador.html` | 73 |
| `app/templates/core/_drawer_generico.html` | 11 |
| **Produto bruto** | **122** |
| Linhas exclusivamente movidas | −12 |
| **Produto líquido** | **110/110** |
| Teste novo | 124 | [nao verificado]
| Testes existentes | 6 | [nao verificado]
| **Teste total** | **130/130** | [nao verificado]

As 12 linhas movidas são do `painel_colaborador.html`, nas seguintes posições BASE → cópia.

- 153–154 → 13–14: Perfil e fechamento.
- 161–162 → 17–18: Editar e fechamento.
- 176–177 → 21–22: Vincular e fechamento.
- 163 → 23: condição de Reativar.
- 165–166 → 25–26: confirmação e CSRF.
- 168–169 → 28–29: fechamento do formulário e da condição.
- 178 → 30: fechamento do quadro de ações.

A identidade dessas 12 linhas foi conferida por comparação textual. A maior linha nova tem 239 colunas.

### Leitores existentes

Foram alteradas exclusivamente as seis expectativas autorizadas.

- `app/colaboradores/tests/test_lista_no_modelo.py:26`.
- `app/ponto/tests/test_smoke_gaveta_ausencia.py:118-119`.
- `app/core/tests/test_smoke_drawer_resposta_atrasada.py:167`.
- `app/folha/tests/test_smoke_gestao_folha.py:481` e `:888`.

Os leitores de título em `app/core/tests/test_smoke_painel_campo.py:67-109` e `app/core/tests/test_smoke_supervisao_campo.py:831-834`, `:1032-1047` tratam das gavetas de histórico, dia a dia e supervisor. Nenhum deles exige mudança de expectativa da ficha.

Um detalhe da BASE é que Postos ainda usa `overflow-y:auto`. Colaboradores recebeu também a reserva de espaço para o paginador, que é irmão da tabela. `app/templates/colaboradores/postos.html:14`, `app/templates/colaboradores/lista.html:10-12`.

### Doze defeitos para plantar

Todas as cobranças abaixo pertencem a `GavetaDaFichaTest.test_gaveta_nas_portas_e_cascas`, em `app/colaboradores/tests/test_gaveta_da_ficha.py:89`.

| Nº | Trecho literal e troca | Cobrança que deve cair |
|---:|---|---|
| 1 | `^\/colaboradores\/\d+\/painel\/` → `\/painel\/`, em `_drawer_generico.html:15` | Molde de Posto ou Vincular, teste `:74`. | [nao verificado]
| 2 | `ficha ? 'Colaborador' : titulo \|\| 'Detalhe'` → `titulo \|\| 'Detalhe'`, em `_drawer_generico.html:21` | Título, teste `:34`. | [nao verificado]
| 3 | `:is([data-aus-painel],[data-colab-painel])` → `[data-aus-painel]` nas regras de moldura em `hasner-ponto.css:413-419` | Moldura, teste `:34-36`. | [nao verificado]
| 4 | Retirar `ficha \|\|` de `_drawer_generico.html:16` | Resposta atrasada sobre GPS, teste `:73`. | [nao verificado]
| 5 | Retirar `[data-colab-painel]` do seletor de fechamento em `_drawer_generico.html:108` | Foco devolvido, teste `:68`. | [nao verificado]
| 6 | Mover o bloco `<div class="colab-acoes">` de `painel_colaborador.html:10-30` para dentro de `#aba-dados` | Posição e ações fixas, teste `:53-58`. | [nao verificado]
| 7 | `font-size: var(--hx-fs-sm)` → `font-size: 11px`, em `hasner-ponto.css:436` | Medida dos botões, teste `:51`. | [nao verificado]
| 8 | `display: grid` → `display: block`, na regra `.colab-linha` em `hasner-ponto.css:439` | Quadro de dados, teste `:40`. | [nao verificado]
| 9 | `background: #fce7f3; color: #9d174d` → `background: #fef9c3; color: #854d0e`, em `hasner-ponto.css:443` | Cor revisar, teste `:43`. | [nao verificado]
| 10 | `<use href="#icon-warning"/>` → `<use href="#icon-check"/>`, em `painel_colaborador.html:120` | Ícone da senha, teste `:44`. | [nao verificado]
| 11 | Retirar o seletor exclusivo da ficha em `hasner-ponto.css:423` | Nome inteiro, teste `:37`. | [nao verificado]
| 12 | `.col-table-wrap{flex:1;overflow:hidden;display:flex;flex-direction:column;}` → `.col-table-wrap{flex:1;overflow-y:auto;}`, em `lista.html:10` | Rolagem única, teste `:65`. | [nao verificado]

### Provas pendentes

A sintaxe Python dos cinco arquivos de teste e o `git diff --check` foram conferidos. O RED foi escrito antes das alterações de produto. [nao verificado]

- RED executado, mutantes plantados e suíte verde: [nao verificado]. [nao verificado]
- Navegador, geometria nas duas alturas e comportamento móvel: [nao verificado].
- Igualdade da quantidade de consultas com a BASE: [nao verificado]. A prova registra as seis contagens para comparação pela sessão em `app/colaboradores/tests/test_gaveta_da_ficha.py:105-108`.
- Fotografias e leitura final Opus com APROVA-DIFF: [nao verificado].

A sessão recebe o diff para executar as provas e certificar o resultado.

## 01/01 13:20 · sessao 669489d13b61 · AEJ-GERADOR · verificador · origem=Code

RESUMO: bloqueia 4 | fila 11 | proximo: volta ao construtor | onde: app/ponto/views.py:273

**Bloqueios**

- **B1 — Toque que some.** O portão de plataforma pode devolver 403 ao colaborador autenticado no navegador antes de chegar ao livro. A proteção CSRF também precede a visão. Senha provisória e cadastro inicial são as exceções autorizadas pelo aval. `app/core/middleware.py:268`, `app/config/settings/base.py:54`, `app/ponto/views.py:264`.
- **B2 — Toque que vira duas linhas.** Confirmar o mesmo pedido em duas abas, sucessivamente, produz uma linha extra. A primeira confirmação consome a pendência. A segunda encontra a sessão sem pendência e grava novamente. O teste existente cobre confirmação solta, mas não duas confirmações do mesmo pedido. `app/ponto/views.py:273`, `app/ponto/services/triagem_batida.py:515`, `app/ponto/tests/test_livro_da_marcacao.py:171`.
- **B3 — Linha que apaga.** O gatilho protege UPDATE e DELETE, inclusive SQL direto, mas não cobre TRUNCATE. A permissão efetiva do usuário do banco em produção está [nao verificado]. `app/ponto/migrations/0084_livro_da_marcacao.py:38`.
- **B4 — Batida que pode mudar.** O INSERT aguarda a chave única antes de o sistema colher `agora`. Uma espera que atravesse o limite de 48 horas do aparelho muda a hora efetiva da batida. O código demonstra esse caminho. A reprodução concorrente permanece [nao verificado]. `app/ponto/livro_marcacao.py:36`, `app/api/views_core.py:506`, `app/api/views.py:528`, `app/api/hora_do_aparelho.py:141`.

**Conferências favoráveis**

- Férias, desligado, situação inválida, repetido e oposto colado estão cobertos pela prova executada nas duas APIs. `app/ponto/tests/test_livro_da_marcacao.py:86`, `x_5_placar.txt:1`.
- ISO, epoch e instantes equivalentes em fusos distintos usam a mesma chave de hora interpretada. Duas chegadas sem hora permanecem distintas. A restrição é do banco, inclusive entre processos. O teste concorrente específico está [nao verificado]. `app/api/hora_do_aparelho.py:98`, `app/ponto/migrations/0084_livro_da_marcacao.py:22`.
- UPDATE e DELETE pelo ORM e SQL direto foram reprovados pelo banco na pista. `bulk_update` também passa pelo gatilho de UPDATE. `app/ponto/tests/test_livro_da_marcacao.py:222`, `app/ponto/migrations/0084_livro_da_marcacao.py:38`.
- INSERT quebrado nas três portas, dentro de transação externa de teste, preservou a batida e registrou o erro. O teto de três consultas passou. `app/ponto/tests/test_livro_da_marcacao.py:198`, `app/ponto/tests/test_livro_da_marcacao.py:235`.
- Placar fornecido tem 696 testes nas cinco rodadas de cura, com um pulado. Os 23 defeitos plantados foram apanhados. `x_5_placar.txt:1`, `x_5_placar.txt:6`. [nao verificado]

**Fila**

- **F1 — Portas antigas e offline.** A fila PWA envia cada marcação à API com a hora original. O endereço antigo devolve 410 sem escrever no livro. Uso residual dessa porta e limites de ritmo externos [nao verificado]. `app/static/pwa.js:150`, `app/ponto/views.py:438`.
- **F2 — Dois toques que viram um.** Relógio repetido, precisão limitada ou horas ilegíveis com os mesmos 64 caracteres podem reunir dois toques distintos. É uma limitação da chave aprovada em L-2. `app/ponto/livro_marcacao.py:33`, `app/ponto/models.py:130`.
- **F3 — Corpo do pedido.** JSON malfeito preservou 400 e 403 na prova. A igualdade integral da resposta para corpo cortado, JSON não dicionário, arquivo multipart, foto e limite de tamanho está [nao verificado]. `app/ponto/livro_marcacao.py:40`, `app/ponto/tests/test_livro_da_marcacao.py:157`.
- **F4 — Transação externa.** Se a transação externa voltar atrás, o toque também volta. O atomic interno isola a falha do INSERT, mas não garante persistência independente. Caminho efetivo em produção e teste com tabela ausente [nao verificado]. `app/ponto/livro_marcacao.py:36`.
- **F5 — Exclusões e restauração.** Os IDs inteiros evitam cascata ao apagar empresa ou pessoa. A reversão da migration remove a tabela, conforme previsto. Rotina real de mesclagem e restauração com o livro existente [nao verificado]. `app/ponto/models.py:121`, `app/ponto/migrations/0084_livro_da_marcacao.py:7`, `bin/sombra.sh:348`.
- **F6 — Contagens.** Um toque pode explicar várias batidas pela janela temporal, escondendo uma falta real. Confirmação após 14 horas pode gerar falta aparente. Os motivos de cadastro refletem a situação de hoje. `app/ponto/livro_marcacao.py:62`, `app/ponto/livro_marcacao.py:79`.
- **F7 — Custo.** Consultas em conjunto, sem laço por pessoa. O índice do livro começa pela pessoa, enquanto o recorte diário usa chegada. Tempo com 30 mil batidas e percentil de 20 ms [nao verificado]. `app/ponto/livro_marcacao.py:73`, `app/ponto/models.py:138`.
- **F8 — Dado pessoal.** O modelo guarda IDs internos e canal. O texto cru da hora pode conter dado arbitrário, e o registro de falha imprime a exceção integral. Ausência de dado pessoal nesses conteúdos em produção [nao verificado]. `app/ponto/livro_marcacao.py:26`, `app/core/observ.py:73`. O carimbo novo contém agregados. `app/ponto/livro_marcacao.py:89`.
- **F9 — Subida e volta.** Migration antes do HUP permite coexistência das versões, porém os processos antigos ainda deixam toques sem registro durante a transição. Reverter somente o código preservaria a tabela. Ensaio de subida e volta [nao verificado]. `bin/deploy.sh:295`, `bin/deploy.sh:338`, `app/ponto/migrations/0084_livro_da_marcacao.py:7`.
- **F10 — Teto e proibidos.** Reconstrução pela peça anexada dá 187 linhas de produto e 320 de teste. Dentro dos limites. O numstat contra o pai está [nao verificado], pois a cópia não possui metadados Git. O diff fornecido não toca motor, folha, competência, assinatura ou `bin/`. Há um teste vizinho adicional de classificação. `x_1_peca.patch:1`, `app/core/tests/test_medida_turno_do_par.py:421`.
- **F11 — Carimbo e acompanhamento.** O começo é a primeira meia-noite local após a migration. O ESTADO mostra `batida_sem_toque` quando diverge de zero, e a segunda conta fica informativa. Primeiro dia inteiro em produção, aviso após sete dias e vermelhos executados na BASE estão [nao verificado]. `app/ponto/livro_marcacao.py:58`, `app/chamados/management/commands/vigiar_fio_morto.py:300`, `bin/fio_estado.py:125`.

## 01/01 13:19 · sessao 2a8276132323 · PIRAMIDE-DOS-JUIZES · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED-CERTO e mutantes | onde: app/holerite/views.py:1229

**Cura entregue na cópia, sem commit.** [nao verificado]

- **C-1.** A view consulta `entrega_comprovada` para cada holerite já carregado. `app/holerite/views.py:1229-1230`
- **C-2.** O botão recebe `disabled` e a dica somente quando o juiz retorna falso. `liberarCiencia` preservado. `app/templates/holerite/meus.html:30-50`
- **C-3.** Dois comentários corrigidos. `app/templates/holerite/meus.html:27,47`
- **C-4.** Textos, estilos, rotas, ordem e guardas preservados. `app/templates/holerite/meus.html:8-50`, `app/holerite/views.py:1533`, `app/api/views.py:1314`

**Teto**

| Categoria | Utilizado | Limite |
|---|---:|---:|
| Produto | 6 | 6 |
| Teste | 16 | 16 | [nao verificado]

Contagem conferida pelo `git diff --numstat HEAD`. Sintaxe Python e `git diff --check` aprovados.

**RED-CERTO**

Ampliei `test_POST_de_ciencia_cria_UMA_com_ip`, preservando suas verificações originais. A prova cobre os três holerites misturados, a igualdade de consultas, o POST do caso de origem e a ausência do botão após assinatura. `app/holerite/tests/test_selo_hb_ciencia_e_ato.py:73-96`

RED esperado na base: o botão de outubro contém `disabled` e `title`, contrariando o HTML esperado na linha 87. Execução do RED, suíte e mutantes [nao verificado]. [nao verificado]

**Cinco defeitos para plantar**

| Trecho literal | Troca | Asserção que deve cair |
|---|---|---|
| `h.entrega_comprovada = entrega_comprovada(request, h)` | `pass` | Visto ontem, teste:87 | [nao verificado]
| Mesmo trecho | `h.entrega_comprovada = h.visto_em is not None` | Entrega pela sessão, teste:87 | [nao verificado]
| Mesmo trecho | `h.entrega_comprovada = True` | Nunca aberto, teste:87 | [nao verificado]
| `.prefetch_related('assinatura')` | Remover | Igualdade de consultas, teste:84 | [nao verificado]
| `{% if not h.assinatura %}` | `{% if h %}` | Confirmado sem botão, teste:90 | [nao verificado]

Referências dos mutantes: `app/holerite/views.py:1228-1230`, `app/templates/holerite/meus.html:26`, `app/holerite/tests/test_selo_hb_ciencia_e_ato.py:84-90`.

LEI-AKITA: origem=app/holerite/views.py, testemunha=entrega_comprovada, RED=app/holerite/tests/test_selo_hb_ciencia_e_ato.py, quem-mais-le=confirmar_ciencia e api_holerite_ciencia, juizes novos=0, padrao=juiz unico.

PERGUNTAS DE LEI: 0

## 01/01 13:15 · sessao 27b894e37c00 · O280 · construtor · origem=Code

RESUMO: achado | proximo: Code rodar RED, suíte e quatro mutantes | onde: app/ponto/calculador/ajustes_semanais.py:15

**Cura entregue na cópia**, nos três arquivos autorizados. A certificação da suíte permanece [nao verificado]. [nao verificado]

### V-1 e V-2

- **V-1:** corte único de `1e-9` minuto, com comentário sobre a menor diferença real. Os dois consumidores continuam usando a mesma constante. `app/ponto/calculador/ajustes_semanais.py:14,89,95`
- **V-2:** encerramento exige que todas as marcas dos blocos sejam anteriores ou iguais a `agora`. `app/ponto/calculador/dia_e_pares.py:115–117`

### Teto conferido

`git diff --numstat HEAD` — produto:

```text
2  1  app/ponto/calculador/ajustes_semanais.py
2  1  app/ponto/calculador/dia_e_pares.py
```

`git diff --numstat HEAD~1 -- app/ponto/tests/test_v3_ajustes_semanais.py`:

```text
142  0  app/ponto/tests/test_v3_ajustes_semanais.py
```

**Produto 4/4. Teste 142/142.** Sintaxe conferida. A maior função de teste tem 25 linhas (`app/ponto/tests/test_v3_ajustes_semanais.py:80–104`).

### RED esperado na BASE

| Caso | Resposta de papel e motivo do vermelho |
|---|---|
| Microssegundo real | Excedente e trecho autorizado de um microssegundo. O corte antigo elimina ambos. `app/ponto/tests/test_v3_ajustes_semanais.py:45–48` |
| Resto de conta | Zero para a poeira e um segundo para a diferença real. Verificação anterior preservada. `app/ponto/tests/test_v3_ajustes_semanais.py:39–44` |
| Noturno reduzido | Sete dias de 420 minutos físicos, 390 noturnos por dia. Total legal de 3.330 minutos e excedente zero. `app/ponto/tests/test_v3_ajustes_semanais.py:49–50` |
| Domingo | Às 05:30, semana indeterminada com a causa do domingo. A BASE aceita o encerramento prematuro. Às 06:00, 540 minutos legais e excedente zero. `app/ponto/tests/test_v3_ajustes_semanais.py:124–142` |

Execução dos REDs [nao verificado], conforme determinação de deixar a suíte para o Code. [nao verificado]

### Conferências preservadas nas linhas reunidas

| Teste | Conferências preservadas | [nao verificado]
|---|---|
| B01–B05 | Limite, trabalho, pagamento diário, bruto, autorização e pendência. `app/ponto/tests/test_v3_ajustes_semanais.py:51–57` |
| B06–B08 | Pagamento anterior, classe, quantidade e localização dos trechos. `app/ponto/tests/test_v3_ajustes_semanais.py:58–68` |
| B09–B12 | Competência, corte, média semanal, troca e ausência de vínculo. `app/ponto/tests/test_v3_ajustes_semanais.py:69–79` |
| B15–B18 | Indenização, dúvida, PR000573, SDF, noturno, cotas e ciclos. `app/ponto/tests/test_v3_ajustes_semanais.py:80–104` |
| Decisão e pureza | Autorização, pendência, causa, 30 apurações, ordem, consultas e classe. `app/ponto/tests/test_v3_ajustes_semanais.py:105–116` |

### Quatro defeitos para plantar

| Defeito | Trecho literal → troca | Teste que deve cair | [nao verificado]
|---|---|---|
| 1 | `CORTE_MINUTOS = 1e-9` → `CORTE_MINUTOS = 1e-7` (`app/ponto/calculador/ajustes_semanais.py:15`) | Microssegundo real, linha 48 |
| 2 | `CORTE_MINUTOS = 1e-9` → `CORTE_MINUTOS = 0` (mesmo arquivo e linha) | Zero noturno, linha 50 |
| 3 | Remover `and all(b.timestamp <= agora for t in por_dia[d] for b in t.batidas)` (`app/ponto/calculador/dia_e_pares.py:115`) | Domingo às 05:30, linha 141 |
| 4 | `b.timestamp <= agora` → `b.timestamp < agora` (mesmo arquivo e linha) | Domingo às 06:00, linha 141 |

Mortes dos mutantes [nao verificado].

**PERGUNTAS DE LEI: 0**

## 01/01 13:08 · sessao c58950a08b26 · PIRAMIDE-DOS-JUIZES · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 5 | proximo: abrir o construtor da peça A | onde: app/holerite/views.py:1219

### a) Conferência do aval

- **(1) Verde.** A tela passa a ler o juiz existente, conforme a LEI-AKITA 2. `CLAUDE.md:14`, `app/holerite/views.py:1491`.
- **(2) Verde.** A retirada do comando atende à L-111. O corte autoriza expressamente sua exclusão. `app/docs/LEIS.md:139`, `app/config/crons.py:1483`.
- **(3) Verde.** A retirada do CSV atende à mesma lei. A guarda conserva a detecção do predicado defeituoso. `app/core/management/commands/gerar_diagrama.py:1150`.
- **(4) Verde.** Registrar a fatia na obra dona atende à ENTRADA-DE-OBRA (4). `CLAUDE.md:274`, `app/docs/BACKLOG.md:3137`.
- **(5) Verde.** Os demais 29 lugares permanecem registrados. A P4 continua fechada nos termos do corte. `app/docs/CORTES.md:1199,4702`.

### b) Rito

- Correto. A primeiro, B depois, em cópias próprias. Ambas seguem mão única por tocar holerite. `CLAUDE.md:162-164`, `.claude/skills/raias-e-pouso/SKILL.md:36`.
- A entrada de `crons.py` cabe ao opus, na mesma cópia. `CLAUDE.md:330-331`.
- RED, defeitos plantados, verificador, inteira, opus final, selos e deploy. `CLAUDE.md:175-178`, `.claude/skills/cura-e-selos/SKILL.md:38-57`.
- **O1.** Incluir a volta intermediária antes do verificador, as lápides da L-111 e o selo LEI-AKITA, com `padrao=juiz unico`. `CLAUDE.md:63-68,150-154`, `app/docs/GLOSSARIO.md:12`, `app/docs/LEIS.md:139`.
- **O2.** Os anexos foram fornecidos no texto. Os cortes CINCO-LUGARES, LIVRO-DA-MARCACAO e DUAS-RESPOSTAS ainda não aparecem no CORTES da cópia. A vez efetiva dos construtores está [nao verificado]. O rito descrito é compatível com o aval fornecido.

### c) Dossiê dos construtores

**Peça A — Meus holerites**

- `entrega_comprovada` lê o PK na sessão e, alternativamente, `visto_em`. Ambos bastam para verdadeiro. `app/holerite/views.py:1506-1508`.
- Hoje são duas consultas para a lista com holerites, uma dos documentos e outra das assinaturas. A resolução do colaborador pode acrescentar uma. Total HTTP [nao verificado]. `app/holerite/views.py:1221-1228`.
- `visto_em` já vem carregado. A assinatura já tem `prefetch_related`. Basta percorrer o queryset avaliado e atribuir a cada objeto o resultado de `entrega_comprovada(request, h)`. Zero consulta adicional por linha. `app/holerite/views.py:1226-1228,1506-1508`.
- O template usa esse resultado para `disabled` e `title`. Corrigir os dois comentários e preservar `liberarCiencia`. `app/templates/holerite/meus.html:27-35,49-55`.
- Caso de origem dá verdadeiro quando o aplicativo gravou `visto_em`, mesmo em outra sessão. `app/api/views.py:1273`, `app/holerite/views.py:1508`. Os 334 vêm do mapa fornecido. O cadastro individual está [nao verificado].
- RED pela página real, cobrindo visto anterior, sessão com entrega e ausência de ambas as provas. Aproveitar a fixture de `app/holerite/tests/test_selo_hb_ciencia_e_ato.py:34-56`. Conferir as duas cascas conforme `.claude/skills/front-ui/SKILL.md:16`.
- **O3.** A API grava o visto antes de abrir o arquivo. Eventual falha de entrega física está [nao verificado]. O critério literal do aval continua sendo a resposta do juiz. `app/api/views.py:1273-1278`.

**Peça B — Comando**

- Apagar `app/chamados/management/commands/validar_classe_a.py` inteiro. O comando usa o classificador geral na linha 41. O juiz do lote classifica a confirmação sem marco como C. `app/chamados/services/validacao.py:1516-1520`.
- Apagar `app/chamados/tests/test_validar_classe_a.py` inteiro, cinco testes nas linhas 75-105.
- Retirar a classe `V7ClasseAReleSobATravaTest`, incluindo três testes e seu decorador. `app/chamados/tests/test_f5_v7_guarda_sob_trava.py:346-410`.
- Retirar somente o último teste, a referência documental ao comando e os imports `StringIO` e `call_command`. `app/chamados/tests/test_validacao_respeita_tranca.py:16-18,21,25,112-127`.
- Retirar os dois testes M7 e a exceção AST exclusiva do comando. `app/chamados/tests/test_e4c_f9_comandos_leem_o_ato.py:179-215,262-265`.
- No mesmo selo, `PERMITIDAS` passa de três para duas entradas e a varredura de três para dois comandos. `app/chamados/tests/test_e4c_f9_comandos_leem_o_ato.py:273-282`.
- Remover somente `test_validar_classe_a.py` da lista sem relógio, 425 → 424 entradas. `app/core/tests/testes_sem_relogio.txt:188`. O teste misto ainda lê o relógio nas linhas 51 e 72.
- Opus retira a entrada completa de `FORA_DE_PIPELINE`. `app/config/crons.py:1483-1487`. O selo acusa entrada órfã em `app/chamados/tests/test_contract_crons.py:248-254`.
- A tela chama o serviço correto em `app/chamados/views_cobrar.py:358-372`. A ação homônima do copiloto permanece em `app/core/views_ia.py:140-162,188-200`, `mensageria/nucleo/views.py:156` e `bin/gerar_haiku_dentes.py:203`.
- **O4.** Registrar na fila a prova da recusa de dois textos não vazios divergentes, inclusive sob trava. Os testes diretos encontrados saem. Existe prova de projeção vazia e de reabertura, mas são casos diferentes. `app/chamados/tests/test_e4c_f5_voltaB_sitios.py:99-115`, `app/chamados/tests/test_f5_v7_guarda_sob_trava.py:385-394`.

**Peça B — CSV**

- Apagar função, decorador e imports locais `csv` e `HttpResponse`. `app/holerite/views.py:1070-1100`. O import global de `HttpResponse` segue usado pelo PDF na linha 1049.
- Apagar rota em `app/holerite/urls.py:26-27` e somente o teste `test_exportar_traz_as_datas_e_o_ip_da_ciencia` em `app/holerite/tests/test_selo_barra_drawer.py:254-266`.
- Manter esse arquivo na lista sem relógio, pois ainda lê a data nas linhas 510 e 613. `app/core/tests/testes_sem_relogio.txt:286`.
- Retirar a entrada HL31 de `PASSIVO_RECALCULO_PIRAMIDE`, duas → uma. `app/core/juizes.py:2131-2133`.
- O primeiro teste usa fonte sintética contendo o predicado `chip in ('todos', x['estado'])` e confere o nome da função sintética. `app/core/tests/test_piramide_dos_juizes.py:424-447`.
- O segundo usa uma função sintética inicial e acrescenta o `def segundo(chip, linhas)` já escrito no próprio teste. Conserva as provas de duplicação e exceção morta. `app/core/tests/test_piramide_dos_juizes.py:449-463`.
- **O5.** A busca na cópia encontrou apenas a rota, os testes e a declaração da guarda para o CSV. Para o comando, encontrou testes, cadastro fora do pipeline e a ação homônima. Chamadas manuais, externas e agenda instalada em produção [nao verificado]. `app/config/crons.py:1483`, `app/holerite/urls.py:26`.

### d) Teto

**Cabe por estimativa estática.** A precisa de aproximadamente seis linhas novas de produto. B acrescenta apenas as lápides e ajusta os testes. Estimativa conjunta de 20–28 linhas novas de teste. `app/holerite/views.py:1226`, `app/templates/holerite/meus.html:27-55`, `app/core/tests/test_piramide_dos_juizes.py:424-463`. Contagem do diff efetivo e suite verde [nao verificado].

Os tetos são compartilhados pelas duas peças, inclusive as duas voltas, conforme o aval fornecido. Nenhum arquivo foi alterado.

## 01/01 13:08 · sessao 4e9522043b5c · ESMERIL-DA-FABRICA · construtor · origem=Code

RESUMO: verde | proximo: Code plantar os mutantes e opus verificar | onde: bin/prova.sh:9

**Entrega:** diff na cópia, sem commit. [nao verificado]

- N-1 cumprida em `bin/prova.sh:10`. Trava exclusiva da pasta pelo descritor 9, antes do recibo e dos traps.
- N-2 cumprida em `bin/prova.sh:7-9`. Validação do caminho recebido e do caminho físico.

**REDs na BASE**

- Concorrência: a segunda chamada saiu com rc 0 e fez cinco chamadas à pista. `bin/tests/test_prova.sh:85-88`.
- Pasta com espaço: falhou com `pasta com espaco ou sinal no nome aceitou`. `bin/tests/test_prova.sh:89`.

**Teste após a cura:** 18/18 casos passaram, incluindo TERM, em **1,38 s**, rc 0. `bin/tests/test_prova.sh:90`.

**Teto**, medido por `git diff --numstat HEAD`:

| Arquivo | Entraram | Teto |
|---|---:|---:|
| `bin/prova.sh` | 4 | 4 |
| `bin/tests/test_prova.sh` | 6 | 6 |

**Três defeitos para plantar** (execução [nao verificado])

| Local | Trecho literal | Troca | Caso que cai |
|---|---|---|---|
| `bin/prova.sh:10` | `&& flock -n 9` | remover | concorrente |
| `bin/prova.sh:10` | `flock -n 9` | `flock 9` | concorrente |
| `bin/prova.sh:9` | linha inteira da validação | `:` | caminho |

LEI-AKITA: origem=bin/prova.sh:9, testemunha=a pasta da prova, RED=bin/tests/test_prova.sh:85, quem-mais-le=bin/rc_sem_colher.py:383 e bin/acorda.py:99, juizes novos=0, padrao=n/a (instrumento).

PERGUNTAS DE LEI: 0

## 01/01 13:06 · sessao a64bb27eabce · O280 · leitura · origem=Code

TRIAGEM: bloqueia 2 | onde: app/ponto/calculador/ajustes_semanais.py:88

**1. Os fatos**

- **(a) Confirmado.** Semana de 04 a 10/01/2027, quatro dias de 498 minutos e um de 528. Acrescente 1 microssegundo à saída de segunda. Excedente verdadeiro = 0,[cpf] minuto. O corte de 0,0000001 minuto devolve zero. `app/ponto/calculador/ajustes_semanais.py:79–95`
- Com previsto diário de 528, as quatro saídas antecipadas não geram extra diária nem ponta positiva tolerada. Se sexta estiver sem decisão, desaparecem também a pendência e sua causa. `app/ponto/calculador/he_diaria.py:125–152`, `app/ponto/calculador/noturno.py:106–116`, `app/ponto/calculador/ajustes_semanais.py:99–104`
- **(b) Confirmado.** Domingo 10/01, entrada às 21h, pausa de 00h a 01h, saída registrada segunda às 06h. Às 05h30, o dia é anterior a hoje, o par está fechado e o previsto das 05h passou. São 480 minutos físicos contabilizados, incluindo 30 ainda futuros. `app/ponto/calculador/dia_e_pares.py:79–80,109–116`, `app/ponto/turnos.py:328–331,2208–2225`

**2. Os produtores**

| Porta | Fração de segundo e futuro |
|---|---|
| Aplicativo/PWA | Aceita ISO com fração. Hora futura do aparelho é substituída pela do servidor. `app/api/hora_do_aparelho.py:85–153`, `app/api/views.py:522–534,678–690` |
| Navegador | Grava `timezone.now()` com sua precisão original. `app/ponto/services/triagem_batida.py:645–646,719–733` |
| Batida manual do DP | Recebe ISO, conserva microssegundos e permite saída posterior ao relógio. A guarda exige saída posterior à entrada. `app/ponto/views.py:3382–3414`, `app/ponto/services/justificativa.py:737–773` |
| Justificativa e ajuste | Justificativa comum aceita ISO. Regularização externa também permite data futura. A regularização de retorno tem guarda contra futuro. `app/ponto/views.py:1643–1668`, `app/chamados/services/regularizacao_ext.py:61–72,147–162`, `app/ponto/services/regularizacao.py:78–104` |
| Importação | AEJ desativada. Nexti escreve diretamente pelo banco, segundo o código. Suas validações [nao verificado]. `app/ponto/views.py:58–75` |
| Carga | Semeadura restrita a ensaio/sombra. Admin somente leitura. `app/ponto/registro_batida.py:479–502`, `app/ponto/admin.py:11–15` |

O escritor conserva o timestamp. O pareamento e a medida conservam sua precisão. `app/ponto/registro_batida.py:230–232`, `app/ponto/calculador/dia_e_pares.py:19–24,44–59`, `app/ponto/calculador/he_diaria.py:16–17`

O comando usa o relógio real na partida, fixa-o e consulta as batidas depois. Uma batida concorrente também pode ficar à frente desse instante. `app/ponto/management/commands/diff_calculador.py:76–92`

**3. Efeito**

- O leitor atual é o comando, que imprime inclusive a fração, os trechos e as causas. Em (a), o erro persiste em toda leitura com os mesmos dados. Em (b), a antecipação deixa de existir quando o relógio alcança a saída registrada. `app/ponto/management/commands/diff_calculador.py:112–114`, `app/ponto/calculador/ajustes_semanais.py:87–108`, `app/ponto/calculador/dia_e_pares.py:115–116`
- Ocorrências reais e impacto na folha paga [nao verificado].

**4. Origem e classe**

- **(a)** Mesma classe da poeira numérica de x_2, agora eliminando valor verdadeiro. A volta estendeu o corte ao excedente publicado, segundo o anexo x_2. Viola S-4/S-6. `app/ponto/calculador/ajustes_semanais.py:87–95`, `x_4_contrato.md:39–41` (anexo).
- **(b)** Mesma classe temporal do quarto bloqueio de x_2. A antecipação do encerramento é nova na fatia 9a. A autoridade anterior alimentava seu juiz com `ate=agora`. Viola S-11. `app/ponto/turnos.py:2195–2225,3301–3305`.
- S-9 tratava unidade indeterminada e S-12 tratava consultas. São causas distintas. `app/ponto/calculador/ajustes_semanais.py:60–62,84–86`, `app/ponto/management/commands/diff_calculador.py:86–110`.
- Comparação direta contra a BASE e o commit anterior [nao verificado]. [nao verificado]

**5. Menor correção e teto**

- **(a)** Uma linha reduzindo o corte para `1e-9` resolve os dois exemplos numéricos. Para fechar a precisão geral, representar internamente a medida em sétimos inteiros de microssegundo, considerando o fator 8/7. Estimativa de 15 linhas atingidas, contagem [nao verificado]. `app/ponto/calculador/ajustes_semanais.py:14–30,79–107`, `app/ponto/calculador/noturno.py:76–77`
- **(b)** Acrescentar uma linha à condição de encerramento exigindo `all(b.timestamp <= agora for t in por_dia[d] for b in t.batidas)`. Preserva o pareamento anterior. `app/ponto/calculador/dia_e_pares.py:115–116`
- Teto informado de 167/175 produto e 142/124 teste. Com AVISO, sobram 34 linhas de produto e nenhuma de teste. Reaproveitar os testes existentes, mantendo suas verificações. `x_5_aval.txt:20–22` (anexo, item 5), `app/ponto/tests/test_v3_ajustes_semanais.py:41–46,129–135`. Contagem independente [nao verificado].

**6. Decisão**

**Bloqueia os dois.** Os contraexemplos de 04/01 e 10/01 têm produtores identificados nas portas de produção. A reprodução executada e os dados reais estão [nao verificado]. O PRINCIPIO determina bloqueio também diante de dúvida. `CLAUDE.md:166–174`

## 01/01 13:05 · sessao 72042816e700 · - · - · origem=Ronald (tmux)

- Aplicativo e navegador gravam frações de segundo, inclusive microssegundos do relógio do servidor. A API também aceita ISO sem arredondar. `app/api/views.py:522–534,678–690`, `app/api/views_core.py:501–513,662–674`, `app/api/hora_do_aparelho.py:85–153`, `app/ponto/services/triagem_batida.py:645,719–733`.
- Aparelho adiantado tem a hora efetiva substituída pelo relógio do servidor. O comando captura esse relógio uma vez antes das consultas, podendo ler marcas posteriores ao instante capturado. `app/api/hora_do_aparelho.py:141–153`, `app/ponto/management/commands/diff_calculador.py:76–92`.
- O escritor conserva o timestamp recebido, assim como o pareamento e a medição. `app/ponto/registro_batida.py:230–232`, `app/ponto/calculador/dia_e_pares.py:19–24,44–59`, `app/ponto/calculador/he_diaria.py:16–17`.
- A guarda mínima de encerramento pode conferir todos os timestamps de `t.batidas`. A saída integra essa coleção. `app/ponto/turnos.py:319–331,1095–1099,1165–1187,1552–1553`.
- Reaproveitar os testes existentes de precisão e preservação de pares. `app/ponto/tests/test_v3_ajustes_semanais.py:41–46,129–135`. Execução e ocorrências reais [nao verificado].

## 01/01 13:05 · sessao da0500c4e590 · - · - · origem=Ronald (tmux)

- DP cria batida manual pela porta retroativa, com preservação de microssegundos e sem guarda de hora futura. `app/ponto/urls.py:45`, `app/ponto/views.py:3382–3414`, `app/ponto/services/justificativa.py:737–773`, `app/ponto/registro_batida.py:219–237`.
- O formulário permite hora futura. O teste existente confirma criação manual, aprovação da justificativa e fechamento do chamado. `app/templates/ponto/materializar_saida_retroativa.html:37–55`, `app/ponto/tests/test_materializar_saida_caracterizacao.py:142–162`.
- Regularização externa confirmada aceita data futura em HH:MM, cria ou corrige a marca. `app/chamados/views_regularizacao.py:87–134,196–221`, `app/chamados/services/regularizacao_ext.py:53–72,147–162,359–368`. É uma porta independente da justificativa para reproduzir (b).
- Justificativa comum recebe ISO e aprovação preserva data/hora. `app/ponto/views.py:1643–1668`, `app/ponto/services/justificativa.py:157–177,385–432`. A regularização de retorno, por sua vez, recusa saída futura. `app/ponto/services/regularizacao.py:78–104`.
- Django admin da Batida é somente leitura. `app/ponto/admin.py:11–15`, `app/core/admin.py:66–88`.
- Nenhuma ocorrência real confirmada nos anexos. [nao verificado]

## 01/01 13:05 · sessao ba62c3c51582 · PILULA-UMA-MEDIDA · construtor · origem=Code

RESUMO: achado | proximo: sessão executar RED, suíte e mutantes | onde: app/colaboradores/tests/test_postos_no_modelo.py:33

- **H-1** — Nome e marca empilhados abaixo de 769px, com marca compacta. `app/templates/colaboradores/postos.html:17-20`.
- **H-2** — Prova das sete colunas, nome inteiro no botão e marca amarela. `app/colaboradores/tests/test_postos_no_modelo.py:36-41`.
- **H-3** — Prova a 480×850 nas duas cascas e conferência da linha de 28px no computador. `app/colaboradores/tests/test_postos_no_modelo.py:33-50,92-93`.

**Teto conferido:** produto 4/6, teste 12/14. Nenhuma linha acima de 240 colunas. [nao verificado]

**Defeitos para plantar**

| Trecho literal e localização | Troca | Conferência que deve cair |
|---|---|---|
| `flex-direction:column` (`postos.html:18`) | `flex-direction:row` | Nome sem sobreposição (`test_postos_no_modelo.py:39`) |
| `font-size:9px` (`postos.html:19`) | `font-size:11px` | Rev compacto (`test_postos_no_modelo.py:38`) |
| `width < 769px` (`postos.html:17`) | `width < 2000px` | Linhas de 28 e letra 11 (`test_postos_no_modelo.py:47`) |

Sintaxe Python e JavaScript conferida. Diff entregue na cópia, sem commit. RED, suíte e mutantes **[nao verificado]**, conforme execução reservada à sessão. [nao verificado]

## 01/01 13:05 · sessao c792cc3f175e · - · - · origem=Ronald (tmux)

- Importação AEJ desativada, retorna HTTP 410. O código menciona sincronização Nexti diretamente pelo banco fora do sistema. Precisão, trava temporal e uso atual dessa integração [nao verificado]. `app/ponto/views.py:58–75`
- Regularização externa aceita data e HH:MM sem limite de futuro. Após confirmação do colaborador, combina os valores e grava a batida. É produtor possível do caso (b), com precisão de minuto. `app/chamados/views_regularizacao.py:87–105,124–134,192–221`; `app/chamados/services/regularizacao_ext.py:61–72,334–368`
- A correção de batida pela regularização também grava timestamp sem verificar futuro. `app/chamados/services/regularizacao_ext.py:147–165`; `app/ponto/registro_batida.py:365–387`
- Cargas sintéticas e comandos de medição exigem banco de ensaio. `app/ponto/registro_batida.py:479–502`; `app/ponto/management/commands/testar_pwa.py:39–41`; `app/ponto/management/commands/medir_p95_juiz_unico.py:23–32,89–99`
- Admin somente leitura. `app/ponto/admin.py:11–15,25–28`; `app/core/admin.py:66–88`
- O comando congela o relógio antes de carregar as marcas. Pode observar marca registrada durante a execução, posterior ao seu instante de referência. `app/ponto/management/commands/diff_calculador.py:76–92`; ocorrência real [nao verificado].

## 01/01 12:49 · sessao 4d7e620cde41 · AEJ-GERADOR · construtor · origem=Code

RESUMO: achado | proximo: Code conferir RED-CERTO, mutantes e suite | onde: app/ponto/tests/test_livro_da_marcacao.py:86

Diff entregue na cópia, sem commit, sobre a base `80952783f023e0858666f9cd961d56d12945d43a`.

### L-1 a L-11

| Lei | Implementação | Onde |
|---|---|---|
| L-1 | Modelo `ToqueMarcacao` com IDs escalares | `app/ponto/models.py:120` |
| L-2 | Duas restrições únicas parciais e índice | `app/ponto/models.py:130` |
| L-3 | Gatilho imutável com reversão | `app/ponto/migrations/0084_livro_da_marcacao.py:32` |
| L-4 | Escritor único, atomic próprio e `engolir` | `app/ponto/livro_marcacao.py:16` |
| L-5 | Captura anterior às recusas e preservação do erro de parsing | `app/api/views_core.py:399`, `app/api/views.py:421` |
| L-6 | Captura POST com tratamento da confirmação | `app/ponto/views.py:272` |
| L-7 | Contagens em conjunto, incluindo os seis motivos | `app/ponto/livro_marcacao.py:50` |
| L-8 | Primeira meia-noite após a migration | `app/ponto/livro_marcacao.py:44` |
| L-9 | Contadores e carimbo do vigia | `app/chamados/management/commands/vigiar_fio_morto.py:216` |
| L-10 | Registro da porta de escrita | `app/core/portas.py:115` |
| L-11 | Adequação dos três testes vizinhos | `app/chamados/tests/test_o261_vigia_fio.py:953`, `app/chamados/tests/test_e4a2_c5_memoria.py:136`, `app/core/tests/test_fio_mudo_placar.py:134` |

### Teto

| Categoria | Linhas acrescentadas | Limite |
|---|---:|---:|
| Produto, incluindo migration | 178 | 200 |
| Testes | 320 | 320 | [nao verificado]

Contagem por `git diff --numstat HEAD`, complementada pelos três arquivos novos. Os seis motivos foram preservados.

### RED-CERTO

Os 16 testes novos estão em `app/ponto/tests/test_livro_da_marcacao.py`. A ausência do livro na BASE produz a falha explícita da linha 49. Os motivos específicos a conferir são:

| Linha | Caso |
|---:|---|
| 86 | Férias, nas duas APIs, sem testemunha do toque |
| 100 | Desligado e situação inválida, sem testemunha |
| 111 | Repetição e oposto colado descartados |
| 127 | Ausência de deduplicação por instante, texto ilegível e tipo |
| 141 | Duas chegadas sem hora sem registro individual |
| 148 | Ausência do contrato de exclusão de tipo inválido |
| 157 | Ausência da prova de preservação do parsing |
| 171 | Navegador e confirmação solta sem registro |
| 182 | Ausência da prova da confirmação vinculada e saída |
| 198 | Ausência de isolamento da falha de INSERT |
| 222 | Ausência da proteção do banco contra UPDATE e DELETE |
| 236 | Ausência do escritor e da prova de custo |
| 253 | Ausência do contador de batidas sem toque |
| 265 | Ausência da associação por hora e confirmação tardia |
| 284 | Ausência da contagem por motivo |
| 297 | Ausência do corte temporal pela migration |

Vermelhos efetivamente executados e verdes após a cura **[nao verificado]**.

### Doze defeitos para plantar

Todos os testes indicados abaixo pertencem a `app/ponto/tests/test_livro_da_marcacao.py`.

| Nº | Arquivo e trecho literal | Mutação | Teste que deve cair | [nao verificado]
|---:|---|---|---|
| 1 | `app/api/views_core.py:399` — `erro_toque = toque_da_api(...)` | Mover após as recusas | Linha 86 |
| 2 | `app/api/views.py:421` — `erro_toque = toque_da_api(...)` | Mover após as recusas | Linha 86 |
| 3 | `app/api/views_core.py:399` — chamada antecipada | Executar somente após nascer a batida | Linha 111 |
| 4 | `app/ponto/migrations/0084_livro_da_marcacao.py:22` — `fields=['colaborador_id', 'tipo', 'hora_lida']` | Remover `tipo` das chaves | Linha 127 |
| 5 | `app/ponto/views.py:275` — `if not confirmou:` | Trocar por `if True:` | Linha 182 |
| 6 | `app/ponto/views.py:273` — `request.POST.get('tipo') == 'E' and` | Remover a condição de tipo | Linha 182 |
| 7 | `app/ponto/migrations/0084_livro_da_marcacao.py:38` — `BEFORE UPDATE OR DELETE` | Trocar por `BEFORE DELETE` | Linha 222 |
| 8 | `app/ponto/livro_marcacao.py:27` — `with transaction.atomic():` | Remover o bloco atomic | Linha 198 |
| 9 | `app/ponto/livro_marcacao.py:36` — `return exc` | Trocar por `return None` | Linha 157 |
| 10 | `app/ponto/livro_marcacao.py:54` — `then=Value(catorze)` | Trocar por `then=Value(cinco)` | Linha 265 |
| 11 | `app/ponto/livro_marcacao.py:50` — exclusões de canal | Remover ambas as exclusões | Linha 253 |
| 12 | `app/ponto/livro_marcacao.py:64` — `max(ini, comeco) if comeco else ini` | Trocar por `ini` | Linha 297 |

Mutantes complementares para as demais regras:

- Tornar incondicional a unicidade da hora crua → teste 141. [nao verificado]
- Remover o filtro de tipo → teste 148. [nao verificado]
- Suprimir toda confirmação preenchida → teste 171. [nao verificado]
- Acrescentar uma consulta antes do INSERT → teste 236. [nao verificado]
- Substituir os motivos por `sem_motivo` → teste 284. [nao verificado]

A execução dos mutantes permanece **[nao verificado]**.

### Consultas e exceções

- **3 consultas previstas por toque**, abertura da transação, INSERT e fechamento. Há teste do teto em `app/ponto/tests/test_livro_da_marcacao.py:236`. Medição real e latência **[nao verificado]**.
- **1 `except` novo**, o previsto por L-5, em `app/ponto/livro_marcacao.py:34`.
- **0 fallbacks novos**.
- Hora crua limitada a 64 caracteres, com interpretação feita sobre o valor integral. `app/ponto/livro_marcacao.py:24`.

### Entrega e pendências

Sintaxe dos 12 arquivos conferida por AST. `git diff --check` passou. Maior função de teste nova com 23 linhas. [nao verificado]

Suíte, banco, medição de desempenho, REDs executados e certificação pelo opus ficam pendentes para a sessão **[nao verificado]**. [nao verificado]

PERGUNTAS DE LEI: 0

## 01/01 12:48 · sessao f8d3b821d160 · HAIKU-OPERADOR-FAZ · verificador · origem=Code

RESUMO: bloqueia 6 | fila 8 | proximo: guardar com AVISO | onde: app/core/intake_operador.py:153

### 1. As cinco proteções

- **B1 — Parcial. “Nome só parecido pergunta.”** Uma palavra cortada de duas letras pode ser descartada. Uma palavra comum próxima ao nome pode provocar pergunta indevida. `app/core/intake_operador.py:128-166`
- **B2 — Parcial. “Outro nome do cadastro na frase pergunta quem é.”** A retirada indiscriminada dos nomes de meses permite manter a pessoa errada. `app/core/intake_operador.py:273-277`
- **B3 — Parcial. “A prévia abre com Continuando com NOME.”** Pode aparecer mesmo quando a frase escreve expressamente o nome. `app/core/intake_operador.py:247-255,309`
- **B4 — Parcial. “A prévia da troca mostra a entrada e a saída.”** O horário fixo de um turno de 24 horas pode desaparecer. `app/escala/models.py:485-490,699`
- **B5 — Parcial. “Dia N do mês que vem passa a ser lido.”** A interpretação correta pode ser perdida no turno seguinte. `app/core/intake_operador.py:244,289-303`

### 2. Nome parecido

- `joao silv`, `joa silva`: perguntam, inclusive quando o modelo copia somente a palavra inteira. `app/core/tests/test_ia_operador.py:282-283,326-332`
- `neide orn`: pergunta se o sobrenome começa por `orn`. O cadastro correspondente está [nao verificado]. `app/core/intake_operador.py:134,262`
- `jose do sao jose`: aceita o nome com o posto, como demonstra o teste. `app/core/tests/test_ia_operador.py:315-324`
- `maria silva do forum`: aceita se o nome bate e o complemento reconhecido pertence ao posto. `app/core/intake_operador.py:161-166`
- `ana 07h`: aceita a única ativa ou desempata pelo horário presente no trecho copiado. `app/core/intake_operador.py:119-120,260`
- Dois homônimos, um desligado: aceita o ativo e informa o outro visível. `app/core/tests/test_ia_operador.py:278-300`
- Nome de uma palavra inteira: aceita se único e ativo. Acentos são normalizados. `app/core/busca.py:59-65`, `app/core/intake_operador.py:262`
- Sobrenome de outra pessoa: pergunta, salvo se o interpretar como palavra do posto. `app/core/tests/test_ia_operador.py:287`, `app/core/intake_operador.py:161`
- **Contraexemplo B1:** `jo silva`, com o elenco do teste dos homônimos. `jo` desaparece por ter duas letras. `silva` basta para escolher a pessoa ativa. `app/core/intake_operador.py:131,158-166,262`
- **Regressão B1:** cadastro fictício com primeiro nome Ana e sobrenome Roca. Em `troca ana roca para 5x2 hoje`, a palavra `troca` tem semelhança de 8/9 com `roca`. Entra no nome e provoca pergunta que a BASE dispensava. `x_1_volta.patch` (anexo), `app/core/intake_operador.py:134,155-166`

### 3. Outro nome e as condições retiradas

- O primeiro nome de outra pessoa dispara pergunta genérica mesmo quando invisível, salvo as exceções de nome resolvido, data, posto, escala e palavras do nome anterior. `app/core/intake_operador.py:264-276`
- **Contraexemplo B2:** outra pessoa cadastrada com primeiro nome fictício Abril. Com ação em curso, `da abril amanha`, sem o modelo apontar pessoa, mantém a anterior. Abril é removido como mês independentemente do sentido. `app/core/intake_operador.py:273-277`, `app/core/intake.py:273-277`
- Posto e escala são retirados por correspondência textual. Horário por extenso depende dos números e trechos reconhecidos. Palavras comuns podem permanecer. `app/core/intake_operador.py:268-275`
- A pergunta genérica omite o nome encontrado, mas a mudança de comportamento permite inferir sua existência. `app/core/intake_operador.py:275-286`, `app/core/intake_conversa.py:37-44`
- **CPF:** a alegação de condição morta é falsa. CPF válido e visível, com `colaborador` incorreto devolvido pelo modelo, produz `certa=None`. Havendo outro primeiro nome na frase, a guarda agora apaga inclusive o candidato identificado pelo CPF. `app/core/intake_operador.py:135-140,262-276`
- **Pessoa em `faltas`:** condição redundante no fluxo normal. Se houver pessoa guardada e indisponível, há recusa. A falta `pessoa` só é acrescentada quando inexiste pessoa resolvida. `app/core/views_ia.py:505-525`
- **B6 — Visibilidade:** após pergunta com dois homônimos visíveis, retire a visibilidade de um. Se o operador falhar no turno seguinte, restaura a lista antiga de nomes, que pode reaparecer no lembrete da conversa. `app/core/intake_operador.py:357-360,405-410`, `app/core/views_ia.py:1004-1010,1029`, `app/core/intake_conversa.py:38-40,70-76`

### 4. Continuando com nome

- O prefixo é comum às prévias de férias, folga, falta, ausência e troca. `app/core/views_ia.py:527-542`
- **Contraexemplo B3:** repetir expressamente o nome da pessoa em curso, com o modelo devolvendo somente a data. `certa` fica vazia e o prefixo aparece. `app/core/intake_operador.py:247-255,273,309`

### 5. Entrada e saída

- Vêm do template relido pelo juiz. Horários variáveis por dia e intermitentes dispensam o acréscimo. `app/colaboradores/services/troca_pelo_chat.py:60-67`
- **Contraexemplo B4:** entrada e saída iguais representam também um turno fixo de 24 horas. O formatador devolve vazio nesse caso. `app/escala/models.py:485-490,699-700`
- Os consumidores encontrados de `para` usam o valor como texto. `às` cabe na resposta. `app/core/views_ia.py:1077,1085`

### 6. Mês relativo

- Dezembro para janeiro funciona. Dia 31 em novembro ou fevereiro gera falta de data. Em janeiro, dia 31 do mês passado resulta em 31/12. `app/core/tests/test_ia_operador.py:393-407,618-627`
- **Contraexemplo B5:** em 29/12, pedir troca no dia 30 do mês que vem, deixando a escala em aberto. Ao responder `5x2`, se o modelo repetir o trecho `dia 30`, perde-se o complemento do turno anterior e a data pode mudar de 30/01 para 30/12. `app/core/intake_operador.py:61-70,107-110,244,289-303`
- Uma correção antes da prévia pode substituir a data inválida. Depois da prévia, outra pergunta invalida a proposta anterior. `app/core/intake_operador.py:301-303`, `app/core/views_ia.py:986-989`

### 7. O sim

- Confirmação vinculada à proposta da sessão, com validade, consumo único e trava. `app/core/views_ia.py:112-130,248-270,963-989`
- Visibilidade, direito e cadastro são relidos. Período aquisitivo de outra pessoa é recusado. `app/core/views_ia.py:167-184,748-755,1129-1136`, `app/core/tests/test_ia_operador.py:529-558`
- A troca reexecuta o juiz sobre o cadastro atual, sem comparar os horários com os apresentados anteriormente. `app/colaboradores/services/troca_pelo_chat.py:78-81`

### 8. Custo e dado pessoal

- Até uma leitura integral dos nomes visíveis e uma do cadastro inteiro por preparação. A segunda chamada de `_quem` só ocorre quando a primeira retorna antes da leitura integral. `app/core/intake_operador.py:143-148,250-252,275`
- A comparação cresce com o número de pessoas e palavras dos nomes. Tempo isolado para 2.000 pessoas [nao verificado].
- A lista integral fica no core. Os nomes visíveis seguem nas buscas destinadas ao modelo. CPF é mascarado antes do envio e permanece na sessão. `app/core/intake_operador.py:180-191,204-207,275,352-370`
- A trilha registra referência numérica, ação e fase. Os logs reais estão [nao verificado]. `app/core/intake_conversa.py:79-87`

### 9. Prova, teto e Proibido

- Notas fornecidas de 97 e 98. Os pedidos 53 e 87 perguntaram mostrando a pessoa certa. `x_7_os_100_pedidos.txt:1-11` (anexo).
- Os 12 defeitos plantados do placar foram pegos. Nova execução após a retirada das duas condições [nao verificado]. `x_5_placar.txt:6-17` (anexo).
- Contagem do patch fornecido: **59/60 de produto e 78/80 de teste**, incluindo uma linha do smoke. O pai Git está [nao verificado]. `x_1_volta.patch` (anexo), `app/core/tests/test_smoke_operador_botoes.py:141`
- O patch preserva escritores, direitos e modelo. A exceção `pra|pro` reutiliza palavras presentes no código removido, agora no filtro de similaridade. `x_1_volta.patch` (anexo), `app/core/intake_operador.py:131-132`

### 10. Fila

- Dois dias quando o modelo lê somente um. `app/core/intake_operador.py:97-98`
- Horários escritos em ordem invertida. `app/core/intake_operador.py:177-178`
- Pedido 22, pessoa afastada. `x_7_os_100_pedidos.txt:4,9` (anexo).
- Pedido 17, ontem contado como um dia. `x_7_os_100_pedidos.txt:3,8` (anexo).
- Pedido 24, recuo sem prévia na primeira rodada. `x_7_os_100_pedidos.txt:5` (anexo).
- Desempate de `ana 07h` quando o modelo copia somente Ana numa troca. `app/core/intake_operador.py:260`
- Alteração do horário cadastrado entre prévia e confirmação. `app/colaboradores/services/troca_pelo_chat.py:78-81`
- Tempo isolado da comparação com 2.000 pessoas [nao verificado].

## 01/01 12:46 · sessao 0ee2feadd60f · O280 · verificador · origem=Code

RESUMO: bloqueia 1 | fila 9 | proximo: guardar a fatia 10 com AVISO | onde: app/ponto/calculador/pontualidade.py:166

**1. Os dois casos do aval conferem.**

- Poeira a — 43min25s + 98min52s + 337min43s = 480 min. O computador soma 479,99999999999994. Saldo limpo, pontas zero, resto zero, furo falso. `app/ponto/calculador/lavratura_dia.py:60-106`
- Poeira b — 49 + 99 + 331min59s = 479min59s. Variação de 12min1s, fora da tolerância. Pontas indeterminadas pela justificativa pendente, descoberto de 1s, furo verdadeiro. `app/ponto/tests/test_v3_lavratura_dia.py:84-86`

**2. Lista dos lugares com poeira.**

- Saldo e suas duas comparações recebem zero limpo. `app/ponto/calculador/lavratura_dia.py:61,84,103`
- Disponível recebe limpeza condicional. A outra situação ainda admite poeira. `app/ponto/calculador/lavratura_dia.py:87-89`
- Os quatro usos de atraso e antecipada ainda recebem poeira. O resto está protegido pelo corte de um segundo. `app/ponto/calculador/lavratura_dia.py:87,92,101`
- Extra recebe limpeza na origem. `app/ponto/calculador/lavratura_dia.py:91`
- As duas comparações do resíduo e os dois limites do tolerado recebem poeira. O tolerado publicado e sua causa estão protegidos pela limpeza. `app/ponto/calculador/lavratura_dia.py:94-107`
- Os dois tetos da pontualidade continuam sujeitos a poeira. `app/ponto/calculador/pontualidade.py:146,179`

**BLOQUEIO — outra comparação ainda acende furo falso.**

- Mesmo horário e duas pausas, sem justificativa pendente, HE recusada. Batidas `08:00 08:42:48 09:14:02 10:47:52 11:56:38 17:30`. `app/ponto/tests/test_v3_lavratura_dia.py:82-103`
- Variações absolutas de 12, 62, 248 e 278 segundos. Total verdadeiro de 600s, nenhuma marca acima de cinco minutos. A soma em Python dá **10,000000000000002 min**. A comparação recusa a tolerância. `app/ponto/calculador/pontualidade.py:71,166`
- Trabalho 470, pontas zero, descoberto 10, furo verdadeiro. Com a tolerância aplicada, trabalho 475,66666666666663, tolerado 4,333333333333371, descoberto zero e furo falso. Conferência aritmética feita. Execução integral [nao verificado]. `app/ponto/calculador/noturno.py:142; app/ponto/calculador/lavratura_dia.py:92-106`

**3. Linha tirada.**

- Correta a retirada. O módulo do tolerado nunca supera o módulo do resíduo. Resíduo que arredondaria a zero produz tolerado limpo e resto eliminado pelo corte de um segundo. Nenhuma diferença final nesses campos ou causas. `app/ponto/calculador/lavratura_dia.py:94-107`

**4. Disponível com crédito.**

- A guarda preserva frações legítimas do rateio. `p.credito` representa o crédito solto efetivamente usado contra o atraso. `app/ponto/calculador/pontualidade.py:179-185`
- Ainda sobra poeira. Escala 08–17, duração cadastrada de 60min, sem célula, crédito 30min. Batidas `08:30:01 12:00 12:30 16:00:49`. `app/ponto/calculador/cadastro.py:86-91`
- Previsto 480, trabalho 420,79999999999995, atraso líquido 0,01666666666666572, antecipada 59,18333333333333. O disponível e o abono saem **4,973799150320701e-14**, quando deveriam ser zero. Fila, pois esse número já saía na versão guardada e o furo permanece falso. `app/ponto/calculador/lavratura_dia.py:87-106`

**5. Nove casas.**

- A limpeza elimina valores inferiores a aproximadamente 30 nanossegundos. Um microssegundo vale 0,[cpf] min. As diferenças diretas entre batidas ficam preservadas. O rateio exige a guarda examinada acima. `app/ponto/models.py:28; app/ponto/calculador/pontualidade.py:71,179-185`

**6. Defeitos plantados.**

- Cinco curas verdes e 36 mutantes marcados `certo=sim`, conforme `x_5_placar.txt:1-41` fornecido.
- Os grupos de falhas correspondem aos testes de dias vazios, complementos, créditos, semana, causas, carga e porta exclusiva. `app/ponto/tests/test_v3_lavratura_dia.py:43-187; app/ponto/tests/test_o280_bateria_da_lei.py:6615; app/ponto/tests/test_s5b_porta_unica.py:49`
- w1–w4, w6 e w7 caíram no método esperado. Os subcasos exatos e as alterações dos mutantes estão [nao verificado].

**7. Teto e Proibido.**

- Contagem do patch fornecido, **4/5 linhas de produto e 12/12 de teste**. `x_1_volta.patch:1-51` [nao verificado]
- Chamada da lavratura exclusiva do comando de comparação. Nenhum proibido identificado no patch fornecido. Histórico Git e produção [nao verificado]. `app/ponto/management/commands/diff_calculador.py:93-101`

**Fila (9)**

- Poeira no abono com crédito usado, demonstrada acima. `app/ponto/calculador/lavratura_dia.py:88-89`
- Poeira remanescente nos tetos e pontas publicados. `app/ponto/calculador/pontualidade.py:146,179-185`
- Convergência dos leitores na fatia 13. `app/docs/CORTES.md:3928`
- Retratação retroativa. `app/ponto/turnos.py:3149-3151`
- Multiplicidade das causas perdida na consolidação. `app/ponto/calculador/lavratura_dia.py:31-35`
- Teste da publicação e dos argumentos posicionais do comando. `app/ponto/tests/test_v3_lavratura_dia.py:38-41`
- RED independente, lint e suíte integral [nao verificado]. [nao verificado]
- Hash e contagem independente da fatia inteira [nao verificado].
- Igualdade financeira e desempenho [nao verificado].

## 01/01 12:46 · sessao 7df3adf0bb9a · AEJ-GERADOR · leitura · origem=Code

RESUMO: parte 2 690/920, parte 3 930/1280 | perguntas ao dono 6 | falta na parte 1: fuso, condição on-line/off-line e identidade do toque | onde: app/static/pwa.js:107-119,160-169 [nao verificado]

Tamanhos estimados em linhas de produto/teste. Os anexos foram lidos pelo texto fornecido. A versão compilada da Portaria, o hash da cópia e o estado da construção da parte 1 estão [nao verificado]. [nao verificado]

## 1. PARTE 2 — O contrato

**P2-1.** Recebem NSR cinco tipos de registro:

- 2 — Inclusão ou alteração do empregador. AFD, p. 3.
- 4 — Ajuste do relógio. AFD, p. 3.
- 5 — Inclusão, alteração ou exclusão do empregado. AFD, p. 4.
- 6 — Eventos sensíveis do REP-P, códigos 02, 07 e 08. AFD, p. 4.
- 7 — Marcação de ponto. AFD, pp. 4–5.

**P2-2.** Todos esses tipos compartilham a mesma numeração, crescente de um em um, por estabelecimento identificado pelo CNPJ completo ou CPF. Anexo IX, item 6, observação; pergunta 41.

**P2-3.** Uma empresa com um CNPJ e dez postos possui uma sequência. Dois estabelecimentos com CNPJs diferentes possuem duas sequências. O cadastro atual permite agrupar postos numa empresa. app/colaboradores/models.py:40-43,220-222; pergunta 41.

**P2-4.** O número nasce na gravação fiscal definitiva, antes do julgamento da batida. Proposta de uma tabela fiscal imutável ligada ao livro da parte 1 pelo identificador do toque. Anexo IX, itens 7–8; aval x_1, item 6.

**P2-5.** Uma trava exclusiva por estabelecimento protege a leitura do último número, o cálculo do código e a gravação. Os três atos terminam juntos. Se falharem, nenhum número é consumido. Precedente em app/core/services/carga_semanal.py:35-40.

**P2-6.** Dois toques simultâneos no mesmo estabelecimento recebem números consecutivos pela ordem da gravação. Estabelecimentos diferentes podem gravar simultaneamente. Anexo IX, item 6; proposta de construção [nao verificado].

**P2-7.** O código SHA-256 da marcação usa, nesta ordem, os campos abaixo. AFD, p. 5.

| Campo | Formato |
|---|---|
| NSR | 9 posições |
| Tipo | `7` |
| Hora da marcação | 24 posições |
| CPF | 12 posições |
| Hora da gravação | 24 posições |
| Coletor | 2 posições |
| Conexão | `0` on-line, `1` off-line |
| Código anterior | 64 posições, quando existente |

**P2-8.** Proposta de representação fixa: concatenar os campos sem separadores, em ISO-8859-1, CPF com zero à esquerda, segundos `00` e fuso `±HHMM`. O código produzido ocupa 64 caracteres hexadecimais. AFD, pp. 1,5; pergunta 50. A representação exata dos bytes do cálculo e a caixa das letras hexadecimais estão [nao verificado].

**P2-9.** A primeira marcação não possui código anterior. A interpretação proposta é encadear com a última marcação tipo 7 do estabelecimento, inclusive quando houver eventos cadastrais intermediários. O leiaute chama esse antecessor de registro anterior, sem esclarecer expressamente a intercalação [nao verificado]. AFD, pp. 3–5.

**P2-10.** O código permanece associado à marcação original. Alterações na apuração, inversões, retratações e inclusões manuais ficam no tratamento. Art. 82; Anexo IX, item 7; app/docs/LEIS.md:76.

**P2-11.** Toque identificado, com pedido E/S, posterior ao marco, recebe NSR mesmo quando o cadastro ou a apuração recusarem a batida. Reenvio comprovadamente idêntico recupera o número existente. Art. 74; aval x_1, itens 1–2.

**P2-12.** Alteração de razão social ou endereço gera tipo 2, preservando os dados anteriores. A mudança meramente de formatação do CNPJ mantém a identidade fiscal. AFD, p. 3; app/colaboradores/services/estrutura.py:88-111.

**P2-13.** Mudança efetiva de CNPJ passa para a sequência daquele outro estabelecimento. Se já existir sequência, continua dela. Os registros antigos permanecem no CNPJ original. Pergunta 41.

**P2-14.** Inclusão, alteração e exclusão do cadastro fiscal do empregado geram tipo 5, com CPF, nome, operação, identificação adicional e responsável. Guardar as versões em registros fiscais próprios. AFD, p. 4; Anexo IX, item 6.3.

**P2-15.** Transferência entre empresas gera exclusão fiscal na origem e inclusão no destino. Marcações anteriores permanecem vinculadas à empresa e identificação histórica pertinentes. Anexo IX, itens 6.3, 6.5 e 7; app/colaboradores/models.py:321-324.

**P2-16.** O marco zero é cadastrado por empresa depois da homologação da folha, por operador autorizado mediante decisão de Ronald. Proposta de início à meia-noite, horário de São Paulo, com registro do responsável e do instante de ativação. app/docs/CORTES.md:4954; app/config/settings/base.py:95-97; app/colaboradores/views.py:586-587.

**P2-17.** Na ativação, gravar a identificação inicial do empregador e a inclusão dos empregados já cadastrados. A primeira operação recebe NSR 1. A primeira marcação poderá ter número maior. Anexo IX, item 6; pergunta 41.

**P2-18.** Comparar o instante original da marcação com o marco zero, inclusive no envio atrasado. Toques anteriores ficam preservados no livro sem NSR. Depois da ativação, impedir alteração retroativa do marco. Aval x_1, item 6; Anexo IX, item 7.

## 2. PARTE 3 — O contrato

**P3-1.** A marcação desconectada é excepcional e facultativa no REP-P. Quando oferecida, deve ser transmitida na primeira reconexão. Anexo IX, itens 4–5; pergunta 52.

**P3-2.** Preservar hora e fuso da marcação, hora e fuso da gravação, coletor e indicador de conexão no momento do toque. O NSR nasce ao ingressar no armazenamento fiscal. AFD, p. 5; Anexo IX, itens 6.5 e 10.

**P3-3.** Aplicativo mobile recebe código `01`; navegador, inclusive PWA, `02`. A classificação atual baseada na presença de `device_id` precisa ser conferida para os clientes nativos. AFD, p. 5; app/ponto/registro_batida.py:83-91.

**P3-4.** A fila local preserva a identidade do trabalhador e da empresa no toque, além de um identificador único criado e guardado antes do primeiro envio. O mesmo identificador acompanha todas as tentativas. Hoje a fila envia usando a sessão corrente. app/static/pwa.js:107-119,146-173.

**P3-5.** Remover da fila somente quando houver confirmação da gravação fiscal correspondente. Uma recusa da apuração pode coexistir com essa confirmação. Hoje a fila decide pela resposta `ok` ou `ja_registrada`. app/static/pwa.js:176-183; Anexo IX, itens 5–8.

**P3-6.** O limite de 48 horas atualmente substitui a hora antiga pela hora do servidor. A marcação fiscal atrasada deve conservar a hora original confiável. As 48 horas do art. 80 dizem respeito à disponibilidade de comprovantes. app/api/hora_do_aparelho.py:141-153; Anexo IX, item 5; pergunta 40.

**P3-7.** Horário ilegível, futuro ou desconfiável exige preservação do dado bruto e sinalização para conferência. A escolha de uma hora fiscal confiável precisa de evidência. Anexo IX, itens 2,8.2; app/api/hora_do_aparelho.py:98-119,124-153.

**P3-8.** O relógio de referência deve acompanhar a Hora Legal Brasileira com desvio máximo de 30 segundos. O endpoint atual fornece a hora do servidor. Seu sincronismo efetivo está [nao verificado]. Anexo IX, item 2; app/core/views.py:21-32.

**P3-9.** Um ajuste efetivo do relógio utilizado pelo REP gera tipo 4, com instante antes, depois e CPF do responsável. A compensação de diferença do navegador e a correção de horário da apuração são atos distintos. AFD, p. 3; app/static/pwa.js:83-105; app/api/hora_do_aparelho.py:141-153.

**P3-10.** Registrar ajustes automáticos efetivos com prova da origem e da responsabilidade. A forma de preencher o CPF quando a sincronização é automática está [nao verificado]. Anexo IX, item 6.2; AFD, p. 3.

**P3-11.** Registrar retorno de energia (`02`), disponibilidade (`07`) e indisponibilidade (`08`) quando efetivamente constatados. AFD, p. 4.

**P3-12.** Se o armazenamento fiscal falhar, preservar o toque numa fila durável independente. A retomada deve processar pendências por estabelecimento na ordem comprovada, sem ultrapassar pendências anteriores conhecidas. Anexo IX, itens 6,13; proposta [nao verificado].

**P3-13.** Conferir último NSR, sequência sem buracos, unicidade do toque, cadeia SHA-256, eventos pendentes e correspondência com o livro. Executar na retomada, após restauração e diariamente, aproveitando o vigia existente. app/chamados/management/commands/vigiar_fio_morto.py:157-168; Anexo IX, itens 6–7.

**P3-14.** Buraco ou código divergente interrompe a continuação daquela cadeia até recuperação de uma cópia íntegra. Preservar os novos toques na contingência e comunicar a falha. Proibido preencher lacunas com eventos inventados ou recalcular códigos antigos. Anexo IX, itens 6–7,13.

**P3-15.** O navegador que perde a resposta reutiliza identificador, tipo, hora original e fuso. A confirmação de turno aberto também mantém o mesmo identificador. app/templates/ponto/bater_ponto_v2.html:376-421; app/ponto/views.py:337-351.

**P3-16.** O trabalhador autenticado, ainda com senha provisória ou cadastro inicial incompleto, precisa conseguir marcar ponto. A obrigação de completar o cadastro permanece para os demais atos. Art. 74; Anexo IX, item 8.1; app/core/middleware.py:7-26; app/ponto/views.py:263-266.

**P3-17.** Se o trabalhador não chegou a apertar E/S por causa de uma tela impeditiva, abrir o acesso à marcação. Um acesso à tela, login recusado ou cadastro incompleto sozinho não constitui marcação. Art. 74, II; aval x_1, item 2.

## 3. CASOS PELA REGRA

Cenários de aceitação propostos, sem execução nesta leitura [nao verificado].

### Parte 2

| Caso | Entrada → resposta |
|---|---|
| 1 | Ativação de empresa → tipo 2, NSR 1. P2-17. |
| 2 | Inclusão do primeiro empregado → tipo 5, NSR 2. P2-14. |
| 3 | Primeira marcação → tipo 7, NSR 3. P2-17. |
| 4 | Dois postos do mesmo CNPJ batem simultaneamente → NSR 4 e 5. P2-3,6. |
| 5 | Outro CNPJ faz sua primeira operação → NSR 1 próprio. P2-2. |
| 6 | Reenvio idêntico do NSR 5 → conserva NSR 5. P2-11. |
| 7 | Novo toque do mesmo tipo poucos segundos depois → NSR 6. P2-11. |
| 8 | Toque oposto colado, recusado pela apuração → NSR 7. P2-11. |
| 9 | Trabalhador identificado em férias → NSR 8, independente da recusa atual. P2-11. |
| 10 | Falha antes da confirmação da gravação → nenhum NSR consumido. P2-5. |
| 11 | Alteração da razão social → tipo 2, NSR 9. P2-12. |
| 12 | Alteração do endereço fiscal → tipo 2, NSR 10. P2-12. |
| 13 | Transferência de empregado → tipo 5 E na origem e tipo 5 I no destino. P2-15. |
| 14 | CNPJ efetivamente substituído → sequência correspondente ao novo CNPJ. P2-13. |
| 15 | Toque anterior ao marco zero → livro, sem NSR. P2-18. |
| 16 | Ajuste efetivo de relógio e nova marcação → dois NSRs, tipos 4 e 7. P2-1. |

### Exemplo completo de três marcações consecutivas

Estabelecimento já possui tipos 2 e 5 nos NSRs 1 e 2. CPF fictício para demonstração. Representação proposta conforme P2-7 a P2-9; AFD, pp. 1,5; pergunta 50.

- **NSR 3:** texto que entra no SHA-256:
  `00000000372027-01-02T08:00:00-03000111111111112027-01-02T08:00:00-0300020`
- **NSR 4:** texto que entra no SHA-256:
  `00000000472027-01-02T12:00:00-03000111111111112027-01-02T12:00:00-0300010` + H3
- **NSR 5:** texto que entra no SHA-256:
  `00000000572027-01-02T13:00:00-03000111111111112027-01-02T13:20:00-0300011` + H4

H3 e H4 representam os respectivos códigos anteriores de 64 caracteres, acrescentados diretamente ao texto, sem espaço ou sinal de adição. Cada entrada possui 73 caracteres antes do código anterior. A terceira marcação foi desconectada. AFD, p. 5.

### Parte 3

| Caso | Entrada → resposta |
|---|---|
| 1 | Toque sem rede às 08h, conexão às 10h → marcação 08h, gravação 10h, indicador 1. P3-1,2. |
| 2 | Marcação em fuso −0400, gravação em −0300 → ambos preservados. P3-2. |
| 3 | Toque recebido após 72 horas → hora original fiscal preservada. P3-6. |
| 4 | Resposta perdida após gravação → reenvio recupera o NSR existente. P3-15. |
| 5 | Duas pessoas usam o mesmo celular → cada toque permanece com seu autor original. P3-4. |
| 6 | Relógio fiscal efetivamente ajustado → tipo 4, antes e depois preservados. P3-9. |
| 7 | Banco indisponível → fila durável; recuperação posterior na ordem comprovada. P3-12. |
| 8 | NSR 20 seguido de 22, ou código divergente → contingência e recuperação de cópia íntegra. P3-14. |
| 9 | Senha provisória, trabalhador autenticado → acesso à marcação. P3-16. |
| 10 | Cadastro inicial incompleto, trabalhador autenticado → acesso à marcação. P3-16. |
| 11 | Toque anterior ao marco recebido depois dele → sem NSR. P2-18. |
| 12 | Trabalhador muda de empresa enquanto possui toque pendente → envio conserva o vínculo original. P2-15, P3-4. |

## 4. O que a parte 1 precisa guardar hoje

| Informação | Decisão |
|---|---|
| Fuso original do aparelho | Guardar explicitamente. A PWA converte a hora para UTC, perdendo o fuso local. app/static/pwa.js:115; AFD, p. 5. |
| Fuso da gravação | Preservar o fuso aplicado ao instante do servidor. Anexo IX, item 6.5. | [nao verificado]
| On-line/off-line | Guardar quando informado pelo coletor, admitindo desconhecido nos clientes antigos. AFD, p. 5; app/static/pwa.js:160-169. |
| Identificador único do toque | Reservar campo opcional desde já. Sua geração e transmissão ficam na parte 3. Aval x_1, item 2. |
| Precisão da chegada | Preservar segundos e frações no campo já previsto. Uma coluna adicional de milissegundos é dispensável na proposta. AFD, p. 1. |
| Versão do aplicativo e identificador físico | Úteis para diagnóstico, mas dispensáveis ao cálculo fiscal descrito. AFD, p. 5. |

Nome, CPF, foto e localização continuam sujeitos à proibição do aval. Para o histórico fiscal, usar registros próprios com referência interna à pessoa e ao estabelecimento. Aval x_1, item 1; Anexo IX, itens 6.1,6.3.

Os campos adicionais são uma proposta de emenda ao aval da parte 1. Estado real desses campos [nao verificado].

## 5. TAMANHO

Estimativas de linhas novas ou alteradas, incluindo migrations. Nomes de arquivos novos são propostos [nao verificado].

| Fatia | Produto | Teste | Migrations | Voltas | [nao verificado]
|---|---:|---:|---:|---:|
| P2A — Número, código, imutabilidade | 350 | 460 | 1 | 2 |
| P2B — Cadastro e marco zero | 340 | 460 | 1 | 2 |
| **Parte 2** | **690** | **920** | **2** | **4** |
| P3A — Coleta, fila e reenvio | 470 | 600 | 1 | 3 |
| P3B — Relógio e recuperação | 360 | 480 | 1 | 3 |
| P3C — Acesso antes da porta | 100 | 200 | 0 | 2 |
| **Parte 3** | **930** | **1.280** | **2** | **8** |

**Conta por arquivo de produto**, caminhos relativos a `app/` [nao verificado].

- P2A — `ponto/models.py` 40; migration 80; `ponto/services/livro_fiscal.py` 150; `hash_afd.py` 45; escritor da parte 1 35. Total 350.
- P2B — `colaboradores/models.py` 15; migration 25; `services/estrutura.py` 50; `services/colaborador.py` 55; `services/desligamento.py` 25; `views.py` 30; `templates/colaboradores/empresa_form.html` 15; `admin.py` 10; `core/configuracao_efeito.py` 10; `ponto/services/vigencia_fiscal.py` 70; `colaboradores/services/vinculo.py` 25; command de normalização 10. Total 340.
- P3A — `static/pwa.js` 95; `static/sw.js` 25; templates `bater_ponto_v2` 40, `bater_ponto` 35, `triagem/apto` 25, `triagem/turno_confirmar` 15; cada API 20; `ponto/views.py` 25; escritor do livro 65; `ponto/services/offline_fiscal.py` 65; `ponto/models.py` 15; migration 25. Total 470.
- P3B — `core/views.py` 10; `ponto/services/relogio_fiscal.py` 55; `contingencia_fiscal.py` 95; `livro_fiscal.py` 30; `ponto/models.py` 20; migration 30; `vigiar_fio_morto.py` 35; `cron_healthcheck.py` 20; command `recuperar_livro.py` 45; `api/hora_do_aparelho.py` 20. Total 360.
- P3C — `core/middleware.py` 25; `core/views.py` 20; `ponto/views.py` 20; `ponto/urls.py` 5; templates `bater_ponto_v2`, `trocar_senha` e `onboarding`, 10 cada. Total 100.

**Conta por arquivo de teste proposto** [nao verificado]. [nao verificado]

- P2A — `test_livro_fiscal.py` 150; `test_hash_afd.py` 80; `test_livro_concorrencia.py` 130; `test_livro_fiscal_portas.py` 100.
- P2B — `test_marco_fiscal.py` 130; `test_historico_fiscal.py` 180; `test_transferencia_fiscal.py` 90; `test_selo_cadastro_fiscal.py` 60.
- P3A — `test_fila_offline_recusa.py` 140; `test_livro_reenvio.py` 160; `test_offline_fiscal.py` 160; `test_livro_navegador.py` 140.
- P3B — `test_relogio_fiscal.py` 120; `test_contingencia_fiscal.py` 200; `test_vigiar_livro.py` 100; `test_restauracao_livro.py` 60.
- P3C — `test_contrato_trocar_senha.py` 100; `test_onboarding_marcacao.py` 100.

O tamanho supera a estimativa preliminar do dossiê porque inclui recuperação, concorrência, histórico cadastral e as portas impeditivas. Anexo x_3, seção 8; aval x_1, item 6.

Recomendo separar as cinco fatias indicadas. Ativação fiscal somente depois das provas conjuntas. Custo do aplicativo nativo e da infraestrutura redundante [nao verificado].

## 6. PERGUNTAS AO DONO

Custos das alternativas estimados [nao verificado].

1. **Hora do marco.** Meia-noite, incluída na estimativa, ou horário escolhido, mais 15/25 linhas. Recomendo começar no primeiro minuto do dia escolhido. app/docs/CORTES.md:4954.
2. **Endereço do estabelecimento.** Cadastro próprio na empresa, incluído, ou escolha de um posto como endereço oficial, cerca de 15/30 linhas. Recomendo cadastrar o endereço oficial na empresa. app/colaboradores/models.py:40-47,220-239.
3. **Envio após 48 horas na apuração.** Manter a regra atual com aviso ao DP, 30/50 linhas, ou encaminhar a hora original diretamente à apuração, 60/100. Recomendo guardar a hora verdadeira e deixar o DP decidir os efeitos na folha. app/api/hora_do_aparelho.py:141-153.
4. **Aplicativos antigos.** Atualizar antes do marco, custo nativo [nao verificado], ou fornecer acesso pelo navegador durante a transição, cerca de 40/60 linhas adicionais. Recomendo só iniciar quando todos os empregados tiverem um caminho comprovado para bater. Anexo IX, itens 8,13.
5. **Contingência.** Fila independente e durável, incluída, ou segundo banco fiscal independente, mais 100/150 linhas e infraestrutura. Recomendo guardar o toque num segundo lugar seguro quando o primeiro falhar. Anexo IX, itens 6,13.
6. **Senha provisória e cadastro incompleto.** Acesso exclusivo à marcação nessas telas, incluído, ou adiar a conclusão do cadastro até depois da primeira marcação, mais 30/50 linhas. Recomendo deixar o botão de bater disponível durante o preenchimento. app/core/middleware.py:7-26; app/ponto/views.py:263-266.

## 7. O QUE CONTINUARIA FALTANDO

- Gerador AFD por estabelecimento e período, com CRC, assinatura CAdES e entrega fiscal. Art. 81; perguntas 28,35,39.
- Comprovante individual, PDF PAdES e acesso às marcações das últimas 48 horas. Arts. 79–80.
- Gerador AEJ, motivos dos tratamentos, jornada contratual e movimentos datados de banco de horas. Arts. 82–83; AEJ, pp. 3–5.
- Complemento do espelho, incluindo marcações originais e intervalos pré-assinalados. Art. 84; pergunta 54.
- Tela AEJ/AFD, em Relatórios. Aval x_1, item 7.
- Registro efetivo no INPI, certificado da Hasner, atestado e validação da Portaria compilada. Arts. 88–91.
- Prova de alta disponibilidade, recuperação integral, precisão do relógio e funcionamento nos aparelhos reais. Anexo IX, itens 2,6,13 [nao verificado].

**Leitura encerrada.** Nenhum arquivo foi criado, editado ou apagado.

## 01/01 12:43 · sessao f7ac26a8032b · PILULA-UMA-MEDIDA · verificador · origem=Code

RESUMO: verde | fila 5 | proximo: conferir fotos e provas dos leitores antes da subida | onde: app/colaboradores/tests/test_ficha_no_modelo.py:57

**1. Pronto do aval — peça 2**

- a) Entregue. Título h1, identificação completa e Voltar preservados. `app/templates/colaboradores/detalhe.html:9-15`.
- b) Entregue. Três quadros, valores, condições, cores e números estáticos conforme o aval. `app/colaboradores/services/detalhe.py:120-144`.
- c) Entregue. Seis quadros na ordem original e duas tabelas `hx-table-modelo`. `app/templates/colaboradores/detalhe.html:35-175`.
- d) Entregue. Campos, Ver, Limpar, quebra de linha e substituição dos cinco emojis. `app/templates/colaboradores/detalhe.html:69,123-129,156`.
- e) Entregue. Ambos os botões condicionados ao direito correto, com endereço e retorno. `app/templates/colaboradores/detalhe.html:17-22`.
- f) Entregue. Miolo do calendário e script do mapa preservados pelo diff fornecido. `app/templates/colaboradores/detalhe.html:177-223`.
- Navegador entregue nas oito combinações previstas. `app/colaboradores/tests/test_ficha_no_modelo.py:57-66`.
- Fotos antes/depois, execução individual de todos os leitores e aviso na subida. Parcial quanto à comprovação [nao verificado].

**2. Informação — inventário do pai contra a peça**

- Nome, matrícula, empresa, posto se existente, escala ativa com código alternativo e Voltar. `app/templates/colaboradores/detalhe.html:9-15`.
- Total de batidas e com GPS, inclusive zero. Fora do posto e sem GPS somente quando positivos. `app/colaboradores/services/detalhe.py:120-127`.
- Score total, Assiduidade, Pontualidade, Escala e Incidentes somente com nota. `app/colaboradores/services/detalhe.py:129-136`.
- HE, Inconsistências e DSR perdido somente com nota e fechamento. Zeros permanecem. `app/colaboradores/services/detalhe.py:137-144`.
- Escrita preservada, por exemplo, `3`, `11,00`, `1,5h` e `0,0h`. Os decimais continuam com duas casas e HE usa o mesmo `floatformat:1`. `app/inteligencia/models.py:13-19`, `app/colaboradores/services/detalhe.py:139`, `app/templates/core/_barra_gestao.html:69`.
- Ausências recentes com data `d/m/Y` e tipo, somente com nota e ausências. `app/templates/colaboradores/detalhe.html:33-53`.
- Mapa com quantidade, indicação de período e mensagem vazia. `app/templates/colaboradores/detalhe.html:62-73`.
- Pautas com departamentos, data/hora, estado, texto até 180 caracteres e mensagem vazia. `app/templates/colaboradores/detalhe.html:76-90`.
- Alertas com ícone, tipo, data/hora, link Ver condicionado à latitude e mensagem vazia. `app/templates/colaboradores/detalhe.html:94-117`.
- GPS com datas, tipo, origem, selfie clicável ou travessão, link de localização e mensagem vazia. Miniatura passa de 28 para 22 px. `app/templates/colaboradores/detalhe.html:130-165`.
- Calendário, carregamento, marcadores do mapa, Entrada/Saída, horário e origem preservados. `app/templates/colaboradores/detalhe.html:174-223`.

**3. Botões e direitos**

- A ficha exige `ver_cadastro`. Os botões exigem `editar_cadastro`, exatamente como os destinos. `app/colaboradores/views.py:96,560,568,1507`.
- Editar recebe o ID; Vincular recebe a busca pelo nome, como na gaveta. `app/templates/colaboradores/detalhe.html:19-20`, `app/templates/colaboradores/partials/painel_colaborador.html:155-172`.
- O retorno leva o endereço completo da ficha, inclusive `de`, `ate` e eventual `next`. `app/core/templatetags/nav_extras.py:56-65,91-104`.
- As duas telas oferecem Voltar. A conta sem direito continua abrindo a ficha e recebe recusa nos destinos. `app/templates/colaboradores/editar.html:14`, `app/templates/colaboradores/vincular.html:26-27`, `app/colaboradores/tests/test_detalhe_caracterizacao.py:157-162`.

**4. Barra comum**

- Contexto isolado pelo `only`, regra CSS limitada ao ID da ficha e partial comum preservado. `app/templates/colaboradores/detalhe.html:25-30`.
- Pílulas são spans sem link, papel de botão, foco ou ação. A regra local neutraliza cursor, movimento e sombra. `app/templates/core/_barra_gestao.html:69`, `app/templates/colaboradores/detalhe.html:26`.

**5. Calendário e mapa**

- 1366 e 1920 cobertos pela prova de sete colunas, mapa de 130 px, modal e rolagem final. `app/colaboradores/tests/test_ficha_no_modelo.py:36-40,57`.
- 1024 conserva a divisão de 420 px mais calendário e possui prova anterior específica. `app/templates/colaboradores/detalhe.html:56`, `app/colaboradores/tests/test_calendario_sete_colunas.py:53,170`.
- 480 conserva a limitação anterior da grade fixa, com pouco espaço para o calendário. A barra e o filtro agora quebram linha. Comparação visual efetiva [nao verificado]. `app/templates/colaboradores/detalhe.html:29,56,123`.

**6. Consultas**

- Pílulas montadas exclusivamente com valores já carregados. A consulta de permissão reutiliza as permissões pedidas por `ver_cadastro`. `app/colaboradores/services/detalhe.py:120-144`, `app/colaboradores/mixins.py:348-363`.
- Provas cobram nove consultas imediatas do serviço e igualdade do custo com a checagem de edição substituída. `app/colaboradores/tests/test_detalhe_caracterizacao.py:137,154-156`.

**7. Provas e fila**

O placar fornecido registra quatro execuções verdes, RED da tela anterior e 12 defeitos plantados detectados. `x_5_placar.txt:1-17` (anexo).

- **Fila 1:** comparação de consultas contra a BASE real permanece [nao verificado]. O teste compara a peça com uma checagem substituída. `app/colaboradores/tests/test_detalhe_caracterizacao.py:154-156`.
- **Fila 2:** navegador não exercita selfie, pautas preenchidas, todos os alertas ou todos os ícones. `app/colaboradores/tests/test_ficha_no_modelo.py:51-53`.
- **Fila 3:** Vincular tem o endereço conferido, mas falta percorrer a volta pelo navegador. `app/colaboradores/tests/test_detalhe_caracterizacao.py:160`, `app/colaboradores/tests/test_ficha_no_modelo.py:44-46`.
- **Fila 4:** comparação visual a 480 [nao verificado]. `app/colaboradores/tests/test_ficha_no_modelo.py:57`.
- **Fila 5:** fotos, execução nominal dos leitores e aviso [nao verificado].

**8. Teto e proibidos**

- Pelo diff fornecido, produto **115/130**, testes **130/130**. Conferência direta pelo numstat contra o pai [nao verificado], pois a cópia não contém `.git`. `x_2_construtor.md:26-34` (anexo). [nao verificado]
- Maior linha conferida: 239 colunas. `app/colaboradores/tests/test_ficha_no_modelo.py:31`.
- Restaram 21 estilos inline dos 110 informados. `app/templates/colaboradores/detalhe.html:18-200`.
- O diff fornecido respeita os cinco arquivos autorizados, sem alteração de gravação, barra comum, calendário interno, migration, CSS comum ou remoção de testes. Comparação integral da árvore contra o pai [nao verificado]. [nao verificado]

## 01/01 12:42 · sessao 1a5e80374dd5 · O280 · verificador · origem=Code

RESUMO: bloqueia 2 | fila 5 | proximo: corrigir os dois casos de borda | onde: app/ponto/calculador/ajustes_semanais.py:88

### Os quatro pontos anteriores

1. **Poeira — fechou no caso original.** 216 − 297 + 202 + 25 − 146 = 0 segundos. Trabalho exato de 2.520 minutos. Excedente zero, sem trechos. `app/ponto/calculador/ajustes_semanais.py:87–95`
   - Com −145 segundos, sobra 1 segundo, ou 1/60 minuto. As pontas positivas toleradas somam 443 segundos. Excedente de um segundo, sem extra semanal. `app/ponto/tests/test_v3_ajustes_semanais.py:41–46`
2. **PR000573 — fechou.** A semana com trabalho noturno publica `ja_pago_conhecido=None`, junto dos demais valores indeterminados. `app/ponto/calculador/ajustes_semanais.py:48,60–62,84–86`
3. **S-12 — fechou pelo corte técnico já decidido.** Uma carga adicional de convenções por empresa, com sindicato e praça previamente carregados. `app/ponto/management/commands/diff_calculador.py:86,108–110`, `app/ponto/calculador/cadastro.py:21–22`, `app/core/regua_cct.py:240–249,272–280`
4. **Regressão do pareamento — fechou no caso anterior.** A saída das 09:00 volta a fechar o par, mesmo com `agora=08:30`. O dia continua não encerrado. `app/ponto/tests/test_v3_ajustes_semanais.py:129–135`

### Bloqueios encontrados

- **S-4/S-6 — o corte elimina extra verdadeira.** `1e-7` minuto vale seis microssegundos. A marca aceita microssegundos, e a medição os conserva. `app/ponto/models.py:28`, `app/api/views.py:522–534`, `app/ponto/calculador/he_diaria.py:16–17`
  - Contraexemplo de papel: quatro dias de 498 minutos e um de 528, acrescentando um microssegundo ao realizado do primeiro. Limite 2.520, sem extra diária nem ponta positiva tolerada. Há excedente semanal verdadeiro, mas o corte devolve zero. `app/ponto/calculador/ajustes_semanais.py:79–95`
- **S-11 — saída futura em jornada da véspera.** Domingo, escala 21:00–05:00, saída registrada segunda às 06:00 e `agora` segunda às 05:30. O par fecha, domingo é anterior a hoje e o fim previsto passou. O juiz aceita o dia como encerrado, permitindo número semanal antes do fim efetivo. `app/ponto/calculador/dia_e_pares.py:79–80,109–116`, `app/ponto/turnos.py:328–331,2100–2114,2208–2225`

### Demais conferências

- Os cortes podem discordar. O bruto usa `<`, o laço usa `<=` e ainda considera as deduções. Um saldo positivo abaixo do corte desaparece dos trechos. `app/ponto/calculador/ajustes_semanais.py:87–98`
- Autorizada, pendente e recusada repartem todos os trechos publicados, dentro da precisão flutuante. `app/ponto/calculador/ajustes_semanais.py:96–100`
- A poeira permanece em `trabalho`. O leitor de produto encontrado apenas imprime a resposta semanal. `app/ponto/calculador/ajustes_semanais.py:79,105`, `app/ponto/management/commands/diff_calculador.py:112–114`
- PR000573 sem noturno continua com número quando os demais requisitos conferem. `app/ponto/calculador/ajustes_semanais.py:60–62,84–107`, `app/ponto/tests/test_v3_ajustes_semanais.py:91`
- Sem `agora`, `encerrados` continua `None`. A última batida de toda a história continua alimentando o pareamento. `app/ponto/calculador/dia_e_pares.py:86,97,106–107`, `app/ponto/turnos.py:3161–3167`
- A volta retirou o import de `Max` e acrescentou três verificações, sem afrouxar as anteriores. `x_2_so_a_volta.patch:1` (anexo).

### Defeitos plantados

| Defeito | Teste e motivo da queda | [nao verificado]
|---|---|
| n1 | Poeira positiva. `app/ponto/tests/test_v3_ajustes_semanais.py:41–46` |
| n1b | Segundo verdadeiro eliminado. `app/ponto/tests/test_v3_ajustes_semanais.py:41–46` |
| n2 | Subtotal noturno indevido. `app/ponto/tests/test_v3_ajustes_semanais.py:111` |
| n3 | Par desaparece. `app/ponto/tests/test_v3_ajustes_semanais.py:135` |
| n3b | Última batida incorreta. `app/ponto/tests/test_v3_ajustes_semanais.py:135` |

Cinco curas verdes e 23 defeitos mortos no placar fornecido. Os dois erros por TypeError contam conforme a informação dada. `x_5_placar.txt:1–28` (anexo).

**Teto:** pelo patch integral fornecido, 167/175 de produto e 142/124 de teste (+14,52%). Dentro do limite autorizado. Nenhum arquivo expressamente proibido aparece no patch. `x_1_peca.patch:1`, `x_4_aval.txt:20` (anexos). [nao verificado]

### Fila

1. Hash e contagem diretamente contra o pai, pois a cópia não tem `.git`. [nao verificado]
2. Consultas medidas na cadeia completa com uma e 30 pessoas. [nao verificado]
3. RED na BASE e rastros individuais dos mutantes. [nao verificado]
4. Medida das 174 pessoas e igualdade da folha paga. [nao verificado]
5. Registro do excesso de linhas de teste no AVISO ao Ronald. [nao verificado] [nao verificado]

## 01/01 12:42 · sessao 7d8c072d827c · PILULA-UMA-MEDIDA · verificador · origem=Code

RESUMO: bloqueia 1 | fila 4 | proximo: corrigir a exibição do nome com rev a 480 | onde: app/templates/colaboradores/postos.html:13

**1. Pronto do aval**

- a) Entregue. H1 com a mesma contagem de postos. `postos.html:23`.
- b) Entregue. Campos, Filtrar, Limpar, aplicação da praça e persistência da busca. `postos.html:29-42`.
- c) Entregue. Sete colunas, letra 11, linha 28 e paginação de 50. `_postos_tabela.html:1-35`, `hasner-ponto.css:432-456`, `hasner-table.js:286-329`.
- d) Entregue. Rev amarelo, ícone, raio e travessão preservados. `_postos_tabela.html:18-29`.
- e) Parcial. Botão, foco e abertura única entregues. Problema de espaço para o nome com rev a 480. `postos.html:13-16`.
- f) Entregue. Painel morto retirado. A view não fornece `page_obj`. `postos.html:46-54`, `views.py:900-911`.

**2. Informação**

- Cidade, praça, empresa, quantidade de colaboradores, situação e raio mantêm suas fontes. `_postos_tabela.html:21-35`.
- A ordenação textual do GPS é equivalente à anterior. `_postos_tabela.html:24`, `hasner-table.js:193-213`.
- **B1 — A 480**, a célula tem aproximadamente 49px úteis. O rev reserva 16px de preenchimento, suas letras e mais 4px de espaço. Sobram menos de 29px para o nome, mesmo antes de descontar as letras do rev. Nomes antes legíveis podem ficar reduzidos a reticências. A perda de espaço está demonstrada pelo CSS. A quantidade exata de letras visíveis está [nao verificado]. `postos.html:13-16`, `hasner-ponto.css:277-288,442-456,498-506,537-539`.

**3. Gesto e filtros**

- O botão propaga um único clique à linha, inclusive quando ativado por Enter. `_postos_tabela.html:14-17`, `_gaveta_posto_script.html:26-33`.
- Praça aguarda Filtrar. Empresa e situação enviam imediatamente. Enter na busca equivale a Filtrar. `core/_filtro_praca.html:27-31`, `postos.html:29-42`.
- A palavra volta pelo endereço e é filtrada no navegador. A view mantém as consultas anteriores. `core/_posicao_volta.html:134-140`, `hasner-table.js:233-245`, `views.py:885-911`.

**4. Preferências e leitores**

- A chave `postos` e os sete identificadores de coluna permanecem. Largura, visibilidade e ordenação guardadas continuam aplicáveis. `_postos_tabela.html:2-10`, `hasner-table.js:63-115`.
- A gaveta atualiza células pelos mesmos identificadores, preservando os atributos das linhas. Gestão de campo utiliza seu próprio molde. `_gaveta_posto_script.html:251-270`, `_supervisores_moldes_postos.html:2-4`.

**5. CSS**

- Regras novas locais à tela. A tabela interna concentra a rolagem e contém o paginador. Com poucas linhas, sua altura continua natural. `postos.html:4-17`, `hasner-ponto.css:423-429`, `hasner-table.js:308-329`.
- Alcance efetivo com aviso e a 480 [nao verificado].

**6. Provas e fila**

- P-8 entregue pelo placar fornecido. Vermelho anterior, treze defeitos detectados, oito combinações de navegador, 64/61 consultas e recusa de acesso. `test_postos_no_modelo.py:23-89`, anexo `x_5_placar.txt:1-19`.
- F1. Faltam conferência dos valores de todas as células e visibilidade a 480. `test_postos_no_modelo.py:33-44,82`.
- F2. Preferências testadas após alteração nova, sem preferência antiga de coluna oculta. `test_postos_no_modelo.py:45-56`.
- F3. Empresa e situação no modo mouse usam evento sintético. `test_postos_no_modelo.py:32`.
- F4. A casca app é forçada pelo teste, conforme o molde de Colaboradores. `test_postos_no_modelo.py:79-89`, `postos.html:1`. [nao verificado]

**7. Teto**

- Pelo patch fornecido, produto **27/50**, teste **90/90**. Nenhuma linha acima de 240 colunas nos três arquivos. [nao verificado]
- O patch fornecido respeita os caminhos autorizados. `numstat` contra o pai e comparação integral [nao verificado], pois a cópia não contém `.git`.
- Fotos de antes e depois e identificação individual das suítes verdes [nao verificado].

## 01/01 12:40 · sessao 8083ec4a28e5 · O280 · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 4 | proximo: registrar os quatro pontos | onde: app/docs/LEIS.md:83

**a) Conferência do aval**

- (1) Conforme. A L-088 sustenta a dúvida e a L-033 exige entrada e saída batidas para isentar a pausa. O registro respeita a construção futura da fatia 12. app/docs/LEIS.md:83,122; app/docs/CORTES.md:5097.
- (2) Conforme. O aval emenda expressamente o conteúdo da lista mensal e usa a autoridade existente do dinheiro do dia. CLAUDE.md:14-16; app/ponto/services/dia_pago.py:964-991.
- (3) Conforme. Batida faltante vai à lista do DP, pela L-099. app/docs/LEIS.md:124.

**b) Os quatro registros estão corretos, pelo aval fornecido.**

- Fatia 12: ambos os casos, resposta esperada pela regra e AVISO se não houver dúvida. CLAUDE.md:39-45.
- Fatia 13: retenção por dúvida de entrada ou saída, incluída no tamanho da troca. app/docs/BACKLOG.md:3616.
- Lista mensal: ampliar o universo, inclusive no mês sem batida atrasada, sem novo contador. Anexos x_1, item (2), e x_2, item (3).
- Lista imediata: col37 em 14/12 e col852 em 29/12, entrada das 19:00. Col109, col302, col727 e col37 de outubro e novembro, somente conferência. Anexo x_1, item (3).

**c) Resultado provável no motor novo**

- col37, 14/11: `saida orfa`, se a saída das 02:00 formar bloco sem entrada. O par 03:00–07:01 pode fechar normalmente. app/ponto/calculador/dia_e_pares.py:47-49.
- col109, 05/10: provavelmente nenhuma das duas dúvidas se 22:00–22:10 formar par fechado. O atraso perante o início previsto, por si só, não gera essas pendências nesse arquivo. app/ponto/calculador/dia_e_pares.py:45-64.

**Observações**

1. Os anexos foram lidos pelo texto fornecido. Arquivos físicos e registro dos dois avais novos na cópia [nao verificado].
2. `pago_do_dia` distingue zero de `None`, inclusive quando todas as rubricas estão zeradas. A seleção precisa respeitar essa distinção. app/ponto/services/dia_pago.py:987-991.
3. Na fatia 13, observar as isenções vigentes de desligado e isento. app/folha/export.py:1447-1461.
4. O pareamento efetivo depende das atas, células, vínculos e demais batidas. Os resultados reais dos dois casos e os números de produção permanecem [nao verificado]. app/ponto/calculador/dia_e_pares.py:17-38.

## 01/01 11:50 · sessao 9bc6337b6004 · AEJ-GERADOR · leitura · origem=Code

RESUMO: cabe | perguntas de lei 0 | proximo: construtor | onde: app/api/views_core.py:397

O aval colado autoriza expressamente esta fatia, emenda o corte anterior e preserva a L-025 e a L-030. Não encontrei divergência de lei. `app/docs/CORTES.md:4950-4972`, `app/docs/LEIS.md:76-78`, `CLAUDE.md:124-125`.

**1. As três portas**

- Core: inserir após a linha 396, antes da primeira recusa em 406. Pessoa `colab`, tipo `request.data.get('tipo')`, hora `timestamp_dispositivo`, canal derivado de `device_id`. `app/api/views_core.py:394-424,511-513`.
- UI: inserir após 417, antes de 427. Mesmos campos. `app/api/views.py:415-445,532-534`.
- Navegador: inserir após 270, antes da triagem em 282, condicionado a POST, colaborador identificado e tipo E/S. Usar `request.POST`. `app/ponto/views.py:265-295`.
- Reutilizar `canal_da_batida`: device_id presente = apk, ausente = pwa. Guardar também a identificação da porta. `app/ponto/registro_batida.py:83-91`.
- Caddy direciona `/api/ponto/bater/` para core. A UI também registra a rota. `Caddyfile:8-10`, `app/config/urls_core.py:6`, `app/api/urls_core.py:14`, `app/config/urls.py:39`, `app/api/urls.py:67`. Operação efetiva em produção [nao verificado].
- Antes das portas há autenticação JWT/session, login obrigatório, CSRF, senha provisória, onboarding e gate de plataforma no navegador. Token inválido, expirado ou revogado também pode impedir a chegada. `app/config/settings/base.py:33-64`, `app/api/credencial.py:189-260`, `app/core/middleware.py:11-26,268-330`, `app/ponto/views.py:263-266`.
- Nenhum throttle configurado nas portas examinadas. `app/config/settings/base.py:33-45`, `app/core/service_class.py:16-25,69-72`.
- Cuidado com payload malformado. Antecipar `request.data` pode antecipar erro de parsing sobre o 403 vigente. Preservar a exceção para o ponto original de leitura. `app/api/views_core.py:406-424`, `app/api/views.py:427-445`. Implementação [nao verificado].

**2. Transação**

- As três portas estão sem `ATOMIC_REQUESTS` e sem atomic externo. O atomic do navegador em 308 protege o chamado posterior. `app/config/settings/saas.py:83-95`, `app/ponto/views.py:308`, `app/ponto/tests/test_anexo_nao_sobrevive_a_linha_que_nao_nasceu.py:147`.
- Gravar imediatamente em autocommit, antes dos juízes. O 403 ou erro posterior preservará a linha. Usar atomic local ao INSERT, com o `except` fora do bloco, para isolar falha SQL. Nunca envolver toda a visão.
- Custo estimado de um INSERT, até três comandos incluindo abertura e fechamento da transação. Medição [nao verificado]. Precedente de isolamento em `app/ponto/signals.py:101-106`.

**3. Mesmo toque**

- PWA guarda ISO no IndexedDB e retransmite exatamente o campo armazenado. O service worker deixa o POST passar. `app/static/pwa.js:108-121,152-169`, `app/static/sw.js:35-37`.
- APK usa epoch em ms no caso documentado. O formato de retransmissão nativo [nao verificado]. `app/api/hora_do_aparelho.py:3-4,27-32`.
- Proposta: preservar texto cru e guardar auxiliar `hora_lida`, pela função pura existente. Usar instante UTC como chave quando interpretável, texto cru como fallback quando ilegível. `app/api/hora_do_aparelho.py:72-122`.
- UNIQUE parcial em `(colaborador_id, tipo, chave_hora)` quando chave não nula. Chave de tamanho fixo derivada desses valores evita limite do índice sobre texto arbitrário. Sem hora, NULL. `bulk_create(ignore_conflicts=True)` faz INSERT concorrente sem consulta prévia nem erro esperado de duplicata. Proposta [nao verificado].

**4. Navegador**

- `confirmar=sim` distingue a confirmação. Já existe `confirmacao_pendente` na sessão, consumida pelo ramo quente. `app/templates/ponto/triagem/turno_confirmar.html:10-11`, `app/ponto/views.py:295,337-351`, `app/ponto/services/triagem_batida.py:515-527`.
- Proposta: gerar UUID do toque antes da primeira captura e conservar UUID e dados originais nessa pendência. A confirmação vinculada reutiliza o UUID, inclusive se a primeira gravação falhou. Confirmação solta conta como chegada nova [nao verificado].
- Formulário online não envia hora do aparelho. Se perder a resposta, a fila cria ISO novo e retransmite pela API. É a duplicação expressamente adiada para parte 3. `app/templates/ponto/bater_ponto_v2.html:104-109,389-410`, `app/static/pwa.js:115,163`.

**5. Nunca muda**

- Molde pronto: função PL/pgSQL com `BEFORE UPDATE OR DELETE FOR EACH ROW`, `RAISE EXCEPTION` e reversão da migration. `app/colaboradores/migrations/0061_contas_e_setores.py:100-119,150-155,286`.
- Usar gatilho incondicional. TRUNCATE da TransactionTestCase não dispara esse gatilho de linha [nao verificado por execução].
- Modelo em `ponto/models.py`, migration 0084 após 0083. `ponto` pertence a TENANT_APPS, portanto nasce nos schemas de clientes. `app/config/settings/saas.py:34-53,83-95`.
- IDs escalares de colaborador e empresa. PROTECT acrescentaria bloqueio de exclusão e DO_NOTHING com FK conservaria a restrição do banco. Hoje Batida já protege o colaborador. `app/ponto/models.py:27`.
- Troca de empresa é permitida. Guardar empresa_id contemporâneo à chegada. `app/colaboradores/views.py:1586,1611-1622`. Exclusão efetiva de colaborador em produção [nao verificado].
- Sombra completa restaura a tabela. Incremental substitui quatro tabelas por DELETE/COPY e deve deixar o livro fora nesta fatia. `bin/sombra.sh:349-362`, `bin/sombra_incremental.sh:32-68`.
- Hora crua inválida pode conter texto pessoal arbitrário. Inventariar e mascarar na sombra por reconstrução sanitizada da tabela, preservando quantidade de linhas e gatilho. A máscara atual usa UPDATE e a completude rejeita tabela vazia. `bin/sombra_mascara_pessoal.py:13-58`, `bin/sombra.sh:434-451`.
- Política publicada prevê cinco anos de guarda dos registros de jornada. Expurgo posterior do livro [nao verificado]. `app/templates/core/exclusao_dados.html:51-62`.

**6. Erro engolido**

Novo `app/ponto/livro_marcacao.py`, escritor único, com dependências de model, timezone, leitura da hora e canal. Importação nas três visões sem importação reversa [nao verificado]. Chamar `registrar_engolido('ponto.livro_marcacao', 'gravar', exc, colaborador_id=...)`. `app/core/observ.py:73-91`.

**7. Contagens do vigia**

- Chamar contador após a medição existente, antes do carimbo. `app/chamados/management/commands/vigiar_fio_morto.py:183-207,289-307`.
- `censo['batida_sem_toque'] = inteiro`, `esperado['batida_sem_toque'] = 0`. O ESTADO compara automaticamente valores e publica divergências na próxima geração matinal. `bin/fio_estado.py:121-126,191-194`, `bin/gerar_estado.py:237-243`.
- Marco técnico pela data `applied` da migration, inclusive livro vazio. A primeira linha esconderia falhas iniciais. Precedente `app/chamados/models.py:5114-5120`. Intervalo real migration/ativação [nao verificado].
- Ontem civil por `Batida.criado_em`, canal preenchido. Procurar mesma pessoa por `hora_lida = timestamp_dispositivo` ou chegada anterior próxima, inclusive livro de dia anterior. Ignorar tipo e hora efetiva corrigidos. `app/ponto/models.py:50-84`, `app/api/views_core.py:674`.
- Proposta de proximidade de cinco minutos, usando índices e matching em lote. Confirmação web muito tardia pode ultrapassar essa janela. `app/ponto/services/triagem_batida.py:686,721-733`. Precisão dessa associação [nao verificado].
- Admin somente leitura e importador desativado. Criador com canal fora das portas encontrado é ensaio exclusivo da sombra, com rollback. `app/ponto/admin.py:11-15`, `app/ponto/views.py:62-75`, `app/ponto/management/commands/medir_p95_juiz_unico.py:26-32,88-98`.
- Segunda contagem em `censo`, sem `esperado`. Associar cada Batida a um toque candidato, e contar sobras. Em lote, indicar duplicata provável, oposta próxima, férias, desligado ou situação inválida atual. Motivo histórico incerto fica indeterminado. `app/colaboradores/services/desligamento.py:29-42`, `app/api/views_core.py:406-418,533-550`, `app/ponto/registro_batida.py:124-157`.
- Após sete dias civis completos, publicar acumulado no carimbo para o AVISO da sessão no RELATO. Manter grupos de alarme atuais. `app/docs/RELATO.md:4-10`, `app/chamados/management/commands/vigiar_fio_morto.py:85-113`.

**8. Selos e testes** [nao verificado]

- `bin/sombra_regras_pessoais.py:193-198` e `bin/sombra_selo_pessoal.py:24-36`. Inventariar o texto cru e provar sanitização.
- `app/core/tests/test_fio_mudo_placar.py:81-150,251-295`. Dublar contador, testar zero silencioso e informativo sem esperado.
- `app/chamados/tests/test_o261_vigia_fio.py:950-995`. Acrescentar chaves às igualdades integrais.
- `app/chamados/tests/test_e4a2_c5_memoria.py:125-136`. Incluir dublê do leitor novo.
- `app/core/portas.py:40-42,108-115`. Inscrever modelo e escritor único. Cobrir no `app/ponto/tests/test_chokepoint_batida_gate.py:27-45,72-74`.
- `app/core/tests/test_selo_diagrama_do_codigo.py:44-60`. Regenerar MAPA/diagrama. CLASSIFICAR só se mudar o inventário de leitores, `app/core/tests/test_medida_turno_do_par.py:646-648`.
- Contrato geral de índices DB [nao verificado]. Molde de teste de índices parciais em `app/chamados/tests/test_e1_v5_familia.py:98`.
- `app/core/tests/test_selo_performance.py:104,365-371`, `app/api/tests/test_f2_teto_consultas_app.py:48-61` e `app/ponto/tests/test_selo_chokepoint_escrita.py:110-111,344-355` medem outros caminhos. Acrescentar teto próprio dos POSTs de +3 consultas.
- `bin/atomicidade_da_porta.py:58-76` fiscaliza select_for_update. A inserção proposta dispensa essa trava.
- `app/colaboradores/tests/test_uniformes_pessoa.py:273-285` restaura migration fixa. Conferir dependências e restaurar folhas atuais se necessário [nao verificado].

**9. Casos de aceite**

- Férias → livro 1, batida 0, 403. `app/api/views_core.py:411-413`.
- Desligado → livro 1, batida 0, 403. `app/api/views_core.py:406-410`.
- Situação inválida → livro 1, batida 0, 403. `app/api/views_core.py:414-416`.
- Repetido de mesmo tipo, hora distinta em cinco minutos → livro 2, batida 1, `ja_registrada`. `app/api/views_core.py:533-550`.
- Oposto colado efetivamente julgado → livro 2, batida 1, `ignorada_intervalo`. `app/ponto/registro_batida.py:221-228`.
- Reenvio idêntico → livro 1, batida e resposta pelo comportamento vigente. `app/ponto/registro_batida.py:189-204`.
- Duas chegadas sem hora → livro 2, batida conforme dedup vigente. `app/api/views_core.py:511-550`.
- Tipo inválido, colaborador ativo → livro 0, batida 0, 400. `app/api/views_core.py:430-431`.
- Turno aberto com confirmação → livro 1 na primeira chegada, batida julgada na confirmação. `app/ponto/views.py:337-375`.
- Livro quebrado → batida e resposta vigentes, erro registrado. `app/core/observ.py:73-91`.
- UPDATE e DELETE → banco recusa e linha permanece. Molde `app/colaboradores/migrations/0061_contas_e_setores.py:100-119`.
- Dois pedidos simultâneos com mesma chave → livro 1. A corrida preexistente da Batida permanece fora desta fatia. `app/ponto/registro_batida.py:189-232`.

**10. Cabe no teto?**

Produto estimado [nao verificado].

- Models 22, migration 35, escritor 29, API core 8, API UI 8, navegador 14.
- Leitor do vigia 50, command 10, regras da sombra 4, máscara 12, portas 2, mapa/diagrama 4.
- **Total 198/200.**

Testes estimados [nao verificado]. [nao verificado]

- API 72, navegador 35, banco/concorrência 78, vigia 65, adequações dos selos e sombra 50, teto de consultas 15.
- **Total 315/320.**

Se ultrapassar, cortar primeiro detalhamento de motivos inferidos do vigia, conservando o total e os motivos inequívocos. Se ainda exceder, aplicar o teto do aval e emitir AVISO. Nenhuma medição de consultas, latência ou execução de teste foi realizada [nao verificado]. [nao verificado]

_2922 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
