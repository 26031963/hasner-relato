# CODEX-ESTADO

> Ultima resposta processada: **19/12/2026 12:01** · publicado em **19/12/2026 12:02** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 19/12 12:01 · sessao 463e5d165865 · ABONO-LE-O-CATALOGO · leitura · origem=Code

RESUMO: vermelho | leis 0 | proximo: sondar acervo e construir a8 a partir da MAIN | onde: app/escala/utils.py:1309

## 1. D2 — A trava exclusiva no cadastro é insuficiente

Há três caminhos para uma lavra inválida.

| Caminho | Consequência |
|---|---|
| Cadastro recém-criado em outro processo, enquanto o cron conserva o catálogo anterior por 60 segundos | `ausencia_efeito=None`, mesmo com cadastro e ausência válidos. `app/ponto/catalogo/ausencias.py:257-295`, `app/escala/utils.py:1312` |
| Inativação de tipo ainda sem referências, concorrente com o lançamento de ausência | A validação do lançamento pode passar antes da inativação, e o INSERT ocorrer depois. `app/ponto/services/ausencia.py:417-485,706,1998` |
| Falha de consulta ao catálogo vivo | O catálogo congelado pode voltar a fornecer SUPRIME parcial para `atraso` e `saida_antecipada`. `app/ponto/catalogo/ausencias.py:90-91,240-281` |

**O primeiro contraexemplo tem produtor de produção demonstrado.** O código `declaracao_acompanhante_sem_ab` já tem faixa declarada. O DP pode cadastrá-lo, lançar a ausência e outro processo julgá-la pelo cron `--apply`, ainda com a fotografia anterior do catálogo. A atribuição de `None` à grade chega à ata v6. `app/ponto/precedencia.py:64`, `app/ponto/views_tipos_ausencia.py:94`, `app/ponto/views.py:2637`, `app/config/crons.py:671`, `app/ponto/services/cartorio.py:814-815`.

Sua ocorrência efetiva em produção é [nao verificado].

### Contrato fechado da origem

1. **Cadastro.** `gravar_tipo_ausencia` valida o estado resultante, dentro da transação e sob `select_for_update` da linha existente de `TipoAusencia`. Recusa efeito fora das três escolhas, SUPRIME com `parcial=True`, inativação de tipo referenciado e retirada da flag parcial quando houver uso efetivamente parcial. A consulta de referências inclui todos os estados, inclusive rejeitados reversíveis. A resposta usa `AusenciaInvalida` e o aviso existente da tela. `app/ponto/services/ausencia.py:97-111,1495-1554,1987-2000`, `app/ponto/views_tipos_ausencia.py:63-66`.

2. **Admissão da ausência.** `criar_ausencia` e `editar_ausencia_registro` validam o tipo ativo pela mesma linha bloqueada, dentro da transação que persiste o registro. Aplicam a mesma validação da combinação efeito/parcial e a aceitação de minutos. A guarda antecipada baseada em cache deixa de ser a validação definitiva. Isso fecha a corrida entre a contagem de referências e o INSERT sem adquirir trava do julgamento. `app/ponto/services/ausencia.py:417-485,706,775-817`.

3. **Fotografia da grade.** `_marcar_ausencias` seleciona primeiro a cobertura aprovada e depois consulta uma única fotografia fresca do cadastro. Dessa fotografia saem efeito, rótulo e conjunto de parciais entregue a `cobre_parte_do_dia`. A seleção da cobertura já é independente da flag parcial. `app/ponto/turnos.py:2887-2918`, `app/escala/utils.py:1309-1335`.

4. **Catálogo.** Reutilizar `_do_banco` e `vigente` com modo de leitura fresca, sem cache nem substituição pelo catálogo congelado, para a fotografia da grade. Consulta vazia responde vazia. Erro de banco conserva seu tratamento como erro de infraestrutura. Os consumidores herdados conservam o modo atual de leitura. `app/ponto/catalogo/ausencias.py:240-295`.

A definição de uso efetivamente parcial já existe. É a combinação de tipo habilitado, ausência de um dia ou sem fim e `0 < minutos < 480`. É essa autoridade que protege a retirada da flag, inclusive quando a edição tenta desligá-la e selecionar SUPRIME no mesmo POST. `app/ponto/turnos.py:2656-2690`.

**Prova da suficiência:** com cadastro e admissão serializados pela mesma linha, a inativação precede o lançamento e este é recusado, ou o lançamento precede a inativação e esta encontra a referência. A fotografia posterior à seleção da cobertura resolve o código recém-cadastrado e evita combinar duas versões das flags. São extensões das autoridades existentes. `app/ponto/services/ausencia.py:97-111,706,817,1987-2000`, `app/ponto/turnos.py:2887-2918`.

Resta a condição de acervo descrita na seção 6.

## 2. Diff definitivo da a8 contra a MAIN

### Produção

| Arquivo::função | Contrato |
|---|---|
| `app/ponto/services/ausencia.py::gravar_tipo_ausencia` | Trava e valida o cadastro resultante antes de persistir. `:1987-2000` |
| `app/ponto/services/ausencia.py::criar_ausencia` | Valida o tipo ativo sob a trava da linha de cadastro antes de inserir. `:357,475-485,706` |
| `app/ponto/services/ausencia.py::editar_ausencia_registro` | Aplica a mesma validação antes de trocar tipo ou minutos do registro. `:767-817` |
| `app/ponto/views_tipos_ausencia.py::salvar_tipo_ausencia` | Converte a recusa do escritor em aviso simples pela resposta existente. `:57-96` |
| `app/ponto/catalogo/ausencias.py::_do_banco` | Permite leitura direta que propaga a falha de consulta. `:240-254` |
| `app/ponto/catalogo/ausencias.py::vigente` | Oferece fotografia fresca sem substituição pelo catálogo congelado para a grade. `:267-281` |
| `app/escala/utils.py::_marcar_ausencias` | Alimenta efeito e parcialidade pela mesma fotografia viva após selecionar a cobertura. `:1274,1309-1353` |
| `app/ponto/services/cartorio.py::REGRA_VERSOES` | Declara v6 com horizonte 2026-11. `:161-165` |
| `app/ponto/services/cartorio.py::impressao_insumos` | Inclui o efeito no hash a partir da v6. `:504-506,592-593` |
| `app/ponto/services/cartorio.py::ata_do_dia` | Transporta o efeito para a ata quando a versão habilita esse insumo. `:770,814-815` |
| `app/ponto/services/cartorio.py::_julgar_colab_corpo` | Conserva o percurso da MAIN e acrescenta somente o efeito à ata e à impressão nos dois ramos. `:1523,1534,1678,1744-1748` |
| `app/escala/services/leitor_celula.py::grade_da_celula` | Transporta o efeito lavrado para os leitores. `:566-567` |
| `app/ponto/services/dia_pago.py::por_dia_da_grade` | Deriva os três mapas pela ata, preservando a interpretação legada sem chave de efeito. `:399-444` |
| `app/ponto/services/dia_pago.py::previsto_zero_lavrado` | Exige prova positiva de zero em todo o recorte pela autoridade triestado. `:447-493` |
| `app/ponto/services/fechamento.py::recalcular_fechamento_mes` | Materializa os três mapas, dias previstos e incertos no mensal e no DiaPago. `:1323-1349,1463-1464,1523-1524` |
| `app/folha/causas.py::_afastado` | Reconhece jornada positiva suprimida e denominador exigível zerado na grade. `:28-38` |
| `app/folha/causas.py::_classificar_legado` e `_classificar_com_parcial` | Incorporam a causa afastado, preservando a precedência das órfãs. `:81-91,163-165` |
| `app/folha/export.py::prontidao` | Lê a fotografia ou os três mapas comuns, com precedência da rescisão. `:1241-1254,1265-1284` |
| `app/folha/retrato_folha.py::TIPO_POR_CAUSA` | Associa afastado à categoria existente. `:296` |
| `app/relatorios/cartao_pela_celula.py::_totais_da_lavratura`, `_rubricas_da_lavratura`, `folha_manda` | Entregam competência e recorte à prova do zero antes de publicar previsto zerado. `:143-167,338-342` |
| `app/templates/ponto/_fech_linha.html` | Exibe afastado na prontidão e na causa. `:6,37` |

A validação comum da combinação efeito/parcial deve permanecer no serviço de ausência e ser compartilhada pelos três escritores. `CLAUDE.md:11-27`.

### O que sai da a7

- `_erro_de_efeito`, `_recusar_efeito`, `_celulas_a_conferir`, `chain`, `_pulo_nb`, `_pulo_normal`, `_contar_pulo` e a publicação temporária exclusiva da conferência. Restaurar as guardas e contadores da MAIN. `app/ponto/services/cartorio.py:1323-1333,1429-1463,1481-1549,1653-1755,1830-1847`.
- `EfeitoAusenciaRecusado` e o tratamento em `julgar_celula`. `app/ponto/services/cartorio.py:1280,2593-2599`.
- Os acréscimos em `processar_cartorio::Command.handle`, `vigia_de_hora::rodar`, `furos_sem_cobranca::cobrar` e `chamados/services/cobrar_dia::cobrar_dia`. Esses arquivos voltam integralmente à MAIN. `app/ponto/management/commands/processar_cartorio.py:39,80-85`, `app/ponto/services/vigia_de_hora.py:142,185-195`, `app/ponto/services/furos_sem_cobranca.py:123-136`, `app/chamados/services/cobrar_dia.py:42-46`.

### Testes no diff contra a MAIN [nao verificado]

| Arquivo | Contrato |
|---|---|
| `app/ponto/tests/test_abono_le_catalogo.py` | Preservar relavra, idempotência, horizonte, aprovação, mensal e SUPRIME batido. Substituir `_provar_inativacao_recusa` e a prova de SUPRIME parcial pela recusa no POST de cadastro. `:102-168,172-215,217-311` |
| `app/ponto/tests/test_abono_a4_portas.py` | Preservar transição, entrega, 09 guardada e ausência de reabertura de cobrança. Reescrever provas de entregue sem par e completar status com cadastro válido. Acrescentar concorrência e POST Plano de Folgas. `:52-129,131,185-274` |
| `app/folha/tests/test_abono_le_catalogo.py` | Preservar a matriz D7, igualdade foto/vivo, causa e rótulos. `:56-144` |
| `app/relatorios/tests/test_lavratura_parcial.py` | Preservar as provas da lavratura e substituir o mock de desconhecido por escala e célula reais. `:140-237` |
| `app/ponto/tests/test_c7_razao_sobra_sem_banco.py` | Conservar o ajuste para v6. `:160-167` |
| `app/ponto/tests/test_o219_versao_da_regra.py` | Conservar a declaração v6. `:79-82` |
| `app/ponto/tests/test_os6_lastro_sem_banco.py` | Conservar o insumo `incluir_efeito` da função extraída. `:48` |
| `app/ponto/tests/test_selo_b5u_nunca_bateu_ve_ausencia.py` | Conservar o mutante que cega os dois insumos da cobertura. `:177` |
| `app/ponto/tests/test_x1_folga_sem_adesao.py` | Conservar o efeito como insumo da impressão. `:135,148` |

Apagar as provas exclusivas da recusa tardia em `test_abono_a4_portas.py:149,275,310`, `app/chamados/tests/test_cobrar_dia.py:112-138`, `app/ponto/tests/test_vigia_de_hora.py:132-179` e o stub correspondente em `app/ponto/tests/test_e4b_c5_sem_banco.py:1261-1266`. Destino pela L-111. `app/docs/LEIS.md:139`.

## 3. CENSO FECHADO

Escopo do censo estático: consumidores diretos do efeito, da parcialidade, do catálogo vivo, dos três mapas e da autoridade numérica que a a8 deixará de usar na prova do zero. Os sítios de produção, projeção e persistência estão referenciados pelas linhas da cópia fornecida.

leitores:

- app/ponto/catalogo/ausencias.py:250 (cadastro → catálogo vivo)
- app/ponto/catalogo/ausencias.py:285 (códigos válidos)
- app/ponto/catalogo/ausencias.py:294 (efeito)
- app/ponto/catalogo/ausencias.py:299 (rótulo)
- app/ponto/catalogo/ausencias.py:304 (choices)
- app/ponto/catalogo/ausencias.py:309 (tipos que abonam)
- app/ponto/catalogo/ausencias.py:315 (choices agrupadas)
- app/ponto/catalogo/ausencias.py:327 (tipos que bloqueiam)
- app/ponto/catalogo/ausencias.py:332 (tipos que descontam)
- app/ponto/catalogo/ausencias.py:357 (tipos parciais)
- app/ponto/catalogo/ausencias.py:385 (tipos médicos)
- app/ponto/catalogo/ausencias.py:426 (flag viva)
- app/ponto/catalogo/ausencias.py:433 (tipos em aberto)
- app/ponto/catalogo/ausencias.py:457 (conjunto vivo)
- app/ponto/catalogo/ausencias.py:192 (fim do tipo)
- app/chamados/services/declaracao_texto.py:180 (catálogo)
- app/ponto/services/atestados_lote.py:28 (catálogo)
- app/ponto/models.py:626 (efeito do tipo)
- app/ponto/models.py:630 (efeito do tipo)
- app/ponto/models.py:857 (efeito da ausência)
- app/ponto/status_dia.py:325 (efeito para o status)
- app/ponto/services/ausencia.py:270 (efeito na validação)
- app/ponto/services/ausencia.py:436 (parcialidade no lançamento)
- app/ponto/services/ausencia.py:786 (parcialidade na edição)
- app/ponto/services/ausencia.py:916 (efeito)
- app/ponto/services/dia_decidido.py:527 (efeito)
- app/ponto/services/efeito_ausencia.py:38 (parcialidade)
- app/ponto/services/efeito_ausencia.py:58 (efeito)
- app/ponto/services/credito_parcial.py:27 (parcialidade)
- app/ponto/services/vigia_ausencia_veredito.py:49 (parcialidade)
- app/ponto/services/vigia_ausencia.py:132 (tipos reconhecidos)
- app/ponto/services/vigia_ausencia.py:181 (divergência do catálogo)
- app/ponto/services/fechamento.py:934 (efeito da ausência)
- app/colaboradores/services/calendario.py:792 (efeito no calendário)
- app/ponto/turnos.py:2687 (juiz da parcialidade)
- app/ponto/turnos.py:2819 (alimentação da parcialidade)
- app/ponto/turnos.py:2824 (efeito da ausência)
- app/chamados/services/materializacao.py:86 (cobertura integral)
- app/api/views.py:1855 (parcialidade na API)
- app/ponto/views.py:2182 (parcialidade na tela)
- app/ponto/views.py:2409 (parcialidade na tela)
- app/ponto/views.py:2609 (parcialidade na resposta)
- app/ponto/views.py:2668 (parcialidade na resposta)
- app/ponto/views.py:2670 (parcialidade na resposta)
- app/ponto/views.py:2695 (parcialidade na resposta)
- app/ponto/views.py:2699 (parcialidade na tela)
- app/ponto/views.py:2795 (parcialidade na resposta)
- app/ponto/views.py:2799 (parcialidade na tela)
- app/ponto/views_tipos_ausencia.py:34 (efeito no cadastro)
- app/escala/utils.py:1309 (parcialidade candidata)
- app/escala/utils.py:1312 (efeito candidato)
- app/ponto/management/commands/ausencias_sem_efeito_na_celula.py:39 (diagnóstico de parcialidade)
- app/ponto/management/commands/ausencias_sem_efeito_na_celula.py:51 (diagnóstico de efeito)
- app/ponto/services/cartorio.py:592 (efeito na impressão)
- app/ponto/services/cartorio.py:814 (efeito na ata)
- app/ponto/services/cartorio.py:1433 (recusa que sai)
- app/ponto/services/cartorio.py:1534 (impressão NB)
- app/ponto/services/cartorio.py:1678 (impressão normal)
- app/escala/services/leitor_celula.py:566 (ata lavrada)
- app/ponto/services/dia_pago.py:430 (efeito lavrado)
- app/ponto/services/dia_pago.py:477 (mapas para prova do zero)
- app/ponto/services/dia_pago.py:553 (mapas para retrato)
- app/folha/causas.py:33 (SUPRIME com jornada positiva)
- app/folha/causas.py:37 (mapas para causa)
- app/folha/export.py:1272 (mapas para prontidão)
- app/folha/porta_export.py:145 (mapas para conferência)
- app/ponto/services/fechamento.py:1323 (mapas do mensal)
- app/relatorios/cartao_pela_celula.py:166 (prova do zero)
- app/ponto/services/espelho.py:1367 (projeção da lavratura)
- app/relatorios/pdf_espelho.py:240 (cartão parcial)
- app/escala/regua_defesa.py:357 (previsto numérico)
- app/escala/services/previsto_cego.py:111 (previsto numérico)
- app/escala/services/leitor_celula.py:539 (previsto numérico)
- app/escala/folgas.py:744 (previsto numérico)
- app/ponto/calculador/periodo.py:515 (previsto numérico)
- app/ponto/calculador/alimentacao.py:604 (previsto numérico)
- app/ponto/models.py:900 (previsto numérico)
- app/ponto/services/espelho.py:1214 (previsto numérico)
- app/ponto/services/espelho.py:1341 (previsto numérico)
- app/ponto/motor_calculo_v2.py:1425 (previsto numérico)
- app/folha/export.py:1070 (previsto numérico)
- app/folha/porta_export.py:589 (previsto numérico)
- app/ponto/management/commands/diff_calculador.py:515 (diagnóstico numérico)
- app/ponto/management/commands/e6_piso_autopsia.py:124 (diagnóstico numérico)
- app/ponto/services/dia_pago.py:492 (prova numérica da a7 que sai)

escritores:

- app/ponto/services/ausencia.py:1998 (edição operacional do tipo)
- app/ponto/services/ausencia.py:2000 (criação operacional do tipo)
- app/ponto/services/ausencia.py:706 (inserção da ausência)
- app/ponto/services/ausencia.py:817 (edição da ausência)
- app/ponto/models.py:1281 (invalidação local do cache)
- app/ponto/migrations/0052_seed_tipoausencia.py:33 (semeadura histórica)
- app/ponto/migrations/0052_seed_tipoausencia.py:42 (reversão histórica)
- app/ponto/migrations/0062_fim_dos_17_tipos.py:51 (alteração histórica)
- app/ponto/migrations/0062_fim_dos_17_tipos.py:54 (alteração histórica)
- app/ponto/migrations/0062_fim_dos_17_tipos.py:62 (alteração histórica)
- app/ponto/migrations/0063_atestado_aceita_horas.py:20 (flag histórica)
- app/ponto/migrations/0063_atestado_aceita_horas.py:24 (reversão histórica)
- app/escala/utils.py:1335 (efeito na grade candidata)
- app/escala/utils.py:1353 (cobertura parcial candidata)
- app/ponto/services/cartorio.py:815 (efeito na ata)
- app/ponto/services/cartorio.py:593 (efeito na impressão)
- app/ponto/services/cartorio.py:1587 (lavra NB)
- app/ponto/services/cartorio.py:2276 (lavra normal)
- app/ponto/portas/celula.py:1698 (ata com veredito humano)
- app/ponto/portas/celula.py:1725 (ata com veredito ordinário)
- app/ponto/portas/celula.py:1829 (impressão persistida)
- app/ponto/portas/celula.py:1835 (persistência da lavra)
- app/escala/services/leitor_celula.py:567 (projeção da ata)
- app/ponto/services/fechamento.py:1324 (abono mensal)
- app/ponto/services/fechamento.py:1326 (realizado mensal)
- app/ponto/services/fechamento.py:1342 (causa mensal)
- app/ponto/services/fechamento.py:1345 (previsto mensal)
- app/ponto/services/fechamento.py:1387 (persistência mensal)
- app/ponto/services/fechamento.py:1463 (alimentação do DiaPago)
- app/ponto/services/fechamento.py:1523 (alimentação do DiaPago)
- app/ponto/services/dia_pago.py:319 (lavratura diária)
- app/ponto/services/dia_pago.py:394 (lavratura)
- app/ponto/services/dia_pago.py:565 (retrato diário)
- app/ponto/services/dia_pago.py:627 (retrato mensal)

A porta operacional do cadastro continua sendo uma, com dois sítios de persistência. `app/core/portas.py:492`, `app/ponto/services/ausencia.py:1998-2000`.

### Alcance das portas de ausência

A admissão pelo DP, pelo colaborador web, pela API, por férias e pelos produtores internos converge no escritor canônico. A edição de registro converge no segundo sítio da mesma família. Isso justifica fechar a concorrência nesses serviços. `app/ponto/views.py:2637,2772,3053`, `app/api/views.py:1792`, `app/ponto/services/ausencia.py:762,1615-1620`, `app/ponto/services/veredito_celula.py:505`, `app/ponto/services/checar_ausencia.py:46`.

## 4. REDs pelas portas de produção

**R1 — POST criar/editar tipo.**

- Criar SUPRIME parcial → aviso, zero tipos criados.
- Inativar tipo utilizado, inclusive pendente ou rejeitado reversível → aviso, tipo conservado.
- Trocar DESCONTA parcial para SUPRIME desligando `parcial` no mesmo POST, com uso de 60 minutos → aviso, ata e ausência conservadas.
- Controle positivo, alteração válida DESCONTA integral → SUPRIME integral → gravação permitida e relavra pela impressão.

`app/ponto/views_tipos_ausencia.py:57-96`, `app/ponto/services/ausencia.py:1495-1554,1987-2000`, `app/ponto/tests/test_abono_le_catalogo.py:133-215`.

**R2 — POST de ausência concorrente com edição do tipo, seguido do lote real.**

Em duas transações, testar as duas ordens de aquisição da linha do cadastro. Se a ausência ganha primeiro, a inativação é recusada. Se a inativação ganha primeiro, o lançamento é recusado. Repetir com edição de ausência existente. `app/ponto/services/ausencia.py:475-485,706,812-817,1998`.

Aquecer o catálogo do processo julgador antes de um código novo nascer no outro processo. Cadastrar ABONA, lançar ausência integral aprovada e rodar `processar_cartorio --apply`. Para plantão de 660 minutos sem batida, exigir ata ABONA e previsto/abono 660/660. Após edição válida para SUPRIME, exigir 0/0. `app/ponto/services/dia_pago.py:427-443`, `app/ponto/management/commands/processar_cartorio.py:70`, `app/config/crons.py:671`.

**R3 — POST Plano de Folgas.**

Após a tentativa recusada de inativação, retirar pela tela uma folga sobre ausência ABONA integral. Exigir sucesso da operação, folga retirada, relavra válida e previsto/abono 660/660. Exercitar as duas entradas da tela. `app/escala/urls.py:9-10`, `app/escala/views_plano_folgas.py:135,182,245-254`, `app/escala/folgas.py:393-409`, `app/ponto/portas/celula.py:547-563`.

**R4 — Cartão parcial pela porta real.**

| Caso | Resposta exigida |
|---|---|
| SUPRIME lavrado, 240 minutos trabalhados | Previsto 0 h, trabalhadas 4 h, saldo +4 h |
| SUPRIME e plantão de 660 minutos sem DiaPago | Projeção `None`, resumo conserva 11 h |
| SUPRIME e folga conhecida sem DiaPago | Projeção `0.0` |
| SUPRIME e 12x36 sem âncora nem foto | Projeção `None` |
| SUPRIME e `CelulaDia.trabalha=None` | Projeção `None` |
| Linha diária sem ata ou ata legada | Projeção `None` |

[truncado em 20000 de 26896 caracteres]

## 19/12 11:56 · sessao 4ba9285d5104 · - · - · origem=Ronald (tmux)

**Contrato do diff de produção contra a MAIN**

- `app/ponto/services/cartorio.py::impressao_insumos`, `ata_do_dia`, `_julgar_colab_corpo` e `REGRA_VERSOES` conservam somente o transporte e a impressão do efeito a partir da v6, nos dois ramos. Restaurar laços, guardas, contadores e ordem da MAIN. `cartorio.py:165,592-593,770,814-815,1523,1534,1678,1744-1748`.
- `app/ponto/services/fechamento.py::recalcular_fechamento_mes` materializa os três mapas, dias previstos e incertos pelo derivador comum. `fechamento.py:1323-1326,1342-1349,1463-1464,1523-1524`.
- `app/folha/causas.py::_afastado`, `_classificar_legado`, `_classificar_com_parcial` classificam afastamento perante SUPRIME de jornada positiva com denominador zerado, preservando precedência de órfãs. `causas.py:28-38,81-91,163-165`.
- `app/folha/export.py::prontidao` lê a foto gravada ou os mesmos mapas usados pelo mensal, com rescisão prioritária e afastamento de denominador zero. `export.py:1243-1254,1265-1284`.
- `app/folha/retrato_folha.py:296` mapeia afastado para `TIPO_SEM_CAUSA` e `app/templates/ponto/_fech_linha.html:6,37` mostra afastado.
- Restaurar `Command.handle` em `processar_cartorio.py:39,80-82`, `rodar` em `vigia_de_hora.py:142,185-195`, `cobrar` em `furos_sem_cobranca.py:123-136`, `cobrar_dia` em `chamados/services/cobrar_dia.py:42-46`, e `julgar_celula` em `cartorio.py:2596-2597`. Eliminar classe da recusa e todos os tratamentos especializados.

**Censo do efeito lavrado e mapas**

leitores:

- app/ponto/services/cartorio.py:592 (efeito na impressão)
- app/ponto/services/cartorio.py:814 (efeito da grade)
- app/ponto/services/cartorio.py:1534 (ata no ramo NB)
- app/ponto/services/cartorio.py:1678 (ata no ramo normal)
- app/escala/services/leitor_celula.py:566 (ata na grade)
- app/ponto/services/dia_pago.py:430 (efeito/legado)
- app/folha/causas.py:33 (SUPRIME com previsto positivo)
- app/folha/causas.py:37 (mapas para causa)
- app/folha/export.py:1272 (mapas para prontidão)
- app/folha/porta_export.py:145 (conferência)
- app/ponto/services/fechamento.py:1323 (mapas do mensal)
- app/ponto/services/dia_pago.py:477 (mapas para prova do zero)
- app/ponto/services/dia_pago.py:553 (mapas para retrato)
- app/relatorios/cartao_pela_celula.py:166 (prova do zero)

escritores:

- app/escala/utils.py:1335 (efeito na grade)
- app/ponto/services/cartorio.py:815 (efeito na ata)
- app/ponto/services/cartorio.py:593 (efeito na impressão)
- app/ponto/services/cartorio.py:1587 (lavra NB)
- app/ponto/services/cartorio.py:2276 (lavra normal)
- app/ponto/portas/celula.py:1698 (ata com veredito humano)
- app/ponto/portas/celula.py:1725 (ata com veredito ordinário)
- app/ponto/portas/celula.py:1829 (grava impressão)
- app/ponto/portas/celula.py:1835 (persiste lavra)
- app/escala/services/leitor_celula.py:567 (transporte ata → grade)
- app/ponto/services/fechamento.py:1324 (abono mensal)
- app/ponto/services/fechamento.py:1326 (real mensal)
- app/ponto/services/fechamento.py:1345 (previsto mensal)
- app/ponto/services/fechamento.py:1387 (persiste mensal)
- app/ponto/services/fechamento.py:1463 (entrega mapas ao DiaPago)
- app/ponto/services/fechamento.py:1523 (entrega mapas ao DiaPago)

**REDs**

- POST de cadastro, lançamento e edição intercalados com lote `processar_cartorio --apply`. Com ABONA integral e 660 previstos sem batida, exigir 660 previstos e 660 abonados. Após edição válida para SUPRIME, exigir 0/0. Tentativa de tornar inválido devolve aviso de cadastro. `app/ponto/tests/test_abono_le_catalogo.py:58-83,133-168`, `app/config/crons.py:671`.
- POST Plano de Folgas após tentativa recusada de inativação. Remover folga, exigir ato gravado, relavra, efeito válido e 660/660 para ABONA integral, ou 0/0 para SUPRIME. `app/escala/urls.py:9-10`, `app/escala/views_plano_folgas.py:245-254`, `app/escala/folgas.py:393-409`.
- Lote v5 → unidade v6 → lote v6, 1320/1320 → 660/660 → 0/0, segunda passada `carimbadas=0`, igualdade das atas e linhas. Guarda integral da 09 e chamada sem fato novo sem reabertura. `app/ponto/tests/test_abono_a4_portas.py:52-129,185-212`.
- Matriz da prontidão e igualdade com foto, abrangendo órfãs, folgas, falta literal, abono parcial, HE com cap diário e afastamento. `app/folha/tests/test_abono_le_catalogo.py:56-144`.

**Testes a remover ou adaptar** [nao verificado]

Remover provas exclusivas da recusa tardia. `app/chamados/tests/test_cobrar_dia.py:112`, `app/ponto/tests/test_vigia_de_hora.py:132`, `app/ponto/tests/test_e4b_c5_sem_banco.py:1261-1266`, `app/ponto/tests/test_abono_a4_portas.py:149,275,310`.

Migrar provas à origem em `app/ponto/tests/test_abono_le_catalogo.py:172-215`. Preservar as guardas de entregue sem par e completar status com cadastro válido em `app/ponto/tests/test_abono_a4_portas.py:215,250`. Preservar ajustes de C7, O219, OS6, B5u e folga sem adesão. `app/ponto/tests/test_c7_razao_sobra_sem_banco.py:160-167`, `test_o219_versao_da_regra.py:79-82`, `test_os6_lastro_sem_banco.py:48`, `test_selo_b5u_nunca_bateu_ve_ausencia.py:177`, `test_x1_folga_sem_adesao.py:135,148`. Catraca com declaração e tetos 24/1 preservados. `app/core/tests/test_tripwire_contagem_de_pendencia.py:134,145-146`.

Execução dos REDs e inteiras [nao verificado]. Nenhum arquivo escrito.

## 19/12 11:56 · sessao 7513bc5335d3 · - · - · origem=Ronald (tmux)

**D2 permanece vermelho com a trava exclusiva em `gravar_tipo_ausencia`.**

- `None` chega à grade quando um processo conserva fotografia anterior ao cadastro de um código que possui faixa declarada, enquanto outro cadastra e lança a ausência. `app/ponto/catalogo/ausencias.py:257-295`, `app/ponto/precedencia.py:64`, `app/ponto/views.py:2637`, `app/escala/utils.py:1312`.
- O lançamento pode aceitar um tipo inativado enquanto ainda não tinha referências, pelo cache ou pela concorrência entre validação e INSERT. `app/ponto/services/ausencia.py:419-436,475-485,706,1998`.
- O fallback congelado admite SUPRIME parcial para atraso e saída antecipada, inclusive quando a consulta ao banco lança exceção. `app/ponto/catalogo/ausencias.py:90-91,240-281`.

**Contrato da cura.** Serializar cadastro e admissão/edição de ausências com a trava ORM existente na linha de `TipoAusencia`, dentro da transação de persistência. Validar o cadastro e o uso pela leitura fresca sob essa trava. Na grade, selecionar primeiro a cobertura aprovada, depois consultar uma fotografia fresca do catálogo, sem fallback, e alimentar os dois juízes pela mesma fotografia. A seleção da cobertura ordena por data/pk e não depende de parcialidade. `app/ponto/services/ausencia.py:97-111,419-438,475-485,780-786,817,1987-2000`, `app/ponto/turnos.py:2887-2918`, `app/escala/utils.py:1309-1313`.

O escritor do cadastro impede SUPRIME com `parcial=True`, inativação de tipo utilizado e desligamento da flag quando existir ausência efetivamente parcial. A classificação exige tipo parcial, ausência de um dia ou sem fim e `0 < minutos < 480`. `app/ponto/turnos.py:2670-2690`. Incluir os rejeitados reversíveis na verificação. `app/ponto/services/ausencia.py:1495-1554`.

O cadastro legado ativo precisa ser saneado antes de liberar a relavra ou ter a entrada de novas ausências inválidas recusada até essa correção. A semente admite as duas configurações inválidas. `app/ponto/migrations/0052_seed_tipoausencia.py:12-13`. Situação atual em produção [nao verificado].

Censo completo das chamadas consultadas e dos escritores operacionais encaminhado ao agente principal.

## 19/12 11:54 · sessao 899b4327ec82 · - · - · origem=Ronald (tmux)

D4 fechado por leitura estática.

- Preservar a prova existente sobre todas as linhas diárias, exigindo ata SUPRIME, pelo derivador único. `app/ponto/services/dia_pago.py:459-479`.
- Nas datas sem linha, consultar `_fora(colab)(data, ata).fora_vinculo`. Se dentro do vínculo, selecionar `esc = vinculo_do_dia(colab.pk, data, escalas, celulas=celulas)` e exigir `esc.eh_dia_trabalho(data, celulas=celulas, folgas=folgas, feriados=feriados) is False`. `app/escala/services/leitor_celula.py:38-65`, `app/escala/alimentacao.py:240-298`, `app/escala/models.py:1216-1244`.
- Folga conhecida ou exclusão comprovada contribui para provar zero. Trabalho, fase desconhecida, escala ausente ou geradora inválida conservam a projeção `None`. Apenas a prova integral permite publicar `0.0`. `app/relatorios/cartao_pela_celula.py:162-167,194-204`.
- Reutilizar `feriados_do_colab` para alimentação completa, evitando consultas por data. `app/core/feriados.py:135-167`.

RED pela porta real `_coletar_dados_espelho(..., origem=ORIGEM_RESCISAO)`, verificando também `espelho_do_colab(...)['totais_da_folha']['horas_previstas']`. Plantão ausente da lavratura com 660 minutos mantém resumo de 11 horas. Fase desconhecida e célula `trabalha=None` mantêm projeção `None`. Folga conhecida permite zero. SUPRIME lavrado com 240 minutos trabalhados produz previsto 0, trabalhadas 4 e saldo +4 horas. `app/relatorios/pdf_espelho.py:240-247`, `app/ponto/services/espelho.py:1337-1372,1393`, `app/relatorios/tests/test_lavratura_parcial.py:140-237`.

Censo e referências adicionais enviados ao agente principal. Execução e ocorrência desses cenários em produção [nao verificado].

## 19/12 11:52 · sessao 3f6750de47bf · MOTOR-VIRA-FATIA-V4-1912-1150 · verificador · origem=Code

RESUMO: verde | proximo: registrar o aval V4 e atualizar os contratos | onde: app/docs/RELATO.md:2, app/docs/CORTES.md:746,749-751

## DIVERGÊNCIAS

Nenhuma encontrada nos trechos alterados. A V4 corrige integralmente o alcance do portão exigido pelas três conferências. (`x_1_aval.txt:1-2`, `app/docs/RELATO.md:2-6`)

## 1. As cinco correções

| Correção pedida | Resultado | Prova |
|---|---|---|
| Dois pares de 29/11 | Entrou | `x_1_aval.txt:2`, `app/docs/CORTES.md:751` |
| Precisão de 1626,6 e 1755,6 min | Entrou | `x_1_aval.txt:5`, `app/docs/RELATO.md:49` |
| Construção em arquivos livres | Entrou | `x_1_aval.txt:4`, `.claude/skills/raias-e-pouso/SKILL.md:36-40` |
| Inclusão de 22/11 | Entrou | `x_1_aval.txt:2`, `app/docs/CORTES.md:736` |
| Col129 em 02/11 | Entrou | `x_1_aval.txt:2`, `app/docs/RELATO.md:2,10278` |

**5/5 correções atendidas.**

## 2. Alcance literal do portão

| Caso | Cobertura pela V4 | Fundamento |
|---|---|---|
| Dez pares dos domingos das comps 11 e 12, incluindo 22/11 e ambos de 29/11 | Integral | `CORTES.md:736,751` |
| Col129 em 02/11, segunda-feira | Expressamente abrangido por «qualquer dia da semana» | `RELATO.md:2,10278` |
| Col129 em 11/10 | Integral | `CORTES.md:749` |
| Col155 em 04/10 e 18/10 | Integral | `CORTES.md:749` |
| Col879 em 16/10 | Expresso | `CORTES.md:795` |
| Col988 em 16/10 e 29/10 | Ambos abrangidos pela referência ao colaborador sem restrição de data | `RELATO.md:58` |

Todos estão cobertos por `x_1_aval.txt:2`. As referências abreviadas pertencem a `app/docs/`.

**Nenhum dos 14 pares exigidos pelo corte fica de fora pela letra.** A referência ao conjunto inteiro também abrange os pares cujas chaves nominais ainda estão [nao verificado]. (`app/docs/CORTES.md:749`, `app/docs/RELATO.md:10278`)

Quanto ao inventário mais amplo de x_5, col924, col934 e os demais complementos precisam ter seus destinos individualizados no contrato. O aval proíbe expressamente o desaparecimento de qualquer caso e exige seu destino no BACKLOG. (`x_1_aval.txt:5,7`, `app/docs/RELATO.md:58`, `app/docs/BACKLOG.md:2552`)

## 3. Veracidade dos trechos alterados

- **RELATO:2 correto.** É precisamente a lei das 11:45 que devolveu a V3 pela ausência de col129 em 02/11. (`app/docs/RELATO.md:2`)
- **Cinco correções de três conferências correto.** Três às 11:20, uma às 11:39 e uma às 11:45. (`app/docs/RELATO.md:2,3,6`)
- **Fonte do portão correta.** O corte MOTOR-1N-ALCANCE-E-DOBRA estabelece os onze pares como casos de origem e PRONTO, acrescentando os três domingos da competência 10. (`app/docs/CORTES.md:749`)

## NOTAS para o contrato

- Completar as chaves nominais e os resultados pela regra de todos os casos de origem, conforme CASO-DE-ORIGEM-1812-0825. (`app/docs/CORTES.md:746`)
- Preservar col924, col934, os complementos estruturais, os REDs dos verificadores e os inventários adicionais do x_5. (`app/docs/RELATO.md:58`, `app/docs/BACKLOG.md:1928,2552`, `x_1_aval.txt:2,5,7`)
- Manter os destinos próprios de col451, col302 e col992 na lista do admin, F7c e B3 na INTERVALO e A9 na matriz da DIA. (`app/docs/CORTES.md:736`, `app/docs/RELATO.md:1429,1486`, `app/docs/LEIS.md:156`)
- Registrar os 180 min de intrajornada da comp 10 e qualificar os 472 min de col988 como resíduo de HE sem decisão da candidata t10. (`app/docs/RELATO.md:49,58`)
- Preservar o DIFF 10–12, a exceção da dobra devida pelo ciclo e a proteção da competência 09. (`app/docs/CORTES.md:743,749-751`)
- Reapontar as dependências do comboio encerrado. (`app/docs/BACKLOG.md:1928,2552`, `x_1_aval.txt:4,6`)
- Impacto individual da comp 12, impacto integral do encerramento e entrega efetiva da lista ao DP [nao verificado]. O próprio aval exige a medição e o encaminhamento. (`x_1_aval.txt:5`)

**Veredito:** V4 verde para registro, com as notas acima incorporadas ao contrato. (`app/docs/RELATO.md:2`, `app/docs/CORTES.md:746,749-751`)

Identidade Git da cópia [nao verificado]. A conferência foi realizada exclusivamente por leitura.

## 19/12 11:50 · sessao 0c094b20c365 · MOTOR-LE-O-TURNO · leitura · origem=Code

RESUMO: vermelho | proximo: corrigir o texto e reconferir | onde: app/docs/RELATO.md:1-5, app/docs/CORTES.md:735

**O portão está corrigido.** Col129 em 02/11 entrou, completando os 11 pares do HJ-026, além dos três domingos da competência 10. (`app/docs/CORTES.md:736,746,749-751`, `app/docs/RELATO.md:10275`)

## DIVERGÊNCIAS

**1. Cabeçalho desatualizado.** Foram cinco correções em três conferências. (`app/docs/RELATO.md:1,2,5`)

Substituir por:

> incorporadas as 5 correcoes das tres conferencias.

**2. Fundamentação e ponteiro do C9 imprecisos.** O C9 consulta o histórico na linha 68. A linha 69 extrai o dia julgado. O turno vivo possui montagem própria, relevante para a segunda classe de bloqueios. A classificação como «degrau 2 da escada» está [nao verificado]. (`app/ponto/services/teto_na_lista.py:68-69`, `app/ponto/turnos.py:2280-2312`)

Substituir a fundamentação por:

> Corte de codigo: verif_n1v e verif_n1y barram as mesmas duas classes (borda da competencia e turno vivo). Espelho e fechamento alimentam o motor com janelas de celulas diferentes, C9 consulta o historico e o turno vivo monta marcos e papeis proprios. A entrada unica pertence a celula turno/marcos da DIA-DA-BATIDA-JUIZ-UNICO.

(`app/docs/RELATO.md:1354,1499`, `app/ponto/services/espelho.py:1107-1109`, `app/ponto/services/fechamento.py:819,840-841`, `app/ponto/services/teto_na_lista.py:68-69`, `app/ponto/turnos.py:2280-2312`, `app/core/contratos_estruturais.py:225-231`)

**3. Referência textual do item 1 inexata.** A expressão indicada, «dez pares de domingo», não é a redação localizada no registro. (`app/docs/RELATO.md:10275`)

Substituir o ponteiro por:

> app/docs/RELATO.md:10275

**4. IMPACTO com rotulagem incompleta.** Os 472 minutos de col988 são resíduos de HE sem decisão na candidata t10. A LEI-AKITA 8 exige identificar o que cada medida representa. (`CLAUDE.md:29-30`, `app/docs/RELATO.md:57`)

Substituir o trecho de impacto por:

> IMPACTO MEDIDO: no recorte de col129 e col155, 2 colabs, 1626,6 min trabalhados, 1755,6 noturnos e 180 de intrajornada na comp 10; 1728 min de dobra de feriado na comp 11 (RELATO:48). Col988: 472 min residuais de HE sem decisao na candidata t10 (RELATO:57). Os dias 22/11 e 29/11 integram os 2404 min coletivos de antecipacao da sonda de 17/12 (CORTES:736).

**5. Prazo da medida de impacto.** O LACO-MEDE-IMPACTO exige medir pela função real antes de decidir reduzir ou redesenhar. O aval determina o encerramento e deixa somente a medição da comp 12 para depois. A sonda nominal dos destinos ainda aguardava execução. O impacto integral atual está [nao verificado]. (`app/docs/CORTES.md:735`, `app/docs/RELATO.md:1549`)

Acrescentar ao item 4:

> Antes de decidir o encerramento e a transferencia, consolidar pela funcao real o impacto integral por competencia, em colabs e minutos. Os casos destinados ao DP entram na lista antes do primeiro entre o pouso da DIA e o export da comp 12. [nao verificado]

(`app/docs/CORTES.md:735,739`)

## Conferência do portão, par a par

| Par | Colab | Dia | Comp. | Coberto | Fonte |
|---:|---|---|---:|---|---|
| 1 | 129 | 25/10 | 11 | Sim | `RELATO.md:1115` |
| 2 | 155 | 25/10 | 11 | Sim | `BACKLOG.md:757` |
| 3 | 155 | 01/11 | 11 | Sim | `BACKLOG.md:757` |
| 4 | 129 | 08/11 | 11 | Sim | `RELATO.md:48` |
| 5 | 155 | 08/11 | 11 | Sim | `BACKLOG.md:757` |
| 6 | 129 | 15/11 | 11 | Sim | `RELATO.md:48` |
| 7 | 155 | 15/11 | 11 | Sim | `RELATO.md:48` |
| 8 | [nao verificado] | 22/11 | 12 | Sim | `CORTES.md:736` |
| 9 | [nao verificado] | 29/11 | 12 | Sim | `CORTES.md:751` |
| 10 | [nao verificado] | 29/11 | 12 | Sim | `CORTES.md:751` |
| 11 | 129 | 02/11 | 11 | **Sim, corrigido** | `RELATO.md:48,10275` |
| 12 | 129 | 11/10 | 10 | Sim | `CORTES.md:749` |
| 13 | 155 | 04/10 | 10 | Sim | `CORTES.md:749` |
| 14 | 155 | 18/10 | 10 | Sim | `CORTES.md:749` |

Os caminhos da tabela pertencem a `app/docs/`. As datas de col155 fundamentadas no BACKLOG são deduzidas do registro histórico dos cinco domingos consecutivos entre 18/10 e 15/11. A identificação nominal dos três pares da comp 12 na sonda permanece [nao verificado]. (`app/docs/BACKLOG.md:757`, `app/docs/RELATO.md:10275`)

**Resultado do portão: 14/14 abrangidos pela redação.** (`x_1_texto_corrigido.txt:2`, `app/docs/CORTES.md:736,749-751`)

## Demais cláusulas conferidas

| Trecho | Resultado | Fonte |
|---|---|---|
| Lei do topo e cadeia dos avais | Confere | `app/docs/RELATO.md:1-5` |
| CAMINHO-DO-20-1912-1020 | Confere | `app/docs/PROMPTS.md:4049` |
| 14 sítios e quatro invariantes | Confere | `app/docs/CORTES.md:828,831` |
| Seis desenhos | Confere | `app/docs/RELATO.md:1491,1493` |
| Encerramento da PAR sem pouso | Confere | `app/docs/CORTES.md:730,746` |
| Nome canônico da DIA | Confere | `app/docs/CORTES.md:769-775` |
| Prazo condicionado à cota | Confere | `app/docs/CORTES.md:827` |
| Construção em arquivos livres | Compatível | `.claude/skills/raias-e-pouso/SKILL.md:36-40` |
| ORDEM-VIVA-1912-1012 e marcador | Confere | `app/docs/CORTES.md:817-823` |

## NOTAS para o contrato e registro

- Preservar a cura pela classe que cruza a meia-noite, o teto como aviso, corte de 26 horas, exceção da dobra devida pelo ciclo e DIFF das comps 10–12. (`app/docs/CORTES.md:739,749-751`)
- Col879 em 16/10 permanece com 747 min a redecidir pelo admin e seu padrão integra a bateria v3. (`app/docs/CORTES.md:795`)
- Dar destino explícito a col924 e col934, aos complementos Comercial, L-084, NOTURNO D+1 e demais casos estruturais da MOTOR, inclusive os 62 dias em 23 colaboradores registrados historicamente. (`app/docs/RELATO.md:57`, `app/docs/BACKLOG.md:2552`)
- Preservar os REDs dos verificadores, o gabarito de A9 e os destinos próprios da INTERVALO e do admin. (`app/docs/RELATO.md:1354,1396,1485,1499`, `app/docs/LEIS.md:124,156`, `app/docs/CORTES.md:736`)
- Manter a proteção da comp 09, a L-113 e as condições de dinheiro e exportação. (`app/docs/CORTES.md:743`, `app/docs/LEIS.md:160-161`)
- Preservar o PRONTO original da DIA, com catraca zero e 20/20. Qualquer toque no motor além dos 14 sítios exige novo `!`. (`app/docs/CORTES.md:769-775,828,831`)
- Reapontar as dependências do comboio extinto. A DIA deve aparecer uma única vez na raia PRODUTO. (`app/docs/CORTES.md:820-823`, `app/docs/BACKLOG.md:1928,2023,2922`, `.claude/skills/fila-e-dossie/SKILL.md:35`)
- Se Ronald confirmar o texto como ordem literal de escopo e ordem, explicitar `corte Ronald` no registro. Até a aprovação, permanece hipótese submetida à conferência. (`CLAUDE.md:208-225`, `app/docs/RELATO.md:1,1550`)

Entrega efetiva da lista ao DP, data do export da comp 12, incidência atual dos demais casos e identidade Git do hash informado estão [nao verificado].

Conferência realizada exclusivamente por leitura, sem alterar arquivos ou executar a aplicação.

## 19/12 11:50 · sessao 7c4148536862 · ABONO-LE-O-CATALOGO · leitura · origem=Code

RESUMO: vermelho | decisao C | proximo: redesenhar a recusa na origem do cadastro e corrigir a prova do zero | onde: app/ponto/services/ausencia.py:1987

**DECIDIDO PELA LEI — MENOS-E-MAIS, CLAUDE.md:175-180 | C, redesenhar | contestável.**

A obra conserva a finalidade de fazer o abono obedecer ao catálogo. A validação do cadastro sai do julgamento. A pré-conferência introduzida para acomodar essa validação deve sair junto. `app/docs/BACKLOG.md:2311`, `CLAUDE.md:175-180`.

## 1. Os três bloqueios

| a7 | Relação com a6 | Classificação |
|---|---|---|
| B1 — Recusa depois do push | Outra manifestação da recusa durante o ato completo. Já era possível na a6. | Risco introduzido pela obra, com intercalação efetiva [nao verificado]. O defeito original do push é **saldo** registrado. `app/ponto/services/cartorio.py:1122,1157,1214`, `app/docs/BACKLOG.md:2234`. |
| B2 — Plano de Folgas | Continuação do A2. O censo da a6 já identificava a propagação por `apos_julgar`. | **Bug no caminho**, demonstrado pelo encadeamento das portas de produção. Reprodução executada [nao verificado]. `app/escala/folgas.py:393-409`, `app/ponto/portas/celula.py:540-563`, `app/escala/views_plano_folgas.py:244-254`. |
| B3 — Jornada desconhecida aceita como zero | Continuação do A3, com defeito específico introduzido pela tentativa de cura. | **Regressão criada pela a7.** A prova confunde desconhecido com zero. `app/ponto/services/dia_pago.py:481-493`, `app/escala/utils.py:2428-2433`. |

O princípio admite bloquear regressões e bugs provados pelo caminho de produção. A dúvida permanece bloqueante, mas a reprodução em memória, sem produtor pertinente, tem destino de saldo. `CLAUDE.md:162-170`.

### Quanto afeta

A medida registrada da finalidade original justifica conservar a obra. `app/docs/CORTES.md:717`, `app/docs/BACKLOG.md:2311`.

| Universo | Medida disponível | Fonte |
|---|---:|---|
| Correção original, competência 11 | 12 colaboradores, 73.380 minutos | `app/docs/BACKLOG.md:2311` |
| INSS, competência 11 | 253 dias com previsto positivo, 182.988 minutos previstos | `x_8_medida_prod.txt:60,63`, citado pelo laudo a6 |
| INSS, competência 12 | 257 dias com previsto positivo, 180.060 minutos previstos | `x_8_medida_prod.txt:79,82`, citado pelo laudo a6 |
| B1, B2 e B3 individualmente | Colaboradores, dias e minutos efetivamente atingidos | [nao verificado] |

O anexo bruto x_8 está ausente do material fornecido. Os números acima são os reproduzidos no laudo, sem conferência independente [nao verificado].

## 2. B1 — O produtor e o push [nao verificado]

**Existe produtor de produção para a intercalação.**

- O cron executa o julgamento com `--apply`. `app/config/crons.py:671`.
- O DP pode editar o tipo pelo escritor do cadastro, sem adquirir as travas do julgamento. `app/ponto/services/ausencia.py:1987-2000`.
- O catálogo tem cache local com validade de 60 segundos. A segunda passada pode encontrar outro efeito depois da expiração. `app/ponto/catalogo/ausencias.py:257-281`.
- A emissão chama o push antes do encerramento da transação do julgamento. `app/ponto/management/commands/detectar_ausencias.py:788-799`, `app/ponto/services/cartorio.py:2185-2205,1276-1277`.

A coincidência temporal necessária para o contraexemplo da a7 permanece [nao verificado].

**O push anterior ao commit é defeito herdado da main.** Já tem destino explícito na O-OUTBOX-PUSH-ANTES-DO-COMMIT, com três fluxos identificados. `app/docs/BACKLOG.md:2234`.

A cura desta obra deve eliminar o novo motivo de recusa tardia. A atomicidade geral da emissão pertence à O-OUTBOX. `CLAUDE.md:169-180`, `app/docs/BACKLOG.md:2234`.

## 3. Recusa na origem

O cadastro é a autoridade apropriada para impedir a criação de combinações inválidas. A própria tela já possui resposta simples de validação, e a regra MENOS-E-MAIS determina essa solução. `app/ponto/views_tipos_ausencia.py:64-66`, `CLAUDE.md:175-180`.

### Censo de escritores

**Um escritor operacional**, com dois sítios de persistência.

| Entrada | Escrita |
|---|---|
| Criar tipo | `app/ponto/services/ausencia.py:2000` |
| Editar efeito, parcial ou ativo | `app/ponto/services/ausencia.py:1998` |

As duas rotas convergem no mesmo serviço. Existe somente **um sítio operacional que altera ou inativa tipo existente**. `app/ponto/urls.py:85-86`, `app/ponto/views_tipos_ausencia.py:57-96`, `app/core/portas.py:492`.

As migrations de semeadura e alteração de flags ficam identificadas no censo histórico. `app/ponto/migrations/0052_seed_tipoausencia.py:30-46`, `app/ponto/migrations/0062_fim_dos_17_tipos.py:46-64`, `app/ponto/migrations/0063_atestado_aceita_horas.py:20-24`.

### O custo da trava na origem

| Caso | Consequência da trava |
|---|---|
| Inativar tipo referenciado | Preserva o efeito e as ausências existentes. Perde-se a possibilidade de retirar aquele tipo utilizado do dropdown enquanto vigorar essa restrição. `app/ponto/models.py:612-613`, `app/ponto/catalogo/ausencias.py:240-254`. |
| Transformar tipo parcial em SUPRIME | Preserva a interpretação dos minutos já declarados. A alteração incompatível é recusada. `app/ponto/turnos.py:2656-2689`. |
| Desligar `parcial` simultaneamente | Também exige proteção dos usos parciais existentes, pois a classificação consulta a flag viva. `app/ponto/turnos.py:2656-2689`. |
| Alterar efeito entre combinações válidas | Continua permitido, inclusive com relavra pela mudança de impressão. `app/ponto/tests/test_abono_le_catalogo.py:133-168`. |
| Ausência antiga cujo tipo já desapareceu | A trava preventiva deixa esse acervo pendente de correção pelo DP. `app/docs/BACKLOG.md:2093`. |

A inativação deve considerar também registros pendentes e rejeitados reversíveis. A reversão existente pode reabrir o mesmo registro. `app/ponto/services/ausencia.py:1236-1283,1495-1554`.

### Limite importante da solução

Uma validação baseada somente na contagem de usos ainda deixa dois problemas:

- Outro processo pode consultar um catálogo desatualizado. `app/ponto/catalogo/ausencias.py:257-281`.
- O catálogo congelado contém `atraso` e `saida_antecipada` como SUPRIME e parcial, combinação que a obra pretende impedir. `app/ponto/catalogo/ausencias.py:89-91`.

O segundo problema já está registrado em EFEITO-SEM-FALLBACK-CATALOGO. `app/docs/BACKLOG.md:2831`.

Portanto, seria incorreto simplesmente apagar a exceção e aceitar qualquer efeito na ata v6. Uma chave com valor `None` conserva o previsto e elimina o abono. Isso produz a consequência numérica de DESCONTA sem decisão correspondente do cadastro. `app/ponto/services/dia_pago.py:425-443`.

O acervo conhecido tem seis registros fora do catálogo, três aprovados, todos em competência entregue, e zero em aberta na medição de 05/11. Seu destino já foi decidido como lista ao DP. Situação atual [nao verificado]. `app/docs/BACKLOG.md:2093`.

## 4. B3 — A autoridade já existe

`EscalaColaborador.eh_dia_trabalho` distingue três respostas:

- `True` — trabalho.
- `False` — folga.
- `None` — fase desconhecida.

`app/escala/models.py:1216-1244,1514-1521`.

A L-022 confirma expressamente a resposta indeterminada para a fase desconhecida. `app/docs/LEIS.md:73,172`.

O diagnóstico de previsto cego já distingue falta de vínculo, tipo ausente, fase indefinida e marcos incompletos. A autoridade das fronteiras do vínculo empregatício também existe no leitor da célula. `app/escala/services/previsto_cego.py:69-115`, `app/escala/services/leitor_celula.py:38-65`.

### Quem mais lê `minutos_previstos_do_dia`

**14 chamadas herdadas e uma da obra, em 14 arquivos**, incluindo comandos de diagnóstico.

| Leitor | Sítio |
|---|---|
| Defesa da régua | `app/escala/regua_defesa.py:357` |
| Previsto cego | `app/escala/services/previsto_cego.py:111` |
| Leitor da célula | `app/escala/services/leitor_celula.py:539` |
| Folgas | `app/escala/folgas.py:744` |
| Calculador | `app/ponto/calculador/periodo.py:515`, `app/ponto/calculador/alimentacao.py:604` |
| Ausência | `app/ponto/models.py:900` |
| Espelho | `app/ponto/services/espelho.py:1214,1341` |
| Motor | `app/ponto/motor_calculo_v2.py:1425` |
| Diagnósticos | `app/ponto/management/commands/diff_calculador.py:515`, `app/ponto/management/commands/e6_piso_autopsia.py:124` |
| Folha | `app/folha/export.py:1070`, `app/folha/porta_export.py:589` |
| Prova nova | `app/ponto/services/dia_pago.py:492` |

Alterar globalmente o retorno para `None` alcançaria inclusive consumidores que somam diretamente o resultado. A cura cabe na prova do zero, consultando a autoridade triestado existente. `app/ponto/models.py:900`, `app/ponto/services/espelho.py:1341`.

## 5. Contrato da próxima volta

### Arquivos e decisões

| D | Arquivos | Contrato |
|---|---|---|
| D1 | `app/ponto/services/ausencia.py:1987`, `app/ponto/views_tipos_ausencia.py:64` | Validar no escritor canônico. Recusar inativação de tipo referenciado, SUPRIME parcial e alteração que apague a interpretação de usos parciais. Devolver aviso pela resposta existente. |
| D2 | `app/ponto/catalogo/ausencias.py:240-295`, `app/escala/utils.py:1310-1335` | Garantir que o efeito levado à lavra venha do cadastro válido. Conferir a janela de cache e concorrência antes de eliminar a recusa. Acervo inválido vai à lista DP existente, sem atribuição automática de efeito. |
| D3 | `app/ponto/services/cartorio.py:1429-1847` | Restaurar o percurso original das guardas e contadores. Conservar o transporte do efeito para a ata e a impressão v6. |
| D4 | `app/ponto/services/dia_pago.py:447-493` | Provar zero para todo o recorte. Dia sem linha exige folga conhecida ou exclusão comprovada pelo juiz existente do vínculo. Jornada indeterminada conserva a projeção `None`. |
| D5 | `app/core/tests/test_tripwire_contagem_de_pendencia.py:134-146` | A restauração do laço resolve a catraca. Conservar declarações, tetos e ordem das consultas. |
| D6 | `app/ponto/services/cartorio.py:288-307`, `app/ponto/tests/test_abono_a4_portas.py:110-129` | Preservar horizonte, competência guardada e idempotência. |

### O que se apaga da a7

- `_erro_de_efeito`, `_recusar_efeito`, `_celulas_a_conferir`, a pré-conferência com `chain`, `_pulo_nb`, `_pulo_normal`, `_contar_pulo` e o tratamento de publicação temporária criado exclusivamente para conferir. `app/ponto/services/cartorio.py:1323-1333,1429-1463,1481-1549,1653-1755,1830-1847`.
- `EfeitoAusenciaRecusado` e seus tratamentos especializados, incluindo os de versões anteriores da obra, depois de fechada a garantia da origem. `app/ponto/services/cartorio.py:1280,2593-2599`, `app/ponto/management/commands/processar_cartorio.py:80-85`, `app/ponto/services/vigia_de_hora.py:185-195`, `app/ponto/services/furos_sem_cobranca.py:130-136`, `app/chamados/services/cobrar_dia.py:39-46`.
- O teste que simula `None` no retorno do juiz numérico. `app/relatorios/tests/test_lavratura_parcial.py:235-237`.

Os testes exclusivos da recusa tardia devem ser substituídos por provas da nova origem. A remoção dos sítios órfãos segue a L-111. `app/docs/LEIS.md:139`.

### REDs por porta de produção

1. **POST criar/editar tipo.** Recusar SUPRIME parcial e inativação de tipo referenciado. Conferir cadastro, ausência e ata preservados, com aviso simples. Controle positivo com mudança de efeito válida. `app/ponto/tests/test_abono_le_catalogo.py:58-83,133-211`.

2. **Cadastro e lote real.** Exercitar edição concorrente e catálogo anteriormente carregado. Provar que a origem impede a produção de efeito inválido durante a relavra, inclusive para código recém-cadastrado. `app/ponto/services/ausencia.py:1987-2000`, `app/ponto/catalogo/ausencias.py:257-281`, `app/ponto/tests/test_abono_a4_portas.py:275-307`.

3. **POST Plano de Folgas.** Depois da tentativa recusada de invalidar o tipo, retirar a folga pela tela e verificar a relavra e a persistência do ato. `app/escala/urls.py:9-10`, `app/escala/views_plano_folgas.py:244-254`.

4. **Cartão parcial real.** SUPRIME lavrado junto de dia sem DiaPago e escala sem âncora nem foto. Repetir com `CelulaDia.trabalha=None`. Exigir `horas_previstas=None` na projeção da lavratura. Controles positivos com folga conhecida e plantão de 660 minutos sem linha. `app/relatorios/pdf_espelho.py:240-247`, `app/relatorios/tests/test_lavratura_parcial.py:193-237`.

5. **Catraca e provas anteriores.** Inteira verde, contagem no corpo declarado, transição 1320/1320 → 660/660 → 0/0, segunda passada idêntica e 09 guardada intacta. `app/core/tests/test_tripwire_contagem_de_pendencia.py:134-146`, `app/ponto/tests/test_abono_a4_portas.py:52-129`.

REDs executados e inteiras posteriores [nao verificado].

## 6. Destinos e pergunta de lei

| Saldo | Destino existente |
|---|---|
| Push antes do commit | O-OUTBOX, `app/docs/BACKLOG.md:2234` |
| Acervo sem efeito | Lista DP, `app/docs/BACKLOG.md:2093` |
| Fallback congelado | EFEITO-SEM-FALLBACK-CATALOGO, `app/docs/BACKLOG.md:2831` |
| Abono parcial acima do período | Lista DP, `app/docs/BACKLOG.md:2312` |

**Perguntas de lei necessárias para decidir o laço: 0.**

Resta uma lacuna condicional se aparecer ausência de competência aberta com efeito genuinamente desconhecido. A L-006 determina a autoridade do cadastro, a L-099 determina o destino do dado incorreto e a L-124 protege o histórico. Nenhuma delas atribui ABONA, DESCONTA ou SUPRIME a um tipo desaparecido. O corte específico de saída antecipada também carece de alcance para outros códigos. `app/docs/LEIS.md:64,124,147`, `app/docs/CORTES.md:389`.

A existência atual desse universo permanece [nao verificado]. Cabe conferir o acervo antes de liberar a relavra v6.

**LEI-AKITA:** origem=`gravar_tipo_ausencia`; testemunhas=catálogo, ata e juiz da jornada; juízes novos=0; padrão=juiz único e validação na origem. `CLAUDE.md:11-27,175-180`.

Leitura exclusivamente estática. Nenhum arquivo alterado, teste executado ou dado de produção consultado. [nao verificado]

## 19/12 11:49 · sessao 81cf8cb9edf4 · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: achado | bloqueia 2 | fila 0 | proximo: fechar o contrato dos leitores do juiz e a pontualidade do plantao na f18 | onde: app/ponto/motor_calculo_v2.py:1338,4006

São **75 ocorrências vermelhas, distribuídas em quatro grupos causais**. Dois grupos exigem cura de produção e dois exigem correção da montagem dos REDs. Os bloqueios seguem o critério de `CLAUDE.md:162-171`.

## 1. Fechamento dos vermelhos

| Grupo | Exceção real | x_1 | x_2 | Classificação |
|---|---|---:|---:|---|
| A | `AttributeError: '_ContextoPontualidade' object has no attribute '_base_financeira_main'` | 18 | 54 | Regressão da f17. `app/ponto/motor_calculo_v2.py:1338` |
| B | `AssertionError: 300.0 != 360` | 1 | 0 | Montagem F7c. `app/ponto/tests/test_intervalo_regressoes_f17.py:113` |
| C | `AssertionError: 0.0 != 30` | 1 | 0 | Defeito de produção do plantão. `app/ponto/tests/test_intervalo_regressoes_f17.py:106` |
| D | `AssertionError: True is not false` | 1 | 0 | Montagem temporal. `app/ponto/tests/test_intervalo_regressoes_f17.py:182` |
| **Total** | | **18 erros + 3 falhas** | **54 erros** | |

### Censo completo do grupo A

| Conjunto | Ocorrências | Origem no anexo |
|---|---:|---|
| F15 B2 — duas famílias, duas flags, quatro geometrias | 16 | `x_1_controle.txt:26-641` |
| F15 B3 — duas flags | 2 | `x_1_controle.txt:682-721` |
| ContratoDaTrocaTest | 1 | `x_2_bateria.txt:6` |
| V3AbsurdoTest | 5 | `x_2_bateria.txt:45-210` |
| V3Familia3Test | 10 | `x_2_bateria.txt:250-585` |
| V3FrotaTest | 6 | `x_2_bateria.txt:622-836` |
| V3PropriedadesTest | 4 | `x_2_bateria.txt:878-989` |
| V3ReapontarTest | 28 | `x_2_bateria.txt:1029-1983` |
| **Total** | **72** | |

As pilhas decisivas são três.

- **19 ocorrências pelo oráculo:** `app/ponto/calculador/alimentacao.py:686` → `app/ponto/calculador/regras.py:973` → `app/ponto/calculador/regras.py:287` → `app/ponto/motor_calculo_v2.py:1338`.
- **47 ocorrências pela releitura:** `app/ponto/calculador/periodo.py:838` → `app/ponto/calculador/periodo.py:477` → `app/ponto/calculador/regras.py:287` → `app/ponto/motor_calculo_v2.py:1338`.
- **6 ocorrências pela unidade de pontualidade C1/G1–G5:** `app/ponto/tests/test_o280_bateria_da_lei.py:5978` → `app/ponto/calculador/periodo.py:477` → `app/ponto/calculador/regras.py:287` → `app/ponto/motor_calculo_v2.py:1338`.

Fecha em **19 + 47 + 6 = 72 erros**, mais as três asserções individuais acima.

## 2. Grupo A — regressão de produção da f17

**Bloqueio 1.**

A f17 introduziu uma dependência de `_base_financeira_main` no teto de pontualidade. O contexto mínimo do calculador importa o método do motor, mas ficou com o contrato anterior, sem essa dependência. `app/ponto/motor_calculo_v2.py:1338,2070`, `app/ponto/calculador/regras.py:118-121`.

### Entrada real e alcance

Um dia comercial completo, cadastro 08–17 com pausa 12–13 e batidas E08:17/S12/E13/S17, reproduz a classe de entrada que chega ao teto. É precisamente a geometria do B-O271a. `app/ponto/tests/test_o280_bateria_da_lei.py:4144`.

A porta de produção existe. A lavratura do oráculo chama `rubricas_por_dia` nas competências a partir de 10/2026. A exceção interrompe a lavratura dessa versão, dentro do savepoint. `app/ponto/services/fechamento.py:1508-1558`.

O comando de DIFF também utiliza essa porta. `app/ponto/management/commands/diff_calculador.py:466`.

Incidência efetiva e quantidade de lavraturas afetadas na produção [nao verificado].

### A segunda metade da cura

Restabelecer a chamada do método resolve a exceção, mas existe perda silenciosa do dado financeiro novo:

- A projeção de pontualidade descarta `decisao_intervalo`. `app/ponto/calculador/alimentacao.py:350`.
- O período mínimo também carece desse campo. `app/ponto/calculador/regras.py:169-181`.
- As duas remontagens das tuplas precisam preservar a resposta financeira. `app/ponto/calculador/alimentacao.py:682-684`, `app/ponto/calculador/periodo.py:475-479`.
- O oráculo entrega previsto e declarado cadastrais aos limites financeiros, inclusive quando o juiz publicou uma base histórica diferente. `app/ponto/calculador/alimentacao.py:603-638,689-708`, `app/ponto/calculador/regras.py:857-883`.

**Contraexemplos da própria f17:**

| Caso | Resposta financeira exigida | Consequência da perda da base |
|---|---|---|
| Multipar 12x36 | Teto = 720−650 = 70. Atraso30 integral | Teto cadastral = 660−650 = 10 |
| Multipar comercial | HE = 560−540 = 20 | HE = 560−480 = 80 |

Fontes das geometrias e dos gabaritos: `app/ponto/tests/test_intervalo_regressoes_f17.py:118-136`. Execução desses contraexemplos pelos leitores depois da cura do erro [nao verificado].

### Cura na origem

- Usar o método estático existente pela própria classe `MotorBase` no teto. Isso também atende ao contrato do dublê `_Teto`. `app/ponto/motor_calculo_v2.py:1338,2070`, `app/ponto/tests/test_l093_trabalhado_real.py:27-47`.
- Transportar explicitamente a decisão do juiz até o teto, o piso da intra e o limite de HE do oráculo e da releitura. A referência financeira publicada pelo juiz contém o previsto histórico e o intervalo descontado histórico. `app/ponto/juiz_batida.py:847-883,1270-1273`, `app/ponto/calculador/periodo.py:776-790,877`.
- Completar a catraca da fronteira para alcançar os campos lidos pelos métodos chamados transitivamente. `app/ponto/tests/test_fronteira_pontualidade_completa.py:39-52,68-98`.

A regra é L-093, com a autoridade única de L-001/L-002 e a independência do previsto cadastral exigida pela L-110. `app/docs/LEIS.md:59-60,113,138`.

## 3. As três falhas de asserção

### B — F7c: montagem inadequada do RED

A geometria utilizada foi E21/S22/E23/S03. A saída interna está a apenas 60 minutos da borda inicial. O pareador exige distância superior a 90 minutos para reconhecer essa pausa pelo modo duração. `app/ponto/tests/test_intervalo_regressoes_f17.py:108-113`, `app/ponto/turnos.py:393-436`.

Por isso, a conta dos dois pares é:

- 21–22 = 60 minutos.
- 23–03 = 240 minutos.
- Total = **300 minutos**.

O resultado observado está de acordo com o trabalho efetivamente batido, pelo art. 71 §2 da CLT, conforme o caso F7b da bateria. `app/ponto/tests/test_o280_bateria_da_lei.py:2077-2083`.

Entretanto, o objetivo específico do RED da f17 é exercer a classe histórica reservada `EFEITO_RESERVADO_FATIA_1`, cujo caminho conserva os 360 minutos de presença. `app/ponto/juiz_batida.py:372-373,899-913`.

**Cura:** montar E21/S22:31/E23:31/S03, com pausa60 e distância91 da borda. Exigir primeiro um par externo com pausa reconhecida e a classe reservada. Depois conservar as assertivas P300/T360/base360/HE0. `app/ponto/tests/test_intervalo_regressoes_f17.py:108-116`.

A geometria proposta ainda precisa de certificação [nao verificado]. O F7c da lei segue pinado pela reserva contratada. `app/ponto/tests/test_o280_bateria_da_lei.py:2102-2126`.

### C — Plantão: atraso real desaparece

**Bloqueio 2.**

Cadastro 07–07, entrada 07:30 e saída 07 do dia seguinte. Pela L-093:

| Rubrica | Conta | Resultado |
|---|---|---:|
| Previsto | 24 × 60 | 1440 |
| Trabalhado histórico | 1440−30 | 1410 |
| Atraso | 30, limitado por 1440−1410 | 30 |
| Antecipada | Saída no marco | 0 |
| HE | máx(0,1410−1440) | 0 |

`app/docs/LEIS.md:113`, `app/ponto/tests/test_intervalo_regressoes_f17.py:103-106`, `app/ponto/motor_calculo_v2.py:2176-2187`.

O log comprova que P1440 e T1410 passaram. A primeira divergência foi o atraso0. As assertivas posteriores, inclusive HE0 e intra histórica60, ficaram sem execução neste RED [nao verificado].

**Origem:** `MotorPlantao.calcular_periodo` chama `Motor12x36.calcular_periodo`, cujo retorno ocorre sem passar por `_julgar_pontualidade`. `app/ponto/motor_calculo_v2.py:4006-4009,3340-3370`.

A classe existe pela porta de produção, é selecionada por `get_motor` e chega à apuração por fatia. `app/ponto/motor_calculo_v2.py:4124-4135`, `app/ponto/services/fechamento.py:413,987-991`.

O caminho defeituoso é herdado. O diff fornecido da f17 não introduziu essa delegação. O D1, contudo, exige expressamente a conservação do atraso30, e o RED o cobra pela porta de apuração. `app/ponto/tests/test_intervalo_regressoes_f17.py:61-69,103-106`.

**Cura:** fazer o plantão consumir o escritor único `_julgar_pontualidade`, com as pontas já apuradas. O próprio escritor consulta `turno_cruza_meia_noite`, cuja autoridade contempla `hi == hf`. Assim, 07–07 encerra corretamente em D+1. `app/ponto/motor_calculo_v2.py:2480-2509,2655-2669`, `app/escala/servico_jornada.py:104-111`.

Regra: CLT art. 58 §1, L-085 e L-093. O gabarito de atraso30 está certo. `app/ponto/motor_calculo_v2.py:2474-2478`, `app/docs/LEIS.md:113,119`.

### D — Teto temporal: a fixture já atravessou o teto

O teste prepara as batidas sob o relógio de **19/12 às 10h**. Somente depois recua o relógio para 17/12 às 06:57. `app/ponto/tests/test_intervalo_regressoes_f17.py:22,48-50,175-182`.

A gravação de cada batida aciona o cartório por `post_save`, usando o instante corrente. Assim, a montagem já permite emitir legitimamente as duas perguntas depois do término previsto. `app/ponto/signals.py:97-114,167-171`, `app/ponto/services/cartorio.py:2439-2448`.

A resposta correta pela L-073 é:

| Instante do julgamento | Conta | Perguntas esperadas |
|---|---|---:|
| 17/12 06:57 | Faltam 3 minutos para o encerramento | 0 |
| 17/12 07:05 | Turno fechado, fim previsto ultrapassado em 5 minutos | 2 |

`app/docs/LEIS.md:102`, `app/ponto/turnos.py:2074-2091`, `app/ponto/services/cartorio.py:1690-1713`.

**Cura:** preparar a fixture dentro do primeiro congelamento temporal, afirmar ausência inicial de perguntas e avançar para 07:05. Aplicar a mesma disciplina ao controle com turno aberto. Preservar as assertivas 0/2/0. `app/ponto/tests/test_intervalo_regressoes_f17.py:175-193`.

O instante efetivo de criação das perguntas na execução fornecida [nao verificado].

## 4. B-I28 — a lei fecha o número

**Trabalhado735. HE devida0. O gêmeo medido conserva HE11 e o pinado continua pinado.**

Cadastro N12S, 19–07, duração60, janela de HE ligada, piso0, teto60. Previsto publicado660 e previsto0 na folga seguinte. `app/ponto/tests/test_o280_bateria_da_lei.py:1261-1264,4980-4985,5141-5157`.

### Conta pela L-097 com RAMO2

| Trecho | Trabalhado | Base de HE devida |
|---|---:|---:|
| 18:51–19:00, entrada antecipada | 0 | 0 |
| 19:00–07:00 | 720 | 720 |
| 07:00–07:04, cauda RAMO2 | 4 | 0 |
| 07:32–07:43, segundo par | 11 | 0 |
| **Total** | **735** | **720** |

A emenda RAMO2 determina que o trecho após a saída prevista conta no trabalhado e no noturno. A L-097 classifica sua HE, e a L-085 mantém os dois pares no dia da jornada. `app/docs/LEIS.md:117,119`.

Na classe multipar conservada, a valoração histórica mantém a base financeira720 e a intra60, sem desconto escalar adicional. `app/ponto/juiz_batida.py:847-883,895-913,1036`.

### Gêmeo medido e pinado

A janela histórica deixa o segundo par sem recorte. A releitura agrega uma base de HE de 720+11, contra o limite720. Como 11 supera a tolerância10, publica HE50 de 11 minutos. `app/ponto/calculador/periodo.py:394-424,875-878`, `app/ponto/tests/test_o280_bateria_da_lei.py:5254-5264`.

O próprio teste e o registro histórico documentam o v2/main com HE0 e o trabalhado atualizado pela RAMO2 para735. `app/ponto/tests/test_o280_bateria_da_lei.py:5254-5264`, `app/docs/RELATO-ARQUIVO.md:56218`.

Portanto:

- **Gêmeo da f17:** conservar T735, I60, HE50=11 e as testemunhas da geometria e da ancoragem. `app/ponto/tests/test_o280_bateria_da_lei.py:5215-5264`.
- **Pinado:** conservar a cobrança de HE50=0 até a cura específica O287-I28. `app/ponto/tests/test_o280_bateria_da_lei.py:5269-5289`, `app/docs/PROMPTS.md:1250`.
- Corrigir os comentários antigos que ainda tratam a saída07:04 como recortada às 07h e apresentam dúvida entre T720 e T731. A RAMO2 responde essa dúvida. `app/ponto/tests/test_o280_bateria_da_lei.py:5165-5204,5219,5270-5286`.

Os 13 `expected failures` do anexo x_2 não certificam os pinos, pois o decorador pode absorver a exceção comum antes da asserção pretendida. `app/ponto/tests/test_o280_bateria_da_lei.py:5269-5289`.

A comparação independente com a main e o resultado numérico executado na f17 permanecem [nao verificado]. A cópia fornecida não possui histórico Git acessível.

## 5. Lista fechada de arquivos e mudanças da f18

| Arquivo | Mudança |
|---|---|
| `app/ponto/motor_calculo_v2.py:1338,4006` | Restabelecer a chamada do leitor estático e migrar o plantão para o escritor existente de pontualidade. |
| `app/ponto/calculador/regras.py:169-181,280-287,857-883` | Completar a projeção da decisão e consumir a referência financeira publicada pelo juiz. |
| `app/ponto/calculador/alimentacao.py:350,603-638,682-708` | Transportar a decisão financeira do período até o oráculo, preservando os seis campos geométricos existentes. |
| `app/ponto/calculador/periodo.py:475-479,627-636,776-790,877` | Transportar a mesma resposta na releitura e utilizá-la na pontualidade, intra e HE. |
| `app/ponto/tests/test_fronteira_pontualidade_completa.py:39-52,68-98` | Cobrar transitivamente o contrato dos campos e a alimentação da decisão. |
| `app/ponto/tests/test_intervalo_nucleo_oraculo_f2.py:57-80` | Estender a prova de identidade da decisão aos casos conservados com base financeira histórica. |
| `app/ponto/tests/test_intervalo_regressoes_f17.py:103-136,175-193` | Corrigir geometria F7c e relógio do cartório. Certificar plantão e multipares também pelos leitores. |
| `app/ponto/tests/test_o280_bateria_da_lei.py:5165-5289` | Atualizar a fundamentação RAMO2 do B-I28, preservando o gêmeo e o pinado. |

**Pronto da f18:** repetir os dois recortes, obter 90 e 180 testes sem erros nem falhas inesperadas, certificar as asserções financeiras e temporais e conferir as catracas pela composição final. `CLAUDE.md:162-174`, `app/docs/LEIS.md:138`.

Juízes novos previstos = 0. A autoridade permanece em `app/ponto/juiz_batida.py:1235`.

Nenhum arquivo criado, editado ou apagado. Execução da f18, mutantes, DIFF da frota e certificação do pouso [nao verificado]. [nao verificado]

## 19/12 11:48 · sessao 817dab5ae1ee · - · - · origem=Ronald (tmux)

DIVERGÊNCIAS

- Cabeçalho: trocar “aceitas as 4 correcoes das duas conferencias” por **“incorporadas as cinco correcoes das tres conferencias”**. Foram três, uma e uma correções. `app/docs/RELATO.md:1-5,1534,1542,1550`.
- Impacto: a decisão de reduzir ou redesenhar exige medida prévia por competência, em colaboradores e minutos, pela função real. A sonda nominal ainda estava por rodar. Acrescentar **“Antes de decidir o encerramento, medir o impacto integral nas comps 10, 11 e 12 pela funcao real, em colabs e minutos.”** `app/docs/CORTES.md:735`, `app/docs/RELATO.md:1549`.
- Rotular os 472 minutos de col988 como HE residual sem decisão na candidata t10, conforme exigência de rotulagem da LEI-AKITA 8. `CLAUDE.md:29-30`; `app/docs/LEIS.md:61`.

NOTAS

- O aval de escopo e ordem é hipótese até decisão pelo rito de lei viva. Para constituir ordem literal de Ronald, após sua aprovação, usar “corte Ronald de escopo e ordem”. `CLAUDE.md:210-213`.
- Os 14 sítios, quatro invariantes, seis desenhos e prazo condicionado à cota conferem. `app/docs/PROMPTS.md:3700,4049`; `app/docs/RELATO.md:1489,1491`; `app/docs/CORTES.md:827-831`.
- Manter a catraca zero, 20/20 e DIFF das competências 10–12 antes de cada pouso que toque o motor. A nova fatia de alimentação precede as trocas dos 14 sítios. `app/docs/CORTES.md:769-775,828`.
- Reapontar as dependências no mesmo registro, preservando a DIA uma única vez na raia e os destinos específicos do admin e do DP. `app/docs/BACKLOG.md:8-9,1928,2023,2922`; `.claude/skills/fila-e-dossie/SKILL.md:35`; `app/docs/LEIS.md:124`.
- “Degrau 2 da escada” e data efetiva do export da competência 12 [nao verificado].

## 19/12 11:48 · sessao d46f73ed0d03 · - · - · origem=Ronald (tmux)

**DIVERGÊNCIAS**

- Cabeçalho desatualizado. Foram cinco correções em três conferências. Trocar por “aceitas as 5 correcoes das tres conferencias”. (`app/docs/RELATO.md:1,2,5,1536,1542,1550`)
- Ponteiro do C9 deslocado. Trocar `app/ponto/services/teto_na_lista.py:69` por `app/ponto/services/teto_na_lista.py:68-69`. A chamada ao histórico está em 68. A linha 69 extrai o dia julgado.
- Se o texto pretende ser corte direto depois do aval do Ronald, explicitar “corte Ronald”. A redação atual “Corte de codigo” não contém a expressão literal exigida para alteração direta de ordem e escopo. (`CLAUDE.md:208-212`)

**CONFERIDO**

- Classes dos bloqueios: borda da competência e turno vivo. (`app/docs/RELATO.md:1354,1499`)
- Espelho recorta células pela competência, fechamento entrega o envelope mensal, C9 consulta o histórico e turno vivo monta marcos e papéis próprios. (`app/ponto/services/espelho.py:1107-1109,1191`; `app/ponto/services/fechamento.py:819,840-841,987`; `app/ponto/services/teto_na_lista.py:68-69`; `app/ponto/turnos.py:1958-1959,2280-2312`)
- Nome canônico, célula vermelha, 14 sítios do motor, quatro invariantes e seis desenhos conferem. (`app/core/contratos_estruturais.py:225-231`; `app/docs/CORTES.md:769-775,827-831`; `app/docs/PROMPTS.md:3700,4049`; `app/docs/RELATO.md:1491,1493`)

**NOTAS**

- A classificação como “degrau 2 da escada” está [nao verificado]. O LACO automático não disparou, segundo `app/docs/RELATO.md:1499`.
- A entrada única deve contemplar também as duas montagens internas do motor. Toque além dos 14 sítios exige novo `!`. (`app/ponto/motor_calculo_v2.py:501-554,970-985`; `app/docs/CORTES.md:772,828,831`)
- O novo texto permanece pendente de aprovação, conferência verde e recibo. (`app/docs/RELATO.md:1,1550`; `CLAUDE.md:220-225`)

Conferência por leitura. Nenhum arquivo alterado.

## 19/12 11:48 · sessao 8784d2653045 · - · - · origem=Ronald (tmux)

**Portão corrigido.** Os onze pares do HJ-026 e os três domingos da competência 10 estão abrangidos. `CORTES.md:736,746,749-751`, `RELATO.md:10275`.

**Divergências:**

- «aceitas as 4 correcoes das duas conferencias» deve dizer «aceitas as 5 correcoes das tres conferencias». `RELATO.md:1,2,5`.
- O ponteiro «linha com 'dez pares de domingo'» deve ser substituído por `app/docs/RELATO.md:10275`. O registro literal é «os 10 domingos batem (5 por colab) e ha um 11o, col129 02/11».
- Rotular o impacto conforme LEI-AKITA 8: «col988, 472 min de HE sem decisao residuais na candidata t10 (196 em 16/10 e 276 em 29/10)». `CLAUDE.md:29-30`, `RELATO.md:57`.

**Identidades comprovadas:** col129 em 25/10, 08/11, 15/11 e 02/11. Col155 em 25/10, 01/11, 08/11 e 15/11, dedutíveis dos cinco domingos consecutivos registrados de 18/10 a 15/11. Restam 22/11 e os dois pares de 29/11, cuja distribuição nominal está [nao verificado]. Todos estão cobertos pelo texto. `BACKLOG.md:757`, `RELATO.md:48,1115,10275,11182`, `CORTES.md:736,751`.

**Notas:** preservar os 180 min de intrajornada da comp 10, os 747 min de col879 para redecisão, a exceção da dobra pelo ciclo e o DIFF 10–12. `RELATO.md:48`, `CORTES.md:749-751,795`. Os 2404 min são antecipação coletiva dos dez domingos. `RELATO.md:100`.

O impacto integral atual do encerramento está [nao verificado]. Caso a decisão seja tomada pelo rito do LACO(c), a medida integral pela função real deve preceder a escolha de redução ou redesenho. A lista deve atender tanto ao prazo do pouso quanto ao novo prazo do export. `CORTES.md:735,739`. [nao verificado]

## 19/12 11:48 · sessao 2578f9a1fff0 · - · - · origem=Ronald (tmux)

**Origem recomendada:** `gravar_tipo_ausencia`, escritor operacional único do cadastro, com validação e aviso pela tela. As duas rotas convergem nesse serviço. `app/ponto/services/ausencia.py:1987-2000`, `app/ponto/views_tipos_ausencia.py:57-96`, `app/ponto/urls.py:85-86`.

- A inativação de tipo utilizado pode comprometer inclusive ausências rejeitadas reversíveis. `app/ponto/models.py:612-613`, `app/ponto/services/ausencia.py:1495-1554`.
- A flag `parcial` autoriza lançamento por minutos. Alterá-la pode mudar a classificação das ausências existentes. A autoridade da cobertura é `cobre_parte_do_dia`. `app/ponto/turnos.py:2656-2689`.
- A trava de cadastro não elimina o cache obsoleto entre processos nem o fallback congelado. `_do_banco()` devolve `None` em falha ou vazio, `vigente()` usa fallback e `efeito_vigente()` sempre consulta `vigente()`. `app/ponto/catalogo/ausencias.py:240-295`.
- O push anterior ao commit é defeito herdado, já destinado à O-OUTBOX. A nova intercalação tem produtores identificados no código, mas ocorrência efetiva [nao verificado]. `app/docs/BACKLOG.md:2234`, `app/ponto/services/cartorio.py:1195-1214`, `app/config/crons.py:671`.
- O acervo sem catálogo já tem destino de lista ao DP. `app/docs/BACKLOG.md:2093`.

Nenhuma API estrita ou histórica de efeito foi identificada no catálogo. A preservação do histórico está declarada, mas o efeito retroativo de tipos inativos carece de decisão específica de lei. `app/ponto/models.py:612-613`, `app/ponto/catalogo/ausencias.py:240-359`.

## 19/12 11:47 · sessao d3740143de8f · - · - · origem=Ronald (tmux)

**B3 — regressão da a7 na cura do A3.** A prova de zero aceita uma resposta que agrega folga, falta de escala, template incompleto e fase desconhecida. O defeito lógico está demonstrado em `app/ponto/services/dia_pago.py:481-493` e `app/escala/utils.py:2418-2433`. Dano financeiro ou alteração numérica efetiva em produção [nao verificado].

A autoridade existente é `EscalaColaborador.eh_dia_trabalho`, cujo contrato preserva `True`, `False` e `None`, inclusive quando lê `CelulaDia.trabalha`. `app/escala/models.py:1216-1244,1399-1403,1514-1521`; `app/docs/LEIS.md:73`.

O diagnóstico de previsto cego já distingue ausência de vínculo, ausência de tipo, fase indefinida e marcos incompletos. `app/escala/services/previsto_cego.py:69-115`.

Para as bordas do vínculo empregatício, a autoridade existente é `_fora`, cujo resultado alimenta `grade_da_celula` e o cartório. `app/escala/services/leitor_celula.py:15-31,38-65,517-523`; `app/ponto/services/cartorio.py:1307-1311`.

**Cura proposta:** conservar o contrato numérico de `minutos_previstos_do_dia`. Na prova de zero, aceitar dias sem linha somente mediante folga comprovada (`False`) ou exclusão pela autoridade do vínculo. Para jornada desconhecida, conservar `None` na projeção dos totais, conforme `app/relatorios/cartao_pela_celula.py:194-204`.

**RED:** cartão parcial pela porta `_coletar_dados_espelho` com SUPRIME lavrado e segundo dia sem linha, em escala sem fase ou célula `trabalha=None`; consultar o juiz real e exigir que a projeção preserve o previsto não comprovado. A a7 emprega dublê com retorno impossível nesse caminho. `app/relatorios/tests/test_lavratura_parcial.py:193-237`; `app/relatorios/pdf_espelho.py:240-247`.

**Censo:** 14 chamadas herdadas e uma nova, em 14 arquivos.

- `app/escala/regua_defesa.py:357`
- `app/escala/services/previsto_cego.py:111`
- `app/escala/services/leitor_celula.py:539`
- `app/escala/folgas.py:744`
- `app/ponto/calculador/periodo.py:515`
- `app/ponto/calculador/alimentacao.py:604`
- `app/ponto/models.py:900`
- `app/ponto/services/espelho.py:1214,1341`
- `app/ponto/motor_calculo_v2.py:1425`
- `app/ponto/management/commands/diff_calculador.py:515`
- `app/ponto/management/commands/e6_piso_autopsia.py:124`
- `app/folha/export.py:1070`
- `app/folha/porta_export.py:589`
- `app/ponto/services/dia_pago.py:492` — nova.

Alterar globalmente o retorno para `None` afeta inclusive somas diretas da falta aprovada e do espelho. `app/ponto/models.py:900`; `app/ponto/services/espelho.py:1341`.

Reprodução executada, impacto em produção e RED confirmado [nao verificado].

## 19/12 11:47 · sessao 951958ca0164 · - · - · origem=Ronald (tmux)

B1 e B2 são regressões da recusa introduzida pela obra, já possíveis na a6. B3 acrescenta um erro específico na tentativa de curar A3. `app/ponto/services/cartorio.py:1122,1157,1214,1429-1451`, `app/ponto/services/dia_pago.py:478-493`.

- O push anterior ao commit é defeito herdado e já registrado expressamente em **O-OUTBOX-PUSH-ANTES-DO-COMMIT**, com destino definido. `app/docs/BACKLOG.md:2234`.
- O produtor de B1 existe pelas portas de cadastro e cron. O cache local tem TTL de 60 segundos, de modo que a releitura pode observar a alteração concorrente após expiração. A ocorrência efetiva em produção [nao verificado]. `app/ponto/services/ausencia.py:1987-2000`, `app/ponto/catalogo/ausencias.py:257-281`, `app/config/crons.py:671`.
- B2 propaga pelo `apos_julgar`, desfazendo a correção do Plano de Folgas. `app/escala/folgas.py:387-409`, `app/ponto/portas/celula.py:540-563`, `app/escala/views_plano_folgas.py:134-135,181-182,244-254`.
- A catraca se resolve restaurando as guardas e a contagem no laço original, com a remoção da pré-conferência. Os tetos permanecem conforme a declaração existente. `app/core/tests/test_tripwire_contagem_de_pendencia.py:134-146,358-381`.

Recomendo decisão C, com validação no cadastro segundo MENOS-E-MAIS. A simples retirada da exceção sem salvaguarda do acervo permitiria interpretar efeito `None` como DESCONTA e SUPRIME parcial como supressão integral. O acervo sem efeito já recebeu destino de lista DP, com seis registros medidos em novembro, três aprovados em competências entregues e zero em aberta. `CLAUDE.md:175-180`, `app/ponto/services/dia_pago.py:425-443`, `app/docs/BACKLOG.md:2093`.

Nenhum teste executado ou arquivo alterado. [nao verificado]

## 19/12 11:47 · sessao f43155102b0b · - · - · origem=Ronald (tmux)

**Três falhas do x1**

- **F7c — montagem.** A saída às 22h está a 60 minutos da borda das 21h. O modo duração exige distância superior a 90 minutos para reconhecer a pausa interna. Resultado: dois pares, 60+240=300 minutos. Para exercer a reserva F7c, montar E21/S22:31/E23:31/S03 e afirmar primeiro a geometria e a classe `EFEITO_RESERVADO_FATIA_1`. O legado reservado conserva T360, base financeira360 e HE0. A resposta legal do art. 71 §2 é T300, permanecendo pinada sua correção ampla. `app/ponto/tests/test_intervalo_regressoes_f17.py:108-116`, `app/ponto/turnos.py:393-436`, `app/ponto/juiz_batida.py:372-373,899-913`, `app/ponto/tests/test_o280_bateria_da_lei.py:2102-2126`. A execução da geometria corrigida está [nao verificado].

- **Plantão — defeito de produção herdado, bloqueante pelo escopo D1.** P1440 e T1410 passaram. Atraso deveria ser 30 pela L-093. `MotorPlantao` chama `Motor12x36.calcular_periodo`, que termina sem chamar o escritor de pontualidade. Reutilizar `_julgar_pontualidade`, que já contempla bordas coincidentes mediante `turno_cruza_meia_noite`. HE0 decorre de 1410−1440, com mínimo indenizado histórico de 60. `app/ponto/motor_calculo_v2.py:3340-3370,4006-4009,2655-2669,2176-2187`, `app/escala/servico_jornada.py:104-111`, `app/docs/LEIS.md:113`, `CLAUDE.md:162-167`. O restante das assertivas e a execução independente na main estão [nao verificado].

- **Teto temporal — montagem do relógio.** A fixture grava as batidas com relógio de 19/12 às 10h, antes de congelar 17/12 às 06:57. Cada gravação aciona o cartório pelo `post_save`, usando o instante corrente. Assim, a montagem já atravessou o encerramento que pretende testar. Construir a fixture sob o relógio correto, verificar zero perguntas às 06:57 e duas às 07:05, mantendo o controle do turno aberto. `app/ponto/tests/test_intervalo_regressoes_f17.py:22,48-50,175-193`, `app/ponto/signals.py:167-171,97-114`, `app/ponto/services/cartorio.py:2439-2448,1690-1701,1335-1342`, `app/ponto/turnos.py:2074-2091`.

Arquivos da cura desses três grupos: `app/ponto/motor_calculo_v2.py:4006` e `app/ponto/tests/test_intervalo_regressoes_f17.py:108,175`. Nenhuma alteração realizada.

## 19/12 11:46 · sessao 3492816be3c0 · - · - · origem=Ronald (tmux)

**72 erros, uma regressão de produção.** A f17 introduziu `self._base_financeira_main(ps)` no teto importado pelo oráculo, mas `_ContextoPontualidade` ficou sem esse método. `app/ponto/motor_calculo_v2.py:1338`, `app/ponto/calculador/regras.py:118-121`.

- x₁: 16 B2 e 2 B3, total 18.
- x₂: 1 ContratoDaTroca, 5 V3Absurdo, 10 V3Familia3, 6 V3Frota, 4 V3Propriedades, 28 V3Reapontar, total 54. Todos convergem para `regras.py:287` e `motor_calculo_v2.py:1338`, conforme as pilhas fornecidas.

A falha alcança a lavratura do oráculo e o DIFF pela entrada real de um dia fechado sujeito à pontualidade. A lavratura sombra possui isolamento transacional. Incidência efetiva em produção [nao verificado]. `app/ponto/services/fechamento.py:1508-1544`, `app/ponto/management/commands/diff_calculador.py:466`.

A cura mínima do erro é chamar o método estático pela própria classe `MotorBase`, preservando também o dublê `_Teto`. `app/ponto/motor_calculo_v2.py:2070`, `app/ponto/tests/test_l093_trabalhado_real.py:27-47`.

**A cura financeira exige transportar a decisão completa.** A projeção atual elimina `decisao_intervalo` e os períodos mínimos não possuem esse campo. `app/ponto/calculador/alimentacao.py:350,683`, `app/ponto/calculador/regras.py:169-181,280-287`, `app/ponto/calculador/periodo.py:475-479`.

Os limites da HE e o piso também precisam consumir a base histórica entregue pelo juiz. Hoje, a alimentação descarta a decisão conservada e entrega o previsto cadastral a esses cálculos. O exemplo comercial da f17 produziria HE80 no oráculo, quando a conservação exige 560−540=20. Execução posterior à cura [nao verificado]. `app/ponto/tests/test_intervalo_regressoes_f17.py:128-136`, `app/ponto/calculador/alimentacao.py:618-638,689-690`, `app/ponto/calculador/regras.py:857-883,913-927`.

A releitura v3 sofre a mesma lacuna na régua de mínimo, pontualidade e HE. `app/ponto/calculador/periodo.py:201-208,415-424,627-636,776-790,838,877`. Chamador de produção da releitura não localizado na cópia.

A catraca deve alcançar o helper transitivo do teto e exigir a presença e alimentação do novo campo. Hoje ela mede somente os acessos diretos ao período. `app/ponto/tests/test_fronteira_pontualidade_completa.py:39-52,68-98`. Acrescentar aos REDs financeiros da f17 a conferência pela porta do oráculo e pela releitura, seguindo a prova de identidade da decisão já existente em `app/ponto/tests/test_intervalo_nucleo_oraculo_f2.py:57-80`.

Regras aplicáveis à cura: L-001, L-002, L-003, L-093 e L-110. `app/docs/LEIS.md:59-61,113,138`. Nenhum arquivo alterado ou teste executado.

## 19/12 11:45 · sessao efb6b826f3de · - · - · origem=Ronald (tmux)

**B-I28 — a regra fecha T735 e HE0.** A divergência antiga da releitura continua pinada.

- Cadastro N12S: 19–07, duração60, previsto publicado660 e previsto0 na folga seguinte. Janela ligada, piso0, teto60. `app/ponto/tests/test_o280_bateria_da_lei.py:1261,4980,5141`
- Primeiro par: 18:51–07:04. A entrada conta desde 19:00. A RAMO2 conserva os quatro minutos posteriores às 07h. Trabalhado724, base de HE720. `app/docs/LEIS.md:117`, `app/ponto/motor_calculo_v2.py:1938-2009`
- Segundo par: 07:32–07:43 = 11 minutos trabalhados. Pertence à jornada anterior e sua base de HE devida é zero. `app/docs/LEIS.md:117,119`
- Na classe multipar conservada, aplica-se a valoração histórica sem desconto escalar e com indenização60. Portanto, T724+11=735, HE0. `app/ponto/juiz_batida.py:895-913,1036`, `app/ponto/motor_calculo_v2.py:2179-2198`

**Gêmeo da f17:** deve continuar afirmando T735, I60, HE50=11, conforme o mecanismo histórico medido. A releitura de ensaio recebe base720+11, compara com 660+min(60,60)=720 e, superados dez minutos de tolerância, publica HE11. `app/ponto/calculador/periodo.py:394-424,875-878`, `app/ponto/tests/test_o280_bateria_da_lei.py:5254-5264`

**Pinado:** continua cobrando HE0, até a cura O287-I28. A emenda RAMO2 resolve a antiga dúvida do trabalhado, mas o defeito de ancoragem permanece no caminho da releitura. `app/ponto/tests/test_o280_bateria_da_lei.py:5269-5289`, `app/docs/PROMPTS.md:1250`

A f18 deve corrigir os comentários desatualizados da matriz e dos dois testes, conservar as assertivas discriminantes do gêmeo e do pinado e exercer a leitura após corrigir o `AttributeError`. `app/ponto/tests/test_o280_bateria_da_lei.py:932,5165,5219,5254,5269`

Resultado numérico executado da f17 e comparação independente com a main [nao verificado].

## 19/12 11:44 · sessao cef53c33d383 · MOTOR-VIRA-FATIA-V3-1912-1145 · verificador · origem=Code

RESUMO: vermelho | proximo: explicitar os 11 pares no portao e reconferir | onde: app/docs/CORTES.md:749, app/docs/RELATO.md:10270

## DIVERGÊNCIA — uma

**Col129 em 02/11 continua fora da enumeração literal do portão.** A data é uma segunda-feira e corresponde ao 11º par do HJ-026. O item 1 restringe a enumeração de col129 e col155 aos domingos. (`x_1_aval.txt:2`, `app/docs/RELATO.md:10270`)

A lei escrita já resolve a divergência. O MOTOR-1N-ALCANCE-E-DOBRA determina que os 11 pares sejam caso de origem e PRONTO. (`app/docs/CORTES.md:746,749`)

**Frase exata para corrigir o item 1:**

> A DIA recebe como caso de origem e portao do pouso os casos da MOTOR (todos os 11 pares do HJ-026, incluidos os dez pares dos domingos das comps 11 e 12, os dois pares de 29/11 e col129 em 02/11 da comp 11, mais os tres domingos da comp 10: col129 11/10, col155 04/10 e 18/10, col879 16/10, col988). [nao verificado]

Fundamento: `app/docs/CORTES.md:736,746,749-751`, `app/docs/RELATO.md:10270`.

## 1. As quatro correções

| Correção | Conferência |
|---|---|
| Dois pares de 29/11 | Entrou. `x_1_aval.txt:2`, `CORTES.md:751` |
| Precisão de 1626,6 e 1755,6 min | Entrou. `x_1_aval.txt:5`, `RELATO.md:47` |
| Construção em arquivos livres | Entrou. `x_1_aval.txt:4`, `.claude/skills/raias-e-pouso/SKILL.md:36-40` |
| Inclusão de 22/11 e alcance integral do portão | Parcial. 22/11 entrou, 02/11 ficou de fora. `x_1_aval.txt:2`, `RELATO.md:10270` |

## 2. Portão, par a par

A sonda registra dez pares de domingo, cinco por colaborador, mais col129 em 02/11. (`app/docs/RELATO.md:10270`)

| Par | Colab | Dia | Comp. | Cobertura pelo item 1 | Prova |
|---:|---|---|---:|---|---|
| 1 | 129 | 25/10 | 11 | Sim | `RELATO.md:1114` |
| 2 | [nao verificado] | 01/11 | 11 | Sim | `CORTES.md:736` |
| 3 | 129 | 08/11 | 11 | Sim | `RELATO.md:47` |
| 4 | 129 | 15/11 | 11 | Sim | `RELATO.md:47` |
| 5 | 155 | 15/11 | 11 | Sim | `RELATO.md:47` |
| 6 | [nao verificado] | 22/11 | 12 | Sim | `CORTES.md:736` |
| 7 | [nao verificado] | 29/11 | 12 | Sim | `CORTES.md:751` |
| 8 | [nao verificado] | 29/11 | 12 | Sim | `CORTES.md:751` |
| 9 | [nao verificado] | [nao verificado] | 11 ou 12 | Sim, pelo conjunto dos domingos | `CORTES.md:736`, `RELATO.md:10270` |
| 10 | [nao verificado] | [nao verificado] | 11 ou 12 | Sim, pelo conjunto dos domingos | `CORTES.md:736`, `RELATO.md:10270` |
| 11 | 129 | 02/11 | 11 | **Fora da enumeração** | `RELATO.md:47,10270` |
| 12 | 129 | 11/10 | 10 | Sim | `CORTES.md:749` |
| 13 | 155 | 04/10 | 10 | Sim | `CORTES.md:749` |
| 14 | 155 | 18/10 | 10 | Sim | `CORTES.md:749` |

Cobertura conferida contra `x_1_aval.txt:2`. Os caminhos abreviados de CORTES e RELATO pertencem a `app/docs/`.

## 3. Veracidade dos trechos mudados

- **RELATO:1 — correto.** É a lei de 19/12 às 11:39 que devolveu a V2 por faltar 22/11. (`app/docs/RELATO.md:1`)
- **22/11 e 29/11 dentro dos 2404 min — correto.** Ambas as datas integram a sonda de 17/12, cujo total é de 2404 minutos de antecipação nas competências 11 e 12. (`app/docs/CORTES.md:736`, `app/docs/RELATO.md:99`)

Nenhuma falsidade adicional identificada nesses dois trechos.

## NOTAS para o contrato

- Completar as chaves nominais dos onze pares e registrar o resultado pela regra de cada um. (`app/docs/CORTES.md:746,749`)
- Os 2404 min são coletivos. O impacto individual da comp 12 está [nao verificado]. O próprio aval manda medi-lo antes da lista. (`x_1_aval.txt:5`, `app/docs/RELATO.md:47`)
- Preservar os 180 min de intrajornada da comp 10 e rotular os 472 min de col988 como HE sem decisão residual da candidata t10. (`app/docs/RELATO.md:47,56`)
- Preservar o DIFF das competências 10–12 e a exceção da dobra devida pelo ciclo. (`app/docs/CORTES.md:750-751`)

**Identidade Git do hash informado:** [nao verificado].

## 19/12 11:42 · sessao 37df0631c35d · APP-MENSAGENS-MSG-0 · construtor · origem=Code

RESUMO: achado 1 | proximo: Code executar suite e RED contra c19 | onde: app/ponto/tests/test_envio_justificativa_unico.py:477

## Alteração

Somente o teste R14 foi alterado. Os quatro subcasos web por entrada agora utilizam uma escala real de 19h às 7h, com entrada registrada às 19h e saída faltante. A montagem reaproveita a escala do E6 e verifica a existência da célula gerada. (`app/ponto/tests/test_envio_justificativa_unico.py:214`, `:489`, `:519`).

No caso do envelope, a grade é gerada antes do nascimento da cobrança. Essa ordem preserva o cenário de envelope pré-existente, pois o cartório pode emitir cobrança de furo durante o primeiro envio. (`app/ponto/services/cartorio.py:2159`, `app/ponto/tests/test_envio_justificativa_unico.py:512`).

## Subcasos corrigidos

Estados esperados por leitura do código, com execução pendente **[nao verificado]**.

| `origem_cobranca` | Módulo nascente | Estado esperado após o ato |
|---|---|---|
| False | `turno_aberto` | Vivo, pela saída faltante. |
| False | `batida_ausente` | Vivo, pelo marco S das 07h apagado. |
| True | `turno_aberto` | Ambas as cobranças vivas, reenvio recusado. |
| True | `batida_ausente` | Ambas as cobranças vivas, reenvio recusado. |

Fundamento comum aos quatro casos em `app/ponto/services/cartorio.py:1722`, a cobrança protesta enquanto seus marcos continuam sem lastro. O cartório também contempla o furo parcial e atualiza os marcos faltantes de `batida_ausente` (`:2172`).

O controle julga expressamente as duas cobranças antes do reenvio, confirma a mesma justificativa pendente e exige a recusa com estado idêntico. (`app/ponto/tests/test_envio_justificativa_unico.py:523–535`).

## RED-CERTO

**Mutante:** retirar o filtro `modulo_origem__in=COBRANCAS_DO_TURNO` da comparação da origem viva em `app/ponto/services/justificativa.py:139–144`.

Com a produção da c19, a asserção da linha 540, através de `conferir_resposta` na linha 86, deve falhar nos dois subcasos web por entrada com envelope pré-existente, recebendo `erro` quando exige `sucesso`. O anexo x_2 demonstra essa recusa. RED da montagem corrigida **[nao verificado]**.

As asserções de mesma J, texto atualizado, vínculo e unicidade permanecem nas linhas 546–554.

## Verificação

- Sintaxe Python e `git diff --check` aprovados.
- Diff restrito ao R14, com 25 inserções e 2 remoções.
- Ruff, suíte Django e mutante **[nao verificado]**. Certificação pendente pelo Code e opus. [nao verificado]

## 19/12 11:42 · sessao 8c0d2bb17507 · MOTOR-LE-O-TURNO · leitura · origem=Code

RESUMO: vermelho | proximo: rodar a sonda na sombra da main e recuperar as chaves dos DIFFs das candidatas | onde: app/docs/CORTES.md:736

A sonda segue o envelope transacional de x_2. Para obter as rubricas diárias exatas do motor, captura os insumos finais do fechamento e interrompe a preparação do DiaPago antes do bloco de persistência. Assim, utiliza a soma e a atribuição de rubricas existentes no produto. `app/ponto/services/fechamento.py:1389,1463-1498`, `app/ponto/services/dia_pago.py:377-395`.

```python
import json
import logging
import sys
from collections import Counter, defaultdict
from datetime import date
from unittest.mock import patch

from django.db import connection, transaction
from django.utils import timezone

from colaboradores.models import Colaborador, Empresa
from folha import porta_export
from folha.export import classificar_export, competencia_entregue
from escala.servico_jornada import turno_cruza_meia_noite

from ponto import turnos as t
from ponto import juiz_batida as juiz
from ponto.models import DiaPago, DecisaoHE
from ponto.motor_calculo_v2 import Motor12x36
from ponto.janelas import periodo_apuracao, periodo_apuracao_atual
from ponto.services import fechamento as f
from ponto.services import dia_pago as dp
from ponto.services import teto_na_lista as teto
from ponto.services.espelho import espelho_do_colab
from ponto.services.gestao_he import estado_por_dia, estado_do_dia
from ponto.services.he_pendente_lavrado import (
    data_do_dia, minutos_fora_do_dia,
)
from ponto.management.commands.e6_oraculo import (
    InsumosDoDono, minutos_do_espelho,
)

ANO = 2026
MESES = (10, 11, 12)
NV = '[nao verificado]'
EPS = 1e-7

# periodo_apuracao(mes, ano, dia_corte=21)
# app/ponto/janelas.py:22
JANELAS = {m: periodo_apuracao(m, ANO, 21) for m in MESES}
INI = JANELAS[10][0]
FIM = JANELAS[12][1]

logging.disable(logging.CRITICAL)

lidos = Counter()
achados = Counter()
erros = Counter()
casos = defaultdict(list)
exposicao = {}
f7c_achados = set()


def competencia(dia):
    # periodo_apuracao_atual(data, dia_corte=21)
    # app/ponto/janelas.py:36
    return periodo_apuracao_atual(dia, 21)[1].month


def local(ts):
    return timezone.localtime(ts).isoformat() if ts else None


def imprimir(**dados):
    print(json.dumps(dados, ensure_ascii=False, default=str))


def erro(grupo, cid, dia, mes, exc):
    erros[grupo] += 1
    tb = exc.__traceback__
    while tb is not None and tb.tb_next is not None:
        tb = tb.tb_next

    onde = (
        f'{tb.tb_frame.f_code.co_filename}:{tb.tb_lineno}'
        if tb is not None else NV
    )

    # Sem mensagem da excecao: pode conter dado pessoal.
    imprimir(
        grupo='ERRO_' + grupo,
        colab=cid,
        dia=dia,
        competencia=mes,
        rubricas_main_min=None,
        excecao=type(exc).__name__,
        onde=onde,
    )


def tentar(grupo, cid, dia, mes, fn):
    lidos[grupo] += 1
    try:
        # Savepoint para uma falha SQL nao inutilizar a leitura seguinte.
        with transaction.atomic():
            return fn()
    except Exception as exc:
        erro(grupo, cid, dia, mes, exc)
        return None


def incluir(grupo, cid, mmdd, **extras):
    dia = (
        mmdd if isinstance(mmdd, date)
        else date.fromisoformat(f'{ANO}-{mmdd}')
    )
    casos[cid, dia].append((grupo, extras))


# H: inventario de origem, inclusive ambos os pares de 29/11.
# app/docs/CORTES.md:736; app/docs/RELATO.md:45
for cid, dia in (
    (129, '10-11'),
    (155, '10-04'),
    (155, '10-18'),
    (129, '10-25'),
    (129, '11-08'),
    (129, '11-15'),
    (155, '11-15'),
    (129, '11-02'),
    (129, '11-29'),
    (155, '11-29'),
):
    incluir('H_ORIGEM', cid, dia)

# F: casos financeiros do inventario.
# app/docs/RELATO.md:54; x_1, secao 1.
for cid, dia in (
    (879, '10-16'),
    (988, '10-16'),
    (988, '10-29'),
    (924, '09-21'),
    (934, '10-16'),
    (865, '10-12'),
):
    incluir('F', cid, dia)

# J: complemento, E6, NOTURNO, REMEDE-R1 e DIA-DO-PAR.
# x_1, secao 1; app/docs/BACKLOG.md:2552
for cid, dia in (
    (174, '10-26'),
    (865, '11-08'),
    (174, '11-14'),
    (200, '10-29'),
    (200, '11-02'),
    (218, '11-14'),
    (296, '11-02'),
    (382, '11-10'),
    (516, '10-23'),
    (727, '11-10'),
    (727, '11-11'),
    (110, '11-12'),
    (113, '10-30'),
    (113, '11-01'),
    (37, '11-14'),
    (841, '11-16'),
    (218, '11-21'),
    (218, '11-30'),
    (272, '12-03'),
    (601, '11-22'),
    (857, '11-28'),
    (911, '10-06'),
    (922, '10-29'),
    (1010, '11-04'),
    (1010, '11-05'),
    (302, '12-06'),
    (992, '12-01'),
):
    incluir('J', cid, dia)

# Dias civis adjacentes para conferir a cauda pelo juiz.
# app/docs/RELATO.md:10987
incluir('J_CAUDA', 516, '10-24')
incluir('J_CAUDA', 727, '11-12')

incluir('I_CONTRAPROVA', 868, '11-16')
incluir('H_CENSO', 788, '09-30')
incluir('H_CENSO', 788, '10-02')
incluir('H_CENSO', 451, '10-23')

# F7c: quatro colaboradores documentados.
# app/docs/RELATO.md:1477
F7C = {81, 788, 936, 369}


# V: consultas reais no instante informado.
def medir_vivo(c, instante):
    # turno_aberto_de(colaborador, agora=None, *,
    #                 hoje=None, para_apuracao=False)
    # app/ponto/turnos.py:2327
    individual = t.turno_aberto_de(c, instante)

    # turnos_abertos_de(colaboradores, agora=None, *,
    #                  celulas=None, batidas=None)
    # app/ponto/turnos.py:2354
    lote = t.turnos_abertos_de([c], instante)[c.pk]

    # sequencia_na_jornada(colaborador, ts)
    # app/ponto/turnos.py:2454
    sequencia = t.sequencia_na_jornada(c, instante)

    # proximo_tipo_de(colaborador, agora=None)
    # app/ponto/turnos.py:2538
    proximo = t.proximo_tipo_de(c, instante)

    return {
        'consulta': local(instante),
        'presenca_individual': bool(individual),
        'presenca_lote': bool(lote),
        'sequencia': sequencia,
        'proximo_tipo': proximo,
    }


def censo_h_v(c, agora):
    # turnos_do_colab(colab, ini, fim, celulas=None, *,
    #                 batida_reapresentada=None, ate=None)
    # app/ponto/turnos.py:1864
    turnos = t.turnos_do_colab(c, INI, FIM, ate=agora)

    # pares_separados_pelo_teto(turnos)
    # app/ponto/turnos.py:190
    pares = t.pares_separados_pelo_teto(turnos)

    # medir(hoje=None, competencias=COMPETENCIAS, colaborador=None)
    # app/ponto/services/teto_na_lista.py:39
    medida = teto.medir(
        hoje=min(FIM, timezone.localtime(agora).date()),
        competencias=3,
        colaborador=c.pk,
    )

    if medida['erros']:
        for _ in range(medida['erros']):
            erro(
                'C9', c.pk, None, None,
                RuntimeError('erro declarado pelo medidor C9'),
            )

    achados['C9_MEDIDOR'] += medida['total']

    for p in pares:
        dia = p['data_turno']
        if not INI <= dia <= FIM:
            continue

        extras = {
            'entrada': local(p['entrada'].timestamp),
            'saida': local(p['saida'].timestamp),
            'vao_min': p['vao_min'],
            'teto_min': p['teto_min'],
            'marco_entrada': str(p['hi']),
            'marco_saida': str(p['hf']),
        }

        # Selecao do inventario HJ, pelo dia devolvido pelo juiz.
        # app/docs/CORTES.md:736
        if c.pk in (129, 155) and (
            dia.weekday() == 6
            or (c.pk == 129 and dia == date(ANO, 11, 2))
        ):
            incluir('H_C9', c.pk, dia, **extras)
            achados['H_C9_PARES'] += 1

        if c.pk in (451, 788):
            incluir('H_CENSO_C9', c.pk, dia, **extras)

        if p['hi'] is None or p['hf'] is None:
            incluir('C9_SEM_MARCO', c.pk, dia, **extras)
            continue

        # turno_cruza_meia_noite(hi, hf)
        # app/escala/servico_jornada.py:104
        if not turno_cruza_meia_noite(p['hi'], p['hf']):
            vivo = tentar(
                'V', c.pk, dia, competencia(dia),
                lambda: medir_vivo(c, p['saida'].timestamp),
            )
            incluir(
                'B_C9_DIURNO_CANDIDATO', c.pk, dia,
                **extras,
                vivo_main=vivo,
                identidade_B_vivo_original=NV,
            )
            achados['B_C9_PARES'] += 1

    # Complemento ainda sem dia conhecido, col882.
    # x_1, secao 1; app/docs/BACKLOG.md:2552
    if c.pk == 882:
        for turno in turnos:
            if (
                turno.aberto
                and INI <= turno.data_turno <= FIM
                and turno.entrada is not None
            ):
                incluir(
                    'V_882_CANDIDATO', c.pk, turno.data_turno,
                    entrada=local(turno.entrada.timestamp),
                )

    return True


def minutos_da_linha(linha):
    if linha is None:
        return None

    # CAMPOS_DIA: unidade declarada em app/ponto/services/dia_pago.py:34-44.
    # Horas: app/ponto/models.py:330-344.
    # Minutos: app/ponto/models.py:345-356.
    # Conversao de unidade apenas.
    return {
        campo: float(getattr(linha, campo)) * (
            60 if campo.startswith('horas_') else 1
        )
        for campo in dp.CAMPOS_DIA
    }


class FimDaPreparacao(BaseException):
    pass


def projetar_dia_pago(**kwargs):
    """
    Executa a preparacao real das instancias em memoria.
    Intercepta a entrada no atomic interno antes da persistencia.
    app/ponto/services/dia_pago.py:160-166,377-395
    """
    projetadas = {}

    def impedir_persistencia(*args, **kw):
        frame = sys._getframe(1)

        if (
            frame.f_code is not dp.lavrar.__code__
            or frame.f_lineno != 393
            or 'novas' not in frame.f_locals
        ):
            raise RuntimeError('borda de preparacao inesperada')

        for linha in frame.f_locals['novas']:
            if linha.tipo == DiaPago.TIPO_DIA:
                projetadas[linha.data] = minutos_da_linha(linha)

        # Interrompe ANTES das linhas 394-395.
        raise FimDaPreparacao()

    with patch.object(transaction, 'atomic', impedir_persistencia):
        try:
            dp.lavrar(**kwargs)
        except FimDaPreparacao:
            return projetadas

    raise RuntimeError('preparacao terminou sem interceptacao')


def financeiro(c, mes, agora):
    capturado = {}
    rastros_f7c = {}
    pausas = defaultdict(list)

    orig_forma = f._forma_da_leitura
    orig_calcular = Motor12x36.calcular_periodo
    orig_juiz = juiz.periodos_do_dia

    # periodos_do_dia(celula, tipo_escala, *, com_intervalo=True,
    #     vinculos_por_id=None, ata_recusada=False,
    #     conferir_tipo_nominal=False)
    # app/ponto/juiz_batida.py:225-226
    def observar_juiz(celula, tipo_escala, **kw):
        try:
            r = orig_juiz(celula, tipo_escala, **kw)
        except Exception as exc:
            # O proprio motor pode capturar esta excecao.
            # app/ponto/motor_calculo_v2.py:664-670
            erro(
                'I_JUIZ', c.pk,
                getattr(celula, 'data', None), mes, exc,
            )
            raise

        if celula is not None:
            intervalo = r.get('intervalo') or {}
            pausas[celula.data].append({
                'minutos': intervalo.get('minutos'),
                'fonte': intervalo.get('fonte'),
            })
        return r

    # Motor12x36.calcular_periodo(self, entrada, saida,
    #                           intervalos=(), *, dia_jornada=None)
    # app/ponto/motor_calculo_v2.py:3044
    def observar_calcular(m, *args, **kw):
        p = orig_calcular(m, *args, **kw)

        if c.pk in F7C and p.saida is not None:
            # _intra_real(intervalos)
            # app/ponto/motor_calculo_v2.py:2145
            gozo = m._intra_real(p.intervalos_do_motor)

            # Selecao pela resposta produzida pelo motor.
            # app/ponto/motor_calculo_v2.py:251-263,3068-3083
            if gozo > EPS and p.intra_descontada <= EPS:
                rastros_f7c[id(p)] = (p, gozo)

        return p

    # _forma_da_leitura(fechamento, retornar_objeto)
    # app/ponto/services/fechamento.py:2171
    def observar_forma(fechamento, retornar_objeto):
        frame = sys._getframe(1)

        if (
            frame.f_code is f.recalcular_fechamento_mes.__code__
            and frame.f_lineno == 1389
        ):
            loc = frame.f_locals
            resultado = loc['resultado']
            grupos = defaultdict(list)

            for p in resultado.periodos + resultado.periodos_ft:
                dia = resultado.dia_da_jornada[id(p)]

                grupos[dia].append({
                    'entrada': local(p.entrada),
                    'saida': local(p.saida),
                    'trabalhados_min': p.minutos_trabalhados,
                    'intra_descontada_min': p.intra_descontada,
                    'aberto': p.turno_aberto,
                })

                rastro = rastros_f7c.get(id(p))
                if (
                    rastro
                    and rastro[0] is p
                    and INI <= dia <= FIM
                    and competencia(dia) == mes
                ):
                    chave = (c.pk, dia)
                    if chave not in f7c_achados:
                        incluir(
                            'F7c_CANDIDATO', c.pk, dia,
                            gozo_min=rastro[1],
                            descontado_main_min=p.intra_descontada,
                        )
                        f7c_achados.add(chave)

            # Mesmos argumentos da lavra motor.
            # app/ponto/services/fechamento.py:1463-1498
            capturado['rubricas'] = projetar_dia_pago(
                colab=c,
                mes=mes,
                ano=ANO,
                periodos=resultado.periodos,
                ft_certa=loc['_ft_certa'],
                ft_feriado=loc['_ft_feriado'],
                ft_sem_escala=loc['_ft_sem_escala'],
                orfaos_por_dia=loc['_orfaos_por_dia'],
                faltas_por_dia=loc['_faltas_por_dia'],
                atraso_por_dia=loc['_atrasos_dia'],
                credito_por_dia=loc['_creditos_dia'],
                reflexo_dsr=fechamento.horas_reflexo_dsr,
                banco=fechamento.saldo_banco_horas,
                abono_por_dia=loc['_abono_dia'],
                previsto_por_dia=loc['_prev_dia_m'],
                realizado_por_dia=loc['_real_dia_m'],
                dia_da_jornada=resultado.dia_da_jornada,
                furos_do_motor=loc['_furos_afirmaveis'],
                versao='motor',
                versao_motor=loc['_carimbo_regua'],
                regua_por_dia=loc['_regua_por_dia'],
            )
            capturado['periodos'] = grupos

        return orig_forma(fechamento, retornar_objeto)

    with (
        patch.object(juiz, 'periodos_do_dia', observar_juiz),
        patch.object(
            Motor12x36, 'calcular_periodo', observar_calcular,
        ),
        patch.object(f, '_forma_da_leitura', observar_forma),
    ):
        # recalcular_fechamento_mes(mes, ano, empresa_id=None,
        #     colaborador_ids=None, ..., somente_leitura=False,
        #     lavrar_dias_pagos=False, retornar_objeto=False,
        #     ..., propagar_falha=False, calcular_devido=False,
        #     ..., agora=None, ...)
        # app/ponto/services/fechamento.py:648-653
        leitura = f.recalcular_fechamento_mes(
            mes, ANO,
            colaborador_ids=[c.pk],
            somente_leitura=True,
            lavrar_dias_pagos=False,
            retornar_objeto=True,
            calcular_devido=True,
            propagar_falha=True,
            agora=agora,
        )

    if c.pk not in leitura or 'rubricas' not in capturado:
        raise RuntimeError('fechamento sem apuracao capturada')

    capturado['pausas'] = pausas
    return capturado


def insumos_j(c, mes, agora):
    ini, fim = JANELAS[mes]
    hoje = timezone.localtime(agora).date()

    # espelho_do_colab(colab, hoje, ..., agora=..., periodo_exato=...)
    # app/ponto/services/espelho.py:1260
    #
    # Chama a autoridade_do_periodo(colaborador, ini, fim, *,
    #                             competencia=None).
    # app/ponto/services/espelho.py:1031,1305-1307
    esp = espelho_do_colab(
        c, hoje, ini, fim,
        agora=agora,
        periodo_exato=True,
    )

    # InsumosDoDono(colaborador, ini, fim, hoje, espelho=None,
    #               *, agora, ...)
    # app/ponto/management/commands/e6_oraculo.py:128
    dono = InsumosDoDono(c, ini, fim, hoje, espelho=esp, agora=agora)

    # estado_por_dia(ids, ini, fim)
    # app/ponto/services/gestao_he.py:69
    decisoes = estado_por_dia([c.pk], ini, fim)

    # data_do_dia(d)
    # app/ponto/services/he_pendente_lavrado.py:32
    dias = {
        data_do_dia(linha): linha
        for linha in esp['dias']
    }

    return dias, dono, decisoes


def medir_j(c, dia, dados_j):
    dias, ins, decisoes = dados_j
    linha = dias.get(dia)

    if linha is None:
        return {'espelho': NV}

    marcas = []
    for b in linha['batidas']:
        # dia_do_turno_da_batida(colab, batida=None, *,
        #     reapresentar=False, tentativa=None, com_turnos=False)
        # app/ponto/turnos.py:3070
        julgado = t.dia_do_turno_da_batida(c, b)
        marcas.append({
            'tipo': b.tipo,
            'hora': local(b.timestamp),
            'dia_julgado': julgado,
        })

    # InsumosDoDono.dono(self, data)
    # app/ponto/management/commands/e6_oraculo.py:182
    dono = ins.dono(dia)

    # minutos_do_espelho(linha)
    # app/ponto/management/commands/e6_oraculo.py:242
    minutos_espelho, fonte = minutos_do_espelho(linha)

    # estado_do_dia(vivo, colab_id, data)
    # app/ponto/services/gestao_he.py:98
    estado = estado_do_dia(decisoes, c.pk, dia)

    # minutos_fora_do_dia(d)
    # app/ponto/services/he_pendente_lavrado.py:60
    pendente = minutos_fora_do_dia(linha)

    # Fotografia da decisao vigente.
    # app/ponto/models.py:1322-1372
    # app/ponto/services/gestao_he.py:110-128
    decisao = (
        DecisaoHE.objects.vigentes()
        .filter(colaborador_id=c.pk, data=dia)
        .values('estado', 'minutos_na_decisao')
        .first()
    )

    return {
        'marcas': marcas,
        'dono_E6': dono,
        'espelho_min': minutos_espelho,
        'fonte_espelho': fonte,
        'oraculo_min': ins.oraculo.minutos.get(str(dia)),
        'he_estado': estado,
        'he_pendente_min': pendente,
        'he_decisao_foto': decisao,
    }


def medir_export(empresa, mes):
    # medir(empresa, mes, ano)
    # app/folha/porta_export.py:374
    r = porta_export.medir(empresa, mes, ANO)

    if r['cartao_x_txt'] is None or r['erro_cartao_x_txt']:
        raise RuntimeError('medidor TXT sem resposta')

    # competencia_entregue(empresa_id, mes, ano, registro=False, *,
    #                      exportacoes=None)
    # app/folha/export.py:668
    entregue = competencia_entregue(empresa.pk, mes, ANO)

    # classificar_export(empresa, mes, ano, fechamentos=None, *,
    #                    abertos_gravados=None)
    # app/folha/export.py:879
    itens = classificar_export(empresa, mes, ANO)

    for item in itens:
        exposicao[item['colaborador_id'], mes] = {
            'status_txt': item['status'],
            'retido_he': item['motivo'] == 'he_sem_decisao',
            'competencia_entregue': entregue,
        }

    imprimir(
        grupo='TXT_RESUMO',
        competencia=mes,
        universo=r['universo'],
        classificados=len(itens),
        cartao_x_txt=r['cartao_x_txt'],
        falhas_proprias=r['falhas_proprias'],
        sem_lavratura=len(r['colabs_sem_lavratura']),
        espelho_x_dia_pago_nao_medido=(
            sum(r['espelho_x_dia_pago_nao_medido'].values())
        ),
        entregue=entregue,
    )


def emitir(c, dia, mes, fin, dados_j, gravados):
    rubricas = fin['rubricas'].get(dia) if fin else None

    j = (
        tentar('J_DIA', c.pk, dia, mes,
              

[truncado em 20000 de 28913 caracteres]

_4993 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
