# CODEX-ESTADO

> Ultima resposta processada: **17/12/2026 11:36** · publicado em **17/12/2026 11:36** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 17/12 11:36 · sessao ef558444f8bd · O50-CELULA-APOS-DESLIGAMENTO · leitura · origem=Code

RESUMO: verde | proximo: confirmar o pouso de competencia_ja_paga e fechar o PREPARA da origem | onde: app/docs/BACKLOG.md:1507

**Verde de lei para a origem recortada.** O gerador e o regenerador já respeitam o início e o fim inclusivos da EC. A brecha é uma EC que **ainda cobre** o dia depois da demissão efetiva. A origem pode fechar essa brecha nos dois escritores automáticos. A abertura do construtor continua condicionada ao PREPARA. `app/escala/alimentacao.py:213–224`, `app/ponto/portas/celula.py:281–307`, `app/ponto/portas/celula.py:1033–1044`, `app/docs/LEIS.md:59`, `app/docs/BACKLOG.md:1507`, `x_2_aval.txt:1–2`.

## As cinco perguntas

**1. Aviso prévio e desligado sem D — DECISÃO TÉCNICA (PARADA 5): usar D declarada após a efetivação.** O BUG 96 mantém a escala viva durante o aviso e consuma a saída no ato efetivo. O corte do juiz e sua docstring confirmam quando `esta_desligado` vira verdadeiro. O O66 usa o mesmo estado para julgar exigibilidade pós-D. LU-13 dá a fronteira `dia > D` para o passivo. Essas fontes sustentam o recorte efetivo. O horizonte pós-D enquanto o aviso segue agendado fica fora desta fatia. O juiz bitemporal responde pela vigência da EC e o glossário identifica essa autoridade. `app/colaboradores/management/commands/efetivar_desligamentos_agendados.py:1–14`, `app/colaboradores/services/desligamento.py:26–38`, `app/colaboradores/services/desligamento.py:140–187`, `app/docs/CORTES.md:446`, `app/docs/CORTES.md:533`, `app/docs/CORTES.md:563`, `app/docs/PROMPTS.md:3551`, `app/docs/GLOSSARIO.md:27`, `app/escala/services/leitor_celula.py:38–67`.

- **D vazia:** o campo é anulável e o backfill existente pula e relata o caso. A origem pode adotar esse recorte: aplicar o veto temporal só com D conhecida e deixar a falta de data para conferência cadastral. `data_fim` segue dizendo até onde aquela EC cobre. Uma fonte substituta para D está [nao verificado]. O x_5 tem **zero dias e pessoas observados** sem D ou no estado agendado no momento da leitura. O alcance de antecipar o corte desde o agendamento está [nao verificado]. **A origem pode abrir em lei com esse recorte.** `app/colaboradores/models.py:323–325`, `app/colaboradores/management/commands/fechar_vinculo_de_desligado.py:33–47`, `app/escala/alimentacao.py:213–224`, `x_5_censo.txt:3`.

**2. Readmissão versus EC futura órfã — RESPONDIDA PELA LEI `app/docs/BACKLOG.md:1509`: preservar a readmissão pela porta própria e a vigência do vínculo que o admin declarar.** A porta `executar_reativacao` volta a pessoa a ativo, limpa a demissão e registra `HistoricoVinculo(motivo='reativacao', data=localdate())`. A data do evento comprova a reativação pela UI. O início da cobertura vem da EC que o admin vincula. A porta comum exige readmissão para vincular quem está desligado, e um salvamento explícito pode reaproveitar uma EC da mesma data de início. Logo, o PK ou uma data de início posterior a D, isoladamente, são insuficientes. `app/docs/PROMPTS.md:2220`, `app/docs/BACKLOG.md:1506–1509`, `app/colaboradores/services/colaborador.py:21–29`, `app/colaboradores/services/desligamento.py:273–297`, `app/colaboradores/services/historico_vinculo.py:20–27`, `app/colaboradores/services/vinculo.py:92–104`, `app/colaboradores/services/vinculo.py:250–262`.

- **Limite dos juízes:** `vinculo_do_dia` e `_outro_vinculo_cobre` respondem por cobertura. A L-021 impede `fim < início`, e `fechar_vinculos_ativos` deixa a EC futura recusada. Isso explica como surge a órfã. A reconstrução do intervalo **anterior** à reativação segue registrada como pergunta própria. A origem pode abrir sem reconstruí-lo nem gravar EC. O x_5 mostra **199 dias** de EC iniciada após D, com **4–15 pessoas** possíveis. Readmissões confirmadas nesse grupo estão [nao verificado]. `app/docs/LEIS.md:72`, `app/docs/GLOSSARIO.md:27`, `app/docs/BACKLOG.md:3397`, `app/escala/alimentacao.py:281–298`, `app/ponto/management/commands/gerar_celulas.py:269–287`, `app/colaboradores/services/vinculo.py:663–669`, `app/colaboradores/services/vinculo.py:853–863`, `x_5_censo.txt:3`.

**3. Guarda de batida — LACUNA REAL no passivo: a proteção adicional vale por dia ou pela pessoa inteira, e inclui a retratada?** LU-13 formula a ressalva sobre a célula. O O66 encaminha a pessoa com batida pós-D ao DP, e T4.2 faz essa triagem uma vez por pessoa, pela primeira batida apurável a partir da meia-noite civil de D+1. A L-025 exclui retratada da apuração e preserva o cru na apresentação. A L-085 atribui a cauda a D, a L-132 separa uma jornada nova após troca real de vínculo, e o juiz de apresentação atribui a órfã ao dia civil e reapresenta a retratada. Essas fontes dão os universos e o dono da marca. A direção da LU-13 e o contrato retirado deixam em aberto qual universo veta **a reescrita**. A L-030 preserva a batida de chão. `app/docs/CORTES.md:563`, `app/docs/PROMPTS.md:2421`, `app/docs/PROMPTS.md:3551`, `app/docs/LEIS.md:76`, `app/docs/LEIS.md:78`, `app/docs/LEIS.md:119`, `app/docs/LEIS.md:155`, `app/docs/GLOSSARIO.md:28`, `app/escala/services/leitor_celula.py:38–59`, `app/ponto/turnos.py:2992–3024`, `app/ponto/turnos.py:3027–3054`, `app/ponto/turnos.py:3117–3137`, `app/docs/RELATO-ARQUIVO.md:45457`.

- **A — guardar o dia da marca**, pela atribuição existente, incluindo a órfã civil e a retratada se a guarda for pelo cru. Custo: apurar o mapa por dia e manter a triagem da pessoa para o DP. Na 11, sobra um teto de **1.123 dias / 81 pessoas** para o passivo após a guarda de batida. Incluir retratada ou usar o civil como proteção adicional muda **0 dias / 0 pessoas observados** no x_5. `app/ponto/turnos.py:3027–3054`, `app/ponto/turnos.py:3117–3137`, `x_5_censo.txt:3`.
- **B — guardar também a pessoa inteira** quando o O66 a classifica para DP. Custo: deixar para o DP inclusive dias sem marca própria. Na 11, o teto cai a **1.057 dias / 75–77 pessoas**. A proteção adicional retira **66 dias de 4 pessoas** da seleção de A. Esses tetos antecedem a triagem de afastamento e o DIFF. **A origem pode abrir sem escolher a guarda do passivo.** `app/docs/PROMPTS.md:3551`, `app/escala/services/leitor_celula.py:45–59`, `x_5_censo.txt:3`.

**4. Remover com trilha — DECISÃO TÉCNICA (PARADA 5) para a forma; LACUNA REAL para o alcance retroativo do passivo.** Para a célula além da vigência, o corte de 05/09 documentado na porta já dá a forma: conservar a linha, pôr `trabalha=False` e retirar os marcos. Apagar a linha também desancoraria a FK da pergunta. L-020, L-007 e o ADR exigem denúncia na célula e trilha do ato, com anterior, posterior, autor e motivo. A porta hoje grava `dna_anterior`, `regenerada_em` e `regeneracoes` nesse ramo só para futura ou dia com cobrança viva. LU-13 aponta para depois de D e LU-14 para remoção com trilha. O BACKLOG mantém a pergunta da LU-14 e exige `!` retroativo. O contrato retirado e o alcance estritamente futuro do suplemento atual deixam sem fecho a passagem de **D+1 até hoje** no apply da O50. `app/docs/LEIS.md:65`, `app/docs/LEIS.md:71`, `app/docs/LEIS.md:171`, `app/docs/ADR/0003-celula-tres-naturezas.md:20–30`, `app/docs/GLOSSARIO.md:11`, `app/docs/CORTES.md:563–564`, `app/docs/PROMPTS.md:2179`, `app/docs/PROMPTS.md:2421`, `app/docs/BACKLOG.md:1507`, `app/docs/RELATO-ARQUIVO.md:45454–45457`, `app/ponto/portas/celula.py:281–327`, `app/chamados/models.py:2930–2932`, `app/ponto/services/cadastro_futuro.py:8–27`.

- **A — só depois do dia civil do ato.** Reaproveita o alcance do suplemento atual. Custa deixar o estoque histórico para decisão posterior. Tomando 17/12 como dia do ato, o x_5 tem **0 dias / 0 pessoas** nesse alcance, pois as janelas terminam em novembro. `app/ponto/services/cadastro_futuro.py:8–27`, `app/ponto/janelas.py:22–33`, `x_5_censo.txt:3`.
- **B — de D+1 em diante, incluindo o passado elegível.** Custa demonstrar reversão e denúncia por linha, tratar separadamente a EC órfã que ainda cobre e obter o `!` sobre o DIFF. Na 11, os tetos são **1.123 dias / 81 pessoas** por A da pergunta 3 ou **1.057 / 75–77** por B, antes da pergunta 5. Quantos dias estão entre D+1 e o dia de cada ato individual está [nao verificado]. **A origem pode abrir sem esse fechamento.** `app/docs/CORTES.md:563–564`, `app/docs/BACKLOG.md:1507`, `app/ponto/portas/celula.py:281–357`, `x_2_aval.txt:1`, `x_5_censo.txt:3`.

**5. Afastamento no dia — RESPONDIDA PELA LEI para a origem; LACUNA REAL para o passivo.** `11-SEM-CELULA` manda gerar célula para afastado com EC vigente. O afastamento cobre a célula, e `AFASTADO-NAO-SE-COBRA` governa emissão. `afastado_hoje(colab, dia=..., para=...)` responde pelo afastamento no dia, inclusive para consulta em contexto de cobrança. Nenhuma dessas regras define o afastamento como veto adicional do passivo pós-D. Esse veto apareceu na revisão do contrato retirado. LU-13 e LU-14 não o enumeram. **A origem pode abrir:** continua gerando para o afastado com EC vigente. `app/docs/PROMPTS.md:1276`, `app/docs/PROMPTS.md:1328`, `app/docs/PROMPTS.md:2421`, `app/docs/BACKLOG.md:1818`, `app/docs/BACKLOG.md:1859`, `app/docs/CORTES.md:533`, `app/docs/CORTES.md:563–564`, `app/docs/RELATO-ARQUIVO.md:45457`, `app/core/juizes.py:281–285`, `app/ponto/turnos.py:2857–2864`, `app/ponto/portas/celula.py:995–1001`.

- **A — manter os dias afastados na triagem comum.** Custo: provar no DIFF os efeitos sobre cobertura, ata e cobrança. O teto da 11 continua o da pergunta 3. **B — excluir dia coberto por afastamento.** Custo: cruzar a célula com `afastado_hoje` no dia e declarar a finalidade da consulta. O x_5 não traz ausência ou afastamento por dia. Dias e pessoas excluídos por B estão [nao verificado]. `app/ponto/turnos.py:2857–2890`, `app/docs/ADR/0003-celula-tres-naturezas.md:59–62`, `x_5_censo.txt:3`.

## Menor fatia da origem

**Regra:** a escrita automática só pode criar ou promover um dia para `trabalha=True` com EC vigente e, se `esta_desligado` confirmar a saída e houver D declarada, até D inclusive. As autoridades existentes são `vinculo_cobre_a_data` para a EC e `esta_desligado` para o estado. T4.2 responde por exigibilidade e triagem DP, inclusive pela ata no próprio D. A decisão de escrita cabe na porta da célula, nos dois sítios abaixo. `app/docs/LEIS.md:59–60`, `app/docs/GLOSSARIO.md:11–12`, `app/escala/alimentacao.py:213–224`, `app/colaboradores/services/desligamento.py:26–38`, `app/escala/services/leitor_celula.py:38–67`.

1. `gerar_celulas_periodo`, antes do `create` automático. `app/ponto/portas/celula.py:1033–1044`.
2. `regenerar_celulas_vinculo`, no ramo de EC que cobre o dia, antes de criar ou promover para trabalho. Células já verdadeiras depois de D ficam para o DIFF. `app/ponto/portas/celula.py:332–357`, `x_2_aval.txt:1`.

**Sim, vale esperar a efetivação para usar D nessa fatia.** A geração está declarada às 05:50 e a efetivação às 06:06. Assim, previsão pós-D feita enquanto a pessoa ainda está no aviso pode virar estoque. O veto começa com o estado efetivado, e o estoque segue para a porta do passivo. `app/config/crons.py:467`, `app/config/crons.py:478–482`, `app/colaboradores/services/desligamento.py:140–187`, `x_2_aval.txt:1`.

| RED, com a resposta escrita antes do código | Resposta pela regra |
|---|---|
| D−1 e D cobertos, com trabalho pelo ciclo | Geram normalmente. D sem batida segue a regra de retenção da saída. `app/escala/alimentacao.py:222–224`, `app/docs/BACKLOG.md:1509`, `app/docs/PROMPTS.md:3552`. |
| D+1 efetivo, EC aberta, fim posterior a D ou EC futura órfã | Nas duas portas, zero criação ou promoção para `True`. Comparar cadastro e a célula preexistente já verdadeira antes/depois. `app/docs/CORTES.md:533`, `app/docs/CORTES.md:563`, `app/ponto/portas/celula.py:332–357`, `app/ponto/portas/celula.py:1033–1044`, `x_2_aval.txt:1`. |
| Fim da EC sem demissão, aviso ainda ativo, D ausente, afastado e retorno com EC vigente | A EC vencida segue recusada. Aviso e D ausente seguem a vigência declarada. Afastado com cobertura e readmitido com EC legítima seguem gerando seus dias. `app/escala/alimentacao.py:213–224`, `app/colaboradores/services/desligamento.py:140–164`, `app/colaboradores/services/desligamento.py:273–297`, `app/docs/PROMPTS.md:1328`. |
| Turno começa em D e sai após meia-noite. Caso separado com marca própria pós-D | A cauda pertence a D. Preservar a marca e a célula existente, com a triagem DP do O66 para o segundo caso. `app/docs/LEIS.md:119`, `app/docs/LEIS.md:155`, `app/ponto/turnos.py:3027–3054`, `app/docs/PROMPTS.md:3551`. |

O RED que deve morder na cópia é a EC ainda vigente produzindo `True` depois de D efetiva. Os demais casos fixam as bordas. A resposta vem antes do código, conforme L-110. Execução de testes [nao verificado]. `app/docs/LEIS.md:138`, `app/ponto/portas/celula.py:332–357`, `app/ponto/portas/celula.py:1033–1044`.

## Fila, entrada e árvore

**Fila — a condição escrita vale para o PREPARA da O50, inclusive para abrir a origem.** Tecnicamente, `competencia_ja_paga` é dependência da triagem do passivo. Documentalmente, o COMPLEMENTO-3 condicionou o **PREPARA** ao pouso. O aval novo ordena origem → DIFF por empresa e competência → `!` próprio → apply pela porta → O155. Ele manda seguir a fila. Pouso do juiz, dispensa literal e recibo do PREPARA [nao verificado]. K6/K9 medem TXT e holerite. A 10 das empresas 2/3/4 tem corte de pago fora, e a 09 tem veto próprio. O selo da 09 fica nomeado fora do zero, com o gravado comparado e `previsto_em` conferido à parte se incluído no selo, pois o hash existente o exclui. `app/docs/BACKLOG.md:1507`, `app/docs/BACKLOG.md:1601`, `app/docs/BACKLOG.md:2526`, `app/docs/PROMPTS.md:2421`, `app/docs/CORTES.md:435`, `app/docs/CORTES.md:589`, `app/folha/export.py:668–740`, `app/ponto/portas/regen_exportada.py:62–74`, `CLAUDE.md:223–226`, `x_2_aval.txt:1–2`.

**ENTRADA-DE-OBRA — a vigência declarada já funciona; o veto pós-demissão efetiva ainda falta.** Cabe na origem pelos dois sítios acima. Cadastro individual pode resolver casos do DP. O defeito comum é reproduzível estaticamente nos dois escritores quando recebem EC que cobre o dia indevido. O x_5 mede o estoque, suficiente para mostrar mais de 10 pessoas no problema observado. A quantidade de novos nascimentos que a cura evitaria e o efeito em dinheiro estão [nao verificado]. `CLAUDE.md:233–238`, `app/docs/LEIS.md:59`, `app/ponto/portas/celula.py:332–357`, `app/ponto/portas/celula.py:1033–1044`, `x_5_censo.txt:3`.

| Caminho no x_5 | 09 | 10 | 11 | Dias-colaborador | Pessoas distintas possíveis |
|---|---:|---:|---:|---:|---:|
| Fora da vigência **atual** | 279 | 1.047 | 1.055 | **2.381** | **79–179** |
| EC começa após D | 61 | 62 | 76 | **199** | **4–15** |
| Sem geradora, vínculo sem fim, vínculo com fim posterior | 0 | 0 | 0 | **0** | **0** |
| **Total** | **340** | **1.109** | **1.131** | **2.580** | **81–194** |

Os dias vêm da soma dos estratos de `x_5_censo.txt:3`. Para pessoas, a soma das contagens por estrato dá o teto. O piso usa apenas grupos comprovadamente distintos pela empresa, pela presença de batida apurável pós-D da pessoa e, na mesma competência, pelo holerite. O total deduplicado está [nao verificado]. Os **340 dias da 09** estão guardados. Outros **146 dias** têm holerite publicado na 10. Todos os **2.580** têm `gerada_em` anterior ao lançamento correspondente. Portanto, o x_5 comprova **zero nascimentos depois do lançamento**. O valor de `trabalha` na data do ato e a causa de cada linha estão [nao verificado]. Para o total deste anexo, o número reproduzível é **2.580**. A correspondência com os **2.111** mencionados no dossiê está [nao verificado]. `x_5_censo.txt:3`, `app/folha/export.py:717–737`, `app/escala/models.py:1841–1846`, `app/escala/models.py:1862–1868`.

**Árvore — DECISÃO TÉCNICA (PARADA 5): cópia própria da `main` certificada, com a PAR já incorporada se ela tiver pousado quando chegar a vaga.** O x_4 lista `app/ponto/portas/celula.py` na PAR, na O10-D, na FOLHA-ONLINE-DEFASAGEM e na FOLHA-MAIS-FERIADO. A PAR tem prioridade de pouso e a volta 21 está em parada no RELATO da cópia. O arquivo comum exige coordenação em série. Dependência dos dois sítios da O50 em algum trecho novo da PAR, conflito textual e HEAD atual de cada árvore estão [nao verificado]. A candidata da PAR fica para a integração certificada da própria PAR. `x_4_em_voo.txt` (seções das quatro obras), `app/docs/LEIS.md:63`, `app/docs/BACKLOG.md:2006`, `app/docs/BACKLOG.md:2160`, `app/docs/RELATO.md:5`, `.claude/skills/paradas-e-avais/SKILL.md:40–46`, `.claude/skills/raias-e-pouso/SKILL.md:35–46`.

## 17/12 11:35 · sessao 71fd3758a6d0 · PAR-PELO-TURNO · construtor · origem=Code

RESUMO: achado | proximo: Code rodar o recorte PostgreSQL, os REDs e os 12 mutantes | onde: app/ponto/services/fechamento.py:1200

A aprovação individual volta a reler o mensal sob trava. O recálculo da exportada volta a adquirir a trava no `atomic` do adquirente, com `savepoint=False`, e o censo inclui a lavra síncrona do passivo aberto. `app/ponto/services/fechamento.py:1198` · `app/ponto/services/fechamento.py:1622` · `app/ponto/tests/test_s4_ninguem_recalcula_para_ler.py:52`

Passaram 65 testes sem banco, incluindo os de publicação da batida retroativa e da regeneração. Em verificações em memória, passaram também o censo e os dois selos de leitura. O erro técnico injetado em `rubricas_por_dia` chegou ao chamador como a instância original em `__cause__`. A sintaxe dos arquivos editados, `git diff --check` e a aplicação do patch do mutante 7 passaram. O recorte integral, os REDs transacionais, a classe `FeriadoUmJuizLavraturaSemBancoTest` no ambiente Django e a morte dos mutantes ficam **[nao verificado]**. `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:189` · `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:267` · `app/ponto/tests/test_e5_fechamento_como_leitura.py:35` · `app/ponto/services/fechamento.py:1501` · `app/ponto/services/fechamento.py:1549`

### Causas das 50 ocorrências do x_1

| Classe e casos | Causa e garantia preservada |
|---|---|
| `PortaFolhaIdempotenteTest`, aprovação e reabertura 2×. `ParMensalTest`, aprovação primeiro e recálculo primeiro. **3 erros.** | **Defeito do código novo.** `aprovar` referenciava `FechamentoMensal` sem import no seu escopo. O import local permite chegar à releitura travada e à proteção do `save` que recusa a segunda aprovação individual. O teste antigo da Folha permanece com as mesmas asserções. `app/ponto/services/fechamento.py:1622` · `app/ponto/models.py:499` · `app/folha/tests/test_porta_folha.py:57` · `app/ponto/tests/test_par_escritor_unico.py:343` |
| `ParPassivoTest`, um plantio, dois com vizinha, passivo aberto, veto e falha na diária ou na Pauta. **5 erros.** | **RED novo mal montado.** `EventoCelula.colaborador_id` é `IntegerField`, sem FK `colaborador`. O pedido financeiro é identificado pelo JSON presente. A comparação de rollback agora inclui também os eventos sem pedido e confere a identidade da exceção da diária ou da Pauta. `app/escala/models.py:2001` · `app/ponto/portas/celula.py:1103` · `app/ponto/tests/test_par_escritor_unico.py:67` · `app/ponto/tests/test_par_escritor_unico.py:163` |
| `NinguemRecalculaParaLerTest`, chamada fora do censo. **1 falha.** | **Omissão da obra no censo.** A chamada nova é **porta de escrita do passivo aberto**, no `atomic` do plantio e com sucesso exigido. A entrada nomeia essa porta. O selo continua recusando chamadas de escrita fora do censo. `app/chamados/services/passivo_validado.py:426` · `app/chamados/services/passivo_validado.py:546` · `app/ponto/tests/test_s4_ninguem_recalcula_para_ler.py:52` · `app/ponto/tests/test_s4_ninguem_recalcula_para_ler.py:106` |
| `RegenPrevistoExatoORMTest`, recálculo exportado no `atomic` do adquirente. **1 falha.** | **Defeito do código novo.** A f7 removeu o `atomic(savepoint=False)` do ramo que lê o pago para publicar sua própria Pauta. O ponto da consulta passou de `[(None,)]` para `[()]`. Restaurei esse contexto, com a releitura sob `FOR UPDATE`. A asserção original fica no lugar. `app/ponto/services/fechamento.py:1198` · `app/ponto/tests/test_regen_previsto_exato_orm.py:114` |
| `FechamentoComoLeituraTest`, ramo de leitura não persiste. **1 erro.** | **Âncora do teste antigo.** O selo cortava o fonte no `elif fechamento.status` que a unificação das cifras substituiu. O recorte agora termina no `else` correspondente. Continua exigindo coleta e vetando `save`, `update` e `create` no ramo de leitura. `app/ponto/services/fechamento.py:1393` · `app/ponto/tests/test_e5_fechamento_como_leitura.py:48` |
| `FormaDaPortaTest`, `reparar` e `_trabalhar_o_par` com `hoje=None`. **2 erros.** | **Dublês antigos nos controles com data válida.** A extração fornece corpos selecionados, enquanto o módulo real importa `travar_entrega` e `AtoDoPlantioMudou`. A ausência do primeiro dispara o erro e a do segundo o mascara ao avaliar o `except`. O `transaction` sintético também carecia de `get_connection`. Completei o ambiente do controle e preservei a recusa antes de classificar, escrever ou mexer no placar quando a data é `None`. `app/ponto/tests/test_cadastro_futuro_sem_banco.py:30` · `app/chamados/services/passivo_validado.py:42` · `app/chamados/services/passivo_validado.py:46` · `app/chamados/services/passivo_validado.py:448` · `app/ponto/tests/test_cadastro_futuro_c5e.py:205` |
| `DiaDoPassivoValidadoTest`, saída overnight sem origem, faixa anterior sem `data_evento`, primeira entrada exportada, recusa de slot do outro lado do corte e saída com dia forte. **5 erros.** | **Dublê antigo.** O executor por fonte deixa imports e classes fora do ambiente. Faltava `travar_entrega`, e a avaliação do `except` com `RegenRecusadaDoPar` ausente mascarava esse primeiro erro. Os nomes existem no módulo real. Atualizei o ambiente e a chamada esperada da REGEN com `inicio_efeitos=0`. As asserções de dia, competência, recusa, plantio e Pauta continuam. `app/chamados/tests/e4_apoio.py:52` · `app/chamados/services/passivo_validado.py:46` · `app/chamados/services/passivo_validado.py:518` · `app/chamados/tests/test_dia_batida_c1.py:44` · `app/chamados/tests/test_dia_batida_c1.py:120` |
| `PassivoReleituraTest`, mudança do corte da Empresa. **1 erro.** | **Intercalação antiga do teste.** O escritor concorrente tentava alterar Empresa no gancho de Colaborador, enquanto o passivo já segurava Empresa e esperava o concorrente. Nesse caso, o teste agora confirma a atualização na outra sessão antes da trava de Empresa, depois da classificação. Mantém o PID distinto, a recusa pela releitura e a verificação de ausência de plantio. `app/chamados/services/passivo_validado.py:428` · `app/chamados/tests/test_e4c_f5_passivo_releitura.py:82` · `app/chamados/tests/test_e4c_f5_passivo_releitura.py:158` |
| `RazaoSobraC6TxtTest`, carimbo lê turnos gravados nos dois sentidos. **1 erro.** | **Âncora do teste antigo.** O recorte até `if _n_auto` passou a incluir os `return` da validação do TXT, compilados fora de função. O teste extrai até a importação do montador e continua cobrando os três vereditos e a lista exata de candidatos ao carimbo. `app/folha/views.py:226` · `app/folha/views.py:231` · `app/ponto/tests/test_razao_sobra_c6_txt_sem_banco.py:46` |
| `FeriadoUmJuizLavraturaSemBancoTest`, C10 R1/R2/R3/R5/R7, falha SQL da alimentação, falha no `bulk_create` do oráculo, C13 alimentação, `ValueError` genérico, recusa de procedência e falha de escrita nas versões motor/oráculo, C14 resumo zero/duas falhas, C5 falha na primeira lavra e C7 par sem procedência. **14 falhas e 2 erros.** | **Dublê comum antigo.** O par `(mensal, criado)` estava configurado no gerente direto. A consulta travada recebia um `Mock` impossível de desempacotar, antes das cifras, das duas lavras e das falhas injetadas. A fixture agora oferece a consulta travada, os atributos reais da linha, `save(update_fields=...)` e a resposta em memória do leitor de retenções. As asserções de valores, contadores, savepoint, procedência, rollback e causa original foram preservadas. `app/ponto/services/fechamento.py:1201` · `app/ponto/tests/test_feriado_um_juiz.py:285` · `app/ponto/tests/test_feriado_um_juiz.py:365` · `app/ponto/tests/test_feriado_um_juiz.py:608` |
| `EventoDoMensalTest`, anotação que destroca tipo, entrada após recálculo, saída após gravar três, batida agrupada, retroativas em exportada e trancada/guardada, geração, lavra isolada e as duas regenerações de frota. `RazaoSobraC11Test`, batida sem foto. `RazaoSobraFechamentoTest`, exportada com mudança, exportada igual e sobra parcial. **7 falhas e 7 erros.** | **Dublê compartilhado antigo.** A lista única de cifras passou a ler `motivos_espelho` e `causa_espelho` também no aberto. O mensal real tem esses campos. A falha do dublê saía diretamente nos sete erros e era registrada pelo callback nos sete casos de publicação vazia. Completei o mensal em memória e a assinatura de `save`. Permanecem as contagens por competência, os controles de retroativa e GUARDA, a leitura pelo ID e as asserções de sobra, aviso e foto. `app/ponto/models.py:455` · `app/ponto/services/fechamento.py:1427` · `app/ponto/services/fechamento.py:2229` · `app/ponto/tests/test_razao_sobra_fechamento.py:32` · `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:189` · `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:551` |

O montador e o validador reais, executados em memória, produziram e recusaram um registro de **44 caracteres** com matrícula de 11 dígitos. O `zfill(10)` conserva o dígito excedente e o layout exige 43 caracteres. O campo `codigo_dominio` comporta 20. Em outro ensaio em memória, uma causa de Pauta de 600 caracteres excedeu o teto de 500, levantou `RegenRecusadaDoPar` com `ValueError` como causa e chegou a zero chamadas de escrita. Ocorrência desse estouro de Pauta no x_1 **[nao verificado]**. `app/colaboradores/models.py:311` · `app/folha/export.py:34` · `app/folha/export.py:266` · `app/pautas/models.py:89` · `app/pautas/services.py:148` · `app/chamados/services/passivo_validado.py:236`

### Cura e provas

| Defeito | Cura | Teste que cobra | Quem mais lê | [nao verificado]
|---|---|---|---|
| Dupla lavra do passivo | Empresa antes de Colaborador. O ato exige uma lavra bem-sucedida antes de consumir o pedido do alvo. A vizinha mantém encaminhamento. `app/chamados/services/passivo_validado.py:428` · `app/chamados/services/passivo_validado.py:546` · `app/ponto/portas/regen_exportada.py:286` · `app/ponto/services/efeito_mensal.py:23` | Um e dois plantios, vizinha, aberto, veto, rollback e batida de chão após commit. `app/ponto/tests/test_par_escritor_unico.py:137` · `app/ponto/tests/test_par_escritor_unico.py:163` · `app/ponto/tests/test_par_escritor_unico.py:189` | Selo do TXT, calendário e cartão. `app/folha/porta_export.py:624` · `app/colaboradores/services/calendario.py:395` · `app/relatorios/cartao_pela_celula.py:418` |
| Recálculo × aprovação | Os dois atos releem sob trava. O escritor usa a lista única de cifras. A aprovação individual grava o carimbo e `atualizado_em`. `app/ponto/services/fechamento.py:1198` · `app/ponto/services/fechamento.py:1432` · `app/ponto/services/fechamento.py:1622` | Duas conexões em ambas as ordens, lote e segunda individual recusada. `app/ponto/tests/test_par_escritor_unico.py:343` · `app/ponto/tests/test_par_escritor_unico.py:376` · `app/ponto/tests/test_par_escritor_unico.py:391` | Leitura do mensal. `app/ponto/services/fechamento.py:2129` |
| Crédito dobrado | A admissão do par usa o vínculo do dia antes das rubricas. A REGEN ainda registra os dias ambíguos. `app/ponto/services/fechamento.py:265` · `app/ponto/services/fechamento.py:432` · `app/escala/alimentacao.py:240` · `app/ponto/portas/regen_exportada.py:242` | 240 min nas duas ordens, com controles de geradora, cobertura única e virada. `app/ponto/tests/test_par_escritor_unico.py:258` · `app/ponto/tests/test_par_escritor_unico.py:286` · `app/ponto/tests/test_par_escritor_unico.py:296` | Espelho, Gestão HE e selo do TXT. `app/ponto/services/espelho.py:1213` · `app/ponto/services/gestao_he.py:256` · `app/folha/porta_export.py:624` |
| TXT carimbado antes da recusa | Montagem com os objetos já lidos, validações de vazio e layout, carimbo, trilha e registro no mesmo `atomic`. O montador admite aberto e aprovado. `app/folha/views.py:226` · `app/folha/views.py:247` · `app/folha/export.py:799` | Lote misto, vazio, falha no registro e controle válido com o crivo do turno aberto. `app/folha/tests/test_txt_carimba_depois_do_layout.py:61` · `app/folha/tests/test_txt_carimba_depois_do_layout.py:76` · `app/folha/tests/test_txt_carimba_depois_do_layout.py:90` | Histórico e download. `app/folha/views.py:504` · `app/folha/views.py:538` |
| Pauta da 09 comparava o pago consigo | Pago da foto. Devido do escritor com `somente_leitura=True` e `calcular_devido=True`. `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:121` | Dois valores na Pauta e hashes do mensal, da diária e do TXT antes e depois. `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:413` | DP pela Pauta e leitores da foto guardada. `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:194` · `app/ponto/services/fechamento.py:814` |

**Retrato parcial.** A lavra oficial cobre `minutos_abonados`, `minutos_previstos` e `minutos_realizados` com os mesmos três mapas de `por_dia_da_grade`. Cobre `horas_reflexo_dsr` e `saldo_banco_horas` na linha de ajuste, a partir do mensal. A substituição das linhas da versão elimina os valores antigos. O carimbo da diária passa a descrever a própria lavra. A REGEN fica com o plano de células, a comparação antes/depois e a trilha. O retrato parcial segue na porta de manutenção. `app/ponto/services/fechamento.py:1342` · `app/ponto/services/fechamento.py:1457` · `app/ponto/services/dia_pago.py:382` · `app/ponto/services/dia_pago.py:393` · `app/ponto/services/dia_pago.py:497` · `app/ponto/services/dia_pago.py:537` · `app/ponto/portas/regen_exportada.py:293` · `app/ponto/management/commands/lavrar_dias_pagos.py:125`

Uma lavra futura admitida pode mudar cifras do mensal aberto ou aprovado, rubricas e minutos das linhas `DiaPago` e valores da linha de ajuste onde havia dupla admissão ou onde o plantio trouxe fato novo. Quantidade e magnitude em produção **[nao verificado]**. A Pauta da 09 pede o devido em memória e o RED confere a integridade das três fotos. `app/ponto/services/fechamento.py:432` · `app/ponto/services/fechamento.py:1432` · `app/ponto/services/dia_pago.py:382` · `app/chamados/services/passivo_validado.py:539` · `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:413`

### Mutante com âncora nova

**7. Trava sem releitura.** O escritor obtém a instância antes da trava e descarta a linha lida pelo `FOR UPDATE`. O RED de aprovação primeiro cobra a escolha do ramo aprovado. Os outros onze conservam as âncoras da f7. A execução do mutante fica **[nao verificado]**. `app/ponto/services/fechamento.py:1198` · `app/ponto/tests/test_par_escritor_unico.py:376`

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -1198,9 +1198,10 @@
                     avisar_dp = not pauta_dp_propria and colab.empresa_id in _exportadas
                     # Conserva a trava do pago no atomic do adquirente e relê o ramo também nos demais atos.
                     with transaction.atomic(savepoint=False) if avisar_dp else nullcontext():
-                        fechamento, criado = FechamentoMensal.objects.select_for_update().get_or_create(
+                        fechamento, criado = FechamentoMensal.objects.get_or_create(
                             colaborador=colab, mes=mes, ano=ano, defaults={'status': 'aberto'},
                         )
+                        FechamentoMensal.objects.select_for_update().get(pk=fechamento.pk)
                     if avisar_dp:
                         from ponto.portas.regen_exportada import hash_do_gravado, valores_do_gravado
 
```

## 17/12 11:34 · sessao 82d3060cf537 · BO-ROTULO-TERCEIRO-VOCABULARIO · verificador · origem=Code

RESUMO: bloqueia 2 | fila 7 | proximo: corrigir a indicação de quem deve responder e tornar o desfecho visível no histórico | onde: app/templates/chamados/partials/_card_atendimento.html:18

## BLOQUEIO

1. **O cartão atribui ao DP uma pendência do colaborador.** Na aba **Pendências**, o mesmo cartão pode mostrar `Com o DP` para um chamado `aberto` e oferecer `Enviar resposta` para uma pergunta que o colaborador ainda precisa responder. A regra da fila chama esse caso de `cobrar`, com a ação do lado do colaborador. O diff troca o antigo `Aberto` por uma indicação de responsabilidade que o código do cartão pode contradizer. O selo precisa renderizar uma pendência real de resposta e conferir a mensagem junto do botão. `app/templates/chamados/meu_atendimento.html:126` `app/templates/chamados/partials/_card_atendimento.html:18` `app/templates/chamados/partials/_card_atendimento.html:165` `app/chamados/services/verbos.py:114` `app/chamados/catalogo/natureza.py:50` `app/chamados/catalogo/natureza.py:60`
2. **O histórico forense perde o desfecho no texto visível.** `cancelado` e `superado` passam de `Cancelado` e `Superado` para `Encerrado`. A distinção fica no `title` do `span`. Logo abaixo, a linha pode dizer `Resolvido:` porque o escritor preenche `resolvido_em` para todo terminal, inclusive cancelamento e duplicata. Antes, o rótulo visível ainda identificava o desfecho. A mesma perda de distinção chega ao painel da justificativa e ao corpo da pauta do DP. No histórico, o selo precisa conferir o desfecho no texto da linha, com um terminal que tenha data de encerramento. `app/chamados/models.py:41` `app/chamados/models.py:247` `app/chamados/models.py:258` `app/chamados/services/verbos.py:100` `app/chamados/services/verbos.py:114` `app/templates/relatorios/historico_chamados.html:123` `app/templates/relatorios/historico_chamados.html:130` `app/templates/ponto/partials/painel_justificativa.html:80` `app/chamados/services/resposta_tardia.py:64`

## FILA

| # | Achado |
|---|---|
| 1 | **API do app.** `GET /api/chamados/v2/` entrega o código em `status` e mantém um mapa próprio em `status_display`. Entrega `Aberto`, `Resolvido` e `Fechado` para esses três códigos. O mapa conhece `em_atendimento` enquanto o modelo usa `em_analise`, então `em_analise`, `registrado`, `cancelado` e `superado` saem crus. Os três primeiros rótulos coincidiam com os do cartão antigo. A renderização do cliente nativo fica [nao verificado]. `app/api/urls.py:73` `app/api/views.py:955` `app/api/views.py:1113` `app/chamados/models.py:41` |
| 2 | **PDF do histórico.** O leitor do relatório vê o código literal após `status:`, inclusive `em_analise`. O PDF tem gerador próprio. `app/relatorios/views.py:926` `app/relatorios/views.py:1006` `app/relatorios/pdf_chamados.py:116` |
| 3 | **Mensageria e trilha.** Os JSONs levam `status_local`, `situacao` e `estado` crus. A linha do tempo também leva a descrição da transição com os códigos de origem e destino. A ferramenta do copiloto repassa `chamados_vivos`. A frase que chega à pessoa pelo copiloto fica [nao verificado]. `app/api/views_mensageria.py:430` `app/api/views_mensageria.py:1101` `app/api/views_mensageria.py:2189` `app/chamados/models.py:306` `app/chamados/services/historico.py:85` `mensageria/nucleo/ferramentas.py:702` |
| 4 | **Erro de transição na tela do gestor.** Algumas recusas interpolam os códigos e a view repassa a mensagem, como `Transicao aberto -> … nao permitida.` `app/chamados/catalogo/motor.py:154` `app/chamados/models.py:141` `app/chamados/views.py:548` `app/chamados/services/acoes_chamado.py:330` |
| 5 | **URL fora do seletor e L6.** HTML e PDF têm aplicadores separados. Uma URL com `registrado`, `cancelado`, `superado` ou outro valor não vazio chega à comparação exata no banco. Sem opção correspondente, o seletor aparece em `Todos` e um novo envio pelo formulário perde o filtro da URL. Esse comportamento já existia com as opções escritas à mão. `app/docs/LEIS-UI.md:68` `app/relatorios/views.py:766` `app/relatorios/views.py:799` `app/relatorios/views.py:944` `app/relatorios/views.py:977` `app/templates/relatorios/historico_chamados.html:55` |
| 6 | **L10 no histórico.** Permanecem os emojis na ação `Filtrar` e no aviso inicial. O botão PDF usa o partial previsto pela L9. `app/docs/LEIS-UI.md:95` `app/docs/LEIS-UI.md:120` `app/templates/relatorios/historico_chamados.html:77` `app/templates/relatorios/historico_chamados.html:80` `app/templates/relatorios/historico_chamados.html:89` |
| 7 | **Dois usos de “arquivar”.** `Encerrar e arquivar` é a opção de movimento para `fechado`. A ação de arquivar do painel silencia o chamado por prazo e preserva `status_local`. `app/chamados/services/verbos.py:135` `app/chamados/templatetags/chamados_tags.py:102` `app/chamados/views_arquivar.py:24` |

## Escritores, leitores e filtro

- **`status_local`** é o código persistido. `abrir` e `criar` gravam o nascimento. `transicionar` consulta o motor e chega a `_gravar_estado`, que persiste a mudança. A atribuição em `_vivas_entre` simula o destino em memória e restaura o valor no `finally`. As migrações de backfill são escritores históricos. Motor, sinais, fila, histórico, serializadores e pauta leem esse mesmo código para finalidades diferentes. `app/chamados/models.py:65` `app/chamados/models.py:137` `app/chamados/models.py:242` `app/chamados/models.py:313` `app/chamados/models.py:383` `app/chamados/models.py:398` `app/chamados/models.py:477` `app/chamados/models.py:1037` `app/chamados/models.py:1162` `app/chamados/migrations/0038_a3_registrado_backfill.py:10` `app/chamados/migrations/0039_a3_via_backfill.py:24` `app/chamados/signals.py:79` `app/chamados/services/painel.py:384` `app/relatorios/views.py:800` `app/api/views.py:1113` `app/chamados/services/resposta_tardia.py:64`
- **`ESPERA_COLAB` e `ESTADO_TITLE`** são definidos em `verbos.py`. `rotulo_para_pessoa` lê os dois e abastece `|espera`, as opções do histórico e a pauta. A fila administrativa e o seletor de movimento também leem `ESTADO_TITLE`, junto do verbo de ação. Os significados são diferentes: código de fluxo, frase de situação, descrição do estado e ação do gestor. A volta não acrescenta outro escritor de estado nem outro mapa de rótulos. `app/chamados/services/verbos.py:100` `app/chamados/services/verbos.py:114` `app/chamados/services/verbos.py:140` `app/chamados/services/verbos.py:149` `app/chamados/services/verbos.py:162` `app/chamados/templatetags/chamados_tags.py:72` `app/chamados/templatetags/chamados_tags.py:87` `app/chamados/services/resposta_tardia.py:64`
- **`status` na URL** sai do `value` do `<select>` e entra em `status_local=f_status`. Os quatro valores mantêm a ordem e o mesmo conjunto de resultados por valor. `aberto` e `em_analise` exibem o mesmo texto da linha. `resolvido` e `fechado` exibem `Encerrado · Resolvido` e `Encerrado · Fechado`; a linha exibe `Encerrado` e põe a segunda parte no `title`. A tag lê `COBRANCA + ENCERRADOS` do catálogo. `app/templates/relatorios/historico_chamados.html:55` `app/templates/relatorios/historico_chamados.html:123` `app/relatorios/views.py:799` `app/chamados/templatetags/chamados_tags.py:89` `app/chamados/catalogo/motor.py:29`

O `data-status` da Central serve à comparação no JS. A célula visível usa `item.rotulo_linha`. O outro mapa encontrado na tabela GLPI traduz o estado do ticket externo. Nos caminhos de push conferidos, o título fala da resposta do DP ou da regularização. Outro e-mail ou push que imprima o código local fica [nao verificado]. `app/templates/chamados/partials/_lista_chamados.html:34` `app/templates/chamados/partials/_lista_chamados.html:80` `app/templates/chamados/painel_gestao.html:392` `app/chamados/glpi_client.py:126` `app/chamados/services/acoes_chamado.py:310` `app/chamados/services/fio.py:952`

## Público, templates e pauta

| Superfície | Quem lê e como é renderizada |
|---|---|
| Cartão | Colaborador logado, nas abas **Pendências** e **Solicitações**. O partial carrega `chamados_tags` por conta própria. `app/chamados/views.py:560` `app/templates/chamados/meu_atendimento.html:127` `app/templates/chamados/meu_atendimento.html:144` `app/templates/chamados/partials/_card_atendimento.html:4` |
| Painel da justificativa | DP ou gestor com `ver_justificativas`. A fila busca o partial por AJAX. A view passa `j.chamado_origem` e o partial carrega `tz` e `chamados_tags`. `app/ponto/views.py:1741` `app/ponto/views.py:1762` `app/templates/ponto/fila_justificativas.html:148` `app/templates/ponto/partials/painel_justificativa.html:1` |
| Histórico | Público administrativo com `ver_relatorios`. A view renderiza a página, que estende `base.html` e carrega sua biblioteca. O `with` lê o estado atual de cada chamado, assim como no painel da justificativa. Uma reabertura muda a leitura na próxima renderização. O rótulo da linha descreve o estado atual; a data de criação e o fio são dados históricos. `app/relatorios/views.py:749` `app/relatorios/views.py:820` `app/templates/relatorios/historico_chamados.html:1` `app/templates/relatorios/historico_chamados.html:119` `app/templates/relatorios/historico_chamados.html:137` `app/templates/ponto/partials/painel_justificativa.html:79` `app/chamados/models.py:262` |

Na pauta, `receber` volta ao fluxo normal se conseguiu reabrir. No ramo tardio, a porta `escrever` guarda uma frase sobre o momento da resposta. Uma mudança posterior no chamado não recalcula esse texto. A aba do DP imprime o corpo, a ferramenta de mensageria o repassa e o selo lê `p.estado`. A busca procura a âncora, e o agrupamento usa destinatário, âncora e estado da pauta. Nos leitores encontrados, nenhum dedupe, regex ou selo procura a palavra antiga da resposta tardia. O teste anterior procura `[RESPOSTA-TARDIA]`. `app/chamados/services/resposta_tardia.py:44` `app/chamados/services/resposta_tardia.py:64` `app/pautas/services.py:204` `app/pautas/services.py:334` `app/pautas/services.py:355` `app/pautas/views.py:40` `app/templates/core/_copiloto.html:406` `app/templates/core/_copiloto.html:508` `app/api/views_mensageria.py:1351` `app/chamados/tests/test_resposta_tardia.py:66`

## Selos

| Mutantes | O que os vermelhos conferem |
|---|---|
| 1–3 | Seis falhas em cada teste da tela correspondente. Os patches preservam o `title` e trocam o texto do `span`. `Registrado` coincide nos dois vocabulários. `x_9_red.txt:2` `x_9_red.txt:9` `x_9_red.txt:16` `app/chamados/tests/test_rotulo_do_estado_um_nome.py:25` `app/chamados/models.py:47` `app/chamados/services/verbos.py:117` |
| 4–5 | Quatro falhas ao repor os textos antigos, duas ao tirar os sufixos de `resolvido` e `fechado`. `x_9_red.txt:23` `x_9_red.txt:28` `app/chamados/tests/test_rotulo_do_estado_um_nome.py:67` `app/chamados/tests/test_rotulo_do_estado_um_nome.py:74` |
| 6–7 | Quatro falhas ao repor o rótulo cru na pauta. Tirar `fechado` derruba os quatro subcasos pela asserção comum da lista de `value`s. `x_9_red.txt:31` `x_9_red.txt:36` `app/chamados/tests/test_rotulo_do_estado_um_nome.py:60` `app/chamados/tests/test_rotulo_do_estado_um_nome.py:88` |

O modelo dos testes é real e está sem persistência. O cartão recebe `ticket_id_glpi=1`, sem pergunta carregada, e deixa de fora o ramo de resposta que expõe o primeiro bloqueio. O histórico recebe `f_status` pronto e não exercita a URL nem o queryset. A pauta tem o juiz do dia e a escrita simulados, portanto o teste verifica a frase entregue à porta. Nenhum teste antigo encontrado exige o rótulo anterior nessas superfícies. O teste de movimento cobra `Encerrar` e `Encerrar e arquivar` em outro seletor. `app/chamados/tests/test_rotulo_do_estado_um_nome.py:19` `app/chamados/tests/test_rotulo_do_estado_um_nome.py:55` `app/chamados/tests/test_rotulo_do_estado_um_nome.py:83` `app/templates/chamados/partials/_card_atendimento.html:75` `app/templates/chamados/partials/_card_atendimento.html:215` `app/chamados/tests/test_bo_rotulo_encerrado.py:95` `app/chamados/tests/test_resposta_tardia.py:66`

**Mutante que faltou:** copiar na tag os rótulos corretos de hoje, com os mesmos `value`s e sufixos. As asserções por texto continuariam satisfeitas mesmo com uma fonte paralela. Mudar provisoriamente o retorno da autoridade e exigir que a mudança chegue ao `<select>` testaria a delegação. Também faltou, na rodada anexada, repor as tuplas literais de c1 para demonstrar o vermelho específico do contrato estático. A L7 é atendida pelos rótulos e `title`s do diff. A contradição entre rótulo e ação do primeiro bloqueio fica exposta pelo critério da L2. O campo com dois sentidos visíveis no segundo bloqueio é `resolvido_em`. `app/chamados/templatetags/chamados_tags.py:87` `app/chamados/tests/test_rotulo_do_estado_um_nome.py:67` `app/chamados/tests/test_contract_status_literal.py:50` `app/docs/LEIS-UI.md:23` `app/docs/LEIS-UI.md:77` `app/templates/relatorios/historico_chamados.html:130`

O anexo registra 68 testes verdes na candidata e os sete vermelhos acima. A cópia não contém metadados Git para confirmar o hash. Execução independente da suíte, comportamento em produção e quantidade de chamados afetados ficam [nao verificado]. `x_9_red.txt:1` [nao verificado]

## 17/12 11:28 · sessao c64d838abd9b · O50-CELULA-APOS-DESLIGAMENTO · leitura · origem=Code

RESUMO: achado | obra abre nao | proximo: fechar as perguntas de lei e medir o estoque em leitura | onde: app/docs/BACKLOG.md:1507

O dossiê pode seguir. A vaga de construtor continua condicionada ao pouso de `competencia_ja_paga`, que a cópia ainda registra na fila. O aval novo determina a ordem de execução: origem, DIFF do passivo pela porta e `!` próprio antes do apply. A dispensa da condição de fila está [nao verificado]. O `RELATO.md:2` desta cópia trata da O10-D. A instrução de estacionar a O155 e preservar a 09 guardada vem do aval colado. `app/docs/GRADE-MESTRA.md:911`, `app/docs/BACKLOG.md:1507`, `app/docs/BACKLOG.md:2006`, `app/docs/RELATO.md:5306`, `x_2_aval.txt:1–2`.

## 1. Mapa

**O gerador da cópia respeita `EscalaColaborador.data_fim`. A brecha é `Colaborador.data_demissao` ficar fora da decisão de nascimento.** O gerador e o regenerador chamam `vinculo_cobre_a_data` antes de calcular e criar. Esse juiz aceita o início e o fim declarados inclusive e exclui o inativo sem fim. O hash foi fornecido como identificação da cópia. A correspondência com a `main` de hoje está [nao verificado]. [app/escala/alimentacao.py:197](/home/ronald/codex_ws/73f009e4d5c9fd536c3526a7921adae86fb7ffd0/app/escala/alimentacao.py:197), [app/ponto/portas/celula.py:1033](/home/ronald/codex_ws/73f009e4d5c9fd536c3526a7921adae86fb7ffd0/app/ponto/portas/celula.py:1033), `app/ponto/portas/celula.py:281–307`, `app/ponto/portas/celula.py:332–352`.

| Caminho | O que a cópia permite |
|---|---|
| Demissão com vínculo sem fim | Um vínculo ainda ativo continua cobrindo o dia. A porta comum já recusa **novo** vínculo de pessoa desligada e pede readmissão. `app/escala/alimentacao.py:197–224`, `app/colaboradores/services/vinculo.py:92–99`. |
| Vínculo começa depois de D | Se já estava cadastrado, `fechar_vinculos_ativos` passa só os ativos e `fechar_vigencia` recusa fechar com `fim < início`. O vínculo futuro pode continuar cobrindo seus dias. `app/colaboradores/services/vinculo.py:619–620`, `app/colaboradores/services/vinculo.py:636–669`, `app/colaboradores/services/vinculo.py:853–863`. |
| A célula já existia no lançamento da saída | O cron preserva o bit passado e vigia as futuras existentes. O suplemento do desligamento alcança as geradas posteriores ao dia civil do ato, a partir do início do efeito. Num desligamento retroativo, pode sobrar célula entre D+1 e o dia do ato. Guardas de lavra e de outra cobertura também podem preservar a linha. `app/ponto/portas/celula.py:303–327`, `app/ponto/portas/celula.py:1047–1064`, `app/ponto/management/commands/gerar_celulas.py:303–325`, `app/colaboradores/services/vinculo.py:650–662`, `app/ponto/services/cadastro_futuro.py:8–34`. |
| Outros | Uma EC com fim declarado posterior a D ainda pode cobrir a célula. No aviso prévio, D já está gravada e a efetivação vem depois. O cron de geração roda às 05:50 e o de efetivação às 06:06. Geradora ausente ou hoje fora de vigência é diagnóstico do estado atual. `app/escala/alimentacao.py:213–224`, `app/ponto/portas/celula.py:1033–1037`, `app/colaboradores/services/desligamento.py:140–187`, `app/config/crons.py:467`, `app/config/crons.py:478–482`, `app/escala/models.py:1831–1841`. |

**O que já está curado.** O evento efetivo encerra vínculos ativos já iniciados e passou a alcançar futuras geradas existentes pela porta. Quando a geradora perdeu cobertura e nenhuma outra cobre, a porta conserva a linha, tira os marcos e o trabalho e, no futuro, limpa a geradora com trilha. A LEI-DESLIGADO já pousou e `esta_desligado` isenta a retenção em qualquer dia da competência. A migração de leitores crus tem entrega própria. O invalidador geral ainda existe no `save` de `encerrar_vinculo`: zera todo `previsto_em` do colaborador sem recorte de competência. O evento em lote usa `update`, que passa por outro caminho. `app/colaboradores/services/desligamento.py:166–187`, `app/colaboradores/services/vinculo.py:639–662`, `app/colaboradores/services/vinculo.py:824–843`, `app/ponto/portas/celula.py:303–327`, `app/docs/BACKLOG.md:739`, `app/docs/BACKLOG.md:747`, `app/folha/export.py:1331–1362`, `app/escala/signals.py:137–151`, `app/ponto/services/fechamento.py:1954–1960`.

**Medidas.** Em 11/11, o registro tem **2.546 células de trabalho, 108 colaboradores, todas geradas**, com 2.110 até aquele dia e 436 futuras. Em 17/12, a entrada informa **2.111 dias nas janelas 09–11/2026 da sombra** [nao verificado]. A distribuição por caminho, a interseção entre os dois recortes e o bit que cada linha tinha no momento da saída estão [nao verificado]. `gerada_em` permite datar a linha, e `regenerada_em` e `dna_anterior` só registram a última reescrita. `app/docs/BACKLOG.md:1507`, `app/escala/models.py:1841–1868`, `app/colaboradores/models.py:577–584`.

## 2. Censo de escrita e leitura

**Escrita do bit.** Quatro operações na porta: geração periódica, regeneração de vínculo ou dia, edição humana ou troca de plantão e reversão de regeneração. A reescrita fora da vigência passa por `salvar_e_emitir`. Enriquecer DNA, lavrar e carimbar escrevem outros campos. O modelo também declara deleção em cascata com o colaborador e `SET_NULL` da geradora. A cópia incremental repõe a janela na sombra por `DELETE` e `COPY`. `app/core/censo_escritas.py:720`, `app/ponto/portas/celula.py:315–352`, `app/ponto/portas/celula.py:725–734`, `app/ponto/portas/celula.py:812`, `app/ponto/portas/celula.py:872`, `app/ponto/portas/celula.py:940–945`, `app/ponto/portas/celula.py:1041–1054`, `app/ponto/portas/celula.py:1114`, `app/ponto/portas/celula.py:1203`, `app/ponto/portas/celula.py:1374–1430`, `app/escala/models.py:1821–1834`, `bin/sombra_incremental.sh:32–82`.

| Quem lê | O que muda se a célula deixar de nascer |
|---|---|
| Precedência, status, calendário e diagnóstico | Perdem o `True` materializado. Sem célula, a precedência cai para a resposta do vínculo ou `None`. Com EC que ainda cobre o dia, o fallback pode continuar devolvendo trabalho e previsto. Semana do posto e vigia de entrada podem perder o dia ou a lâmpada, conforme suas guardas. `app/ponto/precedencia.py:348–414`, `app/ponto/status_dia.py:298–304`, `app/colaboradores/services/calendario.py:642`, `app/ponto/services/dia_do_colab.py:89–141`, `app/escala/models.py:1226–1235`, `app/escala/utils.py:2417–2435`, `app/escala/services/semana_do_posto.py:71–87`, `app/ponto/services/vigia_entrada.py:124–143`. |
| Grade lavrada e seus consumidores | Para desligado efetivo, T4.2 já devolve `fora_vinculo` depois de D antes de ler o bit. Esse ramo alimenta folha, espelho, furos e materialização. O retentor já isenta o desligado e o informativo de rescisão recorta até D. O dinheiro só pode mudar onde o cálculo recebe o dia e as guardas o admitem. `app/escala/services/leitor_celula.py:38–67`, `app/escala/services/leitor_celula.py:513–527`, `app/folha/export.py:338`, `app/folha/export.py:1340–1444`, `app/ponto/services/espelho.py:543`, `app/relatorios/furos.py:155`, `app/relatorios/furos.py:220`, `app/chamados/services/materializacao.py:535`, `app/chamados/services/materializacao.py:585`, `app/ponto/services/fechamento.py:935–951`. |
| Cobrança, fio e vigias | O cartório guarda emissão de falta e parcial pelo juiz do desligado. Fábrica, reconciliação de grade, frota e diagnóstico têm filtros próprios. Célula ausente, `False` e `None` têm consequências distintas: ausência deixa o veto de folga sem resposta, `False` o aciona, e `None` pode cair no limbo que cobra. Uma folga relavrada pode passar ao CSF pelas guardas existentes. `app/ponto/services/cartorio.py:2067`, `app/ponto/services/cartorio.py:2132`, `app/chamados/services/fabrica_da_celula.py:112`, `app/ponto/management/commands/reconciliar_grade.py:106`, `app/relatorios/dia_da_frota.py:37–53`, `app/escala/services/cadastro_realidade.py:291–297`, `app/ponto/services/vigia_de_hora.py:29`, `app/ponto/services/vigia_de_hora.py:167`, `app/ponto/marcos.py:202–210`, `app/chamados/juizes.py:507–522`, `app/chamados/reconciliador.py:1220–1234`, `app/chamados/reconciliador.py:1710–1734`. |
| Contadores | Vigias e diagnósticos mudam quando o dia entra na seleção e perde o bit ou a linha. A O155 continua estacionada até a saída do passivo. O efeito em números por leitor está [nao verificado]. `app/ponto/services/vigia_cadastro_futuro.py:85–88`, `app/ponto/management/commands/tripwire_celulas.py:30`, `app/docs/BACKLOG.md:1601`, `x_2_aval.txt:1`. |

O censo estático fecha em **38 módulos Python de `app`** com consumo literal do campo ou do insumo, incluindo as comparações feitas pelos escritores. Os demais sítios, além da tabela, são os seguintes. Consumidores externos ou acessos dinâmicos fora da cópia [nao verificado].

- **Turno, escala, telas e DP.** `app/escala/models.py:1984`, `app/escala/utils.py:1056`, `app/escala/servico_jornada.py:272`, `app/escala/folgas.py:756`, `app/escala/services/furos_diarios.py:314`, `app/escala/services/propositor.py:474`, `app/colaboradores/services/calendario.py:871`, `app/colaboradores/services/feriado_do_posto.py:429`, `app/pautas/services.py:457`. A prévia lê o payload em `app/templates/escala/plano_folgas.html:162`. As APIs expõem resultados derivados em `app/api/views.py:266`, `app/api/views.py:914`, `app/api/views.py:1551`, `app/api/views_core.py:252`, `app/api/views_mensageria.py:1843`.
- **Fio, auditoria e diagnóstico.** `app/chamados/juizes.py:731`, `app/chamados/services/fila_por_causa.py:202`, `app/ponto/supra_juiz.py:219`, `app/ponto/services/cartorio.py:1375`, `app/ponto/services/flip_auto.py:218`, `app/ponto/services/passivo_s84.py:96`, `app/ponto/services/esmeril_espelho.py:71`, `app/chamados/management/commands/auditar_invariantes_chamados.py:379`, `app/chamados/management/commands/medir_ramo_slot_celula.py:219`.
- **Comandos e selos.** `app/colaboradores/management/commands/corrigir_escala_retroativa.py:118`, `app/escala/management/commands/celulas_contra_o_template.py:29`, `app/ponto/management/commands/censo_fase_12x36.py:393`, `app/ponto/management/commands/dna_x_batida_real.py:59`, `app/ponto/management/commands/plano_b_no_dinheiro.py:142`, `bin/r5_idempotencia_frota.py:53`.

## 3. Lei do fim e perguntas em aberto

| Questão | Resposta escrita |
|---|---|
| `data_fim`, `data_demissao` ou os dois | `data_fim` limita a vigência da EC. A demissão efetiva governa a **exigibilidade** pós-D pelo O66. LU-13 dá a direção para a célula depois de D. São duas autoridades com perguntas próprias. `app/docs/CORTES.md:446`, `app/docs/CORTES.md:533`, `app/docs/CORTES.md:563`, `app/docs/PROMPTS.md:3551`, `app/escala/alimentacao.py:213–224`. |
| Inclusão de D | A vigência inclui seu último dia. LU-13 recorta **depois de D**. O complemento preserva o último dia trabalhado. D sem batida não retém folha e segue o pagamento do dia e da rescisão. `app/escala/alimentacao.py:222–224`, `app/docs/CORTES.md:563`, `app/docs/BACKLOG.md:1509`, `app/docs/PROMPTS.md:3552`. |
| Readmissão | O complemento manda preservá-la. A porta de reativação limpa a demissão atual, registra o evento e deixa o novo vínculo para o admin. `app/docs/BACKLOG.md:1509`, `app/colaboradores/services/desligamento.py:273–297`. |
| Plantão noturno | L-085 atribui a cauda ao dia de início. A saída depois da meia-noite fica no turno de D. L-132 separa jornada nova após uma troca real de vínculo. `app/docs/LEIS.md:119`, `app/docs/LEIS.md:155`, `app/ponto/turnos.py:3027–3054`. |
| Dia com batida própria depois da saída | O O66 manda encaminhar cadastro/readmissão ao DP e preservar a batida. LU-13 exclui célula com batida na direção do passivo. `app/docs/PROMPTS.md:3551`, `app/docs/CORTES.md:563`, `app/docs/LEIS.md:78`. |

1. **No aviso ainda ativo, a previsão deve parar em D desde o agendamento ou só após a efetivação? E qual fonte dá D quando o cadastro já diz desligado e a data está vazia?** O BUG 96 mantém a escala durante o aviso. `esta_desligado` responde pelo estado atual. T4.2 resolve exigibilidade, e o filtro da EC resolve vigência declarada. Nenhum deles fornece a resposta temporal completa para o nascimento. `app/colaboradores/services/desligamento.py:26–53`, `app/colaboradores/services/desligamento.py:140–164`, `app/colaboradores/models.py:325`, `app/escala/services/leitor_celula.py:38–67`, `app/escala/alimentacao.py:213–224`.
2. **Qual evento e qual data distinguem readmissão real de EC futura órfã?** O histórico registra os eventos e a reativação limpa a data atual. `vinculo_do_dia` responde qual EC cobre o dia, e `_outro_vinculo_cobre` aceita outra cobertura declarada. Cobertura, sozinha, também pode vir de uma EC futura que o desligamento recusou fechar. Para a fatia do evento, ainda cabe decidir como cancelar essa EC sem criar `fim < início`; desativá-la mantendo fim declarado pode deixar vigência. `app/colaboradores/models.py:548–584`, `app/colaboradores/services/desligamento.py:273–297`, `app/escala/alimentacao.py:281–298`, `app/ponto/management/commands/gerar_celulas.py:269–287`, `app/colaboradores/services/vinculo.py:663–669`, `app/colaboradores/services/vinculo.py:754–797`, `app/docs/LEIS.md:72`.
3. **A guarda “com batida” protege o dia ou o colaborador inteiro? Inclui retratada e órfã civil?** L-025 limita a apuração às não retratadas. T4.2 usa qualquer batida apurável após a meia-noite civil de D+1 para classificar a pessoa. O juiz de apresentação mapeia a jornada, a órfã civil e a reapresentação da retratada. LU-13 deixa a escolha do universo da guarda em aberto. `app/docs/CORTES.md:563`, `app/docs/LEIS.md:76`, `app/escala/services/leitor_celula.py:45–59`, `app/ponto/turnos.py:3027–3054`, `app/ponto/turnos.py:3117–3137`.
4. **“Remover com trilha” admite `False` sem marcos ou exige apagar a linha? O passivo alcança D+1 até hoje em desligamento retroativo, com qual trilha?** LU-14 dá a direção. L-020 permite a exceção pela porta e exige que a célula denuncie a reescrita. O ramo atual conserva a linha e só carimba a denúncia por linha se for futura ou houver cobrança viva. O contrato de novembro que tratava dessas bordas foi retirado. `app/docs/CORTES.md:564`, `app/docs/LEIS.md:71`, `app/ponto/portas/celula.py:281–327`, `app/docs/PROMPTS.md:2421`, `app/docs/RELATO-ARQUIVO.md:45457`.
5. **O passivo deve excluir também afastamento no dia?** Para a origem, afastado com vínculo vigente deve ter célula e a ausência cobre o dia. Existe `afastado_hoje(colab, dia=..., para=...)`. A revisão registrou a opção de contexto de cobrança, mas a exclusão adicional do passivo ficou no contrato retirado. Para pago fora, o pré-requisito escrito é `competencia_ja_paga`; K6/K9 cobrem TXT e holerite, e a 09 guardada tem veto explícito no aval. `app/docs/PROMPTS.md:1328`, `app/ponto/turnos.py:2857`, `app/docs/RELATO-ARQUIVO.md:45461`, `app/docs/PROMPTS.md:2421`, `app/docs/PROMPTS.md:2328`, `app/folha/export.py:668–740`, `x_2_aval.txt:1`.

## 4. Contrato de entrada e matriz RED

**Unidade** é `(colaborador, dia do turno)`, única em `CelulaDia`. **Fonte** é a vigência da EC, a demissão e o estado do colaborador, a proveniência da célula e a batida atribuída pelos juízes existentes. A competência é a janela da empresa. **Universo diagnóstico da sonda** é toda célula `trabalha=True` com `data > data_demissao` atual nas competências 09–11/2026, incluindo editadas e agendas ainda não efetivadas para contagem separada. Ficam fora do numerador D, `False`, `None`, vínculo encerrado sem demissão no cadastro e a lacuna histórica de uma readmissão que já limpou D. **Universo de aplicação** fica menor: preservar editadas, com batida, exportadas e 09 guardada, e resolver as bordas acima antes de fechar a lista elegível. `app/escala/models.py:1820–1841`, `app/escala/models.py:1975`, `app/ponto/turnos.py:3099–3103`, `app/ponto/janelas.py:66–75`, `app/colaboradores/services/desligamento.py:145–164`, `app/colaboradores/services/desligamento.py:273–295`, `app/docs/CORTES.md:563–564`, `x_2_aval.txt:1`.

| Transição | RED pela regra |
|---|---|
| D−1 e D cobertos, dia de trabalho pelo ciclo | Preservar o último dia, o DNA e o realizado. D sem marca continua sem retenção. `app/docs/BACKLOG.md:1509`, `app/docs/PROMPTS.md:3552`, `app/escala/alimentacao.py:222–224`. |
| D+1 só com cauda de turno iniciado em D | Marca e minutos ficam em D. Zero trabalho novo em D+1 por causa da cauda. `app/docs/LEIS.md:119`. |
| D+1 efetivo, sem batida, EC aberta ou futura órfã | Zero nascimento `trabalha=True` nas duas entradas automáticas. Cadastro de escala e vínculo igual no antes/depois. `app/docs/PROMPTS.md:3551`, `app/docs/CORTES.md:563`, `app/ponto/portas/celula.py:337–352`, `app/ponto/portas/celula.py:1033–1044`, `x_2_aval.txt:1`. |
| Dia fora do `data_fim` sem demissão ou depois de readmissão comprovada | Zero nascimento pela geradora vencida. O sucessor legítimo gera os próprios dias. `app/escala/alimentacao.py:213–224`, `app/ponto/management/commands/gerar_celulas.py:269–287`, `app/docs/BACKLOG.md:1509`. |
| Agendado ainda ativo e afastado com EC vigente | Preservar o trecho vigente do aviso e as células do afastado. O RED do horizonte pós-D agendado depende da pergunta 1. `app/colaboradores/services/desligamento.py:140–164`, `app/docs/PROMPTS.md:1328`, `app/docs/CORTES.md:563`. |
| Célula editada, com batida própria, exportada ou 09 guardada | Após o passivo, zero alteração desses registros e da marca. Para a 09, incluir o gravado no selo de igualdade. Caso com marca pós-D segue para DP. `app/docs/CORTES.md:563`, `app/docs/PROMPTS.md:3551`, `app/docs/LEIS.md:161`, `x_2_aval.txt:1`. |
| Gerada existente, elegível no contrato final | Primeiro a origem. Depois, dry e apply devem concordar no conjunto de transições. Segunda passagem dá zero alteração. Trilha e reversão seguem a forma decidida na pergunta 4. `app/docs/CORTES.md:564`, `app/docs/LEIS.md:65`, `app/docs/LEIS.md:71`, `app/docs/LEIS.md:138`, `app/docs/LEIS.md:144`, `x_2_aval.txt:1`. |

## 5. Menor cura na origem

- **Sítio:** uma decisão de nascimento compartilhada pelos dois ramos de `app/ponto/portas/celula.py`, antes do `True` automático do cron e da regeneração. No gerador, `vinculo_cobre_a_data` já responde pela vigência. `esta_desligado` já responde pelo estado. T4.2 `_fora` já responde pela exigibilidade pós-D, porém consulta batida, classifica a pessoa inteira e trata D por fato na ata. A decisão de nascimento pode reutilizar essas autoridades nos seus respectivos sentidos. Um juiz pronto para a combinação temporal com agenda e readmissão está [nao verificado]. Evitar trocar a cobertura geral da EC sem fechar o efeito no SQL e nos leitores de fallback. `app/ponto/portas/celula.py:337–352`, `app/ponto/portas/celula.py:1033–1044`, `app/escala/alimentacao.py:213–237`, `app/escala/alimentacao.py:281–298`, `app/escala/services/leitor_celula.py:38–67`.
- **Tamanho e rito:** dois pontos de chamada e uma decisão compartilhada. Estimativa de **10–20 linhas de produção** para a origem, fora REDs e dry [nao verificado]. O desenho usa os campos existentes e dispensa migration. É **mão única**. A L-126 reserva a porta de célula fora do construtor Codex. A constraint de vigência `NOT VALID` já está na migration 0041 da cópia. `app/escala/models.py:1820–1841`, `CLAUDE.md:159–160`, `bin/mao_unica.py:200–229`, `app/docs/LEIS.md:149`, `app/escala/migrations/0041_ec_vigencia_not_valid.py:14`, `app/escala/migrations/0041_ec_vigencia_not_valid.py:46`.
- **Absorção pelo mesmo sítio:** de DESLIGAR-ENCERRA-TUDO(a) e COMPLEMENTO-LAUDO entram o bloqueio de nascimento pela EC futura órfã e, depois, o passivo da célula já gerada pela porta. Fechar ou cancelar EC, sanear os 62 vínculos, zerar carimbo de previsto, migrar os leitores crus de (b)/(c) e liquidar disputas, perguntas e chamados de (d) têm outros escritores ou aval próprio. `app/docs/BACKLOG.md:1505–1509`, `app/docs/BACKLOG.md:2346`, `app/colaboradores/services/vinculo.py:639–669`, `app/escala/signals.py:137–151`, `x_2_aval.txt:1`.
- **Arquivos em comum, pelo anexo x_3:** `app/ponto/portas/celula.py` cruza **FOLHA-ONLINE-DEFASAGEM**, **FOLHA-MAIS-FERIADO**, **O10-D-PERMUTA*

[truncado em 20000 de 28579 caracteres]

## 17/12 11:27 · sessao 0fe85f29057a · LASTRO-PARTE-2-FILA-OPUS · construtor · origem=Code

RESUMO: achado | proximo: Code rodar a suíte Django e o opus verificar os REDs | onde: app/ponto/services/dia_do_colab.py:154

| Defeito | Cura | Teste que cobra | Quem mais lê | [nao verificado]
|---|---|---|---|
| A saída civil de `00:00`, casada na véspera, virava órfã na frase | A frase conta `orfas` na ata da célula do dia consultado. [dia_do_colab.py](/home/ronald/wt-codex-lastro-parte-2-fila-opus-112019/app/ponto/services/dia_do_colab.py:154) | A saída continua na lista civil com todos os marcos isentos. Uma órfã lavrada aparece na frase mesmo quando outro marco recebeu batida. [test_dia_do_colab.py](/home/ronald/wt-codex-lastro-parte-2-fila-opus-112019/app/api/tests/test_dia_do_colab.py:204) · [teste da órfã lavrada](/home/ronald/wt-codex-lastro-parte-2-fila-opus-112019/app/api/tests/test_dia_do_colab.py:238) | A API do dia e a ficha do copiloto. [views_mensageria.py](/home/ronald/wt-codex-lastro-parte-2-fila-opus-112019/app/api/views_mensageria.py:1993) · [ficha.py](/home/ronald/wt-codex-lastro-parte-2-fila-opus-112019/app/colaboradores/services/ficha.py:282) | [nao verificado]
| Dois serviços decidiam a resposta por lâmpada | `leitura_da_lampada` publica `bateu`, `acendeu_por` e `marcou_as` com a mesma regra nos dois serviços. [lastro.py](/home/ronald/wt-codex-lastro-parte-2-fila-opus-112019/app/ponto/services/lastro.py:401) | Compara as duas saídas e verifica que ambos chamam a função para dispensa, isenção, luz `00:00` e ata legada sem `acesa`. [test_diagnostico_escala.py](/home/ronald/wt-codex-lastro-parte-2-fila-opus-112019/app/api/tests/test_diagnostico_escala.py:194) | Dia do colaborador e diagnóstico da escala. [dia_do_colab.py](/home/ronald/wt-codex-lastro-parte-2-fila-opus-112019/app/ponto/services/dia_do_colab.py:40) · [diagnostico_escala.py](/home/ronald/wt-codex-lastro-parte-2-fila-opus-112019/app/ponto/services/diagnostico_escala.py:162) |
| `DuasAutoridadesDiscordandoTest` usava o relógio real | A classe congela o relógio em 19/11/2026 e fixa a data da fixture em 14/11/2026, preservando os cinco dias de diferença. [relógio da classe](/home/ronald/wt-codex-lastro-parte-2-fila-opus-112019/app/api/tests/test_dia_do_colab.py:253) · [data da fixture](/home/ronald/wt-codex-lastro-parte-2-fila-opus-112019/app/api/tests/test_dia_do_colab.py:279) | O teste existente cobra a frase da discordância. A data fixa foi conferida por AST. [teste da discordância](/home/ronald/wt-codex-lastro-parte-2-fila-opus-112019/app/api/tests/test_dia_do_colab.py:294) | A outra classe do arquivo usa o mesmo relógio congelado e uma data explícita. [DiaDoColabTests](/home/ronald/wt-codex-lastro-parte-2-fila-opus-112019/app/api/tests/test_dia_do_colab.py:39) | [nao verificado]

**Padrão literal do GLOSSÁRIO** — `Single Source of Truth / Aggregate Root`, alias `celula soberana / fonte unica`. A frase lê as órfãs lavradas pelo cartório. [GLOSSARIO.md](/home/ronald/wt-codex-lastro-parte-2-fila-opus-112019/app/docs/GLOSSARIO.md:11) · [cartorio.py](/home/ronald/wt-codex-lastro-parte-2-fila-opus-112019/app/ponto/services/cartorio.py:780)

**RED local** — Executei os corpos de oito métodos com carga simulada em memória. Os oito passaram na cópia. Na base `50db719b6bb668bc94cc9361d379050fde85870c`, o teste da véspera encontrou a frase indevida, o da órfã lavrada encontrou a frase ausente e o de paridade encontrou zero chamadas à leitura compartilhada. Os 15 mutantes falharam nas asserções indicadas abaixo e passaram individualmente em `git apply --check`. Suíte Django com banco, execução do teste de discordância e produção [nao verificado]. [RED da véspera](/home/ronald/wt-codex-lastro-parte-2-fila-opus-112019/app/api/tests/test_dia_do_colab.py:236) · [RED da órfã lavrada](/home/ronald/wt-codex-lastro-parte-2-fila-opus-112019/app/api/tests/test_dia_do_colab.py:250) · [RED da leitura compartilhada](/home/ronald/wt-codex-lastro-parte-2-fila-opus-112019/app/api/tests/test_diagnostico_escala.py:220)

### Mutantes

Cada bloco é um patch independente sobre a cópia final, com caminhos relativos à raiz do Git.

**`c3_condicao_anterior.patch`** volta à lista civil quando nenhum marco foi batido. Cai no teste da saída da véspera. [Asserção](/home/ronald/wt-codex-lastro-parte-2-fila-opus-112019/app/api/tests/test_dia_do_colab.py:236) [nao verificado]

```diff
--- a/app/ponto/services/dia_do_colab.py
+++ b/app/ponto/services/dia_do_colab.py
@@ -153,6 +153,5 @@
         partes.append('Faltou: %s.' % ', '.join(m['marco'] for m in apagados))
-    orfas = (cel.ata or {}).get('orfas')
-    if orfas:
+    if batidas and not batidos:
         partes.append('Ha %d batida(s) no dia que nao casaram com marco nenhum.'
-                      % len(orfas))
+                      % len(batidas))
     vivas = [p for p in perguntas if p['ainda_viva']]
```

**`c3_sem_frase.patch`** cala sempre a frase. Cai no teste da órfã lavrada. [Asserção](/home/ronald/wt-codex-lastro-parte-2-fila-opus-112019/app/api/tests/test_dia_do_colab.py:250) [nao verificado]

```diff
--- a/app/ponto/services/dia_do_colab.py
+++ b/app/ponto/services/dia_do_colab.py
@@ -153,6 +153,2 @@
         partes.append('Faltou: %s.' % ', '.join(m['marco'] for m in apagados))
-    orfas = (cel.ata or {}).get('orfas')
-    if orfas:
-        partes.append('Ha %d batida(s) no dia que nao casaram com marco nenhum.'
-                      % len(orfas))
     vivas = [p for p in perguntas if p['ainda_viva']]
```

**`c3_leitura_propria_dia.patch`** troca a chamada compartilhada por uma leitura própria de `acesa` no dia. Cai na contagem de chamadas do dia. [Asserção](/home/ronald/wt-codex-lastro-parte-2-fila-opus-112019/app/api/tests/test_diagnostico_escala.py:220)

```diff
--- a/app/ponto/services/dia_do_colab.py
+++ b/app/ponto/services/dia_do_colab.py
@@ -37,5 +37,9 @@
             vistos.add(hora)
+            from ponto.services.lastro import como_acendeu
+            motivo, luz = como_acendeu(lamp, None) if lamp.get('acesa') else (None, None)
+            campos = {'bateu': motivo == 'batida', 'acendeu_por': motivo,
+                      'marcou_as': luz if motivo == 'batida' else None}
             marcos.append({
                 'marco': hora, 'tipo': rotulo_tipo.get(tipo, tipo),
-                **leitura_da_lampada(lamp)})
+                **campos})
         # NA ORDEM DO TURNO, nao do alfabeto (02/10). `sorted(...items())` ordenava as CHAVES:
```

**`c3_leitura_propria_diagnostico.patch`** faz a mesma troca no diagnóstico. Cai na contagem de chamadas do diagnóstico. [Asserção](/home/ronald/wt-codex-lastro-parte-2-fila-opus-112019/app/api/tests/test_diagnostico_escala.py:221)

```diff
--- a/app/ponto/services/diagnostico_escala.py
+++ b/app/ponto/services/diagnostico_escala.py
@@ -160,4 +160,8 @@
                     continue
+                from ponto.services.lastro import como_acendeu
+                motivo, luz = como_acendeu(lamp, None) if lamp.get('acesa') else (None, None)
+                campos = {'bateu': motivo == 'batida', 'acendeu_por': motivo,
+                          'marcou_as': luz if motivo == 'batida' else None}
                 lamps.append({'marco': hora, 'tipo': rotulo.get(tipo, tipo),
-                              **leitura_da_lampada(lamp)})
+                              **campos})
         turnos, batidas, tipo_trocado = [], [], []
```

**`c3_hora_dispensa.patch`** publica o motivo da dispensa em `marcou_as` nos dois serviços. Cai no valor esperado da dispensa. [Asserção](/home/ronald/wt-codex-lastro-parte-2-fila-opus-112019/app/api/tests/test_diagnostico_escala.py:216)

```diff
--- a/app/ponto/services/lastro.py
+++ b/app/ponto/services/lastro.py
@@ -404,3 +404,3 @@
     bateu = acendeu_por == 'batida'
-    return {'bateu': bateu, 'acendeu_por': acendeu_por, 'marcou_as': luz if bateu else None}
+    return {'bateu': bateu, 'acendeu_por': acendeu_por, 'marcou_as': luz if bateu or acendeu_por == 'dispensa' else None}
 
```

#### Mutantes de c2 reescritos

**`d1_bateu.patch`** publica `acesa` como `bateu` no dia. A dispensa sai como batida. [Teste](/home/ronald/wt-codex-lastro-parte-2-fila-opus-112019/app/api/tests/test_dia_do_colab.py:137) [nao verificado]

```diff
--- a/app/ponto/services/dia_do_colab.py
+++ b/app/ponto/services/dia_do_colab.py
@@ -39,3 +39,3 @@
                 'marco': hora, 'tipo': rotulo_tipo.get(tipo, tipo),
-                **leitura_da_lampada(lamp)})
+                **leitura_da_lampada(lamp), 'bateu': bool(lamp.get('acesa'))})
         # NA ORDEM DO TURNO, nao do alfabeto (02/10). `sorted(...items())` ordenava as CHAVES:
```

**`d2_marcou.patch`** publica `justificativa` em `marcou_as` na dispensa do dia. [Asserção](/home/ronald/wt-codex-lastro-parte-2-fila-opus-112019/app/api/tests/test_dia_do_colab.py:152)

```diff
--- a/app/ponto/services/dia_do_colab.py
+++ b/app/ponto/services/dia_do_colab.py
@@ -37,5 +37,8 @@
             vistos.add(hora)
+            campos = leitura_da_lampada(lamp)
+            if campos['acendeu_por'] == 'dispensa':
+                campos['marcou_as'] = lamp['dispensada']
             marcos.append({
                 'marco': hora, 'tipo': rotulo_tipo.get(tipo, tipo),
-                **leitura_da_lampada(lamp)})
+                **campos})
         # NA ORDEM DO TURNO, nao do alfabeto (02/10). `sorted(...items())` ordenava as CHAVES:
```

**`d3_faltou.patch`**, **`d4_dispensa.patch`** e **`d5_isencao.patch`** incluem a dispensa em `Faltou`, omitem a contagem de dispensas e omitem a contagem de isenções, respectivamente. [Teste de dispensa](/home/ronald/wt-codex-lastro-parte-2-fila-opus-112019/app/api/tests/test_dia_do_colab.py:137) · [teste de isenção](/home/ronald/wt-codex-lastro-parte-2-fila-opus-112019/app/api/tests/test_dia_do_colab.py:169) [nao verificado]

```diff
--- a/app/ponto/services/dia_do_colab.py
+++ b/app/ponto/services/dia_do_colab.py
@@ -148,3 +148,3 @@
     batidos = [m for m in marcos if m['bateu'] is True]
-    apagados = [m for m in marcos if m['bateu'] is False and m['acendeu_por'] is None]
+    apagados = [m for m in marcos if m['bateu'] is False]
     partes = ['%s. Eram %d marca(s) previstas e %d foi(ram) batida(s).%s'
```

```diff
--- a/app/ponto/services/dia_do_colab.py
+++ b/app/ponto/services/dia_do_colab.py
@@ -124,3 +124,3 @@
                 'esperava nem cobrou marca nenhuma.' % manda)
-    dispensados = sum(m['acendeu_por'] == 'dispensa' for m in marcos)
+    dispensados = 0
     isentos = sum(m['acendeu_por'] == 'isencao' for m in marcos)
```

```diff
--- a/app/ponto/services/dia_do_colab.py
+++ b/app/ponto/services/dia_do_colab.py
@@ -125,3 +125,3 @@
     dispensados = sum(m['acendeu_por'] == 'dispensa' for m in marcos)
-    isentos = sum(m['acendeu_por'] == 'isencao' for m in marcos)
+    isentos = 0
     dispensas_e_isencoes = ''
```

**`d6_apagada.patch`** força `acesa=True` na leitura do dia. A lâmpada legada com apenas `luz` sai como batida. [Teste](/home/ronald/wt-codex-lastro-parte-2-fila-opus-112019/app/api/tests/test_dia_do_colab.py:137) [nao verificado]

```diff
--- a/app/ponto/services/dia_do_colab.py
+++ b/app/ponto/services/dia_do_colab.py
@@ -39,3 +39,3 @@
                 'marco': hora, 'tipo': rotulo_tipo.get(tipo, tipo),
-                **leitura_da_lampada(lamp)})
+                **leitura_da_lampada(dict(lamp, acesa=True))})
         # NA ORDEM DO TURNO, nao do alfabeto (02/10). `sorted(...items())` ordenava as CHAVES:
```

**`e1_bateu.patch`**, **`e2_marcou.patch`**, **`e3_motivo.patch`** e **`e4_apagada.patch`** alteram o diagnóstico, respectivamente, para publicar `acesa` em `bateu`, publicar `justificativa` em `marcou_as`, apagar `acendeu_por` ou forçar `acesa=True` e voltar a sugerir **Corrigir tipo** para a lâmpada legada. [Teste](/home/ronald/wt-codex-lastro-parte-2-fila-opus-112019/app/api/tests/test_diagnostico_escala.py:147) [nao verificado]

```diff
--- a/app/ponto/services/diagnostico_escala.py
+++ b/app/ponto/services/diagnostico_escala.py
@@ -161,3 +161,3 @@
                 lamps.append({'marco': hora, 'tipo': rotulo.get(tipo, tipo),
-                              **leitura_da_lampada(lamp)})
+                              **leitura_da_lampada(lamp), 'bateu': bool(lamp.get('acesa'))})
         turnos, batidas, tipo_trocado = [], [], []
```

```diff
--- a/app/ponto/services/diagnostico_escala.py
+++ b/app/ponto/services/diagnostico_escala.py
@@ -160,4 +160,7 @@
                     continue
+                campos = leitura_da_lampada(lamp)
+                if campos['acendeu_por'] == 'dispensa':
+                    campos['marcou_as'] = lamp['dispensada']
                 lamps.append({'marco': hora, 'tipo': rotulo.get(tipo, tipo),
-                              **leitura_da_lampada(lamp)})
+                              **campos})
         turnos, batidas, tipo_trocado = [], [], []
```

```diff
--- a/app/ponto/services/diagnostico_escala.py
+++ b/app/ponto/services/diagnostico_escala.py
@@ -161,3 +161,3 @@
                 lamps.append({'marco': hora, 'tipo': rotulo.get(tipo, tipo),
-                              **leitura_da_lampada(lamp)})
+                              **leitura_da_lampada(lamp), 'acendeu_por': None})
         turnos, batidas, tipo_trocado = [], [], []
```

```diff
--- a/app/ponto/services/diagnostico_escala.py
+++ b/app/ponto/services/diagnostico_escala.py
@@ -161,3 +161,3 @@
                 lamps.append({'marco': hora, 'tipo': rotulo.get(tipo, tipo),
-                              **leitura_da_lampada(lamp)})
+                              **leitura_da_lampada(dict(lamp, acesa=True))})
         turnos, batidas, tipo_trocado = [], [], []
```

## 17/12 11:25 · sessao 8b924c347efd · BO-[nome]-DESTRAVA · construtor · origem=Code

RESUMO: achado | proximo: Code rodar o Retrato com Django e certificar o RED | onde: app/folha/tests/test_retrato_porta_pelo_motivo.py:263

O cadastro passou a devolver os donos por data e os pais LIMBO-FOLGAS vivos. A Folha chama essa resposta e grava a orientação na publicação do dia. A comparação em memória reproduziu as mesmas publicações e gavetas em quatro cenários da base e da cópia. `app/escala/services/cadastro_realidade.py:206` · `app/folha/fora_da_folha.py:224` · `app/folha/fora_da_folha.py:260` · `app/folha/tests/test_bo_deise_destrava.py:185`

| Defeito | Cura | Teste que cobra | Quem mais lê | [nao verificado]
|---|---|---|---|
| A montagem na Folha importava `pais_limbo_vivos` e rompia a L-129 | `app/escala/services/cadastro_realidade.py:206` e `app/folha/fora_da_folha.py:224` | `test_o_leitor_so_le_a_tarefa` e `test_MORDE`, `app/folha/tests/test_l129_fora_da_folha_so_le_a_tarefa.py:79` e `:90` | O beco lê os pais em `app/escala/services/cadastro_realidade.py:591`. O Retrato lê a orientação gravada em `app/folha/retrato_folha.py:1042`. |
| A lavra dublada do Retrato chegava ao ORM da escala | `app/folha/tests/test_retrato_porta_pelo_motivo.py:139` | Vínculo, editor, Plano de Folgas, gaveta e parcial, `app/folha/tests/test_retrato_porta_pelo_motivo.py:235`, `:241`, `:248`, `:263`, `:310`, `:313` e `:514` | Botão e fio único compartilham o dublê em `app/folha/tests/test_os6_botao_do_dia.py:19`, `app/folha/tests/test_os6_fio_unico_sem_banco.py:110` e `:524`. O BO executa o cadastro real com fontes em memória em `app/folha/tests/test_bo_deise_destrava.py:138`. |

**Rodada sem banco.** BO 6/6, botão 4/4 e fio único 24/24. Na L-129, o selo executado via `unittest` passou de 2 falhas em 3 testes na base para 3/3 na cópia. `app/folha/tests/test_bo_deise_destrava.py:185` · `app/folha/tests/test_os6_botao_do_dia.py:116` · `app/folha/tests/test_os6_fio_unico_sem_banco.py:202` · `app/folha/tests/test_l129_fora_da_folha_so_le_a_tarefa.py:78`

**Retrato.** A sonda em memória reproduziu os nove REDs da base ao interceptar a tentativa de consulta ao ORM. Na cópia, oito cenários passaram e o nono chegou à renderização do fragmento. No módulo completo com dublês de Django, foram 18/20. A renderização do fragmento e o teste da view do PDF ficaram `[nao verificado]` porque faltam os componentes de Django neste ambiente. A suíte de 1.393 testes ficou `[nao verificado]`. `app/escala/alimentacao.py:75` · `app/folha/tests/test_retrato_porta_pelo_motivo.py:263` · `app/folha/tests/test_retrato_porta_pelo_motivo.py:412`

**Censo de dublês.** Os pontos adicionais que exercitam a mesma resposta são o botão e as duas lavras do fio único indicados na tabela. Os controles vizinhos de C5 e C6 usam `espelho_furo`, fora do recorte de folga indefinida. A relavra do acervo usa `espelho_cobrado` no caso examinado e ficou `[nao verificado]` em execução. `app/folha/tests/test_os6_botao_do_dia.py:87` · `app/folha/tests/test_os6_botao_do_dia_c5.py:155` · `app/folha/tests/test_os6_botao_do_dia_c6.py:41` · `app/chamados/tests/test_raiz_disputa_acervo.py:444`

### Mutantes

Os sete passaram por `git apply --check` individualmente. Na rodada de 34 testes por mutante, os resultados foram os seguintes. [nao verificado]

| Mutante | Alteração e resultado |
|---|---|
| m1 | Apaga a gravação da orientação. 6 falhas. `app/folha/tests/test_bo_deise_destrava.py:189` |
| m2 | Recoloca a instrução de responder na própria data da folga. 6 falhas. `app/folha/retrato_folha.py:1061` · `app/folha/tests/test_bo_deise_destrava.py:219` |
| m3 | Inclui a parcial e trata todas as candidatas como folga indefinida. 1 falha. `app/folha/tests/test_bo_deise_destrava.py:229` |
| m4 | Abre o Plano de Folgas sem consultar a permissão da tela. 1 falha. `app/folha/retrato_folha.py:1056` · `app/folha/tests/test_bo_deise_destrava.py:210` |
| m5 | Relê o cadastro ao abrir a gaveta. 6 falhas do BO e 4 erros adicionais por ausência de `django.core`. `app/folha/portas_retencao.py:249` · `app/folha/tests/test_bo_deise_destrava.py:253` · `app/folha/tests/test_os6_botao_do_dia.py:116` |
| m6 | Grava a orientação mesmo com folga definida. 2 falhas. `app/folha/tests/test_bo_deise_destrava.py:241` · `app/folha/tests/test_os6_fio_unico_sem_banco.py:245` |
| m7 | Esvazia a resposta de folgas indefinidas, tratando todas como definidas. 6 falhas. `app/escala/services/cadastro_realidade.py:218` · `app/folha/tests/test_bo_deise_destrava.py:189` |

Patches deslocados e m7, para aplicar **um por vez** a partir da raiz da cópia.

**m1**

```diff
--- a/app/folha/fora_da_folha.py
+++ b/app/folha/fora_da_folha.py
@@ -257,10 +257,6 @@
             _data, _f, _acao = (_publicacao[k] for k in ('data', 'fio', 'acao'))
             _datas.append(_data)
             if com_motivos_por_dia:
-                dono_folga = donos_folga.get(cid, {}).get(d['data'])
-                if dono_folga is not None:
-                    _publicacao['folga_do_mes'] = publicacao_da_folga_do_mes(
-                        dono_folga, empresa.pk, _data, pais_limbo.get(cid))
                 _motivos_por_dia.append({'data': _data, 'motivo': d['motivo']})
                 _publicacoes.append(_publicacao)
             if _f == 'nao_sei':
```

**m3**

```diff
--- a/app/escala/services/cadastro_realidade.py
+++ b/app/escala/services/cadastro_realidade.py
@@ -205,8 +205,7 @@
 
 def folgas_indefinidas_do_mes(colabs, por_colab):
     """Devolve os donos por data de folga indefinida e os pais LIMBO-FOLGAS vivos por colaborador."""
-    candidatas = {cid: [d['data'] for d in dias if d['motivo'] == 'espelho_indefinida'
-                       and 'PARCIAL_SEM_PERIODO' not in (d.get('protestos') or ())]
+    candidatas = {cid: [d['data'] for d in dias if d['motivo'] == 'espelho_indefinida']
                   for cid, (_, dias) in por_colab.items()}
     candidatas = {cid: dias for cid, dias in candidatas.items() if dias}
     if not candidatas:
@@ -215,8 +214,7 @@
     ini = min(map(min, candidatas.values()))
     fim = max(map(max, candidatas.values()))
     _, cadastro = _carga_do_cadastro({(ini, fim): candidatas.keys()}, colabs)
-    folgas = {cid: [dia for dia in dias if cadastro[cid, ini](dia)['folga_nao_definida']]
-              for cid, dias in candidatas.items()}
+    folgas = candidatas
     folgas = {cid: dias for cid, dias in folgas.items() if dias}
     if not folgas:
         return {}, {}
```

**m6**

```diff
--- a/app/folha/fora_da_folha.py
+++ b/app/folha/fora_da_folha.py
@@ -258,7 +258,7 @@
             _datas.append(_data)
             if com_motivos_por_dia:
                 dono_folga = donos_folga.get(cid, {}).get(d['data'])
-                if dono_folga is not None:
+                if True:
                     _publicacao['folga_do_mes'] = publicacao_da_folga_do_mes(
                         dono_folga, empresa.pk, _data, pais_limbo.get(cid))
                 _motivos_por_dia.append({'data': _data, 'motivo': d['motivo']})
```

**m7**

```diff
--- a/app/escala/services/cadastro_realidade.py
+++ b/app/escala/services/cadastro_realidade.py
@@ -215,8 +215,7 @@
     ini = min(map(min, candidatas.values()))
     fim = max(map(max, candidatas.values()))
     _, cadastro = _carga_do_cadastro({(ini, fim): candidatas.keys()}, colabs)
-    folgas = {cid: [dia for dia in dias if cadastro[cid, ini](dia)['folga_nao_definida']]
-              for cid, dias in candidatas.items()}
+    folgas = {}
     folgas = {cid: dias for cid, dias in folgas.items() if dias}
     if not folgas:
         return {}, {}
```

## 17/12 11:25 · sessao ae7d07584b7a · - · - · origem=Ronald (tmux)

**Censo estático do bit `CelulaDia.trabalha`.** O varredor AST da cópia atribuiu oito escritas ORM ao modelo, todas em `app/ponto/portas/celula.py:341,352,725,734,940,1041,1054,1430`. A inspeção encontrou também a escrita indireta `315 → 323 → 1114`. Quatro operações gravam o bit: geração periódica (`1041`), regeneração (`315,341,352`, com delegação do dia em `872`), edição humana e troca de plantão (`725,734,812`) e reversão (`940`). O gerador enriquece apenas DNA no ramo histórico (`1054`). Lavra, carimbos e desfazer julgamento escrevem outros campos (`1203,1303,1374,1398,1413`). A cascata de exclusão de colaborador e o `SET_NULL` de geradora são declarados em `app/escala/models.py:1821,1832`. A cópia incremental lê o campo e repõe a janela só na sombra via `DELETE` e `COPY` (`bin/sombra_incremental.sh:32–37,51–68,70–82`). Procedimento do varredor em `app/core/censo_escritas.py:720–740`.

**Quem pode mudar.** A precedência usa o bit mesmo quando a geradora perdeu a vigência. Se a célula deixar de nascer, a precedência usa o vínculo que responder ou passa a `None`, com efeitos no fato trabalho, status, calendário e diagnóstico (`app/ponto/precedencia.py:348–368,376–414`, `app/ponto/status_dia.py:298,304`, `app/colaboradores/services/calendario.py:642`, `app/ponto/services/dia_do_colab.py:89,95–100,123–141`). A semana do posto perde o dia previsto se a pessoa integrar a semana (`app/escala/services/semana_do_posto.py:71–87,132–144`). Vigia de entrada perde candidatos cujas lâmpadas preenchiam as guardas (`app/ponto/services/vigia_entrada.py:124–143`). `EC.eh_dia_trabalho` cai na aritmética quando falta célula, logo vínculo aberto ou sucessor ainda pode gerar resposta de trabalho nos leitores dessa família; previsto e dinheiro só mudam se a fatia/vínculo e demais guardas os alcançarem (`app/escala/models.py:1226–1235`, `app/escala/utils.py:2417–2435`, `app/ponto/services/fechamento.py:232–241,935–951`). O150 não altera o contador do O155 neste passo; o cadastro do contador registra a opção (b) em `app/docs/BACKLOG.md:1601`; instrução de estacionar está no aval fornecido [nao verificado no disco].

**Quem já recorta.** A grade lavrada testa T4.2 antes do bit e dá `fora_vinculo` nas duas classes pós-demissão quando o cadastro diz desligado. Esse ramo atende folha, espelho, relatórios e consumidores do fio (`app/escala/services/leitor_celula.py:38–60,515–526`, `app/folha/export.py:338`, `app/ponto/services/espelho.py:543`, `app/relatorios/furos.py:155,220`, `app/chamados/services/materializacao.py:535,585`). Retenção e informativo de rescisão separam os públicos e recortam fim em D inclusivo (`app/folha/export.py:1340–1361,1395–1403,1433–1444`). O protesto de cadastro sem vínculo em dia de trabalho já exclui as duas classes (`app/ponto/supra_juiz.py:212–224`). A emissão de falta/parcial no cartório e o vigia de hora guardam com juiz de desligado; fábrica, reconciliação de grade, frota e diagnóstico de jornada filtram ativos nas respectivas entradas (`app/ponto/services/cartorio.py:2067,2132`, `app/ponto/services/vigia_de_hora.py:29,167`, `app/chamados/services/fabrica_da_celula.py:112,201`, `app/ponto/management/commands/reconciliar_grade.py:106`, `app/relatorios/dia_da_frota.py:37,50`, `app/escala/services/cadastro_realidade.py:291,297`). O estado atual é o critério desses filtros. Distribuição entre dados consistentes, inconsistentes e reativados [nao verificado].

**Ausente, `False` e `None` são contratos diferentes.** Veto compartilhado não veta se ausente, veta folga com `False`; falta de célula não absolve no reconciliador, enquanto `False` relavrado é candidato ao CSF, sujeito a guardas; `None` é limbo e pode cobrar (`app/ponto/marcos.py:202–210`, `app/chamados/reconciliador.py:1220–1234,1710–1734`, `app/chamados/juizes.py:507–522`).

**Inventário complementar.** Foram 38 módulos Python de `app` com leitura/consumo literal do campo ou seu insumo, incluindo escritores que comparam, excluindo comentários, testes, migrações e falsos positivos. Os demais sítios do levantamento, além dos acima: [nao verificado]

- Tela, turno e cadastro: `app/escala/models.py:1984`, `app/escala/folgas.py:90,756,766,824`, `app/escala/servico_jornada.py:272,310`, `app/escala/utils.py:1056`, `app/escala/services/furos_diarios.py:314–315`, `app/escala/services/propositor.py:474,485`, `app/colaboradores/services/calendario.py:871–873`, `app/colaboradores/services/feriado_do_posto.py:98,429,457–458`, `app/pautas/services.py:457`. A prévia do plano exibe o valor em JS em `app/templates/escala/plano_folgas.html:162`. A API expõe resultados das autoridades em `app/api/views.py:266,914,1551`, `app/api/views_core.py:252`, `app/api/views_mensageria.py:1843–1844,1992–1993,2096–2100`.
- Fio, mérito e diagnóstico: `app/chamados/juizes.py:731`, `app/chamados/services/fabrica_da_celula.py:228`, `app/chamados/services/fila_por_causa.py:202–210`, `app/ponto/supra_juiz.py:91,345,621,638`, `app/ponto/services/cartorio.py:1375,1469,1609,2451,2510`, `app/ponto/services/flip_auto.py:218–223`, `app/ponto/services/passivo_s84.py:96`, `app/ponto/services/esmeril_espelho.py:71,128,130`, `app/ponto/services/vigia_cadastro_futuro.py:85–88`, `app/ponto/services/vigia_entrada.py:81`.
- Auditoria e medidores: `app/chamados/management/commands/auditar_invariantes_chamados.py:379,1468,1567`, `app/chamados/management/commands/medir_ramo_slot_celula.py:219`, `app/colaboradores/management/commands/corrigir_escala_retroativa.py:118`, `app/escala/management/commands/celulas_contra_o_template.py:29,46`, `app/ponto/management/commands/censo_fase_12x36.py:393`, `app/ponto/management/commands/dna_x_batida_real.py:59,65`, `app/ponto/management/commands/plano_b_no_dinheiro.py:142–144`, `app/ponto/management/commands/tripwire_celulas.py:30,98,259,340`, `bin/r5_idempotencia_frota.py:53–56`. Cada medida só muda se o dia integrar sua seleção, e contagens por leitor [nao verificado]. Cobertura de acessos externos ou dinâmicos fora da cópia [nao verificado].

## 17/12 11:24 · sessao 6f1e45ab8b11 · - · - · origem=Ronald (tmux)

**Mapa.** O gerador da cópia já respeita `EscalaColaborador.data_fim` inclusive. Ele percorre os dias de vigência declarada, pergunta `vinculo_cobre_a_data` e só então calcula e cria a célula. O regenerador também pergunta a esse juiz antes de criar. A pergunta temporal ignora `Colaborador.data_demissao`, enquanto `esta_desligado` responde pelo estado atual, sem data. A redação antiga do backlog conflui esses dois fatos. `app/ponto/portas/celula.py:280`, `app/ponto/portas/celula.py:332`, `app/ponto/portas/celula.py:1008`, `app/ponto/portas/celula.py:1033`, `app/escala/alimentacao.py:197`, `app/escala/alimentacao.py:213`, `app/colaboradores/services/desligamento.py:26`, `app/docs/BACKLOG.md:1507`.

- Vínculo ativo sem fim ou com fim ainda cobrindo o dia pode gerar trabalho. O cadastro comum já recusa vínculo novo de desligado, mas o desligamento deixa o vínculo futuro previamente cadastrado, porque `fechar_vigencia` recusa produzir `fim < início`. Um vínculo inativo com fim posterior pode também ser candidato na janela futura. A divisão dos 2.546 casos por caminho é [nao verificado]. `app/colaboradores/services/vinculo.py:92`, `app/colaboradores/services/vinculo.py:619`, `app/colaboradores/services/vinculo.py:636`, `app/colaboradores/services/vinculo.py:663`, `app/colaboradores/services/vinculo.py:853`, `app/ponto/portas/celula.py:1035`, `app/docs/BACKLOG.md:1507`.
- Agendamento grava intenção, com escala viva até a efetivação. A grade roda às 05:50 e o agendado efetiva às 06:06. As duas portas podem calcular um dia futuro coberto pela EC aberta. Incidência desse caminho no dado [nao verificado]. `app/colaboradores/services/desligamento.py:140`, `app/colaboradores/management/commands/efetivar_desligamentos_agendados.py:38`, `app/config/crons.py:467`, `app/config/crons.py:481`.
- A célula anterior ao ato pode sobreviver por período já passado no desligamento retroativo ou por ter ficado fora do suplemento: regenerador protege outra cobertura, editada e lavra. O cron vigia existentes de hoje em diante e preserva o bit passado. `fechar_vigencia` já regenera futuras geradas a partir de `max(hoje + 1, min(fins) + 1)`, sem teto e sem recálculo. No caso coberto pela cura, a porta preserva a linha, retira o trabalho e, no futuro, limpa geradora com trilha. O teste mostra a devolução pela reabertura. `app/colaboradores/services/vinculo.py:639`, `app/colaboradores/services/vinculo.py:650`, `app/ponto/services/cadastro_futuro.py:23`, `app/ponto/services/cadastro_futuro.py:54`, `app/ponto/portas/celula.py:281`, `app/ponto/portas/celula.py:1047`, `app/ponto/tests/test_cadastro_futuro_c4.py:108`.
- Para evidenciar preexistência, compare `CelulaDia.gerada_em` com `HistoricoVinculo.criado_em` do evento efetivo com `data=D`, distinguindo a marca de agendamento. `regenerada_em` e `dna_anterior` registram a última mudança, portanto essa comparação data o nascimento da linha, enquanto a origem histórica do bit pode continuar indeterminada. `app/escala/models.py:1841`, `app/escala/models.py:1853`, `app/colaboradores/models.py:577`, `app/colaboradores/services/desligamento.py:150`, `app/colaboradores/services/desligamento.py:176`.
- LEI-DESLIGADO já pousou e o retentor usa `esta_desligado`, devolve vazio inclusive antes de D, com informativo DP separado. A migração parcial de leitores crus SITUACAO-LEITOR-CRU também pousou. No invalidador, o `update` de `fechar_vigencia` não aciona signals, porém o `save` de `encerrar_vinculo` ainda aciona a regeneração de vigência e o corte de todos os `previsto_em` do colaborador, sem competência. `app/docs/BACKLOG.md:739`, `app/docs/BACKLOG.md:747`, `app/folha/export.py:1331`, `app/colaboradores/services/vinculo.py:639`, `app/colaboradores/services/vinculo.py:824`, `app/escala/signals.py:34`, `app/escala/signals.py:137`, `app/ponto/services/fechamento.py:1954`.

**Origem e escopo.** A menor fatia deve aplicar uma decisão única de nascimento nas duas entradas automáticas de `ponto/portas/celula.py`, mantendo o juiz temporal de EC e o critério pós-demissão que a lei autorizar. Trocar só o cron deixa o `create` do regenerador. Há um candidato temporal já usado, `_fora` T4.2, que combina `data_demissao`, `esta_desligado` e batidas apuráveis civis de D+1 em diante. Ele classifica a pessoa toda como `POS_DEMISSAO_CURA` ou `POS_DEMISSAO_DP`, não alcança desligamento agendado, e `fora_vinculo` genérico também alcança D quando falta lastro. Portanto evite reutilizar o booleano amplo como filtro de nascimento e confirme a transposição de exigibilidade para previsto. A decisão de abrangência está pendente. São dois ramos e uma decisão compartilhada, sem novos campos ou migration no desenho de origem. Estimativa de linhas [nao verificado]. Mão única e construtor conforme L-126. `app/ponto/portas/celula.py:337`, `app/ponto/portas/celula.py:1033`, `app/core/juizes.py:1331`, `app/escala/services/leitor_celula.py:15`, `app/escala/services/leitor_celula.py:38`, `app/docs/RELATO.md:557`, `app/docs/RELATO.md:562`, `CLAUDE.md:159`, `app/docs/LEIS.md:149`.

- Entra de DESLIGAR-ENCERRA-TUDO(a) e COMPLEMENTO-LAUDO o bloqueio de novos dias pelas ECs futuras indevidas e o tratamento das células já criadas pela mesma porta, em passivo com `!` próprio. A alteração de vínculo pelo evento fica fora do aval atual. `absorver_vigencias_posteriores` fornece o molde para um vínculo futuro que nunca vigeu, mas mantém `data_fim`, então desativar a EC que já tem fim não elimina sua vigência declarada. O censo amplo e sua migração/selo (b/c), a liquidação de chamados (d), os 62 vínculos impossíveis e o invalidador sem recorte seguem separados. `app/docs/BACKLOG.md:740`, `app/docs/BACKLOG.md:1505`, `app/docs/BACKLOG.md:1506`, `app/docs/BACKLOG.md:1508`, `app/docs/BACKLOG.md:1509`, `app/docs/BACKLOG.md:2346`, `app/colaboradores/services/vinculo.py:754`, `app/escala/alimentacao.py:197`, `x_2_aval.txt:1`.
- Na lista x_3, o arquivo mínimo `app/ponto/portas/celula.py` coincide com FOLHA-ONLINE-DEFASAGEM, FOLHA-MAIS-FERIADO, O10-D-PERMUTA e PAR-PELO-TURNO. Ampliar para `escala/alimentacao.py` acrescenta MEDIDA-FOLHA-BASE. Ampliar para os serviços de desligamento/vínculo cruza DESLIGADO-PORTA-DO-CHAMADO, além de FOLHA-ONLINE e WIZARD-FASE em `vinculo.py`. Estado/intensidade do conflito das cópias [nao verificado].
- O padrão literal é **Single Source of Truth / Aggregate Root**, com **Single Writer Principle** e o precedente **Bitemporal data** para cobertura no dia. `app/docs/GLOSSARIO.md:11`, `app/docs/GLOSSARIO.md:12`, `app/docs/GLOSSARIO.md:27`, `app/docs/PLANO-PADROES.md:49`.

## 17/12 11:24 · sessao 4838645000d2 · CUSTO-DE-COORDENACAO-TURNOS-1012-0235 · verificador · origem=Code

RESUMO: verde | proximo: registrar a correção e seguir o rito do opus final sobre a junção com a main | onde: x_brief.md:24 [nao verificado]

**Aval e correção.** A correção se sustenta pela PARADA 5 e pela L-081. A opção (a) autoriza o descarte por idade e diz expressamente «código igual». A folga de 1 s restringe os casos em que a idade permite o corte. O brief explicita essa fronteira dentro do aval, conforme a L-004. A decisão cabe no item 2, que o BACKLOG atribui ao opus. x_pergunta.txt:1, x_aval.txt:1–2, x_correcoes.txt:1, x_brief.md:22–24, .claude/skills/paradas-e-avais/SKILL.md:40–46, app/docs/LEIS.md:62,110, app/docs/PROMPTS.md:3641, app/docs/BACKLOG.md:2950.

**Brief e código.** A precisão fecha a divergência anterior. Se `T` é o lançamento mais antigo, um processo vivo, ilegível e comprovadamente nascido antes de `T − 1 s` deixa de impedir o corte por idade. A partir de `T − 1 s`, inclusive no último segundo antes de `T` e depois de `T`, a ilegibilidade persistente mantém `nao sei` e o B1 devolve `disparo=False`. Se falta o horário do pedido, o código usa o menor timestamp válido lido até o resultado da tarefa. É nesse sentido cronológico que leio «primeira linha datada» no brief. A ordem real dos transcripts fica [nao verificado]. x_brief.md:24, x_codigo.txt (candidata, bin/disjuntor.py:582, :602, :607–620, :661–670 e :690–692).

**Notas de rito**

- **B3.** A PARADA 4 exige registrar no topo do RELATO `DESENHO <obra>: lei=<nome válido> pergunta=... -- aval CUSTO-ITEM2-A-1712-1120` e marcar a pergunta `RESPONDIDA` no mesmo ato. Pela via da resposta registrada, o carimbo deve alcançar o disparo e a última reprovação `DESENHO`. O opus independente deve abrir e aprovar depois do aval, com `ERRO-BOBO <obra>` e `arvore=<hex>` no handback. Essa soltura vale para a árvore aprovada, comparada fora de `app/docs/`. Registro, horários e soltura efetiva [nao verificado]. .claude/skills/paradas-e-avais/SKILL.md:20–39, app/docs/PROMPTS.md:3592, app/docs/CORTES.md:644, bin/disjuntor.py:1180–1208, :1995–2008 e :2424–2434.
- **Pétrea e recibo.** `bin/disjuntor.py` está na JUIZ-FECHADA e a obra segue o rito antigo, com opus construtor. Antes do merge, a suíte inteira da árvore da junção precisa estar verde e o novo opus final deve gravar `APROVA-DIFF CUSTO-DE-COORDENACAO-TURNOS-1012-0235 guardado=<sha256>` em `logs/CUSTO-DE-COORDENACAO-TURNOS-1012-0235/final/laudo_*.md`, para o diff que vai pousar, excluído `app/docs/`. O k3 declara ausência de recibo. A exceção de partida cobre só os itens 1 e 3. Árvore da junção, inteira e recibo novo [nao verificado]. bin/codex_pergunta.sh:293–302, CLAUDE.md:293–302, app/docs/CORTES.md:681–682, .claude/skills/cura-e-selos/SKILL.md:50–51, .claude/skills/codex-e-agentes/SKILL.md:28–32, x_laudo.md:4–6, app/docs/PROMPTS.md:3656.
- **Risco aceito.** O laudo registra a reprodução em memória do processo antigo que abre a saída depois. A ausência de produtor em produção fica [nao verificado]. x_aval.txt:1, x_brief.md:23, x_laudo.md:10–18, CLAUDE.md:165–167.

## 17/12 11:24 · sessao 150fb775a315 · - · - · origem=Ronald (tmux)

**Abertura.** O defeito passa pela entrada de obra como problema de origem com impacto medido. A vaga do construtor segue condicionada ao pós-dia 20 e ao pouso de `competencia_ja_paga`. A cópia registra esta última obra travada e carece da definição do juiz em código de produção. O aval fornecido estabelece ordem origem → passivo → `!` por empresa e competência. Dispensa das condições da fila [nao verificado]. `CLAUDE.md:233`, `app/docs/BACKLOG.md:1507`, `app/docs/GRADE-MESTRA.md:911`, `app/docs/RELATO.md:2533`, `app/docs/RELATO.md:5306`.

**Definição vigente.** A cobertura do vínculo é início/fim inclusivos, com recusa ao inativo sem fim. `vinculo_do_dia` escolhe qual vínculo cobre o dia e invalida uma geradora nomeada fora da vigência. A demissão efetiva prevalece para **exigibilidade**, conforme o aval de 5/12. `esta_desligado` entrega o estado atual, sem data. Já existe resposta temporal de exigibilidade em T4.2 `_fora`, declarada para o Cartório, o supra e a grade. Em dia ulterior à demissão efetiva, ela escolhe entre cura e DP com base em qualquer batida apurável a partir da meia-noite civil de D+1, em toda a vida restante. Dia D sem fato na ata recebe dispensa. Esse juiz tem granularidade e dependências próprias do realizado. `app/escala/alimentacao.py:213`, `app/escala/alimentacao.py:277`, `app/docs/CORTES.md:533`, `app/colaboradores/services/desligamento.py:26`, `app/docs/PROMPTS.md:3551`, `app/docs/PROMPTS.md:3552`, `app/docs/PROMPTS.md:3570`, `app/escala/services/leitor_celula.py:38`.

O recorte LU-13 começa **depois de D** e resguarda editadas, com batida e exportadas. Preservar último dia de trabalho, readmissão, marcações e cauda noturna é parte do complemento. L-085 atribui a cauda ao dia de início, sem criar nova jornada no D+1, e L-132 separa o par iniciado depois de uma troca de vínculo. O caso com marca própria pós-demissão é DP/readmissão, com preservação das batidas. A reativação apaga a data de demissão atual, registra a reativação e depende de novo vínculo administrativo. `app/docs/CORTES.md:563`, `app/docs/BACKLOG.md:1509`, `app/docs/LEIS.md:119`, `app/docs/LEIS.md:155`, `app/docs/PROMPTS.md:3551`, `app/colaboradores/services/desligamento.py:273`.

**Perguntas de lei/desenho que podem alterar a implementação**

1. A previsão de data ulterior à demissão anunciada para um aviso **ainda ativo** deve parar em D, ou só parar quando o evento se efetivar? BUG 96 conserva a escala até D e o RED O66 afirma exigibilidade enquanto a situação ainda é ativa, mas ambos deixam em aberto a célula prevista previamente para depois de D. Há também a lacuna inversa: desligado sem data não oferece D para recorte. `app/colaboradores/services/desligamento.py:143`, `app/chamados/tests/test_o66_classe_c_memoria.py:299`, `app/colaboradores/models.py:325`, `app/docs/CORTES.md:563`.
2. Qual trilha distingue readmissão real de vínculo futuro órfão? `esta_desligado` conhece o estado atual, `vinculo_do_dia` conhece cobertura, o histórico contém eventos e o complemento manda preservar readmissão. Nenhum destes, isolado, declara o pareamento histórico a usar na limpeza. Qual representação cancela o futuro sem `fim < início`? L-021 proíbe esse par e o escritor atual recusa o fechamento. `app/docs/BACKLOG.md:1506`, `app/docs/BACKLOG.md:1509`, `app/colaboradores/services/desligamento.py:273`, `app/colaboradores/models.py:548`, `app/docs/LEIS.md:72`, `app/colaboradores/services/vinculo.py:853`.
3. Na guarda **com batida** do passivo, vale marca apurável no dia do turno, qualquer marca física inclusive retratada, e a proteção é do dia ou de todo o colaborador? A L-025 é sobre apuração, o T4.2 usa batida apurável em qualquer dia ulterior e corte civil, e o juiz do dia da batida oferece cauda, órfã civil e reapresentação pontual. LU-13 dá a direção sem escolher este universo. Manter todos os estratos no censo. `app/docs/CORTES.md:563`, `app/docs/LEIS.md:76`, `app/escala/services/leitor_celula.py:38`, `app/ponto/turnos.py:3024`, `app/ponto/turnos.py:3070`.
4. LU-14 “remover com trilha” admite conservar linha como `trabalha=False` sem marcos, ou exige remoção física? O ramo atual conserva a linha para vínculos de perguntas e denuncia a reescrita futura. Até hoje retém a geradora histórica e só carimba trilha por linha se houver cobrança no dia. Qual alcance e denúncia para retroativo entre D+1 e hoje? O complemento-3 retirou o contrato prévio e o novo aval mantém `!` depois do DIFF. `app/docs/CORTES.md:564`, `app/docs/LEIS.md:71`, `app/ponto/portas/celula.py:281`, `app/docs/PROMPTS.md:2421`, `app/docs/RELATO-ARQUIVO.md:45457`.
5. O contrato retirado levantou também pago fora, afastado e efeito lateral do invalidador. Pago fora depende da autoridade `competencia_ja_paga`, não da leitura de lavra exportada. A lei do INSS já resolve a origem para afastado com vínculo vigente, que deve ter célula. Aplicar `afastado_hoje` como exclusão adicional do passivo [nao verificado]. O `save` do vínculo pode zerar carimbo da competência protegida, e é obra de outro escopo; no passivo, provar proteção inclusive de carimbos. `app/docs/RELATO-ARQUIVO.md:45461`, `app/docs/PROMPTS.md:1328`, `app/docs/PROMPTS.md:2328`, `app/docs/RELATO.md:2533`, `app/docs/BACKLOG.md:1508`, `app/escala/signals.py:145`.

**Contrato e RED.** As fontes são vínculo com vigência, status e data do colaborador, proveniência da `CelulaDia`, marcas dos juízes existentes e competência pela janela da empresa. Unidade dia-colaborador, única no banco, e contagem de pessoas distintas por estrato. `CelulaDia.gerada_em` comparado ao `HistoricoVinculo.criado_em` mede anterioridade da linha onde existe evento, não o estado histórico do bit, pois a regeneração mantém `gerada_em` e só guarda DNA imediatamente anterior. Usar os REDs da regra antes do código. `app/escala/models.py:1821`, `app/escala/models.py:1841`, `app/escala/models.py:1975`, `app/colaboradores/models.py:584`, `app/ponto/services/fechamento.py:1926`, `app/docs/LEIS.md:138`.

| Caso | RED proposto pela regra |
|---|---|
| Vínculo cobre D−1 e D | `trabalha=True` quando é dia do ciclo; preservar último dia. D sem marca não retém. `app/escala/alimentacao.py:213`, `app/docs/PROMPTS.md:3552`, `app/docs/BACKLOG.md:1509` |
| D+1 com cauda de plantão iniciado D | A marca fica em D e zero nova jornada em D+1 pelo resto do plantão. `app/docs/LEIS.md:119`, `app/docs/LEIS.md:155` |
| D+1 com desligamento efetivo, vínculo sem fim ou com início posterior | Nenhum `trabalha=True` novo no gerador ou no ramo de criação da regeneração; `EscalaColaborador` e colaborador iguais no antes/depois. `app/docs/PROMPTS.md:3551`, `app/docs/LEIS.md:67`, `app/ponto/portas/celula.py:334`, `app/ponto/portas/celula.py:1033` |
| Dia depois de fim do vínculo, sem demissão | O vínculo expirado continua sem poder gerar esse dia; o vínculo sucessor válido responde pelos próprios dias. `app/escala/alimentacao.py:213`, `app/ponto/management/commands/gerar_celulas.py:269` |
| Readmissão comprovada | Preservar turno do vínculo novo e último dia/realizado do antigo, sem preencher automaticamente o intervalo sem vigência. `app/docs/BACKLOG.md:1509`, `app/colaboradores/services/desligamento.py:273` |
| Editada, com batida, exportada ou 09 guardada | Contar em estrato próprio e provar zero mudança de célula, batida e gravado; marca do dia pós-D encaminhada ao DP. `app/docs/CORTES.md:563`, `app/docs/PROMPTS.md:3551`, `app/docs/LEIS.md:161` |
| Afastado com vínculo vigente | Continua gerando célula e deixa a ausência cobrir o dia. `app/docs/PROMPTS.md:1328`, `app/ponto/portas/celula.py:996` |
| Existente gerada elegível | Só depois da origem; teste da porta exige trilha/reversão e segunda execução sem mudança, após decisão sobre a forma da remoção. `app/docs/CORTES.md:564`, `app/docs/LEIS.md:65`, `app/docs/LEIS.md:71`, `app/docs/LEIS.md:144` |

**Padrão literal.** “single source of truth / um juiz por pergunta” e “Bitemporal data | vinculo do dia x vinculo de hoje”. A célula mantém o padrão “Single Source of Truth / Aggregate Root” com exceção formal da regeneração. A intervenção em `ponto/` é mão única e mover a regra para uma autoridade já existente dispensa migration como desenho mínimo, condicionado às perguntas. `app/docs/PLANO-PADROES.md:55`, `app/docs/GLOSSARIO.md:11`, `app/docs/GLOSSARIO.md:27`, `CLAUDE.md:159`.

## 17/12 11:24 · sessao 2a257c5dc736 · O155 · verificador · origem=Code

RESUMO: verde | proximo: registrar as correções e conferir o PREPARA da O50 antes de abrir construtor | onde: app/docs/BACKLOG.md:1507

**Correção 1 confirmada.** O aval de 13/11 já atribui à O50, na subvariante **(a)**, encerrar os vínculos vigentes ou futuros no desligamento e tratar as células futuras pela porta. `O50-CELULA-APOS-DESLIGAMENTO` é o registro de 11/11 que essa subvariante absorveu. A correção cabe nesse escopo e preserva a ordem do aval novo. Registre como **DECIDIDO PELA LEI L-001** nas duas passagens do aval sobre o gerador: “O gerador já respeita a vigência declarada. A O50 deve provar e curar o caminho do desligamento que deixa cobertura após a demissão.” A causa de cada célula da sonda fica [nao verificado]. `app/docs/PROMPTS.md:2220`, `app/docs/BACKLOG.md:1506–1509`, `app/docs/LEIS.md:59`, `CLAUDE.md:218–225`, `x_aval.txt:1`, `x_correcoes.txt:1–2`

**O código da cópia confirma a correção.** `gerar_celulas_periodo` consulta `vinculo_cobre_a_data` antes de calcular ou criar a célula. O juiz exige início até o dia e, se houver fim declarado, inclui o próprio dia do fim e exclui os posteriores. Para células já geradas de hoje, o cron só regenera se o juiz do dia devolver vínculo, e o juiz recusa a geradora fora da vigência. Já o desligamento passa `data_demissao` a `fechar_vinculos_ativos`, que seleciona os ativos. `fechar_vigencia` deixa como estão os que começam depois dessa data. Para os fechados, já chama a regeneração das células geradas estritamente futuras. A identidade da cópia com a ponta atual da `main` está [nao verificado]. `app/ponto/portas/celula.py:1026–1044`, `app/escala/alimentacao.py:213–224`, `app/escala/alimentacao.py:281–298`, `app/escala/alimentacao.py:332–370`, `app/ponto/management/commands/gerar_celulas.py:316–325`, `app/colaboradores/services/desligamento.py:185–187`, `app/colaboradores/services/vinculo.py:619–620`, `app/colaboradores/services/vinculo.py:636–669`, `app/colaboradores/services/vinculo.py:853–863`, `app/ponto/services/cadastro_futuro.py:23–27`

**A porta indicada é a certa para o passivo elegível.** `regenerar_celulas_vinculo` põe `trabalha=False` e retira os marcos de célula gerada pelo vínculo corrigido, fora da vigência, quando outro vínculo não cobre o dia e a guarda de lavra permite. A linha é preservada. Para data futura, a porta também retira a geradora e carimba a reescrita. O ramo não filtra batida e o passado sem cobrança não recebe ali os três carimbos da célula. O DIFF deve demonstrar a triagem da LU-13 e a trilha da LU-14 antes do apply. Com batida pós-demissão, o encaminhamento é ao DP. `app/docs/LEIS.md:71`, `app/docs/LEIS.md:171`, `app/ponto/portas/celula.py:281–327`, `app/docs/CORTES.md:563–564`, `app/docs/PROMPTS.md:3551`

**Limite literal do aval.** Sim, a cura **de código da origem da O50** cabe em cópia própria sem o `!` de dado, uma vez cumprido o PREPARA. A sequência é provar e curar a origem, apresentar o DIFF do passivo por empresa e competência, obter o `!` próprio do Ronald para aplicar pela porta e só depois trocar o contador. Sai do limite limpar antes da cura, gravar escala ou vínculo sem esse `!`, aplicar fora do DIFF autorizado, tocar a 09 guardada ou abrir construtor da O155 antes de retirar o passivo. A 09 fica nomeada fora do zero. A fila independente segue. `x_aval.txt:1–2`, `x_lei.txt:1`, `CLAUDE.md:31–34`, `CLAUDE.md:187–192`, `.claude/skills/paradas-e-avais/SKILL.md:40–51`, `app/docs/LEIS.md:161`

**Notas de regras vivas.** A correção 2 procede. A exceção registrada em 13/11 antecede a condição posterior de 16/11 para este PREPARA: depois de **20/11/2026 e do pouso de `competencia_ja_paga`**. O contrato de cinco condições foi retirado. As dez perguntas seguem para o censo. LU-13 e LU-14 seguem com suas ressalvas, medição de frota e `!` retroativo próprio. A remissão da LU-14 a pergunta de lei pede conferir o que ainda sobra após aplicar o corte e o aval da porta. Antes do construtor, valem dossiê verde, zero pergunta de lei, RED e, quando exigível, reconferência verde com recibo válido ou dispensa literal. Pouso, dossiê, teor e resposta das dez perguntas, recibo e elegibilidade individual ficam [nao verificado]. `app/docs/PROMPTS.md:2221`, `app/docs/PROMPTS.md:2415–2421`, `app/docs/BACKLOG.md:1507`, `app/docs/CORTES.md:563–564`, `.claude/skills/fila-e-dossie/SKILL.md:31–35`, `CLAUDE.md:218–225`, `x_correcoes.txt:3`

**Ajuste à conferência anterior.** A nota sobre a L-126 deve dizer que sua emenda retirou `ponto/portas/celula.py` dos proibidos do construtor Codex. Seguem o rito RED e a verificação final em mão única. `app/docs/LEIS.md:149`, `.claude/skills/codex-e-agentes/SKILL.md:36–44`

**Volta ao Ronald.** A conferência não encontrou lacuna real para devolver agora. O próximo ato que depende dele é o `!` sobre o DIFF do passivo. A foto histórica pareada da 09 fica [nao verificado]. O aval permite seguir com essa pendência nomeada, e o selo geral continua exigindo igualdade para todo colaborador na mesma janela. `x_aval.txt:1–2`, `x_leitura_lei.md`, `app/docs/BACKLOG.md:1601`, `CLAUDE.md:193–203`

## 17/12 11:22 · sessao 5196acfdb0e8 · CUSTO-DE-COORDENACAO-TURNOS-1012-0235 · verificador · origem=Code

RESUMO: vermelho | proximo: alinhar o limiar da decisao 5 com o aval e reconferir | onde: bin/disjuntor.py:602

**1. Aval e regras vivas.** O aval escolhe a opção (a), emenda a decisão 5 e pede novo opus final sobre a junção com a main. Isso cabe no item 2. O rito registrado para a obra é opus construtor, seguido de opus final completo com `APROVA-DIFF`, pois `bin/disjuntor.py` integra a lista pétrea. O aval pode seguir para a conferência desse rito. x_pergunta.txt:1, x_aval.txt:1–2, app/docs/PROMPTS.md:3641, app/docs/BACKLOG.md:2950, app/docs/CORTES.md:681–682, CLAUDE.md:293–302, bin/codex_pergunta.sh:296.

**2. Emenda.** O brief repete a decisão do aval sem ampliar o texto. Usa o lançamento mais antigo como fronteira, preserva `nao sei` para o ilegível posterior e registra o mesmo risco aceito do processo antigo que abre a saída depois. A reprodução em memória consta do laudo. Ausência de produtor em produção [nao verificado]. x_aval.txt:1, x_brief.md:22–23, x_laudo.md:11–20, CLAUDE.md:165–167.

**3. Código.** O trecho anexado implementa uma fronteira diferente. Se o lançamento mais antigo é `T`, o código descarta o ilegível vivo por idade somente quando `nasceu < T − 1 s`. Um processo que nasceu `0,5 s` antes de `T` e segue ilegível mantém `nao sei` e impede o corte. Para quem nasceu depois de `T`, a ilegibilidade persistente também mantém `nao sei` e o B1 devolve `disparo=False`, como manda a emenda. bin/disjuntor.py:582, :602, :607–620 e :690–692 no x_codigo.txt.

O escopo literal exige fechar essa diferença. Para cumprir o texto atual, a comparação deve usar `nasceu < T` quando o lançamento é conhecido. Para cumprir **“código igual”**, o texto precisa de aval explícito para `nasceu < min(saidas.values()) − 1 s`, com `nao sei` na faixa de um segundo e com a primeira linha datada como referência quando falta o `tool_use`. app/docs/LEIS.md:62, x_aval.txt:1, x_brief.md:23, bin/disjuntor.py:582, :602 e :670 no x_codigo.txt.

**Notas de rito, sem divergência**

- **B3.** A PARADA 4 exige registrar a resposta no topo no ato, com `DESENHO <obra>: lei=<nome válido> pergunta=... -- aval CUSTO-ITEM2-A-1712-1120`, e marcar a pergunta `RESPONDIDA`. Na via pela resposta registrada, o carimbo deve alcançar o disparo e a última reprovação `DESENHO`. O opus independente deve abrir e aprovar depois do aval, com `ERRO-BOBO <obra>` e `arvore=<hex>` no handback. A soltura vale para a árvore aprovada, comparada fora de `app/docs/`. Registro, relógios e estado do B3 [nao verificado]. .claude/skills/paradas-e-avais/SKILL.md:20–39, app/docs/CORTES.md:644, app/docs/PROMPTS.md:3592, bin/disjuntor.py:155, :1180, :2004 e :2427.
- **Recibo.** Antes do merge, a inteira da árvore deve estar verde e o opus final deve gravar `APROVA-DIFF CUSTO-DE-COORDENACAO-TURNOS-1012-0235 guardado=<sha256>` em `logs/CUSTO-DE-COORDENACAO-TURNOS-1012-0235/final/laudo_*.md`, com o digest do diff que vai pousar, excluído `app/docs/`. O k3 traz um digest e declara ausência de recibo. A exceção de partida cobre só os itens 1 e 3. Árvore da junção, inteira e recibo novo [nao verificado]. x_laudo.md:4–6, CLAUDE.md:301, .claude/skills/cura-e-selos/SKILL.md:50–51, .claude/skills/codex-e-agentes/SKILL.md:29–32, app/docs/PROMPTS.md:3656.

## 17/12 11:21 · sessao a914e07fffdd · O155 · verificador · origem=Code

RESUMO: vermelho | proximo: corrigir a premissa da O50 e reconferir o aval | onde: app/ponto/portas/celula.py:1033

**Divergência confirmada na cópia.** O aval diz que “o gerador ignora o fim do vínculo”. `gerar_celulas_periodo` chama `vinculo_cobre_a_data` antes de calcular ou criar a célula. O juiz exige `data_inicio <= dia` e, quando há `data_fim`, `dia <= data_fim`. O ramo do cron que regenera as células de hoje também consulta o vínculo do dia, cuja geradora é recusada fora da vigência. `x_aval.txt:1`, `app/ponto/portas/celula.py:1026–1044`, `app/escala/alimentacao.py:213–224`, `app/ponto/management/commands/gerar_celulas.py:316–325`, `app/escala/alimentacao.py:281–298`

**Correção exata da premissa e do primeiro passo.** “O gerador já respeita a vigência declarada do vínculo. A origem a conferir na O50 é o desligamento que deixa vínculo com cobertura após a demissão. Primeiro provar e corrigir esse caminho. Depois tratar o passivo elegível pela porta existente, com `!` próprio.” O desligamento passa `data_demissao` ao fechamento, que seleciona vínculos ativos e só grava o fim nos iniciados até aquela data. Um vínculo futuro recusado fica como estava e pode continuar dando cobertura. Para os vínculos fechados, já há chamada para regenerar células geradas estritamente futuras. Qual desses caminhos explica cada célula da sonda fica [nao verificado]. `app/docs/LEIS.md:59`, `app/colaboradores/services/desligamento.py:166–187`, `app/colaboradores/services/vinculo.py:619–620`, `app/colaboradores/services/vinculo.py:636–669`, `app/colaboradores/services/vinculo.py:853–863`, `app/ponto/services/cadastro_futuro.py:23–27`

### O que vale para a O50

- **Dona confirmada.** `O50-CELULA-APOS-DESLIGAMENTO` é o registro de 11/11 para essa classe. A execução pertence à subvariante **(a)** de `O50-DESLIGAR-ENCERRA-TUDO`, que absorveu esse complemento. A O155 fica com a mudança do contador e seu selo. `app/docs/BACKLOG.md:1506–1507`, `app/docs/BACKLOG.md:1601`, `app/docs/PROMPTS.md:2220`
- **PREPARA continua condicionado a duas coisas:** depois do dia 20 **e** depois do pouso de `competencia_ja_paga`. O contrato de cinco condições foi retirado pelo Complemento 3. As dez perguntas seguem para o censo do PREPARA, com teor e respostas [nao verificado]. O aval B mantém essas condições. O cumprimento efetivo dos dois marcos fica [nao verificado]. `app/docs/BACKLOG.md:1507`, `app/docs/PROMPTS.md:2415–2421`, `x_aval.txt:1`
- **LU-13 e LU-14 seguem vivas.** A LU-13 dá a direção para dias após D e ressalva exportada, editada e dia com batida. A LU-14 dá a direção de remover com trilha. Ambas exigem medir a frota antes e `!` próprio para o apply retroativo. O BACKLOG ainda manda levar a LU-14 como pergunta de lei. O aval resolve a ordem e indica a porta. O rito manda registrar o que a lei escrita já resolve e levar ao chat só a lacuna residual demonstrada. `app/docs/CORTES.md:563–564`, `app/docs/BACKLOG.md:1507`, `CLAUDE.md:193–225`, `x_aval.txt:1–2`

### Até onde vai o aval

- **Sim, cabe construir a cura de código em cópia sem `!` de dado**, depois da correção da premissa, dos pré-requisitos da O50 e da conferência exigível. O aval escolhe **origem → passivo pela porta, com `!` próprio após DIFF por empresa e competência → contador**. Até lá, a O155 fica sem construtor. A 09 fica intocada, com o selo nomeado fora do zero. A fila independente segue. `x_aval.txt:1–2`, `x_lei.txt:1`, `CLAUDE.md:189–192`, `CLAUDE.md:208–225`, `.claude/skills/paradas-e-avais/SKILL.md:40–51`
- **A porta é a certa para o passivo elegível.** Fora da vigência, `regenerar_celulas_vinculo` pode pôr `trabalha=False` numa célula gerada pelo vínculo corrigido, se outro vínculo não cobrir o dia e a lavra não o barrar. A linha permanece registrada. Para a futura, a porta também retira a geradora e guarda a informação da reescrita. O ramo não testa batida apurável como guarda de elegibilidade. Essa triagem vem antes da chamada, conforme LU-13 e O66. Com batida pós-demissão, o destino é o DP para revisar o cadastro. `app/docs/LEIS.md:71`, `app/ponto/portas/celula.py:281–327`, `app/docs/CORTES.md:563–564`, `app/docs/PROMPTS.md:3551`
- **Sai do limite** limpar antes da cura da origem, gravar escala ou vínculo sem o `!` próprio, aplicar antes do DIFF, liberar a lavra para atingir a 09, abrir construtor da O155 agora ou antecipar a troca do contador. `x_aval.txt:1`, `CLAUDE.md:31–34`, `CLAUDE.md:189–192`, `app/docs/LEIS.md:161`

**Notas de regra viva.** A construção segue o dossiê, o censo e o RED do rito aplicável. A L-126 restringe o construtor Codex em `ponto/portas/celula.py`. O selo geral continua exigindo igualdade para todo colaborador na mesma janela. Nomear a 09 fora do zero registra a pendência. `.claude/skills/fila-e-dossie/SKILL.md:31–35`, `.claude/skills/cura-e-selos/SKILL.md:15–19`, `app/docs/LEIS.md:149`, `app/docs/BACKLOG.md:1601`, `x_aval.txt:1`

A associação da cópia à ponta da `main`, o estado da fila e dos recibos, a elegibilidade individual das células e a foto histórica pareada da 09 ficam [nao verificado].

## 17/12 11:18 · sessao c446f85e8b06 · LASTRO-PARTE-2-FILA-OPUS · verificador · origem=Code

RESUMO: bloqueia 3 | fila 5 | proximo: corrigir a frase, compartilhar a leitura da lâmpada e fechar o selo de relógio | onde: app/ponto/services/dia_do_colab.py:158

O diff corrige os casos carimbados de isenção e dispensa nos dois serviços. A prova fornecida registra `rc=0` em 1.527 testes da candidata. A cópia contém o código do diff nos pontos revisados. A identidade Git do hash, a execução independente da suíte com banco e a incidência em produção ficam [nao verificado]. `app/ponto/services/dia_do_colab.py:40`, `app/ponto/services/diagnostico_escala.py:163`, anexo `x_9_red.txt:1`.

## BLOQUEIO

1. **A frase ganha uma afirmação de casamento que a consulta civil não prova.** O novo `not batidos` dispara quando todas as lâmpadas acesas são isentas ou dispensadas. Se a lista civil contém uma saída à meia-noite já casada no turno da véspera, a frase agora diz que ela «não casou com marco nenhum». Reproduzi a saída executando a projeção e a frase da cópia com esse insumo sintético. Na base, a lâmpada isenta entrava em `acesos` e suprimia a frase. A ata já publica `orfas`, e a casa tem uma autoridade para atribuir batidas ao dia do turno. `app/ponto/services/dia_do_colab.py:59`, `app/ponto/services/dia_do_colab.py:152`, `app/ponto/services/cartorio.py:779`, `app/ponto/turnos.py:3036`, anexo `x_1_diff.patch` no hunk de `_veredito_do_dia`.
2. **A nova resposta por marco nasce em dois lugares.** Os dois serviços repetem a guarda do estado lavrado, a chamada a `como_acendeu` e as condições que publicam `bateu` e `marcou_as`. `como_acendeu` responde pelo motivo e pelo valor associado. A decisão de quando confiar nele e de quando publicar uma marcação continua duplicada. A L-061 e a regra da testemunha pedem uma leitura compartilhada. `app/ponto/services/dia_do_colab.py:40`, `app/ponto/services/diagnostico_escala.py:163`, `app/ponto/services/lastro.py:385`, `app/docs/LEIS.md:97`, `CLAUDE.md:14`.
3. **A lista de relógio encolheu com um teste ainda no relógio real.** O decorador cobre `DiaDoColabTests`. A outra classe, `DuasAutoridadesDiscordandoTest`, ainda chama `timezone.localdate()` no `setUpTestData`. O selo devolve zero para o arquivo inteiro ao encontrar `freeze_time`, então a retirada da lista passa sem verificar a segunda classe. O diagnóstico tem a classe inteira congelada. `app/api/tests/test_dia_do_colab.py:39`, `app/api/tests/test_dia_do_colab.py:205`, `app/api/tests/test_dia_do_colab.py:230`, `app/core/tests/test_selo_teste_sem_relogio.py:28`, `app/core/tests/testes_sem_relogio.txt:12`, `app/api/tests/test_diagnostico_escala.py:27`.

## FILA

1. **Desconhecido vira falta e o total fica sem uma parcela na frase.** `acesa=None`, inclusive `pendente=True`, e ausência da chave `acesa` saem como `bateu=false` e entram em `Faltou`. A pauta só aponta estado explicitamente `False`, e o lastro pula pendentes. Um marco do DNA sem lâmpada entra no total do dia com `bateu=null`, mas fica fora das parcelas narradas. A própria prova espera cinco previstas, uma batida, uma dispensa e duas faltas. A quinta é `15:00`, visível só no JSON. A identificação do marco ausente também usa somente a hora, o que pode esconder outra ocorrência com a mesma hora. `app/ponto/services/dia_do_colab.py:36`, `app/ponto/services/dia_do_colab.py:50`, `app/ponto/services/dia_do_colab.py:152`, `app/ponto/services/cartorio.py:970`, `app/pautas/services.py:462`, `app/ponto/services/lastro.py:138`, `app/api/tests/test_dia_do_colab.py:150`.
2. **Lâmpada acesa sem origem demonstrável.** `acesa=True` sem `luz` nem carimbo sai como `bateu=true`, `acendeu_por=batida`, `marcou_as=null`. Há fixture do produtor para essa forma. Uma isenção antiga sem carimbo, com luz na hora prevista, também sai como batida. A lavratura documenta que a ata antiga é ambígua. `None` no segundo argumento evita apresentar a hora planejada como marcação no primeiro caso. O julgamento e a nota de marco nominal passam `hora` e recuperam o previsto como fallback. Os caminhos de ponta sem par também passam `None`, e a nota consegue dizer apenas «consta acesa na ata». `app/ponto/tests/test_t40_ata_lampadas.py:10`, `app/ponto/services/cartorio.py:612`, `app/ponto/services/lastro.py:331`, `app/ponto/services/lastro.py:350`, `app/ponto/services/lastro.py:394`, `app/ponto/services/lastro.py:406`, `app/ponto/services/lastro.py:417`.
3. **O diagnóstico ainda deriva o tipo pela primeira batida do mesmo minuto.** `por_hora.setdefault` escolhe a primeira ocorrência de `HH:MM`. Se duas batidas desse minuto têm tipos diferentes, a ação pode usar a outra ocorrência. A ata já carrega `tipo_real` quando conhecido, e o juiz de batida já publica `tipo_divergente`. Em ata legada sem `tipo_real`, a identidade fica [nao verificado] pela hora isolada. `app/ponto/services/diagnostico_escala.py:168`, `app/ponto/services/cartorio.py:740`, `app/ponto/juiz_batida.py:110`.
4. **O dia ainda mistura o recorte civil com a ata da jornada.** A lista civil pode omitir a saída da madrugada que aparece em `marcou_as` na jornada anterior, e seu corte termina em `23:59:59`, deixando de fora frações desse último segundo. A lista do diagnóstico usa `data_turno`. Uma batida retratada sai das duas listas. Enquanto a ata ainda trouxer a luz antiga, os dois leitores continuam publicando `bateu=true`, e o diagnóstico fica sem ação de tipo se nenhuma batida apurável coincidir. A porta agenda a relavra. `app/ponto/services/dia_do_colab.py:40`, `app/ponto/services/dia_do_colab.py:59`, `app/ponto/services/diagnostico_escala.py:141`, `app/ponto/services/diagnostico_escala.py:177`, `app/ponto/turnos.py:3026`, `app/ponto/registro_batida.py:377`.
5. **Outros leitores ainda dão sentidos diferentes à luz.** A grade usa o fallback histórico e transporta a luz sintética com o carimbo de isenção. A conferência de resposta e a materialização de chamados leem `luz` para conferir hora sem consultar o carimbo. O status exclui `isencao` e `dispensada` de `n_bat`; a conta correspondente do cartório exclui apenas `dispensada`. São caminhos anteriores ao diff, registrados como divergência da obra original. `app/escala/services/leitor_celula.py:177`, `app/escala/services/leitor_celula.py:199`, `app/chamados/juizes.py:1545`, `app/chamados/services/materializacao.py:471`, `app/ponto/status_dia.py:186`, `app/ponto/services/cartorio.py:1674`, `app/docs/BACKLOG.md:2062`.

## Escrita, leitura e saídas

| Campo da ata | Quem escreve e quem lê |
|---|---|
| `acesa` | `lampadas_do_dia` produz `True`, `False` ou `None`. A dispensa pode acender a lâmpada. O teto pode trocar `False` por `None` com `pendente=True`. Os dois serviços leem pela forma estrita de `estado_da_lampada`. `app/ponto/services/cartorio.py:705`, `app/ponto/services/cartorio.py:744`, `app/ponto/services/cartorio.py:879`, `app/ponto/services/cartorio.py:979`, `app/ponto/marcos.py:20`. |
| `luz` | O cartório copia a hora da coluna ou do casamento por proximidade. A isenção pode fornecer a hora planejada. A dispensa de dia inteiro ou por justificativa limpa a luz ao acender. `como_acendeu` lê a luz depois dos carimbos. `app/ponto/services/cartorio.py:705`, `app/ponto/services/cartorio.py:744`, `app/escala/utils.py:914`, `app/ponto/services/cartorio.py:879`, `app/ponto/services/lastro.py:394`. |
| `isencao`, `dispensada` | A grade origina o crédito de isenção e a dispensa parcial. O cartório copia os carimbos e também escreve `dispensada=<motivo>` para cobertura integral ou justificativa. `como_acendeu` dá precedência à dispensa se ambos estiverem presentes. O cartório entrega a ata à porta `lavrar_veredito`. `app/escala/utils.py:914`, `app/escala/utils.py:1374`, `app/ponto/services/cartorio.py:621`, `app/ponto/services/cartorio.py:876`, `app/ponto/services/lastro.py:394`, `app/ponto/services/cartorio.py:2183`, `app/ponto/portas/celula.py:1282`. |

- **Saída por marco.** Lâmpada acesa com luz real, inclusive a string `00:00`, dá `(true, batida, HH:MM)`. Dispensa e isenção carimbadas dão `(false, motivo, null)`, com `motivo` igual a `dispensa` ou `isencao`. A causa específica da dispensa volta no segundo retorno de `como_acendeu` e fica fora do JSON. Apagada, indeterminada ou legada só com luz dá `(false, null, null)`. Nesta última forma a base ainda mostrava a luz em `marcou_as`. Ata agregada ou vazia dá `sem_lampada=true` e campos nulos para os marcos recuperáveis pelo DNA no dia do colaborador. No diagnóstico a lista de lâmpadas fica vazia. `app/ponto/services/dia_do_colab.py:32`, `app/ponto/services/diagnostico_escala.py:157`, `app/ponto/services/lastro.py:394`, `app/escala/services/leitor_celula.py:206`, anexo `x_1_diff.patch`.
- **Frase e bordas.** Sem célula, a frase diz que nenhuma marca foi cobrada. Em dia sem trabalho, diz que nenhuma era esperada e agora pode acrescentar dispensas ou isenções da ata. Na discordância, diz que a grade precisa ser corrigida, chama `len(marcos)` de cobradas e `len(batidas)` de batidas, e acrescenta as dispensas e isenções. Essa contagem de batidas é civil e a frase não fecha uma partição de marcos nesse ramo. O endpoint do dia aceita futuro explícito e usa a mesma frase, sem tratamento próprio para dia em curso. O cartório veta lavra futura e pode publicar pendência no dia corrente. O diagnóstico pela API termina em hoje, e seu indicador de trabalho sem turno exclui o último dia da janela. `app/ponto/services/dia_do_colab.py:125`, `app/api/views_mensageria.py:1752`, `app/api/views_mensageria.py:1993`, `app/api/views_mensageria.py:2022`, `app/ponto/services/cartorio.py:970`, `app/ponto/services/cartorio.py:2415`, `app/ponto/services/diagnostico_escala.py:242`.
- **Troca de marco e meia-noite.** Depois da relavra pela porta, uma batida que acendeu o marco novo sai com a hora planejada nova em `marco` e a luz real em `marcou_as`. Nenhum dos serviços recasa a batida para preencher a lâmpada. No diagnóstico, a saída real de `00:00` no turno anterior pode alimentar `tipo_trocado` e **Corrigir tipo**. No dia do colaborador, a mesma lâmpada pode mostrar `00:00` mesmo com a batida fora da lista civil. `app/ponto/portas/celula.py:529`, `app/ponto/services/cartorio.py:744`, `app/ponto/services/dia_do_colab.py:40`, `app/ponto/services/dia_do_colab.py:59`, `app/api/tests/test_diagnostico_escala.py:167`.

## Consumidores e provas

As duas APIs publicam os campos. A ficha do copiloto inclui o dia inteiro em `hoje`. Na pasta `mensageria`, `core_client` busca as rotas e `ferramentas` injeta os blocos completos. O prompt manda citar o que bateu e o que faltou usando o veredito pronto, e usa `tipo_trocado` e `acoes` para orientar o admin. Não localizei acesso direto de template a `marcou_as` ou `acendeu_por` [nao verificado]. O calendário de tela lê `grade_da_celula` e a pauta tem leitura própria. No diagnóstico, suprimir um `tipo_trocado` também pode tirar um dia da lista de discordâncias se essa era a única razão para incluí-lo e ele não foi pedido explicitamente. `app/api/views_mensageria.py:1993`, `app/api/views_mensageria.py:2025`, `app/colaboradores/services/ficha.py:282`, `mensageria/nucleo/core_client.py:352`, `mensageria/nucleo/ferramentas.py:1062`, `mensageria/nucleo/copiloto.py:223`, `mensageria/nucleo/copiloto.py:239`, `app/colaboradores/services/calendario.py:463`, `app/pautas/services.py:438`, `app/ponto/services/diagnostico_escala.py:108`, `app/ponto/services/diagnostico_escala.py:234`.

| Teste novo | O que o faz falhar na base | [nao verificado]
|---|---|
| Dia com dispensa | `bateu=true` na dispensa. As asserções também prendem o motivo, a hora, a contagem e `Faltou`. `app/api/tests/test_dia_do_colab.py:137`. |
| Dia com isenção | `bateu=true` na isenção. O teste preserva a batida civil e exige hora nula no marco. `app/api/tests/test_dia_do_colab.py:169`. |
| Dia à meia-noite | A base já aceita `00:00`. O primeiro RED é a ausência de `acendeu_por`. O teste protege a meia-noite contra regressão. `app/api/tests/test_dia_do_colab.py:187`, anexo `x_1_diff.patch`. |
| Diagnóstico com isenção e dispensa | A isenção com luz `17:00` encontra a saída real do mesmo minuto e gera **Corrigir tipo** na base. O teste exige que a saída continue na lista de batidas. `app/api/tests/test_diagnostico_escala.py:146`. |
| Diagnóstico à meia-noite | A base já produz a troca de tipo para a saída `00:00`. O primeiro RED é a ausência de `acendeu_por`. O teste prende a ação e a hora da batida real. `app/api/tests/test_diagnostico_escala.py:167`, anexo `x_1_diff.patch`. |

O anexo registra seis mutantes vermelhos no dia e quatro no diagnóstico. Faltou uma prova em que a saída civil pertence à véspera e todos os marcos da jornada atual são isentos ou dispensados. Ela pegaria o bloqueio 1. Também faltam casos explícitos de lâmpada pendente, dois tipos no mesmo minuto, ata ainda acesa após retratação e troca de marco com relavra. Fixar as datas preserva os cenários relativos já escritos, mas retira a variação de data real dessas classes. Cobertura anterior específica de virada de relógio [nao verificado]. `app/api/tests/test_dia_do_colab.py:56`, `app/api/tests/test_dia_do_colab.py:137`, `app/api/tests/test_diagnostico_escala.py:37`, `app/api/tests/test_diagnostico_escala.py:146`, anexo `x_9_red.txt:2`.

O diff de produção altera leitura e apresentação. As gravações diretas do diff estão nas fixtures. A porta de lavra, o motor, as rubricas e a exportação ficam fora do diff fornecido. Efeito financeiro em produção [nao verificado]. `app/api/tests/test_dia_do_colab.py:141`, `app/api/tests/test_diagnostico_escala.py:149`, `app/ponto/portas/celula.py:1203`, anexo `x_1_diff.patch`.

## 17/12 11:12 · sessao 58337e80ad23 · PAR-PELO-TURNO · construtor · origem=Code

RESUMO: achado | proximo: Code rodar os REDs e os 12 mutantes em PostgreSQL | onde: app/ponto/tests/test_par_escritor_unico.py:137

A cura está na cópia. A sintaxe e o `git diff --check` passaram, e os 12 patches passaram em `git apply --check`. Dos testes existentes de eventos em memória, 45 passaram. Um caso ficou bloqueado pela ausência de `django.db` no ambiente. REDs transacionais, execução dos mutantes e incidência em produção ficam **[nao verificado]**. A certificação cabe ao Code e ao opus verificador. `app/ponto/tests/test_juiz_unico_eventos.py:453` · `app/ponto/tests/test_par_escritor_unico.py:137`

| Defeito | Cura | Teste que cobra | Quem mais lê | [nao verificado]
|---|---|---|---|
| Dupla lavra do passivo | Empresa antes de Colaborador. A REGEN exige uma lavra bem-sucedida e só então consome o pedido do alvo. Os pedidos vizinhos seguem pelo callback ou outbox. `app/chamados/services/passivo_validado.py:428` · `app/ponto/portas/regen_exportada.py:270` · `app/ponto/services/efeito_mensal.py:23` | Um e dois plantios, vizinha, mensal aberto, veto e falhas na diária e na Pauta. O caso da vizinha injeta o dia na saída do pareador e executa o encaminhamento real até o commit. `app/ponto/tests/test_par_escritor_unico.py:85` · `app/ponto/tests/test_par_escritor_unico.py:137` | Selo do TXT, calendário e cartão. `app/folha/porta_export.py:624` · `app/colaboradores/services/calendario.py:395` · `app/relatorios/cartao_pela_celula.py:418` |
| Recálculo × aprovação | O escritor relê o mensal sob trava e usa a mesma lista de cifras nos dois ramos. A aprovação individual relê sob trava e grava o carimbo e `atualizado_em`. `app/ponto/services/fechamento.py:1199` · `app/ponto/services/fechamento.py:1431` · `app/ponto/services/fechamento.py:1620` | Duas conexões nas duas ordens, aprovação em lote e segunda aprovação individual recusada. `app/ponto/tests/test_par_escritor_unico.py:332` · `app/ponto/tests/test_par_escritor_unico.py:365` · `app/ponto/tests/test_par_escritor_unico.py:380` | Painel e leitores do mensal. `app/ponto/views.py:1015` · `app/ponto/services/fechamento.py:2126` |
| Crédito dobrado por sobreposição | As marcas da jornada são admitidas antes das rubricas na fatia apontada por `vinculo_do_dia`. A REGEN continua registrando a ambiguidade de cadastro. `app/ponto/services/fechamento.py:265` · `app/ponto/services/fechamento.py:432` · `app/ponto/portas/regen_exportada.py:242` | Par de 240 min no mensal, diária e espelho nas duas ordens, com controles de geradora, cobertura única e virada. `app/ponto/tests/test_par_escritor_unico.py:247` · `app/ponto/tests/test_par_escritor_unico.py:275` | Espelho, Gestão HE e selo do TXT. `app/ponto/services/espelho.py:1213` · `app/ponto/services/gestao_he.py:256` · `app/folha/porta_export.py:624` |
| TXT carimbado antes da recusa | Montagem, vazio e layout precedem o carimbo, a trilha e o registro no mesmo `atomic`. O montador aceita aberto e aprovado pelo mesmo filtro. `app/folha/views.py:229` · `app/folha/views.py:247` · `app/folha/export.py:799` | Lote misto com matrícula longa, vazio, falha após inserir o TXT e lote válido com o crivo de aprovação. O POST usa cifras e selo de entrada controlados pelo teste. `app/folha/tests/test_txt_carimba_depois_do_layout.py:41` · `app/folha/tests/test_txt_carimba_depois_do_layout.py:61` | Histórico e download do TXT. `app/folha/views.py:504` · `app/folha/views.py:538` |
| Pauta da 09 comparava o pago consigo | O pago vem da foto. O devido vem do escritor em memória com `somente_leitura=True` e `calcular_devido=True`. `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:121` | A Pauta afirma `1.5 → 0` na fixture, com hashes do mensal, da diária e do TXT conferidos ao redor do ato. `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:413` | DP pela Pauta e leitores da foto guardada. `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:194` · `app/ponto/services/fechamento.py:802` |

Na REGEN, a lavra oficial cobre `minutos_abonados`, `minutos_previstos` e `minutos_realizados` pelos mesmos três mapas de `por_dia_da_grade` que o retrato usava. Cobre também `horas_reflexo_dsr` e `saldo_banco_horas` com os valores do mensal, na linha de ajuste. A substituição da diária oficial cobre a remoção dos valores anteriores. A REGEN fica com o plano de células, a foto antes/depois e a trilha do ato. O retrato parcial segue disponível pela porta de manutenção. `app/ponto/services/fechamento.py:1340` · `app/ponto/services/fechamento.py:1451` · `app/ponto/services/dia_pago.py:319` · `app/ponto/services/dia_pago.py:382` · `app/ponto/services/dia_pago.py:497` · `app/ponto/services/dia_pago.py:537` · `app/ponto/portas/regen_exportada.py:290` · `app/ponto/management/commands/lavrar_dias_pagos.py:125`

Uma lavra futura admitida pode corrigir as cifras de mensais abertos ou aprovados, as rubricas e a régua das linhas diárias e as cifras do ajuste onde o mesmo par entrava em duas fatias. O passivo admitido também pode mover essas linhas ao incorporar a batida plantada. Quantidade de linhas afetadas e montantes em produção **[nao verificado]**. A batida de chão tem controle de falha após commit. `app/ponto/services/fechamento.py:432` · `app/ponto/services/fechamento.py:1431` · `app/ponto/services/dia_pago.py:382` · `app/chamados/services/passivo_validado.py:545` · `app/ponto/tests/test_par_escritor_unico.py:185`

### Mutantes

Cada patch parte da cura. Os testes indicados são os que devem matar cada mutante. A execução fica **[nao verificado]**. [nao verificado]

**1. Callback repete o alvo.** Cobra uma única lavra em `app/ponto/tests/test_par_escritor_unico.py:137`.

```diff
--- a/app/ponto/services/efeito_mensal.py
+++ b/app/ponto/services/efeito_mensal.py
@@ -26,7 +26,7 @@
     from ponto.services.fechamento import competencia_do_fato
 
     fila = transaction.get_connection().run_on_commit
-    encaminhadas = {competencia, *ja_encaminhadas}
+    encaminhadas = set(ja_encaminhadas)
     restantes = []
     for savepoints, callback, robust in fila[inicio:]:
         if isinstance(callback, EfeitosMensaisDaBatida):
```

**2. Competência vizinha calada.** Cobra a lavra vizinha em `app/ponto/tests/test_par_escritor_unico.py:140`.

```diff
--- a/app/ponto/services/efeito_mensal.py
+++ b/app/ponto/services/efeito_mensal.py
@@ -41,7 +41,7 @@
                 chave = competencia_do_fato(colaborador, efeito.dia)
                 if chave in encaminhadas:
                     continue
-                encaminhadas.add(chave)
+                continue
             restantes.append((savepoints, efeito, robust))
     # Os pedidos remanescentes conservam os savepoints do efeito original.
     fila[inicio:] = restantes
```

**3. Zero lavras aceito como sucesso.** Cobra recusa e rollback em `app/ponto/tests/test_par_escritor_unico.py:146`.

```diff
--- a/app/ponto/portas/regen_exportada.py
+++ b/app/ponto/portas/regen_exportada.py
@@ -325,7 +325,7 @@
 
 def exigir_lavra_do_ato(colaborador, mes, ano, lavrados, barrados):
     """Exige o resultado do escritor para um único colaborador."""
-    if lavrados != 1:
+    if lavrados > 1:
         raise RegenRecusada('Sem lavra de col%s em %02d/%s: %s' %
                             (colaborador.pk, mes, ano, barrados.get(colaborador.pk, 'sem resultado')))
 
```

**4. Consumo antes do sucesso.** Cobra o pedido ainda na fila quando o escritor decide o veto em `app/ponto/tests/test_par_escritor_unico.py:146`.

```diff
--- a/app/ponto/portas/regen_exportada.py
+++ b/app/ponto/portas/regen_exportada.py
@@ -283,13 +283,13 @@
             _n += regenerar_celulas_vinculo(_ec, _de, _ate, autor=autor, motivo=motivo, hoje=hoje,
                                             apesar_da_lavra=motivo, estender_horizonte=bool(_ec.ativa),
                                             apos_julgar=entregar_dias, competencias_no_outbox=no_outbox)
+        confirmar_lavra_do_ato(inicio_efeitos, colaborador, (mes, ano), ja_encaminhadas=no_outbox)
         lavrados, barrados = recalcular_fechamento_mes(
             mes, ano, empresa_id=colaborador.empresa_id, colaborador_ids=[colaborador.pk],
             motivo_exportada=motivo, pauta_dp_propria=pauta_dp_propria,
             propagar_falha=True, retornar_barrados=True,
         )
         exigir_lavra_do_ato(colaborador, mes, ano, lavrados, barrados)
-        confirmar_lavra_do_ato(inicio_efeitos, colaborador, (mes, ano), ja_encaminhadas=no_outbox)
         _h_depois = hash_do_gravado(colaborador, mes, ano)
         _depois = valores_do_gravado(colaborador, mes, ano)
         _regua_depois = regua_das_linhas(colaborador, mes, ano)
```

**5. Save inteiro no escritor.** Cobra os campos escritos no aberto em `app/ponto/tests/test_par_escritor_unico.py:348`.

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -1428,7 +1428,7 @@
                         derivado_em=fechamento.derivado_em,
                     )
                     if fechamento.status == 'aberto':
-                        fechamento.save(update_fields=[*cifras, 'atualizado_em'])
+                        fechamento.save()
                     else:
                         # O save do modelo protege o carimbo de uma linha aprovada.
                         FechamentoMensal.objects.filter(pk=fechamento.pk).update(
```

**6. Save inteiro em aprovar.** Cobra os quatro campos do carimbo e da atualização em `app/ponto/tests/test_par_escritor_unico.py:350`.

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -1626,7 +1626,7 @@
         fechamento.status = 'aprovado'
         fechamento.aprovado_por = por
         fechamento.aprovado_em = timezone.now()
-        fechamento.save(update_fields=['status', 'aprovado_por', 'aprovado_em', 'atualizado_em'])
+        fechamento.save()
     return fechamento
 
 
```

**7. Trava sem releitura.** Cobra a escolha do ramo aprovado após a outra conexão confirmar o carimbo em `app/ponto/tests/test_par_escritor_unico.py:365`.

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -1196,9 +1196,10 @@
                     _ = False
                 else:
                     avisar_dp = not pauta_dp_propria and colab.empresa_id in _exportadas
-                    fechamento, criado = FechamentoMensal.objects.select_for_update().get_or_create(
+                    fechamento, criado = FechamentoMensal.objects.get_or_create(
                         colaborador=colab, mes=mes, ano=ano, defaults={'status': 'aberto'},
                     )
+                    FechamentoMensal.objects.select_for_update().get(pk=fechamento.pk)
                     if avisar_dp:
                         from ponto.portas.regen_exportada import hash_do_gravado, valores_do_gravado
 
```

**8. Segunda admissão do par.** Cobra que só a fatia dona receba os PKs e publique os 240 min em `app/ponto/tests/test_par_escritor_unico.py:247`.

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -430,8 +430,7 @@
                 if not fatia_ini_busca <= dia <= fatia_fim_busca:
                     continue
                 dono = donos_das_batidas.get(identidade_da_batida(batida))
-                if dono == esc.pk or (dono is None and
-                                      (dia in _dias_da_fatia or not fatia_ini <= dia <= fatia_fim)):
+                if dono == esc.pk or dia in _dias_da_fatia or not fatia_ini <= dia <= fatia_fim:
                     batidas_fatia.append(batida)
             ata_do_ato = nullcontext()
             if isinstance(motor, MotorBase):
```

**9. Carimbo antes do layout.** Cobra o estado do lote misto após a recusa em `app/folha/tests/test_txt_carimba_depois_do_layout.py:61`.

```diff
--- a/app/folha/views.py
+++ b/app/folha/views.py
@@ -233,11 +233,6 @@
             from django.urls import reverse
             return resposta_acao(request, ok=False, msg='Nenhum evento a exportar. Verifique se os fechamentos tem dados calculados.', redirect_url=reverse('folha:exportar'))
 
-        _erros_layout = validar_layout_dominio(linhas)
-        if _erros_layout:
-            from core.respostas import resposta_acao
-            from django.urls import reverse
-            return resposta_acao(request, ok=False, msg='Falha de layout no export (%d): %s' % (len(_erros_layout), _erros_layout[0]), redirect_url=reverse('folha:exportar'))
         from .export import conteudo_do_txt
         conteudo = conteudo_do_txt(linhas)
         from .export import nome_canonico
@@ -250,6 +245,12 @@
             registrar_log(request, 'aprovacao_por_geracao', 'FechamentoMensal', 0,
                 'Competencia %02d/%d empresa %s: %d fechamentos aprovados pelo ato de gerar o TXT.' % (
                     mes, ano, empresa.pk, _n_auto))
+
+        _erros_layout = validar_layout_dominio(linhas)
+        if _erros_layout:
+            from core.respostas import resposta_acao
+            from django.urls import reverse
+            return resposta_acao(request, ok=False, msg='Falha de layout no export (%d): %s' % (len(_erros_layout), _erros_layout[0]), redirect_url=reverse('folha:exportar'))
 
         response = HttpResponse(conteudo, content_type='text/plain; charset=utf-8')
         # CAUDA-TRILHA-DO-CARTAO (corte Ronald 17/09): o TXT tambem deixa trilha -- quem, quando, competencia, quantos
```

**10. Vazio esquecido.** Cobra a recusa de `[]` em `app/folha/tests/test_txt_carimba_depois_do_layout.py:69`.

```diff
--- a/app/folha/views.py
+++ b/app/folha/views.py
@@ -228,7 +228,7 @@
         # montar a linha a partir do gravado daria um arquivo que o proprio veredito nao descreve.
         linhas, _ = montar_linhas_export(empresa, mes, ano, itens=_itens, fechamentos=_fechs_lido)
 
-        if not linhas:
+        if linhas is None:
             from core.respostas import resposta_acao
             from django.urls import reverse
             return resposta_acao(request, ok=False, msg='Nenhum evento a exportar. Verifique se os fechamentos tem dados calculados.', redirect_url=reverse('folha:exportar'))
```

**11. Devido sem `calcular_devido`.** Cobra uma Pauta com dois valores distintos em `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:413`.

```diff
--- a/app/pautas/management/commands/pauta_pago_x_devido_exportada.py
+++ b/app/pautas/management/commands/pauta_pago_x_devido_exportada.py
@@ -124,7 +124,7 @@
                 self.stdout.write('col%s: sem FechamentoMensal de %02d/%d -- nao ha PAGO para comparar' % (pk, mes, ano))
                 continue
             dev = recalcular_fechamento_mes(
-                mes, ano, colaborador_ids=[pk], somente_leitura=True, calcular_devido=True,
+                mes, ano, colaborador_ids=[pk], somente_leitura=True,
             ).get(pk)
             if dev is None:
                 sem_devido.append(pk)
```

**12. Batida de chão derrubada pela falha.** Cobra o disparo após commit e a permanência da batida em `app/ponto/tests/test_par_escritor_unico.py:185`.

```diff
--- a/app/ponto/registro_batida.py
+++ b/app/ponto/registro_batida.py
@@ -254,6 +254,11 @@
 def _fechamento_por_evento(colaborador, quando, motivo, *, batida, criada=False, data_turno=None, dias_lavrados=()):
     # Entrega também o dia julgado que saiu da competência da batida.
     # O passivo confirma somente o efeito da competência que lavrou no ato.
+    if criada:
+        from ponto.services.fechamento import competencia_do_fato, recalcular_fechamento_mes
+
+        mes, ano = competencia_do_fato(colaborador, quando)
+        recalcular_fechamento_mes(mes, ano, colaborador_ids=[colaborador.pk], propagar_falha=True)
     with _proteger_fechamento_por_evento(batida):
         from ponto.services.fechamento import recalcular_por_evento
         from ponto.turnos import dias_do_salvamento
```

## 17/12 11:12 · sessao 6547c752da8b · WIZARD-FASE-ALCANCA-A-NAO-EXPORTADA · construtor · origem=Code

RESUMO: achado | proximo: Code rodar a suíte Django e conferir os REDs, Opus verificar | onde: app/colaboradores/tests/test_fase_12x36_tela.py:392

O diff está na cópia sobre `ec22a8e301f98981cbef7fa13ba05b7f1a7461ea`, sem commit. Os três bloqueios foram tratados nos quatro arquivos do brief. `app/colaboradores/services/vinculo.py:88` · `app/escala/services/fase_na_tela.py:176` · `app/escala/models.py:1515` · `app/colaboradores/tests/test_fase_12x36_tela.py:392`

- **Relógio.** A porta usa `timezone.localdate()` no piso e na cópia das folgas. O teste força `date.today()` da porta a enxergar 15/10 e envia no POST os campos do GET no mesmo instante. Às 22h de 14/10 em São Paulo, ambos aceitam D = 14/09. À 01h de 15/10, ambos recusam. O relógio do processo é explícito no teste, então o congelamento não pode apagar a divergência. `app/colaboradores/services/vinculo.py:72` · `app/colaboradores/services/vinculo.py:181` · `app/colaboradores/tests/test_fase_12x36_tela.py:392`
- **Zero.** O caso com foto no mês exige a ausência do aviso, mesmo com a mesma paridade. Foto só no mês vizinho permite o aviso. A contagem também fica `None` se salvar puder copiar o calendário padrão ou reaproveitar outro vínculo com início em D. O controle sem calendário e sem foto continua exigindo zero. `app/escala/services/fase_na_tela.py:241` · `app/colaboradores/tests/test_fase_12x36_tela.py:539` · `app/colaboradores/tests/test_fase_12x36_tela.py:546` · `app/colaboradores/tests/test_fase_12x36_tela.py:559` · `app/colaboradores/tests/test_fase_12x36_tela.py:578`
- **Feriado.** O lote entrega o conjunto ao juiz na instância original. A elegibilidade para carregar feriados vem do mesmo método que o juiz usa. Células `True` e `False` vencem, e lote e leitura diária concordam com `trabalha_em_feriado` nos dois estados. `app/escala/services/fase_na_tela.py:198` · `app/escala/models.py:1231` · `app/escala/models.py:1515` · `app/colaboradores/tests/test_fase_12x36_tela.py:617`

**Consultas do lote por GET, por leitura de código.** Antes eram duas com vínculo ativo, uma de células e uma de folgas, mais uma se o vínculo pudesse folgar em feriado. Depois, o único acréscimo é uma consulta às datas de início de outros vínculos quando o ativo é 12x36 e o mês não tem foto. Nesse caso passa de **2 para 3**. As três opções compartilham o lote. Sem ativo, o lote continua em zero. Total de SQL do GET e latência [nao verificado]. `app/colaboradores/views_fase.py:99` · `app/escala/services/fase_na_tela.py:182` · `app/escala/alimentacao.py:75` · `app/escala/alimentacao.py:94`

Com consultas, relógio e renderização simulados em memória, **22 testes passaram na candidata**, os **6 novos falharam sobre a base** e os **15 mutantes abaixo falharam por asserção**. Cada patch passou individualmente em `git apply --check`. O Python local falhou no import de `django.contrib`. Suíte Django, HTML renderizado pelo Django e navegador [nao verificado]. `app/colaboradores/tests/test_fase_12x36_tela.py:16` · `app/colaboradores/tests/test_fase_12x36_tela.py:392`

## Patches independentes e motivos do RED

**Relógio do piso.** Às 22h, o GET oferece Salvar e o POST recusa D pelo piso de 15/09. `app/colaboradores/tests/test_fase_12x36_tela.py:392`

```diff
--- a/app/colaboradores/services/vinculo.py
+++ b/app/colaboradores/services/vinculo.py
@@ -86,5 +86,5 @@
     modo = (post.get('modo') or 'direto').strip()

-    piso = piso_do_inicio_do_vinculo(colaborador, hoje=timezone.localdate())
+    piso = piso_do_inicio_do_vinculo(colaborador, hoje=datetime.date.today())
     recusa_piso = recusa_do_piso_do_vinculo(data_inicio, piso)
     if recusa_piso:
```

**Relógio da foto.** A cópia pede janeiro e fevereiro quando o mês local ainda é dezembro. `app/colaboradores/tests/test_fase_12x36_tela.py:432`

```diff
--- a/app/colaboradores/services/vinculo.py
+++ b/app/colaboradores/services/vinculo.py
@@ -179,5 +179,5 @@
     ec.folga_calendario = cal
     ec.save(update_fields=['folga_calendario'])
-    hoje = timezone.localdate()
+    hoje = datetime.date.today()
     prox = (hoje.year + 1, 1) if hoje.month == 12 else (hoje.year, hoje.month + 1)
     gerar_foto_folgas(ec, hoje.year, hoje.month)
```

**Sem a guarda da foto.** O zero aparece com folga fotografada no mês exibido. `app/colaboradores/tests/test_fase_12x36_tela.py:546`

```diff
--- a/app/escala/services/fase_na_tela.py
+++ b/app/escala/services/fase_na_tela.py
@@ -241,5 +241,4 @@
         if (ec_atual is not None and ec_atual.ativa and te.pk == ec_atual.tipo_escala_id
                 and desde is not None and desde >= ec_atual.data_inicio
-                and not lote.tem_foto
                 and (not te.folga_calendario_padrao_id
                      or (desde == ec_atual.data_inicio and ec_atual.folga_calendario_id))
```

**Sem a guarda da cópia.** O zero aparece para D = 12/10, embora o calendário padrão do mesmo tipo possa trazer a folga de 14/10. `app/colaboradores/tests/test_fase_12x36_tela.py:559`

```diff
--- a/app/escala/services/fase_na_tela.py
+++ b/app/escala/services/fase_na_tela.py
@@ -242,6 +242,4 @@
                 and desde is not None and desde >= ec_atual.data_inicio
                 and not lote.tem_foto
-                and (not te.folga_calendario_padrao_id
-                     or (desde == ec_atual.data_inicio and ec_atual.folga_calendario_id))
                 and desde not in lote.outros_inicios):
             dias_que_mudam = len(plantao ^ lote)
```

**Sem a guarda do reaproveitamento.** O zero aparece quando a porta dá `atualizar` para o vínculo encerrado que começa em D. `app/colaboradores/tests/test_fase_12x36_tela.py:578`

```diff
--- a/app/escala/services/fase_na_tela.py
+++ b/app/escala/services/fase_na_tela.py
@@ -243,6 +243,5 @@
                 and not lote.tem_foto
                 and (not te.folga_calendario_padrao_id
-                     or (desde == ec_atual.data_inicio and ec_atual.folga_calendario_id))
-                and desde not in lote.outros_inicios):
+                     or (desde == ec_atual.data_inicio and ec_atual.folga_calendario_id))):
             dias_que_mudam = len(plantao ^ lote)
     else:
```

**Contagem sempre `None`.** O aviso some nas duas datas do controle de mesma paridade. `app/colaboradores/tests/test_fase_12x36_tela.py:539`

```diff
--- a/app/escala/services/fase_na_tela.py
+++ b/app/escala/services/fase_na_tela.py
@@ -245,5 +245,5 @@
                      or (desde == ec_atual.data_inicio and ec_atual.folga_calendario_id))
                 and desde not in lote.outros_inicios):
-            dias_que_mudam = len(plantao ^ lote)
+            dias_que_mudam = None
     else:
         plantao = {d for d in dias_mes if (d in novo_mes if (desde is None or d >= desde)
```

**Lote ignora os feriados carregados.** Ao restaurar o juiz depois do patch de teste, a leitura diária dá folga em 12/10 e o lote ainda dá plantão. Na base, o mesmo teste falha porque o juiz recebe a cópia do vínculo. `app/colaboradores/tests/test_fase_12x36_tela.py:652`

```diff
--- a/app/escala/services/fase_na_tela.py
+++ b/app/escala/services/fase_na_tela.py
@@ -200,5 +200,5 @@
         feriados = feriados_de(lugar_do_vinculo(ec), primeiro, ultimo)
     dias = (primeiro + datetime.timedelta(days=k) for k in range(ultimo.day))
-    plantoes = (d for d in dias if ec.eh_dia_trabalho(d, celulas=celulas, folgas=folgas, feriados=feriados) is True)
+    plantoes = (d for d in dias if ec.eh_dia_trabalho(d, celulas=celulas, folgas=folgas, feriados=set()) is True)
     return _PlantoesDoMes(plantoes, tem_foto=tem_foto, outros_inicios=outros_inicios)

```

**Feriado vence célula `True`.** A célula de 13/10 passa a responder folga. `app/colaboradores/tests/test_fase_12x36_tela.py:617`

```diff
--- a/app/escala/models.py
+++ b/app/escala/models.py
@@ -1232,5 +1232,5 @@
                 colaborador_id=self.colaborador_id, data=data).first()
         if cel is not None:
-            return cel.trabalha
+            return cel.trabalha and not self.feriado_vira_folga(data, feriados=feriados)
         return self.eh_dia_trabalho_calculado(data, folgas=folgas, feriados=feriados)

```

**Ignora célula `False`.** Com `trabalha_em_feriado=True`, a célula de 14/10 passa a responder plantão. `app/colaboradores/tests/test_fase_12x36_tela.py:617`

```diff
--- a/app/escala/models.py
+++ b/app/escala/models.py
@@ -1231,5 +1231,5 @@
             cel = CelulaDia.objects.filter(
                 colaborador_id=self.colaborador_id, data=data).first()
-        if cel is not None:
+        if cel is not None and cel.trabalha:
             return cel.trabalha
         return self.eh_dia_trabalho_calculado(data, folgas=folgas, feriados=feriados)
```

**Margem anterior de um dia.** A prévia perde a referência de 31/01 e marca 01/03 como folga. `app/colaboradores/tests/test_fase_12x36_tela.py:506`

```diff
--- a/app/escala/services/fase_na_tela.py
+++ b/app/escala/services/fase_na_tela.py
@@ -188,5 +188,5 @@
     margem = datetime.timedelta(days=31)
     # Com folga no próprio mês, a mais próxima está a no máximo 30 dias.
-    folgas = folgas_do_periodo([ec.pk], primeiro - margem, ultimo + margem)
+    folgas = folgas_do_periodo([ec.pk], primeiro - datetime.timedelta(days=1), ultimo + margem)
     tem_foto = any(primeiro <= d <= ultimo for d in folgas.get(ec.pk, ()))
     outros_inicios = set()
```

**Margem seguinte de um dia.** A prévia perde a referência de 01/03 e marca 31/01 como folga. `app/colaboradores/tests/test_fase_12x36_tela.py:511`

```diff
--- a/app/escala/services/fase_na_tela.py
+++ b/app/escala/services/fase_na_tela.py
@@ -188,5 +188,5 @@
     margem = datetime.timedelta(days=31)
     # Com folga no próprio mês, a mais próxima está a no máximo 30 dias.
-    folgas = folgas_do_periodo([ec.pk], primeiro - margem, ultimo + margem)
+    folgas = folgas_do_periodo([ec.pk], primeiro - margem, ultimo + datetime.timedelta(days=1))
     tem_foto = any(primeiro <= d <= ultimo for d in folgas.get(ec.pk, ()))
     outros_inicios = set()
```

**Sem margem anterior.** A prévia marca 01/10 como folga. `app/colaboradores/tests/test_fase_12x36_tela.py:498`

```diff
--- a/app/escala/services/fase_na_tela.py
+++ b/app/escala/services/fase_na_tela.py
@@ -188,5 +188,5 @@
     margem = datetime.timedelta(days=31)
     # Com folga no próprio mês, a mais próxima está a no máximo 30 dias.
-    folgas = folgas_do_periodo([ec.pk], primeiro - margem, ultimo + margem)
+    folgas = folgas_do_periodo([ec.pk], primeiro, ultimo + margem)
     tem_foto = any(primeiro <= d <= ultimo for d in folgas.get(ec.pk, ()))
     outros_inicios = set()
```

**Sem margem seguinte.** A prévia marca 31/10 como folga. `app/colaboradores/tests/test_fase_12x36_tela.py:502`

```diff
--- a/app/escala/services/fase_na_tela.py
+++ b/app/escala/services/fase_na_tela.py
@@ -188,5 +188,5 @@
     margem = datetime.timedelta(days=31)
     # Com folga no próprio mês, a mais próxima está a no máximo 30 dias.
-    folgas = folgas_do_periodo([ec.pk], primeiro - margem, ultimo + margem)
+    folgas = folgas_do_periodo([ec.pk], primeiro - margem, ultimo)
     tem_foto = any(primeiro <= d <= ultimo for d in folgas.get(ec.pk, ()))
     outros_inicios = set()
```

**Sem o limite do início.** O zero aparece quando D alcança a vigência anterior. `app/colaboradores/tests/test_fase_12x36_tela.py:516`

```diff
--- a/app/escala/services/fase_na_tela.py
+++ b/app/escala/services/fase_na_tela.py
@@ -240,5 +240,5 @@
         plantao = {d for d in dias_mes if d in (lote if desde and d < desde else novo_mes)}
         if (ec_atual is not None and ec_atual.ativa and te.pk == ec_atual.tipo_escala_id
-                and desde is not None and desde >= ec_atual.data_inicio
+                and desde is not None
                 and not lote.tem_foto
                 and (not te.folga_calendario_padrao_id
```

**Sem a igualdade de tipo.** O zero aparece na troca de tipo com a mesma paridade. `app/colaboradores/tests/test_fase_12x36_tela.py:532`

```diff
--- a/app/escala/services/fase_na_tela.py
+++ b/app/escala/services/fase_na_tela.py
@@ -239,5 +239,5 @@
         lote = plantoes_atuais if plantoes_atuais is not None else plantoes_do_vinculo_no_mes(ec_atual, mes, ano)
         plantao = {d for d in dias_mes if d in (lote if desde and d < desde else novo_mes)}
-        if (ec_atual is not None and ec_atual.ativa and te.pk == ec_atual.tipo_escala_id
+        if (ec_atual is not None and ec_atual.ativa
                 and desde is not None and desde >= ec_atual.data_inicio
                 and not lote.tem_foto
```

## 17/12 11:09 · sessao 944d6bf76fbe · FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO · construtor · origem=Code

RESUMO: verde 0 | proximo: Code conferir os REDs e rodar os testes com banco | onde: app/ponto/services/fechamento.py:1219

Resolvi as 13 marcas em 11 arquivos e mantive a base `0181d8ddf6d1ad7e2b0d4c4e1dde3b0263e3b739`. A rodada sem banco passou com 280 testes. A rodada final de 36 testes dirigida aos pontos da junção também passou. Os dez mutantes abaixo falharam por asserção em memória. A certificação pelo Code, a verificação pelo opus e os casos com banco ficam **[nao verificado]**. `app/chamados/tests/test_e4b_classe_e_memoria.py:763`, `app/ponto/tests/test_folha_online_defasagem_c3_sem_banco.py:117`, `app/ponto/tests/test_razao_sobra_fechamento.py:240`

| Marca ou ponto do brief | Main preservada | c92 preservada | Teste que cobra | [nao verificado]
|---|---|---|---|
| `app/chamados/management/commands/backfill_fio_morto_e4b.py:529` | `atomic` dentro do lote, isolando a falha SQL do dia | A porta usa a guarda também no dry. Com TXT fora da guarda, o teste mostra que usar o critério legado impediria a reabertura | `app/chamados/tests/test_e4b_classe_e_memoria.py:763`. Erro SQL real em `app/chamados/tests/test_e4b_c4_orm.py:258` **[nao verificado]** |
| `app/chamados/veredito_lavrado.py:290` | A lavra estrita propaga a falha | A unidade registra a exceção e a nota S2 antes de propagá-la | `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:204` e `:214` |
| `app/ponto/services/ausencia.py:42`, `:665` e `:693` | O anexo recém-gravado é limpo quando o ato falha | `_acorda` chega ao lançamento. O espelho lê e entrega o insumo em lote | `app/ponto/tests/test_folha_online_defasagem_c3_sem_banco.py:117` e `:128` |
| `app/ponto/services/ausencia.py:1197` | A abertura do ato trava Empresa, Colaborador e a linha de ausência | A decisão compara o insumo antes e depois em um só ato. A invalidação reutiliza a trava de Empresa adquirida na abertura | `app/ponto/tests/test_folha_online_defasagem_c3_sem_banco.py:37` e `app/ponto/tests/test_folha_online_defasagem_c5_sem_banco.py:243` |
| `app/ponto/services/cadastro_futuro.py:53` | O recorte de datas entra antes da trava e a seleção respeita o dono | O DIFF e a regeneração usam o mesmo seletor. A regeneração entrega `dias_afetados` | `app/ponto/tests/test_cadastro_futuro_sem_banco.py:823` |
| `app/ponto/services/fechamento.py:1216` | A trava da linha fica no `atomic` da escrita, inclusive no recálculo manual | A leitura da linha para escrita ocorre uma vez por ramo. A lavra comum usa `get_or_create`, a conferência de estoque usa `get`, e a comparação preserva os carimbos quando os valores são iguais | `app/ponto/tests/test_razao_sobra_fechamento.py:240` e `:266` |
| `app/core/tests/test_regua_volta_motivo_nao_se_copia.py:32` e `:75` | `TransactionTestCase`, autocommit e asserção do `FOR UPDATE` | Data explícita nas duas chamadas de cadastro e nas duas de desativação | O próprio teste em `:75` **[nao verificado]** |
| `app/ponto/tests/test_lote7_fato_de_ausencia_acorda_projecao.py:379` | A segunda aprovação levanta `EstadoDaAusenciaMudou` | O teste entrega callbacks e exige uma invalidação no primeiro ato e zero na repetição | O próprio teste em `:379` **[nao verificado]** |
| Dublês de `atomic` | Aceitam `savepoint` | Aceitam `using` e, onde necessário, expõem a conexão | `app/chamados/tests/test_e4b_c6_memoria.py:37`, `app/ponto/tests/test_cadastro_futuro_c3.py:79`, `app/ponto/tests/test_cadastro_futuro_sem_banco.py:359`, `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:109` |

### Achados da decisão 9

- A invalidação dentro da decisão repetia a tomada de Empresa. Passei a consultar as travas já adquiridas antes de chamar `travar_entrega`. O teste cobre a primeira tomada e o reaproveitamento. `app/ponto/services/ausencia.py:75`, `app/ponto/services/fechamento.py:2123`, `app/ponto/tests/test_folha_online_defasagem_c5_sem_banco.py:243`
- Os testes sem banco do carimbo e do E4B precisavam expor a unidade S2 e a transição de estado. O teste da decisão também precisava executar o decorador `atomic` e a abertura do ato. Ajustei essas fronteiras dos dublês. `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:70`, `app/chamados/tests/test_e4_backfill_porta_c3.py:569`, `app/ponto/tests/test_folha_online_defasagem_c3_sem_banco.py:22`
- O censo estático distinguiu os carimbos de aprovação do mensal e as escritas de descrição, prazo e origem da ausência. Nesses sítios, os campos gravados ficam fora do insumo de cálculo. `app/ponto/services/fechamento.py:1638`, `app/ponto/services/fechamento.py:1666`, `app/ponto/services/ausencia.py:168`, `app/ponto/services/ausencia.py:1499`, `app/ponto/services/ausencia.py:1780`
- O grafo local ficou com uma folha em cada app. A `0081` de ponto depende da `0080`, e a `0046` de escala depende da `0045`. Atualizei as duas referências à migration de ponto. Execução das migrations e das sondas **[nao verificado]**. `app/ponto/migrations/0081_fechamentomensal_projecao_lavrada.py:5`, `app/escala/migrations/0046_eventocelula_sem_celula.py:5`, `app/ponto/tests/folha_c20_custo_e_diff.py:30`, `app/ponto/tests/folha_c89_sonda.py:33`
- O diff de `motor_calculo_v2.py` ficou vazio contra a base e contra os dois pais. Os leitores do mensal e do espelho seguem nos pontos do censo. `app/ponto/motor_calculo_v2.py:1`, `app/ponto/services/fechamento.py:2231`, `app/ponto/services/espelho.py:1213`

### Mutantes

**Backfill, perde a main.** Remove o `atomic` do dia. O teste observa apenas a transação do lote na entrada da porta. `app/chamados/tests/test_e4b_classe_e_memoria.py:763`

```diff
--- a/app/chamados/management/commands/backfill_fio_morto_e4b.py
+++ b/app/chamados/management/commands/backfill_fio_morto_e4b.py
@@ -528,9 +528,8 @@
                                     continue
                                 cel = CelulaDia.objects.get(pk=p['cel_id'])
                                 # Isola falhas SQL da porta antes do rollback do savepoint manual do dia.
-                                with transaction.atomic():
-                                    nao = _executar_dia(cel, p['colab'], p['atos'], p['pids'], hoje, agora, user,
-                                                        pela_guarda=True)
+                                nao = _executar_dia(cel, p['colab'], p['atos'], p['pids'], hoje, agora, user,
+                                                    pela_guarda=True)
                                 if nao and nao[0].startswith('bang:'):
                                     p['res'] = nao[0]
                                     del previstos[inicio_push:]
```

**Backfill, perde a c92.** Restringe a guarda ao apply. O dry recusa o credor por causa do TXT e segue sem porta. `app/chamados/tests/test_e4b_classe_e_memoria.py:763`

```diff
--- a/app/chamados/management/commands/backfill_fio_morto_e4b.py
+++ b/app/chamados/management/commands/backfill_fio_morto_e4b.py
@@ -530,7 +530,7 @@
                                 # Isola falhas SQL da porta antes do rollback do savepoint manual do dia.
                                 with transaction.atomic():
                                     nao = _executar_dia(cel, p['colab'], p['atos'], p['pids'], hoje, agora, user,
-                                                        pela_guarda=True)
+                                                        pela_guarda=o['aplicar'])
                                 if nao and nao[0].startswith('bang:'):
                                     p['res'] = nao[0]
                                     del previstos[inicio_push:]
```

**Veredito, perde a main.** A falha da lavra estrita fora de uma unidade deixa de subir. `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:204`

```diff
--- a/app/chamados/veredito_lavrado.py
+++ b/app/chamados/veredito_lavrado.py
@@ -291,7 +291,7 @@
         if unidade is not None:
             exc.add_note(f'S2 juiz pergunta={p.pk}')
             unidade.falhas_s2.append(exc)
-        if estrito or unidade is not None:
+        if unidade is not None:
             raise
         from core.observ import registrar_engolido
         registrar_engolido('chamados.veredito_lavrado', 'juiz_indisponivel', exc,
```

**Veredito, perde a c92.** A falha do juiz fica sem registro na unidade e deixa de subir pela lavra comum. `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:214`

```diff
--- a/app/chamados/veredito_lavrado.py
+++ b/app/chamados/veredito_lavrado.py
@@ -288,10 +288,7 @@
         veredito = (PerguntaDisputa.VL_SIM if _pergunta_materializada_de_fato(p, **corte)
                     else PerguntaDisputa.VL_NAO)
     except Exception as exc:
-        if unidade is not None:
-            exc.add_note(f'S2 juiz pergunta={p.pk}')
-            unidade.falhas_s2.append(exc)
-        if estrito or unidade is not None:
+        if estrito:
             raise
         from core.observ import registrar_engolido
         registrar_engolido('chamados.veredito_lavrado', 'juiz_indisponivel', exc,
```

**Ausência, perde a main.** Uma falha de trilha após o insert deixa o upload sem a chamada de limpeza. `app/ponto/tests/test_folha_online_defasagem_c3_sem_banco.py:128`

```diff
--- a/app/ponto/services/ausencia.py
+++ b/app/ponto/services/ausencia.py
@@ -708,8 +708,6 @@
         a._criada = True
     except Exception:
         # O atomic da porta desfaz o INSERT. No espelho, o INSERT ja pode ter comitado.
-        if agendamento_ferias is None:
-            _apagar_anexo_escrito_agora(a, _nome_antes)
         raise
     return a
 
```

**Ausência, perde a c92.** Cada dia de férias volta a ler e acordar a projeção sozinho, além da entrega do lote. `app/ponto/tests/test_folha_online_defasagem_c3_sem_banco.py:117`

```diff
--- a/app/ponto/services/ausencia.py
+++ b/app/ponto/services/ausencia.py
@@ -665,8 +665,7 @@
     try:
         with _tx.atomic():
             a.save()
-            if _acorda:
-                insumo_depois = _insumo_da_folha([a.pk])
+            insumo_depois = _insumo_da_folha([a.pk])
     except Exception as _exc:                            # noqa: BLE001
         _anexo_orfao_apagado = _apagar_anexo_escrito_agora(a, _nome_antes)
         if not (isinstance(_exc, _IE)
@@ -703,8 +702,7 @@
         # LOTE 7: o fato NASCEU (inclusive ja aprovado, e o espelho de ferias) -- a projecao das competencias dele acorda.
         # Os caminhos que devolvem linha existente (`retornar*`, `_reabrir`) nao passam aqui: nada nasceu, ou quem muda e
         # `mudar_estado`, que acorda por si.
-        if _acorda:
-            _acordar_projecao(colaborador, {}, insumo_depois, motivo='ausencia criada #%s' % a.pk)
+        _acordar_projecao(colaborador, {}, insumo_depois, motivo='ausencia criada #%s' % a.pk)
         a._criada = True
     except Exception:
         # O atomic da porta desfaz o INSERT. No espelho, o INSERT ja pode ter comitado.
```

**Cadastro, perde a main.** Retira o recorte anterior à trava e desliga o filtro de dono. O teste encontra datas fora do recorte na trava. `app/ponto/tests/test_cadastro_futuro_sem_banco.py:823`

```diff
--- a/app/ponto/services/cadastro_futuro.py
+++ b/app/ponto/services/cadastro_futuro.py
@@ -67,11 +67,10 @@
     """Seleção de dias compartilhada pelo DIFF e pela regeneração do cadastro."""
     existentes = alcance_celulas_geradas(
         hoje=hoje, colaborador_id=ec.colaborador_id, travar=travar,
-        desde=desde, datas=datas,
     )
     # Não filtrar pela geradora: amanhã ainda pode nomear o vínculo velho.
     dias = existentes if travar else list(existentes.order_by('data').values_list('data', flat=True))
-    if dias and not substitui_dono:
+    if False:
         from escala.alimentacao import vinculos_dos_dias
 
         pares = [(ec.colaborador_id, d) for d in dias]
```

**Cadastro, perde a c92.** A regeneração escreve o dia, mas o conjunto que informa o alcance do ato fica vazio. `app/ponto/tests/test_cadastro_futuro_sem_banco.py:823`

```diff
--- a/app/ponto/services/cadastro_futuro.py
+++ b/app/ponto/services/cadastro_futuro.py
@@ -53,8 +53,6 @@
     with transaction.atomic():
         dias = dias_futuros_do_cadastro(ec, hoje=hoje, desde=desde, datas=datas,
                                       substitui_dono=substitui_dono, travar=True)
-        if dias_afetados is not None:
-            dias_afetados.update(dias)
         total = 0
         for dia in dias:
             total += regenerar_celulas_vinculo(
```

**Mensal, perde a main.** A leitura para escrita deixa de adquirir a trava da linha antes da foto anterior. `app/ponto/tests/test_razao_sobra_fechamento.py:240`

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -1216,7 +1216,7 @@
                     avisar_dp = not pauta_dp_propria and colab.empresa_id in _exportadas
                     # O atomic da escrita conserva a trava mensal -> DiaPago e
                     # serializa a comparação, inclusive no recálculo manual.
-                    mensais = FechamentoMensal.objects.select_for_update()
+                    mensais = FechamentoMensal.objects
                     chave_mensal = dict(colaborador=colab, mes=mes, ano=ano)
                     if conferir_estoque is None:
                         fechamento, criado = mensais.get_or_create(**chave_mensal, defaults={'status': 'aberto'})
```

**Mensal, perde a c92.** Força a escrita após uma lavra idêntica. O teste vê o carimbo avançar tanto no mensal aberto quanto no aprovado. `app/ponto/tests/test_razao_sobra_fechamento.py:266`

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -1417,9 +1417,7 @@
                     # F3.4 L3: cadaver if-False removido — historia no git.
                 fechamento.projecao_lavrada = True
                 def persistir_mensal(fechamento, criado, previsto_valido, valores_anteriores):
-                    if (criado or fechamento.derivado_em is None
-                            or previsto_valido != (fechamento.previsto_em is not None)
-                            or _mudou_lavra_mensal(valores_anteriores, _valores_da_lavra_mensal(fechamento))):
+                    if True:
                         fechamento.derivado_em = timezone.now()
                         if fechamento.status == 'aberto':
                             fechamento.save()
```

## 17/12 11:07 · sessao e8ff32fa06af · O155 · leitura · origem=Code

RESUMO: achado | proximo: levar as divergencias a mesa e conferir a foto historica da 09 | onde: app/docs/BACKLOG.md:1601

**Os totais anunciados conferem.** O x_2 contou 1.906 mensais. Em 1.712 havia número dos dois lados para comparar o recálculo com a célula. Desses, 507 divergem. A troca isolada do contador mudou 26 respostas de Prontidão, zero conteúdos de TXT simulado e zero elegibilidades, em nove simulações empresa–competência. `x_2_medida.txt:3`, `x_3_sonda.py:103`, `x_3_sonda.py:130`, `x_3_sonda.py:140`

| Competência | Mensais | Recálculo × célula comparáveis | Divergentes | Dias de diferença absoluta | Prontidão muda |
|---|---:|---:|---:|---:|---:|
| 09 guardada e paga | 604 | 554 | 179 | 918 | 8 · `x_2_medida.txt:3` |
| 10 sem TXT vigente | 680 | 571 | 155 = 4 aberta + 151 paga | 1.265 | 10, no grupo pago · `x_2_medida.txt:3` |
| 11 aberta e sem TXT vigente | 622 | 587 | 173 | 1.195 | 8 · `x_2_medida.txt:3` |
| **Total** | **1.906** | **1.712** | **507** | **3.378** | **26** · `x_2_medida.txt:3` |

Os **522** são outra comparação, **gravado × célula atual**, em 1.772 mensais comparáveis. Já as linhas `dia:*` incluem mensais com célula mesmo quando o recálculo ficou sem resposta. Elas medem parcelas do dia e podem se compensar no mensal. O x_2 também deixa a autoria e a sequência histórica de cada divergência [nao verificado]. `x_2_medida.txt:3`, `x_3_sonda.py:114`, `x_3_sonda.py:124`, `x_3_sonda.py:136`

### 1. O que entra no contador

**A lei decide as seis parcelas.** Na mesma janela da empresa, cada célula existente com `trabalha=True` vale um dia. Hoje o escritor conta os rótulos `trabalho` e `ausencia` da grade, que primeiro aplica a borda e depois prefere o tipo da ata. Uma janela sem resposta continua `None`. `app/docs/PROMPTS.md:668`, `app/docs/BACKLOG.md:1601`, `app/docs/BACKLOG.md:2283`, `app/docs/LEIS.md:125`, `app/escala/services/leitor_celula.py:517`, `app/ponto/services/fechamento.py:1289`, `app/ponto/services/fechamento.py:1341`

| Parcela | Hoje → O155, por dia | Dias da parcela em 09 / 10 / 11 |
|---|---|---:|
| **(a)** Ausência aprovada sobre célula de folga ou indeterminada | **1 → 0.** Férias, afastamento e outras ausências podem receber o rótulo `ausencia`. A L-089 rege o efeito de abono ou desconto. A O155 rege a contagem. | 414 / 553 / 506 · `app/escala/utils.py:1328`, `app/docs/LEIS.md:123`, `app/docs/BACKLOG.md:1601`, `x_2_medida.txt:3` |
| **(b)** Falta sobre célula de trabalho | **0 → 1.** O dia segue previsto. A falta decidida e o desconto têm regra própria. | 147 / 120 / 138 · `app/docs/LEIS.md:89`, `app/docs/LEIS.md:122`, `app/docs/BACKLOG.md:1601`, `x_2_medida.txt:3` |
| **(c)** Célula `True` pós-demissão, classificada fora do vínculo | **0 → 1 enquanto o bit estiver gravado assim.** A correção do dado tem dono e porta próprios. | 340 / 1.064 / 707 · `app/escala/services/leitor_celula.py:45`, `app/docs/BACKLOG.md:1601`, `app/docs/PROMPTS.md:3551`, `x_2_medida.txt:3` |
| **(d)** Borda do vínculo, classe `fora_na_borda` | **0 → 1 se `True`.** O T4.2 classifica a borda antes da admissão ou no dia da demissão, conforme o fato lavrado. O x_2 agrega as duas pontas. | 23 / 31 / 56 · `app/escala/services/leitor_celula.py:60`, `app/docs/PROMPTS.md:3567`, `app/docs/BACKLOG.md:1601`, `x_2_medida.txt:3` |
| **(e)** Ata `trabalho` sobre célula `False` ou `None` | **1 → 0.** O `None` medido é o bit indeterminado de uma célula existente. | 87 / 81 / 74 · `app/escala/models.py:1825`, `app/escala/services/leitor_celula.py:522`, `app/docs/BACKLOG.md:1601`, `x_2_medida.txt:3` |
| **(f)** Ata `folga` sobre célula `True` | **0 → 1.** O confronto entre ata e escala pode ser apurado à parte. | 87 / 20 / 23 · `app/escala/services/leitor_celula.py:525`, `app/docs/LEIS.md:124`, `app/docs/BACKLOG.md:1601`, `x_2_medida.txt:3` |

### 2. Pós-demissão tem dono na origem

O `True` pós-demissão entra **na medição literal da divergência**. O tratamento é na origem. A O50 manda o desligamento encerrar os vínculos e tratar as futuras pela porta. A LU-13 ressalva exportada, editada e dia com batida. A LU-14 dá a direção de remoção com trilha e exige `!` próprio para o passivo. A porta de regeneração já tem um ramo que põe `trabalha=False` em célula gerada sem cobertura, sob suas guardas. Alterar escala ou vínculo exige `!` do Ronald. `app/docs/BACKLOG.md:1506`, `app/docs/CORTES.md:563`, `app/docs/CORTES.md:564`, `app/ponto/portas/celula.py:281`, `app/ponto/portas/celula.py:303`, `app/docs/LEIS.md:67`, `CLAUDE.md:189`

O aval da O66 já decide o encaminhamento. **Sem batida apurável pós-demissão**, o dia é inexigível e cabe cura na origem. **Com batida apurável pós-demissão**, cabe lista ao DP para revisar o cadastro, inclusive eventual readmissão. O T4.2 classifica pela existência de batida após a saída do colaborador, então `pos_demissao_dp` não prova batida em cada um dos dias da classe. O x_2 mede **1.876 dias em 106–147 mensais** na classe `cura` e **235 dias em 11–16 mensais** na classe `dp`. As faixas vêm da possível repetição entre carimbos. Quais células passam pelas guardas da porta e quais vínculos individuais precisam de correção ficam [nao verificado]. `app/docs/PROMPTS.md:3551`, `app/docs/BACKLOG.md:1592`, `app/escala/services/leitor_celula.py:45`, `x_2_medida.txt:3`

### 3. Quem lê e o que muda

- **Tela e Prontidão.** O leitor funcional direto é `folha.export.prontidao`. Com carimbo e minutos previstos positivos, cruzar zero em `dias_previstos` alterna entre percentual e `cego`, cujo motivo interno pode ser `sem_escala` ou `rescisao`. A lista do Fechamento, com empresa selecionada, renderiza percentual ou “sem vigência” e usa o resultado na faixa da linha. Os 26 são mudanças nesse retorno em memória. Direção, percentual, identidade e efeito efetivo na tela de cada mensal ficam [nao verificado]. `app/folha/export.py:1165`, `app/folha/export.py:1182`, `app/folha/export.py:1199`, `app/folha/export.py:1226`, `app/ponto/services/fechamento_lista.py:89`, `app/ponto/services/fechamento_lista.py:115`, `app/templates/ponto/_fech_linha.html:5`, `x_2_medida.txt:3`
- **RAZÃO.** Na RAZÃO-da-Sobra, `turnos_abertos` vem do juiz de períodos e sobras. No razão de pagamentos, `DiaPago` trata `dias_previstos` como contagem derivada, fora das rubricas. A troca isolada do inteiro deixa esses cálculos iguais. `app/docs/PROMPTS.md:3445`, `app/ponto/services/fechamento.py:1245`, `app/ponto/services/dia_pago.py:99`, `x_3_sonda.py:130`
- **TXT e dinheiro.** A montagem usa o veredito de exportação, eventos em horas e datas de falta. A troca do inteiro teve efeito zero nas simulações. O x_2 compara dois objetos recalculados, e o impacto contra o TXT entregue, o holerite ou o pago fora do sistema fica [nao verificado]. Corrigir células, vínculos ou atas é outro ato, cujo efeito financeiro também fica [nao verificado]. `app/folha/export.py:826`, `app/folha/export.py:843`, `app/docs/PROMPTS.md:2970`, `x_3_sonda.py:130`, `x_2_medida.txt:3`
- **Auditoria e DP.** O campo passa pela leitura genérica do mensal, entra no antes/depois e no hash da porta de retificação, e aparece no diagnóstico do piso. Assim, uma troca isolada pode alterar a foto do mensal e aparecer na Pauta DP. `app/ponto/services/fechamento.py:2097`, `app/ponto/services/fechamento.py:613`, `app/ponto/management/commands/aplicar_09_corte_b.py:76`, `app/ponto/portas/regen_exportada.py:56`, `app/ponto/portas/regen_exportada.py:77`, `app/ponto/management/commands/e6_piso_autopsia.py:124`

### 4. Guarda da 09 e decisão que sobra

**A cura pode ficar em 10 e 11 nesta rodada.** A 09 tem guarda de escrita e a leitura padrão devolve o gravado. Outubro pago sem TXT segue o corte GUARDA-10-B, com diferença entre devido e pago encaminhada ao DP. No recorte 10–11, a troca simulada alcança **328 mensais, 2.460 dias de diferença absoluta e 18 mudanças de Prontidão**. O selo O155 continua exigindo **zero para todo colaborador na mesma janela**. Um resultado limpo em 10–11 comprova esse recorte. Para dar verde geral, falta demonstrar a igualdade da 09 ou resolver seu passivo pela via autorizada. `app/docs/LEIS.md:161`, `app/docs/PROMPTS.md:2967`, `app/docs/PROMPTS.md:3714`, `app/ponto/services/fechamento.py:1084`, `app/ponto/services/fechamento.py:2104`, `app/docs/CORTES.md:359`, `app/docs/BACKLOG.md:1601`, `x_2_medida.txt:3`

A questão em aberto é **qual evidência permite aferir o selo da 09 guardada**. Há duas leituras possíveis para a mesa, com custos diferentes. `app/docs/BACKLOG.md:1601`, `app/docs/LEIS.md:161`, `x_2_medida.txt:3`

| Opção | Mensais e dias | Custo |
|---|---|---|
| Aferir o gravado contra a célula atual | **169 de 572 comparáveis, 892 dias absolutos**. Outros 32 dos 604 estão sem célula. | Comparação disponível agora. O resultado da 09 fica vermelho e reúne diferenças de critério e de época cuja atribuição individual está [nao verificado]. `x_2_medida.txt:3`, `app/ponto/services/fechamento.py:766` |
| Aferir mensal e célula da mesma foto histórica | Universo da 09 **604**. Cobertura recuperável, divergentes e dias nessa foto ficam [nao verificado]. | Localizar e provar a foto pareada. O TXT guardado prova o conteúdo entregue. Enquanto faltar a foto das células, o resultado histórico fica pendente. `app/folha/models.py:75`, `app/docs/LEIS.md:147`, `x_2_medida.txt:3` |

A O25/O155 fixa a janela, a fonte e o zero, mas deixa sem definição a foto histórica do selo. A L-020 rege a célula e sua reescrita com trilha, mas a recuperação integral da foto está [nao verificado]. A L-124 preserva o passado como foto, mas não identifica a fotografia pareada da 09. A L-113 e a guarda decidem escrita, TXT e aviso ao DP, mas não definem a referência histórica desse contador. `app/docs/CORTES.md:359`, `app/docs/BACKLOG.md:1601`, `app/docs/LEIS.md:71`, `app/docs/LEIS.md:147`, `app/docs/LEIS.md:160`, `app/docs/LEIS.md:161`

### 5. O que vai à mesa

**“Vai para a mesa antes de qualquer cura” exige apresentar a divergência antes do ato.** A regra de parada manda registrar **DECIDIDO PELA LEI** quando a lei escrita responde. Assim, a cura decidida da O155 é o contador no escritor existente. Entram no registro da mesa os 26 efeitos de Prontidão, a divergência da 09 e os conflitos de borda, ata e cadastro para apuração pelo dono. Alteração de escala, vínculo ou gravado guardado segue a exigência de `!`. A questão do selo histórico permanece aberta. As seis parcelas já têm resposta para a contagem. `app/docs/BACKLOG.md:1601`, `app/docs/BACKLOG.md:2283`, `app/docs/LEIS.md:59`, `app/docs/LEIS.md:124`, `app/ponto/services/fechamento.py:1330`, `CLAUDE.md:189`, `CLAUDE.md:193`

## 17/12 11:00 · sessao a948c3fb8a54 · WIZARD-FASE-ALCANCA-A-NAO-EXPORTADA · verificador · origem=Code

RESUMO: bloqueia 3 | fila 4 | proximo: alinhar o relógio do piso e provar o aviso de zero contra o Salvar | onde: app/colaboradores/views_fase.py:106

## BLOQUEIO

1. **O GET ainda pode oferecer Salvar para uma data que o POST recusa.** Às 22h de 14/10 em São Paulo, com o processo já em 15/10 e corte 15, o GET usa `timezone.localdate()` e calcula piso de **15/08**. O POST usa `datetime.date.today()` e calcula **15/09**. Para D = **14/09**, a tela promete vigência e manda o botão. A porta recusa antes de escrever. Com os dois calendários no mesmo dia civil, o piso coincide. O teste das 01h UTC exige que o GET ofereça Salvar. O teste que compara a mensagem avança apenas o GET para 04h UTC. É o bloqueio 1 da c3, ainda aberto, com efeito em L2 e L4. Fuso efetivo do processo em produção [nao verificado]. `app/colaboradores/views_fase.py:56`, `app/colaboradores/views_fase.py:106`, `app/colaboradores/services/vinculo.py:88`, `app/ponto/janelas.py:78`, `app/colaboradores/tests/test_fase_12x36_tela.py:341`, `app/colaboradores/tests/test_fase_12x36_tela.py:348`, `app/docs/LEIS-UI.md:23`, `app/docs/LEIS-UI.md:39`

2. **O mesmo tipo ainda pode dar zero na prévia e mudar plantão ao salvar.** Contraexemplo pela leitura do código, em competência aberta. O ativo começa em 10/10, trabalha nos pares e tem calendário próprio com folgas nos ímpares. O calendário padrão **do mesmo tipo** manda folgar em 14/10. Em 15/10, declare D = âncora = 12/10. A grade compara pares com pares e anuncia zero. Como 12/10 é uma nova vigência, a porta cria outro vínculo, copia o calendário padrão, materializa a folga de 14/10 e a regeneração grava esse dia como folga se a célula for gerada ou estiver ausente. As guardas da c5 suprimem os dois exemplos da c3, D anterior ao ativo e troca de tipo, mas deixam passar este. A comparação usa os mesmos dias da grade. O cenário projetado a partir de D ainda diverge do cenário que a porta grava. `app/escala/services/fase_na_tela.py:224`, `app/escala/services/propositor.py:218`, `app/colaboradores/services/vinculo.py:119`, `app/colaboradores/services/vinculo.py:169`, `app/colaboradores/services/vinculo.py:306`, `app/escala/folgas.py:210`, `app/escala/folgas.py:533`, `app/escala/models.py:1448`, `app/ponto/portas/celula.py:337`, `app/docs/LEIS-UI.md:12`

3. **O lote introduziu uma segunda decisão de feriado na prévia.** Ele repete o predicado de `feriado_vira_folga`, altera `trabalha_em_feriado` numa cópia do vínculo e aplica o filtro por fora. Hoje os resultados coincidem para o mesmo vínculo. Uma mudança no predicado do modelo pode alterar a leitura diária e a geração sem alterar o lote. A duplicação entrou no diff contra a base e fura L2 mesmo com os dois mutantes de feriado mortos. `app/escala/services/fase_na_tela.py:183`, `app/escala/models.py:1508`, `app/escala/models.py:1528`, `app/docs/LEIS-UI.md:23`, `x_9_red.txt:4`, `x_9_red.txt:6`

## FILA

1. **Exportada, edição manual e folga na parte proposta.** Nos três rádios, a grade usa a paridade proposta a partir de D. Já a gravação pode aceitar a vigência e preservar a célula por TXT vigente, holerite publicado ou edição manual. A porta usa o cálculo do vínculo para os dias regeneráveis, incluindo a foto de folgas, e devolve o bloqueio da regeneração depois do ato. Essa diferença da grade já existia na base. O novo aviso categórico de zero é o bloqueio 2 acima. O207 tem o caso de exportada com aviso posterior e célula preservada. `app/escala/services/fase_na_tela.py:215`, `app/escala/services/fase_na_tela.py:224`, `app/colaboradores/services/vinculo.py:344`, `app/folha/export.py:709`, `app/ponto/portas/celula.py:332`, `app/colaboradores/tests/test_o207_vinculo_inicio_declarado.py:330`
2. **Outras recusas e estado sem vínculo.** O GET antecipa o piso para o tipo proposto 12x36. O POST ainda verifica permissão, posto, desligamento e âncora. Sem ativo, a tela pode propor criação, deixa os dias anteriores a D sem plantão se não tiver o ativo para consultá-los e omite o zero. Isso também pode ocultar plantões de um vínculo já encerrado. Com tipo proposto sem ciclo de fase, o campo de início fica editável, o botão volta e o piso fica a cargo do POST. `app/colaboradores/views.py:425`, `app/colaboradores/views_fase.py:47`, `app/colaboradores/views_fase.py:105`, `app/escala/services/fase_na_tela.py:177`, `app/escala/services/fase_na_tela.py:229`, `app/colaboradores/services/vinculo.py:92`, `app/colaboradores/services/vinculo.py:109`, `app/colaboradores/services/vinculo.py:144`, `app/templates/colaboradores/partials/_fase_12x36.html:55`
3. **Alvo do POST no drawer.** O alvo OOB do botão existe no formulário compartilhado. O `hx-post` continua apontando para `#row-<cid>`, que a lista renderiza. Num drawer aberto em página sem essa linha, o HTMX sai com `htmx:targetError` antes do envio. O alvo já era esse na base. `app/templates/colaboradores/partials/painel_vinculo.html:136`, `app/templates/colaboradores/partials/vinculo_row.html:2`, `app/templates/core/_drawer_generico.html:26`, `app/core/tests/vendor/htmx-1.9.10.min.js:1`
4. **24x48.** Segue com `% 2` na projeção e `% 3` no vínculo. O novo resumo, o piso antecipado, o zero e a legenda ficam no 12x36. Quantidade de vínculos 24x48 ativos em produção [nao verificado]. `app/colaboradores/views_fase.py:98`, `app/escala/services/propositor.py:218`, `app/escala/models.py:1432`

## Contratos conferidos

- **Datas e escrita.** O painel semeia `data_inicio` e `data_ancora` com o gravado. O GET lê `data_inicio` para a marcação, calcula D por opção e devolve a âncora no campo oculto. O script do parcial coloca D no campo enviado. `julgar_vinculo` lê ambos e `executar_vinculo` grava D ao criar a vigência e a âncora explícita em `data_ancora_colaborador` ao criar ou atualizar. Pelo diff, o POST preservou o `<` estrito, a mensagem e a ordem. Lê template, D, âncora e modo, checa piso antes de posto e desligamento, decide a ação e valida a âncora. GET e POST leem o mesmo cálculo de piso em memória, com o corte da empresa. O POST continua a única porta de escrita deste painel. `app/templates/colaboradores/partials/painel_vinculo.html:155`, `app/templates/colaboradores/partials/_fase_12x36.html:19`, `app/templates/colaboradores/partials/_fase_12x36.html:54`, `app/colaboradores/views_fase.py:57`, `app/colaboradores/services/vinculo.py:53`, `app/colaboradores/services/vinculo.py:79`, `app/colaboradores/services/vinculo.py:299`, `app/colaboradores/services/vinculo.py:306`, `app/colaboradores/views.py:454`
- **Opções e avisos.** **Mudança** envia a vigência derivada das batidas, limitada a hoje, com a âncora marcada. **Vínculo** envia o início da vigência que cobre o plantão contraditório, com a mesma âncora. **Declarada** envia a data digitada nos dois campos. Início da vigência e início do turno continuam conceitos distintos. A recusa selecionada preserva D, omite Salvar e deixa grade e furos hipotéticos visíveis. `calendario_de_fase` produz `dias_que_mudam` pela diferença simétrica, somente para o mesmo tipo ativo com D a partir do seu início. A view dá prioridade ao aviso de mês inteiro antes de D e usa o zero da opção selecionada. O valor positivo fica interno. Mesmo com a recusa exibida, o cálculo do aviso continua. `app/colaboradores/views_fase.py:69`, `app/colaboradores/views_fase.py:83`, `app/colaboradores/views_fase.py:102`, `app/colaboradores/views_fase.py:115`, `app/escala/services/fase_na_tela.py:225`, `app/templates/colaboradores/partials/_fase_12x36.html:33`, `app/templates/colaboradores/partials/_salvar_vinculo.html:3`
- **Lote contra dia a dia.** Para o **mesmo vínculo**, a margem cobre a referência de folga. Com folga no próprio mês, há uma candidata a até 30 dias e a regra escolhe a mais próxima, com desempate pela mais antiga. Em 01/10, com folgas em 30/09 e 03/10, ambos dão plantão. Vale também na borda seguinte e nos saltos janeiro–março. A 31 dias, a vizinha já fica atrás de alguma candidata do próprio mês. Sem folga no próprio mês, só as vizinhas ficam fora da decisão e vale a âncora, se houver. Num 5x2 elegível, feriado sem célula e `trabalha_em_feriado=False` vira folga. Com `True`, vale o ciclo. Célula gravada `True` ou `False` prevalece em ambos. Em 12x36, feriado por si só não inverte o ciclo. O contraexemplo é **trocar o vínculo consultado**. Com o anterior de 01 a 09/10 nos ímpares e o ativo desde 10/10 nos pares, o dono de 03/10 dá plantão. O lote do ativo dá folga. A grade e a janela de furos ainda consultam o ativo para esse passado. `app/escala/alimentacao.py:281`, `app/escala/models.py:1226`, `app/escala/models.py:1419`, `app/escala/models.py:1490`, `app/escala/models.py:1528`, `app/escala/services/fase_na_tela.py:179`, `app/escala/services/fase_na_tela.py:216`, `app/colaboradores/tests/test_fase_12x36_tela.py:438`
- **Consultas.** A margem da c5 acrescenta **0 consultas** sobre a c3. Amplia a faixa da mesma consulta de `FolgaDia`, arredondada para meses inteiros. Por GET da fase 12x36, o lote faz uma leitura de células do mês e uma de folgas, mais uma de feriados quando o vínculo atual se enquadra. As três opções compartilham o lote. Sem ativo, são zero consultas desse lote. A janela de furos continua com as leituras diárias anteriores. Latência para L5 [nao verificado]. `app/escala/alimentacao.py:75`, `app/escala/alimentacao.py:94`, `app/escala/services/fase_na_tela.py:177`, `app/escala/services/fase_na_tela.py:216`, `app/colaboradores/views_fase.py:99`, `app/core/feriados.py:81`
- **Botão, Enter e dependências.** Lista, drawer, Retrato, Retenção e Tarefa do Dia chegam ao mesmo painel. A casca web do app inclui o mesmo drawer. Por painel montado, o HTML inicial traz um Salvar de escala, a recusa devolve o alvo OOB vazio e a volta aceita ou sem fase devolve um botão com o mesmo `onclick` de trilha. Com a recusa instalada, a estrutura do form tem zero submits e múltiplos campos que bloqueiam a submissão implícita por Enter. Se um POST com D abaixo do piso chega à porta, ela recusa, inclusive sem `modo`, que cai em `direto`. O207 simula o POST a partir dos campos do HTML e verifica a ausência de escrita. Enter e swap no navegador [nao verificado]. O teste antigo de um botão continua aplicável e o de “Rejulga todos os dias” passou a selecionar uma opção aceita. O editor de tipo usa a mesma grade sem receber a legenda. O endpoint de escala do app nativo segue caminho próprio. Interface nativa [nao verificado]. L7 mantém os novos estados no contexto e a legenda no componente compartilhado. L8 mantém a confirmação inline. `app/templates/colaboradores/vincular.html:145`, `app/templates/core/_drawer_generico.html:26`, `app/templates/base.html:399`, `app/templates/base_app.html:154`, `app/folha/retrato_folha.py:1003`, `app/folha/portas_retencao.py:38`, `app/chamados/services/tarefa_do_dia.py:941`, `app/templates/colaboradores/partials/painel_vinculo.html:142`, `app/templates/colaboradores/partials/painel_vinculo.html:167`, `app/templates/colaboradores/partials/_salvar_vinculo.html:1`, `app/colaboradores/services/vinculo.py:86`, `app/colaboradores/tests/test_o207_vinculo_inicio_declarado.py:236`, `app/colaboradores/tests/test_fase_12x36_tela.py:142`, `app/colaboradores/tests/test_fase_12x36_tela.py:222`, `app/templates/colaboradores/partials/_fase_ciclo.html:4`, `app/api/views.py:888`, `app/docs/LEIS-UI.md:77`, `app/docs/LEIS-UI.md:87`

## Selos e saldo da c3

- **Onde o anexo mostra mordida.** `m01` pega a igualdade do piso. `n1` e `n2` pegam a assinatura e a recusa de `None`. `n3` e `n4` amarram o relógio local do GET e, com isso, selam o comportamento divergente do POST. `m11` e `m12` pegam a precedência célula–feriado. `p1`–`p4` pegam o corte da margem nas duas pontas. `p5` e `p6` pegam a retirada de cada guarda de zero. `p7` pega a supressão indiscriminada do zero. O anexo registra 109 testes verdes na candidata. Os rastros truncados deixam a causa exata dos `ERROR` [nao verificado]. `x_9_red.txt:1`, `x_9_red.txt:2`, `x_9_red.txt:4`, `x_9_red.txt:8`, `x_9_red.txt:12`, `x_9_red.txt:16`, `x_9_red.txt:26`, `x_9_red.txt:30` [nao verificado]
- **O que falta provar.** Os testes de D e âncora por rádio, conjuntos com totais de furos iguais, mês anterior, legenda e retorno do botão verificam as saídas correspondentes. Vermelho individual sem a cura para cada asserção [nao verificado]. Os falsos devolvem o mesmo ativo para filtros diferentes, separam a célula do lote da leitura diária e fixam o feriado sem conferir município ou intervalo. O teste de vínculo anterior prova a escolha do dono isoladamente e depois testa apenas o HTML. A igualdade no piso termina em `no_op`. Faltaram o GET e o POST **no mesmo instante**, o zero com **mesmo tipo e calendário padrão diferente**, a foto só no mês vizinho, a célula `False` no feriado, uma mudança no juiz de feriado que tenha de chegar ao lote e o swap com submit real nos carregadores. O smoke antigo das cascas testa a caixa de folgas. `app/colaboradores/tests/test_fase_12x36_tela.py:289`, `app/colaboradores/tests/test_fase_12x36_tela.py:348`, `app/colaboradores/tests/test_fase_12x36_tela.py:370`, `app/colaboradores/tests/test_fase_12x36_tela.py:438`, `app/colaboradores/tests/test_fase_12x36_tela.py:468`, `app/colaboradores/tests/test_fase_12x36_tela.py:491`, `app/colaboradores/tests/test_fase_12x36_tela.py:508`, `app/colaboradores/tests/test_fase_12x36_tela.py:523`, `app/colaboradores/tests/test_ui_vinculo_mostra_calendario.py:363`
- **Saldo.** Dos quatro bloqueios da c3, o relógio segue aberto, a borda do lote foi corrigida, o zero foi corrigido para os dois casos demonstrados e segue aberto para o mesmo tipo com outra foto de folgas, e o relógio solto dos testes foi tratado com congelamento nas classes. O selo geral ainda aceita o arquivo inteiro pela presença textual de `freeze_time`. As quatro filas da c3 permanecem. A classe adicional de bloqueio encontrada no diff é a decisão duplicada de feriado. A extração do piso preserva o escritor, e os campos do POST conservam seus papéis. `app/colaboradores/views_fase.py:106`, `app/escala/services/fase_na_tela.py:180`, `app/escala/services/fase_na_tela.py:184`, `app/escala/services/fase_na_tela.py:230`, `app/colaboradores/tests/test_fase_12x36_tela.py:33`, `app/colaboradores/tests/test_fase_12x36_tela.py:156`, `app/colaboradores/tests/test_fase_12x36_tela.py:176`, `app/core/tests/test_selo_teste_sem_relogio.py:28`, `app/colaboradores/views.py:454`

A leitura foi estática, em série e sem alterações. A cópia não oferece metadados Git para confirmar o hash, e a suíte e o navegador nesta cópia ficam [nao verificado]. O dado fornecido relata 360 pessoas em 12x36, 83 candidatas anteriores à janela corrente e 63 abaixo do piso. Entre as 20 restantes, quem passa pela porta, muda célula regenerável ou afeta valores fica [nao verificado]. `x_1_medidas.txt:3` [nao verificado]

## 17/12 11:00 · sessao 8ed5c7f946f1 · BO-[nome]-DESTRAVA · construtor · origem=Code

RESUMO: achado | proximo: Code certificar o RED e encaminhar ao opus | onde: app/folha/tests/test_retrato_porta_pelo_motivo.py:136

**Sem banco, 34/34 passaram na cópia.** Foram 4 casos do botão do dia, 24 do fio único e 6 do BO-[nome]. Na base `37c5c68facaa50986b8161f748d97e9be25eeaa2`, a mesma rodada teve 26 aprovações e 8 erros na chamada à carga. [app/folha/tests/test_os6_botao_do_dia.py:126] [app/folha/tests/test_os6_fio_unico_sem_banco.py:202] [app/folha/tests/test_bo_deise_destrava.py:185] [app/folha/fora_da_folha.py:203]

| Caso | Dublê completado | Arquivo:linha |
|---|---|---|
| JA-995, validar fora da fila | Carga do cadastro com folga definida | [app/folha/tests/test_os6_botao_do_dia.py:126] |
| JA-941, validar a pergunta escolhida pelo C19 | Mesma carga | [app/folha/tests/test_os6_botao_do_dia.py:130] |
| JA-1039, validar no cartão que lista a pergunta | Mesma carga | [app/folha/tests/test_os6_botao_do_dia.py:136] |
| SP-876, decidir no chamado do turno | Mesma carga | [app/folha/tests/test_os6_botao_do_dia.py:140] |
| Retenção em lista | Mesma carga e asserção de ausência de `folga_do_mes` | [app/folha/tests/test_os6_fio_unico_sem_banco.py:240] |
| Retrato, Plano de Folgas | Mesma carga | [app/folha/tests/test_os6_fio_unico_sem_banco.py:466] |
| Retrato, Decidir no fio | Mesma carga | [app/folha/tests/test_os6_fio_unico_sem_banco.py:468] |
| Retrato, Validar no fio | Mesma carga | [app/folha/tests/test_os6_fio_unico_sem_banco.py:470] |

O dublê compartilhado fornece `_carga_do_cadastro(por_jan, col)` com o par de mapas e o leitor por dia da função real. [app/folha/tests/test_os6_botao_do_dia.py:19] [app/escala/services/cadastro_realidade.py:186]

**Mutante em memória.** Troquei `if dono_folga is not None` por `if True` na gravação. A execução produziu uma falha e zero erros. A nova asserção encontrou `folga_do_mes` numa publicação com folga definida. [app/folha/fora_da_folha.py:285] [app/folha/tests/test_os6_fio_unico_sem_banco.py:245]

**Achado fora do recorte.** Em `test_retrato_porta_pelo_motivo.py`, sete métodos, somando nove cenários, chegaram à leitura ORM da mesma carga. Interceptei a leitura antes de qualquer consulta. O arquivo ficou fora do diff. Execução integral desses casos no Django [nao verificado]. [app/folha/tests/test_retrato_porta_pelo_motivo.py:136] [app/escala/alimentacao.py:75]

- Col97 sem vínculo e na gaveta. [app/folha/tests/test_retrato_porta_pelo_motivo.py:232] [app/folha/tests/test_retrato_porta_pelo_motivo.py:307]
- Col476 no editor, no Plano de outubro, no fragmento e na gaveta. [app/folha/tests/test_retrato_porta_pelo_motivo.py:238] [app/folha/tests/test_retrato_porta_pelo_motivo.py:245] [app/folha/tests/test_retrato_porta_pelo_motivo.py:260] [app/folha/tests/test_retrato_porta_pelo_motivo.py:310]
- Parcial identificada pela carga da tarefa. [app/folha/tests/test_retrato_porta_pelo_motivo.py:511]

_3731 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
