# CODEX-ESTADO

> Ultima resposta processada: **07/12/2026 13:29** · publicado em **07/12/2026 13:31** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 07/12 13:29 · sessao 0d60266d379f · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

RESUMO: verde | proximo: Code rodar a suíte nativa e encaminhar ao opus verificador | onde: app/r.md:1

A entrega está em [r.md](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-092125/app/r.md:1), com o mapa dos três bloqueios, os mutantes e a linha LEI-AKITA.

- O B-I28 voltou a `expectedFailure`. A sonda manteve o segundo par inteiro e os deltas −688/1397. A HE50 foi de 11 min sem pausa e zero com 60 min de desconto. `app/ponto/tests/test_he_intra_dobrada.py:273` · `app/ponto/tests/test_o280_bateria_da_lei.py:5242`
- O oráculo passou a ler a apuração carimbada pelo motor. A dedução contratual passou a funcionar nos dois limiares testados. `app/ponto/calculador/alimentacao.py:170` · `app/ponto/tests/test_he_intra_dobrada.py:342`

**45 testes passaram em memória**, e os mutantes provocaram as falhas descritas no relatório. A suíte nativa parou no import de `django.test`. O total de 43 falhas esperadas fica [nao verificado]. `app/r.md:23`

## 07/12 13:25 · sessao 21b51ff67d53 · DIA-DA-BATIDA-JUIZ-UNICO · verificador · origem=Code

RESUMO: bloqueia 2 | proximo: vincular o POST à entrada escolhida, tratar seleção expirada e provar ambos até a aprovação do DP | onde: app/ponto/views.py:1630

## Dois bloqueios na justificativa

1. **A c12 aceita um formulário expirado e o DP aprova sem registrar a saída.** No ensaio em memória, a entrada `PK 1`, de 20/11 às 19h, aparecia no GET com 47h59 de idade. Enviei o mesmo formulário dois minutos depois, com saída informada às 07h do dia seguinte. No pai, o POST vinculou `PK 1` e a aprovação chamou o escritor de saída uma vez. Na c12, o POST gravou `batida_entrada=None`, respondeu sucesso e a aprovação devolveu sucesso com **zero chamadas ao escritor**. Nos dois casos a aprovação invalidou o fechamento. O limite de exibição do GET passou a determinar se uma saída informada chega ao escritor. `21c915ebe:app/ponto/views.py:1630`, `app/ponto/views.py:1613`, `app/ponto/views.py:1663`, `app/ponto/services/justificativa.py:152`, `app/ponto/services/justificativa.py:187`, `app/ponto/services/justificativa.py:205`.
2. **Dois turnos abertos no mesmo dia continuam indistinguíveis no POST.** Com duas entradas vivas, às 06h (`PK 1`) e às 19h (`PK 2`), o juiz real devolveu dois turnos abertos de 20/11. O HTML dá o mesmo valor às duas opções. Ao escolher 19h, o POST vinculou `PK 1` tanto no pai quanto na c12. Para uma saída às 21h, a aprovação recebe um intervalo de **15h em vez de 2h**, cruzando o limiar de aviso de 12h. O defeito antecede a c12 e permanece na seleção que ela alterou. `app/ponto/turnos.py:1424`, `app/templates/ponto/justificativa_form.html:27`, `app/ponto/views.py:1630`, `app/ponto/services/justificativa.py:171`.

## As cinco causas da triagem

| Causa | Prova contra o pai e caso adicional |
|---|---|
| **15 erros do `supra_juiz`** | Curada na origem dos erros, os dois dublês. Reproduzi as **15 ocorrências** no pai por `ImportError` de `dia_das_batidas`. Na c12, `test_RED_comando_le_lavra_da_fk`, o controle sem FK e as guardas passam. O caso adicional de virada usa o juiz real e exige **duas marcas no dia do turno**, inclusive a saída civil do dia seguinte. `app/ponto/management/commands/supra_juiz.py:73`, `app/ponto/tests/test_e4b_c5_sem_banco.py:593`, `app/ponto/tests/test_e4b_c5_sem_banco.py:736`, `app/ponto/tests/test_e4b_c5_sem_banco.py:745`, `app/ponto/tests/test_dia_batida_leitores_c10.py:249`. |
| **Tupla do GET** | Curada no teste, que lia o campo errado. Executei o trecho de `test_lista_oferece_entrada_real` com a tupla publicada. O pai dá `TypeError` ao subtrair `date` de `datetime`; a c12 mede **14h**. A volta do intervalo, com **7h**, falharia na igualdade do timestamp e no piso de 13h. `21c915ebe:app/ponto/tests/test_turnos_abertos_nucleo.py:79`, `app/ponto/tests/test_turnos_abertos_nucleo.py:64`, `app/ponto/tests/test_turnos_abertos_nucleo.py:79`. |
| **Relógio solto** | Curado no teste. Rodei o selo nas duas cópias: o pai acusa precisamente `test_bater_colisao_oposto.py`, a c12 passa. O teste agora congela o POST 30 s depois da E e exige status, PK e zero S nova. O controle de fronteira é o mesmo instante da E, que retorna pela chave idempotente antes de S148. `app/core/tests/test_selo_teste_sem_relogio.py:67`, `app/ponto/tests/test_bater_colisao_oposto.py:38`, `app/ponto/registro_batida.py:199`, `app/ponto/registro_batida.py:213`. |
| **POST julga tipo cru** | O julgamento cru saiu da origem. No pai, o selo acusa `views.py:1630` e o teste funcional recebe **PK 2** do turno fechado onde exige **PK 1** do aberto. Ambos passam na c12. A virada também passa. Os dois bloqueios acima mostram onde a seleção continua incompleta. `app/ponto/tests/test_contract_no_raw_tipo_judgment.py:58`, `app/ponto/tests/test_dia_batida_leitores_c10.py:285`, `app/ponto/tests/test_dia_batida_leitores_c10.py:320`. |
| **Reconsulta após S148** | Curada na origem da divergência, as três cascas. No pai, o C4 devolve **PK 2** nos três subtestes após a chegada da concorrente. Na c12, devolve **PK 1**, com timestamp e sequência conferidos nas APIs. Os controles também cobrem duas opostas já vivas, retratada a 30 s versus viva a 40 s e os limites inclusivos de ±300 s. `app/ponto/tests/test_dia_batida_leitores_c4.py:60`, `app/ponto/tests/test_dedup_retratada_c4.py:90`, `app/ponto/tests/test_dedup_retratada_c2.py:287`, `app/ponto/tests/test_dedup_retratada_c2.py:299`. |

## Leitores, dinheiro e diff

- **Justificativa.** A FK alimenta o painel do DP, a aprovação avulsa, a validação da hora na materialização retroativa e a ação do Resolver, que exige uma entrada apurável. A aprovação em lote usa `saida_informada` e `batida_gerada_id` e pode chamar o escritor mesmo com FK vazia. O teste novo termina na FK e na lista renderizada. Cobertura da seleção expirada ou ambígua até esses consumidores [nao verificado]. `app/templates/ponto/partials/painel_justificativa.html:129`, `app/ponto/services/justificativa.py:152`, `app/ponto/services/justificativa.py:475`, `app/ponto/services/veredito_celula.py:322`, `app/ponto/views.py:1835`, `app/ponto/tests/test_dia_batida_leitores_c10.py:319`.
- **Recusa.** O PWA v2 usa `status`, a fila offline remove o item após 2xx e o PWA clássico exibe o corpo da resposta. A materialização de par usa `batidas_ids` e `janela`, com teste para colisão só com a irmã e para colisão também com marca alheia. S148 retorna antes da criação da batida e do evento de fechamento. Consumidores nativos do JSON [nao verificado]. `app/templates/ponto/bater_ponto_v2.html:168`, `app/static/pwa.js:153`, `app/templates/ponto/bater_ponto.html:533`, `app/chamados/services/materializacao.py:1735`, `app/ponto/tests/test_dia_batida_leitores_c4.py:41`, `app/ponto/registro_batida.py:220`.
- **Dinheiro.** No caso das 48h, o delta provado é **1 chamada ao escritor de saída → 0**. Com a saída, a porta aciona o recálculo por evento. A aprovação isolada invalida o carimbo. O fechamento lê a justificativa aprovada, lavra o `DiaPago` a partir do resultado e fornece os valores ao TXT. Delta de horas pagas, reais, `DiaPago` ou bytes do TXT em produção [nao verificado]. A L-085 manda atribuir a jornada ao dia de início. A L-113 permite recálculo fora da guarda e preserva o TXT anterior. A guarda da exportada 09/2026 protege o gravado. Autorização para suprimir a saída pelo vencimento da seleção [nao verificado]. `app/ponto/registro_batida.py:228`, `app/ponto/services/fechamento.py:871`, `app/ponto/services/fechamento.py:1420`, `app/ponto/services/fechamento.py:2006`, `app/folha/export.py:823`, `app/docs/LEIS.md:117`, `app/docs/LEIS.md:155`, `app/docs/LEIS.md:156`, `app/ponto/services/fechamento.py:39`.
- **Contra o pai**, os 12 arquivos conferem com o anexo. Zero juiz ou escritor novo, `except` genérico acrescentado, arquivo de teste removido ou marca `skip`/`xfail` acrescentada. `motor_calculo_v2.py` e os caminhos de exportada ficaram fora do diff da c12. Há duas mudanças de expectativa: PK da concorrente → PK julgada e teto exato de consultas cruas **2 → 1** em cada API. O fallback para `None` já existia, mas ganhou alcance com o filtro de turnos recentes. No diff acumulado, o passivo consulta a competência do dia canônico e pode chamar a regeneração em exportada. O teste K6 prova validação sem reabrir a disputa e uma batida nova em memória. `diff_c12.patch:1`, `diff_stat_obra.txt:11`, `app/api/tests/test_dia_batida_c1.py:80`, `app/ponto/tests/test_dedup_retratada_c2.py:283`, `app/ponto/tests/test_tripwire_bocais_apuracao.py:20`, `app/ponto/views.py:1630`, `app/chamados/services/passivo_validado.py:369`, `app/chamados/services/passivo_validado.py:529`, `app/chamados/tests/test_fio_k6_sem_banco.py:89`.

## LEI-AKITA e inteira

**Single Source of Truth** descreve as três recusas: a resposta vem da decisão já tomada pelo escritor. Na justificativa, `turnos_do_colab` é a fonte da geometria, mas o formulário perde a identidade da opção e o POST pode perder o vínculo pelo relógio. O padrão declarado no anexo se realiza parcialmente nesse fluxo. Texto literal da mensagem do commit [nao verificado]. `app/docs/LEIS.md:144`, `app/ponto/registro_batida.py:158`, `app/api/views.py:675`, `app/api/views_core.py:664`, `app/ponto/services/triagem_batida.py:710`, `app/ponto/views.py:1615`, `app/templates/ponto/justificativa_form.html:29`.

Rodei **132 testes sem banco**, todos verdes. Reproduzi o vermelho da Fatia 2 no pai e na c12 no mesmo assert, antes da leitura do template. Os 19.809 testes e os 43 `expected failures` são do resultado fornecido. Inteira independente, execução local dos dois módulos ORM e reprodução no `main` do mesmo dia [nao verificado]. `app/ponto/tests/test_tela_gestao_he_fatia2_lote_limite.py:254`, `app/ponto/tests/test_bater_colisao_oposto.py:38`, `app/ponto/tests/test_turnos_abertos_nucleo.py:64`.

**REPROVA** — `app/ponto/views.py:1630`.

## 07/12 13:21 · sessao f7ef0a3ef8c9 · ATELA-PERGUNTA-PROPRIA-SEM-PAR · construtor · origem=Code

Incluí `julgar_celula` em `B2_menos_B1`. As duas suítes passaram, com 48 testes sem banco. Os três mutantes em memória falharam nas asserções esperadas. [Alteração](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-193658/app/core/tests/test_medida_turno_do_par.py:452) · [Relato e REDs](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-193658/app/r.md:1) [nao verificado]

A suíte completa da pista3 e `Fatia2RegistroTest` ficaram fora da execução local. [Escopo da verificação](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-193658/app/r.md:13) [nao verificado]

## 07/12 13:18 · sessao 4f574f866dcb · PAR-PELO-TURNO · verificador · origem=Code

RESUMO: bloqueia 4 | proximo: ajustar o Comercial ao aval literal, retirar a reclassificação de C9 no calculador e repetir os mutantes | onde: app/ponto/motor_calculo_v2.py:3576

**REPROVA.** `app/ponto/motor_calculo_v2.py:3512`, `app/ponto/turnos.py:182`, `app/ponto/calculador/alimentacao.py:617`, `app/ponto/tests/test_motor_he_c9.py:77`

1. **Escopo literal — bloqueia.** A guarda de `:3576` está em `MotorComercial.calcular_periodo`. `calcular_mes` começa em `:3616`. Os dois hunks mensais usam o carimbo C9 existente, mas o filtro de `trab_por_dia` também muda o banco semanal. Em memória, com vínculo 5×2 e um par C9 de 840 min, o saldo passou de **−0,8 h para −8,8 h**, com os mesmos 840 min trabalhados. As linhas protegidas `:2691` e `:1935–1947` ficaram byte a byte iguais à base c7 reconstruída pelos hunks. O diff acumulado desde `main` inclui os cinco sítios anteriores. `app/ponto/motor_calculo_v2.py:578`, `app/ponto/motor_calculo_v2.py:736`, `app/ponto/motor_calculo_v2.py:1935`, `app/ponto/motor_calculo_v2.py:2691`, `app/ponto/motor_calculo_v2.py:3130`, `app/ponto/motor_calculo_v2.py:3383`, `app/ponto/motor_calculo_v2.py:3465`, `app/ponto/motor_calculo_v2.py:3576`, `app/ponto/motor_calculo_v2.py:3616`, `app/ponto/motor_calculo_v2.py:3640`, `app/ponto/motor_calculo_v2.py:3657`, `app/ponto/motor_calculo_v2.py:3750`

2. **Predicado e importação — bloqueia.** O hunk chama a mesma `_c9_do_par`, sem copiar seu corpo e sem import direto do motor no hunk. A chamada introduz dependência indireta de `localizar` e `MotorBase._cadastro_nao_descreve`, importados do motor dentro de `_c9_do_par`. Os cinco sítios anteriores consomem o carimbo do fecho por `_pares_c9`. O pacote do calculador também já tinha imports diretos em `regras.py`. `app/ponto/calculador/alimentacao.py:604`, `app/ponto/calculador/alimentacao.py:618`, `app/ponto/turnos.py:177`, `app/ponto/turnos.py:182`, `app/ponto/turnos.py:194`, `app/ponto/motor_calculo_v2.py:580`, `app/ponto/calculador/regras.py:35`

3. **Derivação e fallback — bloqueia.** O dia vem de `dia_da_jornada`. A porta recalcula a duração, reaplica teto e envelope, decide por contenção de horários quais segmentos excluir, invoca o núcleo para somar trabalho e pausas de novo e combina duas respostas de `do_dia`. Isso excede o predicado autorizado. Sem célula ou teto válido, segue a conta integral. Repeti o caso de 945 min do RED sem passar `celulas` ao calculador, com o C9 já reconhecido pelo motor. O motor manteve **0 HE** e o calculador voltou a lançar **120 min de HE50 e 345 min de HE100**. `CLAUDE.md:14`, `app/ponto/calculador/alimentacao.py:606`, `app/ponto/calculador/alimentacao.py:617`, `app/ponto/calculador/alimentacao.py:624`, `app/ponto/calculador/alimentacao.py:635`, `app/ponto/calculador/alimentacao.py:642`, `app/ponto/turnos.py:85`, `app/ponto/tests/test_motor_he_c9.py:104`

4. **REDs e contraprovas — bloqueia.** Em memória, com substitutos de Django e cadastro, os três REDs ficaram verdes no c8 e vermelhos no c7. Os três mutantes do relato falharam por asserção de HE. Repor C9 na soma produziu **120/300 min** de HE50/HE100 no par regular. Repor C9 na lista da dobra devolveu **780 min** de HE100 de feriado ao C9. Repor a base integral no calculador devolveu **120/345 min** de HE50/HE100. Um quarto mutante, retirando só a guarda de `:3576`, passou nos **sete** testes C9. `app/ponto/motor_calculo_v2.py:3576`, `app/ponto/motor_calculo_v2.py:3640`, `app/ponto/motor_calculo_v2.py:3657`, `app/ponto/calculador/alimentacao.py:642`, `app/ponto/tests/test_motor_he_c9.py:77`, `app/ponto/tests/test_motor_he_c9.py:98`, `app/ponto/tests/test_motor_he_c9.py:99`, `app/ponto/tests/test_motor_he_c9.py:123`

   Nos controles em memória, motor e calculador conservaram a HE do c7 no dia sem C9, no par de **779 min** para teto de **780 min**, no feriado exatamente no teto e na virada **30/11 → 01/12** abaixo do teto. Com C9 acima do teto, na mesma virada a HE50/HE100 caiu de **120/345 para 0/0**. No feriado com C9, a dobra caiu de **780 para 0 min** e o par regular do teste misto manteve **60 min** de dobra. `app/ponto/turnos.py:179`, `app/ponto/turnos.py:317`, `app/ponto/motor_calculo_v2.py:2722`, `app/ponto/motor_calculo_v2.py:3657`, `app/ponto/calculador/alimentacao.py:614`, `app/ponto/tests/test_motor_he_c9.py:84`, `app/ponto/tests/test_motor_he_c9.py:98`

5. **Classe 19 — nove falhas idênticas.** Comparei subteste e traceback entre o c8 e o c7 reconstruído. Foram **9 falhas e 0 erros** em cada lado. Nos três cenários, **1.080 min trabalhados e 180 noturnos** passaram. Repetiram-se **300 min de HE automática sobre base de 1.080 min** e a lista vazia de Gestão nos estados `sem_decisao` e `nao`. `app/ponto/tests/test_noturno_v4_janela_dia_do_turno.py:470`, `app/ponto/tests/test_noturno_v4_janela_dia_do_turno.py:493`, `app/ponto/tests/test_noturno_v4_janela_dia_do_turno.py:498`, `app/ponto/tests/test_noturno_v4_janela_dia_do_turno.py:509`

Os blobs do motor e do calculador bateram com os anexos na cópia e após a inversão dos hunks. O SHA do commit, a suíte com Django real e os efeitos em produção ficam [nao verificado]. `app/ponto/motor_calculo_v2.py:3576`, `app/ponto/calculador/alimentacao.py:600`

## 07/12 13:15 · sessao db8f938b6653 · FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO · construtor · origem=Code

Atualizei apenas a entrada de `test_e4b_c4v7_memoria` de `72` para `77`, com o comentário sobre os cinco asserts da Pauta DP. [test_e4c_f5_duble_conforme.py:34](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/chamados/tests/test_e4c_f5_duble_conforme.py:34)

- **RED:** o método original do selo reproduziu `77 != 72` na base. Com a correção, os seis testes do selo passaram em `unittest`, com o contrato extraído do modelo por AST. A execução direta no Django ficou [nao verificado] por falta de `django.test`. [app/r.md:7](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/r.md:7) [nao verificado]
- **Mutante:** retirei em memória apenas `self.assertNotIn('pautas:64', delta)`, que exclui a pauta de `col70`. O selo falhou com `76 != 77`. [app/r.md:9](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/r.md:9)
- **Sem banco:** 38 testes da obra passaram. No recorte ampliado, 134 de 135 passaram e um parou na importação de `django.db`. `inteira_c6` e `Fatia2RegistroTest` ficam [nao verificado]. [app/r.md:11](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/r.md:11) [nao verificado]

A proposta de commit está em `app/r.md`, com `RESUMO` na primeira linha e o censo na linha `LEI-AKITA`. [app/r.md:1](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/r.md:1)

## 07/12 13:15 · sessao f26fa9b08bbb · ATELA-PERGUNTA-PROPRIA-SEM-PAR · leitura · origem=Code

RESUMO: vermelho | bloqueia 1 | proximo: registrar julgar_celula em B2_menos_B1 no c15 | onde: app/core/tests/test_medida_turno_do_par.py:452

**1. A falha nasce no diff da obra.** O hunk troca `hoje = _tz.localdate()` por `hoje = _tz.localdate(agora)`. O detector B2 registra `localdate` com argumento. B1 exige também uma marca lexical de entrada, saída ou instante, e `agora` fica fora desse conjunto. Na cópia, `julgar_celula` entrou só em B2, pela linha 2375. Reverti apenas essa linha em memória e a asserção passou com o `CLASSIFICAR` original. A execução da árvore inteira de `e0455b932` no main fica [nao verificado]. `app/ponto/services/cartorio.py:2207` (base, no diff fornecido), `app/ponto/services/cartorio.py:2374–2375`, `app/core/medida_turno_do_par.py:28–30,131–156,217–226`, `app/core/tests/test_medida_turno_do_par.py:653–660`.

**2. Mudou a publicação informativa.** O esperado em `B2_menos_B1` era **118 funções**, pela lista `CLASSIFICAR`. O censo da cópia obteve **119** (`187 B2 − 68 B1`), com `ponto/services/cartorio.py::julgar_celula` como único acréscimo. `A2_menos_A1` ficou **9 × 9**. Os contadores protegidos ficaram **9 × 9 pareadores** e **71 × 71 derivações de dia**. Identidades, ocorrências e composição também passaram. A mudança de origem é correta para o relógio da borda: `hoje` vem do mesmo `agora` usado para decidir se o turno terminou. `app/core/tests/test_medida_turno_do_par.py:126–127,346–472,529,555–587,653–660`, `app/core/medida_turno_do_par.py:425–441`, `app/ponto/services/cartorio.py:2374–2375,2420–2425`.

**3. Cura no c15.** Inserir `'ponto/services/cartorio.py::julgar_celula'` em `CLASSIFICAR['B2_menos_B1']`, imediatamente antes de `cxr_na_lista.py::medir`. Preservar a conversão na borda, a igualdade exata e todos os casos. Simulei essa inclusão em memória e os quatro testes focados passaram. O mutante documentado `MUTANTE=classificar` voltou a produzir RED na igualdade. Na origem, o mutante que restaura `_tz.localdate()` sem argumento fez falhar os dois testes da borda: com `agora` fornecido, consultou um dia futuro e, sem `agora`, deixou de passar à conversão o instante que tinha acabado de ler. Os dois testes passaram com o código c14. `CLAUDE.md:11–13`, `app/core/tests/test_medida_turno_do_par.py:56–57,99,452,653–660`, `app/ponto/services/cartorio.py:2374–2375`, `app/ponto/tests/test_cartorio_c13_sem_banco.py:47–67`.

## 07/12 13:13 · sessao 85a719b3ed97 · INTERVALO-PRE-ASSINALADO-CONTRATO · verificador · origem=Code

RESUMO: vermelho | bloqueia 5 | proximo: preservar o pino B-I28, corrigir a apuração e o leitor do oráculo, e fechar a prova do B3 | onde: app/ponto/tests/test_o280_bateria_da_lei.py:5228

**REPROVA.** O c8 corrige o noturno da pausa fixa na origem e resolve os casos de pausa zero e por duração apontados no c5p para os pares testados. Cinco itens ainda seguram o B3. `app/ponto/motor_calculo_v2.py:2122`, `app/ponto/motor_calculo_v2.py:3167`, `app/ponto/motor_calculo_v2.py:3630`, `app/ponto/tests/test_he_intra_dobrada.py:123`

### Bloqueios

1. **B-I28 fica verde com os 11 minutos ainda na base.** O `expectedFailure` que saiu foi o de `test_v3_B_I28_PINADO_o_minuto_fora_do_marco_nao_gera_HE`. O método e a asserção `he50 == 0` continuam na suíte. A retirada do decorador explica a queda de 43 para 42 no diff fornecido. Pelo placar informado, o teste agora conta como aprovação comum. Retirada como prova de cura: **ilegítima**. A própria O280 exige que o segundo par continue inteiro e que a ocorrência de cadastro × realidade mantenha os deltas `−688/1397`. A sonda da função de excesso devolveu HE50 zero com `720 − 60 + 11 = 671`, e HE50 de 11 com a mesma base sem a pausa de 60. O zero atual é efeito da pré-assinalação sobre o primeiro par. A âncora que o pino cobrava continua aberta. `app/ponto/tests/test_o280_bateria_da_lei.py:5146`, `app/ponto/tests/test_o280_bateria_da_lei.py:5188`, `app/ponto/tests/test_o280_bateria_da_lei.py:5214`, `app/ponto/tests/test_o280_bateria_da_lei.py:5228`, `app/ponto/calculador/periodo.py:410`, `app/ponto/calculador/periodo.py:847`

2. **O oráculo refaz a conta e diverge do motor.** Com pausa de 75 min por duração, o motor carimba `intra_descontada=75` e janelas vazias. `segmentos_do_motor` recompõe o par inteiro pela geometria e registra a divergência. A sonda em memória, nos dois motores, deu **645 trabalhados e 0 de intra** no motor, contra **720 trabalhados e 75 de intra** no oráculo. Com pausa declarada zero, motor e oráculo deram 720 trabalhados, mas a intra saiu **0 contra 60**. O fechamento usa esse caminho para lavrar `DiaPago` na versão `oraculo`. `app/ponto/motor_calculo_v2.py:2138`, `app/ponto/calculador/alimentacao.py:145`, `app/ponto/calculador/alimentacao.py:166`, `app/ponto/calculador/alimentacao.py:518`, `app/ponto/calculador/regras.py:856`, `app/ponto/services/fechamento.py:1472`

3. **O limiar da indenização também barra a dedução contratual.** No 12x36, a chamada à pré-assinalação exige par efetivo acima de 360 min. Na sonda com par efetivo 07:00–13:00, pausa fixa 10:00–10:30 e flag `False`, o 12x36 devolveu **360 trabalhados e zero de desconto**. O comercial devolveu **330 trabalhados e 30 de desconto**. A janela cadastrada cabe inteira no par e a L-032 manda deduzi-la. O comercial tem a mesma dependência do limiar de 240 min. `app/docs/LEIS.md:80`, `app/ponto/motor_calculo_v2.py:3120`, `app/ponto/motor_calculo_v2.py:3137`, `app/ponto/motor_calculo_v2.py:3590`

4. **LEI-AKITA do commit, item 3 do c5p, [nao verificado].** A linha anexada em `c8_r.md` preenche `origem`. A exigência é o corpo do commit, com autoridade em `testemunha` e teste identificado em `RED`. A cópia veio sem metadados Git. Os blobs dos dois arquivos de produção e dos quatro arquivos centrais de teste conferem com o lado novo do diff, mas a associação ao SHA da árvore e o corpo de `d480260f5` ficam [nao verificado]. `CLAUDE.md:58`, `app/ponto/motor_calculo_v2.py:2083`, `app/ponto/tests/test_he_intra_dobrada.py:212`

5. **Dinheiro, item 4 do c5p, [nao verificado].** O material fornecido deixa pendentes o antes/depois da competência 11 para **243** e **25** nesta árvore e a reversão identificada por SHA. A cópia documenta rodadas anteriores. A sonda em memória confirma a divergência de código, e a quantificação em produção fica [nao verificado]. `app/docs/RELATO.md:1477`, `app/docs/RELATO.md:1503`, `app/docs/PROMPTS.md:3419`, `app/folha/export.py:461`

### Laudo c5p e alcance dos hunks

| Verificação | Resultado na cópia |
|---|---|
| **c5p 1 — noturno fixo** | **Curado na origem.** Para 19:00–07:00 com pausa 01:00–02:00, a escrita usa o mesmo carimbo lido pelo split de HE e pela releitura. A sonda deu **360 min** em ambos os motores e **420** ao reverter cada escritor. `app/ponto/motor_calculo_v2.py:1140`, `app/ponto/motor_calculo_v2.py:3167`, `app/ponto/motor_calculo_v2.py:3630`, `app/ponto/calculador/periodo.py:776` |
| **c5p 2 — flag `False`** | **Curado para os casos apontados no motor.** Duas bordas julgadas, dia de trabalho e DNA sem pausa dão desconto e intra zero. Modo duração com ou sem célula desconta a duração cadastrada. A pausa batida continua pela geometria julgada, com controles de pausa completa, curta e abaixo do piso. A cobertura restante é delimitada pelos bloqueios 2 e 3. `app/ponto/motor_calculo_v2.py:2090`, `app/ponto/motor_calculo_v2.py:2116`, `app/ponto/motor_calculo_v2.py:2138`, `app/ponto/tests/test_he_intra_dobrada.py:78`, `app/ponto/tests/test_he_intra_dobrada.py:139` |
| **Feriado e virada** | A dobra consome a base líquida gravada. O feriado regular com pausa zero exige **540 em dobra e 0 de intra**. A competência segue o dia da jornada. Os selos de virada exercitam `True` e pausa zero. Uma pausa fixa positiva, `False`, passando pela virada completa fica [nao verificado]. `app/ponto/motor_calculo_v2.py:1999`, `app/ponto/motor_calculo_v2.py:2773`, `app/ponto/tests/test_feriado_sem_limite_do_suprimido.py:327`, `app/ponto/tests/test_o287_leg2_absurdos_do_esmeril.py:253`, `app/ponto/tests/test_ramo2_heranca_vao.py:680` |
| **C9 e trechos protegidos** | Os trechos `1935–1947` e `2691` ficam fora dos hunks do motor fornecidos. No C9, a saída além do teto segue órfã e a entrada segue aberta. A pré-assinalação exige saída julgada coincidente. O selo existente cobra a separação do par. Um RED desta obra cobrando **HE zero no vão C9** de ponta a ponta fica [nao verificado]. `app/ponto/motor_calculo_v2.py:1935`, `app/ponto/motor_calculo_v2.py:2691`, `app/ponto/motor_calculo_v2.py:2099`, `app/ponto/turnos.py:1453`, `app/ponto/tests/test_h_portao_teto_do_dia.py:32` |

O novo campo distingue **desconto zero decidido** de **seguir a apuração anterior**. O helper reutiliza os turnos julgados, a seleção de vínculo e os leitores de marcos e pausas. Sem `dia_jornada`, o novo helper chama `_dia_do_turno_do_par`, cujo caminho sem mapa retorna a data civil. No mensal, o chamador passa o dia já resolvido. A soma da releitura usa os campos do período para L-093 e o leitor da base gravada para HE. `app/ponto/motor_calculo_v2.py:264`, `app/ponto/motor_calculo_v2.py:1049`, `app/ponto/motor_calculo_v2.py:2092`, `app/ponto/motor_calculo_v2.py:2802`, `app/ponto/calculador/periodo.py:748`, `app/ponto/calculador/periodo.py:809`, `app/ponto/calculador/periodo.py:845`

### Censo dos leitores

- **Consomem os valores apurados:** fechamento, `DiaPago` do motor, exportação/TXT, espelho, PDF e app. A porta de exportação também lê a base de HE gravada. `app/ponto/services/fechamento.py:1187`, `app/ponto/services/fechamento.py:1243`, `app/ponto/services/dia_pago.py:202`, `app/folha/porta_export.py:351`, `app/folha/export.py:461`, `app/ponto/services/espelho.py:98`, `app/relatorios/pdf_espelho.py:174`, `app/api/views.py:1427`
- **Recompõem valores:** `reler` preserva trabalhado, desconto e intra do período pré-assinalado, e usa o carimbo na conta noturna. Já `segmentos_do_motor → rubricas_por_dia → do_dia` recompõe trabalho, pausa e intra, com a divergência do bloqueio 2. Para a duração, o motor lê DNA e campo do template diretamente, enquanto o juiz da ata usa `intervalo_cadastrado`, que prioriza uma janela positiva. Isso deixa duas leituras possíveis quando o DNA congelou duração e o template vivo ganhou janela. `app/ponto/calculador/periodo.py:748`, `app/ponto/calculador/periodo.py:776`, `app/ponto/calculador/alimentacao.py:145`, `app/ponto/calculador/alimentacao.py:600`, `app/ponto/motor_calculo_v2.py:2138`, `app/ponto/juiz_batida.py:142`, `app/ponto/juiz_batida.py:379`

### Testes e mutantes [nao verificado]

- **O280.** As nove expectativas da volta c8 foram preservadas pela fixture de pausa zero. Isso mantém o teste de 24 h do O276, o teto da L-093 e a fronteira HE **10 → 0, 11 → 11**. O diff inteiro troca literais em A7, A9, A15, E2 e E5. A dedução de 60 e o teto explicam a aritmética, e as trocas continuam sujeitas ao veto literal sobre os esperados. No B-I28, a troca de **HE50 11 → 0** muda o cenário que discriminava a origem. `app/ponto/tests/test_o280_bateria_da_lei.py:1259`, `app/ponto/tests/test_o280_bateria_da_lei.py:2372`, `app/ponto/tests/test_o280_bateria_da_lei.py:2418`, `app/ponto/tests/test_o280_bateria_da_lei.py:2568`, `app/ponto/tests/test_o280_bateria_da_lei.py:4338`, `app/ponto/tests/test_o280_bateria_da_lei.py:5707`, `app/ponto/tests/test_o280_bateria_da_lei.py:5839`, `app/ponto/tests/test_o280_bateria_da_lei.py:5869`, `app/ponto/tests/test_o280_bateria_da_lei.py:5223`
- **Força dos asserts.** O app reforça o selo com resultado fixo de 11,0 h e foto de 10,0 h. O controle S6 passa a cobrar quatro rubricas por igualdade exata. O G03 ganha um valor absoluto para o noturno do substituto e perde a comparação com o controle, deixando o noturno da folga de controle sem aquela asserção. O selo E3 comprova uma leitura da flag por AST. A origem do vínculo é cobrada pelo RED com a flag oposta na instância do motor. `app/api/tests/test_espelho_app_fonte_e_geometria.py:91`, `app/ponto/tests/test_s6_intermitente_feriado.py:168`, `app/ponto/tests/test_o10b_editar_dia_troca.py:175`, `app/ponto/tests/test_o10b_editar_dia_troca.py:187`, `app/ponto/tests/test_e3_metade_intervalo_cadastrado.py:159`, `app/ponto/tests/test_he_intra_dobrada.py:93`
- **Mutantes exercitados em memória.** Sem a decisão de pré-assinalação, caíram **8 subtestes** de `test_RED_releitura_preserva_a_pre_assinalacao_sem_janela` e **2** de `test_RED_L031_o_desconto_na_base_da_HE_respeita_o_marco`. Ignorar o marcador na releitura derrubou os mesmos **8**. Usar o desconto integral na base ou carimbar só a pausa batida derrubou o teste do marco nos dois motores. Reverter cada chamada do escritor noturno dá **420** e viola o assert de **360**. O teste de duração com e sem célula cobra a leitura do cadastro. Os hunks só de comentário têm a cobertura dos testes de comportamento correspondentes. `app/ponto/tests/test_he_intra_dobrada.py:139`, `app/ponto/tests/test_he_intra_dobrada.py:212`, `app/ponto/tests/test_he_intra_dobrada.py:261`, `app/ponto/tests/test_noturno_desconta_intervalo.py:94`
- **Mutantes específicos do c8.** O relato anexado registra os nove REDs ao trocar `_dia_sem_pausa` por `dia_de`, e um B023 por captura tardia ao reverter cada lambda. As fronteiras de tolerância continuam com asserts de 0 e 11, e O276 continua com as bordas iguais. A execução nativa independente desses mutantes fica [nao verificado]. `app/ponto/tests/test_o280_bateria_da_lei.py:1259`, `app/ponto/tests/test_o280_bateria_da_lei.py:4338`, `app/ponto/tests/test_o280_bateria_da_lei.py:5707`, `app/ponto/tests/test_he_intra_dobrada.py:233`, `app/ponto/tests/test_he_intra_dobrada.py:249`, `app/core/tests/test_contract_esmeril.py:22`

**Suíte informada:** o job `1207124618_9ab0c1c0` rodou 19.781 testes, com uma falha e 42 falhas esperadas, conforme o dado fornecido. A falha de `Fatia2RegistroTest` coincide com o teste e o assert registrados para o main. O aval aceita a diferença no nome ausente no `RELATO`. A execução independente da suíte fica [nao verificado]. `app/docs/RELATO.md:788`, `app/docs/PROMPTS.md:3616`, `app/ponto/tests/test_tela_gestao_he_fatia2_lote_limite.py:257`

## 07/12 13:13 · sessao 1b29aa6d3731 · PAR-PELO-TURNO · construtor · origem=Code

A cura C9 está na cópia. Os sete testes C9 passaram no ensaio local. O Comercial preservou os **840 min na conferência simulada da Gestão**, com **zero HE automática** em dia comum e feriado. Seis cenários sem C9 tiveram HE idêntica à base. [Testes C9](/home/ronald/wt-codex-par-pelo-turno-104635/app/ponto/tests/test_motor_he_c9.py:68) · [Resultados](/home/ronald/wt-codex-par-pelo-turno-104635/app/r.md:44) [nao verificado]

Cada mutante isolado falhou por asserção:

- **Soma diária do Comercial.** Recolocar o C9 na soma lançou 120 min de HE50 e 300 min de HE100 no par regular. [Saída](/home/ronald/wt-codex-par-pelo-turno-104635/app/r.md:115)
- **Lista da dobra.** Recolocar o C9 na lista lançou 780 min de HE100 de feriado no próprio C9. [Saída](/home/ronald/wt-codex-par-pelo-turno-104635/app/r.md:141)
- **Base do calculador.** Restaurar a base integral lançou 120 min de HE50 e 345 min de HE100. [Saída](/home/ronald/wt-codex-par-pelo-turno-104635/app/r.md:167)

A **classe 19** repetiu as nove falhas de subteste da base, incluindo feriado e virada do mês. A suíte Django e as certificações Code e opus ficam [nao verificado]. [Classe 19](/home/ronald/wt-codex-par-pelo-turno-104635/app/r.md:191) · [Método do ensaio](/home/ronald/wt-codex-par-pelo-turno-104635/app/r.md:30) [nao verificado]

O Git ficou em leitura pela proibição expressa do brief. O diff, as saídas e o corpo do commit pendente estão no [r.md](/home/ronald/wt-codex-par-pelo-turno-104635/app/r.md:1). [nao verificado]

## 07/12 13:09 · sessao c373bfe6209c · FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: construtor_c6 atualizar ASSERTS_MAIN de 72 para 77 | onde: app/chamados/tests/test_e4c_f5_duble_conforme.py:34

### 1. O selo e a origem do 72

O selo compara o dublê com o modelo real pelo conjunto e pela ordem dos campos de `LeituraComposta`, pela assinatura de `DecisaoPergunta.composta` e pelo valor de sete atos. Os mutantes exercitam campo ausente, assinatura alterada e valor de ato divergente. A outra metade do selo compara, por módulo migrado, a contagem estática de `assert` e chamadas `self.assert*`. A igualdade detecta acréscimos e perdas na contagem. O próprio selo testa a perda de um assert. `app/chamados/tests/test_e4c_f5_duble_conforme.py:40`, `app/chamados/tests/test_e4c_f5_duble_conforme.py:51`, `app/chamados/tests/test_e4c_f5_duble_conforme.py:66`, `app/chamados/tests/test_e4c_f5_duble_conforme.py:88`

O **72 é um literal** em `ASSERTS_MAIN`. O comentário identifica `eb1e49c1e` como a referência histórica do censo. Em execução, o teste lê os arquivos da cópia e compara com a tabela fixa. O RELATO registra o 72 para esse módulo na RAZAO-DA-SOBRA c36. A contagem direta no commit histórico ficou [nao verificado]. `app/chamados/tests/test_e4c_f5_duble_conforme.py:14`, `app/chamados/tests/test_e4c_f5_duble_conforme.py:34`, `app/chamados/tests/test_e4c_f5_duble_conforme.py:88`, `app/docs/RELATO.md:331`

A cura é **atualizar `ASSERTS_MAIN` para 77, documentar o `+5` e manter os asserts no teste da cerca E4B**. O contador do próprio selo mediu `77`, dos quais cinco pertencem ao novo caso da Pauta DP. O mesmo censo deu `72` ao omitir esse caso em memória. Os demais módulos bateram. A origem do vermelho é a entrada desatualizada da tabela. O selo cita o `MAIN` histórico, sem citar uma lei nominal. O precedente documentado para esse mesmo selo aplica a **LEI-AKITA 6**, que manda corrigir o defeito provado no caminho, e atualiza o literal com o aumento motivado. `app/chamados/tests/test_e4b_c4v7_memoria.py:515`, `app/chamados/tests/test_e4c_f5_duble_conforme.py:14`, `app/chamados/tests/test_e4c_f5_duble_conforme.py:34`, `CLAUDE.md:24`, `app/docs/RELATO.md:6834`, `app/docs/RELATO.md:7356`

### 2. Novembro exportado, fora da guarda

A troca para `resolvido` é coerente. O caso simula **col7, empresa 2, 11/2026 entregue e sem guarda**. O `True` alimenta o mock de `competencia_entregue`. A guarda do fixture fica vazia nesse caso, e a tabela real da cópia contém apenas `(9, 2026)`. O `UPDATE` do teste é simulado. `app/chamados/tests/test_e4b_c4v7_memoria.py:192`, `app/chamados/tests/test_e4b_c4v7_memoria.py:205`, `app/chamados/tests/test_e4b_c4v7_memoria.py:248`, `app/chamados/tests/test_e4b_classe_e_memoria.py:283`, `app/chamados/tests/test_e4b_classe_e_memoria.py:615`, `app/chamados/tests/test_e4b_classe_e_memoria.py:643`, `app/ponto/services/fechamento.py:39`

A L-113 permite o recálculo da exportada fora da guarda. A cerca E4B consome o efeito no ato, e `lavrar_efeito_mensal_no_ato` valida colaborador e competência antes de chamar o escritor com `motivo_exportada='efeito mensal E4B'` e devolver eventual veto. Se os valores mudarem, o escritor publica a Pauta DP com antes e depois. Na exportada **guardada**, o escritor genérico barra a gravação antes de chegar ao mensal ou ao `DiaPago`. O motivo alimenta a trilha. A `REGEN-EM-EXPORTADA` é uma porta separada de retificação e o efeito E4B chama diretamente o escritor genérico. `app/docs/LEIS.md:125`, `app/docs/LEIS.md:155`, `app/docs/LEIS.md:156`, `app/chamados/services/foto_e4b.py:77`, `app/ponto/services/fechamento.py:2294`, `app/ponto/services/fechamento.py:735`, `app/ponto/services/fechamento.py:613`, `app/ponto/services/fechamento.py:1521`, `app/ponto/services/fechamento.py:828`, `app/ponto/portas/regen_exportada.py:2`

### 3. Tarefa para o construtor_c6

1. Alterar só a entrada de `test_e4b_c4v7_memoria` para `77`, com comentário sobre os cinco asserts da Pauta DP. Preservar o contador e os mutantes do selo. Em memória, reproduzi `77 != 72`, passei o censo com `77` e confirmei que retirar o assert que exclui `col70` dá `76 != 77`. `app/chamados/tests/test_e4c_f5_duble_conforme.py:34`, `app/chamados/tests/test_e4c_f5_duble_conforme.py:88`, `app/chamados/tests/test_e4b_c4v7_memoria.py:522`
2. Rodar o selo e a inteira da c6 com os controles existentes. Novembro entregue resolve com motivo e escopo corretos. Outro colaborador, outra competência e falha do escritor exercitam a recusa. A foto inclui as pautas do col7, exclui a do col70 e recusa o contador fora da competência. Setembro entregue veta o `apply`, inclusive na revalidação, e o controle ORM exige foto integral idêntica de `FechamentoMensal` e `DiaPago`. `app/chamados/tests/test_e4b_c4v7_memoria.py:223`, `app/chamados/tests/test_e4b_c4v7_memoria.py:515`, `app/chamados/tests/test_e4b_c4v7_memoria.py:137`, `app/chamados/tests/test_e4b_c4v7_memoria.py:369`, `app/ponto/tests/test_folha_online_defasagem.py:114`, `app/ponto/tests/test_folha_online_defasagem.py:395`

Rodei **38 testes sem banco** na cópia, todos verdes. A inteira da c6, o impacto em produção e a reprodução independente de `Fatia2RegistroTest` na base ficam [nao verificado]. `app/chamados/tests/test_e4b_c4v7_memoria.py:57`, `app/ponto/tests/test_folha_online_defasagem_c3_sem_banco.py:11`, `app/ponto/tests/test_folha_online_defasagem_c5_sem_banco.py:24`, `app/ponto/tests/test_tela_gestao_he_fatia2_lote_limite.py:254`

## 07/12 13:08 · sessao 069e77d1a931 · ORACULO-E6-43-DEFEITOS · construtor · origem=Code

Corrigi a origem da geometria do E6. A apuração entrega as bordas que `periodos_do_dia` julgou no mesmo lote e corte. O E6 soma **502 min** uma vez e conserva as três marcas na evidência. Com `hf=17:00`, o caso continua em **262 min**. [turnos.py](/home/ronald/wt-codex-oraculo-e6-43-defeitos-190242/app/ponto/turnos.py:1926) · [test_e6_quatro_regras_do_oraculo.py](/home/ronald/wt-codex-oraculo-e6-43-defeitos-190242/app/ponto/tests/test_e6_quatro_regras_do_oraculo.py:91)

**RED-CERTO.** Os dois testes novos falharam na base com 240 contra 480 min. O mutante que bloqueia a publicação na guarda do miolo reproduziu as duas falhas. O mutante que mantém os fragmentos na soma elevou o caso original a 764 min. [r.md](/home/ronald/wt-codex-oraculo-e6-43-defeitos-190242/app/r.md:7) [nao verificado]

Passaram **15 testes comportamentais isolados**, incluindo os controles solicitados, e **61 testes estruturais**. A suíte nativa e a inteira ficam [nao verificado] por falta de Django no ambiente. O commit ficou pendente porque os metadados Git estão em somente leitura. O corpo LEI-AKITA está no relatório. [r.md](/home/ronald/wt-codex-oraculo-e6-43-defeitos-190242/app/r.md:17) [nao verificado]

## 07/12 13:00 · sessao 2086e668c249 · ORACULO-E6-43-DEFEITOS · leitura · origem=Code

RESUMO: vermelho 1 | proximo: levar ao E6 a borda exata julgada pela célula e repetir o caso 502/262 | onde: app/ponto/turnos.py:1842

**1. A regressão é da c10.** Na c9, `InsumosDoDono.oraculo` entregava batidas e cadastro a `_medir_batidas_com_cadastro`. Essa rotina mantinha a última `E` na sequência quando seu minuto coincidia com `hf` e fechava o trecho pela condição `ultima == hf`. Na c10, esse caminho saiu. O E6 passou a somar os turnos de `apuracao.turnos`, usando a saída já pareada. O 502 na c9 é derivado do diff. O resultado executado da c9 está [nao verificado]. A c10b registrou `262 != 502`. (`diff_volta.patch`, hunks de `app/ponto/calculador/nucleo.py:28` e `app/ponto/management/commands/e6_oraculo.py:165` na c9; `app/ponto/management/commands/e6_oraculo.py:161`, `app/ponto/calculador/nucleo.py:125`, `falha.txt:19`.)

Na cópia, `periodos_do_dia` lê `hf` como saída às 21h, mesmo com `tipo_real='E'`. O papel se perde depois, em `papel_por_minuto_da_ata`: 17h fica em `_resto`, a 240 minutos da luz mais próxima, e é uma única marca interior sem luz de intervalo. O `continue` em `:1842` deixa o dia inteiro sem papel publicado. O pareador então fecha `12:38 E → 17:00 S` e abre outro turno às 21h. `_borda_posicional` exige pelo menos quatro marcas, e `_fim_fechado` só entrega a saída das 17h para a soma. (`app/ponto/juiz_batida.py:295`, `app/ponto/juiz_batida.py:313`, `app/escala/orfa_classe.py:16`, `app/ponto/turnos.py:1811`, `app/ponto/turnos.py:1837`, `app/ponto/turnos.py:1449`, `app/ponto/turnos.py:1484`, `app/ponto/turnos.py:1557`, `app/ponto/turnos.py:600`, `app/ponto/turnos.py:698`.)

O laudo da c8 tratava de outro caminho. Com dois intervalos, a tupla aninhada tinha comprimento 2 e tornava inoperante a guarda `len(mi) > 2` nas duas portas do motor, que então carregavam o DNA e podiam trocar o teto de 26h pelo da jornada mais 4h. A tupla plana restaurada na c9 tem quatro elementos nesse caso. O selo atual exige **780 min** nas duas portas. A regressão das 21h ocorre num dia sem pausa declarada. (`laudo_c8.md:5`, `app/ponto/turnos.py:1574`, `app/ponto/motor_calculo_v2.py:519`, `app/ponto/motor_calculo_v2.py:980`, `app/ponto/tests/test_e6_quatro_regras_do_oraculo.py:339`, `app/ponto/tests/test_e6_quatro_regras_do_oraculo.py:80`.)

**2. Pela L-087, são 502 minutos.** Em 02/09/2026, o DNA da célula declara `hi=12:38`, `hf=21:00`, sem pausa. As batidas são `12:38 E`, `17:00 S`, `21:00 E`. As duas luzes externas estão acesas nos minutos exatos. A marca das 17h fica como evidência interior, sem par de pausa. O trecho fechado vai de 12h38 a 21h, **8h22 = 502 min**. A asserção confere a regra, como exige a L-110. O restante do cadastro original está [nao verificado]. (`app/docs/LEIS.md:119`, `app/docs/LEIS.md:136`, `app/ponto/tests/test_e6_quatro_regras_do_oraculo.py:7`, `app/ponto/tests/test_e6_quatro_regras_do_oraculo.py:80`.)

**3. A cura mais restrita fica na alimentação da geometria do E6.** O ponto de perda é `papel_por_minuto_da_ata`, mas o motor também consome esse mapa. Na apuração, exponha **para o E6** as duas bordas que `periodos_do_dia` já julgou, vinculadas às PKs do mesmo lote e corte. Restrinja a seleção a `hi` e `hf` acesos **nos minutos exatos do DNA**, com uma batida apurável por ponta, uma única marca estritamente interior sem pausa e sem colisão com outra ata. Entregue esse trecho uma vez à soma existente e conserve as três marcas na evidência. Isso aplica a L-087 no fluxo da c10, sem fallback, novo pareamento, alteração de tolerância ou intervenção no motor. (`app/ponto/juiz_batida.py:283`, `app/ponto/juiz_batida.py:313`, `app/ponto/turnos.py:1731`, `app/ponto/turnos.py:1842`, `app/ponto/turnos.py:1874`, `app/ponto/turnos.py:3238`, `app/ponto/motor_calculo_v2.py:548`, `app/ponto/management/commands/e6_oraculo.py:164`, `app/ponto/calculador/nucleo.py:107`, `app/docs/LEIS.md:138`.)

- **Controles da guarda.** Com `hf=17:00`, as mesmas batidas continuam valendo **262 min** pelo BUG-144. O selo O68b de uma sobra interior também precisa continuar recusado: cadastro `08:00–17:00`, batidas `08:49 E`, `12:30 S`, `16:46 E`, sem luz de pausa e com as duas pontas fora do minuto exato. O outro selo O68b protege a ausência real de quatro horas no miolo. (`app/ponto/tests/test_e6_quatro_regras_do_oraculo.py:93`, `app/ponto/tests/test_o68b_papel_da_ata_no_motor.py:478`, `app/ponto/tests/test_o68b_papel_da_ata_no_motor.py:201`.)
- **Outros testes da obra no caminho.** O L-087 de duas marcas exige **502** e passa pela leitura real da ata. O L-115 de quatro marcas exige **421**, com **60** de pausa. O teste de geometria injetada já entrega a saída julgada ao E6 e exige **540**, com **60** de janela, sem reparear. O selo de intervalo2 cobre o efeito indireto nas portas do motor. (`app/ponto/tests/test_e6_quatro_regras_do_oraculo.py:561`, `app/ponto/tests/test_e6_quatro_regras_do_oraculo.py:570`, `app/ponto/tests/test_e6_oraculo_le_geometria.py:20`, `app/ponto/tests/test_e6_oraculo_le_geometria.py:32`, `app/ponto/tests/test_e6_quatro_regras_do_oraculo.py:339`.)

**4. Outro vermelho da obra encoberto pelos 43 está [nao verificado].** A c10b registra duas falhas e 43 esperadas. O traceback identifica a falha da obra na linha 91. A classificação de `Fatia2RegistroTest` como falha de base vem do enunciado, e seu recibo comparativo está [nao verificado]. Há uma inteira de `main` com **43** registrada no relato, no SHA `e97e20b55`. A contagem no merge-base exato `eff4a728f` e a identidade dos 43 casos nas duas rodadas estão [nao verificado]. A igualdade do total, por si só, não comprova que cada teste falhou pelo motivo esperado. (`falha.txt:12`, `falha.txt:24`, `app/ponto/tests/test_tela_gestao_he_fatia2_lote_limite.py:254`, `app/docs/RELATO.md:813`, `app/ponto/tests/test_d3_impressao_cobre_insumos.py:117`.)

## 07/12 12:56 · sessao a83c449a86d1 · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

A c12 está na cópia de trabalho. O POST da justificativa usa a entrada do turno aberto exibido no GET, e as três cascas respondem à recusa com `ColisaoTipoOposto.oposta`. Os 15 casos de `supra_juiz` foram preservados. [Relatório r.md](/home/ronald/wt-codex-dia-da-batida-juiz-unico-185631/app/r.md:5)

- **RED do POST.** Restaurar a seleção da primeira `b.tipo == 'E'` faz o selo acusar o julgamento cru e o teste comportamental receber a PK 2 do turno fechado em vez da PK 1 do turno aberto. [r.md:30](/home/ronald/wt-codex-dia-da-batida-juiz-unico-185631/app/r.md:30) [nao verificado]
- **RED das recusas.** Restaurar a reconsulta da c11 em cada casca faz seu subteste devolver a PK 2 da concorrente. Usei a c10 como referência porque o merge-base e o `main` locais ainda reconsultam. O diff dos três trechos está no relatório. [r.md:7](/home/ronald/wt-codex-dia-da-batida-juiz-unico-185631/app/r.md:7) · [RED](/home/ronald/wt-codex-dia-da-batida-juiz-unico-185631/app/r.md:31) · [Diff](/home/ronald/wt-codex-dia-da-batida-juiz-unico-185631/app/r.md:57)

**Verificação local.** Passaram 132 testes sem banco, seis checagens estáticas com dublê de `SimpleTestCase` e Ruff 0.17.4 nos 12 arquivos Python tocados. Os dois módulos de integração ficaram **[nao verificado]** por falta de `django.test`. A inteira e a certificação ficam com o Code e o opus verificador. [r.md:50](/home/ronald/wt-codex-dia-da-batida-juiz-unico-185631/app/r.md:50) [nao verificado]

## 07/12 12:47 · sessao 22639b612689 · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: bloqueia 21 | proximo: corrigir as cinco causas da obra e repetir a inteira | onde: app/ponto/management/commands/supra_juiz.py:73

A lista contém **21 ocorrências de OBRA, 1 de BASE e 0 de AMBIENTE**. A BASE é elegível à exceção, com a ressalva de comprovação no `main` abaixo. A contagem inclui cada subteste vermelho. `9bb0595c:app/docs/RELATO.md:1048`, `9bb0595c:app/docs/PROMPTS.md:3613`.

### 1. Classificação

| causa | classe | n | testes | arquivo:linha | [nao verificado]
|---|---|---:|---|---|
| A c10 passou a importar `dia_das_batidas`. O dublê de `DiaCanonicoDaLavraTest` omite a função. | OBRA | 2 | `test_RED_comando_le_lavra_da_fk` e `test_sem_fk_a_lavra_e_do_contexto` (`_comando`) | `app/ponto/management/commands/supra_juiz.py:73`, `app/ponto/tests/test_e4b_c5_sem_banco.py:731`, `:741`, `:746` |
| Mesmo import ausente no dublê de `GuardasDoComandoTest`. | OBRA | 9 | `test_RED_D_sem_veredito_via` (`None`, `admin`, controle `cartorio`), `test_RED_comando_mede_duas_orfas_e_retrata_so_a_cobranca_posterior`, `test_RED_comando_preserva_motivo_da_espera_temporal` (`relogio`, `turno_aberto_relogio`, `turno_aberto`), `test_RED_janela_e_retratacao_leem_o_mesmo_instante`, `test_motivo_da_retratacao_le_os_marcos_da_lavra` | `app/ponto/management/commands/supra_juiz.py:73`, `app/ponto/tests/test_e4b_c5_sem_banco.py:590`, `:616`, `:629`, `:633`, `:640`, `:649`, `:660` |
| O controle dos três chamadores passa pelo mesmo dublê de `GuardasDoComandoTest`. | OBRA | 4 | `test_CONTROLE_juiz_responde_igual_para_os_tres_chamadores` (`humana`, `furo`, `cartorio`, `ata`) | `app/ponto/management/commands/supra_juiz.py:73`, `app/ponto/tests/test_e4b_c5_sem_banco.py:590`, `:1548`, `:1560` |
| A c10 mudou a tupla de `(instante, None)` para `(dia_turno, instante)`. O teste ainda subtrai o primeiro campo de um `datetime`. | OBRA | 1 | `test_lista_oferece_entrada_real` | `app/ponto/views.py:1616`, `app/templates/ponto/justificativa_form.html:29`, `app/ponto/tests/test_turnos_abertos_nucleo.py:79` |
| A c11 restaurou o `timezone.now()` solto no teste do PWA. O arquivo já existia e voltou **sem** a entrada antiga em `testes_sem_relogio.txt`. | OBRA | 1 | `test_MORDE_teste_novo_com_relogio_solto_e_vermelho` | `app/ponto/tests/test_bater_colisao_oposto.py:38`, `5aae4ee0c:app/core/tests/testes_sem_relogio.txt:334`, `app/core/tests/test_selo_teste_sem_relogio.py:69` |
| O POST da justificativa passou a escolher a primeira marca com `b.tipo == 'E'` fora da autoridade, em `ponto/views.py:1630`. | OBRA | 1 | `test_julgamento_tipo_so_na_autoridade_ou_allowlist` | `app/ponto/views.py:1630`, `app/ponto/tests/test_contract_no_raw_tipo_judgment.py:48`, `:78` |
| A c11 recolocou a consulta depois da recusa nas três cascas. O teste retrata a oposta julgada (`id=1`) e insere a concorrente (`id=2`) entre a decisão e a resposta. A nova consulta devolve `id=2`. | OBRA | 3 | `test_recusa_conserva_oposta_mesmo_retratada_apos_o_escritor` (`api/views.py`, `api/views_core.py`, `ponto/services/triagem_batida.py`) | `app/api/views.py:681`, `app/api/views_core.py:670`, `app/ponto/services/triagem_batida.py:713`, `app/ponto/tests/test_dia_batida_leitores_c4.py:66`, `:69`, `app/ponto/tests/test_dedup_retratada_c2.py:96` |
| O selo procura `url_autorizar_marcados` no `RELATO.md`. O pedido está no `RELATO-ARQUIVO.md`. Conferi que o teste e o `RELATO.md` têm blobs idênticos no merge-base `5aae4ee0c` e na c11. A falha ocorre antes da leitura do template. | BASE | 1 | `Fatia2RegistroTest.test_MORDE_a_fatia_2_segue_REGISTRADA_com_o_pedido_de_patch` | `app/ponto/tests/test_tela_gestao_he_fatia2_lote_limite.py:60`, `:255`, `:265`, `app/docs/RELATO-ARQUIVO.md:25593` |

A inteira histórica do `main` em `d024d3176` registrou o mesmo teste, o mesmo assert e o mesmo nome ausente. No `main` consultado (`9bb0595c`), `url_autorizar_marcados` já aparece no próprio relato e a leitura estática chega a outro nome ausente, `limite_decisao_rotulo`. A prova literal no `main` do mesmo dia para este pouso está **[nao verificado]**. O selo do alarme fica fora das 22 ocorrências da lista. `9bb0595c:app/docs/RELATO.md:797`, `9bb0595c:app/docs/PROMPTS.md:3613`, `app/ponto/tests/test_tela_gestao_he_fatia2_lote_limite.py:255`, `bin/tests/test_alarme_vigia_a_sessao.sh:31`.

### 2. O que preservar e onde curar

1. **`supra_juiz` — manter os 15 casos.** Eles exercitam a lavra pela FK ou pelo contexto, as guardas CSF e a paridade entre consumidor, comando e cartório. O import já estava na c10. Nos dois dublês do comando, forneça `dia_das_batidas` com um mapa `{pk: dia_do_turno}` coerente com cada cenário. Preserve a contagem do comando pelo mapa do juiz e as asserções de lavra e retratação. `app/ponto/tests/test_e4b_c5_sem_banco.py:590`, `:731`, `:741`, `:746`, `:1560`, `app/ponto/management/commands/supra_juiz.py:102`, `:186`, `app/ponto/turnos.py:2942`.

2. **Lista da justificativa — reapontar o teste da c10.** Desempacote `(dia_turno, entrada_ts)`, confira o instante da entrada real e use esse segundo campo no cálculo de horas. Preserve `dia_turno` como valor enviado pelo formulário e `entrada_ts` como horário exibido. `app/ponto/tests/test_turnos_abertos_nucleo.py:64`, `:79`, `app/ponto/views.py:1616`, `app/templates/ponto/justificativa_form.html:29`.

3. **Relógio solto — manter o teste da recusa e congelar a origem.** O teste da c10 que esperava gravar o toque oposto pertencia a `chao_s148` e saiu no recuo autorizado. Para o teste restaurado, fixe o instante do POST, grave a E 30 segundos antes e confira `ignorada_intervalo`, o ID da E e a ausência de uma S nova. Assim o cenário exercita S148 sem cair no retorno por timestamp idêntico. `30a42ab59:app/ponto/tests/test_bater_colisao_oposto.py:27`, `app/ponto/tests/test_bater_colisao_oposto.py:37`, `app/ponto/registro_batida.py:199`, `:213`, `9bb0595c:app/docs/PROMPTS.md:3630`.

4. **Tipo cru — curar o POST na origem.** Substitua a escolha da primeira `E` pela `entrada` do turno aberto que o núcleo associa ao `data_turno` selecionado, usando a mesma seleção que alimenta o GET. Preserve o selo de autoridade e o dia do juiz. `app/ponto/views.py:1615`, `:1630`, `app/ponto/turnos.py:1862`, `:2985`, `app/ponto/tests/test_contract_no_raw_tipo_judgment.py:71`, `app/docs/CORTES.md:665`.

5. **Recusa nas três cascas — manter o C4 e curar o leitor.** O teste já existia antes da c10 e força a via institucional. Ele cobra que a resposta use a colisão decidida pelo escritor. Nas duas APIs e no PWA, monte a resposta com `ColisaoTipoOposto.oposta`, mantendo S148 no escritor conforme o recuo. Reaponte os testes que hoje esperam a concorrente tardia e os mutantes de ordem para a seleção feita pelo escritor. `app/ponto/tests/test_dia_batida_leitores_c4.py:60`, `app/ponto/tests/test_dedup_retratada_c2.py:93`, `:276`, `app/api/tests/test_dia_batida_c1.py:75`, `app/ponto/tests/test_dedup_retratada_c4.py:105`, `app/ponto/registro_batida.py:144`, `:165`, `:213`, `9bb0595c:app/docs/PROMPTS.md:3630`.

Nenhuma das 22 ocorrências exige restaurar o `ContextVar`. A cobertura pertinente ao aval fica na paridade do K6 entre fio e validação avulsa, com a validação da pergunta viva sem reabrir. A inteira da c10 foi lançada e consta como cancelada. A atribuição à c10 ou à c11 acima vem da comparação do código. `app/chamados/tests/test_fio_k6_sem_banco.py:44`, `:59`, `app/chamados/services/materializacao.py:890`, `app/chamados/services/fio.py:880`, `app/docs/CORTES.md:478`, `9bb0595c:app/docs/RELATO.md:1017`, `:1038`.

### 3. Dinheiro de competência exportada

**Não. Nenhuma falha listada demonstra passagem pela `GUARDA_COMPETENCIA` ou alteração do gravado.** Nos três subtestes de colisão, `competencia_fechada` é um dublê que devolve `''`. O teste vizinho que simula competência exportada pelo dia forte e pelo instante fica fora da lista de falhas. A obra tem mudanças no caminho de exportada, inclusive no K6 do lote e na chamada à porta de regeneração. Impacto monetário em produção **[nao verificado]**. `app/ponto/tests/test_dedup_retratada_c2.py:110`, `app/ponto/tests/test_dia_batida_leitores_c4.py:19`, `app/ponto/services/fechamento.py:39`, `:1866`, `app/chamados/services/passivo_validado.py:384`, `:529`.

## 07/12 12:45 · sessao 9efd7b199e34 · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

RESUMO: verde | proximo: Code conferir a suíte, os REDs e os mutantes, seguido do opus verificador | onde: app/r.md:1

A sonda sem banco passou nos nove subtestes da O280 e reproduziu os nove vermelhos ao retirar a célula sem pausa. O Ruff passou na cópia inteira e voltou a acusar B023 ao reverter cada lambda separadamente. [Mapa dos casos e mutantes](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-092125/app/r.md:13) [nao verificado]

A execução nativa parou na importação de `django.test`. A suíte Django completa e a certificação ficam [nao verificado]. [Verificação local](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-092125/app/r.md:36) [nao verificado]

## 07/12 12:37 · sessao 40a668b2a536 · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: vermelho | bloqueia 10 | proximo: explicitar pausa zero nas fixtures O280, corrigir B023 e rodar a inteira | onde: app/ponto/motor_calculo_v2.py:2141, app/ponto/tests/test_he_intra_dobrada.py:232

### 1. Classificação das 11 falhas

| causa | classe | n | testes | arquivo:linha | [nao verificado]
|---|---|---:|---|---|
| `PL` recebe 60 min de pré-assinalação. `MotorPlantao` delega ao `Motor12x36`, que grava o desconto. A c7 passa a preservar esse valor na releitura. | OBRA | 2 | `V3Familia3Test`, B-I27f com entrada às 07:00 e às 07:30 | Diff `app/ponto/motor_calculo_v2.py:2141`, `:3133` e `app/ponto/calculador/periodo.py:748`. Delegação em `app/ponto/motor_calculo_v2.py:3906`. Asserções em `app/ponto/tests/test_o280_bateria_da_lei.py:4321` e `:4326`. |
| `D12F` e `N12S` também recebem os 60 min. O I26-A7 chega à regra de HE com 671 min para um previsto de 720, o que derruba o extra de 11 para 0. | OBRA | 7 | `V3ReapontarTest`, I26-A1, A4, A6, A7, F1, F2 e F3 | Diff `app/ponto/motor_calculo_v2.py:2141`, `:3133` e `app/ponto/calculador/periodo.py:748`, `:847`. Asserções em `app/ponto/tests/test_o280_bateria_da_lei.py:5629`, `:5665`, `:5689`, `:5692`, `:5862`, `:5869` e `:5880`. |
| O Ruff acusa **B023** duas vezes no arquivo adicionado ao diff da c7: os `lambda` capturam `desconto` e `regua` do laço. | OBRA | 1 | `ContratoEsmerilTest.test_ruff_zero` | `app/ponto/tests/test_he_intra_dobrada.py:232` e `:247`. O teste verifica o retorno do Ruff em `app/core/tests/test_contract_esmeril.py:24`. |
| O selo lê só o `RELATO.md` corrente e falha pela ausência de `limite_decisao_rotulo`. O termo está no `RELATO-ARQUIVO.md`. O teste e os dois documentos estão fora dos diffs fornecidos. | BASE | 1 | `Fatia2RegistroTest.test_MORDE_a_fatia_2_segue_REGISTRADA_com_o_pedido_de_patch` | `app/ponto/tests/test_tela_gestao_he_fatia2_lote_limite.py:255`, `:257` e `app/docs/RELATO-ARQUIVO.md:36`. |

O main documentado falhou no mesmo teste e na mesma asserção da Fatia 2. O corte aceita essa identidade mesmo quando muda o rótulo ausente, por isso o placar é **10 bloqueantes, 1 BASE e 0 AMBIENTE**. Uma nova execução no main está [nao verificado]. (`app/docs/RELATO.md:788`, `app/docs/PROMPTS.md:3613`, `:3616`)

### 2. Lei, valores e cura na origem

As nove asserções da O280 cobram regras válidas para o cenário **sem pausa declarada**. O `trab` bruto esperado, porém, reproduz a conta antiga **para as fixtures como estão gravadas**. `PL`, `D12F` e `N12S` omitem os marcos de pausa e recebem modo `duracao`, `intervalo_indenizavel=False` e duração de 60 min pelo modelo. O leitor do cadastro trata essa duração positiva como declarada. A L-031/L-032 manda descontá-la nesse cenário. O zero de `intervalo_declarado_do_dia` responde quanto o **previsto** já descontou. (`app/ponto/tests/test_o280_bateria_da_lei.py:1182`, `:1228`, `:1232`, `app/escala/models.py:108`, `:110`, `:790`, `app/ponto/juiz_batida.py:150`, `app/escala/utils.py:2338`, `app/docs/LEIS.md:79`, `:80`)

| caso | c7 com duração de 60 min, pela L-031/L-032 | regra que o teste deve continuar cobrando com pausa zero | arquivo:linha | [nao verificado]
|---|---|---|---|
| B-I27f, 07:00 | `trab=1380`, 1 par, atraso e antecipada 0 | O276 e `hf <= hi`: cruza a meia-noite, `trab=1440` e pontas 0/0. | `app/escala/servico_jornada.py:104`, `app/ponto/tests/test_o280_bateria_da_lei.py:4321` |
| B-I27f, 07:30 | `trab=1350`, 1 par, atraso 30, antecipada 0 | Mesma virada, `trab=1410`, atraso 30 e antecipada 0. | `app/ponto/tests/test_o280_bateria_da_lei.py:4326` |
| I26-A1 | `trab=620`, atraso 40 | Art. 58 §1, Súmula 366 e L-093: `trab=680`, atraso integral de 40, teto `720−680=40`. | `app/ponto/tests/test_o280_bateria_da_lei.py:5629`, `app/docs/LEIS.md:111` |
| I26-A4 | `trab=540`, antecipada 120 | Mesma regra: `trab=600`, antecipada integral de 120, teto `720−600=120`. | `app/ponto/tests/test_o280_bateria_da_lei.py:5665`, `app/docs/LEIS.md:111` |
| I26-A6 | `trab=670`, HE 0 | Art. 58 §1 e Súmula 366: `trab=730`, variação de 10 min, HE 0. | `app/ponto/tests/test_o280_bateria_da_lei.py:5689`, `app/ponto/calculador/periodo.py:410` |
| I26-A7 | `trab=671`, HE 0 | Mesma regra: `trab=731`, variação de 11 min, HE integral de 11. | `app/ponto/tests/test_o280_bateria_da_lei.py:5692`, `app/ponto/calculador/periodo.py:410` |
| I26-F1 | `trab=645`, atraso 15 | Art. 58 §1, Súmula 366 e L-093: `trab=705`, atraso 15, teto 15. | `app/ponto/tests/test_o280_bateria_da_lei.py:5862`, `app/docs/LEIS.md:111` |
| I26-F2 | `trab=630`, antecipada 30 | Mesma regra: `trab=690`, antecipada 30, teto 30. | `app/ponto/tests/test_o280_bateria_da_lei.py:5869`, `app/docs/LEIS.md:111` |
| I26-F3 | `trab=636`, atraso 12 e antecipada 12 | Mesma regra: `trab=696`, pontas de 12/12, teto conjunto de 24. | `app/ponto/tests/test_o280_bateria_da_lei.py:5880`, `app/docs/LEIS.md:111` |

**Cura O280, para os nove subtestes.** Nos dias desses casos, materializar a fixture sem pausa com `CelulaDia` do vínculo, DNA só com `hi`/`hf` e `intervalo_livre=False`. A obra já tem um selo para esse cenário com desconto e intra zerados.  
Manter as asserções da tabela e aplicar a fixture apenas a esses dias. O B-I28 usa `N12S` e exige os 60 min de duração em seu próprio cenário. (`app/ponto/tests/test_o280_bateria_da_lei.py:1182`, `:1228`, `:1232`, `:5150`, `:5206`, `app/ponto/tests/test_he_intra_dobrada.py:123`, `app/ponto/motor_calculo_v2.py:2138`)

**Cura Ruff.** O vermelho cobra o contrato de lint. Fixar cada valor na criação do `lambda` com `lambda desconto=desconto: desconto == 75` e `lambda _dia, regua=regua: regua`. (`app/core/tests/test_contract_esmeril.py:22`, `app/ponto/tests/test_he_intra_dobrada.py:232`, `:247`)

### 3. Dinheiro e vão C9

- **GUARDA_COMPETENCIA: não, nas 11 falhas.** Os nove subtestes leem o resultado do motor e da releitura sobre fixtures. O I26-A7 altera **11 min de HE no teste**. A escrita de competência exportada é protegida em outra porta. Impacto em produção [nao verificado]. (`app/ponto/tests/test_o280_bateria_da_lei.py:157`, `:4037`, `:5692`, `app/ponto/services/fechamento.py:39`, `:747`)
- **HE de vão C9: não.** O B-I27f tem um par dentro da duração do plantão previsto. O I26-A7 mede a tolerância diária de um único par, e o C9 exige saída além do teto da jornada declarada mais 4 h. O B-I28 é outro caso, fora das 11 falhas. A cura indicada fica nas fixtures e no lint, fora dos trechos protegidos do motor e da âncora da NOTURNO-A. (`app/ponto/tests/test_o280_bateria_da_lei.py:4320`, `:4325`, `:5692`, `:5211`, `app/escala/services/cadastro_realidade.py:105`, `app/docs/PROMPTS.md:3618`, `app/docs/CORTES.md:654`, `app/ponto/motor_calculo_v2.py:1935`, `:2691`)

A análise foi só leitura. Usei os diffs e os tracebacks fornecidos para atribuir as mudanças. A confirmação independente do SHA e a execução das curas estão [nao verificado].

## 07/12 12:29 · sessao 2b8678aa81fe · PAR-PELO-TURNO · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: ! motor fora dos 5 sitios | onde: app/ponto/motor_calculo_v2.py:3650

O Comercial inclui o C9 na soma e na lista usadas pela dobra e pelo excedente diário. A cura na origem precisa excluir o par dessas entradas e preservar o fecho de 840 min para a Gestão. Parei com os REDs e o mapa dos seis hunks em [r.md](/home/ronald/wt-codex-par-pelo-turno-104635/app/r.md:1). [motor_calculo_v2.py:3636](/home/ronald/wt-codex-par-pelo-turno-104635/app/ponto/motor_calculo_v2.py:3636)

- **C9.** Os REDs em memória reproduziram 360 min de HE no Comercial comum, 780 em feriado e 465 no calculador. Os mutantes propostos recolocam o C9, respectivamente, na soma diária, na lista da dobra e na base do excedente do calculador. A execução desses mutantes fica [nao verificado]. [test_motor_he_c9.py:68](/home/ronald/wt-codex-par-pelo-turno-104635/app/ponto/tests/test_motor_he_c9.py:68)
- **Classe 19.** Recoloquei o RED histórico com as asserções originais e acrescentei feriado e virada do mês. Os três casos passaram em memória com `_saida_efetiva` de `a5164a209`. O mutante restaurou o corpo de `c865fd4a5` e trouxe de volta a base de 1.080 min, 300 min de HE automática e a Gestão vazia. A aplicação ficou pendente porque a faixa `1935–1947` em `2e3ccd605` aponta para outro bloco. [test_noturno_v4_janela_dia_do_turno.py:470](/home/ronald/wt-codex-par-pelo-turno-104635/app/ponto/tests/test_noturno_v4_janela_dia_do_turno.py:470) [r.md:18](/home/ronald/wt-codex-par-pelo-turno-104635/app/r.md:18)

Suíte Django, certificação Code e opus e DINHEIRO 1 [nao verificado]. [nao verificado]

## 07/12 12:28 · sessao 8bd9b34ae80b · ORACULO-E6-43-DEFEITOS · construtor · origem=Code

O R1 agora lê os turnos julgados e os mapas de dia por PK da mesma apuração. O núcleo continua somando os minutos. A série passou a `batida-cadastro-v4` porque mudou a fonte da geometria. [nucleo.py](/home/ronald/wt-codex-oraculo-e6-43-defeitos-190242/app/ponto/calculador/nucleo.py:92) · [e6_oraculo.py](/home/ronald/wt-codex-oraculo-e6-43-defeitos-190242/app/ponto/management/commands/e6_oraculo.py:164) · [placar_estrutural.py](/home/ronald/wt-codex-oraculo-e6-43-defeitos-190242/app/core/placar_estrutural.py:45) [nao verificado]

Os três contratos reproduziram os vermelhos da c9 e passaram com a cura na checagem local. O recorte somou 68 testes com um substituto em memória para `SimpleTestCase`. Sete fontes passaram pelo `py_compile` sem gravação de bytecode. A inteira no Django e a certificação pelo Code e pelo Opus seguem [nao verificado]. [r.md](/home/ronald/wt-codex-oraculo-e6-43-defeitos-190242/app/r.md:11) [nao verificado]

- **Mutante sem turnos julgados.** Troquei `turnos=apuracao.turnos` por `turnos=()`. O teste da saída julgada caiu de 540 para 0 min. Na c9, deu 300 min. [teste](/home/ronald/wt-codex-oraculo-e6-43-defeitos-190242/app/ponto/tests/test_e6_oraculo_le_geometria.py:32) [nao verificado]
- **Mutante com dia civil na exibição.** Troquei `apuracao.dias[batida.pk]` por `civil` no agrupamento das horas. O teste voltou a juntar as duas PKs no mesmo dia, como na c9. [teste](/home/ronald/wt-codex-oraculo-e6-43-defeitos-190242/app/ponto/tests/test_e6_oraculo_le_geometria.py:47) [nao verificado]

O diff ficou na cópia sob a proibição explícita de `git commit`. O relatório traz o censo dos leitores e o corpo solicitado para o commit. [r.md](/home/ronald/wt-codex-oraculo-e6-43-defeitos-190242/app/r.md:19) [nao verificado]

## 07/12 12:22 · sessao 5671a56e54f8 · FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO · construtor · origem=Code

Implementei a c5. A exportada fora da `GUARDA_COMPETENCIA` volta a recalcular. A 09/2026 entregue preserva o gravado e seus carimbos. O cadastro da empresa agenda recálculo a partir de 10/2026. A foto E4B passou a incluir a Pauta DP gerada pela relavratura. [Casos, funções alteradas, censo e LEI-AKITA](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/r.md:5) [nao verificado]

Na execução local, **172 testes sem banco passaram**. O RED contra a base produziu **20 falhas de asserção**. Os mutantes reproduziram **21 falhas esperadas** ao repor o veto por exportação, trocar o efeito tipado por um callback comum, desativar a guarda, remover o horizonte, fixar as medições em zero ou omitir a Pauta DP da foto. [RED e mutantes](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/r.md:38) [nao verificado]

**C2 ORM e Ruff [nao verificado]** por falta das dependências locais. A certificação fica com Code e Opus. [Verificação local](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/r.md:82)

## 07/12 12:22 · sessao 00fb8abe7692 · PAR-PELO-TURNO · verificador · origem=Code

RESUMO: bloqueia 3 | proximo: confirmar os pontos autorizados na base, recompor a classe 19 e fechar o vazamento de HE C9 | onde: app/ponto/motor_calculo_v2.py:578

### 1. Cerca literal do motor

**O diff ultrapassa a cerca literal na base `c865fd4a5`.** São seis hunks em cinco áreas funcionais. As mudanças leem o C9, preservam suas pontas na substituição pela ata e excluem o par da HE em 12x36 e nos partidos. O aval enumera linhas específicas, e as alterações efetivas na base são as seguintes. `app/docs/PROMPTS.md:3622`

| Hunk em `app/ponto/motor_calculo_v2.py`, linhas da base | Alteração efetiva |
|---|---|
| `:575–581` | Substitui `:578` pela leitura do C9. A função começa em `:557`. |
| `:721–735` | Move os contadores de `:724–726` para depois do veto C9 inserido após `:732`. |
| `:3118–3123` | Insere o retorno do 12x36 após `:3120`, antes da dobra e do excedente diário. |
| `:3369–3380` | Altera `:3372` e `:3375` e insere a soma dos períodos elegíveis após `:3377`. |
| `:3446–3461` | Altera `:3449–3452`, `:3454` e `:3458` para excluir C9 do acumulado semanal. |
| `:3463–3473` | Substitui `:3466–3470` para lançar a HE no último período elegível. |

A instrução da base em `:2691` reaparece intacta em `:2700` no alvo. A faixa autorizada para a classe 19 também ficou sem hunk. `app/ponto/motor_calculo_v2.py:2700`, `app/ponto/motor_calculo_v2.py:1944`, `app/docs/PROMPTS.md:3612`

### 2. HE e Gestão

- **Há pagamento novo pela regra antiga.** O diff do motor conserva as faixas e rubricas existentes. Em ensaio em memória com `MotorComercial`, cadastro `08:00–17:00` e batidas `07:00–21:00`, a base deixou o turno aberto com 0 HE. O alvo fechou o C9 de 840 min, teto de 780, e lançou **360 min de HE em dia comum** e **780 min de HE100 em feriado com dobra**. O cálculo diário do oráculo também pode gerar excedente sobre o vão. Com 945 min trabalhados e 480 previstos, devolveu 120 min de HE50 e 345 min de HE100 no ensaio. `app/ponto/turnos.py:323`, `app/ponto/motor_calculo_v2.py:3507`, `app/ponto/motor_calculo_v2.py:3658`, `app/ponto/motor_calculo_v2.py:3713`, `app/ponto/calculador/alimentacao.py:600`, `app/ponto/calculador/regras.py:869`
- **A classe 19 perdeu a correção da árvore anterior.** Reapliquei em memória o cenário do teste histórico, com marco de saída às 20h e batida às 01h. O alvo devolveu 1.080 min trabalhados, 180 min noturnos, base de HE de **1.080** e **300 min de HE automática**, com a lista de ocorrências da janela vazia. O esperado era base de **780**, **0 HE automática** e **300 min pendentes** na Gestão. `app/ponto/motor_calculo_v2.py:1944`, `app/ponto/motor_calculo_v2.py:3162`, `app/ponto/janela_he.py:183`, `app/ponto/tests/test_noturno_v4_janela_dia_do_turno.py:470` no commit `a5164a209`
- **Nos caminhos testados de 12x36 e dos partidos**, o C9 fica com zero HE automática em dia comum e em feriado. A Gestão exibe as pontas e o vão quando o item consta da última lavra da competência, sem somá-lo aos totais de HE. Os quatro itens da tela vêm de um retrato simulado no teste. Feriado do posto em 08/11, aparição efetiva na Gestão e valores pagos em produção ficam [nao verificado]. `app/ponto/tests/test_motor_he_c9.py:68`, `app/ponto/tests/test_ramo2b_c2u_escopo.py:75`, `app/ponto/tests/test_gestao_he_c9.py:17`, `app/ponto/services/gestao_he.py:69`, `app/ponto/views.py:978`

### 3. Leitores e universo

A Gestão lê a lavra, que recebe o par e o dia de `turnos_do_colab`. Tela, espelho e PDF continuam consumindo o espelho ou o mapa por PK. O TXT lê `FechamentoMensal` e consulta `dia_das_batidas` no recorte de férias. O e6 já tinha uma conta independente sobre instantes apuráveis e já consultava `turnos_do_colab` quando precisava dos turnos. O diff dos leitores não acrescenta um pareador. A carga de apuração continua por `batidas_apuraveis`, com `retratada_em` nulo. `app/ponto/services/teto_na_lista.py:51`, `app/ponto/views.py:162`, `app/ponto/services/espelho.py:470`, `app/relatorios/pdf_espelho.py:255`, `app/folha/export.py:527`, `app/folha/export.py:825`, `app/ponto/management/commands/e6_oraculo.py:152`, `app/ponto/turnos.py:3019`, `app/ponto/turnos.py:3139`

### 4. REDs e lacunas

- **Os mutantes de domínio reproduzidos mordem pelo motivo certo.** Nos dois partidos, retirar a exclusão diária devolveu 465 min de HE no dia comum e 780 no feriado. Somar o C9 à semana elevou 60 para 1.005 min. Mudar só o destino transferiu os 60 min da sexta para o C9 de sábado. Nos testes de janela, reduzir a borda esquerda devolveu três PKs em vez de seis e fez a célula gravada vencer em D−4. Usar o dia civil devolveu 21/10 e 22/10 onde o pareador deu 20/10. O mutante ASCII falhou na coleta. O B023 é evidência do laudo c5, com reexecução local [nao verificado]. `app/ponto/tests/test_ramo2b_c2u_escopo.py:75`, `app/ponto/tests/test_ramo2b_c2u_escopo.py:116`, `app/ponto/tests/test_dia_das_batidas_estavel_na_janela.py:66`, `app/ponto/tests/test_juiz_unico_eventos.py:727`, `app/ponto/tests/test_par_pelo_turno.py:151`, `app/relatorios/tests/test_pdf_sem_regra_propria.py:1`
- **Meia-noite, virada de competência, virada civil do mês e feriado C9 têm casos gerais.** Continuam faltando os casos específicos da classe 19 em feriado e do último dia do mês para o dia 1. Os controles antigos de feriado continuam na árvore, e o RED específico da classe 19 do commit anterior ficou fora dela. Falta também um RED para o C9 do comercial e do calculador de rubricas. `app/ponto/tests/test_par_pelo_turno.py:111`, `app/ponto/tests/test_par_pelo_turno.py:344`, `app/ponto/tests/test_motor_he_c9.py:68`, `app/ponto/tests/test_noturno_v4_janela_dia_do_turno.py:438`, `app/ponto/motor_calculo_v2.py:3658`, `app/ponto/calculador/regras.py:869`

### 5. Mudanças nos testes [nao verificado]

O selo SHA dos partidos foi removido e substituído por três testes de comportamento. Os mutantes confirmam os casos escolhidos, enquanto a garantia de identidade integral dos corpos saiu. O A6 perdeu `expectedFailure` e passou a exigir o fecho V6 e o sinal C9. A lavra trocou o dono fixo por igualdade com o juiz e manteve uma prova de `BATIDA` com furo real. O teste da carga passou a obter a borda da própria `janela_com_pad`, deixando de fixar ali o tamanho absoluto do pad. O diff não adiciona `skip` nem `xfail`. `app/ponto/tests/test_ramo2b_c2u_escopo.py:75`, `app/ponto/tests/test_o280_bateria_da_lei.py:2290`, `app/ponto/tests/test_col129_teto_vira_lista.py:209`, `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:119`, `diff_total.patch`

A inteira fornecida rodou **19.812 testes**, com uma falha, 95 skips e 42 falhas esperadas. A falha é `Fatia2RegistroTest`, coberta pelo aval de vermelho de base. A conferência local foi em memória e em leitura da cópia. `red_c5_veredito.txt:3`, `app/ponto/tests/test_tela_gestao_he_fatia2_lote_limite.py:254`, `app/docs/PROMPTS.md:3613`

## 07/12 12:21 · sessao 9ba76f062f5d · ATELA-PERGUNTA-PROPRIA-SEM-PAR · construtor · origem=Code

RESUMO: achado 7 | proximo: Code rodar os sete casos com banco e a suíte inteira, depois opus verificar | onde: app/ponto/services/cartorio.py:2374

Corrigi as duas causas na origem. Cinco reaberturas e a GOLDEN paravam na guarda que adiava a primeira lavra de uma ata nominal sem carimbo. A lavra volta a ocorrer no ato, com a proteção da entrega preservada para atas reescritas ou com `batida_sem_par`. O caso de dia futuro volta a consultar `localdate(agora)` usando o único instante da borda. [Guarda da lavra](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-193658/app/ponto/services/cartorio.py:2406) [Data civil](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-193658/app/ponto/services/cartorio.py:2374)

**207 testes sem banco passaram.** Os dois testes novos falharam sobre a c13 e passaram com a cura. Cada mutante reproduziu o RED correspondente. [Verificação local](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-193658/app/r.md:30) [nao verificado]

- **Dia futuro:** substituir `localdate(agora)` por `localtime(agora).date()` faz o julgamento retornar um contador onde deveria retornar `None`. [Teste](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-193658/app/ponto/tests/test_cartorio_c13_sem_banco.py:56) [nao verificado]
- **Primeira lavra nominal:** restaurar o adiamento para toda ata preenchida sem `julgada_em` faz a chamada retornar `None` antes da lavra. [Teste](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-193658/app/ponto/tests/test_cartorio_c13_sem_banco.py:76) [nao verificado]

Ajustei a assinatura de dois dublês sem banco para aceitar o instante de `localdate`. Os sete testes do anexo mantêm seus assertos originais. A execução deles com banco e a suíte inteira seguem [nao verificado]. O commit ficou pendente pela proibição expressa do brief. O corpo solicitado está no relatório. [Dublês](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-193658/app/r.md:28) [Corpo do commit](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-193658/app/r.md:36) [nao verificado]

_11213 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
