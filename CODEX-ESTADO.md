# CODEX-ESTADO

> Ultima resposta processada: **14/12/2026 03:56** · publicado em **14/12/2026 03:58** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 14/12 03:56 · sessao 7a9008121933 · ACORDA-NA-PORTA-USO · construtor · origem=Code

RESUMO: achado | proximo: Code rodar os casos isolados e o mutante | onde: bin/rc_sem_colher.py:752

A correção está só em `bin/rc_sem_colher.py`. Com o gatilho ausente, `OBRA PARADA` imprime o motivo de `Acorda.decisoes`. O `_passo` fornece `aguarda_gatilho` dentro do prazo e `prazo_publicacao` após o teto. Na fase C, um `SHA_PLANO` da mesma publicação prova que o gatilho existiu e permite devolver por `laudo_invalido` na primeira passagem. Um `DEVOLVIDO laudo_invalido` já registrado mantém a publicação fora dos pendentes mesmo se o recibo voltar. [bin/acorda.py:434](/home/ronald/wt-codex-acorda-na-porta-uso-035018/bin/acorda.py:434), [bin/rc_sem_colher.py:406](/home/ronald/wt-codex-acorda-na-porta-uso-035018/bin/rc_sem_colher.py:406), [bin/rc_sem_colher.py:447](/home/ronald/wt-codex-acorda-na-porta-uso-035018/bin/rc_sem_colher.py:447), [bin/rc_sem_colher.py:752](/home/ronald/wt-codex-acorda-na-porta-uso-035018/bin/rc_sem_colher.py:752).

**Antes e depois, em memória.** As quatro reproduções falharam na base e passaram com a correção. Usei fixtures em memória porque os selos gravam em `logs/` e criam commits. As execuções originais dos quatro casos e dos casos 41 a 47 ficam [nao verificado]. A reprodução com recibo restaurado retornou `OBRA PARADA OBRA-SELO travada=ver/r.rc` e manteve a publicação fora dos pendentes. `bin/tests/test_acorda.sh:50,76,1537,1548,1611` e `bin/tests/test_rc_sem_colher.sh:88,102`.

| Caso | Antes | Depois |
|---|---|---|
| `caso_31` · `bin/tests/test_acorda.sh:1281` | rc 0, vazio | rc 3<br>`OBRA PARADA OBRA-SELO travada=prazo_publicacao:logs/OBRA-SELO/red/r.rc` |
| `caso_plano_parado` · `bin/tests/test_rc_sem_colher.sh:1130` | rc 3<br>`OBRA PARADA OBRA-TORTA travada=plano_invalido:ordem ou tipo fora das fases da ACORDA` | rc 3<br>`OBRA PARADA OBRA-TORTA travada=plano_invalido:ordem ou tipo fora das fases da ACORDA`<br>`OBRA PARADA OBRA-VENCEU travada=prazo_publicacao:logs/OBRA-VENCEU/red/r.rc` |
| `caso_parada_com_vivo` · `bin/tests/test_rc_sem_colher.sh:1193` | rc 3<br>`OBRA PARADA OBRA-MORTA travada=sem_executor:logs/OBRA-MORTA/inteira/lanca.sh` | rc 3<br>`OBRA PARADA OBRA-JOB travada=prazo_publicacao:logs/OBRA-JOB/red/r.rc`<br>`OBRA PARADA OBRA-LEASE travada=prazo_publicacao:logs/OBRA-LEASE/red/r.rc`<br>`OBRA PARADA OBRA-MORTA travada=sem_executor:logs/OBRA-MORTA/inteira/lanca.sh` |
| `caso_colhe_lanca` · `bin/tests/test_rc_sem_colher.sh:1258` | rc 3<br>`RC SEM COLHER OBRA-CTL v1/r.rc 07:55 rc=1` | rc 3<br>`RC SEM COLHER OBRA-CTL v1/r.rc 07:55 rc=1`<br>`OBRA PARADA OBRA-LX travada=prazo_publicacao:logs/OBRA-LX/red/r.rc` |

A ACORDA lê a decisão para registrar a devolução e os pendentes para lançar. `colher_rc.py` lê a decisão ao validar a transição. O disjuntor usa o código de saída do juiz para acordar a sessão. `bin/acorda.py:666,684`, `bin/colher_rc.py:234` e `bin/disjuntor.py:3929`.

**Mutante.** Volta a tratar toda ausência como `laudo_invalido` e retira esse motivo da lista de paradas. A reprodução de `caso_31` o derruba com rc 0 e saída vazia em vez de rc 3 com `prazo_publicacao`. As outras três reproduções também falham. `bin/rc_sem_colher.py:444,754` e `bin/tests/test_acorda.sh:1281`.

```diff
--- a/bin/rc_sem_colher.py
+++ b/bin/rc_sem_colher.py
@@ -444,9 +444,8 @@
             pasta = rc.parent.parent
             if cadeia[0] == ('inteira', decisao.lanca) and str(lanca.relative_to(raiz)) not in trilha.lancas:
                 retorno = trilha.devolvidos.get((pasta.name, publicado_em)) [nao verificado]
-                devolvida = retorno is not None and retorno.motivo == 'laudo_invalido'
-                sem_gatilho = decisao.motivo in ('aguarda_gatilho', 'prazo_publicacao') and not decisao.prova
-                if devolvida or (sem_gatilho and self._gatilho_vinculado(rc, lanca, publicado_em)): [nao verificado]
+                if (retorno is not None and retorno.motivo == 'laudo_invalido'
+                        or not os.path.lexists(rc)):
                     decisao = AC.Decisao(rc, lanca, 'laudo_invalido', {})
             self.decisoes[pasta] = decisao
             if pausada or decisao.motivo != 'pendente':
@@ -754,9 +753,7 @@
     if pasta in ac.recusados:
         return 'plano_invalido:' + ac.recusados[pasta]
     decisao = ac.decisoes.get(pasta)
-    if decisao and (
-            decisao.motivo == 'prazo_publicacao' and not os.path.lexists(decisao.rc)
-            or decisao.motivo == 'laudo_invalido' and not os.path.lexists(decisao.rc)):
+    if decisao and decisao.motivo == 'prazo_publicacao' and not os.path.lexists(decisao.rc):
         return f'{decisao.motivo}:{decisao.rc.relative_to(ac.raiz)}'
     return None
 
```

## 14/12 03:55 · sessao b373a10953c6 · PAR-PELO-TURNO · verificador · origem=Code

RESUMO: bloqueia 5 | fila 1 | proximo: impedir perda e duplicação de pares antes da lavra | onde: app/ponto/services/fechamento.py:454

### BLOQUEIA

| Achado | Entrada, porta, devido → apurado |
|---|---|
| **1. Virada 11→12 perde 240 min** | Feriado em 20/11, `20/11 19h–21/11 19h` e `22/11 00h–04h`, mesmo vínculo, vão de 5 h. Pelo carregador do POST e `apurar_por_fatia`, **1.680/0 → 1.440/0 min**, com **240 noturnos de relógio perdidos**. Novembro corta a carga às 01h59 de 22/11. Dezembro fecha o segundo par e o devolve ao feriado de novembro. `app/ponto/janelas.py:12–25` · `app/ponto/services/fechamento.py:454,917` · `app/ponto/motor_calculo_v2.py:2937–2967` · `app/docs/CORTES.md:666` |
| **2. Troca com célula editada duplica 240 min** | A tela troca 12x36 por Comercial em D+1 e conserva a célula editada com a geradora encerrada. Feriado em D, `20h–05h` e `09h–13h`. No fechamento em memória, **540/240 → 780/240 min**. A célula sem dono derruba a confirmação da borda, e o segundo par entra nas duas fatias. Com célula regenerada, saiu **540/240**, com e sem feriado, mas a confirmação usa duas vezes o juízo anterior. `app/colaboradores/views.py:399` · `app/ponto/portas/celula.py:345` · `app/escala/alimentacao.py:290–298` · `app/ponto/services/fechamento.py:395–430,497–510` · `app/docs/LEIS.md:155` |
| **3. `Sim` encerra a pendência no feriado e perde a HE** | 12x36 elegível sem dobra, P720, janela ativa, `19h–12h`, C9 e `sim` pela Gestão. A ponta de **300 min** sai da pendência e entra em `autorizadas`. HE50/100 devida **120/180 → 0/0**. Em dia comum, a mesma entrada deu **120/180**. O feriado pula o escritor da jornada e a conta por par lê só a base de 720. `app/ponto/portas/he.py:183` · `app/ponto/motor_calculo_v2.py:2158–2177,3170–3171,3485–3513` · `app/docs/LEIS.md:117` · `x_leis.txt:12` |
| **4. Trecho fechado de turno aberto perde HE e reflexo** | P240, pausa cadastrada `01h–02h`, marcas `E19h S01h E02h`, com repouso em D+1. O fechamento credita **360 trabalhados e 180 noturnos de relógio**, mas perde a partição do trecho. HE50/100 **120/0 → 0/0**, reflexo **120 → 0 min** na janela de dois dias ensaiada. `app/ponto/registro_batida.py:171` · `app/ponto/motor_calculo_v2.py:3107–3151,3242–3265` · `x_gabarito_e_limites_do_motor.md:55–56` |
| **5. O veto do acervo ainda depende da versão** | **08 entregue fora da guarda** e **10 paga sem TXT**. Devido no pouso **zero escritas**. O POST e o backfill ainda alcançam mensal, diária e ajuste. Cartório e `lavrar_retrato_folha --apply` também têm caminho de escrita. A matriz da candidata cobra essa escrita legada e espera **123/9 h → 0/0 h** no mensal sintético. Escritas efetivas em produção [nao verificado]. `x_aval.txt:3` · `app/ponto/services/fechamento.py:1187–1216,1476–1508` · `app/ponto/services/cartorio.py:1316–1344` · `app/folha/management/commands/lavrar_retrato_folha.py:80–87` · `app/ponto/tests/test_par_pelo_turno_acervo.py:367–420` |

### Confronto do motor

| Função ou trecho | Linhas da main | Veredito pela tabela 2 |
|---|---|---|
| `__init__`, `get_motor` | 841, 3928, 3997–4007 | Liberado. `x_gabarito_e_limites_do_motor.md:47` |
| `_turnos_do_juiz`, `_periodos_via_autoridade`, preparo de `calcular_mes` | 557–579, 970–985, 2599–2609 | Liberado. `x_gabarito_e_limites_do_motor.md:48–50` |
| `_foto_decisoes_he`, `_carregar_decisoes_he`, início de `calcular_mes` | 1569–1592, 2521–2533 | Liberado. `x_gabarito_e_limites_do_motor.md:49` |
| `PeriodoCalculo`, `_publicar_particao`, `Motor12x36.calcular_periodo` | 208–266, 1976–1992, 2742–2745, 3053–3063, 3081–3101, 3121–3124 | Liberado. A publicação continua com os defeitos 3 e 4. `x_gabarito_e_limites_do_motor.md:51,56` |
| `calcular_mes`, identidade, herança e admissão | 2630–2636, 2660–2667, 2678–2691, 2707 | Liberado para consumir o dia resolvido. `x_gabarito_e_limites_do_motor.md:52` |
| `_saida_efetiva`, união noturna, `calcular_noturnas`, `_escrever_noturnas`, `_aplicar_he_noturna` | 82–121, 1089–1147, 1927–1948 | Liberado. `x_gabarito_e_limites_do_motor.md:53–54` |
| `calcular_mes` no turno aberto e antes do DSR, `_apurar_he_por_jornada`, `_escrever_dobra_do_dia` | 2783–2857, inserção antes de 2859, 1994–2016 | Liberado. Nenhum hunk fora das âncoras no diff fornecido. `x_gabarito_e_limites_do_motor.md:55–63` |

### Controles e fila

- **Triagem.** Em memória, o A1 original deu **1.740/0** a 5 h e **1.500/240** a 6 h. A2 passou com célula regenerada e falhou com editada. A3 deu **240 desde 08h** com janela e **300 desde 07h** sem ela. A4 lê a decisão vigente no espelho. A5 deu **60 min de HE50** no legado e sinalizou o `None` injetado na fatia elegível. A6 segue aberto no acervo. POST, lavra e revogação em Django [nao verificado]. `app/ponto/tests/test_par_pelo_turno_v6_volta12.py:49,109,153,179` · `app/ponto/services/espelho.py:943–950` · `app/ponto/services/fechamento.py:479–484,1045–1067`
- **Dia e faixa.** Na matriz em memória, o segundo par foi para **D** só com feriado em D e vão de 5 h, inclusive com os dois dias feriados. Nos demais casos foi para **D+1**, inclusive a 6 h exatas e no controle com folga. Um par deu HE **120/120**. Dois e três pares disjuntos no mesmo dia deram **240/0** e **360/0**, com uma faixa por jornada. No turno `19h–07h`, pausa de 30 min deu **T690/N390/HE120+90**. Abaixo do piso, 10 min deram **T720/N420/HE120+120**. A 26 h o par fechou com C9 e HE zero. A 26 h + 1 s separou. Duas passagens da mesma sonda deram resultado igual. `app/ponto/turnos.py:434,526,572–575,1510–1525` · `app/ponto/motor_calculo_v2.py:2179–2196,2937–2967,3142–3171`
- **Campos e leitores.** Cartório e fábrica dão a versão pela competência empresarial. O juiz dá PKs, dia, pausa e C9. O motor leva instantes locais à partição, converte trechos em minutos e publica pontas em segundos. Calculador e `DiaPago` leem dia financeiro e rubricas e convertem para horas. Espelho e Gestão leem ponta arredondada e decisão vigente. O relógio da ata e o realizado civil do espelho têm outra fonte. A contribuição por par tem prova em teste. DSR e saldo mensal vão pelo ajuste. Igualdade das lavras, impacto completo 11/12 e paridade 08–10 e demais motores contra a main [nao verificado]. `app/core/regua_cct.py:428–445` · `app/ponto/turnos.py:43–83` · `app/ponto/motor_calculo_v2.py:2142–2177,3172–3178` · `app/ponto/calculador/alimentacao.py:561–578` · `app/ponto/services/dia_pago.py:225–233,399–419` · `app/ponto/services/espelho.py:620,684,802,949` · `app/ponto/services/he_pendente_lavrado.py:69–110`
- **FILA 1 · 10→11.** Reproduzi **480/240** para `19h–23h / 03h–07h` quando outubro admite os dois pares. Crédito único daria **480/0** nesse lote. A sessão dispensou mecanismo. A sonda cobre a geometria observada nas empresas 1–4, com zero vãos de até 6 h no corte observado. Conciliação dos quatro PKs com o pago, cortes fora da amostra, par legado separado pelo teto e dezembro completo [nao verificado]. `x_medida_da_virada.txt:3–25` · `x_decisao_da_lei.md:25–34` · `app/ponto/motor_calculo_v2.py:2937–2967`

## 14/12 03:54 · sessao 45ed98bd09e2 · PAR-PELO-TURNO · verificador · origem=Code

RESUMO: bloqueia 5 | fila 3 | proximo: vetar o TXT parcial e provar a emissão pelas duas portas | onde: app/folha/views.py:194

**BLOQUEIA**

1. **O POST pode entregar um TXT parcial.** Depois de um selo verde, falha a consulta de HE ou de previsto do colaborador A. **Gerar TXT** deveria recusar a emissão inteira. O recálculo omite A, a comparação alcança só quem sobrou e o registro aceita o selo anterior. Na sonda em memória, o montador e o conferidor aceitaram só a matrícula B. A omissão silenciosa nesse ramo é nova. `app/ponto/services/fechamento.py:1049–1072` · `app/folha/views.py:194–247` · `app/folha/porta_export.py:1536–1556` · `x_diff_producao.txt:1`
2. **O regerador pode congelar 8 h de HE100 já revistas para 0 h.** A Gestão grava a decisão antes da relavra. O POST barra essa divergência, mas `regerar_txt_dominio --aplicar` monta pelo mensal ainda em 8 h e aceita o selo anterior. Deveria aguardar a relavra e emitir 0 h. A main já montava pelo gravado. O veto novo impede a relavra elegível depois da entrega. `app/ponto/portas/he.py:231–255` · `app/folha/views.py:235–247` · `app/folha/management/commands/regerar_txt_dominio.py:119–159` · `app/folha/export.py:826–850` · `app/ponto/services/fechamento.py:1214`
3. **O veto do misto alcança o dia legado.** Em 11 paga sem TXT, um fato novo acrescenta 4 h num dia Comercial de quem também teve dias no 12x36 atual. **Recalcular** deveria gravar as 4 h do Comercial e preservar a fatia elegível. O veto por colaborador mantém o dia em 0 h e bloqueia mensal, diária e ajuste inteiros. A revogação da Gestão já consulta o vínculo do dia. O veto integral é novo. `x_decisao_da_lei.md:7` · `app/ponto/views.py:1276` · `app/ponto/services/fechamento.py:1046–1047,1187–1216` · `app/ponto/portas/he.py:547–556`
4. **O DP pode ficar sem aviso.** No recálculo de 11, falha a foto de HE e o previsto fica indisponível nos 31 dias. A regra pede preservar a lavra e publicar motivo, batidas e escala. A sonda em memória reproduziu `ValueError` antes da primeira Pauta, porque o prefixo repetido deixa até o item de escala sem espaço. A retentativa recebe o mesmo texto. O lote segue e o DP recebe zero avisos nesse caso novo. `app/ponto/services/fechamento.py:1047–1072` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:70–80` · `app/pautas/services.py:145–166`
5. **O retry ainda pode deixar registro sem `NOVO`.** Em 10 legada, `--aplicar` confirma o TXT com `0150=50` e falha no arquivo. Se o gravado mudar para `100` antes do retry, o comando deveria recuperar o primeiro `NOVO` pelo hash. Na sonda em memória, ficaram dois registros e só o `NOVO` de `100`. A recuperação cobre entregue elegível e conteúdo idêntico. A main escrevia o arquivo antes do registro. `app/folha/management/commands/regerar_txt_dominio.py:100–105,119–174` · `x_diff_producao.txt:1`

**Matriz, travas e prova.** Em 08–10, o recálculo comum segue L, com G na 09 que tem TXT vigente. Em 11+, V alcança mensal, diária e ajuste do elegível, com o excesso do misto acima. Ata segue a porta própria e admite fato novo. `RetratoFolha`, foto da Gestão e TXT aplicam o veto pela empresa. Aprovação e reabertura alteram carimbos. A restauração comum conserva a guarda histórica. O avulso protege a última prova empresarial do pagamento, e o publicador trava Empresa antes de Colaborador e lote. O POST mantém Empresa até registrar e desfaz aprovação e trilhas na recusa final. O recálculo comum lê antes da trava de escrita. `app/ponto/services/fechamento.py:39,1187–1223,1715–1837` · `app/ponto/services/cartorio.py:1316–1335` · `app/folha/management/commands/lavrar_retrato_folha.py:68–88` · `app/ponto/services/he_pendente_lavrado.py:229–248` · `app/holerite/views.py:1172–1209` · `app/holerite/management/commands/processar_lote_holerite.py:137–156` · `app/folha/views.py:104,137,290–301`

O motor publica dia, base, estado e resposta de HE. Espelho, Gestão e ponta pequena consomem a publicação. A foto vazia `{}` vale como resposta. O selo mede dias, versão e ausência de medida, e o teto elegível recalculado fica como diagnóstico. Os REDs novos usam relógio congelado e constantes de regra, como `300−240=60 min` e `30+30=60 min`. O esperado alterado no diff é a contagem B1 de 109 para 110 ocorrências. Os testes cobrem o segundo dia ausente, a divergência simples no POST, o último holerite, o Comercial puro, a Pauta curta e o retry idêntico. Django/PostgreSQL, corridas reais e impacto em produção de 11/12 [nao verificado]. `app/ponto/motor_calculo_v2.py:1688–1728,2162–2175` · `app/ponto/services/espelho.py:729,799–804` · `app/ponto/services/he_pendente_lavrado.py:90–109` · `app/folha/porta_export.py:376–402,673–688,1538–1556` · `app/ponto/tests/test_par_pelo_turno_v6_volta12_portas.py:69,172,218,255,281,327` · `app/core/tests/test_medida_turno_do_par.py:30`

**FILA 3.** O140 ainda veta em bloco e omite falhas na colheita manual. O registrador aceita competência e valor arbitrários com layout válido, reproduzido em memória, com produtor real desses bytes [nao verificado]. A aprovação anterior à saída por TXT vazio segue legada. `app/ponto/services/dia_pago.py:737–743` · `app/ponto/management/commands/apurar_furo_da_exportada.py:109–113` · `app/folha/porta_export.py:1550–1556` · `app/folha/views.py:253–269` · `x_triagem_da_volta_anterior.md:5`

## 14/12 03:53 · sessao b699e57d64e2 · COBPARC-FUROS-LEITOR-PARCIAL · leitura · origem=Code

RESUMO: achado REDESENHAR | proximo: fechar uma evidência factual e uma precedência para a janela com parcial | onde: app/folha/causas.py:92

O disparo por `onde:` não ocorreu: c6d aponta `fechamento.py` e c7 aponta `causas.py`. A decisão responde à consulta expressa. Repetição das mesmas falhas na suíte inteira [nao verificado]. `CLAUDE.md:212–219` · `x_2_laudo_c6d.md:1` · `x_1_laudo_c7.md:1` [nao verificado]

| c7 | Main na mesma janela, produtor e decisão |
|---|---|
| **1. CADASTRO encobre órfã** | **Bloqueia.** A main excluía as duas parciais e publicava a órfã. A obra cria o retorno que a omite. Aprovação do DP produz a parcial com ou sem período, a geração produz trabalho sem ata e o cartório lavra a sobra. A correção preserva `3/0`, `indeterminado` e muda dica/hash. `x_5_causas_na_main.txt:39–43,60–82` · `app/ponto/views.py:2857–2875` · `app/ponto/portas/celula.py:1038–1044` · `app/ponto/services/cartorio.py:773–806` · `app/folha/causas.py:92–106,149–155` |
| **2. Zero lavrado na janela** | **Bloqueia.** Na combinação descrita, a main ficava sem previstos. A obra publica zero para a janela, embora a guarda só conte previstos. O leitor produz `sem_celula` e projeta zero na folga cuja célula ainda está sem ata. A correção muda dica/hash. `x_5_causas_na_main.txt:39–42,58–66,84–90` · `app/escala/services/leitor_celula.py:517–528,549–559` · `app/folha/causas.py:149–172` |
| **3. “Nenhuma falta” e “nenhuma célula missing”** | **Bloqueia no misto.** Os literais vêm da main. Na janela de parcial dispensada, órfã e falta aprovada, a main ficava em `sem_previsao_escala`. A aprovação produz `falta`, que fica fora dos previstos. Na variante agregada, a main já podia dizer “nenhuma célula missing” com `missing` fora dos previstos. A correção muda dica/hash. `x_5_causas_na_main.txt:39–43,60–90` · `app/escala/utils.py:1329–1340` · `app/folha/causas.py:156–172` · `app/folha/tests/test_causas.py:890–904` |
| **4. “1 de 2 sem batida”** | **Bloqueia.** As duas parciais ficavam fora na main. A aprovação e a lavra produzem uma parcial furada e outra dispensada, ambas sem batida. A obra reutiliza a frase com um numerador que conta apenas dias **com furo** e sem sinais. Vale também para `dias_trocados`. Corrigir o recorte muda dica/hash. `x_5_causas_na_main.txt:39–43,100–108` · `app/escala/utils.py:1352–1378` · `app/folha/causas.py:64–85,175–184` |
| **5. Órfã vira trabalho em folga** | **Bloqueia quando a parcial abre o ramo. Fila no legado sem parcial.** A batida avulsa tem produtor e pode ter zero realizado lavrado. Com furo comum e sem precedência superior, a main já publica a mesma acusação. Com furo só da parcial, a obra abre esse caminho. A inferência é estrutural, do leitor mensal. A sobra é dado de BATIDA. Corrigir a causa também muda pílula e tipo no Retrato. `app/ponto/registro_batida.py:221–229` · `app/escala/utils.py:1961–1983,2198–2218` · `x_5_causas_na_main.txt:93–108` · `app/folha/causas.py:175–184` · `app/folha/retrato_folha.py:267–291,416–427` · `app/docs/LEIS.md:124` |

O POST de recálculo chega à grade mensal, ao classificador e ao JSON gravado. Lista e lote leem causa e dica. O Retrato lê a causa para tipar linhas já retidas. Minutos, valores, retenção e TXT têm entradas próprias. O pior efeito comum é mudar o **hash do gravado**, inclusive em exportada fora da guarda. A Pauta DP compara campos que excluem esse JSON. Ocorrência em produção [nao verificado]. `app/ponto/views.py:1250–1276` · `app/ponto/services/fechamento.py:39–53,613–624,1259–1260,1292–1331,1413` · `app/templates/ponto/_fech_linha.html:29–32` · `app/templates/ponto/_fech_lote.html:8` · `app/folha/retrato_folha.py:416–427` · `app/folha/export.py:838–855,1093–1098` · `app/ponto/portas/regen_exportada.py:56–90` · `app/ponto/management/commands/aplicar_09_corte_b.py:71–78`

Pelo PRINCÍPIO, fica em **fila** a ata montada sem `minutos_realizados`: o escritor atual sempre preenche o campo e produtor histórico dessa forma [nao verificado]. Retirar o insumo do juiz em memória também fica em fila, pois o leitor o entrega em todo dia que entra em previstos. A folga de template tem produtor. A lacuna é o RED que injeta `trabalha=False`. `CLAUDE.md:162–170` · `app/ponto/services/cartorio.py:773–775` · `app/escala/services/leitor_celula.py:527–567` · `app/ponto/portas/celula.py:1038–1044` · `app/folha/tests/test_causas.py:607–638`

**Entrega.** A cópia já conta uma vez cada dia elegível de parcial com furo lavrado, separa CADASTRO e exclui folga pelo juiz. O alvo registrado é **23 dias omitidos entre 52 previstos, 11–22 colaboradores**. A sonda anterior registrou **8 dias com troca de palavra**. O trecho de `x_8` termina antes do resultado mensal e a recuperação dos 23 pela c7 em produção [nao verificado]. A c7 relata **9.520** comparações sem parcial com JSON idêntico e **34** testes em memória. `x_7_linha_backlog.md:1` · `x_4_lei.md:21–23` · `x_8_medida.txt:40` · `x_1_laudo_c7.md:15–20` · `app/folha/causas.py:41–54`

| Opção | Diff estimado e efeito |
|---|---|
| **a. Frase a frase** | Pequeno e espalhado. Preserva a dica detalhada. Fecha 1–4 e a frase do 5, com a pílula `dias trocados` ainda sem lastro. Mantém os cruzamentos de precedência da c6d. `app/folha/causas.py:92–184` |
| **b. Contagens e precedência única** | Médio, concentrado no classificador. Fecha 1–5 no misto. Troca os selos de redação e as pílulas inferidas de `falta`/`dias trocados`. A dica perde a prosa da régua, casadas, dispensas, pendências e a explicação dos 240 minutos. Os 240 continuam como prova pela ata. Atende ao MENOS-E-MAIS ao reaproveitar os fatos lavrados e retirar conclusões por ramo. `CLAUDE.md:175–179` · `app/folha/causas.py:55–184` · `app/folha/tests/test_causas.py:640–686` |
| **c. Só contagem e frase fixa** | Menor, com ajuste de tela se o subtotal precisar aparecer sob `sem_furo`. Elimina as frases de 2–5, deixa a inferência da pílula do 5 se conservar a causa e mantém 1 aberto. Reabre a perda de órfã e sem ata da c6d e a incoerência de `sem_furo` se reaproveitar a causa legada com contador positivo. `x_2_laudo_c6d.md:6–7` · `x_4_lei.md:21–23` · `app/templates/ponto/_fech_linha.html:29–32` |

**DECISÕES da próxima volta**

1. **Universo e compatibilidade.** `app/folha/causas.py` e `app/folha/tests/test_causas.py`. Selecionar pelo juiz e conservar a saída da main byte a byte sem parcial elegível. **RED:** pela geração do template, aprovar parcial em folga junto de cinco comuns furados e exigir JSON legado `5/5`, `adesao_zero`. **Mutante:** retirar o juiz da seleção. `app/folha/causas.py:41–54` · `app/folha/tests/test_causas.py:607–638`
2. **Uma evidência no misto.** Mesmos arquivos. Texto único **E**: `Previstos P | Previstos com furo de batida F (parciais com período FP) | Dias do vínculo sem apuração A (previstos AP) | Dias do vínculo com órfã O | CADASTRO C parciais sem período (CA com marco apagado)`. Contar dias sem célula ou ata em **A**, com o subconjunto previsto em **AP**. **RED:** pela lavra e pelo leitor, cruzar parcial dispensada, CADASTRO apagado, trabalho sem ata e órfã em folga. Exigir `3/0`, `indeterminado`, `AP=1`, `O=1`, `C=CA=1`. **Mutante:** omitir `O` quando `CA>0`. `app/escala/services/leitor_celula.py:517–567` · `app/folha/causas.py:81–106,149–155`
3. **Limite do pouso.** `app/ponto/services/fechamento.py` e `app/folha/tests/test_causas.py`. Restringir a nova projeção gravada às competências abertas, usando a detecção de exportadas existente. **RED:** recálculo de exportada fora da guarda com parcial elegível e demais entradas fixas conserva JSON e hash. **Mutante:** gravar a projeção nova também nessa exportada. `CLAUDE.md:189–192` · `app/ponto/services/fechamento.py:728–749,1323–1328,1413` · `app/ponto/portas/regen_exportada.py:56–74`

A tabela da decisão 2 é de **primeira condição satisfeita**. A régua usa os seis mapeamentos existentes. `app/folha/causas.py:13–20,122–184`

| Causa | Condição | Texto |
|---|---|---|
| Legada | Grade ausente, isenção ou janela sem parcial elegível | Main byte a byte |
| `sem_previsao_escala` / `sem_escala` | Previstos sem duração nem marcos e `AP=0`, com / sem órfã | E |
| `DA_REGUA[classe]` | Classe reconhecida no vínculo de referência | E |
| `adesao_zero` | Todos os previstos com furo, sem casada, órfã, pendência ou realizado positivo nesses dias, sem órfã na janela e sem fase parcial | E |
| `escala_fase_nao_declarada` | Fase lavrada em previsto e há furo ou fase na parcial | E |
| `indeterminado` | `F=0` e `CA>0` ou `AP>0` | E |
| `orfa_isolada` | `F=0` e uma ou duas datas com órfã | E |
| `sem_furo` | `F=O=0` e realizado positivo lavrado | E no JSON, traço na lista |
| `indeterminado` | Demais casos, inclusive furo com órfã em folga | E |

**DECIDIDO PELA LEI 7b e L-061/L-088/L-099 — REDESENHAR a montagem mensal da janela com parcial | contestável.** `CLAUDE.md:162–179,218–221` · `app/docs/LEIS.md:97,122–124`

## 14/12 03:52 · sessao fdcd9092ade4 · DP-LOTE-SEM-TRAVA · construtor · origem=Code

RESUMO: achado 1 | proximo: Code rodar o RED-CERTO no PostgreSQL | onde: app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:288

As quatro corridas conferem o estado persistido e a resposta antes de validar a ordem da trava. A espera continua sendo comprovada pelo `pg_blocking_pids`. A entrega altera apenas o teste e o patch 07. [Teste](/home/ronald/wt-codex-dp-lote-sem-trava-034802/app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:90) · [Patch 07](/home/ronald/wt-codex-dp-lote-sem-trava-034802/app/mutantes_c12/07-grava-linha-inteira.patch:5) [nao verificado]

**Primeira queda prevista com a main `034d5cce2`** [nao verificado]

- `test_aprovacao_ganha_do_lote` cai na comparação da decisão persistida. O lote sobrescreve a aprovação e seu autor com a rejeição do DP. [Teste:252](/home/ronald/wt-codex-dp-lote-sem-trava-034802/app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:252) [nao verificado]
- `test_lote_ganha_da_aprovacao_antes_de_gravar` cai na consulta da batida de saída. A aprovação cria a batida enquanto o lote está pausado, e a gravação do lote deixa a batida órfã. [Teste:271](/home/ronald/wt-codex-dp-lote-sem-trava-034802/app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:271) [nao verificado]
- `test_dst_ganha_do_lote_com_descricao_relida` cai na comparação da descrição. O lote grava a descrição que leu antes de o DST acrescentar o motivo da rejeição automática. [Teste:288](/home/ronald/wt-codex-dp-lote-sem-trava-034802/app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:288) [nao verificado]
- `test_lote_recusa_troca_de_dono_entre_leitura_e_trava` cai na comparação da linha inteira. A gravação do lote repõe o dono antigo. [Teste:312](/home/ronald/wt-codex-dp-lote-sem-trava-034802/app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:312) [nao verificado]
- `test_avisos_so_saem_no_commit_real` ainda cai no `assert_not_called` do push. A main envia o aviso antes do commit externo. [Teste:378](/home/ronald/wt-codex-dp-lote-sem-trava-034802/app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:378) [nao verificado]

**Mutante 07.** O patch grava todos os campos concretos exceto a PK apenas na rejeição do DP. `motivo_rejeicao` continua em `update_fields`, preservando a condição do savepoint no sinal. Em `test_avisos_so_saem_no_commit_real`, um savepoint libera a trava da leitura para a segunda conexão editar `saida_informada` antes da gravação. A comparação após o commit derruba o mutante se ele repuser a saída antiga. [Patch:9](/home/ronald/wt-codex-dp-lote-sem-trava-034802/app/mutantes_c12/07-grava-linha-inteira.patch:9) · [Sinal:202](/home/ronald/wt-codex-dp-lote-sem-trava-034802/app/ponto/signals.py:202) · [Teste:366](/home/ronald/wt-codex-dp-lote-sem-trava-034802/app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:366) · [Asserção:380](/home/ronald/wt-codex-dp-lote-sem-trava-034802/app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:380) [nao verificado]

A sintaxe Python, o `git diff --check` e a aplicabilidade do patch passaram nas checagens locais. Execução da suíte, quedas na main e morte do mutante em PostgreSQL [nao verificado]. [Teste](/home/ronald/wt-codex-dp-lote-sem-trava-034802/app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:1) · [Patch](/home/ronald/wt-codex-dp-lote-sem-trava-034802/app/mutantes_c12/07-grava-linha-inteira.patch:1) [nao verificado]

## 14/12 03:47 · sessao 98fea2989b8b · COBPARC-FUROS-LEITOR-PARCIAL · verificador · origem=Code

RESUMO: bloqueia 5 | fila 4 | proximo: corrigir a evidência mensal e repetir os REDs pelo leitor | onde: app/folha/causas.py:149

**BLOQUEIA**

1. **CADASTRO ainda encobre a órfã.** Parcial dispensada, parcial sem período com marco apagado, trabalho sem ata e órfã em folga dão **3 previstos, 0 furos, `indeterminado`**. A frase informa a ata ausente e o CADASTRO, mas perde a órfã. Dá para preservar a precedência do CADASTRO e publicar os dois fatos exigidos. `app/folha/causas.py:92–106,149–155`
2. **O zero extrapola a apuração.** Parcial dispensada, data `sem_celula` e folga sem ata ainda dão “Zero minuto realizado lavrado na janela”. A guarda olha `prev`, enquanto a soma usa `uteis`, onde o leitor preenche zero nessas datas. `app/escala/services/leitor_celula.py:517–527,549–559` · `app/folha/causas.py:41–50,92,152–167`
3. **“Nenhuma falta” contradiz falta aprovada.** Parcial dispensada, órfã em folga e dia lavrado como `falta` dão `orfa_isolada` com essa afirmação. O produtor distingue falta decidida de furo, e o classificador exclui `falta` de `prev`. “Nenhuma célula missing” também omite o recorte dos previstos, como mostra a variante com ausência agregada e marco apagado. `app/escala/utils.py:1329–1340` · `app/folha/causas.py:41–54,156–172` · `app/folha/tests/test_causas.py:890`
4. **O numerador de “sem batida” omite o recorte do furo.** Com uma parcial furada e outra totalmente dispensada, ambas sem batida, sai “1 de 2 dia(s) previsto(s) sem batida”. O **1** conta o dia **com furo e sem batida**. O mesmo recorte falta em `dias_trocados`. `app/folha/causas.py:64–85,177–184`
5. **Órfã em folga vira trabalho sem prova.** Uma batida avulsa em folga, com zero realizado lavrado, já produz “1 dia trabalhado em folga”. A condição e o comentário afirmam mais do que a ata demonstra. `app/escala/utils.py:1961–1983,2198–2218` · `app/folha/causas.py:177–182`

**Conferência**

- O item 2 da c6d passou com uma ponta pendente e duas órfãs, salvo a variante 1 acima. O item 3 passou também sob a régua e com duas parciais em CADASTRO, só uma apagada. A nova frase de `sem_escala` e `sem_previsao_escala` descreve os previstos da grade. Todo dia de `prev` traz o insumo pelo produtor mensal. Retirá-lo em memória deu `KeyError`, que o fechamento converteria em `None`. `app/folha/causas.py:92–106,122–155` · `app/escala/services/leitor_celula.py:517–567` · `app/ponto/services/fechamento.py:1323–1328`
- Da c6 à c7, `orfa_isolada` passa a `indeterminado` no cruzamento com dia sem ata. Sem marcos nem duração, `sem_escala` e `sem_previsao_escala` também podem ceder a `indeterminado` ou ao veredito da régua/fase. Lista e lote mudam a pílula, o Retrato muda o tipo de linhas já retidas por `furo_espelho`, e o hash lê o JSON inteiro. `app/folha/causas.py:122–161` · `app/templates/ponto/_fech_linha.html:29–32` · `app/templates/ponto/_fech_lote.html:8` · `app/folha/retrato_folha.py:267–291,416–427,1171–1174,1254` · `app/ponto/portas/regen_exportada.py:56–74`
- Sem parcial elegível, **9.520** comparações em memória deram JSON idêntico à main reconstruída do diff. Minutos, valores, retenção e TXT seguem por entradas próprias. `app/folha/causas.py:41–184` · `app/ponto/services/fechamento.py:1292–1331` · `app/folha/export.py:802–850,1093–1098`

**FILA**

- Seguem o JSON de exportada com trilha, a ata antiga sem `minutos_realizados` e a geração da folga pelo template fora do RED. `app/ponto/services/fechamento.py:1326,1413` · `app/ponto/portas/regen_exportada.py:284–313` · `app/escala/services/leitor_celula.py:554` · `app/folha/tests/test_causas.py:493–574`
- Nos **34 testes em memória**, os quatro reescritos morreram pelo alvo: `c3h_r` retirou o subtotal, `c6_10_r` retirou a guarda, `m07_r` retirou a prioridade do CADASTRO e `m08_r` restaurou `realizado_zero` com ponta pendente. Sobreviveram dois mutantes adicionais: contar presença em vez de quantidade de dias sem ata e omitir esse fato só na saída da régua. Os patches antigos, a suíte Django/PostgreSQL e a incidência em produção ficam [nao verificado]. `app/folha/causas.py:92–106,134–170` · `app/folha/tests/test_causas.py:143–153,220–306`

## 14/12 03:46 · sessao c8ff49a9dfdb · DP-LOTE-SEM-TRAVA · verificador · origem=Code

RESUMO: bloqueia 2 | fila 3 | proximo: corrigir a inversão de travas do lote e fazer o RED medir a perda da descrição | onde: app/ponto/services/regularizacao.py:104

### BLOQUEIO

- **B1 — Ciclo novo com o lote, em porta de produção.** O lote segura **Colaborador → Disputas → Chamados** e espera a **Justificativa**. A regularização de retorno grava a mesma **Justificativa** dentro de um `atomic` e, pelo receiver, pode pedir **Empresa → Colaborador**. Há ciclo em dia com célula apta a julgamento. Na main, o `UPDATE` do lote em autocommit liberava a linha antes do receiver, e o lote não chegava ao `UPDATE` segurando o colaborador. O efeito demonstrável é o aborto do item ou do julgamento que perder o deadlock. Ocorrência em produção, dinheiro errado, exportada alterada e corrupção silenciosa por esse ciclo [nao verificado]. `app/docs/BACKLOG.md:2488` · `app/ponto/services/justificativa.py:348` · `app/ponto/views.py:3464` · `app/ponto/services/regularizacao.py:87` · `app/ponto/services/regularizacao.py:104` · `app/ponto/signals.py:203` · `app/ponto/services/cartorio.py:1064` · `app/ponto/services/cartorio.py:1090`
- **B2 — O RED exigido pelo corte falha antes de medir a descrição.** Em `test_dst_ganha_do_lote_com_descricao_relida`, a main pode esperar no `UPDATE` da justificativa. O helper exige que a espera seja no `FOR NO KEY UPDATE` do colaborador e falha antes da comparação da descrição, do carimbo e do autor. O mutante 02 chega à asserção de estado porque conserva a trava do colaborador. É lacuna do selo, sem escrita em produção. `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:213` · `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:271` · `x_red.txt:3` · `x_red.txt:5`

### FILA

- **F1 — Escritores legados ainda podem desfazer decisões.** O POST do app lê `pendente` e faz `save()` integral, podendo repor silenciosamente a versão que leu antes da decisão. Admin edita a linha, retorno e triagem podem repor `pendente`, materialização pode aprovar uma terminal, e batida web/sincronizada ainda têm rejeições próprias com leitura anterior ao `save`. São portas de produção preexistentes. Dinheiro errado e alteração de exportada por essas corridas [nao verificado]. `app/api/views.py:1950` · `app/ponto/admin.py:18` · `app/ponto/services/regularizacao.py:100` · `app/ponto/services/triagem_batida.py:263` · `app/ponto/services/triagem_batida.py:602` · `app/ponto/services/entrada_sincronizada.py:42` · `app/ponto/services/justificativa.py:525` · `app/ponto/services/justificativa.py:561`
- **F2 — Efeito novo na rejeição avulsa.** A avulsa passou a recusar troca de dono e a preservar a decisão quando o julgamento falha dentro do savepoint. O compartilhamento do escritor atende K2. Esse efeito adicional alcança uma porta real, com dano financeiro, de exportada ou de integridade [nao verificado]. `app/ponto/urls.py:43` · `app/ponto/services/justificativa.py:357` · `app/ponto/services/justificativa.py:461` · `app/ponto/signals.py:202`
- **F3 — Selos de forma.** O 01 morre pela presença do `FOR UPDATE`. O 07 exige os cinco `update_fields`, mas o patch também muda a automática e desativa a condição do savepoint no DP. As quedas do 07, portanto, medem mais de um efeito. O 10 mede persistência no mutante, enquanto o RED da main exige `in_atomic_block`. São limitações de teste, sem produtor de dano em produção. `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:254` · `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:424` · `app/ponto/signals.py:202` · `x_mutantes.txt:66` · `x_red.txt:10`

### Respostas 1–9

1. **Decisão e edição.** O lote respeita aprovação e auto-rejeição DST já gravadas. Relê `pendente` sob trava, preserva a descrição editada e recusa a troca de dono detectada na releitura. Uma edição do mesmo dono pode mudar o conteúdo que o DP tinha visto, pois a porta confere dono e estado, sem conferir versão. O caminho que ainda pisa na decisão é o escritor legado de F1. `app/ponto/services/justificativa.py:327` · `app/ponto/services/justificativa.py:348` · `app/api/views.py:1950`

2. **Campos e leitores.**

   | Campos | Quem escreve e quem lê |
   |---|---|
   | `status` | Criação web/app/cron põe pendente. DP aprova, materializa ou rejeita. DST e batida rejeitam. Admin, retorno e triagem também escrevem. Fila, histórico e portas de decisão leem o estado. Folha e grade usam especificamente `aprovada` como abono. `app/ponto/views.py:1715` · `app/api/views.py:1960` · `app/ponto/management/commands/processar_alertas_turno.py:394` · `app/ponto/views.py:1788` · `app/api/views.py:2045` · `app/ponto/services/fechamento.py:871` · `app/escala/utils.py:1319` |
   | `aprovada_por`, `aprovada_em`, `motivo_rejeicao` | Aprovações e materialização carimbam autor/hora. Rejeições do DP também carimbam e escrevem motivo. O painel lê autor/hora como **decisão**. Cartório lê a hora como fato novo, e histórico e follow-up leem o motivo. Na automática, o motivo entra na descrição e os carimbos ficam como estavam. `app/ponto/views.py:1875` · `app/ponto/services/justificativa.py:232` · `app/ponto/services/justificativa.py:327` · `app/ponto/services/justificativa.py:561` · `app/templates/ponto/partials/painel_justificativa.html:29` · `app/ponto/services/cartorio.py:413` · `app/chamados/utils.py:13` |
   | `descricao`, `atualizado_em` | Web, app, cron, retorno, triagem e admin escrevem descrição. DST e batida anexam o motivo automático. Painel e API exibem o texto. `auto_now` acompanha os saves integrais e os parciais que incluem o campo. A fila usa o horário no contador de decididas hoje, enquanto o cartório o lê como fato novo. A auto-rejeição DST continua fora desse contador por si só. `app/ponto/views.py:1705` · `app/api/views.py:1955` · `app/ponto/services/justificativa.py:371` · `app/ponto/models.py:184` · `app/ponto/views.py:1817` · `app/ponto/services/cartorio.py:413` |
   | `data_turno`, `colaborador` | Web/app/cron/retorno/triagem preenchem na criação e o admin pode editar. Fila, API, cartório e folha leem dono/dia. A trava lê também `chamado_origem`; o aviso usa o colaborador da linha decidida. `app/ponto/views.py:1715` · `app/api/views.py:1960` · `app/ponto/admin.py:18` · `app/ponto/services/justificativa.py:136` · `app/ponto/signals.py:203` · `app/ponto/services/fechamento.py:871` |

   O save integral anterior regravava descrição, dono, data, tipo, saída informada, batidas e origem. São campos com leitores, mas a rejeição do DP não lhes atribuía valores novos. A escrita parcial conserva os cinco campos da decisão, inclusive `atualizado_em`. `app/ponto/models.py:140` · `app/ponto/models.py:171` · `app/ponto/services/justificativa.py:336` · `app/ponto/services/justificativa.py:535`

3. **Ordem e duração.** Aprovações, lote e DST canônico seguem Colaborador → Disputas → Chamados → Justificativa. O POST web de justificativa pega o dono primeiro. O risco `Justificativa → cartório → Colaborador` vale para retorno e para edição do admin quando o save mantém a linha travada. No POST de justificativas do app, o save integral é o risco demonstrado. Cron de alerta cria ou reutiliza a linha e vincula depois. Outro ciclo específico com cron ou batida [nao verificado]. O lote segura travas por item até o commit externo, incluindo o julgamento síncrono. Os avisos do lote ficam depois da liberação. Duração em produção [nao verificado]. `app/chamados/models.py:3201` · `app/ponto/services/justificativa.py:167` · `app/ponto/services/justificativa.py:377` · `app/ponto/views.py:1637` · `app/api/views.py:1958` · `app/ponto/management/commands/processar_alertas_turno.py:394` · `app/ponto/views.py:1983`

4. **Savepoint.** Entra no `post_save` da rejeição parcial do DP, lote e avulsa, se já houver transação e o cartório não estiver julgando. Aprovação, automática, save integral do admin/API, Batida e Ausência seguem sem esse savepoint. A proteção é necessária para o SQL do lote. O cartório já tem `atomic` próprios, mas a primeira leitura de `CelulaDia` vem antes deles. Também pode adiar a lavra em `on_commit` e agendar recálculo mensal pela célula. Rollback do savepoint descarta callbacks registrados nele. O lote ganhou leituras de trava e comandos de savepoint. Os ramos de Batida/Ausência seguem sem SQL adicional introduzido pelo receiver. Teto medido [nao verificado]. `app/ponto/signals.py:97` · `app/ponto/signals.py:167` · `app/ponto/signals.py:198` · `app/ponto/services/cartorio.py:2418` · `app/ponto/services/cartorio.py:2435` · `app/ponto/services/cartorio.py:2492` · `app/ponto/services/fechamento.py:2211` · `app/chamados/services/trava_do_colaborador.py:19`

5. **Falha e avisos.** Exceção que sai do `atomic` desfaz o item, preserva os anteriores e deixa o lote seguir. O DP vê contagem e último erro, com `aviso` se houve sucesso parcial e `erro` se nenhum item foi rejeitado. SQL engolido no savepoint desfaz o julgamento e mantém a rejeição, com erro registrado e sucesso para o DP. Cada PK aceito agenda uma tentativa de Web Push e FCM depois do commit, com o mesmo título, corpo e tipo da main. Agora uma exceção no Web Push permite tentar FCM. Entrega ao aparelho [nao verificado]. `app/ponto/services/justificativa.py:348` · `app/ponto/signals.py:102` · `app/core/observ.py:86` · `app/ponto/views.py:1937` · `app/ponto/views.py:1975`

6. **Testes e mutantes.** Além de B2 e F3, na main os REDs de aprovação também passam primeiro pelo selo de ordem. Troca de dono, repetido, decidida/inexistente/inválida, commit, falha por canal e erro no segundo item têm asserções de efeito. Os mutantes **02** ferem estado/descrição, **03** ordem, **04** a linha após troca de dono, **05** o primeiro commit antes do segundo item, **06** o aviso antes do commit, **08** a deduplicação, **09** a classificação e **10** a persistência após SQL. O anexo informa 500 testes verdes na candidata, nove falhas esperadas e os dez mutantes vermelhos. Tracebacks e cobertura da suíte inteira do repositório [nao verificado]. `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:213` · `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:285` · `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:307` · `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:339` · `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:370` · `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:429` · `x_red.txt:2`

7. **Escritor e nomes.** Há um escritor para as três portas do recorte e o mesmo juiz do dia. O `exists()` só separa inexistente de decidida. A função pública preserva o retorno de PKs usado por chamadores e por teste. A privada entrega também o dono ao lote. A lápide continua verdadeira para o fecho DST, e seria falsa se lida como exclusividade sobre toda rejeição automática, dadas as duas portas legadas de batida. `app/ponto/services/justificativa.py:112` · `app/ponto/services/justificativa.py:327` · `app/ponto/services/justificativa.py:353` · `app/ponto/tests/test_justificativa_encerra_origem.py:530` · `app/chamados/reconciliador.py:657` · `app/ponto/services/triagem_batida.py:602` · `app/ponto/services/entrada_sincronizada.py:42`

8. **Corte.** O diff fornecido limita produção a três arquivos. Admin, API, cron, repasse e FCM do repasse ficaram fora. Os concorrentes mantidos no teste são a aprovação avulsa e o escritor DST, com duas conexões e cartório simulado nas corridas. A extensão à avulsa está em F2 e o RED semântico que falta está em B2. Identidade Git da cópia, diff independente contra a base e aplicação dos arquivos em `logs/` [nao verificado]. `x_diff.patch:1` · `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:48` · `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:124` · `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:242` · `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:271`

9. **Folha e exportada.** A rejeição `pendente → rejeitada` mantém o conjunto de abonos, que lê `aprovada`. A célula pode mudar pelo cartório e agendar recálculo. O lote agora entra com o dono travado e pode adiar lavras que exigem Empresa, inclusive a ata sem par. O TXT lê a célula para retenção, então o instante da lavra importa. A guarda de competência entregue continua no recálculo. Alteração de rubrica, previsto ou competência já exportada causada pela obra [nao verificado]. `app/ponto/services/fechamento.py:871` · `app/ponto/portas/celula.py:1133` · `app/ponto/services/cartorio.py:2426` · `app/ponto/services/cartorio.py:1735` · `app/folha/export.py:1311` · `app/ponto/services/fechamento.py:1079`

## 14/12 03:39 · sessao 18628fc94f63 · PAR-PELO-TURNO · construtor · origem=Code

RESUMO: achado | proximo: Code executar os 11 REDs e os mutantes em Django/Postgres, com revisão do opus | onde: app/ponto/tests/test_par_pelo_turno_v6_volta12.py:109

A única alteração de produção recria a pasta do `NOVO` no momento da publicação. Passei os 43 testes da CATRACA em memória e os dois testes do carimbo sem banco. A sonda isolada do TXT confirmou os bytes e o hash com a pasta ausente. Os 11 REDs em Django/Postgres e a morte dos mutantes do x_A nessas portas ficam [nao verificado]. `app/folha/management/commands/regerar_txt_dominio.py:19` · `app/core/tests/test_medida_turno_do_par.py:566` · `app/ponto/tests/test_razao_sobra_c6_txt_sem_banco.py:68`

| Queda | Causa e correção |
|---|---|
| **Troca 12x36 → Comercial · montagem** | A célula editada de D+1 ainda nomeava o vínculo encerrado. O juiz devolvia dia sem dono e a borda ficava sem o vínculo Comercial. A troca pela tela regenera células de origem `gerada`; o teste agora passa por esse caminho e confere geradora, DNA e os **480 min previstos** antes de cobrar **9 h + 4 h = 13 h**, com e sem feriado. A sonda isolada confirmou as duas respostas do juiz de vínculo. Uma célula editada real também é preservada pela porta. `app/escala/alimentacao.py:287` · `app/ponto/portas/celula.py:345` · `app/ponto/services/fechamento.py:398` · `app/ponto/tests/test_par_pelo_turno_v6_volta12.py:86` |
| **Gestão do Comercial pago · montagem** | O 12x36 elegível fornecia a ponta pela publicação da HE. No Comercial, a grade precisava da ata com a saída de **12h30**, e o lote de batidas por `bulk_create` deixava essa ata ausente. O teste agora lavra a ata pelo cartório em competência aberta, confere os **30 min** e então paga e baixa o limite para 20. O controle do 12x36 pago fica em uma transação revertida antes de montar o Comercial. `app/ponto/services/espelho.py:729` · `app/escala/services/leitor_celula.py:541` · `app/ponto/tests/test_par_pelo_turno_v6_volta12_portas.py:281` |
| **Pauta com respostas a mais · montagem** | A troca do lote apagava batidas depois de recriar as células. A exclusão aciona o cartório, e a lavra da ata pode disparar um recálculo com insumos intermediários. O teste agora acrescenta o novo par de uma vez e cobra zero respostas antes do POST, uma após a mudança e a mesma resposta após repetir. O número exato de recálculos intermediários no x_9 fica [nao verificado]. `app/ponto/tests/test_par_pelo_turno_v6_volta6.py:49` · `app/ponto/signals.py:165` · `app/ponto/portas/celula.py:1124` · `app/ponto/tests/test_par_pelo_turno_v6_volta12_portas.py:153` |
| **`regerar_txt` · produção e montagem** | O helper de teste restaurava `PASTA` antes do commit externo. O callback então podia encontrar o diretório ausente. A publicação agora cria o diretório antes do temporário e mantém a substituição atômica. O teste mantém `PASTA` até o commit, remove o diretório antes do callback e confere um `NOVO` com o hash do registro. O teste B6 continua cobrando recuperação no retry e zero registros, arquivos, aprovações e trilhas na recusa final. `app/folha/management/commands/regerar_txt_dominio.py:19` · `app/folha/management/commands/regerar_txt_dominio.py:103` · `app/folha/tests/test_porta_do_export.py:1078` · `app/ponto/tests/test_par_pelo_turno_v6_volta12_portas.py:327` |
| **CATRACA · registro** | `apurar_por_fatia` passou de **2 para 3 ocorrências B1**. A terceira extrai o dia inicial do envelope de carga elegível. O total permanece em **55 funções de derivação**, com **110 ocorrências**. Voltar o registro a 2 em memória fez a asserção falhar. `app/ponto/services/fechamento.py:451` · `app/core/tests/test_medida_turno_do_par.py:30` · `app/core/tests/test_medida_turno_do_par.py:314` |

Na revisão das duas classes novas, corrigi os pontos compartilhados pelas quedas seguintes. O espelho recebe `agora` do relógio congelado e recorta a janela pedida. O controle Comercial grava **18h–22h** antes de salvar a mudança de tipo. B1 e B6 reaproveitam a empresa já criada, e B1 atualiza as células que a extensão da vigência pode ter gerado. O dublê sem banco fornece o parser real `partes_da_linha` e declara o conjunto vazio de elegíveis, cobrindo também a leitura que viria logo após o import. `app/ponto/tests/test_par_pelo_turno_v6_volta12.py:43` · `app/ponto/tests/test_par_pelo_turno_v6_volta12.py:139` · `app/folha/tests/test_porta_do_export.py:905` · `app/ponto/tests/test_par_pelo_turno_v6_volta12_portas.py:182` · `app/ponto/tests/test_razao_sobra_c6_txt_sem_banco.py:38`

**RED-CERTO.** Os hunks do x_A continuam aplicáveis. A1 retira o dia extra do envelope. A2 volta a pedir ao juiz Comercial o fecho da véspera. A3 restaura o marco bruto do C9. A4 volta a ler o estado financeiro no rótulo. A5 amplia o veto ao `None` legado. `app/ponto/janelas.py:21` · `app/ponto/services/fechamento.py:425` · `app/ponto/motor_calculo_v2.py:2146` · `app/ponto/services/espelho.py:949` · `app/ponto/services/fechamento.py:481`

B1 só detecta falta de publicação quando a coleção está vazia. B2 pula a comparação das rubricas. B3 permite apagar a última prova do lote. B4 veta foto ou revogação legada só pelo marco. B5 deduplica só pela chave. B6 sai por entrega antes de recuperar o arquivo. `app/folha/porta_export.py:389` · `app/folha/views.py:236` · `app/holerite/views.py:1198` · `app/ponto/services/he_pendente_lavrado.py:234` · `app/ponto/portas/he.py:551` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:85` · `app/folha/management/commands/regerar_txt_dominio.py:103`

O mutante complementar de B6 retira a criação da pasta. Na sonda isolada, ele reproduziu `FileNotFoundError` e deixou zero arquivos. O RED pela transação Django fica [nao verificado]. `app/folha/management/commands/regerar_txt_dominio.py:19` · `app/folha/tests/test_porta_do_export.py:1084`

```diff
--- a/app/folha/management/commands/regerar_txt_dominio.py
+++ b/app/folha/management/commands/regerar_txt_dominio.py
@@ -19,4 +19,3 @@
 def _publicar_novo(caminho, conteudo):
-    caminho.parent.mkdir(parents=True, exist_ok=True)
     temporario = None
     try:
```

## 14/12 03:36 · sessao 6e0ee52285e6 · PAR-PELO-TURNO · construtor · origem=Code

RESUMO: achado 2 | proximo: Code rodar os dois selos e mutantes na pista | onde: app/ponto/tests/test_s3_leitor_nao_chama_motor.py:139, app/ponto/tests/test_revisar_par_relampago.py:311

**S3.** O censo acusava a chamada nova a `autoridade_do_periodo`. O serviço extrai apenas `p.c9`, com o estado e a geometria do par. O comando mede e grava o retrato. No request, a lista lê `ultimo_lavrado`. Cadastrei o serviço em `FORA_PORQUE_NAO_LEEM_DINHEIRO` como escritor de retrato C9. O selo continua cobrando que a chamada exista e que a exceção cite a linha que a justifica. `app/ponto/services/teto_na_lista.py:92`, `app/ponto/management/commands/lavrar_teto_do_dia.py:28`, `app/ponto/management/commands/lavrar_teto_do_dia.py:34`, `app/escala/services/cadastro_realidade.py:434`, `app/ponto/tests/test_s3_leitor_nao_chama_motor.py:139`, `app/ponto/tests/test_s3_leitor_nao_chama_motor.py:278`, `app/ponto/tests/test_s3_leitor_nao_chama_motor.py:343`.

Os quatro casos S3 passaram em um ensaio com `unittest.TestCase` no lugar da classe-base Django. Remover a entrada em memória reproduziu o RED do anexo, com `['ponto/services/teto_na_lista.py']` na lista de chamadas novas. `app/ponto/tests/test_s3_leitor_nao_chama_motor.py:245`.

```diff
--- a/app/ponto/tests/test_s3_leitor_nao_chama_motor.py
+++ b/app/ponto/tests/test_s3_leitor_nao_chama_motor.py
@@ -139,3 +139 @@
-    'ponto/services/teto_na_lista.py':
-        'ponto/services/teto_na_lista.py:92 -- extrai apenas p.c9, com estado e geometria do par, sem rubrica',
 }
```

**C13.** `ExportacaoDominio.registrar` passou a adquirir a trava da empresa. O SQL dessa trava reentrava no interceptador enquanto `entregas` ainda estava vazia. A marcação agora ocorre antes de chamar o registrador real, no mesmo ponto, antes de executar a trava da revisão. As asserções continuam exigindo uma única entrega, a recusa por competência entregue e nenhuma trilha. Nos outros interceptadores, os dois capturadores só registram SQL, e os que disparam ações já marcam a execução antes da chamada. `app/folha/models.py:186`, `app/folha/porta_export.py:1535`, `app/ponto/tests/test_revisar_par_relampago.py:320`, `app/ponto/tests/test_revisar_par_relampago.py:328`, `app/ponto/tests/test_revisar_par_relampago.py:340`, `app/ponto/tests/test_revisar_par_relampago.py:448`, `app/ponto/tests/test_revisar_par_relampago.py:473`, `app/ponto/tests/test_revisar_par_relampago.py:859`.

O mutante abaixo remove a trava que dispara a entrega no teste. Na simulação em memória, ele derrubou a asserção `Competência entregue`. Apagar a marcação antecipada também reproduziu a recursão na simulação. `app/ponto/services/par_relampago_na_lista.py:183`, `app/ponto/tests/test_revisar_par_relampago.py:322`, `app/ponto/tests/test_revisar_par_relampago.py:328`.

```diff
--- a/app/ponto/services/par_relampago_na_lista.py
+++ b/app/ponto/services/par_relampago_na_lista.py
@@ -182,5 +182,3 @@
     with transaction.atomic(savepoint=False):
-        for empresa_id in sorted(empresa_ids):
-            travar_entrega(empresa_id)
         PerguntaDisputa.trava_na_ordem(colab_id)
         return list(Batida.objects.select_for_update().filter(
```

Execução dos selos e dos mutantes na suíte Django/PostgreSQL **[nao verificado]**. [nao verificado]

## 14/12 03:32 · sessao fd8608fd115f · ACORDA-NA-PORTA-USO · construtor · origem=Code

RESUMO: achado | proximo: Code rodar os selos e conferir os três mutantes, seguido da leitura do Opus | onde: bin/colher_rc.py:147

### Cura

- Removi o rearme de C após B devolvida sem entrega, incluindo a lista de motivos, a caminhada de elos, a hora do `DEVOLVIDO` e a adaptação do motivo na preparação. `colher_rc.py` caiu 58 linhas. C após B verde, C pelo laudo chamado pela sessão desde A e o rearme j14 da própria fase vencida passaram nos controles isolados. `bin/colher_rc.py:147` `bin/colher_rc.py:235` `bin/rc_sem_colher.py:353`
- A colheita grava em `SHA_PLANO` uma identidade que cobre os bytes e a versão de `r.md`, `r.md.id` e `r.rc`. A ACORDA toma o `flock` de `r.md.lock`, confere a identidade antes da reserva e repete a conferência imediatamente antes do GO. Uma divergência, ausência ou trava ocupada devolve a etapa à sessão por `laudo_invalido`. `bin/colher_rc.py:270` `bin/acorda.py:320` `bin/acorda.py:339` `bin/acorda.py:601` `bin/acorda.py:695` `bin/rc_sem_colher.py:428` `bin/codex_pergunta.sh:989`
- O leitor de `SHA_PLANO` aceita a linha legada. A espera e a colheita continuam usando o elo de origem para a devolução por prazo. A ACORDA exige a identidade para o GO de C. `bin/rc_sem_colher.py:310` `bin/rc_sem_colher.py:356` `bin/colher_rc.py:210` `bin/colher_rc.py:245` `bin/acorda.py:700`

### Casos existentes que passam a recusar

- `fase_c_apos_b_sem_entrega`, nas seis variantes, e `fase_c_na_pasta_de_b_vencida`. `bin/tests/test_colher_rc.sh:982` `bin/tests/test_colher_rc.sh:995`
- O controle de aceite de `recusa_prova_da_sessao_apos_b` e os controles de aceite de `recusa_c_sem_a_cadeia_de_b` passam a recusar. As asserções de motivo desses casos precisam acompanhar a retirada do caminho de recuperação. `bin/tests/test_colher_rc.sh:1009` `bin/tests/test_colher_rc.sh:1044`
- O controle B verde de `fase_c_pelo_veredito` precisa de um sidecar válido na fixture. O wrapper grava esse sidecar na entrega verde. `bin/tests/test_colher_rc.sh:865` `bin/codex_pergunta.sh:1186`

### Casos RED

- B devolvida em `75/LIMITE`, laudo verde posterior, direto e via TRAVA → `rc=2`, com PROXIMO, RELATO e trilha preservados. `bin/colher_rc.py:147` `bin/tests/test_colher_rc.sh:921`
- B devolvida em `rc_1`, laudo verde posterior, direto e via TRAVA → `rc=2`, com os três registros preservados. `bin/colher_rc.py:147` `bin/tests/test_colher_rc.sh:921`
- B devolvida por prazo sem GO, laudo verde posterior, direto e via TRAVA, incluindo entrega na pasta de B → `rc=2`, com os três registros preservados. `bin/colher_rc.py:157` `bin/colher_rc.py:245` `bin/tests/test_colher_rc.sh:995`
- B devolvida em `124`, laudo verde posterior, direto e via TRAVA → `rc=2`, com os três registros preservados. A base já recusou essa variante na sonda isolada. `bin/colher_rc.py:167` `bin/acorda.py:270`
- C armada com `r.rc=0`, laudo substituído por outro verde → `DEVOLVIDO laudo_invalido`, sem GO. `bin/acorda.py:339` `bin/acorda.py:703`
- C armada com `r.rc=0`, só o sidecar substituído → `DEVOLVIDO laudo_invalido`, sem GO. `bin/acorda.py:339` `bin/acorda.py:703`
- C armada com `r.rc=0`, recibo reescrito com `rc=0` e o mesmo mtime → `DEVOLVIDO laudo_invalido`, sem GO. Vale também quando a troca ocorre após a reserva. `bin/acorda.py:339` `bin/acorda.py:609` `bin/acorda.py:703`
- C armada com os três arquivos intactos, trava da resposta em poder de outro titular → `DEVOLVIDO laudo_invalido`, sem GO. `bin/acorda.py:320` `bin/acorda.py:695`
- C com linha antiga de `SHA_PLANO` → o leitor recupera o elo de origem e a passagem devolve `laudo_invalido`, sem GO. `bin/rc_sem_colher.py:356` `bin/acorda.py:700`

As sondas isoladas compararam a base, a cura e os três mutantes, com GO simulado. M1 reabriu `LIMITE` direto e via TRAVA, M2 deixou passar as trocas e a contenção, e M3 perdeu o elo legado. Os três patches passaram em `git apply --check`. Preservação dos três registros pela CLI nos novos casos, selos completos, certificação Code/Opus e cadeia real [nao verificado]. `bin/colher_rc.py:147` `bin/acorda.py:695` `bin/rc_sem_colher.py:356`

### Mutantes

**M1 — restaura o aceite após `LIMITE`.** `bin/colher_rc.py:151`

```diff
diff --git a/bin/colher_rc.py b/bin/colher_rc.py
--- a/bin/colher_rc.py
+++ b/bin/colher_rc.py
@@ -151,6 +151,11 @@
         return
     if retorno is None:
         raise Recusa('falta o vinculo da TRAVA com a devolucao do PROXIMO')
+    if tipo == 'inteira' and retorno.motivo == 'LIMITE':
+        for (_, lanca, _), (prova, origem, _) in trilha.publicacoes.items():
+            if lanca == retorno.lanca and prova[:2] == (sha, retorno.publicacao):
+                retorno = trilha.devolvidos.get((pasta.name, origem), retorno)
+                break
     visitadas = set()
     while depois_da_trava and retorno.motivo == 'prazo_publicacao':
         visitadas.add(retorno.publicacao)
```

**M2 — omite a trava e a comparação com a identidade gravada.** `bin/acorda.py:693`

```diff
diff --git a/bin/acorda.py b/bin/acorda.py
--- a/bin/acorda.py
+++ b/bin/acorda.py
@@ -693,7 +693,7 @@
                     if plano is None or plano[2] != passo.sha or info.st_mtime != passo.publicado_em: [nao verificado]
                         continue
                     inteira = plano[3][0] == ('inteira', lanca)
-                    with (_trava_laudo(plano[0]) if inteira else nullcontext(True)) as travado:
+                    with nullcontext(True) as travado:
                         decisao = _passo(raiz, plano, ac.trilha.pares_lancados, passo.publicado_em) [nao verificado]
                         antes_go = None
                         if inteira:
@@ -701,8 +701,7 @@
                             elo = ac.trilha.publicacoes.get(chave)
 
                             def confere_laudo():
-                                if (travado and elo and elo[2] and _le_prova(decisao.prova) == elo[0]
-                                        and _identidade_laudo(plano[0]) == elo[2]):
+                                if elo and elo[2]:
                                     return True
                                 devolve(proximo.parent, Devolucao(rc_rel, passo.lanca, 'laudo_invalido', passo.publicado_em)) [nao verificado]
                                 return False
```

**M3 — torna a identidade obrigatória na leitura e perde a linha legada.** `bin/rc_sem_colher.py:358`

```diff
diff --git a/bin/rc_sem_colher.py b/bin/rc_sem_colher.py
--- a/bin/rc_sem_colher.py
+++ b/bin/rc_sem_colher.py
@@ -358,7 +358,7 @@
                 prova, separador, origem = detalhe.partition(' origem=')
                 if separador:
                     identidade = AC._le_prova(prova)
-                    elo = re.fullmatch(r'([0-9]+(?:\.[0-9]+)?) trava=([a-f0-9]{64})(?: laudo=([a-f0-9]{64}))?', origem)
+                    elo = re.fullmatch(r'([0-9]+(?:\.[0-9]+)?) trava=([a-f0-9]{64}) laudo=([a-f0-9]{64})', origem)
                     if identidade is not None and elo is not None:
                         trilha.publicacoes[rc, lanca, elo[2]] = identidade, float(elo[1]), elo[3]
             elif evento == 'RESERVADO':
```

## 14/12 03:20 · sessao 84c067d687e2 · ACORDA-NA-PORTA-USO · leitura · origem=Code

RESUMO: achado (REDUZIR ESCOPO) | proximo: retirar o rearme de C após B sem entrega e conferir o laudo até o GO | onde: bin/colher_rc.py:232

**Os três achados**

1. **Laudo de outra publicação — bloqueia.** A j16 reabriu o caminho que aceitava a recuperação na j11 e recusava na j13/j14. O defeito é da obra, na reabertura da j16. A verde → B devolvida → wrapper termina uma chamada de verificador da mesma obra e SHA, feita para outra publicação → sessão apresenta `r.rc=0` na colheita → C pode armar. O sidecar identifica a chamada, mas omite a publicação. O pior efeito é rodar C com a triagem de outra volta. O aceite com `fim` anterior e mtimes posteriores saiu em memória. Reprodução da sequência completa pela porta em produção [nao verificado]. `x_2_laudo_j14.md:2`, `x_1_laudo_j16.md:5`, `bin/codex_pergunta.sh:1192`, `bin/colher_rc.py:230`
2. **Troca entre colheita e GO — bloqueia.** A falha é da transição v2 da obra. A base já disparava por rc verde. Após a sessão armar C, outra chamada do wrapper no mesmo destino pode substituir `r.md` e `.id`, deixando `r.rc` intacto. No cron seguinte, a releitura do plano e do rc ainda permite o GO. O pior efeito é uma inteira verde seguida do verificador final armado sobre uma triagem invalidada. A troca foi reproduzida em memória. Corrida pela porta em produção [nao verificado]. `bin/acorda.py:81` (lado base de `x_7_diff_todo.txt`), `bin/codex_pergunta.sh:824`, `bin/codex_pergunta.sh:1110`, `bin/acorda.py:638`, `x_1_laudo_j16.md:6`
3. **B com timeout — fila para o rearme automático.** O `124` do wrapper é herdado. A lacuna é da lista de recuperação da j16. B recebe GO → wrapper vence → executor grava `124` → ACORDA devolve → laudo verde da sessão ainda recebe recusa, direta ou via TRAVA, nos casos em memória. O pior efeito é exigir que a sessão abra a inteira. A recusa fechada só bloqueia o pouso quando impede entrega obrigatória ou o PRONTO. `bin/codex_pergunta.sh:1099`, `bin/acorda.py:542`, `bin/colher_rc.py:24`, `x_1_laudo_j16.md:7`, `CLAUDE.md:162`, `app/docs/BACKLOG.md:2539`

A sonda traz **14 `LANCADO`**, o último em **05/12 às 21:32**, e **1 `124` de construtor em 196 marcadores**. `CODEX_RESULTADO` é emitido pelo construtor. Frequência de B, dos rearmes e das trocas [nao verificado]. `x_8_medidas.txt:2`, `x_8_medidas.txt:6`, `bin/codex_pergunta.sh:482`

**Até ir ao ar.** C roda bateria de host e inteira `pre-opus` sem recorte, com final Codex opcional em dupla elegível. Um C indevido pode gastar pista e produzir um verde intermediário. O rito ainda exige a leitura final aplicável, a inteira de pouso certificada na árvore final e B3 no merge. Para esta obra pétrea, exige Opus final completo e `APROVA-DIFF` antes de merge e deploy. Pelo rito, portanto, há outra leitura. `bin/acorda.py:197`, `bin/suite.sh:266`, `app/docs/BACKLOG.md:2539`, `CLAUDE.md:301`, `.claude/skills/suite-e-pistas/SKILL.md:18`, `.claude/skills/raias-e-pouso/SKILL.md:46`, `bin/disjuntor.py:2374`

**Menor mecanismo.** **(a)** Curar o ramo mantém os seis aceites de B1, mas exige ligar a nova chamada à publicação, fixar o laudo até o GO e tratar `124`. **(b)** Cortar o ramo faz os seis casos de B1 voltarem a recusar por decisão. A sessão confere o novo laudo, faz a triagem e abre a `pre-opus` por fora. Preserva a promessa do v2, inclusive C após B verde e a via em que a sessão é a pré-verificadora desde A. O rearme após **B já devolvida sem entrega** cresceu nas voltas. **(c)** Armar B nova com pasta própria também preserva o v2, mas gasta outra chamada e precisa provar o rearme quando o gatilho de A já foi consumido. Em (b) e (c), B2 e as recusas de recibo órfão, gatilho trocado e TRAVA antiga seguem exigíveis. `x_2_laudo_j14.md:2`, `x_4_contrato.md:2`, `app/docs/PROMPTS.md:3883`, `bin/colher_rc.py:223`, `bin/rc_sem_colher.py:436`, `bin/tests/test_colher_rc.sh:1212`

**Recorte.** A classificação de infra da volta pode pousar separada e já distinguir montagem ou base inválida de teste vermelho. O formato da cadeia, o juiz, a porta limpa e a colheita/espera precisam pousar juntos. Saem por inteiro o rearme excepcional e os quatro encurtamentos j6–j9 já cortados no laço anterior. A colheita aparece em cinco marcos, j3/j11/j13/j14/j16. Custo exato por parte, retirada integral dos deltas de teste, árvore de pouso e aceite em 2 h [nao verificado]. `bin/volta_intermediaria.sh:47`, `bin/suite_impacto.py:298`, `x_5_interface.md:2`, `x_3_laco_j11.md:3`, `x_3_laco_j11.md:23`, `x_6_recorte.txt:34`, `app/docs/BACKLOG.md:2539`

**DECIDIDO PELA LEI — REDUZIR ESCOPO, retirando o rearme após B sem entrega.** `CLAUDE.md:162`, `CLAUDE.md:175`, `CLAUDE.md:212`

- **Fechar a saída de B.** Codex em `bin/colher_rc.py`. Opus em `bin/tests/test_colher_rc.sh`. **RED:** `75/LIMITE`, `1`, prazo sem GO e `124` recusam C mesmo com laudo verde posterior, direto ou via TRAVA, preservando PROXIMO, RELATO e trilha. **Mutante:** restaurar o aceite após LIMITE. `bin/colher_rc.py:147`, `bin/colher_rc.py:298`, `bin/tests/test_colher_rc.sh:982`, `CLAUDE.md:274`, `CLAUDE.md:297`
- **Fixar a prova de C.** Codex em `bin/colher_rc.py`, `bin/rc_sem_colher.py` e `bin/acorda.py`. Opus em `bin/tests/test_colher_rc.sh` e `bin/tests/test_acorda.sh`. Gravar a identidade do laudo aceito na publicação existente e reconferir laudo, sidecar e recibo sob a trava de resposta até o GO. **RED:** trocar a resposta após armar C, mantendo `r.rc=0`, impede GO. **Mutante:** omitir a comparação com a identidade gravada. `bin/colher_rc.py:349`, `bin/acorda.py:638`, `bin/disjuntor.py:1586`, `app/docs/RELATO.md:5013`, `CLAUDE.md:297`
- **Separar a cura de infra para pouso próprio.** Codex em `bin/suite.sh`, `bin/suite_impacto.py`, `bin/volta_intermediaria.sh` e `bin/tests/test_volta_intermediaria_rc.sh`. **RED:** base inexistente pela porta da volta devolve `71`. **Mutante:** voltar a devolver `1` para essa base. `CLAUDE.md:279`, `bin/volta_intermediaria.sh:49`, `bin/tests/test_volta_intermediaria_rc.sh:78`

## 14/12 03:20 · sessao 3625731585f2 · PAR-PELO-TURNO · construtor · origem=Code

RESUMO: achado | proximo: Code executar os 11 REDs e mutantes, com revisão do opus | onde: app/ponto/tests/test_par_pelo_turno_v6_volta12.py:45

As curas e os 11 testes estão na cópia. As sondas em memória reproduziram os dois desvios de cálculo e o do C9. Com as curas, a virada deu **1.740/0 min** e **1.500/240 min** com vão de 6 h. A troca deu **540/240 min**, com e sem feriado. O C9 publicou **240 min desde 08h**, com T **1.020**, N **420** e HE **0/0**. [app/ponto/tests/test_par_pelo_turno_v6_volta12.py:45] [app/ponto/tests/test_par_pelo_turno_v6_volta12.py:100] [app/ponto/tests/test_par_pelo_turno_v6_volta12.py:141] [nao verificado]

Onze testes existentes de Gestão, revogação e ordem de travas passaram em memória com um dublê de `django.db`. Os 13 arquivos compilaram em memória. Os hunks abaixo conferem com a árvore entregue e compilam após a mutação. A extração automática dos diffs leu os arquivos inteiros. A execução Django dos novos REDs, dos mutantes e da matriz de acervo fica **[nao verificado]**. [app/ponto/tests/test_feriado_l097_c11.py:103] [app/ponto/tests/test_feriado_l097_c11.py:345] [app/ponto/tests/test_os6_ordem_trava_he_memoria.py:15] [nao verificado]

| Decisão | Causa, cura e RED | Leitores |
|---|---|---|
| **A1** | A carga direita perdia a entrada do par anterior. A carga e o recorte elegíveis agora alcançam o par inteiro. O teste cobra **1.740/0**, **1.500/240** no vão de 6 h e cada par uma vez. [app/ponto/janelas.py:12] [app/ponto/services/fechamento.py:451] [app/ponto/tests/test_par_pelo_turno_v6_volta12.py:45] | Folha e espelho. [app/ponto/services/fechamento.py:917] [app/ponto/services/espelho.py:1070] | [nao verificado]
| **A2** | O juízo Comercial da borda perdia o fecho anterior. Na saída do 12x36 elegível, os dois lados recebem o juízo da véspera. O teste pela tela cobra **540/240** em dia comum e feriado, **240** no Comercial sozinho e **240/240** nos controles da troca inversa e entre dois 12x36. [app/ponto/services/fechamento.py:425] [app/ponto/tests/test_par_pelo_turno_v6_volta12.py:100] | Folha e espelho consomem a composição por fatia. [app/ponto/services/fechamento.py:1049] [app/ponto/services/espelho.py:1218] | [nao verificado]
| **A3** | O marco bruto do C9 sobrescrevia o limite efetivo da base. O publicador conserva **08h**, base **780** e cauda **240** com janela de saída. O controle com a saída desativada cobra **300 desde 07h**. [app/ponto/motor_calculo_v2.py:2142] [app/ponto/tests/test_par_pelo_turno_v6_volta12.py:141] | A pendência publicada chega ao espelho e à Gestão. [app/ponto/services/espelho.py:729] [app/ponto/services/he_pendente_lavrado.py:99] | [nao verificado]
| **A4** | O estado financeiro da medida publicada podia aparecer como rótulo. O espelho agora consulta o leitor vigente também nesses dias. O teste cobra **30 min e `sem_decisao`** nas duas saídas após revogar. [app/ponto/services/espelho.py:946] [app/ponto/tests/test_par_pelo_turno_v6_volta12.py:167] | Espelho e Gestão leem a vigência da decisão. [app/ponto/services/gestao_he.py:69] [app/ponto/services/he_pendente_lavrado.py:99] | [nao verificado]
| **A5/B5** | O veto acumulava `None` do legado e a Pauta descartava conteúdo novo pela chave. O veto agora considera os dias da fatia elegível. A discussão recebe uma atualização quando mudam motivo, batidas ou escala. Os testes cobram **60 min de HE50** no legado, **8 h de HE100 preservadas** no elegível, o próximo colaborador gravado e nenhuma mensagem na repetição idêntica. [app/ponto/services/fechamento.py:482] [app/pautas/management/commands/pauta_pago_x_devido_exportada.py:61] [app/ponto/tests/test_par_pelo_turno_v6_volta12_portas.py:68] [app/ponto/tests/test_par_pelo_turno_v6_volta12_portas.py:125] | O POST e o comando da Pauta convergem na composição do fechamento. [app/ponto/views.py:1276] [app/ponto/services/fechamento.py:1050] [app/pautas/management/commands/pauta_pago_x_devido_exportada.py:159] | [nao verificado]
| **A6** | A matriz existente cobre o recálculo legado da **08 entregue** e da **10 paga sem TXT**, a guarda da **09 entregue** e os vetos isolados por entrega ou pagamento em **11 e 12**. [app/ponto/tests/test_par_pelo_turno_acervo.py:145] [app/ponto/tests/test_par_pelo_turno_acervo.py:367] [app/ponto/tests/test_par_pelo_turno_acervo.py:423] [app/ponto/tests/test_par_pelo_turno_acervo.py:463] | Execução da matriz **[nao verificado]**. |
| **B1** | O selo só conferia dias faltantes quando a publicação inteira estava vazia. O teste cobra **`0150=100`** com as duas pontas autorizadas e **zero exportações** ao retirar a segunda publicação. [app/folha/porta_export.py:376] [app/ponto/tests/test_par_pelo_turno_v6_volta12_portas.py:165] | O POST e o regerador consomem o carimbo. [app/folha/porta_export.py:589] [app/folha/porta_export.py:1528] | [nao verificado]
| **B2** | O TXT já podia ler **0 h de HE100** enquanto o mensal ainda guardava **8 h**. Sob Empresa e Colaborador, o POST confronta as rubricas elegíveis do TXT em mãos com as do gravado. O teste cobra **zero aprovações e registros** antes da relavra e **0 h** no mensal, no diário e no TXT depois. [app/folha/views.py:193] [app/folha/views.py:235] [app/ponto/tests/test_par_pelo_turno_v6_volta12_portas.py:212] | O carimbo e o registro do TXT recebem o resultado da mesma conferência. [app/folha/views.py:255] [app/folha/views.py:288] | [nao verificado]
| **B3** | O avulso podia remover o último comprovante de lote publicado. Sob Empresa, a porta usa a mesma consulta do marco pago e recusa a substituição. O teste cobra **zero TXT**, `paga=True` e **8 h de HE100 preservadas** antes da ciência. [app/holerite/views.py:1198] [app/ponto/services/fechamento.py:1966] [app/ponto/tests/test_par_pelo_turno_v6_volta12_portas.py:249] | O fechamento lê o marco pago pelo mesmo conjunto de holerites. [app/ponto/services/fechamento.py:1994] | [nao verificado]
| **B4** | O marco sozinho vetava a Gestão legada. A revisão usa o vínculo do dia e a foto usa a elegibilidade da empresa. O teste cobra **30 min** na foto do Comercial pago e **zero revogações elegíveis**, com a foto do 12x36 paga preservada. [app/ponto/portas/he.py:551] [app/ponto/services/he_pendente_lavrado.py:229] [app/ponto/services/he_pendente_lavrado.py:300] [app/ponto/tests/test_par_pelo_turno_v6_volta12_portas.py:275] | O lavrador publica o retrato que a Gestão lê. [app/ponto/services/he_pendente_lavrado.py:331] [app/ponto/services/gestao_he.py:397] | [nao verificado]
| **B6** | Uma falha de arquivo após o commit deixava o registro confirmado sem `NOVO`. O retry recupera os bytes pelo hash antes da saída por entrega ou por conteúdo idêntico. O teste cobra **um registro e um arquivo do mesmo hash** após `OSError`, além de **zero registros, arquivos, aprovações e trilhas** na recusa final. [app/folha/management/commands/regerar_txt_dominio.py:57] [app/folha/management/commands/regerar_txt_dominio.py:102] [app/folha/management/commands/regerar_txt_dominio.py:151] [app/ponto/tests/test_par_pelo_turno_v6_volta12_portas.py:307] | O regerador lê o TXT vigente e sua trilha de geração. [app/folha/management/commands/regerar_txt_dominio.py:62] [app/folha/management/commands/regerar_txt_dominio.py:99] | [nao verificado]

### Mutantes para o Code

Cada bloco identificado é um mutante independente. O B4 reúne os dois hunks da mesma regra. Os caminhos partem da raiz da cópia.

```diff
# A1 — a carga direita volta a perder a entrada de 19/11.
--- a/app/ponto/janelas.py
+++ b/app/ponto/janelas.py
@@ -20,3 +20,2 @@
         # O par que cede o dia de feriado pode começar antes da véspera do corte.
-        inicio -= MARGEM_BATIDAS_APURACAO
         saida = datetime.datetime.combine(fim, datetime.time.max)

# A2 — o juízo Comercial volta a impedir a confirmação compartilhada da troca.
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -424,7 +424,4 @@
                                 marcacoes, vespera, dia, anterior.tipo_escala, anterior, colab.id)
-                            if juiz_anterior.he_por_jornada and not juiz_seguinte.he_por_jornada:
-                                turnos_seguintes = turnos_anteriores
-                            else:
-                                turnos_seguintes = juiz_seguinte._turnos_do_juiz(
-                                    marcacoes, vespera, dia, seguinte.tipo_escala, seguinte, colab.id)
+                            turnos_seguintes = juiz_seguinte._turnos_do_juiz(
+                                marcacoes, vespera, dia, seguinte.tipo_escala, seguinte, colab.id)
                             juizos = (turnos_anteriores, turnos_seguintes)

# A3 — o marco bruto volta a publicar 300 min desde 07h com janela de saída.
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2145,11 +2145,8 @@
         if periodo.he_retida_c9 and not autorizado:
-            if s_base == s_crua:
-                janela = self._janela_do_dia(e_crua, s_crua)
-                if not janela or not janela['saida_ativa'] or janela['marco_saida'] is None:
-                    from ponto.janela_he import marco_de_saida
-
-                    c9 = periodo.c9
-                    marco = marco_de_saida(s_crua, c9['hi'], c9['hf'], e_crua, c9['data_turno'])
-                    if marco is not None:
-                        marco_da_ponta = max(e_base, min(marco, s_crua))
+            from ponto.janela_he import marco_de_saida
+
+            c9 = periodo.c9
+            marco = marco_de_saida(s_crua, c9['hi'], c9['hf'], e_crua, c9['data_turno'])
+            if marco is not None:
+                marco_da_ponta = max(e_base, min(marco, s_crua))
         pausas = _intersecao(_uniao_de_trechos(pausas), ((e_crua, s_crua),))

# A4 — a medida publicada volta a ditar o rótulo do espelho. [nao verificado]
--- a/app/ponto/services/espelho.py
+++ b/app/ponto/services/espelho.py
@@ -948,3 +948,5 @@
             if _d['he_fora_da_janela']:
-                _d['he_estado'] = _estado_do_dia_he(_vivo_he, colaborador.pk, _d['data'])
+                medida = _publicadas_he.get(_d['data'])
+                _d['he_estado'] = (medida['estado'] if medida is not None
+                                   else _estado_do_dia_he(_vivo_he, colaborador.pk, _d['data']))
                 _d['he_decisao_rotulo'] = _rotulo_he[_d['he_estado']]

# A5 — o None legado volta a vetar a reserva de 60 min.
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -480,4 +480,3 @@
                         motor, batidas_fatia, fatia_ini, fatia_fim, esc, colab.id)
-                    if elegivel:
-                        dias_previsto_sem_resposta.update(dias_sem_previsto & _dias_da_fatia)
+                    dias_previsto_sem_resposta.update(dias_sem_previsto & _dias_da_fatia)
                     if r_fatia is None:

# B1 — a publicação parcial volta a obter carimbo.
--- a/app/folha/porta_export.py
+++ b/app/folha/porta_export.py
@@ -388,3 +388,3 @@
     dias_a_conferir = (set(dias_com_trabalho) - dias_legados) | dias_elegiveis
-    if dias_a_conferir - dias_publicados:
+    if not autoridade.periodos_he and dias_a_conferir - dias_publicados:
         return 'jornada trabalhada sem publicação da HE'

# B2 — a linha de 8 h volta a poder ser carimbada com TXT de 0 h.
--- a/app/folha/views.py
+++ b/app/folha/views.py
@@ -235,14 +235,2 @@
         recusa = conferir_emissao_he(empresa, mes, ano, conteudo, travar=True)
-        if not recusa and elegiveis:
-            gravados = list(fechamentos.filter(colaborador_id__in=elegiveis.intersection(_entra_ids)))
-            if gravados:
-                matriculas = {(f.colaborador.codigo_dominio or '').strip().zfill(10) for f in gravados}
-                linhas_gravadas, _ = montar_linhas_export(empresa, mes, ano, itens=_itens, fechamentos=gravados)
-
-                def rubricas_do_carimbo(registros):
-                    return sorted(linha for linha in registros if (partes := partes_da_linha(linha))
-                                  and partes.get('matricula') in matriculas)
-
-                if rubricas_do_carimbo(linhas) != rubricas_do_carimbo(linhas_gravadas):
-                    recusa = 'As rubricas do TXT divergem do fechamento gravado. Recalcule a competência e tente de novo.'
         if recusa:

# B3 — o avulso volta a apagar o último comprovante.
--- a/app/holerite/views.py
+++ b/app/holerite/views.py
@@ -1197,14 +1197,2 @@
                              'apagaria a prova do que ela assinou.' % (colab.nome, mes, ano)))
-                ids_antigos = [h.pk for h in _antigos]
-                for empresa in Empresa.objects.filter(pk__in=donos):
-                    provas = holerites_que_comprovam_pagamento(empresa.pk, mes, ano)
-                    if (provas.filter(pk__in=ids_antigos).exists()
-                            and not provas.exclude(pk__in=ids_antigos).exists()
-                            and tem_fatia_com_he_por_jornada(empresa, mes, ano)):
-                        from core.respostas import resposta_render
-
-                        return resposta_render(
-                            request, 'holerite/upload.html', {'colaboradores': colaboradores},
-                            ok=False, msg='Este é o último holerite do lote publicado da competência. ' [nao verificado]
-                                          'O documento foi preservado. Confira o lote antes de substituir.')
                 for _h in _antigos:

# B4 — o marco volta a vetar a revisão e a foto do Comercial.
--- a/app/ponto/services/he_pendente_lavrado.py
+++ b/app/ponto/services/he_pendente_lavrado.py
@@ -234,6 +234,3 @@
     if competencia_entregue_ou_paga(empresa.pk, mes, ano):
-        from ponto.services.fechamento import tem_fatia_com_he_por_jornada
-
-        if tem_fatia_com_he_por_jornada(empresa, mes, ano):
-            return None, None
+        return None, None
     travar_retrato(empresa, mes, ano)
--- a/app/ponto/portas/he.py
+++ b/app/ponto/portas/he.py
@@ -551,5 +551,3 @@
         mes, ano = competencia_do_fato(colaborador, data)
-        if (competencia_entregue_ou_paga(colaborador.empresa_id, mes, ano)
-                and tem_fatia_com_he_por_jornada(
-                    colaborador.empresa, mes, ano, colaborador_id=colaborador.pk, dia=data)):
+        if competencia_entregue_ou_paga(colaborador.empresa_id, mes, ano):
             return {'revogada': False, 'por_que_nao': 'competência entregue ou paga',

# B5 — a chave sozinha volta a descartar conteúdo novo.
--- a/app/pautas/management/commands/pauta_pago_x_devido_exportada.py
+++ b/app/pautas/management/commands/pauta_pago_x_devido_exportada.py
@@ -85,11 +85,3 @@
         if pai is not None:
-            respostas = pai.respostas.nao_canceladas().filter(texto__startswith=chave,
-                                                              destinatario_departamento='dp')
-            inicio = respostas.exclude(texto__contains=fecho + ' (cont.) ').order_by('-pk').first()
-            anteriores = list(respostas.filter(pk__gte=(inicio or pai).pk)
-                              .order_by('pk').values_list('texto', flat=True))
-            if inicio is None:
-                anteriores.insert(0, pai.texto)
-            if anteriores == partes:
-                return
+            return
         campos = dict(autor_user=services.autor_sistema(informado='ti'), destinatario_departamento='dp',

# B6 — o retry volta a sair por entregue com o NOVO ausente.
--- a/app/folha/management/commands/regerar_txt_dominio.py
+++ b/app/folha/management/commands/regerar_txt_dominio.py
@@ -101,3 +101,2 @@
                         and competencia_entregue_ou_paga(eid, MES, ANO)):
-                    self.recuperar_novo(velho)
                     self.stdout.write('emp%s: A competência já foi entregue ou paga.' % eid)
```

## 14/12 03:16 · sessao 5857e2ecec50 · ACORDA-NA-PORTA-USO · verificador · origem=Code

RESUMO: bloqueia 3 | fila 8 | proximo: vincular o laudo à publicação, reconferir antes do GO e cobrir rc 124 | onde: bin/colher_rc.py:232

**BLOQUEIA**

1. **Laudo de outra volta arma C.** Uma chamada da mesma obra e SHA, feita para outra publicação e concluída depois da falha de B, satisfaz a porta. A cadeia liga A a B, mas o sidecar não liga o laudo a essa publicação. Em memória, também passou um sidecar com `fim` anterior à falha quando `r.md` e `r.rc` tinham mtime posterior. `bin/colher_rc.py:190` `bin/colher_rc.py:234` `bin/codex_pergunta.sh:1192`
2. **Troca depois de armar C passa pelo GO.** Se o wrapper substituir o laudo por outro SHA e o `r.rc` continuar verde, C segue `pendente`, como reproduzido em memória. A colheita grava a versão do recibo, mas o disparo relê o plano e o rc sem reconferir o laudo ou o sidecar. `bin/codex_pergunta.sh:1110` `bin/colher_rc.py:349` `bin/acorda.py:381` `bin/acorda.py:638`
3. **Timeout real de B deixa C sem transição.** O wrapper pode devolver `124` e a ACORDA grava esse rc. Mesmo com laudo verde posterior, a porta recusou em memória, direto e com TRAVA. A lista de recuperação só cobre `LIMITE`, `rc_1` e prazo sem GO. `bin/codex_pergunta.sh:1099` `bin/codex_pergunta.sh:1206` `bin/acorda.py:542` `bin/colher_rc.py:24`

**J14 e corridas.** Os seis caminhos originais de B1 passam no recorte e na checagem em memória da decisão. B2 ganhou casos para n3, n5 e n7. As recusas conferem motivo e preservação de PROXIMO, RELATO e trilha. O segundo do `DEVOLVIDO` inteiro é recusado. `x_recorte.txt:45` `bin/tests/test_colher_rc.sh:921` `bin/tests/test_colher_rc.sh:982` `bin/tests/test_colher_rc.sh:1111` `bin/tests/test_rc_sem_colher.sh:1167` `bin/colher_rc.py:154`

**Escrita e leitura.** Wrapper e colheita publicam PROXIMO sob `lanca.lock`; a ACORDA lê os campos e serializa os disparos. O executor escreve `r.rc`; a espera acusa `sem_executor` se ele morrer sem recibo. A ACORDA grava hora, motivo, prova e rc da devolução, além de `RESERVADO` e `LANCADO`. A colheita grava origem e identidade em `SHA_PLANO` e o vínculo da TRAVA. Os dois consumidores usam `rc_sem_colher._trilha` e `acorda._passo`; a colheita acrescenta a prova da transição. `bin/codex_pergunta.sh:602` `bin/colher_rc.py:330` `bin/colher_rc.py:374` `bin/acorda.py:234` `bin/acorda.py:421` `bin/acorda.py:542` `bin/acorda.py:580` `bin/acorda.py:652` `bin/rc_sem_colher.py:333` `bin/rc_sem_colher.py:430` `bin/rc_sem_colher.py:743`

**FILA.** Seis itens da j14 seguem: plano manual com gatilho alheio, `touch` que reabre prazo, TRAVA substituída sem vínculo, linha parcial que a espera ignora enquanto os escritores param, infra de impacto saindo 1 e recusa sem indicar a saída via TRAVA. Somam-se os ramos sem caso de trilha legada ou inconsistente e a skill que chama a ACORDA de escritora única embora a recuperação de executor morto preveja recibo da sessão. `x_laudo_j14.md:4` `bin/acorda.py:393` `bin/acorda.py:594` `bin/colher_rc.py:210` `bin/colher_rc.py:283` `bin/colher_rc.py:339` `bin/rc_sem_colher.py:328` `bin/rc_sem_colher.py:344` `bin/suite_impacto.py:289` `.claude/skills/codex-e-agentes/SKILL.md:65` `bin/rc_sem_colher.py:104`

`PROIBIDOS` e `JUIZ-FECHADA` seguem iguais pelo delta fornecido. Os novos leitores e casos têm chamadas na cópia. Suíte integral, corrida real e aceite de 2 h em produção [nao verificado]. `bin/codex_pergunta.sh:292` `bin/codex_pergunta.sh:312` `bin/colher_rc.py:232` `bin/tests/test_colher_rc.sh:1213` `bin/tests/test_rc_sem_colher.sh:1605`

## 14/12 03:03 · sessao 495385deb88a · DP-LOTE-SEM-TRAVA · construtor · origem=Code

RESUMO: achado | proximo: Code executar a suíte, o RED na main e os dez mutantes | onde: app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:117

**Cura**

- **K1 e K3.** O lote normaliza os PKs e processa cada um uma vez. A porta abre uma transação por item, trava a origem na ordem da casa e relê a justificativa pendente com `select_for_update`. Já decidida tem mensagem própria. PK inexistente ou inválido conta como erro. Troca de dono conta como conflito, sem gravação, aviso ou incremento de rejeitadas. `app/ponto/views.py:1969`, `app/ponto/services/justificativa.py:117`, `app/ponto/services/justificativa.py:343`
- **K2.** Lote, avulsa e automática gravam por `_gravar_rejeicao`. As portas do DP gravam `status`, `aprovada_por`, `aprovada_em`, `motivo_rejeicao` e `atualizado_em`. A automática grava `status` e `descricao`, com o sufixo de auto-rejeição. A mudança em relação à main é a escrita parcial do DP. Os valores atribuídos a cada campo são os mesmos. `app/ponto/services/justificativa.py:327`, `app/ponto/services/justificativa.py:422`, `app/ponto/services/justificativa.py:451`
- **K4 e K5.** O lote agenda Web Push e FCM com `on_commit`, com os textos da main e registro de falha por canal. Na main, o `UPDATE` do lote ocorria em autocommit e o cartório registrava a exceção depois. Sob o novo `atomic`, o erro de SQL pode abortar o item. O receiver da Justificativa usa savepoint para o julgamento da rejeição do DP e faz o rollback antes do registro da falha. Os receivers de Batida e Ausência passam pelo ramo sem savepoint. A contagem de consultas em execução está [nao verificado]. `app/ponto/views.py:1937`, `app/ponto/views.py:1983`, `app/ponto/signals.py:97`, `app/ponto/signals.py:168`, `app/ponto/signals.py:198`, `app/core/observ.py:86`
- **K6 e K8.** A aprovação avulsa e a rejeição automática dos chamados ficaram nos testes como concorrentes reais do lote, com duas conexões PostgreSQL. A troca de dono é simulada com um `UPDATE` na segunda transação, sem depender do admin. O diff de produção se limita a `views.py`, `services/justificativa.py` e `signals.py`. `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:48`, `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:242`, `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:271`, `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:285`, `app/ponto/views.py:1937`, `app/ponto/services/justificativa.py:327`, `app/ponto/signals.py:198`

**Leitores do censo.** A aprovação em lote, a avulsa e a materialização de saída chamam `travar_origem_antes`. A rejeição avulsa chama a porta por PK. Os dois fechos do cartório e o reconciliador chamam a rejeição automática. `app/ponto/views.py:1872`, `app/ponto/services/justificativa.py:168`, `app/ponto/services/justificativa.py:524`, `app/ponto/services/justificativa.py:461`, `app/ponto/services/cartorio.py:1137`, `app/ponto/services/cartorio.py:1858`, `app/chamados/reconciliador.py:663`

**K7 · Mutantes e asserções esperadas**

| Mutante em `app/mutantes_c11/` | Teste e asserção que deve derrubá-lo | [nao verificado]
|---|---|
| `01` tira o `select_for_update` da justificativa | Lote ganha da aprovação. Exige `FOR UPDATE` na justificativa antes do `save`. `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:254` |
| `02` tira o filtro `pendente` | DST ganha do lote. Exige que a descrição com o sufixo automático, o carimbo antigo e os campos de decisão vazios sobrevivam à tentativa do DP. `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:271` |
| `03` troca a trava da origem por leitura simples do dono | Aprovação ganha do lote e lote ganha da aprovação. Ambos exigem que o concorrente espere pela trava do colaborador. `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:215`, `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:242`, `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:254` |
| `04` tira a conferência do dono | Troca de dono. Compara a linha inteira e exige que só o `colaborador_id` tenha mudado. `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:297` |
| `05` põe o lote inteiro numa transação | Erro no segundo item. Exige que o primeiro aviso já tenha saído quando começa a gravação do segundo. `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:386` |
| `06` chama o aviso imediatamente | Aviso no commit e falha por canal. Ambos exigem zero chamadas antes do commit. O segundo também exige uma tentativa por canal e o registro da falha. `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:339`, `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:347` |
| `07` troca a escrita parcial por `save()` | Lote ganha da aprovação. Exige os cinco `update_fields` do DP. `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:263` |
| `08` converte repetido em erro | PK repetido com zeros à esquerda. Exige sucesso, duas rejeições e duas tentativas por canal. `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:307` |
| `09` converte já decidida em erro | Lote misto. Exige mensagem própria para a decidida e exatamente dois erros, do inexistente e do inválido. `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:319` |
| `10` troca o savepoint do julgamento por contexto vazio | Erro real de SQL injetado na leitura da célula. Exige rejeição persistida e os dois canais lendo `rejeitada` em autocommit. Na main, a asserção de julgamento dentro da transação é o RED esperado. `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:394`, `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:424` |

Conferi a sintaxe, o diff e a aplicação isolada dos dez patches com `git apply --check`. Em memória, conferi a independência dos canais e a ordem de rollback e registro. Suíte, RED na main, execução dos mutantes em PostgreSQL e efeitos em produção estão [nao verificado]. `app/mutantes_c11/01-sem-select-for-update.patch:1`, `app/mutantes_c11/10-sem-savepoint-do-julgamento.patch:1`, `app/ponto/views.py:1937`, `app/ponto/signals.py:106`

## 14/12 02:53 · sessao a759cbc7f5b1 · DP-LOTE-SEM-TRAVA · leitura · origem=Code

RESUMO: achado (REDUZIR) | proximo: isolar a rejeição em lote sobre a main | onde: app/ponto/views.py:1957

**1. Admin × aprovação — regressão da c10, fila fora da fatia.** Staff autorizado inclui ou edita pelo `/admin/`; o DP aprova pela fila, avulsa ou em lote. A main já podia pedir B tarde ao retratar o Chamado de B ligado à justificativa de A. A c10 acrescentou a outra ponta do ciclo: a inclusão de outra justificativa de A pode segurar B, de PK menor, enquanto espera A. Na c9 essa inclusão só pedia A. O pior efeito demonstrável é um ato abortado, inclusive a aprovação e a eventual Batida criada nela. Dinheiro errado, exportada alterada e corrupção silenciosa [nao verificado]. O PRINCÍPIO põe esse risco reversível na fila após o recorte. `x_1_laudo_c10.md:5` · `x_6_diff_contra_main.patch:80` · `app/config/urls.py:24` · `app/ponto/admin.py:84` · `app/ponto/views.py:1872` · `app/ponto/views.py:2004` · `app/ponto/services/justificativa.py:244` · `app/chamados/reconciliador.py:580` · `CLAUDE.md:158`

**Sonda.** Em juliani, 0 atos de Justificativa no `LogEntry`, 0 vínculos cruzados nos dois sentidos, 399 pendentes e 26 staff ativos, dos quais a sobreposição com os 10 superusuários [nao verificado]. É zero encontrado no recorte, inclusive com tentativas abortadas fora da contagem. O formulário do admin ainda pode escolher A e um Chamado de B, ou trocar o dono preservando a origem. App, web e cron buscam ou criam a origem pelo próprio colaborador. `x_5_medida_prod.txt:2–14` · `x_3_decisao_laco_c9.md:5` · `app/ponto/models.py:139` · `app/ponto/models.py:176` · `app/ponto/admin.py:84` · `app/ponto/services/justificativa.py:22` · `app/api/views.py:1928` · `app/ponto/views.py:1656` · `app/ponto/management/commands/processar_alertas_turno.py:317`

**Saídas do admin.** **(a)** Fechar o ciclo também nas aprovações exige travar os dois donos em ordem e revalidar antes da escrita. O custo é mais contenção e possível conflito com nova tentativa. **(b)** Antecipar só a trava do dono cobre o POST com dono estável. Com o universo de Chamados desse dono, resta o ciclo das exclusões cruzadas da c9. **(c)** Escolho diff zero no admin. Se a trava nova do POST acompanhar a obra, reabre a c7: admin segura a justificativa e espera o dono, enquanto o POST segura o dono e espera a justificativa. O POST pode abortar, ou a lavra do admin pode reverter com erro registrado. Excluir o hunk da entrega sobre a main dispensa `!`; o arquivo em produção fica como está. A origem da trava do POST contra `034d5cce2` [nao verificado]. `x_2_laudo_c9.md:5` · `x_3_decisao_laco_c9.md:7` · `app/api/views.py:1928` · `app/ponto/signals.py:104` · `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:520` · `CLAUDE.md:181`

**2. FCM — a janela da c9 bloqueia, o risco legado vai à fila.** No repasse, chamado pelo cron e por ação manual, a main enviava dentro da trava já tomada. A c9 passou a despachar após o commit com token capturado, podendo mandar a revisão de A ao aparelho já registrado em B. A c10 fechou essa janela com releitura sob trava, contrariou o corte x_3 e estendeu o callback a abertura, agregação e âncora. O título e o motivo continuam no payload e podem aparecer para B após troca de sessão, risco também presente na main. Entrega indevida observada [nao verificado]. `x_2_laudo_c9.md:6` · `x_3_decisao_laco_c9.md:17` · `x_4_brief_c10.md:25` · `x_6_diff_contra_main.patch:41` · `app/ponto/management/commands/detectar_ausencias.py:821` · `app/chamados/services/acoes_disputa.py:229` · `app/chamados/services/disputa_emissao.py:686,702,1073,1335,1426,1953` · `app/chamados/fcm_utils.py:73`

- **Suspender** tira o FCM do repasse. Quem depende dele perde esse aviso. São 512 com só FCM na sonda, e quantos receberiam repasse [nao verificado]. Essa supressão exige `!` por mudar produto fora do pedido. **Manter c10** conserva o canal, deixa sem FCM aquele despacho quando A já perdeu o token e faz escritores do mesmo colaborador esperar a rede. O adiamento nas demais portas excede o pedido. **Forma da main**, escolhida, preserva a oferta do canal sem `!`. Pode enviar antes de um rollback e ler token de uma instância já carregada. Nas duas formas que enviam, o aparelho pode exibir depois o motivo de A. O corte x_3 era contestável e K4 não vale como `!`. `x_5_medida_prod.txt:14` · `x_6_diff_contra_main.patch:33` · `app/api/views.py:2424` · `app/chamados/services/disputa_emissao.py:1161,1953` · `app/chamados/fcm_utils.py:73,103` · `CLAUDE.md:181,199,217`

**DECIDIDO PELA LEI 7b: REDUZIR ESCOPO | contestável.** Só a rejeição em lote sobre a main, com suíte inteira verde. Donos propostos para a fila: Ponto/Admin para corridas e tela antiga, Ponto/Cartório para sinal de Batida, Ponto/API e cron para vínculos, App/Notificações para destino e sessão do FCM. `CLAUDE.md:158,163,167,203` · `app/docs/BACKLOG.md:2482` · `x_1_laudo_c10.md:8–15`

- **Lote** — `app/ponto/views.py` e `app/ponto/services/justificativa.py`. Atomic por PK, releitura pendente, escrita parcial e aviso após commit. Troca de dono vira conflito sem escrita nem aviso. RED com DST vencendo e preservando a descrição. Mutante remove o filtro `pendente`. `app/ponto/views.py:1975` · `app/ponto/services/justificativa.py:323,345` · `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:399,713`
- **Admin** — diff zero em `app/ponto/admin.py`; sem hunks da obra no POST do app. RED contra a c10 exige arquivo idêntico ao da main. Mutante recoloca a trava antecipada no `save_model`. `x_6_diff_contra_main.patch:80` · `app/ponto/admin.py:84` · `app/api/views.py:1928`
- **Repasse** — diff zero em `app/chamados/services/disputa_emissao.py`. RED contra a c10 exige um despacho FCM elegível antes de sair do atomic do repasse. Mutante adia esse despacho com `on_commit`. `x_6_diff_contra_main.patch:41` · `app/chamados/services/disputa_emissao.py:1073,1335,1961`

## 14/12 02:50 · sessao 1e092e1aa2de · PAR-PELO-TURNO · leitura · origem=Code

RESUMO: bloqueia 6 | fila 1 | proximo: fechar o dono do par antes do recorte e provar pelas portas reais | onde: app/ponto/services/fechamento.py:444

Comparei por leitura com a base `9dc391ff3` descrita no diff. O checkout Git da base, a execução Django e a incidência em produção dos seis vetores ficam [nao verificado]. O 7b bloqueia regressão, dinheiro errado e entrega obrigatória pendente. A AKITA 6 pede porta de produção ou dado real, e a 9 exige o recorte literal do aval. `CLAUDE.md:24–32,158–170`

### Os seis achados

1. **BLOQUEIA se os dois pares fecham como na sonda.** Devido **1.740/0 min** (`1.500 + 240`), observado **1.740/240**, com **240 noturnos de relógio repetidos**. No corte 21, o feriado da sonda é **19/11**, penúltimo dia. A primeira saída é no último dia, **20/11**, e o segundo par começa cinco horas depois, em **21/11**. A exceção do feriado usa o dia da jornada e o vão estrito. Com dia comum ou vão de 6 h, o devido seria **1.500/240**, mantendo os pares e os créditos. Feriado, escala, vínculo, batidas e POST são cadastráveis. O lote é sintético, e sua reprodução com DNA, ata e régua gravados fica [nao verificado]. Na main, se o teto diário separar as pontas do par de 25 h e o segundo fechar em 21/11, a conta dos fechados é **0/240**. Se a main fechar os mesmos pares com crédito integral nas mesmas cargas, a herança legada também permite **1.740/240**. Qual dessas condições vale na sonda exata [nao verificado]. **RED:** POST das duas abertas, **29 h/0**, cada identidade uma vez, com a variante de 6 h. **Mutante:** cortar a entrada de 19/11 da carga direita. A fonte da cura é o fechamento. Se o motor precisar consumir o dia já resolvido, a tabela 2, linha **52**, cobre o consumo, sem cobrir o novo desenho da passagem. `x_01_laudo_v6_12a.md:5` · `app/docs/CORTES.md:666` · `app/core/urls.py:42` · `app/ponto/urls.py:9–13,31` · `app/ponto/janelas.py:12–24` · `app/ponto/services/fechamento.py:344–449` · `app/ponto/turnos.py:1490–1525` · `app/ponto/motor_calculo_v2.py:2903–2971` · `x_gabarito_e_limites_do_motor.md:52`

2. **BLOQUEIA se a troca real fecha os pares da sonda.** A L-132 deixa o par que começou no 12x36 em D e atribui o seguinte ao Comercial em D+1. Devido **540/240**, inclusive com feriado em D na variante sem dobra. A sonda dá **540/0** em dia comum e **780/0** com feriado. A tela de vínculo grava a mudança com data de início. Batidas apuráveis e o POST chegam ao mesmo laço, com a porta aberta só no lado 12x36. A troca exata e os quatro papéis da sonda são sintéticos. Na main, **540/240** é o resultado se ambos os fechados e a troca forem confirmados. Se ambos fecharem sem essa confirmação e herdarem D, a conta sem recorte é **780/0**. O resultado da main para a alimentação exata e a origem do desvio ficam [nao verificado]. **RED:** troca pela tela, quatro batidas e POST, **9 h e 4 h** nos dias respectivos, repetido com feriado. **Mutante:** permitir que o Comercial herde o segundo par de volta para D. Resolver o dia no fechamento. A linha **52** cobre transportar e consumir o dia no motor. A tabela não libera uma mudança geral na conta Comercial. `x_01_laudo_v6_12a.md:6` · `app/docs/LEIS.md:155,162` · `app/colaboradores/urls.py:13` · `app/colaboradores/services/vinculo.py:171–225` · `app/ponto/services/fechamento.py:386–449,1034` · `app/ponto/motor_calculo_v2.py:2914–2971,3845` · `x_gabarito_e_limites_do_motor.md:52,62`

3. **BLOQUEIA, regressão da publicação C9.** Com janela **de saída** vigente, extra fixa de **60** no DNA, sem pausa e sem autorização, o devido é **240 min desde 08h**. O wizard aceita a extra fixa, o vínculo lê o DNA e o comando `lavrar_he_pendente --apply` ou seu cron leva a apuração à Gestão. A sonda foi montada em memória com insumos cadastráveis. Na main, com DNA `19h–07h` governando o fecho, **1.020 > 960** separa o par, portanto há **0 min nesse par fechado**. A pendência que o espelho legado publicaria pelas luzes ou pelo recorte fica [nao verificado]. A obra passa a creditar o par e publica **300** de pendência. Os **60** entram na base e reaparecem em `pontas_he`, porque `_publicar_particao` troca 08h por 07h. `minutos_base_da_he=780`, `saida_da_base_da_he=08h` e a cauda de **240** já dão a conta certa. `pendencias_publicadas_por_dia` soma, o espelho repassa e a Gestão lê o total. **RED:** Gestão **240 às 08h**, com **T1.020/N420/HE0/0**, e controle sem janela para o marco C9 bruto. **Mutante:** voltar a sobrescrever o limite efetivo pelo bruto. **Motor sim**, no publicador, tabela 2 **51 e 53**. `x_01_laudo_v6_12a.md:7` · `app/escala/views_wizard.py:98` · `app/escala/services/cadastro_tipo.py:258` · `app/escala/models.py:1349–1380` · `app/ponto/turnos.py:1498–1525` · `app/ponto/motor_calculo_v2.py:2064–2095,2142–2175` · `app/ponto/janela_he.py:203–227` · `app/ponto/services/espelho.py:729–737,801–803` · `app/ponto/services/he_pendente_lavrado.py:58–110` · `app/config/crons.py:1691` · `x_entregas.md:9`

4. **BLOQUEIA, regressão de apresentação.** Devido **`sem_decisao`** nas duas telas depois da revogação, enquanto houver ponta. A recusa histórica permanece consultável, e a decisão vigente é definida por `vigentes()`. O cron de ponta pequena pode criar a recusa. Depois de a medida ultrapassar o limite, `lavrar_he_pendente --apply` pode revogá-la em competência aberta. Há fixture pela porta, e a confirmação das duas telas nessa fixture fica [nao verificado]. A main apresentava **`sem_decisao` nas duas** pelo leitor vigente, embora o mapa financeiro já incluísse recusas do sistema revogadas. A candidata apresenta **`nao` no espelho** e **`sem_decisao` na Gestão**. **Cura/RED:** o espelho usa seu leitor vigente existente também nos dias com medida publicada. No vetor de **30 min**, cobrar **30 e `sem_decisao`** nas duas saídas após a revogação. **Mutante:** voltar a usar `medida['estado']` no rótulo. **Motor dispensável.** A tabela 2 não precisa de âncora de motor. `app/ponto/models.py:1283–1287` · `app/config/crons.py:1691–1706` · `app/ponto/portas/he.py:537–566` · `app/ponto/tests/test_par_pelo_turno_v6_volta6.py:261–272` · `app/ponto/services/gestao_he.py:69–100` · `app/ponto/services/espelho.py:938–955` · `app/ponto/services/he_pendente_lavrado.py:229–250`

5. **BLOQUEIA, regressão de escopo.** Em versão 4, **300 − 240 = 60 min de HE50**, HE100 **0**, para o fallback legado da sonda. Na fatia elegível, falha do previsto exige **zero escritas financeiras** e Pauta ao DP. O POST e o cadastro existem. O `None` da sonda é falha injetada, e o cadastro normal devolve número ou **0**. Falha real [nao verificado]. A main seguia com **60/0** nesse fallback. A candidata apura **60/0** internamente e omite o colaborador inteiro porque junta a falha antes de testar a elegibilidade da fatia. É o mesmo achado do nº 5 da parte b. **Cura/RED:** conter na origem por fatia. Pelo POST, cobrar **1 h de HE50** no legado e **0 escritas + 1 Pauta** no elegível, com outro colaborador gravado. **Mutante:** acumular o `None` legado no veto, inclusive em competência mista. **Motor dispensável**, tabela 2 **63**. `app/escala/utils.py:2391–2435` · `app/ponto/motor_calculo_v2.py:1523–1568` · `app/ponto/views.py:1276` · `app/ponto/services/fechamento.py:172–193,467–476,1037–1064` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:61–79` · `x_02_laudo_v6_12b.md:9` · `x_aval.txt:2–3`

6. **BLOQUEIA o pouso, exposição legada.** Devido **zero escritas**, inclusive se os valores coincidirem. O POST, `lavrar_dias_pagos` e `lavrar_retrato_folha --apply` são portas reais. A versão histórica fecha a porta de cálculo da PAR e também deixa a 08 exportada e a 10 paga sem TXT fora do veto específico. A main já deixava os escritores alcançáveis. O número de escritas efetivas [nao verificado]. É o mesmo requisito de acervo do nº 6 da parte b. **Cura/RED:** no caminho do pouso, consultar `exportada ou paga` sob a trava da entrega, antes da primeira escrita. Cobrar **0 escritas** em mensal, diária, ajuste, ata e retrato na matriz 08–12, com controle aberto gravando. **Mutantes:** exigir versão elegível ou trocar `ou` por `e`. **Motor dispensável**, tabela 2 **63**. A L-113 continua regendo o ato próprio fora do pouso. `x_aval.txt:3` · `x_gabarito_e_limites_do_motor.md:63,90` · `app/docs/LEIS.md:160–161` · `app/ponto/services/fechamento.py:39–53,798,1178–1207,1957–1999` · `app/ponto/services/cartorio.py:1316–1344` · `app/ponto/management/commands/lavrar_dias_pagos.py:107–110` · `app/folha/management/commands/lavrar_retrato_folha.py:75–89`

**Placar de origem:** **3 criados confirmados** (3–5), **1 preexistente confirmado** (6), **2 sem origem fechada** (1–2). A fila é **10→11**, com dono **PAR**, conforme a decisão de seguir sem mecanismo citada no laudo. O aval literal dessa decisão [nao verificado]. `x_01_laudo_v6_12a.md:5–14` · `x_diff_producao.txt` [nao verificado quanto à execução da main] · `x_aval.txt:2–3`

### Viradas e pouso [nao verificado]

A admissão única deduplica **dentro de uma chamada** e só depois da herança. No **1**, a carga direita perde a entrada anterior. No **2**, os dois juízos da troca são compartilhados, mas a confirmação e a herança ainda são consumidas por cada motor sobre os períodos que ele montou. O Comercial pode herdar para D e descartar o par pelo limite da fatia. O fechamento é o ponto comum fora do motor. Hoje ele compartilha respostas da borda de troca e concatena resultados. Fazer as fatias lerem **um único dia financeiro por identidade**, inclusive entre competências, exige **desenho**: lote suficiente antes do recorte, juiz existente, confirmação da troca, a6 e transporte do dono até a escrita. O teste de classe compara o multiconjunto de `(PK entrada, PK saída, dia, competência)` das janelas separadas com o lote conjunto, multiplicidade **1**. `app/ponto/services/fechamento.py:380–449,489–508` · `app/ponto/motor_calculo_v2.py:2818–2836,2889–2971` · `app/docs/LEIS.md:119,155,159`

- **Curar agora:** custa fechar esse desenho e provar pelo POST as variantes de duplicação, perda, feriado e 26 h. É a saída sustentada para erro no caminho autorizado. `CLAUDE.md:24–32,162–169` · `app/docs/LEIS.md:138,155,159` · `app/docs/CORTES.md:666`
- **Pousar com caso declarado:** custa provar paridade na porta real, identificar todos os atingidos e obter decisão para diferir uma obrigação do núcleo. Main igual ou pior e censo zero, sozinhos, deixam o portão da regra em aberto. A Pauta DP existente recebe casos sem resposta e comparações previstas no aval. Seu uso para dispensar a cura de 1–2 [nao verificado]. `CLAUDE.md:162–170` · `app/docs/LEIS.md:138,159` · `x_aval.txt:2–4` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:61–79,202–204`
- **Retirar o delta que cria o erro:** custa localizar o delta, provar o retorno à main e repetir os controles das duas leis. O aval sustenta retirar efeito da PAR do **Comercial**. Recuar o C9 ou o crédito único no **12x36 elegível** exige novo recorte explícito. `CLAUDE.md:31–32` · `x_aval_b_2005.txt:1` · `x_aval.txt:2–4` · `app/docs/PROMPTS.md:3667–3675`

### Censo em leitura

A contagem que pode reabrir a fila **10→11** é a de **mesmos quatro PKs**, com o segundo par já creditado em 10 e readmitido em 11. O dado mostra **zero vãos de até 6 h nas viradas observadas**, com controles não vazios em 10 e 11. Dezembro completo e a conciliação por PK com o pago [nao verificado]. O script conta exposição de **1–6** e controles no universo do fechamento das empresas 1–4, competências 08–12/2026. As contagens geométricas são candidatas. Crédito efetivo por par e falhas históricas ficam [nao verificado]. `x_medida_da_virada.txt:3–25` · `app/ponto/services/fechamento.py:575,1957–1990` · `app/ponto/models.py:319–325,382` · `app/ponto/turnos.py:1594,1934,3071`

```python
from collections import Counter
from datetime import timedelta

from django.db import connection, transaction
from django.utils import timezone

from colaboradores.models import Empresa
from core.feriados import feriados_do_colab
from escala.alimentacao import celulas_do_periodo, escalas_do_periodo, vinculo_do_dia
from escala.servico_jornada import eh_turno_partido_do_tipo, turno_cruza_meia_noite
from escala.utils import marcos_dna_periodo, minutos_previstos_do_dia
from folha.models import RetratoFolha
from ponto.janelas import janela_fechamento, limites_das_batidas_da_apuracao
from ponto.models import DecisaoHE as HE, DiaPago, FechamentoMensal
from ponto.services.cartorio import versao_he_por_jornada, versao_para
from ponto.services.fechamento import marcos_da_competencia, universo_da_competencia
from ponto.turnos import batidas_apuraveis, c9_do_turno, marcos_do_template
from ponto.turnos import papel_por_minuto_da_ata, turnos_de_batidas, turnos_do_colab

ano, um, agora = 2026, timedelta(days=1), timezone.now()
campos = ("colabs marcas fechados controle_borda borda_ate6 borda_eq6 "
          "a1 a2 a3 a4 previstos_lidos a5_legado a5_elegivel a6_exportada "
          "a6_paga_sem_txt mensal diaria ajuste ata retrato janela_incompleta").split()

def familia(ec):
    if ec is None:
        return None
    te = ec.tipo_escala
    base = te.tipo_base
    if te.tipo_ciclo != "intermitente" and base.startswith("turno_partido"):
        if te.hora_inicio and te.hora_fim and not eh_turno_partido_do_tipo(te):
            base = "12x36_com_escala" if turno_cruza_meia_noite(te.hora_inicio, te.hora_fim) else "comercial"
    if te.tipo_ciclo == "12x36" and (
        base == "12x36_com_escala" or (base == "12x36" and te.hora_inicio)
    ):
        return "12x36"
    return "comercial" if base == "comercial" and te.tipo_ciclo != "intermitente" else None

def fechados(turnos):
    return sorted((t for t in turnos if t.entrada and t.saida),
                  key=lambda t: t.entrada.timestamp)

with transaction.atomic():
    with connection.cursor() as cursor:
        cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")
    for emp in Empresa._base_manager.filter(pk__in=(1, 2, 3, 4)).order_by("pk"):
        for mes in range(8, 13):
            n = Counter(dict.fromkeys(campos, 0))
            ini, fim = janela_fechamento(mes, ano, emp)
            a, b = ini - 2 * um, fim + 2 * um
            lo, hi = limites_das_batidas_da_apuracao(a, b, he_por_jornada=True)
            n["janela_incompleta"] = int(agora < limites_das_batidas_da_apuracao(
                ini, fim, he_por_jornada=True)[1])
            nova = versao_he_por_jornada(versao_para((ano, mes), emp, assunto="he"))
            universo = universo_da_competencia(mes, ano, emp.pk)
            ids = universo.values_list("pk", flat=True)
            marco = marcos_da_competencia(emp.pk, mes, ano)
            acervo = marco["exportada"] or marco["paga"]
            n["a6_exportada"] = int(marco["exportada"])
            n["a6_paga_sem_txt"] = int(marco["paga"] and not marco["exportada"])
            if acervo:
                filtro = dict(colaborador_id__in=ids, ano=ano, mes=mes)
                n["mensal"] = FechamentoMensal.objects.filter(**filtro).count()
                pagos = DiaPago.objects.filter(**filtro)
                n["diaria"] = pagos.filter(tipo=DiaPago.TIPO_DIA).count()
                n["ajuste"] = pagos.filter(tipo=DiaPago.TIPO_AJUSTE).count()
                n["retrato"] = RetratoFolha.objects.filter(empresa=emp, ano=ano, mes=mes).count()
            for c in universo.iterator():
                n["colabs"] += 1
                marcas = list(batidas_apuraveis(c, lo, min(hi, agora)))
                n["marcas"] += len(marcas)
                cels = celulas_do_periodo([c.pk], a, b)
                ecs = escalas_do_periodo(c.pk, a, b, mais=[
                    cel.escala_geradora_id for cel in cels.values() if cel.escala_geradora_id])
                donos = {a + i * um: vinculo_do_dia(c.pk, a + i * um, ecs, celulas=cels)
                         for i in range((b - a).days + 1)}
                feriados = feriados_do_colab(c, a, b, vinculos=ecs, celulas=cels)
                if acervo:
                    n["ata"] += sum(bool(cel.ata) for (_, d), cel in cels.items() if ini <= d <= fim)
                recusas = HE.objects.filter(colaborador=c, data__range=(ini, fim),
                                             estado=HE.NAO, origem=HE.ORIGEM_SISTEMA)
                revogadas = set(recusas.filter(revogada_em__isnull=False).values_list("data", flat=True))
                autorizadas = set(HE.objects.vigentes().filter(
                    colaborador=c, data__range=(ini, fim), estado=HE.AUTORIZADO
                ).values_list("data", flat=True))
                antigo = fechados(turnos_do_colab(c, a, b, ate=agora)) if marcas else []
                n["fechados"] += len(antigo)
                for p, q in zip(antigo, antigo[1:]):
                    if p.data_turno <= fim < q.data_turno:
                        vao = (q.entrada.timestamp - p.saida.timestamp).total_seconds()
                        n["controle_borda"] += 1
                        n["borda_ate6"] += int(0 <= vao <= 21600)
                        n["borda_eq6"] += int(vao == 21600)
                pares_a1, pares_a3 = set(), set()
                for ec in ecs:
                    if familia(ec) != "12x36" or not marcas or not nova:
                        continue
                    mi, _ = marcos_do_template(ec.tipo_escala)
                    dna = None if mi and len(mi) > 2 else marcos_dna_periodo(c.pk, a, b, celulas=cels)
                    papeis = papel_por_minuto_da_ata(
                        c, a, b, celulas={d: cel for (_, d), cel in cels.items()},
                        batidas=marcas, escalas={c.pk: ecs})
                    pares = fechados(turnos_de_batidas(marcas, ec.tipo_escala, marcos_por_dia=dna,
                                                       papel_por_minuto=papeis, teto_do_dia_sinaliza=True))
                    for p, q in zip(pares, pares[1:]):
                        d, e = p.data_turno, q.data_turno
                        vao = (q.entrada.timestamp - p.saida.timestamp).total_seconds()
                        if (ini <= d <= fim < e and donos.get(d) == donos.get(e) == ec
                                and d in feriados and 0 <= vao < 21600
                                and timezone.localdate(p.entrada.timestamp) < fim):
                            pares_a1.add((p.entrada.pk, p.saida.pk, q.entrada.pk, q.saida.pk))
                    for p in pares:
                        d = p.data_turno
                        if not (ini <= d <= fim and donos.get(d) == ec and d not in autorizadas):
                            continue
                        janela = emp.janela_he_ativa and emp.janela_he_saida_ativa
                        if (c9_do_turno(p) and janela and emp.janela_he_desde
                                and d >= emp.janela_he_desde
                                and ec.extra_declarada_do_dia(d, celulas=cels)[1] > 0):
                            pares_a3.add((p.entrada.pk, p.saida.pk))
                n["a1"] += len(pares_a1)
                n["a3"] += len(pares_a3)
                dias_com_marca = {timezone.localdate(m.timestamp) for m in marcas}
                for d, ec in donos.items():
                    if not ini <= d <= fim or ec is None:
                        continue
                    elegivel = nova and familia(ec) == "12x36"
                    if elegivel:
                        n["a2"] += int(familia(donos.get(d + um)) == "comercial"
                                       and {d, d + um} <= dias_com_marca)
                        n["a4"] += int(d in revogadas and d in dias_com_marca)
                    n["previstos_lidos"] += 1
                    try:
                        with transaction.atomic():
                            sem_resposta = minutos_previstos_do_dia(c, d, celulas=cels) is None
                    except Exception:
                        sem_resposta = True
                    n["a5_elegivel" if elegivel else "a5_legado"] += in

[truncado em 20000 de 21965 caracteres]

## 14/12 02:47 · sessao 53591515a3dd · DP-LOTE-SEM-TRAVA · verificador · origem=Code

RESUMO: bloqueia 2 | fila 6 | proximo: retirar o FCM do repasse conforme o laço e fechar o ciclo admin–aprovação | onde: app/ponto/admin.py:57

### BLOQUEIO

1. **O admin ampliou um ciclo de produção com a aprovação.** Uma justificativa de A pode conservar a origem num Chamado vivo de B após troca de dono. A aprovação trava A e esse Chamado, grava a justificativa e pede B ao retratar a origem. Se B tem PK menor, uma inclusão ou edição de outra justificativa de A com origem em B pode segurar B enquanto espera A. Na c9, essa inclusão só pedia A. O ciclo pode abortar um dos atos. Dinheiro errado, exportada alterada e corrupção silenciosa [nao verificado]. `app/config/urls.py:24` · `app/ponto/admin.py:38` · `app/ponto/admin.py:84` · `app/chamados/models.py:3201` · `app/ponto/services/justificativa.py:147` · `app/ponto/services/justificativa.py:244` · `app/chamados/reconciliador.py:580`
2. **O corte do laço ficou pendente.** O laço manda suspender o FCM do repasse. O brief manda mantê-lo sob trava, e a volta seguiu o brief. A mudança também alcançou abertura, agregação e âncora. A trava protege o despacho contra uma transferência já concluída. O conteúdo continua no payload e pode chegar depois da troca de sessão. Aval para mudar o corte, entrega a outra pessoa, dinheiro e exportada [nao verificado]. `x_decisao_laco.md:17` · `x_brief_c10.md:25` · `app/chamados/services/disputa_emissao.py:686` · `app/chamados/services/disputa_emissao.py:702` · `app/chamados/services/disputa_emissao.py:1335` · `app/chamados/services/disputa_emissao.py:1426` · `app/chamados/fcm_utils.py:73`

### FILA

1. **Vínculo e cron, herdados.** O POST pode criar pendente com o Chamado ainda apontando para a terminal. A guarda do apontador lê antes da trava. No cron, `pos_20` pode impedir nova tentativa após falha. São portas reais com vínculo velho ou ausente sem erro para o operador. Dinheiro e exportada [nao verificado]. `app/api/views.py:1964` · `app/chamados/services/vinculos.py:81` · `app/ponto/management/commands/processar_alertas_turno.py:315`
2. **Decisão terminal e tela antiga, herdadas.** Retorno, saída informada e admin integral podem repor `pendente`. A materialização pode aprovar terminal e gerar Batida. Se a troca de dono precede a primeira leitura do serviço, o DP ainda atua pelo PK da tela antiga. Dinheiro e exportada [nao verificado]. `app/ponto/services/regularizacao.py:104` · `app/ponto/services/triagem_batida.py:265` · `app/ponto/admin.py:90` · `app/ponto/services/justificativa.py:138` · `app/ponto/services/justificativa.py:512`
3. **Sinal de Batida, herdado.** Em transação externa, o cartório da Batida segue sem o savepoint por dia usado por Ausência e Justificativa. Perda de batida, efeito persistido, dinheiro e exportada [nao verificado]. `app/ponto/signals.py:108` · `app/ponto/signals.py:172` · `app/ponto/signals.py:184` · `app/ponto/signals.py:205`
4. **Espera do FCM, reintroduzida frente à c9.** A linha fica presa da aquisição até o commit do callback, incluindo inicialização, envio e eventual limpeza do token. A cópia configura o Firebase sem prazo explícito. Prazo efetivo do SDK e duração real [nao verificado]. Esperam as APIs de token e os escritores do mesmo colaborador, inclusive o cartório e o reconciliador síncronos da Batida. O `INSERT` da Batida pode passar pela FK com `FOR NO KEY UPDATE`. O código demonstra espera no atendimento. Batida perdida, dinheiro e exportada [nao verificado]. `app/chamados/services/disputa_emissao.py:1953` · `app/chamados/fcm_utils.py:16` · `app/chamados/fcm_utils.py:85` · `app/chamados/models.py:3201` · `app/ponto/registro_batida.py:223` · `app/ponto/signals.py:172` · `app/ponto/signals.py:255` · `app/ponto/services/cartorio.py:1091`
5. **Mensagem imprecisa, criada pela volta.** Na troca detectada, o lote soma em “já estava(m) decidida(s)” e pode responder sucesso com zero rejeições. A avulsa diz “Justificativa ja foi processada.” Sync e triagem ignoram `None` e seguem com a Batida. A recusa ocorre antes da gravação e do aviso. `app/ponto/services/justificativa.py:349` · `app/ponto/services/justificativa.py:454` · `app/ponto/views.py:1981` · `app/ponto/views.py:1995` · `app/ponto/services/entrada_sincronizada.py:46` · `app/ponto/services/triagem_batida.py:608`
6. **Um RED de base cai antes da regra.** O teste dos dois crescimentos acessa `kwargs['chamados']`, ausente na chamada da c9. O recorte registra `ERROR`. Na candidata, o teste mede as duas tentativas, a liberação das travas, o aviso e a ausência de `LogEntry`. É falha de prova da base, sem porta de produção. `x_red.txt:3` · `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:691` · `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:704`

### Demais verificações

- **Travas e rollback.** Inclusão, edição e troca tomam Colaborador → Disputa → Chamado antes do `save`. Exclusão individual e em massa tomam a mesma ordem antes do log e do `SET_NULL`. Isso fecha as exclusões cruzadas da c9. App, web, cron, retorno e saída informada serializam pelo dono. DST chega pelo Chamado. Ausência começa Empresa → Colaborador → Ausência, Célula começa Colaborador → Célula, e o cartório adia a lavra que exigiria Empresa fora de ordem. A rejeição DP corta o acesso ao dono novo antes de gravar. A releitura do admin termina em duas tentativas. Com conjunto estável, passa na primeira. Dois crescimentos legítimos concorrentes podem gerar recusa. O conflito mostra erro e redireciona. Exceção que escapa do ato desfaz a gravação e, ao apagar, o `LogEntry` junto. Falha absorvida pelo sinal desfaz só a lavra afetada, registra o erro e pode deixar o formulário confirmar. Tela exata da exceção genérica [nao verificado]. `app/ponto/admin.py:55` · `app/ponto/admin.py:68` · `app/ponto/admin.py:84` · `app/ponto/admin.py:92` · `app/ponto/admin.py:104` · `app/chamados/models.py:82` · `app/api/views.py:1928` · `app/ponto/views.py:1638` · `app/ponto/management/commands/processar_alertas_turno.py:398` · `app/ponto/services/regularizacao.py:90` · `app/ponto/services/triagem_batida.py:265` · `app/chamados/reconciliador.py:660` · `app/ponto/services/ausencia.py:75` · `app/ponto/portas/celula.py:703` · `app/ponto/services/cartorio.py:2426` · `app/ponto/signals.py:104`
- **Campos.** Admin grava o formulário inteiro. App, web, cron, retorno e saída informada escrevem os dados do pedido, conforme a porta. DP e materialização escrevem decisão, autor, hora e batida gerada. Rejeição humana grava motivo e carimbo. A automática grava status e descrição. Painel lê a decisão, Folha lê o dia da aprovada, e `atualizado_em` vale como fato novo no cartório e como data de decisão no contador DP. App, web e cron escrevem a origem e chamam o apontador inverso. O admin e o DST leem ambos os vínculos. Aprovação lê a origem e a premissa do Chamado lê o inverso. As APIs gravam o token, logout, reset e limpeza o zeram, FCM o lê como endereço e o painel de canais como disponibilidade. O emissor fornece dono e motivos da disputa ao callback. Outro leitor de latitude/longitude da Justificativa [nao verificado]. `app/ponto/models.py:139` · `app/ponto/admin.py:84` · `app/api/views.py:1952` · `app/ponto/views.py:1705` · `app/ponto/management/commands/processar_alertas_turno.py:399` · `app/ponto/services/regularizacao.py:96` · `app/ponto/services/triagem_batida.py:266` · `app/ponto/services/justificativa.py:225` · `app/ponto/services/justificativa.py:301` · `app/ponto/services/justificativa.py:325` · `app/ponto/views.py:1819` · `app/ponto/services/cartorio.py:413` · `app/ponto/services/fechamento.py:872` · `app/chamados/models.py:1333` · `app/api/views.py:2424` · `app/api/views.py:2445` · `app/api/views_core.py:995` · `app/core/credenciais.py:166` · `app/core/canal.py:22` · `app/chamados/services/disputa_emissao.py:602`
- **Avisos.** Um callback por chamada elegível, descartado no rollback, imediato em autocommit e executado após o commit externo quando há transação. Texto e URL preservados. Web usa as assinaturas ativas do colaborador e sai primeiro. FCM relê o token sob trava. A transferência serializada que termina primeiro deixa o token vazio. Os canais tratam e registram exceções separadamente. Entrega exatamente uma vez e exclusividade do token sob dois cadastros simultâneos [nao verificado]. `app/chamados/services/disputa_emissao.py:1913` · `app/chamados/services/disputa_emissao.py:1942` · `app/chamados/services/disputa_emissao.py:1961` · `app/chamados/push_utils.py:24` · `app/chamados/fcm_utils.py:85` · `app/colaboradores/fcm.py:49` · `app/api/views_core.py:995`
- **REDs, mutantes e selos.** O recorte relata **207 verdes**. Os outros quatro REDs novos atingem a regra esperada. C10-01 exige espera pelos dois donos e trava dos Chamados, C10-02 exige zero decisões com a linha ainda pendente, C10-03 exige zero despachos após transferência e C10-04 exige espera no `UPDATE` durante o despacho. Os oito refeitos mantêm os alvos declarados: C2-01 trava física, C2-02 filtro pendente, C2-10 rollback antes de propagar, C8-03/04 adiamento por canal, C8-05 silêncio e previstos na chamada, C9-01/02 trava do admin antes da escrita. Os testes de push preservam rollback, texto e destinatário e passam a exigir FCM travado. O selo sem banco ainda exige trava, dia da célula, dia declarado e 400 na ambiguidade. A prova de virada permanece, com a ordem medida em SQL. Identidade Git, suíte integral e primeira asserção de cada falha [nao verificado]. `x_red.txt:2` · `x_mutantes_c10.txt:51` · `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:309` · `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:662` · `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:726` · `app/ponto/tests/test_dp_lote_api_e_push.py:165` · `app/ponto/tests/test_dp_lote_api_e_push.py:244` · `app/ponto/tests/test_dp_lote_api_e_push.py:270` · `app/api/tests/test_espelho_app_aberto_publicado_sem_banco.py:158` · `app/ponto/tests/test_dia_batida_leitores_c10.py:287`
- **Escopo e permissões.** O lote preserva a releitura da pendente, a escrita parcial, o atomic por item e a deduplicação por PK. O diff da volta reutiliza a trava e o escritor existentes, sem segundo juiz, fallback de produto, dispensa de selo ou alteração de permissão. O texto novo do admin atende ao conflito pedido. A contagem ganha uma classificação enganosa para troca de dono, descrita na fila 5. `app/ponto/services/justificativa.py:325` · `app/ponto/services/justificativa.py:345` · `app/ponto/admin.py:57` · `app/ponto/admin.py:64` · `app/ponto/admin.py:97` · `app/ponto/views.py:1963` · `app/ponto/views.py:1975`

## 14/12 02:46 · sessao a24491c4d025 · PAR-PELO-TURNO · leitura · origem=Code

RESUMO: bloqueia 6 | proximo: continuar no recorte da PAR e provar as seis correções pelas portas reais | onde: app/folha/porta_export.py:376

**Continuar.** O 7b e a LEI-AKITA 6 e 9 mandam curar a regressão alcançável e cumprir o aval literal. A matriz preserva K6 na 09 com TXT vigente, aplica o veto da PAR ao 12x36 atual desde 11/2026 e mantém a rotina legada nas demais células. O pouso da PAR tem **zero regravações históricas**. A comparação usa a base `9dc391ff3` do diff fornecido. Main viva, suíte, corrida em banco e incidência em produção [nao verificado]. `CLAUDE.md:24`, `CLAUDE.md:31`, `CLAUDE.md:158`, `app/docs/LEIS.md:147`, `app/docs/LEIS.md:161`, `app/docs/CORTES.md:671`, `x_04_aval.txt:3`, `x_05_aval_b_2005.txt:1`, `x_09_decisao_da_lei.md:7`, `x_10_diff_producao.txt:1`

1. **BLOQUEIA · cobertura parcial.** A tela **Gerar TXT** dispara o selo que mede e grava o carimbo. A checagem de dias faltantes só roda com a coleção inteira vazia. POST e regerador manual passam pelo mesmo registro e podem consumir esse verde. É falha nova da prova exigida. **FILA · valor e competência arbitrários.** O conferidor aceita `800` e `202610` se o layout passar. A aceitação de bytes arbitrários no registro é legada, o risco desse vetor fica igual, e os dois produtores reais usam o montador, que escreve a competência pedida. Produtor para aqueles bytes específicos [nao verificado]. ESTRUTURA, **TXT pela lavra** e `PORTA-EXPORT-FOTO-NAO-INVALIDA`. `app/folha/views.py:144`, `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:219`, `app/folha/porta_export.py:376`, `app/folha/porta_export.py:1526`, `app/folha/export.py:266`, `app/folha/export.py:836`, `app/folha/models.py:178`, `app/folha/management/commands/regerar_txt_dominio.py:84`, `app/docs/BACKLOG.md:2505`, `app/docs/BACKLOG.md:3323`, `x_07_leis.txt:1`
2. **BLOQUEIA · divergência congelada.** O clique na **Gestão de HE** grava a decisão e agenda a relavra após commit. **Gerar TXT** pode ler `0 h` e aprovar o mensal ainda em `8 h`. A separação das fontes é legada. O veto novo piora o risco ao impedir que a relavra pendente desfaça a divergência depois da entrega. A proteção avalizada tem de fechar essa janela. `app/ponto/views.py:528`, `app/ponto/portas/he.py:233`, `app/ponto/services/fechamento.py:2387`, `app/folha/views.py:190`, `app/folha/views.py:223`, `app/folha/views.py:275`, `app/ponto/services/fechamento.py:1205`, `app/docs/BACKLOG.md:2611`, `x_09_decisao_da_lei.md:20`
3. **BLOQUEIA · perda do marco pago.** A tela **Avulso** do DP pode apagar o último holerite de lote publicado antes da ciência e criar outro sem lote. O `paga=False` já era possível na base. Pousar melhora a proteção enquanto o lote subsiste, mas deixa essa substituição derrubar o veto obrigatório e abrir `8 h → 0 h`. A cura desta volta é no upload. O leitor do marco é de ESTRUTURA, `COMPETENCIA-PAGA-UM-JUIZ`. `app/templates/holerite/lista_dp.html:11`, `app/holerite/views.py:1171`, `app/holerite/views.py:1188`, `app/ponto/services/fechamento.py:1978`, `app/ponto/services/fechamento.py:1205`, `app/docs/BACKLOG.md:2524`, `x_04_aval.txt:3`
4. **BLOQUEIA · cron da Gestão.** `lavrar_he_pendente --apply` ganhou veto na revisão e na publicação inclusive para empresas só Comercial pagas sem TXT. **FILA · O140.** O veto novo também alcança o dia Comercial do colaborador misto, mas `apurar_furo_da_exportada --apply` é ato manual, com `!` documentado para a 09. O comando aceita 11 como argumento e `retratar_exportada` pode criar a diária com `NULL`. Ato autorizado na 11 e incidência [nao verificado]. Saldo de ESTRUTURA na família O140. `app/config/crons.py:925`, `app/config/crons.py:1691`, `app/ponto/services/he_pendente_lavrado.py:198`, `app/ponto/services/he_pendente_lavrado.py:241`, `app/ponto/management/commands/apurar_furo_da_exportada.py:6`, `app/ponto/management/commands/apurar_furo_da_exportada.py:73`, `app/ponto/services/dia_pago.py:534`, `app/ponto/services/dia_pago.py:738`, `app/docs/BACKLOG.md:2692`, `x_09_decisao_da_lei.md:7`
5. **BLOQUEIA · alcance e aviso.** **Recalcular** na tela e o comando manual usam o mesmo fechamento. A coleta indiscriminada de `None` passou a vetar o legado, que usava a reserva e no vetor dava `300 − 240 = 60 min HE50`. Na fatia elegível, preservar mensal, diária e ajuste e seguir o lote está **correto**. O aviso falha porque a Pauta existente encerra a tentativa pela chave, mesmo com motivo e batidas diferentes. A Pauta manual trata a indisponibilidade no `--escrever`. A colheita manual de furos omite o colaborador sem receber o aviso. **FILA** para esse consumidor do O140 fora do ato autorizado. O terceiro lado da 09 segue o x_06. `app/ponto/views.py:1276`, `app/ponto/management/commands/recalcular_fechamento.py:130`, `app/ponto/motor_calculo_v2.py:1564`, `app/ponto/services/fechamento.py:472`, `app/ponto/services/fechamento.py:1038`, `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:70`, `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:159`, `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:196`, `app/ponto/management/commands/apurar_furo_da_exportada.py:111`, `x_06_aval_pauta_09_b.txt:1`, `x_07_leis.txt:1`
6. **IMPROCEDENTE como bloqueio do pouso.** `lavrar_dias_pagos` é ato manual da O-DIA-PAGO. Na 10 paga sem TXT, pode substituir diária e ajuste por `0 h / 0 HE` no vetor sem movimento. O hash cobre só o mensal. Capacidade legada, risco igual. O x_09 permite essa rotina e veda incluí-la no pouso histórico da PAR. Execução no pouso [nao verificado]. `app/config/crons.py:1129`, `app/ponto/management/commands/lavrar_dias_pagos.py:106`, `app/ponto/management/commands/lavrar_dias_pagos.py:134`, `app/ponto/services/fechamento.py:1529`, `app/ponto/services/dia_pago.py:417`, `x_09_decisao_da_lei.md:24`
7. **BLOQUEIA · falha após commit.** O operador roda `regerar_txt_dominio --aplicar`. A publicação de `NOVO` passou para depois do commit e pode falhar com o registro já confirmado. O retry sai por entregue ou por TXT idêntico. É regressão da volta, embora os bytes permaneçam recuperáveis pelo histórico. **IMPROCEDENTES como bloqueio** a recusa tardia, que agora deixa zero `NOVO` e desfaz aprovação e trilha no POST, e o ensaio, que imprime e grava o arquivo para comparação por desenho. `app/config/crons.py:1105`, `app/folha/management/commands/regerar_txt_dominio.py:55`, `app/folha/management/commands/regerar_txt_dominio.py:95`, `app/folha/management/commands/regerar_txt_dominio.py:113`, `app/folha/management/commands/regerar_txt_dominio.py:131`, `app/folha/views.py:283`, `app/folha/views.py:553`

**Item 1.** Antes da emissão, nenhum registro já gravado diz que `0150` deve ser `50`. O carimbo grava tentativa e resultados da medição. `ExportacaoDominio.conteudo` e `hash_sha256` guardam os bytes aceitos depois. A referência monetária pela lavra é da **fatia TXT**. Nesta volta, a testemunha deve provar cobertura, transporte e veto. `app/folha/porta_export.py:902`, `app/folha/models.py:185`, `app/folha/export.py:843`, `app/docs/BACKLOG.md:3323`, `x_07_leis.txt:1`

**Item 4.** No O140 sob ordem normal de travas, o excesso são as diárias `furo_apurado=NULL` de dias inelegíveis de um colaborador que tem **outro** dia elegível na mesma janela empresarial entregue ou paga desde 11/2026. Atinge tanto o `True` quanto o `False`. Na Gestão, o cron visita empresas ativas na competência corrente e na anterior sem TXT vigente. O excesso da foto são os alvos entregues ou pagos **sem fatia elegível**, inclusive antes de 11/2026 e empresas exclusivamente legadas. Para revogar decisão individual, o recorte é o vínculo do dia. A árvore já responde com `tem_fatia_com_he_por_jornada`, passando `colaborador_id` e `dia` para o ato diário e usando a janela inteira para a foto empresarial. `app/ponto/services/dia_pago.py:164`, `app/ponto/services/dia_pago.py:717`, `app/ponto/services/dia_pago.py:738`, `app/ponto/management/commands/lavrar_he_pendente.py:31`, `app/ponto/services/he_pendente_lavrado.py:348`, `app/ponto/portas/he.py:550`, `app/ponto/services/fechamento.py:2002`, `x_09_decisao_da_lei.md:7`

**CENSO FECHADO**

```text
leitores:
- app/folha/porta_export.py:376
- app/folha/porta_export.py:572
- app/folha/porta_export.py:1526
- app/folha/views.py:190
- app/folha/export.py:802
- app/folha/management/commands/regerar_txt_dominio.py:55
- app/folha/management/commands/regerar_txt_dominio.py:103
- app/ponto/services/fechamento.py:472
- app/ponto/services/fechamento.py:1978
- app/ponto/services/fechamento.py:2002
- app/pautas/management/commands/pauta_pago_x_devido_exportada.py:78
- app/pautas/management/commands/pauta_pago_x_devido_exportada.py:159
escritores:
- app/folha/porta_export.py:902
- app/folha/models.py:192
- app/folha/views.py:237
- app/folha/views.py:266
- app/folha/management/commands/regerar_txt_dominio.py:95
- app/holerite/views.py:1188
- app/holerite/management/commands/processar_lote_holerite.py:154
- app/ponto/portas/he.py:233
- app/ponto/portas/he.py:554
- app/ponto/services/fechamento.py:1529
- app/ponto/services/he_pendente_lavrado.py:253
- app/pautas/management/commands/pauta_pago_x_devido_exportada.py:86
```

**DECISÕES**

1. No selo, conferir cobertura de todos os dias elegíveis trabalhados pela publicação existente. **RED** — duas pontas autorizadas de 30 min dão `0150=100`; retirando só a publicação do segundo dia, zero exportações. **Mutante** — conferir faltantes só quando a coleção estiver vazia. `app/folha/porta_export.py:376`, `app/folha/porta_export.py:572`, `app/folha/tests/test_porta_do_export.py:999`
2. No POST elegível, sob Empresa, confrontar as rubricas já em mãos com a linha que será carimbada e recusar a divergência antes de aprovar. **RED** — depois da decisão `8 − 8 = 0 h HE100`, com mensal ainda em `8 h`, zero aprovações e registros. Após a relavra, mensal, diária e TXT em `0 h HE100`. **Mutante** — carimbar a linha antiga mesmo com divergência. `app/folha/views.py:137`, `app/folha/views.py:190`, `app/folha/views.py:223`, `app/ponto/services/fechamento.py:1706`
3. Sob a mesma trava de Empresa, preservar no avulso o último registro que prova o lote publicado da competência protegida. **RED** — um lote, zero TXT, troca antes da ciência, `paga=True` e `8 h HE100` preservadas. **Mutante** — apagar o último registro do lote. `app/holerite/views.py:1171`, `app/holerite/management/commands/processar_lote_holerite.py:138`, `app/ponto/services/fechamento.py:1978`
4. Restringir os vetos novos da Gestão à elegibilidade existente, por dia na revisão e por empresa na foto. **RED** — Comercial pago sem TXT publica uma foto com uma ponta de 30 min. 12x36 elegível pago conserva a foto e tem zero revogações elegíveis. **Mutante** — vetar só pelo marco, sem perguntar a elegibilidade. `app/ponto/services/he_pendente_lavrado.py:198`, `app/ponto/services/he_pendente_lavrado.py:241`, `app/ponto/portas/he.py:550`, `app/ponto/services/fechamento.py:2002`
5. Na composição, limitar o veto novo à fatia elegível. Na Pauta existente, deduplicar também pelo conteúdo e levar motivo, batidas e escala novos à mesma discussão. **RED** — `300 − 240 = 60 min HE50` no legado. Na falha elegível, `8 h HE100` preservadas nas lavras, uma atualização de aviso quando os insumos mudam, zero na repetição idêntica e o próximo colaborador processado. **Mutante** — deduplicar só pela chave colab/competência. `app/ponto/services/fechamento.py:472`, `app/ponto/services/fechamento.py:1038`, `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:70`
6. No regerador, recuperar `NOVO` pelos bytes e hash do registro já confirmado antes de sair no retry. **RED** — `OSError` após commit e retry resultam em um registro e um `NOVO` de hash igual. Recusa final deixa zero de ambos, zero aprovações e zero trilhas novas no POST. **Mutante** — sair por entregue antes de recuperar o arquivo. `app/folha/management/commands/regerar_txt_dominio.py:55`, `app/folha/management/commands/regerar_txt_dominio.py:131`, `app/folha/models.py:195`, `app/folha/views.py:283`

**Motor:** nenhuma decisão precisa alterá-lo. **Contagem em produção que mudaria a decisão:** nenhuma. A medida de impacto de HE, noturno e banco em 11/12 continua devida pelo aval e está [nao verificado]. `app/ponto/services/fechamento.py:472`, `app/ponto/services/fechamento.py:2002`, `app/docs/LEIS.md:138`, `app/docs/LEIS.md:159`, `x_04_aval.txt:4`

## 14/12 02:44 · sessao 3bb8cf710dad · COBPARC-FUROS-LEITOR-PARCIAL · construtor · origem=Code

RESUMO: verde | proximo: Code conferir suite, REDs e mutantes | onde: app/folha/causas.py:152

- **Dia previsto sem ata.** Com 2 previstos e 0 furos, a causa é `indeterminado` e a evidência informa a apuração ausente antes das órfãs. O RED cobre a parcial totalmente dispensada, uma ponta pendente e três órfãs em três folgas. Com a ata presente, uma órfã volta a dar `orfa_isolada`. A precedência de CADASTRO está em `app/folha/causas.py:150`. [Regra](folha/causas.py:152) · [RED](folha/tests/test_causas.py:229) · [Controle](folha/tests/test_causas.py:243)
- **Recorte de CADASTRO.** Com uma parcial de cada tipo e ambas com marco apagado, o RED fixa 2 previstos, 1 furo e a frase “1 dia(s) de parcial com marco apagado (exclui CADASTRO)”. O sufixo depende da presença de CADASTRO. [Regra](folha/causas.py:96) · [RED](folha/tests/test_causas.py:143)
- **Outras saídas revisadas.** A evidência de `sem_escala` e `sem_previsao_escala` descreve os marcos e a duração dos dias previstos na grade. `falta_real` e `dias_trocados` também informam quantos previstos ficaram sem ata. A afirmação de zero realizado lavrado vem depois da guarda de ata ausente. [Previsão](folha/causas.py:122) · [Apuração ausente](folha/causas.py:92) · [Zero lavrado](folha/causas.py:164) · [RED de previsão](folha/tests/test_causas.py:251) · [RED de furo](folha/tests/test_causas.py:268)
- **Verificação local.** Os quatro testes novos deram nove falhas de asserção na base. Com a cura, passaram 39 testes em memória. As 3.003 comparações de janelas sem parcial elegível produziram JSON idêntico ao da base. O executor em memória carregou os predicados da cópia diretamente, pois `django.test` e `freezegun` estão indisponíveis. Suíte Django/PostgreSQL, ocorrência em produção e certificação [nao verificado]. [Seleção de parciais](folha/causas.py:41) · [Dependências da suíte](folha/tests/test_causas.py:5)

### Mutantes aplicados em memória [nao verificado]

**1. Troca a ordem e deixa as órfãs responderem primeiro.** Derrubou os três casos sem ata do RED de precedência e o caso sem previsão na grade. [RED de precedência](folha/tests/test_causas.py:238) · [RED de previsão](folha/tests/test_causas.py:260)

```diff
--- a/app/folha/causas.py
+++ b/app/folha/causas.py
@@ -149,16 +149,16 @@
     if not n_furo:
         if furos_cadastro:
             return resultado(causa='indeterminado')
-        if sem_ata:
-            if com_orfa:
-                fatos.insert(1, 'batida sem marco em %d dia(s).' % len(com_orfa))
-            return resultado(causa='indeterminado')
         if com_orfa and len(com_orfa) <= 2:
             return resultado(causa='orfa_isolada',
                              evidencia='batida sem marco em %d dia(s), nenhuma falta' % len(com_orfa))
         if com_orfa:
             return resultado(causa='indeterminado',
                              evidencia='batida sem marco em %d dia(s) sem veredito de escala' % len(com_orfa))
+        if sem_ata:
+            if com_orfa:
+                fatos.insert(1, 'batida sem marco em %d dia(s).' % len(com_orfa))
+            return resultado(causa='indeterminado')
         _prev_min = sum((d.get('minutos_previstos') or 0) for d in prev)
         _real_min = sum((d.get('minutos_realizados') or 0) for d in uteis)
         if parciais and not _real_min:
```

**2. Retira o recorte da frase.** Derrubou o RED da janela com as duas parciais pela redação da evidência. [RED](folha/tests/test_causas.py:143)

```diff
--- a/app/folha/causas.py
+++ b/app/folha/causas.py
@@ -94,8 +94,7 @@
     if sem_ata:
         fatos.append('%d dia(s) previsto(s) sem apuracao lavrada.' % sem_ata)
     if furos_parciais:
-        recorte = ' (exclui CADASTRO)' if cadastro else ''
-        fatos.append('%d dia(s) de parcial com marco apagado%s.' % (len(furos_parciais), recorte))
+        fatos.append('%d dia(s) de parcial com marco apagado.' % len(furos_parciais))
     if com_batida_casada:
         fatos.append('%d dia(s) de parcial com batida casada.' % com_batida_casada)
     if com_batida_orfa:
```

**3. Restaura a conclusão sobre a escala inteira e omite a apuração ausente quando há furo.** Derrubou os três casos de previsão na grade e os dois casos com furo. [RED de previsão](folha/tests/test_causas.py:251) · [RED de furo](folha/tests/test_causas.py:268)

```diff
--- a/app/folha/causas.py
+++ b/app/folha/causas.py
@@ -91,7 +91,7 @@
 
     sem_ata = sum(not d[INSUMO_DIA_SEM_TRABALHO]['ata'] for d in prev) if parciais else 0
     fatos = []
-    if sem_ata:
+    if sem_ata and not n_furo:
         fatos.append('%d dia(s) previsto(s) sem apuracao lavrada.' % sem_ata)
     if furos_parciais:
         recorte = ' (exclui CADASTRO)' if cadastro else ''
@@ -119,13 +119,7 @@
             evidencia = (evidencia + separador if evidencia else '') + ' '.join(fatos)
         return dict(base, causa=causa, evidencia=evidencia)
 
-    if not prev or (not _preve and not sem_ata):
-        if parciais:
-            evidencia = 'dias previstos da grade sem marcos nem duracao prevista'
-            if com_orfa:
-                return resultado(causa='sem_previsao_escala', evidencia=(
-                    'batida sem marco em %d dia(s). %s' % (len(com_orfa), evidencia)))
-            return resultado(causa='sem_escala', evidencia=evidencia)
+    if not prev or not _preve:
         if com_orfa:
             return resultado(causa='sem_previsao_escala',
                              evidencia='bate em %d dia(s) e a escala nao preve nada' % len(com_orfa))
```

## 14/12 02:44 · sessao 7fa851187a4f · PAR-PELO-TURNO · verificador · origem=Code

RESUMO: bloqueia 6 | fila 1 | proximo: corrigir a admissão entre fatias e repetir os REDs pelo fechamento | onde: app/ponto/services/fechamento.py:444

### BLOQUEIA

1. **11→12 repete 240 min trabalhados e 240 min noturnos de relógio.** Na sonda por `apurar_por_fatia`, com corte 21, feriado em 19/11 e mesmo vínculo, os pares `19/11 19h–20/11 20h` e `21/11 01h–05h` têm vão de 5 h. Devido **1.740/0 min** entre as competências. Saem **1.740/240**. A carga da 12 começa em 20/11, perde a entrada do primeiro par e admite o segundo de novo. Feriado e batidas têm portas de cadastro e apuração. `app/core/urls.py:42` · `app/ponto/janelas.py:12` · `app/ponto/services/fechamento.py:444,913` · `app/ponto/motor_calculo_v2.py:2937,2959` · `app/docs/CORTES.md:666`
2. **Troca 12x36→Comercial perde o segundo par.** Na sonda pelo mesmo fechamento, `20h–05h` cruza a troca, seguido de `10h–14h` comum. Devido **540 min em D e 240 em D+1**. Saem **540/0**. O juiz Comercial fecha o segundo par, mas a conta dessa fatia o herda para D e o descarta. O controle Comercial sozinho dá **240**. Com feriado em D, saem **780/0**. `app/ponto/services/fechamento.py:386,410,472,1103` · `app/ponto/motor_calculo_v2.py:2925,2937,2971` · `app/docs/LEIS.md:155`
3. **C9 cobra na Gestão 60 min que já estão na base.** No fechamento em memória, escala `19h–07h`, saída às `12h`, janela ativa e **60 min declarados depois**. Devido **240 min pendentes** a partir das 08h. Saem **300** a partir das 07h, embora a base publicada seja **780**, até as 08h. Trabalhado **1.020**, noturno de relógio **420**, HE **0/0**. O publicador troca o marco efetivo pelo marco bruto do C9. `app/escala/models.py:82,1349` · `app/ponto/motor_calculo_v2.py:2069,2142,2166` · `app/ponto/services/espelho.py:729`
4. **Espelho e Gestão divergem após revogação.** A porta revoga uma recusa do sistema em dia com ponta pendente. Devido **`sem_decisao`** na apresentação. O espelho publica **`nao`** do mapa financeiro, que inclui recusas revogadas. A Gestão publica **`sem_decisao`** de `vigentes()`. Confirmado por leitura. `app/ponto/portas/he.py:447,467` · `app/ponto/models.py:1283` · `app/ponto/motor_calculo_v2.py:1721,3378` · `app/ponto/services/espelho.py:952` · `app/ponto/services/he_pendente_lavrado.py:105,233`
5. **A contenção do previsto alcança o histórico e outros motores.** Com versão 4, `08h–13h`, reserva 240 e previsto sem resposta, a fatia ainda apura **60/0 min** pela regra histórica. A sonda devolveu essa HE com a porta nova fechada. O POST agora descarta a linha inteira, pois consome o aviso sem testar elegibilidade. O veto está na origem para a fatia elegível. `app/ponto/views.py:1276` · `app/ponto/services/fechamento.py:172,472,1037–1064` · `app/ponto/motor_calculo_v2.py:1553` · `x_aval.txt:2–3`
6. **A 08 exportada e a 10 paga sem TXT continuam expostas no pouso.** Devido **zero escritas**. No recálculo e em `lavrar_retrato_folha --apply`, a condição de versão impede o veto específico nessas competências. O retrato chega a `update_or_create`. Escrita efetiva [nao verificado]. `x_gabarito_e_limites_do_motor.md:90` · `x_aval.txt:3` · `app/ponto/services/fechamento.py:1178–1207` · `app/folha/management/commands/lavrar_retrato_folha.py:82–89`

### FILA

- **10→11, conforme a decisão de seguir sem mecanismo.** A sonda reproduziu **480/240**, com **240 repetidos**. A medida raspada cobre o universo observado e os vãos contados. Ela deixa [nao verificado] a conciliação dos mesmos PKs com o pago, mudanças posteriores de batidas/ata/vínculo, caudas de 26 h e dezembro completo. `x_medida_da_virada.txt:3–25` · `app/ponto/services/fechamento.py:444` · `app/ponto/motor_calculo_v2.py:2959`

### Confronto e controles

Hunks do motor no diff fornecido, em **linhas da main**. As âncoras abaixo estão liberadas pela tabela 2. A comparação Git independente ficou [nao verificado]. `x_gabarito_e_limites_do_motor.md:44–63`

| Função ou estrutura | Main | Veredito |
|---|---|---|
| `PeriodoCalculo`, `__init__`, `get_motor` | 261–262, 841, 3928, 4006–4007 | Liberado |
| `_periodos_via_autoridade`, `_turnos_do_juiz`, foto e carregador HE | 577–579, 979–985, 1569–1592 | Liberado |
| União de trechos, escritores de noturno e `_saida_efetiva` | 82, 1103, 1114–1147, 1940 | Liberado |
| Partição, HE por jornada e escritor de dobra | 1994–2016 | Liberado |
| `calcular_mes` | 2521, 2605–2609, 2636, 2660–2667, 2678–2691, 2707, 2742–2745, 2833–2857, antes de 2859 | Liberado |
| `Motor12x36.calcular_periodo` | 3053–3063, 3101, 3121 | Liberado |

- **Dia e faixa.** Na sonda simples, feriado em D com vão de **5 h** deu **480/0**, inclusive com ambos os dias feriados. Com **6 ou 7 h**, dia comum ou feriado, deu **240/240**, assim como feriado apenas em D+1. HE **0/0** nesses vetores. Com P120, um par de 360 deu **120/120**. Dois e três pares de 240, julgados como jornadas distintas no mesmo dia, deram **120/0 por par**. Pausa lavrada, DSR e repetição da lavra pela porta Django [nao verificado]. `app/ponto/motor_calculo_v2.py:2181,2935,3146,3235` · `app/ponto/tests/test_par_pelo_turno_v6_volta9.py:82`
- **Triagem e campos.** O nº 7 voltou às âncoras autorizadas. O nº 2 passa no vetor sem janela, com **540/420/0/0/300**. Os nºs 3–4 têm a cura na origem por leitura, no recorte da folga e na classificação do C9 retido. Identidade e dia vêm do juiz e do adaptador. A partição leva instantes locais, as rubricas do motor levam minutos e o calculador e a lavra convertem para horas. Gestão recebe segundos e arredonda para minutos. DSR e banco vão no ajuste. Ata, par sem veredito, idempotência gravada e paridade integral de 08–10 e dos demais motores [nao verificado]. `app/ponto/adaptador_motor.py:81` · `app/ponto/motor_calculo_v2.py:2142,2891,2956,3014,3173` · `app/ponto/calculador/regras.py:429` · `app/ponto/calculador/alimentacao.py:571` · `app/ponto/janela_he.py:215` · `app/ponto/services/dia_pago.py:225,406`

_3292 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
