# CODEX-ESTADO

> Ultima resposta processada: **01/01/2027 21:33** · publicado em **01/01/2027 21:34** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 01/01 21:33 · sessao deaaa71cb841 · O280 · leitura · origem=Code

RESUMO: achado | proximo: A — manter x_7 e fechar a conta das horas normais na última volta | onde: app/ponto/calculador/ajustes_semanais.py:158

**1. MESMA CLASSE? Não.**

- x_1: “A conta do horista só ocorre quando conservado”. Erro na publicação de uma perda decidida. `ajustes_semanais.py:146-160`.
- x_2: “O cálculo aritmético ignora a edição humana”. Erro na classificação do repouso. `cadastro.py:69`.
- A classe atual é **publicar dúvida onde a perda já determina zero**. `ajustes_semanais.py:146-158`.

**2. LEI.** Sim. D-6 determina a perda e D-9 estabelece a fórmula do descanso conservado. A Lei 605, art. 6, fundamenta também o zero devido no regime antigo. O vínculo misto e a fórmula indisponível não impedem o zero quando a perda está decidida. `app/docs/CORTES.md:4989,4999`, `test_inventario_ausencia.py:35-51`, `test_inventario_folha.py:241-253`.

**3. DECISÃO A.** O corte autoriza a construção dentro do teto. Impacto financeiro declarado zero. Incidência do defeito por competência [nao verificado]. `CLAUDE.md:228-233`, `app/docs/CORTES.md:4987,5004-5005`. Contagem informada de x_7: 74/66, conferência independente [nao verificado].

**4. Censo completo das 72 combinações**, agrupando os três vínculos em cada célula.

Legenda: `N` = None. `B/P` = base/espera calculadas. `F1(v)` = divisão antiga, inclusive dúvida do feriado editado. `F2(v)` = v/6. Ambas devolvem zero se `sobra(v)` for zero. `H` = fórmula do horista. `G` = causas acumuladas da semana, faltas, cadastro e HE pendente. `J` = causa específica do horista. `I` = causa do feriado editado, quando aplicável. `S` = causa da escala excluída. `ajustes_semanais.py:132-161`.

Cada saída representa **(reflexo, pendente; horista [todo, nenhum, misto]; causa)**. Base zero está incluída na base conhecida. Base `None` somente sai na exclusão. `ajustes_semanais.py:133,142`.

| Descanso | Repousos | Base conhecida | Base `None` | Regra |
|---|---|---|---|---|
| Conservado | 1 | F1(B),F1(P); N,N,N; G+I+[J,–,J] | Impossível | D-4/9 conforme, ressalva D-4 abaixo. `ajustes_semanais.py:150-160` |
| Conservado | 2 | F2(B),F2(P); H,N,N; G+[–,–,J] | Impossível | D-3/9, ressalva numérica em H. `ajustes_semanais.py:149-160` |
| Conservado | Ausente | Impossível | Impossível | D-2. `ajustes_semanais.py:145-146` |
| Perdido | 1 | 0,0; 0,N,0; G | Impossível | D-6 conforme x_7. `ajustes_semanais.py:146-148` |
| Perdido | 2 | 0,0; 0,N,0; G | Impossível | D-6 conforme x_7. `ajustes_semanais.py:146-148` |
| Perdido | Ausente | 0,0; 0,N,0; G | Impossível | D-7 conforme x_7. `ajustes_semanais.py:140-148` |
| Nulo | 1 | N,N; N,N,N; G | Impossível | D-7 conforme. `ajustes_semanais.py:145-148` |
| Nulo | 2 | N,N; N,N,N; G | Impossível | D-7 conforme. `ajustes_semanais.py:145-148` |
| Nulo | Ausente | N,N; N,N,N; G | Impossível | D-2/7 conforme. `ajustes_semanais.py:140-148` |
| Fora | 1 | Impossível | N,N; N,N,N; S | D-8. `ajustes_semanais.py:132-134` |
| Fora | 2 | Impossível | N,N; N,N,N; S | D-8. `ajustes_semanais.py:132-134` |
| Fora | Ausente | Impossível | N,N; N,N,N; S | D-8. `ajustes_semanais.py:132-134` |

A classe da perda termina com x_7. Restam estas divergências no censo.

- Conservado, dois repousos, todo horista. Falta aplicar D-12 a H. Em x_7, substituir o cálculo por `max(0,sobra(s.trabalho,max(s.excedente,base+espera)))/6`, preservando a condição. Mesmo número de linhas. `ajustes_semanais.py:158`, `pontualidade.py:73`.
- Fora, qualquer repouso ou vínculo. SDF misto recebe causa de SDF puro. Em `ajustes_semanais.py:24`, substituir por `return ('SDF: parcela fixa' if all(c.sdf for c in cs if c and c.vinculo) else 'SDF misto com escala semanal') if any(c and c.sdf for c in cs) else None`.
- Conservado, um repouso, feriado editado e extras positivas. Permanece o caso reduzido por x_3. A origem da célula é ambígua. `cadastro.py:69`, `celula.py:799-808,1465-1469`.
- Na bateria de x_7, estender o laço da perda a repousos `(1,2,None)` e aos mapas `js` e `js|{6:FOLGA}`, na mesma linha. `test_v3_ajustes_semanais.py:231-232`.

**5. SEMANA VAZIA E RESTOS.**

- Vazia, todo horista, dois repousos. `(0−0)/6 = 0`, correto. `ajustes_semanais.py:63,94-105,158`.
- Negativo por representação numérica. Trabalho noturno de 77 segundos pode produzir trabalho legal de `1.4666666666666666` contra cota de `1.4666666666666668`. H fica negativo. `noturno.py:76-77`, `he_diaria.py:121-125`, `ajustes_semanais.py:86,158`.
- Resto positivo. Trabalho de 120 minutos e meio segundo, extras de 120 minutos, produz H de 1/12 de segundo. D-12 pede zero. `ajustes_semanais.py:158`, `pontualidade.py:73`.
- Negativo material também é aceito pela expressão se as extras superarem o trabalho. Exemplo aritmético 60−61. Alcance desse estado pela cadeia real [nao verificado]. A troca acima elimina ambos os negativos e o resto inferior a um segundo. `ajustes_semanais.py:158`.

## 01/01 21:25 · sessao 5f28ca9cec1e · O280 · verificador · origem=Code

RESUMO: bloqueia 1 | fila 7 | proximo: provar e corrigir a perda do descanso do horista | onde: app/ponto/calculador/ajustes_semanais.py:147

**BLOQUEIO**

- D-9. O cadastro permite intermitente por `tipo_base`, mesmo com ciclo 6x1. Existe teste dessa combinação com cadastro persistido. `test_feriado_um_juiz_porta.py:29-34,364-384`, `regras.py:386-387`. [nao verificado]
- Semana de dois repousos, cinco dias de 480 minutos trabalhados e falta decidida na quinta. Descanso calculável de 2.400/6 = 400 minutos, integralmente perdido. Esperado **zero**. Sai `perdido`, reflexo zero e `horista=None`. A conta do horista só ocorre quando conservado. `ajustes_semanais.py:146-158`, `app/docs/CORTES.md:4989`.
- Incidência em produção e execução desse caso [nao verificado].

**CONTRATO**

- D-1. Cumpre. Nove campos, competência herdada, uma resposta por semana. Teste repete com mapas invertidos. `ajustes_semanais.py:16,129,161-162`, `test_v3_ajustes_semanais.py:53-54`. [nao verificado]
- D-2. Cumpre. Domingo escolhe a fórmula. Cadastro indisponível deixa resposta nula. `ajustes_semanais.py:137-146`, `test_v3_ajustes_semanais.py:213`.
- D-3. Cumpre. 120/6 = 20. `ajustes_semanais.py:149-155`, `test_v3_ajustes_semanais.py:201-202`.
- D-4. Cura anterior conferida. 120×2/5 = 48. Feriado parado, 120×1/5 = 24. Editado ambíguo, reflexo nulo. `cadastro.py:69`, `ajustes_semanais.py:151-155`, `test_v3_ajustes_semanais.py:203`.
- D-5. Gabaritos simples corretos. 60 diários + 120 semanais = 180, reflexo 30. Composição das pendências já encaminhada à 11a. `ajustes_semanais.py:118-144`, `test_v3_ajustes_semanais.py:219-223`.
- D-6. Falta, suspensão e duas faltas produzem uma perda semanal. Reflexo zero. Atraso de seis minutos conserva. `ajustes_semanais.py:135-147`, `test_v3_ajustes_semanais.py:204-207`.
- D-7. Sumiço e turno aberto conservam base conhecida de 120, com descanso e reflexo nulos. Falta decidida prevalece. `ajustes_semanais.py:145-147`, `test_v3_ajustes_semanais.py:207-211`.
- D-8. SDF e ciclos excluídos com causa. `ajustes_semanais.py:19-24,132-134`, `test_v3_ajustes_semanais.py:226-227`.
- D-9. Gabaritos conservados corretos. 2.400/6 = 400 e (2.700−180)/6 = 420. Perda do horista bloqueia conforme acima. `ajustes_semanais.py:156-160`, `test_v3_ajustes_semanais.py:228-232`.
- D-10. Semana vazia conservada, reflexo zero. `ajustes_semanais.py:145-155`, `test_v3_ajustes_semanais.py:210`.
- D-11. Uma resposta adicional por semana, identificada pelo ID. `diff_calculador.py:116-117`, `test_s5b_porta_unica.py:68-91`.
- D-12. Resta a FAMILIA abaixo. `ajustes_semanais.py:119,141,144`.

**ORIGEM, ESPERA E BASE**

- Origem correta nos dois ramos. 120/6 = 20, 120×2/5 = 48. Falta na quinta produz zero em ambos. `test_v3_ajustes_semanais.py:201-205`, `ajustes_semanais.py:146-155`, `motor_calculo_v2.py:3964-3989`.
- Pendência isolada comum de 120 dá 20. Pendência própria de folga ou feriado fica fora. `ajustes_semanais.py:118-144`, `he_diaria.py:88-102`.
- Juntas, deslocando as pendências pelos dias da semana, cinco jornadas de 528, mais 60 comuns e 240 de rubricas próprias: (420−240)/6 = 30. A autorização integral dá (60+120)/6 = 30. `ajustes_semanais.py:94-105,118-144`.
- Contracaso já destinado à 11a. Segunda com 120 pendentes, sexta recusada e sábado previsto de 60 pendentes. Excedente 180. Publica `max(60,120)/6 = 20`. Autorizando as pendências, (120+60)/6 = 30. `ajustes_semanais.py:98-105,144`.
- F12 correto. Dobra de 300 excluída, 150×2/5 = 60. Feriado parado, 150×2/4 = 75. Norma nova, 150/6 = 25. `test_v3_ajustes_semanais.py:215-218`.
- Intervalo indenizado excluído. 2.580−2.520−60 = zero semanal. `ajustes_semanais.py:31-40,95`, `test_v3_ajustes_semanais.py:130-133`.

**DIVISÃO ANTIGA E VIRADA**

- As duas portas ambíguas chegam a `origem='editada'`, `trabalha=False`. Ambas produzem `repouso=None`. `ponto/portas/celula.py:799-808,969-971,1465-1469`, `cadastro.py:69`.
- Folga fixa, marcada e editada em dia comum continuam repouso. Feriado que suprimiu trabalho, gerado ou sem célula, fica fora. `escala/models.py:1094-1120,1598-1609,1655-1660`, `test_v3_cadastro_por_dia.py:120-122`.
- Motivo publicado pelo comando. Semana sem extras e com essa única ambiguidade devolve zero sem causa adicional. `ajustes_semanais.py:154-155,161`, `diff_calculador.py:116-117`. [nao verificado]
- Dia trabalhado e folga trabalhada dividem. Feriado parado em dia previsto fica fora. Domingo originalmente de folga conta. Abono integral em dia previsto fica fora dos dois lados, 120×2/4 = 60. `ajustes_semanais.py:151-155`, `test_v3_ajustes_semanais.py:203,208-209`.
- Admissão e desligamento respeitados pelo filtro. Admissão no meio da semana, 120/4 = 30. `lavratura_dia.py:45-47`, `test_v3_ajustes_semanais.py:212`.
- Campo novo sem consulta adicional. Folgas e feriados chegam carregados. `cadastro.py:21-22,34-45,69`, `escala/models.py:1569-1577,1687-1692`.
- Virada preserva seleção, ordem e composição das linhas diárias. Faltas e abonos carregados desde `lo`. `diff_calculador.py:85-105`, `pontualidade.py:22-68`, `lavratura_dia.py:45-47`.
- `_fora_da_semana` preserva classificação e precedência anteriores. `ajustes_semanais.py:19-24,59-62`, `x_1_peca.patch`.
- Selo captura chamadas diretas e apelidos encadeados. Atribuição anotada escapa. `test_s5b_porta_unica.py:68-100,685-707`.
- Teto informado como **75/75 produto e 66/66 teste**. `x_7_construtor.md:9-19`. Numstat independente [nao verificado], pois a cópia não contém `.git`. [nao verificado]
- Placar fornecido registra 28 defeitos plantados capturados. `x_5_placar.txt:4-32`. Execução independente e igualdade dos pagamentos reais [nao verificado].

**FILA — 7**

1. Mudança de repousos durante a semana. `ajustes_semanais.py:137`.
2. Ordem e competência de várias semanas. `test_v3_ajustes_semanais.py:195-197`.
3. Teste mascara a entrega incorreta dos fatos pelo comando. `test_v3_ajustes_semanais.py:50-54`. [nao verificado]
4. Apelido por atribuição anotada. `test_s5b_porta_unica.py:703-706`.
5. Causa específica de SDF misto. `ajustes_semanais.py:24`.
6. Gabaritos adicionais de férias, afastamento, desligamento, perda pela fórmula antiga e feriado editado sem extras. `test_v3_ajustes_semanais.py:203-213`.

**FAMILIA**

7. Comparações diretas de restos inferiores a um segundo, já encaminhadas à 11a. `ajustes_semanais.py:119,141,144`, `pontualidade.py:73`.

## 01/01 21:25 · sessao c02fcfc671da · PILULA-UMA-MEDIDA · construtor · origem=Code

RESUMO: verde | proximo: sessão certificar RED, mutantes e suíte | onde: app/colaboradores/views.py:1174

Troca aplicada integralmente, com os seis hashes de destino iguais aos do anexo. Concordo com todas as linhas. [nao verificado]

- **V-1:** gaveta e ficha consultam `batidas_apuraveis` sem janela. `views.py:1174`, `services/detalhe.py:50`.
- **V-2:** login carregado junto com o colaborador. `views.py:1169,1238`.
- **V-3:** aplicativo julgado por `canal_de_push`, preservando a data da PWA. `views.py:1173,1239`, `painel_colaborador.html:150-152`.
- **V-4:** pendente mensal preservado. `app/core/juizes.py:910-911`.
- **V-5:** censo reduzido de 142 para 141 legítimos. `bin/esmeril_batida_censo_de_hoje.txt:4,66`.

**Teto conferido pelo `git diff --numstat HEAD`.**

| Categoria | Entraram | Teto |
|---|---:|---:|
| Produto, incluindo registro e censo | 15 | 15 |
| Teste | 24 | 35 | [nao verificado]

**RED e mutantes.** O teste em `app/colaboradores/tests/test_gaveta_da_ficha.py:94-112` cobra login real, aplicativo nativo, PWA ativa, rejeição de assinatura inativa e token vazio, data e total de batidas. Os mutantes correspondentes retiram esses dados ou restauram a contagem crua.

Limite da prova por leitura: restaurar isoladamente a janela 2000–2100 não derrubaria esse caso, cujas batidas são de 2026. `test_gaveta_da_ficha.py:101-114`.

Vincular continua considerando somente PWA (`views.py:120-122`). Quantidade de pessoas afetadas: [nao verificado].

Sintaxe Python e `git diff --check` conferidos. RED, mutantes executados, suíte e prova visual: [nao verificado]. A certificação cabe à sessão. [nao verificado]

Nenhum commit realizado. [nao verificado]

## 01/01 21:22 · sessao 33e86997306c · ENTRADA-LOTE67-0101 · leitura · origem=Code

RESUMO: achado | proximo: nenhuma | onde: CLAUDE.md:255-283

**ENTRADA-LOTE67-0101 — 01/01/2027**

O anexo foi lido pelo texto fornecido. Na cópia, as 15 linhas do BACKLOG estão deslocadas em −1. Identidade do commit [nao verificado]. Nenhum arquivo gravado, teste executado ou acesso à produção. [nao verificado]

**Critério comum:** menos de 10 pessoas sem dinheiro errado exportado vai à saída existente. Cadastro e batida têm tratamento administrativo. Teto de construção independente deste lote: zero voltas. CLAUDE.md:255-283; app/docs/LEIS.md:124.

### Leitura por item

- **2852 — G2.** Medida concluída em 06/11, 09:2x: 46 casos, 12 para admin, 2 em obras existentes, 32 sem obra. Dos 8 G2, 3 BATIDA, 2 CADASTRO, 3 sem dia. Erro atual [nao verificado]. app/docs/RELATO-ARQUIVO.md:47703-47718.
- **2853 — Empresa 1.** Em 06/11, 09:2x, uma pessoa e 19 dias acusados indevidamente. Hoje o vigia exclui empresa sem `em_rollout`, conforme corte LU2-07 de 16/11. Cruza livro dos toques se alterar o vigia. app/chamados/services/vigia_fio.py:284-295; app/docs/CORTES.md:941.
- **2856 — G1.** Medida de 06/11: cinco casos conferidos, 12/12 datas retentoras com porta, zero defeito. Exemplo registrado: 21/10 retido por 29/10, que oferecia cobrança de cadastro. Horário [nao verificado]. app/docs/RELATO-ARQUIVO.md:47694-47702.
- **2857.1 — Projeção futura.** Correta. Em 19/12, dezembro 0 e janeiro 69 pessoas/2.139 dias. O código permite projeção e invalida quando muda o insumo. Janeiro hoje pode ser competência corrente. app/docs/BACKLOG.md:2856; app/ponto/services/ausencia.py:223-252.
- **2857.2 — Segundo escritor.** Já corrigido. O comando chama a porta que invalida e rederiva. Exemplo hipotético: licença de três dias lançada em 19/12 às 09h ganha fim em 21/12 e invalida a projeção atingida. [nao medido]. app/ponto/management/commands/curar_ausencia_sem_fim.py:29-50; app/ponto/services/ausencia.py:2033-2046.
- **2857.3 — Predicado parcial.** Ainda aparece em quatro sítios, usando o mesmo juiz. Atestado integral de 480 minutos e parcial de 479 minutos têm tratamentos distintos previstos no teste. Dano [nao medido]. Cruza o motor novo em app/ponto/calculador/alimentacao.py:629. app/ponto/services/efeito_ausencia.py:48-55; app/ponto/tests/test_h12h06b_parcial_pelo_juiz.py:71-116.
- **2857.4/5 — DIFF.** Ainda exclui resultados indisponíveis e competências guardadas. Alcance [nao medido]. Pertence ao motor novo, no próprio `diff_calculador.py`. Competência 06 sem medida. app/ponto/management/commands/diff_calculador.py:141-197,602-625.
- **2860 — F3.** Rejulgar o mês na transição True→False e reatar somente pai na fila já pousaram em 05/11, 17:5x. Medida anterior: 20 pais/61 dias, 13 silenciados destinados à lista. F4 e conteúdo dos oito itens do opus [nao verificado]. Cruza `vigiar_fio_morto.py`; mudança de escala/vínculo ou exportada exige `!`. app/escala/folgas.py:365-388,570-622; app/chamados/management/commands/reatar_beco_folga_ao_limbo.py:54-91; app/docs/RELATO-ARQUIVO.md:55289-55296.
- **2863 — Crons.** Marca retirada. O comando atual lê `timezone.localdate()` na borda. Desapareceu a dependência do relógio importado dos testes. Medida de pessoas/dias inaplicável. app/core/management/commands/crons.py:19-22,41-55; app/docs/BACKLOG.md:891.
- **2866 — Funil.** Em 05/11, 18:2x, 91 procedentes, 30 já cobertos, quatro não verificáveis, 226 não conferidos. Zero bloqueava a fila 1. Cinco itens de S1 tocavam `motor_calculo_v2.py`; F-150 tocava exportada 09. Casos individuais e impacto atual [nao verificado]. app/docs/RELATO-ARQUIVO.md:55325-55331.
- **2867 — G3/G4.** Em 06/11, 19 casos: quatro ESTRUTURA, dois CADASTRO, cinco BATIDA, oito sem dia. Exemplo 16/10: irregular retido com porta de validação; 15/10: irregular, dono BATIDA. Hora [nao verificado]. Um estrutural coberto pelo FIO, três resíduos fechados. app/docs/RELATO-ARQUIVO.md:55475-55493; app/docs/BACKLOG.md:2857.
- **2869.1 — Corrida de férias.** Possível entre períodos aquisitivos distintos. Exemplo hipotético: 02/01 às 09h, duas remarcações concorrentes de dez dias para 20–29/01; podem sobrepor, deveriam impedir a segunda. Em 19/12, 18:43: zero sobreposições em 109 pessoas. app/ferias/services.py:636-658,723-748; app/docs/RELATO.md:7033-7036.
- **2869.2/3 — Órfãs e erro 500.** Já há contador de órfãs e tratamento de `ValidationError`. Em 13/12: 54 pessoas/59 dias sem origem válida e duas pessoas/cinco dias sem ausência correspondente. Lista ao DP. A recusa hoje tem mensagem própria. app/ferias/services.py:135-165; app/ferias/views.py:741-752; app/docs/BACKLOG.md:767.
- **2869.4 — Trilha.** Ainda falta na remarcação. Exemplo hipotético: 02/01 às 09h, remarca dez dias sem registrar edição; a lei exige trilha. [nao medido]. app/ferias/views.py:741-757; CLAUDE.md:27.
- **2869.5/6/7 — Relógio, confirmação, selo.** Relógio misto persiste: se host UTC, 31/12 às 22h local pode retornar 01/01. Confirmação herdada é comportamento intencional testado. Selo AST foi ampliado. Ocorrências reais [nao verificado]. app/ferias/services.py:381,703,743-746; app/ferias/tests/test_remarcar_limpa_janela_f346.py:107-118,150-233.
- F-346 não abriu na entrada de 19/12. Cruza HAIKU em `app/ferias/services.py`, chamado por app/core/intake.py:32-35 e app/core/views_ia.py:746; livro em `vigiar_fio_morto.py:283-286`; PIRÂMIDE pelos juízes de férias em app/core/juizes.py:282-291. app/docs/RELATO.md:7036.
- **2873.1/2 — Toast.** Produto já distingue 200 de 201 caracteres. Exemplo hipotético em 01/01, 10h: HTTP 400 com 200 caracteres exibe corpo, 201 exibe HTTP 400. O selo ainda carece de bordas. O ramo cru `metodo` permanece, mas `require_POST` antecede. [nao medido]. app/templates/core/_dialogo.html:61-74; app/core/tests/test_toast_le_o_motivo.py:25-43; app/escala/views_wizard.py:169-185.
- **2877 — Competência antiga.** Absorvida pela E4CAL-L1-P1. Registro histórico de 02/11, 22:01–22:07: 35.435 status nulos passaram a zero, sem alteração dos demais campos. Hoje dia encerrado, sem lavra, retorna corretamente `sem_certidao`, sem cobrança. app/docs/RELATO-ARQUIVO.md:48100; app/ponto/status_dia.py:298-306; app/relatorios/furos.py:150-153.
- **2878 — Forma.** O homônimo antigo ainda existe, mas o caminho de produção lê `faltas_na_ata` e a autoridade que exclui lâmpada pendente. A métrica classifica preenchimento, contando fatos; a referência histórica de linha ficou velha. Dano atual [nao medido]. app/relatorios/furos.py:39-63; app/ponto/services/lastro.py:120-147; app/inteligencia/calculadores.py:60-70; app/docs/LEIS.md:139.
- **2884 — Dormentes.** Matriz realizada em 04/11: 3.016 registros, 1.332 cutucadas, zero erros registrados. Fase 2 absorvida pelo BACKFILL-UNICO. Sobra sem fato novo destinada a quarentena e arquivo; exportada segue sua guarda. app/docs/RELATO-ARQUIVO.md:47992; app/docs/BACKLOG.md:1115; app/docs/LEIS.md:147.
- **2888 — Faixa.** Campo continua ausente. Juiz recusa tipo desconhecido e há lista administrativa. Em 19/12: novembro 124/304, dezembro 93/148, janeiro [nao medido]. Exemplo hipotético: tipo cadastrado em 12/12 às 09h sem faixa provoca recusa nomeada. Cruza PIRÂMIDE e aparência, pela ficha de tipo. Exige migration e `!`. app/ponto/models.py:582-615; app/ponto/precedencia.py:104-109,309-330; app/docs/BACKLOG.md:2887.
- **2889 — Efeito sem catálogo.** Risco ainda existe. Exemplo hipotético em 12/12 às 09h: treinamento de 480 minutos cadastrado como desconta; após falha de leitura fria, catálogo congelado devolve abona, podendo justificar os 480 minutos indevidamente. Ocorrência real [nao verificado]. Cruza HAIKU e PIRÂMIDE pelos leitores do catálogo. app/ponto/catalogo/ausencias.py:103,240-286; app/core/intake.py:359-373; app/core/juizes.py:1561; app/ponto/management/commands/vigiar_ausencia.py:174-205.

### Sondas de leitura para dezembro/2026 e janeiro/2027 — propostas, não executadas

Em todas, repetir para `(m,a)=(12,2026),(1,2027)`. `ini,fim=janela_fechamento(m,a,e)` por empresa; `C(S)=(len({c for c,d in S}),len(set(S)))`, onde `S` contém pares pessoa/dia. app/ponto/janelas.py:22-33,66-69.

- **2852/2867:** `e6_oraculo --mes 12 --ano 2026` e `--mes 1 --ano 2027`, sem CSV. Conta divergências pelo dono real. Reconstrução exata dos grupos históricos G2/G3/G4 [nao verificado]. app/ponto/management/commands/e6_oraculo.py:294-393.
- **2853:** `C((r[1],r[2]) for r in censo_alcance(empresas=[1],agora=agora,competencia=(m,a),limite=10**9)['alcance_dias'] if r[4]=='sem_porta' and r[6]=='sem_pergunta_viva')`. app/chamados/services/vigia_fio.py:526-542,560-564,685-703.
- **2856:** obter `dias_que_seguram(e,m,a,hoje=hoje)['dias']`; para cada pessoa retida, consultar `CelulaDia.objects.filter(colaborador_id=cid,data__range=(ini,fim),status_dia__in=('ok','folga')).exclude(data__in=datas_retencao)`. Contar pares e conferir portas pelo censo anterior. app/folha/fora_da_folha.py:131-187; app/escala/models.py:1978-1982,2115.
- **2857.1:** para cada `f` em `FechamentoMensal.objects.filter(mes=m,ano=a,derivado_em__isnull=False)`, contar `(f.colaborador_id,d)` em sua janela. Separar competência futura pelo início posterior à referência. app/ponto/models.py:410-415,469.
- **2857.2/3:** contar candidatas `Ausencia.objects.filter(dias_corridos__gt=1,data_fim__isnull=True).exclude(status='rejeitada').exclude(tipo__in=set(CAT.EM_ABERTO_VIVOS)|{'ferias'})`, expandindo o intervalo e recortando a janela. Para parciais, ler `ausencias_do_periodo(c,ini,fim,para='folha')` e selecionar `a.tipo in Ausencia.TIPOS_PAGOS and cobre_parte_do_dia(a)`. app/ponto/models.py:690-699,753-774; app/ponto/turnos.py:2745,2807-2824.
- **2857.4/5:** obter IDs de `FechamentoMensal.objects.filter(mes=m,ano=a)`; por ID, `diff_calculador --mes m --ano a --colab ID --pares-da-autoridade --periodos-do-fechamento`, sem CSV. Separar recusados, falhas e dias comparados. Universo exato dos dias omitidos [nao verificado]. app/ponto/management/commands/diff_calculador.py:33-67,165-186,548-554,602-625.
- **2860:** nas competências abertas fora de `competencias_a_lavrar(e,hoje)`, contar pares devolvidos por `dias_folga_nao_definida_sem_porta(e,ini,fim,hoje,agora=agora)` e verificar reata pelo comando em DRY. app/escala/services/cadastro_realidade.py:492-499; app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:97-109.
- **2869.1/2:** consultar `AgendamentoFerias.objects.filter(periodo_aquisitivo__colaborador__empresa=e,status__in=STATUS_QUE_ESPELHAM,data_inicio__lte=fim,data_fim__gte=ini)`. Expandir intervalos recortados, contar pares com multiplicidade maior que um. Para órfãs, usar `ferias_espelho_x_agendamento()` e recortar seus pares por janela. app/ferias/models.py:120,311-331; app/ferias/services.py:135-165.
- **2869.4/5/6:** `LogAuditoria.objects.filter(modelo='AgendamentoFerias',acao='editar',criado_em__date__range=(ini,fim))` mede trilhas existentes. Agendamentos confirmados: `qs.filter(confirmacao='confirmado',confirmado_em__isnull=False)`. Datas de início/fim na virada são candidatas ao relógio misto. Remarcações sem trilha, hora de leitura e erros HTTP históricos [nao verificado]. app/core/models.py:349-371; app/ferias/models.py:314-331.
- **2877/2878:** `CelulaDia.objects.filter(colaborador__empresa=e,data__range=(ini,fim),status_dia__isnull=True,veredito__isnull=False)`. Contar pares que o `status_dos_dias_lavrados` responde como `sem_certidao`. Para lâmpadas pendentes, sonda sobre `ata` usando `marcos_apagados` da autoridade. app/escala/models.py:2069-2077,2115; app/ponto/services/lastro.py:120-147; app/ponto/status_dia.py:224-306.
- **2884:** selecionar `PerguntaDisputa.objects.filter(conversa=False,colaborador__empresa=e)`, recortar pelo dia de `_dia_de_turno_da_pergunta(p)`, verificar `pergunta_viva(p,agora=agora)` e agrupar pais terminais de `chamado_que_lista(p)` por `recusa_da_reabertura()[0]`. app/chamados/models.py:1424-1470,3038-3063; app/chamados/juizes.py:373-377,963; app/chamados/services/fio.py:100-119.
- **2888:** `C(recusas_de_faixa((c.pk,d) for c in universo_da_competencia(m,a) for d in dias_da_janela_de(c)))`. app/ponto/precedencia.py:309-330; app/ponto/services/fechamento.py:511.
- **2889:** comparar `dict(TipoAusencia.objects.filter(ativo=True).values_list('codigo','efeito'))` com `{k:v[0] for k,v in CAT.CATALOGO.items()}`. Contar pares cobertos por tipos divergentes via `cobertura_ausencia_periodo(...,para='folha')` e ausências parciais. Mede exposição, ocorrência da falha [nao verificado]. app/ponto/models.py:582-614; app/ponto/turnos.py:3001-3024.
- **2863/2866/2869.3/7/2873:** relógio de importação, pareceres agregados, lacunas de teste e respostas HTTP não têm consulta histórica individual demonstrada nos modelos. Sonda mínima: fonte, teste dirigido e registros de resposta quando disponíveis. [nao medido]. [nao verificado]

### Cortes que exigem palavra

- **FAIXA-NO-CADASTRO:** MANHA-1211 autorizou registro, execução pendente mesmo após o contrato 20. Texto específico no CORTES [nao verificado]. CONGELA-O-20 continua exigindo corte para ampliação. **Autoriza criar o campo de faixa e semear a migration pelo mapa vigente?** app/docs/RELATO.md:19562-19568; app/docs/CORTES.md:877.
- **ESMERIL-V2:** desde 29/12, primeiro passo exclusivamente de leitura. Cada construção adicional aguarda palavra. **Autoriza tratar as bordas do toast e retirar o homônimo sem leitor numa fatia do ESMERIL?** app/docs/CORTES.md:3751,3769.
- **BACKFILL-UNICO:** registrado para a fila 1 antes de cair o último horizonte; o alcance retroativo ocorre uma vez. **Autoriza abrir a fatia dos dormentes quando chegar a vez do BACKFILL-UNICO?** app/docs/BACKLOG.md:1115; app/docs/CORTES.md:869.

### Fecho

| BACKLOG anexo | Item | Saída | Motivo | Prova |
|---|---|---|---|---|
| 2852 | G2 | FECHAR | Medida concluída | app/docs/BACKLOG.md:2851 |
| 2853 | Empresa 1 | JA FAZ | Vigia respeita operação | app/chamados/services/vigia_fio.py:294 |
| 2856 | G1 | FECHAR | Retentoras com porta | app/docs/RELATO-ARQUIVO.md:47694 |
| 2857 | Projeção | JA FAZ | Projeção autorizada e invalidável | app/ponto/services/ausencia.py:223 |
| 2857 | Segundo escritor | JA FAZ | Comando usa porta | app/ponto/services/ausencia.py:2033 |
| 2857 | Parcial | FECHAR | Mesmo juiz, dano não medido | app/ponto/services/efeito_ausencia.py:48 |
| 2857 | DIFF | FATIA DE motor novo | Instrumento da dona | app/ponto/management/commands/diff_calculador.py:602 |
| 2857 | Comp. 06 | FECHAR | Sem medida nem caso demonstrado | app/docs/BACKLOG.md:2856 |
| 2860 | Rejulgar | JA FAZ | Transição rejulga mês | app/escala/folgas.py:570 |
| 2860 | Reatar | JA FAZ | Porta restringe aos pais na fila | app/chamados/management/commands/reatar_beco_folga_ao_limbo.py:54 |
| 2860 | F4 e opus 1–8 | FECHAR | Dano atual não demonstrado | app/docs/BACKLOG.md:2859 |
| 2863 | Relógio, import e docs | FECHAR | Marca retirada | app/core/management/commands/crons.py:41 |
| 2866 | Procedentes | FECHAR | Triagem agregada sem origem individual | app/docs/RELATO-ARQUIVO.md:55325 |
| 2867 | G3/G4 | FECHAR | Medida e destinos concluídos | app/docs/BACKLOG.md:2866 |
| 2869 | Corrida | FECHAR | Zero sobreposições medidas | app/docs/RELATO.md:7036 |
| 2869 | Órfãs | LISTA AO DP | Contador existente | app/docs/BACKLOG.md:767 |
| 2869 | ValidationError | JA FAZ | Recusa tratada | app/ferias/views.py:741 |
| 2869 | Trilha | FECHAR | Sem dano medido | app/ferias/views.py:741 |
| 2869 | Relógio | FECHAR | Ocorrência não demonstrada | app/ferias/services.py:703 |
| 2869 | Confirmação | JA FAZ | Preservação testada | app/ferias/services.py:743 |
| 2869 | Selo AST | FECHAR | Sem dano medido | app/ferias/tests/test_remarcar_limpa_janela_f346.py:150 |
| 2873 | Bordas do selo | ESPERA PALAVRA | ESMERIL aguarda liberação específica | app/docs/CORTES.md:3751 |
| 2873 | Texto cru | FECHAR | Ramo protegido pelo decorador | app/escala/views_wizard.py:169 |
| 2877 | Competência antiga | JA FAZ | Absorvida pela E4CAL-L1-P1 | app/docs/BACKLOG.md:2876 |
| 2878 | Homônimo | ESPERA PALAVRA | Limpeza registrada no ESMERIL | app/docs/LEIS.md:139 |
| 2878 | Métrica e referência | FECHAR | Métrica lê fatos; referência histórica | app/inteligencia/calculadores.py:60 |
| 2884 | Matriz | FECHAR | Medida entregue | app/docs/RELATO-ARQUIVO.md:47992 |
| 2884 | Cura dos becos | ESPERA PALAVRA | Absorvida pelo BACKFILL-UNICO | app/docs/BACKLOG.md:1115 |
| 2888 | Faixa | ESPERA PALAVRA | Lista administrativa; migration pendente de aval | app/docs/RELATO.md:19562 |
| 2889 | Fallback | FECHAR | Exposição possível, dano real não medido | app/ponto/catalogo/ausencias.py:283 |

**Nenhuma obra independente abre.** Sem pedido de construtor neste lote. CLAUDE.md:260-283.

## 01/01 21:21 · sessao 6a3fe538f75b · PILULA-UMA-MEDIDA · leitura · origem=Code

RESUMO: confirmados os três defeitos da gaveta e a página solta | proximo: RED do item (10), seguido do item (8) | onde: app/colaboradores/views.py:1171, app/colaboradores/views.py:1233, app/colaboradores/views.py:3349

## PEÇA 1 — A gaveta da ficha

**1. Origem dos dados errados**

- Login lê `colab_user.username`. PWA / App lê `push_sub` e `push_sub.criado_em`. Último acesso lê `colab_user.last_login`. `app/templates/colaboradores/partials/painel_colaborador.html:130-162`
- A view deixa os dois primeiros objetos fora do contexto. O template cai sempre nos estados negativos. `app/colaboradores/views.py:1233-1254`
- A mesma gaveta atende Colaboradores, Postos, Benefícios, Gestão da Folha, Retrato e Raio-X. `app/templates/colaboradores/partials/_lista_tabela.html:17`, `app/templates/colaboradores/partials/painel_posto.html:61`, `app/templates/colaboradores/beneficios_lista.html:86`, `app/templates/folha/_gestao_lista.html:36`, `app/templates/folha/_retrato_lista.html:61`, `app/templates/folha/_retrato_raiox.html:68`

**2. A fonte que já existe**

- Login é a relação `Colaborador.usuario`, facultativa, com `auth.User`. O Vincular e a Gestão de Usuários já exibem essa conta. `app/colaboradores/models.py:353`, `app/colaboradores/views.py:336`, `app/templates/colaboradores/gestao_usuarios.html:47`
- A ficha completa consultada não apresenta um campo de login explícito. `app/templates/colaboradores/detalhe.html:1-191`
- Instalado tem autoridade em `canal_de_push`: token FCM não vazio ou assinatura Web Push ativa. Assinatura inativa e token só de espaços ficam fora. `app/core/canal.py:19-30`, `app/core/tests/test_canal_de_push.py:31-47`
- Acrescentar `usuario` ao `select_related`, buscar uma única vez a assinatura ativa mais recente e alimentar `canal_de_push` com o resultado dessa busca. Mostrar a data da assinatura quando disponível. Para FCM sem assinatura, mostrar Instalado. `app/colaboradores/views.py:335`, `app/colaboradores/views.py:1166`, `app/core/canal.py:19`
- `no_app` responde pelas perguntas e mensagens pendentes. Sua projeção continua sendo chamada uma vez, conforme os selos existentes. `app/chamados/services/pergunta_no_app.py:154-172`, `app/colaboradores/tests/test_ui_painel_mostra_o_app.py:46-58`, `app/colaboradores/tests/test_ui_painel_mostra_o_app_orm.py:213-225`

**3. Total de batidas**

- Hoje: `total_batidas = Batida.objects.filter(colaborador=colab).count()`. `app/colaboradores/views.py:1171`
- A ficha conta `batidas_apuraveis`, entre 2000 e 2100 UTC, excluindo as retratadas. `app/colaboradores/services/detalhe.py:46-54`, `app/ponto/turnos.py:3126-3159`
- Extrair desse serviço uma função que devolva o mesmo queryset. A ficha usa o queryset para total e GPS. A gaveta usa seu `.count()`. Preservar exatamente a janela existente. `app/colaboradores/services/detalhe.py:49-54`
- O total da ficha alimenta ainda a barra superior e o contexto do detalhe. O da gaveta alimenta o cabeçalho comum. `app/colaboradores/services/detalhe.py:121`, `app/colaboradores/services/detalhe.py:152`, `app/templates/colaboradores/partials/painel_colaborador.html:8`
- `batidas_mes` também consulta o universo cru, mas não encontrei consumidor de produção desse contexto. Seu recorte mensal fica fora desta cura. `app/colaboradores/views.py:1174-1178`, `app/colaboradores/views.py:1249`
- O caso informado de 328 contra 323 é compatível com cinco batidas retratadas. As cinco não foram conferidas em produção. [nao verificado]

**4. Censo e guardas**

- Retirar exatamente a linha de `bin/esmeril_batida_censo_de_hoje.txt:66`:
  `colaboradores/views.py:947  em painel_colaborador()  nao e modulo de apuracao`
- A linha 67 corresponde à outra leitura crua. Atualizar o subtotal de legítimos pela retirada da primeira. `bin/esmeril_batida_censo_de_hoje.txt:4`, `bin/esmeril_batida_censo_de_hoje.txt:67`
- O selo `bin/tests/test_esmeril_batida_censo.sh:38-64` vigia o crescimento de escritas, leituras cruas em apuração e órfãos.
- Atenção ao registro em `app/core/juizes.py:910-911`. A impressão literal desaparecerá. Reancorar em `batidas_mes`, preservando o pendente mensal e ajustando seu motivo. A guarda exige que toda impressão registrada exista. `app/core/tests/test_contract_juiz_tela.py:33-38`
- Preservar os selos de total, GPS, mapa cru e projeção do aplicativo. `app/colaboradores/tests/test_detalhe_total_apuravel.py:48-58`, `app/colaboradores/tests/test_ui_painel_mostra_o_app.py:46-72`

**5. RED e três defeitos plantados**

- Em `test_gaveta_da_ficha.py`, trocar a injeção artificial de login e push pela criação dos registros reais. Hoje o HTML positivo é fabricado no próprio teste. `app/colaboradores/tests/test_gaveta_da_ficha.py:110-114`
- Conferir pela porta real uma pessoa com login e FCM, uma com login e PWA ativa e outra sem nenhum dos dois.
- Criar duas batidas válidas e uma retratada. Exigir total 2 no cabeçalho da gaveta e na ficha, pela mesma pessoa. `app/colaboradores/tests/test_detalhe_total_apuravel.py:33-50`
- Plantar separadamente três defeitos: omitir `colab_user`, considerar apenas PWA e voltar à contagem crua. Cada um precisa derrubar o teste por asserção. `CLAUDE.md:22-24` [nao verificado]

**6. Só registrar — Vincular**

- A pílula Aplicativo usa login, onboarding e presença em `colabs_com_push`, conjunto formado exclusivamente por assinaturas PWA ativas. `app/colaboradores/views.py:61-72`, `app/colaboradores/views.py:118-120`, `app/colaboradores/views.py:130-139`
- Consulta proposta para medir pessoas afetadas:
  - Universo: `Colaborador.objects.filter(situacao='ativo')`.
  - Obter `web = com_webpush(ids)` uma vez.
  - Contar pessoas fora de `web` para as quais `canal_de_push(c, com_webpush=web)` é verdadeiro.
  - Dentro desse grupo, contar aquelas com `usuario_id` e `onboarding_completo`, que passariam de Parcial para OK. `app/core/canal.py:12-30`, `app/colaboradores/views.py:65-72`
- Contagem efetiva de pessoas em produção: [nao verificado].

## PEÇA 2 — A regularização

**7. As três entradas**

| Entrada | Caminho atual |
|---|---|
| Cadastro x realidade | Link GET direto para `/colaboradores/colab/<cid>/regularizar/`. `app/escala/services/cadastro_realidade.py:906`, `app/templates/escala/cadastro_x_realidade.html:31` |
| Diagnóstico da escala | Publica a ação Corrigir tipo com o mesmo endereço, devolvido pela API do diagnóstico. `app/ponto/services/diagnostico_escala.py:221-224`, `app/api/views_mensageria.py:2025-2027` |
| Painel Situacional | O Painel carrega por HTMX. A linha abre a gaveta por `abrirDrawer`, que faz GET por `fetch`. A gaveta revela o formulário embutido, cujo envio é POST normal. `app/templates/colaboradores/partials/botao_painel_situacional.html:33`, `app/templates/core/_drawer_generico.html:29`, `app/templates/colaboradores/partials/_ps_linha.html:4`, `app/templates/colaboradores/partials/_drawer_diagnostico.html:20-24`, `app/templates/colaboradores/partials/_form_regularizar.html:2` |

Todas as saídas atuais da view:

| Condição | Resposta atual |
|---|---|
| Sem autenticação | Desvio de `login_required`. `app/colaboradores/views.py:3307` |
| Sem permissão | 403, texto simples. `app/colaboradores/views.py:3317-3318` |
| Pessoa inexistente | 404. `app/colaboradores/views.py:3319` |
| Categoria inválida | 400, perde o formulário. `app/colaboradores/views.py:3322-3324` |
| Data ou hora inválida | `ValueError` sem tratamento, caminho de erro 500. `app/colaboradores/views.py:3337-3339` |
| Nenhum item | 400, texto simples. `app/colaboradores/views.py:3341-3342` |
| Vínculo encerrado | 400 com o motivo. `app/colaboradores/views.py:3346-3348` |
| Gravado | 302 para o Painel Situacional, que é um parcial sem menu. `app/colaboradores/views.py:3349`, `app/colaboradores/views.py:3057` |
| GET autorizado | Formulário isolado, sem menu. `app/colaboradores/views.py:3350-3353` |

**8. Desenho proposto**

- Criar uma página mínima que estenda `base_tpl` e inclua o formulário existente. A casa já escolhe a casca adequada por esse contexto. `app/core/context_processors.py:200-216`
- O formulário compartilhado leva um campo oculto `contexto_volta`, capturado na abertura com `envelope_volta`, `herdar=True` e `da_pagina_pai=True`. Padrão `/`, o Início. `app/core/templatetags/nav_extras.py:60-73`, `app/core/urls.py:21`
- Na gaveta, conservar a abertura interna e o POST normal. A origem é a página que contém o Painel. O parcial do Painel jamais deve ser o destino fixo após gravar. `app/templates/core/dashboard2.html:19-24`, `app/templates/colaboradores/partials/botao_painel_situacional.html:28-37`
- Na recusa, renderizar a página com motivo, categoria, observação e todas as linhas digitadas. Preservar inclusive os valores inválidos em campos que os permitam exibir. `app/core/respostas.py:123-140`, `app/core/respostas.py:195-207`
- Capturar `ValueError` da conversão de data e hora e devolver pela mesma resposta de recusa. `app/colaboradores/views.py:3337-3339`
- Ao gravar, usar `resposta_acao` com `volta_padrao` apontando ao Início, mensagem com número de itens registrados e indicação de confirmação pendente. A casa já entrega a mensagem após redirecionamento. `app/core/respostas.py:178-192`, `app/templates/base.html:328`
- O escritor existente cria regularização, itens e chamado numa transação. A regularização nasce aguardando confirmação. `app/chamados/services/regularizacao_ext.py:234-260`, `app/chamados/models.py:5518`
- Usar `recusas=()` na resposta de validação para evitar introduzir uma nova gravação de recusa crítica. `app/core/respostas.py:164-171`

**9. A entrada de `ponto/`**

É possível cumprir sem tocar esse caminho. O diagnóstico já entrega o endereço publicado correto. Sua visita GET passa a receber a página completa pela alteração na view de Colaboradores. `app/ponto/services/diagnostico_escala.py:43`, `app/ponto/services/diagnostico_escala.py:222`, `app/colaboradores/urls.py:97`

A autoridade `destino_volta` valida o destino interno, aceita a origem da página pai e preserva filtros. Origem ausente ou externa deve resultar no Início. O contexto real de navegação do consumidor do diagnóstico não foi observado. `app/core/respostas.py:51-118`

**10. Os testes existentes** [nao verificado]

- `test_regularizacao_criar_view.py:34-51` prova categoria, chamado, dois itens e permissão. Aceita 200 ou 302 no sucesso e 302 ou 403 no bloqueio. A nova volta 302 é compatível.
- `app/chamados/tests/test_bug138_regularizacao_pela_porta.py:41-69` prova chamado no fio, clique duplo e nota da recusa pela outra porta de regularização. Não exige destino nem código HTTP específico.
- `app/core/tests/test_selo_volta_ao_contexto.py:332-347` reserva a leitura do Referer a `destino_volta`. O teste de diagnóstico em `:555-588` preserva origem e filtros dos links de chamado.
- Transferir `colab_regularizar` de `_PENDENTES_HTTP` para `_MIGRADAS`. O censo continua com 75 identidades e a saída passa pela autoridade. `app/core/tests/test_selo_volta_ao_contexto.py:56-71`, `app/core/tests/test_selo_volta_ao_contexto.py:638-663`
- `app/escala/tests/test_o261_v_fase_na_lista.py:192-203` exige o endereço exato da regularização para o dia de dono BATIDA. Preservá-lo.
- `app/colaboradores/tests/test_j2_politica_dp.py:50-57` exige que a permissão continue barrando o perfil indevido.
- Nenhuma incompatibilidade identificada com essas asserções. Execução dos testes após a cura: [nao verificado]. [nao verificado]

**11. RED e quatro defeitos plantados**

- Ampliar `app/chamados/tests/test_regularizacao_criar_view.py:34` com abertura das três entradas, página com menu, sucesso com destino e mensagem, origem externa ou ausente, recusas preservando os campos, data inválida e hora inválida.
- Exigir zero regularizações novas em cada recusa. Confirmar o gravado pelo objeto real já usado no teste. `app/chamados/tests/test_regularizacao_criar_view.py:39-51`
- Plantar separadamente: servir o parcial isolado, redirecionar ao Painel solto, perder os valores na recusa e retirar o tratamento de `ValueError`. `app/colaboradores/views.py:3324-3353`

**Estimativa de tamanho por arquivo** — [nao verificado] até existir o diff.

| Peça | Arquivo | Linhas acrescentadas previstas |
|---|---|---:|
| 1 | `services/detalhe.py` | 6 |
| 1 | `views.py` | 7 |
| 1 | `painel_colaborador.html` | 2 |
| 1 | `test_gaveta_da_ficha.py` | 30–35 |
| 1 | `core/juizes.py` e censo | 2 + 1 |
| 2 | `views.py` | 24 |
| 2 | `regularizar.html` | 5 |
| 2 | `_form_regularizar.html` | 10 |
| 2 | `services/drawer.py` | 1 |
| 2 | `test_regularizacao_criar_view.py` | 55–65 |
| 2 | `test_selo_volta_ao_contexto.py` | 2 |

Peça 1 estima 15 linhas de produto mais três de registro e censo. Caso estas também contem no teto, será preciso reduzir três linhas antes de pousar. Peça 2 estima 40 de produto e até 67 de teste. [nao verificado] [nao verificado]

As duas são **mão dupla** pelos caminhos propostos, sem alteração em `ponto/` ou `folha/`. `CLAUDE.md:162-177`, `bin/mao_unica.py:233-251`

Conferência visual nas duas cascas, a 1920 e 1366, com mouse e teclado, integra o Pronto informado. A prova nas duas cascas consta também de `.claude/skills/front-ui/SKILL.md:15-18`.

**12. Perguntas de lei**

Zero. As autoridades existentes resolvem os dois desenhos. `app/core/canal.py:19`, `app/colaboradores/services/detalhe.py:49`, `app/core/respostas.py:80`

Nenhum arquivo alterado nesta leitura. Nenhuma consulta ao banco ou teste executado. [nao verificado]

## 01/01 21:21 · sessao c480dcb57f46 · PILULA-UMA-MEDIDA · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 3 | proximo: registrar o aval | onde: app/docs/CORTES.md:5141
a) Nenhuma divergência encontrada nas regras conferidas.
A aprovação responde ao aviso previsto no corte anterior (app/docs/CORTES.md:5141).
A busca de Postos por acento continua somente registrada (app/docs/CORTES.md:5133).
b) O registro descrito cumpre o Pronto e respeita o Proibido, conforme o anexo fornecido [nao verificado na cópia].
O rito anterior permanece válido (app/docs/CORTES.md:5136-5137).
Observação 1 — Dispensa literal do leitor compatível com CLAUDE.md:239-242.
Observação 2 — AVISO das 20:47 e os dois avais posteriores de 01/01 [nao verificado].
Observação 3 — Subida c76 e estado do comboio c77 [nao verificado].

## 01/01 21:21 · sessao 727a3c331884 · CENTRAL-DE-ACAO-LISTA-F5 · leitura · origem=Code

RESUMO: a Central já tem o recorte necessário; falta compartilhar a escolha e transportar o recorte da própria aba | proximo: RED da sessão e dos três caminhos | onde: app/chamados/views.py:850

# Dossiê — CENTRAL-DE-ACAO-LISTA-F5

Escopo dos itens (1) a (7) de x_1_aval.txt, com as emendas dos dois avais anteriores. Sem escrita nesta leitura. O hash informado não pôde ser confirmado por Git, pois a cópia não contém `.git` [nao verificado].

## 1. Como é hoje

- A Central tem Supervisor entre Praça e Urgência. O campo é `f-supervisor`, parâmetro `supervisor_id`, com Todos (`''`), Sem supervisor (`sem`) e nomes em ordem alfabética. app/templates/core/_filtro_campos.html:33; app/chamados/views.py:877.
- O posto considerado é o da ficha da pessoa. Sem posto, posto inativo ou sem dono entra em Sem supervisor. Valor torto ou supervisor sem postos produz lista vazia. app/chamados/services/painel.py:114; app/colaboradores/services/estrutura.py:242,260.
- Valor ausente das opções aparece como Supervisor fora da lista. A página cheia monta as opções; a resposta parcial devolve a lista. app/chamados/views.py:873,881.
- A Central começa em Todos. Resolver e Uniformes ainda não têm esse campo. app/chamados/views.py:864; app/templates/chamados/resolver.html:38; app/colaboradores/views_uniformes.py:96.

**Funções a reaproveitar**

| Função | Local |
|---|---|
| `donos_dos_postos(postos_ids)` | app/colaboradores/services/estrutura.py:242 |
| `recorte_supervisor(valor)` → postos e subconsulta de pessoas | app/colaboradores/services/estrutura.py:260 |
| `postos_e_donos(postos_ids=None)` | app/core/views_supervisao_campo.py:24 |
| `supervisores(linhas, *, com_equipe=False, com_situacao=True)` | app/core/views_supervisao_campo.py:56 |
| `ler(dados, leitor=None)` e `aplicar(linhas, filtro, leitor=None, estados_do_valor=None)` | app/core/filtro.py:74,171 |
| `montar_qs_filtrado(f_urgencia='', f_q='', f_colab='', f_empresa='', f_praca='', f_supervisor='', *, leve=False, recorte=None)` | app/chamados/services/painel.py:114 |

A lista de opções deve continuar incluindo pessoas com conta Campo ativa, mesmo sem posto, e donos de postos sem essa conta. Usar `supervisores` com `com_situacao=False`. app/core/views_supervisao_campo.py:56,86.

## 2. Sessão

- Proposta de função comum `supervisor_da_tela(request, *, link_externo=False)` em `app/core/filtro.py:74`. Chave única `supervisor_escolhido`. Decisão de implementação [nao verificado].
- Ordem de leitura: casca app mantém comportamento atual; supervisor explícito no pedido prevalece, inclusive vazio; link externo direcionado sem supervisor abre em Todos; abertura comum sem supervisor lê a sessão. x_1_aval.txt:5,8.
- Gravar somente na porta da lista, após verificar a permissão existente, quando receber `X-Supervisor-Escolha: 1` com o valor explícito. O campo e o X são os dois emissores. A casa já usa cabeçalhos próprios em app/chamados/views.py:62 e app/templates/chamados/partials/_js_resolver_gaveta.html:113.
- Todos é `supervisor_id=`. Preservar valor cru, pois `cf.ler` descarta `todos` e espaços. Esses valores tortos devem continuar produzindo recorte vazio. app/core/filtro.py:84; app/colaboradores/services/estrutura.py:262.
- Casca nativa: usar `modo_app(request)`, inclusive na Central, que hoje estende diretamente `base.html`. Resolver e Uniformes usam `base_tpl`. app/core/utils.py:84; app/core/context_processors.py:200; app/templates/chamados/painel_gestao.html:1; app/templates/chamados/resolver.html:1; app/templates/colaboradores/uniformes/lista.html:1.
- O logout chama `django.contrib.auth.logout(request)` e redireciona ao login. A eliminação da chave pelo logout deve ser provada pelo teste, pois a implementação interna do Django não está na cópia. app/core/views.py:6,86.
- Motor de sessão DB, idade configurada de 18 horas em produção. Uma escrita de sessão por gesto efetivamente alterado é o orçamento esperado; SQL exato [nao verificado]. app/config/settings/base.py:144; app/config/settings/prod.py:49.
- Outros escritores da sessão: login e credenciais, entrada WebView, comunicados, IA, holerites e confirmação de batidas. app/core/signals.py:84; app/core/credenciais.py:540; app/core/views.py:1281; app/comunicados/views.py:158; app/core/views_ia.py:247,266; app/holerite/views.py:1267,1707; app/ponto/views.py:340; app/ponto/services/triagem_batida.py:496.
- Duas abas implicam concorrência sobre a mesma sessão. Provar que pedidos comuns não escrevem e que uma resposta demorada não restaura escolha antiga. Revisão final no Opus pelo critério de concorrência. CLAUDE.md:175; .claude/skills/cura-e-selos/SKILL.md:57.

## 3. Endereços dos pedidos

Na tabela, **explícito** significa transportar `supervisor_id=A`, `B`, `sem` ou `supervisor_id=` da própria tela. A marca de gravação fica reservada ao campo e ao X. x_1_aval.txt:7-8.

| Tela / pedido | Local | Leva hoje? | Mudança |
|---|---|---|---|
| Central, lista e troca de filtros | app/chamados/views.py:850; app/templates/chamados/painel_gestao.html:385 | Sim | Explícito; marcar mudança do campo |
| Central, pílulas, Mensagens e Equipe | app/chamados/services/painel.py:249,299 | Sim | Usar recorte efetivo |
| Central, paginação resumo/detalhada | app/templates/chamados/partials/_lista_resumo.html:12; app/templates/chamados/partials/_paginacao_chamados.html:6 | Sim | Manter explícito |
| Central, alternar resumo/detalhada | app/templates/chamados/painel_gestao.html:357 | Parcial | Conservar vazio ao montar URL |
| Central, placar automático e ETag | app/templates/chamados/painel_gestao.html:264; app/chamados/views.py:990 | Sim | Sem gravação de sessão |
| Central, fio e atualização após ato | app/templates/chamados/painel_gestao.html:465,498; app/chamados/views.py:1074 | Resumo sim | Transportar também na detalhada e retorno |
| Central, Cobrar TODOS prévia/envio | app/templates/chamados/painel_gestao.html:63; app/chamados/views_cobrar.py:154 | Sim | Preservar valor explícito e envelope |
| Central, arquivar lote | app/chamados/views_arquivar.py:113 | Sim | Preservar |
| Central, Arquivados e Validar em lote | app/chamados/views_arquivar.py:174; app/chamados/views_cobrar.py:456 | Não | Transportar contexto; universos próprios atuais |
| Central, atos individuais por ID | app/templates/chamados/partials/_lista_chamados.html:115; app/templates/chamados/painel_gestao.html:499 | Parcial | Recorte no retorno à lista |
| Resolver, lista, filtros, busca e atualização | app/templates/chamados/partials/_js_resolver.html:120,228 | Não | FormData e URL explícitos |
| Resolver, lados, motivos e Folha já entregue | app/chamados/views_resolver.py:286 | Não | Explícito nas pílulas e no endereço de destino |
| Resolver, página, período e anteriores | app/chamados/views_resolver.py:176,459 | Não | Incluir no recorte assinado |
| Resolver, gaveta e próxima pessoa | app/templates/chamados/resolver.html:116; app/templates/chamados/partials/_js_resolver.html:283,313 | Não | Reusar `busca` efetiva |
| Resolver, caso/dia/pergunta/HE decidida | app/templates/chamados/partials/_resolver_pessoa.html:9,25,41,54 | Não | Transportar na navegação interna |
| Resolver, conversa, calendário, atos e releitura | app/templates/chamados/partials/_resolver_pessoa.html:29,127,154,228; app/templates/chamados/partials/_js_resolver_gaveta.html:105 | Não | Contexto da gaveta no pedido e releitura |
| Resolver, Validar várias | app/chamados/views_resolver.py:347,384 | Não | Oferta assinada com recorte explícito |
| Resolver, Cobrar todos prévia/envio | app/chamados/views_resolver.py:416; app/chamados/views_cobrar.py:154 | Não | Filtros assinados com supervisor |
| Uniformes, lista/barra | app/colaboradores/views_uniformes.py:45,79 | Não | Mesmo filtro cumulativo |
| Uniformes, página e PDF | app/templates/colaboradores/uniformes/lista.html:40; app/colaboradores/views_uniformes.py:100 | Não | `base` inclui explícito |
| Uniformes, Abertos/Histórico/Pedir/Peças | app/colaboradores/views_uniformes.py:86 | Não | `extra` inclui explícito |
| Uniformes, gaveta e foto | app/templates/colaboradores/uniformes/lista.html:23; app/templates/colaboradores/uniformes/_gaveta.html:5 | Não | Contexto explícito |
| Uniformes, Separar/Entregar/Recusar | app/templates/colaboradores/uniformes/_gaveta.html:16,22; app/colaboradores/views_uniformes.py:140 | Não | Preservar na gravação e volta |
| Uniformes, buscar pessoa, tamanho, Pedir e Peças | app/templates/colaboradores/uniformes/_pedir.html:4,9,15; app/templates/colaboradores/uniformes/_pecas.html:4,6,18 | Não | GET/POST e retorno explícitos |

## 4. Links externos e ida e volta

- Central: `colab_id`, `chamado_id`, `pergunta_id`, `foco`, `pauta`, `q` e `_abrir_volta`. Geradores em app/chamados/services/tarefa_do_dia.py:925; app/folha/views.py:788; app/escala/services/cadastro_realidade.py:15; app/templates/ponto/espelho.html:251; app/templates/core/_painel_card.html:45; app/templates/core/_copiloto.html:566.
- Resolver: `pessoa`, `q`, `dia` legado e endereço direto da pessoa com `caso`, `pergunta`, `olhar`, `escala_admin`, `folha`. app/chamados/views_resolver.py:155,435,531; app/colaboradores/views.py:2289.
- Uniformes: `pedido` abre gaveta e `q` busca. A pílula do Painel gera `estado=pedido` e contexto de volta. app/colaboradores/views_uniformes.py:102,127; app/colaboradores/services/uniformes.py:257.
- Proposta de marca na URL `entre_centrais=1`. No botão Resolver, retirar `f-supervisor` do laço e apagar expressamente `volta.searchParams.delete('supervisor_id')`. Marcar os dois endereços, manter `history.replaceState` e os demais filtros atuais. app/templates/chamados/painel_gestao.html:597.
- Conservar a marca nos caminhos internos da Resolver e utilizá-la no Voltar à Central, inclusive com busca. Preservar o mecanismo existente de contexto externo. app/templates/chamados/resolver.html:26; app/core/templatetags/nav_extras.py:42; app/core/respostas.py:80.
- A seta do navegador recupera o endereço da Central sem supervisor. A casa já recarrega páginas restauradas pelo navegador. app/static/pwa.js:467; app/templates/base.html:20.
- A gaveta aberta pela Folha usa a competência própria, sem consultar escolha da sessão. app/chamados/views_resolver.py:538,550; app/templates/folha/_gestao_lista.html:35; app/templates/folha/_gestao_colunas.html:17.

## 5. Resolver — um único recorte

- Autoridade é o posto do caso, apresentado em `apresentar_linhas(casos, *, agora)`. app/chamados/services/resolver.py:59,292.
- Ponto único `no_recorte(casos, entradas, empresa='')` com leitor opcional de supervisor pelo mapa de donos. O mesmo aplicador da casa cruza os demais filtros. app/chamados/services/resolver.py:105; app/core/filtro.py:171.
- Vivo: aplicar antes do cálculo caro do dia e da classificação dos entregues. Lavrado: aplicar ao posto do caso adaptado, antes de separar entregues e vivos. app/chamados/services/resolver.py:151,182; app/chamados/services/resolver_lavrado.py:59,122,146.
- Repassar o mesmo mapa para apresentação, lista, gaveta e HE decidida. app/chamados/views_resolver.py:200,480,560,572; app/chamados/services/resolver.py:312; app/chamados/services/resolver_lavrado.py:182.
- `Validar várias` recebe a oferta das linhas já recortadas e confirma pelas referências assinadas. Manter a identidade e as permissões existentes. app/chamados/views_resolver.py:347,384.
- Cobrança: carregar os donos uma vez antes de `_ids_no_recorte`, passar esse mapa até `_cobrar_pessoa` e usar novamente na releitura sob trava de cada pessoa. app/chamados/views_cobrar.py:56,67,91,182,227.
- Prévia antiga: falta `supervisor_id` dentro de `entradas` nos dois envelopes assinados. Exigir presença inclusive quando vazio. Responder com o JSON existente, “Abra a prévia novamente.”, antes de selecionar ou enviar. app/chamados/views_resolver.py:416,455; app/chamados/views_cobrar.py:168,237.
- Manter o caminho curto de `_ids_no_recorte` para filtros efetivamente vazios, mesmo que o envelope contenha `supervisor_id=''`. app/chamados/views_cobrar.py:57.
- Parâmetros novos opcionais preservam os consumidores da Gestão de campo e da lavra. app/core/views_gestao_campo.py:81; app/chamados/services/lista_resolver_lavrada.py:145.

## 6. Uniformes

Usar o posto gravado no pedido, independentemente do posto atual da ficha. Aplicar supervisor também ao conjunto que alimenta a barra e ao PDF. app/colaboradores/views_uniformes.py:21,47,65,79; app/colaboradores/services/uniformes.py:231.

- O PDF deve receber o nome pelo mesmo mapa de opções e conservar os números do recorte. app/colaboradores/views_uniformes.py:55,65; app/core/relatorio_pdf.py:64.
- Preservar supervisor em `base` e no `extra` navegável, inclusive vazio. O `extra` do formulário continua sem duplicar o campo select. `_voltar` conserva a escolha ao reabrir pedido ou Peças. app/colaboradores/views_uniformes.py:77,96,127.
- Pílula Uniformes do Painel mantém sua contagem atual. Meus permanece fora. app/colaboradores/services/uniformes.py:255; app/colaboradores/views_uniformes.py:214.

## 7. Aviso e X

- Central, junto ao título, atualizar pelo `dataset` do recorte publicado pela lista após o swap. Uma escolha pendente ainda não deve alterar o aviso. app/templates/chamados/painel_gestao.html:13,311,337; app/chamados/tests/test_central_supervisor.py:63.
- Resolver, junto ao título da resposta reconciliada com a lista. app/templates/chamados/partials/_js_resolver.html:75.
- Uniformes, junto ao título, incluído na troca OOB. app/templates/colaboradores/uniformes/lista.html:7,9.
- O X esvazia o select e dispara sua mudança marcada. Sem supervisor apresenta “Vendo só: sem supervisor”. Todos esconde o aviso. O Limpar comum conserva supervisor. app/core/filtro.py:239,306; app/chamados/views_resolver.py:508; x_1_aval.txt:9.
- Opt-in no componente compartilhado e no aplicador. Usar `supervisor_id` cru. Retirar o chip duplicado do supervisor em Uniformes, mantendo seu nome no PDF. app/templates/core/_filtro_campos.html:33,90; app/templates/core/_filtro_ativos.html:15; app/core/filtro.py:37,252.
- LEIS-UI cobra mesmo universo de lista/contador/ação, filtro cumulativo, PDF padrão e mudança visual autorizada. app/docs/LEIS-UI.md:12,23,69,95,203.
- Contrato cobra opt-in, AND, X isolado, preservação do foco, OOB e zero consultas no aplicador. app/core/tests/test_contract_filtro_universal.py:110,148,216,290,331,350.

## 8. Consultas

Orçamento de SELECTs adicionais, estimado estaticamente [nao verificado]. O mapa é local ao pedido HTTP.

| Caminho | Aumento esperado |
|---|---|
| Central cheia | 0; eliminar a segunda leitura de donos com `recorte` já disponível |
| Central parcial, placar e cobrança | 0; já recortam supervisor |
| Resolver lista cheia | Até +3 (mapa, ligações Campo e contas); em lista não vazia, +2 |
| Resolver gaveta | 0 com casos; até +1 se precisar do mapa para recorte vazio |
| Resolver Cobrar | +1 com supervisor ativo por prévia/envio inteiro; 0 em Todos |
| Uniformes lista, barra e PDF | Até +4 fixos; um mapa atende tudo |
| Uniformes gravações | 0 consultas novas de supervisor; transportar valor no contexto |

Fontes: app/core/views_supervisao_campo.py:24,56; app/colaboradores/services/estrutura.py:242,465; app/chamados/services/painel.py:209; app/chamados/services/resolver.py:294.

Atenção ao perfil legado `supervisor_posto`: Uniformes já pode ler donos duas vezes pela autorização. Para cumprir uma leitura total na lista, repassar o mapa aos leitores existentes de visibilidade, conservando exatamente seus predicados. app/colaboradores/mixins.py:225,263; app/colaboradores/services/uniformes.py:60; app/colaboradores/tests/test_uniformes.py:230.

## 9. Censo de provas

**Seis exigidos pelo aval, mais a volta**

- app/chamados/tests/test_contract_filtros_painel.py:21,43,77 — nove campos, disparadores, placar e recorte efetivo.
- app/chamados/tests/test_central_supervisor.py:33,63,80,93 — combinações, inválido, ETag, custo, arquivar e navegador.
- app/chamados/tests/test_resolver_lista.py:119,187,360,416 — limpar, filtros, somas, autoridade e consultas; atualizar expectativa do mapa único.
- app/chamados/tests/test_resolver_cobrar_massa.py:100,145,317 — prévia, mudança de recorte, releitura sob trava, concorrência e reserva.
- app/colaboradores/tests/test_uniformes.py:230,254,327,371 — permissão, custo, PDF, barra e cascas.
- app/core/tests/test_contract_filtro_universal.py:36,110,148,232,350 — campo opcional e contrato compartilhado.
- app/chamados/tests/test_smoke_central_abre_resolver.py:56,85 — trocar exigência antiga por marca e retorno com escolha atual.
- app/chamados/tests/test_resolver_mais_portas.py:300,337,353 — manter URLs das portas, autoridade, contexto e retorno.

**Demais provas relacionadas localizadas**

- Central: app/chamados/tests/test_central_filtro.py:53,106; test_central_rapida.py:253; test_e5b_cobrar_massa.py:105,129; test_smoke_central_limpa.py:212,383; test_painel_gestao_caracterizacao.py:58,187; test_profile_placar_rodinha.py:81 — filtros, hashes, rede, contadores e custo.
- Selos Central: app/chamados/tests/test_selo_painel_oferece_cobrar.py:237,321; test_fila_validar_lote.py:417; test_contract_juiz_chamado.py:63; test_contract_origem_do_catalogo.py:50; test_badge_topo_coerente.py:61; test_aceite_placar_vivo.py:16; test_ui_fatia0.py:27; test_ui_fatia2_taxonomia.py:66 — portas, JS, rótulos, números e controles.
- Resolver: app/chamados/tests/test_resolver.py:147,196,364,612; test_resolver_lavrado.py:51,390; test_resolver_lavrado_leitura_pagina.py:94,184; test_resolver_gaveta.py:118,224; test_resolver_validacao_lote.py:88,363; test_resolver_atos.py:736; test_resolver_conversa.py:53; test_porta_chamado_e3.py:148 — equivalência, caso, HE, validação, autoridade e ausência de escrita indevida.
- Navegador Resolver: app/core/tests/test_smoke_resolver.py:358; test_smoke_resolver_lista.py:229,622; test_smoke_resolver_espera.py:117,251; test_smoke_resolver_proxima_guardada.py:101; test_smoke_resolver_portas.py:250; test_largura_cheia_campo_resolver.py:71 — navegação, gavetas, cache, rede e largura.
- Uniformes: app/colaboradores/tests/test_smoke_uniformes.py:111,175; test_smoke_uniformes_pessoa.py:29; test_uniformes_pessoa.py:52; test_chokepoint_cadastro_gate.py:92 — gravações, cascas, Meus e escritores.
- Selos compartilhados: app/core/tests/test_contract_busca.py:44; test_tripwire_contagem_de_pendencia.py:87; test_medida_turno_do_par.py:352,382; test_selo_volta_ao_contexto.py:349,689; test_tripwire_modo_app.py:50; test_modelo_da_casa.py:103; test_pilula_uma_medida.py:136; test_contract_template_bem_formado.py:162 — busca, autoridade, relógio, contexto, casca e estrutura.
- A contagem congelada de ligações inclui `montar_qs_filtrado → recorte_supervisor → donos_dos_postos → esta_desligado`, uma ligação em cada trecho. Registrar diferença somente se efetivamente mudar e conferir a guarda. app/core/juizes.py:2424,2434; app/core/tests/test_piramide_dos_juizes.py:59,137.

Exaustividade dos testes que chegam indiretamente a essas funções [nao verificado]. [nao verificado]

## 10. RED, Pronto e defeitos plantados

| Caso / entrada | Resposta e prova | Defeito a plantar |
|---|---|---|
| 1. Escolher A na Central; abrir as outras telas | Ambas em A; navegador, 1920/1366, mouse/teclado. x_1_aval.txt:4,23 | Ignorar sessão em uma tela |
| 2. Trocar para B na Resolver; Voltar e seta | Central em B mesmo com `q`; testar os dois caminhos. app/templates/chamados/painel_gestao.html:597 | Deixar A na URL de volta |
| 3. X; sair e entrar | Três telas em Todos; repetir para Sem supervisor. x_1_aval.txt:6,9 | Manter chave antiga |
| 4. A na Resolver, casos A/B/sem dono | Lista, motivos, entregues, próxima pessoa e Validar várias coerentes; vivo/lavrado/HE decidida. app/chamados/services/resolver.py:105 | Omitir o filtro na lavra |
| 5. Cobrar A, inclusive prévia antiga | Somente A; mudar posto entre prévia/envio; captura de envio e recusa da prévia antiga. app/chamados/views_cobrar.py:56,168 | Retirar recorte da releitura |
| 6. B guard

[truncado em 20000 de 23926 caracteres]

## 01/01 21:20 · sessao efd7522c2a33 · - · - · origem=Ronald (tmux)

- **2863 CRONS** — FECHAR. Marca retirada, borda usa `timezone.localdate()` e não importa testes. Sem medida individual aplicável. `app/core/management/commands/crons.py:41-55`, `app/docs/BACKLOG.md:891`.
- **2866 FUNIL** — FECHAR entrada agregada. Em 05/11 foram conferidos 91 procedentes, nenhum travava fila 1. Cinco itens de motor exigem `!`. Catálogo individual e impacto atual [nao verificado]. `app/docs/RELATO-ARQUIVO.md:55325-55331`.
- **2869 F-346** — Não abriu em 19/12, com zero sobreposições em 109 pessoas. Contador de órfãs e tratamento de `ValidationError` já existem. Corrida entre ciclos, trilha, relógio e lacunas de selo não têm dano atual provado. Confirmação preservada intencionalmente pelo teste existente. `app/docs/RELATO.md:7033-7036`, `app/ferias/services.py:135-165`, `app/ferias/views.py:741-757`, `app/ferias/test_remarcar_limpa_janela_f346.py:107-118`.
- **2873 TOAST** — Produto implementa fronteira de 200 caracteres. Selo ainda incompleto. Ramo `metodo` protegido previamente por `@require_POST`. ESPERA PALAVRA para fatia ESMERIL, conforme corte vigente. `app/templates/core/_dialogo.html:61-74`, `app/core/tests/test_toast_le_o_motivo.py:25-43`, `app/escala/views_wizard.py:168-185`, `app/docs/CORTES.md:3751`.

Consultas, exemplos e cruzamentos foram encaminhados ao agente principal. Nenhum desses itens abre obra independente.

## 01/01 21:20 · sessao 626cfeb86dad · - · - · origem=Ronald (tmux)

- **2857** — projeção futura prevista, rederivação com invalidação já feita e predicados parciais alinhados ao juiz. DIFF ainda omite casos declarados e deve ficar com o motor novo. Medição de dezembro 0, janeiro 69/2.139 em 19/12, sem dano provado. `app/docs/BACKLOG.md:2856`, `app/ponto/services/ausencia.py:223-276,2033-2046`, `app/ponto/management/commands/diff_calculador.py:141-197,602-625`.
- **2888** — ESPERA PALAVRA. O campo continua ausente, o mapa recusa tipo desconhecido, há lista administrativa e a migração exige autorização. O texto vigente do CONGELA-O-20 permite crescer somente por corte, salvo exceções provadas. Você autoriza criar a faixa no cadastro, semeada pelo mapa vigente? `app/docs/CORTES.md:877`, `app/docs/RELATO.md:19562-19568`, `app/ponto/models.py:582-615`, `app/ponto/precedencia.py:50-109`.
- **2889** — fallback condicional ainda existe e o risco é demonstrável pelo código. Casos reais de falha de leitura e dano financeiro [nao medido]. FECHAR entrada independente, aproveitando alerta administrativo. `app/ponto/catalogo/ausencias.py:240-286`, `app/ponto/services/vigia_ausencia.py:174-205`, `CLAUDE.md:260-272`.

Sondas, exemplos hipotéticos, cruzamentos e referências dos modelos foram entregues ao agente principal. Nenhum arquivo foi escrito ou teste executado. [nao verificado]

## 01/01 21:20 · sessao 4da0ec3079a3 · - · - · origem=Ronald (tmux)

- **2852 G2 — FECHAR.** Medida pronta 06/11 09:2x, 46 casos, 12 para admin, 2 obras existentes, 32 sem obra, 7 divergentes. G2: 3 BATIDA, 2 CADASTRO, 3 sem dia. `app/docs/BACKLOG.md:2851`, `app/docs/RELATO-ARQUIVO.md:47703-47718`. 
- **2853 empresa 1 — JA FAZ.** O vigia recorta `Empresa.em_rollout`; medida antiga 1 colab/19 dias, 06/11 09:2x. Corte 16/11 declara empresa 1 fora de operação e libera mudança só pela tela. `app/chamados/services/vigia_fio.py:284-295,560-564`, `app/colaboradores/models.py:45`, `app/docs/CORTES.md:941`, `app/docs/RELATO-ARQUIVO.md:47693`. Consulta `censo_alcance(empresas=[1],agora=agora,competencia=(m,a),limite=10**9)['alcance_dias']`, filtrar `r[4:7]==['sem_porta','e','sem_pergunta_viva']`, contar colabs `r[1]` e pares `(r[1],r[2])`. Assinatura aceita ID ou instância.
- **2856 G1 — FECHAR.** 06/11 09:2x, 5 casos, 12/12 datas retentoras com porta, 0 bug. Exemplo 21/10 retido por 29/10, fila/cobrar CADASTRO. `app/docs/RELATO-ARQUIVO.md:47694-47702`. Sonda `dias_que_seguram(e,m,a,hoje=hoje)['dias']` comparada com `CelulaDia` do mesmo colab na janela e `status_dia` ok/folga, excluídas datas retentoras. Portas pelo `censo_alcance`. `app/folha/fora_da_folha.py:131-187`, `app/escala/models.py:1978-1982,2115`.
- **2860 F3 — JA FAZ** (rejulgamento e reata). Rejulga mês quando defeito True→False em `app/escala/folgas.py:365-388,475-488,570-622,637-660`. Reata só pai na fila, 20 pais/61 dias, 13 silenciados na lista. `app/chamados/management/commands/reatar_beco_folga_ao_limbo.py:54-91`, `app/docs/RELATO-ARQUIVO.md:47815`. Pouso 05/11 17:5x, 60/463 perguntas mortas no ensaio, sem migration. `app/docs/RELATO-ARQUIVO.md:47816,55289-55296`. F4 e fila 1–8 sem laudo disponível, [nao verificado]. Sonda F4 `dias_folga_nao_definida_sem_porta(e,ini,fim,hoje,agora=agora)` na janela de competência sem entrega e fora de `competencias_a_lavrar(e,hoje)`, contar pares `(cid,a['data'])`. `app/escala/services/cadastro_realidade.py:492-499`, `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:97-109`. 
- **2867 G3G4 — FECHAR.** 06/11 00:3x, 19 casos, 4 ESTRUTURA, 2 CADASTRO, 5 BATIDA, 8 sem dia. Um caso estrutural coberto pelo FIO, 3 resíduos fechados 11/12. `app/docs/RELATO-ARQUIVO.md:55475-55493`, `app/docs/BACKLOG.md:2857`. G2/G3/G4 sonda atual `e6_oraculo --mes 12 --ano 2026` e `--mes 1 --ano 2027`, sem `--csv`, divergências por dono. Rótulos históricos Gx não identificáveis por campo de modelo [nao verificado]. `app/ponto/management/commands/e6_oraculo.py:294-369,390-393`, `app/ponto/models.py:403-414`.
- **2884 O261 fase 1 FECHAR, fase 2 FATIA DE BACKFILL-UNICO.** Matriz 04/11: 3016, 1332 cutucadas, rollback nulo, 0 erros. `app/docs/RELATO-ARQUIVO.md:47992`. Sonda estoque datado: `PerguntaDisputa.objects.filter(conversa=False,data_evento__range=(ini,fim),colaborador__empresa=e)`; `pergunta_viva(p,agora=agora)`, `chamado_que_lista(p)` em TERMINAIS, `ChamadoColaborador.recusa_da_reabertura()[0]`; agrupar `(p.colaborador_id,p.data_evento)` por motivo. `app/chamados/models.py:3038-3063,1424-1470`, `app/chamados/juizes.py:373-377,963`, `app/chamados/services/fio.py:100-119`. Só registro até último horizonte, depois obra por palavra e `!` se tocar gravado/vínculo. `app/docs/BACKLOG.md:1115,2883`, `app/docs/CORTES.md:869`, `app/docs/LEIS.md:147`. Autoriza abrir BACKFILL-UNICO quando cair o último horizonte?

L-040 lista, L-099 dono, L-113 ato novo e TXT anterior preservado, L-124 horizonte. `app/docs/LEIS.md:90,124,147,160`. Cruzamento livro dos toques em `vigiar_fio_morto.py` para alterações no vigia, registrado no pouso F3. `app/docs/RELATO-ARQUIVO.md:55289-55296`. Teto de todas entradas independentes zero. Medidas de dezembro/janeiro e horários de ocorrências individuais [nao verificado].

## 01/01 21:18 · sessao 00a1824b2a6f · - · - · origem=Ronald (tmux)

Resolver conferida, com os achados enviados ao agente principal.

- Recorte único em `app/chamados/services/resolver.py:105`, usado pela lista viva, lista lavrada, gaveta, HE decidida e releitura do Cobrar.
- A prévia anterior à subida precisa da presença explícita de `supervisor_id`, inclusive vazio, dentro dos filtros assinados. A resposta JSON existente permite pedir nova prévia sem erro de servidor (`app/chamados/views_cobrar.py:168-172,237`).
- Reutilizar o mesmo mapa de donos na seleção e na apresentação, inclusive nas releituras do envio (`app/chamados/services/resolver.py:294`, `app/chamados/views_cobrar.py:91,182,227`).
- Folha e Gestão de campo conservam suas entradas independentes (`app/chamados/views_resolver.py:538-555`, `app/core/views_gestao_campo.py:81-83`).
- Estimativa para Resolver de 49–71 linhas de produto e 77–112 de teste [nao verificado]. [nao verificado]

Nenhum arquivo foi gravado. Duas janelas de leitura ultrapassaram o limite aproximado solicitado, em `app/chamados/services/resolver.py:42-198` e `app/templates/chamados/partials/_js_resolver.html:120-249`.

## 01/01 21:18 · sessao ce052db40dfd · - · - · origem=Ronald (tmux)

Uniformes usa uma única lista para Abertos, Histórico e PDF (`app/colaboradores/views_uniformes.py:45`). O recorte deve usar o posto congelado do pedido, com o leitor opcional de `core/filtro.py:37,171`. Reaproveitar a carga dos donos para o campo, filtro, barra e PDF (`app/core/views_supervisao_campo.py:24,56`).

A propagação precisa alcançar `extra` das gavetas, atalhos e gravações, `base` da paginação e PDF, inclusive `supervisor_id=`. Manter `fu.extra` separado para evitar duplicação com o select (`views_uniformes.py:77-110,119-129,178-208`). O aviso acompanha a lista por troca OOB (`app/templates/colaboradores/uniformes/lista.html:7-14`).

Custo incremental de até quatro consultas fixas para opções e mapa. Há uma ressalva no perfil legado `supervisor_posto`, que já pode repetir a leitura dos donos na autorização (`app/colaboradores/mixins.py:225-233,263-265`).

O menu Uniformes permanece pendente de clique nas duas cascas, portanto o caso de origem pelo menu exige resolver essa divergência (`app/docs/BACKLOG.md:3142`, `app/docs/CORTES.md:3874`, `app/colaboradores/tests/test_uniformes.py:371-385`).

Estimativa de 31–39 linhas de produto específicas de Uniformes e 33–45 de teste, além dos componentes compartilhados [nao verificado]. Censo, pedidos e referências detalhadas enviados ao agente principal. Nenhum arquivo alterado. [nao verificado]

## 01/01 21:17 · sessao 927a0736510e · PILULA-UMA-MEDIDA · construtor · origem=Code

RESUMO: achado | proximo: sessao rodar RED, mutantes e suite | onde: app/templates/colaboradores/editar.html:263

Troca aplicada integralmente. Os nove hashes resultantes coincidem com `x_1_troca.patch`. [nao verificado]

**Decisões**

- T-1. Calendário e Espelho leem `cor_dia` do juiz. (`app/templates/colaboradores/partials/_calendario_grade.html:110`, `app/templates/ponto/espelho.html:206`)
- T-4. Os dez comandos receberam `escapejs`. A varredura estática encontrou zero confirmações restantes com interpolação crua de nome. (`app/colaboradores/tests/test_gaveta_da_ficha.py:106-107`)

**Ressalvas ao anexo**

- A linha de disparar onboarding passou de 238 para 247 colunas, ultrapassando o teto. (`app/templates/colaboradores/editar.html:263`)
- O fallback do calendário conserva o texto laranja, mas altera a borda de `#fdba74` para `#c2410c66`. (`app/templates/colaboradores/partials/_calendario_grade.html:110`)

Preservei exatamente o anexo conforme solicitado.

**Mutantes para a sessão**

- Restaurar as cores fixas da falta, separadamente no calendário e no Espelho. (`app/colaboradores/tests/test_chip_ausencia_duas_linhas.py:222-230`)
- Retirar cada um dos dez `escapejs`, individualmente. (`app/colaboradores/tests/test_gaveta_da_ficha.py:96-107`)

**Teto:** produto **12/25**, testes **29/100**, conforme o diff dos nove arquivos. [nao verificado]

RED, mutantes e suíte [nao verificado]. Entrega sem commit. [nao verificado]

## 01/01 21:17 · sessao 8762919c0ae0 · - · - · origem=Ronald (tmux)

Central conferida e referências enviadas ao agente principal. Os pontos decisivos são:

- Reaproveitar `recorte_supervisor`, `donos_dos_postos`, `postos_e_donos` e `supervisores`, compartilhando a leitura dos donos. `app/colaboradores/services/estrutura.py:242-270`, `app/core/views_supervisao_campo.py:24-86`.
- Marcar exclusivamente a mudança do campo e o X, pelo cabeçalho HTMX. Preservar `supervisor_id=` em Todos ao alternar o modo. `app/templates/core/_filtro_campos.html:33-38`, `app/templates/chamados/painel_gestao.html:304-308,357`.
- Retirar o supervisor do endereço da Central na ida para Resolver e marcar ambos os endereços. `app/templates/chamados/painel_gestao.html:595-613`.
- Provar a volta com a escolha atual, inclusive restauração pelo navegador. O teste existente exige o endereço antigo. `app/chamados/tests/test_smoke_central_abre_resolver.py:74-85`.
- Arquivados e Validar em lote da Central são portas avulsas de universo próprio, atualmente sem recorte de supervisor. `app/chamados/views_arquivar.py:174-201`, `app/chamados/views_cobrar.py:456-474`.
- Estimativa da Central de 13 a 24 linhas de produto, além do helper compartilhado, e 32 a 60 de teste [nao verificado]. [nao verificado]

## 01/01 21:16 · sessao 2d674f4cecf4 · PILULA-UMA-MEDIDA · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 5 | proximo: dossie do item (10) | onde: app/colaboradores/views.py:1171

**a) Conferência por assunto**

- **(10) Verde.** A gaveta conta batidas brutas e omite os dados de login e aplicativo. A correção usa fontes existentes. `app/colaboradores/views.py:1171`, `app/colaboradores/views.py:1233`, `app/colaboradores/services/detalhe.py:49`, `app/core/canal.py:19`.
- **(8) Verde.** A página solta está registrada na fila. A própria view contém a gravação, a permissão e o retorno que precisam ser tratados. `app/docs/BACKLOG.md:3598`, `app/colaboradores/views.py:3308`.
- **(1) a (7) Verde.** As emendas expressas autorizam a escolha na sessão e sua extensão às três telas. O contorno azul continua valendo. `app/docs/CORTES.md:4804`, `app/docs/CORTES.md:3890`, `app/docs/CORTES.md:4883`, `CLAUDE.md:214`.

**b) LEIS-UI**

- L1, L2 e L6 exigem recorte coerente entre lista, contadores e ações, com componente e aplicador comuns. Compatível com o aval. `app/docs/LEIS-UI.md:12`, `:23`, `:68`.
- A volta ao contexto deve usar o juiz existente `destino_volta`. `app/docs/CORTES.md:1021`, `app/core/respostas.py:80`.
- O X é permitido. Deve produzir a ação anunciada e, se for ícone, seguir a L10. `app/docs/LEIS-UI.md:39`, `:121`.
- Limpar normalmente apaga todos os filtros. O item (4) autoriza expressamente preservar Supervisor nas duas telas. `app/core/filtro.py:306`, `app/core/tests/test_contract_filtro_universal.py:232`.
- A aparência está autorizada nos limites escritos. L12 e L13 são respeitadas. `app/docs/LEIS-UI.md:203`, `:216`.

**c) Caminhos proibidos**

- **(8) Sim.** As três entradas chegam à mesma porta. É possível corrigir formulário, recusa e retorno em colaboradores, usando o juiz de destino existente. `app/ponto/services/diagnostico_escala.py:222`, `app/escala/services/cadastro_realidade.py:906`, `app/colaboradores/urls.py:97`.
- **(1) a (7) Sim.** Os pontos de intervenção estão em chamados, colaboradores, core e seus templates. `app/chamados/views_resolver.py:144`, `app/chamados/services/resolver_lavrado.py:122`, `app/chamados/views_cobrar.py:56`, `app/colaboradores/views_uniformes.py:45`.

**d) Sessão**

- Sim, é uma gravação na tabela de sessões existente. O aval autoriza expressamente essa única escrita nos itens (1) e (2) e no Proibido. `app/config/settings/base.py:144`, `CLAUDE.md:214`.

**e) VEZ e TETO**

- Corretos conforme o aval fornecido. Primeiro (10), depois (8), depois (1) a (7), respeitando as vagas e o comboio montado. Tetos respectivos de 15/35, 40/70 e 150/260, com 1, 1 e 2 voltas. `CLAUDE.md:214`, `:277`, `.claude/skills/raias-e-pouso/SKILL.md:44`.

**Observações**

1. O aval literal foi lido pelo anexo da mensagem. Sua presença na cópia, o hash Git e o estado do c77 estão [nao verificado].
2. Os números de produção, a contagem de pessoas do Vincular e a marcação RESPONDIDA do item (9) estão [nao verificado].
3. O cumprimento dos tetos depende do diff do construtor. [nao verificado].
4. A regra do B3 também admite liberação por opus independente em caso de ERRO-BOBO. A sessão pode reservar a liberação ao Ronald. `.claude/skills/paradas-e-avais/SKILL.md:23`.
5. Se houver alteração em JavaScript comum ou template base, observar o portão de smoke nas duas cascas. `.claude/skills/front-ui/SKILL.md:15`.

**Os três assuntos seguem.** `CLAUDE.md:214`.

## 01/01 21:16 · sessao 1a664dba36e0 · ENTRADA-LOTE66-0101 · leitura · origem=Code

RESUMO: achado | proximo: nenhuma | onde: app/docs/BACKLOG.md:2838

**Base da entrada.** O anexo foi recebido no pedido. A cópia tem o BACKLOG deslocado uma linha. O hash não pôde ser conferido [nao verificado]. As medidas abaixo são históricas, salvo indicação contrária.

**Régua comum:** menos de dez pessoas e nenhum dinheiro exportado errado levam à lista do DP. Dependência de juiz vivo leva à obra dona. Escala, vínculo, motor v2 e gravado exportado exigem aval. Teto de construção nova nesta entrada: zero voltas. `CLAUDE.md:193-195,255-283; CORTES.md:1094,1149,1208; LEIS.md:124`.

**Sondas propostas:** para cada `(m,a)` em `[(12,2026),(1,2027)]`, `J(c)=janela_fechamento(m,a,c.empresa)` e `N(P)` conta colaboradores distintos e pares distintos `(colaborador_id,dia)`. Resultados atuais [nao medido]. `app/ponto/janelas.py:66; app/colaboradores/models.py:323`.

### Conferência dos itens

- **2804 — RC2.** A acusação original perdeu parte do fundamento. RC2 é alarme negocial, corretamente separado de cron quebrado. O placar recebe o número, mas falta sua entrada na lista A5, já registrada. Em 10/11, três casos históricos foram reabertos. `app/core/services/crons_quebrados.py:16,46; app/core/management/commands/pipeline_placar.py:78,133,145; BACKLOG.md:2810; RELATO-ARQUIVO.md:47050`.
- **2805 — teste ORM.** Já existe prova de RC2 com banco no teste de varredura de cluster, com rajada de 22/10 às 18:56–19:05 e uma pendência. O contador específico de encerrados continua provado em dublê. Sem dano produtivo demonstrado. `app/ponto/tests/test_varredura_cluster_evento.py:65; app/ponto/tests/test_o169_cluster_encerrado_sem_lastro.py:388`.
- **2806 — vocabulário.** Ainda devolve `PONTO` para uma ocorrência estrutural. Certo pela L-099: `ESTRUTURA`. Três casos históricos curados; dano decorrente do rótulo [nao medido]. `app/ponto/services/cluster_espurio.py:150,232; LEIS.md:124`.
- **2809 — concorrência.** A porta relê e confere o universo sob trava, dentro do atomic. A prova específica em duas conexões continua [nao verificado]. Ocorrência produtiva [nao medido]. `app/ponto/services/cluster_espurio.py:273-304`.
- **Sonda 2804–2809:** `ids=contador_cluster_encerrado_sem_lastro()['pks']; N((h.colaborador_id,d) for h in ChamadoColaborador.objects.filter(pk__in=ids).select_related('colaborador__empresa') if (d:=dia_do_fato(h,fortes=True)) and J(h.colaborador)[0]<=d<=J(h.colaborador)[1])`. Mede o universo atual. Histórico de concorrência exige trilha adicional. `app/ponto/services/cluster_espurio.py:90; app/chamados/models.py:52; app/chamados/juizes.py:92`.
- **2815 — selo.** Ainda aceita texto contendo `1` quando o contador deveria ser exatamente 1, inclusive 10. Fixture de 27/10, relógio 28/10 09h. Dano [nao medido]. Cruza o vigia do livro. Sonda por empresa: `N((c.pk,d) for c,d,_ in contador_fio_mudo(hoje=timezone.localdate(),agora=timezone.now(),ini=i,fim=f,empresas=[e.pk])['alvos'])`, com `(i,f)=janela_fechamento(m,a,e)`. `app/chamados/tests/test_selo_emissor_fio_mudo.py:245-274; app/chamados/management/commands/disparar_perguntas_competencia.py:77; app/chamados/management/commands/vigiar_fio_morto.py:77`.
- **2825 — estado do par.** Superada em 09/11 e absorvida pela obra encerrada em 30/11. O estado é derivado pelo mesmo juiz da aplicação. Histórico: 60 respostas, 18 pessoas nas competências 09–11. Sonda: `N((p.colaborador_id,p.data_evento) for p in PerguntaDisputa.objects.filter(motivo__in=['intervalo_saida','intervalo_volta'],data_evento__isnull=False) if J(p.colaborador)[0]<=p.data_evento<=J(p.colaborador)[1] and (estado_aplicacao_pergunta(p.disputa,p) or {}).get('detalhe','').find('falta a outra metade')>=0)`. `BACKLOG.md:2823-2824; app/chamados/models.py:3044-3063; app/chamados/services/materializacao.py:983-1017`.
- **2828 A — transições.** Os números 1.177/4.323/7.716 constam do registro de 09/11; causa individual [nao verificado]. A fila atual já particiona pelo juiz. Sonda: `r=particionar();` para cada gaveta, `N((h.colaborador_id,r['dias'][h.pk]) for h in r['gavetas'][gaveta] if r['dias'][h.pk] and J(h.colaborador)[0]<=r['dias'][h.pk]<=J(h.colaborador)[1])`. Transições históricas exigem `LogAuditoria`, ações `nascimento_chamado`/`estado_chamado`. `BACKLOG.md:2827; app/chamados/services/fila_por_causa.py:139-213; app/chamados/models.py:331,1324; app/core/models.py:349-370`.
- **2828 B — ABONA.** Col39, ausência #4879, 15/10, marcações em dia abonado e retenção: caso documentado como BATIDA. Horário e diferença no TXT [nao verificado]. Sonda: `N((c.colaborador_id,c.data) for c in CelulaDia.objects.filter(veredito='fato_em_ausencia').select_related('colaborador__empresa') if J(c.colaborador)[0]<=c.data<=J(c.colaborador)[1] and (u:=ausencia_cobre(c.colaborador,c.data,para='folha')) and efeito_vigente(u.tipo)==ABONA)`. Separar pela entrega da competência e conferir `DiaPago` nas rubricas. `RELATO-ARQUIVO.md:47594; app/escala/models.py:2069; app/ponto/turnos.py:2760; app/ponto/catalogo/ausencias.py:298; app/ponto/models.py:330-350; app/folha/export.py:731`.
- **2828 C — col94/col50.** Col94, 16/10, 19:01, pergunta #44764, chamado #31873: o fio antigo escondia a resposta em disputa fechada. O fio atual lê pergunta viva; situação de col50 [nao verificado]. Sonda: `N((p.colaborador_id,p.data_evento) for p in PerguntaDisputa.objects.filter(PerguntaDisputa.q_vivas(),disputa__fechada_em__isnull=False,data_evento__isnull=False) if J(p.colaborador)[0]<=p.data_evento<=J(p.colaborador)[1] and pergunta_viva(p))`. `CORTES.md:804,851; app/chamados/services/fio.py:411; app/chamados/services/vigia_fio.py:754-776`.
- **2828 D — resíduos/fantasmas.** Registro de 16+38 em 09/11. Identidade e causa [nao verificado]. Sonda atual das perguntas: `N((p.colaborador_id,p.data_evento) for p in PerguntaDisputa.objects.filter(PerguntaDisputa.q_vivas(),data_evento__isnull=False) if J(p.colaborador)[0]<=p.data_evento<=J(p.colaborador)[1] and fantasma_pela_lampada(p))`. Cruza juiz do fio; equivalência aos 54 originais [nao verificado]. `BACKLOG.md:2827; app/chamados/reconciliador.py:1421-1434`.
- **2828 E — tipo divergente.** Ainda sinaliza divergência e privilegia o marco cobrado. A HJ-092 registrou 617 perguntas distintas, 15 encaminhadas para conferência e 469 inconclusivas. Sonda ORM de candidatos: `PerguntaDisputa.objects.filter(tipo_resposta='hora',data_evento__isnull=False).exclude(resposta_colab='')`, por J e N, julgando pelo retorno de `_tipo_pelo_marco`. O histórico exato dos sinais depende dos logs ausentes, pois esse registro é em memória/log. `BACKLOG.md:815,1157; app/chamados/services/materializacao.py:540-604; app/core/observ.py:60-82`.
- **2837 — plantio sem dia.** A obra-mãe fechou. O emissor ainda descarta sem dia, com `logger.info` em um ramo. API e gêmea retiram a anomalia, triagem evita emissão; para marca retratada isso é correto. Dano por descarte indevido [nao medido]. Sonda de exposição: `N((b.colaborador_id,timezone.localtime(b.timestamp).date()) for b in Batida.objects.filter(tipo='S') if J(b.colaborador)[0]<=timezone.localtime(b.timestamp).date()<=J(b.colaborador)[1] and dia_do_turno_da_batida(b.colaborador,b) is None)`. Ocorrência descartada exata não recuperável pelo modelo. Cruzamento livro/ESMERIL em `app/api/views.py`, `app/api/views_core.py`. `BACKLOG.md:2329,2607; app/chamados/services/disputa_emissao.py:428,457; app/api/views.py:758-766; app/api/views_core.py:741-749; app/ponto/services/triagem_batida.py:747-763; app/ponto/turnos.py:3213`.
- **2839 — HTTP 400.** Curado em 30/12, 17:03. Exemplo de conferência às 08h: uma batida recusada continua guardada, com motivo e aviso ao DP. `app/static/pwa.js:176-184,213-235; BACKLOG.md:2838; RELATO.md:171,189`.
- **2839 — 5xx online.** Ainda existe: uma resposta HTTP 500 provoca aviso de erro, sem guardar a tentativa pelo ramo de resposta HTTP. Cenário de código; pessoa, dia e hora reais [nao verificado]. Saldo 11 registrado, sem construir. `app/templates/ponto/bater_ponto_v2.html:392-412; BACKLOG.md:2839`.
- **2839 — conta da batida guardada.** O saldo permanece guardado pelo corte BATIDA-SEM-REDE-A-3012-0822, 30/12 08:22; teto autorizado era uma volta somente para a recusa. Nova autorização sem prazo definido. Cruzamento aparência `app/static/pwa.js`. **Autoriza tratar os dois saldos, vínculo da conta e retenção do 5xx?** `PROMPTS.md:4668; BACKLOG.md:2838-2839`. Literal desse corte em CORTES.md [nao verificado].
- **Sonda 2839:** `N((b.colaborador_id,d) for b in Batida.objects.filter(canal='pwa',timestamp_dispositivo__isnull=False) if (d:=dia_do_turno_da_batida(b.colaborador,b)) and J(b.colaborador)[0]<=d<=J(b.colaborador)[1])`. Conta batidas sincronizadas. Recusas e perdas locais não têm consulta ORM exata; mínimo: contagem agregada das filas nos aparelhos. `app/ponto/models.py:51-56,79-84; app/static/pwa.js:125-145`.
- **2843 A/B/C — troca simples.** Porta B já faz edição e troca; C virou lista de 16 casos SOLO, sem escrita, em 06/11. Substituto precisa ser informado pelo admin. A sonda atual é `N((u.colaborador_id,u.data) for u in Ausencia.objects.filter(tipo='troca_de_plantao') if J(u.colaborador)[0]<=u.data<=J(u.colaborador)[1])`. Identificação automática dos SOLO [nao verificado]. `app/ponto/portas/celula.py:696-795,869-971; BACKLOG.md:1462,2842; PROMPTS.md:1907`.
- **2843 — dia convocado.** Tela já existe. Ainda erra o leitor: col945, 02/11, feriado sem falta; com convocação deveria cobrar falta. Hora/minutos [nao verificado]. Pagamento por ciclo já existe. Em 19/12, comp11 8 pessoas/13 dias, comp12 2/2: lista ao DP. Sonda: `N((c.colaborador_id,c.data) for c in CelulaDia.objects.filter(origem='editada',trabalha=True) if J(c.colaborador)[0]<=c.data<=J(c.colaborador)[1] and (ec:=vinculo_do_dia_carregado(c.colaborador_id,c.data)) and ec.feriado_vira_folga(c.data) and fatos_do_dia(c.colaborador,c.data)['faixa']=='feriado')`. Posto fechado mantém veto próprio. Cruza aparência `_calendario_grade.html` e livro `ponto/views.py`. `app/ponto/views.py:3733-3788; app/ponto/precedencia.py:429-492; app/ponto/management/commands/detectar_ausencias.py:623-637; BACKLOG.md:2234; RELATO-ARQUIVO.md:44571; LEIS.md:120`. Corte de desenho 19/11, `PROMPTS.md:2621,2624,2627`; literal em CORTES.md [nao verificado].
- **2844 — geradas em feriado.** Fechada 18/12. Comp09 exportada: 19 dias, 18 em 07/09 e um em 08/09. Feriado vence na célula gerada conforme regra. Sonda anterior com `origem='gerada'`. `BACKLOG.md:2843; app/ponto/precedencia.py:429-445; CORTES.md:1094`.
- **2845 — chave sem tela.** Absorvida e arquivada 18/12 pela FERIADO-POR-POSTO. A porta propaga marca aos vínculos elegíveis. Sonda por dia `d` da competência: `N((ec.colaborador_id,d) for ec in vinculos_que_seguem_a_marca(hoje=d) if ec.pk in vinculos_divergentes_da_marca_do_posto(hoje=d)['pks'])`. Toca vínculo se corrigir cadastro, exige !. `BACKLOG.md:2844,2157; app/colaboradores/services/feriado_do_posto.py:208-242,367-371; CORTES.md:981,1094`.
- **2846.1 — guarda concorrente.** A antiga posição permanece no legado. Ato humano já confere sob trava. Nenhum caso dessa corrida [nao medido]. A O121 tem ! delimitado para o ato humano e três voltas. `app/ponto/portas/celula.py:744-781; CORTES.md:1225-1236`.
- **2846.2 — predicado repetido.** Ainda há leitores repetidos; a autoridade existente é `competencia_fechada_para_celula`. Divergência [nao medido]. Sonda 1/2: `N((c.colaborador_id,c.data) for c in CelulaDia.objects.all() if J(c.colaborador)[0]<=c.data<=J(c.colaborador)[1] and any(x<=c.data<=y for x,y,*_ in _competencias_exportadas(c.colaborador.empresa_id,c.colaborador_id)))`, mede exposição à guarda. Cruza O121 e registro de juízes. `app/folha/export.py:772-803; app/ponto/management/commands/gerar_celulas.py:137-190; CORTES.md:1230`.
- **2846.3 — empresa antiga.** A guarda relê empresa, agrupamento anterior conserva risco. Sonda de divergência atual: `N((p.colaborador_id,p.data) for p in DiaPago.objects.filter(mes=m,ano=a,tipo='dia',versao='motor') if competencia_do_fato(p.colaborador,p.data)!=(m,a))`. Causa histórica [nao verificado]. `app/ponto/portas/celula.py:670-674,1629-1640; app/ponto/services/fechamento.py:2015-2021; app/ponto/models.py:319-329`.
- **2846.4 — ausência de vários dias.** Continua usando o dia inicial da carta. Faltam caso e regra de intervalo. Sonda: `N((u.colaborador_id,u.data) for u in Ausencia.objects.filter(tipo='troca_de_plantao',data_fim__gt=F('data')) if J(u.colaborador)[0]<=u.data<=J(u.colaborador)[1])`. `app/ponto/portas/celula.py:871-876,951-966; app/ponto/models.py:757-762`.
- **2846.5/6/9 — leis, rollback, seletor.** L-052/L-113 ainda omitem editar_dia. Marcação e troca estão no atomic, rabo adiado. Prova da marca específica [nao verificado]. Seletor já lê ações distintas do banco. Sonda de atos: `N((c.colaborador_id,c.data) for c in CelulaDia.objects.filter(pk__in=LogAuditoria.objects.filter(acao='editar_dia',modelo='CelulaDia').values('objeto_id')) if J(c.colaborador)[0]<=c.data<=J(c.colaborador)[1])`. Dano documental/teste [nao medido]. `LEIS.md:95,160; app/ponto/portas/celula.py:826-864,927-977; app/core/views.py:754-759; app/core/models.py:349-370`.
- **2846.7 — reversão.** Ainda não marca órfãs; a fila lê o juiz da reescrita. Três reversões/7.549 regenerações em 17/12, sem dano dessa classe demonstrado. Sonda: `fila_de_orfas()` fornece `colaborador_id,data_turno`; aplicar J e N, separar ausência da chave `orfa_regeneracao` no `ChamadoColaborador.contexto_json`. `app/ponto/portas/celula.py:1589-1622; app/escala/services/regeneracao.py:158-195; BACKLOG.md:1144`.
- **2846.8 — renovar contexto.** Continua sem trava própria. Sonda da exposição: `DisputaSupervisao.objects.filter(contexto__has_key='ultimo_alerta_diario')`, N pelo colaborador e data ISO do último alerta, dentro de J. Perda/duplicação passada [nao medido]. `app/chamados/models.py:1987-2005,2627-2641; app/chamados/management/commands/alertar_disputas_pendentes.py:48`.
- **2846.10 — folga trabalhada.** Continua fora dos status da decisão. A dona encerrou em 24/12 após uma volta, 13 pessoas/18 dias ao DP. Sonda: `N((c.pk,d['data']) for c in Colaborador.objects.all() for d in contexto_calendario(c,{'modo':'competencia','mes':str(m),'ano':str(a)},agora=timezone.now())['dias'] if d['status']=='folga_trabalhada')`. Cruza aparência de colaboradores. `app/colaboradores/services/calendario.py:98-109,404-429; BACKLOG.md:1170`.
- **2847 — permuta e desfazer.** No ar em 24/12. Clique real col99/60, 23 e 26/12, [nao verificado]. Fixture: 23/12, 06:55, 11:02, 12:02, 18:57; quatro cartas, duas fotos, FT e HE100 zeradas após troca. Descanso de 10h59 recusa, 11h aceita. Sonda: `N((c.colaborador_id,c.data) for c in CartaPermuta.objects.filter(status='aprovada') if J(c.colaborador)[0]<=c.data<=J(c.colaborador)[1] and permuta_viva_do_dia(c.colaborador_id,c.data))`. `app/ponto/tests/test_o10d_troca_na_tela.py:178-225,265-283; app/ponto/models.py:930-957; app/ponto/portas/celula.py:1247-1487; CORTES.md:1920-1932`.
- **2847 — saldo fatia 3.** F2, nome ausente na carta, ainda visível no template. F3/F4/F11/F12, textos; F5/F6/F13, conexões/travas; foto da carta: detalhes individuais [nao verificado]. Medida por classe [nao medido], usar a sonda das permutas como universo. O corte de 24/12 autorizou duas voltas da fatia 2, exceções até 26/12 18:58, sem motor, migration ou API do app. **Autoriza a fatia 3 após medir seus itens?** `app/templates/ponto/partials/_troca_de_plantao.html:39-44; BACKLOG.md:2846; CORTES.md:1920-1932`.
- **2848 — férias concorrentes.** Fechada 24/12. Ordem comum das travas comprovada nos testes de duas conexões: férias antes, recusa com zero cartas; troca antes, férias seguem depois. Sonda de exposição: pares da permuta viva com `ausencia_cobre(c.colaborador,c.data,para='folha')` de tipo `ferias`. Corrida histórica [nao verificado]. `app/ponto/services/ausencia.py:1641-1668; app/ponto/portas/celula.py:1086-1097; app/ponto/tests/test_o10d_troca_duas_conexoes.py:146-159; CORTES.md:1929`.

### Fecho — decisão por item

| Linha anexo | Item | Saída | Motivo | Prova |
|---:|---|---|---|---|
| 2804 | RC2 | JA FAZ | Alarme distinto de cron quebrado | `app/core/services/crons_quebrados.py:46` |
| 2805 | ORM | FECHAR | Prova parcial existente, dano ausente de medida | `app/ponto/tests/test_varredura_cluster_evento.py:65` |
| 2806 | Dono | FECHAR | Rótulo incorreto sem dano medido | `app/ponto/services/cluster_espurio.py:150` |
| 2809 | Corrida | FECHAR | Guarda existe, ocorrência sem prova | `app/ponto/services/cluster_espurio.py:273` |
| 2815 | Substring | FECHAR | Fragilidade exclusiva da prova | `app/chamados/tests/test_selo_emissor_fio_mudo.py:272` |
| 2825 | Estado | JA FAZ | Derivado pela autoridade existente | `BACKLOG.md:2824` |
| 2828 | A | FECHAR | Universo histórico sem defeito identificado | `BACKLOG.md:2827` |
| 2828 | B | LISTA AO DP | Retenção de batida em ausência | `RELATO-ARQUIVO.md:47594` |
| 2828 | C | JA FAZ | Fio já mostra pergunta viva | `app/chamados/services/fio.py:411` |
| 2828 | D | FECHAR | Causas históricas sem prova atual | `BACKLOG.md:2827` |
| 2828 | E | LISTA AO DP | Precedência decidida, conferência do dado | `BACKLOG.md:815` |
| 2837 | Emissão | FECHAR | Mãe fechada, descarte danoso sem prova | `BACKLOG.md:2329` |
| 2839 | HTTP 400 | JA FAZ | Recusa mantida com aviso | `app/static/pwa.js:182` |
| 2839 | HTTP 5xx | ESPERA PALAVRA | Saldo registrado, sem construção autorizada | `BACKLOG.md:2839` |
| 2839 | Conta | ESPERA PALAVRA | Ronald guardou expressamente | `PROMPTS.md:4668` |
| 2843 | A/B | JA FAZ | Porta única existente | `app/ponto/portas/celula.py:696` |
| 2843 | C | LISTA AO DP | Complementar substituto dos casos SOLO | `PROMPTS.md:1907` |
| 2843 | Convocação | LISTA AO DP | Dois afetados na competência 12 | `BACKLOG.md:2234` |
| 2844 | Geradas | FECHAR | Registro arquivado | `BACKLOG.md:2843` |
| 2845 | Chave | FECHAR | Absorvida pela FERIADO-POR-POSTO | `BACKLOG.md:2844` |
| 2846 | 1 | FECHAR | Ato humano protegido, corrida sem medida | `app/ponto/portas/celula.py:763` |
| 2846 | 2 | FECHAR | Autoridade existente, divergência sem prova | `app/folha/export.py:772` |
| 2846 | 3 | FECHAR | Agrupamento residual sem dano medido | `app/ponto/portas/celula.py:1629` |
| 2846 | 4 | FECHAR | Sem caso de intervalo demonstrado | `app/ponto/portas/celula.py:956` |
| 2846 | 5 | FECHAR | Referência documental incompleta | `LEIS.md:95` |
| 2846 | 6 | JA FAZ | Marca e troca no atomic | `app/ponto/portas/celula.py:826` |
| 2846 | 7 | FECHAR | Fila existente identifica órfãs | `app/escala/services/regeneracao.py:177` |
| 2846 | 8 | FECHAR | Perda de contexto sem prova | `app/chamados/models.py:2627` |
| 2846 | 9 | JA FAZ | Seletor lê ações gravadas | `app/core/views.py:754` |
| 2846 | 10 | LISTA AO DP | Obra dona encerrou pelo teto | `BACKLOG.md:1170` |
| 2847 | Ida/desfazer | JA FAZ | Porta e tela pousadas | `CORTES.md:1920` |
| 2847 | F2 | ESPERA PALAVRA | Nome da contraparte na gaveta | `BACKLOG.md:2846` |
| 2847 | F3/F4/F11/F12 | ESPERA PALAVRA | Textos reservados à fatia 3 | `BACKLOG.md:2846` |
| 2847 | F5/F6/F13 | ESPERA PALAVRA | Provas e travas reservadas | `BACKLOG.md:2846` |
| 2847 | Foto | ESPERA PALAVRA | Saldo da mesma gaveta | `BACKLOG.md:2846` |
| 2848 | Férias | FECHAR | Trava e testes existentes | `app/ponto/tests/test_o10d_troca_duas_conexoes.py:146` |

**Nenhuma obra independente abre.** Restam as decisões do Ronald e as listas já previstas. Nenhum pedido de construtor cabe nesta entrada, pela medida disponível e pelos cortes vigentes. `CLAUDE.md:255-283; BACKLOG.md:2839,2846`.

## 01/01 21:15 · sessao bf952220e727 · O280 · construtor · origem=Code

RESUMO: achado | proximo: sessão conferir RED, mutantes e D-12 | onde: app/ponto/calculador/ajustes_semanais.py:119

## Entrega

Aplicado integralmente o x_4. Os seis hashes de arquivo resultantes coincidem com os identificadores do patch fornecido. HEAD permanece em `31d15ffa114f84235bd050e89ce1f7c9eb7b171d`.

Contagem obtida por `git diff --numstat HEAD`.

| Arquivo | Linhas acrescentadas |
|---|---:|
| ajustes_semanais.py | 63 |
| cadastro.py | 4 |
| diff_calculador.py | 8 |
| **Produto** | **75/75** |
| test_v3_ajustes_semanais.py | 61 |
| test_v3_cadastro_por_dia.py | 3 |
| test_s5b_porta_unica.py | 2 |
| **Teste** | **66/66** | [nao verificado]

`git diff --check HEAD` limpo. Sintaxe dos seis arquivos conferida por AST. Funções novas de teste com 15, 10 e 9 linhas (`test_v3_ajustes_semanais.py:199,214,224`). [nao verificado]

Suíte, execução dos RED e placar dos 28 mutantes [nao verificado]. [nao verificado]

## Conferência das decisões

| Decisão | Leitura |
|---|---|
| D-1 | Cumpre. Nove campos, resposta por semana, competência e ordem herdadas. `ajustes_semanais.py:16,129,161` |
| D-2 | Cumpre. Cadastro do domingo seleciona a conta. Ausência de parâmetro produz dúvida com causa. `ajustes_semanais.py:137,140,145` |
| D-3 | Cumpre. Divisor seis para dois repousos. `ajustes_semanais.py:149,155` |
| D-4 | Cura o bloqueio anterior. Folga reconhecida no feriado permanece repouso. Edição ambígua produz `None`, com causa quando há extras. `cadastro.py:69`, `ajustes_semanais.py:152-155` |
| D-5 | Cumpre nos gabaritos simples. Cotas de folga e feriado excluídas. Composição das pendências tem os limites já destinados à fatia 11. `ajustes_semanais.py:116-144` |
| D-6 | Cumpre. Uma perda semanal por falta decidida, com reflexo zero. `ajustes_semanais.py:135-147` |
| D-7 | Cumpre. A dúvida conserva a base conhecida. Falta decidida tem precedência. `ajustes_semanais.py:141-147` |
| D-8 | Cumpre a exclusão. Ciclo misto tem causa própria. Mistura de SDF com escala semanal permanece com causa genérica. `ajustes_semanais.py:19-24,132-134` |
| D-9 | Cumpre nos gabaritos do horista conservado. `ajustes_semanais.py:156-160` |
| D-10 | Cumpre no gabarito de semana vazia. `test_v3_ajustes_semanais.py:210` |
| D-11 | Cumpre por leitura. Uma linha adicional por semana, identificada pelo ID. Porta incluída no selo. `diff_calculador.py:114-117`, `test_s5b_porta_unica.py:68,98` |
| D-12 | **Parcial.** A troca ainda contém comparações diretas de minutos. `ajustes_semanais.py:119,141,144` |

### Discordância com o x_4

D-12 continua parcialmente descumprida nos trechos literais abaixo.

- `if espera and n.nao_decide.keys()` — teste direto de minuto, em `ajustes_semanais.py:119`. [nao verificado]
- `max(0,(s.autorizada or 0)-propria)` — comparação de saldo com zero, em `ajustes_semanais.py:141`.
- `max(0,(s.autorizada or 0)+(s.pendente or 0)-propria-semanal,espera-semanal)` — comparação de saldos com zero, em `ajustes_semanais.py:144`.

A regra de `sobra` está em `pontualidade.py:73`. A troca foi preservada literalmente, conforme solicitado.

## RED-CERTO

Os motivos abaixo foram conferidos estaticamente. A sessão precisa certificar o vermelho e a morte dos mutantes.

**Vermelho na BASE**

- Os três RED semanais encontram primeiro a ausência do campo `repouso` exigido na preparação do cenário (`test_v3_ajustes_semanais.py:47`). A ausência da resposta semanal também impede `confere` de receber sua única resposta (`:195-197`).
- O teste cadastral encontra a ausência de `a.repouso` (`test_v3_cadastro_por_dia.py:122`). [nao verificado]
- O selo da porta encontra a ausência da chamada esperada no comando (`test_s5b_porta_unica.py:68,85`).
- O teste de apelidos por AST é estrutural e pode passar isoladamente na BASE, pois constrói sua própria expressão sintética (`test_s5b_porta_unica.py:98-100`). [nao verificado]

**Mutantes das regras**

| Caso | Gabarito | Mutante a plantar |
|---|---|---|
| Origem, norma nova | 120/6 = 20 | Trocar divisor 6 por 5. `ajustes_semanais.py:149` |
| Origem, conta antiga | 120×2/5 = 48 | Fixar divisor em 6. `ajustes_semanais.py:153` |
| Feriado editado | Reflexo nulo, causa escrita | Substituir `None` por `False` no ramo da edição. `cadastro.py:69` |
| Falta e suspensão | Perdido, reflexo zero | Retirar a condição `True in faltas.values()`. `ajustes_semanais.py:146` |
| Falta junto de turno aberto | Perdido | Dar precedência à dúvida. `ajustes_semanais.py:146` |
| Abono | Conservado | Incluir dia abonado no divisor. `ajustes_semanais.py:151` |
| Sumiço e turno aberto | Base conhecida, reflexo nulo | Retirar `None in faltas.values()` da dúvida. `ajustes_semanais.py:145` |
| Atraso e folga trabalhada | Conservado, base 120 | Incluir cota de folga na base. `ajustes_semanais.py:118` |
| F12 | 150/5×2 = 60 | Retirar o filtro de origem da cota. `ajustes_semanais.py:118` |
| Extra diária e semanal | 180/6 = 30 | Trocar `base = decidida+semanal` por `base = decidida`. `ajustes_semanais.py:142` |
| Extra pendente | Base zero, pendência 20 | Somar espera à base. `ajustes_semanais.py:142` |
| SDF e 12x36 | Campos nulos, causa própria | Retirar a exclusão de `_fora_da_semana`. `ajustes_semanais.py:132` |
| Horista | 400 e 420 | Trocar a conta por `s.trabalho/6`. `ajustes_semanais.py:158` |
| Ordem dos dias | Resposta idêntica | Formar as faltas pela ordem de inserção de `lavrados`. `ajustes_semanais.py:135` |
| Porta única | Chamada exclusiva do DIFF | Retirar a chamada do comando. `diff_calculador.py:116` |

B13–B15 exercitam as respectivas regras usando 120 minutos conhecidos. Os gabaritos literais com 60 minutos de B14 e B15 não constam desta troca (`test_v3_ajustes_semanais.py:205-211`).

## Casos ainda sem prova específica

Mutantes adicionais sugeridos, sem alteração do x_4.

| Caso | Trecho literal → mutação |
|---|---|
| Mudança de repousos durante a semana | `cs[-1]` → `cs[0]`. `ajustes_semanais.py:137` |
| Ordem de várias semanas | `for s in semanas:` → `for s in reversed(semanas):`. `ajustes_semanais.py:129` |
| Competência de várias semanas | `*s[:3]` → `*s[:2],(1,2027)`. `ajustes_semanais.py:161` |
| Entrega efetiva da lavratura | `descanso_e_reflexo(semanas,cadastro,noturno,lavrados)` → `descanso_e_reflexo(semanas,cadastro,noturno,{})`. O teste recompõe os fatos em `test_v3_ajustes_semanais.py:51-52`. | [nao verificado]
| Feriado editado sem extra | `if None in vezes and sobra(max(base,espera)):` → `if None in vezes:`. `ajustes_semanais.py:154` |
| Perda na fórmula antiga | `if True in faltas.values()` → `if True in faltas.values() and repousos == 2`. `ajustes_semanais.py:146` |
| Desligamento, férias e afastamento | Retirar `d in lavrados` do filtro de repousos. `ajustes_semanais.py:152`. Cobertura específica desses cenários [nao verificado]. |

Permanece também a dúvida sobre o valor publicado para horista com descanso perdido, pois `horista` recebe `None` e sua conta só ocorre quando o descanso é conservado (`ajustes_semanais.py:147-158`). [nao verificado]

## Limites

- **Except novos:** 0.
- **Fallback de erro novo:** 0. Há valores substitutivos aritméticos explícitos em `ajustes_semanais.py:118,141,144,153`.
- Os problemas de composição das extras destinados à fatia 11 permanecem conforme o brief (`ajustes_semanais.py:118-144`).
- Certificação final pelo Code e pelo opus [nao verificado].

**PERGUNTAS DE LEI: 0**

## 01/01 21:13 · sessao a464893ca0f2 · - · - · origem=Ronald (tmux)

O10-B-FILA, anexo 2846, corresponde a `app/docs/BACKLOG.md:2845`.

| Item | Saída | Prova |
|---|---|---|
| Guarda antes do atomic | FECHAR | Legado vulnerável; ato humano já confere sob trava. `app/ponto/portas/celula.py:744-781` |
| Predicado exportada repetido | FECHAR | Autoridade única existente; divergência não demonstrada. `app/folha/export.py:772-803` |
| Empresa da instância | FECHAR | Recálculo serializado relê empresa; agrupamento anterior conserva risco. `app/ponto/portas/celula.py:1629-1640` |
| Carta com data_fim | FECHAR | Usa data inicial; regra de intervalo [nao verificado]. `app/ponto/portas/celula.py:956-966` |
| L-052/L-113 | FECHAR | Referência documental incompleta, sem dano demonstrado. `app/docs/LEIS.md:95,160` |
| Concorrência e rollback | JA FAZ | Atomic, marca e rabo adiado; teste específico da marca [nao verificado]. `app/ponto/portas/celula.py:826-864,927-977` |
| Reversão sem marcar órfãs | FECHAR | Juiz e fila enxergam reescrita; dano [nao verificado]. `app/escala/services/regeneracao.py:177-195` |
| Renovar contexto sem lock | FECHAR | Risco permanece; perda em produção [nao verificado]. `app/chamados/models.py:2627-2641` |
| Seletor de ações | JA FAZ | Usa valores efetivamente gravados. `app/core/views.py:754-759` |
| Folga trabalhada | LISTA AO DP | 18 dias, 13 pessoas, encerrada em 24/12 após uma volta. `app/docs/BACKLOG.md:1170` |

Sondas encaminhadas ao agente principal. Nenhuma obra independente demonstrada. A O121 disciplina atos humanos, com teto de três voltas e autorização individual delimitada, `app/docs/CORTES.md:1225-1236`. Para permuta, a recusa em competência lavrada permanece expressa, `app/docs/CORTES.md:1925,1932`.

## 01/01 21:12 · sessao 78f30c55468e · - · - · origem=Ronald (tmux)

- 2843 C — **LISTA AO DP**. Os 16 lançamentos SOLO exigem o substituto informado pelo admin; nenhuma escrita automática. A porta existe e a tela de convocação também. `app/docs/PROMPTS.md:1907`, `app/ponto/views.py:3778`.
- 2843 convocação — **LISTA AO DP**. O juiz ainda pode suprimir um feriado convocado. Medida de 19/12: competência 11, 8 pessoas/13 dias; competência 12, 2/2. `app/ponto/precedencia.py:444-445`, `app/docs/BACKLOG.md:2234`. O posto fechado também conserva veto. `app/ponto/management/commands/detectar_ausencias.py:623-637`.
- 2844 — **FECHAR**. Registro arquivado, 19 dias gerados na competência 09, nenhum erro demonstrado para essa classe. `app/docs/BACKLOG.md:2843`.
- 2845 — **FECHAR**. Absorvida pela FERIADO-POR-POSTO. A porta propaga a marca aos vínculos pertinentes. `app/docs/BACKLOG.md:2844`, `app/colaboradores/services/feriado_do_posto.py:208-242,367-371`.
- 2847 — **JA FAZ** para ida e desfazer. **ESPERA PALAVRA** para o saldo da fatia 3. O aval da fatia 2 limitou a duas voltas e proibiu motor, migration e API do app. `app/docs/CORTES.md:1920-1932`. Pergunta: Autoriza a fatia 3 da O10-D?
- 2848 — **FECHAR**. A materialização de férias usa a mesma ordem de travas da permuta. Dois testes em conexões distintas registram os resultados esperados. `app/ponto/services/ausencia.py:1650`, `app/ponto/portas/celula.py:1086-1097`, `app/ponto/tests/test_o10d_troca_duas_conexoes.py:146-159`.

Consultas propostas e referências complementares enviadas ao agente principal. Nenhuma nova obra abre por estes itens. `CLAUDE.md:263-283`.

## 01/01 21:12 · sessao afffe512698f · PILULA-UMA-MEDIDA · leitura · origem=Code

RESUMO: mesma classe, foco ainda falha | proximo: B, separar o foco e subir cor e nome | onde: CLAUDE.md:167-168

**1. Mesma classe? SIM.**

- Primeira leitura: “Fechar diretamente a gaveta do posto pelo X [...] perde o foco”. `x_1_primeira_leitura.md:7`.
- Segunda leitura: “O ouvinte do posto não devolve o foco e o genérico ainda não tem painel para devolvê-lo”. `x_2_segunda_leitura.md:5`.
- A contagem caiu de três bloqueios para um, mas a classe permaneceu. Dispara o laço. `CLAUDE.md:222-226`.

**2. Antes e depois**

A cópia veio sem metadados Git. `git show HEAD~1` falhou. A base foi reconstituída pelo patch fornecido, cuja correspondência com HEAD~1 é [nao verificado].

- Antes, fechar diretamente o posto perdia o foco depois de usar um controle interno. O genérico só devolvia o foco quando encontrava uma ficha ou painel de ausência. `app/templates/core/_drawer_generico.html:107-112,215-218`.
- Antes, fechar a ficha ainda carregando também perdia o foco. O conteúdo anterior já tinha sido substituído por “Carregando...”. `app/templates/core/_drawer_generico.html:29,101-112`.
- Com a peça, o fechamento direto funciona. No fechamento da ficha ainda carregando, o contador chega a N+2 e nenhuma das duas rotinas devolve o foco. `app/templates/colaboradores/partials/_gaveta_posto_script.html:36,289`.
- Nos caminhos examinados, a peça melhora o fechamento direto e conserva o defeito anterior no fechamento antecipado da ficha. Outras regressões [nao verificado].

**3. Quanto afeta**

- Quem navega pelo teclado perde a posição na lista. Pode reencontrar o posto pela busca e pelo botão do nome. `app/templates/colaboradores/postos.html:44`, `app/templates/colaboradores/partials/_postos_tabela.html:17`.
- Impacto do foco sobre cálculo e gravação: zero pelo recorte do código. Quantidade de usuários atingidos [nao verificado]. `app/templates/colaboradores/partials/_gaveta_posto_script.html:28-32,269-275,289`.
- A cor tem impacto informado de 7 dias de 6 pessoas em janeiro e 78 dias de 47 pessoas em dezembro. `x_3_contrato.md:9`.
- Consulta proposta, sem executar: `awk '/ GET \/colaboradores\/postos\/[0-9]+\/painel\/ -> 200 /{n[$1]++} END{for(d in n) print d,n[d]}' /app/logs/access-{ui,core}.log*`
- Mede requisições por dia. Aberturas exatas são [nao verificado], pois a rota também atende atualizações internas. `app/gunicorn.conf.py:48-49,98`, `app/gunicorn.core.conf.py:90`, `app/templates/colaboradores/partials/_gaveta_posto_script.html:190`.

**4. DECIDIDO PELA LEI: B | contestável**

- A não cabe. O princípio bloqueia também bug provado no caminho da fatia, e T-5 promete o retorno do foco. A dispensa especial do aval refere-se à gaveta da Ausência. `CLAUDE.md:167-168`, `x_3_contrato.md:46`, `app/docs/CORTES.md:4935-4936`.
- Encerrada a volta, cabe reduzir o escopo. O impacto limitado do foco reforça a redução. `CLAUDE.md:250-253,277-281`.
- C é desnecessária porque as curas são separáveis. O aval manda preservar a parte independente e emitir aviso. `app/docs/CORTES.md:4938`.
- Restaurar as três alterações de foco em `app/templates/colaboradores/partials/_gaveta_posto_script.html:28-32,269-275,289`.
- Retirar as novas verificações de foco em `app/colaboradores/tests/test_gaveta_da_ficha.py:92-100`, preservando a conferência anterior da linha 91.
- A cor e os dez escapes de nome são independentes dessas alterações. `app/templates/colaboradores/partials/_calendario_grade.html:110`, `app/templates/ponto/espelho.html:206`, `app/templates/colaboradores/editar.html:234`, `app/colaboradores/tests/test_gaveta_da_ficha.py:105-116`.

**5. Prova que fica**

- Permanecem t1, t7 a t11 e t13. Saem t2 a t6 e t12, exclusivos da cura retirada. `x_6_placar.txt:8-21`.
- Os oito grupos `cura_*` são prova histórica aproveitável. O resultado na árvore reduzida é [nao verificado]. O aval exige nova prova, leitura e suíte nessa árvore. `app/docs/CORTES.md:4938`.

_3197 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
