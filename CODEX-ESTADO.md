# CODEX-ESTADO

> Ultima resposta processada: **29/12/2026 06:19** · publicado em **29/12/2026 06:18** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 29/12 06:19 · sessao 90592676f2d9 · FOLGA-NO-RESOLVER-DIA · construtor · origem=Code

**FOLGA-NO-RESOLVER-DIA — cura entregue na cópia.**

A guarda consulta o juiz existente após `_abrir_ato` e antes de qualquer gravação, exclusivamente quando existe `cel_desfazer`. Os cancelamentos individual e em lote já propagam a frase da recusa. (`app/ponto/services/ausencia.py:1314-1320`, `app/ponto/views.py:2985-2986`, `2503-2515`)

### Diff

| Arquivo | Adições | Remoções |
|---|---:|---:|
| `app/ponto/services/ausencia.py:1314` | 5 | 0 |
| `app/ponto/tests/test_folga_no_resolver_dia.py:238` | 10 | 1 |

Teto respeitado. `git diff --check` sem apontamentos.

### RED R1 e mutantes

O teste aprova e tranca a competência pelas portas reais, exige a recusa pela F6 e verifica a preservação da ausência e da célula. (`app/ponto/tests/test_folga_no_resolver_dia.py:238-249`)

- **M1:** remover integralmente o bloco `if cel_desfazer:` das linhas 1314-1318. RED esperado na linha 242.
- **M2:** mover esse mesmo bloco para imediatamente depois da chamada `_decidir_no_ato`. RED esperado na linha 244, pois a instância já terá recebido o status `rejeitada`. (`app/ponto/services/ausencia.py:1186`)

RED, mutantes e suíte aguardam execução pela sessão. [nao verificado] [nao verificado]

**LEI-AKITA:** origem=`ausencia.py:1263`, testemunha=`fechamento.py:2044`, RED=R1, quem-mais-le=`views.py:2498,2970`, juízes novos=0, padrão=Single Source of Truth.

## 29/12 06:15 · sessao 4eef4e607d0d · FOLGA-NO-RESOLVER-DIA · verificador · origem=Code

RESUMO: bloqueia 1 | fila 5 | commit 6a51e45c4630f5f2aa25fc080e23451830928757 | proximo: corrigir guarda do Desfazer | onde: app/ponto/services/ausencia.py:1308

**BLOQUEIO 1 — Desfazer grava veredito em competência trancada**

- Reprodução por portas de produção: lançar falta, conceder o abono pelo Resolver dia, aprovar e trancar a competência, cancelar o abono pela tela de ausências. `app/ponto/views.py:3658`, `:1392`, `:2970`.
- O cancelamento passa a lavrar `faltou` na célula, sem consultar a guarda exigida para o ato humano. A lavratura grava efetivamente o novo veredito. `app/ponto/services/ausencia.py:1308-1320`, `app/ponto/portas/celula.py:1950-1956`.
- RED a acrescentar ao teste de Desfazer com falta por baixo, trancando a competência antes do cancelamento e exigindo preservação da célula. `app/ponto/tests/test_folga_no_resolver_dia.py:234`.

**Conferência dos sete itens do corte**

1. **Cumprido.** Marca desligada de fábrica, validação no cadastro e nome do botão vindo do tipo cadastrado. `app/ponto/models.py:590`, `app/ponto/services/ausencia.py:2069`, `app/templates/ponto/partials/_veredito_dia.html:80`.
2. **Cumprido.** Motivo obrigatório no servidor, descrição da ausência, trilha, aprovação e fecho pela porta existente. `app/ponto/services/veredito_celula.py:512`, `:568`, `:650-682`, `:723`.
3. **Cumprido no caso de origem.** Oferta adicional por juiz próprio, inclusive hoje após a entrada. `app/colaboradores/services/calendario.py:114-142`.
4. **Cumprido.** Sobreposição autorizada, alcance compartilhado com a folha e recusa também no POST. `app/ponto/precedencia.py:136-179`, `app/folha/export.py:130-159`, `app/ponto/services/veredito_celula.py:550-556`.
5. **Cumprido para batida existente.** Batida posterior pendente de prova específica. `app/colaboradores/services/calendario.py:118`, `app/ponto/tests/test_folga_no_resolver_dia.py:156`.
6. **Parcial.** Desfazer e refazer implementados, com o bloqueio acima. `app/ponto/services/ausencia.py:1308-1320`, `app/ponto/services/veredito_celula.py:658-673`.
7. **Cumprido no servidor.** `regularizar_batida` para resolver e `editar_ausencias` para cancelar. `app/ponto/views.py:3604`, `:2485`, `:2963`. Direitos da conta indicada [nao verificado].

**Caso de origem e caminhos antigos**

- As duas formas do caso de origem têm testes que exigem ausência aprovada, célula justificada, cobertura vencedora, zero desconto, trilha e encerramento do chamado e da pergunta. Também há cobertura dos três ciclos e do caso sem pergunta. `app/ponto/tests/test_folga_no_resolver_dia.py:80-145`.
- Sem os parâmetros novos, permanece a ordem das recusas anteriores: veredito inválido, tranca, guarda quando aplicável, motivo da pergunta aberta e validação da operação. Justificado, Trabalhou, Não trabalhou e lote conservam seus caminhos. `app/ponto/services/veredito_celula.py:509-568`, `:648-682`, `app/ponto/views.py:3641-3663`.
- Com `botao_abono`, exige primeiro motivo, depois cadastro válido, oferta e guardas do dia. Competência aprovada sem TXT e trancada recusam. TXT vigente livre admite ato humano pela regra existente. `app/ponto/services/fechamento.py:2073-2105`, `app/colaboradores/services/calendario.py:140`.

**Leitores e alcance**

- `resolver_dia_oferecido` conserva o predicado e seus insumos. O lote conserva a seleção pelo campo antigo. `app/colaboradores/services/calendario.py:100-108`, `:1058`, `app/templates/colaboradores/partials/_calendario_grade.html:161`.
- Ficha e gaveta da tela Resolver habilitam a carga nova conforme o direito. Uma consulta aos tipos marcados, mais histórico e trancas quando houver marca. `app/colaboradores/views.py:2260`, `app/colaboradores/services/drawer.py:142`, `app/colaboradores/services/calendario.py:1041-1053`.
- Relatório de furos e PDF recebem os dois campos adicionais de histórico vazios, sem ativar as consultas novas. Tarefa do dia e seus consumidores continuam lendo TT11. O portal/app lê D4 por outra entrada. `app/relatorios/furos.py:184`, `app/relatorios/views.py:1629`, `app/chamados/services/tarefa_do_dia.py:785-799`, `app/api/views.py:1491-1494`.
- Alcance anterior à 12/2026 ou protegido pela guarda recusa falta aprovada. `app/folha/export.py:130-136`, `app/ponto/tests/test_folga_no_resolver_dia.py:181`. Horizonte efetivo por empresa no pouso [nao verificado].

**Desfazer e outros cancelamentos**

- Sequência abono → desfazer → Não trabalhou → abono preserva a identidade do registro e o outro dia. Falta nova de vários dias recusa integralmente. `app/ponto/tests/test_folga_no_resolver_dia.py:207`, `:245`, `:257`.
- Falta anterior abrangendo vários dias fica vigente, com exclusão do desconto apenas no dia coberto. `app/ponto/turnos.py:2906-2922`, `app/folha/export.py:152-159`.
- Pergunta encerrada administrativamente fica fora da devolução de perguntas absorvidas. `app/chamados/services/materializacao.py:1332-1335`, `app/ponto/tests/test_folga_no_resolver_dia.py:234`.
- Cancelamento individual e lote entram em `decidir`. Chamados encaminham rejeição de abertas. App e cron sem chamador direto de cancelamento encontrado. `app/ponto/views.py:2498`, `:2930`, `:2970`, `app/chamados/services/resolver_caso.py:256`.
- Tipo não marcado ganha consulta de marca. Tipo marcado pode relavrar a célula. Dois cancelamentos simultâneos são serializados pela trava e releitura da ausência, com recusa da segunda transição. `app/ponto/services/ausencia.py:131-145`, `:1284`, `:1308-1320`.

**Fila — não segura**

1. **Migration / deploy.** 0083 aditiva, após 0082, com `default=False`. Falta `db_default` persistente para garantir INSERT pelo código velho durante a recarga. Conflito com outra obra viva e SQL efetivo [nao verificado]. `app/ponto/migrations/0083_tipo_ausencia_botao_no_resolver_dia.py:4-9`.
2. **Construtor.** Histórico identifica qualquer ausência de tipo marcado pela data inicial, inclusive lançamento manual de vários dias. Conferir identidade do registro apontado pelo Desfazer. `app/colaboradores/services/calendario.py:1047-1065`.
3. **Permissões.** O link Desfazer consulta `editar_ausencias`, mas a página de destino exige também `ver_ausencias`. `app/templates/colaboradores/partials/_calendario_grade.html:156`, `app/ponto/views.py:2215-2218`.
4. **Folha.** TXT vigente livre admite abono, mas o caminho novo não aciona expressamente a relavra síncrona reservada ao Trabalhou. Conferir mensal e retrato. `app/ponto/services/veredito_celula.py:704-720`, `app/ponto/services/fechamento.py:2348-2359`.
5. **Testes.** Acrescentar batida posterior ao abono e conferir pagamento pela regra vigente. `app/ponto/tests/test_folga_no_resolver_dia.py:156`.

Leitura exclusivamente estática. Hash independente, resultado da pista, sombra e produção [nao verificado].

## 29/12 06:07 · sessao 100cb73cc132 · FOLGA-NO-RESOLVER-DIA · construtor · origem=Code

Correção entregue em `app/ponto/services/veredito_celula.py:567-571`. O import de `PerguntaDisputa` passou para dentro da função, preservando a consulta e sua ordem.

- **Diff:** 1 arquivo, 2 adições, 2 remoções.
- **RED R1:** falha registrada no anexo fornecido, em `app/core/tests/test_contract_direcao_a16.py:132`.
- **Mutante:** restaurar o import no topo e o acesso por `chamados_models`. Deve reproduzir R1 [nao verificado].

`git diff --check` passou. Suíte e `py_compile` não executados, conforme solicitado. [nao verificado]

## 29/12 06:06 · sessao 626359362874 · ESCALA-BOTAO-ADMIN · construtor · origem=Code

Diff entregue na cópia, nos cinco arquivos autorizados.

| Arquivo | Adições | Remoções |
|---|---:|---:|
| `app/escala/services/escala_descreve.py:1` | 6 | 1 |
| `app/escala/tests/test_contract_juiz_escala.py:163` | 4 | 1 |
| `app/escala/tests/test_semselo5_ativo_nao_responde_por_dia.py:135` | 2 | 0 |
| `app/chamados/tests/test_e3_r3_c14_sem_banco.py:78` | 7 | 3 |
| `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:677` | 7 | 0 |
| **Total** | **26** | **5** |

**RED-CERTO — mutantes para certificação**

- Retirar o cabeçalho da bolha (`escala_descreve.py:1`).
- Retirar a autoridade do registro (`core/juizes.py:1347`).
- Retirar a inscrição em HOJE (`test_semselo5_ativo_nao_responde_por_dia.py:135`).
- Retirar o carregador ou alterar seu swap (`calendario_partial.html:53`).
- Suprimir a substituição do carregador pela resposta real (`test_smoke_clique_feriado_vira_trabalho.py:680`).

R1, os 20 casos do escopo e a morte dos mutantes aguardam certificação pelo Code. Suíte e `py_compile` não executados. [nao verificado] [nao verificado]

LEI-AKITA: origem=`escala_descreve.py:18`, testemunha=`core/juizes.py:1347`, RED=R1, quem-mais-le=Espelho e Resolver (`chamados/views_resolver.py:73` e `:88`), juizes novos=0, padrao=Single Source of Truth.

## 29/12 05:54 · sessao b42df8265c13 · GESTAO-DE-CAMPO-CELULAR · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 2 | commit 9241031b13efb7112002da56533ffed743da288f | proximo: leitura final do pouso | onde: app/core/busca.py:129

1. **F3 fechado.** A remoção do nulo acontece antes de todos os filtros, beneficiando cada consumidor de `qs_colaborador`. `app/core/busca.py:129-151`.

2. **Equivalência confirmada por leitura.** Termos sem nulo permanecem idênticos, inclusive `None` e `''`. Os filtros, parâmetros e ordenação são preservados. `app/core/busca.py:129-151`.

3. **Nenhum novo bloqueio identificado.** A busca continua interceptada pelo recorte dos próprios postos. Os dois testes novos cobrem nulo isolado, combinado e busca sem resultado. `app/core/views_gestao_campo.py:27-34`, `app/core/tests/test_gestao_campo.py:217-230`.

4. **F1 — Portão, dono Core.** Cookie manual permite a entrada, limitada aos postos próprios. Cabe na fila pelo corte. `app/core/utils.py:62-65`, `app/colaboradores/services/estrutura.py:349-357`, `x_1_corte.txt:10`.

5. **F2 — Navegação, dono Construtor.** `?app=1` esconde Voltar. Cabe na fila pelo corte. `app/templates/core/_voltar.html:6`, `x_1_corte.txt:10`.

Confirmação independente do hash, execução dos testes e comportamento em produção [nao verificado]. [nao verificado]

## 29/12 05:46 · sessao e528239d580c · GESTAO-DE-CAMPO-CELULAR · construtor · origem=Code

Acerto entregue na cópia, nos dois arquivos previstos.

- `app/core/cell.py:7-28` — filtros por dia civil restaurados na função registrada. Ordenação, limite de 30 no computador e marcação de geofence compartilhados.
- `app/core/services/painel_op.py:98-103` — consulta direta `EscalaColaborador.objects.filter(ativa=True)` restaurada, com o recorte condicional.

### Contagem conferida pelo Git

| Diff | Produto | Testes | [nao verificado]
|---|---:|---:|
| Fatia na BASE | +230 / −63 | +210 / −21 |
| Acerto | +14 / −13 | 0 |
| Fatia acertada | **+230 / −62** | +210 / −21 |

Teto de 230 adições de produto respeitado. `git diff --check` sem ocorrências.

### Mutantes para o verificador

**R1** — em `app/core/services/painel_op.py:98`, substituir a consulta direta por:

```python
qs_escalas = EscalaColaborador.objects.all()
qs_escalas = qs_escalas.filter(ativa=True)
```

**R2** — em `app/core/cell.py:7-25`, restaurar a versão da BASE, recolocando `timestamp__date=hoje` e `batida__timestamp__date=hoje` dentro de `ultimas_batidas`.

Os mutantes existentes permanecem executáveis:

- `app/ponto/tests/test_contract_no_batida_date.py:451` — inserir `Batida.objects.filter(timestamp__date=hoje)` após `hoje = datetime.date.today()`.
- `app/ponto/tests/test_contract_no_batida_date.py:461` — remover literalmente `batida__timestamp__date=hoje, `.

**Validação pendente:** execução de R1, R2, mutantes e suíte pela sessão. Equivalência em execução e quantidade de consultas [não verificado]. [nao verificado]

## 29/12 05:36 · sessao fe2ff9c2aebb · PROVA-NA-MEMORIA · verificador · origem=Code

RESUMO: bloqueia 2 | fila 1 | commit 714c55036b2face5a5adce8cc41c17b7a62dbdd8 | proximo: corrigir prazo efetivo e aviso preventivo nos quatro blocos | onde: x_4_instala_pista2.txt:11

**Verificação**

- B3 fecha. O auxiliar foi eliminado e a trava continua comum à instalação e à volta. `x_4_instala_pista2.txt:2`; `x_4_volta_pista2.txt:2`.
- B4 permanece. `timeout 20` sem `--kill-after` pode esperar indefinidamente se o Docker não terminar após SIGTERM. A pista permaneceria fechada sem aviso. O travamento efetivo está [nao verificado]. `x_4_instala_pista2.txt:11-12,23-24`.
- B5 fecha. Se `--abre` retornar erro ou timeout, `FECHOU` permanece marcado e `para` avisa do fechamento. `x_4_instala_pista2.txt:8,24,28`; `x_4_volta_pista2.txt:8,17,20`.
- B1 continua fechado. A máquina é conferida antes da trava. `x_4_instala_pista2.txt:1-2,13`.
- B2 continua fechado. A cópia anterior é preservada e conferida sob a trava. `x_4_instala_pista2.txt:16,21`; `x_4_volta_pista2.txt:14-19`.
- F2 continua fechado. Erro do Docker mantém a lista de vivos não vazia. `x_4_instala_pista2.txt:11`.
- F3 também fecha. O retorno do `flock`, inclusive 73, é preservado. `x_4_instala_pista2.txt:37`; `x_4_volta_pista2.txt:24`.

**Segundo bloqueio**

- Uma interrupção por Ctrl+C durante a espera pode encerrar o bloco sem passar por `para`. Falta o aviso preventivo de reabertura decidido em x_1. `x_1_decisao_do_laco.md:16`; `x_4_instala_pista2.txt:8,12,22-28`; `x_4_volta_pista2.txt:8,12,16-20`. Reprodução [nao verificado].

**Fila**

- O prazo de 3.600 segundos pode ser ultrapassado pela última consulta, pelo `sleep` e pela tentativa de reabertura. `x_4_instala_pista2.txt:11-12,24`.

**Demais respostas**

- Aspas, `$` e quebras internas são preservados. A substituição remove apenas as quebras finais. `x_4_instala_pista2.txt:2-36`. Colagem interativa efetiva [nao verificado].
- A pista3 repete os mesmos mecanismos e achados. `x_4_instala_pista3.txt:1-38`; `x_4_volta_pista3.txt:1-25`.
- O fechamento impede novos pedidos e preserva os executores existentes. `bin/pista.sh:144-146,167-168,280-286`.
- Ensaios relatados e hash Git da cópia [nao verificado].

## 29/12 05:29 · sessao b4d0d2aba2fb · PROVA-NA-MEMORIA · leitura · origem=Code

RESUMO: decisao a | proximo: simplificar os quatro blocos | onde: x_3_instala_pista2.txt:2,37

- **Mesma classe? Sim.** Concorrência no procedimento manual de instalação.
- x_1, B2 — “Duas instalações simultâneas podem passar pelo MD5 antigo.” `x_1_leitura_1.md:6`.
- x_2, B3 — “O `cat >` trunca o auxiliar antes de adquirir a trava.” `x_2_leitura_2.md:5`.
- **Decisão a.** Elimina os scripts auxiliares, preserva a trava existente e atende à MENOS-E-MAIS. `CLAUDE.md:179-184`.
- A opção b deixa B4 e B5 sem solução, mesmo com um único operador. O corte exige esperar esvaziar e entregar a volta. `x_5_corte.txt:8`; `x_2_leitura_2.md:6-7`.
- Impacto declarado: zero colaboradores e zero minutos. `x_5_corte.txt:3`.
- Preservar os argumentos de `docker ps`, tratar erro e timeout como ocupado e conferir o prazo total. As 360 iterações podem ultrapassar 60 minutos após acrescentar o timeout. `x_3_instala_pista2.txt:12-13`.
- Preservar o retorno do `flock`, inclusive 73, depois de emitir eventual aviso. `x_3_instala_pista2.txt:37`.
- **Aspas e `$`: sim.** O delimitador entre aspas protege o conteúdo do heredoc e as aspas externas preservam o argumento de `bash -c`. Colagem interativa efetiva [nao verificado].
- **Entrada padrão:** `pista.sh` não a lê. O executor recebe `DEVNULL` e o `tail` recebe o arquivo de log. `bin/pista.sh:167-168,233,251,276-340`.
- **Ainda pode ficar fechada sem aviso explícito? Sim.** A conferência do MD5 após a troca pode chamar `para` sem mencionar o fechamento. `x_3_instala_pista2.txt:9-11,27-29`; `x_4_volta_pista2.txt:19-21`.
- Emitir a instrução de reabertura antes do fechamento e repeti-la nas falhas até a abertura confirmada.
- `--abre` também pode ficar aguardando a trava de admissão. `bin/pista.sh:34-37,280-287`. Interrupções reais e travamentos [nao verificado].

DECIDIDO PELA LEI `CLAUDE.md:179-184,231-235` — opção a, contestável.

## 29/12 05:28 · sessao ba5891f6b72c · AUSENCIA-UMA-VIGENTE · construtor · origem=Code

RESUMO: cura entregue | proximo: Code conferir RED e mutantes | onde: `app/ponto/services/dia_decidido.py:544`

A palavra do dia usa os minutos rateados. O Histórico e o relatório em lote recebem o total do lançamento. `app/ponto/services/dia_decidido.py:556-558,624,662`

### Diff contra a BASE

| Arquivo | Adições | Remoções |
|---|---:|---:|
| `app/ponto/services/dia_decidido.py:444` | 13 | 13 |
| `app/ponto/services/espelho.py:329` | 1 | 1 |
| `app/colaboradores/services/calendario.py:931` | 1 | 1 |
| `app/folha/export.py:127` | 1 | 1 |
| `app/folha/tests/test_falta_coberta_por_abono.py:91` | 27 | 39 |

**Saldo líquido do produto: 0. Saldo dos testes: −12.** Ambos dentro do teto, conforme `git diff --numstat`. [nao verificado]

### Mutantes a executar

Sítios em `app/ponto/services/dia_decidido.py`:

| Linha | Substituição literal | Asserção esperada |
|---:|---|---|
| 662 | `cartao = cartao_do_dia(a, dia=a.data)` | R1 |
| 624 | `out[d] = cartao_do_dia(a)` | R3 |
| 486 | `rotulo_de(cobertura)` | R2/R3 |
| 557 | `if _falta_alcancada(ausencia.data, ausencia.colaborador.empresa):` | R3 |
| 582 | `'rotulo': rotulo_de(ausencia),` | R3 |
| 558 | `minutos = ausencia.minutos` | R2/R3 |

Mutante adicional em `app/ponto/services/espelho.py:329`: retirar `dia=_d['data'],`.

As asserções correspondentes estão em `app/folha/tests/test_falta_coberta_por_abono.py:109-123`.

### Mensagem para o merge

Além dos 1.100 minutos retirados de dois colaboradores, há alteração textual em oito dias de outros três colaboradores, correspondentes a 3.900 minutos já descontáveis. A medida anterior antecedeu essa alteração textual. [nao verificado] — dado fornecido, anexo x_1, item 5.

RED, mutantes e suíte ficam para certificação pelo Code, conforme D-8. [nao verificado] [nao verificado]

## 29/12 05:27 · sessao 0686d7d11203 · PROVA-NA-MEMORIA · verificador · origem=Code

RESUMO: bloqueia 3 | fila 1 | commit 714c55036b2face5a5adce8cc41c17b7a62dbdd8 | proximo: corrigir os quatro blocos | onde: x_4_instala_pista2.txt:2

**Bloqueios**

- B3 — O `cat >` trunca o auxiliar antes de adquirir a trava. Uma colagem concorrente pode interromper a leitura do script ativo depois do `--fecha`, deixando a pista fechada silenciosamente. `x_4_instala_pista2.txt:2,23,37`; `x_4_volta_pista2.txt:2,17,24`.
- B4 — Docker travado indefinidamente impede a drenagem de respeitar os 60 minutos, mantendo a pista fechada. `x_4_instala_pista2.txt:12-13,23-24`.
- B5 — No esgotamento da espera, `--abre` pode falhar e o bloco anunciar falsamente que reabriu. `x_4_instala_pista2.txt:24`; `x_4_volta_pista2.txt:18`; `bin/pista.sh:283-286`.

**Respostas**

1. B1 fecha. O `if` protege inclusive o heredoc na colagem interativa, linha a linha. As aspas estão corretas. `x_4_instala_pista2.txt:1-2,36-38`.
2. B2 fecha quanto à preservação do MD5 anterior. A trava é comum aos dois blocos e `-o` impede sua herança pela prova. A segunda instalação após a volta reutiliza a cópia preservada. `x_4_instala_pista2.txt:17,22,37`; `x_4_volta_pista2.txt:19-20,24`; `bin/pista.sh:167-168`.
3. F2 fecha quando o Docker retorna erro. O aviso torna a lista de vivos não vazia. O travamento indefinido permanece em B4. `x_4_instala_pista2.txt:12-13`.
4. A pista3 repete os mesmos mecanismos e achados. `x_4_instala_pista3.txt:1-38`; `x_4_volta_pista3.txt:1-25`.

**Fila**

- F3 — O retorno externo fica invertido: sucesso da instalação retorna 1 e disputa pela trava retorna 0. `x_4_instala_pista2.txt:37`; `x_4_volta_pista2.txt:24`.

Execução real dos blocos e reprodução das corridas [nao verificado].

## 29/12 05:24 · sessao 92545957c825 · GESTAO-DE-CAMPO-CELULAR · construtor · origem=Code

Diff entregue na cópia, somente com adições.

- **Produto (+2 linhas)** — remove o caractere nulo em `qs_colaborador`, antes de interpretar o termo, preservando `None`. `app/core/busca.py:129-130`
- **Testes (+15 linhas)** — R1 cobre `%00` com posto próprio. R2 cobre igualdade das listas e busca sem correspondência. `app/core/tests/test_gestao_campo.py:217-230`

**Mutante para R1 e R2**

Apagar literalmente estas duas linhas de `app/core/busca.py:129-130`:

```python
    if q is not None:
        q = q.replace('\x00', '')
```

RED esperado em ambos os testes por `ValueError` ou `DataError` no filtro de matrícula. `app/core/busca.py:145` [nao verificado].

**Total:** 17 adições, zero remoções. `git diff --check` sem apontamentos.

Suíte e mutante reservados à sessão certificadora [nao verificado]. [nao verificado]

## 29/12 05:24 · sessao ccd4b2dd9f56 · PROVA-NA-MEMORIA · verificador · origem=Code

RESUMO: bloqueia 2 | fila 2 | commit 714c55036b2face5a5adce8cc41c17b7a62dbdd8 | proximo: corrigir os blocos x_4 | onde: x_4_instala_pista2.txt:21

**Bloqueios**

- B1 — Máquina errada. Os quatro blocos executam `cat > ~/pista/...` antes da guarda de hostname. Colar o bloco da pista 2 na pista3 sobrescreve o script auxiliar antes da recusa. Teste exigido: hostname divergente e nenhum arquivo alterado. `x_4_instala_pista2.txt:1,13` e `x_4_volta_pista2.txt:1,13`. [nao verificado]
- B2 — Perda da cópia anterior. Duas instalações simultâneas podem passar pelo MD5 antigo. Pause B antes da cópia, deixe A instalar, retome B: `cp -p` sobrescreve `roda.sh.antes_memoria` com a versão nova. A conferência recusa depois da perda. Teste exigido: duas instalações concorrentes preservam o MD5 anterior. `x_4_instala_pista2.txt:16,21,26`. O bloco da pista3 tem o mesmo defeito. [nao verificado]

**Respostas**

1. O diff fornecido acrescenta uma linha exclusivamente ao contêiner de `suite()`. A limpeza permanece intacta. O certificador e `recursos.sh` consultam outros atributos. `bin/pista_roda.sh:67,83-90`; `bin/pista_certifica.sh:50-111`; `bin/recursos.sh:159-192`. Medidor [nao verificado].
2. As opções são exatamente `rw,exec,size=256m,mode=1777`, com `--memory 6g`. `bin/pista_roda.sh:84-85`. O Chromium usa perfil temporário e `--disable-dev-shm-usage`. `app/core/tests/test_smoke_chromium.py:169`; `app/core/tests/smoke_feriado_chromium.js:23-26`. A mídia de CI também usa temporários. `app/config/settings/ci.py:26-32`. O PostgreSQL é separado e staticfiles tem montagem própria. `app/config/settings/ci.py:6-18`; `bin/pista_roda.sh:54,89`. Contabilização efetiva no cgroup, conteúdo ocultado pela montagem e comportamento sob saturação [nao verificado].
3. Quando a falta de espaço produz retorno não zero, o executor conserva esse retorno, confere o estado Docker e o entrega ao `espera`. `bin/pista_roda.sh:95-117,134-139`; `bin/pista.sh:217-235`. O certificador recusa rc diferente de zero. `bin/pista_certifica.sh:76-77`. Saturação real com eventual verde [nao verificado].
4. Sim. O caso25 verifica os argumentos efetivamente enviados ao Docker simulado, quantidade de montagens, opções exatas, memória e ausência de tmpfs na limpeza. As quatro mutações perguntadas quebram suas asserções. `bin/tests/test_pista_admissao.sh:83-105,1110-1129`. Execução dos sete mutantes [nao verificado].
5. Os MD5 do `pista.sh` e do novo `roda.sh` conferem com a cópia local. Em execução isolada, a instalação guarda o anterior e a volta restaura seus bytes mediante conferência. `x_4_instala_pista2.txt:15-21`; `x_4_volta_pista2.txt:14-19`. O fechamento impede novos pedidos e permite os já admitidos avançarem. `bin/pista.sh:146-148,178-186,281-286`. MD5 instalado nas máquinas [nao verificado].
6. Sim, a divergência é possível. O selo copia o executor do repositório, enquanto a pista chama o instalado. `bin/tests/test_pista_admissao.sh:176-178`; `bin/pista.sh:167`. O certificador aceita pelas provas existentes, sem conferir o MD5 do executor. `bin/pista_certifica.sh:50-114` . O pre-push usa seu próprio contêiner. `bin/pre-push.sh:143`.

**Fila — dono INFRA**

- F1 — Falta diagnóstico específico de pasta cheia. O selo simula rc=1, sem provocar ENOSPC. `bin/pista_roda.sh:109-117`; `bin/tests/test_pista_admissao.sh:1116-1129`.
- F2 — A drenagem pode interpretar falha de `docker ps` sem saída como pista vazia. Exigir leitura bem-sucedida antes de declarar vazio. `x_4_instala_pista2.txt:11-12`.

**Medida:** os 94 MB e 5,3 GB informados cabem nos limites do aval atualizado. Comparação antes/depois, logs originais e identidade Git da cópia [nao verificado].

## 29/12 05:23 · sessao 081e6eecc804 · AUSENCIA-UMA-VIGENTE · leitura · origem=Code

RESUMO: decisao R1 | proximo: reduzir o rateio ao leitor do dia e conferir o RED | onde: app/ponto/services/dia_decidido.py:544

**1. A reprovação procede.**

- A porta `ponto:painel_ausencia` entra pela URL, chama `_historico_do_colab`, que chama `linha_do_tempo`. O molde imprime o período, a quantidade de dias e `h.rotulo`. `app/ponto/urls.py:77`, `app/ponto/views.py:2045,2116,2141`, `app/templates/ponto/partials/painel_ausencia.html:195-198`.
- O censo completo dos chamadores diretos de produção é:

| Função | Leitor | Unidade |
|---|---|---|
| `rotulo_de` | `do_dia` (`dia_decidido.py:486`) | Dia |
| `rotulo_de` | `cartao_do_dia` (`dia_decidido.py:582`) | Ambas |
| `cartao_do_dia` | `decididos_do_periodo` (`dia_decidido.py:624`) | Dia |
| `cartao_do_dia` | `linha_do_tempo` (`dia_decidido.py:662`) | Lançamento |
| `decididos_do_periodo` | `app/ponto/services/espelho.py:668` | Dia |
| `decididos_do_periodo` | `app/colaboradores/services/calendario.py:768` | Dia |
| `linha_do_tempo` | `app/ponto/views.py:2045` | Lançamento |
| `linha_do_tempo` | `app/ponto/services/atestados_lote.py:57` | Lançamento |

- O PDF e o app também recebem a palavra diária pelo espelho. `app/relatorios/pdf_espelho.py:180,641`, `app/api/views.py:1341,1410`.
- Histórico e lote passam indevidamente a mostrar 7h20, 8h e 9h pelos lançamentos de 22h, 16h e 27h. O CSV ainda carrega os minutos totais. `app/ponto/services/dia_decidido.py:556-558,640-662`, `app/ponto/services/atestados_lote.py:128`, `x_7_conta_em_producao.txt:25-34`.

**2. R2 deixa dívida anterior.** O corte determina retirar a falta quando vence abono integral e preservar a divisão financeira. x_3 explicitamente destinou os oito dias à lista, e x_4 aplicou o mesmo entendimento à multiplicidade preexistente. O portão continua vedando divergências introduzidas pela obra. `app/docs/CORTES.md:3294-3296,3303`, `x_3_decisao_v5.md`, item B2; `x_4_decisao_v7.md`, item 3.

**3. R1 fecha todos os caminhos de produção identificados.** Os dois chamadores de `do_dia` têm a data efetiva disponível. O Histórico e o lote continuarão recebendo o total. Na virada, consulta-se `_falta_alcancada` pela data efetiva, respeitando competência, empresa e guarda, com denominador do registro inteiro. `app/ponto/services/espelho.py:329`, `app/colaboradores/services/calendario.py:931`, `app/folha/export.py:110-136`.

**4. DECIDIDO PELA LEI ENTRADA-DE-OBRA (5): R1, redução de escopo | contestável.** `CLAUDE.md:277-281`.

Trocas propostas em `app/ponto/services/dia_decidido.py`:

- 445: acrescentar `dia=None` à assinatura de `do_dia`; 486: `rotulo_de(cobertura, dia=dia)`.
- 544 e 575: acrescentar `*, dia=None`; ajustar as respectivas docstrings e o comentário da linha 550.
- 556-558: condicionar o rateio a `dia is not None`, `DESCONTADO`, falta aprovada com `data_fim`; usar `_falta_alcancada(dia, ausencia.colaborador.empresa)` e `_rateio_por_dia(ausencia, dia, dia).get(dia, 0)`.
- 582: `rotulo_de(ausencia, dia=dia)`; 624: `cartao_do_dia(a, dia=d)`.
- Passar `dia=_d['data']` em `app/ponto/services/espelho.py:329` e `dia=data` em `app/colaboradores/services/calendario.py:931`. Conservar `dia_decidido.py:662`.

**RED e teto dos testes**, em `app/folha/tests/test_falta_coberta_por_abono.py`:

- 20,111-117: importar também `dia_decidido`, guardar o registro criado e conferir sua linha de Histórico com `(dias, minutos, rotulo) == (3, 1440, 'Falta (desconta 24h)')`. Manter a palavra diária de 8h na 12. Acrescentar ao laço um intervalo de 19 a 21/11, esperando 24h no primeiro dia e 8h no último; ajustar as expectativas financeiras de 118 e 120 incluindo `INI: 480`.
- 103-108 e 238-244: incorporar a folga pendente como quarto dia de F2, preservando sua expectativa de desconto. Economia de 5 linhas.
- 124-135: condensar em sete linhas, formando uma lista de pares `(desconto, cobertura, minutos_da_cobertura)`, um mapa de expectativas e um único laço de lançamentos. Economia de 5 linhas.
- 91-92: conferir diretamente a palavra retornada por `next`; 178-179: retirar o `subTest` isolado, mantendo sua asserção. Economia de 2 linhas.
- Saldo estimado pelos números fornecidos: produto 154/160, teste 330 + 2 − 12 = **320/320**, incluindo os dublês. Diff final, RED executado e suíte [nao verificado]. [nao verificado]

**5. Mensagem do merge.** Além das duas pessoas e dos 1.100 minutos retirados, declarar a mudança exclusivamente textual em oito dias de três outras pessoas da 12, correspondentes a 3.900 minutos já descontáveis. Histórico conserva os totais dos lançamentos. A medida anterior antecedeu essa alteração textual. `x_7_conta_em_producao.txt:25-34`, `x_2_leitura_final_que_reprovou.md`.

Pouso condicionado à prova final exigida pelo corte. Hash Git e medida final [nao verificado]. `app/docs/CORTES.md:3302-3305`.

## 29/12 04:59 · sessao 04443b015380 · GESTAO-DE-CAMPO-CELULAR · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 3 | commit 742ccf3aa9ecbe441d2df911712b258097e704b1 | proximo: volta do construtor | onde: app/core/views_gestao_campo.py:22

**Conferência dos sete itens**

1. **Recorte:** função única composta por `ligacoes_vivas` e `donos_dos_postos`, conforme x_8. Lista, busca, contador e detalhe ficam restritos aos postos próprios ativos, antes de qualquer limite. O nome do posto alheio da escala também é suprimido. `app/colaboradores/services/estrutura.py:349-357`, `app/core/views_gestao_campo.py:27-51`.

2. **Quem entra:** conta de campo ausente, bloqueada ou desligada da pessoa resulta em 404, inclusive em sessão anterior ao bloqueio. Direito manual, navegador sem carimbo e `app=1` solto são insuficientes. O superusuário conserva a exceção de x_8, com recorte territorial. `app/colaboradores/mixins.py:347-364`, `app/core/tests/test_gestao_campo.py:101-143`.

3. **Só lê:** ambas as portas recusam métodos diferentes de GET e HEAD. Nenhum escritor funcional identificado no caminho específico da tela. Há teste de SQL, callbacks e contagem das tabelas funcionais. `app/core/views_gestao_campo.py:22-52`, `app/core/tests/test_gestao_campo.py:245-257`.

4. **Número:** Todos corresponde à lista filtrada. Equipe e Em turno vêm do mesmo leitor usado no computador. O turno noturno usa a janela de três dias da casa. A lotação cadastral determina a equipe, inclusive quando a escala aponta para outro posto. Posto vazio permanece na lista com zero integrantes e zero em turno. A classificação da casa continua `sem_escala`, sem indicador inventado de descoberto. `app/core/views_supervisao_campo.py:39-49`, `app/core/views_painel_campo.py:110`, `app/ponto/turnos.py:2209-2223`, `app/ponto/selecao_periodo.py:237-249`, `app/templates/core/gestao_campo.html:28-34`.

5. **Sigilo:** o conteúdo específico de Postos apresenta cadastro, equipe, escala e turno. Nenhum campo de ausência, resposta ou chamado interno é renderizado. `app/templates/core/gestao_campo.html:5-34`.

6. **Custo:** leitores em lote, com município carregado junto e blocos da escala pré-carregados. Há teste de estabilidade das consultas com 100 pessoas, limites de 14/15 consultas e navegação a 375 px. Ambas as cascas carregam a folha compartilhada. `app/colaboradores/services/gaveta_posto.py:28-51`, `app/core/tests/test_gestao_campo.py:221-275`, `app/templates/base.html:17`, `app/templates/base_app.html:17`.

7. **Exemplo:** a busca no código da cópia não encontrou consumidores remanescentes do arquivo removido. A entrada utiliza os leitores reais. `app/core/views_gestao_campo.py:4-8,27-35`.

**Fila — 3 itens**

- **F1 — Portão, dono Core:** navegador autenticado pode fornecer manualmente `hasner_app=app`, aceito pelo leitor atual de carimbo. O alcance continua restrito aos próprios postos. `app/core/utils.py:46-65`, `app/core/views_gestao_campo.py:11-12`.
- **F2 — Navegação, dono Construtor:** abrir o detalhe carimbado com `?app=1` suprime o botão Voltar. A prova a 375 px exercita o aplicativo, enquanto a outra casca recebe apenas renderização controlada. `app/templates/core/_voltar.html:6`, `app/core/tests/test_gestao_campo.py:229-275`.
- **F3 — Busca, dono Construtor:** conferir `GET /webview/gestao-campo/?q=%00` com acesso válido. O parâmetro chega sem tratamento de caractere nulo ao filtro SQL. Eventual erro da página [nao verificado]. `app/core/views_gestao_campo.py:29-32`, `app/core/busca.py:129-145`.

**Limite da leitura:** confirmação independente do hash, placar dos 21 defeitos, comportamento em produção e medição na sombra [nao verificado]. Nenhuma prova executada nesta leitura.

## 29/12 04:57 · sessao f57b69f345b3 · AUSENCIA-UMA-VIGENTE · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 4 | commit 725e8c8c555fa783dec97f86b17c67c5c9e2326d | proximo: suíte inteira e bateria | onde: app/folha/tests/test_falta_coberta_por_abono.py:167

1. **Bloqueio de x_2 fechado.** No cenário misto, novembro conserva palavra, datas, dias e horas. O cartão livre mantém os totais do motor e a palavra perde o acréscimo histórico. F6 confere os quatro campos. `app/ponto/services/espelho.py:1354-1358,1396`, `app/relatorios/cartao_pela_celula.py:390-438`, `app/folha/tests/test_falta_coberta_por_abono.py:186-197`.

2. **D-2 confirmada estaticamente.** A cobertura que permite retirar uma parcela da folha também inclui o dia em `justificadas`. O motor exclui esse conjunto de `datas_falta`, inclusive na composição por fatias. Nenhum caminho contrário encontrado. `app/folha/export.py:151-160`, `app/ponto/services/efeito_ausencia.py:53-65`, `app/ponto/services/espelho.py:1175`, `app/ponto/motor_calculo_v2.py:3024-3047`, `app/ponto/services/fechamento.py:429-439`.

3. **Competência e lavratura parcial preservadas.** As datas vêm das parcelas filtradas. As horas vêm do fechamento ou do DiaPago, ambos alimentados pelo mesmo mapa de minutos. `app/relatorios/cartao_pela_celula.py:337,365,385,429-438`, `app/ponto/services/fechamento.py:1182-1184,1470-1475`. Relavratura seletiva do item (7) [nao verificado].

4. **Retirada consistente.** `_decididas`, `datas_falta` e `totais_aplicados` continuam tendo consumidores. F6 preserva multiplicidade, guarda e rescisão, além das conferências R1 e R2. `app/relatorios/cartao_pela_celula.py:365,398,428,482`, `app/folha/tests/test_falta_coberta_por_abono.py:167-202`.

5. **Falta sem abono integral continua descontando na folha.** A retirada exige simultaneamente falta aprovada, competência alcançada e cobertura abonadora integral. F4 e F9 conferem as exclusões. `app/folha/export.py:151-160`, `app/ponto/turnos.py:2817-2834`, `app/folha/tests/test_falta_coberta_por_abono.py:122-136,238-243`.

**Fila, sem bloquear**

- ESMERIL/DP: divergências preexistentes de multiplicidade, abono parcial e palavra vencedora. `app/ponto/motor_calculo_v2.py:3038`, `app/ponto/services/dia_decidido.py:485`.
- Construtor: ampliar provas de atestado integral e exceção por empresa nos leitores. `app/folha/tests/test_falta_coberta_por_abono.py:71,161`.
- Inteligência: alertas anteriores e desempate do ranking [nao verificado]. `app/inteligencia/management/commands/gerar_alertas.py:22`, `app/inteligencia/views.py:16-27`.
- DP/Resolver: concordância da gaveta após relavratura [nao verificado]. `app/chamados/services/resolver.py:356`.

**Limite da leitura:** identidade Git da cópia, comparação efetiva com o sistema no ar e impacto final em produção [nao verificado].

## 29/12 04:57 · sessao 3752135a145e · FOLHA-GESTAO-ETAPA-3 · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 3 | commit 4e83b3b7b118c68f0e6000d3097e560da9183dcd | proximo: comparação em produção, suíte, bateria e leitura final | onde: app/docs/CORTES.md:3357-3362

1. **Correções de x_3 feitas.** Os quatro campos são conservados na volta do TXT, com asserção específica. `app/folha/views.py:150-152`, `app/folha/tests/test_gestao_txt.py:206-214`
2. O texto «Em sombra» saiu. Manual e explicação do teste agora distinguem Folha, retrato e Tela anterior corretamente. `app/folha/views_gestao.py:1`, `app/templates/core/manual.html:162-164`, `app/folha/tests/test_retrato_folha_contador.py:217-220`
3. **Guardas do TXT preservadas.** Endereços externos, fragmentos indevidos e seleção financeira inválida continuam recusados. Os novos campos inválidos são neutralizados ao abrir a tela. `app/core/respostas.py:48-66,114-116`, `app/folha/views.py:147-197`, `app/folha/views_gestao.py:147-156,315`
4. **Reversibilidade.** Pelo diff fornecido, a reversão isolada restaura o menu e a exigência das duas permissões. As três telas conservam seus endereços. `app/templates/base.html:150-154`, `app/folha/views_gestao.py:31-34`, `app/folha/urls.py:8,36`, `app/ponto/urls.py:29`. Histórico Git e reversão efetiva [nao verificado].
5. **Permissões corretas.** Ler exige `ver_folha`. Aprovar, reabrir e gerar TXT continuam exigindo `editar_folha`. O teste do leitor exclusivo verifica as recusas e a conservação do estado gravado. `app/folha/views_gestao.py:31-34`, `app/ponto/views.py:1487,1512`, `app/folha/views.py:127-133,169-175`, `app/folha/tests/test_gestao_folha.py:247-279`
6. O juiz de entrada no TXT permanece o mesmo, com teste de igualdade dos bytes entre as origens. `app/folha/views.py:267-272`, `app/folha/tests/test_gestao_txt.py:348-390`
7. **Navegação.** Menu Folha e rótulo acessível corretos, com teste de clique pelo leitor exclusivo. `app/templates/base.html:150-154`, `app/folha/tests/test_smoke_gestao_folha.py:613-637`. Nenhuma instrução residual para procurar Fechamento no menu encontrada. A busca consultada trata de objetos do sistema. `app/core/busca.py:203-214`

**Fila (3)**

- **Sessão:** comprovar o commit único e sua reversão no histórico Git. A cópia disponível carece dos metadados Git. [nao verificado] [nao verificado]
- **Construtor:** os quatro campos novos aceitam valores arbitrários no endereço de retorno, embora a tela os neutralize. Falta testar o envelope adulterado com esses próprios campos. `app/folha/views.py:150-163`, `app/folha/views_gestao.py:147-156`, `app/folha/tests/test_gestao_txt.py:485-500`
- **Construtor:** staff sem `ver_folha` recebe o item Folha e encontra 404 ao clicar, comportamento já existente no destino anterior. `app/templates/base.html:126-154`, `app/folha/views_gestao.py:33-34`, `app/folha/views_retrato.py:303-304`

Comparação em produção, execução independente da pista, suíte inteira, bateria e pouso [nao verificado]. [nao verificado]

## 29/12 04:50 · sessao fa96d7dbc20c · GESTAO-DE-CAMPO-CELULAR · construtor · origem=Code

RESUMO: achado | produto 230 de 230, teste 210 de 210 | proximo: Code executar RED, mutantes e bateria | onde: app/core/tests/test_gestao_campo.py:513

## Construção entregue

A fatia 3/3 está implementada na cópia indicada.

- **Meu dia** na entrada original de Gestão e **Postos** no novo endereço `/webview/gestao-campo/postos/`. `app/core/urls.py:31-32`
- Cobertura operacional, últimas batidas, busca, problemas de presença e casos da Resolver consumidos pelo recorte autorizado. `app/core/views_gestao_campo.py:54-112`
- Projeção dos casos com motivo público, responsável e instante da resposta. `app/core/views_gestao_campo.py:81-112`
- Retornos por destinos nomeados, preservando a origem durante a navegação pela Pessoa. `app/core/views_gestao_campo.py:233-260`
- Leitura funcional dentro da transação somente leitura. `app/core/views_gestao_campo.py:114-127`

## Diff

| Arquivo | Adições |
|---|---:|
| `app/core/views_gestao_campo.py` | 90 |
| `app/core/services/painel_op.py` | 32 |
| `app/chamados/services/resolver_lavrado.py` | 23 |
| `app/chamados/services/resolver.py` | 16 |
| `app/core/cell.py` | 13 |
| `app/core/busca.py` | 3 |
| `app/core/urls.py` | 1 |
| `app/templates/core/gestao_campo.html` | 13 |
| `app/templates/core/_gestao_campo_meu_dia.html` | 32 |
| `app/templates/core/_gestao_campo_pessoa.html` | 7 |
| **Produto** | **230/230** |
| `app/core/tests/test_gestao_campo.py` | **210/210** |

Diff disponível na cópia de trabalho, sobre o hash `85bef8f2b1df94789b4520f2223a47bc3df86662`.

## RED e guarda

O comando de RED foi tentado antes da implementação e interrompido por `ModuleNotFoundError: No module named 'django.core'`. A execução parou em `app/manage.py:11`, antes da porta HTTP.

Verificações realizadas:

- Análise sintática dos oito arquivos Python alterados.
- Conferência estrutural dos pares de tags nos três templates.
- `git diff --check` sem ocorrências.

**RED HTTP, GREEN, mordida dos mutantes e navegador permanecem [nao verificado].**

### Mutantes a executar

| RED | Defeito literal | Sítio |
|---|---|---|
| R1 | Mapear `parcial` para `descoberto` | `app/core/services/painel_op.py:262` |
| R2 | Trocar `sem_escala` por `critico` | `app/ponto/selecao_periodo.py:241` |
| R3 | Renderizar posições sem cobertura pela equipe cadastrada | `app/templates/core/_gestao_campo_meu_dia.html:12` |
| R4 | Renderizar cobertura vencida como em andamento | `app/templates/core/_gestao_campo_meu_dia.html:12` |
| R5 | Substituir o responsável administrativo por `Você` | `app/core/views_gestao_campo.py:103` |
| R6 | Chamar a Resolver lavrada global | `app/core/views_gestao_campo.py:86` |
| R7 | Remover os filtros territoriais do painel | `app/core/services/painel_op.py:77` |
| R8 | Retirar `colaborador_id__in` da atividade | `app/core/cell.py:13` |
| R9 | Aplicar o teto da busca antes do recorte | `app/core/busca.py:172` |
| R10 | Limitar as batidas globais a 30 antes do recorte | `app/core/cell.py:15` |
| R11 | Retirar a condição de conta CAMPO ativa | `app/colaboradores/mixins.py:365` |
| R12 | Ler os chamados do titular pelo queryset irrestrito | `app/core/views_gestao_campo.py:84` |
| R13 | Contar casos anteriores à exclusão dos internos | `app/templates/core/_gestao_campo_meu_dia.html:24-26` |
| R14 | Retirar a guarda GET/HEAD | `app/core/views_gestao_campo.py:124` |
| R15 | Inserir `LogAuditoria.objects.create` durante o GET | `app/core/views_gestao_campo.py:126` |
| R16 | Usar assunto ou título como motivo público | `app/core/views_gestao_campo.py:106` |
| R17 | Projetar e renderizar `resposta_lista` | `app/core/views_gestao_campo.py:107` |
| R18 | Converter falha de leitor em lista vazia | `app/core/views_gestao_campo.py:63-69` |
| R19 | Substituir a leitura em lote por uma consulta por pessoa | `app/core/services/painel_op.py:85` |
| R20 | Contar todos os postos no número de descobertos | `app/templates/core/_gestao_campo_meu_dia.html:12` |
| R21 | Fazer Pessoa retornar incondicionalmente ao posto | `app/core/views_gestao_campo.py:237` |
| R22 | Impor `min-width:400px` ao cartão | `app/templates/core/_gestao_campo_meu_dia.html:12` |

Os testes correspondentes estão em `app/core/tests/test_gestao_campo.py:513-675`. **Mutantes derrubados em execução: nenhum confirmado.** [nao verificado]

## Consultas e saldo

| Recorte | Lavrada | Viva | HTTP completo |
|---|---:|---:|---:|
| 1 pessoa | ≤45 | ≤95 | ≤120 |
| 50 pessoas | ≤45 | ≤95 | ≤120 |
| 100 pessoas | ≤45 | ≤95 | ≤120 |

São os tetos inscritos no teste, com comparação entre os caminhos fresco e vivo. Valores efetivos [nao verificado]. `app/core/tests/test_gestao_campo.py:576-649`

Pendências para fechar a fatia:

- Execução dos RED e dos 22 mutantes.
- Confirmação das duas cascas a 375 px.
- Medição das consultas e das dez aberturas na sombra.
- Provas adicionais específicas de competência paga, HE avulsa e aviso pendente nos recortes de 50 e 100 pessoas. [nao verificado]

## Leitores e escritores

- Recorte territorial e autorização — `app/colaboradores/services/estrutura.py:349-357`, `app/colaboradores/mixins.py:347-365`.
- Cobertura e presença — `app/core/services/painel_op.py:38`, `app/ponto/selecao_periodo.py:237-249`.
- Chamados, sigilo e exigibilidade — `app/chamados/services/resolver_lavrado.py:109`, `app/chamados/services/resolver.py:151`, `app/chamados/services/janela_colab.py:49`, `app/chamados/services/tarefa_do_dia.py:504`.
- Atividade e busca — `app/core/cell.py:11`, `app/core/busca.py:172`.

O caminho construído realiza leituras e composição em memória. A prova de ausência de gravação funcional está preparada em `app/core/tests/test_gestao_campo.py:576-605`, com execução pendente.

A ENTRADA-DE-OBRA já consta em `app/docs/RELATO.md:27843`.

## AVISO AO RONALD

A terceira tela está construída em cópia. Tempo mediano na sombra [nao verificado].

Para testar após o pouso: [nao verificado]

1. Criar a conta CAMPO em Contas e setores e atribuí-la à pessoa. `app/core/urls.py:52-57`
2. Dar os postos em `/gestao-de-campo/`. `app/core/urls.py:58-59`
3. Entrar no aplicativo com o login pessoal comum e tocar **Gestão**. O superusuário possui exceção no portão. `app/colaboradores/mixins.py:347-365`
4. Em Meu dia, tocar no número para consultar os postos descobertos, escolher 2, 4 ou 8 horas de atividade, buscar pessoas ou postos e abrir seus detalhes. `app/templates/core/_gestao_campo_meu_dia.html:5-29`

**Pouso pendente da certificação do Code, verificador, suíte, medida na sombra e opus final com APROVA-DIFF.** `CLAUDE.md:22-34` [nao verificado]

## 29/12 04:40 · sessao 1077ae95d69c · ESCALA-BOTAO-ADMIN · construtor · origem=Code

**ESCALA-BOTAO-ADMIN construída na cópia, sem commit. Certificação integral pendente.** [nao verificado]

O botão ADMIN, a abertura direta da Resolver e o quadro da escala estão implementados. [Juiz da escala](escala/services/escala_descreve.py:13) · [Portas da Resolver](chamados/views_resolver.py:42).

**Saldo real:** 175/200 linhas de produto e 220/220 de teste. [Inventário](/tmp/tmp.pG1uQr5LEG/inventario.txt:2). [nao verificado]

### RED executado

| Mutante | Troca literal plantada | Resultado |
|---|---|---|
| R1 | `n >= 8` → `n >= 1` | RED |
| R2 | `> .20` → `>= .20` | RED |
| R3 | `> 60` → `>= 60`, nas duas pontas | RED |
| R4 | Retirar `or not cel.trabalha` | RED |
| R5 | Retirar `or d in feriados` | RED |
| R6 | `ini = max(ini0, e.data_inicio)` → `ini = ini0` | RED |
| R7 | `in (None, 'intermitente')` → `in (None,)` | RED |

Todos restaurados. Os quatro testes unitários passaram no ensaio isolado, e quatro mutantes adicionais de janela, pontas e moda também produziram RED. [Evidências](/tmp/tmp.pG1uQr5LEG/mutantes_conta.txt:1). [nao verificado]

R8, R11, R12 e R13 produziram RED em sondas parciais. [Evidências](/tmp/tmp.pG1uQr5LEG/sondas_portas_sem_django.txt:1).

**Pendências:** Django, Chromium e Node estão indisponíveis neste ambiente. R9, R10, o mutante HTMX, as consultas reais, a suíte e o portão de produção permanecem [nao verificado]. [Inventário](/tmp/tmp.pG1uQr5LEG/inventario.txt:37). [nao verificado]

O relatório completo registra os mutantes, os sítios, os controles e as pendências para certificação pelo Code.

**[Abrir r.md](/tmp/tmp.pG1uQr5LEG/r.md)**

## 29/12 04:39 · sessao a80f84c42999 · ESMERIL-V2 · leitura · origem=Code

RESUMO: achado | altas 8, médias 13, baixas 3, fora do teto 0 | proximo: montar a lista única para o Ronald | onde: app/docs/INFRA.md:4-49

## ACHADOS — EIXO 8/8: INFRA E STAGING

| Nº | Gravidade | Arquivo:linha | O que é | O que se ganha | Dona |
|---:|---|---|---|---|---|
| 1 | Alta | `app/docs/INFRA.md:4-49` | Uma VM concentra banco, proxy e aplicação. A queda do host interrompe o serviço inteiro. Há diagnóstico de saúde em `app/config/crons.py:466`, mas o tempo de recuperação é [nao verificado]. | Continuidade do atendimento diante da perda do host. | sem dona |
| 2 | Alta | `scripts/backup_all.sh:5-8` e `scripts/backup_tenant.sh:7-17` | O backup diário copia schemas de tenants para disco local, com retenção de 14 dias e validação do índice do dump. O fluxo não inclui schema público, mídia (`app/config/settings/base.py:102-103`) ou banco da mensageria (`mensageria/config/settings.py:32`). Envio externo e cifragem efetivos [nao verificado]. | Recuperação integral do serviço, inclusive após perda da máquina. | sem dona |
| 3 | Alta | `scripts/backup_all.sh:1-8` | Uma falha na consulta dos schemas pode ser mascarada pelo `tr` do pipeline, terminar sem backup e retornar sucesso. O vigia de `bin/cron_run.sh:12-38` depende desse código de retorno. | Detectar imediatamente a ausência da cópia diária. | sem dona |
| 4 | Alta | `scripts/restore_tenant.sh:3-9` | A restauração usa `--clean` sem transação única nem interrupção no primeiro erro, permitindo restauração parcial. A lei restringe seu uso na sombra (`CLAUDE.md:159`). | Preservar a integridade do banco diante de uma restauração interrompida. | sem dona |
| 5 | Alta | `bin/sombra.sh:183-191` | O ensaio de código de uma raia recebe o ambiente da casa e entra na rede que alcança o banco de produção. A separação lógica em `app/config/settings/sombra.py:47-51`, L-077 e o selo `bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:83-90` protegem o caminho normal. Acesso efetivo indevido [nao verificado]. | Isolamento efetivo entre código experimental e dados do cliente. | sem dona |
| 6 | Alta | `bin/sombra.sh:183-191` | O contêiner do ensaio tem limite de CPU e nenhum teto explícito de memória. O selo `bin/tests/test_recursos_sourced.sh:94-103` protege o teto do banco da sombra. Há registro de sonda consumindo 8,6 GB em `app/docs/BACKLOG.md:2903`. | Evitar pressão de memória e indisponibilidade da produção. | SOMBRA-COM-TETO (`app/docs/BACKLOG.md:2903`) |
| 7 | Alta | `bin/deploy.sh:294-397` | A migration antecede a recarga e a prova das rotas. Uma falha posterior encerra o deploy sem compensar a migration. O selo `bin/tests/test_deploy_portoes_antes_do_migrate.sh:90-119` protege os portões anteriores à migração. | Evitar incompatibilidade entre código ativo e schema atualizado. | sem dona |
| 8 | Alta | `app/core/esteira_vigia.py:1331-1358` | A reversão automática ignora o retorno do deploy da versão restaurada. O selo `app/core/tests/test_auto_revert.py:22-54` cobre a seleção da reversão e seu teto. | Confirmar que a versão recuperada realmente entrou no ar. | sem dona |
| 9 | Média | `app/gunicorn.conf.py:23-37` | Um worker que morre pode renascer importando código já presente no volume antes do deploy autorizado. L-012 e L-107 (`app/docs/LEIS.md:70,135`) disciplinam a publicação. | Preservar a fronteira de publicação mesmo quando um worker cai. | DEPLOY-RESPAWN-SEM-PORTAO (`app/docs/BACKLOG.md:2607`) |
| 10 | Média | `scripts/drill_restore.sh:22-92` | O ensaio de restauração usa tenant sintético, comparação manual de contagens e remoção da amostra ao terminar. A prova datada de recuperação integral é [nao verificado]. | Obter veredito automático, evidência auditável e tempo medido de recuperação. | sem dona |
| 11 | Média | `bin/sombra.sh:471-509` e `bin/pista_roda.sh:82-90` | A sombra ensaia comandos Django selecionados, a pista executa a suite e a prova das rotas reais ocorre depois da publicação (`bin/deploy.sh:390-396`). L-083 exige smoke pós-deploy (`app/docs/LEIS.md:112`). | Descobrir falhas de migration, inicialização das cascas, proxy, TLS, assets e crons antes de atender o cliente. | sem dona |
| 12 | Média | `bin/sombra.sh:545-629` | Operações incrementais e sondas podem alterar a sombra mantendo o carimbo do bloco anterior. Os selos `app/core/tests/test_sombra_incremental.py:17-40` e `bin/tests/test_sombra_bloco_falhou_rc.sh:75-87` cobrem partes do fluxo. | Garantir que o carimbo verde corresponde ao estado realmente ensaiado. | SOMBRA-CARIMBO-MENTE (`app/docs/BACKLOG.md:2826`) |
| 13 | Média | `bin/sombra.sh:620-629` | O `echo` final do caminho `--rodar` pode mascarar o retorno de falha do contêiner. O selo `bin/tests/test_sombra_guarda_num_sitio.sh:15-33` protege a fronteira de chamada. | Evitar sonda apresentada como concluída quando a execução falhou. | sem dona |
| 14 | Média | `app/config/crons.py:243-249` | O ensaio cresce até ameaçar o corredor disponível. A ampliação de 25 minutos está registrada e sua margem atual é [nao verificado]. Há guarda de horário e teste em `app/core/tests/test_crons_na_documentacao.py:78`. | Preservar a janela do backup e a disponibilidade do portão de deploy. | CRON-NAO-CABE-SOMBRA-155-MIN (`app/docs/BACKLOG.md:894`) |
| 15 | Média | `app/core/integrador_lote.py:713-753` | O integrador pode prosseguir para push e deploy após falha de commit de código já copiado. O selo `app/core/tests/test_selo_pronta_nao_e_residuo.py:211-237` verifica o resultado do deploy. A obra registra a condição como dormente. | Assegurar correspondência entre código publicado e commit recuperável. | INTEGRADOR-COMMIT-RECUSADO-SEGUE-AO-DEPLOY (`app/docs/BACKLOG.md:808`) |
| 16 | Média | `bin/deploy.sh:182-210` | Migrations simultaneamente pendentes no core e na mensageria podem bloquear tanto o deploy normal quanto o restart. Existem portões cobertos por `bin/tests/test_deploy_portoes_antes_do_migrate.sh:90-119`. | Publicação coordenada quando os dois serviços precisam migrar. | DEPLOY-PORTAO-RESTOS-V6 (`app/docs/BACKLOG.md:2615`) |
| 17 | Média | `bin/deploy.sh:290-321` | O restart verifica a existência de cron em execução, sem exclusão mútua que impeça um cron de nascer entre a verificação e o restart. | Evitar interrupção de trabalho em andamento. | DEPLOY-EXCLUSAO-ENVELOPE (`app/docs/BACKLOG.md:2616`) |
| 18 | Média | `.gitignore:41` | O compose principal está explicitamente excluído da versão. A conferência de CPU em `bin/recursos.sh:196-197` cobre parte da configuração operacional. Uma receita integral alternativa na cópia é [nao verificado]. | Reduzir o tempo de reconstrução do ambiente. | sem dona |
| 19 | Média | `docker-compose.mensageria.yml:1-26` | A mensageria declara reinício automático e espera pelo banco saudável, sem limite explícito de memória ou healthcheck próprio. A conferência de recursos verifica o cpuset (`bin/recursos.sh:179-197`). | Limitar o impacto sobre os demais serviços e detectar falha interna. | sem dona |
| 20 | Média | `Caddyfile:7-20` | O proxy não declara limite de corpo total nem de ritmo. Há vigia de login (`bin/vigia_logins.sh:18-24`) e validações específicas de tamanho (`app/api/tests/test_o19_ausencia_diz_por_que_falhou.py:93-97`). | Reduzir saturação por requisições grandes ou repetidas. | sem dona |
| 21 | Média | `bin/recursos.sh:69-81` | O isolamento dos testes limita CPU e memória, mas não declara limite de I/O. Há vigia de ocupação e retenção em `bin/disco_estado.py:19-34`, com selo `bin/tests/test_disco_estado.sh`. A contenção efetiva no disco é [nao verificado]. | Reduzir a interferência de testes e ensaios sobre as operações de produção. | sem dona |
| 22 | Baixa | `app/Dockerfile:1-44` e `mensageria/Dockerfile:1-4` | Os Dockerfiles não declaram usuário de execução sem privilégios. O compose da mensageria também omite `user` (`docker-compose.mensageria.yml:1-26`). Usuário efetivo em produção e selo específico [nao verificado]. | Reduzir os privilégios disponíveis dentro dos contêineres. | sem dona |
| 23 | Baixa | `app/Dockerfile:1,29-35` e `mensageria/Dockerfile:1` | As imagens-base usam tags mutáveis e os pacotes do sistema não têm versões fixadas. `bin/recursos.sh:145-174` confere as camadas da imagem existente para a pista. | Reproduzir a imagem após rebuild ou recuperação. | sem dona |
| 24 | Baixa | `docker-compose.mensageria.yml:10` | A mensageria recebe o arquivo de ambiente inteiro. L-076 (`app/docs/LEIS.md:105`) e `bin/tests/test_segredo_fora_do_argv.sh:2` protegem a passagem de senhas pelo comando de teste. O escopo efetivo das credenciais da mensageria é [nao verificado]. | Restringir a exposição dos segredos aos serviços que necessitam deles. | sem dona |

## PARA ADR

- **Separação core/UI/mensageria.** Preserva a responsividade das rotas de autenticação e batida diante do trabalho das demais telas (`app/docs/INFRA.md:35-49`).
- **Código montado por volume e recarga graciosa.** Desenho explícito, sustentado pelas L-012 e L-107, com assimetria conhecida entre a publicação de templates e código Python (`app/docs/INFRA.md:73-97`; `app/docs/LEIS.md:70,135`).
- **Produção e ensaio no mesmo host.** A divisão de núcleos, os limites dos contêineres de teste e as cercas de recursos reduzem a disputa (`app/docs/INFRA.md:7-32`). A execução efetiva das cercas é [nao verificado].
- **Sombra para ensaio com dados mascarados e pistas para testes automatizados.** A divisão atende duas formas de validação complementares (`bin/sombra.sh:327-352`; `bin/pista_roda.sh:82-90`).
- **Certificação da pista por árvore, camadas da imagem e resultado da suite.** O contrato define expressamente seu alcance (`bin/pista_certifica.sh:6-25`).
- **TLS gerenciado pelo Caddy.** Renovação por ACME e emissão sob demanda condicionada à consulta ao aplicativo (`Caddyfile:1-5,25-38`).

## NÃO LIDO

| Objeto | Limite da leitura |
|---|---|
| Compose principal | Ausente da cópia por `.gitignore:41`. Portas publicadas, volumes, usuário, limites de memória e políticas efetivas de reinício do banco, proxy, core e UI [nao verificado]. | [nao verificado]
| Tempo de recuperação | A mensageria declara `restart: unless-stopped` (`docker-compose.mensageria.yml:9`) e o controlador da esteira declara reinício após 10 segundos (`bin/hasner-slots.service:20-21`). RTO do serviço ao cliente [nao verificado]. |
| Backup real | Frequência escrita diária às 04:25 (`app/config/crons.py:327`), com RPO nominal de aproximadamente 24 horas se cada execução suceder. Última cópia íntegra, armazenamento externo, cifragem e RPO real [nao verificado]. |
| Última prova de restauração | O registro localizado de 06/12 aponta sombra verde (`app/docs/RELATO.md:9438`). Em 07/12 há registro de restauração com falha de coluna (`app/docs/RELATO.md:7292`). Prova de recuperação integral em máquina nova [nao verificado]. |
| Volta com migration nova | A volta registrada por `bin/vigia_logins.sh:87` usa revert e deploy sem migrate. Existe o padrão expand-contract, L-127 (`app/docs/LEIS.md:150`). Compatibilidade efetiva das migrations com versões anteriores [nao verificado]. |
| Rede e TLS efetivos | Há configuração de cookies seguros, HSTS e tratamento do proxy (`app/config/settings/saas.py:100-107`; `app/config/settings/base.py:54-66,140`). Cabeçalhos recebidos pelo cliente, firewall, exposição sem proxy e validade atual dos certificados [nao verificado]. |
| Acesso ao servidor | A porta de sonda registra chamador, banco, hash e resultado (`bin/sonda_leitura.sh:245-252`). Contas SSH, chaves compartilhadas, permissões administrativas e trilha de acesso ao host [nao verificado]. |
| Scripts de sombra e pista | Leitura parcial dos auxiliares `sombra_db.sh`, `sombra_trava.sh`, `sombra_incremental.sh`, `pista.sh`, `pista_roda.sh` e `pista_certifica.sh`. Partes fora das janelas examinadas e scripts Python auxiliares de mascaramento [nao verificado]. |
| Settings | `base.py`, `prod.py` e `saas.py` lidos. Settings de desenvolvimento, CI, teste do motor e sombra examinados por trechos. Configuração efetivamente carregada no servidor [nao verificado]. | [nao verificado]
| Voltas específicas de dados | Leitura parcial de `bin/restore_o263_comp10.py:2-6`, `bin/restore_relavratura_10_2026.py:2-7` e `bin/ensaio_reversao_o263_sombra.sh:140-170`. Execução e resultados [nao verificado]. |
| Medidas operacionais | CPU, RAM, latência, I/O, ocupação do disco, serviços e timers efetivamente ativos, execução dos selos e incidência dos riscos em produção [nao verificado]. |



## 29/12 04:37 · sessao 6b0bdc4e9d4a · - · - · origem=Ronald (tmux)

| Gravidade | Arquivo:linha | Achado e ganho | Dona |
|---|---|---|---|
| Alta | scripts/backup_all.sh:5-8; scripts/backup_tenant.sh:7-17 | Backup por schema de tenant, local, sem cifragem ou envio externo no fluxo. Não inclui `public`, arquivos de mídia (app/config/settings/base.py:102-103) ou banco da mensageria (mensageria/config/settings.py:32). Recuperar o serviço inteiro e sobreviver à perda da máquina. | sem dona |
| Alta | scripts/backup_all.sh:1-8 | Falha na consulta de schemas pode ser mascarada pelo `tr` do pipeline, terminar sem dump e com rc zero. Fazer o vigia perceber a ausência de backup, pois bin/cron_run.sh:12-38 julga pelo rc. | sem dona |
| Alta | scripts/restore_tenant.sh:3-9 | Restore usa `--clean --if-exists` na base configurada sem transação única ou interrupção no primeiro erro. Evitar restauração parcial e indisponibilidade prolongada. | sem dona |
| Alta | bin/deploy.sh:294-397,408-414 | Migração antecede HUP e prova de rotas; falha posterior apenas encerra, sem compensação, e o carimbo do novo deploy só é escrito no sucesso. Recuperar coerência entre banco e código. | sem dona |
| Alta | app/core/esteira_vigia.py:1331-1358 | Auto-revert confere a suite, mas ignora o rc de publicação da reversão e da eventual reversão da reversão. Confirmar que o código restaurado realmente entrou no ar. | sem dona |
| Alta potencial | app/core/integrador_lote.py:466-481,638,713-753 | Commit recusado não impede push/deploy do lote com código já copiado. A condição está registrada como dormente enquanto a esteira permanece pausada. Garantir correspondência código publicado–commit. | INTEGRADOR-COMMIT-RECUSADO-SEGUE-AO-DEPLOY — app/docs/BACKLOG.md:808 |
| Média | scripts/drill_restore.sh:22-79,82-92 | Ensaio sintético exige comparação manual de contagens e apaga a amostra no final. Obter veredito automático, prova datada e tempo de recuperação. | sem dona |
| Média | bin/deploy.sh:182-210 | Core e mensageria simultaneamente com migrations pendentes bloqueiam tanto o deploy normal quanto o restart. Destravar publicação coordenada. | DEPLOY-PORTAO-RESTOS-V6 — app/docs/BACKLOG.md:2615 |
| Média | bin/deploy.sh:290-293,317-321 | Restart manual testa presença de cron sem exclusão mútua, permitindo que um cron nasça imediatamente antes do restart. Preservar a execução do cron. | DEPLOY-EXCLUSAO-ENVELOPE — app/docs/BACKLOG.md:2616 |

**Proteções conferidas**

- Agendamento diário às 04:25, retenção de 14 dias, arquivo `.part` e validação de índice do dump. `app/config/crons.py:327`, `scripts/backup_tenant.sh:4-17`. O RPO nominal é de aproximadamente 24 horas quando todas as execuções sucedem. RPO real, armazenamento externo, cifragem do disco e RTO [nao verificado].
- Selos `app/core/tests/test_crons_na_documentacao.py:78`, `app/chamados/tests/test_cron_longo_sai_da_medida.py:151-165`, lei `app/docs/LEIS.md:779` conferem agenda, sem provar recuperabilidade integral.
- Deploy tem portões antes da migração, seal `bin/tests/test_deploy_portoes_antes_do_migrate.sh:90-119,213-215`, recarga graciosa `bin/tests/test_deploy_reload_gracioso.sh:116-159` e L-083/L-107/L-127 `app/docs/LEIS.md:112,135,159`.
- Volta automática por commit é guardada por `app/core/tests/test_auto_revert.py:22-54`. `bin/vigia_logins.sh:87` possui outra volta via revert e deploy sem migrate, protegida contra sobreposição por `bin/tests/test_vigia_logins_sem_sobreposicao.sh:71-79`. Nenhuma dessas voltas aplica migration reversa.
- O integrador verifica rc do deploy antes de marcar conclusão, `app/core/tests/test_selo_pronta_nao_e_residuo.py:211-237`. Seu selo exige push mesmo se nenhuma fatia subiu, `app/core/tests/test_integrador_lote.py:47-52`. A falha de commit permanece no código.
- Última prova encontrada com data explícita de sombra verde é `app/docs/RELATO.md:9438` (06/12, status OK). Em 07/12 houve restore de dump antigo com falha de coluna, `app/docs/RELATO.md:7292`. A prova de drill completo, restauração em máquina nova e tempo de recuperação [nao verificado].

**NÃO LIDO**

- Scripts específicos de dados `bin/restore_o263_comp10.py`, `bin/snapshot_o263_comp10.py`, `bin/restore_relavratura_10_2026.py`, `bin/snapshot_relavratura_10_2026.py`, `bin/ensaio_reversao_o263_sombra.sh` foram localizados e lidos por trechos de funções e comentários, sem análise integral. São voltas de dados de competências, distintas da recuperação de infraestrutura (respectivamente `:2-6`, `:2-7`, `:2-7`, `:2-13` e `:140-170`).
- `bin/volta_intermediaria.sh:2-13` foi localizado, com cabeçalho lido. É instrumento de certificação de obra, sem relação direta com rollback de deploy.
- Provas operacionais e logs de backup, restore e execução dos vigias [nao verificado], conforme restrição de acesso.

_8313 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
