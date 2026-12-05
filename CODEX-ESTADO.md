# CODEX-ESTADO

> Ultima resposta processada: **05/12/2026 13:38** · publicado em **05/12/2026 13:41** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 05/12 13:38 · sessao 3cdf27a7982b · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

RESUMO: verde | proximo: Code roda a suíte e mede DINHEIRO 1, depois opus final | onde: app/ponto/motor_calculo_v2.py:631  
leis lidas: L-002 app/docs/LEIS.md:60, L-003 app/docs/LEIS.md:61, L-004 app/docs/LEIS.md:62, L-025 app/docs/LEIS.md:76, L-085 app/docs/LEIS.md:117, L-087 app/docs/LEIS.md:119 e :179, L-126 app/docs/LEIS.md:147, CLAUDE.md:14 e :118

A recusa publicada pela ata exclui do cálculo os períodos e intervalos que o pareamento atribuiu ao dia recusado. A ata vencedora conserva o período da véspera. No fechamento, o lote julga com `escalas=` e publica os papéis e as recusas para o motor da fatia. O teste registrou **6 → 2 leituras de ata**, uma por ata na f30, e **zero** chamadas a `_escalas_da_ata` na f30. `app/ponto/turnos.py:1802`, `app/ponto/adaptador_motor.py:60`, `app/ponto/motor_calculo_v2.py:631`, `app/ponto/services/fechamento.py:403`, `app/ponto/tests/test_premarcacao_sem_marcos.py:155`.

No motor, o diff toca somente as linhas **628, 631–640 e 724–725 do HEAD f29**. O comentário “DUAS PERGUNTAS, DOIS JUIZES” voltou. O nit de `_dentro` exigiria editar o filtro nas linhas 717–720 da f29. `app/ponto/motor_calculo_v2.py:639` e `:716`.

O selo `test_selo_motor_nao_pareia_pelo_tipo_gravado.py` mediu `_dias_partido_fora_do_juiz` em **1 → 1**. Chamando `_periodos_pelo_marco` nos casos declarados pela L-087, a contagem ficou em **3 → 3**: partido, sem célula e ata desalinhada ou aberta. `app/ponto/tests/test_selo_motor_nao_pareia_pelo_tipo_gravado.py:117` e `:124`, `app/ponto/motor_calculo_v2.py:606` e `:679`, `app/docs/LEIS.md:179`.

| Sonda em memória | Resultado |
|---|---|
| `F30_MODO=base PYTHONDONTWRITEBYTECODE=1 python3 -B -` | `FAILED (failures=2)`. A f29 conservou o período de 10h a 11h do dia recusado e leu as duas atas três vezes. `app/ponto/tests/test_premarcacao_sem_marcos.py:131` e `:155`. |
| `F30_MODO=trabalho PYTHONDONTWRITEBYTECODE=1 python3 -B -` | `Ran 75 tests` / `OK`. A catraca de composição, contagem e ocorrências também passou. `app/ponto/tests/test_premarcacao_sem_marcos.py:111`, `app/core/tests/test_medida_turno_do_par.py:528`, `:554` e `:584`. |
| `F30_MODO=m1 PYTHONDONTWRITEBYTECODE=1 python3 -B -` | `FAILED (failures=1)`. Remover o filtro de períodos faz o par das 10h às 11h reaparecer. `app/ponto/motor_calculo_v2.py:636`, `app/ponto/tests/test_premarcacao_sem_marcos.py:131`. |
| `F30_MODO=m2 PYTHONDONTWRITEBYTECODE=1 python3 -B -` | `FAILED (failures=1)`. Desativar a leitura do resultado do lote faz o motor julgar as duas atas de novo. `app/ponto/turnos.py:1581`, `app/ponto/tests/test_premarcacao_sem_marcos.py:155`. |

A sonda carregou os fontes da f29 com `git show 7f556d284:app/<arquivo>`, executou os mesmos testes nas duas versões e aplicou os mutantes em memória. Usou dublês para Django e ORM porque `django.core` está indisponível na cópia. Suíte Django, DINHEIRO 1 e certificação do Code e do opus final **[nao verificado]**. `app/manage.py:11`.

Mensagem de commit em [app/msg_f30.txt](/home/ronald/wt-codex-dia-da-batida-juiz-unico-132508/app/msg_f30.txt:1). [nao verificado]

## 05/12 13:36 · sessao b46f4f287539 · RAZAO-DA-SOBRA · construtor · origem=Code

Os dois motores de teste agora leem `engines['django'].engine.libraries` do backend do projeto. A base HTML em memória, os contextos e todas as asserções foram preservados. [Teste de leitores](/home/ronald/wt-codex-razao-da-sobra-124016/app/ponto/tests/test_razao_sobra_leitores.py:168), [teste c11](/home/ronald/wt-codex-razao-da-sobra-124016/app/ponto/tests/test_razao_sobra_c11_sem_banco.py:693). [nao verificado]

**Validação local bloqueada.** O runner Django parou na importação de `django.core`. No `unittest`, 31 casos de c11 passaram, dois casos HTML pararam na importação de `django.template` e o módulo de leitores falhou ao importar pela mesma dependência. O verde dos três casos de c25 segue [nao verificado]. [Resultado dos comandos](/home/ronald/wt-codex-razao-da-sobra-124016/app/r.md:18). [nao verificado]

**Mutante RED-CERTO.** Repor nos dois motores o mapa fixo `{'hasner_filters': 'core.templatetags.hasner_filters'}`. O anexo c25 registra o erro esperado nos três casos, `TemplateSyntaxError` por `nav_extras` ausente. A execução do mutante nesta volta segue [nao verificado]. [RED e mutante](/home/ronald/wt-codex-razao-da-sobra-124016/app/r.md:12).

O censo registrou um `Engine` com `libraries={}` e `builtins` explícitos para templates congelados em O122. O arquivo ficou intacto. [Achado](/home/ronald/wt-codex-razao-da-sobra-124016/app/r.md:10). A mensagem de commit está em [msg_c26.txt](/home/ronald/wt-codex-razao-da-sobra-124016/app/msg_c26.txt:1). [nao verificado]

## 05/12 13:27 · sessao 6c64da49aa01 · OS6-BOTAO-DO-DIA · construtor · origem=Code

O modal e o botão do dia agora usam `estado_aplicacao_no_fio`. Mover o guarda existente para essa origem preserva a regra de retirar **Validar** quando a testemunha falha. O modal mostra “sem validar” e a gaveta continua disponível com `acao_indisponivel` para a data. [fio.py:361](/home/ronald/wt-codex-os6-botao-do-dia-123246/app/chamados/services/fio.py:361) · [materializacao.py:732](/home/ronald/wt-codex-os6-botao-do-dia-123246/app/chamados/services/materializacao.py:732) · [tarefa_do_dia.py:1055](/home/ronald/wt-codex-os6-botao-do-dia-123246/app/chamados/services/tarefa_do_dia.py:1055)

O RED na base `35284c08f` reproduziu o `RuntimeError` na gaveta. Com a cura, os dois subcasos passaram. Cada mutante trocou, em um dos leitores, `estado_aplicacao_no_fio` pela chamada direta a `estado_aplicacao_pergunta`. A exceção voltou a escapar no subcaso correspondente. [Teste de paridade](/home/ronald/wt-codex-os6-botao-do-dia-123246/app/folha/tests/test_os6_botao_do_dia_c2.py:297) · [Evidência dos mutantes](/home/ronald/wt-codex-os6-botao-do-dia-123246/app/r.md:8)

A rodada local sem banco teve **150 testes aprovados e 4 pulados**. A checagem estrutural rodou com `unittest.TestCase` porque o Python local não tem `django.test`. A suíte inteira da c13 e o comportamento em produção ficam [nao verificado]. A certificação cabe ao Code e ao opus verificador. [Resultado local](/home/ronald/wt-codex-os6-botao-do-dia-123246/app/r.md:10) · [Próximo passo](/home/ronald/wt-codex-os6-botao-do-dia-123246/app/r.md:1) [nao verificado]

O ajuste opcional de `_is_gestor` ficou fora da cura por pertencer ao controle de acesso da Central. Entregues [msg_c13.txt](/home/ronald/wt-codex-os6-botao-do-dia-123246/app/msg_c13.txt), [r.md](/home/ronald/wt-codex-os6-botao-do-dia-123246/app/r.md) e o [registro do item opcional](/home/ronald/wt-codex-os6-botao-do-dia-123246/app/r.md:19).

## 05/12 13:25 · sessao 65d1f1f61325 · E4B-SCA-25-COBRANCA-INDEVIDA · construtor · origem=Code

**c19 entregue. O recorte local ficou bloqueado no Django.** [r.md](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-123246/app/r.md:1) · [msg_c19.txt](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-123246/app/msg_c19.txt:15)

- **Backfill, 4 erros corrigidos.** O dublê do destino rejeitava `ler_conversa=True` e o comando devolvia a recusa genérica do dia. Corrigi a assinatura do dublê e mantive as asserções de competência e cascata. Os 41 testes do arquivo passaram. `chamados/models.py:701`, `chamados/tests/test_e4_backfill_porta_c3.py:588`
- **Outbox, 4 subcasos decididos pela lei.** Pela regra B5.2b, a cobrança que o cartório agora encontra pela FK entra na impressão e provoca julgamento síncrono. O marco aceso fecha pela ata, e o marco inexistente fecha pela regra TROCA-DE-ESCALA-REJULGA. A fixture tem veredito de admin, enquanto o aval E4B-DESENHO-0412-2120 exige lavra do cartório para executar CSF. Mantive o teste histórico intacto. `ponto/services/cartorio.py:150`, `ponto/services/cartorio.py:498`, `ponto/services/cartorio.py:1609`, `ponto/services/cartorio.py:1631`, `ponto/tests/test_o_outbox_celula.py:432`, `docs/CORTES.json:1407`
- **Lastro noturno, cura na origem.** O cartório fechava a cobrança no dia do turno sem gravar a nota. Agora anexa a mesma nota do consumidor, no mesmo ato do fecho. O RED recebeu zero notas nos dois subcasos. Apagar a chamada no fecho imediato derrubou `fio=False`, e apagá-la no fecho após E2 derrubou `fio=True`. `ponto/services/cartorio.py:1030`, `ponto/services/cartorio.py:1615`, `ponto/services/lastro.py:382`, `ponto/tests/test_e4b_c5_sem_banco.py:996`

O recorte com os três arquivos e os 23 módulos `test_e4b_*` reportou **256 testes, 13 erros, zero falhas de asserção**. Doze erros foram por falta de Django. O erro de importação `NAO_FECHADOS` também ocorreu com a fonte c18. O módulo E4B sem banco passou seus 41 testes. Integração ORM e certificação pelo Code e pelo opus [nao verificado]. [Resultado detalhado](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-123246/app/r.md:14) [nao verificado]

## 05/12 13:24 · sessao 686944013257 · PAR-PELO-TURNO · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: Code rodar o recorte Django autorizado e conferir os mutantes na recomposicao | onde: app/prova_c2red.txt:12  
leis lidas: V6, LEI1-2611, LEIS-MADRUGADA 1–2, LEI-SO-QUANDO-NOVA-2611, L-025, L-073, L-084, L-085, L-087, L-088, L-092, L-095, L-097, L-099, L-110, L-114, L-115, L-117, LEI-AKITA. [Referências](/home/ronald/wt-codex-par-pelo-turno-130937/app/r.md:2)

Escrevi os **22 métodos** e a mensagem de commit. O `manage.py` parou no import de `django.core`. O wrapper confirmou o recorte em modo seco. A execução auxiliar sem Django registrou **10 classes vermelhas por asserção, 5 guardas verdes e 5 mutantes das guardas mortos por asserção**. As sete classes de integração e a certificação Django seguem [nao verificado]. [Testes](/home/ronald/wt-codex-par-pelo-turno-130937/app/ponto/tests/test_par_pelo_turno_matriz.py) · [Mensagem de commit](/home/ronald/wt-codex-par-pelo-turno-130937/app/msg_c2red.txt) · [Resultado auxiliar](/home/ronald/wt-codex-par-pelo-turno-130937/app/prova_c2red.txt:575) [nao verificado]

| Classe | Resultado | Mutante |
|---:|---|---|
| 01 | Vermelho auxiliar. A extensão deve fechar com as duas PKs no dia da E. | Repor o corte em 732 min. |
| 02 | Vermelho auxiliar. O excesso curto deve preservar as duas pontas. | Fazer o teto diário voltar a cortar o par. |
| 03 | Verde auxiliar. A ata conserva as duas marcas como pausa. | Ignorar o papel da ata. Morreu. | [nao verificado]
| 04 | Vermelho auxiliar. A S de 07:56 fecha a noite e a E de 09:06 abre o dia. | Devolver 07:56 ao bloco diurno. |
| 05 | Vermelho auxiliar. A S real e a nova E devem separar as jornadas. | Absorver as pontas como miolo. |
| 06 | Verde auxiliar. A PK noturna abre a noite e o furo diurno permanece. | Usar o tipo gravado no lugar do papel da ata. Morreu. | [nao verificado]
| 07 | Verde auxiliar. Os separadores por classe e a pausa Xi preservam os papéis. | Zerar o limite de pausa inferida da Base. Morreu. | [nao verificado]
| 08 | Verde auxiliar. O vão de 6 h conserva os dois pares. | Alargar o separador Base para 8 h. Morreu. | [nao verificado]
| 09 | Vermelho auxiliar. A volta fora de 26 h deve abrir outro turno. | Medir o envelope a partir da volta. |
| 10 | Vermelho auxiliar. Falha em teto diário +1 s, 26 h exatas e 27 h com 23h50 previstas. | Usar previsto +4 h como limite de fecho. |
| 11 | Vermelho auxiliar. A O68b recusa a candidata pelo teto diário e aceita 27 h quando o chamador permite. | Repor a recusa diária ou remover o limite absoluto. |
| 12 | Vermelho auxiliar. A O95 mantém a S interna após fato posterior e aceita 27 h quando o chamador permite. | Repor a recusa diária ou remover o limite absoluto. |
| 13 | Verde auxiliar. O piso de 60 s preserva o furo e a sobra. | Apagar o piso nas três rotas. Morreu. | [nao verificado]
| 14 | Vermelho auxiliar. A S órfã deve conservar a PK no dia da véspera. | Devolver sua data civil. |
| 15 | Escrito [nao verificado]. D+2, consulta por PK e vínculo de início. | Limitar a carga a D+1. |
| 16 | Escrito [nao verificado]. O par de 21/10 mantém 8,00 h na competência e em DiaPago. | Transferir o par pagável para a véspera. |
| 17 | Escrito [nao verificado]. O contexto preserva 0,00 h e `sem_movimento`. | Desligar `sem_movimento` pela presença de contexto. |
| 18 | Escrito [nao verificado]. O C9 bruto permanece e a lista arbitra com C12. | Suprimir C9 antes da arbitragem ou por causa ou data divergente. |
| 19 | Escrito [nao verificado]. Os 300 min ficam pendentes e a decisão anterior é preservada. | Autorizar automaticamente os 300 min. |
| 20 | Vermelho auxiliar. A ata deve distinguir a S de 09:05 da E de 09:15. | Absorver as duas marcas como pausa. |
| 21 | Escrito [nao verificado]. API, tela e PDF concordam antes e no segundo da S. | Remover o corte inclusivo ou identificar a órfã apenas pelo horário. |
| 22 | Escrito [nao verificado]. O par usa a S pendente e a diferença vai à Pauta DP com hash intacto. | Apurar a retratada, excluir a pendente ou aplicar a diferença ao gravado. |

As mensagens literais, os pontos de código e a evidência de cada classe estão no [r.md](/home/ronald/wt-codex-par-pelo-turno-130937/app/r.md:4).

```bash
PYTHONDONTWRITEBYTECODE=1 bash ../bin/suite.sh --dir /home/ronald/wt-codex-par-pelo-turno-130937 --only ponto.tests.test_par_pelo_turno_matriz --parallel 1 --seco
PYTHONDONTWRITEBYTECODE=1 python3 manage.py test ponto.tests.test_par_pelo_turno_matriz --settings=config.settings.ci --noinput --parallel 1 --verbosity 2
```

O [log](/home/ronald/wt-codex-par-pelo-turno-130937/app/prova_c2red.txt:2) inclui os dois comandos e o [comando literal da execução auxiliar](/home/ronald/wt-codex-par-pelo-turno-130937/app/prova_c2red.txt:24).

## 05/12 13:22 · sessao 90cad483485f · GRADE-FONTE-EM-DADOS · construtor · origem=Code

RESUMO: verde | proximo: Code conferir os selos, o RED e os mutantes, e opus verificar | onde: bin/placar_grade.py:648  
leis lidas: LEI-AKITA, selo de conduta, cláusula pétrea, L-106, L-123, L-126, RED-CERTO e GRADE-DESCONGELA-0412-2359. [Referências no relatório](/home/ronald/wt-codex-grade-fonte-em-dados-131136/app/r.md:2)

| Bloqueio | Cura na origem | RED em `cbc509eb5` e mutantes mortos |
| --- | --- | --- |
| 1. Placar | As duas projeções leem a medição gravada na tomada. `bin/placar_grade.py:648`, `bin/placar_grade.py:725` | `pct=7` só na raspagem produziu `7.0` no público e `100.0` no privado. Reintroduzir o recálculo reproduziu a falha. `bin/tests/test_grade_publicada.py:413` |
| 2. `por_frente.md` | A publicação raspa os bytes conferidos da emissão privada e relê a projeção antes de promovê-la. `bin/gerar_inventario.py:507`, `bin/gerar_inventario.py:541` | A base já lia a frente privada, mas aceitava adulteração na gravação temporária. Morreram os mutantes que pulam a comparação da frente ou voltam a ler a frente local. `bin/tests/test_grade_publicada.py:1084` |
| 3. Cinco SHA-256 | A publicação confere o manifesto antes da raspagem e usa os bytes conferidos. `bin/gerar_inventario.py:512`, `bin/gerar_inventario.py:524` | A base dava `DIVERGE` e retinha a promoção, mas já havia iniciado a raspagem. Atrasar a guarda voltou a falhar. Omitir o SHA-256 de qualquer um dos cinco arquivos falhou no `--check` e na publicação. `bin/tests/test_grade_publicada.py:1100` |
| 4. Reaproveitamento | `--se-novo-deploy` e `--check` usam o mesmo validador. `bin/gerar_inventario.py:644`, `bin/gerar_inventario.py:700` | A base reaproveitava `{}` e manifesto com SHA divergente. Morreram os mutantes que voltam à guarda por existência ou ignoram as divergências. `bin/tests/test_grade_fonte_em_dados.py:834` |

**RED local:** 4 testes, 9 falhas de asserção, zero erros. **Mutantes:** 11 mortos por asserção, zero erros. [Comandos e logs](/home/ronald/wt-codex-grade-fonte-em-dados-131136/app/r.md:11) [nao verificado]

**Selos de host, todos com rc 0:** `test_grade_publicada.py` **61**, `test_grade_fonte_em_dados.py` **42**, `test_placar_grade.sh` **37**, `test_inventario_gerador.sh` **5**. O selo do Placar conferiu **469 obras e zero recusas**. [Log dos selos](/home/ronald/wt-codex-grade-fonte-em-dados-131136/app/r.md:39)

Corrigi também a etiqueta ESC-15, que apontava para uma linha vazia e impedia o Inventário de chegar às asserções. Ela passou a apontar para a função exercitada pelo caso. `app/ponto/tests/test_inventario_escala.py:475`, `app/ponto/services/espelho.py:968`

Entregues [r.md](/home/ronald/wt-codex-grade-fonte-em-dados-131136/app/r.md) e [msg_c19.txt](/home/ronald/wt-codex-grade-fonte-em-dados-131136/app/msg_c19.txt). Certificação pelo Code e pelo opus, suíte integral após a cura e produção [nao verificado]. [nao verificado]

## 05/12 13:20 · sessao 4ee6674d0e41 · CATRACA-SEM-LINHA · construtor · origem=Code

Na c2e, os dois mutantes do brief agora terminam com **rc 1, `FAILED (failures=2)`**, e os controles passam. [Provas antes e depois](/home/ronald/wt-codex-catraca-sem-linha-125659/app/r.md:11)

| Mutante | Base `e3de6134e` | Cópia c2e |
| --- | --- | --- |
| `omite_dia_da_jornada` | rc 2, `TypeError`, 3 erros | rc 1, 2 falhas. Ao ignorar o mapa, a batida cai fora da competência e some do diagnóstico. [Teste](/home/ronald/wt-codex-catraca-sem-linha-125659/app/ponto/tests/test_ramo2b_c2_base_da_he.py:783) | [nao verificado]
| `c5_dia_sem_leitura_da_lavra` | rc 1 no preparo, 0 ocorrências da âncora | rc 1, 2 falhas. A troca do dia da lavra pelo dia civil altera as duas partições esperadas. [Teste](/home/ronald/wt-codex-catraca-sem-linha-125659/app/ponto/tests/test_noturno_v8_ft_no_dia_da_lavra.py:37) | [nao verificado]

O censo registrou **82 defeitos de preparo ou veredito na base**. Na cópia, **81 variantes chegaram à asserção em provas locais**. A última teve a âncora corrigida e o veredito Ruff B023 ficou [nao verificado]. As execuções ORM, a suite inteira e as certificações do Code e do opus estão marcadas no relatório. [Censo e limites das provas](/home/ronald/wt-codex-catraca-sem-linha-125659/app/r.md:83) [nao verificado]

A conferência final reuniu 31 arquivos de teste e os dois entregáveis. O HEAD segue em `e3de6134e`. [r.md](/home/ronald/wt-codex-catraca-sem-linha-125659/app/r.md:91) · [msg_c2e.txt](/home/ronald/wt-codex-catraca-sem-linha-125659/app/msg_c2e.txt:1)

## 05/12 13:20 · sessao 1048b4bcca7d · - · - · origem=Ronald (tmux)

Levantei 50 variantes defeituosas em Chamados e enviei ao construtor as correções e os vereditos por variante. O relatório distingue as execuções diretas, as provas em memória e os roteiros ORM [nao verificado]. `app/r.md:47`

Reexecutei os quatro casos CEF na cópia editada. Cada mutante retornou rc 1 com `FAILED (failures=1)`. O controle retornou rc 0 com 14 testes. `app/chamados/tests/test_cef_c3_sem_banco.py:155`, `:178`, `:233` e `:243`

## 05/12 13:15 · sessao 0719343d7dd8 · CUSTO-DE-COORDENACAO-OBRA-PRONTA-ACORDA · construtor · origem=Code

Implementei **TRAVA VENCIDA** em `paradas()`. Uma dependência pousada ou uma volta ultrapassada da mesma série agora entra em `OBRA PARADA`, incrementa `paradas=` e devolve o `rc 3` que acorda a espera existente. A ordem é numérica, com sufixo em seguida: `c15 < c15b < c16`. [Regra e formato da saída](/home/ronald/wt-codex-custo-de-coordenacao-obra-pronta-acorda-130703/bin/rc_sem_colher.py:84) · [Espera existente](/home/ronald/wt-codex-custo-de-coordenacao-obra-pronta-acorda-130703/bin/disjuntor.py:3053)

### RED-CERTO

O selo novo retornou `rc 1` contra a base `9c06905740e5d72af257703da5fb2bdbff0b0553` e `rc 0` com a cura. Os 24 casos conferem o rc do juiz, as linhas emitidas e o contador. [Selo novo](/home/ronald/wt-codex-custo-de-coordenacao-obra-pronta-acorda-130703/bin/tests/test_rc_sem_colher_trava_vencida.sh:114) · [Registro da execução](/home/ronald/wt-codex-custo-de-coordenacao-obra-pronta-acorda-130703/app/r.md:8)

| Caso | rc base | rc com cura |
|---|---:|---:|
| **INVENTÁRIO cita GRADE c15, com c15 e c16** | **0** | **3** |
| GRADE só com c15 | 0 | 0 |
| GRADE pousada, citada sem `pouso da` | 0 | 3 | [nao verificado]
| Pousada sem pasta ou aberta sem volta | 0 | 0 |
| `pouso da` GRADE com volta passada | 0 | 3 | [nao verificado]
| Pouso composto com uma obra aberta e sem volta citada | 0 | 0 | [nao verificado]
| `nada`, prosa sem ID ou ID parcial | 0 | 0 |
| Prosa com ID e c15, com c16 | 0 | 3 |
| Job vivo, lease viva, obra encerrada ou autocitação em prosa | 0 | 0 |
| Autocitação com `pouso da` | 3 | 0 | [nao verificado]
| Já em `RC SEM COLHER`, sem duplicar em `OBRA PARADA` | 3 | 3 |
| c15 com c15b, c15b com c16 ou c9 com c10 | 0 | 3 |
| Ordem inversa, série diferente ou volta disponível só como arquivo | 0 | 0 |

Os três mutantes morreram com o veredito errado esperado. **Ramo (c) desligado** troca a iteração das citações por uma vazia e derruba os sete positivos. **Ordem invertida** troca `>` por `<` e derruba cinco casos de volta passada. **Pouso aceita autocitação** remove `ob not in ids` e volta a acusar a própria obra. [Mutações do selo](/home/ronald/wt-codex-custo-de-coordenacao-obra-pronta-acorda-130703/bin/tests/test_rc_sem_colher_trava_vencida.sh:171) [nao verificado]

**Selo pétreo.** A sintaxe passou, e **23/23 casos selecionados passaram antes e depois** com Git simulado nas fixtures. O veredito integral segue **[nao verificado]**. A execução integral cria repositórios, faz commits nas fixtures e inclui um mutante que exige gravar bytecode, ações vedadas neste turno. [Registro do recorte](/home/ronald/wt-codex-custo-de-coordenacao-obra-pronta-acorda-130703/app/r.md:28) · [Git nas fixtures](/home/ronald/wt-codex-custo-de-coordenacao-obra-pronta-acorda-130703/bin/tests/test_rc_sem_colher.sh:87) · [Mutante de bytecode](/home/ronald/wt-codex-custo-de-coordenacao-obra-pronta-acorda-130703/bin/tests/test_rc_sem_colher.sh:1232) [nao verificado]

A entrega ficou registrada em [r.md](/home/ronald/wt-codex-custo-de-coordenacao-obra-pronta-acorda-130703/app/r.md:1) e [msg_tv1b.txt](/home/ronald/wt-codex-custo-de-coordenacao-obra-pronta-acorda-130703/app/msg_tv1b.txt:1). A certificação fica com o Code e o opus verificador. [L-126](/home/ronald/wt-codex-custo-de-coordenacao-obra-pronta-acorda-130703/app/docs/LEIS.md:147)

## 05/12 13:14 · sessao c590f185ffb5 · - · - · origem=Ronald (tmux)

Censo de `app/ponto` concluído para 264 variantes nos nove `*mutantes.py`, além dos roteiros afins reportados. Os 14 casos FERIADO reexecutados na cópia editada deram controle `OK` e mutante `FAILED (failures=...)`, com zero erros. `c5_dia_sem_leitura_da_lavra` retornou rc 1 bruto. Os demais seguem a convenção de retorno do roteiro. `app/ponto/tests/feriado_um_juiz_mutantes.py:658`, `:875`, `:904`.

Verifiquei os 95 preparos e rótulos de Par Relâmpago, os 36 mutantes O169 e o catálogo dedup c3 de 40 variantes. O dedup terminou `CATALOGO: problemas=[]`. A execução dos alvos ORM de Par Relâmpago, FERIADO e O169 legado permanece [nao verificado]. `app/ponto/tests/par_relampago_mutantes.py:429`, `app/ponto/tests/test_o169_cluster_encerrado_mutantes.py:133`, `app/ponto/tests/test_dedup_retratada_c3.py:233`.

Os roteiros de Cadastro Futuro e Reversão fecharam o controle combinado com `Ran 20 tests`, `OK`. As provas e as linhas dos mutantes foram enviadas ao agente principal. `app/ponto/tests/test_cadastro_futuro_c5.py:47`, `app/ponto/tests/evidencia_cadastro_c3.py:39`, `app/ponto/tests/test_reverter_exportada_sem_banco.py:520`.

## 05/12 13:10 · sessao d12ab09f8ba5 · - · - · origem=Ronald (tmux)

Encontrei quatro mutantes que morriam por erro fora de `chamados/` e `ponto/`. As quatro correções foram reproduzidas sem banco.

| Mutante | Base | Corrigido |
| --- | --- | --- |
| `red-emissor` | rc 1, `AttributeError` | rc 1, `AssertionError: Emissor sem _espelhar_marcos`. `app/folha/tests/_inventario_c3_mutantes.py:84` |
| `sem-palavra-chave` | rc 1, `TypeError` | rc 1, `AssertionError: Assinatura diferente da do emissor real`. `app/folha/tests/_inventario_c3_mutantes.py:86` |
| `dsr-conta-coincidencia-duas-vezes` | rc 1, `NameError` para `dia_da_jornada` | rc 1, `AssertionError: CMP-04: repouso contado uma vez, obtido (2, 0, 0.0)`. `app/folha/tests/_inventario_c3_mutantes.py:552` e `:559` |
| `backfill` usando o argumento `agora` | rc 2, `FAILED (errors=1)` no adaptador | rc 1, `FAILED (failures=1)` ao receber 09/11 UTC, com 08/11 local esperado. `app/escala/tests/test_signal_ancora.py:392` e `:399` |

O controle do inventário voltou a rc 0. A origem de ESC-15 agora aponta para a entrada do espelho e o censo identifica casos numerados pelo formato dos métodos. Os quatro mutantes de etiqueta voltaram a falhar por suas asserções específicas. `app/ponto/tests/test_inventario_escala.py:475`, `app/folha/tests/_inventario_c3_mutantes.py:107` e `:152`.

Rodei os 16 seletores do roteiro embutido da catraca e os quatro mutantes do painel de colaboradores. Todos saíram com rc 1 por falha de asserção. `app/core/tests/test_medida_turno_do_par.py:89`, `app/colaboradores/tests/ui_painel_fontes.py:19`.

As âncoras textuais das demais baterias examinadas foram encontradas. A execução que depende de ORM ou navegador ficou [nao verificado]. `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:84`, `app/core/tests/test_fio_mudo_placar.py:35`, `app/colaboradores/tests/test_feriado_matriz_p1.py:58`, `app/colaboradores/tests/test_feriado_a5_volta3.py:281`.

## 05/12 13:07 · sessao 02bc525e575e · PAR-PELO-TURNO · censo · origem=Code

RESUMO: verde | proximo: registrar o d2 pela sessão e abrir a recomposição da PAR com os REDs da seção 5 | onde: app/docs/BACKLOG.md:2112
leis lidas: V6, LEI1-2611, LEIS-MADRUGADA 1–2, LEI-SO-QUANDO-NOVA-2611, L-025, L-073, L-084, L-085, L-087, L-088, L-092, L-095, L-097, L-099, L-110, L-114, L-115, L-117, LEI-AKITA, célula soberana, juiz único, escritor único e lâmpada 4a. [app/docs/PROMPTS.md:2852] [app/docs/PROMPTS.md:3025] [app/docs/PROMPTS.md:3028] [app/docs/RELATO.md:16992] [app/docs/LEIS.md:76] [app/docs/LEIS.md:100] [app/docs/LEIS.md:113] [app/docs/LEIS.md:136] [app/docs/LEIS.md:153] [CLAUDE.md:8] [CLAUDE.md:118] [.claude/skills/crons-e-tabuleiro/SKILL.md:11]

# PAR-PELO-TURNO · dossiê d2

**0 bloqueios de dossiê e 0 perguntas de lei.** O manifesto fecha a seção 7. A seção 5 entrega gabaritos por classe para o construtor escrever os REDs. A prova dos 29 casos, dos negativos do laudo e do antes × depois na sombra pertence ao PRONTO do construtor. Registro do d1 aceito conforme informado. Este d2 segue em texto para registro pela sessão, com a gravação [nao verificado]. [manifesto_56.txt:58] [app/docs/PROMPTS.md:2852] [app/docs/BACKLOG.md:2112]

## 1–4 e 6. Remissões ao d1

| Seção | Referência |
|---|---|
| 1. Main viva e destino dos hunks | igual ao dossie_d1 secao 1. O delta de referência é `59600163c..c051a55ac`. [manifesto_56.txt:1] [app/docs/RELATO.md:969] |
| 2. Censo de escritores e leitores | igual ao dossie_d1 secao 2. [app/ponto/turnos.py:1192] [app/ponto/turnos.py:2971] [app/ponto/services/espelho.py:1197] |
| 3. Leis herdadas e selos | igual ao dossie_d1 secao 3. A catraca da cópia ainda usa `LINHAS_REGISTRADAS`. A troca de formato entra na ordem da seção 8. [app/core/tests/test_medida_turno_do_par.py:252] [app/docs/PROMPTS.md:3519] |
| 4. Contrato de entrada | igual ao dossie_d1 secao 4, com a escala da prova atualizada. O d2 entrega classes com o papel das marcas. A prova nominal e a sombra ficam no PRONTO. [app/docs/PROMPTS.md:2852] [app/docs/BACKLOG.md:2112] |
| 6. Padrão nomeado | igual ao dossie_d1 secao 6. [app/docs/GLOSSARIO.md:11] [app/docs/GLOSSARIO.md:12] [app/docs/LEIS.md:144] |

## 5. Matriz de transições por classe

**Antes** é o ramo da cópia ou o sintoma histórico registrado. **Depois** é a asserção do RED. `E` e `S` são os papéis julgados de entrada e saída. Cada RED deve conferir as marcas por identidade, além do dia, do turno ou do efeito publicado. Os horários ausentes entram como classes com fixtures próprias. [app/docs/LEIS.md:119] [app/docs/LEIS.md:136] [app/ponto/turnos.py:2971] [nao verificado]

| Nº | Classe e RED a escrever |
|---:|---|
| 1 | **RED — G1, extensão noturna barrada só pelo teto do dia.** Antes, E aberta e S órfã. Depois, as duas PKs fecham um turno no dia da E, com um C9 que traz as mesmas pontas, o vão e o teto. Usar os recortes col129 25→26/10 e 15→16/11, 17h30→06h30, **780 > 732 min**, e col155 15→16/11, 17h29→06h32, **783 > 732 min**. Cobrir a série HJ-026 pela classe e conferir a prorrogação noturna pela régua vigente, com um crédito por minuto. [app/ponto/tests/test_col129_par_separado_pelo_teto.py:52] [app/docs/CORTES.md:645] [app/docs/RELATO.md:2764] [app/docs/RELATO.md:2786] [app/docs/BACKLOG.md:746] [app/docs/PROMPTS.md:2852] |
| 2 | **RED — Excesso curto com par legítimo.** Antes, o teto deixa a E aberta e a S órfã, mesmo por uma diferença pequena. Depois, ambas são pontas do mesmo turno com C9. Usar a classe histórica de col155 em 04/10 e a dos pares G3 pouco acima do teto, com DNA válido e dentro de 26 h. [app/docs/RELATO-ARQUIVO.md:863] [app/docs/RELATO.md:2767] [app/ponto/turnos.py:1447] |
| 3 | **RED — G2, par curto captura o miolo.** Antes, a E da noite fica aberta e duas intermediárias viram pontas de um par curto. Depois, numa fixture com pausa comprovada pela classe ou pela ata, as duas externas viram E e S da noite e as internas ficam como saída e volta da pausa. Asserir um único papel por PK. [app/docs/RELATO.md:2765] [app/docs/PROMPTS.md:2852] [app/ponto/turnos.py:1192] |
| 4 | **RED — G2/G3, saída deslocada para a jornada seguinte.** Antes, a primeira E fica aberta e a S da madrugada vira E do bloco diurno. Depois, essa S fecha a jornada anterior, a E real do bloco seguinte abre o próprio turno e sua S o fecha quando presente. Conferir os dois dias por PK e impedir crédito duplicado da cauda. [app/docs/RELATO.md:2766] [app/docs/LEIS.md:117] [app/docs/PROMPTS.md:2852] |
| 5 | **RED — G3, S real absorvida como pausa.** Antes, a S que deveria fechar a jornada e a E seguinte viram miolo, deixando a primeira E sem fecho. Depois, na fixture em que a posição e a classe provam duas jornadas, a primeira E fecha com sua S e a E seguinte inicia a segunda. Conferir que realizado e noturno leem os períodos desse mesmo julgamento. [app/docs/RELATO.md:2768] [app/docs/RELATO.md:2770] [app/docs/LEIS.md:153] |
| 6 | **RED — G3, E da noite usada como S do dia.** Antes, a E noturna ocupa a ponta final do par diurno. Depois, numa fixture com ata e sequência que comprovem a entrada noturna, essa PK abre a noite. As marcas diurnas mantêm o papel que a própria sequência comprovar, inclusive furo quando faltar a S real. [app/docs/RELATO.md:2769] [app/docs/LEIS.md:119] [app/docs/LEIS.md:120] |
| 7 | **RED — Pausa real e separador por classe.** Na quadra 12×36 `19h E / 01h S / 02h E / 07h S`, conservar as externas como pontas e as internas como pausa. Parametrizar o miolo nos limites de Base 3 h, Partido 0 e Plantão 8 h. Com `Xi` e as duas lâmpadas da ata, as internas conservam o papel de pausa declarada, fora do teto da pausa inferida. [app/docs/PROMPTS.md:2844] [app/docs/PROMPTS.md:2852] [app/ponto/turnos.py:1565] [.claude/skills/crons-e-tabuleiro/SKILL.md:11] |
| 8 | **RED — Contraprova de jornadas distintas.** Antes e depois, cada E e cada S pertencem ao próprio bloco quando o separador da classe prova dois turnos. Usar a classe do negativo 31/10–02/11. O RED morde a fusão indevida dos dois pares. [app/docs/PROMPTS.md:2844] [app/docs/PROMPTS.md:2852] |
| 9 | **RED — Pausa deslocada na borda de 26 h.** Antes, a pré-passagem pode conservar a E ancestral como âncora. Depois, a volta dentro do envelope conserva seu papel de pausa quando a prova bate. Imediatamente fora, a volta julgada E inicia outro turno e O68b respeita a recusa de absorção. Asserir também o papel da S intermediária e da S final. [app/ponto/turnos.py:385] [app/ponto/turnos.py:1350] [app/ponto/turnos.py:1458] [app/docs/RELATO.md:17289] |
| 10 | **RED — Limiares do fecho com DNA.** Testar no teto diário, um segundo acima, em 26 h e um segundo depois. No teto diário, E/S fecham sem C9. Acima do teto diário até 26 h, fecham com C9 quando só o teto diário barrava. Acima de 26 h, E aberta e S órfã, sem C9 de teto diário. Incluir previsto de 23h50 e vão de 27 h, que a conta antiga de 27h50 deixava fechar. [app/ponto/turnos.py:66] [app/ponto/turnos.py:1430] [app/ponto/turnos.py:1447] [app/docs/PROMPTS.md:2852] |
| 11 | **RED — O68b, saída real recuperável.** Antes, a candidata posicional pode ser recusada pelo teto diário. Depois, fecha a E aberta e sinaliza C9 quando aplicável. A primeira E do turno seguinte e a S dele continuam no próprio turno. Parametrizar o limite do chamador sem DNA, com 26 h como limite absoluto. [app/ponto/turnos.py:1029] [app/ponto/turnos.py:1072] [app/ponto/turnos.py:1086] [app/docs/PROMPTS.md:2852] |
| 12 | **RED — O95, pausa sem volta.** Sem fato posterior, a última S interna conserva o papel de pausa e a E fica aberta. Com fato posterior e par elegível, essa S vira ponta final da E, inclusive na extensão acima do teto diário dentro de 26 h. A marca posterior mantém o próprio papel. Cobrir o limite do chamador sem DNA. [app/ponto/turnos.py:1106] [app/ponto/turnos.py:1170] [app/docs/PROMPTS.md:2852] |
| 13 | **RED — Buraco e par degenerado.** Antes e depois, E sem S elegível segue aberta, S isolada segue órfã e S de par de até 60 s deixa a E sem fecho. Aplicar o piso ao laço principal, a O68b e a O95. [app/ponto/turnos.py:117] [app/ponto/turnos.py:1487] [app/ponto/management/commands/detectar_par_relampago.py:13] [app/docs/LEIS.md:120] |
| 14 | **RED — Órfã da madrugada na borda da competência.** Antes, a S isolada pode ficar no dia civil pela guarda do envelope. Depois, quando julgada pertencente à véspera, a mesma PK continua S órfã, sem E fabricada, e recebe o dia da véspera pelo juiz existente. Incluir a saída de um turno distinto como contraprova. [app/ponto/turnos.py:285] [app/docs/PROMPTS.md:3025] [app/docs/RELATO.md:2390] |
| 15 | **RED — Dia por PK, troca de vínculo e segunda virada.** Antes, a janela da consulta ou a escala do dia civil da S pode mudar o resultado. Depois, E, internas e S em D+2 conservam papel, dia de início e vínculo do turno no avulso, no lote e na consulta da competência. Testar PK disputada na troca, D+2 sem escala e a borda local de 23h30. [app/docs/RELATO.md:17289] [app/docs/RELATO.md:19811] [app/escala/servico_jornada.py:220] [app/ponto/turnos.py:3137] |
| 16 | **RED — 4b, par pagável na virada.** Antes, a ampliação de contexto no ensaio fez E/S de 21/10 saírem da competência, com **8,00 h → 0,00 h**. Depois, ambas conservam as pontas e o dia do par de 21/10, e as **8,00 h** continuam na competência e em DiaPago. A marca da véspera conserva seu próprio papel. [app/docs/RELATO.md:16824] [app/docs/RELATO.md:16993] [app/ponto/services/fechamento.py:345] |
| 17 | **RED — 4c, contexto sem fato na competência.** Antes, só a presença de marcas no carregamento pode desligar `sem_movimento`. Depois, as PKs de contexto mantêm os papéis fora da competência e ela fecha **0,00 h** quando não há fato próprio. Incluir a variante em que O95 usa uma marca posterior como evidência e conferir o dia de cada PK. [app/ponto/services/fechamento.py:787] [app/docs/RELATO.md:16994] [app/docs/RELATO.md:17289] |
| 18 | **RED — C9 × L-084/C12.** Depois, as pontas continuam fechadas e o turno conserva o fato bruto C9 quando elegível. Entregar C9 e C12 à arbitragem e suprimir a linha C9 somente se a lista publicar C12 com causa `l084_do_dia` para o mesmo colab-dia. Cobrir dono divergente, duas marcas preexistentes, fábrica real às `03:59:59` e janela de HE desligada quando C12 deixa de sair. [app/ponto/motor_calculo_v2.py:1807] [app/escala/services/cadastro_realidade.py:1045] [app/docs/RELATO.md:19767] [app/docs/RELATO.md:19811] |
| 19 | **RED — 12×36 diurno e Gestão de HE.** Previsto 07h–20h, E 07h e S 01h de D+1. O ensaio antigo registrou 300 min de HE indevida com ambas as janelas ativas e sem decisão. Depois, E e S são pontas do mesmo turno, C9 sinaliza a extensão quando elegível e a Gestão publica a faixa segundo a régua vigente, preservando a decisão e sem autorização automática. [app/docs/RELATO.md:16824] [app/docs/LEIS.md:115] [app/docs/PROMPTS.md:2852] |
| 20 | **RED — Par diurno e marca disputada.** Para a classe dos recortes col214/col107, E e S diurnas mantêm os papéis sustentados pela sequência. Na variante com marcas às 09h05 e 09h15, conferir ambas pela geometria e pela ata, inclusive eventual sobra ou furo. A extensão por teto só entra quando o juiz provar o par e o excesso. [app/docs/RELATO.md:2774] [app/docs/LEIS.md:119] [app/docs/PROMPTS.md:2852] |
| 21 | **RED — Mesmo instante em API, tela e PDF.** Antes, a contagem de tipos ou uma carga sem corte pode divergir. Depois, imediatamente antes da S a E aparece aberta nas três portas. No instante inclusivo da S, ambas aparecem como pontas fechadas. Uma marca de outro dia com o mesmo `HH:MM` conserva o próprio papel. Conferir uma única publicação das datas de S órfã e a distinção entre inconsistência do documento e fechamento. [app/api/views.py:2017] [app/docs/RELATO.md:17465] [app/docs/RELATO.md:17477] [app/relatorios/pdf_espelho.py:238] |
| 22 | **RED — Retratada, pendente e exportada.** A retratada permanece visível no bruto e fica fora do par apurado. A pendente pode ocupar o papel julgado na apuração. Na competência exportada, eventual diferença de papel ou valor vai à Pauta DP e o gravado mantém o mesmo hash. [app/docs/LEIS.md:76] [app/docs/LEIS.md:125] [app/ponto/turnos.py:2941] [app/docs/PROMPTS.md:2852] |

## 7. Arquivos tocados × obras em voo

Interseção por caminho completo entre os **56 arquivos** do manifesto e cada diff `main...head` anexado. **16 caminhos distintos** aparecem em pelo menos uma interseção. Os hashes abaixo são os do anexo. [manifesto_56.txt:1] [manifesto_56.txt:58] [obras_em_voo.txt:1] [obras_em_voo.txt:361]

| Obra e head | Nº | Caminhos exatos em comum |
|---|---:|---|
| **CATRACA-SEM-LINHA** `e701f81e7` | 1 | `app/core/tests/test_medida_turno_do_par.py` [obras_em_voo.txt:1] [obras_em_voo.txt:4] |
| **DIA-DA-BATIDA-JUIZ-UNICO** `7f556d284` | 8 | `app/api/tests/test_espelho_app_fonte_e_geometria.py`<br>`app/chamados/tests/e3_c8b_apoio.py`<br>`app/chamados/tests/test_e3_c8b_sem_banco.py`<br>`app/colaboradores/services/calendario.py`<br>`app/core/tests/test_medida_turno_do_par.py`<br>`app/ponto/services/fechamento.py`<br>`app/ponto/tests/test_col129_teto_vira_lista.py`<br>`app/ponto/turnos.py` [obras_em_voo.txt:6] [obras_em_voo.txt:95] |
| **RAZAO-DA-SOBRA** `282795bf1` | 14 | `app/api/tests/test_espelho_app_fonte_e_geometria.py`<br>`app/api/views.py`<br>`app/chamados/tests/test_e3_c8b_sem_banco.py`<br>`app/colaboradores/services/calendario.py`<br>`app/core/tests/test_medida_turno_do_par.py`<br>`app/escala/utils.py`<br>`app/ponto/services/espelho.py`<br>`app/ponto/services/fechamento.py`<br>`app/ponto/turnos.py`<br>`app/relatorios/cartao_pela_celula.py`<br>`app/relatorios/pdf_espelho.py`<br>`app/relatorios/tests/test_cartao_pela_celula.py`<br>`app/relatorios/tests/test_falta_um_significado.py`<br>`app/relatorios/tests/test_pdf_le_o_juiz_do_dia.py` [obras_em_voo.txt:96] [obras_em_voo.txt:192] |
| **E4B-SCA-25-COBRANCA-INDEVIDA** `c21d1ed6b` | 1 | `app/core/tests/test_medida_turno_do_par.py` [obras_em_voo.txt:199] [obras_em_voo.txt:219] |
| **UI-RESCISAO** `9d451e406` | 7 | `app/core/tests/test_medida_turno_do_par.py`<br>`app/escala/utils.py`<br>`app/ponto/services/espelho.py`<br>`app/ponto/turnos.py`<br>`app/relatorios/cartao_pela_celula.py`<br>`app/relatorios/pdf_espelho.py`<br>`app/relatorios/tests/test_falta_um_significado.py` [obras_em_voo.txt:249] [obras_em_voo.txt:279] |
| **OS6-BOTAO-DO-DIA** `7a2e5f3a7` | 2 | `app/chamados/tests/test_e3_c8b_sem_banco.py`<br>`app/core/tests/test_medida_turno_do_par.py` [obras_em_voo.txt:296] [obras_em_voo.txt:305] [obras_em_voo.txt:322] |
| **GRADE-FONTE-EM-DADOS** `cbc509eb5` | 0 | 0. [obras_em_voo.txt:347] [obras_em_voo.txt:360] |
| **CRON-NAO-CABE-SOMBRA-87-MIN** `70870dfe0` | 0 | 0. [obras_em_voo.txt:361] [obras_em_voo.txt:381] |

## 8. Plano de recomposição e pouso [nao verificado]

Para os 11 conflitos do delta original, igual ao dossie_d1 secao 8. Na composição final, usar a main com **RAMO2-HERANCA-VAO** e **RAMO2-B** já pousadas. Reaplicar em hunks pequenos o fecho V6 e o fato C9. Encaixar, nesta ordem, carga e mapa por PK, fatias e DiaPago, consumidores e selos. Preservar a geometria da virada e o `periodo_exato` do PDF já presentes na cópia. [app/docs/RELATO.md:969] [app/docs/RELATO.md:971] [app/ponto/turnos.py:1426] [app/ponto/services/fechamento.py:345] [app/relatorios/pdf_espelho.py:238]

1. **CATRACA → DIA.** A ordem registrada põe a CATRACA antes da DIA e da recomposição da RAZAO. Colher a correção c2d e o final da CATRACA. Na PAR sobre a DIA pousada, aproveitar a autoridade de dia por PK e recompor `turnos.py`, `fechamento.py` e os testes compartilhados de C9, API e carga. Remedir a catraca no formato vigente da árvore resultante. [app/docs/PROMPTS.md:3519] [app/docs/PROMPTS.md:3527] [app/docs/RELATO.md:977] [obras_em_voo.txt:6] [nao verificado]
2. **DIA → RAZAO → E4B → OS6 → PAR**, pela ordem de produto registrada. Sobre a RAZAO, preservar o escritor de turnos abertos e o gravado que serve tela, PDF, cartão e calendário. A PAR fornece a geometria no instante do ato. Depois de E4B e OS6, recompor a catraca e unir as asserções compartilhadas de carga com OS6. A escrita dos REDs da PAR pode avançar enquanto os pousos anteriores seguem. [app/docs/BACKLOG.md:9] [app/docs/RELATO.md:69] [app/docs/RELATO.md:110] [app/docs/RELATO.md:963] [app/docs/RELATO.md:968] [obras_em_voo.txt:305]
3. **CRON trilha A antes da certificação que herdar `CronNaoCabe`.** O cruzamento dá zero arquivos, mas a suíte já registrou o erro de base. A trilha A tem pouso próprio e a B se recompõe sobre A, conforme o aval. **GRADE** segue pela própria fila, sem dependência de recomposição com a PAR neste manifesto. [obras_em_voo.txt:347] [obras_em_voo.txt:361] [app/docs/RELATO.md:946] [app/docs/RELATO.md:952] [app/docs/PROMPTS.md:3520] [app/docs/PROMPTS.md:3531] [nao verificado]
4. **UI-RESCISAO após a PAR como ordem técnica proposta.** Assim a emissão parcial passa a consumir a geometria e o instante da PAR. Se a UI pousar primeiro pela própria fila, incorporar seu contrato na recomposição da PAR e provar, na árvore composta, o corte de emissão, a origem dos totais e a fonte do saldo gravado. Toda troca da base após a certificação exige conferir de novo a árvore que vai pousar. [obras_em_voo.txt:249] [app/docs/PROMPTS.md:3523] [app/docs/PROMPTS.md:3527] [app/docs/RELATO.md:978] [.claude/skills/paradas-e-avais/SKILL.md:35]
5. **Fechar pela árvore recomposta.** Escrever os REDs pela regra, conferir os `expectedFailure` pelo motivo de cada falha, rodar mutantes e inteira, e levar ao verificador a prova nominal e o DIFF de sombra do PRONTO. Alteração no motor exige aval explícito. O estado atual do B3 da PAR está [nao verificado]. [app/docs/LEIS.md:136] [app/docs/RELATO.md:19806] [app/docs/RELATO.md:19811] [app/docs/BACKLOG.md:2112] [CLAUDE.md:119] [.claude/skills/paradas-e-avais/SKILL.md:19]

## 9. Perguntas de lei

**0 — abre.** Igual ao dossie_d1 secao 9, com a resposta histórica do dossiê 2611 explicitada. Pelo filtro LEI-SO-QUANDO-NOVA-2611, nenhuma candidata ficou sem resposta escrita após a triagem. [CLAUDE.md:174] [CLAUDE.md:180] [app/docs/PROMPTS.md:3028]

- **L-NNN e CORTES.** L-025 define universo, L-073 define o instante ou fato encerrado, L-085 atribui o dia de início, L-087 e L-115 dão papel por marco e posição, e L-084, L-097 e L-092 regem cadastro, HE e exportada. RAMO2-LEI-A resolve a herança no feriado. LEIS-MADRUGADA resolve 4b como dado a preservar e 4c como contexto fora da competência. [app/docs/LEIS.md:76] [app/docs/LEIS.md:100] [app/docs/LEIS.md:115] [app/docs/LEIS.md:125] [app/docs/LEIS.md:153] [app/docs/CORTES.md:657] [app/docs/RELATO.md:16992]
- **Contrato da obra.** V6 responde pelo separador de classe, C9 e fecho de 26 h. A pergunta 1 do dossiê 2611 sobre a órfã de madrugada já recebeu corte: quando pertence à véspera, herda o dia pelo mesmo juiz. O RED 14 leva essa resposta à borda da competência. [app/docs/PROMPTS.md:2852] [app/docs/PROMPTS.md:3025] [app/docs/RELATO.md:2390]
- **Célula soberana, lâmpada 4a, juiz único e escritor único.** A célula fornece o DNA, a ata fornece a evidência por marco, o juiz publica a geometria e os escritores existentes publicam as projeções. Reuso da carga, deduplicação por PK, assinaturas, selos e sequência de recomposição são encaixes técnicos pela PARADA 5. [CLAUDE.md:118] [.claude/skills/crons-e-tabuleiro/SKILL.md:11] [app/core/juizes.py:216] [.claude/skills/paradas-e-avais/SKILL.md:35]

## 05/12 13:02 · sessao da13fa1a63e0 · CATRACA-SEM-LINHA · construtor · origem=Code

Corrigi os três achados da c2d. Migrei o único leitor executável de `LINHAS_REGISTRADAS`, atualizei a descrição da catraca por nó de AST e restaurei a trilha RAMO2-B até `derivacoes_de_dia=74`. [Censo e alterações](/home/ronald/wt-codex-catraca-sem-linha-125659/app/r.md:4)

Antes da cura, `linha_anterior` deu `AttributeError` com rc 2 no adaptador em memória e rc bruto 1 no CLI isolado. Depois, o mutante registrou 2 ocorrências para o par `turnos_via_autoridade / porta_parear_turnos`. A catraca mediu 1 e falhou por asserção, com rc 1. [Resultados antes e depois](/home/ronald/wt-codex-catraca-sem-linha-125659/app/r.md:17)

Sem banco, a catraca passou **43 testes**, o recorte estrutural do feriado passou **49** e o E3 derrubou **9/9 mutantes**. Permanecem dois achados da base fora do escopo da c2d. `omite_dia_da_jornada` remove um argumento obrigatório e `c5_dia_sem_leitura_da_lavra` procura um trecho que já saiu do código. [Saídas e achados](/home/ronald/wt-codex-catraca-sem-linha-125659/app/r.md:27) [nao verificado]

A certificação pelo Code, a suíte inteira da c2d e o opus final ficam **[nao verificado]**. [Relato](/home/ronald/wt-codex-catraca-sem-linha-125659/app/r.md:1) · [Mensagem de commit preparada](/home/ronald/wt-codex-catraca-sem-linha-125659/app/msg_c2d.txt:1) [nao verificado]

## 05/12 12:59 · sessao 31dee5cf9432 · PAR-PELO-TURNO · censo · origem=Code

RESUMO: bloqueia 3 | proximo: registrar o dossie em destino gravavel e completar os anexos da prova | onde: app/docs/BACKLOG.md:2112  
leis lidas: V6, LEIS-MADRUGADA itens 1–2, L-025, L-032, L-073, L-084, L-085, L-092, L-095, L-097, L-099, L-111, L-117, L-123, L-128, LEI-AKITA, célula soberana, juiz único, escritor único, lâmpada 4a. [app/docs/PROMPTS.md:2852] [app/docs/RELATO.md:16984] [app/docs/LEIS.md:76] [CLAUDE.md:8] [.claude/skills/crons-e-tabuleiro/SKILL.md:11]

# PAR-PELO-TURNO · dossiê d1

A entrega segue nesta resposta. A cópia está em modo somente leitura e o `r.md` não foi gravado. Usei a árvore fornecida como a main de referência, conforme o pedido. A confirmação independente do hash pelo Git ficou [nao verificado].

Os outros dois bloqueios do dossiê são de evidência. Faltam a sequência individual dos **29 casos** e o resultado antes × depois na sombra. Falta também o manifesto integral dos **56 arquivos**. O anexo de produção nomeia 13 arquivos e a lista de conflitos acrescenta cinco arquivos de teste distintos. Isso permite identificar 18 caminhos da obra e fazer um cruzamento parcial. A lista integral dos negativos do laudo ficou [nao verificado]. O critério de pronto e a origem do delta estão registrados em `app/docs/BACKLOG.md:2112` e `app/docs/RELATO.md:969`.

## 1. Main viva e destino dos hunks

**O núcleo do V6 ainda falta.** A main calcula previsto + 4 h em um corpo comum. No fecho principal, o teto do dia ainda separa E aberta e S órfã. Sem as duas bordas válidas, esse ramo usa 26 h. A exceção L-084 devolve o fecho ao envelope quando as duas pontas estão longe dos marcos. O68b e O95 ainda leem o teto do dia e usam o limite do chamador sem DNA. O publicador C9 já existe e lê o carimbo da separação. O V6 muda esse fato de origem para **par fechado acima do teto do dia**, com 26 h como limite do fecho. [app/ponto/turnos.py:58] [app/ponto/turnos.py:1086] [app/ponto/turnos.py:1177] [app/ponto/turnos.py:1426] [app/ponto/services/teto_na_lista.py:68] [app/docs/PROMPTS.md:2852] [nao verificado]

**RAMO2 já mudou o terreno.** A herança entre pares no feriado e o dia da jornada publicado pelo motor estão registrados no pouso da HERANCA-VAO. O RAMO2-B já distingue a cauda trabalhada e noturna da base de HE nos ramos previstos pela L-097. A apuração por fatia já alimenta os dois vínculos na virada e preserva o contexto por período. O PDF já usa o espelho por `periodo_exato=True`, lê o mesmo resultado e aplica `folha_manda` na janela pedida. [app/docs/CORTES.md:657] [app/docs/RELATO.md:175] [app/docs/RELATO.md:20573] [app/docs/RELATO.md:938] [app/ponto/motor_calculo_v2.py:1903] [app/ponto/services/fechamento.py:345] [app/relatorios/pdf_espelho.py:238] [app/relatorios/pdf_espelho.py:322] [nao verificado]

Nas tabelas, `−N` identifica o início do hunk na base antiga. **I** significa que o efeito indicado já existe na cópia, **II** que ainda falta e **III** que a reaplicação encontra um contrato ou comportamento diferente na main. Em hunks mistos, os efeitos aparecem individualmente. A atribuição a uma obra é feita quando o registro identifica a origem.

### Hunks de `app/ponto/turnos.py`

| Hunk na base | Destino na main |
|---|---|
| −1, −40, −53 | **II.** Contrato de saída, campos `c9`, `data_saida`, `vinculo_id` e constante comum de 26 h. A main tem a tupla de seis campos e o número de 26 h no fecho principal. A saída passa a ter nova aridade no delta. [app/ponto/turnos.py:1] [app/ponto/turnos.py:43] [app/ponto/turnos.py:1434] |
| −162 | **II.** A main carimba a S separada. O delta carimba no turno fechado, valida as duas pontas e deduplica pela chave do par. [app/ponto/turnos.py:165] [app/ponto/turnos.py:183] |
| −245, −300 | **II.** O195 hoje consulta o relógio ancorado no início da véspera. Faltam a evidência dos marcos do dia civil, a segunda virada e o construtor de fecho com C9 pelo dia julgado. [app/ponto/turnos.py:216] [app/ponto/turnos.py:248] [app/ponto/turnos.py:312] |
| −382, −398, −446, −476, −488 | **II, com risco de escopo.** Levar o papel da ata e o limite do turno corrente à pré-passagem. O delta também altera o estado após uma S degenerada e o reconhecimento da prova de continuidade. Exigir equivalência do separador por classe antes de absorver essas mudanças. [app/ponto/turnos.py:385] [app/ponto/turnos.py:453] [app/ponto/turnos.py:1221] [app/docs/PROMPTS.md:2852] |
| −984, −1026, −1082, −1127, −1174 | **II.** O68b e O95 passam pelo mesmo fecho e emitem C9 quando houver DNA. Preservar as guardas de posição, próxima entrada, fato posterior e par degenerado. O fallback de `cont_max_s` sem DNA continua relevante nesses dois caminhos. [app/ponto/turnos.py:1029] [app/ponto/turnos.py:1086] [app/ponto/turnos.py:1106] [app/ponto/turnos.py:1177] |
| −1218, −1282, −1300, −1350, −1368, −1392, −1405 | **II.** Injetar papel da ata na pré-passagem, reavaliar a véspera no pós-fecho, transportar a recusa de absorção e impedir que uma marca além da janela seja agregada ao turno aberto. A main ainda tem as guardas originais e a precedência da ata no laço principal. [app/ponto/turnos.py:1221] [app/ponto/turnos.py:1282] [app/ponto/turnos.py:1300] [app/ponto/turnos.py:1350] [app/ponto/turnos.py:1368] [app/ponto/turnos.py:1392] [app/ponto/turnos.py:1405] |
| −1417, −1469, −1484, −1498 | **II.** Retirar o previsto + 4 h do corte principal, manter o corte de 26 h, levar o limite à inferência de pausa e usar o mesmo fecho nos três caminhos. A L-084 continua a ser publicada pelo motor. [app/ponto/turnos.py:1426] [app/ponto/turnos.py:1469] [app/ponto/turnos.py:1484] [app/ponto/turnos.py:1498] [app/ponto/motor_calculo_v2.py:1807] | [nao verificado]
| −1831, −1844, −1888, −1903 | **I parcial, II e III.** A casca avulsa já aceita `ate` inclusivo, usa o corte também na última batida e respeita o corte na reapresentação. O lote já usa `batidas_apuraveis` e reaproveita células para DNA. Faltam a carga comum e a extensão da geometria para a segunda virada. Reescrever sobre a casca atual e manter a distinção entre o pad geométrico e o pad já centralizado da apuração. [app/ponto/turnos.py:1834] [app/ponto/turnos.py:1850] [app/ponto/turnos.py:1868] [app/ponto/turnos.py:1904] [app/ponto/turnos.py:1923] [app/ponto/turnos.py:3100] [app/ponto/turnos.py:3123] [app/ponto/janelas.py:10] |
| −1968, −1982, −2002 | **II e III de integração.** Faltam contexto fora da janela, consumo por PK entre segmentos e publicação de `vinculo_id`. O corpo atual é compartilhado também por `carga_pergunta_viva`, e a folha já monta os juízos dos dois vínculos nas viradas. A prioridade inversa do delta precisa provar que o vínculo seguinte deixa a ponta da jornada anterior disponível e que cada PK tem um único papel. [app/ponto/turnos.py:1931] [app/ponto/turnos.py:2005] [app/chamados/services/carga_pergunta_viva.py:165] [app/ponto/services/fechamento.py:345] |
| −2239, −2253, −2317 | **II.** Falta corte inclusivo no `turno_aberto_de`. Conservar o corte da consulta histórica já aceito pelo miolo e usar a porta de apuráveis ao mexer na carga. O RELATO registra a mesma troca de universo em voo na UI-RESCISAO. [app/ponto/turnos.py:2242] [app/ponto/turnos.py:2256] [app/ponto/turnos.py:2320] [app/docs/RELATO.md:856] |
| −2968, −2989, −3019, −3031 | **II e III de contrato.** Faltam carga julgada com mapa por PK, recorte do documento e consulta pontual pelo juiz em uma mesma geometria. A main usa positivamente `turnos=` como alimentação e atribui contexto por dia local. O delta descarta `turnos=`. Preservar a alimentação e provar estabilidade por PK entre janelas antes de mudar o alcance publicado. [app/ponto/turnos.py:2971] [app/ponto/turnos.py:2997] [app/ponto/turnos.py:3014] [app/ponto/turnos.py:3034] | [nao verificado]
| −3063, −3073, −3109, −3123, −3135 | **I parcial, II e III.** O lote já tem carga destacada, cache de turnos, carga de DNA e projeção por PK. Faltam contexto e reutilização integral pelo motor. Preservar `_carregar_batidas`, o ponto acompanhado pelo tripwire atual, e provar equivalência lote × avulso na borda local de 23h30. [app/ponto/turnos.py:3066] [app/ponto/turnos.py:3100] [app/ponto/turnos.py:3112] [app/ponto/turnos.py:3137] [app/ponto/tests/test_tripwire_b5j_universo_de_apuracao.py:195] [app/docs/RELATO.md:19803] |

### Hunks dos demais arquivos de produção

| Arquivo e hunks na base | Destino na main |
|---|---|
| `app/api/views.py` −2022 | **I parcial, II.** O GET já data por `_ddb_j`. Falta selecionar E realmente aberta pelo turno julgado até o instante do ato. Hoje usa a diferença de quantidades E/S por dia. A API do espelho já lê `espelho_do_colab`. [app/api/views.py:1349] [app/api/views.py:2017] |
| `app/colaboradores/services/calendario.py` −599 | **II e III de assinatura.** `_carga` já existe, mas `autoridade_do_periodo` recebe `competencia=` e ainda não recebe `carga=`. Reusar a carga compatível na janela do calendário e preservar o teto de 55 consultas registrado para a volta anterior. [app/colaboradores/services/calendario.py:347] [app/colaboradores/services/calendario.py:708] [app/ponto/services/espelho.py:968] [app/docs/RELATO.md:19798] |
| `app/escala/services/cadastro_realidade.py` −97, −435, −458, −1033, −1051 | **II.** Os dois primeiros hunks mudam a descrição da C9. Os três seguintes propagam a causa da C12 e retiram a C9 coberta por `l084_do_dia` **depois** de `um_dono_por_dia`. A main já chama esse juiz, sem a supressão posterior. [app/escala/services/cadastro_realidade.py:105] [app/escala/services/cadastro_realidade.py:430] [app/escala/services/cadastro_realidade.py:446] [app/escala/services/cadastro_realidade.py:1028] [app/escala/services/cadastro_realidade.py:1045] [app/docs/RELATO.md:19759] |
| `app/escala/servico_jornada.py` −208, −355 | **II.** O guarda já lê o par do juiz, mas depende da escala do dia consultado e só reconhece início ou início + 1. Falta ler o vínculo do turno e a data efetiva da S para cobrir a segunda virada. Conservar o vínculo alimentado para os demais guardas da classificação. [app/escala/servico_jornada.py:220] [app/escala/servico_jornada.py:249] [app/escala/servico_jornada.py:362] |
| `app/escala/utils.py` −1319, −1527, −1623, −1931, −2135, −2374, −2388 | **II.** Falta propagar a geometria julgada do ato pelas três portas e aplicar o mesmo instante à âncora. A main consulta os turnos antes do alinhamento e consulta de novo após montar a ata em memória. O hunk −1931 substitui esse último insumo quando recebe `turnos=`. Provar que a prova por lâmpadas e sobras continua a mesma nesse caminho e que o ramo sem alimentação permanece coberto. [app/escala/utils.py:1322] [app/escala/utils.py:1527] [app/escala/utils.py:1627] [app/escala/utils.py:1931] [app/escala/utils.py:1952] [app/escala/utils.py:2138] [app/escala/utils.py:2377] |
| `app/folha/porta_export.py` −39, −63, −74 | **III.** O comparador ainda pede `fim + 1` e já atribui os períodos via `_dia_de` e `dia_da_jornada`. O pad da fonte agora é centralizado e o RAMO2 alterou o contrato de virada. Recompor a chamada e a explicação somente com prova de paridade contra a competência, incluindo a saída da segunda virada. [app/folha/porta_export.py:43] [app/folha/porta_export.py:77] [app/folha/porta_export.py:108] [app/ponto/janelas.py:10] [app/docs/RELATO.md:16993] |
| `app/ponto/management/commands/lavrar_teto_do_dia.py` −1, −17 | **II.** Atualizar descrição e ajuda após mudar o fato produtor. O comando já mede e lavra pela porta existente, com escrita condicionada a `--apply`. [app/ponto/management/commands/lavrar_teto_do_dia.py:22] [app/ponto/management/commands/lavrar_teto_do_dia.py:26] |
| `app/ponto/services/teto_na_lista.py` −1, −37, −97 | **II.** Atualizar contrato e rótulo do fato lavrado. A leitura do carimbo e do dono, a janela de três competências e o snapshot idempotente já existem. O campo `causa` vem da C12 na lista, pelo publicador do motor. [app/ponto/services/teto_na_lista.py:28] [app/ponto/services/teto_na_lista.py:39] [app/ponto/services/teto_na_lista.py:68] [app/ponto/services/teto_na_lista.py:100] [app/ponto/services/teto_na_lista.py:110] [app/escala/services/cadastro_realidade.py:446] |
| `app/ponto/services/espelho.py` −5, −48, −74, −81 | **I e III.** RAMO2 já recorta `somar_periodos(resultado, dentro=...)` pelo mapa obrigatório do resultado. Preservar a assinatura e sua garantia, inclusive diante da alternativa permissiva proposta pelo delta. A movimentação do import de `timezone` precisa seguir os usos da main. [app/ponto/services/espelho.py:50] [app/ponto/services/espelho.py:84] [app/ponto/services/espelho.py:436] [app/ponto/tests/test_espelho_tela_le_o_juiz_do_dia.py:235] |
| `app/ponto/services/espelho.py` −304, −378, −386, −417, −432, −461, −478, −503, −586, −622, −664, −896 | **I parcial, II e III.** Dias dos períodos, cards e contagem já leem o dia do motor. Ainda há consultas separadas do mapa e dos turnos, e `_houve_trabalho` pode ler a lista que desenha a linha. Faltam compartilhar a geometria do ato e separar a alimentação de apuração da de exibição. Conservar as pontas publicadas pelo RAMO2-B. A guarda proposta por `HH:MM` global precisa de RED com dois dias de mesmo horário. [app/ponto/services/espelho.py:420] [app/ponto/services/espelho.py:442] [app/ponto/services/espelho.py:465] [app/ponto/services/espelho.py:548] [app/ponto/services/espelho.py:584] [app/ponto/services/espelho.py:667] [app/ponto/services/espelho.py:855] [app/relatorios/pdf_espelho.py:268] |
| `app/ponto/services/espelho.py` −966, −1004, −1015, −1027, −1082, −1180, −1197, −1224 | **I parcial, II e III.** `Autoridade` já traz `previstas`, `efeitos`, células, escalas e contexto de FT. A janela de apuração já vem de `ponto/janelas.py`. Faltam a alimentação `ate`/`carga` e os turnos/mapa compartilhados. Recompor preservando `competencia`, a carga de bordas da geometria e o contexto de FT. [app/ponto/services/espelho.py:908] [app/ponto/services/espelho.py:968] [app/ponto/services/espelho.py:1017] [app/ponto/services/espelho.py:1161] [app/ponto/services/espelho.py:1192] |
| `app/ponto/services/espelho.py` −1258, −1295, −1316 | **I parcial, II e III.** A main já tem `periodo_exato`, devolve a autoridade e delega ao cartão a aplicação da folha nesse ramo. Encaixar ali os insumos julgados e o instante do ato. `janela_exata` repetiria a opção já existente. [app/ponto/services/espelho.py:1197] [app/ponto/services/espelho.py:1233] [app/ponto/services/espelho.py:1270] [app/ponto/services/espelho.py:1292] |
| `app/ponto/services/fechamento.py` −149, −220, −256 | **III.** A main já tem o contrato de geometria de virada do RAMO2. O dia local ainda delimita a carga e a fatia, e a apuração publica o dia da jornada. Integrar a seleção por PK preservando `competencia`, os dois vínculos julgados na virada e a composição de `dia_da_jornada`. [app/ponto/services/fechamento.py:123] [app/ponto/services/fechamento.py:166] [app/ponto/services/fechamento.py:249] [app/ponto/services/fechamento.py:345] [app/ponto/services/fechamento.py:390] |
| `app/ponto/services/fechamento.py` −601, −608, −623, −641, −676, −772, −823 | **I parcial, II e III.** A porta de apuráveis, o pad da apuração e a releitura dos órfãos já existem. Faltam a carga seletiva das pontas fechadas além do pad e o `sem_movimento` medido pelo dia julgado dentro da competência. Manter a releitura com instâncias novas para órfãos e a montagem atual de feriados/células do lote. [app/ponto/janelas.py:10] [app/ponto/services/fechamento.py:742] [app/ponto/services/fechamento.py:778] [app/ponto/services/fechamento.py:787] [app/ponto/services/fechamento.py:901] [app/ponto/services/fechamento.py:959] [app/docs/RELATO.md:16986] |
| `app/relatorios/cartao_pela_celula.py` −293, −395 | **II e III de assinatura.** O relógio `agora` já é obrigatório. Falta o teto inclusivo da consulta de turno vivo ou a alimentação do turno já julgado. Preservar a obrigatoriedade do relógio e a aplicação por `folha_manda`. [app/relatorios/cartao_pela_celula.py:298] [app/relatorios/cartao_pela_celula.py:326] [app/relatorios/cartao_pela_celula.py:397] |
| `app/relatorios/pdf_espelho.py` −171, −239, −256 | **I em grande parte, II e III no restante.** O motor próprio já saiu e a janela vazia já é tratada. A main preserva filtro de anomalias, vínculo do fim, campos de folha e o dia do motor nos abertos. Faltam reusar grade, turno e corte julgados pelo espelho e eliminar as consultas/contagens residuais que a prova permitir. Reescrever esse trecho pequeno sobre o PDF atual. [app/relatorios/pdf_espelho.py:187] [app/relatorios/pdf_espelho.py:231] [app/relatorios/pdf_espelho.py:238] [app/relatorios/pdf_espelho.py:247] [app/relatorios/pdf_espelho.py:270] [app/relatorios/pdf_espelho.py:279] [app/relatorios/pdf_espelho.py:313] [app/relatorios/pdf_espelho.py:335] |

A cópia ainda contém `LINHAS_REGISTRADAS`. O efeito da **CATRACA-SEM-LINHA** consta como trabalho de outra árvore. A recomposição usa a forma que estiver na main de destino e mede o resultado de novo. [app/core/tests/test_medida_turno_do_par.py:252] [app/core/tests/test_medida_turno_do_par.py:576] [app/docs/BACKLOG.md:2454] [app/docs/RELATO.md:914] [app/docs/RELATO.md:975]

## 2. Censo de escritores e leitores

Censo por AST de chamadas diretas em Python de produção sob `app/`, incluindo comandos, resolvendo imports locais, relativos e nomes com `as`. Cada ponto de chamada conta uma vez. Os totais abaixo cobrem referência estática direta nos símbolos indicados. Despacho dinâmico geral [nao verificado].

**`parear_turnos` — 13 chamadas em 11 arquivos.**

| Chamador | Sítio |
|---|---|
| Partição da fila | `app/chamados/services/fila_por_causa.py:197` |
| Meio período e semana do posto | `app/escala/services/meio_periodo.py:168`, `app/escala/services/semana_do_posto.py:120` |
| Reconciliação e motor | `app/ponto/management/commands/reconciliar_fantasmas.py:99`, `app/ponto/motor_calculo_v2.py:551` |
| Diagnóstico, lastro, piso e triagem | `app/ponto/services/diagnostico_escala.py:142`, `app/ponto/services/lastro.py:268`, `app/ponto/services/piso_intervalo.py:48`, `app/ponto/services/triagem_batida.py:178` (`_pt`, import em `:137`) |
| Geometria de lista, de colaborador e de turno vivo | `app/ponto/turnos.py:1535`, `app/ponto/turnos.py:2005`, `app/ponto/turnos.py:2315` |
| Bloqueio por turno órfão | `app/ponto/utils_turno_orfao.py:31` |

**Teto — 5 chamadas, incluindo a delegação.** `_teto_da_jornada` tem 2 chamadas, o adaptador e o fecho principal. `_teto_s_da_jornada` tem 3, O195, O68b e O95. O leitor direto de `pares_separados_pelo_teto` é 1, `teto_na_lista.medir`. [app/ponto/turnos.py:63] [app/ponto/turnos.py:1434] [app/ponto/turnos.py:230] [app/ponto/turnos.py:1086] [app/ponto/turnos.py:1177] [app/ponto/services/teto_na_lista.py:68]

| Saída ou estado | Escritor e leitores |
|---|---|
| Batida, geometria e C9 | A batida tem 1 porta de escrita, `registrar_batida`. O juiz escreve a geometria em memória. A C9 tem 1 caminho de lavra, comando → `teto_na_lista.lavrar` → `MetricaSnapshot`. A lista admin lê `ultimo_lavrado`, formata e arbitra o dono. [app/ponto/registro_batida.py:118] [app/ponto/turnos.py:312] [app/ponto/management/commands/lavrar_teto_do_dia.py:34] [app/ponto/services/teto_na_lista.py:110] [app/escala/services/cadastro_realidade.py:430] [app/escala/services/cadastro_realidade.py:1045] [app/escala/views.py:528] |
| Tela e derivados do espelho | **13 chamadas** a `espelho_do_colab`. Admin e app em `app/ponto/views.py:162` e `app/api/views.py:1349`. Ficha e portão em `app/colaboradores/services/ficha.py:201` e `app/folha/porta_export.py:537`. PDF em `app/relatorios/pdf_espelho.py:238`. Demais em `app/ponto/management/commands/e6_oraculo.py:169`, `app/ponto/management/commands/e6_oraculo.py:316`, `app/ponto/management/commands/e6_piso_autopsia.py:65`, `app/ponto/services/cxr_na_lista.py:78`, `app/ponto/services/he_pendente_lavrado.py:84`, `app/relatorios/management/commands/diff_pdf_x_espelho.py:76`, `app/relatorios/management/commands/pdf_x_espelho_divergentes.py:92`, `a

[truncado em 20000 de 43082 caracteres]

## 05/12 12:51 · sessao cec81df9a637 · RAZAO-DA-SOBRA · construtor · origem=Code

RESUMO: achado 1 | proximo: Code rodar a suite com Django e conferir os REDs antes do opus | onde: app/requirements.txt:13  
leis lidas: LEI-AKITA e zonas invioláveis `CLAUDE.md:8`, `CLAUDE.md:118`, L-126 `app/docs/LEIS.md:147`, RED-CERTO `.claude/skills/codex-e-agentes/SKILL.md:21`, CATRACA-SEM-LINHA `app/docs/BACKLOG.md:2454`, RAZAO-DA-SOBRA `app/docs/CORTES.md:658`.

Os sete arquivos foram recompostos. A varredura de `app/` e `bin/` encontrou zero marcadores de conflito. A mensagem de commit está em [msg_c25.txt](/home/ronald/wt-codex-razao-da-sobra-124016/app/msg_c25.txt:1). [nao verificado]

| Arquivo | União |
|---|---|
| `backfill_fio_morto_e4b.py` | E4C-F8 mantém a guarda do apply e a recusa por troca de empresa. Com dia executável, apply e DRY adquirem Empresa antes de C. A medição dos callbacks recebe colaborador e competência. `app/chamados/management/commands/backfill_fio_morto_e4b.py:470`, `:499`, `:547` |
| `calendario.py` | RESOLVER-F1 usa o mesmo `agora` da apuração. TELA-LINK mantém os filtros de volta. A marca de sobra usa o PK da batida, e o riscado de HE lê o recorte do RAMO2-B por data completa. `app/colaboradores/services/calendario.py:602`, `:690`, `:739`, `:948` |
| `espelho.py` | A mesma apuração alimenta os dias em aberto e os recortes de HE. A linha do espelho conserva a identidade da sobra e consulta o recorte publicado pelo motor. `app/ponto/services/espelho.py:375`, `:700`, `:734` |
| `e3_lu3_apoio.py` | O dublê expõe a grade da carga e as funções de recorte de HE. A prova LU3 confere a chamada com o instante recebido. `app/chamados/tests/e3_lu3_apoio.py:121`, `app/chamados/tests/test_e3_degrau_dono_e_porta.py:779` |
| `test_e4b_classe_e_memoria.py` | O dublê expõe a empresa do colaborador, registra as travas e aceita o contexto da medição dos callbacks. `app/chamados/tests/test_e4b_classe_e_memoria.py:638`, `:646`, `:694` |
| `test_e4c_f5_duble_conforme.py` | Executei `_contar_asserts` sobre os arquivos completos. O registro mediu **87** para `test_e4_backfill_porta_c3` e **72** para `test_e4b_c4v7_memoria`. `app/chamados/tests/test_e4c_f5_duble_conforme.py:29`, `:36` |
| `test_medida_turno_do_par.py` | Executei `censo()` na árvore resolvida e `censo_fontes()` sobre `e701f81e7`. Em 791 arquivos na c25, medi **9 pareadores e 74 derivações**, com **9 e 134 ocorrências**. As contagens por identidade são iguais às da CATRACA, com o mesmo selo por função e critério. `app/core/medida_turno_do_par.py:447`, `app/core/tests/test_medida_turno_do_par.py:115`, `:251`, `:578` |

**RED-CERTO**

- **Calendário.** Removi em memória a publicação de `recortes_he`, preservando a apuração e os dias em aberto. O caso com 15 minutos de recorte falhou porque a saída perdeu o riscado. O caso com zero minutos passou. Com a união, ambos passaram e a autoridade foi chamada uma vez. `app/ponto/services/espelho.py:390`, `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:50`
- **DRY.** Restaurei em memória a condição `o['aplicar'] and executaveis` na trava de Empresa. A asserção falhou porque C foi adquirido primeiro. Com a união, o teste observou Empresa antes de C e confirmou o descarte dos callbacks do DRY. `app/chamados/management/commands/backfill_fio_morto_e4b.py:470`, `app/chamados/tests/test_e4b_c4v7_memoria.py:328`

**Execução.** A rodada ampla contabilizou **510 entradas, 0 falhas de asserção e 73 erros** de importação ou resolução de módulos no ambiente sem Django. Os **43 testes da catraca** passaram com `unittest.TestCase` como adaptador em memória. Da suíte dependente de Django, **nao rodei** o contrato completo do dublê F5, os casos de renderização e os testes ORM. Produção e banco ficam [nao verificado]. `app/requirements.txt:13`, `app/core/tests/test_medida_turno_do_par.py:34`, `app/chamados/tests/test_e4c_f5_duble_conforme.py:8`, `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:679`, `app/chamados/tests/test_e4b_c4_orm.py:1`

## 05/12 12:50 · sessao 056ec45f189c · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: Code rodar a suite Django e os REDs, depois opus verificar | onde: app/chamados/tests/test_e4c_f5_duble_conforme.py:8  
leis lidas: LEI-AKITA `CLAUDE.md:8`, zonas invioláveis `CLAUDE.md:118`, L-025 `app/docs/LEIS.md:76`, L-085 `app/docs/LEIS.md:117`, L-123 `app/docs/LEIS.md:144`, L-126 `app/docs/LEIS.md:147`, RED-CERTO `app/docs/PROMPTS.md:3225`, CATRACA-SEM-LINHA `app/docs/PROMPTS.md:3519`.

### União f29

- Resolvi os cinco conflitos e a busca retornou zero marcadores em `app/` e `bin/`. A mensagem está em [msg_f29.txt](/home/ronald/wt-codex-dia-da-batida-juiz-unico-124016/app/msg_f29.txt:1). O HEAD segue em `e2dcaf6ba`. `app/msg_f29.txt:4`
- O dublê C6 conserva a conexão fora de `atomic`, aceita `using` e usa a interface pública de turnos. A testemunha conserva o `pk` da auditoria e inclui um turno D+1 para provar o recorte. O selo F5 mediu **143 asserts** no módulo, incluindo o assert do RESOLVER-F1 e os quatro da borda do relógio da DIA. `app/chamados/tests/e3_c8b_apoio.py:76` `app/chamados/tests/e3_c8b_apoio.py:156` `app/chamados/tests/test_e3_c8b_sem_banco.py:445` `app/chamados/tests/test_e4c_f5_duble_conforme.py:21` `app/chamados/tests/test_e3_degrau_dono_e_porta.py:778`
- Nos signals, o cartório conserva a véspera de cada dia devolvido pelo juiz. A prévia E4C-F8 passa o instante de plantio à janela compartilhada, que usa `data_local` para manter as bordas da guarda. Removi do selo de projeções a entrada obsoleta de `_p.entrada.date()` que o RAMO2 já havia retirado do leitor. `app/ponto/signals.py:120` `app/ponto/signals.py:132` `app/chamados/management/commands/backfill_fio_morto_e4b.py:186` `app/ponto/tests/test_contract_no_batida_date.py:286` `app/folha/porta_export.py:187`
- Rodei `core.medida_turno_do_par.censo('.')` em `app/`. Em **790 arquivos**, a função mediu **9 pareadores**, **71 derivações** e **131 ocorrências de derivação**, ante **9**, **74** e **134** na base CATRACA. Critérios **A1=6, A2=15, B1=68, B2=190**. O selo mantém a igualdade da contagem por função e padrão. `app/core/medida_turno_do_par.py:447` `app/core/tests/test_medida_turno_do_par.py:20` `app/core/tests/test_medida_turno_do_par.py:260` `app/core/tests/test_medida_turno_do_par.py:580`

### Testes e RED [nao verificado]

- Passaram **78 testes do recorte sem banco**, incluindo os **28 do C6**, **45 de eventos** e **41 do backfill**. Passaram também **42 testes da catraca** pelo executor em memória, **17 selos AST** com `unittest` e as duas verificações AST do selo F5. `app/chamados/tests/test_e3_c8b_sem_banco.py:60` `app/ponto/tests/test_juiz_unico_eventos.py:86` `app/chamados/tests/test_e4_backfill_porta_c3.py:731` `app/ponto/tests/juiz_unico_eventos_mutantes.py:324` `app/ponto/tests/test_contract_no_batida_date.py:527` `app/chamados/tests/test_e4c_f5_duble_conforme.py:85`
- Mutantes observados em memória: retirar o recorte do C6 inclui D+1, retirar o cache faz três cargas onde se espera uma, e reduzir o evento a um dia por PK perde a competência de outubro. Na prévia F8, usar a data UTC em cada ponta quebra a asserção correspondente. Usar `instante.date()` direto quebra a prova de que a prévia chamou `data_local`. `app/chamados/tests/test_e3_c8b_sem_banco.py:452` `app/ponto/tests/test_juiz_unico_eventos.py:727` `app/ponto/tests/test_juiz_unico_eventos.py:328` `app/chamados/tests/e4c_f8_porta_mutantes.py:12` `app/chamados/tests/test_e4_backfill_porta_c3.py:731`
- **Não rodei a suíte Django completa.** O ambiente não fornece `django.test` nem os módulos Django exigidos pelos cenários de ORM. Isso inclui o contrato do dublê contra os modelos reais e o caso de falha SQL na exclusão. `app/requirements.txt:13` `app/chamados/tests/test_e4c_f5_duble_conforme.py:8` `app/ponto/tests/test_juiz_unico_eventos.py:453`

Este é o conteúdo do `r.md`. A gravação pelo wrapper no caminho externo está [nao verificado]. `bin/codex_pergunta.sh:97`

## 05/12 12:43 · sessao 3af943f70207 · OS6-BOTAO-DO-DIA · construtor · origem=Code

RESUMO: achado | proximo: Code rodar o recorte com Django e encaminhar os REDs ao opus | onde: app/chamados/tests/test_e3_degrau_dono_e_porta.py:281  
leis lidas: LEI-AKITA e zonas invioláveis (`CLAUDE.md:8`, `CLAUDE.md:118`), RED-CERTO (`CLAUDE.md:225`), L-126 (`app/docs/LEIS.md:147`), leis de UI (`app/docs/LEIS-UI.md:24`, `app/docs/LEIS-UI.md:41`) e Parallel Change / Expand-Contract (`app/docs/GLOSSARIO.md:19`).

**União c12**

- `portas_retencao.py` usa a publicação de endereços do C19 e conserva o campo `tela` introduzido pela main. O Retrato usa esse campo para preservar a origem tanto no chamado individual quanto no cartão da data. `app/folha/portas_retencao.py:332`, `app/chamados/services/tarefa_do_dia.py:1160`, `app/templates/folha/_retrato_o_que_fazer.html:72`.
- `retrato_folha.py` mantém a leitura dos destinos lavrados e dos estados por data no caminho compartilhado pela gaveta e pela sonda. `app/folha/retrato_folha.py:1015`, `app/colaboradores/views.py:1047`, `app/folha/management/commands/sondar_botoes_do_retrato.py:69`.
- `painel_gestao.html` combina `_abrir_volta`, `f_colab` e `foco` da main com `chamado_id`, `pergunta_id` e o endereço publicado pela obra. O GET do modal leva o envelope de `next_para`. `app/templates/chamados/painel_gestao.html:21`, `app/templates/chamados/painel_gestao.html:459`, `app/templates/chamados/painel_gestao.html:541`.
- `modal_fio.html` mantém o detalhe de `invalida` do RESOLVER-F1. A guarda compartilhada aplica a mesma recusa ao formulário e ao botão do dia. `app/templates/chamados/partials/modal_fio.html:242`, `app/templates/chamados/partials/modal_fio.html:285`, `app/chamados/services/fio.py:383`, `app/chamados/services/fio.py:444`.

A varredura de `app/` e `bin/` encontrou **zero marcadores de conflito**. A [mensagem de commit](/home/ronald/wt-codex-os6-botao-do-dia-123246/app/msg_c12.txt:1) está pronta. O relatório segue no corpo da resposta para promoção pelo wrapper. `bin/codex_pergunta.sh:1078`, `bin/codex_pergunta.sh:1097`.

**Catraca e testes** [nao verificado]

- Medi a árvore resolvida com `core.medida_turno_do_par.censo('.')`, a mesma função do selo. Em **790 arquivos**, ela retornou **9 pareadores, 74 derivações de dia, A1=6 e B1=71**. As 47 entradas da composição, as identidades e as linhas coincidiram com o registro. Os três selos da catraca passaram. `app/core/medida_turno_do_par.py:446`, `app/core/tests/test_medida_turno_do_par.py:115`, `app/core/tests/test_medida_turno_do_par.py:519`, `app/core/tests/test_medida_turno_do_par.py:559`.
- Folha OS6 teve **104 aprovações e 4 pulos**. O recorte Ponto OS6, relógio OS6 e RESOLVER-F1 teve **30 aprovações**. Passaram também cinco selos de navegação e os 51 testes de E4B em memória. `app/folha/tests/test_os6_botao_do_dia_c6.py:258`, `app/ponto/tests/test_os6_ordem_trava_he_memoria.py:15`, `app/chamados/tests/test_os6_relogio_memoria.py:193`, `app/chamados/tests/test_resolver_f1_c12_sem_banco.py:13`, `app/core/tests/test_selo_volta_ao_contexto.py:382`, `app/chamados/tests/test_e4b_classe_e_memoria.py:1`.
- No recorte amplo de Chamados, **279 dos 282 testes carregados passaram**. Os três erros foram de importação de `django.utils` ou `django.db`. **Nao rodei** os casos dependentes de Django, ORM ou `freezegun` que ficaram fora do recorte, nem a renderização integrada do Retrato. O teste JavaScript pulado por falta de Node foi exercitado em V8 com DOM simulado. `app/chamados/tests/test_e3_degrau_dono_e_porta.py:281`, `app/chamados/tests/test_e3_r3_c7_sem_banco.py:175`, `app/chamados/tests/test_e3_tarefa_admin_sem_banco.py:158`, `app/core/tests/test_selo_volta_ao_contexto.py:457`, `app/folha/tests/test_os6_botao_do_dia_c6.py:201`, `app/requirements.txt:13`.

**RED e mutantes em memória**

- Retirar `invalida` da guarda voltou a oferecer **Validar no fio** para a pergunta inválida. `app/chamados/services/fio.py:383`, `app/folha/tests/test_os6_botao_do_dia_c4.py:72`.
- Retirar `tela` do formatador fez o link perder a identificação de chamado. Retirar `central_chamados` da condição do template fez o selo rejeitar a perda da volta do cartão. `app/chamados/services/tarefa_do_dia.py:1160`, `app/templates/folha/_retrato_o_que_fazer.html:72`, `app/core/tests/test_selo_volta_ao_contexto.py:382`.
- Retirar `f_colab` da tag suprimiu o endereço do modal na entrada legada. No JavaScript, retirar o filtro impediu a abertura, retirar `foco` perdeu o destaque e retirar a consulta de volta fez o GET perder o envelope. `app/chamados/templatetags/chamados_tags.py:25`, `app/templates/chamados/painel_gestao.html:459`, `app/templates/chamados/painel_gestao.html:541`, `app/folha/tests/test_os6_botao_do_dia_c2.py:319`, `app/folha/tests/test_os6_botao_do_dia_c6.py:270`.

## 05/12 12:36 · sessao da94305d7907 · E4B-SCA-25-COBRANCA-INDEVIDA · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: Code rodar os testes ORM e certificar o RED-CERTO, depois opus verificador | onde: app/ponto/tests/test_e4b_c12_conversa.py:6  
leis lidas: CLAUDE.md:8, CLAUDE.md:22, CLAUDE.md:29, CLAUDE.md:118, CLAUDE.md:224, CLAUDE.md:239, app/docs/LEIS.md:147, app/docs/GLOSSARIO.md:11

- **União.** Mantive a catraca da main por quantidade de ocorrências para cada par `(função, critério)` e a classificação da obra de `impedimento_csf` em `B2_menos_B1`. Os deslocamentos de linha do anexo foram conferidos na árvore recomposta. `_plantio_na_hora_do_slot` agora mede na linha 278. A varredura de `app/` e `bin/` encontrou zero marcadores de conflito. `app/core/tests/test_medida_turno_do_par.py:251`, `app/core/tests/test_medida_turno_do_par.py:455`, `app/core/tests/test_medida_turno_do_par.py:578`, `app/chamados/juizes.py:278`
- **Medição.** Rodei `censo(app/)`, a mesma função que o selo chama, em 789 arquivos. O resultado foi **9 pareadores e 74 derivações de dia**, com A1=6, A2=15, B1=71, B2=193 e 3 sítios nomeados. Totais, composição, identidades, contagens por par e classificação conferiram com o registro. `app/core/medida_turno_do_par.py:425`, `app/core/medida_turno_do_par.py:447`, `app/core/tests/test_medida_turno_do_par.py:115`, `app/core/tests/test_medida_turno_do_par.py:508`, `app/core/tests/test_medida_turno_do_par.py:564`
- **Testes.** Passaram 41 testes E4B sem banco e 43 testes da catraca pelo procedimento em memória descrito no selo. **nao rodei** os casos ORM de `test_e4b_c12_conversa.py`: a importação parou em `ModuleNotFoundError: No module named 'django.contrib'`, antes de acessar o banco. `app/ponto/tests/test_e4b_c5_sem_banco.py:98`, `app/ponto/tests/test_e4b_c12e_conversa_sem_banco.py:12`, `app/core/tests/test_medida_turno_do_par.py:28`, `app/ponto/tests/test_e4b_c12_conversa.py:6`

**RED observado em memória**

- No detector, trocar `dia_do_fato(..., fortes=True)` por `data_ref` fez a cobrança com marco pendente passar de `('em_analise', 0)` para `('resolvido', 1)`. `app/ponto/management/commands/detectar_ausencias.py:407`, `app/ponto/tests/test_e4b_c5_sem_banco.py:741`
- No cartório, trocar o dia forte pela leitura exclusiva de `contexto_json['data_turno']` deixou `aberto` o chamado cujo dia vinha só da FK. O teste esperava `resolvido`. `app/ponto/services/cartorio.py:150`, `app/ponto/tests/test_e4b_c5_sem_banco.py:971`, `app/ponto/tests/test_e4b_c5_sem_banco.py:985`
- Na catraca, retirar `impedimento_csf` de `CLASSIFICAR` fez a publicação divergir do censo real. `app/core/tests/test_medida_turno_do_par.py:455`, `app/core/tests/test_medida_turno_do_par.py:647`

Mensagem de commit em [app/msg_c18.txt](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-123246/app/msg_c18.txt:1). [nao verificado]

## 05/12 12:36 · sessao ccec6d8ce330 · UI-RESCISAO · construtor · origem=Code

RESUMO: achado 1 | proximo: Code roda a inteira c1u e certifica o RED-CERTO | onde: app/core/tests/test_medida_turno_do_par.py:252  
leis lidas: CLAUDE.md:8 (LEI-AKITA), CLAUDE.md:118 (zonas invioláveis), CLAUDE.md:239 (cláusula pétrea), app/docs/LEIS.md:77 (L-026), app/docs/LEIS.md:144 (L-123), app/docs/LEIS.md:147 (L-126).

- **União.** Mantive a contagem por `(função, padrão)` da CATRACA-SEM-LINHA e incorporei a composição com `batidas_apuraveis` e a classificação da UI-RESCISAO. A varredura de `app/` e `bin/` encontrou zero marcadores de conflito. `app/core/tests/test_medida_turno_do_par.py:155`, `:252`, `:336`.
- **Medição.** Rodei `core.medida_turno_do_par.censo('.')` em `app/`. Em 791 arquivos, a função retornou **9 pareadores, 74 derivações de dia, A1=6, A2=15, B1=71, B2=186**, 3 sítios nomeados e 48 funções na composição. Agrupando as ocorrências da AST por `(função, padrão)`, foram 9 no contador de pareadores e 134 no de derivações. `extrato_parcial` tem três ocorrências B1, nas linhas 554, 554 e 662. `app/core/medida_turno_do_par.py:447`, `app/core/tests/test_medida_turno_do_par.py:115`, `:331`, `:558`, `app/relatorios/views.py:554`, `:662`.
- **Testes.** Passaram os 43 testes da catraca com o roteiro em memória do próprio selo e os 3 de `test_rescisao_periodo.py`. Não rodei `test_rescisao_modulo_proprio.py`: a tentativa parou na importação porque o ambiente não fornece `django.test`. Inteira c1u e RED sobre a base histórica [nao verificado]. `app/core/tests/test_medida_turno_do_par.py:28`, `app/folha/tests/test_rescisao_periodo.py:10`, `app/folha/tests/test_rescisao_modulo_proprio.py:7`.
- **RED local.** Todos os mutantes foram executados em memória e falharam por asserção. Deduplicar as linhas com `set` reduziu `[2, 2]` a `[2]`. Remover `batidas_apuraveis` da composição registrada e repor os seis candidatos antigos em `CLASSIFICAR` derrubaram os dois selos correspondentes. Na rescisão, usar o fim da competência como fim do recorte, omitir a empresa em `janela_atual` e usar `agora.date()` no lugar do conversor civil derrubaram, respectivamente, os testes do fim do período, do corte 16 e da chamada ao conversor. `app/core/medida_turno_do_par.py:228`, `app/core/tests/test_medida_turno_do_par.py:516`, `:593`, `:640`, `app/folha/tests/test_rescisao_periodo.py:21`, `:33`, `:69`.

Mensagem de commit em [app/msg_c1u.txt](/home/ronald/wt-codex-ui-rescisao-123246/app/msg_c1u.txt:1). [nao verificado]

## 05/12 12:19 · sessao 3f599fea653c · RAMO2-B-EM-TURNO-QUE-CRUZA · leitura · origem=Code

RESUMO: achado 1 | proximo: conferir insumos e código do colab 935 entre a foto e o apply | onde: fatia.out:156  
leis lidas: L-099 — o estrutural se separa do dado (app/docs/LEIS.md:122)

Usei tolerância absoluta de `0.005`. As referências a `fatia.out` contam o primeiro cabeçalho de colab como linha 1 do anexo colado. `fatia.out:1`

Nos 158 campos numéricos, as duas árvores da sombra coincidem. Em 157 campos, o POS também coincide com a sombra e difere do PRE, o que fecha **A — FM-DEFASADO**. O único **B — POS-FOTO** está listado abaixo. A origem dessa diferença entre a foto e o apply fica [nao verificado]. `fatia.out:1–259`

### Contagem por empresa

Cada célula de classe mostra **campos / colabs com pelo menos um campo da classe**. Um colab pode aparecer em mais de uma classe. `fatia.out:1–259`

| Empresa | Colabs no anexo | A — FM-DEFASADO | B — POS-FOTO | C — EFEITO-C4 escondido | D — AUSENTE | Fonte |
|---|---:|---:|---:|---:|---:|---|
| 1 | 0 | 0 / 0 | 0 / 0 | 0 / 0 | 0 / 0 | `fatia.out:1–259` |
| 2 | 39 | 130 / 38 | 1 / 1 | 0 / 0 | 44 / 23 | `fatia.out:1–214` |
| 3 | 8 | 26 / 8 | 0 / 0 | 0 / 0 | 9 / 5 | `fatia.out:215–257` |
| 4 | 1 | 1 / 1 | 0 / 0 | 0 / 0 | 0 / 0 | `fatia.out:258–259` |
| **Total** | **48** | **157 / 47** | **1 / 1** | **0 / 0** | **53 / 28** | `fatia.out:1–259` |

Os 53 campos D são 27 ocorrências de `causa_espelho` (objeto) e 26 de `motivos_espelho` (lista). Ambos têm `main=AUSENTE` e `obra=AUSENTE` em todas as ocorrências. A comparação com a sombra nesses campos fica [nao verificado]. `fatia.out:1–259`

### Classificação por colab e campo

| Empresa | Colab | A — FM-DEFASADO | B — POS-FOTO e POS − obra | D — AUSENTE | Fonte |
|---|---:|---|---|---|---|
| 2 | 207 | `horas_extras`, `horas_extras_100`, `horas_extras_100_feriado` | — | — | `fatia.out:1–4` |
| 2 | 212 | `minutos_abonados`, `semanas_dsr_ok`, `semanas_dsr_perdido` | — | `causa_espelho`, `motivos_espelho` | `fatia.out:5–10` |
| 2 | 215 | `horas_saida_antecipada`, `inconsistencias`, `turnos_abertos` | — | — | `fatia.out:11–14` |
| 2 | 236 | `dias_previstos`, `minutos_previstos`, `saldo_banco_horas`, `semanas_dsr_perdido` | — | `causa_espelho`, `motivos_espelho` | `fatia.out:15–21` |
| 2 | 243 | `horas_extras`, `horas_extras_100`, `horas_extras_100_feriado` | — | — | `fatia.out:22–25` |
| 2 | 263 | `inconsistencias`, `minutos_abonados`, `semanas_dsr_ok`, `semanas_dsr_perdido` | — | `causa_espelho`, `motivos_espelho` | `fatia.out:26–32` |
| 2 | 346 | `horas_extras`, `horas_extras_100`, `horas_extras_100_feriado` | — | — | `fatia.out:33–36` |
| 2 | 384 | `horas_extras`, `horas_extras_100`, `horas_extras_100_feriado` | — | — | `fatia.out:37–40` |
| 2 | 389 | `dias_previstos`, `minutos_previstos` | — | `causa_espelho`, `motivos_espelho` | `fatia.out:41–45` |
| 2 | 398 | `minutos_abonados`, `semanas_dsr_ok`, `semanas_dsr_perdido` | — | `causa_espelho`, `motivos_espelho` | `fatia.out:46–51` |
| 2 | 399 | `dias_previstos` | — | `causa_espelho`, `motivos_espelho` | `fatia.out:52–55` |
| 2 | 473 | `dias_previstos`, `horas_intra_indenizada`, `horas_trabalhadas`, `minutos_previstos`, `minutos_realizados`, `semanas_dsr_ok`, `semanas_dsr_perdido` | — | `causa_espelho`, `motivos_espelho` | `fatia.out:56–65` |
| 2 | 493 | `minutos_abonados` | — | `causa_espelho`, `motivos_espelho` | `fatia.out:66–69` |
| 2 | 583 | `horas_extras`, `horas_extras_100`, `horas_extras_100_feriado` | — | — | `fatia.out:70–73` |
| 2 | 610 | `horas_extras`, `horas_extras_100`, `horas_extras_100_feriado` | — | — | `fatia.out:74–77` |
| 2 | 617 | `dias_previstos` | — | `causa_espelho`, `motivos_espelho` | `fatia.out:78–81` |
| 2 | 618 | `dias_previstos`, `horas_extras`, `horas_extras_100`, `horas_extras_50`, `horas_intra_indenizada`, `horas_reflexo_dsr`, `horas_trabalhadas`, `minutos_previstos`, `minutos_realizados`, `saldo_banco_horas`, `semanas_dsr_ok`, `semanas_dsr_perdido` | — | `causa_espelho`, `motivos_espelho` | `fatia.out:82–96` |
| 2 | 622 | `horas_extras`, `horas_extras_100`, `horas_extras_100_feriado`, `inconsistencias` | — | — | `fatia.out:97–101` |
| 2 | 696 | `dias_previstos`, `minutos_previstos` | — | `causa_espelho`, `motivos_espelho` | `fatia.out:102–106` |
| 2 | 822 | `horas_extras`, `horas_extras_100`, `horas_extras_100_feriado` | — | — | `fatia.out:107–110` |
| 2 | 826 | `horas_extras`, `horas_extras_100`, `horas_extras_100_feriado`, `inconsistencias` | — | — | `fatia.out:111–115` |
| 2 | 884 | `dias_previstos`, `minutos_previstos`, `semanas_dsr_ok`, `semanas_dsr_perdido` | — | `causa_espelho`, `motivos_espelho` | `fatia.out:116–122` |
| 2 | 889 | `dias_previstos`, `inconsistencias`, `minutos_previstos`, `semanas_dsr_perdido` | — | `causa_espelho`, `motivos_espelho` | `fatia.out:123–129` |
| 2 | 918 | `dias_previstos`, `horas_intra_indenizada`, `horas_trabalhadas`, `minutos_previstos`, `minutos_realizados`, `semanas_dsr_ok` | — | `causa_espelho`, `motivos_espelho` | `fatia.out:130–138` |
| 2 | 921 | `dias_previstos`, `minutos_previstos` | — | `causa_espelho`, `motivos_espelho` | `fatia.out:139–143` |
| 2 | 928 | `dias_previstos`, `minutos_previstos`, `saldo_banco_horas`, `semanas_dsr_perdido` | — | `causa_espelho`, `motivos_espelho` | `fatia.out:144–150` |
| 2 | 933 | `minutos_abonados` | — | `causa_espelho`, `motivos_espelho` | `fatia.out:151–154` |
| 2 | 935 | — | `horas_trabalhadas` **+0,17 h** (POS 163,73 e main = obra = 163,56) | — | `fatia.out:156` |
| 2 | 961 | `horas_extras`, `horas_extras_100`, `horas_extras_100_feriado` | — | — | `fatia.out:157–160` |
| 2 | 962 | `horas_extras`, `horas_extras_100`, `horas_extras_100_feriado` | — | — | `fatia.out:161–164` |
| 2 | 975 | `semanas_dsr_ok` | — | — | `fatia.out:165–166` |
| 2 | 978 | `dias_previstos`, `horas_falta`, `minutos_previstos` | — | `causa_espelho` | `fatia.out:167–171` |
| 2 | 991 | `minutos_abonados` | — | `causa_espelho` | `fatia.out:172–174` |
| 2 | 993 | `dias_previstos`, `horas_intra_indenizada`, `horas_trabalhadas`, `inconsistencias`, `minutos_previstos`, `minutos_realizados`, `semanas_dsr_perdido` | — | `causa_espelho`, `motivos_espelho` | `fatia.out:175–184` |
| 2 | 994 | `minutos_abonados` | — | `causa_espelho`, `motivos_espelho` | `fatia.out:185–188` |
| 2 | 1015 | `dias_previstos`, `minutos_previstos`, `semanas_dsr_perdido` | — | `causa_espelho`, `motivos_espelho` | `fatia.out:189–194` |
| 2 | 1023 | `horas_extras`, `horas_extras_100`, `horas_extras_100_feriado` | — | — | `fatia.out:195–198` |
| 2 | 1046 | `horas_extras`, `horas_extras_100`, `horas_extras_100_feriado` | — | — | `fatia.out:199–202` |
| 2 | 1050 | `dias_previstos`, `horas_extras`, `horas_extras_100`, `horas_extras_100_feriado`, `horas_trabalhadas`, `minutos_previstos`, `minutos_realizados`, `saldo_banco_horas`, `semanas_dsr_ok` | — | `causa_espelho`, `motivos_espelho` | `fatia.out:203–214` |
| 3 | 82 | `horas_extras`, `horas_extras_100`, `horas_extras_100_feriado`, `inconsistencias` | — | — | `fatia.out:215–219` |
| 3 | 89 | `horas_extras`, `horas_extras_100`, `horas_extras_100_feriado` | — | — | `fatia.out:220–223` |
| 3 | 114 | `horas_extras`, `horas_extras_100`, `horas_extras_100_feriado`, `inconsencias` | — | `motivos_espelho` | `fatia.out:224–229` |
| 3 | 145 | `dias_previstos`, `minutos_previstos` | — | `causa_espelho`, `motivos_espelho` | `fatia.out:230–234` |
| 3 | 638 | `dias_previstos`, `minutos_previstos`, `saldo_banco_horas`, `semanas_dsr_perdido` | — | `causa_espelho`, `motivos_espelho` | `fatia.out:235–241` |
| 3 | 909 | `dias_previstos`, `minutos_previstos`, `semanas_dsr_ok`, `semanas_dsr_perdido` | — | `causa_espelho`, `motivos_espelho` | `fatia.out:242–248` |
| 3 | 1022 | `dias_previstos`, `minutos_previstos` | — | `causa_espelho`, `motivos_espelho` | `fatia.out:249–253` |
| 3 | 1024 | `horas_extras`, `horas_extras_100`, `horas_extras_100_feriado` | — | — | `fatia.out:254–257` |
| 4 | 38 | `dias_previstos` | — | — | `fatia.out:258–259` |

_10667 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
