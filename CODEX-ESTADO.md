# CODEX-ESTADO

> Ultima resposta processada: **16/12/2026 18:53** · publicado em **16/12/2026 18:57** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 16/12 18:53 · sessao 95b403d81e34 · JUSTIFICATIVA-ADMIN-FORA-DA-PORTA · leitura · origem=Code

RESUMO: achado 0 | proximo: rastrear a PK das 22h no mapa do dia e na fonte das sobras | onde: app/ponto/services/espelho.py:479

**Classe (d), não sei.** Os três FAILs mostram a linha de 08/09 com `[]` no bloco de marcas vivas. A coleta de rescisão pega as marcas cruas, mas copia `orfa` do espelho pela PK. Avulso e lote usam diretamente `dia['batidas']`. O anexo não traz a PK na coleta, a lista de sobras ou o valor de `orfa` antes do filtro. O ponto que fez a entrada sumir nas três origens fica [nao verificado]. `app/ponto/tests/test_retratada_um_jeito.py:104`, `app/ponto/tests/test_retratada_um_jeito.py:238`, `app/relatorios/pdf_espelho.py:258`, `app/relatorios/pdf_espelho.py:569`

### 1. Relógio no caminho do teste [nao verificado]

| Ponto | O que muda de 14 para 16/12 e efeito na entrada |
|---|---|
| **`setUpTestData` e carimbos automáticos.** A classe está decorada com `freeze_time`. A cópia também registra que o decorador da versão usada envolve `setUpClass`. Na fixture, `Colaborador.criado_em`, `Colaborador.atualizado_em` e `MotivoRetratacao.criado_em` são automáticos. A `Batida` tem `criado_em` automático, mas o `timestamp` é construído com a data explícita e só a saída recebe `retratada_em=timezone.now()`. | Sob o congelamento, a data real não muda esses valores. Mesmo que `criado_em` variasse, a seleção usa `timestamp` e `retratada_em IS NULL`. Um escape por `default=timezone.now` no `User` da fixture fica [nao verificado]. `app/ponto/tests/test_retratada_um_jeito.py:35`, `app/ponto/tests/test_retratada_um_jeito.py:38`, `app/ponto/tests/test_retratada_um_jeito.py:48`, `app/colaboradores/tests/test_ui_painel_mostra_o_app_orm.py:58`, `app/colaboradores/models.py:380`, `app/ponto/models.py:653`, `app/ponto/models.py:83`, `app/ponto/turnos.py:3024` |
| **Criação do vínculo.** O signal do núcleo chama `timezone.localdate()` sem argumento. A invalidação do previsto carimba `timezone.now()`. Os signals de regeneração por mudança de vigência e de âncora retornam quando o vínculo acaba de ser criado. | Se o signal do núcleo visse dezembro, seu intervalo passaria de **12–15/12** para **14–17/12**. Ele só recompõe `TurnoMaterializado` e roda antes de a fixture inserir a entrada. O outro relógio carimba fechamentos já existentes com previsto. Nenhum dos dois alimenta `orfa` nesse caminho. `app/ponto/tests/test_retratada_um_jeito.py:220`, `app/ponto/signals.py:75`, `app/ponto/nucleo.py:40`, `app/ponto/services/fechamento.py:1954`, `app/escala/signals.py:55`, `app/escala/signals.py:112`, `app/ponto/services/espelho.py:516` |
| **Apuração.** O construtor do motor chama `intervalo_cadastrado(tipo_escala)` sem passar o dia. O leitor consulta `date.today()` para escolher as pausas do dia da semana. | É uma leitura implícita alcançável dentro da classe congelada. Mesmo se lesse a segunda-feira 14/12 e a quarta-feira 16/12, o template da fixture não declara pausas nem horários por dia. O leitor chega ao mesmo valor. A classificação de órfã vem das sobras da ata ou da grade. `app/ponto/motor_calculo_v2.py:934`, `app/ponto/juiz_batida.py:167`, `app/ponto/tests/test_retratada_um_jeito.py:218`, `app/escala/services/leitor_celula.py:314` |
| **Coleta, grade e PDF.** `_pdf` e `_espelho` passam `HOJE=11/09` e `agora` congelado. O mensal deriva `hoje` do `agora` recebido. O calendário também recebe `agora`; a presença recebe `fim 23:59`. A grade recebe `ref=fim`, o que evita os defaults de `localdate()` dos builders legados. | O PDF das três origens mantém **08–09/09**. Mesmo com `hoje` em qualquer um dos dias de dezembro, `min(09/09, hoje − 1 dia)` ainda daria **09/09**. O teste chama a coleta e `_build_story` diretamente, com emissão fixa. `app/ponto/tests/test_retratada_um_jeito.py:28`, `app/ponto/tests/test_retratada_um_jeito.py:62`, `app/ponto/tests/test_retratada_um_jeito.py:81`, `app/ponto/tests/test_retratada_um_jeito.py:105`, `app/relatorios/pdf_espelho.py:186`, `app/relatorios/pdf_espelho.py:323`, `app/relatorios/cartao_pela_celula.py:37`, `app/ponto/services/espelho.py:1284`, `app/escala/utils.py:732`, `app/escala/utils.py:1070`, `app/escala/utils.py:2499` |

### 2. Conta das datas e ponto da falha

- De **08/09** a **14/12** são **97 dias**. Até **16/12** são **99 dias**. Uma janela inclusiva de 98 dias começaria em **07/09** e depois em **09/09**, cruzando a entrada. Uma janela inclusiva de 99 dias ainda incluiria **08/09** no dia 16. Três meses de **08/09** venceriam em **08/12**, antes das duas execuções. O recorte aplicado às batidas usa as datas pedidas com um dia de margem de cada lado. Retenção de 98 ou 99 dias ou de três meses nesse recorte [nao verificado]. `app/ponto/tests/test_retratada_um_jeito.py:28`, `app/ponto/services/espelho.py:1068`, `app/ponto/janelas.py:12`, `app/ponto/turnos.py:3024`
- A janela viva de chamados, com corte 21, iria de **20/10 a 20/12** nas duas datas. A guarda de competência fechada consulta os estados gravados `aprovado` e `exportado`. O prazo de sete dias do calendário só controla a opção de desfazer uma retratação humana com trilha. Esses pontos não explicam a mudança no bloco vivo. `app/chamados/juizes.py:654`, `app/ponto/janelas.py:22`, `app/ponto/janelas.py:87`, `app/ponto/services/retratar_humano.py:67`, `app/colaboradores/services/calendario.py:371`
- O ponto comum comprovado é anterior ao desenho. `montar_dias` posiciona a PK pelo mapa histórico e marca `orfa=True` quando encontra uma sobra vinculada a ela. A fonte da sobra é a ata, se ela tem foto de sobras, ou a grade viva. O verde de `e43496573` consta no relato. A equivalência das árvores foi dada no enunciado e ficou [nao verificado] nesta cópia sem metadados Git. A diferença entre os recibos, por si só, não identifica um relógio que escapou. `app/ponto/services/espelho.py:479`, `app/ponto/services/espelho.py:709`, `app/ponto/services/espelho.py:774`, `app/escala/services/leitor_celula.py:314`, `app/docs/RELATO.md:5727`

### 3. Cura na origem

Se a PK faltar antes da classificação, o ponto de investigação é a projeção de `dia_das_batidas`. Se a PK chegar como órfã, é preciso identificar quem produziu a sobra de 08/09, a ata gravada ou o alinhamento da grade. Essa é a origem a corrigir em cada caso. Se a sobra indevida for confirmada em produção, a entrada sai dos glifos de marca viva do PDF e é exibida em cinza com asterisco. A ocorrência em produção e a classificação como defeito só do teste ficam [nao verificado]. `app/ponto/turnos.py:3036`, `app/ponto/services/espelho.py:479`, `app/escala/services/leitor_celula.py:314`, `app/escala/utils.py:1860`, `app/relatorios/pdf_espelho.py:573`

## 16/12 18:52 · sessao 051386322411 · COBPARC-FUROS-LEITOR-PARCIAL · verificador · origem=Code

RESUMO: bloqueia 2 | fila 5 | proximo: corrigir o recorte do intermitente com parcial e entregar o commit | onde: app/folha/causas.py:46

**BLOQUEIA**

1. **O intermitente trabalhado volta a virar folga se receber parcial no mesmo dia.** Na jornada 02h–08h com órfã às 09h, acrescentei uma parcial 10h–11h e mantive a outra parcial furada. Reproduzi em memória pela marcação, lavra e leitura. A ata preserva as batidas, a órfã e 360 minutos, mas passa a `ausencia`. Com `trabalha=False`, o juiz tira esse dia de P e a guarda de (viii) trata a órfã como de folga. Sai `indeterminado`, P=1/F=1/O=1. Com `trabalha=True` e os mesmos fatos, sai `falta_real`, P=2/F=1/O=1. O RED da c10 cobre o intermitente com rótulo `trabalho`. Execução integrada da variante [nao verificado]. `app/escala/utils.py:1342–1378` · `app/ponto/services/cartorio.py:773–806` · `app/chamados/juizes.py:520–522` · `app/folha/causas.py:46–47,147–167` · `app/folha/tests/test_causas.py:786–804`
2. **Entrega declarada sem commit.** O brief c10 pede commit com `LEI-AKITA`. O relato declara que deixou o diff sem commit. Estado Git da cópia [nao verificado]. `x_brief_c10.md:31` · `x_relatorio_c10.md:9` [nao verificado]

**Conferência**

- A tabela (i)–(ix) está na ordem. Sem parcial elegível, causa, contagens e evidência coincidem com a base por inspeção. `sem_celula` chega sem a chave e entra em A por curto-circuito. `fora_vinculo` é filtrado e todo dia com célula leva o insumo. Se uma grade defeituosa causar `KeyError`, o fechamento segue e grava `causa_espelho=None`. `app/folha/causas.py:32–112,127–169` · `x_diff_obra.txt:45` · `app/escala/services/leitor_celula.py:517–559` · `app/ponto/services/fechamento.py:1323–1332,1413`
- Lista e lote exibem causa e evidência. O Retrato usa a causa para tipar os já retidos e conserva `dias_trocados` no mapa do legado. Os dois contadores do JSON entram no hash. Nos leitores localizados, a evidência é texto de exibição. Minutos, valores, retenção e TXT seguem entradas próprias. `app/templates/ponto/_fech_linha.html:29–32` · `app/templates/ponto/_fech_lote.html:8` · `app/folha/retrato_folha.py:279,423–427,1171–1174` · `app/ponto/portas/regen_exportada.py:37–38,56–74` · `app/ponto/services/fechamento.py:1292–1331` · `app/folha/export.py:838–855,1448–1454`
- O anexo registra 212 verdes e 20 mutantes mortos. As falhas registradas correspondem às regras mutadas. Reproduzi em memória a morte do mutante c10. O `n1_G1` também dá erro por chave ausente. (ix) só é atingida no subcaso que reintroduz `dias_trocados`. (v) é testada por troca de precedência. O diff entregue conserva as expectativas antigas. Suíte integral e recuperação dos 23 dias [nao verificado]. `x_red.txt:1–95` · `x_mutantes.txt:1` · `x_diff_obra.txt:45` · `app/folha/causas.py:158–169`

**FILA**

1. Exportada, JSON e hash com trilha, conforme fila anterior. `x_2_laudo_c9.md:16` · `app/ponto/portas/regen_exportada.py:289–311`
2. Órfã sem ata ou na borda da demissão continua visível no espelho e pode faltar em O. `app/escala/services/leitor_celula.py:60–64,316–329,517–525` · `app/ponto/services/espelho.py:508,856`
3. Ata antiga sem `minutos_realizados`. Produtor histórico [nao verificado]. `app/ponto/services/cartorio.py:773–775`
4. O juiz ainda responde “sem trabalho” para `trabalha=False` com trabalho lavrado. A c10 contorna o caso de rótulo `trabalho` e corrige os comentários de precedência. `app/chamados/juizes.py:520–522` · `app/folha/causas.py:6–7,106–107,147–148`
5. O comentário do leitor promete as mesmas chaves nas duas formas da ata, embora `pendente` seja condicional. `app/escala/services/leitor_celula.py:203–215,229–232`

## 16/12 18:50 · sessao 3aae8e9d7bae · PAR-PELO-TURNO · construtor · origem=Code

RESUMO: verde | proximo: Code e opus verificador conferirem suite, RED e mutantes | onde: app/ponto/tests/test_contract_no_batida_date.py:466

O pareador reaproveita o dia civil que `_ivm_de` já calcula. Com `teto_do_dia_sinaliza` ativo, essa leitura completa o mapa antes das consultas à véspera e preserva os marcos enviados pelo chamador. A derivação extra saiu. [app/ponto/turnos.py:1275](/home/ronald/wt-codex-par-pelo-turno-181207/app/ponto/turnos.py:1275)

Os dois registros obsoletos de `apurar_por_fatia` deram lugar a um registro J de `_batidas_com_dia`, que alimenta a seleção da fatia e a geometria. O contrato ficou com zero sítios sem registro e zero entradas obsoletas. [app/ponto/tests/test_contract_no_batida_date.py:374](/home/ronald/wt-codex-par-pelo-turno-181207/app/ponto/tests/test_contract_no_batida_date.py:374) · [app/ponto/services/fechamento.py:363](/home/ronald/wt-codex-par-pelo-turno-181207/app/ponto/services/fechamento.py:363)

| Medida em memória | Antes | Depois |
|---|---:|---:|
| Contrato de batidas | 10/11 | 11/11 |
| Testes da catraca | 43/43 | 43/43 | [nao verificado]
| Pares / ocorrências de pareadores | 9 / 9 | 9 / 9 |
| Pares / ocorrências de derivação | 55 / 108 | 55 / 108 |
| `DIVIDA_DIA_DA_BATIDA` | 48 | 48 |

[Contrato](/home/ronald/wt-codex-par-pelo-turno-181207/app/ponto/tests/test_contract_no_batida_date.py:466) · [Catraca](/home/ronald/wt-codex-par-pelo-turno-181207/app/core/tests/test_medida_turno_do_par.py:537) · [Ocorrências](/home/ronald/wt-codex-par-pelo-turno-181207/app/core/tests/test_medida_turno_do_par.py:553) · [Dívida](/home/ronald/wt-codex-par-pelo-turno-181207/app/ponto/tests/test_contract_no_batida_date.py:445)

**Mutantes em memória.** Restaurar o bloco da base que chamava `data_local(b.timestamp)` para preencher o mapa tornou o contrato vermelho pelo sítio sem registro em `parear_turnos`. Substituir `data_local(b.timestamp)` por `None` em `_batidas_com_dia` também tornou o contrato vermelho, dessa vez pelo registro J obsoleto. [Asserção](/home/ronald/wt-codex-par-pelo-turno-181207/app/ponto/tests/test_contract_no_batida_date.py:471) · [Sítio de fechamento](/home/ronald/wt-codex-par-pelo-turno-181207/app/ponto/services/fechamento.py:222)

O pareador também coincidiu com a base em 3.000 lotes sintéticos, com dependências substituídas em memória. Django `SimpleTestCase`, banco e produção [nao verificado]. [app/ponto/turnos.py:1231](/home/ronald/wt-codex-par-pelo-turno-181207/app/ponto/turnos.py:1231)

## 16/12 18:48 · sessao 445d3bed4db0 · API-RETIDOS-ROTULO · construtor · origem=Code

RESUMO: achado | bloqueia 1 | proximo: Code verificar o mutante sobrevivente | onde: app/chamados/tests/test_e4b_c4_orm_protocolo.py:362

Acrescentei `pergunta_id=None` à instância `PERGUNTAR` do dublê, conforme o contrato da tarefa. Foi a única alteração. Antes dela, reproduzi os dois `KeyError`. Depois, os 13 testes do arquivo passaram em memória, sem banco. [Dublê:115](/home/ronald/wt-codex-api-retidos-rotulo-052958/app/chamados/tests/test_e4b_c4_orm_protocolo.py:115) · [Contrato:46](/home/ronald/wt-codex-api-retidos-rotulo-052958/app/chamados/services/tarefa_do_dia.py:46) · [Leitura da chave:98](/home/ronald/wt-codex-api-retidos-rotulo-052958/app/chamados/management/commands/backfill_fio_morto_e4b.py:98) [nao verificado]

- `entrega_sem_leitor` ignora a variável do mutante e `entrega_enxerto_inerte` mantém a fonte original. Ambos fizeram o teste do leitor falhar na asserção que exige `AssertionError`. [Mutantes:353](/home/ronald/wt-codex-api-retidos-rotulo-052958/app/chamados/tests/test_e4b_c4_orm_protocolo.py:353) · [Asserção:181](/home/ronald/wt-codex-api-retidos-rotulo-052958/app/chamados/tests/test_e4b_c4_orm_protocolo.py:181) [nao verificado]
- `ato_ignora_entrega` e `entrega_cerca_equivalente` forçam `False` na revalidação de entrega. Em memória, ambos chegaram à asserção de saída: ela esperava `bang:exportada` e recebeu `bang:dia_toca_competencia_guardada:11/2026`. Essa guarda interrompeu o fluxo antes do ato. [Enxerto:33](/home/ronald/wt-codex-api-retidos-rotulo-052958/app/chamados/tests/e4b_c4_verificar.py:33) · [Guarda:529](/home/ronald/wt-codex-api-retidos-rotulo-052958/app/chamados/management/commands/backfill_fio_morto_e4b.py:529) · [Asserção:259](/home/ronald/wt-codex-api-retidos-rotulo-052958/app/chamados/tests/test_e4_backfill.py:259)
- `entrega_sem_assertion_ato` substitui por `pass` a asserção que verifica as chamadas a `_executar_dia`. O mutante sobreviveu com `rc=0`. [Mutante:362](/home/ronald/wt-codex-api-retidos-rotulo-052958/app/chamados/tests/test_e4b_c4_orm_protocolo.py:362) · [Asserção removida:255](/home/ronald/wt-codex-api-retidos-rotulo-052958/app/chamados/tests/test_e4_backfill.py:255)

Suite ORM com banco e certificação pelo Code e pelo Opus [nao verificado]. [nao verificado]

## 16/12 18:48 · sessao d308d974b6b1 · ACORDA-NA-PORTA-USO · leitura · origem=Code

RESUMO: achado 0 | proximo: recuperar o rc bruto dos selos | onde: bin/suite_impacto_host.sh:17

**`recorte_j19` — vermelho herdado da base `c0cb56e61`.**

- `auto-C5-sem-rastro` passou. Com a regra c18 e a linha `FALHA` de `julga_b3` removida, o executor devia contar o mutante como morto em `c_achado_solta`, passo 2. `auto-C5-sem-rastro-c19` também passou. Com o rastreamento dentro do processo, o executor devia recusar essa mesma morte. O anexo mostra as duas mensagens de sucesso e chega a `auto-C5-sem-passo`. O primeiro caso seguinte no código é `C6-gravacao`. Qual caso falhou ou estava em execução quando a saída parou fica [nao verificado]. `x_1_volta_j19.log:115` · [test_b3_solta_sozinho.sh:2192](/home/ronald/wt-codex-acorda-na-porta-uso-181501/bin/tests/test_b3_solta_sozinho.sh:2192) · [test_b3_solta_sozinho.sh:2204](/home/ronald/wt-codex-acorda-na-porta-uso-181501/bin/tests/test_b3_solta_sozinho.sh:2204) · [test_b3_solta_sozinho.sh:2225](/home/ronald/wt-codex-acorda-na-porta-uso-181501/bin/tests/test_b3_solta_sozinho.sh:2225) [nao verificado]
- Git confirma que selo, `disjuntor.py`, `hook_stop_fila1.py`, `orcamento_contexto.py`, fixture e executor de host são idênticos entre a cópia e `c0cb56e61`. A cópia em massa de `bin/*.py` inclui o `acorda.py` alterado, cujo delta está em `_enxertos_red`. As duas autoprovas executam a varredura e o merge de `disjuntor.py`. A versão serial do selo foi restaurada em `c107848e8`. Na main `f14150f0b`, o selo tem outro blob, sem a correção e a sonda do nome temporário. A execução de VP, com o blob B3 da main, chegou ao selo de Codex, posterior na bateria. Repetir o vermelho de j19 na main fica [nao verificado]. `x_2_volta_vp.log:5` · [test_b3_solta_sozinho.sh:137](/home/ronald/wt-codex-acorda-na-porta-uso-181501/bin/tests/test_b3_solta_sozinho.sh:137) · [test_b3_solta_sozinho.sh:1846](/home/ronald/wt-codex-acorda-na-porta-uso-181501/bin/tests/test_b3_solta_sozinho.sh:1846) · [test_b3_solta_sozinho.sh:1892](/home/ronald/wt-codex-acorda-na-porta-uso-181501/bin/tests/test_b3_solta_sozinho.sh:1892) · [acorda.py:798](/home/ronald/wt-codex-acorda-na-porta-uso-181501/bin/acorda.py:798) · [suite_impacto_host.sh:7](/home/ronald/wt-codex-acorda-na-porta-uso-181501/bin/suite_impacto_host.sh:7)

**`recorte_vp` — vermelho herdado da base, a própria main `f14150f0b`.**

- A tupla vem de `c_enc_positivo`. O caso espera `e_p/r.rc`, o lançador do RED, o SHA do commit recém-criado e a cadeia `mutantes → inteira`. O anexo mostra os caminhos e a ordem esperados, imprime o SHA e não traz a mensagem que a asserção emitiria se a comparação falhasse. A saída termina antes do balanço final do selo. Qual caso falhou ou estava em execução fica [nao verificado]. `x_2_volta_vp.log:5` · `x_2_volta_vp.log:7` · [test_codex_pergunta.sh:1198](/home/ronald/wt-codex-acorda-na-porta-uso-181502/bin/tests/test_codex_pergunta.sh:1198) · [test_codex_pergunta.sh:1541](/home/ronald/wt-codex-acorda-na-porta-uso-181502/bin/tests/test_codex_pergunta.sh:1541)
- Git confirma selo, `codex_pergunta.sh`, `acorda.py`, auxiliares lidos pelo selo e executor de host idênticos entre a cópia e `f14150f0b`. O blob do selo vem de `9fde1a7fa`. VP muda a chamada da bateria e a propagação do retorno da volta. Com a bateria acionada na main, a mesma saída não zero também seria vermelha. O resultado de uma execução separada na main e o primeiro commit em que o selo efetivamente falhou ficam [nao verificado]. [test_codex_pergunta.sh:80](/home/ronald/wt-codex-acorda-na-porta-uso-181502/bin/tests/test_codex_pergunta.sh:80) · [test_codex_pergunta.sh:861](/home/ronald/wt-codex-acorda-na-porta-uso-181502/bin/tests/test_codex_pergunta.sh:861) · [test_codex_pergunta.sh:1199](/home/ronald/wt-codex-acorda-na-porta-uso-181502/bin/tests/test_codex_pergunta.sh:1199) · [suite_impacto.py:300](/home/ronald/wt-codex-acorda-na-porta-uso-181502/bin/suite_impacto.py:300)

O ponto comum é o executor de host. O teto de 300 s vem de `b0062d69c`. A bateria imprime o mesmo `vermelho` para timeout e para saída não zero do selo, descartando o rc bruto. Os dois anexos são compatíveis com timeout, mas a causa exata e o primeiro commit em que ocorreu ficam [nao verificado]. Nenhum dos dois vermelhos demonstra uma regressão da cópia. [suite_impacto_host.sh:7](/home/ronald/wt-codex-acorda-na-porta-uso-181502/bin/suite_impacto_host.sh:7) · [suite_impacto_host.sh:17](/home/ronald/wt-codex-acorda-na-porta-uso-181502/bin/suite_impacto_host.sh:17)

## 16/12 18:48 · sessao 4cd0a84204a1 · JUSTIFICATIVA-ADMIN-FORA-DA-PORTA · leitura · origem=Code

RESUMO: achado 0 | proximo: rastrear na main a entrada das 22:00 na linha de 08/09 | onde: app/relatorios/pdf_espelho.py:573

**1. Os três FAILs.** O anexo mostra o mesmo assert em cada subteste, `self.assertEqual(self._linha_pdf(dados)[0], [('E', '22:00')])`. A lista contém as marcações vivas da linha de 08/09. `app/ponto/tests/test_retratada_um_jeito.py:104`, `app/ponto/tests/test_retratada_um_jeito.py:238`

| Origem | Visto | Esperado | Fonte |
|---|---|---|---|
| `avulso` | `[]` | `[('E', '22:00')]` | `app/ponto/tests/test_retratada_um_jeito.py:238` |
| `lote` | `[]` | `[('E', '22:00')]` | `app/ponto/tests/test_retratada_um_jeito.py:238` |
| `rescisao` | `[]` | `[('E', '22:00')]` | `app/ponto/tests/test_retratada_um_jeito.py:238` |

Avulso e lote leem `dia['batidas']` do espelho. Rescisão usa as marcações cruas e exclui as retratadas. Nos três, o PDF só inclui no bloco de marcações vivas as batidas sem `orfa`. O anexo confirma que a entrada esperada ficou fora desse bloco. Se ela faltou na lista de origem ou foi classificada como órfã, [nao verificado]. O assert da saída retratada às 02:00 vem depois do que caiu. `app/relatorios/pdf_espelho.py:258`, `app/relatorios/pdf_espelho.py:569`, `app/ponto/tests/test_retratada_um_jeito.py:239`

**2. Main `f14150f0b`.** O `git diff f14150f0b a5ccdc0f2 -- …` ficou vazio nos arquivos do teste e do caminho de coleta, apuração e desenho do PDF. O teste e o código que ele exercita são idênticos na main. `app/ponto/tests/test_retratada_um_jeito.py:69`, `app/relatorios/pdf_espelho.py:176`, `app/ponto/services/espelho.py:1246`

O assert entrou em `f6bcfd98d`. O `git log -3 --first-parent` desse caminho mostra `687fb44bc` (merge definitivo), `204417699` (reversão) e `e6bba4d0d` (primeiro merge). O teste usa datas fixas e congela o relógio em `2026-09-11 15:00:00Z`. O RELATO registra uma inteira verde em `15cde9d0a` e o anexo registra a falha atual. O primeiro commit vermelho e a causa última da diferença entre as execuções, seja fixture, regressão de código ou relógio fora do congelamento, ficam [nao verificado]. `app/ponto/tests/test_retratada_um_jeito.py:28`, `app/ponto/tests/test_retratada_um_jeito.py:35`, `app/ponto/tests/test_retratada_um_jeito.py:238`, `app/docs/RELATO.md:5532`

**3. Cura na c1.** Zero falhas atribuídas à obra. O diff da c1 cobre o admin da Justificativa e seus selos. O ponto de investigação na main é a lista que chega ao filtro de órfãs no PDF. `app/ponto/admin.py:19`, `app/core/admin.py:92`, `app/core/tests/test_admin_so_leitura.py:75`, `app/ponto/tests/test_selo_aprovacao_encerra_origem.py:128`, `app/relatorios/pdf_espelho.py:573`

## 16/12 18:46 · sessao 968e75f9daff · API-RETIDOS-ROTULO · leitura · origem=Code

RESUMO: vermelho | bloqueia 0 | proximo: completar o dublê de tarefa com `pergunta_id=None` | onde: app/chamados/tests/test_e4b_c4_orm_protocolo.py:114

- **`test_RED_entrega_cerca_equivalente_nao_encobre_ato` — (c) fixture.** A chamada `_provar_entrega(None)` chega ao planejamento do backfill e lança `KeyError: 'pergunta_id'`. O item lido é `{'razao': 'batida_ausente', 'acoes': [{'de': 'sistema', 'acao': 'perguntar'}]}`. A chave `pergunta_id` está ausente. [Teste:186](/home/ronald/wt-codex-api-retidos-rotulo-052958/app/chamados/tests/test_e4b_c4_orm_protocolo.py:186) · [Dublê:114](/home/ronald/wt-codex-api-retidos-rotulo-052958/app/chamados/tests/test_e4b_c4_orm_protocolo.py:114) · [Planejamento:452](/home/ronald/wt-codex-api-retidos-rotulo-052958/app/chamados/management/commands/backfill_fio_morto_e4b.py:452) · [Exceção:98](/home/ronald/wt-codex-api-retidos-rotulo-052958/app/chamados/management/commands/backfill_fio_morto_e4b.py:98) [nao verificado]
- **`test_RED_entrega_leitor_aplica_enxerto_e_morde_na_assertion_do_ORM` — (c) fixture.** O mesmo item causa o mesmo `KeyError: 'pergunta_id'` em `ato_do_dia:98`, já na chamada inicial `_provar_entrega(None)`, antes da chamada com `ato_ignora_entrega`. [Teste:180](/home/ronald/wt-codex-api-retidos-rotulo-052958/app/chamados/tests/test_e4b_c4_orm_protocolo.py:180) · [Dublê:114](/home/ronald/wt-codex-api-retidos-rotulo-052958/app/chamados/tests/test_e4b_c4_orm_protocolo.py:114) · [Exceção:98](/home/ronald/wt-codex-api-retidos-rotulo-052958/app/chamados/management/commands/backfill_fio_morto_e4b.py:98) [nao verificado]

Antes da c3, o filtro por `rota == 'porta_app'` descartava esse item, pois o dublê omite `rota`. A c3 lê `i['pergunta_id']` no filtro de pertencimento mesmo com `pendentes_app` vazio. Isso expôs a fixture incompleta. O contrato da tarefa já inclui `pergunta_id`, com `None` para a instância sem pergunta. [Dublê:114](/home/ronald/wt-codex-api-retidos-rotulo-052958/app/chamados/tests/test_e4b_c4_orm_protocolo.py:114) · [Filtro da c3:92](/home/ronald/wt-codex-api-retidos-rotulo-052958/app/chamados/management/commands/backfill_fio_morto_e4b.py:92) · [Contrato:46](/home/ronald/wt-codex-api-retidos-rotulo-052958/app/chamados/services/tarefa_do_dia.py:46) · [Valor inicial:304](/home/ronald/wt-codex-api-retidos-rotulo-052958/app/chamados/services/tarefa_do_dia.py:304)

A correção comum fica em `_provar_entrega`, no dublê montado por `preparar`. Acrescentar `pergunta_id=None` à instância `PERGUNTAR` preserva o cenário sem credor e as asserções de entrega. Resultado após a correção [nao verificado]. [Dublê:109](/home/ronald/wt-codex-api-retidos-rotulo-052958/app/chamados/tests/test_e4b_c4_orm_protocolo.py:109) · [Asserções:255](/home/ronald/wt-codex-api-retidos-rotulo-052958/app/chamados/tests/test_e4_backfill.py:255)

## 16/12 18:45 · sessao b4140b8d69a6 · PAR-PELO-TURNO · construtor · origem=Code

RESUMO: vermelho | bloqueia 1 | proximo: Code revisar o registro por sítio | onde: app/ponto/tests/test_contract_no_batida_date.py:472

Atualizei `REGISTRO` e `CONTAGENS_REGISTRADAS` no único arquivo da entrega. O censo real mediu a troca de `apurar_por_fatia` B1 **2 → 0** por `_batidas_com_dia` B1 **0 → 1**. As ocorrências de derivação caíram de **109 → 108**. O total de pares de derivação ficou em **55 → 55**, e `DIVIDA_DIA_DA_BATIDA` em **48 → 48**. [Registro](/home/ronald/wt-codex-par-pelo-turno-181207/app/core/tests/test_medida_turno_do_par.py:248) · [Contagens](/home/ronald/wt-codex-par-pelo-turno-181207/app/core/tests/test_medida_turno_do_par.py:314) · [Dívida](/home/ronald/wt-codex-par-pelo-turno-181207/app/ponto/tests/test_contract_no_batida_date.py:446)

**RED-CERTO.** As duas asserções de registro falharam na base e passaram após a atualização. O mutante em memória substituiu `data_local(b.timestamp)` por `None` em `_batidas_com_dia`. As duas asserções voltaram a falhar, uma por medir **54** pares e a outra pela ausência da ocorrência registrada. [Mutante](/home/ronald/wt-codex-par-pelo-turno-181207/app/ponto/services/fechamento.py:222) · [Identidade](/home/ronald/wt-codex-par-pelo-turno-181207/app/core/tests/test_medida_turno_do_par.py:547) · [Ocorrências](/home/ronald/wt-codex-par-pelo-turno-181207/app/core/tests/test_medida_turno_do_par.py:569)

**Execução em memória.** Os **43 testes da catraca passaram**. No contrato de batidas, **10 passaram e 1 falhou**, com o mesmo RED na base e na cópia editada. O contrato aponta chamadas sem registro em `_batidas_com_dia` e `parear_turnos`, além de duas entradas obsoletas de `apurar_por_fatia`. Usei a substituição por `unittest.TestCase` documentada no arquivo. Execução com Django `SimpleTestCase` e testes com banco [nao verificado]. [Rito em memória](/home/ronald/wt-codex-par-pelo-turno-181207/app/core/tests/test_medida_turno_do_par.py:49) · [Asserção do contrato](/home/ronald/wt-codex-par-pelo-turno-181207/app/ponto/tests/test_contract_no_batida_date.py:472) · [Entradas obsoletas](/home/ronald/wt-codex-par-pelo-turno-181207/app/ponto/tests/test_contract_no_batida_date.py:374) · [Chamada em `parear_turnos`](/home/ronald/wt-codex-par-pelo-turno-181207/app/ponto/turnos.py:1262) [nao verificado]

## 16/12 18:40 · sessao 2736335fba0d · PAR-PELO-TURNO · construtor · origem=Code

RESUMO: vermelho | bloqueia 1 | proximo: Code revisar os registros congelados da catraca | onde: app/core/tests/test_medida_turno_do_par.py:547

A alteração ficou em `fechamento.py`. A geometria inicial e as batidas extras usam `_batidas_com_dia`. A carga de células e feriados usa os dias devolvidos para a primeira e a última marca, com um dia de margem em cada ponta. [fechamento.py:219](/home/ronald/wt-codex-par-pelo-turno-181207/app/ponto/services/fechamento.py:219) · [fechamento.py:230](/home/ronald/wt-codex-par-pelo-turno-181207/app/ponto/services/fechamento.py:230) · [fechamento.py:363](/home/ronald/wt-codex-par-pelo-turno-181207/app/ponto/services/fechamento.py:363)

Na sonda sem banco da fatia de **12/11**, a base e a cura carregaram as mesmas células de **09 a 16/11** e os mesmos feriados da fixture, em **09, 11, 12, 14 e 16/11**. O juiz recebeu a janela de **10 a 15/11** e a fatia reteve as mesmas seis batidas de **11 a 13/11**. O recorte coincide com o anexo `x_1`; a execução direta da v6_15 fica [nao verificado]. [fechamento.py:240](/home/ronald/wt-codex-par-pelo-turno-181207/app/ponto/services/fechamento.py:240) · [janelas.py:61](/home/ronald/wt-codex-par-pelo-turno-181207/app/ponto/janelas.py:61)

O **RED-CERTO** falhou na base e passou na cura em memória. O mutante que restaurou `map(data_local, instantes)` nas extras ignorou o dia devolvido pela autoridade e carregou **09–11/11** quando o teste exigia **08–10/11**. O mutante que restaurou a conversão direta no lote separado da geometria também morreu, pois gravou no cache o dia do timestamp. Na sonda esparsa, usar os extremos da consulta fez a carga pedir também **08/11**. [fechamento.py:237](/home/ronald/wt-codex-par-pelo-turno-181207/app/ponto/services/fechamento.py:237) · [fechamento.py:364](/home/ronald/wt-codex-par-pelo-turno-181207/app/ponto/services/fechamento.py:364) [nao verificado]

A catraca mediu **55 → 55** derivações. Quatro das seis verificações selecionadas passaram em memória. As duas de registro exato ficaram vermelhas porque a projeção passou de `apurar_por_fatia` para `_batidas_com_dia`. O registro `DIVIDA_DIA_DA_BATIDA` continua com **48 entradas**. Testes com banco e suíte completa [nao verificado]. [test_medida_turno_do_par.py:135](/home/ronald/wt-codex-par-pelo-turno-181207/app/core/tests/test_medida_turno_do_par.py:135) · [test_medida_turno_do_par.py:547](/home/ronald/wt-codex-par-pelo-turno-181207/app/core/tests/test_medida_turno_do_par.py:547) · [test_medida_turno_do_par.py:569](/home/ronald/wt-codex-par-pelo-turno-181207/app/core/tests/test_medida_turno_do_par.py:569) · [test_contract_no_batida_date.py:446](/home/ronald/wt-codex-par-pelo-turno-181207/app/ponto/tests/test_contract_no_batida_date.py:446) [nao verificado]

## 16/12 18:20 · sessao 895ca96a35ab · PAR-PELO-TURNO · construtor · origem=Code

RESUMO: verde | bloqueia 0 | proximo: Code rodar O85, aprovação individual e mypy | onde: app/ponto/services/fechamento.py:219

- **O85.** A fixture agora congela 12/11 às 20h em São Paulo, 23h UTC do mesmo dia. A base dava 13/11 em UTC. Os dois testes com banco ficam [nao verificado]. `app/ponto/tests/test_par_pelo_turno_v6_volta15.py:113–148`
- **TXT sem banco.** O recorte passou a buscar o import antes do `with` e executa a classificação e a conferência dentro do trecho transacional. Os dois testes passaram. Em memória, retirar `abertos_gravados` derrubou o teste do carimbo, e suprimir a recusa da HE derrubou o teste que exige zero chamadas a `count()`. `app/folha/views.py:136,209–261` · `app/ponto/tests/test_razao_sobra_c6_txt_sem_banco.py:54–81`
- **Razão da sobra.** O dublê compartilhado recebeu `marcas_da_borda_he=()`. Os quatro testes afetados passaram, com `_hoje` extraído da fonte para rodar o C11 sem Django. Retirar o campo do dublê reproduziu os quatro `AttributeError`. `app/ponto/tests/test_razao_sobra_fechamento.py:115–118` · `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:552` · `app/chamados/veredito_lavrado.py:95–104`
- **Aprovação individual.** O mock intercala a entrega uma vez, na classificação do fechamento lido. As chamadas seguintes seguem a função real. O ensaio do callback em memória reproduziu a recursão da base e confirmou uma única intercalação na cópia. O teste com banco fica [nao verificado]. `app/ponto/tests/test_par_pelo_turno_v6_volta6.py:306–360` · `app/ponto/views.py:1528–1530`
- **Catraca.** A contagem caiu de **57 para 55**. As três verificações da catraca e os três MORDE passaram em memória. Na comparação com a base, a fatia de **12/11** reteve as mesmas seis batidas de **11 a 13/11**. As cargas esparsas devolveram as mesmas células de **09 a 16/11** e a janela ampliada do juiz foi **10 a 15/11** nas duas versões. O ensaio detectou os mutantes que usam os extremos da consulta para carregar células ou limitam o juiz a `ini/fim`. `app/ponto/services/fechamento.py:219–259,462–470` · `app/core/tests/test_medida_turno_do_par.py:511,537,567,644,787,926`
- **Mypy.** A única alteração no motor foi anotar `pares_admitidos` na própria linha. O executável está ausente no ambiente local, então o resultado do mypy fica [nao verificado]. `app/ponto/motor_calculo_v2.py:2892` · `app/core/tests/test_contract_mypy.py:19–26`

## 16/12 18:11 · sessao 2b4c63e7f58d · PAR-PELO-TURNO · leitura · origem=Code

RESUMO: vermelho | bloqueia 0 | proximo: corrigir os dublês, revisar os dois B1 da borda e obter o diagnóstico completo do mypy | onde: app/ponto/tests/test_par_pelo_turno_v6_volta15.py:117, app/ponto/services/fechamento.py:231, app/core/tests/test_contract_mypy.py:23

## Candidata e vizinhos

### O85 — dois testes de classe (c), relógio da fixture [nao verificado]

Ambos caem em `assertEqual(DIA, self.vinculo.data_fim)`. O esperado era **12/11/2026** e o gravado foi **13/11/2026**. A fixture congela `12/11 às 22h −03`, que corresponde a `13/11 às 01h UTC`. A view passa `datetime.date.today()` ao serviço, que persiste a data recebida. Fixar o relógio do teste num horário que caia em 12/11 nos dois fusos permite chegar aos asserts de O85. O ajuste fica na fixture, fora do motor. `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:31` · `app/ponto/tests/test_par_pelo_turno_v6_volta15.py:113–124` · `app/escala/views.py:283` · `app/colaboradores/services/vinculo.py:842`

| Teste | Resultado que o erro impediu de medir | [nao verificado]
|---|---|
| `test_o85_recebe_as_marcas_do_par_herdado_que_foi_creditado` | No 12×36 encerrado no feriado de 12/11, com `20h–00h` e `05h–09h`, o vão de 5 h permite a herança. O teste espera **480 min** no mensal, **480/0 min** nas diárias de 12 e 13/11 e os quatro IDs nas marcas julgadas. Valores efetivos [nao verificado]. `app/ponto/tests/test_par_pelo_turno_v6_volta15.py:113–115,127–143` · `app/ponto/motor_calculo_v2.py:2937–2943` · `app/ponto/services/fechamento.py:608–613` |
| `test_controle_o85_conserva_quatro_horas_sem_vinculo` | Com `20h–00h` e `08h–12h`, o vão de 8 h deixa o segundo par no dia sem vínculo. O teste espera **480 min** no mensal e **240/240 min** nas diárias de 12 e 13/11. Valores efetivos [nao verificado]. `app/ponto/tests/test_par_pelo_turno_v6_volta15.py:113–115,127–148` · `app/ponto/motor_calculo_v2.py:2906–2908` · `app/ponto/services/fechamento.py:1254–1258,1279–1308` |

### TXT sem banco — dois testes de classe (c), recorte AST [nao verificado]

Os dois recebem `StopIteration` em `_executar_ato`. O teste procura um `ImportFrom` de `ponto.services.fechamento` **dentro** do `with` transacional. Na cópia, esse import está antes do `with`. O recorte termina antes de executar a classificação ou a conferência. `app/ponto/tests/test_razao_sobra_c6_txt_sem_banco.py:51–65` · `app/folha/views.py:136,209–216`

- `test_RED_carimbo_txt_le_turnos_gravados_em_ambos_os_sentidos` esperava travas `{1: (), 2: ('turno_aberto',), 3: ()}`, todos com status `entra` e uma consulta de carimbo com `[1]`. Valores efetivos [nao verificado]. `app/ponto/tests/test_razao_sobra_c6_txt_sem_banco.py:68–73`
- `test_RED_conferencia_he_bloqueia_antes_de_contar_o_carimbo` esperava a resposta sentinela da recusa e zero chamadas a `count()`. A cópia põe a recusa antes de `_apv.count()`. A execução desse trecho pelo teste [nao verificado]. `app/ponto/tests/test_razao_sobra_c6_txt_sem_banco.py:75–78` · `app/folha/views.py:250–261`

### Razão da sobra — quatro testes de classe (c), dublê incompleto [nao verificado]

O `SimpleNamespace` que dubla `apurar_por_fatia` omite `marcas_da_borda_he`. O contrato real de `_Apuracao` fornece `()` por padrão, e o fechamento lê o campo diretamente. O valor visto pelos quatro testes foi `AttributeError` antes da gravação. O ajuste é completar o dublê compartilhado. `app/ponto/tests/test_razao_sobra_fechamento.py:115–127` · `app/ponto/services/fechamento.py:105,1189`

| Teste | Esperado que ficou sem avaliação | [nao verificado]
|---|---|
| `test_exportada_sem_guarda_avisa_com_turnos_antes_e_depois` | Gravar `0` e emitir um aviso ao DP para `1:2026-11` com `pago 1 -> devido 0`. `app/ponto/tests/test_razao_sobra_fechamento.py:140–146` |
| `test_exportada_sem_guarda_com_mensal_igual_nao_avisa` | Gravar `0` sobre `0` e manter a lista de avisos vazia. `app/ponto/tests/test_razao_sobra_fechamento.py:153–154` |
| `test_grava_so_o_turno_que_a_sobra_nao_cobre` | Gravar `1` turno aberto. `app/ponto/tests/test_razao_sobra_fechamento.py:176–180` |
| `test_RED_batida_sem_foto_veta_o_mesmo_turno_ao_gravar_e_exibir` | Obter `(0, 0, 0, False)` para gravado, tela, PDF e calendário. O escritor levanta o erro antes do assert da tupla. `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:552–556` |

### Aprovação individual — classe (c), mock reentrante

`test_aprovacao_individual_preserva_mensal_e_diaria_depois_da_entrega` recebe `RecursionError`. A view chama a classificação com `fechamentos=[_lido]`. O `side_effect` intercepta a chamada, recalcula e dispara `regerar_txt_dominio --aplicar`. No ramo elegível, o comando chama o mesmo mock com `fechamentos=gravados`, o que dispara o comando de novo. O ponto do ajuste é limitar a intercalação à classificação da aprovação. O assert esperava `ok=True`, HE50 de **4 h no mensal e 2 h em cada diária**, status aprovado pelo autor e `[400]` na rubrica `0150` do TXT. Valores finais [nao verificado]. `app/ponto/views.py:1528–1530` · `app/ponto/tests/test_par_pelo_turno_v6_volta6.py:319–339,344–355` · `app/folha/management/commands/regerar_txt_dominio.py:117–118,150–155`

### Catraca — duas falhas da medição real e três falhas no cenário de mutação

O registro congela **55** derivações. Na cópia, `_contexto_da_fatia_he.carregar` e `_contexto_da_fatia_he.julgar` têm duas chamadas `data_local(...timestamp)` cada, fora do registro congelado. Elas delimitam a carga e a janela entregue ao juiz. O detector B1 conta essas chamadas pela forma da expressão. A medição sustenta a alteração no inventário. Um dia de jornada ou valor financeiro errado por causa dessas chamadas fica [nao verificado]. A catraca exige revisar a alta na origem. `app/core/tests/test_medida_turno_do_par.py:135,314–316,499–505` · `app/ponto/services/fechamento.py:224–239,248–256` · `app/core/medida_turno_do_par.py:217–226,425–428`

| Teste | Classe e causa | [nao verificado]
|---|---|
| `test_CATRACA_linhas_reais_congeladas_exigem_registro_no_mesmo_commit` | **(d)**. `assertEqual` esperava o dicionário congelado e recebeu outro. A diferença visível inclui `_contexto_da_fatia_he.carregar/B1: 2`, ausente no registro. Diff integral do anexo [nao verificado]. `app/core/tests/test_medida_turno_do_par.py:314–316,553–569` · `app/ponto/services/fechamento.py:231–232` |
| `test_CATRACA_numeros_exatos_e_registro_no_mesmo_commit` | **(d)**. `assertLessEqual` recebeu **57** contra limite **55**, com `derivacoes_de_dia SUBIU`. O contrato estrutural falhou. Erro de cálculo pela regra [nao verificado]. `app/core/tests/test_medida_turno_do_par.py:135,499–505,537–549` |
| `test_MORDE_candidato_amplo_novo_e_publicado_sem_travar_a_catraca` | **(c)**. O mutante usa a cópia real como base. A catraca trava em **57 ≤ 55** antes de conferir `civil` em B2 e `adaptador` em A2. Esperava passar a catraca e encontrar os dois candidatos. `app/core/tests/test_medida_turno_do_par.py:502,514–535,787–793` |
| `test_MORDE_chamada_morta_no_juiz_exige_registro_da_composicao` | **(c)**. A mesma base trava em **57 ≤ 55**. Esperava passar a catraca numérica, encontrar `novo` na composição do juiz e obter a exceção de composição com `MESMO commit`. `app/core/tests/test_medida_turno_do_par.py:502,523–535,644–651` |
| `test_MORDE_numero_curado_pede_registro_no_mesmo_commit` | **(c)**. O subteste reduz **57 para 56**. A comparação com **55** ainda dá `SUBIU`, e `assertRaisesRegex` esperava `MESMO commit`, a mensagem de uma baixa. Com a base registrada, a redução simulada seria **55 para 54**. `app/core/tests/test_medida_turno_do_par.py:135,499–505,926–932` |

### Mypy — classe (d), diagnóstico truncado

`test_mypy_zero` viu **código de saída 1** e esperava **0**. As cinco linhas visíveis em `turnos.py` são notas `annotation-unchecked`. O assert imprime apenas os sufixos de stdout e stderr, e o trace colado termina nas notas. O diagnóstico que causou o retorno 1, seu arquivo de origem e a atribuição à volta 15 ficam [nao verificado]. `app/core/tests/test_contract_mypy.py:19–26` · `app/ponto/turnos.py:1694,1711–1712,1817–1818`

## RED histórico de v6.14c em x_4

Para os 17 nomes do RED histórico, x_4 traz a lista de falhas. O assert que efetivamente caiu, a exceção e o valor visto naquele hash ficam **[nao verificado]**. A classe histórica é **(d)**. Estes são os esperados localizáveis na cópia lida. `app/ponto/tests/test_par_pelo_turno_v6_volta15.py:62,91,136,145,150,199,220,243` · `app/ponto/tests/test_par_pelo_turno_v6_volta15_portas.py:136,158,173,180,199,242,256,272,282`

| Teste | Esperado na cópia | [nao verificado]
|---|---|
| `test_quatro_pares_pertencem_a_novembro_antes_do_recorte` | Quatro pares no dia do corte, **5.100 min em novembro e 0 em dezembro**. `app/ponto/tests/test_par_pelo_turno_v6_volta15.py:62–78` |
| `test_borda_sem_fecho_preserva_lavras_e_abre_uma_discussao_ao_dp` | Zero colaboradores processados nos dois POSTs, **4 h** no mensal e na diária, uma discussão de borda ao DP. `app/ponto/tests/test_par_pelo_turno_v6_volta15.py:91–111` |
| `test_o85_recebe_as_marcas_do_par_herdado_que_foi_creditado` e `test_controle_o85_conserva_quatro_horas_sem_vinculo` | Vigência até 12/11, diárias de **480/0** e **240/240 min**, respectivamente. `app/ponto/tests/test_par_pelo_turno_v6_volta15.py:124,127–148` |
| `test_sim_da_gestao_preserva_o_marco_do_c9_com_saida_desativada` | **1.020 min** trabalhados, ponta pendente de **360 min** e, após o sim, HE50/HE100 de **120/240 min**, com base de **660 min**. `app/ponto/tests/test_par_pelo_turno_v6_volta15.py:150–173` |
| `test_vazio_na_madrugada_nao_prorroga_o_noturno` | Noturno de relógio **90/0 min** por par, **102,86 min** legais na diária e **1,71 h** no mensal. `app/ponto/tests/test_par_pelo_turno_v6_volta15.py:192–202` |
| `test_pausa_curta_preserva_o_desconto_financeiro_da_jornada_ate_seis_horas` | **300 min** trabalhados, **60/0 min** de HE50/HE100 e **0 min** de desconto. `app/ponto/tests/test_par_pelo_turno_v6_volta15.py:209–222` |
| `test_post_reapura_a_foto_quando_a_gestao_relavra_antes_da_escrita` | HE100 do mensal e da diária passa de **8/8 h a 0/0 h** e termina em **0/0 h**. `app/ponto/tests/test_par_pelo_turno_v6_volta15.py:243–263` |
| `test_regerador_recusa_matricula_que_so_entra_na_apuracao_ate_relavra` e `test_post_recusa_matricula_que_so_entra_no_gravado_ate_relavra` | Recusa por `divergem`, sem emissão enquanto as matrículas divergirem. `app/ponto/tests/test_par_pelo_turno_v6_volta15_portas.py:126–129,136–163` |
| `test_post_recusa_sem_foto_quando_rubrica_gravada_esta_fora_do_catalogo` e `test_regerador_recusa_sem_foto_quando_rubrica_gravada_esta_fora_do_catalogo` | Recusa com `1 colaborador(es) sem resposta`, sem emissão. `app/ponto/tests/test_par_pelo_turno_v6_volta15_portas.py:173–187` |
| `test_retry_recupera_novo_do_regerador_que_a_tela_ja_substituiu` | POST com valor **100**, `OSError` simulado na publicação e retry `IDENTICO` recuperando o `NOVO` de valor **50**. `app/ponto/tests/test_par_pelo_turno_v6_volta15_portas.py:199–220` |
| `test_post_avisa_dp_uma_vez_mesmo_recusando_o_txt` e `test_aplicar_avisa_dp_uma_vez_mesmo_recusando_o_txt` | Recusa por falta de resposta, um aviso ao DP mesmo com retry e lavras preservadas. `app/ponto/tests/test_par_pelo_turno_v6_volta15_portas.py:232–270` |
| `test_aviso_da_pessoa_isenta_sobrevive_a_recusa_no_registro` e `test_aviso_da_pessoa_isenta_sobrevive_ao_layout_recusado_no_aplicar` | Aviso ao DP sobrevive à `Recusa final do registro` no POST e ao `CommandError` de `rubrica inválida` no `--aplicar`. `app/ponto/tests/test_par_pelo_turno_v6_volta15_portas.py:272–292` |

Nenhuma falha da candidata ou dos vizinhos demonstrou classe **(a)** ou justificou corrigir esperado financeiro por classe **(b)**. Os ajustes identificados ficam nos testes, fora dos pontos de intervenção do motor. Usei a tabela 2 reproduzida em x_6. O arquivo indicado em `logs/PAR-PELO-TURNO/lei_v6_9a/x_04_gabarito_e_tabela_2.md:41–63` e os resultados após os ajustes ficam [nao verificado]. `app/ponto/tests/test_par_pelo_turno_v6_volta15.py:124` · `app/ponto/tests/test_razao_sobra_fechamento.py:115–118` · `app/ponto/tests/test_razao_sobra_c6_txt_sem_banco.py:53–59` · `app/ponto/tests/test_par_pelo_turno_v6_volta6.py:319–339`

## 16/12 18:09 · sessao 65480c5f4210 · ACORDA-NA-PORTA-USO · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: repetir a volta em cópia limpa | onde: bin/tests/test_volta_intermediaria_rc.sh:10

A volta deve ser descartada pelo rito (`rc 3`). Usei `TMPDIR` dentro de `bin/` e o selo criou arquivos temporários `.log` e `.bak` ignorados pelo Git. O `trap` removeu esses arquivos ao encerrar. `.gitignore:10,35` `bin/tests/test_volta_intermediaria_rc.sh:10–11,29–30,48`

O diff de `x_2` ficou aplicado aos quatro arquivos, sem trechos omitidos por dependência de ACORDA, colheita ou trilha. `bin/volta_intermediaria.sh:15–101` `bin/suite.sh:269–277,362,849` `bin/suite_impacto.py:296–306` `bin/tests/test_volta_intermediaria_rc.sh:24–128`

- **RED na base:** a referência inexistente devolveu `1`, deixou o log sem `VOLTA_INFRA` e chamou a suíte simulada. Com a cura, devolveu `71`, gravou `VOLTA_INFRA` e pulou a suíte. `bin/volta_intermediaria.sh:49–69,87–100` `bin/tests/test_volta_intermediaria_rc.sh:24–36`
- **Mutante:** acrescentei `ruff_rc == 71` à condição de vermelho em uma cópia do script. A asserção falhou porque a volta devolveu `1` e gravou `VOLTA_VERMELHA`, mesmo com a suíte pulada. `bin/tests/test_volta_intermediaria_rc.sh:71–82`

O selo local passou com consultas Git em leitura e preparação da fixture simulada. A suíte real, a certificação do Code e do Opus e o efeito em produção ficam [nao verificado]. `bin/tests/test_volta_intermediaria_rc.sh:13–22,94–128`

O commit com `LEI-AKITA` ficou pendente pela proibição explícita de `git commit` no brief. [nao verificado] [nao verificado]

## 16/12 18:09 · sessao 1c104f1c45c8 · API-RETIDOS-ROTULO · construtor · origem=Code

RESUMO: verde | proximo: certificação pelo Code e pelo Opus | onde: app/api/views_mensageria.py:229

- **API.** Frota, foto da empresa e consulta ao vivo voltaram a publicar a rescisão em `bloqueios`. Ela continua em `modulo_proprio`, fora da contagem de `retidos`. `app/api/views_mensageria.py:229`, `:280`, `:292`
- **Backfill.** A rota do dia só indica quando consultar o app. A exclusão exige que a própria pergunta esteja entre as pendentes e tenha a ação `Responder`. No teste misto, A sai e B continua candidata à reabertura. `app/chamados/management/commands/backfill_fio_morto_e4b.py:91` `app/chamados/tests/test_backfill_ato_do_dia_rotulos.py:83`

**RED-CERTO.** Os dois testes novos falharam por asserção na base `15604d825` e passaram com a correção. Os mutantes em memória reproduziram as mesmas falhas:

- Restaurar o filtro `FORA_DA_CONTA` em `bloqueios` da frota derrubou `nao_sao_pendencia_rescisao` de `1` para `0`. O teste chamou `prontidao_da_folha` real com dublês de cache e cliente HTTP. `app/api/tests/test_prontidao_folha_rotulos.py:90` `mensageria/nucleo/ferramentas.py:1289`
- Substituir a condição por pergunta pela rota `porta_app` do dia fez a lista de candidatas voltar de `[31]` para `[]`. `app/chamados/tests/test_backfill_ato_do_dia_rotulos.py:83`

Passaram **16 testes dos dois arquivos com dublês** e **52 testes do E4B sem banco**. Integração via Django e suíte completa [nao verificado]. `app/api/tests/test_prontidao_folha_rotulos.py:18` `app/chamados/tests/test_backfill_ato_do_dia_rotulos.py:24` `app/chamados/tests/test_e4b_classe_e_memoria.py:1`

**Commit pendente.** A regra da volta veda `git commit`. Linha preparada conforme `CLAUDE.md:59`: [nao verificado]

```text
LEI-AKITA: origem=classificar_export e C19, testemunha=prontidao_da_folha e consulta_do_app, RED=ressalva de rescisao e oferta por pergunta, quem-mais-le=mensageria/eval/tarefa_do_dia, juizes novos=0, padrao=Single Source of Truth
```

## 16/12 18:08 · sessao 72e0cbdbebb2 · ACORDA-NA-PORTA-USO · construtor · origem=Code

RESUMO: verde | proximo: Code conferir suite, RED e mutante | onde: bin/acorda.py:803

A validação exige o primeiro pai da candidata. Em A → B → candidata, declarar A devolve `71` com motivo explícito antes do diff e da montagem. Declarar B chega à montagem e à medição no selo. `bin/acorda.py:802–805` `bin/tests/test_acorda_cadeia_v2.sh:291–324`

- **RED na base:** A retornou `0` em vez de `71`. B passou como controle. `bin/tests/test_acorda_cadeia_v2.sh:296–316`
- **Com a cura:** 12 testes passaram no selo local. `bin/tests/test_acorda_cadeia_v2.sh:327`
- **Mutante em memória:** removi a comparação com `sha^` e sua recusa, voltando a aceitar qualquer ancestral. O teste caiu pelo mesmo `0 != 71`. `bin/acorda.py:802–804` `bin/tests/test_acorda_cadeia_v2.sh:316`

As alterações ficaram na cópia, conforme a regra «nunca git commit» do brief. Commit, suite ampla, execução da prova na pista e certificação pelo Code e pelo Opus [nao verificado]. [nao verificado]

`LEI-AKITA: origem=bin/acorda.py:802, testemunha=bin/codex_pergunta.sh:649–651, RED=bin/tests/test_acorda_cadeia_v2.sh:291, quem-mais-le=bin/acorda.py:212 e :798 e bin/codex_pergunta.sh:649, juizes novos=0, padrao=n/a (instrumento)`

## 16/12 18:07 · sessao 42c641152ae8 · COBPARC-FUROS-LEITOR-PARCIAL · construtor · origem=Code

RESUMO: achado 1 | proximo: Code rodar o RED e os casos da c9 pela porta | onde: app/folha/tests/test_causas.py:771

A guarda de (viii) só conta a órfã como de folga quando o juiz diz “sem trabalho” e o leitor devolve `tipo_dia` diferente de `trabalho`. Os comentários agora registram que (i) precede o veredito da régua. [folha/causas.py:6](/home/ronald/wt-codex-cobparc-furos-leitor-parcial-050342/app/folha/causas.py:6) · [folha/causas.py:147](/home/ronald/wt-codex-cobparc-furos-leitor-parcial-050342/app/folha/causas.py:147)

**RED em memória.** Com `trabalha=False` e o dia lido como `trabalho`, a base retornou `indeterminado` com `P=2, F=1, O=1`. A correção retornou `falta_real`. O mutante que remove `tipo_dia != 'trabalho'` voltou a falhar na mesma asserção. A rodada corrigida teve 37 verificações em memória, incluindo os resultados esperados da c9. A execução integrada do novo teste e dos REDs da c9 está [nao verificado]. [folha/tests/test_causas.py:601](/home/ronald/wt-codex-cobparc-furos-leitor-parcial-050342/app/folha/tests/test_causas.py:601) · [folha/tests/test_causas.py:746](/home/ronald/wt-codex-cobparc-furos-leitor-parcial-050342/app/folha/tests/test_causas.py:746) · [folha/tests/test_causas.py:804](/home/ronald/wt-codex-cobparc-furos-leitor-parcial-050342/app/folha/tests/test_causas.py:804) [nao verificado]

**Fila do juiz.** `dia_sem_trabalho` responde “sem trabalho” por `trabalha=False` mesmo com `trabalho` lavrado e batidas casadas. O teste cobre a célula gerada com `False` e a mesma célula após `editar_dia` gravar `True`. [chamados/juizes.py:522](/home/ronald/wt-codex-cobparc-furos-leitor-parcial-050342/app/chamados/juizes.py:522) · [escala/services/leitor_celula.py:549](/home/ronald/wt-codex-cobparc-furos-leitor-parcial-050342/app/escala/services/leitor_celula.py:549) · [folha/tests/test_causas.py:791](/home/ronald/wt-codex-cobparc-furos-leitor-parcial-050342/app/folha/tests/test_causas.py:791) [nao verificado]

O diff ficou na cópia, sem commit, conforme a proibição expressa nas regras da volta. [nao verificado]

## 16/12 18:05 · sessao 8b0b6cde943d · - · - · origem=Ronald (tmux)

OK

## 14/12 06:01 -- HISTORICO (mais de 24 h) · sessao f6c98c540383 · COBPARC-FUROS-LEITOR-PARCIAL · verificador · origem=Code

RESUMO: bloqueia 1 | fila 4 | proximo: corrigir a guarda de (viii) e testar intermitente convocado com orfa | onde: app/folha/causas.py:147

**BLOQUEIA**

- **A c9 trata trabalho intermitente como folga.** O gerador grava `trabalha=False` no intermitente, mas a grade pode lavrar `trabalho` com batidas casadas e uma órfã. Reproduzi em memória uma jornada de 02h a 08h com sobra às 09h, junto de uma parcial elegível furada. O espelho mostra a jornada e a sobra. Com `P=2, F=1, O=1`, a c8 devolve `falta_real` pela linha (viii) e a c9 troca para `indeterminado`, porque o juiz toma o `False` por dia sem trabalho. Execução integrada em banco [nao verificado]. `app/escala/models.py:944–951` · `app/ponto/portas/celula.py:1038–1044` · `app/escala/tests/test_dia_batida_c1.py:79–155,249–255` · `app/ponto/services/espelho.py:687–701,856` · `app/chamados/juizes.py:507–522` · `app/folha/causas.py:147–168`

**Conferência**

- As linhas (i)–(ix) estão na ordem do brief. `P` vazio é inalcançável no misto. Os dois casos originais do c8 têm RED pela porta na c9, inclusive as duas saídas de (i). Sem parcial elegível, causa, contagens e evidência coincidem com a base por inspeção. `app/folha/causas.py:32–112,118–168` · `app/folha/tests/test_causas.py:601–640,746–769` · `x_diff_obra.txt:45` · `x_red.txt:1–3,57–68`
- Dia com célula leva a chave mesmo com ata vazia. `sem_celula` entra em A por curto-circuito e sai sem órfã. `fora_vinculo` é filtrado. Se uma grade defeituosa provocar `KeyError`, o fechamento continua e grava `causa_espelho=None`. `app/escala/services/leitor_celula.py:517–559` · `app/folha/causas.py:39,127–147` · `app/ponto/services/fechamento.py:1323–1332,1413`
- Lista e lote exibem causa e evidência. O Retrato lê a causa dos já retidos por furo e mantém `dias_trocados` no mapa para o legado. Os contadores do JSON entram no hash. Leitor individual ou dependência de frase [nao verificado]. Minutos, valores, retenção e TXT seguem entradas próprias. `app/ponto/services/fechamento_lista.py:126` · `app/templates/ponto/_fech_linha.html:29–32` · `app/templates/ponto/_fech_lote.html:8` · `app/folha/retrato_folha.py:279,423–427,1171–1174` · `app/ponto/portas/regen_exportada.py:56–74` · `app/ponto/services/fechamento.py:1292–1331` · `app/folha/export.py:838–855,1093–1098`
- O anexo registra 211 verdes e 19 mutantes mortos. Os cinco da c9 atingem as regras declaradas. O `n1_G1` também falha pela ausência da chave `pendente`. (ix) só é atingida indiretamente pelo retorno de `dias_trocados`. A c9 renomeia dois testes antigos e preserva as expectativas. Reexecução integral e recuperação dos 23 dias em produção [nao verificado]. `x_red.txt:1–90` · `x_mutantes.txt:1` · `x_diff_c9.txt:42` [nao verificado]

**FILA**

1. Exportada, JSON e hash, conforme fila já registrada. `x_2_laudo_c8.md:19` · `app/ponto/portas/regen_exportada.py:56–90`
2. Órfã sem ata visível no espelho e ausente do mensal. Na borda da demissão, reproduzi em memória a perda de `O` até com ata, pois o leitor corta o dia com órfã, zero realizado e nenhuma lâmpada acesa. `app/escala/services/leitor_celula.py:58–64,316–329,517–525` · `app/ponto/services/espelho.py:479,508,856`
3. Ata antiga sem `minutos_realizados`. Produtor histórico [nao verificado]. `app/ponto/services/cartorio.py:773–775`
4. Os resíduos do laudo c8 foram corrigidos. Resta o comentário do módulo que diz que a régua manda sempre, embora (i) venha antes. `app/folha/causas.py:7–8,106–107,149–152` · `app/folha/tests/test_causas.py:397,787`

## 14/12 05:43 -- HISTORICO (mais de 24 h) · sessao 785eb2d9684b · PAR-PELO-TURNO · leitura · origem=Code

RESUMO: 15 portados, 2 SUPERADOS | proximo: rodar os portados | onde: app/ponto/janelas.py:29

Os 15 diffs passaram em `git apply --check` e na análise sintática em memória, sobre a cópia local. app/ponto/services/fechamento.py:454, app/ponto/motor_calculo_v2.py:2966, app/folha/views.py:140, app/folha/management/commands/regerar_txt_dominio.py:165. Resultado dos testes e confirmação do hash pelo Git [nao verificado].

### a_m13_r

```diff
diff --git a/app/ponto/services/fechamento.py b/app/ponto/services/fechamento.py
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -453,3 +453,3 @@
             elegivel = isinstance(motor, MotorBase) and motor.he_por_jornada
-            if elegivel and foto_he is Ellipsis:
+            if elegivel:
                 foto_he = motor._foto_decisoes_he(colab.pk)
```

Regra retirada — uma única foto de decisões de HE compartilhada pelas fatias elegíveis da passagem. `app/ponto/services/fechamento.py:454`, `app/ponto/services/fechamento.py:581`.

Deve cair — o teste do fechamento P12 exige uma única consulta para duas fatias. `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:384`, `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:438`.

### a_m14_r14

```diff
diff --git a/app/ponto/services/fechamento.py b/app/ponto/services/fechamento.py
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -453,4 +453,2 @@
             elegivel = isinstance(motor, MotorBase) and motor.he_por_jornada
-            if elegivel and foto_he is Ellipsis:
-                foto_he = motor._foto_decisoes_he(colab.pk)
             turnos_da_fatia = None
@@ -509,4 +507,2 @@
                                         juiz.celulas_alimentadas = celulas_da_borda
-                                if juiz.he_por_jornada and foto_he is Ellipsis:
-                                    foto_he = juiz._foto_decisoes_he(colab.pk)
                                 motores_da_borda.append(juiz)
@@ -579,2 +575,4 @@
                 if elegivel:
+                    if foto_he is Ellipsis:
+                        foto_he = motor._foto_decisoes_he(colab.pk)
                     tem_he_por_jornada = True
```

Regra retirada — colher a foto de HE antes dos julgamentos da fatia e da troca. Posicionei a coleta depois dos dois julgamentos, antes do cálculo da fatia. `app/ponto/services/fechamento.py:454`, `app/ponto/services/fechamento.py:510`, `app/ponto/services/fechamento.py:579`.

Deve cair — o teste do fechamento P12 insere decisões durante o julgamento e espera que a primeira passagem conserve a foto vazia. `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:384`, `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:413`, `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:439`.

### a_n16_c_r

```diff
diff --git a/app/folha/views.py b/app/folha/views.py
--- a/app/folha/views.py
+++ b/app/folha/views.py
@@ -133,4 +133,4 @@
     from folha.porta_export import abrir_a_porta as _abrir_porta
-    from folha.porta_export import (conferir_emissao_he, conferir_gravado_com_apuracao,
-                                    publicar_avisos_consulta_do_txt, recusa_por_consultas_do_txt)
+    from folha.porta_export import (conferir_gravado_com_apuracao, publicar_avisos_consulta_do_txt,
+                                    recusa_por_consultas_do_txt)
     from ponto.services.fechamento import colaboradores_com_fatia_he_por_jornada, competencia_entregue_ou_paga
@@ -249,3 +249,3 @@
         conteudo = conteudo_do_txt(linhas)
-        recusa = conferir_emissao_he(empresa, mes, ano, conteudo, travar=True)
+        recusa = ''
         if not recusa and elegiveis:
```

Regra retirada — o POST confere a testemunha de HE e o formato do TXT antes da aprovação automática. `app/folha/views.py:250`, `app/folha/views.py:261`, `app/folha/porta_export.py:1591`.

Deve cair — o caso de testemunha incompleta isola a recusa do POST e exige que aprovação e registro fiquem sem chamada. `app/folha/tests/test_porta_do_export.py:757`, `app/folha/tests/test_porta_do_export.py:772`.

### a_n18_r

```diff
diff --git a/app/folha/management/commands/regerar_txt_dominio.py b/app/folha/management/commands/regerar_txt_dominio.py
--- a/app/folha/management/commands/regerar_txt_dominio.py
+++ b/app/folha/management/commands/regerar_txt_dominio.py
@@ -164,3 +164,3 @@
                         break
-                    recusa = conferir_emissao_he(e, MES, ANO, conteudo, travar=o['aplicar'])
+                    recusa = False and conferir_emissao_he(e, MES, ANO, conteudo, travar=o['aplicar'])
                     if recusa:
```

Regra retirada — o regerador exige a conferência da emissão de HE também no ensaio, antes de publicar o `NOVO`. `app/folha/management/commands/regerar_txt_dominio.py:165`, `app/folha/management/commands/regerar_txt_dominio.py:184`.

Deve cair — o ensaio com testemunha incompleta exige a mensagem de recusa e a ausência de `NOVO`. `app/folha/tests/test_porta_do_export.py:707`, `app/folha/tests/test_porta_do_export.py:780`.

### v12_A1_r14

Regra retirada no original — ampliar por uma margem fixa a carga anterior ao início da fatia elegível. `app/ponto/janelas.py:12`, `app/ponto/janelas.py:16`.

**SUPERADO.** A carga inicial usa um dia de margem e a busca à esquerda avança por etapas até resolver a fronteira ou esgotar as batidas. `app/ponto/janelas.py:29`, `app/ponto/janelas.py:55`, `app/ponto/janelas.py:72`.

Teste da regra substituta — carregar o par anterior inteiro para julgar a herança na virada de competência. `app/ponto/tests/test_par_pelo_turno_v6_volta12.py:49`.

### v12_A3

```diff
diff --git a/app/ponto/motor_calculo_v2.py b/app/ponto/motor_calculo_v2.py
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -3399,4 +3399,5 @@
             marco_da_ponta = _s_he
-            if (periodo.c9 is not None and _s_he == periodo.saida
-                    and (not janela or not janela['saida_ativa'] or janela['marco_saida'] is None)):
+            usar_marco_c9 = (_s_he == periodo.saida
+                             and (not janela or not janela['saida_ativa'] or janela['marco_saida'] is None))
+            if periodo.c9 is not None and (usar_marco_c9 or (periodo.he_retida_c9 and not autorizado)):
                 from ponto.janela_he import marco_de_saida
@@ -3409,3 +3410,3 @@
                         periodo.saida, c9['hi'], c9['hf'], periodo.entrada, c9['data_turno']) or _s_he
-                if feriado_simples:
+                if feriado_simples and usar_marco_c9:
                     _s_he = marco_da_ponta
```

Regra retirada — no C9 retido sem autorização, o marco efetivo da janela tem precedência sobre o marco nominal do C9 para definir a ponta. `app/ponto/motor_calculo_v2.py:3399`, `app/ponto/motor_calculo_v2.py:3407`, `app/ponto/motor_calculo_v2.py:2165`.

Deve cair — o subcaso com saída ativa espera 240 minutos a partir das 08h. `app/ponto/tests/test_par_pelo_turno_v6_volta12.py:153`, `app/ponto/tests/test_par_pelo_turno_v6_volta12.py:177`.

### v12_B2_r

```diff
diff --git a/app/folha/views.py b/app/folha/views.py
--- a/app/folha/views.py
+++ b/app/folha/views.py
@@ -133,4 +133,4 @@
     from folha.porta_export import abrir_a_porta as _abrir_porta
-    from folha.porta_export import (conferir_emissao_he, conferir_gravado_com_apuracao,
-                                    publicar_avisos_consulta_do_txt, recusa_por_consultas_do_txt)
+    from folha.porta_export import (conferir_emissao_he, publicar_avisos_consulta_do_txt,
+                                    recusa_por_consultas_do_txt)
     from ponto.services.fechamento import colaboradores_com_fatia_he_por_jornada, competencia_entregue_ou_paga
@@ -250,7 +250,2 @@
         recusa = conferir_emissao_he(empresa, mes, ano, conteudo, travar=True)
-        if not recusa and elegiveis:
-            gravados = list(fechamentos.filter(colaborador_id__in=elegiveis))
-            itens_gravados = classificar_export(empresa, mes, ano, fechamentos=gravados)
-            linhas_gravadas, _ = montar_linhas_export(empresa, mes, ano, itens=itens_gravados, fechamentos=gravados)
-            recusa = conferir_gravado_com_apuracao(elegiveis, itens_gravados, linhas_gravadas, _itens, linhas)
         if recusa:
```

Regra retirada — o POST veta a emissão quando gravado e apuração divergem na presença ou nas rubricas das matrículas elegíveis. `app/folha/views.py:251`, `app/folha/porta_export.py:1571`.

Deve cair — os casos de matrícula presente só no gravado e só na apuração verificam a recusa no POST. `app/ponto/tests/test_par_pelo_turno_v6_volta15_portas.py:136`, `app/ponto/tests/test_par_pelo_turno_v6_volta15_portas.py:158`.

### v66_A3_c14

Regra retirada no original — aplicar o envelope fixo ampliado dos dois lados para a passagem elegível. `app/ponto/janelas.py:12`, `app/ponto/janelas.py:29`.

**SUPERADO.** A janela inicial usa um dia de margem em cada lado e `contexto_dos_pares` busca cada fronteira em etapas. `app/ponto/janelas.py:16`, `app/ponto/janelas.py:18`, `app/ponto/janelas.py:72`, `app/ponto/janelas.py:77`.

Teste da regra substituta — fechar e creditar em novembro os quatro pares cuja sequência ultrapassa a margem anterior. `app/ponto/tests/test_par_pelo_turno_v6_volta15.py:62`.

### v66_A414

```diff
diff --git a/app/ponto/motor_calculo_v2.py b/app/ponto/motor_calculo_v2.py
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -3159,18 +3159,2 @@
                 janelas = None
-                if self.prorrogacao_noturna_pos5h and len(pares) > 1:
-                    trechos = _uniao_de_trechos(
-                        trecho
-                        for p in pares
-                        if (particao := p.particao_do_par) is not None
-                        for nome in ('base', 'cauda')
-                        for trecho in particao[nome]
-                    )
-                    if trechos:
-                        janelas = _janelas_noturnas_unidas(trechos, True)
-                        for p in pares:
-                            self._escrever_noturnas(p, p.efetivo_entrada, p.efetivo_saida, janelas=janelas)
-                            if p.minutos_extra_100_feriado:
-                                self._escrever_dobra_do_dia([p], janelas=janelas)
-                            elif p.minutos_extra:
-                                self._aplicar_he_noturna(p, janelas=janelas)
                 # O sim com janela vigente leva o feriado simples ao escritor da jornada.
```

Regra retirada — a prorrogação noturna usa os trechos trabalhados da jornada inteira quando ela tem vários pares. `app/ponto/motor_calculo_v2.py:3160`.

Deve cair — o controle com trabalho na madrugada espera 90 minutos noturnos no segundo par, das 05h30 às 07h. `app/ponto/tests/test_par_pelo_turno_v6_volta15.py:204`.

### v66_A5_r2

```diff
diff --git a/app/ponto/motor_calculo_v2.py b/app/ponto/motor_calculo_v2.py
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -3406,3 +3406,3 @@
                                    and not self._feriado_dobra_no_dia(dia_decisao))
-                if periodo.he_retida_c9 or (autorizado and feriado_simples):
+                if autorizado and (periodo.he_retida_c9 or feriado_simples):
                     marco_da_ponta = marco_de_saida(
```

Regra retirada — sem marco efetivo de saída, o C9 retido sem autorização usa o marco nominal para publicar a ponta pendente. `app/ponto/motor_calculo_v2.py:3400`, `app/ponto/motor_calculo_v2.py:3407`, `app/ponto/motor_calculo_v2.py:2165`.

Deve cair — o teste do C9 sem dobra e sem janela exige a ponta de 300 minutos na Gestão. `app/ponto/tests/test_par_pelo_turno_v6_volta9.py:198`.

### v66_A6_B1_r

```diff
diff --git a/app/ponto/services/fechamento.py b/app/ponto/services/fechamento.py
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -1190,3 +1190,3 @@
             motivos_consulta.append('dono do par sem resposta na borda da vigência ou competência')
-        elif _ap.foto_he is None:
+        elif (_ap.foto_he or {}) is None:
             motivos_consulta.append('consulta de HE sem resposta')
```

Regra retirada — uma consulta de HE sem resposta veta a apuração da pessoa e alimenta o aviso ao DP. `app/ponto/services/fechamento.py:1191`, `app/ponto/services/fechamento.py:1199`, `app/ponto/services/fechamento.py:1217`.

Deve cair — com a consulta indisponível, o teste exige preservar mensal e diária, avisar o DP e processar a outra pessoa. `app/ponto/tests/test_par_pelo_turno_v6_volta6.py:224`.

### v67_f1_r_c

```diff
diff --git a/app/ponto/motor_calculo_v2.py b/app/ponto/motor_calculo_v2.py
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -3409,3 +3409,3 @@
                         periodo.saida, c9['hi'], c9['hf'], periodo.entrada, c9['data_turno']) or _s_he
-                if feriado_simples:
+                if feriado_simples or (periodo.he_retida_c9 and not autorizado):
                     _s_he = marco_da_ponta
```

Regra retirada — interpretei a atribuição do anexo como usar o marco **já calculado** da ponta também para encerrar a base do C9 retido sem autorização. Intenção do hunk original [nao verificado]. A base e a ponta são usadas separadamente na partição. `app/ponto/motor_calculo_v2.py:3410`, `app/ponto/motor_calculo_v2.py:2150`, `app/ponto/motor_calculo_v2.py:2152`.

Deve cair — com a saída desativada, o teste exige 1.020 minutos na base e uma ponta pendente de 300 minutos. `app/ponto/tests/test_par_pelo_turno_v6_volta12.py:153`, `app/ponto/tests/test_par_pelo_turno_v6_volta12.py:171`.

### w10b_M2b

```diff
diff --git a/app/ponto/services/fechamento.py b/app/ponto/services/fechamento.py
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -1190,3 +1190,3 @@
             motivos_consulta.append('dono do par sem resposta na borda da vigência ou competência')
-        elif _ap.foto_he is None:
+        elif grava and _ap.foto_he is None:
             motivos_consulta.append('consulta de HE sem resposta')
```

Regra retirada — a apuração em modo somente leitura também veta e reporta uma consulta de HE sem resposta. `app/ponto/services/fechamento.py:1191`, `app/ponto/services/fechamento.py:1201`, `app/ponto/services/fechamento.py:1217`.

Devem cair — os casos de POST e `--aplicar` que exigem a recusa por falta de resposta e um único aviso ao DP. `app/ponto/tests/test_par_pelo_turno_v6_volta15_portas.py:242`, `app/ponto/tests/test_par_pelo_turno_v6_volta15_portas.py:256`.

### w10b_P_r

```diff
diff --git a/app/folha/views.py b/app/folha/views.py
--- a/app/folha/views.py
+++ b/app/folha/views.py
@@ -139,3 +139,3 @@
     elegiveis = set(colaboradores_com_fatia_he_por_jornada(empresa, mes, ano))
-    if elegiveis and competencia_entregue_ou_paga(empresa.pk, mes, ano):
+    if competencia_entregue_ou_paga(empresa.pk, mes, ano):
         from core.respostas import resposta_acao
```

Regra retirada — o veto antecipado por entrega ou pagamento no POST só vale quando há colaboradores elegíveis para HE por jornada. `app/folha/views.py:139`.

Deve cair — o retry de outubro exige que a tela consiga substituir o TXT entregue. `app/ponto/tests/test_par_pelo_turno_v6_volta15_portas.py:199`, `app/ponto/tests/test_par_pelo_turno_v6_volta15_portas.py:207`.

### w9a_1b14

```diff
diff --git a/app/ponto/motor_calculo_v2.py b/app/ponto/motor_calculo_v2.py
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2977,4 +2977,2 @@
             if identidade is not None and saida_julgada is not None:
-                if identidade in pares_admitidos:
-                    continue
                 pares_admitidos.add(identidade)
```

Regra retirada — admitir cada par fechado apenas uma vez pela sua identidade. `app/ponto/motor_calculo_v2.py:2977`.

Deve cair — o teste injeta o mesmo par duas vezes e exige quatro horas e uma única identidade publicada. `app/ponto/tests/test_par_pelo_turno_v6_volta9.py:182`.

### w9a_1c_r14

```diff
diff --git a/app/ponto/motor_calculo_v2.py b/app/ponto/motor_calculo_v2.py
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2965,3 +2965,3 @@
                 # O contexto ajuda a julgar a virada. Só a fatia dona credita o par fechado.
-                if dias_donos is not None and data_jornada not in dias_donos:
+                if dias_donos is not None and (data_jornada not in dias_donos or data_jornada == data_ini):
                     continue
```

Regra retirada — a fatia dona também pode creditar o par fechado cujo dia de jornada é seu primeiro dia. `app/ponto/motor_calculo_v2.py:2966`, `app/ponto/motor_calculo_v2.py:2973`.

Deve cair — o teste de troca de vínculo exige quatro horas no primeiro dia do novo 12×36. `app/ponto/tests/test_par_pelo_turno_v6_volta12.py:109`, `app/ponto/tests/test_par_pelo_turno_v6_volta12.py:134`.

### w9a_2_c

```diff
diff --git a/app/ponto/motor_calculo_v2.py b/app/ponto/motor_calculo_v2.py
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -3406,3 +3406,5 @@
                                    and not self._feriado_dobra_no_dia(dia_decisao))
-                if periodo.he_retida_c9 or (autorizado and feriado_simples):
+                if (autorizado and (periodo.he_retida_c9 or feriado_simples)) or (
+                    periodo.he_retida_c9 and self._feriado_dobra_no_dia(c9['data_turno'])
+                ):
                     marco_da_ponta = marco_de_saida(
```

Regra retirada — o C9 retido sem autorização pode usar o marco nominal para publicar a ponta também em dia sem dobra. `app/ponto/motor_calculo_v2.py:3407`, `app/ponto/motor_calculo_v2.py:2165`.

Deve cair — o teste sem dobra e sem janela exige a ponta das 00h às 05h na Gestão. `app/ponto/tests/test_par_pelo_turno_v6_volta9.py:198`.

## 14/12 05:42 -- HISTORICO (mais de 24 h) · sessao 85567f8aa15a · API-RETIDOS-ROTULO · verificador · origem=Code

RESUMO: bloqueia 3 | fila 3 | proximo: corrigir a leitura da IA e o filtro por pergunta, retirar a edição do teste antigo | onde: mensageria/nucleo/ferramentas.py:1247

**BLOQUEIO**

1. **A IA perde as ressalvas de rescisão.** A API tira o motivo de `bloqueios`, mas o copiloto ainda monta `nao_sao_pendencia` dali e ignora `modulo_proprio`. Com foto completa, a frota da IA passa a publicar zero rescisões mesmo quando a API informa um número positivo. `ja_entram_no_arquivo`, `nao_entram_no_arquivo` e os bloqueios reais conservam a conta. O oráculo de avaliação chama a mesma ferramenta e herda a perda. `app/api/views_mensageria.py:220–242` `mensageria/nucleo/ferramentas.py:1243–1290` `eval/oraculo.py:23`
2. **Uma oferta pode tirar outra pergunta da reabertura.** A tarefa publica `porta_app` se **alguma** instância com `Responder` pertence aos pendentes. O backfill usa essa rota do dia para excluir **todas** as instâncias com `Responder`. Exemplo pelo código: A tem oferta e B está viva, sem resposta, em disputa fechada, com credor terminal elegível. B cai no histórico do app e fica fora do formulário web do colaborador, mas perde a reabertura. POST direto pelo dono ainda consulta C6 e valida a resposta. Desfecho no APK e ocorrência desse par no dado fornecido: [nao verificado]. `app/chamados/services/tarefa_do_dia.py:167–181,814–847` `backfill_fio_morto_e4b.py:90–109` `pergunta_no_app.py:106–118` `fio.py:323–334,460–473` `app/api/views.py:2589–2612`
3. **A entrega altera um sexto arquivo, vedado pelo pedido.** O teste antigo deixa de exigir `segue_sem_porta` para recusa já conhecida no plano. A cobrança pela recusa que surge na execução foi preservada em outro teste, com recusa injetada nessa etapa. O teste antigo de limbo mantém asserções e troca a mensagem usada pelo mutante. `x_pedido.md:31` `app/chamados/tests/test_e4b_classe_e_memoria.py:66,93,775–799,1006–1017`

**Conferência**

- **Consumidores e conta.** Retrato, Raio-X e PDF leem fontes próprias. `E0-FOLHA.md` documenta a separação no copiloto, agora quebrada. O cliente HTTP de mensageria repassa os dois JSONs. Quem lê `retidos` recebe menos e a frota pode mudar de ordem. `bloqueios` perde as rescisões e `entram_no_txt` mantém o valor. Outros clientes externos: [nao verificado]. Ao vivo, a partição fecha pelos dois status do classificador. Na foto nova, os motivos fecham a conta. Na antiga sem `bloqueios`, `modulo_proprio=0` e `retidos=den−num`. Na parcial, a soma fecha por subtração, mas motivo ausente pode deixar rescisão em `retidos`. A frota soma apenas empresas fotografadas. `views_retrato.py:194–200` `app/folha/views.py:574–589,843–847` `app/docs/E0-FOLHA.md:60–64` `mensageria/nucleo/core_client.py:123–142,385–394` `app/api/views_mensageria.py:215–242,266–314` `app/inteligencia/calculadores.py:208–232`
- **Quem escreve e lê `pids` e `atos`.** `ato_do_dia` é a origem. O complemento só inclui dias para planejar, inclusive por prévia recusada. `handle` guarda o par e o substitui no replanejamento dos executáveis. A trava inicial e `_fora_da_trava` leem o inventário, que ignora a chave diagnóstica. As sementes leem `materializar` e o executor despacha pelos atos e IDs próprios. Só com recusa comum, sai `RECUSA-REABRIR` em LISTA e DRY, sem despacho ou reversão. No dia misto, a recusa fica no diagnóstico e o outro ato segue, salvo veto. A reversão registra os atos previstos dos executáveis. `DIA`, `LIMBO`, `BANG`, `DIFF`, `RESUMO` e `LEI-FALTA` leem o plano ou seu resultado. Outro credor candidato ainda pode relavrar uma pergunta excluída que compartilhe o destino. `backfill_fio_morto_e4b.py:85–145,211–247,274–355,416–460,484–552,623–669` `app/chamados/models.py:322–332,1506–1519`
- **Vetos e segunda rodada.** Na main e na obra, o plano testa lista sem resposta → limbo → bang do credor → entrega → ato. Sob trava, DRY/APPLY verificam empresa e entrega/guarda, e o APPLY confere a competência efetiva. Depois vêm limbo → bang → trava do replanejamento. A obra intercala a saída sem ato antes dessa última trava. Um veto já encontrado continua barrando o dia inteiro, inclusive no misto. A diferença é que dia retirado dos executáveis perde a revisão sob trava, inclusive de veto que surja depois. Após uma reabertura bem-sucedida, a segunda rodada deixa de candidatar aquele credor já vivo. A tarefa usa `agora` do lote, a prévia e a execução da reabertura o omitem. O dado fornecido encontrou zero diferenças de relógio em 33.930 perguntas. `backfill_fio_morto_e4b.py:90–109,222–235,389–392,447–460,504–552,594–596` `disputa_emissao.py:1980–1988,2021–2027` `x_2_saida_m1.txt:3–36`
- **Furo e autoridades.** O texto descreve a medida: células únicas por colaborador-dia, universo `furo/cobrado` nas empresas ativas, inclusive diagnóstico, e total sem rota publicada. O cron captura stdout e há testes que leem texto. Parser operacional: [nao verificado]. O diff usa `FORA_DA_CONTA` e as portas existentes, sem juiz de TXT ou escritor persistente novo. A derivação paralela que diverge é inferir oferta individual pela rota do dia. `furo_sem_canal.py:59–113` `app/escala/models.py:1972–1976` `lavrar_furo_sem_canal.py:30–53` `app/config/crons.py:570–571` `test_e3_degrau_dono_e_porta.py:463–471` `app/api/views_mensageria.py:178–179` `app/folha/export.py:826–828` `backfill_fio_morto_e4b.py:90–95`

**FILA**

1. **Foto parcial.** Cobrir motivo ausente e frota com empresa sem foto. A identidade aritmética sozinha aceita ambos. `app/api/views_mensageria.py:209–242,266–283` `app/api/tests/test_prontidao_folha_rotulos.py:60–96`
2. **Furo sem empresa ativa.** A saída imprime `universo None`, embora a lavra use zero. O caminho já existia. `furo_sem_canal.py:73–74` `lavrar_furo_sem_canal.py:33–35,50–53` `x_diff_obra.patch`
3. **Cobertura dos mutantes.** Os quatro de API mordem contagem ou fallback. App morde exclusão no plano e no comando. Recusa morde o plano por asserção e também dá `ERROR` no teste LISTA/DRY, cuja causa fica [nao verificado]. Bang e limbo mordem o resultado do veto, revalida morde a saída sob trava e furo morde o texto com `medir` simulado. Os relógios dos testes novos estão fixos. A revalidação depende da ordem das duas leituras simuladas e o executor percorre perguntas por ID. Falta teste com tarefa real e dia misto. `x_red.txt:16–38` `test_prontidao_folha_rotulos.py:47–96` `test_backfill_ato_do_dia_rotulos.py:17–21,41–78,109–161` `app/chamados/models.py:4275–4278`

A comparação usa o patch fornecido e a cópia. Validação dos hashes por Git, reexecução da suíte e efeitos em produção: [nao verificado]. [nao verificado]

## 14/12 05:40 -- HISTORICO (mais de 24 h) · sessao 3f5c900df336 · ACORDA-NA-PORTA-USO · leitura · origem=Code

RESUMO: achado (REDESENHAR) | proximo: vincular o laudo ao recibo de B na origem e unificar o veredito | onde: bin/colher_rc.py:182

O laço disparou pelo mesmo `onde:` e por 4 → 4 bloqueios. A sonda traz 14 `LANCADO`, um `124` em 196 resultados e 29 selos verdes. Incidência dos quatro defeitos em produção e aceite de 2 h [nao verificado]. `x_1_laudo_j18.md:1` `x_2_laudo_j17.md:1` `x_6_medidas.txt:2–16` `CLAUDE.md:212–219`

| Achado | Origem, porta, prova e efeito |
|---|---|
| **1 · Bloqueia** | **Da obra, desde j16.** O wrapper de B grava `r.md` e `.id` e solta a trava ao sair. O executor só então publica `r.rc`. Outra chamada da sessão no mesmo destino e SHA pode gravar sua resposta nesse intervalo. A colheita fixa o que encontra e o GO confirma essa foto. O selo injeta troca com mtime posterior. A troca aceita com mtime igual ou anterior saiu em memória. Corrida completa pela porta [nao verificado]. C e o final podem usar triagem alheia. Dá para refazer a triagem e as provas antes do pouso. `x_4_laco_j16.md:5–6` `bin/codex_pergunta.sh:989–1008,1187–1195` `bin/acorda.py:595–602,632–637` `bin/colher_rc.py:174–188` `bin/tests/test_colher_rc.sh:1164–1224` |
| **2 · Bloqueia** | **Regressão exposta pela j18, em vínculo da obra.** A sessão arma C, `ver/r.rc` some, e ela instala TRAVA colhendo `volta/r.rc`. Após publicar `PROXIMO`, uma interrupção antes do `RELATO` deixa a repetição exigindo o recibo ausente. O selo injeta o sumiço e chama a entrada real da colheita até a primeira instalação. A repetição saiu em memória. Busquei o removedor no executor, na colheita, na limpeza de provas e na retenção. O wrapper avulso pode limpar `r.rc` por colisão com uma resposta chamada `r`, fora do rito de pastas novas. Uso real [nao verificado]. Uma chamada que prende a trava do laudo no GO também pode produzir a mesma devolução, com o recibo presente. A marca V6 pode ficar pendente e exigir intervenção da sessão. Recuperação operacional [nao verificado]. `bin/acorda.py:595–602,708–721,874–894` `bin/colher_rc.py:78–98,287,323–335` `bin/retencao_disco.py:391–413` `bin/codex_pergunta.sh:251–276,1023–1030` `bin/rc_sem_colher.py:683–689` `bin/tests/test_colher_rc.sh:1230–1249` |
| **3 · Bloqueia** | **Da obra, sobre filtro de job herdado da main.** O executor entrega A verde, a sessão colhe `volta/r.rc` e arma B. Sem GO em 180 s, o cron decide `prazo_publicacao`. Com a marca já colhida e outro job vivo da obra, a espera cala. Sem o job, mostra só o caminho. O caso exato saiu em memória. Os selos cobrem prazo sem gatilho e `laudo_invalido` de C com job. A devolução obrigatória pode passar despercebida. A sessão pode recuperá-la consultando a trilha. `bin/acorda.py:435–456,676–690` `bin/rc_sem_colher.py:579–616,756–793` `bin/tests/test_rc_sem_colher.sh:1194–1245` `x_1_laudo_j18.md:7` `x_5_contrato.md:2` |
| **4 · Bloqueia** | **Da obra, desde o executor do RED.** A sessão declara o ancestral A no lançador da volta e despacha a construção sobre B. O wrapper confere que a candidata é filha de B. O RED lê A do lançador e aceita qualquer ancestral. A sonda em memória confirmou o enxerto em A. Falso `RED-CERTO` completo pela porta [nao verificado]. Um teste que já passava em B pode validar a volta. Dá para refazer a prova sobre o pai. `bin/codex_pergunta.sh:649–651,1074` `bin/acorda.py:212–214,798–819` `x_1_laudo_j18.md:8` |

A regra de memória exige demonstrar ausência de produtor nas portas pertinentes. Ela não rebaixa nenhum dos quatro. No 2, a origem do sumiço em produção segue aberta, enquanto a ordem das duas gravações e a devolução possível com recibo presente sustentam o bloqueio da retomada. `CLAUDE.md:162–167` `bin/colher_rc.py:323–335` `bin/acorda.py:708–721`

**Decisões de x3.** O juiz no GO foi restaurado. O vínculo do laudo ficou pela metade com o filtro de mtime. O motivo chegou à espera no caso de C inválida e ficou faltando no prazo de B com recibo presente. A foto comum permitiu a primeira TRAVA e abriu a repetição que falha. Nas três voltas, a classe recorrente é aceitar evidência de outra chamada ou publicação, ou dar vereditos diferentes sobre a mesma etapa. O mtime ordena eventos. Os leitores conseguem concordar sobre uma resposta que jamais pertenceu àquele recibo. `x_4_laco_j16.md:5–6` `x_2_laudo_j17.md:5–8` `x_3_laco_j17.md:26–30` `bin/codex_pergunta.sh:1074` `bin/acorda.py:340–368,405–426` `bin/colher_rc.py:217–226` `bin/rc_sem_colher.py:683–689,756–793`

**Menor mecanismo.** Contei **107 linhas físicas candidatas a sair** do mecanismo de C na j18, 69 em ACORDA, 20 na colheita e 18 na espera. O núcleo local comum a prazo e pai tem **2 saídas e 3 entradas** na proposta mínima. Totais de integração, migração e selos [nao verificado]. `bin/acorda.py:320–368,615–616,632–637,709–721,798–803` `bin/colher_rc.py:171–188,295–296` `bin/rc_sem_colher.py:410–420,449–454,762–763`

| Forma | Linhas, achados e contrato |
|---|---|
| **(a) Curar na forma atual** | Além do núcleo comum, 5 linhas do filtro temporal são substituíveis. Entram vínculo causal e retomada nos leitores atuais, total [nao verificado]. Pode fechar os quatro. Só trocar a regra de data deixa aberto o laudo alheio da j16/j17. Preserva v2. `bin/acorda.py:349–367` `bin/colher_rc.py:174–188` `x_4_laco_j16.md:5` `x_5_contrato.md:2` |
| **(b) Recibo com laudo e um veredito** | Até 107 saídas. Entram a entrega da própria chamada, o vínculo durável e o veredito comum, total [nao verificado]. Fecha 1–3 com a retomada e a via da sessão desde A. O 4 exige a cura do pai. Conferir a mesma prova no GO mantém fechada a troca da j16. Preserva v2 e a decisão de triagem da sessão. `bin/acorda.py:595–602,632–637` `bin/colher_rc.py:171–188` `x_4_laco_j16.md:6` `x_5_contrato.md:2` |
| **(c) Encerrar em B** | Até 107 saídas e zero entradas de armação de C. Caem a armação indevida e a retomada específica de C. Permanecem 3, 4 e o risco de triar o laudo errado de B. A sessão mantém a inteira pela porta com host. Suite direta reabre o achado da j11. Cai o **final Codex armado**. Só Ronald pode autorizar a mudança por corte literal ou `!` nos seus limites. `x_3_laco_j17.md:17` `bin/volta_intermediaria.sh:72–80` `app/docs/PROMPTS.md:3883` `CLAUDE.md:208–210` |
| **(d) Sessão abre a inteira e arma só o final elegível** | Até 107 saídas. Entra a transição da inteira manual ao final, total [nao verificado]. Caem os caminhos automáticos de 1–2. Ficam 3–4 e a necessidade de triar o laudo certo. Recibo órfão volta se a transição aceitar a inteira sem prova do SHA e da publicação. Mantém as promessas literais do v2. `bin/acorda.py:46–47,199–207` `bin/colher_rc.py:23,166–189` `x_5_contrato.md:2` |

**Pouso próprio.** `bin/volta_intermediaria.sh`, `bin/suite.sh`, `bin/suite_impacto.py` e `bin/tests/test_volta_intermediaria_rc.sh`. O recorte usa as portas existentes de recursos, host e suite e independe de ACORDA, colheita e trilha. Primeiro efeito mensurável pela porta da volta: base inexistente passa de `1` para `71`, grava `VOLTA_INFRA` e encerra antes da suite. Medição em produção [nao verificado]. `bin/volta_intermediaria.sh:17,41,49–69,87–107` `bin/suite.sh:266–277` `bin/suite_impacto.py:296–307` `x_3_laco_j17.md:20`

**Decisões fechadas da próxima volta.** Codex constrói `bin/` comum. Opus constrói o wrapper e os selos que nomeiam a pétrea. A obra abriu em 05/12 e termina pelo rito antigo. `CLAUDE.md:274–284,293–302` `bin/codex_pergunta.sh:312–321` `app/docs/RELATO.md:5013`

| Decisão e ARQUIVOS | RED e mutante |
|---|---|
| **Entregar a resposta da própria chamada junto ao recibo**, vinculada ao SHA, publicação e disparo. Codex em `bin/acorda.py` e `bin/colher_rc.py`. Opus em `bin/codex_pergunta.sh` e `bin/tests/test_acorda.sh`. | **RED** Duas chamadas verdes no mesmo destino e SHA. Só a resposta da primeira pode acompanhar seu recibo, mesmo com mtime igual. **Mutante** Buscar o laudo pelo caminho compartilhado depois que o wrapper sai. `bin/acorda.py:595–602` `bin/codex_pergunta.sh:1187–1195` |
| **Um desfecho para cron, colheita e espera**, com recibo da marca distinto do gatilho devolvido. Codex em `bin/acorda.py`, `bin/colher_rc.py` e `bin/rc_sem_colher.py`. Opus em `bin/tests/test_colher_rc.sh` e `bin/tests/test_rc_sem_colher.sh`. | **RED** B vencida com recibo colhido e job vivo avisa com motivo. C devolvida, interrompida após instalar TRAVA, retoma e grava uma única marca. **Mutante** Recalcular o desfecho na retomada pelo caminho do gatilho. `bin/colher_rc.py:287,323–335` `bin/rc_sem_colher.py:683–689,756–793` |
| **Medir o RED sobre o pai da candidata.** Codex em `bin/acorda.py` e `bin/tests/test_acorda_cadeia_v2.sh`. | **RED** Com A → B → candidata, o lançador que declara A é recusado antes da montagem. B é o controle. **Mutante** Voltar a aceitar qualquer ancestral. `bin/codex_pergunta.sh:649–651` `bin/acorda.py:798–819` |
| **Separar a infra da volta.** Codex nos quatro arquivos do pouso próprio. | **RED** Base inexistente devolve `71` e `VOLTA_INFRA` sem chamar suite. **Mutante** Classificar a base inválida como vermelho `1`. `bin/volta_intermediaria.sh:49–69,87–107` `bin/tests/test_volta_intermediaria_rc.sh:13–28` |

**DECIDIDO PELA LEI — REDESENHAR pela opção (b), com o v2 íntegro e novo construtor só após conferência e registro pelo Code.** `CLAUDE.md:11–16,162–179,212–219` `app/docs/PROMPTS.md:3883`

_3339 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
