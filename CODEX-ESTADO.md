# CODEX-ESTADO

> Ultima resposta processada: **23/12/2026 04:41** · publicado em **23/12/2026 04:42** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 23/12 04:41 · sessao b285984cbbfd · ABSOLVIDA-PELA-FOLGA · leitura · origem=Code

RESUMO: achado | bloqueia 0 | fila 1 | proximo: lista | onde: app/chamados/services/disputa_emissao.py:1333

## 1. Nascimentos depois da f21

**Zero perguntas comprovadamente nascidas com dia errado. Quatro candidatas, de três colaboradores, todas na competência 12/2026.** As quatro têm célula de trabalho no dia gravado, permitindo uma cobrança nominal legítima pela regra da seção 6 de `x_1_leitura9.md`. `x_4_nascidas.txt:8,10-12`, `app/chamados/services/disputa_emissao.py:954-987`

| Competência | Erros comprovados | Perguntas candidatas | Colaboradores candidatos |
|---|---:|---:|---:|
| 07/2026 | 0 | 0 | 0 |
| 08/2026 | 0 | 0 | 0 |
| 09/2026 | 0 | 0 | 0 |
| 10/2026 | 0 | 0 | 0 |
| 11/2026 | 0 | 0 | 0 |
| 12/2026 | 0 | 4 | 3 |

Fonte: `x_4_nascidas.txt:2-42`.

A sonda identifica um turno anterior pela coincidência da saída prevista com o dia gravado. Essa coincidência admite outra cobrança legítima. A quantidade real de nascimentos defeituosos permanece [nao verificado]. `app/chamados/management/commands/migrar_data_evento_dia_do_turno.py:109-127`

### Lista das quatro candidatas

| Pergunta | Colaborador | Dia gravado | Dia do turno candidato | Destino no nascimento | Produtor |
|---|---|---|---|---:|---|
| 73899 | col451 | 18/12¹ | 17/12¹ | 46110 | Fábrica ou repasse pela ata [nao verificado] |
| 75256 | col451 | [nao verificado] | Dia gravado − 1 | 46594 | [nao verificado] |
| 75259 | col673 | [nao verificado] | Dia gravado − 1 | 46593 | [nao verificado] |
| 75093 | col369 | [nao verificado] | Dia gravado − 1 | 46554 | [nao verificado] |

Fonte: `x_4_nascidas.txt:8,10-12`. ¹ Datas da leitura anterior, `x_1_leitura9.md`, seção 1, linha 73899. A confirmação dessas datas no nascimento permanece [nao verificado].

A nova sonda imprime a diferença entre os dias, mas omite seus valores absolutos e a origem usada para identificar o turno. `x_2_sonda.py.txt:86-108,176-202`

A pergunta 74709 apresenta diferença zero e turno fechado. Nenhuma das quatro candidatas recebeu o carimbo de absolvição pela célula. `x_4_nascidas.txt:8-12`

## 2. R1 e R3 na árvore atual

**R1 — vermelho pela porta real [nao verificado].**

A fábrica chamada pelo julgamento já retorna sem emitir quando a célula é de folga. Além disso, as entradas pendentes passam individualmente pelo juiz do dia da batida. `app/ponto/services/cartorio.py:1187-1189`, `app/chamados/services/fabrica_da_celula.py:110-113`, `app/chamados/services/disputa_emissao.py:280-303`

Subsiste uma abertura na emissão genérica caso o produtor entregue diretamente 11/12 como dia do fato. A porta aceita a chave MARCO e vincula a célula correspondente. Sua reprodução pelo produtor real de R1 permanece [nao verificado]. `app/chamados/services/disputa_emissao.py:392-398,451-479`, `app/chamados/models.py:3534-3555`

**R3 — vermelho condicional pela porta real.**

O caminho que conserva o risco é:

`criar_disputa_a_partir_de_chamados_orfaos` → `_por_ata` → `_complementar_marcos_faltantes` → `_criar_pergunta_se_couber` → `PerguntaDisputa.abrir`. `app/chamados/services/disputa_emissao.py:1317-1342,978-987,938-948`

Nesse caminho, 18/12 vem da ata. A pergunta nominal de 18/12 é legítima. Se a cobrança efetivamente representar a saída da entrada de 17/12, a chave continua capaz de atravessar a porta como 18/12. O ramo que identifica a batida já consulta T1. `app/chamados/services/disputa_emissao.py:1333-1340,1363-1378`, `app/chamados/services/fio.py:2245-2255`

A execução de R1 e R3, incluindo FK, destino, idempotência e decisão do C6, permanece [nao verificado].

## 3. ENTRADA-DE-OBRA

1. **Já faz?** Parcialmente. A emissão com episódio identificado consulta T1. A emissão por data declarada ainda admite erro de origem. `app/chamados/services/disputa_emissao.py:1363,1394-1409`

2. **Quanto afeta?** Dezembro tem três colaboradores candidatos, abaixo do limite de dez. Os quatro casos pertencem a competência ainda não entregue. Minutos e dinheiro errado já exportado permanecem [nao verificado]. `x_4_nascidas.txt:8,10-12`, `CLAUDE.md:263-269`

3. **Cabe em saída existente?** Sim, lista ao DP para conferir a identidade das quatro cobranças. Confirmado o erro, existe a porta `rechavear_data_evento`, sujeita às guardas de identidade, célula e resolvedora. `CLAUDE.md:270-272`, `app/chamados/services/fio.py:1398-1415,1452-1463`

4. **Depende de juiz em obra viva?** A lista é independente. A causa H trata da supressão de cobrança de turno fechado na virada. Os quatro candidatos têm turno aberto. Existe sobreposição de arquivo registrada entre as obras. `app/chamados/services/disputa_emissao.py:786-814,858-882`, `x_4_nascidas.txt:8,10-12`, `app/docs/RELATO.md:1275`

## 4. Decisão

**Lista ao DP**, com as quatro perguntas da tabela, para conferência do turno efetivamente cobrado. A evidência disponível fica abaixo do limiar da ENTRADA-DE-OBRA e não comprova nova absolvição pela folga. `CLAUDE.md:268-272`, `x_4_nascidas.txt:8,10-12`

Leitura concluída em modo somente leitura.

## 23/12 04:37 · sessao b0cbb84ab0a2 · ESMERIL-DA-FABRICA · verificador · origem=Code

RESUMO: bloqueia 7 | fila 5 | proximo: corrigir cobertura, prazo, canal de aviso, ordem de trava e selo | onde: bin/registro_job.py:733

## 6. MEDIDA

As contagens fecham somente sobre os registros legíveis selecionados pela janela:

`verde + CODIGO + AMBIENTE + SUPERADO + SEM CAUSA + sem_final` [nao verificado]

DONO MORTO integra `sem_final` e também DESCOBERTO. Os ilegíveis são contados antes do filtro temporal. Os rastros de uma mesma tentativa podem aparecer várias vezes em DESCOBERTO. Portanto, a soma geral não representa um universo de tentativas distintas. `bin/registro_job.py:795-838`

**B1 — BLOQUEIA — Registro dividido entre raízes.** Na chamada direta da volta com motivo `pouso OBRA`, a volta abre o registro na árvore instalada e executa a suite da candidata. Exporta ID e obra, mas omite `REGISTRO_JOB_RAIZ`. Sem essa variável previamente definida, a suite filha registra na candidata. A medida da árvore instalada perde essa tentativa. `bin/volta_intermediaria.sh:43-45,112-116`, `bin/registro_job.py:68-71,737`

**B2 — BLOQUEIA — Evidência de saída classificada incorretamente.** Uma volta executada numa cópia, com saída absoluta dentro dos próprios `logs/OBRA/` e sem `REGISTRO_JOB_RAIZ`, produz seu `.log` normalmente. O fechamento guarda a referência fixa `bin/volta_intermediaria.sh#decisao`. A medida considera aquela saída descoberta, embora a volta esteja registrada. `bin/volta_intermediaria.sh:143-162`, `bin/registro_job.py:758-762`

**B3 — BLOQUEIA — Perda com rastro independente ignorado.** O cron chama `sombra.sh --refazer`. Se a abertura do registro falhar por contenção da trava local, a operação prossegue e `trancar_sombra` escreve `logs/sombra_espera.jsonl`. A medida ignora essa trilha, apesar de existir um produtor real de tentativas descobertas. `app/config/crons.py:385-386`, `bin/sombra.sh:589-606`, `bin/sombra_trava.sh:26-32`, `bin/registro_job.py:733-793`

**B4 — BLOQUEIA — Medida sem resultado sob crescimento do acervo.** Recuperação, leitura integral dos JSONs, varredura dos logs e cruzamento das trilhas compartilham 1,8 segundo. Ao vencer, a CLI devolve 1 sem publicar medida parcial. O cron da ACORDA gera continuamente registros para esse acervo. R10 desativa precisamente o prazo na prova com 200 tentativas. O volume em que a medida deixa de caber no prazo está [nao verificado]. `bin/registro_job.py:47-65,367-385,795-838,931-935`, `app/config/crons.py:346`, `bin/tests/test_registro_job.sh:338-352`

| Recibo dentro da janela | Classificação |
|---|---|
| Sem `job=` ou vazio | DESCOBERTO |
| ID aberto, ilegível, inexistente ou com evidência de outro caminho | INDETERMINADO |
| ID terminado com evidência do mesmo caminho | Coberto |

`bin/registro_job.py:744-755`

**F1 — FILA — Recibo reescrito com conteúdo divergente.** Um recibo que conserve o ID e o caminho, mas troque `rc=0` por `rc=1`, continua coberto. Também falta conferir o tipo da tentativa associada. R16 prova a reescrita idêntica e o ID de outro caminho. Produtor real dessa reescrita divergente [nao verificado]. `bin/registro_job.py:750-755`, `bin/tests/test_registro_job.sh:616-648`

Os anexos fornecidos não apresentam os recibos reais de hoje necessários para classificá-los individualmente. Quantidades efetivas e incidência dos contraexemplos em produção [nao verificado].

## 7. SEGREDO

**B5 — BLOQUEIA — Diagnóstico anterior à sanitização.** A CLI executa `parse_args()` fora do tratamento que reduz os erros à classe da exceção. Contraexemplo pela entrada de produção `executa`, com `--paralelo=TOKEN-PRIVADO`: o argumento inválido chega ao diagnóstico do parser. As portas também encaminham diretamente ao descritor de aviso o diagnóstico do interpretador quando o módulo está ausente. R18 exige somente que esse aviso tenha conteúdo. `bin/registro_job.py:41-43,851-854,892-893`, `bin/suite_impacto_host.sh:18-24`, `bin/tests/test_registro_job.sh:720-731`

**F2 — FILA — Campos de metadados permissivos.** A árvore pedida entra como caminho relativo, inclusive com componentes livres. O titular adiado guarda o caminho absoluto da trava e o caminho temporário. Esses metadados chegam ao JSON ou fato local por portas reais. A presença efetiva de nome pessoal ou segredo nesses campos está [nao verificado]. `bin/volta_intermediaria.sh:36-44`, `bin/registro_job.py:233-270,450-482`

O comando opaco, no caminho normal de `executa`, vira rótulo fechado e contagem de argumentos. `bin/registro_job.py:610-619`

## 8. CUSTO

| Operação | Acréscimo estrutural |
|---|---|
| Job comum | 2 arquivos persistentes, 3 publicações, 6 `fsync` |
| Titular da sombra | Publicações duráveis e fatos temporários de abertura e fechamento |
| Filho adiado | 2 fatos locais, mais publicação durável na recolha |
| Suite VM | Até 2 arquivos temporários adicionais | [nao verificado]

`bin/registro_job.py:88-100,184-199,273-310,336-342,450-504,559-587`, `bin/colher_rc.py:66-83`, `bin/suite.sh:977-979,1018-1020`

A ACORDA está configurada para uma passagem por minuto. Isso representa até **1.440 jobs e 2.880 arquivos persistentes por dia**, pela ACORDA sozinha. `app/config/crons.py:346-347`

**F3 — FILA — Retenção.** O coletor remove os fatos locais publicados. Os JSONs duráveis e suas travas permanecem. A retenção examinada seleciona arquivos `.log`, deixando esses dois tipos fora. Retenção externa, bytes por dia e tempo efetivo adicional [nao verificado]. `bin/registro_job.py:583-587`, `bin/retencao_disco.py:385-405`

## 9. PÉTREA

O diff apresentado não toca diretamente nenhum dos 12 itens fechados. O selo novo também não contém os nomes pelos quais o juiz reconhece esses itens. `bin/codex_pergunta.sh:345-358`, `bin/tests/test_registro_job.sh:1`

Os três selos restaurados mantêm as seguintes provas na cópia:

| Selo | Prova preservada pela leitura |
|---|---|
| `test_suite_impacto_host_mundo.sh` | Entrega da montagem, RC e SHA da porta candidata. `bin/tests/test_suite_impacto_host_mundo.sh:135-162,651-675` |
| `test_suite_impacto.py` | Seleção da volta e propagação do RC da bateria. `bin/tests/test_suite_impacto.py:668-714` |
| `test_volta_intermediaria_rc.sh` | Precedência do veredito, tradução dos RCs e mutantes do Ruff. `bin/tests/test_volta_intermediaria_rc.sh:115-175` |

Igualdade byte a byte com a main e execução dos três selos nesta recomposição [nao verificado]. A cópia não disponibiliza o histórico Git para comparação independente.

## 10. SELO

O anexo x_5 informa controle verde e mutantes derrubados nas linhagens anteriores. A execução desses resultados no hash desta leitura está [nao verificado]. [nao verificado]

| Caso | Mordida conferida pela leitura |
|---|---|
| R1 | RC bruto e devolvido, inclusive 124 e morte por sinal. `bin/tests/test_registro_job.sh:61` |
| R2 | Exclusividade do ID entre concorrentes. `bin/tests/test_registro_job.sh:76` |
| R3 | Declaração imutável e fechamento divergente. `bin/tests/test_registro_job.sh:86` |
| R4 | Pasta indisponível e flock ocupado. `bin/tests/test_registro_job.sh:108` |
| R5 | Morte comprovada, executor vivo e recuperação pela medida. `bin/tests/test_registro_job.sh:125` |
| R6 | Vínculo parental e ausência de nova tentativa na subporta. `bin/tests/test_registro_job.sh:171` |
| R7 | Ordem, argv, tradução de RC e portas com dublês. `bin/tests/test_registro_job.sh:211` |
| R8 | Segredo sintético no executável e argumento. `bin/tests/test_registro_job.sh:309` |
| R9 | Tripwire textual, insuficiente como prova de escritor único. F4 abaixo. `bin/tests/test_registro_job.sh:326` |
| R10 | Denominador e cobertura. Prazo retirado na prova de volume, B4. `bin/tests/test_registro_job.sh:338` |
| R11 | TERM anterior à decisão. `bin/tests/test_registro_job.sh:444` |
| R12 | Decisão explícita nas saídas verdes. `bin/tests/test_registro_job.sh:456` |
| R13 | Bruto separado do RC final e segunda suite entrando antes da publicação. `bin/tests/test_registro_job.sh:509` |
| R14 | ACORDA com escritor indisponível, com passagem substituída por dublê. `bin/tests/test_registro_job.sh:556` |
| R15 | Ausência de escrita após prazo simulado. `bin/tests/test_registro_job.sh:601` |
| R16 | ID correto, aberto, ilegível, ausente e relance com falha. `bin/tests/test_registro_job.sh:616` |
| R17 | Obra, árvore e cadeia de IDs. A fixture fornece explicitamente a raiz, deixando escapar B1. `bin/tests/test_registro_job.sh:671,694-705` |
| R18 | Igualdade da decisão com escritor ausente e canal separado. `bin/tests/test_registro_job.sh:709` |
| R19 | Exec recusado versus retorno legítimo e causa sem decisão. `bin/tests/test_registro_job.sh:734` |
| R20 | Bruto anterior à tradução e ausência de nascimento. `bin/tests/test_registro_job.sh:768` |
| R21 | Identidades, quantidade de filhos e publicação da sombra. Falta a disputa descrita em B7. `bin/tests/test_registro_job.sh:780` |
| R22 | Descendente com posse retida ou devolvida. Possui corrida, B6. `bin/tests/test_registro_job.sh:845` |
| R23 | Repasse de TERM, INT e HUP mediante marcadores observados. `bin/tests/test_registro_job.sh:897` |
| R24 | Reinício do bruto entre pedidos e conservação dos IDs. `bin/tests/test_registro_job.sh:940` |
| C1 | Abertura tardia após remoção da pasta. `bin/tests/test_registro_job.sh:967` |
| C2 | Filho morto sem fato final. `bin/tests/test_registro_job.sh:1012` |
| C3 | Titular inexistente, pasta alheia e symlink. `bin/tests/test_registro_job.sh:1049` |
| C4 | Variante com três argumentos da volta. `bin/tests/test_registro_job.sh:1082` |
| C5 | Contenção observada dos dois lados e vencimento do prazo. Ainda compartilha a trava global de `/tmp`. `bin/tests/test_registro_job.sh:1093-1209` |
| C6 | Vida incerta preservada. `bin/tests/test_registro_job.sh:1211` |
| C7 | Modo inseguro e UID divergente. `bin/tests/test_registro_job.sh:1242` |

**B6 — BLOQUEIA — R22 pode reprovar código correto.** Na variante `retendo=False`, o filho abre `filho.rc` para escrita depois de já soltar o FD 8. O teste pode observar a existência do arquivo entre a abertura e o `echo`, passar pela condição de espera e encontrar conteúdo vazio na asserção seguinte. C1 utiliza também a condição de conteúdo não vazio. O vermelho desse selo derruba a bateria de host. `bin/tests/test_registro_job.sh:862-884,996-997`, `bin/suite_impacto_host.sh:80-94`

## 12. CLASSES

**B7 — BLOQUEIA — Ordem de trava operacional ainda vulnerável.** `_trava_local` é o flock do próprio `/tmp`. O novo titular conserva essa trava durante reserva e publicação durável. Enquanto isso, outro titular pode estar com a sombra presa e chamar `--conferir`, que precisa da mesma trava local.

Contraexemplo concreto: uma foto já detém a sombra. Outra chamada inicia a reserva de um titular e segura `_trava_local` durante a escrita durável. O `--conferir` da primeira foto espera pela escrita da segunda, prolongando a posse operacional e podendo consumir o prazo de uma terceira chamada. `bin/registro_job.py:428-435,462-482`, `bin/simular_folha.sh:125-128`, `bin/sombra_trava.sh:17-34`

R21 intercepta a aquisição de `_trava` e verifica a posse naquele instante. Seu comentário promete cobrar qualquer publicação durante a posse, mas a prova não cobre essa contenção entre titulares. `bin/tests/test_registro_job.sh:783-787`

C5 também utiliza o inode global de `/tmp`. Duas execuções literais concorrentes podem disputar a trava que C5c deliberadamente conserva até o prazo vencer. A bateria isolada monta seu próprio `/tmp`, mas a entrada avulsa continua sujeita à disputa. `bin/tests/test_registro_job.sh:1197-1209`, `bin/suite_impacto_host.sh:261-263`

**F4 — FILA — Tripwire de segundo escritor insuficiente.** R9 procura a palavra `registro_jobs`. Seu mutante acrescenta um comentário. Um segundo escritor que obtivesse o caminho por `registro_job.pasta()` escaparia dessa busca. Segundo escritor de produção identificado [nao verificado]. `bin/tests/test_registro_job.sh:326-336`, `bin/registro_job.py:74-75`

**F5 — FILA — Derivação paralela.** Sim, o protocolo shell está repetido integralmente nos três scripts. Uma futura correção do fechamento, da pasta adiada ou do descritor 8 precisaria ser replicada. Divergência atual entre essas três implementações [nao verificado]. `bin/sombra.sh:571-625`, `bin/simular_folha.sh:61-115`, `bin/diff_janela_he_total.sh:18-72`

O escritor durável permanece centralizado no módulo, que reutiliza a publicação de `colher_rc`. Os demais juízos de cobertura apresentam B1–B4. `bin/registro_job.py:184-199,227-230,733-838`

Há leitores efetivos no código, `recupera` e `medida`. O primeiro efeito real, a cobertura efetiva em produção e o cumprimento do percentual esperado estão [nao verificado]. `bin/registro_job.py:367,795`

## 23/12 04:37 · sessao 2cf77d209859 · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

RESUMO: achado | proximo: sessão rodar RED, mutantes, suíte e DIFF 10/11/12 | onde: app/ponto/tests/test_dia_causa_c.py:140

### Cura

- Crédito parcial e DiaPago passam a consumir o mapa publicado pelo motor. `app/ponto/services/credito_parcial.py:72`, `app/ponto/services/dia_pago.py:113`.
- A recusa `sem_dia_da_jornada` preserva o mensal válido e a lavra anterior, utilizando o savepoint existente. A falha técnica mantém o rollback. `app/ponto/services/fechamento.py:1508`, `app/ponto/services/dia_pago.py:380`.
- A sinalização de recusa alcança o evento e a REGEN, preservando a lavra anterior inclusive na passagem pelo retrato. `app/ponto/services/fechamento.py:2370`, `app/ponto/portas/regen_exportada.py:298`.
- Ambas as testemunhas declaram cobertura incompleta. O contador de divergências efetivamente medidas continua sendo cobrado. `app/folha/porta_export.py:108`, `app/folha/porta_export.py:596`, `app/folha/porta_export.py:728`.

**LEI-AKITA** — juízes novos=0, padrão=Single Source of Truth. `app/ponto/services/dia_pago.py:113`.

**Except/fallback novos no diff: 0, esperado no máximo 1.** Reutilizado o bloco de tratamento existente em `app/ponto/services/fechamento.py:1508`.

### RED

Testes escritos antes da cura. A execução Django ficou bloqueada por `ModuleNotFoundError: django.core`, em `app/manage.py:11`.

| Caso | BASE e asserção que deve cair |
|---|---|
| C1 | Líquido 30, esperado 0. `test_dia_causa_c.py:140` |
| C2 | Líquido 0, esperado 30. `test_dia_causa_c.py:145` |
| C3 | Líquido 50, esperado 20. `test_dia_causa_c.py:150` |
| C7 | Líquido 30, esperado 0. `test_dia_causa_c.py:189` [nao verificado] |
| C8 | Líquido 30, esperado 0 na composição A/B. `test_dia_causa_c.py:198` [nao verificado] |
| C12 | Ausência da recusa declarada, cobrada por `assertLogs`, e substituição indevida da lavra anterior. `test_dia_causa_c.py:218` [nao verificado] |
| C13 | Motivo de não medição ausente, cobrado por `assertEqual`. `test_dia_causa_c.py:301` [nao verificado] |

C1–C3 foram observados na execução isolada das funções da BASE e da cura, em memória. A execução integrada permanece [nao verificado].

Controles C4, C5, C6, C9, C14, C15, C16 e C17 escritos em `app/ponto/tests/test_dia_causa_c.py:158`, `:164`, `:177`, `:208`, `:244`, `:253`, `:269`, `:281`. [nao verificado]

### Mutantes para a sessão

| Mutante | Patch | Asserção que deve matar |
|---|---|---|
| M1 | Trocar `_dia_de(p, dia_da_jornada)` por `timezone.localtime(p.entrada).date()` em `credito_parcial.py:79`. | C1/C2, líquido mensal. |
| M2 | Somar `creditos.get(d + timedelta(days=1), 0)` ao crédito de D em `credito_parcial.py:93`. | C2, 30 minutos líquidos. |
| M3 | Acumular o excedente em saldo para o dia seguinte em `credito_parcial.py:91`. | C3, conservação dos 20 minutos. |
| M4 | Trocar `.update(...)` pela atribuição do último mapa em `fechamento.py:441`. | C8, processamento da composição. |
| M5 | Trocar a recusa por `return timezone.localtime(p.entrada).date()` em `dia_pago.py:118`. | C12, recusa e lavra anterior. |
| M6 | Remover o tratamento específico, executando sempre o rollback em `fechamento.py:1510`. | C12, mensal processado. |
| M7 | Substituir a condição da recusa por `True` em `fechamento.py:1510`. | C15, `assertRaises(RuntimeError)`. |
| M8 | Retirar `not recusou_motor` em `fechamento.py:1576`. | C12, `assertNotIn(chave, completas)`. |
| M9 | Retornar `([], None)` ou `[]` na ausência de cobertura em `porta_export.py:109`, `:349`. | C13, contadores de não medição. |

Execução dos nove mutantes pela sessão [nao verificado].

### C-4 e quem mais lê

O motor publica a chave antes de incluir o período. A composição mescla os mapas. Não encontrei produtor atual de período sem chave. `app/ponto/motor_calculo_v2.py:2879`, `:2911`, `:2913`, `:3146`, `app/ponto/services/fechamento.py:441`.

A partição FT exige a chave antes da dobra mensal. A fixture dessa pré-condição está em `app/ponto/tests/test_dia_causa_c.py:292`. Sua execução permanece [nao verificado].

O calculador já consome o mapa e declara ausência de resposta. O retrato lê o gravado e a grade. `app/ponto/calculador/alimentacao.py:399`, `:460`, `app/ponto/services/dia_pago.py:478`.

### Catracas

- Dívida J medida **25 → 23**. `app/ponto/tests/test_contract_no_batida_date.py:406`.
- Censo efetivo A1=6, A2=15, B1=42, B2=163, pareadores=9, derivações=45, ocorrências=95. `app/core/tests/test_medida_turno_do_par.py:38`, `:140`.
- Seis testes estruturais executados em memória com `unittest` passaram, segundo os selos em `app/core/tests/test_medida_turno_do_par.py:523`, `:553` e `app/ponto/tests/test_contract_no_batida_date.py:427`.

### Expectativas invertidas

- `test_o116_lavratura_le_o_dia_do_motor.py:61` — pela C-2, fornecer o mapa é obrigatório.
- `test_o116_lavratura_le_o_dia_do_motor.py:65` — pela L-007/L-085, mapa sem a chave exige recusa declarada.
- Fixtures em `test_dia_pago_soma.py:235`, `:262`, `:280` receberam a identidade publicada. [nao verificado]

### Dublês pendentes fora da lista autorizada

- `app/ponto/tests/test_o140_furo_lavrado.py:81`, `:97`, `:107`, `:157`, `:160`, `:171`, `:175` — fornecer mapa aos períodos sintéticos.
- `app/folha/tests/test_porta_do_export.py:502` — fornecer mapa aos dois períodos.
- `app/ponto/tests/test_ramo2b_c2u_export.py:22` — expectativa civil desmentida pela C-5. Deve exigir cobertura incompleta.
- `app/ponto/tests/test_juiz_unico_eventos.py:653` — atualizar a expectativa da chamada com a saída `lavras_sem_dia`.

### Pendências

Suíte Django, RED integrados, mutantes, contagem efetiva de consultas e DIFF das competências 10, 11 e 12 [nao verificado]. [nao verificado]

A construção está na cópia indicada, aguardando a sessão de certificação. Nenhum commit realizado. [nao verificado]

## 23/12 04:36 · sessao 0e26a87d7f69 · ESMERIL-DA-FABRICA · verificador · origem=Code

RESUMO: bloqueia 6 | fila 3 | proximo: corrigir contenção, prazo, verdade e declaração do registro | onde: bin/registro_job.py:535

## 1. Os dez bloqueios anteriores

| Nº | Resultado da leitura |
|---|---|
| 1 | **FECHADO pelo corte E2.** A medida conta somente `LANCADO`, uma linha por disparo. O registro dos lançadores ficou para a fatia b. `bin/acorda.py:244-248`, `bin/registro_job.py:779-781`. |
| 2 | **FECHADO para recibos identificados.** O vínculo exige ID, registro terminado e evidência correspondente. Existe ressalva F1 para insumos reutilizados. `bin/registro_job.py:736-758`. |
| 3 | **BLOQUEIA B3.** O arquivo de perdas saiu. O limite temporal continua vulnerável pelo canal de aviso. `bin/registro_job.py:33-65,387-401`. |
| 4 | **BLOQUEIA B4.** A suite retirou a publicação durável de dentro da vez. A sombra ainda pode prolongar sua posse esperando operações duráveis do registro. `bin/suite.sh:219-238,1018-1023`, `bin/registro_job.py:464-470,492,535`. |
| 5 | **FECHADO pelo corte E2.** O titular recebe diretamente o argv do Bash. O intermediário Python do disparo saiu. `bin/acorda.py:196-213`. |
| 6 | **FECHADO para a regressão anterior.** Descritor ausente ou fechado leva os avisos a `/dev/null`. A volta continua julgando a saída combinada da bateria. `bin/suite_impacto_host.sh:18-25`, `bin/volta_intermediaria.sh:47-60`. |
| 7 | **BLOQUEIA B7.** O bruto da tradução do host e a reinicialização do bruto da pista foram corrigidos. Permanecem decisões publicadas prematuramente. `bin/volta_intermediaria.sh:50,66,149-162`, `bin/suite.sh:724,787-788`. |
| 8 | **BLOQUEIA B8.** A suite passou a transmitir obra e árvore observada. Existem caminhos reais com declaração incompleta e registros distribuídos entre raízes. `bin/suite.sh:54-72`, `bin/suite_impacto_host.sh:35-38`, `bin/volta_intermediaria.sh:115-117`. |
| 9 | **FECHADO no texto.** O leitor de montagem voltou a exigir saída, RC e SHA da porta. R18 deixou de exigir a linha adicional do executor anterior. `bin/tests/test_suite_impacto_host_mundo.sh:135-154`, `bin/tests/test_registro_job.sh:709-731`. Igualdade byte a byte com a base [nao verificado]. |
| 10 | **BLOQUEIA B10.** `medida` voltou a recuperar órfãos, mas a recuperação de adiados abandona titulares sem pasta temporária. `bin/registro_job.py:526-531,795-797`. |

### Contraexemplos restantes

**B3 — BLOQUEIA — Aviso pode ultrapassar o prazo.**

Execute uma porta com descritor de aviso válido, ligado a um pipe cheio cujo leitor esteja temporariamente parado, e com a pasta do registro indisponível. `_aviso` executa `print(..., flush=True)` depois de sair do orçamento de abertura. O shell espera a conclusão do Python antes de prosseguir. O mesmo caminho existe nas seis portas Bash e na ACORDA. `bin/registro_job.py:33-44,387-401,931-934`, `bin/suite.sh:42-60`, `bin/acorda.py:274-283`.

**B4 — BLOQUEIA — A trava local transmite a contenção durável à posse da sombra.**

Um titular novo pode adquirir `_trava_local` e executar reserva e publicação durável enquanto outro titular ainda ocupa a sombra. Este último, ao fechar seu fato local, espera a mesma trava antes de fechar o FD 8. Uma terceira operação que já espera a sombra pode receber recusa por timeout quando, na base, teria recebido a posse. `bin/registro_job.py:464-470,492`, `bin/sombra.sh:608-623`, `bin/sombra_trava.sh:26-36`.

A mesma classe alcança foto, par e diff. A recolha também mantém `_trava_local` enquanto espera a trava durável do registro e publica os fatos. `bin/simular_folha.sh:98-115`, `bin/diff_janela_he_total.sh:55-72`, `bin/registro_job.py:535-580`.

**B7 — BLOQUEIA — AMBIENTE publicado com decisão e evidência inexistentes.** [nao verificado]

Chame a volta com um `OUT` sob `logs/OBRA/ausente/out`, cuja pasta intermediária inexista. A abertura do registro pode funcionar. O redirecionamento do grupo para `OUT.log` falha antes de executar ruff ou suite. O RC permanece 71 por inicialização. O instrumento escolhe `decisao=suite`, `causa=AMBIENTE` e aponta para o log inexistente. `_referencia` aceita sua sintaxe sem conferir a existência da evidência. `bin/volta_intermediaria.sh:79-83,144-162`, `bin/registro_job.py:239-251,313-326`.

Permanece também uma janela de classificação por decisão anterior na repetição da pista, examinada no item 5.

**B8 — BLOQUEIA — Declaração incompleta e raiz do filho divergente.**

- A chamada real de impacto entrega `--volta-intermediaria` à bateria. A opção altera os argumentos do selo de censo, mas a bateria declara somente a árvore e o nome da porta. `bin/suite_impacto.py:302-304`, `bin/suite_impacto_host.sh:36-37,75-77`.
- Na volta de pouso direta, sem `REGISTRO_JOB_RAIZ`, a suite é executada pelo `bin/` da candidata. A volta exporta o ID e a obra, mas omite a raiz do registro. O filho grava na candidata e a medida da raiz do pai procura somente seu próprio acervo. `bin/volta_intermediaria.sh:45,115-117`, `bin/registro_job.py:68-75,798-805`.
- R17 fornece explicitamente a raiz comum pela fixture. Esse caso não exercita a abertura entre duas raízes sem a variável. `bin/tests/test_registro_job.sh:205,671-708`.

**B10 — BLOQUEIA — Titular órfão fica aberto permanentemente quando perde a pasta local.**

Contraexemplo de ENOSPC em `/tmp`, com o registro durável disponível. `abre_adiado` consegue reservar e publicar `rodando`, mas falha ao criar o fato local. A porta tolera a falha e tenta remover a pasta vazia. Depois da morte do dono, toda recuperação retorna ao encontrar a pasta ausente, antes de verificar sua identidade ou a devolução da posse. `bin/registro_job.py:467-481,526-531`, `bin/sombra.sh:589-598`.

A cura C1–C7 permite a abertura tardia e recupera o filho morto cujo fato ainda existe. Essa variante continua fora da recuperação. `bin/registro_job.py:438-447,472-481,566-569`, `bin/tests/test_registro_job.sh:967,1012,1137,1211,1242`.

**B11 — BLOQUEIA — Os arquivos auxiliares da suite podem mudar sua saída sob ENOSPC.** [nao verificado]

A suite cria os irmãos `.bruto` e `.arvore` mesmo quando a abertura do registro falhou. Em um `TMPDIR` com espaço para apenas uma escrita adicional, esses arquivos podem consumir o espaço que permitiria à base gravar `_RCF`. A versão modificada passa pelo diagnóstico de falha da escrita e pelo aviso de fallback. O RC pode ser recuperado pelo `wait`, mas a saída mudou. `bin/suite.sh:219-230,978-980,1014-1023`.

### Fila

- **F1 — FILA.** `insumos` reúne caminhos de todas as tentativas. Um `lanca.sh` preparado novamente no mesmo caminho, sem recibo, pode ser dispensado por declaração antiga. Produtor efetivo desse relance [nao verificado]. `bin/registro_job.py:738,756-762`.
- **F2 — FILA.** `simular_folha.sh comparar` direto executa o container sem abertura própria. A modalidade herdada abre registro. A chamada avulsa pela sessão fora de `executa` [nao verificado]. `bin/simular_folha.sh:15-17,139-151`.
- **F3 — FILA.** `_le` aceita JSON terminado sem validar coerência entre RC, veredito e decisão. Produtor normal de JSON inconsistente por essa validação permissiva [nao verificado]. `bin/registro_job.py:207-224`.

## 2. Não muda o job

| Porta | Conferência estática |
|---|---|
| Suite | Mantém imagem, trava, argv Docker, tradução 3→1 e repasse dos três sinais. A reexecução normal com FD 9 evita outro registro. Reprovada por B11. `bin/suite.sh:76-84,225-238,944-1023`, `bin/trava_teste.sh:328-339`. |
| Volta | Mantém ordem ruff → testes, tradução do host e decisão composta. Conserva o RC inicial 71 se o log não abrir. `bin/volta_intermediaria.sh:47-69,79-146,162`. |
| ACORDA | Mantém GO, Bash e leitor do RC. Acrescenta abertura antes da passagem e retira o ID do ambiente do disparo, conforme E2. `bin/acorda.py:196-213,239-248,274-297`. |
| Sombra | Mantém os comandos e retornos normais, inclusive `--com-a-sombra`. Reprovada por B4. `bin/sombra.sh:643-706`. |
| Simular folha | Mantém fotos, conferências, comparação e RC composto do par. Reprovada por B4. `bin/simular_folha.sh:118-166`. |
| Diff janela | Mantém Docker, filtro, `pipefail` e guarda de cobertura. Acrescenta captura do bruto no ERR. Reprovada por B4. `bin/diff_janela_he_total.sh:12,75-103`. |
| Selos de host | Mantém a bateria, os tetos e RC 1 para bwrap ausente. `bin/suite_impacto_host.sh:42-77,337,469-486`. |

**Situações solicitadas**

- **Pasta sem escrita ou disco cheio.** As falhas de publicação são toleradas nos chamadores. Permanecem B3, B10 e B11. `bin/registro_job.py:184-200,387-401,418-425`, `bin/suite.sh:70-72`.
- **Trava do registro presa.** Existe alarme de 1,8 s. A contenção da sombra continua alcançando uma trava operacional por B4. `bin/registro_job.py:47-65,93-100,492,535`.
- **Python ausente.** As invocações adicionais das portas Bash toleram a falha do instrumento. A ACORDA já depende de Python. `bin/suite.sh:59-60`, `bin/volta_intermediaria.sh:43-44`, `bin/sombra.sh:587-604`, `app/config/crons.py:346`.
- **RC 75.** A suite mantém o retorno da espera. A volta mantém `VOLTA_SEM_VEZ` e RC 75. `bin/trava_teste.sh:173-175`, `bin/suite.sh:1014-1023`, `bin/volta_intermediaria.sh:132-134`.
- **Ambiente.** `CODEX_OBRA` permanece intacta. Há acréscimo das variáveis de registro e transporte dos fatos. Os comandos arbitrários de `--na-vez` e `--com-a-sombra` recebem essas variáveis. `bin/suite.sh:61-62,955`, `bin/sombra.sh:605,668`.

Equivalência integral da saída e dos sinais TERM e INT sob ENOSPC real, contenção concorrente e falha de Python [nao verificado].

## 5. Verdade

### Verde, CODIGO e AMBIENTE [nao verificado]

A API e a CLI exigem uma decisão para causas classificadas. Zero sem decisão vira `SEM CAUSA`, com `rc_job=null`. `bin/registro_job.py:313-326,403-408,916-926`.

A guarda confere a presença da palavra da decisão. A correspondência dessa palavra com a conclusão final depende de cada produtor. Além de B7, existem duas janelas relevantes.

- A suite marca `infra-pista` na primeira recusa, podendo iniciar a estimativa da segunda pista antes de limpar essa marca. TERM durante uma estimativa que termina com sucesso pode entregar zero ao EXIT com a decisão anterior ainda presente. `bin/suite.sh:469,696-706,724`, `bin/registro_job.py:403-408`.
- Foto e diff marcam sua decisão antes da gravação do carimbo e do encerramento da porta. Uma interrupção nesse intervalo encontra uma decisão já declarada. `bin/simular_folha.sh:134-137`, `bin/diff_janela_he_total.sh:100-103`.

A reprodução dessas duas janelas de TERM nesta cópia [nao verificado]. B7 já possui contraexemplo independente de sinal.

### RC bruto

- Suite VM captura o RC antes da tradução 3→1. `bin/suite.sh:225-233`.
- Volta somente-host conserva o RC anterior à tradução para 71. `bin/volta_intermediaria.sh:49-60,66-69`.
- Pista limpa o bruto a cada pedido e lê o RC do recibo identificado. `bin/suite.sh:723-724,787-788`.
- `executa` distingue falha comprovada de exec e retorno legítimo 126/127. Morte por sinal sem prova de nascimento deixa bruto nulo. `bin/registro_job.py:596-607,719-726`.
- Sombra `--rodar` pode registrar verde com bruto diferente de zero porque o RC final da porta continua sendo o do `echo`. É comportamento preservado da base fornecida. `bin/sombra.sh:697-706`.

### Vida e recuperação

| Situação | Estado resultante |
|---|---|
| Dono morto, executor local vivo | Aberto, contado como DONO MORTO. |
| PID reciclado | Identidade anterior considerada morta pela divergência de starttime. |
| Máquina reiniciada | Identidades anteriores consideradas mortas pela divergência de boot. |
| Dono, executor e grupo locais comprovadamente mortos | Terminado, SEM CAUSA, RC final nulo. |
| Executor externo ou identidade incerta | Permanece aberto. |
| Reserva órfã comprovadamente não nascida | Recuperável como SEM CAUSA. |

`bin/registro_job.py:128-177,354-382,812-824`.

Na sombra adiada, a recolha exige devolução da posse, conserva filhos vivos ou incertos e termina os filhos comprovadamente mortos sem fato final com ambos os RCs nulos. Se faltar a pasta local, permanece o bloqueio B10, inclusive após reinício. `bin/registro_job.py:526-587`.

**Veredito:** os caminhos examinados ainda contêm seis classes bloqueantes. A execução dos selos nesta cópia, a incidência dos contraexemplos em produção e o efeito real do registro estão [nao verificado].

## 23/12 04:33 · sessao fe3b1ec2a397 · ESMERIL-DA-FABRICA · verificador · origem=Code

RESUMO: bloqueia 5 | fila 3 | proximo: corrigir a trava local, a devolucao da sombra e a recuperacao dos fatos adiados | onde: bin/registro_job.py:428

## 4. TRAVAS DO REGISTRO

**Sem inversão entre as travas internas examinadas.**

- Dois processos disputando o mesmo id são serializados pelo flock de inode estável. O link exclusivo recusa a segunda reserva. `bin/registro_job.py:93-100,184-199,273-292`.
- A relação pai-filho comum guarda o id do pai sem adquirir sua trava. `bin/registro_job.py:260-270`.
- Titular e recuperador operam sobre o mesmo JSON sob a trava do id. O recuperador relê o estado antes de publicar. `bin/registro_job.py:336-351,367-382`.
- A publicação confere a versão anterior e substitui atomicamente o arquivo. `bin/colher_rc.py:54-83`.

**FILA 1 — Colisão de id no transporte local.** A abertura herdada gera um UUID e usa `os.replace` para publicar o fato inicial. Se duas filhas receberem o mesmo UUID, a segunda sobrescreve a primeira. O contraexemplo depende de colisão não observada ou UUID forçado. `bin/registro_job.py:450-482`.

## 11. CURA DO E1

### (a) Abertura tardia e remoção

A exclusão funciona entre operações concluídas dentro do prazo, na mesma raiz.

| Intercalação | Resultado |
|---|---|
| Titular recolhido antes da abertura | A filha consulta o titular durável e recria a pasta. `bin/registro_job.py:473-482` |
| Duas filhas tardias | As aberturas são serializadas pela trava local. `bin/registro_job.py:464-482` |
| Recuperador entre as duas | Recolhe a primeira e, se remover a pasta, a segunda pode recriá-la. `bin/registro_job.py:535-587` |
| Titular morto por KILL, posse devolvida e pasta existente | Recupera o titular com RCs nulos quando falta fato final e preserva os fatos das filhas. `bin/registro_job.py:546-584` |

**BLOQUEIA 1 — A cura perde a chamada herdada de outra raiz.**

Contraexemplo pela porta de produção `A/bin/sombra.sh --com-a-sombra ensaio -- bash B/bin/sombra.sh --conferir`, com duas cópias e `REGISTRO_JOB_RAIZ` ausente.

O titular exporta a pasta e seu id. A filha carrega o módulo de B, procura o titular em `B/logs/registro_jobs` e falha antes de aproveitar a pasta compartilhada. A conferência segue sem registro. `bin/sombra.sh:571,586-595,663-668`, `bin/registro_job.py:68-75,473-482`.

### (b) Alcance da trava local

**BLOQUEIA 2 — O selo pode provocar perda de registro de job real.**

O flock incide sobre o próprio inode de `/tmp`. Todas as raízes e usuários com acesso ao mesmo inode disputam essa trava. `bin/registro_job.py:428-435`.

Há dois executores de bateria com alcances diferentes:

- `suite_impacto_host.sh` monta um `/tmp` privado mediante bwrap. Nessa bateria, C5 disputa o inode do descartável. `bin/suite_impacto_host.sh:261-263,476-482`.
- `regua.sh` chama diretamente os selos de host, inclusive o novo. Existe também um chamador dessa régua no integrador. `bin/regua.sh:138-145`, `app/core/integrador_lote.py:367-375`.

**Contraexemplo concreto:** C5c prende `/tmp`. Uma chamada real do cron inicia sua abertura antes de o processo filho do C5 iniciar seu próprio prazo. O prazo da chamada real vence primeiro. Seu `_JOB_ID` fica vazio, e o cron executa `--refazer` sem registro. `bin/tests/test_registro_job.sh:1201-1208`, `bin/registro_job.py:47-65,462-464`, `bin/sombra.sh:589-606`, `app/config/crons.py:385-387`.

O mesmo conflito no fechamento pode eliminar o RC final observado pelo titular. `bin/sombra.sh:608-624`, `bin/registro_job.py:491-504,548-559`.

C5c mantém a trava no processo do teste durante toda a chamada da porta. O limite de 1,8 s pertence ao módulo filho. A espera da porta no teste tem teto de 10 s. `bin/tests/test_registro_job.sh:416-432,1201-1208`.

Sobre os demais concorrentes:

- Régua, trava da suite e vigia usam arquivos próprios em `/tmp`, que possuem inodes distintos do diretório. `bin/regua.sh:16`, `bin/trava_teste.sh:21`, `bin/vigia_arvore.sh:39`.
- Uso efetivo desse mesmo flock por systemd-tmpfiles, outros selos ou outros usuários da máquina [nao verificado].
- A trava é consultiva. A exclusão demonstrada vale entre participantes do protocolo. O comportamento da limpeza externa de `/tmp` está [nao verificado].

### (c) Ordem das travas

**A ordem interna está correta.**

| Caminho | Ordem |
|---|---|
| Abertura titular | Local → id, na reserva e na partida. `bin/registro_job.py:464-471` |
| Abertura e fechamento herdados | Local. `bin/registro_job.py:464-482,491-504` |
| Recolha | Local → id titular → id filho. `bin/registro_job.py:535,571` |
| Recuperação comum | Id isolado. `bin/registro_job.py:367-382` |

A recolha pode segurar a trava local enquanto espera a trava de um id, bloqueando operações de todas as demais raízes. O prazo nominal dessas operações é de 1,8 s. `bin/registro_job.py:47-65,535,571,590-593`.

Existe ainda a ordem **trava operacional da sombra → trava local**, decisiva para o bloqueio 3 abaixo. `bin/sombra.sh:614-620`.

### (d) Morte comprovada e imutabilidade

O coletor termina a filha sem fato final somente quando `vida(dono) == 'morto'`. Vida incerta conserva o fato aberto. `bin/registro_job.py:563-584`.

O titular já terminado permanece intacto, inclusive seu `adiados_abertos`. `bin/registro_job.py:548-560`.

**FILA 2 — Prova de morte permissiva em uma falha de `/proc`.** O `FileNotFoundError` também pode vir da leitura do boot. O tratamento retorna `morto` caso `/proc/self/stat` exista, mesmo sem estabelecer a ausência do PID. Produtor dessa condição na máquina [nao verificado]. `bin/registro_job.py:103-104,128-143`.

## 3. SOMBRA

**BLOQUEIA 3 — Confirmado o ponto levantado. O titular espera a trava local ANTES de fechar o descritor 8.**

A sequência efetiva é:

1. Executar `fecha-adiado` sincronicamente.
2. Esperar `_trava_local`, inclusive se outro job ou selo a ocupa.
3. Fechar o FD 8.
4. Executar `recolhe`.

A ordem aparece nas três portas. `bin/sombra.sh:608-624`, `bin/simular_folha.sh:98-115`, `bin/diff_janela_he_total.sh:55-72`.

A primeira espera pode consumir os 1,8 s nominais do módulo com a posse operacional ainda presa. A recolha pode consumir outro prazo depois da devolução. Teto de parede incluindo inicialização do Python e operações do sistema [nao verificado]. `bin/registro_job.py:47-65,491-492,590-593`.

**Contraexemplo:** B já espera a sombra. A termina sua operação quando falta um segundo para vencer a espera de B. C5 ou outra raiz prende `/tmp`. A espera pelo registro antes de devolver o FD 8 faz B receber a negativa da trava. A BASE encerrava a porta sem essa espera de fechamento introduzida pelo registro. `bin/sombra_trava.sh:18,26-35`, `bin/sombra.sh:608-624`, `x_1_diff.patch`, trecho de `bin/sombra.sh`.

O cron também passa por essa sequência em `--refazer` e `--bloco`. Uma negativa no primeiro impede a execução do segundo pelo `&&`. `app/config/crons.py:385-387`, `bin/sombra.sh:630,645,658`.

### Posse dos descendentes

- Descendente que conserva o FD 8 continua segurando a posse após o fechamento do descritor do titular.
- Chamada herdada deixa seu descritor ser fechado na saída normal.
- Descendente que fecha explicitamente o FD 8 mantém o comportamento anterior da marca herdada.

Esses caminhos usam fechamento de descritor, sem desbloqueio explícito do flock compartilhado. `bin/sombra_trava.sh:22-38`, `bin/sombra.sh:619-624`, `bin/tests/test_registro_job.sh:862-892`.

O comportamento efetivo de TERM em cada instante do novo EXIT está [nao verificado].

**BLOQUEIA 4 — KILL depois do fato final pode deixar verde que o cron não recebeu.** [nao verificado]

Contraexemplo: `--refazer` termina seu trabalho com zero, grava o fato final verde, fecha o FD 8 e recebe KILL enquanto aguarda a recolha. O processo da porta termina por sinal. O recuperador possui um fato local terminado e publica `rc_job=0`, embora o cron tenha recebido morte do processo e não execute `--bloco`. `bin/sombra.sh:608-624,704-706`, `bin/registro_job.py:501-504,548-559`, `app/config/crons.py:386`.

### Recuperação e limpeza

A repetição da recolha preserva os fatos já publicados. O destino existente é conferido, a conclusão divergente é recusada e o arquivo local terminado só é removido após a publicação. `bin/registro_job.py:571-587`.

**BLOQUEIA 5 — Registro durável pode ficar permanentemente aberto sem pasta.**

Contraexemplo pela abertura normal do cron:

1. `reserva` e `rodando` publicam o titular durável.
2. A escrita do fato local falha por ENOSPC ou pelo vencimento do prazo restante.
3. A CLI devolve erro e a porta remove a pasta vazia.
4. Depois da morte do titular, o recuperador encontra o registro durável, mas retorna imediatamente porque a pasta não existe.

O caminho genérico de recuperação é ignorado para registros com `adiado`. O titular fica sem conclusão recuperável por esse mecanismo. `bin/registro_job.py:372-374,469-482,526-531,933-935`, `bin/sombra.sh:591-598`.

**FILA 3 — A pasta temporária não tem remoção garantida.**

KILL entre `mktemp` e a criação da reserva pode deixar uma pasta sem referência durável. KILL durante `_fato_local` pode deixar um temporário sem extensão `.json`, impedindo o `rmdir` mesmo após a publicação dos fatos conhecidos. `bin/sombra.sh:591-592`, `bin/registro_job.py:450-459,585-587`. Crescimento efetivo e limpeza externa [nao verificado].

**Conclusão:** C1 e C2 cobrem os exemplos originais da cura. C5 demonstra a exclusão local, mas não cobre o prejuízo produzido pela imposição dessa trava a jobs reais concorrentes. `bin/tests/test_registro_job.sh:967-1046,1137-1208`.

Execução na cópia de medida, incidência em produção e comportamento efetivo de systemd-tmpfiles [nao verificado].

## 23/12 04:29 · sessao d771f8b1591a · SELOS-LENTOS-CENSO-300 · construtor · origem=Code

RESUMO: verde | proximo: certificação pelo Code e opus verificador | onde: bin/tests/test_censo_antes_da_vaga.sh:270

LEI-AKITA: origem=certificado:270, testemunha=Git e recibos:277, RED=caso_copia:574, quem-mais-le=decidir:345 e pai:1000, juizes novos=0, padrao=fonte unica (app/docs/GLOSSARIO.md:11).

- **Cura:** recibos localizados na principal pelo diretório comum do Git. Entradas conferidas na candidata. (`bin/tests/test_censo_antes_da_vaga.sh:277`, `:352`)
- **BASE:** R1 devolveu vazio; R6 aceitou indevidamente o SHA. R2–R5 verdes. (`:574–606`)
- **Mutante 1:** restaura `raiz/logs`; morto pelas asserções de R1 e R6. (`:807`)
- **Mutante 2:** retira `entradas_iguais`; morto por R2 e R3. (`:809`)
- `_testa_prova_entrada` executado com `falhas=0`, rc 3 esperado. Incluídos controles de symlink, Git separado e repositório nu. (`:593–606`, `:994`)

Bateria de host, selo integral e tempo ≤ 200 s [nao verificado].

## 23/12 04:24 · sessao 29b6a33eb48c · DIA-DA-BATIDA-JUIZ-UNICO · verificador · origem=Code

RESUMO: bloqueia 1 | fila 5 | proximo: devolver H ao chat pelo teto de uma volta | onde: app/chamados/services/disputa_emissao.py:820

## 1. Regra antes do teste [nao verificado]

R = regularizável pela guarda H. V = retirado da fábrica por turno fechado na virada. A referência é a jornada julgada, a identidade do fato cobrado e a existência de furo. `app/docs/LEIS.md:76,119,122,138,151,155`.

| Caso | Resposta pela regra | Conferência da asserção |
|---|---|---|
| H1 | V — jornada fechada. | Confere. `app/chamados/tests/test_guard_cross_meianoite.py:114` |
| H2 | V — 468 min pertencem a D. | Confere. `app/chamados/tests/test_guard_cross_meianoite.py:108,118` |
| H3 | R — entrada sem saída. | Confere. `app/chamados/tests/test_guard_cross_meianoite.py:123` |
| H4 | R — saída sem entrada. | Confere. `app/chamados/tests/test_guard_cross_meianoite.py:128` |
| H5 | R — novo turno independente. | Confere, inclusive sem carimbo. `app/chamados/tests/test_guard_cross_meianoite.py:134,139` |
| H6 | R — terceira marca continua aberta. | Confere. `app/chamados/tests/test_guard_cross_meianoite.py:143` |
| H7 | R — identidade ambígua, com furo existente. | Confere. `app/chamados/tests/test_guard_cross_meianoite.py:147` |
| H8 | V para o fechado, R para o aberto. | Confere com carimbos atuais. `app/chamados/tests/test_guard_cross_meianoite.py:151-152` |
| H9 | V — fonte legada única e fechada. | Confere. `app/chamados/tests/test_guard_cross_meianoite.py:157-158` |
| H10 | R — saída órfã concorrente ou fonte ambígua. | Confere nos dois arranjos testados. `app/chamados/tests/test_guard_cross_meianoite.py:160-176` |
| H11 | V — jornada de 20/12, competência 12. | Confere. `app/chamados/tests/test_guard_cross_meianoite.py:185-186` |
| H12 | R — turno do novo vínculo aberto. | Confere. `app/chamados/tests/test_guard_cross_meianoite.py:196-198` |
| H13 | R — identidade desconhecida exige julgamento pelas demais autoridades. | Confere para carimbo inexistente. `app/chamados/tests/test_guard_cross_meianoite.py:200-204` |
| H14 | R — intervalo atravessado, saída final ausente. | Confere. `app/chamados/tests/test_cross_meianoite_nucleo.py:31-38` |
| H15 | R — guarda H inaplicável ao turno comercial. | Confere. `app/chamados/tests/test_cross_meianoite_nucleo.py:48-54` |
| H16 | Preservar encerramento, nunca bateu e marco nomeado pela ata. | Confere, condicionado ao relógio. `app/chamados/tests/test_guard_cross_meianoite.py:206-221` |
| H17 | R acima de 26h, V no limite, pelo contrato herdado. | Confere. `app/chamados/tests/test_guard_cross_meianoite.py:223-233` |

## 2. BLOQUEIA 1 — carimbo mutável usado como identidade do fato

O emissor guarda o instante da entrada no chamado. A regularização externa pode posteriormente corrigir o timestamp da **mesma PK de batida**. A guarda nova passa a exigir igualdade textual com o timestamp atual. `app/ponto/management/commands/processar_alertas_turno.py:338-352`; `app/chamados/services/regularizacao_ext.py:147-162`; `app/chamados/services/disputa_emissao.py:820-823`.

Contraprova pela regra:

- Entrada D 19:00, chamado emitido com esse carimbo, correção da entrada para D 19:05 e saída D+1 07:00. A jornada continua fechada, mas a fábrica devolve R. A BASE devolvia V pela virada física. `app/chamados/services/regularizacao_ext.py:157`; `app/chamados/services/disputa_emissao.py:816-824`.
- A mesma classe alcança H8 quando dois turnos coexistem e a entrada do fechado foi corrigida. O chamado do fechado perde o reconhecimento individual que a cura promete. `app/chamados/tests/test_guard_cross_meianoite.py:149-152`; `app/chamados/services/disputa_emissao.py:820`.
- O reconciliador reavalia a premissa após a batida. O fechamento pode ser recusado quando o dia continua furado e aquele chamado é a cobrança sobrevivente. Portanto existe caminho de produção que mantém o chamado vivo após o fato novo. `app/ponto/signals.py:245-257`; `app/chamados/models.py:812-857`.

Há também um problema na renovação da cobrança. O escritor `abrir` procura o chamado pela data e pode devolver o existente ou reabri-lo, conservando o contexto anterior. Um carimbo do primeiro turno pode sobreviver à cobrança posterior do mesmo dia. `app/ponto/management/commands/processar_alertas_turno.py:335-352`; `app/chamados/models.py:1005-1024,1093-1125`.

**Produtores reais:** cron de turno aberto, regularização externa e porta de reabertura. O efeito na elegibilidade é demonstrável pelo código. Pergunta efetivamente reemitida e quantidade de pessoas atingidas [nao verificado].

### Retratação, reapresentação e mudança do dia

A retratação exclui a entrada do universo apurável. A restauração da mesma marca preserva seu timestamp e pode recuperar o casamento. Uma correção de horário pode rompê-lo definitivamente. `app/ponto/turnos.py:2997-3030`; `app/ponto/registro_batida.py:392-422`.

`dia_do_fato` prioriza a célula vinculada e o contexto declarado. Uma nova geometria pode atribuir a marca a outro dia, mas a guarda exige também `t.data_turno == dref`, salvo a exceção de saída legada. A célula anteriormente vinculada permanece como primeira referência do chamado. `app/chamados/juizes.py:90-141`; `app/chamados/services/vinculos.py:93-104`; `app/chamados/services/disputa_emissao.py:822`.

H13 testa um carimbo artificialmente desconhecido. Falta o percurso de uma identidade anteriormente válida alterada por ato de produção. `app/chamados/tests/test_guard_cross_meianoite.py:200-204`.

## 3. FILA 1 — fuso dos carimbos

Os três escritores atuais identificados usam timestamps de batidas carregadas do banco. Um usa `str`, os demais `isoformat`. A configuração estabelece `USE_TZ=True`. `app/ponto/management/commands/processar_alertas_turno.py:76-80,350`; `app/ponto/management/commands/processar_alertas_avancados.py:59-66,136`; `app/ponto/management/commands/emitir_turno_aberto_retroativo.py:89-105,128`; `app/config/settings/base.py:94-96`.

`chave_do_turno` troca `T` por espaço e corta aos 19 caracteres. Assim, `19:00:00-03:00` e `22:00:00+00:00`, representações do mesmo instante, produzem chaves diferentes. Um chamado antigo em hora local perderia o casamento com o próprio turno fechado. `app/chamados/juizes.py:2457-2464`; `app/chamados/services/disputa_emissao.py:820`.

Produtor histórico que gravasse esse formato local e presença dele no acervo [nao verificado]. A fixture força UTC, portanto não exerce essa possibilidade. `app/chamados/tests/test_guard_cross_meianoite.py:31`.

## 4. Chamado sem carimbo e aberto concorrente

A proteção H7 é conservadora conforme a L-088. Ela pode manter vivo o chamado do primeiro turno enquanto o segundo continua aberto. `app/docs/LEIS.md:122`; `app/chamados/services/disputa_emissao.py:805-808`.

Há testemunha da classe na própria triagem, com o caso histórico de dois turnos do mesmo dia. A saída que fecha um deles deixa de encerrar o chamado enquanto existe outro aberto. O encerramento posterior cabe ao reconciliador acionado pela batida ou pelo evento da célula. `app/ponto/services/triagem_batida.py:562-583`; `app/ponto/signals.py:245-254`; `app/chamados/reconciliador.py:1848-1877`.

A execução periódica de `reconciliar_chamados` está configurada como vigia por `--alarme`. `app/config/crons.py:430`.

Caso atual de cobrança indevida conservada especificamente pela mudança H [nao verificado].

## 5. FILA 2 — exceção legada possui uma brecha

A unicidade de `fontes_legadas` pode ser contornada pelo primeiro ramo do `or` da linha 822. Considere:

- S órfã fisicamente em D+1, atribuída pelo juiz a D.
- Outro turno fechado, julgado em D+1, com saída em D+2.
- Chamado legado `saida_sem_entrada` referindo-se ao dia físico D+1.

A saída órfã escapa da guarda da linha 806 porque seu dia julgado é D. O segundo turno satisfaz `t.data_turno == dref` e absolve a cobrança. `app/chamados/services/disputa_emissao.py:806-823`.

O juiz efetivamente admite saída órfã atribuída à véspera. A triagem possui produtor real dessa ocorrência, e a migração histórica reconhece perguntas gravadas no dia físico da saída. `app/ponto/turnos.py:302-325`; `app/ponto/services/triagem_batida.py:739-757`; `app/chamados/management/commands/migrar_data_evento_dia_do_turno.py:17-23,95-109`.

A migração documenta o acervo de perguntas. Um chamado legado de categoria `saida_sem_entrada` com essa combinação precisa de testemunha própria [nao verificado].

H10 testa a órfã cujo dia julgado coincide com `dref` e duas fontes fechadas atribuídas à véspera. Falta a combinação acima. `app/chamados/tests/test_guard_cross_meianoite.py:160-176`.

## 6. FILA 3 — custo do repasse

**Uma carga por avaliação da guarda. Duas avaliações por chamado admitido nos dois passes.** `app/chamados/services/disputa_emissao.py:803-808,1200-1202,1227-1229`.

Cada avaliação pode carregar:

- Histórico apurável de batidas. `app/ponto/turnos.py:3172-3182`.
- Células e vínculos, com consulta adicional para geradoras faltantes. `app/ponto/turnos.py:3205-3243`; `app/escala/alimentacao.py:54-82,150-162`.

O admin e os alertas também filtram antes de chamar o repasse. Isso pode acrescentar uma terceira avaliação. `app/chamados/services/acoes_disputa.py:249-252`; `app/ponto/management/commands/processar_alertas_turno.py:375-385`.

A duplicação entre passes já existia na BASE. H17 confirma uma carga por avaliação isolada. `app/chamados/tests/test_guard_cross_meianoite.py:228-230`.

Custo total medido e eventual aumento de consultas [nao verificado].

## 7. FILA 4 — alcance das provas

As três asserções antigas da guarda foram preservadas. As do núcleo receberam a nova assinatura, mantendo seus valores esperados. `app/chamados/tests/test_guard_cross_meianoite.py:49-67`; `app/chamados/tests/test_cross_meianoite_nucleo.py:31-54`.

O `bulk_create` tem consequência relevante para a certificação. Ele omite os efeitos de nascimento, junção com célula, recomputação, relavra e reconciliação acionados pelas portas normais. `app/chamados/tests/test_guard_cross_meianoite.py:28-48,80-91`; `app/chamados/models.py:1051-1079`; `app/chamados/signals.py:203-249`; `app/ponto/signals.py:45-51,167-179,245-257`.

O teste H16 depende de 20/11/2026 já estar no passado. A fábrica consulta o relógio real para a precedência dos marcos nomeados. O teste deve congelar esse instante. `app/chamados/tests/test_guard_cross_meianoite.py:15,206-221`; `app/chamados/services/disputa_emissao.py:845-852`.

O anexo X5 informa:

- Controle com 175 testes verdes. [nao verificado]
- RED com nove falhas de asserção e quatro erros de assinatura.
- Oito mutantes mortos por asserção.
- Suíte de 21.518 testes, zero vermelhos. [nao verificado]

`x_5_provas.txt:2-14`, dado fornecido. Reexecução nesta cópia [nao verificado].

Os mutantes cobrem os predicados principais. Permanecem descobertos carimbo corrigido, mudança posterior do dia julgado, fuso legado, ambiguidade descrita na fila 2 e efeitos completos do repasse. `app/chamados/tests/test_guard_cross_meianoite.py:130-233`.

## 8. FILA 5 — consumidores, lote e proteção do gravado

Os consumidores observam efeitos concretos da elegibilidade modificada:

- Modal e fio alteram a contagem e o desenlace da cobrança. `app/chamados/views.py:927-929`; `app/chamados/services/fio.py:759-761,832`.
- Admin, alertas e detector podem iniciar repasse. `app/chamados/services/acoes_disputa.py:249-252`; `app/ponto/management/commands/processar_alertas_turno.py:382-385`; `app/ponto/management/commands/detectar_ausencias.py:815-830`.
- O reparo em massa admite chamados que passem a `fabrica_nao_rodou`, caso satisfaçam ata, cobertura e deduplicação. O `--apply` executa o repasse por colaborador. `app/chamados/services/pergunta_no_app.py:186-206,284-303`; `app/chamados/management/commands/perguntar_chamados_sem_pergunta.py:20-32`.

A proteção explícita de competência entregue no segundo passe está condicionada ao ramo de `marco_sem_par_do_chamado`. Os caminhos ordinários admitem nascimento de perguntas, conforme a L-113. `app/chamados/services/disputa_emissao.py:1230-1245,1593-1598`; `app/docs/LEIS.md:160-161`.

**Há efeito indireto que merece prova.** O repasse pode fechar automaticamente uma disputa, acionando o receiver que retoma regularizações externas confirmadas. Estas podem corrigir batidas e disparar recálculo por evento. `app/chamados/services/disputa_emissao.py:1456-1466`; `app/chamados/signals.py:132-156`; `app/chamados/services/regularizacao_ext.py:147-162,214-230`; `app/ponto/registro_batida.py:381-388`.

Produtor real do efeito: regularização externa pendente retomada pelo fechamento da disputa. Alcance novo desta cadeia por H, proteção integral do gravado exportado e DIFF financeiro [nao verificado]. H11 verifica apenas a competência escolhida e o retorno da guarda. `app/chamados/tests/test_guard_cross_meianoite.py:178-186`.

## 9. Classes de reprovação

| Classe | Veredito |
|---|---|
| Segundo juiz | Reutiliza T1 para a geometria e C12 para elegibilidade. `app/chamados/services/disputa_emissao.py:802-824,897-903` |
| Derivação paralela | Resta projeção civil na seleção da fonte legada, com a brecha da fila 2. `app/chamados/services/disputa_emissao.py:812-822` |
| Relógio | Fila 4, H16. `app/chamados/tests/test_guard_cross_meianoite.py:206-221` |
| Selo sem mordida | Os mutantes fornecidos mordem os predicados registrados. A catraca estrutural confere ocorrência, enquanto a classificação P depende da correção semântica. `app/ponto/tests/test_contract_no_batida_date.py:142,173,429-435` |
| Fallback | Exceção civil legada sob a ressalva da fila 2. `app/chamados/services/disputa_emissao.py:822` |
| Except que engula | O `except` de data inválida permanece herdado. `app/chamados/services/disputa_emissao.py:793-796` |
| Campo com dois significados | O legado admite dia físico e dia julgado no contexto de cobrança. `app/chamados/juizes.py:113-126`; `app/chamados/services/disputa_emissao.py:809-814` |
| Identidade do turno, jga6 | H6 e H8 verdes para carimbos atuais. BLOQUEIA 1 para a identidade alterada após emissão. `app/chamados/tests/test_guard_cross_meianoite.py:141-152,200-204` |

## 10. Frota e escopo

O diff fornecido alcança a guarda H e quatro arquivos de teste. O registro passa de dois J para um P, com B1 de duas para uma ocorrência. `app/chamados/services/disputa_emissao.py:786-824,888-891`; `app/ponto/tests/test_contract_no_batida_date.py:173`; `app/core/tests/test_medida_turno_do_par.py:267`.

A verificação independente dos hashes da cópia e da BASE ficou indisponível porque a cópia não contém metadados Git [nao verificado].

**X6 não foi fornecido.** Quantidade de chamados, colaboradores, competências, perguntas e minutos efetivamente alterados na frota [nao verificado].

A causa H fica bloqueada pela identidade mutável usada na decisão de cobrança. O retorno ao chat respeita o limite de uma volta do aval fornecido. `app/chamados/services/disputa_emissao.py:820`; `app/chamados/services/regularizacao_ext.py:157-162`.

Revisão entregue em texto, somente leitura.

## 23/12 04:21 · sessao f8ad779a71d9 · DIA-DA-BATIDA-JUIZ-UNICO · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 4 | proximo: DIFF das comps 10, 11 e 12 na sombra e opus final | onde: app/ponto/services/cartorio.py:1439

## 1. A regra e a bateria

| Caso | Piso pela regra | Conferência |
|---|---|---|
| G1. Diurno | D | Correto. `app/ponto/tests/test_pisos_adesao_f5.py:137` |
| G2. Noturno, entrada após meia-noite | D, dia do turno | Correto. `app/docs/LEIS.md:119`, `app/ponto/tests/test_pisos_adesao_f5.py:142` |
| G3. Entrada aberta | D, mesmo sem saída | Correto. `app/ponto/tests/test_pisos_adesao_f5.py:156` |
| G4. Saída sem entrada | D, quando reclamada pelo turno de D | Correto. `app/ponto/tests/test_pisos_adesao_f5.py:166` |
| G5. Primeira retratada | Dia da primeira viva, D+2 | Correto. `app/docs/LEIS.md:76`, `app/ponto/tests/test_pisos_adesao_f5.py:172` |
| G6. Ninguém bateu | Ausente, inclusive se todas foram retratadas | Correto. `app/ponto/tests/test_pisos_adesao_f5.py:179` |
| G7. Primeira marca sem reclamante, seguida de par da véspera | D+1 | Correto. `app/docs/CORTES.md:446`, `app/ponto/tests/test_pisos_adesao_f5.py:443` |
| G8. Virada da competência | 20/12, competência 12 | Correto. `app/docs/LEIS.md:125`, `app/ponto/tests/test_pisos_adesao_f5.py:200` |
| G9. Primeira marca após meia-noite junto à troca de vínculo | D, se reclamada pelo vínculo anterior | Caso combinado sem prova específica. [nao verificado] |
| G10. Troca de vínculo, pares 22–02 e 06–11 | D, com jornadas separadas | Correto. `app/docs/LEIS.md:155`, `app/ponto/tests/test_pisos_adesao_f5.py:210` |
| G11. Marca sem turno reclamante | Dia local da marca publicado pelo juiz | Correto. `app/ponto/tests/test_pisos_adesao_f5.py:230` |
| G12. Falha técnica | Exceção propagada pela porta de julgamento | Correto dentro do cartório. `app/ponto/tests/test_pisos_adesao_f5.py:237` |
| G13. Primeira marca fora da janela | Dia histórico da primeira marca | Correto. `app/ponto/tests/test_pisos_adesao_f5.py:248` |
| G14. Trabalho anterior à adesão | Pré-adoção | Correto. `app/ponto/tests/test_pisos_adesao_f5.py:254` |

## 2. Ordem do mapa

**Confirmada para a chamada de G.**

- A consulta histórica ordena por `colaborador_id, timestamp, pk`. `app/ponto/turnos.py:3176`
- O mapa nasce nessa ordem. O juiz substitui valores de chaves existentes, preservando sua posição. `app/ponto/turnos.py:3201,3119-3128`
- Reapresentação, evento, recorte e teto possuem argumentos próprios. G usa a chamada integral, sem esses argumentos. `app/ponto/turnos.py:3173-3197,3241-3247`, `app/ponto/services/cartorio.py:1439`

O piso seleciona corretamente a primeira PK apurável, inclusive quando seu dia é maior que o menor dia do mapa. `app/ponto/tests/test_pisos_adesao_f5.py:449-452`

## 3. Fonte única e leitores remanescentes

Cartório, supra-juiz e emissor retroativo usam `dia_das_batidas(c, None, None)` e o primeiro valor. O reconciliador da grade consome o mesmo carregador histórico em lote. `app/ponto/services/cartorio.py:1439-1440`, `app/ponto/management/commands/supra_juiz.py:110-115`, `app/ponto/management/commands/emitir_furo_retroativo.py:60-65`, `app/ponto/management/commands/reconciliar_grade.py:104-107`

O censo por AST e texto encontrou os quatro fornecimentos produtivos de `em_operacao_desde`. `app/ponto/services/cartorio.py:1517,1752`, `app/ponto/management/commands/supra_juiz.py:197`, `app/ponto/management/commands/emitir_furo_retroativo.py:110`

A antiga `data_de_adesao` conserva a data civil. Nenhum chamador produtivo identificado, inclusive mediante importação com apelido. Sua retirada pertence à E. `app/ponto/services/adesao.py:31-45`, `app/docs/CORTES.md:1200`

## 4. Segundo leitor de pré-adoção e retenção

**FILA 1 — estoque, relavratura e retenção.**

Antecipar o piso de P para D pode acender `PREVISTO_COM_DIA_INDEFINIDO` nos dias entre D inclusive e P exclusive, havendo célula de trabalho sem vínculo válido, previsto zero, dia passado, ausência de cobrança viva e ausência de cobertura integral. `app/ponto/supra_juiz.py:243-247,344,535-537`

O produtor real é o cartório, que carrega o cadastro e fornece o piso ao classificador. O protesto pode produzir veredito `indefinida` e motivo `espelho_indefinida` na retenção. `app/ponto/services/cartorio.py:1343-1346,1752`, `app/escala/models.py:1773,1927`, `app/folha/export.py:1418-1425,1478-1482`

O controle novo demonstra a mudança do classificador. Ele usa insumos sintéticos. O dado fornecido informa zero divergências de piso nas comps 11 e 12, em 601 pessoas. Colaborador real atingido pelo segundo ramo, mudança de retenção e estado efetivo do gravado [nao verificado]. `app/ponto/tests/test_pisos_adesao_f5.py:263-270`

## 5. Impressão e competência exportada

A FILA 1 possui produtor concreto. A impressão permanece igual quando somente o piso muda. Uma célula anteriormente julgada pode ser pulada antes da classificação. `app/ponto/services/cartorio.py:504-519,1657-1668,1682-1685`

A relavratura forçada existe no `processar_cartorio` e no comando de relavratura da janela. A passagem ordinária depende da mudança dos insumos impressos. `app/ponto/management/commands/processar_cartorio.py:69-71`, `app/ponto/management/commands/celula_veredito_velho.py:172-173`

**A proteção de exportada merece conferência no DIFF.** O cartório protege especificamente células fora do vínculo em competência fechada e atas sem par em competência entregue. Uma célula ordinária pode alcançar a lavratura existente. `app/ponto/services/cartorio.py:1313-1330,1637,1677-1685,2209-2239`

O fechamento mensal possui a guarda da 09/2026, com recusa das empresas efetivamente guardadas. Alteração financeira exportada atribuível a G [nao verificado]. `app/ponto/services/fechamento.py:39-53,862-864,1120-1145`

## 6. Custo

**FILA 2 — custo histórico fora dos cenários medidos.**

A leitura ocorre uma vez por passada do corpo. Existem até três passadas produtivas por julgamento, multiplicando a carga histórica. `app/ponto/services/cartorio.py:1130,1165,1222,1439`

- Cron diário, por colaborador com células passadas. `app/config/crons.py:671`, `app/ponto/management/commands/processar_cartorio.py:51-71`
- Vigia a cada dez minutos, por célula candidata. `app/config/crons.py:402`, `app/ponto/services/vigia_de_hora.py:183`
- Evento de batida, por dia afetado. `app/ponto/signals.py:113-114,168-171`

A carga pode acrescentar a consulta complementar de vínculos geradores. `app/escala/alimentacao.py:150-162`

O teto 225 está justificado na linha autorizada, com medição declarada de 223 → 225. Os selos passaram conforme x_5. Custo de tempo, memória e consultas dos lotes e cron [nao verificado]. `app/ponto/tests/test_selo_chokepoint_escrita.py:291,531-534`

## 7. Falha do juiz

**FILA 3 — alcance da prova de falha.**

No lote diário, o cartório adquire as travas, relê as células e consulta os insumos antes da nova leitura histórica. A primeira lavratura sucede essa leitura. A exceção aciona a saída da transação com rollback. `app/ponto/services/cartorio.py:1086-1130,1300-1440,1258-1285,1540`

Na porta unitária, o contexto transacional envolve o julgamento e a publicação da precedência. `app/ponto/services/cartorio.py:2509-2532`

No evento completo de batida, entretanto:

- A própria batida já foi criada. `app/ponto/registro_batida.py:223-229`
- O signal do núcleo pode ter materializado turnos. `app/ponto/signals.py:19-48`, `app/ponto/nucleo.py:61-70`
- A falha do cartório é registrada pela fronteira best-effort. `app/ponto/signals.py:97-114`, `app/core/observ.py:86-91`

Essa fronteira é anterior à cura e está expressamente amparada pela L-030. O G12 prova a falha sem lavratura na porta unitária. Falha injetada numa segunda passada ou num segundo dia do mesmo evento, com conferência de todo o gravado, [nao verificado]. `app/docs/LEIS.md:78`, `app/ponto/tests/test_selo_engolir_conta.py:78-85`, `app/ponto/tests/test_pisos_adesao_f5.py:237-246`

## 8. Dublês, catracas e certificação

**FILA 4 — lacunas da certificação.**

Nenhuma asserção removida foi identificada em x_1. Os dublês passam a representar a nova resposta do juiz. `app/chamados/tests/test_o66_classe_c_memoria.py:110`, `app/ponto/tests/test_ausencia_ata_dispensa.py:149`

A catraca civil perdeu somente o J curado. A catraca B1 baixou de 2 para 1 e conserva a igualdade estrita. `app/ponto/tests/test_contract_no_batida_date.py:319,429-435`, `app/core/tests/test_medida_turno_do_par.py:296,551-557`

Os seis mutantes de x_5 possuem falhas comportamentais específicas, ainda que alguns também tenham falhas de importação ou de teto. Suas provas correspondem às asserções de G2–G8, G12, G13 e G7. `app/ponto/tests/test_pisos_adesao_f5.py:142-208,237-252,449-452`

Lacunas:

- G9 combinado, alteração da primeira marca durante a leitura e falha em passadas posteriores [nao verificado].
- Relavratura ordinária com impressão antiga e mudança efetiva de retenção [nao verificado].
- A inteira de x_5 rodou em `924aa2aa5`, com dois vermelhos posteriormente curados pelos recortes G2 e G3. Inteira executada no hash final [nao verificado].

## 9. Classes de reprovação

| Classe | Veredito |
|---|---|
| Segundo juiz | Nenhum introduzido. `app/ponto/services/cartorio.py:1438-1440` |
| Segundo escritor | Lavratura existente. `app/ponto/services/cartorio.py:2209,2238` |
| Relógio | Nenhuma leitura nova de relógio no piso. `app/ponto/services/cartorio.py:1439` |
| Derivação paralela | Eliminada no sítio de G. `app/ponto/services/cartorio.py:1439-1440` |
| Selo sem mordida | M1–M6 apresentam falhas específicas em x_5. `app/ponto/tests/test_pisos_adesao_f5.py:142-270,443-452` |
| Fallback | Histórico vazio tratado pelo mapa. `app/ponto/services/cartorio.py:1440` |
| Except que engula | Nenhum novo no diff. Fronteira preexistente registrada na FILA 3. `app/ponto/signals.py:102` |
| Campo com dois significados | Piso permanece dia de adesão publicado pelo juiz. `app/ponto/services/cartorio.py:1440,1752` |

**Conclusão:** a troca da fonte está correta. As quatro filas tratam do alcance da relavratura, custo histórico, prova de falha e cobertura da certificação. Nenhum defeito novo bloqueante demonstrado pelo código e pelo dado fornecido. `app/ponto/services/cartorio.py:1438-1440`

Identidade Git da cópia [nao verificado]. Nenhum arquivo criado, editado ou apagado. Uma janela de leitura excedeu o limite solicitado em `app/ponto/services/cartorio.py:1290-1442`.

## 23/12 04:21 · sessao b0e52054b6cb · SELOS-LENTOS-CENSO-300 · leitura · origem=Code

RESUMO: achado | bloqueia 0 | fila 1 | proximo: medir volta com entrada ja certificada | onde: bin/tests/test_censo_antes_da_vaga.sh:192

### 1. Condições para aceitar a prova

- Ocasião `intermediaria` e raiz correspondente ao repositório Git. (`bin/tests/test_censo_antes_da_vaga.sh:336-347`)
- `main` válida, diretório `logs` presente e versão atual do selo encontrada no histórico de `main`. (`bin/tests/test_censo_antes_da_vaga.sh:270-283`)
- Pouso colhido no `RELATO.md` de `main`, com `r.rc` verde, SHA completo, `deploy ok` e referências ao commit concordantes. (`bin/tests/test_censo_antes_da_vaga.sh:284-321`)
- Na mesma obra, procura recibos `.log` e `.out` diretamente nas etapas `host*`, `inteira*` ou `pouso*`, cujo `r.rc` esteja verde. (`bin/tests/test_censo_antes_da_vaga.sh:222-250`)
- Recibo de host com uma única linha integral de 168 mutantes executados e mortos, SHA válido e contagem verde correspondente a todos os selos da árvore certificada. (`bin/tests/test_censo_antes_da_vaga.sh:252-267`)
- Recibo Django `CERTIFICA` com `rc=0 oom=0`. As árvores certificadas pelo host e pelo Django devem coincidir com a do pouso em caminhos, blobs e modos, excetuando `app/docs/**`. (`bin/tests/test_censo_antes_da_vaga.sh:230-235,323-332`)
- Seleciona o primeiro pouso certificado encontrado na ordem do histórico de `main`. Depois compara a entrada da candidata com esse pouso. (`bin/tests/test_censo_antes_da_vaga.sh:311-344`)
- Exige igualdade byte a byte dos 17 arquivos de `ENTRADAS`, todos regulares. Recusa variáveis de ambiente interferentes, módulos concorrentes, caches suspeitos e módulos Python novos nos diretórios examinados, mesmo fora de `ENTRADAS`. (`bin/tests/test_censo_antes_da_vaga.sh:133-141,167-220`)

### 2. O que falhou na a16d

**O principal candidato é `bin/registro_job.py`.** O diff apresenta 940 linhas acrescentadas nesse arquivo. Caso ele esteja ausente da árvore certificada, a guarda de módulo novo recusa a prova. (`x_2_medidas.txt:10`, `bin/tests/test_censo_antes_da_vaga.sh:192-195`)

Dos arquivos de `bin/` alterados que o anexo lista, nenhum pertence diretamente a `ENTRADAS`. (`x_2_medidas.txt:8-16`, `bin/tests/test_censo_antes_da_vaga.sh:133-141`)

Sobra outro candidato. A existência de um certificado integral utilizável da p4 ainda está [nao verificado]. O x_1 comprova a linha dos mutantes do host, mas faltam os recibos completos e a comparação das árvores. (`x_1_recibos.txt:7`, `bin/tests/test_censo_antes_da_vaga.sh:252-332`)

Uma linha, executada na raiz da a16d sob o mesmo ambiente de leitura do selo, distingue os dois casos usando as próprias funções existentes:

```bash
python3 -I -c 'from pathlib import Path; r=Path.cwd().resolve(); n={"__name__":"sonda"}; exec("\n".join((r/"bin/tests/test_censo_antes_da_vaga.sh").read_text().splitlines()[123:414]),n); s=n["certificado"](r); print(s or "sem certificado", n["entradas_iguais"](r,s) if s else None, n["git"](r,"ls-tree",s,"--","bin/registro_job.py") if s else None)'
```

(`bin/tests/test_censo_antes_da_vaga.sh:270,336`)

### 3. Esperado ou defeito?

Se confirmado o módulo novo ausente do certificado, **é esperado**. Existe inclusive caso negativo para essa guarda. (`bin/tests/test_censo_antes_da_vaga.sh:531-532,838-839`)

A prova casaria numa volta intermediária que alterasse, por exemplo, um documento de `app/docs/`, preservando as entradas certificadas e as condições de importação. (`bin/suite_impacto.py:199-218`, `bin/tests/test_censo_antes_da_vaga.sh:167-220`)

O x_1 ainda não demonstra um casamento real em produção. Todas as dispensas exibem `bbbb…`, precisamente o SHA artificial usado pelo teste de propagação da ocasião. A origem de cada uma dessas linhas permanece [nao verificado]. (`x_1_recibos.txt:2-4,9`, `bin/tests/test_suite_impacto.py:15,710-725`)

### 4. Tempo

Dos 251 s, a parcela dos mutantes e a parcela restante estão ambas [nao verificado]. O anexo só fornece o tempo agregado. (`x_2_medidas.txt:4-6`)

A prova elimina a execução dos 168 mutantes, mantendo o porteiro, as oito famílias de origem e as oito de controle. Há quatro lotes paralelos. (`bin/tests/test_censo_antes_da_vaga.sh:33-34,943-953,3030-3076`)

Para atingir o teto de 200 s, são necessários pelo menos 51 s de economia líquida. Se a prova proporciona essa economia, [nao verificado].

### 5. Passo único

**0 linhas de código.** Medir o selo numa volta intermediária com entrada certificada preservada, VM livre, exigindo SHA real em `prova=`, `mutantes_por_prova=168` e tempo ≤ 200 s. (`bin/tests/test_censo_antes_da_vaga.sh:336-344,395-399`, `x_2_medidas.txt:4-6`)

Com os dados atuais, uma cura de código ainda carece de caso vermelho demonstrado. [nao verificado]

## 23/12 04:19 · sessao f6cde92b6a4b · DIA-DA-BATIDA-JUIZ-UNICO · sonda · origem=Code

RESUMO: achado | proximo: conferir marcas e lavratura diária com DP | onde: app/ponto/motor_calculo_v2.py:2798-2849

**1. col297 — 21/09, comp 10.** Os 1.040,11 minutos juntam dois turnos que a própria sonda distingue:

- `turno dia 2026-09-21 E 06:56:07 S 23:15:33` — 979,43 min.
- `turno dia 2026-09-22 E 01:56:08 S 02:56:49` — 60,68 min.

Pela L-085, pertencem a dias distintos. As marcas das 06:56 e 23:15 sugerem papéis invertidos perante o horário cadastrado 23h–07h. O devido real permanece [nao verificado]. `app/docs/LEIS.md:119,121,138`

**2. col1109 — 19/12, comp 12.** Há **373,42 minutos brutos** sustentados pelo turno da sonda `E 00:55:22 S 07:08:47`. É uma jornada distinta da anterior, que terminou às 19:16 de 18/12. A marca intermediária `186145 S 01:58:26` deixa a pausa indefinida. O líquido devido depende dessa confirmação. `app/docs/LEIS.md:79,119,155`

**3. col369 — 07/12, comp 12.** São **291,28 minutos confirmados** pelo turno `E 22:07:00 S 02:58:17`. A cópia estende a contagem até 04:55:04, incluindo 116,78 minutos. A sonda apresenta essa última marca como saída órfã. Se 04:10:06–04:55:04 for trabalho confirmado pelo DP, o dia alcança 336,25 minutos, descontada a pausa. Os 408,10 minutos integrais permanecem [nao verificado]. `app/docs/LEIS.md:121,138,158`

**4. col155 — comp 10.** Confirmado, diferença de **zero minuto**. O `x_1 COMP 10 col155` informa `inconsistencias 5->4 | dias igual`. O gravado da sonda registra oito inconsistências.

**5. Causa comum.** As três ocorrências são no primeiro dia de uma vigência:

| Pessoa | Vínculo iniciado | Véspera |
|---|---|---|
| col297 | 1457, 21/09 | Folga, marcos nulos |
| col1109 | 1766, 19/12 | Sem vínculo ou célula apresentados |
| col369 | 1723, 07/12 | Folga, marcos nulos |

Fonte: linhas `vinculo` e `celula` da sonda.

O fechamento inclui a véspera na fatia. O motor pode herdar o dia anterior quando o intervalo entre períodos é de até seis horas e descarta jornadas atribuídas fora da vigência. O O85 considera o dia já coberto. Isso explica o mecanismo de perda. O percurso exato de cada par permanece [nao verificado]. `app/ponto/services/fechamento.py:319-335,400-424,1044-1048` · `app/ponto/motor_calculo_v2.py:2798-2851`

**Gravado já paga?** Nos três casos, [nao verificado]. A sonda fornece totais mensais, sem a lavratura financeira individual desses dias. Em col297, inclusive, o gravado é 200,15 h contra 198,31 h do HOJE no DIFF. `app/ponto/services/diff_frota.py:111-118` · `app/ponto/services/dia_pago.py:977-1004`

**6. Saída existente sem obra.**

- **Batida errada:** regularização E/S pelo Flip, com trilha e reapuração. `app/ponto/views.py:3492-3503` · `app/ponto/registro_batida.py:373-388`
- **Vigência errada:** correção pelo cadastro do vínculo, com regeneração das células. Especialmente pertinente ao col1109, cuja sonda mostra trabalho anterior ao início cadastrado. `app/colaboradores/services/vinculo.py:347-374`
- **Diferença residual:** Pauta DP ancorada no dia para acerto financeiro. `app/pautas/services.py:176-212`

O abono cobre ausência justificada pelo previsto. O pagamento dos minutos residuais pelo sistema atual, após essas regularizações, permanece [nao verificado]. `app/ponto/motor_calculo_v2.py:3034-3050`

## 23/12 04:19 · sessao c131af2da705 · DIA-FILA-ABANDONO-COMPETENCIA · leitura · origem=Code

RESUMO: achado | proximo: encerrar | onde: app/ponto/management/commands/marcar_abandono_provisorio.py:95

## (1) O sistema erra para a classe?

**Sim.** O comando vigente pula a consulta de competência entregue para os dias que já alcançava anteriormente, permitindo criar ou reabrir faltas nesses dias. `app/ponto/management/commands/marcar_abandono_provisorio.py:95-112`.

- **Cron:** fora do pipeline, classificado como ação de RH sob ordem. `app/config/crons.py:825,1520`.
- **Tela e outros comandos:** nenhum chamador identificado no censo do código. Chamadores indiretos em produção [nao verificado].
- **Trilha:** a criação registra o ator `sistema_bot` e a descrição `[ABANDONO_PROVISORIO]`. A trilha é consequência da execução. `app/ponto/management/commands/marcar_abandono_provisorio.py:34-39,104-112`; `app/ponto/services/ausencia.py:753-767`.
- **Execuções efetivas em produção:** [nao verificado].

## (2) Quanto afeta?

| Medição | Resultado | Fonte |
|---|---|---|
| Fronteira do apply, 16/12 | 152 linhas, 9 colabs | `app/docs/BACKLOG.md:3389` |
| Varredura | 543 colabs, 259 candidatos, 21,7 segundos | `app/docs/BACKLOG.md:3389` |
| Simulação do comando | **2.045 dias em competências entregues, 60 colabs**, sem gravação | `app/docs/RELATO.md:2585,2663` |

A classe ampla ultrapassa o limite de 10 colabs previsto no LACO-MEDE-IMPACTO. A redução automática por baixo impacto não se aplica. `CLAUDE.md:250-253`.

Faltam medir dias e minutos por competência, estratificação pela causa, sobreposição das populações, dinheiro errado efetivamente exportado e contenção atual das transações. [nao verificado]. `CLAUDE.md:263-269`.

## (3) Cabe na saída existente?

**Sim.** Manter o comando sob ordem, exigir conferência das competências antes de qualquer `--apply`, evitar sua execução durante a geração do TXT e encaminhar a lista ao DP. Essa saída já está registrada. `app/docs/BACKLOG.md:1946,3389`.

O tratamento individual pela porta do admin permanece disponível, conforme decisão já registrada para esta obra. `app/docs/RELATO.md:2668`.

## (4) Menor cura, caso autorizada

**Sim.** Adquirir o tipo em `FOR SHARE` depois de `trava_na_ordem`, invalidar o cache e consultar `em_aberto_permitido('falta')` sob essa trava, antes inclusive de derivar os fins das rejeitadas e consultar K6. `app/ponto/services/ausencia.py:91-103,2041`; `app/ponto/management/commands/marcar_abandono_provisorio.py:101,130-141` (ab4, anexos fornecidos).

### Ordem das travas explícitas

| Caminho | Ordem |
|---|---|
| Porta de ausência | Empresa (`FOR NO KEY UPDATE`) → Colaborador (`FOR NO KEY UPDATE`) → Ausência existente (`FOR UPDATE`) → Tipo (`FOR SHARE`). `app/folha/export.py:601-619`; `app/chamados/models.py:3283-3306`; `app/ponto/services/ausencia.py:503,540-564` |
| Comando ab4 | Tipo (`FOR UPDATE`) → todas as Empresas em ordem crescente → todos os Colaboradores em ordem crescente → porta de ausência. `app/ponto/management/commands/marcar_abandono_provisorio.py:44-45,97-101,141` (ab4) |
| Cura condicional | Todas as Empresas → todos os Colaboradores → Tipo (`FOR SHARE`) → releitura do catálogo → K6 → porta de ausência, com retomada das travas já adquiridas. Mesmas referências acima. |

Quando a porta recebe o Colaborador já travado, evita pedir Empresa posteriormente. `app/ponto/services/ausencia.py:115-125`.

### Outros ciclos

- **Fechamento:** Empresa → Colaborador → FechamentoMensal. `app/ponto/services/fechamento.py:786-797,1129-1146,1204-1208`.
- **TXT:** Empresa antes das consultas e processamento do lote. `app/folha/views.py:198-206,237-243`.
- **Justificativa:** Empresa → Colaborador → Disputa → Chamado → Justificativa. Há riscos concorrentes preexistentes documentados na própria porta. `app/ponto/services/justificativa.py:291-326,367-369`; `app/chamados/models.py:3243-3256`.
- **Batida:** revisão humana segue Empresa → Colaborador → Batida. Anotação e exclusão seguem Colaborador → Batida. `app/ponto/services/flip_batida.py:21-33`; `app/ponto/registro_batida.py:346-348,433-435`.
- **Cartório:** respeita Empresa → Colaborador e adia a lavra quando a aquisição de Empresa inverteria a ordem. `app/ponto/services/cartorio.py:1064-1102,2454-2481`.

Nenhum ciclo adicional relacionado à trava corrigida do tipo foi identificado nesses caminhos. A comprovação concorrente permanece [nao verificado].

O RED devido, caso a cura prossiga, seria o de duas conexões descrito em x_1, acompanhado da inversão do teste que hoje sela a ordem errada e da asserção de releitura do catálogo após a trava. `app/ponto/tests/test_lost_update_ausencia_c5.py:140-189`; `app/ponto/tests/test_abandono_nucleo.py:424-449` (ab4). Execução [nao verificado].

## (5) Teto e decisão

**DECIDIDO PELA LEI ENTRADA-DE-OBRA (3)(5): encerrar sem pouso | contestavel.** [nao verificado]

O item (3) determina a adoção da saída existente quando suficiente. O item (5) exige teto escrito, e o item (6) estende essa revisão às obras vivas. Criar agora uma volta adicional sem teto contratual carece de autorização. `CLAUDE.md:270-289`; `app/docs/CORTES.md:972`.

Há precedente de encerramento sem pouso pela mesma combinação dos itens (3) e (5), na REABRIR-QUESTIONARIO-DESTRUTIVO. `app/docs/RELATO.md:992`.

**Destino:** lista ao DP, restrição operacional do comando e encerramento da obra sem pousar a ab4. A regressão concorrente impede seu pouso pelo PRINCÍPIO. `app/docs/BACKLOG.md:1946,3389`; `CLAUDE.md:166-174,270-283`.

## 23/12 04:19 · sessao b338211bb294 · - · - · origem=Ronald (tmux)

A cura condicional é coerente com a ordem existente.

- **Porta de ausência:** Empresa → Colaborador (`FOR NO KEY UPDATE`) → Ausência existente (`FOR UPDATE`) → TipoAusencia (`FOR SHARE`). `app/folha/export.py:601-619`, `app/chamados/models.py:3301-3306`, `app/ponto/services/ausencia.py:115-125,503,540-564,91-103`.
- **Comando ab4:** tipo (`FOR UPDATE`) → empresas por PK → colaboradores por PK → porta. `x_1_laudo_final.md`, comando nas linhas 44-45,97-101,141.
- **Cura:** empresas por PK → colaboradores por PK → tipo em `FOR SHARE` → invalidar cache e consultar `em_aberto_permitido` → calcular os fins e consultar K6 → porta. A edição cadastral toma `FOR UPDATE` e apenas lê as referências de ausência. `app/ponto/services/ausencia.py:2041-2054`.
- A reabertura retoma as travas já adquiridas sobre os donos e a própria ausência. `app/ponto/services/ausencia.py:604-605,1549-1554,369-379,128-142`.

Nenhum ciclo adicional envolvendo a trava corrigida foi identificado nos caminhos examinados:

- Fechamento: Empresa → Colaborador → FechamentoMensal. `app/ponto/services/fechamento.py:1129-1146,1204-1208`.
- TXT: Empresa antes da leitura e aprovação do mensal. `app/folha/views.py:163,203-206,237-243`.
- Justificativa humana: Empresa → Colaborador → Disputa → Chamado → Justificativa. A documentação registra possíveis ciclos preexistentes em outros caminhos da justificativa. `app/ponto/services/justificativa.py:291-297,306-326,367-369`.
- Revisão humana de batida: Empresa → Colaborador → Batida. `app/ponto/services/flip_batida.py:21-33`. Fechamento por evento após commit. `app/ponto/services/fechamento.py:2393-2396`.
- Cartório adia a lavra que exige Empresa quando o Colaborador já está travado sem ela. `app/ponto/services/cartorio.py:2454-2481,2539-2543`.

Execução concorrente, contenção efetiva e exaustividade dos caminhos indiretos [nao verificado].

## 23/12 04:18 · sessao 08ea76607000 · - · - · origem=Ronald (tmux)

**(1)** Há defeito no comando vigente. Os dias do alcance antigo pulam K6 e chegam à porta de ausência, mesmo em competência entregue. `app/ponto/management/commands/marcar_abandono_provisorio.py:95-112`. O comando está fora do cron, como ação de RH sob ordem. `app/config/crons.py:825,1520`. O censo literal encontrou referências em comentários e testes. Nenhum chamador de tela ou outro comando foi identificado. Execuções efetivas em produção [nao verificado].

A trilha é consequência da criação, com ator `sistema_bot`. `app/ponto/management/commands/marcar_abandono_provisorio.py:34-39,104-112` e `app/ponto/services/ausencia.py:753-767,780-789`.

**(2)** São duas medidas distintas.

- 152 linhas de 9 colaboradores, 543 colaboradores varridos, 259 candidatos e 21,7 segundos, em 16/12. `app/docs/BACKLOG.md:3389`.
- 2.045 dias em competências entregues, 60 colaboradores, caso o `--apply` fosse executado naquela fotografia. Simulação sem gravação. `app/docs/RELATO.md:2585,2663`.

Faltam a distribuição por competência, os minutos, dinheiro efetivamente afetado, sobreposição das populações, duração atual e espera efetiva por TXT [nao verificado]. `CLAUDE.md:250-269`.

**(3)** Cabe encerrar sem pouso, mantendo a restrição operacional e encaminhando a lista ao DP. Essa saída já está registrada em `app/docs/BACKLOG.md:1946,3389`. A lei manda aplicar saída existente quando suficiente, e o contrato sem teto impede nova abertura. `CLAUDE.md:270-283`.

## 23/12 04:17 · sessao 012a274746e1 · - · - · origem=Ronald (tmux)

**DECIDIDO PELA LEI ENTRADA-DE-OBRA (3)(5): encerrar sem pouso | contestável.** `CLAUDE.md:271-289`. [nao verificado]

- A sonda da classe mediu **60 colaboradores e 2.045 dias** que seriam lançados em competências entregues, em simulação sem gravação. Os 9 colaboradores e 152 linhas pertencem à medição da fronteira transacional do `--apply`. `app/docs/RELATO.md:2663`; `app/docs/BACKLOG.md:3389`.
- A redução automática por impacto inferior a 10 colaboradores não se aplica à classe ampla. `CLAUDE.md:250-253`.
- Cabe manter o comando sob ordem, exigir conferência das competências e encaminhar a lista ao DP pelas saídas existentes. `app/docs/BACKLOG.md:1946,3389`; `app/docs/RELATO.md:2668`.
- Sem teto contratual, uma volta adicional carece de autorização pelo item (5), cuja revisão alcança obras vivas pelo item (6). `CLAUDE.md:277-289`; `app/docs/CORTES.md:972`.
- A regressão da ab4 bloqueia seu pouso pelo PRINCÍPIO. O encerramento sem pouso respeita esse portão. `CLAUDE.md:166-174`. [nao verificado]

Impacto por competência, minutos, dinheiro efetivamente exportado errado e execução real do command [nao verificado].

## 23/12 03:09 · sessao 3de17a18d8b8 · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

RESUMO: achado | proximo: sessao rodar RED, mutantes, suite e sonda na sombra | onde: app/chamados/services/disputa_emissao.py:786

## 1. Cura construída

A fábrica lê `data_turno` e `cross_meianoite` do juiz, confronta o carimbo pela `chave_do_turno`, conserva a cobrança diante de aberto concorrente e reconhece a fonte histórica única de `saida_sem_entrada`. Uma carga de turnos e teto de 26 horas. `app/chamados/services/disputa_emissao.py:786-824,890`.

LEI-AKITA juizes novos=0 | padrao=Single Source of Truth | autoridade C12: `app/core/juizes.py:306`.

except/fallback novos no diff: 0, esperado 0. `app/chamados/services/disputa_emissao.py:786-824`.

**Catracas medidas na cópia**

| Medida | BASE | Cópia |
|---|---:|---:|
| Dívida J | 28 | 26 |
| Funções B1 | 44 | 44 |
| Derivações de dia, incluindo nomeadas | 98 | 97 |

A projeção civil remanescente recebeu registro P pela identificação da fonte legada. Quatro verificações puras das catracas executadas com sucesso. `app/ponto/tests/test_contract_no_batida_date.py:173,408,429`; `app/core/tests/test_medida_turno_do_par.py:209,267,499,525,555`.

## 2. RED-CERTO

V = `turno_fechado_na_virada`. R = `None`, cobrança regularizável.

Resultados abaixo conferidos em memória com as funções reais de BASE e cura, alimentadas por turnos de teste. Execução das fixtures com banco [nao verificado]. [nao verificado]

| Caso | BASE | Regra | Asserção no teste | [nao verificado]
|---|---|---|---|
| H1 | V | V | `test_guard_cross_meianoite.py:114` |
| H2 | R | V — 468 min em D | `test_guard_cross_meianoite.py:118` |
| H3 | R | R | `test_guard_cross_meianoite.py:123` |
| H4 | R | R | `test_guard_cross_meianoite.py:128` |
| H5 | V | R | `test_guard_cross_meianoite.py:134` |
| H5 sem carimbo | V | R | `test_guard_cross_meianoite.py:139` |
| H6 | R | R — mata M2 | `test_guard_cross_meianoite.py:143` |
| H7 | R | R | `test_guard_cross_meianoite.py:147` |
| H8 | R | V para o fechado, R para o aberto | `test_guard_cross_meianoite.py:151-152` |
| H9 | V | V | `test_guard_cross_meianoite.py:157-158` |
| H10 | V | R | `test_guard_cross_meianoite.py:166` |
| H10 duas fontes | V | R | `test_guard_cross_meianoite.py:176` |
| H11 | R | V, competência 12 | `test_guard_cross_meianoite.py:185-186` |
| H12 | V | R | `test_guard_cross_meianoite.py:196-198` |
| H13 | V | R | `test_guard_cross_meianoite.py:204` |
| H14 | False | False | `test_cross_meianoite_nucleo.py:36` |
| H15 | False | False | `test_cross_meianoite_nucleo.py:52` |
| H16 | Precedência preservada por inspeção | Idem | `test_guard_cross_meianoite.py:206-221` |
| H17 | R acima de 26h | R acima de 26h, V no limite | `test_guard_cross_meianoite.py:229-233` |

H2, H5, H6, H8, H10, H11, H12 e H13 entram pela fábrica real. As fixtures gravam batidas e chamados sem disparar a relavra por pós-save. `app/chamados/tests/test_guard_cross_meianoite.py:28-48,116-204`.

As asserções antigas foram preservadas. As chamadas diretas do núcleo foram adaptadas à nova assinatura. Na reconstrução do RED sobre a BASE, os controles diretos usam a assinatura da BASE. `app/chamados/tests/test_cross_meianoite_nucleo.py:31-61`.

## 3. Mutantes

Patches independentes sobre a função da cópia em `app/chamados/services/disputa_emissao.py`. Todos os patches foram conferidos sintaticamente. Morte por asserção na suíte [nao verificado].

**M1 — voltar às datas civis.** H2 e H11 esperam V e receberão R.

```diff
@@ -821,3 +821,5 @@
             continue
-        if t.data_turno == dref or (len(fontes_legadas) == 1 and t is fontes_legadas[0]):
+        de = _tz.localtime(t.entrada.timestamp).date()
+        ds = _tz.localtime(t.saida.timestamp).date()
+        if (de != ds and dref in (de, ds)) or (len(fontes_legadas) == 1 and t is fontes_legadas[0]):
             return True
```

**M2 — apenas dia julgado e virada.** H6, linha 143, espera R e receberá V.

```diff
@@ -791,3 +791,2 @@
     import datetime as _d
-    from django.utils import timezone as _tz
     try:
@@ -804,12 +803,2 @@
                              dref - _d.timedelta(days=2), dref + _d.timedelta(days=3))
-    chave = chave_do_turno(chamado)
-    if chave is None and any(t.data_turno == dref and (
-            t.aberto or (motivo == 'saida_sem_entrada' and t.entrada is None)) for t in turnos):
-        return False
-    # O acervo legado de saida_sem_entrada pode ter guardado o dia fisico da
-    # saida. A fonte historica precisa ser unica, inclusive entre saidas orfas.
-    fontes_legadas = []
-    if motivo == 'saida_sem_entrada':
-        fontes_legadas = [t for t in turnos if t.saida is not None
-                          and _tz.localtime(t.saida.timestamp).date() == dref]
     for t in turnos:
@@ -819,5 +808,3 @@
             continue
-        if chave is not None and chave_do_turno(entrada_timestamp=t.entrada.timestamp) != chave:
-            continue
-        if t.data_turno == dref or (len(fontes_legadas) == 1 and t is fontes_legadas[0]):
+        if t.data_turno == dref:
             return True
```

**M3 — retirar proteção do aberto sem carimbo.** H7, linha 147, espera R e receberá V.

```diff
@@ -806,3 +806,3 @@
     if chave is None and any(t.data_turno == dref and (
-            t.aberto or (motivo == 'saida_sem_entrada' and t.entrada is None)) for t in turnos):
+            motivo == 'saida_sem_entrada' and t.entrada is None) for t in turnos):
         return False
```

**M4 — qualquer fechado responde pelo carimbo.** H6, linha 143, e H8, linha 152, esperam R e receberão V.

```diff
@@ -818,4 +818,2 @@
         if (t.saida.timestamp - t.entrada.timestamp) > _d.timedelta(hours=26):
-            continue
-        if chave is not None and chave_do_turno(entrada_timestamp=t.entrada.timestamp) != chave:
             continue
```

**M5 — legado para qualquer motivo.** H5 sem carimbo, linha 139, espera R e receberá V.

```diff
@@ -811,3 +811,3 @@
     fontes_legadas = []
-    if motivo == 'saida_sem_entrada':
+    if True:
         fontes_legadas = [t for t in turnos if t.saida is not None
```

**M6 — eliminar legado.** H9, linha 157, espera V e receberá R.

```diff
@@ -791,3 +791,2 @@
     import datetime as _d
-    from django.utils import timezone as _tz
     try:
@@ -808,8 +807,2 @@
         return False
-    # O acervo legado de saida_sem_entrada pode ter guardado o dia fisico da
-    # saida. A fonte historica precisa ser unica, inclusive entre saidas orfas.
-    fontes_legadas = []
-    if motivo == 'saida_sem_entrada':
-        fontes_legadas = [t for t in turnos if t.saida is not None
-                          and _tz.localtime(t.saida.timestamp).date() == dref]
     for t in turnos:
@@ -821,3 +814,3 @@
             continue
-        if t.data_turno == dref or (len(fontes_legadas) == 1 and t is fontes_legadas[0]):
+        if t.data_turno == dref:
             return True
```

**M7 — marca desconhecida absolve.** H13, linha 204, espera R e receberá V.

```diff
@@ -805,2 +805,5 @@
     chave = chave_do_turno(chamado)
+    if chave is not None and not any(t.entrada is not None and
+            chave_do_turno(entrada_timestamp=t.entrada.timestamp) == chave for t in turnos):
+        chave = None
     if chave is None and any(t.data_turno == dref and (
```

**M8 — retirar teto.** H17, linha 229, espera R e receberá V.

```diff
@@ -816,4 +816,2 @@
         if t.aberto or t.entrada is None or t.saida is None or not t.cross_meianoite:
-            continue
-        if (t.saida.timestamp - t.entrada.timestamp) > _d.timedelta(hours=26):
             continue
```

## 4. Quem-mais-lê

- Repasse e suas guardas — `app/chamados/services/disputa_emissao.py:1201,1228`.
- Causa e dono — `app/chamados/services/pergunta_no_app.py:39,186`.
- Admin, modal e fio — `app/chamados/services/acoes_disputa.py:249`; `app/chamados/views.py:927`; `app/chamados/services/fio.py:744,799`.
- Alertas e ausências — `app/ponto/management/commands/processar_alertas_turno.py:382`; `app/ponto/management/commands/processar_alertas_avancados.py:189`; `app/ponto/management/commands/detectar_ausencias.py:815`.
- Escritores existentes — `app/chamados/services/disputa_emissao.py:947,1224,1263`.

Varredura dos dublês realizada. Nenhuma incompatibilidade externa identificada estaticamente. Os dublês da fábrica conservam sua assinatura pública, inclusive `app/chamados/tests/test_e1_v9.py:439` e `app/ponto/tests/test_atela_pergunta_sem_par.py:642`. Compatibilidade na suíte [nao verificado].

## 5. Sonda somente leitura

Para executar nas duas árvores da sombra. Universo e classificação pelas fontes existentes em `app/chamados/catalogo/motor.py:24`, `app/chamados/models.py:4624-4643` e `app/chamados/juizes.py:90,2651`.

```python
import json
import logging

from django_tenants.utils import schema_context
from chamados.catalogo.motor import VIVOS
from chamados.juizes import dia_do_fato, competencia_do_chamado
from chamados.models import (
    ChamadoColaborador,
    MAPA_CATEGORIA_PARA_MOTIVO_DISPUTA,
    MAPA_SUBCATEGORIA_PARA_MOTIVO_DISPUTA,
)
from chamados.services.disputa_emissao import motivo_fora_da_fabrica

logging.disable(logging.CRITICAL)

with schema_context('juliani'):
    chamados = (
        ChamadoColaborador.objects.filter(status_local__in=VIVOS)
        .select_related('colaborador__empresa', 'celula')
        .order_by('pk')
    )
    for ch in chamados.iterator(chunk_size=200):
        cat = (ch.categoria or '').lower().strip()
        sub = (ch.subcategoria or '').lower().strip()
        motivo = (
            MAPA_CATEGORIA_PARA_MOTIVO_DISPUTA.get(cat)
            or MAPA_SUBCATEGORIA_PARA_MOTIVO_DISPUTA.get(sub)
        )
        if motivo not in ('orfao_14h', 'saida_sem_entrada'):
            continue
        dia = dia_do_fato(ch)
        comp = competencia_do_chamado(ch)
        print(json.dumps({
            'colab': f'col{ch.colaborador_id:03d}',
            'chamado': ch.pk,
            'dia_do_fato': dia.isoformat() if dia else None,
            'competencia': f'{comp.ano:04d}-{comp.mes:02d}' if comp else None,
            'retorno': motivo_fora_da_fabrica(ch),
        }))

print('FIM')
```

## 6. Pendências da sessão

RED com banco, morte dos oito mutantes, Ruff, suíte inteira, repercussão da O121 e quantidade de colaboradores afetados [nao verificado]. [nao verificado]

Construção entregue para certificação pelo Code e opus verificador, conforme L-126. `app/docs/LEIS.md:148`.

## 23/12 02:52 · sessao 7b7d03d0bfb4 · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

RESUMO: verde | proximo: certificacao pelo Code e opus | onde: app/core/tests/test_medida_turno_do_par.py:296

- Baixa registrada em B1, de 2 para 1. Única diferença no censo.
- Medidos: pareadores=9, derivações=47, A1=6, A2=15, B1=44, B2=165, nomeados=3, ocorrências de derivação=97. `app/core/medida_turno_do_par.py:335`
- RED reproduzido antes da alteração. Mutante: restaurar a contagem 2, reproduzindo a falha de igualdade. `app/core/tests/test_medida_turno_do_par.py:552`
- Quatro testes puros passaram após a alteração. Diff restrito à linha 296, com asserções preservadas. Suite inteira [nao verificado]. [nao verificado]

LEI-AKITA: origem=app/ponto/services/cartorio.py:1439, testemunha=app/core/medida_turno_do_par.py:335, RED=app/core/tests/test_medida_turno_do_par.py:555, juizes novos=0, padrao=Single Source of Truth

except/fallback novos no diff: 0, esperado 0. `app/core/tests/test_medida_turno_do_par.py:296`

## 23/12 02:44 · sessao 992c3c5096d6 · DIA-DA-BATIDA-JUIZ-UNICO · censo · origem=Code

RESUMO: achado | proximo: rodar a sonda | onde: bin/sonda_leitura.sh:235

- O lançador aceita `SONDA_ARVORE`, mas não encaminha `SONDA_EMPRESAS` e `SONDA_COMPS` ao container. Para recortes, a sessão precisa encaminhar essas duas variáveis ao Python. Vazias abrangem toda a frota das competências 11 e 12. (`bin/sonda_leitura.sh:232-241`)
- O universo oficial de x_1 considera situação e demissão. A sonda seleciona todos com marca ou célula na janela e registra a diferença perante o universo oficial. (`app/ponto/services/fechamento.py:511-568`)
- Execução e impacto na frota [nao verificado].

```python
import json
import logging
import os
import sys
from collections import defaultdict
from datetime import datetime, time, timedelta

from django.conf import settings
from django.db import connection, transaction
from django.utils import timezone
from django_tenants.utils import schema_context

from colaboradores.models import Empresa, Colaborador
from escala.models import CelulaDia
from escala.utils import montar_grade_prevista_periodo
from ponto.models import Batida
from ponto.janelas import janela_fechamento, limites_das_batidas_da_apuracao
from ponto.marcos import chaves_de_ocorrencia
from ponto.services.cartorio import lampadas_do_dia
from ponto.services.fechamento import universo_da_competencia
from ponto.turnos import batidas_apuraveis, CargaDaJanela

AGORA = datetime.fromisoformat("2026-12-23T00:00:00-03:00")
CAMPOS = ("minutos_realizados", "minutos_previstos", "tipo_dia",
          "realizado_turno_aberto", "realizado_sem_turno", "periodo_parcial")


def filtro(nome):
    return os.getenv(nome, "").replace(",", " ").split()


def col(cid):
    return f"col{cid:03d}"


def emitir(obj):
    print(json.dumps(obj, ensure_ascii=True, allow_nan=False), flush=True)


def fotografar(grade, ini, fim):
    # escala/utils.py:1988-2030,2246-2287
    dias = grade["dias"]
    if len(dias) != (fim - ini).days + 1:
        raise ValueError("Janela incompleta")

    marcos = grade["marcos"]
    # ponto/marcos.py:12
    chaves = list(chaves_de_ocorrencia(
        (m["tipo"], m["hora"]) for m in marcos
    ))
    resultado = {}
    for i, dia in enumerate(dias):
        cels = dia["celulas"]
        if len(cels) != len(marcos):
            raise ValueError("Regua divergente")

        # ponto/services/cartorio.py:637-776
        # Projecao das lampadas publicadas pela propria grade. [nao verificado]
        lamps = lampadas_do_dia(cels, marcos=marcos, orfas=dia.get("orfas"))
        presentes = [k for k, c in zip(chaves, cels) if isinstance(c, dict)]
        lampadas = [
            {"marco": k, "tipo": l["tipo"], "acesa": l["acesa"],
             "hora": "missing" if l["acesa"] is False else l["luz"]}
            for k, l in zip(presentes, lamps, strict=True)
        ]
        # escala/utils.py:1028-1058; escala/orfa_classe.py:121-125
        resultado[(fim - timedelta(days=i)).isoformat()] = {
            **{k: dia.get(k) for k in CAMPOS},
            "lampadas": lampadas,
            "orfas": [{"hora": o["hora"], "batida_id": o["batida_id"]}
                      for o in dia.get("razoes_orfas", ())],
        }
    return resultado


def coletar():
    erros = 0
    comps = sorted({int(x.removeprefix("2026-"))
                    for x in filtro("SONDA_COMPS")} or {11, 12})
    if not set(comps) <= {11, 12}:
        raise ValueError("Competencia fora do escopo")

    with schema_context("juliani"), transaction.atomic():
        with connection.cursor() as cur:
            cur.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")
            cur.execute("SELECT current_database(), current_schema(), current_user")
            if cur.fetchone() != ("sombra", "juliani", "leitor"):
                raise RuntimeError("Escopo incorreto")
            cur.execute("SHOW transaction_read_only")
            if cur.fetchone() != ("on",):
                raise RuntimeError("Transacao gravavel")

        # colaboradores/models.py:40,283,321
        empresas = Empresa.objects.all().order_by("pk")
        ids_emp = {int(x) for x in filtro("SONDA_EMPRESAS")}
        if ids_emp:
            empresas = empresas.filter(pk__in=ids_emp)
        empresas = list(empresas)
        if ids_emp and ids_emp != {e.pk for e in empresas}:
            raise ValueError("Empresa desconhecida")

        for mes in comps:
            comp = f"2026-{mes:02d}"
            for emp in empresas:
                # ponto/janelas.py:66
                ini, fim = janela_fechamento(mes, 2026, emp)
                inicio = timezone.make_aware(datetime.combine(ini, time.min))
                limite = timezone.make_aware(
                    datetime.combine(fim + timedelta(days=1), time.min))

                # Universo do molde x_1: ponto/services/fechamento.py:511
                oficial = set(universo_da_competencia(
                    mes, 2026, emp.pk).values_list("pk", flat=True))

                # ponto/models.py:12,27-28; escala/models.py:1793,1839-1843
                fatos = set(Batida.objects.filter(
                    colaborador__empresa_id=emp.pk,
                    timestamp__gte=inicio, timestamp__lt=limite
                ).values_list("colaborador_id", flat=True))
                fatos.update(CelulaDia.objects.filter(
                    colaborador__empresa_id=emp.pk, data__range=(ini, fim)
                ).values_list("colaborador_id", flat=True))

                pessoas = list(Colaborador.objects.filter(
                    pk__in=fatos).select_related("empresa").order_by("pk"))
                emitir({"escopo": {
                    "comp": comp, "empresa": emp.pk,
                    "ini": ini.isoformat(), "fim": fim.isoformat(),
                    "pessoas": [col(c.pk) for c in pessoas],
                    "fora_molde": len(fatos - oficial),
                    "molde_sem_fato": len(oficial - fatos),
                    "grade_por_turno": settings.GRADE_POR_TURNO,
                }})

                # Bordas de apuracao: ponto/janelas.py:12
                lo, hi = limites_das_batidas_da_apuracao(ini, fim)
                marcas = defaultdict(list)
                # ponto/turnos.py:3002
                for b in batidas_apuraveis(None, lo, hi).filter(
                    colaborador_id__in=fatos
                ).order_by("colaborador_id", "timestamp", "pk"):
                    marcas[b.colaborador_id].append(b)

                # ponto/turnos.py:3314-3350; escala/utils.py:2541-2556
                carga = CargaDaJanela(pessoas, ini, fim, dias_anteriores=1)
                for c in pessoas:
                    try:
                        with transaction.atomic():
                            # escala/utils.py:2299-2308
                            g = montar_grade_prevista_periodo(
                                c, marcas[c.pk], dias=(fim - ini).days + 1,
                                ref=fim, agora=AGORA, carga=carga)
                            linha = {
                                "comp": comp, "empresa": emp.pk, "col": col(c.pk),
                                "dias": fotografar(g, ini, fim),
                                # escala/utils.py:2283-2287
                                "sobras_sem_dia": g.get("sobras_sem_dia", []),
                            }
                            serial = json.dumps(linha, allow_nan=False)
                        print(serial, flush=True)
                    except Exception as erro:
                        erros += 1
                        print("ERRO", type(erro).__name__, col(c.pk),
                              comp, file=sys.stderr, flush=True)
    return erros


logging.disable(logging.CRITICAL)
try:
    erros = coletar()
except Exception as erro:
    print("ERRO_COLETA", type(erro).__name__, file=sys.stderr)
    raise SystemExit(1) from None

if erros:
    print("ERROS", erros, flush=True)
    raise SystemExit(1)
print("FIM", flush=True)
```

```python
import json
import sys
from collections import defaultdict
from datetime import date, timedelta


def exigir(ok, motivo):
    if not ok:
        raise SystemExit(motivo)


def ler(path):
    with open(path, encoding="utf-8") as f:
        linhas = [x.strip() for x in f if x.strip()]
    exigir(linhas and linhas[-1] == "FIM" and linhas.count("FIM") == 1,
           "Coleta incompleta")

    escopos, pessoas = {}, {}
    for linha in linhas:
        if not linha.startswith("{"):
            continue
        r = json.loads(linha)
        if "escopo" in r:
            e = r["escopo"]
            k = e["comp"], e["empresa"]
            exigir(k not in escopos, "Escopo duplicado")
            escopos[k] = e
        else:
            k = r["comp"], r["empresa"], r["col"]
            exigir(k not in pessoas, "Pessoa duplicada")
            pessoas[k] = r

    exigir(bool(escopos), "Sem escopo")
    esperado = set()
    for k, e in escopos.items():
        ini, fim = map(date.fromisoformat, (e["ini"], e["fim"]))
        dias = {(ini + timedelta(days=i)).isoformat()
                for i in range((fim - ini).days + 1)}
        for c in e["pessoas"]:
            chave = (*k, c)
            esperado.add(chave)
            exigir(chave in pessoas and set(pessoas[chave]["dias"]) == dias,
                   f"Janela divergente {chave}")
    exigir(esperado == set(pessoas), "Universo incompleto")
    return escopos, pessoas


def enderecos(pessoa):
    out = defaultdict(set)
    for dia, linha in pessoa["dias"].items():
        for sobra in linha["orfas"]:
            if sobra["batida_id"] is not None:
                out[sobra["batida_id"]].add(dia)
    return out


def chave_lampadas(linha):
    return {tuple(l["marco"]): l["acesa"] for l in linha["lampadas"]}


def mostrar(classe, registros):
    print(classe, "dias", len(registros),
          "pessoas", len({r[0] for r in registros}))
    for r in registros if classe in "ADE" else registros[:10]:
        print(classe, json.dumps(r, ensure_ascii=True))


ea, a = ler(sys.argv[1])
eb, b = ler(sys.argv[2])
exigir(ea == eb and set(a) == set(b), "Universos divergentes")

for comp in sorted({k[0] for k in ea}):
    classes = {c: [] for c in "ABCDE"}
    pessoas = dias = fa = fb = 0
    fpa, fpb, fm = set(), set(), set()

    for k in sorted(a):
        if k[0] != comp:
            continue
        c = k[2]
        x, y = a[k], b[k]
        pessoas += 1
        dias += len(x["dias"])

        fa += len(x["sobras_sem_dia"])
        fb += len(y["sobras_sem_dia"])
        if x["sobras_sem_dia"]:
            fpa.add(c)
        if y["sobras_sem_dia"]:
            fpb.add(c)
        if x["sobras_sem_dia"] != y["sobras_sem_dia"]:
            fm.add(c)

        ox, oy = enderecos(x), enderecos(y)
        movidos = set()
        for pk in ox.keys() & oy.keys():
            saiu, entrou = ox[pk] - oy[pk], oy[pk] - ox[pk]
            if saiu and entrou:
                movidos.update(saiu | entrou)

        for d, p in sorted(x["dias"].items()):
            q = y["dias"][d]
            lp, lq = chave_lampadas(p), chave_lampadas(q)
            pares = [(lp[m], lq[m]) for m in lp.keys() & lq.keys()]
            if any(u is True and v is False for u, v in pares):
                classes["A"].append((c, d, p["lampadas"], q["lampadas"]))
            if any(u is False and v is True for u, v in pares):
                classes["B"].append((c, d, p["lampadas"], q["lampadas"]))
            if d in movidos:
                classes["C"].append((c, d, p["orfas"], q["orfas"]))
            for cls, campo in (("D", "minutos_realizados"), ("E", "periodo_parcial")):
                if p[campo] != q[campo]:
                    classes[cls].append((c, d, p[campo], q[campo]))

    print("COMP", comp, "PESSOAS", pessoas, "DIAS", dias)
    for cls, registros in classes.items():
        mostrar(cls, registros)
    print("F", "sobras antes/depois", fa, fb,
          "pessoas antes/depois", len(fpa), len(fpb),
          "pessoas alteradas", len(fm))

    for grupo in ("AB", "ABCDE"):
        uniao = {(r[0], r[1]) for cls in grupo for r in classes[cls]}
        print("UNIAO", grupo, "dias", len(uniao),
              "pessoas", len({c for c, d in uniao}))
    print("UNIAO PESSOAS A-F", len({r[0] for rs in classes.values()
                                   for r in rs} | fm))
```

## 23/12 02:41 · sessao d1bb34869c15 · DIA-DA-BATIDA-JUIZ-UNICO · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 2 | proximo: DIFF 10/11/12 | onde: app/ponto/tests/test_contract_no_batida_date.py:257

1. **Sim, pelo delta fornecido.** Apenas a linha 257 passa de P para J, com novo motivo. Nenhum arquivo de produção aparece no patch. Comparação independente entre hashes [nao verificado]. `x_1_delta.patch:1-13`

2. **Motivo verdadeiro quanto ao dia de turno das marcas.** As quatro portas foram conferidas:

   - Escritor: dia transportado ou T1 pela tentativa. `app/ponto/registro_batida.py:210-215`
   - Flip: T1 da marca existente. `app/ponto/services/flip_batida.py:65-72`
   - Materialização: dia da pergunta ou âncora validada. A primeira entrada confirmada conserva a exceção civil. `app/chamados/services/materializacao.py:636-656,953-963,1874-1884`
   - O121: representante da competência previamente selecionada, inclusive de fato civil declarado. `app/ponto/services/fechamento.py:2082-2090`

   Nenhuma outra substituição indevida do dia julgado foi identificada nesse delta.

3. **Catraca íntegra.** Executei `_registro()` em memória: **26 lugares J**. Lugar novo e lugar desaparecido geram diferenças rejeitadas. Linha repetida levanta `ValueError`. Controle de 52 testes verde e M_1 vermelho conforme anexo. `app/ponto/tests/test_contract_no_batida_date.py:390-435`; `x_5_provas.txt:2-4`

4. **B1 deixa de bloquear.** O aval autoriza conservar J com motivo quando falta prova. Nenhum outro bloqueio consta de x_3. `x_4_aval.txt:10,18`; `x_3_laudo_E.md:1`

   Permanecem as duas filas anteriores:

   - **FILA F1:** portas herdadas fora de F6, incluindo regularização externa confirmada. `app/chamados/services/regularizacao_ext.py:67-98`
   - **FILA F2:** selo comprova presença do argumento, sem comprovar seu conteúdo. O produtor concreto continua sendo a materialização da primeira entrada, cujo lugar permanece J. `app/ponto/tests/test_contract_no_batida_date.py:445-452`; `app/chamados/services/materializacao.py:1874-1884`

5. **Mensagem do pouso:** guarda e normalizadores da causa E, com dívida J em 26. A primeira entrada confirmada ainda entrega o dia civil à guarda e permanece J. `app/ponto/tests/test_contract_no_batida_date.py:257,343-344`

DIFF 10/11/12 e inteira no hash final [nao verificado].

## 23/12 02:40 · sessao 59559ad50a77 · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: achado | proximo: fechar testes da F e declarar saldos | onde: CLAUDE.md:166-175 [nao verificado]

**1. F6**

- **(a)** Com troca, 420/170 pela L-132: “par depois da troca e jornada NOVA do dia seguinte”. Sem troca, 590/0 pela L-085 e pelo envelope vigente. (app/docs/LEIS.md:155,119; app/ponto/turnos.py:306-317)
- **(b)** Os dois vínculos chegam à carga real, inclusive o encerrado. O defeito está adiante: cada segmento recebe batidas com pad e o DNA da janela inteira. `_vespera` recupera os marcos anteriores sem verificar a fronteira do vínculo. A fixture em memória fornece ambos os vínculos, mas simula ata vazia. Resultado com banco real [nao verificado]. (app/escala/alimentacao.py:150-160; app/ponto/turnos.py:3234-3245,1920-1968,1283-1291; app/ponto/tests/dia_batida_c1_apoio.py:126-147)
- **(c)** Sim. O x_2 registra 590/0 na base e na cópia. O x_1 preserva o julgamento do pareador. Confirmação independente da main [nao verificado]. (app/ponto/turnos.py:306-317)
- **(d)** A cura pertence à autoridade do pareamento. O saldo vivo mais próximo é DIA-ULTIMO-DIA-SALDO, item 6: “a L-132 [...] ainda nao chegou ao motor”. Sua extensão ao juiz T1 exige aval próprio. F trata destino da sobra e D trata fatia e descoberta de órfãos. (app/docs/BACKLOG.md:1944; app/docs/CORTES.md:1208-1210,1215)

**2. F9**

O corte declara “hora_fim < hora_ini = o periodo cruza a meia-noite e pertence ao dia de INICIO do turno”. Para 02:00–03:00 inteiramente em D+1, a representação civil é cadastro em D+1. A cobertura dessa parcial na jornada de D tem BO próprio registrado. (app/docs/CORTES.md:591; app/docs/BACKLOG.md:1353)

Com 1560, a main já devolve `fora` para ambas as direções. A F melhora o transporte do instante e mantém a limitação do juiz. Na base, a sobra convertida indevidamente em 120 podia dar `dentro` para E. (app/ponto/turnos.py:2710-2767,2802-2808; x_1)

**3. Legacy**

O único chamador direto de produção encontrado é o dispatcher legacy. O comentário que atribui chamada direta a `detectar_intervalo_ausente` está desatualizado: o detector lê a célula. (app/escala/utils.py:1112,2292-2308; app/ponto/management/commands/detectar_intervalo_ausente.py:29-90)

Pode ficar como saldo declarado do rollback, sujeito aos demais portões. O aval conta um J para F e a ocorrência legacy já está registrada como E. A justificativa desse E permanece defeituosa. “Satisfeitos os demais portoes, a obra pousa com a lista do que falta.” (app/docs/CORTES.md:1210,1217; app/ponto/tests/test_contract_no_batida_date.py:233; CLAUDE.md:169-175)

**4. Destino dos testes** [nao verificado]

Pela L-110, “o codigo de hoje nao e gabarito do codigo novo”. (app/docs/LEIS.md:138)

| Teste | Decisão | [nao verificado]
|---|---|
| F6, ambos os arquivos | Retirar da entrega, registrar saldo com expectativa 420/170. (app/docs/BACKLOG.md:1944) |
| F9, período integral | Corrigir a expectativa para `fora/fora` com 1560. Preservar a prova direcional 23:00–02:00 e registrar o BO da madrugada integral. (app/docs/CORTES.md:591,766; app/docs/BACKLOG.md:1353) |
| F4/F5 legacy | Retirar da entrega com saldo explícito de rollback. (CLAUDE.md:169-175; app/docs/CORTES.md:1210) |

**5. Volta**

Fecho da mesma volta, enquanto se trata da certificação da mesma entrega. O rito prevê “vermelho volta ao construtor sem gastar verificador”. Nova construção fica sujeita ao teto expresso do aval. (CLAUDE.md:150-154; app/docs/CORTES.md:1201)

**6. DECIDIDO PELA LEI L-110, L-132 e CLAUDE.md:166-175:** fechar a F com a prova do destino julgado, corrigir testes e dublês, declarar os saldos e respeitar o teto. Pouso condicionado à suíte e demais portões, ainda [nao verificado]. [nao verificado]

## 23/12 02:37 · sessao 7e9842aa1f83 · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

RESUMO: verde | proximo: verificador e suite pela sessao | onde: app/ponto/tests/test_contract_no_batida_date.py:257

- Alterada exatamente uma linha de P para J. `_so_a_data` permanece P (:343–344).
- Contagem pela função `_registro`: 25 → **26 lugares J** (:390–409).
- Sem teto fixo de J (:620).
- Mutante: restaurar P na linha 257 devolve 25 lugares J. Suite e RED [nao verificado]. [nao verificado]

LEI-AKITA: juizes novos=0, padrao=Policy Enforcement Point (:257).

except/fallback novos no diff: 0, esperado 0 (:257).

_6636 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
