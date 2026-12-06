# CODEX-ESTADO

> Ultima resposta processada: **06/12/2026 04:03** · publicado em **06/12/2026 04:09** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 06/12 04:03 · sessao a1d36d50ce5e · EXPIRACAO-DA-ABERTA-COPIA-ANTIGA · construtor · origem=Code

A c6 ficou no diff da cópia. O painel e o juiz usam a mesma janela civil, da meia-noite local do primeiro dia até a meia-noite de amanhã, exclusiva. O painel mantém as entradas futuras no recorte de exibição e usa a entrada julgada quando há turno vivo. [turnos.py:2216](/home/ronald/wt-codex-expiracao-da-aberta-copia-antiga-214840/app/ponto/turnos.py:2216) · [painel_op.py:77](/home/ronald/wt-codex-expiracao-da-aberta-copia-antiga-214840/app/core/services/painel_op.py:77)

O censo voltou a **9 pareadores e 71 derivações**. Os nove testes da triagem passaram no recorte em memória. Os dois novos REDs falharam contra a c5 e derrubaram os mutantes que incluíam a meia-noite de amanhã no lote do juiz e que excluíam as entradas futuras da exibição, respectivamente. [r.md:8](/home/ronald/wt-codex-expiracao-da-aberta-copia-antiga-214840/app/r.md:8) · [r.md:17](/home/ronald/wt-codex-expiracao-da-aberta-copia-antiga-214840/app/r.md:17) [nao verificado]

A sandbox parou no import de `django.core`. O custo real de **1 consulta de Batida + 1 de CelulaDia**, a inteira da c6 e a conferência integral do mapa ficam **[nao verificado]**. Os rótulos `--only`, os mutantes e o bloco `MSG:` estão no [r.md](/home/ronald/wt-codex-expiracao-da-aberta-copia-antiga-214840/app/r.md:1).

## 06/12 04:02 · sessao 70b91b092dd3 · E4C-F8-FILA-POS-POUSO · construtor · origem=Code

A c24 está na cópia de trabalho, com o teste atualizado e a entrega em [r.md](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-015822/app/r.md:1). [nao verificado]

- **REDs na base `5704cff52`.** Pela leitura do código, os dois casos com texto vazio na projeção, um com `respondida_em=CORTE` e outro com `None`, devem falhar porque a base devolve `aguarda_validacao` / `validar` onde as asserções exigem `respondida_sem_texto` / `responder`. `app/chamados/tests/test_e4c_f8_fila_pos_pouso.py:80` e `:93`, `5704cff52:app/chamados/services/tarefa_do_dia.py:175`.
- **Controles.** Renomeei o caso das duas respostas e documentei que é controle. O caso com `respondida_em=None` e texto preenchido também é controle. A leitura composta usa o instante do ato e o texto da projeção, o que conserva `aguarda_validacao` / `validar`. `app/chamados/tests/test_e4c_f8_fila_pos_pouso.py:98` e `:112`, `app/chamados/models.py:4922`.
- **Mutantes.** O (a) restaura `texto_vazio(ult.ato_texto)` e seu import em `app/chamados/services/tarefa_do_dia.py:175` e `:155`. O (b) remove a comparação com `cls._reduzir(seq)['respondida']`, deixando apenas `len(no_corte) == len(seq)` em `app/chamados/models.py:4825`. As trocas exatas e o `--only` estão em `app/r.md:14`.

Conferi a sintaxe do teste e da sonda. O `r.md` contém a sonda somente leitura em `juliani`, com contagens por empresa, total e universo, e o bloco `MSG:` com a linha LEI-AKITA. `app/r.md:12`, `:40` e `:104`. Execução Django/Postgres, morte dos mutantes e contagens de PROD [nao verificado].

## 06/12 04:00 · sessao 25d12614057f · HOLERITE-ZIP-MATRICULA · construtor · origem=Code

Corrigi os três itens da c2 na cópia, sem commit. As lápides marcam os sítios da view e da rota removidas e apontam para `LAPIDES.md#lap-80`. A busca na cópia confirmou que a âncora antiga aparecia apenas na definição substituída. [views.py:1213](/home/ronald/wt-codex-holerite-zip-matricula-022350/app/holerite/views.py:1213) · [urls.py:9](/home/ronald/wt-codex-holerite-zip-matricula-022350/app/holerite/urls.py:9) · [LAPIDES.md:962](/home/ronald/wt-codex-holerite-zip-matricula-022350/app/docs/LAPIDES.md:962) [nao verificado]

`git diff --check` passou e as árvores sintáticas dos arquivos Python coincidem com a base. As verificações estáticas rejeitaram três mutantes em memória: apagar a lápide da view, apagar a lápide da rota e restaurar a âncora antiga. [r.md:5](/home/ronald/wt-codex-holerite-zip-matricula-022350/app/r.md:5) [nao verificado]

O bloco `MSG:` contém a linha `LEI-AKITA` com origem nos sítios de código e o RED da c1 registrado pela sessão (`Ran 6`, `failures=20`). Suíte Django da c2 [nao verificado]. [r.md:10](/home/ronald/wt-codex-holerite-zip-matricula-022350/app/r.md:10) [nao verificado]

A lápide em Markdown cita a linha 36 da base. Com a inserção do comentário, a rota ativa passou para a linha 37. [LAPIDES.md:977](/home/ronald/wt-codex-holerite-zip-matricula-022350/app/docs/LAPIDES.md:977) · [urls.py:37](/home/ronald/wt-codex-holerite-zip-matricula-022350/app/holerite/urls.py:37) [nao verificado]

## 06/12 03:59 · sessao f98fc24904aa · E4B-SCA-25-COBRANCA-INDEVIDA · construtor · origem=Code

O item 2 da c32 ficou corrigido na cópia, sem commit. A porta envia a folga reescrita com cobrança viva ao cartório antes do evento da regeneração. O cartório consulta `pode_executar_csf` depois da lavra e só retrata com autorização do juiz. O critério compartilhado de decisão humana é `veredito_via == 'admin'`. A ordem de travas do item 1 ficou fora do diff. [Porta](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-201950/app/ponto/portas/celula.py:335) · [Cartório](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-201950/app/ponto/services/cartorio.py:1197) · [Critério](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-201950/app/ponto/catalogo/vereditos.py:3) · [Travas](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-201950/app/ponto/portas/celula.py:235) [nao verificado]

Os três REDs em memória falharam no fonte de `4f06df941` pelos motivos esperados e passaram na cópia. O recorte local passou **146 testes**. Os **seis mutantes c32** morreram ao restaurar a comparação dos carimbos (`<` ou `<=`), vetar a via `admin` na porta ou no despacho, ou voltar a ler o rótulo do veredito em cada um dos dois leitores. [Evidências e mutantes](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-201950/app/r.md:22)

O `r.md` reúne o censo, os rótulos `--only` e o bloco `MSG:` com a linha LEI-AKITA. A execução ampliada encontrou dependências ausentes na sandbox. O novo RED ORM, a suíte com banco e a certificação pelo Code e pelo opus seguem **[nao verificado]**. [Censo](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-201950/app/r.md:15) · [Limitações e rótulos](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-201950/app/r.md:33) · [MSG](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-201950/app/r.md:47) [nao verificado]

## 06/12 03:48 · sessao 0eebf8ea5741 · EXPIRACAO-DA-ABERTA-COPIA-ANTIGA · leitura · origem=Code

RESUMO: bloqueia 9 | proximo: corrigir a carga compartilhada e regenerar os registros da c6 | onde: app/core/tests/test_medida_turno_do_par.py:524
leis lidas: LEI-AKITA (`CLAUDE.md:8`), cláusula pétrea (`CLAUDE.md:239`), L-073, L-074, L-085, L-106 e L-111 (`app/docs/LEIS.md:100`, `:101`, `:117`, `:132`, `:137`), cura e selos (`.claude/skills/cura-e-selos/SKILL.md:13`), suite e pistas (`.claude/skills/suite-e-pistas/SKILL.md:11`), teto temporal (`.claude/skills/ponto-e-escala/SKILL.md:11`) e diagrama (`.claude/skills/mapa-sistema/SKILL.md:11`).

**Triagem da `inteira_c5`** — 7 falhas de classe **(a)**, 2 de classe **(b)** e 0 de classe **(c)** entre os nove blocos fornecidos. Reproduzi os nove em memória, com `unittest` no lugar de `SimpleTestCase`, conforme o procedimento da cópia. No delta da obra, `328bc5142..0d451fa2b`, a base e a c4 `2e1e8435b` medem **9 pareadores, 68 B1 e 71 derivações**. A c5 mede **9, 70 e 73**. As duas novas ocorrências B1 estão no painel e no filtro do lote fornecido ao juiz. O rc da suite inteira, seu rodapé `FAILED` e o efeito em produção ficam **[nao verificado]**. `app/core/tests/test_medida_turno_do_par.py:39`, `:126`, `:524` · `app/core/medida_turno_do_par.py:425` · `app/core/services/painel_op.py:89` · `app/ponto/turnos.py:2401` · `app/ponto/tests/test_contract_no_raw_tipo_judgment.py:78` · `app/ponto/tests/test_contract_no_batida_date.py:532`

| Falha | Assertiva e valor exato | Classe e cura mínima |
|---|---|---|
| `test_CATRACA_linhas_reais_congeladas_exigem_registro_no_mesmo_commit` | `assertEqual(registradas, _ocorrencias(medida))`. Derivações **131 registradas, 133 medidas**. Os únicos pares divergentes são `montar_painel_operacional/B1` e `turnos_abertos_de/B1`, ambos **ausente → 1**. Pareadores **9 = 9** ocorrências. `app/core/tests/test_medida_turno_do_par.py:265`, `:575`, `:586`, `:591` · `app/core/services/painel_op.py:89` · `app/ponto/turnos.py:2401` | **(a)** Retirar as duas projeções por batida na origem da carga. |
| `test_CATRACA_numeros_exatos_e_registro_no_mesmo_commit` | `assertLessEqual(measured, registered)` em `derivacoes_de_dia`: **73 ≤ 71**, falso. `app/core/tests/test_medida_turno_do_par.py:126`, `:524`, `:560` | **(a)** Corrigir os dois sítios que elevaram B1. `app/core/services/painel_op.py:89` · `app/ponto/turnos.py:2401` |
| `test_MORDE_candidato_amplo_novo_e_publicado_sem_travar_a_catraca` | `_catraca(mutant)` cai em **73 ≤ 71** antes de conferir `novo.py::civil` em `B2_menos_B1` e `novo.py::adaptador` em `A2_menos_A1`. `app/core/tests/test_medida_turno_do_par.py:524`, `:809` | **(a)** Corrigir a medição da árvore usada pelo mutante, nos mesmos dois sítios. `app/core/services/painel_op.py:89` · `app/ponto/turnos.py:2401` |
| `test_MORDE_chamada_morta_no_juiz_exige_registro_da_composicao` | `_catraca(mutant)` cai em **73 ≤ 71** antes do `assertRaisesRegex` que espera `composicao mudou: registrar no MESMO commit`. `app/core/tests/test_medida_turno_do_par.py:524`, `:666` | **(a)** Corrigir os dois B1 da c5. A composição real medida coincide com a registrada. `app/core/services/painel_op.py:89` · `app/ponto/turnos.py:2401` · `app/core/tests/test_medida_turno_do_par.py:529` |
| `test_MORDE_numero_curado_pede_registro_no_mesmo_commit` | O subteste reduz **73 → 72** e espera a regex `MESMO commit`. Recebe `72 not less than or equal to 71 : derivacoes_de_dia SUBIU: derivacao nova; ler o juiz do turno`. `app/core/tests/test_medida_turno_do_par.py:524`, `:948` | **(a)** Corrigir os dois B1. Com a medida em **71**, o mutante cai para **70** e alcança a guarda `DESCEU`. `app/core/tests/test_medida_turno_do_par.py:526`, `:952` |
| `test_a_classificar_publicado_sem_entrar_como_criterio_amplo` | `assertEqual(CLASSIFICAR, self.c['a_classificar_pela_regra'])`. `A2_menos_A1` é idêntico, **9 = 9**. `B2_menos_B1` tem **122 registrados, 119 medidos**. Saem `core/services/painel_op.py::montar_painel_operacional` e, em `ponto/turnos.py`, `_turno_aberto_calc`, `_turno_aberto_puro` e `turnos_abertos_de`. Entra `ponto/turnos.py::janela_do_turno_aberto`. `app/core/tests/test_medida_turno_do_par.py:346`, `:400`, `:467`, `:658` · `app/ponto/turnos.py:2210` | **(b)** Remedir e atualizar `CLASSIFICAR` a partir do código final da c6. `app/core/medida_turno_do_par.py:431` |
| `test_julgamento_tipo_so_na_autoridade_ou_allowlist` | `assertEqual(violacoes, [])`. Medido `['core/services/painel_op.py: 1 site(s) [91] SEM allowlist']`. `app/ponto/tests/test_contract_no_raw_tipo_judgment.py:78` · `app/core/services/painel_op.py:91` | **(a)** Delegar à autoridade a seleção de entradas da carga compartilhada. O painel consome a seleção de exibição e a entrada do turno julgado. `app/ponto/tests/test_contract_no_raw_tipo_judgment.py:13` · `app/core/services/painel_op.py:94` |
| `test_registro_por_sitio` | `assertEqual((novos, obsoletos), ([], []))`. Medidos **5 novos e 3 obsoletos**, discriminados abaixo. `app/ponto/tests/test_contract_no_batida_date.py:513`, `:532` | **(b)** Atualizar o registro dos sítios que restarem depois da cura de **(a)**. `app/ponto/tests/test_contract_no_batida_date.py:146`, `:246`, `:456` |
| `test_selo_turno_sem_derivacao_nova` | Chama a mesma `_catraca(c)` e cai em **73 ≤ 71**. A asserção seguinte, sobre a ausência de `CargaDaVida.__init__`, fica sem execução. `app/chamados/tests/test_e3_c8c_sem_banco.py:153`, `:162` · `app/core/tests/test_medida_turno_do_par.py:524` | **(a)** Corrigir a origem da alta no painel e no lote. `app/core/services/painel_op.py:89` · `app/ponto/turnos.py:2401` |

No contrato de data, todos os sítios abaixo têm ordinal `[1]`. `app/ponto/tests/test_contract_no_batida_date.py:110`, `:513`

- **Novos no painel** — `timestamp__date__range=(inicio, hoje)` e `timezone.localdate(batida.timestamp)`. `app/core/services/painel_op.py:83`, `:89`
- **Novos no juiz** — `timestamp__date__gte=inicio` em `_turno_aberto_calc` e em `turnos_abertos_de`, mais `timezone.localdate(b.timestamp)` em `turnos_abertos_de`. `app/ponto/turnos.py:2233`, `:2396`, `:2401`
- **Obsoletos** — `montar_painel_operacional / timestamp__date=hoje`, `_turno_aberto_calc / timestamp__date__gte=hoje - datetime.timedelta(days=2)` e `turnos_abertos_de / timestamp__date__gte=_d0`. `app/ponto/tests/test_contract_no_batida_date.py:248`, `:456`, `:458`

**Diagrama e arquivos protegidos.** Nenhum dos nove blocos acusa o diagrama. A saída Mermaid gerada em memória bateu com o `.mmd` da c5, **435 linhas**. A seção `tela` do `MAPA.md` também bateu com o censo estático, **108 sítios**, sendo **66 sem chamar, 5 chama e deriva e 37 não sei**. A comparação integral do `MAPA.md` ficou **[nao verificado]**, pois o gerador usa o resolvedor Django. O delta e os arquivos da cura proposta ficam fora de `app/config/crons.py`, `.claude/`, `models/` e da lista fechada de `bin/`. `app/core/management/commands/gerar_diagrama.py:799`, `:911` · `app/core/portas_da_tela.py:130` · `app/docs/ARQUITETURA.mmd:360` · `app/docs/MAPA.md:216` · `bin/codex_pergunta.sh:283`, `:297`

**Brief para o construtor da c6**

1. **Corrigir a carga na origem.** Partir de `0d451fa2b`. Usar uma única fonte para os limites civis da carga e aplicar os mesmos instantes no ORM e no lote em memória, da meia-noite local do primeiro dia até a meia-noite seguinte a `hoje`, exclusiva. O painel usa a mesma carga apurável para ler a atividade civil de hoje e a entrada de exibição das últimas 24 h. A seleção de `E` sai pela autoridade. Preservar o alcance atual dessa seleção, inclusive as entradas posteriores a hoje admitidas pela consulta, e usar a entrada julgada quando houver turno vivo. `app/ponto/turnos.py:2210`, `:2392`, `:2952` · `app/core/services/painel_op.py:77`, `:94`, `:272`
2. **Preservar o julgamento e a prova de custo.** Manter a atribuição inclusiva da borda da c4 e a expiração pelo juiz. Conferir a batida solta das **07:00**, a equivalência do lote fornecido com a carga própria nas bordas civis, a exclusão de retratadas da atividade e a prova de **uma consulta de Batida e uma de CelulaDia** na fixture de turno vivo. Conservar as assertivas e os mutantes. `app/ponto/turnos.py:308`, `:1982` · `app/ponto/tests/test_colabs_em_turno_stored.py:180` · `app/core/tests/test_e4_7iii_painel_e_presenca.py:133` · `app/core/tests/test_expiracao_aberta_leitores.py:169`
3. **Remedir e certificar no mesmo commit.** Cobrar **9 pareadores e 71 derivações** para a cura mínima, sem elevar o teto nem afrouxar a allowlist de tipo. Atualizar `CLASSIFICAR` e o registro civil conforme os sítios efetivos da c6. Conferir `ARQUITETURA.mmd` e `MAPA.md` pelo gerador na cópia e incluir os derivados se houver diferença. Rodar o recorte dos nove, os testes de borda e custo e a inteira da c6 antes do opus final. `app/core/tests/test_medida_turno_do_par.py:126`, `:524`, `:658` · `app/ponto/tests/test_contract_no_raw_tipo_judgment.py:17` · `app/ponto/tests/test_contract_no_batida_date.py:527` · `app/core/management/commands/gerar_diagrama.py:921` · `CLAUDE.md:153` · `.claude/skills/cura-e-selos/SKILL.md:38`

## 06/12 03:47 · sessao 3111b48b01c7 · - · - · origem=Ronald (tmux)

RESUMO: vermelho | proximo: corrigir a carga compartilhada do c5 e remedir os selos | onde: app/core/services/painel_op.py:82
leis lidas: LEI-AKITA (CLAUDE.md:8), universo apurável e zonas invioláveis (CLAUDE.md:118), MÃO ÚNICA (CLAUDE.md:152), PETREA (CLAUDE.md:239, bin/codex_pergunta.sh:273), L-073/L-085/L-106/L-123 (app/docs/LEIS.md:100,117,132,144), cura e selos (.claude/skills/cura-e-selos/SKILL.md:11), suite e pistas (.claude/skills/suite-e-pistas/SKILL.md:11), teto temporal (.claude/skills/ponto-e-escala/SKILL.md:11) e diagrama (.claude/skills/mapa-sistema/SKILL.md:11).

A medição AST somente leitura deu **71 derivações no main e na c4, 73 na c5**. As duas entradas novas em B1 são a projeção civil usada pela cobertura do painel e o filtro civil em memória das batidas entregues ao juiz em lote. A primeira alimenta `teve_atividade`. A segunda recorta insumos dentro da autoridade de turno aberto, que tem uma raiz diferente da composição medida pela catraca. `pareadores` ficou em **9**. Nenhum dos nove blocos mostrou causa de classe **(c)**. RC, rodapé final da inteira e resultado em produção **[nao verificado]**. `app/core/medida_turno_do_par.py:197`, `app/core/medida_turno_do_par.py:335`, `app/core/medida_turno_do_par.py:425`, `app/core/services/painel_op.py:89`, `app/core/services/painel_op.py:272`, `app/ponto/turnos.py:2401`.

### Os nove FAIL

| Falha | Assertiva e valor exato | Classe e cura mínima |
|---|---|---|
| `test_CATRACA_linhas_reais_congeladas_exigem_registro_no_mesmo_commit` | `assertEqual(CONTAGENS_REGISTRADAS, ocorrências)`. O diff integral da medição tem dois pares B1 novos, ambos **ausente → 1**: `core/services/painel_op.py::montar_painel_operacional` na linha **89** e `ponto/turnos.py::turnos_abertos_de` na linha **2401**. Ocorrências de dia **131 → 133**, de par **9 → 9**. | **(a)** detectado pelo selo. Corrigir os dois recortes e medir de novo antes de atualizar qualquer registro. `app/core/tests/test_medida_turno_do_par.py:265`, `app/core/tests/test_medida_turno_do_par.py:575`. |
| `test_CATRACA_numeros_exatos_e_registro_no_mesmo_commit` | `assertLessEqual(measured, registered)` em `derivacoes_de_dia`: **73 ≤ 71**, falso. B1 medido **70**, registrado **68**. | **(a)**. Curar os dois sítios que fizeram a alta. A primeira assertiva barra antes da conferência de critérios e identidades. `app/core/tests/test_medida_turno_do_par.py:126`, `app/core/tests/test_medida_turno_do_par.py:521`, `app/core/tests/test_medida_turno_do_par.py:559`. |
| `test_MORDE_candidato_amplo_novo_e_publicado_sem_travar_a_catraca` | `_catraca(mutant)` falhou em **73 ≤ 71**, antes das assertivas sobre `novo.py::civil` e `novo.py::adaptador`. | **(a), cascata** da alta da árvore. A cura é a mesma da catraca numérica. `app/core/tests/test_medida_turno_do_par.py:524`, `app/core/tests/test_medida_turno_do_par.py:809`. |
| `test_MORDE_chamada_morta_no_juiz_exige_registro_da_composicao` | `_catraca(mutant)` falhou em **73 ≤ 71**, antes de testar a inclusão de `novo.py::novo` na composição e a mensagem esperada. A composição da c5 sem o mutante coincide com a registrada. | **(a), cascata**. Corrigir a alta e preservar a prova da composição. `app/core/tests/test_medida_turno_do_par.py:128`, `app/core/tests/test_medida_turno_do_par.py:666`, `app/core/medida_turno_do_par.py:442`. |
| `test_MORDE_numero_curado_pede_registro_no_mesmo_commit` | No subteste `derivacoes_de_dia`, o mutante tira **1** de **73**. `assertRaisesRegex(..., 'MESMO commit')` recebeu **`72 not less than or equal to 71 : derivacoes_de_dia SUBIU: derivacao nova; ler o juiz do turno`**. | **(a), cascata**. Com a base em **71**, o mutante de **70** alcança a guarda de baixa que o teste exige. `app/core/tests/test_medida_turno_do_par.py:521`, `app/core/tests/test_medida_turno_do_par.py:948`. |
| `test_a_classificar_publicado_sem_entrar_como_criterio_amplo` | `assertEqual(CLASSIFICAR, a_classificar_pela_regra)`. `A2_menos_A1` ficou com **9**. `B2_menos_B1` foi de **122 → 119**. Saíram `montar_painel_operacional`, `_turno_aberto_calc`, `_turno_aberto_puro` e `turnos_abertos_de`. Entrou `janela_do_turno_aberto`. | **(b)**. Republicar `CLASSIFICAR` a partir do censo final. A lista é informativa e tem assertivas que a mantêm fora dos contadores estreitos. `app/core/tests/test_medida_turno_do_par.py:346`, `app/core/tests/test_medida_turno_do_par.py:400`, `app/core/tests/test_medida_turno_do_par.py:467`, `app/core/tests/test_medida_turno_do_par.py:657`, `app/ponto/turnos.py:2210`. |
| `test_julgamento_tipo_so_na_autoridade_ou_allowlist` | `assertEqual(violacoes, [])` recebeu **`['core/services/painel_op.py: 1 site(s) [91] SEM allowlist']`**. | **(a)**. Delegar a seleção da entrada a `ponto.turnos`. O resultado dessa seleção chega ao ramo que dá `status='encerrado'`, portanto o comparador participa de uma decisão do painel. `app/ponto/tests/test_contract_no_raw_tipo_judgment.py:13`, `app/ponto/tests/test_contract_no_raw_tipo_judgment.py:78`, `app/core/services/painel_op.py:91`, `app/core/services/painel_op.py:183`. |
| `test_registro_por_sitio` | `assertEqual((novos, obsoletos), ([], []))` recebeu **5 novos e 3 obsoletos**, todos com ordinal **`[1]`**. O delta exato está abaixo. | **(b)** para o inventário. Os sítios do painel e o filtro em memória dependem da cura **(a)**. Conferir a saída final e atualizar apenas as projeções que de fato sobrarem, com a justificativa por sítio. `app/ponto/tests/test_contract_no_batida_date.py:146`, `app/ponto/tests/test_contract_no_batida_date.py:513`, `app/ponto/tests/test_contract_no_batida_date.py:532`. |
| `test_selo_turno_sem_derivacao_nova` | Chamou a mesma `_catraca(c)` e falhou em **73 ≤ 71**, antes do `assertNotIn` sobre `CargaDaVida.__init__`. | **(a), cascata**. A cura é nos dois sítios B1 da c5. `app/chamados/tests/test_e3_c8c_sem_banco.py:153`, `app/chamados/tests/test_e3_c8c_sem_banco.py:162`, `app/core/tests/test_medida_turno_do_par.py:524`. |

**Delta exato de `test_registro_por_sitio`**

- **Novos no painel:** `montar_painel_operacional [1] timestamp__date__range=(inicio, hoje)` e `montar_painel_operacional [1] timezone.localdate(batida.timestamp)`. `app/core/services/painel_op.py:83`, `app/core/services/painel_op.py:89`.
- **Novos em `ponto/turnos.py`:** `_turno_aberto_calc [1] timestamp__date__gte=inicio`, `turnos_abertos_de [1] timestamp__date__gte=inicio` e `turnos_abertos_de [1] timezone.localdate(b.timestamp)`. Os dois `__gte` são mudanças de expressão de carga para a mesma janela inclusiva de três dias. `app/ponto/turnos.py:2210`, `app/ponto/turnos.py:2233`, `app/ponto/turnos.py:2396`, `app/ponto/turnos.py:2401`.
- **Obsoletos:** `montar_painel_operacional [1] timestamp__date=hoje`, `_turno_aberto_calc [1] timestamp__date__gte=hoje - datetime.timedelta(days=2)` e `turnos_abertos_de [1] timestamp__date__gte=_d0`. O registro separado de `batida__timestamp__date=hoje` corresponde ao filtro de geofence que a c5 ainda usa. `app/ponto/tests/test_contract_no_batida_date.py:246`, `app/ponto/tests/test_contract_no_batida_date.py:456`, `app/core/services/painel_op.py:98`.

**Diagrama e escopo protegido.** O `ARQUITETURA.mmd` da c5 bateu byte a byte com a saída montada em memória pelo gerador. O nó `tela` tem **12 com juiz, 1 sem juiz, 108 sítios registrados**. A cobertura AST do `MAPA.md` também bateu no trecho conferido. O trecho de rotas Django e o selo completo **[nao verificado]**. Na próxima volta, rodar o gerador em modo de conferência e incluir no mesmo commit apenas os derivados cujo conteúdo mudar. Os arquivos candidatos à cura abaixo incluem **zero PETREA, zero `crons.py` e zero caminhos em `models/`**. `app/docs/ARQUITETURA.mmd:360`, `app/docs/MAPA.md:92`, `app/core/management/commands/gerar_diagrama.py:799`, `app/core/management/commands/gerar_diagrama.py:911`, `app/docs/LEIS.md:132`, `bin/codex_pergunta.sh:283`, `bin/codex_pergunta.sh:293`.

### Brief para o construtor da c6

1. **Corrigir a origem em `ponto.turnos` e fazer o painel consumir o resultado.** Manter uma carga apurável de batidas e uma de células. A autoridade da carga deve separar, por limites locais de instante, a janela inclusiva do juiz e a atividade civil de hoje. Deve também entregar a última entrada apurável do recorte de apresentação de 24 h. Preservar a precedência da entrada do turno vivo na exibição e a borda noturna inclusiva da c4. `app/ponto/turnos.py:308`, `app/ponto/turnos.py:2210`, `app/ponto/turnos.py:2392`, `app/ponto/turnos.py:2952`, `app/core/services/painel_op.py:77`, `app/core/services/painel_op.py:94`.
2. **Remedir antes de registrar.** Confirmar a eliminação dos dois B1 novos contra a base **71 derivações, 68 B1, 131 ocorrências de dia e 9 pareadores**. Republicar `CLASSIFICAR` e acertar o inventário civil a partir do código final. Preservar os predicados, tetos e mutantes dos selos. `app/core/tests/test_medida_turno_do_par.py:23`, `app/core/tests/test_medida_turno_do_par.py:521`, `app/core/tests/test_medida_turno_do_par.py:657`, `app/ponto/tests/test_contract_no_batida_date.py:526`.
3. **Provar a volta na cópia.** Rodar os nove seletores, a regressão de entrada retratada, a borda noturna, a igualdade entre leitores e o teste de carga compartilhada que exige **`ponto_batida=1` e `escala_celuladia=1`** na fixture. Conferir o diagrama, colher a inteira verde do mesmo commit e seguir para a verificação final de MÃO ÚNICA. Padrão da cura **fonte única**, com **zero juízes novos**. `app/core/tests/test_e4_7_painel_entrada_retratada.py:59`, `app/ponto/tests/test_colabs_em_turno_stored.py:189`, `app/core/tests/test_expiracao_aberta_leitores.py:155`, `app/core/tests/test_expiracao_aberta_leitores.py:169`, `app/core/tests/test_selo_diagrama_do_codigo.py:44`, `app/docs/GLOSSARIO.md:11`, `CLAUDE.md:58`, `.claude/skills/cura-e-selos/SKILL.md:38`.

## 06/12 03:26 · sessao cd06f512ce10 · BECO-FIO-FECHADO-CELULA-ABERTA · construtor · origem=Code

**c80 verde em memória.** `Ran 28 tests in 9.185s` / `OK` (rc 0), incluindo os controles O66 de competência fechada, reativação e D5. O fixture OS6 recebeu as quatro adaptações da triagem. Os oito métodos de teste e as 68 asserções de `_conferir` são idênticos aos da base por AST. [Veredito](/home/ronald/wt-codex-beco-fio-fechado-celula-aberta-213503/app/r.md:73) · [OS6](/home/ronald/wt-codex-beco-fio-fechado-celula-aberta-213503/app/ponto/tests/test_os6_turno_aberto_saida.py:93) [nao verificado]

Os três selos de comportamento deram RED por asserção com quatro mutantes do cartório aplicados em memória: [nao verificado]

- **Sem adesão.** Omitir a dispensa deixou apagada a lâmpada da ausência integral aprovada. [Prova](/home/ronald/wt-codex-beco-fio-fechado-celula-aberta-213503/app/r.md:14)
- **Ramo normal.** Omitir a dispensa na ata entregue ao T4.2 e reaplicá-la na lavra fez as listas de lâmpadas divergirem. [Prova](/home/ronald/wt-codex-beco-fio-fechado-celula-aberta-213503/app/r.md:15)
- **Justificativa.** Trocar o dia da grade por `None`, em cada ramo separadamente, fez sumir `dispensada='justificativa'`. [Prova](/home/ronald/wt-codex-beco-fio-fechado-celula-aberta-213503/app/r.md:16)

Cada selo voltou a `OK` com a fonte original. O SHA-256 do cartório coincide com `HEAD`. [Reprodução e hash](/home/ronald/wt-codex-beco-fio-fechado-celula-aberta-213503/app/r.md:10) · [Mensagem de commit](/home/ronald/wt-codex-beco-fio-fechado-celula-aberta-213503/app/msg_c80.txt:1) [nao verificado]

`manage.py test` parou na importação de `django.core`. A suíte inteira no runner Django e o efeito em produção ficam [nao verificado]. A certificação segue com Code e opus verificador. [Registro da limitação](/home/ronald/wt-codex-beco-fio-fechado-celula-aberta-213503/app/r.md:75) [nao verificado]

## 06/12 03:23 · sessao e0e33430f195 · CRON-NAO-CABE-SOMBRA-87-MIN · leitura · origem=Code

RESUMO: vermelho 1 | proximo: ajustar os oito horários da proposta e regerar o diagrama | onde: app/chamados/tests/test_contract_crons.py:100  
leis lidas: A4 cron como código (`app/config/crons.py:1`), A5/A5.3 ordem dos estágios (`app/config/crons.py:16`, `app/chamados/tests/test_contract_crons.py:63`), B6 duração, dependências e sobreposição (`app/chamados/tests/test_contract_crons.py:242`, `app/config/orcamento_cron.py:98`), B9 diagrama gerado (`app/core/management/commands/gerar_diagrama.py:2`).

**Classe (a).** Reproduzi na cópia os **27 pares invertidos no A5** e **zero sobreposições no B6**. O A5 exige `grade → cobranca → reconciliacao → auditoria → alerta` e tem lista de exceções vazia. A própria grade registra a aplicação anterior dessa regra a `censo_fase_12x36`, agendado às 07:46 porque 08:20 o colocaria depois dos alertas. `app/config/crons.py:16` · `app/config/crons.py:692` · `app/chamados/tests/test_contract_crons.py:78` · `app/chamados/tests/test_contract_crons.py:87` · `app/config/orcamento_cron.py:98`

### 1. O que a c12 mudou

| Cron | Horário anterior documentado | c12 na cópia | Fonte |
|---|---:|---:|---|
| `health_crawl` | 05:37 | 05:38 | `app/config/crons.py:433` |
| `auditar_invariantes_chamados` | 07:18 | **08:12** | `app/config/crons.py:578` |
| `pipeline_placar` | 07:47 | **08:23** | `app/config/crons.py:695`, `app/config/crons.py:824` |
| `vigiar_motor_autoridade` | domingo 07:48 | **domingo 08:24** | `app/config/crons.py:639` |
| `pautas_do_esmeril` | 08:40 em registro histórico | 08:41 | `app/docs/TICKETS.md:1139`, `app/config/crons.py:704` |
| `vigiar_familia_escala` | segunda 07:55 | segunda 08:42 | `app/config/crons.py:815` |

A comparação exata com `f7544e0e8` fica **[nao verificado]**. A cópia disponível veio sem histórico Git. Os horários anteriores da tabela vêm dos registros locais citados.

Cada célula das três colunas de auditoria é um par invertido, com o início da auditoria à esquerda e o do alerta à direita. O A5 compara hora e minuto numéricos sem cruzar dias da semana, por isso a auditoria de domingo também forma par com `vigiar_familia_ausencia` de segunda. `gerar_alertas` usa `8,18` no campo de hora e fica fora desse teste. `app/chamados/tests/test_contract_crons.py:67` · `app/chamados/tests/test_contract_crons.py:87` · `app/config/crons.py:642` · `app/config/crons.py:813` · `app/config/crons.py:823`

| Alerta | `auditar_invariantes_chamados` | `pipeline_placar` | `vigiar_motor_autoridade` | Fonte do alerta |
|---|---:|---:|---:|---|
| `alertar_disputas_pendentes` | 08:12 > 08:10 | 08:23 > 08:10 | 08:24 > 08:10 | `app/config/crons.py:822` |
| `alertar_ferias_vencendo` | 08:12 > 07:59 | 08:23 > 07:59 | 08:24 > 07:59 | `app/config/crons.py:779` |
| `alertar_justificativas_sla` | 08:12 > 07:57 | 08:23 > 07:57 | 08:24 > 07:57 | `app/config/crons.py:663` |
| `alertar_retornos` | 08:12 > 07:58 | 08:23 > 07:58 | 08:24 > 07:58 | `app/config/crons.py:664` |
| `escalonar_documentos_ausencia` | 08:12 > 07:53 | 08:23 > 07:53 | 08:24 > 07:53 | `app/config/crons.py:786` |
| `pautas_de_ferias` | 08:12 > 08:02 | 08:23 > 08:02 | 08:24 > 08:02 | `app/config/crons.py:782` |
| `suporte_hasner` | 08:12 > 08:05 | 08:23 > 08:05 | 08:24 > 08:05 | `app/config/crons.py:832` |
| `vigia_entrada_faltante` | 08:12 > 07:52 | 08:23 > 07:52 | 08:24 > 07:52 | `app/config/crons.py:808` |
| `vigiar_familia_ausencia` | 08:12 > 07:54 | 08:23 > 07:54 | 08:24 > 07:54 | `app/config/crons.py:813` |

### 2. Grade que passa A5 e B6

Alterar apenas os `sched` abaixo. A escolha de **07:17** para o auditor abre 11 minutos até `vigia_plantio_overnight`, cujo horário de **07:28** é fixado por outro teste. O único alerta movido é `vigia_entrada_faltante`, três minutos mais tarde, para liberar a passagem da auditoria de domingo antes do primeiro alerta. `app/config/crons.py:708` · `app/config/crons.py:804` · `app/core/tests/test_cron_mede_as_0405.py:21`

| Cron | c12 → proposta | Duração → fim previsto | Fontes |
|---|---|---|---|
| `auditar_invariantes_chamados` | 08:12 → **07:17** | 614 s → 07:27:14 | `app/config/crons.py:580`, `app/config/crons_duracao.json:11` |
| `lavrar_vigencia_impossivel` | 07:17 → **07:33** | 30 s → 07:33:30 | `app/config/crons.py:538`, `app/config/crons_duracao.json:52` |
| `tripwire_tipo_batida` | 07:25 → **07:35** | 45 s → 07:35:45 | `app/config/crons.py:741`, `app/config/crons_duracao.json:103` |
| `marcar_foto_ausente_retro` | 07:26 → **07:39** | 30 s → 07:39:30 | `app/config/crons.py:751`, `app/config/crons_duracao.json:55` |
| `negou_fogo_diario.sh` | 07:27 → **07:41** | 30 s → 07:41:30 | `app/config/crons.py:773`, `app/config/crons_duracao.json:56` |
| `pipeline_placar` | 08:23 → **07:47** | 30 s → 07:47:30 | `app/config/crons.py:825`, `app/config/crons_duracao.json:60` |
| `vigiar_motor_autoridade` | domingo 08:24 → **domingo 07:48** | 288 s → 07:52:48 | `app/config/crons.py:643`, `app/config/crons_duracao.json:121` |
| `vigia_entrada_faltante` | 07:52 → **07:55** | 30 s → 07:55:30 | `app/config/crons.py:808`, `app/config/crons_duracao.json:112` |

- **A5.** Executei o método do teste com a proposta em memória e obtive **zero pares invertidos**. O último início de auditoria fica às 07:48 e o primeiro alerta às 07:53. No domingo, a última auditoria termina às 07:52:48, com **12 s de folga** até esse alerta. `app/chamados/tests/test_contract_crons.py:87` · `app/config/crons.py:643` · `app/config/crons.py:786` · `app/config/crons_duracao.json:121`
- **B6.** Executei as verificações de sobreposição e dependências com as durações da cópia. Resultado de **zero sobreposições em 81 disparos fixos**, incluindo RAW, horários em lista, empresas e dias em comum, e **zero violações de dependência**. Para o auditor das 07:17, o teste calcula os fins de `apurar_furos_diarios` e `flip_automatico` em 06:50 e 07:13. Para o placar das 07:47, o fim do auditor arredonda para 07:28. A suíte inteira sobre a proposta e a execução em produção ficam **[nao verificado]**. `app/chamados/tests/test_contract_crons.py:243` · `app/chamados/tests/test_contract_crons.py:272` · `app/chamados/tests/test_contract_crons.py:308` · `app/config/orcamento_cron.py:67` · `app/config/orcamento_cron.py:98`

### 3. Docs derivados

- **`CRONS.md`** muda de novo. Atualizar a lista de consulta no mesmo commit da grade, com os novos horários em ordem. A instrução de manutenção está no próprio documento. `app/docs/CRONS.md:7` · `app/docs/CRONS.md:65`
- **`ARQUITETURA.mmd`** muda em **seis rótulos** de horário, conforme a comparação do bloco gerado em memória. O pipeline do diagrama inclui comandos diários com hora e minuto numéricos, então o RAW `negou_fogo_diario.sh` e o semanal `vigiar_motor_autoridade` ficam fora dos rótulos horários. No ambiente de teste com o `app/` da cópia montado, o comando é **`python manage.py gerar_diagrama --settings=config.settings.ci`**. Ele grava também `MAPA.md`. O atalho `bin/gerar_diagrama.py` aponta para o contêiner `saas_core`. `app/core/management/commands/gerar_diagrama.py:161` · `app/core/management/commands/gerar_diagrama.py:931` · `bin/molde_fatia/rodar.sh:19` · `bin/gerar_diagrama.py:15`

## 06/12 03:13 · sessao 1b6f73fc7c83 · BECO-FIO-FECHADO-CELULA-ABERTA · leitura · origem=Code

RESUMO: vermelho | proximo: trocar os dois selos de contagem por selos de comportamento e completar o fixture OS6 no c80 | onde: app/ponto/tests/test_os6_turno_aberto_saida.py:494  
leis lidas: L-002, L-007 e L-061 (`app/docs/LEIS.md:60`, `app/docs/LEIS.md:65`, `app/docs/LEIS.md:95`), L-092 (`app/docs/LEIS.md:125`), T4.2 (`SERIE_T.md:223`, `SERIE_T.md:227`), avais O66-CURA-0512-1945 e GRADE-E-O66-LEI-0512-2045 (`app/docs/PROMPTS.md:3550`, `app/docs/PROMPTS.md:3551`).

**Dos dez vermelhos, 2 são (b), 8 são (c) e 0 demonstram (a).** Reproduzi os dez em memória. Os seis testes de efeito da dispensa passaram, e os oito de OS6 passaram após completar apenas o fixture em memória, com as asserções originais. A suíte inteira após a cura, o diff contra o pai de c79, o texto integral do aval `BECO-PERGUNTA-AO-T42-0612-0155` e o efeito em produção ficam [nao verificado]. `app/ponto/tests/test_ausencia_ata_dispensa.py:21` `app/ponto/tests/test_ausencia_ata_dispensa.py:50` `app/ponto/tests/test_os6_turno_aberto_saida.py:91`

### Dispensa na ata

A contagem antiga incluía duas montagens no ramo normal, uma para leitura durante o julgamento e outra para gravar. A cópia atual monta a ata com dispensa, entrega essa ata ao T4.2 e reaproveita suas lâmpadas na lavra. O ramo sem adesão monta sua própria ata com dispensa. L-002, L-007 e L-061 sustentam o contrato de uma mesma ata para leitura e lavra. O número de chamadas é detalhe da implementação. `app/chamados/tests/e4b_c12_base.json:24` `app/ponto/services/cartorio.py:1323` `app/ponto/services/cartorio.py:1459` `app/ponto/services/cartorio.py:1948` `app/docs/LEIS.md:60` `app/docs/LEIS.md:65` `app/docs/LEIS.md:95`

| Vermelho | Classe | Cura mínima |
|---|---|---|
| `MORDE_o_cartorio_dispensa_nos_tres_lugares_em_que_monta_a_ata` | **(b)**. Conta três chamadas onde hoje há dois caminhos de montagem. `app/ponto/tests/test_ausencia_ata_dispensa.py:47` | Selar que a ausência integral aprovada produz lâmpada dispensada no ramo sem adesão e que, no ramo normal, as lâmpadas apresentadas ao T4.2 são as que a lavra recebe. `app/ponto/services/cartorio.py:1323` `app/ponto/services/cartorio.py:1461` `app/ponto/services/cartorio.py:1952` |
| `MORDE_os_tres_lugares_passam_o_dia` | **(b)**. Cai na contagem antes de conferir `dia=`. As duas chamadas atuais passam o dia da grade. `app/ponto/tests/test_ausencia_ata_dispensa.py:79` `app/ponto/services/cartorio.py:1323` `app/ponto/services/cartorio.py:1461` | Selar, nos dois caminhos, que `dia['justificado']` chega à lâmpada lavrada como `dispensada='justificativa'`. Esse é o efeito exigido por ATA-NAO-DISPENSA-JUSTIFICADA e L-061. `app/ponto/tests/test_ausencia_ata_dispensa.py:74` `app/docs/BACKLOG.md:1686` `app/docs/LEIS.md:95` |

### OS6

A cura comum é **completar o fixture para executar o T4.2 real**. Nos oito casos reproduzi o mesmo `ImportError`: o leitor importa `INSUMO_DIA_SEM_TRABALHO`, ausente no módulo substituído pelo fixture. O receiver registra a exceção e a célula conserva a ata da varredura. O evento ainda existe porque o núcleo o emite ao fechar o turno. O cartório consulta a autoridade certa, com a ata desta lavra. A adaptação pendente que explica esses oito vermelhos está no fixture. `app/ponto/tests/test_os6_turno_aberto_saida.py:340` `app/ponto/tests/test_os6_turno_aberto_saida.py:494` `app/escala/services/leitor_celula.py:359` `app/ponto/signals.py:97` `app/ponto/nucleo.py:68` `app/ponto/services/cartorio.py:1459`

| Vermelho | Classe | O que a cura do fixture recupera |
|---|---|---|
| `RED_42148_saida_religa_no_corte` | **(c)** | Elimina o `engolido` e permite que a saída lavrada acenda o marco que a religação exige. `app/ponto/tests/test_os6_turno_aberto_saida.py:624` `app/chamados/rejuncao.py:146` |
| `RED_e2_falha_de_c7` | **(c)** | A pergunta chega a `pode_fechar`, onde a falha injetada testa rollback e nova tentativa. `app/ponto/tests/test_os6_turno_aberto_saida.py:557` `app/ponto/tests/test_os6_turno_aberto_saida.py:588` `app/chamados/reconciliador.py:723` |
| `RED_e2_falha_de_carimbo` | **(c)** | A pergunta chega à escrita do carimbo, onde a falha injetada deve subir ao outbox. `app/ponto/tests/test_os6_turno_aberto_saida.py:181` `app/ponto/tests/test_os6_turno_aberto_saida.py:588` `app/chamados/reconciliador.py:700` |
| `RED_e2_falha_python_do_c6` | **(c)** | A pergunta religada chega à leitura de C6 que o teste faz falhar. `app/ponto/tests/test_os6_turno_aberto_saida.py:559` `app/ponto/tests/test_os6_turno_aberto_saida.py:588` `app/chamados/reconciliador.py:801` |
| `RED_e2_retem_setembro_entregue_e_processa_novembro` | **(c)** | Setembro é montado copiando a célula depois da batida. Com a lavra interrompida, a cópia sai `furo` e o seletor a exclui antes da retenção. Com a lavra, o controle volta a alcançar K6. `app/ponto/tests/test_os6_turno_aberto_saida.py:536` `app/ponto/tests/test_os6_turno_aberto_saida.py:547` `app/chamados/reconciliador.py:757` |
| `RED_falha_da_fabrica` | **(c)** | O primeiro bloco volta a carimbar e fechar. A falha posterior da fábrica deixa o evento pendente e preserva esses atos. `app/ponto/tests/test_os6_turno_aberto_saida.py:578` `app/chamados/reconciliador.py:1531` |
| `RED_k6_falha_no_insert_da_retencao` | **(c)** | O mesmo filtro de setembro interrompe o teste antes do INSERT. Com a célula lavrada, a injeção volta a testar que falha no INSERT impede a baixa. `app/ponto/tests/test_os6_turno_aberto_saida.py:423` `app/ponto/tests/test_os6_turno_aberto_saida.py:547` `app/ponto/tests/test_os6_turno_aberto_saida.py:585` `app/chamados/reconciliador.py:1582` |
| `RED_outbox_reserva_evento_posterior` | **(c)** | A asserção da reserva do evento futuro já passa no anexo. A falha vem depois, no contador do receiver. Corrigir o fixture recupera a lavra e mantém a prova do corte temporal. `app/ponto/tests/test_os6_turno_aberto_saida.py:604` `app/ponto/tests/test_os6_turno_aberto_saida.py:624` `app/chamados/reconciliador.py:1513` |

### Para o construtor c80

1. Completar `SaidaDepoisDaVarreduraTest._conferir` com `data_admissao` anterior a setembro, a constante real `INSUMO_DIA_SEM_TRABALHO`, a exportação de `DISPENSA_POR_JUSTIFICATIVA` no cartório isolado e `status_do_delta` no módulo `escala.utils` do fixture. Confirmei **8/8** com essas quatro adaptações em memória, executando o leitor T4.2 e a graduação reais. `app/ponto/tests/test_os6_turno_aberto_saida.py:151` `app/ponto/tests/test_os6_turno_aberto_saida.py:282` `app/ponto/tests/test_os6_turno_aberto_saida.py:465` `app/ponto/tests/test_os6_turno_aberto_saida.py:494` `app/escala/services/leitor_celula.py:54` `app/escala/services/leitor_celula.py:80` `app/escala/services/leitor_celula.py:365`
2. Substituir os dois selos de contagem pelos selos de comportamento acima. A mutação que omite a dispensa ou perde o dia da grade deve voltar a dar vermelho. `app/ponto/tests/test_ausencia_ata_dispensa.py:42` `app/ponto/tests/test_ausencia_ata_dispensa.py:74` `CLAUDE.md:22`
3. Rodar os dois módulos e os controles O66 de competência fechada, reativação e D5. Depois, rodar a inteira no hash de c80. A consulta ao T4.2 e a guarda recortada de O66 ficam nos sítios atuais. `app/chamados/tests/test_o66_classe_c_memoria.py:240` `app/chamados/tests/test_o66_classe_c_memoria.py:291` `app/chamados/tests/test_o66_classe_c_memoria.py:319` `app/ponto/services/cartorio.py:1170` `app/ponto/services/cartorio.py:1465` `app/ponto/services/cartorio.py:2169`

## 06/12 03:08 · sessao b562f609b424 · E4C-F8-FILA-POS-POUSO · construtor · origem=Code

A c23 ajusta os quatro dublês à leitura de C21, preserva os asserts e tetos e corrige o B023 na origem ao capturar `fonte=fonte` no teste de horizonte. [Relatório da c23](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-015822/app/r.md:1) · [Mensagem de commit](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-015822/app/msg_c23.txt:1) [nao verificado]

A execução da Folha e do teste de horizonte registrou `Ran 48 tests` e `OK (skipped=4)`. R15 e o caso de pendência administrativa da Grade passaram em memória. Os módulos completos de Chamados e Grade ficaram bloqueados pela falta de Django [nao verificado]. O Ruff local 0.17.4 passou em todo o `app/`. A versão fixada, 0.16.4, fica [nao verificado]. [Execuções locais](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-015822/app/r.md:16) · [Ruff](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-015822/app/r.md:14) [nao verificado]

**Mutantes exercitados**

- Remover `respondida` em R15 reproduziu os dois erros e a falha do coletor. Forçar `True` ou `False` fez falhar, respectivamente, a expectativa de Q3 ou Q4. [R15](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-015822/app/r.md:10) [nao verificado]
- Remover `respondida` de `_validar` reproduziu cinco erros na Folha e em c6. Removê-lo das leituras de 81 e 83 reproduziu o erro de c2. [Folha e c6](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-015822/app/r.md:11) · [Folha c2](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-015822/app/r.md:12) [nao verificado]
- Remover `respondida` de `ler_tarefa` reproduziu o erro de pendência administrativa em memória. Remover `fonte=fonte` voltou a disparar B023. [Grade](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-015822/app/r.md:13) · [Ruff](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-015822/app/r.md:14) [nao verificado]

## 06/12 03:02 · sessao 621e25513ece · E4C-F8-FILA-POS-POUSO · leitura · origem=Code

RESUMO: vermelho | bloqueia 14 | proximo: c23 corrigir os dubles e obter o diagnostico do Ruff | onde: app/chamados/services/tarefa_do_dia.py:175  
leis lidas: LEI-AKITA 1, 2 e 5 (`CLAUDE.md:11`, `CLAUDE.md:14`, `CLAUDE.md:22`), L-130 (`app/docs/LEIS.md:151`), contrato do Esmeril (`app/core/tests/test_contract_esmeril.py:1`, `app/ruff.toml:5`)

Dos 14 registros, **13 são (b)**, incluindo o `FAIL` agregado de R15, e **1 é (c)**. **(a)** fica sem regressão de produção demonstrada por esses vermelhos. C19 lê `leitura.respondida`, preenchido pelo resultado de **C21** sobre `DecisaoPergunta.composta(..., agora=agora)`. C21 julga o par instante e texto, e o compositor recorta a sequência antes de reduzi-la. A autoridade está correta, sem leitura lateral de resposta em C19. `app/chamados/tests/test_e3_portas_tarefa.py:762`, `app/chamados/tests/test_e3_portas_tarefa.py:771`, `app/core/tests/test_contract_esmeril.py:24`, `app/chamados/services/tarefa_do_dia.py:175`, `app/chamados/services/tarefa_do_dia.py:448`, `app/core/juizes.py:313`, `app/chamados/juizes.py:1722`, `app/chamados/models.py:4821`

| Vermelho | Classe | Cura mínima para c23 |
|---|---|---|
| R15 `ERROR` Q3 e `ERROR` Q4 | **(b)** | Preencher `LeituraFixture.respondida` com `False` em Q3 e `True` em Q4. Os casos já distinguem resposta vazia de resposta com texto. `app/chamados/tests/test_e3_portas_tarefa.py:738`, `app/chamados/tests/test_e3_portas_tarefa.py:762` |
| R15 `FAIL` agregado | **(b)** | Mesma cura. Os erros de Q3 e Q4 interrompem os subtestes antes de `coletor.append`, e a comparação final exige as duas linhas. O ensaio em memória reproduziu os dois erros e o `FAIL`, e passou com a correção só no dublê. `app/chamados/tests/test_e3_portas_tarefa.py:759`, `app/chamados/tests/test_e3_portas_tarefa.py:767`, `app/chamados/tests/test_e3_portas_tarefa.py:771` |
| Folha `JA_1039`, `JA_941`, `JA_995` e `SP_876` | **(b)** | Pôr `respondida=True` na leitura sintética de `_validar`, que já fornece resposta com texto. Em `SP_876`, a quebra vem da chamada a `_validar` para o outro dia. `app/folha/tests/test_os6_botao_do_dia.py:41`, `app/folha/tests/test_os6_botao_do_dia.py:44`, `app/folha/tests/test_os6_botao_do_dia.py:59`, `app/folha/tests/test_os6_botao_do_dia.py:111` |
| Folha `_c2`, `test_C19_ancora_terminal_nao_herda_alcance_da_outra_instancia` | **(b)** | Preencher `respondida=True` nas leituras de 81 e 83, as duas respostas textuais. A pergunta 82 tem ato de absorção. `app/folha/tests/test_os6_botao_do_dia_c2.py:425`, `app/folha/tests/test_os6_botao_do_dia_c2.py:429` |
| Folha `_c6`, `test_RED_validar_fora_da_fila_abre_pergunta_do_cartao_vigente` | **(b)** | A correção em `_validar` cobre este teste pelo helper importado. `app/folha/tests/test_os6_botao_do_dia_c6.py:15`, `app/folha/tests/test_os6_botao_do_dia_c6.py:103`, `app/folha/tests/test_os6_botao_do_dia.py:44` |
| Grade `test_RED_resolver_dia_oculta_validar_com_pendencia_admin`, `g1`, `g4` e `g5` | **(b)** | Em `ler_tarefa`, compor com `atos.composta(p, agora=agora)` e passar a `_tarefa_pura` um dublê com `validada_em` da leitura composta e `respondida` calculado pelo `pergunta_respondida` que o harness já fornece. `app/ponto/tests/test_resolver_f1a_grade.py:111`, `app/ponto/tests/test_resolver_f1a_grade.py:152`, `app/ponto/tests/test_resolver_f1a_grade.py:167`, `app/ponto/tests/test_resolver_f1a_grade.py:192`, `app/ponto/tests/test_resolver_f1a_grade.py:217`, `app/ponto/tests/test_resolver_passa_na_frente.py:172` |
| `test_ruff_zero` | **(c)** | Na c23, rodar `ruff check . --no-cache --output-format concise` a partir de `app/`, com a versão fixada, e corrigir a ocorrência na origem. O anexo mostra retorno `1`. Regra, arquivo, linha e correção exata **[nao verificado]**. `app/core/tests/test_contract_esmeril.py:19`, `app/core/tests/test_contract_esmeril.py:24`, `app/requirements.txt:34` |

`colaborador_id` aparece no relato inicial sem traceback correspondente no anexo **[nao verificado]**. As leituras desse campo em `_fatos_das_perguntas` já existiam no pai da c19. `app/chamados/services/tarefa_do_dia.py:396`, `app/chamados/services/tarefa_do_dia.py:467`, `app/chamados/services/tarefa_do_dia.py:472`

Para fechar a c23, aplicar as quatro correções de dublê da tabela, corrigir o diagnóstico do Ruff na origem e rodar os testes dirigidos antes da inteira, com os asserts e tetos atuais. Em memória, R15 e os seis testes da Folha passaram com as correções propostas. Na Grade, conferi a chamada a `ler_tarefa` com o adaptador. O resultado dos quatro testes completos da Grade e de uma nova inteira **[nao verificado]**. `app/chamados/tests/test_e3_portas_tarefa.py:771`, `app/folha/tests/test_os6_botao_do_dia.py:104`, `app/folha/tests/test_os6_botao_do_dia_c2.py:430`, `app/folha/tests/test_os6_botao_do_dia_c6.py:107`, `app/ponto/tests/test_resolver_f1a_grade.py:109`, `app/core/tests/test_contract_esmeril.py:24`

## 06/12 02:59 · sessao 16e697b16638 · E4B-SCA-25-COBRANCA-INDEVIDA · leitura · origem=Code

RESUMO: achado 1 | proximo: re-rodar o módulo isolado no SHA 4f06df941 | onde: app/docs/RELATO.md:20628  
leis lidas: CLAUDE.md:11, app/docs/LEIS.md:131, .claude/skills/cura-e-selos/SKILL.md:44, .claude/skills/suite-e-pistas/SKILL.md:18 e :45

**(b) Instabilidade conhecida do harness de clique via CDP.** O traceback da c30 chega à asserção de `motivo`. A essa altura, o teste já validara o POST Django `204`, o toast de sucesso e a persistência de `falta/aprovada`. O `pronto: false` com `ABONA` e chips `[1, 0, 0]` é a última medição do documento inicial. As asserções de efeito, chips e painel após a recarga ficaram sem avaliação. [POST e persistência](/home/ronald/codex_ws/4f06df941b49dfe2b023810fc9c4672ab84f38bd/app/core/tests/test_smoke_clique_ausencia_efeito.py:138), [sonda](/home/ronald/codex_ws/4f06df941b49dfe2b023810fc9c4672ab84f38bd/app/core/tests/test_smoke_clique_ausencia_efeito.py:35), [falha e asserções](/home/ronald/codex_ws/4f06df941b49dfe2b023810fc9c4672ab84f38bd/app/core/tests/test_smoke_clique_ausencia_efeito.py:168).

**Caminho do diff.** A lista anexada deixa fora a view, os templates da lista e do painel e o JS de salvar e recarregar, que vive no template da lista. Há sobreposição no backend. O POST chama `editar_ausencia_registro` em `app/ponto/services/ausencia.py`, listado no diff. Nesse caso, a gravação passou pela verificação do teste antes da chamada ao Chromium. [Lista, efeito e chips](/home/ronald/codex_ws/4f06df941b49dfe2b023810fc9c4672ab84f38bd/app/ponto/views.py:2314), [formulário do painel](/home/ronald/codex_ws/4f06df941b49dfe2b023810fc9c4672ab84f38bd/app/templates/ponto/partials/painel_ausencia.html:148), [POST e recarga no JS](/home/ronald/codex_ws/4f06df941b49dfe2b023810fc9c4672ab84f38bd/app/templates/ponto/ausencias.html:261), [chamada ao serviço](/home/ronald/codex_ws/4f06df941b49dfe2b023810fc9c4672ab84f38bd/app/ponto/views.py:2978), `arquivos_do_diff.txt:40`.

**Grep.** A assinatura literal aparece no `RELATO.md`. O driver tem tratamento genérico: responde a `Fetch.requestPaused` com `Fetch.fulfillRequest` ou `Fetch.failRequest` e publica a rejeição CDP como `motivo`. A busca não encontrou tratamento específico para `Invalid InterceptionId.`. O RELATO registra o mesmo método com a mesma mensagem em outra obra, seguido de inteira verde no mesmo SHA. A requisição, o comando CDP e o gatilho exato da c30 estão [nao verificado]. [Tratamento genérico](/home/ronald/codex_ws/4f06df941b49dfe2b023810fc9c4672ab84f38bd/app/core/tests/smoke_feriado_chromium.js:48), [comandos Fetch](/home/ronald/codex_ws/4f06df941b49dfe2b023810fc9c4672ab84f38bd/app/core/tests/smoke_feriado_chromium.js:78), [mesma falha](/home/ronald/codex_ws/4f06df941b49dfe2b023810fc9c4672ab84f38bd/app/docs/RELATO.md:98), [repetição verde](/home/ronald/codex_ws/4f06df941b49dfe2b023810fc9c4672ab84f38bd/app/docs/RELATO.md:133).

**Conduta da casa.** Para esta triagem, o registro orienta re-rodar `core.tests.test_smoke_clique_ausencia_efeito` isolado na mesma cópia. A cura do harness tem obra própria, `SMOKE-CHROMIUM-ENCERRA-0`. Se o recorte passar, o pré-opus ainda exige inteira verde, e o pouso exige inteira certificada, sem repetição automática em outra pista por falha de Chromium. Resultado do recorte da c30 [nao verificado]. [Conduta para a assinatura](/home/ronald/codex_ws/4f06df941b49dfe2b023810fc9c4672ab84f38bd/app/docs/RELATO.md:20628), [obra do harness](/home/ronald/codex_ws/4f06df941b49dfe2b023810fc9c4672ab84f38bd/app/docs/RELATO.md:1394), [pré-opus](/home/ronald/codex_ws/4f06df941b49dfe2b023810fc9c4672ab84f38bd/.claude/skills/cura-e-selos/SKILL.md:44), [certificação e regra de rota](/home/ronald/codex_ws/4f06df941b49dfe2b023810fc9c4672ab84f38bd/.claude/skills/suite-e-pistas/SKILL.md:45).

## 06/12 02:59 · sessao 9b006e38b1ba · - · - · origem=Ronald (tmux)

**(b) Instabilidade do harness CDP.** A falha ocorre em `app/core/tests/test_smoke_clique_ausencia_efeito.py:168`, após o teste validar o POST Django `204`, o toast de sucesso e a gravação de `falta` aprovada (`:132-146`), antes dos asserts pós-recarga de efeito, chips e painel (`:175-182`). O payload é a medição do documento antigo (`:35-47,66-89`), não a medição da lista recarregada.

O harness usa `Fetch.enable` para todos os pedidos (`app/core/tests/smoke_feriado_chromium.js:108-110`), responde a `Fetch.requestPaused` por `Fetch.failRequest` ou `Fetch.fulfillRequest` (`:58-64,78-97`) e propaga erro CDP na última medição (`:34-37,48-56`). Existe tratamento genérico durante essa etapa, sem tratamento nominal desse erro. O `git grep` local encontra a assinatura somente no histórico documentado em `app/docs/RELATO.md:98,1229,1234,1427,20628`. A requisição e o ID específicos que falharam na c30 estão [nao verificado].

O caminho de UI passa por `app/templates/ponto/partials/painel_ausencia.html:148`, `app/templates/ponto/ausencias.html:246-272` e `app/ponto/views.py:2204-2207,2262-2269,2310-2324`; esses caminhos e o harness não constam do `arquivos_do_diff.txt` fornecido. O diff inclui `app/ponto/services/ausencia.py`; a edição o chama (`app/ponto/views.py:2978`), mas a edição de aprovada retorna do rejulgamento antes do trecho alterado de `mudar_estado` (`app/ponto/services/ausencia.py:674-692,955-989`). O hunk de decisão fica em `app/ponto/services/ausencia.py:1077-1104`.

**Próximo passo:** reexecutar isoladamente `core.tests.test_smoke_clique_ausencia_efeito` na mesma cópia/SHA, como orienta o registro específico do flake (`app/docs/RELATO.md:1792,20628`). O precedente de mesmo erro registra recorte verde e nova inteira antes do opus (`app/docs/RELATO.md:1737,1740`; `.claude/skills/cura-e-selos/SKILL.md:38-45`). A cura fica na obra `SMOKE-CHROMIUM-ENCERRA-0` (`app/docs/RELATO.md:1427,20900`; `app/docs/PROMPTS.md:3543`). O aval anterior da própria E4B vedou tocar no smoke ou ampliar o diff e mandou esperar a cura se o flake da tentativa específica reaparecesse (`app/docs/PROMPTS.md:3482,3487`). A aplicação dessa condição à c30 e o resultado do recorte da c30 estão [nao verificado].

## 06/12 02:59 · sessao 9935617fa94c · - · - · origem=Ronald (tmux)

**(b) Instabilidade conhecida do harness CDP.** O POST Django já retornara 204 e o teste já verificara `falta/aprovada` antes de chamar o Chromium. A falha no `motivo` interrompeu a leitura antes das asserções da tela recarregada. O gatilho exato desta ocorrência e o resultado de uma nova rodada estão [nao verificado]. `app/core/tests/test_smoke_clique_ausencia_efeito.py:138`, `:143`, `:161`, `:168`, `:175`; `app/docs/RELATO.md:20628`.

O diff anexado deixa fora as views e os pontos que abrem o drawer, submetem o formulário, recarregam a lista e apresentam coluna e chips. Há arquivos alterados no backend. A view usa `services/ausencia.py`, cujos hunks estão em `mudar_estado` e `decidir`. O caso começa aprovado e o rejulgamento da edição retorna antes de `mudar_estado`. O `save` também aciona o cartório alterado. `app/ponto/views.py:2099`, `:2314`, `:2355`, `:2978`; `app/templates/ponto/ausencias.html:67`, `:149`, `:161`, `:228`, `:261`, `:272`; `app/templates/ponto/partials/painel_ausencia.html:148`; `app/core/tests/test_smoke_clique_ausencia_efeito.py:105`; `app/ponto/services/ausencia.py:659`, `:687`, `:955`, `:1102`; `app/ponto/signals.py:105`, `:170`; `app/ponto/services/cartorio.py:2146`.

O procedimento registrado para essa assinatura é repetir o módulo isolado na mesma cópia. A cura na origem pertence ao instrumento, com precedente de separação de pouso pela L-105. Para certificar pouso segue exigida a inteira verde. `app/docs/RELATO.md:20623`, `:20625`, `:20628`; `app/docs/LEIS.md:131`; `.claude/skills/suite-e-pistas/SKILL.md:45`.

## 06/12 02:58 · sessao 46a4b01a54c1 · - · - · origem=Ronald (tmux)

- **Triagem (b).** A assinatura literal é conhecida no `RELATO.md:20623` e `:20628`. O mesmo método e erro derrubaram a inteira da obra SMOKE-CHROMIUM-ENCERRA-0, e a repetição no mesmo SHA ficou verde (`app/docs/RELATO.md:98`, `:133`). No JS da cópia o erro passa pelo tratamento genérico dos comandos Fetch e é publicado no campo `motivo` da última medição (`app/core/tests/smoke_feriado_chromium.js:34`, `:51`, `:58`, `:78`). O comando e a requisição exatos são [nao verificado].
- **Próximo passo:** repetir isoladamente `core.tests.test_smoke_clique_ausencia_efeito` na mesma árvore. O procedimento está registrado em `app/docs/RELATO.md:20628`, com precedente que também tinha `ponto/services/ausencia.py` no diff (`:1792`, `:1775`). A nova tentativa pela régua com causa registrada é pré-aprovada (`.claude/skills/paradas-e-avais/SKILL.md:42`). A cura na origem, com fixtures HTTP locais sem interceptação Fetch, já tem obra própria (`app/docs/RELATO.md:20628`, `:1792`). A L-105 separa instrumento de produto (`app/docs/LEIS.md:131`).
- O verde isolado serve à triagem. O pre-opus exige inteira verde (`.claude/skills/cura-e-selos/SKILL.md:44`, `app/docs/RELATO.md:1737`) e o `--only` não certifica pouso (`.claude/skills/suite-e-pistas/SKILL.md:45`). O aval `CINCO-0412-0545` retirou a exceção Chromium na troca automática de pista de pouso (`app/docs/PROMPTS.md:3462`, `.claude/skills/suite-e-pistas/SKILL.md:18`). O papel verificador deixa a execução da suíte ao Code (`.claude/agents/verificador.md:7`).

## 06/12 02:58 · sessao c1507f06a3c3 · EXPIRACAO-DA-ABERTA-COPIA-ANTIGA · construtor · origem=Code

A c5 compartilha uma carga de batidas e uma de células entre o painel e o juiz em lote. Na mesma fixture, a sonda sem banco contou **10 → 13 → 10** cargas do serviço na c3, c4 e c5. Isso projeta **18 consultas** a partir das 21 registradas na c4. O total SQL da rota e a suíte da c5 ficam **[nao verificado]**. [Atribuição por origem](/home/ronald/wt-codex-expiracao-da-aberta-copia-antiga-214840/app/r.md:6) [nao verificado]

A sonda preservou a borda de 07:00, a entrada de 30 h sem escala, a exclusão de desligados e o custo com 1 e 4 colaboradores. O novo RED mordeu três mutantes em memória, cada um repondo uma leitura duplicada de células do juiz, batidas do juiz ou atividade do painel. [Borda e RED-CERTO](/home/ronald/wt-codex-expiracao-da-aberta-copia-antiga-214840/app/r.md:21)

Reancorei `_TT3` em `ausentes_hoje.append(c)` e renomeei `sem_entrada_ids` na definição e nos dois usos. `MAPA.md` e `ARQUITETURA.mmd` seguem para o gerador do Code. `MAPA-JUIZES.md` e `docs/MAPA/` conservaram os insumos conferidos. [Selos e derivados](/home/ronald/wt-codex-expiracao-da-aberta-copia-antiga-214840/app/r.md:26)

**Labels dos cinco vermelhos** · [Referências](/home/ronald/wt-codex-expiracao-da-aberta-copia-antiga-214840/app/r.md:35)

- `core.tests.test_selo_performance`
- `core.tests.test_contract_juiz_tela`
- `escala.tests.test_carregadores_contrato`
- `core.tests.test_selo_diagrama_do_codigo`

**Borda e leitores** · [Lista completa de regressões](/home/ronald/wt-codex-expiracao-da-aberta-copia-antiga-214840/app/r.md:44)

- `ponto.tests.test_colabs_em_turno_stored`
- `core.tests.test_expiracao_aberta_leitores`
- `core.tests.test_painel_tv_turno_pelo_juiz`
- `colaboradores.tests.test_situacional_pergunta_em_lote`

A mensagem com a linha `LEI-AKITA` está em [msg_c5.txt](/home/ronald/wt-codex-expiracao-da-aberta-copia-antiga-214840/app/msg_c5.txt:5).

## 06/12 02:44 · sessao ddcd1d0fefc2 · E4C-F8-FILA-POS-POUSO · construtor · origem=Code

RESUMO: bloqueia 2 | proximo: Code executa os dois módulos pendentes com Django e roda a inteira para o opus verificador | onde: app/chamados/tests/test_e4c_f8_matriz.py:5

leis lidas: `CLAUDE.md:22`, `CLAUDE.md:39`, `CLAUDE.md:59`, `CLAUDE.md:123`, `CLAUDE.md:239`, `app/docs/LEIS.md:107`, `app/docs/LEIS.md:147`, `.claude/skills/cura-e-selos/SKILL.md:38`, `.claude/skills/suite-e-pistas/SKILL.md:20`.

A c22 injeta `localtime` no namespace do extrator AST e mantém a igualdade da lista inteira. A matriz fixa `America/Sao_Paulo` e mantém a asserção de uma consulta, os cinco pares instante/autor e a igualdade do sufixo da legenda. A mensagem da sessão está em `app/msg_c22.txt:6`. `app/chamados/tests/test_e4c_f8_sem_banco.py:124`, `app/chamados/tests/test_e4c_f8_sem_banco.py:134`, `app/chamados/tests/test_e4c_f8_matriz.py:58`.

### Conta UTC → local

| Caso | Conta pela regra UTC−3 | Valor esperado |
|---|---|---|
| Sem banco, materialização | `16/11/2026 02:59:59.999999Z − 3 h = 15/11/2026 23:59:59.999999` | `15/11/2026 23:59` por Ana Materialização. `app/chamados/tests/test_e4c_f8_sem_banco.py:15`, `app/chamados/tests/test_e4c_f8_sem_banco.py:116`, `app/chamados/tests/test_e4c_f8_sem_banco.py:135`. |
| Sem banco, validação | `17/11/2026 02:59:59.999999Z − 3 h = 16/11/2026 23:59:59.999999` | `16/11/2026 23:59` por Bia Validação. `app/chamados/tests/test_e4c_f8_sem_banco.py:15`, `app/chamados/tests/test_e4c_f8_sem_banco.py:137`. |
| Matriz, materialização | `DEPOIS = 18/10/2026 15:00:01Z − 3 h = 18/10/2026 12:00:01` | `18/10/2026 12:00` por `f8_materializou`. `app/chamados/tests/test_e4c_f8_matriz.py:26`, `app/chamados/tests/test_e4c_f8_matriz.py:65`. |

### RED-CERTO

Reproduzi o `NameError` da base no caso sem banco. Com a injeção de `localtime`, os dois mutantes abaixo foram aplicados em memória à expressão do serviço. Ambos os casos falharam com `AssertionError` na igualdade da legenda. `app/ponto/services/procedencia_batida.py:99`, `app/chamados/tests/test_e4c_f8_sem_banco.py:124`, `app/chamados/tests/test_e4c_f8_sem_banco.py:134`, `app/chamados/tests/test_e4c_f8_matriz.py:64`.

| Mutante | Obtido no caso sem banco | Obtido na matriz com dublês |
|---|---|---|
| Legenda sem hora. Troca o formato por `'%d/%m/%Y'` e mantém `localtime`. | `15/11/2026` e `16/11/2026`. `app/chamados/tests/test_e4c_f8_sem_banco.py:134`. | `18/10/2026`. `app/chamados/tests/test_e4c_f8_matriz.py:64`. |
| `strftime` direto no UTC. Troca a expressão por `quando.strftime('%d/%m/%Y %H:%M')`. | `16/11/2026 02:59` e `17/11/2026 02:59`. `app/chamados/tests/test_e4c_f8_sem_banco.py:134`. | `18/10/2026 15:00`. `app/chamados/tests/test_e4c_f8_matriz.py:64`. |

Os **5 testes sem banco passaram**. Com a fonte original, passaram também o método de procedência da matriz e os dois casos de virada de dia de ponto executados por AST com dublês. `app/chamados/tests/test_e4c_f8_sem_banco.py:20`, `app/chamados/tests/test_e4c_f8_matriz.py:39`, `app/ponto/tests/test_procedencia_batida.py:43`, `app/ponto/tests/test_procedencia_batida.py:50`.

A execução normal de dois módulos parou no import de `django.contrib`. A contagem SQL real, a execução integral desses módulos e a suite inteira ficam [nao verificado]. `app/chamados/tests/test_e4c_f8_matriz.py:5`, `app/chamados/tests/test_e4c_f8_matriz.py:58`, `app/ponto/tests/test_procedencia_batida.py:22`.

## 06/12 02:41 · sessao ecf80c5658fb · EXPIRACAO-DA-ABERTA-COPIA-ANTIGA · leitura · origem=Code

RESUMO: vermelho | proximo: curar o custo do painel, explicitar o lote e sincronizar registro e derivados | onde: app/core/services/painel_op.py:87  
leis lidas: LEI-AKITA e padrão na cura (CLAUDE.md:8, CLAUDE.md:58), C8 (PLANO_PISCADA.md:10), cláusula PÉTREA e restrições do inventário (CLAUDE.md:239, bin/codex_pergunta.sh:283).

1. **`test_painel_operacional` — (a), regressão de custo no caminho alterado.** `assertLessEqual(medido, teto)` recebeu **21 queries contra 18**, com **60 ms** informativos. A fixture cria três colaboradores com entrada em D−2. A c3 pré-selecionava candidatos por batida nas últimas 24 h. A c4 passa todos os ativos do recorte ao juiz em lote, que carrega células, vínculos do dia, vínculos da ata e batidas. Quatro cargas em lote no lugar da pré-seleção são compatíveis com o `+3`. A atribuição SQL exata e a existência de N+1 nessa execução ficam **[nao verificado]**. `app/core/tests/test_selo_performance.py:269`, `app/core/tests/test_selo_performance.py:296`, `app/core/tests/test_selo_performance.py:340`, `app/core/tests/test_selo_performance.py:418`, `app/core/services/painel_op.py:92` (c3), `app/core/services/painel_op.py:87` (c4), `app/ponto/turnos.py:2357`.

   **Cura mínima:** medir pai e c4 com a mesma fixture e atribuir as consultas por origem. Começar pelas cargas sobrepostas de células e batidas entre painel e juiz, reaproveitando os insumos quando a janela cobrir os dois usos. O aceite é **≤ 18** com o juiz em lote. O teste de leitores exige que uma entrada de **30 h** sem escala continue visível e que a contagem de consultas seja igual com um e quatro colaboradores. `app/core/services/painel_op.py:80`, `app/core/services/painel_op.py:123`, `app/ponto/turnos.py:2376`, `app/core/tests/test_selo_performance.py:269`, `app/core/tests/test_expiracao_aberta_leitores.py:125`, `app/core/tests/test_expiracao_aberta_leitores.py:155`, `PLANO_PISCADA.md:10`.

2. **`test_MORDE_pendente_curado_sai_da_lista` — (b), impressão do registro desatualizada.** `assertEqual(sumiram, [])` recebeu `['core/views.py: from escala.models import CelulaDia as _CelulaDia']`. A c4 trocou a carga direta pelo carregador em lote. A view ainda compõe `ausentes_hoje` com quem está sem entrada e tem dia de trabalho, enquanto `_TT3` registra a pergunta sobre o veredito do dia. **Cura mínima:** reancorar a mesma entrada `PENDENTES['tela']` em `ausentes_hoje.append(c)`. O registro continua com o mesmo pendente e o contador deriva da lista. `app/core/tests/test_contract_juiz_tela.py:34`, `app/core/juizes.py:751`, `app/core/juizes.py:785`, `app/core/juizes.py:1505`, `app/core/views.py:381`, `app/core/views.py:388`, `app/core/views.py:401`.

3. **`test_MORDE_carregador_PLURAL_nao_recebe_um_pk` — (a), chamada nova com nome que dispara o AST.** `assertEqual([], fora)` recebeu `fora = ['core/views.py:396 celulas_do_periodo']`. `ids_sem_entrada` é um `set`. O selo classifica nomes pelo sufixo e interpreta esse nome como escalar. **Cura mínima:** renomear para `sem_entrada_ids` na definição e nos dois usos. O carregador já aceita o conjunto e o converte em lista. `app/escala/tests/test_carregadores_contrato.py:41`, `app/escala/tests/test_carregadores_contrato.py:83`, `app/core/views.py:390`, `app/core/views.py:396`, `app/escala/alimentacao.py:69`.

4. **`test_MORDE_o_mmd_commitado_bate_com_o_codigo` — (b), MAPA desatualizado.** `assertEqual(rc, 0)` recebeu **`1 != 0`**. A saída específica foi `DIVERGE: docs/MAPA.md nao bate com o codigo`. A leitura estática do gerador confirmou **108** pendentes de tela nas duas voltas. Na c4, `sem chamar` cai de **66 para 65**, `chama e deriva` fica em **5**, e `nao sei` sobe de **37 para 38** pela impressão ausente do item 2. **Cura mínima:** rodar o gerador canônico depois do ajuste de registro e conferir os dois arquivos com `--check`. `app/core/tests/test_selo_diagrama_do_codigo.py:44`, `app/core/management/commands/gerar_diagrama.py:587`, `app/core/management/commands/gerar_diagrama.py:758`, `app/core/management/commands/gerar_diagrama.py:911`, `app/docs/MAPA.md:92`.

5. **`test_MORDE_uma_aresta_a_mais_no_mmd_derruba_o_selo` — (b), mesma divergência do MAPA.** A falha foi no `assertEqual(rc, 0)` **depois** de restaurar o `.mmd`, com **`1 != 0`** e a mesma mensagem sobre `docs/MAPA.md`. A execução chegou à verificação final após passar pela asserção `rc == 1` com a aresta extra. **Cura mínima:** a mesma regeneração do item 4. `app/core/tests/test_selo_diagrama_do_codigo.py:85`, `app/core/tests/test_selo_diagrama_do_codigo.py:93`, `app/core/tests/test_selo_diagrama_do_codigo.py:98`, `app/core/management/commands/gerar_diagrama.py:923`.

**PÉTREA e `models/`.** Nenhum alvo das curas propostas cai nessas restrições. Os alvos são o serviço do painel, a carga em `ponto/turnos.py` conforme a medição, a view, o registro e os derivados em `app/docs/`. `bin/gerar_diagrama.py` está fora da lista fechada. Para gerar na cópia, use `python manage.py gerar_diagrama` a partir de `app/` no ambiente isolado da volta. O atalho de host aponta para o container `saas_core`. `CLAUDE.md:239`, `bin/codex_pergunta.sh:283`, `bin/codex_pergunta.sh:297`, `bin/gerar_diagrama.py:15`, `app/core/management/commands/gerar_diagrama.py:946`.

**Brief para o construtor**

> Partir de `2e1e8435b`. Reproduzir **21 > 18** no selo do painel e medir o pai com a mesma fixture. Eliminar cargas redundantes e provar **≤ 18** com os asserts atuais. Preservar o juiz em lote, a borda noturna das **07:00**, a entrada de **30 h** sem escala, a exclusão de desligados e o custo constante com mais colaboradores. `app/core/tests/test_selo_performance.py:269`, `app/core/tests/test_selo_performance.py:415`, `app/ponto/turnos.py:309`, `app/ponto/tests/test_colabs_em_turno_stored.py:180`, `app/core/tests/test_expiracao_aberta_leitores.py:155`.
>
> Renomear `ids_sem_entrada` para `sem_entrada_ids`, reancorar `_TT3` no `append` e regenerar `MAPA.md` e `ARQUITETURA.mmd`. Rodar os quatro módulos dos cinco vermelhos e os testes de borda e leitores antes da inteira da próxima volta. Registrar a medição e a linha `LEI-AKITA` no commit. `app/core/views.py:390`, `app/core/views.py:401`, `app/core/juizes.py:785`, `app/core/management/commands/gerar_diagrama.py:911`, `CLAUDE.md:58`.

Reexecução da suíte, flake e efeito em produção **[nao verificado]**. [nao verificado]

## 06/12 02:40 · sessao cda527e386e3 · E4C-F8-FILA-POS-POUSO · leitura · origem=Code

RESUMO: bloqueia 2 | proximo: corrigir os dois testes F8 e recertificar a inteira | onde: app/chamados/tests/test_e4c_f8_sem_banco.py:124  
leis lidas: Lei-Akita (`CLAUDE.md:8`), UTC no banco e UTC−3 na exibição (`CLAUDE.md:123`), cláusula pétrea e guarda de `models/` (`CLAUDE.md:239`, `bin/codex_pergunta.sh:283`), RED-CERTO e inteira verde (`.claude/skills/cura-e-selos/SKILL.md:13`, `.claude/skills/cura-e-selos/SKILL.md:38`, `.claude/skills/suite-e-pistas/SKILL.md:20`).

Os dois blocos do anexo são **classe (a), defeitos de teste expostos pela c20**. A volta passou a exibir dia e hora no fuso local tanto para validação quanto para materialização. Regeneração de diagrama, catraca ou contrato **(b)** e falha de ambiente, flake ou causa alheia **(c)** ficam [nao verificado] para além desses dois blocos. `app/ponto/services/procedencia_batida.py:74`, `app/ponto/services/procedencia_batida.py:99`, `app/chamados/tests/test_e4c_f8_sem_banco.py:124`, `app/chamados/tests/test_e4c_f8_matriz.py:64`.

### 1. ERROR — `test_RED_procedencia_devolvida_identifica_o_carimbo_de_materializacao`

O anexo registra `NameError: name 'timezone' is not defined` na chamada que montaria `resultado`. A comparação da lista de `(quando, quem, frase no papel)` ficou sem valor obtido. Os dois valores esperados no teste eram: [nao verificado]

- `2026-11-16 02:59:59.999999 UTC`, `Ana Materialização`, `Nao veio do relogio: Ajuste Manual. Carimbo de materializacao em 16/11/2026 por Ana Materialização.` `app/chamados/tests/test_e4c_f8_sem_banco.py:15`, `app/chamados/tests/test_e4c_f8_sem_banco.py:115`, `app/chamados/tests/test_e4c_f8_sem_banco.py:134`.
- `2026-11-17 02:59:59.999999 UTC`, `Bia Validação`, `Nao veio do relogio: Ajuste Manual. Resposta validada em 17/11/2026 por Bia Validação.` `app/chamados/tests/test_e4c_f8_sem_banco.py:15`, `app/chamados/tests/test_e4c_f8_sem_banco.py:119`, `app/chamados/tests/test_e4c_f8_sem_banco.py:136`.

**Cura mínima (a).** Injetar `timezone.localtime` no namespace desse caso, com o dublê convertendo o instante recebido para o `FUSO_CIVIL` já definido no teste. O extrator AST executa apenas a função e, por isso, o import existente no serviço fica fora desse namespace. Manter a igualdade da lista completa, os instantes UTC e os autores. Pela regra UTC−3, a legenda da materialização deve conter `15/11/2026 23:59` e a da validação, `16/11/2026 23:59`. `app/chamados/tests/test_e4c_f8_sem_banco.py:15`, `app/chamados/tests/test_e4c_f8_sem_banco.py:68`, `app/chamados/tests/test_e4c_f8_sem_banco.py:124`, `app/chamados/tests/e4_apoio.py:8`, `app/ponto/services/procedencia_batida.py:30`, `app/ponto/services/procedencia_batida.py:99`, `CLAUDE.md:123`.

### 2. FAIL — `test_RED_procedencia_pareia_instante_e_autor_e_recai_no_carimbo_C`

A igualdade compara o sufixo da legenda da batida devolvida. `app/chamados/tests/test_e4c_f8_matriz.py:45`, `app/chamados/tests/test_e4c_f8_matriz.py:64`.

- **Obtido no anexo:** `Carimbo de materializa&ccedil;&atilde;o em 18/10/2026 12:00 por f8_materializou.` `app/chamados/tests/test_e4c_f8_matriz.py:64`, `app/ponto/services/procedencia_batida.py:99`.
- **Esperado pelo teste:** `Carimbo de materializa&ccedil;&atilde;o em 18/10/2026 por f8_materializou.` `app/chamados/tests/test_e4c_f8_matriz.py:65`.

**Cura mínima (a).** Fixar `America/Sao_Paulo` no caso e usar a hora civil esperada pela fixture: `DEPOIS` vale `18/10/2026 15:00:01 UTC`, que dá `18/10/2026 12:00` na legenda. Preservar a igualdade integral da frase, a prova de uma consulta e os cinco pares de instante e autor. `app/config/settings/base.py:94`, `app/chamados/tests/test_e4c_f8_matriz.py:26`, `app/chamados/tests/test_e4c_f8_matriz.py:58`, `app/ponto/services/procedencia_batida.py:99`.

### Brief para o construtor da próxima volta

**E4C-F8-FILA-POS-POUSO, item 5B, sobre `03e4bd9e9`.** Escopo da cura: `app/chamados/tests/test_e4c_f8_sem_banco.py:124` e `app/chamados/tests/test_e4c_f8_matriz.py:58`. Ambos os caminhos estão fora da PETREA e de `models/`. A formatação continua na fonte compartilhada pelo espelho, calendário e PDF. `bin/codex_pergunta.sh:283`, `bin/codex_pergunta.sh:297`, `app/ponto/services/procedencia_batida.py:99`, `app/ponto/services/espelho.py:725`, `app/colaboradores/services/calendario.py:771`, `app/relatorios/pdf_espelho.py:646`.

Mantenha os casos e as comparações completas. No RED-CERTO, verifique que a legenda sem hora e a formatação direta em UTC derrubam os casos pelo valor exibido. Rode os dois testes F8 e os dois casos de virada de dia da c20 antes de certificar a inteira do novo hash. Resultado dessa execução e efeito em produção [nao verificado]. `app/chamados/tests/test_e4c_f8_sem_banco.py:133`, `app/chamados/tests/test_e4c_f8_matriz.py:64`, `app/ponto/tests/test_procedencia_batida.py:32`, `.claude/skills/cura-e-selos/SKILL.md:38`, `.claude/skills/suite-e-pistas/SKILL.md:45`.

## 06/12 02:37 · sessao 2753deb35eb6 · CRON-NAO-CABE-SOMBRA-87-MIN · leitura · origem=Code

RESUMO: vermelho | proximo: OPUS corrige a grade B6, atualizar CRONS.md e INFRA.md pelo render, rodar a inteira e pedir OPUS final novo | onde: app/docs/RELATO.md:361  
leis lidas: CRON fonte única e corrente por arquivo (`.claude/skills/crons-e-tabuleiro/SKILL.md:21`), B6.2 (`app/chamados/tests/test_contract_crons.py:277`), `crons.py` do OPUS (`CLAUDE.md:220`), CRON-TETO-DA-GRADE-0612-0020 e CRON-15-FIM-0512-1102 (`app/docs/PROMPTS.md:3560`, `app/docs/PROMPTS.md:3531`).

A `inteira_c11` rodou 19.378 testes e teve quatro falhas. Duas são classe **(a)**, achados da própria obra expostos pela nova medição. Duas são classe **(b)**, a mesma divergência de documentação. Classe **(c)** tem zero ocorrências no anexo. (`falhas.txt:28`, `falhas.txt:60`, `falhas.txt:93`, `falhas.txt:119`, `falhas.txt:124`, `falhas.txt:126`, `app/docs/RELATO.md:419`)

### B6 — classe (a)

**`test_horario_respeita_dependencia_e_duracao`**. `pautas_do_esmeril` dispara às **08:40** (`520`) e declara dependência de `esmeril_espelho`, que dispara às **08:30** e tem **639 s** de duração orçada pela medida, até **08:40:39**. O B6.2 arredonda 639 s para 11 minutos e exige início a partir de **08:41** (`521`). É o mesmo par da última linha da tabela. (`falhas.txt:28`, `falhas.txt:69`, `app/config/crons.py:640`, `app/config/crons.py:643`, `app/chamados/tests/test_contract_crons.py:291`)

**`test_sem_sobreposicao_no_bloco_diario`**. O anexo aponta nove pares em dias em comum. A duração abaixo é a diferença entre o início e o fim orçado impressos pelo teste. (`falhas.txt:39`, `falhas.txt:60`) [nao verificado]

| Dias em comum | Cron que ainda ocupa a janela | Início → fim orçado | Duração | Cron que entra | Fonte |
|---|---|---|---:|---|---|
| Todos | `pre_fechamento` | 05:35:00 → 05:37:04 | 124 s | `health_crawl` às 05:37 | `falhas.txt:61` |
| Todos | `auditar_invariantes_chamados` | 07:18:00 → 07:28:14 | 614 s | `tripwire_tipo_batida` às 07:25 | `falhas.txt:62` |
| Todos | `auditar_invariantes_chamados` | 07:18:00 → 07:28:14 | 614 s | `marcar_foto_ausente_retro` às 07:26 | `falhas.txt:63` |
| Todos | `auditar_invariantes_chamados` | 07:18:00 → 07:28:14 | 614 s | `negou_fogo_diario.sh` às 07:27 | `falhas.txt:64` |
| Todos | `auditar_invariantes_chamados` | 07:18:00 → 07:28:14 | 614 s | `vigia_plantio_overnight` às 07:28 | `falhas.txt:65` |
| Domingo | `vigiar_motor_autoridade` | 07:48:00 → 07:52:48 | 288 s | `vigia_entrada_faltante` às 07:52 | `falhas.txt:66` |
| Segunda | `vigiar_familia_escala` | 07:55:00 → 07:58:46 | 226 s | `alertar_justificativas_sla` às 07:57 | `falhas.txt:67` |
| Segunda | `vigiar_familia_escala` | 07:55:00 → 07:58:46 | 226 s | `alertar_retornos` às 07:58 | `falhas.txt:68` |
| Todos | `esmeril_espelho` | 08:30:00 → 08:40:39 | 639 s | `pautas_do_esmeril` às 08:40 | `falhas.txt:69` |

A cura da grade vai para o OPUS em `app/config/crons.py`, usando as durações medidas e respeitando a dependência do Esmeril. O aval da trilha A exige uma grade sem colisões B6 e veda nova marca, prazo, exceção ou mudança de folga. (`CLAUDE.md:220`, `app/docs/PROMPTS.md:3531`, `app/config/crons.py:643`)

### Documentação — classe (b)

- **`test_consulta_publica_os_horarios_renderizados`**. A consulta de `app/docs/CRONS.md` publica `noturno.py` às **05:03** todos os dias, e o render da c11 traz **05:02** todos os dias. (`falhas.txt:80`, `falhas.txt:93`, `falhas.txt:95`, `app/docs/RELATO.md:151`)
- **`test_infra_publica_noturno_e_seu_vizinho`**. `app/docs/INFRA.md` tem a mesma divergência de **05:03** para **05:02** no subteste de `noturno.py`. O anexo aponta esse cron como o subteste que falhou. A duração exata de `noturno.py` na c11 e os horários do vizinho nessa revisão ficam [nao verificado]. (`falhas.txt:99`, `falhas.txt:106`, `falhas.txt:119`, `falhas.txt:121`)

Na volta de construção, atualizar **`app/docs/CRONS.md` e `app/docs/INFRA.md`** a partir da saída de `cd app && python manage.py crons render`, na cópia com a grade corrigida, antes da inteira. O comando imprime o crontab em stdout e fornece os horários para atualizar os Markdown. Gerador direto de Markdown na worktree da c11 [nao verificado]. (`app/core/management/commands/crons.py:49`, `app/config/crons.py:2001`, `app/docs/RELATO.md:151`, `app/docs/RELATO.md:152`)

### Aval e `PROXIMO`

O aval **CRON-TETO-DA-GRADE-0612-0020, opção (b)** manda substituir o teto fixo de **900 s** contado da primeira chamada por um prazo derivado de **disparo do gatilho + maior passo da grade + duração orçada da última empresa + folga**. A corrente espera os carimbos e o aval veta paralelizar o cartório. Os achados 2 e 3 foram registrados como curados na c8. O aceite pede RED com a empresa 2 em **254 s** e em **588 s**, nos dois casos sem `ALARME` de `apurar_furos_diarios`, seguido de **inteira verde e OPUS final novo**. (`app/docs/PROMPTS.md:3560`, `.claude/skills/crons-e-tabuleiro/SKILL.md:25`, `app/docs/RELATO.md:376`)

O texto vigente do `PROXIMO.md` da obra está [nao verificado]. Pelo despacho registrado e pelo resultado da c11, a volta é corrigir a grade pelo OPUS, atualizar os dois docs na árvore que vai à suíte, rodar a inteira e encaminhar ao OPUS final novo. O `RELATO` também registra a pendência de duração medida para `lavrar_cxr_do_motor` e `selo_leitores_no_mesmo_numero` após a retirada de `padrao=60` na c10. O fechamento dessa pendência no delta da c11 fica [nao verificado]. (`app/docs/RELATO.md:151`, `app/docs/RELATO.md:361`, `app/docs/RELATO.md:419`, `app/docs/RELATO.md:425`, `falhas.txt:126`)

_10849 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
