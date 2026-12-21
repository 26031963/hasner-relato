# CODEX-ESTADO

> Ultima resposta processada: **21/12/2026 01:08** · publicado em **21/12/2026 01:08** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 21/12 01:08 · sessao 31acb23f2626 · - · - · origem=Ronald (tmux)

Os cinco sítios de `fechamento.py` pertencem ao papel **JUÍZO PARALELO**, conforme `app/ponto/tests/test_contract_no_batida_date.py:337-345`.

| Forma AST | Sítios | n |
|---|---|---:|
| `data_local(...)` | `app/ponto/services/fechamento.py:253` — `apurar_por_fatia` | 1 |
| `localtime(...).date()` | `:1031`, `:1077` — `recalcular_fechamento_mes`; `:1946` — `_so_a_data` | 3 |
| `.date()` direta | `:1946` — `_so_a_data`, ramo naive | 1 |

D7 é `dia_posicional_completo`, em `app/ponto/propositor.py:364`, identificado por `app/docs/RELATO.md:852`. Continua contado, parado na bateria v3 pelo anexo x1.

**Primeira classe proposta** — chamada `data_local` aliased, com um sítio J. A forma está separadamente registrada em `app/ponto/tests/test_contract_no_batida_date.py:338-339`.

O RED deve reproduzir os vínculos sobrepostos A/B/A, com A responsável por D e D+2, B por D+1. Plantão D 23:50–07:50, batidas D+1 00:02–07:50, pertencentes a D. O filtro civil atual elimina ambas da fatia A, que abrange D–D+2, e o ramo especial da virada exige quatro marcas. (`app/ponto/services/fechamento.py:280-310,327-358,394-396`, `app/ponto/tests/test_instrumentos_dia_do_turno.py:114-123`).

RED proposto junto de `app/ponto/tests/test_composicao_de_fatias_e_total.py:291-334`. Exigir as duas PKs na fatia A e 468 minutos atribuídos uma única vez a D. Execução [nao verificado].

Decisões:

- Consultar o mapa existente por PK, compartilhando o julgamento da carga. (`app/ponto/turnos.py:3027-3054,3105-3114,3380-3383`).
- Preservar projeção física P, pad, ordem cronológica e ata. (`app/ponto/services/fechamento.py:254-261,384-417`).
- Preservar composição de períodos e mapa, provando ausência de dupla apropriação. (`app/ponto/services/fechamento.py:423-440`, `app/ponto/motor_calculo_v2.py:2709-2716`).
- Baixar o J de `apurar_por_fatia`, renumerar o P restante de ocorrência 2 para 1. (`app/ponto/tests/test_contract_no_batida_date.py:120-127,338-339`).
- B1 permanece com uma ocorrência em `apurar_por_fatia`, permitindo permanecerem 47 funções na catraca secundária. (`app/core/tests/test_medida_turno_do_par.py:236,294`).

Mutantes propostos: retorno ao filtro civil, uso do dia atribuído para o recorte físico da carga e apropriação duplicada do par nas duas fatias. Controles em `app/ponto/tests/test_composicao_de_fatias_e_total.py:291-334`, `app/ponto/tests/test_ramo2_heranca_vao.py:424-452`.

Caso de origem registrado col673: par indevido de três minutos após pergunta da saída, conforme `app/docs/BACKLOG.md:1930` e `app/docs/RELATO.md:14668`. Nova medição de produção [nao verificado].

## 21/12 01:08 · sessao aa50edd77ace · COMPETENCIA-PAGA-UM-JUIZ · leitura · origem=Code

RESUMO: confere | proximo: registrar x_1(1) e abrir construtor da fatia unica sobre main | onde: m9/app/folha/management/commands/carregar_competencias_pagas.py:61-97

`m9/` designa `/home/ronald/wt-codex-competencia-paga-um-juiz-195854`, com HEAD `f309e69d1`, conforme `app/docs/RELATO.md:812`.

## 1. Impedimento 3 — fechado pelo desenho

**A resposta (b) elimina o ciclo identificado.**

- A marcação e o desfazimento adquirem a Empresa da marca e prosseguem somente com a escrita da marca e sua trilha. `m9/app/folha/services/competencia_paga.py:101-144`; `m9/app/core/observ.py:94-154`.
- `travar_entrega` adquire uma Empresa por PK e mantém a trava até o commit. `m9/app/folha/export.py:599-628`.
- O cron percorre colaboradores por ID, dentro de um atomic abrangendo a frota. Havendo cobrança viva, a regeneração adquire Empresa e depois Colaborador. `app/ponto/management/commands/gerar_celulas.py:316-325,345-352`; `app/ponto/portas/celula.py:268-279`.

O contraexemplo da carga global é:

```text
Carga: adquire E1 → espera E2
Cron:  adquire E2 → espera E1
```

A carga atual permite essa ordem. `m9/app/folha/management/commands/carregar_competencias_pagas.py:85-97`.

Com x_1, a carga termina a marcação de E1 e libera sua trava antes de pedir E2. Mesmo que o cron detenha E2 e espere E1, a carga consegue concluir E1. A mesma prova vale para o desfazimento. A condição indispensável é retirar o atomic global do `handle` e realizar a consulta, escrita e trilha de cada Empresa dentro de seu próprio atomic. `m9/app/folha/management/commands/carregar_competencias_pagas.py:61-62,85-128`.

A ausência de ciclo está demonstrada para as aquisições explícitas desse desenho. Censo global de locks implícitos [nao verificado].

## 2. Rerun e manifesto

**A chave existente basta para a idempotência.**

- Já existe unicidade de `(empresa, mes, ano)` condicionada a `ativo=True`. `m9/app/folha/models.py:77-100`.
- `_planejar` exclui marcas ativas e `marcar` relê sob a trava, devolvendo a existente sem repetir trilha. `m9/app/folha/management/commands/carregar_competencias_pagas.py:23-36`; `m9/app/folha/services/competencia_paga.py:108-121`.
- Planejando dentro do atomic de cada Empresa, o rerun completa as competências faltantes e preserva o `carga_id` das marcas anteriores. `m9/app/folha/services/competencia_paga.py:109-121`.

**Falta um ajuste mínimo no significado do manifesto.** Hoje ele grava previamente as triplas planejadas. Após falha parcial, pode conter triplas que ficaram sem commit. `m9/app/folha/management/commands/carregar_competencias_pagas.py:39-49,93-97`.

Pela MENOS-E-MAIS, bastam os elementos existentes:

- Um `carga_id` por rodada e manifesto prévio cobrindo as triplas autorizadas.
- Planejamento definitivo de cada Empresa sob sua trava.
- Apuração das triplas efetivamente marcadas pelo `carga_id` persistido, incluindo as posteriormente inativadas. Atualizar o manifesto ao terminar ou diante de falha tratada.
- Reversão pela interseção de `carga_id`, tripla do manifesto e marca ainda ativa, como já existe.

`m9/app/folha/models.py:90-100`; `m9/app/folha/management/commands/carregar_competencias_pagas.py:104-128`; `CLAUDE.md:175-180`.

A recuperação após interrupção abrupta deve conferir o manifesto com as marcas persistidas daquele UUID. Sincronia do arquivo com o banco em todos os pontos de interrupção [nao verificado].

## 3. Os REDs por Empresa

Cabem os dois, com a nova unidade transacional.

| RED existente na m9 | Nova cobrança |
|---|---|
| `app/folha/tests/test_competencia_ja_paga.py:425-457` | Cada Empresa é travada antes da consulta de suas marcas, inclusive quando todas já estão inativas. Libera a trava antes da próxima Empresa. |
| `app/folha/tests/test_competencia_ja_paga.py:459-491` | E1 conclui integralmente. Falha na segunda trilha de E2 desfaz toda E2. Rerun completa E2 e as seguintes, preservando marcas e trilhas de E1. Repetir simetricamente no desfazimento, usando o manifesto original. |

O RED de fronteira deve usar `TransactionTestCase` para demonstrar commits reais e matar o mutante do atomic global. A classe atual usa `TestCase`. `m9/app/folha/tests/test_competencia_ja_paga.py:30,495`; `m9/app/folha/export.py:599-628`.

Também precisam mudar os asserts de ordem global em `:329-353,376-382`, preservando os casos de marca anterior, substituta, marca fora do manifesto, setembro intacto e reversão idempotente em `:384-424` do mesmo arquivo.

Execução dos REDs e mutantes [nao verificado].

## 4. Lei viva e LU2-06

**Confere quanto à lei viva.**

- **Escritor único:** admin e carga continuam delegando a `marcar` e `desfazer`, com motivo, ator e trilha. Preservar o selo de escritor único. `app/docs/LEIS.md:65`; `m9/app/folha/admin.py:48-56`; `m9/app/core/portas.py:78,512`.
- **Juiz único:** K10 já está autorizado. Preservar K6, K9 e a distinção entre marca externa e exportação. `app/docs/BACKLOG.md:2552`; `app/docs/RELATO.md:1692`.
- **PROIBIDO:** as aquisições novas fora das portas da marca seguem para ORDEM-CADASTRO-CELULA, que espera este pouso. As travas existentes do vivo continuam, inclusive no cron, exportação e abandono. `app/docs/BACKLOG.md:2217`; `app/ponto/portas/celula.py:278`; `app/folha/views.py:157`; `app/ponto/management/commands/marcar_abandono_provisorio.py:77`.
- **LU2-06:** a carga histórica permanece limitada a 08/2026. A competência 10 das Empresas 2, 3 e 4 nasce pela tela, com trilha e desfazimento. `m9/app/folha/management/commands/carregar_competencias_pagas.py:19,80-84,110-111`; `app/docs/CORTES.md:652`.

**O portão de pouso permanece em aberto.** A espinha ainda consulta K6 nos pontos examinados, e a prévia omite o contador `paga_fora` já produzido pelo leitor da m9. `app/chamados/models.py:405-416`; `app/chamados/services/fio.py:1056-1058,1652-1655`; `app/chamados/views_cobrar.py:78-115`; `m9/app/chamados/services/cobranca_folha.py:68-70`.

Chegada da espinha à condição exigida, destinos dos chamados vivos, medida contra 1.134/620 e hash da 09 [nao verificado]. São condições do `app/docs/CORTES.md:652`.

## 5. DECISOES adicionais do brief

Sobre o brief de x_4:

1. **Carga e reversão por Empresa:** retirar atomic global, planejar/reler sob a trava local, preservar UUID e manifesto conforme item 2. Tocar `m9/app/folha/management/commands/carregar_competencias_pagas.py:23-128`.
2. **REDs por Empresa:** incluir falha parcial, rerun, manifesto efetivo e liberação real da trava. Tocar `m9/app/folha/tests/test_competencia_ja_paga.py:314-491`.
3. **Contrato K10:** ajustar o docstring que hoje exige serialização de todos os escritores, refletindo a redução autorizada e as fronteiras do vivo. Preservar escritores e selo. `m9/app/folha/services/competencia_paga.py:37-46,101-144`; `m9/app/core/portas.py:512`; `m9/app/folha/tests/test_chokepoint_folha_gate.py:64-77`.
4. **B4:** retirar imputação pelo nome e restaurar encerramento diante de cabeça existente. Descobertos e legadas indeterminadas vão à lista do DP. `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:125-131`; `m9/app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:145-203`.
5. **F1 e consumidores:** recompor sobre main conforme x_2, incluindo a guarda K10 antes do backfill e preservando os marcos de exportação e holerite. `app/ponto/management/commands/materializar_turnos.py:37-48`; `app/docs/RELATO.md:1692`.
6. **Portão e saldo:** conferir LU2-06 antes do pouso e registrar integralmente as travas adiadas na ORDEM-CADASTRO-CELULA. `app/docs/CORTES.md:652`; `app/docs/BACKLOG.md:2217`.

**Parecer: registrar x_1(1), manter o teto de uma fatia e uma volta de verificador.** O impedimento 3 tem solução dentro do corte recebido. `m9/app/folha/management/commands/carregar_competencias_pagas.py:61-128`; anexo `x_1_aval_tres.txt:2`.

Construção e pouso [nao verificado]. [nao verificado]

Conferência realizada somente em leitura. A janela `m9/app/folha/tests/test_competencia_ja_paga.py:350-491` excedeu a dieta solicitada. Nenhum arquivo foi alterado.

## 21/12 01:07 · sessao 70123affe656 · - · - · origem=Ronald (tmux)

Confere a unidade **dívida J = 30 sítios**, sendo 16 fora do motor e 14 no motor. A chave é arquivo, escopo, expressão AST e ordinal; `_registro` expande ordinais, `DIVIDA_DIA_DA_BATIDA` filtra J (`app/ponto/tests/test_contract_no_batida_date.py:110-137,173-345,391-410`).

A célula `turno/marcos × um juiz por pergunta` declara essa dívida em suas exceções e está vermelha (`app/core/contratos_estruturais.py:225-231`). Os selos garantem que exceção cheia impede o verde (`app/ponto/tests/test_contract_no_batida_date.py:600-606`, `app/core/tests/test_selo_contratos_estruturais.py:80-97`).

A catraca de 47 continua com teto e registro obrigatório das baixas no mesmo commit (`app/core/medida_turno_do_par.py:425-438`, `app/core/tests/test_medida_turno_do_par.py:131-132,480-487,518-550`). O objetivo de zerar J, vedação de juiz novo e de afrouxamento estão em `app/docs/CORTES.md:786-792`.

Os 14 do motor, suspensos conforme anexos x_1 e x_2:

- `_periodos_pelo_marco`: `app/ponto/motor_calculo_v2.py:626,734,735` — 3.
- `MotorBase._dia_do_turno_do_par`: `:1054` — 1.
- `_previsto_do_dia`: `:1399` — 1.
- `_intervalo_descontado_no_dia`: `:1485` — 1.
- `_julgar_pontualidade`: `:2306,2346,2371,2451,2453,2463` — 6.
- `calcular_mes`: `:2663,2691` — 2.

A primeira classe, distinguindo o terminal `data_local` de `localdate`, tem um sítio em `app/ponto/services/fechamento.py:253`. A ocorrência vizinha `:255` é P, preserva a carga geométrica (`app/ponto/tests/test_contract_no_batida_date.py:338-339`). A função possui duas ocorrências B1 registradas atualmente (`app/core/tests/test_medida_turno_do_par.py:236,294`); a identidade da função deverá permanecer enquanto houver projeção civil B1 legítima. O delta preciso da catraca de 47 será medido na construção [nao verificado].

O RED proposto usa sobreposição alternada A/B/A, com jornada noturna de D atribuída a A e ambas as marcas na madrugada de D+1, dia interno atribuído a B. Pelo filtro atual, A perde as marcas (`app/ponto/services/fechamento.py:279-333,384-396`). Preservar os controles da borda física e da representação UTC/local (`app/ponto/tests/test_composicao_de_fatias_e_total.py:291-329`). Execução do RED [nao verificado].

## 21/12 01:07 · sessao 7c07052c8fe2 · - · - · origem=Ronald (tmux)

**Confere no desenho de x_1.** O cron conserva uma transação para a frota e pede Empresa pela ordem dos colaboradores quando há cobrança viva. A carga por Empresa elimina sua aquisição de uma segunda Empresa enquanto retém a primeira. `app/ponto/management/commands/gerar_celulas.py:316-325,345-352`; `app/ponto/portas/celula.py:259-278`.

As portas K1 adquirem a Empresa e depois escrevem exclusivamente a marca e sua trilha estrita. Assim, enquanto o cron espera determinada Empresa, sua unidade de carga pode concluir sem esperar pelas Empresas retidas pelo cron. A prova depende de commits efetivos por Empresa, inclusive no desfazimento. `wt-m9/app/folha/services/competencia_paga.py:100-144`; `wt-m9/app/core/observ.py:94-154`; `wt-m9/app/folha/export.py:599-628`.

O construtor precisa ajustar também o assert de ordem global da reversão no RED anterior aos dois citados em x_3. Os testes de fronteira transacional devem verificar commits reais, pois atualmente pertencem a uma `TestCase`. `wt-m9/app/folha/tests/test_competencia_ja_paga.py:30,376-382,425-491`.

A carga histórica tem autorização específica e limite anterior a setembro de 2026. A marcação de outubro das empresas 2, 3 e 4 continua pelo cadastro na tela. `app/docs/BACKLOG.md:2552`; `app/docs/CORTES.md:652`; `wt-m9/app/folha/management/commands/carregar_competencias_pagas.py:18-19,80-84,110-111`.

As travas de Empresa preexistentes no vivo permanecem. As ampliações da m9 fora das portas K1 seguem para ORDEM-CADASTRO-CELULA conforme x_2. `app/ponto/portas/celula.py:259-278`; `wt-m9/app/ponto/portas/celula.py:268-295`; `app/docs/BACKLOG.md:2217`.

Implementação da redução, execução dos REDs, ausência global de ciclos por travas implícitas e cumprimento efetivo do portão LU2-06 [nao verificado].

## 21/12 01:07 · sessao ff7a607438d1 · - · - · origem=Ronald (tmux)

**Confere o desenho de x_1 quanto à lei viva**, com estas condições no brief.

- Preservar `marcar` e `desfazer` como escritores exclusivos, com ator, motivo, antes/depois e trilha atômica. A carga e o admin delegam às portas. Incluir o registro e o selo de escritor único. `LEIS.md:65`; `wt-m9/app/folha/services/competencia_paga.py:101-144`; `wt-m9/app/folha/admin.py:48-56`; `wt-m9/app/core/portas.py:78,512`; `wt-m9/app/folha/tests/test_chokepoint_folha_gate.py:64-77`.
- Ajustar a documentação de K10, que hoje exige Empresa travada para qualquer escrita decidida por sua resposta. O V2 mantém as fronteiras transacionais do vivo e autoriza especificamente as portas da marca. K10 já está autorizado pelo corte registrado. `wt-m9/app/folha/services/competencia_paga.py:37-46`; `app/docs/BACKLOG.md:2552`.
- Preservar as aquisições existentes no vivo. As aquisições acrescentadas pela m9 fora das portas da marca seguem para ORDEM-CADASTRO-CELULA, que espera este pouso. `app/ponto/portas/celula.py:278`; `app/folha/views.py:157`; `app/docs/BACKLOG.md:2217`.
- Conservar a distinção entre pagamento externo e exportação e o limite da carga histórica até 08/2026. A marca de outubro nasce pela tela. `app/docs/RELATO.md:1692`; `app/docs/CORTES.md:652`; `wt-m9/app/folha/management/commands/carregar_competencias_pagas.py:19,53,84,111`; `LEIS.md:160-161`.
- Manter a construção autorizada e conferir o pouso LU2-06. A prévia omite o contador `paga_fora` e a espinha ainda consulta K6 nos pontos examinados. Destino efetivo dos chamados, sombra com cadastro real, 1.134/620 e hash da 09 [nao verificado]. `app/chamados/views_cobrar.py:78-115`; `wt-m9/app/chamados/services/cobranca_folha.py:68-70`; `app/chamados/services/vigia_fio.py:839-860`; `app/docs/CORTES.md:652`.

## 21/12 01:06 · sessao 8266b12438f2 · - · - · origem=Ronald (tmux)

**Censo dos primeiros 11 sítios confirmado.** Todos têm classificação J (JUIZO PARALELO) na dívida, segundo `app/ponto/tests/test_contract_no_batida_date.py:173-174,238,244,251,255,258,314,320,324,327`.

| Classe AST × papel | Sítios e funções | n |
|---|---|---:|
| `localtime(...).date()` × JUIZO PARALELO | `app/chamados/services/disputa_emissao.py:810,811` `_orfao_resolvido_cross_meianoite`; `app/ponto/janelas.py:96` `competencia_fechada`; `app/ponto/services/credito_parcial.py:77` `dia_do_periodo`; `app/ponto/services/dia_pago.py:132` `_dia_de` | 5 |
| `.date()` direto × JUIZO PARALELO | `app/escala/utils.py:1969` `montar_grade_prevista_periodo_por_turno`; `app/ponto/calculador/nucleo.py:141,241` `minutos_do_oraculo` | 3 |
| `localdate(...)` × JUIZO PARALELO | `app/folha/export.py:518` `dias_ferias_com_batida`; `app/ponto/propositor.py:364` `dia_posicional_completo` (D7, bateria v3, parado); `app/ponto/services/cartorio.py:1428` `_julgar_colab_corpo` | 3 |

A identificação do D7 está em `app/docs/RELATO.md:852`. Seu estado vem de `x_1_aval_tres.txt:3` e `x_2_aval_por_classe.txt:1`. A seleção `timestamp__date__in=viz` no propositor está registrada separadamente como carga P em `app/ponto/tests/test_contract_no_batida_date.py:313`.

A classe da chamada ao helper `_data_local(b.timestamp)` no fechamento tem forma própria no AST. Sua definição de origem é `app/ponto/turnos.py:52-55`, com importação por alias em `app/ponto/services/fechamento.py:226` e sítio J em `:253`.

Produção e execução de testes [nao verificado]. Nenhum arquivo criado, editado ou apagado. [nao verificado]

## 21/12 01:06 · sessao 28f06e04aed3 · - · - · origem=Ronald (tmux)

**2. A carga por Empresa permite rerun idempotente.** A restrição única condicional `(empresa, mes, ano), ativo=True` já existe, assim como `carga_id`. `_planejar` elimina as ativas e `marcar` relê sob a trava, devolvendo a existente sem nova trilha. Basta planejar cada Empresa dentro do seu atomic. Uma execução posterior recebe novo UUID e completa as ausentes. `m9/app/folha/models.py:77-100`; `m9/app/folha/services/competencia_paga.py:101-121`; `m9/app/folha/management/commands/carregar_competencias_pagas.py:23-36,85-97`.

**Manifesto exige ajuste mínimo.** O JSON atual contém UUID e plano, gravado antes das marcas. A falha parcial deixa triplas planejadas que jamais foram gravadas. Reusar UUID, manifesto e consulta ao histórico daquele UUID, inclusive marcas inativas, para identificar efetivas. A reversão já cruza UUID, triplas do manifesto e estado ativo. Preservar o arquivo prévio recuperável e obter as efetivas pela trilha, inclusive em falha parcial. O JSON sozinho não prova commit. `m9/app/folha/management/commands/carregar_competencias_pagas.py:39-49,94-97,104-128`; `m9/app/folha/services/competencia_paga.py:84-98`; `CLAUDE.md:175-180`.

**3. REDs cabem por Empresa.**

- `:425-457` deve exigir exatamente a Empresa corrente travada antes da consulta das suas marcas, com liberação antes da próxima.
- `:459-491` deve falhar na segunda trilha da Empresa 2, com pelo menos duas competências nela. Empresa 1 permanece integralmente aplicada, Empresa 2 tem rollback integral de marca e trilha. O rerun completa apenas o restante. Repetir simetricamente na reversão, usando o manifesto original. [nao verificado]
- Atualizar também as expectativas globais de ordem e manifesto de `:314-393`, preservando setembro, dry-run, marcas anteriores e substitutas.
- Usar `TransactionTestCase` para comprovar os commits e a liberação reais. A classe atual é `TestCase` e os sentinelas de trava vivem na transação externa. [nao verificado]

Referências: `m9/app/folha/tests/test_competencia_ja_paga.py:30,314-393,425-491,495`; `m9/app/folha/export.py:586-627`.

A execução dos REDs e a carga efetiva permanecem [nao verificado].

## 21/12 00:59 · sessao 10c9c1ce2898 · O38 · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED, mutantes e volta dz16 | onde: app/chamados/services/validacao.py:1324

### Redução de escopo

- Retiradas a fotografia dos motivos e a comparação textual. O aviso identifica pelo PK a irmã cuja pendência foi confirmada na releitura e apresenta a recusa como fato da tentativa deste clique. `validacao.py:893,1023-1032,1273,1284,1324-1325`.
- O desfecho factual da pergunta validada permanece idêntico ao da base. Os contratos K6 e espera_163 foram preservados. `validacao.py:1326-1360`, `materializacao.py:2150-2154,2195-2202`.
- Dublês c45 e resolver_f1a restaurados à versão anterior à dz13. A c48 reutiliza o dublê do resolver. `test_saida_noturna_c45_sem_banco.py:88-89`, `test_resolver_f1a.py:48-52`, `test_saida_noturna_c48_sem_banco.py:18`.

### RED-CERTO

O teste `test_RED_o38_causa_da_irma_vetada_sem_carimbo` cobre as 16 combinações. Na base, o novo assert da linha 696 deve falhar porque o aviso apresenta a causa diretamente, sem explicitar a tentativa e a pendência relida. `test_validar_diz_o_desfecho.py:639-721`. [nao verificado]

| Mutante | Falha esperada |
|---|---|
| `o38_recibo_sem_pk` — retirar o PK do aviso | Linha 695 |
| `o38_recibo_sem_pendencia` — retirar a confirmação textual da pendência relida | Linha 696 |

Substituídos os mutantes da causa vigente no registro existente. `e4c_f5_voltaD_mutantes.py:48-61`.

### Prova

Sintaxe Python, âncoras dos mutantes e igualdade do desfecho próprio com a base conferidas em memória. `validacao.py:1326-1360`.

RED executado, morte efetiva dos mutantes, suíte e Ruff [nao verificado]. [nao verificado]

### Saldo

B1 residual e atualidade da causa entre tentativas concorrentes seguem ao ESMERIL, com reentrada por impacto medido. Casos individuais de cadastro e batida seguem à lista do administrador. `CORTES.md:736`, `LEIS.md:124`.

### Mensagem para commit da sessão [nao verificado]

Commit reservado à sessão conforme `bin/codex_pergunta.sh:962`.

```text
O38 dz16: reduzir o aviso das irmas ao recibo factual do clique

LEI-AKITA: origem=validacao.py aviso das irmas, testemunha=releitura da pendencia na porta, RED=test_RED_o38_causa_da_irma_vetada_sem_carimbo, quem-mais-le=inline/lote e acao_validar_pergunta, juizes novos=0, padrao=Single Source of Truth
```



## 21/12 00:54 · sessao 57a0adbdd944 · COMPETENCIA-PAGA-UM-JUIZ · leitura · origem=Code

RESUMO: diverge | proximo: devolver impedimento 3 ao chat | onde: /home/ronald/wt-codex-competencia-paga-um-juiz-195854/app/folha/management/commands/carregar_competencias_pagas.py:85

## 0. Conferência do V2

A cópia m9 foi localizada em `/home/ronald/wt-codex-competencia-paga-um-juiz-195854`, com o HEAD `f309e69d1` indicado em `app/docs/RELATO.md:812`. Uso `m9/` como prefixo dessa árvore.

**Os dois impedimentos anteriores estão respondidos pelo V2, mas a implementação da carga revela um terceiro.**

1. **K1 — Confere para marcar e desfazer.** A exceção autoriza a aquisição de Empresa pelas portas da marca. Ambas adquirem uma única Empresa e prosseguem para a escrita da marca e sua trilha. `m9/app/folha/services/competencia_paga.py:101-144`.

2. **Pauta — Confere.** Restaurar o encerramento da rodada diante de cabeça existente elimina a corrida introduzida pela complementação incremental da m9. Os descobertos passam à lista do DP, conforme x_1. `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:125-131`; `m9/app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:185-203`.

### Impedimento 3 — A carga adquire várias Empresas na mesma transação

A exceção literal do V2 exige adquirir a Empresa da marca e nada depois dela. A carga da m9 funciona assim:

- O `handle` inteiro é atômico. `m9/app/folha/management/commands/carregar_competencias_pagas.py:61-62`.
- Adquire **todas as Empresas**, em ordem de PK, antes de calcular quais marcas precisam ser criadas. Uma segunda carga, sem nenhuma marca a criar, também adquire todas elas. `m9/app/folha/management/commands/carregar_competencias_pagas.py:23-36,85-97`.
- A reversão adquire todas as Empresas do manifesto antes de selecionar as marcas ainda ativas. Há RED que exige expressamente esse comportamento. `m9/app/folha/management/commands/carregar_competencias_pagas.py:113-128`; `m9/app/folha/tests/test_competencia_ja_paga.py:425-457`.

Fatiar a transação por Empresa altera outro contrato existente. O RED exige reversão integral do estoque quando falha a segunda escrita da trilha, tanto na aplicação quanto no desfazimento. `m9/app/folha/tests/test_competencia_ja_paga.py:459-491`.

Um ciclo novo causado pela carga ordenada está [nao verificado]. A divergência demonstrada é de **escopo literal**, conforme LEI-AKITA 9 e PRINCIPIO. `CLAUDE.md:26-27,162-169`.

O corte precisa decidir se a exceção compreende o conjunto ordenado de Empresas da carga, preservando sua atomicidade integral, ou se a própria atomicidade da carga será revista.

**PAREI no item 0, impedimento 3**, conforme a instrução de conferência do V2.

## 21/12 00:54 · sessao dd8a22b5aa83 · - · - · origem=Ronald (tmux)

**B4 e pauta conferem.** O V2 restaura a interrupção da rodada diante de cabeça existente, inclusive feita pelo DP, eliminando a complementação introduzida na m9. `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:125-145`; `wt-m9/app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:185-203`.

- Manter K10, fonte, ambas as marcas de cabeça e a identidade explícita `col<ID> - nome`. Eliminar `Count`, consulta por nome atual e fallback `chave=pessoa`. `wt-m9/app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:29-43,111-124,144-178`.
- Adaptar T8c para encaminhar 25/10 e 26/10 à lista DP, preservando integralmente a cabeça e filhas legadas. Segunda rodada idêntica. Cobrir nome reutilizado, renomeação, homônimo e texto legado coincidente com `col<ID>`. `wt-m9/app/folha/tests/test_consumidores_competencia_paga.py:607-691`.
- Manter C11 corrente paga e conferência cadastral em leitura, preservando `agora` da main. `wt-m9/app/escala/services/cadastro_realidade.py:539-559,626-660,1121`; `app/escala/services/cadastro_realidade.py:573`.

A consulta enviada ao agente principal usa `tenant_command shell` com transação `READ ONLY`, K10, o predicado C11 e cobertura exclusivamente por ID explícito. Produz referências das legadas e pares descobertos `col<ID>/data` para âncoras já pautadas. `bin/sombra.sh:138,255-260`; `app/pautas/models.py:60-64,83-104`; `app/escala/services/cadastro_realidade.py:492-498,597-609`.

Terceiro impedimento na pauta [nao verificado]. Lista efetiva, cardinalidade e resultados dos testes [nao verificado]. [nao verificado]

## 21/12 00:53 · sessao c071e61d0a6c · - · - · origem=Ronald (tmux)

RESUMO: sem-sitio | proximo: registrar encerramento sem pouso da jan4 e manter a divida em fila | onde: app/docs/CORTES.md:922

## 1. Catraca viva

**30 sítios J — 14 no motor e 16 fora.** Censo executado em memória sobre 804 arquivos, com zero divergência entre código e inventário. `app/ponto/tests/test_contract_no_batida_date.py:391-410,430-437`

| Instrumento | Número na cópia |
|---|---:|
| `DIVIDA_DIA_DA_BATIDA` | 30 |
| Pareadores | 9 |
| Derivações de dia | 47 |
| Censo B1 | 44 |
| Censo B2 | 165 |

Referências dos dois instrumentos: `app/ponto/tests/test_contract_no_batida_date.py:410`, `app/core/tests/test_medida_turno_do_par.py:131-132,518-550`.

Selos obrigatórios:

- `ContractNoBatidaDateTest.test_registro_por_sitio` — `app/ponto/tests/test_contract_no_batida_date.py:430-437`.
- `test_celula_vermelha_enquanto_houver_divida` — `app/ponto/tests/test_contract_no_batida_date.py:600-606`.
- `CatracaTurnoDoParTest.test_CATRACA_numeros_exatos_e_registro_no_mesmo_commit` — `app/core/tests/test_medida_turno_do_par.py:518-533`.

A célula turno/marcos permanece declarada vermelha, com o PRONTO global em aberto. `app/core/contratos_estruturais.py:225-231`, `app/docs/CORTES.md:790`

### 16 sítios fora do motor

| Nº | Sítio | Situação |
|---:|---|---|
| 1 | `app/chamados/services/disputa_emissao.py:810` | Guarda da entrada do órfão |
| 2 | `app/chamados/services/disputa_emissao.py:811` | Guarda da saída do órfão |
| 3 | `app/escala/utils.py:1969` | Jornada intermitente |
| 4 | `app/folha/export.py:518` | Presença em férias, gate do TXT |
| 5 | `app/ponto/calculador/nucleo.py:141` | Oráculo, fallback do par sem dia |
| 6 | `app/ponto/calculador/nucleo.py:241` | Oráculo, fallback da sequência |
| 7 | `app/ponto/janelas.py:96` | Tentado na jan1–jan3 |
| 8 | `app/ponto/propositor.py:364` | **D7 — jan4–jan6 — V3-BATERIA** |
| 9 | `app/ponto/services/cartorio.py:1437` | Piso da adesão |
| 10 | `app/ponto/services/credito_parcial.py:77` | Consumidor de períodos do motor |
| 11 | `app/ponto/services/dia_pago.py:132` | Consumidor de períodos do motor |
| 12 | `app/ponto/services/fechamento.py:253` | Seleção da fatia |
| 13 | `app/ponto/services/fechamento.py:1031` | Presença em dias órfãos |
| 14 | `app/ponto/services/fechamento.py:1077` | Dia do período órfão |
| 15 | `app/ponto/services/fechamento.py:1946` | `timezone.localtime(quando).date()` |
| 16 | `app/ponto/services/fechamento.py:1946` | `quando.date()` |

Inventário oficial e histórico das tentativas: `app/ponto/tests/test_contract_no_batida_date.py:173-174,238,244,251-258,314,320-345`, `app/docs/RELATO.md:3403-3415,852`, anexo `x_3_proximo.md:1-9`.

### 14 sítios do motor — zona !

Todos em `app/ponto/motor_calculo_v2.py`:

| Função | Sítios |
|---|---|
| `_periodos_pelo_marco` | :626, :734, :735 |
| `_dia_do_turno_do_par` | :1054 |
| `_previsto_do_dia` | :1399 |
| `_intervalo_descontado_no_dia` | :1485 |
| `_julgar_pontualidade` | :2306, :2346, :2371, :2451, :2453, :2463 |
| `calcular_mes` | :2663, :2691 |

O ! existente autoriza exclusivamente a troca dessas derivações pela leitura do juiz, sob as invariantes do corte e DIFF 10/11/12 antes do pouso. `app/ponto/tests/test_contract_no_batida_date.py:299-310`, `app/docs/CORTES.md:789-791,845,850-855`

### Destinos da jan4

- **V3-BATERIA:** D7 permanece como dívida viva na origem `app/ponto/propositor.py:364`. Anexo `x_3_proximo.md:1`.
- **ESMERIL:** custo de cargas e regressão do tripwire, conforme encerramento fornecido. O chokepoint está em `app/chamados/services/disputa_emissao.py:138-167`. Anexo `x_3_proximo.md:1-7`, `app/docs/BACKLOG.md:1935`.
- D1–D6 saíram do contrato anterior. São saldos de verificação, transação e cobertura tratados por seus respectivos destinos. `app/docs/RELATO.md:809,840,852`.

A baixa efetiva da jan4 na main permanece [nao verificado]. O censo da cópia ainda encontra D7.

## 2. ENTRADA-DE-OBRA e MENOS-E-MAIS

**Nenhum sítio demonstrou passar pela entrada com o dado disponível.** Aplicam-se a medida estratificada, a saída existente, a origem e a dependência de outras obras. `CLAUDE.md:175-180,233-238`, `app/docs/CORTES.md:752,759,863-865,922`

| Candidato | Motivo para segurar a construção |
|---|---|
| Disputa | Já consulta `turnos_do_colab`. O delta próprio das duas guardas civis e o custo da troca estão [nao verificado]. `app/chamados/services/disputa_emissao.py:786-812,875-882` |
| Grade | A derivação participa da jornada intermitente e tem leitores vivos. Impacto [nao verificado]. `app/escala/utils.py:1969,2252` |
| Férias | A derivação participa do gate do TXT. Impacto [nao verificado]. `app/folha/export.py:518,523-530,910` |
| Janelas | A guarda hoje verifica tanto o dia civil quanto o dia julgado. A tentativa jan1–jan3 encontrou bloqueio transacional. `app/ponto/janelas.py:87-104`, `app/docs/RELATO.md:1547,3415,852` |
| Cartório | Participa da decisão de adesão. Impacto [nao verificado]. `app/ponto/services/cartorio.py:1437,1749` |
| Crédito parcial | A mesma migração já consta como encerrada pela medida. Novo impacto [nao verificado]. `app/docs/BACKLOG.md:2373`, `app/ponto/services/credito_parcial.py:77` |
| DiaPago e fechamento | Participam da atribuição de períodos, rubricas ou competências. Delta funcional [nao verificado]. `app/ponto/services/dia_pago.py:109-132`, `app/ponto/services/fechamento.py:253,1031,1077,1935-1947` |

### Menor raio para eventual nova leitura

**`app/ponto/calculador/nucleo.py:141`**, fallback civil dos pares sem dia.

- **Já faz?** Os caminhos atuais de alimentação entregam o dia atribuído pelo mapa. A compatibilidade com pares de dois elementos continua expressamente implementada e testada. `app/ponto/calculador/alimentacao.py:91-103`, `app/ponto/calculador/nucleo.py:120-141`, `app/ponto/tests/test_calculador_regras.py:171,187`.
- **Quanto afeta?** Colaboradores, dias, minutos e TXT nas competências 10/11/12 [nao verificado].
- **Cabe na origem?** A troca seria localizada, porém a retirada da compatibilidade depende de comprovar seus consumidores. A função continua viva, inclusive no oráculo independente. `app/ponto/management/commands/e6_oraculo.py:163`, `app/ponto/calculador/alimentacao.py:518,522`.
- **MENOS-E-MAIS:** conservar a implementação até demonstrar o defeito e sua incidência. `CLAUDE.md:175-180`, `app/docs/LEIS.md:139`.

### D7 e o apetite consumido

O dado mais recente registra **6 dias de pertencimento e zero TXT**, seguido de três voltas para um teto de uma. Anexo `x_3_proximo.md:1-9`, `app/docs/RELATO.md:852`.

A última volta registra 230 consultas para teto 224 e um vermelho do tripwire. Anexo `x_3_proximo.md:3`, `app/ponto/tests/test_selo_chokepoint_escrita.py:291`, `app/core/tests/test_tripwire_contagem_de_pendencia.py:368-381`.

**DECIDIDO PELA LEI ENTRADA-COM-APETITE-V2 (3)(5): encerrar a fatia sem pouso | contestável.** `app/docs/CORTES.md:922`

## 3. Saída simples e estado proposto

- **DP:** encaminhar os casos individualizados de CADASTRO/BATIDA, incluindo a lista residual de D3 prevista no contrato. Identidades e quantidade atualmente elegível [nao verificado]. `app/docs/RELATO.md:852`, `app/docs/LEIS.md:124`.
- **V3:** conservar os casos pela regra de D7. `app/docs/BACKLOG.md:1768`, `app/chamados/tests/test_turno_aberto_veto_posicional.py:75-115`.
- **ESMERIL:** conservar os laudos das duas regressões no destino existente. `app/docs/BACKLOG.md:1935`, anexo `x_3_proximo.md:1`.
- **DIA:** **ABERTA POR DÍVIDA — SEM CONSTRUTOR — AGUARDA MEDIDA DE SÍTIO ELEGÍVEL.** Fatia jan4 encerrada. Catraca 30, PRONTO global pendente. `app/docs/CORTES.md:786-791,922`.

O brief de construção fica sem aplicação nesta entrada. Nova fatia depende de caso demonstrado e teto escrito próprio. `app/docs/CORTES.md:922`.

Nenhum arquivo criado, editado ou apagado. Identidade Git do HEAD da main, execução da suíte e reprodução em produção [nao verificado]. [nao verificado]

## 21/12 00:53 · sessao cdeaa7b02583 · - · - · origem=Ronald (tmux)

**2. Portão LU2-06**

- **Espinha: não está comprovada a conclusão exigida.** B2b permanece pendente (`app/docs/BACKLOG.md:842`), com apenas F0 pousado (`app/docs/BACKLOG.md:2498`). A guarda das perguntas vivas e a costura continuam consultando K6 (`app/chamados/models.py:416`, `app/chamados/services/fio.py:1058,1655`, `app/chamados/services/vigia_fio.py:853-861`). A correspondência histórica exata com `fio.py:815` está [nao verificado].
- **Destino dos chamados: não.** K10 recusa pagamentos externos e conta `paga_fora` (`wt-m9/app/chamados/services/cobranca_folha.py:62-72`), mas a prévia exclui esses chamados do envio sem expor o contador ou alterar seu estado (`app/chamados/views_cobrar.py:76-114`).
- **Medida real antes/depois: [nao verificado].** Os 1.134 chamados e 620 colaboradores são resultados de simulação (`app/docs/RELATO-ARQUIVO.md:45711`).

Ambas as pendências condicionam somente o pouso, conforme x_1 e `app/docs/CORTES.md:652`. A construção pode prosseguir.

## 21/12 00:53 · sessao 875927f91f54 · - · - · origem=Ronald (tmux)

**sem-sitio — nenhum sítio restante demonstrou passar pela entrada com o dado disponível.**

- **Propositor:** D7 é o candidato já tentado e encaminhado à bateria V3 pelo anexo x_1. `app/ponto/propositor.py:341-369`.
- **Órfão na virada:** já consulta o pareador canônico e conserva a guarda do cruzamento civil. O delta particular dessa guarda permanece [nao verificado]. `app/chamados/services/disputa_emissao.py:786-812,875-882`.
- **Crédito parcial:** o leitor existe em `app/ponto/services/fechamento.py:1265`. A mesma migração foi encerrada sem obra pela medida histórica registrada no `app/docs/BACKLOG.md:2373`. Novo impacto [nao verificado].
- **Grade, férias, cartório:** funções vivas, com efeito potencial na grade, retenção do TXT e adesão. Seus deltas estão [nao verificado]. `app/escala/utils.py:1969,2252`, `app/folha/export.py:518,523-530,910`, `app/ponto/services/cartorio.py:1437,1749`.
- **Competência e fechamento:** a guarda verifica ambos os dias, civil e atribuído ao turno. As outras derivações entram na seleção de fatias, períodos órfãos e competências de recálculo. Impacto [nao verificado]. `app/ponto/janelas.py:97-104`, `app/ponto/services/fechamento.py:253,1031,1077,1935-1947`.
- **DiaPago:** o fallback documentado atua quando falta o mapa do período. A lavratura consome a função. Impacto [nao verificado]. `app/ponto/services/dia_pago.py:109-131,198,250,262,276`.

**Menor raio aparente para futura conferência:** o fallback de calendário em pares sem dia em `app/ponto/calculador/nucleo.py:141`. Os caminhos atuais fornecem o dia pelo mapa (`app/ponto/calculador/alimentacao.py:91-103`, `app/ponto/calculador/periodo.py:611-615,755`), mas a compatibilidade com tuplas de dois elementos segue expressamente documentada e testada. `app/ponto/calculador/nucleo.py:120-141`, `app/ponto/tests/test_calculador_regras.py:171,187`.

A L-111 permite apagar a função que perdeu o último chamador de produção. `minutos_do_oraculo` permanece viva, inclusive pelo ramo independente de sequência. `app/docs/LEIS.md:139`, `app/ponto/management/commands/e6_oraculo.py:163`, `app/ponto/management/commands/diff_calculador.py:448`, `app/ponto/calculador/alimentacao.py:518,522`. Nenhuma deleção integral foi justificada. Incidência do fallback e autorização para remover a compatibilidade [nao verificado].

A obra deve ficar sem nova fatia construtora, com dívida pendente e retomada condicionada a caso e impacto demonstrados. `app/docs/CORTES.md:788-791,922`.

## 21/12 00:52 · sessao 32abab8bd03c · - · - · origem=Ronald (tmux)

**Catraca da obra:** 30 ocorrências J, incluindo 14 no motor e 16 externas. Censo real em memória sobre 804 arquivos, sem divergência entre o inventário e o código. `app/ponto/tests/test_contract_no_batida_date.py:391-410,430-437,600-606`.

**Catraca AST complementar:** 9 pareadores e 47 derivações, respectivamente 9 e 99 ocorrências. A1=6, A2=15, B1=44, B2=165. `app/core/tests/test_medida_turno_do_par.py:131-132,191-304,518-550`.

Inventário J por origem:

- `app/chamados/services/disputa_emissao.py:810-811`
- `app/escala/utils.py:1969`
- `app/folha/export.py:518`
- `app/ponto/calculador/nucleo.py:141,241`
- `app/ponto/janelas.py:96`
- `app/ponto/motor_calculo_v2.py:626,734-735,1054,1399,1485,2306,2346,2371,2451,2453,2463,2663,2691`
- `app/ponto/propositor.py:364` — D7, jan4, V3-BATERIA conforme anexo.
- `app/ponto/services/cartorio.py:1437`
- `app/ponto/services/credito_parcial.py:77`
- `app/ponto/services/dia_pago.py:132`
- `app/ponto/services/fechamento.py:253,1031,1077,1946` — duas expressões na última linha.

A dívida mantém a célula turno/marcos vermelha. `app/core/contratos_estruturais.py:225-231`.

Identidade do HEAD da main [nao verificado]. A cópia não disponibiliza metadados Git.

## 21/12 00:52 · sessao 9df6091ee9e5 · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: diverge | proximo: corrigir a unidade de contagem no corte antes de abrir a primeira classe | onde: app/core/medida_turno_do_par.py:425-438.

Catraca real medida: **47 itens (44 funções B1 + 3 sítios nomeados), com 99 ocorrências**. Distribuição por arquivo: 11 no motor e 36 fora. A dívida J registra **30 sítios (14 motor + 16 fora)**, conforme `app/ponto/tests/test_contract_no_batida_date.py:391-410` e `app/docs/BACKLOG.md:1930`. Portanto, a soma por sítios exigida pelo corte não corresponde à catraca de 47.

## 21/12 00:51 · sessao e4c438f8391f · O38 · leitura · origem=Code

RESUMO: reduzir | proximo: retirar a promessa de causa vigente das irmãs entre atos concorrentes e certificar o recibo factual do clique | onde: app/chamados/services/validacao.py:1330

**DECIDIDO PELA LEI — PRINCIPIO 7b e ENTRADA-DE-OBRA: REDUZIR ESCOPO | contestavel.** (`CLAUDE.md:162-180,212-238`)

## 1. Teto de apetite

O `laco_dz10` escreveu **uma volta curativa**, limitada aos B1–B3 e aos selos afetados. O teto original da O38 consta como [nao verificado] no próprio laudo. (`x_3_laco_dz10.md:1,29`)

**O limite residual foi ultrapassado.** Depois daquela decisão vieram cinco construtores, dz11 a dz15, e duas novas colheitas de verificador, ambas com bloqueio. (`x_4_proximo_o38.md:1-12`)

A formalização desse teto no contrato está [nao verificado]. A cópia disponível de `app/docs/CORTES.md` termina na linha 841. O item (5) da ENTRADA-COM-APETITE-V2, informado como `CORTES.md:922`, e a redação integral da saída (3) estão [nao verificado].

## 2. Por que reduzir

| Critério | Evidência |
|---|---|
| Disparo do laço | Mesmo arquivo, bloqueios 1 → 1. `x_2_verif_dz12.md:1`, `x_1_verif_dz15.md:1`, `CLAUDE.md:212-217`. |
| Progresso | A dz15 cobre os 16 cenários de veto sem carimbo. `app/chamados/tests/test_validar_diz_o_desfecho.py:624-698`. |
| Limite do desenho | A igualdade de texto não identifica uma nova tentativa de materialização. `validacao.py:1330`, `materializacao.py:1931-1937`. |
| Impacto do B1 residual | Colaboradores, dias e minutos afetados por competência [nao verificado]. |

A sequência F6 → espera_163 → F6 demonstra a insuficiência da fotografia de `recusa_motivo`. A espera conserva o registro anterior e a segunda recusa F6 pode conservar exatamente o mesmo texto. (`materializacao.py:2195-2202,1931-1937`, `validacao.py:900-905,1330`)

Pela MENOS-E-MAIS, instituir identidade persistente de cada tentativa, contador de recusas ou novo juiz exigiria justificativa de necessidade e custo. O benefício desse mecanismo para o residual está [nao verificado]. (`CLAUDE.md:175-180,233-238`)

## 3. ENTRADA-DE-OBRA

- **Já faz?** A origem devolve os erros efetivos da tentativa. Para perguntas tipo `hora`, a testemunha existente também informa o impedimento atual e já é consumida pelo fio. (`validacao.py:889-895`, `materializacao.py:948-1048`, `fio.py:363-369`)
- **Quanto afeta?** O laudo anterior informa 64 escolhas de 13 pessoas em 30 dias. O BACKLOG registra 361 perguntas de 88 colaboradores para a ROTULO. Esses números sustentam o problema original. A incidência do B1 residual está [nao verificado]. (`x_3_laco_dz10.md:26`, `app/docs/BACKLOG.md:2520`)
- **Cabe em aviso simples?** Sim, mediante recibo que identifique o motivo da tentativa realizada e informe a pendência confirmada na releitura. A determinação do impacto residual segue a exigência do LACO-MEDE-IMPACTO. (`validacao.py:1248-1286,1317-1333`, `app/docs/CORTES.md:736,743`)

## 4. Recorte decidido

| Destino | Escopo |
|---|---|
| **Pouso candidato** | Desfecho factual da pergunta validada, autoria, contagem, reaproveitamento, folga e prova de batida. `validacao.py:1334-1368`, `app/docs/BACKLOG.md:1499`. |
| **Aviso simples das irmãs** | Informar a tentativa ocorrida neste clique, identificada pelo PK, e a pendência confirmada na releitura. `validacao.py:1270-1286,1317-1333`. |
| **ESMERIL — ESTRUTURA** | Atualidade da causa nominal entre tentativas concorrentes, incluindo B1 residual. Reentrada mediante impacto medido. `validacao.py:1330`, `app/docs/CORTES.md:736`. |
| **Lista do administrador** | Casos individuais comprovados de CADASTRO ou BATIDA, pela L-099. `app/docs/LEIS.md:124`. |

A fotografia de motivos e a comparação textual saem do recorte. Os vetos K6 e espera_163 conservam seus contratos de preservação do registro. (`validacao.py:896-905,1275,1286,1330`, `materializacao.py:2150-2154,2195-2202`)

As cinco pendências anteriores seguem registradas no ESMERIL, acrescidas do B1 retirado do escopo. A fatia 2 permanece saldo de apresentação. (`x_1_verif_dz15.md:1`, `x_3_laco_dz10.md`, seção 4)

## 5. Condição de pouso [nao verificado]

Certificar o recorte pelas duas portas reais, preservando as provas de autoria, Batida, K6, espera_163 e retratação. O aviso histórico deve explicitar a tentativa a que pertence, sem apresentar sua causa como diagnóstico vigente. (`app/chamados/tests/test_validar_diz_o_desfecho.py:574-698`, `CLAUDE.md:20-25,162-174`)

A dz15 integral continua bloqueada. A certificação independente do recorte está [nao verificado]. Se a entrega reduzida não puder ser certificada, encerrar sem pouso, pelo limite informado no enunciado. [nao verificado]

**Nenhuma dz16 para perseguir B1 pelo mesmo mecanismo.** (`x_3_laco_dz10.md:1,29`, `CLAUDE.md:175-180`)

---

Somente leitura. Nenhum arquivo alterado. Hash Git independente, banco, logs e execução de testes [nao verificado]. Houve duas janelas de leitura de 129 e 125 linhas, além de uma busca inicial excessivamente ampla. [nao verificado]

## 21/12 00:51 · sessao 2503e4cf1a61 · - · - · origem=Ronald (tmux)

- A catraca continua obrigatória até zero, com turno/marcos verde e contratos estruturais 20/20. O aval do motor é restrito aos 14 sítios, com DIFF 10/11/12 antes do pouso. `app/docs/CORTES.md:786–791,845,850–855`
- A entrada exige medir a classe pela função real, incluindo colaboradores, dias e minutos por competência. A estratificação requer falsos positivos e negativos zerados. `CLAUDE.md:233–238`, `app/docs/CORTES.md:752,759`
- A quarta pergunta exige verificar dependência de juiz ainda em unificação por outra obra. `app/docs/CORTES.md:863–865`
- O apetite escrito é obrigatório. Esgotado, cabe redução ao teto ou encerramento pela saída existente. `app/docs/CORTES.md:922`
- Cadastro e batida seguem à lista do DP, com validação na origem ou aviso simples. `app/docs/LEIS.md:124`, `CLAUDE.md:168–180`
- Sem sítio elegível, cabe propor encerramento sem pouso da intervenção atual, registrar destinos no RELATO e BACKLOG e manter explícita a dívida pendente. O PRONTO global continua por cumprir. `app/docs/CORTES.md:790,920,922`, `CLAUDE.md:238`
- O padrão AKITA aplicável é `padrao=juiz unico`. Os casos devem ser escritos pela regra antes do código. `app/docs/GLOSSARIO.md:12`, `app/docs/LEIS.md:146`, `CLAUDE.md:39–45,58–66`

Nenhum arquivo foi alterado.

## 21/12 00:51 · sessao 85ad77490432 · BO-ROTULO-FILA-DO-VERIF-RF2 · leitura · origem=Code

RESUMO: A | proximo: recorte+volta+verificador | onde: app/chamados/services/fio.py:306

## 1. Dependências de x_1

**Nenhuma.** Os contratos consumidos por i8 já existem na main ou são introduzidos pelo próprio x_2. `app/api/views.py:1006`, `app/chamados/services/fio.py:306`, `app/chamados/services/pergunta_no_app.py:45` (i8).

O grep das linhas acrescentadas por x_2 retornou zero ocorrências de `pendentes_a_cobrar`, `respostas_que_o_reabrir_retira`, `perguntas_da_disputa_no_fio`, `reabrir_tem_pendentes`, `corrigiveis_sob_a_trava`, `recobrar_questionario` e `respostas_que_o_reabrir_apaga`. Conferência dos consumidores em `app/api/views.py:1006` e `app/chamados/services/fio.py:342` (i8).

### Prova pelo grep na main 86c488ede

| Símbolos consumidos por x_2 | Existência na main |
|---|---|
| `aguarda_o_colaborador`, `pode_solicitar_correcao` | `app/chamados/services/fio.py:226`, `:255` |
| `rotulo_para_pessoa`, inclusive argumento de espera | `app/chamados/services/verbos.py:162` |
| Eleição, âncora, carga de perguntas | `app/chamados/services/fio.py:98`, `:161`, `:284`, `:298` |
| `perguntas_por_disputa`, inclusive inicialização vazia | `app/chamados/services/fio.py:322` |
| C6, cálculo frio, lote da tranca, identidade | `app/chamados/juizes.py:936`, `:1595`, `:1308`, `:1349` |
| Consulta e partição do app | `app/chamados/services/pergunta_no_app.py:45`, `:70`, `:106` |

Os argumentos `perguntas_carregadas` e `perguntas` da carga unificada e a anotação `no_universo` nascem no próprio x_2. `app/chamados/services/fio.py:161`, `:306`, `:355`, `app/chamados/services/pergunta_no_app.py:45` (i8).

### Conferência dos testes [nao verificado]

| Casos de i8 | Fundamento existente na main |
|---|---|
| R1–R9, paridade com o detalhe | `app/chamados/views.py:223`, `app/chamados/templatetags/chamados_tags.py:73`, `app/templates/chamados/detalhe_local.html:45` |
| R10 e T3, custo de vivas e mortas | `app/chamados/juizes.py:1308`, `:1595`, `app/chamados/models.py:4232` |
| T1, resposta após carga | `app/api/views.py:2540` |
| T1, pergunta nascida por reabertura | `app/chamados/services/acoes_disputa.py:241`, `:277` |
| T1, correção entre cargas | `app/chamados/models.py:2731`, `app/chamados/services/disputa_emissao.py:1801` |
| T2, reabertura da competência | `app/ponto/views.py:1546` |
| T5, leitores sem fotografia | `app/chamados/services/fio.py:298`, `app/chamados/services/pergunta_no_app.py:70` |

A fixture `dar_vinculo` também consta da main em `app/chamados/tests/_vinculo_do_dia.py:15`. O teste AST declara seu próprio ambiente em `app/folha/tests/test_os6_botao_do_dia_c6.py:318` (i8).

O possível ponto de cruzamento é o RED da reabertura administrativa. Ele aciona a porta de disputa fechada e verifica o nascimento da pergunta e sua apresentação pela API. A porta já existe na main. `app/api/tests/test_rotulo_da_espera_no_app.py:311` (i8), `app/chamados/services/acoes_disputa.py:241` (main).

## 2. Ajuste do construtor

**Dispensado.** A carga unificada e os leitores usados pela obra estão completos no delta próprio. `app/chamados/services/fio.py:306`, `app/chamados/services/pergunta_no_app.py:70` (i8).

## 3. Veredito

**A — seguir com recorte + volta + verificador.**

Preservar os seis RED registrados em `x_4_placar_i7.txt:2`, presentes em `app/api/tests/test_rotulo_da_espera_no_app.py:229`, `:252`, `:285`, `:311`, `:337`, `:396` (i8).

A reprodução do placar na main e na candidata i8 permanece [nao verificado]. A conclusão desta leitura é de independência de x_1.

## 21/12 00:50 · sessao cc38d0276c45 · O50-CELULA-APOS-DESLIGAMENTO · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 2 | proximo: opus final c21 | onde: app/escala/services/leitor_celula.py:39

## 1. Equivalência da migração — confirmada

A autoridade extraída responde exatamente à conjunção anterior: demissão preenchida, dia estritamente posterior e situação efetivamente desligada. `app/escala/services/leitor_celula.py:39-46`; `app/colaboradores/services/desligamento.py:36-41`.

O carregador conserva os mesmos insumos, inclusive a exigência de batida atribuída ao próprio dia. `app/ponto/supra_juiz.py:222-252`.

Na lavra nominal, todo integrante de `desligados` necessariamente satisfaz `esta_desligado`. O ramo diário também exige essa condição antes de percorrer as batidas. Portanto, o filtro adicional de efetivação é redundante nesse universo. `app/escala/services/previsto_cego.py:148-168`.

Cadastro de controle, com demissão em 30/11 e dia consultado em 01/12:

| Situação | Predicado anterior | Predicado novo |
|---|---|---|
| Ativo | Falso | Falso |
| Afastado | Falso | Falso |
| Desligado | Verdadeiro | Verdadeiro |
| Desligado sem data | Falso | Falso |

Prova pela implementação de `esta_desligado` e pela seleção nominal. `app/colaboradores/services/desligamento.py:36-41`; `app/escala/services/previsto_cego.py:148-150`.

R3 materializa esses controles, acrescentando o desligado com ausência aprovada. `app/escala/tests/test_o143_batida_sem_vinculo.py:300-326`.

## 2. `_fora` — equivalência e custo

A antiga classe `DENTRO` armazenada para o ativo tinha `apos_demissao=False`, permitindo a execução das bordas. O código novo alcança diretamente as mesmas bordas, mantendo inclusive a hipótese de admissão posterior ao dia consultado. Nenhuma diferença de resposta para cadastro constante. `x_1_diff.patch`; `app/escala/services/leitor_celula.py:31-32,49-74`.

O custo adicional é de processamento Python. `esta_desligado` recebe um mapa de situação e retorna antes dos ramos que consultam o banco. A consulta de existência de batidas continua limitada a uma por leitura posterior efetivada. `app/colaboradores/services/desligamento.py:36-54`; `app/escala/services/leitor_celula.py:52-66`.

A fotografia cadastral passa a ser tomada na criação de `_fora`, enquanto a versão anterior lia a situação no primeiro dia posterior. Uma alteração em memória entre esses dois momentos poderia produzir diferença. Não encontrei produtor dessa alteração nos caminhos examinados. A fábrica relê o colaborador antes de criar seu juiz. `app/escala/services/leitor_celula.py:49-57,509-524`; `app/ponto/services/dia_pago.py:477-487`; `app/ponto/services/cartorio.py:1302,1487,1633`; `app/chamados/services/fabrica_da_celula.py:414-416`.

Existe atualização de situação em memória nas portas que releem o dono sob trava, mas sua incidência sobre a mesma instância durante uma leitura T4.2 permanece [nao verificado]. `app/chamados/services/trava_do_colaborador.py:146-159`.

## 3. Censo dos consumidores

| Consumidor | Resultado |
|---|---|
| Cartório | Lê `_fora` e reutiliza o juiz no carregador. `app/ponto/services/cartorio.py:1302,1336-1338` |
| Dia pago | Lê `fora_vinculo`. `app/ponto/services/dia_pago.py:477-481` |
| Fábrica | Lê `apos_demissao` e confirma batida própria. `app/chamados/services/fabrica_da_celula.py:416-422` |
| Comando supra_juiz | Lê o carregador. `app/ponto/management/commands/supra_juiz.py:155-157` |
| Emitir furo retroativo | Lê o carregador. `app/ponto/management/commands/emitir_furo_retroativo.py:79-80` |
| E6 | Consome o insumo cadastral e decide o dono. `app/ponto/management/commands/e6_oraculo.py:102-104,195-206` |
| Cadastro realidade | Ambos os carregadores delegam. A C14 revalida o fato retornado. `app/escala/services/cadastro_realidade.py:202,1358-1379` |

**F1 da c20 curado nos três sítios de produção previstos.** `app/escala/services/leitor_celula.py:57`; `app/ponto/supra_juiz.py:229`; `app/escala/services/previsto_cego.py:150,166`.

## 4. Certificação

| Prova | Resultado informado |
|---|---|
| RED | 3 FAIL em R1, pelas comparações duplicadas |
| M1 | R1 mordeu |
| M2 | R1 mordeu |
| M3 | R1 mordeu |
| M4 | R3 mordeu |
| M5 | R2 mordeu |

Os testes correspondem às decisões exigidas. `x_5_placar.txt:3-8`; `app/escala/tests/test_o143_batida_sem_vinculo.py:42-60,287-326`.

O controle registra 410 testes verdes. A volta registra 21.137 testes, zero vermelhos e Ruff zero. `x_5_placar.txt:2`; `x_6_volta.txt:1`. [nao verificado]

R5 sela a distinção entre passivo global e batida própria, inclusive o orçamento de uma consulta seguida de zero. R7 amplia a população e os dias, conservando consultas e idempotência. `app/escala/tests/test_o143_batida_sem_vinculo.py:419-449,1013-1047`.

- **LEI-AKITA:** a entrega declara `padrao=Single Source of Truth`, correspondente à extração e ao vocabulário vigente. `app/docs/GLOSSARIO.md:11`; `app/escala/services/leitor_celula.py:39-57`. Presença no corpo do commit [nao verificado].
- **Juízes novos:** zero no diff fornecido, que extrai a condição do T4.2 existente. `app/escala/services/leitor_celula.py:39-66`.
- **Dinheiro:** nenhuma alteração de valor identificada pela equivalência das classes consumidas pela grade da folha e pelo dia pago. O teste da exportada compara integralmente o acervo. `app/folha/export.py:329-338`; `app/ponto/services/dia_pago.py:477-487`; `app/escala/tests/test_o143_batida_sem_vinculo.py:780-799`. DIFF monetário em produção [nao verificado].

## Fila

**F1 — Predicado residual em instrumento legado.** O comando `fechar_vinculo_de_desligado` seleciona desligados efetivados, exige data preenchida e conta células com `data__gt=c.data_demissao`. Reproduz a condição cadastral em SQL para diagnóstico. Está fora do caminho decisório migrado. Destino: unificação dos instrumentos de diagnóstico. `app/colaboradores/management/commands/fechar_vinculo_de_desligado.py:35-51`.

**F2 — Regularizar a prova do recorte.** RED e M1–M5 têm um ERROR adicional de módulo inexistente. As asserções esperadas falham, mas M1 e M3 apresentam também falhas funcionais inesperadas para restaurações literais de predicados equivalentes. Conferir os patches efetivos e repetir o recorte sem o defeito do script. `x_5_placar.txt:1-8`. Execução de M6/M7 [nao verificado].

**Parecer:** a equivalência está demonstrada para os caminhos produtivos examinados. Nenhuma regressão material identificada na fatia. Certificação do corpo do commit pendente no opus final. `app/escala/services/leitor_celula.py:39-74`; `app/escala/services/previsto_cego.py:148-179`; `app/ponto/supra_juiz.py:222-252`; `CLAUDE.md:58-66`.

## 21/12 00:47 · sessao be4e10eadbb0 · O38 · verificador · origem=Code

RESUMO: bloqueia 1 | fila 5 | proximo: RED F6 → espera_163 → F6 com motivo persistido idêntico | onde: app/chamados/services/validacao.py:1330

A dz15 cura os 16 cenários novos, mas permanece uma variante do B1 em que a causa vigente muda sem alterar o texto persistido. `test_validar_diz_o_desfecho.py:624-698`, `validacao.py:1330`, `x_6_volta.txt:1`.

## 0. Contrato dos retornos

**Sem bloqueio.**

- Os retornos antecipados sem `motivos_no_ato` trazem erros vazios. Os retornos com irmãs nominais passam pela construção da foto. `validacao.py:762-830,887-905,916-1004`.
- A foto e a separação dos erros usam o mesmo `dono_do_erro`. A principal também entra explicitamente em `donos`, cobrindo o erro nominal sintetizado por `erros_da_pergunta`. `validacao.py:125-163,900-905`.
- O contrato anterior da casca poderia produzir `KeyError` se entregasse uma irmã nominal sem a foto. Nenhum produtor desse retorno foi encontrado nas portas reais examinadas. `validacao.py:1254-1257,1270-1286`.

| Porta | Consumo |
|---|---|
| Inline e lote | Recolhem a foto e fazem a releitura. `views_cobrar.py:230-240`, `validacao.py:1444-1462` |
| Detalhe e fio | Recebem a mensagem formatada pela ação. `views.py:534`, `fio.py:891`, `acoes_disputa.py:34-38` |
| Copiloto e chat | Consomem o resultado agregado. `_copiloto.html:249-261`, `views_ia.py:181-209` |

## 1. Trava e posição da foto

**Sem bloqueio demonstrado.**

As duas portas agregadoras mantêm a trava do colaborador durante a chamada inteira de `acao_validar_pergunta`, incluindo a foto. `views_cobrar.py:219-230`, `validacao.py:1427-1444`.

A foto sucede a devolução da validação, o laço da disputa e sua cauda de fechamento. Os escritores síncronos de recusa do materializador executam antes dela. `validacao.py:875-905`, `materializacao.py:1565-1566,1935-1937,2292,2521-2533`.

Após a foto, a validação relê carimbos, registra auditoria e compõe o retorno. `validacao.py:908-1004`, `core/auditoria.py:8-22`.

Existem callbacks posteriores ao commit, mas um escritor de motivo alcançado por eles que produza recibo incorreto está [nao verificado]. `chamados/signals.py:252-265,398-403`.

## 2. B1 residual — igualdade textual sem identidade da tentativa

**BLOQUEIA 1.**

A comparação da linha 1330 identifica mudanças no conteúdo da coluna. Uma nova recusa pelo mesmo texto é indistinguível da ausência de alteração. O próprio escritor canônico omite a gravação quando o motivo coincide. `validacao.py:1330`, `materializacao.py:1931-1937`.

### Contraexemplo pelas portas de produção

Considere C, irmã anteriormente validada, sem materialização, integrante das 163, cuja hora declarada diverge do marco. É o estado exercitado pelo RED novo. `test_validar_diz_o_desfecho.py:636-648`.

1. **Competência aprovada, sem entrega K6.** Uma tentativa anterior de materializar C devolve F6 e grava o motivo M de competência aprovada. F6 precede a espera das 163. `materializacao.py:1042-1047,1682-1698,1736-1738,2292`, `registro_batida.py:206-210`.
2. O DP reabre a competência pela porta real. O escritor altera os campos de aprovação do mensal. `ponto/views.py:1457-1480`, `ponto/services/fechamento.py:1681-1687`.
3. O administrador valida A. C agora cai na espera das 163, conserva M e fornece o erro de espera. A foto guarda M. `materializacao.py:2195-2202`, `validacao.py:889-905`.
4. Entre os itens, o DP aprova novamente o mensal elegível. Outro administrador valida B pelo detalhe. O laço tenta C novamente e devolve F6, com o mesmo texto M, pois competência, instante e situação de aprovação coincidem. `_carimbar_recusa` considera o motivo idêntico. `ponto/views.py:1530-1538`, `ponto/janelas.py:101-105`, `views.py:534`, `materializacao.py:1931-1937,2503-2524`.
5. Na releitura do clique original, C continua sem materialização. Como `perg.recusa_motivo == motivo_no_ato`, o recibo apresenta a espera das 163, embora a tentativa posterior tenha sido recusada por F6. `juizes.py:1698-1702`, `validacao.py:1317-1333`.

A janela entre itens existe nas duas portas. O RED anterior já emprega o mecanismo de outro administrador validar B antes da releitura final. `views_cobrar.py:230-240`, `validacao.py:1444-1462`, `test_validar_diz_o_desfecho.py:588-613`.

**O contraexemplo é demonstrável pelo código dos escritores reais.** A ocorrência efetiva em produção e sua execução como teste estão [nao verificado]. [nao verificado]

O RED anterior de `COMPETENCIA_APROVADA` permanece correto porque nele o motivo muda de conteúdo. `test_validar_diz_o_desfecho.py:597-622`, `validacao.py:1330`, `x_6_volta.txt:1`.

## 3. REDs novos e mutantes

| Verificação | Parecer |
|---|---|
| Duas portas, dois vetos, quatro motivos | 16 combinações. `test_validar_diz_o_desfecho.py:628-632` |
| K6 | Exportação criada e guarda real exercitada. `test_validar_diz_o_desfecho.py:650-667`, `materializacao.py:2150-2154` |
| Espera das 163 | Pertencimento injetado, derivação e veto reais. `test_validar_diz_o_desfecho.py:650-667`, `materializacao.py:819-827,2198-2202` |
| Preservação do registro e espelho | Asserções explícitas de validação, materialização, motivo e batidas. `test_validar_diz_o_desfecho.py:669-674` |

Os motivos anteriores são injetados diretamente. Representam as categorias de dados pretendidas, embora as duas sentinelas curtas de paridade e data sejam simplificações dos textos dos produtores. `test_validar_diz_o_desfecho.py:628,640`, `materializacao.py:1627-1632,2172-2178`.

A linha **676** verifica o PK da irmã. A causa nominal é exigida na linha **680**. O placar comprova 16 falhas na dz12, mas o traceback individual está [nao verificado]. `test_validar_diz_o_desfecho.py:675-680`, `x_5_placar.txt:2`.

O mutante `o38_causa_veto_sem_carimbo` deve morrer na linha 680, pois restaura precisamente a seleção do motivo anterior. Sua morte individual executada está [nao verificado]. `e4c_f5_voltaD_mutantes.py:59-61`.

O novo `else` abrange exclusivamente `espera_163`. O laço contém exatamente os dois vetos esperados. `test_validar_diz_o_desfecho.py:630,684-687`.

## 4. Exposição de texto

**FILA nova 1 — ampliação do texto bruto.**

Para K6 e espera com motivo anterior contendo identificação do administrador, a cura elimina essa identificação do aviso. Se o motivo persistido mudar posteriormente, ele continua sujeito ao comportamento anterior do catálogo. `validacao.py:1133-1134,1330`, `test_validar_diz_o_desfecho.py:689-694`, `catalogo/recusa.py:96-107`.

Há, porém, uma ampliação do conteúdo apresentado quando se escolhe o erro bruto. O escritor limita `recusa_motivo` a 240 caracteres, enquanto o agregador novo pode devolver o erro integral. `materializacao.py:1908`, `validacao.py:1330`.

Contraexemplo concreto de entrada aceita pela produção. Uma resposta `data_hora` com prefixo válido no formato, data impossível e texto adicional maior que 240 caracteres passa pelo crivo da resposta. O parser recusa e inclui a resposta integral no erro. O catálogo preserva esse texto desconhecido, agora alcançando também o recibo agregado e o chat. `views.py:1296-1315`, `disputa_emissao.py:1623-1625`, `materializacao.py:1784-1798`, `catalogo/recusa.py:107`, `views_ia.py:206-209`.

Ampliação de público autorizado ou exposição efetiva de identificação pessoal em produção [nao verificado].

## 5. Classes de regressão

| Classe | Parecer |
|---|---|
| Segundo juiz de materialização | Nenhum acrescentado pelo delta. A comparação textual defeituosa está no B1 acima. `validacao.py:1317-1333` |
| Campo com dois significados | A tupla nominal fica no acumulador interno. O retorno público `irmas` continua sendo lista de erros. `validacao.py:948-1004,1270-1286,1326-1333` |
| Relógio fora da borda | Nenhuma nova leitura de relógio na foto. `validacao.py:896-905` |
| Competência exportada | O delta acrescenta leitura da pergunta. O veto K6 permanece no escritor, antes da materialização. `validacao.py:904`, `materializacao.py:2150-2154` |
| Consulta adicional | **FILA nova 2.** Uma consulta agrupada por tentativa com erros, dentro do laço de itens. `validacao.py:896-905,1407-1448` |

Um lote com dez tentativas que produzam erros pode acrescentar dez consultas, independentemente de quantas irmãs cada tentativa alcance. O custo medido está [nao verificado]. `validacao.py:896-905,1407-1448`.

## 6. Dz15 — foto, dublês e M1

- **A.** A hipótese de `get` por dono corresponde à dz14. Na cópia dz15 há `dict.fromkeys(donos)` seguido de uma consulta `filter().values_list()`. O dono ausente conserva a chave com `None`, evitando o `DoesNotExist` daquela implementação. `validacao.py:900-905`, `x_9_volta_dz14.txt:1-4`.
- **B.** O `None` permite recolher a irmã nominal. Para um dono inexistente na releitura final, não há pergunta iterada que possa fabricar uma causa. `validacao.py:1275,1317-1333`.
- **C.** Os dublês reproduzem adequadamente essa operação específica. Aceitam `pk__in` com conjunto e devolvem pares. A ordem é irrelevante para `dict.update`. A semântica geral do ORM, inclusive combinações inválidas de `flat`, permanece além da cobertura desses dublês. `test_cef_c1_sem_banco.py:80-96`, `test_saida_noturna_c45_sem_banco.py:32-55,88-92`, `test_resolver_f1a.py:33-56`, `test_resolver_passa_na_frente.py:77`.
- **D.** Nenhum ramo exclusivo de teste foi acrescentado à produção para essa consulta. `validacao.py:896-905`. [nao verificado]
- **E.** M1 morreu efetivamente. O teste 01 exige a chave `999999: None`, ausente quando se substitui `dict.fromkeys(donos)` por `{}`. `test_validar_diz_o_seu.py:61`, `x_5_placar.txt:3`. [nao verificado]

O número máximo real de donos por tentativa está [nao verificado]. O seletor pode alcançar todas as irmãs validadas e ainda não materializadas da disputa. `materializacao.py:2405-2413`.

## 7. Placar e decisão

| Prova fornecida | Resultado |
|---|---|
| Controle | 550 verdes. `x_5_placar.txt:1` |
| RED dz12 | 16 falhas e 1 erro. `x_5_placar.txt:2` |
| M1 | 1 falha. `x_5_placar.txt:3` |
| Volta dz15 | 21.020 testes, zero vermelhos, Ruff zero. `x_6_volta.txt:1` | [nao verificado]

Fila total de cinco, considerando as duas ressalvas novas e as três herdadas do laudo dz12 — procedência da batida substituída, envelope vazio do Copiloto e fatia 2. `validacao.py:1351-1357`, `views_cobrar.py:301-303`, `app/docs/BACKLOG.md:1499`.

**O pouso permanece bloqueado pelo B1 na sequência F6 → espera_163 → F6.** O próximo RED deve comprovar a causa vigente nas duas portas quando a tentativa posterior conserva exatamente o motivo persistido anterior. `validacao.py:1330`. [nao verificado]

Hash confirmado independentemente, execução independente dos testes e dados efetivos de produção [nao verificado]. [nao verificado]

_6018 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
