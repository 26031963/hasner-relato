# CODEX-ESTADO

> Ultima resposta processada: **26/12/2026 20:38** · publicado em **26/12/2026 20:40** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 26/12 20:38 · sessao 10fe30cf9989 · CRON-NAO-CABE-SOMBRA-155-MIN · leitura · origem=Code

RESUMO: verde | subida explicada 82,5% | ganho da recomendada 15,4 min (projeção anterior; ganho após a guarda [nao verificado]) | teto 2 voltas | proximo: medir o recorte protegido na DIA | onde: app/ponto/services/espelho.py:1307

PERGUNTA: Ronald, autoriza duas voltas na DIA para recuperar os 15,4 minutos da economia de HE e CXR, conservando o cálculo antigo nos casos de risco e exigindo igualdade da frota inteira, ou prefere estudar primeiro o selo dos leitores (até 11,7 min se recuperar o tempo de 15/12), o paralelismo das máscaras (3,9 min em condições ideais), o paralelismo interno com mais CPU (até 47,9 min em condições ideais) ou duas sombras independentes (até 65,3 min, com perda de prova)? (x_2, x_3, x_5, x_9; `app/docs/RELATO.md:1694`).

## 1. A tabela

Todos os valores estão em segundos. As diferenças são sempre 26/12 menos 15/12.

### Etapas anteriores e posteriores ao bloco

| Etapa | 15/12 | 26/12 | Diferença | Fonte |
|---|---:|---:|---:|---|
| Espera da trava | 0 | 0 | 0 | x_1 |
| Dump isolado | Não medido | Não medido | — | x_1, x_3 |
| Restauração isolada | Não medido | Não medido | — | x_1, x_3 |
| Máscara 1 isolada | Não medido | Não medido | — | x_1, x_3 |
| Máscara 2 | 313 | 355 | +42 | x_1 |
| Selo pessoal isolado | Não medido | Não medido | — | x_1, x_3 |
| Divergência | Não medido | Não medido | — | x_1, x_3 |
| Lavra inicial | Não medido | Não medido | — | x_1, x_3 |
| Reposição da lavra por comando | Não medido | Não medido | — | `bin/sombra.sh:504-511` |

As fronteiras de 26/12 permitem a seguinte decomposição adicional por intervalo de relógio. Elas incluem operações auxiliares entre arquivos.

| Fronteira | Hora | Intervalo desde a anterior |
|---|---|---:|
| Largada | 00:13:01 | — |
| Os dois dumps concluídos | 00:13:13 | 12 |
| Restore, captura e máscara 1 concluídos | 00:14:00 | 47 |
| Máscara 2 concluída | 00:19:56 | 356 |
| Selo pessoal concluído | 00:21:54 | 118 |
| Aquisição da trava do bloco | 00:21:56 | 2 |
| Arquivo `bloco.txt` | 00:22:01 | 5 |
| Último comando concluído | 02:44:46 | 8.565 |
| Fim do envelope | 02:44:47 | 1 |

Fonte de todas as fronteiras: x_1 e x_3. O registro próprio da máscara 2 mede 355 s. O `lavra_prod.json` tem horário de 17:03:47, portanto sua duração na madrugada está **[nao verificado]**.

### Cada comando do bloco

Fonte de todas as linhas: x_2, colunas 20261215 e 20261226. Variantes por empresa e modo são discriminadas. A ordem abaixo é a de x_6.

| Comando | 15/12 | 26/12 | Δ |
|---|---:|---:|---:|
| calcular_metricas | 20 | 23 | +3 |
| calcular_scores | 210 | 246 | +36 |
| pre_fechamento --apply | 102 | 140 | +38 |
| health_crawl | 2 | 3 | +1 |
| lavrar_foto_folgas --apply | 3 | 3 | 0 |
| gerar_celulas | 28 | 39 | +11 |
| termometro_regua | 99 | 106 | +7 |
| tripwire_celulas | 9 | 18 | +9 |
| efetivar_desligamentos_agendados | 2 | 2 | 0 |
| tripwire_vinculo_orfao | 1 | 2 | +1 |
| sincronizar_status_ferias | 2 | 1 | −1 |
| reverter_situacao_afastado | 2 | 1 | −1 |
| tripwire_status_ferias | 2 | 2 | 0 |
| tripwire_situacao_afastado | 1 | 2 | +1 |
| reconciliar_grade | 188 | 256 | +68 |
| detectar_cluster_espurio | 4 | 4 | 0 |
| detectar_par_relampago | 41 | 44 | +3 |
| processar_cartorio empresa 2 | 745 | 796 | +51 |
| processar_cartorio empresa 3 | 151 | 161 | +10 |
| processar_cartorio empresa 4 | 30 | 33 | +3 |
| apurar_furos_diarios | 44 | 30 | −14 |
| reconciliar_geofence empresa 2 | 2 | 1 | −1 |
| disparar_perguntas_competencia | 50 | 30 | −20 |
| reconciliar_geofence empresa 3 | 2 | 1 | −1 |
| reconciliar_perguntas_orfas | 4 | 5 | +1 |
| reconciliar_geofence empresa 4 | 2 | 2 | 0 |
| lavrar_deslogados | 6 | 8 | +2 |
| verificar_nucleo | 24 | 26 | +2 |
| **lavrar_he_pendente** | **1.562** | **1.647** | **+85** |
| recusar_ponta_pequena | 61 | 96 | +35 |
| reconciliar_vinculo | 2 | 3 | +1 |
| vigiar_txt_dominio | 19 | 17 | −2 |
| detectar_intervalo_ausente | 4 | 5 | +1 |
| lavrar_retrato_folha | 91 | 86 | −5 |
| supra_juiz empresa 2 executar | 66 | 65 | −1 |
| vigiar_pausa_export | 13 | 14 | +1 |
| vigiar_retido_calado | 1 | 2 | +1 |
| vigiar_fio_morto | 336 | 368 | +32 |
| vigiar_carimbo_sem_registro | 50 | 49 | −1 |
| supra_juiz empresa 3 executar | 17 | 17 | 0 |
| vigiar_ausencia_x_veredito | 8 | 10 | +2 |
| supra_juiz empresa 4 executar | 5 | 4 | −1 |
| vigia_pareador_celula | 10 | 7 | −3 |
| **lavrar_cxr_do_motor** | **874** | **956** | **+82** |
| reavaliar_ausencias_feriado empresa 2 | 30 | 37 | +7 |
| **selo_leitores_no_mesmo_numero** | **629** | **1.330** | **+701** |
| reavaliar_ausencias_feriado empresa 3 | 7 | 9 | +2 |
| reavaliar_ausencias_feriado empresa 4 | 3 | 4 | +1 |
| silenciar_chamados_isentos | 2 | 1 | −1 |
| mapa_divergencia | 166 | 206 | +40 |
| fechar_becos_disputa | 24 | 28 | +4 |
| flip_automatico | 84 | 15 | −69 |
| vigia_b5_ausencia | 19 | 20 | +1 |
| lavrar_fase_conflitante | 2 | 2 | 0 |
| lavrar_vigencia_sem_trilha | 2 | 2 | 0 |
| **auditar_invariantes_chamados** | **454** | **496** | **+42** |
| vigia_plantio_overnight | 56 | 36 | −20 |
| supra_juiz empresa 2 encerrada | 62 | 68 | +6 |
| supra_juiz empresa 3 encerrada | 17 | 17 | 0 |
| supra_juiz empresa 4 encerrada | 5 | 5 | 0 |
| lavrar_vigencia_impossivel | 2 | 2 | 0 |
| tripwire_tipo_batida | 59 | 66 | +7 |
| supra_juiz empresa 2 alarme | 64 | 67 | +3 |
| supra_juiz empresa 3 alarme | 18 | 17 | −1 |
| supra_juiz empresa 4 alarme | 5 | 5 | 0 |
| marcar_foto_ausente_retro | 18 | 37 | +19 |
| lavrar_teto_do_dia | 26 | 27 | +1 |
| lavrar_jornada_lixo | 3 | 3 | 0 |
| lavrar_previsto_cego | 28 | 31 | +3 |
| lavrar_furo_sem_canal | 26 | 33 | +7 |
| censo_fase_12x36 | 37 | 37 | 0 |
| pipeline_placar (pulado) | 0 | 0 | 0 |
| escalonar_documentos_ausencia | 2 | 5 | +3 |
| vigia_entrada_faltante | 2 | 3 | +1 |
| alertar_justificativas_sla | 2 | 2 | 0 |
| alertar_retornos | 3 | 3 | 0 |
| alertar_ferias_vencendo | 3 | 3 | 0 |
| pautas_de_ferias | 2 | 1 | −1 |
| suporte_hasner | 2 | 2 | 0 |
| alertar_disputas_pendentes | 3 | 3 | 0 |
| **esmeril_espelho** | **447** | **525** | **+78** |
| pautas_do_esmeril | 2 | 2 | 0 |

### Fechamento da conta

| Parte | 15/12 | 26/12 | Δ |
|---|---:|---:|---:|
| Bloco, total informado em x_1 | 7.209 | 8.481 | +1.272 |
| Máscara 2 | 313 | 355 | +42 |
| Trava | 0 | 0 | 0 |
| Resto | 226 | 270 | +44 |
| **Corrida inteira** | **7.748** | **9.106** | **+1.358** |

Fonte: x_1.

Na conferência linha a linha de x_2, obtenho 7.211 s em 15/12, diferença de 2 s diante do agregado de x_1. O resto correspondente seria 224 s, com aumento de 46 s. A origem da diferença está [nao verificado]. Ambos os fechamentos alcançam os mesmos totais de duração.

Em 26/12, os 270 s restantes se dividem em 180 s anteriores à aquisição da trava do bloco, descontada a máscara 2, e 90 s de sobrecusto durante o bloco. O custo individual de cada reposição da lavra continua não medido. (x_1, x_3; `bin/sombra.sh:504-511`).

## 2. Quem cresce e por quê

Os comandos respondem por **93,7% da subida total**. Sete famílias explicam **82,5%**, ou 1.120 dos 1.358 segundos adicionais. (x_1, x_2).

| Comando | Subida | 30/11 → 01/12 | Cresce com quê |
|---|---:|---:|---|
| Selo dos leitores | +701 s | 1.035 → 1.025 | Consumidores, empresas, competências, pessoas exportáveis e leituras repetidas da competência inteira. `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:91-95,187-215,298-303` |
| HE pendente | +85 s | 1.249 → 1.216 | Pessoas e dias do espelho, inclusive anteriores à competência. `app/ponto/services/he_pendente_lavrado.py:76-87,156-183` |
| CXR | +82 s | 658 → 661 | Pessoas com batidas, duas competências e resultados históricos do motor. `app/ponto/services/cxr_na_lista.py:62-111` |
| Esmeril | +78 s | 359 → 357 | Pessoas, células, turnos, chamados vivos e competências abertas. `app/ponto/services/esmeril_espelho.py:57-79,122-125,227-232,269-301` |
| Reconciliação da grade | +68 s | 104 → 93 | Pessoas e histórico das batidas, embora a janela de saída seja de 31 dias. `app/ponto/management/commands/reconciliar_grade.py:78,104-117` |
| Cartório, três empresas | +64 s | 662 → 657 | Pessoas e estoque de células anteriores a hoje. `app/ponto/management/commands/processar_cartorio.py:51-69` |
| Auditoria de chamados | +42 s | 335 → 336 | Acervo de chamados, perguntas e células. x_4, `app/chamados/management/commands/auditar_invariantes_chamados.py:1079-1088,1186-1194` |
| **Total** | **+1.120 s** | | |

Fonte dos números: x_2.

**O selo sozinho explica 51,6% da subida.** Seu tempo estava em 549 s em 20/12, passou a 1.395 s em 22/12 e permanece acima de 1.300 s até 26/12. É um degrau, além do crescimento gradual dos demais comandos. A causa concreta desse degrau está [nao verificado]. (x_2). [nao verificado]

### O fechamento da competência resolve?

| Comando | Resposta pelo código |
|---|---|
| Selo dos leitores | A entrega retira a competência anterior dos alvos. Continua o custo das atuais, inclusive a leitura global por alvo. `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:91-95,298-303` |
| HE | A entrega pode retirar a competência anterior. O piso visual e o carregamento histórico continuam crescendo. `app/ponto/services/he_pendente_lavrado.py:330-346`, `app/ponto/services/espelho.py:1307` |
| CXR | Continua percorrendo duas competências. `app/ponto/services/cxr_na_lista.py:27,34-40` |
| Esmeril | A janela pode encolher com a entrega. Ainda utiliza o juiz histórico. `app/ponto/services/esmeril_espelho.py:57-79,122-125` |
| Grade | A janela de saída é limitada, a carga histórica continua. `app/ponto/management/commands/reconciliar_grade.py:104-117` |
| Cartório | Continua percorrendo células históricas. `app/ponto/management/commands/processar_cartorio.py:51-69` |
| Auditoria | Continua lendo o acervo histórico nos invariantes correspondentes. x_4 |

Na virada civil de novembro para dezembro houve pequenas quedas e pequenas altas, sem redução persistente. A competência tem corte próprio por empresa. As datas efetivas de entrega de cada empresa estão [nao verificado]. (`app/ponto/janelas.py:22-33`; x_2).

O caminho de menor custo comprovável no código continua sendo eliminar o trabalho excedente na origem, conforme o corte de outubro. O selo agora merece medição prioritária pelo crescimento observado. (`app/docs/CORTES.md:687`; x_2, x_9).

## 3. O que pode rodar lado a lado

### Antes do bloco

| Etapas | Possibilidade | Condição para preservar o carimbo |
|---|---|---|
| Dumps de `public` e `juliani` | Candidata | Preservar a consistência dos dados extraídos de produção. `bin/sombra.sh:327-336` |
| Restore e SHA | Já ocorre | Os mesmos bytes alimentam o restore e o SHA. `bin/sombra.sh:353-365` |
| Restauração dos schemas | Condicional | Dependências entre schemas [nao verificado]. `bin/sombra.sh:347-379` |
| Máscaras 1 e 2 simultâneas | Não | Compartilham modelos escritos. A captura anterior à máscara também depende dos dados originais. x_5, `bin/sombra.sh:375-398` |
| Máscara 2 dividida por tabelas | Candidata | Todas as partes precisam terminar com sucesso antes do selo. `bin/sombra_mascara_pessoal.py:16-65` |
| Selo pessoal dividido por tabela | Candidata | Reunir todo o inventário e todas as verificações antes de aceitar. `bin/sombra_selo_pessoal.py:26-97` |
| Divergência de catálogos | Candidata | Preservar os resultados e o instante das consultas. `bin/sombra.sh:411-431` |
| Importação da lavra e início do bloco | Dependência serial | Primeiro importa a lavra, depois ensaia. `bin/sombra.sh:455-474` |

### Dentro do bloco

A ordem dos comandos é parte explícita da prova. A lista vem da agenda, incluindo empresas e encadeamentos. (`app/config/crons.py:2049-2092`).

| Comando ou grupo | Lê da sombra | Escreve na sombra | Ordem relevante |
|---|---|---|---|
| `gerar_celulas`, cadastro, férias | Vínculos, escalas, ausências, pessoas | Células e cadastro | Antes da reconciliação de grade e cartório. x_5 |
| Cartório | Células, batidas, vínculos, chamados | Células, chamados e perguntas | Depois da geração e dos cadastros. `app/ponto/management/commands/processar_cartorio.py:51-71` |
| Apuração de furos | Pessoas, células e previsto | Furos e chamados | Depois dos três cartórios. x_5 |
| HE | Batidas, células, decisões, folha | Retrato HE, revogações e recálculo | Depois do cartório e apuração. `app/ponto/services/he_pendente_lavrado.py:125-257` |
| Supra executor | Células, batidas, chamados | Chamados, perguntas, justificativas | Depois do cartório. x_5 |
| Vigia do fio | Células, chamados, perguntas, alcance da folha | Saída e carimbo | Depois dos atos que precisa verificar. x_5 |
| CXR | Espelho, vínculos, batidas, dono da divergência | Snapshot da frota | Depois dos produtores anteriores. `app/ponto/services/cxr_na_lista.py:62-148` |
| Selo dos leitores | HE, células, fechamento, exportação | Snapshot e eventual relavra HE | Depois de HE e CXR. x_5 |
| Flip | Batidas, escalas, células | Batidas e trilha | Antes dos vigias que examinam seu resultado. x_5 |
| Auditoria | Chamados, perguntas, células, decisões | Relatório HTML | Observa os atos anteriores. x_5 |
| Esmeril | Batidas, células, vínculos, chamados | Lavra global e JSON | Observa o estado acumulado. `app/ponto/services/esmeril_espelho.py:269-301,367-401` |

### A reposição da lavra impede outra forma de paralelismo

São 82 entradas, 81 executadas. Há uma importação inicial e 81 reposições antes das execuções. Cada comando precisa receber a lavra de produção, mesmo que seu antecessor tenha escrito outra lavra. (`bin/sombra.sh:125,465-485,490-511`; x_6).

Repor a lavra enquanto outro comando a consome ou escreve pode alterar o resultado observado. O código documenta uma ocorrência anterior em que a lavra da própria sombra produziu divergência de três colaboradores. (`bin/sombra.sh:490-497`).

A trava é um `flock`, com espera máxima padrão de 1.800 s. Refazer e bloco adquirem a trava em invocações distintas. (`bin/sombra_trava.sh:18-35`, `bin/sombra.sh:573-586`).

**Nenhum par de comandos inteiros teve independência demonstrada para manter a prova atual.** A oportunidade está em dividir o trabalho dentro de um comando, com consolidação antes da publicação e preservação da ordem externa. (x_5; `app/config/crons.py:2077-2092`).

Os primeiros candidatos internos são CXR por colaborador, Esmeril por colaborador e invariantes de leitura da auditoria. Cartório sofre a trava da Empresa, HE exige preservar decisões e recálculos e o selo preserva contadores observados em momentos distintos. (x_5).

## 4. A VM

### Capacidade medida

| Recurso | Informação disponível | Fonte |
|---|---|---|
| CPU total | 8 vCPU, 4 núcleos físicos | `bin/recursos.sh:2,30-35`; x_8 |
| CPU reservada à produção | Threads 0–3 | `bin/recursos.sh:40-41` |
| CPU compartilhada pelos testes | Threads 4–7, dois núcleos físicos | `bin/recursos.sh:30-41`; x_7 |
| Teto do processo do ensaio | 1 vCPU | `bin/sombra.sh:183`; x_7 |
| CPU do processo, amostras | 80,47%–84,29% | x_7 |
| CPU do banco, amostras | 16,39%–20,65% | x_7 |
| Consumo conjunto instantâneo | Aproximadamente 1 vCPU | x_7 |
| RAM do processo | 101,6 MiB | x_7 |
| RAM do banco | 422,3 MiB, teto de 3 GiB | x_7 |
| RAM disponível na madrugada | 12.650 MiB | x_7 |
| RAM disponível às 19:38 | 12.317 MiB | x_8 |
| Swap em uso às 19:38 | 1.461 MiB | x_8 |

A amostra da madrugada soma 523,9 MiB para ensaio e banco. Ela não estabelece o pico dos comandos pesados. A memória disponível exclusivamente para duas execuções durante a madrugada está [nao verificado]. (x_7).

Existe ainda a cerca declarada da sessão de desenvolvimento, `MemoryHigh=10G`, `MemoryMax=11G`, e afinidade 4–7. Sua alteração exige aval. (`.claude/skills/infra-operacional/SKILL.md:14`).

### Custo de cada arranjo

| Arranjo | CPU | Memória |
|---|---|---|
| Cura na origem | Mantém teto de 1 vCPU do ensaio | Pico após a cura [nao verificado] |
| Dois trabalhadores dentro do mesmo container | Continuam limitados, juntos, a 1 vCPU | Pico [nao verificado] |
| Dois trabalhadores com teto ampliado | Até 2 vCPU de aplicação, mais PostgreSQL, competindo no mesmo cpuset | Pico [nao verificado] |
| Duas sombras independentes | Dois processos de aplicação e dois bancos concorrentes | Teto nominal dos dois bancos de 6 GiB. Consumo real [nao verificado] |

Fontes dos limites atuais: `bin/sombra.sh:183-190`, `bin/recursos.sh:40-41,61-81`; x_7.

Há concorrência com suites, baterias e Codex no cpuset de testes. O cron também declara rotinas contínuas de alertas, ausências, vigias, escalonamento e reconciliação a cada 5, 10, 15 ou 30 minutos. (`app/config/crons.py:397-432`; x_7).

### Medição necessária, em uma noite autorizada

- Amostrar por segundo CPU, memória, throttling e pico de cada container, com `docker stats` e os contadores do cgroup.
- Registrar tempo de CPU, espera por consultas e travas PostgreSQL por comando.
- Registrar separadamente a reposição da lavra, inicialização do Django e execução do comando.
- Registrar suites, baterias e crons simultâneos, pressão de memória e espera de disco.
- Comparar os arranjos sobre a mesma árvore e o mesmo estado inicial da sombra.

São propostas de medição. Os valores correspondentes estão [nao verificado]. O cronômetro atualmente existente começa depois da reposição e antes do `manage.py`. (`bin/sombra.sh:504-511`).

## 5. A volta 2 de 23/12

**A volta 2 pode ser reconsiderada com redução de alcance. A segurança e a economia dessa redução ainda precisam ser provadas.** (`app/docs/RELATO.md:1694`; x_9).

A proposta original introduzia uma opção para começar a apuração do espelho no início da competência, usada por HE e CXR. Hoje o espelho pode começar antes, pelo piso visual. (`app/ponto/services/espelho.py:1267-1309`).

A medição anterior encontrou:

- 15,4 min/noite de economia projetada.
- Faixa de 14,5 a 16,2 min/noite.
- 456 de 456 comparações com lavra igual.
- Comparação incompleta quanto ao ciclo real de revogação, recálculo e publicação.

Fonte: x_9, `app/docs/RELATO.md:1592`.

### O caso raro

Dois vínculos abrangem o mesmo dia e a competência recortada fica sem células. Quando `_julgados` está vazio, a apuração admite a faixa inteira de cada vínculo. O mesmo par pode ser processado duas vezes. (`app/ponto/services/fechamento.py:281-335`).

| Situação | HE |
|---|---:|
| Resposta correta para o contraexemplo | 240 min |
| Resposta duplicada que a volta exporia | 480 min |

Fonte: x_9, `app/docs/RELATO.md:1692-1694`.

A consequência alcança dinheiro porque HE soma os minutos das pontas e a decisão pode gravar esse total, com recálculo. (`app/ponto/services/he_pendente_lavrado.py:60-74,98-117`, `app/ponto/portas/he.py:228-250,542-550`).

A sonda anterior encontrou 98 dias sobrepostos, todos com célula, e zero pessoas no caso raro. A ausência absoluta do caso futuro está [nao verificado]. (x_9).

### Como retirar apenas a parte perigosa

A redução proposta para uma nova volta é:

1. Preservar a janela antiga sempre que houver sobreposição de vínculos no período relevante, usando a autoridade existente de vigência.
2. Aplicar o recorte apenas onde for demonstrada a equivalência da apuração.
3. Preservar a alimentação histórica necessária às folgas, CCT, bordas de turno e itens CXR sem dia.
4. Conservar todos os atos reais de revogação e publicação.

Pontos de mudança candidatos: `app/ponto/services/espelho.py:1267-1309`, `app/ponto/services/he_pendente_lavrado.py:76-95`, `app/ponto/services/cxr_na_lista.py:62-111`. A possibilidade de implementar essa guarda sem ampliar o escopo está [nao verificado].

Retirar somente o recorte de HE e conservar o de CXR também é possível como redução conceitual. O ganho individual de CXR está [nao verificado], e o encerramento anterior já registrou que essa metade ficaria abaixo do mínimo de 15 minutos. (`app/docs/RELATO.md:1694`).

A O69 segue latente e sem autorização de construtor pelo corte de 17/12. A nova proposta deve proteger a resposta existente, sem reabrir A1. (`app/docs/CORTES.md:874`, `app/docs/BA

[truncado em 20000 de 29951 caracteres]

## 26/12 20:37 · sessao 50e26e8c9dd2 · CHAMADO-INTERNO-NA-GAVETA-DO-COLAB · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 4 | commit 177f345b447c2a6b13d03de886271328d359d910 | proximo: bateria de selos na juncao, leitura final opus com APROVA-DIFF | onde: app/chamados/tests/test_chamado_interno_fatia2.py:328

## 1. Universo das portas

Nenhuma porta obrigatória da seção 2 de x_2 ficou aberta, pela leitura estática. A autoridade continua sendo `chamados_do_colab`, definida na fatia 1, com os seis módulos da lista original. `app/chamados/services/janela_colab.py:30-53`

| Porta | Autoridade consultada |
|---|---|
| Responder pela tela | `app/chamados/views.py:1151` |
| Responder pelo app | `app/api/views.py:981` |
| Marcar lido individualmente | `app/chamados/views.py:1238` |
| Marcar lidos em lote | `app/chamados/views.py:1255` |
| Carimbo do GET nativo | `app/api/views.py:1032` |
| Contadores | `app/chamados/services/pergunta_no_app.py:146` |
| Correção pelo cartão | `app/chamados/models.py:2720` |
| Push pelo detalhe | `app/chamados/services/acoes_chamado.py:311` |
| Push pelo fio | `app/chamados/services/fio.py:1096` |

## 2. Avisos

- Detalhe e fio consultam a autoridade antes de ambos os transportes. No comum, permanecem os títulos, os primeiros 80 caracteres, a URL do Web Push e o tipo FCM anteriores. `app/chamados/services/acoes_chamado.py:311-325`, `app/chamados/services/fio.py:1096-1109`
- Há um terceiro produtor de mensagem livre do DP, `abrir_chamado_rapido`. Ele trabalha exclusivamente com `mensagem_dp`. O dedup conserva esse módulo no filtro, impedindo reaproveitar um interno. `app/chamados/views.py:1076-1098`, `app/chamados/models.py:1005-1032`
- Os avisos de regularização, recusa e reabertura comunicam atos relativos à disputa. `app/chamados/services/acoes_disputa.py:131-155,329-335`, `app/chamados/services/validacao.py:1102-1106`
- Cobrança individual e em massa conservam o texto próprio autorizado pelo aval. `app/chamados/views_cobrar.py:52,137`, `app/comunicados/services.py:85-96`, `app/docs/CORTES.md:2259`

Nenhum produtor identificado ainda envia trecho da conversa de um chamado interno ao titular.

## 3. Contadores

**Item 2 da fila de x_7 respondido.** Uma única contagem sobre chamados acessíveis, vivos e com nota DP não lida alimenta as duas chaves. Responder DP conserva a precedência, a cor e o formato. Ambos os kernels de `/api/me/` consomem essa projeção. `app/chamados/services/pergunta_no_app.py:146-161`, `app/api/views.py:324-327`, `app/api/views_core.py:310-313`

O `_badge_colab` remanescente tem consumidores administrativos. A navbar o utiliza dentro do ramo staff e o painel exige gestor. `app/core/context_processors.py:185-189`, `app/templates/base.html:126,173`, `app/templates/chamados/painel_gestao.html:207`, `app/chamados/views.py:812-816`

A quantidade de comuns antigos ou arquivados continua sob a regra anterior, conforme x_3. `app/docs/CORTES.md:2271`, `app/chamados/services/pergunta_no_app.py:146-150`

## 4. A3 — perguntas

Avisos e API continuam consultando as perguntas pelo universo próprio. Ambas as portas de resposta verificam titularidade e vitalidade da pergunta e chegam ao mesmo escritor. `app/chamados/views.py:640-650,1353-1393`, `app/api/views.py:2480,2585-2615`

O título, a descrição e a conversa do chamado não integram o formulário nem a serialização da pergunta. A API conserva os identificadores de destino. O formulário também conserva o horário previsto usado para orientar a resposta. `app/templates/chamados/partials/_formulario_pergunta.html:6-35,68`, `app/api/views.py:2497-2515`, `app/chamados/services/fio.py:545-574`

A resposta ainda grava sua trilha no chamado vinculado, quando existente, pelo escritor original. `app/chamados/services/disputa_emissao.py:1756-1788`

Há teste pelas duas portas para os seis módulos, com resposta efetivamente gravada. `app/chamados/tests/test_chamado_interno_fatia2.py:221-247`

## 5. Correção pelo cartão

Uma disputa vinculada exclusivamente a internos perde a solicitação de reabertura pelo cartão. A resposta direta à pergunta conserva sua porta própria. Se houver cartão comum elegível, a correção permanece disponível, inclusive quando o chamado-pai é interno. `app/chamados/models.py:2712-2728`, `app/chamados/views.py:1390`, `app/chamados/tests/test_chamado_interno_fatia2.py:250-282`

Os únicos chamadores de produção encontrados de `reabrir_por_colab` são as duas portas do titular. A disponibilidade exibida pelo fio administrativo usa `permite_correcao_no_cartao`, que permanece intacta. `app/chamados/views.py:1448`, `app/api/views.py:2669`, `app/chamados/services/fio.py:268-270,704`

## 6. Gestor que é titular

Conserva acesso e atuação pelo detalhe e pelo fio administrativos. As portas pessoais aplicam o universo do titular. A supressão de push também vale quando o destinatário acumula a função de gestor, conforme o sigilo exigido. `app/chamados/views.py:382-391,750-766,1151`, `app/chamados/tests/test_chamado_interno_fatia2.py:287-311`

## 7. Carimbos

O GET continua carimbando comuns antigos, arquivados e encerrados, inclusive fora da resposta entregue. Exclui os internos. O escritor atualiza exclusivamente carimbos nulos, preservando os anteriores. `app/api/views.py:1032`, `app/chamados/services/nota.py:126-132`, `app/chamados/tests/test_chamado_interno_fatia2.py:136-185`

## 8. Gravação administrativa

- **Detalhe:** grava ocorrência e auditoria antes de consultar a visibilidade. A transição de status e o retorno permanecem fora da guarda do push. `app/chamados/services/acoes_chamado.py:295-342`
- **Fio:** grava ocorrência, executa a transição existente e conserva o envelope de sucesso ou erro. A guarda envolve exclusivamente os avisos. `app/chamados/services/fio.py:1076-1111`

## 9. Custo

O contador continua sendo um `COUNT` com subconsulta. O carimbo em lote continua sendo um `UPDATE` único. As consultas adicionais de existência acontecem por envio administrativo, e a seleção de cartões corrigíveis acontece por solicitação de correção. Nenhuma consulta nova por linha identificada. `app/chamados/services/pergunta_no_app.py:146-150`, `app/chamados/services/nota.py:126-132`, `app/chamados/services/fio.py:1096`, `app/chamados/models.py:2720`

Tetos declarados continuam em 36 para placar, 54 para painel, 92 para modal, 29 para detalhe de colaborador e 3/12 para navbar. `app/core/tests/test_selo_performance.py:118,145,153,158,278-279`

Medição independente dos tetos [nao verificado].

## 10. Imports

Os imports tardios acrescentados apontam para `chamados_do_colab`, já entregue pela fatia 1 segundo x_7 e o aval fornecido. O módulo importa apenas `timezone` no topo e resolve o modelo dentro da função. Nenhum ciclo novo identificado. `app/chamados/services/janela_colab.py:15,49-53`

A cópia não contém `.git`. A identidade do commit-base e o selo contra o código no ar estão [nao verificado]. [nao verificado]

## 11. Testes e defeitos plantados [nao verificado]

Os nove defeitos de x_8 têm testemunhas comportamentais pelas portas reais.

| Defeito | Teste que acusa | [nao verificado]
|---|---|
| `m_api_views_1` | `app/chamados/tests/test_chamado_interno_fatia2.py:126` |
| `m_api_views_2` | `app/chamados/tests/test_chamado_interno_fatia2.py:169` |
| `m_chamados_models_1` | `app/chamados/tests/test_chamado_interno_fatia2.py:250` |
| `m_chamados_services_acoes_chamado_0` | `app/chamados/tests/test_chamado_interno_fatia2.py:287` |
| `m_chamados_services_fio_0` | `app/chamados/tests/test_chamado_interno_fatia2.py:328` |
| `m_chamados_services_pergunta_no_app_0` | `app/chamados/tests/test_chamado_interno_fatia2.py:197` |
| `m_chamados_views_0` | `app/chamados/tests/test_chamado_interno_fatia2.py:122` |
| `m_chamados_views_1` | `app/chamados/tests/test_chamado_interno_fatia2.py:149` |
| `m_chamados_views_2` | `app/chamados/tests/test_chamado_interno_fatia2.py:157` |

Nenhum trecho funcional alterado ficou sem mutante correspondente. Os dois testes antigos adaptados preservam as asserções anteriores e acrescentam a conferência da nova dependência. `app/chamados/tests/test_e4b_c6_memoria.py:159-177`, `app/colaboradores/tests/test_ui_painel_mostra_o_app.py:74-113`

A lista x_8, contudo, não inclui os mutantes individuais por canal e por subordinação da gravação propostos em x_6. Execução destes mutantes adicionais [nao verificado].

## 12. Sobra e fila

Nenhum órfão, parâmetro abandonado ou comentário enganoso introduzido identificado nos sítios alterados. `app/chamados/models.py:2708-2728`, `app/chamados/services/acoes_chamado.py:295-342`, `app/chamados/services/pergunta_no_app.py:131-162`

**Fila consolidada — três itens anteriores e um novo:**

1. **CHAMADO-INTERNO-NA-GAVETA-DO-COLAB, fatia 1.** Comparar integralmente as respostas de chamado interno e inexistente. `app/chamados/tests/test_chamado_interno_colab.py:139-168,229-265`
2. **CHAMADOS-NAO-LIDO-FORA-DA-TELA.** Destino da gaveta para comuns com ticket. `app/templates/chamados/partials/_meus_arquivados.html:29`, `app/chamados/views.py:389-391`
3. **CHAMADO-INTERNO-NA-GAVETA-DO-COLAB.** Investigar tickets compartilhados. `app/chamados/models.py:53`, `app/chamados/views.py:260-282`. Ocorrência em produção [nao verificado].
4. **CHAMADO-INTERNO-NA-GAVETA-DO-COLAB, cobertura.** Completar os mutantes individuais de push e gravação propostos em x_6 e conferir explicitamente a trilha administrativa. Os testes atuais verificam mensagem, retorno, canais e status pelo fio. `app/chamados/tests/test_chamado_interno_fatia2.py:287-351`

**Fecho:** leitura estática sem bloqueio. Recorte, mutantes de x_8 e suíte inteira verdes conforme informado. Certificação independente, bateria de selos e caso 4389 pelas portas após o pouso [nao verificado]. [nao verificado]

## 26/12 20:29 · sessao 97d90eef9515 · EXAME-NOTURNO-SEM-VEREDITO · verificador · origem=Code

RESUMO: bloqueia 4 | fila 9 | proximo: corrigir B1–B4, suite inteira, bateria do pouso, leitura final e primeira madrugada real | onde: eval/noturno.py:51

## 1. A cura fecha a causa de x_3?

**Fecha o caminho principal.** Com o universo anunciado, o harness cortado e o arquivo JSONL válido, o noturno chama o juiz, calcula os faltantes, publica o relatório e sai com código 1. Com todas as 68 julgadas, sai com código 0. `eval/noturno.py:49-82,132-139`.

Restam os seguintes caminhos de falha.

- **B1 — Noite sem relatório antes da abertura.** Se o harness morrer antes de imprimir `RODADA`, o noturno executa `sys.exit(1)`. Se morrer entre o anúncio e a criação do arquivo, `open(alvo)` levanta exceção. Uma abertura truncada também pode falhar no `json.loads`. Nos três casos, o relatório fica por publicar. `eval/harness.py:87-88`, `eval/noturno.py:51-57`.
- **B2 — Publicação dependente de operações posteriores ao julgamento.** O investigador tem seu timeout tratado, mas `_passo` só captura `TimeoutExpired`. Uma falha ao iniciar o subprocesso escapa. Além disso, a estatística chama `git log` sem timeout. O relatório continua dependendo do término dessas operações. `eval/noturno.py:28-35,112-133`, `eval/estatisticas.py:47-54`.

O timeout do juiz é tratado pelo noturno. Mesmo sem nenhum julgamento publicado, o relatório apresenta a quantidade gravada e os IDs faltantes. `eval/noturno.py:58-82`.

**Fila**

- **F1.** Uma última linha JSONL cortada pela metade invalida a leitura inteira do juiz. O noturno ainda publica relatório, mas perde o julgamento das linhas anteriores e conta a linha quebrada como gravada. `eval/juiz.py:247-248`, `eval/noturno.py:57-63`.
- **F2.** O timeout interno de 600 s do juiz descarta inclusive os vereditos determinísticos já calculados, pois a publicação acontece somente ao final. O motivo da falha também deveria constar no relatório. `eval/juiz.py:132-139,250-284,384-386`, `eval/noturno.py:61-82`.

## 2. O prazo

Uma pergunta aberta imediatamente antes dos 1.080 s pode consumir aproximadamente **240 s**, mais overhead, com o oráculo em série e tiro e contexto em paralelo. Portanto, pode chegar aos 1.320 s. `eval/oraculo.py:115-124`, `eval/harness.py:43-58,90-97`.

O corte externo aos 1.200 s pode interromper essa pergunta antes da gravação. As anteriores, já submetidas a `flush`, permanecem disponíveis para julgamento. `eval/harness.py:101-109`, `eval/noturno.py:50-58`.

**O executor espera.** A saída do `with ThreadPoolExecutor(1)` aguarda o trabalho pendente. Quando o tiro estoura, o `continue` também deixa a consulta de contexto submetida sem recolher seu resultado. `eval/harness.py:88-100`.

**Fila**

- **F3.** Propagar o tempo restante às operações, tratar o timeout do oráculo como ausência de medição e controlar a consulta de contexto pendente. Os 120 s de folga atuais são insuficientes para garantir fechamento cooperativo. `eval/oraculo.py:107-124`, `eval/harness.py:67,88-100`.
- **F4.** Rever o orçamento integral. Os tetos nominais somam 4.500 s, diante dos 1.802 s registrados para derivar o horário do cron. O término dentro do corredor da madrugada permanece [nao verificado]. `eval/noturno.py:49-58,113`, `app/config/crons.py:639-640`, `app/config/crons_duracao.json:56`.

## 3. Sobra do catálogo

O pedido de sonda do investigador e `espera_nao_execute` pertencem ao exame existente. `eval/investigador.py:247-282`, `eval/juiz.py:215-222`. Dependências remanescentes de `espera_pedido`, `pedido_confere`, descritores ou saídas do catálogo não foram localizadas [nao verificado].

A cura de prazo possui as peças necessárias para funcionar independentemente do catálogo. `eval/harness.py:75-109`, `eval/noturno.py:48-82`.

Há, entretanto, um achado independente:

**B3 — Veredito errado pode contar como certo.** Se o juiz devolver `rotulo_errado` porque um número foi associado à grandeza errada, a absolvição determinística pode convertê-lo em `ok` pela simples presença desse número no contexto. Por exemplo, `39` também satisfaz a busca dentro de `139`. A mesma regra aceita números de outra grandeza. `eval/juiz.py:339-355`.

Além disso, `pediu_identificacao` devolvido pelo modelo pode contar como acerto mesmo sem `espera_identificacao`, porque a validação de coerência posterior só examina os rótulos de recusa. `eval/juiz.py:31-39,261-266,318-325`.

São caminhos preexistentes, mas enquadrados no critério expresso de bloqueio. Ocorrência efetiva nos vereditos de produção [nao verificado].

## 4. Quem mais lê os arquivos

| Consumidor | Leitura |
|---|---|
| Harness | `<rodada>_geradas.json`. `eval/harness.py:82-83` |
| Noturno | Histórico de vereditos, arquivo explícito da rodada e investigação. `eval/noturno.py:43-59,114` |
| Juiz avulso | Último JSONL por ordenação de nome. `eval/juiz.py:361` |
| Investigador avulso | Último JSONL e veredito correspondente. `eval/investigador.py:219-222,319-323` |
| Estatísticas | Série de vereditos ordenada pelo nome. `eval/estatisticas.py:14-35` |

A recuperação do último veredito válido de cada pergunta funciona através das noites parciais. `eval/noturno.py:20-25,42-44`.

**Fila**

- **F5.** Na mesma data e minuto, `050200_41_veredito.json` ordena antes de `0502_veredito.json`, pois o dígito precede `_`. O formato antigo pode sobrescrever uma referência mais recente. A série sofre a mesma inversão. Entre arquivos novos do mesmo segundo, o PID também estabelece apenas uma ordem lexical. `eval/noturno.py:43-44`, `eval/estatisticas.py:14`, `eval/harness.py:72`.
- **F6.** O gerador avulso cria um nome `avulsa_...`; o harness avulso cria outro identificador. Para combinar os dois, é necessário fornecer explicitamente a mesma rodada. `eval/gerador.py:119`, `eval/harness.py:78-83`.
- **F7.** A estatística histórica ainda apresenta somente acertos/julgadas, sem a cobertura do universo. O indicador de jargão também pode incluir perguntas sem julgamento no numerador. `eval/estatisticas.py:17-35`, `eval/noturno.py:87-92`.

Outros consumidores externos à cópia [nao verificado].

## 5. Gerador

Concordo com a fila. O erro ocorre na importação, antes de gerar perguntas: `contagem_do_lote`, por exemplo, existe no oráculo e falta em `DESCRICAO`. `eval/oraculo.py:22`, `eval/gerador.py:22-38`.

A falha fica registrada no relatório, e o Golden segue sozinho. `eval/noturno.py:48-50,77-79`.

- **F8.** Completar as descrições dos medidores e distinguir também a geração bem-sucedida de zero perguntas, atualmente identificada apenas pela existência do arquivo. `eval/gerador.py:35-38,110`, `eval/noturno.py:77-79`.

## 6. Os dois no mesmo `/tmp`

A colisão dos arquivos fixos foi removida dos três caminhos de transporte:

- Juiz recebe JSON por `input=`, com `docker exec -i`, e lê `sys.stdin`. `eval/juiz.py:107-111,132-143`.
- Gerador reutiliza esse transporte. `eval/gerador.py:78`.
- Investigador utiliza a mesma combinação de entrada do processo e leitura de `sys.stdin`. `eval/investigador.py:25-29,184-204`.

A ligação está correta no código. A execução efetiva pelo Django dentro do container permanece [nao verificado].

**B4 — Existe gravação no banco de produção pelo caminho do exame.** O tiro HTTP chama `api_perguntar`, que chama `copiloto.responder`. Este grava o diário por meio de `ConversaDoChat.objects.create`. Assim, perguntas artificiais do exame podem entrar no diário utilizado pelo digest de atendimento. `eval/harness.py:16-28`, `mensageria/nucleo/views.py:145-147`, `mensageria/nucleo/copiloto.py:637-640`, `mensageria/nucleo/diario.py:128-147,161-170`.

A sonda do investigador também chama `copiloto.responder` até seis vezes. `eval/investigador.py:84-86`.

Essa escrita é preexistente. Pelo critério expresso de exame somente leitura, bloqueia. Quantidade efetivamente gravada em produção [nao verificado].

## 7. Testes que passariam com a regra errada [nao verificado]

O anexo x_2 declara 25 mutantes mortos. Sua execução independente nesta releitura [nao verificado].

Lacunas identificadas:

- O teste de zero gravadas entrega previamente `RODADA` válida e arquivo existente. Falta plantar abertura ausente, anúncio truncado e anúncio sem arquivo. `eval/test_noturno.py:89-107,141-147`.
- O teste de corte produz exclusivamente linhas JSONL completas. Falta plantar a última linha quebrada utilizando o juiz real. `eval/test_noturno.py:101-111`.
- `test_so_vale_veredito_que_a_casa_declarou` permite adicionar `pergunta_devolvida` a `VEREDITOS_OK`, pois usa os próprios conjuntos da implementação. Falta afirmar os acertos permitidos por valor fixo. `eval/test_juiz.py:46-53`.
- Falta plantar uma condenação numérica indevidamente absolvida por substring e um `pediu_identificacao` fora do caso autorizado. `eval/juiz.py:318-355`.
- O teste de publicação verifica uma falha de escrita antes da substituição. Falta demonstrar que um leitor concorrente jamais observa o arquivo pela metade. `eval/test_juiz.py:86-94`.

**Fila**

- **F9.** Ampliar os selos aos caminhos acima, ao prazo com contexto pendente, à ordenação mista dos nomes e à ausência de escrita no diário. `eval/test_noturno.py:32-81,89-122,191-220`, `eval/test_juiz.py:86-116`.

**Próximo:** corrigir os quatro bloqueios e passar pelos portões da suite inteira, bateria do pouso, leitura final e madrugada real. Todos permanecem [nao verificado]. A identidade do commit e da base também não pôde ser confirmada por Git na cópia disponível [nao verificado]. [nao verificado]

## 26/12 20:29 · sessao fd122dfeaf1b · CRON-NAO-CABE-SOMBRA-155-MIN · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 6 | proximo: seguir o aval e preparar a carona | onde: app/chamados/tests/test_contract_crons.py:372
ITENS: 1 verde | 2 verde | 3 verde | 4 verde | 5 verde [nao verificado]

### DIVERGENCIA

Nenhuma. **D1 retirada.** A colisão precede o aval e o B6 passa com a duração da cópia certificada. `app/config/crons_duracao.json:60`; `app/chamados/tests/test_contract_crons.py:354-373`.

### OBSERVACAO

1. **Conferência independente de x_4.** Executei `sobreposicoes()` em memória, sem escrever arquivos. Reproduzi os quatro resultados: [nao verificado]

   | Durações | Grade atual | Grade proposta |
   |---|---:|---:|
   | JSON da cópia | 0 | 0 |
   | x_2 + durações extraídas de x_4 | 12 | 11 |

   Os onze pares coincidem integralmente com x_4. `app/config/orcamento_cron.py:67-112`.

2. **Pergunta 8 — D1.** O JSON da cópia, datado de 12/12, dá 153 s ao `pre_fechamento`: termina às 05:37:33. A medida fornecida de 214 s produz a invasão de 34 s nas duas grades. O aval elimina exclusivamente a colisão sombra/backup. `app/config/crons_duracao.json:60,127`; `app/config/crons.py:443-447`; `app/config/orcamento_cron.py:98-112`.

3. **Pergunta 9 — pouso.** A suite da carona monta a árvore certificada, e o pre-push testa o commit. Ambos leem o JSON dessa árvore. O deploy exige o carimbo da sombra e o selo de reciclagem, que verifica a presença do reload instalado. Nenhum desses portões acusa as onze sobreposições. `bin/suite.sh:844-854,893-896`; `bin/pre-push.sh:144,168`; `bin/deploy.sh:144-149,284`; `bin/selo_reciclagem.sh:70-75`.

4. **Check e install.** Ambos leem a duração viva pelo `crons render`. A única recusa de duração nesse caminho vem do derivador. Reproduzi o render aceitando a grade proposta com as onze sobreposições presentes. O check compara as linhas e o install instala o render. `app/config/crons.py:154-168,284-305,2096-2097`; `app/core/management/commands/crons.py:55`; `bin/crons.sh:14-40`.

5. **Vigia da árvore.** Pode detectar o B6 vermelho em retrato da árvore viva e confirmá-lo nela. É uma condição preexistente que pode afetar a esteira. `bin/vigia_arvore.sh:36-40,101-114,131-155`; `bin/esteira.sh:67-68`. O precedente já está documentado em `app/docs/BACKLOG.md:1996,3339`.

6. **Itens (2) a (5).** x_4 conserva seus vereditos verdes. Continua devida a conferência do diff pelo `install --seco`. `bin/crons.sh:34-40`; `app/config/orcamento_cron.py:98-112`.

### NAO VERIFICADO

- Identidade do JSON da cópia com o blob do git, pois a cópia recebida não contém `.git`. [nao verificado]
- JSON vivo integral, estado atual do vigia e resultado efetivo do futuro pouso. [nao verificado] [nao verificado]

## 26/12 20:12 · sessao 728d43a0b9c6 · ESCOPO-POR-BASE · leitura · origem=Code

RESUMO: verde | portas da equipe 42 | abrem com os postos 0 | nao abrem 42 | cabe em 2 voltas sim | proximo: aval do Ronald ao contrato da fatia 2 | onde: app/colaboradores/mixins.py:154

PERGUNTA: Ronald, aprova o perfil Supervisor de Posto — Gestão, fechando as 42 portas automáticas da equipe e permitindo a leitura de escala dos postos dele, mediante permissão expressa, depois das duas fatias no ar? Recomendo essa opção. `x_1_aval.txt:4-7`

## 1. A TABELA

O censo conta portas que dispensam uma ação RBAC específica, agrupando endereços equivalentes da mesma porta. Inclui acessos condicionados à sessão, autoria ou departamento. `app/colaboradores/mixins.py:322-349`, `app/chamados/utils.py:51-65`, `app/config/settings/base.py:33-45`

| # | Rota ou botão | O que mostra ou grava | Por que abre hoje | Conta limitada | Por quê |
|---:|---|---|---|---|---|
| 1 | `/buscar/` | Pessoas, postos, chamados | Staff | Não abre | Busca geral. `app/core/views.py:90-106` |
| 2 | `/media/<path>` | Fotos, documentos, anexos | Staff | Não abre | Autoriza arquivos sem recorte por titular. `app/core/media_protegida.py:6-44` |
| 3 | Badge Chamados do menu | Contagens de chamados | Staff | Não abre | Contagem geral. `app/core/context_processors.py:42-150` |
| 4 | `/escala/cadastro-x-realidade/regua/<id>/corroborar/` | Confirmação da régua | Gestor | Não abre | Grava vínculo sem recorte. `app/escala/views.py:675-695` |
| 5 | `/escala/cadastro-x-realidade/regua/<id>/realocar/` | Realocação | Gestor | Não abre | Pode atingir outro posto. `app/escala/views.py:675-708` |
| 6 | `/escala/cadastro-x-realidade/regua/colab/<id>/aplicar-proposta/` | Aplicação de proposta | Gestor | Não abre | Consulta e gravação por pessoa. `app/escala/views.py:710-744` |
| 7 | `/admin/`, inclusive URLs internas e autocomplete | Administração Django | Staff na entrada, permissões nativas nos modelos | Não abre | Cadastro e concessão de poderes. `app/config/urls.py:24`, `app/core/admin.py:59-76` |
| 8 | `/chamados/<id>/` | Chamado GLPI e respostas | Gestor | Não abre | Consulta geral. `app/chamados/views.py:247-299` |
| 9 | `/chamados/<id>/followup/` | Grava resposta de gestão | Gestor | Não abre | Resposta a chamado alheio. `app/chamados/views.py:300-335` |
| 10 | `/chamados/partial/lista/` | Lista de chamados | Gestor | Não abre | Universo geral. `app/chamados/views.py:336-367` |
| 11 | `/chamados/local/<id>/painel/` | Painel do chamado | Gestor | Não abre | Consulta por ID. `app/chamados/views.py:369-380` |
| 12 | `/chamados/local/<id>/` | Detalhe, aprovação, correção e decisões | Gestor e `_pode_aprovar` | Não abre | Dados e decisões de outros postos. `app/chamados/views.py:381-391,446-577` |
| 13 | `/chamados/colaborador/<id>/` | Fio, ficha, GPS e respostas | Gestor | Não abre | Consulta qualquer pessoa. `app/chamados/views.py:749-801` |
| 14 | `/chamados/` e `/chamados/painel/` | Central e fila de chamados | Gestor | Não abre | Fila geral. `app/chamados/views.py:810-844` |
| 15 | `/chamados/placar/` | Totais de fila e equipe | Gestor | Não abre | Agregações gerais. `app/chamados/views.py:873-965` |
| 16 | `/chamados/modal/<id>/` | Fio, botões administrativos e gravações | Gestor | Não abre | Pessoa arbitrária e poderes administrativos. `app/chamados/views.py:970-1056` |
| 17 | `/chamados/local/<id>/atribuir/` | Assume ou libera chamado | Gestor e passe de departamento | Não abre | Ação sobre chamado alheio. `app/chamados/views.py:1111-1142` |
| 18 | `/chamados/local/<id>/reabrir-disputa/` | Reabre disputa | Gestor e autorização departamental | Não abre | Altera disputa de terceiro. `app/chamados/views.py:1488-1593` |
| 19 | `/chamados/saude/lente/` | Raio-X e placar geral | Gestor | Não abre | Dados gerais por empresa. `app/chamados/views.py:1599-1628` |
| 20 | `/chamados/colaborador/<id>/disputas/` | Disputas da pessoa | Staff ou grupo administrativo | Não abre | Alvo arbitrário. `app/chamados/views_disputa_admin.py:38-59` |
| 21 | `/chamados/colaborador/<id>/disputas/encerrar/` | Encerra disputa | Mesmo guarda | Não abre | Grava decisão administrativa. `app/chamados/views_disputa_admin.py:61-109` |
| 22 | `/chamados/regularizacao/colab/<id>/` | Regularizações e batidas | Gestor e departamento | Não abre | Pessoa arbitrária. `app/chamados/views_regularizacao.py:19-38` |
| 23 | `/chamados/regularizacao/colab/<id>/criar/` | Cria regularização | Mesmo guarda | Não abre | Grava lote e chamado. `app/chamados/views_regularizacao.py:40-61` |
| 24 | `/chamados/regularizacao/<id>/editar/` | Edita regularização | Mesmo guarda | Não abre | Altera lote alheio. `app/chamados/views_regularizacao.py:63-74` |
| 25 | `/chamados/regularizacao/<id>/add-item/` | Adiciona correção | Mesmo guarda | Não abre | Altera horários e datas. `app/chamados/views_regularizacao.py:76-107` |
| 26 | `/chamados/regularizacao/item/<id>/del/` | Remove item | Mesmo guarda | Não abre | Altera lote alheio. `app/chamados/views_regularizacao.py:139-154` |
| 27 | `/chamados/regularizacao/<id>/enviar/` | Envia lote e confirmação | Mesmo guarda | Não abre | Ato de regularização. `app/chamados/views_regularizacao.py:156-188` |
| 28 | `/relatorios/furos/`, inclusive PDF | Calendário nominal e furos | Staff | Não abre | Pessoas e totais gerais. `app/relatorios/views.py:1574-1635` |
| 29 | `/relatorios/ranking-furos/` | Ranking por pessoa, posto e praça | Staff | Não abre | Agregações gerais. `app/relatorios/views.py:1662-1715` |
| 30 | `/relatorios/pendencias/cadastro/` | Identificação e pendências | Staff | Não abre | Dados cadastrais gerais. `app/relatorios/views_pend.py:54-85` |
| 31 | `/relatorios/pendencias/espelho/` | Furos e identificação | Staff | Não abre | Consulta geral. `app/relatorios/views_pend.py:88-98` |
| 32 | `/ponto/espelho/?colab=<id>` | Espelho de ponto | Gestor | Não abre | Permite escolher outra pessoa. `app/ponto/views.py:99-164` |
| 33 | `/pautas/aba/<aba>/`, botão e contador | Pautas departamentais e pessoais | Staff | Não abre | Permite consultar outros departamentos. `app/pautas/views.py:16-67`, `app/pautas/services.py:345-373` |
| 34 | `/pautas/escrever/` | Cria pauta | Staff e remetente elegível | Não abre | Comunicação administrativa. `app/pautas/views.py:70-89`, `app/pautas/services.py:176-215` |
| 35 | `/pautas/<id>/lida/` | Marca como lida | Staff e destinatário | Não abre | Depende do acesso às pautas. `app/pautas/views.py:91-98` |
| 36 | `/pautas/<id>/feita/` | Marca como feita | Staff e destinatário | Não abre | Ato administrativo. `app/pautas/views.py:99-105` |
| 37 | `/pautas/<id>/responder/` | Responde pauta | Staff e remetente elegível | Não abre | Comunicação administrativa. `app/pautas/views.py:107-116` |
| 38 | `/pautas/<id>/cancelar/` | Cancela pauta | Staff e autoria | Não abre | Depende do acesso às pautas. `app/pautas/views.py:118-125` |
| 39 | `/pautas/contexto-dia/` | Nome, matrícula e data | Staff | Não abre | Pessoa arbitrária. `app/pautas/services.py:437-453` |
| 40 | `/sse/` | Identificadores e horários de batidas em tempo real | Sessão válida | Não abre | Canal geral do tenant. `app/sse_server.py:31-95`, `app/ponto/realtime.py:24-43` |
| 41 | `/api/webview/token/` e `/webview/entrar/` | Emite token e abre sessão WebView | Sessão autenticada e token | Não abre | Caminho lateral de autenticação. `app/api/views.py:2994-3023`, `app/core/views.py:1241-1278` |
| 42 | `/api/auth/trocar-senha/` | Troca senha e emite JWT | Sessão autenticada | Não abre | Emissão de credencial do app para conta de gestão. Mantém-se a troca de senha web. `app/api/views.py:2863-2932`, `app/core/views.py:279` |

### Portas administrativas com passe de superusuário

`_requer_admin` exige `gerir_usuarios`. `tem_acao` concede passe automático ao superusuário ativo. Estas portas também deverão permanecer fechadas ao limitado e estão fora das 42 por exigirem poder adicional à condição de equipe. `app/core/views_usuarios.py:16-17`, `app/core/views_config.py:12-13`, `app/colaboradores/mixins.py:322-333`

| Rota | O que mostra ou grava | Por que abre hoje | Limitada | Por quê |
|---|---|---|---|---|
| `/configuracoes/` | Configurações | Passe super | Não abre | Administração. `app/core/views_config.py:31-37` |
| `/configuracoes/feriados/` | Lista de feriados | Mesmo | Não abre | Cadastro geral. `app/core/views_config.py:18-29` |
| `/configuracoes/feriados/novo/`, `editar/` | Cadastro de feriado | Mesmo | Não abre | Regra geral. `app/core/views_config.py:39-80` |
| `/configuracoes/feriados/importar/` | Importação | Mesmo | Não abre | Regra geral. `app/core/views_config.py:155-158` |
| `/configuracoes/feriados/<id>/excluir/` | Exclusão | Mesmo | Não abre | Regra geral. `app/core/views_config.py:184-186` |
| `/configuracoes/sindicatos/` | Cadastro e lista | Mesmo | Não abre | Regra geral. `app/core/views_config.py:209-216,260-262` |
| `/configuracoes/aplicacoes-convencao/` | Lista e edição | Mesmo | Não abre | Regra geral. `app/core/views_config.py:372-391` |
| `/configuracoes/parametros/` | Parâmetros | Mesmo | Não abre | Administração. `app/core/views_config.py:482-508` |
| `/configuracoes/usuarios-ad/` | Contas e setores | Mesmo | Não abre | Concessão de poderes. `app/core/views_usuarios.py:92-122` |
| `/configuracoes/usuarios-ad/ficha/<id>/` | Ficha de usuário | Mesmo | Não abre | Poderes de terceiros. `app/core/views_usuarios.py:147-187` |
| `/configuracoes/usuarios-ad/ficha/<id>/setor/` | Vincula setor | Mesmo | Não abre | Ampliação de acesso. `app/core/views_usuarios.py:190-212` |
| `/configuracoes/usuarios-ad/setor/<id>/` | Membros e permissões | Mesmo | Não abre | Administração. `app/core/views_usuarios.py:216-236` |
| `/configuracoes/usuarios-ad/setor/novo/` | Cria grupo | Mesmo | Não abre | Administração. `app/core/views_usuarios.py:238-260` |
| `/configuracoes/usuarios-ad/usuario/novo/` | Cria conta | Mesmo | Não abre | Administração. `app/core/views_usuarios.py:262-321` |
| `/configuracoes/usuarios-ad/ficha/<id>/acao/` | Dados, senha e estado | Mesmo | Não abre | Administração. `app/core/views_usuarios.py:323-354` |
| `/configuracoes/usuarios-ad/setor/<id>/acao/` | Altera setor | Mesmo | Não abre | Administração. `app/core/views_usuarios.py:355-393` |
| `/configuracoes/setores/quadro/api/` | Matriz de permissões | Mesmo | Não abre | Concessão de poderes. `app/core/views_quadro.py:11-69` |
| `/configuracoes/usuarios/<id>/super/` | Concede superusuário | Superusuário | Não abre | Acesso total. `app/core/views_usuarios.py:69-89` |
| `/gestao-de-campo/` | Supervisores, postos, equipes e histórico | Passe super | Não abre | Cadastro geral de alcance. `app/core/views_painel_campo.py:82-114` |
| `/gestao-de-campo/<tipo>/<id>/` e PDF | Histórico individual | Mesmo | Não abre | Atividade de terceiros. `app/core/views_painel_campo.py:140-160` |
| `/configuracoes/supervisao-campo/busca/`, `supervisores/` | Candidatos e supervisores | Mesmo | Não abre | Cadastro geral. `app/core/views_supervisao_campo.py:87-105` |
| `/configuracoes/supervisao-campo/por/`, `tirar/`, `desfazer/`, `ligar/`, `desligar/` | Atribuições e identidade | Mesmo | Não abre | Alteração do próprio alcance seria possível. `app/core/views_supervisao_campo.py:197-211` |
| `/ponto/tipos-ausencia/`, painel e salvar | Tipos de ausência | Super ou `editar_ausencias` | Não abre | Cadastro geral. `app/ponto/views_tipos_ausencia.py:19-60` |
| `/ponto/motivos-retratacao/`, salvar | Motivos de retratação | Super ou `editar_ausencias` | Não abre | Cadastro geral. `app/ponto/views_motivos_retratacao.py:27-53` |
| `/painel/`, `/painel/novo/` do domínio público | Administração de tenants | Superusuário | Não abre | Administração geral. `app/config/urls_public.py:11-12`, `app/tenants/views.py:21-67` |

O menu também precisa refletir o acesso efetivo. Hoje exibe atalhos administrativos pelo staff, inclusive botões cujas rotas exigem RBAC. Ocultar os atalhos fechados e seus contadores faz parte desta fatia. `app/templates/base.html:126-266,287-300`, `app/templates/colaboradores/partials/botao_painel_situacional.html:2-4`

**Fechamento do censo das portas sem ação específica**

| Grupo | Portas | Abrem com os postos | Não abrem |
|---|---:|---:|---:|
| Core, Escala e Admin | 7 | 0 | 7 |
| Chamados | 20 | 0 | 20 |
| Relatórios | 4 | 0 | 4 |
| Ponto | 1 | 0 | 1 |
| Pautas | 7 | 0 | 7 |
| SSE e APIs de autenticação | 3 | 0 | 3 |
| **Total** | **42** | **0** | **42** |

Contagem das linhas da primeira tabela. A disponibilidade efetiva do serviço SSE em produção e as permissões dos modelos do Admin em cada conta real estão [nao verificado].

A abertura desejada de `/escala/plano-folgas/` será pela ação expressa `ver_escalas`, aplicando o recorte da fatia 1. Ela fica fora das 42 portas automáticas. `app/escala/views_plano_folgas.py:25-76`

## 2. O PERFIL PRÓPRIO

**Proposta de cadastro**

Acrescentar `supervisor_posto_gestao` aos perfis do cadastro de usuários, com o rótulo Supervisor de Posto — Gestão. Persistir o perfil numa relação individual com `auth.User`, contendo somente o atributo de autorização. Hoje os perfis oferecidos na criação são convertidos em grupos e o perfil escolhido deixa de existir como atributo independente. `app/core/views_usuarios.py:35-59,262-305`

Quem possui `gerir_usuarios` pode escolher o novo perfil para conta de gestão sem login pessoal associado, nos mesmos limites administrativos de hoje. O perfil mantém `is_staff` para identificar uma conta de gestão. Nenhuma ação será concedida automaticamente. `app/core/views_usuarios.py:16-17,277-305`, `app/colaboradores/services/estrutura.py:310-317`

| Função existente | Resposta contratada para o limitado |
|---|---|
| `get_perfil` | `supervisor_posto_gestao`, com precedência sobre setor, superusuário e DP legado. `app/colaboradores/mixins.py:154-179` |
| `competencias_do_user` | Conjunto vazio de competências administrativas. `app/colaboradores/mixins.py:126-151` |
| `tem_perfil` | Sem passe automático administrativo. `app/colaboradores/mixins.py:184-197` |
| `tem_acao` | Somente a ação própria de leitura de escala, quando expressamente concedida ao usuário depois das duas fatias. `app/colaboradores/mixins.py:322-333` |
| `get_postos_visiveis` | Postos ativos cujo dono efetivo é a pessoa da ligação viva. Vazio sem ligação válida ou sem posto. `app/colaboradores/mixins.py:200-236` |
| `get_colaboradores_visiveis` | Pessoas dos postos devolvidos pelo juiz de postos. `app/colaboradores/mixins.py:238-265` |

A função única proposta é `estrutura.postos_do_supervisor(colaborador)`, projeção de `donos_dos_postos`, que já determina o dono efetivo excluindo desligados e escolhendo o vínculo válido de maior PK em caso de duplicidade histórica. `app/colaboradores/services/estrutura.py:146-162`

Os dois ramos de supervisor ficam assim:

- **Login pessoal de Supervisor de Posto** → `user.colaborador` → `postos_do_supervisor`.
- **Conta de gestão limitada** → `ligacoes_vivas()` → colaborador ligado → `postos_do_supervisor`.

`app/colaboradores/mixins.py:221-229`, `app/colaboradores/services/estrutura.py:319-323`

A igualdade vale entre as duas identidades com perfil de supervisor de posto. O cadastro de campo sozinho continua sem promover automaticamente o login pessoal comum, DP ou gerência. `app/colaboradores/models.py:670-690`, `app/colaboradores/mixins.py:154-179`

**Dependência:** a CAMPO-PAGINA-UNICA exigirá conta de gestão válida para receber postos. O novo perfil precisa ser reconhecido nessa elegibilidade e na identificação da conta, inclusive quando não tiver setores. A implementação final dessa obra ainda está em cópia [nao verificado]. `app/docs/LEIS.md:766`, `app/docs/BACKLOG.md:3063`

## 3. OS OUTROS CAMINHOS

| Caminho lateral | Como fechar |
|---|---|
| Staff sem setor vira DP | Resolver o perfil limitado antes do fallback `dp_rh`. `app/colaboradores/mixins.py:154-179` |
| Setor acrescentado depois | Perfil limitado prevalece. Recusar a associação incompatível e ignorar competências administrativas eventualmente presentes. `app/core/views_usuarios.py:190-212`, `app/colaboradores/mixins.py:126-151` |
| Grupo acrescentado pela matriz ou Admin | Julgar a permissão própria expressa, sem aproveitar permissões de grupo nesse perfil. `app/core/views_quadro.py:13-55`, `app/colaboradores/mixins.py:322-333` |
| Superusuário acrescentado depois | Recusar a concessão pela porta existente. O perfil limitado continua prevalecendo mesmo diante de flag incompatível. `app/core/views_usuarios.py:69-89`, `app/colaboradores/mixins.py:163,329` |
| Entrada pelo Django Admin | Recusar todo o Admin ao limitado, inclusive consulta direta de modelos, grupos e usuários. `app/config/urls.py:24` |
| Competências vazias interpretadas como acesso geral | Recusar o limitado antes desse passe em `pode_agir_departamento` e `gestor_geral`. `app/chamados/utils.py:47-65` |
| Guardas diretas de staff e Gestor | Fechar pelo perfil resolvido nos guardas existentes. `app/chamados/views.py:42-52`, `app/pautas/views.py:16-17`, `app/core/media_protegida.py:16` |
| Guardas diretas de superusuário | Aplicar a precedência do limitado também nessas entradas. `app/tenants/views.py:21`, `app/ponto/views_tipos_ausencia.py:20`, `app/ponto/views_motivos_retratacao.py:28` |
| Troca de perfil | Exigir mudança administrativa explícita, com destino definido e trilha. A simples retirada da marca não pode provocar o fallback DP. `app/core/views_usuarios.py:324-354`, `app/colaboradores/mixins.py:177-179` |
| Conta ligada a outra pessoa | O alcance muda para os postos do novo dono da conta. A ligação anterior encerrada perde efeito imediatamente. `app/colaboradores/services/estrutura.py:325-384` |
| Conta passa a ser login pessoal | Recusar o alcance de gestão por estar fora da elegibilidade da conta. `app/colaboradores/services/estrutura.py:310-317` |
| Comando de manutenção acrescentando grupo administrativo | Excluir limitados do comando que associa staff ao grupo administrativo. A proteção da leitura permanece obrigatória. `app/core/management/commands/setup_grupos.py:15-17` |

**Alerta:** a ficha de usuários mostra o perfil limitado, as permissões efetivas e eventual incompatibilidade com setor ou superusuário. A pessoa que administra usuários recebe também a recusa no momento da tentativa. `app/core/views_usuarios.py:139-212`, `app/templates/core/config/_ficha_usuario.html:33-79`

Na Gestão de Campo, a linha da conta informa eventual perda de elegibilidade. A forma final depende da CAMPO-PAGINA-UNICA em cópia [nao verificado]. `app/docs/LEIS.md:766`

### A permissão de escrita de escala

Recomendo fechar `editar_escalas` para este perfil nesta fatia. Essa ação alcança portas adicionais às 12 anteriormente contratadas.

| Porta adicional | O que permite |
|---|---|
| Vínculo de escala | Vincular pessoa por ID. `app/colaboradores/views.py:494-523` |
| Calendário do vínculo | Trocar calendário. `app/colaboradores/views.py:242-271` |
| Feriado vira trabalho | Alterar o dia de pessoa arbitrária. `app/ponto/views.py:3711-3745` |
| Cópia de escala | Copiar definição global. `app/escala/views.py:375-386` |
| Wizard e calendário | Criar e editar definições compartilhadas. `app/escala/views_wizard.py:64-91,136-176,225-254` |

A própria ação `ver_escalas` abre a busca de modelos globais em `/escala/escalas/buscar/`. Recomendo fechá-la ao limitado nesta fatia, além do fechamento da consulta geral da IA já contratado na fatia 1. `app/escala/views.py:419-464`, `app/core/ia_acoes.py:34-37`

## 4. QUEM MAIS LÊ

### Respostas atuais que precisam ser preservadas

| Perfil atual | Competências e visibilidade |
|---|---|
| DP/RH | Competências de setores, incluindo aliases. Todos os colaboradores e postos ativos. `app/colaboradores/mixins.py:126-151,210-212,248-249` |
| Gerência regional | Postos ativos e pessoas desses postos. `app/colaboradores/mixins.py:210-212,258-260` |
| Admin | Perfil `admin_ti`, todos os colaboradores, postos ativos e ações pelo passe vigente. `app/colaboradores/mixins.py:163-164,210-212,248-249,329-333` |
| Supervisã

[truncado em 20000 de 31205 caracteres]

## 26/12 20:08 · sessao 2edd925cb612 · - · - · origem=Ronald (tmux)

## Perfil e juízes

- Persistir o perfil próprio `supervisor_posto_gestao` por conta `auth.User`, independente de grupos e da ligação com a pessoa. A relação guarda somente o perfil. O cadastro atual deriva grupos na criação, sem guardar o perfil escolhido. `app/core/views_usuarios.py:35-59,262-305`
- O perfil limitado prevalece sobre superusuário, setores, perfil pessoal e fallback DP. `competencias_do_user` retorna conjunto vazio antes da consulta de grupos. `tem_perfil` e `tem_acao` devem respeitar essa precedência. `app/colaboradores/mixins.py:126-179,184-197,322-333`
- `get_postos_visiveis` usa uma função comum para os dois perfis de supervisor, baseada em `estrutura.donos_dos_postos`. A conta de gestão resolve a pessoa por `ligacoes_vivas`, enquanto o login pessoal de supervisor resolve por `user.colaborador`. O dono efetivo é o vínculo válido mais recente, excluídos desligados. `app/colaboradores/services/estrutura.py:146-162,310-323`, `app/colaboradores/mixins.py:200-236`
- `get_colaboradores_visiveis` retorna pessoas dos postos resultantes, vazio sem posto ou ligação válida. DP, gerência, admin e supervisão atual conservam os ramos existentes. `app/colaboradores/mixins.py:238-265`
- **Atenção:** `editar_escalas` também abre gravações fora das 12 portas, incluindo vínculo, troca de calendário e feriado vira trabalho. Recomendo somente `ver_escalas` explicitamente concedida após ambas as fatias, mantendo escrita fechada. `app/colaboradores/views.py:242-271,494-523`, `app/ponto/views.py:3711-3745`, `app/escala/views.py:375-386`

## Leitores

| Leitor efetivo | Tratamento |
|---|---|
| `app/colaboradores/mixins.py:209,247` | Mudam os juízes para limitado. Preservam universos anteriores. |
| `app/core/views.py:173,227` | Muda o encaminhamento do dashboard limitado antes da agregação global. |
| `app/core/views.py:352` | Retorno descartado. O juiz de postos é consumido na linha 356. |
| `app/chamados/models.py:146,164` | Preserva transições e exceções [nome]. Bloqueia limitado antes da operação. |
| `app/chamados/services/trilha_reabertura.py:40` | Preserva validação de usuário vigente, ação, departamento e transição. |
| `app/colaboradores/views.py:492,523` | Preserva julgamento do vínculo dos perfis existentes. Fecha limitado. |
| `app/escala/regua_defesa.py:311` | Preserva julgamento de realocação existente. |
| `app/core/views_ia.py:981` | Preserva prévia existente. IA geral fechada para limitado. |
| `app/colaboradores/services/troca_pelo_chat.py:72` | Preserva confirmação existente. |
| `app/colaboradores/mixins.py:193` | Leitor de competências. Muda para excluir passe super do limitado. |
| `app/chamados/utils.py:59` | Leitor de competências. Muda porque o conjunto vazio hoje permite ação geral, inclusive por `gestor_geral` nas linhas 47–65. |

As respostas atuais são preservadas conforme `app/colaboradores/mixins.py:75-83,110-179,200-265`. Os comentários do smoke em `app/chamados/management/commands/smoke_chamados.py:72,164` não são chamadas.

## Conta antiga e acessos laterais

- Estender a ficha existente `/configuracoes/usuarios-ad/ficha/<uid>/acao/`, com ação POST própria, confirmação de ampliação, gate `gerir_usuarios`, proibição de alterar o próprio perfil e preservação da exigência superusuário para Chefe/[nome]. `app/core/urls.py:91`, `app/core/views_usuarios.py:16-17,35-42,277-280,324-354`
- Conversão e reversão explícitas, com efeito e trilha atômicos. Registrar quem, quando, motivo, antes/depois do perfil, grupos, permissões e superusuário pelo escritor existente, em modo estrito. `app/core/credenciais.py:40-44`, `app/core/observ.py:94-110`, `app/core/models.py:295-305`
- Recusar setor incompatível, concessão superusuário e permissões laterais. Defender limitado mesmo se grupo/flag entrar pelo Admin. A ficha de usuário deve apresentar as permissões efetivas e avisar o gestor de conflitos. `app/core/views_usuarios.py:70-89,139-212`, `app/core/views_quadro.py:13-55`, `app/config/urls.py:24`
- Fechar também guardas superusuário diretas. `app/ponto/views_tipos_ausencia.py:20`, `app/ponto/views_motivos_retratacao.py:28`, `app/tenants/views.py:21`, `app/pautas/services.py:43-66,502`, `app/chamados/utils.py:47-65`
- A troca da pessoa ligada usa a porta existente e muda imediatamente o alcance do limitado, com trilha de encerramento e início. Contas amplas permanecem amplas. `app/core/views_supervisao_campo.py:163-170,198-211`, `app/colaboradores/services/estrutura.py:325-384`

## Registro sobre iPhone

`alterar_perfil` chama `credenciais.alterar_perfil`, que marca `is_staff=True` também para `supervisor_posto`. `app/colaboradores/views.py:1727-1739`, `app/core/credenciais.py:126-146`

O login web utiliza o helper que reconhece staff como gestão e recusa o User-Agent móvel, incluindo iPhone. A sessão já autenticada também recebe bloqueio 403. `app/core/views.py:44-59`, `app/api/login_helpers.py:78-99,153-172`, `app/core/middleware.py:281-287`

Perderia a entrada quem utiliza Safari/PWA iOS para bater ponto com o login pessoal promovido a Supervisor de Posto. Identidades `colNN` e quantidade [nao verificado]. `app/colaboradores/models.py:389-397,895-901`

## 26/12 20:07 · sessao f49b091d6b9e · - · - · origem=Ronald (tmux)

Censo da minha parte concluído. São **33 portas da equipe e sessão, mais duas APIs de autenticação sem vínculo pessoal**, todas recomendadas para fechamento no perfil limitado. As rotas, justificativas e referências foram enviadas ao agente principal.

Achados determinantes:

- Chamados deixa staff consultar qualquer pessoa e atribuir, responder e reabrir chamados, inclusive pelo passe de departamento vazio. `app/chamados/views.py:42-52`, `app/chamados/utils.py:51-65`
- Pautas admite leitura de qualquer departamento pela aba solicitada e revela nome e matrícula por ID. `app/pautas/services.py:345-373,446-453`
- SSE transmite identificadores e horários de batidas do tenant inteiro mediante sessão válida. `app/sse_server.py:31-45,60-95`, `app/ponto/realtime.py:24-43`
- A API de troca de senha emite JWT para administrador sem colaborador, e a API WebView pode gerar uma sessão pelo token. `app/api/views.py:2863-2932,2994-3023`, `app/core/views.py:1240-1278`
- As portas de mensageria exigem token próprio. `app/api/views_mensageria.py:33-39,104,2229`

Produção, implantação do SSE e acesso efetivo das contas reais [nao verificado]. Nenhum arquivo foi modificado.

## 26/12 20:06 · sessao 199b6e32a0e3 · - · - · origem=Ronald (tmux)

## Portas de equipe — 7 confirmadas, 0 abrem, 7 fecham

| Rota ou botão | O que mostra ou grava | Por que abre hoje | Limitada | Por quê |
|---|---|---|---|---|
| `/buscar/` | Busca de pessoas, postos e chamados | `is_staff` | Não abre | Busca geral sem juiz de postos. `app/core/views.py:90-106` |
| `/media/<path>` | Arquivos, selfies e anexos | `is_staff` autoriza qualquer caminho válido | Não abre | A autorização ignora o titular e o posto. `app/core/media_protegida.py:6-44` |
| Badge Chamados da navbar | Contagens globais de chamados registrados e a decidir | `is_staff` | Não abre | Os números revelam o universo geral. `app/core/context_processors.py:42-150`, `app/templates/base.html:170-177` |
| `/escala/cadastro-x-realidade/regua/<ec>/corroborar/` | Confirma erro cadastral | `_is_gestor` aceita staff | Não abre | Alteração sem recorte do vínculo. `app/escala/views.py:675-695`, `app/chamados/views.py:41-45` |
| `/escala/cadastro-x-realidade/regua/<ec>/realocar/` | Realoca vínculo | Mesmo guarda | Não abre | Alteração de pessoa e destino. `app/escala/views.py:675-708` |
| `/escala/cadastro-x-realidade/regua/colab/<cid>/aplicar-proposta/` | Aplica proposta de escala | Mesmo guarda | Não abre | A consulta delimita empresas, permitindo alcançar outros postos. `app/escala/views.py:710-744` |
| `/admin/`, inclusive URLs de modelos e autocomplete | Casca administrativa, cadastros e permissões | Staff entra na casca; permissões nativas determinam acesso aos modelos [nao verificado no código da dependência] | Não abre | Porta lateral de administração. `app/config/urls.py:24`, `app/core/admin.py:59-76` |

## Guardas RBAC, sem acesso de staff por si só

Todas as rotas abaixo devem continuar recusadas para o perfil limitado, pois exigem ação administrativa e permitem informação ou escrita geral. O passe sem ação é de superusuário ativo. `app/colaboradores/mixins.py:322-349`

- Configurações, hub: `app/core/views_config.py:31-37`.
- Feriados, listagem, formulário novo/editar, importar, excluir: `app/core/views_config.py:18-29,39-80,155-158,184-186`.
- Sindicatos, listagem e formulário: `app/core/views_config.py:209-216,260-262`.
- Aplicações de convenção, listagem e formulário: `app/core/views_config.py:372-374,389-391`.
- Parâmetros, leitura: `app/core/views_config.py:482-508`.
- Usuários AD, listagem, ficha do usuário, vínculo de setor, ficha de setor, criação de setor e usuário, ações na ficha de usuário e setor: `app/core/views_usuarios.py:92-122,147-205,216-260,262-321,323-393`.
- Matriz de permissões e toggle: `app/core/views_quadro.py:11-69`.
- Alternar superusuário, guarda explícito de super: `app/core/views_usuarios.py:69-88`.
- Gestão de Campo, página e histórico/PDF: `app/core/views_painel_campo.py:82-111,140-152`.
- Gestão de Campo, busca/lista e POST de atribuir, retirar, desfazer, ligar e desligar: `app/core/views_supervisao_campo.py:87-105,197-208`.

As rotas antigas de usuários e setores são redirecionamentos. `app/core/views_usuarios.py:20-32,64-66`, `app/core/views_setores.py:10-26`

## Menus e guardas indiretos

- Os links administrativos da navbar aparecem por staff mesmo quando a ação da rota falta. Devem refletir a autorização efetiva. `app/templates/base.html:126-266`.
- O botão Painel Situacional aparece por staff/superuser, mas a rota exige `ver_painel_situacional`. `app/templates/colaboradores/partials/botao_painel_situacional.html:2-4,31-33`, `app/colaboradores/views.py:2853`.
- O botão Pautas aparece por staff, com contador pessoal e departamental. Auditoria das rotas delegada ao outro explorador. `app/templates/base.html:287-300`, `app/pautas/context_processors.py:16-35`.
- `_staff` do Plano de Folgas é RBAC de escala. `app/escala/views_plano_folgas.py:25-37`.
- `competencias_do_user` deriva exclusivamente dos setores ativos e seus aliases; `get_perfil` cai em DP para staff sem setor/colaborador. `app/colaboradores/mixins.py:126-179`.
- O censo existente exclui API, admin, mídia, webview, só considera escrita e usa uma classificação textual dos guardas. Sua contagem requer banco e log. `app/core/portas_da_tela.py:3-6,22,85-94,130-145,155-187`.
- Dashboard de gestão exige `ver_dashboard_gestao`, já havendo dashboard supervisor por postos. Encaminhar o perfil limitado ao painel recortado quando autorizado e evitar o ramo global. `app/core/views.py:173-230,341-358`.



## 26/12 20:05 · sessao b1b83e563c1f · HAIKU-OPERADOR-PERGUNTA · verificador · origem=Code

RESUMO: bloqueia 5 | fila 6 | commit 3ace1572f4548649bdbb683d601639dac333c3eb | proximo: encerrar a obra, guardar o código e encaminhar EXAME-NOTURNO-SEM-VEREDITO em pouso próprio | onde: app/core/views_ia.py:965

## 1. Os seis da última volta

| Item | Veredito | Prova de produção | Teste pela porta | [nao verificado]
|---|---|---|---|
| B01 | **Curado em parte. Bloqueia.** | `app/core/views_ia.py:944-1002` | `app/core/tests/test_ia_catalogo_chat.py:186-320,725-776` |
| B02 | **Curado em parte. Bloqueia.** | `app/templates/core/_copiloto.html:144-164,228-252` | `app/core/tests/test_smoke_clique_ia_perguntar.py:218-252,284-383,406-443` |
| B04 | **Curado em parte. Bloqueia.** | `app/core/ia_catalogo.py:880,957,1020-1034` | `app/core/tests/test_ia_catalogo_arquivo.py:552-599` |
| B05 | **Curado conforme o item (4).** | `app/core/ia_catalogo.py:1128-1133` | `app/core/tests/test_ia_catalogo_arquivo.py:144-182` |
| B07 | **Curado em parte. Bloqueia.** | `app/core/intake.py:212-249` | `app/core/tests/test_ia_catalogo_chat.py:616-683` |
| B13 | **Curado conforme o item (7).** | `eval/juiz.py:252-262,311-318` | `eval/test_catalogo.py:96-105,138-143` |

Há um quinto bloqueio, pela terceira parte do item (8), entre resposta e arquivo de outros assuntos quando muda o dia. `app/core/ia_catalogo.py:1128-1133`.

Os contraexemplos abaixo são deduzidos pelos caminhos das portas de produção. Sua execução independente está [nao verificado].

## 2. B01 — Onde termina a escolha

**Classe: bloqueio pela primeira parte do item (8), cura incompleta do item (1), e pela terceira parte, integridade da pessoa consultada.**

### Contraexemplo 1 — O nome oferecido ainda pode chegar ao chat geral

Use os próprios candidatos do teste, Maria Silva e Maria Souza. Depois da oferta, Maria Souza perde visibilidade. O administrador responde: [nao verificado]

> Maria Souza, a segunda.

O normalizador produz `maria`, `souza`, `segunda`. A comparação exige que todas essas palavras ocorram no nome de um candidato. Nenhum candidato contém `segunda`. A função retorna `None` antes da conferência de permissões. `app/core/busca.py:63-64`; `app/core/views_ia.py:955-970`.

Sem ação anterior aberta, a pergunta chega a `_chamar_servico('/api/perguntar/', corpo)`. A mensageria recebe uma frase sem assunto reconhecido e segue pela rota geral. `app/core/views_ia.py:1038-1074`; `mensageria/nucleo/catalogo.py:169-191,245-257`; `mensageria/nucleo/views.py:145-153`.

É uma resposta de escolha com o nome completo oferecido e uma indicação ordinal, dentro da definição expressa do item (1) de x_1.

### Contraexemplo 2 — Escolher a pessoa errada

O próprio teste fornece candidatas chamadas Maria Souza e Maria Souza Lima. `app/core/tests/test_ia_catalogo_chat.py:231-240`.

Se a primeira perder visibilidade depois da oferta e o administrador responder `Maria Souza`, ambas as referências entram em `nominais`, porque a comparação é por conteúdo parcial. O filtro de visibilidade deixa somente Maria Souza Lima, que acaba selecionada como resultado único. `app/core/views_ia.py:960-967,976-998`; `app/core/busca.py:143-149`.

A resposta consulta a pessoa visível de nome mais longo, embora o administrador tenha escrito o nome completo da candidata que saiu do seu universo. A recusa exigida pelo caso de origem não acontece.

### Demais percursos

| Entrada | Destino |
|---|---|
| Número válido | Referência ofertada, cruzada com a visibilidade atual. `app/core/views_ia.py:976-981`. |
| Número positivo com sinal | O sinal é retirado antes da conversão. `app/core/views_ia.py:978-980`. |
| Zero, negativo ou fora da lista | Recusa pelo catálogo. `app/core/views_ia.py:978-991`. |
| CPF cru ou mascarado | Busca restrita às referências oferecidas e ainda visíveis. `app/core/views_ia.py:952-953,976-985`. |
| CPF de pessoa visível que não foi oferecida | Recusa. `app/core/views_ia.py:976-991`. |
| Nome parcial ou homônimo | Pode gerar nova escolha quando restam vários candidatos. `app/core/views_ia.py:965-998`; `app/core/ia_catalogo.py:1072-1115`. |
| Nome com acento ou caixa diferente | Normalização pelo leitor oficial. `app/core/busca.py:59-64`. |
| Ação explícita reconhecida | Limpa a pendência e segue pelo intake. `app/core/views_ia.py:1038-1069`. |
| Assunto novo | Segue o percurso anterior. `app/core/views_ia.py:969-970,1066-1074`. |

**Conferência manual do filtro sem mutante próprio.** `encontrados.filter(pk__in=nominais)` impede que a pesquisa posterior amplie o conjunto nominal para outro candidato anteriormente oferecido. O cruzamento é correto, mas não resolve a sobreposição de nomes do segundo contraexemplo. `app/core/views_ia.py:982-998`.

A lista `nomes` é guardada na pendência, que sai da sessão pelo `pop`. O pedido respondido conserva o nome cadastral e a referência escolhida, conforme o contrato. `app/core/views_ia.py:912-932,947`; `app/core/ia_catalogo.py:981-986,1137-1140`.

**Provas existentes:** os testes conferem as formas simples de escolha, perda de visibilidade, CPF externo, permissão anterior à busca e assunto novo. Os dois contraexemplos acima não estão cobertos. `app/core/tests/test_ia_catalogo_chat.py:186-320,573-589,725-776`.

**Destino:** encerrar pelo item (8) de x_1.

## 3. B02 — Histórico

**Classe: bloqueio pela primeira parte do item (8), cura incompleta do item (2), e pela segunda parte, retirada indevida de entrada do histórico.**

A pergunta volta a ser guardada ao enviar. Uma resposta `catalogo_` transitória provoca sua retirada, e os erros gerais do chat voltam a ser persistidos. `app/templates/core/_copiloto.html:228-252`.

### Dois botões na mesma página

O desconto do corte de 40 funciona dentro da mesma instância do painel. `guardar` desconta do índice pendente cada entrada eliminada pelo corte. As bolhas dos botões de proposta e validação passam pelo mesmo registrador. `app/templates/core/_copiloto.html:145-153,183-187,288,290-320`.

### Contraexemplo — Outra aba

1. O histórico contém 40 entradas.
2. A aba A envia uma consulta do catálogo, guardada no índice 39.
3. A aba B envia outra pergunta. O corte desloca a pergunta de A para o índice 38, mas o índice guardado em A continua 39.
4. A resposta do catálogo chega a A.

Se a pergunta de B tiver texto diferente, a consulta de A permanece indevidamente no armazenamento. Se tiver o mesmo texto, autor e cor, A retira a entrada de B. A igualdade entre os três campos não identifica uma instância da pergunta. `app/templates/core/_copiloto.html:142-164,232,247-249`.

Há ainda um efeito no histórico enviado à mensageria. Se outro botão intercalar uma bolha entre a escolha por CPF e sua resposta do catálogo, a máscara do CPF não é aplicada no turno seguinte, pois exige que a marca do catálogo esteja imediatamente depois da pergunta. O CPF pode seguir no histórico de uma nova pergunta geral. `app/templates/core/_copiloto.html:183-187,288`; `app/core/views_ia.py:92-108,1068-1074`; `mensageria/nucleo/copiloto.py:349-380`.

**Testes:** a retirada de uma pergunta com texto repetido está coberta, assim como a persistência durante a espera e após erro. A sonda usa somente uma página e quatro entradas iniciais. `app/core/tests/test_smoke_clique_ia_perguntar.py:327-383,406-443`; `app/core/tests/test_ia_catalogo_chat.py:404-426`.

**Destino:** encerrar pelo item (8) de x_1.

## 4. B04 — Auditoria do arquivo

**Classe: bloqueio pela primeira parte do item (8), cura incompleta do item (3).**

A diferença anterior no filtro cadastral foi corrigida. Na recusa parcial, `guardado=True` conserva o nome cadastral do posto, praça ou empresa, assim como na recusa total. `app/core/ia_catalogo.py:916-935,937-944,1020-1034`.

Permanece uma diferença nos parâmetros de um pedido válido que não escolheu colunas explicitamente.

| Recusa | Valor gravado em `colunas` |
|---|---|
| Perda de `ver_ausencias`, mantendo `ver_cadastro` | `null`. `app/core/ia_catalogo.py:880-889,1023-1034`. |
| Perda de todas as ações | `[]`. `app/core/ia_catalogo.py:910-913,951-957`. |

As duas portas chegam ao mesmo escritor estrito, mas entregam valores diferentes. `app/relatorios/views.py:1554-1573`; `app/core/ia_catalogo.py:891-907`.

O caso é alcançável pela consulta comum de ausências que utiliza as colunas padrão. O catálogo oferece PDF e CSV mesmo quando o pedido não especifica essas colunas. `app/core/ia_catalogo.py:795-803,1125-1127`.

O teste novo exige igualdade integral da auditoria, recusa antes do leitor e ausência de nome e CPF. Entretanto, sempre fornece `colunas=['dias']`, ocultando a diferença. `app/core/tests/test_ia_catalogo_arquivo.py:552-588`.

Quanto ao sigilo, o caminho de recusa conserva os parâmetros reconhecidos, referências vazias e motivos da recusa. A perda parcial de permissão antecede a leitura das ausências. `app/core/ia_catalogo.py:916-935,1023-1034`.

**Destino:** encerrar pelo item (8) de x_1.

## 5. B05 — Dia da conta

**Curado conforme o item (4) de x_1.**

O dia da resposta é guardado na sessão e chega ao leitor de ausências tanto com período explícito quanto sem período. Permissões e dados são buscados novamente no clique. `app/core/views_ia.py:918-923`; `app/relatorios/views.py:1551-1573`; `app/core/ia_catalogo.py:1028-1040,1128-1133`.

O teste pela porta real consulta em 26/12 e baixa os dois formatos em 27/12. Confere estas três contas. [nao verificado]

| Janela | Resposta e arquivo |
|---|---:|
| Histórico inteiro | 42 dias |
| Dezembro inteiro | 26 dias |
| Até 20/12 | 20 dias |

Confere também a declaração da data de referência, a linha do CSV, o conteúdo do PDF e a marca da consulta realizada no dia do clique. `app/core/tests/test_ia_catalogo_arquivo.py:144-182`.

A alteração desta volta é específica para ausência. O ramo de escala sem período foi preservado, e férias continua recebendo o dia do clique. `app/core/ia_catalogo.py:1128-1133`.

### Bloqueio adicional — Igualdade temporal nos demais arquivos

**Classe: bloqueio pela terceira parte do item (8), número igual na resposta e no arquivo.**

A escala com período explícito monta o resumo da escala vigente usando `hoje`. Como recebe o dia do clique, a distribuição de pessoas por escala pode mudar quando vira o dia, mesmo com os mesmos vínculos e o mesmo período solicitado. `app/core/ia_catalogo.py:360-369,396-397,429-444,1128-1133`.

Por exemplo, dois vínculos previamente cadastrados podem produzir duas pessoas na mesma escala em 26/12 e uma pessoa em cada escala em 27/12. O intervalo consultado permanece dezembro, mas a abertura do arquivo apresenta outra distribuição.

O conselho de férias apresenta problema equivalente. Um pedido de arquivo com início permitido em 25/01/2027 pode oferecer essa data em 26/12/2026 e devolver nenhuma opção quando baixado em 27/12, exclusivamente pelo deslocamento do aviso prévio de 30 dias. `app/ferias/situacao.py:57`; `app/core/ia_catalogo.py:614-628,631-654,1128-1133`.

O teste de escala atravessa a virada somente sem período. O teste de arquivo de conselho cobre ausência de sugestões, sem atravessar a virada. `app/core/tests/test_ia_catalogo_arquivo.py:337-348,448-461`.

A causa comum é a referência temporal diferente entre resposta e arquivo.

**Destino:** encerrar pelo item (8) de x_1.

## 6. B07 — Ação com anexo

**Classe: bloqueio pela primeira e pela segunda partes do item (8), cura incompleta do item (5) e regressão de ação anterior.**

As quatro formas de mencionar anexo são retiradas da análise de pedido de arquivo no intake e na mensageria. A matriz de testes cruza os verbos e gatilhos, incluindo caixa alta e acentos, e exercita uma amostra ampla por POST. `app/core/intake.py:212-229`; `mensageria/nucleo/catalogo.py:31-32,169-191`; `app/core/tests/test_ia_catalogo_chat.py:616-666`.

### Contraexemplo 1 — Pedido verdadeiro de relatório

> Troque a escala do João e me dê, por favor, um relatório de escalas, o arquivo está anexado.

Depois de retirar a menção ao anexo, a expressão de pedido exige que o verbo e o artigo precedam imediatamente `relatório`. A expressão de cortesia impede esse reconhecimento. O verbo `troque` permanece reconhecido, e a frase abre a ação. `app/core/intake.py:216-249`; `app/core/views_ia.py:316-336,1066-1069`.

O item (5) exige que esse pedido verdadeiro de relatório vença a ação.

### Contraexemplo 2 — Regressão mesmo sem anexo

> Troque a escala do João e me dê um relatório de HE.

O classificador do core agora reconhece o pedido de relatório independentemente do assunto. Na mensageria, a palavra `escala` aparece antes de `HE`, fazendo a frase cair no catálogo. O relatório efetivamente solicitado é de HE, assunto fora desta fatia. `app/core/intake.py:212-249`; `mensageria/nucleo/catalogo.py:22-32,43-48,176-191`.

Pelo predicado anterior apresentado em x_3, o verbo de ação anterior ao formato preservava o intake. A nova exceção amplia o desvio para além dos quatro assuntos permitidos.

### Provas dos dois classificadores

- O core testa os quatro anexos e os pedidos adicionais com expressões como `me dê um relatório`. `app/core/tests/test_ia_catalogo_chat.py:616-683`.
- A mensageria testa invariância das frases de suas duas listas e os percursos reais de relatório de escalas e consulta antiga de escala com anexo. `mensageria/nucleo/tests/test_catalogo.py:135-143,217-230`.
- A mudança de destino de “Relatório de escalas do Ponto Azul” é autorizada e está coberta. `mensageria/nucleo/tests/test_catalogo.py:217-224`.

A cobertura dos testes não alcança os dois contraexemplos acima. [nao verificado]

**Destino:** encerrar pelo item (8) de x_1.

## 7. B13 — Exame

**Curado conforme o item (7) de x_1.**

O exame agora rejeita valores decimais e booleanos no período, inclusive aninhados por assunto. A comparação posterior continua exigindo o período esperado. Isso resolve a igualdade indevida de `13.0` com `13` e de `True` com `1`. `eval/juiz.py:252-292`; `app/core/ia_catalogo.py:63-67`.

Uma pergunta antiga respondida com `catalogo=True`, mesmo sem pedido, recebe `pedido_errado` pelo caminho determinístico. `eval/juiz.py:311-318`.

Os testes cobrem os dois comportamentos, incluindo a ausência de chamada ao modelo julgador. `eval/test_catalogo.py:96-105,138-143`.

A nova validação de tipos aceita os formatos legítimos de período do core. O exame continua mais específico na forma esperada do pedido. Por exemplo, rejeita `colunas` adicionais que o core admite. Essa exigência já estava presente antes desta volta e está explicitamente testada. `eval/juiz.py:264-295`; `eval/test_catalogo.py:81-87`; `app/core/ia_catalogo.py:880-888`.

## 8. Regressão do chat anterior e contrato V2

A cópia fornecida não contém `.git`. A comparação independente integral com `07a8a401` está [nao verificado]. A comparação disponível utiliza as referências da base registradas em x_2 e o diff fornecido em x_3.

| Fronteira | Resultado |
|---|---|
| Histórico anterior e erro de conexão | Recuperados no percurso ordinário. Permanece a concorrência descrita em B02. `app/templates/core/_copiloto.html:228-252`. |
| Destino e ações anteriores | Permanecem os contraexemplos de B07. `app/core/intake.py:212-249`. |
| Permissão da consulta | Conferida antes dos leitores, com a ressalva do desempate B01. `app/core/ia_catalogo.py:1028-1040`. |
| Auditoria | Escritor estrito central. Permanece B04. `app/core/ia_catalogo.py:891-907`. |
| Resposta dos casos antigos do exame | Os 68 casos possuem teste de destino. Respostas do modelo real [nao verificado]. `eval/test_catalogo.py:38-56`. |

### Itens (3), (9), Proibido e Pronto

- **Permissão e integridade da pessoa:** B01 descumpre a entrega obrigatória. `app/core/views_ia.py:965-998`.
- **Número igual no arquivo:** B05 foi curado para ausências. Permanece o bloqueio temporal adicional descrito acima. `app/core/ia_catalogo.py:1128-1133`.
- **Dado de saúde:** a projeção apresenta tipo, duração, situação e existência de documento. O total separa aguardando documento e aguardando decisão. `app/core/ia_catalogo.py:180-188,252-254,293-296`.
- **Auditoria obrigatória:** a exceção de escrita propaga e impede a saída do arquivo. `app/core/observ.py:94-110`; `app/core/tests/test_ia_catalogo_arquivo.py:415-423`.
- **Modelo como intérprete do pedido:** a mensageria devolve a estrutura e o core executa a leitura. `mensageria/nucleo/catalogo.py:245-272`; `app/core/ia_catalogo.py:1012-1140`.
- **Quatro casos de origem, três combinações e tipo médico cadastrado:** provas presentes. `app/core/tests/test_ia_catalogo.py:78,99,186,704,825`; `app/core/tests/test_ia_catalogo_arquivo.py:473,512,532`.
- **Proibição de mudar ações anteriores e ampliar escopo:** descumprida em B07. `app/core/intake.py:212-249`.
- **Modelo, busca geral, `ponto/`, `folha/` e migrations:** x_3 e x_8 não apresentam alterações nesses sítios. Conferência independente de todo o diff desde a base [nao verificado].

Nenhuma exigência adicional de UI foi usada para ampliar os bloqueios definidos por x_1. `app/docs/LEIS-UI.md:12-54`; `CLAUDE.md:161-179`.

## 9. Testes e defeitos plantados [nao verificado]

As alterações dos testes de histórico são coerentes com a emenda expressa do item (2). A pergunta passou a ser exigida no armazenamento durante a espera, e o erro geral voltou a ser conferido. `app/core/tests/test_smoke_clique_ia_perguntar.py:218-252,320-325,406-443`.

As provas de arquivo foram fortalecidas quanto à virada do dia, perda parcial de permissão, igualdade da auditoria e proteção do dado pessoal. `app/core/tests/test_ia_catalogo_arquivo.py:144-182,552-599`.

| Defeitos | Avaliação |
|---|---|
| `n01` a `n07`, `a01`, `a02` | Correspondem às verificações de visibilidade, reconhecimento e precedência. Falta a sobreposição nominal e a escolha com indicação ordinal. `app/core/tests/test_ia_catalogo_chat.py:186-320,725-776`. |
| `n08`, `b09`, `b10` | Provam o filtro cadastral guardado. Falta o pedido sem `colunas`. `app/core/tests/test_ia_catalogo_arquivo.py:552-599`. |
| `n09`, `n10` | Provam corretamente a conta de ausência na virada. `app/core/tests/test_ia_catalogo_arquivo.py:144-182`. |
| `n11` a `n14` | Provam a matriz de anexos e a precedência nas expressões escolhidas. Falta pedido de relatório com expressão de cortesia e assunto externo. `app/core/tests/test_ia_catalogo_chat.py:616-683`. |
| `n15` a `n19` | Provam persistência, retirada, texto repetido e erro de conexão. Falta armazenamento compartilhado entre abas. `app/core/tests/test_smoke_clique_ia_perguntar.py:218-252,327-443`. |
| Mutantes novos do exame | As asserções correspondem às falhas pretendidas. `eval/test_catalogo.py:96-105,138-143`. |

**Um mutante antigo perdeu sua interpretação original.** `a09_demora_fica_no_navegador` retira a marca transitória de `demorou`. Pela regra nova da interface, a demora fica no histórico com ou sem essa marca. O mutante continua morrendo pelas asserções do envelope, conforme x_5, mas já não demonstra a propriedade indicada pelo seu nome. `app/templates/core/_copiloto.html:247-251`; `app/core/tests/test_smoke_clique_ia_perguntar.py:421-432`. Vai para a lista.

Os resultados de execução são os informados em x_5 e no enunciado. O RED, o recorte, os 66 defeitos e a suite anterior à correção de forma estão registrados no material entregue. Execução e placares integrais independentes [nao verificado]. [nao verificado]

## 10. Conserto de forma

**Sem bloqueio identificado.**

- `views_ia` já carregava `ia_catalogo`, que por sua vez já importava `core.intake`. A nova referência pelo módulo mantém o acesso aos mesmos objetos. `app/core/views_ia.py:28,528-534,906-943`; `app/core/ia_catalogo.py:17-20`.
- O import de `ia_catalogo` em `relatorios.views` não apresenta retorno direto para esse módulo pelo conjunto de dependências examinado. A URL já importa `views_ia` e o leitor de arquivo. `app/relatorios/views.py:15`; `app/core/urls.py:15-20`; `app/core/ia_catalogo.py:15-32`.
- Os mocks relevantes continuam substituindo os objetos utilizados pelo caminho novo. `app/core/tests/test_ia_catalogo_chat.py:595,705,725-752`; `app/core/test

[truncado em 20000 de 22299 caracteres]

## 26/12 20:04 · sessao b74cfe6c2bf5 · GESTAO-DE-CAMPO-PAGINA-UNICA · construtor · origem=Code

RESUMO: verde | proximo: Code conferir RED-CERTO, mutantes e suite [nao verificado] | onde: app/core/tests/test_supervisao_campo.py:235

- **m_menor_prioridade** — `test_perfil_livre_e_ligado_vem_das_competencias_dos_setores_ativos`: `assertEqual` confere o perfil principal escrito literalmente. Trocar `max` por `min` deve falhar no caso DP+TI. `app/core/tests/test_supervisao_campo.py:269`.
- **m_quadro_sem_equipe** — `test_uma_equipe_alimenta_os_postos_as_pracas_e_a_carga_do_supervisor`: `assertRegex` confere 2 pessoas, 0 pessoas e 1 pessoa por `data-posto`. Trocar `linha.equipe` por `linha.posto.pessoas` deve falhar. `app/core/tests/test_painel_campo_postos.py:87`.
- **m_competencia_de_todos** — `test_competencias_por_usuario_devolve_so_as_contas_pedidas`: `assertEqual` exige exatamente o dicionário da conta solicitada. Retirar o filtro por conta e usar `defaultdict` deve falhar. `app/core/tests/test_supervisao_campo.py:297`.
- **m_historico_carrega_equipe** — `test_lista_e_busca_leem_donos_sem_carregar_equipe_nem_turno`: `equipes.assert_not_called()` abrange também o Histórico. Forçar `com_equipe=True` deve falhar. `app/core/tests/test_supervisao_campo.py:309`.

LEI-AKITA: origem=app/colaboradores/mixins.py:110, app/core/views_painel_campo.py:76; testemunha=app/templates/core/partials/_supervisores_quadros.html:66; RED=quatro mutantes descritos [nao verificado]; quem-mais-le=app/core/views_supervisao_campo.py:43,65; juizes novos=0; padrao=Single Source of Truth.

## 26/12 20:03 · sessao 15ab75803fee · CENTRAL-DE-ACAO-GAVETA · construtor · origem=Code

RESUMO: verde | proximo: Code rodar recorte de 251 testes e mutantes | onde: app/core/tests/test_smoke_resolver_portas.py:526

- Folga coletiva: renomeado `fim` para `fimLista`, preservando as asserções (app/core/tests/test_smoke_resolver_portas.py:526).
- Responder e encerrar: publica o veredito antes do retorno (app/core/tests/test_smoke_resolver_portas.py:714).
- Cobrar: simula push aceito na fronteira da view e exige um envio aceito por casca (app/core/tests/test_smoke_resolver_portas.py:762).
- Varredura: o outro `const fim` está protegido pelo escopo do laço (:486). O `return` da :428 pertence à navegação entre páginas.
- Nenhuma das três armadilhas encontrada em app/core/tests/test_smoke_drawer_resposta_atrasada.py:16.
- Sintaxe validada e as duas falhas JavaScript reproduzidas e corrigidas com DOM simulado (:526, :714). Recorte Chromium [nao verificado].
- Mutantes para o Code: remover `preencherFim(fim)` em app/templates/chamados/partials/_js_resolver.html:26, apagar o registro de reenvio incerto na :408 e retirar a recusa diária em app/chamados/views_cobrar.py:49. Execução [nao verificado].

LEI-AKITA: origem=app/core/tests/test_smoke_resolver_portas.py:526,714,762; testemunha=app/chamados/views_cobrar.py:49; RED=pista x_2; quem-mais-le=app/core/tests/test_smoke_drawer_resposta_atrasada.py:12; juizes novos=0; padrao=n/a (instrumento).

## 26/12 20:03 · sessao 69a454801720 · CRON-NAO-CABE-SOMBRA-155-MIN · verificador · origem=Code

RESUMO: vermelho | divergencias 1 | observacoes 16 | proximo: Ronald decidir a colisao pre_fechamento/health_crawl; leitura da (b) segue | onde: app/chamados/tests/test_contract_crons.py:372
ITENS: 1 vermelho | 2 verde | 3 verde | 4 verde | 5 verde [nao verificado]

### DIVERGENCIA

- **D1 — Item (1) e Pronto.** O aval manda que “o pre_fechamento e tudo o que vem depois ficam onde estao”. Pela duração de x_2, `pre_fechamento` começa 05:35 e termina 05:38:34, invadindo `health_crawl` em 34 segundos. O B6 exige `assertEqual(len(viol), 0)`, sem tolerância de sobreposição. A colisão precede a mudança proposta, mas impede cumprir a suite verde. Requer decisão do Ronald sobre o vizinho. `app/config/crons.py:443,447`; `app/chamados/tests/test_contract_crons.py:354-373`.

### OBSERVACAO

1. **Conta da sombra:** 13.708 s = 229 min arredondados. 00:13 + 229 + 2 = 04:04. Com backup às 04:25, sobram 21 min e o corredor útil passa a 250 min. A derivação aceita. `app/config/crons.py:269-305`.

2. **Os cinco horários cabem entre si**, pelas durações fornecidas em x_2.

   | Cron | Início | Fim orçado |
   |---|---|---|
   | Backup | 04:25 | 04:25:32 |
   | Check | 04:30 | 04:30:30 |
   | Métricas | 04:32 | 04:32:30 |
   | Scores | 04:34 | 04:40:10 |
   | Reload | 04:41 | 04:41:30 |

   A simulação em memória, com as demais durações da cópia, encontrou somente D1. `app/config/orcamento_cron.py:67-112`.

3. **Crons recorrentes:** backup coincide com `fabrica_estado` e */5; check com */5, */10, */15 e */30; scores atravessam 04:40, inclusive `fechar_cobranca_com_lastro`. Os crons de minuto correm durante todos eles. O B6 exclui horários com asterisco ou passos no minuto/hora. Essas coincidências não reprovam o selo. `app/config/orcamento_cron.py:67-81`; `app/config/crons.py:397-433,781`.

4. **Ordem e dependências:** backup, check e reload são `infra`; métricas, scores e exame são `madrugada`. O estágio permanece anterior à grade. Nenhuma entrada declara dependência dos seis processos remanejados. `app/config/crons.py:309-359,435-467,639`; `app/chamados/tests/test_contract_crons.py:87-100,288-309`.

5. **Exame noturno:** piso mínimo 04:42, pois o reload termina orçado 04:41:30. O corredor útil é 51 min. A derivação continua dando 05:02, com término 05:32:02 e tolerância até 05:34:02. Portanto cabe e, com a medida atual, sua linha instalada continua igual. `app/config/crons.py:291-305,636-640`.

6. **PISO_DEPOIS_DO_DUMP:** 04:05 é argumento padrão ainda usado pelos testes; os dois derivados reais informam piso próprio. Acertar sua semântica e preservar as janelas fabricadas dos testes. `app/config/crons.py:190,269,385,639`; `app/chamados/tests/test_cron_longo_sai_da_medida.py:144-169`.

7. **Carimbos e corrente:** `cron_run.sh` carimba por nome, empresa e dia em rc 0/2. A corrente espera o arquivo do cartório, com prazo derivado da raiz às 06:27/07:10/07:22. Métricas e scores conservam sua ordem no bloco da sombra. `bin/cron_run.sh:15-26`; `bin/encadeado.sh:85-107`; `app/config/crons.py:671,2049-2093`.

8. **Travas e scripts:** `bin/trava.sh:28-36` fecha inclusive 04:45, reabrindo às 04:46. O reload cabe antes disso. `bin/deploy.sh:127-149,193-196` dispensa a antiga janela de auth e mantém os demais portões. `bin/sombra.sh:327-343` faz dump próprio no cron; o `--refazer` avulso passa a encontrar o backup do dia mais tarde.

9. **Medidor:** `bin/crons_duracao.py:43-64,98-118` lê os horários instalados. Após a troca, as amostras dos cinco horários antigos saem do filtro; a medida anterior permanece até haver amostra válida nova. Nenhuma alteração funcional em `bin/` foi demonstrada necessária por esse deslocamento.

10. **Vigias:** o placar das 08:40 lê a grade declarada e cobra ausência após 30 min; seus prazos acompanham os horários novos. O vigia de quebra lê rc e janela de 26 h. Hoje, a falha de render também derruba `pipeline_placar`; `placar_code.sh` pode contar zero divergências porque procura somente linhas `>`/`<`. `app/core/management/commands/pipeline_placar.py:16,40-53,112-145`; `app/core/services/crons_quebrados.py:24-48`; `bin/placar_code.sh:37-39`.

11. **Item (2):** atualizar também os selos com literais de check e reload, além dos documentos e testes do derivador. O selo B6 atual exige zero invasões; os dois minutos pertencem à derivação. `app/core/tests/test_cron_mede_as_0405.py:15-20`; `app/core/tests/test_contract_reciclagem.py:74-80`; `app/core/tests/test_crons_na_documentacao.py:53-85`.

12. **Item (3):** `install --seco` imprime o diff e sai antes da instalação. O install efetivo salva o crontab anterior e substitui-o integralmente pelo render; recusa falha de render, leitura ou instalação. A conferência das linhas adicionais é responsabilidade da sessão que instala após o deploy. `bin/crons.sh:18-40`; `.claude/skills/raias-e-pouso/SKILL.md:46-49`.

13. **Janela da ESMERIL:** da largada da suite até o pouso, somente `app/docs/` entra na main, por até três horas; não abre depois de 20:30. A grade deve aguardar sua janela terminar, conforme o aval. O deploy agendado avulso usa `/etc/cron.d` e arquivo `.done`, independentemente do crontab do usuário. `app/docs/CORTES.md:2288-2292`; `bin/deploy_agendado.sh:49-81`.

14. **QUEM E COMO — carona:** corte literal para diff restrito a `app/`, sem arquivo em comum. Uma árvore reunindo os dois diffs antes da suite, uma inteira e bateria sobre essa árvore, leitura final de cada obra, comparação antes do merge e separação se vermelho. Teto de espera de 30 min. Classificar mão única pelo diff conjunto; APROVA-DIFF de cada obra quando o portão exigir. Instrumento em `bin/` conserva pouso próprio. `.claude/skills/raias-e-pouso/SKILL.md:36-49`; `.claude/skills/codex-e-agentes/SKILL.md:28-34`; `bin/mao_unica.py:254-293`.

15. **Item (4):** pelos números fornecidos, crescimento de 1.358 s em 11 noites = 123 s/noite. O teto antes da folga é 166min40s: aproximadamente sete dias restantes. A leitura cabe em vaga sem passo da precedência, respeitando as cotas e a janela da ESMERIL; construção futura exige decisão e teto. `app/docs/CORTES.md:999-1004,1678-1683,2289-2291`; `CLAUDE.md:255-283`.

16. **Item (5), Proibido e Pronto:** estimativa do Haiku é permitida, sem abrir obra nem propor lei. RED, volta intermediária, verificador, inteira, bateria e leitura final continuam devidos, inclusive o checador de import tardio. A primeira madrugada medida satisfaz a exigência de efeito real do cron. `app/docs/LEIS.md:140`; `CLAUDE.md:22,150-154,331`; `app/docs/CORTES.md:2342-2347`; `.claude/skills/raias-e-pouso/SKILL.md:67-72`.

### NAO VERIFICADO

- Cópia externa do backup, horários de serviços externos e durações vigentes dos demais crons. Os scripts encontrados fazem backup e retenção locais. `scripts/backup_all.sh:5-8`; `scripts/backup_tenant.sh:7-18`.
- Diff integral do crontab instalado, impacto efetivo de 0 colabs/0 min, capacidade simultânea da VM, tempos por etapa do ensaio e estimativa numérica dos casos adicionais do Haiku. [nao verificado]
- Registro do aval das 19:40 e BACKLOG atualizado às 19:37 na cópia. A linha anterior existe em `app/docs/BACKLOG.md:890`; a atualização está no anexo fornecido. [nao verificado]

## 26/12 20:02 · sessao faa39c7376e5 · ESCOPO-POR-BASE · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 12 | proximo: registrar conferencia e ler contrato da fatia 2 em vaga livre | onde: app/docs/BACKLOG.md:2946
ITENS: 1 verde | 2 verde | 3 verde | 4 verde | 5 verde [nao verificado]

### DIVERGENCIA

Nenhuma regra viva encontrada que seja contrariada sem dispensa expressa. A decisão de escopo e ordem tem força de corte Ronald (CLAUDE.md:211-215).

### OBSERVACAO

1. **Item (1).** As 12 portas de escala pertencem à ESCOPO-POR-BASE. A 13ª fecha a consulta geral da IA, cujo acesso hoje é concedido pela união das ações. Preservar o catálogo recortado do Haiku e a responsabilidade da IA-DOMINIO-POR-FERRAMENTA. (app/docs/BACKLOG.md:2946,3067,832; app/core/ia_acoes.py:63-69; app/docs/CORTES.md:2116)

2. **Item (2).** Perfil próprio e proibição de juiz novo são compatíveis. O perfil limitado deve ter precedência no `get_perfil`, o `get_postos_visiveis` deve consumir a ligação viva e os postos efetivos da pessoa, e `get_colaboradores_visiveis` deve consumir esse mesmo universo. A autorização por ação continua em `tem_acao`. (app/colaboradores/mixins.py:154-179,200-265,322-332)

3. **Item (2) × Gestão de Campo.** Compatível com o corte que exige conta válida para receber posto, recusa desligamento de conta enquanto houver postos e permite troca atômica. A troca deve fazer a conta limitada antiga perder o alcance e a nova ler os postos atuais, conforme seu próprio perfil. (app/docs/CORTES.md:2213; app/colaboradores/models.py:670-690)

4. **Item (3), fatos do código.**
   - **(a) Confere.** Conta de gestão sem colaborador recebe recusa no app com `X-Hasner-Client` e no navegador com UA móvel. (app/api/login_helpers.py:153-163)
   - **(b) Confere**, para staff sem setor ativo, sem perfil de colaborador e sem superusuário. Cai em `dp_rh`. (app/colaboradores/mixins.py:154-179)
   - **(c) Confere parcialmente.** Setor DP, RH e outras competências amplas abrem todo o universo; setor de supervisão abre as empresas vinculadas. A competência de maior prioridade vence. (app/colaboradores/mixins.py:59-71,110-123,209-220,247-257)
   - **(d) Confere.** O perfil é escolhido na criação. A ficha existente permite alterar setores, dados, senha e situação. (app/core/views_usuarios.py:119,191-212,262-305,324-353)
   - **(e) Confere.** `alterar_perfil` marca `supervisor_posto` como staff, e o login móvel recusa staff. (app/core/credenciais.py:126-146; app/api/login_helpers.py:88-99,169-173)

5. **Item (3), contrato da fatia 2.** Deve incluir também os caminhos que aceitam staff independentemente das permissões RBAC. As três portas laterais de escala já identificadas no contrato ilustram o risco. (app/chamados/views.py:42-45; app/escala/views.py:675-744)

6. **Item (4).** Registrar a fatia 3 preserva o produto originalmente aprovado: bases com várias praças, entrada automática de posto e vínculo pela UI. (app/docs/PROMPTS.md:3417; app/docs/BACKLOG.md:2946)

7. **Item (5).** A ordem coincide com o RELATO e os três PROXIMO fornecidos em x_4. A trava antiga da ACORDA está superada pelo corte fornecido em x_2. Nenhuma outra posição específica da ESCOPO-POR-BASE foi encontrada na ordem registrada da cópia. (app/docs/BACKLOG.md:8,2946; anexo x_4, RELATO:24410-24435)

8. **Leitura em vaga livre.** Permitida, respeitada a precedência das obras com passo andável e a condição de ausência de bateria de host na VM. As moratórias de ferramenta e lei não impedem este contrato de produto em leitura. (app/docs/CORTES.md:961,1001; app/docs/PROMPTS.md:3502,3870; app/docs/LEIS.md:140)

9. **QUEM E COMO.** Codex construtor, RED, mutante, verificador, inteira e opus final são compatíveis com o rito. O censo de leitores e escritores e a volta intermediária também continuam exigíveis. (CLAUDE.md:150-154,175-178,326-332; .claude/skills/cura-e-selos/SKILL.md:31-57)

10. **Proibido.** Preservar os perfis amplos, reutilizar os juízes e manter motor, folha e batida fora do escopo respeita as zonas invioláveis. O problema do login móvel fica registrado, conforme solicitado. (CLAUDE.md:11-15,74-76,122-136; app/docs/BACKLOG.md:3061)

11. **Pronto.** Além da medida antes/depois e do navegador real, a casa exige RED pela asserção correta, fronteiras adversariais, censo de consumidores, commit com LEI-AKITA e suite verde na árvore que pousa. Ações de gravação críticas exigem trilha. (CLAUDE.md:22-30,62-70,175-178; app/docs/PROMPTS.md:3225; .claude/skills/raias-e-pouso/SKILL.md:41-49)

12. **Prova de permissão.** Conferir identidade, ausência de vínculo, posto retirado, endereço direto, gravação forjada, busca e contagens. O contador e a lista devem consumir o mesmo universo, e tela e ação devem consultar a mesma autoridade. (app/docs/LEIS-UI.md:12-29,39-49)

### NAO VERIFICADO

- Registro dos avais das 19:10 e 19:30 na cópia, recibo da conferência e marcação efetiva do PAREI como RESPONDIDA. [nao verificado]
- A medida registrada de 26 contas e zero exposição excedente vale para `ver_escalas`; exposição nas demais portas, os 594 colaboradores e os demais números de produção não foram aferidos independentemente. (app/docs/BACKLOG.md:3067) [nao verificado]
- Existência de vínculos duplicados, desligados ou inválidos em produção que possam alterar o universo dos juízes ao adotar o dono efetivo. (app/colaboradores/services/estrutura.py:146-161) [nao verificado]

## 26/12 20:01 · sessao cb8f7c794fcf · EC141-JORNADA-42H-1012-1110 · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED-CERTO, mutantes e suite | onde: app/core/services/carga_semanal.py:86

- Recadastro considera apenas duplicatas ativas (`app/core/services/carga_semanal.py:86`). Nova vigência recebe trilha própria.
- Cinco imports tardios subiram ao topo (`app/core/regua_cct.py:41`, `app/core/views_config.py:12`).
- Selo de imports contra `252703fe`: 5 acusações antes, 0 depois (`bin/import_tardio_contra_o_ar.py:150`).
- Mutante 1 — retirar `ativo=True`. RED esperado na comparação dos IDs e na contagem das linhas pela tela (`app/core/tests/test_carga_semanal.py:421`, `:455`).
- Mutante 2 — restaurar individualmente cada import tardio. O selo acima acusa o símbolo novo.
- Ciclo direto descartado por leitura (`app/core/models.py:1-5`). Inicialização Django, RED funcional, mutantes e suite [nao verificado].

LEI-AKITA: origem=cadastrar, testemunha=regua_para e lista_cargas_semanais, RED=app/core/tests/test_carga_semanal.py:413,441, quem-mais-le=app/core/regua_cct.py:390 e app/core/views_config.py:475, juizes novos=0, padrao=idempotencia pela chave do fato (app/docs/GLOSSARIO.md:30).

## 26/12 20:00 · sessao f93cbc2d1780 · CHAMADO-INTERNO-NA-GAVETA-DO-COLAB · construtor · origem=Code

RESUMO: verde | proximo: Code conferir RED, mutantes e suite | onde: app/colaboradores/tests/test_ui_painel_mostra_o_app.py:74

- `test_RED_projecao_preserva_listas_e_contrato_nos_tres_casos`: dublê corrigido, chamadas ao universo e ao filtro conferidas, demais asserções preservadas. app/colaboradores/tests/test_ui_painel_mostra_o_app.py:94
- `test_E3_alvos_movidos_continuam_morrendo_por_assertion`: mantido integralmente. O alvo `vermelho_autor_errado` permanece em app/chamados/services/pergunta_no_app.py:149. Morte dos três mutantes por asserção [nao verificado].

Mutante: trocar `autor_tipo='dp_rh'` por `autor_tipo='colaborador'`. A asserção da linha 108 deve pegá-lo. app/chamados/tests/e3_mutantes.py:89

Sintaxe conferida em memória. Somente o arquivo autorizado foi alterado. Suite pendente [nao verificado]. [nao verificado]

LEI-AKITA: origem=app/chamados/services/janela_colab.py:49, testemunha=app/chamados/services/pergunta_no_app.py:146, RED=app/colaboradores/tests/test_ui_painel_mostra_o_app.py:74, quem-mais-le=app/api/views.py:324+app/api/views_core.py:310+app/core/views.py:254+app/colaboradores/views.py:1170, juizes novos=0, padrao=Single Source of Truth.

## 26/12 19:20 · sessao 29cdc5ac9c10 · GESTAO-DE-CAMPO-PAGINA-UNICA · construtor · origem=Code

RESUMO: verde | bloqueia 0 | proximo: Code certificar RED-CERTO, mutantes e suite | onde: app/core/views_supervisao_campo.py:43

## Lote 2 de 5 — Decisões

- Corrigidas as duas provas de ordenação das travas com um auxiliar compartilhado que aceita a ordenação nominal e a posicional pelo ID. `app/colaboradores/tests/test_ligacao_conta.py:26,445` e `app/colaboradores/tests/test_porta_posto_supervisor.py:164`.
- Carga única de postos, empresas, donos, equipe, turno e nomes. Retirada a anotação independente de pessoas. `app/core/views_supervisao_campo.py:24-51`.
- Totais por praça e supervisor derivados da mesma equipe. `app/core/views_supervisao_campo.py:55,85`.
- Lista da gaveta e busca de colaboradores mantêm a leitura leve. `app/core/views_supervisao_campo.py:140,153`.
- Competências dos setores ativos consultadas em lote, preservando aliases e cache por request. `app/colaboradores/mixins.py:110,132`.
- Contas livres e vinculadas recebem perfil pela mesma função. `app/core/views_supervisao_campo.py:64,101,121`.
- Busca inclui a praça e preserva os nomes dos colaboradores em linhas separadas. `app/core/views_supervisao_campo.py:37`.
- Exibição atual da empresa no quadro Supervisores preservada pelo template. `app/templates/core/partials/_supervisores_quadros.html:65`.

## RED-CERTO — Defeitos a plantar

| Mutante | Teste que deve reprová-lo | [nao verificado]
|---|---|
| Reintroduzir o `Count` independente | `app/core/tests/test_painel_campo_postos.py:56` |
| Carregar a equipe duas vezes | Mesmo teste, linha 68 | [nao verificado]
| Excluir posto vazio | Mesmo teste, linha 75 | [nao verificado]
| Incluir afastado ou desligado | Mesmo teste, linha 75 | [nao verificado]
| Contar toda equipe como em turno | Mesmo teste, linha 75 | [nao verificado]
| Calcular incorretamente o total por praça | Mesmo teste, linha 90 | [nao verificado]
| Calcular incorretamente a carga do supervisor | Mesmo teste, linha 94 | [nao verificado]
| Omitir empresa de posto com nome único | `app/core/tests/test_supervisao_campo.py:224` |
| Exibir empresa em todos os postos dos quadros atuais | Mesmo teste, linha 232 | [nao verificado]
| Omitir o supervisor legado sem conta | `app/core/tests/test_supervisao_campo.py:235` |
| Omitir supervisor com conta sem posto | Mesmo teste | [nao verificado]
| Ignorar superusuário | Mesmo teste | [nao verificado]
| Repetir competência | Mesmo teste | [nao verificado]
| Incluir setor inativo | Mesmo teste | [nao verificado]
| Ignorar prioridade das competências | Mesmo teste | [nao verificado]
| Alterar aliases ou invalidar cache por request | Mesmo teste | [nao verificado]
| Omitir praça da busca | `app/core/tests/test_painel_campo_postos.py:105` |
| Juntar nomes de colaboradores | `app/core/tests/test_painel_campo_postos.py:114` |
| Carregar equipe na lista ou busca | `app/core/tests/test_supervisao_campo.py:287` |
| Consultar individualmente postos, pessoas ou contas | `app/core/tests/test_supervisao_campo.py:322` e `app/core/tests/test_painel_campo_postos.py:120` |

Execução do RED e dos mutantes **[nao verificado]**.

## Consultas por aba

Contagem por leitura estática do código, considerando postos, equipe e contas presentes.

| Aba | Antes | Depois |
|---|---:|---:|
| Postos | 9 | 10 |
| Supervisores | 7 | 14 |
| Histórico | 4 + H | 4 + H |
| Postos + Supervisores | 16 | 24 |

A abertura de Supervisores passa a carregar os dados completos em 14 consultas previstas, diante das 16 necessárias anteriormente para abrir as duas abas.

A equipe representa 5 consultas, com uma adicional quando houver geradora fora da janela carregada. H representa as consultas do Histórico, dependentes dos tipos de atos encontrados. `app/colaboradores/services/gaveta_posto.py:28`, `app/ponto/turnos.py:2408`, `app/escala/alimentacao.py:158`, `app/core/atos_de_gestao.py:599`.

Custos da autenticação, casca, execução SQL e latência **[nao verificado]**.

## Testes alterados [nao verificado]

- `app/colaboradores/tests/test_ligacao_conta.py:445`
- `app/colaboradores/tests/test_porta_posto_supervisor.py:164`
- `app/core/tests/test_supervisao_campo.py:224,235,287,322`
- `app/core/tests/test_painel_campo_postos.py:56,105,114`

Análise sintática por AST dos sete arquivos Python editados concluída. O auxiliar de ordenação foi conferido isoladamente com sete casos de aceitação e recusa. Certificação da suíte **[nao verificado]**. [nao verificado]

## Entrega ao lote 3

O contexto da página disponibiliza `postos`, `cargas`, `totais_pracas` e, na aba Supervisores, `contas` com seus perfis. Cada posto contém também `busca`, `equipe`, `em_turno` e `nomes`. `app/core/views_painel_campo.py:78-89`, `app/core/views_supervisao_campo.py:43`.

Quantidade atual de contas livres por perfil **[nao verificado]**.

LEI-AKITA: origem=app/core/views_supervisao_campo.py:43, testemunha=app/colaboradores/services/gaveta_posto.py:28 e app/colaboradores/mixins.py:110, RED=app/core/tests/test_painel_campo_postos.py:56 e app/core/tests/test_supervisao_campo.py:235, quem-mais-le=app/core/views_painel_campo.py:78 e app/chamados/utils.py:54, juizes novos=0, padrao=Single Source of Truth.

## 26/12 19:18 · sessao 46129347aefc · ESMERIL-DA-FABRICA · leitura · origem=Code

RESUMO: verde | obras 144 | vencidas 79 | so ordem 6 | proximo: corrigir travas vencidas na vez de cada obra e submeter as 6 de so ordem ao Ronald | onde: app/docs/PROMPTS.md:3677
TIPOS: VENCIDA 79 | ARQUIVO 6 | LEI 2 | PALAVRA 16 | OBRA 20 | PROVA 15 | SO-ORDEM 6

## 1. Travas das 144 obras

Datas conforme x_2, usando a data de escrita do PROXIMO quando a origem da trava é anterior ou indeterminada. [nao verificado: histórico integral dos PROXIMO e dos arquivos em logs/]

A-TELA-PARTE-2 | pouso da FOLGA-TRABALHADA-RESOLVE | 21/12 08:34 | OBRA | juiz do botão Resolver dia em comum; FOLGA encerrou sem pouso. Rever destino (app/docs/RELATO.md:6399; app/docs/BACKLOG.md:1165).  
A4-PUSH-E-BOTAO-DA-ESPERA | inteira_cb2/r.rc da UI-PILULA | 20/12 02:23 | VENCIDA | rc=0, 20991 testes verdes (app/docs/RELATO.md:4249).  
A4-PUSH-FILA-DO-VERIF-PB2 | verif_g3/r.rc do AVISO-ABONO | 20/12 07:56 | VENCIDA | rc=0, verificador colhido (app/docs/RELATO.md:4592).  
ABONO-X-SAIDA-ANTECIPADA | red_c2b/r.rc e pouso SMOKE | 04/12 00:23 | VENCIDA | rc=0 no x_2 e SMOKE pousada em 557110fab (app/docs/BACKLOG.md:860).  
ABRANGENCIA-DOS-QUATRO-INSTRUMENTOS-SEM-PDF | leitura_c1 e chegada dos PDFs | 11/12 02:02 | LEI | leitura concluída; faltam PR000655 e RS000041 (app/docs/RELATO.md:7715,7734).  
ABSOLVIDA-PELA-FOLGA | aval novo | 23/12 04:46 | PALAVRA | encerrada sem construir; candidata à exclusão da lista de vivas (app/docs/BACKLOG.md:2771).  
ANEXO-CORTADO | aval novo do Ronald | 14/12 00:15 | PALAVRA | espera expressamente determinada (app/docs/BACKLOG.md:3385).  
API-RETIDOS-ROTULO | laco_c8/r.rc | 16/12 21:44 | VENCIDA | rc=0, parte 2 encerrada sem pouso (app/docs/RELATO.md:11860).  
APP-LE-PROXIMA-BATIDA | nova versão nativa | 17/12 03:09 | PROVA | contrato Android e iOS (app/docs/BACKLOG.md:2549); [nao verificado: distribuição da versão com a cura].  
APP-MENSAGENS | E4C D05 e RAIZ F1 | 20/12 03:26 | OBRA | etapas de mensagem dependem da porta única; [nao verificado: estado atual dos dois pré-requisitos] (app/docs/RELATO.md:4272,4273).  
ATELA-PERGUNTA-PROPRIA-SEM-PAR | limite Codex até 10/12 04:27 | 10/12 | VENCIDA | prazo passou e pousou em effbd15e4 (app/docs/BACKLOG.md:2314).  
ATOMICIDADE-PORTA-NO-MAIN | construtor_c1a/r.rc | 12/12 01:29 | VENCIDA | pouso c3f1a165d (app/docs/BACKLOG.md:2716).  
AUDITA-REGISTROS | aval Ronald | 18/12 18:23 | PALAVRA | limpeza e reorganização exigem aval [nao verificado: linha original do PROXIMO fornecido em x_2].  
AVAIS-1712 | sombra_1/r.rc | 17/12 12:19 | VENCIDA | quatro sondas colhidas rc=0 (app/docs/RELATO.md:15009).  
BECO-FATIA-3-EXPORT-FORA | aval novo | 23/12 04:39 | PALAVRA | encerrada com lista ao DP (app/docs/BACKLOG.md:1563).  
BECO-FIO-FECHADO-CELULA-ABERTA | dinheiro_r2331/r.rc | 06/12 23:32 | VENCIDA | DINHEIRO 1 rc=0 e repouso 703fa07b3 após revert (app/docs/RELATO.md:7032,7058).  
BLOQUEIO-POR-ACHADO-1212-1840 | confere/r.rc | 12/12 18:40 | VENCIDA | rc=0 e aval retirado sem execução (app/docs/RELATO.md:10736; app/docs/BACKLOG.md:3398).  
BO-[nome]-719 | três dias sem retenção até 03/12 | 30/11 15:05 | PROVA | prazo passou; [nao verificado: ausência de retenção nos três dias].   [nao verificado]
BO-ROTULO-FILA-DO-LAUDO-J1 | pouso_rd5b/r.rc | 20/12 23:21 | VENCIDA | rc=0, merge 86c488ede (app/docs/RELATO.md:3716).  
BO-ROTULO-TERCEIRO-VOCABULARIO | próxima lavra do Retrato | 19/12 09:35 | PROVA | pousada; falta conferir os dois dias após lavra (app/docs/BACKLOG.md:2759); [nao verificado: conferência].  
CANARIO-MODELO | confere_aval/r.rc | 11/12 18:57 | VENCIDA | rc=0 e decisão da via registrada (app/docs/RELATO.md:8288).  
CASO-DE-ORIGEM-1812-0825 | PETREA e lista | 18/12 08:29 | VENCIDA | PETREA 4ea9994d6, lista rc=0 (app/docs/BACKLOG.md:3028; app/docs/RELATO.md:16064).  
CENTRAL-DE-ACAO-GAVETA | p19/verif/r.rc | 26/12 19:08 | OBRA | resultado da última volta decide junção ou encerramento (app/docs/BACKLOG.md:3052); rc ausente no x_2.  
CENTRAL-DE-ACAO-LISTA | pouso da GAVETA | 26/12 19:06 | ARQUIVO | app/chamados/views_resolver.py:84,110; lista e gaveta compartilham o juiz do caso (app/docs/CORTES.md:2139).  
CERCA-DO-DEV-0612 | janela até 07/12 14:33 | 06/12 14:47 | VENCIDA | data passou (app/docs/BACKLOG.md:2431); [nao verificado: medição posterior].  
CHAMADO-INTERNO-NA-GAVETA-DO-COLAB | construtor_e3/r.rc | 26/12 19:08 | VENCIDA | rc=0 às 19:08:33 (logs/CHAMADO-INTERNO-NA-GAVETA-DO-COLAB/construtor_e3/r.rc:1).  
CHAMADOS-NAO-LIDO-FORA-DA-TELA | fatia 2 CHAMADO-INTERNO e LISTA | 26/12 16:38 | ARQUIVO | app/api/views_core.py:311,313; contador e universo visível compartilhados (app/docs/CORTES.md:2258).  
[nome]-NA-IMPRESSAO | RAZAO-DA-SOBRA e simulação item 1 | 12/12 15:45 | PROVA | RAZAO pousada c45e9d33a; obra fechada pela medida (app/docs/RELATO.md:6657,10976); [nao verificado: simulação original].  
CODEX-CUSTO-POR-OBRA | ordem/vaga | 30/11 00:51 | SO-ORDEM | Soltar pouso quando pronto, pois o pré-requisito CLAUDE-MD-ENXUTO pousou (app/docs/BACKLOG.md:1001,1123).  
CODEX-FAZ-TUDO-WRAPPER-2 | célula velha | 30/11 01:11 | VENCIDA | pouso c8fe9d364 (app/docs/BACKLOG.md:2078).  
CODEX-UPDATE-1212-0750 | pouso do comboio PAR+INTERVALO | 17/12 00:36 | SO-ORDEM | Deixar até Ronald revisar a sequência de troca; PAR encerrou sem pouso (app/docs/CORTES.md:862; app/docs/BACKLOG.md:2198).  
CONFERENCIA-MAO-DUPLA-1312-1940 | pouso da PETREA | 13/12 20:08 | VENCIDA | wrapper e disjuntor pousados em 4ea9994d6 (app/docs/BACKLOG.md:3028).  
COPIAR-TIPO-PERDE-HORARIO | entrada_c1/r.rc | 12/12 21:32 | VENCIDA | rc=0; entrada concluiu que obra própria não abre (app/docs/RELATO.md:10593; app/docs/BACKLOG.md:835).  
CRON-MORTO-APARECE-1212-1226 | entrada/r.rc | 12/12 12:25 | VENCIDA | rc=0 (app/docs/RELATO.md:9491).  
CRON-NAO-CABE-SOMBRA-155-MIN | data 25/12 04:05 | 23/12 08:13 | VENCIDA | prazo passou (app/docs/BACKLOG.md:890); [nao verificado: resultado do crons.sh check].  
CRON-NAO-CABE-SOMBRA-87-MIN | inteira_c22/r.rc | 12/12 13:15 | VENCIDA | rc=0 e pouso 8efc5be9a (app/docs/RELATO.md:9592; app/docs/BACKLOG.md:886).  
CURA-DE-FASE-NO-OP-APOS-FALHA | pouso SELO-LE-O-RELATO-ROTACIONADO | 06/12 19:59 | VENCIDA | própria obra pousada e8b7816b9 (app/docs/BACKLOG.md:2983; x_2).  
CUSTO-DE-COORDENACAO-TURNOS-0912-1830 | limite Codex até 10/12 04:27 | 09/12 18:31 | VENCIDA | prazo passou; aval substituído (app/docs/BACKLOG.md:3015).  
CUSTO-DE-COORDENACAO-TURNOS-1012-0235 | primeiro efeito real de B1 | 18/12 17:06 | PROVA | aguarda comprovação do efeito (app/docs/CORTES.md:926); [nao verificado: agente poupado com filho vivo].  
CUSTO-DE-COORDENACAO | os dois rc | 02/12 18:52 | VENCIDA | pouso ba5074c67 (app/docs/RELATO.md:14160).  
DESLIGADO-PORTA-DO-CHAMADO | caso real | 20/12 00:56 | PROVA | fatia 2 registrada (app/docs/BACKLOG.md:2391); [nao verificado: novo caso real].  
DIA-DA-BATIDA-JUIZ-UNICO | palavra do Ronald sobre TXT 12 | 26/12 12:49 | PALAVRA | medir antes da geração e curar após entrega declarada (app/docs/BACKLOG.md:1946).  
DIETA-CODEX-1212-0055 | inteira_p1/r.rc | 12/12 12:28 | VENCIDA | pouso d3b518723 (app/docs/RELATO.md:9609).  
DISJUNTOR-B3-TARDIO | ACORDA e V6-FURO-OUTPUT | 04/12 08:25 | ARQUIVO | bin/disjuntor.py; V6 fechada sem vez, obra congelada. Rever destino (app/docs/BACKLOG.md:2483,2589).  
E2-PAI-FECHADO-COM-DISPUTA-VIVA | lei E2 | 30/11 00:51 | LEI | perguntas do dossiê e registro sem construir (app/docs/RELATO.md:13212; app/docs/BACKLOG.md:2388).  
EC141-JORNADA-42H-1012-1110 | construtor_txt12_l1/r.rc | 26/12 17:33 | VENCIDA | rc=0 às 19:07:11 (logs/EC141-JORNADA-42H-1012-1110/construtor_txt12_l1/r.rc:1).  
EMENDA-V3-1212-1845 | conferência | 12/12 18:42 | PROVA | rc ausente; substituir o registro por encerramento conforme aval posterior (app/docs/BACKLOG.md:3397).  
EMENDA-V3-1212-1850 | conferência | 12/12 18:45 | VENCIDA | rc=0 (logs/EMENDA-V3-1212-1850/confere/r.rc:1); superada (app/docs/BACKLOG.md:3396).  
EMENDA-V3-1212-1950 | conferência | 12/12 19:56 | VENCIDA | rc=0 (logs/EMENDA-V3-1212-1950/confere/r.rc:1); superada (app/docs/BACKLOG.md:3394).  
EMENDA-V3-1212-2015 | inteira_k1 | 13/12 13:26 | VENCIDA | rc=0 e pouso 9a9ce8eb9 (app/docs/BACKLOG.md:3393).  
ENTRADA-COM-APETITE | construtor_ea1 | 20/12 19:21 | VENCIDA | rc=0 às 19:26:15 (logs/ENTRADA-DE-OBRA-1112-1620/construtor_ea1/r.rc:1).  
ENTRADA-LOTE-2312 | resultado do lote 2 | 23/12 14:09 | VENCIDA | rc=0 às 14:29:33 (logs/ENTRADA-LOTE2-2312/r.rc:1).  
ENTRADA-LOTE2-2312 | resultado da leitura | 23/12 14:09 | VENCIDA | rc=0 às 14:29:33 (logs/ENTRADA-LOTE2-2312/r.rc:1).  
ESCADA-PELA-COTA-1312-1825 | LIMPEZA-3-ORIGEM | 18/12 23:32 | VENCIDA | pouso f1be46164 em 24/12 (app/docs/BACKLOG.md:3029).  
ESCOPO-POR-BASE | contrato_2612/r.rc | 26/12 19:06 | OBRA | falta resultado do contrato de recorte dos leitores de escala (app/docs/BACKLOG.md:2946); rc ausente no x_2.  
ESCREVER-CORTA-PAUTA-EM-SILENCIO | censo_1 | 17/12 14:26 | VENCIDA | rc=0, fechada sem obra (app/docs/BACKLOG.md:1854).  
ESMERIL-DA-FABRICA | inteira_reg6 | 26/12 18:57 | OBRA | falta certificar a árvore do registro antes do pouso (app/docs/BACKLOG.md:3025); rc ausente no x_2.  
EXAME-NOTURNO-SEM-VEREDITO | HAIKU-OPERADOR-PERGUNTA | 26/12 04:56 | ARQUIVO | eval/harness.py e eval/juiz.py em comum; extensão da parte (f) (app/docs/RELATO.md:23773).  
FANTASMAS-CRONICOS-1212-1312 | sonda | 12/12 13:15 | VENCIDA | rc=0, tabela colhida (app/docs/RELATO.md:9536).  
FERIADO-L097-HERANCA-D1 | DIFF na sombra | 06/12 14:47 | PROVA | falta DIFF próprio da comp 10 sobre herança de HE100 (app/docs/BACKLOG.md:2375).  
FILA-LIVRE | entrada_hj068 | 20/12 20:05 | VENCIDA | rc=0 às 20:05:07 (logs/FILA-LIVRE/entrada_hj068/r.rc:1).  
FIO-DUP | ! B3 | 04/12 00:00 | PALAVRA | resposta e pouso be537f593 registrados; trava protegida pelo aval desta leitura (app/docs/RELATO.md:12135,13497).  
FOLHA-GESTAO-ETAPA-2 | vez atrás da PILHA | 26/12 13:49 | SO-ORDEM | Deixar na vez; sem urgência e consulta independente do escritor da batida (app/folha/views_gestao.py:55; app/ponto/registro_batida.py:276).  
GESTAO-DE-CAMPO-PAGINA-UNICA | construtor_l2 | 26/12 19:06 | OBRA | rc=2, falta resultado válido do lote 2 (logs/GESTAO-DE-CAMPO-PAGINA-UNICA/construtor_l2/r.rc:1; app/docs/BACKLOG.md:3063).  
GRADE-FOLGA-GERADOR | lista do DP | 19/12 17:56 | PROVA | fora da entrada, depende de nova evidência (app/docs/BACKLOG.md:1134); [nao verificado: retorno do DP].  
HAIKU-OPERADOR-PERGUNTA | construtor_v3b | 26/12 18:36 | OBRA | falta resultado das curas e provas antes da junção (app/docs/BACKLOG.md:3066); rc ausente no x_2.  
HAIKU-OPERADOR | HAIKU-OPERADOR-PERGUNTA | 26/12 02:01 | OBRA | etapa de perguntas fornece os leitores oficiais da obra maior (app/docs/CORTES.md:928,2106).  
HOLERITE-SHARE-WEBVIEW | verif_c1 | 13/12 07:45 | VENCIDA | rc=0 e pouso ffbefbfed (app/docs/BACKLOG.md:2009).  
HOOK-STOP-9G-1012-1335 | vaga depois dos produtos | 13/12 05:26 | SO-ORDEM | Soltar pouso quando pronto; [nao verificado: conflito específico nos diffs pendentes] (app/docs/BACKLOG.md:3021).  
INSTRUMENTO-SO-COM-EFEITO | inteira_pouso3_p2 | 03/12 17:32 | VENCIDA | rc=0 cert=0 (logs/INSTRUMENTO-SO-COM-EFEITO/inteira_pouso3_p2/r.rc:1); pouso 0dc008ed3 no x_2.  
INTERVALO-ABAIXO-DO-MINIMO-1112-0912 | pouso_comboio7 | 13/12 09:47 | OBRA | rc=3; falta recibo integral do comboio apesar do pouso próprio 149a38f6d (logs/INTERVALO-ABAIXO-DO-MINIMO-1112-0912/pouso_comboio7/r.rc:1; app/docs/BACKLOG.md:3008).  
INTERVALO-SEM-PREVISTO | E4B e SMOKE | 04/12 08:07 | VENCIDA | E4B dd003c450 e SMOKE 557110fab pousadas (app/docs/RELATO.md:6708,6830).  
JUIZ-VE-AVAIS-1112-2245 | censo do disjuntor | 11/12 22:47 | VENCIDA | censo rc=0 (app/docs/RELATO.md:8453), pouso 40e30c8b8 no x_2.  
JULGA-B3-INCREMENTAL | pouso SELO-LE-O-RELATO-ROTACIONADO | 06/12 20:02 | VENCIDA | pouso próprio 6f2df8585 e efeito medido (app/docs/BACKLOG.md:2429).  
JUSTIFICATIVA-ADMIN-FORA-DA-PORTA | pouso_j1 | 16/12 19:23 | VENCIDA | rc=0, 076f44eb1 (logs/JUSTIFICATIVA-ADMIN-FORA-DA-PORTA/pouso_j1/r.rc:1).  
JUSTIFICATIVA-PAGA-O-PERIODO | dossie_2312 | 23/12 14:48 | VENCIDA | rc=0, entrada concluída (logs/JUSTIFICATIVA-PAGA-O-PERIODO/dossie_2312/r.rc:1; app/docs/BACKLOG.md:2576).  
LACO-SUITE-1112-0820 | pouso | 11/12 08:37 | VENCIDA | f02977b26 no ar (app/docs/BACKLOG.md:2998).  
LEI-PELO-CODEX-1112-0120 | recibo de pouso | 11/12 08:37 | VENCIDA | 0844e7bab no ar (app/docs/RELATO.md:7889).  
LEIS-NA-VOLTA | ! B3-NAO-SEI-TRIAGEM | 04/12 13:21 | PALAVRA | inteira verde, pouso sujeito à autorização do B3 (app/docs/RELATO.md:23079,23111).  
LIMPEZA-1-1212-0850 | inteira_k1 | 13/12 13:26 | VENCIDA | rc=0, pouso 9a9ce8eb9 (app/docs/BACKLOG.md:3361).  
LIMPEZA-2-ALARME-1212-0850 | inteira_k1 | 13/12 13:26 | VENCIDA | rc=0, pouso 9a9ce8eb9 (app/docs/BACKLOG.md:3362).  
LIMPEZA-3-DISCO-1212-0935 | censo | 12/12 09:33 | VENCIDA | rc=0 e obra substituída (logs/LIMPEZA-3-DISCO-1212-0935/censo/r.rc:1; app/docs/BACKLOG.md:3402).  
LIMPEZA-3-DISCO-1212-1318 | passada da retenção | 13/12 18:29 | PROVA | falta comprovar a baixa das 101 cópias após e136489d6 (app/docs/BACKLOG.md:3401); [nao verificado: efeito].  
LISTA-DE-QUARENTENA | ordem | 30/11 00:51 | OBRA | falta o juiz colab_em_quarentena da QUARENTENA-DO-COLAB (app/docs/BACKLOG.md:837,929).  
LOST-UPDATE-AUSENCIA | ! Ronald B3 | 14/12 03:09 | PALAVRA | Ronald respondeu e pousou 1b3b1f618; trava protegida pelo aval desta leitura (app/docs/RELATO.md:637,11702).  
MAIN-ESCALA | resposta ao ! | 04/12 10:47 | PALAVRA | E4B-NAMEERROR respondeu à premissa; trava protegida pelo aval desta leitura (app/docs/PROMPTS.md:3487).  
MAPA-TRAVAS | corte de ordem | 20/12 18:31 | PALAVRA | obras resultantes dependem de corte para ingressar na ordem (app/docs/BACKLOG.md:2234,2239).  
MENOS-E-MAIS-1112-1615 | confere_pousam_ja | 11/12 17:36 | VENCIDA | rc=0 (logs/MENOS-E-MAIS-1112-1615/confere_pousam_ja/r.rc:1); pouso 50a0afb51 no x_2.  
MOTOR-PASSA-O-TURNO-A-VOLTA | INTERVALO-PRE-ASSINALADO-CONTRATO | 20/12 03:52 | OBRA | INTERVALO pousada d45c06645; fatia da DIA que exige medir o resíduo (app/docs/BACKLOG.md:2962,959; app/escala/regua_defesa.py:454).  
NOTURNO-NAO-APURADO | DIFF e5c | 21/12 11:35 | VENCIDA | rc=0 às 11:50:04 (logs/NOTURNO-NAO-APURADO/sonda_diff_e5c/r.rc:1).  
O-OUTBOX-PUSH-ANTES-DO-COMMIT | prova de alcance do push | 19/12 19:27 | PROVA | [nao verificado: ato desfeito acompanhado de push].   [nao verificado]
O155 | gerador da O50 e passivo com ! próprio | 17/12 11:19 | PALAVRA | O50 encerrada sem construir; tratamento do passivo exige ! (app/docs/BACKLOG.md:1527,1622).  
O175 | verif_c3 | 13/12 07:45 | VENCIDA | rc=0 às 07:48:32 (logs/O175/verif_c3/r.rc:1); pouso 62519ac61 no x_2.  
ORACULO-E6-43-DEFEITOS | limite Codex até 10/12 04:27 | 10/12 | VENCIDA | data passou, aposentada em 12/12 conforme x_2 [nao verificado: linha original do PROXIMO].   [nao verificado]
ORFAS-VOLTOU | O38 e REABRIR-QUESTIONARIO-DESTRUTIVO | 20/12 12:29 | ARQUIVO | app/chamados/services/fio.py e modal_fio.html em comum; O38 pousou, REABRIR encerrou sem pouso (app/docs/RELATO.md:4640).  
ORIGEM-DISPUTA-S84-RETRO | pouso_k1 | 13/12 16:56 | VENCIDA | rc=0, pouso 23528f0b5 (logs/ORIGEM-DISPUTA-S84-RETRO/pouso_k1/r.rc:1).  
PAR-PELO-TURNO | resposta do Ronald | 17/12 14:49 | PALAVRA | encerrada sem pouso pelo PAR-ENCERRA; retirar da lista de vivas (app/docs/BACKLOG.md:3377; app/docs/RELATO.md:15241).  
PECA-E-PISTA-1312-2100 | PETREA wrapper e disjuntor | 13/12 21:02 | VENCIDA | pouso 4ea9994d6 em 18/12 20:07 (app/docs/BACKLOG.md:3028).  
PETREA-WRAPPER-SALDO | entrada de obra | 19/12 23:09 | VENCIDA | rc=0, fechada sem obra (logs/PETREA-WRAPPER-SALDO/entrada/r.rc:1; app/docs/BACKLOG.md:3403).  
PILHA-DA-BATIDA-RECALCULO-INLINE | LISTA e CAMPO | 26/12 19:06 | SO-ORDEM | Deixar na vez expressamente determinada pelo aval de hoje (x_1, item 1; app/docs/CORTES.md:2212,2213).  
PORTA-DO-EXPORT-SEM-BECO | pouso_e1 | 18/12 08:37 | VENCIDA | rc=0, pouso b488a493a (logs/PORTA-DO-EXPORT-SEM-BECO/pouso_e1/r.rc:1).  
PORTA-MEDE-A-QUE-VAI-SAIR | carimbo da porta de 23/12 | 22/12 19:45 | PROVA | carimbo anterior com uma divergência (app/docs/RELATO.md:259); [nao verificado: carimbo de 23/12].  
POUSO-REGRAVA | pouso da frase na skill | 22/12 19:45 | VENCIDA | rc=0, a34ccafb6 no ar às 22:07 (logs/POUSO-REGRAVA-NA-SKILL/pouso_1/r.rc:1; app/docs/BACKLOG.md:1420).  
PUBLICADOR-NUMA-PASSADA | inteira cj2 dos SELOS-LENTOS | 20/12 10:06 | OBRA | rc=9, falta prova exitosa do comboio; PISTA-PESO posteriormente fechada (logs/SELOS-LENTOS-CENSO-300/inteira_cj2/r.rc:1; app/docs/BACKLOG.md:2950).  
PWA-CIRCULO-TEXTO-INTERVALO | pouso_reg6 da ESMERIL | 26/12 17:15 | OBRA | janela exclusiva do registro impede junção na main (app/docs/BACKLOG.md:3044); rc ausente no x_2.  
Q-VIVAS-LEITORES-SEM-JUIZ | pouso_ja14 | 20/12 18:13 | VENCIDA | rc=0, pouso 02f8a79ea (logs/Q-VIVAS-LEITORES-SEM-JUIZ/pouso_ja14/r.rc:1).  
RC1-2-VENCENDO-EXCLUI-VENCIDO | entrada_c1 | 12/12 21:23 | VENCIDA | rc=0 colhido às 21:25; zero afetados (app/docs/RELATO.md:10600). O x_2 já contém a declaração de trava nada.  
RECUSA-DO-ADMIN-DIZ-O-QUE-FAZER | ordem dos escritores de ausência | 30/11 00:51 | VENCIDA | LOST-UPDATE 1b3b1f618 e DP-LOTE d0c687aea no ar; virou saída simples (app/docs/BACKLOG.md:833,2537,2715).  
REGUA-DO-PERIODO | construtor_c1 da dona | 17/12 12:12 | VENCIDA | rc=0 às 12:23:00 (logs/REGUA-DO-PERIODO-VEM-DA-ESCALA-DE-HOJE/construtor_c1/r.rc:1).  
RELATO-ENXUTO-1212-1305 | pouso CRON | 12/12 13:15 | VENCIDA | CRON pousada 8efc5be9a em 12/12 (app/docs/BACKLOG.md:886), embora o rc antigo esteja ausente no x_2.  
REMEDE-FIM-DE-FESTA-0412 | pouso da E4B | 04/12 23:16 | VENCIDA | dd003c450, rc=0 e deploy OK; conferir célula de contrato (app/docs/RELATO.md:6708; app/docs/BACKLOG.md:850).  
RESOLVER-F1 | smoke do Ronald | 22/12 12:18 | PALAVRA | falta smoke nominal (app/docs/BACKLOG.md:2592).  
ROTULO-APLICADA-SEM-BATIDA | pouso O38 | 20/12 12:47 | VENCIDA | O38 pousada a682f237e em 21/12; saldo deve passar pela entrada (app/docs/BACKLOG.md:2547).  
SAIDA-NOTURNA-NO-DIA-CERTO | K1 ORDEM-CADASTRO-CELULA | 21/12 07:50 | VENCIDA | K1 no ar em bdf65214a e 2f0783f3f, 23/12 21:38 (app/docs/BACKLOG.md:2235).  
SELO-ALARME-NO-BWRAP-1212-0058 | construtor_c1 | 12/12 00:59 | VENCIDA | rc=0 (logs/SELO-ALARME-NO-BWRAP-1212-0058/construtor_c1/r.rc:1), absorvida pela LIMPEZA-2 conforme x_2.  
SELO-LE-O-RELATO-ROTACIONADO | volta_c2 | 06/12 19:54 | OBRA | rc=1 pelo selo de alarme, c3 também rc=1 pelo host; falta prova exitosa (app/docs/RELATO.md:6892,6903,6928).  
SELO-PERFORMANCE-RESPOSTA-NO-FUTURO | inteira_c49b da SAIDA | 13/12 05:13 | VENCIDA | rc=0, pouso a4ef445af (logs/SAIDA-NOTURNA-NO-DIA-CERTO/inteira_c49b/r.rc:1; app/docs/BACKLOG.md:3011).  
SELO-SO-QUANDO-MUDA-1212-0840 | construtor_c2 | 12/12 09:34 | VENCIDA | rc=0 (logs/SELO-SO-QUANDO-MUDA-1212-0840/construtor_c2/r.rc:1); pouso e2132d093 no x_2.  
SELOS-DE-HOST-VERMELHOS-NO-MAIN | volta_o1 dos SELOS-LENTOS | 18/12 02:15 | OBRA | rc=1, falta prova verde dessa volta (logs/SELOS-LENTOS-CENSO-300/volta_o1/r.rc:1).  
SELOS-LENTOS | inteira_k1 do comboio de host | 13/12 13:26 | VENCIDA | rc=0, pouso 9a9ce8eb9 (logs/SELOS-DE-HOST-VERMELHOS-NO-MAIN/inteira_k1/r.rc:1; app/docs/BACKLOG.md:1544).  
SITUACAO-LEITOR-CRU | inteira_pouso_c11_p2 | 03/12 19:21 | VENCIDA | rc=0 cert=0 (logs/SITUACAO-LEITOR-CRU/inteira_pouso_c11_p2/r.rc:1); pouso c06ed46c7 no x_2.  
SMOKE-NAVEGADOR-NAO-FECHA | pouso da LISTA | 26/12 16:04 | OBRA | leitura do veredito e encerramento do navegador; arquivo da GAVETA em comum registrado (app/docs/RELATO.md:24138,24217); [nao verificado: arquivo exato em comum com a LISTA].  
SMOKE-PRAZO-CURTO-DEMAIS | inteira_comboio4 | 13/12 07:19 | VENCIDA | rc=0, pouso 67bf17b71 (logs/INTERVALO-ABAIXO-DO-MINIMO-1112-0912/inteira_comboio4/r.rc:1; app/docs/BACKLOG.md:3012).  
SUITE-POR-IMPACTO | decisão do Ronald | 05/12 10:52 | PALAVRA | congelada pelo CORRIGE-NOITE-0512-1050; [nao verificado: novo aval].   [nao verificado]


[truncado em 20000 de 24989 caracteres]

## 26/12 19:16 · sessao 556d62adb3b5 · ESCOPO-POR-BASE · leitura · origem=Code

RESUMO: verde | leitores 69 | portas da fatia 1 13 | cadastro de base sim | teto 2 voltas | proximo: aval do Ronald ao contrato | onde: app/docs/BACKLOG.md:2946
PERGUNTA: Ronald, aprova (A, recomendada) proteger as 12 portas de escala e fechar a consulta geral da IA para o perfil de posto que já existe, usando os postos cadastrados, em até 2 voltas; ou (B) incluir também a própria conta de gestão do supervisor, com um perfil de alcance limitado e revisão dos seus acessos, em duas fatias de até 2 voltas cada?

## 1. ENTRADA-DE-OBRA

1. **Já faz ou é produção?** É obra de autorização. O juiz de visibilidade existe, mas as portas de escala consultam pessoas e vínculos sem aplicá-lo. `app/colaboradores/mixins.py:200-265`, `app/escala/views_plano_folgas.py:61-76`, `CLAUDE.md:261-262`

2. **Quanto afeta?** A sonda fornecida de 26/12 registra 26 contas com `ver_escalas`, 594 colaboradores em quatro empresas e zero contas com exposição excedente. O BACKLOG confirma as 26 contas e a ausência de exposição excedente. Dias, minutos, exposição nas demais portas e quantidade de futuros supervisores [nao verificado]. A trava quantitativa foi dispensada expressamente pelo item (2) de x_1. `app/docs/BACKLOG.md:3067`, `CLAUDE.md:263-269`

3. **Cabe em saída existente?** A autoridade existente deve ser reaproveitada, mas cadastro, aviso ou lista ao DP não corrigem a consulta que entrega pessoas de outros postos. `app/colaboradores/mixins.py:238-265`, `app/escala/views.py:357-369`, `CLAUDE.md:270-272`

4. **Depende de juiz em obra?**

   - ESCOPO-POR-BASE é a dona do juiz de visibilidade por posto. A PLANO-DE-FOLGAS-RECORTE já foi incorporada a ela. `app/docs/BACKLOG.md:2946,3067`
   - HAIKU-OPERADOR-PERGUNTA consome o juiz de colaboradores existente. Está em curso, mas seu contrato não manda substituí-lo. `app/docs/CORTES.md:2116,2242`, `app/docs/BACKLOG.md:3066`
   - GESTAO-DE-CAMPO-PAGINA-UNICA está em curso e altera as condições de escrita do vínculo de supervisão, que será entrada do juiz. Exige conferência conjunta dessa entrada. `app/docs/BACKLOG.md:3063`, `app/docs/LEIS.md:766`
   - IA-DOMINIO-POR-FERRAMENTA tem a responsabilidade pelo recorte das consultas da IA. Existe uma dependência de autorização que deve ser resolvida antes de qualquer habilitação de escala ao perfil restrito. `app/docs/BACKLOG.md:832`, `app/core/ia_acoes.py:11-15,34-37`
   - Outra obra viva unificando diretamente os dois juízes de visibilidade [nao verificado].

5. **Apetite.** Uma primeira fatia, com teto proposto de duas voltas, abrangendo as 12 portas registradas e uma porta adicional de isolamento da IA. Construção condicionada à resposta do Ronald. `CLAUDE.md:277-282`, `app/docs/BACKLOG.md:2946`, `app/core/views_ia.py:881-889`

O aval original e a incorporação das 12 portas conferem com a finalidade da leitura. O registro literal do novo aval x_1 na cópia [nao verificado]. `app/docs/PROMPTS.md:3417`, `app/docs/BACKLOG.md:2946`, `app/docs/CORTES.md:2242`

## 2. LISTA DE HOJE

**69 leitores e portas confirmados na cópia**, contando as saídas agrupadas conforme x_2 e incluindo as seis portas de gravação de x_3. O universo completo de todas as rotas individuais por ID [nao verificado].

Na coluna de autorização, as ações são permissões RBAC efetivas, com passe de superusuário. A IA usa a união das ações e token do cliente. `app/colaboradores/mixins.py:322-349`, `app/core/ia_acoes.py:63-69`, `app/core/views_ia.py:881-936`

### Core — 12

| Arquivo:linha | Rota | O que mostra | Permissão | Outro recorte |
|---|---|---|---|---|
| `app/core/views.py:627-656` | `/painel/` | KPI global de postos e cobertura | ver_painel_situacional | Não |
| `app/core/views.py:762-764,845-877` | `/painel/tv/` | Postos, equipe e cobertura | ver_painel_situacional | Empresa opcional |
| `app/core/services/painel_op.py:246-278`, `app/core/views.py:595-640` | `/painel/`, `/painel/lote/` | Grade, cobertura, pessoas e alertas | ver_painel_situacional | Empresa e situação opcionais |
| `app/core/busca.py:116-177,207-216`, `app/core/views.py:90-106` | `/buscar/` | Busca de posto, pessoa e chamado | Staff; também IA | Empresa opcional |
| `app/core/views_config.py:512-540` | `/configuracoes/saude/` | Total de postos e pessoas ativos | ver_saude_sistema | Não |
| `app/core/views_painel_campo.py:66-114`, `app/core/views_supervisao_campo.py:25-54` | `/gestao-de-campo/?aba=postos` ou `supervisores` | Postos, donos, equipe e turno | gerir_usuarios | Praça, estado e busca |
| `app/core/views_supervisao_campo.py:80-105` | `/configuracoes/supervisao-campo/busca/` | Candidatos a supervisor | gerir_usuarios | Ativos e ainda não supervisores |
| `app/core/views_supervisao_campo.py:89-96` | `/configuracoes/supervisao-campo/supervisores/` | Supervisores elegíveis | gerir_usuarios | Ativos |
| `app/core/views_painel_campo.py:48-64,105-114` | `/gestao-de-campo/?aba=historico` | Pessoas, contas e atividade | gerir_usuarios | Dia e busca |
| `app/core/views_painel_campo.py:116-160` | `/gestao-de-campo/<tipo>/<pk>/` e PDF | Atos de gestão por pessoa | gerir_usuarios | Alvo e dia solicitados |
| `app/core/views.py:182-220,1152-1195` | `/`, `/dashboard/dados/` | Pessoas, postos, batidas e alertas | ver_dashboard_gestao | Data e fila |
| `app/core/views.py:971-1015` | `/api/batida/<id>/detalhe/` | Nome, matrícula, posto e histórico | ver_dashboard_gestao | ID solicitado |

### Colaboradores — 22

Rotas relativas a `/colaboradores/`, salvo admin e API. `app/config/urls.py:24-26,37`

| Arquivo:linha | Rota | O que mostra | Permissão | Outro recorte |
|---|---|---|---|---|
| `app/colaboradores/views.py:316-325,379-393` | `vincular/<cid>/painel/` | Pessoa e seletor de postos | ver_cadastro | Ativos |
| `app/colaboradores/views.py:871-902` | `postos/` | Postos e quantidade de pessoas | ver_postos | Empresa, praça, situação |
| `app/colaboradores/views.py:707-725`, `app/colaboradores/services/gaveta_posto.py:28-68` | `postos/<pid>/painel/` | Equipe e grade semanal | ver_postos + ver_cadastro | Posto solicitado |
| `app/colaboradores/views.py:1334-1338` | `novo/` | Seletor de postos | editar_cadastro | Ativos |
| `app/colaboradores/views.py:1476-1481` | `<cid>/editar/` | Pessoa e postos | editar_cadastro | Ativos |
| `app/colaboradores/views.py:1929-1965,2017-2032` | `beneficios/` | Pessoas e postos | ver_beneficios | Filtros opcionais |
| `app/templates/colaboradores/empresas.html:40`, `app/colaboradores/views.py:589-594` | `empresas/` | Total de postos por empresa | ver_cadastro | Empresas da UI |
| `app/templates/colaboradores/pracas.html:31`, `app/colaboradores/views.py:662-666` | `pracas/` | Total de postos por praça | ver_cadastro | Não |
| `app/colaboradores/admin.py:33-36` | `/admin/colaboradores/posto/` | Cadastro de postos | Admin Django | Filtros opcionais |
| `app/colaboradores/admin.py:75-93` | `/admin/colaboradores/devicecolaborador/`, `/admin/autocomplete/` | Aparelho, pessoa e posto | Admin Django | Busca |
| `app/colaboradores/services/geofence_raios.py:35-101` | `/api/mensageria/revisao-semanal/` | Postos com problemas de cerca | Token/IA | Critério do diagnóstico |
| `app/colaboradores/views.py:33-66,125-150` | `vincular/` | Pessoas e postos | editar_cadastro | Empresa e busca |
| `app/colaboradores/views.py:1241-1312` | `/colaboradores/` | Cadastro nominal e posto | ver_cadastro | Filtros opcionais |
| `app/colaboradores/views.py:738-759` | `postos/<pid>/colabs/buscar/` | Candidatos, matrícula e posto atual | ver_postos + ver_cadastro | Ativos fora do posto solicitado |
| `app/colaboradores/admin.py:48-51` | `/admin/colaboradores/colaborador/` | Pessoas e postos | Admin Django | Filtros opcionais |
| `app/colaboradores/views.py:1713-1724` | `usuarios/` | Pessoas, postos e logins | gerir_usuarios | Situação |
| `app/colaboradores/views.py:2845-2938,3027-3095` | `painel-situacional/` e `linhas/` | Pessoas, postos e contadores | ver_painel_situacional | Operação e filtros |
| `app/colaboradores/views.py:3098-3156,3175-3219` | `disponibilidade/` | Pessoas disponíveis e postos | ver_inconsistencias | Data e empresa |
| `app/colaboradores/views.py:3284-3302` | `pendencias-disputa/` | Pessoas na fila de disputas | ver_painel_situacional | Situação da disputa |
| `app/colaboradores/views.py:2037-2083` | `beneficios/novo/` | Seletor nominal | editar_beneficios | Ativos |
| `app/colaboradores/views.py:2159-2187` | `beneficios/exportar/` | CSV de pessoas | ver_beneficios | Competência e situação |
| `app/colaboradores/views.py:2295-2315` | `beneficios/solicitacoes/` | Pessoas e pedidos | ver_beneficios | Situação |

### Escala — 15

As primeiras 12 linhas são as portas registradas em x_3. Rotas relativas a `/escala/`. `app/escala/urls.py:8-39`, `app/docs/BACKLOG.md:2946`

| Arquivo:linha | Rota | O que mostra ou altera | Permissão | Outro recorte |
|---|---|---|---|---|
| `app/escala/views_plano_folgas.py:25-76` | `plano-folgas/` | Pessoas, postos e folgas | ver_escalas | Empresa e posto solicitados |
| `app/escala/views.py:166-189,267-319` | `tipos/` | Pessoas, contagens e busca | ver_escalas | Filtros opcionais |
| `app/escala/views.py:357-369` | `tipos/<tid>/colaboradores/` | Nome, matrícula, empresa e posto | ver_escalas | Tipo solicitado |
| `app/escala/views.py:465-486` | `tipos/<tid>/colaboradores/buscar/` | Pessoas candidatas | ver_escalas | Ativos e disponíveis |
| `app/escala/views.py:518-546` | `folgas/` | Pessoas e contagens por calendário | ver_escalas | Vínculos do calendário |
| `app/escala/views.py:390-410` | `tipos/<tid>/excluir/` | Contagens ativas e históricas na recusa | editar_escalas | Tipo solicitado |
| `app/escala/views_plano_folgas.py:132-176` | `plano-folgas/toggle/` | Prévia e alteração de folga | editar_escalas | ID do vínculo |
| `app/escala/views_plano_folgas.py:179-252` | `plano-folgas/aplicar/` | Prévia e gravação em lote | editar_escalas | IDs solicitados |
| `app/escala/views.py:488-514` | `tipos/<tid>/colaboradores/remove/` | Encerra vínculo de pessoa | editar_escalas | Tipo e pessoa solicitados |
| `app/escala/views.py:609-659` | `folgas/<cid>/aplicar/` | Altera vínculos e células | editar_escalas | Tipo solicitado |
| `app/escala/views.py:549-605` | `folgas/<cid>/editar/` | Calendário compartilhado e vínculos | editar_escalas | Calendário solicitado |
| `app/escala/views_wizard.py:95-125` | `tipos/<tid>/wizard/salvar/` | Altera template e vínculos | editar_escalas | Tipo solicitado |
| `app/escala/services/semana_do_posto.py:232-259` | `/api/mensageria/semana-do-posto/` | Ranking semanal dos postos | Token/IA | Semana |
| `app/escala/views.py:746-772` | `cadastro-x-realidade/` e `?formato=pdf` | Lista nominal e PDF | ver_escala, singular | Juiz aplicado somente ao botão de revisão |
| `app/escala/admin.py:30-44` | `/admin/escala/escalacolaborador/` | Pessoas, postos, tipos e datas | Admin Django | Filtros do admin |

### Ponto — 2

| Arquivo:linha | Rota | O que mostra | Permissão | Outro recorte |
|---|---|---|---|---|
| `app/ponto/worklist.py:38-99`, `app/colaboradores/views.py:3306-3322` | `/colaboradores/painel-inconsistencias-posto/` | Pessoas e lacunas por posto | ver_inconsistencias | Chamados vivos e escalas ativas |
| `app/ponto/views.py:3284-3330` | `/ponto/cobertura/disponiveis/` | Pessoas, matrículas e postos de origem | editar_cobertura | Disponibilidade |

### Demais apps — 18

| Arquivo:linha | Rota | O que mostra | Permissão | Outro recorte |
|---|---|---|---|---|
| `app/comunicados/views.py:88-135` | `/comunicados/console/` | Seletores de pessoas e postos | gerir_comunicados | Pessoas ativas |
| `app/ferias/views.py:23-75` | `/ferias/` | Pessoas, saldos e postos | ver_ferias | Empresa e posto opcionais |
| `app/inteligencia/views.py:25-70,108-110` | `/inteligencia/` | KPIs de postos | ver_dashboard_gestao | Empresa opcional |
| `app/inteligencia/views.py:201-230,301-316` | `/inteligencia/api/<slug>/` | Listas de postos e pessoas | ver_dashboard_gestao | Empresa opcional |
| `app/relatorios/views.py:865-921` | `/relatorios/filtro-search/` | Busca de postos e contagens | ver_relatorios | Termo e IDs |
| `app/relatorios/views.py:1494-1497,1565-1567` | `/relatorios/builder/` | Seletor de postos | ver_relatorios | Empresas da UI |
| `app/relatorios/views.py:1427,1484-1488,1504-1562` | `/relatorios/builder/?formato=csv/pdf` | Pessoas agrupadas por posto | ver_relatorios | Filtros solicitados |
| `app/relatorios/views.py:1637-1678,1705-1710` | `/relatorios/ranking-furos/` | Postos, contagens e percentuais | Staff | Empresa |
| `app/relatorios/views.py:840-863` | `/relatorios/colab-search/` | Busca nominal | ver_relatorios | Termo |
| `app/folha/views_retrato.py:104-121,258-264,297-303` | `/folha/exportar/retrato/` e `retrato.pdf` | Pessoas e postos do retrato | ver_folha | Empresa e competência |
| `app/folha/views_gestao.py:21-32,55-69` | `/folha/gestao/` | Pessoas e postos | ver_folha + ver_saude_sistema | Empresa e competência |
| `app/holerite/views.py:414-463` | `/holerite/celula/<empresa>/<ano>/<mes>/` | Pessoas e postos | ver_folha | Empresa e competência |
| `app/chamados/services/disputa_emissao.py:351-359,466-476` | `/chamados/meu-atendimento/`, `/api/disputa/perguntas/` | Opções de postos | Colaborador autenticado | Empresa da pergunta |
| `app/chamados/views_resolver.py:28-31,84-105` | `/chamados/resolver/` | Pessoas, postos e praças da fila | Gestor + ver_saude_sistema | Empresa e filtros |
| `app/chamados/views_resolver.py:110-124` | `/chamados/resolver/<id>/` | Gaveta nominal | Gestor + ver_saude_sistema | ID solicitado |
| `app/api/views_mensageria.py:596-638` | `/api/mensageria/saude/` | Ranking de postos | Token/IA | Retrato global |
| `app/api/views_mensageria.py:1221-1229,1285-1325` | `/api/mensageria/pendencias-cadastro/` | Postos e pessoas com pendências | Token/IA | Cadastro ativo |
| `app/api/views_mensageria.py:2119-2153` | `/api/mensageria/semana-do-posto/?posto=...` | Pessoas e pendências do posto | Token/IA | Posto escolhido |

### Fechamento do censo

| App | Confirmados |
|---|---:|
| Core | 12 |
| Colaboradores | 22 |
| Escala | 15 |
| Ponto | 2 |
| Comunicados | 1 |
| Férias | 1 |
| Inteligência | 2 |
| Relatórios | 5 |
| Folha | 2 |
| Holerite | 1 |
| Chamados | 3 |
| API | 3 |
| **Total** | **69** |

Dos 33 leitores de x_2, todos continuam presentes na classe investigada. A tabela acrescenta 11 portas de x_3 sem duplicar o Plano de Folgas, 17 leitores de core e colaboradores, o detalhe de batida, dois leitores adicionais de escala e cinco dos demais apps. Referências nas linhas acima.

**Já recortados, fora da contagem:**

- Dashboard do supervisor. `app/core/views.py:341-358`
- Diagnóstico da gaveta do colaborador. `app/colaboradores/views.py:3222-3227`
- Rescisões e histórico de rescisões. `app/folha/views_rescisao.py:29-109`, `app/folha/views_gestao.py:84-88`
- Seleção de pessoas para troca de plantão. `app/ponto/views_troca_de_plantao.py:15,49`, `app/ponto/services/troca_de_plantao.py:47-55`

Os leitores novos comprovados incluem Gestão de Campo, Resolver e Folha Gestão. A data de nascimento das demais omissões do mapa anterior [nao verificado]. `app/docs/BACKLOG.md:3051,3056,3060`

## 3. O CADASTRO DE BASE AINDA É PRECISO?

**Sim, para cumprir o produto de 03/12. A primeira fatia pode usar o cadastro de postos já existente.** `app/docs/BACKLOG.md:2946`, `app/colaboradores/models.py:646-664`

| Questão | Resposta |
|---|---|
| Onde se guarda supervisor → posto? | `PostoSupervisor.supervisor`, `posto` e `ativo`. O par é único. `app/colaboradores/models.py:646-664` |
| Tem vigência por data? | Tem `criado_em` e estado ativo/inativo, sem intervalo de vigência da atribuição. `app/colaboradores/models.py:646-664` |
| Onde se guarda conta → supervisor? | `LigacaoConta.usuario`, `colaborador`, `inicio` e `fim`. Essa ligação identifica quem usa a conta. `app/colaboradores/models.py:670-687` |
| Quem escreve? | Gestão de Campo, pela porta protegida por `gerir_usuarios`, usando o escritor de estrutura. `app/core/views_supervisao_campo.py:140-208`, `app/colaboradores/services/estrutura.py:250-301,325-375` |
| O juiz pode ler dali? | Sim. Já lê `PostoSupervisor` no ramo `supervisor_posto`. Precisa respeitar o dono efetivo que a Gestão de Campo reconhece, inclusive vínculos antigos duplicados e desligamentos. `app/colaboradores/mixins.py:221-229`, `app/colaboradores/services/estrutura.py:146-162` |

**O cuidado decisivo:** a conta de gestão ligada pela Gestão de Campo é diferente do login cadastral do colaborador. A ligação exige conta sem `user.colaborador`, enquanto o juiz de supervisor de posto procura justamente `user.colaborador`. `app/colaboradores/services/estrutura.py:310-322`, `app/colaboradores/mixins.py:154-179,221-229`

O cadastro de usuários oferece Supervisão, DP, Chefe e [nome]. O perfil Supervisor de Posto existe no cadastro de colaboradores. `app/core/views_usuarios.py:35-59`, `app/colaboradores/models.py:283-290`

Portanto, o cadastro de campo já resolve a atribuição individual de postos. O cadastro de base continua necessário para representar:

- Uma base com nome e várias praças.
- Uma conta responsável por várias bases.
- A entrada automática de um posto novo pela sua praça.
- O aviso de supervisão sem base e o tratamento gerencial de praças indefinidas.

`app/docs/PROMPTS.md:3417`, `app/docs/BACKLOG.md:2946`, `app/colaboradores/models.py:177-190,221-237`

Sem o cadastro de base, perderíamos essas quatro capacidades previstas no aval original.

## 4. CONTRATO DA MENOR PRIMEIRA FATIA

**13 portas, teto de duas voltas, com isolamento do perfil de posto existente.** A ampliação para contas de gestão vinculadas pelo campo depende da escolha de Ronald sobre o perfil limitado. `app/docs/BACKLOG.md:2946`, `app/core/views_usuarios.py:35-59`, `app/core/ia_acoes.py:34-69`

### Origem única

O universo de pessoas vem de `get_colaboradores_visiveis`, e o de postos de `get_postos_visiveis`. Ambos já existem. A origem da atribuição individual é o cadastro de supervisão existente, com a semântica do dono efetivo. `app/colaboradores/mixins.py:200-265`, `app/colaboradores/services/estrutura.py:146-162`

É indispensável conferir também o posto do vínculo de escala. Hoje o juiz de pessoas lê o posto cadastral, enquanto o vínculo de escala guarda seu próprio posto. O RED inclui uma pessoa cadastrada no posto A, mas escalada no B. `app/colaboradores/mixins.py:258-260`, `app/escala/models.py:1007-1009`, `app/escala/views_plano_folgas.py:68-76`

### Portas e RED contratados

| Porta | RED obrigatório proposto |
|---|---|
| 1. GET `plano-folgas/` | Supervisor de A recebe somente pessoas, postos e folgas permitidos. Forçar B no endereço retorna recusa sem dados de B. `app/escala/views_plano_folgas.py:37-76` |
| 2. GET `tipos/` | HTML, HTMX, pesquisa nominal, contagens e opção de escala em uso respeitam o recorte. `app/escala/views.py:166-189,267-319` |
| 3. GET `tipos/<tid>/colaboradores/` | JSON contém somente pessoas autorizadas. `app/escala/views.py:357-369` |
| 4. GET `tipos/<tid>/colaboradores/buscar/` | Buscar nome de pessoa de B devolve zero resultados. `app/escala/views.py:465-486` |
| 5. GET `folgas/` | Nomes e contagens por calendário respeitam o recorte. `app/escala/views.py:518-546` |
| 6. POST `tipos/<tid>/excluir/` | Recusa de exclusão sem revelar contagens de vínculos alheios e sem excluir definição compartilhada. `app/escala/views.py:390-410` |
| 7. POST `plano-folgas/toggle/` | ID de B recusado na prévia e na confirmação, sem gravação. `app/escala/views_plano_folgas.py:132-176` |
| 8. POST `plano-folgas/aplicar/` | Lote contendo A e B é recusado integralmente. `app/escala/views_plano_folgas.py:179-252` |
| 9. POST `tipos/<tid>/colaboradores/remove/` | ID forjado de pessoa de B não encerra vínculo. `app/escala/views.py:488-514` |
| 10. POST `folgas/<cid>/aplicar/` | Calendário aplicado a tipo compartilhado com B é recusado antes de qualquer escrita. `app/escala/views.py:609-659` |
| 11. GET/POST `folgas/<cid>/edita

[truncado em 20000 de 24449 caracteres]

## 26/12 19:15 · sessao 889345d2e0fb · - · - · origem=Ronald (tmux)

55 entradas. VENCIDA 31 | ARQUIVO 2 | LEI 0 | PALAVRA 6 | OBRA 9 | PROVA 5 | SO-ORDEM 2.

NOTURNO-NAO-APURADO | DIFF e5c | 21/12 11:35 | VENCIDA | logs/NOTURNO-NAO-APURADO/sonda_diff_e5c/r.rc:1 rc=0 às 11:50:04; colher o mérito.

O-OUTBOX-PUSH-ANTES-DO-COMMIT | prova de ato desfeito com push | 19/12 19:27 | PROVA | alcance inicial zero; [nao verificado: prova de ato desfeito]. [nao verificado]

O155 | gerador da O50 e passivo com ! próprio | 17/12 11:19 | PALAVRA | O50 fechada sem construir, 214 células na lista DP; o contador depende de retirar células pós-demissão, passivo requer ! (app/docs/BACKLOG.md:1527,1622).

O175 | verif_c3 | 13/12 07:45 | VENCIDA | logs/O175/verif_c3/r.rc:1 rc=0 07:48:32; pouso 62519ac61.

ORACULO-E6-43-DEFEITOS | limite Codex até 10/12 04:27 | 10/12 04:27 (prazo) | VENCIDA | data passou; PROXIMO de 12/12 já registra aposentadoria; [nao verificado: linha do PROXIMO]. [nao verificado]

ORFAS-VOLTOU | O38 e REABRIR-QUESTIONARIO-DESTRUTIVO | 20/12 12:29 | ARQUIVO | app/chamados/services/fio.py e modal_fio.html em comum (app/docs/RELATO.md:4640); O38 pousou, REABRIR encerrou sem pouso; [nao verificado: resolução da condição de pouso da REABRIR].

ORIGEM-DISPUTA-S84-RETRO | pouso_k1 | 13/12 16:56 | VENCIDA | logs/ORIGEM-DISPUTA-S84-RETRO/pouso_k1/r.rc:1 rc=0, pouso 23528f0b5.

PAR-PELO-TURNO | resposta Ronald | 17/12 14:49 | PALAVRA | PAR encerrada sem pouso por aval PAR-ENCERRA-1712-1430, donas definidas (app/docs/BACKLOG.md:3377, app/docs/RELATO.md:15241); retirar da lista de vivas.

PECA-E-PISTA-1312-2100 | PETREA wrapper e disjuntor | 13/12 21:02 | VENCIDA | fatia wrapper/disjuntor/selo pousada 4ea9994d6 em 18/12 20:07 (app/docs/BACKLOG.md:3028).

PETREA-WRAPPER-SALDO | entrada de obra | 19/12 23:09 | VENCIDA | logs/PETREA-WRAPPER-SALDO/entrada/r.rc:1 rc=0; fechada sem obra (app/docs/BACKLOG.md:3403).

PILHA-DA-BATIDA-RECALCULO-INLINE | LISTA e CAMPO | 26/12 19:06 | SO-ORDEM | deixar a vez expressa no aval; chave segue subordinada a Ronald (app/docs/CORTES.md:2212-2213).

PORTA-DO-EXPORT-SEM-BECO | pouso_e1 | 18/12 08:37 | VENCIDA | logs/PORTA-DO-EXPORT-SEM-BECO/pouso_e1/r.rc:1 rc=0, pouso b488a493a.

PORTA-MEDE-A-QUE-VAI-SAIR | carimbo da porta de 23/12 | 22/12 19:45 | PROVA | carimbo de 22/12 tinha uma divergência; [nao verificado: carimbo de 23/12] (app/docs/RELATO.md:259).

POUSO-REGRAVA | pouso da frase na skill | 22/12 19:45 | VENCIDA | logs/POUSO-REGRAVA-NA-SKILL/pouso_1/r.rc:1 rc=0, a34ccafb6 no ar em 22/12 22:07 (app/docs/BACKLOG.md:1420).

PUBLICADOR-NUMA-PASSADA | inteira cj2 dos SELOS-LENTOS | 20/12 10:06 | OBRA | logs/SELOS-LENTOS-CENSO-300/inteira_cj2/r.rc:1 rc=9; falta prova exitosa do comboio; PISTA-PESO fechada posteriormente (app/docs/BACKLOG.md:2950).

PWA-CIRCULO-TEXTO-INTERVALO | pouso_reg6 da ESMERIL | 26/12 17:15 | OBRA | janela exclusiva do registro impede junção na main; falta rc do pouso (app/docs/BACKLOG.md:3044; [nao verificado: pouso_reg6]).

Q-VIVAS-LEITORES-SEM-JUIZ | pouso_ja14 | 20/12 18:13 | VENCIDA | logs/Q-VIVAS-LEITORES-SEM-JUIZ/pouso_ja14/r.rc:1 rc=0, pouso 02f8a79ea (app/docs/BACKLOG.md:1736).

RC1-2-VENCENDO-EXCLUI-VENCIDO | entrada_c1 | 12/12 21:23 | VENCIDA | rc=0 colhido 21:25, 0 afetados (app/docs/RELATO.md:10600); a última linha do PROXIMO diz nada.

RECUSA-DO-ADMIN-DIZ-O-QUE-FAZER | ordem dos escritores de ausência | 30/11 00:51 | VENCIDA | LOST-UPDATE 1b3b1f618 e DP-LOTE d0c687aea no ar; passou a saída simples sem obra própria (app/docs/BACKLOG.md:833,2537,2715).

REGUA-DO-PERIODO | construtor_c1 da dona | 17/12 12:12 | VENCIDA | logs/REGUA-DO-PERIODO-VEM-DA-ESCALA-DE-HOJE/construtor_c1/r.rc:1 rc=0 às 12:23:00.

RELATO-ENXUTO-1212-1305 | pouso CRON | 12/12 13:15 | VENCIDA | CRON pousada 8efc5be9a em 12/12 (app/docs/BACKLOG.md:886), embora o r.rc antigo não exista.

REMEDE-FIM-DE-FESTA-0412 | pouso da E4B | 04/12 23:16 | VENCIDA | dd003c450 pousado, r.rc=0, deploy OK (app/docs/RELATO.md:6708); ainda conferir a célula de contrato (app/docs/BACKLOG.md:850).

RESOLVER-F1 | smoke do Ronald | 22/12 12:18 | PALAVRA | smoke nominal falta demonstrar (app/docs/BACKLOG.md:2592).

ROTULO-APLICADA-SEM-BATIDA | pouso O38 | 20/12 12:47 | VENCIDA | a682f237e em 21/12, obra fechada com O38 (app/docs/BACKLOG.md:2547).

SAIDA-NOTURNA-NO-DIA-CERTO | K1 ORDEM-CADASTRO-CELULA | 21/12 07:50 | VENCIDA | K1 no ar em bdf65214a e 2f0783f3f, 23/12 21:38 (app/docs/BACKLOG.md:2235).

SELO-ALARME-NO-BWRAP-1212-0058 | construtor_c1 | 12/12 00:59 | VENCIDA | logs/SELO-ALARME-NO-BWRAP-1212-0058/construtor_c1/r.rc:1 rc=0, absorvida pela LIMPEZA-2 [nao verificado: linha PROXIMO].

SELO-LE-O-RELATO-ROTACIONADO | volta_c2 | 06/12 19:54 | OBRA | rc=1 por selo de alarme; c3 depois também rc=1 por host, espera cura dos selos (app/docs/RELATO.md:6892,6903,6928). Falta prova exitosa da volta.

SELO-PERFORMANCE-RESPOSTA-NO-FUTURO | inteira_c49b da SAIDA | 13/12 05:13 | VENCIDA | logs/SAIDA-NOTURNA-NO-DIA-CERTO/inteira_c49b/r.rc:1 rc=0; pouso a4ef445af (app/docs/BACKLOG.md:3011).

SELO-SO-QUANDO-MUDA-1212-0840 | construtor_c2 | 12/12 09:34 | VENCIDA | logs/SELO-SO-QUANDO-MUDA-1212-0840/construtor_c2/r.rc:1 rc=0; e2132d093.

SELOS-DE-HOST-VERMELHOS-NO-MAIN | volta_o1 dos SELOS-LENTOS | 18/12 02:15 | OBRA | logs/SELOS-LENTOS-CENSO-300/volta_o1/r.rc:1 rc=1; falta prova verde dessa volta.

SELOS-LENTOS | inteira_k1 do comboio de host | 13/12 13:26 | VENCIDA | logs/SELOS-DE-HOST-VERMELHOS-NO-MAIN/inteira_k1/r.rc:1 rc=0; pouso 9a9ce8eb9 (app/docs/BACKLOG.md:1544).

SITUACAO-LEITOR-CRU | inteira_pouso_c11_p2 | 03/12 19:21 | VENCIDA | logs/SITUACAO-LEITOR-CRU/inteira_pouso_c11_p2/r.rc:1 rc=0 cert=0; pouso c06ed46c7.

SMOKE-NAVEGADOR-NAO-FECHA | pouso da LISTA | 26/12 16:04 | OBRA | leitura do veredito e encerramento do navegador; RELATO registra arquivo da GAVETA em comum (app/docs/RELATO.md:24138,24217); [nao verificado: nome exato do arquivo].

SMOKE-PRAZO-CURTO-DEMAIS | inteira_comboio4 | 13/12 07:19 | VENCIDA | logs/INTERVALO-ABAIXO-DO-MINIMO-1112-0912/inteira_comboio4/r.rc:1 rc=0; pouso 67bf17b71 (app/docs/BACKLOG.md:3012).

SUITE-POR-IMPACTO | decisão Ronald | 05/12 10:52 | PALAVRA | tentativa congelada no CORRIGE-NOITE-0512-1050; [nao verificado: novo aval]. [nao verificado]

TELA-DO-COLAB-NAVEGADOR-V2 | aval novo | 23/12 02:27 | PALAVRA | volta encerrada, bloqueios permanecem; [nao verificado: novo aval].

TELA-VOLTA-AO-CONTEXTO | final_c6d | 04/12 02:50 | VENCIDA | logs/TELA-VOLTA-AO-CONTEXTO/final_c6d/r.rc:1 rc=0 APROVADO; pouso 7869d27e3.

TESTE-RETRATADA-INTERMITENTE | inteira_p1b da ORFAOS | 17/12 00:05 | VENCIDA | logs/ORFAOS-DOS-CENSOS-DE-HOST/inteira_p1b/r.rc:1 rc=0; pouso 242458ef5 (app/docs/BACKLOG.md:3389).

TIPO-NA-FONTE | pouso ATELA e RED item 3 | 06/12 17:03 | PROVA | ATELA pousada effbd15e4 (app/docs/BACKLOG.md:2314); falta provar o RED específico que lê a porta da ata (app/docs/RELATO.md:6744; [nao verificado: RED]).

TOLERANCIA-SEM-LEITOR | INTERVALO na valoração da pausa | 17/12 14:35 (topo 20/12) | VENCIDA | teto da pausa batida no ar d45c06645 em 22/12; INTERVALO fechada (app/docs/BACKLOG.md:1867,2962).

TRAVA-DA-VM-POR-CHEGADA | construtor_t2 ESMERIL | 20/12 21:58 | VENCIDA | logs/ESMERIL-DA-FABRICA/construtor_t2/r.rc:1 rc=0 22:07:44.

TRIAGEM-DAS-PENDURADAS | Codex leitura | 30/11 01:03 | VENCIDA | r.rc=0 01:13, aplicada em b6d106c7d (app/docs/RELATO-ARQUIVO.md:58192,58219).

TRIAGEM-TOPO-1212-1820 | aval corrigido Ronald | 12/12 18:21 | PALAVRA | substituído pelo 1826; nada marcado pelo próprio aval (app/docs/BACKLOG.md:3400).

TRIAGEM-TOPO-1212-1826 | confere/r.rc | 12/12 18:28 | VENCIDA | logs/TRIAGEM-TOPO-1212-1826/confere/r.rc:1 rc=0; aval superado (app/docs/BACKLOG.md:3399).

TRIAGEM-TOPO-1212-1951 | confere/r.rc | 12/12 19:56 | VENCIDA | logs/TRIAGEM-TOPO-1212-1951/confere/r.rc:1 rc=0; fechada com 10 marcas (app/docs/BACKLOG.md:3395).

TXT-RESCISAO-DOMINIO | parte A da FOLHA-GESTAO-ETAPA-2 | 26/12 14:15 | OBRA | usa a lista/gaveta da mesma tela, reorganizada pela parte A; app/folha/views_gestao.py:41-45,84-88 e app/docs/CORTES.md:2208-2209.

UI-GAVETA-ESCRITOR-UNICO | caso real | 18/12 22:38 | PROVA | 1 candidato em 90 dias; falta caso de erro demonstrado (app/docs/BACKLOG.md:3418).

UI-PILULA-HE-CENTRAL-COMPETENCIA-EM-FECHAMENTO | main congelada por COBPARC e O10-D | 17/12 06:40 | VENCIDA | prazo alternativo de 17/12 08:00 passou; 103884bac no ar (app/docs/BACKLOG.md:2316).

UI-RESCISAO | SMOKE e fila de pousos vazia | 06/12 18:16 | SO-ORDEM | deixar até conferir a fila; SMOKE pousou 557110fab (app/docs/BACKLOG.md:860); [nao verificado: fila vazia].

V3-BATERIA-DE-CASOS-PELA-REGRA | O280 | 26/12 11:23 | OBRA | turno aberto com crédito depende da cura O280, motor de cálculo e produtor do período (app/docs/BACKLOG.md:1780,1782).

VAO-DA-JORNADA-JUIZ | contratos estruturais 20/20 | 05/12 18:30 | PROVA | a fatia restante da ESMERIL-V2 ainda requer 20/20 e ! motor (app/docs/BACKLOG.md:2437).

VIGIA-ORFAS-NO-ESTADO | ordem dos instrumentos | 30/11 00:51 | ARQUIVO | bin/relato.sh em comum com PUBLICADOR-NUMA-PASSADA (app/docs/BACKLOG.md:2225,3392; bin/relato.sh:50-53).

VINCULO-DE-HOJE-FORA-DO-CENSO | host_t3 ESMERIL | 21/12 06:22 | OBRA | logs/ESMERIL-DA-FABRICA/host_t3/r.rc:1 rc=9; falta cura do censo no teto e volta verde.

VOLTA-DO-MEIO-1212-0032 | volta_c80 da FOLHA | 12/12 00:36 | OBRA | logs/FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO/volta_c80/r.rc:1 rc=1; falta resultado esperado apesar do próprio pouso 6d4b3f393.

WIZARD-FASE-ALCANCA-A-NAO-EXPORTADA | pouso_e2 | 18/12 03:20 | VENCIDA | logs/WIZARD-FASE-ALCANCA-A-NAO-EXPORTADA/pouso_e2/r.rc:1 rc=0; pouso 283c6f0a1.

## 26/12 19:13 · sessao b375a2750a16 · - · - · origem=Ronald (tmux)

45 obras, VENCIDA 24 | ARQUIVO 3 | LEI 2 | PALAVRA 5 | OBRA 3 | PROVA 6 | SO-ORDEM 2.

A-TELA-PARTE-2 | pouso da FOLGA-TRABALHADA-RESOLVE | 21/12 | OBRA | ambas usam o juiz do botão Resolver dia; FOLGA encerrou sem pouso, redefinir destino (app/docs/RELATO.md:6399; app/docs/BACKLOG.md:1165).
A4-PUSH-E-BOTAO-DA-ESPERA | inteira_cb2/r.rc da UI-PILULA | 20/12 | VENCIDA | rc=0, 20991 testes verdes (app/docs/RELATO.md:4249).
A4-PUSH-FILA-DO-VERIF-PB2 | verif_g3/r.rc do AVISO-ABONO | 20/12 | VENCIDA | rc=0, verificador colhido com um bloqueio próprio do AVISO (app/docs/RELATO.md:4592).
ABONO-X-SAIDA-ANTECIPADA | red_c2b/r.rc e pouso SMOKE | 04/12 | VENCIDA | rc=0 no x_2; SMOKE pousada 557110fab em 06/12 (app/docs/BACKLOG.md:860).
ABRANGENCIA-DOS-QUATRO-INSTRUMENTOS-SEM-PDF | leitura_c1 e chegada dos PDFs | 11/12 | LEI | leitura_c1 rc=0; PR000573 recebido, faltam PR000655 e RS000041 (app/docs/RELATO.md:7715,7734).
ABSOLVIDA-PELA-FOLGA | aval novo | 23/12 | PALAVRA | encerrada sem construir (app/docs/BACKLOG.md:2771).
ANEXO-CORTADO | aval novo do Ronald | 14/12 | PALAVRA | espera expressamente registrada (app/docs/BACKLOG.md:3385).
API-RETIDOS-ROTULO | laco_c8/r.rc | 16/12 | VENCIDA | rc=0, parte 2 fechada sem pouso (app/docs/RELATO.md:11860).
APP-LE-PROXIMA-BATIDA | nova versão nativa | 17/12 | PROVA | contrato para Android e iOS, [nao verificado: versão distribuída com cura] (app/docs/BACKLOG.md:2549).
APP-MENSAGENS | E4C D05 e RAIZ F1 | 20/12 | OBRA | MSG-2 usa porta única criada pela MSG-1 (app/docs/RELATO.md:4272-4273).
ATELA-PERGUNTA-PROPRIA-SEM-PAR | limite Codex até 10/12 04:27 | 10/12 | VENCIDA | pousada em effbd15e4 (app/docs/BACKLOG.md:2314).
ATOMICIDADE-PORTA-NO-MAIN | construtor_c1a/r.rc | 12/12 | VENCIDA | pousada em c3f1a165d (app/docs/BACKLOG.md:2716).
AUDITA-REGISTROS | aval Ronald | 18/12 | PALAVRA | limpeza/reorganização exige aval, [nao verificado: linha do PROXIMO, x_2].
AVAIS-1712 | sombra_1/r.rc | 17/12 | VENCIDA | quatro sondas colhidas rc=0 (app/docs/RELATO.md:15009).
BECO-FATIA-3-EXPORT-FORA | aval novo | 23/12 | PALAVRA | fechada com lista ao DP, apenas nova autorização reabre (app/docs/BACKLOG.md:1563).
BECO-FIO-FECHADO-CELULA-ABERTA | dinheiro_r2331/r.rc | 06/12 23:32 | VENCIDA | DINHEIRO 1 rc=0; pouso efetivo 703fa07b3 após revert (app/docs/RELATO.md:7032,7058).
BLOQUEIO-POR-ACHADO-1212-1840 | confere/r.rc e decisão | 12/12 | VENCIDA | conferência rc=0, aval retirado sem executar; não aplicar texto (app/docs/RELATO.md:10736; app/docs/BACKLOG.md:3398).
BO-[nome]-719 | três dias sem retenção até 03/12 | 30/11 | PROVA | prazo passou, [nao verificado: ausência de retenção nos três dias, x_2]. [nao verificado]
BO-ROTULO-FILA-DO-LAUDO-J1 | pouso_rd5b/r.rc | 20/12 | VENCIDA | rc=0, merge 86c488ede (app/docs/RELATO.md:3716).
BO-ROTULO-TERCEIRO-VOCABULARIO | próxima lavra do Retrato | 19/12 | PROVA | pousada, [nao verificado: conferência dos dias 13 e 16 após lavra] (app/docs/BACKLOG.md:2759).
CANARIO-MODELO | confere_aval/r.rc | 11/12 | VENCIDA | rc=0 e decisão da via registrada (app/docs/RELATO.md:8288).
CASO-DE-ORIGEM-1812-0825 | PETREA e lista | 18/12 | VENCIDA | PETREA 4ea9994d6, lista rc=0 (app/docs/BACKLOG.md:3028; app/docs/RELATO.md:16064).
CENTRAL-DE-ACAO-GAVETA | p19/verif/r.rc | 26/12 19:08 | OBRA | última volta, resultado decide junção ou encerramento (app/docs/BACKLOG.md:3052; x_2, r.rc ausente).
CENTRAL-DE-ACAO-LISTA | pouso da GAVETA | 26/12 19:06 | ARQUIVO | app/chamados/views_resolver.py:84,110; lista e gaveta compartilham frase/juiz de caso (app/docs/CORTES.md:2139).
CERCA-DO-DEV-0612 | janela até 07/12 14:33 | 06/12 | VENCIDA | data ultrapassada, falta verificar medição (app/docs/BACKLOG.md:2431).
CHAMADO-INTERNO-NA-GAVETA-DO-COLAB | construtor_e3/r.rc | 26/12 19:08 | VENCIDA | rc=0 às 19:08:33 no x_2, [nao verificado: linha do rc fora da cópia]; fatia 2 segue em prova.
CHAMADOS-NAO-LIDO-FORA-DA-TELA | fatia 2 CHAMADO-INTERNO e LISTA | 26/12 | ARQUIVO | app/api/views_core.py:311,313; contador compartilhado e universo visível fornecido pela fatia anterior (app/docs/CORTES.md:2258-2263).
[nome]-NA-IMPRESSAO | RAZAO-DA-SOBRA e simulação item 1 | 12/12 | PROVA | RAZAO pousada c45e9d33a, obra fechada pela medida; [nao verificado: simulação original] (app/docs/RELATO.md:6657,10976-10977).
CODEX-CUSTO-POR-OBRA | ordem/vaga | 30/11 | SO-ORDEM | Soltar pouso na vez, pré-requisito CLAUDE-MD-ENXUTO já pousado (app/docs/BACKLOG.md:1001,1123).
CODEX-FAZ-TUDO-WRAPPER-2 | célula velha | 30/11 | VENCIDA | pousada c8fe9d364 (app/docs/BACKLOG.md:2078).
CODEX-UPDATE-1212-0750 | pouso do comboio PAR+INTERVALO | 17/12 | SO-ORDEM | Deixar até Ronald revisar sequência de troca, PAR encerrou sem pouso (app/docs/CORTES.md:862; app/docs/BACKLOG.md:2198).
CONFERENCIA-MAO-DUPLA-1312-1940 | pouso da PETREA | 13/12 | VENCIDA | wrapper e disjuntor pousados 4ea9994d6 (app/docs/BACKLOG.md:3028).
COPIAR-TIPO-PERDE-HORARIO | entrada_c1/r.rc | 12/12 | VENCIDA | rc=0, obra própria não abre (app/docs/RELATO.md:10593; app/docs/BACKLOG.md:835).
CRON-MORTO-APARECE-1212-1226 | entrada/r.rc | 12/12 | VENCIDA | rc=0 (app/docs/RELATO.md:9491).
CRON-NAO-CABE-SOMBRA-155-MIN | data 25/12 04:05 | 23/12 | VENCIDA | prazo passou, [nao verificado: resultado do crons.sh check] (app/docs/BACKLOG.md:890).
CRON-NAO-CABE-SOMBRA-87-MIN | inteira_c22/r.rc | 12/12 | VENCIDA | rc=0, pouso 8efc5be9a (app/docs/RELATO.md:9592; app/docs/BACKLOG.md:886).
CURA-DE-FASE-NO-OP-APOS-FALHA | pouso SELO-LE-O-RELATO-ROTACIONADO | 06/12 | VENCIDA | própria obra pousada e8b7816b9, fechada pela entrada posterior (app/docs/BACKLOG.md:2983; commit no x_2).
CUSTO-DE-COORDENACAO-TURNOS-0912-1830 | limite Codex até 10/12 | 09/12 | VENCIDA | prazo passou, aval substituído (app/docs/BACKLOG.md:3015).
CUSTO-DE-COORDENACAO-TURNOS-1012-0235 | primeiro efeito real de B1 | 18/12 | PROVA | [nao verificado: registro de agente poupado com filho vivo] (app/docs/CORTES.md:926).
CUSTO-DE-COORDENACAO | os dois rc | 02/12 | VENCIDA | pousada ba5074c67 (app/docs/RELATO.md:14160).
DESLIGADO-PORTA-DO-CHAMADO | caso real | 20/12 | PROVA | fatia 2 apenas registrada, [nao verificado: novo caso real] (app/docs/BACKLOG.md:2391).
DIA-DA-BATIDA-JUIZ-UNICO | palavra de Ronald sobre TXT 12 | 26/12 | PALAVRA | medir novamente antes de gerar, cura após entrega declarada (app/docs/BACKLOG.md:1946).
DIETA-CODEX-1212-0055 | inteira_p1/r.rc | 12/12 | VENCIDA | pouso d3b518723 (app/docs/RELATO.md:9609).
DISJUNTOR-B3-TARDIO | ACORDA e V6-FURO-OUTPUT | 04/12 | ARQUIVO | bin/disjuntor.py, V6 fechada sem vez, DISJUNTOR congelada; rever destino (app/docs/BACKLOG.md:2483,2589).
E2-PAI-FECHADO-COM-DISPUTA-VIVA | lei E2 | 30/11 | LEI | quatro perguntas do dossiê e registro sem construir (app/docs/RELATO.md:13212; app/docs/BACKLOG.md:2388).

_7231 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
