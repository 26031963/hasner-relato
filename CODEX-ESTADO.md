# CODEX-ESTADO

> Ultima resposta processada: **20/12/2026 09:51** · publicado em **20/12/2026 09:52** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 20/12 09:51 · sessao 484b1066b922 · ESMERIL-DA-FABRICA · leitura · origem=Code

RESUMO: vermelho | proximo: corrigir o desenho e reconferir antes de abrir construtor | onde: bin/sombra.sh:77

## 1. Conferência de E1 a E9

A decisão de redesenhar está amparada pelo corte do LAÇO por classe. A construção permanece suspensa até a conferência do desenho corrigido. (`app/docs/CORTES.md:856-857`, `CLAUDE.md:162-167,214-219`).

| Item | Veredito do desenho | Conferência da origem |
|---|---|---|
| E1 | **Vermelho** | Retirar a anotação de dentro da vez cura parte do bloqueio 4. Falta transportar o bruto entre processos, retirar a espera antes do repasse de sinais e tratar a abertura e o fechamento sob trava herdada. `bin/suite.sh:210-223,962-979`, `bin/sombra.sh:77-79`, `bin/sombra_trava.sh:21-38`. |
| E2 | **Verde com correção de escopo** | Restituir o Bash direto cura os bloqueios 1 e 5, desde que a medida conte somente `LANCADO` e a chamada própria da ACORDA continue registrada na fatia a. `bin/acorda.py:196-229,258-261,270-300`, `bin/codex_admissao.py:295-305`. |
| E3 | **Vermelho** | Eliminar intervalos temporais é correto. Um caminho declarado antecipadamente ainda pode apontar para recibo velho. Falta estabelecer quais portas efetivamente conhecem o recibo e sua identidade. `bin/registro_job.py:429,518,530-597,681`. |
| E4 | **Verde na origem do bloqueio 3** | Retirar a escrita auxiliar elimina a segunda operação de disco fora do orçamento. A cobertura das perdas sem rastro continua indeterminada. `bin/registro_job.py:74-91,391-405,616-622`. |
| E5 | **Verde condicionado** | O isolamento precisa alcançar todas as chamadas e os próprios erros de redirecionamento do Bash. O fallback para FD 2 pode reproduzir o bloqueio 6. `bin/volta_intermediaria.sh:38-57`, `bin/suite_impacto_host.sh:19-33`. |
| E6 | **Vermelho** | A direção é correta. Faltam o bruto da volta composta, a distinção entre RC do transporte e do executor, e a aplicação da decisão também na API Python. `bin/volta_intermediaria.sh:38-63,117-150`, `bin/suite.sh:701-723,833-857`, `bin/registro_job.py:407-414,727-732`. |
| E7 | **Vermelho** | A árvore tem dois componentes e a rota remota sai antes da medição VM. A obra também precisa seguir pelo caminho seletivo da volta. `bin/suite.sh:180-195,307-314,668-679,875-876,935-944`. |
| E8 | **Verde condicionado** | Restaurar o contrato de montagem fecha o bloqueio 9. A prova deslocada precisa exercitar a porta verdadeira, com escritor presente e ausente. `bin/tests/test_suite_impacto_host_mundo.sh:163-218`, `bin/tests/test_registro_job.sh:606-615`. |
| E9 | **Verde no desenho** | O recuperador existente atende ao caso local. Sua chamada deve anteceder a leitura da medida, dentro do orçamento desta. `bin/registro_job.py:365-389,616-648`. |

Há ainda uma incompatibilidade com o princípio geral de x_1. A entrada `executa`, que permanece na fatia a, segura o nascimento do comando no pipe enquanto publica `rodando` e chama o recuperador. Também acrescenta tratadores de sinais. A retirada desse intermediário da ACORDA resolve apenas um dos seus produtores. O desenho precisa explicitar o encaixe da entrada usada pelos lançadores da sessão. (`bin/registro_job.py:429-518`, `x_3_contrato_atual.md:8-9`).

## 2. E2, E3 e E4 perante o contrato e o aval

### E2 — A ACORDA

Cabe deslocar **o registro dos lançamentos efetuados pela ACORDA** para a fatia b.

A frase que decide é:

> a parte dependente (o lancador e o selo dele) sai da fatia a, espera e puxa a PETREA-CODEX-1212-0945.

(`x_3_contrato_atual.md:14`).

A condição de PRONTO 1 já está explicitamente subordinada à fatia b, em `x_3_contrato_atual.md:11`. O aval preserva o universo inteiro e proíbe mudar o fluxo ou a ordem dos jobs. (`app/docs/CORTES.md:756`).

A chamada da própria ACORDA possui abertura e fechamento independentes do Bash que ela dispara. Sua retirada integral excederia a parte dependente identificada. (`bin/acorda.py:270-300`, `x_3_contrato_atual.md:7,13`).

**Frase corrigida de E2:** restaurar `_executa` e sua chamada ao texto da main. Conservar o registro da passagem própria da ACORDA na fatia a. Os disparos ficam descobertos, um por evento `LANCADO`, até a entrega dependente da fatia b. (`bin/acorda.py:196-229,258-261,270-300`, `bin/rc_sem_colher.py:299-309`).

### E3 — INDETERMINADO

Cabe no contrato. A frase decisiva é:

> Cobertura indeterminada impede declarar PRONTO.

(`x_3_contrato_atual.md:10`).

A mesma linha exige que `r.rc` novo sem registro que o aponte conte como DESCOBERTO. Portanto, INDETERMINADO cabe para associação ambígua ou identidade insuficiente. O recibo comprovadamente sem registro continua DESCOBERTO.

**Frase corrigida de E3:** um recibo cobre a tentativa que comprovadamente o produziu, mediante identidade ou referência conhecida pelo dono no fechamento. Recibo sem vínculo conta como DESCOBERTO. Associação ambígua conta como INDETERMINADO. O horário serve para delimitar a janela da medida. (`x_3_contrato_atual.md:10`, `bin/registro_job.py:530-597`).

### E4 — Arquivo de perdas

A retirada cabe no corte. O contrato exige o comportamento do instrumento, sem exigir esse arquivo auxiliar.

> Toda operacao tem prazo de 2 s, trava inclusa.

(`x_3_contrato_atual.md:30`).

O arquivo atual viola esse orçamento. Sua eliminação resolve a origem específica do bloqueio. (`bin/registro_job.py:74-91,391-405`).

**Frase corrigida de E4:** abertura frustrada com rastro independente conta como DESCOBERTO. Perda sem rastro tem quantidade desconhecida e mantém a cobertura indeterminada. O aviso usa o canal admissível de E5. A medida declara o corte temporal utilizado e a impossibilidade de fechar o censo por si só. (`bin/registro_job.py:616-636`, `x_3_contrato_atual.md:10,30`).

## 3. E1 — Onde termina a trava

### Suite [nao verificado]

O dono da vez é `trava_teste.sh`, que abre o FD 9, adquire o `flock`, executa o comando e marca a devolução da vez no EXIT. (`bin/trava_teste.sh:35-42`).

O Bash de `--na-vez` conhece o bruto em `_NV_RC`. A suite exterior conhece o RC devolvido pela trava, já traduzido. São processos distintos. (`bin/suite.sh:210-223,936-946,962,991-998`).

O fechamento cabe na suite exterior, depois de `_espera_rc` e da leitura de `_RCF`, em `bin/suite.sh:990-998`.

O recorte precisa preservar a função de prontidão de `_RCF`. Atualmente, o laço de repasse de sinais termina quando esse arquivo recebe conteúdo. Antecipar sua escrita durante o `--na-vez` pode antecipar a saída do laço. (`bin/suite.sh:959-979`).

Também é preciso retirar a anotação durável do executor em `bin/suite.sh:964-966`, situada depois do nascimento do filho e antes do repasse de TERM, INT e HUP. A identidade deve ser observada enquanto disponível. A publicação vem depois da vez.

### Sombra

O dono efetivo é o processo que realizou `exec 8>>...`, adquiriu o `flock` e definiu `SOMBRA_TRAVA_ID="$$-$t0"`. A marca `SOMBRA_TRAVA_HERDADA` faz os filhos reutilizarem a trava. (`bin/sombra_trava.sh:21-38`).

| Caminho | Dono e ponto de fechamento |
|---|---|
| Sombra direta | O shell de `sombra.sh`, após a operação e a efetiva devolução da trava. Abrange as saídas de `falhou`, o `exit` de `--com-a-sombra` e o epílogo. `bin/sombra.sh:105,592-615,641-652`. |
| `simular_folha foto` direto | O shell de `simular_folha.sh`, na saída após a foto e seu carimbo. `bin/simular_folha.sh:67-77`. |
| `simular_folha par` | O shell do `par`, depois das duas fotos e da comparação. `bin/simular_folha.sh:96-101`. |
| `diff_janela_he_total` | O shell do diff, depois da medição e do carimbo da trava. `bin/diff_janela_he_total.sh:17-22,30-42`. |

O problema adicional está na **abertura** de `sombra.sh:77`. Os chamadores acima já possuem a trava quando entram em `--conferir` ou `--cobre-competencia`. Mover somente o fechamento conserva a escrita sob trava.

Além disso, o pai tentar fechar um ID reservado pelo filho será recusado pela autoridade atual de `registro_job.py:273,297-299,344-359`.

**Frase corrigida de E1:** abertura e fechamento do registro ficam fora da ocupação da trava operacional. A subporta entrega os fatos ao lançador que possui autoridade sobre sua tentativa. Na sombra herdada, a devolução depende do titular efetivo, preservando a posse durante toda a operação. O desenho do repasse e da autoridade das tentativas filhas precisa estar definido antes da construção. (`bin/sombra_trava.sh:4-7,21-38`, `bin/registro_job.py:297-299`).

O repasse completo desses fatos pelos canais atuais, para todos os comandos admitidos por `--com-a-sombra`, está [nao verificado].

## 4. E3 — Recibo disponível em cada porta

| Porta | Fato conhecido no fechamento | Caminho até o registro |
|---|---|---|
| Suite VM | Bruto de `--na-vez`, RC final colhido em `_RCF`, árvore medida. `_RCF` é temporário e apagado. `bin/suite.sh:210-223,935-944,990-998`. | Fechamento do ID da suite exterior, em `bin/suite.sh:42-46`. Falta o repasse do bruto. |
| Suite pista | ID aceito `host:id`, recibo de espera, RC observado, log e decisão da rota. `bin/suite.sh:711-724,735-759,833-857`. | Hoje `anota --pista` e `fecha`. Os IDs aceitos precisam chegar à conclusão mesmo após uma repetição. `bin/registro_job.py:315-333`. |
| Volta inteira | `OUT.log`, `OUT.porque`, `OUT.fim` e RC composto. `bin/volta_intermediaria.sh:117-150`. | `_JOB_PROVA` pode apontar para `OUT.log` no fechamento. |
| Volta somente host | Saída da bateria, RC recebido e RC traduzido. `bin/volta_intermediaria.sh:38-63`. | `_job_fecha`, com bruto capturado dentro de `_roda_host`. |
| Sombra | RC da operação e, em `--rodar`, o caminho do `.out`. `bin/sombra.sh:615,636-652`. | `_job_fecha` atualmente aponta genericamente para a porta. `bin/sombra.sh:67-74`. |
| Selos de host | RC da bateria e entregas temporárias do MUNDO. `bin/suite_impacto_host.sh:35-85,443-462`. | Fechamento do ID próprio. Os recibos temporários são removidos pela limpeza. `bin/suite_impacto_host.sh:399`. |
| ACORDA | Recibo que destrava a etapa anterior, caminho do próximo lançador, geração e PID anunciado. `bin/acorda.py:95-114,243-261`. | Registro próprio da passagem. O disparo distinto será registrado na b. |
| `executa` | RC colhido pelo `waitpid` e referências fornecidas pela sessão. `bin/registro_job.py:505-518,675-683`. | `fecha_porta` → `termina` → `_resultado` → publicação durável. `bin/registro_job.py:335-359,407-414`. |

O `r.rc` da etapa é escrito pelo `lanca.sh` da sessão. As portas internas não recebem automaticamente esse caminho. (`bin/codex_pergunta.sh:101-103`).

O contraexemplo decisivo é `executa --evidencia caminho/r.rc`. A referência pode ser declarada antes da execução e gravada depois, ainda apontando para um recibo deixado por tentativa anterior. (`bin/registro_job.py:429,518,681,713-714`).

Permanecem indeterminados:

- Recibos reutilizados cuja tentativa produtora não foi comprovada.
- Rastros de pista ou vaga sem identidade suficiente para associação.
- Perdas sem qualquer fonte independente observável.

(`bin/registro_job.py:530-597,619-620`).

Uma porta direta com estado final e decisão próprios pode ter cobertura pelo seu ID. Exigir universalmente um `r.rc` dessa porta introduziria uma condição impossível para chamadas como `suite --help`. (`bin/suite.sh:252`, `x_3_contrato_atual.md:7-10`).

## 5. E8 — Retorno à main

O produtor da montagem é o helper da árvore do executor. Ele mede a porta da candidata e entrega `.out`, `.rc` e `.sha256`. O leitor da candidata julga esses arquivos. (`bin/suite_impacto_host.sh:443-450`, `bin/tests/test_suite_impacto_host_mundo.sh:174-192`).

### O retorno dos três arquivos

| Arquivo | Volta ao texto anterior apresentado em x_6 | Precisa ficar |
|---|---|---|
| `bin/tests/test_suite_impacto_host_mundo.sh` | Retirar segunda variante, importação e inspeção do escritor, marca obrigatória, despacho exclusivo de R18 e chamadas cruzadas ao selo do registro. Linhas 19-24, 106-171, 193-218, 225-227, 408-413, 577-687. | Fotografia da porta, SHA, prova Git real, montagens, fronteira de escrita, RC e saída, teto, limpeza, recusas de entregas inválidas e execução real ao final. Linhas 7-12, 25-105, 113-135, 174-192, 414-426, 689-703. |
| `bin/tests/test_suite_impacto.py` | Retirar a fixture acrescentada para o registro e o teste de JSON. Restaurar a cópia específica de `vizinhos_da_volta.py`. Linhas 89-91, 117-119, 999-1010. | Teste anterior de host vermelho, diagnóstico, RC, limpeza e demais testes de impacto. Linhas 992-997, 1012 em diante. |
| `bin/tests/test_volta_intermediaria_rc.sh` | Restaurar `mktemp` com TMPDIR original. Retirar cópia/importação do escritor, guarda específica da sua pasta e contagem de 40 JSON. Linhas 11-37, 171-189. | Matriz anterior de vereditos, RCs e mutantes. Linhas 43-170. |

A volta integral dos hunks desses arquivos está demonstrada pelo diff fornecido. Igualdade independente com o blob da main [nao verificado].

**Condição de segurança da restauração:** qualquer fixture que conserve o escritor disponível precisa conservar o desvio da raiz de registro para o descartável. `raiz_padrao()` prefere a árvore viva quando a variável própria está ausente. (`bin/registro_job.py:59-68`). A prova deslocada fica nas fixtures isoladas do selo próprio. (`bin/tests/test_registro_job.sh:179-198,355-386`).

## 6. Recortes para o brief do construtor

O corte vigente determina que o brief leve os trechos recortados e diga **“comece daqui; explore so o que faltar”**. (`app/docs/CORTES.md:860`).

Os recortes abaixo identificam o encaixe a corrigir após a reconferência.

### Portas

| Arquivo e linhas atuais | Trecho a mudar | Escritores e leitores |
|---|---|---|
| `bin/acorda.py:196-218,260` | `comando = [sys.executable, ...]`, `_executa(..., raiz, passo.sha)` | ACORDA escreve argv/GO. Titular lê e lança. Restaurar argv direto do Bash. |
| `bin/acorda.py:270-300` | `RJ.abre_porta(...)`, `RJ.fecha_porta(...)` | ACORDA fornece fatos da própria passagem. Módulo publica. Adequar E5/E6 e conservar o ID pai. |
| `bin/suite.sh:42-71` | `_job_fecha`, `_JOB_OBRA`, `abre`, `REGISTRO_SUITE_ID` | Suite exterior fornece declaração e decisão. Subporta herda identidade. |
| `bin/suite.sh:210-223` | `_JOB_BRUTO=$_NV_RC`, `anota ... --bruto`, tradução 3→1 | Subporta fornece bruto. Suite exterior recebe os fatos após a vez. |
| `bin/suite.sh:307-314` | `bash ... --somente-host`, `python3 ... vizinhos_da_volta.py` | Suite fornece obra e canal de aviso aos dois caminhos. |
| `bin/suite.sh:701-723,833-876` | `_rp_executa`, `anota --pista`, `_JOB_BRUTO`, `_JOB_DECISAO` | Rota fornece identidade, bruto observado e decisão. Reiniciar fatos de cada pedido, conservando os IDs aceitos. |
| `bin/suite.sh:935-998` | `_mede_arvore`, `_RCF`, `anota --executor`, `_espera_rc`, `exit "$_RC_RUN"` | Medidor fornece árvore. Filho fornece RC. Pai colhe fatos e publica depois da devolução da vez. |
| `bin/volta_intermediaria.sh:19-63` | `_job_fecha`, `_JOB_OBRA`, `aviso_fd`, `_roda_host` | Host fornece saída e RC. Volta traduz e decide. Guardar o bruto antes do `case`. |
| `bin/volta_intermediaria.sh:96-150` | Chamadas de suite, `testes_rc`, `rc_final`, `_JOB_PROVA` | Ruff e suite fornecem resultados. A volta decide o composto. Preservar `.log`, `.fim` e RC. |
| `bin/suite_impacto_host.sh:19-33,313,399,459-462` | `REGISTRO_JOB_AVISO_FD:-2`, `abre`, decisão de bwrap e EXIT | Host fornece fatos à conclusão. Volta lê o diagnóstico operacional. |
| `bin/sombra.sh:68-82,592-652` | `_job_fecha`, `abre`, `trap EXIT`, ramos com trava | Sombra fornece fatos. Titular da trava e dono da tentativa precisam ter o encaixe definido conforme seção 3. |

O trecho original de liberação e os produtores de herança a considerar no desenho são `bin/sombra_trava.sh:21-39`, `bin/simular_folha.sh:67-77,96-101` e `bin/diff_janela_he_total.sh:17-42`.

O caminho seletivo da obra atravessa `bin/vizinhos_da_volta.py:27-33` e `bin/suite_impacto.py:298-306`, com ambiente herdado.

### Escritor único

| Recorte de `bin/registro_job.py` | Trecho atual e destino |
|---|---|
| 32-56, 74-91 | `avisa`, `prazo`, `_abertura_perdida`. Eliminar a persistência auxiliar e garantir aviso admissível. |
| 254-286 | `_referencia`, declaração da reserva. Receber os fatos autorizados da porta. |
| 315-359 | `anota`, `_resultado`, `termina`. Colher bruto, referências e árvore na conclusão, preservando autoridade e idempotência. |
| 391-414 | `abre_porta`, `fecha_porta`. Retirar perdas auxiliares e o preenchimento automático de bruto com RC final. |
| 429-518 | `executa`, pipe de autorização, repasse de sinais e espera. Resolver a incompatibilidade com o princípio de observação de x_1. |
| 525-614 | `_cobertura`, agrupamento por intervalos, `_perdas`. Retirar as inferências de identidade e o leitor do arquivo eliminado. |
| 616-663 | `medida`. Recuperar primeiro, ler depois, contar as pendências e declarar o corte da janela. |
| 675-732 | Argumentos e despachos CLI. Transportar os fatos do fechamento e exigir a decisão para qualquer causa declarada. |

As portas são produtoras dos fatos. O módulo é escritor dos JSON por `_publica_novo` e `_publica`, reutilizando a publicação durável existente. Os leitores são `_le`, `recupera` e `medida`. (`bin/registro_job.py:199-245,374-389,625-648`, `bin/colher_rc.py:66-83`).

### Duas correções adicionais do texto

**E6.** A frase deve aplicar a exigência de decisão tanto à CLI quanto à API Python. Bruto ausente permanece `null`, inclusive quando a decisão da porta é conhecida. Em particular, a ausência comprovada de bwrap continua AMBIENTE com RC 1, enquanto o executor não nasceu. (`bin/registro_job.py:349-351,407-414,727-732`, `bin/suite_impacto_host.sh:313`).

**E7.** A árvore compreende SHA e descrição da medição. O campo atual aceita exclusivamente SHA de 40 caracteres. A declaração deve aproveitar também a foto da pista e distinguir medida anterior à vez de execução reconferida. A obra deve vir do motivo válido, observando que `volta-inteira <base>` tem significado interno. (`bin/registro_job.py:286`, `bin/suite.sh:180-195,205-208,372-377,668-679`).

Há outra omissão contratual na própria declaração. O aval exige comando, e a reserva atual não possui esse campo. A representação segura do comando precisa estar definida, preservando a exclusão de segredos e texto livre. (`app/docs/CORTES.md:756`, `bin/registro_job.py:269-286`, `x_3_contrato_atual.md:30`).

## 7. Mordida dos REDs

| RED | Lacuna do caso enunciado | Correção no selo existente |
|---|---|---|
| E1 | Pode passar se a disputa ocorrer fora da escrita bloqueante. R7 usa travas simuladas. | Usar as travas reais em mundo descartável, sincronização por condição observada e casos direto/herdado. Cobrar abertura, fechamento e devolução da vez. `bin/tests/test_registro_job.sh:200-228,454`. |
| E2 | Igualdade do arquivo inteiro eliminaria o registro próprio da ACORDA. O teste atual verifica apenas o final do argv. | Cobrar argv completo do executor, Bash direto e registro próprio da passagem, inclusive com escritor indisponível. `bin/tests/test_registro_job.sh:263-294,496-532`. |
| E3 | O relance isolado pode passar se a medida classificar tudo como descoberto. R16 omite dois eventos reais. | Cobrar caso positivo de vínculo único, recibo velho, relance, etapa preparada previamente e os três eventos do produtor. Contagens esperadas distintas. `bin/tests/test_registro_job.sh:552-584`, `bin/acorda.py:258-261`. |
| E4 | Uma escrita indevida rápida passa pelo teste exclusivamente cronometricado. | Observar chamadas de escrita após expiração do orçamento e cobrar RC preservado, com e sem rastro independente. `bin/tests/test_registro_job.sh:100-117,535-549`. |
| E5 | O caso atual utiliza FD válido. O RC isoladamente pode esconder saída adulterada. | Forçar indisponibilidade real do canal e conferir RC 1 e diagnóstico original. `bin/tests/test_registro_job.sh:240-246`. |
| E6 | Os dois contraexemplos deixam passar causa sem decisão e bruto inventado em TERM. | Cobrar tradução 1→71, repetição antes do bruto, causa sem decisão, ausência de executor e preservação do RC operacional. `bin/tests/test_re

[truncado em 20000 de 22338 caracteres]

## 20/12 09:50 · sessao 3c87e2b01b86 · DIA-FILA-ABANDONO-COMPETENCIA · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: revisar D1 para abranger o fim derivado na reabertura | onde: app/ponto/models.py:917

**D5 acionada.** Existe um caminho adicional em que a porta altera uma ausência existente e ultrapassa o intervalo previsto por D1.

- A porta seleciona a rejeitada pelo colaborador, tipo e data inicial. `app/ponto/services/ausencia.py:516-576`
- A reabertura chama `mudar_estado`, que inclui `data_fim` entre os campos gravados. `app/ponto/services/ausencia.py:1550`, `:1171-1175`
- O modelo deriva `data_fim` quando o fim está nulo, `dias_corridos > 1` e o tipo possui duração determinada. `app/ponto/models.py:917-922`
- O comando existente de cura dessas inconsistências exclui expressamente as rejeitadas. `app/ponto/management/commands/curar_ausencia_sem_fim.py:29-31`

### Reprodução deduzida por leitura

Considere o cenário T1 com uma diferença na linha preexistente.

| Campo | Valor |
|---|---|
| Data | 20/10/2026 |
| Status | rejeitada |
| Data fim | NULL |
| Dias corridos | 2 |

Com corte 21, D1 examinaria somente 20/10. A reabertura derivaria e gravaria o fim em 21/10, alcançando a competência 11 entregue. `app/ponto/janelas.py:36-45`, `app/ponto/models.py:917-922`

A existência dessa combinação no acervo de produção está [nao verificado].

### Entrega

O próximo brief precisa contemplar também o fim que a porta derivará de `dias_corridos`, utilizando a autoridade existente em `app/ponto/services/ausencia.py:245-257`, e acrescentar um RED para essa condição.

Interrompi a construção conforme D5. Nenhum arquivo foi alterado. D1–D4, T1–T7, sintaxe, REDs e mutantes permanecem pendentes [nao verificado].

## 20/12 09:50 · sessao 6d2882dfaae5 · BO-ROTULO-FILA-DO-VERIF-RF2 · verificador · origem=Code

RESUMO: bloqueia 2 | fila 2 | proximo: devolver ao construtor para corrigir a incoerencia entre as leituras | onde: app/api/views.py:1094,1121,1156

## 1. Paridade entre GET v2 e detalhe web

Para o titular comum, com dados estáveis, os dois leitores consultam o mesmo universo do fio e delegam aos mesmos juízes. `app/api/views.py:1007,1094,1121`, `app/chamados/views.py:223-236`.

| Caso | Resultado | Referência |
|---|---|---|
| Disputa própria eleita | Mesma espera | `app/chamados/services/fio.py:260-276` |
| Disputa própria não eleita pelo container | Excluída do rótulo | `app/chamados/services/fio.py:267-275` |
| Disputa externa eleita | Perguntas externas excluídas | `app/chamados/services/fio.py:265-275` |
| Disputa fechada | Perguntas excluídas | `app/chamados/services/fio.py:327-334` |
| Destino distinto | Espera no destino ou, na ausência dele, no container | `app/chamados/services/fio.py:98-118,344-347` |
| Chamado silenciado | Ausente do GET. Detalhe mostra o estado | `app/chamados/services/janela_colab.py:70-74`, `app/chamados/views.py:223-236` |
| GLPI com registro local correspondente | Mesma preparação da espera | `app/chamados/views.py:281-293`, `app/templates/chamados/detalhe.html:38-47` |

A exclusão de perguntas externas é distinta da eleição do cabeçalho. Uma pergunta própria oriunda de outro container eleito pode apontar para esse cartão. Ambos os leitores conservam essa pergunta no universo da espera. `app/chamados/services/fio.py:265-275,344-349`.

**Titular que também é gestor.** Com chamado aberto próprio e pergunta viva pendente, o GET mostra «Falta a sua resposta» e o detalhe web mostra «Com o DP». A divergência foi expressamente autorizada no brief e está coberta por T2. `x_3_brief.md:11`, `app/chamados/views.py:38-41,223-226`, `app/api/views.py:958-962,1121`, `app/api/tests/test_rotulo_da_espera_no_app.py:256-263`.

### FILA 1 — Colisão de identificadores GLPI

Chamado interno #42 e chamado #7 com `ticket_id_glpi=42`. O detalhe GLPI procura primeiro o chamado interno #42 e redireciona para ele, enquanto o GET serializa #7. Problema anterior à obra. `app/chamados/models.py:53`, `app/chamados/views.py:244-250`, `app/api/views.py:1115-1121`.

Ocorrência em produção [nao verificado].

## 2. Substituição das instâncias

A i6 corrigiu a substituição direta que afetava `pode_solicitar_correcao` na i5. O argumento agora é o mesmo da main. `app/api/views.py:1156`.

Entretanto, existem três leituras relevantes no mesmo cartão.

| Campo | Instância utilizada |
|---|---|
| `perguntas_disputa` | Consulta anterior do app |
| `status_display` | Universo do fio, preferindo a instância anterior quando encontrada pelo PK |
| `pode_solicitar_correcao` | Instância recém-carregada do fio |

`app/api/views.py:991,1007-1017,1094,1121,1130-1156`.

As instâncias podem discordar quando uma resposta, reabertura ou outro ato ocorre entre as cargas. T1 comprova precisamente essa situação, inclusive exigindo que o payload ainda contenha a resposta anterior. `app/api/tests/test_rotulo_da_espera_no_app.py:235-254`.

Isso resolve a corrida específica da i5. A igualdade do booleano com a main em todos os casos continua comprometida pelo BLOQUEIA 2 abaixo.

## 3. Consumidores de `status_display`

- Os detalhes web e o cartão de atendimento renderizam `|espera`. A cor é selecionada pelo código `status_local`. `app/templates/chamados/detalhe.html:38-47`, `app/templates/chamados/detalhe_local.html:45-54`, `app/templates/chamados/partials/_card_atendimento.html:18-24`.
- O filtro `espera` delega a `rotulo_para_pessoa`. `app/chamados/templatetags/chamados_tags.py:72-79`.
- O GET conserva o código em `status` e entrega a palavra em `status_display`. `app/api/views.py:1118-1121`.

A busca na cópia não localizou um consumidor JS ou nativo que compare o texto recebido. Compatibilidade dos filtros, cores e comparações do aplicativo instalado [nao verificado].

## 4. Custo

No cenário de perguntas vivas e pendentes de R10, a contagem estática de julgamentos frios do C6 é a seguinte.

| Versão | Uma pergunta | Cinco perguntas |
|---|---:|---:|
| Main | 2 | 6 |
| i5 | 1 | 5 |
| i6 | 2 | 6 |

A consulta julga todas. Na i6, a correção julga adicionalmente a primeira pendente da carga do fio, por curto-circuito. O rótulo reutiliza os julgamentos anteriores nesse cenário. `app/chamados/services/pergunta_no_app.py:65-67`, `app/chamados/juizes.py:963-978,1707-1720`, `app/api/views.py:1094,1121,1156`.

### FILA 2 — Consultas adicionais por pergunta morta datada

O achado da i5 permanece.

**Contraexemplo.** Disputa aberta no teto de duas correções, cinco perguntas sem resposta, datadas na mesma competência trancada, com células e chamados vinculados e sem toque humano posterior. A consulta inicial elimina as perguntas pelo C6. A carga do fio ainda as carrega, e cada uma volta a ser julgada pelo rótulo. Na main, o teto de correções dispensava esse julgamento adicional. `app/chamados/services/pergunta_no_app.py:65-79`, `app/chamados/services/fio.py:327-347`, `app/chamados/models.py:2700-2706`, `app/api/views.py:1094,1121`.

O cenário pode existir entre o ato de trancar e o encerramento da fila em processo separado. `app/ponto/services/fechamento.py:1790-1799`, `app/chamados/services/competencia_trancada.py:305-330`.

| Consulta adicional, com memo do request frio | Quantidade |
|---|---:|
| Empresa | 1 |
| Tranca da competência | 1 |
| Usuário de sistema existente | 1 |
| Busca de toque humano, sem testemunha, percorrendo todas as etapas | 5 por pergunta |

`app/chamados/juizes.py:1162-1208,1269-1292,1308-1332,1389-1505`, `app/core/utils.py:6-17`.

São oito consultas adicionais para uma pergunta e 28 para cinco, nessa configuração. Contagem em execução e frequência em produção [nao verificado].

Permanecem também custos anteriores à obra, como a consulta de followups dentro do laço por chamado e as resoluções de respostas dropdown. `app/api/views.py:1101-1108`, `app/chamados/models.py:4477-4500`.

## 5. POST e outras rotas

| Rota | Retorno | Referência |
|---|---|---|
| POST chamados v2 | Status da operação e aviso | `app/api/views.py:985` |
| POST abrir chamado | ID, aviso, área e categoria | `app/api/views.py:2136-2144` |
| POST responder pergunta | Status da operação, ID e instante | `app/api/views.py:2598-2602` |
| POST solicitar correção | Status da operação, contador e limite | `app/api/views.py:2665-2669` |
| GET disputa/perguntas | Pendentes, respostas e histórico | `app/api/views.py:2530-2540` |
| API chamados v1 | HTTP 410 | `app/api/views.py:867-873` |

O produtor de `status_display` de chamado localizado na API da cópia é o GET v2. `app/api/views.py:1121`.

## 6. Teste OS6 [nao verificado]

**Preservado.** O teste compila o laço real do serializador, executa os casos de disputa própria e externa e mantém as três asserções originais de ID, disponibilidade de correção e rótulo. `app/folha/tests/test_os6_botao_do_dia_c6.py:300-326`.

Sua cobertura permanece restrita ao cartão sem perguntas, com a disponibilidade de correção simulada. `app/folha/tests/test_os6_botao_do_dia_c6.py:313-321`.

## 7. RED e mutantes

O controle fornecido registra 223 testes verdes. O RED e os sete mutantes falham. `x_4_placar.txt:1-9`. [nao verificado]

| Prova | Falhas | Motivo compatível com o código |
|---|---:|---|
| RED | 16 | Ausência do rótulo da espera na main. `app/api/tests/test_rotulo_da_espera_no_app.py:86-92` |
| M1 | 16 | Retirada da espera. `app/api/tests/test_rotulo_da_espera_no_app.py:100-115,263` |
| M2 | 2 | Exclusão da morta e inclusão da pergunta não eleita. `app/api/tests/test_rotulo_da_espera_no_app.py:141-154,176-185` |
| M3 | 5 | Restrição indevida aos dois estados. `app/api/tests/test_rotulo_da_espera_no_app.py:108-115` |
| M4 | 1 | Supressão do julgamento C6 da pergunta morta. `app/api/tests/test_rotulo_da_espera_no_app.py:152-153` |
| M5 | 1 | Julgamento frio adicional antes do rótulo. `app/api/tests/test_rotulo_da_espera_no_app.py:217-218` |
| M6 | 1 | Correção indevidamente disponível após reabertura. `app/api/tests/test_rotulo_da_espera_no_app.py:235-254` |
| M7 | 1 | Julgamento frio adicional antes do rótulo. `app/api/tests/test_rotulo_da_espera_no_app.py:217-218` |

Contagens conforme `x_4_placar.txt:2-9`. O placar contém os nomes dos testes que falharam. As mensagens exatas das asserções e a confirmação dos motivos observados em execução [nao verificado]. [nao verificado]

R10 conserva a igualdade de consultas e passa a medir os julgamentos frios antes da produção do rótulo. R6 exige efetivamente a passagem pelo juiz C6. Ambos têm mordida demonstrável. `app/api/tests/test_rotulo_da_espera_no_app.py:152-153,201-233`.

### Classes de reprovação

| Classe | Verificação |
|---|---|
| Segundo juiz | Delegação aos juízes existentes. `app/chamados/services/fio.py:226-257` |
| Segundo escritor | Nenhum escritor de pergunta, disputa ou folha acrescentado ao serializador. A leitura da tranca pode alcançar o `get_or_create` preexistente de usuário de sistema. `app/api/views.py:1094,1121`, `app/core/utils.py:6-17` |
| Relógio fora da borda | Permanece possível a leitura de `localdate()` dentro do C6, pois o GET não entrega um instante comum. `app/api/views.py:991`, `app/chamados/juizes.py:649-661` |
| Derivação paralela | O predicado de espera existente é reutilizado. `app/api/views.py:1121`, `app/chamados/services/fio.py:226-252` |
| Selo sem mordida | R6, R10 e T1 possuem asserções que detectam as alterações propostas. `app/api/tests/test_rotulo_da_espera_no_app.py:152-153,217-233,254` |
| Campo com dois significados | `status_display` representa estado ou espera, conforme a regra da obra. Compatibilidade dos consumidores nativos [nao verificado]. `app/api/views.py:1118-1121`, `app/chamados/services/verbos.py:162-167` |

## 8. Resolução dos achados da i5

| Achado anterior | Resultado na i6 |
|---|---|
| Titular também gestor | Divergência autorizada pelo brief e selada por T2. `x_3_brief.md:11`, `app/api/tests/test_rotulo_da_espera_no_app.py:256-263` |
| Correção solicitada entre as cargas | Corrigido o caso específico. T1 usa a porta verdadeira e exige `False`. `app/api/tests/test_rotulo_da_espera_no_app.py:235-254` |
| Colisão GLPI | Continua na fila. `app/chamados/views.py:244-250` |
| Custo por pergunta morta datada | Continua na fila. `app/api/views.py:1094,1121` |

A resposta à pergunta sobre igualdade de `pode_solicitar_correcao` com a main **em todo caso é negativa**, pelo compartilhamento adicional do memo descrito a seguir. `app/chamados/juizes.py:957-978`, `app/api/views.py:1094,1121,1156`.

## 9. Novos bloqueios da i6 contra a main

### BLOQUEIA 1 — Rótulo de pendência simultâneo à autorização de correção

**Contraexemplo.** Um chamado aberto, uma disputa própria eleita, nenhuma correção utilizada e uma única pergunta viva de conversa, inicialmente sem resposta. `app/api/tests/test_rotulo_da_espera_no_app.py:58-70,100-106`, `app/chamados/models.py:2700-2706`.

1. O GET carrega a pergunta pendente pela consulta do app. `app/api/views.py:991`.
2. O colaborador responde por outro request. A porta grava texto, instante e ato de resposta. `app/api/views.py:2582-2596`, `app/chamados/services/disputa_emissao.py:1698-1739`.
3. O GET carrega o fio, agora com a pergunta respondida. `app/api/views.py:1007`.
4. O rótulo usa a instância pendente. A correção usa a respondida. `app/api/views.py:1094,1121,1156`.

| Campo | Main | i6 |
|---|---|---|
| `status_display` | Com o DP | Falta a sua resposta |
| `perguntas_disputa[0].respondida_em` | `null` | `null` |
| `pode_solicitar_correcao` | `True` | `True` |

`app/api/views.py:1121,1130-1156`, `app/chamados/models.py:2700-2706`, `app/chamados/services/verbos.py:114-122,162-167`.

A divergência entre payload e correção já era possível na main. A i6 acrescenta uma contradição explícita entre a cobrança de resposta e a disponibilidade de corrigir a única pergunta do cartão.

Há ainda a variante de uma pergunta nascida entre as cargas. Uma reabertura administrativa pode criar uma nova conversa após a consulta inicial. O rótulo então anuncia «Falta a sua resposta», com `perguntas_disputa` vazio. A main entregava «Com o DP» para esse chamado aberto. `app/chamados/services/acoes_disputa.py:271-284`, `app/api/views.py:991,1007-1017,1094,1121,1130-1149`.

Classificação por regressão demonstrável do contrato de apresentação. Reprodução em execução e ocorrência em produção [nao verificado].

### BLOQUEIA 2 — O rótulo pode alterar o julgamento da correção mesmo recebendo as instâncias da main

**Contraexemplo.** Disputa aberta, abaixo do teto, uma pergunta datada sem resposta, célula acusando furo e competência trancada. A fila ainda aguarda o encerramento. `app/chamados/juizes.py:1603-1607`, `app/chamados/services/competencia_trancada.py:305-330`, `app/api/tests/test_rotulo_da_espera_no_app.py:187-199`.

1. A consulta do app elimina a pergunta pelo C6. Seu memo da tranca é privado dessa consulta. `app/chamados/services/pergunta_no_app.py:65-67`, `app/chamados/juizes.py:1308-1332`.
2. O fio carrega a pergunta. Como ela está ausente de `perguntas_julgadas`, `perguntas_cartao` conserva a própria instância do fio. `app/chamados/services/fio.py:327-347`, `app/api/views.py:1094`.
3. O rótulo pergunta ao C6, que encontra a tranca e guarda o resultado `False` naquela instância. `app/api/views.py:1121`, `app/chamados/juizes.py:963-978,1603-1607`.
4. Entre o rótulo e a avaliação da correção, outro request administrativo reabre a competência. Existe porta para esse ato. `app/ponto/views.py:1546-1569`, `app/ponto/services/fechamento.py:1803-1819`.
5. Na i6, a correção reutiliza a instância que já tem o memo de morte. A chave do memo não inclui a situação da tranca no banco. Na main, esse julgamento ainda estava frio e poderia encontrar a competência reaberta. `app/api/views.py:1156`, `app/chamados/juizes.py:925-934,963-978`, `app/ponto/services/fechamento.py:1835-1842`.

Com uma única pergunta que volta a ser viva pela reabertura da competência, o resultado é este.

| Campo | Main | i6 |
|---|---|---|
| `pode_solicitar_correcao` | `False` | `True` |

`app/chamados/models.py:2700-2706`, `app/chamados/services/fio.py:226-237`, `app/chamados/juizes.py:1603-1607,963-978`.

A porta de correção na i6 pode receber o mesmo objeto que o rótulo acabou de julgar. Restaurar o argumento da main, portanto, não basta para restaurar integralmente o comportamento da main. `app/api/views.py:1094,1121,1156`.

Classificação por regressão do booleano. Reprodução em execução e ocorrência em produção [nao verificado].

## Placar final

- **BLOQUEIA 2.** Contradição entre rótulo e disponibilidade de correção, e alteração possível do julgamento da correção pelo memo aquecido pelo próprio rótulo. `app/api/views.py:1094,1121,1156`.
- **FILA 2.** Colisão GLPI e crescimento de consultas por pergunta morta datada. `app/chamados/views.py:244-250`, `app/chamados/juizes.py:1389-1505`.

O anexo da volta informa 21.003 testes verdes e Ruff zero para `b6b97eaa370cce3de5cead519ec4fdc606a57283`. `x_5_volta.txt:1`. Hash da cópia confirmado independentemente [nao verificado].

A verificação foi somente por leitura. Houve uma janela de 155 linhas sem justificativa prévia, em `app/chamados/juizes.py:1222-1376`, excedendo a dieta solicitada. Nenhum arquivo foi criado, editado ou apagado.

## 20/12 09:50 · sessao f02e3ebaf9c2 · - · - · origem=Ronald (tmux)

**E2** cabe no contrato mediante o deslocamento exclusivo do lançamento do `lanca.sh` pela ACORDA para a fatia b, pelo rito pétreo. A chamada da própria ACORDA continua registrada na a. O trecho `_executa` volta ao GO direto da main, preservando a trilha. A igualdade integral de `acorda.py` eliminaria também esse registro. `x_3_contrato_atual.md:11-16`, `app/docs/CORTES.md:756`, `bin/acorda.py:196-229,258-300`, `bin/codex_admissao.py:295-307`, `bin/codex_pergunta.sh:345-358`.

**E3** exige distinguir os recibos que cada porta efetivamente conhece.

- Suite VM conhece o RC temporário do subshell. Na pista conhece `host:id` e o recibo SSH. `bin/suite.sh:702-787,833-836,959-995`.
- Volta completa conhece `OUT.log`, `OUT.porque`, `OUT.fim` e RC composto. `--somente-host` conhece saída e RC da bateria. `bin/volta_intermediaria.sh:38-63,97-149`.
- Sombra conhece o RC da sua operação e, em `--rodar`, o caminho do `.out`. `bin/sombra.sh:605-615,636-652`.
- Host conhece a decisão da bateria e arquivos temporários do MUNDO. `bin/suite_impacto_host.sh:38-85,443-462`.
- ACORDA conhece o recibo gatilho e o lançamento seguinte. O `r.rc` deste último pertence ao `lanca.sh` da sessão. `bin/acorda.py:95-114,258-261`, `bin/codex_pergunta.sh:98-103`.
- `executa` recebe `--evidencia` antes do comando e a grava depois. A existência desse argumento não prova que aquela tentativa produziu o recibo. `bin/registro_job.py:429,518,675-680,706-709`.

Frase corrigida de E3: o recibo fica coberto quando há vínculo observado com a tentativa que o produziu. Caminho reutilizado, recibo antigo, rastro sem atribuição inequívoca e identidade insuficiente ficam INDETERMINADOS. Recibo sem registro apontando para ele permanece DESCOBERTO. A prova exige conservar a evidência da decisão além do vínculo do recibo. `x_3_contrato_atual.md:10`, `bin/registro_job.py:285,335-359,530-597`.

**E4** pode retirar o arquivo auxiliar, pois o contrato exige aviso, prazo e cobertura. Deve dizer expressamente que uma abertura perdida com rastro identificável conta como DESCOBERTO e a perda sem rastro é incalculável. A execução direta de `/bin/true` fornece contraexemplo à afirmação de que toda falha deixa rastro. `bin/registro_job.py:74-91,403,429-441,444,470,502,600-662`, `bin/tests/test_registro_job.sh:535-549`, `x_3_contrato_atual.md:10,30`.

**E9** fecha na origem chamando `recupera` dentro do prazo já iniciado pela `medida`, antes da leitura para o placar. Deve preservar o fechamento SEM CAUSA com RC nulo somente após comprovação de morte, mantendo externo, vivo e incerto abertos. `bin/registro_job.py:361-389,616-648`.

Os RED precisam de contraprovas adicionais.

- E2 cobra `argv[3:]` inteiro, pois `argv[-2:]` aceita o Python intermediário. `bin/tests/test_registro_job.sh:275`.
- E3 cobra associação positiva inequívoca e associação ambígua recusada, inclusive os três eventos do produtor real. `bin/tests/test_registro_job.sh:552-584`, `bin/acorda.py:258-261`.
- E4 cobra ausência de escrita auxiliar posterior ao orçamento mediante injeção, além do RC. O limite cronológico de 2,3 segundos sozinho deixa passar uma escrita indevida suficientemente rápida. `bin/tests/test_registro_job.sh:100-117`.
- E9 cobra recuperação persistida chamando somente `medida`. O R5 atual chama `recupera` diretamente. `bin/tests/test_registro_job.sh:121-159`.

Resultados de execução, cobertura real e equivalência sob carga [nao verificado].

## 20/12 09:49 · sessao ed169f0264ac · - · - · origem=Ronald (tmux)

## E1 — vermelho

A retirada de `anota` elimina a escrita específica dentro da vez, mas as variáveis de `--na-vez` pertencem a outro processo Bash. O pai recebe somente o RC traduzido pelo mecanismo de `_RCF`. É necessário definir como os fatos chegam ao fechamento sem alterar o RC, a prontidão do arquivo ou o repasse dos sinais. `bin/suite.sh:197-223,936-998`, `bin/trava_teste.sh:35-42`.

A anotação do PID após o nascimento do subshell também pode atrasar o repasse de sinais enquanto o executor já ocupa a vez. A identidade deve ser observada enquanto o processo existe, pois a coleta posterior pode encontrar o PID morto. `bin/suite.sh:962-979`, `bin/registro_job.py:315-325`.

### Sombra

- O dono efetivo é quem abriu o FD 8 e conseguiu o `flock`. A marca herdada evita adquirir novamente. `bin/sombra_trava.sh:21-39`.
- Na chamada direta, o fechamento cabe depois da devolução efetiva da trava, inclusive nos caminhos de saída de `falhou`, `--com-a-sombra` e do epílogo. `bin/sombra.sh:79,105,610-615,649-652`.
- Na chamada herdada, o filho já entra com a trava presa. Tanto a abertura quanto o fechamento atuais violam E1. Os produtores comprovados são `simular_folha` e `diff_janela_he_total`, além do comando arbitrário de `--com-a-sombra`. `bin/sombra.sh:77-79,610-615`, `bin/simular_folha.sh:67-76,96-101`, `bin/diff_janela_he_total.sh:17-22,41-42`.
- O dono efetivo precisa receber os fatos das chamadas filhas. A autoridade atual impede o ancestral de fechar um registro reservado em nome do filho. `bin/registro_job.py:127-136,297-299,344-359`.

**Frase corrigida** — A sombra reserva e conclui fora da ocupação da trava. Quando herdada, os fatos chegam ao dono efetivo, que publica após a devolução, com autoridade compatível com o registro. A costura deste caminho permanece [nao verificado].

## E5 — condicionado

O canal precisa ser independente das capturas em todos os chamadores. A volta captura stdout e stderr para julgar a expressão ancorada, e outros caminhos redirecionam a sua saída para arquivos. `bin/volta_intermediaria.sh:38-57,76-135`, `bin/suite.sh:307-317`, `bin/suite_impacto.py:290-306`.

Sem canal válido, inclusive os diagnósticos do próprio Bash ao abrir um descritor inválido, falhas de inicialização do Python e mensagens das portas precisam ficar fora da saída julgada. `bin/suite_impacto_host.sh:15-33`, `bin/suite.sh:42-70`, `bin/volta_intermediaria.sh:19-36`, `bin/sombra.sh:68-82`.

A prova atual usa descritor disponível. O RED precisa executar o caso de indisponibilidade real e conferir RC 1 e diagnóstico. `bin/tests/test_registro_job.sh:240-246`.

## E6 — condicionado

- Volta host, guardar RC bruto antes do `case`. Na volta composta, os fatos intermediários são `ruff_rc` e `testes_rc`. Um bruto único carece de demonstração. `bin/volta_intermediaria.sh:38-63,86-150`.
- Suite, zerar bruto, causa, prova e decisão no início de `_rp_executa`. Preservar identidade de todos os pedidos aceitos. O retorno SSH pode ser normalizado de 255 para 0, portanto precisa ser distinguido do RC autenticado do executor. `bin/suite.sh:701-724,735-800,833-857`.
- Sombra, colher RC do pipeline antes do `echo` em `--rodar`, preservando o RC final da porta. `bin/sombra.sh:644-652`.
- A causa AMBIENTE comprovada na ausência de bwrap ou antes do nascimento da suite precisa de decisão explicitamente declarada, com bruto nulo. `bin/suite_impacto_host.sh:313`, `bin/suite.sh:887,927,932`.
- Corrigir também a API Python `fecha_porta`, o fallback de `termina` e a CLI. Atualmente valores brutos ausentes podem ser substituídos pelo RC final ou anotação anterior. A exigência de decisão abrange somente RC zero. `bin/registro_job.py:344-353,407-414,727-732`.

O RED deve incluir causa não verde sem decisão, sinal com bruto não observado e repetição de pista com falha antes da segunda coleta. R11 atualmente exige bruto zero no caso de TERM, e R13 depende da anotação que E1 retira. `bin/tests/test_registro_job.sh:420-433,479-493`.

Nenhum selo executado. Resultado sob concorrência e carga [nao verificado].

## 20/12 09:49 · sessao 6fc6110d21e3 · - · - · origem=Ronald (tmux)

**E7 precisa de correção.** A suite mede dois fatos, `SHA_RUN` e `ARVORE_RUN`, e os reconfere sob a trava. O registro atualmente aceita somente SHA hexadecimal e seu fechamento não recebe árvore. A rota da pista também conhece o SHA da fotografia e termina antes da medição VM. (`bin/suite.sh:180-208,593-679,875-876,935-944`, `bin/registro_job.py:269-286,344-359,727-732`).

Frase corrigida — Entregar no fechamento a árvore declarada pela medição existente, com SHA quando conhecido, e distinguir a execução efetivamente confirmada. Propagar a obra pela variável exclusiva do registro nos dois sentidos suite/volta, inclusive pelo seletor Python. Preservar `CODEX_OBRA` e os argumentos. (`bin/suite.sh:50-64,307-314`, `bin/vizinhos_da_volta.py:27-33`, `bin/suite_impacto.py:298-305`, `bin/volta_intermediaria.sh:27-42,100-109`, `bin/suite_impacto_host.sh:26`).

O motivo interno `volta-inteira <base>` contém uma base, e tratá-la como identificador de obra é incorreto. (`bin/suite.sh:54-55,372-377`).

**E8 fecha o bloqueio de compatibilidade**, desde que os três arquivos voltem às responsabilidades originais demonstradas pelo x_6.

- `bin/tests/test_suite_impacto_host_mundo.sh` — reverter as duas variantes, a cópia do escritor, as verificações JSON, a marca adicional e o acoplamento com R18. Preservar a fotografia SHA, a montagem real, o teto, os controles de saída/RC/SHA e a propagação do RC na chamada manual. (`:6-12,16-218,225-227,408-426,567-687,689-703`).
- `bin/tests/test_suite_impacto.py` — reverter a cópia de todos os módulos, a preparação exclusiva do registro e o teste adicional de JSON. Preservar as provas originais de decisão, diagnóstico, isolamento e limpeza. (`:89-91,117-119,992-1010,1059-1115`).
- `bin/tests/test_volta_intermediaria_rc.sh` — restaurar o TMPDIR original e a fixture que copia somente a volta. Retirar a contagem obrigatória de 40 registros. Preservar a matriz de RC, diagnóstico, vereditos e mutantes. (`:11-37,43-170,171-189`).

Com escritor copiado em alguma fixture, continuam necessários o destino descartável explícito, as dependências locais e a limpeza do ambiente de registro herdado. Seu destino padrão pode apontar para a árvore viva. (`bin/registro_job.py:59-68`, `bin/colher_rc.py:15-16,66-83`). Esses cuidados pertencem à prova do escritor em `bin/tests/test_registro_job.sh:179-198,355-386,606-615`.

**REDs insuficientes.**

- O R17 atual entra pela volta diretamente e substitui a suite por um dublê. Passaria com a transmissão suite→volta quebrada; também aceita árvore nula. (`bin/tests/test_registro_job.sh:589-603`). A prova deve usar a suite real, conferir cadeia de obra e IDs, árvore medida e `CODEX_OBRA` observado pelo job.
- Aceitar uma entrega antiga sozinha também passaria com um leitor que sempre devolvesse zero. Preservar os casos negativos de saída, RC e SHA; preservar a prova do despacho manual e montagem real. (`bin/tests/test_suite_impacto_host_mundo.sh:174-192,631-703`, `app/docs/LEIS.md:99`).
- Transferir a prova sem escritor para R18 com as portas e descartáveis existentes, exercitando o corpo da porta e conferindo o RC e a saída tanto verde quanto vermelha. O R18 atual depende do juiz da montagem ou de bwrap real, com timeout de 120 segundos. (`bin/tests/test_registro_job.sh:355-386,606-615`).

A identidade byte a byte com a main fora dos hunks apresentados, a execução dos REDs e seus tempos sob carga estão [nao verificado].

## 20/12 09:46 · sessao e4d15324a40a · DIA-FILA-ABANDONO-COMPETENCIA · verificador · origem=Code

RESUMO: bloqueia 2 | fila 3 | proximo: fechar a guarda sobre o intervalo real da ausencia e reler a empresa sob trava | onde: app/ponto/management/commands/marcar_abandono_provisorio.py:90

## 1. Ainda existe caminho que mexe em competência entregue?

**Sim. Dois caminhos sobrevivem à cura.** A guarda funciona para o lançamento de um único dia quando a empresa do colaborador permanece estável. Os dois escapes estão no alcance efetivo da reabertura e na identificação da empresa. `app/ponto/management/commands/marcar_abandono_provisorio.py:73-107`

### BLOQUEIO 1 — Reabertura de falta que atravessa competências

O comando consulta a competência do dia solicitado. A porta pode reabrir uma ausência preexistente cujo intervalo é maior que esse dia. `app/ponto/management/commands/marcar_abandono_provisorio.py:90-107`, `app/ponto/services/ausencia.py:576`

**Reprodução pela porta real, deduzida estaticamente:**

1. Empresa com corte 21, competência 10 sem TXT e competência 11 entregue. `app/ponto/janelas.py:36-45`
2. Turno aberto desde 19/10 às 07h. Preparar uma falta rejeitada de 20/10 a 21/10. A porta admite faltas de vários dias. `app/ponto/services/ausencia.py:245-257`, `app/ponto/views.py:2550-2557`
3. Executar `marcar_abandono_provisorio --apply` em 24/10. O primeiro dia candidato é 20/10, pertencente à competência 10. K6 permite a passagem. `app/ponto/management/commands/marcar_abandono_provisorio.py:86-99`
4. A porta encontra a rejeitada pela igualdade de colaborador, tipo e data inicial. O intervalo consultado para sobreposição é o do novo pedido de um dia. `app/ponto/services/ausencia.py:495-559`
5. `_reabrir` acrescenta a descrição e muda o estado da linha original, preservando seu `data_fim`. A falta de 20 a 21/10 passa a cobrir novamente 21/10, que pertence à competência entregue. `app/ponto/services/ausencia.py:1547-1557`, `app/ponto/models.py:909-923`

O efeito ultrapassa a descrição. A ausência deixa de ser rejeitada, volta a suspender cobranças em todo o intervalo e seu salvamento dispara o julgamento dos dias cobertos. `app/ponto/turnos.py:2599-2623`, `app/ponto/signals.py:151-183`

O contador pode inclusive indicar que 21/10 foi ignorado, embora a reabertura anterior já tenha alcançado esse dia. `_reabrir` devolve `_criada=False`. `app/ponto/management/commands/marcar_abandono_provisorio.py:94-109`, `app/ponto/services/ausencia.py:1556`

**Motivo do bloqueio:** alteração de ausência que cobre competência entregue, pela porta efetivamente utilizada pelo comando. Execução da reprodução e existência desse intervalo no acervo raspado [nao verificado].

### BLOQUEIO 2 — Empresa alterada depois da seleção

A instância de `Colaborador` é carregada antes das travas de empresa e permanece na lista `abandonos`. A porta de ausência trava o colaborador posteriormente, sem renovar a empresa dessa instância antes de criar a linha. `app/ponto/management/commands/marcar_abandono_provisorio.py:38-74`, `app/ponto/services/ausencia.py:479-486`

**Reprodução pela porta real, deduzida estaticamente:**

1. Colaborador da empresa A com abandono elegível. A competência correspondente está aberta em A e entregue em B. O comando carrega o colaborador. `app/ponto/management/commands/marcar_abandono_provisorio.py:38-68`
2. Antes da aquisição das travas da linha 73, efetuar uma transferência para um posto da empresa B. A porta real de transferência atribui a nova empresa e grava pelo `salvar_inteiro`. `app/colaboradores/views.py:1514-1529`
3. A transferência termina. O comando retoma com a instância antiga, trava A e consulta K6 para A. `app/ponto/management/commands/marcar_abandono_provisorio.py:73-93`
4. A porta trava o colaborador pelo PK, mas continua usando o objeto antigo. O INSERT grava a ausência vinculada ao colaborador, cujo cadastro agora pertence a B. `app/ponto/services/ausencia.py:84-94`, `app/ponto/services/ausencia.py:627-638`, `app/ponto/services/ausencia.py:706`
5. A folha de B seleciona os colaboradores pela empresa do cadastro. A ausência acaba pertencendo a um colaborador cuja competência em B está entregue. `app/folha/export.py:833`, `app/folha/export.py:904`

A trava tomada por `salvar_inteiro` permite serializar os atos sobre o colaborador. Falta ao comando a releitura do cadastro depois de adquirir essa trava. A própria autoridade de travamento documenta essa necessidade. `app/colaboradores/services/colaborador.py:84-91`, `app/colaboradores/services/colaborador.py:152-161`, `app/chamados/models.py:3249`

**Motivo do bloqueio:** escrita em competência entregue utilizando a autorização de outra empresa. Execução concorrente e ocorrência em produção [nao verificado].

### Demais fronteiras

| Situação | Resultado pela leitura |
|---|---|
| Corte diferente de 21 | Respeitado pela janela da empresa, incluindo a passagem dezembro/janeiro. `app/ponto/janelas.py:22-75` |
| Virada do dia | O laço termina antes de `hoje`, capturado no início do comando. `app/ponto/management/commands/marcar_abandono_provisorio.py:27-29`, `:86-89` |
| Competência administrativamente reaberta, TXT vigente | Continua entregue. Reabrir período altera `PeriodoFechado` e `FechamentoMensal`. `app/ponto/services/fechamento.py:1803-1823`, `app/folha/export.py:700-706` |
| TXT vigente invalidado sem substituta | K6 responde falso. A competência fica elegível ao lote. `app/folha/export.py:676-706` |
| TXT substituído por outro vigente | K6 responde verdadeiro pelo registro mais recente. `app/folha/models.py:203-226`, `app/folha/export.py:703-706` |
| Ausência viva de vários dias | A sobreposição devolve a existente, sem salvá-la nesse caminho. `app/ponto/services/ausencia.py:589-599` |
| Ausência rejeitada de vários dias | Aplica-se o bloqueio 1. `app/ponto/services/ausencia.py:576`, `:1547-1557` |

## 2. A resposta em `entregues` pode envelhecer?

**Para uma tripla estável, os escritores de produção encontrados respeitam a trava.**

- A geração do TXT pela tela abre transação, trava a empresa e posteriormente registra a exportação. `app/folha/views.py:125-127`, `:156-157`, `:300-303`
- A regeneração do TXT também trava a empresa antes de registrar a substituta e invalidar a anterior. `app/folha/management/commands/regerar_txt_dominio.py:64-75`, `:123-129`
- O comando mantém a trava até o encerramento da transação. `app/folha/export.py:599-618`, `app/ponto/management/commands/marcar_abandono_provisorio.py:22`

As portas de modelo `registrar` e `invalidar` dependem da disciplina dos chamadores quanto à trava. Seus chamadores de produção localizados fazem essa aquisição. `app/folha/models.py:143-188`, `app/folha/views.py:157`, `app/folha/management/commands/regerar_txt_dominio.py:67`

A chave do cache contém empresa, mês e ano. Todas as empresas presentes nas tuplas de `abandonos` são travadas previamente, em ordem crescente. O conjunto efetivo pode envelhecer pela transferência descrita no bloqueio 2. `app/ponto/management/commands/marcar_abandono_provisorio.py:68-93`

A edição do corte cadastral da própria empresa grava a linha de `Empresa`, que é a linha travada pelo comando. A aquisição dessa trava precede a leitura da competência. `app/colaboradores/views.py:578`, `app/colaboradores/services/estrutura.py:18-22`, `app/folha/export.py:612-613`, `app/ponto/management/commands/marcar_abandono_provisorio.py:73-90`

## 3. Quem escreve e quem lê

Censo dos valores envolvidos na alteração e das portas diretamente acionadas.

| Campo ou valor | Escritor/derivador | Leitor e significado |
|---|---|---|
| `Batida.timestamp`, `tipo` | `app/ponto/registro_batida.py:223-225` | Núcleo do turno e corte de 72 horas. `app/ponto/turnos.py:292-330`, `app/ponto/management/commands/marcar_abandono_provisorio.py:55-58` |
| `Turno.data_turno`, `entrada`, `aberto` | `app/ponto/turnos.py:319-331` | Comando deriva o intervalo de abandono. `app/ponto/management/commands/marcar_abandono_provisorio.py:51-62` |
| `Colaborador.empresa_id` | Cadastro e transferência pela porta `salvar_inteiro`. `app/colaboradores/views.py:1432`, `:1461`, `:1516-1517` | Trava, competência do fato e folha. `app/ponto/management/commands/marcar_abandono_provisorio.py:73-93`, `app/folha/export.py:904` |
| `situacao`, `usuario`, `onboarding_completo` | Cadastro, desligamento e conclusão de onboarding. `app/colaboradores/views.py:1322`, `app/colaboradores/services/desligamento.py:230`, `app/colaboradores/models.py:420-426` | Seleção inicial dos elegíveis. `app/ponto/management/commands/marcar_abandono_provisorio.py:38-42` |
| `Empresa.dia_inicio_competencia` | Cadastro de empresa. `app/colaboradores/views.py:578`, `:593` | Autoridade `corte_da_empresa` e `janela_atual`. `app/ponto/janelas.py:48-75` |
| `(mes, ano)` do fato | `competencia_do_fato` delega a `competencias_do_intervalo`. `app/ponto/services/fechamento.py:1983-1993`, `app/ponto/services/dia_pago.py:748-765` | K6 recebe mês e ano do fim da janela. `app/ponto/management/commands/marcar_abandono_provisorio.py:90-93` |
| `ExportacaoDominio.empresa`, `mes`, `ano`, `gerado_em`, `pk` | `ExportacaoDominio.registrar` e modelo. `app/folha/models.py:75-86`, `:174-188` | Vigência por tripla e desempate por instante/PK. `app/folha/models.py:203-226` |
| `invalidada_em`, `invalidada_motivo`, `substituida_por` | `ExportacaoDominio.invalidar`. `app/folha/models.py:143-170` | K6 consulta a invalidade do vigente. `app/folha/export.py:700-706` |
| Registro de trava da empresa | `travar_entrega`. `app/folha/export.py:599-618` | `entregas_travadas`, `entrega_travada_antes`, porta de ausência e testes. `app/folha/export.py:621-642`, `app/ponto/services/ausencia.py:89-94` |
| `entregues` | O próprio comando, pela resposta de K6. `app/ponto/management/commands/marcar_abandono_provisorio.py:76`, `:91-93` | Guarda imediatamente anterior à porta. `app/ponto/management/commands/marcar_abandono_provisorio.py:94-99` |
| `Ausencia.data`, `data_fim`, `dias_corridos` | Porta de ausência e derivação no modelo. `app/ponto/services/ausencia.py:245-257`, `:627-629`, `app/ponto/models.py:909-922` | Juiz de cobertura, sobreposição e fechamento. `app/ponto/turnos.py:2611-2623`, `:2922-2972` |
| `tipo`, `minutos`, `status` | Porta, juiz do estado inicial e transição; minutos derivados na aprovação. `app/ponto/services/ausencia.py:627-635`, `:1087-1105`, `:1160-1175`, `app/ponto/models.py:892-902` | Folha lê aprovadas e cobrança lê não rejeitadas. `app/ponto/turnos.py:2599-2607`, `app/ponto/services/fechamento.py:875-877` |
| `descricao` e marcador `[ABANDONO_PROVISORIO]` | Comando fornece o texto; porta grava ou acrescenta na reabertura. `app/ponto/management/commands/marcar_abandono_provisorio.py:104`, `app/ponto/services/ausencia.py:1547-1549` | Teste identifica linhas pelo prefixo. `app/ponto/tests/test_abandono_nucleo.py:80-83` |
| `chamado_origem` | Emissores de `turno_aberto_24h` originam o chamado; comando seleciona o mais recente; porta grava a FK. `app/ponto/management/commands/processar_alertas_avancados.py:131-136`, `app/ponto/management/commands/emitir_turno_aberto_retroativo.py:152-155`, `app/ponto/management/commands/marcar_abandono_provisorio.py:80-83`, `app/ponto/services/ausencia.py:637-638` | Trilha de criação registra a origem. `app/ponto/services/ausencia.py:732-740` |
| `registrado_por` e trilha | Bot obtido pelo comando, porta de ausência e escritor canônico de auditoria. `app/ponto/management/commands/marcar_abandono_provisorio.py:31-36`, `app/ponto/services/ausencia.py:732-740`, `app/core/observ.py:94-108` | Auditoria do nascimento e da decisão. `app/ponto/services/ausencia.py:1182-1186` |
| `_criada` | Porta de ausência. `app/ponto/services/ausencia.py:598`, `:745`, `:1556` | `garantir_ausencia` devolve o booleano e o comando conta somente nascimentos. `app/ponto/services/ausencia.py:754-763`, `app/ponto/management/commands/marcar_abandono_provisorio.py:108-109` |

### Contadores e contrato textual

- `Candidatos` conta colaboradores com entrada suficientemente antiga, inclusive os que ainda são excluídos pelo mínimo de quatro dias. `app/ponto/management/commands/marcar_abandono_provisorio.py:55-66`
- `Ausencias criadas` conta linhas novas. Reaberturas ficam fora dessa contagem. Os leitores textuais de C5 e C7 conservam o contrato anterior. `app/ponto/services/ausencia.py:1556`, `app/ponto/tests/test_lost_update_ausencia_c5.py:392-395`, `app/ponto/tests/test_lost_update_ausencia_c7.py:91-93`
- `Dias em competencia entregue ignorados` conta pedidos por colaborador-dia recusados antes da porta, incluindo pedidos que encontrariam uma ausência existente. O rótulo novo é coerente com a mudança de alcance. `app/ponto/management/commands/marcar_abandono_provisorio.py:94-96`, `:116`

**Campo com dois significados identificado:** o `dia` do pedido é um dia isolado, enquanto a linha rejeitada que a porta reabre representa um intervalo. Essa diferença produz o bloqueio 1. `app/ponto/services/fechamento.py:1976-1993`, `app/ponto/services/ausencia.py:576`

## 4. Remover `alcancado_antes` altera datas em competência aberta?

O conjunto de datas candidatas permanece igual. A mudança remove a autorização automática para os dias alcançados pela regra antiga. Com K6 falso, a chamada recebe os mesmos valores de antes. Anexo x_1, `app/ponto/management/commands/marcar_abandono_provisorio.py:55-107`.

| Caso | Resultado |
|---|---|
| Entrada diurna em 19/10 às 07h, execução em 23/10 | 20, 21 e 22/10. `app/ponto/tests/test_abandono_nucleo.py:235-242` |
| Entrada de madrugada em 20/10 às 00h50, pertencente ao turno de 19/10 | O dia inicial é 19/10 pelo juiz do turno. `app/ponto/turnos.py:292-330`, `app/ponto/tests/test_abandono_nucleo.py:89-91` |
| Mesmo caso, após 71h59 | Nenhuma ausência. `app/ponto/tests/test_abandono_nucleo.py:85-93` |
| Mesmo caso, exatamente após 72h | 20, 21 e 22/10, quando abertas. `app/ponto/tests/test_abandono_nucleo.py:94-97` |
| Entrada diurna há exatamente 72h, com diferença de três datas | Aguarda o requisito adicional de quatro dias. `app/ponto/management/commands/marcar_abandono_provisorio.py:57-66` |

Há uma consequência indireta em intervalos mistos. Uma falta rejeitada iniciada em 20/10 entregue, estendida até 22/10 aberto, permanece rejeitada pela cura. Os dias 21 e 22 podem então receber linhas isoladas, pois a sobreposição exclui rejeitadas. A representação das faltas abertas pode mudar nesse caso, em decorrência da preservação da competência entregue. `app/ponto/management/commands/marcar_abandono_provisorio.py:94-107`, `app/ponto/turnos.py:2963-2972`

**Fila 1 — Relógio e fotografia do candidato.** `agora` e `hoje` são duas leituras do relógio. Além disso, o turno é selecionado antes das travas e sem fornecer `ate=agora`. Uma saída registrada entre a seleção e a escrita pode tornar o candidato obsoleto. É comportamento preexistente, sem evidência de regressão desta alteração. `app/ponto/management/commands/marcar_abandono_provisorio.py:27-29`, `:48-74`, `app/ponto/turnos.py:1864-1879`. Ocorrência [nao verificado].

## 5. Dry-run e `--apply` respondem igual?

**Sim, para a mesma fotografia inicial, quanto à guarda, às chamadas da porta e aos contadores calculados dentro da transação.** A distinção de modo ocorre no final, com rollback explícito no dry-run. `app/ponto/management/commands/marcar_abandono_provisorio.py:22`, `:73-127`

O consumidor de ausência também agenda suas ações posteriores por `on_commit`, que somente executam após confirmação da transação. `app/ponto/signals.py:289-318`

O teste C5 exige preservação do acervo e inexistência do bot após o dry-run. Também exige rollback integral quando a segunda reabertura falha durante o apply. `app/ponto/tests/test_lost_update_ausencia_c5.py:379-411`

Os bloqueios 1 e 2 existem na execução da regra compartilhada. O apply pode consolidar seus efeitos. A igualdade entre duas execuções feitas em instantes diferentes depende dos dados encontrados. `app/ponto/management/commands/marcar_abandono_provisorio.py:27-29`, `:99-127`

## 6. Os testes mordem? [nao verificado]

### Asserções alteradas

| Teste ou asserção | Veredicto | [nao verificado]
|---|---|
| `_rodar_abandono`, igualdade das datas | Preservada integralmente. `app/ponto/tests/test_abandono_nucleo.py:109-114` |
| R5, somente competência 10 entregue, 23/10 | Continua exigindo 21 e 22, com um ignorado. Sem afrouxamento. `app/ponto/tests/test_abandono_nucleo.py:124-126` |
| Mesmo R5, 24/10 | Continua exigindo 21, 22 e 23, com um ignorado. Sem afrouxamento. `app/ponto/tests/test_abandono_nucleo.py:125-127` |
| R5, competências 10 e 11 entregues, 23/10 | Continua exigindo zero faltas e três ignorados. `app/ponto/tests/test_abandono_nucleo.py:148-157` |
| Mesmo R5, 24/10 | Endureceu: zero faltas e quatro ignorados. `app/ponto/tests/test_abandono_nucleo.py:155-158` |
| Consultas de K6 sob trava | Preservadas as asserções existentes e acrescentada cardinalidade exata de duas consultas na execução observada de 23/10. `app/ponto/tests/test_abandono_nucleo.py:148-156` |
| Ausência antiga em entregue | Exige inexistência de qualquer ausência, além do contador. `app/ponto/tests/test_abandono_nucleo.py:168-170` |
| Reabertura em entregue | Exige status preservado, igualdade de todas as linhas e trilhas e ausência de chamadas à porta. Morde diretamente. `app/ponto/tests/test_abandono_nucleo.py:192-201` |
| Duas empresas | Exige datas distintas, ordem das travas, precedência sobre colaboradores e contador. `app/ponto/tests/test_abandono_nucleo.py:226-232` |
| Volta 2, preparo da ordem | Acrescentou a asserção de registro vazio de colaboradores antes do comando e preservou as demais. Sem afrouxamento. `app/ponto/tests/test_abandono_nucleo.py:212-232` |

O primeiro R5, com apenas a competência 10 entregue, tem vermelho esperado na base pelo rótulo textual, pois suas datas e contagens antigas continuam corretas. A demonstração comportamental da cura vem dos demais REDs. Anexo x_1, `app/ponto/tests/test_abandono_nucleo.py:124-158`.

A cura do preparo da volta 2 é legítima. O segundo cadastro trava o maior colaborador para numerar a matrícula. `ato_da_fixture()` aceita zero donos e retira somente os sentinelas adquiridos dentro do preparo. `app/colaboradores/models.py:427-439`, `app/chamados/tests/_ato_da_fixture.py:16-27`

O outro teste de trava cria um único colaborador, usa batida por `bulk_create` e verifica a ordem da consulta de K6. O mesmo resíduo do segundo cadastro não aparece nesse preparo. `app/ponto/tests/test_abandono_nucleo.py:55-78`, `:130-154`

### Mutantes

| Mutação | Resultado deduzido |
|---|---|
| Desligar a guarda de entrega | Morre nas asserções de criação, preservação e datas. `app/ponto/tests/test_abandono_nucleo.py:169`, `:197-200`, `:226` |
| Consultar K6 a cada dia | Morre na cardinalidade das consultas. `app/ponto/tests/test_abandono_nucleo.py:156` |
| Travar empresas individualmente na ordem dos colaboradores | Morre na ordem esperada das empresas. `app/ponto/tests/test_abandono_nucleo.py:228` |
| Adquirir a trava depois da primeira ausência | Morre na ordem das empresas ou na precedência sobre colaboradores. `app/ponto/tests/test_abandono_nucleo.py:228-231` |
| Retirar `ato_da_fixture()` | Deve morrer no registro residual do cadastro. `app/ponto/tests/test_abandono_nucleo.py:223`, `app/colaboradores/models.py:436` |

### Fila 2 — Lacunas do selo

Há mutantes sobreviventes **por inspeção estática**, com execução [nao verificado].

- Fixar o ano em 2026 na chave de K6. Os casos de entrega do comando usam exclusivamente 2026. `app/ponto/tests/test_abandono_nucleo.py:85-242`
- Fixar o corte em 21. As duas empresas dos testes usam esse mesmo corte. `app/ponto/tests/test_abandono_nucleo.py:21-22`, `:209-210`
- Multiplicar `ignorados_entregue` por dez apenas na impressão. As asserções por substring aceitam `10`, `30` e `40` nas verificações de `1`, `3` e `4`, respectivamente. `app/ponto/tests/test_abandono_nucleo.py:126-127`, `:157-158`, `:170`, `:201`, `:232`

Faltam também casos do comando para TXT invalidado e reabert

[truncado em 20000 de 25211 caracteres]

## 20/12 09:46 · sessao dd444dcee8ec · ESMERIL-DA-FABRICA · leitura · origem=Code

RESUMO: redesenhar | proximo: conferir o encaixe do registro nas portas que ja lancam e colhem os jobs | onde: bin/acorda.py:196

## 1. MESMA CLASSE? SIM.

O gatilho do laço está satisfeito pela classe. Os dois laudos têm dez bloqueios, embora o arquivo do `onde:` tenha mudado. O corte Ronald de 19/12 prevê expressamente essa situação e vale desde a próxima colheita de toda obra viva. (`app/docs/CORTES.md:854-857`, `CLAUDE.md:214-219`).

| Classe recorrente | Laudo anterior, a11 | Último laudo, a15b |
|---|---|---|
| Cobertura inferida incorretamente | B7: “Cobertura falsa” | B2: “A identidade da tentativa continua insuficiente para medir cobertura”. `bin/registro_job.py:530-597` |
| Perdas invisíveis | B6: “Abertura perdida desaparece do censo” | B3: “O arquivo de perdas pode perder contagens e ultrapassar o prazo”. `bin/registro_job.py:74-91` |
| Interferência nas travas | B4: “Ordem da trava e rc 75” | B4: “A espera do registro altera a ocupação de travas reais”. `bin/suite.sh:210-223` |
| Lançamento anunciado prematuramente | B5: “ACORDA pode declarar lançado sem lançar” | B5: “A ACORDA ainda anuncia o lançamento antes de o lançador nascer”. `bin/acorda.py:196-229` |
| RC registrado incorretamente | B9: “RC bruto incorreto” | B7: “A classe do RC bruto incorreto permanece”. `bin/volta_intermediaria.sh:42-62` |
| Incompatibilidade entre versões | B2: “Regressão da bateria de host” | B9: “R18 exige uma entrega que o executor anterior não produz”. `bin/tests/test_suite_impacto_host_mundo.sh:174-196` |
| Contrato incompleto | B8 e B10: reconciliação e declaração incompletas | B8 e B10: declaração e recuperação incompletas. `bin/registro_job.py:280-286,616-662` |

A cura do caso específico do Docker 3→1, da importação inválida e da cópia antiga examinada pelo executor novo deixou outros casos das mesmas classes. As três últimas voltas incluíram novas condições e testes sem eliminar essas causas. (`bin/tests/test_registro_job.sh:479-621`, `bin/registro_job.py:349-351`, `bin/tests/test_suite_impacto_host_mundo.sh:163-196`).

## 2. Triagem dos dez bloqueios

Aplico o PRINCÍPIO 7b. Regressão criada pela volta, bug provado no caminho da fatia e entrega obrigatória incompleta bloqueiam. Reprodução exclusivamente em memória, com ausência de produtor demonstrada, pode ir à fila. A dúvida bloqueia. (`CLAUDE.md:162-170`).

A frequência abaixo distingue chamadas previstas pelo código de ocorrências efetivamente medidas. Instalação da candidata, quantidade de jobs executados e incidência das falhas em produção são [nao verificado].

| Nº | Conferência do código, produtor e consequência | Destino |
|---|---|---|
| **1** | **Confirma.** A ACORDA escreve três eventos por lançamento. A cobertura consome um registro por linha, inclusive SHA_PLANO e RESERVADO. Com uma tentativa corretamente registrada, pelo menos duas linhas sobram no contraexemplo. Produtor ordinário, a cada lançamento efetivo. Erro determinístico da medida. `bin/acorda.py:258-261`, `bin/registro_job.py:579-597` | **BLOQUEIA** |
| **2** | **Confirma.** Caminho e intervalo temporal admitem associação entre tentativas diferentes. O último intervalo é ilimitado. A preparação anterior de um `lanca.sh` também pode deixar uma etapa registrada como descoberta. Produtores são os relances, recibos e etapas da esteira. Frequência [nao verificado]. Pode esconder job perdido ou declarar descoberta falsa. `bin/registro_job.py:530-597` | **BLOQUEIA** |
| **3** | **Confirma.** A escrita de perdas ocorre depois do orçamento da abertura e ignora o tamanho efetivamente escrito. Pode atrasar o job e subcontar perdas. A ACORDA tem chamada prevista a cada minuto, mas a frequência de abertura frustrada, escrita parcial ou disco cheio é [nao verificado]. `bin/registro_job.py:74-91,391-405,429-439,600-614`, `app/config/crons.py:346` | **BLOQUEIA** |
| **4** | **Confirma.** A suite escreve o bruto enquanto ocupa a vez. A sombra fecha o registro antes de devolver o descritor da trava. Uma espera adicional pode fazer outro job perder a vez ou alcançar o timeout. Caminho ordinário de suite VM e operações da sombra com trava. Concorrência efetiva nesses limites [nao verificado]. `bin/suite.sh:210-223`, `bin/trava_teste.sh:35-42`, `bin/sombra.sh:68-79,592-641`, `bin/sombra_trava.sh:21-38` | **BLOQUEIA** |
| **5** | **Confirma.** O titular anuncia o PID do Python intermediário. O Bash ainda depende da reserva e de um fork posterior. O TERM nessa janela pode impedir seu nascimento, tendo a trilha registrado LANCADO. Produtor a cada lançamento da ACORDA. Incidência da janela [nao verificado]. Pode impedir execução e declarar consumo indevido. `bin/acorda.py:196-229,260-261`, `bin/codex_admissao.py:295-302`, `bin/registro_job.py:429-463`, `bin/rc_sem_colher.py:299-305` | **BLOQUEIA** |
| **6** | **Confirma o ramo defeituoso.** Se a alocação do descritor falhar, o aviso do registro volta à saída examinada pela expressão ancorada. Com a sequência descrita no laudo, vermelho 1 vira infra 71. Toda volta com bateria de host alcança a tentativa de alocação. Ocorrência conjunta das falhas [nao verificado]. `bin/volta_intermediaria.sh:38-55`, `bin/suite_impacto_host.sh:27-33` | **BLOQUEIA** |
| **7** | **Confirma.** A volta captura o RC após a tradução. Uma nova tentativa de pista pode terminar antes de substituir o bruto anterior. A CLI exige declaração específica somente para zero. Há produtores nas voltas de host e repetições de pista. Frequência [nao verificado]. O registro pode mentir sobre RC e causa. `bin/volta_intermediaria.sh:42-62`, `bin/suite.sh:680-698,702-717,833-842`, `bin/registro_job.py:727-732` | **BLOQUEIA** |
| **8** | **Confirma.** A suite calcula SHA e descrição da árvore, mas deixa a árvore fora da abertura. Também existe chamada de volta que perde a obra declarada pelo motivo. A primeira omissão alcança as suites instrumentadas que chegam à execução VM. A segunda depende da combinação de argumentos indicada no laudo. Frequência efetiva [nao verificado]. Declaração obrigatória incompleta ou incorreta. `bin/suite.sh:54-64,307-310,934-944`, `bin/volta_intermediaria.sh:27-42` | **BLOQUEIA** |
| **9** | **Confirma a incompatibilidade.** O executor usa o helper da própria árvore. A exigência da nova linha foi acrescentada pelo diff fornecido. Uma entrega válida do produtor anterior é recusada pelo leitor novo. Qual versão estava instalada na prova a15 [nao verificado]. Pode tornar vermelha uma bateria anteriormente verde. `bin/suite_impacto_host.sh:302,443-450`, `bin/tests/test_suite_impacto_host_mundo.sh:174-196` | **BLOQUEIA** |
| **10** | **Confirma.** A medida identifica registros recuperáveis sem recuperá-los. A porta local `executa` permite produzir esse estado. Seu uso efetivo pela sessão [nao verificado]. A recuperação na medida é entrega explícita do contrato, `x_3_contrato.md:23`. `bin/registro_job.py:365-389,429,616-662` | **BLOQUEIA** |

**Resultado sob o contrato vigente — dez bloqueios permanecem.** Os itens puramente de medida também impedem a entrega, pois o censo fechado e o percentual medido pelo registro integram o PRONTO. (`app/docs/CORTES.md:756`, `CLAUDE.md:162-167`).

### O que cabe na fila

- Campos de recursos nulos, reconciliação de externos e retenção podem permanecer como saldo adiado pela decisão D9 de `x_4_relatos.md`. A recuperação local na medida continua obrigatória. O saldo de externos ainda impede declarar cumprido o PRONTO integral. (`bin/registro_job.py:280-286,302-313,365-372`, `app/docs/CORTES.md:756`).
- F1, F3 e F4 dos laudos podem seguir para a fila, pelos respectivos produtores defeituosos ou incidência em produção [nao verificado]. Voltam a bloquear se a conferência demonstrar regressão por uma porta real. (`CLAUDE.md:162-170`, `bin/registro_job.py:222-240,248-286,344-359`).
- Custo e retenção, F2, permanecem saldo, ressalvado o custo que já interfere nas travas, tratado no bloqueio 4. (`bin/registro_job.py:103-116,199-215,374-389`, `bin/retencao_disco.py:397-405`).

### Quanto afeta

A unidade pertinente é tentativa de job, correspondente ao próprio aval. O corte de medir impacto antes da decisão do laço exige números na fonte. (`app/docs/CORTES.md:744,756`).

- ACORDA tem **1.440 chamadas previstas por dia**, potencialmente 4.320 em três dias. Isso permite dimensionar a exposição do instrumento, independentemente da quantidade de lançamentos efetivos. (`app/config/crons.py:346`).
- Cada lançamento efetivo gera três linhas de disparo, produzindo pelo menos dois descobertos falsos no contraexemplo do bloqueio 1. (`bin/acorda.py:258-261`, `bin/registro_job.py:579-597`).
- A sombra possui chamadas diárias previstas e chamadas de conferência pelo deploy. (`app/config/crons.py:385-386`, `bin/deploy.sh:144-146`).

Quantidade real de lançamentos, perdas, disputas pela trava e segundos adicionais [nao verificado]. Impacto em colaboradores ou dinheiro [nao verificado].

## 3. Causas comuns

Identifico **três causas comuns de desenho e dois defeitos independentes**, com sobreposição entre alguns bloqueios.

| Causa | Bloqueios que explica |
|---|---|
| Reconstruir identidade por caminhos e relógios, a partir de rastros que representam eventos distintos | 1 e 2. A tentativa de compensar as lacunas também motivou o arquivo de perdas do 3. `bin/registro_job.py:530-614` |
| Executar o instrumento dentro do caminho operacional do job | 3, 4, 5 e 6. A escrita, a espera, o intermediário e o diagnóstico passam a interferir na execução. `bin/registro_job.py:74-91,429-488`, `bin/suite.sh:210-223`, `bin/volta_intermediaria.sh:38-55` |
| Colher os fatos do job em momentos distintos da decisão que lhes dá significado | 7 e 8. O bruto pode pertencer a outra execução, a causa pode anteceder a decisão e a declaração pode preceder a medição da árvore. `bin/suite.sh:64,702-717,833-842,934-944` |
| Acoplamento da prova de montagem ao registro | 9. `bin/tests/test_suite_impacto_host_mundo.sh:163-196` |
| Omissão da chamada ao recuperador | 10. `bin/registro_job.py:365-389,616-662` |

O mecanismo de anotação separada do RC contribui simultaneamente para os bloqueios 4 e 7. O intermediário do lançamento contribui para os bloqueios 2 e 5. Uma correção na unidade de cobertura, isoladamente, deixaria esses problemas operacionais intactos. (`bin/suite.sh:210-216`, `bin/registro_job.py:429-488,579-597`).

## 4. Decisão do laço — REDESENHAR

**DECIDIDO PELA LEI CLAUDE.md, PRINCÍPIO 7b e PARADA 3, e pelo corte ENTRADA-E-LACO-POR-CLASSE-1912-1600: redesenhar | contestavel.** (`CLAUDE.md:158-179,204-229`, `app/docs/CORTES.md:854-859`).

O aval literal exige registro próprio, durável, com declaração, identidade, três estados e causa. Também proíbe mudar a ordem e o fluxo dos jobs. O futuro orquestrador depende dessa entrega. (`app/docs/CORTES.md:756,762-765`).

### Desenho proposto

- Conservar o escritor único e a publicação durável, com a mecânica de `colher_rc._publica`. (`bin/registro_job.py:199-215,242-245,269-295,344-359`, `bin/colher_rc.py:66-83`).
- Colher identidade, declaração e decisão nas portas que já dispõem desses fatos. Retirar a escrita durável das seções críticas e utilizar os canais de RC existentes. (`bin/suite.sh:210-223,958-998`, `bin/codex_admissao.py:295-307`).
- Preservar o lançamento direto pelo titular existente. A parte de registro que depender da porta pétrea segue para a fatia própria já prevista em `x_3_contrato.md:14-16`. (`bin/codex_pergunta.sh:345-358`).
- Fazer a medida ler registros e evidências vinculadas à tentativa. Caminhos e horários podem apontar pendências de cobertura. A cobertura ambígua fica indeterminada, conforme o contrato. (`bin/registro_job.py:530-597`, `x_3_contrato.md:10`).
- Devolver à prova de montagem seu contrato original de RC, saída e SHA. O selo próprio do registro prova abertura, fechamento e preservação dos jobs com escritor indisponível. (`bin/tests/test_suite_impacto_host_mundo.sh:174-196`, `bin/tests/test_registro_job.sh:100-117,355-386,606-615`).

### Menor núcleo que atende ao aval

| Fica | Destino da complexidade atual |
|---|---|
| ID da tentativa, pai, identidades, obra, tipo, declaração segura do comando, insumos, recursos e árvore | A declaração vem das portas existentes. `bin/registro_job.py:269-313`, `bin/suite.sh:934-944` |
| Estados e conclusão única com RC, causa e evidência | A política continua nas portas. O bruto desconhecido fica nulo, conforme D2. `bin/registro_job.py:335-359`, `bin/suite.sh:833-857` |
| Reconciliação comprovada | Recuperador existente, inclusive na medida. Identidades externas ainda pendentes seguem o saldo de D9. `bin/registro_job.py:365-389` |
| Medida por tentativa e por tipo | Retirar os pareamentos especulativos como prova de cobertura. Preservar as trilhas existentes como evidência e indicação de descobertos. `bin/registro_job.py:524-597,616-663` |
| Falha observável dentro do prazo | Retirar a segunda tentativa de persistência fora do orçamento. A impossibilidade de provar uma abertura perdida impede declarar cobertura fechada. `bin/registro_job.py:74-91,391-405,616-622` |

O MENOS-E-MAIS favorece eliminar a complexidade que gerou essas voltas. A lei de efeito real exige que a primeira utilização em produção seja comprovada com arquivo e hora. Até lá, o estado previsto é **NO AR SEM EFEITO**, caso a fatia pouse. (`CLAUDE.md:175-179`, `.claude/skills/raias-e-pouso/SKILL.md:67-72`).

**Limite da autonomia.** O Code pode corrigir o encaixe técnico pela PARADA 5. Reduzir definitivamente o universo de jobs, abandonar os estados intermediários, dispensar o censo ou mudar os três itens de PRONTO alteraria o corte literal do Ronald. Isso exige decisão dele. (`.claude/skills/paradas-e-avais/SKILL.md:40-45`, `app/docs/CORTES.md:756`, `app/docs/LEIS.md:62`).

A cobertura universal sob perda simultânea do registro e do seu arquivo auxiliar carece de fonte demonstrada. O próprio código reconhece tentativas que deixam somente stderr. Fechar o PRONTO nessas condições continuaria sem prova. (`bin/registro_job.py:616-622`, `x_3_contrato.md:10,30`).

### O que pesa contra redesenhar

- A publicação durável, a exclusividade e a idempotência já possuem implementação aproveitável. Refazer esse núcleo aumentaria o trabalho. (`bin/registro_job.py:269-295,344-359`).
- Os bloqueios 1, 6, 8 e 10 admitem correções locais relativamente pequenas. Uma continuação por reparos ainda é tecnicamente possível. (`bin/registro_job.py:579-597,616-662`, `bin/volta_intermediaria.sh:27-55`).
- Separar a parte pétrea pode atrasar o orquestrador, que espera o registro. O BACKLOG registra o pouso da fatia do wrapper em 18/12, ainda à espera do primeiro efeito. (`app/docs/CORTES.md:763`, `app/docs/BACKLOG.md:2986`).

O peso contrário é insuficiente frente às interferências recorrentes na execução e à necessidade de preservar o aval integral. (`CLAUDE.md:162-179`, `app/docs/CORTES.md:756`).

## 5. Menor cura na origem e RED de cada bloqueio

Os testes abaixo são casos para acrescentar aos selos existentes. Seus resultados esperados em RED decorrem da leitura. Execução dos casos [nao verificado]. [nao verificado]

| Bloqueio | Menor mudança na origem | Caso RED |
|---|---|---|
| **1** | Interpretar a unidade do disparo conforme os eventos escritos pela ACORDA, reaproveitando a semântica de LANCADO já existente. `bin/acorda.py:110-114,258-261`, `bin/rc_sem_colher.py:299-305`, `bin/registro_job.py:579-597` | R16 com as três linhas reais de um lançamento e um registro correspondente. Exigir zero descobertos. `bin/tests/test_registro_job.sh:552-575` |
| **2** | Vincular o registro à identidade observada no nascimento da tentativa, incluindo os identificadores que a ACORDA já dispõe. Vincular recibos e insumos à tentativa que os produziu ou utilizou. Ambiguidade impede fechar cobertura. `bin/acorda.py:110-114,196-229`, `bin/registro_job.py:269-286,530-597` | R16 com relance do mesmo caminho, recibo anterior e etapa preparada antes da abertura. O registro posterior não pode cobrir a tentativa anterior perdida. `bin/tests/test_registro_job.sh:552-584` |
| **3** | Eliminar operações de disco fora do orçamento. Caso se conserve a escrita de perdas, o retorno parcial precisa invalidar a contagem e permanecer dentro do mesmo prazo. `bin/registro_job.py:38-56,74-91,391-405,429-439` | R4 e R15 com atraso e escrita parcial injetados na abertura perdida, chamando as portas reais. Exigir RC preservado, orçamento respeitado e ausência de contagem falsamente exata. `bin/tests/test_registro_job.sh:100-117,535-549` |
| **4** | Retirar `anota` durável do `--na-vez`. Publicar o resultado depois da devolução da vez. Na sombra, fazer o fechamento após a liberação da trava pelo dono efetivo, respeitando herança. `bin/suite.sh:210-223,992-998`, `bin/sombra.sh:68-79,649-652`, `bin/sombra_trava.sh:21-38` | R7 com trava do registro presa e duas suites concorrentes pela trava real. A segunda deve receber a vez que receberia na base. Repetir para a sombra, usando barreiras por condição. `bin/tests/test_registro_job.sh:200-228`, `bin/trava_teste.sh:35-42` |
| **5** | Restituir o Bash diretamente ao titular. Aproveitar a identidade e o canal PID/RC já fornecidos pela porta existente. Se a captura completa exigir alteração do titular, deslocar essa costura para o rito pétreo previsto no contrato. `bin/acorda.py:196-229`, `bin/codex_admissao.py:295-307`, `bin/codex_pergunta.sh:345-358` | R14 com falha de inicialização posterior à importação e TERM na janela anterior ao fork. Conferir que PID anunciado corresponde ao executor que efetivamente nasceu e que a indisponibilidade do registro preserva o lançamento. `bin/tests/test_registro_job.sh:496-532` |
| **6** | Garantir isolamento dos avisos desde a origem da chamada. Em indisponibilidade do canal de aviso, executar a porta com o registro inoperante e preservar o diagnóstico que `_roda_host` já julga. `bin/volta_intermediaria.sh:38-55`, `bin/suite_impacto_host.sh:16-33` | Caso em `test_volta_intermediaria_rc.sh` com falha da duplicação, escritor indisponível e primeiro selo vermelho. RC esperado 1. O caso atual de aviso separado cobre somente o canal funcionando. `bin/tests/test_registro_job.sh:243-246` |
| **7** | Capturar o bruto antes da tradução da volta. Limpar o estado da tentativa no começo de cada execução de pista. Condicionar toda causa à decisão que a comprova, inclusive falhas legítimas anteriores ao executor. `bin/volta_intermediaria.sh:42-62`, `bin/suite.sh:702-717,833-857`, `bin/registro_job.py:727-732` | Ampliar R13 com host 1 traduzido para 71 e pista repetida que falha antes de obter novo bruto. Exigir bruto observado ou nulo, jamais bruto herdado. Exigir SEM CAUSA se faltar decisão comprovada. `bin/tests/test_registro_job.sh:479-493` |
| **8** | Entregar a árvore a partir da medição existente, distinguindo árvore declarada da confirmação de execução. Propagar a obra por variável exclusiva do registro em toda a cadeia suite → volta → host. `bin/suite.sh:54-64,307-310,934-944`, `bin/volta_intermediaria.sh:27-42`, `bin/suite_impacto_host.sh:26` | R17 pela entrada `suite --volta --motivo 'pre-opus OBRA'`, com CODEX_OBRA=OUTRA. Cobrar a obra comum, preservar o ambiente do job e verificar a árvore já medida pela suite. `bin/tests/test_registro_job.sh:587-603` |
| **9** | Restaurar o contrato comum da entrega de montagem. Transferir a prova de ausência do escritor ao selo próprio, chamando a porta real com a fixture existente, sem segundo bwrap. Preservar as asserções de montagem real. Isso revê expressamente o encaixe D1–D3 da a14. `bin/tests/test_suite_impacto_host_mundo.sh:163-196`, `bin/tests/test_registro_job.sh:355-386,606-615` | Entrega antiga com RC 0, saída válida e SHA correto tem de passar no juiz da montagem. Separadamente, escritor ausente tem de preservar a decisão da porta. Os casos atuais exigem rejeição pela simples ausência da nova marca. `bin/tests/test_suite_impacto_host_mundo.sh:649-657` |
| **10** | Chamar o recuperador existente dentro do orçamento da medida, antes da leitura q

[truncado em 20000 de 21024 caracteres]

## 20/12 09:40 · sessao 1c877e9c7376 · ESMERIL-DA-FABRICA · verificador · origem=Code

RESUMO: bloqueia 10 | fila 4 | proximo: corrigir a cobertura da ACORDA, a compatibilidade do R18 com o executor anterior e os demais bloqueios de instrumento | onde: bin/registro_job.py:579

## 1. Bloqueios

### 1 — BLOQUEIA — A cura da cobertura introduziu DESCOBERTO em disparos legítimos

A ACORDA escreve **três linhas por lançamento**: `SHA_PLANO`, `RESERVADO` e `LANCADO`. A medida ignora a coluna do evento e consome um registro distinto para cada uma dessas linhas.

Contraexemplo: um lançamento regularmente registrado, com abertura no mesmo segundo das três linhas, deixa pelo menos duas linhas descobertas. O R16 usa exclusivamente linhas sintéticas `LANCADO`, deixando escapar o produtor real. `bin/acorda.py:258-261`, `bin/registro_job.py:579-597`, `bin/tests/test_registro_job.sh:563-567`.

### 2 — BLOQUEIA — A identidade da tentativa continua insuficiente para medir cobertura

O cruzamento utiliza caminhos e intervalos temporais. Ainda admite os seguintes casos:

- Uma tentativa posterior pode cobrir a última linha anterior do mesmo lançador, cujo limite superior é infinito.
- Um recibo antigo com mtime dentro do intervalo pode ser coberto por outra tentativa.
- Uma etapa preparada com `lanca.sh` antes da abertura pode continuar descoberta mesmo quando o lançamento posterior tem registro completo.

A geração, o evento e o PID registrados pela ACORDA permitem identificar a origem do disparo, mas são descartados nesse cruzamento. `bin/acorda.py:110-114`, `bin/registro_job.py:530-548`, `bin/registro_job.py:579-597`.

### 3 — BLOQUEIA — O arquivo de perdas pode perder contagens e ultrapassar o prazo

`_abertura_perdida` realiza `mkdir`, `open` e `write` depois de sair do orçamento de abertura. `O_NONBLOCK` não impõe prazo de escrita em arquivo regular. Uma abertura que já consumiu seu prazo pode ficar esperando novamente pela operação de disco. `bin/registro_job.py:74-91`, `bin/registro_job.py:391-405`, `bin/registro_job.py:429-439`.

Além disso, o retorno de `os.write` é descartado. Com espaço disponível para apenas parte da linha, a escrita parcial pode ser aceita silenciosamente. A próxima tentativa pode completar a mesma linha física e `_perdas` contará as duas como uma. O cron da ACORDA constitui produtor repetido desse caminho. `bin/registro_job.py:85-89`, `bin/registro_job.py:600-614`, `app/config/crons.py:346`.

### 4 — BLOQUEIA — A espera do registro altera a ocupação de travas reais

A espera sob a trava da suite continua presente. O `--na-vez` anota o RC antes da limpeza e antes de devolver a vez. Com a trava do registro presa, uma segunda suite com `--espera 1` pode receber 75 quando, na base, teria recebido a vez. `bin/suite.sh:210-223`, `bin/trava_teste.sh:35-42`.

A classe também alcança a sombra. O descritor da trava permanece aberto até o término do shell. O novo fechamento do registro ocorre dentro desse intervalo. Uma segunda operação da sombra pode esgotar sua espera durante o fechamento da primeira. `bin/sombra.sh:68-79`, `bin/sombra.sh:592,605,610,641`, `bin/sombra_trava.sh:21-38`.

### 5 — BLOQUEIA — A ACORDA ainda anuncia o lançamento antes de o lançador nascer

A validação por importação corrige o exemplo do módulo com erro de sintaxe. A execução efetiva continua dependendo de uma segunda abertura do arquivo, da inicialização de outro Python e da criação do filho. O titular anuncia o PID do intermediário antes dessas operações terminarem. `bin/acorda.py:196-229`, `bin/codex_admissao.py:295-302`, `bin/registro_job.py:429-488`.

Contraexemplo: TERM recebido pelo intermediário durante a reserva, antes de instalar os tratadores e realizar o fork. O lançador Bash pode jamais nascer, embora a ACORDA já tenha recebido o PID e escrito `LANCADO`. A trilha antiga interpreta esse evento como consumo. `bin/acorda.py:260-261`, `bin/registro_job.py:429-463`, `bin/rc_sem_colher.py:299-305`.

### 6 — BLOQUEIA — A regressão de stderr da volta permanece no caminho de recuperação

Quando a duplicação do descritor de aviso funciona, a separação do diagnóstico está correta. Quando falha, `_roda_host` volta a reunir stderr e stdout do instrumento no texto que julga.

Contraexemplo: o descritor adicional não pode ser alocado, o registro está indisponível e o primeiro selo devolve 1. O aviso antecede `SELOS HOST: test_... vermelho`. A expressão ancorada no início deixa de reconhecer o vermelho e a volta devolve 71. `bin/volta_intermediaria.sh:38-55`, `bin/suite_impacto_host.sh:27-33`.

### 7 — BLOQUEIA — A classe do RC bruto incorreto permanece

A correção do B9 anterior é válida para o Docker que devolve 3: se a anotação falhar, o fechamento poderá guardar `rc_executor=null`. `bin/suite.sh:42-46,210-216`, `bin/registro_job.py:344-353`.

Há outros caminhos com tradução já efetuada:

- `volta --somente-host` pode receber 1 da bateria, traduzi-lo para 71 em `_roda_host` e gravar 71 como RC bruto. `bin/volta_intermediaria.sh:42-62`.
- Na suite de pouso, uma primeira pista pode ter RC bruto 0 e certificação recusada. A segunda tentativa pode falhar antes da nova atribuição de `_JOB_BRUTO`. O fechamento conserva o bruto da primeira tentativa. `bin/suite.sh:680-698,716-717,833-842`.

Também falta condicionar causas não verdes à decisão correspondente. O fechamento CLI exige `--decidido` apenas para zero. Durante uma repetição da rota, a causa da tentativa anterior permanece disponível até a substituição posterior. `bin/suite.sh:452,683-695,833-834`, `bin/registro_job.py:727-732`.

### 8 — BLOQUEIA — A declaração da tentativa segue incompleta

A suite mede a árvore efetiva e a transmite ao executor, mas nunca entrega essa árvore ao registro. Isso permanece fora da cura D6, independentemente da dispensa dos recursos nulos em D9. `bin/suite.sh:64,934-944`, `bin/registro_job.py:280-286`.

Outro caminho restante: `suite --volta --motivo 'pre-opus OBRA'`, com `CODEX_OBRA=OUTRA`, abre a suite como OBRA e chama `volta --somente-host` sem transmitir o motivo. Essa volta abre como OUTRA e entrega OUTRA à bateria filha. `bin/suite.sh:54-55,307-310`, `bin/volta_intermediaria.sh:27-42`.

### 9 — BLOQUEIA — R18 exige uma entrega que o executor anterior não produz

A direção **executora nova → candidata antiga** foi corrigida pela variante sem escritor.

A direção inversa permanece problemática. A volta pode utilizar a porta instalada, que executa o helper da própria árvore do executor sobre a candidata. O helper da base produzia a prova de montagem sem a nova linha `git_montagem sem escritor: OK`. Tanto o leitor atualizado quanto R18 exigem essa linha para aceitar a entrega.

Contraexemplo: medir uma candidata a15 pelo executor ainda na main anterior ao pouso. Uma montagem verde da base será rejeitada pelo leitor novo. `bin/volta_intermediaria.sh:107-111`, `bin/suite_impacto_host.sh:443-450`, `bin/tests/test_suite_impacto_host_mundo.sh:174-196`, `bin/tests/test_registro_job.sh:606-615`, `x_1_diff.patch` — comportamento anterior do helper apresentado no anexo.

A versão efetivamente instalada no executor da prova a15 é [nao verificado].

### 10 — BLOQUEIA — A medida deixou de realizar a recuperação contratada

`medida` conta recuperáveis, mas não chama `recupera`. Uma tentativa local com dono, executor e grupo comprovadamente mortos permanece aberta caso a próxima operação seja apenas uma medição.

O contrato exige recuperação na abertura seguinte **e na medida**. A dispensa D9 trata registros externos, enquanto este contraexemplo utiliza a entrada local `executa`. `bin/registro_job.py:365-389,429,616-662`, `x_2_contrato.md:23`.

## 2. Resposta à volta a15

**A correção específica da âncora está presente.**

| Caminho | RC e decisão no trecho corrigido |
|---|---|
| Pouso certificado | Conserva o RC da rota e declara a decisão. `bin/suite.sh:841-843,875-876` |
| Recorte | Conserva o RC calculado, inclusive a tradução remota de 3 e 75. `bin/suite.sh:855-857,875-876` |
| Infra da rota | Conserva o RC da recusa. Uma falha de limpeza sai antes da marcação. `bin/suite.sh:452-455,874-876` |
| ROTA VM | Segue para a trava com `_JOB_DECISAO` ainda vazia. `bin/suite.sh:437-450,875-883` |

Os caminhos anteriores que marcam `_JOB_DECISAO` encerram a porta. A passagem normal para a trava não herda essa marca. O encerramento VM declara sua decisão após colher o RC. `bin/suite.sh:137-138,222-223,252,396-397,995-998`.

A âncora restaurada aparece uma vez em `bin/suite.sh:876`. Ela atende aos mutantes de `bin/tests/test_suite_rota_pista.sh:753,755` e `bin/tests/test_suite_pouso_na_pista.sh:1139`.

Também permanecem os trechos examinados da limpeza, tradução do RC, repasse de sinais e veredito da volta. `bin/tests/test_rm_com_guarda.sh:209,262,270,370,383,391`, `bin/tests/test_suite_motivo.sh:316`, `bin/tests/test_volta_intermediaria_rc.sh:113,160,166`.

Nenhuma outra âncora perdida foi identificada nessa busca. A execução de todos os mutantes e a comparação direta com a árvore a14 ficam [nao verificado].

## 3. Resposta à volta a14

| Pergunta | Resultado |
|---|---|
| Prova avulsa sem escritor | Presente. Duas fixtures independentes e RC composto. `bin/tests/test_suite_impacto_host_mundo.sh:23,163-171,214-218` |
| Bateria com MUNDO completo | R18 utiliza o juiz existente, sem preparar outro bwrap. `bin/tests/test_registro_job.sh:609-614`, `bin/tests/test_suite_impacto_host_mundo.sh:200-204` |
| Bateria dispensada integralmente | O seletor não chega a executar nenhum dos selos de host. `bin/suite_impacto.py:298-306` |
| Bateria parcial que contém R18 sem a entrega de montagem | R18 fica vermelho. Se MUNDO existir, recusa a entrega ausente. Se não existir, tenta a prova avulsa. A medição é condicionada à presença do selo mundo. `bin/suite_impacto_host.sh:397,443-450`, `bin/tests/test_registro_job.sh:609-615` |
| SHA dos dois leitores | Ambos conferem a porta da própria candidata. A fotografia do produtor é feita da porta passada pelo executor. `bin/tests/test_suite_impacto_host_mundo.sh:7-12,188-202,597-600`, `bin/suite_impacto_host.sh:447` |
| Teto de 120 segundos | Continua sendo compartilhado pelas duas variantes. A duração real sob carga está [nao verificado]. `bin/suite_impacto_host.sh:445-447` |

Mover a preparação para depois de `--julgar-git-montagem` é correto para o leitor, que precisa somente dos três arquivos entregues. Os caminhos de prova real continuam preparando bwrap e descartável. As verificações de montagem permanecem no selo. `bin/tests/test_suite_impacto_host_mundo.sh:54-105,174-218`.

O bloqueio 9 permanece decisivo para essa volta.

## 4. Resposta à volta a13

| Bloqueio anterior | Conferência atual |
|---|---|
| B1 — Pétrea | **Fechado no texto da candidata.** A coleta passou para `BIN.glob('*.py')`. Os selos modificados foram examinados pelo conjunto de nomes da lista fechada. `bin/tests/test_suite_impacto.py:117-119`, `bin/codex_pergunta.sh:345-358` |
| B2 — Cópia antiga | **Fechado naquela direção.** A prova aceita ausência do escritor. A direção inversa apresenta o bloqueio 9. `bin/tests/test_suite_impacto_host_mundo.sh:107-111,137-171` |
| B3 — Verde por TERM | **Corrigido no exemplo.** As quatro portas exigem declaração para zero. A classe de RC e causa anterior permanece no bloqueio 7. `bin/registro_job.py:727-732`, `bin/tests/test_registro_job.sh:420-470` |
| B5 — ACORDA | **Corrigido para importação inválida.** O lançamento posterior ainda tem a janela do bloqueio 5. `bin/acorda.py:201-229` |
| B6 — Abertura perdida | **Parcial.** Existe arquivo de perdas, com as falhas do bloqueio 3. `bin/registro_job.py:74-91,600-614` |
| B7 — Cobertura | **Reprovado.** A tentativa deixou de ser reutilizada em linhas sucessivas, mas o produtor real escreve três eventos por lançamento. Bloqueios 1 e 2. `bin/acorda.py:258-261`, `bin/registro_job.py:579-597` |
| B9 — Bruto traduzido | **Fechado para a tradução 3→1 da suite.** A classe permanece na volta e na repetição de pista. Bloqueio 7. `bin/registro_job.py:349-351`, `bin/volta_intermediaria.sh:42-62` |
| B10 — Declaração | **Fechado para a chamada direta da volta à bateria.** Árvore da suite e outro caminho de herança da obra permanecem incompletos. Bloqueio 8. `bin/tests/test_registro_job.sh:587-603`, `bin/suite.sh:307-310,934-944` |

D9 autorizou deixar de fora a recuperação de externos, os recursos nulos e a retenção. A espera do instrumento possui produtores reais capazes de mudar o resultado de jobs concorrentes, conforme o bloqueio 4. `bin/trava_teste.sh:35-42`, `bin/sombra_trava.sh:26-36`.

## 5. Preservação dos jobs

| Porta | Conferência |
|---|---|
| Suite | Comando Docker e sequência imagem → trava → run preservados. Introduz anotação antes do repasse de sinais e dentro da vez. `bin/suite.sh:925-979` |
| Volta | A decisão composta foi preservada. O tratamento do stderr ainda possui a regressão do bloqueio 6. `bin/volta_intermediaria.sh:38-55,117-153` |
| ACORDA | Conserva GO, mas muda o processo anunciado pelo titular e o momento em que o lançador nasce. `bin/acorda.py:196-229` |
| Sombra | Conserva o comando e seu RC no caminho normal. Acrescenta fechamento durante a ocupação da trava. `bin/sombra.sh:605-615,649-652` |
| Selos de host | Conserva os comandos principais e os tetos. A prova Git incorporou uma nova condição de aceitação, com o bloqueio 9. `bin/suite_impacto_host.sh:35-85,443-458` |

**Falhas específicas**

- Pasta sem escrita, ENOSPC e trava presa possuem tratamento por exceção. A publicação pode ter criado o JSON antes da falha final de fsync. O arquivo de perdas acrescenta o problema do bloqueio 3. `bin/registro_job.py:199-215,391-405`.
- Python ausente nas portas Bash permite continuar após aviso. A entrada `executa` depende do Python para alcançar seu fallback. `bin/suite.sh:64-71`, `bin/registro_job.py:1,429-441`.
- TERM e INT no intermediário passam por tratadores novos. Um sinal dirigido ao grupo pelo titular pode atingir o filho diretamente e também pelo repasse. `bin/codex_admissao.py:142-145`, `bin/registro_job.py:446-488`.
- RC 75 direto é preservado no caminho normal. A disputa pela trava pode mudar o RC de outro job. `bin/tests/test_registro_job.sh:60-68,100-117`, `bin/trava_teste.sh:35-38`.
- A reexecução normal `--na-vez` conserva o ID. `bin/suite.sh:62-71,210-216,936-944`.

Equivalência integral sob ENOSPC real, TERM, INT e carga concorrente [nao verificado].

## 6. Escritor, verdade e reconciliação

Identifiquei somente o módulo como escritor de produção da pasta. A publicação reutiliza `colher_rc._publica`. As reservas iguais são serializadas por trava estável e link exclusivo. O vínculo pai-filho é armazenado como ID, sem adquirir a trava do pai. `bin/registro_job.py:99-116,199-215,242-245,269-295`, `bin/colher_rc.py:66-83`.

Não identifiquei ciclo envolvendo duas travas de registros. A permanência de travas operacionais enquanto se escreve o registro é o bloqueio 4. `bin/registro_job.py:374-389`, `bin/suite.sh:212-213`, `bin/sombra.sh:71-72`.

| Situação | Resultado |
|---|---|
| Dono morto, executor vivo | Aberto, DONO MORTO |
| PID reciclado | Identidade anterior morta pelo starttime |
| Máquina reiniciada | Identidade anterior morta pelo boot |
| Dono, executor e grupo locais comprovadamente mortos | Recuperável, SEM CAUSA e `rc_job=null` |
| Executor externo ou identidade incerta | Permanece aberto |
| Reserva órfã comprovadamente não nascida | Recuperável |

`bin/registro_job.py:138-192,361-389,643-648`.

O recuperador escreve apenas SEM CAUSA. A porta fornece as demais classificações. Os problemas restantes de integridade entre causa, bruto e decisão estão no bloqueio 7. `bin/registro_job.py:335-359,384-386,727-732`.

## 7. Medida e contrato x_2

Para os JSON legíveis dentro da janela, a soma por tipo fecha assim:

`verde + CODIGO + AMBIENTE + SUPERADO + SEM CAUSA + sem_final` [nao verificado]

DONO MORTO é subconjunto de `sem_final`. DESCOBERTO inclui novamente DONO MORTO, pistas descobertas e linhas de perdas. Os ilegíveis são contados antes do filtro temporal. Esses números não são parcelas disjuntas do universo. `bin/registro_job.py:625-662`.

`CLOCK_REALTIME_COARSE` ainda admite dois casos de borda:

- Reserva efetuada depois do corte pode receber o instante do tick anterior e ficar fora da janela.
- Recibo anterior à reserva, situado no mesmo tick, pode satisfazer o intervalo inclusivo.

Um recibo copiado com mtime antigo também fica fora da busca. `bin/registro_job.py:282,530-546,636`.

### Conferência das exigências

| Exigência de x_2 | Resultado |
|---|---|
| Universo da fatia a | Todas as portas possuem chamadas ao instrumento. Cobertura efetiva reprovada pelos bloqueios 1–3 e 5. |
| ID exclusivo, pai e publicação durável | Implementados. `bin/registro_job.py:269-295` |
| Conclusão idempotente | Implementada com recusa da conclusão divergente. `bin/registro_job.py:344-359` |
| Identidades de dono e executor | Presentes. Container permanece `None`. A reconciliação externa está declaradamente adiada. `bin/registro_job.py:302-313,365-372` |
| Recuperação na medida | Bloqueio 10. `bin/registro_job.py:616-662` |
| Prazo e job preservado | Bloqueios 3–6. |
| Numerador e denominador | Implementados, inclusive SEM CAUSA. `bin/registro_job.py:649-662` |
| Referência histórica | 393/942 e ressalva da comparabilidade presentes. `bin/registro_job.py:663` |
| Wrapper e leitor Stop | Declarados para fatia b. `x_2_contrato.md:15-16` |
| Primeiro efeito real, percentual superior a 42%, APROVA-DIFF e reversão operacional | [nao verificado] |

## 8. Aviso de abertura indisponível e chamadores que copiam portas

Sem o módulo ao lado, perde-se o registro. A abertura sequer alcança `_abertura_perdida`. Nas portas Bash o RC do corpo tende a ser preservado, com acréscimo de stderr. `bin/suite.sh:64-71`, `bin/volta_intermediaria.sh:31-36`, `bin/sombra.sh:77-82`, `bin/suite_impacto_host.sh:27-33`.

| Chamador | Consequência |
|---|---|
| `test_suite_motivo.sh:54` | Aviso adicional. RC e verificações de diagnóstico continuam. Sem registro. `bin/tests/test_suite_motivo.sh:82,112` |
| `test_suite_rota_pista.sh:41` | Aviso no stderr separado. Sem registro. `bin/tests/test_suite_rota_pista.sh:165,351` |
| `test_rm_com_guarda.sh:114` | A maioria das chamadas descarta a saída. Sem registro. `bin/tests/test_rm_com_guarda.sh:151,184-186` |
| `test_suite_pista_c16.sh:172` | Aviso na saída combinada. O selo julga RC e trechos. Sem registro. `bin/tests/test_suite_pista_c16.sh:180-200` |
| `test_acorda.sh:359` | Aviso em `suite.out`. RC colhido separadamente. Sem registro da suite copiada. `bin/tests/test_acorda.sh:424-428` |
| `test_suite_pouso_na_pista.sh:971,976,998,1018` | Aviso separado do stdout. Sem registro. `bin/tests/test_suite_pouso_na_pista.sh:357-358` |
| `test_volta_intermediaria_rc.sh:21-22` | Agora copia o escritor e exige 40 registros. Sua ausência reprova a fixture. `bin/tests/test_volta_intermediaria_rc.sh:171-187` |
| `test_suite_impacto.py:117-119` | Agora copia os módulos e fornece raiz descartável. `bin/tests/test_suite_impacto.py:89-91,999-1010` |
| `test_suite_impacto_host_mundo.sh:107-111` | A montagem possui variante com escritor e variante sem escritor. A última aceita o aviso. `bin/tests/test_suite_impacto_host_mundo.sh:132-171` |
| `test_sombra_captura_teste.sh:15` e `test_sombra_bloco_falhou_rc.sh:15` | Extraem funções. A abertura geral da porta fica fora da prova. `bin/tests/test_sombra_captura_teste.sh:36-43`, `bin/tests/test_sombra_bloco_falhou_rc.sh:29-35` |
| `test_pista_certifica.sh:66` | Usa a suite como fonte da definição de flags. `bin/pista_certifica.sh:87` |

A distinção entre **“não abriu” e “não houve job”** segue impossível em todos os casos. A própria docstring declara que perdas sem linha persistida ficam somente no stderr. A medida não lê esse stderr nem publica um indicador de cobertura indeterminada. `bin/registro_job.py:600-662`.

## 9. Pétrea e selos existentes

O diff fornecido não altera diretamente item da JUIZ-FECHADA. A varredura dos módulos eliminou os nomes que haviam tornado `test_suite_impacto.py`

[truncado em 20000 de 24584 caracteres]

## 20/12 09:37 · sessao ba45306b5d25 · VINCULO-DE-HOJE-FORA-DO-CENSO · construtor · origem=Code

RESUMO: verde 0 | proximo: Code executar RED, mutantes e suite | onde: app/colaboradores/views.py:3121

### Cura

- Função interna `recusar` chama o registrador canônico e entrega o mesmo motivo na resposta HTTP. `app/colaboradores/views.py:3121`
- As quatro recusas preservam seus status, textos e ordem das checagens. A recusa por permissão passa `cid`, as demais passam `colab`. `app/colaboradores/views.py:3126`, `:3132`, `:3150`, `:3156`

### Testes [nao verificado]

- Quatro testes HTTP verificam usuário, colaborador, motivo, exatamente uma linha de log, status, corpo da resposta e ausência de criação de `RegularizacaoExterna`. `app/colaboradores/tests/test_painel_situacional_recorte_pr4.py:118`
- GET do formulário e regularizações válidas verificam ausência de logs de recusa. `app/colaboradores/tests/test_painel_situacional_recorte_pr4.py:85`, `:99`, `:109`

### RED e mutantes

O RED esperado dos quatro testes novos é a ausência de registro capturado por `assertLogs`. A execução fica pendente de certificação pelo Code. `app/colaboradores/tests/test_painel_situacional_recorte_pr4.py:120` [nao verificado]

Cada mutante restaura a resposta HTTP original exclusivamente em uma recusa. Os quatro patches passaram individualmente por `git apply --check`.

**M1 — Sem permissão.** Teste `test_regularizar_sem_permissao_grava_uma_recusa`. `app/colaboradores/tests/test_painel_situacional_recorte_pr4.py:130`

```diff
diff --git a/app/colaboradores/views.py b/app/colaboradores/views.py
--- a/app/colaboradores/views.py
+++ b/app/colaboradores/views.py
@@ -3125,3 +3125,3 @@
     if not tem_acao(request.user, 'regularizar_batida'):  # J3 rbac 20/07: juiz por acao
-        return recusar(HttpResponseForbidden, 'Sem permissao para regularizar.', cid)
+        return HttpResponseForbidden('Sem permissao para regularizar.')
     colab = get_object_or_404(Colaborador, pk=cid)
```

**M2 — Categoria inválida.** Teste `test_regularizar_categoria_invalida_grava_uma_recusa`. `app/colaboradores/tests/test_painel_situacional_recorte_pr4.py:136`

```diff
diff --git a/app/colaboradores/views.py b/app/colaboradores/views.py
--- a/app/colaboradores/views.py
+++ b/app/colaboradores/views.py
@@ -3131,3 +3131,3 @@
         if categoria not in validas:
-            return recusar(HttpResponseBadRequest, 'Escolha o motivo da regularizacao.', colab)
+            return HttpResponseBadRequest('Escolha o motivo da regularizacao.')
         motivo = (request.POST.get('motivo') or '').strip()
```

**M3 — Nenhum item.** Teste `test_regularizar_sem_itens_grava_uma_recusa`. `app/colaboradores/tests/test_painel_situacional_recorte_pr4.py:141`

```diff
diff --git a/app/colaboradores/views.py b/app/colaboradores/views.py
--- a/app/colaboradores/views.py
+++ b/app/colaboradores/views.py
@@ -3149,3 +3149,3 @@
         if not itens:
-            return recusar(HttpResponseBadRequest, 'Nenhum item informado.', colab)
+            return HttpResponseBadRequest('Nenhum item informado.')
         reg = criar_regularizacao_externa(
```

**M4 — Vínculo encerrado.** Teste `test_regularizar_vinculo_encerrado_grava_uma_recusa`. `app/colaboradores/tests/test_painel_situacional_recorte_pr4.py:145`

```diff
diff --git a/app/colaboradores/views.py b/app/colaboradores/views.py
--- a/app/colaboradores/views.py
+++ b/app/colaboradores/views.py
@@ -3155,3 +3155,3 @@
             from chamados.services.trilha_reabertura import MENSAGEM_VINCULO_ENCERRADO
-            return recusar(HttpResponseBadRequest, MENSAGEM_VINCULO_ENCERRADO, colab)
+            return HttpResponseBadRequest(MENSAGEM_VINCULO_ENCERRADO)
         return resposta_acao(request, ok=True, volta_padrao=reverse('core:dashboard'),
```

### Verificação local

- Sintaxe por `ast.parse`, com `PYTHONDONTWRITEBYTECODE=1`, aprovada nos dois arquivos alterados.
- `git diff --check` aprovado.
- RED, execução dos mutantes, censo e suite inteira [nao verificado], conforme o rito solicitado. [nao verificado]

O verde do resumo refere-se à construção e às verificações estáticas realizadas. [nao verificado]

## 20/12 09:36 · sessao 911f52b471e6 · PIRAMIDE-DOS-JUIZES · verificador · origem=Code

RESUMO: vermelho | proximo: corrigir a permanencia incondicional das 35 fichas no lote | onde: app/docs/ADR/0004-piramide-dos-juizes-camada-aberta.md:52

## DIVERGENCIA — 1 restante

O V2 define o lote como **“TODA violacao comprovada da matriz”**, mas determina que **“as 35 continuam dentro dele”**. A segunda determinação dispensa a comprovação individual exigida pela primeira e pelo ADR. (Anexo x_1; ADR 0004:52.)

Há evidência concreta:

- **NK28:** o leitor atual consulta `estado_da_porta` e formata sua resposta. A permanência do recálculo histórico está [nao verificado]. (`app/folha/porta_export.py:1428-1429`; anexo x_3, achados de triagem.)
- **CO45:** o CSV seleciona uma competência, enquanto a consulta pessoal percorre todas. A equivalência das perguntas exige demonstração antes da migração. (`app/colaboradores/views.py:2044-2046,2072`; ADR 0004:52.)

O próprio laudo das 35 identifica a coluna R como conjunto de candidatos à guarda. O V2 também deixou de exigir expressamente o motivo individual de permanência ou saída. (Anexo x_3, §3; anexo x_1.)

**Frase corretiva**, substituindo “as 35 continuam dentro dele, sem prioridade propria”:

> As 35 fichas anteriores entram obrigatoriamente na reconciliacao do censo, sem prioridade propria; permanecem no lote as que tiverem violacao comprovada, com motivo e prova registrados por ficha para permanencia, saida ou lacuna [nao verificado].

## Conferência das cinco divergências do 0920

| Divergência do x_5 | Resultado | Fundamentação |
|---|---|---|
| 1. Substituição do corte literal | Resolvida | “Substitui expressamente o item do primeiro lote” e PRONTO exige CORTES e ADR atualizados. (`app/docs/CORTES.md:864`; anexo x_1.) |
| 2. Cobertura insuficiente da P3 | Resolvida | “Complementar o censo com as perguntas e os consumidores que ela nao cobre”. A complementação alcança precisamente os limites identificados na guarda. (`app/core/management/commands/gerar_diagrama.py:979-986,1066-1104`; anexo x_1.) |
| 3. Classificação insuficiente | Parcialmente resolvida | “Entra na lista como lacuna a classificar no dossie da propria fatia” impede a exclusão silenciosa por falta de camada. Falta reconciliar individualmente as 35, conforme a divergência acima. (Anexos x_1 e x_5, divergência 3.) |
| 4. Atribuição da violação | Resolvida por autonomia técnica | A ordenação recebe critério definido no aval. A atribuição operacional compete à sessão pela PARADA 5. (`ADR 0004:24,26,61`; `.claude/skills/paradas-e-avais/SKILL.md:40-46`.) |
| 5. PRONTO inexequível pela guarda | Resolvida | O V2 exige extração após o pouso, censo complementar, totais comprovados e lacunas explícitas. Existe caminho de execução em leitura com essas condições. (Anexo x_1; `app/core/management/commands/gerar_diagrama.py:956-1122`.) |

## NOTAS

### 1. Atribuição da violação

É encaixe técnico. A PARADA 5 atribui ao Code a decisão de “ordem e encaixe na fila por DEPENDENCIA DE CODIGO”, registrada em uma linha no RELATO. (`.claude/skills/paradas-e-avais/SKILL.md:40-46`.)

O ADR já estabelece três critérios:

- A unidade é a **pergunta respondida, com a função que a responde**. (ADR 0004:24.)
- Na matriz, a linha representa quem lê e a coluna quem é lido. (ADR 0004:26-35.)
- A migração ocorre uma pergunta por vez, da base para cima. (ADR 0004:61.)

A sessão pode adotar a regra proposta no x_5, atribuindo a aresta à origem leitora e o recálculo à pergunta cuja resposta foi duplicada. A escolha específica permanece técnica e deve ser registrada no RELATO. (Anexo x_5, divergência 4; PARADA 5, `.claude/skills/paradas-e-avais/SKILL.md:40-46`.)

### 2. Lacunas e lista ordenada

Os dois requisitos são conciliáveis. Uma organização possível da lista, pela PARADA 5, é:

- Camadas 0, 1, 2 e 3, em ordem ascendente.
- Ao final do documento, lacunas sem camada demonstrada, identificadas como pendentes de classificação.
- Após a classificação no dossiê, inserção da pergunta na posição correspondente antes da sua migração.

Essa posição documental preserva a ordem das perguntas classificadas. A posição operacional da lacuna permanece [nao verificado] até a classificação. (Anexo x_1; ADR 0004:61; `.claude/skills/fila-e-dossie/SKILL.md:32-35`.)

### 3. Conferência dos fatos citados

| Fato | Conferência |
|---|---|
| CORTES.md:864 | Confere. “1o lote = as 35 fatias que a leitura contou (34 fichas de dinheiro e a HL31)”. (`app/docs/CORTES.md:864`.) |
| ADR:61 | Confere. Primeiro lote de 35, uma pergunta por vez, da base para cima. (ADR 0004:61.) |
| RELATO:475 | O conteúdo existe. A resposta pela opção B também consta do registro vivo. (Anexo x_2, RELATO:475 e 46; `app/docs/RELATO.md:431`.) |
| Registro com camadas 1 e 2 | Confere. A guarda admite exclusivamente essas duas classificações. (`app/core/juizes.py:1523-1635`; `app/core/management/commands/gerar_diagrama.py:979`.) |
| Duas não classificadas | Confere. Uso humano/smoke da porta e horas do PAR. (`app/core/juizes.py:1638-1643`.) |
| Dois padrões nominais de recálculo | Confere. FE05 e HL31. (`app/core/management/commands/gerar_diagrama.py:1031-1032,1066-1089`.) |
| NE2 fora dos detectores | Confere. O limite `max(hoje, data_inicio) if data_inicio else hoje` aparece na autoridade e na função de tela. (`app/escala/models.py:1113`; `app/escala/services/fase_na_tela.py:25`.) |
| P3 construída em cópia | Confere pelo anexo x_2, RELATO:1182-1194. Pouso [nao verificado]. | [nao verificado]
| Atalho v11.2 autorizado às 00:39 | [nao verificado]. |

### 4. Compatibilidade e execução

- A ampliação do lote preserva a autoridade única, a camada aberta e a migração da base para cima. (`app/docs/LEIS.md:60,139-140`; ADR 0004:19-24,61.)
- O censo e o registro documental são executáveis respeitando os proibidos do aval. Os atos protegidos continuam exigindo `!` quando uma futura fatia os alcançar. (Anexo x_1; `CLAUDE.md:190-192`.)
- As fatias que dependerem de juiz em unificação por outra obra viva seguem para a respectiva dona. (`app/docs/CORTES.md:854-855`.)
- No registro, cabe sincronizar também o BACKLOG, cuja descrição ainda menciona o lote de 35. (`app/docs/BACKLOG.md:2402`; anexo x_2, BACKLOG:2404.)
- Os totais exaustivos por camada e o impacto em produção permanecem [nao verificado].

**Conclusão:** corrigida a permanência incondicional das 35, os demais pontos do V2 são compatíveis com o ADR, as leis e o rito da obra. (Anexo x_1; ADR 0004:24,52,61; `.claude/skills/paradas-e-avais/SKILL.md:40-46`.)

## 20/12 09:23 · sessao d782b47e1b6e · PIRAMIDE-DOS-JUIZES · verificador · origem=Code

RESUMO: vermelho | proximo: devolver o aval ao chat para corrigir o escopo da medida e do corte | onde: app/docs/CORTES.md:864, app/core/management/commands/gerar_diagrama.py:979

## DIVERGÊNCIAS

### 1. O lote de 35 integra o corte literal de Ronald

O corte da P1 determina expressamente: “1o lote = as 35 fatias que a leitura contou (34 fichas de dinheiro e a HL31), uma pergunta por vez (P4).” Portanto, emendar somente o ADR deixaria uma contradição com o corte registrado. A descrição pela etiqueta “toca dinheiro” também é inexata, pois HL31 está fora do subtotal financeiro. (`app/docs/CORTES.md:864`, anexo x_3, §3.)

Ronald pode substituir essa determinação por novo aval literal, conforme a L-117. (`app/docs/LEIS.md:140`.)

**Frase corretiva**

> Substitui expressamente o item do primeiro lote do PIRAMIDE-P1-OPCAO-B-1912-1945, refletindo a substituição na consequência do ADR 0004. O lote anterior de 34 fichas financeiras e HL31 passa a abranger todas as violações comprovadas da matriz.

### 2. A guarda P3 não mede exaustivamente as violações das quatro camadas

A cobertura efetiva da guarda é a seguinte.

| Objeto | O que enxerga | Prova |
|---|---|---|
| Arestas | Dependências entre autoridades registradas, inclusive através de auxiliares, composições ausentes ou decorativas e a proibição 1→2. | `gerar_diagrama.py:935-953,971-1012` |
| Ciclos | Ciclos no grafo das autoridades registradas. | `gerar_diagrama.py:1015-1028` |
| Recálculo | Dois padrões específicos, FE05 e HL31. | `gerar_diagrama.py:1031-1089` |
| Templates | Referências incertas a símbolos registrados e o padrão específico de FE05. | `gerar_diagrama.py:836-845,1073-1078` |
| Respondedor sem chamador | Autoridades inscritas sem leitura demonstrável. | `gerar_diagrama.py:1092-1104` |

Os caminhos da tabela referem-se a `app/core/management/commands/gerar_diagrama.py`.

A guarda deixa escapar:

- Arestas envolvendo fatos crus e consumidores enquanto extremos classificados da matriz. A classificação aceita exclusivamente camadas 1 e 2. (`gerar_diagrama.py:979-986`.)
- Recálculos diferentes dos dois padrões reconhecidos. (`gerar_diagrama.py:1066-1089`.)
- Respondedores redundantes desconhecidos do registro. Mesmo o mutante de respondedor novo precisa acrescentar sua referência ao universo examinado. (`app/core/tests/test_piramide_dos_juizes.py:291-299`.)

**Frase corretiva**

> Antes da P4, extrair em somente leitura os achados da guarda P3 pousada e complementar o censo com a conferência das perguntas e dos consumidores que ela não cobre, pelo código e pelo inventário da P0/P2. Publicar os totais comprovados e as lacunas [nao verificado], sem alterar os selos.

### 3. A camada do registro JUIZES é insuficiente para ordenar o lote

`JUIZES` registra família, pergunta e referência da autoridade. As camadas estão em uma estrutura auxiliar que admite apenas 1 e 2. Há ainda duas perguntas expressamente não classificadas. (`app/core/juizes.py:7-8,1520-1643`.)

Das 35 fichas, FE05 e HL31 possuem detectores nominais próprios, mas suas autoridades aparecem no passivo de recálculo, fora da classificação de camadas de `JUIZES`. (`app/core/juizes.py:2002-2009`, `gerar_diagrama.py:1031-1032`.)

**Há risco demonstrável de exclusão silenciosa.** NE2, por exemplo, tem o cálculo do limite da âncora repetido na tela e na autoridade. Esse padrão não pertence aos dois detectores da P3. (`app/escala/models.py:1111-1113`, `app/escala/services/fase_na_tela.py:23-25`, `gerar_diagrama.py:1066-1089`, anexo x_3, ficha NE2.)

**Frase corretiva**

> A camada será obtida do registro quando disponível e demonstrada pelo código e pela ficha da P0/P2 nos demais casos. Toda ficha anterior será reconciliada com a nova lista, com motivo comprovado para sua permanência ou saída.

### 4. A ordem por camada precisa definir a atribuição das violações

A matriz estabelece que a linha lê a coluna. O aval omite qual extremo determina a posição da violação na fila. (`app/docs/ADR/0004-piramide-dos-juizes-camada-aberta.md:26-35`, anexo x_1.)

Isso altera concretamente a ordem:

- A aresta `cobranca_orfa` → `periodos_do_dia` pode ser atribuída à camada 1 ou 2. (`app/core/juizes.py:1580,1627,2016-2022`.)
- FE05 pode ser atribuída à autoridade C2 ou ao consumidor C3. (Anexo x_3, ficha FE05.)

**Frase corretiva**

> Ordenar pela camada da pergunta a corrigir. Para arestas proibidas, usar a camada da origem leitora, registrando também o destino. Para recálculos, usar a camada da pergunta cuja resposta foi duplicada. Agrupar os sítios por pergunta, uma migração por vez.

### 5. O PRONTO exige uma medida que a guarda atual não entrega

É possível extrair os achados existentes com uma leitura dos retornos da guarda, preservando os selos. Contudo, essa leitura não preenche a cobertura ausente nem classifica consumidores nas camadas 0 e 3. (`gerar_diagrama.py:971-1012,1066-1089`.)

**Frase corretiva**

> PRONTO: substituição do primeiro lote registrada no corte e no ADR, censo de leitura concluído com universo e cobertura demonstrados, totais por camada no RELATO e lista nominal ordenada da P4. Lacunas de cobertura permanecem explícitas e impedem declarar a medida completa. A P4 continua fechada até esse marco.

## NOTAS

### 1. Conferência das referências

| Referência | Resultado |
|---|---|
| ADR:61 | Confere. Primeiro lote de 35 fichas. |
| ADR:64 | Confere. O `[nao verificado]` refere-se ao total de violações por camada **fora do lote** e ao impacto em minutos ou reais. |
| RELATO:475 | O conteúdo existe, conforme anexo x_2 e `app/docs/RELATO.md:431` da cópia. |
| Corte da P1 | Opção B confirmada em `app/docs/CORTES.md:863-868`. |
| Estado da P3 | JP3 construída em cópia, conforme anexo x_2, RELATO:1186-1194. Pouso [nao verificado]. | [nao verificado]
| Atalho v11.2, autorizado às 00:39 | [nao verificado]. |

As referências ao ADR pertencem a `app/docs/ADR/0004-piramide-dos-juizes-camada-aberta.md`.

### 2. Guarda verde não significa passivo zero [nao verificado]

O verde exige igualdade entre os achados atuais e o passivo nominal. A diferença deve ser zero nas duas direções. (`app/core/tests/test_piramide_dos_juizes.py:51-84`, `gerar_diagrama.py:1107-1113`.)

No hash, o passivo declarado contém:

| Categoria | Quantidade |
|---|---:|
| Aresta proibida 1→2 | 1 |
| Recálculos | 2 |
| Ciclos | 0 |
| Autoridade sem chamador demonstrável | 1 |
| Incerteza nominal | 1 |

Fonte: `app/core/juizes.py:2002-2031`.

Essas categorias representam unidades diferentes. A confirmação semântica da aresta estática ainda exige considerar seu percurso condicionado, indicado na própria justificativa do passivo. (`app/core/juizes.py:2016-2022`.)

Assim, a P4 pode receber violações existentes mesmo com a P3 verde. FE05 e HL31 são dois exemplos comprovados no código da cópia. (`app/templates/ferias/saldo.html:46`, `app/ferias/models.py:233-234`, `app/holerite/views.py:397-413,1079`.)

### 3. Compatibilidade com as leis e o rito

O novo critério de prioridade é compatível com a autoridade única, a camada aberta, a migração da base para cima e a autonomia de encaixe técnico. (`app/docs/LEIS.md:60,139-140`, `app/docs/PROMPTS.md:3602`, `.claude/skills/paradas-e-avais/SKILL.md:40-46`.)

O registro e o censo de leitura podem ser realizados antes da abertura da P4, respeitando os atos que exigem `!`, a passagem pela prova da etapa anterior e o dossiê antes do construtor. (`CLAUDE.md:190-192`, `.claude/skills/paradas-e-avais/SKILL.md:47-59`, `.claude/skills/fila-e-dossie/SKILL.md:32-35`.)

**Total exaustivo por camada e impacto em produção permanecem [nao verificado].**

## 20/12 09:22 · sessao 9c61d2635595 · REABRIR-QUESTIONARIO-DESTRUTIVO · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED, mutantes e suíte | onde: app/chamados/tests/test_saida_noturna_c45_sem_banco.py:520

- **D1.** O teste usa `Context()` real, mantém a contagem esperada em `1` e exige `reabrir_tem_pendentes=False`. `app/chamados/tests/test_saida_noturna_c45_sem_banco.py:520`
- **Conta c55.** Âncora e irmã possuem texto e instante de resposta. Das duas perguntas, zero estão pendentes a cobrar, em ambas as condições de entrega. `app/chamados/tests/test_saida_noturna_c45_sem_banco.py:400,486` e `app/chamados/services/acoes_disputa.py:116`.
- **D2.** Removida exclusivamente a linha de `test_recobrar_questionario.py`. `app/core/tests/testes_sem_relogio.txt:127`
- **D3.** O diff contém somente os dois arquivos autorizados.

**Mutantes**

- Apagar a publicação de `reabrir_tem_pendentes` deve causar `KeyError` na nova asserção. `app/chamados/templatetags/chamados_tags.py:277`. Execução [nao verificado].
- Repor a linha removida faz o cálculo estático de `curados` retornar `test_recobrar_questionario.py`. Verificado em memória. `app/core/tests/test_selo_teste_sem_relogio.py:73`

**Prova local**

- `ast.parse` e `git diff --check` passaram.
- Conferência estática do selo retornou zero divergências. `app/core/tests/test_selo_teste_sem_relogio.py:67`
- Testes completos bloqueados pela ausência dos módulos Django. Resultado da suíte [nao verificado]. [nao verificado]
- `find` confirmou ausência de `__pycache__` e `.pyc` em `app/`.

## 20/12 09:19 · sessao 413c2fee07cb · REABRIR-QUESTIONARIO-DESTRUTIVO · construtor · origem=Code

RESUMO: verde | proximo: Code rodar os dois testes e o mutante em Django | onde: app/chamados/tests/test_saida_noturna_c45_sem_banco.py:520

**Correções**

- D1 — `Context()` real, retorno `1` preservado e asserção de `reabrir_tem_pendentes is False`. `app/chamados/tests/test_saida_noturna_c45_sem_banco.py:520-522`.
- D2 — Removida exclusivamente a linha de `test_recobrar_questionario.py`. `app/core/tests/testes_sem_relogio.txt:127`.
- D3 — Diff restrito aos dois arquivos autorizados.

**Conta do c55:** duas perguntas respondidas, zero pendentes a cobrar e uma resposta corrigível, tanto na competência entregue quanto na aberta. `app/chamados/tests/test_saida_noturna_c45_sem_banco.py:406,477,497-522` e `app/chamados/services/acoes_disputa.py:116-133`.

**Provas**

- RED original reproduzido nas duas condições do c55.
- `py_compile` passou, com gravação de bytecode suprimida. [nao verificado]
- Varredor do selo executado em memória. Antes, um curado. Depois, zero curados e zero novos.
- Execução completa impedida pela ausência de `django.template` e `django.test` no sandbox. [nao verificado]

**Mutantes**

- Apagar a atribuição em `app/chamados/templatetags/chamados_tags.py:277` deve provocar `KeyError` na nova asserção. [nao verificado]
- Repor a linha removida da lista reproduziu a diferença que o selo reprova em `app/core/tests/test_selo_teste_sem_relogio.py:74`.

Certificação pendente pelo Code e pelo opus verificador.

## 20/12 09:18 · sessao 439edc0c3725 · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: Code rodar RED-CERTO, mutantes e inteira | onde: app/ponto/tests/test_intervalo_regressoes_f21.py:5

## Cura entregue

- A proteção da ata ordinária exige que os insumos atuais reproduzam a impressão gravada com uma versão anterior declarada.
- Competência aberta relavra sem a nova exigência de trava obrigatória. Competência entregue preserva a ata, inclusive com `forcar`. As guardas especiais seguem a f20d. [cartorio.py:1432](ponto/services/cartorio.py:1432)
- B5 publica pela versão aplicável à data. A dublura do C7 foi completada porque a troca exclusiva da versão ainda exige consultar a entrega. [cartorio.py:1727](ponto/services/cartorio.py:1727), [test_c7_razao_sobra_sem_banco.py:114](ponto/tests/test_c7_razao_sobra_sem_banco.py:114)

## Prova local

- `py_compile` passou nos três arquivos alterados. [nao verificado]
- Seis testes sem banco passaram. A tentativa dos módulos afetados encontrou 30 erros de importação por ausência de `django.db`. [Registro da execução](</tmp/tmp.HJksqdNppz/f21b-testes.log>) [nao verificado]
- A sonda por AST das funções reais verificou 20 casos da guarda e detectou divergências nos quatro mutantes. Os quatro patches passaram `git apply --check --recount --unidiff-zero`. [Sonda](</tmp/tmp.HJksqdNppz/prova_f21b.py>)
- REDs ORM e inteira permanecem **[nao verificado]**, sujeitos à certificação pelo Code.

## REDs

| Teste | Mutante esperado | [nao verificado]
|---|---|
| B4 existente, fotografia entregue | M2 |
| Entregue com batida diferente | M1 |
| Aberta, somente bump, em ordem inversa | M3 |
| Entregue, somente bump, com `forcar` | M2 e M4 |

[test_intervalo_regressoes_f21.py:235](ponto/tests/test_intervalo_regressoes_f21.py:235)

## Diagnóstico dos 26 FAIL

O [r.md completo](</tmp/tmp.HJksqdNppz/r.md>) contém uma linha individual para cada FAIL do x_1, com o caminho, a causa provável e a razão pela qual a cura deve resolvê-lo. A ligação causal individual permanece **[nao verificado]** por execução.

## Mutantes

### M1

Restabelece a proteção de todo o estoque julgado desde a versão 6.

```diff
diff --git a/app/ponto/services/cartorio.py b/app/ponto/services/cartorio.py
--- a/app/ponto/services/cartorio.py
+++ b/app/ponto/services/cartorio.py
@@ -1440,4 +1440 @@
-            if not cel.julgada_em or cel.impressao == impressao or (regra or 0) < 6:
-                return False
-            if not any(cel.impressao == imprimir(regra=anterior)
-                       for anterior, _ in REGRA_VERSOES if anterior < regra):
+            if not cel.julgada_em or (regra or 0) < 6:
```

### M2

Retira a proteção ordinária pela impressão anterior.

```diff
diff --git a/app/ponto/services/cartorio.py b/app/ponto/services/cartorio.py
--- a/app/ponto/services/cartorio.py
+++ b/app/ponto/services/cartorio.py
@@ -1442,3 +1442 @@
-            if not any(cel.impressao == imprimir(regra=anterior)
-                       for anterior, _ in REGRA_VERSOES if anterior < regra):
-                return False
+            return False
```

### M3

Restabelece a trava obrigatória no dia ordinário aberto.

```diff
diff --git a/app/ponto/services/cartorio.py b/app/ponto/services/cartorio.py
--- a/app/ponto/services/cartorio.py
+++ b/app/ponto/services/cartorio.py
@@ -1445,0 +1446,2 @@
+            if apply_ and not (tinha_sem_hora or ponta):
+                travar_entrega()
```

### M4

Permite que `forcar` ignore a proteção ordinária.

```diff
diff --git a/app/ponto/services/cartorio.py b/app/ponto/services/cartorio.py
--- a/app/ponto/services/cartorio.py
+++ b/app/ponto/services/cartorio.py
@@ -1440 +1440 @@
-            if not cel.julgada_em or cel.impressao == impressao or (regra or 0) < 6:
+            if forcar or not cel.julgada_em or cel.impressao == impressao or (regra or 0) < 6:
```

## 20/12 09:06 · sessao d6177e180782 · PIRAMIDE-DOS-JUIZES · construtor · origem=Code

RESUMO: verde | proximo: Code certifica RED e mutantes K3/K6/K7/N9, seguido de opus verificador | onde: bin/tests/test_juiz_novo_tem_corte.sh:118

## Cura

- A base passa a encolher exclusivamente por edição deliberada. Cada autoridade ausente do registro gera uma falha com instrução para retirar sua linha no mesmo commit. `bin/tests/test_juiz_novo_tem_corte.sh:15-16,72-82`.
- Os ensaios sintéticos conferem as falhas e a integridade do conteúdo da base. `bin/tests/test_juiz_novo_tem_corte.sh:87-115`.
- A composição da prontidão foi declarada, respeitando as camadas 2 e 1. `app/core/juizes.py:1605,1588,1939-1940`.

## Prova

Selo executado na cópia, rc=0. `bin/tests/test_juiz_novo_tem_corte.sh:118`.

```text
juiz_novo: OK (90 autoridades; novas sem corte: 0)
```

Censo em Python puro. `app/core/management/commands/gerar_diagrama.py:825-1121`.

```text
autoridades: 90
autoridades ausentes do universo AST: []
fontes ilegiveis: []
erros de camadas/composicoes: []
arestas: ([], [])
ciclos: ([], [])
incertezas: ([], [])
recalculo: ([], [])
sem chamador: ([], [])
```

A composição encontrada pelo censo percorre `app/folha/export.py:1276`, `app/folha/causas.py:62` e `app/ponto/supra_juiz.py:91`. Na base, a diferença de arestas continha exclusivamente essa composição.

```text
bash -n: OK
py_compile: OK (app/core/juizes.py)
git diff --check: OK
```

O diff contém exclusivamente os dois arquivos autorizados. Os temporários foram removidos. `app/core/juizes.py:1939-1940`, `bin/tests/test_juiz_novo_tem_corte.sh:85-86`.

## RED-CERTO

| Caso | Resultado exigido | Selo |
|---|---|---|
| Autoridade saiu do registro | 1 falha | `bin/tests/test_juiz_novo_tem_corte.sh:114` |
| Saída junto com entrada sem corte | 2 falhas | `bin/tests/test_juiz_novo_tem_corte.sh:115` |
| Reescrita da base sintética | Falha na comparação | `bin/tests/test_juiz_novo_tem_corte.sh:101-103` |
| Composição ausente | Diferença de arestas | `app/core/tests/test_piramide_dos_juizes.py:51-61` |

A leitura pela expressão regular antiga retornou 87 autoridades e deixou duas autoridades da base ausentes. `bin/tests/juizes_antes_da_trava.txt:39-40`.

Certificação dos RED, execução dos mutantes e suíte pelo Code [nao verificado]. [nao verificado]

LEI-AKITA: origem=bin/tests/test_juiz_novo_tem_corte.sh:72 e app/core/juizes.py:1939, testemunha=core.mapa.contrato::referencias_juizes (app/core/mapa/contrato.py:158), RED=bin/tests/test_juiz_novo_tem_corte.sh:114-115 e app/core/tests/test_piramide_dos_juizes.py:51, quem-mais-le=bin/regua.sh:138-145 e app/core/management/commands/gerar_diagrama.py:971, juizes novos=0, padrao=Architecture Conformance Test

## Mutantes

Os quatro patches passaram em `git apply --check --recount --unidiff-zero`. Execução dos mutantes [nao verificado].

### K3

Restaura a expressão regular antiga. O selo inteiro deve ficar vermelho pelas autoridades ausentes. `bin/tests/test_juiz_novo_tem_corte.sh:72-82`.

```diff
diff --git a/bin/tests/test_juiz_novo_tem_corte.sh b/bin/tests/test_juiz_novo_tem_corte.sh
--- a/bin/tests/test_juiz_novo_tem_corte.sh
+++ b/bin/tests/test_juiz_novo_tem_corte.sh
@@ -32,5 +32,2 @@
-if ! AGORA="$(cd "$R/app" && PYTHONDONTWRITEBYTECODE=1 python3 -c \
-    'from core.mapa.contrato import referencias_juizes; print("\n".join(referencias_juizes()))' | sort -u)"; then
-  echo "juiz_novo: falhou a leitura do registro JUIZES"
-  exit 1
-fi
+AGORA="$(grep -oE "'[a-z_/]+\.py::[A-Za-z_][A-Za-z_0-9.]*'" "$R/app/core/juizes.py" \
+         | tr -d "'" | sort -u)"
```

### K6

Retira a contagem de falhas por autoridade ausente. Deve derrubar os dois casos novos. `bin/tests/test_juiz_novo_tem_corte.sh:114-115`.

```diff
diff --git a/bin/tests/test_juiz_novo_tem_corte.sh b/bin/tests/test_juiz_novo_tem_corte.sh
--- a/bin/tests/test_juiz_novo_tem_corte.sh
+++ b/bin/tests/test_juiz_novo_tem_corte.sh
@@ -77 +77 @@
-    _falha "juiz da base ausente do registro: $j -- se a saida foi deliberada, tire a linha de juizes_antes_da_trava.txt no mesmo commit" [nao verificado]
+    echo "juiz da base ausente do registro: $j -- se a saida foi deliberada, tire a linha de juizes_antes_da_trava.txt no mesmo commit" [nao verificado]
```

### K7

Restaura a reescrita da base. Deve derrubar a comparação do conteúdo nos dois casos novos. `bin/tests/test_juiz_novo_tem_corte.sh:101-103,114-115`.

```diff
diff --git a/bin/tests/test_juiz_novo_tem_corte.sh b/bin/tests/test_juiz_novo_tem_corte.sh
--- a/bin/tests/test_juiz_novo_tem_corte.sh
+++ b/bin/tests/test_juiz_novo_tem_corte.sh
@@ -78,0 +79,3 @@
+  if [ -n "$sumiram" ]; then
+    printf '%s\n' "$registro" > "$base"
+  fi
```

### N9

Remove a composição nova. Deve derrubar `test_selo_1_camadas_composicoes_e_matriz` pela aresta sem declaração. `app/core/tests/test_piramide_dos_juizes.py:51-61`.

```diff
diff --git a/app/core/juizes.py b/app/core/juizes.py
--- a/app/core/juizes.py
+++ b/app/core/juizes.py
@@ -1939,2 +1938,0 @@
-    (('fechamento', 'quanto da competencia esta cumprido (prontidao)?'),
-     ('chamado', 'a cobranca do dia cala porque a celula lavrada diz que o dia nao e de trabalho?')),
```

## 20/12 09:00 · sessao 5695ea5bebde · PIRAMIDE-DOS-JUIZES · construtor · origem=Code

RESUMO: verde | proximo: Code certifica RED e mutantes K4/K5, seguido de opus verificador | onde: bin/tests/test_juiz_novo_tem_corte.sh:110

## Cura

- Base acrescida exclusivamente das duas autoridades anteriores à trava, com justificativa histórica no selo. `bin/tests/juizes_antes_da_trava.txt:39-40`, `bin/tests/test_juiz_novo_tem_corte.sh:16-18`.
- `MotorBase.calcular_periodo` permanece sujeito ao corte existente. `app/docs/CORTES.json:603-605`, `bin/tests/test_juiz_novo_tem_corte.sh:61-65`.
- Nome simples de método exige unicidade no registro inteiro. O casamento literal exige o nome completo. `bin/tests/test_juiz_novo_tem_corte.sh:47-65`.

## Prova

Saída integral do selo, rc=0 (`bin/tests/test_juiz_novo_tem_corte.sh:110`).

```text
juiz_novo: OK (90 autoridades; novas sem corte: 0)
```

`bash -n` e `git diff --check` passaram. O diff contém exclusivamente os dois arquivos autorizados. Os arquivos temporários foram removidos. `bin/tests/test_juiz_novo_tem_corte.sh:84-85`.

## RED-CERTO

Antes da cura, o selo acusou:

```text
FALHA: MORDE: nome simples unico (esperado 0 juiz novo sem corte)
```

`bin/tests/test_juiz_novo_tem_corte.sh:104`.

| Caso | Resultado exigido | Linha do selo |
|---|---|---:|
| Juiz novo sem corte | Vermelho | 103 |
| Nome simples único | Verde | 104 | [nao verificado]
| Nome simples repetido | Vermelho | 105 |
| Nome qualificado com nome simples repetido | Verde | 106 | [nao verificado]
| Corte de nome parcialmente coincidente | Vermelho | 107 |

Os casos utilizam a mesma verificação do selo, com base e cortes temporários. `bin/tests/test_juiz_novo_tem_corte.sh:86-95`.

Certificação dos RED, execução dos mutantes e suíte pelo Code [nao verificado]. [nao verificado]

LEI-AKITA: origem=bin/tests/juizes_antes_da_trava.txt, testemunha=core.mapa.contrato::referencias_juizes, RED=bin/tests/test_juiz_novo_tem_corte.sh, quem-mais-le=bin/regua.sh:138-145, juizes novos=0, padrao=Architecture Conformance Test

## Mutantes

Ambos passaram em `git apply --check --recount --unidiff-zero`. Execução [nao verificado].

### K4

Remove a exigência de unicidade do nome simples. Deve derrubar o caso de nome repetido. `bin/tests/test_juiz_novo_tem_corte.sh:105`.

```diff
diff --git a/bin/tests/test_juiz_novo_tem_corte.sh b/bin/tests/test_juiz_novo_tem_corte.sh
--- a/bin/tests/test_juiz_novo_tem_corte.sh
+++ b/bin/tests/test_juiz_novo_tem_corte.sh
@@ -64 +63,0 @@
-       [ "$(printf '%s\n' "$registro" | grep -Eic "(::|\.)${simples}$")" -eq 1 ] &&
```

### K5

Permite casar apenas o começo do nome. Deve derrubar o caso `calcular_periodo_x`. `bin/tests/test_juiz_novo_tem_corte.sh:107`.

```diff
diff --git a/bin/tests/test_juiz_novo_tem_corte.sh b/bin/tests/test_juiz_novo_tem_corte.sh
--- a/bin/tests/test_juiz_novo_tem_corte.sh
+++ b/bin/tests/test_juiz_novo_tem_corte.sh
@@ -48 +48 @@
-  grep -qiF "corte Ronald: juiz $1 nasce" "$2"
+  grep -qiF "corte Ronald: juiz $1" "$2"
```

## 20/12 08:58 · sessao 1ef606e9685c · PIRAMIDE-DOS-JUIZES · construtor · origem=Code

RESUMO: achado 2 | proximo: Code certificar RED e mutantes, seguido do opus verificador | onde: app/core/juizes.py:2014

## Entrega P3d

- **D1:** seis perguntas reclassificadas para a camada 2, conforme os laudos. `app/core/juizes.py:1525,1536,1540,1541,1543,1614`.
- **D2:** percurso pelas auxiliares, com término em caso de recursão e conservação do caminho testemunha. `app/core/management/commands/gerar_diagrama.py:940-953`.
- **D3:** resolução de métodos por instância, incluindo as quatro arestas omitidas no laudo. `app/core/management/commands/gerar_diagrama.py:879-929`.
- **D4:** passivo nominal de incertezas com catraca bidirecional. `app/core/juizes.py:2024`, `app/core/management/commands/gerar_diagrama.py:1116-1120`.
- **D5:** propagação de apelidos, reexportações encadeadas e exclusão de expressões inúteis. `app/core/management/commands/gerar_diagrama.py:622-670,682-770`.
- **D6:** 148 composições adicionais declaradas e uma aresta proibida registrada no passivo. `app/core/juizes.py:1700-2019`.
- **D7:** referências do passivo em campos separados. O leitor `mao_unica._registro` devolveu um registro idêntico ao da base. `app/core/juizes.py:2000-2029`, `bin/mao_unica.py:84-142`.

## Medição

Censo executado em Python puro, sobre 1.083 fontes, comparando a base fornecida com a cópia construída. `app/core/management/commands/gerar_diagrama.py:825-969`.

| Medida | Antes | Depois |
|---|---:|---:|
| Perguntas camada 1 | 59 | 53 |
| Perguntas camada 2 | 42 | 48 |
| Não classificadas | 2 | 2 |
| Autoridades distintas | 90 | 90 |
| Arestas | 26 | 175 |
| Composições declaradas | 26 | 174 |
| Incertezas por autoridade-alvo e sítio | 248 | 147 |
| Ciclos | 0 | 0 |
| Tempo do censo | 3,634 s | 7,999 s |

O novo censo também individualiza 214 sítios Python de incerteza, incluindo despachos dinâmicos sem alvo identificável. Um deles pertence diretamente ao corpo de uma autoridade. `app/core/management/commands/gerar_diagrama.py:906-953`.

## Passivo encontrado

- **Aresta proibida:** `cobranca_orfa` alcança estaticamente `periodos_do_dia`. O argumento `fortes=True` encerra esse ramo antes da consulta à batida, justificando conservar a camada 1 e registrar a ocorrência nominalmente. `app/escala/services/regeneracao.py:138,151`, `app/chamados/juizes.py:131-134`, `app/core/juizes.py:2014-2020`.
- **Incerteza:** `EscalaColaborador.marcos_do_dia` consulta o método homônimo do template. A ambiguidade permanece explícita. `app/escala/models.py:335,1245,1280`, `app/core/juizes.py:2024-2029`.

**D3 — particularidade da implementação:** `TipoEscala` também define `eh_dia_trabalho` e `marcos_do_dia`. A resolução dos quatro sítios do laudo utiliza os contratos de retorno dos carregadores de vínculo. `app/escala/models.py:335,952`, `app/escala/alimentacao.py:240`, `app/core/management/commands/gerar_diagrama.py:879-900`.

## Prova entregue

- `python3 -m py_compile` retornou rc 0 para os três arquivos da entrega.
- O censo retornou diferenças vazias nas catracas de arestas, incertezas e recálculo. `app/core/management/commands/gerar_diagrama.py:971,1053,1116`.
- `git apply --check --recount --unidiff-zero` aceitou os mutantes abaixo individualmente.
- Certificação da suite, RED semântico e execução dos mutantes: **[nao verificado]**, conforme o rito solicitado. [nao verificado]

## Mutantes pedidos

### N1

Suprime a entrada nas auxiliares. As asserções de destino e de caminho devem falhar. `app/core/tests/test_piramide_dos_juizes.py:373,387`. Execução [nao verificado].

```diff
diff --git a/app/core/management/commands/gerar_diagrama.py b/app/core/management/commands/gerar_diagrama.py
--- a/app/core/management/commands/gerar_diagrama.py
+++ b/app/core/management/commands/gerar_diagrama.py
@@ -952 +952 @@
-                    fila.append((destino, trajeto))
+                    continue
```

### N2

Suprime a resolução do método único por instância. `test_N2_metodo_unico_por_instancia_e_homonimo` deve acusar a aresta ausente. `app/core/tests/test_piramide_dos_juizes.py:395`. Execução [nao verificado].

```diff
diff --git a/app/core/management/commands/gerar_diagrama.py b/app/core/management/commands/gerar_diagrama.py
--- a/app/core/management/commands/gerar_diagrama.py
+++ b/app/core/management/commands/gerar_diagrama.py
@@ -920,5 +919,0 @@
-                if len(classes) == 1:
-                    arq, classe, _ = next(iter(classes))
-                    metodo = arq + '::' + classe + '.' + simbolo
-                    if metodo in candidatos:
-                        alvo = metodo
```

### N3

Silencia incertezas novas, preservando a detecção das mortas. A asserção das ocorrências novas deve falhar. `app/core/tests/test_piramide_dos_juizes.py:414`. Execução [nao verificado].

```diff
diff --git a/app/core/management/commands/gerar_diagrama.py b/app/core/management/commands/gerar_diagrama.py
--- a/app/core/management/commands/gerar_diagrama.py
+++ b/app/core/management/commands/gerar_diagrama.py
@@ -1120 +1120,2 @@
-    return diferenca_catraca(atuais, [p[:-1] for p in passivo])
+    _, mortas = diferenca_catraca(atuais, [p[:-1] for p in passivo])
+    return [], mortas
```

### N4

Suprime a propagação do apelido atribuído. O ensaio da aresta ascendente e do ciclo deve perder uma dependência. `app/core/tests/test_piramide_dos_juizes.py:440`. Execução [nao verificado].

```diff
diff --git a/app/core/management/commands/gerar_diagrama.py b/app/core/management/commands/gerar_diagrama.py
--- a/app/core/management/commands/gerar_diagrama.py
+++ b/app/core/management/commands/gerar_diagrama.py
@@ -626 +626 @@
-            locais[nome] = caminho
+            continue
```

### N5

Admite imports de dentro de funções na resolução das reexportações. Os controles de reexportação e ciclo fictício devem acusar a alteração. `app/core/tests/test_piramide_dos_juizes.py:452,464`. Execução [nao verificado].

```diff
diff --git a/app/core/management/commands/gerar_diagrama.py b/app/core/management/commands/gerar_diagrama.py
--- a/app/core/management/commands/gerar_diagrama.py
+++ b/app/core/management/commands/gerar_diagrama.py
@@ -635 +635 @@
-    nos = list(_nos_lexicais(arv.body))
+    nos = list(ast.walk(arv))
```

### N6

Volta a contabilizar nomes soltos como leituras. O controle de respondedor órfão deve falhar. `app/core/tests/test_piramide_dos_juizes.py:478`. Execução [nao verificado].

```diff
diff --git a/app/core/management/commands/gerar_diagrama.py b/app/core/management/commands/gerar_diagrama.py
--- a/app/core/management/commands/gerar_diagrama.py
+++ b/app/core/management/commands/gerar_diagrama.py
@@ -682,2 +682 @@
-    inutil = {id(filho) for no in ast.walk(arv) if isinstance(no, ast.Expr)
-              and isinstance(no.value, (ast.Name, ast.Attribute)) for filho in ast.walk(no.value)}
+    inutil = set()
```

## Mutantes complementares de D1 e D7

### N7

Reverte a classificação da pergunta nº 1. Asserção correspondente em `app/core/tests/test_piramide_dos_juizes.py:97`. Execução [nao verificado].

```diff
diff --git a/app/core/juizes.py b/app/core/juizes.py
--- a/app/core/juizes.py
+++ b/app/core/juizes.py
@@ -1525 +1525 @@
-    ('celula/precedencia', 'o dia e de trabalho para o vinculo?', 2),
+    ('celula/precedencia', 'o dia e de trabalho para o vinculo?', 1),
```

### N8

Reúne arquivo e função na referência do passivo FE05, restaurando o formato anterior. Asserção correspondente em `app/core/tests/test_piramide_dos_juizes.py:134`. Execução [nao verificado].

```diff
diff --git a/app/core/juizes.py b/app/core/juizes.py
--- a/app/core/juizes.py
+++ b/app/core/juizes.py
@@ -2001 +2001 @@
-    ('FE05: qual ciclo permite oferecer agendamento?', 'ferias/models.py', 'PeriodoAquisitivo.pode_agendar',
+    ('FE05: qual ciclo permite oferecer agendamento?', 'ferias/models.py::PeriodoAquisitivo.pode_agendar',
```

## Fila fora desta fatia

- Equivalências semânticas do selo de recálculo. `app/core/management/commands/gerar_diagrama.py:1037-1086`.
- Encolhimento da lista de não classificadas. `app/core/juizes.py:1638-1643`.
- Retirada de `status_do_dia_lavrado`. `app/core/juizes.py:2009-2012`.

**Entrega:** três arquivos modificados, zero juiz novo e zero arquivo gerado na árvore. `app/core/juizes.py:1523`, `app/core/management/commands/gerar_diagrama.py:825`, `app/core/tests/test_piramide_dos_juizes.py:373`.

## 20/12 08:47 · sessao cb35f46fd1a9 · PIRAMIDE-DOS-JUIZES · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: regularizar as tres autoridades historicas e certificar RED/mutantes pelo Code | onde: bin/tests/test_juiz_novo_tem_corte.sh:45-51

## Cura entregue

- `referencias_juizes()` lê o valor final de `JUIZES` por `runpy.run_path`. A gramática AST anterior foi removida. `app/core/mapa/contrato.py:158-179`.
- `universo()` utiliza a função pública. A leitura de portas permanece byte a byte igual à da base. `app/core/mapa/contrato.py:182-199`.
- O selo de host consulta a mesma função com Python puro e encerra com erro se a leitura falhar ou vier vazia. `bin/tests/test_juiz_novo_tem_corte.sh:28-36`.

## Comparação com a main

| Leitura | Autoridades distintas |
|---|---:|
| Valor de `JUIZES` na main | 90 |
| Valor de `JUIZES` na cópia | 90 |
| Regex antigo na main | 87 |
| Regex antigo na cópia | 89 |

**Zero juízes novos.** A comparação dos valores completos confirmou igualdade, com 103 perguntas em ambas as versões. O universo contém 75 arquivos, sendo 42 de juízes e 39 de portas. `app/core/juizes.py:190,750,1072,1219,1339`, `app/core/mapa/contrato.py:158-199`.

A regex antiga omitia três autoridades devido ao dígito no caminho.

- `ponto/motor_calculo_v2.py::CICLOS_FERIADO_SIMPLES` — `app/core/juizes.py:322`.
- `ponto/motor_calculo_v2.py::MotorBase.aplicar_tolerancia` — `app/core/juizes.py:225`.
- `ponto/motor_calculo_v2.py::MotorBase.calcular_periodo` — `app/core/juizes.py:1221`.

A limitação da regex já estava registrada em `app/docs/LEIS.md:170`.

Os dois falsos positivos do passivo desapareceram da leitura.

- `ferias/models.py::PeriodoAquisitivo.pode_agendar` — `app/core/juizes.py:1704`.
- `holerite/views.py::_filtrar_universal` — `app/core/juizes.py:1707`.

## Prova executada

Saída integral do selo na cópia.

```text
  FALHA: juiz NOVO sem corte: ponto/motor_calculo_v2.py::CICLOS_FERIADO_SIMPLES -- falta a frase 'corte Ronald: juiz CICLOS_FERIADO_SIMPLES nasce' no CORTES.md
  FALHA: juiz NOVO sem corte: ponto/motor_calculo_v2.py::MotorBase.aplicar_tolerancia -- falta a frase 'corte Ronald: juiz MotorBase.aplicar_tolerancia nasce' no CORTES.md
  FALHA: juiz NOVO sem corte: ponto/motor_calculo_v2.py::MotorBase.calcular_periodo -- falta a frase 'corte Ronald: juiz MotorBase.calcular_periodo nasce' no CORTES.md
juiz_novo: 3 FALHA(S)
```

`rc=1`. O bloqueio restante decorre das três autoridades históricas ausentes da base e das frases exigidas. `bin/tests/test_juiz_novo_tem_corte.sh:45-51`.

Em uma prova temporária, acrescentei exclusivamente essas três referências à **cópia descartável da base**. O selo apresentou:

```text
juiz_novo: OK (90 autoridades; novas sem corte: 0)
```

`rc=0`. `bin/tests/test_juiz_novo_tem_corte.sh:64-70`.

- `python3 -m py_compile` e `bash -n` passaram nos arquivos alterados.
- A base `juizes_antes_da_trava.txt` foi conferida byte a byte contra o HEAD.
- `git diff --check` passou. O diff contém exclusivamente os três arquivos autorizados e nenhum arquivo gerado. [nao verificado]

## RED-CERTO

| Caso | Teste em `app/core/tests/test_selo_mapa_contrato.py` |
|---|---|
| Família reescrita | `:116` |
| Pergunta repetida | `:124` |
| Alteração por `globals()` | `:131` |
| Atualizações do registro | `:139` |
| Expansão `**` | `:152` |
| Expressões calculadas | `:164` |
| Referência inválida | `:180` |
| Família inválida | `:186` |
| Registro ausente | `:190` |
| Registro vazio | `:197` |
| Passivo externo ao registro | `:99` |
| Controle integral contra o registro importado | `:78` |

A substituição dos nove casos do antigo teste de forma desconhecida ficou assim. [nao verificado]

| Escrita anteriormente recusada | Novo teste | [nao verificado]
|---|---|
| `update`, atribuição de pergunta e `\|=` | `:139` |
| `criar_registro()`, `criar_familia()`, referência variável e chave variável | `:164` |
| Expansão de famílias e expansão de perguntas | `:152` |

Certificação do motivo do RED e execução dos mutantes pelo Code [nao verificado]. A suíte não foi executada. [nao verificado]

## LEI-AKITA

- Origem — `app/core/mapa/contrato.py:182`.
- Testemunha — `app/core/tests/test_selo_mapa_contrato.py:78-86`.
- Demais leitores — `app/core/mapa/contrato.py:202`, `bin/gerar_mapa.py:30`, `bin/placar_code.sh:271`, `bin/tests/test_juiz_novo_tem_corte.sh:28`, `bin/regua.sh:138-145`.
- Padrão — Architecture Conformance Test.

## Mutantes

Os três patches passaram em `git apply --check --recount --unidiff-zero`. Sua execução permanece a cargo do Code.

### K1

Aceita texto sem `::`. O subcaso `nova.py` deve derrubar o teste da referência inválida. `app/core/tests/test_selo_mapa_contrato.py:180-184`.

```diff
diff --git a/app/core/mapa/contrato.py b/app/core/mapa/contrato.py
--- a/app/core/mapa/contrato.py
+++ b/app/core/mapa/contrato.py
@@ -173 +173 @@
-                    or not re.fullmatch(r'[^:\s]+\.py::[A-Za-z_]\w*(?:\.[A-Za-z_]\w*)*', ref)):
+                    or ('::' in ref and not re.fullmatch(r'[^:\s]+\.py::[A-Za-z_]\w*(?:\.[A-Za-z_]\w*)*', ref))):
```

### K2

Permite registro vazio. Deve derrubar `test_MORDE_registro_vazio_acusa_erro`. `app/core/tests/test_selo_mapa_contrato.py:197-201`.

```diff
diff --git a/app/core/mapa/contrato.py b/app/core/mapa/contrato.py
--- a/app/core/mapa/contrato.py
+++ b/app/core/mapa/contrato.py
@@ -177,2 +176,0 @@
-    if not referencias:
-        raise ValueError('core/juizes.py: JUIZES vazio')
```

### K3

Restaura a leitura por regex do arquivo inteiro. Para certificar este mutante isoladamente, reproduzir a prova temporária com as três referências históricas incluídas somente na base descartável. O vermelho esperado são as duas referências do passivo. `app/core/juizes.py:1704-1709`, `bin/tests/test_juiz_novo_tem_corte.sh:45-51`.

```diff
diff --git a/bin/tests/test_juiz_novo_tem_corte.sh b/bin/tests/test_juiz_novo_tem_corte.sh
--- a/bin/tests/test_juiz_novo_tem_corte.sh
+++ b/bin/tests/test_juiz_novo_tem_corte.sh
@@ -28,9 +28,2 @@
-if ! AGORA="$(cd "$R/app" && PYTHONDONTWRITEBYTECODE=1 python3 -c \
-    'from core.mapa.contrato import referencias_juizes; print("\n".join(referencias_juizes()))' | sort -u)"; then
-  echo "juiz_novo: falhou a leitura do registro JUIZES"
-  exit 1
-fi
-if [ -z "$AGORA" ]; then
-  echo "juiz_novo: leitura do registro JUIZES veio vazia"
-  exit 1
-fi
+AGORA="$(grep -oE "'[a-z_/]+\.py::[A-Za-z_][A-Za-z_0-9.]*'" "$R/app/core/juizes.py" \
+         | tr -d "'" | sort -u)"
```

## 20/12 08:43 · sessao a5c975240550 · VINCULO-DE-HOJE-FORA-DO-CENSO · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 1 | proximo: aceitar D1-D3 e registrar a pendencia do rotulo | onde: app/templates/ponto/fechamento.html:79

## 1. Filas da rj1

- **FILA 1 — Parcial.** D1 foi integralmente cumprida. O comentário descreve corretamente o contador. Resta a ambiguidade apontada na rj1 nas duas exibições de “Sem escala”. Contraexemplo: em 05/10, um vínculo iniciado em 15/10 já fornece referência para a competência encerrada em 20/10. (`app/ponto/views.py:1199-1201`, `app/templates/ponto/fechamento.html:79`, `:219`, `app/escala/alimentacao.py:222-224`)
- **FILA 2 — Fechada.** O novo teste demonstra respostas distintas com e sem a geradora da célula. (`app/ponto/tests/test_vinculo_de_referencia_em_lote.py:122-132`)

A fila 3 permanece aberta, fora do escopo desta volta conforme D3. Uma janela invertida de 21/10 a 20/10 ainda pode produzir respostas diferentes no lote e no singular. (`app/escala/alimentacao.py:382-383`, `app/ponto/services/fechamento.py:145-151`)

## 2. O selo novo

**Separa efetivamente as duas regras.**

| Condição | Resposta exigida | Prova |
|---|---|---|
| Geradora da célula | B encerrado | `app/ponto/tests/test_vinculo_de_referencia_em_lote.py:122` |
| Ambos cobrem o dia | A e B | Mesmo arquivo, `:125-126` |
| Sem geradora | A ativo | Mesmo arquivo, `:128` |
| Referência singular | B encerrado | Mesmo arquivo, `:131` |
| Referência em lote | B encerrado | Mesmo arquivo, `:132` |

A criação de A pelo ORM preserva a geradora nesta montagem.

- B nasce pela porta real, com a geradora conferida antes do encerramento. (`app/ponto/tests/test_vinculo_de_referencia_em_lote.py:54-62`, `app/ponto/portas/celula.py:1468-1471`)
- Os sinais de regeneração por vigência e âncora retornam quando `created=True`. O encerramento de B altera somente `ativa`, preservando a vigência. (`app/escala/signals.py:54-59`, `:111-116`)
- O outro sinal recompõe turnos materializados. (`app/ponto/signals.py:65-86`, `app/ponto/nucleo.py:61-71`)
- A célula é recarregada do banco após a criação de A. Se sua geradora mudar, a asserção falha imediatamente. (`app/escala/alimentacao.py:75-80`, `app/ponto/tests/test_vinculo_de_referencia_em_lote.py:121-122`)

A sobreposição satisfaz as restrições declaradas no modelo, pois os inícios são distintos e ambas as vigências são válidas. (`app/escala/models.py:1151`, `:1184-1190`)

## 3. Comentário do mapa

**Correto para todos os caminhos de montagem encontrados.** Tanto a página inicial quanto o endpoint de lotes chamam `montar_resumos`, que carrega a janela de cada empresa e conserva somente referências diferentes de `None`. O caminho com empresa selecionada e o caminho Todas compartilham essa montagem. (`app/ponto/views.py:1106`, `:1174`, `app/ponto/services/fechamento_lista.py:76-87`)

## 4. Delta executável

O delta fornecido acrescenta um teste e substitui duas linhas de comentário. Nenhuma alteração executável de produção ou retirada de asserção aparece nele. (`x_7_delta.patch:1`, `app/ponto/views.py:1198-1201`, `app/ponto/tests/test_vinculo_de_referencia_em_lote.py:107-132`)

A identidade Git independente da cópia ficou [nao verificado].

## 5. RED e mutantes

| Mutante | Resultado registrado | Asserção discriminante |
|---|---|---|
| M1 | Morre na lista (`x_4_placar.txt:3`) | Mapa histórico e ausência de referência (`app/ponto/tests/test_vinculo_de_referencia_em_lote.py:163`, `:175`) |
| M2 | Morre no ranking (`x_4_placar.txt:4`) | IDs dos integrantes (`app/ponto/tests/test_vinculo_de_referencia_em_lote.py:198`) |
| M3 | Morre no lote, lista e ranking (`x_4_placar.txt:5`) | Referência anterior ao fim órfão (`app/ponto/tests/test_vinculo_de_referencia_em_lote.py:84-94`, `:139`, `:163`, `:198`) |
| M4 | Morre no teste de paridade (`x_4_placar.txt:6`) | Última referência respondida (`app/ponto/tests/test_vinculo_de_referencia_em_lote.py:81-94`) |
| M5 | Morre exclusivamente no teste novo (`x_4_placar.txt:7`) | B esperado no lote (`app/ponto/tests/test_vinculo_de_referencia_em_lote.py:132`) |

**M5 tem mordida comprovável pelo código.** Retirar `celulas=_cels` faz o juiz aplicar a precedência, escolhendo A. O teste exige B. (`app/escala/alimentacao.py:281-298`, `:370`, `app/ponto/tests/test_vinculo_de_referencia_em_lote.py:128-132`)

O RED registra cinco falhas e dois erros, incluindo os leitores comportamentais e as guardas estruturais esperadas. (`x_4_placar.txt:2`, `app/escala/tests/test_semselo5_ativo_nao_responde_por_dia.py:348-370`)

Os patches de M1–M4, as linhas exatas das falhas durante a execução e a causa dos dois erros do RED ficaram [nao verificado].

## 6. Volta e veredito

- Controle: 132 testes, OK. (`x_4_placar.txt:1`) [nao verificado]
- Volta: 20.949 testes, zero vermelhos, zero fora da catraca e Ruff zero. (`x_5_volta.txt:1`) [nao verificado]
- Autoridade diária preservada. (`app/core/juizes.py:1339-1340`, `app/escala/alimentacao.py:370`)

**D1, D2 e D3 atendidas. Nenhum bloqueio demonstrado pelo delta.** (`x_7_delta.patch:1`, `x_4_placar.txt:7`, `x_5_volta.txt:1`)

Efeitos efetivos em produção [nao verificado].

_5554 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
