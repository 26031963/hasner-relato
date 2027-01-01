# CODEX-ESTADO

> Ultima resposta processada: **31/12/2026 21:47** · publicado em **31/12/2026 21:55** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 31/12 21:47 · sessao cfc2b92f3f4e · O280 · verificador · origem=Code

RESUMO: bloqueia 4 | fila 7 | proximo: corrigir pendência, pontualidade e alcance das dúvidas | onde: app/ponto/calculador/he_diaria.py:131

**1. Contrato H-1 a H-17** — C = `app/ponto/calculador/`, T = `app/ponto/tests/`.

- H-1 cumprida. Porta exclusiva, parâmetro antigo retirado, empresa previamente carregada. C/noturno.py:39,89, C/cadastro.py:21.
- H-2 cumprida. Declarada e excedente residual ocupam trechos distintos. C/he_diaria.py:127–145.
- H-3 parcial, **bloqueio 1**. A causa distingue consulta vazia de falha, mas a pendência pode ficar subcontada. C/he_diaria.py:74–77,131.
- H-4 cumprida. Recebe a tolerância julgada pela pontualidade. C/pontualidade.py:143, C/he_diaria.py:129.
- H-5 cumprida. CLT integralmente a 50%, CCT com degrau 120. C/he_diaria.py:134, C/periodo.py:170.
- H-6 cumprida. Unidade legal e extensão física distintas. C/he_diaria.py:43–56,122–126.
- H-7 cumprida nos três estados da folga e no tratamento do intermitente. C/he_diaria.py:84–102.
- H-8 parcial, H-9 parcial e H-16 parcial, **bloqueio 4**. As dúvidas têm causa, mas podem apagar números decidíveis. C/noturno.py:67–83.
- H-10 parcial, **bloqueio 3**. Crédito não apaga HE, porém houve regressão do abono integral. C/pontualidade.py:123–135.
- H-11 cumprida. HE100 precede no empate, cota combinada conserva rateio. C/he_diaria.py:37,56.
- H-12 cumprida. Prorrogação exige trabalho na madrugada. C/noturno.py:23,37.
- H-13 parcial, **bloqueio 2**. Reconhece o almoço pelo juiz existente, mas alcança saídas finais legítimas. C/pontualidade.py:109–110.
- H-14 cumprida nos casos obrigatórios. Descanso dentro da identidade conta como gozo. C/intrajornada.py:27,57–74.
- H-15 cumprida. Caso escrito com e sem autorização. T/test_v3_intrajornada_julgada.py:96–99.
- H-17 cumprida. Selo transitivo e censo atualizado. T/test_s5b_porta_unica.py:66–98,683–706, app/core/tests/test_medida_turno_do_par.py:318.

**2. Contas refeitas, em minutos**

| Caso | Regra = código | Referência |
|---|---|---|
| B01 | T420, HE50 60, noturna 60, NL480, atraso líquido 0 | PROMPTS.md:1103, LEIS.md:113, C/he_diaria.py:127–128 |
| B03 07:30 | T510, HE50 90 = 60+30, noturna 90 | PROMPTS.md:1103, C/he_diaria.py:127–145 |
| B07 121 | CLT 121/0, CCT 120/1 | PROMPTS.md:1360, C/he_diaria.py:134–145 |
| B09 | 540×8/7−480 = 137,142857, classes 120/17,142857, noturnas físicas 105/15 | core/regua_cct.py:445, C/he_diaria.py:43–56,122–141 |
| B13 | FT/noturna 240/180, recusada 0/0, pendente 240. N180 nas três | PROMPTS.md:299, C/he_diaria.py:89–102 |
| B15 | 480−60=420, noturna da dobra 240 ou 420 | PROMPTS.md:2956, C/he_diaria.py:25–33,101–102 |
| B16 | CLT 0 de dobra, cláusula ligada 660, N360 | LEIS.md:120, core/regua_cct.py:503–507, C/he_diaria.py:79 |
| B19 | Mapa ausente = dúvida, cota 151 sobre 150 = incompatível | C/he_diaria.py:50–51,82–83 |
| B20 | Ambas as ordens 60/60, noturnas 0/30. Combinada 15/15 | x_4_aval.txt:10, C/he_diaria.py:37–56 |
| H-14 | 630 trabalhados, 30 gozados, 30 indenizados. Partido 510−480=30 HE | LEIS.md:80–82, C/intrajornada.py:25–38 |

**3–6. Achados e regressões**

- **Bloqueio 1:** escala 08–17, pausa 12–13, batidas 08:00/12:00/12:50/17:20, consulta vazia. T510, base490, fora20, supressão10 tolerada, devolução0. Pela regra são 30 minutos pendentes, código publica `max(20,10)=20`. LEIS.md:80,117, C/he_diaria.py:117–132.
- Sem duplicação física entre declarada e excedente. Devolução reduz o excesso, feriado é subconjunto da HE100, folga tem origem distinta. O limite das cotas vale na respectiva unidade, por jornada. C/he_diaria.py:50–69,128–145.
- Turno aberto e par relâmpago permanecem em dúvida. Falha sem ponta adicional permite número conhecido. Folga sem decisão mantém pendência. C/noturno.py:50–54,69–71, C/he_diaria.py:74–94.
- **Bloqueio 2:** escala 08–17, almoço 12–13, pausa comprovada 11:00–11:45, saída final 12:00. Pela L-115, saída final legítima, antecipada limitada a 285 minutos. O novo reconhecimento isolado da última marca produz dúvida mesmo após pausa fechada. LEIS.md:113,158, C/pontualidade.py:109–110.
- **Bloqueio 3:** B14 sem classificação por jornada, com ausência integral aprovada. A BASE publicava desconto zero antes da guarda do dia misto. Agora a guarda devolve `pendente` antes de aplicar o abono. C/pontualidade.py:123–128,159–161, T/test_o280_bateria_da_lei.py:6905,6921.
- B14 classificado corretamente usa o mesmo mapa. Normal630 + folga420 = T1050, teto0, FT420, atraso0. C/pontualidade.py:123–129,154, C/noturno.py:77–95.
- **Bloqueio 4:** no feriado elegível com duas jornadas, recusa expressa e intrajornada indenizada ou indeterminada, a dobra deve ser zero. A guarda `dobra_mista` devolve todas as HE em dúvida antes de exercer a recusa. Também pode apagar o noturno já decidível quando falta classificação e a volta da pausa diverge do marco. C/noturno.py:67–83, C/he_diaria.py:89–90, LEIS.md:117.
- As mudanças de H-12, H-14 e do aviso de teto são autorizadas. Demais regressões além das descritas [nao verificado].

**7–8. Provas**

- Os casos numéricos pedidos têm gabaritos literais coerentes com a regra. T/test_v3_he_diaria_dos_julgados.py:12–126. A execução RED na BASE [nao verificado].
- Placar fornecido: quatro grupos `cura` verdes, com falhas esperadas. Os 17 defeitos foram mordidos após refazer n03. O n03 original sobreviveu. x_7_placar.txt:2–25.
- n03 original: duração sem horário exige ausência de pausa batida, abaixo do piso e descanso entre blocos da mesma identidade. O produtor fornece trecho contínuo nessa situação. Sem caso alcançável identificado em que somente a primeira janela altere número. Fila, pois a segunda chamada foi efetivamente mordida. C/dia_e_pares.py:55–64, C/pausa_janela.py:80–96, C/noturno.py:32–37.

**9. Teto, proibidos e fila**

- Anexo informa 222/222 produto e 190/190 testes. A cópia não contém `.git`, portanto primeira coluna de `git diff --numstat` e hash independente [nao verificado]. [nao verificado]
- Proibidos: o patch fornecido não toca v2, fechamento, folha, espelho, PDF, TXT, competência entregue, telas, migrations ou fatias 11+. Não contém escrita de banco, lei numerada nova ou exceção individual. C/he_diaria.py:72–146, C/noturno.py:39–96, app/ponto/management/commands/diff_calculador.py:95–97. Igualdade paga campo a campo [nao verificado].
- Fila 1. n03 original, deficiência de prova da primeira chamada. C/noturno.py:32.
- Fila 2. Cobertura específica das variantes de escala incerta, intermitente e folga-feriado recusada. T/test_v3_he_diaria_dos_julgados.py:64–79.
- Fila 3. Cadastro do degrau e pergunta da folga-feriado 12x36, obras próprias. app/docs/BACKLOG.md:1056,3468.
- Fila 4. Fatia 9, compensação e exclusão das cotas diárias da HE semanal. x_4_aval.txt:12–19, C/noturno.py:91–95.
- Fila 5. Fatia 10, composição do abono e crédito sobre parte fechada de jornada aberta. app/docs/BACKLOG.md:1787.
- Fila 6. Fatia 11, composição da competência e trabalho órfão. app/ponto/services/fechamento.py:1022.
- Fila 7. F7-O, entrada 04:55 e alcance da prorrogação, antes da troca. C/noturno.py:23, alcance real [nao verificado].



## 31/12 21:47 · sessao 3be793e2d283 · PILULA-UMA-MEDIDA · verificador · origem=Code

RESUMO: verde | fila 1 | proximo: seguir com a subida pelo aval (4) | onde: app/templates/core/_drawer_generico.html:16

**1. Saiu somente o caso B?**

Sim. O recorte retirou a conservação da origem externa do foco e sua conferência na Folha. Permanecem o rótulo, a abertura, a geometria, o modo somente decisão e o fechamento por Esc. `app/ponto/tests/test_smoke_gaveta_ausencia.py:40-47`

As conferências de foco e dos três modos de fechamento em Ausências continuam presentes. `app/ponto/tests/test_smoke_gaveta_ausencia.py:71-75`

**2. Sobrou código sem uso ou quebrou outra gaveta?**

Nenhum achado. A origem do foco continua sendo guardada, consumida e restaurada quando conectada ao documento. A restauração da atribuição direta elimina o erro do calendário, cujo documento simulado não possui `activeElement`. `app/templates/core/_drawer_generico.html:16,41,104-107` e `app/colaboradores/tests/test_volta_calendario_drawer.py:32-39`

A proteção do GPS permanece, inclusive sua conferência contra a resposta atrasada. `app/static/js/geo-colab-map.js:35` e `app/ponto/tests/test_smoke_gaveta_ausencia.py:68-69`

**3. Uso pela pessoa**

- **Ausências:** abertura por clique e Enter, fechamento por X, Esc e fundo, com retorno do foco à linha. `app/templates/ponto/ausencias.html:117-120,205-206` e `app/ponto/tests/test_smoke_gaveta_ausencia.py:71-75`
- **Folha:** os links permitem ativação por teclado e o fechamento permanece disponível. O retorno do foco à origem externa continua na fila, conforme aceito. `app/templates/folha/_retrato_lista.html:60-62`, `app/templates/folha/_retrato_o_que_fazer.html:77-85` e `app/templates/core/_drawer_generico.html:104-116`
- **Gravação:** os formulários e seus destinos permanecem. A prova confere cinco POSTs, os estados finais e as horas gravadas em Ausências. `app/templates/ponto/partials/painel_ausencia.html:26-59,328-353` e `app/ponto/tests/test_smoke_gaveta_ausencia.py:130-133`

Gravação pela Folha e percurso completo com teclado físico [nao verificado].

**4. Placar**

Os 19 defeitos apresentados foram pegos pela conferência indicada, todos com `certo=sim`. Destaque para n3, v2 e v5, referentes ao foco em Ausências, à proteção do GPS e ao calendário. `x_5_placar.txt:10-28`

A `cura_3` caiu inicialmente com uma falha e um erro no mesmo teste de permissões. O resultado repetiu-se na árvore anterior. Com as tabelas, os 68 testes passaram. Os outros sete grupos estavam verdes. `x_5_placar.txt:2-9,30-34` [nao verificado]

A execução integral da suíte [nao verificado]. [nao verificado]

**Fila deste recorte:** somente B, já aceito pelo dono. `app/templates/core/_drawer_generico.html:16,41,104-107`

## 31/12 21:38 · sessao c185aece06f9 · INTERVALO-PELO-ADMIN · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED-CERTO, mutantes e suíte | onde: app/ponto/registro_batida.py:374

Construção concluída na cópia. Validação estática por AST e `git diff --check` passou. RED, mutantes e suíte [nao verificado]. [nao verificado]

### Entrega

- **M-1** — Travas na ordem Posto → Empresa → Colaborador, com conferência da empresa após a releitura. `app/chamados/services/acoes_chamado.py:55`, `app/chamados/services/fio.py:1027`.
- **M-2** — Alcance por empresa na porta HTTP e no serviço sob trava, com recusa de texto único. `app/ponto/views.py:3535`, `app/ponto/services/intervalo_admin.py:138`.
- **M-3** — Guarda compartilhada K10 + F6 para o dia da jornada e os instantes das pontas. A passada encaminha à Pauta DP uma vez por batida interveniente. A oferta conserva a consulta K10 para respeitar o teto de consultas. `app/ponto/registro_batida.py:374`, `app/ponto/services/intervalo_admin.py:84`, `:181`.
- **M-4** — Captura de `Recusa` fora do atomic da materialização, com resultado estruturado e reversão integral do lote. `app/chamados/services/regularizacao_ext.py:37`, `:112`.
- **M-5** — Rótulo alterado para “vão entre as marcas”. `app/templates/colaboradores/partials/_calendario_grade.html:145`.
- **M-6** — Prova das marcas 13:19 e 14:19, dos 440 minutos e da concordância entre dia, mensal e soma da competência. A variante com término às 20:00 cobra HE de 0 → 60 → 0 minutos, pois seu previsto é de 380 minutos. A variante noturna cobra indenização residual de 20 minutos pela L-031 e L-097. `app/ponto/tests/test_intervalo_admin.py:63`, `:194`.
- **M-7** — Nomes e funções transferidos para o registrador, consumidos por import no topo do serviço. `app/ponto/registro_batida.py:341`, `app/ponto/services/intervalo_admin.py:18`.
- **M-8** — Provas ampliadas nos métodos existentes, incluindo aprovação sem TXT, virada do corte, alcance, ordem das travas e lote integral. `app/chamados/tests/test_resolver_decide.py:135`, `app/colaboradores/tests/test_intervalo_admin_calendario.py:29`, `app/ponto/tests/test_intervalo_admin.py:102`, `app/ponto/tests/test_intervalo_admin_eventos.py:42`.
- **M-9** — Pontos de plantio conferidos estaticamente. Adaptações abaixo. Morte dos doze mutantes [nao verificado].

### Teto

Primeira coluna de `git diff --numstat 22d94d06c74bcf0b46c1c6dd8f91742a78965472`.

| Categoria | Adições | Teto |
|---|---:|---:|
| Produto | **390** | 390 |
| Testes | **340** | 340 | [nao verificado]

Nenhuma linha Python adicionada acima de 160 colunas.

### Defeitos para plantar

| Cura | Trecho literal e troca | Teste que deve cair | [nao verificado]
|---|---|---|
| M-1 | Mover `travar_entrega(empresa_id)` e sua condição para antes da trava do Posto. `app/chamados/services/acoes_chamado.py:65` | `test_recusar_exige_motivo_e_com_ele_tira_a_batida` |
| M-2 | Trocar `if not get_colaboradores_visiveis(ator).filter(pk=colab.pk).exists():` por `if False:`. `app/ponto/services/intervalo_admin.py:138` | `test_sem_permissao_sem_botao`, na chamada direta ao serviço |
| M-3 | Trocar `conferir_f6=True` por `conferir_f6=False`. `app/ponto/registro_batida.py:384` | `test_entregas_recusam_as_duas_acoes` e `test_entrega_entre_batida_e_passada` |
| M-4 | Trocar `with _tx.atomic():` por `with nullcontext():`, importando `nullcontext` de `contextlib`. `app/chamados/services/regularizacao_ext.py:112` | `test_entregas_recusam_as_duas_acoes`, nos subcasos corrigir e remover |
| M-6 | Trocar `relavrar(colab, dia)` por `pass` no ato administrativo. `app/ponto/services/intervalo_admin.py:158` | `test_origem_par_repetir_desfazer` |

### Adaptações dos doze mutantes

- **m5** — O plantio `if paga:` → `if False:` passa a ser feito em `app/ponto/registro_batida.py:371`. A passada consome essa guarda compartilhada.
- **m7b** — Preservar a troca de lavratura do anexo, utilizando `if (colab.empresa_id, colab.pk, *tripla(colab, dia)[1:]) not in completas:`. `app/ponto/services/intervalo_admin.py:123`.
- **m10** — O plantio original permanece aplicável. A prova usa conta sem a permissão, mas com alcance sobre a pessoa, mantendo a capacidade de detectar a retirada da autorização. `app/ponto/tests/test_intervalo_admin.py:142`.

As mortes esperadas são hipóteses de RED para a sessão certificar [nao verificado]. A conta de origem já aparecia correta no anexo x_5, portanto o RED financeiro contra o HEAD anterior permanece também [nao verificado].

Perguntas de lei: 0.

## 31/12 21:28 · sessao ba9b1cde754f · PILULA-UMA-MEDIDA · construtor · origem=Code

RESUMO: achado | proximo: prova e suíte pela sessão | onde: app/templates/core/_drawer_generico.html:16

**P-1 a P-4 cumpridos.**

- P-1. Atribuição direta da origem do foco restaurada. `app/templates/core/_drawer_generico.html:16`
- P-2. Conferência de fechamento por Esc preservada. `app/ponto/tests/test_smoke_gaveta_ausencia.py:47`
- P-3. Proteção do GPS preservada. `app/static/js/geo-colab-map.js:35`
- P-4. Guarda com `.closest()` retirada integralmente. `app/templates/core/_drawer_generico.html:16`

**Retirada do caso B**

- Preparações `origem.focus()` e `link.focus()`.
- Conferência `document.activeElement===origem`.

Os três modos de fechamento pela tela Ausências continuam cobertos. `app/ponto/tests/test_smoke_gaveta_ausencia.py:72-75`

**Defeitos plantados**

O mutante que elimina a guarda da origem externa deixa de valer, pois essa guarda foi retirada do produto. `app/templates/core/_drawer_generico.html:16`

A correspondência com os identificadores n1, n3, n4, n5, n6, n7, v1, v2, v3 e v4 está [nao verificado]. Os anexos não definem essas mutações.

**Diff conferido**

| Arquivo | Entram | Saem |
|---|---:|---:|
| `_drawer_generico.html` | 1 | 1 |
| `test_smoke_gaveta_ausencia.py` | 1 | 3 |

RED fornecido em x_4. Verde na árvore nova [nao verificado]. Diff entregue na cópia, sem commit. [nao verificado]

PERGUNTAS DE LEI: 0

## 31/12 21:24 · sessao 1a6942622e45 · PILULA-UMA-MEDIDA · leitura · origem=Code

RESUMO: a peça cabe em 28 linhas de produto propostas, inclusive teclado, sem alterar o CSS comum | proximo: brief da peca 1 | onde: app/templates/colaboradores/lista.html:21, app/templates/colaboradores/partials/_lista_tabela.html:16, app/templates/core/_filtro_praca.html:3

A cópia já contém as medidas da casa, o leitor de `data-nome` e a moldura da gaveta de Ausências. O aproveitamento dessas peças é suficiente para construir a lista. (`app/static/css/hasner-ponto.css:298,342,408,448,523`, `app/templates/core/_drawer_generico.html:134`).

O primeiro `cat` não encontrou `x_1_aval.txt` e os três `git grep` falharam porque a cópia não contém o repositório Git. Completei as buscas com `rg` e usei o aval fornecido no enunciado. As contagens de acesso em produção e as medidas efetivas no navegador permanecem [nao verificado].

## 1. O que muda

Para as referências abaixo, `lista` designa `app/templates/colaboradores/lista.html` e `tabela` designa `app/templates/colaboradores/partials/_lista_tabela.html`.

| Letra | Hoje | Novo | Linhas que entram |
|---|---|---|---:|
| a | `span` com letra 14, peso 700 | `<h1>Colaboradores <span ...>({{ total }})</span></h1>` | 1 em lista:21 |
| b | Busca com lupa, borda `#e2e8f0`, canto 8 e medidas inline | `class="hx-campo-filtro"`, placeholder `Nome, matrícula ou CPF...`, manter `style="width:220px;"` | 3 em lista:33-35 |
| b | Selects de situação e empresa com medidas inline | `class="hx-campo-filtro"` em ambos | 2 em lista:36,43 |
| b | Praça com lupa e borda `#e2e8f0` | `class="hx-campo-filtro"`, placeholder `Pra&ccedil;a...`, manter largura 150px | 2 em app/templates/core/_filtro_praca.html:3,6 |
| c | Matrícula com fonte própria, nome, cargo, empresa, posto e admissão com letra própria | Herdar a letra da `hx-table`, mantendo o negrito do nome e a cor do cargo | 6 em tabela:18,20,23,24,25,42 |
| d | `senha`, `rev` e `A definir` com estilos próprios | `<span class="badge badge-warn">` em cada um | 3 em tabela:21,28,30 |
| e | Admitir, Filtrar e Limpar com letra e padding inline | Suprimir o atributo `style`, conservando as classes atuais | 3 em lista:22,50,51 |
| f | `<tr class="col-row" data-volta-reabrir="calendario-{{ c.pk }}">` | Acrescentar `data-nome="{{ c.nome }}"` na abertura da linha | 1 em tabela:16 |

A regra do título já entrega 18px, peso 600. Os campos entregam letra 12, padding 5×8, canto 6, borda `#cbd5e1`, com 10px laterais na busca. O botão entrega letra 12,5 e padding 6×14. O amarelo já existe na `badge-warn`. (`app/static/css/hasner-ponto.css:298,342-368,378-392,512-524`).

### Complemento de teclado dentro do teto

Hoje a pessoa abre pelo `onclick` do `<tr>`, que não recebe foco normalmente. As duas âncoras da paginação também carecem de `href`. (`tabela:16-17,55,59`).

Proposta que reaproveita o próprio clique da linha, sem acrescentar JavaScript ao produto.

```html
<button type="button" class="col-nome"><strong>{{ c.nome }}</strong></button>
```

O clique nativo do botão propaga até a linha e entrega o mesmo `this` ao `abrirPainelColab`. A alteração ocupa a linha já contabilizada em c). Acrescentar cinco linhas de CSS local para herdar a fonte, retirar o desenho do botão e oferecer foco visível, seguindo o precedente de Vincular. (`tabela:17,20`, `app/templates/colaboradores/vincular.html:13-14`).

Na paginação, trocar as duas âncoras por `button type="button"`, preservando integralmente os atributos HTMX, textos e medidas atuais. (+2 linhas, `tabela:55,59`).

### Conta do teto

| Arquivo | a–f | Teclado | Total proposto |
|---|---:|---:|---:|
| `lista.html` | 9 | 5 | 14 |
| `_lista_tabela.html` | 10 | 2 | 12 |
| `_filtro_praca.html` | 2 | 0 | 2 |
| **Total** | **21** | **7** | **28** |

Sobram **22 linhas das 50**. A conta é de linhas propostas que entram, incluindo substituições. O diff efetivo é [nao verificado].

Economia principal. Zero linhas novas em `hasner-ponto.css`, `_drawer_generico.html`, `hasner-table.js` e na view. (`app/static/css/hasner-ponto.css:298,342,352,448,523`, `app/templates/core/_drawer_generico.html:134`, `app/colaboradores/views.py:1256-1325`).

## 2. Quem mais lê

### Filtro comum de praça

Nove inclusões confirmadas. Em todas, a troca visual esperada é a retirada da lupa do placeholder e a borda `#cbd5e1` do campo de texto. As medidas restantes já coincidem com as da classe comum. (`app/templates/core/_filtro_praca.html:3-7`, `app/static/css/hasner-ponto.css:342-348`).

| Tela | Inclusão |
|---|---|
| Colaboradores | `app/templates/colaboradores/lista.html:49` |
| Postos | `app/templates/colaboradores/postos.html:36` |
| Férias vencendo | `app/templates/relatorios/ferias_vencendo.html:24` |
| Inconsistências | `app/templates/relatorios/inconsistencias.html:20` |
| Horas do mês | `app/templates/relatorios/horas_mes.html:26` |
| Absenteísmo | `app/templates/relatorios/absenteismo.html:20` |
| Benefícios consolidado | `app/templates/relatorios/beneficios_consolidado.html:30` |
| Atestados | `app/templates/relatorios/atestados.html:22` |
| Afastados | `app/templates/relatorios/afastados.html:18` |

A escolha continua usando `fp-inp`, `fp-pk`, o campo oculto `name="praca"`, os itens `fp-item` e `fpPick`. (`app/templates/core/_filtro_praca.html:3-35`).

### Consumidores de `.hx-table`

A busca encontrou 69 declarações de tabela em 65 arquivos de template. Censo abaixo, com caminhos relativos a `app/templates/`.

| Grupo | Arquivos e linhas |
|---|---|
| Chamados | `chamados/partials/tabela_chamados.html:5`, `_he_da_central.html:4`, `_lista_chamados.html:15` |
| Colaboradores | `colaboradores/beneficios_colaborador.html:16`, `configuracao_va.html:45`, `conta_bancaria_historico.html:16`, `editar.html:185`, `empresas.html:15`, `fila_solicitacoes_beneficio.html:39`, `gestao_usuarios.html:14`, `linhas_transporte.html:45`, `pracas.html:15`, `vincular.html:54` |
| Colaboradores, parciais | `colaboradores/partials/_lista_tabela.html:2`, `_postos_tabela.html:2`, `colaboradores/uniformes/_gaveta.html:8`, `_pecas.html:16`, `lista.html:15` |
| Core | `core/dashboard_supervisor.html:37,59,81,107`, `core/log_auditoria.html:42` |
| Configurações | `core/config/_contas_setores_atividades.html:14`, `aplicacoes.html:75`, `carga_semanal.html:12`, `feriados.html:32`, `parametros.html:26`, `saude.html:25`, `sindicatos.html:11` |
| Férias | `ferias/_secao_colab.html:112`, `agendar_lote.html:32`, `cancelar_admin_massa.html:35`, `saldo.html:54`, `solicitacoes.html:7` |
| Folha | `folha/_gestao_colunas.html:62`, `_gestao_lista.html:22`, `_gestao_txts.html:4`, `_rescisao_emissoes.html:3`, `_rescisao_lista.html:4`, `_rescisao_posicao.html:46`, `_retrato_lista.html:23`, `historico_exportacoes.html:7`, `integracoes_lista.html:15`, `rubricas_quadro.html:35,68` |
| Holerite | `holerite/confirmacao.html:20`, `lista_dp.html:46` |
| Ponto | `ponto/ausencias.html:101`, `batidas_offline_pendentes.html:39`, `fechamento.html:259`, `fila_justificativas.html:86`, `flip_fila.html:7`, `gestao_he_periodo_previa.html:42`, `historico_atestados.html:32`, `importar_aej.html:35`, `motivos_retratacao.html:17`, `tipos_ausencia.html:29`, `turnos_abertos.html:66` |
| Relatórios | `relatorios/absenteismo.html:24`, `afastados.html:22`, `atestados.html:26`, `atestados_lote.html:58`, `beneficios_consolidado.html:47`, `extrato_parcial.html:47`, `ferias_vencendo.html:28`, `horas_mes.html:46`, `inconsistencias.html:24`, `ranking_furos.html:52` |

O Painel Situacional usa `.hx-table-modelo`, que compartilha as regras visuais. A supressão dos estilos inline exclusivamente na lista preserva também esse consumidor. (`app/templates/colaboradores/partials/painel_situacional.html:287`, `app/static/css/hasner-ponto.css:448-485`).

### Quem abre a ficha e quem lê o texto

- **Lista** chama `abrirPainelColab` passando o `<tr>`. (`tabela:16-17`).
- **Postos** chama a mesma função passando um botão que já possui `data-nome`. (`app/templates/colaboradores/partials/painel_posto.html:61`).
- **Folha** chama `abrirDrawer` diretamente, com nome e competência. (`app/templates/folha/_retrato_lista.html:61`, `app/templates/folha/_gestao_lista.html:36`).
- **Benefícios** tem seu próprio leitor da linha, com `data-cid` e `data-nome`, e chama `abrirDrawer`. (`app/templates/colaboradores/_tabela_beneficios.html:24,37`, `app/templates/colaboradores/beneficios_lista.html:84-86`).
- O fallback que lê o primeiro texto da linha está centralizado na função comum. (`app/templates/core/_drawer_generico.html:134`).
- O motor da tabela consome `data-value` ou texto da célula para ordenação e largura automática. (`app/static/js/hasner-table.js:35-39,193-214`).
- A volta do calendário procura `data-volta-reabrir` e executa seu clique. (`app/templates/core/_posicao_volta.html:147-151`).

## 3. A tabela

A altura de 28px já está declarada no CSS. A diferença atual está principalmente na letra escrita dentro das células. (`app/static/css/hasner-ponto.css:448-469`).

| Célula | Letra atual | Altura e conteúdo |
|---|---|---|
| Mat | 11px, monospace | Texto, altura CSS 28px. `tabela:18` |
| Nome | 12px, negrito | Selo eventual `senha`, hoje 9px. `tabela:19-21` |
| Cargo | 12px, cinza | Texto ou travessão. `tabela:23` |
| Empresa | 12px | Texto. `tabela:24` |
| Posto | 12px | Selo `rev` de 9px ou `A definir` de 11px. `tabela:25-31` |
| Situação | 11px | Badges da casa. `tabela:33-40` |
| Admissão | 12px | Data ou travessão. `tabela:42` |

Todas as células herdam padding vertical de 2px por lado, borda inferior de 1px, `line-height:1.2`, `white-space:nowrap` e altura de 28px. O cabeçalho já tem letra 10px e altura 28px. (`app/static/css/hasner-ponto.css:456-485`).

**O que pode aumentar a altura**

- O badge da casa tem 11px × 1,4 + 4px de padding, aproximadamente 19,4px. Com a folga e borda da célula, a conta simples dá 24,4px. Cabe nominalmente em 28px. A medida real com alinhamento de texto deve ser conferida no navegador. (`app/static/css/hasner-ponto.css:460-469,512-519`).
- Nenhuma das sete células de pessoa contém foto ou SVG. (`tabela:18-42`).
- O botão nativo proposto para o nome deve herdar letra e altura e ter padding e borda zerados. (`tabela:20`, `app/templates/colaboradores/vincular.html:13-14`).
- Os botões da paginação ficam após a tabela. (`tabela:48-61`).
- A linha de lista vazia tem padding de 24px e constitui um caso separado das 25 linhas de pessoas. (`tabela:45`).

A altura calculada atualmente é **28px como medida CSS**. A altura efetiva de cada linha antes e depois, inclusive as que contêm dois conteúdos alinhados, permanece [nao verificado].

### Largura arrastada

A chave é `localStorage["hx.table.v2:colaboradores"]`. Dentro dela ficam largura e visibilidade por `data-col`, ordenação e densidade. É uma preferência do navegador e da origem, compartilhada por usuários que utilizem o mesmo perfil do navegador. (`app/static/js/hasner-table.js:11,46-50,63-86`).

A restauração aplica a largura ao `th` e aos `td`, e o arrasto grava a preferência ao soltar. (`app/static/js/hasner-table.js:89-110,151-167`).

Preservar `class="hx-table"`, `data-key="colaboradores"`, todos os `data-col` e `data-value`. Assim, as preferências existentes continuam legíveis. (`tabela:2,5-11,18-42`).

Há uma limitação anterior à peça. A paginação HTMX substitui a tabela inteira, enquanto a inicialização automática do motor ocorre em `DOMContentLoaded`. A preferência continua armazenada, mas a largura visual poderá voltar à inicial durante um swap, até uma recarga completa. (`tabela:55,59`, `app/static/js/hasner-table.js:280-283,360-367`). Ocorrência efetiva no navegador [nao verificado].

## 4. O nome na gaveta

**Sim. Basta acrescentar `data-nome="{{ c.nome }}"` à linha para resolver o título nesta peça.** O leitor já prefere o atributo ao primeiro texto, e `abrirDrawer` escreve o título com `textContent`. (`app/templates/core/_drawer_generico.html:20,125-144`).

Funciona pelo desenho atual em quatro situações.

- Render inicial da lista. (`app/colaboradores/views.py:1325`, `lista:57`).
- Filtro e ordenação por endereço, que renderizam novamente as linhas. (`app/colaboradores/views.py:1259-1298`, `tabela:5-11`).
- Ordenação local, que move o próprio elemento `<tr>`. (`app/static/js/hasner-table.js:208-218`).
- Paginação HTMX, que renderiza novamente o mesmo partial. (`app/colaboradores/views.py:1323-1324`, `tabela:55,59`).

As duas cascas carregam o mesmo CSS, motor de tabela e drawer. (`app/templates/base.html:17,84,406`, `app/templates/base_app.html:17,78,154`).

Há uma particularidade importante. A lista declara literalmente `{% extends 'base.html' %}`. Os smokes existentes exercitam a segunda casca substituindo o pai durante o render do teste. É esse precedente que deve ser reaproveitado. (`lista:1`, `app/core/tests/test_smoke_drawer_resposta_atrasada.py:113-138`).

### Aspas e acento

Usar a variável Django diretamente em atributo delimitado por aspas duplas, como já faz Postos. O escape HTML padrão transforma as aspas em entidades, o DOM entrega o valor decodificado e o título usa `textContent`. Acentos permanecem no nome. (`app/config/settings/base.py:72-91`, `app/templates/colaboradores/partials/painel_posto.html:61`, `app/templates/core/_drawer_generico.html:20,134`).

Caso de prova obrigatório proposto, `col02 D'Ávila "Neto"`, com comparação exata entre nome da fixture, `getAttribute('data-nome')` e título da gaveta. Execução [nao verificado].

## 5. As provas

### Testes existentes e o que cobram [nao verificado]

Caminhos relativos a `app/`.

| Teste | Cobrança encontrada | [nao verificado]
|---|---|
| `colaboradores/tests/test_selo_situacao_e_lampada.py:139-164` | Palavra do juiz na tabela e filtro Afastados. Preservar integralmente. |
| `core/tests/test_selo_performance.py:157,354-370,421-424` | Teto de 14 consultas na fixture existente. Preservar. |
| `core/tests/test_selo_navbar_preguicosa.py:102-108` | Navbar presente e badge correto. |
| `core/tests/test_smoke_drawer_resposta_atrasada.py:71-89,163-168` | A abertura atrasada não sobrescreve a outra ficha. O título esperado é obtido dinamicamente da abertura. |
| `core/tests/test_smoke_gaveta_carrega_uma_vez.py:111,276-300` | Abre a ficha pela linha e exercita Férias. |
| `core/tests/test_smoke_escala_botao_admin.py:17-30` | Abre a ficha e chega à escala administrativa. |
| `colaboradores/tests/test_volta_calendario_drawer.py:66-77` | Reabertura do calendário pela função comum. |
| `colaboradores/tests/test_volta_calendario_chamado.py:119-138` | Origem e filtros carregados na volta. |
| `core/tests/test_selo_volta_ao_contexto.py:557-588` | A origem da ficha e os filtros sobrevivem à volta. |
| `core/tests/test_smoke_gaveta_do_posto.py:330-355` | Abre a ficha por Postos e confere a continuidade da gaveta. |
| `ponto/tests/test_smoke_gaveta_ausencia.py:79` | Depois da ausência, a ficha abre com o nome correto. Continua valendo nesta peça. |

Leitores indiretos de Postos e Benefícios encontrados pela busca original. `core/tests/test_supervisao_campo.py:597,602`, `core/tests/test_painel_campo_postos.py:238`, `colaboradores/tests/test_troca_de_posto_leva_a_escala.py:245`, `colaboradores/tests/test_j3_chave_acao.py:39,43,47`, `colaboradores/tests/test_get_sanitizado.py:34`.

**Cobranças de aparência que precisam mudar:** nenhuma asserção específica sobre os atuais 14px do título, 12px das células, lupa ou rosa do `rev` foi encontrada nos leitores diretos. O teste de resposta atrasada pode ganhar a expectativa explícita `'tituloB': self.bia.nome` no cenário de Colaboradores, tornando o título uma cobrança independente do valor recebido da abertura. (`app/core/tests/test_smoke_drawer_resposta_atrasada.py:71,163-168`).

A guarda do modelo já existe, mas sua lista de provas ainda não contém Colaboradores. (`app/core/tests/test_modelo_da_casa.py:21,101-106`). O teste de origem única das pílulas varre os templates e o CSS e permanece aplicável. (`app/core/tests/test_pilula_uma_medida.py:38-66`).

### Teste novo [nao verificado]

Reaproveitar **`Cena`**, de `app/chamados/tests/test_resolver.py:35-64`, que já fornece admin autenticado, duas empresas, duas praças, dois postos e três pessoas. Usar o relógio de 31/12/2026.

Para o navegador, reaproveitar estas três peças existentes.

- Troca do pai por `ExtendsNode.get_parent` nas duas cascas. (`app/core/tests/test_smoke_drawer_resposta_atrasada.py:117-138`).
- `NavegadorComPortas.navegar`, que aceita largura e altura e usa as portas Django reais. (`app/core/tests/navegador_com_portas.py:111-149`).
- Gestos reais CDP de mouse e teclado, já utilizados em Vincular. (`app/colaboradores/tests/test_vincular_gaveta.py:60-65,194-200`, `app/core/tests/test_smoke_supervisao_campo.py:136`).

Proposta de `prova_colaboradores` no `test_modelo_da_casa.py`, com este orçamento de implementação.

| Bloco | Linhas previstas |
|---|---:|
| Imports e associação em `PROVAS` e no conjunto de telas provadas antes da aprovação | 8 |
| Fixture de 60 pessoas, completando a `Cena` e preparando os casos especiais | 12 |
| Caracterização da consulta, IDs e totais antes da cura | 12 |
| Roteiro de navegador, medidas, filtros, paginação, ordem, largura e abertura | 36 |
| Matriz de execução nas duas cascas e dois tamanhos, mouse e teclado, veredito e pedidos | 20 |
| Expectativa explícita do título no smoke de resposta atrasada | 1 |
| **Total** | **89** |

Orçamento proposto [nao verificado]. A integração usa `app/core/tests/test_modelo_da_casa.py:21,35-48,101-106` e as peças de navegador citadas.

O roteiro precisa cobrar:

1. Universo de 60 pessoas, `situacao=todos`, com 25, 25 e 10 linhas nas três páginas. O filtro padrão é ativo, portanto o caso que inclui a pessoa desligada precisa escolher Todos explicitamente. (`app/colaboradores/views.py:1273,1291-1304`).
2. Uma pessoa sem posto, uma com senha inicial, uma desligada e um posto com `revisar=True`, distribuídos pela primeira página. Comparar os três selos amarelos e o estado desligado. (`tabela:19-40`, `app/colaboradores/models.py:271,325,355`).
3. Título `h1` e total, medidas dos quatro filtros e dos três botões, sete colunas, letra 11 nas células e descendentes de texto, cabeçalho 10 e todas as 25 linhas de 28px. (`lista:21-51`, `tabela:5-42`, `app/static/css/hasner-ponto.css:298,342-392,448-485`).
4. Filtro por busca, situação, empresa e praça, com recorte que ainda tenha duas páginas. Comparar os IDs em sequência, total, valores dos campos, endereço, ordem e página antes e depois da cura. (`app/colaboradores/views.py:1259-1324`).
5. Nome com aspas e acento na abertura inicial e após filtrar, ordenar e paginar. Clicar pelo mouse e chegar ao botão do nome por Tab e Enter reais. Conferir nome exato, URL da ficha e pessoa no corpo. (`tabela:16-20`, `app/templates/core/_drawer_generico.html:125-144`).
6. Abrir e fechar a ficha mantendo DOM da lista, ordem, filtro, página e rolagem; abrir outra gaveta depois e conferir seu título e conteúdo. (`app/templates/core/_drawer_generico.html:13-59,97-110`).
7. Arrastar uma coluna, conferir a chave de armazenamento, recarregar e conferir a aplicação da largura. (`app/static/js/hasner-table.js:46-50,89-99,151-167`).
8. Comparação exata do número de consultas nas mesmas requisições completas, HTMX e de abertura da ficha, por casca. Capturar o número na base anterior à cura, com a mesma fixture e aquecimento, por `CaptureQueriesContext`. O harness HTTP atende os pedidos Django na própria thread de teste. (`app/core/tests/test_selo_performance.py:354-363`, `app/core/tests/navegador_com_portas.py:111-127,151-169`).

O teto existente de 14 consultas não prova igualdade entre antes e depois. Os números exatos desta fixture e de cada casca permanecem [nao verificado].

Matriz obrigatória da prova proposta: 2 cascas × 2 dimensões (1920×950 e 1366×650) × 2 meios de entrada = 8 execuções. (`app/core/tests/navegador_com_portas.py:139-149`, `app/colaboradores/tests/test_vincular_gaveta.py:60-65`).

## 6. Seis defeitos para plantar

Cada defeito deve ser aplicado isoladamente pelo 

[truncado em 20000 de 28626 caracteres]

## 31/12 21:21 · sessao 9d0c4acfeec9 · O280 · construtor · origem=Code

RESUMO: achado | proximo: checagem de tipos pela sessão | onde: app/ponto/calculador/he_diaria.py:12

- **T-1** — Onze campos literais, com `RUBRICAS = HE._fields[:8]`. Valores e ordem conferidos contra a base. [he_diaria.py:12](ponto/calculador/he_diaria.py#L12)
- **T-2** — Duas linhas reunidas, com AST do teste integralmente preservado. [test_v3_he_diaria_dos_julgados.py:41](ponto/tests/test_v3_he_diaria_dos_julgados.py#L41)

`git diff --numstat HEAD`

```text
3  3  app/ponto/calculador/he_diaria.py
1  2  app/ponto/tests/test_v3_he_diaria_dos_julgados.py
```

Ambos os tetos atendidos. Mutante descrito: restaurar a declaração com `*RUBRICAS`, reproduzindo o RED relatado em `x_1_tipos.txt`.

Checagem de tipos pela sessão pendente [não verificado].

## 31/12 21:20 · sessao 134ffbd05f41 · PILULA-UMA-MEDIDA · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 5 | proximo: registro e dossie da peca 1 | onde: app/docs/LEIS-UI.md:216

**PEÇA 1**

- (1a) Conforme. O h1 segue o modelo e conserva o total. `lista.html:21`, `hasner-ponto.css:298`.
- (1b) Conforme. Confirmados nove consumidores do filtro de praça, incluindo Colaboradores, Postos e sete relatórios. `app/docs/RELATORIOS-PLANO.md:66-73`, `colaboradores/lista.html:49`, `colaboradores/postos.html:36`.
- (1c) Conforme. Sete colunas, 25 por página e medidas de 11/28. As larguras são guardadas pelo motor da tabela. `_lista_tabela.html:2-13`, `app/colaboradores/views.py:1293`, `hasner-table.js:75-96`, `hasner-ponto.css:431-455`.
- (1d) Conforme. A mudança de cor está autorizada e `badge-warn` existe. `_lista_tabela.html:21-30`, `hasner-ponto.css:508`.
- (1e) Conforme. Os três botões já usam `hx-btn`, com medidas próprias sobrescritas. `lista.html:22,50-51`.
- (1f) Confere. A linha carece de `data-nome`, a primeira célula é a matrícula e `abrirPainelColab` usa esse primeiro texto. Postos já entrega o nome no botão. `_lista_tabela.html:16-20`, `_drawer_generico.html:118`, `painel_posto.html:61`.
- Obs. 1. A linha atual oferece clique por `onclick`. O dossiê deve contemplar a abertura por teclado dentro do escopo autorizado. `_lista_tabela.html:16-17`.

**PEÇA 2**

- (2a) Conforme com a emenda expressa. Obs. 2. Conferir também a abertura direta do GPS ao testar a limpeza da moldura. `app/static/js/geo-colab-map.js:35-38`.
- (2b) Conforme. As ações, a condição de Reativar e sua confirmação estão identificadas. `painel_colaborador.html:147-177`, `app/docs/LEIS-UI.md:39,87`.
- (2c) Conforme. Obs. 3. A frase geral sobre cor do caso de origem deve respeitar a preservação expressa das cores de estado. `painel_colaborador.html:53-139`.
- (2d) Conforme com a L10 sobre ícones SVG. `app/docs/LEIS-UI.md:121`.
- (2e) Conforme. O cabeçalho é compartilhado e o bloco da Folha já fica fora das abas. `painel_colaborador.html:8-29`, `:186-225`.
- (3) Conforme com a preservação dos leitores e autoridades. `CLAUDE.md:14-16`.

**DEMAIS ITENS**

- SO REGISTRAR: confere a ausência de definição CSS para `badge-info`. `_lista_tabela.html:38`, `hasner-ponto.css:497-509`. Os demais registros seguem o corte informado.
- EMENDA: compatível com os cortes anteriores disponíveis. `app/docs/CORTES.md:693,4691,4719`, `CLAUDE.md:163-177,215-235,277-281`.
- ENTRADA: a autorização expressa de produto segue o precedente do modelo da casa. `app/docs/CORTES.md:4545-4569`.
- VEZ: compatível com a ordem dada por corte Ronald e a preservação do comboio. `CLAUDE.md:212-215`.
- TETO: a volta adicional está expressamente autorizada. O B3 permanece aplicável. `.claude/skills/paradas-e-avais/SKILL.md:20-28`.
- CLIQUE: dispensa expressa do clique anterior ao pouso, com prova nas duas cascas preservada. `app/docs/LEIS.md:101`, `.claude/skills/front-ui/SKILL.md:15-16`.
- RITO: compatível com a revisão proporcional, certificação da suíte e pouso conjunto. `CLAUDE.md:175-177`, `.claude/skills/suite-e-pistas/SKILL.md:47`, `.claude/skills/raias-e-pouso/SKILL.md:41-48`.
- Obs. 4. O nome em (1f) e o título Colaborador em (2a) são mudanças sucessivas de peças distintas. Nenhuma contradição de execução identificada. `_drawer_generico.html:18,118,128`.
- Obs. 5. Avais ausentes da cópia, contagens de acesso, impacto real e estado atual dos pousos [nao verificado]. Conferência limitada aos anexos fornecidos e ao código, somente leitura.

## 31/12 21:19 · sessao c9f9d5c814d1 · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: bloqueia 1 | fila 1 | proximo: corrigir o carimbo do placar no teste de navegador | onde: app/chamados/tests/test_central_filtro.py:98

**1. Conferências — um enfraquecimento novo.**

- `markup_sem_prosa` elimina comentários e preserva as cinco conferências sobre o HTML efetivo. `app/core/censo_fonte.py:125-133`, `app/chamados/tests/test_contract_filtros_painel.py:27-79`.
- A data da pergunta e o prazo do silêncio permanecem equivalentes sob o relógio congelado. `app/chamados/tests/test_central_filtro.py:60-75`.
- **Bloqueio:** o navegador usa `auto_tick_seconds=0.001`. O novo carimbo fixo de `lavrado_em` fica anterior à leitura inicial da lista. A atualização das pílulas passa a ser descartada por antiguidade. A conferência «Plural no placar» pode passar com o valor inicial, perdendo a passagem pelo caminho de aceitação do lavrado recente. Os seis números da equipe continuam conferidos. `app/chamados/tests/test_smoke_central_limpa.py:108`, `app/chamados/tests/test_central_filtro.py:98,131`, `app/templates/chamados/painel_gestao.html:210-214,277-282,329`.

**2. Censos.** O acerto aplica efetivamente o leitor de markup e elimina as chamadas ao relógio censuradas. Nenhuma alteração nos censos consta do patch. `app/chamados/tests/test_contract_filtros_painel.py:27,65`, `app/core/tests/test_selo_teste_sem_relogio.py:32-46`, `x_1_so_a_volta.patch:1-64`. Execução independente dos cinco censos [nao verificado].

**3. Escopo.** O patch fornecido contém exclusivamente dois arquivos de teste, +6/−6 linhas, zero linha de produto, dentro do aval. `x_1_so_a_volta.patch:1-64`, `x_3_aval.txt:4-6`. Comparação integral com o commit [nao verificado]. [nao verificado]

**4. Placar.** Todos os 13 defeitos plantados foram pegos pela conferência indicada, com `certo=sim`. As 14 rodadas do código certo terminaram verdes. `x_5_placar.txt:1-27`.

O bloqueio decorre exclusivamente da mudança temporal introduzida neste acerto. `app/chamados/tests/test_central_filtro.py:98`.

## 31/12 21:18 · sessao 5a05882f0570 · O280 · construtor · origem=Code

RESUMO: verde | proximo: prova na pista pela sessão | onde: app/ponto/tests/test_v3_noturno_dos_julgados.py:110

- **A-1.** Import sem uso removido e `_he` importado diretamente de sua origem. `app/ponto/calculador/noturno.py:8`, `app/ponto/tests/test_v3_he_diaria_dos_julgados.py:4`.
- **A-2.** Noturno da extra corrigido de 30 para 0. `app/ponto/tests/test_v3_noturno_dos_julgados.py:110`.

**Conta manual de A-2** (`app/ponto/tests/test_v3_noturno_dos_julgados.py:110`)

- Trabalho de relógio = 360 min.
- Trabalho noturno = 240 min.
- Trabalho legal = 120 + 240 × 60/52,5 = 394,2857 min.
- Extra = 394,2857 − 300 = 94,2857 min.
- Início da extra = 07:00 − 94,2857 min ≈ 05:25:43.
- Extra noturna = **0 min**.

**Mutante proposto:** trocar `reverse=True` por `reverse=False` na ordenação dos trechos elegíveis, fazendo a extra consumir primeiro o trecho noturno. `app/ponto/calculador/he_diaria.py:44`. [nao verificado]

**Diff conferido:** 1 linha de produto e 3 de teste, dentro do teto. `git diff --check HEAD` passou. Sem commit. [nao verificado]

Suíte e mutante aguardam certificação pela sessão. Os anexos foram consultados pelo texto fornecido, pois os arquivos locais estavam ausentes. [nao verificado] [nao verificado]

## 31/12 21:18 · sessao 459c2db37729 · INTERVALO-PELO-ADMIN · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 4 | proximo: registrar aval e recibo, despachar ultima volta na vaga prevista | onde: CLAUDE.md:277 [nao verificado]

- **(1) Confere.** As quatro curas, a prova financeira e os acertos técnicos respeitam o escopo autorizado. CLAUDE.md:29-34,183-188.
- **(2) Confere.** O novo teto de 390/340 substitui expressamente o de 370/290, mantendo duas voltas. CLAUDE.md:277-281.
- **(3) Confere.** Esgotado o teto ou reprovada a última volta, cabe guardar a peça e entregar a lista ao DP. Os bloqueios do PRINCÍPIO continuam valendo. CLAUDE.md:167-174,277-283.
- **VEZ — Confere.** O corte Ronald determina a prioridade, preservando os comboios montados. CLAUDE.md:211-215, app/docs/CORTES.md:3753.
- **Proibido — Confere.** Preserva o escopo, o limite de voltas e a competência entregue. CLAUDE.md:193-195, app/docs/CORTES.md:3755.
- **Pronto — Confere.** RED, provas financeiras, mutantes, verificação independente, suíte certificada e opus final atendem ao rito de mão única. CLAUDE.md:22-23,175-179, app/docs/LEIS.md:138,159, app/docs/CORTES.md:4103.

**Observações**

1. O impacto informado de 12 colaboradores, 17 dias e 1.040 minutos supera o limite de entrada. app/docs/CORTES.md:3744, app/docs/RELATO.md:348, CLAUDE.md:270. Estratificação integral [nao verificado].
2. A estimativa do laço de 388/338 cabe no novo teto. Contagem efetiva e comprovação das curas [nao verificado].
3. Os avais posteriores e o PROXIMO foram considerados pelo texto fornecido. Registro na cópia [nao verificado].
4. Disponibilidade da vaga, dependência atual da Central e composição do c69 [nao verificado].

**Contradições internas:** nenhuma identificada. A prova do mês fechado pode ocorrer em teste e sombra, preservando o gravado entregue. app/docs/LEIS.md:127,159.

## 31/12 21:18 · sessao abecae08ba38 · PILULA-UMA-MEDIDA · verificador · origem=Code

RESUMO: verde | fila 4 | proximo: Opus final | onde: app/ponto/tests/test_smoke_gaveta_ausencia.py:119

**1. Nenhuma conferência enfraquecida.** O acerto preserva as asserções, os cinco POSTs, os estados finais e o período gravado. `x_1_so_a_volta.patch:5-29`, `app/ponto/tests/test_smoke_gaveta_ausencia.py:130-140`.

O instante permanece equivalente. A classe ancestral congela o relógio usando `cls.RELOGIO`, definido neste teste como 31/12/2026 às 12h UTC. `app/chamados/tests/test_resolver.py:43`, `app/ponto/tests/test_smoke_gaveta_ausencia.py:103,119`.

**2. Nenhum censo afrouxado.**

- A chamada ao relógio foi eliminada. Restaurá-la seria detectado pelo selo. `app/core/tests/test_selo_teste_sem_relogio.py:33-45,67-70`.
- A herança do congelamento e o navegador pelas portas reais foram preservados. `app/ponto/tests/test_smoke_gaveta_ausencia.py:102-103,123-132`.
- Os cinco censos verdes às 20:09 constam do relato fornecido. Execução independente e RED específico do relógio [nao verificado].

**3. Aval respeitado.** Duas adições, três remoções, um único arquivo de teste e zero linhas de produto no diff apresentado. `x_1_so_a_volta.patch:1-29`, `x_3_aval.txt:4-6`. Comparação independente com o commit-base [nao verificado]. [nao verificado]

**4. Placar integralmente verde.** [nao verificado]

| Defeitos plantados | Capturados | Conferência |
|---|---:|---|
| g1–g9 | 9/9 | `test_base_grande` |
| n1–n7 | 7/7 | `test_base_menor` |
| v1, v3 | 2/2 | `test_base_menor` |
| v2, v4 | 2/2 | `test_app_menor` |

Fonte `x_5_placar.txt:8-27`. Todos os 20 defeitos têm `certo=sim`. A asserção exata que disparou cada falha [nao verificado].

As sete rodadas `cura_*` somam **41 testes aprovados, zero falhas**. `x_5_placar.txt:1-7`. [nao verificado]

**Fila:** quatro pendências anteriores, sem novo bloqueio criado pelo acerto. `x_4_leitura_anterior.md:27-32`, `x_1_so_a_volta.patch:5-29`.

## 31/12 21:17 · sessao 8a5ad0d0a359 · AEJ-GERADOR · verificador · origem=Code

RESUMO: verde | fila 4 | proximo: seguir para a leitura final | onde: app/templates/core/glossario.html:150

## 1. B1 — Curado

A expressão “deve gerar o AEJ” apresenta uma obrigação legal. As cinco pendências permanecem explícitas. Nenhuma frase nova induz a entender que essas funções já existem. `app/templates/core/glossario.html:145–156`.

A página de entrada mantém somente a conformidade com a CLT. `app/templates/core/landing.html:20`.

## 2. Precisão — Aprovada

As quatro correções correspondem ao solicitado na leitura anterior.

- REP-A limitado à vigência do instrumento coletivo. `app/templates/core/glossario.html:145`.
- REP-P em servidor dedicado ou nuvem. `app/templates/core/glossario.html:145`.
- Imutabilidade da marcação original. `app/templates/core/glossario.html:150`.
- Acesso do empregado ao comprovante. `app/templates/core/glossario.html:150`.

A redação apresenta requisitos, sem afirmar seu cumprimento pelo Hasner WK. A conferência jurídica independente do texto compilado permanece [nao verificado].

## 3. Teste — Brecha fechada [nao verificado]

O placar fornecido registra sete testes aprovados no código correto e quatro defeitos detectados nas conferências esperadas. `x_5_placar.txt:1–5`. [nao verificado]

| Defeito | Resultado | Asserção correspondente |
|---|---|---|
| a1 — gera o AEJ | Detectado | `app/core/tests/test_glossario_rep_p.py:10` |
| a2 — título antigo | Detectado | `app/core/tests/test_glossario_rep_p.py:13` |
| a3 — pendência antiga | Detectado | `app/core/tests/test_glossario_rep_p.py:11` |
| a4 — entrada com Portaria | Detectado | `app/core/tests/test_glossario_rep_p.py:19–20` |

A restauração isolada do antigo parágrafo de obrigações também falharia por ausência de “deve gerar o AEJ”. `app/core/tests/test_glossario_rep_p.py:10`.

## 4. Teto — Cumprido

| Entrega | Contagem pelo x_1 | Teto |
|---|---:|---:|
| Glossário | 5 linhas trocadas | |
| Landing | 1 linha trocada | |
| **Total produto** | **6** | **15** |
| **Teste** | **20** | **20** | [nao verificado]

Conferido pelo anexo `x_1_peca.patch` fornecido e pelo arquivo de teste da cópia. [nao verificado]

## 5. Fila — Quatro pontos preexistentes

1. Tolerância diária. `app/templates/core/manual.html:378`, `app/templates/core/glossario.html:101`.
2. Retenção de dados. `app/templates/core/privacidade.html:131–133`.
3. Referência à Portaria no espelho. `app/templates/relatorios/espelho_pdf_avulso.html:9`.
4. Evidência alternativa ao AFD. `app/templates/core/glossario.html:155`.

**Nenhum bloqueio novo.** Os textos e o teste da cópia correspondem à peça fornecida. Os anexos foram consultados pelo dado raspado. Identidade do commit e reexecução da prova [nao verificado]. [nao verificado]

## 31/12 20:30 · sessao fd6d0441918b · O280 · construtor · origem=Code

RESUMO: achado | proximo: Code certificar RED, mutantes e suíte | onde: app/ponto/calculador/he_diaria.py:72

## Entrega O280 — fatia 8

O diff está na cópia indicada, sobre a BASE `666ea5076225258323853893913a2e06229489c0`. A conta diária passou para `he_diaria.py`, consumida pela porta dos julgados. O destino operacional continua sendo o comparador. `app/ponto/calculador/noturno.py:89`, `app/ponto/management/commands/diff_calculador.py:95`.

O caso de origem de 12/12/2026 está escrito com **420 minutos trabalhados, HE50 de 60 minutos, toda noturna, 480 minutos noturnos legais e atraso líquido zero**. `app/ponto/tests/test_v3_he_diaria_dos_julgados.py:12`. Resultado executado [nao verificado].

### Teto

| Arquivo | Linhas acrescentadas |
|---|---:|
| `calculador/he_diaria.py` | 146 |
| `calculador/noturno.py` | 36 |
| `calculador/pontualidade.py` | 26 |
| `calculador/pausa_janela.py` | 9 |
| `calculador/intrajornada.py` | 4 |
| `diff_calculador.py` | 1 |
| **Produto** | **222/222** |
| `test_v3_he_diaria_dos_julgados.py` | 135 |
| `test_v3_noturno_dos_julgados.py` | 27 |
| `test_s5b_porta_unica.py` | 22 |
| `test_v3_intrajornada_julgada.py` | 5 |
| `test_medida_turno_do_par.py` | 1 |
| **Testes** | **190/190** | [nao verificado]

Contagem pelo `git diff --numstat HEAD`, incluindo separadamente os dois arquivos novos.

## H-1 a H-17

Para as referências abaixo, `C/` corresponde a `app/ponto/calculador/` e `T/` a `app/ponto/tests/`.

| Regra | Entrega no código |
|---|---|
| H-1 | Conta extraída, com retirada de `he_por_periodo`. `C/he_diaria.py:72`, `C/noturno.py:39,89`. |
| H-2 | Declaração realizada e excedente residual calculados sobre trechos distintos. `C/he_diaria.py:114–140`. |
| H-3 | Consulta indisponível, ponta pendente e cota declarada conhecida. `C/he_diaria.py:74,131,146`. |
| H-4 | Tolerância recebida de `p.tolerada`. `C/he_diaria.py:129`, `C/pontualidade.py:143`. |
| H-5 | Degrau de 120 exclusivo da CCT, pela constante existente. `C/he_diaria.py:134`. |
| H-6 | Minutos legais separados dos trechos físicos consumidos. `C/he_diaria.py:35–58,122–141`. |
| H-7 | Folga trabalhada, recusa, pendência e parcela noturna própria. `C/he_diaria.py:84–102`. |
| H-8 | Dobra com retirada do suprimido pelo diurno primeiro. Feriado compensado e exceção cadastral do 12x36 tratados. **Saldo parcial indicado abaixo.** `C/he_diaria.py:25,79–102`. |
| H-9 | Teto sobre todo o trabalho do dia, com classificação recebida por jornada. `C/pontualidade.py:118–154`. |
| H-10 | Retirada da marcação indiscriminada do dia anterior das parciais. HE desvinculada do bloqueio por existência de crédito. `app/ponto/management/commands/diff_calculador.py:96`, `C/he_diaria.py:103`. |
| H-11 | Prioridade da HE100 no empate e rateio da cota combinada. `C/he_diaria.py:37,56–58`. |
| H-12 | Prorrogação condicionada ao trabalho entre 00h e 05h. B19 corrigido para 90 minutos. `C/noturno.py:23`, `T/test_v3_noturno_dos_julgados.py:137`. |
| H-13 | Saída para almoço com motivo explícito de dúvida, pela régua existente. `C/pontualidade.py:109–110`. |
| H-14 | Descanso entre blocos da mesma jornada incorporado à pausa gozada. `C/pausa_janela.py:82`, `C/intrajornada.py:27`. |
| H-15 | Caso escrito para base autorizada curta e folga pendente, com recálculo após autorização. `T/test_v3_intrajornada_julgada.py:96–99`. |
| H-16 | Causas por rubrica, cotas incompatíveis e ausência de intrajornada tratados. `C/he_diaria.py:50,82,142`, `C/noturno.py:50–70`. |
| H-17 | Selo da porta exclusiva com apelidos transitivos e registro no censo do turno. `T/test_s5b_porta_unica.py:66,96,698`, `app/core/tests/test_medida_turno_do_par.py:318`. |

### Saldo em dúvida

- **H-8:** feriado em dobra com múltiplas jornadas e suprimido a distribuir entre elas permanece reservado, com causa explícita. Trabalho e noturno são publicados. `C/noturno.py:78–83`.
- **H-9:** sem classificação atribuída por jornada, as rubricas dependentes permanecem em dúvida. `C/noturno.py:77–83`.
- Folga-feriado no 12x36 com cláusula de dobra continua como aviso cadastral. `C/he_diaria.py:80–81`.

## RED pela regra

Motivos previstos pela leitura da BASE. Execução dos RED [nao verificado].

| Caso | Motivo esperado do RED ou controle | Testemunha |
|---|---|---|
| B01 | A BASE perde a declarada diante do atraso. | `T/test_v3_he_diaria_dos_julgados.py:11` |
| B02 | A declarada pendente de decisão exterior fica reservada. | `T/test_v3_he_diaria_dos_julgados.py:16` |
| B03 | Falta reconhecer a declarada parcial e preservar a recusa exterior. | `T/test_v3_he_diaria_dos_julgados.py:18` |
| B04 | Falha da consulta apaga também a parte conhecida. | `T/test_v3_he_diaria_dos_julgados.py:29` |
| B05 | Controle de tolerância já existente na BASE. | `T/test_v3_he_diaria_dos_julgados.py:37` |
| B06 | Quantificação explícita da ponta pendente passa a integrar a resposta. | `T/test_v3_he_diaria_dos_julgados.py:46` |
| B07 | Excedente CLT acima de 120 fica reservado na BASE. | `T/test_v3_he_diaria_dos_julgados.py:50` |
| B08 | Classes CCT acima de 120 ficam reservadas. | `T/test_v3_he_diaria_dos_julgados.py:50` |
| B09 | Partido em minutos legais fica reservado. | `T/test_v3_he_diaria_dos_julgados.py:57` |
| B10 | Controle com cadastro corrigido para 22h–07h, previsto 480 e HE zero. | `T/test_v3_he_diaria_dos_julgados.py:128` |
| B11 | Controle da devolução da pausa indenizada, já existente. | `T/test_v3_he_diaria_dos_julgados.py:131` |
| B12 | Controle por duração. A variante sem trabalho na madrugada muda pela H-12. | `T/test_v3_he_diaria_dos_julgados.py:132`, `T/test_v3_noturno_dos_julgados.py:118` |
| B13 | Rubrica própria da folga ausente na BASE. | `T/test_v3_he_diaria_dos_julgados.py:64` |
| B14 | Contrato de classificação por jornada ausente na pontualidade e na HE. | `T/test_v3_he_diaria_dos_julgados.py:118` |
| B15 | A BASE reserva a dobra do feriado. | `T/test_v3_he_diaria_dos_julgados.py:69` |
| B16 | A BASE também reserva o feriado compensado do 12x36. | `T/test_v3_he_diaria_dos_julgados.py:76` |
| B17 | Crédito e atraso impedem a publicação da HE declarada. | `T/test_v3_he_diaria_dos_julgados.py:81` |
| B18 | Booleano de compensação reserva a HE diária. | `T/test_v3_he_diaria_dos_julgados.py:87` |
| B19 | Negativa permite zero com mapa de intrajornada ausente. Cota incompatível é controle existente. | `T/test_v3_he_diaria_dos_julgados.py:90` |
| B20 | A ordem de entrada decide o empate das cotas independentes. | `T/test_v3_he_diaria_dos_julgados.py:98` |

Os dois casos obrigatórios de H-14 estão escritos com respostas de 30 minutos indenizados e 30 minutos de HE. A BASE desconsidera o descanso entre os blocos. `T/test_v3_he_diaria_dos_julgados.py:111–117`.

As provas de repetibilidade, ordem das marcas, zero consultas com uma e trinta pessoas e limites da parcela noturna permanecem no teste anterior. `T/test_v3_noturno_dos_julgados.py:67,143,156,166`.

Ficaram sem casos novos exclusivos as variantes de B13 de escala incerta e intermitente, B15 de folga-feriado recusada e B17 de parcial exterior à jornada da madrugada. A cobertura integral dessas variantes [nao verificado].

## Defeitos a plantar

Mutantes descritos para execução pela sessão. Nenhum resultado de mutante foi certificado.

| Defeito | Arquivo, trecho literal e substituição | Teste que deve cair | [nao verificado]
|---|---|---|
| G1 | `C/he_diaria.py:127` — `conhecido = medida(declarada)` → `conhecido = 0` | B01 |
| G2 | `C/he_diaria.py:132` — substituir o tratamento de `negada` por retorno imediato de `_resultado()` | B02/B03 |
| G3 | `C/he_diaria.py:146` — `duvida if pendencia else None` → `duvida if pendencia and not falhou else None` | B04 |
| G4 | `C/pontualidade.py:143` — retirar `max(magnitudes, default=0) <= tm and` | B05 |
| G5 | `C/he_diaria.py:134` — substituir a expressão do degrau por `DEGRAU_HE_100_MIN` para todos os regimes | B07 |
| G6 | `C/he_diaria.py:141` — `fator=fator` → `fator=1` | B09 |
| G7 | `C/he_diaria.py:27` — inverter a ordem de `_fora(trechos,janela)` e `_dentro(trechos,janela)` | B15 |
| G8 | `C/he_diaria.py:79` — `bool(c.feriados and c.cct.feriado_em_dobra)` → `bool(c.feriados)` | B16 |
| G9 | `C/noturno.py:15` — introduzir em `_janela` a captura `f = he_diaria`, seguida de `g = f` e chamada `g()` em ramo falso | `test_MORDE_portas_de_rubrica_v3`, `T/test_s5b_porta_unica.py:66` |
| G10 | `C/he_diaria.py:37` — trocar a chave da ordenação por `lambda p:p[1]`. Variante adicional em `:50`, remover `if falta > 1e-7: return None` | B20 e B19, respectivamente |
| H12 | `C/noturno.py:23` — `((zero,cinco),)` → `((zero-timedelta(hours=2),cinco),)` | B19 da fatia 7, `T/test_v3_noturno_dos_julgados.py:137` |
| H13 | `C/pontualidade.py:110` — substituir `causas.append('saída para almoço: faltou bater ou foi embora')` por `pass` | `test_H13_saida_no_almoco`, `T/test_v3_he_diaria_dos_julgados.py:104` |
| H14 | `C/intrajornada.py:27` — retirar o acréscimo do descanso entre envelopes a `gozo` | `test_H14_pausa_entre_blocos`, `T/test_v3_he_diaria_dos_julgados.py:111` |

## Estado da verificação

A análise sintática dos 11 arquivos Python e `git diff --check` passaram. Suíte, RED executados, mortalidade dos mutantes, consultas em execução e igualdade campo a campo da folha paga [nao verificado]. [nao verificado]

**PERGUNTAS DE LEI: 0.**

## 31/12 20:22 · sessao 69e6faadcb11 · INTERVALO-PELO-ADMIN · leitura · origem=Code

RESUMO: 4 bloqueios de produto e 1 lacuna de prova | proximo: pedir | onde: app/ponto/services/intervalo_admin.py:168

Conferi os três blocos de leitura solicitados. Os arquivos `x_1_leitura.md` e `x_2_aval_e_contrato.txt` não existem na cópia. Usei os respectivos anexos fornecidos. A comparação independente com a base Git também ficou [nao verificado].

## 1. Os cinco bloqueios

### B1 — Trava cruzada: verdadeiro, nascido nesta obra

O caminho existente é a recusa de geofence na Resolver, pela porta `app/chamados/urls.py:39`.

| Transação da Resolver | Transação do feriado |
|---|---|
| Adquire Empresa | Adquire Posto |
| Espera Posto | Propaga a mudança ao vínculo |
| Continua esperando Posto | Havendo cobrança viva, espera Empresa |

O ciclo está demonstrado pela ordem das aquisições em `app/chamados/services/fio.py:1025`, `app/chamados/services/acoes_chamado.py:64`, `app/colaboradores/services/feriado_do_posto.py:366`, `app/colaboradores/services/vinculo.py:1019` e `app/ponto/portas/celula.py:299`.

O diff x_3 acrescenta a aquisição antecipada na Resolver. O ciclo específico nasce nessa antecipação, inclusive para uma batida comum. Sua consequência é falha transacional, com possível interrupção da propagação do feriado. Dinheiro incorreto efetivamente persistido [nao verificado].

### B2 — Alcance por empresa: verdadeiro, nascido nesta obra

A autorização para regularizar batidas é concedida à supervisão. Seu alcance por empresa é julgado separadamente em `app/colaboradores/mixins.py:243`, `:348` e `:397`.

A nova porta consulta o objeto diretamente, enquanto o serviço verifica somente a ação autorizada e a consistência das duas marcas. Falta aplicar o alcance do usuário ao colaborador. Existe risco de alteração indevida de batidas, trilha e folha de outra empresa da mesma base. `app/ponto/views.py:3532`, `app/ponto/services/intervalo_admin.py:169`, `:189`, `app/ponto/registro_batida.py:353`.

A porta inteira é nova no x_3. Um caso ocorrido em produção permanece [nao verificado].

### B3 — Competência aprovada: verdadeiro, nascido nesta obra

O caminho é Intervalo → `decidir` → `escrever_intervalo` → cartório → fechamento.

- A competência aprovada sem TXT vigente pode passar pela K10. `app/folha/services/competencia_paga.py:30`.
- A confirmação grava as duas marcas. `app/ponto/registro_batida.py:353`.
- O cartório consulta a guarda com F6 desativada por padrão. `app/ponto/services/cartorio.py:1110`, `app/ponto/services/fechamento.py:2049`.
- O fechamento pode regravar os valores conservando a aprovação. `app/ponto/services/fechamento.py:728`, `:1424`.

A falta da guarda pertence à nova porta. A possibilidade geral de recalcular um mensal aprovado já existia na base. A competência pode ter seus valores alterados sem a reabertura exigida pela F6. Pagamento efetivo incorreto [nao verificado].

### B4 — Regularização externa: verdadeiro, nascido nesta obra

- O colaborador confirma um lote aguardando. O serviço grava `confirmada` antes da materialização. `app/chamados/views_regularizacao.py:202`, `app/chamados/services/regularizacao_ext.py:362`.
- O materializador tenta corrigir ou remover uma ponta confirmada. `app/chamados/services/regularizacao_ext.py:143`, `:159`.
- O novo escritor verifica a competência e lança `Recusa` se paga. `app/ponto/registro_batida.py:388`.
- A exceção escapa do materializador, cuja captura da correção contempla `IntegrityError`. `app/chamados/services/regularizacao_ext.py:166`.
- A interface deixa de receber o resultado estruturado de falha que já sabe apresentar. `app/chamados/views_regularizacao.py:222`.

A sequência de confirmação anterior à materialização já existia. A nova exceção que rompe esse contrato nasce nesta obra. As alterações internas ao atomic são revertidas. O lote pode permanecer confirmado, sem materialização, fora da resposta normal da interface. Dinheiro incorreto persistido [nao verificado].

### B5 — Aceite financeiro: verdadeiro como lacuna de prova

O botão ensaia o vão bruto e a geometria. `app/ponto/services/intervalo_admin.py:98`, `:108`.

O motor calcula a pausa suprimida considerando o gozo dentro da base efetiva. A pausa da cauda pode reduzir o trabalhado e conservar indenização. `app/ponto/motor_calculo_v2.py:3239`, `:3250`, `:3257`.

Consequentemente, a existência de um vão de 60 minutos pode coexistir com indenização residual legalmente devida. O motor já possuía essa regra antes da obra. O novo teste deixa de confrontar suficientemente o resultado financeiro com o mensal. `app/ponto/tests/test_intervalo_admin.py:68`.

Um contraexemplo completo que atravesse a porta do Intervalo e grave dinheiro errado continua [nao verificado].

## 2. Cura na origem

### B1

Desfazer somente as três linhas de `fio.py:1025-1027` é insuficiente. A aquisição posterior em `acoes_chamado.py:389` passaria a ocorrer depois da trava do colaborador.

A menor cura que preserva a possibilidade de retratar um intervalo confirmado é adquirir **Posto → Empresa → Colaborador** nesse caminho.

- Retirar a antecipação em `app/chamados/services/fio.py:1025-1027`.
- Passar a empresa à função `reler_chamado_vivo` somente para a recusa.
- Em `app/chamados/services/acoes_chamado.py:55-71`, adquirir a Empresa imediatamente após o Posto e conferir novamente sua identidade depois da trava do colaborador.

**Conta proposta:** 7 adições, 3 retiradas da peça, saldo +4. Construção [nao verificado].

### B2

A porta de alcance adequada é `get_colaboradores_visiveis(user)`, já consumida em `app/ponto/views_troca_de_plantao.py:49` e `app/ponto/services/par_relampago_na_lista.py:434`.

`empresas_visiveis()`, usado em `app/ponto/views.py:589`, julga a elegibilidade de empresas para apresentação na UI. Seu contrato está em `app/colaboradores/queries.py:76`.

Aplicar o alcance à consulta em `app/ponto/views.py:3534` e conferi-lo no serviço com o colaborador relido sob trava, em `app/ponto/services/intervalo_admin.py:171`.

**Conta proposta:** saldo +3. Construção [nao verificado].

### B3

Reutilizar `motivo_que_barra_ato_humano(..., conferir_f6=True)`, conforme `app/ponto/services/flip_batida.py:50`, `:94` e `app/ponto/views.py:3389`.

Concentrar a proteção no escritor de intervalo, antes de alterar as flags, em `app/ponto/registro_batida.py:348-353`. É preciso contemplar a data da jornada e as competências atingidas pelas duas pontas, conjugando F6 com a K10. A passada deve encaminhar à Pauta DP quando detectar entrega nessas competências. `app/ponto/services/intervalo_admin.py:214`.

Reaproveitar a consulta em lote de competências também na oferta. A cobertura completa dos dias atingidos pela mudança de julgamento exige confirmação pelo ensaio [nao verificado].

**Conta proposta:** saldo +6, aproveitando as guardas já presentes em `app/ponto/services/intervalo_admin.py:55`, `:173`, `:214` e `app/ponto/registro_batida.py:389`.

### B4

O materializador deve tratar a `Recusa`, fora do atomic que materializa o lote, devolvendo seu resultado habitual com `materializada=False` e o motivo da falha. Isso atende à web, às APIs e à retomada das regularizações confirmadas. `app/chamados/services/regularizacao_ext.py:37`, `:217`, `:371`, `app/api/views_core.py:1312`.

A captura deve abranger corrigir e remover, inclusive quando outro item do mesmo lote já foi processado.

**Conta proposta:** 9 adições para a captura externa ao atomic, preservando a implementação do materializador. Construção [nao verificado].

### B5

O admin confirma o fato de que aquelas duas marcas são o intervalo. A duração aproveitada na base e a indenização remanescente pertencem ao julgamento financeiro. `app/docs/CORTES.md:3750`, `app/ponto/motor_calculo_v2.py:3250`.

A cura de produto pode limitar-se a explicitar **vão entre marcas** no rótulo atualmente exibido em `app/templates/colaboradores/partials/_calendario_grade.html:145`. A prova deve cobrar a indenização correta, inclusive quando residual.

**Conta proposta:** saldo zero de produto.

## 3. Troca das provas

Reaproveitaria os seguintes testes, sem acrescentar métodos de teste. Os acréscimos de linhas são reservas para a construção, pois a execução permanece [nao verificado]. [nao verificado]

| Bloqueio | Teste a substituir ou ampliar | Prova exigida | Saldo reservado | [nao verificado]
|---|---|---|---:|
| B1 | `test_resolver_decide.py:135` | Ordem das travas pela Resolver, conservando recusa sem motivo e retratação válida | +12 |
| B2 | `test_intervalo_admin_calendario.py:27` | Supervisão com permissão, alcance negado e controle positivo dentro da empresa. Conservar o caso sem permissão | +9 |
| B3 | `test_intervalo_admin.py:93` | Acrescentar aprovado sem TXT e competência atingida pela virada do corte. Conservar TXT e pagamento externo | +5 |
| B4 | `test_intervalo_admin.py:115` | Exercitar corrigir e remover pela regularização externa, preservando o lote e as marcas diante da recusa | +16 |
| B5 | `test_intervalo_admin.py:68`, `:167` | Conferir rubricas diárias, mensal e reversão, inclusive pausa parcialmente aproveitada na base | +6 |

No teste de origem, corrigir também a montagem de 13:20/14:20 para 13:19/14:19. O resultado exigido continua sendo 440 minutos trabalhados e zero de indenização, conforme `app/docs/CORTES.md:3745` e `app/ponto/tests/test_intervalo_admin.py:38`.

Para confrontar o mensal, reutilizar `soma_da_competencia`, que já agrega os campos lavrados. `app/ponto/services/dia_pago.py:621`.

## 4. Conta após as curas

Há uma redução possível de duas linhas em `app/ponto/services/intervalo_admin.py:150-153`, reunindo as duas recusas que mandam recarregar o dia.

Conservaria a carga conjunta das trilhas de intervalo e de flip em `app/colaboradores/services/calendario.py:870-881`. Sua retirada comprometeria a prova de custo do calendário em `app/colaboradores/tests/test_intervalo_admin_calendario.py:16-23`.

| | Produto | Teste | [nao verificado]
|---|---:|---:|
| Peça atual, conforme x_3 | 368 | 290 |
| Curas propostas | +22 | +48 |
| Redução identificada | −2 | 0 |
| **Teto proposto** | **388** | **338** |
| Teto autorizado | 370 | 290 |
| **Excedente** | **18** | **48** |

A conta é o orçamento explícito das substituições propostas. O numstat de uma peça corrigida permanece [nao verificado].

## 5. Decisão única — pedir novo teto

**Pedir ao dono 388 linhas de produto, 338 de teste, mantendo o limite total de duas voltas.** [nao verificado]

O alcance fornecido para a competência 12 é de 12 colaboradores, 17 dias e 1.040 minutos. Há utilidade para o ato administrativo acima do limite de entrada da obra. `app/docs/CORTES.md:3744`, `CLAUDE.md:268`.

A MENOS-E-MAIS favorece as guardas, os escritores e as provas existentes. A ENTRADA-DE-OBRA item (5) impede consumir um teto excedido por iniciativa do construtor. `CLAUDE.md:183-188`, `:277-281`.

Com os cortes identificados, ainda não consegui demonstrar uma segunda volta completa dentro de 370/290 [nao verificado]. Os quatro bloqueios de produto precisam ser resolvidos antes do pouso. [nao verificado]

Perguntas de lei: 0

## 31/12 20:16 · sessao 090fa9eb8cfb · AEJ-GERADOR · construtor · origem=Code

RESUMO: quatro decisões aplicadas | proximo: Code conferir RED e mutantes | onde: app/templates/core/glossario.html:150

- X-1 — AEJ como obrigação. `app/templates/core/glossario.html:150`
- X-2 — Registro original imutável e acesso ao comprovante. `app/templates/core/glossario.html:150`
- X-3 — Vigência do REP-A e servidor dedicado. `app/templates/core/glossario.html:145`
- X-4 — Conferências ajustadas. `app/core/tests/test_glossario_rep_p.py:9`
- Contagem — 2 linhas de produto substituídas; 3 de teste, totalizando 20 linhas no arquivo. [nao verificado]
- Mutante 1 — Restaurar `gera o AEJ`. Cai `assertContains(resposta, 'deve gerar o AEJ')`. `app/core/tests/test_glossario_rep_p.py:10`
- Mutante 2 — Restaurar `Portaria MTE 671/2021 — REP-C`. Cai `assertNotContains(resposta, '— REP-C')`. `app/core/tests/test_glossario_rep_p.py:13`
- Diff entregue sem commit. RED, mutantes e suíte [nao verificado]. [nao verificado]

## 31/12 20:13 · sessao 5d404e04865b · AEJ-GERADOR · verificador · origem=Code

RESUMO: bloqueia 1 | fila 4 | proximo: corrigir a afirmação sobre o AEJ e conferir os mutantes | onde: app/templates/core/glossario.html:150

## 1. Cumprimento do aval

| Exigência do item 5 | Resultado | Onde |
|---|---|---|
| Enquadramento como REP-P | Cumprida | `app/templates/core/glossario.html:144–145` |
| REP-C corretamente identificado | Cumprida | `app/templates/core/glossario.html:145` |
| INPI pendente | Cumprida | `app/templates/core/glossario.html:145` |
| Retirada da antiga alegação de validade legal | Cumprida | `app/templates/core/glossario.html:145` |
| Cinco pendências enumeradas | Cumprida | `app/templates/core/glossario.html:156` |
| Landing mantém somente a CLT | Cumprida | `app/templates/core/landing.html:20` |

O patch fornecido limita-se aos dois textos autorizados e ao teste correspondente. Alterações adicionais na cópia [nao verificado]. [nao verificado]

A busca encontrou REP-C somente na definição correta do glossário e nas asserções negativas do teste. `app/templates/core/glossario.html:145`, `app/core/tests/test_glossario_rep_p.py:12–13`.

As demais referências à Portaria na régua, nos cadastros e no calendário tratam de regras específicas. Nenhuma delas declara conformidade integral do Hasner. `app/core/models.py:45–87`, `app/templates/core/config/sindicato_form.html:50`, `app/templates/colaboradores/partials/_calendario_legenda.html:27`.

## 2. Bloqueio e precisão jurídica

**B1 — A nova frase sobre o AEJ induz a entender que o gerador já existe.**

Sob o título de obrigações do Hasner, consta “O programa que trata o ponto gera o AEJ [...] e o espelho”. A própria tela declara o AEJ pendente. A correção é escrever **“deve gerar”**, conforme a obrigação dos arts. 82–84 descrita no anexo x_5, seção 10. `app/templates/core/glossario.html:149–156`, `app/docs/BACKLOG.md:2938`.

Melhorias de precisão na mesma volta, sem bloqueios adicionais, conforme a seção 10 do anexo x_5:

- Especificar servidor **dedicado** ou nuvem e a vigência do instrumento coletivo do REP-A. `app/templates/core/glossario.html:145`.
- Explicitar que nenhuma alteração pode atingir a marcação original, abrangendo também o sistema. `app/templates/core/glossario.html:150`.
- Mencionar a disponibilização eletrônica do comprovante. `app/templates/core/glossario.html:150`.

A revogação da Portaria 1.510/2009 e a redação legal compilada de 2026 permanecem [nao verificado].

## 3. Fila — quatro pontos preexistentes

1. **Tolerância.** Manual diz 10 minutos por turno e outra seção do glossário omite o limite diário. `app/templates/core/manual.html:378`, `app/templates/core/glossario.html:101`.
2. **Privacidade.** Conferir a afirmação sobre retenção de cinco anos após desligamento. Cumprimento efetivo [nao verificado]. `app/templates/core/privacidade.html:132`.
3. **Espelho.** Conferir a apresentação da referência à Portaria diante das lacunas do art. 84 enumeradas no anexo x_5. `app/templates/relatorios/espelho_pdf_avulso.html:9`.
4. **AFD.** A antiga menção à evidência alternativa merece ressalva sobre a obrigação fiscal de fornecer o arquivo. `app/templates/core/glossario.html:155`.

## 4. Teste [nao verificado]

Por inspeção, os três mutantes indicados pelo construtor seriam detectados.

| Mutante | Assert que falharia |
|---|---|
| Voltar a declarar o Hasner REP-C | `app/core/tests/test_glossario_rep_p.py:9` |
| Restaurar o aviso antigo de pendência | `app/core/tests/test_glossario_rep_p.py:11` |
| Restaurar a conformidade com a Portaria na landing | `app/core/tests/test_glossario_rep_p.py:19–20` |

**Há brecha.** O teste poderia passar restaurando isoladamente o título antigo “Portaria MTE 671/2021 — REP-C” ou o antigo parágrafo de obrigações. As asserções atuais não abrangem esses trechos. `app/templates/core/glossario.html:144,150`, `app/core/tests/test_glossario_rep_p.py:9–13`.

RED, mutantes e suíte executados [nao verificado]. [nao verificado]

## 5. Teto

Contagem dos patches fornecidos nos anexos x_1 e x_2.

| Entrega | Contagem | Teto |
|---|---:|---:|
| Produto | 6 linhas substituídas | 15 |
| Teste novo | 20 linhas | 20 | [nao verificado]

Cabe no teto. Os dois patches fornecidos são iguais. Histórico efetivo das voltas e identidade do commit [nao verificado]. [nao verificado]

## 31/12 20:12 · sessao a6e1b3b895a8 · INTERVALO-PELO-ADMIN · leitura · origem=Code

RESUMO: leitura pendente [nao verificado] | proximo: curar [nao verificado] | onde: app/ponto/services/intervalo_admin.py:168

Os anexos identificam os cinco bloqueios, mas a conferência dos arquivos da cópia e a recontagem das curas ainda estão [nao verificado]. Não há base suficiente para autorizar a segunda volta dentro do teto.

Perguntas de lei: 0

## 31/12 20:11 · sessao 589357060ec4 · O280 · leitura · origem=Code

RESUMO: a sonda anterior recusava semanas por falta de cotas diárias de HE que não são necessárias para medir o trabalho, e por mudança da carga semanal | proximo: rodar a sonda | onde: app/ponto/calculador/noturno.py:145

- `cadastro_dos_dias` fornece vínculo, ciclo, CCT e carga por posto e data (`app/ponto/calculador/cadastro.py:27-53`).
- `cargas_nas_datas` permite calcular a média dos sete dias, inclusive na transição de dezembro (`app/core/regua_cct.py:316`).
- `noturno_dos_julgados` fornece trabalho e noturno independentemente da disponibilidade das cotas diárias de HE (`app/ponto/calculador/noturno.py:145-161`).
- `carga_dia_e_pares` fornece a decisão vigente utilizada pela L-097, inclusive a recusa do sistema prevista nesse carregador (`app/ponto/calculador/dia_e_pares.py:88-106`).
- `DiaPago`, versão `motor`, fornece as rubricas lavradas. A dobra de feriado já integra HE100 (`app/ponto/services/dia_pago.py:190-197,253-255`).
- `FechamentoMensal` permite conferir os totais gravados das competências envolvidas (`app/ponto/models.py:403-432`).
- A conversão das rubricas pagas pode ser indeterminada quando há redução noturna e rubricas sem separação horária. A sonda identifica esses casos (`app/ponto/services/dia_pago.py:225-241`, `app/ponto/motor_calculo_v2.py:3599-3607`).
- `janela_fechamento` fornece o corte de cada empresa. A competência da semana será a do domingo (`app/ponto/janelas.py:66`).
- O carregamento de escala certa utiliza a autoridade A2/A8 alimentada em lote (`app/ponto/services/esmeril_espelho.py:81`, `app/ponto/turnos.py:3283`).
- O cadastro SDF ainda está pendente nesta árvore. A contagem nominal ficará em lista própria (`app/docs/BACKLOG.md:2980`).
- A PR000573 fora da 12x36 ficará indeterminada quando identificada pela aplicação vigente e registro MTE (`app/core/models.py:46`, `app/core/regua_cct.py:251`, `app/docs/BACKLOG.md:3608`).
- A sonda informa a sobra potencial nas duas unidades. As três colunas de decisão usam minutos legais. Somente `autorizados` representa HE autorizada. [nao verificado]
- `pessoas` e `semanas` contam os casos com sobra após o abatimento. `ja_pago_no_dia` soma as rubricas gravadas nas semanas medidas com sobra bruta. [nao verificado]
- Os 2.850 casos anteriores serão recontados por motivo, no universo comparável da sonda original. Seu desdobramento histórico permanece [nao verificado].
- Os arquivos `x_1` a `x_4` não estavam presentes na cópia. Foram utilizados os anexos fornecidos na mensagem. Execução da nova sonda e números resultantes [nao verificado].

```python
import datetime as dt
import logging
from collections import Counter, defaultdict
from math import isfinite
from unittest.mock import patch

from django.db.models import Q
from django.utils import timezone

from colaboradores.models import Colaborador, Empresa
from core.regua_cct import carregar_aplicacoes, _aplicacao_vigente
from escala import servico_jornada as SJ
from escala.alimentacao import celulas_do_periodo
from escala.services.escala_certa import escala_certa_no_dia
from ponto.calculador.cadastro import cadastro_dos_dias
from ponto.calculador.dia_e_pares import carga_dia_e_pares
from ponto.calculador.intrajornada import intrajornada_dos_julgados
from ponto.calculador import noturno as N
from ponto.calculador import pontualidade as P
from ponto.janelas import janela_fechamento
from ponto.models import DiaPago, FechamentoMensal
from ponto.motor_calculo_v2 import get_motor, MotorTurnoPartido
from ponto.services.esmeril_espelho import _escala_do_colab
from ponto.turnos import _carregar_dias_das_batidas


AGORA = timezone.localtime(timezone.now())
UM = dt.timedelta(days=1)
EPS = 1e-6

ALVO = ((2026, 11), (2026, 12), (2027, 1))
COMPETENCIAS = ((2026, 10),) + ALVO
GRUPOS = ("12x36", "SDF", "OUTRAS", "MISTA")

ESTADOS = ("autorizados", "negados", "sem_decisao", "indisponivel")
DECISAO = {
    "autorizado": "autorizados",
    "nao": "negados",
    None: "sem_decisao",
}

CAMPOS = (
    "horas_extras_50",
    "horas_extras_100",
    "horas_extras_100_feriado",
    "horas_extras_50_noturna",
    "horas_extras_100_noturna",
    "horas_folga_trabalhada",
    "horas_intra_indenizada",
    "horas_noturnas",
)

RETRATO_DIA = (
    "retrato da competencia exportada: dia da grade sem linha de lavratura"
)

R = defaultdict(lambda: {
    "pessoas": set(),
    "semanas": 0,
    "avaliadas": 0,
    "indeterminadas": 0,
    "minutos": Counter(),
    "motivos": Counter(),
    "exemplos": [],
})

SDF_NOMINAL = defaultdict(set)
SEM_GRUPO = Counter()
X1_MOTIVOS = Counter()
X1_TOTAL = 0
ERROS_EMPRESA = 0
PARCIAIS_EMPREGATICIAS = 0


def datas(ini, fim):
    return [ini + i * UM for i in range((fim - ini).days + 1)]


def rotulo_comp(k):
    if k == "TOTAL":
        return k
    return "%02d/%04d" % (k[1], k[0])


def valido(x):
    return x is not None and isfinite(float(x))


def motivo_seguro(valor):
    # Categorias fixas. Nunca imprime conteúdo bruto de cadastro.
    s = str(valor).lower()
    categorias = (
        ("sem vinculo", "sem_vinculo"),
        ("sem vínculo", "sem_vinculo"),
        ("sem ciclo", "sem_ciclo"),
        ("posto sem municipio", "posto_sem_municipio"),
        ("folga do 6x1", "folga_6x1_indefinida"),
        ("empresa sem regime", "empresa_sem_regime"),
        ("empresa cct, empate", "cct_empate"),
        ("empresa cct,", "cct_sem_aplicacao"),
        ("escala do dia indeterminada", "escala_indeterminada"),
        ("cadastro do dia indeterminado", "cadastro_indeterminado"),
        ("aberto", "turno_aberto"),
        ("orfa", "marca_orfa"),
        ("marca sem par", "marca_sem_par"),
        ("ata recusada", "ata_recusada"),
        ("par relâmpago", "par_relampago"),
        ("previsto mais 4h", "teto_do_turno"),
        ("pausa sem julgamento", "pausa_sem_julgamento"),
        ("pausa não confirmada", "pausa_nao_confirmada"),
        ("pausa por duração", "pausa_sem_atribuicao"),
        ("identidade da jornada", "identidade_indisponivel"),
        ("valoração da volta", "volta_da_pausa_indeterminada"),
        ("decisão indisponível", "decisao_indisponivel"),
        ("falta decisão", "falta_decisao_HE"),
        ("autorização da HE", "autorizacao_HE_indisponivel"),
        ("acima de 120", "cota_HE_acima_120"),
        ("cota", "cota_HE_indisponivel"),
        ("tolerância", "tolerancia_indeterminada"),
        ("devolução", "devolucao_indeterminada"),
        ("l-084", "L084"),
        ("escala incerta", "escala_incerta"),
    )
    for trecho, nome in categorias:
        if trecho in s:
            return nome
    return "outra_pendencia_do_juizo"


def causas_noturno(n, campo):
    causas = (n.nao_decide or {}).get(campo)
    if not causas:
        return {"resposta_noturno_incompleta"}
    if isinstance(causas, str):
        causas = (causas,)
    return {motivo_seguro(c) for c in causas}


def diagnostico_x1(cs, ns, ds):
    causas = set()

    for d in ds:
        c = cs[d]
        if not c.vinculo:
            causas.add("sem_vinculo")
        if not c.ciclo:
            causas.add("sem_ciclo")
        if c.trabalha is None:
            causas.add("escala_indeterminada")
        causas.update(motivo_seguro(x) for x in c.causas)

    if causas:
        return causas

    cargas = {cs[d].parametros.get("carga_semanal_min") for d in ds}

    if None in cargas:
        causas.add("carga_ausente")
    if len(cargas) != 1:
        causas.add("carga_variavel_na_semana")
    if any(x is not None and x <= 0 for x in cargas):
        causas.add("carga_invalida")

    for d in ds:
        n = ns.get(d)
        if n is None:
            continue

        faltantes = [
            campo for campo in N.Noturno._fields[:7]
            if getattr(n, campo) is None
        ]

        for campo in faltantes:
            causas.update(causas_noturno(n, campo))

        if not faltantes:
            rel = n.trabalho_min - n.he50_min - n.he100_min
            not_rel = (
                n.noturno_relogio_min
                - n.he50_noturna_min
                - n.he100_noturna_min
            )
            if min(rel, not_rel) < -EPS or not_rel > rel + EPS:
                causas.add("HE_incompativel_com_trabalho")

    return causas


def tem_sdf_nominal(te):
    campos = (te.codigo, te.descricao, te.apelido, te.template_nome)
    return any("SDF" in (v or "").upper() for v in campos)


def grupo_semana(cs, ds):
    tipos = [
        getattr(cs[d].vinculo, "tipo_escala", None)
        for d in ds
    ]

    conhecidos = {te.pk for te in tipos if te is not None}

    if len(conhecidos) > 1:
        return "MISTA"
    if any(te is None for te in tipos):
        return None
    if all(te.tipo_ciclo == "12x36" for te in tipos):
        return "12x36"
    return "OUTRAS"


def bruto_do_dia(c, n):
    if n is None:
        return (0.0, 0.0), set()

    if not all(valido(x) for x in (
        n.trabalho_min,
        n.noturno_relogio_min,
        n.noturno_legais_min,
    )):
        return None, causas_noturno(n, "trabalho_min")

    tr = float(n.trabalho_min)
    nr = float(n.noturno_relogio_min)
    nl = float(n.noturno_legais_min)

    if min(tr, nr, nl) < -EPS or nr > tr + EPS:
        return None, {"noturno_incompativel_com_trabalho"}

    return (tr, tr - nr + nl), set()


def rubricas(x):
    return {campo: 60 * float(getattr(x, campo)) for campo in CAMPOS}


def retrato_sem_lavratura(x):
    return (x.detalhe or {}).get("o_que") == RETRATO_DIA


def carrega_gravado(ids, comps):
    filtro = Q()
    for ano, mes in comps:
        filtro |= Q(ano=ano, mes=mes)

    fechados = {}
    for x in FechamentoMensal.objects.filter(
        filtro, colaborador_id__in=ids
    ):
        fechados[x.colaborador_id, (x.ano, x.mes)] = rubricas(x)

    dias = {}
    ajustes = set()
    somas = defaultdict(Counter)
    invalidas = set()

    for x in DiaPago.objects.filter(
        filtro, colaborador_id__in=ids, versao="motor"
    ):
        k = (x.colaborador_id, (x.ano, x.mes))

        if x.tipo == DiaPago.TIPO_AJUSTE:
            origem = (x.detalhe or {}).get("o_que", "")
            if not origem.startswith("retrato da competencia exportada"):
                ajustes.add(k)
            continue

        if x.tipo != DiaPago.TIPO_DIA:
            continue

        v = rubricas(x)
        if any(not isfinite(m) or m < -EPS for m in v.values()):
            invalidas.add(k)
            continue

        dias[k[0], k[1], x.data] = x
        somas[k].update(v)

    problema = {}

    for cid in ids:
        for comp in comps:
            k = (cid, comp)

            if k not in fechados:
                problema[k] = "sem_fechamento_gravado"
            elif k not in ajustes:
                problema[k] = "sem_ajuste_de_lavratura"
            elif k in invalidas:
                problema[k] = "rubrica_gravada_invalida"
            elif any(
                abs(somas[k][campo] - fechados[k][campo]) > 0.30001
                for campo in CAMPOS
            ):
                problema[k] = "DiaPago_diverge_do_fechamento"

    return dias, problema


def pago_do_dia(x, c, n, bruto, motores):
    """
    Retorna minutos gravados e intervalos possíveis de abatimento
    em relógio e legais. Os intervalos evitam inventar um split.
    """
    if x is None:
        if bruto[0] <= EPS:
            return (0.0, (0.0, 0.0), (0.0, 0.0)), set()
        return None, {"dia_trabalhado_sem_lavratura"}

    if retrato_sem_lavratura(x) and bruto[0] > EPS:
        return None, {"retrato_sem_lavratura"}

    v = rubricas(x)
    h50 = v["horas_extras_50"]
    h100 = v["horas_extras_100"]
    fer = v["horas_extras_100_feriado"]
    split50 = v["horas_extras_50_noturna"]
    split100 = v["horas_extras_100_noturna"]
    split = split50 + split100
    folga = v["horas_folga_trabalhada"]
    pausa = v["horas_intra_indenizada"]
    noite_gravada = v["horas_noturnas"]

    if min(v.values()) < -EPS or fer > h100 + EPS:
        return None, {"rubricas_gravadas_incompativeis"}

    he = h50 + h100
    normal = he - fer

    # A dobra de feriado integra HE100.
    pago = he + folga + pausa

    if pago <= EPS:
        if split > EPS:
            return None, {"split_noturno_sem_HE_gravada"}
        return (0.0, (0.0, 0.0), (0.0, 0.0)), set()

    if n is None or bruto[0] <= EPS or c.cct is None:
        return None, {"rubrica_paga_sem_trabalho_julgado"}

    fator = 1.0 if c.cct.hora_reduzida_afastada else 8 / 7
    ganho = fator - 1.0

    carimbo = (x.versao_motor or "").split("|")
    regua = carimbo[0]
    hr = next((p for p in carimbo if p.startswith("hr=")), "")

    te = c.vinculo.tipo_escala
    partido = motores.get(te.pk)

    # O motor partido pode gravar HE normal em minutos legais.
    he_unidade_incerta = (
        normal > EPS
        and partido is not False
        and regua not in ("relogio", "semanal_44")
        and hr != "hr=1"
        and noite_gravada > EPS
    )

    causas = set()

    if he_unidade_incerta:
        rel_min = pago - normal / 8
        rel_max = pago

        mesma_reducao = (
            regua == "legais"
            and partido is True
            and hr == "hr=0"
            and fator > 1
        )

        if mesma_reducao:
            leg_min = pago
            leg_max = pago + ganho * (fer + folga + pausa)
        else:
            leg_min = rel_min
            leg_max = pago * fator

        causas.add("HE_gravada_em_unidade_legal_sem_inversao_exata")

    else:
        if split50 > h50 + EPS or split100 > h100 + EPS:
            return None, {"split_HE_noturna_incompativel"}

        rel_min = rel_max = pago

        leg_min = pago + ganho * split
        leg_max = leg_min

        if ganho > EPS and folga + pausa > EPS:
            if noite_gravada > EPS or n.noturno_relogio_min > EPS:
                leg_max += ganho * (folga + pausa)
                causas.add("folga_ou_pausa_sem_split_noturno")

    return (
        pago,
        (rel_min, rel_max),
        (leg_min, leg_max),
    ), causas


def estado_do_dia(rs):
    if not rs:
        return "indisponivel"

    if any("decisão indisponível" in r.pendencias for r in rs):
        return "indisponivel"

    estados = {r.decisao for r in rs}
    if len(estados) != 1:
        return "indisponivel"

    return DECISAO.get(next(iter(estados)), "indisponivel")


def atribuir(ds, valores, estados, carga):
    acumulado = 0.0
    resposta = Counter()

    for d in ds:
        antes = max(0.0, acumulado - carga)
        acumulado += valores[d]
        depois = max(0.0, acumulado - carga)

        resposta[estados[d]] += max(0.0, depois - antes)

    return resposta


def apurar(ds, cs, ns, estados, carga, cid, competencia,
           gravadas, problemas, motores):
    causas = set()
    brutos = {}

    for d in ds:
        bruto, motivos = bruto_do_dia(cs[d], ns.get(d))
        if bruto is None:
            causas.update(motivos)
        else:
            brutos[d] = bruto

    if causas:
        return None, causas

    ex_bruto = [
        max(0.0, sum(brutos[d][u] for d in ds) - carga)
        for u in range(2)
    ]

    # Sem sobra bruta, nenhuma rubrica positiva pode gerar sobra.
    if max(ex_bruto) <= EPS:
        return Counter(), set()

    for comp in {competencia[d] for d in ds}:
        erro = problemas.get((cid, comp))
        if erro:
            causas.add(erro)

    if causas:
        return None, causas

    limites = {}
    pago_total = 0.0
    ambiguidades = set()

    for d in ds:
        x = gravadas.get((cid, competencia[d], d))

        pago, motivos = pago_do_dia(
            x, cs[d], ns.get(d), brutos[d], motores
        )

        if pago is None:
            causas.update(motivos)
            continue

        bruto_pago, pago_rel, pago_leg = pago
        pago_total += bruto_pago
        ambiguidades.update(motivos)

        limites[d] = tuple(
            (
                max(0.0, brutos[d][u] - intervalo[1]),
                max(0.0, brutos[d][u] - intervalo[0]),
            )
            for u, intervalo in enumerate((pago_rel, pago_leg))
        )

    if causas:
        return None, causas

    resultados = []

    for u in range(2):
        menor = atribuir(
            ds, {d: limites[d][u][0] for d in ds}, estados, carga
        )
        maior = atribuir(
            ds, {d: limites[d][u][1] for d in ds}, estados, carga
        )

        if any(abs(maior[k] - menor[k]) > EPS for k in ESTADOS):
            causas.update(ambiguidades)
            causas.add("sobra_sem_conversao_exata")

        if maior["indisponivel"] > EPS:
            causas.add("decisao_HE_indisponivel_na_sobra")

        resultados.append(menor)

    if causas:
        return None, causas

    rel, leg = resultados
    total_rel = sum(rel.values())
    total_leg = sum(leg.values())

    return Counter(
        relogio=total_rel,
        legais=total_leg,
        ja_pago_no_dia=pago_total,
        autorizados=leg["autorizados"],
        negados=leg["negados"],
        sem_decisao=leg["sem_decisao"],
        autorizados_rel=rel["autorizados"],
        negados_rel=rel["negados"],
        sem_decisao_rel=rel["sem_decisao"],
        abatido_rel=ex_bruto[0] - total_rel,
        abatido_leg=ex_bruto[1] - total_leg,
    ), set()


def registrar(grupo, comp, cid, seg, numeros, causas):
    for k in (comp, "TOTAL"):
        r = R[grupo, k]

        if numeros is None:
            r["indeterminadas"] += 1
            r["motivos"].update(causas)
            continue

        r["avaliadas"] += 1
        r["minutos"].update(numeros)

        if max(numeros["relogio"], numeros["legais"]) > EPS:
            r["pessoas"].add(cid)
            r["semanas"] += 1

            if k == "TOTAL" and len(r["exemplos"]) < 5:
                r["exemplos"].append((cid, seg))


def medir_empresa(empresa):
    global X1_TOTAL, PARCIAIS_EMPREGATICIAS

    janelas = {
        k: janela_fechamento(k[1], k[0], empresa)
        for k in COMPETENCIAS
    }

    competencia = {
        d: k
        for k, (a, z) in janelas.items()
        for d in datas(a, z)
    }

    primeiro = janelas[ALVO[0]][0]
    ultimo = janelas[ALVO[-1]][1]
    seg = primeiro - dt.timedelta(days=primeiro.weekday())

    semanas = []
    while seg + 6 * UM <= ultimo:
        dom = seg + 6 * UM

        if (
            dom < AGORA.date()
            and competencia.get(dom) in ALVO
        ):
            semanas.append(datas(seg, dom))

        seg += 7 * UM

    if not semanas:
        return

    ini = semanas[0][0]
    fim = semanas[-1][-1]

    comps = {competencia[d] for d in datas(ini, fim)}

    pessoas = list(
        Colaborador.objects.filter(empresa=empresa)
        .select_related("empresa")
        .order_by("pk")
    )

    ids = [p.pk for p in pessoas]
    ids_set = set(ids)

    if not ids:
        return

    cad = cadastro_dos_dias(pessoas, ini, fim)
    creditos = P.carga_creditos_v3(ids, ini, fim)
    aplicacoes = carregar_aplicacoes([empresa.pk]).get(empresa.pk, ())

    # Janelas completas para a autoridade de escala certa.
    alim_ini = min(janelas[k][0] for k in comps)
    alim_fim = max(janelas[k][1] for k in comps)

    celulas = celulas_do_periodo(ids, alim_ini, alim_fim)
    turnos = _carregar_dias_das_batidas(ids, alim_ini, alim_fim)

    cels_por_comp = defaultdict(dict)
    turnos_por_comp = defaultdict(Counter)
    batidas_por_comp = defaultdict(Counter)

    for (cid, d), cel in celulas.items():
        k = competencia.get(d)
        if k in comps:
            cels_por_comp[cid, k][d] = cel

    for cid, (ts, _) in turnos.items():
        for t in ts:
            d = t.data_turno
            k = competencia.get(d)

            if k in comps:
                turnos_por_comp[cid, k][d] += 1
                batidas_por_comp[cid, k][d] += len(t.batidas)

    cache_certa = {
        ("colab", p.pk): p for p in pessoas
    }

    for cid in ids:
        for k in comps:
            cache_certa[cid, janelas[k][0]] = _escala_do_colab(
                cels_por_comp[cid,

[truncado em 20000 de 29313 caracteres]

## 31/12 20:07 · sessao ca828010734e · INTERVALO-PELO-ADMIN · verificador · origem=Code

RESUMO: bloqueia 5 | fila 6 | proximo: devolver ao construtor | onde: app/ponto/services/intervalo_admin.py:168

**Bloqueios**

- **B1 — Trava cruzada.** Recusar geofence na Resolver prende Empresa e espera Posto. Alterar feriado do mesmo posto prende Posto e, havendo cobrança viva, a regeneração espera Empresa. Ciclo demonstrável mesmo sem intervalo confirmado. `app/chamados/services/fio.py:1025`, `app/chamados/services/acoes_chamado.py:64`, `app/colaboradores/services/feriado_do_posto.py:366`, `app/ponto/portas/celula.py:299`.
- **B2 — Porta entre empresas.** A supervisão recebe `regularizar_batida` por padrão, mas sua visibilidade é recortada por empresa. O POST do intervalo consulta a batida diretamente pela PK, sem conferir esse alcance. Uma dupla válida de outra empresa da mesma base passa. `app/colaboradores/mixins.py:197`, `:348`, `:397`, `app/ponto/views.py:3532`.
- **B3 — Competência aprovada.** A confirmação ignora a F6, que exige reabertura da competência aprovada. O cartório consulta a guarda sem `conferir_f6`, e o fechamento permite reescrever os valores conservando a aprovação. `app/ponto/janelas.py:87`, `app/ponto/services/cartorio.py:1110`, `app/ponto/services/fechamento.py:728`.
- **B4 — Regressão na regularização externa.** Alterar uma ponta confirmada em competência paga lança `Recusa`. O lote captura somente `IntegrityError`, após ter gravado seu estado confirmado. A porta de resposta exige estado aguardando. A recusa escapa do tratamento normal do lote. `app/ponto/registro_batida.py:388`, `app/chamados/services/regularizacao_ext.py:166`, `:362`, `app/chamados/views_regularizacao.py:202`.
- **B5 — Aceite financeiro incompleto.** O ensaio verifica geometria e duração bruta. O motor indeniza pela pausa dentro da base efetiva, que pode ser menor que o vão bruto. A confirmação aceita a conclusão da lavratura sem conferir o valor resultante. O teste de origem também não confronta as rubricas do mensal. `app/ponto/services/intervalo_admin.py:98`, `:108`, `:157`, `app/ponto/motor_calculo_v2.py:3248`, `app/ponto/tests/test_intervalo_admin.py:68`. Um contraexemplo financeiro executado permanece [nao verificado].

**Demais verificações**

- **Conta.** Outra rubrica pode mudar pela regra existente. Com 380 minutos previstos, 440 trabalhados e 60 indenizados, retirar a indenização reduz o limite de HE de 440 para 380. A diferença passa a HE. `app/ponto/motor_calculo_v2.py:2126`, `:3894`.
- **Dois serviços.** A união é admitida quando existe uma única dupla elegível. A confirmação humana decide o fato. Não há comparação dos postos ou vínculos das duas jornadas no ensaio. `app/ponto/services/intervalo_admin.py:83`, `:108`.
- **Porta.** Exige usuário ativo com permissão e motivo de dez letras. Dupla de colaboradores diferentes é recusada. Dia diferente precisa satisfazer o julgamento ou corresponder à confirmação vigente. `app/colaboradores/mixins.py:348`, `app/ponto/services/intervalo_admin.py:168`, `app/ponto/services/par_relampago_na_lista.py:189`.
- **Entrega.** TXT vigente e pagamento externo bloqueiam confirmação e desfazer. Na passada, preservam ambas as marcas e geram Pauta DP com trilha, conforme o encaminhamento autorizado. `app/folha/services/competencia_paga.py:30`, `app/ponto/services/intervalo_admin.py:173`, `:214`.
- **Travas.** Confirmação e passada seguem Empresa → Colaborador → Batidas por PK. Anotar, apagar e flip automático condicionam a trava da empresa à marca lida inicialmente. Se a confirmação vencer a corrida, a releitura recusa a alteração sem trava, evitando sobrescrita silenciosa. `app/ponto/services/par_relampago_na_lista.py:176`, `app/ponto/registro_batida.py:388`, `:413`, `:506`, `app/ponto/services/flip_batida.py:29`.
- **Antecipações.** `acoes_chamado`, `fio` e `regularizacao_ext` passam a adquirir Empresa mesmo para batidas comuns. A primeira evita aquisição repetida. A segunda introduz B1. A terceira serializa todo lote. `app/chamados/services/acoes_chamado.py:389`, `app/chamados/services/fio.py:1025`, `app/chamados/services/regularizacao_ext.py:106`.
- **Batida nova.** O registrador não consulta a confirmação. A passada está ligada ao cron de um minuto. Queda, trilha e nascimento do chamado compartilham transação. Falha individual é capturada e a confirmação permanece vigente para nova tentativa. `app/ponto/registro_batida.py:175`, `app/config/crons.py:454`, `app/ponto/services/intervalo_admin.py:199`, `:239`.
- **Alterações posteriores.** Tipo, hora, retratação, restauração e exclusão passam pelas portas examinadas. A derrubada atualiza ambas as marcas. O escritor de Trabalhou conserva suas marcas próprias, conforme teste explícito. `app/ponto/registro_batida.py:353`, `:436`, `:464`, `:476`, `:513`, `app/ponto/services/veredito_celula.py:619`, `app/ponto/tests/test_intervalo_admin.py:163`.
- **Tela.** Oferta na saída, com retorno e duração. Após confirmar, aparece Desfazer na mesma marcação. `app/ponto/services/intervalo_admin.py:142`, `app/templates/colaboradores/partials/_calendario_grade.html:142`.

**Provas e teto**

- Placar fornecido registra suítes verdes e os doze mutantes mortos após substituição do m7 pelo m7b. Execuções independentes e RED anterior à construção [nao verificado].
- Dublês acrescentam `is_intervalo=False`. O selo dos botões fortalece a verificação de localização dentro do painel. `app/ponto/tests/test_feriado_um_juiz.py:171`, `app/ponto/tests/test_resolver_f1a.py:217`, `app/core/tests/test_selo_espelho_sinais.py:118`.
- **Produto** — 2+3+3+3+16+69+5+243+1+17+6 = **368/370**, recontado pelas adições do anexo x_1.
- **Testes** — 1+35+3+2+178+69+1+1 = **290/290**, recontado pelas adições do anexo x_1. Comparação independente com a base Git [nao verificado]. [nao verificado]
- **Proibido do corte** — construção autorizada pelo aval posterior. Cópia de dados pessoais para fora da máquina [nao verificado]. Motor e juiz do turno consumidos pela peça existente. Proteção das competências entregues exige completar B3 e a verificação das competências atingidas. `app/ponto/services/intervalo_admin.py:71`, `:93`, `:173`.

**Fila**

- F1 — Origem reproduz 440 minutos, pausa 1→0 e turnos 2→1, inclusive reversão. A montagem usa 13:20/14:20, enquanto o dado original informa 13:19/14:19. `app/ponto/tests/test_intervalo_admin.py:38`, `:68`.
- F2 — Testar feriado, escala sem pausa cadastrada, todas as rubricas do vizinho e cruzamento do corte da competência. `app/ponto/tests/test_intervalo_admin.py:149`, `:167`.
- F3 — Testar conflito pela porta real do celular. A montagem denominada `app` usa `autoridade_humana=True`. `app/ponto/tests/test_intervalo_admin_eventos.py:20`, `app/ponto/tests/test_intervalo_admin.py:40`.
- F4 — Testar falha numa pessoa seguida de sucesso em outra e cardinalidade dos chamados após repetição. `app/ponto/tests/test_intervalo_admin_eventos.py:29`, `:54`.
- F5 — Custo adicional de até duas consultas sobre a montagem que já contém a nova carga de trilhas. Comparação com o calendário anterior [nao verificado]. `app/colaboradores/tests/test_intervalo_admin_calendario.py:16`.
- F6 — O impedimento conserva o último motivo encontrado entre as duplas rejeitadas, podendo ocultar o encaminhamento DP de uma dupla acima de 120 minutos. `app/ponto/services/intervalo_admin.py:95`.

## 31/12 20:07 · sessao 449ab2b22bf9 · AEJ-GERADOR · leitura · origem=Code

RESUMO: a ideia do livro fica de pé porque a Portaria exige armazenamento fiscal imutável, anterior ao tratamento | proximo: definir o NSR, a captura durável e a contingência | onde: app/ponto/registro_batida.py:171–238
**Ressalva:** as duas cópias fornecidas são não oficiais, de 2021 e 2022. Texto compilado de 2026 e alterações posteriores a 2022 [não verificado].

Os anexos foram consultados pelo texto colado no pedido. Banco, produção, execução dos testes e identidade do hash da cópia [não verificado]. [nao verificado]

## 1. O que a Portaria resolve nos dois dossiês

- **NSR:** Anexo IX, itens 6 e 8, e art. 79, II. A sequência é unitária, por estabelecimento, desde a primeira operação. A leitura conjugada favorece atribuição na gravação fiscal, antes da disponibilização do comprovante. Numeração posterior em lote carece de autorização expressa. `app/ponto/models.py:30`, `app/api/views_core.py:551–559`.
- **Falha de armazenamento:** Anexo IX, itens 6, 7 e 13, exige redundância, confiabilidade e alta disponibilidade. O texto não estabelece procedimento especial para indisponibilidade total. A contingência durável é necessária ao desenho. A proteção existente cobre falha do fechamento depois da gravação. `app/ponto/registro_batida.py:230–259`.
- **Offline:** Anexo IX, itens 4 e 5, admite excepcionalmente a marcação desconectada e exige transmissão na primeira reconexão. A FAQ 52 esclarece que oferecer offline é facultativo. O limite atual de 48 horas para aceitar a data do aparelho carece de fundamento nesses itens. `app/api/hora_do_aparelho.py:63,124–153`.
- **Tipo 4 do AFD:** Anexo IX, item 6.2, exige registrar o ajuste do relógio, data e hora anteriores e posteriores e identificação do responsável. Abrangência dos ajustes automáticos de sincronização e leiaute aplicável do tipo 4 [não verificado]. `app/core/views.py:21–32`.
- **Comprovante e espelho:** os requisitos faltantes estão integralmente enumerados nos arts. 79, 80 e 84, confrontados abaixo.
- **Conformidade integral:** depende também dos arts. 86, 88, 89 e 91 e dos treze itens do novo Anexo IX. A arquitetura proposta é compatível. A implementação permanece incompleta. `app/docs/BACKLOG.md:2938`.

## 2. Anexo IX de 2022, item por item

| Item | Situação na cópia e requisito restante |
|---|---|
| 1 — Identificação | **Cumpre funcionalmente.** Empresa identificada por CNPJ e trabalhador por CPF/cadastro associado ao usuário. `app/colaboradores/models.py:40–43,321–327`, `app/api/views_core.py:390–397`. |
| 2 — HLB ±30 segundos | **Parcial.** Existe relógio do servidor e compensação de defasagem no navegador. Sincronismo efetivo com a HLB e limite de 30 segundos [não verificado]. `app/core/views.py:21–32`, `app/static/pwa.js:83–105`. |
| 3 — Relógio com segundos | **Cumpre na PWA.** Ambas as telas exibem HH:MM:SS e atualizam a cada segundo. Consultam `/hora/` com fallback local. Coletor Android nativo [não verificado]. `app/templates/ponto/bater_ponto.html:207,312–337`, `app/templates/ponto/bater_ponto_v2.html:80,188–200`. |
| 4 — Marcação online | **Cumpre funcionalmente.** Envio à API quando conectado, captura local excepcional. `app/templates/ponto/bater_ponto_v2.html:387–423`. |
| 5 — Sincronização offline | **Parcial.** IndexedDB, envio por ordem temporal, tentativa ao reconectar e abrir a página. Recusas definitivas deixam de ser reenviadas. Segurança e durabilidade completas [não verificado]. `app/static/pwa.js:108–184,356–364,470–478`. |
| 6 — ARP | **Falta demonstrar.** PostgreSQL configurado e armazenamento de `Batida` existente. Redundância, disponibilidade e recuperação do armazenamento fiscal [não verificado]. `app/config/settings/saas.py:83–95`, `app/ponto/models.py:27–84`. |
| 6.1 — Empregador | **Parcial.** Razão social, CNPJ e endereço do posto existem. A porta cadastral grava trilhas de configurações específicas. Falta histórico fiscal completo, responsável e identificação vigente em cada operação. `app/colaboradores/models.py:40–43,221–237`, `app/colaboradores/services/estrutura.py:64–106`. |
| 6.2 — Ajuste de relógio | **Falta provar o registro fiscal.** A compensação de defasagem e a substituição de horários existem, porém não demonstram registro de antes, depois e responsável conforme o item. `app/static/pwa.js:83–105`, `app/api/hora_do_aparelho.py:124–153`. |
| 6.3 — Empregado | **Parcial.** Existem criação, alteração de CPF/nome e desligamento. As portas não demonstram histórico ARP completo de inclusão, alteração e exclusão com responsável. `app/colaboradores/services/colaborador.py:126–224`, `app/colaboradores/views.py:1571–1616`. |
| 6.4 — Eventos sensíveis | **Falta demonstrar.** O healthcheck conta registros. Não comprova armazenamento dos eventos fiscais codificados. `app/tenants/management/commands/cron_healthcheck.py:6–28`. |
| 6.5 — Marcação | **Parcial.** CPF por relacionamento, hora da marcação, hora bruta quando disponível, criação e canal. Faltam NSR fiscal, SHA-256 da marcação, identidade histórica e comprovação dos fusos e coletor fiscal. `app/ponto/models.py:27–32,50–84`. |
| 6, observação — NSR | **Falta.** `sequencia` representa posição na jornada. O NSR fiscal deve abranger todas as operações previstas no item 6. `app/api/views_core.py:551–559`. |
| 7 — Imutabilidade | **Não cumpre usando `Batida` como ARP.** `anotar` modifica registros e `apagar` executa DELETE físico. `app/ponto/registro_batida.py:337–409,431–455`. |
| 8.1 — Identificar trabalhador | **Parcial.** API autenticada e associação inequívoca ao cadastro. Disponibilidade permanente [não verificado]. `app/api/views_core.py:390–397`. |
| 8.2 — Obter hora confiável | **Parcial.** Usa servidor ou hora interpretada do aparelho. A confiabilidade exigida pelo item 2 permanece [não verificado]. `app/api/hora_do_aparelho.py:124–153`. |
| 8.3 — Gravar na ARP | **Não cumpre integralmente.** Descartes antecedem a criação e a tabela é mutável. `app/api/views_core.py:533–550`, `app/ponto/registro_batida.py:189–231`. |
| 8.4 — Comprovante | **Falta.** A confirmação visual não contém os elementos fiscais dos arts. 79–80. `app/templates/ponto/bater_ponto_v2.html:174–185`. |
| 9 — Impressão | Condicional à adoção do comprovante impresso. O desenho aprovado prevê PDF. Características da impressão regulamentar [não verificado]. |
| 10.1–10.8 — Campos | **Parcial.** Falta NSR (10.1). CPF cadastral (10.2), instante (10.3–4) e criação (10.5–6) disponíveis, com ressalva dos fusos originais. Canal/terminal são candidatos a 10.7. SHA-256 fiscal (10.8) falta demonstrar. `app/ponto/models.py:27–32,50–84`. |
| 11 — AFD | **Falta.** Gerador registrado como ausente. `app/docs/BACKLOG.md:2938`. |
| 12 — AFD por intervalo | **Falta.** Depende do gerador e do livro. `app/docs/BACKLOG.md:2938`. |
| 13 — Alta disponibilidade integral | **[Não verificado].** A configuração do banco e a fila local não demonstram disponibilidade de todas as etapas. `app/config/settings/saas.py:83–95`, `app/static/pwa.js:108–184`. |

**Correção do dossiê do livro:** a PWA remove da fila os registros confirmados ou deduplicados. O toque ignorado por proximidade de tipo oposto permanece como recusa local e deixa de ser reenviado. `app/static/pwa.js:152–183`.

## 3. Art. 74 contra o código

- **Caput e inciso I — Mesmo tipo em ±5 minutos:** uma retransmissão comprovadamente idêntica pode reaproveitar o registro. Suprimir dois toques reais pela proximidade temporal contraria a fidelidade exigida. `app/api/views_core.py:533–550`, `app/api/views.py:554–571`.
- **Inciso I — Tipo oposto em 60/300 segundos:** existe restrição temporal explícita, com perda da nova marcação. A exceção por marco próprio não elimina a incompatibilidade. `app/ponto/registro_batida.py:54–77,220–228`.
- **Caput — Férias:** risco direto de impedir o registro de trabalho efetivamente prestado. A Portaria fornecida não cria exceção para férias. Decisão jurídica indispensável. `app/api/views_core.py:411–413`.
- **Caput — Desligamento e situação inválida:** o texto não disciplina essas recusas cadastrais. É defensável exigir vínculo e identificação válidos. O tratamento de cadastro incorreto ou trabalho efetivamente prestado exige decisão jurídica. `app/api/views_core.py:406–416`.
- **Inciso II — Marcação automática:** não identifiquei fabricação de marcação contratual original nas duas APIs. Há inclusões manuais por justificativa e tratamento de pausa pré-assinalada, admissíveis dentro dos limites do art. 82. `app/ponto/services/justificativa.py:424–442`, `app/ponto/motor_calculo_v2.py:2194–2256`.
- **Inciso III — Autorização prévia:** exigir aprovação de HE para pagamento é compatível com registrar primeiro. A porta web ainda dispõe de fluxo de anuência e materialização posterior pelo DP. Se esse fluxo condicionar o registro original, colide com o artigo. `app/docs/LEIS.md:117`, `app/ponto/views.py:360–375`, `app/chamados/services/acoes_chamado.py:98–110`.
- **Inciso IV — Alteração:** substituir tipo ou horário e perder o original, ou modificá-lo posteriormente, esbarra na vedação. Tipo inferido pelo juiz pode existir como tratamento separado. `app/api/views_core.py:511–513,574–604`, `app/ponto/registro_batida.py:337–455`.
- **Geofence e desvio de escala:** registrar e sinalizar para revisão é compatível com o art. 74. `app/api/views_core.py:775–780`, `app/ponto/services/triagem_batida.py:488–507,721–733`.

## 4. Arts. 79 e 80 — comprovante campo a campo

| Exigência | Fonte atual ou lacuna |
|---|---|
| 79, I — Título regulamentar | Falta documento específico. `app/templates/ponto/bater_ponto_v2.html:174–185`. |
| II — NSR | Falta NSR fiscal. `app/ponto/models.py:30`. |
| III — Empregador | `Empresa.razao_social` e `cnpj`. Cadastro CEI/CAEPF/CNO, quando existente [não verificado]. `app/colaboradores/models.py:40–43`. |
| IV — Local | `Posto.endereco`, número, complemento, bairro, cidade e CEP. Preservar o local histórico aplicável. `app/colaboradores/models.py:221–237`, `app/ponto/models.py:93–106`. |
| V — Trabalhador | Nome e CPF cadastrais. Preservar a identificação no instante do registro. `app/colaboradores/models.py:321–322`. |
| VI — Data e horário | `Batida.timestamp`, sujeito à interpretação atual da hora do aparelho. `app/ponto/models.py:28,80–84`, `app/api/hora_do_aparelho.py:124–153`. |
| VII — INPI | Número do registro pendente segundo o aval x_6, item 5. Certificado efetivo [não verificado]. |
| VIII — SHA-256 da marcação | Falta hash fiscal da marcação. `app/ponto/models.py:27–84`. |
| IX — Assinatura do impresso | Obrigatória se adotado esse formato. Implementação [não verificado]. |
| 80, I — PDF assinado | Falta comprovante PAdES conforme art. 88, §1º, de 2022. Existe infraestrutura de PDF auditável reutilizável. `app/relatorios/pdf_base.py:106–136`. |
| II — Acesso após cada marcação | Falta acesso individual ao comprovante, sem solicitação ou autorização prévia. `app/templates/ponto/bater_ponto_v2.html:174–185`. |
| III — Extração das últimas 48h | Falta consulta/download dos comprovantes pelo trabalhador. `app/ponto/urls.py:11–15`. |

A FAQ 40 dispensa emissão física ou geração imediata se houver acesso eletrônico após cada marcação. A entrega durante desconexão e antes da chegada à ARP permanece questão operacional e jurídica [não verificado].

## 5. Art. 84 — espelho

| Inciso | Tela e PDF hoje / lacuna |
|---|---|
| I — Empregador | Tela sem identificação fiscal. PDF apresenta nome fantasia ou razão social, sem CNPJ nem cadastros complementares. `app/templates/ponto/espelho.html:24–33`, `app/relatorios/pdf_espelho.py:410–422`, `app/colaboradores/models.py:165–166`. |
| II — Trabalhador | Tela mostra nome e matrícula. PDF contempla nome, CPF, admissão e cargo, quando preenchidos. `app/templates/ponto/espelho.html:27`, `app/relatorios/pdf_espelho.py:421–422`. |
| III — Emissão e período | Tela mostra intervalo de apuração sem data de emissão. PDF apresenta emissão e período. `app/templates/ponto/espelho.html:24–33`, `app/relatorios/pdf_espelho.py:404,785–792`. |
| IV — Horário e jornada contratual | Tela mostra escala e previsto diário. PDF ainda usa início/fim do tipo global de escala. Faltam jornada contratual diária completa e pausas correspondentes ao vínculo histórico no PDF. `app/templates/ponto/espelho.html:143–144,224–245`, `app/relatorios/pdf_espelho.py:413–416,621–627`. |
| V — Originais e tratadas | Tela e PDF mostram marcas, sobras e retratadas. PDF também indica procedências em observações. Falta lastro de todas as originais, inclusões identificadas sistematicamente e pré-assinalação diária. `app/templates/ponto/espelho.html:248–271`, `app/relatorios/pdf_espelho.py:581–609,666–681`. FAQ 54. |
| VI — Duração realizada | Tela e PDF apresentam horas pagas e rubricas noturnas legais. Falta demonstrar duração integral realizada de cada jornada, com redução noturna aplicável, distinguível do pagamento. `app/templates/ponto/espelho.html:39–60,290–314`, `app/relatorios/pdf_espelho.py:547,563–565,615–632,693`. |

**Parágrafo único:** existe acesso autenticado ao próprio espelho por mês/ano na web e na API. Disponibilização efetiva mensal a todos os trabalhadores [não verificado]. `app/ponto/views.py:100–168`, `app/api/views.py:1350–1380`, `app/templates/core/dashboard_colaborador.html:52–58`.

## 6. Responsabilidades legais

| Dispositivo | Obrigação |
|---|---|
| Art. 81, §2º | Empresa cliente entrega prontamente o AFD quando solicitado pelo Auditor-Fiscal. Hasner deve prover sua geração. |
| Art. 85 | Empresa cliente disponibiliza arquivos e relatórios do tratamento no prazo mínimo de dois dias, a critério do Auditor-Fiscal. |
| Arts. 86 e 88 | Hasner, como desenvolvedora, assina AFD e AEJ em CAdES destacado `.p7s` e comprovante eletrônico em PAdES, com certificado válido ICP-Brasil. FAQs 28–34 e 44. A1 decidido no aval x_6, item 1c. |
| Art. 89, §§1–4 | Hasner fornece Atestado Técnico e Termo de Responsabilidade em PDF/PAdES, conforme modelo do portal gov.br, assinado pelos responsáveis técnico e legal com certificados de pessoa física. Cliente guarda e possui o atestado como condição de utilização. FAQs 43, 45 e 46. |
| Art. 91 | Hasner deve obter certificado de registro do REP-P no INPI e atender ao Anexo IX. Registro concedido [não verificado]. |

A Portaria de 2022 remete os leiautes AFD e AEJ ao portal gov.br e revoga os Anexos V, VI e VII antigos. Especificações físicas atuais dos três documentos [não verificado]. Geradores ainda pendentes em `app/docs/BACKLOG.md:2938`.

## 7. O que muda no desenho

- **Livro:** entra a ARP imutável, com eventos cadastrais, ajustes de relógio, eventos sensíveis e marcações, identidade histórica, NSR e hash. Captura nas duas APIs e POST web antes dos filtros de apuração, depois da identificação do trabalhador. Anexo IX, 6–8. `app/api/views_core.py:392–416`, `app/ponto/views.py:368–375`.
- **NSR:** cursor transacional por estabelecimento, gravação e atualização atômicas, trava curta encerrada antes dos juízes. No offline, atribuição ao ingressar duravelmente na ARP, preservando hora original. Custo de concorrência [não verificado]. Precedente `app/core/services/carga_semanal.py:35–40`. Tetos atuais de 26/62 consultas em `app/ponto/tests/test_selo_chokepoint_escrita.py:110–111`.
- **Contingência:** identidade estável do toque transmitida pelo coletor, fila durável, recuperação idempotente e alerta. Eliminar descarte definitivo de marcação fiscal. `app/static/pwa.js:108–184`. Procedimento para falha de todos os armazenamentos depende do jurídico [não verificado].
- **Tratamento:** preservar a L-025 na apuração. Espelho e AEJ passam a reconciliar originais do livro com tratamentos motivados, inclusive exclusões, inversões e inclusões. `app/docs/LEIS.md:76`, `app/relatorios/pdf_espelho.py:260–273`.
- **AFD/comprovante:** ambos leem a ARP. AEJ lê os fatos originais correspondentes ao AFD e os juízes do tratamento, conforme art. 82. Cadeia SHA-256 e demais detalhes do leiaute indicados no dossiê x_1, §4, dependem da conferência do leiaute oficial [não verificado].
- **Marco zero:** cadastro por empresa e eventos iniciais de identificação. O corte comercial aprovado no aval x_6, item 1b, precisa ser validado juridicamente quanto ao início das obrigações. `app/colaboradores/services/estrutura.py:64–106`.
- **Assinatura:** `cryptography` e ReportLab disponíveis. PAdES/CAdES válidos precisam de prova específica. Certificado externo ao repositório e execução protegida conforme aval x_6, item 1c. `app/requirements.txt:28–32`. Implantação da chave [não verificado].

## 8. Tamanho das fatias

Estimativas de desenho em linhas novas ou alteradas de produto/teste [não verificado]. Contagens dos precedentes obtidas com `wc -l`. [nao verificado]

| Fatia | Produto | Teste | Entrega e dependência | [nao verificado]
|---|---:|---:|---|
| Livro | 620–870 | 800–1.250 | ARP, captura, NSR, eventos e contingência. |
| AFD | 240–380 | 320–500 | Leiaute, exportação, CRC, assinatura CAdES. Depende do livro, leiaute e INPI. |
| Comprovante | 190–320 | 240–400 | PDF/PAdES, titularidade, acesso e 48h. Depende do livro, INPI e assinatura. |
| AEJ | 320–450 | 450–650 | Gerador, fontes e motivos. Depende do livro e juízes concluídos. |
| Complemento do espelho | 100–160 | 150–230 | Adequações do art. 84 junto à fatia AEJ. |
| Arquivos fiscais | 130–220 | 180–300 | Geração e download por estabelecimento/período, com autorização. `app/relatorios/views.py:1215–1321`. |

**Partição do livro:** L1 cadastro, vigência, estrutura ARP e eventos (190–260/200–330). L2 captura, NSR, hash e concorrência (210–280/280–420). L3 offline, relógio e recuperação de falha (220–330/320–500). Precedentes `app/ponto/registro_batida.py` (513 linhas), `app/core/services/carga_semanal.py` (133), `app/ponto/tests/test_f4e_ordem_batida.py` (546) e `app/ponto/tests/test_selo_chokepoint_escrita.py` (576).
**AFD:** comparação com `app/folha/export.py` (1.580 linhas, especialmente 38–50, 327–369 e 614–642), `app/folha/tests/test_haiku_export.py` (175).
**Comprovante:** comparação com `app/relatorios/pdf_base.py` (188 linhas), `app/holerite/comprovante.py` (128) e `app/holerite/tests/test_selo_comprovante.py` (183). Trabalho do cliente Android nativo excluído da estimativa [não verificado].
**Ordem:** livro → AFD → comprovante → AEJ/espelho → Arquivos fiscais. Fundamento no Anexo IX, 8 e 11, e arts. 82–84.

## 9. Juízes de que o AEJ depende

- **DIA-DA-BATIDA-JUIZ-UNICO:** dia da jornada, pares E/S e sobras, inclusive virada de data. Contrato ainda 19/20. `app/docs/BACKLOG.md:1951`.
- **Célula/vínculo diário:** horário contratual, pausas e DNA histórico. Restam dívidas de lastro e trilha. `app/escala/alimentacao.py:248–308`, `app/docs/BACKLOG.md:2998`.
- **O280:** duração contratual/noturna, ausências, DSR e banco de horas datado. Migração ainda em curso segundo BACKLOG. `app/docs/BACKLOG.md:1785`, `app/core/regua_cct.py:511–517`.
- **INTERVALO-PELO-ADMIN:** classificação da saída e retorno efetivamente marcados. Contrato aguardando autorização. `app/docs/BACKLOG.md:2954`.

## 10. Conferência dos textos do glossário

- **Primeiro texto:** revogação da Portaria 1.510/2009 [não verificado] nos artigos fornecidos. Os três tipos estão corretos (arts. 75–78). Precisar REP-C como modelo com certificado de conformidade segundo requisitos do INMETRO (art. 90), REP-A durante a vigência do instrumento coletivo (art. 77) e REP-P em servidor **dedicado** ou nuvem (art. 78).
- O enquadramento pretendido do Hasner como REP-P corresponde ao aval x_6, item 1a. Recomenda-se escrever «O módulo registrador do Hasner WK foi concebido como REP-P e está em adequação aos requisitos legais». INPI pendente conforme aval x_6, item 5. `app/templates/core/glossario.html:144–156`.
- **Segundo texto:** identificação, fidelidade, retenção pelo prazo legal, comprovante e AFD estão corretos em essência. A frase sobre alteração pelo empregado é insuficiente: a proibição alcança qualquer alteração dos originais pelo sistema (art. 74, IV e Anexo IX, 7). O comprovante pode ser d

[truncado em 20000 de 20428 caracteres]

_2703 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
