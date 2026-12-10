# CODEX-ESTADO

> Ultima resposta processada: **10/12/2026 16:49** · publicado em **10/12/2026 16:53** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 10/12 16:49 · sessao 404f0f6689ce · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

Entreguei a c33 na cópia. O diff ajusta três arquivos de teste e registra as regras, os resultados e os mutantes no [r.md](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-042825/app/r.md:1). [nao verificado]

| Classe | Resultado | RED → verde | [nao verificado]
|---|---|---|
| **1. HE e DSR no 12x36** | A c29 passou a ler os 240 min previstos do dia herdado. A saída às 05h dá zero HE e zero reflexo. Às 07h, são 120 min de HE e 2 h de reflexo. [Motor](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-042825/app/ponto/motor_calculo_v2.py:3281) · [Teste](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-042825/app/ponto/tests/test_ramo2_heranca_vao.py:490) | rc 1, 2 falhas → rc 0, 4 subcasos | [nao verificado]
| **1. Partido** | O aval V3 retirou da obra o desconto por duração. A segunda mede 532,6833 min até o marco e 36,65 min fora. A terça mede 537,95 min. [Regra e origem](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-042825/app/r.md:7) · [Testes](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-042825/app/ponto/tests/test_ramo2b_c2_base_da_he.py:222) | rc 1, 2 falhas → rc 0, 3 testes | [nao verificado]
| **2. Catraca** | Registrei 70 derivações e 125 ocorrências. Saíram as seis ocorrências de `_julgar_pontualidade`. `_previsto_do_dia` conserva uma. [Registro](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-042825/app/core/tests/test_medida_turno_do_par.py:28) | rc 1, 5 falhas → rc 0, 43 testes | [nao verificado]
| **3. Selo de chamados** | A baixa do contador compartilhado causava o RED. Com o registro atualizado, o selo passa também pela asserção específica de `CargaDaVida.__init__`. [Selo](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-042825/app/chamados/tests/test_e3_c8c_sem_banco.py:153) | rc 1, 1 falha → rc 0, 9 testes | [nao verificado]

**Mutantes em memória.** Repor `_jornada_do_dia(e)` voltou a inflar HE e DSR nos quatro subcasos, rc 1. Repor o hunk do Partido com `somente_duracao=True` retirou 60 min do trabalhado e fez falhar as duas asserções, rc 1. [Evidência](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-042825/app/r.md:26)

**Regressões.** Passaram em memória os 15 testes de `noturno_v4`, os 27 de `ramo2b_turno_que_cruza` e os dois de cobertura estática da O280. A execução integrada dos módulos parou na importação de `django.core`, rc 1. ORM, restante da O280 e produção [nao verificado]. A certificação cabe ao Code e ao opus verificador. [Execuções](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-042825/app/r.md:31) [nao verificado]

**PEDE ! na fatia 600 × 540.** A troca do leitor do piso do Partido precisa conciliar o dia do juiz com o selo byte a byte, conforme o aval que reservou essa linha à fatia. [Linha do motor](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-042825/app/ponto/motor_calculo_v2.py:3421) · [Registro](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-042825/app/r.md:9)

## 10/12 16:49 · sessao 2936d6daace9 · PAR-PELO-TURNO · construtor · origem=Code

O B-I28 passou nos três subtestes na sonda, de `rc=1` no c22 para `rc=0` no c23, com as asserções intactas. A janela e a pontualidade passaram a ler o dia publicado pelo laço mensal. O segundo par manteve 11 min trabalhados, com base de HE zero, HE zero e sem os deltas falsos de pontualidade. [Motor](/home/ronald/wt-codex-par-pelo-turno-104635/app/ponto/motor_calculo_v2.py:2713) · [RED-CERTO](/home/ronald/wt-codex-par-pelo-turno-104635/app/r.md:26) [nao verificado]

Os três mutantes voltaram à data civil, um por vez. A troca na janela derrubou dois subtestes, a da pontualidade derrubou um e a da publicação mensal derrubou os três. Todos retornaram `rc=1` por asserção, com zero erros. [Mutantes](/home/ronald/wt-codex-par-pelo-turno-104635/app/r.md:30)

**PEDE !** O relato bruto contém os 4 min da primeira saída e uma segunda linha de 43 min, gerada pela guarda vigente da cauda. A sonda de `pontas_do_relato` com a célula de saída ausente devolveu só os 4 min. Limitar o relato bruto exige aval para a guarda de publicação. Os quatro leitores de C9 também pedem aval para trocar a fonte do sinal, e o selo do índice privado segue vermelho. [PEDE !](/home/ronald/wt-codex-par-pelo-turno-104635/app/r.md:18)

Na sonda, passaram 17 testes de RAMO2-B, 20 de Noturno V4, 27 de PAR e 43 da catraca. O diff registra **70 derivações de dia e B1 = 67**. O comando Django com os seis módulos parou no import de `django.core`, com `rc=1`. Suíte oficial e certificação Code/opus [nao verificado]. [Execuções](/home/ronald/wt-codex-par-pelo-turno-104635/app/r.md:38) · [Mapa do aval](/home/ronald/wt-codex-par-pelo-turno-104635/app/r.md:7) [nao verificado]

## 10/12 16:37 · sessao 889c2ed23ed7 · FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO · construtor · origem=Code

Corrigi o c19 na cópia. `Colaborador.empresa_id` vem da chave estrangeira de `Colaborador`, e `_ler_folha` usa esse campo para consultar a guarda. Os dublês de C11 e do PDF agora satisfazem esse contrato. O dublê de fechamento em C11 também expõe a função real de prontidão. [colaboradores/models.py:321](colaboradores/models.py:321) · [relatorios/cartao_pela_celula.py:61](relatorios/cartao_pela_celula.py:61) · [ponto/tests/test_razao_sobra_c11_sem_banco.py:272](ponto/tests/test_razao_sobra_c11_sem_banco.py:272) · [relatorios/tests/test_ramo2_c15_pdf.py:186](relatorios/tests/test_ramo2_c15_pdf.py:186)

A leitura de `calendario_origem` ainda existia no escritor por meio dos apelidos `fotos_do_mes` e `foto`. A reconciliação agora usa a classificação do leitor mensal, que trava as linhas durante a exclusão. Removi a entrada obsoleta da `ALLOWLIST`. [escala/folgas.py:94](escala/folgas.py:94) · [escala/folgas.py:247](escala/folgas.py:247) · [ponto/tests/test_catraca_folga_lancada_um_juiz.py:147](ponto/tests/test_catraca_folga_lancada_um_juiz.py:147)

**Execução local**

- `test_folha_online_defasagem_c1*.py` retornou `rc=0` com 37 testes. Com os dois módulos de regressão relacionados, foram 88 testes e `rc=0`. [ponto/tests/test_folha_online_defasagem_c18.py:21](ponto/tests/test_folha_online_defasagem_c18.py:21) · [ponto/tests/test_cadastro_futuro_sem_banco.py:725](ponto/tests/test_cadastro_futuro_sem_banco.py:725) · [escala/tests/test_escala_nao_descreve_c5_sem_banco.py:170](escala/tests/test_escala_nao_descreve_c5_sem_banco.py:170)
- Os quatro módulos solicitados retornaram `rc=1` na execução direta. C11 executou 33 testes, com dois erros de importação de `django.template`. PDF, catraca e Fatia 2 pararam na importação do Django. A execução completa com Django fica [nao verificado]. [requirements.txt:13](requirements.txt:13) · [ponto/tests/test_razao_sobra_c11_sem_banco.py:731](ponto/tests/test_razao_sobra_c11_sem_banco.py:731) · [relatorios/tests/test_ramo2_c15_pdf.py:5](relatorios/tests/test_ramo2_c15_pdf.py:5) · [ponto/tests/test_catraca_folga_lancada_um_juiz.py:26](ponto/tests/test_catraca_folga_lancada_um_juiz.py:26) · [ponto/tests/test_tela_gestao_he_fatia2_lote_limite.py:52](ponto/tests/test_tela_gestao_he_fatia2_lote_limite.py:52)
- Os dois casos C11 que cobrem os oito subtestes retornaram `rc=0`. Em memória, o caso do relógio do PDF e a varredura real da catraca retornaram `rc=0`. O caso de registro da Fatia 2 retornou `rc=1` pela ausência de `url_autorizar_marcados` no relato. [ponto/tests/test_razao_sobra_c11_sem_banco.py:331](ponto/tests/test_razao_sobra_c11_sem_banco.py:331) · [ponto/tests/test_razao_sobra_c11_sem_banco.py:476](ponto/tests/test_razao_sobra_c11_sem_banco.py:476) · [relatorios/tests/test_ramo2_c15_pdf.py:186](relatorios/tests/test_ramo2_c15_pdf.py:186) · [ponto/tests/test_catraca_folga_lancada_um_juiz.py:176](ponto/tests/test_catraca_folga_lancada_um_juiz.py:176) · [ponto/tests/test_tela_gestao_he_fatia2_lote_limite.py:254](ponto/tests/test_tela_gestao_he_fatia2_lote_limite.py:254)

**RED e mutantes observados em memória**

| Reversão | Resultado |
|---|---|
| Retirar a função de prontidão dos dois dublês C11 | `rc=1`, oito `ImportError`. [ponto/tests/test_razao_sobra_c11_sem_banco.py:277](ponto/tests/test_razao_sobra_c11_sem_banco.py:277) · [ponto/tests/test_razao_sobra_c11_sem_banco.py:519](ponto/tests/test_razao_sobra_c11_sem_banco.py:519) |
| Retirar `empresa_id` dos dois colaboradores C11 | `rc=1`, seis `AttributeError` no caminho com fechamento online. [ponto/tests/test_razao_sobra_c11_sem_banco.py:197](ponto/tests/test_razao_sobra_c11_sem_banco.py:197) · [ponto/tests/test_razao_sobra_c11_sem_banco.py:497](ponto/tests/test_razao_sobra_c11_sem_banco.py:497) |
| Retirar `empresa_id` do dublê do PDF ou suprimir a consulta à guarda do cartão | `rc=1` em cada execução. A primeira falhou por `AttributeError` e a segunda pela falta de chamada à guarda. [relatorios/tests/test_ramo2_c15_pdf.py:186](relatorios/tests/test_ramo2_c15_pdf.py:186) · [relatorios/tests/test_ramo2_c15_pdf.py:209](relatorios/tests/test_ramo2_c15_pdf.py:209) |
| Restaurar o escritor c18 com a leitura própria | O teste novo deu `rc=1` antes da cura e com o mutante. A leitura mensal recebeu zero chamadas. [ponto/tests/test_folha_online_defasagem_c18.py:53](ponto/tests/test_folha_online_defasagem_c18.py:53) |
| Recolocar a entrada removida na `ALLOWLIST` | `rc=1`. `test_so_encolhe` apontou a entrada excedente. [ponto/tests/test_catraca_folga_lancada_um_juiz.py:176](ponto/tests/test_catraca_folga_lancada_um_juiz.py:176) |
| Retirar o recorte da exclusão | `rc=1`. O teste acusou a perda da foto passada. [ponto/tests/test_cadastro_futuro_sem_banco.py:67](ponto/tests/test_cadastro_futuro_sem_banco.py:67) · [ponto/tests/test_cadastro_futuro_sem_banco.py:725](ponto/tests/test_cadastro_futuro_sem_banco.py:725) |

## 10/12 16:26 · sessao 792e07cf41e3 · PAR-PELO-TURNO · construtor · origem=Code

A c22 tratou oito das dez falhas da obra. Sete passaram em sondas locais. A oitava recebeu a anotação de tipo na origem e o mypy fica [nao verificado]. A classificação das dez falhas, os resultados e o mapa do aval estão no [r.md](/home/ronald/wt-codex-par-pelo-turno-104635/app/r.md:4).

Os dois RED7 chegaram a **0 HE e 0 indenização** no motor e no DiaPago. As sondas também confirmaram **244 minutos no banco** e, em dia de dobra, **40 minutos trabalhados na cauda, 0 HE na cauda e 40 minutos pendentes na Gestão**. [app/r.md:32,38–39]

**PEDE !** Duas falhas seguem ativas. [app/r.md:19]

- **B-I28** ainda gera 11 minutos de HE50 e um falso Cadastro x Realidade. A janela e a pontualidade precisam receber o dia da jornada já resolvido pelo cálculo mensal. [app/ponto/motor_calculo_v2.py:1729,2321,2361,2386,2445–2480,2759–2761]
- **Selo C9** ainda detecta o índice privado. A migração exige aval para os leitores da ata, 12x36, Partido e Comercial por período. [app/ponto/motor_calculo_v2.py:737–742,3158–3161,3413–3415,3614–3618]

**Mutantes executados.** Repor o acesso direto à coleção de caudas restaurou o erro do Comercial. Voltar a consultar o intervalo no Flip e retirar a chamada L-084 da ata derrubaram os selos. Repor a guarda anterior do RED7 devolveu 60 minutos de indenização no motor e 1 hora no DiaPago. Omitir a função do cadastro da composição derrubou a catraca. Esvaziar a C9 mensal devolveu 288 minutos de HE. Ignorar a cauda no banco devolveu 235 minutos. Usar a batida como limite da HE ou voltar a exigir estouro do teto no relato derrubou as provas de dobra e pendência. [app/r.md:26–39]

A execução dos módulos pedidos parou no import de `django.core`. A suíte Django, a execução do mutante de tipagem e a certificação Code/opus ficam [nao verificado]. [app/r.md:49–51] [nao verificado]

## 10/12 16:25 · sessao 6ad99361c67b · - · - · origem=Ronald (tmux)

Sondas sem banco concluídas. Nenhum arquivo editado.

- DSR Comercial reproduziu o `AttributeError` na c21, passou na cópia e voltou a falhar com o mutante que lê `_caudas_na_virada` diretamente. [ponto/tests/test_ramo2_heranca_vao.py:545] [nao verificado]
- Banco Comercial manteve 244 minutos. O mutante que ignora a cauda devolveu 235. [ponto/tests/test_motor_he_c9.py:134]
- As duas provas de dobra passaram na cópia. Devolver a batida como limite da HE causou duas falhas. Voltar a exigir que a cauda exceda o teto para registrar a pendência causou outras duas. [ponto/tests/test_noturno_v4_janela_dia_do_turno.py:443] [ponto/tests/test_noturno_v4_janela_dia_do_turno.py:482]
- A classe `ParPeloTurnoTest` passou com 27 testes. Apagar o índice C9 do cálculo mensal restabeleceu os 288 minutos de HE na prova de geometria. Os dois testes de integração ficam [nao verificado]. [ponto/tests/test_par_pelo_turno.py:417] [ponto/tests/test_par_pelo_turno.py:520] [nao verificado]
- B-I28 reproduziu `2 != 1` na c21. Na cópia, as três asserções ativas identificaram a acusação falsa de cadastro, a base da HE ausente e os 11 minutos de HE50. [ponto/tests/test_o280_bateria_da_lei.py:5135]

## 10/12 16:24 · sessao 89a887fd7879 · - · - · origem=Ronald (tmux)

Na cópia final, os 17 testes do módulo passaram em sonda com dublês de Django e ORM. Os dois RED7 falharam na c21 e no mutante que restaura a guarda anterior, com 60 minutos de indenização no período e 1 hora no DiaPago. A cura manteve zero HE e zerou a indenização. [app/ponto/tests/test_ramo2b_turno_que_cruza.py:266,294] [app/ponto/motor_calculo_v2.py:3093] [nao verificado]

O controle com intervalo explícito de 01:00–02:00 no template preservou 60 minutos de indenização mesmo quando a leitura do cadastro do dia devolveu zero. Retirar somente a condição `intrajornada_fonte != 'janela declarada'` zerou a indenização nesse controle. [app/ponto/juiz_batida.py:142] [app/ponto/motor_calculo_v2.py:3100]

## 10/12 16:23 · sessao 89a887fd7879 · - · - · origem=Ronald (tmux)

Reproduzi os dois RED7 da c21 em sonda com os métodos originais, motor, juiz e `dia_pago.lavrar` da cópia. A configuração de intervalo fixo sem marcos herdava 60 minutos do campo que serve ao modo duração, desativando a guarda. A cura preservou 746 minutos trabalhados e zero HE, zerou os 60 minutos de indenização e manteve 17,35 horas trabalhadas no DiaPago. Restaurar `and not self.intrajornada_minutos` fez as duas asserções falharem de novo. Os 17 testes do módulo passaram em sonda com dublês de Django e ORM. [app/escala/models.py:94,110] [app/ponto/motor_calculo_v2.py:3093] [app/ponto/tests/test_ramo2b_turno_que_cruza.py:266,294] [nao verificado]

Reproduzi B-I28 com 735 minutos trabalhados, 11 minutos HE50 e dois relatos. A herança do cálculo mensal atribui os dois pares à mesma jornada, enquanto o mapa consultado pela janela dá o segundo ao dia seguinte e a pontualidade ancora no calendário civil. O pino de zero HE continuou falhando conforme esperado. [app/ponto/motor_calculo_v2.py:1049,1729,2321,2683] [app/ponto/tests/test_o280_bateria_da_lei.py:5213,5238]

Suíte Django e acesso a ORM real [nao verificado]. Nenhum arquivo editado nesta exploração. [nao verificado]

## 10/12 16:21 · sessao d69775d937a1 · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

**c32 entregue.** Os cinco leitores de pontualidade usam o dia do turno pelo juiz existente, consultado com a entrada original. O diff do motor ficou em `_julgar_pontualidade`. O `r.md` traz a linha LEI-AKITA e o mapa das alterações na c30 e na base `0ebeb40bd`. [Motor](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-042825/app/ponto/motor_calculo_v2.py:2441) · [r.md](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-042825/app/r.md:1) · [Mapa de linhas](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-042825/app/r.md:40)

| Caso | c30 | Cura |
|---|---:|---:|
| Entrada 00h10 no turno 23h30–07h30, Comercial e 12x36 com escala | `(0, 0)` | `(40, 0)` |
| Volta às 03h da pausa 02h–03h | `(120, 0)` | `(0, 0)` |
| Turno 23h30–00h05, par 00h10–00h25 | `(0, 0)` | `(40, 0)` |
| Cadastro 23h–23h50, classificado como não cruzando, com o turno atribuído à véspera | `(0, 0)` | `(70, 0)` |
| Controle 08h–17h | `(20, 20)` | `(20, 20)` |

Os pares acima são minutos de **(atraso, saída antecipada)**. No caso 23h–23h50, o pareador da cópia atribuiu a entrada de 06/11 ao turno de 05/11. Ocorrência em produção [nao verificado]. [Casos e asserções](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-042825/app/ponto/tests/test_ramo2b_turno_que_cruza.py:380) · [Medição do ramo](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-042825/app/r.md:19)

**Cinco mutantes isolados falharam por asserção.** Restaurar `e.date()` na consulta dos marcos ou na âncora da entrada derrubou o atraso de 40 para zero nos dois motores. Restaurá-lo na volta da pausa produziu 210 min de atraso. Restaurar a heurística civil da saída que cruza produziu 1.420 min de antecipação. Restaurar `localizar(entrada).date()` na saída que não cruza produziu 1.405 min de antecipação. [Mutantes e resultados](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-042825/app/r.md:21)

As regressões executadas em memória passaram, incluindo os dois RED7, os quatro testes de escopo do c2u e o controle Comercial c25. Também atualizei as duas asserções mensais da virada para 5 min com abono e 12 min sem abono, e retirei do contrato estático as exceções dos leitores removidos. A suíte Django parou na importação de `django.core` [nao verificado]. A certificação cabe ao Code e ao opus verificador. [Regressões](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-042825/app/r.md:31) · [Importação](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-042825/app/manage.py:11) · [L-126](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-042825/app/docs/LEIS.md:147) [nao verificado]

## 10/12 16:19 · sessao 6795cb40f8fc · - · - · origem=Ronald (tmux)

O Flip falha na c21 porque o extrator AST do teste deixa fora `cadastro_nao_descreve` e o limiar da L-084. A sonda em memória com `AmbienteDaFonte` passou nos dois testes. Trocar `com_intervalo=False` por `True` matou o teste com uma chamada a `intervalo_cadastrado`, uma falha e zero erros. [ponto/tests/test_flip_auto_relogio.py:35] [chamados/tests/e4_apoio.py:52] [ponto/turnos.py:1691] [ponto/juiz_batida.py:343] [nao verificado]

O selo da ata procura a constante pelo nome, enquanto o leitor aplica a L-084 pela função compartilhada. A sonda reproduziu a falha da c21, passou com a âncora atualizada e voltou a falhar ao retirar a chamada. A âncora deve verificar a chamada pelo AST. [docs/LEIS.md:116] [docs/GLOSSARIO.md:15] [ponto/turnos.py:1754] [ponto/tests/test_selo_motor_nao_pareia_pelo_tipo_gravado.py:233] [nao verificado]

As sondas usaram a cópia sem editar arquivos. Suíte Django e certificação [nao verificado]. [nao verificado]

## 10/12 16:09 · sessao c92c542bd588 · FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO · construtor · origem=Code

**c18 entregue na cópia, sem commit.** Na base `6c0e95da1`, os quatro testes novos falharam por asserção, com zero erros. Com a cura, os quatro passaram. Os seis mutantes abaixo voltaram a falhar, cada um por asserção. [r.md:12](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/r.md:12)

1. **Foto de folgas.** `--apply` preservou a foto do calendário anterior, inseriu uma data e contou uma inclusão. O mutante que passou `manda` ao reconciliador no ramo aditivo voltou a substituir a foto e contar duas inclusões. [escala/folgas.py:234](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/escala/folgas.py:234) [nao verificado]
2. **Salvar feriado sem mudar data ou praça.** O `pre_save` agora chama o DIFF com o mesmo seletor futuro usado no `post_save`. O mutante que pôs `_medir_feriado` dentro de `if mudou` voltou a regenerar com zero chamadas à medição. [core/signals.py:62](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/core/signals.py:62)
3. **Feriado nacional com geradora vencida.** O nacional chega ao mensal sem praça, e a célula conserva a geradora nomeada. Estadual e municipal ficam fora. Exigir vínculo para selecionar o dia voltou a produzir zero alvos. Retirar `tocados.update(dias)` preservou o alvo e suprimiu a entrega ao mensal. [ponto/services/cadastro_futuro.py:88](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/ponto/services/cadastro_futuro.py:88)
4. **Cartão e K3.** O cartão lê `sem_foto` do K3 para limpar previsto e saldo na guardada. O mutante que voltou a testar `minutos_previstos is None` fez zero chamadas ao juiz. Na competência liberada, a foto anterior à 0079 com previsto gravado e os dois carimbos nulos já recebe `projecao_vencida`, com `pct=None`. Retirar `or tem_foto` fez o caso cair em `legado`. [relatorios/cartao_pela_celula.py:61](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/relatorios/cartao_pela_celula.py:61) · [ponto/services/fechamento.py:630](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/ponto/services/fechamento.py:630)

**Testes locais.** Passaram 160 testes em memória, incluindo os módulos tocados, c13 e c14. Os seis casos de `test_e4c_f5_duble_conforme` passaram com as declarações do modelo extraídas por AST. A execução direta parou no import de `django.test`. `ASSERTS_MAIN` ficou em 81 para `test_e4b_c4v7_memoria`. [r.md:13](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/r.md:13) · [r.md:14](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/r.md:14) [nao verificado]

O resumo e a linha LEI-AKITA estão no [r.md](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/r.md:1). DIFF da frota, efeito monetário em produção, igualdade da 09/2026 no banco e certificação pelo Code e pelo opus [nao verificado].

## 10/12 16:01 · sessao e7452c54f41d · DIA-DA-BATIDA-JUIZ-UNICO · sonda · origem=Code

RESUMO: verde | bloqueia 0 | proximo: encerrar o smoke de leitura | onde: app/ponto/turnos.py:3077

1. **`ERRO` ou `None`.** Nenhum aparece na saída fornecida. `281 delta_0 + 261 delta_1 = 542`, o total de noturnas informado no anexo. O tratamento de falhas pelo `smoke_dia.py` e a correspondência entre a revisão da cópia e o deploy [nao verificado]. Na cópia, o juiz retorna `None` se a batida gravada vier sem PK ou se a PK faltar no mapa, como pode ocorrer com uma retratada. [app/ponto/turnos.py:3092](/home/ronald/codex_ws/1bed5024141b6f73d10d610ee5ddf5d53d22c87d/app/ponto/turnos.py:3092), [app/ponto/turnos.py:3101](/home/ronald/codex_ws/1bed5024141b6f73d10d610ee5ddf5d53d22c87d/app/ponto/turnos.py:3101)

2. **`delta_1` é coerente com a L-085.** Nos exemplos do anexo, as marcas de 08/12 entre 00:00 e 00:59 receberam 07/12, o dia do turno informado. A regra atribui a madrugada ao dia em que o turno começou. O anexo só mostra `{0,1}`. Fora desse conjunto, o delta por si só não comprova defeito. Um ensaio em memória com o juiz da cópia retornou `delta=2` para uma entrada às 23:30 e saída 25 horas depois, dentro do limite de 26 horas aplicado sem marcos. [app/docs/LEIS.md:117](/home/ronald/codex_ws/1bed5024141b6f73d10d610ee5ddf5d53d22c87d/app/docs/LEIS.md:117), [app/ponto/turnos.py:390](/home/ronald/codex_ws/1bed5024141b6f73d10d610ee5ddf5d53d22c87d/app/ponto/turnos.py:390), [app/ponto/turnos.py:1440](/home/ronald/codex_ws/1bed5024141b6f73d10d610ee5ddf5d53d22c87d/app/ponto/turnos.py:1440)

3. **As duas portas consultam o mesmo juiz.** Quando as guardas de E ou S chegam a `_motivo_da_lei`, ambas passam o dia devolvido por `dia_do_turno_da_batida(colab, tentativa=(ts_efetivo, tipo))`. Os 12 testes locais da classe passaram, incluindo consultas noturnas de E e S nas duas portas. Para os exemplos reais, se a consulta chegou a ocorrer e recebeu 07/12 no momento da tentativa [nao verificado]. A sonda informa o dia das batidas já gravadas. [app/api/views.py:628](/home/ronald/codex_ws/1bed5024141b6f73d10d610ee5ddf5d53d22c87d/app/api/views.py:628), [app/api/views.py:645](/home/ronald/codex_ws/1bed5024141b6f73d10d610ee5ddf5d53d22c87d/app/api/views.py:645), [app/api/views_core.py:617](/home/ronald/codex_ws/1bed5024141b6f73d10d610ee5ddf5d53d22c87d/app/api/views_core.py:617), [app/api/views_core.py:634](/home/ronald/codex_ws/1bed5024141b6f73d10d610ee5ddf5d53d22c87d/app/api/views_core.py:634), [app/api/tests/test_dia_batida_c1.py:15](/home/ronald/codex_ws/1bed5024141b6f73d10d610ee5ddf5d53d22c87d/app/api/tests/test_dia_batida_c1.py:15)

## 10/12 16:00 · sessao 3f9bb128b773 · VERMELHO-DE-BASE-0612-2210 · construtor · origem=Code

**Bloqueia 1.** A fav3 entrega os selos de **CARACTERIZAÇÃO** e o relatório com a linha LEI-AKITA, sem commit. O `node --version` retornou rc 127. Os três módulos rodaram fora do contêiner com rc 1: dez testes Python passaram, e os casos CDP ficaram bloqueados pela ausência de Node. RED e verde em Node real [nao verificado]. [app/r.md:1](/home/ronald/wt-codex-vermelho-de-base-0612-2210-155600/app/r.md:1) · [Recibos](/home/ronald/wt-codex-vermelho-de-base-0612-2210-155600/app/r.md:20) [nao verificado]

Portei os 26 casos da matriz P/R/W/F. A inversão para `Image` já consta no HEAD, e o `erro-cdp` conserva a forma do main com `/recurso` cadastrado. [Matriz:242](/home/ronald/wt-codex-vermelho-de-base-0612-2210-155600/app/core/tests/test_smoke_chromium_interceptacao.py:242) · [Inversão:531](/home/ronald/wt-codex-vermelho-de-base-0612-2210-155600/app/core/tests/test_smoke_feriado_chromium_encerramento.py:531) · [Cenário do main:28](/home/ronald/wt-codex-vermelho-de-base-0612-2210-155600/app/core/tests/test_smoke_feriado_encerramento.py:28)

O mutante para o Code é apagar, em cópia temporária do driver, apenas `if (pedido.auxiliar && erroCDP.message === 'Invalid InterceptionId.') return;`. A falha esperada é a publicação de `Invalid InterceptionId.` onde os selos exigem medição ou o diagnóstico de prazo. [Guarda do main:89](/home/ronald/wt-codex-vermelho-de-base-0612-2210-155600/app/core/tests/smoke_feriado_chromium.js:89)

## 10/12 15:59 · sessao 89d06f751455 · FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO · verificador · origem=Code

RESUMO: bloqueia 4 | proximo: corrigir os quatro pontos e publicar o DIFF de frota da sombra antes do opus final | onde: app/escala/folgas.py:265, app/core/signals.py:60, app/ponto/services/cadastro_futuro.py:89, app/relatorios/cartao_pela_celula.py:70

### Bloqueios e curas na origem

1. **Foto de folgas — guarda curada, lavra aditiva ainda substitui foto.** O escritor comum consulta F6 nas duas pontas do mês civil antes de tocar `FolgaDia`, sob as travas de Empresa → Colaborador → vínculo. O lote relê as empresas depois de travar os colaboradores e refaz a aquisição se houve transferência. A sincronização futura exclui da relavra os meses vetados. No ensaio em memória, o calendário atual mandava duas datas, uma já fotografada pelo calendário anterior. A medição apontou **uma falta e zero sobras**. O `--apply` apagou a foto existente, inseriu duas linhas e contou **duas inclusões**. A origem do erro é o ramo `somente_aditiva` passar `manda` ao reconciliador, que mantém apenas linhas do calendário atual. O contrato do comando é acrescentar o que falta. `app/escala/folgas.py:162`, `app/escala/folgas.py:198`, `app/escala/folgas.py:220`, `app/escala/folgas.py:234`, `app/escala/folgas.py:265`, `app/escala/folgas.py:746`, `app/escala/management/commands/lavrar_foto_folgas.py:14`, `app/escala/management/commands/lavrar_foto_folgas.py:149`.
2. **Feriado futuro — o Salvar sem mudança de data ou praça pula o DIFF.** Quando o feriado já existe e uma célula perdeu o evento anterior, o `pre_save` retorna antes de medir e o `post_save` regenera. Confirmei em memória que esse Salvar chama a regeneração sem chamar a medição. Havendo dias tocados, a porta pode regravar o mensal da competência. O teste da c16 sela a chamada de regeneração, mas deixa essa diferença de cobertura em aberto. `app/core/signals.py:60`, `app/core/signals.py:112`, `app/ponto/services/cadastro_futuro.py:105`, `app/ponto/portas/celula.py:124`, `app/ponto/tests/test_folha_online_defasagem_c13.py:223`.
3. **Feriado futuro — a praça do vínculo foi unificada, o alcance nacional ainda difere.** O caso c13 de geradora nula com vínculo vigente agora usa a juíza alimentada pelo carregador comum. Reproduzi outro caso em memória, com célula gerada que nomeia vínculo vencido e outro vínculo vigente no dia. A juíza devolveu `None`, corretamente. O mensal reconheceu o feriado nacional sem praça e o seletor futuro devolveu zero alvos. O veto a substituir a geradora nomeada precisa ser preservado, e a entrega ao mensal precisa distinguir esse veto do alcance do feriado. Efeito monetário desse caso [nao verificado]. `app/escala/alimentacao.py:281`, `app/escala/alimentacao.py:368`, `app/core/feriados.py:57`, `app/core/feriados.py:159`, `app/ponto/services/cadastro_futuro.py:84`, `app/ponto/services/fechamento.py:906`.
4. **Prontidão — a projeção vencida foi curada no mensal, o cartão repete a classificação da guardada.** A lavra marca a origem mesmo sem grade, a invalidação preserva a marca e K3 devolve `projecao_vencida` sem percentual. A 0079 põe `False` nas linhas existentes. Uma projeção já invalidada antes da migração, com foto e ambos os carimbos nulos, ainda cai em `legado`. O volume desse passivo está [nao verificado]. O cartão volta a decidir `guardada + minutos_previstos nulo` para limpar previsto e saldo. Hoje coincide com K3, mas é uma segunda classificação no leitor, contrária à LEI-AKITA 2. Tela e PDF já compartilham a aplicação do resultado. `app/ponto/services/fechamento.py:630`, `app/ponto/services/fechamento.py:1401`, `app/ponto/services/fechamento.py:2051`, `app/ponto/migrations/0079_fechamentomensal_projecao_lavrada.py:9`, `app/folha/export.py:1223`, `app/relatorios/cartao_pela_celula.py:70`, `app/relatorios/cartao_pela_celula.py:200`, `app/relatorios/pdf_espelho.py:285`, `CLAUDE.md:14`.

### Selo e RED-CERTO

- **`ASSERTS_MAIN` 77 → 81 é legítimo na cópia.** Usei o contador do selo por AST. O módulo tem 81 asserts, volta a 77 removendo apenas o teste novo e cai a 80 retirando um assert antigo. A exigência continua sendo igualdade e a contraprova de remoção continua presente. O precedente 72 → 77 consta no comentário e no anexo. O objeto Git `7dcb0ddbf` e a comparação integral do histórico estão [nao verificado]. `app/chamados/tests/test_e4c_f5_duble_conforme.py:35`, `app/chamados/tests/test_e4c_f5_duble_conforme.py:63`, `app/chamados/tests/test_e4c_f5_duble_conforme.py:97`, `app/chamados/tests/test_e4b_c4v7_memoria.py:562`.
- **c14–c15.** O anexo relata cinco testes na base c13, seis falhas de asserção e zero erros. Os pontos de falha correspondem às regras lidas na cópia: foto vetada e ordem de travas, lote com troca de empresa, DIFF sem alvo e mensal que deveria ir de 480 a 0, projeção vencida tratada como legado e resumo que conserva o previsto vivo. Os mutantes citados retiram os vetos, a alimentação, a entrega ao mensal, a marca de origem ou a aplicação do nulo nos respectivos pontos. Retirar só a coleta de dias de uma das rotas não matou o teste, pois `salvar_e_emitir` ainda entrega o dia. Reexecução do RED histórico e dos mutantes [nao verificado]. `app/ponto/tests/test_folha_online_defasagem_c14.py:69`, `app/ponto/tests/test_folha_online_defasagem_c14.py:108`, `app/ponto/tests/test_folha_online_defasagem_c14.py:235`, `app/ponto/tests/test_folha_online_defasagem_c14.py:246`, `app/ponto/tests/test_folha_online_defasagem_c14.py:303`, `app/ponto/tests/test_folha_online_defasagem_c14.py:324`, `app/ponto/portas/celula.py:132`, `app/ponto/portas/celula.py:1131`.
- **c16–c17.** O RED relatado da c16 é de regra: mover a regeneração de volta para `if mudou` dá zero chamadas no Salvar, enquanto retirar `agora` da foto ou reler o relógio na derivação produz falso delta em `dinheiro_online:11/2026`. A c17 registra os quatro asserts e mantém os dois mutantes de relógio. A identidade Git da cópia e o log da inteira informado com 19.820 testes e um `FAIL` estão [nao verificado]. O teste local de `Fatia2RegistroTest` lê só `RELATO.md`, enquanto o contrato que procura aparece em `RELATO-ARQUIVO.md`. `app/ponto/tests/test_folha_online_defasagem_c13.py:238`, `app/chamados/services/foto_e4b.py:343`, `app/ponto/services/fechamento.py:1409`, `app/chamados/tests/test_e4b_c4v7_memoria.py:580`, `app/chamados/tests/test_e4b_c4v7_memoria.py:654`, `app/ponto/tests/test_tela_gestao_he_fatia2_lote_limite.py:254`, `app/docs/RELATO-ARQUIVO.md:36`.

### Censo e prova de dinheiro

- **Quem lê.** Lote da escala, drawer, cópia da folga padrão e comando chegam ao mesmo escritor de foto. Medição e evento de feriado com mudança cadastral usam o seletor comum, com as duas lacunas acima. Lista e simulador padrão chamam K3 sobre o gravado. `--lido` pode mostrar uma projeção nova em aberta enquanto a lista acusa vencimento. O vigia conta `derivado_em` nulo, inclusive linha nunca derivada, portanto seu contador tem outro universo. A foto E4B passa o instante do ato à mesma leitura mensal. `app/escala/views.py:411`, `app/colaboradores/views.py:252`, `app/colaboradores/services/vinculo.py:166`, `app/escala/management/commands/lavrar_foto_folgas.py:149`, `app/core/signals.py:26`, `app/ponto/services/fechamento_lista.py:90`, `app/folha/management/commands/simular_folha.py:76`, `app/folha/management/commands/simular_folha.py:124`, `app/ponto/services/fechamento.py:2077`, `app/chamados/services/foto_e4b.py:343`.
- **09/2026 guardada.** No código, a chave continua condicionada ao TXT vigente por empresa. A leitura ordinária devolve o gravado, e o veto de escrita antecede o mensal e `DiaPago`. A 0079 acrescenta uma coluna que entra nos hashes dinâmicos do mensal. Para comparar antes e depois da migração, use a mesma projeção de campos e confira `projecao_lavrada` à parte. Depois, compare por empresa as linhas completas de `FechamentoMensal`, `DiaPago` e `FolgaDia` do escopo, carimbos incluídos, e o TXT vigente. Igualdade em banco e corrida real em PostgreSQL [nao verificado]. `app/ponto/services/fechamento.py:39`, `app/ponto/services/fechamento.py:813`, `app/ponto/services/fechamento.py:1126`, `app/ponto/services/fechamento.py:1422`, `app/ponto/services/fechamento.py:1917`, `app/ponto/portas/regen_exportada.py:56`, `app/ponto/management/commands/lavrar_dias_pagos.py:54`, `app/folha/export.py:663`.
- **O que move o gravado em aberta.** A foto ou o feriado pode mudar a célula, e a entrega ao escritor mensal pode mudar previsto, realizado, faltas, atrasos, HE, noturno, DSR, banco e o `DiaPago` correspondente. A 0079 acrescenta estado de origem. O badge e o relógio injetado na foto E4B operam em leitura. O anexo prova **−480 minutos de previsto em memória**, sem batidas. Movimento de rubrica pagável em produção [nao verificado]. `app/escala/folgas.py:289`, `app/ponto/portas/celula.py:124`, `app/ponto/services/fechamento.py:613`, `app/ponto/services/fechamento.py:1401`, `app/ponto/services/fechamento.py:1431`, `app/ponto/tests/test_folha_online_defasagem_c14.py:228`, `app/ponto/tests/test_folha_online_defasagem_c14.py:246`.
- **Antes do opus final, a sessão precisa publicar o DIFF da frota inteira da sombra no mesmo marco do RELATO.** Por empresa, competência, colaborador e rubrica, mostrar `GRAVADO`, `HOJE` e `NOVO`, com **apply = NOVO − GRAVADO**, deriva = HOJE − GRAVADO e efeito = NOVO − HOJE. Reconciliar universo, comparados, recusados, erros e ausentes. O agregador pula quem ficou sem `HOJE` ou `NOVO`, converte nulo em zero e um total líquido pode esconder movimentos opostos. Incluir os quatro casos acima, a prova da 09 e a reversão anterior por colaborador para apply de frota. No fluxo rotineiro do Espelho Online, vale a lista no ato para a Pauta DP e a volta por `git revert`. Prova de frota, reversão e Pauta DP [nao verificado]. `app/ponto/services/diff_frota.py:7`, `app/ponto/services/diff_frota.py:37`, `app/ponto/services/diff_frota.py:148`, `app/ponto/services/diff_frota.py:170`, `.claude/skills/dinheiro-e-exportacao/SKILL.md:20`, `.claude/skills/dinheiro-e-exportacao/SKILL.md:25`.

## 10/12 15:57 · sessao cbf8ff599d60 · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

**c31 bloqueada pelo aval.** A linha `:2425` da base abre o bloco da saída prevista. O RED de 40 min exige duas leituras anteriores. O motor segue idêntico à c30 e a asserção continua ativa, marcada `PENDENTE DO !`. [motor_calculo_v2.py](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-042825/app/ponto/motor_calculo_v2.py:2561) · [teste Comercial](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-042825/app/ponto/tests/test_ramo2b_turno_que_cruza.py:379) [nao verificado]

- **PEDE ! `:2305–2306` e `:2346` da base c29** para consultar os marcos e ancorar a entrada no dia do juiz. Em memória, Comercial e 12x36 com escala passaram de `(0, 0)` para `(40, 0)`. O mutante que restaura `e.date()` nas duas leituras voltou a `(0, 0)` e derrubou a asserção. [r.md](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-042825/app/r.md:9) · [RED e mutante](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-042825/app/r.md:14)
- **PEDE ! `:2371` e `:2454` da base c29** para usar o mesmo dia na volta da pausa e na saída do turno que cruza. As sondas isoladas mediram 210 min de atraso indevido na volta e 1.420 min de antecipação indevida na saída. [r.md](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-042825/app/r.md:11)

Quinze verificações de regressão passaram em memória na c30 e na simulação. A suíte Django parou na importação de `django.core`. Execução integrada [nao verificado]. O `RESUMO` e a `LEI-AKITA` estão no `r.md`. [Regressões](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-042825/app/r.md:27) · [r.md](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-042825/app/r.md:1) [nao verificado]

## 10/12 15:44 · sessao 902224867f69 · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

A c30 corrige o Comercial nas duas linhas autorizadas. Na sonda, o piso passou de **60 para 15 min de indenização**, e o limite avulso passou de **60 para 0 min de HE50**, tanto com dia explícito quanto pelo mapa do juiz. [Motor](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-042825/app/ponto/motor_calculo_v2.py:3695) · [Relato e LEI-AKITA](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-042825/app/r.md:1) [nao verificado]

- **RED-CERTO do piso.** Na c29, a asserção falhou com `60 != 15`. O mutante que volta a passar `e` para `_intra_minima` reproduziu a falha nos dois subtestes. [Teste do piso](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-042825/app/ponto/tests/test_ramo2b_turno_que_cruza.py:359) [nao verificado]
- **RED-CERTO do limite.** Na c29, a asserção falhou com `60 != 0` em HE50. O mutante que troca `dia_par` por `e` em `_limite_com_suprimido` reproduziu a falha nos dois subtestes. [Teste do limite](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-042825/app/ponto/tests/test_ramo2b_turno_que_cruza.py:368) [nao verificado]

Os dois RED7 passaram em memória, com **746 + 295 min trabalhados, 0 HE e 0 indenização**, inclusive na lavratura do `DiaPago`. O teste do Partido `! 3420` saiu da suíte e ficou descrito na fatia **600 × 540**. [RED7 e controles](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-042825/app/r.md:17) · [Fatia do Partido](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-042825/app/r.md:22) [nao verificado]

**PEDE ! 2425.** Ronald, você libera usar o dia do juiz para selecionar os marcos e ancorar a pontualidade compartilhada pelo Comercial e pelo 12x36 com escala? O teste segue com asserção ativa. Mediu **0 min de atraso** e exige **40**, com saída antecipada em zero. [Leitor dos marcos](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-042825/app/ponto/motor_calculo_v2.py:2442) · [Asserção pendente](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-042825/app/ponto/tests/test_ramo2b_turno_que_cruza.py:379) [nao verificado]

HEAD em `806984830`, sem commit. Suíte Django, C9 com dobra na Gestão, banco de 244 min e certificação pelo Code e pelo opus [nao verificado]. [Escopo e retornos](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-042825/app/r.md:20) · [Comandos](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-042825/app/r.md:32)

## 10/12 15:42 · sessao ac9f35eeda6f · PAR-PELO-TURNO · construtor · origem=Code

A guarda do 12x36 na c21 passou nos dois RED7 com **0 HE e 0 indenização**. A mudança ficou na guarda autorizada da c20, linha 3093. Sem commit. [motor_calculo_v2.py:3093](/home/ronald/wt-codex-par-pelo-turno-104635/app/ponto/motor_calculo_v2.py:3093) · [r.md:24](/home/ronald/wt-codex-par-pelo-turno-104635/app/r.md:24) [nao verificado]

- **RED-CERTO.** Na c20, as asserções falharam com 60 min no motor e 1 h no DiaPago. O mutante removeu `piso_sem_lastro` e restaurou `if duracao > 360:`. As duas falhas reapareceram pelos mesmos valores. [r.md:13](/home/ronald/wt-codex-par-pelo-turno-104635/app/r.md:13)
- **Controle.** O 12x36 com um único par e os casos de pausa na cauda mantiveram 60 min de indenização e 0 HE. A sonda local passou 23 testes com dublês. [r.md:8](/home/ronald/wt-codex-par-pelo-turno-104635/app/r.md:8) · [r.md:19](/home/ronald/wt-codex-par-pelo-turno-104635/app/r.md:19) [nao verificado]

A suíte Django parou no import de `django.core`. Suíte oficial, certificação pelo Code e verificação pelo opus [nao verificado]. [r.md:20](/home/ronald/wt-codex-par-pelo-turno-104635/app/r.md:20) [nao verificado]

## 10/12 15:36 · sessao 085cc4299ae9 · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

**C29 construída nas linhas liberadas. Quatro testes ficam vermelhos por dependerem de aval adicional.** O relatório registra o mapa do motor, os comandos com rc e as pendências. O HEAD permanece na base c27. [r.md:1](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-042825/app/r.md:1) · [r.md:40](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-042825/app/r.md:40) [nao verificado]

- Os dois RED7 passaram em memória com **746 + 295 min trabalhados, 0 HE e 0 indenização**, inclusive na lavratura do `DiaPago`. A pausa **90 × 60** ficou com **0 HE e 0 indenização**. O controle Comercial manteve **60 min de HE50 efetiva**. [r.md:7](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-042825/app/r.md:7)
- O 12x36 usa o dia do juiz no piso, no previsto e na pausa do limite da HE. O Partido voltou byte a byte ao `main` e os hashes do selo conferiram. O caso **600 × 540** saiu da suíte desta obra e ficou registrado como fatia separada, com o antes e o depois medidos. [r.md:9](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-042825/app/r.md:9) · [r.md:14](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-042825/app/r.md:14) [nao verificado]

**RED-CERTO em memória.** A base teve seis falhas por asserção e o controle verde. A cura teve sete testes verdes. Os mutantes fizeram as asserções falhar ao restaurar o limite líquido após o veto, converter o veto em indenização, deixar a diferença de 90 × 60 virar HE, devolver a data civil separadamente ao piso, ao previsto e ao limite do 12x36, ou apagar os 60 min de HE50 efetiva do Comercial. [r.md:20](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-042825/app/r.md:20) · [r.md:48](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-042825/app/r.md:48) [nao verificado]

**PENDENTE DO !** Piso do Comercial `3685`, limite avulso do Comercial `3724`, piso do Partido `3420` e pontualidade compartilhada `2425`. Os quatro testes têm as asserções finais e falham na cópia. Na simulação em memória, cada retorno isolado à data civil fez falhar o teste correspondente. [r.md:31](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-042825/app/r.md:31) [nao verificado]

A sonda usou pares e entradas do juiz fornecidos em memória. `django.test` está indisponível na cópia. Suíte Django, pareamento integrado, ORM e produção [nao verificado]. A certificação fica com o Code e o opus verificador. [r.md:18](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-042825/app/r.md:18) · [r.md:47](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-042825/app/r.md:47) [nao verificado]

## 10/12 15:35 · sessao d7c6a2081ba3 · PAR-PELO-TURNO · construtor · origem=Code

Volta c20 entregue nas linhas liberadas, com o HEAD em `58b1ce01c` e o mapa das alterações no [r.md](/home/ronald/wt-codex-par-pelo-turno-104635/app/r.md:23).

- Todos os leitores do motor usam o C9 dos turnos já julgados em `calcular_mes`. A montagem avulsa usa um índice vazio. [Motor](/home/ronald/wt-codex-par-pelo-turno-104635/app/ponto/motor_calculo_v2.py:581)
- O feriado de 20:00 a 00:10 ficou com **250 min trabalhados, 210 min de HE100 e 40 min pendentes na Gestão**. Antes, os 250 min entravam na HE100. A prova da cauda isolada registrou **40 min pendentes e 0 HE**. [Testes da dobra](/home/ronald/wt-codex-par-pelo-turno-104635/app/ponto/tests/test_noturno_v4_janela_dia_do_turno.py:443) [nao verificado]
- O banco semanal recebeu **244 min** no caso 20:00–00:04 com marco 23:55. A base da HE ficou em 235 min. [Teste do banco](/home/ronald/wt-codex-par-pelo-turno-104635/app/ponto/tests/test_motor_he_c9.py:134) [nao verificado]

A sonda com dublês passou em **44 testes**. Quatro mutantes falharam por asserção ao voltar a indexar C9 por `turnos_via_autoridade`, devolver a batida como fim da base de HE, relatar só acima do teto ou somar a base encurtada no banco. A suíte oficial ficou [nao verificado] porque o CLI falhou no import de `django.core`. [RED-CERTO e comandos](/home/ronald/wt-codex-par-pelo-turno-104635/app/r.md:31) [nao verificado]

**PENDENTE DO !** Os dois RED7 chegaram com HE zero e falharam na asserção de indenização zero. O motor ainda produziu **60 min** no par e o DiaPago, **1 h**. As duas asserções seguem ativas. [Guarda pendente e resultados](/home/ronald/wt-codex-par-pelo-turno-104635/app/r.md:4)

## 10/12 15:35 · sessao 51445b7fccb1 · FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO · construtor · origem=Code

A c17 aplicou a saída **(b)**. `ASSERTS_MAIN` passou de 77 para 81 pelos quatro asserts da c16. A c6 da mesma obra já havia atualizado a contagem desse módulo de 72 para 77. O selo continua exigindo igualdade exata por módulo. [Selo](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/chamados/tests/test_e4c_f5_duble_conforme.py:35) · [r.md](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/r.md:1) [nao verificado]

Reproduzi `81 != 77` antes da alteração. Depois, passaram os 35 testes dos dois módulos de regressão e os seis casos do selo, executados em `unittest` por extração AST. [Verificações](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/r.md:11) [nao verificado]

- `foto_sem_agora` remove `agora=agora` da chamada a `fechamento_lido`. `derivacao_le_relogio` troca `_agora_da_passada` por `timezone.now()`. Cada mutante falhou com `rc=1` porque a comparação detectou mudança em `dinheiro_online:11/2026`. [Mutantes](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/r.md:13)
- O mutante do feriado, que move a regeneração para dentro de `if mudou`, também falhou. O teste esperava uma chamada e recebeu zero. [RED do feriado](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/r.md:15) [nao verificado]

Suite inteira da c17 e execução pelo runner Django [nao verificado]. [nao verificado]

## 10/12 15:30 · sessao 1c92b0c47aa2 · VERMELHO-DE-BASE-0612-2210 · construtor · origem=Code

Corrigi o driver para descartar `Invalid InterceptionId.` de qualquer pedido marcado como auxiliar. O GET principal continua publicando a falha. [Driver](/home/ronald/wt-codex-vermelho-de-base-0612-2210-144435/app/core/tests/smoke_feriado_chromium.js:82) · [Controle do GET](/home/ronald/wt-codex-vermelho-de-base-0612-2210-144435/app/core/tests/test_smoke_chromium_interceptacao.py:234)

O código indica que a guarda antiga foi alcançada. Ela guardava a rejeição e ainda permitia que a reavaliação ou o prazo a publicasse. A ordem exata da falha do anexo é **[nao verificado]**. O relato enumera as 19 ordens testadas, incluindo a ausência de evento de rede ou navegação. [Diagnóstico e ordens](/home/ronald/wt-codex-vermelho-de-base-0612-2210-144435/app/r.md:7)

Em V8 com transporte simulado, o RED teve **26 falhas** e a cura passou nos **12 testes** selecionados. Restaurar o JS da base fez voltar **29 falhas**. Apagar só a nova guarda produziu **36 falhas**. O controle do GET principal publicou `Invalid InterceptionId.` nas duas mutações. [Mutantes](/home/ronald/wt-codex-vermelho-de-base-0612-2210-144435/app/r.md:36) · [Comandos e recibos](/home/ronald/wt-codex-vermelho-de-base-0612-2210-144435/app/r.md:51) [nao verificado]

A execução direta parou com `FileNotFoundError` para `node`. Os selos em Node real e a suíte inteira ficam **[nao verificado]**, com certificação a cargo do Code e do opus verificador. A entrega está em [r.md](/home/ronald/wt-codex-vermelho-de-base-0612-2210-144435/app/r.md:1), com o HEAD na base informada. [nao verificado]

_11400 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
