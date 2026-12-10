# CODEX-ESTADO

> Ultima resposta processada: **10/12/2026 07:01** · publicado em **10/12/2026 07:05** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 10/12 07:01 · sessao 4ee3b2e3503e · ATELA-PERGUNTA-PROPRIA-SEM-PAR · construtor · origem=Code

C22 entregue na wt com os itens 2, 3 e 4 do `final_c4`. O resumo e a linha `LEI-AKITA` estão no [r.md](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-055959/app/r.md:1).

- **Item 2.** O comando aceita `--vinculo` repetido, registra e conta `UniversoMudouSobATrava` e segue para o próximo vínculo. O RED falhou na base e passou com a cura. Os mutantes que deixam a recusa escapar, capturam `RuntimeError` ou zeram o incremento falharam. [Comando](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-055959/app/escala/management/commands/desfazer_corroboracao_regua.py:39) · [RED](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-055959/app/escala/tests/test_desfazer_corroboracao_regua_sem_banco.py:15) [nao verificado]
- **Item 3.** Os dois testes ORM cobrem cada pulo `_em_dia` e seu caso vizinho. Os mutantes removem cada guarda e, no segundo pulo, retiram também a comparação do marco para testar a fronteira. A execução parou no import de `django.test`. RED, mutantes e verde ORM [nao verificado]. [Testes ORM](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-055959/app/ponto/tests/test_atela_pergunta_sem_par_orm.py:82) · [Mutantes no r.md](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-055959/app/r.md:12) [nao verificado]
- **Item 4.** Ata legada sem `acesa` volta a entregar `acesa_lavrada=None`, e `tarefa_do_dia` responde `lampada_nao_sabe`. O teste passou com a cura e com o leitor da main. O mutante que volta a atribuir `_a` a `acesa_lavrada` falhou. [Leitor](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-055959/app/escala/services/leitor_celula.py:193) · [RED](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-055959/app/ponto/tests/test_c19_pergunta_propria.py:64) [nao verificado]

**Veredito local:** `Ran 189 tests` · `OK (skipped=4)` · rc 0. A reexecução focada terminou com `Ran 22 tests` · `OK` · rc 0. [r.md](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-055959/app/r.md:18)

O commit ficou pendente. O brief proíbe `git commit`, e o diretório Git efetivo da wt fica na árvore viva, fora das raízes graváveis. Os dois arquivos novos de teste estão na cópia para inclusão pelo Code. [r.md](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-055959/app/r.md:20) [nao verificado]

## 10/12 06:48 · sessao 87d728ad0d7d · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

**(a) O F2 da v3 era o único caso da classe que ainda precisava migrar para `_dia_sem_pausa`.** De 21:00 a 03:00 são 360 minutos, na faixa em que o Art. 71 §1 exige 15 minutos de intervalo. Os 300 minutos do anexo vêm dos 60 minutos de pausa cadastrada no template B6. A L-032 aplica esse desconto e a v3 preserva o valor carimbado pelo motor. [Piso legal](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-042825/app/escala/models.py:6) · [Desconto](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-042825/app/ponto/motor_calculo_v2.py:3137) · [Releitura](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-042825/app/ponto/calculador/periodo.py:746)

A fixture agora declara só as bordas do turno, e a asserção continua exigindo **360 minutos em um par fechado**. A varredura dos 15 módulos de teste da obra está no relatório. Os dois F2b afirmam indenização, e o B-O276 com `PL` afirma um turno aberto. [Correção](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-042825/app/ponto/tests/test_o280_bateria_da_lei.py:3684) · [Varredura](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-042825/app/r.md:9) [nao verificado]

**Verificação local.** Ruff 0.17.4 passou. Na sonda sem banco, com dublês, a base deu 300 e a cura deu 360. O mutante desativa a guarda que respeita `intervalo_livre=False` no DNA, fazendo o cálculo voltar à duração do template e falhar em 300 contra 360. Suite Django e certificação pelo Code e pelo opus [nao verificado]. [Guarda mutada](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-042825/app/ponto/juiz_batida.py:134) · [Verificação](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-042825/app/r.md:16) [nao verificado]

O commit ficou pendente pela proibição expressa no brief. A mensagem com `OBRA` e `LEI-AKITA` está no [r.md](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-042825/app/r.md:21). [nao verificado]

## 10/12 06:23 · sessao 9930c90c7f45 · VERMELHO-DE-BASE-0612-2210 · construtor · origem=Code

RESUMO: bloqueia 2 | proximo: Code medir base, cura e mutantes na pista e registrar o commit na cópia | onde: app/manage.py:11

**C10 aplicada.** Seis classes gravam as fixtures com o relógio em 06/12/2026 às 12h. As consultas históricas avançam para 20/12 às 12h. Os vetos ficam no instante da tentativa de lançamento, e as duas passadas do lote usam o instante já declarado de 13/12 às 06:28 UTC. `git diff --check` passou. A comparação da AST com a c8 confirmou que o diff contém apenas congelamentos e docstrings de classe, com as asserções originais. [app/ponto/tests/test_a2_precedencia.py:112](/home/ronald/wt-codex-vermelho-de-base-0612-2210-060351/app/ponto/tests/test_a2_precedencia.py:112) [nao verificado]

**RED e mutantes.** Os imports de `django.core` e `freezegun` falharam antes do setup. Para cada linha, o mutante remove apenas o decorador de classe de 06/12, deixando o relógio externo governar a fixture. As datas abaixo são pontos de reprodução para o Code. O vermelho e a morte dos mutantes seguem **[nao verificado]**. (`app/manage.py:11`, `app/ponto/tests/test_a2_precedencia.py:41`, `app/core/runner_quarentena.py:98`)

| Classe e decorador a retirar | Relógio externo para a medição | Caminho a conferir |
| --- | --- | --- |
| `FatosDoDiaTest` (`app/ponto/tests/test_a2_precedencia.py:112`) | 10/12/2026 às 12h | Gravação de férias e atestado no próprio feriado. `app/ponto/tests/test_a2_precedencia.py:141`, `app/ponto/signals.py:170` |
| `FeriadoNaPrecedenciaTest` (`app/ponto/tests/test_a2_precedencia.py:176`) | 13/12/2026 às 12h | O feriado de Maringá de 11/12 já passou quando roda o sinal de regeneração. `app/ponto/tests/test_a2_precedencia.py:187`, `app/ponto/services/cadastro_futuro.py:63` |
| `FeriadoTrabalhadoPelaEscalaTest` (`app/ponto/tests/test_a2_precedencia.py:291`) | 13/12/2026 às 12h | As férias no feriado trabalhado de 10/12 acionam o sinal de ausência. `app/ponto/tests/test_a2_precedencia.py:351`, `app/ponto/signals.py:170` |
| `MatrizDeSobreposicaoTest` (`app/ponto/tests/test_a2_precedencia.py:442`) | 10/12/2026 às 12h | O afastamento usado no veto é gravado depois do dia em disputa, 09/12. `app/ponto/tests/test_a2_precedencia.py:81`, `app/ponto/tests/test_a2_precedencia.py:474` |
| `FolgaDeTemplateSuprimidaTest` (`app/ponto/tests/test_a2_precedencia.py:499`) | 13/12 e 21/12/2026 às 12h | As férias e a célula de 12/12 são preparadas depois do dia testado. O lote ainda recebe 13/12. `app/ponto/tests/test_a2_precedencia.py:551`, `app/ponto/tests/test_a2_precedencia.py:560` |
| `MaterializadorDeFeriasTest` (`app/ponto/tests/test_a2_precedencia.py:610`) | 10/12/2026 às 12h | O afastamento de 09/12 é gravado antes de tentar o agendamento que deve ser recusado. `app/ponto/tests/test_a2_precedencia.py:622` |

`Bug86FolgaNaoPintaDeOkTest` já congela a fixture e as leituras. `ContratoUmJuizSoTest` inspeciona código e atributos do modelo. `FolgaCompensatoria12x36Test` usa setembro e `Bug118FeriasSobreFolgaTest` usa novembro. `_Base` continua compartilhada, com o congelamento aplicado às classes concretas. (`app/ponto/tests/test_a2_precedencia.py:44`, `:213`, `:430`, `:648`, `:785`)

**Commit pendente.** O diretório Git da worktree fica em `/home/ronald/saas-hasner/.git/worktrees/`, fora das raízes graváveis. O relato está nesta resposta, conforme a restrição de manter `r.md` fora de `app/`. [nao verificado] quanto ao registro pelo Code. [nao verificado]

```text
VERMELHO-DE-BASE c10: congela as fixtures de dezembro da A2

OBRA: VERMELHO-DE-BASE-0612-2210
LEI-AKITA: origem=app/ponto/tests/test_a2_precedencia.py:112, testemunha=app/core/signals.py:28 e app/ponto/signals.py:170, RED=matriz c10 [nao verificado], quem-mais-le=seis classes A2, juizes novos=0, padrao=n/a (instrumento)
```

## 10/12 06:18 · sessao bfc5a29b6f21 · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

RESUMO: verde 10 | proximo: Code rodar a suíte Django e certificar | onde: app/ponto/tests/test_he_intra_dobrada.py:442 e app/ponto/tests/test_he_intra_dobrada.py:535

O diff contém apenas `test_he_intra_dobrada.py`. A matriz agora cobra **240 min trabalhados e 0 de desconto** com cadastro `07:00–19:00`, e **180 min trabalhados e 60 de desconto** com saída cadastrada às `17:30`, a exatamente 180 min da batida. O dublê da releitura usa os marcos `19:00–07:00` e preserva os asserts de 75 min por duração, zero de intra indenizada e base de HE sem a cauda. [Matriz](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-042825/app/ponto/tests/test_he_intra_dobrada.py:442) · [Dublê](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-042825/app/ponto/tests/test_he_intra_dobrada.py:535) · [Asserts da releitura](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-042825/app/ponto/tests/test_he_intra_dobrada.py:551)

A execução local em `unittest`, com dependências do Django simuladas em memória, reproduziu os **4 erros e 2 falhas** da c13 e passou os **10 testes** da classe após a correção. Suíte Django, bateria O280 e certificação [nao verificado]. [Classe testada](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-042825/app/ponto/tests/test_he_intra_dobrada.py:211) [nao verificado]

**Mutantes rodados em memória**

- **Veto L-084 removido.** Removi o `if` que retorna `apurar_suprimido` quando ambas as pontas excedem o limite. O controle **240/0** falhou nos dois motores, com **180/60** observado. [Motor](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-042825/app/ponto/motor_calculo_v2.py:2144) · [Controle](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-042825/app/ponto/tests/test_he_intra_dobrada.py:443)
- **Resultado do recorte omitido.** Troquei `self._intervalos_na_janela(e, s, declaradas)` por `()`. O controle **180/60** falhou nos dois motores, com **240/0** observado. Em outro mutante, usar `declaradas` inteiras derrubou o caso parcial nos dois motores, com **180/60** em vez de **210/30**. [Motor](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-042825/app/ponto/motor_calculo_v2.py:2156) · [Matriz](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-042825/app/ponto/tests/test_he_intra_dobrada.py:439)
- **Desconto por duração zerado.** Troquei o retorno final por `(0, (), 0)`. Os quatro subcasos de 75 min falharam no assert da releitura. Nos casos com cauda, a base de HE subiu de **645** para **720** min. [Motor](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-042825/app/ponto/motor_calculo_v2.py:2164) · [Assert](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-042825/app/ponto/tests/test_he_intra_dobrada.py:553)

O commit ficou pendente porque a regra do construtor veda `git commit`. O corpo solicitado segue abaixo. [Regra do wrapper](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-042825/bin/codex_pergunta.sh:894) · [Formato LEI-AKITA](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-042825/CLAUDE.md:59) [nao verificado]

```text
OBRA: INTERVALO-PRE-ASSINALADO-CONTRATO
LEI-AKITA: origem=app/ponto/tests/test_he_intra_dobrada.py:442 e :535, testemunha=L-084 e F9c em app/ponto/tests/test_o280_bateria_da_lei.py:3448, RED=controles 240/0 e 180/60 e releitura de 75 min, quem-mais-le=Motor12x36 e MotorComercial, juizes novos=0, padrao=n/a (instrumento)
```

## 10/12 06:13 · sessao f787f4f8e4b5 · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: bloqueia 2 | proximo: completar o dublê da releitura e alinhar o caso de janela fixa à L-084 | onde: app/ponto/tests/test_he_intra_dobrada.py:527 e app/ponto/tests/test_he_intra_dobrada.py:442

Os **seis subcasos são efeito do diff da c13** `c6aff0b9d` sobre o pai c12 `b4128159c`. A inteira da c12 teve dois vermelhos no **F9c da O280**, outra classe de teste. Os seis de `PausaPreAssinaladaComCaudaTest` aparecem na inteira da c13. `a61f86afb:app/docs/RELATO.md:1147`, `a61f86afb:app/docs/RELATO.md:1161`, `a61f86afb:app/docs/RELATO.md:1166`.

**4 ERROR — dublê incompleto.** Em `test_RED_releitura_preserva_a_pre_assinalacao_sem_janela`, os quatro subcasos são `Motor12x36` e `MotorComercial`, cada um com bruto 720 e 800 e desconto 75. Na c12, só a janela fixa chamava `marcos_do_dia`. A c13 passou a chamar o método também para duração positiva. O `SimpleNamespace` omite esse atributo, que faz parte da interface do vínculo real. A exceção acontece antes de `reler`. Os subcasos de desconto zero retornam antes da nova chamada. `b4128159c:app/ponto/motor_calculo_v2.py:2131–2151`, `app/ponto/motor_calculo_v2.py:2131–2148`, `app/ponto/tests/test_he_intra_dobrada.py:519–546`, `app/escala/models.py:1109–1114`.

Cura proposta em `app/ponto/tests/test_he_intra_dobrada.py:527`. Acrescentar ao dublê `marcos_do_dia=lambda *_a, **_kw: (entrada.time(), marco_he.time(), None, None)`. Assim, o marco cadastrado segue às 07:00 inclusive quando a saída real é às 08:20. O teste continua cobrando 75 min por duração, zero de intra indenizada e a base de HE sem a cauda. `app/ponto/tests/test_he_intra_dobrada.py:519–555`, `app/docs/LEIS.md:79–80`.

**2 FAIL — expectativa da janela fixa fora do dia descrito pelo cadastro.** Nos dois motores, o par 10:30–14:30 tem 240 min. Contra os marcos 07:00–19:00, os desvios são 210 e 270 min. A c12 recortava a janela 12:00–13:00 e descontava 60 min, chegando aos 180 esperados pelo teste. A c13 aplica antes o veto da L-084, que exige as duas pontas estritamente acima de 180 min. O resultado é 240 min trabalhados, zero desconto, zero indenização, zero fora da janela e nenhuma pausa no carimbo. `b4128159c:app/ponto/motor_calculo_v2.py:2134–2146`, `app/ponto/motor_calculo_v2.py:2139–2159`, `app/ponto/motor_calculo_v2.py:2263–2282`, `app/ponto/motor_calculo_v2.py:3139–3159`, `app/ponto/motor_calculo_v2.py:3611–3629`, `app/ponto/tests/test_he_intra_dobrada.py:434–460`.

Pela **LEI-AKITA 13**, a referência é a regra aplicada ao cadastro e às batidas. A L-032 manda descontar a pausa cadastrada. Para a geometria em que a L-084 recusa os dois marcos, o **F9c da O280** explicita a aplicação: mesmos marcos 07:00–19:00, mesma pausa 12:00–13:00 integralmente contida, par 10:30–15:30 e **300 min trabalhados, zero desconto**, em v2 e v3. A c13 segue essa leitura. O item (a) do RELATO trata de **pontualidade T8 com uma ponta longe e duração sem janela**. O item (b) trata de **saída futura e dono do dia em aberto**. O item (c), do v3 F2, trata do **default de 60 min sem janela**. São cenários distintos dos dois FAIL. `CLAUDE.md:39–45`, `app/docs/LEIS.md:80`, `app/docs/LEIS.md:116`, `app/ponto/tests/test_o280_bateria_da_lei.py:3448–3477`, `app/ponto/tests/test_o280_bateria_da_lei.py:4108–4125`, `a61f86afb:app/docs/RELATO.md:5`.

Cura proposta em `app/ponto/tests/test_he_intra_dobrada.py:442–460`. Manter o caso de duas pontas longe como controle de 240 min e zero pausa. Acrescentar na mesma matriz o controle de recorte com saída cadastrada às **17:30**. Os desvios ficam em 210 e exatamente 180 min, a janela 12:00–13:00 cabe no par e o resultado fica em **180 trabalhados e 60 descontados**. O mesmo `assertEqual` cobre as duas linhas e os asserts da O280 ficam intactos. `app/ponto/motor_calculo_v2.py:2144–2159`, `app/ponto/motor_calculo_v2.py:2279–2282`, `app/ponto/tests/test_he_intra_dobrada.py:442–460`, `app/ponto/tests/test_o280_bateria_da_lei.py:3473–3477`.

O replay em memória do helper confirmou o erro com o dublê original, o retorno dos 75 min com o dublê completo e o desconto de 60 min no controle de 180. Classe completa e inteira pós-cura [nao verificado]. `app/ponto/motor_calculo_v2.py:2131–2164`.

## 10/12 06:12 · sessao 49a3b7f81985 · VERMELHO-DE-BASE-0612-2210 · construtor · origem=Code

**Bloqueia 1.** As três tentativas pararam antes do setup. Faltou Django na execução com relógio real e `freezegun` nas medições de 13/12 e 21/12. O resultado das sete classes segue [nao verificado]. [r.md](/home/ronald/wt-codex-vermelho-de-base-0612-2210-060351/app/ponto/tests/r.md:9)

O único arquivo criado foi o `r.md`, com a linha LEI-AKITA, a matriz e o mutante proposto: retirar o freeze da fixture e repetir a data que reproduzir o RED. A cura ficou pendente da medição pelo Code. O commit ficou pendente pela proibição expressa no brief. [r.md](/home/ronald/wt-codex-vermelho-de-base-0612-2210-060351/app/ponto/tests/r.md:23) [nao verificado]

## 10/12 06:11 · sessao 5d2e5533ae0d · - · - · origem=Ronald (tmux)

Os dois FAILs foram introduzidos pela c13. No pai `b4128159c`, a janela fixa era recortada sem passar pelo veto da L-084, de modo que os 60 min dentro do par eram deduzidos. Na c13, os deltas de 210 e 270 min acionam o veto antes do recorte nos dois motores. O teste manteve a expectativa da c12. `b4128159c:app/ponto/motor_calculo_v2.py:2134-2146`, `app/ponto/motor_calculo_v2.py:2137-2159`, `app/ponto/motor_calculo_v2.py:2263-2282`, `app/ponto/tests/test_he_intra_dobrada.py:434-460`.

O F9c da O280 afirma zero desconto para a mesma janela 12h–13h dentro de um par de duas pontas longe, contra os mesmos marcos 07h–19h. O código c13 concorda com essa aplicação da L-084. A c10 já esperava zero para a mesma geometria, e a c12 passou a esperar 60. O histórico localiza a mudança, enquanto a referência vem da lei e do caso F9c. `app/docs/LEIS.md:80`, `app/docs/LEIS.md:116`, `app/ponto/tests/test_o280_bateria_da_lei.py:3448-3477`, `app/ponto/tests/test_o280_bateria_da_lei.py:4108-4126`, `8dfb0d5d9:app/ponto/tests/test_he_intra_dobrada.py:400`, `b4128159c:app/ponto/tests/test_he_intra_dobrada.py:419-420`, `CLAUDE.md:39-45`.

Cura proposta na matriz local. Manter um caso de duas pontas longe com a expectativa da L-084 e usar uma linha com `hf=17:30` para provar os 60 min da janela fixa quando um delta é exatamente 180, preservando o `assertEqual` e a O280. `app/ponto/tests/test_he_intra_dobrada.py:442-460`, `app/ponto/motor_calculo_v2.py:2279-2282`, `app/ponto/tests/test_o280_bateria_da_lei.py:3473-3477`.

## 10/12 06:11 · sessao 6077a8c6ea0b · - · - · origem=Ronald (tmux)

**4 ERROR da c13.** O pai c12 `b4128159c` já continha o teste e o mesmo `SimpleNamespace`, mas `marcos_do_dia` era chamado somente no ramo de janela fixa. A c13 passou a chamá-lo também para duração positiva. Nos quatro subcasos com 75 min, o dublê quebra antes de `reler`. Com zero, o motor retorna antes da chamada. (`b4128159c:app/ponto/motor_calculo_v2.py:2131–2151`, `b4128159c:app/ponto/tests/test_he_intra_dobrada.py:486–533`, `app/ponto/motor_calculo_v2.py:2131–2148`, `app/ponto/tests/test_he_intra_dobrada.py:519–546`.)

**Cura proposta.** Acrescentar ao vínculo de teste `marcos_do_dia=lambda *_a, **_kw: (entrada.time(), marco_he.time(), None, None)`. Os marcos ficam 19h e 7h nos dois brutos, com 0/0 ou 0/80 min de distância. O vínculo real fornece a tupla e o helper da classe já modela essa interface. Preservar os asserts. (`app/ponto/tests/test_he_intra_dobrada.py:212–222`, `app/ponto/tests/test_he_intra_dobrada.py:519–555`, `app/escala/models.py:1109–1114`, `app/ponto/motor_calculo_v2.py:2263–2282`.)

**2 FAIL da c13.** A expectativa do cenário de janela fixa conflita com F9c no O280. F9c usa os mesmos marcos e pausa e um par de 300 min com deltas de 210/210. A regra preserva os 300 sem desconto e sem indenização. Os deltas de 210/270 do par curto preservam os 240 brutos pelo mesmo critério. Para manter o teste de recorte e os asserts, mudar apenas o marco de entrada do caso de 07h para 07h30 e nomeá-lo pela borda de três horas. O caso preserva o mesmo par e a mesma expectativa de 180 min líquidos. (`app/docs/LEIS.md:80`, `app/docs/LEIS.md:116`, `app/ponto/tests/test_o280_bateria_da_lei.py:3448–3479`, `app/ponto/tests/test_o280_bateria_da_lei.py:4108–4126`, `app/ponto/tests/test_he_intra_dobrada.py:434–460`, `app/ponto/motor_calculo_v2.py:2139–2159`, `app/ponto/motor_calculo_v2.py:2263–2282`, `CLAUDE.md:39–45`.)

## 10/12 06:11 · sessao 9cd3c2aa653e · - · - · origem=Ronald (tmux)

**Dois FAIL de regra em disputa.** Nos dois motores, 10:30–14:30 dá 240 min. Contra 07:00–19:00, os desvios são 210 e 270 min. A guarda L-084 veta a pré-assinalação antes de o mesmo método poder recortar a pausa fixa 12:00–13:00. O teste espera 180 min trabalhados e 60 de pausa. O resultado de 240/0 acompanha esse caminho. `app/ponto/tests/test_he_intra_dobrada.py:434–460`, `app/ponto/motor_calculo_v2.py:2139–2159`, `app/ponto/motor_calculo_v2.py:2263–2282`.

A L-032 manda descontar a pausa cadastrada. A L-084 recusa os marcos de pontualidade quando ambas as pontas excedem 180 min e preserva as horas trabalhadas. A O280 F9c fixa 300/0 com os mesmos marcos e pausa integralmente contida, para 10:30–15:30, tanto em v2 quanto em v3. A flag desse cadastro vem do default `False`. Liberar toda pausa fixa antes da guarda coloca o assert F9c em conflito. A decisão de precedência ou de um critério que separe os casos precisa vir da regra. `app/docs/LEIS.md:79–80`, `app/docs/LEIS.md:116`, `app/docs/LEIS.md:136`, `CLAUDE.md:39–45`, `app/escala/models.py:108`, `app/ponto/tests/test_o280_bateria_da_lei.py:1152–1155`, `app/ponto/tests/test_o280_bateria_da_lei.py:3448–3479`, `app/ponto/tests/test_o280_bateria_da_lei.py:4108–4125`. A cura condicionada fica na aplicação do veto à pré-assinalação, `app/ponto/motor_calculo_v2.py:2139–2159`. O texto do corte pendente (a)/(b) e a classificação histórica pai→c13 estão [nao verificado].

**Quatro ERROR de fixture.** O dublê do vínculo omite `marcos_do_dia`. O atributo pertence ao contrato real. O desconto zero retorna antes da chamada, enquanto 75 min chegam ao atributo ausente. Completar o dublê com `marcos_do_dia(data, celulas=...)` retornando `(19:00, 07:00, None, None)` para as duas saídas. O caso de 800 min continua com marco 07:00 e saída real 08:20. Os asserts ficam nos pontos atuais. `app/ponto/tests/test_he_intra_dobrada.py:517–555`, `app/ponto/motor_calculo_v2.py:2131–2140`, `app/escala/models.py:1109–1144`. Pai/base e sucesso pós-cura [nao verificado].

## 10/12 06:08 · sessao ab98dc4f6bb0 · ATELA-PERGUNTA-PROPRIA-SEM-PAR · construtor · origem=Code

**RESUMO: verde nos testes locais.** Resolvi os 13 blocos da c20 × BECO. O cartório consulta `_fora` para vínculo e dispensa, e a ATELA consulta `estado_da_lampada` para interpretar a lâmpada. O grep em `app/` e `bin/` retornou zero marcadores. [Resolução dos 13 blocos](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-055959/app/r.md:7) · [Veredito](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-055959/app/r.md:23) [nao verificado]

**Testes:** 176 passaram sem banco, incluindo os cinco alvos pedidos e o O66 em memória. Outros 34 passaram com a base de testes Django substituída em memória. Os testes com banco e a inteira ficam **[nao verificado]**. [Resultados](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-055959/app/r.md:24) [nao verificado]

- **Mutante K9:** retirar a guarda da precedência fez o novo teste falhar ao detectar uma gravação na célula bloqueada. [RED K9](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-055959/app/r.md:33) [nao verificado]
- **Mutante OS6:** remontar a ata na lavra fez o teste falhar ao contar duas chamadas à dispensa. [RED OS6](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-055959/app/r.md:34) [nao verificado]

O commit ficou pendente pela proibição explícita de `git commit` nas regras do brief. O assunto proposto e a linha `LEI-AKITA` com `padrao=juiz unico` estão no relatório. [Mensagem proposta](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-055959/app/r.md:38) [nao verificado]

## 10/12 06:00 · sessao 81193bc57106 · PAR-PELO-TURNO · construtor · origem=Code

**PAR-PELO-TURNO c15 bloqueia em cinco pontos do motor.** Restaurei os trechos fora dos avais. O [r.md](/home/ronald/wt-codex-par-pelo-turno-104635/app/r.md:33) registra os asserts que voltaram a falhar e as linhas da base que pedem aval: ata, 12x36, Turno Partido diário e semanal, e dobra do Comercial antes do recálculo mensal.

O calculador lê o carimbo C9 do pareador, e a partição de folga usa esse sinal para impedir a promoção a HE100. Os três testes novos falharam na c14 e passaram na cópia editada em memória. O caso de folga em feriado caiu de **780 para 0 min de HE100**. [Carimbo](/home/ronald/wt-codex-par-pelo-turno-104635/app/ponto/turnos.py:194) · [Testes RED](/home/ronald/wt-codex-par-pelo-turno-104635/app/r.md:25) [nao verificado]

- `calculador_reclassifica_c9` repõe o leitor da c14, que julga pelo próprio DNA. Os dois testes do calculador voltam a falhar. [Mutante](/home/ronald/wt-codex-par-pelo-turno-104635/app/ponto/tests/test_par_pelo_turno.py:804) [nao verificado]
- `folga_feriado_sem_c9` retira a guarda da partição. O teste volta a apurar 780 min de HE100. [Mutante](/home/ronald/wt-codex-par-pelo-turno-104635/app/ponto/tests/test_par_pelo_turno.py:806) [nao verificado]
- `dobra_12x36_c9` e `he_diaria_c9` encontram um alvo cada na c14 em memória e falham nos asserts esperados. [Bateria](/home/ronald/wt-codex-par-pelo-turno-104635/app/r.md:31)

Os `@@` do `git diff c865fd4a5 -- app/ponto/motor_calculo_v2.py` estão abaixo. O [diff sem contexto](/home/ronald/wt-codex-par-pelo-turno-104635/app/r.md:9) mostra as linhas efetivamente alteradas dentro dos avais. A linha `2691` da base foi conferida byte a byte.

```diff
@@ -1933,17 +1933,19 @@ class MotorBase:
@@ -3574,6 +3576,10 @@ class MotorComercial(MotorBase):
@@ -3634,13 +3640,18 @@ class MotorComercial(MotorBase):
```

Em memória, a catraca passou **43/43** e a classe 19 passou **4/4**. A execução oficial dos quatro módulos parou na importação de `django.core`. Django real, produção e competências exportadas ficam **[nao verificado]**. O HEAD segue em `7073e820f`, sem commit conforme a proibição do brief. A etiqueta `OBRA` e a linha `LEI-AKITA` estão no relato. [Execução e entrega](/home/ronald/wt-codex-par-pelo-turno-104635/app/r.md:45)

## 10/12 05:46 · sessao 7884b87c287d · PAR-PELO-TURNO · verificador · origem=Code

RESUMO: bloqueia 4 | proximo: restringir o diff do motor, consumir o C9 do pareador e provar zero HE também na folga em feriado | onde: app/ponto/motor_calculo_v2.py:578

**REPROVA — PAR-PELO-TURNO c14, `7073e820f`.**

1. **Escopo literal — bloqueia.** O bloco da classe 19 cabe no intervalo `1935–1947` da base, que corresponde à alteração em `1944–1957` na c14. O diff integral também muda a captura do C9, a substituição de períodos pela ata e o cálculo de 12x36 e Turno Partido. Esses trechos ficam fora dos dois avais especificados. A guarda da ata chega a pular a substituição do dia inteiro quando encontra um C9 com outras pontas. A linha `2691` da base está intacta e corresponde à `2702` na c14. `app/docs/PROMPTS.md:3612`, `app/ponto/motor_calculo_v2.py:578`, `:736`, `:1944`, `:2702`, `:3132`, `:3385`, `:3464`.

2. **Os quatro bloqueios do verif_c8**, conforme o registro em `app/docs/RELATO.md:1067` no commit `cbdb7e22e`.

   - **Guarda do Comercial — cura funcional, escopo reprovado pelo literal pedido.** O teste agora captura a HE antes do recálculo mensal, o que permite distinguir a remoção da guarda no caso de feriado. A guarda está em `calcular_periodo`. O aval das 13h05 nomeava `calcular_mes`. O registro das 13h30 substituiu o aval e corrigiu o nome do método. Mesmo com essa correção, sobram os hunks do item 1. `app/ponto/tests/test_motor_he_c9.py:93`, `:103`, `:110`, `app/ponto/motor_calculo_v2.py:3578`, `app/docs/PROMPTS.md:3631` e `:3632` no commit `709504167`.
   - **Banco do Comercial — curado na origem.** `trab_por_dia` voltou a somar todos os períodos para o banco. O filtro C9 agora atua na lista do recálculo diário. O teste fixa saldo de `5,2 h` com HE zero, em dia comum e feriado. `app/ponto/motor_calculo_v2.py:3640`, `:3654`, `:3752`, `app/ponto/tests/test_motor_he_c9.py:127`.
   - **Calculador — bloqueia.** Saiu a chamada indireta a `_c9_do_par`. Entrou outra classificação, que recompõe o vão, o teto e a L-084 com `180` literal. Sem célula ou sem marcos, a chamada cai na regra integral, que pode recriar HE sobre o trabalhado quando há previsto positivo. Os testes novos fornecem célula com DNA. `app/ponto/calculador/alimentacao.py:604`, `:614`, `:620`, `:628`, `:660`, `app/ponto/calculador/regras.py:869`, `app/ponto/tests/test_motor_he_c9.py:55`.
   - **Classe 19 — curada nos casos cobertos.** O controle 07h→00h fecha no teto exato, sem C9, e cobra 1.020 min trabalhados, 120 min noturnos, base de HE de 780 min, zero HE automática e 240 min na Gestão. O teste de feriado força `feriado_em_dobra=False`. `app/ponto/tests/test_noturno_v4_janela_dia_do_turno.py:482`, `:499`, `:505`, `:510`, `:522`.

3. **`j['dia']` e a virada — correto com dia julgado disponível.** `_saida_efetiva` monta a meia-noite seguinte a partir do dia recebido. O ensaio em memória de 30/11 às 07h a 01/12 à 01h, com feriado somente em 01/12, devolveu 1.080 min trabalhados, base de 780 min e relato de 300 min em **30/11**. Quando falta a chave no mapa, `_dia_do_turno_do_par` ainda fornece a data civil da entrada. No feriado do próprio turno com dobra ativa, o controle 07h→00h devolveu base integral de 1.020 min e relato vazio. Esse ramo preserva a dobra direta da L-097 e fica fora da prova de zero HE da classe 19. `app/ponto/motor_calculo_v2.py:996`, `:1061`, `:1728`, `:1840`, `:1947`, `:1953`, `:3134`, `app/docs/LEIS.md:115`.

4. **Juiz único e mutantes — bloqueia.** O juiz de **dia** continua sendo o pareador. Para **C9**, há dois julgamentos: o carimbo do pareador e a reclassificação do calculador. O leitor `pares_separados_pelo_teto` também volta a medir o vão pelas pontas. No hunk novo de `alimentacao.py` inexiste import direto do motor. No pacote `calculador`, `periodo.py` e `regras.py` já o importam, e `alimentacao.py` ainda chega à fábrica por `get_motor_cct`. Na bateria versionada, `dobra_12x36_c9` e `he_diaria_c9` encontram **dois alvos cada**. O executor exige um e aborta antes de rodar o teste. A mordida dos mutantes específicos de Comercial e calculador na c14 fica **[nao verificado]**. `app/ponto/turnos.py:177`, `:203`, `:207`, `:326`, `app/ponto/calculador/alimentacao.py:438`, `:454`, `:600`, `:614`, `app/ponto/calculador/periodo.py:159`, `app/ponto/calculador/regras.py:35`, `app/core/regua_cct.py:434`, `app/ponto/tests/test_par_pelo_turno.py:784`, `:787`, `:822`.

5. **C9 acima do teto — bloqueia a garantia de zero HE.** A Gestão mostra a conferência da lavra e a mantém fora dos totais de HE. O Comercial exclui o par carimbado da HE por período e no recálculo diário. Já a partição de **folga em feriado** pode promover o período a HE100 a partir do ciclo e do dia, mesmo com HE zero no período do motor. O fechamento soma a dobra promovida. A ocorrência em produção e a preservação das exportadas em produção ficam **[nao verificado]**. O teste da 09 cobre a guarda, as escritas e os hashes em uma fixture. `app/ponto/services/gestao_he.py:69`, `app/ponto/views.py:978`, `app/ponto/motor_calculo_v2.py:3578`, `:3654`, `:2787`, `app/ponto/calculador/regras.py:404`, `:424`, `:450`, `app/ponto/services/fechamento.py:1196`, `:1205`, `app/ponto/tests/test_par_pelo_turno.py:582`, `:624`, `:631`.

6. **Smoke de ausência — sem efeito direto demonstrado.** O diff de `views.py` só altera `gestao_he`. Comparei na base e na c14 as três views chamadas pelo smoke e os auxiliares diretos de ausência em `turnos.py`. Os corpos coincidem. Existe caminho indireto do `save` ao pareador via cartório, condicionado à existência de célula, que a fixture do smoke não cria. A sessão registrou falha do interceptador Chromium em `favicon.ico` depois do POST 204, seguida de `Ran 3 OK` isolado no mesmo SHA. A inteira teve 19.821 testes e três falhas, duas reproduzidas na CUSTO i3 sem a PAR. O padrão é compatível com intermitência do interceptador. Causalidade pelo diff **[nao verificado]**. `app/ponto/views.py:964`, `:2102`, `:2213`, `:2938`, `app/ponto/turnos.py:2678`, `:2980`, `:3454`, `app/ponto/signals.py:174`, `app/ponto/services/cartorio.py:1261`, `:2241`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:99`, `:138`, `:161`, `app/docs/RELATO.md:1145`, `:1146`, `:1154` no commit `c6037eeb6`.

## 10/12 05:46 · sessao 09a16803bb94 · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

A c13 está na cópia. O motor consulta a L-084 com as pontas reais antes de descontar a pausa. No ensaio isolado do F9c, o resultado passou de **240 trabalhados e 60 descontados** para **300 trabalhados e 0 descontados**. [Motor](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-042825/app/ponto/motor_calculo_v2.py:2139) · [Relato](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-042825/app/r.md:5) [nao verificado]

**Ficou um `lei:` na v3 F2 dia único.** O enunciado cita os 60 minutos padrão que a fixture grava. A L-031/L-032 dá **360 − 60 = 300**, e o assert pede **360**. Preservei a fixture e o assert desse caso. Na v3 F2 janela importada, li “O MESMO dia do F2” como referência ao cadastro sem pausa do F2 e usei `_dia_sem_pausa`, assim como nos outros três casos que declaram pausa zero. [Contas por caso](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-042825/app/r.md:8)

No O62, a consulta pela data vale para o cenário com grade por dia da semana. O ensaio isolado devolveu **90 min na sexta e 60 no sábado**, ambos de janela declarada, e preservou a leitura por duração no vizinho. Completei os dublês do ramo2 e registrei a função na catraca. [O62, ramo2 e catraca](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-042825/app/r.md:16)

Os mutantes retiram o veto da L-084, restauram `dia_de('B6')` separadamente em cada uma das quatro fixtures, restauram a chamada do O62 com `pausas=()`, retiram `eh_dia_trabalho` do dublê ou removem a entrada da catraca. Os **43 testes da catraca** passaram em memória. O novo RED noturno passou na c13 e falhou na c12 e no mutante com **240/60** em vez de **300/0**. [Mutantes e resultados](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-042825/app/r.md:22) [nao verificado]

O recorte Django parou antes da coleta por falta de `django.core`. Os módulos completos `test_o280_bateria_da_lei`, `test_o62_pausa_sem_marco_no_dia`, `test_ramo2_heranca_vao`, `test_he_intra_dobrada`, `test_bob_dia_pago_se_contradiz` e `test_noturno_desconta_intervalo` ficam **[nao verificado]**. A certificação segue com o Code e o opus. [Execução](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-042825/app/r.md:35)

## 10/12 05:33 · sessao 89600e560272 · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: bloqueia 10 | proximo: conferir pai e main e corrigir a origem dos descontos de 60 min | onde: app/ponto/motor_calculo_v2.py:2083

Os 10 são as ocorrências em triagem, além dos dois vermelhos de base informados. A cópia vem de `git archive` e o Git não encontrou o repositório. As causas abaixo foram rastreadas na cópia e no anexo. A atribuição exata ao diff pai→`b4128159` e a reprodução no `main` correspondente ficam **[nao verificado]**. `bin/codex_pergunta.sh:860`

### Bateria da lei · 7 falhas

A LEI-AKITA 13 manda conferir a regra aplicada ao cadastro e às batidas. Os sete vermelhos recaem sobre minutos trabalhados ou rubricas que leem esse valor. A v3 herda a pré-assinalação do motor pelo carimbo do período. `CLAUDE.md:39`, `app/ponto/motor_calculo_v2.py:3141`, `app/ponto/calculador/periodo.py:746`

| Casos | Causa e leitura da regra | Cura proposta |
|---|---|---|
| **F2**, **v3 F2 dia único**, **v3 F2 janela importada**, **F11r** e **v3 B-I27c** | Mesmo efeito da pré-assinalação no **B6**. O cenário diz “sem pausa”, mas o cadastro omite a duração, recebe `60` por padrão e é salvo em modo duração. O motor desconta esses 60. Os três F2 dão **300 em vez de 360** de trabalho. No F11r a mesma perda chega à dobra. No B-I27c dá **90 em vez de 150**, com atraso e antecipada ainda em **0**. `app/ponto/tests/test_o280_bateria_da_lei.py:1167`, `app/escala/models.py:110`, `app/escala/models.py:790`, `app/ponto/juiz_batida.py:144`, `app/ponto/motor_calculo_v2.py:2148`, `app/ponto/motor_calculo_v2.py:1999`, `app/ponto/tests/test_o280_bateria_da_lei.py:4294` | Fazer a **entrada dos cinco cenários** declarar dia sem pausa pelo `_dia_sem_pausa('B6')`, já usado na própria bateria. Preservar os asserts, o F2b pinado e o desconto por duração de casos que de fato a declaram. O I26-A3 cobra explicitamente 60 min de desconto e atraso zero no mesmo caso. `app/ponto/tests/test_o280_bateria_da_lei.py:1259`, `app/ponto/tests/test_o280_bateria_da_lei.py:1399`, `app/ponto/tests/test_o280_bateria_da_lei.py:5685` |
| **F9c** e **v3 F9c** | **Erro do motor contra a L-084.** As duas pontas estão a **210 min** dos marcos. O cadastro deixa de descrever o dia, mas a pré-assinalação ainda recorta 12h–13h do par 10h30–15h30. Resultado **240 trabalhados e 60 descontados**, quando a bateria exige **300 e 0**. O caso tem janela de pausa declarada e a questão do T8 é sobre dia sem esse marco. `app/docs/LEIS.md:116`, `app/ponto/tests/test_o280_bateria_da_lei.py:3451`, `app/ponto/tests/test_o280_bateria_da_lei.py:4120`, `app/ponto/motor_calculo_v2.py:2138` | Fazer `_intervalo_pre_assinalado` consumir o juízo L-084 sobre as pontas reais antes de recortar a pausa. Reusar `_cadastro_nao_descreve` com os marcos do dia da jornada, inclusive com a janela de HE desligada. Corrigir antes do carimbo corrige também a releitura v3. `app/ponto/motor_calculo_v2.py:1704`, `app/ponto/motor_calculo_v2.py:2083`, `app/ponto/motor_calculo_v2.py:2253`, `app/ponto/calculador/periodo.py:746` |

A pergunta aberta do **T8** está em `app/docs/RELATO-ARQUIVO.md:695`. Ela é sobre **cobrar atraso com uma ponta longe num dia sem marco de intervalo**. A bateria registra a regra vigente de **zero** enquanto a pergunta segue aberta. O B-I27c ficou vermelho no **trabalhado**. O pino do F2b trata de outra pergunta, a indenização de 15 min na faixa de 4h–6h. `app/docs/RELATO-ARQUIVO.md:701`, `app/ponto/calculador/regras.py:263`, `app/ponto/tests/test_o280_bateria_da_lei.py:4296`, `app/ponto/tests/test_o280_bateria_da_lei.py:1400`

### Outras 3 ocorrências

- **O62 · `PausaSemMarcoNoDiaTest`.** O juiz passa `pausas=()` com DNA livre. Isso pula a consulta do template pela data e cai nos 60 min por duração nos dois dias. Em leitura isolada do helper, a consulta com data deu **90 na sexta e 60 no sábado**, ambos `janela declarada`. A cura proposta é alimentar o cenário de janelas com DNA fixo e as pausas de cada data vindas de `TipoEscala.pausas_do_dia`, com a ata correspondente. O teste vizinho exige que DNA livre continue elegendo duração, e o RELATO registra a precedência geral como questão do O62-b. `app/ponto/juiz_batida.py:127`, `app/ponto/juiz_batida.py:369`, `app/ponto/tests/test_o62_pausa_sem_marco_no_dia.py:90`, `app/ponto/tests/test_o62_pausa_sem_marco_no_dia.py:155`, `app/escala/models.py:281`, `app/docs/RELATO.md:4182`
- **`CatracaTurnoDoParTest`.** O censo AST da cópia confirmou uma única entrada ausente no registro, `ponto/juiz_batida.py::_janela_cadastrada_no_template`. Se a extração ficar, registrar a função na lista de composição no mesmo commit, com a igualdade do teste intacta. `app/ponto/juiz_batida.py:150`, `app/core/medida_turno_do_par.py:442`, `app/core/tests/test_medida_turno_do_par.py:142`, `app/core/tests/test_medida_turno_do_par.py:527`
- **`HerancaDoVaoTest` · ramo2.** O espelho chega à pré-assinalação com um `SimpleNamespace` sem `eh_dia_trabalho` e aborta antes de chamar o PDF. Completar os vínculos do cenário com o contrato de trabalho e pausas do dia, mantendo as duas leituras e os totais esperados. O motor mensal já verifica se `eh_dia_trabalho` é chamável, enquanto a pré-assinalação o chama diretamente. `app/ponto/tests/test_ramo2_heranca_vao.py:615`, `app/ponto/tests/test_ramo2_heranca_vao.py:673`, `app/ponto/motor_calculo_v2.py:2128`, `app/ponto/motor_calculo_v2.py:2681`

**Base conhecida.** `Fatia2RegistroTest` já consta como vermelho no `main`. A cura registrada é fazer o selo ler também o RELATO arquivado. `Bug86FolgaNaoPintaDeOkTest` é base informada no pedido, com reprodução no `main` **[nao verificado]**. A triagem desse caso começa pela origem da lavra de `status_dia` após criar as batidas, pois o leitor devolve a coluna quando ela está preenchida. `app/docs/RELATO.md:682`, `app/docs/RELATO.md:788`, `app/ponto/tests/test_a2_precedencia.py:238`, `app/ponto/signals.py:158`, `app/ponto/status_dia.py:286`

## 10/12 05:23 · sessao d6708b5f245a · PAR-PELO-TURNO · leitura · origem=Code

RESUMO: achado | proximo: conferir o diff da base main ate 7073e820 e repetir o smoke isolado no mesmo SHA | onde: app/core/tests/test_smoke_clique_ausencia_efeito.py:168

**O FAIL observado é do interceptador CDP do próprio teste, com assinatura de flake.** O driver intercepta as requisições de `smoke.invalid`, chama `Fetch.fulfillRequest` e publica a rejeição do Chromium em `motivo`. O anexo mostra `Invalid InterceptionId.` para o `favicon.ico`, com `pronto: false` enquanto a sonda aguardava o GET após o clique. A causa exata de o ID ter ficado inválido está [nao verificado]. `app/core/tests/smoke_feriado_chromium.js:88–106,181–211,227–232` · `app/core/tests/test_smoke_clique_ausencia_efeito.py:35–39,167–168`

**O POST real já tinha passado.** Antes de abrir o Chromium, o cliente Django confirmou `204`, o aviso de sucesso e o registro como `falta` aprovada. O traceback para na checagem de `motivo`, antes das asserções de efeito, chips e painel. `app/core/tests/test_smoke_clique_ausencia_efeito.py:132–146,161–182`

**Alcance do diff da PAR: [nao verificado].** A cópia não contém histórico Git para comparar com `main`. No código disponível, a edição passa pelo serviço de ausência, a lista e o painel consultam `turnos.cobre_parte_do_dia`, e a coluna Efeito e os chips usam o veredito por tipo e status do catálogo. O template dispara o reload e a base declara o favicon. O motor lê os pares C9, mas a participação desse trecho na execução observada está [nao verificado]. `app/ponto/views.py:2114–2121,2207–2210,2347–2360,2981–2990` · `app/ponto/services/dia_decidido.py:508–536` · `app/templates/ponto/ausencias.html:261–272` · `app/templates/base.html:9` · `app/ponto/motor_calculo_v2.py:578–585`

## 10/12 05:22 · sessao 1f46a0e1d4e0 · ATELA-PERGUNTA-PROPRIA-SEM-PAR · construtor · origem=Code

RESUMO: verde | proximo: Code confere o RED e repete as duas suites com Django | onde: app/core/tests/test_medida_turno_do_par.py:147

O censo real mediu **53 itens contra 52 registrados**. A única entrada, `estado_da_lampada`, veio da troca de leitores da c19. Houve zero saídas e zero derivações novas de turno na diferença medida. `_cabe_na_jornada_da_vespera` passou da posição 17 para a 18. Registrei a entrada com o comentário da c19. A comparação item a item está no [r.md](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-193658/app/r.md:7). [Classificação da diferença](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-193658/app/r.md:63) [nao verificado]

**RED e mutante.** A catraca existente falhou antes da edição. Retirar apenas a nova entrada de `COMPOSICAO_REGISTRADA` em memória, com o censo real ativo, reproduziu a falha `composicao mudou: registrar no MESMO commit`. [Asserção da catraca](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-193658/app/core/tests/test_medida_turno_do_par.py:529) [nao verificado]

- `test_medida_turno_do_par.py` inteiro deu `Ran 43 tests in 49.724s — OK`. Usei `unittest.TestCase` em memória porque o Python local não tinha `django.test`. A execução com Django fica [nao verificado]. [Importação da catraca](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-193658/app/core/tests/test_medida_turno_do_par.py:121)
- `test_c19_pergunta_propria.py` inteiro deu `Ran 8 tests in 0.526s — OK` via `unittest`. [Testes da c19](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-193658/app/ponto/tests/test_c19_pergunta_propria.py:33) [nao verificado]

LEI-AKITA: origem=app/core/tests/test_medida_turno_do_par.py:128, testemunha=app/core/medida_turno_do_par.py:447 e app/ponto/marcos.py:20, RED=app/core/tests/test_medida_turno_do_par.py:532, quem-mais-le=app/ponto/juiz_batida.py:297 e app/ponto/turnos.py:1648, juizes novos=0, padrao=n/a (instrumento)

## 10/12 05:16 · sessao 6384d497f462 · CONSTRUTOR-FORA-DA-VPS · leitura · origem=Code

[resposta retida: caminho_de_segredo -- nao se publica credencial nem caminho de segredo]

## 10/12 05:15 · sessao 49c55091dd6f · - · - · origem=Ronald (tmux)

[resposta retida: caminho_de_segredo -- nao se publica credencial nem caminho de segredo]

## 10/12 05:15 · sessao fe8f92dbdddc · - · - · origem=Ronald (tmux)

- O construtor exige `CODEX_OBRA`, `CODEX_PAPEL=construtor`, `--construtor` e uma worktree ligada ao mesmo `git-common-dir` do repo vivo, limpa no SHA de base. O titular executa o Codex localmente em `<wt>/app`, com acesso de escrita adicional a `<wt>/bin` e `taskset` no `TESTE_CPUSET`. `bin/codex_pergunta.sh:109-146`, `:549-553`, `:642-662`, `:736-741`, `:1018-1022`, `:1067-1082`; `bin/recursos.sh:37-41`.
- `main` fornece 4 vagas e 30 s de meta-trava. O kernel determina ocupação pelo `flock` em `vaga.k` e no diretório da worktree. O titular conserva os descritores e os passa ao executor. `vaga.k.json` é diagnóstico. Censo, pausa, log e portão de concorrência consultam o vivo. `bin/codex_vagas.conf:1-2`; `bin/codex_pergunta.sh:555-567`, `:664-702`, `:710-735`; `bin/codex_admissao.py:4-31`, `:249-268`, `:294-306`.
- Para mover, provisionar repo e worktree reais na pista, autenticação do Codex no host executor, decisão única de admissão preservando pausa/censo/portão e retorno verificável do diff, inventário e recibos pelo mesmo job/base. O login da VPS consta no histórico. Login da pista [nao verificado]. `app/docs/RELATO.md:4541-4542`; `bin/codex_health.sh:5-13`; `bin/codex_pergunta.sh:1023-1050`, `:1106-1138`, `:1170-1187`.
- O inventário lê Git e o sistema de arquivos inteiro, inclusive ignorados, e recusa se HEAD/gitfile mudarem ou a lease se perder. O retorno deve preservar o limite `logs/<OBRA>/final` do opus. `--encadeia` também exige commit por caminho e atualização de `PROXIMO.md`. `bin/codex_pergunta.sh:168-187`, `:254-260`, `:618-638`, `:1122-1138`, `:1184-1189`.
- Em falha local, EOF no pipe do wrapper encerra o grupo executor. O lock cai com o último descritor. Uma queda de conexão não comprova esse EOF no host remoto. Para o construtor futuro, estado desconhecido até reconciliar o mesmo job e seus locks, com worktree parcial preservada para o Code. `LEASE_PERDIDA` atual rc 3 impede copiar, commitar ou remover. `bin/codex_admissao.py:139-176`, `:249-254`, `:301-306`; `bin/codex_pergunta.sh:1127-1138`.
- `acorda.py` consome o mesmo portão, meta, pausa, vaga e titular. Candidatos pétreos incluem `codex_pergunta.sh`, `codex_admissao.py`, `codex_vagas.conf` se precisar mudar, `test_codex_pergunta.sh`, `test_codex_n_vagas.sh` e `test_acorda.sh`. O juiz inclui todo selo que nomeie elemento da lista na candidata ou base. `bin/acorda.py:116-179`, `:195-210`; `bin/codex_pergunta.sh:293-302`, `:347-357`; `bin/tests/test_acorda.sh:60-61`; `CLAUDE.md:239-246`.

## 10/12 05:14 · sessao 1984a3234cc6 · - · - · origem=Ronald (tmux)

- O cliente SSH usa `pista3` e `pista`, sonda `ping`/`estado`, prioriza a primeira vaga imediata e, sem vaga imediata, escolhe a menor espera estimada dentro do limite. Publica `HEAD` ou foto dos arquivos alterados de `app/` em `refs/pista/<sha>`, pede `pede SHA --only labels` e associa o job ao host e SHA pelo ID. Configuração efetiva do túnel e serviço remoto [nao verificado]. `bin/suite.sh:394,429,496-547,551-553,589-679`.
- Após aceite, `espera ID` e `log ID 1000000` vão ao mesmo host, com até três leituras. O certificador roda no chamador e confere SHA, camadas Docker comparadas às da VM, seleção e contagem da suíte inteira, `rc=0` e `oom=0`. `bin/suite.sh:685-770,788-809`, `bin/pista_certifica.sh:48-79,86-115`.
- Pista3 fora antes do aceite permite a pista 2. Pedido sem ID tenta a outra elegível. Esgotadas as opções, testes comuns permitem `ROTA VM` pela trava, enquanto pouso inteiro e ACORDA devolvem 71. Depois do ID, `espera` sem recibo final devolve 71 sem repetição. Pouso pode repetir em outra pista após recibo final apenas nas condições de infra elegíveis. Vermelho real, inclusive Chromium, devolve 1 sem repetir. `bin/suite.sh:385-410,637-656,688-748,766-809,813-831,886-896`.
- Selos, Ruff e etapas auxiliares ainda rodam no host chamador. O executor remoto precisaria da candidata inteira e metadados Git para a bateria `suite_impacto_host.sh`. A volta intermediária registra `testes_rc=71` no log, mas encerra como `VOLTA_VERMELHA`, rc 1. `bin/regua.sh:128-149`, `bin/suite_impacto_host.sh:5-58`, `bin/volta_intermediaria.sh:21-73`.
- Selos pétreos relevantes incluem `bin/tests/test_suite_rota_pista.sh:15`, `bin/tests/test_pista_certifica.sh:2`, `bin/tests/test_volta_intermediaria_rc.sh:4` e, para encadeamento, `bin/tests/test_acorda.sh:60-61`. O juiz classifica pelo conteúdo da base ou candidata. `bin/codex_pergunta.sh:293-302,347-357`.

_11290 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
