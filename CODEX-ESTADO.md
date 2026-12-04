# CODEX-ESTADO

> Ultima resposta processada: **04/12/2026 09:28** · publicado em **04/12/2026 09:31** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 04/12 09:28 · sessao 77b0006eb0c9 · SUITE-POR-IMPACTO · verificador · origem=Code

RESUMO: bloqueia 2 | proximo: cobrir leitores indiretos e provar a execução da INTEIRA pela volta | onde: bin/suite_impacto_mapa.py:73, bin/suite.sh:330

**1. A c6 inclui os três exemplos, mas ainda pode omitir contratos.** Rodei o gerador v2 sobre a cópia e confirmei `F *` para `test_pdf_nao_calcula`, B5-j e `test_s5b_porta_unica`. Cada um passa a entrar no recorte quando seu módulo consta no inventário e o Python tocado chega à consulta de fontes. A cura de todos os itens do parecer final c5 fica **[nao verificado]**, pois o parecer integral não veio no dado fornecido. `app/relatorios/tests/test_pdf_nao_calcula.py:82`, `app/ponto/tests/test_tripwire_b5j_universo_de_apuracao.py:167`, `app/ponto/tests/test_s5b_porta_unica.py:33`, `bin/suite_impacto.py:219`

Reproduzi uma omissão com código da cópia. `test_contract_texto_com_carimbo` varre `.py` por `core.censo_fonte.codigo_de`, que abre o arquivo em outro módulo. O gerador emite **zero `F`** para o contrato. Em memória, uma escrita sem carimbo inserida num ramo inalcançável de `furo_sem_canal.medir` fez o verificador do contrato acusar a linha 106. Com um registro `L` simulado para o teste que chama `medir`, o seletor devolveu o recorte com esse teste e omitiu o contrato. `app/chamados/tests/test_contract_texto_com_carimbo.py:148`, `app/core/censo_fonte.py:110`, `app/chamados/services/furo_sem_canal.py:105`, `app/chamados/tests/test_o66_furo_sem_canal.py:109`, `bin/suite_impacto_mapa.py:66`, `bin/suite_impacto.py:230`

A guarda de memoização reconhece os decoradores importados diretamente e os qualificados por `functools`, inclusive aliases de importação. Em memória, `memo = lru_cache(maxsize=64)` seguido de `@memo` escapou, assim como `f = cache(f)`. A consulta de `F` também vem depois do descarte de `app/docs/`, portanto um `.py` modificado ali passa sem consultar os leitores. `bin/suite_impacto.py:124`, `bin/suite_impacto.py:219`

**2. Censo estático por módulo.** Inventariei **2.583 módulos Python com definições `test*`**, dos quais **2.513** estão sob as `LABELS` da régua. A triagem encontrou **614 módulos com sinais de leitura de fonte**. Ao rodar o gerador v2 sobre esses módulos elegíveis, **585** receberam algum `F`, sendo **544** com `F *` e **41** só com vínculo por caminho. Os outros **29** se dividem em **7 dentro da régua sem `F`** e **22 fora das `LABELS`**. Um vínculo por caminho pode cobrir só parte do que o módulo lê. O total semântico de testes individuais que leem fonte e o total de vínculos do mapa noturno efetivo ficam **[nao verificado]**. O mapa real depende da descoberta do runner após a quarentena. `bin/regua.sh:23`, `bin/suite_impacto_mapa.py:56`, `bin/suite_impacto_mapa.py:145`, `bin/suite_impacto_runner.py:8`, `app/core/runner_quarentena.py:75`

| Sinal estático, com sobreposição | Módulos | Com algum `F` |
|---|---:|---:|
| `ast.parse`, descontados os casos identificados de fonte sintética entre os candidatos sem vínculo | 374 | 370 |
| `getsource`, `getsourcelines` ou `get_source` | 214 | 194 |
| `glob` ou `rglob` de `.py` | 33 | 33 |
| `open`, `read_text` ou `read_bytes` com indício de fonte Python | 357 | 355 |
| Chamadas a `codigo_de` ou `linhas_de_codigo` | 32 | 25 |

O filtro de leitura é uma triagem. Por exemplo, `ast.parse` também recebe strings de teste. Os números da coluna `F` vêm da regra efetiva do gerador. `app/chamados/tests/test_e4c_f5_item1_devolucao_ato_ou_coluna.py:32`, `bin/suite_impacto_mapa.py:56`, `app/core/censo_fonte.py:110`

**Dentro da régua, sem `F`, na triagem:**

- `app/chamados/tests/test_contract_autor_muda.py:40`, `app/chamados/tests/test_contract_pergunta_fato.py:21`, `app/chamados/tests/test_contract_texto_com_carimbo.py:161`
- `app/chamados/tests/test_contract_via_muda.py:22`, `app/chamados/tests/test_contract_via_sem_declaracao.py:67`
- `app/core/tests/test_contract_import_local_resolve.py:72`, `app/core/tests/test_contract_reciclagem.py:46`

**Mais seis leitores indiretos confirmados fora dessa triagem, todos sem `F`:**

- `app/chamados/tests/test_e1_v15g.py:141` e `app/chamados/tests/test_e3_item1b.py:224` leem pelo helper de `app/chamados/tests/test_e1_v15e_contrato_de_saida.py:333`.
- `app/chamados/tests/test_e2_pergunta_so_ao_c6.py:216` chega a `inspect.getsource` por `app/chamados/tests/test_e4c_f5_guarda_reconciliador.py:45` e `app/chamados/tests/cortes_f2_f9_apoio.py:109`.
- `app/chamados/tests/test_e4b_c12_base_sitio_mudou.py:54` chama a varredura de `app/chamados/tests/e4b_c12_ast.py:32`.
- `app/chamados/tests/test_e4c_f5_voltaB_sitios.py:29` e `app/chamados/tests/test_e4c_f5_voltaC_sitios.py:25` delegam a leitura a `app/chamados/tests/test_e4c_f5_selo_chamada.py:152`.

**Fora das `LABELS`, os 22 da triagem ficam em `mensageria/nucleo/tests/`:**

- `test_contract_host_do_tenant.py:74`, `test_eixo_dia.py:69`, `test_esmeril_haiku.py:36`, `test_estrategia_da_fila.py:195`, `test_fabrica_ligada.py:79`
- `test_ferramenta_certificacao.py:41`, `test_ferramenta_chamados_em_competencia_trancada.py:34`, `test_ferramenta_contratos_estruturais.py:45`, `test_ferramenta_devices_por_plataforma.py:34`, `test_ferramenta_dia_da_frota.py:41`, `test_ferramenta_em_turno_agora.py:42`
- `test_ferramenta_erro.py:7`, `test_ferramenta_ficha.py:39`, `test_ferramenta_legenda.py:27`, `test_ferramenta_pessoa.py:98`, `test_ferramenta_resolver_dia_recusado.py:33`, `test_ferramenta_senhas_provisorias.py:33`, `test_ferramenta_turno_invariante.py:47`
- `test_haiku_argumenta.py:44`, `test_jornada_de_onde.py:77`, `test_pedido_de_lote.py:47`, `test_procedimentos_no_prompt.py:117`

Os selos shell também ficam fora do mapa e têm execução própria na bateria de host. Dois exemplos que leem Python são `bin/tests/test_mapa_juizes.sh:21` e `bin/tests/test_ia_mapa_ferramentas.sh:12`. O censo semântico dos selos shell fica **[nao verificado]**. `bin/suite_impacto_host.sh:5`, `bin/suite_impacto_mapa.py:145`

**3. Os REDs falham pelo motivo certo.** Executei os dois métodos em memória, com Git e E/S simulados. Os blobs dos instrumentos da c5 reconstruídos do delta conferiram com os do anexo. Na **c5**, os três subcasos AST falharam porque faltou `test_estrutura`, e o de memoização falhou porque saiu um recorte em vez de `INTEIRA`. Foram **4 falhas e 0 erros**. Na **c6**, os dois métodos passaram. Remover toda a inclusão `F` matou os três subcasos AST. Remover **só a inclusão por caminho** deixou todos verdes, pois o caso literal usa `read_text`, ganha `F *` também e ainda entra. Falta um caso em que a seleção dependa exclusivamente de `F <caminho>`. `bin/tests/test_suite_impacto.py:183`, `bin/tests/test_suite_impacto.py:217`, `bin/tests/test_suite_impacto.py:230`, `bin/suite_impacto_mapa.py:68`, `bin/suite_impacto.py:230`

**4. A volta intermediária reconhece `INTEIRA`, mas a porta comum recusa sem `--motivo`.** `vizinhos_da_volta.py` delega ao seletor e o par gerador/leitor concorda em v2. Um v1 devolve `cabeçalho do mapa inválido`, que o seletor converte em `INTEIRA`. O mesmo caminho vale para a nova guarda de cache. A chamada intermediária envia `--volta` sem motivo. Executei a guarda real de `suite.sh` em memória com `_decisao=INTEIRA` e confirmei **rc 2** antes de rodar a suíte. O wrapper registra a volta como vermelha. A guarda já existia e o próprio selo de template espera rc 2, embora o contrato da obra diga que a volta sem mapa cai na inteira. A rota final com motivo tem passagem própria. `bin/vizinhos_da_volta.py:27`, `bin/suite_impacto.py:36`, `bin/suite_impacto.py:227`, `bin/suite_impacto.py:264`, `bin/volta_intermediaria.sh:39`, `bin/volta_intermediaria.sh:59`, `bin/suite.sh:266`, `bin/suite.sh:330`, `bin/tests/test_suite_impacto.py:395`, `app/docs/RELATO.md:652`

O **ESTADO** lê recibos, marcos de janela e merges. A mudança de versão do mapa fica fora dessa interface. A medição real de inteiras por pouso fica **[nao verificado]**. `bin/gerar_estado.py:323`, `bin/suite_impacto_estado.py:9`, `bin/suite_impacto_estado.py:26`

**5. Remendos e JUIZ-FECHADA.** No delta, **0 `try`, 0 `except` e 0 ocorrências** de `remendo`, `paliativo`, `contorno`, `fallback`, `gambiarra`, `workaround`, `hack`, `quebra-galho`, `tapa-buraco`, `hotfix` ou `shim`. **0 de 3 arquivos** tocam a JUIZ-FECHADA. Executei a função do wrapper sobre os três caminhos e conferi o texto do selo na base e na c6. `bin/suite_impacto.py:124`, `bin/suite_impacto_mapa.py:56`, `bin/tests/test_suite_impacto.py:133`, `bin/codex_pergunta.sh:278`, `bin/codex_pergunta.sh:332`

## 04/12 09:28 · sessao 1928706d0b66 · DIA-DA-BATIDA-JUIZ-UNICO · verificador · origem=Code

RESUMO: bloqueia 5 | proximo: corrigir os tres caminhos funcionais e comprovar impacto e p95 na arvore recomposta | onde: app/ponto/turnos.py:3095

O diff está **vermelho**. Dos seis bloqueios do `ver_f4m`, três estão curados no recorte original, um está parcialmente curado e dois seguem sem comprovação. A leitura da cópia revelou mais dois defeitos de comportamento. O relato enumera os seis bloqueios originais em `app/docs/RELATO.md:647`.

## Recomposição

Conferi os 18 blobs de destino do `delta.diff`. Todos coincidem com a cópia, inclusive `ponto/turnos.py` (`fd0ee75d2`). No trecho em conflito, a cópia mantém a célula fornecida como autoridade dentro da janela declarada, inclui a escala geradora entre as candidatas, segmenta pelo vínculo do dia e reaproveita o DNA congelado. A carga histórica, o limite inclusivo `ate` e a reapresentação C13 também estão presentes. A preservação **integral** do que entrou entre a base antiga e `34be83b7b`, e do que estava em `a54efa4bb`, fica **[nao verificado]**. A cópia veio sem os objetos Git necessários à comparação. `app/ponto/turnos.py:1850`, `:1915`, `:1942`, `:3002`, `:3041`, `:3059`.

O `ARQUITETURA.mmd` bateu com a renderização em memória. A comparação integral do `MAPA.md` exige o resolvedor de URLs do Django e fica **[nao verificado]**. `app/core/management/commands/gerar_diagrama.py:911`, `:921`, `:799`; `app/core/portas_da_tela.py:130`.

## Os seis bloqueios do `ver_f4m`

| Item | Veredito na cópia |
|---|---|
| 1. Impacto | **Aberto [nao verificado].** O relato registra a colheita de `impacto2`. O DIFF pareado, o resultado por competência e a vinculação ao hash recomposto não vieram no dado. `app/docs/RELATO.md:647`, `:665`, `:18221`. |
| 2. p95 | **Aberto [nao verificado].** O comando existe e tem guarda de ensaio. O p95 comparativo não veio no dado. O tempo de `registrar_batida` é medido dentro de uma transação revertida, portanto exclui a lavra agendada em `on_commit`. Painel e fechamento da frota têm amostras próprias. `app/ponto/management/commands/medir_p95_juiz_unico.py:30`, `:54`, `:60`, `:89`, `:99`; `app/ponto/services/fechamento.py:1992`. |
| 3. `anotar` julga o antes obsoleto | **Parcial.** O cenário original usa a linha relida sob trava e o save seguinte captura seu próprio antes. A guarda de `retratar_batida` ainda consulta a instância do chamador antes da trava. Em memória, duas cópias vivas da mesma marca produziram duas trilhas e a segunda trocou o carimbo de 12h por 13h. O RED existente altera o `tipo` da cópia, e o teste de idempotência relê a linha antes de repetir. `app/ponto/registro_batida.py:284`, `:302`, `:315`; `app/ponto/signals.py:36`; `app/ponto/tests/test_juiz_unico_eventos.py:759`, `:769`; `app/ponto/tests/test_porta_batida.py:66`. |
| 4. Regularização como segundo escritor | **Curado no escopo auditado.** O lote chama `registrar_batida`, `anotar` e `apagar`. A trava dos donos antecede a verificação de disputa aberta. Os mutantes que devolvem o `save` e o `delete` diretos falharam por asserção. `app/chamados/services/regularizacao_ext.py:67`, `:104`, `:139`, `:157`; `app/ponto/tests/juiz_unico_eventos_mutantes.py:114`; `app/ponto/tests/test_juiz_unico_eventos.py:792`, `:805`. |
| 5. C6 em lote sem corte | **Curado no C6.** O singular e o lote passam `ate=agora`. A carga filtra por `timestamp <= ate`, e o C6 recorta o resultado por `data_turno`. O RED distingue um segundo antes da saída do instante exato. `app/chamados/juizes.py:451`; `app/chamados/services/carga_pergunta_viva.py:161`; `app/ponto/turnos.py:3002`, `:3163`; `app/ponto/tests/test_juiz_unico_eventos.py:815`. |
| 6. `par_completo` por recorte civil | **Curado no singular e na janela.** O singular encontra os dias pelos turnos que contêm as duas PKs. Ambos respeitam o instante informado. Os mutantes de recorte civil e de remoção do corte falharam por asserção. `app/ponto/turnos.py:2139`, `:2187`; `app/ponto/tests/juiz_unico_eventos_mutantes.py:129`; `app/ponto/tests/test_juiz_unico_eventos.py:831`, `:841`. |

## Dois defeitos de comportamento na árvore recomposta

- **Uma correção pode deixar uma competência sem lavra.** Reusei em memória o caso de dupla reivindicação do teste e movi a saída de 21h para 21h01. A PK continuou nos turnos de 23 e 24/10, que pertenciam a competências distintas. A porta entregou somente 24/10 e chamou somente a lavra de novembro. O mapa por PK sobrescreve o primeiro dia, e a assinatura empregada para detectar mudanças compara PKs e estado aberto. Mudar só o instante preserva essa assinatura. `app/ponto/tests/test_juiz_unico_eventos.py:282`; `app/ponto/turnos.py:2981`, `:3095`, `:3104`; `app/ponto/registro_batida.py:310`; `app/ponto/services/fechamento.py:1968`.
- **O encerramento direto e em lote leem batida posterior ao corte.** Em memória, com turno previsto 08h–17h, entrada às 08h e saída às 18h, às 17h59 tanto `dia_encerrado` como `dias_encerrados` responderam encerrado. Com a geometria cortada às 17h59, o veredito foi aberto. A variante de `CargaDaJanela` também carrega os turnos sem `ate`, e o painel consome essa resposta. `app/ponto/tests/test_juiz_unico_eventos.py:841`; `app/ponto/turnos.py:2052`, `:2115`, `:3179`; `app/core/services/painel_op.py:327`.

## Escritores, leitores e derivações

| Dado | Escritor → leitores |
|---|---|
| `Batida.colaborador`, `timestamp`, `tipo`, `origem`, `canal` e demais campos de criação | `registrar_batida` cria. `anotar` altera os campos autorizados, incluindo `timestamp`, `tipo`, aprovação, retratação, foto, justificativa e pergunta de origem. `apagar` exclui. A carga histórica lê o universo apurável pelo colaborador, instante e `retratada_em`. O censo AST de `app/` encontrou as escritas atribuídas a `Batida` na porta. `app/ponto/registro_batida.py:119`, `:174`, `:238`, `:304`, `:353`, `:415`, `:425`; `app/ponto/turnos.py:2896`, `:3002`; `app/core/censo_escritas.py:701`. |
| Versão anterior, dias afetados e projeções | `anotar` fornece `_batida_anterior_travada`, e o `pre_save` captura `_batida_anterior` quando necessário. O juiz escreve `_dias_salvamento`; o receiver de exclusão escreve `_dias_exclusao`. Núcleo, cartório e fechamento consomem os dias. O núcleo escreve `TurnoMaterializado`; o fechamento escreve o mensal e delega a lavra a `dia_pago`. `app/ponto/registro_batida.py:284`, `:369`; `app/ponto/signals.py:19`, `:36`, `:120`; `app/ponto/turnos.py:3112`; `app/ponto/nucleo.py:40`, `:61`; `app/ponto/services/fechamento.py:1051`, `:1245`, `:1300`; `app/ponto/services/dia_pago.py:394`. |
| `data_turno`, mapa por PK e estado da regularização | O pareador produz `data_turno`; a mesma carga produz o mapa para espelho, painel e adesão. A regularização lê ação, alvo e horário, chama a porta da batida e grava `batida_alvo`, `aplicada_em`, referências de entrada/saída e o estado do lote. `app/ponto/turnos.py:1951`, `:2981`, `:3060`; `app/ponto/services/espelho.py:471`; `app/core/services/painel_op.py:330`; `app/colaboradores/services/pos_vinculo.py:37`; `app/chamados/services/regularizacao_ext.py:127`, `:166`, `:192`, `:201`. |

O parecer por turno converge no mesmo pareador nesses caminhos. A dívida de juiz paralelo continua registrada em **102 sítios J, 65 escopos**, incluindo o degrau que deriva o dia civil de uma PK em `chamados/juizes.py`, no singular e no lote. O placar conserva a célula vermelha. Há ainda relógio fora da borda no `flip`, quando falta `TurnoMaterializado`, e no cartório acionado pelo signal, que lê o relógio novamente. `app/chamados/juizes.py:52`, `:202`; `app/ponto/tests/test_contract_no_batida_date.py:169`, `:497`, `:516`; `app/core/contratos_estruturais.py:225`; `app/ponto/services/flip_batida.py:54`; `app/ponto/signals.py:97`; `app/ponto/services/cartorio.py:2082`, `:2108`, `:2117`.

## REDs, exceções e catracas

- **`test_feriado_um_juiz.py:130/:138`.** O primeiro verifica a propagação das duas falhas de lavra e o rollback por meio da transação simulada. O segundo verifica que a marca restaura e que o mensal fica sem escrita fora do universo. Ambos substituem a carga histórica por `{}`, então nenhum detecta a perda de um dia julgado no save. O relógio do fechamento está fixado nos dois. Execução desses dois testes com Django **[nao verificado]**. `app/ponto/tests/test_feriado_um_juiz.py:130`, `:138`, `:163`, `:178`, `:221`, `:230`, `:243`, `:336`.
- **`test_porta_batida.py:85/:90`.** O primeiro exige a recusa de `canal`. O segundo exige que `timestamp` mude no banco, mas passa sem pedir ou verificar a lavra prometida no comentário. Os dois usam `_batida()`, que lê `timezone.now()` real. O selo estático passou porque o arquivo já consta da dívida de relógio. `app/ponto/tests/test_porta_batida.py:44`, `:85`, `:90`; `app/ponto/registro_batida.py:310`; `app/core/tests/testes_sem_relogio.txt:411`.
- **`test_contract_crons.py:227`.** O endereço correto é `app/chamados/tests/test_contract_crons.py:227`. Rodei a asserção em memória. Passou com a declaração e falhou citando `medir_p95_juiz_unico` ao retirar só essa chave. O teste cobre a declaração do comando. `app/config/crons.py:770`; `app/chamados/tests/test_contract_crons.py:214`, `:227`.
- **Exceções e mutantes.** O `except Exception` de registro foi movido para `_proteger_fechamento_por_evento`, que agora também protege o agendamento após exclusão. No fechamento, a captura existente passou a operar por dia. O `IntegrityError` da correção externa já existia no trecho antigo do anexo. Os nove mutantes F4n acessíveis em memória falharam por asserção. Os antigos `m2`, `m4` e `m5` pararam no `git show` antes do teste, portanto a mordida deles nesta cópia fica **[nao verificado]**. `app/ponto/registro_batida.py:200`, `:371`; `app/ponto/services/fechamento.py:1971`, `:1986`; `app/chamados/services/regularizacao_ext.py:156`; `app/ponto/tests/juiz_unico_eventos_mutantes.py:61`, `:83`, `:155`, `:162`, `:165`.
- **77/74 bate.** Rodei o censo do próprio teste sobre **788 arquivos**, sem ilegíveis. Deu **9 pareadores, 77 derivações, A1=6 e B1=74**. Os **35 testes** da catraca passaram em memória, incluindo identidades, composição e linhas. **ERRO-BOBO na outra catraca:** `test_registro_por_sitio` falhou por uma entrada `E` obsoleta em `_explicar_validada`. O registro espera `_tz.localtime(ts).date()` e o código atual usa limites por instante. O teste apontou zero sítios novos. `app/core/tests/test_medida_turno_do_par.py:31`, `:114`, `:513`, `:553`, `:569`; `app/ponto/tests/test_contract_no_batida_date.py:199`, `:536`; `app/chamados/services/explicador.py:76`.

## 04/12 09:25 · sessao d11c4d88dd6b · INVENTARIO-GERADOR · verificador · origem=Code

RESUMO: vermelho 1 | proximo: distinguir cabeçalho de obra de dado em tabela auxiliar e ampliar o selo para três colunas | onde: bin/placar_grade.py:93

1. **A c6d cura o vermelho original e introduz uma recusa indevida.** Na grade ou na foto da fixture, o delimitador inválido agora dá rc 75, stdout vazio e `sem fonte: <fonte>:6` no stderr. As saídas da rodada ficam intactas e a segunda tabela válida não encobre o erro. Os casos existentes de tabela interrompida e de auxiliar com duas colunas passaram em memória. A regressão aparece numa tabela auxiliar válida de três colunas com a linha de dados `| id | balde | dado |`. O gerador e o PLACAR saíram 0 na base e 75 na c6d, que apontou a linha seguinte como separador inválido. [bin/placar_grade.py:90](/home/ronald/codex_ws/b28c7198611cf7cc1d396b28b1a3fedd6b691bf0/bin/placar_grade.py:90) [bin/gerar_inventario.py:577](/home/ronald/codex_ws/b28c7198611cf7cc1d396b28b1a3fedd6b691bf0/bin/gerar_inventario.py:577) [bin/tests/test_inventario_gerador.sh:471](/home/ronald/codex_ws/b28c7198611cf7cc1d396b28b1a3fedd6b691bf0/bin/tests/test_inventario_gerador.sh:471) [bin/tests/test_inventario_gerador.sh:527](/home/ronald/codex_ws/b28c7198611cf7cc1d396b28b1a3fedd6b691bf0/bin/tests/test_inventario_gerador.sh:527)

2. **O caso novo falha pela regra certa na base e mata o mutante.** Executei a função do selo em memória, com armazenamento e trava simulados. A base reconstruída pelo delta, com os três hashes de blob conferidos, e o mutante que só remove o bloco de recusa falharam no mesmo `assert`. Grade e foto saíram 0 e alteraram a rodada. O PLACAR saiu 0 e gerou saída com duas obras lidas. A c6d passou nas três verificações. O selo de ponta a ponta em disco ficou [nao verificado]. [bin/placar_grade.py:93](/home/ronald/codex_ws/b28c7198611cf7cc1d396b28b1a3fedd6b691bf0/bin/placar_grade.py:93) [bin/tests/test_inventario_gerador.sh:494](/home/ronald/codex_ws/b28c7198611cf7cc1d396b28b1a3fedd6b691bf0/bin/tests/test_inventario_gerador.sh:494) [bin/tests/test_inventario_gerador.sh:524](/home/ronald/codex_ws/b28c7198611cf7cc1d396b28b1a3fedd6b691bf0/bin/tests/test_inventario_gerador.sh:524)

3. **Leitores.** Na GRADE-MESTRA da cópia, os sete cabeçalhos de obra têm delimitador válido. O `--conferir` saiu 0 com 469 obras e zero linhas não lidas. Em memória, `--placar` gerou a saída, `--cabecalho` reproduziu os mesmos bytes e a leitura atual da ESPINHA-E retornou 77 obras. O BACKLOG da cópia não tem linha com o prefixo `id | balde`. O gerador o indexa por ID fora do parser da grade, e o leitor próprio do BACKLOG-TOPO saiu 0 em memória. [app/docs/GRADE-MESTRA.md:35](/home/ronald/codex_ws/b28c7198611cf7cc1d396b28b1a3fedd6b691bf0/app/docs/GRADE-MESTRA.md:35) [bin/placar_grade.py:222](/home/ronald/codex_ws/b28c7198611cf7cc1d396b28b1a3fedd6b691bf0/bin/placar_grade.py:222) [bin/gerar_inventario.py:336](/home/ronald/codex_ws/b28c7198611cf7cc1d396b28b1a3fedd6b691bf0/bin/gerar_inventario.py:336) [bin/gerar_inventario.py:386](/home/ronald/codex_ws/b28c7198611cf7cc1d396b28b1a3fedd6b691bf0/bin/gerar_inventario.py:386) [bin/gerar_backlog_topo.py:11](/home/ronald/codex_ws/b28c7198611cf7cc1d396b28b1a3fedd6b691bf0/bin/gerar_backlog_topo.py:11)

   No `relato.sh`, o rc 75 do PLACAR sobre a grade atual vira rc 1 e interrompe o fluxo antes do gerador e da publicação. Com grade válida e foto inválida, o rc 75 vem do gerador e cai no ramo que registra `inventário retido` e segue. O selo de RELATO simula sucesso do PLACAR e, portanto, não cobre o primeiro caminho. Produção, a foto oficial de 17/11 e a publicação completa ficaram [nao verificado]. [bin/relato.sh:112](/home/ronald/codex_ws/b28c7198611cf7cc1d396b28b1a3fedd6b691bf0/bin/relato.sh:112) [bin/relato.sh:161](/home/ronald/codex_ws/b28c7198611cf7cc1d396b28b1a3fedd6b691bf0/bin/relato.sh:161) [bin/gerar_inventario.py:444](/home/ronald/codex_ws/b28c7198611cf7cc1d396b28b1a3fedd6b691bf0/bin/gerar_inventario.py:444) [bin/tests/test_inventario_gerador.sh:719](/home/ronald/codex_ws/b28c7198611cf7cc1d396b28b1a3fedd6b691bf0/bin/tests/test_inventario_gerador.sh:719)

4. **Contagem no delta.** Zero `try` novos e zero `except` novos. Zero palavras de remendo nas adições, na busca por `remendo`, `gambiarra`, `paliativo`, `provisório`, `contorno`, `hack`, `workaround`, `fallback`, `bypass`, `shim`, `TODO` e `FIXME`. [bin/placar_grade.py:70](/home/ronald/codex_ws/b28c7198611cf7cc1d396b28b1a3fedd6b691bf0/bin/placar_grade.py:70) [bin/gerar_inventario.py:337](/home/ronald/codex_ws/b28c7198611cf7cc1d396b28b1a3fedd6b691bf0/bin/gerar_inventario.py:337) [bin/tests/test_inventario_gerador.sh:494](/home/ronald/codex_ws/b28c7198611cf7cc1d396b28b1a3fedd6b691bf0/bin/tests/test_inventario_gerador.sh:494)

5. **JUIZ-FECHADA.** A função `fechada()` devolveu `False` para os três caminhos do delta. O selo tem zero correspondências com os 12 nomes protegidos, tanto na base reconstruída quanto na c6d. [bin/codex_pergunta.sh:278](/home/ronald/codex_ws/b28c7198611cf7cc1d396b28b1a3fedd6b691bf0/bin/codex_pergunta.sh:278) [bin/codex_pergunta.sh:332](/home/ronald/codex_ws/b28c7198611cf7cc1d396b28b1a3fedd6b691bf0/bin/codex_pergunta.sh:332)

## 04/12 09:20 · sessao 2c9dbdc32b66 · RAZAO-DA-SOBRA · construtor · origem=Code

C6 construída na cópia. O PDF e o calendário leem os abertos publicados pelo espelho. O zero gravado retira o aviso de turno aberto das linhas da competência e governa o carimbo automático do TXT, mesmo com um turno aberto na apuração online. O rodapé `Abertos` do calendário agrega o status D4, que também inclui dias em andamento. [r.md](/home/ronald/wt-codex-razao-da-sobra-181451/app/r.md:4) [nao verificado]

Os **4 REDs** falharam no HEAD por asserção e passaram na cura. Caíram os **7 mutantes locais** que retiravam a FT da tela/PDF ou do calendário, descartavam o gravado quando o online devolvia `None`, restauravam a derivação própria no PDF ou no calendário, ou faziam o carimbo do TXT voltar ao valor online no classificador ou na view. [Resultados por mutante](/home/ronald/wt-codex-razao-da-sobra-181451/app/r.md:19)

**Passaram 50 de 52 testes locais.** Os dois testes HTML da c5 pararam no import de `django.template`. A suíte integral e a certificação ficam com Code e opus. Produção e custo do calendário na frota **[nao verificado]**. [Pendências](/home/ronald/wt-codex-razao-da-sobra-181451/app/r.md:29) [nao verificado]

## 04/12 09:18 · sessao 05d55aafdfe2 · SUITE-POR-IMPACTO · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: Code conferir os REDs e registrar a c6 | onde: bin/tests/test_suite_impacto.py:183

A volta agora inclui contratos que citam o caminho do Python tocado. O mesmo gerador da cobertura registra esses vínculos no mapa v2. Leitores cujo alcance o texto não resolve entram conservadoramente para qualquer Python tocado, o que pode ampliar o recorte. Conferi os vínculos do PDF, do B5-j e da S5b. [bin/suite_impacto_mapa.py:56](/home/ronald/wt-codex-suite-por-impacto-075316/bin/suite_impacto_mapa.py:56) · [bin/suite_impacto.py:230](/home/ronald/wt-codex-suite-por-impacto-075316/bin/suite_impacto.py:230) [nao verificado]

- **RED de contratos AST.** Na base `3d8f885e4`, o seletor omitiu o leitor nos três casos, por caminho literal, varredura e `inspect.getsource`. O mutante que remove a inclusão dos vínculos de fonte reproduziu as três omissões. [bin/tests/test_suite_impacto.py:217](/home/ronald/wt-codex-suite-por-impacto-075316/bin/tests/test_suite_impacto.py:217) · [bin/suite_impacto.py:230](/home/ronald/wt-codex-suite-por-impacto-075316/bin/suite_impacto.py:230)
- **RED de memoização.** Um arquivo com `functools.lru_cache` ou `functools.cache` declarado em qualquer das versões passa a exigir `INTEIRA`. Na base e no mutante que apaga essa guarda, o teste voltou a receber um recorte. [bin/tests/test_suite_impacto.py:221](/home/ronald/wt-codex-suite-por-impacto-075316/bin/tests/test_suite_impacto.py:221) · [bin/suite_impacto.py:228](/home/ronald/wt-codex-suite-por-impacto-075316/bin/suite_impacto.py:228) [nao verificado]

Passaram 25 testes locais do seletor e da porta direta. A suíte inteira e a certificação seguem com Code e opus. [bin/tests/test_suite_impacto.py:183](/home/ronald/wt-codex-suite-por-impacto-075316/bin/tests/test_suite_impacto.py:183) · [bin/tests/test_suite_impacto.py:389](/home/ronald/wt-codex-suite-por-impacto-075316/bin/tests/test_suite_impacto.py:389) [nao verificado]

**Commit pendente.** O diff ficou na cópia de trabalho. A regra da volta veda `git commit` e a sandbox protege os metadados do Git. [nao verificado]

Corpo preparado para o registro da c6:

```text
A c6 cobre a seleção por impacto introduzida na c4 b0062d69c.
LEI-AKITA: origem=bin/suite_impacto_mapa.py:56, testemunha=app/relatorios/tests/test_pdf_nao_calcula.py:138, RED=bin/tests/test_suite_impacto.py:183, quem-mais-le=bin/vizinhos_da_volta.py:33 e bin/volta_intermediaria.sh:42, juizes novos=0, padrao=fitness function
```

## 04/12 09:13 · sessao 9a9969c0cb3e · INVENTARIO-GERADOR · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: registrar o commit com a linha LEI-AKITA | onde: bin/placar_grade.py:93

- **Cura.** O leitor comum do PLACAR e da ESPINHA-E encerra com `rc 75` ao encontrar um separador inválido em tabela de obras. O diagnóstico aponta arquivo e linha, e a rodada fica retida. [bin/placar_grade.py:93](/home/ronald/wt-codex-inventario-gerador-005059/bin/placar_grade.py:93) [bin/gerar_inventario.py:337](/home/ronald/wt-codex-inventario-gerador-005059/bin/gerar_inventario.py:337)
- **RED e mutante.** Na base `e10fbd962`, o novo selo falhou porque grade, foto e PLACAR aceitaram a segunda tabela com `rc 0`. Com a cura, os três devolveram `rc 75` e preservaram as saídas. O mutante removeu apenas o bloco de recusa em `bin/placar_grade.py:93` e reproduziu a aceitação parcial nas três entradas. [bin/tests/test_inventario_gerador.sh:494](/home/ronald/wt-codex-inventario-gerador-005059/bin/tests/test_inventario_gerador.sh:494)
- **Execução local.** Os selos do inventário e do PLACAR passaram, incluindo as quatro combinações da tabela auxiliar. A grade da cópia conferiu 469 obras e zero não lidas. Certificação pelo Code e pelo Opus [nao verificado]. [bin/tests/test_inventario_gerador.sh:471](/home/ronald/wt-codex-inventario-gerador-005059/bin/tests/test_inventario_gerador.sh:471) [bin/tests/test_placar_grade.sh:208](/home/ronald/wt-codex-inventario-gerador-005059/bin/tests/test_placar_grade.sh:208)

O commit ficou pendente pela proibição de `git commit` no brief e pela restrição de escrita no diretório Git. A linha usa `fonte unica` do glossário. [app/docs/GLOSSARIO.md:11](/home/ronald/wt-codex-inventario-gerador-005059/app/docs/GLOSSARIO.md:11) [nao verificado]

`LEI-AKITA: origem=bin/placar_grade.py:93, testemunha=bin/tests/test_inventario_gerador.sh:498, RED=bin/tests/test_inventario_gerador.sh:524, quem-mais-le=bin/gerar_inventario.py:337 / bin/relato.sh:112, juizes novos=0, padrao=fonte unica`

## 04/12 09:10 · sessao 484557234736 · RAMO2-HERANCA-VAO · leitura · origem=Code

RESUMO: achado 1 | proximo: levar ao opus a divergência da c21 em 21.600 s | onde: app/docs/CORTES.md:657

**DECIDIDO PELA LEI RAMO2-LEI-A-0303-0755: `< 6 h` para a herança entre pares no feriado.** Com 21.600 s, o vão por si só não transfere o segundo par para o feriado anterior. O aval de 04/12 às 08:30 reafirma o limite exclusivo. Na sonda da c21, a atribuição do dia permaneceu igual à do pai, mas a guarda converteu os 300 min pendentes em 300 min de HE100 feriado. (`app/docs/CORTES.md:657`, `app/docs/PROMPTS.md:3474`, `logs/RAMO2-HERANCA-VAO/prever_c21/r.md:9`)

### 1. Lei, cortes e avais

| Data | Texto literal e alcance |
|---|---|
| 25/11, 01:1x | **NOTURNO-A-DUAS-RESPOSTAS (2)** registra “heranca 0-6h e derivador paralelo pre-existente”. Descreve o comportamento encontrado e manda ler o juiz do turno. A expressão deixa a igualdade em aberto. `app/docs/PROMPTS.md:2928` |
| 27/11, 08:1x e 16:10 | **LEIS-MADRUGADA-2711-0825 (1)** manda corrigir “o motor sobrescrevendo o dia do juiz”. **RAMO2-HERANCA-VAO-2711-1610** libera o motor “para a heranca do vao de 6 h”. Os avais tratam da autoridade do dia e do escopo da obra. A igualdade fica sem operador explícito. `logs/AVAIS-1515/LEIS-MADRUGADA-2711-0825.txt:2`, `logs/AVAIS-1515/RAMO2-HERANCA-VAO-2711-1610.txt:1` |
| 27/11, 23:45 | **FERIADO-L097-HERANCA-D1 v2** diz “o par do dia D+1 que e FERIADO e que o vao de 6 h herda para o turno de D paga como feriado trabalhado”. Substitui o aval das 23:44 e determina o pagamento de um par já herdado. A expressão “vao de 6 h” é a candidata anterior mais próxima, mas deixa a condição de herança sem comparação explícita. `app/docs/PROMPTS.md:3186`, `app/docs/PROMPTS.md:3187`, `app/docs/RELATO.md:16949` |
| 03/12, 07:55 | **RAMO2-LEI-A-0303-0755** diz “intervalo menor que 6 h entre pares = mesma jornada”. Substitui expressamente o item (1) de **RESPOSTAS-0303-0640**. O exemplo de 240 + 300 min tem vão de **4 h**, das 02:00 às 06:00. `app/docs/CORTES.md:657` (`:656` na c21), `app/docs/CORTES.json:2475`, `logs/AVAIS-1515/RAMO2-LEI-A-0303-0755.txt:1`, `logs/RAMO2-HERANCA-VAO/portoes22/r.md:5` |
| 04/12, 05:45 e 08:30 | **CINCO-0412-0545 (1)** reafirma “vao < 6 h no feriado = mesma jornada no dia do inicio”. **RAMO2-1621-0412-0830**, o aval mais novo sobre o ponto, estende o escopo à guarda e repete “vao < 6 h no feriado = mesma jornada”. `logs/AVAIS-0303/cinco_0412_0545.txt:1`, `app/docs/PROMPTS.md:3462`, `app/docs/PROMPTS.md:3474` |

A **L-085** atribui ao dia de início a jornada já reconhecida. A **L-097** emendada manda pagar o feriado trabalhado pelo ciclo. O **PAR-PELO-TURNO-V2** substitui os dois cortes anteriores de 23/11 e trata de ancoragem, teto cadastral e separação com vão de 11 h ou mais. Essas regras deixam a igualdade em 6 h para o corte específico do feriado. A lápide da L-084 trata de pontualidade, e o glossário identifica quem responde pela decisão. (`app/docs/LEIS.md:115`, `app/docs/LEIS.md:117`, `app/docs/CORTES.md:640`, `app/docs/CORTES.md:641`, `app/docs/CORTES.md:644`, `app/docs/LAPIDES.md:183`, `app/docs/GLOSSARIO.md:11`)

### 2. Origem do `<= 6` e juiz de turno

- **MotorBase.** Ronald introduziu `0 <= _gap_h <= 6` em `14295177c`, em 29/07/2026 às 16:28, com a mensagem `regua semanal_44 ponta-a-ponta + fix FT por dia-jornada`. O commit cita a correção da cauda de sábado que caía como folga trabalhada no domingo. Aval específico de julho para a igualdade: **[nao verificado]**. O aval posterior **O93**, de 27/09, exige saída real do par anterior e registra a regra de julho como “periodo que comeca ate 6 h DEPOIS DA SAIDA do anterior herda o dia dele”. (`14295177c:app/ponto/motor_calculo_v2.py:375`, `14295177c:app/ponto/motor_calculo_v2.py:387`, `app/ponto/motor_calculo_v2.py:2610`, `app/docs/RELATO-ARQUIVO.md:6269`)
- **MotorTurnoPartido.** `git log -S '<= 6'` também encontra `789c2948e`, de 02/06/2026, cuja regra era `0 < gap_min <= 360`. O aval de 13/09, sob condição de DIFF zero, autorizou a troca pelo `data_turno` no commit `1296cfd43`, de 14/09. O comentário em `:3120` descreve a regra própria que saiu desse leitor. (`789c2948e:app/ponto/motor_calculo_v2.py:667`, `app/docs/TICKETS.md:1204`, `app/ponto/motor_calculo_v2.py:3120`)
- **Juiz de turno.** As buscas `-S '<= 6'` e `-S '_gap_h'` vieram vazias em `turnos.py`. `_data_do_turno` usa a data local e, quando cabe atribuir à véspera, usa os marcos e o envelope dela. O `<=` desse envelope compara a saída com um instante. Para pausa inferida por duração, o teto padrão é de **3 h** inclusivas. O juiz decide sem um limiar de vão de 6 h. (`app/ponto/turnos.py:229`, `app/ponto/turnos.py:285`, `app/ponto/turnos.py:301`, `app/ponto/turnos.py:382`, `app/ponto/turnos.py:413`, `app/ponto/turnos.py:1295`)

### 3. O que os testes afirmam [nao verificado]

- **`:346`** espera que o segundo par fique em **20/11 a 21.600 s** sem troca de vínculo, embora o juiz da fixture dê **21/11**. Com a troca de vínculo da fixture, o teste espera dois dias distintos. (`ce555608b:app/ponto/tests/test_ramo2_heranca_vao.py:343`, `ce555608b:app/ponto/tests/test_ramo2_heranca_vao.py:350`, `ce555608b:app/ponto/tests/test_ramo2_heranca_vao.py:364`)
- **`:827`** espera **20/11 a 21.600 s** e **21/11 a 21.601 s** quando se remove a saída de um dos pares no juízo. Os dois métodos testam o **dia atribuído** e não citam lei no corpo. O cabeçalho do arquivo cita a **L-085** para a virada de vínculo. O teste de pagamento com janela ativa cita a RAMO2-LEI-A e cobre **5 h e 7 h**. (`ce555608b:app/ponto/tests/test_ramo2_heranca_vao.py:827`, `ce555608b:app/ponto/tests/test_ramo2_heranca_vao.py:1`, `ce555608b:app/ponto/tests/test_ramo2_heranca_vao.py:103`, `logs/RAMO2-HERANCA-VAO/prever_c21/r.md:9`)

## 04/12 09:08 · sessao a1259aa43f8c · INVENTARIO-GERADOR · verificador · origem=Code

RESUMO: vermelho 1 | proximo: rejeitar separador inválido em tabela de obras e selar a retenção | onde: bin/placar_grade.py:92

1. **Guardas.** A c6b corrige a reabertura de `lista.md` e `nascentes.md`. A injeção de EIO devolveu rc 75, diagnóstico `sem fonte: <arquivo> (ilegivel)` e stdout vazio tanto em `--check` quanto em `--se-novo-deploy` com carimbo novo. As fontes obrigatórias ausentes têm diagnóstico próprio. Suíte e DIFF DP ausentes aparecem como `sem suite` e `sem DP`. A suíte inválida é rejeitada mesmo com carimbo repetido. [bin/gerar_inventario.py:107](/home/ronald/codex_ws/e10fbd9623b997b2485631f9ccfb635b21d42c6e/bin/gerar_inventario.py:107), [bin/gerar_inventario.py:573](/home/ronald/codex_ws/e10fbd9623b997b2485631f9ccfb635b21d42c6e/bin/gerar_inventario.py:573), [bin/tests/test_inventario_gerador.sh:239](/home/ronald/codex_ws/e10fbd9623b997b2485631f9ccfb635b21d42c6e/bin/tests/test_inventario_gerador.sh:239), [bin/tests/test_inventario_gerador.sh:290](/home/ronald/codex_ws/e10fbd9623b997b2485631f9ccfb635b21d42c6e/bin/tests/test_inventario_gerador.sh:290), [bin/tests/test_inventario_gerador.sh:344](/home/ronald/codex_ws/e10fbd9623b997b2485631f9ccfb635b21d42c6e/bin/tests/test_inventario_gerador.sh:344)

   **Bloqueio.** Em memória, troquei o primeiro `---` do separador de uma tabela ESPINHA-E por `x` e deixei uma segunda tabela ESPINHA-E válida. O leitor anterior devolveu rc 75. O atual descartou a primeira tabela inteira e aceitou a segunda, com zero `nao_lidas`. A entrada inválida pode, assim, produzir uma ESPINHA-E incompleta. [bin/placar_grade.py:89](/home/ronald/codex_ws/e10fbd9623b997b2485631f9ccfb635b21d42c6e/bin/placar_grade.py:89), [bin/placar_grade.py:104](/home/ronald/codex_ws/e10fbd9623b997b2485631f9ccfb635b21d42c6e/bin/placar_grade.py:104), [bin/gerar_inventario.py:336](/home/ronald/codex_ws/e10fbd9623b997b2485631f9ccfb635b21d42c6e/bin/gerar_inventario.py:336)

2. **Selos e mutantes.** Nas quatro combinações de modo e acervo, a reversão da leitura guardada e o mutante que deixa EIO escapar falharam com `OSError(EIO)`. O caso da tabela auxiliar passou nas quatro combinações de grade ou foto, com ou sem linha em branco. A reversão e o mutante sem a exigência de separador falharam nas quatro com rc 75 em `linhas: colunas=2`. Na cópia, `MODULOS` fornece 12 casos `AUS-*` ao censo de 64. Remover `AUSENCIA` do censo baixou o total a 52. O mutante `cadastro-como-lei` caiu pela divergência de categoria de `AUS-11`. O delta mostra as duas remoções do import `AUSENCIA`. A atribuição da inclusão em `MODULOS` à c6c fica [nao verificado]. [bin/tests/test_inventario_gerador.sh:455](/home/ronald/codex_ws/e10fbd9623b997b2485631f9ccfb635b21d42c6e/bin/tests/test_inventario_gerador.sh:455), [bin/tests/test_inventario_gerador.sh:471](/home/ronald/codex_ws/e10fbd9623b997b2485631f9ccfb635b21d42c6e/bin/tests/test_inventario_gerador.sh:471), [app/folha/tests/_inventario_bateria.py:7](/home/ronald/codex_ws/e10fbd9623b997b2485631f9ccfb635b21d42c6e/app/folha/tests/_inventario_bateria.py:7), [app/folha/tests/_inventario_c3_mutantes.py:14](/home/ronald/codex_ws/e10fbd9623b997b2485631f9ccfb635b21d42c6e/app/folha/tests/_inventario_c3_mutantes.py:14), [app/folha/tests/_inventario_c3_mutantes.py:149](/home/ronald/codex_ws/e10fbd9623b997b2485631f9ccfb635b21d42c6e/app/folha/tests/_inventario_c3_mutantes.py:149)

3. **Leitores.** Na grade da cópia, o PLACAR conferiu 469 obras e zero `nao_lidas`, com leitura idêntica à do leitor anterior. A regressão afeta PLACAR e ESPINHA-E pelo leitor comum. `relato.sh` retém o inventário se o gerador falhar. Quando o gerador aceita uma leitura parcial, a conferência MD/JSON do RELATO pode passar porque compara duas saídas da mesma leitura. [app/docs/GRADE-MESTRA.md:29](/home/ronald/codex_ws/e10fbd9623b997b2485631f9ccfb635b21d42c6e/app/docs/GRADE-MESTRA.md:29), [bin/placar_grade.py:234](/home/ronald/codex_ws/e10fbd9623b997b2485631f9ccfb635b21d42c6e/bin/placar_grade.py:234), [bin/gerar_inventario.py:443](/home/ronald/codex_ws/e10fbd9623b997b2485631f9ccfb635b21d42c6e/bin/gerar_inventario.py:443), [bin/relato.sh:132](/home/ronald/codex_ws/e10fbd9623b997b2485631f9ccfb635b21d42c6e/bin/relato.sh:132), [bin/relato.sh:160](/home/ronald/codex_ws/e10fbd9623b997b2485631f9ccfb635b21d42c6e/bin/relato.sh:160)

4. **Contagem no delta.** Zero `try` novos, zero `except` novos, zero ocorrências dos termos de remendo da LEI-AKITA. [CLAUDE.md:11](/home/ronald/codex_ws/e10fbd9623b997b2485631f9ccfb635b21d42c6e/CLAUDE.md:11), [bin/gerar_inventario.py:100](/home/ronald/codex_ws/e10fbd9623b997b2485631f9ccfb635b21d42c6e/bin/gerar_inventario.py:100), [bin/placar_grade.py:89](/home/ronald/codex_ws/e10fbd9623b997b2485631f9ccfb635b21d42c6e/bin/placar_grade.py:89), [bin/tests/test_inventario_gerador.sh:415](/home/ronald/codex_ws/e10fbd9623b997b2485631f9ccfb635b21d42c6e/bin/tests/test_inventario_gerador.sh:415)

5. **JUIZ-FECHADA.** Zero arquivos fechados entre os caminhos dos anexos. Executei `fechada()` também sobre as duas versões do selo. O texto reconstruído do pai bateu com o blob `4e18a592b` do anexo. [bin/codex_pergunta.sh:278](/home/ronald/codex_ws/e10fbd9623b997b2485631f9ccfb635b21d42c6e/bin/codex_pergunta.sh:278), [bin/codex_pergunta.sh:332](/home/ronald/codex_ws/e10fbd9623b997b2485631f9ccfb635b21d42c6e/bin/codex_pergunta.sh:332)

As sondas foram em memória e em leitura da cópia. O selo de ponta a ponta cria arquivos temporários. Sua reexecução, a foto oficial e a confirmação independente de `rc 0` e `cert 0` da pista 2 ficam [nao verificado]. [bin/tests/test_inventario_gerador.sh:5](/home/ronald/codex_ws/e10fbd9623b997b2485631f9ccfb635b21d42c6e/bin/tests/test_inventario_gerador.sh:5), [bin/gerar_inventario.py:353](/home/ronald/codex_ws/e10fbd9623b997b2485631f9ccfb635b21d42c6e/bin/gerar_inventario.py:353)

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

_10188 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
