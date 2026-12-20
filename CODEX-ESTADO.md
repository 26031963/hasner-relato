# CODEX-ESTADO

> Ultima resposta processada: **20/12/2026 06:36** · publicado em **20/12/2026 06:37** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 20/12 06:36 · sessao 23d75780a04f · O50-CELULA-APOS-DESLIGAMENTO · construtor · origem=Code

RESUMO: verde | proximo: Code executar os REDs, mutantes e suíte inteira | onde: app/ponto/portas/celula.py:909

## Entrega

Volta 14 construída sobre a base solicitada. Corrigi dois pontos de produção e cinco arquivos de teste. [nao verificado]

**Sintaxe:** `python3 -m py_compile` retornou zero nos nove arquivos conferidos. `git diff --check` retornou zero. A execução da suíte e dos mutantes permanece [nao verificado]. [nao verificado]

## 1. Os dez vermelhos

| Nº | Teste | Classificação e correção | [nao verificado]
|---|---|---|
| 1 | `test_K10c_mudanca_dentro_da_porta_antes_da_trava` | **Produção.** A c13 lia a célula antes de `montar_dna`. Restabeleci a leitura decisiva sob trava depois do DNA. `app/ponto/portas/celula.py:909`. |
| 2 | `test_MORDE_a_assinatura_exige_o_motivo_e_a_trilha_o_guarda` | **Produção, contrato estrutural.** Restabeleci `if apesar_da_lavra:` com os mesmos ramos da c13. `app/ponto/portas/celula.py:386`. |
| 3 | `test_RED_ordem_na_permuta_com_quatro_celulas_e_com_uma_ausente`, célula presente | **Teste.** O registro das travas da fixture antecedia a captura SQL. A captura agora começa com o registro de um novo ato. `app/ponto/tests/test_o10d_permuta_reciproca.py:666`. |
| 4 | Mesmo teste, célula ausente | **Teste.** A mesma correção preserva a conferência da aquisição anterior ao nascimento. `app/ponto/tests/test_o10d_permuta_reciproca.py:693`. |
| 5 | `test_RED_ordem_na_repeticao_antes_de_igual` | **Teste.** Reproduz o fim do registro transacional da primeira permuta antes de capturar a segunda. `app/ponto/tests/test_o10d_permuta_reciproca.py:719`. |
| 6 | `test_RED_ordem_na_troca_isolada_com_papeis_invertidos_em_relacao_aos_pks` | **Teste.** Aplica o mesmo preparo antes da troca isolada, preservando a conferência por PK. `app/ponto/tests/test_o10d_permuta_reciproca.py:736`. |
| 7 | `test_custo_do_E2_sem_falta_aberta_e_medido` | **Teste.** Distingue as duas classes de sentinela dos callbacks de trabalho. Preserva o teto de quatro consultas. `app/chamados/tests/test_jv1_volta2_lugar_e_ciclo.py:336`. |
| 8 | `test_MORDE_a_data_representante_cai_DENTRO_da_competencia_dela` | **Teste.** Compara o PK do colaborador relido pela porta. `app/ponto/tests/test_r6_dinheiro_acompanha_cadastro.py:100`. |
| 9 | `test_RED_c11_B1_a_grade_entrega_uma_coluna_por_ocorrencia_ao_cartorio` | **Teste.** O dublê recebe `colaborador_id`, atributo consumido pela grade. `app/ponto/tests/test_atela_pergunta_sem_par.py:237`, `app/escala/utils.py:1443`. |
| 10 | `test_RED_modal_sem_select_de_colaborador_por_pergunta` | **Teste.** A fixture passa a gravar a projeção e o ato da resposta pela porta real, na mesma transação. `app/ponto/tests/test_o50_celula_apos_desligamento.py:1388`. |

## 2. Demonstração das causas

### D1 — edição do dia

Na main, `montar_dna` precedia o `select_for_update` da célula (`main:app/ponto/portas/celula.py:736`). Na c13, a leitura havia sido antecipada (`8c6a61b3c:app/ponto/portas/celula.py:891`).

O gancho do K10c modifica `trabalha` durante `montar_dna`. A leitura antecipada permitia que a oferta vencida fosse aceita (`app/ponto/tests/test_kaua_feriado_pela_tela.py:484`).

A correção consulta previamente a existência da célula quando o nascimento está proibido. Depois do DNA, lê a célula sob trava e aplica a guarda de nascimento, `so_se_folga`, igualdade e estado anterior (`app/ponto/portas/celula.py:897-921`).

### D2 — lavra

A expressão condicional da c13 preservava o comportamento, mas retirava a forma explícita exigida pelo selo (`8c6a61b3c:app/ponto/portas/celula.py:386`, `app/ponto/tests/test_contract_competencia_lavrada.py:130`).

A guarda voltou à forma explícita. A consulta específica das competências lavradas para nascimento pós-desligamento continua aplicada (`app/ponto/portas/celula.py:386-397`).

### D3 — ordem das travas

A diferença concreta entre main e c13 é a aquisição do colaborador:

- A main chamava `PerguntaDisputa.trava_na_ordem(_donos)` diretamente em cada ato (`main:app/ponto/portas/celula.py:872` e `:1160`).
- A c13 consulta `colaboradores_travados()` e adquire somente os donos faltantes, precedidos pela entrega quando inicia a aquisição (`app/ponto/portas/celula.py:186-193`).
- A montagem da fixture já chama o regenerador, que passou a travar também quando há célula a nascer (`app/ponto/tests/test_o10b_editar_dia_troca.py:93`, `app/ponto/portas/celula.py:417`).

O `TestCase` conserva o registro transacional das travas da fixture. Isso explica a ausência do SQL do colaborador nas capturas informadas pelo anexo. O mecanismo de registro está em `app/chamados/services/trava_do_colaborador.py:32-84`.

Os testes agora reproduzem o término desse registro, pelo mesmo princípio do auxiliar existente em `app/chamados/tests/test_f5_v3_guarda_sob_trava.py:28`. A nova expectativa exige **entrega → colaborador → carta → célula**, com as ordenações originais por PK e data (`app/ponto/tests/test_o10d_permuta_reciproca.py:623-649`).

A simulação atua sobre os registros transacionais do `TestCase`. A liberação física das travas pelo PostgreSQL permanece [nao verificado].

### D3 — custo do E2

Na main, o regenerador adquiria as travas quando havia cobrança viva (`main:app/ponto/portas/celula.py:269`). A c13 acrescentou a condição de nascimento (`app/ponto/portas/celula.py:402-419`).

A nova aquisição registra:

- `_TravaDaEntrega`, em `app/folha/export.py:618`.
- `_TravaDoColaborador`, em `app/chamados/services/trava_do_colaborador.py:84`.

Ambas possuem `__call__` sem trabalho ou consulta (`app/folha/export.py:592`, `app/chamados/services/trava_do_colaborador.py:50`). O callback efetivo de E2 continua registrado uma vez em `app/ponto/portas/celula.py:792`.

Essa é a explicação pelo código para os três callbacks do anexo. A identificação empírica dos três objetos capturados e o custo efetivamente medido permanecem [nao verificado].

### D6 — resposta ausente do modal

A fixture anterior chamava `registrar_na_fixture`, que encaminhava apenas as linhas do ato a `DecisaoPergunta.registrar` (`app/chamados/tests/_ato_da_fixture.py:36-44`).

A porta só grava os campos projetados quando recebe `projecao` (`app/chamados/models.py:5296` e `:5327`). A leitura composta da resposta vigente utiliza o texto da projeção (`app/chamados/models.py:5148-5164`).

Como o texto projetado permanecia vazio, `pergunta_respondida` retornava falso (`app/chamados/juizes.py:1745`), conduzindo o cartão à mensagem de espera (`app/templates/chamados/partials/modal_fio.html:357`).

Corrigi a fixture fornecendo a projeção pela mesma porta da escrita do ato (`app/ponto/tests/test_o50_celula_apos_desligamento.py:1383-1391`).

## 3. Testes alterados e preservação da mordida [nao verificado]

| Teste | Antes | Depois e mordida esperada | [nao verificado]
|---|---|---|
| O10D, quatro células, com e sem ausência | Captura com registros da fixture ativos. | Exige as quatro aquisições antes das guardas e trocas. Mantém a inspeção da primeira escrita e do nascimento da célula ausente. `app/ponto/tests/test_o10d_permuta_reciproca.py:666-704`. |
| O10D, repetição | Captura sem encerrar o registro do primeiro ato. | Exige novamente toda a ordem antes da decisão de igualdade. Mantém a conferência da trilha. `app/ponto/tests/test_o10d_permuta_reciproca.py:719-728`. |
| O10D, troca isolada | Captura com registros da fixture ativos. | Exige entrega, donos e cartas ordenados, além dos dois pares pessoa-dia. `app/ponto/tests/test_o10d_permuta_reciproca.py:736-745`. |
| E2 | `len(cbs) == 1`, contando inclusive os registros das travas. | Exige exatamente um callback fora das duas classes de sentinela. Executa todos sob a captura e mantém `len(q) <= 4`. Remover ou duplicar o callback de E2 viola a asserção. `app/chamados/tests/test_jv1_volta2_lugar_e_ciclo.py:336-341`. |
| R6 | Identidade Python da instância. | Identidade da pessoa pelo PK. Preserva chamada não vazia, intervalo das datas e unicidade por competência. `app/ponto/tests/test_r6_dinheiro_acompanha_cadastro.py:96-105`. |
| ATELA | Dublê sem a FK do colaborador. | Dublê com `colaborador_id=1`. As quatro lâmpadas de ambas as grades continuam exigidas, inclusive com a ocorrência faltante. `app/ponto/tests/test_atela_pergunta_sem_par.py:237` e `:280`. |
| O50 modal | Gravação isolada do ato. | Ato e projeção juntos. Mantém as asserções de resposta e contagem de consultas. Acrescentei a exigência das respostas nas amostras completas de uma e oito perguntas. `app/ponto/tests/test_o50_celula_apos_desligamento.py:1388-1401`. |

Os testes K10c e de assinatura da lavra permanecem como na base. A mordida efetiva de cada teste alterado permanece [nao verificado]. [nao verificado]

## 4. Mutantes para certificação

**M1 — antecipar a leitura decisiva da edição** (`app/ponto/portas/celula.py:909`).

Código entregue:

```python
dna = montar_dna(ec, dia, trabalha)
cel = celulas.select_for_update().first()
```

Mutante:

```python
cel = celulas.select_for_update().first()
dna = montar_dna(ec, dia, trabalha)
```

Deve morrer no `test_K10c_mudanca_dentro_da_porta_antes_da_trava`, que exige `mudou` e origem `gerada` (`app/ponto/tests/test_kaua_feriado_pela_tela.py:490`).

**M2 — apagar a condição de abertura da lavra** (`app/ponto/portas/celula.py:386`).

```python
# Entregue
if apesar_da_lavra:

# Mutante
if True:
```

Deve morrer em `test_MORDE_a_assinatura_exige_o_motivo_e_a_trilha_o_guarda` (`app/ponto/tests/test_contract_competencia_lavrada.py:130`). A reversão à expressão ternária da c13 também reproduz o RED estrutural informado.

**M3 — permitir nascimento pela edição pós-demissão** (`app/ponto/portas/celula.py:897`).

```python
# Entregue
pode_nascer = _pode_nascer_celula(
    colaborador, dia, hoje=hoje, edicao=True
)

# Mutante
pode_nascer = True
```

Deve morrer em `test_RED_tres_escritores_respeitam_o_nascimento`, no caso de edição pós-demissão sem batida (`app/ponto/tests/test_o50_celula_apos_desligamento.py:1327`).

Todos os mutantes acima estão descritos para execução pelo Code. Resultado da execução [nao verificado].

## 5. Preservação da c12 e c13

- Nascimento pós-desligamento continua subordinado à batida própria, ao limite temporal e à lavra. `app/ponto/portas/celula.py:150-177`.
- Entrega antecede a aquisição nova do dono, seguida de sua releitura. `app/ponto/portas/celula.py:186-193`.
- O regenerador continua adquirindo as travas somente por cobrança viva ou nascimento admissível. `app/ponto/portas/celula.py:402-424`.
- A edição possui a guarda de nascimento também após a leitura decisiva. `app/ponto/portas/celula.py:909-916`.

## 6. Módulos para o Code executar

```text
ponto.tests.test_kaua_feriado_pela_tela
ponto.tests.test_contract_competencia_lavrada
ponto.tests.test_o10d_permuta_reciproca
chamados.tests.test_jv1_volta2_lugar_e_ciclo
ponto.tests.test_r6_dinheiro_acompanha_cadastro
ponto.tests.test_atela_pergunta_sem_par
ponto.tests.test_o50_celula_apos_desligamento
ponto.tests.test_o10b_editar_dia_troca
```

O último módulo cobre a porta de edição e troca compartilhada pelos selos de O10D (`app/ponto/tests/test_o10d_permuta_reciproca.py:36`).

**Pendências de certificação:** REDs, mutantes, teto efetivo de consultas, suíte inteira e verificação final do opus [nao verificado]. [nao verificado]

LEI-AKITA: origem=app/ponto/portas/celula.py:386 e :909, testemunha=app/colaboradores/services/desligamento.py:27 (`esta_desligado`), RED=10 ocorrências do anexo x_1, quem-mais-le=censo fornecido no brief [nao verificado nesta volta], juizes novos=0, padrao=Single Source of Truth.

## 20/12 06:35 · sessao 72fe5e3a326c · INTERVALO-PRE-ASSINALADO-CONTRATO · verificador · origem=Code

RESUMO: bloqueia 7 | fila 1 | proximo: corrigir os leitores residuais, a guarda da versão 6 e a valoração após bloqueio de HE | onde: app/ponto/calculador/regras.py:846, app/ponto/services/cartorio.py:1435, app/ponto/calculador/alimentacao.py:639

O placar fornecido registra 21.042 testes verdes e Ruff sem ocorrências. Os contraexemplos abaixo são de leitura do código e revelam casos adicionais aos cobertos pelos REDs. `x_5_volta.txt:1`. [nao verificado]

## 1. Os oito bloqueios da f19

Todos os valores das contas estão em minutos.

| Item de x_8 | Resultado | Conferência |
|---|---|---|
| B1 — déficit por período | Parcialmente curado. **Bloqueios 1 e 2 abaixo.** | 12x36: T650, I60, limite720, HE0. Comercial: T560, I0, limite540, HE20. `app/ponto/tests/test_intervalo_regressoes_f20.py:127` e `:136`. |
| B2 — duas pausas | Curado nos casos exigidos. | P550, declarado170, I130, limite680. T680 gera HE0 e T710 gera HE30. `app/ponto/tests/test_intervalo_regressoes_f20.py:144` e `:159`. |
| B3 — leitores da ata | Parcialmente curado. **Bloqueio 3 abaixo.** | Duas batidas externas e duas faltas escalares produzem 4 previstos e 2 furados. Os leitores principais recebem as identidades. `app/ponto/services/lastro.py:139`, `app/relatorios/furos.py:60`. |
| B4 — estoque pulado | Parcialmente curado. **Bloqueio 5 abaixo.** | Versão 6 invalida a impressão 5. O RED verifica duas perguntas e fotografia estável na segunda passada. `app/ponto/tests/test_intervalo_regressoes_f20.py:344`. |
| B5 — ata escalar entregue | Curado no caso literal da retratação das duas únicas batidas. **Bloqueio 4 em outra classe entregue.** | A guarda compartilhada protege as duas identidades existentes, inclusive no ramo sem adesão. `app/ponto/services/cartorio.py:1435`, `:1512`, `:1681`. |
| Fila 3 — virada comercial | Curado no caso exigido. | T610, P660, I0, referência480, HE130, repartida em 120/10. `app/ponto/tests/test_intervalo_regressoes_f20.py:175`. |
| Fila 4 — dobra composta | Curado no caso exigido. | T390, I45, HE100345, sendo 255 diurnos e 90 noturnos. `app/ponto/tests/test_intervalo_regressoes_f20.py:188`. |
| Fila 6 — esmeril | Curado na origem. | Três dias de P240, T300, HE60, com vínculo encerrado no terceiro dia. A apuração por fatia continua alcançando os três dias. `app/ponto/services/esmeril_espelho.py:209`, `app/ponto/tests/test_esmeril_espelho.py:199`. |

## 2. Bloqueios

### BLOQUEIO 1 — A folga trabalhada ainda possui um segundo cálculo de déficit

O próprio caso PR3 da bateria de feriado oferece o produtor necessário. `app/ponto/tests/test_feriado_sem_limite_do_suprimido.py:310`.

- Primeiro período 17:00–18:30, T90.
- Segundo período 22:00–05:00, T420.
- Vão210, T510, déficit do motor 60.
- A dobra publicada pelo motor é 510 − 60 = 450. [nao verificado]

O oráculo soma o vão210 como pausa e entra no ramo de folga trabalhada. Ali continua recalculando a intra pelo agregado, ignorando a valoração dos períodos.

`I = max(0, 60 − 210) = 0`.

A cura de D1 somente é aplicada posteriormente, no caminho normal de `do_dia`. `app/ponto/calculador/nucleo.py:147`, `app/ponto/calculador/regras.py:844`, `:891`.

O `DiaPago motor` recebe 60 de intra e o `DiaPago oraculo` recebe zero. A lavratura substitui o campo pela rubrica do oráculo. `app/ponto/services/dia_pago.py:240`, `:361`.

**Cura necessária** — consumir a valoração publicada também no ramo de folga, preservando a partição financeira existente. Execução do contraexemplo no hash [nao verificado]. [nao verificado]

### BLOQUEIO 2 — O excesso do 12x36 multipar continua divergente

Variante do RED B1, conservando a montagem e alterando somente a última saída para 21:10. `app/ponto/tests/test_intervalo_regressoes_f20.py:127`.

| Grandeza | Conta |
|---|---:|
| Primeiro período | 600 |
| Segundo período | 150 |
| Trabalhado | 750 |
| Déficit | 60 |
| Referência conservada | 720 |
| HE do motor | 0 + 0 |
| HE do oráculo e da releitura | 750 − 720 = 30 |

O motor compara cada período separadamente com sua jornada de referência. Os dois leitores posteriores comparam a soma diária com uma única referência. `app/ponto/motor_calculo_v2.py:2195`, `app/ponto/calculador/regras.py:911`, `app/ponto/calculador/periodo.py:880`.

O RED original termina em T650, abaixo do limite720, e por isso ambas as formas produzem zero. A divergência aparece ao atravessar o limite diário e alcança a coluna lavrada de HE50. `app/ponto/tests/test_intervalo_regressoes_f20.py:134`, `app/ponto/services/dia_pago.py:361`.

A execução da variante [nao verificado].

### BLOQUEIO 3 — O lastro continua perdendo a identidade escalar

O RED de divergência fornece um chamado vivo com duas identidades escalares e testemunhas reais de S12:40/E13:40. `app/ponto/tests/test_intervalo_regressoes_f20.py:287`.

Nesse estado existem:

- Dois marcos cobrados.
- Dois marcos com testemunha.
- Respostas divergentes em 40 minutos.
- Perguntas que devem continuar vivas.

`marcos_acesos` reconhece a prova positiva. Entretanto, `_marcos_cobrados` descarta ambas as identidades porque `hora=None`. O vigia `julgar` recebe lista vazia e contabiliza o chamado como `sem_marco`, omitindo o lastro existente. `app/ponto/services/lastro.py:76`, `:210`, `:347`, `:359`.

A mesma perda alcança a nota persistida quando o fechamento por marco é bem-sucedido. `_texto_da_nota` percorre a lista vazia e produz uma confirmação de batida com o trecho horário em branco. `app/ponto/services/lastro.py:444`, `:455`, `:463`, `:525`.

O relatório diário da frota ainda apresenta `S None` e `E None`. A contagem é recuperada, mas os motivos da pausa desaparecem da representação. `app/relatorios/dia_da_frota.py:23`, `:64`.

A cura de B3 precisa completar esses leitores do lastro. Ocorrências na frota [nao verificado].

### BLOQUEIO 4 — A versão 6 movimenta ata de competência entregue

Contraexemplo concreto. Dia de competência 11 entregue, jornada fixa 07–16, batidas E07/S12/E13/S16, ata normal completa na versão 5.

A mudança para versão 6 modifica a impressão de todos os dias alcançados pelo horizonte. `app/ponto/services/cartorio.py:162`, `:291`, `:535`.

Essa ata tem:

- Zero `batida_sem_par`.
- Zero `marcos_intervalo_faltantes`.
- Zero `marcos_intervalo_acesos`.

Logo, `_proteger_ata_entregue` devolve falso e a guarda da impressão também deixa passar, pois a versão mudou. A consulta posterior da entrega está condicionada à produção de uma identidade escalar. `app/ponto/services/cartorio.py:1435`, `:1681`, `:1728`.

O caminho chega a `carimbar`, que grava nova impressão, novo `julgada_em` e novo `insumos_em`. `app/ponto/services/cartorio.py:2275`, `app/ponto/portas/celula.py:1827`.

O ramo sem adesão apresenta a mesma abertura quando sua ata anterior não contém identidades especiais. `app/ponto/services/cartorio.py:1505`, `:1512`, `:1572`.

Isso viola a condição expressa de competência exportada intocada. `app/docs/CORTES.md:767`.

### BLOQUEIO 5 — A publicação escalar ultrapassa o horizonte da versão 6

A declaração da versão 6 começa na competência 11. A decisão de publicar a nova identidade usa o horizonte de emissão, cujo piso é competência 09. `app/ponto/services/cartorio.py:165`, `:331`, `:373`, `:1714`.

Considere o dia 14/10, em competência 10, com escala 07–16 e duração60. Uma batida de saída acrescentada posteriormente completa E07/S16.

A batida nova altera a impressão. O dia continua respondendo pela versão 4, mas pode receber as duas faltas escalares e as respectivas perguntas da regra nova.

A conta é P480, presença540, desconto60, duas identidades que passam de ausentes a lavradas. `app/ponto/juiz_batida.py:262`, `:835`, `app/ponto/services/cartorio.py:1725`, `:2281`.

O controle de competência anterior ao horizonte mantém as batidas e a impressão antigas. Ele demonstra estabilidade do estoque intacto, deixando descoberta a relavratura com fato novo. `app/ponto/tests/test_intervalo_regressoes_f20.py:377`.

A execução e o número de dias alcançados [nao verificado].

### BLOQUEIO 6 — O motor comercial ainda pode afirmar HE de dia sem previsto

Os dois leitores corrigidos na f20d respeitam o previsto zero. O leitor mensal do motor continua usando incondicionalmente `base_he_comercial`. `app/ponto/calculador/periodo.py:884`, `app/ponto/calculador/regras.py:906`, `app/ponto/motor_calculo_v2.py:3891`.

Há uma forma de produzir a divergência dentro de uma vigência válida.

Cadastro comercial 07–12, duração de intervalo300, dia de trabalho, sem janela de HE, com E07/S13.

- Previsto = 300 − 300 = 0.
- Presença = 360.
- Desconto julgado = 300.
- Trabalhado = 60.
- Déficit = 0.
- Referência comercial = 300 − 300 = 0.
- Motor mensal afirma HE60.
- Oráculo e releitura afirmam HE0.

`app/escala/utils.py:2495`, `app/ponto/juiz_batida.py:262`, `:355`, `:943`, `app/ponto/motor_calculo_v2.py:3891`.

O cadastro admite duração igual à jornada. O campo aceita o valor, a porta recebe a duração numérica e a validação de piso testa o mínimo. `app/escala/models.py:109`, `:594`, `app/escala/services/cadastro_tipo.py:246`.

Esse caso alcança uma decisão nova da obra sobre previsto zero. A execução ORM [nao verificado].

### BLOQUEIO 7 — A decisão anterior ao bloqueio de HE reaparece no oráculo

Use a montagem anterior em feriado, com célula de trabalho, janela de HE ativa, sem recorte de saída e sem autorização.

Há inicialmente T60, desconto300 e I0. A guarda L-097 encontra previsto zero e bloqueia o par. Ela zera as rubricas e colapsa a saída efetiva sobre a entrada. Conserva, entretanto, a decisão de pausa anterior ao bloqueio. `app/ponto/motor_calculo_v2.py:1657`, `:1693`, `:1705`.

O oráculo:

1. Recolhe a decisão do período antes de verificar o segmento colapsado.
2. Reintroduz o dia no universo por estar na lista de bloqueados.
3. Revalora o período determinado com a geometria colapsada e o desconto anterior.

`app/ponto/calculador/alimentacao.py:106`, `:168`, `:581`, `:639`.

Resultado da nova valoração:

\[
T = 0 - 300 = -300
\]

`periodo_do_dia` devolve esse valor diretamente e `do_dia` o utiliza na rubrica de trabalhadas. `app/ponto/calculador/periodo.py:354`, `app/ponto/calculador/regras.py:730`, `:864`.

O motor conserva T0 e o oráculo produz T−300 para a lavratura. A execução ORM e a persistência efetiva dessa linha [nao verificado].

## 3. Conferência das classes financeiras

| Classe | Déficit, limite e HE | Resultado |
|---|---|---|
| Multipar comercial do RED | I0, limite540, HE20 | Coincidem. `app/ponto/tests/test_intervalo_regressoes_f20.py:136`. |
| Multipar 12x36 do RED | I60, limite720, HE0 | Coincidem nesse caso. Divergência ao ultrapassar o limite, conforme bloqueio 2. `app/ponto/tests/test_intervalo_regressoes_f20.py:127`. |
| Folga multipar | T510, I60 no motor e I0 no oráculo | Bloqueio 1. `app/ponto/calculador/regras.py:846`. |
| Duas pausas | I130, limite680, HE0 ou 30 | Coincidem nos quatro REDs. `app/ponto/tests/test_intervalo_regressoes_f20.py:159`. |
| Virada comercial | I0, limite480, HE130 | Coincidem no HPD testado. `app/ponto/tests/test_intervalo_regressoes_f20.py:175`. |
| Turno aberto composto com dobra | I45, HE100345 | Motor, oráculo e releitura conservam o resultado publicado. `app/ponto/tests/test_intervalo_regressoes_f20.py:188`, `app/ponto/calculador/periodo.py:631`. |

A lavratura é exercitada expressamente para a intra nos dois REDs D1. Nos demais casos, a passagem até a coluna gravada foi conferida pelo consumidor `rubricas_por_dia` e pela porta `lavrar`. Conferência individual das linhas gravadas para todas as classes [nao verificado]. `app/ponto/tests/test_intervalo_regressoes_f20.py:117`, `app/ponto/services/fechamento.py:1510`, `app/ponto/services/dia_pago.py:354`.

## 4. Desconto das pausas

A função compartilhada conserva a conta anterior do previsto para pausas fixas. O declarado e a referência comercial passam a consumir o desconto integral. `app/escala/utils.py:2361`, `:2408`, `:2495`, `app/ponto/juiz_batida.py:939`.

| Caso | Base | f20 |
|---|---|---|
| Span720, duas pausas85 | P550, declarado85 | P550, declarado170 |
| Span720, uma pausa60 cruzando meia-noite | P660, declarado60 | P660, declarado60 |
| Span300, pausa fixa300 | P300, declarado0 | P300, declarado0 |
| Span300, primeira pausa180 e segunda150 | P120, declarado180 | P120, declarado180 |
| Span300, duração60 | P300 | P240, declarado60 |
| Span240, duração60 | P240 | P240 |
| Span300, duração maior que300 | P300 | P300 |
| Span300, duração300 | P300 | P0, declarado300 |

As contas das pausas fixas decorrem da guarda estrita `0 < intr < restante`. Para a duração, a guarda aceita `nominal <= bruto`, acima de 240 minutos. A última linha origina os bloqueios 6 e 7. `app/escala/utils.py:2361`, `app/ponto/juiz_batida.py:262`.

Na virada comercial permanece a referência480. O que pode mudar é a parcela de intervalo reposta ao limite, agora integral. `app/ponto/juiz_batida.py:920`, `app/ponto/motor_calculo_v2.py:2130`.

## 5. Dobra composta e totais mensais

O pulo do laço mensal conserva os sete campos da HE porque o escritor já os reapurou nas parcelas fechadas e publicou os créditos no portador. `app/ponto/motor_calculo_v2.py:2062`, `:2075`, `:3827`.

No caso D4:

- T = 300 + 90 = 390.
- HE = 255 + 90 = 345.
- Banco semanal retira 345 de HE e os 45 de intra já pagos.
- DSR exclui a dobra e seus contadores são reiniciados antes da reapuração.

`app/ponto/motor_calculo_v2.py:3856`, `:3930`, `:3946`, `:3974`.

Não encontrei duplicação monetária nesse caminho. A parcela creditada fica representada pelo portador na lista mensal, enquanto a composição conserva suas bordas para os leitores. `app/ponto/motor_calculo_v2.py:3153`, `:3162`, `app/ponto/calculador/alimentacao.py:110`.

## 6. Cartório, entrega e testemunha

**Ordem das travas.** O fluxo unitário reconhece as três identidades especiais, adia a lavra em ordem inversa e retoma depois do commit. A seleção relida toma Empresa antes de Colaborador. O caso literal B5 conserva a fotografia entregue. `app/ponto/services/cartorio.py:1062`, `:1084`, `:2515`, `app/ponto/tests/test_intervalo_regressoes_f20.py:406`.

**Idempotência.** O RED do estoque verifica fotografia e PKs das perguntas na segunda rodada. A estabilidade de toda a frota após a versão 6 permanece [nao verificado]. `app/ponto/tests/test_intervalo_regressoes_f20.py:344`.

**Testemunha positiva.** A publicação exige quatro batidas atribuídas, um turno fechado, uma pausa reconhecida e correspondência exata dos quatro instantes. `app/ponto/juiz_batida.py:298`.

| Caso | Resultado |
|---|---|
| Resposta12:00, batida12:00 | Concordância. |
| Resposta12:00, batida12:40 | Discordância de 40 minutos, pergunta viva. |
| Ausência de batida | Fato falso, concordância indecidível. |
| Duas pausas reconhecidas | Testemunha escalar indecidível, respostas vivas. |

`app/chamados/juizes.py:1064`, `:1552`, `:1579`, `app/ponto/tests/test_intervalo_regressoes_f20.py:274`, `:287`, `:298`, `:305`.

Não encontrei fechamento incorreto pela testemunha positiva nesses casos. Os efeitos da ausência de testemunha sobre outros estados do fio permanecem [nao verificado].

## 7. REDs, mutantes e asserções

Os REDs financeiros principais reutilizam cadastro ORM, batidas e apuração por fatia. O RED do esmeril usa o serviço real de encerramento de vínculo. `app/ponto/tests/test_intervalo_regressoes_f17.py:29`, `:65`, `app/ponto/tests/test_esmeril_espelho.py:199`.

Há três montagens deliberadamente artificiais previstas no brief:

- D2 da f20d fornece a decisão diretamente ao leitor puro.
- D7 simula a regra anterior.
- D7 das duas guardas altera a fotografia para representar estoque incompleto.

`app/ponto/tests/test_intervalo_regressoes_f20.py:34`, `:324`, `:364`.

O placar informa a morte de todos os mutantes. A correspondência por nomes de testes é coerente com os sítios alterados, com as seguintes ressalvas. `x_4_placar.txt:4–20`. [nao verificado]

- M1 e M1b cobrem a derivação de déficit no caminho normal. A folga do bloqueio 1 permanece descoberta. `app/ponto/calculador/regras.py:846`.
- M2–M5 cobrem os quatro casos financeiros exigidos. `app/ponto/tests/test_intervalo_regressoes_f20.py:159`, `:175`, `:188`.
- M6–M7 e M11–M12 cobrem falta, publicação e concordância. O vigia e a nota do bloqueio 3 ficam descobertos. `app/ponto/tests/test_intervalo_regressoes_f20.py:231`, `:274`.
- M8, M8a, M8b e M9 cobrem impressão, guardas e retratação. Os bloqueios 4 e 5 sobrevivem fora dessas montagens. `app/ponto/tests/test_intervalo_regressoes_f20.py:344`, `:357`, `:406`.
- M10 cobre o portão do último dia. M13 e M14 cobrem os dois leitores corrigidos do previsto zero. `app/ponto/tests/test_esmeril_espelho.py:199`, `app/ponto/tests/test_intervalo_regressoes_f20.py:34`, `app/ponto/tests/test_o280_bateria_da_lei.py:3970`.

As pilhas individuais das falhas estão ausentes, inclusive o `ERROR` de M7. Certificação do motivo exato de cada morte [nao verificado].

As alterações esperadas de O219, C7, D14, das fixtures de feriado e do registro de composição estão presentes. `app/ponto/tests/test_o219_versao_da_regra.py:79`, `app/ponto/tests/test_c7_razao_sobra_sem_banco.py:64`, `app/ponto/tests/test_intervalo_regressoes_f17.py:177`, `app/ponto/tests/test_feriado_um_juiz.py:1086`, `app/core/tests/test_medida_turno_do_par.py:31`.

A comparação integral das asserções antigas com os dois briefs permanece [nao verificado], pois os anexos não incluem o diff dos testes e a cópia não contém metadados Git. [nao verificado]

## 8. A10 e os demais dias sem previsto

A cura alcança exatamente os dois leitores que substituíam o previsto pela referência comercial. `app/ponto/calculador/periodo.py:884`, `app/ponto/calculador/regras.py:906`.

| Situação | Resultado da leitura |
|---|---|
| A10, T720, P0, referência480 | HE0 e censo1 na releitura. `app/ponto/tests/test_o280_bateria_da_lei.py:3970`. |
| Folga trabalhada | A partição de folga precede a conta de excesso. Permanece o defeito de intra do bloqueio 1. `app/ponto/calculador/regras.py:802`, `:846`. |
| Feriado sem previsto | A dobra segue sua classificação própria. Existe a falha pós-bloqueio do item 7. `app/ponto/calculador/regras.py:918`. |
| Fora da vigência | O fechamento possui a apuração específica das horas órfãs. `app/ponto/services/fechamento.py:1056`, `:1079`. |
| Célula sem marcos | `marcos_do_dia` pode usar o template, pelo contrato existente. A existência de célula vazia por si só não afirma P0. `app/escala/models.py:1245`, `:1279`. |
| Dia com previsto480, T720, referência480 | HE240 continua afirmada. `app/ponto/tests/test_intervalo_regressoes_f20.py:34`. |
| Dia com previsto660, referência480, T610 | HE130 continua afirmada. `app/ponto/tests/test_intervalo_regressoes_f20.py:175`. |

O outro leitor da referência é o motor mensal comercial. O bloqueio 6 demonstra sua divergência em dia de trabalho com previsto zero. `app/ponto/motor_calculo_v2.py:3881`.

## 9. Classes de reprovação e fila

- **Segundo juiz e derivação paralela.** Permanecem nos cálculos de intra da folga e de HE multipar. Bloqueios 1 e 2. `app/ponto/calculador/regras.py:846`, `:911`.
- **Segundo escritor e fronteira temporal.** A versão 6 alcança lavraturas entregues e a publicação escalar usa horizonte diferente. Bloqueios 4 e 5. `app/ponto/services/cartorio.py:1435`, `:1714`.
- **Default fora do juiz.** A referência comercial pode afirmar excesso apesar do previsto zero no motor mensal. Bloqueio 6. `app/ponto/motor_calculo_v2.py:3891`.
- **Campo com dois significados.** A decisão financeira anterior ao bloqueio continua sendo tratada como contribuição pagável. Bloqueio 7. `app/ponto/calculador/alimentacao.py:639`.
- **Órfão e selo sem mordida.** O leitor de lastro perde as identidades escalares, fora das asserções de D5 e D12. Bloqueio 3. `app/ponto/services/lastro.py:347`, `:445`.

**FILA 1 — F7c.** Continua a divergência autorizada de geometria conservada, T360 no motor contra T300 na releitura. A procura por chamada de produção de `reler` encontrou sua definição, sem identificar

[truncado em 20000 de 20632 caracteres]

## 20/12 06:33 · sessao fa6e58df1356 · O50-CELULA-APOS-DESLIGAMENTO · leitura · origem=Code

RESUMO: reduzir | proximo: recortar a c14, retirar a trava de entrega incondicional dos atos humanos e curar os sete grupos de vermelhos | onde: app/ponto/portas/celula.py:874

## 1. Causas dos vermelhos repetidos

São **sete causas imediatas para dez ocorrências vermelhas**, distribuídas por nove métodos de teste. Uma regressão funcional de produção e seis problemas de teste, incluindo o selo textual da lavra. Quatro ocorrências compartilham a causa das travas da O10-D. [nao verificado]

### 1.1. `test_K10c_mudanca_dentro_da_porta_antes_da_trava` — produção

O gancho do teste altera a célula durante `montar_dna`. A c13 já carregou a célula em memória quando essa alteração acontece. A decisão de `so_se_folga` usa a fotografia anterior e permite a edição indevida. Isso explica precisamente o resultado `editada` em vez de `mudou` de x_2. [nao verificado]

`app/ponto/tests/test_kaua_feriado_pela_tela.py:475-491`, `app/ponto/portas/celula.py:891-917`.

D1 está correta. A leitura decisória deve acontecer depois de montar o DNA, incluindo a conferência imediatamente anterior à criação.

### 1.2. Os quatro vermelhos de ordem da O10-D — teste [nao verificado]

- `test_RED_ordem_na_permuta_com_quatro_celulas_e_com_uma_ausente`, nos dois subcasos.
- `test_RED_ordem_na_repeticao_antes_de_igual`.
- `test_RED_ordem_na_troca_isolada_com_papeis_invertidos_em_relacao_aos_pks`.

A causa comum é demonstrável em quatro passos.

1. A fixture da permuta herda a preparação da troca, que regenera as células dos colaboradores. `app/ponto/tests/test_o10d_permuta_reciproca.py:41-54`, `app/ponto/tests/test_o10b_editar_dia_troca.py:87-101`.
2. A regeneração passou a adquirir a trava dos donos quando existem células a nascer. `app/ponto/portas/celula.py:400-422`.
3. O registro dessa trava permanece na transação corrente, abrangendo a preparação do `TestCase`. `app/chamados/services/trava_do_colaborador.py:32-84`.
4. `_travar_donos_da_celula` reaproveita os colaboradores já travados. O teste captura somente o SQL posterior à aquisição da fixture. `app/ponto/portas/celula.py:185-193`, `app/ponto/tests/test_o10d_permuta_reciproca.py:610-636,653-679,698-725`.

Isso explica as quatro ocorrências de `['carta', 'celula']` em x_2.

A cura deve fazer o selo observar a primeira aquisição numa transação independente da preparação. A reentrada também precisa continuar provada, inclusive no retorno `igual`. Os critérios de ordenação dos PKs e aquisição antes da escrita permanecem obrigatórios.

### 1.3. `test_custo_do_E2_sem_falta_aberta_e_medido` — teste [nao verificado]

Os três callbacks têm origens identificáveis.

| Registro | Finalidade | Fonte |
|---|---|---|
| `_TravaDaEntrega` | Sentinela da trava de empresa | `app/folha/export.py:582-618` |
| `_TravaDoColaborador` | Sentinela da trava do dono | `app/chamados/services/trava_do_colaborador.py:32-84` |
| `_reavaliar_o_dia` | Rejunção e reavaliação de falta espúria | `app/ponto/portas/celula.py:773-790` |

Os dois sentinelas executam `return None`. O teste conta os três registros indistintamente, embora seu contrato seja medir o trabalho do E2. `app/chamados/tests/test_jv1_volta2_lugar_e_ciclo.py:320-335`.

A correção deve distinguir especificamente esses dois sentinelas e conservar a exigência de um callback funcional com teto de quatro consultas. O custo síncrono das novas aquisições e releituras existe. Seu valor medido está [nao verificado].

### 1.4. `test_MORDE_a_assinatura_exige_o_motivo_e_a_trilha_o_guarda` — selo textual

O teste procura literalmente `if apesar_da_lavra:`. A c13 substituiu essa construção pelo ternário equivalente dentro de `ler_insumos`. O argumento com default vazio e a gravação do motivo continuam presentes. [nao verificado]

`app/ponto/tests/test_contract_competencia_lavrada.py:123-133`, `app/ponto/portas/celula.py:238,385-395,608-616`.

D2 está correta. Trata-se de restaurar a forma exigida pelo selo, preservando integralmente a guarda específica do nascimento pós-demissão.

### 1.5. `test_MORDE_a_data_representante_cai_DENTRO_da_competencia_dela` — teste [nao verificado]

A releitura do vínculo cria outra instância Django do colaborador. O teste exige identidade de objeto com `assertIs`. A porta conserva a identidade do dono pelo PK. [nao verificado]

`app/ponto/portas/celula.py:355-365,414-420`, `app/ponto/tests/test_r6_dinheiro_acompanha_cadastro.py:89-106`.

D4 está correta. Comparar o PK e conservar todas as asserções sobre datas, quantidade e competência representada.

### 1.6. `test_RED_c11_B1_a_grade_entrega_uma_coluna_por_ocorrencia_ao_cartorio` — teste [nao verificado]

O `SimpleNamespace` da escala omite `colaborador_id`. A grade passou a usar esse atributo para associar o vínculo ao colaborador já carregado. O modelo real possui essa relação. [nao verificado]

`app/ponto/tests/test_atela_pergunta_sem_par.py:237-244,273-280`, `app/escala/utils.py:1435-1444`, `app/escala/models.py:1007-1008`.

D5 está correta. Completar o dublê com o PK correspondente e preservar as asserções por ocorrência.

### 1.7. `test_RED_modal_sem_select_de_colaborador_por_pergunta` — teste [nao verificado]

A fixture grava o ato de resposta sem projetar o texto e o instante na pergunta.

- A fixture registra somente a linha do ato. `app/ponto/tests/test_o50_celula_apos_desligamento.py:1381-1385`, `app/chamados/tests/_ato_da_fixture.py:36-44`.
- O escritor grava a projeção quando ela é fornecida. `app/chamados/models.py:5328-5335`.
- O juiz exige texto e instante, conforme a L-130. `app/chamados/juizes.py:1745-1754`, `app/docs/LEIS.md:153`.
- O template exibe a mensagem de espera diante desse estado. `app/templates/chamados/partials/modal_fio.html:220-225,356-357`.

A causa de D6 está, portanto, identificada. A fixture deve registrar a resposta e sua projeção pelo escritor real, seguindo o exemplo de `app/chamados/services/disputa_emissao.py:1700-1740`. Devem permanecer as asserções de `20:00` e quantidade de consultas.

## 2. Decisão do laço

**DECIDIDO PELA LEI — LEI-AKITA 1, 6 e 9, PARADA 3(c), BACKLOG O50 — REDUZIR ESCOPO | contestavel.** `CLAUDE.md:11-28,175-179,212-221`, `app/docs/BACKLOG.md:1513`.

### Fica na O50

- O veto ao nascimento posterior ao desligamento efetivado e a exceção da batida própria, preservando o último dia. `app/ponto/portas/celula.py:140-175`.
- A serialização do nascimento com o desligamento e, quando admitido o fato próprio, com a entrega. `app/ponto/portas/celula.py:416-441,1623-1630,1685-1699`.
- O veto ao nascimento pela edição humana e sua propagação aos atos compostos. `app/ponto/portas/celula.py:891-917,1069-1078`.
- As sete curas identificadas acima, pelo dever de curar regressões encontradas no caminho. `CLAUDE.md:19-24`.

### Sai do escopo

| Item | Destino |
|---|---|
| Serialização incondicional da edição humana com a entrega | O10-B-FILA, que já registra o TOCTOU da lavra. `app/docs/BACKLOG.md:2804` |
| Ampliação do protocolo de travas da troca e da permuta além do necessário ao veto O50 | O10-D-PERMUTA-RECIPROCA, preservando seu contrato vigente. `app/docs/BACKLOG.md:2805` |
| Aplicação do passivo de células existentes | Etapa posterior da própria O50, com DIFF e autorização própria. `app/docs/BACKLOG.md:1513` |

### O que pesa contra reduzir

A aquisição de empresa também protege a edição contra uma entrega concorrente e pode determinar quando o cartório julga dentro de atos aninhados. Retirá-la exige preservar os contratos desses caminhos. `app/folha/export.py:599-618`, `app/ponto/services/cartorio.py:2430-2456`.

Também há progresso entre c11 e c13, de 46 para 10 vermelhos conforme x_1. Isso favorece aproveitar a construção existente. A reprodução independente desses placares está [nao verificado].

O BACKLOG registra historicamente 2.546 células de trabalho posteriores à demissão em 108 colaboradores. Existe fundamento para conservar a cura estrutural. O impacto atual em colaboradores e minutos por competência, exigido pelo corte posterior do laço, está [nao verificado]. `app/docs/BACKLOG.md:1513`, `app/docs/CORTES.md:744,751`.

A decisão técnica é reduzir. A abertura da próxima construção deve observar essa medição e a conferência previstas pela lei viva.

## 3. As travas de empresa e dono são necessárias?

**A trava do dono e sua releitura são necessárias. A trava da empresa, nesses três caminhos humanos, é dispensável para o contrato específico de nascimento da O50.** `app/ponto/portas/celula.py:157-175,874,1036-1058,1349-1352`.

### `editar_dia`

O caso `edicao=True` retorna `False` em `_pode_nascer_celula` antes de qualquer exigência de trava da entrega. Assim, o veto independe de E. `app/ponto/portas/celula.py:157-175,891-900`.

C precisa permanecer. Sem ela, seria possível ler o colaborador ativo, consumar o desligamento em outra transação e criar a célula pela fotografia anterior. A porta de desligamento adquire C e relê o dono antes de efetivar. `app/colaboradores/services/desligamento.py:156-184,230-232`.

### Troca

A troca chama `editar_dia` para ambos os lados. Qualquer resultado diferente de `editada` ou `igual` provoca recusa dentro do atomic, desfazendo o outro lado. Portanto, herda integralmente o veto O50. `app/ponto/portas/celula.py:1030-1078,1101-1108`.

As travas C, cartas e células continuam necessárias ao contrato da troca.

### Permuta

A permuta já relê ambos os colaboradores sob C e possui recusa explícita de desligado antes da primeira troca. `app/ponto/portas/celula.py:1200-1208,1349-1352,1394-1410`.

O caminho antecipado de `igual` exige quatro células existentes e coincidentes com a trilha anterior, sem criar célula. `app/ponto/portas/celula.py:1368-1393`.

**Conclusão:** pode-se retirar a aquisição incondicional de E dos três atos, mantendo C, a releitura do dono e as guardas existentes. A necessidade de E para o nascimento automático admitido por batida própria continua demonstrada pelo contrato do gerador. `app/ponto/portas/celula.py:150-175,1685-1699`.

## 4. Competência exportada, regras externas e obras em voo

| Correção | Efeito dentro do escopo |
|---|---|
| Ordem da leitura em `editar_dia` | Restaura a conferência da oferta vigente, mantendo a guarda da lavra. `app/ponto/portas/celula.py:875-917` |
| Forma explícita da guarda da lavra | Preserva os mesmos predicados e a trilha do motivo. `app/ponto/portas/celula.py:385-395,608-616` |
| Selo da ordem de travas | Corrige a observação da aquisição e da reentrada. `app/ponto/tests/test_o10d_permuta_reciproca.py:610-636` |
| Medição do E2 | Corrige a contagem dos callbacks conservando o trabalho e seu teto. `app/chamados/tests/test_jv1_volta2_lugar_e_ciclo.py:320-335` |

Essas correções delimitadas dispensam alteração das regras de competência exportada. A L-113 e sua emenda distinguem a competência guardada da exportada que admite recálculo pelas portas existentes. `app/docs/LEIS.md:160-161`.

Na guarda do nascimento pós-demissão existe ainda uma distinção importante entre `_exp` e `exp_pos`. D2 precisa preservá-la, inclusive quando `apesar_da_lavra` tem motivo. `app/ponto/portas/celula.py:385-395,426-435`.

**Há interseção com outra obra.** A O10-D possui a porta já pousada e a fatia da tela aberta. Sua alteração funcional deve respeitar o contrato próprio. O problema anterior da concorrência da lavra em `editar_dia` também possui destino registrado. `app/docs/BACKLOG.md:2804-2805`.

O efeito monetário real das correções, o DIFF atual do previsto e a coincidência com arquivos de outras cópias em construção estão [nao verificado].

## 5. Revisão do brief x_3

| Decisão | Parecer |
|---|---|
| D1 | Correta. Acrescentar conferência do veto de nascimento imediatamente antes do `create`. `app/ponto/portas/celula.py:908-917` |
| D2 | Correta. Preservar `exp_pos` e a trilha. `app/ponto/portas/celula.py:385-395,608-616` |
| D3 — O10-D | Causa agora demonstrada. A captura começa após a aquisição da fixture. `app/ponto/tests/test_o10d_permuta_reciproca.py:41-54,610-636` |
| D3 — E2 | Causa agora demonstrada. Dois sentinelas e um callback funcional. `app/folha/export.py:582-618`, `app/chamados/services/trava_do_colaborador.py:32-84`, `app/ponto/portas/celula.py:773-790` |
| D4 | Correta. Comparar o dono pelo PK. `app/ponto/tests/test_r6_dinheiro_acompanha_cadastro.py:89-106` |
| D5 | Correta. Completar o dublê. `app/ponto/tests/test_atela_pergunta_sem_par.py:237-244` |
| D6 | Causa agora demonstrada. Falta projetar a resposta pela porta. `app/chamados/models.py:5328-5335` |
| D7 | Ampla demais quanto à aquisição de E nos atos humanos. O veto destes caminhos acontece independentemente dela. `app/ponto/portas/celula.py:157-175` |

O brief contempla os sete grupos. Precisa corrigir três pontos substantivos.

- **A hipótese de D3 sobre uma escrita interromper a captura das travas está errada para E.** A aquisição da entrega usa `SELECT FOR NO KEY UPDATE`. `app/folha/export.py:599-618`.
- **Falta provar explicitamente o veto humano concorrente sob C**, incluindo a troca e a permuta. O selo atual do nascimento cobre a edição e os dois escritores automáticos. `app/ponto/tests/test_o50_celula_apos_desligamento.py:1302-1343`.
- **Sobra a proteção incondicional de E na edição, troca e permuta.** O contrato da O50 exige a proteção do nascimento, enquanto o aprofundamento da concorrência da lavra possui obra dona registrada. `app/ponto/portas/celula.py:150-175`, `app/docs/BACKLOG.md:2804-2805`.

O próximo brief deve continuar exigindo RED, mutantes e conservação das asserções anteriores, conforme a LEI-AKITA. `CLAUDE.md:19-28`.

O verde após essas curas, o impacto contemporâneo em produção e a correspondência Git da cópia com o hash informado estão [nao verificado]. [nao verificado]

Nenhum arquivo foi criado, editado ou apagado.

## 20/12 06:31 · sessao f26fce53d0a0 · - · - · origem=Ronald (tmux)

- **K10c — produção.** A célula é lida em `celula.py:891`, antes do gancho de `montar_dna`, e a decisão utiliza essa instância desatualizada em `celula.py:908-913`. O teste demonstra a mudança em `app/ponto/tests/test_kaua_feriado_pela_tela.py:475-491`.
- **Quatro vermelhos O10-D — uma causa de teste.** As fixtures nasceram sob C, cujo registro permanece na transação do `TestCase`. A porta reutiliza essas travas, enquanto os selos capturam somente SQL posterior. `app/ponto/tests/test_o10b_editar_dia_troca.py:69-93`, `app/ponto/tests/test_o10d_permuta_reciproca.py:41-54,610-636`, `app/ponto/portas/celula.py:185-193,400-422`.
- **E2 — teste.** Os três callbacks incluem os dois sentinelas no-op de E e C e a reavaliação efetiva do E2. O teto de quatro consultas permanece obrigatório. `app/folha/export.py:582-618`, `app/chamados/services/trava_do_colaborador.py:32-49,74-84`, `app/ponto/portas/celula.py:773-790`, `app/chamados/tests/test_jv1_volta2_lugar_e_ciclo.py:320-335`.
- **Reduzir a aquisição incondicional de E nos atos humanos.** A edição veta o nascimento pós-demissão antes de exigir E. A troca compõe edições e desfaz o par recusado. A permuta possui guarda própria de desligamento sob C. Conservar C e releitura do dono, já necessária para serializar o desligamento. `app/ponto/portas/celula.py:157-175,891-917,1069-1078,1200-1208,1349-1352`, `app/colaboradores/services/desligamento.py:156-184,230-232`.
- A retirada de E demanda preservar a lavratura eventual do cartório em edição com transação externa. `app/ponto/services/cartorio.py:2430-2456`. O impacto efetivo está [nao verificado].
- O10-D tem a porta em produção e a fatia da tela aberta. `app/docs/BACKLOG.md:2805`.

## 20/12 06:31 · sessao 658901ce1e71 · - · - · origem=Ronald (tmux)

- **Grade B1 — defeito do teste.** O dublê de vínculo omite `colaborador_id`, exigido pelo novo carregamento do dono. D5 está correto e conserva a prova das lâmpadas por ocorrência. `app/ponto/tests/test_atela_pergunta_sem_par.py:237-244,266-280`, `app/escala/utils.py:1435-1444`, `app/escala/models.py:1008`.
- **Modal O50 — defeito da fixture.** A fixture registra somente o ato, deixando vazio o texto corrente. A leitura composta vigente consulta esse texto e exige instante e texto para reconhecer uma resposta. A tela corretamente mostra espera. `app/ponto/tests/test_o50_celula_apos_desligamento.py:1381-1390`, `app/chamados/models.py:3050-3051,5150-5163`, `app/chamados/juizes.py:1745-1754`, `app/templates/chamados/partials/modal_fio.html:220-225,356-357`.
- D6 deve exigir a escrita do par pela porta `DecisaoPergunta.registrar(..., projecao=...)`, com dono travado e mesmo instante, preservando integralmente as asserções. `app/chamados/models.py:5328-5335`, `app/chamados/services/disputa_emissao.py:1700-1740`, `app/ponto/tests/test_o50_celula_apos_desligamento.py:1388-1394`. O resultado após a cura está [nao verificado].

Nenhum arquivo alterado.

## 20/12 06:31 · sessao 0d25663b6d14 · - · - · origem=Ronald (tmux)

### E2, lavra e R6

- **E2 — defeito do teste.** A fixture cria vínculo ativo sem células, e o regenerador adquire Empresa e Colaborador pelo nascimento. Os dois registros de trava são sentinelas sem trabalho em `on_commit`. O terceiro callback executa o E2. O teste deve continuar exigindo um único callback funcional e o teto de quatro consultas, excluindo especificamente os dois tipos de sentinela. O resultado após essa correção permanece [nao verificado]. `app/chamados/tests/test_jv1_volta2_lugar_e_ciclo.py:71-81,319-335`, `app/ponto/portas/celula.py:400-420,773-790`, `app/folha/export.py:582-618`, `app/chamados/services/trava_do_colaborador.py:34-84`.

- **Lavra — defeito do teste por dependência da forma textual.** O ternário preserva a condição, o argumento mantém o default vazio e a trilha continua registrando o motivo. D2 pode restaurar o `if/else` em `ler_insumos`, conservando a consulta independente de `lavra_pos` para o nascimento posterior à demissão. `app/ponto/tests/test_contract_competencia_lavrada.py:123-133`, `app/ponto/portas/celula.py:238,385-395,426-435,608-616`.

- **R6 — defeito do teste.** A releitura do vínculo entrega outra instância do mesmo colaborador. A identidade relevante é o PK. D4 conserva as asserções que verificam chamadas, datas e competências distintas. `app/ponto/tests/test_r6_dinheiro_acompanha_cadastro.py:89-106`, `app/ponto/portas/celula.py:355-365,414-420,624-629,1570-1581`.

Essas três correções preservam as regras vigentes de competência e dinheiro. Eliminar as travas do nascimento ordinário para satisfazer a contagem do E2 reabriria a concorrência que motivou a releitura do desligamento. O custo adicional de aquisição das travas durante a escrita existe, porém seu impacto medido está [nao verificado]. `app/docs/LEIS.md:160-161`, `app/ponto/portas/celula.py:179-197,400-441`.

O BACKLOG já destina a uma fila própria a concorrência da guarda da lavra e a empresa da instância na edição, enquanto a O10-D mantém aberta a fatia de tela. A O50 tem como primeiro objeto o gerador e reserva o passivo a ato posterior com DIFF e autorização própria. `app/docs/BACKLOG.md:2804-2805,1513`.

## 20/12 06:26 · sessao 656b184f40f4 · VINCULO-DE-HOJE-FORA-DO-CENSO · construtor · origem=Code

RESUMO: verde 0 | proximo: Code executar RED-CERTO, mutantes e suite | onde: app/core/tests/test_smoke_clique_painel_situacional_busca.py:207

**Construção concluída na cópia**, sobre a base `9a17b298bea3e9ad96396414280e10bf7ce81ec9`.

- D1–D2. A busca envia `q` ao servidor. A definição instalada pelo partial prevalece sobre a do dashboard, carregada anteriormente no cabeçalho. O filtro local por nome saiu. `app/templates/colaboradores/partials/painel_situacional.html:161,224,257`, `app/templates/core/dashboard2.html:28`.
- D3. O texto, o foco e o cursor são capturados antes da substituição do painel. Respostas superadas são descartadas e as sentinelas dos lotes pertencem ao painel substituído. `app/templates/colaboradores/partials/painel_situacional.html:180,313`.
- D4. Termos incompletos usam `palavras_do_nome` e `_so_digitos` do próprio juiz. `app/colaboradores/services/situacional.py:18,24`.
- D5. A linha registrada em `app/core/juizes.py:793`, os cartões e o paginador foram preservados. `app/templates/colaboradores/partials/painel_situacional.html:45`.

**Prova de construção.** `python3 -m py_compile` passou nos três arquivos Python. `git diff --check` não apontou erros. Suite, REDs e mutantes aguardam execução pelo Code. A tentativa adicional de verificar a sintaxe JavaScript encontrou `node` ausente no ambiente. [nao verificado] [nao verificado]

## RED-CERTO

| Decisão | Mutante | Teste que deve matá-lo | [nao verificado]
|---|---|---|
| D1 | Retirar `name="q"` | Busca por matrícula, CPF e nome deixa de entregar o recorte esperado. `app/core/tests/test_smoke_clique_painel_situacional_busca.py:207` |
| D2 | Restaurar `_qi`, `q` e a comparação com `data-nome` | As linhas encontradas pelo servidor ficam invisíveis. `app/core/tests/test_smoke_clique_painel_situacional_busca.py:218` |
| D3 | Retirar a atribuição `novaBusca.value=texto` | A primeira resposta apaga a segunda etapa digitada. `app/core/tests/test_smoke_clique_painel_situacional_busca.py:226` |
| D4 | Restaurar `if f_q:` | `da`, `a` e `de` cortam indevidamente o universo. `app/colaboradores/tests/test_lote_situacional_mesmo_recorte.py:119` |
| D5 | Apagar a linha `_selEmp/_emp` | Selo existente do registro de juízes. `app/core/tests/test_contract_juiz_tela.py:34` |

Resultados esperados dos REDs e mutantes **[nao verificado]**.

LEI-AKITA: origem=app/templates/colaboradores/partials/painel_situacional.html, testemunha=core.busca.qs_colaborador, RED=app/core/tests/test_smoke_clique_painel_situacional_busca.py, quem-mais-le=app/colaboradores/views.py:2759,2936 e app/templates/core/_posicao_volta.html:67,77 e app/templates/core/dashboard2.html:20, juizes novos=0, padrao=Single Source of Truth

## Diff

Quatro arquivos na cópia, incluindo o novo smoke. **279 inserções e 11 exclusões.**

```diff
diff --git a/app/colaboradores/services/situacional.py b/app/colaboradores/services/situacional.py
--- a/app/colaboradores/services/situacional.py
+++ b/app/colaboradores/services/situacional.py
@@ -15,13 +15,13 @@

 def filtrar_recorte(colabs_qs, *, f_empresa, f_praca, f_q):
     """Aplica os filtros SQL de empresa, praça e busca da tela e dos lotes."""
-    from core.busca import qs_colaborador
+    from core.busca import _so_digitos, palavras_do_nome, qs_colaborador

     if f_empresa.isdigit():
         colabs_qs = colabs_qs.filter(empresa_id=int(f_empresa))
     if f_praca.isdigit():
         colabs_qs = colabs_qs.filter(posto__praca_id=int(f_praca))
-    if f_q:
+    if f_q and (palavras_do_nome(f_q) or _so_digitos(f_q)):
         colabs_qs = colabs_qs.filter(pk__in=qs_colaborador(f_q).order_by().values('pk'))
     return colabs_qs
diff --git a/app/colaboradores/tests/test_lote_situacional_mesmo_recorte.py b/app/colaboradores/tests/test_lote_situacional_mesmo_recorte.py
--- a/app/colaboradores/tests/test_lote_situacional_mesmo_recorte.py
+++ b/app/colaboradores/tests/test_lote_situacional_mesmo_recorte.py
@@ -60,7 +60,7 @@
         # O termo 7321 casa por nome ou matrícula; CPF exige o número inteiro.
         cls.por_nome = criar(133, posto, 'ALVO 7321', 900133)
         cls.por_cpf = criar(134, posto, 'ALVO CPF', 900134, cpf='[cpf]')
-        criar(135, posto, 'FORA DA BUSCA', 900135)
+        cls.fora_busca = criar(135, posto, 'FORA DA BUSCA', 900135)
         # Casa por nome e cairia no último lote, mas está sem escala vigente.
         criar(136, posto, 'ZZ ALVO JOSÉ SEM ESCALA', 900136, com_escala=False)

@@ -116,6 +116,22 @@
     def test_busca_preserva_o_gate_de_operacao_na_tela_e_no_lote(self):
         self._assert_recorte({'q': 'jose alvo'}, self.alvos)

+    def test_termo_em_edicao_so_filtra_com_palavra_de_busca_ou_digito(self):
+        universo = [*self.alvos, self.fora_praca, self.fora_empresa,
+                    self.por_nome, self.por_cpf, self.fora_busca]
+        for filtros in ({}, {'q': 'da'}, {'q': 'a'}, {'q': 'de'}):
+            with self.subTest(filtros=filtros):
+                self._assert_recorte(filtros, universo)
+
+        # Um só dígito ainda busca por matrícula.
+        alvos = [c for c in self.alvos if '9' in str(c.matricula_hasner)]
+        esperados = sorted([*alvos, self.por_nome, self.por_cpf, self.fora_busca],
+                           key=lambda c: (c.nome, c.pk))
+        self._assert_recorte({'q': '9'}, esperados)
+        # O recorte cabe na primeira página, mas a porta do lote também filtra.
+        lote = self.client.get(self.url_lote, {'q': '9', 'offset': 0})
+        self.assertEqual(self._ids(lote), [c.pk for c in esperados])
+
     def test_lote_recusa_sem_acao_antes_de_consultar_colaborador(self):
         self.client.force_login(self.staff)
         with CaptureQueriesContext(connection) as consultas:
diff --git a/app/templates/colaboradores/partials/painel_situacional.html b/app/templates/colaboradores/partials/painel_situacional.html
--- a/app/templates/colaboradores/partials/painel_situacional.html
+++ b/app/templates/colaboradores/partials/painel_situacional.html
@@ -43,7 +43,6 @@
     var st=getSt();
     st=window.__psFifo(st); setSt(st);
     var _selEmp=document.querySelector("select[name='empresa_id']");var _emp=(_selEmp&&_selEmp.value)?(_selEmp.options[_selEmp.selectedIndex].text||"").trim().toLowerCase():"";
-    var _qi=document.getElementById('ps-q');var q=_qi?_qi.value.trim().toLowerCase():'';
     var tab=document.getElementById('tab-saude');
     if(tab){ Array.prototype.forEach.call(tab.querySelectorAll('tr.ps-row'),function(r){
       var ok=true;
@@ -54,7 +53,6 @@
       if(st.l24==1&&r.getAttribute('data-l24')!=='1')ok=false;
       if(st.geo==1&&r.getAttribute('data-geo')!=='vermelho')ok=false;
       if(st.plats&&st.plats.length&&st.plats.indexOf(r.getAttribute('data-plat'))===-1)ok=false;
-      if(q&&(r.getAttribute('data-nome')||'').indexOf(q)===-1)ok=false;
       r.setAttribute('data-filtered',ok?'0':'1');
     }); }
     var any=!!(st.push||st.login||st.leds.length); [nao verificado]
@@ -159,28 +157,37 @@
     window.__psPage+=d;
     window.__psPaginar();
   };
+  var pedidoPainel=0;
   /*PS_FILTER_PORT*/ window.filtrarPainelAninhado=function(){
     if(window.__psTimer)clearTimeout(window.__psTimer);
     window.__psTimer=setTimeout(function(){
       var root=document.querySelector('[data-ps-root]');
-      var corpo=root?root.parentElement:document.getElementById('painel-aninhado-corpo');
-      if(!corpo)return;
-      var qc=corpo.querySelector('form');
+      if(!root)return;
+      var corpo=root.parentElement;
+      var qc=root.querySelector('form');
       var params=new URLSearchParams();
-      var foco=null,ss=null,se=null,ae=document.activeElement;
       if(qc){
         qc.querySelectorAll('select, input').forEach(function(el){ if(el.name&&el.value!=='')params.set(el.name,el.value); });
         /* sticky praca: '' TEM que ir no GET (ausente = servidor recarrega a pref gravada e o select 'pula' de volta) */
         var _prSel=qc.querySelector("select[name='praca_id']"); params.set('praca_id', _prSel?_prSel.value:'');
-        if(ae&&ae.name&&qc.contains(ae)){ foco=ae.name; try{ss=ae.selectionStart;se=ae.selectionEnd;}catch(e){} }
       }
+      var pedido=++pedidoPainel;
       if(window.__psCtl){try{window.__psCtl.abort();}catch(e){}}
       window.__psCtl=(window.AbortController?new AbortController():null);
       var opt=window.__psCtl?{signal:window.__psCtl.signal}:{};
       fetch('/colaboradores/painel-situacional/?'+params.toString(),opt)
         .then(function(r){return r.text();})
         .then(function(h){
+          if(pedido!==pedidoPainel||!root.isConnected)return;
+          // A pessoa pode ter continuado digitando enquanto este GET respondia.
+          var foco=null,ss=null,se=null,ae=document.activeElement;
+          if(ae&&ae.name&&qc&&qc.contains(ae)){ foco=ae.name; try{ss=ae.selectionStart;se=ae.selectionEnd;}catch(e){} }
+          var busca=root.querySelector('#ps-q');
+          var texto=busca?busca.value:null;
+          // Os lotes antigos têm como alvo sentinelas deste root, removido na troca.
           corpo.innerHTML=h;
+          var novaBusca=corpo.querySelector('#ps-q');
+          if(novaBusca&&texto!==null)novaBusca.value=texto;
           if(window.htmx)try{htmx.process(corpo);}catch(e){}
           if(foco){ var nf=null; var f2=corpo.querySelector('form');
             if(f2)Array.prototype.some.call(f2.querySelectorAll('select, input'),function(el){ if(el.name===foco){nf=el;return true;} return false; });
@@ -247,7 +254,7 @@
       <option value="{{ pr.pk }}" {% if f_praca == pr.pk|stringformat:"s" %}selected{% endif %}>{{ pr.nome }}</option>
       {% endfor %}
     </select>
-    <input type="search" id="ps-q" value="{{ f_q }}" autocomplete="off" oninput="if(window.__painelFiltroApply)window.__painelFiltroApply()" placeholder="Buscar por nome/CPF/matricula"
+    <input type="search" id="ps-q" name="q" value="{{ f_q }}" autocomplete="off" oninput="if(window.filtrarPainelAninhado)filtrarPainelAninhado()" placeholder="Buscar por nome/CPF/matricula"
       style="padding:5px 10px;border-radius:6px;border:1px solid #cbd5e1;font-size:12px;flex:1;min-width:200px;">
   </form>
   <!-- Abas -->
diff --git a/app/core/tests/test_smoke_clique_painel_situacional_busca.py b/app/core/tests/test_smoke_clique_painel_situacional_busca.py
new file mode 100644
--- /dev/null
+++ b/app/core/tests/test_smoke_clique_painel_situacional_busca.py
@@ -0,0 +1,245 @@
+"""Busca digitada no situacional, nas duas portas de abertura do painel."""
+import json
+from datetime import time, timedelta
+from pathlib import Path
+from tempfile import TemporaryDirectory
+from urllib.parse import urlencode
+
+from django.contrib.auth.models import User
+from django.templatetags.static import static
+from django.test import TestCase, override_settings
+from django.urls import reverse
+from django.utils import timezone
+from django.utils.html import json_script
+from django.utils.translation import override
+from freezegun import freeze_time
+
+from colaboradores.models import Colaborador, Empresa, Posto, Praca
+from core.tests.smoke_processo import PRAZO_SMOKE_CHROMIUM_S, executa_com_prazo
+from core.tests.test_smoke_chromium import chromium, renderiza
+from core.tests.test_smoke_clique_feriado_vira_trabalho import CHROMIUM_JS, CSP_FICHA
+from escala.models import EscalaColaborador, TipoEscala
+
+
+SONDA = r"""
+<script>
+const {termos, corrida, urlTela, urlLote} = JSON.parse(document.getElementById('busca-smoke').textContent);
+const registra = medidas => window.smokeRegistra(JSON.stringify({pronto: true, ...medidas}));
+const raiz = () => document.querySelector('[data-ps-root]');
+const campo = () => raiz()?.querySelector('#ps-q');
+const recorte = () => new URLSearchParams(raiz()?.dataset.voltaFiltros).get('q');
+const linhas = () => [...(raiz()?.querySelectorAll('#tab-saude tr.ps-row') ?? [])];
+const ids = () => linhas().map(linha => linha.id);
+const visiveis = () => linhas().filter(linha => linha.getClientRects().length &&
+  getComputedStyle(linha).visibility === 'visible').map(linha => linha.id);
+const espera = async (condicao, prazo = 5000) => {
+  const fim = performance.now() + prazo;
+  while (!condicao() && performance.now() < fim) {
+    await new Promise(resolve => setTimeout(resolve, 15));
+  }
+  return Boolean(condicao());
+};
+const digita = texto => {
+  const input = campo();
+  input.focus();
+  input.value = texto;
+  input.setSelectionRange(texto.length, texto.length);
+  input.dispatchEvent(new Event('input', {bubbles: true}));
+};
+
+// As respostas são GETs reais do Client interceptados pelo CDP. Na corrida,
+// seguramos a entrega de dois fetches e o onload do lote, sem forjar HTML.
+let soltaPrimeira, soltaSegunda, soltaLote, alvoLote, statusLote, loteComLinhas;
+const pedidos = [];
+const fetchReal = window.fetch.bind(window);
+window.fetch = async (url, opcoes) => {
+  const rota = new URL(url, location.href);
+  const q = rota.searchParams.get('q') || '';
+  if (rota.pathname === urlTela) pedidos.push(q); [nao verificado]
+  const resposta = await fetchReal(url, opcoes);
+  if (corrida && rota.pathname === urlTela) {
+    if (q === termos[0] && !soltaPrimeira) {
+      await resposta.clone().text();
+      await new Promise(resolve => {soltaPrimeira = resolve;});
+    }
+    if (q === termos[1]) await new Promise(resolve => {soltaSegunda = resolve;});
+  }
+  return resposta;
+};
+document.body.addEventListener('htmx:beforeSend', evento => {
+  const detalhe = evento.detail;
+  const rota = new URL(detalhe.pathInfo.finalRequestPath, location.href);
+  if (!corrida || rota.pathname !== urlLote || rota.searchParams.get('q') !== termos[0]) return;
+  const xhr = detalhe.xhr;
+  const onload = xhr.onload;
+  alvoLote = detalhe.target;
+  xhr.onload = evento => {
+    statusLote = xhr.status;
+    loteComLinhas = xhr.responseText.includes('class="ps-row"');
+    soltaLote = () => onload.call(xhr, evento);
+  };
+});
+
+window.addEventListener('load', async () => {
+  const botao = document.getElementById('btn-painel-sit');
+  if (botao) botao.click(); // No dashboard, o painel abre por DOMContentLoaded.
+  const pronta = () => campo() && linhas()[0]?.hasAttribute('data-filtered');
+  if (!await espera(pronta)) return registra({motivo: 'Painel não abriu com linhas filtráveis'});
+
+  if (!corrida) {
+    const medidas = [];
+    for (const termo of termos) {
+      const anterior = raiz();
+      digita(termo);
+      const trocou = await espera(() => raiz() !== anterior && recorte() === termo && pronta());
+      medidas.push({termo, trocou, recorte: recorte(), ids: ids(), visiveis: visiveis(), [nao verificado]
+        texto: campo().value, foco: document.activeElement === campo()});
+    }
+    return registra({medidas, pedidos});
+  }
+
+  digita(termos[0]);
+  if (!await espera(() => soltaPrimeira)) return registra({motivo: 'Primeiro GET da busca ausente', pedidos});
+  // A segunda etapa é escrita no mesmo campo, enquanto a primeira resposta espera.
+  digita(termos[1]);
+  soltaPrimeira();
+  if (!await espera(() => recorte() === termos[0] && pronta())) {
+    return registra({motivo: 'Primeiro recorte não foi entregue', pedidos});
+  }
+  const aposPrimeira = {texto: campo().value, foco: document.activeElement === campo(),
+    cursor: campo().selectionStart};
+  if (aposPrimeira.texto !== termos[1]) {
+    return registra({aposPrimeira, pedidos, motivo: 'A primeira resposta apagou a segunda etapa da digitação'});
+  }
+  if (!await espera(() => soltaSegunda && soltaLote)) {
+    return registra({aposPrimeira, pedidos, motivo: 'Segundo GET ou lote antigo ausente'});
+  }
+  // O lote da busca anterior já respondeu, porém ainda não executou o swap.
+  soltaSegunda();
+  if (!await espera(() => recorte() === termos[1] && pronta())) {
+    return registra({aposPrimeira, pedidos, motivo: 'Recorte final não foi entregue'});
+  }
+  soltaLote();
+  registra({aposPrimeira, pedidos, statusLote, loteComLinhas, loteDesligado: !alvoLote.isConnected,
+    texto: campo().value, foco: document.activeElement === campo(), recorte: recorte(),
+    ids: ids(), visiveis: visiveis()});
+});
+</script>
+"""
+
+
+@freeze_time('2026-12-19 15:00:00Z')
+@override_settings(STATIC_ROOT=Path(__file__).resolve().parents[2] / 'static')
+class SmokeCliquePainelSituacionalBuscaTest(TestCase):
+    ABERTURAS = ('core:dashboard', 'core:painel_operacional')
+
+    @classmethod
+    def setUpTestData(cls):
+        cls.admin = User.objects.create(username='admin-smoke-situacional', is_staff=True, is_superuser=True)
+        empresa = Empresa.objects.create(razao_social='Empresa smoke situacional', ativa=True, em_rollout=True)
+        praca = Praca.objects.create(nome='Praca smoke situacional', cidade='Londrina', estado='PR')
+        cls.posto = Posto.objects.create(nome='Posto smoke situacional', empresa=empresa, praca=praca)
+        cls.escala = TipoEscala.objects.create(
+            codigo='SMOKE_SIT_12X36', descricao='Smoke situacional', tipo_ciclo='12x36',
+            hora_inicio=time(7), hora_fim=time(19), minutos_jornada=720)
+        cls.alvo = cls._criar(1, 'JOSÉ DA [nome]', 81751)
+        cls.homonima = cls._criar(2, '[nome] [nome]', 81752)
+        cls.outra = cls._criar(3, 'ANA [nome]', 81753)
+
+    @classmethod
+    def _criar(cls, numero, nome, matricula):
+        cpf = str([cpf] + numero)
+        usuario = User.objects.create_user(username=cpf)
+        colab = Colaborador.objects.create(
+            cpf=cpf, nome=nome, matricula_hasner=matricula, empresa=cls.posto.empresa,
+            posto=cls.posto, usuario=usuario, onboarding_completo=True, situacao='ativo')
+        hoje = timezone.localdate()
+        EscalaColaborador.objects.create(
+            colaborador=colab, posto=cls.posto, tipo_escala=cls.escala,
+            data_inicio=hoje - timedelta(days=30), data_ancora_colaborador=hoje, ativa=True)
+        return colab
+
+    def _medir(self, abertura, termos, *, corrida=False):
+        navegador = chromium()
+        self.assertIsNotNone(navegador, 'Chromium é obrigatório para medir a busca digitada')
+        self.client.force_login(self.admin)
+        url_tela = reverse('colaboradores:painel_situacional')
+        url_lote = reverse('colaboradores:painel_situacional_linhas')
+        pagina = self.client.get(reverse(abertura))
+        self.assertEqual(pagina.status_code, 200)
+        urls = [url_tela, reverse('colaboradores:disponibilidade'), reverse('colaboradores:pendencias_disputa')]
+        for termo in dict.fromkeys([*termos, '']):
+            params = [('periodo', '7d')]
+            if termo:
+                params.append(('q', termo))
+            params.append(('praca_id', ''))
+            qs = urlencode(params)
+            urls.append(f'{url_tela}?{qs}')
+            if corrida:
+                urls.append(f'{url_lote}?{qs}&offset=30')
+        if corrida:
+            urls.extend([f'{url_lote}?&offset=30', f'{url_lote}?offset=30'])
+        respostas = {}
+        with override('pt-br'):
+            for url in urls:
+                resposta = self.client.get(url)
+                self.assertEqual(resposta.status_code, 200, url)
+                respostas[url] = resposta.content.decode()
+
+        html = pagina.content.decode().replace(f'src="{static("pwa.js")}"', '', 1)
+        html = html.replace('<head>', '<head>' + CSP_FICHA, 1)
+        sonda = json_script({'termos': termos, 'corrida': corrida, 'urlTela': url_tela,
+                             'urlLote': url_lote}, 'busca-smoke') + SONDA
+        with TemporaryDirectory(prefix='smoke-situacional-busca-') as destino:
+            caminho = renderiza(html, destino, sonda=sonda)
+            respostas_path = Path(destino) / 'respostas.json'
+            respostas_path.write_text(json.dumps(respostas), encoding='utf-8')
+            processo = executa_com_prazo(
+                ['node', str(CHROMIUM_JS), navegador, caminho, '1366'

[truncado em 20000 de 22993 caracteres]

## 20/12 06:21 · sessao f6020568c5ab · SELOS-LENTOS-CENSO-300 · verificador · origem=Code

RESUMO: bloqueia 2 | fila 2 | proximo: corrigir D1, rodar M1, M2 e bateria integral na vez da VM | onde: bin/tests/test_codex_n_vagas.sh:213

## 1. Equivalência dos três shims — D1

| Shim | Base | Árvore atual |
|---|---|---|
| Git | Um `readlink` por descritor | Um `readlink -z` para todos |
| Python3 | Um `readlink` por descritor | Um `readlink -z` para todos |
| Docker | Um `readlink` por descritor | Um `readlink -z` para todos |

Os três preservam os padrões `*construtor.vaga*` e `*/vagas/vaga.*`, o prefixo da linha gravada e o arquivo de destino. (`bin/tests/test_codex_n_vagas.sh:210–219`, `:296–304`, diff x_1)

| Condição do descritor | Resultado |
|---|---|
| Alvo estável correspondente ao filtro | Ambos acusam. |
| Descritor desaparecido | Ambos descartam o descritor e podem acusar os seguintes. |
| Link com alvo inexistente | Ambos leem o destino textual, quando disponível. |
| Espaço ou quebra de linha interna | Ambos preservam o conteúdo. |
| Quebras de linha finais | O novo laço reproduz a remoção feita pela substituição de comando antiga. |
| Pipe interno, com `lastpipe` desabilitado | A enumeração anterior ao pipe preserva os descritores do shim. |

Referências da comparação acima: `bin/tests/test_codex_n_vagas.sh:212–217`, `:298–303`, diff x_1.

### BLOQUEIO 1 — `lastpipe` esconde descritor herdado

Com a opção Bash `lastpipe` ativa, o último elemento do pipeline pode executar no próprio shim. O descritor 0 passa temporariamente a apontar para o pipe enquanto `readlink` consulta `/proc/$$/fd/0`. (`bin/tests/test_codex_n_vagas.sh:213`, `:299`)

Reproduzi a perda com o arquivo existente `bin/codex_vagas.conf`, aberto somente para leitura. A leitura antiga mostrou seu caminho, a nova mostrou `pipe:[...]`, e o caminho original reapareceu após o pipeline. Reprodução do efeito usando um arquivo de vaga já provisionado:

```bash
bash -O lastpipe -c '
  exec 0<"$1"
  readlink /proc/$$/fd/0
  fds=(/proc/$$/fd/*)
  readlink -z -- "${fds[@]}" 2>/dev/null |
    while IFS= read -r -d "" l; do
      printf "%q\n" "$l"
    done
' _ "$VV/vaga.1"
```

Se a vaga estiver exclusivamente no fd 0, o filtro antigo acusa o vazamento e o novo pode perdê-lo. A sonda precisa manter os descritores originais do shim durante a leitura. (`bin/tests/test_codex_n_vagas.sh:212–217`, `:298–303`)

A ativação de `lastpipe` na VM é [nao verificado].

### BLOQUEIO 2 — limite de argumentos permite falso verde [nao verificado]

A chamada única introduz um limite agregado de argumentos. Se `exec` falhar por `E2BIG`, nenhum descritor será examinado, o consumidor receberá EOF e o shim continuará. O caso antigo ainda conseguia consultar cada descritor individualmente. (`bin/tests/test_codex_n_vagas.sh:213–219`, `:299–306`, diff x_1)

Reprodução isolada, somente leitura:

- Abrir um arquivo existente e duplicar seu descritor nos fds 10 a 6009.
- Limitar a pilha do processo de reprodução a 512 KiB.
- Executar uma leitura individual e, em seguida, a leitura agregada da árvore atual.

Resultado observado na cópia, com `bin/codex_vagas.conf` como alvo:

```text
antigo fd10: .../bin/codex_vagas.conf
descritores: 6004
registros recebidos da leitura agregada: 0
PIPESTATUS: 126 0 0
```

Com um arquivo de vaga como alvo, essa falha elimina a testemunha que `lease_fds` procura. O caso considera verde a ausência dos arquivos `fd_vaga.*`. (`bin/tests/test_codex_n_vagas.sh:715`)

A quantidade máxima de descritores herdados na VM é [nao verificado].

Os dois bloqueios são regressões reproduzíveis da sonda introduzida nesta volta. A ocorrência durante a bateria normal permanece [nao verificado].

## 2. Escopo e identidade do cache — D2

**Conforme no fluxo atual.**

- Cada lote inicia outro Bash, cria seu próprio diretório temporário, inicializa seu próprio repositório e declara seu próprio cache. (`bin/tests/test_codex_n_vagas.sh:111–125`, `:149`, `:183`, `:1439`)
- A chave é `":$1"`, preservando o conteúdo integral recebido. Conteúdo vazio, conteúdo composto por espaços e conteúdos com valores distintos têm entradas próprias. (`bin/tests/test_codex_n_vagas.sh:185–193`)
- O conteúdo vazio gera a árvore sem `bin/codex_vagas.conf`. (`bin/tests/test_codex_n_vagas.sh:188–192`)
- Cada publicação continua executando `commit-tree` e `update-ref`. (`bin/tests/test_codex_n_vagas.sh:195`)

O cache depende da permanência de `$T/vivo` durante o lote. As chamadas atuais respeitam essa condição. O identificador armazenado pressupõe que o objeto continua disponível nesse repositório. (`bin/tests/test_codex_n_vagas.sh:125`, `:149`, `:183–195`)

Não encontrei chamada de `_conf` em subshell. Os casos e mutantes executam suas funções no shell do respectivo lote, enquanto os subshells do wrapper são lançados por `_roda`, `_prende` e `_bg`. (`bin/tests/test_codex_n_vagas.sh:344–355`, `:860–865`, `:1282`, `:1300`, `:1424`)

Uma futura chamada em subshell herdaria uma cópia do cache, publicaria no mesmo repositório e perderia as novas entradas ao terminar. (`bin/tests/test_codex_n_vagas.sh:183–195`)

## 3. Falhas Git em `_conf`

A premissa de que a falha antiga derrubava automaticamente o caso não procede. O selo usa `set -uo pipefail`, e as chamadas intermediárias de Git já careciam de tratamento explícito de erro. (`bin/tests/test_codex_n_vagas.sh:25`, `:184–195`, diff x_1)

Na versão atual:

- Um identificador vazio pode ser atribuído ao cache.
- A leitura seguinte interpreta esse valor como ausência e refaz a árvore.
- `commit-tree` e `update-ref` continuam sujeitos a falha. [nao verificado]
- Diversos chamadores prosseguem sem verificar o retorno de `_conf`.

(`bin/tests/test_codex_n_vagas.sh:186–195`, `:402`, `:471–474`)

**Fila 1 — tratamento de falhas de publicação.** A ausência de verificação explícita já existia na base. Convém impedir que uma publicação malograda deixe o caso prosseguir com a referência anterior. (`bin/tests/test_codex_n_vagas.sh:195`, `:402`, `:471–474`)

## 4. Inventário e custo — D3

O diff fornecido contém três regiões modificadas, correspondentes ao cache e aos três shims. Nenhuma delas altera casos, tabela de mutantes, mensagens de falha ou prazos existentes. (`bin/tests/test_codex_n_vagas.sh:183–195`, `:210–219`, `:296–304`, diff x_1)

| Item | Árvore conferida |
|---|---:|
| Casos distintos | 57 |
| Mutantes | 88 |
| Lotes | 6 |
| Teto do selo na bateria de host | 300 s |

(`bin/tests/test_codex_n_vagas.sh:111–112`, `:1276–1279`, `:1303–1390`, `bin/suite_impacto_host.sh:19`, `bin/tests/test_suite_impacto.py:965`)

A cópia disponibilizada não contém `.git`. A comparação independente, byte a byte, contra o commit-base informado permanece [nao verificado]. A comparação possível foi feita pelo diff fornecido e pelo código presente. [nao verificado]

### Contagem estática de processos externos

| Operação | Base | Atual |
|---|---:|---:|
| `readlink` por shim com D descritores | D | 1 |
| Git por conf não vazio, árvore já armazenada | 5 | 2 |
| Git por conf vazio, árvore já armazenada | 3 | 2 |
| Comandos externos fixos por `_limpa_vagas`, com cache preenchido | 10 | 7 |

O último cálculo considera quatro `rm`, um `mkdir` e a publicação de N=2. Os comandos variáveis de espera e soltura ficam fora dessa contagem. (`bin/tests/test_codex_n_vagas.sh:184–201`, `:212–217`, `:298–303`, `:360–369`, `:391–402`)

Medição dinâmica da redução de processos e do tempo integral sob carga [nao verificado].

## 5. Quem lê os resultados

| Dado | Leitor e contrato |
|---|---|
| `fd_vaga.*` | `lease_fds` reprova pela existência de qualquer arquivo. A ordenação e a deduplicação servem ao diagnóstico. (`bin/tests/test_codex_n_vagas.sh:715`) |
| Limpeza de `fd_vaga.*` | `_limpa_vagas` remove os registros do cenário. (`bin/tests/test_codex_n_vagas.sh:402`) |
| Conf publicado | Wrapper lê o blob de `refs/heads/main`, extrai N e prazo da meta e valida os valores. (`bin/codex_pergunta.sh:615–624`) |
| N na autorização | Wrapper relê N sob a meta. (`bin/codex_pergunta.sh:1094–1106`) |
| Conf no orquestrador | `acorda.py` também lê o blob de main e exige um único N válido. (`bin/acorda.py:162–166`) |
| Veredito do selo | Pai confere resultados, identidade das unidades, inventário e mortes dos mutantes. (`bin/tests/test_codex_n_vagas.sh:1437–1471`) |
| Resultado da bateria | Executor de host decide pelo retorno do selo e distingue timeout. (`bin/suite_impacto_host.sh:47–67`) |
| Resultado da volta | `_roda_host` interpreta o retorno e o diagnóstico da bateria. (`bin/volta_intermediaria.sh:16–28`) |

Nenhum leitor de `fd_vaga.*` exige quantidade ou ordem de linhas. A gravação anterior ao `exec` é importante para testemunhar os descritores do shim. O pipeline atual continua síncrono, ressalvadas as perdas demonstradas nos dois bloqueios. (`bin/tests/test_codex_n_vagas.sh:213–219`, `:299–306`, `:715`)

## 6. Mordida dos mutantes

**M1:** injeta vazamentos reais nos três shims, usando os fds 0 e 9. A falha relatada corresponde exatamente à asserção de `lease_fds`. (`bin/tests/test_codex_n_vagas.sh:715`, mutante M1 do anexo x_2)

**M2:** força uma chave constante. A árvore inicial N=2 passa a ser reutilizada em publicações inválidas e no cenário sem conf, contrariando as recusas exigidas. (`bin/tests/test_codex_n_vagas.sh:185–198`, `:468–479`, mutante M2 do anexo x_2)

Os REDs relatados são coerentes com as respectivas mutações. Reexecução independente na VM [nao verificado].

**Fila 2 — granularidade da prova de equivalência.**

- M1 ainda morre se apenas um dos três shims detectar o vazamento. Também pode morrer pelo fd 9 enquanto perde o fd 0, como no bloqueio 1. (`bin/tests/test_codex_n_vagas.sh:715`, mutante M1 do anexo x_2)
- M1 injeta caminhos de vagas numeradas. Uma regressão limitada ao padrão `construtor.vaga` poderia sobreviver. (`bin/tests/test_codex_n_vagas.sh:216`, `:302`, mutante M1 do anexo x_2)
- Uma normalização indevida de espaços na chave poderia sobreviver aos casos atuais, cujos conteúdos são produzidos em formatos fixos. (`bin/tests/test_codex_n_vagas.sh:197`, `:468–474`)

## 7. Classes históricas de reprovação — D4 e MAO UNICA

| Classe | Veredito nesta volta |
|---|---|
| Selo sem mordida | **Bloqueia.** Há duas condições reproduzíveis de perda da testemunha. (`bin/tests/test_codex_n_vagas.sh:213`, `:299`, `:715`) |
| Desligamento por ambiente | **Bloqueio 1.** `_env` mantém a sonda habilitada, porém `lastpipe` pode prejudicar sua observação. (`bin/tests/test_codex_n_vagas.sh:213`, `:299`, `:338`) |
| Corrida entre processos | **Bloqueio 1.** A leitura pode coincidir com a substituição temporária do fd 0. (`bin/tests/test_codex_n_vagas.sh:213`, `:299`) |
| Segundo escritor | Nenhum novo publicador de main ou arquivo de testemunha identificado no diff. (`bin/tests/test_codex_n_vagas.sh:195`, `:216`, `:302`) |
| Comparação por forma | O cache utiliza conteúdo integral, e a prova final conserva a conferência dos resultados e identidades das unidades. (`bin/tests/test_codex_n_vagas.sh:185–193`, `:1453–1466`) |

## Conferência final

- `bash -n` passou na cópia. (`bin/tests/test_codex_n_vagas.sh:1`)
- Nenhum arquivo foi criado, editado ou apagado durante esta verificação.
- Bateria integral, M1 e M2 aguardam a vez da VM [nao verificado].

O bloqueio decorre exclusivamente das duas perdas de observação introduzidas em D1. (`bin/tests/test_codex_n_vagas.sh:213`, `:299`)

## 20/12 06:15 · sessao 24b2a4549a56 · SELOS-LENTOS-CENSO-300 · construtor · origem=Code

RESUMO: verde 0 | proximo: Code conferir os REDs e medir o selo integral | onde: bin/tests/test_codex_n_vagas.sh:183

## SELOS-LENTOS-CENSO-300 — nv1

### Decisões implementadas

- **D1.** Os três shims enumeram os descritores do próprio processo antes do pipe e executam um único `readlink -z`. Preservam o filtro, o formato e os arquivos de registro. A leitura consome todos os resultados disponíveis, inclusive quando um descritor desaparece. (`bin/tests/test_codex_n_vagas.sh:210`, `:296`)
- **D2.** Cache associativo indexado pelo conteúdo integral do conf, com prefixo que admite conteúdo vazio. Cada publicação executa `commit-tree` e `update-ref`. (`bin/tests/test_codex_n_vagas.sh:183-195`)
- **D3.** Conferência contra a base confirmou 57 casos distintos, 88 mutantes distintos e seis lotes. Casos, tabela e veredito são idênticos byte a byte. Teto de 300 s preservado. (`bin/tests/test_codex_n_vagas.sh:111-112`, `:419`, `bin/suite_impacto_host.sh:19`)
- **D4.** A sonda mantém sua habilitação em todas as chamadas do wrapper pelo `_env`. Nenhuma opção de desligamento introduzida. (`bin/tests/test_codex_n_vagas.sh:338`)

### Contagem de processos

Contagem estática das chamadas externas.

| Operação | Base | Final |
|---|---:|---:|
| `readlink` por shim, com D descritores enumerados | D | 1 |
| Git por `_conf` não vazio, com árvore em cache | 5 | 2 |
| Git por `_conf` vazio, com árvore em cache | 3 | 2 |
| Comandos externos fixos por `_limpa_vagas` | 10 | 7 |

A sonda passa de D substituições de comando para um pipe com dois processos, o `readlink` e o shell que filtra os resultados. (`bin/tests/test_codex_n_vagas.sh:212-217`, `:298-303`)

Cada limpeza executa quatro `rm`, um `mkdir` e a publicação de N=2, cuja árvore já foi armazenada pela publicação inicial. Os comandos variáveis de soltura e espera permanecem idênticos. (`bin/tests/test_codex_n_vagas.sh:198`, `:201`, `:360-369`, `:391-402`)

Contagem dinâmica de processos pelo `strace` bloqueada pelo sandbox. Tempo integral sob carga [nao verificado].

### Provas executadas

- `bash -n` e `git diff --check` passaram. Único arquivo modificado: `bin/tests/test_codex_n_vagas.sh:183`. Temporários das execuções removidos.
- `SO_CASOS='lease_fds vagas_n teto vagas1'` retornou **rc 3, zero falhas**, conforme o contrato da rodada isolada. (`bin/tests/test_codex_n_vagas.sh:1280-1284`)
- Bateria integral [nao verificado].

### M1 — descritor de vaga chega aos shims

Injeta descritores de duas vagas nos três shims, imediatamente antes da asserção existente.

Resultado observado: **rc 1, uma falha**, com `lease_fds: git/docker/python3 viram fd de vaga`, registrando ambas as vagas para cada shim. (`bin/tests/test_codex_n_vagas.sh:715`)

```diff
diff --git a/bin/tests/test_codex_n_vagas.sh b/bin/tests/test_codex_n_vagas.sh
--- a/bin/tests/test_codex_n_vagas.sh
+++ b/bin/tests/test_codex_n_vagas.sh
@@ -714,0 +715,3 @@
+  for l in git python3 docker; do
+    SHIM_FD="$T/fd_vaga" TESTE_DOCKER_ARGV="$T/docker_argv" "$T/fakebin/$l" --version 0<"$VV/vaga.1" 9<"$VV/vaga.2" >/dev/null
+  done
```

### M2 — cache ignora o conteúdo

Substitui a chave integral por uma constante, fazendo as publicações reutilizarem indevidamente a primeira árvore.

Resultado observado: **rc 1, 33 falhas** em `vagas_n`, incluindo `FALHA: vagas_n/'0': rc=0 (esperado 2)` e falhas no conf ausente. (`bin/tests/test_codex_n_vagas.sh:468-479`)

```diff
diff --git a/bin/tests/test_codex_n_vagas.sh b/bin/tests/test_codex_n_vagas.sh
--- a/bin/tests/test_codex_n_vagas.sh
+++ b/bin/tests/test_codex_n_vagas.sh
@@ -185 +185 @@
-  local b tb tr c chave=":$1"
+  local b tb tr c chave=":constante"
```

Ambos passaram em `git apply --check --recount --unidiff-zero`, foram executados e tiveram suas alterações revertidas na cópia. A certificação integral cabe ao Code e ao opus verificador. (`bin/tests/test_codex_n_vagas.sh:1442`)

**LEI-AKITA:** origem=bin/tests/test_codex_n_vagas.sh:183, testemunha=veredito do próprio selo, RED=M1 e M2, quem-mais-le=bin/suite_impacto_host.sh:47, juizes novos=0, padrao=n/a (instrumento).

## 20/12 06:10 · sessao 61c3bfd85f70 · CLOCK-INJECTION-RESTO · leitura · origem=Code

RESUMO: achado | proximo: medir os universos atingidos e injetar o relogio desde as bordas | onde: app/escala/folgas.py:561, app/colaboradores/services/vinculo.py:99, app/ponto/services/cartorio.py:2414

## 1. Triagem dos sítios

Os casos abaixo são entradas concretas deduzidas do código. A incidência e o prejuízo efetivo em produção estão [nao verificado].

- **`aplicar_folgas_em_lote` — SEM EFEITO.** O default que lê o relógio permanece (`app/escala/folgas.py:444,449`). O único chamador de produção, a confirmação do Plano de Folgas, injeta `agora` e `hoje` derivados do mesmo instante (`app/escala/views_plano_folgas.py:236-247`). Nenhum chamador de produção omite o argumento. O efeito residual no cartório está descrito abaixo.

- **`reparentar_folga` — ACHADO.** Permanece o default (`app/escala/folgas.py:520,561`). Omitem o dia o command `reparentar_folgas --apply` a cada item e o signal de criação/alteração de vigência do vínculo, pelo wrapper (`app/escala/management/commands/reparentar_folgas.py:26-34`, `app/escala/signals.py:185-204`, `app/escala/folgas.py:578-590`). A relavra também consulta o relógio (`app/escala/folgas.py:295`). Exemplo: empresa com corte 21, command iniciado em 20/10 às 23h59, folga manual de 20/10 presa no vínculo encerrado em 19/10, destino 12x36 com âncora 20/10 e célula gerada de trabalho. Após 00h00, a competência mudou e a migração entra em `so_rejulgar`, sem regenerar aquela célula. A leitura anterior à virada regeneraria o dia (`app/escala/folgas.py:299-314,564-574`, `app/escala/models.py:1388-1397,1441-1467`, `app/ponto/janelas.py:23-75`). Grava FK e pode deixar grade, ata e dinheiro divergentes (`app/ponto/portas/celula.py:345-364,465-470,572-581`).

- **`recusa_ancora_futura` — ACHADO.** Permanece o default (`app/escala/models.py:1085,1112-1119`). Omitem `hoje` o `julgar_vinculo`, que já leu o dia para o piso, e `corrigir_escala_retroativa`, que lê o dia na projeção e novamente na regeneração (`app/colaboradores/services/vinculo.py:99,162-165`, `app/colaboradores/management/commands/corrigir_escala_retroativa.py:67,185-189,227`). Exemplo: Salvar vínculo às 23h59 de 20/12, colaborador ativo com posto, 12x36, início 20/12 e âncora 21/12. Após 00h00, `max(hoje,data_inicio)` admite a âncora que seria recusada no instante inicial. Grava cadastro e permite regeneração, com efeito potencial no dinheiro (`app/colaboradores/services/vinculo.py:313-330,355-371`).

- **`escala_auto_executor` — ACHADO.** Permanecem os defaults de `inicio_do_efeito`, `aplicar_no_vinculo` e `desfazer` (`app/escala/services/escala_auto_executor.py:24-31,87-111,118-150`). O command `ajustar_escalas_auto` omite `hoje` na aplicação e no desfazimento. O DRY da mesma execução também lê o dia internamente, por vínculo (`app/escala/management/commands/ajustar_escalas_auto.py:39,58,95`, `app/escala/services/escala_auto.py:76-82,163-182`). Exemplo: empresa corte 21, 6x1 ativo elegível à proposta automática A7, `--apply --so-automaticas` com aval válido, DRY em 20/12 às 23h59 e aplicação em 21/12 às 00h00. O início calculado passa de 21/12 para 21/01. Vínculos do mesmo lote podem receber competências distintas (`app/escala/services/escala_auto.py:89-100`, `app/escala/services/escala_auto_executor.py:29-31,98-108`). Grava template, vínculo, células e histórico, alterando o previsto futuro (`app/escala/services/cadastro_tipo.py:425-448`, `app/escala/services/escala_auto_executor.py:103-113`).

- **`furos_diarios.apurar_colab` — SEM EFEITO do default.** Permanece `hoje=None` (`app/escala/services/furos_diarios.py:18-26`). Ambos os chamadores de produção injetam o dia. `apurar` usa seu relógio e `pos_vinculo` transmite `hoje+1`, incluindo o dia corrente deliberadamente (`app/escala/services/furos_diarios.py:65-67,98`, `app/colaboradores/services/pos_vinculo.py:62-89`). Há, contudo, **efeito no fluxo de `apurar`**. A seleção de colaboradores lê outro relógio (`app/escala/services/furos_diarios.py:81`, `app/colaboradores/queries.py:62-64`). Às 23h59 de 20/12, com vínculo terminando nesse dia e ata de trabalho com furo em 19/12, a seleção executada após 00h00 pode excluir o colaborador ativo que ainda não possui `FuroDiario`. A apuração deixa de gravá-lo (`app/escala/services/furos_diarios.py:88-108`). Afeta dado gravado e leitores operacionais (`app/ponto/portas/celula.py:1893-1904`, `app/ponto/services/deslogados.py:94-101`).

- **`vinculo.julgar_vinculo` — ACHADO.** Na cópia, a leitura é incondicional, sem parâmetro de relógio (`app/colaboradores/services/vinculo.py:90,99`). Chamadores: POST do vínculo, cuja leitura começa no juiz; régua de realocação, que já recebe ou obtém `hoje`; prévia e confirmação do chat, que recebem as datas da proposta; censo `--curar`, que já capturou o relógio na abertura do command (`app/colaboradores/views.py:466-478`, `app/escala/regua_defesa.py:307-314`, `app/escala/views.py:706,731-741`, `app/colaboradores/services/troca_pelo_chat.py:58,72-75`, `app/core/views_ia.py:957-975,1017-1034`, `app/ponto/management/commands/censo_fase_12x36.py:65-69,269,427-428`). O mesmo julgamento lê novamente na recusa da âncora e no impacto da troca. A entrada 12x36 descrita acima demonstra mudança de aceite. O executor ainda captura outro dia (`app/colaboradores/services/vinculo.py:162-171,224`, `app/escala/services/impacto_troca.py:22-42`). Efeito sobre cadastro e possível dinheiro.

- **`_copiar_folga_padrao` — ACHADO.** Leitura interna incondicional, sem parâmetro (`app/colaboradores/services/vinculo.py:180-195`). Os dois chamadores estão no executor, que já possui `_hoje` (`app/colaboradores/services/vinculo.py:224,314,330`). Exemplo: Salvar vínculo 6x1 sem folga semanal fixa às 23h59 de 30/11, calendário padrão indicando folga em 30/11 e sem lançamento manual. A cópia às 00h00 de 01/12 fotografa dezembro e janeiro, quando o relógio inicial determinaria novembro e dezembro. Pode omitir a folga de 30/11. Grava `FolgaDia`, modifica o trabalho previsto e pode repercutir no dinheiro (`app/escala/folgas.py:194-213,231-234`, `app/escala/models.py:1393-1397,1430-1467`, `app/ponto/portas/celula.py:567-581`).

- **`pos_vinculo.reconciliar_apos_vinculo` — ACHADO.** Leitura interna incondicional (`app/colaboradores/services/pos_vinculo.py:56,62-63`). Chamam o executor do vínculo, que já possui `_hoje`, a correção retroativa, que já leu o dia duas vezes, e Resolver dia, cujos vereditos capturam `agora` após a trava (`app/colaboradores/services/vinculo.py:224,373-374`, `app/colaboradores/management/commands/corrigir_escala_retroativa.py:67,227,238`, `app/ponto/views.py:3566-3578`, `app/ponto/services/veredito_celula.py:365-377`). Exemplo: correção retroativa iniciada às 23h59 de 20/12, vínculo sem fim e célula de trabalho de 21/12, turno 00h–06h, sem batidas. Se a regeneração terminar às 06h30 de 21/12, o pós-vínculo inclui e julga um dia adicional, podendo gravar seu `FuroDiario`. Com o relógio inicial esse dia estaria fora do ato (`app/colaboradores/services/pos_vinculo.py:62-92`, `app/ponto/services/cartorio.py:2460-2465`, `app/escala/services/furos_diarios.py:24-56`). Grava ata, cobrança, furos e trilha.

- **`cartorio.julgar_celula` — ACHADO.** Permanece `agora=None` com leitura interna (`app/ponto/services/cartorio.py:2406,2414-2415`). Omitem o relógio os signals de batida, ausência e justificativa, que julgam por dia e, na ausência, já calculam um teto civil (`app/ponto/signals.py:97-114,149-204`); o signal de chamado, que obtém o dia do fato (`app/chamados/signals.py:202-241`); Cobrar dia, que já leu `localdate` (`app/chamados/services/cobrar_dia.py:27-41`); a reescrita da célula, que já recebe `hoje` da regeneração/edição (`app/ponto/portas/celula.py:480-547,745-784`); o pós-vínculo, que já possui `hoje` (`app/colaboradores/services/pos_vinculo.py:62,80`); `cobrar_furos_sem_cobranca`, cujo `medir` já leu o dia (`app/ponto/services/furos_sem_cobranca.py:53,128`, `app/ponto/management/commands/cobrar_furos_sem_cobranca.py:18-30`); `rejulgar_ausencia_em_folga`, que leu o dia da janela (`app/ponto/management/commands/rejulgar_ausencia_em_folga.py:49-78`); e `curar_residuo_bug115`, que já possui `hoje` no command (`app/ponto/management/commands/curar_residuo_bug115.py:74,135-146`). A omissão em `_ctx_c2` é um ramo sem chamador de produção identificado, pois o chamador existente fornece o callback que captura e injeta `agora` (`app/chamados/reconciliador.py:895-901,1194`). **Caso concreto:** feriado cadastrado, célula de folga, vínculo vigente de 08h–18h, competência não lavrada e admin autorizado solicita Tornar dia de trabalho às 17h59min59s. A view injeta seu instante na edição, mas o rabo o perde. Às 18h00min01s o cartório admite julgamento que o instante original adiaria (`app/ponto/views.py:3640-3652`, `app/ponto/portas/celula.py:745-784,547`, `app/ponto/services/cartorio.py:2460-2465,2491`). Grava veredito, ata e insumos antes do recálculo mensal (`app/ponto/services/cartorio.py:2192-2227`, `app/ponto/portas/celula.py:572-581`).

### Outro relógio dentro do próprio cartório

Mesmo recebendo `agora`, o portão de afastamento consulta `afastado_na_batida(c)` sem dia, que acaba em `datetime.date.today()` (`app/ponto/services/cartorio.py:1585-1588`, `app/ponto/services/afastado_avisa.py:20-43`, `app/ponto/turnos.py:2857-2864`). Colaborador com situação ativa, ausência de afastamento encerrada em D, furo anterior elegível à cobrança. A lavra iniciada antes da virada de D pode emitir o chamado após a virada, quando o relógio do afastamento muda. O portão decide emissão e gravação de cobrança (`app/ponto/services/cartorio.py:2073-2121,2142-2169`). O fuso efetivo do processo de produção está [nao verificado].

## 2. Grupos com efeito

### A. Migração de folga

- **JA FAZ?** A regeneração já exige `hoje`, assim como a regeneração de futuras do cadastro. O Plano de Folgas injeta o relógio na borda (`app/ponto/portas/celula.py:140-169`, `app/ponto/services/cadastro_futuro.py:37-63`, `app/escala/views_plano_folgas.py:236-247`).
- **QUANTO AFETA?** Consultar `LogAuditoria` com ação `folga_migrada_de_vinculo` ao redor da virada do corte da empresa. Cruzar a migração com `FolgaDia`, vínculo de destino, `CelulaDia` gerada, resultado de `eh_dia_trabalho_calculado`, `DiaPago` e `FechamentoMensal`. Contar células divergentes e diferenças de rubricas, respeitando a guarda de lavra (`app/core/models.py:294-306`, `app/escala/folgas.py:564-574`, `app/escala/models.py:1430-1467`, `app/ponto/models.py:315-350,403-449`). Quantidade [nao verificado].
- **CABE NA ORIGEM?** Sim. Propagar o dia da operação de migração até o wrapper, signal e relavra. Arquivos `app/escala/folgas.py:295,520,578`, `app/escala/signals.py:185`, `app/escala/management/commands/reparentar_folgas.py:26`, `app/escala/views.py:651`.

### B. Cadastro do vínculo, âncora, cópia e pós-vínculo

- **JA FAZ?** O piso recebe dia explícito. O executor já reutiliza `_hoje` na regeneração e no suplemento de futuras. O pós-vínculo já injeta seu dia na apuração de furos (`app/colaboradores/services/vinculo.py:64-80,224,355-366`, `app/colaboradores/services/pos_vinculo.py:89-92`).
- **QUANTO AFETA?** Consultar três universos:
  - Criações e edições de vínculo próximas da meia-noite, em `HistoricoVinculo` e `LogAuditoria`. Comparar início, âncora, piso e impacto para D e D+1. Selecionar especialmente âncora D+1 com início até D (`app/colaboradores/models.py:565-584`, `app/colaboradores/services/vinculo.py:29-44,397-410`, `app/escala/models.py:1112-1119`).
  - Vínculos com calendário padrão copiado na virada mensal. Comparar calendário, fotografia e folgas manuais nos meses envolvidos, cruzando divergências com células e pagamentos (`app/escala/folgas.py:94-121,194-213`).
  - Auditoria `pos_vinculo` próxima da meia-noite, cruzada com janela reconciliada, decisões humanas e `FuroDiario` do dia adicional (`app/colaboradores/services/pos_vinculo.py:62-100`, `app/ponto/services/veredito_celula.py:532-534`).

  Quantidades, recusas ocorridas e instante inicial dos atos históricos [nao verificado].

- **CABE NA ORIGEM?** Sim. Um relógio por POST, confirmação do chat, consulta da régua ou execução do command, propagado até julgamento, executor, impacto, cópia, regeneração e pós-vínculo. Arquivos `app/colaboradores/views.py:466`, `app/colaboradores/services/vinculo.py:90,180,199`, `app/colaboradores/services/troca_pelo_chat.py:58,72`, `app/core/views_ia.py:965,1028`, `app/escala/regua_defesa.py:307`, `app/escala/services/impacto_troca.py:22`, `app/escala/models.py:1085`, `app/escala/folgas.py:162,295`, `app/ponto/management/commands/censo_fase_12x36.py:67,427`, `app/colaboradores/management/commands/corrigir_escala_retroativa.py:67,185,227`, `app/colaboradores/services/pos_vinculo.py:56`, `app/ponto/views.py:3566`, `app/ponto/services/veredito_celula.py:369`.

### C. Escala automática

- **JA FAZ?** Dentro de uma aplicação, o executor já transmite o mesmo `hoje` à definição do início, troca de vínculo e regeneração de futuras (`app/escala/services/escala_auto_executor.py:98-111`).
- **QUANTO AFETA?** Consultar `HistoricoVinculo` dos ajustes automáticos, agrupando por aval, empresa e data local de criação. Cruzar vigência efetivamente gravada com o início da próxima competência para D e D+1. Comparar também as propostas automáticas elegíveis nas duas datas e as células dos intervalos de vigência divergentes (`app/escala/services/escala_auto_executor.py:24-31,109-113`, `app/escala/services/escala_auto.py:163-192`, `app/colaboradores/models.py:548-584`). Instante inicial do command e quantidade atingida [nao verificado].
- **CABE NA ORIGEM?** Sim. Relógio único no `handle`, transmitido ao DRY, seleção do universo, aplicação e desfazimento. Arquivos `app/escala/management/commands/ajustar_escalas_auto.py:31,39,58,95`, `app/escala/services/escala_auto.py:76,163`, `app/escala/services/escala_auto_executor.py:24,87,118`, `app/colaboradores/queries.py:50`.

### D. Universo da apuração de furos

- **JA FAZ?** `apurar_colab` recebe o dia em todos os caminhos existentes. A seleção de colaboradores ainda possui relógio próprio (`app/escala/services/furos_diarios.py:65-98`, `app/colaboradores/queries.py:62`).
- **QUANTO AFETA?** Comparar os universos de colaboradores em operação para D e D+1. Selecionar vínculos que deixam de cobrir a data na virada, cruzando suas atas de trabalho e furos com a ausência ou divergência de `FuroDiario` (`app/escala/alimentacao.py:227-237`, `app/escala/services/furos_diarios.py:35-56,81-108`). Quantidade [nao verificado].
- **CABE NA ORIGEM?** Sim. O command captura o dia e o propaga para todas as empresas, incluindo a seleção do universo. Arquivos `app/escala/management/commands/apurar_furos_diarios.py:6-12`, `app/escala/services/furos_diarios.py:59,81`, `app/colaboradores/queries.py:50`.

### E. Cartório

- **JA FAZ?** A vigia de hora injeta `agora`. O cartório preserva o instante no adiamento por `on_commit`, transmite-o ao julgamento e à fábrica de perguntas. O juiz de encerramento verifica o turno (`app/ponto/services/vigia_de_hora.py:141-183`, `app/ponto/services/cartorio.py:2441,2491,1171,1338-1342`). O command do cartório ainda captura `hoje` e `agora` separadamente (`app/ponto/management/commands/processar_cartorio.py:40-41`).
- **QUANTO AFETA?** Cruzar `CelulaDia.editada_em`, `regenerada_em` e `julgada_em`, auditoria das edições, batidas e horários de término previsto. Selecionar atos atravessando o término do turno ou a meia-noite. Cruzar atas/vereditos, chamados emitidos e `DiaPago` da mesma data. Para afastamentos, selecionar mudanças de cobertura em D/D+1 e cruzar com furos elegíveis à emissão, sem chamado vivo (`app/ponto/portas/celula.py:745-765,1817-1838`, `app/escala/servico_jornada.py:97-102`, `app/ponto/turnos.py:2839-2864`, `app/ponto/services/cartorio.py:2073-2121`, `app/escala/services/leitor_celula.py:525-547`). Quantidade e diferença financeira [nao verificado].
- **CABE NA ORIGEM?** Sim. Propagar `agora` da operação original pelos escritores e signals até a lavra, usando o mesmo instante para o portão de afastamento. Arquivos `app/ponto/services/cartorio.py:1585,2406`, `app/ponto/services/afastado_avisa.py:20`, `app/ponto/signals.py:97`, `app/chamados/signals.py:202`, `app/ponto/registro_batida.py:171`, `app/api/views.py:503,659`, `app/ponto/portas/celula.py:480,663`, `app/colaboradores/services/pos_vinculo.py:56`, `app/chamados/services/cobrar_dia.py:16`, `app/ponto/services/furos_sem_cobranca.py:117`, `app/ponto/management/commands/cobrar_furos_sem_cobranca.py:18`, `app/ponto/management/commands/rejulgar_ausencia_em_folga.py:49`, `app/ponto/management/commands/curar_residuo_bug115.py:74`, `app/ponto/management/commands/processar_cartorio.py:40`.

## 3. Fecho

A cura cabe na L-128. Piso de cadastro, fotografia mensal e competência têm semântica civil expressa. Encerramento de jornada já possui juiz próprio (`app/colaboradores/services/vinculo.py:64-80,180-195`, `app/ponto/janelas.py:23-75`, `app/ponto/turnos.py:2001-2092`, anexo x_2:101-103).

leitores: `app/escala/folgas.py:295,449,561,574`; `app/escala/models.py:1112`; `app/colaboradores/services/vinculo.py:99,162,171,192,224`; `app/escala/services/impacto_troca.py:28`; `app/colaboradores/services/pos_vinculo.py:62,80,89`; `app/escala/services/escala_auto.py:81,171`; `app/escala/services/escala_auto_executor.py:29,98,127`; `app/escala/services/furos_diarios.py:25,66,81`; `app/colaboradores/queries.py:62`; `app/ponto/services/cartorio.py:1588,2414`; `app/ponto/turnos.py:2862`; `app/escala/services/leitor_celula.py:525`; `app/folha/export.py:338`.

escritores: `app/escala/folgas.py:209-213,564-569`; `app/colaboradores/services/vinculo.py:191,313-330,380,402-409`; `app/colaboradores/management/commands/corrigir_escala_retroativa.py:192-215`; `app/escala/services/cadastro_tipo.py:425-448`; `app/escala/services/escala_auto_executor.py:103-113`; `app/colaboradores/services/pos_vinculo.py:80,92,99`; `app/ponto/portas/celula.py:345-356,745-756,1817-1838,1893-1904`; `app/ponto/services/cartorio.py:2192-2227`; `app/ponto/services/dia_pago.py:394-395`.

perguntas de lei: 0 (anexo x_2:97-103).

## 20/12 06:10 · sessao 37a4466ef563 · SELOS-LENTOS-CENSO-300 · verificador · origem=Code

RESUMO: verde | proximo: colher perfil_n_vagas e conferir escopo do brief | onde: app/docs/RELATO.md:1118-1153

**A.** Substituída integralmente pela ORDEM-VIVA-1912-1012, em 19/12 às 10:12. Entrou a DIA no PRODUTO. Às 11:54, a MOTOR saiu. A SELOS-LENTOS conservou o topo e a precedência sobre toda vaga andável. (app/docs/BACKLOG.md:8-12,2023-2024)

**B. Conferência dos fatos**

- Saídas corretas: RECALCULO pousada, O317 encerrada às 19:49 e PETREA pousada às 20:07. (app/docs/RELATO.md:11098,11710; app/docs/BACKLOG.md:1813)
- Marcador, raias, PAREI e precedência conferem. Aplicação às 10:09 registrada. (app/docs/RELATO.md:1483-1493, cópia; app/docs/BACKLOG.md:8-12)
- A espera c1b pela g1b existia e foi revertida às 10:09. (app/docs/RELATO.md:1436,1483-1485, cópia)
- B3 já fechada às 01:28. A condição de pouso de qualquer volta está registrada na ESMERIL. O antigo PROXIMO literal [nao verificado]. (app/docs/BACKLOG.md:1197,2992)
- Restrições da LIMPEZA e REGISTRO preservadas. Cumprimento integral [nao verificado]. (app/docs/BACKLOG.md:2024)
- A pergunta da PIRAMIDE recebeu resposta às 19:45. EC141 aberta na cópia, situação atual [nao verificado]. (app/docs/RELATO.md:2,395,1901, cópia)
- Dial 2 preservado. (bin/codex_vagas.conf:1)

As mudanças posteriores preservam a prioridade da SELOS. Entretanto, os 323,5 s medidos hoje deixam sua meta pendente. (app/docs/BACKLOG.md:2024; app/docs/RELATO.md:1118)

**C.** Há remissão desatualizada: a LEITURA-LONGA-V2 cita a precedência da 1012 apontando para a 1005. O conteúdo da precedência é equivalente. (app/docs/CORTES.md:872, anexo)

**D.** A prioridade está autorizada. A abertura imediata do construtor tem condições:

- Perfil e brief ainda pendentes. (.claude/skills/fila-e-dossie/SKILL.md:16-35; app/docs/RELATO.md:1119-1153)
- O corte das 08:50 autorizou uma volta exclusivamente no selo do censo. A cura de `test_codex_n_vagas.sh` exige fundamento próprio de escopo. (app/docs/CORTES.md:809, cópia; CLAUDE.md:31-32)
- Rito pétreo, mão única, opus final e APROVA-DIFF continuam exigíveis. (CLAUDE.md:293-307)
- Recibo da 1012 apresentado com rc=0. Correspondência do hash ao laudo vivo [nao verificado]. (bin/disjuntor.py:3502-3531)

perguntas de lei: 0

## 20/12 06:08 · sessao 6b83f76af8fd · - · - · origem=Ronald (tmux)

**`julgar_vinculo` — COM EFEITO.** O relógio é lido internamente, sem parâmetro, para o piso, seguido por outras duas leituras na recusa da âncora e no impacto dos furos (`app/colaboradores/services/vinculo.py:90,99,162-171`, `app/escala/models.py:1112-1118`, `app/escala/services/impacto_troca.py:22-42`). Chamadores de produção:

- POST de vínculo (`app/colaboradores/views.py:466,478`), relógios no próprio juiz e executor (`app/colaboradores/services/vinculo.py:99,224`).
- Realocação (`app/escala/regua_defesa.py:307-314`), dia passado pela lista (`app/escala/views.py:731-741`) ou lido no serviço quando omitido (`app/escala/views.py:706`, `app/chamados/views.py:484-486`, `app/escala/regua_defesa.py:324`).
- Prévia e confirmação do chat (`app/colaboradores/services/troca_pelo_chat.py:58,72-75`), datas da proposta e timestamp próprio da prévia (`app/core/views_ia.py:965-975,1028-1029`).
- Censo `--curar` (`app/ponto/management/commands/censo_fase_12x36.py:427-428`), relógio capturado no comando (`:67-69`), mas omitido na chamada à cura (`:269`).

Caso concreto pelo POST, colaborador ativo com posto, vínculo 12x36 começando 20/12 e âncora 21/12. Piso lido 20/12 23h59, âncora julgada 21/12 00h00 passa pelo `max(hoje,data_inicio)`, gravando vínculo que teria sido recusado na borda (`app/escala/models.py:1112-1118`, `app/colaboradores/services/vinculo.py:317-330`). Também muda o trecho do impacto quando a segunda data transforma início corrente em passado (`app/escala/services/impacto_troca.py:28-42`). Efeito sobre cadastro, previstas, trilha e potencial dinheiro (`app/colaboradores/services/vinculo.py:355-384`, `app/ponto/portas/celula.py:567-581`).

**`_copiar_folga_padrao` — COM EFEITO.** Leitura interna incondicional após copiar o calendário, sem parâmetro (`app/colaboradores/services/vinculo.py:180-195`). Chamado exclusivamente nas duas ramificações do executor (`:314,330`), que já capturou `_hoje` (`:224`). Salvar vínculo novo 6x1 sem folga semanal fixa, com calendário padrão que manda folgar 30/11, começando 30/11 às 23h59. A cópia executada às 00h00 de 01/12 fotografa dezembro/janeiro, omitindo novembro. Altera `FolgaDia`, trabalho calculado e potencial dinheiro (`app/escala/folgas.py:194-213,231-234`, `app/escala/models.py:1393-1397,1430-1467`, `app/ponto/portas/celula.py:567-581`).

**`pos_vinculo.reconciliar_apos_vinculo` — COM EFEITO.** Leitura interna sem parâmetro (`app/colaboradores/services/pos_vinculo.py:56,62-63`). Chamadores:

- Executor do vínculo, dia lido em `app/colaboradores/services/vinculo.py:224`, omitido em `:373-374`.
- Correção retroativa, dias lidos em `app/colaboradores/management/commands/corrigir_escala_retroativa.py:67,227`, omitidos em `:238`.
- Resolver dia, a view chama o serviço de veredito por data e depois reconcilia (`app/ponto/views.py:3566-3578`), cada veredito captura agora após trava (`app/ponto/services/veredito_celula.py:369`).

Exemplo `corrigir_escala_retroativa --apply` com início anterior e vigência sem fim, captura de dia às 23h59 de 20/12, regeneração terminando às 06h30 de 21/12. Colaborador sem isenção/veto da régua, com célula de 21/12 prevista para 00h–06h, sem batida. Pós-vínculo inclui dia adicional, julga o turno encerrado e pode gravar furo que ficaria fora com relógio de 20/12 (`app/colaboradores/services/pos_vinculo.py:62-92`, `app/ponto/services/cartorio.py:2460-2465`, `app/escala/services/furos_diarios.py:24-56`, `app/ponto/portas/celula.py:1893-1904`). Tempo efetivo de execução e ocorrência em produção [nao verificado].

**Grupo vínculo/âncora/impacto.** JA FAZ? O piso, regeneração e suplemento já exigem dia explícito (`app/colaboradores/services/vinculo.py:64-79,355-366`, `app/ponto/portas/celula.py:165-169`, `app/ponto/services/cadastro_futuro.py:45-51`). QUANTO AFETA? Buscar `HistoricoVinculo` e `LogAuditoria` da criação/edição de vínculos perto da meia-noite, cruzar início, âncora, corte da empresa, motivo, impacto e comparar vereditos para D e D+1 (`app/colaboradores/models.py:565-584`, `app/colaboradores/services/vinculo.py:29-44,380-409`, `app/core/models.py:295-307`). Quantidade e horário da borda [nao verificado]. CABE NA ORIGEM? Sim. Passar relógio desde as views, chat e comandos, pelo juiz e executor até âncora e impacto. Arquivos citados acima e `app/escala/services/impacto_troca.py:22`.

**Grupo cópia da folga padrão.** JA FAZ? O escritor mensal recebe ano/mês, mas relavra com nova leitura interna (`app/escala/folgas.py:162,231-234,295`). QUANTO AFETA? Cruzar vínculos criados/editados perto da virada mensal e calendário padrão copiado, consultar divergências de foto nos meses D, D+1 e D+2, cruzar diferenças com células e pagamentos (`app/escala/folgas.py:94-121`, `app/colaboradores/services/vinculo.py:402-409`). Quantidade [nao verificado]. CABE NA ORIGEM? Sim, preservar relógio do executor pela cópia, geração e relavra (`app/colaboradores/services/vinculo.py:180-195`, `app/escala/folgas.py:162,179,231,263`).

**Grupo pós-vínculo.** JA FAZ? Já transmite dia explícito à apuração, incluindo hoje, e a escrita de furos é centralizada (`app/colaboradores/services/pos_vinculo.py:89-92`, `app/ponto/portas/celula.py:1877-1905`). QUANTO AFETA? Consultar auditoria de `pos_vinculo` com janela e motivo, perto da meia-noite, cruzar histórico do vínculo, decisões humanas, células e `FuroDiario` da data adicional (`app/colaboradores/services/pos_vinculo.py:99-100`, `app/ponto/services/veredito_celula.py:532-534`, `app/escala/services/leitor_celula.py:487-547`). Quantidade [nao verificado]. CABE NA ORIGEM? Sim, propagar o relógio dos chamadores até o pós-vínculo, cartório e regeneração. O regenerador ainda omite agora em `app/ponto/portas/celula.py:547`.

leitores: `app/colaboradores/services/vinculo.py:99,162,171,192,224`, `app/escala/services/impacto_troca.py:28`, `app/escala/folgas.py:295`, `app/colaboradores/services/pos_vinculo.py:62,68,80,86-89`.

escritores: `app/colaboradores/services/vinculo.py:191,313,317,380,402-409`, `app/escala/folgas.py:209-213`, `app/colaboradores/services/pos_vinculo.py:80,92,96,99`, `app/ponto/portas/celula.py:1893-1904,572`.

perguntas de lei: 0 (`x_2:101-103`, `app/colaboradores/services/vinculo.py:65,182-195`, `app/colaboradores/services/pos_vinculo.py:63,89`).

## 20/12 06:07 · sessao 1c4a161646c8 · - · - · origem=Ronald (tmux)

- **`aplicar_folgas_em_lote` — SEM EFEITO no default.** Permanece `hoje=None` com leitura interna (`app/escala/folgas.py:444,449`). O único chamador de produção injeta o mesmo `agora` e `hoje` obtidos na confirmação do Plano (`app/escala/views_plano_folgas.py:236-247`).

- **`reparentar_folga` — efeito sobre dado e possível dinheiro.** Permanece default interno (`app/escala/folgas.py:520,561`). O comando `reparentar_folgas --apply` omite o dia a cada migração (`app/escala/management/commands/reparentar_folgas.py:26-34`). O signal também omite, pelo wrapper que percorre as folgas (`app/escala/signals.py:185-204`, `app/escala/folgas.py:578-590`). Caso concreto reproduzível pelo comando, empresa corte 21, execução iniciado dia 20/10 às 23h59, folga manual de 20/10 presa em EC encerrada dia 19, EC de destino 12x36, âncora 20/10, célula gerada trabalho, competência não lavrada. Às 00h00 de 21/10, o segundo item passa a `so_rejulgar=True`, sem mês que saiu do defeito, e a célula permanece sem relavra. A leitura posterior em `relavrar_celulas_da_foto` também pode incluir D+1 (`app/escala/folgas.py:295-314,564-574`, `app/ponto/janelas.py:23-75`, `app/escala/models.py:1388-1397,1441-1467`). A FK migra, mas a regeneração que atualizaria DNA, ata e acionaria recálculo mensal pode faltar (`app/ponto/portas/celula.py:345-364,465-470,537-544,572-581,1400-1412`).

- **`recusa_ancora_futura` — efeito sobre cadastro e possível dinheiro.** Permanece default interno (`app/escala/models.py:1085,1112-1119`). `julgar_vinculo` omite data mesmo tendo lido o relógio para o piso (`app/colaboradores/services/vinculo.py:99,162-165`). O comando `corrigir_escala_retroativa` também omite, depois de ler o dia para projetar e antes de relê-lo na regeneração (`app/colaboradores/management/commands/corrigir_escala_retroativa.py:67,185-189,227-243`). Caso concreto, 20/10 às 23h59, colaborador ativo com posto, template 12x36, início 20/10 e âncora 21/10. Às 00h00, durante Salvar ou `--apply`, `max(hoje,data_inicio)` passa a permitir a âncora antes recusada. A porta pode gravar o vínculo e regenerar as células (`app/colaboradores/services/vinculo.py:298-326,355-371`, `app/colaboradores/management/commands/corrigir_escala_retroativa.py:192-243`).

**Grupo reparentar.** JA FAZ? A regeneração e a seleção de futuras já exigem `hoje`, o Plano já injeta (`app/ponto/portas/celula.py:140-169`, `app/ponto/services/cadastro_futuro.py:37-63`, `app/escala/views_plano_folgas.py:236-247`). QUANTO AFETA? Consultar `LogAuditoria` das migrações próximas da meia-noite do corte, cruzar antes/depois com `FolgaDia`, vigência, células geradas, DNA e rubricas de `DiaPago` e `FechamentoMensal`, aplicando a guarda de lavra. Contar candidatos e diferenças de rubricas (`app/core/models.py:294-306`, `app/escala/folgas.py:564-574`, `app/escala/models.py:1740-1762`, `app/ponto/models.py:315-350,403-449`). Incidência real [nao verificado]. CABE NA ORIGEM? Sim, injetar no comando e no caminho de salvamento do vínculo, propagando pelo signal, wrapper e relavra. Arquivos `app/escala/folgas.py:231,358,440,461,572`, `app/escala/views.py:651`, `app/escala/signals.py:185`, `app/escala/management/commands/reparentar_folgas.py:22`.

**Grupo âncora.** JA FAZ? O piso exige dia explícito e o executor reutiliza dia para fechar vigências e regenerar (`app/colaboradores/services/vinculo.py:64-80,224,248-278,355-371`). QUANTO AFETA? Consultar auditoria de criar/editar vínculo perto da meia-noite, snapshots de âncora/início, selecionar âncora D+1 e início ≤ D, cruzar células e dinheiro da competência (`app/colaboradores/services/vinculo.py:397-410`, `app/colaboradores/management/commands/corrigir_escala_retroativa.py:198-215`). Horário da borda e recusas efetivas [nao verificado]. CABE NA ORIGEM? Sim, propagar dia desde as portas existentes, incluindo `app/colaboradores/views.py:466-478`, `app/colaboradores/services/troca_pelo_chat.py:58,72-75`, `app/escala/regua_defesa.py:307-314`, `app/ponto/management/commands/censo_fase_12x36.py:427-428`, `app/colaboradores/management/commands/corrigir_escala_retroativa.py:67,185,227`, `app/colaboradores/services/vinculo.py:99,162,224`, `app/escala/models.py:1085`.

leitores: `app/escala/folgas.py:295,449,561,574`, `app/escala/models.py:1112`, `app/colaboradores/services/vinculo.py:99,162`, `app/colaboradores/management/commands/corrigir_escala_retroativa.py:67,185,227`.

escritores: `app/escala/folgas.py:564-569`, `app/ponto/portas/celula.py:345-356,544,572-581,1412`, `app/colaboradores/services/vinculo.py:313,317`, `app/colaboradores/management/commands/corrigir_escala_retroativa.py:196-215`, `app/core/observ.py:153`.

perguntas de lei: 0 (L-128, anexo x_2:101-103).

## 20/12 06:06 · sessao 44b66752a01b · VINCULO-DE-HOJE-FORA-DO-CENSO · verificador · origem=Code

RESUMO: bloqueia 2 | fila 7 | proximo: corrigir a busca no navegador e resolver a regressao de termos curtos | onde: app/templates/colaboradores/partials/painel_situacional.html:57

## 1. Mesmo conjunto, ordem e paginação

**No servidor, sim, enquanto o recorte e os dados permanecerem estáveis.** As duas portas usam `colaboradores_em_operacao`, `filtrar_recorte` e ordenação por `nome, pk`. A plataforma passa pelo mesmo predicado. O período altera a janela das informações apresentadas. (`app/colaboradores/views.py:2758-2759,2814-2836,2935-2956`, `app/colaboradores/services/situacional.py:39-66,171-179`).

**BLOQUEIA 1 — segundo juiz da busca no navegador.**

O servidor encontra os 131 colaboradores do teste com `q=silva jose`. O JavaScript exige que `silva jose` seja um trecho literal de `data-nome`, que contém o nome original em minúsculas. Reprova os 131, inclusive após a chegada dos lotes. O resultado entregue pelo servidor fica invisível ao usuário. (`app/colaboradores/tests/test_lote_situacional_mesmo_recorte.py:55-58,113-114`, `app/templates/colaboradores/partials/_ps_linha.html:1`, `app/templates/colaboradores/partials/painel_situacional.html:46-58,117-122,129-143`).

**FILA 1 — o recorte pode mudar entre lotes.**

Contraexemplo: abrir a tela sem `praca_id`, com preferência gravada A, e mudar a preferência para B em outra aba antes do lote de offset 30. A sentinela não transporta a praça efetiva, e o lote consulta novamente a preferência. Entrega as linhas de B a partir da posição 30. (`app/colaboradores/views.py:2733-2737,2886-2892,2922-2923`, `app/templates/colaboradores/partials/painel_situacional.html:306`).

Uma inclusão ou exclusão antes da posição 30 também pode provocar repetição ou salto. A data de operação é recalculada por requisição, inclusive independentemente do `agora` capturado pela view. A garantia de continuidade não atravessa uma mudança de dia ou de universo. (`app/colaboradores/queries.py:62-65`, `app/colaboradores/views.py:2748,2927,2947-2963`).

Ocorrência em produção [nao verificado].

## 2. Aviso dos cortados e rollout

A antecipação dos filtros não modifica o aviso dos cortados. Ele continua consultando separadamente todos os ativos da empresa selecionada sem vínculo vigente, independentemente da praça e da busca. O aviso de empresa fora do rollout é calculado antes de `filtrar_recorte`. (`app/colaboradores/views.py:2740-2746,2759-2782`).

Por exemplo, um colaborador sem escala da praça B continua aparecendo no aviso quando a praça A está selecionada. Essa semântica já existia no código anterior apresentado em `x_7_delta.patch`. (`app/colaboradores/views.py:2773-2782`, `app/templates/colaboradores/partials/painel_situacional.html:3-12`).

## 3. Topo, próximo offset e restantes

No caminho filtrado, os três valores do servidor são coerentes sob dados estáveis. `total_ativos` e `total_linhas` resultam das mesmas linhas materializadas, e os lotes contam o queryset ou os IDs recortados por plataforma. (`app/colaboradores/services/situacional.py:212-237`, `app/colaboradores/views.py:2835-2859,2947-2963`).

**FILA 2 — o total lavrado controla a paginação viva.**

Contraexemplo: placar lavrado com 30 colaboradores. Um novo colaborador entra em operação antes da próxima lavratura. A tela recebe 30 linhas e nenhuma sentinela. O colaborador excedente não será carregado. (`app/colaboradores/views.py:2819-2829,2856-2859`).

Existe produtor cadastrado a cada cinco minutos, com `--apply`. Sua execução efetiva em produção [nao verificado]. (`app/config/crons.py:405-410`, `app/core/management/commands/lavrar_placar_situacional.py:105-106`).

**FILA 3 — contadores de plataforma cobrem apenas a primeira página no caminho do placar.**

Com 131 colaboradores usando `app`, a tela coberta pode apresentar total 131 e cartão APP 30. `by_plat` vem da montagem das primeiras 30 pessoas e alimenta diretamente os cartões. O caminho filtrado calcula sobre todas as linhas. (`app/colaboradores/views.py:2820-2835,2689-2696`, `app/colaboradores/services/situacional.py:225-228`).

**FILA 4 — plataforma possui dois significados.**

Um colaborador com device `apk` e token mais recente `app` passa pelo recorte HTTP `plataforma=apk`, mas aparece como `app` na linha e nos contadores. O filtro de plataforma do navegador lê a plataforma exibida. (`app/colaboradores/services/situacional.py:39-44,185,228`, `app/colaboradores/views.py:3196-3209`, `app/templates/colaboradores/partials/painel_situacional.html:56`).

Além disso, dois devices ativos com o mesmo `ultimo_login` e plataformas diferentes deixam indeterminada a escolha do primeiro device. (`app/colaboradores/services/situacional.py:29-36`).

**FILA 5 — total do paginador pode ficar desatualizado no navegador.**

Contraexemplo: carregar um universo de 131 e depois filtrar para 60. O script que atribui `__psTotalServidor` é protegido por `__pfWired`, que impede sua execução numa nova renderização. O paginador pode continuar anunciando 131 enquanto carrega as 60 linhas. (`app/templates/colaboradores/partials/painel_situacional.html:23-25,96,149-152,180-184,217`).

## 4. Quem escreve e lê os parâmetros

| Parâmetro | Escritor e leitor |
|---|---|
| `empresa_id` | Select, serialização do formulário e ambas as views. `painel_situacional.html:238-242,172`, `views.py:2738,2924` |
| `praca_id` | Select e JS, incluindo valor vazio explícito. A tela grava `situacional_praca`; ambas consultam a preferência quando o parâmetro está ausente. `painel_situacional.html:244-248,174`, `views.py:2733-2737,2922-2923`, `models.py:205-216` |
| `q` | A URL alimenta ambas as views. O campo visível tem `id="ps-q"`, mas carece de `name="q"`. A busca digitada é aplicada localmente. `views.py:2739,2925`, `painel_situacional.html:46-57,250-251` | [nao verificado]
| `plataforma` | Ambas as views recebem o parâmetro HTTP. Os cartões escrevem `st.plats` em localStorage e filtram por `data-plat`. `views.py:2730,2921`, `painel_situacional.html:26-28,56,209-213` |
| `periodo` | Select e ambas as views, com default `7d`. `painel_situacional.html:233-237`, `views.py:2729,2748-2754,2920,2927-2933` |

Caminhos nesta tabela relativos a `app/colaboradores/` para Python e `app/templates/colaboradores/partials/` para HTML.

**O pedido dos lotes não transporta todos os filtros efetivos.** Transporta os parâmetros do GET original, removendo somente `offset`. A busca digitada e a plataforma escolhida pelos cartões ficam no navegador. A praça derivada da preferência pode ficar ausente da URL. São manifestações do BLOQUEIA 1 e das FILAS 1 e 4. (`app/colaboradores/views.py:2886-2892`, `app/templates/colaboradores/partials/painel_situacional.html:172-174,250-251,306`, `app/templates/colaboradores/partials/_ps_lote.html:12`).

## 5. Outros leitores

Na cópia examinada, os dois leitores HTTP do recorte SQL são `painel_situacional` e `painel_situacional_linhas`. O lavrador monta o universo global e o agrupa por empresa. (`app/colaboradores/views.py:2759,2936`, `app/core/management/commands/lavrar_placar_situacional.py:54-61`).

O serviço de chamados possui empresa, praça e busca sobre `ChamadoColaborador`, pertencente a outro painel. O atualizador de células do situacional consulta um colaborador por PK. (`app/chamados/services/painel.py:96-130`, `app/colaboradores/painel_cell.py:74-81`).

A duplicação comprovada da busca do situacional está no JavaScript, conforme BLOQUEIA 1.

## 6. Entradas inválidas

| Entrada | Resultado das portas |
|---|---|
| `empresa_id=abc` | Ambas ignoram o filtro. |
| `praca_id=abc` | Ambas ignoram o filtro SQL. A tela persiste `abc`. |
| `empresa_id=١` | Ambas convertem para ID 1. |
| `q=++` (dois espaços codificados) | Ambas fazem `strip()` e deixam o universo sem filtro de busca. |

(`app/colaboradores/services/situacional.py:20-26`, `app/colaboradores/views.py:2733-2744,2922-2936`).

**FILA 6 — `isdigit()` aceita caracteres que `int()` rejeita.**

`praca_id=²` provoca `ValueError` nas duas portas. A tela grava esse valor antes da conversão, de modo que um GET posterior sem praça explícita volta a encontrar o valor inválido. O lote não escreve a preferência. Situação equivalente de conversão ocorre para `empresa_id=²`. (`app/colaboradores/views.py:2734-2744,2922-2936`, `app/colaboradores/services/situacional.py:20-23`, `app/colaboradores/models.py:212-216`).

Status HTTP observado em produção [nao verificado].

## 7. RED, mutantes e volta

O controle passou com 76 testes. O RED e os seis mutantes registraram falhas. A volta informa 20.979 testes, zero vermelhos e Ruff zero. (`x_4_placar.txt:1-8`, `x_5_volta.txt:1`). [nao verificado]

| Execução | Conferência da mordida |
|---|---|
| RED | Compatível com a busca manual, pela falha do censo, nome sem acento, CPF mascarado e composição. `x_4_placar.txt:2`, `app/core/tests/test_contract_busca.py:69-74`, `app/colaboradores/tests/test_lote_situacional_mesmo_recorte.py:103-117` |
| M1 | Falham matrícula, nome e censo, entre outros. O retorno literal dos três `icontains` preservaria a busca por matrícula. A alteração exata [nao verificado]. `x_4_placar.txt:3` |
| M2 | Falha a composição de empresa, praça e busca. Qual restrição foi retirada [nao verificado]. `x_4_placar.txt:4` |
| M3 | Falha o teste que exige 403 e nenhuma consulta à tabela de colaboradores. Compatível com quebra da autorização. `x_4_placar.txt:5`, `app/colaboradores/tests/test_lote_situacional_mesmo_recorte.py:119-125` |
| M4 | Falha a composição. Distinguir sua mutação da M2 [nao verificado]. `x_4_placar.txt:6` |
| M5 | Falham gate e composição. Compatível com substituir o queryset operacional pelos resultados integrais do juiz. `x_4_placar.txt:7`, `app/colaboradores/tests/test_lote_situacional_mesmo_recorte.py:103-117` |
| M6 | Falham CPF cru e mascarado, matrícula, nome e censo. Compatível com busca manual somente pelo nome. `x_4_placar.txt:8` |

**FILA 7 — há lacunas concretas nos selos.**

- O caso CPF tem um resultado. `_assert_recorte` só solicita lotes a partir de 30 resultados. Um lote que falhasse exclusivamente na busca por CPF inteiro sobreviveria a esse teste. (`app/colaboradores/tests/test_lote_situacional_mesmo_recorte.py:89-96,108-111`).
- Os testes extraem IDs do HTML, antes da execução do segundo filtro. Portanto, aceitam o contraexemplo do BLOQUEIA 1. (`app/colaboradores/tests/test_lote_situacional_mesmo_recorte.py:76-96`).
- O selo anterior de integração verifica presença do listener e dos atributos HTML, sem conferir quais nomes o JavaScript aprova. (`app/colaboradores/tests/test_selo_lotes_x_paginador.py:69-98`).

Os diffs individuais dos mutantes e as asserções exatas que falharam [nao verificado]. O placar sozinho não certifica o motivo de cada morte.

## 8. O recorte por PK

O filtro é uma interseção. O queryset operacional recebido continua sendo a base, e `pk__in` restringe essa base aos resultados do juiz. O colaborador sem vínculo vigente permanece excluído. (`app/colaboradores/services/situacional.py:16-26`, `app/colaboradores/queries.py:50-65`).

| Termo | Juiz e portas HTTP |
|---|---|
| Somente espaços | O juiz direto não encontra nome nem matrícula numérica contendo espaços. Ambas as portas removem os espaços e dispensam a busca. |
| `col204` | O juiz consulta exclusivamente o PK 204. As portas exigem também pertencimento ao recorte operacional. |
| CPF inteiro | Igualdade com o CPF cru ou mascarado. Ambas usam o mesmo resultado. |
| Termo sem correspondência | Queryset vazio nas duas portas. |

(`app/core/busca.py:48-76,129-149`, `app/colaboradores/models.py:302,319`, `app/colaboradores/views.py:2739,2925`, `app/colaboradores/services/situacional.py:24-26`).

O limite de 20 candidatos do formatador `_colab` não se aplica ao painel, que chama diretamente `qs_colaborador`. (`app/core/busca.py:152-156`, `app/colaboradores/services/situacional.py:25`).

## 9. Outras diferenças de resultado

**BLOQUEIA 2 — regressão de termos curtos e conectivos.**

Contraexemplo sintético: colaborador operacional chamado `ALVO DA [nome]`.

- Antes, `q=da` encontrava o colaborador pelo `nome__icontains`, e o filtro JavaScript também o aprovava.
- Agora, `palavras_do_nome('da')` devolve uma lista vazia. O juiz procura somente matrícula contendo `da`, devolvendo zero resultados para esse colaborador.

O mesmo ocorre com uma única letra, como `q=a`. Essa perda ultrapassa as mudanças explicitadas na pergunta. (`x_7_delta.patch`, hunk de `views.py` a partir da antiga linha 2779, `app/core/busca.py:56,63-65,139-146`, `app/templates/colaboradores/partials/painel_situacional.html:57`).

O campo promete busca por nome, CPF e matrícula. Na interação normal, o navegador consulta exclusivamente `data-nome`. A promessa de busca por CPF e matrícula continua sem cumprimento, conforme BLOQUEIA 1. (`app/templates/colaboradores/partials/painel_situacional.html:46-57,250-251`, `app/templates/colaboradores/partials/_ps_linha.html:1`).

## 10. Censo

**Confere.** As oito ocorrências restantes de `nome__icontains` em `views.py` estão nas linhas 46, 49, 683, 1160, 1831, 1833, 1840 e 1842. O contrato contabiliza também as ocorrências em nomes de campos relacionados. `situacional.py` utiliza `qs_colaborador` e não contém ocorrência da expressão censada. (`app/colaboradores/views.py:46,49,683,1160,1831,1833,1840,1842`, `app/core/tests/test_contract_busca.py:37-45,61`, `app/colaboradores/services/situacional.py:16-26`).

A migração SQL está correta. Os dois bloqueios recaem sobre o comportamento da busca oferecido ao usuário. As sete filas cobrem condições de paginação, contadores, parâmetros inválidos e lacunas de prova, com ocorrência efetiva em produção [nao verificado].

## 20/12 06:04 · sessao 87bf8010c1fc · SELOS-LENTOS-CENSO-300 · censo · origem=Code

RESUMO: achado | proximo: baratear a sondagem de descritores dos shims e medir novamente os seis lotes | onde: bin/tests/test_codex_n_vagas.sh:205

## 4. Estado dividido entre casos

**O selo já roda em paralelo.** São seis lotes com cenários próprios, disputando 57 casos e 88 mutantes por meio de uma fila. O `mkdir` de `tomada.<n>` atribui cada unidade a um único lote. `bin/tests/test_codex_n_vagas.sh:108-125,112,1275-1280,1417-1423`.

| Estado | Efeito sobre o paralelismo | Evidência |
|---|---|---|
| Pastas | Cada lote possui seu próprio `$T`, repositório vivo, worktrees e executáveis falsos. | `bin/tests/test_codex_n_vagas.sh:125-168,307-309` |
| Configuração de vagas | Cada lote modifica seu próprio `refs/heads/main`. Casos simultâneos dentro do mesmo lote disputariam essa configuração. | `bin/tests/test_codex_n_vagas.sh:182-193` |
| Travas | Vagas, meta, gêmea legada, diretórios das worktrees, gate, slots e respostas pertencem ao cenário do lote. | `bin/codex_admissao.py:231-278`, `bin/codex_pergunta.sh:731-748,1001-1061` |
| arquivos de resultado | `cap_*`, `saida_*`, `rc_*` e `rc_bg` reutilizam nomes entre casos. Exigem execução sequencial dentro de cada cenário. | `bin/tests/test_codex_n_vagas.sh:323-346,839-865` |
| Código mutado | Cada lote sobrescreve suas próprias cópias do wrapper, titular e `pausar.sh`. Dois mutantes no mesmo cenário interfeririam entre si. | `bin/tests/test_codex_n_vagas.sh:1383-1400` |
| Processos | As buscas de PID partem dos lançadores dos casos. O guarda adota órfãos e encerra seus descendentes antes da limpeza final. | `bin/tests/test_codex_n_vagas.sh:38-107,384-395,855-865` |
| Relógio | A janela `+%H%M` é simulada. Os demais horários, prazos e esperas usam relógio real. | `bin/tests/test_codex_n_vagas.sh:233-237,479-482,603-605,777-797` |
| Portas | O helper de saúde recebe um `curl` falso pelo `PATH`, com resposta e latências controladas pelo selo. | `bin/codex_health.sh:11-13`, `bin/tests/test_codex_n_vagas.sh:288-295,313-316` |
| CPU | Cada lote escolhe uma CPU da máscara disponível, por módulo. Com menos de seis CPUs, alguns lotes compartilham CPU. | `bin/tests/test_codex_n_vagas.sh:169-175` |

**Risco do paralelismo:** os cenários são independentes no disco, mas a carga de CPU e a duração das esperas podem alterar o resultado das provas temporais. Há casos que exigem resposta em menos de 15 segundos e outros que esperam acontecimentos específicos mediante sondagens limitadas. A distribuição efetiva de CPU e o gargalo da VM são [nao verificado]. `bin/tests/test_codex_n_vagas.sh:601-605,759-762,849-865,876-880`.

A máscara de cada lote precisa continuar contendo pelo menos duas CPUs. Fixar o lote inteiro em uma CPU tornaria indistinguível a retirada do `taskset` que os mutantes `cpu_construtor` e `cpu_leitura` julgam. `bin/tests/test_codex_n_vagas.sh:171-173,498-510,1329-1330`.

O ambiente merece atenção. `_env` acrescenta os caminhos e controles do cenário ao ambiente herdado. O wrapper também aceita `CODEX_LOGD`, cujo valor o selo não fixa expressamente. Os valores herdados na VM são [nao verificado]. `bin/tests/test_codex_n_vagas.sh:312-334,841-844`, `bin/codex_pergunta.sh:171`.

A suíte oferece isolamento adicional por `bwrap`, com rede e PID isolados, raiz somente leitura e `/tmp` próprio. `bin/suite_impacto_host.sh:218-221`.

## 5. Barateamentos possíveis

Em ordem de prioridade para experimentação. O ganho em segundos de cada proposta é [nao verificado].

### A. Baratear a sonda de descritores

**Achado principal.** `_env` habilita `SHIM_FD` em todas as chamadas. Os shims de `git` e `python3` percorrem `/proc/$$/fd/*` e lançam um `readlink` individual para cada descritor. O shim de Docker repete a operação. `bin/tests/test_codex_n_vagas.sh:198-207,281-285,317`.

O único consumidor encontrado dos arquivos `fd_vaga.*` é `c_lease_fds`. Ele exige ausência de descritores de vaga nos auxiliares, além de examinar separadamente os descritores do executor. `bin/tests/test_codex_n_vagas.sh:685-695`.

Dois barateamentos possíveis:

- Agrupar os `readlink` numa única invocação por shim, preservando a identificação de todos os descritores.
- Habilitar expressamente o rastreamento durante todo o `c_lease_fds`, que contém a asserção correspondente, deixando os demais casos livres desse custo. `bin/tests/test_codex_n_vagas.sh:205,283,317,685-695`.

**Risco:** uma sonda desativada ou que inspecione o PID errado tornaria vacuamente verdadeira a ausência de `fd_vaga.*`. `bin/tests/test_codex_n_vagas.sh:694`.

**Prova proposta:** fazer chegar deliberadamente um descritor de vaga aos shims numa rodada descartável de validação e exigir o diagnóstico existente `lease_fds: git/docker/python3 viram fd de vaga:`. Depois exigir verde no caso original e na bateria completa. Preservar também os demais comportamentos dos shims, especialmente o bloqueio de `PY_BLOQ`. `bin/tests/test_codex_n_vagas.sh:203-207,694,1125-1139`.

### B. Reutilizar os objetos Git imutáveis da configuração

Cada `_limpa_vagas` repõe `N=2`. Para isso, `_conf` executa `hash-object`, dois `mktree`, `commit-tree` e `update-ref`, mesmo quando o conteúdo é igual ao de reposições anteriores. `bin/tests/test_codex_n_vagas.sh:183-193,378-382`.

É possível reutilizar o identificador da árvore Git por conteúdo integral da configuração, dentro do mesmo repositório descartável, mantendo `commit-tree` e `update-ref` em cada publicação. `bin/tests/test_codex_n_vagas.sh:183-190`.

**Risco:** reutilizar a árvore errada eliminaria justamente as transições de N e as configurações inválidas que o selo pretende julgar. `bin/tests/test_codex_n_vagas.sh:447-457,936-965`.

**Prova proposta:** conferir o blob publicado em cada transição, incluindo arquivo ausente, N inválido e meta inválida. Exigir as mortes existentes de `conf`, `vagas_n`, `meta_s`, `vagas_n_m6` e `adm:confere_n`. `bin/tests/test_codex_n_vagas.sh:1290-1306,1345`.

### C. Evitar o cenário completo no processo agregador

O pai monta repositório, commits, shims, série de saúde, arquivos de entrada e vagas antes de lançar os seis lotes. Cada lote repete a montagem. `bin/tests/test_codex_n_vagas.sh:121-309,1417-1418`.

Na execução integral, o pai usa as fontes originais para conferir as guardas, valida a tabela e agrega os resultados. O cenário completo pode ficar reservado aos lotes e à modalidade `SO_CASOS`. `bin/tests/test_codex_n_vagas.sh:1259-1264,1370-1381,1417-1450`.

Há também uma economia menor. `HASH3` é produzido por um commit de renomeação, mas não possui consumidor identificado no selo. `HASH2`, por sua vez, é usado pelo caso de base velha. `bin/tests/test_codex_n_vagas.sh:157-161,594`.

**Risco:** suprimir acidentalmente verificações de inicialização, a exigência de duas CPUs, o universo da admissão ou a montagem necessária a `SO_CASOS`. `bin/tests/test_codex_n_vagas.sh:125,171-195,1260-1264`.

**Prova proposta:** preservar essas verificações e seus diagnósticos, conferir a modalidade isolada e exigir o inventário integral e as mesmas mortes na execução normal. `bin/tests/test_codex_n_vagas.sh:1370-1381,1441-1450`.

### D. Limitar o acúmulo de worktrees descartáveis

`_nova_wt` cria uma worktree para cada chamada que precisa de uma nova cópia. A limpeza ordinária de vagas deixa as worktrees anteriores registradas. O wrapper consulta a lista completa das worktrees em seu pre-check. `bin/tests/test_codex_n_vagas.sh:307-309,323-334,378-382,839-844`, `bin/codex_pergunta.sh:714-716`.

Vale medir a remoção das worktrees de unidades concluídas, após comprovar o término dos seus processos. Isso pode reduzir o custo das consultas Git posteriores e o volume da limpeza final. A economia líquida, descontado o custo das remoções, é [nao verificado].

**Risco:** remoção prematura mascararia uma lease ainda presa, alteraria o teste de reutilização da mesma worktree ou destruiria a evidência de uma recusa. `bin/tests/test_codex_n_vagas.sh:799-835,1083-1096,1202-1225`.

**Prova proposta:** manter todas as worktrees durante cada unidade, inclusive seus subcenários, e conservar a limpeza final do guarda. Exigir especialmente as mortes de `adm:wt_lease`, `adm:wt_passa`, `adm:confere_wt`, `vivo_fim` e `recusa_flock`. `bin/tests/test_codex_n_vagas.sh:1342-1346,1362-1364`.

### E. Calibrar a quantidade de lotes

`LOTES=6` já fornece distribuição dinâmica por unidade. A quantidade pode ser calibrada pela duração real das unidades e pela máscara disponível, preservando a fila e a agregação existentes. `bin/tests/test_codex_n_vagas.sh:111,171-175,1275-1280,1417-1423`.

**Risco:** aumentar a concorrência pode ampliar a latência das sondagens e derrubar provas temporais legítimas. `bin/tests/test_codex_n_vagas.sh:603-605,759-762,849-865`.

**Prova proposta:** medir a bateria integral repetidamente na VM, inclusive na condição de carga das voltas, exigindo conclusão abaixo do teto vigente e veredito idêntico. `bin/suite_impacto_host.sh:19,47-59`.

### Esperas que fazem parte das provas

Preservaria os seguintes intervalos até existir uma prova equivalente por acontecimento observado:

- Consulta de saúde de 9 segundos, interrompida pelo prazo de 5 segundos, inclusive o mutante `timeout 20`. `bin/tests/test_codex_n_vagas.sh:479-482,1323`.
- FIFO com leitor ou escritor atrasado e limite de 15 segundos para a recusa. `bin/tests/test_codex_n_vagas.sh:601-611,759-768`.
- Controles de meta presa aquém e além do prazo. `bin/tests/test_codex_n_vagas.sh:771-798`.
- Espera de slot, resposta, pulso de pausa e morte ordenada do executor. `bin/tests/test_codex_n_vagas.sh:868-919,1161-1177,1227-1235`.

**Critério comum de aceitação de qualquer cura:** 57 casos distintos, 88 mutantes distintos, 88 executados, 88 mortos pela `FALHA` esperada de cada unidade, zero falhas contra a base e todos os lotes terminados em rc 3. O pai deve continuar sendo quem emite o veredito final. `bin/tests/test_codex_n_vagas.sh:112,1370-1450`.

## 6. Censo fechado das partes candidatas à cura

### A. Sondagem de descritores

| Arquivo ou variável | Escritores | Leitores |
|---|---|---|
| `SHIM_FD` | `_env` | Shims de Git, Python e Docker. `bin/tests/test_codex_n_vagas.sh:205,283,317` |
| `$T/fd_vaga.*` | Os três shims | `c_lease_fds`. `_limpa_vagas` remove. `bin/tests/test_codex_n_vagas.sh:205,283,381,694` |
| `$T/fakebin/git`, `python3`, `docker` | Montagem do cenário | Comandos chamados pelo wrapper pelo `PATH`. `bin/tests/test_codex_n_vagas.sh:199-208,281-285,313` |
| `$CAPTURA.fds` | Codex falso | `c_lease_fds`. `_limpa_vagas` remove. `bin/tests/test_codex_n_vagas.sh:219,381,687-692` |
| `PY_BLOQ` e respectivos arquivos de sincronização | `_env`, shim Python e `c_go_morto` | Shim Python e `c_go_morto`. `bin/tests/test_codex_n_vagas.sh:203,318,1127-1131` |

### B. Configuração e objetos Git

- `_conf` escreve blob, árvores, commit e `refs/heads/main`. `_n` fornece o conteúdo, inclusive nas reposições de `_limpa_vagas`. `bin/tests/test_codex_n_vagas.sh:183-193,378-382`.
- Os demais escritores pela via `_n`/`_conf` são os cenários de teto, redução de N, valores inválidos, vaga única, meta, leases, M6, gêmea, morte do titular, GO e TERM. `bin/tests/test_codex_n_vagas.sh:423-460,559,661-706,773-800,927-961,1053-1072,1127,1162,1206`.
- O wrapper lê o blob na admissão e novamente na autorização. Também lê o SHA de main para a projeção. `bin/codex_pergunta.sh:616-624,807,1102-1104`.
- O titular recebe N pelos argumentos e pelo protocolo `CONFERE`, consultando o universo e as leases. `bin/codex_admissao.py:67-72,202-225,231-278`.
- `HASH`, `HASH2` e `HASH3` nascem na montagem Git. `HASH` alimenta configuração e chamadas, `HASH2` alimenta o caso de base velha, e não foi encontrado leitor de `HASH3`. `bin/tests/test_codex_n_vagas.sh:153-161,190,309,325-334,594,843`.

### C. Cenário do pai e worktrees

- O guarda cria a raiz e exporta `TMPDIR`. Cada pai ou lote cria seu `$T`. O guarda é responsável pela remoção final da raiz. `bin/tests/test_codex_n_vagas.sh:45-57,90-107,125`.
- As fontes `orig.sh`, `orig_adm.py` e `orig_pz.sh` são escritas na montagem. O pai lê as fontes para o inventário das guardas. Os lotes as leem para restaurar e aplicar mutantes. `bin/tests/test_codex_n_vagas.sh:133,165-167,1370-1375,1383-1399`.
- `UNI` é escrito pela consulta `--universo` e lido por `_prov`. `CPU_SELO` e `CPU_OUTRA` são escritos por `_cpu_do_lote` e lidos pela montagem de recursos e pelo caso de afinidade. `bin/tests/test_codex_n_vagas.sh:171-175,195-197,498-510`.
- `N` é inicializado na montagem e incrementado por `_nova_wt`, com compensação expressa quando `_roda` é lançado em subshell. `WTN` é escrito por `_nova_wt` ou `_roda` com `WT_X`. `bin/tests/test_codex_n_vagas.sh:299,307-309,325,572`.
- Os leitores diretos de `WTN` são os lançadores e os casos que examinam descritores, reutilizam worktree, trocam inode, matam titular, executam descarte ou verificam commit. `bin/tests/test_codex_n_vagas.sh:326-334,689-692,801-812,843,949-952,1074,1207,1249`.
- O Git registra cada worktree criada. O wrapper consulta registro, HEAD, Git comum, backpointer e inventário. O titular trava o diretório e compara seu inode na autorização. `bin/tests/test_codex_n_vagas.sh:309`, `bin/codex_pergunta.sh:714-722,800-803,1107-1113`, `bin/codex_admissao.py:202-225,228-244,272-278`.
- Os escritores especiais da worktree são a ação do Codex falso, a troca de diretório em M6, o descarte executado em `recusa_morte` e o commit da porta em `enc_limpa`. `bin/tests/test_codex_n_vagas.sh:227,949-951,1220-1224,1242-1250`.

### D. Fila e quantidade de lotes

| Estado | Escritor | Leitor |
|---|---|---|
| `LOTES` | Declaração inicial | Laços de lançamento e coleta do pai. `bin/tests/test_codex_n_vagas.sh:111,1418-1419` |
| `LK` | Argumento de `--lote` | Escolha de CPU, declaração e despacho. `bin/tests/test_codex_n_vagas.sh:122,172,1275-1280,1370` |
| `declaradas.<k>` | `_vez` | Pai, comparação de listas e inventário. `bin/tests/test_codex_n_vagas.sh:1276,1422,1435-1442` |
| `tomada.<n>` | `_vez`, por `mkdir` | Demais concorrentes de `_vez`. `bin/tests/test_codex_n_vagas.sh:1276` |
| `res.<n>` | `_fecha_vez` | Agregador de resultados. `bin/tests/test_codex_n_vagas.sh:1269-1274,1435-1439` |
| `tab.<n>` | Executor do mutante | `_confere_tab`. `bin/tests/test_codex_n_vagas.sh:1383,1400-1406,1425-1433` |
| `lote.<k>` | Redirecionamento do pai | Pai, após `wait`. `bin/tests/test_codex_n_vagas.sh:1418-1422` |
| `mutantes.txt` | Pai, via `_confere_tab` | Contagem, impressão e veredito final. `bin/tests/test_codex_n_vagas.sh:1429,1434,1443-1450` |

### Quem chama o selo

- `bin/suite_impacto_host.sh` percorre `bin/tests/test_*.sh` da candidata e aplica o teto de 300 segundos neste selo. `bin/suite_impacto_host.sh:16-26,47-59,433-438`.
- `bin/regua.sh` também percorre e executa todos os `tests/test_*.sh`. `bin/regua.sh:138-145`.
- `bin/volta_intermediaria.sh` chama a bateria de host, inclusive na modalidade `--somente-host`. `bin/volta_intermediaria.sh:16-33,75`.
- A via de impacto passa por `suite.sh`, `vizinhos_da_volta.py` e `suite_impacto.py`. `bin/suite.sh:265-272`, `bin/vizinhos_da_volta.py:33`, `bin/suite_impacto.py:289-306`.
- O próprio selo relança a si mesmo por meio do guarda, do pai e dos lotes. `bin/tests/test_codex_n_vagas.sh:117-123,1418`.
- O teto de 300 segundos também possui asserção explícita em `bin/tests/test_suite_impacto.py:965-973`.

Outros lançamentos manuais, automações externas e a identidade das duas voltas que atingiram o teto são [nao verificado]. A economia efetiva das propostas permanece [nao verificado].

## 20/12 06:04 · sessao 611abff9f316 · SELOS-LENTOS-CENSO-300 · censo · origem=Code

RESUMO: achado | proximo: medir duracao por caso, mutante e lote, discriminando esperas e custo dos processos | onde: bin/tests/test_codex_n_vagas.sh:1279 e :1403

## 1. Mapa dos casos e mutantes

O selo declara **57 casos e 88 mutantes, totalizando 145 unidades**. São 78 tags de mutação distintas, distribuídas em 70 mutantes do wrapper, 13 de `codex_admissao.py` e 5 de `pausar.sh`. Cada mutante executa novamente seu caso inteiro e precisa produzir a falha específica esperada. (`bin/tests/test_codex_n_vagas.sh:112,1255-1258,1282-1369,1383-1411`)

### Grupos de prova

Na tabela, cada caso apresenta entre parênteses **número de mutantes / número de chamadas previstas ao wrapper por execução do caso**, considerando o percurso completo até o fim.

| Grupo | Casos | Mutantes | Casos e chamadas previstas |
|---|---:|---:|---|
| Capacidade, configuração e reuso | 8 | 7 | `vagas_n` (3/9), `vagas_n_m6` (1/1), `teto` (1/5), `n_presas` (0/2), `n_mais_1` (1/5), `n_alem` (1/3), `reuso` (0/3), `vagas1` (0/2). `bin/tests/test_codex_n_vagas.sh:398-463,956-969` |
| Portão por concorrência, saúde e legado | 8 | 16 | `carga` (1/2), `janela` (4/6), `health` (3/5), `health_lento` (4/5), `comum` (0/3), `estado_alheio` (1/2), `portao_vaga1` (1/3), `gemea_so` (2/4). `bin/tests/test_codex_n_vagas.sh:465-495,512-533,1029-1050` |
| Provisionamento, meta-trava, pausa e censo | 6 | 5 | `vaga_io` (1/4), `provisao` (1/2), `meta_abre` (1/2), `meta_ocupada` (1/1), `pausa_espera` (1/2), `censo_sem_vaga` (0/1). `bin/tests/test_codex_n_vagas.sh:534-587` |
| Afinidade de CPU | 1 | 4 | `cpuset` (4/4), incluindo leitura e verificador. `bin/tests/test_codex_n_vagas.sh:497-511` |
| Trilha, projeção, histórico e resultados | 9 | 15 | `trilha` (4/5), `trilha_fecha` (2/2), `publica` (1/1), `estado_leitor` (0/0), `normaliza` (1/3), `fim_motivo` (1/3), `historico` (3/3), `registro_naoreg` (2/4), `fecho_meta` (1/2). `bin/tests/test_codex_n_vagas.sh:588-658,712-798` |
| Leases, descritores e exclusividade da wt | 7 | 6 | `lease_dono_morto` (1/2), `lease_titular_morto` (1/3), `lease_fds` (0/2), `lease_legado` (0/2), `lease_pid` (0/1), `mesma_wt` (2/5), `gemea_n2` (2/2). `bin/tests/test_codex_n_vagas.sh:660-710,799-836,1052-1068` |
| Espera, pausa e revalidação M5/M6 | 9 | 22 | `m5_slot` (4/1), `m5_gate_preso` (2/1), `m5_resposta` (2/2), `m6` (7/6), `m5_pz_meta` (1/0), `pz_seq10` (1/0), `pz_soltar_duplo` (1/0), `trava_quebrada` (3/3), `prazo_espera` (1/1). `bin/tests/test_codex_n_vagas.sh:868-955,970-1028,1227-1236` |
| Morte de processos e proteção da wt | 8 | 12 | `mesma_wt_morte` (1/2), `vaga_inutil` (2/2), `fecho_sem_titular` (1/1), `go_morto` (1/1), `sigpipe` (2/1), `sigterm` (3/1), `coproc_morto` (1/1), `recusa_morte` (1/1). `bin/tests/test_codex_n_vagas.sh:1069-1226` |
| Encadeamento | 1 | 1 | `enc_limpa` (1/1). Prova a recusa de armar a cadeia quando o hook deixa a wt suja. `bin/tests/test_codex_n_vagas.sh:1237-1254` |
| **Total** | **57** | **88** | Contagem das listas em `bin/tests/test_codex_n_vagas.sh:1255-1258,1282-1369` |

### Paralelismo

- **Seis lotes paralelos**, cada um com cenário, repositório vivo e shims próprios. A distribuição é dinâmica, por `mkdir` exclusivo na fila de unidades. (`bin/tests/test_codex_n_vagas.sh:108-112,125-149,1275-1279,1417-1423`)
- Dentro de cada lote, os casos são executados em série, seguidos dos mutantes em série. Um lote pode começar mutantes enquanto outro ainda executa um caso original. (`bin/tests/test_codex_n_vagas.sh:1279,1383-1411`)
- Dentro dos casos há concorrência deliberada. `_prende` lança um wrapper em segundo plano e aguarda sua chegada ao Codex antes de prosseguir. `_bg` permite interferir na chamada enquanto ela está admitida. Os casos também criam detentores de travas e processos de leitura/escrita em FIFO. (`bin/tests/test_codex_n_vagas.sh:331-342,411-416,602-606,839-854`)
- `pz_soltar_duplo` executa duas retiradas de pausa simultaneamente, ambas aguardando a meta. (`bin/tests/test_codex_n_vagas.sh:997-1008`)
- `SO_CASOS` executa somente os casos selecionados, em série, sem mutantes, com veredito próprio. (`bin/tests/test_codex_n_vagas.sh:1259-1264`)

## 2. Onde o tempo pode ir

### 2.1. Volume de processos e operações repetidas

Contagem estática dos percursos completos dos casos, ponderada pela tabela de mutantes. Saídas antecipadas e desvios provocados pela mutação podem alterar a quantidade efetivamente executada.

| Operação | Originais | Mutantes | Total |
|---|---:|---:|---:|
| Wrapper via `_roda` | 85 | 175 | 260 |
| Wrapper via `_prende` | 35 | 44 | 79 |
| Wrapper via `_bg` | 19 | 62 | 81 |
| Wrapper direto de leitura/verificador | 2 | 8 | 10 |
| **Chamadas ao wrapper** | **141** | **289** | **430** |
| Chamadas a `pausar.sh` | 10 | 19 | 29 |

Fontes da contagem: corpos dos casos em `bin/tests/test_codex_n_vagas.sh:398-1254`, tabela de repetição em `bin/tests/test_codex_n_vagas.sh:1282-1369`.

Outros custos identificáveis:

- **Sete montagens de cenário**, considerando o pai e os seis lotes. Cada montagem cria um Git temporário, commits, arquivos de prova, shims e configuração. (`bin/tests/test_codex_n_vagas.sh:125-197,1417-1418`)
- **Até 409 criações de worktrees** nos percursos contabilizados, descontadas as chamadas de leitura e as reutilizações explícitas de wt. A limpeza entre unidades conserva as worktrees existentes. Isso faz crescer a listagem consultada pelo wrapper dentro de cada lote. (`bin/tests/test_codex_n_vagas.sh:307-309,325,378-382,807-830,1087`; `bin/codex_pergunta.sh:714-716`)
- Cada unidade concluída impõe uma limpeza adicional pelo executor da fila. São 145 chamadas de limpeza, além das internas aos casos. Cada limpeza republica a configuração mediante cinco comandos Git quando `_n 2` segue o percurso normal. Estas limpezas externas representam 725 chamadas Git previstas. (`bin/tests/test_codex_n_vagas.sh:183-193,378-382,1279,1403`)
- Cada mutante restaura três arquivos e lança um Python para aplicar a alteração. São **264 comandos `cp` e 88 lançamentos de Python** previstos apenas na preparação das mutações. (`bin/tests/test_codex_n_vagas.sh:1388-1400`)
- Há cópia explícita da árvore da wt no cenário de troca de inode de `m6`, uma vez no caso e até sete vezes em suas repetições mutantes. (`bin/tests/test_codex_n_vagas.sh:945-953,1288-1292,1345,1362`)
- No ramo de leitura de `cpuset`, a primeira chamada que encontra a cópia por hash ausente executa `git archive | tar`, seguido de `chmod -R`. A cópia existente é reutilizada. (`bin/codex_pergunta.sh:928-938`; `bin/tests/test_codex_n_vagas.sh:502-508`)

### 2.2. Custo interno de uma chamada ao wrapper

Uma chamada construtora normal, bem-sucedida, com o primeiro slot livre, percorre aproximadamente **25 invocações Git e 28 lançamentos de Python**, além de comandos auxiliares de shell. A contagem segue os sítios abaixo.

| Custo | Sítios |
|---|---|
| Git de identificação do repo, hash e configuração | `bin/codex_pergunta.sh:134,143,616` |
| Git de registro, topologia e base da wt | `bin/codex_pergunta.sh:714-720,796` |
| Três inventários da árvore, cada um com quatro consultas Git ordinárias, leitura dos arquivos e cálculo dos blobs | `bin/codex_pergunta.sh:360-425,799,1107,1199` |
| Git adicional na projeção e revalidação | `bin/codex_pergunta.sh:807,1102,1110-1113` |
| Pythons de fronteira, universo, censo, titular, projeção, trilha, abertura de arquivos, inventário e preparação do prompt | `bin/codex_pergunta.sh:191,218,248,574,599,619,729,754,799,807-809,836,854,870,900,908,1000,1018,1048,1072-1073,1107,1115,1138,1194-1199,1255` |

Há ainda uma amplificação relevante:

- **Todo Git e Python lançado pelo wrapper passa por um shim Bash**, que percorre os descritores em `/proc` e chama `readlink` para detectar herança indevida de vagas antes de executar o binário real. (`bin/tests/test_codex_n_vagas.sh:198-207,312-318`)
- `codex_admissao.py` é carregado na consulta `--universo`, no titular e novamente por `importlib` na projeção de abertura. (`bin/codex_pergunta.sh:462-466,619,754,807`; `bin/codex_admissao.py:42-49,310-320`)
- O `disjuntor.py --censo` do cenário sai pelo caminho falso antes do `exec(compile(...))` que carregaria o módulo real. O wrapper atual chama esse caminho CLI. (`bin/tests/test_codex_n_vagas.sh:136-148`; `bin/codex_pergunta.sh:729`)
- O cenário prepara uma lista falsa de nomes, mas não copia `raspar_publico.py` para a raiz temporária. A tentativa de raspagem está no percurso do wrapper e tem fallback de pergunta retida. (`bin/tests/test_codex_n_vagas.sh:132-168,297,313`; `bin/codex_pergunta.sh:894-913`)

O custo efetivo de inicialização de processos, Git, importações, descritores, E/S e concorrência pelos vCPU permanece **[nao verificado]**.

### 2.3. Prazos de trava e de protocolo

| Prazo | Onde pode ser consumido |
|---|---|
| **30 s** padrão da meta | Admissão, revalidação e fecho. `bin/tests/test_codex_n_vagas.sh:192`; `bin/codex_pergunta.sh:597,747,1099` |
| **1 s** de meta | `meta_ocupada`, uma execução original e uma mutante. `bin/tests/test_codex_n_vagas.sh:558-565,1310` |
| **2 s + 2 s** potenciais | Em `m6_meta`, a meta fica presa enquanto se espera o rc. Podem vencer sucessivamente a autorização e a tentativa de fecho. O caso tem sete mutantes. `bin/tests/test_codex_n_vagas.sh:927-929`; `bin/codex_pergunta.sh:597,1099` |
| **2 s e 8 s** de meta | As duas fases de `fecho_meta`, repetidas pelo mutante correspondente. `bin/tests/test_codex_n_vagas.sh:773-797,1339` |
| **30 s** | `pausar.sh`, publicação e retirada sob a meta. `bin/pausar.sh:23-30,53,88` |
| **60 s** | Aquisição de trava pelos detentores artificiais dos casos. `bin/tests/test_codex_n_vagas.sh:411,560,569,776,789` |
| **1 s por tentativa** | Esperas de gate, slot e resposta do construtor. `bin/codex_pergunta.sh:988-992,1007-1057` |
| **2 s / 3 s** | Prazo forçado da resposta em `m5_resposta` e do slot em `prazo_espera`. `bin/tests/test_codex_n_vagas.sh:914-918,1227-1235` |
| **20 s por leitura** | Resposta inicial do titular, `CONFERE` e prova de vida. `bin/codex_pergunta.sh:553-559,758,1104-1106` |
| **30 s / 50 s** | Escalada de encerramento do executor e espera de RC após [nome]. `bin/codex_pergunta.sh:561-567,1140`; `bin/codex_admissao.py:139-145` |
| **1929 s** | TIMEOUT padrão do construtor, empregado em orçamentos sucessivos de espera e execução. `bin/codex_pergunta.sh:151-165,1006,1056,1145` |
| **75 s** | Trava de encadeamento `lanca.lock`. `bin/codex_pergunta.sh:658-675` |
| **1800 s**, depois **20 s** e **60 s por comando de limpeza** | Guarda do selo, encerramento e limpeza de processos/temporários. `bin/tests/test_codex_n_vagas.sh:38,72-106` |
| **300 s**, com escalada após **5 s** | Teto externo efetivo deste selo na suite host. `bin/suite_impacto_host.sh:18-36,47-52` |

O wrapper também aguarda o RC após GO por um `read` sem prazo próprio. O titular supervisiona o executor pelo pipe e pelo pidfd. (`bin/codex_pergunta.sh:1153`; `bin/codex_admissao.py:148-163`)

### 2.4. Esperas por estado, em laços

Os valores abaixo são as pausas entre sondagens e seus limites nominais, aos quais se soma o tempo das próprias sondagens.

| Espera | Frequência e limite | Fonte |
|---|---|---|
| Chegada ao Codex em `_prende` | 0,1 s × até 300. Até 79 entradas nos percursos contabilizados | `bin/tests/test_codex_n_vagas.sh:331-337` |
| Saída em `_solta` | 0,1 s × até 300, para chamadas presas, inclusive na limpeza | `bin/tests/test_codex_n_vagas.sh:339-346` |
| Liberação das vagas | 0,1 s × até 100, sondando todas as vagas e a legada. Uma verificação por limpeza, além das explícitas | `bin/tests/test_codex_n_vagas.sh:370-382` |
| Soltura de shims e detentores artificiais | 0,1 s × até 1800 por retenção | `bin/tests/test_codex_n_vagas.sh:203,229,252,261,411,560,569` |
| Aquisição de trava pelo cenário | 0,05 s × até 100 em `n_mais_1`, `meta_ocupada`, `pausa_espera`. Os dois subcasos de `fecho_meta` usam 0,1 s × 50 cada | `bin/tests/test_codex_n_vagas.sh:412,561,570,777,790` |
| Chegada à espera da admissão | 0,05 s × até 200 em `pausa_espera` | `bin/tests/test_codex_n_vagas.sh:573-574` |
| Liberação de vaga específica | 0,1 s × até 50 em `n_alem`, `reuso` e `portao_vaga1` | `bin/tests/test_codex_n_vagas.sh:435,442,530` |
| Chegada a `abriu` | 0,1 s × até 150, nos cenários que invocam `_ate_abriu` | `bin/tests/test_codex_n_vagas.sh:849-852` |
| Espera por rc | 0,1 s × 80, 100 ou 150, segundo a chamada de `_ate_rc` | `bin/tests/test_codex_n_vagas.sh:854,884,900,910,916` |
| Encerramento em `_fim_bg` | Até 10 s por rc, mais 10 s após TERM se necessário, mais 10 s pelo lançador | `bin/tests/test_codex_n_vagas.sh:861-865` |
| Transição do gate | 0,05 s × até 100 em `m5_slot`, repetido por quatro mutantes | `bin/tests/test_codex_n_vagas.sh:875-880,1282-1285,1294` |
| Dois processos na fila da meta | 0,1 s × até 100 em `pz_soltar_duplo`, repetido por um mutante | `bin/tests/test_codex_n_vagas.sh:1002-1004,1297` |
| Morte ou liberação das leases | Laços de 0,1 s, até 50 ou 100 iterações por ocorrência, nos cenários de morte de dono/titular e mesma wt | `bin/tests/test_codex_n_vagas.sh:664-667,675-680,823-834,1056-1067,1079,1212` |
| Chegada às fases interceptadas | 0,1 s × até 150 em `_a_sem_titular`, `go_morto`, `sigterm`, `recusa_morte` | `bin/tests/test_codex_n_vagas.sh:1075,1129,1167,1208` |
| Coproc colhido | 0,1 s × até 200, em `coproc_morto` e seu mutante | `bin/tests/test_codex_n_vagas.sh:1191,1367` |
| Colheita final dos processos | 0,01 s entre rodadas de encerramento da guarda | `bin/tests/test_codex_n_vagas.sh:82-91` |

A quantidade de iterações efetivamente consumidas por cada uma dessas esperas é **[nao verificado]**.

## 3. Classificação das esperas fixas

| Espera fixa | Ocorrências previstas | Parte da prova ou espera por estado? |
|---|---|---|
| **9 s**, curl falso | Uma no caso `health` e uma em cada repetição que alcança a consulta com `SONO_X=9`. Dos três mutantes, o de `portao` suprime essa consulta e o de prazo amplia o timeout para 20 s. | **Parte da prova temporal.** A consulta precisa durar mais que os 5 s permitidos. O marcador `acordou` distingue conclusão da consulta de interrupção pelo prazo. `bin/tests/test_codex_n_vagas.sh:291,477-486,1315,1322-1323`; `bin/codex_pergunta.sh:781` |
| **20 s**, leitor de FIFO atrasado, com `timeout 45` | Uma em `trilha` e uma em cada um de seus quatro mutantes. | **Parte da prova temporal.** Demonstra que a abertura do FIFO recusa antes de 15 s, enquanto o leitor ainda não chegou. `bin/tests/test_codex_n_vagas.sh:598-610,1333-1336` |
| **20 s**, escritor de FIFO atrasado, com `timeout 25` | Uma em `registro_naoreg` e uma em cada um de seus dois mutantes. | **Parte da prova temporal.** A abertura do registro precisa recusar antes de 15 s, sem aguardar o escritor. `bin/tests/test_codex_n_vagas.sh:755-769,1346-1347` |
| **8 s**, detentor da meta | Uma em `fecho_meta` e uma em seu mutante. | **Parte da prova de vencimento da meta de 2 s.** O requisito é manter a trava até a recusa. O processo detentor pode ser coordenado pelo estado da chamada. `bin/tests/test_codex_n_vagas.sh:773-785,1339` |
| **2 s**, detentor da meta | Uma em `fecho_meta` e uma em seu mutante. | **Parte do controle de espera bem-sucedida.** A soltura precisa ocorrer dentro dos 8 s de prazo. O instante da soltura pode ser coordenado pela chegada do fecho à trava. `bin/tests/test_codex_n_vagas.sh:786-797` |
| **1,5 s** | Uma em `m5_gate_preso`, mais duas repetições mutantes. | **Espera por estado observável.** Interessa que o wrapper esteja aguardando o gate quando ocorre o pulso da pausa. `bin/tests/test_codex_n_vagas.sh:889-904,1284,1295` |
| **1 s** | Uma em `m5_resposta`, mais duas repetições mutantes. | **Espera por estado observável.** Interessa que a chamada esteja na espera da trava da resposta antes da pausa. `bin/tests/test_codex_n_vagas.sh:905-919,1286-1287` |
| **1 s + 1 s** | Duas em `m5_pz_meta` e duas no seu mutante. | **Espera por estado observável.** A prova é a publicação e retirada ordenadas pela meta. O próprio selo já possui uma sonda de descendente `flock` para cenário semelhante. `bin/tests/test_codex_n_vagas.sh:970-985,994-1004,1293` |
| **1 s** no tratador TERM do Codex falso | Armado uma vez em `sigterm` e uma vez em cada um dos três mutantes correspondentes. Consumo depende da entrega do sinal. | **Parte da montagem da prova de ordem.** Cria intervalo entre TERM e morte, permitindo verificar que o wrapper aguardou o executor. A duração exata de 1 s não é uma asserção. `bin/tests/test_codex_n_vagas.sh:217,1161-1177,1355-1356,1358` |
| **1,5 s** no titular artificial | Uma em `coproc_morto` e uma em seu mutante. | **Espera artificial, substituível por estado.** A prova é o coproc já colhido e seus descritores ausentes. O wrapper modificado pelo selo já aguarda `ADM_PID` desaparecer. `bin/tests/test_codex_n_vagas.sh:1184-1199,1367` |
| **30 s** no Python de abertura segura de arquivo | Uma por abertura que alcance essa linha. Uma chamada construtora bem-sucedida ordinária tem nove dessas aberturas. | **Retenção artificial do descritor.** O wrapper recebe PID/fd/inode, reabre o descritor e mata o auxiliar com KILL. Os 30 s servem como limite de retenção e não são uma espera integral planejada. `bin/codex_pergunta.sh:206-225,854,870,1000,1018,1048,1072-1073,1194,1255` |

As pausas fixas de 1,5 s e 1 s nos cenários M5 e nas duas fases de `m5_pz_meta` somam **11,5 segundos de trabalho serial distribuído entre unidades**, contando os originais e mutantes que percorrem essas linhas. (`bin/tests/test_codex_n_vagas.sh:894,908,974,980,1284-1287,1293,1295`)

Todos os laços de sondagem da seção 2.4 aguardam um estado explícito. A preservação da prova exige conservar a condição observada e seu tratamento de falha. (`bin/tests/test_codex_n_vagas.sh:336-341,370-376,849-865,875-880,1002-1004,1191`)

**O que somente a medição responde:** a contribuição de cada unidade para o caminho crítico dos seis lotes, quais mutantes consomem seus prazos integrais, quanto tempo os detentores artificiais permanecem vivos após a tentativa de encerramento, e quanto dos 257 s informados decorre de criação de processos, Git, E/S, sondagens ou disputa de CPU. As duas voltas que atingiram 300 s e a duração isolada informada permanecem **[nao verificado]**.

## 20/12 06:03 · sessao 714413cf9267 · HJ-066 · construtor · origem=Code

RESUMO: verde | proximo: Code conferir RED, mutantes e suite | onde: app/core/tests/test_dashboard_colab_sem_ferias_beneficios.py:37

## HJ-066 — volta c1

### Decisões implementadas

- **D1.** Removidos os cards completos de Férias e Benefícios das duas dashboards, inclusive a segunda linha do Financeiro na v2. (`app/templates/core/dashboard_colaborador_v2.html:96`, `app/templates/core/dashboard_colaborador.html:134`)
- **D2.** Financeiro e Holerites preservados. Na v2, aplicado o espaçador de Ausência e retirada a margem inferior da última linha. (`app/templates/core/dashboard_colaborador_v2.html:92`, `:98`, `:99`, `:104`)
- **D3.** Comparação integral com o HEAD confirmou a preservação byte a byte dos demais trechos, incluindo os modais de cadastro. (`app/templates/core/dashboard_colaborador_v2.html:111`, `app/templates/core/dashboard_colaborador.html:158`)
- **D4.** Preservadas as rotas, views e telas de Férias e Benefícios. (`app/ferias/urls.py:13`, `app/ferias/views.py:108`, `app/colaboradores/urls.py:73`, `app/colaboradores/views.py:2067`)

### Quem mais leva às telas

- A navbar de gestão mantém Férias, Solicitações VA/VT e Benefícios VA/VT. (`app/templates/base.html:254`, `:255`, `:256`)
- Os botões Cancelar de criação de período e agendamento continuam levando ao saldo de férias. (`app/templates/ferias/criar_periodo.html:28`, `app/templates/ferias/agendar.html:31`)
- O serviço de ausências fornece o endereço do saldo de férias para correção. (`app/ponto/services/ausencia.py:120`, `:129`, `:154`)
- Os retornos das operações de férias continuam apontando para o saldo. (`app/ferias/views.py:148`, `:242`, `:305`, `:331`, `:365`, `:368`, `:387`, `:435`, `:498`, `:722`, `:910`, `:911`, `:933`, `:934`, `:951`, `:960`, `:979`, `:1030`, `:1045`)
- A notificação ao DP por férias recusadas mantém o link para o saldo. (`app/ferias/views.py:1012`)
- Meu Atendimento mantém a confirmação e recusa de férias. (`app/templates/chamados/meu_atendimento.html:5`, `app/templates/ferias/_meu_atendimento_ferias.html:8`, `:12`)

A rota `beneficios_colaborador` permanece disponível ao próprio colaborador e aos usuários autorizados. A busca estática encontrou como referências diretas remanescentes sua declaração e sua view. (`app/colaboradores/urls.py:73`, `app/colaboradores/views.py:2067`)

### Testes e RED-CERTO [nao verificado]

| Teste | Mordida esperada | Referência | [nao verificado]
|---|---|---|
| T1 | Na base, o GET real da v2 contém os dois links proibidos | `app/core/tests/test_dashboard_colab_sem_ferias_beneficios.py:37` |
| T2 | A remoção de Holerites ou Ausência provoca falha | `app/core/tests/test_dashboard_colab_sem_ferias_beneficios.py:43` |
| T3 | Na base, a renderização da v1 contém os dois links proibidos | `app/core/tests/test_dashboard_colab_sem_ferias_beneficios.py:48` |

Os testes usam `reverse()` e inspecionam os links das âncoras, com relógio congelado conforme o padrão existente. (`app/core/tests/test_dashboard_colab_sem_ferias_beneficios.py:13`, `:26`, `:32`, `:41`, `:45`, `:55`)

Comando exato para o Code executar os três testes: [nao verificado]

```bash
bash /home/ronald/wt-codex-hj-066-055816/bin/suite.sh \ [nao verificado]
  --dir /home/ronald/wt-codex-hj-066-055816 \
  --only "core.tests.test_dashboard_colab_sem_ferias_beneficios"
```

**Prova executada.** `python3 -m py_compile` retornou rc 0, com `PYTHONDONTWRITEBYTECODE=1` e cache temporário removido após a compilação. `git diff --check` também passou. Os três arquivos solicitados são as únicas alterações da cópia. [nao verificado]

**RED, GREEN e morte dos mutantes em execução permanecem [nao verificado].** A certificação cabe ao Code e ao opus verificador.

## Mutantes

Os quatro patches abaixo passaram em `git apply --check --recount --unidiff-zero` a partir da raiz da cópia.

**M1 — Restaura Férias na v2.** Deve derrubar T1. (`app/core/tests/test_dashboard_colab_sem_ferias_beneficios.py:41`)

```diff
diff --git a/app/templates/core/dashboard_colaborador_v2.html b/app/templates/core/dashboard_colaborador_v2.html
--- a/app/templates/core/dashboard_colaborador_v2.html
+++ b/app/templates/core/dashboard_colaborador_v2.html
@@ -105,0 +106,7 @@
+      <div class="flex gap-2">
+        <a href="{% url 'ferias:saldo_ferias' colaborador.id %}" style="flex:1;min-width:0;display:flex;flex-direction:column;align-items:center;text-align:center;padding:11px 6px;border-radius:14px;background:#f8fbff;border:1px solid #eef3fa;text-decoration:none;">
+          <div style="width:54px;height:54px;border-radius:15px;background:#fbd0e0;display:flex;align-items:center;justify-content:center;flex-shrink:0;"><svg width="26" height="26" viewBox="0 0 24 24" fill="none" stroke="#A32D2D" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><rect x="3" y="4" width="18" height="18" rx="2"/><line x1="16" y1="2" x2="16" y2="6"/><line x1="8" y1="2" x2="8" y2="6"/><line x1="3" y1="10" x2="21" y2="10"/></svg></div>
+          <p style="font-size:14px;font-weight:700;color:#1a1a2e;margin:8px 0 0;">Férias</p>
+        </a>
+        <div style="flex:1;min-width:0;"></div>
+      </div>
```

**M2 — Restaura Benefícios na v2.** Deve derrubar T1. (`app/core/tests/test_dashboard_colab_sem_ferias_beneficios.py:41`)

```diff
diff --git a/app/templates/core/dashboard_colaborador_v2.html b/app/templates/core/dashboard_colaborador_v2.html
--- a/app/templates/core/dashboard_colaborador_v2.html
+++ b/app/templates/core/dashboard_colaborador_v2.html
@@ -104 +104,4 @@
-        <div style="flex:1;min-width:0;"></div>
+        <a href="{% url 'colaboradores:beneficios_colaborador' colaborador.id %}" style="flex:1;min-width:0;display:flex;flex-direction:column;align-items:center;text-align:center;padding:11px 6px;border-radius:14px;background:#f8fbff;border:1px solid #eef3fa;text-decoration:none;">
+          <div style="width:54px;height:54px;border-radius:15px;background:#d0ecd3;display:flex;align-items:center;justify-content:center;flex-shrink:0;"><svg width="26" height="26" viewBox="0 0 24 24" fill="none" stroke="#1f7a4d" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><rect x="2" y="5" width="20" height="14" rx="2"/><line x1="2" y1="10" x2="22" y2="10"/></svg></div>
+          <p style="font-size:14px;font-weight:700;color:#1a1a2e;margin:8px 0 0;">Benefícios</p>
+        </a>
```

**M3 — Restaura Férias na v1.** Deve derrubar T3. (`app/core/tests/test_dashboard_colab_sem_ferias_beneficios.py:55`)

```diff
diff --git a/app/templates/core/dashboard_colaborador.html b/app/templates/core/dashboard_colaborador.html
--- a/app/templates/core/dashboard_colaborador.html
+++ b/app/templates/core/dashboard_colaborador.html
@@ -152,0 +153,12 @@
+
+    <a href="{% url 'ferias:saldo_ferias' colaborador.id %}"
+       style="display:flex;align-items:center;gap:10px;padding:7px 10px;border-radius:10px;background:#f8fbff;border:1px solid #dce8f5;text-decoration:none;margin-bottom:5px;">
+      <div style="width:36px;height:36px;border-radius:10px;background:#fcebeb;display:flex;align-items:center;justify-content:center;flex-shrink:0;">
+        <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="#A32D2D" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><rect x="3" y="4" width="18" height="18" rx="2"/><line x1="16" y1="2" x2="16" y2="6"/><line x1="8" y1="2" x2="8" y2="6"/><line x1="3" y1="10" x2="21" y2="10"/></svg>
+      </div>
+      <div class="flex-1">
+        <p style="font-size:13px;font-weight:700;color:#1a1a2e;margin:0;">Férias</p>
+        <p style="font-size:11px;color:#8896ab;margin:1px 0 0;">Saldo e solicitações</p>
+      </div>
+      <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="#1a1a2e" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" style="opacity:.3;flex-shrink:0;"><path d="M9 5l7 7-7 7"/></svg>
+    </a>
```

**M4 — Remove Holerites da v2.** Deve derrubar T2. (`app/core/tests/test_dashboard_colab_sem_ferias_beneficios.py:45`)

```diff
diff --git a/app/templates/core/dashboard_colaborador_v2.html b/app/templates/core/dashboard_colaborador_v2.html
--- a/app/templates/core/dashboard_colaborador_v2.html
+++ b/app/templates/core/dashboard_colaborador_v2.html
@@ -100,4 +99,0 @@
-        <a href="{% url 'holerite:meus' %}" style="flex:1;min-width:0;display:flex;flex-direction:column;align-items:center;text-align:center;padding:11px 6px;border-radius:14px;background:#f8fbff;border:1px solid #eef3fa;text-decoration:none;">
-          <div style="width:54px;height:54px;border-radius:15px;background:#dcecc3;display:flex;align-items:center;justify-content:center;flex-shrink:0;"><svg width="26" height="26" viewBox="0 0 24 24" fill="none" stroke="#3B6D11" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><rect x="2" y="3" width="20" height="14" rx="2"/><line x1="8" y1="21" x2="16" y2="21"/><line x1="12" y1="17" x2="12" y2="21"/></svg></div>
-          <p style="font-size:14px;font-weight:700;color:#1a1a2e;margin:8px 0 0;">Holerites</p>
-        </a>
```

**LEI-AKITA:** origem=app/templates/core/dashboard_colaborador_v2.html:96 e app/templates/core/dashboard_colaborador.html:134, testemunha=HTML da rota core:dashboard (app/core/views.py:269), RED=app/core/tests/test_dashboard_colab_sem_ferias_beneficios.py:37 e :48, quem-mais-le=app/core/views.py:269, app/ponto/tests/test_envio_justificativa_unico.py:668 e :717, app/tools/check_frontend_urls.py:28, juizes novos=0, padrao=Single Source of Truth (app/docs/GLOSSARIO.md:11).

## 20/12 06:00 · sessao c32f27446468 · A4-PUSH-FILA-DO-VERIF-PB2 · leitura · origem=Code

RESUMO: achado | proximo: medir alcance e fechar os RED da PWA antes do construtor | onde: app/ponto/views.py:2695-2701, CLAUDE.md:233-238

**OBRA A4-PUSH-FILA-DO-VERIF-PB2 — Dossiê de leitura** [nao verificado]

Hash informado: `464118b3a9b25803794a14d77755f54f929984c6`. A cópia está sem metadados Git, portanto a identidade do HEAD por conferência independente está [nao verificado].

## 1. Mapa das portas e disparos

A autoridade de nascimento da ausência é `criar_ausencia`. A abertura do atendimento persistente ao DP é `abrir_chamado_ausencia_colab`. Esta última tem dois chamadores diretos de produção, a PWA e a API. (`app/ponto/views.py:2685-2696`, `app/api/views.py:1791-1827`, `app/ponto/services/ausencia.py:942-990`)

### Disparos da família de ausência

| Emissor | Condição | Título | Corpo | Link |
|---|---|---|---|---|
| Serviço `abrir_chamado_ausencia_colab` | Chamado efetivamente criado | `TIPO - [SEM DOCUMENTO -] NOME - PERÍODO`, com prefixo `CONFERIR TIPO` quando pertinente | `ESPERA` do estado real, com inicial maiúscula e ponto. Para estado legado, `get_status_display()` | `/ponto/ausencias/?registro=<id>` |
| View PWA `submeter_ausencia` | Chegou normalmente ao retorno do serviço de abertura | `Nova ausência — NOME` | Rótulo vigente do tipo e intervalo de datas | `/ponto/ausencias/` |

Fontes dos dois disparos e da condição adicional do título: `app/ponto/services/ausencia.py:904-918,953-989`, `app/ponto/views.py:2695-2701`.

**Deduplicação.** O serviço usa a chave colaborador + módulo `ausencia_colab` + `contexto_json.ausencia_id`. O gate serializa a consulta e o nascimento sob trava do colaborador. Chamado existente retorna `criado=False`, inclusive quando renasce. A view PWA dispara independentemente desse resultado. (`app/ponto/services/ausencia.py:965-989`, `app/chamados/models.py:998-1024`, `app/ponto/views.py:2695-2701`)

**Destinatários.** Ambos chamam o mesmo `push_dp`. Recebem os usuários dos grupos `dp_rh`, `admin_ti` e dos setores ativos com competência `dp`, sem filtro de empresa. A seleção deduplica usuários, e o envio percorre as subscriptions ativas do colaborador vinculado a cada usuário. Não há deduplicação entre duas chamadas de `push_dp`. (`app/chamados/push_utils.py:12-86`)

O número abaixo é de invocações de `push_dp`. O número de notificações entregues ou vistas em produção está [nao verificado]. [nao verificado]

### PWA — `/ponto/ausencias/submeter/`

`app/ponto/urls.py:66`, `app/ponto/views.py:2615-2623`.

| Caso | Pushes atuais | Resultado | [nao verificado]
|---|---:|---|
| Nova ausência, chamado criado | **2** | Serviço e view |
| Reenvio com ausência não rejeitada sobreposta | 0 | Veto anterior à abertura |
| Reenvio de rejeitada, sem chamado anterior, chamado criado | **2** | Mesma ausência reaberta, novo chamado |
| Reenvio de rejeitada, chamado anterior vivo | **1** | View |
| Reenvio de rejeitada, chamado encerrado apto a renascer | **1** | Gate renasce o chamado; view avisa |
| Chamado encerrado cuja reabertura é recusada | **1** | View |
| Abertura retorna `None, False` | **1** | View, sem chamado criado |
| Abertura levanta exceção antes do push | 0 | Resposta de erro | [nao verificado]

Fontes: `app/ponto/views.py:2673-2708`, `app/ponto/turnos.py:2941-2989`, `app/ponto/services/ausencia.py:515-575,1527-1558`, `app/chamados/models.py:998-1024,1105-1126`.

### API do aplicativo — `/api/ausencias/`

`app/api/urls.py:82`, `app/api/views.py:1655-1666`.

| Caso | Pushes atuais | Resultado | [nao verificado]
|---|---:|---|
| Nova ausência, chamado criado | **1** | Serviço |
| Reenvio do mesmo fato vivo | 0 | `ja_recebido`, mesmo ID |
| Reenvio do mesmo fato com anexo faltante | 0 | Anexa na linha existente |
| Reenvio de rejeitada | **0** | Ausência reaberta, retorno antecipado `ja_recebido` |
| Reenvio de rejeitada cujo chamado estava encerrado | **0** | O gate do chamado sequer é consultado |
| Nova ausência, abertura retorna `None, False` | 0 | API responde `ok` |
| Abertura levanta exceção antes do push | 0 | Exceção propaga | [nao verificado]

Fontes: `app/api/views.py:1791-1828`, `app/ponto/services/ausencia.py:515-526,986-990,1192-1216,1527-1558`.

O veto real de sobreposição da API tem aviso ao próprio colaborador, além do HTTP 409. É FCM de recusa, com deduplicação por colaborador/data/motivo/dia. Não integra a contagem de `push_dp`. (`app/api/views.py:1800-1818,1891`, `app/docs/PROMPTS.md:1355`)

### Falha de abertura do chamado

Há distinção entre recusa normal do gate e exceção:

- A recusa de nascimento por desligamento devolve `None, False`. A PWA prossegue para seu push; a API prossegue sem push. Os vetos próprios dos módulos de turno e furo têm outro universo, do qual `ausencia_colab` está fora. (`app/chamados/models.py:1003-1004,1062-1069,1204-1246`, `app/chamados/services/trilha_reabertura.py:8-26`, `app/ponto/services/furos_vetados.py:78-85`)
- A criação da ausência tem seu próprio bloco transacional. Uma exceção posterior na abertura pode deixar a ausência gravada sem atendimento. O reenvio vivo da API retorna `ja_recebido` e o da PWA encontra a sobreposição. (`app/ponto/services/ausencia.py:474-492`, `app/api/views.py:1819-1828`, `app/ponto/views.py:2673-2677,2707-2708`)
- Se a exceção ocorrer dentro do próprio `push_dp` do serviço, houve uma tentativa e o disparo subsequente da PWA fica inacessível. Entrega efetiva [nao verificado]. (`app/ponto/services/ausencia.py:986-990`, `app/ponto/views.py:2696-2708`)

### Demais portas censadas

| Porta | Ato | `push_dp` imediato | Fonte | [nao verificado]
|---|---|---:|---|
| Copiloto, confirmação por usuário com `editar_ausencias` | Lançamento aprovado pela porta comum | 0 | `app/core/views_ia.py:983-1013`, `app/ponto/services/checar_ausencia.py:43-48` |
| Tela administrativa de lançamento | Criação pela porta comum | 0 | `app/ponto/views.py:2479-2485,2547-2557,2580-2608` |
| Resposta de disputa, PWA e API | Materialização de falta ou atestado com chamado de origem | 0 | `app/chamados/views.py:1269-1323`, `app/api/views.py:2540-2596`, `app/chamados/services/disputa_emissao.py:1765-1770`, `app/chamados/services/materializacao.py:1098-1134` |
| Entrega posterior de documento pelo app | Anexa, muda estado e atualiza chamado vivo | 0 | `app/api/views.py:3074-3101`, `app/ponto/services/ausencia.py:1192-1216` |
| Anexo pelo DP | Anexa pela mesma autoridade | 0 | `app/ponto/views.py:2146-2168` |
| Regularização de retorno, web/app/CORE | Pode garantir faltas intermediárias | 0 | `app/ponto/services/regularizacao.py:106-140`, `app/ponto/views.py:3365-3404`, `app/api/views.py:2827-2839`, `app/api/views_core.py:1162-1174` |
| `marcar_abandono_provisorio` | Garante falta | 0 | `app/ponto/management/commands/marcar_abandono_provisorio.py:104-114` |
| `fechar_chamados_ausencia` e `reabrir_chamados_ausencia_aberta` | Reconciliação do passivo | 0 | `app/ponto/management/commands/fechar_chamados_ausencia.py:24-44`, `app/ponto/management/commands/reabrir_chamados_ausencia_aberta.py:28-55` |
| `escalonar_documentos_ausencia` | Cobrança ao colaborador e Pauta ao DP após vencimento | 0 | `app/ponto/services/ausencia.py:1354-1481`, `app/ponto/management/commands/escalonar_documentos_ausencia.py:24-30` |

O consumidor do evento de ausência reconcilia cobranças e fecha chamados de ausências decididas. Ele não abre o atendimento inicial ao DP. (`app/ponto/signals.py:289-323`)

Existem ainda portas adjacentes com push próprio. [nao verificado]

- **Declaração de que não trabalhou.** A view registra a declaração no chamado e envia um push, inclusive quando o serviço responde `ja_declarado`. Título `<nome> informou que nao trabalhou`, corpo da resposta do serviço limitado a 80 caracteres, link `/chamados/fio/<id>/`. Não há dedup do push. O ato grava contexto e nota do chamado. (`app/chamados/views.py:1100-1118`, `app/chamados/services/declaracao_texto.py:190-214`)
- **Abertura manual de solicitação web.** Pode usar o módulo `ausencia_colab` sem criar uma `Ausencia`. Um push ao DP se a área não for supervisão e o chamado nascer. Título `Novo chamado — <nome>`, corpo do assunto limitado a 80 caracteres, link `/chamados/`. A criação não tem dedup por ausência. (`app/chamados/views.py:147-215`, `app/chamados/services/abertura.py:19-88`, `app/chamados/rotulos.py:26-33`, `app/chamados/models.py:1157-1201`)
- **Solicitação genérica do app.** Cria chamado `app_colaborador`. Um push da view se destinado ao DP, com título `Nova solicitação — <nome>`, assunto integral e link `/chamados/local/<id>/painel/`. Recusa do nascimento resulta em zero push. (`app/api/views.py:2090-2120`)
- **SLA posterior.** `alertar_chamados_sla` pode enviar um push por chamado de ausência elegível, com título `⚠️ SLA estourado — <nome>`, corpo identificando chamado e horas sem resposta, link `/chamados/`. Deduplica pela nota de SLA já emitida, aplica corte do passivo e limita a 20 por execução. É um alerta posterior condicionado ao estado do chamado. (`app/chamados/management/commands/alertar_chamados_sla.py:22-53`, `app/chamados/services/sla.py:13-53`, `app/config/crons.py:433`)

## 2. Quando o push da view é o único [nao verificado]

**A retirada incondicional de `app/ponto/views.py:2697-2701` perderia avisos hoje existentes.**

Na PWA, isso ocorre quando o serviço encontra chamado anterior, quando o chamado renasce retornando `criado=False` e quando a abertura retorna `None, False`. O push da view é o único nos três casos. (`app/chamados/models.py:1003-1024`, `app/ponto/services/ausencia.py:986-990`, `app/ponto/views.py:2695-2701`)

A declaração de não trabalho e a solicitação genérica da API também têm o disparo único nas respectivas views. São outros atos, com contratos próprios. (`app/chamados/views.py:1112-1113`, `app/api/views.py:2116-2120`)

Consequentemente, o item 4 da triagem está confirmado para nascimento do chamado. A retirada simples sugerida no anexo x_2 não cobre os demais ramos. (`app/ponto/views.py:2695-2701`, `app/ponto/services/ausencia.py:986-990`)

## 3. Censo fechado dos textos de espera

### Autoridade e leitores

`ESPERA` contém os dois textos curtos que distinguem a próxima ação:

- `aguardando_documento` → `aguardando documento`.
- `aguardando_decisao` → `aguardando decisao do DP`.

A finalidade declarada é o encurtamento da apresentação do estado. (`app/ponto/services/dia_decidido.py:144-149`)

Há **três sítios de leitura direta** encontrados no código de produção:

| Leitor | Uso |
|---|---|
| `app/ponto/services/dia_decidido.py:475-479` | Palavra de um dia com ausência pendente |
| `app/ponto/services/dia_decidido.py:668-674` | Rótulo do lançamento na linha do tempo |
| `app/ponto/services/ausencia.py:953,986-989` | Corpo do push do chamado |

Os principais consumidores transitivos são:

- Espelho e API do espelho, por `aplicar_palavra_do_dia`. (`app/ponto/services/espelho.py:301-334,1388`, `app/api/views.py:1354-1374,1499,1567`)
- PDF do espelho e apresentação da posição rescisória. (`app/relatorios/pdf_espelho.py:641`, `app/folha/services/rescisao.py:98-104`, `app/templates/folha/_rescisao_posicao.html:55`)
- Histórico no drawer da ausência. (`app/ponto/views.py:2016-2037`, `app/templates/ponto/partials/painel_ausencia.html:198,228`)
- Lote de atestados. (`app/ponto/services/atestados_lote.py:53-64,128`, `app/templates/relatorios/atestados_lote.html:79,94`)

Existe também a apresentação longa de `Ausencia.STATUS_CHOICES`, cujos rótulos atuais distinguem corretamente os dois donos da espera. Ela é lida por `get_status_display` e tem contrato explícito nos selos das duas cascas. (`app/ponto/models.py:706-709`, `app/api/views.py:1846`, `app/templates/ponto/espelho.html:206`, `app/templates/ponto/partials/painel_ausencia.html:24,112`, `app/templates/ponto/partials/painel_justificativa.html:43`, `app/templates/ponto/partials/painel_fechamento.html:56`, `app/ponto/tests/test_a4_espelho_ausencia_aberta.py:88-121`)

### Escritores manuais

| Sítio | Texto | Mesma pergunta de `ESPERA`? |
|---|---|---|
| `app/ponto/views.py:2704-2706` | `Falta o documento: envie ate...` ou `aguardando aprovacao do DP` | **Sim**, acrescida de recibo e prazo |
| `app/ponto/views.py:2741-2744` | `o colaborador (falta o anexo)` ou `o DP (o anexo ja esta la)` | **Sim**, acrescida de afirmação sobre anexo |
| `app/chamados/services/materializacao.py:1087-1095` | `Aguarda aprovacao do DP.` | **Sim** |
| `app/templates/ponto/partials/painel_ausencia.html:319-341` | `Aguardando o documento` | **Sim** |
| `app/templates/ponto/ausencias.html:179-182` | `Pendente` | Não. Agrupa estados abertos |
| `app/templates/ponto/partials/painel_ausencia.html:257` | Contagem de aguardando | Não. Resume um conjunto |
| `app/ponto/views.py:2697-2701` | `Nova ausência` e tipo/período | Não. Anuncia o recebimento |
| `app/ponto/services/ausencia.py:1430-1440` | Cobrança de documento com prazo | Não. Instrui uma ação |
| `app/ponto/services/ausencia.py:1465-1479` | Decisão do DP após o vencimento | Não. É uma Pauta que pede providência |
| `app/ponto/services/vigia_ausencia.py:222-232` | Idade e quantidade da fila | Não. Mede o estoque |
| `app/ponto/models.py:589` | Orientação sobre pedido sem comprovante | Não. Descreve a regra de entrada |

### Divergências confirmadas

**Reversão de rejeição.** O estado inicial pode ser `aguardando_decisao` mesmo sem documento, quando o tipo dispensa comprovante. Logo, a frase `o anexo ja esta la` pode afirmar um fato inexistente. (`app/ponto/services/ausencia.py:1099-1105,1543`, `app/ponto/views.py:2741-2744`)

**Materialização.** A frase é gravada na descrição da **Ausencia** vinculada à disputa. A declaração de atestado pode nascer esperando documento, apesar da descrição afirmar espera pela aprovação. A descrição permanece disponível para reapresentação pela API e pelo drawer. (`app/chamados/services/materializacao.py:1064-1095`, `app/chamados/models.py:4676-4679`, `app/api/views.py:1847`, `app/templates/ponto/partials/painel_ausencia.html:56-57,203`)

**Confirmação PWA.** O ramo que informa a dívida documental exige também prazo preenchido. Um registro em `aguardando_documento` sem prazo cai na frase de espera do DP. A existência de ficha produtiva que percorra essa borda está [nao verificado]. (`app/ponto/views.py:2704-2706`)

**Histórico.** O link navega na aba corrente, o formulário integra o painel e a página de histórico volta à lista. A estrutura apontada pelo anexo existe. Perda efetivamente observada em navegador [nao verificado]. (`app/templates/ponto/partials/painel_ausencia.html:148-174,258`, `app/templates/ponto/historico_atestados.html:52`)

leitores: app/ponto/services/dia_decidido.py:479,674; app/ponto/services/ausencia.py:987; app/ponto/services/espelho.py:329-334,1388; app/api/views.py:1373,1499,1567,1846-1847; app/relatorios/pdf_espelho.py:641; app/ponto/views.py:2016-2037; app/ponto/services/atestados_lote.py:53-64; app/templates/ponto/partials/painel_ausencia.html:24,112,198,203,228; app/templates/ponto/espelho.html:206; app/templates/ponto/partials/painel_justificativa.html:43; app/templates/ponto/partials/painel_fechamento.html:56; app/templates/relatorios/atestados_lote.html:79-94.

escritores: app/ponto/services/dia_decidido.py:146-149 (ESPERA); app/ponto/models.py:706-709 (rótulos longos); app/ponto/views.py:2704-2706,2741-2744 (manuais); app/chamados/services/materializacao.py:1094-1095 (manual persistido); app/templates/ponto/partials/painel_ausencia.html:341 (manual); app/templates/ponto/ausencias.html:179-182 (agregado); app/ponto/services/ausencia.py:1430-1440,1465-1479 (cobrança e Pauta).

## 4. Leis herdadas

| Lei | Aplicação nesta obra |
|---|---|
| L-001 | Cura no emissor e na autoridade de origem. `app/docs/LEIS.md:59` |
| L-002 | A mesma pergunta deve consultar a mesma autoridade. `app/docs/LEIS.md:60` |
| L-003 | Medição pela função real. `app/docs/LEIS.md:61` |
| L-007 | Escritor único de estado com trilha. `app/docs/LEIS.md:65` |
| L-070 | Selo com caso que morde a derivação paralela. `app/docs/LEIS.md:99` |
| L-099 | Defeito estrutural separado de problemas de dado. `app/docs/LEIS.md:124` |
| L-110 | Referência do teste conforme a regra. `app/docs/LEIS.md:138` |
| L-117 | Lei existente antes de corte novo. `app/docs/LEIS.md:140` |
| L-123 | Identificar o padrão realizado pela cura. `app/docs/LEIS.md:146` |

**CORTES e registros do aval:**

- `RESPOSTAS-COERENCIA-1.1` determina a recepção da ausência sem comprovante no estado correspondente à dívida documental. (`app/docs/CORTES.md:589`)
- `AUSENCIAS-DRAWER-E-LOTE` define o molde, a linha do tempo e a apresentação pela palavra da autoridade. (`app/docs/CORTES.md:420`)
- `A4-ESPELHO-ESCOPO-2511` limita a cura da frase à distinção dos dois estados, preservando a regra do dia. `A4-FILA-TEXTO-2511` registra uma fonte para o rótulo ESPERA. (`app/docs/PROMPTS.md:2954,2993`)
- A reversão conserva identidade, motivo e trilha. (`app/docs/PROMPTS.md:50`, `app/ponto/services/ausencia.py:1527-1558`)
- O contrato do reenvio vivo exige `ja_recebido`, mesmo ID e possibilidade de completar o anexo. (`app/docs/PROMPTS.md:1355`)
- O dedup vigente distingue chamado vivo e encerrado com premissa restabelecida. (`app/docs/CORTES.md:504`, `app/chamados/models.py:1007-1024`)

**CLAUDE.md.** Origem, testemunha leitora, RED antes da cura, escritor único e medição na fonte regem a intervenção. A entrada exige defeito demonstrado, alcance medido e exame da saída simples. (`CLAUDE.md:11-32,175-178,192-200,233-238`)

Quanto à exportada, a L-113 alterou a L-092, mantendo guardas específicas. Os ajustes de aviso e apresentação devem preservar os contratos de estado, cálculo e tranca pertinentes. (`app/docs/LEIS.md:127,160-161`, `app/docs/PROMPTS.md:3714`)

## 5. Contrato de entrada

| Campo | Contrato |
|---|---|
| Fonte | `Ausencia`, transições auditadas em `LogAuditoria`, atendimento identificado por `contexto_json.ausencia_id` e `dias_da_ausencia`. `app/core/models.py:285-310`, `app/ponto/services/ausencia.py:965-985,1176-1185`, `app/ponto/turnos.py:2922-2938` |
| Unidade funcional | Um ato de submissão, uma ausência e as invocações de `push_dp` que dele decorrem. `app/ponto/views.py:2685-2701`, `app/api/views.py:1791-1828` |
| Unidade de alcance | Colaboradores distintos e pares colaborador/dia distintos, expandindo pelo juiz `dias_da_ausencia`. `app/ponto/turnos.py:2922-2938`, `CLAUDE.md:235-236` |
| Universo | Submissões aceitas pela PWA e API, reaberturas de rejeitadas, reversões e materializações alcançadas pelos textos. `app/ponto/views.py:2615-2706,2730-2744`, `app/api/views.py:1791-1828`, `app/chamados/services/materializacao.py:1064-1095` |
| Exclusões da duplicidade inicial | GET, validações recusadas, lançamento administrativo, cobrança posterior de SLA e escrituras automáticas sem envio inicial. `app/api/views.py:1800-1833`, `app/ponto/views.py:2673-2694`, `app/ponto/services/checar_ausencia.py:43-48`, `app/chamados/management/commands/alertar_chamados_sla.py:22-53` |

### Escala disponível

| Achado | Alcance fornecido |
|---|---|
| Reabertura de rejeitada pela API | Zero reaberturas e zero colaboradores segundo x_2, item 1.1. Conferência produtiva independente [nao verificado] |
| Push duplo PWA | Colaboradores, dias e entregas efetivas [nao verificado] | [nao verificado]
| Reversão com frase errada | Colaboradores e dias [nao verificado] |
| Materialização com espera errada | Colaboradores e dias [nao verificado] |
| Histórico com edição abandonada | Ocorrências e colaboradores [nao verificado] |
| Lacuna do selo | Cinco testes atuais, sem mutação de ESPERA. `app/ponto/tests/test_push_diz_a_espera.py:21-71` |

O BACKLOG registra uma medição anterior de 25 chamados esperando documento em 90 dias, abrangendo 12 pessoas. Aquela medição corresponde à frase do push da obra anterior. O alcance dos pushes duplicados da PWA continua [nao verificado]. (`app/docs/BACKLOG.md:3485`)

**Entrada de obra.** Pelo dado fornecido, o item isolado da API tem alcance zero. Os demais itens 

[truncado em 20000 de 29454 caracteres]

## 20/12 05:58 · sessao 6bbe2368e88a · FOLGA-TRABALHADA-RESOLVE · leitura · origem=Code

RESUMO: achado | proximo: rodar a medida na sombra | onde: app/docs/CORTES.md:744

```python
import datetime as dt
import json
import logging
import signal
import sys
import time

from collections import Counter, defaultdict
from contextlib import redirect_stdout, redirect_stderr
from copy import copy
from decimal import Decimal
from unittest.mock import patch


def medir():
    inicio = time.monotonic()
    limite = inicio + 900
    um = dt.timedelta(days=1)
    ano = 2026
    meses = tuple(range(8, 13))
    caso_id = 502
    caso_dia = dt.date(2026, 10, 10)
    caso_ref = 35892
    saida = sys.stdout
    motivo = 'concluido'

    erros = Counter()
    erros_internos = Counter()
    excecoes_motor = Counter()
    falhas_etapa = Counter()

    universo = defaultdict(lambda: {
        'colabs': set(), 'dias': 0, 'batidas': 0,
    })
    mapeados = set()
    grades_lidas = set()
    dias_com_grade = Counter()
    linhas_a = []
    ids = []
    caso = {
        'colaborador_id': caso_id,
        'referencia_id': caso_ref,
    }
    linha_caso = None

    a_finalizada = False
    a_emitida = False
    b_finalizada = False

    plano_b = []
    alvos_b = defaultdict(list)
    tentadas_b = Counter()
    medidas_b = Counter()
    dias_medidos_b = Counter()
    sem_gravado_b = Counter()
    grade_indeterminada_b = Counter()
    rubricas_ausentes_b = Counter()
    rubricas_b = {}
    trabalhadas_b = {}

    FALHA = object()
    NV = '[nao verificado]'

    class Prazo(BaseException):
        pass

    class JuizIndeterminado(Exception):
        pass

    class HipoteseNaoConsumida(Exception):
        pass

    class FechamentoSemResposta(Exception):
        pass

    class Mudo:
        def write(self, texto):
            return len(texto)

        def flush(self):
            pass

    class Coletor(logging.Handler):
        def emit(self, registro):
            if registro.exc_info and registro.exc_info[0]:
                erros_internos[registro.exc_info[0].__name__] += 1
            elif registro.levelno >= logging.ERROR:
                erros_internos['ErroDeLogSemClasse'] += 1

    def emitir(registro, **campos):
        print(
            json.dumps(
                {'registro': registro, **campos},
                ensure_ascii=False,
                allow_nan=False,
            ),
            file=saida,
            flush=True,
        )

    def parar(*_):
        raise Prazo()

    def contar_erro(exc):
        erros[type(exc).__name__] += 1
        if exc.__cause__ is not None:
            erros[type(exc.__cause__).__name__] += 1

    def ler(etapa, funcao):
        anterior = engolidos()['total']
        logs_antes = sum(erros_internos.values())

        try:
            with transaction.atomic():
                resposta = funcao()
                if (
                    engolidos()['total'] != anterior
                    or sum(erros_internos.values()) != logs_antes
                    or connection.needs_rollback
                ):
                    raise JuizIndeterminado()
            return resposta

        except Exception as exc:
            contar_erro(exc)
            falhas_etapa[etapa] += 1
            return FALHA

        finally:
            delta = engolidos()['total'] - anterior
            registrados = sum(erros_internos.values()) - logs_antes
            if delta > registrados:
                erros_internos['EngolidoSemClasse'] += delta - registrados

    def numero(valor):
        if valor is None:
            return NV
        return int(valor) if isinstance(valor, bool) else valor

    def contagem(rows):
        return {
            'dias': len(rows),
            'colabs': len({r['cid'] for r in rows}),
        }

    estados = (
        'lavrado', 'humano', 'oferecido',
        'entregue', 'fechada', 'trancada', 'protegida',
        'entregue_atual', 'fechada_atual', 'trancada_atual',
        'entregue_historica', 'fechada_historica',
        'trancada_historica', 'vinculo_ausente',
        'empresa_divergente', 'inversao_intocavel',
    )

    def emitir_a():
        for m in meses:
            u = universo[m]
            emitir(
                'A_universo', ano=ano, mes=m,
                colabs=len(u['colabs']),
                dias=u['dias'], batidas=u['batidas'],
                dias_com_grade=dias_com_grade[m],
                dias_sem_grade=u['dias'] - dias_com_grade[m],
            )

            for classe in ('par_em_ordem', 'par_fora_ordem', 'impar'):
                rs = [
                    r for r in linhas_a
                    if r['mes'] == m and r['classe'] == classe
                ]

                placar = {}
                for estado in estados:
                    placar[estado] = contagem([
                        r for r in rs if r.get(estado) is True
                    ])
                    placar[estado + '_indeterminado'] = contagem([
                        r for r in rs if r.get(estado) is None
                    ])

                emitir(
                    'A_folga', ano=ano, mes=m, classe=classe,
                    **contagem(rs),
                    sem_veredito=contagem([
                        r for r in rs if r['lavrado'] is False
                    ]),
                    sem_veredito_humano=contagem([
                        r for r in rs if r['humano'] is False
                    ]),
                    estados=placar,
                )

        universo_total = set().union(
            *(universo[m]['colabs'] for m in meses)
        )
        fora_sem_lavra = [
            r for r in linhas_a
            if r['classe'] == 'par_fora_ordem' and not r['lavrado']
        ]
        fora_sem_humano = [
            r for r in linhas_a
            if r['classe'] == 'par_fora_ordem' and not r['humano']
        ]

        emitir(
            'A_total',
            varredura_finalizada=int(a_finalizada),
            colabs_envelope=len(ids),
            colabs_mapeados=len(mapeados),
            colabs_com_grade=len(grades_lidas),
            colabs_universo=len(universo_total),
            folgas_com_batida=contagem(linhas_a),
            par_fora_sem_veredito=contagem(fora_sem_lavra),
            par_fora_sem_humano=contagem(fora_sem_humano),
        )

        dados_caso = dict(caso)
        if linha_caso is not None:
            dados_caso.update({
                'mes': linha_caso['mes'],
                'batidas': linha_caso['n_batidas'],
                'folga': numero(linha_caso['folga']),
                'par_em_ordem': int(
                    linha_caso['classe'] == 'par_em_ordem'
                ),
                'par_fora_ordem': int(
                    linha_caso['classe'] == 'par_fora_ordem'
                ),
                'impar': int(linha_caso['classe'] == 'impar'),
                **{
                    chave: numero(linha_caso.get(chave))
                    for chave in estados
                },
            })
        else:
            dados_caso['estado_dia'] = NV

        emitir('A_caso', **dados_caso)

    def instante(dia):
        return timezone.make_aware(
            dt.datetime.combine(dia, dt.time.min)
        )

    def competencia(c, dia):
        fim = janela_atual(dia, c.empresa)[1]
        return fim.month, fim.year

    def mapear(cid):
        c = Colaborador.objects.select_related('empresa').get(pk=cid)
        ini = janela_fechamento(8, ano, c.empresa)[0]
        fim = janela_fechamento(12, ano, c.empresa)[1]

        carga = turnos.CargaDaJanela(
            [c], ini, fim, dias_anteriores=1,
        )
        mapa = carga.dia_das_batidas(c, ate=agora)
        historico = carga._batidas_lidas.get(agora, {}).get(cid, [])

        if set(mapa) - {b.pk for b in historico}:
            raise JuizIndeterminado()

        grupos = defaultdict(list)
        for b in historico:
            dia = mapa.get(b.pk)
            if dia is not None:
                mes, a = competencia(c, dia)
                if a == ano and mes in meses:
                    grupos[dia].append(b)

        return c, ini, fim, carga, grupos

    def classificar(c, ini, fim, carga, grupos):
        # Mesma montagem plural da grade, usada pelo calendario.
        marcas = sorted(
            {
                b.pk: b
                for t in carga.turnos(c, ate=agora)
                for b in t.batidas
            }.values(),
            key=lambda b: (b.timestamp, b.pk),
        )
        grade = grade_espelho_janela(
            c, marcas, ini, fim, agora=agora, carga=carga,
        )
        itens_grade = grade['dias']
        if len(itens_grade) != (fim - ini).days + 1:
            raise JuizIndeterminado()

        celulas = CelulaDia.objects.filter(
            colaborador=c, data__range=(ini, fim),
        )
        humanas = datas_com_decisao_humana(celulas)
        lavras = dict(celulas.values_list('data', 'veredito'))

        datas = set(grupos)
        if c.pk == caso_id:
            datas.add(caso_dia)

        resultado = []
        golden = None

        for d in sorted(datas):
            bs = sorted(
                grupos.get(d, []),
                key=lambda b: (b.timestamp, b.pk),
            )
            mes, _ = competencia(c, d)
            tipo_dia = itens_grade[(fim - d).days].get('tipo_dia')
            if not tipo_dia:
                raise JuizIndeterminado()

            alteracoes = {
                b.pk: ('E' if i % 2 == 0 else 'S', b.timestamp)
                for i, b in enumerate(bs)
                if b.tipo != ('E' if i % 2 == 0 else 'S')
            }
            if not bs:
                classe = None
            elif len(bs) % 2:
                classe = 'impar'
            elif alteracoes:
                classe = 'par_fora_ordem'
            else:
                classe = 'par_em_ordem'

            r = {
                'cid': c.pk,
                'dia': d,
                'mes': mes,
                'n_batidas': len(bs),
                'classe': classe,
                'folga': tipo_dia == 'folga',
                'lavrado': bool(lavras.get(d)),
                'humano': d in humanas,
                'instantes': tuple(b.timestamp for b in bs),
                'alteracoes': alteracoes if classe == 'par_fora_ordem'
                else {},
                'inversao_intocavel': (
                    any(
                        b.pk in alteracoes
                        and (
                            b.origem in ORIGENS_INTOCAVEIS
                            or b.aprovada_por_id is not None
                        )
                        for b in bs
                    )
                    if classe in ('par_em_ordem', 'par_fora_ordem')
                    else None
                ),
            }

            if bs and r['folga']:
                resultado.append(r)
            if c.pk == caso_id and d == caso_dia:
                golden = r

        return resultado, golden

    def ofertas(c, rows):
        datas = [r['dia'] for r in rows]
        ini, fim = min(datas), max(datas)
        contexto = contexto_calendario(
            c,
            {
                'modo': 'custom',
                'data_ini': ini.isoformat(),
                'data_fim': fim.isoformat(),
                'mes': str(ini.month),
                'ano': str(ini.year),
            },
            agora=agora,
        )
        # Campo carimbado pelo proprio resolver_dia_oferecido.
        return {
            d['data']: d['resolver_dia_oferecido']
            for d in contexto['dias']
        }

    def algum(valores):
        if True in valores:
            return True
        if None in valores:
            return None
        return False

    memo_entregue = {}

    def entregue(eid, m, a):
        k = eid, m, a
        if k not in memo_entregue:
            memo_entregue[k] = competencia_entregue(eid, m, a)
        return memo_entregue[k]

    def guardas(c, r, memo, memo_vinculo):
        dias = {r['dia']}
        dias.update(timezone.localdate(t) for t in r['instantes'])

        def estado_na_empresa(empresa, d):
            f = janela_atual(d, empresa)[1]
            k = empresa.pk, f.month, f.year

            if k not in memo:
                cc = copy(c)
                cc.empresa = empresa

                # F6 recebe uma data desta competencia.
                # O dia civil e o dia do turno sao consultados.
                ts = timezone.make_aware(
                    dt.datetime.combine(d, dt.time(12))
                )
                memo[k] = (
                    entregue(empresa.pk, f.month, f.year),
                    bool(competencia_fechada(cc, ts, data_turno=d)),
                    bool(dia_da_pergunta_trancado(
                        colaborador=cc, dia=d,
                    )),
                )
            return memo[k]

        atuais = []
        historicas = []
        ausente = False
        divergente = False

        for d in sorted(dias):
            atuais.append(estado_na_empresa(c.empresa, d))

            if d not in memo_vinculo:
                memo_vinculo[d] = vinculo_do_dia_carregado(c.pk, d)

            v = memo_vinculo[d]
            if v is None:
                ausente = True
                historicas.append((None, None, None))
            else:
                empresa_h = v.posto.empresa
                divergente |= empresa_h.pk != c.empresa_id
                historicas.append(estado_na_empresa(empresa_h, d))

        resposta = {
            'vinculo_ausente': ausente,
            'empresa_divergente': divergente,
        }
        for i, nome in enumerate(('entregue', 'fechada', 'trancada')):
            atual = algum([x[i] for x in atuais])
            historica = algum([x[i] for x in historicas])
            resposta[nome + '_atual'] = atual
            resposta[nome + '_historica'] = historica
            resposta[nome] = algum([atual, historica])

        resposta['protegida'] = algum([
            resposta['entregue'],
            resposta['fechada'],
            resposta['trancada'],
        ])
        return resposta

    def verificar_referencia():
        ch = ChamadoColaborador.objects.filter(pk=caso_ref).first()
        if ch is None:
            return {'referencia_chamado_encontrada': 0}
        return {
            'referencia_chamado_encontrada': 1,
            'referencia_chamado_confere': int(
                ch.colaborador_id == caso_id
                and dia_do_fato(ch, fortes=True) == caso_dia
            ),
        }

    def verificar_grade_caso(c):
        bs = list(Batida.objects.filter(
            colaborador=c,
            timestamp__gte=instante(caso_dia),
            timestamp__lt=instante(caso_dia + 2 * um),
        ).order_by('timestamp', 'pk'))

        _, dia = grade_dia(c, bs, caso_dia, agora=agora)
        if not dia.get('tipo_dia'):
            raise JuizIndeterminado()
        return int(dia['tipo_dia'] == 'folga')

    def fase_a():
        nonlocal ids, linha_caso

        # Envelope que contem os cortes possiveis das comps 08..12.
        ini, fim = turnos.janela_com_pad(
            dt.date(ano, 7, 1), dt.date(ano, 12, 31),
        )
        ids = list(
            turnos.batidas_apuraveis(None)
            .filter(
                timestamp__gte=instante(ini),
                timestamp__lt=instante(fim + um),
                timestamp__lte=agora,
            )
            .order_by('colaborador_id')
            .values_list('colaborador_id', flat=True)
            .distinct()
        )

        referencia = ler('A_referencia', verificar_referencia)
        if referencia is not FALHA:
            caso.update(referencia)

        # Prioriza o caso nomeado, inclusive se estiver fora do envelope.
        existe = Colaborador.objects.filter(pk=caso_id).exists()
        caso['colaborador_encontrado'] = int(existe)
        ordem = [cid for cid in ids if cid != caso_id]
        if existe:
            ordem.insert(0, caso_id)

        for cid in ordem:
            leitura = ler('A_mapa', lambda: mapear(cid))
            if leitura is FALHA:
                continue

            c, ini, fim, carga, grupos = leitura
            mapeados.add(cid)

            for d, bs in grupos.items():
                m, _ = competencia(c, d)
                u = universo[m]
                u['colabs'].add(cid)
                u['dias'] += 1
                u['batidas'] += len(bs)

            achados = ler(
                'A_grade',
                lambda: classificar(c, ini, fim, carga, grupos),
            )
            if achados is FALHA:
                continue

            rows, golden = achados
            linhas_a.extend(rows)
            grades_lidas.add(cid)

            for d in grupos:
                m, _ = competencia(c, d)
                dias_com_grade[m] += 1

            consultas = list(rows)
            if golden is not None:
                linha_caso = golden
                if not any(r is golden for r in rows):
                    consultas.append(golden)

                folga_isolada = ler(
                    'A_grade_caso', lambda: verificar_grade_caso(c)
                )
                if folga_isolada is not FALHA:
                    caso['folga_grade_dia'] = folga_isolada

            if not consultas:
                continue

            of = ler('A_oferta', lambda: ofertas(c, consultas))
            if of is not FALHA:
                for r in consultas:
                    r['oferecido'] = of.get(r['dia'])

            memo = {}
            memo_vinculo = {}
            for r in consultas:
                g = ler(
                    'A_guardas',
                    lambda: guardas(c, r, memo, memo_vinculo),
                )
                if g is not FALHA:
                    r.update(g)

    def calcular(cid, m):
        # Observa tambem excecoes na propria funcao que podem
        # terminar nos except internos da montagem da grade.
        def local(frame, evento, arg):
            if evento == 'exception':
                classe = arg[0]
                if not issubclass(
                    classe, (StopIteration, GeneratorExit, Prazo)
                ):
                    excecoes_motor[classe.__name__] += 1
            return local

        def rastrear(frame, evento, arg):
            if (
                evento == 'call'
                and frame.f_code is recalcular_fechamento_mes.__code__
            ):
                frame.f_trace_lines = False
                return local
            return None

        anterior = sys.gettrace()
        try:
            sys.settrace(rastrear)
            resultado = recalcular_fechamento_mes(
                m, ano,
                colaborador_ids=[cid],
                somente_leitura=True,
                lavrar_dias_pagos=False,
                calcular_devido=True,
                retornar_objeto=True,
                propagar_falha=True,
                agora=agora,
            ).get(cid)
        finally:
            sys.settrace(anterior)

        if resultado is None:
            raise FechamentoSemResposta()
        return resultado

    def minutos(valor):
        v = Decimal(str(valor)) * Decimal(60)
        if not v.is_finite():
            raise ValueError('valor financeiro invalido')
        return v

    def vetor(fech, mapa_rubricas):
        valores = defaultdict(Decimal)
        faltantes = Counter()

        for evento, horas in eventos_do_fechamento_da_competencia(fech):
            if not horas:
                continue

            rub = mapa_rubricas.get(evento)
            if rub is None:
                faltantes['RubricaSemMapa'] += 1
                continue
            if rub.tipo != 'horas':
                faltantes['RubricaSemUnidadeHoras'] += 1
                continue

            codigo = rub.codigo_fopag
            if not codigo.isascii() or not codigo.isdigit():
                faltantes['RubricaSemCodigoNumerico'] += 1
                continue

            valores[int(codigo)] += minutos(horas)

[truncado em 20000 de 35609 caracteres]

## 20/12 05:57 · sessao b242c7ea0a3b · - · - · origem=Ronald (tmux)

Leis, contrato e selos conferidos por leitura.

- L-001, L-002, L-003, L-007, L-070, L-110, L-117 e L-123 regem origem, autoridade única, medição real, escrita de estado, RED e padrões. `app/docs/LEIS.md:59-65,99,138-140,146`.
- A deduplicação distingue chamado vivo de encerrado, mas ambos retornam `criado=False`. `app/chamados/models.py:1007-1024`. Quantidade adicional de pushes no renascimento não consta dos cortes localizados [nao verificado].
- Reenvio de ausência viva deve responder `ja_recebido`, mantendo a identidade e anexando pela porta. `app/docs/PROMPTS.md:1355`. Isso precisa sobreviver à cura da reabertura.
- Entrada exige medida de colaboradores/dias pelas funções reais, além da pergunta sobre dependência de juiz em unificação. `CLAUDE.md:233-238`, `app/docs/CORTES.md:854-855`. A escala disponível permanece insuficiente para comprovar entrada.
- L-113 prevalece sobre a L-092 fora da guarda específica da competência 09/2026. `app/docs/LEIS.md:160-161`, `app/docs/PROMPTS.md:3714`.
- Padrões pertinentes são fonte única, juiz único, idempotência pela chave do fato e selo pelo significado. `app/docs/GLOSSARIO.md:11-15,30`.
- Selos pertinentes: `app/ponto/tests/test_push_diz_a_espera.py:21-71`, `app/ponto/tests/test_reverter_rejeicao.py:51-109`, `app/chamados/tests/test_declara_falta.py:37-73`, `app/ponto/tests/test_drawer_ausencia_no_molde.py:117-181`, `app/api/tests/test_bo_atestado_409_mudo.py:47-64`, `app/ponto/tests/test_lost_update_ausencia_c5.py:195-239`.

Nenhuma execução de teste. Resultados dinâmicos [nao verificado]. [nao verificado]

_5483 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
