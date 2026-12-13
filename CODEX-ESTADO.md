# CODEX-ESTADO

> Ultima resposta processada: **13/12/2026 16:01** · publicado em **13/12/2026 16:03** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 13/12 16:01 · sessao 3fd99bf14a87 · PAR-PELO-TURNO · leitura · origem=Code

RESUMO: a deduplicação é dependência do aceite da fatia 1, a seleção ainda usa cobertura do dia e a testemunha do TXT ainda refaz o teto | proximo: incorporar os três pontos no v5.2 e medir a he_c32 antes de abrir a he_c33 | onde: app/ponto/motor_calculo_v2.py:1056, app/ponto/adaptador_motor.py:146, app/folha/porta_export.py:362, x_aval.txt:1

## 1. Leitores do v5.2

Comparei os arquivos de produção das duas cópias locais e encontrei os 18 arquivos do anexo. Nas referências abaixo, `07659dc8a:` indica a cópia da base. A classificação **certo**, **errado** ou **não sabe** descreve o caminho lido no código. A íntegra da he_c32, os tracebacks e os efeitos em produção ficam **[nao verificado]**. `x_arquivos_da_obra.txt:1` · `x_aval.txt:1` · `x_triagem_c30.md:3`

### Fatia 1 — seleção, publicação, lavra e veto mínimo

| Contrato que mudou | Base → he_c32 | Leitores de produção e veredito |
|---|---|---|
| `Turno.identidade`, `ParDoTurno.identidade/origem`, `turnos_por_par`, pausas, `vaos_por_par`, `fechos_do_aberto`, `envelopes_c9_por_fragmento` | O adaptador entregava tuplas de instantes e guardava pausa pela entrada. Agora entrega as duas identidades, a origem e os vínculos entre envelope e blocos. `07659dc8a:app/ponto/adaptador_motor.py:36` · `app/ponto/turnos.py:48` · `app/ponto/adaptador_motor.py:22` | **Certo** no transporte em `app/ponto/motor_calculo_v2.py:605::_periodos_via_autoridade` e na consulta de pausa e vão pelo par em `app/ponto/motor_calculo_v2.py:2770::MotorBase.calcular_mes`. **Errado** em `app/ponto/adaptador_motor.py:138::periodos_de_turnos` e `app/ponto/motor_calculo_v2.py:2706::MotorBase.calcular_mes`: a cobertura do dia suprime proposta e pergunta, e a seleção usa essa associação para descartar. `app/ponto/motor_calculo_v2.py:2971::MotorBase.calcular_mes` usa identidade para impedir crédito do parcial junto com o envelope. `app/ponto/motor_calculo_v2.py:3437::MotorTurnoPartido._finalizar_rubricas_do_mes` confere o mesmo turno e os IDs das duas marcas do vão. `x_triagem_c30.md:11` |
| `Turno` fechado, `c9`, `fecho_posicional`, `pausa_do_fecho`, papéis da ata e mapa de marcos | O teto do dia podia separar o par, o realizado consultava a borda posicional e o motor recebia o DNA com `or None`. A cópia fecha até o envelope de 26 h no ramo direto e publica C9 acima do teto do dia, registra o fecho, distingue mapa vazio de mapa ausente em pontos do pareador e admite bordas previstas sem célula. A ata ganha `internas_sem_pausa`, `sobras_da_ata` e `ecos_de_borda`. `07659dc8a:app/ponto/turnos.py:1427` · `07659dc8a:app/ponto/turnos.py:705` · `07659dc8a:app/ponto/motor_calculo_v2.py:982` · `app/ponto/turnos.py:1306` · `app/ponto/turnos.py:1322` · `app/ponto/turnos.py:1462` · `app/ponto/turnos.py:1546` · `app/ponto/turnos.py:1613` · `app/ponto/turnos.py:1627` | **Certo** como leitura da publicação em `app/ponto/adaptador_motor.py:124::periodos_de_turnos`, `app/ponto/turnos.py:716::realizado_dos_turnos` e `app/ponto/turnos.py:794::_pares_marcados`. `app/ponto/turnos.py:1310::parear_turnos` consome as três chaves da ata, podendo guardar, isolar ou pular uma marca. `app/ponto/motor_calculo_v2.py:999::MotorBase._marcos_do_pareamento`, `:1053::MotorBase._turnos_do_juiz` e `:596::turnos_via_autoridade` alimentam as receitas. A indispensabilidade de cada mudança nas entradas certificadas para C09/C11/C12/C36 fica **[nao verificado]**. `x_contrato_v5_1.md:6` · `x_triagem_c30.md:52` |
| Dia do par, `dia_da_jornada`, `VereditoAusente` e falta/DSR | A base fazia associação pelo instante da entrada e `_dia_de` recorria ao civil se a chave faltasse. Agora a correspondência de par e pausa exige os dois IDs. Sem correspondência, há aviso com geometria e sem crédito a dia. Mapa fornecido com chave vazia ou ausente devolve `None` em `_dia_de`. `07659dc8a:app/ponto/motor_calculo_v2.py:987` · `07659dc8a:app/ponto/services/dia_pago.py:126` · `app/ponto/motor_calculo_v2.py:2772` · `app/ponto/services/dia_pago.py:123` | **Não sabe**, explicitamente, em `app/ponto/motor_calculo_v2.py:2772::MotorBase.calcular_mes`. `app/ponto/services/fechamento.py:428::apurar_por_fatia` conserva o aviso sem dia e deduplica pela identidade. `:983::recalcular_fechamento_mes` lê as três causas e `:1193::recalcular_fechamento_mes` preserva a lavra e grava o aviso no caminho de retenção da não exportada. `app/ponto/services/dia_pago.py:213::lavrar` lê o mapa e `:390::lavrar` preserva os dias sem veredito. **Errado** em `app/ponto/services/espelho.py:241::datas_anomalia_janela`, chamado por `:414::montar_dias`: compara `date` com `None`. O reparo mínimo do aviso mensal é da 1, inclusive porque a medição do TXT passa pelo espelho hoje. `app/ponto/motor_calculo_v2.py:3001` · `app/folha/porta_export.py:593` · `x_triagem_c30.md:13` |
| Partição, base, efetivos, pausa, recorte e noturno | A base separava o cálculo por ramo e usava `minutos_base_da_he=None` e `saida_da_base_da_he=None` para significar trabalhado integral como base. Na cópia `_publicar_particao` escreve `base + cauda`, recorte bruto, pausa descontada e base dos fechados, inclusive zero. `pausa_julgada` e `vaos_sem_gozo` são distintos do desconto. O noturno incide pela união das janelas sobre o trabalho. `07659dc8a:app/ponto/motor_calculo_v2.py:235` · `07659dc8a:app/ponto/motor_calculo_v2.py:281` · `app/ponto/motor_calculo_v2.py:117` · `app/ponto/motor_calculo_v2.py:2066` · `app/ponto/motor_calculo_v2.py:2116` | **Certo** como consumo da partição em `app/ponto/motor_calculo_v2.py:1150::MotorBase._noturno_dos_trechos`, `:1164::_escrever_noturnas`, `:1172::_noturno_das_pontas_autorizadas`, `:1183::_aplicar_he_noturna`, `:1202::_escrever_he_diaria` e `:2180::_escrever_dobra_do_dia`. `app/ponto/calculador/regras.py:391::_noturna_da_dobra_cheia` lê o noturno publicado para o par com partição e `:398::particionar_ft` o leva à promoção da folga. `app/ponto/services/dia_pago.py:137::dobra_da_folga_feriado` lê a HE já publicada no C9 e usa a regra comum nos demais. Seus leitores pagadores são `app/ponto/services/fechamento.py:1239::recalcular_fechamento_mes` e `app/ponto/services/dia_pago.py:276::lavrar`. A suficiência financeira do conjunto fica **[nao verificado]**. |
| Foto de `DecisaoHE`, `estado_par`, `medida`, `pendente`, HE e banco | A base carregava sob demanda. Agora `calcular_mes` carrega no início. A publicação separa medida inteira, pendência, recusa e recorte. A contribuição ao banco é por par: trabalhado menos HE paga e menos o retirado da dobra, antes da meta semanal. `07659dc8a:app/ponto/motor_calculo_v2.py:1569` · `app/ponto/motor_calculo_v2.py:1627` · `app/ponto/motor_calculo_v2.py:2156` · `app/ponto/motor_calculo_v2.py:2625` · `app/ponto/motor_calculo_v2.py:3172` | **Certo** no uso da foto por `app/ponto/motor_calculo_v2.py:1650::MotorBase._decisao_he_no_dia`, `:1661::_reter_he_do_c9` e `:1793::_janela_do_dia`. A falha de consulta retorna `desconhecida`. **Lacuna** para consulta não feita: o acesso sem CID também chega a `None` pelo acessor, assim como dia sem decisão em consulta bem-sucedida. `app/ponto/motor_calculo_v2.py:3839::MotorComercial._finalizar_rubricas_do_mes` soma a contribuição por dia. `app/ponto/services/fechamento.py:1400::recalcular_fechamento_mes` leva o saldo ao mensal e `app/ponto/services/dia_pago.py:399::lavrar` ao ajuste. `app/ponto/motor_calculo_v2.py:1631` · `app/ponto/motor_calculo_v2.py:1659` |
| C37, `REGRA_VERSOES`, `versao_he_para` e `grupo_he` | A base aplicava o excedente por par e usava `versao_para` para o cartório. A cópia acrescenta a versão 6 de HE desde 11/2026, por jornada, sem incluí-la na impressão da ata. `07659dc8a:app/ponto/services/cartorio.py:284` · `app/ponto/services/cartorio.py:165` · `app/ponto/services/cartorio.py:286` · `app/ponto/motor_calculo_v2.py:3327` · `app/docs/PROMPTS.md:3840` | **Certo** em `app/core/regua_cct.py:437::get_motor_cct.versao_he_para`, nos dois ramos da fábrica, e em `app/ponto/management/commands/vigiar_motor_autoridade.py:59::Command.handle`. `app/ponto/motor_calculo_v2.py:3327::Motor12x36._apurar_excedente_da_jornada` seleciona a versão, escreve o grupo e levanta quando a falta da alimentação pode mudar a conta. `app/ponto/selecao_periodo.py:37::montar_periodos_de` usa a fábrica direta para montar geometria. `app/folha/porta_export.py:411::_teto_he_sem_medicao` declara o grupo sem medição. |
| `cadastro_x_realidade` da autoridade e `instante_batida` de `_match_marcos` | A base aplicava o afastamento na tolerância e a célula de alinhamento carregava hora de apresentação. A cópia leva a decisão de L-084 do pareamento e, no caminho opt-in, o instante completo. `07659dc8a:app/escala/utils.py:315` · `app/ponto/turnos.py:1587` · `app/escala/utils.py:315` · `app/escala/utils.py:620` | **Certo** em `app/ponto/motor_calculo_v2.py:1857::MotorBase._janela_do_dia`, `:2379::MotorBase.aplicar_tolerancia` e `:3501::MotorTurnoPartido._finalizar_rubricas_do_mes`, que usa o instante para atribuir pontualidade. A volta integral de `escala/utils.py` à base tiraria a entrada e a chave que esse leitor exige. O RED de isolamento e lote está escrito em `app/ponto/tests/test_par_pelo_turno_he_c30.py:414`. |
| `motivos_espelho`, `medicao_par`, `par_nao_medido`, `falhas` e gravação de exportação | A retenção vinha da célula e um zero da tentativa vigente podia liberar sem atestado PAR. Agora o mensal leva o aviso de apuração e o carimbo exige versão e lista explicitamente vazia desde 11/2026. `07659dc8a:app/folha/export.py:1439` · `07659dc8a:app/folha/porta_export.py:1425` · `app/folha/export.py:1460` · `app/folha/porta_export.py:1482` | **Certo** no transporte em `app/folha/export.py:1439::avisos_de_apuracao`, `:1084::classificar_export`, `app/folha/porta_export.py:575::medir`, `:859::lavrar`, `:1354::concluir`, `:1453::estado_da_porta` e `:904::conferir`. `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:219::Command.handle` chama a medição e a conclusão. As três entradas já estão ligadas em `app/folha/views.py:136::gerar_dominio_txt`, `app/folha/models.py:179::ExportacaoDominio.registrar` e `app/folha/management/commands/regerar_txt_dominio.py:84::Command.handle`. **Errado** na origem de parte da evidência, discriminada no item 2. |

### Fatias seguintes e sombra

| Destino | Leitores e efeito hoje |
|---|---|
| **2 — TXT por rubrica** | `app/folha/porta_export.py:319::he_acima_do_teto_por_dia` **lê errado** a ausência de dia e base e deriva o teto. `:395::_teto_he_sem_medicao` **diz que não sabe** para as famílias que reconhece. `app/folha/export.py:795::montar_linhas_export` e `app/folha/views.py:247::_gerar_txt_conferido` usam o fechamento para montar a emissão. O veto mínimo e o aviso de C30 ficam na 1. A prova financeira da emissão de C18/C26 fica na 2. `x_contrato_v5_1.md:54` · `x_contrato_v5_1.md:94` |
| **3 — grade, ata, espelho e calendário** | A base inferia recorte pelas diferenças entre batida e efetivo. `app/ponto/janela_he.py:210::recortes_da_janela_por_dia` agora **lê certo** o recorte publicado, mas na projeção por hora marca colisão com `None`. `:235::ponta_recortada` retorna falso sem distinguir colisão de recorte negado. `app/ponto/services/espelho.py:393::resumo_abertos_do_periodo`, `:429::montar_dias` e `app/colaboradores/services/calendario.py:760::contexto_calendario` usam a forma por hora. O espelho **ainda refaz a ponta** da grade em `:733::montar_dias`, por `app/ponto/janela_he.py:295::marcar_pontas_fora`, e completa pelo relato em `:747::montar_dias`, por `app/ponto/janela_he.py:368::pontas_do_relato`. Também lê `dias_sem_previsto_fora_da_janela`, removido de `ResultadoMes`, como vazio. Isso não transporta as pontas publicadas de C22/C27/C35. `app/ponto/janela_he.py:197::pendencias_dos_pares_por_dia` já as lê, mas a busca encontrou chamadas só nos testes. `07659dc8a:app/ponto/janela_he.py:203` · `07659dc8a:app/ponto/motor_calculo_v2.py:310` · `app/ponto/motor_calculo_v2.py:342` · `app/ponto/services/espelho.py:433` · `app/ponto/tests/test_par_pelo_turno_he_c27.py:125` |
| **3 — consumidores do pareador e da lista de cadastro** | `app/ponto/services/teto_na_lista.py:68::medir` **lê errado**: `pares_separados_pelo_teto` era saída órfã mais entrada aberta e agora devolve par fechado C9. `app/ponto/services/cxr_na_lista.py:79::medir` e `app/ponto/services/espelho.py:1298::espelho_do_colab` transportam o relato publicado. `app/escala/services/propositor.py:117::_dias_batidos`, `:152::_horario_mediano`, `:522::propostas`, `app/ponto/services/triagem_batida.py:178::triagem_bater_ponto`, `app/escala/regua_defesa.py:153::diagnostico_regua`, `app/escala/services/semana_do_posto.py:120::_bateram`, `app/escala/services/meio_periodo.py:168::observado_meio_periodo`, `app/chamados/services/fila_por_causa.py:197::particionar` e `app/ponto/services/diagnostico_escala.py:144::diagnostico_escala` leem a geometria devolvida. A equivalência dessas saídas sob o delta do juiz fica **[nao verificado]**. `07659dc8a:app/ponto/turnos.py:190` · `app/ponto/turnos.py:204` |
| **4 — retratos, PDF e apresentação** | `app/folha/retrato_folha.py:1229::montar_linhas` conserva a linha do item e usa `None` quando a fonte não dá dias, mas a forma de `cadastro_zero` não carrega o novo aviso mensal. `app/folha/retrato_folha.py:102::motivos_diarios`, `app/folha/views.py:396::preview_exportacao` e `app/folha/retidos_pdf.py:90` leem as projeções existentes. `app/relatorios/pdf_espelho.py:628::_build_story` imprime as pontas que recebeu do espelho. `app/ponto/services/he_pendente_lavrado.py:145::apurar.medir` contabiliza a exceção e pode perder o colaborador da foto. Essa falha também alcança o leitor operacional `app/ponto/services/ponta_pequena.py:65::minutos_do_dia`, via `app/ponto/services/he_pendente_lavrado.py:88::minutos_fora_por_dia`. A correção do desconhecido antes dessa perda pertence à 1. A forma visual fica na fatia correspondente. `app/folha/retrato_folha.py:1244` · `app/ponto/services/he_pendente_lavrado.py:84` · `x_contrato_v5_1.md:94` |
| **Sombra e instrumento** | `app/ponto/calculador/alimentacao.py:42::segmentos_do_motor` ainda trata presença de `saida_da_base_da_he` como sinal de cauda em `:169`, embora ela agora seja publicada nos fechados. Também lê o campo removido de dia sem previsto em `:89`. `:370::_rubricas_da_particao_ft` consome a promoção da dobra e `:416::rubricas_por_dia` alimenta a conta legada. Os chamadores são `app/ponto/services/fechamento.py:1533::recalcular_fechamento_mes` e `app/ponto/management/commands/diff_calculador.py:416::Command.handle`. `app/ponto/calculador/periodo.py:550::reler` conserva outra leitura legada da base e da presença de cauda, sem chamada direta de produção localizada. `app/core/medida_turno_do_par.py:431::censo_fontes` lê a forma da herança via `_gap`, cuja detecção de aliases mudou. Esses caminhos dão termômetro, compatibilidade ou diagnóstico estrutural. O aval G2 tira a falha da sombra do aceite e da gravação desta fatia. `app/ponto/calculador/periodo.py:631` · `app/ponto/calculador/periodo.py:782` · `app/core/medida_turno_do_par.py:295` · `app/docs/LEIS.md:159` · `x_aval.txt:1` |

**Como fechei a busca estática.** Cruzei o delta dos 18 arquivos com ocorrências em `app`, `bin` e `scripts`, incluindo templates e chaves lidas por `getattr`, `.get`, índice e `values_list`. Busquei os nomes da tabela e seus predecessores, em especial `_dia_do_turno`, `intervalos_por_entrada`, `entradas_recusadas`, `_separada_pelo_teto`, `_trabalhado_da_base_da_he`, `_escrever_base_da_he`, `dias_sem_previsto_fora_da_janela`, `he_fora_da_janela`, `recortes_he`, `dobra_da_folga_feriado`, `versao_para`, `lavrar`, `classificar_export`, `montar_linhas_export` e `registrar`. Segui `_tdb`, `_pt`, `_janela_s`, `_jm`, `_he_not`, `_marcar_pontas`, `_pontas_do_relato`, `_mre`, `_classificar`, `_classificar_export`, `_abrir_porta`, `_soma_dia_pago`, `_pago_do_dia`, `_linhas_dp`, `_linhas_dp_app`, `_mpd` e `_idd` até o uso, incluindo `_pt` homônimo em outro módulo. A lista acima delimita os leitores diretos e os consumidores que fazem nova interpretação da publicação. Fechamento exaustivo de toda a cadeia transitiva de `Turno` e das rubricas de `DiaPago`, inclusive chamadas dinâmicas, fica **[nao verificado]**. `app/escala/services/propositor.py:520` · `app/ponto/services/triagem_batida.py:137` · `app/api/views.py:2883` · `app/ponto/motor_calculo_v2.py:1998` · `app/ponto/calculador/alimentacao.py:255` · `app/ponto/calculador/alimentacao.py:441` · `app/ponto/calculador/regras.py:932` · `app/ponto/services/espelho.py:419` · `app/ponto/services/espelho.py:449` · `app/ponto/services/fechamento.py:1354` · `app/ponto/services/fechamento_lista.py:74` · `app/ponto/views.py:1313` · `app/folha/views.py:133` · `app/folha/porta_export.py:436` · `app/api/views.py:1421`

## 2. Testemunha do TXT

| Linhas de `app/folha/porta_export.py` | O que fazem hoje |
|---|---|
| `:346` e `:353` | **Refazem dia e base.** A primeira tenta dia civil quando o mapa não responde. A segunda troca base ausente, ou zero sem sinais de publicação, pelo trabalhado. Um zero acompanhado da publicação é preservado. `app/folha/porta_export.py:346` · `app/folha/porta_export.py:353` |
| `:349`, `:362`, `:364`, `:368`, `:371`, `:669` | **Refazem a conta.** Agregam HE, intra e trabalhado, consultam previsto e declarado novamente, calculam a dobra ou `max(0, base − previsto − min(intra, declarado))`, aceitam margem de um minuto e divulgam a divergência. `or 0` nas consultas ainda colapsa ausência em zero. `app/folha/porta_export.py:349` · `app/folha/porta_export.py:362` · `app/folha/porta_export.py:369` · `app/folha/porta_export.py:371` · `app/folha/porta_export.py:669` |
| `:77`, `:108`, `:593`, `:613`, `:626`, `:686`, `:756` | **Misturam reexecução e comparação.** Há nova apuração para confrontar `DiaPago`, nova leitura pelo espelho/PDF e soma de realizado para comparar com o topo. A soma e a comparação são diagnósticos. Buscar outra apuração para produzi-las impede que sirvam como prova de transporte da lavra. `app/folha/porta_export.py:77` · `app/folha/porta_export.py:108` · `app/folha/porta_export.py:593` · `app/folha/porta_export.py:613` · `app/folha/porta_export.py:626` · `app/folha/porta_export.py:686` · `app/folha/porta_export.py:756` · `app/ponto/services/espelho.py:1219` |
| `:395`, `:575`, `:659`, `:679`, `:776`, `:876`, `:913`, `:1482` | **Transportam, declaram cobertura ou bloqueiam.** Recolhem avisos inclusive de retirados, rotulam dia ausente e famílias sem medida, carregam os motivos ao carimbo e exigem a tentativa vigente com versão reconhecida e vazio confirmado. A cobertura de feriados ainda vem dos dias do espelho. A checagem de presença de base em `:408` só testa `None`, portanto deixa passar o zero sem publicação que `:355` depois substitui. `app/folha/porta_export.py:395` · `app/folha/porta_export.py:408` · `app/folha/porta_export.py:575` · `app/folha/porta_export.py:659` · `app/folha/porta_export.py:679` · `app/folha/porta_export.py:776` · `app/folha/porta_export.py:876` · `app/folha/porta_export.py:913` · `app/folha/porta_export.py:1482` |
| `:187`, `:200`, `:229`, `:770` | **Transportam pontas e aplicam a trava de pendência existente.** A soma vem de `minutos_fora_do_dia`, o limite de `acima_do_limite` e a decisão de `estado_por_dia`. O leitor de origem ainda recebe pontas do espelho. `app/folha/porta_export.py:187` · `app/folha/porta_export.py:200` · `app/folha/porta_export.py:229` · `app/folha/porta_export.py:770` · `app/ponto/services/he_pendente_lavrado.py:71` |

**Aceite da fatia 1.** O documento deve cobrar que a mesma publicação chegue ao atestado com dia, base e estado, inclusive **zero publicado**, e que ausência, falha ou cobertura desconhecida cheguem como **NÃO MEDIDO**, inclusive para C30 sem data sob `cadastro_zero` com outro colaborador apto. Desde 11/2026, carimbo legado verde, versão ausente, lista ausente ou não vazia e carimbo de outra tentativa devem barrar o POST antes da aprovação, o registro 

[truncado em 20000 de 26864 caracteres]

## 13/12 16:01 · sessao 028475260d70 · LIMPEZA-3-DISCO-1212-1318 · verificador · origem=Code

RESUMO: bloqueia 1 | proximo: corrigir (g) e reconferir antes de abrir o construtor | onde: x_texto_execucao.txt:8

**Bloqueio — (g).** A pergunta respondida e o aval limitam a exceção aos processos de root ilegíveis. O produtor atual omite leituras inconclusivas de qualquer UID, mas isso não amplia o corte nem revoga o veto a cópia em uso. Os 89 da sonda são opacos na leitura de `maps`, sem atribuição exclusiva a root. `x_pergunta_respondida.txt:1`, `x_aval_novo.txt:1`, `x_aval_1500.txt:1`, `bin/retencao_disco.py:103–131`, `x_medida_guardas.txt:15`, `app/docs/LEIS.md:62`

A menor regra é vetar qualquer sinal legível de uso, contar os root ilegíveis a cada passada e vetar a cópia diante de processo vivo opaco de outro UID sem prova de exclusão. Mortos comprovados ficam fora. A ACL e as montagens ajudam a excluir casos, mas os nomes `sshd` e `sd-pam` do próprio UID não provam ausência de uso. Com a sonda fornecida, alguma cópia elegível sob essa regra fica [nao verificado]. O (g) também precisa cobrir “a cada passada”, hoje escrito só para apply. `x_aval_novo.txt:1`, `x_texto_execucao.txt:8`, `x_medida_donos.txt:4–11`, `x_medida_donos.txt:23–34`, `x_medida_guardas.txt:11–16`

**(e) — verde.** Para a baixa nova, exigir o SHA no `RELATO.md` do commit confirmado no destino do push cumpre a publicação prévia. A retenção roda antes do push do ciclo. A L-109 manda arquivar o RELATO antigo e é compatível com exigir republicação da lista. Nenhuma lei lida contraria esse desenho. `x_texto_execucao.txt:6–7`, `x_aval_novo.txt:1`, `bin/relato.sh:48–50`, `bin/relato.sh:231–262`, `app/docs/LEIS.md:62`, `app/docs/LEIS.md:67`, `app/docs/LEIS.md:137`

**Detalhes do diff.**

- O plano já lê `fd` com `argv` e `cwd`. A ação confere `cwd` e `fd` nos dois nomes, relê a trilha após renomear e reconfere os blobs antes do `rm`. O seco atual mostra candidatos e bytes; só a ação verifica igualdade. `bin/retencao_disco.py:126–131`, `bin/retencao_disco.py:207–235`, `bin/retencao_disco.py:293–324`, `bin/retencao_disco.py:554–568`
- O veto resumido em (i) também inclui chamada aberta com PID vivo. A decomposição dos 309 fica [nao verificado]. A ordem da skill vem do aval das 15:00. O selo `ws_obra` precisa continuar mordendo; manter o texto do mutante, por si só, não prova isso. `x_texto_execucao.txt:2`, `x_texto_execucao.txt:9–10`, `bin/retencao_disco.py:225–230`, `x_aval_1500.txt:1`, `bin/tests/test_disco_estado.sh:637–656`, `bin/tests/test_disco_estado.sh:707`

## 13/12 15:59 · sessao c0572a02b35f · PAR-PELO-TURNO · verificador · origem=Code

RESUMO: verde | proximo: medir he_c32 isolada | onde: x_aval_literal.txt:1 [nao verificado]

- **Bloqueia abrir construtor.** Medir a he_c32 sem mudança concorrente, registrar SHA, suíte inteira e traceback de cada vermelho, refazer a triagem por exceção e origem, fechar o v5.2 integral com os quatro ajustes e registrar no RELATO. O RELATO registra a he_c33 no ar às 15:37. O estado após o aval e o cumprimento do item 1 ficam [nao verificado]. `x_aval_literal.txt:1` · `app/docs/RELATO.md:5042`
- **Lei, laço e B3.** Nenhum conflito identificado. O v5.2 limita o escopo e a emenda decide quais achados bloqueiam. Mesmo arquivo com bloqueios sem queda, ou os mesmos testes vermelhos em duas suítes inteiras seguidas, suspendem novo construtor até a decisão do Codex ser conferida, aplicada e registrada. O B3 arma na primeira reprovação final ou na terceira volta Codex procedente e barra o merge de mão única. `app/docs/CORTES.md:653` · `app/docs/CORTES.md:646` · `CLAUDE.md:162` · `CLAUDE.md:212` · `bin/disjuntor.py:151` · `bin/disjuntor.py:1864` · `x_emenda_v3.txt:1`
- **Sombra e impacto.** O savepoint isola a escrita da sombra. A recusa fica no log, e a falha técnica também fica no log, mas com `propagar_falha=True` sobe e pode desfazer a transação da revisão. No SaaS, o erro vai para `/app/logs/ponto.log` e console. Nenhuma lei lida exige esse veto. A bateria pela regra decide o aceite, e a medida única de HE, noturno e banco mede impacto. `app/ponto/services/fechamento.py:655` · `app/ponto/services/fechamento.py:1476` · `app/ponto/services/fechamento.py:1509` · `app/ponto/services/fechamento.py:1529` · `app/config/settings/saas.py:160` · `app/config/settings/saas.py:181` · `app/docs/LEIS.md:138` · `app/docs/LEIS.md:159` · `app/docs/PROMPTS.md:3766`
- **Lista e Ronald.** A lista fica no **Plano de Escalas** do DP. Já mostra escala e motivo de cadastro. Faltam as batidas e o motivo específico do dia sem resposta. Completar a lista existente e isolar a falha da sombra são entregas da fatia. Nenhuma resposta nova do Ronald foi identificada. O `!` do motor já cobre o escopo, e a resposta de desenho do C9 está registrada. `CLAUDE.md:175` · `app/relatorios/pendencias.py:150` · `app/escala/views.py:121` · `app/templates/escala/tipos_lista.html:33` · `x_aval_literal.txt:1` · `app/docs/PROMPTS.md:3700` · `app/docs/RELATO.md:165`

## 13/12 15:57 · sessao 4154d88ea6e7 · ACORDA-NA-PORTA-USO · construtor · origem=Code

RESUMO: achado | proximo: Code conferir os REDs e integrar a porta v2 | onde: bin/acorda.py:139

- **D1.** `--confere`, ACORDA e `rc_sem_colher` usam o mesmo validador. Cada `lanca.sh` declara um comando literal, inclusive na cabeça. **Mutante:** retire as checagens de fase, pastas distintas, capacidade e correspondência da cabeça. Os selos passaram a aceitar cadeias vedadas. `bin/acorda.py:83`, `bin/acorda.py:139`, `bin/tests/test_acorda_cadeia_v2.sh:98`.
- **D2.** O avanço exige zero em ordem e o par exato de lançamento. **Mutante:** aplique `codigo != 0` só antes do primeiro consumo e dê a qualquer recibo existente `t = max(int(mtime), int(publicado_em))`. O recibo posterior escondeu o vermelho. `bin/acorda.py:267`, `bin/rc_sem_colher.py:385`, `bin/tests/test_acorda_cadeia_v2.sh:136`.
- **D3.** Com rc 0, o verificador devolve à sessão o resultado da primeira linha, inclusive verde ou laudo inválido. **Mutante:** troque `_laudo(rc, t)` por `'laudo_verde'`. A ausência de laudo virou verde. `bin/acorda.py:239`, `bin/tests/test_acorda_cadeia_v2.sh:179`.
- **D4.** Mão única e `NAO SEI` barram o verificador pelo juiz existente, inclusive na cabeça. **Mutante:** force `restrito, detalhe = False, ''`. O caso `NAO SEI` ficou pendente para disparo. `bin/acorda.py:289`, `bin/tests/test_acorda_cadeia_v2.sh:202`.
- **D5.** A colheita comum preserva o plano. A troca usa `--transicao-de <SHA256 do PROXIMO atual>`, conferido sob `lanca.lock`. **Mutante:** substitua o corpo de `_transicao` por `return atual != candidato`. A colheita comum tentou sobrescrever o plano. `bin/colher_rc.py:87`, `bin/colher_rc.py:156`, `bin/tests/test_colher_rc.sh:184`.
- **D6.** Rc 75 devolve com o motivo disponível. O teto de 180 s conta da publicação da fase. Os mutantes que uniformizam o 75 e retiram a devolução por prazo falharam nas asserções correspondentes. `bin/acorda.py:208`, `bin/rc_sem_colher.py:431`, `bin/tests/test_acorda_cadeia_v2.sh:216`.

**D7–D8.** Passaram os nove casos do selo novo e o caso `--memoria` da colheita. Os mutantes acima falharam por asserção. A busca encontrou zero nomes vedados nos dois selos. Colheita completa em disco, RED direto na base, integração com a porta e aceite de 2 h [nao verificado]. `bin/tests/test_acorda_cadeia_v2.sh:98`, `bin/tests/test_colher_rc.sh:6`.

**Outra mão.** No selo ACORDA, atualizar os casos 1–15 e 18–24 para a cadeia com cabeça e lançadores válidos. Na porta, atualizar `_enc_cena`, `c_enc_positivo` e as expectativas de recusa de `c_enc_msg`, `c_enc_commit`, `c_enc_mesmo`, `c_enc_tipo`, `c_enc_lanca`, `c_enc_red` e `c_enc_distintas`. No selo do leitor, `caso_espera_pendente` e `caso_espera_pendente_vence` usam plano legado. `bin/tests/test_acorda.sh:89`, `bin/tests/test_acorda.sh:450`, `bin/tests/test_acorda.sh:725`, `bin/tests/test_codex_pergunta.sh:1170`, `bin/tests/test_codex_pergunta.sh:1237`, `bin/tests/test_codex_pergunta.sh:1266`, `bin/tests/test_rc_sem_colher.sh:1059`, `bin/tests/test_rc_sem_colher.sh:1079`.

## 13/12 15:55 · sessao 165fd7e8322c · PAR-PELO-TURNO · verificador · origem=Code

RESUMO: verde | proximo: medir he_c32 isolada | onde: x_aval_literal.txt:1 [nao verificado]

- **Bloqueia a volta.** Antes da única volta, medir a he_c32 sem mudanças concorrentes, registrar SHA, suíte inteira e traceback de cada vermelho, refazer a triagem por exceção e origem, fechar o v5.2 integral e registrar no RELATO. Se o laço disparar, vale a decisão conferida e registrada antes de abrir construtor. O RELATO registra he_c33 no ar às 15:37. Seu estado após o aval e o cumprimento do item 1 ficam [nao verificado]. `x_aval_literal.txt:1` · `CLAUDE.md:212` · `app/docs/RELATO.md:5042`
- **Lei e contrato.** Os itens 1 e 2 cabem nos cortes lidos. A volta segue o juiz existente, preserva a pergunta e mantém o dia desconhecido como “não sei”. No v5.2, a lista de leitores e o escopo da deduplicação são decisões técnicas. A testemunha do TXT prova transporte e bloqueio, e a conta se prova na fonte. `app/docs/CORTES.md:653` · `app/docs/LEIS.md:60` · `app/docs/LEIS.md:122` · `x_contrato_v5_1.md:37` · `CLAUDE.md:199` · `x_aval_literal.txt:1`
- **Sombra.** O item 3 muda o G2. Na cópia, a falha técnica ainda pode subir e derrubar a lavra. Pelo aval, ela deixa de vetar a gravação e o aceite. O DIFF único do v5.1 serve para medir impacto por rubrica. Isso bate com a aposentadoria do oráculo como critério e com sua remoção em pouso próprio após o comboio. `app/ponto/services/fechamento.py:1520` · `app/ponto/services/fechamento.py:1529` · `x_aval_literal.txt:1` · `x_contrato_v5_1.md:212` · `app/docs/LEIS.md:159` · `app/docs/BACKLOG.md:2894` · `app/docs/BACKLOG.md:2895`
- **Ronald.** O `!` explícito do **COMBOIO-PELA-REGRA-1012-2130** cobre o motor no escopo da PAR, sujeito aos quatro invariantes. Nenhuma resposta adicional do Ronald foi identificada para os itens 1 e 2. `CLAUDE.md:189` · `app/docs/PROMPTS.md:3700` · `app/docs/RELATO.md:4406` · `x_aval_literal.txt:1`

## 13/12 15:54 · sessao 2dcd6e553816 · ESPURIA-TELA-RETRATADA-UM-JEITO · leitura · origem=Code

RESUMO: achado 1 | proximo: medir a comp. 11 e decidir o dia de exibição da retratada na virada | onde: app/ponto/services/espelho.py:1058

## 1. Já faz?

**Em parte.** O calendário e a rescisão exibem a retratada, com rótulos e regras de agrupamento diferentes. O espelho web e o PDF mensal omitem a retratada na linha do dia. A cópia já contém uma projeção crua usada na rescisão, além do caminho descrito no BACKLOG. A correspondência da cópia com o hash informado fica [nao verificado]. `app/docs/BACKLOG.md:2268`, `app/colaboradores/services/calendario.py:373`, `app/ponto/services/espelho.py:1058`, `app/relatorios/pdf_espelho.py:258`, `app/ponto/turnos.py:3126`.

| Superfície | Exibe a retratada? Rótulo e fonte |
|---|---|
| Calendário | **Sim.** Hora riscada, com ícone e tooltip `DECISAO HUMANA: marcacao retratada`. Anexa o motivo quando encontra trilha da porta humana. Lê as retratadas de `Batida` e agrupa pelo **dia civil local**. As vivas vêm do juiz de turno. O prefixo humano é incondicional, inclusive para retratações de outras origens. `app/colaboradores/services/calendario.py:353`, `app/colaboradores/services/calendario.py:371`, `app/templates/colaboradores/partials/_calendario_grade.html:131`, `app/templates/colaboradores/partials/_calendario_grade.html:138`. |
| Espelho web do colaborador | **Omite na faixa e no card do dia.** Ambos leem as apuráveis ou seus derivados. Em **Últimas batidas registradas**, pode aparecer como Entrada/Saída, sem distinção, pela consulta crua das seis últimas do histórico. `app/ponto/views.py:114`, `app/ponto/views.py:161`, `app/ponto/views.py:208`, `app/ponto/services/espelho.py:1058`, `app/templates/ponto/espelho.html:73`, `app/templates/ponto/espelho.html:154`, `app/templates/ponto/espelho.html:244`. |
| Espelho web do gestor | **Mesmo resultado.** A seleção do colaborador muda na casca de gestor. A montagem dos dias, a lista recente e o template são compartilhados com a casca do colaborador. `app/ponto/views.py:118`, `app/ponto/views.py:161`, `app/ponto/views.py:208`, `app/ponto/views.py:224`. |
| PDF auditável mensal | **Omite.** Usa `dia['batidas']` e deixa vazia a coleção de retratadas. O recorte mensal vem da competência. `app/relatorios/pdf_espelho.py:307`, `app/relatorios/pdf_espelho.py:562`, `app/relatorios/pdf_espelho.py:785`. |
| PDF informacional avulso ou em lote | **Omite.** As origens `avulso` e `lote` percorrem o mesmo ramo de marcações apuráveis. `app/relatorios/views.py:1155`, `app/relatorios/services.py:267`, `app/relatorios/services.py:280`, `app/relatorios/pdf_espelho.py:188`, `app/relatorios/pdf_espelho.py:565`. |
| Cartão de ponto e rescisão | O **cartão PDF** é o próprio espelho em PDF. Na **rescisão**, tanto a posição web quanto o PDF informacional mostram `HH:MM (retratada)`, sem motivo. Leem `marcacoes_cruas_por_dia`, que pode atribuir a retratada ao dia do turno por reapresentação em memória. `app/docs/LEIS.md:87`, `app/relatorios/pdf_espelho.py:741`, `app/folha/services/rescisao.py:104`, `app/templates/folha/_rescisao_posicao.html:51`, `app/relatorios/pdf_espelho.py:258`, `app/relatorios/pdf_espelho.py:582`, `app/ponto/turnos.py:3132`. |
| API usada pelo app | `/api/espelho/v2/` **omite**. Serializa as apuráveis com ID, tipo, hora, timestamp e origem. `/api/me/` usa o cru para o contador e o primeiro horário de entrada, sem situação da marca. Desenho do cliente nativo [nao verificado]. `app/api/urls.py:81`, `app/api/views.py:299`, `app/api/views.py:358`, `app/api/views.py:1333`, `app/api/views.py:1416`, `app/api/views.py:1561`, `app/api/views_core.py:276`. |
| Painéis | O **feed do dashboard** e a **última marca do situacional** podem exibir a retratada sem rótulo, por consulta crua. O **painel lateral do colaborador** reutiliza o calendário. O **operacional/TV** mostra entrada apurável e omite a retratada do indicador de presença. `app/core/views.py:188`, `app/core/views.py:954`, `app/core/views.py:1149`, `app/core/cell.py:6`, `app/templates/core/_d2_feed.html:14`, `app/colaboradores/services/situacional.py:137`, `app/colaboradores/painel_cell.py:33`, `app/templates/colaboradores/partials/painel_colaborador.html:186`, `app/templates/core/_painel_card.html:57`, `app/ponto/turnos.py:2235`. |
| Ficha e histórico com GPS | A **ficha** omite em “última batida”, por `retratada_em__isnull=True`. O **histórico GPS** pode mostrar hora, tipo e origem de uma retratada, sem rótulo, pela lista crua com GPS. `app/colaboradores/services/ficha.py:145`, `app/templates/colaboradores/partials/_cabecalho_ficha.html:9`, `app/colaboradores/services/detalhe.py:35`, `app/templates/colaboradores/detalhe.html:178`. |
| Diagnóstico do dia | O **drawer** mostra a retratada na matriz que reutiliza o calendário. A lista recente do mesmo drawer lê o cru e mostra hora e E/S sem rótulo. O **dia-do-colab** da mensageria e o **diagnóstico de escala** omitem pela fonte apurável. `app/colaboradores/services/drawer.py:40`, `app/colaboradores/services/drawer.py:62`, `app/templates/colaboradores/partials/_drawer_diagnostico.html:35`, `app/templates/colaboradores/partials/_drawer_diagnostico.html:47`, `app/api/views_mensageria.py:1979`, `app/ponto/services/dia_do_colab.py:53`, `app/ponto/services/diagnostico_escala.py:144`. |
| Fila offline do DP | Pode listar uma marca retratada que satisfaça `origem='offline_pendente'` e `aprovada=False`. Exibe Entrada/Saída e horário, sem rótulo de retratação. Ocorrência real [nao verificado]. `app/ponto/views.py:452`, `app/templates/ponto/batidas_offline_pendentes.html:59`. |
| Espelho online entregue | A consulta operacional é viva e segue a casca que a atende. O PDF baixado de **anexo**, **lote pronto** ou **histórico** lê o arquivo gravado e conserva o que aquela emissão desenhou. Rota de assinatura do espelho, emissão entregue e estado efetivo da comp. 11 [nao verificado]. `app/docs/CORTES.md:671`, `app/relatorios/views.py:1097`, `app/relatorios/views.py:1372`, `app/folha/views_rescisao.py:82`. |

## 2. Quanto afeta?

O **x3 contém só `== retratada`**. Ele identifica o tema da sonda. Quantidade de batidas, colaboradores, dias, empresas, competência, janela, denominador, cobertura por superfície e impacto da comp. 11 ficam [nao verificado]. Cabeçalho sem resultado não equivale a contagem zero. A medida para a entrada deve trazer **PKs de retratadas, pares colaborador–dia e colaboradores distintos** na janela da comp. 11, indicando em quais superfícies a marca some, muda de dia ou perde o rótulo. `x3_medida.txt:1`, `CLAUDE.md:29`, `CLAUDE.md:233`, `app/ponto/turnos.py:3131`.

**Uma mudança de exibição deixa intactos os bytes já gravados.** O TXT baixado vem de `ExportacaoDominio.conteudo`. O PDF do TXT usa esse registro. Os downloads de PDF já armazenado leem o arquivo. Uma **nova emissão** pode ter bytes diferentes pela marcação que passa a aparecer, e o auditável calcula o SHA‑256 do PDF canônico da nova emissão. O verificador do hash consulta um registro de emissão. Assinatura externa e bytes efetivamente entregues na comp. 11 ficam [nao verificado]. `app/folha/models.py:182`, `app/folha/views.py:538`, `app/folha/views.py:804`, `app/relatorios/views.py:1097`, `app/relatorios/views.py:1372`, `app/relatorios/pdf_base.py:149`, `app/chamados/views.py:1186`.

## 3. Cabe na origem?

**Há autoridade para o estado e para a geometria. O rótulo está espalhado.** `Batida.retratada_em` informa a situação atual. `aprovada` informa o crivo do DP. `marcacoes_cruas_por_dia` já retorna os registros por PK e preserva o mapa das vivas ao projetar as retratadas. `decisao_de` lê motivo da porta humana por PK. Como filtra apenas a ação humana, o último resultado desse leitor pode ser antigo se houve restauração e nova retratação por outro caminho. O motivo exibido precisa corresponder ao ato vigente. `app/ponto/models.py:65`, `app/ponto/turnos.py:3126`, `app/ponto/turnos.py:3248`, `app/ponto/services/retratar_humano.py:76`, `app/ponto/services/retratar_humano.py:204`, `app/chamados/services/acoes_chamado.py:277`.

Tomo as **quatro** saídas do registro como calendário, web colaborador, web gestor e PDF, com os dois modos de emissão. O registro não enumera as quatro nominalmente [nao verificado]. O menor diff nessa leitura é **publicar uma representação da marcação para exibição**, com PK, instante, tipo, dia e situação, reaproveitando o leitor existente assim que o eixo da retratada estiver decidido. O calendário consome a projeção para as marcações. O montador do espelho publica `dia['marcacoes']` para as duas cascas web e para o coletor do PDF. A faixa, o card, o PDF e a prévia de rescisão leem o mesmo estado e texto-base. A lista das últimas seis pode aplicar o mesmo rótulo à própria seleção. A existência visual do card passa a considerar a marcação crua. `app/docs/BACKLOG.md:2268`, `app/ponto/turnos.py:3126`, `app/ponto/services/espelho.py:153`, `app/ponto/services/espelho.py:176`, `app/ponto/services/espelho.py:785`, `app/templates/ponto/espelho.html:154`, `app/templates/ponto/espelho.html:179`, `app/relatorios/pdf_espelho.py:258`.

## 4. Leis vivas e lacunas

- **Exibição e apuração.** L‑025 manda ler o cru na exibição. `batidas_apuraveis` exclui `retratada_em` preenchido e inclui uma viva pendente de DP. L‑037 e L‑038 fazem cartão e espelho lerem a mesma fonte e o mesmo juiz de dia. L‑085 coloca a jornada no dia de início. Presença operacional usa o universo apurável. `CLAUDE.md:133`, `app/docs/LEIS.md:76`, `app/docs/LEIS.md:87`, `app/docs/LEIS.md:88`, `app/docs/LEIS.md:119`, `app/docs/CORTES.md:344`, `app/docs/CORTES.md:673`, `app/ponto/turnos.py:3001`.
- **Retratação e entrega.** O corte da porta humana exige motivo, trilha e janela de sete dias para desfazer pela própria porta. O ícone de decisão humana exige ato humano. O corte online rege a projeção operacional. L‑092 e L‑113 tratam o gravado e o recálculo, inclusive a distinção da competência guardada. Esta fatia tem apenas efeito de apresentação. `app/docs/CORTES.md:341`, `app/docs/CORTES.md:342`, `app/docs/CORTES.md:671`, `app/docs/LEIS.md:127`, `app/docs/LEIS.md:160`, `.claude/skills/dinheiro-e-exportacao/SKILL.md:25`.
- **Origem e prova.** LEI‑AKITA manda corrigir na fonte, usar o mesmo leitor, escrever o RED pela regra e medir pela função real. As skills exigem contrato, censo proporcional, contraexemplo que morda e prova nas duas cascas de front. `CLAUDE.md:11`, `CLAUDE.md:22`, `CLAUDE.md:29`, `.claude/skills/cura-e-selos/SKILL.md:13`, `.claude/skills/cura-e-selos/SKILL.md:25`, `.claude/skills/front-ui/SKILL.md:14`.
- **Lacuna de dia.** Para entrada às 22h em D e saída retratada às 02h em D+1, há duas opções: **A**, usar o juiz com reapresentação só em memória, como na rescisão, e exibir em D se o turno a reclamar. **B**, usar o dia civil D+1 para a retratada, como no calendário, mesmo quando a reapresentação a colocaria em D. O corte resolve turno reclamante e marca sem reclamante, mas a escolha do universo para essa retratada já gravada fica [nao verificado]. A reutiliza a projeção da rescisão e muda a linha do calendário nesse caso. B preserva a linha do calendário e muda a da rescisão. `app/docs/CORTES.md:344`, `app/docs/CORTES.md:673`, `app/colaboradores/services/calendario.py:378`, `app/ponto/turnos.py:3134`, `app/ponto/tests/test_dia_das_batidas_estavel_na_janela.py:91`.
- **Lacuna de audiência.** Para uma retratação com motivo cadastrado e observação livre, a obrigação de expor o motivo ao colaborador ou no PDF fica [nao verificado]. **A**, texto-base comum **Marcação retratada** e detalhe da trilha nas cascas já autorizadas. **B**, publicar também o motivo cadastrado nas saídas ao colaborador e no PDF, com observação livre na trilha. O corte sustenta destacar a marca, inclusive riscado em tela e asterisco na prova, e sustenta chamar de humana apenas a decisão humana. `app/docs/CORTES.md:341`, `app/docs/CORTES.md:342`, `app/ponto/services/retratar_humano.py:11`, `app/ponto/services/retratar_humano.py:169`.

## 5. Contrato e RED

**Fonte** `Batida.pk`, `timestamp`, `tipo`, `retratada_em` e a trilha do ato vigente para os detalhes autorizados. **Unidade** uma PK, com horário local na apresentação. **Universo** registros do colaborador atribuídos aos dias da janela de cada saída, inclusive retratadas e marcas sem previsto. O PDF mantém o recorte até o último dia encerrado. **Exclusões** marcas de outro colaborador ou fora do recorte, previsto sintético, isenção desenhada e sobra sem registro correspondente. As coleções de apuração, turnos, presença, minutos, totais e rubricas continuam na fonte apurável ou lavrada. `app/ponto/models.py:25`, `app/ponto/models.py:65`, `app/ponto/turnos.py:3001`, `app/ponto/turnos.py:3126`, `app/relatorios/pdf_espelho.py:194`, `app/relatorios/pdf_espelho.py:575`, `app/relatorios/pdf_espelho.py:597`, `app/docs/LEIS.md:115`.

| Transição | Resultado esperado no RED | Mutante que deve morrer |
|---|---|---|
| Viva, inclusive pendente de DP | Sai uma vez, com hora e tipo, sem rótulo de retratação. Integra o universo apurável. `app/ponto/models.py:65`, `app/ponto/turnos.py:3004`. | Derivar retratação de `aprovada=False`. |
| Retratada com motivo | A mesma PK, hora e tipo continuam visíveis, com indicação de retratação. O motivo do ato vigente aparece onde autorizado. A marca fica fora da apuração. `app/docs/CORTES.md:341`, `app/ponto/services/retratar_humano.py:172`, `app/ponto/turnos.py:3024`. | Atribuir sempre o último motivo humano da PK, inclusive após nova retratação por outro caminho. |
| Retratada e restaurada | A mesma PK volta como viva, sem rótulo de retratação. Volta ao universo apurável. A trilha mantém os dois atos. `app/ponto/services/retratar_humano.py:187`, `app/ponto/services/retratar_humano.py:204`, `app/ponto/registro_batida.py:402`. | Usar existência de trilha histórica como situação atual. |
| Retratada no mesmo minuto de uma viva | Duas PKs, com segundos distintos e o mesmo `HH:MM`. Só uma recebe o rótulo e só a viva é apurável. `app/ponto/models.py:105`, `app/ponto/turnos.py:3052`, `app/ponto/turnos.py:3131`. | Deduplicar pelo texto `HH:MM`. |
| Única batida do dia retratada | A faixa, o card e a linha do PDF exibem a marca. Ela não cria presença ou minutos. O calendário já cobre esse caso. `app/templates/colaboradores/partials/_calendario_grade.html:131`, `app/ponto/services/espelho.py:153`, `app/templates/ponto/espelho.html:179`, `app/ponto/turnos.py:3004`. | Exigir uma batida apurável para abrir o bloco visual. |
| Turno que cruza a meia-noite | A saída viva reclamada fica em D. Retratada, aparece uma vez, em D pela opção A ou em D+1 pela B. O dia das outras marcas vivas segue o juiz apurável. A expectativa exata da retratada aguarda o corte. `app/ponto/turnos.py:3036`, `app/ponto/turnos.py:3132`, `app/ponto/tests/test_dia_das_batidas_estavel_na_janela.py:91`. | Fazer uma casca agrupar localmente pelo eixo oposto ao escolhido. |
| Dia sem previsto | Uma marca gravada continua visível. A marca retratada, sozinha, não gera presença, previsto ou HE. `app/docs/LEIS.md:76`, `app/docs/CORTES.md:673`, `app/ponto/services/espelho.py:681`, `app/ponto/services/espelho.py:750`. | Filtrar a projeção por `previsto` preenchido. |
| Competência exportada | A consulta viva pode exibir a marca. Rebaixar o TXT e o PDF armazenado devolve os mesmos bytes. Uma emissão nova tem registro próprio e o gravado da competência fica intacto. `app/docs/CORTES.md:671`, `app/docs/LEIS.md:127`, `app/folha/views.py:538`, `app/relatorios/views.py:1097`, `app/relatorios/pdf_base.py:163`. | Regenerar o PDF ao baixar o anexo armazenado. |

Esses são **REDs propostos**. A cópia já tem testes de dia só com retratada, rescisão HTML/PDF com isolamento da apuração e virada na rescisão. Execução nesta leitura [nao verificado]. `app/ponto/tests/test_porta_retratar_batida.py:223`, `app/folha/tests/test_rescisao.py:488`, `app/ponto/tests/test_dia_das_batidas_estavel_na_janela.py:91`.

## 6. Censo e arquivos do diff

**Leitores do recorte.** Calendário, painel lateral e matriz do drawer convergem no template da grade. As duas cascas web convergem em `espelho_do_colab` e `espelho.html`. Auditável, avulso, lote e rescisão convergem no coletor e renderizador do PDF. A prévia de rescisão lê o mesmo coletor com seu template próprio. A tabela enumera os demais leitores de exibição encontrados. A API, ficha e verificadores também chamam o montador ou coletor. O portão do TXT e a pauta de dias em aberto leem os totais e as datas apuradas desses mesmos serviços, motivo para manter a projeção de marcações fora desses cálculos. `app/templates/colaboradores/partials/painel_colaborador.html:186`, `app/templates/colaboradores/partials/_drawer_diagnostico.html:37`, `app/ponto/views.py:161`, `app/relatorios/pdf_espelho.py:735`, `app/relatorios/pdf_espelho.py:786`, `app/folha/services/rescisao.py:104`, `app/api/views.py:1305`, `app/colaboradores/services/ficha.py:201`, `app/folha/porta_export.py:537`, `app/folha/porta_export.py:557`, `app/ponto/services/dias_em_aberto.py:115`.

**Escritores da situação.** A gravação está em `registro_batida.anotar`, com trava e trilha. Entram por ela a retratação humana, a recusa geofence, o apply do passivo S84, o desfazer humano e a restauração da retratação histórica do cron. A ratificação do cron só registra a decisão sobre o estado existente. O detector atual retirou as opções de retratar. O DIFF S84 chama a porta em transação desfeita. **Escritores a alterar nesta fatia: zero.** `app/ponto/registro_batida.py:315`, `app/ponto/registro_batida.py:365`, `app/ponto/registro_batida.py:377`, `app/ponto/registro_batida.py:389`, `app/ponto/services/retratar_humano.py:172`, `app/ponto/services/retratar_humano.py:204`, `app/chamados/services/acoes_chamado.py:277`, `app/ponto/management/commands/passivo_disputa_retro.py:161`, `app/ponto/services/par_relampago_na_lista.py:473`, `app/ponto/services/par_relampago_na_lista.py:496`, `app/ponto/management/commands/detectar_par_relampago.py:215`, `app/ponto/management/commands/diff_passivo_s84.py:75`.

| Arquivos a alterar no desenho proposto | Interseção com x2 |
|---|---|
| Projeção de apresentação junto a `app/ponto/services/espelho.py:397`, consumida por `app/colaboradores/services/calendario.py:365`, `app/templates/colaboradores/partials/_calendario_grade.html:138` e `app/templates/colaboradores/partials/_calendario_legenda.html:27`. | Fora da lista fornecida. `x2_em_voo.txt:1–56`. |
| Faixa e card em `app/templates/ponto/espelho.html:154` e `app/templates/ponto/espelho.html:179`. Lista recente em `app/ponto/views.py:208` e `app/templates/ponto/espelho.html:73`. | A view cruza **DP-LOTE** e **LOST-UPDATE**. `x2_em_voo.txt:42`, `x2_em_voo.txt:50`. |
| Coletor e render do PDF em `app/relatorios/pdf_espelho.py:258` e `app/relatorios/pdf_espelho.py:562`, prévia em `app/templates/folha/_rescisao_posicao.html:51`, REDs nos testes de espelho e rescisão. | Fora da lista fornecida. `x2_em_voo.txt:1–56`. |
| Dependências do desenho. `app/ponto/turnos.py:3126` pode ser reutilizado sem edição se prevalecer A. Se prevalecer B, a mudança do eixo pertence à fonte compartilhada. Uma ampliação às marcações do app alcança `app/api/views.py:1416`. | `turnos.py` cruza **PAR-PELO-TURNO**. A API cruza **DP-LOTE** e **LOST-UPDATE**. `x2_em_voo.txt:19`, `x2_em_voo.txt:31`, `x2_em_voo.txt:44`. |

## 7. Padrão literal

**`single source of truth / um juiz por pergunta`**. O diff realiza o padrão quando calendário, as duas cascas web e PDF passam a consumir a mesma situação e a mesma projeção da marcação. **`Immutable event log + compensating event`**, alias **`batida so retratada`**, é a invariante preservada. `app/docs/PLANO-PADROES.md:55`, `app/docs/GLOSSARIO.md:28`, `CLAUDE.md:59`.

## 8. Veredito

**OBRA de apresentação, mão única.** Há uma divergência de software: a mesma marca gravada some em leitores do dia e muda de linha entre calendário e rescisão. Texto, aviso ou cadastro não corrigem essas saídas. A **abertura pelo critério de impacto** fica p

[truncado em 20000 de 20561 caracteres]

## 13/12 15:53 · sessao bc7153e68fa3 · SELOS-DE-HOST-VERMELHOS-NO-MAIN · verificador · origem=Code

RESUMO: bloqueia 5 | fila 1 | proximo: corrigir os leitores e reenviar os patches | onde: app/folha/tests/_inventario_bateria.py:80

### BLOQUEIA

1. **Nascentes incompletas ou no sítio errado.** As 65 resolveram para destinos únicos. Estas precisam de correção. `app/folha/tests/_inventario_c3_mutantes.py:132`, `app/folha/tests/_inventario_c3_mutantes.py:163`

   | Caso | Sítio certo |
   |---|---|
   | ESC-04, ESC-07, ESC-10 | `_dia_do_turno` produz o mapa mensal (`app/ponto/motor_calculo_v2.py:987`). `EscalaColaborador.eh_dia_trabalho_calculado` preserva a folga, enquanto a precedência põe feriado antes de folga (`app/escala/models.py:1391`, `app/ponto/precedencia.py:46`). `MotorComercial.calcular_mes` quantifica a HE (`app/ponto/motor_calculo_v2.py:3602`). |
   | AUS-09, AUS-12 | `FILA.md#pergunta-aus-09-etiqueta` cobre INSS, cobrança e retorno (`app/docs/FILA.md:66`). Para AUS-12, o caso reúne cobertura, ausência de falta e de cobrança nos dois recortes (`app/ponto/tests/test_inventario_ausencia.py:263`). A nascente atual só soma falta decidida (`app/folha/export.py:125`). |
   | FOL-09, FOL-13 | FOL-09 precisa da lavra e da emissão. A rubrica atual soma atraso e antecipação (`app/ponto/services/dia_pago.py:160`, `app/folha/export.py:400`, `app/folha/export.py:463`). FOL-13 precisa da porta de exportação e de `agregar_export_dominio` para os totais (`app/folha/views.py:105`, `app/folha/export.py:310`). |
   | CMP-05, CMP-10-PONTO, CMP-11-PONTO | `_feriado_dobra_no_dia` aplica a regra que a constante só configura (`app/ponto/motor_calculo_v2.py:1017`, `app/ponto/motor_calculo_v2.py:3996`). Os dois casos PONTO combinam o corte 21–20 com a ausência de desconto. Os casos completos estão em `app/folha/tests/test_inventario_competencia.py:356` e `app/folha/tests/test_inventario_competencia.py:394`. |
   | CMP-12, CMP-14 | `folha/services/rescisao.py::posicao` reúne o espelho até o desligamento, o destino e o informativo. As nascentes atuais cobrem só o informativo ou só o destino (`app/folha/services/rescisao.py:89`, `app/folha/services/rescisao.py:132`, `app/folha/export.py:980`, `app/folha/export.py:1350`). |

2. **Âncora Markdown dá falso verde.** Em memória, substituí a linha real de `INTERJORNADA-ALERTA` por uma cópia dentro de um bloco de código. Gerador e censo aceitaram o exemplo como nascente. `app/docs/BACKLOG.md:2163`, `app/folha/tests/_inventario_bateria.py:80`

3. **O índice deixou aplicações da L-002 em ATO.** `JUIZ-TEM-GPS-NASCE` manda os leitores usarem o mesmo predicado. `DST-L2-1800` manda o cartório consultar o juiz existente. Nas indicações de código, `O168-JUIZ-DO-VEREDITO` aponta para o consumidor, quando o predicado está em `DisputaSupervisao.respostas_sem_veredito`, e `TELA-JUIZ-DESTINO` aponta para o registro, quando a regra está em `destino_volta`. `app/docs/LEIS.md:60`, `app/docs/CORTES.json:1792`, `app/docs/CORTES.json:1991`, `app/docs/CORTES.json:1414`, `app/chamados/models.py:2022`, `app/docs/CORTES.json:2522`, `app/core/respostas.py:80`

4. **O selo de leis aceita corte sem declaração.** No leitor proposto, deixar a única linha do ID dentro de comentário HTML ou bloco de código ainda retorna `OK`. Erro do Python e captura vazia deram vermelho. A prova foi em memória sobre a primeira checagem. `bin/tests/test_leis_indice.sh:25`

5. **Entrega D7 da âncora sem os patches na cópia.** As cinco mutações equivalentes morreram em memória por aceitação indevida de ausência, ambiguidade ou formato antigo, linha fixa e divergência de resolvedor. Os patches entregáveis e a aplicação com `git apply` ficam [nao verificado]. `bin/tests/test_grade_fonte_em_dados.py:883`, `bin/tests/test_grade_fonte_em_dados.py:900`, `bin/tests/test_grade_fonte_em_dados.py:950`, `bin/tests/test_grade_fonte_em_dados.py:961`, `bin/tests/test_grade_fonte_em_dados.py:976`

### Conferido

- O diff das baterias só troca `nascente`. São 15/12/16/22, com classes, casos e leis preservados no diff. Gerador e censo usam o mesmo resolvedor. Os consumidores encontrados leem a emissão `arquivo:linha`. Passaram 26 testes de inventário e dois de publicação, incluindo recusa e retenção da emissão anterior. `app/folha/tests/_inventario_bateria.py:8`, `app/folha/tests/_inventario_c3_mutantes.py:132`, `bin/gerar_inventario.py:265`, `bin/gerar_inventario.py:277`, `bin/relato.sh:175`, `bin/tests/test_inventario_gerador.sh:6`
- As oito setas se sustentam. `E3-V10-QUAL-MAIN` aplica L-129 à posse do dia. `LU-22`, `LAUDO-3010` e `RAZAO-1/2` aplicam L-002 à autoridade compartilhada. `JUIZ-RESPONDIDA` aplica L-130 ao par instante/texto. `END-L3` aplica L-040 à ordenação por carga. `NOTURNO-A` aplica L-097 à janela no dia do turno. `app/docs/CORTES.json:1519`, `app/docs/CORTES.json:1687`, `app/docs/CORTES.json:1771`, `app/docs/CORTES.json:1871`, `app/docs/CORTES.json:2012`, `app/docs/CORTES.json:2446`, `app/docs/CORTES.json:2482`, `app/docs/CORTES.json:2490`, `app/docs/LEIS.md:60`, `app/docs/LEIS.md:90`, `app/docs/LEIS.md:117`, `app/docs/LEIS.md:151`, `app/docs/LEIS.md:153`
- As 138 adições cobrem os 138 IDs faltantes, sem sobreposição entre blocos ou alteração de linha antiga no diff. Em memória, as três exclusões e o ID só em prosa acusaram falta. A seta inválida acusou lei fora da tabela. Os leitores vizinhos consultam a tabela de leis ou tratam o documento como texto. Execução na outra cópia e publicação integral [nao verificado]. `app/docs/LEIS.md:212`, `app/docs/LEIS.md:398`, `bin/tests/test_leis_indice.sh:25`, `app/folha/tests/_inventario_bateria.py:134`, `bin/tests/test_lei_protege_sitio.sh:52`, `bin/raspar_publico.py:28`, `bin/tests/test_publicacao_sem_nome.sh:71`

### FILA

- **Mapa de juízes.** Reproduzi o RED anterior por ausência de `dia_aberto_descontada_a_sobra` no mapa. `app/core/juizes.py:221`, `app/docs/MAPA-JUIZES.md:35`, `bin/tests/test_mapa_juizes.sh:47`

## 13/12 15:52 · sessao e6f42d1179c9 · SELOS-DE-HOST-VERMELHOS-NO-MAIN · verificador · origem=Code

RESUMO: bloqueia 1 | fila 3 | proximo: confirmar se o aval cobre as buscas genéricas no motivo | onde: app/core/mapa/contrato.py:167

**BLOQUEIA 1. Sim, há leitores de produção que operam sobre o texto.**

- `gerar_mapa_juizes.py` normaliza o motivo e aplica `[:300]`. Os 241 caracteres atuais passam inteiros. `bin/gerar_mapa_juizes.py:48`, `app/core/juizes.py:1239`
- O censo usado pelo placar e pelo gerador de `MAPA.md` busca `::` em todos os literais do registro, inclusive nesse motivo. Rodei o censo com as duas redações e o resultado foi igual. `app/core/mapa/contrato.py:164`, `bin/placar_code.sh:271`, `bin/gerar_mapa.py:30`
- O RELATO passa o Markdown inteiro à raspagem, que busca dados pessoais e pode barrar a publicação. O diagrama usa chaves e contagens de `SEM_JUIZ`. A frase literal é exigida pela guarda e pelo mutador de teste. `bin/relato.sh:234`, `bin/raspar_publico.py:28`, `bin/nome_no_texto.py:134`, `app/core/management/commands/gerar_diagrama.py:774`, `app/ponto/tests/test_guardas_par_relampago.py:38`, `app/ponto/tests/par_relampago_mutantes.py:368`

**Mapa, testes e junção.** Os 13.000 bytes do mapa conferem com o gerador. O selo de host passou. O contrato de batida e a guarda passaram em memória, e a guarda matou `mapa_cron_retrata` e a reversão do motivo. O blob do registro confere com o diff fornecido, que altera só o motivo. Pelo anexo, os nove arquivos alterados em `app/` estão na lista permitida. Runner Django, publicação e diff direto contra a main [nao verificado]. `bin/gerar_mapa_juizes.py:66`, `bin/tests/test_mapa_juizes.sh:63`, `app/ponto/tests/test_contract_juiz_batida.py:204`, `app/ponto/tests/test_guardas_par_relampago.py:39`, `x_diff_mapa.txt:2`, `x_stat_merge.txt:1`

**FILA 3.**

1. O motivo preserva a informação antiga, inclusive BATIDA/C13, Cadastro x Realidade e `tripwire_celulas`. As duas redações deixam implícito que o detector só lavra com `--apply`, após validar o par de dia encerrado. Para um par novo em competência exportada, imprime `EXPORTADA` em stdout. O encaminhamento à Pauta DP vem da lista para um C13 já lavrado que ficou entregue. `x_diff_mapa.txt:9`, `app/core/juizes.py:1239`, `app/ponto/management/commands/detectar_par_relampago.py:244`, `app/ponto/services/par_relampago_na_lista.py:248`, `app/ponto/services/par_relampago_na_lista.py:378`, `app/escala/services/cadastro_realidade.py:1270`
2. O comentário do contrato ainda diz `decide E RETRATA`. `app/ponto/tests/test_contract_juiz_batida.py:199`
3. O selo de host cobre 78 referências da atribuição inicial de `JUIZES`. O mapa tem 103 juízes, incluindo atribuições por família que o selo pula. `bin/tests/test_mapa_juizes.sh:30`, `app/core/juizes.py:1219`, `app/docs/MAPA-JUIZES.md:201`

## 13/12 15:51 · sessao 45d0fcf3b1e6 · - · - · origem=Ronald (tmux)

- **PDF auditável mensal** e **informacional avulso/lote** omitem retratadas. O coletor só oferece `dia['marcacoes']` em rescisão. Nos demais ramos o renderizador usa `dia['batidas']` apuráveis e deixa a coleção de retratadas vazia. `app/relatorios/pdf_espelho.py:254-267,307-316,560-582,722-748,767-805`, `app/ponto/services/espelho.py:1058`, `app/relatorios/views.py:1155-1158`, `app/relatorios/services.py:263-283`.
- **Rescisão web e PDF informacional de rescisão** mostram `HH:MM (retratada)`. A hora vem do timestamp original e o estado de `retratada_em`. A anotação não exibe tipo nem motivo. O selo existente verifica HTML e PDF e confirma que `dia['batidas']` retém somente as vivas. `app/folha/services/rescisao.py:98-104,123`, `app/templates/folha/_rescisao_posicao.html:48-57`, `app/relatorios/pdf_espelho.py:254-267,560-582`, `app/folha/tests/test_rescisao.py:488-504`.
- **API do app** `/api/espelho/v2/` omite retratadas e devolve `id`, `tipo`, `hora`, `timestamp`, `origem` de cada viva. Usa `espelho_do_colab` e `dia_das_batidas`, com mês civil próprio para as marcações. Dias sem vivas saem com `batidas: []`. V1 responde HTTP 410. `/api/me/` conta linhas cruas do dia civil e pode devolver o primeiro horário de entrada, sem estado de retratação, nos dois kernels. A representação no cliente nativo fica [nao verificado]. `app/api/urls.py:64,68,81`, `app/api/views.py:299-313,358-362,819-824,1296-1305,1329-1342,1416-1442,1540-1562`, `app/api/views_core.py:276-300,347-349`.
- **Espelho operacional / entrega**. `competencia_entregue` significa TXT vigente por empresa e competência. O download lê conteúdo gravado e o PDF do TXT traduz o mesmo registro. PDF anexado, caderno pronto e histórico de PDF com `arquivo_pdf` servem bytes armazenados. Uma emissão nova pode mudar texto/bytes e recalcula o hash auditável do PDF canônico. A rota pública de verificação consulta a existência do hash e assinatura externa, o arquivo enviado e a situação da competência 11 ficam [nao verificado]. O recálculo online é premissa operacional de `app/docs/CORTES.md:671`. `app/folha/export.py:668-703,802-856`, `app/folha/views.py:235-269,538-552,804-821`, `app/folha/models.py:174-188`, `app/relatorios/services.py:90-115`, `app/relatorios/views.py:1075-1098,1356-1375`, `app/relatorios/lote_espelho.py:252-256`, `app/folha/views_rescisao.py:81-84,105-112`, `app/relatorios/pdf_base.py:149-186`, `app/chamados/views.py:1186-1224`.
- `_dias_compactos`, identificado como drill do espelho vivo, serializa `dia['batidas']` em horários sem rótulo. Definição e testes são localizáveis, rota produtiva/entrega é [nao verificado]. `app/relatorios/services.py:146-159,183`, `app/relatorios/tests/test_pdf_realizado_do_dia.py:127-136`, `app/relatorios/tests/test_resumo_espelho_morto.py:38-48`.
- **Origem e RED.** `marcacoes_cruas_por_dia` já publica o cru em ordem timestamp/PK, conserva o mapa das vivas e reapresenta cópias em memória para projetar apenas o dia das retratadas. Se o turno reivindica a PK, vale o dia do turno. Sem reclamante, vale a data civil local. Publique `dia['marcacoes']` à parte no espelho e faça o PDF consumir a mesma projeção. Inclua presença de marcação na visibilidade do card, pois `_CAMPOS_CARD` atual pode esconder um dia sem previsto cuja única marca é retratada. O caso de mesmo minuto pode usar segundos distintos, pois o modelo exige unicidade para o timestamp exato por colaborador. `app/ponto/turnos.py:3001-3033,3036-3058,3114-3146,3196-3241,3248-3252`, `app/ponto/services/espelho.py:153,176,657-659,785-788`, `app/ponto/models.py:107-108`.
- **Recorte dos arquivos em voo.** O original da projeção `app/ponto/turnos.py` está em PAR-PELO-TURNO no x2 e pode ser reutilizado sem edição. Uma eventual ampliação para o app cruza DP-LOTE e LOST-UPDATE em `app/api/views.py`. Para compatibilidade com clientes antigos, o próprio endpoint oferece precedente de campo aditivo. `app/api/views.py:1532-1536,1627-1630`, x2 fornecido.

## 13/12 15:51 · sessao 54b02b7efa73 · - · - · origem=Ronald (tmux)

A cópia confirma exibição parcial. Calendário e rescisão mostram a retratada, mas usam eixos e rótulos diferentes. Os espelhos web e PDFs comuns a omitem das marcações do dia. `app/colaboradores/services/calendario.py:373`, `app/templates/colaboradores/partials/_calendario_grade.html:138`, `app/relatorios/pdf_espelho.py:258`, `app/relatorios/pdf_espelho.py:562`, `app/ponto/services/espelho.py:1058`.

| Superfície | Comportamento e fonte |
|---|---|
| Calendário e calendário no painel lateral | Hora riscada e tooltip `DECISAO HUMANA: marcacao retratada`, com dados de trilha quando disponíveis. O prefixo humano é incondicional mesmo para retratação de outra origem. ORM cru das retratadas por instante, agrupadas pelo dia civil local. As vivas vêm dos turnos. `app/colaboradores/services/calendario.py:353`, `app/colaboradores/services/calendario.py:371`, `app/colaboradores/services/calendario.py:379`, `app/templates/colaboradores/partials/_calendario_grade.html:131`, `app/templates/colaboradores/partials/_calendario_grade.html:138`, `app/templates/colaboradores/partials/painel_colaborador.html:186`. |
| Espelho web, colaborador e gestor | Mesma rota e casca. A faixa semanal e o card omitem. “Últimas batidas registradas” pode mostrar a retratada entre as seis mais recentes de todo o histórico, com o rótulo normal Entrada/Saída. `app/ponto/views.py:114`, `app/ponto/views.py:161`, `app/ponto/views.py:210`, `app/templates/ponto/espelho.html:73`, `app/templates/ponto/espelho.html:154`, `app/templates/ponto/espelho.html:179`, `app/templates/ponto/espelho.html:244`. |
| PDF auditável, PDF informacional comum e cartão | Ambos convergem no coletor e na mesma montagem da tabela. Sem a origem rescisão, leem `dia['batidas']` apuráveis e omitem a retratada. O lote tenta auditável e, se recusado, usa o informacional. `app/relatorios/pdf_espelho.py:254`, `app/relatorios/pdf_espelho.py:307`, `app/relatorios/pdf_espelho.py:562`, `app/relatorios/pdf_espelho.py:735`, `app/relatorios/pdf_espelho.py:786`, `app/relatorios/services.py:193`, `app/relatorios/services.py:267`. |
| Rescisão, posição web e PDF informacional | Mostra `HH:mm (retratada)`. O coletor usa `marcacoes_cruas_por_dia`, que reapresenta cópias em memória para obter o dia das retratadas, preserva o mapa das vivas e devolve as `Batida` originais. `app/folha/services/rescisao.py:104`, `app/folha/views_rescisao.py:101`, `app/templates/folha/_rescisao_posicao.html:51`, `app/relatorios/pdf_espelho.py:258`, `app/relatorios/pdf_espelho.py:582`, `app/ponto/turnos.py:3126`. |
| Dashboard de gestão | Feed de até 30 marcações cruas de hoje, sem rótulo de retratação. Os três leitores do feed são a carga inicial, atualização JSON e célula viva. Contador operacional “batidas hoje” usa universo apurável. `app/core/views.py:106`, `app/core/views.py:188`, `app/core/views.py:1149`, `app/core/cell.py:6`, `app/templates/core/_d2_feed.html:14`. |
| Painel situacional | Última marca crua, sem rótulo. A classificação de adesão usa outro universo. `app/colaboradores/services/situacional.py:137`, `app/colaboradores/services/situacional.py:146`, `app/colaboradores/services/situacional.py:176`, `app/colaboradores/painel_cell.py:33`, `app/templates/colaboradores/partials/_ps_linha.html:20`. |
| Painel operacional/TV | A indicação `ent.` omite a retratada e se alimenta do universo de presença apurável. `app/templates/core/_painel_card.html:57`, `app/core/services/painel_op.py:78`, `app/core/services/painel_op.py:197`, `app/ponto/turnos.py:2228`. |
| Ficha | “ultima batida” aplica `retratada_em__isnull=True`, omitindo a retratada. `app/colaboradores/services/ficha.py:145`, `app/colaboradores/services/ficha.py:216`, `app/templates/colaboradores/partials/_cabecalho_ficha.html:9`. |
| Diagnóstico do colaborador | Matriz reutiliza calendário e seu rótulo, quando disponível. Lista de até oito marcas dos últimos sete dias usa ORM cru e imprime hora e E/S sem rótulo. `app/colaboradores/services/drawer.py:26`, `app/colaboradores/services/drawer.py:40`, `app/colaboradores/services/drawer.py:62`, `app/colaboradores/services/drawer.py:108`, `app/templates/colaboradores/partials/_drawer_diagnostico.html:35`, `app/templates/colaboradores/partials/_drawer_diagnostico.html:47`. |
| Diagnóstico de escala por dia, mensageria | Omite, com `batidas_apuraveis` pareadas por turno. `app/api/urls.py:43`, `app/api/views_mensageria.py:2012`, `app/ponto/services/diagnostico_escala.py:128`, `app/ponto/services/diagnostico_escala.py:144`, `app/ponto/services/diagnostico_escala.py:159`. |
| Histórico com GPS | Pode mostrar a retratada com hora, tipo e origem, sem rótulo. Lista GPS crua e resumo apurável. `app/colaboradores/services/detalhe.py:35`, `app/colaboradores/services/detalhe.py:45`, `app/templates/colaboradores/detalhe.html:178`. |

A lacuna de lei de agrupamento é demonstrável. Às 07h em D+1, a retratada vai ao dia civil D+1 no calendário e ao dia D do turno na rescisão. As opções são dia civil para retratadas ou atribuição geométrica da rescisão com fallback civil. L-085 rege jornada e L-025 exige o cru na exibição. O corte da tentativa sem PK em C.1 não resolve esse caso de marcação já gravada. `app/templates/colaboradores/partials/_calendario_grade.html:127`, `app/ponto/tests/test_dia_das_batidas_estavel_na_janela.py:82`, `app/docs/LEIS.md:76`, `app/docs/LEIS.md:119`, `app/docs/CORTES.md:673`.

A apresentação pode compartilhar uma projeção por PK com `retratada_em` como fonte de situação e `decisao_de` como fonte de trilha humana. O rótulo geral não pode inferir autoria humana de toda marca com `retratada_em`. O recorte web também exige eliminar a duplicação de critérios da faixa e do card para a única marcação retratada. O padrão literal é `single source of truth / um juiz por pergunta`. O diff em `ponto/` cai na classificação vigente de mão única. `app/ponto/models.py:68`, `app/ponto/services/retratar_humano.py:84`, `app/ponto/services/espelho.py:153`, `app/ponto/services/espelho.py:176`, `app/templates/ponto/espelho.html:179`, `app/docs/PLANO-PADROES.md:49`, `CLAUDE.md:158`.

## 13/12 15:51 · sessao 5a8a8e3ce694 · PUBLICADOR-NUMA-PASSADA · verificador · origem=Code

RESUMO: bloqueia 1 | fila 2 | proximo: fazer o selo reprovar uma segunda varredura real | onde: bin/tests/test_nome_numa_varredura.sh:109

**BLOQUEIA**

- O teto conta chamadas aos padrões instrumentados. Injetei uma segunda varredura completa das corridas em `mascarar` e `achados`, e o teste passou nas duas operações. `bin/tests/test_nome_numa_varredura.sh:20`, `bin/tests/test_nome_numa_varredura.sh:99`

**FILA**

- Um CPF com dígitos Unicode pode ficar exposto no diagnóstico de recusa após a troca de um token. Reproduzido também com o laço antigo. `bin/nome_no_texto.py:191`, `bin/nome_no_texto.py:222`, `bin/raspar_publico.py:36`
- `apos_id` conta um casamento mesmo quando o texto fica intacto. `bin/nome_no_texto.py:181`, `bin/nome_no_texto.py:191`

**Verificado**

- Em 36.072 comparações sintéticas com o laço antigo do diff, texto, contadores e ordem dos achados coincidiram, inclusive com sobreposição, repassada e Unicode. Nenhum caso mascarou a mais ou a menos. Na etapa de tokens, 400 mil caracteres e um token deram 4,3 ms no antigo e 45,9 ms no novo. `bin/nome_no_texto.py:56`, `bin/nome_no_texto.py:146`, `bin/nome_no_texto.py:169`
- Chaves e assinaturas preservadas. O Codex, o relato e o estado do Codex chegam pelo raspador. O teste da Grade reordena `tok_solto`. `bin/nome_no_texto.py:69`, `bin/nome_no_texto.py:169`, `bin/nome_no_texto.py:197`, `bin/codex_pergunta.sh:883`, `bin/relato.sh:226`, `bin/codex_estado.sh:30`, `bin/tests/test_grade_publicada.py:343`
- Selo novo passou. As mutações em memória caíram por borda, perda de consulta, exceção, caixa e Unicode. Os patches originais, o selo público integral e a igualdade de bytes e ordem em produção ficam [nao verificado]. `bin/tests/test_nome_numa_varredura.sh:42`, `bin/tests/test_publicacao_sem_nome.sh:32`, `x_equivalencia_real.txt:17`

## 13/12 15:51 · sessao 5e624be82892 · - · - · origem=Ronald (tmux)

- `CLAUDE.md:11-23,123-140` e `app/docs/LEIS.md:59-60,76,88` determinam fonte única: exibição lê marcações cruas, apuração lê `batidas_apuraveis`, PDF e espelho leem o mesmo juiz de dia. `app/docs/CORTES.md:344` determina o dia do turno que reclama a PK e o dia local quando nenhum turno a reclama. L-085 rege o dia de início da jornada (`app/docs/LEIS.md:119`). Presença apurável consome só marcas vivas (`app/docs/CORTES.md:673`).
- A autoridade de estado é `Batida.retratada_em`, separada de `aprovada` (`app/ponto/models.py:65-70`). A leitura crua já existe em `app/ponto/turnos.py:3126-3146`, por PK, preservando dias das vivas e reapresentando marcas retratadas só em memória. `timestamp` e `tipo` vêm do registro (`app/ponto/models.py:25-27`). Mesmo minuto pode conter duas PKs com segundos distintos (`app/ponto/models.py:105-109`, `app/ponto/turnos.py:3036-3053`).
- `app/docs/CORTES.md:341-342` estabelece motivo obrigatório pela porta humana, trilha e desfazer em 7 dias, além de limitar o ícone de decisão humana a ato humano. `app/ponto/services/retratar_humano.py:76-98,146-178,187-206` lê motivo por PK e grava/desfaz pela porta. `app/ponto/services/retratar_humano.py:11-12` registra riscado em tela e asterisco em documento. O calendário chama marca automática de “DECISAO HUMANA” quando inexiste `b.decisao` (`app/templates/colaboradores/partials/_calendario_grade.html:138`). A lacuna é a exposição do motivo por audiência. Exemplo de texto livre de uma retratação: (a) status comum e detalhes onde já autorizados, (b) propagação também do motivo cadastrado a colaborador/PDF, com revisão de contrato. [não verificado]
- Na virada, calendário usa data local da retratada (`app/colaboradores/services/calendario.py:373-378`) e o PDF auditável usa reapresentação em memória (`app/relatorios/pdf_espelho.py:259-261`, `app/ponto/turnos.py:3132-3145,3194-3199,3229-3240`). Se E às 22h e S retratada às 02h, a regra de projeção pode usar (a) juiz vigente em reapresentação só de leitura, S em D se reclamada, ou (b) dia civil D+1 para qualquer retratada, pois a marca saiu dos turnos vivos. `app/docs/CORTES.md:344` manda obedecer ao juiz mas não explicita o universo reapresentado, e L-085 rege a jornada. [não verificado]
- `CLAUDE.md:158-174` e `app/docs/CORTES.md:646` classificam diff em `ponto/` como mão única, com censo, mutante, revisão e opus. `CLAUDE.md:233-238` exige alcance em pessoas e dias na entrada de obra, com limiar de 10 e condição de dinheiro errado exportado. A divergência de software sustenta a classe **OBRA**; abertura formal pelo critério quantitativo da sonda fica [não verificado]. `CLAUDE.md:189-202,218-221` e `app/docs/LEIS.md:140` exigem duas opções com custo para lacuna real.
- `.claude/skills/cura-e-selos/SKILL.md:13-19,25-27` exige contrato, RED, censo e semântica comum. `.claude/skills/fila-e-dossie/SKILL.md:32-34` exige dossiê e matriz. `.claude/skills/front-ui/SKILL.md:14-16` disciplina as duas cascas. `.claude/skills/dinheiro-e-exportacao/SKILL.md:25-36`, `app/docs/CORTES.md:671`, `app/docs/LEIS.md:127,160-161` distinguem projeção online e competência guardada ou não guardada. Nenhuma regeneração decorre do contrato de exibição.
- Padrão principal literal `single source of truth / um juiz por pergunta` (`app/docs/PLANO-PADROES.md:55-58`). `Immutable event log + compensating event` / `batida so retratada` é a invariante preservada (`app/docs/GLOSSARIO.md:28`). `app/docs/LEIS.md:146` exige que o padrão declarado seja realizado. Os testes existentes de transição/isolamento estão em `app/ponto/tests/test_porta_retratar_batida.py:94,132,201,223` e `app/ponto/tests/test_batidas_apuraveis.py:32,46`.

## 13/12 15:47 · sessao 3878e5894d96 · SELOS-DE-HOST-VERMELHOS-NO-MAIN · construtor · origem=Code

RESUMO: verde | proximo: Code repetir a comparação byte a byte e certificar os selos | onde: bin/tests/test_mapa_juizes.sh:63

O único valor alterado no registro foi o motivo de `o par e relampago?`. A comparação por AST confirmou que chaves, perguntas, sítios, assinaturas e predicados foram preservados. O mapa foi regravado integralmente com os bytes do gerador. [app/core/juizes.py:1239, bin/gerar_mapa_juizes.py:66]

### RED observado e mutantes

- **Base gravada.** O selo de host saiu com `rc=1` e apontou apenas a ausência de `ponto/juiz_dia_aberto.py::dia_aberto_descontada_a_sobra`. Depois da regeneração, saiu com `rc=0`, `FAMS=6 REFS=78`. [app/core/juizes.py:221, bin/tests/test_mapa_juizes.sh:45, bin/tests/test_mapa_juizes.sh:63]
- **Base regenerada em memória.** A guarda `GuardasDoEmbutidoTest.test_MORDE_textos_descrevem_a_lavra_do_cron` passou com o Markdown antigo gravado e falhou na projeção da base, na asserção de `lavra C13`. Com o motivo corrigido, passou também na projeção regenerada. Executei o método existente com `unittest.TestCase` no lugar de `django.test.SimpleTestCase`. [app/ponto/tests/test_guardas_par_relampago.py:9, app/ponto/tests/test_guardas_par_relampago.py:34]
- **`01.patch`.** O patch devolve o texto antigo do motivo ao registro. Apliquei o conteúdo do patch em memória e regenerei o Markdown em memória antes de executar a mesma guarda. A única linha da projeção que mudou foi a do par relâmpago, e a guarda matou o mutante com `AssertionError: 'lavra C13' not found`. [bin/mutantes_m1_mapa/01.patch:5, app/docs/MAPA-JUIZES.md:27, app/ponto/tests/test_guardas_par_relampago.py:39]
- **`mapa_cron_retrata`.** O mutante existente encontrou uma única ocorrência da frase longa no mapa corrigido. A substituição por `decide e RETRATA` também fez a guarda falhar na asserção de `lavra C13`. [app/ponto/tests/par_relampago_mutantes.py:367, app/ponto/tests/par_relampago_mutantes.py:424, app/ponto/tests/test_guardas_par_relampago.py:39]

### Censo do motivo

- **Produção.** O gerador lê o valor e o publica. O RELATO encaminha o mapa à raspagem, que lê o documento inteiro e o compara com os padrões de dados pessoais. Nenhum leitor de produção encontrado compara a redação específica do motivo com um valor esperado. O diagrama usa as chaves e a contagem de `SEM_JUIZ`. [bin/gerar_mapa_juizes.py:48, bin/relato.sh:226, bin/relato.sh:234, bin/raspar_publico.py:28, bin/nome_no_texto.py:134, app/core/management/commands/gerar_diagrama.py:753, app/core/management/commands/gerar_diagrama.py:782]
- **Testes.** O contrato de batida exige que o motivo esteja preenchido. A guarda lê a linha do Markdown e exige `lavra C13` e `tripwire_celulas`. O mutador procura a frase longa e exige uma ocorrência. O selo de publicação varre o documento inteiro em busca de dados pessoais. O selo de mapa lê o Markdown para conferir famílias, referências de juízes e a marca de geração. [app/ponto/tests/test_contract_juiz_batida.py:204, app/ponto/tests/test_guardas_par_relampago.py:37, app/ponto/tests/par_relampago_mutantes.py:368, app/ponto/tests/par_relampago_mutantes.py:424, bin/tests/test_publicacao_sem_nome.sh:60, bin/tests/test_mapa_juizes.sh:24, bin/tests/test_mapa_juizes.sh:42, bin/tests/test_mapa_juizes.sh:61]

### Diff do mapa

| Mudança | Linha no mapa | Fonte no registro |
|---|---|---|
| Motivo do par relâmpago passa a conter `lavra C13 em competencia aberta e relata a exportada para a Pauta DP` | `app/docs/MAPA-JUIZES.md:27` | `app/core/juizes.py:1239` |
| Entra `dia_aberto_descontada_a_sobra` | `app/docs/MAPA-JUIZES.md:36` | `app/core/juizes.py:221` |
| Entra `razao_da_sobra` | `app/docs/MAPA-JUIZES.md:70` | `app/core/juizes.py:1342` |
| A pergunta de `pode_executar_csf` vira “a cobranca sem furo pode ser executada pelo sistema?” e muda de posição pela ordenação | `app/docs/MAPA-JUIZES.md:102`, `bin/gerar_mapa_juizes.py:44` | `app/core/juizes.py:318` |
| Entra `destino_volta` | `app/docs/MAPA-JUIZES.md:166` | `app/core/juizes.py:748`, `app/core/juizes.py:764` |
| Pendentes de `tela` passam de 109 para 108 | `app/docs/MAPA-JUIZES.md:177` | `app/core/juizes.py:770` |
| Pendentes de `portas` passam de 124 para 123 | `app/docs/MAPA-JUIZES.md:185` | `app/core/juizes.py:1073` |
| Total de juízes de `turno/marcos` passa de 15 para 16 | `app/docs/MAPA-JUIZES.md:192` | `app/core/juizes.py:221` |
| Total de juízes de `escala` passa de 2 para 3 | `app/docs/MAPA-JUIZES.md:194` | `app/core/juizes.py:1342` |
| Totais de `tela` passam de 11 para 12 juízes e de 109 para 108 pendentes | `app/docs/MAPA-JUIZES.md:199` | `app/core/juizes.py:764`, `app/core/juizes.py:770` |
| Total de pendentes de `portas` passa de 124 para 123 | `app/docs/MAPA-JUIZES.md:200` | `app/core/juizes.py:1073` |
| Total geral passa de 100 para 103 juízes e de 244 para 242 pendentes, com 5 sem juiz | `app/docs/MAPA-JUIZES.md:201`, `bin/gerar_mapa_juizes.py:62` | `app/core/juizes.py:221`, `app/core/juizes.py:764`, `app/core/juizes.py:770`, `app/core/juizes.py:1073`, `app/core/juizes.py:1342` |

### Reprodução byte a byte

Execute a partir de `app/`. O comando abaixo captura a saída do gerador em memória e a compara com o mapa gravado. Para regravar, acrescente `--gravar` depois de `python3 -`. [bin/gerar_mapa_juizes.py:15, bin/gerar_mapa_juizes.py:66]

```bash
PYTHONDONTWRITEBYTECODE=1 python3 - <<'PY'
from io import StringIO
from pathlib import Path
import sys

gerador = Path("../bin/gerar_mapa_juizes.py")
mapa = Path("docs/MAPA-JUIZES.md")
saida = StringIO(newline="\n")

def abrir(caminho, modo, *, encoding):
    assert (caminho, modo, encoding) == ("/app/docs/MAPA-JUIZES.md", "w", "utf-8")
    return saida

exec(compile(gerador.read_bytes(), str(gerador), "exec"), {"open": abrir})
dados = saida.getvalue().encode("utf-8")
if sys.argv[1:] == ["--gravar"]:
    mapa.write_bytes(dados)
else:
    assert mapa.read_bytes() == dados, "MAPA-JUIZES.md difere da projeção"
PY
```

Execução pelo runner Django, suíte completa, publicação e certificação pelo Code e pelo Opus [nao verificado]. [nao verificado]

## 13/12 15:44 · sessao b536d1e8b29a · SELOS-DE-HOST-VERMELHOS-NO-MAIN · construtor · origem=Code

RESUMO: verde | proximo: certificação do Code e verificação do Opus | onde: bin/tests/test_inventario_gerador.sh:6

Migrei as 65 etiquetas para `caminho.py::nome_qualificado` ou `caminho.md#chave`. Nas quatro baterias, só o campo `nascente` mudou. CMP-16 aponta para `_dias_sem_decisao` e AUS-06 para a pergunta sobre o recibo de férias. [app/ponto/tests/test_inventario_escala.py:191, app/ponto/tests/test_inventario_ausencia.py:148, app/folha/tests/test_inventario_folha.py:134, app/folha/tests/test_inventario_competencia.py:475]

Gerador e censo chamam o mesmo resolvedor. Ambos recusam âncoras ausentes, ambíguas e no formato antigo. O guia publica a linha atual em `arquivo:linha`. Os testes conferiram a retenção da emissão anterior, o manifesto e o reuso. [app/folha/tests/_inventario_bateria.py:90, app/folha/tests/_inventario_c3_mutantes.py:132, bin/gerar_inventario.py:265, bin/gerar_inventario.py:277, bin/gerar_inventario.py:698, bin/tests/test_grade_fonte_em_dados.py:927]

**RED observado.** Na base, reproduzi 25 falhas nos 21 testes do selo, 24 por CMP-16 e uma por AUS-06. Os dois testes de publicação, rodados à parte, também pararam em CMP-16. Para observar o RED específico dos cinco testes novos, ajustei em memória os ponteiros numéricos de CMP-16, AUS-06 e ESC-09. Assim, os cinco falharam pelas regras que exercitam. Na cópia final passaram os 21 testes originais, os cinco novos e os dois de publicação. [app/folha/tests/test_inventario_competencia.py:475, app/ponto/tests/test_inventario_ausencia.py:148, app/ponto/tests/test_inventario_escala.py:354, bin/tests/test_grade_fonte_em_dados.py:883, bin/tests/test_grade_publicada.py:806, bin/tests/test_inventario_gerador.sh:6]

| Mutante | Motivo da morte observada |
|---|---|
| `bin/mutantes_m1_ancora/01.patch:8` | Aceita a primeira ocorrência de uma âncora duplicada. Gerador e censo aceitaram a duplicata em Python e em Markdown. `bin/tests/test_grade_fonte_em_dados.py:961` |
| `bin/mutantes_m1_ancora/02.patch:9` | Devolve a linha 1 quando a âncora some. Gerador e censo aceitaram a remoção nas duas fontes. `bin/tests/test_grade_fonte_em_dados.py:950` |
| `bin/mutantes_m1_ancora/03.patch:19` | Fixa a primeira linha resolvida. A função e a chave da tabela mantiveram as linhas antigas após a inserção. `bin/tests/test_grade_fonte_em_dados.py:900` |
| `bin/mutantes_m1_ancora/04.patch:58` | Faz o censo usar uma cópia do resolvedor. O teste detectou que o censo deixou de chamar o resolvedor da bateria. `bin/tests/test_grade_fonte_em_dados.py:883` |
| `bin/mutantes_m1_ancora/05.patch:8` | Volta a aceitar `caminho:linha`. Gerador e censo aceitaram a etiqueta numérica de CMP-16. `bin/tests/test_grade_fonte_em_dados.py:976` |

**[nao verificado]** Suíte Django com banco, emissão em produção, certificação do Code e verificação do Opus. [nao verificado]

## 13/12 15:43 · sessao 9c2fcd670ae6 · ORIGEM-DISPUTA-S84-RETRO · verificador · origem=Code

RESUMO: achado | proximo: rodar a suíte inteira e conferir o grafo com a 0079 da Folha | onde: app/ponto/migrations/0079_alter_batida_origem_s84.py:7

**BLOQUEIO.** Nenhuma regressão da candidata isolada foi demonstrada. O recorte registra 12 testes verdes. A integração com a `0079` da Folha tem uma condição de bloqueio: se as duas migrations ficarem como folhas independentes de `ponto`, o Django recusa o grafo. A obra introduz essa colisão potencial ao adicionar sua própria folha. O arquivo e a dependência da outra `0079` ficam [nao verificado]. `x_red.txt:2` · `x_red.txt:28` · `app/ponto/migrations/0079_alter_batida_origem_s84.py:7` · `app/docs/RELATO.md:1388` · `app/docs/RELATO.md:4783`

**FILA.** Já na main, o espelho web omitia a procedência, alguns painéis exibiam a chave crua, o tooltip recebia entidades HTML e o PDF cortava a observação. A obra melhora o rótulo onde a procedência já aparece. A repetição no ramo sem carimbo e o detalhe do corte estão na seção 5. `app/templates/ponto/espelho.html:77` · `app/templates/ponto/espelho.html:254` · `app/templates/core/dashboard2.html:287` · `app/templates/core/_origem_batida.html:14` · `app/relatorios/pdf_espelho.py:658`

### 1. D1 a D5

- **D1 — Cumprida.** A chave `disputa_s84_retro` recebe **Marcação retroativa de disputa (S84)** nas choices usadas pelo campo. `app/ponto/models.py:16` · `app/ponto/models.py:23` · `app/ponto/models.py:49`
- **D2 — Cumprida.** O serviço lê o rótulo do modelo e preserva a saída para valores desconhecidos. A frase usa esse rótulo nos três ramos de vínculo. `app/ponto/services/procedencia_batida.py:28` · `app/ponto/services/procedencia_batida.py:75`
- **D3 — Cumprida na cópia.** A `0079` depende da `0078_ausencia_agendamento_ferias` e contém um único `AlterField`, sem operação de dados. `app/ponto/migrations/0079_alter_batida_origem_s84.py:6` · `app/ponto/migrations/0079_alter_batida_origem_s84.py:10`
- **D4 — Cumprida.** O plantio passa e grava a chave literal. A guarda por prefixo, a lista de intocáveis e a classificação de aparelho preservam o tratamento da S84. `app/chamados/services/materializacao.py:1704` · `app/ponto/registro_batida.py:224` · `app/ponto/management/commands/detectar_par_relampago.py:114` · `app/ponto/services/veredito_celula.py:20` · `app/ponto/registro_batida.py:101`
- **D5 — Cumprida no diff fornecido.** São os quatro arquivos autorizados. A migration altera somente a declaração do campo. A cópia veio sem metadados Git, então confirmei o conteúdo local e usei o diff anexado para delimitar os arquivos. A identidade Git do hash e o estado gravado em produção ficam [nao verificado]. `app/ponto/models.py:23` · `app/ponto/services/procedencia_batida.py:28` · `app/ponto/migrations/0079_alter_batida_origem_s84.py:11` · `app/ponto/tests/test_procedencia_batida.py:42`

### 2. Quem escreve e quem lê

- **Escrita.** O ramo `hora` do materializador fornece `disputa_s84_retro`, a porta `registrar_batida` grava o argumento e o materializador liga a pergunta e registra a trilha. O ramo `data_hora` fornece `disputa_ancora`. As portas API/PWA, a regularização externa e o veredito também passam origens à mesma porta. Há ainda uma reclassificação de batida existente: a aprovação offline chama `anotar` com `origem='app'`. O comando de ensaio usa `semear` para escrita em lote. `app/chamados/services/materializacao.py:1703` · `app/chamados/services/materializacao.py:1760` · `app/chamados/services/materializacao.py:1779` · `app/chamados/services/materializacao.py:1824` · `app/ponto/registro_batida.py:223` · `app/api/views.py:660` · `app/api/views_core.py:649` · `app/ponto/services/triagem_batida.py:699` · `app/chamados/services/regularizacao_ext.py:67` · `app/ponto/services/veredito_celula.py:490` · `app/ponto/views.py:483` · `app/ponto/registro_batida.py:365` · `app/ponto/registro_batida.py:473`
- **Leitores que mudam.** O campo passa a aceitar a chave, `get_origem_display()` ganha o rótulo e o filtro do Admin oferece `?origem__exact=disputa_s84_retro`. O Admin usa `origem` na coluna e no filtro e é de leitura. A procedência é o leitor explícito de `Batida.ORIGEM_CHOICES` em produção que encontrei. A renderização integral do Admin fica [nao verificado]. `app/ponto/models.py:49` · `app/ponto/tests/test_procedencia_batida.py:44` · `app/ponto/tests/test_procedencia_batida.py:61` · `app/ponto/admin.py:11` · `app/core/admin.py:53` · `app/ponto/services/procedencia_batida.py:31`
- **Seleção e regras.** Auditoria, passivo e vigia consultam a chave literal. O par-relâmpago consulta o prefixo. Veredito e flip consultam os intocáveis. A procedência exclui `app`; selfie, cron de selfie, adesão e fila offline têm seus próprios filtros. Esses caminhos usam o valor gravado. `app/chamados/management/commands/auditar_disputas.py:103` · `app/ponto/services/passivo_s84.py:53` · `app/ponto/management/commands/vigia_plantio_overnight.py:30` · `app/ponto/management/commands/vigia_plantio_overnight.py:73` · `app/ponto/management/commands/detectar_par_relampago.py:114` · `app/ponto/services/veredito_celula.py:420` · `app/ponto/services/flip_auto.py:238` · `app/ponto/services/procedencia_batida.py:42` · `app/ponto/registro_batida.py:116` · `app/ponto/management/commands/marcar_foto_ausente_retro.py:68` · `app/colaboradores/services/senha_provisoria.py:24` · `app/ponto/views.py:452`
- **API, templates e JavaScript.** Espelho v2 e diagnóstico diário devolvem a chave crua. O diagnóstico também alimenta a ficha e a mensageria. Os dois `api_me` selecionam `origem` internamente e devolvem a contagem de batidas. Modal do painel e histórico, tabela e mapa do colaborador exibem o valor cru. As cores e os ícones desses caminhos vêm do tipo, do estado da linha ou da presença de procedência. A apresentação no app nativo e a existência de consumidores externos que validem a enumeração ficam [nao verificado]. `app/api/views.py:1441` · `app/ponto/services/dia_do_colab.py:61` · `app/colaboradores/services/ficha.py:282` · `mensageria/nucleo/core_client.py:352` · `app/api/views.py:304` · `app/api/views.py:363` · `app/api/views_core.py:290` · `app/api/views_core.py:349` · `app/core/views.py:980` · `app/core/views.py:1005` · `app/templates/core/dashboard2.html:269` · `app/templates/core/dashboard2.html:287` · `app/templates/colaboradores/detalhe.html:184` · `app/templates/colaboradores/detalhe.html:237` · `app/templates/core/_origem_batida.html:14`
- **SQL, importação, agregação e exportação.** O SQL da conferência incremental inclui `origem` no hash dos dados crus. O AEJ web devolve `410` e aponta para sincronização Nexti externa, cujo código fica [nao verificado]. Nos caminhos examinados, a API monta os dicionários diretamente, o contador de `/me/` conta linhas, o TXT consulta apuração e vigência, e o PDF é o exportador que consome o rótulo. Há ainda cópia crua na simulação, no diagnóstico de slots, na trilha do passivo e na nota do detector de ausências. `bin/sombra_incremental.sh:34` · `bin/sombra_incremental.sh:76` · `app/ponto/views.py:58` · `app/api/views.py:1436` · `app/api/views.py:363` · `app/folha/export.py:668` · `app/folha/export.py:1033` · `app/relatorios/pdf_espelho.py:650` · `app/ponto/services/simular_dia.py:32` · `app/chamados/management/commands/medir_ramo_slot_celula.py:141` · `app/ponto/management/commands/passivo_disputa_retro.py:168` · `app/ponto/management/commands/detectar_ausencias.py:879`

### 3. `NAO_DECLARADOS` e texto antigo

O teste retirado da main exigia que a S84 estivesse no mapa auxiliar, fora das choices e com rótulo humano. As duas primeiras condições foram revogadas pelo brief. A terceira tem cobertura no display, na procedência e no teste de que valor desconhecido continua visível. O teste de `chamados` ainda injeta `NAO_DECLARADOS={}` no ambiente local, mas verifica texto de **Ajuste Manual** e a trilha de validação/materialização. Essa sobra já existia na main e fica em **FILA**. `x_diff_obra.txt` [nao verificado quanto à linha do anexo] · `app/ponto/tests/test_procedencia_batida.py:50` · `app/ponto/tests/test_procedencia_batida.py:75` · `app/ponto/tests/test_procedencia_batida.py:92` · `app/ponto/tests/test_procedencia_batida.py:173` · `app/chamados/tests/test_e4c_f8_sem_banco.py:125`

A busca pelo rótulo antigo não encontrou comparação literal ativa na cópia. Tela e PDF consomem a frase montada. O comentário do calendário guarda a formulação histórica, e o backlog ainda descreve a chave como fora das choices. É **FILA** de documentação que já vinha da main. `app/templates/core/_origem_batida.html:14` · `app/ponto/services/procedencia_batida.py:99` · `app/colaboradores/services/calendario.py:738` · `app/docs/BACKLOG.md:1864`

### 4. Migration, SQL e trava

A definição anterior e a nova mantêm `CharField`, `max_length=20` e `default='app'`. A diferença é a choice. A previsão para o PostgreSQL é **nenhum DDL ou DML sobre `ponto_batida` e nenhuma trava de tabela nela por essa operação**. A aplicação ainda registra a migration em `django_migrations`. O SQL emitido e as travas observadas ficam [nao verificado]. `app/ponto/migrations/0031_alter_batida_origem.py:16` · `app/ponto/migrations/0079_alter_batida_origem_s84.py:11` · `app/requirements.txt:13`

O recorte verde inclui a igualdade entre o campo da migration e o do modelo. Isso verifica o campo alvo. O resultado de `makemigrations --check --dry-run` para a árvore inteira fica [nao verificado]. O Python disponível não importa `django.core.management`. Na integração, o grafo precisa terminar com uma única folha de `ponto`; o teste também fixa o nome e a dependência atuais e precisa acompanhar eventual encadeamento. `app/manage.py:9` · `app/ponto/tests/test_procedencia_batida.py:95` · `x_red.txt:2` · `x_red.txt:28`

### 5. O que aparece na tela e no PDF

| Superfície | Antes e depois |
|---|---|
| **Espelho web do colaborador e do gestor** | Com ou sem pergunta, as listas mostram hora e tipo sem a frase de procedência. Já era assim na main, embora o montador anexe a frase. `app/ponto/views.py:119` · `app/ponto/views.py:211` · `app/templates/ponto/espelho.html:77` · `app/templates/ponto/espelho.html:155` · `app/templates/ponto/espelho.html:254` · `app/ponto/services/espelho.py:761` |
| **Calendário do DP/gestor** | Onde o ícone aparece, **“plantada por resposta de disputa (passivo S84)”** vira **“Marcação retroativa de disputa (S84)”**. Com pergunta, segue a data/autor da validação, o carimbo de materialização disponível ou o número da pergunta e o aviso de falta de carimbo. Sem pergunta, segue “Sem pergunta de origem registrada” e a indicação do histórico. Para órfã sem permissão de veredito, a linha mostra a razão da sobra sem o ícone de procedência. `app/colaboradores/views.py:2030` · `app/templates/colaboradores/partials/_calendario_grade.html:136` · `app/templates/core/_origem_batida.html:14` · `app/ponto/services/procedencia_batida.py:52` · `app/ponto/services/procedencia_batida.py:75` |
| **PDF auditável e informacional** | Ambos usam o mesmo renderizador. Nas observações sai a hora seguida da mesma procedência, com o rótulo novo e o complemento correspondente à presença da pergunta. O limite é de **120 caracteres para todas as observações do dia**. O rótulo novo libera dez caracteres. No ensaio em memória com uma única nota e pergunta sem carimbo, a candidata termina em “ainda sem”, antes de dizer o que falta. A renderização do PDF e a incidência real desse corte ficam [nao verificado]. `app/relatorios/pdf_espelho.py:650` · `app/relatorios/pdf_espelho.py:658` · `app/relatorios/pdf_espelho.py:748` · `app/relatorios/pdf_espelho.py:800` · `app/ponto/services/procedencia_batida.py:81` |

**FILA de texto já presente na main.** O ramo sem carimbo repete “disputa”. O `title` recebe sequências como `&oacute;` via interpolação comum, e o conversor do PDF apaga `&aacute;` em “está”, produzindo “est” quando o trecho cabe. O rótulo novo melhora o caso sem pergunta ao retirar a atribuição direta a uma resposta. `app/ponto/services/procedencia_batida.py:75` · `app/ponto/services/procedencia_batida.py:81` · `app/ponto/services/procedencia_batida.py:85` · `app/ponto/services/procedencia_batida.py:99` · `app/templates/core/_origem_batida.html:14`

### 6. REDs, mutantes e cobertura retirada

| Prova | Resultado |
|---|---|
| **Campo, display e filtro** | Na main, o campo dá erro e os outros dois subtestes falham. M1 repete os três sinais esperados ao retirar a choice, além de quebrar a paridade com a migration e o rótulo da procedência. A classe exata da exceção do campo fica [nao verificado]. `app/ponto/tests/test_procedencia_batida.py:44` · `x_red.txt:4` · `x_red.txt:11` |
| **Procedência com e sem pergunta** | A main e M2 falham nos dois subtestes do rótulo e na prova que troca a choice em memória. M2 também derruba o teste anterior que exige o modelo como fonte. `app/ponto/tests/test_procedencia_batida.py:63` · `app/ponto/tests/test_procedencia_batida.py:90` · `app/ponto/tests/test_procedencia_batida.py:168` · `x_red.txt:8` · `x_red.txt:18` |
| **Migration** | Na main, falta o módulo pedido pelo teste. M3 morre pelo motivo correto no carregamento do grafo, antes do teste de dependência. M5 falha no teste estrutural ao acrescentar uma segunda operação, mesmo sendo um `RunPython.noop`. `app/ponto/tests/test_procedencia_batida.py:95` · `app/ponto/tests/test_procedencia_batida.py:100` · `x_red.txt:7` · `x_red.txt:23` · `x_red.txt:26` · `x_red.txt:28` |
| **Selfie** | A main passa, como deve passar uma prova de preservação. M4 falha ao tornar a selfie S84 exigível aos 91 minutos. Já havia cobertura da dispensa para PWA. `app/ponto/tests/test_procedencia_batida.py:107` · `app/ponto/tests/test_selfie_ausente_juiz.py:45` · `x_red.txt:3` · `x_red.txt:24` |
| **Mutante c2 de `lookup_choices`** | O recorte comprova a candidata e o RED do filtro por falta da opção em M1. A execução Django do mutante que restaura `lookup_choices` fica [nao verificado]. `app/ponto/tests/test_procedencia_batida.py:55` · `app/ponto/tests/test_procedencia_batida.py:61` · `x_red.txt:2` · `x_red.txt:14` |

### 7. Efeito sobre batidas existentes

Pela leitura do código, **nenhuma mudança de cálculo, dinheiro, selfie, vigia, veredito de célula ou competência exportada** decorre da nova choice. A chave persistida é a mesma, a seleção de batidas apuráveis lê retratação e janela, e a competência entregue lê a exportação vigente. O efeito sobre registros existentes é de validação e apresentação, inclusive no texto de PDFs gerados depois da mudança. A comparação de valores na frota, a divisão das S84 com e sem pergunta e a suíte inteira ficam [nao verificado]. `app/ponto/models.py:49` · `app/ponto/turnos.py:3023` · `app/ponto/services/fechamento.py:252` · `app/ponto/registro_batida.py:116` · `app/ponto/management/commands/vigia_plantio_overnight.py:73` · `app/ponto/services/veredito_celula.py:420` · `app/folha/export.py:668` · `app/relatorios/pdf_espelho.py:650`

## 13/12 15:43 · sessao 22302424f64d · SELOS-DE-HOST-VERMELHOS-NO-MAIN · construtor · origem=Code

RESUMO: verde | proximo: suite e certificação pelo Code, seguida da verificação pelo opus | onde: bin/tests/test_leis_indice.sh:115

O selo local passou com os **350 IDs cobertos**. O índice ganhou **130 entradas ATO e 8 vínculos com leis existentes**, preservando os títulos e todas as linhas anteriores. A base e a cópia final têm zero IDs em comum entre os dois blocos. O selo agora compara IDs literais, valida os destinos na tabela de leis e preserva `item N`, `(i)/(ii)` e intervalos. As outras três checagens ficaram idênticas à base. `app/docs/LEIS.md:212`, `app/docs/LEIS.md:402`, `app/docs/LEIS.md:528`, `app/docs/LEIS.md:537`, `bin/tests/test_leis_indice.sh:36`, `bin/tests/test_leis_indice.sh:88`, `bin/tests/test_leis_indice.sh:115`

Dos 11 pares do anexo, três foram para ATO após o cotejo:

- `LU-17` escolhe o nome da nascente como motivo. A L-007 exige o registro do motivo. `app/docs/CORTES.json:1652`, `app/docs/LEIS.md:65`, `app/docs/LEIS.md:436`
- `DST-L2-1800` fixa a consulta do cartório ao juiz `dia_sem_trabalho`. A L-061 rege a leitura da célula ou ata pelos consumidores. `app/docs/CORTES.json:1991`, `app/docs/LEIS.md:97`, `app/docs/LEIS.md:480`
- `CORTE-CADERNO-1330-3-DONO-DO-DIA` fixa o próprio dia e seus insumos como unidade de classificação. A L-099 atribui o destino por categoria. `app/docs/CORTES.json:2198`, `app/docs/LEIS.md:124`, `app/docs/LEIS.md:489`

**RED observado.** Na base `2a8c89fd6d965c71a9e1fc208569e89eb9015e85`, o selo retornou `rc 1`, `RED (1)`, com 138 IDs ausentes. Com o índice completo e o leitor antigo, ainda retornou `rc 1` por 13 IDs rejeitados pela regex. Com a cura, retornou `rc 0` antes e depois dos mutantes. `bin/tests/test_leis_indice.sh:25`, `bin/tests/test_leis_indice.sh:36`, `bin/tests/test_leis_indice.sh:75`, `bin/tests/test_leis_indice.sh:115`

| Mutante | Motivo do `RED (1)`, `rc 1` |
|---|---|
| `bin/mutantes_m1_leis/01.patch:4` | Apaga `O168-JUIZ-CSF`. O selo acusa o ID simples ausente. |
| `bin/mutantes_m1_leis/02.patch:4` | Apaga `RESPOSTAS-COERENCIA-1.1`. O selo acusa o ID com ponto, por inteiro. |
| `bin/mutantes_m1_leis/03.patch:4` | Apaga `MODO-COMUM-PASSADO-SEM-TURNO (…)`. O selo acusa o ID inteiro, incluindo espaços, parênteses, vírgula e minúsculas. |
| `bin/mutantes_m1_leis/04.patch:4` | Troca o destino por `L-999`. O selo acusa lei fora da tabela. |
| `bin/mutantes_m1_leis/05.patch:4` | Deixa `LU-10` só em prosa. O selo acusa declaração ausente. |
| `bin/mutantes_m1_leis/06.patch:4` | O leitor imprime `OK` e depois lança erro. A saída do Python com erro deixa o selo vermelho. |
| `bin/mutantes_m1_leis/07.patch:4` | O leitor encerra com sucesso e captura vazia. O selo acusa falha do leitor. |
| `bin/mutantes_m1_leis/08.patch:4` | Declara `E3-V10-QUAL-MAIN` também em ATO. O selo acusa presença nos dois blocos. |
| `bin/mutantes_m1_leis/09.patch:4` | Retira a seta para `L-129`. O selo acusa mapeamento ausente. |
| `bin/mutantes_m1_leis/10.patch:4` | Aponta para `L-999` e põe uma linha com esse número fora da tabela de leis. O selo acusa lei fora da tabela. |

Suite do Code, verificação do opus, execução no main e produção [nao verificado]. [nao verificado]

## 13/12 15:41 · sessao f51d64042b25 · TELA-DIZ-TIPO-DO-TOQUE · construtor · origem=Code

RESUMO: achado | proximo: rodar o RED e os quatro mutantes no Chromium nas duas cascas | onde: app/ponto/tests/test_tela_diz_o_que_o_servidor_disse.py:164

- **D1.** `ignorada_intervalo` mostra “Este toque não foi registrado. ” seguido de `d.mensagem` intacta. O `status` seleciona o ramo e `textContent` renderiza o rótulo. O teste usa a mesma mensagem nos dois avisos e verifica que a tag `<em>` permanece literal. [Ramo do conflito](/home/ronald/wt-codex-tela-diz-tipo-do-toque-140900/app/templates/ponto/bater_ponto_v2.html:175) · [Renderização](/home/ronald/wt-codex-tela-diz-tipo-do-toque-140900/app/templates/ponto/bater_ponto_v2.html:157) · [Asserções](/home/ronald/wt-codex-tela-diz-tipo-do-toque-140900/app/ponto/tests/test_tela_diz_o_que_o_servidor_disse.py:153) [nao verificado]
- **D2.** `ja_registrada` exibe somente `d.mensagem`. O diff se limita ao ramo dos avisos e à cobertura de teste. `ok`, confirmação indeterminada, erro HTTP, offline e os dois escritores da API permanecem como na base. [Tratamento 2xx](/home/ronald/wt-codex-tela-diz-tipo-do-toque-140900/app/templates/ponto/bater_ponto_v2.html:169) · [HTTP e offline](/home/ronald/wt-codex-tela-diz-tipo-do-toque-140900/app/templates/ponto/bater_ponto_v2.html:371) · [API core](/home/ronald/wt-codex-tela-diz-tipo-do-toque-140900/app/api/views_core.py:669) · [API](/home/ronald/wt-codex-tela-diz-tipo-do-toque-140900/app/api/views.py:680) [nao verificado]
- **D3.** A cobertura nas duas cascas volta a exigir verde `#16a34a` para `ok` com tipo `E` e confirmação indeterminada para `ok`, `ja_registrada` e `ignorada_intervalo` sem mensagem. [Cor](/home/ronald/wt-codex-tela-diz-tipo-do-toque-140900/app/ponto/tests/test_tela_diz_o_que_o_servidor_disse.py:141) · [Ausência de mensagem](/home/ronald/wt-codex-tela-diz-tipo-do-toque-140900/app/ponto/tests/test_tela_diz_o_que_o_servidor_disse.py:157) [nao verificado]
- **D4.** Executei o JavaScript da batida com DOM e POST simulados, reaproveitando as asserções do teste. Na base, só `ignorada_intervalo` falhou, pela ausência da frase de recusa. Na entrega, as três funções de teste passaram na sondagem isolada. [RED](/home/ronald/wt-codex-tela-diz-tipo-do-toque-140900/app/ponto/tests/test_tela_diz_o_que_o_servidor_disse.py:170) [nao verificado]

### Mutantes

Cada patch passou em `git apply --check` sobre a entrega. As falhas abaixo foram observadas na sondagem isolada. [Asserções de cor](/home/ronald/wt-codex-tela-diz-tipo-do-toque-140900/app/ponto/tests/test_tela_diz_o_que_o_servidor_disse.py:146) · [Asserções de aviso e texto](/home/ronald/wt-codex-tela-diz-tipo-do-toque-140900/app/ponto/tests/test_tela_diz_o_que_o_servidor_disse.py:168) [nao verificado]

**M1.** Retira a frase de recusa. Falha em `ignorada_intervalo` pelo texto incompleto. [Teste](/home/ronald/wt-codex-tela-diz-tipo-do-toque-140900/app/ponto/tests/test_tela_diz_o_que_o_servidor_disse.py:170) [nao verificado]

```diff
diff --git a/templates/ponto/bater_ponto_v2.html b/templates/ponto/bater_ponto_v2.html
--- a/templates/ponto/bater_ponto_v2.html
+++ b/templates/ponto/bater_ponto_v2.html
@@ -174,5 +174,5 @@
       if(d.status==='ja_registrada'){ v2Aviso(d.mensagem); return; }
       if(d.status==='ignorada_intervalo'){
-        v2Aviso('Este toque não foi registrado. ' + d.mensagem);
+        v2Aviso(d.mensagem);
         return;
       }
```

**M2.** Acrescenta a recusa a `ja_registrada`. Falha pelo texto excedente. [Teste](/home/ronald/wt-codex-tela-diz-tipo-do-toque-140900/app/ponto/tests/test_tela_diz_o_que_o_servidor_disse.py:170) [nao verificado]

```diff
diff --git a/templates/ponto/bater_ponto_v2.html b/templates/ponto/bater_ponto_v2.html
--- a/templates/ponto/bater_ponto_v2.html
+++ b/templates/ponto/bater_ponto_v2.html
@@ -172,5 +172,5 @@
     if(d && typeof d.mensagem==='string'){
       if(d.status==='ok'){ v2Sucesso(d.tipo, d.mensagem); return; }
-      if(d.status==='ja_registrada'){ v2Aviso(d.mensagem); return; }
+      if(d.status==='ja_registrada'){ v2Aviso('Este toque não foi registrado. ' + d.mensagem); return; }
       if(d.status==='ignorada_intervalo'){
         v2Aviso('Este toque não foi registrado. ' + d.mensagem);
```

**M3.** Força laranja para `E`. Falha com `#FF6B00` onde o teste espera `#16a34a`. [Teste](/home/ronald/wt-codex-tela-diz-tipo-do-toque-140900/app/ponto/tests/test_tela_diz_o_que_o_servidor_disse.py:146) [nao verificado]

```diff
diff --git a/templates/ponto/bater_ponto_v2.html b/templates/ponto/bater_ponto_v2.html
--- a/templates/ponto/bater_ponto_v2.html
+++ b/templates/ponto/bater_ponto_v2.html
@@ -161,5 +161,5 @@
   }
   function v2Sucesso(tipo, texto){
-    var verde=(tipo==='E'); [nao verificado]
+    var verde=false; [nao verificado]
     v2TelaCheia('<div style="width:84px;height:84px;border-radius:50%;display:flex;align-items:center;justify-content:center;margin-bottom:16px;background:'+(verde?'#dcfce7':'#fff3e0')+';"><svg width="44" height="44" viewBox="0 0 24 24" fill="none" stroke="'+(verde?'#16a34a':'#FF6B00')+'" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"><path d="M5 13l4 4L19 7"/></svg></div>', texto); [nao verificado]
   }
```

**M4.** Mostra sucesso nos três status conhecidos quando falta `mensagem`. Os três casos falham na asserção do ícone de aviso. [Teste](/home/ronald/wt-codex-tela-diz-tipo-do-toque-140900/app/ponto/tests/test_tela_diz_o_que_o_servidor_disse.py:168) [nao verificado]

```diff
diff --git a/templates/ponto/bater_ponto_v2.html b/templates/ponto/bater_ponto_v2.html
--- a/templates/ponto/bater_ponto_v2.html
+++ b/templates/ponto/bater_ponto_v2.html
@@ -170,4 +170,8 @@
     var d;
     try{ d=await r.json(); }catch(_){}
+    if(d && d.mensagem===undefined && (d.status==='ok' || d.status==='ja_registrada' || d.status==='ignorada_intervalo')){
+      v2Sucesso(d.tipo, '');
+      return;
+    }
     if(d && typeof d.mensagem==='string'){
       if(d.status==='ok'){ v2Sucesso(d.tipo, d.mensagem); return; }
```

### Dúvidas

O smoke parou na importação de `django.test`. O RED em `base.html` e `base_app.html`, os quatro mutantes nessas cascas, a suíte completa e a leitura do novo aviso em produção seguem **[nao verificado]**. [Importação](/home/ronald/wt-codex-tela-diz-tipo-do-toque-140900/app/ponto/tests/test_tela_diz_o_que_o_servidor_disse.py:12) · [Cascas](/home/ronald/wt-codex-tela-diz-tipo-do-toque-140900/app/ponto/tests/test_camera_alternativa_previa.py:38) [nao verificado]

## 13/12 15:40 · sessao c801405e5855 · LIMPEZA-3-DISCO-1212-1318 · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: redesenhar a baixa em codex_ws e pedir corte se for para aceitar PIDs opacos | onde: x_texto_corrigido.txt:8

1. **Redesenhar a baixa.** A PARADA 3(c) dispara pelo mesmo `onde` e pelo placar 1 → 1. O recorte para cópias íntegras e listadas já foi feito. A sonda achou 107 candidatas pelos sinais legíveis e 89 PIDs opacos. `remove > 0` com a guarda completa segue [nao verificado]. `CLAUDE.md:212–226`, `app/docs/CORTES.md:636`, `x_conferencia_5.md:1`, `x_conferencia_6.md:1`, `x_texto_corrigido.txt:6`, `x_medida_guardas.txt:12–16`

2. **nao existe** na cópia e no dado fornecido. A unidade roda como usuário, o `pwdx` já usado omite PIDs ilegíveis e `docker top` cobre PIDs de contêiner. O `cwd` do `bash` e do `login` de root do host ficou ilegível. `bin/hasner-relato.service:7–15`, `bin/relato.sh:48`, `bin/rc_sem_colher.py:478–484`, `bin/deploy.sh:334`, `x_medida_guardas.txt:12–16`

3. **A lacuna é herdada.** O produtor já ignora leituras inconclusivas. Pela leitura permissiva de “as demais guardas ficam”, a fatia pode manter essa conduta e contar os opacos. Pela leitura literal da proibição de tocar cópia em uso, a contagem só registra a dúvida. Recriar a cópia pelo Git atende uma chamada futura e deixa o `cwd` antigo no inode anterior. A L-004 manda aplicar a condição literal, e o BACKLOG registra uma cópia preservada por processo ilegível. Baixar sob essa dúvida exige corte explícito do Ronald. `bin/retencao_disco.py:103–131`, `bin/retencao_disco.py:293–325`, `x_aval_literal.txt:1`, `x_conferencia_6.md:3`, `bin/codex_pergunta.sh:860–870`, `app/docs/LEIS.md:62`, `app/docs/BACKLOG.md:3338`

4. **(g)** Preservar as guardas. No seco e antes de apagar, inclusive sob o nome temporário, vetar a cópia se `argv`, `cwd`, `fd` ou `maps` indicar uso, ou se algum PID vivo opaco ficar sem prova de exclusão. `x_aval_literal.txt:1`, `x_conferencia_6.md:5–7`, `bin/retencao_disco.py:307–324`

**Pergunta ao Ronald.** Você mantém o veto por cópia ou autoriza uma exceção explícita para os PIDs opacos? `CLAUDE.md:219–221`, `x_aval_literal.txt:1`

- **A. Manter o veto e redesenhar a prova.** Adia a liberação dos 8,43 GiB candidatos até haver prova por cópia. `x_medida_guardas.txt:15`, `x_conferencia_6.md:5`
- **B. Autorizar a baixa com os opacos contados na trilha.** Pode liberar até 8,43 GiB da amostra, aceitando o risco de quebrar aberturas relativas de um processo vivo. `x_medida_guardas.txt:15`, `x_conferencia_6.md:3`, `x_texto_corrigido.txt:8`

## 13/12 15:37 · sessao 068dfbb30bc5 · DP-LOTE-SEM-TRAVA · verificador · origem=Code

RESUMO: bloqueia 1 | proximo: serializar a escrita da API e selar a corrida no PostgreSQL | onde: app/api/views.py:1957

### BLOQUEIO

**A obra abre um ciclo Chamado ↔ Justificativa com o POST da API.** O lote agora trava o Chamado vivo com `FOR UPDATE` antes de travar a Justificativa. A API pode atualizar essa mesma Justificativa, preencher `chamado_origem` antes nulo e ficar esperando o `KEY SHARE` da FK no Chamado. O lote fica esperando a linha que a API já atualizou. No cron, a mesma inversão pode ocorrer com a chave única da pendente durante o `INSERT`. O escritor da API é herdado. A obra criou esses pares de concorrência no lote e no cron. O efeito do ciclo é abortar uma operação. Ocorrência em produção, dinheiro errado, mudança em exportada e corrupção silenciosa por esse ciclo [nao verificado]. `app/api/urls.py:84` · `app/api/views.py:1949–1966` · `app/ponto/models.py:176–195` · `app/ponto/views.py:1981` · `app/ponto/services/justificativa.py:131–150,338–345` · `app/chamados/models.py:3223–3225` · `app/ponto/management/commands/processar_alertas_turno.py:397–409`

### Os três bloqueios do laudo

1. **Retorno × falta comum, fechado.** O lançador pega Empresa e Colaborador antes de consultar ou inserir a falta. O retorno já tem o Colaborador e reaproveita a trava. Quem chega depois relê o fato. Justificativa e faltas seguem no mesmo `atomic`. O recorte informa 121 testes verdes e mutantes da trava e da divisão do retorno vermelhos. Sobram os caminhos herdados de férias e do cron com vários colaboradores. Férias usam outro tipo na chave. `app/ponto/services/ausencia.py:75–85,437–448,477–487` · `app/ponto/models.py:839–845` · `app/ponto/services/regularizacao.py:89–126` · `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:961–988,991–1019` · `app/ponto/management/commands/marcar_abandono_provisorio.py:22,76` · `x_red.txt:2,31,35`
2. **Fronteira do cron, fechada.** Anúncio e apontamento começam após o commit da criação. O teste mede `(True, 1)` na entrada e o recorte registra vermelho para o mutante que só antecipa o apontamento. Se o apontamento falha, ficam a Justificativa e sua origem. Se falha após gravar o ponteiro, ele também fica. Sobram a guarda do ponteiro lida antes da trava e o `pos_20` que impede nova tentativa. Falha no `stdout` ainda impede apontar. `app/ponto/management/commands/processar_alertas_turno.py:315–323,397–429` · `app/chamados/services/vinculos.py:81–90` · `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:1182,1236–1241` · `x_red.txt:32,34`
3. **Perda dos dias anteriores, fechada para Ausência e Justificativa sob `atomic`.** A preparação tem savepoint próprio e cada dia tem o seu. O recorte registra vermelho para voltar ao savepoint único e para continuar após erro. Sobra a exposição herdada da Batida sob transação externa. A leitura do colaborador da Batida agora também é capturada pelo sinal. `app/ponto/signals.py:104–119,172–209` · `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:617–659` · `x_red.txt:3,30,33`

### Sinal

- **Com isolamento**, erro Python ou SQL ao ler o colaborador ou calcular os dias deixa zero dias julgados. Erro no primeiro dia deixa zero lavras anteriores. No segundo, preserva a primeira. No último, preserva todas as anteriores. O trecho que falhou volta, os dias seguintes ficam sem tentativa e o fato que disparou o sinal pode confirmar. O sinal retorna normalmente e registra um `ERROR` com `operacao=julgar_celula`, ID do fato, causa e traceback. `app/ponto/signals.py:104–119,184–209` · `app/core/observ.py:73–91` · `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:617–643`
- **Lavra adiada.** Os callbacks de dias anteriores sobrevivem até o commit externo. O rollback do savepoint do dia descarta o callback registrado nele. Há uma distinção dentro do cartório. Ele pode desfazer a tentativa interna e **depois** agendar um novo julgamento para o mesmo dia. Se o savepoint do dia confirmar, esse callback roda após o commit. Falha no callback ocorre fora do sinal e passa pelo `robust=True`. `app/ponto/signals.py:113–119` · `app/ponto/services/cartorio.py:2428–2435,2495–2499` · `app/chamados/services/trava_do_colaborador.py:20` · `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:629–636`
- **Em autocommit**, a exceção ainda para o laço e é registrada. O fato salvo e as lavras já confirmadas ficam. O dia que falhou só desfaz o trecho coberto pelo próprio `atomic` do cartório. **Batida sob transação externa** segue sem savepoint do sinal. Erro Python capturado pode deixar escrita parcial do dia. SQL que escape do isolamento interno pode comprometer a transação externa. A resposta final de cada chamador nesse caso [nao verificado]. `app/ponto/signals.py:104–119,172–181` · `app/ponto/services/cartorio.py:2426,2480–2499` · `app/core/observ.py:128–137`

### Ordem, leitores e custo

- **Ordem.** Lote, avulsa e rejeições acessórias de web/sync fazem Colaborador → Disputa → Chamado → Justificativa. O fecho DST conserva a ordem do chamador. Cron, saída informada e retorno passam a tomar o mesmo prefixo. O retorno segue para Ausência e lavra da Célula, com possível lavra da Justificativa antes das faltas. O cartório direto toma Empresa → Colaborador. Com Colaborador já preso, evita pedir Empresa e adia a lavra quando precisa dela. Aprovação e materialização de Justificativa já travam os donos primeiro. Lançamento e edição ordinários de Ausência tomam os donos antes da linha, e a edição ordinária de Célula toma Colaborador antes da Célula. O ciclo demonstrado acima passa pela FK da API. Censo exaustivo das demais combinações [nao verificado]. `app/ponto/services/justificativa.py:150,161–165,310–312,338–345,505–507` · `app/ponto/services/entrada_sincronizada.py:42–55` · `app/ponto/services/triagem_batida.py:264–276,604–618` · `app/ponto/services/regularizacao.py:89–138` · `app/ponto/services/ausencia.py:75–100,442` · `app/ponto/portas/celula.py:701–712` · `app/ponto/services/cartorio.py:1055–1091,2440–2447`
- **Leitores do retorno.** Na mesma transação, `ch.analisar()` acorda o cartório pelo sinal do Chamado. A leitura já enxerga a Justificativa pendente e as faltas escritas. Se a lavra foi adiada, a Célula ainda tem a ata anterior. O cálculo dos minutos da falta lê a escala e o DNA. O consumidor de Ausência roda após o commit, depois do callback de lavra daquele save. Outra conexão pode ver os fatos novos com a ata antiga entre o commit e o callback. O TXT lê o veredito persistido para decidir retenção, logo essa janela alcança uma porta de produção. Resultado diferente no TXT, valor errado ou alteração efetiva de exportada [nao verificado]. `app/ponto/services/regularizacao.py:93–142` · `app/chamados/models.py:313,867–874` · `app/chamados/signals.py:222–230` · `app/ponto/models.py:890–900` · `app/escala/utils.py:2419–2430` · `app/ponto/signals.py:288–316` · `app/folha/export.py:1093–1098,1403,1437–1454`
- **Consultas.** O isolamento acrescenta `2 + 2N` comandos de controle para `N` dias bem-sucedidos contra zero na base do diff, e `2N` a mais que a c5. Falha na preparação custa 3. Falha no dia `k` custa `2k + 3`. São zero consultas de dados novas pelo isolamento. O topo de cron, retorno e saída informada acrescenta três `SELECT` de trava por entrada. No lote DP, são cinco leituras na seleção de um item pendente contra uma na base. O sinal de Batida acrescenta zero savepoints. A rejeição acessória web/sync ficou mais cara quando há Justificativa vinculada. Contagem líquida do cartório, callbacks e tetos medidos neste hash [nao verificado]. `app/ponto/signals.py:104–119,172–181` · `app/chamados/models.py:3201–3225` · `app/ponto/services/justificativa.py:131–150,338–345` · `app/ponto/views.py:1975–1987` · `app/ponto/tests/test_selo_chokepoint_escrita.py:343–354,462–489`

### FILA

O `save()` integral da API já podia sobrescrever uma decisão concorrente em silêncio. O admin editável e a reabertura de uma Justificativa terminal sem saída também são herdados e têm portas de produção. O efeito em dinheiro ou exportada desses casos [nao verificado]. A identidade Git da cópia e a reprodução independente dos REDs [nao verificado]. `app/api/views.py:1949–1957` · `app/ponto/admin.py:18–22` · `app/config/urls.py:24` · `app/ponto/services/regularizacao.py:104–108` · `x_red.txt:1–4`

## 13/12 15:37 · sessao feea1f9ef28e · ACORDA-NA-PORTA-USO · construtor · origem=Code

RESUMO: verde | proximo: Code certificar os selos e integrar a porta v2 | onde: bin/tests/test_acorda_cadeia_v2.sh:318

- **D1.** `--confere`, a ACORDA e o juiz da colheita usam o mesmo validador. Ele confere a fase e a capacidade de todos os elos, inclusive a cabeça. Cada `lanca.sh` declara uma chamada literal. A ACORDA executa os argumentos validados e publica o recibo. `bin/acorda.py:125`, `bin/acorda.py:166`, `bin/acorda.py:478`, `bin/acorda.py:526`
- **D2.** O avanço exige recibo zero e `LANCADO` do par exato. Um recibo posterior não encobre o primeiro vermelho nem a primeira lacuna. `bin/acorda.py:303`, `bin/rc_sem_colher.py:275`
- **D3.** O verificador devolve à sessão com o resultado da primeira linha do laudo, inclusive verde. Laudo ausente, inválido ou anterior ao lançamento tem motivo próprio. `bin/acorda.py:274`, `bin/acorda.py:336`
- **D4.** O juiz existente barra mão única e `NAO SEI` antes de lançar qualquer verificador. `bin/acorda.py:293`, `bin/acorda.py:320`
- **D5.** A colheita comum preserva conteúdo, inode e mtime do plano armado. A troca exige `--transicao <SHA-256 do PROXIMO lido>` sob `lanca.lock`. Use `ausente` quando ainda não houver publicação. `bin/colher_rc.py:114`, `bin/colher_rc.py:132`, `bin/colher_rc.py:176`, `bin/tests/test_colher_rc.sh:419`
- **D6.** O rc 75 devolve sem avanço e distingue `LIMITE`, `SEM_VAGA` e vez da suite quando há evidência. O teto continua em 180 s desde a publicação. `bin/acorda.py:244`, `bin/rc_sem_colher.py:160`, `bin/rc_sem_colher.py:368`
- **D7.** Os dois selos passaram localmente. Os casos da outra mão afetados são `caso_1` a `caso_15`, `caso_18` a `caso_21`, `caso_23` e `caso_24` da ACORDA, o grupo `c_enc_*` que usa `_enc_cena` com encadeamento, e `caso_espera_pendente` e `caso_espera_pendente_vence` do juiz. Execução desses selos, integração com a porta, rota real, B3 e aceite de produção [nao verificado]. `bin/tests/test_acorda_cadeia_v2.sh:318`, `bin/tests/test_colher_rc.sh:687`, `bin/tests/test_acorda.sh:179`, `bin/tests/test_acorda.sh:683`, `bin/tests/test_acorda.sh:815`, `bin/tests/test_codex_pergunta.sh:1170`, `bin/tests/test_rc_sem_colher.sh:1059`, `bin/tests/test_rc_sem_colher.sh:1079`
- **D8.** Na execução local, os REDs falharam na base e com seus mutantes, e passaram na versão entregue. O mutante adicional de D6 tratou 75 como rc genérico e perdeu o motivo. `bin/tests/test_acorda_cadeia_v2.sh:125`, `bin/tests/test_acorda_cadeia_v2.sh:169`, `bin/tests/test_acorda_cadeia_v2.sh:217`, `bin/tests/test_acorda_cadeia_v2.sh:242`, `bin/tests/test_acorda_cadeia_v2.sh:262`, `bin/tests/test_colher_rc.sh:419`

Cada trecho abaixo é um mutante independente, na ordem D1, D4, D2, D3 e D5.

```diff
--- a/bin/acorda.py
+++ b/bin/acorda.py
@@ -150,2 +150 @@
-    if (comando.parent not in (raiz / 'bin', _BIN) or not _arquivo(comando)
-            or tipo not in _COMANDOS.get(comando.name, ())):
+    if comando.parent not in (raiz / 'bin', _BIN) or not _arquivo(comando):
@@ -320,2 +319,0 @@
-            if tipo == 'verificador' and (motivo := _mao(raiz, sha)):
-                return Estado(None, consumidos, (rc, motivo))
@@ -334,2 +333,0 @@
-        if not _zero(texto):
-            return Estado(None, consumidos, (rc, _motivo_rc(rc, texto, tipo)))
@@ -336,2 +335,0 @@
-        if tipo == 'verificador':
-            return Estado(None, consumidos, (rc, _motivo_laudo(comandos[passo].laudo, lancado)))
--- a/bin/colher_rc.py
+++ b/bin/colher_rc.py
@@ -136 +135,0 @@
-            publica_plano = False
```

_3015 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
