# CODEX-ESTADO

> Ultima resposta processada: **07/12/2026 13:00** · publicado em **07/12/2026 13:01** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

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

## 07/12 12:17 · sessao ddb7658b091c · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

A c11 está na cópia, com os casos pela lei, o censo dos chamadores e a linha LEI-AKITA no [r.md](/home/ronald/wt-codex-dia-da-batida-juiz-unico-185631/app/r.md:1).

O K6 perdeu o `ContextVar`. Testemunha, validação e lote usam o mesmo recorte da guarda. Isso retira também o veto genérico da c5 por `data_evento`. A pergunta viva em disputa fechada segue pela porta do fio com `sem_reabrir`. O S148 voltou a julgar o toque do app e do PWA. [K6](/home/ronald/wt-codex-dia-da-batida-juiz-unico-185631/app/chamados/services/materializacao.py:890) · [Lote](/home/ronald/wt-codex-dia-da-batida-juiz-unico-185631/app/chamados/services/passivo_validado.py:384) · [Fio](/home/ronald/wt-codex-dia-da-batida-juiz-unico-185631/app/chamados/services/fio.py:878) · [S148](/home/ronald/wt-codex-dia-da-batida-juiz-unico-185631/app/ponto/registro_batida.py:212)

Os mutantes reproduziram os REDs ao restaurar a expansão por data com o `ContextVar`, retirar o filtro comum do lote, restaurar `chao_s148` e inverter a ordenação da oposta nas respostas. [RED-CERTO](/home/ronald/wt-codex-dia-da-batida-juiz-unico-185631/app/r.md:34)

Passaram 114 testes sem banco. Ruff 0.17.4 deu zero ocorrências nos 20 arquivos Python tocados. Suíte integral, Ruff 0.16.4 e certificação pelo Code e pelo Opus [nao verificado]. [Verificação local](/home/ronald/wt-codex-dia-da-batida-juiz-unico-185631/app/r.md:82) [nao verificado]

## 07/12 12:17 · sessao b98e55799710 · - · - · origem=Ronald (tmux)

As cinco falhas de reabertura e a Golden convergem no adiamento antecipado da c13. Em ordem inversa de travas, uma ata nominal preenchida e sem `julgada_em` retorna antes da lavra. Os selos de reabertura mantêm a trava adquirida pelo S143. Na Golden, o cadastro do segundo colaborador trava o primeiro ao numerar a matrícula. A correção remove `julgada_em` do critério de adiamento. A ata com marcador anterior e a publicação de marcador novo continuam protegidas. `ponto/services/cartorio.py:2405`, `:1612`, `:1702`, `chamados/signals.py:118`, `chamados/services/disputa_emissao.py:2056`, `colaboradores/models.py:427`, `folha/tests/test_haiku_fora_da_folha.py:437`, `:459`.

A recusa de dia futuro deixou de passar por `timezone.localdate`, que o selo injeta. A conversão `localdate(agora)` conserva a leitura única de `now()` e permite a recusa. Dois dublês sem banco declaram `localdate` sem argumento e precisam reproduzir a assinatura real para exercitar essa costura. `ponto/services/cartorio.py:2374`, `escala/tests/test_hx_teto_jornada.py:127`, `ponto/tests/test_cartorio_adiamento.py:35`, `ponto/tests/test_cartorio_c13_sem_banco.py:20`, `docs/GLOSSARIO.md:20`.

Execução dos sete casos com banco [nao verificado].

## 07/12 12:16 · sessao fa4a3ad2d662 · - · - · origem=Ronald (tmux)

A falha de dia futuro pertence à obra. A c13 substituiu `_tz.localdate()` por `agora.date()` no cartório, deixando de consultar a data civil fixada pelo teste. O teste compara o retorno com `None` e cria a célula no banco. [cartorio.py:2374](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-193658/app/ponto/services/cartorio.py:2374) [test_hx_teto_jornada.py:123](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-193658/app/escala/tests/test_hx_teto_jornada.py:123) [nao verificado]

Em memória, a guarda civil na entrada sem `agora` fez a sonda e os dois selos de adiamento passarem. Apagar a guarda fez a sonda receber `{'julgadas': 0}` onde esperava `None`. A conversão única via `_tz.localdate(agora)` causou quatro erros de assinatura nos dois dublês existentes. A guarda civil evita editar os testes, com duas leituras na via implícita que prossegue. O teste de banco segue [nao verificado]. [test_cartorio_c13_sem_banco.py:20](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-193658/app/ponto/tests/test_cartorio_c13_sem_banco.py:20) [test_cartorio_adiamento.py:35](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-193658/app/ponto/tests/test_cartorio_adiamento.py:35) [nao verificado]

## 07/12 12:16 · sessao 791358722e83 · - · - · origem=Ronald (tmux)

O GOLDEN e os cinco casos de reabertura chegam ao mesmo guarda da c13. Com a trava do colaborador tomada, uma ata nominal sem `julgada_em` é adiada, mesmo quando contém apenas lâmpadas. O GOLDEN mantém `furo`, que a Folha publica como `espelho_furo`. Nas reaberturas, o retorno antecipado impede a reconciliação e a emissão. `ponto/services/cartorio.py:2389-2411`, `folha/export.py:1366-1373`, `ponto/services/cartorio.py:1810-1833,2050-2078,2106-2134`.

No GOLDEN, a matrícula do segundo colaborador toma a trava do primeiro. A criação do chamado aciona o cartório pelo signal. Nos cinco casos, o S143 toma a trava ao criar o chamado já resolvido, antes de a fixture criar a célula. `folha/tests/test_haiku_fora_da_folha.py:437-442,459-463,606-620`, `colaboradores/models.py:427-438`, `chamados/signals.py:93-121,222-230`, `chamados/services/disputa_emissao.py:2040-2056`, `ponto/tests/test_furo_cobranca_morta_reabre.py:29-65,83-95`, `ponto/tests/test_furo_parcial_sem_cobranca.py:53-63,76-84,109-119,144-152`.

A cura proposta remove o adiamento por falta de carimbo inicial. A leitura sob trava do dono e a proteção da ata com `batida_sem_par`, existente ou descoberta, seguem no cartório. Reproduzi o RED sem banco usando a borda real extraída pelo selo da c13. Uma ata nominal sem carimbo produziu `lavra=0, callbacks=1`. O mutante reinsere `or not getattr(cel, 'julgada_em', None)` no guarda. Execução ORM [nao verificado]. `ponto/tests/test_cartorio_c13_sem_banco.py:16-60`, `ponto/services/cartorio.py:1043-1049,1063-1083,1609-1616,1697-1705,2405-2411,2458-2462`.

## 07/12 12:06 · sessao 23ad62e9ae4c · INVENTARIO-PODA-CADASTRO-0712 · leitura · origem=Code

RESUMO: achado 45 | proximo: sessao aplica A/B | onde: A=28 B=17 C=2 D=34 E=14

| ID | classe | prova (commit + arquivo:linha, ou dona+lugar, ou dono/vez) | [nao verificado]
|---|---|---|
| O1 | A | `29386d87c` + `d07f8e74f`. A porta do TXT recusa divergência, e o PDF lê o juiz do turno. `app/folha/porta_export.py:1286`, `app/relatorios/pdf_espelho.py:250`, `app/docs/BACKLOG.md:1422` |
| O2 | A | `f71d1ec40`. A regra limita a data final a ontem e é usada no avulso e no lote. `app/relatorios/services.py:40`, `app/relatorios/views.py:1148`, `app/relatorios/views.py:1249` |
| O3 | E | O selo existe. `25c2ede3e` cita uma O3 de julho sobre outro assunto. Pouso deste selo [nao verificado]. `bin/tests/test_artefato_de_estado.sh:38`, `app/docs/BACKLOG.md:1424` |
| O4 | A | `2f522b8e0`. O replay fecha os seis itens segundo o registro, e o selo de credencial por evento está na árvore. `app/docs/BACKLOG.md:1425`, `app/api/tests/test_credencial_por_estado.py:1` |
| O5 | E | O BACKLOG registra a publicação do deck. Pouso com o ID e artefato na cópia [nao verificado]. `app/docs/BACKLOG.md:1426` |
| O6 | E | A porta humana de retratar e desfazer existe. Pouso com o ID no anexo [nao verificado]. `app/ponto/services/retratar_humano.py:146`, `app/ponto/services/retratar_humano.py:187`, `app/docs/BACKLOG.md:1427` |
| O7 | E | O BACKLOG registra as medições e uma cura estrutural. Pouso com o ID no anexo [nao verificado]. `app/docs/BACKLOG.md:1428` |
| O8 | B | Dona **O9 PDF-E-O-ESPELHO**. A O9 supera a O8 e incorpora seus casos de regressão. `app/docs/BACKLOG.md:1430` |
| O9 | D | Passo 1 fechado. O passo 3 aguarda o DIFF de frota, fora da ordem atual. `app/docs/BACKLOG.md:1430`, `app/docs/BACKLOG.md:9` |
| O10 | D | `fde354ace` pousou a porta da fatia B. A O10-C segue interrompida com a lista histórica e a porta de UI pendentes. `app/ponto/portas/celula.py:759`, `app/docs/BACKLOG.md:2737`, `app/docs/BACKLOG.md:2788` |
| O11 | A | `f49f2b250` + `ae32c5a9d`. O contrato deriva o contador da lista, e o registro da baixa documenta a retirada do ajuste manual. `app/ponto/tests/test_contract_juiz_feriado.py:96`, `app/core/registro_baixa.py:141` |
| O12 | A | `35803556a`. O selo barra o retorno das chaves mortas e verifica que o cartão lê o feriado. `app/relatorios/tests/test_chave_sem_leitor_nao_volta.py:75`, `app/relatorios/tests/test_chave_sem_leitor_nao_volta.py:101`, `app/docs/RELATO-ARQUIVO.md:19797` |
| O13 | A | `6e4251a67` + `1c1ac3e05`. A tela consulta o juiz do dia e o selo por AST verifica essa chamada. `app/ponto/services/espelho.py:470`, `app/ponto/tests/test_espelho_tela_le_o_juiz_do_dia.py:194` |
| O14 | A | `f55d5526d`. A API usa o dia apurado das batidas e lê do espelho as entradas em aberto. Smoke no celular pendente no registro. `app/api/views.py:1435`, `app/api/views.py:2002`, `app/docs/BACKLOG.md:1461` |
| O15 | E | O comando da pauta existe. `541a48780` registra conferência, e o pouso da implementação com o ID fica [nao verificado]. `app/pautas/management/commands/pauta_dia_em_aberto.py:64`, `app/docs/BACKLOG.md:1462` |
| O16 | E | O mapa de causas e donos existe. `ea5dd942f` registra a conferência dos pacotes, e o pouso da cura com o ID fica [nao verificado]. `bin/esteira_classes.py:51`, `app/docs/BACKLOG.md:1463` |
| O17 | A | `1e9520f72`. O contador distingue pausa com dono e está ligado ao placar. `bin/trava_a_vazia.sh:56`, `bin/placar_code.sh:355` |
| O18 | A | `65838e75c`. O status chama o classificador que publica as classes e conta pacotes sem classe. Quatro resíduos ficaram registrados. `bin/esteira_status.sh:121`, `bin/esteira_classes.py:268`, `app/docs/BACKLOG.md:1465` |
| O19 | E | O servidor consta como publicado, e o smoke de 16/11 encerrou o relato do erro de câmera. Pouso da implementação no app [nao verificado]. `app/docs/BACKLOG.md:1466`, `app/docs/RELATO-ARQUIVO.md:45469` |
| O20 | A | `4793cc106` + `3f09091b1`. O censo centraliza a leitura de código e de markup em `codigo_de` e `markup_de`. `app/core/censo_fonte.py:110`, `app/core/censo_fonte.py:136` |
| O21 | A | `f46938569`. A API copia veredito, palavra e cor da decisão já calculada no espelho. `app/api/views.py:1382`, `app/api/views.py:1389`, `app/docs/RELATO-ARQUIVO.md:25083` |
| O22 | E | `reverter_rejeicao` existe. `6b1ae4f96` é o registro da conferência, e o pouso da porta com o ID fica [nao verificado]. `app/ponto/services/ausencia.py:1249`, `app/docs/TICKETS.md:278` |
| O23 | A | `6e7a2d17f`. `contadores` aceita usuário e ações, e o selo delimita o universo do teste. `app/core/intake_conversa.py:90`, `app/core/tests/test_haiku_cirurgico.py:151` |
| O24 | B | Dona **O39 REABRIR-LINHA-UI**. A linha da O39 declara que supera a O24. `app/docs/BACKLOG.md:1488` |
| O25 | A | `b817f399b`. `piso_visual` usa o cadastro, e o selo de convergência ganhou linha própria na O155. `app/ponto/services/espelho.py:15`, `app/docs/CORTES.md:351`, `app/docs/BACKLOG.md:1591` |
| O26 | A | `3aa5e2b64`. O wizard lê `horarios_por_dia`, e o selo cobre o plantão 12x36 com horário próprio no domingo. `app/escala/views_wizard.py:53`, `app/escala/tests/test_w12x36_hpd.py:41`, `app/docs/BACKLOG.md:1475` |
| O27 | B | Dona **O156 CARTAO SOMA O EXIBIDO**. O corte reúne O27 e O33 na mesma entrega. `app/docs/BACKLOG.md:1592` |
| O28 | D | O corte pede DIFF na competência aberta antes do aval sobre dinheiro. A grade mantém a obra parada. `app/docs/BACKLOG.md:1477`, `app/docs/GRADE-MESTRA.md:208` |
| O29 | B | Dona **O30 AUSENCIAS-DRAWER-E-LOTE**, fatia 3. A absorção está escrita nas duas linhas. `app/docs/BACKLOG.md:1478`, `app/docs/BACKLOG.md:1479` |
| O30 | D | `59600163c` pousou o lote mínimo. O histórico segue no programa, e a F3 completa foi reprovada na divergência de contagem. `app/relatorios/views.py:347`, `app/docs/BACKLOG.md:2624`, `app/docs/RELATO-ARQUIVO.md:57393` |
| O31 | D | Obra da esteira e do fabricante, registrada fora da sessão pelo item 4. `app/docs/BACKLOG.md:1480`, `app/docs/GRADE-MESTRA.md:369` |
| O32 | D | Obra da esteira e do fabricante, subordinada à regra da O31. `app/docs/BACKLOG.md:1481`, `app/docs/GRADE-MESTRA.md:1263` |
| O33 | B | Dona **O156 CARTAO SOMA O EXIBIDO**. O corte reúne O33 e O27 na mesma entrega. `app/docs/BACKLOG.md:1592` |
| O34 | D | Causa medida, aguardando corte de desenho. `app/docs/BACKLOG.md:1483`, `app/docs/GRADE-MESTRA.md:1264` |
| O35 | D | Contratos parcialmente construídos, com famílias pendentes. `app/docs/BACKLOG.md:1484`, `app/docs/GRADE-MESTRA.md:949` |
| O36 | E | O BACKLOG registra a cura no ar e separa o trabalho sobre o fabricante seco. Pouso com o ID no anexo [nao verificado]. `app/docs/BACKLOG.md:1485`, `app/docs/GRADE-MESTRA.md:1718` |
| O37 | B | Dona **O54 ESPELHO-VERDADE**, etapa E1. A absorção inclui o passivo sujeito a DIFF e aval. `app/docs/BACKLOG.md:1507` |
| O38 | D | Censo concluído. A O39 absorve o item (a), e o restante segue registrado. `app/docs/BACKLOG.md:1487`, `app/docs/BACKLOG.md:1488`, `app/docs/GRADE-MESTRA.md:209` |
| O39 | D | A O44 suspendeu a obra. A grade mantém esse estado. `app/docs/BACKLOG.md:1493`, `app/docs/GRADE-MESTRA.md:505` |
| O40 | D | Tripwire no ar. A O44 cobre parte do trabalho, e a fronteira entre fechamento mensal e período fechado segue pendente. `app/docs/BACKLOG.md:1489`, `app/docs/GRADE-MESTRA.md:884` |
| O41 | B | Dona **O-GEO-DECISAO**. A etapa 1 declara a absorção da O41. `app/docs/BACKLOG.md:1315` |
| O42 | D | O BACKLOG registra oito de dez itens feitos. A grade registra divergência sobre a cura dos itens 1 e 2. `app/docs/BACKLOG.md:1491`, `app/docs/GRADE-MESTRA.md:370` |
| O43 | D | RASTRO-ADMIN fica na fila de BO, depois da ESTEIRA-SECA. `app/docs/BACKLOG.md:1492`, `app/docs/GRADE-MESTRA.md:210` |
| O44 | A | `70d159b9d` + `4c9cad930`. O pouso dos itens 2–8 está registrado, e o cartório usa o piso de emissão. `app/docs/BACKLOG.md:1493`, `app/ponto/services/cartorio.py:324`, `app/ponto/services/cartorio.py:1909` |
| O45 | D | A remedição localizou o problema na tela, e a cura segue registrada. `app/docs/BACKLOG.md:1494`, `app/docs/GRADE-MESTRA.md:1719` |
| O46 | D | Dois casos de abertura foram curados. O censo geral segue registrado depois da esteira e dos bugs. `app/docs/BACKLOG.md:1495`, `app/docs/GRADE-MESTRA.md:371` |
| O47 | B | Dona **O43 RASTRO-ADMIN**. A auditoria de IP está escrita dentro da O43 como parte da camada 1. `app/docs/BACKLOG.md:1496` |
| O48 | B | Dona **O53 JUIZ-UNICO-DA-BATIDA**, absorvida pelo **O54 ESPELHO-VERDADE**. O fecho V3 explicita o encaminhamento do fechamento lido. `app/docs/BACKLOG.md:1506`, `app/docs/BACKLOG.md:1507`, `app/docs/BACKLOG.md:2817` |
| O49 | B | Dona **O54 ESPELHO-VERDADE**, etapa E2. A absorção está escrita, e a ordem atual dá vez à fatia **INTERVALO-PRE-ASSINALADO-CONTRATO**. `app/docs/BACKLOG.md:1507`, `app/docs/RELATO.md:1506`, `app/docs/BACKLOG.md:1991` |
| O50 | B | Dona **O54 ESPELHO-VERDADE**, etapa E1. A absorção inclui a guarda de vigência e o saneamento do passivo. `app/docs/BACKLOG.md:1507` |
| O51 | B | Dona **O54 ESPELHO-VERDADE**, etapa E4. A absorção inclui a coluna de saída antecipada. `app/docs/BACKLOG.md:1507` |
| O52 | B | Dona **O54 ESPELHO-VERDADE**, etapa E4. A linha do programa inclui expressamente a O52. `app/docs/BACKLOG.md:1507` |
| O53 | B | Dona **O54 ESPELHO-VERDADE**. A absorção está explícita, com a F1 na E2 e as demais fases distribuídas pelo programa. `app/docs/BACKLOG.md:1507` |
| O54 | C | **Estrutura**, com remanescentes atribuídos ao programa no recenso de 07/12. A frente do oráculo está na ordem viva, com Codex na construção e a suíte da c9 como passo registrado. `app/docs/RELATO.md:1041`, `app/docs/BACKLOG.md:9`, `app/docs/RELATO.md:1002` |
| O55 | D | Ajuste da idade relativa registrado para o renderizador do placar. `app/docs/BACKLOG.md:1508`, `app/docs/GRADE-MESTRA.md:372` |
| O56 | A | `2ceaaefbb` + `48e408eda`. O pre-push monta o `app/` da árvore materializada para o SHA empurrado. `bin/pre-push.sh:39`, `bin/pre-push.sh:144`, `app/docs/BACKLOG.md:1509` |
| O57 | A | `a8fa5dcff`. A guarda de deleção está na árvore, e o wrapper faz commit com a lista explícita de caminhos. `bin/commit_so_o_declarado.sh:32`, `bin/codex_pergunta.sh:633` |
| O58 | D | A emissão livre já grava o PDF recuperável. O hash do período livre segue no parecer jurídico. `app/relatorios/services.py:101`, `app/relatorios/services.py:112`, `app/docs/BACKLOG.md:1511` |
| O59 | B | Dona **UI-RESCISAO**. A absorção está registrada no complemento de 13/11 e na linha da dona. `app/docs/BACKLOG.md:1512`, `app/docs/BACKLOG.md:1514` |
| O60 | B | Dona **O54 ESPELHO-VERDADE**, etapa E3. A linha da O60 identifica a obra como **O54-E3**. `app/docs/BACKLOG.md:1525`, `app/docs/BACKLOG.md:1507` |
| O61 | E | Cancelada pelo corte sobre competência paga fora do sistema. Pouso ou obra sucessora [nao verificado]. `app/docs/BACKLOG.md:1526` |
| O62 | A | `c9525109a` + `335650292`. O juiz consulta o intervalo cadastrado usando a data da célula. `app/ponto/juiz_batida.py:381`, `app/ponto/juiz_batida.py:389` |
| O63 | A | `9e608c513`. A leitura da lavra pelo snapshot está na árvore. A regra financeira posterior passou a medir a competência do dia. `app/ponto/services/esmeril_espelho.py:370`, `app/docs/RELATO-ARQUIVO.md:50658` |
| O64 | D | A divergência segue sem causa identificada, com o apply condicionado à explicação. `app/docs/BACKLOG.md:1529`, `app/docs/GRADE-MESTRA.md:374` |
| O65 | D | O juiz de geometria lê o papel da ata. O BACKLOG mantém uma frente de janela e classificação ainda aberta. `app/ponto/turnos.py:1910`, `app/docs/BACKLOG.md:1530`, `app/docs/GRADE-MESTRA.md:1724` |
| O66 | C | **BECO** está na ordem viva. O RELATO registra o repouso `703fa07b3`. Codex fez a leitura da fatia 3, cuja construção aguarda a ATELA. Pouso com o ID no anexo [nao verificado]. `app/docs/BACKLOG.md:9`, `app/docs/RELATO.md:882`, `app/docs/RELATO.md:933`, `app/docs/RELATO.md:942` |
| O67 | D | Medições por classe registradas. A linha histórica vincula a entrada à O66, e a ordem atual lista BECO. `app/docs/BACKLOG.md:1535`, `app/docs/BACKLOG.md:9`, `app/docs/GRADE-MESTRA.md:920` |
| O68 | D | Plano B medido. A grade mantém a obra registrada com dependências da O65 e O71 e aval para a parte de dinheiro. `app/docs/BACKLOG.md:1537`, `app/docs/GRADE-MESTRA.md:922` |
| O69 | A | `9b67131e1` + `a497ed37a`. Fechamento e espelho consultam `vinculo_do_dia` com as células. `app/ponto/services/fechamento.py:236`, `app/ponto/services/espelho.py:272`, `app/docs/TICKETS.md:602` |
| O70 | D | Geradora em toda célula segue registrada depois da O68, com DIFF pendente. `app/docs/BACKLOG.md:1540`, `app/docs/GRADE-MESTRA.md:923` |
| O71 | B | Dona **O67**, item 2. A O71 se identifica como essa fatia, que reúne contador e rejulgamento pelo cartório. `app/docs/BACKLOG.md:1541`, `app/docs/BACKLOG.md:1535` |
| O72 | E | A implementação usa a entrada para ancorar o marco. Pouso citando O72 no anexo [nao verificado]. `app/ponto/motor_calculo_v2.py:2455`, `app/docs/BACKLOG.md:1542`, `app/docs/RELATO-ARQUIVO.md:6997` |
| O73 | D | O núcleo da volta da pausa foi curado. O complemento de resíduos segue registrado e recebeu dois casos no recenso, com vez [nao verificado]. `app/ponto/tests/test_o73_volta_do_intervalo.py:88`, `app/docs/GRADE-MESTRA.md:925`, `app/docs/RELATO.md:720` |
| O74 | D | Mudança do rótulo da escala registrada, com smoke previsto. `app/docs/BACKLOG.md:1544`, `app/docs/GRADE-MESTRA.md:507` |
| O75 | D | Impressão do universo dos campos do DIFF segue registrada para os medidores. `app/docs/BACKLOG.md:1545`, `app/docs/GRADE-MESTRA.md:375` |
| O76 | A | `c6c3785b7`. O pouso em `origin/main` está documentado, e o motor usa o mapa de dia do juiz no cálculo da jornada. `app/docs/RELATO-ARQUIVO.md:7902`, `app/ponto/motor_calculo_v2.py:2643` |
| O77 | D | O selo específico da L-084 com o par de casos opostos segue registrado. `app/docs/BACKLOG.md:1547`, `app/docs/GRADE-MESTRA.md:1727` |
| O78 | E | O selo da L-086 existe. Pouso citando O78 no anexo [nao verificado]. `app/ponto/tests/test_selo_l086_feriado_previsto_nao_dobra.py:52`, `app/docs/BACKLOG.md:1548` |
| O79 | D | A cobertura atual é parcial. O selo de vocabulário por AST segue registrado. `app/docs/BACKLOG.md:1549`, `app/docs/GRADE-MESTRA.md:376` |
| O80 | E | `ae058f68c` registra a recusa histórica. O selo atual verifica o recálculo sob a L-113. Obra sucessora expressa [nao verificado]. `app/ponto/tests/test_o80_selo_l092.py:4`, `app/ponto/tests/test_o80_selo_l092.py:98`, `app/docs/LEIS.md:155` |
| O81 | A | `cfffd8de1`. A linha **ATA-SEM-LAMPADA** se declara o mesmo item da fila. O selo verifica o contador da degradação e a recusa do export. `app/docs/BACKLOG.md:1566`, `app/ponto/tests/test_o81_celula_da_competencia.py:60`, `app/ponto/tests/test_o81_celula_da_competencia.py:66` |
| O81 | A | `cfffd8de1`. A linha sobre a ata agregada de agosto registra a entrega. A leitura de células começa no recorte da competência. `app/docs/BACKLOG.md:1329`, `app/ponto/services/espelho.py:490`, `app/ponto/services/espelho.py:530` |
| O82 | D | O `--refazer` ainda usa o backup mais recente quando executado sem `--dump-agora`. A mudança automática segue registrada. `bin/sombra.sh:327`, `bin/sombra.sh:339`, `app/docs/GRADE-MESTRA.md:378` |
| O83 | D | A taxonomia E6 foi medida. A grade mantém este ID registrado, com andamento atual [nao verificado]. `app/docs/BACKLOG.md:1564`, `app/docs/GRADE-MESTRA.md:927` |
| O84 | A | `b93b05b05`. O juiz reconhece a forma posicional da ata e usa suas bordas para entrada e saída. `app/ponto/juiz_batida.py:247`, `app/ponto/juiz_batida.py:313`, `app/docs/BACKLOG.md:1563` |
| O85 | A | `237c9b168` + `80da23e69`. O fechamento inclui a passada dos dias órfãos, e o deploy da cura está registrado. `app/ponto/services/fechamento.py:1009`, `app/ponto/services/fechamento.py:1056`, `app/docs/RELATO-ARQUIVO.md:6999` |
| O86 | D | A taxonomia encaminhou parte dos casos para outras obras. A investigação das formas próprias da O86 segue registrada. `app/docs/BACKLOG.md:1553`, `app/docs/GRADE-MESTRA.md:929` |
| O87 | A | `dfb0418c6`. A validação do cadastro chama a guarda de intervalo dentro do turno. O passivo dos sete templates ficou registrado. `app/escala/models.py:353`, `app/escala/models.py:620`, `app/docs/RELATO-ARQUIVO.md:7002`, `app/docs/RELATO-ARQUIVO.md:6878` |
| O88 | D | Causa própria do pareamento, registrada para andar com a O86. `app/docs/BACKLOG.md:1551`, `app/docs/GRADE-MESTRA.md:930` |
| O89 | A | `96a8c0d72` + `d90b9338b`. O motor trabalha com cópias das batidas, e o smoke das passadas repetidas está registrado. `app/ponto/motor_calculo_v2.py:2489`, `app/ponto/motor_calculo_v2.py:2521`, `app/docs/RELATO-ARQUIVO.md:6706` |
| O90 | D | O placar ainda extrai o hash gravado do último push. A correção do renderizador segue registrada. `bin/tickets_placar.sh:32`, `app/docs/BACKLOG.md:1560`, `app/docs/GRADE-MESTRA.md:1226` |
| O91 | E | `c5337c0fa` e o RELATO registram encerramento pelo corte de não instalar. Pouso da instalação ou obra sucessora [nao verificado]. `app/docs/BACKLOG.md:1559`, `app/docs/RELATO-ARQUIVO.md:6621` |
| O92 | D | A alimentação em lote está presente para a tela. A grade registra os demais chamadores como pendentes. `app/ponto/services/espelho.py:1190`, `app/docs/GRADE-MESTRA.md:75` |
| O93 | A | `0a657eb06` + `acfa037f3`. O motor exige fim real para herdar o dia, e o RELATO registra a cura das duas portas. `app/ponto/motor_calculo_v2.py:2707`, `app/ponto/turnos.py:255`, `app/docs/RELATO-ARQUIVO.md:6263` |
| O94 | D | Cura de código registrada no ar. A decisão sobre o pagamento já gravado continua aguardando aval. `app/docs/BACKLOG.md:1556`, `app/docs/GRADE-MESTRA.md:933` |

## 07/12 12:04 · sessao d8d7bef40143 · INVENTARIO-PODA-CADASTRO-0712 · leitura · origem=Code

RESUMO: achado 75 | proximo: sessao aplica A/B | onde: A=24 B=15 C=1 D=23 E=12

| ID | classe | prova (commit + arquivo:linha, ou dona+lugar, ou dono/vez) | [nao verificado]
|---|---|---|
| O95 | A | `27c2dd85a` e `eb87a7c21` + resgate da saída após o pareamento, preservando a pausa em curso. `app/ponto/turnos.py:1091`, `app/ponto/turnos.py:1508` |
| O96 | D | Cadastro do limite de pausa fora da meta. O motor ainda declara o limite em constante. `app/docs/BACKLOG.md:1555`, `app/ponto/motor_calculo_v2.py:826` |
| O97 | E | O selo funcional existe. Commit de pouso citando O97 [nao verificado]. `app/colaboradores/tests/test_gate_disputa_isento.py:110`, `app/docs/BACKLOG.md:1421` |
| O98 | C | Dona da fatia de documentação: O98. Vez registrada no aval de 04/12 para o fim da sequência do ESMERIL-V2, após o disparo de 20/20. O glossário principal segue aguardando vaga. `app/docs/BACKLOG.md:1917`, `app/docs/PROMPTS.md:3509`, `app/docs/BACKLOG.md:1327` |
| O99 | B | PRIORIDADE-ESPELHO-VERDADE-E-TRES-CORTES, item 5. O corte encerrou a O99 e encaminhou os casos à lista do admin de Cadastro. `app/docs/BACKLOG.md:1420`, `app/docs/BACKLOG.md:2814` |
| O101 | E | A trilha estruturada está na cópia. Commit de pouso citando O101 [nao verificado]. `app/colaboradores/views.py:190`, `app/docs/BACKLOG.md:1418` |
| O102 | E | A classe do relógio de 10 px está na cópia. Commit de pouso citando O102 [nao verificado]. `app/static/css/hasner-ponto.css:600`, `app/docs/BACKLOG.md:1417` |
| O103 | E | A porta por dia está na cópia e a O105 recebeu o TXT residual. Commit de pouso da porta citando O103 [nao verificado]. `app/ponto/portas/celula.py:836`, `app/docs/BACKLOG.md:1416` |
| O104 | E | O emissor retroativo está na cópia. Commit de pouso citando O104 [nao verificado]. `app/ponto/management/commands/emitir_turno_aberto_retroativo.py:52`, `app/docs/BACKLOG.md:1415` |
| O105 | D | Aguarda decisão sobre substituir o TXT ou investigar `datas_falta`. `app/docs/BACKLOG.md:1414` |
| O106 | E | `ace162dea` registra o fechamento por medição. Pouso de implementação [nao verificado]. `app/docs/BACKLOG.md:1413`, `app/docs/RELATO-ARQUIVO.md:31261` |
| O107 | A | `6bde56bac` + início da sombra calculado pela duração medida, com guarda para medida ausente. `app/config/crons.py:245`, `app/config/crons.py:259`, `app/config/crons.py:350` |
| O108 | D | DIFF publicado e aplicação ainda sujeita a autorização. A previsão de pouso conjunto com a O9 consta no relato. `app/docs/BACKLOG.md:1411`, `app/docs/RELATO-ARQUIVO.md:28315` |
| O109 | B | O111 assumiu a pergunta no DIFF refeito. O relato registra que isso dispensa item próprio. `app/docs/RELATO-ARQUIVO.md:31253` |
| O110 | A | `90120fa6b` + função única de distância circular que preserva a fração. `app/escala/regua_defesa.py:398`, `app/docs/TICKETS.md:279` |
| O111 | A | `0488d42bc` + DIFF agrupado por `dia_da_jornada`. `app/ponto/management/commands/diff_calculador.py:214`, `app/docs/TICKETS.md:275` |
| O112 | A | `6bde56bac` + o push chama o script que atualiza e registra o topo do TICKETS. `bin/push.sh:8`, `bin/pos_push.sh:29` |
| O113 | E | Consulta em lote e contagens presentes. Commit de pouso citando O113 [nao verificado]. `app/colaboradores/services/situacional.py:155`, `app/core/management/commands/lavrar_placar_situacional.py:79`, `app/docs/BACKLOG.md:1406` |
| O114 | A | `a2e903e16` + DNA da célula com as chaves `hii2` e `hfi2`. `app/ponto/management/commands/gerar_celulas.py:29`, `app/docs/BACKLOG.md:1405` |
| O115 | B | S5b-CALCULADOR-ESCREVE entregou as três rubricas e o ancoramento por período. `app/docs/BACKLOG.md:1404`, `app/docs/RELATO-ARQUIVO.md:24247`, `app/docs/RELATO-ARQUIVO.md:24635` |
| O116 | B | S5b-CALCULADOR-ESCREVE incorporou a composição do mapa do motor e sua leitura pela lavratura. `app/docs/RELATO-ARQUIVO.md:24625`, `app/ponto/services/dia_pago.py:109` |
| O117 | E | O censo registrou zero casos e dispensou o corte. Entrega de implementação [nao verificado]. `app/docs/TICKETS.md:253`, `app/docs/GRADE-MESTRA.md:70` |
| O118 | A | `96beb8035` + sequência da grade construída com todas as pausas do dia. `app/escala/utils.py:1739`, `app/docs/BACKLOG.md:1401` |
| O119 | A | `801253ed4` + leitura e soma de todas as pausas no cálculo. `app/ponto/juiz_batida.py:126`, `app/ponto/juiz_batida.py:364`, `app/docs/BACKLOG.md:1394` |
| O120 | E | `14b1de9c8` registra a aplicação na competência 09. O script está na cópia e seu pouso pelo commit [nao verificado]. `bin/relavrar_o120_col221_09.py:74`, `app/docs/RELATO-ARQUIVO.md:23850` |
| O121 | D | A1 ganhou item próprio. A2 e A3 seguem no escopo da O121. `app/docs/BACKLOG.md:1192`, `app/docs/BACKLOG.md:1396` |
| O122 | A | `1d6cadf34` + restauração da barra de gestão e do quadro Atalhos na etapa 1. `app/templates/escala/tipos_lista.html:21`, `app/escala/views.py:108`, `app/docs/RELATO-ARQUIVO.md:50640` |
| O123 | D | A raia registra como pendente a prova de que as consultas ficam constantes entre N e 2N disputas. `app/docs/RELATO-CHAMADO-EM-RAIA.md:101`, `app/docs/BACKLOG.md:1398` |
| O124 | A | `4088657e8` + consumo do cadastro de tipos médicos e retirada de 15 campos da edição. `app/relatorios/views.py:285`, `app/core/views_config.py:490`, `app/docs/BACKLOG.md:1399` |
| O125 | D | A lista de Cadastro e a cobrança dos casos de Batida seguem abertas. `app/docs/BACKLOG.md:1400` |
| O126 | A | `c7b05d592` + os três leitores do flip recebem a assinatura de três valores. `app/ponto/services/flip_auto.py:201`, `app/ponto/services/flip_auto.py:215`, `app/ponto/services/flip_auto.py:290`, `app/docs/TICKETS.md:244` |
| O127 | D | O flip ainda monta os marcos pelo primeiro intervalo. `app/docs/BACKLOG.md:1390`, `app/ponto/services/flip_auto.py:218` |
| O128 | B | O122, etapa 1. O backlog vincula a saída da O128 à restauração da barra ou ao smoke da própria O122. `app/docs/BACKLOG.md:1387`, `app/docs/RELATO-ARQUIVO.md:50640` |
| O129 | D | A declaração dos 28 campos do wizard segue pendente, com dependência registrada na O127. `app/docs/BACKLOG.md:1388`, `app/docs/GRADE-MESTRA.md:69` |
| O130 | A | `62492b220` e `879fc7a26` + o compositor nomeia o marco que falta e o calendário exibe a frase no `title`. `app/ponto/services/dia_decidido.py:88`, `app/templates/colaboradores/partials/_calendario_grade.html:69`, `app/docs/RELATO-ARQUIVO.md:50910` |
| O131 | A | `d4af46e8d` + carregador plural de vínculos, usado pela entrada singular. `app/escala/alimentacao.py:107`, `app/escala/alimentacao.py:188`, `app/docs/RELATO-ARQUIVO.md:30056` |
| O132 | D | As pendências do filtro de amostras e do cálculo do p95 seguem registradas. `app/docs/BACKLOG.md:1568`, `bin/crons_duracao.py:43`, `bin/crons_duracao.py:50` |
| O133 | B | AUTO-CLEAR-NO-MARCO incorporou a retomada da O133. O corte posterior passou a execução ao VIGIA-DO-TMUX. `app/docs/BACKLOG.md:3240`, `app/docs/CORTES.md:640` |
| O134 | E | O registro do corte está concluído. Commit de pouso citando O134 [nao verificado]. `app/docs/CORTES.md:384`, `app/docs/BACKLOG.md:1570` |
| O135 | A | `48805bbf6` e `5d31530f8` + teto calculado a partir das famílias com parâmetro editável. `app/core/contratos_estruturais.py:1043`, `app/docs/CORTES.md:385` |
| O136 | D | A consulta ao juiz continua restrita ao ramo cujo rótulo já indica turno partido. `app/ponto/motor_calculo_v2.py:3961`, `app/docs/BACKLOG.md:1572` |
| O137 | B | O134 ESPINHA-ANTES-DA-UI. O backlog define o esmeril como parte do fechamento de cada família da O134. `app/docs/BACKLOG.md:1573` |
| O138 | D | A cura de origem segue registrada e o script ainda grava dados do Git no rodapé. `app/docs/BACKLOG.md:1575`, `bin/tickets_rodape.sh:63` |
| O139 | A | `bb0bd0fa4` + papel `prazo` no cadastro e selo de delegação presente. Os pousos de produto e instrumento constam na O221. `app/config/crons.py:2058`, `app/config/crons.py:2221`, `bin/tests/test_papel_prazo_nao_deriva.sh:68`, `app/docs/BACKLOG.md:1383` |
| O140 | A | `aa12ad699` + `furo_apurado` gravado na lavratura, com porta de preenchimento retroativo. `app/ponto/models.py:372`, `app/ponto/services/dia_pago.py:378`, `app/ponto/services/dia_pago.py:631`, `app/docs/RELATO-ARQUIVO.md:44176` |
| O141 | B | FLUXO 2 do fechamento assumiu as baixas de K4 e a definição de K6 após a entrega de K1. `app/docs/BACKLOG.md:1578`, `app/docs/RELATO-ARQUIVO.md:50985`, `app/docs/RELATO-ARQUIVO.md:50990` |
| O142 | A | `5bdf439ce` + o pareamento consulta o vínculo do próprio dia. Pouso conjunto registrado no relato. `app/ponto/turnos.py:1931`, `app/docs/TICKETS.md:212`, `app/docs/RELATO-ARQUIVO.md:37752` |
| O143 | D | Cadastro é o dono indicado. Seguem pendentes o censo de frota e a pauta administrativa com prazo. `app/docs/BACKLOG.md:1582` |
| O144 | D | Os dois leitores limitam a contagem ao dia atual no código. A prova por execução do relatório irmão segue pendente no backlog. `app/relatorios/views.py:211`, `app/relatorios/views.py:298`, `app/docs/BACKLOG.md:1583` |
| O145 | A | `32782d0d4` + a Gestão de HE lê as pontas reportadas pelo motor. `app/ponto/services/espelho.py:747`, `app/docs/TICKETS.md:193` |
| O146 | A | `cfd4ff830` e `ce212bb80` + campos de extra declarada na escala e consumo no motor. `app/escala/models.py:78`, `app/escala/models.py:83`, `app/ponto/motor_calculo_v2.py:1830`, `app/docs/RELATO-ARQUIVO.md:54183` |
| O147 | D | Medição do efeito financeiro pendente na competência exportada. `app/docs/BACKLOG.md:1584` |
| O148 | D | `90bc68d6f` cobre o item da foto contínua, com cron presente. O restante da obra conjunta de UI segue pendente. `app/config/crons.py:425`, `app/docs/BACKLOG.md:1585` |
| O149 | D | A entrega da lista administrativa de vínculos ainda consta como pendente. `app/docs/BACKLOG.md:1586` |
| O150 | E | O backlog registra o furo sem identificar o caso. Reprodução e dono atual [nao verificado]. `app/docs/BACKLOG.md:1587` |
| O151 | D | Julgamento dos chamados e retratação pela porta constam como encaixe ainda não iniciado. `app/docs/BACKLOG.md:1588` |
| O152 | B | O148 CALENDARIO DE FOLGAS é a dona da obra conjunta de UI, que inclui a busca da O152. `app/docs/BACKLOG.md:1585`, `app/docs/BACKLOG.md:1589` |
| O153 | D | Selo de autorização registrado como encaixe ainda não iniciado. `app/docs/BACKLOG.md:1596` |
| O154 | A | `a62593f78` + busca pelo mesmo rótulo canônico que a tela exibe. `app/escala/views.py:231`, `app/docs/RELATO-ARQUIVO.md:28970` |
| O155 | B | ESMERIL-SEM-DIAS-PREVISTOS incorpora explicitamente o selo `espelho_x_fechamento_dias`. `app/docs/BACKLOG.md:2261` |
| O156 | D | A soma dos minutos exibidos e a linha de folga trabalhada seguem pendentes na entrega conjunta de O27 e O33. `app/docs/BACKLOG.md:1592` |
| O157 | D | A migração do art. 130 para o catálogo segue pendente. A projeção ainda filtra por `falta`. `app/docs/BACKLOG.md:1593`, `app/ferias/models.py:144`, `app/ferias/models.py:148` |
| O158 | A | `4d8e37f86` + o selo exige que o marcador aponte para uma obra existente e aberta. `bin/tests/test_hook_nao_cobra_congelado.sh:119`, `bin/tests/test_hook_nao_cobra_congelado.sh:143`, `app/docs/BACKLOG.md:1594` |
| O159 | B | H06-FALTA-PELA-GRADE assumiu o cálculo da falta integral pelo previsto da grade, com rederivação em LEI-H12H06-B-A. `app/docs/BACKLOG.md:2061`, `app/docs/BACKLOG.md:2082`, `app/docs/BACKLOG.md:2085`, `app/chamados/services/materializacao.py:1072` |
| O160 | E | A guarda está no deploy. `32346df6e` menciona o título em um registro do relato. Commit de pouso citando O160 [nao verificado]. `bin/deploy.sh:101`, `app/docs/BACKLOG.md:1597` |
| O161 | D | UI-EDITAR-RAIZ entregou Editar na raiz. Copiar segue pendente para a raiz e aparece na linha filha. `app/docs/BACKLOG.md:1598`, `app/docs/BACKLOG.md:2140`, `app/templates/escala/tipos_lista.html:58`, `app/templates/escala/tipos_lista.html:92` |
| O162 | B | O30 F2 recebe explicitamente os dois ajustes de rótulo do drawer de Ausências. `app/docs/BACKLOG.md:1599` |
| O163 | B | O137 ESMERIL-NO-RASTRO é a dona do SEXTO-BANCO, com pouso nomeado para o esmeril de Ausência. `app/docs/BACKLOG.md:1600`, `app/docs/RELATO-ARQUIVO.md:33163` |
| O164 | B | CHAMADO-EM-RAIA, parte 1, contém a sequência C2, C3, C4 e C1. O pouso da raia foi registrado na O221. `app/docs/BACKLOG.md:1577`, `app/docs/BACKLOG.md:1601`, `app/docs/BACKLOG.md:1383` |
| O165 | D | Censo de dependências aberto em outubro. Há resposta parcial registrada e o fechamento do censo [nao verificado]. `app/docs/BACKLOG.md:1602`, `app/docs/PROMPTS.md:860` |
| O166 | B | O139 PAPEL-PRAZO é a dona indicada para a implementação do papel e a migração dos crons. `app/docs/BACKLOG.md:1603`, `app/docs/BACKLOG.md:1576` |
| O167 | A | `e7dcd9701` + os quatro cadastros usam o mixin de somente leitura. `app/ponto/admin.py:38`, `app/escala/admin.py:19`, `app/colaboradores/admin.py:33`, `app/colaboradores/admin.py:48`, `app/docs/RELATO-ARQUIVO.md:33165` |
| O168 | A | `d33c0a899` + o evento e a varredura consultam a guarda de conversa. A agenda ainda declara `--executar` e o zero de `CSF_RETRATADO` [nao verificado]. `app/ponto/services/cartorio.py:1273`, `app/ponto/management/commands/supra_juiz.py:218`, `app/config/crons.py:599` |
| O169 | A | `bede09aad` e `ca978f65d` + fechamento por lastro na célula do próprio dia e tratamento dos encerrados sem lastro. `app/ponto/services/cluster_espurio.py:53`, `app/ponto/services/cluster_espurio.py:88`, `app/ponto/management/commands/detectar_cluster_espurio.py:46` |
| O170 | D | Plano dos 12 ganchos registrado. A migração posterior ainda cita C1 da O170 como dependência. `app/docs/BACKLOG.md:1608`, `app/docs/BACKLOG.md:1689`, `app/docs/GRADE-MESTRA.md:662` |

## 07/12 12:03 · sessao cbeb156fdce2 · INVENTARIO-PODA-CADASTRO-0712 · leitura · origem=Code

RESUMO: achado 67 | proximo: sessao aplica A/B | onde: A=21 B=5 C=0 D=39 E=2

| ID | classe | prova (commit + arquivo:linha, ou dona+lugar, ou dono/vez) | [nao verificado]
|---|---|---|
| O171 | D | Dono ESTRUTURA. Falta conferir o gravado depois do primeiro evento. `app/docs/BACKLOG.md:1609`. Fora das raias da ordem vigente em `app/docs/BACKLOG.md:8` e `app/docs/BACKLOG.md:9`. |
| O172 | D | A data do dia ainda falta na composição da impressão. `app/docs/BACKLOG.md:1610`, `app/ponto/services/cartorio.py:498`. |
| O173 | D | O vermelho de outubro foi dado como resolvido. A verificação na direção ar → disco segue aberta. `app/docs/BACKLOG.md:1611`. |
| O174 | D | O backlog registra a diferença entre cron e worker e pede a documentação dos dois caminhos e do reload agendado. Pouso com o ID [nao verificado]. `app/docs/BACKLOG.md:1612`. |
| O175 | D | A remedição registrou a falta da guarda. O comando da cópia ainda chama `recompute_turnos` no intervalo inteiro. `app/docs/BACKLOG.md:1613`, `app/ponto/management/commands/materializar_turnos.py:24`. |
| O176 | D | A decisão registrada mantém a liberação por título e condiciona a retomada à reativação do fabricante. `app/docs/BACKLOG.md:2206`. |
| O177 | D | Falta a soma da segunda pausa nos dois caminhos de cálculo que ficaram fora da entrega de geometria. `app/docs/BACKLOG.md:1615`. |
| O178 | D | Continua aberta a definição de prazo e responsável pela leitura da pauta. `app/docs/BACKLOG.md:1616`. |
| O179 | E | A causa segue indeterminada entre ESTRUTURA e BATIDA. Dono, commit de cura e implementação [nao verificado]. `app/docs/BACKLOG.md:1617`. |
| O180 | D | Dono CADASTRO. A regeneração pelo DP depende de autorização. `app/docs/BACKLOG.md:1618`. |
| O181 | D | Dono ESTRUTURA. O contador está registrado e a trilha nominal continua pendente. `app/docs/BACKLOG.md:1619`. |
| O182 | A | `5eb61383f` e `2b7891ed0`. A porta da suíte chama `trava_teste.sh` em `bin/suite.sh:888`. O marco está registrado em `app/docs/RELATO-ARQUIVO.md:38151`. |
| O183 | D | `urgencia_declarada` está na árvore. A correção do estoque continua atribuída a ESTRUTURA e aguarda o DIFF e o apply. `app/chamados/juizes.py:2694`, `app/docs/BACKLOG.md:1621`. |
| O184 | B | Dona **CASA-ESCALA-E4**. O relato da obra registra a retirada de `minutos_previstos_periodo` com lápide, presente em `app/escala/utils.py:2267`. `app/docs/RELATO-ARQUIVO.md:50315`, `app/docs/RELATO-ARQUIVO.md:50318`. |
| O185 | D | O `--forcar` ficou para uma fatia própria após a passagem da O135 pela saída existente. `app/docs/BACKLOG.md:1623`. |
| O186 | D | O backlog registra fechamento e a chamada do selo está na árvore. Commit com O186 no anexo [nao verificado]. `app/docs/BACKLOG.md:1624`, `bin/pre-push.sh:16`. |
| O187 | D | O mapa de leitores está registrado na fila 2, com construção condicionada ao fechamento da matriz. `app/docs/BACKLOG.md:1625`. |
| O188 | D | O selo por chamada está registrado na fila 2, com ordem de aguardar o estrutural. `app/docs/BACKLOG.md:1626`. |
| O189 | D | A medição prometida está publicada. Commit com O189 no anexo [nao verificado]. `app/docs/BACKLOG.md:1627`, `app/docs/RELATO-ARQUIVO.md:37476`. |
| O190 | D | A chamada do núcleo pelo vigia ficou registrada na fila 2 para depois do CERT-AST. `app/docs/BACKLOG.md:1628`. |
| O191 | A | `fdd6f42cc` e `b9c7e68dd`. O montador consulta `realizado_do_dia` e trata o retorno sem turno em `app/escala/utils.py:2182` e `app/escala/utils.py:2195`. |
| O192 | B | Dona **CERT-AST**. O backlog atribui expressamente a correção da montagem ao pouso da CERT-AST. `app/docs/BACKLOG.md:1630`. |
| O193 | D | Instrumento com pouso próprio, previsto junto à janela do CERT-AST. Os dois trabalhos foram registrados como suspensos. `app/docs/BACKLOG.md:1631`, `app/docs/RELATO-ARQUIVO.md:35673`. |
| O194 | D | Dono ESTRUTURA. O teto da lavra está registrado como defeito separado, ainda por construir. `app/docs/BACKLOG.md:1632`. |
| O195 | A | `8fce49673` e `c8031f6d3`. A atribuição do dia usa o envelope em `app/ponto/turnos.py:255`, com caso de borda em `app/ponto/tests/test_o195_dia_do_turno_por_envelope.py:71`. A relavratura da 09 tem autorização separada em `app/docs/BACKLOG.md:1633`. |
| O196 | D | A ampliação da foto da porta de relavratura foi registrada sem construção. `app/docs/BACKLOG.md:1634`. |
| O197 | A | `faa783e1e`. O teto para faltas está em `app/ponto/services/fechamento.py:447`. A cobertura de futuro e de isenção está em `app/relatorios/tests/test_o197_futuro_nao_e_em_aberto.py:236` e `app/relatorios/tests/test_o197_futuro_nao_e_em_aberto.py:433`. |
| O198 | A | `2eb92a989`. A porta recusa falta em dia sem jornada em `app/ponto/precedencia.py:540`. O passivo ficou parado após o censo, conforme `app/docs/BACKLOG.md:1636`. |
| O200 | A | `d29b7f142`. O pino consulta `classificar_posicao` e `raio_do_posto` em `app/colaboradores/views.py:2590`. |
| O201 | D | A regra 2 do selo segue como questão de desenho na fila de instrumento. `app/docs/BACKLOG.md:1639`. |
| O202 | D | O cálculo dos pings ficou expressamente fora do escopo da O200 e registrado na fila 2. `app/docs/BACKLOG.md:1640`. |
| O203 | D | O caso de esvaziar a célula PROTEGE no mesmo commit está registrado como pendente do selo. `app/docs/BACKLOG.md:1641`. |
| O204 | A | `d2cf66065`. O leitor único de hora está em `app/api/hora_do_aparelho.py:98` e a validação em `app/api/hora_do_aparelho.py:124`. A linha do placar ficou em `DESCARTADAS-SEM-LEITOR`, em `app/docs/BACKLOG.md:1924`. |
| O205 | D | A verificação da árvore após a reversão ficou registrada, sem construção. `app/docs/BACKLOG.md:1643`. |
| O206 | A | `b5700cbb7` e `d6cadadb5`. A ação Cobrar está ligada no painel em `app/templates/chamados/partials/modal_fio.html:389`, com definição em `app/templates/chamados/partials/_js_cobranca.html:47`. |
| O207 | A | `353818c56`. O modo de início por data declarada está em `app/colaboradores/views_fase.py:23` e é aplicado em `app/colaboradores/views_fase.py:89`. |
| O209 | A | `212b25a7b`. O DIFF de frota pedido foi publicado em `app/docs/RELATO-ARQUIVO.md:34553`. A conferência da relavratura está registrada em `app/docs/RELATO-ARQUIVO.md:34516`. |
| O210 | D | A deriva do fechamento segue na fatia própria, com apply pendente no backlog e complementos atribuídos à O210. `app/docs/BACKLOG.md:1647`, `app/docs/BACKLOG.md:1231`. |
| O211 | A | `4adbbfff6` e `037ae7159`. O cadastro está em `app/core/models.py:119` e a régua consulta as aplicações por empresa em `app/core/regua_cct.py:253`. |
| O212 | D | A falta da FK foi contornada com dump completo. A correção do incremental segue registrada na fila 2. `app/docs/BACKLOG.md:1386`. |
| O213 | B | Dona **O306 — BUG-RESPOSTA-NAO-PERSISTE** para o censo pedido. O backlog registra que o censo foi entregue no trabalho da O306. `app/docs/BACKLOG.md:1648`, `app/docs/BACKLOG.md:1776`. |
| O214 | A | `bf83856d2` e `a28ca8cf3`. A recusa e a autorização em lote estão em `app/ponto/portas/he.py:317` e `app/ponto/portas/he.py:554`. A trava e o caso da pauta DP estão em `app/folha/porta_export.py:720` e `app/ponto/tests/test_o214_item4_dia_do_admin.py:299`. |
| O215 | D | A comparação dos dois TXTs está registrada como medição pendente na sombra, com decisão reservada ao solicitante. `app/docs/BACKLOG.md:1650`. |
| O216 | D | Falta republicar o número de entrada da L-103 após a cura da O195. `app/docs/BACKLOG.md:1651`. |
| O217 | B | Dona **O218 — BATERIA-DA-LAVRATURA**. O escopo da O218 inclui expressamente a cura na origem e a prova de ponto fixo. `app/docs/BACKLOG.md:1382`, `app/docs/BACKLOG.md:1652`. |
| O218 | A | `1b6d5d029` e `b43726155`. A bateria prova uma passada suficiente e igualdade entre uma e duas passadas em `app/ponto/tests/test_bateria_lavratura.py:169` e `app/ponto/tests/test_bateria_lavratura.py:193`. |
| O219 | A | `d20a0e452` e `1ceed412b`. A versão declarada entra na impressão em `app/ponto/services/cartorio.py:162` e `app/ponto/services/cartorio.py:527`. O TXT novo da 09 e a pauta DP foram registrados como ato separado em `app/docs/BACKLOG.md:1365`. |
| O220 | A | `cd37557ae`. A transferência das histórias está identificada em `app/docs/LAPIDES.md:3`, com o resultado da redução registrado em `app/docs/BACKLOG.md:1384`. |
| O221 | A | `bb0bd0fa4`, `d06253074` e `52bfc524b`. O cadastro de papéis está em `app/config/crons.py:2158`, o selo em `bin/tests/test_papel_prazo_nao_deriva.sh:68` e o comando da raia de chamados em `app/chamados/management/commands/reconciliar_chamados.py:1`. |
| O222 | A | `b92cbc7f2`. `julgar_colab` relê o dia após a emissão no mesmo ato em `app/ponto/services/cartorio.py:1136` e `app/ponto/services/cartorio.py:1142`. |
| O223 | A | `ae775a7b0` e `04392fe41`. O formulário da aplicação está em `app/core/views_config.py:390`, a gravação do regime em `app/colaboradores/views.py:538` e o censo de escritores em `app/core/tests/test_o223_porta_humana_da_aplicacao.py:219`. |
| O224 | A | `9cf555923` e `0093834b1`. As histórias movidas estão em `app/docs/LAPIDES.md:23`. As tabelas de consulta estão em `app/docs/JUIZES.md:17` e `app/docs/CRONS.md:19`. |
| O225 | D | A tag sem chamador segue registrada como achado do pouso A da O211, na fila de instrumento ou UI conforme a cura. `app/docs/BACKLOG.md:1380`. |
| O226 | D | O censo dos leitores dos dois predicados segue pendente na fila de instrumento. `app/docs/BACKLOG.md:1379`. |
| O227 | D | A recusa da leitura segue registrada na fila de instrumento posterior à O211. `app/docs/BACKLOG.md:1378`. |
| O228 | A | `cb6cd3425`, `31fce87c5` e `c1d3a6e49`. Os censos de célula e turno estão em `bin/esmeril_celula_censo.py:153` e `bin/esmeril_turno_censo.py:258`. O pareador recebe o envelope do chamador em `app/ponto/turnos.py:1178`. |
| O229 | D | Os sete achados ficaram em fila própria, com donos distintos por caso, sem início registrado. `app/docs/BACKLOG.md:1649`. |
| O230 | D | `e38d4039b` comprova o primeiro pouso, com a sonda na árvore. O segundo pouso e o selo prometido seguem sem prova [nao verificado]. `bin/sonda_leitura.sh:17`, `app/docs/BACKLOG.md:1653`. |
| O231 | B | Dona **LASTRO-PARTE-2**. O backlog passa o fechamento ao reconciliador e atribui ao comando a função de vigia. O comando usa o mesmo resultado de `julgar` para imprimir e vigiar. `app/docs/BACKLOG.md:2042`, `app/ponto/management/commands/fechar_cobranca_com_lastro.py:53`, `app/ponto/management/commands/fechar_cobranca_com_lastro.py:77`. |
| O232 | A | `c7b8bfdb2` e `a5ae50138`. O juiz da pausa e a guarda que aproveita a saída posicional estão em `app/ponto/turnos.py:898` e `app/ponto/turnos.py:1053`. |
| O233 | D | O contador de item aberto sem commit foi destinado ao segundo pouso da O230. O medidor presente conta a idade do commit à frente. A entrega do contador pedido [nao verificado]. `app/docs/BACKLOG.md:1655`, `bin/raias_estado.py:123`. |
| O234 | D | O selo que deve recusar contagem vencida está registrado na fila de instrumento, sem cura registrada. `app/docs/BACKLOG.md:1370`. |
| O235 | D | O conflito entre o rótulo e o valor que o wizard grava foi medido. A posição após a O207 era da raia de outubro. `app/docs/BACKLOG.md:1656`, `app/escala/services/cadastro_tipo.py:246`. |
| O236 | D | Falta abrir a retenção por motivo. A referência é `motivos_retencao_celula`, indicada em `app/docs/BACKLOG.md:1371`. |
| O237 | D | O censo das três cópias foi feito. A migração dos scripts e o selo seguem pendentes. `app/docs/BACKLOG.md:1372`. |
| O238 | D | A O219 recebeu o item sobre a leitura da mudança de valor. O item da trilha com modelo incorreto segue registrado em aberto. `app/docs/BACKLOG.md:1373`. |
| O239 | E | O diagnóstico foi registrado. O caminho e o dono das duas escritas, assim como um commit de cura, seguem [nao verificado]. `app/docs/BACKLOG.md:1374`. |

## 07/12 12:03 · sessao d247318eabc0 · INVENTARIO-PODA-CADASTRO-0712 · leitura · origem=Code

RESUMO: achado 43 | proximo: sessao aplica A/B | onde: A=29 B=14 C=2 D=42 E=0

| ID | classe | prova (commit + arquivo:linha, ou dona+lugar, ou dono/vez) | [nao verificado]
|---|---|---|
| O240 | D | Correção do veredito da suíte registrada na fila de instrumento. `app/docs/BACKLOG.md:1375` |
| O241 | D | Medição dos 7+7 commits registrada para decidir o destino das duas raias. `app/docs/BACKLOG.md:1376` |
| O242 | D | Medição e correção do selo da corrente aguardam pouso próprio de instrumento. `app/docs/BACKLOG.md:1377` |
| O243 | C | A liberação cabe ao responsável pelo aval. A ordem vigente marca `PAREI` até os contratos chegarem a 20/20 e haver liberação. `app/docs/BACKLOG.md:9`, `app/docs/BACKLOG.md:838`, `app/docs/BACKLOG.md:1657` |
| O244 | D | Documentação dos contratos por família registrada, com gatilho de 20/20. `app/docs/BACKLOG.md:1659` |
| O245 | D | `0bfbb7f60` cobre a camada de cobertura do mapa. O diagrama completo segue condicionado a 20/20. `app/docs/BACKLOG.md:926`, `app/docs/BACKLOG.md:1660` |
| O246 | D | Backfill registrado atrás da O48, do RECALC-09 e da O219. `app/docs/BACKLOG.md:1661` |
| O247 | A | `fb3f6ad98`. Pareador lê `batidas_apuraveis` e o tripwire cobre o universo. `app/ponto/management/commands/reconciliar_fantasmas.py:96`, `bin/tests/test_esmeril_batida_censo.sh:46`, `app/docs/BACKLOG.md:1662` |
| O248 | B | O258, CHAMADO-X-JUIZ-EM-PARALELO, absorve o juiz do dia encerrado no item 1. `app/docs/BACKLOG.md:1663`, `app/docs/BACKLOG.md:1671` |
| O249 | B | O258, CHAMADO-X-JUIZ-EM-PARALELO, absorve o juiz do par completo como complemento. `app/docs/BACKLOG.md:1664`, `app/docs/BACKLOG.md:1671` |
| O250 | A | `30d48a4d9`. Leitor da declaração por raia integrado ao gerador de estado. `bin/raias_estado.py:89`, `bin/gerar_estado.py:216`, `app/docs/TICKETS.md:172` |
| O251 | D | Prévia e campo de cadastro seguem registrados em duas frentes, com DIFF e reversão para o cadastro. `app/docs/BACKLOG.md:1666` |
| O252 | B | O141 assumiu o crivo do botão, O48 passo 5 assumiu a migração, e FLUXO 2 M1 assumiu a baixa do carimbo como conforme. `app/docs/BACKLOG.md:1578`, `app/docs/BACKLOG.md:477`, `app/docs/RELATO-ARQUIVO.md:50935`, `app/core/juizes.py:546` |
| O253 | B | O256, UI-RETRATO-TRIAGEM, substitui o aval anterior e absorve a parte entregue na E1. `app/docs/BACKLOG.md:1250`, `app/docs/BACKLOG.md:1668` |
| O254 | A | `27c1b4f6a` e `850d4eecb`. Leitor registrado no contrato de batida e tratamento do furo só de pausa na retenção. `app/core/contratos_estruturais.py:380`, `app/folha/export.py:1238`, `app/docs/TICKETS.md:164`, `app/docs/TICKETS.md:167` |
| O255 | A | `4242f1ddc`. O hook obtém o próximo item pelo marcador. `bin/hook_stop_fila1.py:368`, `app/docs/BACKLOG.md:1249` |
| O256 | C | Dona da construção é a raia de UI. O despacho de 05/12 registra a fatia do próximo responsável por dia, com vez depois da espinha. `app/docs/BACKLOG.md:1250`, `app/docs/RELATO.md:239` |
| O257 | B | CONTRATOS-RESTANTES-E1-E2-FOLHA-K6 assumiu a autoridade e os leitores de `gerar_celulas`, incluindo o ramo de holerite no K9. `app/docs/BACKLOG.md:1690`, `app/docs/CORTES.md:427` |
| O258 | D | `f1249fa83` cobre o item 1. A própria linha mantém o item 2 e os predicados restantes como pendentes. `app/docs/BACKLOG.md:1671` |
| O259 | A | `7834b94d1` e `649a9e7b5`. Autoridade do cálculo do par declarada e pendentes da família baixados. `app/core/juizes.py:1221`, `app/core/juizes.py:1301`, `app/docs/BACKLOG.md:1672` |
| O260 | A | `c2ab8cf58`. Retorno de `motivos_retencao_celula` respeita `com_dias=True`. `app/folha/export.py:1332`, `app/folha/export.py:1334`, `app/docs/TICKETS.md:161` |
| O261 | A | `bc37d1c60`. Marco de fechamento e elo do vigia com `--alarme-passivo` na árvore. `app/docs/BACKLOG.md:1677`, `app/config/crons.py:1774` |
| O262 | A | `3bf5337ec`. A declaração da família escala tem teste e exceção registrados na matriz. `app/core/contratos_estruturais.py:449`, `app/docs/BACKLOG.md:1730` |
| O263 | A | `5d157d1f4`. O desconto do intervalo está no cálculo comum do noturno. `app/ponto/motor_calculo_v2.py:1105`, `app/docs/BACKLOG.md:1731` |
| O264 | B | O277, SDF-FERIADO-SEM-DOBRA, recebeu o resíduo após o corte que cancelou a cura anterior. `app/docs/BACKLOG.md:1733`, `app/docs/BACKLOG.md:1746` |
| O265 | B | O48, FECHAMENTO-ONLINE, passo 6. O corte põe a atualização da foto pelo dia encerrado nesse passo. `app/docs/PROMPTS.md:1214`, `app/docs/BACKLOG.md:1497`, `app/docs/BACKLOG.md:1734` |
| O266 | B | CONTRATOS-RESTANTES-E1-E2-FOLHA-K6, itens E1/E2. Os cortes atribuem as duas autoridades à CASA-ESCALA-E5 e à CASA-ESCALA-E4. `app/docs/BACKLOG.md:1690`, `app/docs/CORTES.md:435`, `app/docs/CORTES.md:438` |
| O267 | B | O256, UI-RETRATO-TRIAGEM, etapa E2. O corte atribui à E2 a coluna que conta os dias que seguram a folha. `app/docs/PROMPTS.md:1217`, `app/docs/BACKLOG.md:1250`, `app/docs/BACKLOG.md:1736` |
| O268 | B | O258, CHAMADO-X-JUIZ-EM-PARALELO, item 3. O corte põe os três juízes de instante nesse item. `app/docs/PROMPTS.md:1216`, `app/docs/BACKLOG.md:1671`, `app/docs/BACKLOG.md:1737` |
| O269 | D | Relavra da 09 registrada com prova do retrato, DIFF, reversão e autorização para aplicar. Aplicação [nao verificado]. `app/docs/BACKLOG.md:1738`, `app/docs/RELATO.md:5209` |
| O270 | D | Registrada atrás da O263-FT. O motor comercial ainda condiciona o trecho à duração superior a seis horas. `app/docs/BACKLOG.md:1739`, `app/ponto/motor_calculo_v2.py:3538` |
| O271 | A | `7ea7d4028`. O comercial chama a régua comum de pontualidade. `app/ponto/motor_calculo_v2.py:3600`, `app/docs/RELATO-ARQUIVO.md:1569` |
| O272 | A | `aad64415a`. Recorte dos intervalos pela janela efetiva do turno. `app/ponto/motor_calculo_v2.py:2098`, `app/docs/BACKLOG.md:1741` |
| O273 | A | `d9a32f552`. A porta marca a recusa de sistema como revogada. O acervo de revogações ficou para o cron. `app/ponto/portas/he.py:461`, `app/docs/BACKLOG.md:1742` |
| O274 | D | Correção do alvo do fio no drawer registrada na fila de UI, com smoke de clique pendente. `app/docs/BACKLOG.md:1743` |
| O275 | D | Obra interrompida. O corte posterior mantém a necessidade de aval próprio e os pré-requisitos de retomada. `app/docs/BACKLOG.md:1744`, `app/docs/CORTES.md:276` |
| O276 | B | R1-H-PORTAO-DE-26H é a entrega sob outro nome, com o teto do dia no pareador. `app/docs/RELATO-ARQUIVO.md:46507`, `app/ponto/turnos.py:1440` |
| O277 | D | O lado SDF depende do pouso da O275 para ler o flag. `app/docs/BACKLOG.md:1746` |
| O278 | A | `587a55d57`. O hook julga o fechamento pela coluna de estado e pelo tachado da descrição. `bin/hook_stop_fila1.py:156`, `app/docs/BACKLOG.md:1747` |
| O279 | D | Religamento registrado e parado na decisão sobre a forma de execução. `app/docs/BACKLOG.md:1748`, `app/docs/GRADE-MESTRA.md:405` |
| O280 | D | `2d8bfd1f8` comprova o pouso do módulo. A troca do motor prevista pela obra segue parada no portão e no aval. `app/ponto/calculador/periodo.py:334`, `app/docs/BACKLOG.md:1749`, `app/docs/GRADE-MESTRA.md:1850` |
| O281 | D | A medição do bloco A permanece registrada como leitura antiga. A transferência para O280 cobre o bloco B. `app/docs/BACKLOG.md:1751`, `app/docs/GRADE-MESTRA.md:235` |
| O282 | D | Construção depende da medição do item A3 da O281. `app/docs/BACKLOG.md:1752` |
| O283 | D | O selo das duas cascas depende da O274 e da correção dos destinos nos hosts. `app/docs/BACKLOG.md:1753`, `app/docs/GRADE-MESTRA.md:406` |
| O284 | A | `8c545a89f`. Job do espelho e deduplicação do pedido em curso. A parte de consultas foi atribuída à O280. `app/relatorios/lote_espelho.py:98`, `app/docs/BACKLOG.md:1754`, `app/docs/TICKETS.md:135` |
| O285 | D | Suporte a `--lido` registrado. O script de simulação ainda chama `--recalcular`. `app/docs/BACKLOG.md:1755`, `bin/simular_folha.sh:73` |
| O286 | A | `ba2892190`. A sombra está configurada para o host `sombra_db`. `app/config/settings/sombra.py:47`, `app/docs/RELATO-ARQUIVO.md:1551` |
| O287 | B | O280, MOTOR-V3-UM-PERIODO, é a dona do esmeril adversarial da V3. `app/docs/BACKLOG.md:1757` |
| O288 | A | `bb3e47f20`. A rubrica 8069 compara a soma de atraso e saída antecipada. `app/relatorios/cartao_pela_celula.py:261`, `app/docs/BACKLOG.md:1758` |
| O289 | A | `691f1a35d`. A sétima testemunha devolve um motivo explícito quando a medição falha. `app/folha/porta_export.py:85`, `app/docs/BACKLOG.md:1759` |
| O290 | A | `53872a001`. O selo agrega os campos `_nao_medido` pelos motivos retornados. `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:262`, `app/docs/BACKLOG.md:1760` |
| O291 | B | O292, FALHAS-SOMA-NUMERO-DA-COMPETENCIA, incorporou a correção documental no mesmo commit. `app/docs/BACKLOG.md:1761`, `app/docs/RELATO-ARQUIVO.md:1445` |
| O292 | A | `2613da74a`. O portão separa `falhas_proprias` de `falhas_da_competencia`. `app/folha/porta_export.py:798`, `app/docs/BACKLOG.md:1762` |
| O293 | D | A separação no snapshot segue aberta. O registro ainda grava a soma. `app/docs/BACKLOG.md:1763`, `app/folha/porta_export.py:817` |
| O294 | D | Investigação da alteração do TXT da 09 aguarda leitura da trilha e decisão sobre Pauta DP. `app/docs/BACKLOG.md:1764`, `app/docs/GRADE-MESTRA.md:409` |
| O295 | A | `579d40d36`. O detector casa tokens sem distinção de caixa e valida a forma do achado. `bin/nome_no_texto.py:74`, `bin/nome_no_texto.py:86`, `app/docs/BACKLOG.md:1765` |
| O296 | D | A correção dos comentários segue aberta, com aval específico pendente para o sítio protegido. `app/docs/BACKLOG.md:1766`, `app/docs/RELATO.md:5298` |
| O297 | D | Vigia da retenção segue registrado. `5fdb03e50` cobre o complemento de Stop e commit. `app/docs/BACKLOG.md:1767`, `app/docs/RELATO-ARQUIVO.md:50628` |
| O298 | D | Guarda da medição declarada segue registrada após correções parciais. `app/docs/BACKLOG.md:1768`, `app/docs/GRADE-MESTRA.md:412` |
| O299 | D | O leitor do topo ainda busca marcas na prosa. `app/docs/BACKLOG.md:1769`, `bin/gerar_backlog_topo.py:30` |
| O300 | D | Alimentação da régua e do feriado registrada para o passo 5 da O280. `app/docs/BACKLOG.md:1770` |
| O301 | D | Guarda de unicidade das chaves de `CASOS` registrada na fila de instrumento. `app/docs/BACKLOG.md:1771`, `app/docs/GRADE-MESTRA.md:414` |
| O302 | D | Identificação e atribuição de responsável à suíte órfã registradas na fila de instrumento. `app/docs/BACKLOG.md:1772` |
| O303 | D | Selo do invariante de `sem_carimbo` registrado na fila de instrumento. `app/docs/BACKLOG.md:1773` |
| O304 | D | Deduplicação da pontualidade espera o aval da reancoragem. `app/docs/BACKLOG.md:1774` |
| O305 | D | Correção das referências registrada para o próximo toque em `periodo.py`. `app/docs/BACKLOG.md:1775` |
| O306 | A | `4ae5d677a`. A cura da escolha do marco está em `entrada_de_marco`. `app/chamados/juizes.py:600`, `app/docs/TICKETS.md:123` |
| O307 | A | `5b52ff7f0`. O rodapé distingue o estado em curso do caderno encerrado. `app/templates/relatorios/_lote_espelho_progresso.html:73`, `app/templates/relatorios/_lote_espelho_progresso.html:79`, `app/docs/BACKLOG.md:1777` |
| O308 | D | Correção do contexto do vínculo segue aberta. O registro de dezembro trata a volta ao contexto em obra própria. `app/docs/BACKLOG.md:1778`, `app/docs/BACKLOG.md:2842` |
| O309 | A | `5b52ff7f0`. A tela explica a queda ao piso legal e mostra o alerta no escopo do empate. `app/templates/core/config/aplicacoes.html:48`, `app/templates/core/config/aplicacoes.html:67`, `app/docs/BACKLOG.md:1779` |
| O310 | A | `5b52ff7f0` levou “O que fazer” ao cabeçalho. `3ea519d7f` entregou a lente. `app/templates/colaboradores/partials/painel_colaborador.html:26`, `app/folha/views_retrato.py:492`, `app/docs/BACKLOG.md:1789` |
| O311 | D | Push nativo e cobrança de disputa seguem abertos na fila de UI. `app/docs/BACKLOG.md:1781` |
| O312 | D | Falta o caso sintético de HE para o smoke da O214. `app/docs/BACKLOG.md:1782` |
| O313 | A | `077ffaa49`. O medidor de obras interrompidas está integrado ao gerador de estado. `bin/interrompidas_estado.py:85`, `bin/gerar_estado.py:237`, `app/docs/TICKETS.md:129` |
| O314 | D | Medição de possível cobrança em dobro segue aberta. `app/docs/BACKLOG.md:1784`, `app/docs/GRADE-MESTRA.md:237` |
| O315 | D | Recorte da mensagem para a classe P segue registrado como aberto. `app/docs/BACKLOG.md:1785`, `app/docs/GRADE-MESTRA.md:1034` |
| O316 | D | Entregas parciais documentadas. O item I17 segue retido até a troca do motor. `app/docs/BACKLOG.md:1786`, `app/docs/RELATO-ARQUIVO.md:362` |
| O317 | B | O261, BUG-FIO-MORTO-CHAMADO, incorpora o passivo pela porta como item 2. `app/docs/BACKLOG.md:188`, `app/docs/BACKLOG.md:1796` |
| O318 | A | `7678542a6` e `bcc8a8ba9`. O card usa a resposta da porta para ocultar o formulário quando o caso está em regularização. `app/chamados/services/declaracao_texto.py:536`, `app/templates/chamados/partials/_card_atendimento.html:222` |
| O319 | D | Smoke de gravação separado, registrado com dependências da O317 e da O318. `app/docs/BACKLOG.md:1802` |
| O320 | A | `fade91bd6`. Comando e serviço da pauta de discordantes por dono presentes. A reconciliação do universo em produção segue [nao verificado]. `app/ponto/management/commands/pautas_discordantes.py:56`, `app/ponto/services/pautas_dos_discordantes.py:168`, `app/docs/RELATO-ARQUIVO.md:44074` |
| O322 | A | `f2375ab00`. Os dois portões do cartório verificam o afastamento antes de cobrar. `app/ponto/services/cartorio.py:1944`, `app/ponto/services/cartorio.py:1996` |
| O323 | A | `e876a6e27`. Campo editável na tela e gravação com trilha de auditoria. `app/templates/core/config/sindicato_form.html:98`, `app/core/views_config.py:300`, `app/core/views_config.py:255`, `app/docs/TICKETS.md:120` |
| O324 | D | O placar ainda conta erro de interpretação do juiz como falha. `app/docs/BACKLOG.md:1843`, `eval/juiz.py:331` |
| O325 | D | ESTRUTURA é a dona registrada na fila histórica. A ordem vigente não tem posição para a obra. `app/docs/BACKLOG.md:1844`, `app/docs/BACKLOG.md:9` |
| O326 | D | Campo próprio de nascimento e migração seguem registrados como pendentes. `app/docs/BACKLOG.md:1845`, `app/docs/GRADE-MESTRA.md:426` |
| O327 | D | A competência 10 segue com a trava de ancoramento registrada. A baixa de novembro cobre a fatia O327-C11-93. `app/docs/BACKLOG.md:1846`, `app/docs/BACKLOG.md:1847` |

## 07/12 12:02 · sessao 7b586e26dd88 · - · - · origem=Ronald (tmux)

O240–O269 somam A=9, B=11, C=2, D=8, E=0.

| ID | Classe | Prova |
|---|---|---|
| O240 | D | Correção do veredito da suíte registrada na fila de instrumento. `app/docs/BACKLOG.md:1375` |
| O241 | D | Leitura dos commits das duas raias ainda pendente no registro. `app/docs/BACKLOG.md:1376` |
| O242 | D | Correção do selo registrada na fila de instrumento. `app/docs/BACKLOG.md:1377` |
| O243 | C | ESMERIL, na raia `PAREI` da ordem vigente, com gatilho 20/20. `app/docs/BACKLOG.md:9`, `app/docs/BACKLOG.md:1657` |
| O244 | D | Documentos das famílias registrados para o gatilho 20/20. `app/docs/BACKLOG.md:1659` |
| O245 | D | Cobertura é a camada entregue. Leis, obras e camadas visuais seguem no gatilho 20/20. `app/docs/BACKLOG.md:926`, `app/docs/BACKLOG.md:1660` |
| O246 | D | Backfill de folga registrado, ainda por construir. `app/docs/BACKLOG.md:1661` |
| O247 | A | `fb3f6ad98`, filtro comum com janela opcional e guarda da leitura crua. `app/ponto/turnos.py:2997`, `bin/esmeril_batida_censo.py:281`, `app/docs/BACKLOG.md:1662` |
| O248 | B | O258 CHAMADO-X-JUIZ-EM-PARALELO absorve o juiz do dia encerrado. `app/docs/BACKLOG.md:1663`, `app/docs/BACKLOG.md:1671` |
| O249 | B | O258 CHAMADO-X-JUIZ-EM-PARALELO absorve o juiz do par completo. `app/docs/BACKLOG.md:1664`, `app/docs/BACKLOG.md:1671` |
| O250 | A | `30d48a4d9`, medidor de raias lido pelo gerador de estado. `bin/raias_estado.py:89`, `bin/gerar_estado.py:216`, `app/docs/RELATO-ARQUIVO.md:39292` |
| O251 | D | Prévia e campo de cadastro na fila de UI histórica, atrás da O207. `app/docs/BACKLOG.md:1666` |
| O252 | B | O141 recebe o crivo do botão, O48 passo 5 recebe a migração do crivo 375, e FLUXO 2 M1 dá a baixa CONFORME. `app/docs/BACKLOG.md:1578`, `app/docs/BACKLOG.md:477`, `app/docs/RELATO-ARQUIVO.md:50935` |
| O253 | B | O256 UI-RETRATO-TRIAGEM absorve a parte feita da E1. `app/docs/BACKLOG.md:1250`, `app/docs/BACKLOG.md:1668` |
| O254 | A | `27c1b4f6a` e `850d4eecb`, leitor do contrato e retenção que consulta `periodos_do_dia`. `app/ponto/tests/test_contract_juiz_batida.py:159`, `app/folha/export.py:1272`, `app/docs/RELATO-ARQUIVO.md:1010`, `app/docs/BACKLOG.md:1669` |
| O255 | A | `4242f1ddc`, `_proximo_da_fila` lê o marcador. `bin/hook_stop_fila1.py:368`, `app/docs/BACKLOG.md:1249` |
| O256 | C | UI, depois da espinha, com aval de registro em 05/12. `app/docs/RELATO.md:239`, `app/docs/PROMPTS.md:3547` |
| O257 | B | CONTRATOS-RESTANTES-E1-E2-FOLHA-K6 recebe a autoridade e a migração dos leitores de `gerar_celulas`. `app/docs/BACKLOG.md:1690`, `app/docs/CORTES.md:427` |
| O258 | B | CADEIA-DO-CONTRATO-20 é a dona nomeada da célula `chamado × um juiz por pergunta`. O censo dos crons segue em VARREDURA-VIRA-EVENTO-24-CRONS e o item 2 em PAR-RELAMPAGO-PELO-TURNO. `app/docs/RELATO.md:1021`, `app/docs/BACKLOG.md:1689`, `app/docs/BACKLOG.md:1870` |
| O259 | A | `649a9e7b5`, autoridade do par declarada e lista de pendentes vazia. `app/core/juizes.py:1221`, `app/core/juizes.py:1301`, `app/docs/RELATO-ARQUIVO.md:42964` |
| O260 | A | `c2ab8cf58`, retorno em par quando `com_dias=True`. `app/folha/export.py:1332`, `app/folha/export.py:1334`, `app/docs/RELATO-ARQUIVO.md:43083` |
| O261 | A | `bc37d1c60`, alarme passivo no elo do vigia. `app/config/crons.py:1774`, `app/chamados/management/commands/vigiar_fio_morto.py:215`, `app/docs/BACKLOG.md:1677` |
| O262 | A | `3bf5337ec`, contrato da família escala declara a exceção. `app/core/contratos_estruturais.py:451`, `app/docs/BACKLOG.md:1730` |
| O263 | A | `5d157d1f4`, desconto do intervalo no cálculo noturno comum e leitores comercial e partido. `app/ponto/motor_calculo_v2.py:1105`, `app/ponto/motor_calculo_v2.py:3208`, `app/ponto/motor_calculo_v2.py:3555`, `app/docs/BACKLOG.md:1731` |
| O264 | B | O277 SDF-FERIADO-SEM-DOBRA assume a correção do intermitente após o corte do DP. `app/docs/BACKLOG.md:1746`, `app/docs/RELATO-ARQUIVO.md:737` |
| O265 | B | O48 FECHAMENTO-ONLINE passo 6 recebe o desenho da foto. `app/docs/PROMPTS.md:1214`, `app/docs/BACKLOG.md:1497` |
| O266 | B | CONTRATOS-RESTANTES-E1-E2-FOLHA-K6 recebe os dois juízes de vínculo, detalhados em CASA-ESCALA-E5 e E4. `app/docs/BACKLOG.md:1690`, `app/docs/CORTES.md:435`, `app/docs/CORTES.md:438` |
| O267 | B | O256 UI-RETRATO-TRIAGEM E2 recebe a coluna e sua fonte. `app/docs/BACKLOG.md:1250`, `app/docs/PROMPTS.md:1217` |
| O268 | B | O258 CHAMADO-X-JUIZ-EM-PARALELO item 3 recebe os três juízes. `app/docs/RELATO-ARQUIVO.md:919`, `app/docs/PROMPTS.md:1216` |
| O269 | D | Relavratura da competência exportada depende de autorização própria. `app/docs/BACKLOG.md:1738`, `app/docs/RELATO.md:5209` |

## 07/12 12:02 · sessao 73a3036fff39 · - · - · origem=Ronald (tmux)

O146–O170: A=6 B=7 C=0 D=10 E=2. A ordem vigente está em `app/docs/BACKLOG.md:8`, `:9` e `:1991`.

| ID | Classe | Prova |
|---|---|---|
| O146 | A | `cfd4ff830` e `ce212bb80`, pouso registrado em `app/docs/RELATO-ARQUIVO.md:54183`. Cadastro em `app/escala/models.py:78` e `:83`, motor em `app/ponto/motor_calculo_v2.py:1830`. |
| O147 | D | Encaixe parado na competência exportada, medição pendente em `app/docs/BACKLOG.md:1584`. |
| O148 | D | `90bc68d6f` cobre a foto contínua, com cron em `app/config/crons.py:425`. O restante consta como não começado em `app/docs/BACKLOG.md:1585`. |
| O149 | D | Lista administrativa ainda não iniciada em `app/docs/BACKLOG.md:1586`. |
| O150 | E | `app/docs/BACKLOG.md:1587` registra o furo sem identificar o caso. Reprodução e dona atual [nao verificado]. |
| O151 | D | Encaixe para julgar os chamados, registrado como não começado em `app/docs/BACKLOG.md:1588`. |
| O152 | B | **O148** é a dona da obra conjunta de UI do calendário, com a busca da O152, explicitada em `app/docs/BACKLOG.md:1585` e `:1589`. |
| O153 | D | Encaixe para o selo de autorização, registrado como não começado em `app/docs/BACKLOG.md:1596`. |
| O154 | A | `a62593f78`, pouso conjunto registrado em `app/docs/RELATO-ARQUIVO.md:28970` e `:28980`. Busca pelo rótulo canônico em `app/escala/views.py:231`. |
| O155 | B | **ESMERIL-SEM-DIAS-PREVISTOS** incorpora explicitamente o selo da O155 em `app/docs/BACKLOG.md:2261`. |
| O156 | D | A entrega conjunta da O27 e O33 é a própria O156 e está registrada como não começada em `app/docs/BACKLOG.md:1592`. |
| O157 | D | `app/docs/BACKLOG.md:1593` registra a mudança pendente. O leitor ainda filtra apenas `falta` em `app/ferias/models.py:144` e `:148`. |
| O158 | A | `4d8e37f86`, fechamento em `app/docs/BACKLOG.md:1594`. Selo consulta a autoridade em `bin/tests/test_hook_nao_cobra_congelado.sh:119` e exige os vereditos em `:143`. |
| O159 | B | **H06-FALTA-PELA-GRADE** assume a troca dos 720 fixos pelo previsto da grade, `app/docs/BACKLOG.md:2061` e `:2082`, com DIFF e rederivação em **LEI-H12H06-B-A**, `app/docs/BACKLOG.md:2085`. A origem corrigida está em `app/chamados/services/materializacao.py:1072` e `app/ponto/models.py:758`. |
| O160 | E | Guarda presente em `bin/deploy.sh:101`; fechamento relatado em `app/docs/BACKLOG.md:1597`. O assunto de `32346df6e` menciona o nome da obra em registro de RELATO. Commit de pouso citando O160 [nao verificado]. |
| O161 | D | `app/docs/BACKLOG.md:1598`. O botão Editar da raiz entrou por **UI-EDITAR-RAIZ** em `app/docs/BACKLOG.md:2140` e `app/templates/escala/tipos_lista.html:58`. Copiar consta na linha filha em `app/templates/escala/tipos_lista.html:92`. |
| O162 | B | **O30 F2** recebe explicitamente os dois ajustes em `app/docs/BACKLOG.md:1599`. |
| O163 | B | **O137 / SEXTO-BANCO** responde pelos entregáveis em `app/docs/BACKLOG.md:1600`, com pouso nomeado em `app/docs/RELATO-ARQUIVO.md:33163`. |
| O164 | B | **CHAMADO-EM-RAIA** contém a mesma sequência de portas C2/C3/C4/C1 em `app/docs/BACKLOG.md:1577` e `:1601`. O pouso dessa raia consta em `app/docs/BACKLOG.md:1383`. |
| O165 | D | Censo antigo em `app/docs/BACKLOG.md:1602`. Resposta parcial registrada em `app/docs/PROMPTS.md:860`. |
| O166 | B | **O139 PAPEL-PRAZO**, identificação explícita em `app/docs/BACKLOG.md:1603` e `app/docs/CORTES.md:387`. Cadastro e queda do contador registrados em `app/docs/RELATO-ARQUIVO.md:34037`. |
| O167 | A | `e7dcd9701`, pouso em `app/docs/RELATO-ARQUIVO.md:33165`. Mixin em `app/core/admin.py:53` e registros em `app/ponto/admin.py:38`, `app/escala/admin.py:19` e `app/colaboradores/admin.py:33` e `:48`. |
| O168 | A | `d33c0a899`, guarda no evento em `app/ponto/services/cartorio.py:1273` e na varredura em `app/ponto/management/commands/supra_juiz.py:218`. A agenda ainda contém `--executar` em `app/config/crons.py:599`. Medição de `CSF_RETRATADO` em zero [nao verificado]. |
| O169 | A | `bede09aad`, fechamento avalia a célula do próprio dia em `app/ponto/services/cluster_espurio.py:53` e `:74`. |
| O170 | D | Plano dos 12 ganchos e pré-requisitos em `app/docs/BACKLOG.md:1608`. `app/docs/BACKLOG.md:1689` registra migração posterior com dependência do C1 da O170. |

_11203 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
