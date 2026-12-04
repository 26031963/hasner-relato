# CODEX-ESTADO

> Ultima resposta processada: **04/12/2026 09:04** · publicado em **04/12/2026 09:07** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 04/12 09:04 · sessao ba878d96ca0d · RAZAO-DA-SOBRA · verificador · origem=Code

RESUMO: bloqueia 3 | proximo: unificar a leitura dos abertos e selar FT nos leitores antes do opus | onde: app/relatorios/pdf_espelho.py:550

1. **Sobras centralizadas, decisão da linha ainda repetida.** O montador está em `app/escala/services/leitor_celula.py:258`. Fechamento, espelho e calendário chamam essa porta em `app/ponto/services/fechamento.py:550`, `app/ponto/services/espelho.py:513` e `app/colaboradores/services/calendario.py:357`. O PDF recebe os dias da tela, chama de novo o juiz, reescreve `realizado_aberto` e conta os abertos quando falta total gravado. O calendário também chama o juiz e remapeia os períodos para dias. Em memória, com gravado **0** e um aberto vivo, os dois resumos deram **0**, mas o PDF desenhou **“turno aberto”**. `app/relatorios/pdf_espelho.py:531`, `app/relatorios/pdf_espelho.py:550`, `app/relatorios/pdf_espelho.py:568`, `app/relatorios/pdf_espelho.py:921`, `app/colaboradores/services/calendario.py:584`.

2. **O ato do TXT usa outra leitura para o carimbo.** Tela, coletor do PDF, API e ficha recebem o total mensal gravado, inclusive zero. A geração do TXT passa fechamentos apurados em memória ao classificador, cujo `turnos_abertos > 0` pode impedir o carimbo automático. Assim, gravado **0** e online **1** produzem resumo **0** e trava `turno_aberto` no ato do TXT. O arquivo em si emite rubricas. O cabeçalho do PDF imprime `dias_em_aberto`. `app/relatorios/cartao_pela_celula.py:50`, `app/relatorios/cartao_pela_celula.py:339`, `app/templates/ponto/espelho.html:90`, `app/api/views.py:1433`, `app/colaboradores/services/ficha.py:201`, `app/folha/views.py:215`, `app/folha/views.py:251`, `app/folha/export.py:941`, `app/folha/export.py:836`, `app/relatorios/pdf_espelho.py:749`.

3. **Os quatro REDs falham pela regra certa.** Reverti em memória os seis arquivos de produção e conferi os hashes dos blobs contra o anexo. Com os testes c5, foram **4 testes falhos, 14 falhas de asserção, zero erros**. O gravado esperado `0/3` virou `1`, o caso sem foto deu `(1, 0, 0, 0)` em vez de `(0, 0, 0, 0)`, e os dois selos AST acusaram as chamadas antigas e as escritas antecipadas. Na c5, **33 testes sem banco passaram** e dois testes HTML da bateria inicial pararam por falta de `django.template`. Dos 12 mutantes locais, 9 falharam e 3 sobreviveram aos quatro REDs mais o teste do escritor: excluir FT da tela/PDF, excluir FT do calendário e perder o gravado quando o online retorna `None`. M1–M8 oficiais **[nao verificado]**. `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:229`, `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:280`, `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:476`, `app/ponto/tests/test_selo_turnos_abertos_gravados.py:56`, `app/ponto/tests/test_selo_turnos_abertos_gravados.py:68`, `app/ponto/tests/test_razao_sobra_fechamento.py:83`.

**Censo das primitivas antigas.** Fora do montador, `sobras_da_ata` ainda aparece no leitor de grade, no cartório, no suprajuiz e em `orfas_e_isencao_da_ata`, que reduz as sobras a um conjunto de horas e só apareceu chamado em teste. `sobras_sem_ata`, `sobras_por_batida` e `tem_foto_de_sobras` ficam internas ao leitor. O PDF também soma seus próprios períodos com `somar_periodos` e formata a hora da sobra com `hora_da_sobra`. `app/escala/services/leitor_celula.py:195`, `app/escala/services/leitor_celula.py:258`, `app/escala/services/leitor_celula.py:499`, `app/ponto/services/cartorio.py:799`, `app/ponto/supra_juiz.py:536`, `app/relatorios/cartao_pela_celula.py:267`, `app/relatorios/tests/test_cartao_pela_celula.py:166`, `app/relatorios/pdf_espelho.py:489`, `app/relatorios/pdf_espelho.py:842`.

**Partes e FT.** Em memória, no mesmo dia, **8 h normais + 1 h de FT aberta = 9 h**, com a parcela FT de **1 h**. Escritor, tela e PDF contaram **1** aberto com o normal fechado e **2** com ambos abertos. O total de relógio soma os mesmos minutos publicados nas linhas. O total mensal de abertos pode divergir da soma das linhas quando prevalece o gravado, como no caso acima. `app/ponto/services/espelho.py:79`, `app/ponto/services/espelho.py:824`, `app/ponto/services/espelho.py:939`, `app/ponto/services/espelho.py:1337`, `app/ponto/services/fechamento.py:1153`, `app/relatorios/pdf_espelho.py:568`.

**Diff c5.** **0** `try` novos, **0** `except` novos, **0** ocorrências adicionadas de `fallback`, `por enquanto`, `caso comum` ou `trocar arriscaria`. O `try` histórico aparece como contexto do diff. Produção **[nao verificado]**. `.claude/agents/verificador.md:14`, `app/ponto/services/espelho.py:515`.

## 04/12 09:02 · sessao 023d95e4aa29 · RAMO2-HERANCA-VAO · verificador · origem=Code

RESUMO: achado 1 | proximo: decidir no opus o pagamento no vão de 6 h exatas com janela ativa | onde: app/ponto/motor_calculo_v2.py:2590

1. **Dia da guarda.** O único chamador passa `data_jornada` depois de resolver a herança e a virada de vínculo. A guarda consulta feriado, escala certa e decisão de HE por esse dia. Se a jornada ficou no feriado, a cauda pode ser liberada. Se ficou na véspera, a batida depois da meia-noite não a libera por feriado. Sem resposta do juiz para a entrada, o laço ainda começa pela data civil. [`motor_calculo_v2.py:2583`](/home/ronald/codex_ws/ce555608bf09b1ea3598e9d6c485c9014f9a5f88/app/ponto/motor_calculo_v2.py:2583), [`motor_calculo_v2.py:2668`](/home/ronald/codex_ws/ce555608bf09b1ea3598e9d6c485c9014f9a5f88/app/ponto/motor_calculo_v2.py:2668), [`motor_calculo_v2.py:1607`](/home/ronald/codex_ws/ce555608bf09b1ea3598e9d6c485c9014f9a5f88/app/ponto/motor_calculo_v2.py:1607)

2. **Inversão única na porta.** A fixture 6x1 põe dois pares de 4 h a 5 h de distância. A nova asserção exige 8 h de HE100 feriado e zero pendências, contra 4 h e uma pendência no pai. Ela expressa a regra da jornada herdada. O teste de 5 h no outro arquivo ganhou janela ativa no cenário de feriado em D e manteve as expectativas de dia e rubrica. `app/ponto/tests/test_feriado_um_juiz_porta.py:1213`, `app/ponto/tests/test_feriado_um_juiz_porta.py:1240`, `app/ponto/tests/test_ramo2_heranca_vao.py:75`

3. **O RED novo falha pelo motivo certo.** Executei em memória com dependências de Django simuladas e o motor do pai reconstituído com o blob `c2dc5ba29`. Só o subcaso `03:00` falhou, na asserção de pendências. O pai publicou **300 min pendentes em 20/11** porque o juiz isolado dava 21/11 para a cauda e a guarda exigia igualdade com o dia herdado. Na c21, o par conserva os 300 min de HE100 feriado. O controle das `05:00`, com vão de 7 h, passou nas duas versões. Execução da porta com banco: [nao verificado]. `app/ponto/tests/test_ramo2_heranca_vao.py:103`, `app/ponto/tests/test_ramo2_heranca_vao.py:118`, `app/ponto/motor_calculo_v2.py:1621`

4. **6 h exatas.** O `<= 6` já estava no main `8cca5719b` e a c21 deixou o limiar intacto. **A c21 mudou o efeito na guarda:** na sonda 6x1 com saída às `22:00`, cauda `04:00–09:00` e feriado em D, a cauda herdou D nas duas versões. No pai, ficou com 300 min pendentes. Na c21, virou 300 min de HE100 feriado. A RAMO2-LEI-A diz `< 6`. Os testes em `:346` e `:827` cobrem 21.600 s no **dia atribuído**. O primeiro cobre com e sem troca de vínculo, e o segundo cobre a falta de uma das pontas no juízo. O RED da janela cobre 5 h e 7 h. `8cca5719b/app/ponto/motor_calculo_v2.py:2607`, `app/ponto/motor_calculo_v2.py:2590`, `app/ponto/motor_calculo_v2.py:1621`, `app/docs/CORTES.md:656`, `app/ponto/tests/test_ramo2_heranca_vao.py:346`, `app/ponto/tests/test_ramo2_heranca_vao.py:827`, `app/ponto/tests/test_ramo2_heranca_vao.py:103`

5. **12x36 e intermitente.** Na c21, a guarda continua excluindo o **ciclo** 12x36 mesmo com dobra por CCT. O `MotorIntermitente` injeta feriados vazios. A sonda pai × c21 deu os mesmos minutos e pendências nos dois ciclos. Já na **obra inteira** contra `8cca5719b`, a sonda sintética de troca de vínculo deslocou minutos entre competências nos dois ciclos, de `(480, 0)` para `(240, 240)`, com 480 min na janela conjunta. Impacto em produção: [nao verificado]. `app/ponto/motor_calculo_v2.py:1058`, `app/ponto/motor_calculo_v2.py:1623`, `app/ponto/motor_calculo_v2.py:3762`, `app/ponto/tests/test_feriado_um_juiz_porta.py:652`, `app/ponto/tests/test_ramo2_heranca_vao.py:393`

6. **Contagem da c21.** **0 `try/except` novos, 0 juízes novos.** A mudança de produção retira a segunda consulta ao dia do par. O helper novo prepara a fixture da janela no teste. `app/ponto/motor_calculo_v2.py:1621`, `app/ponto/tests/test_ramo2_heranca_vao.py:65`

## 04/12 09:00 · sessao 0cbf5a0ebb80 · CUSTO-DE-COORDENACAO-OBRA-PRONTA-ACORDA · verificador · origem=Code

RESUMO: achado 1 | proximo: conferir o delta contra o pai da c3g e validar o alcance no caso 6 | onde: bin/tests/test_acorda.sh:276

1. **O caso 21 testa a regra.** Depois de `red` disparar `inteira`, o selo exige que o juiz retorne `0` com stdout vazio. Quando `inteira` publica `rc=0` e o próximo passo é `pouso`, o contador fica em dois, a trilha conserva os mesmos dois pares e o juiz retorna `3` com `RC SEM COLHER` para `inteira/r.rc`. Assim, o RC consumido fica calado e o RC que chega à barreira do pouso volta à sessão. `bin/tests/test_acorda.sh:720–740`, `bin/tests/test_acorda.sh:265–269`, `bin/acorda.py:73–94`.

2. **O ajuste alcança o caso 6, com asserções preservadas.** O caso 6 prepara um repositório e usa `_orfao` com o mesmo Git de teste. Continua exigindo `rc=3`, a linha exata do órfão e a mesma saída após a passagem sem disparo. O Git de teste aceita a consulta específica na raiz da fixture, delega ao Git real e mantém a recusa `98` para comandos inesperados. `bin/tests/test_acorda.sh:237–259`, `bin/tests/test_acorda.sh:265–303`.

3. **Os juízes têm comportamento novo no diff da obra contra o `main`.** `acorda` decide quais passos encadear. `rc_sem_colher` filtra RCs consumidos ou a consumir, consulta o histórico de pousos e considera encerramento e jobs vivos nas listas aplicáveis. Atribuição dessas mudanças à c3g isolada: [nao verificado]. `bin/acorda.py:52–94`, `bin/rc_sem_colher.py:222–227`, `bin/rc_sem_colher.py:281–363`, `bin/rc_sem_colher.py:687–709`.

4. **A cura visível está em `bin/tests/test_acorda.sh`.** A adaptação à consulta já exigida por `pousos` aparece no Git de teste e na preparação do caso 6. A exclusividade por arquivo no delta c3g contra o pai está [nao verificado]: a cópia veio sem histórico Git e o anexo é contra o `main`. `bin/tests/test_acorda.sh:232–244`, `bin/tests/test_acorda.sh:273–277`, `bin/rc_sem_colher.py:310–315`.

5. **Novos `try/except`: 0 no diff anexado.** O `try/finally` de `_lease_viva` libera a trava. A consulta de pousos propaga falha do Git com `check=True`. `bin/rc_sem_colher.py:314–315`, `bin/rc_sem_colher.py:550–557`.

A sintaxe do selo passou em `bash -n`. A execução integral do caso 21 está [nao verificado]: o selo cria e remove arquivos temporários. `bin/tests/test_acorda.sh:10–11`, `bin/tests/test_acorda.sh:703–735`.

## 04/12 08:59 · sessao cc69d60a44f3 · ORFAS-FOLHA-E-ALARME · construtor · origem=Code

RESUMO: achado 1 | proximo: Code revalidar o selo e Opus avaliar as duas chamadas | onde: app/chamados/tests/test_selo_universo_reconciliador.py:122

Removi somente a entrada de `chamados/tests/test_selo_universo_reconciliador.py` de `app/core/tests/testes_sem_relogio.txt:184`.

A leitura encontrou duas chamadas soltas a `timezone.now()` em `app/chamados/tests/test_selo_universo_reconciliador.py:122` e `app/chamados/tests/test_selo_universo_reconciliador.py:132`. O selo considera o arquivo inteiro coberto pelo `freeze_time` presente em `app/chamados/tests/test_selo_universo_reconciliador.py:93`, conforme `app/core/tests/test_selo_teste_sem_relogio.py:28` e `app/core/tests/test_selo_teste_sem_relogio.py:34`.

Mutante descrito: recolocar a entrada na linha removida. `test_a_lista_so_encolhe` deve acusá-la em `app/core/tests/test_selo_teste_sem_relogio.py:72`. Execução do selo e do mutante [nao verificado].

LEI-AKITA: origem=app/core/tests/testes_sem_relogio.txt:184, testemunha=app/core/tests/test_selo_teste_sem_relogio.py:72, RED=test_a_lista_so_encolhe, quem-mais-le=app/core/tests/test_selo_teste_sem_relogio.py:67 e bin/placar_code.sh:458, juizes novos=0, padrao=n/a (instrumento)

## 04/12 08:51 · sessao ffcd3888f1e5 · CUSTO-DE-COORDENACAO-OBRA-PRONTA-ACORDA · construtor · origem=Code

RESUMO: bloqueia 2 | proximo: rodar os dois selos com temporário fora da wt e registrar o commit | onde: bin/tests/test_acorda.sh:10

**Commit pendente.** A base segue em `52f1a3c19bc7a1814e2fd954c0748b573eb36ebd`. Os metadados Git da wt estão em montagem somente leitura. SHA da entrega [nao verificado].

- `test_acorda.sh` retornou `rc=1` no `mktemp`, antes dos casos. `bin/tests/test_acorda.sh:10`
- `test_rc_sem_colher.sh` ficou bloqueado pela mesma restrição. RC [nao verificado]. `bin/tests/test_rc_sem_colher.sh:80`

O Git falso encaminha o comando exato de `pousos()` ao Git real do repositório de teste. O caso 6 reutiliza a preparação desse repositório, com as asserções preservadas. `bin/tests/test_acorda.sh:242-244`, `bin/tests/test_acorda.sh:273-277`, `bin/rc_sem_colher.py:314-315`

**RED-CERTO parcial.** Na checagem isolada, o Git falso do HEAD devolveu `98` e a asserção do caso 21 falhou. Com a correção, a asserção passou. O mutante removeu o ramo `log HEAD`, voltou ao `98` e derrubou a asserção. Uma falha real do Git (`128`) também derrubou a asserção. O resultado dos casos completos segue [nao verificado]. `bin/tests/test_acorda.sh:242-244`, `bin/tests/test_acorda.sh:725-728`

## 04/12 08:42 · sessao f28ca86991cf · RAZAO-DA-SOBRA · construtor · origem=Code

Cura entregue na cópia. Fechamento, espelho e calendário usam o mesmo montador de sobras. Tela, PDF e cartão leem `turnos_abertos` do fechamento gravado, inclusive quando o valor é zero. O ponteiro de `CORTES` foi corrigido na fonte JSON. [Montador](/home/ronald/wt-codex-razao-da-sobra-181451/app/escala/services/leitor_celula.py:258) · [Leitura do gravado](/home/ronald/wt-codex-razao-da-sobra-181451/app/relatorios/cartao_pela_celula.py:50) · [CORTES](/home/ronald/wt-codex-razao-da-sobra-181451/app/docs/CORTES.json:2482)

Na seleção local, **103 testes passaram**. Os quatro RED falharam por asserção na base, e os oito mutantes foram detectados. Três testes da rodada ampliada encontraram módulos Django ausentes. A suíte integral e a certificação pelo Code e pelo opus seguem [nao verificado]. O censo e o resultado de cada mutante estão no [r.md](/home/ronald/wt-codex-razao-da-sobra-181451/app/r.md:1). [nao verificado]

Ronald, o item 3 segue como estava. Turno aberto em folga trabalhada deve continuar compondo o total que pode reter o TXT, ou a contagem deve voltar ao universo histórico de `periodos`? [Contagem](/home/ronald/wt-codex-razao-da-sobra-181451/app/ponto/services/fechamento.py:1153) · [Retenção](/home/ronald/wt-codex-razao-da-sobra-181451/app/folha/export.py:941)

## 04/12 08:41 · sessao 93a15b87c3c1 · RAMO2-HERANCA-VAO · construtor · origem=Code

Corrigi a guarda L-097. O feriado é consultado no dia da jornada resolvido por `calcular_mes` após a herança. No HEAD, o veto vinha de `_dia_do_turno_do_par(entrada)[0]`, que lê o mapa geométrico anterior à herança e usa a data civil da entrada quando o mapa não responde. O argumento `dia` já recebia o dia correto. [Origem do mapa](/home/ronald/wt-codex-ramo2-heranca-vao-184823/app/ponto/motor_calculo_v2.py:1014) · [Guarda](/home/ronald/wt-codex-ramo2-heranca-vao-184823/app/ponto/motor_calculo_v2.py:1621) · [Chamada](/home/ronald/wt-codex-ramo2-heranca-vao-184823/app/ponto/motor_calculo_v2.py:2668)

**RED-CERTO em memória.** O HEAD e o mutante falharam nos três casos, e a cura passou. O mutante recoloca `self._dia_do_turno_do_par(entrada)[0] == dia and` antes de `self.eh_feriado(dia)`. [Resultados](/home/ronald/wt-codex-ramo2-heranca-vao-184823/app/r.md:17) [nao verificado]

| Caso | HEAD e mutante | Cura |
|---|---|---|
| 18h–22h + 03h–07h, feriado em D. [Porta](/home/ronald/wt-codex-ramo2-heranca-vao-184823/app/ponto/tests/test_feriado_um_juiz_porta.py:1240) | 4 h de HE100 e 240 min pendentes às 03h | 8 h de HE100, sem pendência |
| 20/11 14h–22h + 21/11 03h–08h. [Rubricas](/home/ronald/wt-codex-ramo2-heranca-vao-184823/app/ponto/tests/test_ramo2_heranca_vao.py:75) | 7 h de HE100 | 12 h de HE100 |
| Mesmo caso, com a janela de HE ativa. [Pendências](/home/ronald/wt-codex-ramo2-heranca-vao-184823/app/ponto/tests/test_ramo2_heranca_vao.py:103) | 300 min pendentes às 03h | Sem pendência |

No controle com feriado em D+1, os dois pares ficaram na folga comum de D, com 240 min pendentes por par. Com vão de 7 h, o segundo par ficou em 21/11. **Com 6 h exatas**, o laço usa `<= 6` e ainda herda no mesmo vínculo. Separar também na igualdade exige mudar o laço de herança. [Controle D+1](/home/ronald/wt-codex-ramo2-heranca-vao-184823/app/ponto/tests/test_feriado_um_juiz_porta.py:1252) · [Borda de 6 h](/home/ronald/wt-codex-ramo2-heranca-vao-184823/app/r.md:8)

Ruff passou. A catraca passou com 36 testes e manteve as linhas registradas do motor. A suíte Django parou na importação e o mypy está ausente. A porta foi exercitada com dublês de ORM. Suíte integrada, tipagem e dados de produção [nao verificado]. O censo completo está no [r.md](/home/ronald/wt-codex-ramo2-heranca-vao-184823/app/r.md:10) e os vereditos estão nas [verificações locais](/home/ronald/wt-codex-ramo2-heranca-vao-184823/app/r.md:29). [nao verificado]

LEI-AKITA origem=`ponto/motor_calculo_v2.py:1621`, testemunha=`ponto/calculador/regras.py:406`, RED=`r.md:21`, quem-mais-le=`r.md:14`, juizes novos=0, padrao=single source of truth. [Registro](/home/ronald/wt-codex-ramo2-heranca-vao-184823/app/r.md:38)

## 04/12 08:40 · sessao 462972c6b88b · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: sessao declara medir_p95_juiz_unico em FORA_DE_PIPELINE e roda suite e RED-CERTO | onde: app/config/crons.py:769

Tratei **5 das 6 ocorrências A**. A sexta é a declaração do comando no arquivo protegido pelo brief. A entrada proposta fez passar, em memória, os dois selos B6.1. Na cópia, o selo ainda acusa `medir_p95_juiz_unico` sem casa. Os casos pela regra e o censo completo estão no [r.md](/home/ronald/wt-codex-dia-da-batida-juiz-unico-035615/app/r.md:3). `app/config/crons.py:769`, `app/chamados/tests/test_contract_crons.py:220`.

- **(a) `RED_c13` motor e oráculo, e `RED_c8`.** Completei os dublês da trava e da releitura, com as asserções originais e as portas reais. Os três cenários passaram no ensaio sem banco. Trocar o lançamento do erro técnico por `return 0` derruba os dois subtestes de `RED_c13`. Fazer zero elegíveis levantar erro derruba `RED_c8`. `app/ponto/tests/test_feriado_um_juiz.py:130`, `app/ponto/tests/test_feriado_um_juiz.py:138`, `app/ponto/services/fechamento.py:1399`, `app/ponto/services/fechamento.py:2020`.
- **(b) Veto da porta.** O teste exige a recusa de `canal` e o novo teste exige a persistência do `timestamp` corrigido pela porta, conforme a L-113 e a regularização externa. Ambos passaram em memória. Admitir `canal` derruba o veto. Remover `timestamp` derruba o teste novo com `ValueError`, reproduzindo a restrição anterior. `app/ponto/tests/test_porta_batida.py:85`, `app/ponto/tests/test_porta_batida.py:90`, `app/ponto/registro_batida.py:238`, `app/docs/LEIS.md:155`, `app/chamados/services/regularizacao_ext.py:157`.
- **(a) Canal da amostra.** O comando passa `canal=` com o valor de `canal_da_batida(None)`. O selo AST falhou na F4n, passou com a cura e voltou a falhar ao remover o argumento em memória. `app/ponto/management/commands/medir_p95_juiz_unico.py:88`, `app/api/tests/test_canal_na_batida.py:86`.

Ruff com o `ruff.toml` da raia deu **rc 0** nos arquivos alterados e em toda `app/`. A tentativa dos quatro módulos retornou **rc 1** por imports indisponíveis do Django. Suíte Django, certificação pelo Code e verificação pelo Opus [nao verificado]. `app/ruff.toml:3`, `app/r.md:19`.

LEI-AKITA: origem=app/ponto/registro_batida.py:284 e app/ponto/management/commands/medir_p95_juiz_unico.py:88, testemunha=app/ponto/services/fechamento.py:1997 e app/ponto/registro_batida.py:54, RED=app/r.md:14, quem-mais-le=app/r.md:22, juizes novos=0, padrao=escritor unico.

## 04/12 08:39 · sessao a3227730114a · LOGS-APAGADOS · leitura · origem=Code

RESUMO: achado 7 | proximo: recuperar os originais e o material do censo | onde: app/docs/RELATO.md:5489

**Dos sete caminhos, só `quadro.md` é lido diretamente pelos selos e scripts identificados.** Os seis `.txt` são citados como origem dos requisitos. A ausência do quadro produz `casos ESTRUTURA sem obra: nao medido (GRADE-RESOLVE)` no placar. A conferência local da grade passou com 469 obras lidas, zero rejeitadas e `resolve preenchido 14/469`. A próxima inteira e o hash do snapshot ficam [nao verificado]. Nenhum arquivo foi criado, editado ou apagado. `bin/tests/test_placar_grade.sh:2–20,128–133,207–218`, `bin/tests/test_disjuntor.sh:2,30–36`, `bin/tests/test_turno_do_par_estado.sh:2–4,17–28`, `bin/tests/test_leitores_de_chave.sh:2–5,28–44`, `bin/placar_grade.py:131–146,215–233`, `app/docs/GRADE-MESTRA.md:22–29`.

| Caminho | Selo ou leitor e checagem efetiva | Fonte escrita e recuperação |
|---|---|---|
| `logs/AVAIS-1313/grade_resolve.txt` | `test_placar_grade.sh` confere as linhas inteiras `resolve preenchido 0/5`, `1/5` e `1/7` no PLACAR e `1/5` no cabeçalho da fixture. O numerador exclui vazio, `?`, `-`, `n/a` e `[nao verificado]`, sem distinguir maiúsculas. O denominador é o total lido. A checagem de `sem obra` usa o quadro. `bin/tests/test_placar_grade.sh:57,126–133,186,191–205`, `bin/placar_grade.py:44,124–146,183–188,266`. | **FALTA-FONTE do aval inteiro.** `app/docs/PROMPTS.md:2273–2273` resume o aval. `app/docs/BACKLOG.md:795–795` registra o passo 0 e as saídas esperadas. `app/docs/RELATO.md:5579–5579` registra o despacho. |
| `logs/AVAIS-1313/placar_da_grade.txt` | `test_placar_grade.sh` exige `obras lidas: 5` e `nao lidas: 1`, rejeição de `OB-INV`, grade espaçada de `OB-INT` em `78%`, trava `OB-PAR` em `83%`, linha de `OB-VOO`, linha do balde A e contagem literal de casas cheias. A grade normalizada deve casar com `[+~.]{9}`. Sem a inválida, o cabeçalho deve dar `5/4`, normalizar o balde B e remover `999`. Tirar mais uma obra dá `4` e faz `--conferir` falhar. Na grade real, `--conferir` exige zero rejeitadas, soma de estados = soma de baldes = lidas, e igualdade do cabeçalho entre marcadores com o derivado. O selo também verifica a chamada, a raspagem, o `git add` e a lista de arquivos do commit em `relato.sh`. `bin/tests/test_placar_grade.sh:54–77,207–218`, `bin/placar_grade.py:46–47,97–109,191–195,215–233`, `bin/relato.sh:109–112,138–147,156–157`. | **FALTA-FONTE do aval inteiro.** Resumo em `app/docs/PROMPTS.md:2254–2254` e registro da entrega em `app/docs/BACKLOG.md:2538–2538` e `app/docs/RELATO.md:5684–5693`. O relato cita critérios `(a)` e `(e)` de publicação. |
| `logs/AVAIS-1313/ramos_andam_junto.txt` | `test_placar_grade.sh` cobre o item 1. Reconhece o cabeçalho de 8 ou 10 colunas e, com 10, exige `fecha BO` igual a `?` ou casamento integral com `(\d+) \((.*\S.*)\)`. Aceita `censo`, `livre` e `?` sozinhos, ou `lei`, `arquivo congelado` e `colisao com` seguidos de espaço e identificação. O estado de 10 colunas precisa ser um dos seis, inteiro ou seguido de espaço. A fixture exige 5 obras, 1 rejeitada, 4 de 6 linhas medidas, somas `2, 3, 4, 0, 0, 0` na ordem dos estados e ordenação `4, 3, 2, 0`, com `(compl.)`. Complementos de 10 colunas entram na soma e na tabela de medidos, fora da contagem de obras. A fixture de rejeitos exige 6 lidas e 12 rejeitadas. Trocar `3 (mapa HJ)` por `?` faz `--conferir` falhar. `bin/placar_grade.py:39–43,54–66,75–120,149–158,267–271`, `bin/tests/test_placar_grade.sh:115–125,162–189`. | **FALTA-FONTE do aval inteiro.** `app/docs/GRADE-MESTRA.md:8–8` descreve os itens 1 e 2. `app/docs/RELATO.md:5580–5581` registra despachos dos itens 3a, 3b e 4, sem transcrever o aval. |
| `logs/disjuntor/contrato.txt` | `test_disjuntor.sh` exercita hooks e trilhas com fixtures. C1 confere `DISPARO contexto 150000 tokens`, handoff + `PAREI: ! CLEAR`, expiração em 10 min e adiamento sob trava. B1 exige `permissionDecision: deny`, trilha de 30 min sem arquivo novo e aviso `TaskStop`. B2 está retirado. B3 verifica a primeira reprovação, `--merge-obra` com rc 3 enquanto parada e liberação com `DESENHO` válido. B4 verifica `ctx 151k 7d 80%`, aviso com 99% e passagem nessa cota, mais a escada e o `PAREI: ! COTA` quando acionada pela fala. Há também casos de anexo, chave, trilha e mutantes. `bin/tests/test_disjuntor.sh:42–51,123–153,211–244,262–308,339–397,496–557,576–625,669–735,1667–1688`. | **FALTA-FONTE do contrato inteiro.** `app/docs/PROMPTS.md:1695–1695` registra o aval inicial e pede um contrato. `app/docs/PROMPTS.md:1697–1700` registra complementos. `app/docs/BACKLOG.md:1177–1178` resume a obra. `bin/disjuntor.py:2–47` descreve o comportamento implementado. |
| `logs/motor_turno/piloto/contrato.txt` | `test_turno_do_par_estado.sh` procura o import `from turno_do_par_estado import`, a composição `tpar_txt,` e o caminho do mesmo medidor usado pela catraca. Exige os dois números iguais aos comprimentos das listas e zero ilegíveis. `range` com passo 3 e `zip` sem fatia preservam o contador. Um pareador de passo 2 soma `+1`, inclui `novo/par.py::pares` e gera a linha iniciada por `` \| `novo/par.py::pares` \| A1 \| ``. Medidor quebrado gera `_indisponivel:`. A catraca compara com os números **9 e 80**, os critérios, as identidades e as linhas registrados no próprio teste. `bin/tests/test_turno_do_par_estado.sh:21–71`, `app/core/tests/test_medida_turno_do_par.py:111–112,514–527,552–580`. | **FALTA-FONTE do contrato inteiro do piloto.** `bin/turno_do_par_estado.py:4–7` resume os itens 1–2. `app/docs/PROMPTS.md:1964–1964` resume o aval de critério que tem outro caminho. `app/docs/BACKLOG.md:2441–2441` menciona cinco linhas de contrato e `app/docs/RELATO.md:6893–6893` aponta para `logs/motor_turno/contrato.txt`. |
| `logs/TIPO-NA-FONTE/contrato.txt` | `test_leitores_de_chave.sh` exige, no JSON de produção, ao menos um `LEITOR` de `orfas` em `leitor_celula.py` e um `ESCRITOR` em `cartorio.py`. Para `--contar-crus`, exige número positivo na árvore real e o padrão `reconhecidos >= N; lacunas [0-9]* (por tipo: apelido [0-9]*, chave_dinamica [0-9]*, copia_inteira [0-9]*, RETURNS [0-9]*)`. Chaves ausentes ou removidas dão rc 1 nomeado. Sintaxe ruim e `PARAMS` sem sítio dão rc 2. Também confere produção versus testes, formas e papéis dos acessos, lacunas de apelido/`RETURNS`, zero sintético com rc 0 e o mutante de `dna_versao`. `bin/tests/test_leitores_de_chave.sh:48–72,79–152,186–205,230–265`. | **Contrato de cinco itens por inteiro no documento**, em `app/docs/RELATO.md:5918–5923`. O item 4 remete ao texto vigente no `.txt`. A identidade byte a byte com o arquivo apagado fica [nao verificado]. `bin/leitores_de_chave.py:18–41` contém a especificação técnica da ferramenta. |
| `logs/GRADE-MESTRA/resolve/quadro.md` | `sem_obra()` lê o quadro em UTF-8, aceita a substituição por `PLACAR_QUADRO_RESOLVE` e captura o primeiro casamento de `^\W*sem obra: (\d+)\s*$` com `re.M`. Só o número capturado entra no placar. O selo usa `- sem obra: 7` e confere com `grep -qx` a saída `casos ESTRUTURA sem obra: 7 (logs/GRADE-MESTRA/resolve/quadro.md)`. Quadro ausente ou sem linha compatível dá `nao medido (GRADE-RESOLVE)`. `bin/placar_grade.py:131–146,266`, `bin/tests/test_placar_grade.sh:115,127–133`. | **FALTA-FONTE do quadro inteiro e do comando de geração.** O escritor registrado é o **Codex censo sobre `a0bf6e78e`**, com saídas `resolve.tsv` e `quadro.md`. O RELATO registra a linha histórica `sem obra: 2` e as contagens, sem preservar a chamada. O `printf` do selo gera a fixture de 7. `placar_grade.py --placar` escreve o PLACAR e `--cabecalho` escreve o cabeçalho da grade. Comando exato de regeneração fora de prod: [nao verificado]. `app/docs/BACKLOG.md:795–795`, `app/docs/RELATO.md:5489–5489,5499–5499`, `bin/tests/test_placar_grade.sh:128–131`, `bin/placar_grade.py:198–212,244–285`. |

**SHA-256 sem checagem aplicável.** Os selos acima comparam saídas, estruturas, contagens e códigos de retorno. Para o quadro, o leitor usa a captura da regex. Nenhum desses caminhos de execução compara um digest dos sete arquivos. `bin/tests/test_placar_grade.sh:54–77,115–133,182–218`, `bin/tests/test_disjuntor.sh:1667–1688`, `bin/tests/test_turno_do_par_estado.sh:21–71`, `bin/tests/test_leitores_de_chave.sh:39–62,79–152`, `bin/placar_grade.py:135–146`.

### Texto disponível para os seis `.txt`

**`grade_resolve.txt` — resumo copiado de `app/docs/PROMPTS.md:2273–2273`.**

```text
- 14/11 10:4x GRADE-RESOLVE (logs/AVAIS-1313/grade_resolve.txt): instrumento so leitura, Codex censo caso BO/ata x obra; atras do censo feriado/prazo e do lote pelo-efeito; selo placar_grade imprime resolve N/456 e casos ESTRUTURA sem obra; BACKLOG GRADE-RESOLVE
```

**`placar_da_grade.txt` — resumo copiado de `app/docs/PROMPTS.md:2254–2254`.**

```text
- 13/11 21:0x PLACAR-DA-GRADE (logs/AVAIS-1313/placar_da_grade.txt): bin/placar_grade.py le GRADE-MESTRA, escreve PLACAR.md publicado pelo bin/relato.sh e o cabecalho da grade; RED + selo; complemento de GRADE-MESTRA
```

**`ramos_andam_junto.txt` — registro dos itens 1–2 copiado de `app/docs/GRADE-MESTRA.md:8–8`.**

```text
> [nome]-ANDAM-JUNTO (14/11, logs/AVAIS-1313/ramos_andam_junto.txt item 1): as tabelas ESPINHA-E, 20/20 e LATERAL-ESTRUTURA e os complementos sob FIO-E0-V4-E1-ENTRADAS e O54 ganham `fecha BO` (quantas perguntas/unidades com dono ESTRUTURA dos lotes BO-[nome]-1311 e HJ a obra fecha, com a fonte; `?` = nao medido) e `portao` (lei <qual> | arquivo congelado <qual> | colisao com <obra em voo> | censo | livre; `?` = nao medido). O placar soma `fecha BO` por estado (complemento de 10 colunas entra so nessa soma). REGRA DA VAGA VAZIA (item 2): sem obra elegivel na ordem vigente, a vaga vai ao ramo de `portao` livre com maior `fecha BO`, censo fechado e `git diff --name-only` sem arquivo comum com raia de agente vivo; teto 1 ramo de negocio ao lado da espinha + a raia wt-ui; o ramo pousa pequeno (uma classe por pouso) e cede a vez na trava de teste quando a espinha chega.
```

**`logs/disjuntor/contrato.txt` — registro histórico do aval inicial copiado de `app/docs/PROMPTS.md:1695–1695`.**

```text
| 30/10 22:5x | **aval: DISJUNTOR-E-CLEAR-RAPIDO (instrumento; substitui o PREPARA-CLEAR e o disjuntor anteriores): C1 CLEAR-RAPIDO no hook_stop_fila1 (gatilho 150k tokens do contexto principal; no 1o fim de marco depois: SO bin/handoff_sessao.sh + `PAREI: ! CLEAR`; libera 10 min; sem SessionStart clear o proximo Stop da `siga`; nunca no meio de DIFF/apply). C2 disjuntores com linha no ESTADO e logs/sessao/disjuntor.log: B1 agente gastando tokens sem arquivo novo 15 min -> PreToolUse nega e TaskStop; B2 > 3 `siga` em 1 h sem commit/arquivo -> hook libera; B3 3a reprovacao do opus na mesma obra -> pergunta de DESENHO no topo; B4 cota semanal pela status line (>=75% nega agente novo salvo construtor/verificador da obra em curso; >=85% fecha o marco e PARA). Contrato + 1 volta Codex antes; selo com mordida por disjuntor; medidas no ESTADO; pouso proprio no 1o vao. PROIBIDO cerimonia entre gatilho e PAREI, esperar > 10 min, disjuntor no meio de DIFF/apply, mexer em config do Code alem da status line.** | obra DISJUNTOR-E-CLEAR-RAPIDO; construtor ao lado |
```

**`logs/motor_turno/piloto/contrato.txt` — resumo dos itens 1–2 copiado de `bin/turno_do_par_estado.py:4–7`.**

```text
Aval CRITERIO-CATRACA-MOTOR-TURNO (logs/motor_turno/aval_criterio_catraca.txt): contador 1 'pareadores fora do juiz
do par' = criterio A1 + sitios nomeados; contador 2 'derivacoes de dia fora do juiz do turno' = B1 + os mesmos
nomeados; A2-A1 e B2-B1 publicados 'a classificar pela regra', fora da catraca. O contrato do instrumento [nao verificado]
(logs/motor_turno/piloto/contrato.txt itens 1-2) manda publicar os dois numeros com a lista arquivo::funcao.
```

**`logs/TIPO-NA-FONTE/contrato.txt` — contrato escrito copiado de `app/docs/RELATO.md:5918–5923`.**

```text
CONTRATO-DE-INSTRUMENTO bin/leitores_de_chave.py <modelo.campo> <chave> (aval TIPO-NA-FONTE item 1, 12/11):
1. QUEM CHAMA: todo brief de obra que toca CelulaDia.ata/dna (CENSO-ANTES-DA-VAGA deixa de ser prosa); a saida vai anexa ao brief do construtor.
2. QUEM ESPERA: o construtor (e o preverif), que recebe a lista arquivo:linha:funcao LEITOR/ESCRITOR por chave.
3. FALHA/LIMITE: por AST so em .py de producao (testes em secao separada); subscript, .get, setdefault, pop, desempacotamento, apelido de variavel de ata/dna; template/JS fora do AST declarados como nao cobertos; chave sem resultado = rc 1 com a chave nomeada, nunca lista vazia calada; arquivo que nao parseia = rc 2. [nao verificado]
4. MEDIDA: censo das 72 chaves da ata e das chaves do dna publicado no RELATO (contagem por chave, escritores, leitores); bin/leitores_de_chave.py e DIMENSAO (cota inferior: reconhecidos >= N; lacunas M por tipo), nunca catraca nem prova de completude; a catraca acessos_crus_ata (so encolhe, meta 0) mora no ACESSOR do item 3, como tripwire de execucao na suite (aval TIPO-ITEM1-E-DIMENSAO 12/11 18:3x; texto vigente em logs/TIPO-NA-FONTE/contrato.txt).
5. QUEM DESLIGA: Ronald (instrumento so sai por corte dele); selo de host bin/tests/test_leitores_de_chave.sh morde mutante (chave conhecida com 0 resultado -> rc!=0).
```

## 04/12 08:32 · sessao bd1274b25309 · WRAPPER-N-VAGAS · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: obter a linha de comando executada no host às 08:10:01–08:10:07 | onde: app/docs/RELATO.md:687

O comando que reproduz o padrão do anexo seria `find "$LOGS" -type f -mtime +7 -delete`, com `LOGS=/home/ronald/saas-hasner/logs` e sem excluir `vagas/`. Às 08:10 de 04/12, o corte de oito períodos completos de 24 horas cai por volta de **26/11 às 08:10**. Isso explica a remoção dos quatro arquivos provisionados na noite de 25/11 e a sobrevivência de `vaga.4`, com `mtime` de 26/11 às 15:27 segundo o anexo. **Nenhum candidato da cópia reúne horário, raiz e corte.** O comando real, o PID e o agendamento instalado seguem [nao verificado]. `app/config/crons.py:19`, `app/docs/RELATO.md:687`, `app/docs/RELATO.md:1884`.

| Candidato | Horário declarado | Raiz e critério | Tratamento de `logs/vagas/` |
|---|---|---|---|
| **`retencao_disco.py --aplicar --carimbo`** | Timer do RELATO a cada 5 min, com no máximo uma passada de retenção por hora. O anexo registra a última às **08:00:41**, com zero compactações. | Percorre `logs/`. Seleciona `.log` de suíte com `mtime` superior a **14 dias**, sujeito a outras guardas. Só remove a fonte após verificar o gzip. | Sem exclusão explícita da subárvore. O filtro `.log` deixa os locks fora. `bin/hasner-relato.timer:5`, `bin/relato.sh:37`, `bin/relato.sh:44`, `bin/retencao_disco.py:397`, `bin/retencao_disco.py:473`, `logs/disco/retencao.tsv:1522` no anexo. |
| **`vigia_logins.sh --auto`** | `*/10`, inclui **08:10**. | Lê a saída de `docker logs`, por padrão dos últimos 60 min. O limite de 2 h é a idade do commit elegível para reversão. Se dispara deploy, a limpeza ali é de marcadores `logs/crons_em_curso/*` cujo PID já saiu. | Fora do alcance. `app/config/crons.py:303`, `bin/vigia_logins.sh:30`, `bin/vigia_logins.sh:45`, `bin/vigia_logins.sh:83`, `bin/deploy.sh:108`. |
| **Crons contínuos e `cron_run.sh`** | Cadências de 1, 5 e 10 min incluem **08:10**. | O render chama os comandos Django. O envelope remove o próprio marcador em `logs/crons_em_curso/` ao sair e a flag em `logs/crons_quebrados/` quando registra recuperação. Seleção por nome e estado, sem `mtime`. | Fora do alcance dessas remoções. `app/config/crons.py:362`, `app/config/crons.py:394`, `app/config/crons.py:1918`, `bin/cron_run.sh:9`, `bin/cron_run.sh:30`. |
| **`vigia_arvore.sh` e `lavrar_abriu_nao_bateu.sh 3h`** | **08:05** e **08:07**, respectivamente. | O primeiro limpa retratos em `/tmp` e usa `rsync --delete` no retrato de `app/`. O segundo lê três horas de `docker logs`. | O `rsync` exclui `logs`. A leitura do Docker não percorre a árvore. `app/config/crons.py:290`, `app/config/crons.py:296`, `bin/vigia_arvore.sh:39`, `bin/vigia_arvore.sh:57`, `bin/lavrar_abriu_nao_bateu.sh:20`. |
| **Vigia da esteira e integrador** | Timers `*:0/5`, incluem **08:10**. | O vigia remove marcadores nominais da fatia no relance. O integrador remove o marcador `esteira.integrando`. Sem corte por idade nessas remoções. | Fora do alcance. `bin/hasner-esteira.timer:7`, `bin/hasner-integrador.timer:6`, `app/core/esteira_vigia.py:964`, `app/core/integrador_lote.py:32`, `app/core/integrador_lote.py:383`. |
| **`rotacionar_access_log`** | **00:12** diário. | `/app/logs` no contêiner. Só `access-ui.log`, `access-core.log` e suas rotações. Expurga pela **data no nome** anterior a hoje menos 7 dias. | Fora do alcance. `app/config/crons.py:359`, `app/core/management/commands/rotacionar_access_log.py:27`, `app/core/management/commands/rotacionar_access_log.py:67`. |
| **`backup_all.sh` → `backup_tenant.sh`** | **04:00** diário. | `backups/<schema>/`. Aplica `find … -mtime +14 -delete` a arquivos `<schema>_*.dump`. | Fora do alcance. `app/config/crons.py:282`, `scripts/backup_all.sh:6`, `scripts/backup_tenant.sh:4`, `scripts/backup_tenant.sh:17`. |
| **Sombra e deploy agendado do host** | Sombra em horário derivado da madrugada. Deploy em horário informado ao agendar. | Sombra limpa `logs/sombra/cmd` e, no incremental, `logs/sombra/passagem`. O deploy agendado remove arquivos nominais da fatia e da própria agenda. Sem corte por `mtime`. | Fora do alcance. `app/config/crons.py:350`, `bin/sombra.sh:81`, `bin/sombra.sh:476`, `bin/sombra_incremental.sh:22`, `bin/deploy_agendado.sh:51`, `bin/deploy_agendado.sh:72`. |
| **Hooks de `.claude/`** | Por evento `Stop`, `PreCompact`, `SessionStart` ou `PreToolUse`. | Os caminhos de limpeza encontrados são temporários nominais do hook e do handoff. O `find logs` do disjuntor procura `.rc` mais novo que um marcador, sem apagar. | Sem expurgo de `logs/vagas/` nesses caminhos. `.claude/settings.json:2`, `.claude/settings.json:62`, `bin/hook_stop_fila1.py:786`, `bin/hook_stop_fila1.py:1151`, `bin/handoff_sessao.sh:348`, `bin/disjuntor.py:2978`. |

**Cura na origem.** Excluir **a árvore inteira `logs/vagas/`** da seleção do varredor real, qualquer que seja a idade. Se ele usar `find` com `-delete`, excluir tanto `"$LOGS/vagas"` quanto `"$LOGS/vagas/*"` antes da ação, pois `-delete` implica travessia em profundidade. O critério de aceite é remover um arquivo velho de controle fora de `vagas/`, preservar os mesmos inodes das travas e fechar a chamada com `rc=0`. A proposta dispensa `try/except` novo. O wrapper depende dos inodes provisionados e reabre `meta.lock` no fecho. `bin/codex_pergunta.sh:518`, `bin/codex_pergunta.sh:587`, `bin/tests/test_codex_n_vagas.sh:104`.

**PÉTREA e Opus.** A origem do varredor segue [nao verificado]. Se a correção tocar `app/config/crons.py`, **o Opus constrói** pela proteção explícita `p_crons`. `crons.py` tem essa proteção própria, além da lista de 12 arquivos de `bin/`. `bin/retencao_disco.py` fica fora dessa lista e seu filtro já descarta os locks. `CLAUDE.md:239`, `bin/codex_pergunta.sh:268`, `bin/codex_pergunta.sh:282`, `bin/disjuntor.py:2972`, `bin/retencao_disco.py:405`.

## 04/12 08:27 · sessao bbe57f20d063 · INVENTARIO-GERADOR · construtor · origem=Code

RESUMO: verde | proximo: Code rodar o contrato na inteira | onde: app/folha/tests/_inventario_c3_mutantes.py:17

Removi `AUSENCIA` dos dois imports do instrumento. O censo e os mutantes recebem a entrada de ausências por `MODULOS`. Só esse arquivo mudou, com `except` no diff = 0. [app/folha/tests/_inventario_c3_mutantes.py:14] [app/folha/tests/_inventario_c3_mutantes.py:98] [app/folha/tests/_inventario_bateria.py:7]

```diff
 if __package__:
-    from ._inventario_bateria import AUSENCIA, COMPETENCIA, ESCALA, FOLHA, MODULOS
+    from ._inventario_bateria import COMPETENCIA, ESCALA, FOLHA, MODULOS
 else:
-    from _inventario_bateria import AUSENCIA, COMPETENCIA, ESCALA, FOLHA, MODULOS
+    from _inventario_bateria import COMPETENCIA, ESCALA, FOLHA, MODULOS
```

- Na raiz da wt, `ruff check app/ --no-cache` deu **rc=0**, com descoberta de `app/ruff.toml`. Usei o Ruff 0.17.4 do cache local. A versão 0.16.4 fixada no projeto fica [nao verificado]. [app/ruff.toml:3] [app/requirements.txt:34]
- Em `app/`, `PYTHONDONTWRITEBYTECODE=1 python3 -c 'import sys; from folha.tests._inventario_c3_mutantes import main; sys.argv.append("controle"); main()'` deu **rc=0**. [app/folha/tests/_inventario_c3_mutantes.py:639]
- Em `app/`, `PYTHONDONTWRITEBYTECODE=1 python3 folha/tests/_inventario_c3_mutantes.py controle` deu **rc=0**. [app/folha/tests/_inventario_c3_mutantes.py:694]
- Em `app/`, `PYTHONDONTWRITEBYTECODE=1 python3 -m unittest core.tests.test_contract_esmeril.ContratoEsmerilTest.test_ruff_zero` deu **rc=1** por falta de `django.test`. A chamada direta equivalente, `ruff check . --output-format concise --no-cache`, deu **rc=0**. [app/core/tests/test_contract_esmeril.py:9] [app/core/tests/test_contract_esmeril.py:22]

**RED-CERTO.** Reintroduzi `AUSENCIA` apenas no import do ramo de execução direta, via stdin do Ruff. O mutante deu **rc=1** com `F401` na linha 17. [app/folha/tests/_inventario_c3_mutantes.py:17]

**LEI-AKITA** juizes novos=0 | padrao=n/a (instrumento) [app/folha/tests/_inventario_c3_mutantes.py:14]

## 04/12 08:27 · sessao e8a2c5f1370c · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: bloqueia 6 | proximo: f4o corrige os casos A e a sessão regenera os derivados C | onde: app/ponto/registro_batida.py:284

A triagem conta os dois subtestes de `RED_c13` separadamente. São **6 ocorrências A em 5 métodos** e **2 ocorrências C**. Comparei `5bf795e13` com o pai `107e2f79d`, e a base comum `2882df2e0` com o main de `07c8c1fd5` até `07d28d910`. Nenhum dos oito blocos tem cura B identificada. Nenhum sustenta classificação D. As causas exatas dos trechos truncados estão marcadas abaixo. `app/ponto/tests/test_feriado_um_juiz.py:129`, `app/ponto/registro_batida.py:238`, `app/ponto/tests/test_porta_batida.py:85`, `app/core/tests/test_selo_diagrama_do_codigo.py:44`, `app/docs/RELATO.md:18391` em `07d28d910`.

| Bloco do anexo | Classe | Motivo |
|---|---|---|
| `RED_c13`, `motor` | **A** | O teste espera a exceção da lavra motor e verifica o rollback do mensal, das lavras, da batida e da trilha. A F4n passou a travar e reler em `anotar`. A fixture fornece um `atomic` em memória, mas deixa a trava real escapar. O anexo mostra `TransactionManagementError` antes da falha injetada. `app/ponto/tests/test_feriado_um_juiz.py:217`, `:228`, `:305`, `:327`, `app/ponto/registro_batida.py:284`, `app/chamados/models.py:3123`. |
| `RED_c13`, `oraculo` | **A** | O mesmo cenário deve passar pela lavra motor, propagar a falha injetada na oráculo e desfazer a revisão. A restauração passa pela mesma trava sem dublê antes de alcançar as lavras. O anexo traz o cabeçalho do segundo `ERROR`. A exceção efetiva desse subteste é [nao verificado]. `app/ponto/tests/test_feriado_um_juiz.py:129`, `:217`, `:229`, `:270`, `app/ponto/registro_batida.py:284`. |
| `RED_c8` | **A** | O contrato é restaurar e auditar a batida, sem gravar mensal ou lavrar para colaborador fora do universo. A fixture simula a batida e o universo, e a releitura nova de `Batida` e a trava do colaborador ficaram sem dublês. Qual asserção falhou na inteira é [nao verificado]. `app/ponto/tests/test_feriado_um_juiz.py:144`, `:156`, `:173`, `app/ponto/registro_batida.py:284`. |
| `campo_fora_da_porta_e_recusado` | **A** | O teste usa `timestamp` para esperar `ValueError`. A F4n tornou o campo anotável para que a correção de regularização externa passe pela porta. O campo escolhido pelo teste deixou de acionar o veto. A mensagem exata no anexo é [nao verificado]. `app/ponto/tests/test_porta_batida.py:85`, `app/ponto/registro_batida.py:238`, `:281`, `app/chamados/services/regularizacao_ext.py:157`. |
| `o_mmd_commitado_bate_com_o_codigo` | **C** | Espera `rc == 0`, e o anexo confirma `rc == 1` por divergência de `ARQUITETURA.mmd` e `MAPA.md`. Ambos incorporam os receivers lidos do fonte, e a F4n adicionou um `pre_save` de `Batida`. `app/core/tests/test_selo_diagrama_do_codigo.py:44`, `app/core/management/commands/gerar_diagrama.py:313`, `:870`, `:921`, `app/ponto/signals.py:36`. |
| `uma_aresta_a_mais_no_mmd_derruba_o_selo` | **C** | Espera `rc == 1` com a aresta extra e `rc == 0` depois de restaurar o original. Com os derivados já divergentes, restaurar o original mantém a divergência. A asserção efetivamente atingida é [nao verificado]. `app/core/tests/test_selo_diagrama_do_codigo.py:85`, `:93`, `:98`, `app/core/management/commands/gerar_diagrama.py:921`. |
| `toda_porta_de_origem_app_passa_o_canal` | **A** | A lista de chamadas com origem `'app'` sem `canal=` deve ficar vazia. O anexo aponta a chamada do comando introduzido pela F4n. `app/api/tests/test_canal_na_batida.py:77`, `:86`, `app/ponto/management/commands/medir_p95_juiz_unico.py:91`. |
| `todo_command_tem_casa` | **A** | A diferença entre os comandos descobertos e os declarados deve ficar vazia. O anexo lista `medir_p95_juiz_unico`, que entrou na F4n como medição exclusiva de sombra e ficou sem declaração. `app/chamados/tests/test_contract_crons.py:214`, `:227`, `app/config/crons.py:769`, `app/ponto/management/commands/medir_p95_juiz_unico.py:30`. |

**Brief do construtor f4o — só A**

1. Completar os dublês de `RED_c13` e `RED_c8` na fronteira da trava e da releitura da batida. Manter `restaurar_batida` e `anotar` reais nos testes, com as asserções de propagação, rollback, trilha e ausência de lavra fora do universo. Usar os context managers já existentes, sem `try/except` novo. `app/ponto/tests/test_feriado_um_juiz.py:169`, `:217`, `:279`, `app/ponto/tests/test_juiz_unico_eventos.py:312`.
2. Trocar o campo usado no teste de veto por um campo real que continue fora da lista, como `canal`. Preservar a correção de `timestamp` pela porta. `app/ponto/tests/test_porta_batida.py:85`, `app/ponto/models.py:58`, `app/ponto/registro_batida.py:238`, `app/chamados/services/regularizacao_ext.py:157`.
3. Passar `canal=` explícito na amostra de origem `'app'`, usando `canal_da_batida(None)` para a amostra sem dispositivo. Declarar o comando em `FORA_DE_PIPELINE` como medição avulsa de sombra com rollback por amostra. `app/ponto/registro_batida.py:54`, `app/ponto/management/commands/medir_p95_juiz_unico.py:16`, `:91`, `:98`, `app/config/crons.py:769`.

**Sessão — B/C.** Integrar sobre o main disponível, sem backport específico para estes blocos. O main alterou os derivados da frente Tela em `aea235ee5`, no bloco `tela`. Na árvore integrada, regenerar `app/docs/ARQUITETURA.mmd` e `app/docs/MAPA.md`, conferir `--check` com `rc == 0`, rodar os dois selos em cópia gravável e repetir a inteira antes do Opus. O selo da aresta escreve temporariamente no `.mmd`. Esta triagem ficou em leitura estática, e o resultado da próxima execução é [nao verificado]. `app/docs/ARQUITETURA.mmd:358` e `app/docs/MAPA.md:91` no main, `app/core/management/commands/gerar_diagrama.py:921`, `app/core/tests/test_selo_diagrama_do_codigo.py:88`.

## 04/12 08:26 · sessao 5e79e4d4bbb8 · WRAPPER-N-VAGAS · leitura · origem=Code

RESUMO: achado | proximo: identificar o comando do host que varreu logs/ às 08:10:01–08:10:07 | onde: app/docs/RELATO.md:687

**O candidato mais provável é uma limpeza recursiva de `logs/` por idade, executada no host por volta de 08:10.** A leitura dos metadados encontrou **7.443 diretórios** com `mtime` concentrado em sete segundos. Entre eles, `logs/WRAPPER-N-VAGAS/verif_v1` ficou vazio e marcou **08:10:04.764**. O RELATO registra que havia artefatos nessa pasta. A varredura deixou arquivos de 26/11 pela manhã e preservou `vaga.4`, cujo `mtime` é de 26/11 às 15:27. Os quatro arquivos perdidos haviam sido provisionados juntos na noite de 25/11. Um corte por `mtime` de cerca de oito dias, compatível com `find -mtime +7`, explica a diferença. O comando, o PID e o agendamento da passada seguem [nao verificado]. [Artefatos em `verif_v1`](/home/ronald/codex_ws/07c8c1fd53f3878f2ad9b22269c75985d1eeca2b/app/docs/RELATO.md:2501) [Provisão original](/home/ronald/codex_ws/07c8c1fd53f3878f2ad9b22269c75985d1eeca2b/app/docs/RELATO.md:1884) [Listagem da sessão após a falha](/home/ronald/.claude/projects/-home-ronald-saas-hasner/5337e17f-eea4-4a20-bdaf-df9d13c1e5be.jsonl:63650)

**A janela da meta-trava começa às 08:06:45.** A ORFAS c7 abriu a vaga 2 às 08:06:31. A SUITE c4 publicou seu próprio registro de fecho com rc 0 às 08:06:45, operação que reabre `meta.lock`. Às 08:10:47 o executor da ORFAS retornou 0, o wrapper registrou `fechou` em `vagas.log` e a reabertura da meta devolveu `ENOENT`. O registro JSON ficou sem fecho e a chamada saiu `3 FALHA_TRILHA`. Às 08:12:43 o Code reprovisionou os quatro nomes. [vagas.log:1142](/home/ronald/saas-hasner/logs/codex/vagas.log:1142) [Fecho da SUITE c4](/home/ronald/saas-hasner/logs/vagas/historico/SUITE-POR-IMPACTO_20261204_075317_2367315.json:1) [Ordem do trap](/home/ronald/codex_ws/07c8c1fd53f3878f2ad9b22269c75985d1eeca2b/bin/codex_pergunta.sh:518) [Falha da ORFAS c7](/home/ronald/saas-hasner/logs/ORFAS-FOLHA-E-ALARME/c7/falha_trilha_0810/wrapper.out:11) [Reprovisão](/home/ronald/.claude/projects/-home-ronald-saas-hasner/5337e17f-eea4-4a20-bdaf-df9d13c1e5be.jsonl:63776)

### Censo dos caminhos

| Caminho | Efeito, gatilho e compatibilidade com a janela |
|---|---|
| **`codex_pergunta.sh` e `codex_admissao.py`** | Por chamada construtora, o wrapper troca `vaga.k.json` e arquiva o JSON anterior em `historico/` via `os.replace`. A meta e as vagas provisionadas são abertas em leitura. O titular pode criar a trava legada `logs/construtor.vaga`, fora de `vagas/`. O wrapper e o titular estavam na janela, com operações distintas da remoção observada. `rc_sem_colher.py`, chamado pela sessão às 08:07, também abre a meta e consulta a lease em leitura. [Projeção](/home/ronald/codex_ws/07c8c1fd53f3878f2ad9b22269c75985d1eeca2b/bin/codex_pergunta.sh:359) [Abertura da meta](/home/ronald/codex_ws/07c8c1fd53f3878f2ad9b22269c75985d1eeca2b/bin/codex_pergunta.sh:587) [Aberturas do titular](/home/ronald/codex_ws/07c8c1fd53f3878f2ad9b22269c75985d1eeca2b/bin/codex_admissao.py:71) [Leitor da sessão](/home/ronald/codex_ws/07c8c1fd53f3878f2ad9b22269c75985d1eeca2b/bin/rc_sem_colher.py:308) [Chamada das 08:07](/home/ronald/.claude/projects/-home-ronald-saas-hasner/5337e17f-eea4-4a20-bdaf-df9d13c1e5be.jsonl:63617) |
| **`pausar.sh`** | No uso normal, `--soltar` troca `vagas/pausa.seq` e remove o marcador. O argumento é livre, então uma chamada manual apontada diretamente para um lock também poderia removê-lo, um nome por chamada, com registro `SOLTOU` antes do `rm`. A trilha consultada termina em 03/12. [Remoção](/home/ronald/codex_ws/07c8c1fd53f3878f2ad9b22269c75985d1eeca2b/bin/pausar.sh:49) [Última linha de `pausas.log`](/home/ronald/saas-hasner/logs/pausas.log:56) |
| **Selos que escrevem em `vagas/`** | `test_codex_n_vagas.sh` remove a pasta de vagas inteira em um caso, remove a meta em outro e troca um inode de vaga em outro. Todos apontam para `$T/vivo/logs/vagas`, com `$T` de `mktemp`. `test_codex_pergunta.sh` provisiona e limpa sua própria árvore. `test_rc_sem_colher.sh` tem **exatamente a lista antiga de quatro nomes**, mas abre esses arquivos com `w` sob outro `mktemp` e limpa o temporário na saída. Podem rodar pela régua ou manualmente, sempre com esses alvos de fixture. [Raiz do selo N vagas](/home/ronald/codex_ws/07c8c1fd53f3878f2ad9b22269c75985d1eeca2b/bin/tests/test_codex_n_vagas.sh:74) [Remoções](/home/ronald/codex_ws/07c8c1fd53f3878f2ad9b22269c75985d1eeca2b/bin/tests/test_codex_n_vagas.sh:448) [Selo do wrapper](/home/ronald/codex_ws/07c8c1fd53f3878f2ad9b22269c75985d1eeca2b/bin/tests/test_codex_pergunta.sh:18) [Fixture dos quatro nomes](/home/ronald/codex_ws/07c8c1fd53f3878f2ad9b22269c75985d1eeca2b/bin/tests/test_rc_sem_colher.sh:559) [Seu `mktemp`](/home/ronald/codex_ws/07c8c1fd53f3878f2ad9b22269c75985d1eeca2b/bin/tests/test_rc_sem_colher.sh:393) |
| **Régua, pre-push e volta intermediária** | A régua chama `bin/tests/test_*.sh`. Entre os selos que usam os logs vivos, `test_codex_limite` e `test_codex_sonda` removem apenas `.selo.*` criado por `mktemp`, e `test_furo_encadeado_ao_cartorio` limpa carimbos e logs nominais. O pre-push chama três selos de host explícitos e remove a árvore de `git archive` em `prepush-arvore.*`. A volta chama `test_disjuntor` e a suite na wt. O primeiro limpa o temporário e `.selo_disjuntor_xw.$$`. A suite só usa `rmdir` para montagens vazias de `app/` e recusa a raiz viva. O Git observado às 08:07 foi um commit do RELATO. Disparo desses selos na janela [nao verificado]. [Régua](/home/ronald/codex_ws/07c8c1fd53f3878f2ad9b22269c75985d1eeca2b/bin/regua.sh:138) [Selos de limite](/home/ronald/codex_ws/07c8c1fd53f3878f2ad9b22269c75985d1eeca2b/bin/tests/test_codex_limite.sh:9) [Sonda](/home/ronald/codex_ws/07c8c1fd53f3878f2ad9b22269c75985d1eeca2b/bin/tests/test_codex_sonda.sh:12) [Furo encadeado](/home/ronald/codex_ws/07c8c1fd53f3878f2ad9b22269c75985d1eeca2b/bin/tests/test_furo_encadeado_ao_cartorio.sh:17) [Pre-push](/home/ronald/codex_ws/07c8c1fd53f3878f2ad9b22269c75985d1eeca2b/bin/pre-push.sh:14) [Temporário do archive](/home/ronald/codex_ws/07c8c1fd53f3878f2ad9b22269c75985d1eeca2b/bin/arvore_do_push.sh:94) [Volta](/home/ronald/codex_ws/07c8c1fd53f3878f2ad9b22269c75985d1eeca2b/bin/volta_intermediaria.sh:30) [Disjuntor](/home/ronald/codex_ws/07c8c1fd53f3878f2ad9b22269c75985d1eeca2b/bin/tests/test_disjuntor.sh:37) [Suite](/home/ronald/codex_ws/07c8c1fd53f3878f2ad9b22269c75985d1eeca2b/bin/suite.sh:49) [Commit observado](/home/ronald/.claude/projects/-home-ronald-saas-hasner/5337e17f-eea4-4a20-bdaf-df9d13c1e5be.jsonl:63612) |
| **Retenção, DIETA e rotação** | O timer do RELATO chama `retencao_disco.py --aplicar --carimbo`. A última passada registrada começou às **08:00:41**, com zero remoções de cópias e zero compactações de logs. A retenção percorre `logs/`, mas só retira a fonte de `.log` de suite com mais de 14 dias, após gzip verificado. Seus `rename` e `rm -rf` de cópia operam em `~/codex_ws`. A DIETA move documentação. `rotacionar_access_log` roda às **00:12** e só atua em `access-ui.log` e `access-core.log` e suas rotações datadas. A configuração legível de `logrotate` aponta para logs de sistema. `limpa_logs` ou regra adicional instalada no host [nao verificado]. [Timer](/home/ronald/codex_ws/07c8c1fd53f3878f2ad9b22269c75985d1eeca2b/bin/hasner-relato.timer:4) [Chamada](/home/ronald/codex_ws/07c8c1fd53f3878f2ad9b22269c75985d1eeca2b/bin/relato.sh:37) [Trilha da retenção](/home/ronald/saas-hasner/logs/disco/retencao.tsv:1522) [Filtro](/home/ronald/codex_ws/07c8c1fd53f3878f2ad9b22269c75985d1eeca2b/bin/retencao_disco.py:391) [Raiz das cópias](/home/ronald/codex_ws/07c8c1fd53f3878f2ad9b22269c75985d1eeca2b/bin/retencao_disco.py:535) [DIETA](/home/ronald/codex_ws/07c8c1fd53f3878f2ad9b22269c75985d1eeca2b/app/docs/LEIS.md:135) [Horário da rotação](/home/ronald/codex_ws/07c8c1fd53f3878f2ad9b22269c75985d1eeca2b/app/config/crons.py:359) [Alvos da rotação](/home/ronald/codex_ws/07c8c1fd53f3878f2ad9b22269c75985d1eeca2b/app/core/management/commands/rotacionar_access_log.py:27) [logrotate](/etc/logrotate.conf:25) |
| **Crons e outros `rm` da casa** | Às **08:07** rodou `lavrar_abriu_nao_bateu.sh`, que chama o comando Django. Às **08:10** rodaram `vigia_logins` e os comandos contínuos do app. O envelope remove marcadores de `logs/crons_em_curso` e flags de `logs/crons_quebrados`. O `vigia_arvore` das **08:05** já havia terminado e sua limpeza usa cópias em `/tmp`; o `rsync` exclui `logs`. A sombra limpa `logs/sombra/cmd` e `logs/sombra/passagem`; a limpeza de resíduos da esteira atua em `.esteira`. O check das 04:05 falhou no render da sombra, portanto a tabela versionada é insuficiente para provar o crontab instalado daquele dia. O spool e o syslog do sistema ficaram sem acesso [nao verificado]. [Agenda](/home/ronald/codex_ws/07c8c1fd53f3878f2ad9b22269c75985d1eeca2b/app/config/crons.py:290) [Execuções](/home/ronald/saas-hasner/app/logs/placar.jsonl:357052) [Envelope](/home/ronald/codex_ws/07c8c1fd53f3878f2ad9b22269c75985d1eeca2b/bin/cron_run.sh:8) [Vigia da árvore](/home/ronald/codex_ws/07c8c1fd53f3878f2ad9b22269c75985d1eeca2b/bin/vigia_arvore.sh:39) [Sombra](/home/ronald/codex_ws/07c8c1fd53f3878f2ad9b22269c75985d1eeca2b/bin/sombra.sh:476) [Passagem](/home/ronald/codex_ws/07c8c1fd53f3878f2ad9b22269c75985d1eeca2b/bin/sombra_incremental.sh:22) [Resíduo](/home/ronald/codex_ws/07c8c1fd53f3878f2ad9b22269c75985d1eeca2b/bin/esteira_classes.py:199) [Falha do check](/home/ronald/saas-hasner/logs/crons_check.log:3017) |
| **`git clean` e `git worktree remove`** | `logs/` é ignorado. `git clean` na raiz viva alcança esses arquivos com opções que incluem ignorados, como `-x` ou `-X`. Uma passada ampla atingiria também `vaga.4` e os JSONs sobreviventes. Execução seletiva na janela [nao verificado]. As duas remoções de worktree observadas tinham como alvo cópias da ORFAS, uma antes da admissão e outra às **08:13**, depois da falha e da reprovisão. O caminho das vagas deriva do `.git` comum, na raiz viva. [Regra de ignore](/home/ronald/codex_ws/07c8c1fd53f3878f2ad9b22269c75985d1eeca2b/.gitignore:53) [Raiz das vagas](/home/ronald/codex_ws/07c8c1fd53f3878f2ad9b22269c75985d1eeca2b/bin/codex_pergunta.sh:114) [Remoção anterior](/home/ronald/.claude/projects/-home-ronald-saas-hasner/5337e17f-eea4-4a20-bdaf-df9d13c1e5be.jsonl:63574) [Remoção posterior](/home/ronald/.claude/projects/-home-ronald-saas-hasner/5337e17f-eea4-4a20-bdaf-df9d13c1e5be.jsonl:63795) |

**RED descrito.** Em uma raiz descartável, provisionar os cinco locks. Dar aos quatro nomes perdidos uma idade acima do corte e à `vaga.4` uma idade abaixo dele. Semear também um log antigo fora de `vagas/`. Manter um construtor na vaga 2 com executor controlado, rodar **a entrada real da limpeza** com rastreio de `unlink` e `rename`, e então liberar o executor com rc 0. O RED deve mostrar o PID e o comando removendo os quatro nomes, `vaga.4` com o mesmo inode e o wrapper emitindo `3 FALHA_TRILHA` no fecho. Com `logs/vagas/` excluído da mesma limpeza, o log antigo de controle deve sair, os cinco inodes devem permanecer e o construtor deve fechar com rc 0. Esse teste prova o mecanismo. A autoria histórica exige o registro do comando do host na janela das 08:10. RED descrito, sem execução. [Fixture existente](/home/ronald/codex_ws/07c8c1fd53f3878f2ad9b22269c75985d1eeca2b/bin/tests/test_codex_n_vagas.sh:104) [Ponto da falha](/home/ronald/codex_ws/07c8c1fd53f3878f2ad9b22269c75985d1eeca2b/bin/codex_pergunta.sh:518)

## 04/12 08:25 · sessao e232e62ecc0e · SUITE-POR-IMPACTO · construtor · origem=Code

RESUMO: verde | proximo: Code conferir o RED-CERTO e opus verificar | onde: bin/suite.sh:255

A chamada direta `--volta` usa o SHA do mapa para escolher os testes e roda os selos da candidata. Template e as demais classes do contrato exigem inteira com motivo. Python novo inclui arquivo de teste. `pre-opus` e `pouso` seguem pela rota da inteira. `bin/suite.sh:255` · `bin/suite.sh:330` · `bin/suite.sh:804` · `bin/suite_impacto.py:83`

O ESTADO publica a linha do leitor existente, que usa `logs/suites.log` e `logs/suite_impacto/janelas.tsv`. Os recibos sintéticos produziram **1,50 → 1,00 inteira por pouso**. Janela sem recibos publica `nao sei` com o motivo. `bin/gerar_estado.py:323` · `bin/suite_impacto_estado.py:14` · `bin/suite_impacto_estado.py:26` · `bin/tests/test_suite_impacto.py:444`

**Arquivos tocados** — `bin/suite.sh:255`, `bin/suite_impacto.py:83`, `bin/gerar_estado.py:323`, `bin/suite_impacto_estado.py:14` e `bin/tests/test_suite_impacto.py:183`.

### RED-CERTO

Na base `b0062d69c`, o selo completo deu **rc 1**, com 14 falhas de asserção em 36 testes. Na cura, deu **rc 0**, com 36 verdes. Os 14 mutantes abaixo deram **rc 1** por asserção. `bin/tests/test_suite_impacto.sh:4`

| Teste | RED na base | Cura | Mutante morto | [nao verificado]
|---|---|---|---|
| `bin/tests/test_suite_impacto.py:183` | Python de teste novo entrou no recorte | Pede inteira por `Python novo` | Restaurar a exceção para teste novo |
| `bin/tests/test_suite_impacto.py:333` | O argv trouxe o módulo alheio | Entra só o módulo que cobre a função | Reativar o seletor legado na porta direta |
| `bin/tests/test_suite_impacto.py:341` | Template saiu como recorte, rc 0 | Registra `template` e exige motivo, rc 2 | Retirar a classe `template`. Separadamente, deixar a inteira passar sem motivo |
| `bin/tests/test_suite_impacto.py:348` | Selo vermelho da candidata passou, rc 0 | Selo barra o recorte, rc 1 | Desligar a bateria de host no seletor |
| `bin/tests/test_suite_impacto.py:355` | Os dois motivos finais mantiveram o recorte | Ambos usam as labels da inteira | Reativar o recorte para `pre-opus` e, separadamente, para `pouso` |
| `bin/tests/test_suite_impacto.py:363` | `-k` foi aceito | Filtro recusado, rc 2 | Remover a recusa de filtros em `--volta` |
| `bin/tests/test_suite_impacto.py:371` | Pre-opus passou com selo vermelho e mapa ausente | O selo barra o pre-opus, rc 1 | Pular a bateria de host no caminho final |
| `bin/tests/test_suite_impacto.py:380` | Pouso recortado chegou à VM simulada, rc 1 | A porta de outra cópia recusa com rc 3 | Reativar o recorte para `pouso` |
| `bin/tests/test_suite_impacto.py:392` | Recibo ausente dizia `sem medida` | Publica `nao sei` e identifica o arquivo ausente | Retirar o motivo da falta do arquivo |
| `bin/tests/test_suite_impacto.py:444` | Linha do leitor ausente do ESTADO | Publica a linha uma vez e repassa a saída do leitor | Omitir a linha. Separadamente, fixar números no gerador e ignorar o leitor |
| `bin/tests/test_suite_impacto.py:454` | Motivo da janela sem recibos ausente do ESTADO | Publica `nao sei` com o motivo da janela | Retirar a guarda e publicar zero inteiras |
| `bin/tests/test_suite_impacto.py:459` | Motivo da janela sem pousos ausente do ESTADO | Publica `nao sei` com o motivo | Trocar o diagnóstico por `sem medida` |

### Comandos

- `bash bin/tests/test_suite_impacto.sh -v` inteiro, base **rc 1**, cura **rc 0**. `bash bin/tests/test_suite_impacto.sh -v Selo.test_…`, **14 × rc 1** nos mutantes. `bin/tests/test_suite_impacto.sh:4`
- `bash bin/tests/test_volta_intermediaria_rc.sh` com Git dublê, **rc 0**. `bash bin/tests/test_labels_fonte_unica.sh`, **rc 0**, com aviso de hook ausente na cópia. `bin/tests/test_volta_intermediaria_rc.sh:23` · `bin/tests/test_labels_fonte_unica.sh:98`
- `bash -n`, `python3 -B` com `compile()` em memória e `git diff --check`, **rc 0**. `grep` do diff contou **0 `except` adicionados**, **rc 1**. `bin/suite.sh:255` · `bin/gerar_estado.py:323`
- O `JUIZ-FECHADA` retornou **0 arquivos fechados no diff**, **rc 0**. O único selo tocado foi conferido com o comando abaixo, que produziu **0 linhas**, **rc 1**. `bin/codex_pergunta.sh:278` · `bin/tests/test_suite_impacto.py:333`

```sh
grep -nHF \
  -e codex_pergunta.sh -e disjuntor.py -e hook_stop_fila1.py -e deploy.sh \ [nao verificado]
  -e pista_certifica.sh -e mao_unica.py -e raspar_publico.py -e commit_msg.sh \ [nao verificado]
  -e hooks.sh -e pre-push.sh -e codex_admissao.py -e codex_vagas.conf \ [nao verificado]
  -- bin/tests/test_suite_impacto.py
```

Antes × depois real, completude da coleta de recibos, noturna na pista3, replay Django e inteira final [nao verificado]. O selo de rota inteiro [nao verificado] usa `git init`, commit e worktree reais na fixture. A certificação fica com o Code e o opus verificador. `bin/tests/test_suite_rota_pista.sh:159` · `CLAUDE.md:244`

LEI-AKITA: origem=bin/suite.sh:255 e bin/gerar_estado.py:323, testemunha=app/docs/BACKLOG.md:1179, RED=bin/tests/test_suite_impacto.py:333 e bin/tests/test_suite_impacto.py:444, quem-mais-le=bin/volta_intermediaria.sh:41 e bin/suite_impacto_estado.py:65, juizes novos=0, padrao=fitness function (app/docs/PLANO-PADROES.md:57)

## 04/12 08:16 · sessao f43e921bfdd8 · ORFAS-FOLHA-E-ALARME · construtor · origem=Code

RESUMO: achado | proximo: Code rodar RED-CERTO e suite, depois opus verificar | onde: app/chamados/tests/test_selo_universo_reconciliador.py:86

LEI-AKITA: origem=app/chamados/management/commands/reconciliar_chamados.py:117, testemunha=app/chamados/reconciliador.py:1679, RED=test_MORDE_carimbo_utc_do_instante_da_emissao (app/chamados/tests/test_selo_universo_reconciliador.py:86), quem-mais-le=selo Django (app/chamados/tests/test_selo_universo_reconciliador.py:70) e nenhum leitor em bin/ encontrado no censo, juizes novos=0, padrao=Single Writer Principle (app/docs/GLOSSARIO.md:12)

O comando emite, na mesma linha do total, um prefixo UTC ISO-8601 com seis casas decimais e `+00:00`. A contagem segue `perguntas_orfas_reatavies` e fica fora da soma que dispara o `rc=2`. `app/chamados/management/commands/reconciliar_chamados.py:99`, `:117`, `:122`

**RED-CERTO.** Com substitutos em memória, o teste passou com a cura. No HEAD e no mutante que remove `carimbo_utc` e seu prefixo do `stdout.write`, a asserção falhou porque a linha sem carimbo não casou com o formato. O mutante que lê o relógio no início de `handle` também falhou, pela diferença de 7,123456 segundos em relação ao instante esperado. A execução Django e a certificação ficam com o Code e o opus. `app/chamados/tests/test_selo_universo_reconciliador.py:70`, `:86` [nao verificado: suite Django]

**Censo de leitores**

- `app/` — o selo Django é o único leitor da linha encontrado na busca por `orfas reataveis`, `reconciliador.log` e `reconciliar_chamados`. A expressão antiga quebraria com o prefixo e foi atualizada. O encaminhamento para `reconciliador.log` usa redirecionamento de saída. `app/chamados/tests/test_selo_universo_reconciliador.py:70`, `app/config/crons.py:395`, `:1921`
- `bin/` — a busca não encontrou leitor da linha e não identificou quebra na cópia. O leitor do ESTADO e do RELATO consta como instrumento de pouso próprio. `app/docs/BACKLOG.md:2133`, `bin/gerar_estado.py:320`, `bin/relato.sh:46` [nao verificado: leitores fora da cópia]

O registro para o `r.md` está nesta resposta. A escrita na cópia ficou restrita aos dois arquivos autorizados. `app/chamados/management/commands/reconciliar_chamados.py:117`, `app/chamados/tests/test_selo_universo_reconciliador.py:70`

## 04/12 08:11 · sessao 6503a2062edb · [nome]-NA-IMPRESSAO · leitura · origem=Code

RESUMO: achado | bloqueia 1 | proximo: confirmar a baixa da simulação do item 1 | onde: app/docs/RELATO.md:500

# Dossiê — [nome]-NA-IMPRESSAO

A obra está **ABERTA**. A mãe, [nome]-NAO-DESFAZ-O-PAPEL, pousou em 18/11. O corte das 19:25 resolveu o horizonte do marcador e condicionou a construção ao fim da simulação e à vaga. O RELATO ainda lista a simulação como pendência e usa também o rótulo genérico “resposta”. A resposta de horizonte já está registrada. [app/docs/BACKLOG.md:2789] [app/docs/RELATO.md:7984] [app/docs/RELATO.md:4275] [app/docs/RELATO.md:500] [app/docs/RELATO.md:561] [nao verificado]

Leitura direta do brief da mãe em `logs/[nome]-NAO-DESFAZ-O-PAPEL/brief.md`, do aval em `logs/AVAIS-1515/resposta_cura_chega_item1_1811_1925.txt` e confirmação do hash por Git [nao verificado]. A fundamentação usa o registro da mãe, o corte D1 vigente, o pré-desenho e o registro da resposta de 19:25. [app/docs/BACKLOG.md:2757] [app/docs/CORTES.md:608] [app/docs/RELATO.md:4251] [app/docs/PROMPTS.md:2581]

## 1. Mapa curto

- **Já faz D1 no casador.** A disputa pelo marco nasce no alinhamento por papel e na programação dinâmica. Se o marco mais próximo já tem dona pelo menos tão próxima, a guarda tira a candidata do marco que lhe coube. A exceção D1 preserva essa candidata quando ela está a **até 90 min do próprio marco** e a **mais de 15 min da dona do vizinho**, medidos em segundos. A condição só tem efeito quando a guarda antiga incidiria. [app/escala/utils.py:502] [app/escala/utils.py:587] [app/escala/utils.py:654] [app/escala/regua_defesa.py:395] [app/escala/orfa_classe.py:28] [app/docs/CORTES.md:608]
- **Falta na impressão.** O cartório já monta a grade apurável e a indexa por data. No ramo normal, calcula `imp` antes de `cel.impressao == imp`. Com os insumos antigos iguais, o dia já julgado cai em `pulados` antes de lavrar a ata nova. A entrada proposta é ler o resultado D1 desse mesmo dia da grade junto a `cob_parcial` e acrescentar uma parte opcional a `impressao_insumos`, no molde de `veto`, `teto` e `fio`. O piso próprio segue `sem_adesao_no_horizonte`, hoje na linha 310. [app/ponto/services/cartorio.py:1201] [app/ponto/services/cartorio.py:1433] [app/ponto/services/cartorio.py:1444] [app/ponto/services/cartorio.py:506] [app/ponto/services/cartorio.py:544] [app/ponto/services/cartorio.py:299] [app/ponto/services/cartorio.py:310] [app/docs/RELATO.md:4251]
- **Alcance observado.** O RELATO registra 37 → 7 dias na classe histórica rajada/intervalo após a mãe. Esses números são da autópsia, e o total atual de células que ganhariam o marcador está [nao verificado]. A prova desta obra é a lista nominal dos dias que rejulgam sozinhos e o contador de divergências de veredito sem fato novo, esperado **0** após a convergência. [app/docs/RELATO.md:4233] [app/docs/BACKLOG.md:2789] [app/docs/BACKLOG.md:2790]

## 2. Censo fechado de produção na cópia

| Objeto | Escritores e leitores encontrados |
|---|---|
| Condição D1 | **Uma** definição, `_protegida_da_guarda`, e **dois** leitores diretos, `_alinhar_por_papel` e o ramo de programação dinâmica de `_match_marcos`. O efeito hoje sai como casamento preservado ou como marco vazio e órfã. O retorno do casador ainda não transporta o par preservado como insumo nomeado. [app/escala/utils.py:502] [app/escala/utils.py:587] [app/escala/utils.py:623] [app/escala/utils.py:654] [app/escala/utils.py:675] |
| Saída do casador | **Seis** chamadas diretas de `_match_marcos` em produção. Quatro em `escala/utils.py` — consulta de ocupação de marco, grade simples, ensaio de pontas do intervalo livre e casamento da grade por turno. As outras duas são o detector de anomalias e a Zona 5 do motor. A grade simples alimenta o caminho legado do dispatcher. [app/escala/utils.py:427] [app/escala/utils.py:794] [app/escala/utils.py:1029] [app/escala/utils.py:1696] [app/escala/utils.py:1748] [app/escala/utils.py:2138] [app/chamados/detector_anomalias.py:212] [app/ponto/motor_calculo_v2.py:3265] |
| Impressão calculada | **Um** produtor, `impressao_insumos`, e **dois** chamadores, `nunca_bateu` e normal. Cada ramo compara com o gravado e entrega seu resultado a `carimbar`. `processar_cartorio.py` importa a função, mas seu `handle` chama `julgar_colab`. A porta de uma célula também usa `julgar_colab`. [app/ponto/services/cartorio.py:491] [app/ponto/services/cartorio.py:1288] [app/ponto/services/cartorio.py:1348] [app/ponto/services/cartorio.py:1433] [app/ponto/services/cartorio.py:1934] [app/ponto/services/cartorio.py:2117] [app/ponto/management/commands/processar_cartorio.py:20] [app/ponto/management/commands/processar_cartorio.py:65] |
| Impressão persistida | **Uma** porta de gravação do hash, `ponto/portas/celula.py::carimbar`. A porta de desfazer julgamento futuro lê e limpa o campo pela lista `CAMPOS_DO_JULGAMENTO`. Leitores do valor gravado fora do cartório e de suas portas encontrados na cópia: snapshot O118, snapshot de `celula_veredito_velho` e foto comparativa de feriado do posto. `lavrar_status_competencia` usa indiretamente a comparação do cartório. [app/escala/models.py:1757] [app/ponto/portas/celula.py:1166] [app/ponto/portas/celula.py:1203] [app/ponto/portas/celula.py:1219] [app/ponto/portas/celula.py:1245] [bin/snapshot_o118_col221.py:18] [app/ponto/management/commands/celula_veredito_velho.py:131] [app/colaboradores/services/feriado_do_posto.py:428] [app/ponto/management/commands/lavrar_status_competencia.py:56] |

A mesma janela de 15 min aparece na classificação de sobras e no pareador de turnos. `cluster_espurio` tem outro predicado, que lê órfãs e lâmpadas da **ata lavrada**. O insumo desta obra vem dos dois pontos que aplicam D1 no casador. [app/escala/orfa_classe.py:40] [app/ponto/turnos.py:1712] [app/ponto/turnos.py:1729] [app/ponto/services/cluster_espurio.py:15] [app/escala/utils.py:590] [app/escala/utils.py:664]

## 3. Leis herdadas

- **L-124 — foto até fato novo.** O caso específico foi decidido às 19:25. O marcador alcança a competência **2026-11 em diante**, pela janela da empresa. Abaixo do piso, a impressão fica byte a byte igual e um carimbo válido sem fato novo segue **PULADO**. **Comp 10 é FOTO para esta obra**, inclusive depois da retirada da comp 10 de `GUARDA_COMPETENCIA`. Fato novo segue a lavra normal, e correção em exportada segue a porta vigente da L-113/L-092. [app/docs/LEIS.md:145] [app/docs/LEIS.md:125] [app/docs/LEIS.md:155] [app/docs/RELATO.md:4275] [app/ponto/services/fechamento.py:44]
- **O219 e `REGRA_VERSOES`.** Mantém os cinco hashes golden e a tupla `((1, '2026-09'), (2, '2026-10'), (3, '2026-10'), (4, '2026-10'))`, **sem bump**. Executei isoladamente a função atual com as cinco entradas do teste. Os cinco hashes conferiram tanto omitindo `regra` quanto com `regra=None`. Suíte Django e matriz da obra [nao verificado]. [app/ponto/tests/test_o219_versao_da_regra.py:39] [app/ponto/tests/test_o219_versao_da_regra.py:79] [app/ponto/tests/test_o219_versao_da_regra.py:98] [app/ponto/services/cartorio.py:161] [app/docs/BACKLOG.md:2789] [nao verificado]
- **L-085, L-110, L-114 e L-121.** A cauda noturna herda o dia de início. O RED prova a regra pela porta real, o DIFF mede alcance e a relavratura passa pelo escritor existente. A lista nominal no RELATO é condição de pronto desta fatia. [app/docs/LEIS.md:117] [app/docs/LEIS.md:136] [app/docs/LEIS.md:154] [app/docs/LEIS.md:142] [app/docs/BACKLOG.md:2790]

## 4. Contrato de entrada proposto

| Dimensão | Contrato |
|---|---|
| Fonte | Projetar os **pares marco/batida efetivamente preservados pela exceção D1** nos dois caminhos do casador. Transportar o resultado em memória até o dia da grade que o cartório já consulta. Minha proposta técnica é ordenar os pares por marco, com identidade estável e instantes absolutos, e acrescentar uma parte ao hash só quando a coleção tiver conteúdo. Zero juiz novo e zero `try/except` novo. [app/docs/RELATO.md:4251] [app/escala/utils.py:587] [app/escala/utils.py:657] [app/ponto/services/cartorio.py:1206] [app/ponto/services/cartorio.py:1433] [CLAUDE.md:11] |
| Unidade | Um par preservado no casador. Uma impressão por `CelulaDia`, chave `(colaborador, data do turno)`. O horizonte usa ano e mês do fim de `janela_atual(data, empresa)`. Com corte 21, **20/10/2026 → comp 10** e **21/10/2026 → comp 11**, borda conferida pela função real isolada. [app/docs/CORTES.md:608] [app/escala/models.py:1846] [app/docs/LEIS.md:117] [app/ponto/janelas.py:24] [app/ponto/janelas.py:60] [app/ponto/services/cartorio.py:310] |
| Universo | Células elegíveis da passada ordinária, por empresa, com `data < hoje` e competência `>= 2026-11`. A sonda de frota usa as empresas **2, 3 e 4** do cron. O cartório já julga com `batidas_apuraveis` e contexto dos dias vizinhos. Fixar base, relógio e empresa para o antes/depois. [app/config/crons.py:17] [app/config/crons.py:616] [app/ponto/management/commands/processar_cartorio.py:49] [app/ponto/services/cartorio.py:1188] [app/ponto/services/cartorio.py:1201] [app/docs/RELATO.md:4275] |
| Exclusões | Omitir o marcador abaixo do piso e quando nenhum par foi preservado, inclusive em `nunca_bateu`. Batida retratada segue fora da grade apurável. Contar apenas o casamento efetivo, sem contar o ensaio de pontas do intervalo livre. Ficam fora da intervenção a classificação dos intervalos curtos, a regeneração manual de DNA e o uso de `--forcar` para fazer o RED passar. [app/ponto/services/cartorio.py:1190] [app/ponto/services/cartorio.py:1242] [app/ponto/services/cartorio.py:1288] [app/escala/utils.py:1691] [app/docs/RELATO.md:4233] [app/docs/BACKLOG.md:2788] [app/ponto/management/commands/processar_cartorio.py:29] |

## 5. Matriz de REDs

Os casos abaixo são especificações para o construtor. O RED principal parte de um carimbo produzido pela impressão legada, com os mesmos fatos e relógio, e entra pela passada ordinária. Nos controles que já passam, o mutante indicado deve quebrar o selo. [app/docs/BACKLOG.md:2789] [app/ponto/services/cartorio.py:1444] [CLAUDE.md:22]

| RED | Transição que deve provar |
|---|---|
| **R1 — rajada, carimbo velho, dentro do piso** | Usar `11:31` preservada em `S11:00` com dona `12:23`, e o simétrico `12:29` preservado em `E13:00`. Exercitar papel e DP. Hoje, com hash legado válido, **PULADO**. Com a cura, o hash diverge, o cartório rejulga sozinho e a ata lavrada reflete o marco preservado. Na passagem seguinte, sem mudanças, **PULADO** e carimbo estável. [app/escala/tests/test_cirineu_nao_desfaz_o_papel.py:29] [app/escala/tests/test_cirineu_nao_desfaz_o_papel.py:48] [app/ponto/services/cartorio.py:1444] [app/ponto/services/cartorio.py:1934] |
| **R2 — mesma proteção abaixo do piso** | Com corte 21, fixar carimbo válido de 20/10 e reproduzir D1. A impressão inteira segue byte a byte igual, o dia segue **PULADO** e ata, veredito e `julgada_em` conservam a foto. Em 21/10, com a mesma geometria, o marcador entra. Mata o mutante sem horizonte e o que usa mês civil. [app/ponto/janelas.py:24] [app/docs/RELATO.md:4275] [app/ponto/services/cartorio.py:1444] |
| **R3 — sem par protegido** | Exercitar `11:29` como controle, um dia comum sem disputa pelo marco e `nunca_bateu`. Impressão legada idêntica e carimbo válido **PULADO** nos dois ramos. Os cinco golden continuam passando. Mata o marcador vazio gravado no hash e o bump global. [app/escala/tests/test_cirineu_nao_desfaz_o_papel.py:38] [app/ponto/services/cartorio.py:1291] [app/ponto/services/cartorio.py:1444] [app/ponto/tests/test_o219_versao_da_regra.py:98] |
| **R4 — guarda incidiu, D1 recusou** | `11:31` com dona `11:32` continua órfã. Testar 90 min inclusivos e 15 min exclusivos, com um segundo de cada lado, e manter o controle da rajada de 11/07. Mata os mutantes que removem uma das duas condições ou marcam toda disputa de marco. [app/escala/tests/test_cirineu_nao_desfaz_o_papel.py:59] [app/escala/tests/test_cirineu_nao_desfaz_o_papel.py:94] [app/escala/tests/test_cirineu_nao_desfaz_o_papel.py:105] [app/docs/CORTES.md:608] |
| **R5 — primeiro carimbo, remoção e mudança do par** | Dentro do piso, célula sem carimbo já nasce com o marcador quando D1 preserva. Em seguida, um fato apurável muda ou elimina o par, o hash acompanha a nova coleção e a próxima passagem converge. Repetir com fato novo abaixo do piso: o insumo legado pode mover a impressão e rejulgar, e a parte Cirineu continua ausente. [app/ponto/services/cartorio.py:500] [app/ponto/services/cartorio.py:1444] [app/ponto/services/cartorio.py:1934] [app/docs/LEIS.md:145] |
| **R6 — turno cruzando meia-noite** | Um par D1 na madrugada marca a célula do dia de início do turno. A célula vizinha conserva o hash se seus próprios insumos ficaram iguais. Mata o marcador ligado à data civil da batida. [app/docs/LEIS.md:117] [app/escala/utils.py:1797] [app/ponto/services/cartorio.py:1454] |
| **R7 — contador e frota** | Comparar **veredito** que o escritor lavraria com o veredito gravado, sem fato novo, no universo elegível. Um caso de divergência intencional deve ser contado antes da cura e sair após a passada ordinária. Usar o molde de captura de `celula_veredito_velho`, com esperado **0** após convergência. A lista nominal registra também a relavratura de ata quando a palavra do veredito já coincidia. DIFF da obra movendo dia sem marcador ou abaixo do piso, com os demais insumos fixos, dá **PAROU com a tabela**. [app/ponto/management/commands/celula_veredito_velho.py:19] [app/ponto/management/commands/celula_veredito_velho.py:139] [app/docs/RELATO.md:4251] [app/docs/BACKLOG.md:2788] [app/docs/BACKLOG.md:2789] [app/docs/BACKLOG.md:2790] |

## 6. Padrão nomeado

**`padrao=projecao reconstruivel`**, termo **projeção reconstruível / CQRS**. O casador fornece a decisão já tomada. A impressão permite que a ata gravada seja reconstruída pela própria lavra quando aquele insumo diverge. [app/docs/BACKLOG.md:2789] [app/docs/GLOSSARIO.md:25] [app/docs/PLANO-PADROES.md:57] [app/docs/LEIS.md:144]

## 7. Arquivos e pousos

| Arquivo ou obra em voo | Encaixe proposto |
|---|---|
| **Perímetro da Cirineu** | `app/escala/utils.py` para expor o resultado, `app/ponto/services/cartorio.py` para ler e imprimir, e REDs em `app/ponto/tests/` com controle da fonte em `app/escala/tests/test_cirineu_nao_desfaz_o_papel.py`. Para o contador, partir de `app/ponto/management/commands/celula_veredito_velho.py`. O comando ordinário já delega ao serviço, então o desenho proposto dispensa mudar `processar_cartorio.py`. [app/escala/utils.py:587] [app/escala/utils.py:657] [app/ponto/services/cartorio.py:1433] [app/escala/tests/test_cirineu_nao_desfaz_o_papel.py:28] [app/ponto/management/commands/celula_veredito_velho.py:139] [app/ponto/management/commands/processar_cartorio.py:65] |
| **RAZAO-DA-SOBRA** | Tratar `cartorio.py` como sobreposição. `processar_cartorio.py` também consta no perímetro informado no pedido, com toque no diff atual [nao verificado]. A inteira `espelho_c4e` foi relançada e o pouso da RAZAO consta como dependente da SMOKE. **Cirineu espera a liberação do trecho comum pela RAZAO**, com o RED refeito na base integrada. [app/docs/RELATO.md:1850] [app/docs/RELATO.md:18880] [app/docs/RELATO.md:673] [app/docs/RELATO.md:677] | [nao verificado]
| **DIA-DA-BATIDA-JUIZ-UNICO** | A F4n está em certificação e muda a autoridade que atribui a batida ao dia, insumo do RED noturno. Arquivos comuns no diff F4n [nao verificado]. Se o diff confirmar sobreposição em `escala/utils.py` ou `cartorio.py`, a Cirineu espera o pouso da DIA e abre sobre a base integrada. Com diffs disjuntos, a dependência é reconferir R6 na base de pouso. [app/docs/BACKLOG.md:1890] [app/docs/RELATO.md:644] [app/docs/RELATO.md:665] [app/ponto/services/cartorio.py:1454] |
| **INTERVALO** | `INTERVALO-PRE-ASSINALADO-CONTRATO` já pousou em `3d8438278`. `INTERVALO-SEM-PREVISTO` está em leitura/brief. A fatia `JUIZ-DO-DIA-LE-A-LAMPADA-DA-ATA` só vira sobreposição se a sonda apontar mudança em `escala/utils.py`. O desenho atual segue sobre o pouso do pré-assinalado e mantém o caso de intervalo curto fora do escopo D1. [app/docs/BACKLOG.md:2785] [app/docs/RELATO.md:675] [app/docs/BACKLOG.md:2787] [app/docs/RELATO.md:4233] |
| **FIO-DUP** | Era pré-requisito explícito pelo `cartorio.py`. A c14 pousou em `be537f593`, com deploy registrado e ancestralidade no HEAD conferida pela sessão. Esse bloqueio está baixado no registro. [app/docs/BACKLOG.md:1979] [app/docs/RELATO.md:775] [app/docs/RELATO.md:679] |

## 8. Perguntas de lei

**0 abertas para este escopo.** A pergunta de horizonte está respondida. A baixa da simulação é uma confirmação operacional, e a forma de transportar os pares é decisão técnica do construtor. [app/docs/RELATO.md:4275] [app/docs/RELATO.md:500] [CLAUDE.md:183]

1. **Qual piso permite relavrar dia já julgado sem fato novo?** L-124 **“nao responde porque”** dá o horizonte padrão e a regra da foto, mas não decide a exceção desta fatia. L-113 e L-092 **“nao responde porque”** tratam do fato novo e da correção do gravado/exportado, sem escolher o piso do marcador. **Respondida às 19:25: `2026-11`, abaixo byte a byte, comp 10 FOTO.** [app/docs/LEIS.md:145] [app/docs/LEIS.md:155] [app/docs/LEIS.md:125] [app/docs/RELATO.md:4252] [app/docs/RELATO.md:4275]
2. **Que condição a impressão lê?** O D1 das 18:00 **“nao responde porque”** foi substituído. L-125 **“nao responde porque”** rege o fecho do chamado de cluster pelo lastro da ata. L-032 **“nao responde porque”** rege o intervalo cadastrado, sem definir este marcador. **Respondida pelo D1 corrigido e pelo pré-desenho: transportar os pares preservados pela exceção vigente.** O caso S→E curto está registrado como pergunta separada e o RELATO diz expressamente que ele não trava o item 1. [app/docs/CORTES.md:600] [app/docs/CORTES.md:608] [app/docs/LEIS.md:146] [app/docs/LEIS.md:80] [app/docs/RELATO.md:4233] [app/docs/RELATO.md:4251]

## 9. `PROXIMO.md` proposto

- **estado** — ABERTA, dossiê de leitura entregue, marcador ausente, 0 perguntas de lei no escopo. [app/docs/BACKLOG.md:2789] [app/ponto/services/cartorio.py:1433] [app/docs/RELATO.md:4275]
- **quem** — Sessão verifica a baixa da simulação e os diffs em voo. Codex construtor assume na vaga da obra. [app/docs/RELATO.md:4250] [app/docs/RELATO.md:500] [.claude/skills/fila-e-dossie/SKILL.md:31]
- **travada por** — Baixa da simulação do item 1 a confirmar e vaga. Liberar o trecho comum com RAZAO antes de editar. Conferir o cruzamento com DIA no diff F4n. FIO-DUP já pousou. [app/docs/RELATO.md:500] [app/docs/RELATO.md:4275] [app/docs/RELATO.md:673] [app/docs/RELATO.md:665] [app/docs/RELATO.md:679] [nao verificado]
- **proximo** — Após a baixa e a liberação dos arquivos, abrir cópia do HEAD e provar R1/R2 primeiro. Implementar o marcador pela fonte, rodar golden e matriz, medir a frota pela lavra ordinária e publicar a lista nominal e o contador. [CLAUDE.md:22] [CLAUDE.md:33] [app/docs/RELATO.md:4251] [app/docs/BACKLOG.md:2789] [app/docs/BACKLOG.md:2790]
- **antes** — Antes do pouso, conferir o DIFF com os demais fatos fixos, o hash da comp 10 e a situação da competência por empresa. Se a cura mover dia sem marcador ou abaixo do piso, parar com a tabela. O item 2 destrava com o item 1 no ar, pela relavratura ordinária. [app/docs/BACKLOG.md:2788] [app/docs/RELATO.md:4275] [app/ponto/management/commands/processar_cartorio.py:49] [nao verificado]

## 04/12 08:10 · sessao ad37d257c292 · ORFAS-FOLHA-E-ALARME · construtor · origem=Code

RESUMO: bloqueia 2 | proximo: Code colher o texto do dossie e rodar o selo Django | onde: app/manage.py:11

LEI-AKITA: origem=app/chamados/management/commands/reconciliar_chamados.py:117, testemunha=app/chamados/reconciliador.py:1679, RED=app/chamados/tests/test_selo_universo_reconciliador.py:83, quem-mais-le=selo Django em app/chamados/tests/test_selo_universo_reconciliador.py:69, juizes novos=0, padrao=Single Writer Principle

O produtor emite `2026-08-14T12:00:02.123456+00:00 orfas reataveis (UNIVERSO, MEDIDA -- o reatar nao tem predicado seco): 1`. O formato tem seis casas fracionárias fixas e offset UTC `+00:00`. A contagem segue `perguntas_orfas_reatavies` e fica fora da soma que dispara `rc=2`. `app/chamados/management/commands/reconciliar_chamados.py:99`, `:117`, `:121`, `app/docs/GLOSSARIO.md:12`.

**RED-CERTO.** O teste congela o relógio do comando e o avança ao escrever a linha anterior à medida. Com Django e ORM simulados, passou na cura e falhou no HEAD e no mutante que retira somente `{emitida_em} ` do `stdout.write`. Nos dois vermelhos, a linha ainda trazia o total `1`, e a asserção falhou com `linha do universo sem carimbo UTC no formato esperado`. Um segundo mutante, que lê o relógio no início do comando, falhou por emitir `12:00:00.123456` em vez de `12:00:02.123456`. `app/chamados/tests/test_selo_universo_reconciliador.py:78`, `:80`, `:83`, `app/chamados/management/commands/reconciliar_chamados.py:118`.

**Censo em `app/` e `bin/`.**

- O selo Django era o único leitor direto encontrado. O regex antigo exigia `orfas reataveis` no início da linha e quebraria com o prefixo UTC. O selo acompanha o novo formato. `app/chamados/tests/test_selo_universo_reconciliador.py:69`.
- O cron encaminha a saída inteira a `reconciliador.log` por redirecionamento, que aceita o novo prefixo. `app/config/crons.py:395`, `:1921`.
- A busca em `bin/` por `orfas reataveis`, `reconciliador.log` e `reconciliar_chamados` retornou zero ocorrências. `gerar_estado.py` e `relato.sh` constam como leitores previstos para o pouso do instrumento. Leitores externos à cópia `[nao verificado]`. `app/docs/BACKLOG.md:2133`.

O texto do `r.md` está acima. O caminho do dossiê cai na regra `logs/` do `.gitignore` e está fora dos dois arquivos autorizados. A execução Django parou no import de `django.core`. A suíte real e a certificação seguem `[nao verificado]` para Code e opus. `.gitignore:53`, `app/manage.py:11`.

## 04/12 08:06 · sessao 88a06a09a8e3 · SUITE-POR-IMPACTO · construtor · origem=Code

RESUMO: bloqueia 2 | proximo: Opus integrar a porta direta e o ESTADO | onde: bin/suite.sh:773

A volta intermediária de três argumentos usa o SHA do mapa para selecionar por cobertura, inclui testes novos ou alterados e roda os selos da candidata antes de lançar o recorte. Quando a decisão pede `INTEIRA`, a chamada sem motivo registra a razão e a porta exige `--motivo`. Com motivo final explícito, o wrapper despacha a íntegra. `bin/volta_intermediaria.sh:37` · `bin/suite_impacto.py:165` · `bin/suite_impacto.py:219` · `bin/suite.sh:302`

1. **Porta direta.** `bin/suite.sh` e `bin/regua.sh` já contêm nomes da lista fechada. O `grep` integral exigido bloqueia a integração nesses arquivos. A chamada direta `--volta` ainda segue a seleção anterior, inclusive quando combinada com motivo final. `bin/suite.sh:228` · `bin/suite.sh:773` · `bin/regua.sh:130`
2. **ESTADO.** O leitor avulso passou com recibos sintéticos de pista3, pista e VM. A publicação e a coleta central de recibos ficam pendentes. O gerador do ESTADO já contém nomes fechados. Antes × depois real, noturna na pista3, replay dos cinco FAILs em Django e inteira final [nao verificado]. `bin/suite_impacto_estado.py:24` · `bin/tests/test_suite_impacto.py:327` · `bin/gerar_estado.py:6` · `app/docs/BACKLOG.md:1179`

### RED-CERTO

O selo inteiro deu **26 falhas na base, rc 1**, e **26 verdes na cura, rc 0**. Os **29 mutantes** devolveram **rc 1 por asserção**. O caso da chamada indireta executou o código da base com `trace` e gravou o mapa pelo escritor da cura. `bin/tests/test_suite_impacto.sh:4` · `bin/tests/test_suite_impacto.py:129` · `bin/suite_impacto_mapa.py:52`

| RED na base | Cura esperada | Mutante morto | Selo |
|---|---|---|---|
| Teste indireto ausente | Teste entra pelo mapa da base | Retirar vínculo; comparar candidata consigo mesma | `bin/tests/test_suite_impacto.py:129` |
| Recorte esperado ausente | Módulo alheio fica fora | Acrescentar todos os módulos do mapa | `bin/tests/test_suite_impacto.py:176` |
| Teste tocado ausente | Teste novo e teste alterado entram | Omitir `A`; omitir `M` | `bin/tests/test_suite_impacto.py:181`, `:187` |
| Template junto de Python sem decisão de inteira | `INTEIRA` com motivo `template` | Retirar classe template | `bin/tests/test_suite_impacto.py:191` |
| Python novo, apagado ou renomeado sem motivo próprio | `INTEIRA` com o motivo de cada classe | Retirar `A`, `D` ou `R`, individualmente | `bin/tests/test_suite_impacto.py:195`, `:199`, `:203` |
| Migration, settings, fixture, conftest e `bin/` sem motivo próprio | `INTEIRA` com o motivo de cada classe | Retirar cada classe, individualmente | `bin/tests/test_suite_impacto.py:207`, `:211`, `:215`, `:219`, `:223` |
| Casos de borda sem decisão esperada | 24 h ainda seleciona; 24 h + 1 s pede inteira | Trocar `>` por `>=`; remover teto | `bin/tests/test_suite_impacto.py:227`, `:231` |
| Universo incompleto e edição fora de função sem diagnóstico | Ambos pedem `INTEIRA` | Ignorar divergência na contagem; tratar edição fora do corpo como coberta | `bin/tests/test_suite_impacto.py:235`, `:240` |
| Via final do wrapper indisponível | Pre-opus e pouso saem inteiros; filtro é recusado | Repassar `--volta` em cada final; aceitar flags de recorte | `bin/tests/test_suite_impacto.py:273`, `:280`, `:287` |
| Bateria ausente ou sem diagnóstico | Selos da candidata antecedem a execução; vermelho, pasta ausente e zero selos barram | Pular bateria no recorte ou na inteira; usar selos da porta; engolir vermelho; retirar guarda de pasta ou de zero selos | `bin/tests/test_suite_impacto.py:273`, `:293`, `:298`, `:304`, `:311` |
| Medida ausente | `sem medida` sem recibos; janelas sintéticas dão 1,50 → 1,00 inteiras por pouso | Exibir zero sem dados; contar recorte como inteira | `bin/tests/test_suite_impacto.py:324`, `:327` |

### Arquivos e comandos

- **Volta:** `bin/volta_intermediaria.sh:13`, `bin/vizinhos_da_volta.py:27`, `bin/suite_impacto.py:165`, `bin/suite_impacto_host.sh:5`.
- **Mapa, replay e medida:** `bin/suite_impacto_mapa.py:88`, `bin/suite_impacto_contexto.py:11`, `bin/suite_impacto_runner.py:8`, `bin/suite_impacto_replay.py:26`, `bin/suite_impacto_estado.py:24`.
- **Selo:** `bin/tests/test_suite_impacto.sh:4`, `bin/tests/test_suite_impacto.py:129`.
- `bash bin/tests/test_suite_impacto.sh` rodou inteiro sobre a base extraída por `git show`, **rc 1**, e sobre a cura, **rc 0**. O executor temporário rodou o caso de cada mutante, **29 × rc 1**. `bin/tests/test_suite_impacto.sh:4`
- `bash bin/tests/test_volta_intermediaria_rc.sh` com Git dublê, **rc 0**. `bash bin/tests/test_pista_certifica.sh` e `bash bin/tests/test_labels_fonte_unica.sh`, ambos **rc 0**. O segundo avisou que o hook instalado estava ausente. `bin/tests/test_volta_intermediaria_rc.sh:23` · `bin/tests/test_pista_certifica.sh:185` · `bin/tests/test_labels_fonte_unica.sh:98`
- `python3 -B bin/suite_impacto_replay.py --ids` e `--patch`, ambos **rc 0**. `bash -n`, compilação Python em memória e `git diff --check`, **rc 0**. `except` adicionados **0**. `bin/suite_impacto_replay.py:70` · `bin/suite_impacto.py:22` · `bin/volta_intermediaria.sh:11`
- `test_suite_rota_pista.sh`, `test_suite_motivo.sh` e `test_suite_uma_vez_por_arvore.sh` inteiros [nao verificado]. Os roteiros criam repositórios ou gravam metadados Git. `bin/tests/test_suite_rota_pista.sh:38` · `bin/tests/test_suite_motivo.sh:193` · `bin/tests/test_suite_uma_vez_por_arvore.sh:19`

Resultado do `grep -nHF` com os 12 nomes sobre os 11 arquivos listados, incluindo os novos:

```text
grep rc=1
```

**0 linhas de correspondência.** As provas desta volta são locais. A certificação fica com o Code e o opus verificador. `bin/tests/test_suite_impacto.sh:4` · `CLAUDE.md:244`

LEI-AKITA: origem=bin/suite.sh:228, testemunha=app/docs/RELATO.md:651 e app/docs/PROMPTS.md:3471, RED=bin/tests/test_suite_impacto.py:129, quem-mais-le=bin/volta_intermediaria.sh:41 e bin/gerar_estado.py:320, juizes novos=0, padrao=fitness function (app/docs/PLANO-PADROES.md:57)

## 04/12 08:05 · sessao b8d15e09263c · DISJUNTOR-B3-TARDIO · leitura · origem=Code

RESUMO: achado 1 | proximo: colher dossie e aguardar ACORDA ja_c3e e V6-FURO-OUTPUT antes do opus | onde: bin/disjuntor.py:1542

## 1. Mapa do B3

**A lacuna está na entrada da reprovação no estado.** `_reprovacoes_finais()` lê os `agent-*.jsonl` da sessão indicada, identifica os `SubagentHandback` de leitura final e devolve cada `REPROVADO` por ocorrência (`agent_id`, `agent_id#2` etc.). O selo do handback já carrega o `timestamp` do harness. `decide_b3()` relê a fonte dentro da transação e acrescenta a ocorrência a `reprovados` sem comparar com um pouso nem calcular a latência. [bin/disjuntor.py:679](/home/ronald/codex_ws/16e1491e10cf849a0e3b9b6db8fa92caabdd8e75/bin/disjuntor.py:679) · `bin/disjuntor.py:707–744,1125–1162,1491–1514,1542–1567`

| Porta | Quando roda e o que faz |
|---|---|
| **Stop** | O hook do projeto chama `_disjuntor_contido()` quando chega à coleta dos avisos da borda. `julga_b3()` recebe o transcript e o relógio da chamada. Obra parada gera `AVISO` deduplicado pela borda. `.claude/settings.json:3–12` · `bin/hook_stop_fila1.py:1610–1632,1848–1887` |
| **PreToolUse** | Varre antes do `Bash` reconhecido como `git commit` ou `git merge`, antes da abertura de `Agent` verificador final com ID e antes da chamada de `codex_pergunta` como verificador com obra. No caminho do commit, a falta de confirmação da gravação gera `B3-NAO-GRAVOU`. `.claude/settings.json:62–71` · `bin/disjuntor.py:3270–3318,3370–3387` |
| **`commit-msg`** | Com `MERGE_HEAD`, chama `--merge-obra` com a mensagem e a árvore do índice. A decisão é feita **sem transcript**, sobre o estado persistido, a triagem e as provas de liberação. A porta exige `OBRA:` e, quando aplicável, `APROVA-DIFF`. Em mão única, `PARADA` dá rc 3 e `NAO SEI` dá rc 4. Mão dupla passa com `AVISO` depois das guardas iniciais. `bin/commit_msg.sh:19–41` · `bin/disjuntor.py:2064–2109,2142–2152` |
| **Cron** | A varredura está nas portas acima. O cron documentado da ACORDA e a publicação do ESTADO são caminhos distintos. O crontab ativo ficou **[nao verificado]** por falta de permissão de leitura. `app/docs/RELATO.md:137` · `bin/acorda.py:100` · `bin/gerar_estado.py:294–300` |

**No limiar**, a primeira reprovação final ou a terceira volta Codex triada `PROCEDENTE` arma `disparado`, fotografa o topo e anuncia `DISJUNTOR … obra PARADA` após gravar o estado. O recado ainda fala em negar novas voltas, embora os ramos atuais de abertura continuem a varrer e deixem a trava do B3 para o merge. As liberações existentes e o `AVISO` de mão dupla operam por outros critérios. Nenhum desses ramos identifica coleta posterior ao pouso. `bin/disjuntor.py:145–147,1065–1095,1575–1588,1592–1648,2088–2109,3296–3318`

**Fonte proposta para o pouso:** histórico de primeiro pai da `main` viva, com identidade exata, SHA e `%ct` do pouso efetivo. Reaproveitar a regra de `POUSO` / `RE-POUSO` / revert da ACORDA quando ela pousar, com uma leitura da referência explícita da `main`. O `OBRA:` identifica a obra, mas também aparece em commits de raia. `_tree_da_obra()` usa `git log --all` para provar o vínculo árvore–obra. O RELATO corrobora o ato e o `APROVA-DIFF` autoriza o diff antes do commit. A prova de pouso vem da integração no histórico da principal. `bin/disjuntor.py:1290–1332,2082–2087,2158–2171` · `/home/ronald/wt-acorda-c3e-071346/bin/rc_sem_colher.py:310–341` · `/home/ronald/verpouso.py:22–54`

**O caso histórico exige um controle próprio.** `935c8d96` é um merge da principal com assunto legado `MOTOR-LE-O-TURNO-INSTRUMENTO pousa (…)`, sem trailer `OBRA:`. O `%cI` conferido no Git é **18:49:24** e a trilha registra o disparo às **18:49:54**. São **30 s do pouso ao disparo**. A latência da varredura começa no handback reprovado, cujo segundo exato ficou **[nao verificado]**. A regra de assunto da ACORDA não reconhece esse formato legado. `app/docs/BACKLOG.md:2446` · `app/docs/RELATO.md:6856,6861` · `logs/sessao/disjuntor.log:69–72` · `/home/ronald/wt-acorda-c3e-071346/bin/rc_sem_colher.py:155–157,310–324`

## 2. Censo de escritores e leitores

| Fonte ou estado | Escritores | Leitores do B3 e consumidores |
|---|---|---|
| **Transcripts e `*.meta.json` dos subagentes** | Harness grava papel, modelo, handback e relógio. `bin/disjuntor.py:454–458,679–688,1113–1122` | `_reprovacoes_finais()`, `_veredito_e_obra()` e `_selo_do_handback()`. Meta ilegível conta contra quando o handback final é legível. `bin/disjuntor.py:707–744,1125–1156` |
| **`logs/sessao/disjuntor_estado.json` e `.lock`** | `_com_estado()` persiste com `flock` e `os.replace`. `decide_b3()` escreve contagens, histórico, disparo, fotografia e solta. `_rearma_sob()` arquiva ocorrências e reseta a trava. A triagem atualiza `b3_triagem_linhas`. `bin/disjuntor.py:356–407,1386–1436,1509–1643,1863–1905` | Stop e PreToolUse via `julga_b3()`; merge via `estado_b3()` / `estados_b3()`; `_candidata_solta()` e merge leem o histórico de árvores. O ESTADO lê os campos separados de final sem obra. `bin/hook_stop_fila1.py:1624–1632` · `bin/disjuntor.py:1677–1722,1750–1803,2103–2152,3654–3699` |
| **`logs/codex/triagem.log`** | `--triagem` / `_triagem_sob_trava()` acrescenta sob a trava do estado, usando o `.id` que o wrapper emite para a resposta. `bin/codex_pergunta.sh:1071` · `bin/disjuntor.py:1353–1402,3844–3847` | `_triagens()` é chamada pela decisão, pelo rearme e pelo próprio escritor. O último veredito da volta manda. Trilha truncada ou ilegível dá `NAO SEI`. `bin/disjuntor.py:1405–1441,1524–1529,1866–1871` |
| **`logs/sessao/disjuntor.log`** | `trilha()` escreve `B3-GRAVA`, `DISJUNTOR`, `LIBERA`, `REARMA`, `AVISO` e `FALHA` pelos pontos de decisão. `B3-GRAVA` identifica a chamada e sai após gravação do estado. `bin/disjuntor.py:214–222,1560–1584,1645–1665,1892–1899,2094–2097` | `ler()` / `linha()`, CLI `--linha` e `gerar_estado.py` publicam os contadores. `verpouso.py` lê `DISJUNTOR B3` e `REARMA B3` para sua medida. `bin/disjuntor.py:3445–3486,3748–3766,3832–3837` · `bin/gerar_estado.py:294–300` · `/home/ronald/verpouso.py:123–145` |
| **`logs/hook_stop_borda.tsv`, `.lock` e `logs/hook_stop_fila1.log`** | `_avisos_por_borda()` coordena `_borda_grava()` e `_trilha()`. Confirma a impressão do aviso depois da linha gravada. `bin/hook_stop_fila1.py:33,139,985–993,1044–1097,1869–1886` | O Stop seguinte lê `_borda_le()` e compara tipo, obra e impressão do recado, incluindo o par `(n, nc)`. O TSV guarda a deduplicação do aviso. `bin/hook_stop_fila1.py:1030–1041,1079–1095,1624–1632` |
| **Topo do `app/docs/RELATO.md`** | A condução registra o `PAREI: !` ou a pergunta quando o caso pede. O disparo em si escreve na trilha. No rearme, `_responde_parei_b3()` usa a porta de escrita do RELATO para marcar o `PAREI` correspondente `RESPONDIDA` após gravar o estado. `app/docs/RELATO.md:798` · `bin/disjuntor.py:1575–1585,1817–1860,1888–1905` · `app/core/esteira_vigia.py:846–848,915–925` | O B3 lê `DESENHO` e `RESPONDIDA` por `_topo_consistente()`. Stop, `rc_sem_colher`, alarme de sessão ociosa e handoff leem o topo para seus próprios efeitos de espera e diagnóstico. `bin/disjuntor.py:995–1042,1590–1637,1689–1716` · `bin/hook_stop_fila1.py:1651–1665` · `bin/rc_sem_colher.py:280–288` · `bin/alarme_sessao_ociosa.py:119–149` · `bin/handoff_sessao.sh:94–132` |

## 3. Selos existentes e RED faltantes

- **`test_disjuntor.sh`** cobre uma reprovação final, limiar e migração, aviso no Stop, liberação/rearme, topo inválido ou antigo, atomicidade e ordem dos anúncios. Também cobre três voltas Codex, triagem defeituosa, final sem obra e `commit-msg` real com casos mão única e mão dupla. `bin/tests/test_disjuntor.sh:310–439,756–1187,1218–1363,1449–1588,1620–1647`
- **Selos vizinhos:** `test_b3_solta_sozinho.sh` cobre `ACHADO`, `DESENHO` respondido, amarra à árvore, concorrência, rearme/PAREI e autoria do `B3-GRAVA`. `test_hook_stop_borda.sh` cobre mudança do par `(n, nc)` e deduplicação. `test_mao_unica.sh` cobre o efeito do diff do merge, inclusive índice alternativo. `test_wrapper2_lista_fechada.sh` cobre o recibo de aprovação. `bin/tests/test_b3_solta_sozinho.sh:131–261,379–459,508–554,923–1028,1267–1348` · `bin/tests/test_hook_stop_borda.sh:228–268` · `bin/tests/test_mao_unica.sh:153–205` · `bin/tests/test_wrapper2_lista_fechada.sh:115–172`
- **RED A — alarme sem trava.** Num repo de teste, handback reprovado em `t=100`, pouso comprovado na principal em `t=160`, primeira coleta em `t=190`. Exigir um `ALARME B3` com obra, ocorrência, chamada e SHA do pouso, confirmação de gravação no PreToolUse, ausência de `obra PARADA` na trilha e nenhuma trava nova no estado ou no topo. Conferir a porta de merge **mão única**, para o bypass de mão dupla não mascarar o defeito. Controles: `OBRA:` só na raia, pouso de outra obra, revert, obra ainda aberta e uma parada independente que deve continuar valendo. Incluir a forma legada de `935c8d96`. `app/docs/BACKLOG.md:2446` · `bin/disjuntor.py:1542–1588,2064–2109` · `bin/tests/test_disjuntor.sh:1344–1363`
- **RED B — latência registrada.** Na mesma fixture, exigir `latencia_s=90`, derivada de `190 − 100`. A distância do pouso vale `30 s` e serve de controle. Revarrer a mesma ocorrência pelo outro hook e exigir uma só amostra, mantendo o instante da primeira coleta gravada. Cobrir timestamp ausente ou futuro com latência indisponível e falha de gravação sem recibo positivo. `bin/disjuntor.py:679–689,1159–1170,1479–1487,1645–1665,3284–3289`

A cobertura acima foi conferida por leitura. Os resultados de execução nesta rodada ficam **[nao verificado]**. O selo cria diretório temporário, e o caso integrado cria um repo e commits. `bin/tests/test_disjuntor.sh:237,1344–1363`

## 4. Arquivos em comum e ordem segura

**ACORDA ja_c3e → V6-FURO-OUTPUT → DISJUNTOR-B3-TARDIO.** Colher a inteira da ACORDA, recompor sobre a `main`, validar e pousar. Depois, abrir a V6 sobre o novo HEAD e pousá-la antes de abrir a cópia do B3. A ACORDA toca `bin/disjuntor.py`, `bin/rc_sem_colher.py` e `bin/acorda.py`. A V6 declara `bin/disjuntor.py` e `bin/tests/test_disjuntor.sh`, os dois arquivos mínimos propostos para este B3. A `ja_c3e` não contém `eaa6b984e` por ancestralidade, enquanto o hash do dossiê contém. Na recomposição, conferir explicitamente a solta por `DESENHO` respondido da B3-POR-EFEITO. `app/docs/RELATO.md:666–670` · `app/docs/BACKLOG.md:2346,2354` · `logs/LIMBO-0412-0058/reconcilia/r.md:16–18,31–34` · `logs/DISJUNTOR-B3-TARDIO/PROXIMO.md:4–6`

**Outra reserva já anotada:** LEIS-NA-VOLTA c3 também aponta `bin/disjuntor.py` depois da ACORDA. Conferir a reserva no despacho e serializar se a c3 já tiver assumido o arquivo. Sua posição relativa à V6 fica **[nao verificado]**. `app/docs/RELATO.md:580,609,765` · `logs/LEIS-NA-VOLTA/PROXIMO.md:1`

## 5. BRIEF para o opus construtor

- **ARQUIVOS** — `bin/disjuntor.py` e `bin/tests/test_disjuntor.sh`. Conferir na base recomposta se a prova Git de pouso pode ser compartilhada com a ACORDA. Se compartilhar exigir mudança em `bin/rc_sem_colher.py`, declarar o arquivo e rodar também seu selo. PETREA inclui o disjuntor e o selo que o nomeia. Construção e revisão final completa são do opus. `bin/codex_pergunta.sh:281–287` · `CLAUDE.md:239–246` · `/home/ronald/wt-acorda-c3e-071346/bin/rc_sem_colher.py:310–341`
- **Contrato proposto** — Na entrada de uma ocorrência inédita em `decide_b3()`, reconhecer como tardia a coleta posterior ao pouso comprovado da volta a que pertence. Para o caso motivador, usar `handback ≤ pouso < coleta`. Uma reprovação de volta nova segue o caminho ativo. Prova ausente ou inconclusiva segue a decisão atual. Gravar a ocorrência tardia e sua medida pelo escritor do estado, com sua trilha de `ALARME`. Conservar a identidade da reprovação sem adicioná-la à contagem ativa ou ao histórico que veta uma árvore. Usar o `agora` da borda e o timestamp do handback. Tratar relógio inválido como medida indisponível. `app/docs/BACKLOG.md:2446` · `bin/disjuntor.py:679–689,1231–1245,1473–1487,1542–1588,1645–1665` · `app/docs/LEIS.md:150`
- **RED e mutantes** — Fazer A e B falharem na base e passarem na cura. Mutante A devolve a ocorrência tardia ao caminho que arma `disparado`. Mutante B troca o timestamp do handback pelo `%ct` do pouso, produzindo `30` onde o selo exige `90`. O controle de revarredura deve derrubar uma duplicação ou recálculo da primeira medida. Selos vizinhos, inteira da árvore recomposta e opus final com `APROVA-DIFF` do diff de pouso. `CLAUDE.md:22–23,57–64,239–246` · `bin/disjuntor.py:1575–1588,2158–2171`
- **PROIBIDO try/except novo.** Proibido cron novo para esta cura, segundo juiz de pouso, `git log --all` como prova de integração, rearme automático de parada preexistente, backfill do estado e mudança de limiar ou de regra de liberação nesta fatia. A prova Git deve ter prazo e ficar fora da trava do estado. `logs/DISJUNTOR-B3-TARDIO/DOSSIE/q.md:15` · `app/docs/LEIS.md:59–65,137` · `bin/disjuntor.py:1181–1198,1463–1466,1592–1637,1850–1854`

## 6. Perguntas de lei — 0, abre

**DECIDIDO PELA LEI da obra** — A coleta tardia da reprovação da volta pousada vira alarme, com latência registrada. A fonte Git, a unidade em segundos e os controles de fronteira são decisões técnicas propostas neste dossiê. A abertura de construção aguarda os arquivos em comum. `app/docs/BACKLOG.md:2446` · `CLAUDE.md:177–187` · `.claude/skills/paradas-e-avais/SKILL.md:35–41`

- **SIMPLIFICA-V3 / PARADA 4 e B3-POR-EFEITO** — não responde porque regulam a porta do merge e a liberação de uma obra já armada. `app/docs/CORTES.md:635–637` · `.claude/skills/paradas-e-avais/SKILL.md:20–34` · `app/docs/BACKLOG.md:2354`
- **ACORDA-SEM-LACO, item b** — não responde porque o fim da obra ali delimita alertas da ACORDA. O `PROXIMO.md` terminal faz parte desse contrato local. `logs/CUSTO-DE-COORDENACAO-OBRA-PRONTA-ACORDA/ja_c3d/aval_acorda_sem_laco_0412_0700.txt:1` · `/home/ronald/wt-acorda-c3e-071346/bin/rc_sem_colher.py:327–341`
- **Juiz único, escritor único, L-001/L-002/L-007/L-111** — não responde porque fixa onde decidir, escrever e ler, sem definir o evento de pouso nem os relógios da latência. **L-003/L-128** orientam a medição na fonte e o relógio injetado. `app/docs/LEIS.md:59–65,137,150` · `app/docs/GLOSSARIO.md:20`
- **Célula soberana e lâmpada 4a** — não responde porque as regras de dia, marcos e sinal de domínio não definem integração Git ou coleta de handback. **L-117** disciplina quando subir uma lei nova. O contrato de `DISJUNTOR-B3-TARDIO` já dá a decisão material. `app/docs/LEIS.md:71,138` · `app/docs/CORTES.md:423,649` · `bin/disjuntor.py:149` · `app/docs/BACKLOG.md:2446`

## 7. PROXIMO proposto

**estado** `DOSSIE entregue, construção em espera` / **quem** `sessão colhe → opus construtor` / **travada por** `pousos da ACORDA ja_c3e e da V6-FURO-OUTPUT, com conferência da reserva LEIS-NA-VOLTA c3` / **proximo** `colher dossiê e abrir cópia do HEAD resultante para RED A/B` / **antes** `LIMBO 04/12 marcou ENTRA; reconferir B3-POR-EFEITO na árvore recomposta`. `logs/DISJUNTOR-B3-TARDIO/PROXIMO.md:2–6` · `logs/LIMBO-0412-0058/reconcilia/r.md:18,31–34` · `app/docs/BACKLOG.md:2354`

## 04/12 07:59 · sessao c304fb010a1d · INTERVALO-SEM-PREVISTO · leitura · origem=Code

RESUMO: achado | proximo: abrir construtor da cura na regeneração, com 0 perguntas de lei | onde: app/docs/BACKLOG.md:2775

## 1. O que mudou desde a l1

Conferi a cópia `a432357c7f75cf080fbf32da2345240105b1e97f`. O repositório registra o pouso da E4C-F5-82-FALTA em `c28aaafc6`. A cópia veio sem metadados Git, então o “antes” abaixo vem da l1 e do histórico registrado no código. O diff exato contra o pai do merge está [nao verificado]. `app/docs/RELATO.md:638–641`

| Ponto | Antes | Agora na cópia |
|---|---|---|
| Eleição da disputa e pedido de correção | A API elegia por conta própria. O botão web olhava o cartão inteiro e o POST web podia reabrir sem a guarda da API. `app/docs/RELATO.md:62,81` | Web e API elegem pelo chamado. A D1 aplica a disponibilidade às perguntas da disputa eleita, relê sob a trava e só então chama `reabrir_para_correcao`. As duas cascas traduzem a decisão da mesma porta. `app/chamados/services/fio.py:120–181,297–348,525–530` · `app/chamados/models.py:2593–2622,2662–2705` · `app/api/views.py:1022–1027,1169,2729–2737` · `app/chamados/views.py:1332–1341` |
| Nascimento de perguntas | A l1 apontava duas chamadas no emissor e outras duas nas declarações. O repasse legado de `intervalo_ausente` usava o contexto. `l1/r.md`, seção 1 [nao verificado quanto à numeração do anexo] | As quatro chamadas continuam nos mesmos sítios. O ramo legado ainda deriva motivo e dia de `contexto_json['marcos_faltantes']`. A fábrica e o repasse de `batida_ausente` com marco nomeado continuam lendo a ata. `app/chamados/services/disputa_emissao.py:453,851,1149–1192` · `app/chamados/services/declaracao_texto.py:404,702` · `app/chamados/services/fabrica_da_celula.py:52–74` |
| Juiz de vida e retenção | A l1 citava `pergunta_viva` em `juizes.py:911`, o gate do chamado em `models.py:429–450` e a tentativa do cartório por marco extinto em `cartorio.py:1600–1617`. | O C6 continua sustentando o fio. Marco ausente devolve `None` no leitor da lâmpada, e o dia `cobrado` ainda pode manter a pergunta viva. O cartório tenta reconciliar o chamado de marcos extintos e o gate veta se sobra pergunta viva sem destino para reatar. O retentor lê o veredito lavrado. `app/chamados/juizes.py:919,987–1028,1563–1582,1624–1637` · `app/chamados/models.py:437–458` · `app/ponto/services/cartorio.py:1601–1618` · `app/folha/export.py:1366–1373` |
| Encerramento pela tela | A l1 encontrou `admin_encerra` sem botão e descreveu o fecho da disputa inteira. `app/docs/RELATO.md:17232` | A **C7** entregou a tela **Disputas**, com seleção por pergunta e motivo obrigatório. A disputa só fecha quando o restante permite. O re-pouso está registrado. Disponibilidade das duas perguntas do #40588 hoje [nao verificado]. `app/docs/RELATO.md:1066` · `app/templates/chamados/fio_colaborador.html:12` · `app/templates/chamados/disputa_admin.html:13–35` · `app/chamados/views_disputa_admin.py:38–77` · `app/chamados/models.py:2112–2118,2344–2355` |

**A correção de rumo da l1 é na regeneração.** No #40588, o registro da sonda põe a emissão das #61520/#61521 às 12:36, com 11:00/12:00 no DNA, e a regeneração às 12:42, já sem pausa. O desvio do repasse legado continua visível no código, mas o registro do caso aponta para `ORFA-DE-REGENERACAO`. O ramo exato que inseriu essas perguntas está [nao verificado]. `app/docs/RELATO.md:17244` · `app/docs/BACKLOG.md:2775` · `app/chamados/services/disputa_emissao.py:1149–1175`

Nos #41733 e #42642, as quatro emissões antecedem a regeneração. O DNA anterior mostra pausa 12:00–13:00 e o atual mostra 07:00–19:00, 720 min previstos e zero marcos faltantes. A fábrica pela ata é compatível com os horários registrados. O caminho executado está [nao verificado]. A sonda conta **66 perguntas abertas** em dias de cadastro indenizável, **26 na comp. 11**, **0 sem dia** e **27 sem escala**. O total de órfãs comprovadas dentro dessas 66 está [nao verificado]. `DADO RASPADO:3–12` · `app/docs/RELATO.md:1044` · `app/chamados/services/fabrica_da_celula.py:35–74`

## 2. Brief do construtor

**Padrão — `Single Source of Truth / Aggregate Root` e `Single Writer Principle`.** A célula soberana fornece o previsto, a ata fornece o estado dos marcos e as portas atuais registram a retratação e o fecho. `app/docs/GLOSSARIO.md:11–12` · `CLAUDE.md:124–133` · `app/docs/BACKLOG.md:836,2775`

**Arquivos propostos**

- `app/ponto/portas/celula.py` — aproveitar o `EventoCelula` existente para os dias efetivamente reescritos. Cobrir a regeneração em frota e o caso em que a impressão do cartório fica estável. O evento deve levar à leitura de uma ata coerente com o DNA atual. `app/ponto/portas/celula.py:163–168,297–327,468–480,542–554,998–1019` · `app/docs/RELATO.md:2085`
- `app/chamados/reconciliador.py` e `app/ponto/services/lastro.py` — no consumidor existente, reler sob a trava a pergunta, seu dia de turno, a âncora e a célula. Para a fatia sem pausa, aposentar apenas perguntas mudas de intervalo cujo fundamento a reescrita retirou. Usar `periodos_do_dia` para conferir DNA e ata, `marcos_inexistentes` para a cobrança nomeada e o carimbo de identidade `motivo_retratado`, com decisão de retratação por pergunta. Depois, passar pelo `reconciliar` e pela relavra do cartório. Consumir `orfa_regeneracao` por `retirar_contexto` após o tratamento, preservando a trilha. A marca de contexto ajuda quando existe. Para perguntas sem esse contexto, a prova vem da reescrita do dia e dos papéis da célula. Ata inconclusiva, âncora ambígua e resposta sem veredito ficam nas guardas existentes. `app/chamados/reconciliador.py:1525–1546,1572–1602` · `app/ponto/juiz_batida.py:153–209,230–253` · `app/ponto/services/lastro.py:98–115,364–409` · `app/chamados/models.py:437–458,2453–2469,3751–3785` · `app/chamados/services/contexto.py:108–128`
- `app/chamados/tests/test_e2_celula_regenerada_reavalia.py` e `app/escala/tests/test_cobranca_orfa_regeneracao.py` — ensaiar pela porta real e pelo consumidor existente. Esses caminhos ficam fora de `models/` e da lista fechada do wrapper. O brief usa as portas e a infraestrutura atuais, sem `try/except`, instrumento ou lei novos. `app/chamados/tests/test_e2_celula_regenerada_reavalia.py:69–72,124–150` · `app/ponto/management/commands/gerar_celulas.py:232–238` · `bin/codex_pergunta.sh:810`

**REDs propostos, com controle e mutantes**

| Caso | Cadastro, batidas e resposta esperada | Mutante que o teste mata | [nao verificado]
|---|---|---|
| **R1 — #40588** | Fixture 12×36 que perde a pausa 11:00–12:00. Batidas E07:00/S19:00. A nova célula vale **720 min previstos e 720 realizados**. As duas perguntas mudas saem com trilha, o chamado passa pelo gate e, sem outro protesto, o dia sai de `espelho_cobrado`. Rodar de novo produz a mesma situação e uma só retratação por pergunta. `app/docs/RELATO.md:17244` · `app/ponto/services/cartorio.py:1601–1618` · `app/folha/export.py:1366–1373` | Só limpar `orfa_regeneracao` ou só tentar fechar o chamado, deixando o fio vivo. `app/chamados/services/contexto.py:108–128` · `app/chamados/models.py:437–458` |
| **R2 — #41733/#42642** | Fixture 12×36 com `intervalo_indenizavel=True`, pausa anterior 12:00–13:00 e repasse legado ausente. Após regenerar sem pausa, E07:00/S19:00 dão **720 previstos e 720 realizados** de jornada. As perguntas mudas do DNA anterior saem, inclusive no caminho de frota. As rubricas seguem a apuração existente. `DADO RASPADO:3–9` · `app/ponto/portas/celula.py:452–467,531–554` · `app/docs/LEIS.md:79–81` | Exigir categoria ou marca do repasse para tratar a pergunta, usar a flag como prova de pausa ou pular o evento com `recalculo=False`. `app/chamados/services/disputa_emissao.py:1149–1168` · `app/escala/services/regeneracao.py:141–155` · `app/chamados/tests/test_e2_celula_regenerada_reavalia.py:137–158` |
| **R3 — controle de escopo** | No mesmo fio, outro dia 07:00–19:00 conserva pausa 12:00–13:00. E07:00/S12:00/S19:00 deixam a volta sem lastro. O previsto é **660 min** e a pergunta desse dia continua com fundamento. Incluir uma resposta sem veredito no fio para provar a guarda. `app/chamados/services/declaracao_texto.py:43–58,122–144` · `app/chamados/juizes.py:1514–1548` · `app/docs/BACKLOG.md:2076` | Retirar por motivo na disputa inteira, ou encerrar a respondida junto com as mudas. `app/chamados/models.py:2453–2469` · `app/chamados/juizes.py:1536–1548` |
| **R4 — prova insuficiente e competência protegida** | Fixture 07:00–19:00, E07:00/S19:00, **720 min no cadastro**. Com ata ausente ou desalinhada, a ausência da pausa fica sem prova para o ato. Em competência trancada, o C6 tira a pergunta da fila por leitura. Nos dois braços, a pergunta conserva seu histórico e a trilha ganha zero retratações. `app/ponto/juiz_batida.py:199–209,230–240` · `app/chamados/juizes.py:1031–1042,1518–1526` | Tratar ata vazia como prova de extinção ou persistir o silêncio da tranca. `app/ponto/services/lastro.py:98–115` · `app/chamados/reconciliador.py:801–808` |

**Quem mais lê, pelas funções reais**

- `marcos_inexistentes` tem duas chamadas de produção na cópia, `_julgar_colab_corpo` no cartório e `ChamadoColaborador.premissa_regularizada` na guarda de reabertura. `retirar_contexto` já é chamado em dois pontos de `_relavrar_orfa`. O cron de `reconciliar_grade` roda sem `--apply`. `app/ponto/services/cartorio.py:1604–1606` · `app/chamados/models.py:1354–1366` · `app/ponto/management/commands/reconciliar_grade.py:449–474` · `app/config/crons.py:462`
- `periodos_do_dia` alimenta `_jornada_que_mente` no cadastro, `papel_por_minuto_da_ata` nos turnos, `_periodos_pelo_marco` no motor e `_furo_so_da_pausa` na folha. `app/escala/services/cadastro_realidade.py:300` · `app/ponto/turnos.py:1633` · `app/ponto/motor_calculo_v2.py:643` · `app/folha/export.py:1274`
- `motivos_retencao_celula` alimenta `classificar_export` via `motivos_retencao_espelho`, o Retrato via `_dias_que_retem`, a prévia via `_cobre_a_retencao` e o vigia de pausa via `censo`. A prova de ponta usa essa função real antes e depois da relavra. `app/folha/export.py:1086,1437–1443` · `app/folha/fora_da_folha.py:115–122` · `app/folha/previa.py:150–171` · `app/folha/services/vigia_pausa.py:100–125`

**Perguntas de lei**

0. **Abre.** O corte já manda a regeneração levar o lastro ao fecho da cobrança extinta, com trilha. A fatia usa a célula atual e preserva o que ainda tem fundamento. O estoque inteiro das 66 e casos com identidade ambígua ficam [nao verificado]. `app/docs/BACKLOG.md:836,2076,2775,2779` · `app/chamados/services/declaracao_texto.py:49–58`

## 3. Mão única e DINHEIRO

**MÃO ÚNICA.** O diff proposto toca `ponto/` e a lavra da célula, que alimenta a retenção da folha. O rito pede RED-CERTO com mutantes, censo, suíte verde e revisão final. `CLAUDE.md:155–164` · `bin/mao_unica.py:22–25` · `app/folha/export.py:1366–1373`

**DINHEIRO item 1.** Para apply em competência não exportada, a redação-base pede reversão em `logs/` por colaborador, integridade da exportada provada por hash antes/depois e prova **da frota** no `RELATO` depois, no mesmo marco. O corte posterior **ESPELHO-ONLINE** retira a reversão prévia e o DIFF antecipado como portões do apply. A lista do que mudou sai no ato para a Pauta DP, sem TXT de reposição, e a volta é por `git revert`. A competência guardada segue o item 2. Para esta fatia, a prova deve mostrar quais dias e linhas saíram da retenção e quais rubricas se moveram. Resultado de frota, hashes e impacto financeiro [nao verificado]. `.claude/skills/dinheiro-e-exportacao/SKILL.md:20–39` · `app/docs/CORTES.md:662`

_10180 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
