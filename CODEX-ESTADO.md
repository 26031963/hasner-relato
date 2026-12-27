# CODEX-ESTADO

> Ultima resposta processada: **27/12/2026 11:55** · publicado em **27/12/2026 11:57** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 27/12 11:55 · sessao f8e056c8e15d · RECUSA-DO-ADMIN-DIZ-O-QUE-FAZER · construtor · origem=Code

RESUMO: verde | proximo: Code certificar os REDs e mutantes, seguido do opus verificador | onde: app/ponto/tests/test_recusa_diz_o_que_fazer.py:105

### Decisões

- D-1. Restauradas as chamadas e a resposta original do copiloto. `app/core/views_ia.py:959,1021`
- D-2. Restaurada integralmente `checar_ausencia`. `app/ponto/services/checar_ausencia.py:15,38`
- D-3. Formatação administrativa condicionada a `motivo is not None`. `app/ponto/services/veredito_celula.py:631`
- D-4. Retirado o parâmetro órfão do formatador. Preservados os atributos da exceção. `app/ponto/services/ausencia.py:72-85`
- D-5. Três REDs independentes cobram as frases antigas do copiloto, incluindo o veto surgido após uma prévia aceita. `app/ponto/tests/test_recusa_diz_o_que_fazer.py:105-139`

### Diff

| Arquivo | Inserções | Retiradas |
|---|---:|---:|
| app/core/views_ia.py | 2 | 4 |
| app/ponto/services/ausencia.py | 2 | 5 |
| app/ponto/services/checar_ausencia.py | 2 | 4 |
| app/ponto/services/veredito_celula.py | 1 | 1 |
| **Produto** | **7** | **14** |
| app/ponto/tests/test_recusa_diz_o_que_fazer.py | 32 | 5 |

Produto: **21/21 linhas**. Testes: **37/60 linhas**. `git diff --check` e leitura sintática por `ast.parse` passaram nos arquivos alterados. [nao verificado]

### RED-CERTO — defeitos a plantar

**D-1 — Confirmação**

`app/core/views_ia.py:1019-1021`

Trecho corrigido:

```python
transaction.set_rollback(True)
return JsonResponse({'resposta': 'Nao lancou: %s' % e, 'motivo': 'intake_recusado'})
```

Mutante:

```python
msg = mensagem_recusa_admin(e, request.user)
transaction.set_rollback(True)
return JsonResponse({'resposta': 'Nao lancou: %s' % msg, 'motivo': 'intake_recusado'})
```

Restaurar também o import de `mensagem_recusa_admin` no topo. A cobrança literal da confirmação deve cair. `app/ponto/tests/test_recusa_diz_o_que_fazer.py:123-125`

**D-2 — Prévia**

`app/ponto/services/checar_ausencia.py:38`

Trecho corrigido:

```python
erros.append('ja existe %s em %s.' % (conflito.get_tipo_display(), conflito.data.strftime('%d/%m/%Y')))
```

Mutante:

```python
erros.append(mensagem_recusa_admin(None, usuario, ausencia=conflito))
```

Restaurar conjuntamente os encaixes necessários do mutante:

- Import de `mensagem_recusa_admin` e assinatura `def checar_ausencia(colaborador, tipo, data, dias_corridos=1, *, usuario=None):`. `app/ponto/services/checar_ausencia.py:10,15`
- Chamada `v = checar_ausencia(colab, lidos['tipo'], lidos['data'], dias, usuario=request.user)`. `app/core/views_ia.py:959`
- Assinatura `def mensagem_recusa_admin(erro, usuario, *, ausencia=None):` e atribuição `a = ausencia or getattr(erro, 'ausencia', None)`. `app/ponto/services/ausencia.py:79-80`

A cobrança literal da prévia deve cair pela mensagem enriquecida. `app/ponto/tests/test_recusa_diz_o_que_fazer.py:111-112`

**D-3 — Declaração de falta**

`app/ponto/services/veredito_celula.py:631`

Trecho corrigido:

```python
erros.append('ausencia: %s' % (mensagem_recusa_admin(e, autor) if motivo is not None else e))
```

Mutante:

```python
erros.append('ausencia: %s' % mensagem_recusa_admin(e, autor))
```

A cobrança literal da declaração deve cair. O teste simula a checagem inicial que ainda não viu o conflito e exercita a recusa real da escrita. `app/ponto/tests/test_recusa_diz_o_que_fazer.py:129-139`

### Caso de origem e leitores

- Caso nominal #5209 × #5210, em 28/10. Os fatos do veto e a orientação continuam vindo do formatador administrativo. `app/docs/CORTES.md:688`, `app/ponto/services/ausencia.py:89-104`
- DP — lançar, reverter rejeição, aprovar e editar. `app/ponto/views.py:2605,2768,2855,3048`
- Resolver — POST entrega `motivo`, inclusive vazio. `app/ponto/views.py:3634-3637`
- Declaração interna — omite `motivo` e transporta a recusa até o copiloto. `app/ponto/services/declarar_dia.py:243-248,277-279`, `app/core/views_ia.py:796-807`
- Outro leitor de `checar_ausencia` conserva a chamada de quatro argumentos. `app/ponto/tests/test_bo_atestado_range_absolve_tudo.py:142`
- REDs administrativos preservados no diff. `app/ponto/tests/test_recusa_diz_o_que_fazer.py:46-103`, `app/ponto/tests/test_veredito_view.py:61-79`

**Pendências:** execução dos REDs na BASE, queda dos mutantes, suíte, certificação pelo opus e reprodução do caso em produção [nao verificado]. [nao verificado]

LEI-AKITA: origem=app/ponto/services/ausencia.py:668-674 | testemunha=app/ponto/precedencia.py:170 | juizes novos=0 | padrao=Single Source of Truth.

## 27/12 11:55 · sessao 23bf71e5842c · ESMERIL-DA-FABRICA · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 4 | proximo: seguir a fila | onde: app/docs/CORTES.md:2530
ITENS: 1 verde | 2 verde | 3 verde | 4 verde [nao verificado]

**DIVERGENCIA**
- Nenhuma regra viva contrariada sem autorização expressa. O corte Ronald vale como ordem nos seus limites (CLAUDE.md:212-214).

**OBSERVACAO**
1. O item (1) preserva os pré-requisitos da Lista e da Folha. A proteção das vagas respeita «PROIBIDO [...] tirar vaga de obra em voo» (.claude/skills/fila-e-dossie/SKILL.md:39).
2. A parte A da Folha fica livre somente da espera pelo registro, conforme emenda expressa. O rito de mão única permanece inteiro, incluindo volta, verificador, suíte, bateria, mutantes, leitura final e pouso (app/docs/CORTES.md:2224,2530; CLAUDE.md:150-154; .claude/skills/suite-e-pistas/SKILL.md:21-24).
3. O item (2) mantém o pouso próprio do instrumento e a exceção autorizada de ordem (app/docs/LEIS.md:133; app/docs/CORTES.md:2305-2308).
4. Os textos são conciliáveis. O x_4 substitui expressamente os itens (3), (4) e o Pronto. Bateria já rodando termina e pousa, conforme x_1; o desarme fica restrito ao que está armado e ainda não iniciou (x_1_aval.txt:5; x_4_corte_que_emenda.txt:5,8).

**NAO VERIFICADO**
- Incorporação dos cortes 1135 e 1155 aos documentos da cópia. [nao verificado]
- Estado atual das duas obras, ensaio, VM e cumprimento dos 16 selos. [nao verificado]

## 27/12 11:53 · sessao e3ad96fb2c3a · ESMERIL-DA-FABRICA · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 7 | proximo: cumprir o aval | onde: app/docs/CORTES.md:2422
ITENS: 1 verde | 2 verde | 3 verde | 4 verde | proibido verde | pronto verde [nao verificado]

**DIVERGENCIA**

Nenhuma identificada nas regras conferidas. O corte Ronald vale como ordem nos seus limites literais (CLAUDE.md:212-218).

**OBSERVACAO**

1. Item (1) — O PAREI estaciona somente a ESMERIL (CLAUDE.md:191). A hora sem bateria nova está expressamente autorizada; as vagas Codex e demais despachos continuam pelas regras vigentes (.claude/skills/fila-e-dossie/SKILL.md:16-24). Marcar `RESPONDIDA por` quando vier o sim.
2. Item (2) — As condições de abertura e o desarme temporário estão expressamente autorizados (x_1_aval.txt:5). A ESPERA UNICA continua valendo, inclusive durante a janela, sem espera por alvo exclusivo (CLAUDE.md:302-317). Reconferir a VM após pausar a ACORDA evita largada concorrente (bin/pausar.sh:34-40).
3. Item (3) — A pausa exige quem, motivo e condição de saída (app/docs/LEIS.md:108). O aval fornece a saída: fechamento por qualquer motivo, limitado a três horas (x_1_aval.txt:6). A trilha decorre do comando, com `PAUSOU` e `SOLTOU` em `logs/pausas.log` (bin/pausar.sh:16,63,90). Usar `--soltar` no encerramento.
   A L-062 exige prazo, tripwire e item de fila (app/docs/LEIS.md:98). Há obra registrada no BACKLOG:3026, prazo expresso e selo da pausa em bin/tests/test_acorda.sh:501-511. A fiscalização do prazo cabe à sessão.
4. Item (4) — Subir comando e motivo da recusa é compatível com o precedente do K1 (app/docs/CORTES.md:1691). A ordem específica das 11:03 está [nao verificado].
5. Proibido — A retirada do lançador está expressamente autorizada. Bateria e leitura final da própria obra podem rodar: o item (2) as manda executar e o item (3) restringe outras obras (x_1_aval.txt:5-9). Permanecem exigíveis a regra do teto de host, APROVA-DIFF e pouso próprio (app/docs/CORTES.md:2304-2308).
6. Pronto — Compatível com a semana de uma porta. Registrar também o r.rc do pouso e dia e hora de início da semana, pelas exigências herdadas (app/docs/CORTES.md:2309). Vermelho próprio encerra com motivo (app/docs/CORTES.md:2422).
7. Outros cortes — Nenhuma emenda adicional necessária identificada.
   - A espera da Folha em CONSTROI-ENQUANTO-ESPERA está expressamente retirada pelo x_2_depois_de_folha_e_resolver.txt:4 (app/docs/CORTES.md:2530).
   - A precedência da GAVETA está coberta pela nova condição de abertura (app/docs/CORTES.md:2346).
   - GRADE-DA-MADRUGADA continua proibida dentro da janela (app/docs/CORTES.md:2412).
   - O orquestrador continua condicionado ao pouso do registro; sua reserva é de outra natureza (app/docs/CORTES.md:2235-2236).

**NAO VERIFICADO**

- Os dois cortes de 27/12 às 11:35 e 11:55 foram conferidos pelos anexos fornecidos; seus registros na cópia não foram localizados. [nao verificado]
- Falhas do lançador, estado atual da VM, ensaio, selos, TXT e pousos efetivamente realizados. [nao verificado]

## 27/12 11:53 · sessao bebb57c91196 · - · - · origem=Ronald (tmux)

RESUMO: vermelho | divergencias 2 | observacoes 4 | proximo: corrigir e reconferir antes de armar | onde: x_5_lancador_uma_vez.txt:17-26
ITENS: 1 verde | 2 vermelho | 3 vermelho | 4 verde [nao verificado]

**DIVERGENCIA**

1. **Ponto 1 de x_4 — ainda vivo na precedência.** O aval manda a bateria que «só estiver pronta» esperar. Um lançador anteriormente armado, ainda esperando, impede a janela e pode largar sua bateria depois de cumprido o item (1). A menor correção é desarmar os lançadores de produto que ainda não iniciaram a bateria, preservando os já iniciados e seus pousos. x_1_aval.txt:5-6; x_5_lancador_uma_vez.txt:17-20; x_7_travas_da_bateria.txt:24-30.
2. **Ponto 4 de x_4 — parcialmente resolvido.** O ensaio é reconferido e a hora vem por último. Ainda existe intervalo até gravar a abertura. A sombra pode perder o verde nesse intervalo. A suite também pode largar depois das 20:30, pois a montagem ocorre após a guarda. Menor correção: efetivar a abertura junto da largada da suite, com o ensaio protegido e a hora conferida nesse ato. x_5_lancador_uma_vez.txt:19,25-34; bin/sombra.sh:429-431,545-568; app/docs/CORTES.md:2305.

**OBSERVACAO**

1. **Ponto 2 de x_4:** a corrida permanece no mecanismo. Dois reservadores podem passar por `reservada` e o segundo apagar a reserva do primeiro antes do `set -C`. A conduta de tentativas sucessivas evita esse cenário. x_5_lancador_uma_vez.txt:21-23.
2. **Ponto 3 de x_4: resolvido.** A reserva deixou de acompanhar a espera pelas duas obras. x_5_lancador_uma_vez.txt:18-23.
3. **Ponto 5 de x_4: resolvido pela conduta informada.** A sessão deve aguardar o pouso devido mesmo no intervalo sem processo vivo. x_1_aval.txt:5; x_5_lancador_uma_vez.txt:17-19. [nao verificado]
4. Ainda existe espera indefinida pelo recibo dos selos, anterior à reserva. Contraria a descrição de tentativa única, sem contrariar diretamente o aval. x_5_lancador_uma_vez.txt:7.

**NAO VERIFICADO**

- Abertura com obra ainda contando: recusada para registros corretos de `item1.txt`. A correspondência desses registros com o estado real permanece [nao verificado]. x_5_lancador_uma_vez.txt:10-13.
- Abertura sobre produto: recusada para os processos reconhecidos pela expressão de busca. Os argumentos dos lançadores reais permanecem [nao verificado]. x_5_lancador_uma_vez.txt:17-19.
- Atualização do PROXIMO, cadeia reg9, encerramento da janela e cumprimento efetivo do Pronto. [nao verificado]

## 27/12 11:52 · sessao 8d827b2a9ae9 · SMOKE-NAVEGADOR-NAO-FECHA-SALDO · construtor · origem=Code

RESUMO: verde | proximo: Code conferir RED-CERTO, mutantes e suite | onde: app/core/tests/test_smoke_resolver_portas.py:138

**Decisões executadas**

- D-1. `self.addCleanup(invalidar_cache)` registrado antes da criação do tipo. `app/ponto/tests/test_o10d_troca_na_tela.py:285`
- D-2. Ambas as classes limpam o cache em cada `setUp`, preservando suas asserções. `app/ponto/tests/test_catalogo_ausencias.py:30` e `:51`
- D-3. Limite de 1,5 s, com comentário sobre o filho de 2,5 s. `app/core/tests/test_smoke_feriado_chromium_encerramento.py:180`
- D-4. Folga de abertura de 30 s, orçamento da página de 18 s e asserção incluindo os 4 s de observação. `app/core/tests/test_smoke_resolver_portas.py:83`, `:109` e `:138`
- D-5. Nenhuma espera adicional introduzida. `app/core/tests/smoke_processo.py:66` e `app/core/tests/test_smoke_resolver_portas.py:109`. Duração real [nao verificado].

**Mutantes para o Code**

R-1. Retirar conjuntamente as três limpezas.

```diff
-        self.addCleanup(invalidar_cache)
         TipoAusencia.objects.create(codigo='troca_de_plantao', nome='Troca de plantão', efeito='abona')
```

`app/ponto/tests/test_o10d_troca_na_tela.py:285`

Retirar de ambas as classes:

```diff
-    def setUp(self):
-        CAT.invalidar_cache()
```

`app/ponto/tests/test_catalogo_ausencias.py:30` e `:51`

Executar `Recusas.test_R02` seguido do catálogo, no mesmo processo. Os três RED esperados são os testes das linhas `:42`, `:54` e `:62` do catálogo. Reprodução [nao verificado]. [nao verificado]

R-2. Plantar em `app/core/tests/smoke_processo.py:49`:

```diff
-    alarme = Timer(limite_s, encerra_grupo)
+    alarme = Timer(limite_s, expirou.set)
```

O alarme registra a expiração sem matar o filho durante a saída do contexto. Selo esperado: `test_prazo_cobre_saida_do_contexto_quando_entrada_falha`, na asserção de 1,5 s. `app/core/tests/test_smoke_feriado_chromium_encerramento.py:181`. RED [nao verificado].

R-3. Plantar em `app/core/tests/test_smoke_resolver_portas.py:82`:

```diff
-FOLGA_VEREDITO_S = 10
+FOLGA_VEREDITO_S = 0
```

O tempo da página mais a observação alcançaria pelo menos 22 s. Selo esperado: `test_etapa_sem_fim_devolve_prazo_da_etapa_antes_da_porta`, na nova asserção da linha `:138`. RED [nao verificado].

**Conferência**

- Diff de 4 arquivos de teste, 13 inserções e 2 remoções. Total de 15 linhas alteradas, dentro do teto de 45. [nao verificado]
- `git diff --check` passou. [nao verificado]
- Suite, execução dos mutantes e abertura retardada em 12 s [nao verificado]. Certificação pendente pelo Code e opus. [nao verificado]

LEI-AKITA: origem=app/ponto/tests/test_o10d_troca_na_tela.py:285 + app/core/tests/test_smoke_feriado_chromium_encerramento.py:181 + app/core/tests/test_smoke_resolver_portas.py:109, testemunha=app/ponto/catalogo/ausencias.py:263 + app/core/tests/smoke_processo.py:49 + app/core/tests/test_smoke_chromium.py:146, RED=R-1/R-2/R-3 [nao verificado], quem-mais-le=app/ponto/tests/test_catalogo_ausencias.py:23 e :48 + app/core/tests/test_smoke_resolver_portas.py:187, juizes novos=0, padrao=n/a (instrumento)

## 27/12 11:52 · sessao e113b45f7174 · GESTAO-DE-CAMPO-PAGINA-UNICA-F2 · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED-CERTO, mutantes, recorte e suite | onde: app/templates/core/partials/_supervisores_script.html:514

Construção entregue na cópia indicada, sobre `45d8f85dda2345073afcaaf95041f1156019f21a`.

**Diff: 1.346 linhas, das quais 695 de testes.** Dentro do apetite de aproximadamente 1.550 linhas, com até 720 de testes. [nao verificado]

O verde refere-se à construção e à conferência estática. A certificação funcional permanece com o Code e o opus verificador. [nao verificado]

## 1. Decisões implementadas

| Decisão | Implementação |
|---|---|
| D-1 | Leitura GET da gaveta completa e molde compartilhado. `app/core/views_painel_campo.py:154` |
| D-2 | Dois quadros, destinatário condicionado, Dar e Tirar. `app/templates/core/partials/_supervisores_quadros.html:27,56,67` |
| D-3 | Controlador da gaveta, prévia, seleção, gravação e retorno. `app/templates/core/partials/_supervisores_script.html:514` |
| D-4 | Provas de navegador, regressões e lápide. `app/core/tests/test_smoke_supervisao_campo.py:870`, `app/docs/LAPIDES.md:1064` |
| D-5 | Uma única construção na mesma cópia, HEAD preservado. |
| D-6 | Sessão, GET, `never_cache`, `gerir_usuarios`, 403 e 404. `app/core/views_painel_campo.py:151` |
| D-7 | Fotografia pelos leitores existentes e acumulador compartilhado. `app/core/views_painel_campo.py:157`, `app/templates/core/partials/_supervisores_script.html:20` |
| D-8 | POST com donos vistos, conta vista na exclusão e ato original. `app/templates/core/partials/_supervisores_script.html:352,356,625` |
| D-9 | Volta ao supervisor com releitura e consumo da atualização pendente. `app/templates/colaboradores/partials/_gaveta_posto_script.html:13` |
| D-10 | Troca parcial do dia a dia. `app/templates/core/partials/_supervisores_script.html:703` |
| D-11 | Identidade da abertura e série da releitura. `app/templates/core/partials/_supervisores_script.html:510,580,680` |
| D-12 | Censo e retirada dos ramos do terceiro quadro. `app/docs/LAPIDES.md:1064` |
| D-13 | Endereços, duas cascas, diálogo e Histórico preservados. `app/core/tests/test_smoke_painel_campo.py:128`, `app/core/tests/test_smoke_supervisao_campo.py:663` |
| D-14 | Foco na abertura, retorno do posto e fechamento. `app/templates/core/partials/_supervisores_script.html:556,733` |
| D-15 | Motivo proveniente de `supervisores`, pelo juiz existente. `app/core/views_painel_campo.py:158`, `app/core/views_supervisao_campo.py:89` |
| D-16 | Lista de supervisores e controlador compartilhado do posto preservados. `app/core/views_supervisao_campo.py:134`, `app/templates/colaboradores/postos.html:61` |
| D-17 | Recusa dentro da gaveta, nomes alterados e reconciliação das marcas. `app/templates/core/partials/_supervisores_script.html:126,156` |
| D-18 | Lápide registrada. `app/docs/LAPIDES.md:1064` |
| D-19 | Identidade da abertura substitui `aberta`. `app/templates/colaboradores/partials/_gaveta_posto_script.html:10` |
| D-20 | Gravação encerrada fora de cena dispara atualização. `app/templates/colaboradores/partials/_gaveta_posto_script.html:188,267` |
| D-21 | Guarda da busca antes do pedido e na resposta. `app/templates/colaboradores/partials/_gaveta_posto_script.html:90` |
| D-22 | Releitura usa valores submetidos e conserva o formulário vivo. `app/templates/core/partials/_supervisores_script.html:680,722` |
| D-23 | Falha automática conserva conteúdo e apresenta aviso. `app/templates/core/partials/_supervisores_script.html:695` |
| D-24 | Gaveta genérica da casa preservada. `app/templates/core/_drawer_generico.html:12` |

## 2. Matriz de estados e provas

Referências de testes abreviadas nesta tabela: [nao verificado]

- **S** = `app/core/tests/test_smoke_supervisao_campo.py`
- **P** = `app/core/tests/test_smoke_gaveta_do_posto.py`
- **T** = `app/core/tests/test_supervisao_campo.py`

| Estado ou ação | Prova escrita |
|---|---|
| Abrir pelo nome | S:870 |
| Abrir pela última atividade | `app/core/tests/test_smoke_painel_campo.py:128` |
| Abrir pelo supervisor de um posto | Molde e controlador em `app/templates/core/partials/_supervisores_moldes_postos.html:4` e `_supervisores_script.html:385`. Prova específica do clique [nao verificado] |
| Marcar e desmarcar posto | S:848 |
| Marcar praça e projetar carga | S:870 |
| Trocar Sem supervisor/De outro | S:1241 |
| Buscar e conservar somente marcas visíveis | S:1192,1622 |
| Dar e reler carga | S:870 |
| Tirar e desfazer | S:1241 |
| Recusa 409 e conservação das marcas válidas | S:1192 |
| Trocar dia sem perder prévia e marcas | S:1192 |
| Ir ao posto | S:870 |
| Pôr gente e conservar Voltar | S:1563 |
| Tirar gente e conservar Voltar | S:1593 |
| Voltar com releitura e foco no posto | S:870,1563,1593 |
| Excluir, cancelar, confirmar e restaurar foco | S:777,1542 |
| Fechar durante a carga | S:1140 |
| Abrir B e liberar resposta de A | S:1140,1160 |
| Fechar durante POST | P:280, S:1039 |
| Histórico com digitação em curso | S:1279 |
| Falha de releitura do Histórico | S:1279 |

## 3. RED-CERTO

Motivos esperados de RED por leitura do código. Execução de todos os testes e mutantes [nao verificado]. [nao verificado]

| RED | Testemunha e motivo |
|---|---|
| R-1 | S:870. Na BASE, o clique no supervisor não abre a gaveta completa. Prova preparada com entrada efetiva via CDP, nas duas cascas, a 1920, 1366, 412 e 360. |
| R-2 | S:848,1527. Na BASE existem terceiro quadro e escolha prévia do supervisor. |
| R-3 | S:1140,1160. Na BASE falta a abertura completa e sua releitura específica. |
| R-4 | `app/core/tests/test_painel_campo_postos.py:103`, S:870,1192. Na BASE falta a leitura da carga da gaveta e sua prévia. |
| R-5 | S:1241. Na BASE falta Dar/Tirar/Desfazer dentro da gaveta. O selo existente dos escritores permanece em T:570. |
| R-6 | S:1192. Na BASE falta a recusa dentro da gaveta e a reconciliação dos donos. O posto alterado continua em De outro, evitando que o filtro sozinho faça o teste passar. | [nao verificado]
| R-7 | S:1192, `app/core/tests/test_painel_campo.py:709`. Na BASE trocar o dia substitui a gaveta inteira. |
| R-8 | S:1563,1593, P:255. Na BASE falta a volta contextual e a releitura do supervisor. |
| R-9 | S:777,1542. Na BASE o destino alternativo fica no quadro escolhido. |
| R-10 | T:147,212,753. Na BASE inexiste a rota específica com universo, motivo e acesso próprios. |
| R-11 | T:502,740. A nova leitura ainda não existe na BASE. Comparações acrescentadas para postos, colaboradores e supervisores, incluindo consultas HTTP e da view. |
| R-12 | S:1160,1640,1675. Provas de releitura atrasada, falha e duplo clique. A releitura específica do supervisor inexiste na BASE. |
| R-13 | S:663,686,1527. Os endereços são regressões preservadas. A cobrança nova de exatamente dois quadros cai na BASE. |
| R-14 | Regressão existente em `app/ponto/tests/test_o10d_troca_no_navegador.py:232`. Resultado [nao verificado]. |
| R-15 | S:848,1527. Seleção, partição e ações condicionadas. |
| R-16 | S:1192, T:212,593. Donos vistos, recusa integral, marcas e elegibilidade. |
| R-17 | S:870,1160,1192,1542,1563,1675. Identidades, dia parcial, retorno, foco, duplo POST e arraste. |
| R-18 | T:502,740. Igualdade das consultas ao variar o universo e trilha por alteração. |
| R-19 | S:1039, modalidade `direta`. A BASE depende do fechamento para emitir a atualização. |
| R-20 | P:317. Na BASE o temporizador sobrevive à troca direta para uma pessoa. Também cobre resposta já enviada e HTTP 500 atrasado. |
| R-21 | S:1279. Na BASE a releitura submete o texto em digitação e substitui o formulário. A falha destrói o conteúdo anterior. |
| R-22 | S:1039,1279, P:317. Guardas de cena, busca atrasada, filtros submetidos e emissão única. |

## 4. Mutantes a plantar separadamente

Os trechos **antes** correspondem ao código entregue ou ao escritor existente indicado. Os trechos **depois** são mutantes propostos para o Code aplicar individualmente e retirar após a prova.

### R-15 — Terceiro quadro

`app/templates/core/partials/_supervisores_quadros.html:56`

Antes:

```html
<section class="quadro" data-quadro="postos" tabindex="-1" aria-label="Postos">
```

Depois:

```html
<section class="quadro" data-quadro="dele"></section>
<section class="quadro" data-quadro="postos" tabindex="-1" aria-label="Postos">
```

Testemunha: S:1527.

### R-15 — Contar posto já do destinatário

`app/templates/core/partials/_supervisores_script.html:105`

Antes:

```javascript
const marcadosParaDar = () => marcadosDe('postos').filter(posto => posto.dataset.dono !== estado.destinatario);
```

Depois:

```javascript
const marcadosParaDar = () => marcadosDe('postos');
```

Testemunha: S:848, que cobra Dar 1 com dois postos marcados, um já pertencente ao destinatário.

### R-15 — Permitir Dar zero

`app/templates/core/partials/_supervisores_script.html:119`

Antes:

```javascript
dar.hidden = !estado.destinatario || !n;
```

Depois:

```javascript
dar.hidden = !marcados.length;
```

Para que a mutação produza Dar zero em vez de uma exceção na apresentação, substituir também a leitura do nome por `linhaDe(estado.destinatario)?.dataset.nome || ''`.

Testemunha: S:848.

### R-15 — Omitir Tirar

`app/templates/core/partials/_supervisores_script.html:121`

Antes:

```javascript
tirar.hidden = !marcadosParaTirar().length;
```

Depois:

```javascript
tirar.hidden = true;
```

Testemunha: S:848.

### R-16 — Substituir dono visto pelo relido

`app/colaboradores/services/estrutura.py:236`

Antes:

```python
if not eventos and any(donos.get(pk) != visto for pk, visto in vistos.items()):
    raise SupervisaoRecusada(_DONO_MUDOU)
```

Depois:

```python
vistos = {pk: donos.get(pk) for pk in vistos}
if not eventos and any(donos.get(pk) != visto for pk, visto in vistos.items()):
    raise SupervisaoRecusada(_DONO_MUDOU)
```

Testemunhas: T:593, S:1192.

### R-16 — Aceitar lote parcial

Mesmo trecho do escritor.

Depois:

```python
if not eventos:
    destinos = {pk: destino for pk, destino in destinos.items()
                if donos.get(pk) == vistos[pk]}
```

Testemunhas: T:593, S:1192, que exigem 409 para o lote inteiro.

### R-16 — Restaurar marca com dono alterado

`app/templates/core/partials/_supervisores_script.html:129`

Antes:

```javascript
mudaram.forEach(posto => selecao.marcados.delete(posto.dataset.posto));
```

Depois: remover essa linha.

Testemunha: S:1192. Norte passa de Bruno para Dora e continua no recorte De outro. A marca precisa desaparecer pela reconciliação.

### R-16 — Retirar elegibilidade

`app/templates/core/partials/_supervisor_gaveta.html:19`

Antes:

```django
{% if not carga.motivo %}
```

Depois:

```django
{% if carga %}
```

Testemunhas: T:147,212.

### R-17 — Resposta de A sobrescrever B

`app/templates/core/partials/_supervisores_script.html:580`

Antes:

```javascript
if (!emCena(contexto) || pedido !== serieGaveta) return [];
```

Depois:

```javascript
if (pedido !== serieGaveta) return [];
```

Testemunha: S:1160.

### R-17 — Trocar dia apaga a gaveta

`app/templates/core/partials/_supervisores_script.html:707`

Antes:

```javascript
atualizarAtividade(secao, url, false);
```

Depois:

```javascript
abrirDrawer(titulo.textContent, url, 760);
```

Testemunha: S:1192.

### R-17 — Perder Voltar após pôr gente

`app/templates/colaboradores/partials/_gaveta_posto_script.html:164`

Antes:

```javascript
if (atual(raiz)) { clearTimeout(espera); corpo().innerHTML = nova; mostrarVolta(); }
```

Depois:

```javascript
if (atual(raiz)) { clearTimeout(espera); corpo().innerHTML = nova; }
```

Testemunhas: S:1563,1593.

### R-17 — Suprimir releitura do supervisor

`app/templates/core/partials/_supervisores_script.html:630`

Antes:

```javascript
window.abrirPainelPosto(pk, null, {nome: contexto.nome, voltar: () => carregarSupervisor(contexto, pk)});
```

Depois:

```javascript
window.abrirPainelPosto(pk, null, {nome: contexto.nome, voltar: () => titulo.focus()});
```

Testemunhas: S:870,1563.

### R-17 — Suprimir foco de retorno

`app/templates/core/partials/_supervisores_script.html:563`

Antes:

```javascript
(alvo || (atividade && local?.querySelector('[data-atividade-supervisor]')) || titulo).focus();
```

Depois:

```javascript
titulo.focus();
```

Testemunhas: S:870,1563,1593.

### R-17 — Permitir segundo POST

`app/templates/core/partials/_supervisores_script.html:157`

Antes:

```javascript
if (gravando) return;
```

Depois: remover essa linha.

Testemunha: S:1675, com dois cliques e fila de pedidos conferida.

### R-17 — Reintroduzir arraste para tirar

`app/templates/core/partials/_supervisores_script.html:470`

Antes:

```javascript
const linha = alvo.closest('tr[data-supervisor]');
```

Depois:

```javascript
if (quadro.dataset.quadro === 'postos') {
  const postos = arrastado.postos.filter(posto => posto.dataset.dono);
  return postos.length ? {lugar: quadro, faz: () => tirar(postos)} : null;
}
const linha = alvo.closest('tr[data-supervisor]');
```

Testemunhas: S:1542,1622.

### R-18 — Consulta por posto

`app/core/views_painel_campo.py:157`

Antes:

```python
postos = postos_com_equipe()
```

Depois:

```python
postos = postos_com_equipe()
for linha in postos:
    Colaborador.objects.filter(posto=linha['posto']).exists()
```

Testemunha: T:502.

### R-18 — Consulta por supervisor

`app/core/views_painel_campo.py:158`

Antes:

```python
cargas = supervisores(postos, com_equipe=True)
```

Depois:

```python
cargas = supervisores(postos, com_equipe=True)
for carga in cargas:
    Colaborador.objects.filter(pk=carga['dono'].pk).exists()
```

Testemunha: T:502.

### R-22 — Cena dependente do fechamento

`app/templates/colaboradores/partials/_gaveta_posto_script.html:188`

Antes:

```javascript
if (cena !== numeroAberturaDrawer) refazerTabela();
```

Depois:

```javascript
if (document.getElementById('drawer-geral-backdrop').style.display === 'none') refazerTabela();
```

Testemunha: S:1039, modalidade direta.

### R-22 — Temporizador fora de cena

`app/templates/colaboradores/partials/_gaveta_posto_script.html:92`

Antes:

```javascript
if (!emCena() || !gaveta()) return;
```

Depois: remover essa linha.

Testemunha: P:317, modalidade anterior aos 250 ms.

### R-22 — Resposta atrasada da busca

`app/templates/colaboradores/partials/_gaveta_posto_script.html:98`

Antes:

```javascript
if (pedido !== serie || !atual(raiz)) return;
```

Depois:

```javascript
if (pedido !== serie) return;
```

Testemunha: P:317, modalidade `em_voo`.

Mutação independente da falha atrasada, no mesmo arquivo:

Antes:

```javascript
if (pedido === serie && atual(raiz)) lista.textContent = falhou('Erro na busca', erro);
```

Depois:

```javascript
if (pedido === serie) lista.textContent = falhou('Erro na busca', erro);
```

Testemunha: P:317, modalidade `falha`.

### R-22 — Enviar busca em digitação

`app/templates/core/partials/_supervisores_script.html:722`

Antes:

```javascript
Array.from(form.elements).filter(campo => campo.name).forEach(campo => filtros.set(campo.name, campo.defaultValue));
```

Depois:

```javascript
Array.from(form.elements).filter(campo => campo.name).forEach(campo => filtros.set(campo.name, campo.value));
```

Testemunha: S:1279.

### R-22 — Falha automática destrói conteúdo

`app/templates/core/partials/_supervisores_script.html:695`

Antes:

```javascript
avisoAtualizacao(secao, 'A atividade não atualizou: ' + causa(falha));
```

Depois:

```javascript
secao.replaceChildren();
avisoAtualizacao(secao, 'A atividade não atualizou: ' + causa(falha));
```

Testemunha: S:1279.

### R-22 — Emissão duplicada

`app/templates/colaboradores/partials/_gaveta_posto_script.html:270`

Antes:

```javascript
document.dispatchEvent(new CustomEvent('postos:mudaram'));
```

Depois:

```javascript
document.dispatchEvent(new CustomEvent('postos:mudaram'));
document.dispatchEvent(new CustomEvent('postos:mudaram'));
```

Testemunha: S:1039, pela fila exata de pedidos.

## 5. L-111

Lápide registrada em `app/docs/LAPIDES.md:1064`.

> Aval CAMPO-GAVETA-DO-SUPERVISOR-2712-0740, itens 1, 5 e 7. Pela L-111 saem o terceiro quadro `dele`, o estado `escolhido`, `escolhida`, `escolher`, `repartir` e a classe `tr.escolhido`, bem como os destinos de arraste para o quadro próprio e de volta a Postos. O destino alternativo de Excluir passa ao pé da gaveta. O molde de posto/praça é comum. Continuam com chamadores a busca de pessoas, a lista de supervisores e o script da gaveta do posto no cadastro.

Texto para a sessão: **GESTAO-DE-CAMPO-PAGINA-UNICA-F2 — retirada do quadro escolhido e seus ramos exclusivos pela L-111, com lápide 84.**

## 6. Testes adaptados [nao verificado]

- `app/core/tests/test_supervisao_campo.py:128` — partição de três para dois lados e prova da nova leitura.
- `app/core/tests/test_painel_campo_postos.py:103` — igualdade das fotografias da página e da gaveta.
- `app/core/tests/test_painel_campo.py:709` — atividade da gaveta completa, parcial e PDF.
- `app/core/tests/test_smoke_supervisao_campo.py:138` — ações e verificações anteriormente dependentes do quadro escolhido, incluindo arraste, exclusão, busca, seleção, releitura e foco.
- `app/core/tests/test_smoke_painel_campo.py:128` — última atividade abre a gaveta completa, com troca parcial de dia.
- `app/core/tests/test_smoke_gaveta_do_posto.py:280` — atualização imediata após gravação encerrada em outra cena.

A prova de entrada efetiva utiliza o driver Chromium da casa com um adaptador temporário de CDP no teste. `app/core/tests/test_smoke_supervisao_campo.py:115`. Execução desse adaptador [nao verificado].

## 7. Contagem do diff

| Arquivo | Adições | Retiradas |
|---|---:|---:|
| `app/core/urls.py` | 1 | 0 |
| `app/core/views_painel_campo.py` | 22 | 1 |
| `app/templates/core/partials/_supervisores_quadros.html` | 10 | 23 |
| `app/templates/core/partials/_supervisores_linha.html` | 1 | 1 |
| `app/templates/core/partials/_supervisores_moldes_postos.html` | 7 | 0 |
| `app/templates/core/partials/_supervisor_gaveta.html` | 45 | 0 |
| `app/templates/core/partials/_painel_campo_dia.html` | 2 | 2 |
| `app/templates/core/partials/_supervisores_script.html` | 346 | 117 |
| `app/templates/colaboradores/partials/_gaveta_posto_script.html` | 47 | 17 |
| `app/core/tests/test_painel_campo.py` | 12 | 0 |
| `app/core/tests/test_painel_campo_postos.py` | 5 | 0 |
| `app/core/tests/test_supervisao_campo.py` | 52 | 3 |
| `app/core/tests/test_smoke_supervisao_campo.py` | 475 | 87 |
| `app/core/tests/test_smoke_painel_campo.py` | 3 | 3 |
| `app/core/tests/test_smoke_gaveta_do_posto.py` | 49 | 6 |
| `app/docs/LAPIDES.md` | 9 | 0 |
| **Total** | **1.086** | **260** |

## 8. Conferência e pendências

- AST dos oito arquivos Python e sintaxe dos controladores JavaScript conferidas estaticamente.
- `git diff --check` sem apontamentos.
- HEAD conferido na base solicitada.
- REDs, mutantes, Chromium, contagem efetiva de consultas, recorte, regressão de troca de plantão, suíte e produção [nao verificado]. [nao verificado]

O `node` está indisponível nesta cópia. A conferência sintática JavaScript foi realizada no avaliador disponível, sem executar os controladores ou as sondas.

**LEI-AKITA:** origem=app/core/views_supervisao_campo.py:23-98 e app/core/atos_de_gestao.py:599-652, testemunha=app/core/views_painel_campo.py:154 e app/templates/core/partials/_supervisores_script.html:514, RED=R-1 a R-22, quem-mais-le=app/templates/colaboradores/postos.html:61, juizes novos=0, padrao=Single Source of Truth.

## 27/12 11:51 · sessao ba40133255fe · FOLHA-GESTAO-ETAPA-2 · leitura · origem=Code

RESUMO: achado | proximo: reduzir a sincronizacao da busca | onde: app/templates/folha/gestao.html:63
DECISAO: reduzir | lei: CLAUDE.md:230-235,279-281

## 1. Mesma classe

**Sim.**

- x_2, B2: “Curado apenas nos exemplos. Ainda há divergência dos filtros e perda da busca.”
- x_3, B2: “A classe da perda de busca permanece aberta.”

A segunda volta conserva dois escritores capazes de apagar texto digitado depois do pedido. app/templates/folha/gestao.html:63-74.

## 2. O PRINCIPIO

| Critério literal de CLAUDE.md:166-172 | B2 |
|---|---|
| Grava dinheiro errado | [nao verificado] |
| Mexe em competencia exportada | [nao verificado] |
| Corrompe ou mistura dado em silencio | Perde texto transitório, sem corrupção persistente demonstrada. app/templates/folha/gestao.html:63-74 |
| Nao tem volta | Recuperável mediante nova digitação. app/templates/folha/gestao.html:29 |
| Regressao criada pela volta | Sim, a regressão de sincronização registrada em x_2 persiste. app/templates/folha/gestao.html:64-72 |
| Bug provado no caminho da fatia | Sim, há produtor pelos controles reais. app/templates/core/_filtro_campos.html:106-109 |
| Entrega obrigatoria ou PRONTO nao cumpridos | Descumprimento independente do Pronto literal [nao verificado] |

**Bloqueia pela regressão.** A pessoa perde o trecho digitado depois do primeiro pedido, até redigitá-lo. Na resposta saudável vê o texto recuar sem aviso. Na falha recebe aviso de conexão, sem informação específica sobre a perda da digitação. app/templates/folha/gestao.html:63-74; app/templates/core/_dialogo.html:73-76.

No Fechamento de x_6, os lotes substituem linhas da tabela. A busca antiga, hoje escondida, filtra localmente as linhas existentes. A resposta do lote não escreve no campo. A reaplicação automática desse filtro às linhas recém-chegadas [nao verificado]. app/templates/ponto/fechamento.html:167,185-187,281,300-312.

**ENTRADA (2):** alcance declarado de 581 colaboradores, zero minutos, nenhuma competência afetada financeiramente pela parte A. Quantos sofreram B2 [nao verificado]. app/docs/CORTES.md:2212.

**ENTRADA (3):** o aviso existente informa a falha, mas não conserva a digitação. app/templates/core/_dialogo.html:73-76; app/templates/folha/gestao.html:72.

## 3. REDUZIR

**Escolho (a).** Retirar a autoridade da resposta parcial sobre o texto da busca. A busca conserva a digitação, enquanto lista, endereço e chips representam o último recorte confirmado. app/templates/folha/gestao.html:53-74; app/folha/views_gestao.py:175-183.

A opção (b) exigiria registrar o texto de cada pedido e compará-lo também na falha. Acrescentaria coordenação ao mecanismo que originou a classe. CLAUDE.md:179-183; app/templates/folha/gestao.html:41-74.

**Antes** — app/templates/folha/gestao.html:62-65

```javascript
} else {
  campo.defaultValue = valor;
  if (campo.type !== 'search' || campo !== document.activeElement) campo.value = valor;
}
```

**Depois**

```javascript
} else if (campo.type !== 'search') {
  campo.defaultValue = valor;
  campo.value = valor;
}
```

**Antes** — app/templates/folha/gestao.html:72

```javascript
document.getElementById('gestao-form').reset();
```

**Depois**

```javascript
const busca = document.getElementById('fu-q');
busca.defaultValue = busca.value;
document.getElementById('gestao-form').reset();
```

São seis linhas de diff de produto, contando inserções e exclusões. O `reset()` conserva o texto atual da busca como valor de repouso e restaura os demais controles. Funcionamento no navegador [nao verificado].

### Percursos conferidos

| Percurso | Efeito da redução |
|---|---|
| Voltar/avançar | A recarga integral renderiza a busca do endereço. app/templates/folha/gestao.html:7,28; app/templates/core/_filtro_campos.html:107 |
| X do chip ou limpar | O próprio clique esvazia o campo e envia o valor vazio. app/templates/core/_filtro_ativos.html:16-27; app/templates/core/_filtro_universal.html:30-34 |
| Pílula da barra | Navega pelo documento, carregando o recorte canônico. app/folha/retrato_folha.py:960,1088; app/templates/core/_barra_gestao.html:68 |
| Motivo, detalhe e paginação | Os links parciais carregam o recorte confirmado que os produziu. app/folha/views_gestao.py:73-77,99-110; app/templates/folha/_gestao_lista.html:16-17,29-30,58-60 |
| Preferência guardada | Guarda empresa. A busca vem do GET. app/folha/views_retrato.py:164-166,223 |
| Endereço aberto com outro `q` | O documento novo renderiza esse `q`. app/folha/views_gestao.py:158-181; app/templates/core/_filtro_campos.html:107 |

**Perda aceita:** a normalização visual de maiúsculas e espaços e a restauração automática da busca confirmada após falha. app/core/filtro.py:68-87; app/templates/folha/gestao.html:63-72.

Existe divergência residual deliberada. Após falhar uma busca B, o campo conserva B. Um link parcial de detalhe ou página ainda pode trazer o recorte A. A lista e os chips mostram A até novo pedido bem-sucedido ou recarga. A redução preserva B para a pessoa poder reenviá-lo. app/folha/views_gestao.py:99-123; app/templates/core/_filtro_ativos.html:12-18.

Esta é a redução explícita de comportamento dentro do teto, sujeita ao RED. CLAUDE.md:230-235,279-281.

## 4. ENCERRAR

Encerrar sem pouso atende à saída prevista no corte. Perde-se a entrega da parte A, incluindo recolhimento por motivo e pessoa, horas do fechamento, ajustes e TXT pela gaveta. app/docs/CORTES.md:2212.

Escolho reduzir porque o escritor responsável pode sair mantendo essas entregas e o aviso existente. app/templates/folha/gestao.html:53-74; CLAUDE.md:272-275,279-281.

## 6. BACKLOG

- **B4 — FOLHA-GESTAO-SALDO:** seleção composta por URL apresenta Falta resolver 10 contra Bloqueados 13 na fixture. app/folha/tests/test_gestao_folha.py:540-554.
- **F1 — FOLHA-GESTAO-SALDO:** empresa oculta aceita por URL ou preferência diverge do seletor. app/folha/views_retrato.py:161-173; app/folha/views_gestao.py:133.
- **F2 — FOLHA-GESTAO-SALDO:** sessão expirada durante POST do TXT recebe aviso genérico de download. app/templates/folha/gestao.html:89-94,124-125.

## 5. Pedido do construtor

PAPEL: construir

OBRA: FOLHA-GESTAO-ETAPA-2 — parte A, redução final.

APETITE: até 6 linhas de produto e 40 de teste, somando inserções e exclusões. Redução pela ENTRADA-DE-OBRA (5), CLAUDE.md:279-281. [nao verificado]

BASE: @H@

COPIA: @W@ (HEAD = BASE, limpa)

CASO-DE-ORIGEM: DP continua digitando enquanto uma busca está em trânsito → resposta ou falha conserva o texto posterior e o próximo GET aplica esse texto. app/templates/folha/gestao.html:53-74.

ARQUIVOS
- app/templates/folha/gestao.html
- app/folha/tests/test_smoke_gestao_folha.py

leitores:
- Formulário, filtros, chips e recorte canônico. app/folha/views_gestao.py:162-183.
- Histórico, limpeza e corrida no navegador. app/folha/tests/test_smoke_gestao_folha.py:474-519,733-840.

escritores:
- Resposta parcial e restauração após falha. app/templates/folha/gestao.html:53-74.
- Limpeza explícita pelo usuário. app/templates/core/_filtro_universal.html:30-34.

decisoes:
- D1. Aplicar literalmente os dois trechos da redução acima. app/templates/folha/gestao.html:62-72.
- D2. Adaptar somente a expectativa de R16 que exige restaurar o texto após falha. Conservar as demais verificações. app/folha/tests/test_smoke_gestao_folha.py:803-840.

RED:
- R16, sucesso: reter GET de PESSOA, acrescentar X, sair do campo e entregar a primeira resposta antes do segundo GET. Exigir PESSOAX preservado e segundo pedido, URL e lista correspondentes. Defeito plantado: restaurar o ramo original de escrita da busca. app/templates/folha/gestao.html:62-65.
- R16, rede: reter GET de PESSOA com falha, acrescentar X mantendo foco e entregar a falha antes do segundo GET. Exigir o aviso, PESSOAX preservado e segundo pedido, URL e lista correspondentes. Defeito plantado: retirar as duas linhas anteriores ao `reset()`. app/templates/folha/gestao.html:72.

perguntas de lei: 0

PROIBIDO: mecanismo novo, terceira volta, ampliar escopo, corrigir fila, tocar Fechamento, Exportar, motor, menu ou parte B. app/docs/CORTES.md:2212; CLAUDE.md:279-281.

ENTREGA: RED anterior à redução, ambos os mutantes mortos, conservação de R15 e R16, suíte inteira e leitura final de mão única. Import novo somente no topo do arquivo. CLAUDE.md:163-178; app/docs/CORTES.md:2212,2348. Execução, desempenho, bytes efetivos e identidade independente do HEAD [nao verificado].

## 27/12 11:50 · sessao 97c68fd9fc97 · CENTRAL-DE-ACAO-LISTA-F3 · construtor · origem=Code

RESUMO: verde | proximo: Code conferir REDs, mutantes e suite; opus verificar | onde: app/chamados/tests/test_avisos_resolver.py:265

### Bloqueios tratados

- **B1:** relógio por fotografia e confirmação posterior ou igual à criação do aviso. `app/chamados/services/lista_resolver_lavrada.py:490-503`
- **B2:** alcance por dia inclui pessoas presentes nos retratos de HE. `app/chamados/services/lista_resolver_lavrada.py:427-433`
- **B3:** conferência da sessão original e da posse efetiva da trava, inclusive antes das etapas posteriores. `app/chamados/services/lista_resolver_lavrada.py:53-75,255-266`
- **B4:** saldo renovado por consulta e lote, com purga usando `skip_locked`. `app/chamados/services/lista_resolver_lavrada.py:255-301,458-462,513-527`
- **B5:** teste das duas empresas usa `search_path` e restaura o valor anterior em cada conexão. `app/chamados/tests/test_avisos_resolver.py:203-212`

### REDs esperados

| RED | Asserção que deve cair |
|---|---|
| R1 | Existência da linha HE de janeiro de 2027. `test_avisos_resolver.py:294` |
| R2 | Existência da linha HE alcançada exclusivamente pelo dia. `test_avisos_resolver.py:302` |
| R3 | Ambos os avisos permanecem pendentes com zero tentativas. `test_avisos_resolver.py:347` |
| R4 | A corrida termina enquanto a outra conexão mantém a linha travada. `test_avisos_resolver.py:370` |
| R5 | Os saldos SQL observados são `[5000, 3000, 1000]`. `test_avisos_resolver.py:402` |
| R6 | Na BASE, ocorre o `AttributeError` fornecido em x_5. Após a cura, o mutante cai em `assertIsNotNone`. `test_avisos_resolver.py:232` |
| R7 | Cache vazio nas saídas normal e excepcional. A BASE já contém a invalidação. A prova cobra sua retirada pelo mutante. `test_avisos_resolver.py:407-416` |

Execução dos REDs e confirmação dos motivos [nao verificado].

### Mutantes a plantar

**R1 — relógio único na corrida.** `app/chamados/management/commands/consumir_avisos_resolver.py:19`

Antes:

```python
resultado = consumir_avisos_resolver(relogio=timezone.now, aplicar=opcoes['apply'])
```

Depois:

```python
resultado = consumir_avisos_resolver(agora=agora, aplicar=opcoes['apply'])
```

Pega em `test_b1_virada_entre_fotografias`.

**R2 — retirar o alcance HE por dia.** `app/chamados/services/lista_resolver_lavrada.py:429`

Antes:

```python
for empresa in (empresas_he | empresas_visiveis() if dias else empresas_he):
```

Depois:

```python
for empresa in empresas_he:
```

Pega em `test_b2_dia_alcanca_pessoa_so_no_retrato`.

**R3 — retirar a conferência da sessão e da trava.** `app/chamados/services/lista_resolver_lavrada.py:53-61`

Antes:

```python
    def conferir():
        if connection.connection is not sessao or sessao.closed:
            raise RuntimeError('TRAVA_RESOLVER_PERDIDA')
        with connection.cursor() as cursor:
            cursor.execute("SELECT 1 FROM pg_locks WHERE pid = pg_backend_pid() AND locktype = 'advisory' "
                           "AND classid = %s::oid AND objid = %s::oid AND objsubid = 2 AND granted AND mode = 'ExclusiveLock'",
                           [chave[0], chave[1] & 0xffffffff])
            if not cursor.fetchone():
                raise RuntimeError('TRAVA_RESOLVER_PERDIDA')
```

Depois:

```python
    def conferir():
        pass
```

Pega em `test_b3_perda_da_sessao_interrompe_consumo`.

**R4 — purga que espera pela linha.** `app/chamados/services/lista_resolver_lavrada.py:461`

Antes:

```python
.select_for_update(skip_locked=True).values_list('pk', flat=True))
```

Depois:

```python
.select_for_update().values_list('pk', flat=True))
```

Pega em `test_b4_purga_pula_linha_travada`.

**R5 — saldo aplicado somente no início da etapa.** `app/chamados/services/lista_resolver_lavrada.py:261-265`

Antes:

```python
    with connection.execute_wrapper(limitar):
        conferir()
        yield
        conferir()
        _saldo_ms(limite)
```

Depois:

```python
    with connection.connection.cursor() as cursor:
        cursor.execute(f'SET LOCAL statement_timeout = {_saldo_ms(limite)}')
    conferir()
    yield
    conferir()
    _saldo_ms(limite)
```

Pega em `test_b4_saldo_renovado_dentro_da_fonte`.

**R6 — chave de trava sem schema.** `app/chamados/services/lista_resolver_lavrada.py:38`

Antes:

```python
chave = (CHAVE_TRAVA_LISTA, cursor.fetchone()[0])
```

Depois:

```python
chave = (CHAVE_TRAVA_LISTA, 0)
```

Pega em `test_r11_schemas_independentes`.

**R7 — retirada da invalidação na saída.** `app/chamados/services/lista_resolver_lavrada.py:287-288`

Antes:

```python
    finally:
        invalidar_cache()
```

Depois:

```python
    finally:
        pass
```

Pega em `test_cache_invalidado_em_cada_saida_da_fotografia`, nos dois subcasos.

### Quem mais lê

- Reconstrução individual e integral. `app/chamados/services/lista_resolver_lavrada.py:319-346`
- Montagem da Resolver e fonte viva de HE. `app/chamados/services/resolver.py:63-81,121-131`
- Catálogo compartilhado de ausências. `app/ponto/catalogo/ausencias.py:259-286`
- Comando consumidor e retorno de falha. `app/chamados/management/commands/consumir_avisos_resolver.py:19-26`

### Contagem e conferência

| Diff | Adições | Remoções | Saldo | Adições não vazias |
|---|---:|---:|---:|---:|
| Produto | 99 | 38 | 61 | 90 |
| Teste | 183 | 13 | 170 | 167 | [nao verificado]

Conferência estática por AST e `git diff --check` concluída nos três arquivos autorizados. Banco, suíte, execução dos mutantes e duração efetiva da corrida [nao verificado]. [nao verificado]

**LEI-AKITA:** origem=app/chamados/services/lista_resolver_lavrada.py:477, RED=app/chamados/tests/test_avisos_resolver.py:265-416, padrao=Transactional Outbox.

## 27/12 11:48 · sessao d3537408ff42 · CENTRAL-DE-ACAO-LISTA · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 10 | proximo: registrar aceite e seguir rito do pouso | onde: CLAUDE.md:212 [nao verificado]
ITENS: 1 verde | 2 verde | 3 verde | proibido verde | pronto verde [nao verificado]

**DIVERGENCIA**

Nenhuma. O corte literal do Ronald vale como ordem nos seus limites (CLAUDE.md:212-213).

**OBSERVACAO**

1. **Item (1):** a LEI-AKITA 6 manda curar bug provado na hora, e o PRINCIPIO bloqueia regressao, bug provado e Pronto descumprido. O aceite dispensa expressamente esses portoes para B4 e B8, inclusive o nascido na volta 3. A regra geral continua vigente. CLAUDE.md:24-25,165-170; app/docs/CORTES.md:2679.
2. **B4:** pelo x_5, a recusa legitima altera a visibilidade da resposta durante a leitura. O defeito esta na composicao da linha e nao introduz gravacao errada. app/chamados/services/resolver.py:192-195 (referencia do laudo).
3. **B8:** pelo x_5, a continuacao conserva a ordem antiga da lista. O defeito anuncia fim de pagina indevidamente, sem alterar a decisao gravada. Nenhum dos dois achados descritos envolve dinheiro ou efeito irreversivel. app/templates/chamados/partials/_js_resolver.html:468-489 (referencia do laudo).
4. **Item (2):** destino correto. Ja existe a linha CENTRAL-DE-ACAO-LISTA-DEPOIS. Acrescentar B4 e B8 individualmente, com arquivo e funcao, e conferir B4 na F4. app/docs/BACKLOG.md:3055-3058.
5. **Teto e Proibido:** subir sem quarta volta e sem LACO esta coberto pelo corte anterior e pelo aceite atual. A correcao adicional exclusivamente de teste continua limitada ao que o aval de origem permite. Permanecem os demais proibidos. app/docs/CORTES.md:2165-2167,2678-2682.
6. **Item (3), verificacao final:** Codex final sempre na arvore do pouso e, se o diff for de mao unica, tambem opus final depois da suite, com B3 e os portoes proporcionais aplicaveis. app/docs/CORTES.md:2183; CLAUDE.md:177-178; .claude/skills/paradas-e-avais/SKILL.md:21-28.
7. **Comboio:** sim, a regra permite uma copia conjunta, uma suite inteira e merges em sequencia com o hash certificado. Respeitar a ordem depois da SMOKE, os merges declarados e separados, o limite de 30 minutos e a separacao se houver vermelho ou conflito. Instrumento que toque bin/ exige pouso proprio. .claude/skills/raias-e-pouso/SKILL.md:41-49; app/docs/LEIS.md:133.
8. **Pronto:** marcar PAREI como RESPONDIDA, registrar os dois saldos e cumprir os portoes restantes do aval de origem, inclusive casos de origem ressalvados, navegador, consultas, desempenho e soma das pilulas conforme D3. app/docs/CORTES.md:2168,2184,2683; .claude/skills/paradas-e-avais/SKILL.md:54.
9. **Outros cortes:** nenhum encontrado exigindo nova emenda para esta lista. A largura consta como pousada, a tabela pronta conserva suas condicoes proprias, e o complemento de espera visivel nao segura a lista. app/docs/CORTES.md:2453,2575,2593-2595.
10. O x_5 ressalva uma incompatibilidade estatica no teste de resposta futura. Se confirmada na prova, deve ser julgada pelas paradas restantes do x_2. O aceite cobre exclusivamente B4 e B8. app/chamados/tests/test_resolver_lista.py:260-274 (referencia do laudo); app/docs/CORTES.md:2679.

**NAO VERIFICADO**

- Registro de LISTA-SOBE-ASSIM-2712-1150 e RUNNER-DEPOIS-DE-FOLHA-E-RESOLVER-2712-1135 na copia [nao verificado].
- Diff integral de 6525d9bae, classificacao efetiva dos merges, impacto real em producao, REDs, suite, selos e cumprimento do Pronto [nao verificado].



## 27/12 11:47 · sessao 788dabe63b2c · FOLHA-GESTAO-ETAPA-2 · verificador · origem=Code

RESUMO: bloqueia 1 | fila 3 | commit 13124b850798bc8d96225f5359da2f2e2a6d6b24 | proximo: LAÇO reduz ou encerra | onde: app/templates/folha/gestao.html:64

## BLOQUEIOS

**B2 — A classe da perda de busca permanece aberta.**

- Digitar PESSOA → aguardar o GET → acrescentar outra letra → sair do campo com Tab → chegar a primeira resposta antes dos 300 ms da segunda busca. O ouvinte sobrescreve o texto mais recente com PESSOA. O pedido pendente passa a ler esse valor. app/templates/folha/gestao.html:29,56-64; app/core/tests/vendor/htmx-1.9.10.min.js:1.
- Mesmo mantendo o foco, se o primeiro pedido falhar antes do segundo sair, `reset()` apaga a digitação posterior, ainda não enviada. app/templates/folha/gestao.html:69-74.
- **RED:** ampliar R16 com esses dois percursos, exigindo a conservação do texto posterior e o recorte correspondente ao segundo pedido. app/folha/tests/test_smoke_gestao_folha.py:800-840.

## FILA

- **B4 — FOLHA-GESTAO-SALDO:** seleção composta continua divergindo do Fechamento, conforme redução expressa do LAÇO. app/folha/tests/test_gestao_folha.py:540-554.
- **F1 — FOLHA-GESTAO-SALDO:** empresa oculta aceita pelo endereço ou preferência diverge do seletor. app/folha/views_retrato.py:161-173; app/folha/views_gestao.py:133.
- **F2 — FOLHA-GESTAO-SALDO:** sessão expirada durante o POST do TXT produz aviso genérico de falha no download. app/templates/folha/gestao.html:89-94,124-125.

## RESPOSTAS

**1. Bloqueios anteriores**
- B2: curado nos exemplos de datas invertidas e repetição da busca. Aberto na classe, conforme B2 acima. app/templates/folha/gestao.html:29,64,71-73.
- B4: soma curada na classe. Divergência entre telas permanece na fila. app/folha/retrato_folha.py:1094-1096.
- B6: curado na classe das restaurações fora do cache HTMX. Ressalva no item 9. app/templates/folha/gestao.html:7,28.
- B7: curado na classe das exceções individuais que anteriormente faziam a apuração omitir pessoas. app/folha/views.py:257-264; app/ponto/services/fechamento.py:1586-1595.

**2. Aprovação.** Comparando x_4 com a cópia, a aprovação foi deslocada para depois da montagem e validação. Classificador, crivo, rubricas, ordem e objetos utilizados permanecem os mesmos no percurso saudável. app/folha/views.py:265-345; app/folha/export.py:827-854.
- Recusas financeiras anteriores à aprovação preservam mensais e exportações. Há registro técnico das recusas e possível pedido de medição com auditoria. app/folha/views.py:215-264,310-335; app/core/respostas.py:154-159; app/folha/porta_export.py:1469-1474.
- Exceção propagada desfaz a transação. Falha de auditoria pode ser absorvida, conservando aprovação e arquivo sem a respectiva trilha, comportamento herdado. app/folha/views.py:167,343-364; app/core/observ.py:104-154.
- Reenvio aceito registra outra exportação com aviso. Falha de download após confirmação do servidor pode conservar essa gravação. app/folha/models.py:204-218; app/templates/folha/gestao.html:102-125.
- Exportar antiga recebe as mesmas duas curas financeiras. Igualdade efetiva dos bytes [nao verificado].

**3. Tela.** Empresa, praça, posto, escala, datas, motivo e página recebem o recorte canônico. A resposta antiga é cancelada. Erros restauram os campos confirmados, com a perda de digitação descrita em B2. Sessão expirada na lista encaminha ao login. app/folha/views_gestao.py:61-123,162-183; app/templates/folha/gestao.html:41-74.

**4. Ouvintes.** Alvos delimitados por IDs e formulário TXT identificado pela origem e ação. A guarda impede duplicação no mesmo documento. Nenhuma interferência direta identificada nas gavetas de Rescisão e Histórico. app/templates/folha/gestao.html:39-80; app/templates/folha/_rescisao_drawer.html:5-22; app/templates/folha/_gestao_historico.html:5.

**5. Números.** Leitor comum para período e filtros. Seleções simples preservam a regra dos contadores. A lista paginada apresenta o motivo aberto ou o recorte direto. app/folha/views_retrato.py:222-239; app/folha/views_gestao.py:67-83; app/folha/retrato_folha.py:751-778.
- Seleções compostas continuam com a divergência documentada: Falta resolver 10, Bloqueados 13, lista 13 na fixture de `bloqueado,entram`. app/folha/tests/test_gestao_folha.py:540-554.

**6. Testes.** R16 cobra diretamente cancelamento, repetição e datas normalizadas. R6 prova duas pessoas no arquivo saudável e recusa integral diante da falha individual. app/folha/tests/test_smoke_gestao_folha.py:781-840; app/folha/tests/test_gestao_txt.py:488-526.
- Podem desaparecer sem essas provas acusarem: o savepoint específico da apuração e o registro técnico da exceção, ambos de D4. R6 provoca `RuntimeError` e compara mensais, auditoria e exportações. app/folha/views.py:258-263; app/folha/tests/test_gestao_txt.py:499-526.
- R15 cobra navegação de documento e rejeita XHR de histórico. A falha de rede durante o GET integral continua sem prova. app/folha/tests/test_smoke_gestao_folha.py:165-170,509-521.

**7. Aval.** Pelo diff x_4, motor, ponto, menu e templates antigos ficaram fora. A porta financeira compartilhada recebeu as curas autorizadas. app/folha/views.py:257-264,343-364.
- Os três ajustes estão implementados: vocabulário do PDF, Saldo e quebra dos Atalhos. app/folha/views_retrato.py:438-477; app/folha/retrato_folha.py:1103-1109; app/templates/core/_barra_gestao.html:63-65.
- O uso dos comandos antigos e o contrato B estão registrados. app/docs/RELATO.md:117,23963,23967. B2 impede cumprir inteiramente o percurso de filtros.

**8. Regressões.** A sincronização introduzida pela obra ainda permite perder digitação. B2 permanece bloqueante. app/templates/folha/gestao.html:56-74.

**9. Histórico.** `refreshOnHistoryMiss` vale para todo o documento. A perda do estado transitório da gaveta foi aceita em x_6. As navegações normais para outras páginas carregam outro documento. app/templates/core/_drawer_generico.html:104-108.
- **Sim**, uma entrada ainda guardada pelo HTMX segue pelo encaixe antigo. A consulta ao cache precede a decisão de recarregar. `hx-history=false` impede novas gravações. app/core/tests/vendor/htmx-1.9.10.min.js:1. Existência de entrada antiga da Folha alcançável pelo DP [nao verificado].

**10. Falha individual no TXT.** O aviso informa que nenhum arquivo foi gerado e orienta repetir. O diagnóstico de empresa, competência e exceção fica no logger. Uma falha persistente exige diagnóstico adicional pelo suporte. app/folha/views.py:257-264; app/ponto/services/fechamento.py:1587-1589.
- Toda a chamada de apuração está dentro do savepoint. A recusa acontece depois do rollback, pelas duas origens. app/folha/views.py:201,257-264; app/folha/tests/test_gestao_txt.py:501-526.

## NÃO VERIFICADO

Execução dos REDs, mutantes, suíte inteira, navegador real, desempenho comparativo, bytes efetivos, incidência em produção, fontes primárias e identidade independente do hash [nao verificado]. [nao verificado]

## 27/12 11:47 · sessao a3991a320936 · PAINEL-APROVA-COM-CONFIRMACAO · leitura · origem=Code

RESUMO: achado | proximo: reduzir a confirmacao aos registros unicos | onde: app/ponto/services/ausencia.py:966
DECISAO: reduzir | lei: CLAUDE.md:277-282

## 1. Mesma classe?

**Sim.** A aprovação pode gravar uma decisão diferente daquela que o DP examinou e autorizou. `CLAUDE.md:222-228`

- x_2, B1: “A propagação aprova a filha com `confirmado=True`, embora inexista documento na raiz que a cubra.” `app/ponto/views.py:2805-2832` (volta 1).
- x_2, F4: “Alterar datas ou substituir documento também pode preservar o texto.” `app/ponto/services/ausencia.py:964-968` (volta 1).
- x_1, B2: “A identidade permanece igual. A porta aprova os 60 minutos e aceita o período antigo”. `app/ponto/services/ausencia.py:983-986,1267-1276`.

## 2. Os quatro bloqueios diante da produção

| Bloqueio | Sem a obra | Quem perde |
|---|---|---|
| B1 — Confirmação vencida com motivo vazio | Nasceu no formulário novo do painel. Na Resolver, a BASE aceitava `confirmar_desconto=1` mesmo após mudança de motivo, situação igual ou pior. x_5, lado removido de `app/ponto/views.py:2789,2804-2807` e `app/chamados/services/resolver_caso.py:187`. | O DP perde a correspondência entre o que autorizou e o que foi gravado. O colaborador pode sofrer desconto em outro dia. `app/ponto/models.py:892-902`. |
| B2 — Minutos alterados | Preexistente na Resolver. A validação do período admite horas cuja duração difere dos minutos gravados. `app/ponto/services/ausencia.py:1267-1276`. | O DP pode confirmar 30 minutos e o colaborador sofrer desconto de 60. `app/folha/export.py:121-143`. |
| B3 — Períodos heterogêneos | Regressão da volta 2 no painel. O diff trocou as horas da linha consultada pelas do alvo raiz. x_6, `app/templates/ponto/partials/painel_ausencia.html:328-334`. | O DP perde uma aprovação anteriormente disponível, salvo se limpar as horas. `app/ponto/services/ausencia.py:1267-1276`. |
| B4 — Dias ocultos | A apresentação incompleta do intervalo já existia. A obra passou a oferecer confirmação sobre essa apresentação. `app/templates/ponto/partials/painel_ausencia.html:50,105-117`. | O DP pode decidir três dias tendo visto dois. O colaborador pode sofrer desconto pelo dia omitido. `app/folha/export.py:121-143`. |

Ocorrência efetiva dos quatro cenários em produção e dinheiro errado realizado: [nao verificado].

## 3. Quanto afeta

- **228 raízes abertas, 92 recusadas pelo gate, em 58 colaboradores.** `x_7_medida.txt:3-14`.
- **84 raízes aguardando decisão**, portanto candidatas à confirmação, e oito aguardando documento. `x_7_medida.txt:4-14`.
- Das 84, são 75 atestados, quatro faltas, três declarações, um abono e um treinamento. `x_7_medida.txt:4-14`.
- Intervalos legados com mais de uma linha: [nao verificado].
- Ausências parciais: [nao verificado]. O tipo declaração, por si só, não determina parcialidade. `app/ponto/turnos.py:2678-2695`.
- Das 2.170 raízes aprovadas desde 16/09, nenhuma pediria confirmação segundo os dados atuais. A trilha consultada está vazia. `x_7_medida.txt:15-16`.

**Contagem na sombra:** estratificar raízes e filhas abertas pelo `gate_aprovacao_ausencia`, estado, família com uma ou mais linhas e `cobre_parte_do_dia`; contar colaboradores distintos, dias e minutos por competência pela expansão e rateio reais, conferindo também a competência anterior. `CLAUDE.md:250-269`, `app/ponto/services/ausencia.py:945`, `app/ponto/turnos.py:2678`, `app/folha/export.py:95-143`.

## 4. O que cabe no teto

O recorte deve ser medido contra a BASE original, retirando a ampliação para intervalos legados. `CLAUDE.md:277-282`, `x_4_contrato_e_teto.md:3-4`.

**Saídas comuns às três alternativas**

| Arquivo | Trechos da obra a retirar |
|---|---|
| `app/ponto/services/ausencia.py` | Composição integral de irmãs, peças compartilhadas, conjunto de escrita e identidade coletiva, linhas 966-987. |
| `app/ponto/views.py` | Novo alvo, conjunto de escrita e período da raiz, linhas 2097-2105, 2807-2825. Restaurar a propagação anterior. |
| `app/templates/ponto/partials/painel_ausencia.html` | Mudanças de alvo, estado, período e contagem das linhas 320-348. |
| `app/chamados/services/resolver_caso.py` | Mudanças de alvo e abrangência das linhas 150-190. Restaurar a decisão legada pela raiz. |
| Testes | Retirar as 173 linhas do teste novo e os acréscimos de intervalo em `test_resolver_decide.py:821-880`. Restaurar os testes anteriores de intervalo, C13, C15 e OS6, reaproveitando suas cobranças. | [nao verificado]

Os hunks de navegador da regularização, troca de plantão, disputa de folha e tipos de ausência presentes em x_5 também ficam fora do recorte desta obra. A contagem acumulada independente de todos os hunks é [nao verificado].

**(a) Confirmação com identidade somente para registro único.**

- Entram a pergunta reduzida, a validação sob a trava existente, motivo e campo no painel e transporte da identidade na Resolver. Orçamento proposto: serviço +10; view +13/-6; template +5/-1; Resolver +5/-4. Testes +42/-4, reaproveitando a fixture de `app/chamados/tests/test_resolver_decide.py:724-751`. **Teto de 90 linhas tocadas, 46 delas de teste.** Viabilidade exata da contagem [nao verificado].
- B1 e B2 deixam de existir na confirmação de registro único. B3 desaparece pela retirada da regressão. B4 sai do escopo da confirmação nova, permanecendo a deficiência anterior de apresentação legada. `app/ponto/services/ausencia.py:983-986`, `app/templates/ponto/partials/painel_ausencia.html:50,328-334`.
- Sobram os REDs de formulário real, permissão, confirmação vencida, mudança exclusiva dos minutos, documento substituído e intervalo legado sem confirmação nova. Preservam-se também a aprovação direta e a chegada legítima do atestado. `app/ponto/tests/test_painel_aprova_com_confirmacao.py:43-173`.

**(b) Somente registro único, usando a confirmação booleana original.**

- Entram a consulta condicionada ao gate e os campos/label de x_4 P-1/P-2: aproximadamente +7/-1 de produto, mais até 22 linhas de teste. Contagem final [nao verificado]. `app/ponto/views.py:2098`, `app/templates/ponto/partials/painel_ausencia.html:323-338`.
- B3 e a nova exposição de B4 desaparecem. B1 e B2 passam a ser reproduzíveis também pelo formulário novo. Sobram os testes do caminho feliz e das permissões. Reprovado pelo PRINCIPIO, `CLAUDE.md:166-169`. [nao verificado]

**(c) Encerrar e orientar o DP pela Resolver.**

- Saem todos os hunks da obra, entram zero linhas de produto e zero testes novos. O caminho disponível usa `app/chamados/services/resolver_caso.py:188-189` e `app/chamados/urls.py:31-32`.
- Retira as regressões da obra. B2 e a apresentação incompleta dos intervalos continuam como problemas anteriores. A confirmação vencida também continua: na BASE da Resolver, `confirmar_desconto='1'` não identificava a decisão examinada. x_5, lados removidos de `app/chamados/services/resolver_caso.py:187` e `app/ponto/views.py:2789`.
- Na cópia atual, após uma recusa, a gaveta ainda reabilita o formulário vencido. `app/templates/chamados/partials/_js_resolver.html:351-367`.
- Há ainda um requisito de acesso próprio à Resolver. Sua disponibilidade para todos os DPs afetados é [nao verificado]. `app/chamados/views_resolver.py:38-40`, `app/docs/BACKLOG.md:3052`.

## 5. Pedido para o construtor

**DECIDIDO PELA LEI CLAUDE.md:166-184,277-282: reduzir pela alternativa (a) | contestavel**

PAPEL: construir  
OBRA: PAINEL-APROVA-COM-CONFIRMACAO  
APETITE: redução do lote existente, sem nova volta de desenho. Diff final desde a BASE original limitado a 90 linhas tocadas, maioria teste. `x_4_contrato_e_teto.md:3`, `CLAUDE.md:277-282`.   [nao verificado]
BASE: @H@. COPIA: @W@.  
CASO-DE-ORIGEM: atestado próprio sem documento ou falta com documento, em registro único aguardando decisão → painel mostra o motivo da porta, oferece Aprovar assim mesmo e grava a decisão vigente com trilha verdadeira. `x_4_contrato_e_teto.md:7`.  
ARQUIVOS: os quatro arquivos de produto do item 4(a), `app/chamados/tests/test_resolver_decide.py`, `app/ponto/tests/test_lost_update_ausencia_c16.py`, `app/core/tests/test_painel_campo.py` e restauração dos demais hunks indicados.

leitores:

- Painel e formulário. `app/ponto/views.py:2085-2105`, `app/templates/ponto/partials/painel_ausencia.html:320-348`.
- Gaveta da Resolver. `app/chamados/services/resolver_caso.py:129-190`.
- Gate e consumo financeiro. `app/ponto/services/ausencia.py:945-963`, `app/folha/export.py:121-143`.

escritores:

- Edição, anexo e período. `app/ponto/services/ausencia.py:831-846,1254-1264,1279-1282`.
- Aprovação e releitura sob trava. `app/ponto/views.py:2806-2833`, `app/ponto/services/ausencia.py:130-142`.

decisoes:

- **D-1.** Registro único exige ausência de raiz referenciada e de qualquer filha, inclusive decidida. Um registro moderno com range continua elegível. `app/ponto/models.py:806-810`, `app/ponto/views.py:2709-2721`.
- **D-2.** Reduzir a pergunta existente ao gate da linha; preservar `1` exclusivamente no protocolo anterior dos intervalos legados. Restaurar seu alvo, estados, propagação e período originais. `app/ponto/services/ausencia.py:945-987`, x_5/x_6.
- **D-3.** A identidade única vincula motivo, PK, tipo, datas, dias, minutos, documento, autor, colaborador, estado e período. A porta compara sob a trava existente. `app/ponto/services/ausencia.py:831-846,983-986,1174-1178`.
- **D-4.** Confirmação vencida recusa mesmo com motivo atual vazio. Preservar a chegada exclusiva do atestado mediante conferência da mesma identidade na foto sem documento, com aprovação direta e sem trilha de confirmação. `app/ponto/services/ausencia.py:1254-1264`, `app/ponto/tests/test_painel_aprova_com_confirmacao.py:98-121`.
- **D-5.** Ambas as telas transportam a identidade única; preservar guardas de permissão e o rótulo da porta. `app/ponto/views.py:2098`, `app/chamados/services/resolver_caso.py:173-189`.

RED — trechos literais propostos para a redução e respectivos defeitos a plantar:

| Cobrança | Trecho bom → defeito plantado |
|---|---|
| Motivo vencido que desapareceu | `if not confirmado and (motivo or visto):` → `if motivo and not confirmado:` |
| Mudança exclusiva de minutos | `a.minutos, a.dias_corridos` → `a.dias_corridos` |
| Intervalo legado excluído do painel novo | `and irmaos.count() == 1` → retirar esse trecho |
| Campo e rótulo | `<input type="hidden" name="confirmar_desconto" value="{{ pergunta.1 }}">` → retirar o campo; `Aprovar{% if pergunta.0 %} assim mesmo{% endif %}` → `Aprovar` |

Os REDs devem cobrar linha intacta e ausência de trilha nas recusas, aprovação pelo formulário renderizado nos casos legítimos e confirmação pela própria gaveta. Referências dos cenários: `app/ponto/tests/test_painel_aprova_com_confirmacao.py:43-173`, `app/chamados/tests/test_resolver_decide.py:790-819`.

perguntas de lei: 0. `CLAUDE.md:231-236`.

PROIBIDO: nova volta de desenho, confirmação coletiva nova, juiz registrado novo, campo, migration, mudança de lote, permissões, motor, folha ou competência exportada. `CLAUDE.md:166-184,199-202,277-282`.

ENTREGA: contagem acumulada desde a BASE, REDs, mutantes com trechos literais, censo, opus final e suíte verde pela sessão. A adequação efetiva ao teto precisa ser demonstrada antes do pouso. `CLAUDE.md:175-178,277-282`. [nao verificado]

LEI-AKITA: juizes novos=0 | padrao=Single Source of Truth. `CLAUDE.md:11-16,66`.

Nenhum arquivo foi alterado. Nenhum teste ou consulta a banco foi executado. [nao verificado]

## 27/12 11:46 · sessao d25e228b2f10 · ESMERIL-DA-FABRICA · verificador · origem=Code

RESUMO: vermelho | divergencias 5 | observacoes 4 | proximo: corrigir e reconferir antes de armar | onde: x_5_lancador_corrigido.txt:19-26
ITENS: 1 verde | 2 vermelho | 3 vermelho | 4 verde [nao verificado]

**DIVERGENCIA**

1. **Admissão:** com a V2 encerrada, `bateria_da_volta` entra em `rodada_exclusiva` antes de consultar `reservada`. A função `_so_vazia` também não consulta a reserva. A proteção desse caminho depende do `na_vez` ausente. x_7_travas_da_bateria.txt:22-30; app/docs/CORTES.md:433.
2. **Concorrência:** consultar e gravar a reserva são operações separadas. Dois lançadores podem sobrescrever o dono. Conferir o conteúdo e depois apagar também permite corrida. `minha=1` permanece válido mesmo após perder a reserva. x_5_lancador_corrigido.txt:19-24; x_7_travas_da_bateria.txt:36.
3. **Retenção:** `codex_pode` barra qualquer novo Codex desde a reserva, inclusive antes da abertura. Se um pouso esperado depender dessa leitura, ambos ficam esperando. A reserva pode durar toda a faixa de 08:55 a 20:30, sem teto próprio. x_5_lancador_corrigido.txt:17-25; x_7_travas_da_bateria.txt:39; x_3_registro_na_frente.txt:8. [nao verificado]
4. **Guardas finais:** falta repetir o ensaio verde. Ele pode perder validade entre as duas conferências. TXT, obras, bateria e pouso também podem mudar entre a consulta e a publicação. Até a hora pode virar nesse intervalo. x_5_lancador_corrigido.txt:22-26; bin/sombra.sh:545-568.
5. **Bateria terminando:** entre o desaparecimento do processo de bateria e a gravação do `r.rc` verde, ambas as guardas podem liberar a janela, passando à frente do pouso devido. x_5_lancador_corrigido.txt:15-16,24; x_7_travas_da_bateria.txt:42-43. [nao verificado]

**OBSERVACAO**

1. As duas curas anteriores aparecem no código. Os recibos `host_v1` e `j1/host` são reconhecidos, com ensaios verdes. A hora passou para a última guarda, corrigindo a demora das consultas posteriores. x_5_lancador_corrigido.txt:15-17,24; x_6_ensaio.txt:5-7. [nao verificado]
2. Saída normal, TERM, INT e HUP soltam a própria reserva. SIGKILL pode deixar o arquivo, normalmente inativo pelo `kill -0`. Reutilização do PID pode torná-lo indevidamente ativo. x_5_lancador_corrigido.txt:4,19-20; x_7_travas_da_bateria.txt:10.
3. A reserva não interrompe baterias em execução. Pode segurar sua repetição exclusiva e impedir passos necessários ao pouso. Os casos estáveis de obra ainda contando são recusados corretamente. x_7_travas_da_bateria.txt:30-37; x_6_ensaio.txt:8-18. [nao verificado]
4. A bateria do registro pode prosseguir após a saída do lançador, pois o EXIT libera a reserva. A largada efetiva e a precedência sobre produto dependem dos lançadores montados. x_5_lancador_corrigido.txt:19-20,32-35.

**NAO VERIFICADO**

- Implementação de `na_vez`, leitores de `janela_do_registro`, cadeia `reg9`, dependências dos pousos reais e encerramento em três horas. [nao verificado]
- Estado das duas obras, ensaio atual, TXT da 12 e processos da VM. [nao verificado]

## 27/12 11:42 · sessao 3d43cf3164ec · ESMERIL-DA-FABRICA · verificador · origem=Code

RESUMO: vermelho | divergencias 2 | observacoes 7 | proximo: corrigir e reconferir o lancador antes de armar | onde: x_5_lancador_novo.txt:15-18
ITENS: 1 verde | 2 vermelho | 3 vermelho | 4 verde | proibido verde | pronto verde [nao verificado]

**DIVERGENCIA**

1. **Item (2), lancador.** O aval manda a bateria ja iniciada terminar **e pousar antes**. `pousando()` reconhece apenas `host/r.rc`, embora a regra permita recibos em diretorios de etapa distintos. Uma bateria verde em `host_v2/r.rc`, com pouso pendente, pode passar despercebida. Correcao minima: conferir o recibo da bateria efetivamente ligada a cada pouso. `x_1_aval.txt:5`, `x_5_lancador_novo.txt:15`, `.claude/skills/raias-e-pouso/SKILL.md:59-65`.
2. **Item (3), lancador.** O aval manda abrir na primeira hora elegivel, nunca depois das 20:30. O piso fixo de 08:55 impede abertura com ensaio verde anterior. Alem disso, a hora e conferida antes da sombra e da juncao, permitindo gravar a abertura depois das 20:30. Correcao minima: retirar o piso de 08:55 e reconferir as condicoes imediatamente na reserva da janela. `x_1_aval.txt:6`, `x_5_lancador_novo.txt:16-18`, `app/docs/CORTES.md:2305`.

**OBSERVACAO**

1. **Item (1).** A dependencia circular da Folha foi expressamente desfeita. A exigencia de esperar as duas obras e seus pre-requisitos cabe no DEPENDENCIA-PUXA. `app/docs/CORTES.md:2530`, `.claude/skills/fila-e-dossie/SKILL.md:35`, `x_1_aval.txt:4`.
2. **RAIA-VERDE-POUSA e RAIAS item 4.** Aceitam este corte especifico. As tres horas, uma vez, autorizam expressamente a excecao aos 30 minutos e a precedencia do produto. Cada produto retido deve ter o motivo registrado no RELATO. `app/docs/LEIS.md:133`, `.claude/skills/raias-e-pouso/SKILL.md:41-50`, `app/docs/CORTES.md:2422`.
3. **VAGA-NUNCA-OCIOSA e BACKLOG.** A reserva temporaria da VM e autorizada pelo corte. As vagas de construcao e os passos elegiveis continuam andando conforme a ordem e a exclusividade da bateria. `.claude/skills/fila-e-dossie/SKILL.md:16-29`, `app/docs/BACKLOG.md:8-9`, `app/docs/CORTES.md:2306`.
4. **Item (4).** Selos seletivos antecipados sao permitidos. O rito completo do pouso permanece devido, inclusive APROVA-DIFF e merge declarado. `app/docs/CORTES.md:2422`, `.claude/skills/codex-e-agentes/SKILL.md:28-33`, `.claude/skills/paradas-e-avais/SKILL.md:20-27`.
5. **Proibido e Pronto.** Coerentes com o escopo da ultima volta, o pouso proprio e o encerramento por vermelho da obra. `app/docs/CORTES.md:2308-2309,2422`.
6. **Outros cortes.** Nenhuma emenda adicional necessaria localizada. A ordem da Gaveta, a dependencia anterior do B3 e o portao do orquestrador estao contemplados ou cumpridos no registro da copia. `app/docs/CORTES.md:2346,2235`, `app/docs/BACKLOG.md:1203,3053`.
7. **Item1.txt.** Sem linha, ambas continuam contando. `no_ar` exige ancestralidade na main e no deploy. A sessao precisa registrar o SHA efetivamente publicado e retirar a linha se houver reversao, pois ancestralidade sobrevive a revert. `x_5_lancador_novo.txt:10-13`, `bin/deploy.sh:412-414`.

**NAO VERIFICADO**

- A exclusao de novas baterias de produto entre o cumprimento do item (1) e a abertura depende dos despachos externos ao x_5.
- As funcoes `_host_viva` e `reservada`, os lancadores subordinados, o fechamento em tres horas e a mudanca do PROXIMO da Folha. [nao verificado]
- A execucao real da janela antiga, seu cancelamento e os 16 selos verdes. [nao verificado]

## 27/12 11:37 · sessao 548784ba9b36 · ESMERIL-DA-FABRICA · verificador · origem=Code

RESUMO: vermelho | divergencias 2 | observacoes 9 | proximo: corrigir e reconferir o lancador | onde: x_5_lancador_novo.txt:15-18
ITENS: 1 verde | 2 vermelho | 3 vermelho | 4 verde | proibido verde | pronto verde [nao verificado]

**DIVERGENCIA**

1. **Item (2), lançador.** O aval manda a bateria já iniciada terminar e pousar antes. `pousando()` procura somente `host/r.rc`, mas existem pares `host_v1/pouso_v1` e `host_j14/pouso_j14`. Pode abrir entre a bateria verde e o pouso. Correção mínima: consultar o recibo correspondente a cada pouso efetivamente armado. x_1_aval.txt:5; x_5_lancador_novo.txt:15; app/docs/RELATO.md:14881,24350.
2. **Item (3), lançador.** A regra mantida diz «A janela nao abre depois das 20:30». O horário é consultado antes das demais guardas. Uma consulta demorada pode autorizar a abertura depois do limite. Correção mínima: reconferir horário e condições imediatamente antes de publicar a abertura. app/docs/CORTES.md:2305; x_5_lancador_novo.txt:16-18.

**OBSERVACAO**

1. **Item (1). Verde.** Desfaz expressamente a dependência circular da Folha. O pouso continua esperando seus demais pré-requisitos, especialmente a SMOKE. app/docs/CORTES.md:2530,2675.
2. **Item (2), texto. Verde.** A espera excepcional de até três horas está expressamente autorizada pelo corte Ronald. L-105 admite retenção por janela. Os 30 minutos da RAIAS item 4 regulam a formação do comboio. app/docs/LEIS.md:133; .claude/skills/raias-e-pouso/SKILL.md:41-50.
3. **Item (3), texto. Verde.** VAGA-NUNCA-OCIOSA rege vagas do Codex. A precedência temporária da bateria foi expressamente autorizada, inclusive sobre a ordem ordinária do BACKLOG. .claude/skills/fila-e-dossie/SKILL.md:16-29; app/docs/BACKLOG.md:9-10; x_1_aval.txt:6.
4. **Item (4). Verde.** Preserva junção, prova, inteira, bateria e leitura final com APROVA-DIFF. As dispensas anteriores são literais e restritas àquela volta. CLAUDE.md:150-153,175-178; app/docs/CORTES.md:2422.
5. **Proibido. Verde.** Preserva escopo literal, vagas das dependências e código do registro. CLAUDE.md:193-196; .claude/skills/fila-e-dossie/SKILL.md:35.
6. **Pronto. Verde.** Registrar também no diário do RELATO o motivo da retenção. O primeiro efeito real continua devido para concluir o instrumento. .claude/skills/raias-e-pouso/SKILL.md:49,68-72.
7. **Portão das duas obras.** Ausência de linha, estado desconhecido ou SHA sem ancestralidade recusam a abertura. A ancestralidade sobrevive a um revert, portanto a sessão precisa invalidar o `no_ar` se houver reversão. x_5_lancador_novo.txt:12-13; .claude/skills/raias-e-pouso/SKILL.md:63-65.
8. **Prioridade da janela.** O lançador consulta baterias vivas, mas sozinho não impede novas admissões. Uma bateria nova pode ocupar a VM entre consultas e adiar indefinidamente a janela. A sessão precisa cumprir essa reserva do item (3). O piso das 08:55 tem fundamento na decisão anterior. x_5_lancador_novo.txt:16-18; app/docs/RELATO.md:24758.
9. **Outros cortes.** Nenhuma emenda adicional necessária entre os encontrados. A ordem anterior da GAVETA foi superada, a Folha foi expressamente liberada, a grade da madrugada continua fora da janela e a construção do orquestrador continua esperando o registro. app/docs/CORTES.md:2346,2530,2412,2235.

**NAO VERIFICADO**

- Conteúdo de `bateria.sh`, funcionamento de `_host_viva` e `reservada`, reserva das novas baterias e encerramento efetivo da janela em três horas. [nao verificado]
- Estado atual de `item1.txt`, lançadores dependentes, PROXIMO.md, cancelamento das 11:33 e ausência de alteração na main. [nao verificado]

**O aval textual está verde. O lançador ainda não deve ser armado.** x_5_lancador_novo.txt:15-18. [nao verificado]

## 27/12 11:36 · sessao 1f026871eb1a · CENTRAL-DE-ACAO-LISTA · construtor · origem=Code

RESUMO: verde | proximo: Code conferir teste e mutante | onde: app/chamados/tests/test_resolver_lista.py:260

- **T-1:** Resposta de 25/12 gravada após a partição, mantendo `('Não', 1)` (`test_resolver_lista.py:273–283`).
- **T-2:** Gravação única, confirmada pelos dois `assertTrue` (`test_resolver_lista.py:274–282`).
- **T-3:** Conversa e conferências finais preservadas (`test_resolver_lista.py:284–292`).

**Diff:** 15 adições e 4 remoções. `git diff --check` limpo.

**RED:** O anexo x_1 confirma a falha na BASE. O mutante `DecisaoPergunta.composta(p)` em `resolver.py:195` elimina o corte temporal (`chamados/models.py:5056`), fazendo a expectativa de 24/12 receber `('Sim', 0)`.

Execução do teste corrigido e morte do mutante [nao verificado]. [nao verificado]

LEI-AKITA: origem=test_resolver_lista.py:260, testemunha=resolver.py:195, RED=test_resolver_lista.py:283, quem-mais-le=views_resolver.py:268 e resolver.py:269, juizes novos=0, padrao=Single Source of Truth.

## 27/12 11:35 · sessao b6398d4fb1cc · FOLHA-GESTAO-ETAPA-2 · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED-CERTO, recortes, mutantes e suíte inteira | onde: app/templates/folha/gestao.html:28

- **D1.** Recarga integral no histórico da Folha. R15 e R8 adaptados para navegações de documento. `app/templates/folha/gestao.html:28` e `app/folha/tests/test_smoke_gestao_folha.py:413,1069`.
- **D2.** Datas focadas recebem os valores normalizados. A busca pode ser repetida após recusa. `app/templates/folha/gestao.html:29,64`.
- **D3.** Guarda da resposta antiga preservada e cobrada diretamente pelo evento cancelável. `app/folha/tests/test_smoke_gestao_folha.py:781,838`.
- **D4.** Apuração com propagação de falha, savepoint, registro da exceção e recusa integral do TXT. `app/folha/views.py:257-264`.
- **D5.** Fixture exige `propagar_falha=True`. Import novo no topo. `app/folha/tests/test_gestao_txt.py:187` e `app/folha/views.py:1`.

### Defeitos a plantar

| RED | Trecho antes | Trecho depois |
|---|---|---|
| D1 · R15 | `htmx.config.refreshOnHistoryMiss = true;` | `htmx.config.refreshOnHistoryMiss = false;` |
| D1 · R8 | `if (window.gestaoFolhaInstalada) return;` | Remover a linha. |
| D2 · R16 datas | `if (campo.type !== 'search' \|\| campo !== document.activeElement) campo.value = valor;` | `if (campo !== document.activeElement) campo.value = valor;` |
| D2 · R16 busca | `input delay:300ms, search` | `input changed delay:300ms, search` |
| D3 · R16 corrida | `if (target.gestaoPedido !== xhr) event.preventDefault();` seguido de `else if (xhr.responseURL` | Remover a primeira linha e substituir por `if (xhr.responseURL` no segundo trecho. |
| D4/D5 · R6 TXT | `propagar_falha=True` | `propagar_falha=False` |

Asserções destinadas a matar os mutantes em `app/folha/tests/test_smoke_gestao_folha.py:168,838-840,1089` e `app/folha/tests/test_gestao_txt.py:187,516-526`. Execução dos mutantes [nao verificado].

### Contagem do diff

| Arquivo | Entradas | Saídas |
|---|---:|---:|
| `app/templates/folha/gestao.html` | 3 | 6 |
| `app/folha/views.py` | 9 | 2 |
| `app/folha/tests/test_smoke_gestao_folha.py` | 130 | 75 |
| `app/folha/tests/test_gestao_txt.py` | 43 | 2 |
| **Total** | **185** | **85** |

Produção **20/60 linhas**. Testes **250/250 linhas**, conforme `git diff --numstat`. [nao verificado]

### Conferência

- Checador de imports tardios contra a BASE `d06cf8e3` encontrou 6.911 imports e zero acusados. `bin/import_tardio_contra_o_ar.py:150-218`. Versão efetivamente no ar [nao verificado].
- R15 e R8 contemplam 1366 e 1920 nas duas cascas. `app/folha/tests/test_smoke_gestao_folha.py:713,1159`.
- R6 exige ambas as pessoas no arquivo saudável, igualdade de bytes entre origens, recusa visível e conservação dos mensais e da auditoria diante da falha individual. `app/folha/tests/test_gestao_txt.py:488-526`.

### Pendente de certificação

RED executado antes da cura, mutantes mortos, navegador, sintaxe JavaScript, todos os leitores exercitados, igualdade efetiva dos bytes, recusa integral efetiva, recortes, suíte inteira e leitura final pelo opus [nao verificado]. [nao verificado]

LEI-AKITA: juizes novos=0 e padrao=Single Source of Truth. `app/folha/views.py:257-268`.

## 27/12 11:35 · sessao 931b6ed06c51 · PAINEL-APROVA-COM-CONFIRMACAO · verificador · origem=Code

RESUMO: bloqueia 4 | fila 6 | commit 6683d4873a5e407cf510c277f4b4b40933f15d26 | proximo: leitura final dos bloqueios residuais | onde: app/ponto/views.py:2811

## BLOQUEIOS

**B1 — Confirmação vencida aceita quando o novo motivo fica vazio.**
- Aba A: abrir atestado sem documento aguardando decisão. Aba B: editar para falta injustificada, sem anexar documento, podendo também alterar a data. Voltar à aba A e confirmar. `app/ponto/views.py:2996-3027`, `app/ponto/services/ausencia.py:831-846`
- A falta sem documento passa pelo gate. O POST descarta a confirmação antiga porque `motivo` está vazio. Aprova a falta, podendo descontar outro dia, sem trilha de confirmação. `app/ponto/services/ausencia.py:945-963`, `app/ponto/views.py:2810-2833`, `app/ponto/models.py:892-902`
- RED: ampliar `test_RED_confirmacao_da_aba_antiga` com troca de tipo sem anexo, exigindo recusa e linha intacta. Preservar o sucesso legítimo quando somente chega o atestado. Causa da obra, sobrevivente à volta 2. `app/ponto/tests/test_painel_aprova_com_confirmacao.py:98-121`

**B2 — Confirmação continua válida depois de alterar os minutos.**
- Abrir atraso de 30 minutos com comprovante. Em outra aba, editar para 60 minutos, preservando tipo, data e documento. Enviar o formulário antigo, inclusive com período de 30 minutos. `app/templates/ponto/partials/painel_ausencia.html:163,330-334`, `app/ponto/services/ausencia.py:831-846`
- A identidade permanece igual. A porta aprova os 60 minutos e aceita o período antigo, pois sua validação não compara duração e minutos. O rateio financeiro consome os minutos gravados. `app/ponto/services/ausencia.py:983-986,1267-1282,1317-1320`, `app/folha/export.py:121-143`
- RED: ampliar `test_RED_confirmacao_vence_com_outra_peca_ou_linha` com alteração exclusiva dos minutos. Causa anterior à obra, ainda presente na delimitação da confirmação da volta 2. `app/ponto/tests/test_painel_aprova_com_confirmacao.py:155-173`

**B3 — Regressão na aprovação de intervalo com períodos heterogêneos.**
- Sobre intervalo legado, ter raiz atraso de 30 minutos e filha falta de dia inteiro. Aprovar somente a raiz pelo lote, declarar seu período, cancelar e reverter sua rejeição. O período permanece gravado. `app/ponto/views.py:2392-2400,2861-2882,2948-2963`, `app/ponto/services/ausencia.py:1589-1604`
- Abrir o painel da filha e clicar Aprovar. Antes, os campos dependiam da filha inteira. Agora vêm preenchidos com as horas da raiz parcial. O POST aplica essas horas também à filha, cuja validação recusa, desfazendo a aprovação integral. A saída humana exige limpar os campos. `app/templates/ponto/partials/painel_ausencia.html:328-334`, `app/ponto/views.py:2814-2825`, `app/ponto/services/ausencia.py:1267-1276`
- RED: ampliar `test_RED_filha_aberta_depois_do_lote` com raiz reaberta, parcial, e filha inteira. Cobrar aprovação pelo formulário renderizado. Regressão desta volta. `app/chamados/tests/test_resolver_decide.py:858-880`

**B4 — Painel confirma dias que ficaram fora da apresentação do intervalo.**
- Em intervalo legado, editar a filha falta com documento para abranger os dias 2 e 3, mantendo a raiz no dia 1. A edição preserva o vínculo e grava o novo fim. `app/ponto/services/ausencia.py:278-290,831-846`
- O painel apresenta intervalo de 1 a 2, dois dias, e o motivo da filha identificado pelo dia 2. O dia 3 consta somente da identidade oculta e será aprovado e computado na folha. `app/templates/ponto/partials/painel_ausencia.html:50,105-117,338`, `app/ponto/services/ausencia.py:981-986`, `app/folha/export.py:121-143`
- RED: ampliar `test_RED_filha_com_documento_e_confirmacao_legada` com filha que possui `data_fim`, cobrando apresentação dos três dias antes do POST. Defeito anterior à obra que permanece na promessa D-4/D-6. `app/ponto/tests/test_painel_aprova_com_confirmacao.py:123-137`

## FILA

- **F1 — RESOLVER-CONFIRMACAO-VENCIDA.** A gaveta reabilita o formulário vencido após recusa. Reabrir recupera a pergunta. `app/templates/chamados/partials/_js_resolver.html:351-367`
- **F2 — AUSENCIA-ORIENTACAO-CORRIGIR.** A frase ainda cita Corrigir, conforme exceção P-4. `app/ponto/services/ausencia.py:949-950`
- **F3 — AUSENCIA-LOTE-RESULTADO.** A mensagem reúne bloqueios diferentes sob anexo com tipo que desconta. `app/ponto/views.py:2415-2425`
- **F4 — AUSENCIA-PREVIA-FILHA.** Documento próprio permanece inacessível pela prévia e download, que servem a raiz. `app/ponto/views.py:2140-2148`, `app/chamados/services/resolver_caso.py:155-159`
- **F5 — AUSENCIA-C13-TRILHA.** Separar releitura do tipo para notificações da validade da confirmação. O mock ainda aceita descrição referente ao tipo anterior. `app/ponto/tests/test_lost_update_ausencia_c13.py:51-84`
- **F6 — AUSENCIA-CATALOGO-CONCORRENCIA.** Investigar alteração do efeito ou exigência documental durante a decisão. O cadastro tem trava própria e cache de 60 segundos. Garantia temporal entre processos [nao verificado]. `app/ponto/services/ausencia.py:2053-2080`, `app/ponto/catalogo/ausencias.py:259-287`

## RESPOSTAS 1 A 11

**1. Quatro bloqueios anteriores.** Os cenários específicos estão corrigidos por leitura.
- B1 anterior: filha sem documento entra na pergunta com documento efetivo e tipo próprio. `app/ponto/services/ausencia.py:970-980`
- B2 anterior: filha esperando documento impede aprovação integral. Raiz decidida permite decidir pela filha aberta. `app/ponto/services/ausencia.py:970-973`, `app/ponto/views.py:2807-2809`
- B3 anterior: a gaveta retorna antes da consulta para quem somente visualiza. `app/chamados/services/resolver_caso.py:173-175`
- B4 anterior: o teste voltou a renderizar o trecho real com contexto completo e ambas as permissões. `app/folha/tests/test_os6_botao_do_dia_c6.py:349-365`
- A classe de validade da confirmação continua aberta pelos bloqueios deste laudo. Trocas de tipo, data ou nome da peça vencem a identidade enquanto permanece motivo impeditivo. Filha decidida sai do conjunto. Dois cliques no mesmo alvo são protegidos pela releitura do estado. `app/ponto/services/ausencia.py:970-986,1174-1178`, `app/ponto/views.py:2793-2813`

**2. Trava e `None`.** O painel aceita `None`. Na gaveta, a guarda anterior consulta a mesma instância. No POST, `abrir_decisao_individual` atualiza a instância sob trava e recusa estado fechado antes da pergunta. `app/ponto/views.py:2098-2103,2806-2807`, `app/chamados/services/resolver_caso.py:150-175`, `app/ponto/services/ausencia.py:130-142,1174-1178`
- Edição, anexo, decisão e vencimento de prazo das irmãs do mesmo colaborador passam pela trava dos donos. O catálogo possui a ressalva F6. `app/ponto/services/ausencia.py:117-142,379,804,1298,1467`, `app/chamados/models.py:3311`

**3. Conjunto escrito.** A pergunta e o POST usam exatamente a mesma lista, com exclusão das decididas. A ordem mudou, pois agora a raiz vem primeiro, seguida das filhas por PK. O laço anterior usava a ordenação padrão do modelo, por data decrescente. `app/ponto/services/ausencia.py:970-971`, `app/ponto/views.py:2822`, `app/ponto/models.py:834`, `x_3_esta_volta.patch` (trecho removido de `app/ponto/views.py:2809`).

**4. Documento em memória.** A cópia recebe somente o nome. O gate consulta presença do documento, tipo, efeito e autoria. A gravação percorre as instâncias originais e relê cada uma. `app/ponto/services/ausencia.py:926-963,975-983,1298-1316`, `app/ponto/views.py:2822-2825`

**5. Transporte.** JSON serializado com escape Unicode padrão, interpolado em atributo HTML escapado. Ambas as telas enviam o valor do campo, e a gaveta usa `FormData`. Compatível por leitura com acentos e aspas. Execução efetiva no navegador [nao verificado]. `app/ponto/services/ausencia.py:986`, `app/templates/ponto/partials/painel_ausencia.html:326`, `app/templates/chamados/partials/_resolver_pessoa.html:129,145`, `app/templates/chamados/partials/_js_resolver.html:307-311`

**6. Trilha e mensagem.** A descrição aceita texto composto. Auditoria exibe e pesquisa a descrição. Campo lê a transição estruturada do estado. Nenhum consumidor literal da frase antiga encontrado no código de produção pesquisado. `app/core/models.py:299`, `app/core/views.py:720`, `app/templates/core/log_auditoria.html:56-73`, `app/core/atos_de_gestao.py:329`, `app/ponto/views.py:2833`

**7. Chamadores.** Ficha, lista e conversa encaminham ao registro. Gaveta e painel enviam a nova confirmação. Lote conserva o gate sem confirmação. API examinada cria ausências e recebe documentos. `app/templates/colaboradores/partials/_calendario_grade.html:110`, `app/templates/ponto/ausencias.html:149,225-235`, `app/templates/chamados/detalhe_local.html:214-219`, `app/chamados/services/resolver_caso.py:188-189`, `app/ponto/views.py:2392-2400`, `app/api/views.py:1810-1842,3043-3100`

**8. Dinheiro.** A propagação conserva os registros abertos do laço anterior. O caso D-8 permite aprovar pela filha utilizando a peça compartilhada, sem gravá-la na filha. Permanecem os problemas de minutos, período e dias descritos em B1–B4. `app/ponto/services/ausencia.py:970-983`, `app/ponto/views.py:2822-2825`, `app/ponto/tests/test_lost_update_ausencia.py:402-417`

**9. Escritores e leitores.**

| Campo | Escritor | Leitor |
|---|---|---|
| `tipo`, `data`, `data_fim`, `dias_corridos`, `minutos` | `app/ponto/services/ausencia.py:654-664,831-846` | `app/ponto/services/ausencia.py:980-983`; `app/folha/export.py:95-143` |
| `documento` | `app/ponto/services/ausencia.py:1254-1264` | `app/ponto/services/ausencia.py:937-960,977-983` |
| `documento_referencia` | Produtor histórico [nao verificado] | `app/ponto/models.py:806-810`; `app/ponto/services/ausencia.py:969-970` |
| `registrado_por`, `colaborador` | `app/ponto/services/ausencia.py:654-664` | `app/ponto/services/ausencia.py:957-960` |
| `efeito`, `exige_documento` | `app/ponto/views_tipos_ausencia.py:64-76`; `app/ponto/services/ausencia.py:2053-2080` | `app/ponto/catalogo/ausencias.py:298-300,463` |
| `status`, `prazo_documento`, carimbos | `app/ponto/services/ausencia.py:1208-1224,1338-1355` | `app/ponto/models.py:716-746` |
| `hora_ini`, `hora_fim` | `app/ponto/services/ausencia.py:1279-1282` | `app/templates/ponto/partials/painel_ausencia.html:330-334`; `app/ponto/turnos.py:2709-2739` |
| `confirmar_desconto`, `confirmado` | `app/ponto/services/ausencia.py:983-986`; `app/ponto/views.py:2811` | `app/ponto/views.py:2825,2831-2833`; `app/ponto/services/ausencia.py:1311` |

**10. Testes e acerto final.** [nao verificado]
- `lost_update_ausencia` conserva aprovação integral e amplia para ambos os alvos, ausência de cópia persistida e de trilha indevida. `app/ponto/tests/test_lost_update_ausencia.py:402-417`
- C13 conserva foto desatualizada, tipo final, push e FCM. A limitação antiga da cobrança da trilha permanece na F5. `app/ponto/tests/test_lost_update_ausencia_c13.py:51-84`
- C15 condiciona a injeção da corrida à consulta real da porta. Conserva recusa, linhas, trilhas e ausência de notificações. `app/ponto/tests/test_lost_update_ausencia_c15.py:57-85`
- O teste do painel usa uma ausência própria para o leitor, permitindo que a retirada da guarda realmente produza chamada ao gate. `app/ponto/tests/test_painel_aprova_com_confirmacao.py:139-153`
- C16, campo e OS6 conservam respectivamente recusa fora do atomic, histórico de gestão e guarda dos dois formulários. `app/ponto/tests/test_lost_update_ausencia_c16.py:33-77`, `app/core/tests/test_painel_campo.py:346-365`, `app/folha/tests/test_os6_botao_do_dia_c6.py:349-365`
- D-6 pode perder individualmente `data` ou `data_fim` da identidade sem o RED atual detectar. D-4 não tem cobrança do período heterogêneo nem da expansão do range legado. D-2 não cobra explicitamente precedência entre duas peças distintas. `app/ponto/tests/test_painel_aprova_com_confirmacao.py:155-173`, `app/chamados/tests/test_resolver_decide.py:858-880`

**11. Regra repetida e regressão.** A pergunta comum eliminou a duplicação do conjunto consultado e escrito. Permanecem B1–B4, particularmente a regressão de período introduzida nesta volta. `app/ponto/services/ausencia.py:966-987`, `app/ponto/views.py:2806-2825`

## NAO VERIFICADO

- A cópia não contém `.git`. HEAD, igualdade da produção com `b2f9f7a6c`, diff exato dos três acertos e contagem final independente [nao verificado].
- O construtor declarou 178 entradas e 88 saídas, saldo de 90. `x_5_o_que_o_construtor_diz.md` [nao verificado independentemente].
- O anexo x_7 apresenta 13 mutantes nomeados, com o último sobrevivente no commit anterior. Novo recorte, RED contra a base, demais mutantes e suíte integral [nao verificado]. [nao verificado]
- A sonda informa 228 raízes abertas, 92 recusadas em 58 colaboradores, 84 aguardando decisão e oito aguardando documento. Registra 2.170 raízes aprovadas desde 16/09 e nenhuma confirmação na trilha. `x_8_medida.txt:3-17`
- Incidência dos bloqueios em produção, valor monetário realizado, revisão de conteúdo mantendo o mesmo nome de arquivo e aplicativo externo [nao verificado].
- Nenhum teste executado nesta leitura. [nao verificado]

## 27/12 11:30 · sessao cfd2b9023e71 · CENTRAL-DE-ACAO-LISTA-F3 · verificador · origem=Code

RESUMO: bloqueia 5 | fila 3 | commit 6a1d9cb0159ba582356424414befaa2f1b276579 | proximo: corrigir bloco 1 | onde: app/chamados/services/lista_resolver_lavrada.py:402

## Bloqueios

**B1 — Aviso posterior ao relógio recebe baixa prematura.**
- Iniciar `consumir_avisos_resolver --apply` antes da meia-noite de 20/12. Durante a primeira publicação, gravar retrato HE da competência 01/2027 e seu aviso. A segunda fotografia pode confirmar esse aviso usando o dia anterior, quando janeiro ainda está fora da janela. `app/chamados/services/lista_resolver_lavrada.py:99,402-445`, `app/ponto/janelas.py:36-45`.
- RED: duas conexões, virada controlada entre seleções. Exigir aviso pendente ou publicação correta da HE, com confirmação posterior à criação. Hoje o comando captura `agora` uma única vez. `app/chamados/management/commands/consumir_avisos_resolver.py:18-19`.

**B2 — Escopo dia perde HE existente na fonte viva.**
- O alcance procura vínculos, células, perguntas, chamados e linhas anteriormente lavradas. Falta procurar pessoas nos retratos HE daquele dia. `app/chamados/services/lista_resolver_lavrada.py:377-399`.
- RED: reutilizar a montagem de HE real da F2, sem chamado, vínculo, célula ou projeção anterior. Emitir aviso exclusivamente de dia e executar `consumir_avisos_resolver --apply`. Exigir a linha HE publicada junto da confirmação. A montagem de teste e o leitor admitem esse caso. `app/chamados/tests/test_resolver.py:47-61,83-98`, `app/chamados/tests/test_lista_resolver_lavrada.py:81-90`.

**B3 — Perda da sessão permite continuar sem a advisory.**
- Consumidor A seleciona avisos, perde a conexão PostgreSQL durante a publicação e sofre rollback. Se a conexão for restabelecida para contabilizar a falha, A continua o laço sem readquirir a trava. B pode deter a advisory nesse intervalo. A verificação da perda ocorre somente na saída. `app/chamados/services/lista_resolver_lavrada.py:43-64,431-458`.
- RED: terminar o backend de A após a seleção, adquirir a trava em B e exigir que A preserve os demais pendentes sem publicar novamente. Recuperação efetiva da conexão nesse cenário [nao verificado].

**B4 — O orçamento de 45 segundos não limita a corrida inteira.**
- O timeout SQL recebe o saldo no início da fotografia e vale individualmente para cada statement. Além disso, contabilização de falha, purga e diagnóstico executam fora desse timeout. `app/chamados/services/lista_resolver_lavrada.py:248-249,431-467`.
- RED: executar o comando com orçamento reduzido e outra conexão mantendo uma linha elegível à purga travada. Exigir término dentro do orçamento, preservando a linha e as publicações concluídas. `app/chamados/services/lista_resolver_lavrada.py:417-419,461`.

**B5 — R11 incompatível com o backend da suíte normal.** [nao verificado]
- O teste usa `schema_context`, dependente do backend tenant-aware. A suíte utiliza PostgreSQL Django convencional. `app/chamados/tests/test_avisos_resolver.py:191-222`, `app/config/settings/ci.py:8`, `app/config/settings/ci_tenants.py:11`, `bin/suite.sh:896`.
- Prova prevista: executar `AvisosResolverTest.test_r11_schemas_independentes` com `--settings=config.settings.ci`. O teste precisa exercitar os dois schemas no backend efetivamente utilizado. Execução [nao verificado]. [nao verificado]

## Respostas às dez perguntas

1. **Transação:** os dois savepoints isolam falhas recuperáveis do INSERT. Rollback exterior desfaz o aviso. Uma transação previamente condenada continua condenada. Em autocommit, cabe à porta emissora reunir fato e aviso no atomic mínimo dos blocos 2 e 3. `app/chamados/services/lista_resolver_lavrada.py:322-347`.

2. **Baixa:** publicação e confirmação dos IDs selecionados compartilham a mesma transação. Aviso concorrente permanece disponível para outra fotografia. A ressalva é o relógio anterior ao aviso, conforme B1. `app/chamados/services/lista_resolver_lavrada.py:434-448`.

3. **Alcances:** pessoa, HE, chamado e pergunta fecham relações atuais e testemunhadas pela projeção. Empresa e competência incluem cadastro, projeção anterior e retratos HE. Posto, praça, escala e ausência expandem por relações cadastrais. Dia tem a lacuna B2. Frota e conjuntos acima de 500 promovem publicação integral. `app/chamados/services/lista_resolver_lavrada.py:67-93,350-399`. Preservação dos alcances antigos pelos futuros produtores [nao verificado].

4. **Falhas:** primeiro erro marca o lote; retries passam individualmente pela ordem de criação. A quinta tentativa termina em falha. Avisos novos com carimbo posterior não ultrapassam indefinidamente os antigos. Um aviso demorado pode consumir o orçamento das cinco corridas. Erro persistido usa códigos fechados. `app/chamados/services/lista_resolver_lavrada.py:402-414,446-458`, `app/chamados/models.py:5829-5831`.

5. **Trava:** reentrada normal na mesma conexão é recusada. A chave inclui o schema e o desbloqueio conserva a chave adquirida originalmente. Perda da sessão exige a cura B3 e a prova B5. `app/chamados/services/lista_resolver_lavrada.py:33-64`.

6. **Prazo e simulação:** ultrapassar o prazo antes do commit desfaz a fotografia corrente, incluindo suas baixas. Commits anteriores sobrevivem. Simulação usa `READ ONLY` e evita publicação, confirmação, contabilização persistida de falhas e purga. `app/chamados/services/lista_resolver_lavrada.py:241-253,273-277,434-461`.

7. **Migration:** as novas restrições aceitam os registros válidos da 0063. O DDL exige trava exclusiva durante a migration, incluindo validação das restrições e criação do índice. Duração [nao verificado]. A reversão SQL pode falhar após registros dos novos escopos, comparações ou erro `emissao`. A volta do código deve preservar o esquema aditivo. `app/chamados/migrations/0063_lista_resolver.py:148-179`, `app/chamados/migrations/0064_avisos_resolver.py:8-69`.

8. **Testes:** há asserções comportamentais para rollback, savepoints, agrupamento, concorrência, escrita parcial, retries, retenção e promoção integral. Faltam os REDs dos bloqueios acima. `app/chamados/tests/test_avisos_resolver.py:52-189,256-264`.

9. **Refatoramento F2:** preserva montagem, chave, fechamento dos alcances, comparação, persistência, filtros e retornos históricos. Nenhuma alteração de resultado identificada na inspeção estática. `app/chamados/services/lista_resolver_lavrada.py:67-143,256-308`.

10. **Proibido:** declaração manual fora da grade autorizada. Nenhuma alteração identificada de motor, juiz, origem financeira, EventoCelula, leitor da tela ou segundo escritor. `app/config/crons.py:849-852`, `app/core/portas.py:249-250`, `app/chamados/services/lista_resolver_lavrada.py:96-111,322-347`.

## Fila

- **F3/B1:** R12b pode escapar do teste focado porque a última fotografia vazia invalida o cache na entrada. A prova da F2 cobra também a saída normal e excepcional. Incluir essa cobertura no recorte do mutante. `app/chamados/tests/test_avisos_resolver.py:228-246`, `app/chamados/tests/test_reconstruir_lista_resolver.py:300-312`.
- **F3/B2–B3:** conferir ausência de vazamento pelo logger quando a emissão for chamada dentro de um `except` exterior. O erro técnico é sanitizado, mas o logger usa `exc_info=True`. Caminho produtor pertinente [nao verificado]. `app/core/observ.py:73-82`, `app/chamados/services/lista_resolver_lavrada.py:311-347`.
- **F2/F3:** permanece a vinculação incompleta das provas de idempotência à matriz automática. `app/core/contratos_estruturais.py:505-510`.

**[nao verificado]:** identidade Git da cópia, execução dos REDs, resultado dos defeitos plantados, duração da migration, vazão, dados efetivos de produção e portões do pouso. Esta leitura é exclusivamente estática do bloco 1. [nao verificado]

## 27/12 11:30 · sessao 15497a0912ff · CENTRAL-DE-ACAO-LISTA · verificador · origem=Code

RESUMO: bloqueia 2 | fila 5 | commit 871cec559d3619427b09d635af266d6a85a2d8e0 | proximo: voltar ao Ronald pelo teto | onde: app/chamados/services/resolver.py:192

## BLOQUEIOS

**B4 — Ainda podem aparecer lado em Resolver e resposta com traço.**
- Reprodução: um administrador recusa uma resposta. A recusa recebe seu carimbo, mas a transação ainda está aberta. Outro administrador abre a Resolver. A partição encontra a resposta anterior, registra seu instante em `lidas` e classifica em Resolver. A recusa termina antes da consulta de `com_resposta`. Como seu carimbo antecede o `agora` da página, a pergunta pode ficar fora das candidatas. A linha sai com traço. `app/chamados/views_resolver.py:405`, `app/chamados/services/disputa_emissao.py:1858,1871`, `app/chamados/services/raiox.py:167`, `app/chamados/services/resolver.py:189-195`
- RED necessário: ampliar `test_resposta_e_lado_leem_o_mesmo_instante_da_particao` com duas transações, entregando a recusa carimbada antes da abertura somente depois da partição. Cobrar texto e antiguidade anteriores. O teste atual usa recusa carimbada depois da abertura. `app/chamados/tests/test_resolver_lista_autoridades.py:89-128`
- Classificação: bloqueio anterior parcialmente curado. O caso de origem ainda admite dois momentos na mesma linha. `app/chamados/services/resolver.py:192-195`

**B8 — A continuação perdeu a ordem da fotografia atualizada.**
- Reprodução: A é a última pessoa da página e tem dois casos. Com aviso de lista desatualizada, decidir um deles e atrasar a releitura da gaveta. Outra pessoa D ganha um caso posterior. Atualizar a lista, que agora contém A e D. Outro administrador decide o caso restante de A. Entregar a releitura de A, vazia. `reler` conserva os seguintes capturados quando A era a última e anuncia fim de página, embora D esteja depois. `app/templates/chamados/partials/_js_resolver.html:177,291-303,343-358,466-489,752`
- RED necessário: ampliar `test_decisao_durante_busca_coletiva_descarta_a_resposta_velha` com esse percurso, exigindo abertura de D. A volta 2 recalculava a próxima pessoa quando a fotografia mudava, conforme o trecho removido de `reler` em x_4. `app/core/tests/test_smoke_resolver_portas.py:623`, `app/templates/chamados/partials/_js_resolver.html:482`
- Classificação: bloqueio nascido nesta volta. Regressão da continuação após atualização da lista, com pessoa posterior ignorada. `app/templates/chamados/partials/_js_resolver.html:468,488`

## FILA

Conservados os cinco saldos anteriores, com destino CENTRAL-DE-ACAO-LISTA-DEPOIS. Registro no BACKLOG [nao verificado].

- F1. Espera encoberta pela gaveta. `app/templates/chamados/partials/_js_resolver.html:30`
- F2. Recarga atravessando mudança de competência. `app/chamados/views_resolver.py:274`
- F3. Marcador de paginação com PKs dispersas. `app/chamados/views_resolver.py:90`
- F5. Custo crescente por competências e perguntas sem data. `app/chamados/juizes.py:2717,2865`
- F6. C14 coletivo pode ter dia e fonte diferentes na mesma competência. `app/chamados/juizes.py:2742`

## RESPOSTAS

**1.** Com atos imediatamente visíveis e relógio crescente, a primeira resposta e a nova resposta ou correção anteriores à leitura dos créditos entram na composição. Posteriores à leitura ficam fora do horizonte escolhido. Recusa anterior registra `None`, suprimindo a resposta. Recusa posterior conserva a anterior. Durante a partição vale a leitura de `_vivas`, ressalvado B4. Lista e `primeiro` da gaveta usam o mesmo mecanismo. `app/chamados/services/raiox.py:155-167`, `app/chamados/services/resolver.py:189-212,246,269`, `app/chamados/views_resolver.py:250,268`
A gaveta aberta também consulta novamente as perguntas e seus atos para montar a fala e os botões. Essa leitura continua podendo ser posterior à linha. `app/chamados/views_resolver.py:319,340`, `app/chamados/services/resolver_caso.py:97,300,316`

**2.** Uma pergunta validada ou excluída por materialização fica fora de `lidas`. Perguntas cujo destino e container estão fora dos vivos também. O filtro dos créditos antecede a separação por lado e verbo. Uma pergunta de outro lado ou de chamado vivo sem verbo pode portanto estar no dicionário. `app/chamados/services/raiox.py:71,87,150-177`, `app/chamados/models.py:4279`, `app/chamados/services/verbos.py:34-48`
Ausência da chave conserva o horizonte anterior, `agora`. A âncora continua sendo destino ou container. Respostas históricas podem aparecer em Cobrar, comportamento expressamente coberto antes desta volta. `app/chamados/services/resolver.py:192,198`, `app/chamados/services/fio.py:98`, `app/chamados/tests/test_resolver_lista.py:283-304`

**3.** O desempacotamento das seis colunas está restrito a `creditos_perguntas`. Os consumidores continuam recebendo dois conjuntos ou o mapa e as contagens da partição. `app/chamados/services/raiox.py:152-177`, `app/chamados/services/verbos.py:34`, `app/chamados/services/fio.py:756`, `app/chamados/management/commands/medir_passivo_slot_celula.py:206`
A coluna PK entra no mesmo SELECT. Não há consulta adicional introduzida nesse caminho. Plano SQL, custo efetivo e igualdade medida [nao verificado].

**4.** O zero resolve a virada da meia-noite quando chega uma resposta legítima depois da abertura. Também absorve qualquer data futura, inclusive abertura de Pedido e dia de HE. `app/chamados/services/resolver.py:227-232`
Há incompatibilidade estática com o cenário de resposta futura do teste anterior, que exige `Não, 1` antes do carimbo seguinte. O novo horizonte pode escolher `Sim, 0`. `app/chamados/tests/test_resolver_lista.py:260-274` Resultado executado e ocorrência real de datas futuras [nao verificado].

**5.** O B6 original está curado quando sobrevivem os IDs capturados. Removida B, encontra C. B ainda gravando produz aviso. Busca explícita bem-sucedida descarta a continuação. Falha a executa enquanto a gaveta estiver visível. A releitura da gaveta fechada pode atualizar a lista sem trocar a pessoa aberta. `app/templates/chamados/partials/_js_resolver.html:181-184,224-226,337-358,479-488`
Próxima pessoa durante a própria gravação fica travada. A atualização automática durante a releitura tem a regressão B8. `app/templates/chamados/partials/_js_resolver.html:562-565,698-711`

**6.** Uma pessoa só, paginação explícita e recarga conservam o percurso anterior por leitura estática. Atualização no meio admite B8. `app/templates/chamados/partials/_js_resolver.html:20-28,179-188,366-391,482-489`, `app/core/tests/test_smoke_resolver_espera.py:229`

**7. Escritores e leitores**

- `respondida_em`, `resposta_colab`: resposta, correção, carimbos e reabertura escrevem pela sequência e projeção. Crédito lê o par da coluna; composição lê os atos. O carimbo do ato pode anteceder sua visibilidade na consulta, raiz de B4. `app/chamados/services/disputa_emissao.py:1702,1736,1834,1871,1935,1970`, `app/chamados/models.py:3888,3951,5031,5303`, `app/chamados/services/raiox.py:163`
- `lidas`: lista e gaveta inicializam, crédito preenche, `com_resposta` consome. Guarda instante ou `None`, insuficientes para identificar integralmente a resposta lida. `app/chamados/views_resolver.py:250,268`, `app/chamados/services/resolver.py:192,246,269`, `app/chamados/services/raiox.py:167`
- `resposta_em`: composição escreve, apresentação usa para antiguidade. `app/chamados/services/resolver.py:209,229-230`
- `esperando_desde`: apresentação escreve, teste compara. A espera exibida deriva do mesmo `desde`. `app/chamados/services/resolver.py:231-232`, `app/chamados/tests/test_resolver_lista.py:281,303`
- `dataset.seguintes`: releitura escreve, `seguintesDaGaveta` lê para rótulo e botão. `app/templates/chamados/partials/_js_resolver.html:297-299,491,680,711`
- `continuacao`: `avancar` escreve, instalação explícita descarta, `encerrarBusca` consome. Guarda a ordem antiga, causando B8. `app/templates/chamados/partials/_js_resolver.html:181,224-226,340`

**8.** D1-D4 e D8 têm asserções pertinentes para o par, horizonte, lista, gaveta, meia-noite e consultas. Falta a transação tardia de B4. `app/chamados/tests/test_resolver_lista_autoridades.py:89-159`
D5-D7 e D9 cobrem remoção de B, espera por B e fim real. Falta a fotografia substituída de B8. D10 reaproveita testes da gaveta isolada. `app/core/tests/test_smoke_resolver_lista.py:372-433`, `app/chamados/tests/test_resolver_decide.py:1279,1398`

**9.** Pelo diff fornecido, os proibidos de x_1 foram respeitados. A volta altera leitura e continuação, sem escrita persistente nova, ponto novo na tela ou alteração da infraestrutura de smoke. As duas proteções da gaveta isolada são adicionais aos dois consertos. `app/chamados/services/raiox.py:167`, `app/chamados/services/resolver.py:184`, `app/templates/chamados/partials/_js_resolver.html:25,27,337` Identidade e teto efetivo do diff [nao verificado].

## NAO VERIFICADO

REDs, mutantes, recorte, suite inteira, navegador, desempenho, plano SQL, isolamento efetivo e dados atuais de produção [nao verificado]. A leitura foi estática, com uma janela de 141 linhas em `app/chamados/services/raiox.py:45` acima do limite solicitado. Nenhum arquivo foi gravado.

## 27/12 11:29 · sessao 3fbd8d50a178 · RECUSA-DO-ADMIN-DIZ-O-QUE-FAZER · leitura · origem=Code

RESUMO: achado | proximo: reduzir o diff nas três saídas do copiloto | onde: app/core/views_ia.py:959
DECISAO: reduzir | lei: CLAUDE.md:231-234,277-281

## 1. O que cabe no teto

- **(a) Reduzir.** Preservar o enriquecimento nas telas administrativas e restaurar as frases do copiloto cabe numa retirada localizada de 14 linhas, com sete inserções. O corte original autoriza a melhoria das portas administrativas. `app/docs/CORTES.md:696`
- **(b) Encerrar.** É a saída prevista pela lei se a redução também bloquear. `CLAUDE.md:280-283`
- **(c) Subir inteira.** Vedado pelo PRINCIPIO. O diff amplia os fatos expostos pelo histórico compartilhado. `CLAUDE.md:166-171`, `app/templates/core/_copiloto.html:141-166`

DECIDIDO PELA LEI CLAUDE.md:231-234,277-281: reduzir ao que cabe no teto | contestavel.

## 2. Censo das portas

Comparação da cópia, que contém as frases antigas, com o diff x_3 fornecido. Identidade Git da candidata [nao verificado].

| Tela ou consumidor | Chamador | Frase nova com x_3? |
|---|---|---|
| DP — Lançar ausência | `app/ponto/views.py:2572,2604` | Sim |
| DP — Editar ausência | `app/ponto/views.py:3015,3047` | Sim |
| DP — Aprovar individual | `app/ponto/views.py:2821,2854` | Formatador presente, mas o serviço recusa por estado, documento e período. `app/ponto/services/ausencia.py:1260-1308` |
| DP — Aprovar lote | `app/ponto/views.py:2396,2409` | Não |
| DP — Editar período | `app/ponto/views.py:2874-2877` | Não |
| DP — Rejeitar/cancelar individual e lote | `app/ponto/views.py:2441,2478,2910,2950` | Não |
| DP — Reverter rejeição | `app/ponto/views.py:2762-2767` | Formatador presente; reabertura explícita sem veto de sobreposição. `app/ponto/services/ausencia.py:1545-1577` |
| Resolver dia — espelho/calendário/chamados | `app/ponto/views.py:3635-3644`, `app/templates/chamados/partials/_resolver_pessoa.html:155` | Sim |
| Copiloto — prévia | `app/core/views_ia.py:959-962` | Sim |
| Copiloto — confirmação | `app/core/views_ia.py:1017-1022` | Sim |
| Copiloto — declaração de falta | `app/core/views_ia.py:796-807` | Sim, indiretamente |
| PWA — Submeter ausência | `app/ponto/views.py:2713-2722` | Não |
| Aplicativo — API | `app/api/views.py:1810-1836` | Não |
| Gestão de Férias — espelhamento | `app/ponto/services/ausencia.py:1646-1664` | Não |
| Chamados — materialização de respostas | `app/chamados/services/materializacao.py:1131,1170` | Não |
| Regularização de retorno — tela e API | `app/ponto/views.py:3448`, `app/api/views.py:2848`, `app/ponto/services/regularizacao.py:116` | Não |

Chamadores operacionais adicionais: `app/ponto/management/commands/marcar_abandono_provisorio.py:104`, `app/ponto/management/commands/rederivar_minutos_h06_comp11.py:171`.

**O caminho indireto:** `_aplicar_declaracao` → `declarar_dia` → `_escrever_falta` → `veredito_celula` → `criar_ausencia`. A recusa volta por `ValueError`, `recusados` e `frase_do_lote`. `app/core/intake.py:92`, `app/ponto/services/declarar_dia.py:186-189,243-248,277-279`, `app/ponto/services/veredito_celula.py:625-631`

O próprio Resolver já distingue sua chamada da declaração interna pelo parâmetro `motivo`, inclusive quando vazio. Basta usar essa distinção existente para conservar a apresentação administrativa. `app/ponto/services/veredito_celula.py:494-499`, `app/ponto/views.py:3634-3638`

**Outro caminho:** o log recebe o texto enriquecido, mas sua ferramenta Haiku devolve contagem por usuário, sem o motivo. A consulta de ausências do copiloto também é preexistente e independente da recusa. `app/core/respostas.py:164-166,199-201`, `app/core/recusa_critica.py:108-129`, `app/api/views_mensageria.py:764-783,1886-1889`

Após a redução, nenhum outro transporte automático dos fatos acrescentados para o histórico compartilhado foi identificado. Exposição por abas antigas, mensagens pendentes ou outros mecanismos do navegador [nao verificado].

## 3. O que o copiloto já revela

- Prévia: tipo e data inicial da outra ausência. `app/ponto/services/checar_ausencia.py:36-38`
- Confirmação: tipo, data inicial e final, quando existente, e orientação para procurar o DP. `app/ponto/services/ausencia.py:599-603,638-642`
- Veto de precedência: também o nome do colaborador. `app/ponto/precedencia.py:550-554`
- Declaração de falta/folga: o texto antigo desse veto já é transportado integralmente. `app/ponto/services/declarar_dia.py:128-132`

A exposição preexistente permanece. `app/templates/core/_copiloto.html:141-188`

## 4. Quanto afeta

Em oito dias, 21 de 2.481 pares IP+navegador estavam associados a múltiplas contas (0,85%). Sete POSTs HTTP 200 do copiloto, quatro contas usuárias e um de quatro pares associado a múltiplas contas (25%). `x_6_medida.txt:1-6`, conforme x_5.

A sonda de permissões relatada em x_2 registra 745 contas ativas, 26 com as permissões examinadas e zero dessas sem `ver_ausencias`. Conferência independente [nao verificado].

Caso nominal col298, #5209 × #5210. `app/docs/CORTES.md:696`. Colaboradores afetados, dias, minutos por competência, exposição consumada e prova de impacto inferior a dez colaboradores [nao verificado]. Aplica-se `CLAUDE.md:251-267`.

## 5. Pedido pronto para o construtor

**PAPEL:** construir  
**OBRA:** RECUSA-DO-ADMIN-DIZ-O-QUE-FAZER — redução final às saídas administrativas.  
**APETITE:** uma passada de retirada, teto de 21 linhas alteradas de produto (+7/−14) e 60 de testes. Nenhuma volta de desenho. `CLAUDE.md:280-281`   [nao verificado]
**BASE:** @H@  
**COPIA:** @W@  
**CASO-DE-ORIGEM:** col298 #5209 × #5210, 28/10 → DP recebe os fatos do veto e como resolver. Copiloto conserva a frase anterior. `app/docs/CORTES.md:696`

**ARQUIVOS:** `app/core/views_ia.py`, `app/ponto/services/checar_ausencia.py`, `app/ponto/services/veredito_celula.py`, `app/ponto/services/ausencia.py`, `app/ponto/tests/test_recusa_diz_o_que_fazer.py`, `app/ponto/tests/test_veredito_view.py`. Os testes da candidata constam do laudo x_2, sua cópia integral [nao verificado].

**leitores:**

- DP — `app/ponto/views.py:2604,2767,2854,3047,3643`
- Copiloto — `app/core/views_ia.py:807,961,1022`
- Histórico — `app/templates/core/_copiloto.html:153-166,175-178`

**escritores:**

- Juízes existentes — `app/ponto/precedencia.py:166,550`, `app/ponto/turnos.py:2946,2980`
- Porta única — `app/ponto/services/ausencia.py:388,793,1260`
- Texto persistido — `app/templates/core/_copiloto.html:142-146`

**decisoes:**

- D-1. Reverter os hunks de `views_ia.py` do x_3. −4/+2. `app/core/views_ia.py:959,1020-1022`
- D-2. Reverter integralmente o hunk de `checar_ausencia.py`. −4/+2. `app/ponto/services/checar_ausencia.py:15,35-40`
- D-3. No Resolver, aplicar o formatador somente quando `motivo is not None`, distinção já documentada entre POST e declaração interna. −1/+1. `app/ponto/services/veredito_celula.py:494-499,630`
- D-4. Retirar o parâmetro `ausencia=None` e o ramo exclusivo da prévia em `mensagem_recusa_admin`, mantendo os atributos da exceção. −5/+2. `app/ponto/services/ausencia.py:78-88` (x_3). Órfão sai pela L-111. `CLAUDE.md:172`

**RED — trecho literal antes → depois; plantar a inversão de cada correção:**

- Prévia: `erros.append(mensagem_recusa_admin(None, usuario, ausencia=conflito))` → `erros.append('ja existe %s em %s.' % (conflito.get_tipo_display(), conflito.data.strftime('%d/%m/%Y')))`. `app/ponto/services/checar_ausencia.py:38`
- Confirmação: `'Nao lancou: %s' % msg` → `'Nao lancou: %s' % e`. `app/core/views_ia.py:1022`
- Declaração: `erros.append('ausencia: %s' % mensagem_recusa_admin(e, autor))` → `erros.append('ausencia: %s' % (mensagem_recusa_admin(e, autor) if motivo is not None else e))`. `app/ponto/services/veredito_celula.py:630`
- Cobrar as três frases antigas literais pela porta do copiloto, inclusive veto surgido após a prévia. Conservar o RED positivo da criação, edição e Resolver administrativo. `app/core/urls.py:18`, `app/ponto/views.py:3635-3644`

**perguntas de lei:** 0. `CLAUDE.md:197-206,231-234`

**PROIBIDO:** nova consulta de sobreposição, juiz, predicado de negócio, mudança de permissão, estado, código HTTP, contadores, histórico do copiloto ou arquivo fora da lista. `CLAUDE.md:10-12,30-31`, `app/docs/LEIS.md:60`

**ENTREGA:** relato com decisões, contagem do diff, REDs, prova do caso de origem, censo e pendências. Pouso condicionado à bateria verde e revisão obrigatória. `CLAUDE.md:40-42,62-70,166-177` [nao verificado]

LEI-AKITA: origem=`app/ponto/services/ausencia.py:519`, testemunha=`app/ponto/precedencia.py:166`, RED=três recusas do copiloto e telas administrativas, quem-mais-le=censo acima, juizes novos=0, padrao=Single Source of Truth. `app/docs/GLOSSARIO.md:11`

_7513 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
