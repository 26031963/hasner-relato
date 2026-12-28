# CODEX-ESTADO

> Ultima resposta processada: **28/12/2026 08:01** · publicado em **28/12/2026 08:03** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 28/12 08:01 · sessao e3c722e43d89 · HORA-ESCRITA-LE-O-MES · leitura · origem=Code

RESUMO: encerrar | cura 0 notas de 0 pessoas | piora 1 | onde: app/chamados/services/declaracao_texto.py:29

### 1. Números da sonda

| Medida | Total |
|---|---:|
| Notas lidas | 21.602 |
| Notas classificadas como formulário | 282 |
| Prefixo fora do formato | 0 |
| Notas que mudam | 282 |
| Pessoas afetadas | 132 |
| Chamados afetados | 255 |
| Notas de texto livre que mudam | 0 |
| Notas que passam a não oferecer | 0 |

Fonte: DADO RASPADO:3-4.

### 2. Regressão

**Existe outro contraexemplo**, aceito inclusive pelo `fullmatch` proposto.

```text
[Declaracao de horario] ENTRADA de 24/12: 07:00 - exemplo errado, minha hora foi doze horas e sete minutos
```

| Leitor | Hora |
|---|---|
| Atual | 12:07 |
| Redução | 07:00 |

O sufixo `\D*` aceita a correção escrita por extenso. O leitor atual captura `12:07` a partir da data. A redução devolve a hora expressamente corrigida pelo autor. (app/chamados/services/declaracao_texto.py:25-41)

A API aceita esse conteúdo e o leitor o consome. Havendo um único marco faltante às 10:00, ambas as horas são oferecíveis. (app/api/views.py:976-983, app/chamados/services/declaracao_texto.py:145-160,640-667)

O formulário verdadeiro escreve motivos fixos, enquanto a expressão proposta aceita qualquer sufixo sem dígitos. A procedência da nota não é persistida pelo campo `tipo`. (app/chamados/services/declaracao_texto.py:168-169,452-454, app/chamados/services/nota.py:75-108)

O **piora 1** do resumo corresponde a esse contraexemplo demonstrado por leitura. Sua ocorrência em produção é [nao verificado].

### 3. Teto gasto

A redução de escopo é expressamente permitida pelo item (5) e pela PARADA 3 (c). Entretanto, continua sujeita ao PRINCIPIO, que bloqueia regressões alcançáveis por porta de produção. (CLAUDE.md:166-171,228-234,277-281)

### 4. Decisão

**DECIDIDO PELA LEI — PRINCIPIO e ENTRADA-DE-OBRA (5): encerrar | contestavel.** (CLAUDE.md:166-171,277-281)

As 132 pessoas justificam o impacto da obra, mas a redução proposta ainda contém regressão bloqueante. A saída existente é a validação administrativa da resposta diretamente pela pergunta do formulário. (DADO RASPADO:4, app/templates/chamados/partials/modal_fio.html:224,324-327)

A nota de texto livre residual vai para a lista ao DP, com solicitação de resposta pelo formulário e o aviso existente. (CLAUDE.md:268-272, app/chamados/services/aviso_pendencia.py:12-19)

As duas saídas já gravadas, relatadas no anexo, seguem para decisão humana pela porta de retratação do Espelho. (app/ponto/urls.py:67, app/ponto/services/retratar_humano.py:159-191)

Minutos por competência, correção individual das 282 notas e situação das duas saídas quanto à exportação: [nao verificado].

## 28/12 07:59 · sessao 86c3445557bb · PILHA-DA-BATIDA-RECALCULO-INLINE · construtor · origem=Code

RESUMO: achado | produto 50 de 50, teste 120 de 120 | proximo: ajustar os dois dublês fora da lista e certificar RED-CERTO | onde: app/ponto/tests/test_e4b_c5_sem_banco.py:175

## Curas construídas

- **Entrega ordinária:** leitor único exclui pedidos do tipo `batida`, inclusive baixados. Os sete sítios de cobertura ordinária passam a usá-lo. `app/chamados/reconciliador.py:1586`
- **Chave:** autorização exclusiva do superusuário, comparação do valor mostrado sob trava da empresa e auditoria estrita da mudança. `app/colaboradores/services/estrutura.py:18`
- **Consumidor:** a gravação da tentativa de recuperação passa para dentro do isolamento por colaborador. A exceção chega ao tratador existente. `app/chamados/reconciliador.py:1756`

## Censo dos leitores de EventoCelula

| Sítio | Pergunta |
|---|---|
| `app/chamados/reconciliador.py:1586` | Entrega ordinária, pendente ou histórica? |
| `app/ponto/services/vigia_de_hora.py:107` | O dia encerrado já recebeu entrega ordinária? |
| `app/chamados/reconciliador.py:1529` | Há entrega ordinária para a pergunta órfã? |
| `app/chamados/reconciliador.py:1653` | Há entrega ordinária para o chamado absolvido? |
| `app/chamados/reconciliador.py:1675` | A célula do chamado precisa de semeadura? |
| `app/chamados/reconciliador.py:1688` | A célula da pergunta precisa de semeadura? |
| `app/ponto/services/lastro.py:522` | Há entrega ordinária que fechará a cobrança? |
| `app/chamados/management/commands/reconciliar_chamados.py:69` | Há entrega ordinária para premissa, pergunta ou rejunção? |
| `app/chamados/reconciliador.py:1580` | Quais eventos estão pendentes, de ambos os tipos? |
| `app/chamados/reconciliador.py:1600` | Quais eventos esgotaram as tentativas? |
| `app/chamados/reconciliador.py:1619` | Quais pedidos de conta precisam de alarme? |
| `app/chamados/reconciliador.py:1641` | Qual a idade do pendente mais antigo? |
| `app/chamados/reconciliador.py:1720` | Quais eventos o consumidor deve processar? |
| `app/chamados/reconciliador.py:1786` | Quais eventos recebem tentativa ou baixa? |
| `app/chamados/reconciliador.py:1800` | Quais eventos baixados expiraram? |
| `app/chamados/reconciliador.py:1812` | Quem é o dono do pedido financeiro? |
| `app/chamados/reconciliador.py:1816` | O pedido financeiro continua pendente sob trava? |
| `app/ponto/portas/celula.py:1755` | Todos os pedidos da batida receberam baixa? |
| `app/ponto/registro_batida.py:363` | A obrigação da batida possui pedido registrado? |
| `app/chamados/services/foto_e4b.py:281` | Qual a fotografia integral dos eventos? |
| `app/chamados/management/commands/consumir_eventos_celula.py:36` | Quantos eventos estão pendentes? |
| `app/chamados/management/commands/reconciliar_chamados.py:132` | Qual a saúde da fila completa? |

Os dois arquivos adicionais autorizados pelo censo foram `app/ponto/services/lastro.py:522` e `app/chamados/management/commands/reconciliar_chamados.py:69`.

## RED-CERTO

Mutantes propostos para certificação pelo Code. Execução [nao verificado].

| RED | Defeito literal a restaurar |
|---|---|
| F1 | `eventos_entrega_ordinaria(pendentes=False).filter(...)` → `EventoCelula.objects.filter(...)`, restaurando também o import. `app/ponto/tests/test_ponta_pequena_prazo_evento.py:233` |
| F2 | `exclude(pedido_recalculo__contains={'tipo': 'batida'})` → `exclude(pedido_recalculo__contains={'tipo': 'batida'}, processado_em__isnull=True)`. `app/ponto/tests/test_ponta_pequena_prazo_evento.py:236` |
| F3 | Restaurar `eventos_pendentes()` em cada um dos quatro sítios, individualmente. `app/chamados/reconciliador.py:1529`, `1653`, `1675`, `1688`. Testes em `app/chamados/tests/test_recalculo_nao_e_entrega.py:12` e `:29`. |
| F4 | Substituir a exclusão por tipo por `filter(pedido_recalculo__isnull=True)`. O teste cobre regeneração com e sem `tipo` explícito. `app/chamados/tests/test_recalculo_nao_e_entrega.py:23` |
| F5 | `if nova is None or not (...)` → `if nova is None`. `app/colaboradores/tests/test_empresa_recalculo_fila.py:51` |
| F6 | `if not desatualizada and atual != nova:` → `if atual != nova:`. `app/colaboradores/tests/test_empresa_recalculo_fila.py:37` |
| F7 | Remover a chamada `evento('alterar_batida_recalculo_na_fila', ...)`. `app/colaboradores/tests/test_empresa_recalculo_fila.py:34` |
| F8 | Restaurar `evento('tentativa_recalculo_batida', ...)` no bloco de baixa posterior ao `except` existente. `app/ponto/tests/test_batida_recalculo_fila.py:189` |
| F9 | Selo existente exige exatamente uma leitura da chave e igualdade das demais consultas, respostas e callbacks. Mutante: substituir a condição de leitura por `if False:`. `app/ponto/tests/test_selo_chokepoint_escrita.py:589` e `:630` |

## Testes atuais e achado [nao verificado]

- O teste de cadastro existente passou a enviar `fila_mostrada` nas alterações intencionais e ganhou os subtestes F6 e F7. `app/colaboradores/tests/test_empresa_recalculo_fila.py:29`
- **Pendência:** dois dublês do lastro ainda fornecem `eventos_pendentes`. Precisam fornecer `eventos_entrega_ordinaria`. Esses arquivos ficaram fora da lista autorizada. `app/ponto/tests/test_e4b_c5_sem_banco.py:175` e `app/ponto/tests/test_o231_lastro_mede_uma_vez.py:46`

Conferência estática concluída, com AST válido e `git diff --check` limpo. Diff entregue na cópia, sem commit. [nao verificado]

RED executado, mutantes mortos, suíte, igualdade histórica das consultas e comportamento em produção [nao verificado]. [nao verificado]

LEI-AKITA: origem=app/chamados/reconciliador.py:1586, testemunha=tipo do pedido gravado, RED=F1 a F9, quem-mais-le=vigia de hora, semeadura, vigias e consumidor, juizes novos=0, padrao=Transactional Outbox.

## 28/12 07:58 · sessao d8464e99463a · HORA-ESCRITA-LE-O-MES · leitura · origem=Code

RESUMO: encerrar | cura 0 notas de 0 pessoas | fica 283 | onde: app/chamados/services/declaracao_texto.py:648

### 1. LEI

A redução é permitida com o teto gasto. A lei diz expressamente: “Estourado o teto, decide so entre reduzir ao que cabe no teto ou encerrar pela saida do item (3), sujeitos ao PRINCIPIO e a PARADA 2.” (CLAUDE.md:280-281)

Entretanto, a redução pelo prefixo ainda admite regressão em texto livre, conforme o contraexemplo do item 4. O PRINCIPIO determina que regressão criada pela volta bloqueia o pouso. Cabe **encerrar pela saída existente**. (CLAUDE.md:166-171,270-272) [nao verificado]

### 2. IMPACTO

| Medida | Notas | Pessoas |
|---|---:|---:|
| Erro medido | 283 | 133 |
| Alvo potencial da redução | 282 | 132 a 133 |
| Texto livre residual | 1 | 1 |

Fonte: x_5_producao_com_a_volta.md:5-9. A sobreposição das pessoas entre as duas classes e a conformidade literal das 282 notas estão [nao verificado].

A nota livre declara 15:00 e é lida como 08:15. Cabe em lista ao DP, com solicitação de resposta pelo formulário de horário e aviso simples já existente. (x_5_producao_com_a_volta.md:14-18; app/chamados/services/aviso_pendencia.py:12-19)

As duas saídas indevidas já gravadas cabem na porta de retratação do Espelho, mediante decisão humana. (x_4_producao.md:12-27; app/ponto/urls.py:67; app/ponto/services/retratar_humano.py:159-191)

### 3. PRODUTOR

O único escritor localizado desse prefixo é `declarar_hora_colab`. (app/chamados/services/declaracao_texto.py:460-462)

O formato literal é:

```text
[Declaracao de horario] ENTRADA de DD/MM: HH:MM - motivo
[Declaracao de horario] SAIDA de DD/MM: HH:MM - motivo
```

- Sem acentos, com caixa e espaços fixos.
- Dia e mês com zero à esquerda, sem ano.
- Hora no formato `HH:MM`.
- Motivo entre `Esqueci de bater`, `O app nao funcionou`, `Outro motivo` e `sem motivo informado`.

(app/chamados/services/declaracao_texto.py:168-169,326-333,460-462)

O escritor canônico da resposta também produz notas com os prefixos `[Resposta automatica - disputa]` e `[Resposta corrigida - disputa]`, fora do alcance da expressão proposta. (app/chamados/services/disputa_emissao.py:1774-1785)

Formatos históricos e outros produtores em versões anteriores estão [nao verificado].

### 4. REGRESSÃO

**Existe contraexemplo alcançável pela API de produção.**

Considere um colaborador escrevendo livremente:

```text
[Declaracao de horario] ENTRADA de 24/12: 07:00 - exemplo errado;
minha hora foi 12:07
```

| Leitor | Resultado |
|---|---|
| No ar | `12:07` |
| Redução pelo prefixo | `None` |

O leitor anterior captura `12:07` duas vezes e elimina a duplicidade. Retirada a data, passa a encontrar dois horários distintos, `07:00` e `12:07`, e recusa a proposta. (x_1_cura_hoje.patch; app/chamados/services/declaracao_texto.py:25,41-48)

A API aceita esse conteúdo livre e o grava como nota do colaborador. O leitor consome essas notas indistintamente. (app/api/views.py:976-983; app/chamados/services/declaracao_texto.py:648)

O `tipo='declaracao_horario'` informado pelo produtor não é persistido como campo da nota. Portanto, o prefixo literal não comprova sua procedência. (app/chamados/services/nota.py:75-108; app/chamados/models.py:1887-1914)

A ocorrência desse contraexemplo na base está [nao verificado].

### 5. MENOS E MAIS

**Existe uma saída menor, já disponível.** O formulário grava a hora em `PerguntaDisputa.resposta_colab` antes de anexar a nota. A tela do admin exibe essa resposta e oferece validação direta pelo identificador da pergunta. (app/chamados/services/declaracao_texto.py:456-462; app/chamados/services/disputa_emissao.py:1701-1703; app/templates/chamados/partials/modal_fio.html:224,324-327)

Usar essa porta e encaminhar as divergências medidas ao DP cabe no encerramento do item (3). (CLAUDE.md:270-272)

Automatizar a associação inequívoca entre nota, pergunta e resposta histórica exigiria ampliar o desenho, pois a nota carece desse vínculo. Não cabe no teto gasto. (app/chamados/models.py:1887-1914; CLAUDE.md:280-281)

Dias afetados, impacto financeiro total por competência e identidade Git da cópia estão [nao verificado].

## 28/12 07:56 · sessao 752e23dab0f2 · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: verde | conflitos resolvidos 9 de 9 | proximo: Code confere RED-CERTO e consultas | onde: app/chamados/views_resolver.py:336

1. **Lista viva.** Página, gaveta e pílulas usam a leitura da main. Os cobráveis são calculados antes da paginação. `app/chamados/views_resolver.py:345`, `app/chamados/views_resolver.py:429`, `app/chamados/services/resolver.py:174`.
2. **Avisos retirados.** Serviço de publicação idêntico ao da main. Escritores liberados dessa dependência e modelo preservado. `app/chamados/services/lista_resolver_lavrada.py:217`, `app/chamados/models.py:4120`, `app/chamados/models.py:5704`, `app/chamados/views_cobrar.py:127`, `app/chamados/services/fio.py:1285`.
3. **Link da Central.** Retirado o repasse acrescentado pela F5. Preservado o retorno existente da main. `app/templates/chamados/resolver.html:26`, `app/chamados/views_resolver.py:380`.
4. **F5 preservada.** Validação, cobrança assinada, conversa, telefone e atos de Mais permanecem. A origem Resolver exige a confirmação inclusive quando os campos da oferta foram omitidos. `app/chamados/views_resolver.py:284`, `app/chamados/views_resolver.py:316`, `app/chamados/views_resolver.py:484`, `app/chamados/services/resolver_caso.py:313`, `app/chamados/views.py:1445`.
5. **Testes preservados.** As 207 declarações de teste dos oito arquivos ajustados permanecem, com seis renomeações decorrentes da retirada da tabela. [nao verificado]
6. **Consultas.** Preservados os tetos de 75 consultas da main e as provas de custo constante. Nenhum teto numérico foi alterado. Contagem efetiva com a F5 [não verificado]. `app/chamados/tests/test_resolver.py:613`, `app/chamados/tests/test_resolver.py:649`, `app/chamados/tests/test_resolver_decide.py:376`.

### Linhas retiradas dos testes [nao verificado]

Referências abaixo na BASE `955e877b7335890b720aae206d682249a3815ffb`.

| Arquivo | Linhas retiradas ou substituídas |
|---|---|
| `app/chamados/tests/test_e4b_c6_memoria.py` | 164–165 |
| `app/chamados/tests/test_resolver_decide.py` | 183–186 |
| `app/chamados/tests/test_resolver_cobrar_massa.py` | 9, 18–19, 54–56, 59, 91, 121, 134, 174, 189, 341, 532, 534, 537, 539, 545, 547, 551–580 |
| `app/chamados/tests/test_resolver_conversa.py` | 13, 45–47, 72, 96, 105, 114, 137, 188, 215, 226, 228, 230, 234, 242 |
| `app/chamados/tests/test_resolver_mais_fio.py` | 11, 85, 134, 264, 343 |
| `app/chamados/tests/test_resolver_mais_portas.py` | 12, 67, 79, 148, 254, 344, 357–358, 363 |
| `app/chamados/tests/test_resolver_validacao_lote.py` | 11, 15–16, 118, 120–124, 161–162, 278, 280–292 |
| `app/tenants/test_isolamento.py` | 85 |

### Volta dos botões

- **Marcar, validar várias e Cobrar todos:** endereço atual da própria lista, conservando o recorte. `app/templates/chamados/partials/_js_resolver.html:149`, `app/templates/chamados/partials/_js_resolver.html:722`.
- **Validar todas e Ver a conversa:** releitura do mesmo caso na gaveta. `app/templates/chamados/partials/_resolver_pessoa.html:117`, `app/templates/chamados/partials/_resolver_pessoa.html:144`.
- **Perguntar, regularizar disputa e aplicar hora, reabrir pela TI:** porta `resolver_decidir` e releitura da gaveta. `app/chamados/views_resolver.py:494`, `app/chamados/views_resolver.py:575`.
- **Reenviar, conferir e encerrar:** portas compartilhadas, com `X-Resolver: 1` e retorno padrão `chamados:resolver`. `app/templates/chamados/partials/_js_resolver.html:537`, `app/chamados/views.py:1437`, `app/chamados/views.py:1544`, `app/chamados/services/acoes_disputa.py:308`.
- **Regularizar batidas:** painel de regularização existente, cujo botão de volta leva ao atendimento. `app/chamados/services/resolver_caso.py:360`, `app/templates/chamados/regularizacao_painel.html:45`.
- **Telefone:** link `tel:`. `app/templates/chamados/partials/_resolver_pessoa.html:21`.

### RED-CERTO para o Code

Mutantes propostos, com execução [não verificado].

| Teste | Mutante a eliminar | [nao verificado]
|---|---|
| `test_ancora_mudou_durante_leitura_viva` | Retirar a conferência da âncora em `app/chamados/views_resolver.py:261`. A resposta reapontada indevidamente recebe marcação. Teste em `app/chamados/tests/test_resolver_validacao_lote.py:117`. |
| `test_envio_e_resolver_dia_no_navegador` | Retirar `X-Resolver` do POST. Teste em `app/chamados/tests/test_resolver_decide.py:1381`. |
| P6 | Retirar `resolver` da condição que exige a confirmação. O POST sem oferta passa indevidamente. Teste em `app/chamados/tests/test_resolver_mais_portas.py:152`. |
| C11 e C12 | Suprimir a deduplicação diária ou reservar durante a prévia. Testes em `app/chamados/tests/test_resolver_cobrar_massa.py:522` e `app/chamados/tests/test_resolver_cobrar_massa.py:534`. |
| R9 | Gravar a nota fora da transação protegida pela trilha. Teste em `app/chamados/tests/test_resolver_conversa.py:216`. |
| M26 e V14 | Suprimir o encerramento efetivo ou contornar a porta de validação. Testes em `app/chamados/tests/test_resolver_mais_portas.py:343` e `app/chamados/tests/test_resolver_validacao_lote.py:283`. |

### Conferência da entrega

- Todos os marcadores resolvidos. A BASE continha 12 blocos físicos para os nove conflitos contabilizados no brief.
- AST e referências globais conferidos em 35 arquivos Python. Tags dos três templates da Resolver balanceadas.
- `git diff --check` sem achados. HEAD permanece na BASE. Apenas arquivos autorizados foram modificados.
- Suíte, execução dos mutantes, navegador e contagens efetivas de SQL **[não verificado]**. Certificação pendente do Code e do opus verificador. [nao verificado]

Diff entregue na cópia, sem commit. [nao verificado]

## 28/12 07:55 · sessao 5de630bcbf4d · HORA-ESCRITA-LE-O-MES · verificador · origem=Code

RESUMO: achado | bloqueia 2 | saldo 1 | onde: app/chamados/services/declaracao_texto.py:27

### 1. Bloqueio 1 — data que vira hora

Fechou para datas convencionais na ordem dia/mês/ano, mas ainda há contraexemplos. Resultados por leitura estática de `app/chamados/services/declaracao_texto.py:25-48`.

| Texto literal | Resultado |
|---|---|
| `14/12:07:00` | 07:00 |
| `14.12:07:00` | 07:00 |
| `14-12:07:00` | 07:00 |
| `14/12/23:07:00` | 07:00 |
| `Data:14/12:07:00` | **12:07** |
| `2026-12-14:07:00` | **14:07** |
| `dia 14 :08:00` | **14:08** |

**Bloqueio mantido.** A proteção `(?<!:)` impede a retirada da data imediatamente após um rótulo terminado em dois-pontos. A expressão também deixa escapar a data ISO e a variante de `dia` com espaço antes dos dois-pontos. (`app/chamados/services/declaracao_texto.py:27-30`)

### 2. Bloqueio 2 — hora com segundos

**Fechado nos casos decididos.**

| Texto literal | Resultado |
|---|---|
| `cheguei 07:00:15` | 07:00 |
| `cheguei 07: 00:15` | `None` |
| `posto 12: 07:00` | `None` |
| `dia 14:08:00` | `None` |

Resultados por leitura estática de `app/chamados/services/declaracao_texto.py:25-48`.

### 3. O que a volta criou

| Texto literal | Resultado |
|---|---|
| `08:00-12:00` | `None` |
| `7/8h` | 08:00 |
| `dia 14: 8h` | 08:00 |
| `bom dia 07:00` | 07:00 |
| `meio dia 12:05` | 12:05 |
| `entrei 7:05-10 min depois` | 07:05 |
| `entrei 7: 05-10 min depois` | **07:00** |
| `entrei 7h 05-10 min depois` | **07:00** |

**Novo bloqueio.** Nos dois últimos exemplos, a retirada da suposta data `05-10` apaga os minutos verdadeiros. O leitor anterior devolvia 07:05. A volta fabrica 07:00. (`app/chamados/services/declaracao_texto.py:25-48`, anexo `x_2_volta.patch`)

A porta aceita esses textos livremente, grava a nota como sendo do colaborador e o leitor pode oferecer a hora incorreta quando houver marco faltante compatível. Isso satisfaz o critério de bloqueio do PRINCIPIO. (`app/api/views.py:976-983`, `app/chamados/services/declaracao_texto.py:648-675`, `CLAUDE.md:166-171`)

### 4. Os testes [nao verificado]

Por inspeção estática, há testes que caem com a retirada: [nao verificado]

- Da limpeza da data e da guarda de ambiguidade.
- De `(?<!:)`, da fronteira numérica `\b` e da proteção contra `h`.
- Do ano opcional e dos tratamentos de `bom dia` na dúvida e `meio dia` na data.

(`app/chamados/tests/test_declaracao_texto.py:39-50`)

**Saldo 1 — cobertura incompleta.** Há alterações que sobrevivem à matriz existente, entre elas:

- Retirar o ponto dos separadores de data.
- Retirar `(?<!bom )` de `_RE_DATA`.
- Retirar `(?<!meio )` de `_RE_DUVIDA`.
- Retirar a tolerância a espaços antes dos dois-pontos.
- Retirar `re.I` das expressões novas.

(`app/chamados/services/declaracao_texto.py:27-30`, `app/chamados/tests/test_declaracao_texto.py:39-50`)

### 5. Menos e mais

Nenhum código órfão identificado. A retirada da data e a guarda de ambiguidade têm funções necessárias e consumidores diretos. (`app/chamados/services/declaracao_texto.py:27-40`)

A identidade Git da cópia, a execução individual dos mutantes e a ocorrência dos novos contraexemplos em produção permanecem [nao verificado].

## 28/12 07:48 · sessao 95c650d0ec7f · HORA-ESCRITA-LE-O-MES · leitura · origem=Code

RESUMO: cura favorável pelos casos exibidos | notas que mudam 283 | para pior 0 observadas | sem oferta 0 (DADO RASPADO:3–5)

**1. Contagem da sonda**

- Notas lidas: 21.602.
- Notas alteradas: 283, de 133 pessoas.
- Formulário: 282.
- Texto livre: 1.
- Sem oferta: 0.

Fonte: DADO RASPADO:5.

**2. Regressões**

- **Formulário:** nenhuma regressão relatada. A correção individual das 282 notas está [nao verificado].
- **Texto livre:** nenhuma piora. O único caso mudou de `08:15` para `15:00`, corrigindo a captura indevida do mês pela expressão regular. (`app/chamados/services/declaracao_texto.py:25`, DADO RASPADO:3–4).

Forma do texto:

```text
x x x dia 03/08 :
15:00x
```

## 28/12 07:44 · sessao f2167e4dd1ec · PILHA-DA-BATIDA-RECALCULO-INLINE · construtor · origem=Code

RESUMO: achado | produto 10 de 12, teste 61 de 70 | proximo: Code confere RED, mutantes e suite, seguido do opus final | onde: app/relatorios/views.py:1756

1. **Impressões:** atualizadas as três, preservando os motivos e os 107 PENDENTES. Conferência estática concluída. `app/core/juizes.py:819,861,863`.
2. **Relógio:** removidas as duas entradas. As provas novas têm `freeze_time`, conforme reconhecido pelo selo. **Achado:** ainda existem leituras antigas sem congelamento nesses arquivos. `app/folha/tests/test_porta_folha.py:43,106` e `app/ponto/tests/test_selo_chokepoint_escrita.py:345,378,586`.
3. **Censo:** executado pela função real, sem Django. Universo de 827 arquivos, 9 pareadores e 45 derivações de dia. `CLASSIFICAR` atualizado com 14 funções adicionais, todas no critério amplo. Igualdade com o censo confirmada. `app/core/medida_turno_do_par.py:447` e `app/core/tests/test_medida_turno_do_par.py:140,311`.
4. **Performance:** calendário 55 → 58, declarado. Uma consulta ao juiz por abertura, com três consultas fixas sem pendências. Havendo obrigações, existem leituras adicionais condicionais. Fechamento mantém 24, detalhe 29 e painel operacional 18. Dashboard do supervisor consulta o juiz em lote e não possui teto próprio nesse selo. Contagens efetivas das rotas [nao verificado]. `app/colaboradores/services/calendario.py:425`, `app/ponto/services/conta_pendente.py:33-42`, `app/core/tests/test_selo_performance.py:158,171,260-263,275` e `app/core/views.py:437`.
5. **Retrato:** marca deslocada para depois da fileira da competência. Fonte idêntica na ausência de pendência, conferida estaticamente. Altura renderizada [nao verificado]. `app/templates/folha/_retrato_barra.html:96`.
6. **C11:** imitação do leitor financeiro devolve mapa vazio. `app/chamados/tests/test_e3_r3_c11_sem_banco.py:109`.
7. **C17:** imitação ajustada e acrescentada asserção de identidade do instante recebido pelo leitor das contas. `app/chamados/tests/test_e3_r3_c17_sem_banco.py:205,228`.
8. **Folha:** corrigidas as duas imitações, preservadas as asserções. `app/folha/tests/test_os6_fio_unico_sem_banco.py:382` e `app/folha/tests/test_rescisao_periodo.py:45,64`.

**Item adicional — ranking:** a consulta única agora cobre todas as linhas antes de `_pilulas`. O teste exige 25% com duas pessoas no seletor, inclusive quando o filtro esconde ambas. `app/relatorios/views.py:1756-1766` e `app/relatorios/tests/test_pilulas_conta_pendente.py:13-34`.

**RED esperado e mutante:** mover a marcação para depois de `_pilulas` restaura o percentual incorreto de 71,4%. No C17, substituir `agora` por outro instante deve reprovar a asserção de identidade. Execução dos REDs, mutantes e suite [nao verificado]. [nao verificado]

Diff entregue na cópia, sem commit. Caso de origem em produção [nao verificado]. [nao verificado]

LEI-AKITA: origem=app/ponto/services/conta_pendente.py:8, testemunha=conta_pendente, RED=oito quedas e test_pilulas_conta_pendente.py:13, quem-mais-le=calendário, furos e retrato, juizes novos=0, padrao=Single Source of Truth.

## 28/12 07:44 · sessao 966ac020a6ad · HORA-ESCRITA-LE-O-MES · verificador · origem=Code

RESUMO: achado | bloqueia 2 | saldo 2 | onde: app/chamados/services/declaracao_texto.py:27

### 1. A CLASSE

A nota do formulário está curada para todos os meses e horários válidos. O escritor usa `dd/mm`, ENTRADA ou SAIDA, hora `HH:MM` e quatro possibilidades de motivo, incluindo motivo omitido. Nenhuma acrescenta outra hora. 
(`app/chamados/services/declaracao_texto.py:162-163,319-325,453-456`)

Resultados por leitura estática das duas expressões, conforme o diff fornecido e `app/chamados/services/declaracao_texto.py:25-41`.

| Texto literal | Antes | Depois |
|---|---|---|
| `ENTRADA de 24/12: 07:00 - Esqueci de bater` | 12:07 | 07:00 |
| `SAIDA de 05/01: 17:30 - O app nao funcionou` | 01:17 | 17:30 |
| `SAIDA de 05/01/2027 : 17:30` | 17:30 | 17:30 |
| `dia 12: 8:03` | `None` | 08:03 |
| `Entrada/07:00` | 07:00 | 07:00 |
| `ENTRADA de 24/12:07:00` | 12:07 | 12:07 |
| `dia 14:08:00` | 14:08 | 14:08 |
| `05/01/23:17:30` | 23:17 | 23:17 |
| `cheguei 07:00:15` | 07:00 | 07:00 |
| `cheguei 07: 00:15` | 07:00 | **00:15** |
| `cheguei 07: 30:15` | 07:30 | **`None`** |
| `7h 30` | 07:30 | 07:30 |
| `08:00/17:00` | `None` | `None` |

**Bloqueio 1.** Sem espaço após os dois-pontos, mês, dia e ano abreviado continuam podendo virar hora. (`app/chamados/services/declaracao_texto.py:27-41`)

**Bloqueio 2.** A cura cria regressão na leitura de horários com segundos e espaço após os dois-pontos. Pode fabricar outro horário válido ou perder a declaração. (`app/chamados/services/declaracao_texto.py:27-41`)

Existe produtor para ambas as classes. A API aceita conteúdo livre em chamado do próprio colaborador, inclusive de batida ausente, e o leitor consome todos os followups desse autor. Os contraexemplos são alcançáveis pela porta de produção. A ocorrência desses textos específicos na base permanece [nao verificado]. (`app/api/urls.py:73`, `app/api/views.py:976-983`, `app/chamados/services/janela_colab.py:49-53`, `app/chamados/services/declaracao_texto.py:636-665`)

### 2. QUEM MAIS LÊ

- `extrair_hora` tem um consumidor de produto localizado, `propostas_do_chamado`. (`app/chamados/services/declaracao_texto.py:642`)
- O fio monta as propostas e Central e fio convergem no mesmo aplicador. (`app/chamados/services/fio.py:668-676,952-954`, `app/chamados/views.py:503-505`, `app/chamados/services/acoes_disputa.py:13-16`)
- Os relógios montam diretamente `HH:MM`. O questionário também possui expressão própria para o cálculo de plausibilidade. (`app/templates/chamados/meu_atendimento.html:257-265`, `app/templates/chamados/partials/_script_formulario_pergunta.html:78-88,118-128`)
- Há outros leitores independentes, principalmente `_hora_legivel`, na classificação do lote, e a guarda de horários do copiloto. (`app/chamados/services/validacao.py:1361-1363,1390-1392`, `mensageria/nucleo/copiloto.py:583-585`)

**Oferta antiga na tela:** o clique envia apenas o identificador do followup. O servidor recalcula a proposta com a expressão nova. Se a pergunta estiver muda, grava a hora recém-extraída. Se já estiver respondida, valida a resposta vigente. Se a proposta desapareceu, recusa. (`app/templates/chamados/partials/modal_fio.html:140-146`, `app/chamados/services/declaracao_texto.py:682-696,735-751`)

**Saldo 1.** O contrato herdado permite trocar hora ou marco entre a oferta exibida e o clique, sem reconfirmação da oferta. O dado fornecido registra quatro ofertas antigas acionáveis. A consequência concreta após o pouso permanece [nao verificado]. (`app/templates/chamados/partials/modal_fio.html:140-146`, `app/chamados/services/declaracao_texto.py:682-696`, `x_2_laudo_producao.md:20`)

### 3. IDEMPOTÊNCIA E TRAVAS

Para o **mesmo fato**, há proteção em quatro degraus.

- Marco preenchido sai da lista de faltantes. (`app/chamados/services/declaracao_texto.py:131-134`)
- O aplicador trava o conjunto e reconfere a proposta. (`app/chamados/services/declaracao_texto.py:687-696`)
- A identidade do fato recupera a pergunta canônica e recusa se já validada. (`app/chamados/services/declaracao_texto.py:234-259,706-734`, `app/chamados/models.py:3571-3590`)
- A validação reconfere resposta e carimbo sob sua própria trava. (`app/chamados/services/validacao.py:761-790`)

A proteção tem a identidade do marco como limite. O leitor pode associar uma nota a outro marco faltante, pois decide pela proximidade da hora. A situação concreta das perguntas e batidas do laudo permanece [nao verificado]. (`app/chamados/services/declaracao_texto.py:153-160,657-665`)

### 4. A FOLHA

**Não há correção automática.** A alteração afeta a leitura das propostas. O plantio continua dependendo da validação e das guardas de competência. (`app/chamados/services/declaracao_texto.py:27,625-669,749-751`, `app/chamados/services/materializacao.py:1729-1762`)

As duas batidas erradas do laudo continuam exigindo tratamento pelo DP. A situação das respectivas competências permanece [nao verificado]. (`x_2_laudo_producao.md:19-27`)

### 5. OS TESTES [nao verificado]

**Caem no código anterior.** A expressão antiga devolve `07:08` para a nota de `08/07: 08:03`. O teste exige `08:03` antes de aplicar a proposta. (`app/chamados/tests/test_declaracao_texto.py:123-134`, diff fornecido)

O teste percorre o escritor real da declaração, o leitor de propostas, o aplicador e a consulta à batida gravada. A asserção intermediária é essencial, pois o aplicador pode reaproveitar a resposta correta já gravada pelo formulário. (`app/chamados/tests/test_declaracao_texto.py:123-134`, `app/chamados/services/declaracao_texto.py:735-751`)

**Saldo 2.** A data do fato é fixa, mas a lavra reutiliza `processar_cartorio`, que consulta o relógio corrente. O teste ainda tem dependência temporal herdada. (`app/chamados/tests/test_declaracao_texto.py:16,46-52`, `app/ponto/management/commands/processar_cartorio.py:40-69`)

### 6. MENOS E MAIS

O diff fornecido é pequeno. O comentário explica o defeito, e os controles de formato têm utilidade. Não identifiquei código órfão introduzido. Faltaram os casos dos dois bloqueios na matriz de testes. (`app/chamados/services/declaracao_texto.py:25-27`, `app/chamados/tests/test_declaracao_texto.py:39-44`)

**Veredito:** os dois bloqueios pertencem ao próprio leitor curado, com produtor identificado na API, conforme o critério do PRINCIPIO. (`CLAUDE.md:166-171`)

Conferência por leitura estática. A identidade Git da cópia e a execução dos testes permanecem [nao verificado]. [nao verificado]

## 28/12 07:42 · sessao 4ba090938b50 · FOLHA-GESTAO-ETAPA-3 · construtor · origem=Code

RESUMO: achado | produto 59 de 80, teste 200 de 200 | proximo: Code conferir REDs, mutantes e selo de navegador | onde: app/folha/tests/test_smoke_gestao_atos.py:228

1. **B1.** Oferta de Aprovar e Reabrir corrigida, inclusive em competência guardada. `app/folha/services/gestao_fechamento.py:134`
2. **B2.** Aprovação consulta `fechamento_lido`, com aviso sem número e supressão do botão quando falta leitura. `app/folha/services/gestao_fechamento.py:139`
3. **B3.** A seta transmite `vista` e recebe `HX-Redirect` quando a situação diverge. `app/folha/views_gestao.py:208`
4. **B4.** Contador e filtro † Rescisão usam o juiz existente. `app/folha/services/gestao_fechamento.py:96`
5. **B5.** PDF e Raio-X da fotografia ocultados nas colunas. `app/templates/folha/_gestao_barra.html:7`
6. **R08, A49–A50, A74, A83–A85, A87–A88, A91.** Retorno, explicações, empresa e destaques recuperados. `app/folha/views_gestao.py:293`, `app/templates/folha/_gestao_pessoa.html:7`, `app/templates/folha/_gestao_colunas.html:28`
7. **Limpeza.** Leitura individual restrita por PK e condição redundante de HE retirada. `app/folha/services/gestao_fechamento.py:64`, `app/folha/views_gestao.py:64`

### REDs e mutantes para certificação

| RED | Selo | Cura → defeito a plantar |
|---|---|---|
| V1 | `test_gestao_volta1.py:31` | Restaurar `and not detalhe['guardada']` na oferta. |
| V2 | `test_gestao_volta1.py:38` | Restaurar `and get_colaboradores_visiveis(user).filter(pk=cid).exists()`. |
| V3 | `test_gestao_atos.py:196`, `:319` | Remover `not detalhe['trancada'] and`. |
| V4 | `test_gestao_volta1.py:47` | Trocar `r.turno_impede` por `r.turnos` nas duas condições do botão. |
| V5 | `test_gestao_volta1.py:62` | Trocar `lido = fechamento_lido(colab, mes, ano)` por `lido = fechamento_lido(colab, mes, ano) or mensal`. Segundo mutante, antecipar a leitura para antes da guarda da oferta. |
| V6 | `test_gestao_volta1.py:78` | Remover `or (vista is not None and vista != ','.join(sorted(r['situacoes'])))`. |
| V7 | `test_gestao_volta1.py:100` | Trocar `rescisao=r['rescisao']` por `rescisao=any(l['colab'] == c.pk and l.get('motivo') == 'rescisao_modulo_proprio' for l in rec['linhas'])`. |
| V8 | `test_gestao_volta1.py:111` | Retirar `{% if not colunas %}` e seu fechamento da barra. |
| V9 | `test_gestao_volta1.py:123` | Retirar `contexto_volta=urlencode({'destino': aqui})`, os títulos restaurados, a empresa ou os destaques. Para o banco, trocar `saldo_banco_horas < 0` por `saldo_banco_horas`. |
| V10 | `test_gestao_volta1.py:143` | Retirar `if cid is not None: qs = qs.filter(pk=cid)`. A comparação dos cinco vínculos está em `app/escala/tests/test_carregadores_contrato.py:164`. |

V3 e a equivalência dos cinco vínculos são selos de conservação. Resultado dos REDs e dos mutantes [nao verificado].

### Testes existentes alterados [nao verificado]

- `app/folha/tests/test_gestao_atos.py:215` — `assertNotContains` passou a `assertContains` por decisão expressa sobre competência guardada.
- `app/folha/tests/test_gestao_atos.py:343` — a matriz passou a receber o verbo esperado. Nas linhas 347–350, exige a oferta correspondente e a presença do formulário, inclusive na guarda.
- `app/folha/tests/test_gestao_atos.py:35` — preparação compartilhada das cenas sintéticas. Nas linhas 91 e 96, o teste exige as duas leituras online e conserva a conferência do número gravado com o novo destaque.
- `app/folha/tests/test_gestao_atalhos.py:61` — acrescentado o contexto de retorno às expectativas exatas dos endereços.
- `app/folha/tests/test_gestao_folha.py:1021` — o selo SQL isola a leitura online e exige sua chamada individual. Na linha 1091, o custo esperado cai de 11 para 10 consultas pela retirada do recorte cadastral.
- `app/escala/tests/test_carregadores_contrato.py:164` — acrescentada a equivalência entre carga leve e completa.

### Pendências

- **Selo de navegador:** as expectativas antigas `assert_called_once_with` e `assert_not_called` precisam contemplar as novas leituras dos GETs de aprovação. O arquivo está fora da lista autorizada. `app/folha/tests/test_smoke_gestao_atos.py:228`
- **Limite do V10:** o teste cresce o universo de fechamento de 1 para 300 com fotografia fixa. A carga compartilhada do cadastro da fotografia permanece integral. A estabilidade das linhas SQL quando a própria fotografia cresce está [nao verificado]. `app/folha/views_retrato.py:209`
- Suíte, RED-CERTO, mutantes, navegador, tempos e dados de produção [nao verificado]. [nao verificado]

Diff entregue na cópia, sem commit. Sintaxe Python conferida por AST e `git diff --check` sem apontamentos. [nao verificado]

## 28/12 07:38 · sessao c4d856ed8e02 · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: verde | produto 61 de 70, teste 138 de 140 | proximo: Code conferir RED-CERTO e mutantes | onde: app/chamados/services/validacao.py:1275

### Quatro curas

- **Lote:** leitura das validações dentro da transação, incluindo a irmã do intervalo. Contagem parcial incorporada após o commit, preservando o contrato do retorno completo da Central. `app/chamados/services/validacao.py:1382-1428`.
- **Conversa:** envelope vinculado à conta e ao schema. Chamado terminal recusado sob a trava existente, antes do carimbo. `app/chamados/views_resolver.py:523,544-552`.
- **Telefone:** exposição condicionada a `ver_cadastro`. `app/chamados/views_resolver.py:521`.
- **Conferir data:** identidade da oferta e pertinência ao atendimento verificadas sob a trava existente. Preservada a entrada legada. `app/chamados/services/resolver_caso.py:343-345`, `app/chamados/services/validacao.py:1180-1187`.

### RED-CERTO

| RED | Regra e mutante a plantar | Testemunha |
|---|---|---|
| P1 | `if irma_validada:` → `if confirmados is not None and irma_validada:` | As duas metades gravadas devem aparecer na contagem parcial. `app/chamados/tests/test_resolver_validacao_lote.py:409` |
| P2 | Mover `perg.refresh_from_db()` e `validada = DecisaoPergunta.composta(perg).validada_em` para depois do `with`. | A primeira validação permanece contada diante da falha posterior. `app/chamados/tests/test_resolver_validacao_lote.py:248,254` |
| P3 | Restaurar assinatura e comparação com apenas colaborador, chamado e chave. | Recusa entre contas e schemas. `app/chamados/tests/test_resolver_conversa.py:98`, `app/tenants/test_isolamento.py:67` |
| P4 | Retirar `acoes_chamado.reler_chamado_vivo(chamado)` e seu tratamento de recusa. | Chamado encerrado exige nova abertura da gaveta. `app/chamados/tests/test_resolver_conversa.py:107` |
| P5 | Restaurar `'telefone': colab.telefone`. | Telefone visível somente com a permissão. `app/chamados/tests/test_resolver_conversa.py:145` |
| P6 | Retirar `or not any(q.pk == p.pk for q, _, _ in perguntas_para_conferir_data(chamado))`. | Inclui transferência da mesma pergunta para outro atendimento, preservando os dias. `app/chamados/tests/test_resolver_mais_portas.py:150` |
| P7 | Retirar `ev, turno` dos dois cálculos de `_confirmacao_mais`. | Mudança do dia do turno impede conferência. `app/chamados/tests/test_resolver_mais_portas.py:166` |
| P8 | Trocar `confirmacao = None` por `confirmacao = ('', '')` na view. | Prova de compatibilidade do fio legado, esperada verde também na base. `app/chamados/tests/test_resolver_mais_portas.py:177` |

### Testes existentes alterados [nao verificado]

- **V5 Resolver:** ampliado para detectar releitura posterior ao commit. `app/chamados/tests/test_resolver_validacao_lote.py:248`.
- **R3:** envelope artificial atualizado para alcançar a guarda de vínculo entre pessoa e chamado. `app/chamados/tests/test_resolver_conversa.py:88`.

### Conferência pendente

Sintaxe dos oito arquivos conferida por AST. Contagem de linhas reconstruída a partir das alterações. Hash, diff Git, execução dos REDs, mutantes, suíte, navegador e quantidade efetiva de consultas [nao verificado]. [nao verificado]

Diff entregue na cópia, sem commit. Certificação reservada ao Code e ao opus verificador. [nao verificado]

## 28/12 07:37 · sessao 085737965d51 · CENTRAL-DE-ACAO-LISTA-F5 · leitura · origem=Code

RESUMO: aprovar a candidata para as mudanças medidas e encaminhar as duas batidas ao DP | candidata certa sim | competencia das batidas 01/2027 e 12/2026 entregue nao | onde: app/chamados/services/declaracao_texto.py:25-41

**1. A candidata lê certo?**

Sim, pelo critério da sonda. Das 21.595 notas, mudam 283 (1 livre e 282 formulários), envolvendo 133 pessoas, com **zero divergências** contra a leitura com a data retirada.

- Nota livre: `08:15` → `15:00`.
- Notas 139814 e 132915: `12:08` → `08:00`.

Nenhum contra-exemplo entre as divergências. Existe um falso positivo preexistente que permanece na nota de sistema 140906, onde `24.5h` é lido como `05:00`. As propostas consideram somente notas de colaboradores. (`app/chamados/services/declaracao_texto.py:25-41,640`)

**2. As duas batidas de col1076**

| Dado da sonda | 188125 | 188126 |
|---|---|---|
| Dia | 21/12/2026 | 14/12/2026 |
| Declaração original | Entrada 08:00 | Entrada 08:00 |
| Nota original | 139814 | 132915 |
| Batida gravada | Saída 12:08 | Saída 12:08 |
| Pergunta de intervalo | 75438 | 75400 |
| Competência | 01/2027 | 12/2026 |
| Entregue/trancada/guardada | Não/Não/Não | Não/Não/Não |
| DiaPago motor | 248 min | 248 min |
| DiaPago oráculo | 0 min | 248 min |
| Fechamento | Aberto, 4,13 / 0,00 / 1 | Aberto, 109,73 / 0,00 / 0 |

O formato das declarações originais vem do formulário de horário. (`app/chamados/services/declaracao_texto.py:448-455`)

Ambas foram materializadas em 21/12 pelo ato de validação `val_perg_disp`, após `resp_pergunta_gravada`, pelo usuário 28. A trilha é compatível com **Aplicar e validar** uma proposta extraída incorretamente. O clique exato está [nao verificado]. (`app/chamados/services/declaracao_texto.py:736-749`, `app/chamados/services/validacao.py:853-923`, `app/chamados/services/materializacao.py:1753-1763`)

As duas marcações formam pares de 248 minutos com suas respectivas entradas. A divergência motor/oráculo é de **248 minutos na primeira e zero na segunda**. O oráculo calcula sobre as batidas existentes. Para medir o efeito efetivo da correção no DiaPago e no fechamento, falta conhecer a saída verdadeira ou decidir pela retratação e recalcular cada competência por rubrica. (`app/ponto/services/fechamento.py:1262-1269,1518-1555`)

**3. Caminho existente para o DP**

- **Retirar a saída indevida:** pelo Espelho, `POST /ponto/batida/<id>/retratar/`, para os IDs 188125 e 188126. Exige permissão `regularizar_batida`, motivo cadastrado ativo e observação opcional. Retira a batida da apuração e dispara recálculo. (`app/ponto/urls.py:67`, `app/ponto/services/retratar_humano.py:159-191`, `app/ponto/registro_batida.py:399-409`)
- **Corrigir para a saída verdadeira:** Regularização Externa, ação `corrigir`, informando ID da batida, data, motivo e hora real da saída. Exige confirmação do colaborador e atuação pela supervisão. Disputa aberta impede a materialização. Seu estado atual está [nao verificado]. (`app/chamados/views_regularizacao.py:78-136,192-235`, `app/chamados/services/regularizacao_ext.py:121-168`)

A porta `corrigir_resposta` está impedida para ambas porque as perguntas já foram validadas. Pela sonda, nenhuma das competências está entregue, trancada ou guardada. (`app/chamados/services/acoes_disputa.py:345-359`)

**4. Outro leitor precisa da cura?**

Não. A busca no código encontrou uma única definição dessa expressão e um único consumidor direto de `extrair_hora`, em `propostas_do_chamado`. A troca central alcança a geração e a reaplicação das propostas. (`app/chamados/services/declaracao_texto.py:25-41,640,680-693`)

## 28/12 07:37 · sessao 4a9218d13279 · - · - · origem=Ronald (tmux)

- **Retratar as duas batidas:** pelo Espelho, `POST /ponto/batida/<id>/retratar/`, com permissão `regularizar_batida`, motivo cadastrado ativo e observação opcional. A batida sai da apuração e dispara recálculo, sem exigir substituta. `app/ponto/urls.py:67`, `app/ponto/views.py:3510-3519`, `app/ponto/services/retratar_humano.py:159-191`, `app/ponto/registro_batida.py:399-409`.
- **Corrigir para uma saída real:** Regularização Externa, com motivo, `acao=corrigir`, respectivos IDs 188125 e 188126, datas 21/12 e 14/12 e horário real de saída. Exige confirmação do colaborador e atuação pela supervisão. Disputa aberta impede materialização [nao verificado]. `app/chamados/views_regularizacao.py:19-23,42-61,78-136,192-235`, `app/chamados/services/regularizacao_ext.py:121-168`.
- **Corrigir resposta** exige hora correta e motivo, mas recusa perguntas já validadas, condição das duas perguntas na sonda. `app/chamados/services/acoes_disputa.py:345-359,402-418`. O horário real de saída permanece [nao verificado].

## 28/12 07:36 · sessao a76f53f98aed · - · - · origem=Ronald (tmux)

1. As notas 139814 e 132915 documentam ENTRADA às 08:00 nos dias 21 e 14/12, correspondendo ao formato produzido pelo formulário em `app/chamados/services/declaracao_texto.py:448-455`.

2. O caminho compatível com a trilha é `aplicar_declaracao_texto`, que extrai a hora da nota, associa ao marco faltante, grava resposta e valida (`app/chamados/services/acoes_disputa.py:13-16`, `app/chamados/services/declaracao_texto.py:640-665,736-749`). A identificação do clique exato permanece [nao verificado]. A validação materializa a batida aprovada e associa a pergunta (`app/chamados/services/validacao.py:853-896`, `app/chamados/services/materializacao.py:1753-1763,1811-1819`).

3. Pela sonda, ambas as saídas foram gravadas às 12:08, com entrada às 08:00, perfazendo 248 minutos. A 188125 pertence à competência 01/2027 e a 188126 à 12/2026. Ambas estão abertas, sem entrega, tranca ou guarda. A competência é determinada pelo dia do fato (`app/ponto/services/fechamento.py:2010-2017`).

4. Na 188125, motor 248 minutos e oráculo zero, diferença de 248 minutos. Na 188126, ambos 248 minutos, diferença zero. A comparação entre versões não mede o efeito da correção, pois o oráculo usa as batidas atuais (`app/ponto/services/fechamento.py:1518-1555`). Faltam declaração verdadeira da saída ou decisão de retratação e recálculo contrafactual das rubricas para medir o efeito mensal. O fechamento soma períodos, órfãos e demais parcelas, arredondando as horas (`app/ponto/services/fechamento.py:1262-1269`).

## 28/12 07:33 · sessao fb5fd28ca6bf · CENTRAL-DE-ACAO-LISTA-F5 · leitura · origem=Code

RESUMO: curar o parser imediatamente e encaminhar as duas batidas ao DP após conferir a competência | notas erradas 292 | batidas gravadas 2 | pouso: sozinho | onde: CLAUDE.md:24-25,166-171; app/chamados/services/declaracao_texto.py:25-41.

**1. A sonda mede o que diz?**

Os resultados são coerentes com o defeito. A cobertura integral permanece [nao verificado], pois o arquivo `sonda.py` não foi localizado na cópia.

- **Central e fio:** convergem em `aplicar_declaracao` pelo mesmo escritor (`app/chamados/views.py:503-505`, `app/chamados/services/fio.py:952-954`).
- **IA:** pode validar uma resposta errada já existente pela mesma porta de validação em lote da Central (`app/core/views_ia.py:179-190`, `app/chamados/views_cobrar.py:410-423`).
- **Formulário:** grava diretamente a hora informada antes de escrever a nota. Isso explica por que 282 notas mal interpretadas não significam 282 respostas erradas (`app/chamados/services/declaracao_texto.py:448-455`).

Falta confirmar se a sonda examinou respostas posteriormente corrigidas ou reabertas, batidas retratadas e a vinculação pela pergunta de origem (`app/chamados/services/disputa_emissao.py:1691-1740,1871-1891`, `app/ponto/registro_batida.py:399-407`, `app/ponto/models.py:45-49`). A causalidade de cada associação permanece [nao verificado].

**2. Quantidade e competência**

Pelo dado fornecido na sonda:

- **292 notas erradas:** 282 do formulário e 10 de texto livre.
- **4 associações nota/pergunta:** correspondem a **3 perguntas distintas**, pois a 20655 aparece duas vezes.
- **2 perguntas validadas e 2 batidas gravadas.**
- **4 ofertas erradas ainda acionáveis**, em três dos nove chamados vivos examinados.

| Batida | Colaborador | Dia | Gravada | Correta | Competência entregue/exportada |
|---|---|---|---|---|---|
| 188126 | col1076 | 14/12/2026 | 12:08 S | 08:00 S | [nao verificado] |
| 188125 | col1076 | 21/12/2026 | 12:08 S | 08:00 S | [nao verificado] |

A conferência restante em produção é identificar a competência de cada fato pela janela da empresa, verificar o TXT vigente, o fechamento individual e a trava da competência (`app/chamados/services/materializacao.py:872-885`, `app/chamados/services/vigia_fio.py:839-861`, `app/folha/export.py:670-708`, `app/ponto/services/fechamento.py:1905-1937`).

**3. Pouso** [nao verificado]

**Sozinho, prioritariamente.** A LEI-AKITA 6 determina literalmente «cura na hora, nao enfileira» (`CLAUDE.md:24-25`). O PRINCIPIO estabelece que o defeito provado bloqueia o pouso (`CLAUDE.md:166-171`). [nao verificado]

Pela ENTRADA-DE-OBRA:

- (1) Erro do sistema exige cura (`CLAUDE.md:260-262`).
- (2) Falta medir integralmente pessoas, dias, minutos e dinheiro exportado (`CLAUDE.md:263-269`).
- (3) A reparação cabe na saída existente para o DP (`CLAUDE.md:270-272`).
- (4) Dependência de outra obra [nao verificado] (`CLAUDE.md:273-275`).
- (5) Cabe limitar o tamanho da cura (`CLAUDE.md:277-283`).

A cura deve passar pelos portões de teste existentes (`CLAUDE.md:175-178`). A possibilidade excepcional de comboio depende da prontidão das duas raias em até 30 minutos, condição [nao verificado] (`.claude/skills/raias-e-pouso/SKILL.md:41-47`).

**4. Saída existente para as batidas erradas**

- **Competência aberta:** encaminhar os dois registros ao DP para usar **Corrigir batida existente**, informando a batida e a hora correta, com confirmação e trilha de auditoria (`app/templates/chamados/regularizacao_editar.html:50-59`, `app/chamados/services/regularizacao_ext.py:37-56,127-168`).
- **Competência entregue/exportada:** encaminhar à Pauta DP, preservando o gravado (`CLAUDE.md:193-201`, `app/templates/colaboradores/partials/_calendario_grade.html:155-163`).

A porta de regularização exige conferência prévia da competência, pois não contém essa guarda automática (`app/chamados/services/regularizacao_ext.py:97-102`).

**5. Regressão da cura**

Sim. A guarda contra barra tem um contraexemplo:

| Texto | Regex atual | Com guarda contra barra |
|---|---|---|
| `ENTRADA de 24/12: 07:00` | 12:07 | 07:00 |
| `Entrada/07:00` | 07:00 | `None` |

Conferido por simulação da guarda `(?<!/)` sobre a expressão de `app/chamados/services/declaracao_texto.py:25-41`.

Nesta cópia, a linha 25 ainda contém a expressão antiga. A implementação efetiva da cura mencionada permanece [nao verificado].

## 28/12 07:33 · sessao 84e30f28229d · - · - · origem=Ronald (tmux)

**2.** A sonda registra 292 notas erradas, quatro ocorrências de nota com resposta errada em três perguntas distintas, duas perguntas validadas e duas batidas gravadas. Dados da sonda anexa.

| Batida | Dia do fato | Gravada | Correta | Entregue |
|---|---|---|---|---|
| 188126 | 14/12/2026 | 12:08 S | 08:00 S | [nao verificado] |
| 188125 | 21/12/2026 | 12:08 S | 08:00 S | [nao verificado] |

Falta consultar a competência efetiva de cada pergunta pela empresa e pelo dia do fato, seguindo `app/chamados/services/materializacao.py:872-885` e `app/folha/export.py:670-708`. Se o corte for 21, seriam 12/2026 e 01/2027, respectivamente. O corte efetivo está [nao verificado]. (`app/ponto/janelas.py:36-75`.)

Conferir também `FechamentoMensal.status`, `PeriodoFechado.reaberto_em`, holerite publicado e guarda de competência. (`app/ponto/models.py:403-415`, `app/ponto/services/fechamento.py:1848-1864`, `app/ponto/services/fechamento.py:2043-2110`.)

**4.** A saída já existente para batida em competência aberta é a regularização externa, opção **Corrigir batida existente**, informando ID e horário correto, com motivo e confirmação do colaborador. O escritor altera timestamp/tipo e deixa trilha de antes/depois. (`app/templates/chamados/regularizacao_editar.html:50-59`, `app/chamados/views_regularizacao.py:42-54`, `app/chamados/services/regularizacao_ext.py:37-56,127-168`, `app/ponto/registro_batida.py:337-395`.)

Para competência entregue, listar ao DP e usar a Pauta DP ancorada ao dia. (`app/templates/colaboradores/partials/_calendario_grade.html:161`, `app/pautas/services.py:176-212`.) A regularização externa não tem veto automático à competência entregue. Portanto, depende da conferência do K6 antes da execução. (`app/chamados/services/regularizacao_ext.py:97-102`.)

A correção direta de pergunta validada é recusada. A retratação existente no espelho tira a marca errada da apuração com motivo e trilha, mas não introduz a hora correta. (`app/chamados/services/acoes_disputa.py:345-359`, `app/ponto/services/retratar_humano.py:159-197`.) A existência de uma porta que corrige a pergunta validada e sua batida no mesmo ato permanece [nao verificado].

## 28/12 07:32 · sessao af4518f23f5e · - · - · origem=Ronald (tmux)

A sonda confirma 292 notas com leitura errada, quatro associações nota/pergunta, três perguntas distintas, duas validadas e duas batidas gravadas. A origem causal de cada associação e a cobertura histórica integral permanecem [nao verificado], pois o código da sonda não foi localizado.

Central e fio convergem em `aplicar_declaracao` (`app/chamados/views.py:503-505`, `app/chamados/services/fio.py:952-954`). A IA valida respostas existentes pela mesma porta do lote da Central (`app/core/views_ia.py:179-190`, `app/chamados/views_cobrar.py:410-423`). O parser só é chamado por `app/chamados/services/declaracao_texto.py:640`.

A conferência deve incluir respostas antigas substituídas e reabertas (`app/chamados/models.py:4823-4838`, `app/chamados/services/disputa_emissao.py:1691-1740,1871-1891`), batidas inclusive retratadas e a FK de origem (`app/ponto/models.py:45-49`, `app/ponto/registro_batida.py:399-407`).

O formulário grava diretamente a hora fornecida antes de gerar a nota (`app/chamados/services/declaracao_texto.py:448-455`). Assim, uma nota lida errado não implica resposta gravada errada. A aplicação administrativa também preserva respostas existentes (`app/chamados/services/declaracao_texto.py:733-747`).

## 28/12 07:31 · sessao 17f33369fd3b · - · - · origem=Ronald (tmux)

**Pouso próprio pequeno, prioritário.** `CLAUDE.md:24-25` determina “cura na hora, nao enfileira”. `CLAUDE.md:166-171` estabelece que o bug provado por dado real bloqueia o pouso da F5. [nao verificado]

Pela ENTRADA-DE-OBRA:

- (1) Há erro do sistema que exige cura (`CLAUDE.md:260-262`).
- (2) O impacto em colaboradores distintos, minutos por competência e dinheiro exportado permanece [nao verificado] (`CLAUDE.md:263-269`).
- (3) A reparação das batidas cabe na lista ao DP ou porta administrativa existente (`CLAUDE.md:270-272`).
- (4) Dependência de juiz em outra obra [nao verificado] (`CLAUDE.md:273-275`).
- (5) Cabe reduzir o escopo à cura pequena, respeitando os portões vigentes (`CLAUDE.md:277-283`).

A regra exige prioridade imediata e suite verde (`CLAUDE.md:175-178`). O pouso separado é a decisão técnica recomendada. A regra delegada admite comboio se ambas as raias ficarem prontas em até 30 minutos (`.claude/skills/raias-e-pouso/SKILL.md:41-47`), condição [nao verificado].

## 28/12 07:26 · sessao 095ea539b16d · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: achado | produto 10 de 30, teste 80 de 80 | proximo: alinhar dois testes legados, executar REDs, mutantes e suite pelo Code | onde: app/chamados/services/declaracao_texto.py:747

**Curas entregues na cópia**

- V2-C: divergência entre a hora confirmada e a resposta vigente provoca recusa integral sob a trava, com estado `declaracao_divergente`. `app/chamados/services/declaracao_texto.py:745-754`.
- V2-D: o leitor exclui a nota automática do retorno pelo prefixo literal do produtor. `app/chamados/services/declaracao_texto.py:26,641`; `app/ponto/services/regularizacao.py:137`.

**RED-CERTO**

| RED | Defeito literal a plantar | Prova esperada |
|---|---|---|
| H1 | Manter `aceita = perg.resposta_colab or ''` e retirar a comparação e a recusa subsequentes. | Central e Resolver recusam 08:03, preservando 08:12 sem validação nem nova batida. `test_resolver_mais_fio.py:195,200`. |
| H2 | Trocar `if hora_vigente != p['hora']:` por `if True:`. | A confirmação de 08:12 precisa gravar 08:12. `test_resolver_mais_fio.py:209`. |
| H3 | Trocar a condição por `if hora_vigente and hora_vigente != p['hora']:`. | Resposta ilegível recebe a recusa específica. `test_resolver_mais_fio.py:216`. |
| H4 | Remover `.exclude(conteudo__startswith=_PREFIXO_NOTA_RETORNO)`. | A nota produzida pelo retorno reaparece indevidamente nas propostas do dia anterior. `test_resolver_mais_fio.py:226-239`. |
| H5 | Substituir a exclusão por `.exclude(criado_em__date__in=ch.followups.filter(conteudo__startswith=_PREFIXO_NOTA_RETORNO).values_list('criado_em__date', flat=True))`. | A exclusão excessiva esconde a nota humana do mesmo dia. `test_resolver_mais_fio.py:240-242`. |

H2 e H5 são os controles positivos contra os respectivos mutantes. Execução dos REDs e mutantes [nao verificado].

**Dois testes legados exigem alinhamento fora da lista autorizada** [nao verificado]

- `app/chamados/tests/test_e4c_f5_voltaB_sitios.py:224-236` confirma 07:14 e espera validar 07:13. A proposta deve passar a 07:13, preservando a prova da resposta vigente.
- `app/chamados/tests/test_e4c_f5_voltaD_portas.py:123-136` confirma 07:18 diante da resposta corrigida para 07:14. Ajustar a nota para 07:14 preserva a prova do carimbo composto.

**Conferência**

Diff restrito aos dois arquivos autorizados. Sintaxe AST e `git diff --check` conferidos. Suíte, mutantes, navegador e impacto em produção [nao verificado]. [nao verificado]

A porta de IA indicada no brief encaminha declarações de dias por outro escritor. `app/core/views_ia.py:775-797`.

LEI-AKITA: origem=app/chamados/services/declaracao_texto.py:641,747, testemunha=resposta vigente da pergunta, RED=H1 a H5, quem-mais-le=app/chamados/services/fio.py:696,959,1103, juizes novos=0, padrao=Single Writer Principle.

## 28/12 07:18 · sessao 8c176d555f7b · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: verde | produto 40 de 70, teste 170 de 170 | proximo: Code conferir REDs, mutantes e suíte, depois opus verificador | onde: app/chamados/views_cobrar.py:35

Diff entregue nos seis arquivos autorizados, sem commit. Análise sintática Python e `git diff --check` concluídos. Node indisponível nesta cópia. Execução dos testes e certificação [nao verificado]. [nao verificado]

### Cinco curas

1. **Não envio comprovado:** credencial, montagem e recusa HTTP 4xx liberam nova tentativa. Resultado incerto conserva a reserva. `app/chamados/fcm_utils.py:59-105`, `app/chamados/views_cobrar.py:110-117`.
2. **Nota durável:** nota e aviso confirmam juntos antes do desfecho estrito. `app/chamados/views_cobrar.py:118-134`.
3. **Meia-noite:** a nota do dia prevalece, eliminando a consulta que descontava notas de reservas anteriores. `app/chamados/views_cobrar.py:35-52`.
4. **Interrupção:** a trilha conta o estado efetivamente encontrado pelo leitor diário. `app/chamados/views_cobrar.py:208-225`.
5. **Compatibilidade:** o botão aceita as duas respostas de prévia, conserva os filtros e apresenta zero nas contagens ausentes. `app/templates/chamados/painel_gestao.html:58-83`.

### RED-CERTO

Motivos esperados das quedas abaixo. Execução dos REDs e dos mutantes [nao verificado].

| RED | Teste | Mutante literal e queda esperada | [nao verificado]
|---|---|---|
| V2-1 | `test_V2_nao_envio_comprovado_libera`, `app/chamados/tests/test_resolver_cobrar_massa.py:427` | `estado, msg = 'falhas', 'Falha no envio: ' + motivo` → `estado, msg = 'incertos', 'Falha no envio: ' + motivo`. Credencial e 400 deixam de liberar a pessoa. |
| V2-1 | `test_V2_envio_incerto_conserva_reserva`, mesmo arquivo:447 | `recusado = resposta is not None and 400 <= resposta.status_code < 500` → `recusado = True`. Timeout e 503 passam indevidamente a falhas. |
| V2-1 | `test_V2_montagem_e_falhas_durante_envio`, `app/chamados/tests/test_push_fcm.py:234` | `tentado = False` → `tentado = True` antes da montagem. O não envio comprovado deixa de ser reconhecido. |
| V2-2 | `test_C6_desfecho_perdido`, `app/chamados/tests/test_resolver_cobrar_massa.py:326` | Recolocar `evento('cobranca_desfecho', 'Colaborador', ch.colaborador_id, depois=resultado,` dentro do `with transaction.atomic(durable=True):` da nota. O desfecho perdido desfaz a nota. |
| V2-3 | `test_C9_meia_noite_conserva_dia_da_tentativa`, mesmo arquivo:481 | Restaurar `notas` como dicionário de PK para pessoa e substituir `estados.update(dict.fromkeys(notas, 'ja_cobrados'))` por `estados.update({pessoa: 'ja_cobrados' for pk, pessoa in notas.items() if pk not in notas_novas})`, com a consulta anterior de `notas_novas`. A segunda cobrança envia novamente. |
| V2-4 | `test_V2_interrupcao_antes_da_segunda_reserva`, mesmo arquivo:361 | Acrescentar `'incertos': contagens['incertos'] + 1` incondicionalmente ao sumário. Produz um incerto sem reserva. |
| V2-4 | `test_C6_interrupcao_massa`, mesmo arquivo:338 | `contagens['enviados'] += 1` → `contagens['incertos'] += 1` no ramo `ja_cobrados`. Produz trilha de 1 enviado e 1 incerto, em vez de 2 enviados. |
| V2-4 | `test_V2_interrupcao_no_segundo_push`, mesmo arquivo:379 | `contagens['incertos'] += 1` → `pass` no ramo `incertos`. Omite a tentativa interrompida. |
| V2-5 | `test_C8_nota_legada`, mesmo arquivo:397 | Substituir `estados.update(dict.fromkeys(notas, 'ja_cobrados'))` por `pass`, ou `'[COBRANCA] Push de cobranca'` por `'[COBRANCA_V2] Push de cobranca'`. Rompe uma das direções da convivência. | [nao verificado]
| V2-6 | `test_V2_previa_dos_dois_servidores`, `app/chamados/tests/test_e5b_cobrar_massa.py:93` | `if (!p.ok)` → `if (!p.ok \|\| !p.envelope_cobranca)`. A prévia antiga deixa de chegar à confirmação. |

A corrida existente entre processos antigo e novo está explicitada no C8, mediante o envio antigo durante a tentativa nova, enquanto ainda inexiste nota. `app/chamados/tests/test_resolver_cobrar_massa.py:78,416-425`.

O POST legado filtrado também ganhou conferência da identidade do destinatário. `app/chamados/tests/test_e5b_cobrar_massa.py:70-77`.

### Censo dos consumidores de FCM

A chave `nao_envio_comprovado` é aditiva. Os contratos anteriores de `ok`, `motivo`, `token_invalido` e `message_id` permanecem disponíveis. `app/chamados/fcm_utils.py:49-113`.

| Consumidor | Campos utilizados |
|---|---|
| `app/chamados/services/cobranca.py:107-118` | `ok`, `motivo` |
| `app/ponto/services/cobertura.py:176-185` | `ok`, `motivo` |
| `app/holerite/views.py:1767-1778` | `ok` |
| `app/holerite/servicos.py:38-48,109-132` | `ok`, `motivo` |
| `app/api/views.py:1925-1928` | `ok` |
| `app/api/views_mensageria.py:508-533` | `ok`, `motivo`, `token_invalido` |

Os demais chamadores descartam o retorno.

- Chamados — `app/chamados/views_regularizacao.py:182`, `app/chamados/views.py:1633`, `app/chamados/services/fio.py:1304`, `app/chamados/services/acoes_disputa.py:163,387`, `app/chamados/services/disputa_emissao.py:2027,2084`, `app/chamados/services/acoes_chamado.py:369`, `app/chamados/services/validacao.py:1114`.
- Ponto e férias — `app/ponto/views.py:1870,2842,2924`, `app/ponto/services/justificativa.py:488,712`, `app/ponto/management/commands/processar_alertas_turno.py:267`, `app/ferias/views.py:970`.

Placar, fio e atos de gestão conservam suas testemunhas. `app/chamados/services/verbos.py:300`, `app/chamados/services/painel.py:355-362`, `app/core/atos_de_gestao.py:350-353`.

### Recorte do primeiro pouso sobre x_5 [nao verificado]

| Arquivo e linhas finais | Trecho necessário |
|---|---|
| `app/chamados/views_cobrar.py:4-21,29` | Imports da cobrança |
| `app/chamados/views_cobrar.py:32` | `SALT_COBRANCA` |
| `app/chamados/views_cobrar.py:35-52` | `_estado_diario` |
| `app/chamados/views_cobrar.py:55-64` | `_ids_no_recorte` |
| `app/chamados/views_cobrar.py:66-134` | `_cobrar_pessoa` |
| `app/chamados/views_cobrar.py:137-149` | Porta `cobrar_chamado` |
| `app/chamados/views_cobrar.py:152-237` | Porta `cobrar_massa` |
| `app/chamados/services/validacao.py:1257-1265` | Adaptador `com_trilha_parcial`, que propaga a exceção original |
| `app/core/atos_de_gestao.py:350-351` | Leitor do ato individual |
| `app/core/atos_de_gestao.py:352-353` | Leitor do ato coletivo |

Completam o pouso `app/chamados/fcm_utils.py:49-113` e `app/templates/chamados/painel_gestao.html:58-88`. A composição contra o servidor publicado e a drenagem dos processos permanecem [nao verificado].

**LEI-AKITA:** origem=app/chamados/views_cobrar.py:35, testemunha=a nota do dia e a reserva, RED=V2-1 a V2-6, quem-mais-le=placar, fio e atos de gestão, juizes novos=0, padrao=Transactional Outbox (`app/docs/GLOSSARIO.md:17`).

## 28/12 07:07 · sessao 7a69b1089355 · FOLHA-GESTAO-ETAPA-3 · verificador · origem=Code

RESUMO: bloqueia 5 | fila 8 | commit 1ccff577855bda0921c43df67cd8bb4a4a993e1b | proximo: corrigir os cinco achados e devolver a divergência sobre a guarda ao Ronald | onde: app/folha/services/gestao_fechamento.py:127

## Bloqueios

**B1 — A61, A90 e b20. Condições adicionais para oferecer os atos.**

- Competência guardada, sem tranca. A linha antiga oferece Reabrir quando aprovado. O painel oferece Aprovar quando existe leitura e o fechamento está aberto. A Folha oculta ambos. As portas continuam aceitando os atos, observadas as condições anteriores. `app/templates/ponto/_fech_linha.html:61`, `app/templates/ponto/partials/painel_fechamento.html:80`, `app/folha/services/gestao_fechamento.py:125-129`, `app/ponto/views.py:1482-1564`.
- Existe fundamento escrito para preservar o gravado guardado na regra DINHEIRO (2) e na L-113 x DINHEIRO 2. A sessão decidiu ocultar os atos, de maneira contestável. A extensão dessa proibição aos carimbos individuais conflita com o corte atual. **Volta ao Ronald.** `app/docs/LEIS.md:161`, `.claude/skills/dinheiro-e-exportacao/SKILL.md:36-41`, `app/docs/RELATO.md:26192`, `app/docs/CORTES.md:2960-2966`.
- Pessoa fora de `get_colaboradores_visiveis`. Um supervisor com as permissões necessárias consegue abrir a pessoa na tela anterior e executar o ato pelo PK. A Folha retira o botão. Lei escrita específica que sustente essa restrição [nao verificado]. O recorte adicional deve sair, conforme a pergunta 13b. `app/colaboradores/mixins.py:238-263,322-335`, `app/ponto/views.py:992-1019,1482-1518`, `app/folha/services/gestao_fechamento.py:128`.
- Mês trancado. O painel anterior já ocultava Aprovar. Reabrir desaparecia na primeira página com empresa escolhida, mas podia aparecer em Todas e nos lotes seguintes. O item (4) decide expressamente a oferta de Reabrir. Ambas as portas continuam sem recusa por tranca, conforme O44. `app/ponto/views.py:1111-1118,1154,1492-1494`, `app/templates/ponto/partials/painel_fechamento.html:80`, `app/docs/CORTES.md:2960`.
- **RED:** comparar as ofertas e os POSTs individuais nas duas telas com usuário fora do alcance cadastral e competência guardada. `test_2_9_guarda_por_empresa` e a matriz atual exigem a restrição da guarda. O b20 escapou porque falta o primeiro cenário. `app/folha/tests/test_gestao_atos.py:198,309`.

**B2 — A89. O botão pode impedir um ato que a porta aceita.** Com turno aberto gravado e turno fechado no lido, o painel anterior permite Aprovar e a Folha desabilita. No sentido inverso, a Folha habilita e a porta recusa. A divergência reproduz justamente o defeito que O48 havia corrigido. RED pela abertura da Folha usando os dados dos testes antigos e conferindo o botão. `app/templates/folha/_gestao_pessoa.html:69-72`, `app/ponto/views.py:1520-1558`, `app/ponto/tests/test_o48_passo3_painel_le_online.py:142-185`. A decisão sobre a oferta do ato volta ao Ronald.

**B3 — Situação diverge dentro da própria tela.** Sessão A abre colunas sem filtro, com uma pessoa pendente. Sessão B aprova essa pessoa pela porta existente. A clica na seta. A resposta atualiza linha e detalhe para Aprovado, mas conserva o contador Pendentes da página. RED de duas sessões conferindo contador, etiqueta e filtro depois desse clique. `app/folha/views_gestao.py:213-235,318-326`, `app/templates/folha/_gestao_colunas.html:14`; `app/folha/tests/test_gestao_atos.py:117,338`.

**B4 — A14. Perda do contador e filtro vivos de rescisões.** A data de desligamento aparece nas colunas, mas a pessoa só pode ser filtrada pelo balde da fotografia. O contador anterior lê `rescisao` do resumo vigente. RED com desligamento na janela posterior à foto, comparando contador e pessoas filtradas. Entra na próxima volta como leitura obrigatória. `app/ponto/views.py:1243`, `app/templates/ponto/fechamento.html:80`, `app/folha/services/gestao_fechamento.py:18-24`, `app/folha/tests/test_gestao_atalhos.py:109`, `app/docs/CORTES.md:2964`.

**B5 — PDF e Raio-X perdem o recorte de Situação.** Abrir Aprovados e clicar em PDF ou Raio-X devolve o recorte da fotografia, incluindo pessoas fora de Aprovados e omitindo aprovados sem retrato. Os botões prometem as pessoas do recorte exibido. RED comparando identidades da lista filtrada com as duas saídas. `app/folha/views_gestao.py:305,359-360`, `app/folha/views_retrato.py:418-420,552-554`, `app/templates/folha/_gestao_barra.html:7-11`, `app/folha/tests/test_gestao_folha.py:735`.

## Conferência das perguntas

1. **Caso de origem:** Aprovados → seta → POST Reabrir → projeção Pendente → POST Aprovar → projeção Aprovado. Carimbos e auditoria permanecem pelas portas anteriores. Recusa online retorna à Folha. Sem permissão, ambas redirecionam ao painel. Ressalvas B1 e B2. `app/folha/views_gestao.py:160-193`, `app/ponto/views.py:1482-1564`, `app/folha/tests/test_gestao_atos.py:138-168`.

2. **Projeção:** etiqueta, pertinência e contagem usam `projetar_situacao`. Pendentes corresponde a aberto sem turno aberto, inclusive em Todas. Sem âncora só é medido nas colunas da empresa. A exceção é a atualização parcial B3. Nenhum segundo cálculo de percentual ou causa encontrado. `app/folha/services/gestao_fechamento.py:27-50,83-114`, `app/ponto/services/fechamento_lista.py:94-136`.

3. **Portas:** o diff x_2 altera os destinos dos retornos. Sem `origem=gestao`, devolve o endereço anterior e conserva mensagem, status HTTP e trilha. Igualdade byte a byte executada [nao verificado]. O envelope externo é rejeitado e empresa, mês, ano e pessoa do retorno vêm do mensal. `todas` é aceito como recorte. `app/ponto/views.py:1461-1478`, `app/core/respostas.py:49-121,172-196`.

4. **Identidade e concorrência:** o formulário envia o PK gravado e a porta relê sua identidade. O duplo clique local é impedido. A segunda reabertura sequencial é recusada, e a segunda aprovação aberta pode levantar `ValueError` preexistente. O teste que muda o mês diretamente no banco confirma que a porta segue a identidade atual do PK. Produtor dessa mudança de identidade [nao verificado]. Concorrência efetivamente simultânea e tela de ontem [nao verificado]. `app/templates/folha/_gestao_pessoa.html:65-68`, `app/templates/folha/gestao.html:128-146`, `app/ponto/services/fechamento.py:1671-1700`, `app/folha/tests/test_gestao_atos.py:249-259,338`.

5. **Horas e números:** o detalhe e as colunas usam o mensal gravado, a mesma prontidão e a causa materializada. O fragmento individual repinta a linha junto com o detalhe. Ressalva B3 para a barra. `app/folha/services/gestao_fechamento.py:101-143`, `app/templates/folha/_gestao_pessoa.html:32-42`, `app/folha/tests/test_gestao_atos.py:74,117`.

6. **Peso:** para recorte não vazio, a abertura acrescenta aproximadamente 5–9 consultas de universo, pessoas, mensal e vínculos, podendo acrescentar duas de cadastro para ausentes filtrados. O frescor economiza duas consultas por par empresa/competência, menos duas consultas do lote novo. Nenhuma dessas cargas cresce em quantidade de consultas por pessoa. O montador pesado só entra nas colunas. `app/folha/services/gestao_fechamento.py:54-90`, `app/ponto/services/fechamento.py:561-570`, `app/escala/alimentacao.py:376-403`, `app/folha/retrato_folha.py:1643-1662`. Medianas efetivas e saldo SQL medido [nao verificado].

7. **Comparação:** os 15 itens excluídos têm destino no item (6). Recalcular e Reavaliar continuam na Tela anterior, conforme item (5). Os atalhos preservam empresa e competência nos destinos que as recebem, com perda de contexto em R08. As perdas funcionais encontradas estão em B1–B5 e na fila abaixo. Conferência independente dos demais 173 itens [nao verificado]. `app/docs/CORTES.md:2961-2964`, `app/folha/views_gestao.py:276-294`.

8. **Cascas:** o molde usa `base_tpl`, conserva o estado do filtro via OOB, desativa o cache HTMX e contém a tabela em rolagem horizontal. Os testes abrangem as duas cascas, retorno, filtro digitado e geometria a 1366/1920. O placar foi fornecido pelo solicitante. Execução independente e WebView nativa [nao verificado]. `app/templates/folha/gestao.html:1-9`, `app/templates/folha/_gestao_parcial.html:9-12`, `app/templates/folha/_gestao_colunas.html:60-61`, `app/folha/tests/test_smoke_gestao_atos.py:118-137`, `app/folha/tests/test_smoke_gestao_folha.py:679,737`.

9. **Testes:** os REDs principais cobram comportamento novo por rota, contagem, escrita e resposta. Os testes de conservação podem legitimamente passar na base. A guarda cadastral e o filtro redundante de HE são as exceções discutidas. `app/folha/tests/test_gestao_situacao.py:76-196`, `app/folha/tests/test_gestao_atos.py:138-259`, `app/escala/tests/test_carregadores_contrato.py:159`.

10. **Somente_vigencia:** seleção equivalente por inspeção. A carga conserva PK, colaborador, ativa, início e fim. O carimbo prevalece dentro da vigência; sem geradora, vale o vínculo vigente pelo desempate existente; geradora encerrada fora do intervalo devolve None. Os cinco casos permanecem possíveis com os campos carregados. `app/escala/alimentacao.py:155-168,205-231,288-306,374-403`.

11. **Demais leitores:** os carregadores conservam a carga completa por padrão. Somente a abertura por motivos pede `somente_vigencia`. `_cadastro` continua devolvendo nome, CPF, posto, praça e tipo de escala completos para retrato, PDF e Raio-X. Nenhum campo retirado é acessado nesses caminhos. `app/escala/alimentacao.py:78-83,155-168`, `app/folha/views_gestao.py:320-321`, `app/folha/views_retrato.py:103-125,485-486,552-572`.

12. **R06:** nenhuma perda comprovada para quem usa o retrato antigo. O vocabulário novo depende de `origem=gestao`. A alteração veio da etapa 2, construção A2.1 em `08c888fe0`, registrada no pouso anterior `b0e567457`. O teste distingue os dois documentos. A divergência nova é B5. `app/folha/views_retrato.py:361,439-455`, `app/docs/RELATO.md:25149-25167,26057`, `app/folha/tests/test_retrato_pdf.py:354-390`.

13. **c15:** equivalente pelos produtores atuais. O endereço `gestao_he`, com dia e minutos, é publicado exclusivamente para `he_sem_decisao`. A condição redundante pode sair. Fotos históricas divergentes [nao verificado]. **b20:** resolvido em B1. `app/folha/portas_retencao.py:68`, `app/chamados/services/tarefa_do_dia.py:1255-1276`, `app/folha/views_gestao.py:64`.

## Fila — oito itens

| Item | Destino e dono |
|---|---|
| R08 — perda real do retorno ao recorte de origem | Próxima volta, construtor Folha. `app/templates/folha/_retrato_barra.html:93`, `app/folha/views_gestao.py:293` |
| A49/A50 — perda real das explicações de vigência, percentual e veredito | Leitura, construtor Folha. `app/templates/ponto/_fech_linha.html:5-26`, `app/templates/folha/_gestao_pessoa.html:5-14` |
| A74 — falta a empresa na pessoa aberta em Todas | Leitura, construtor Folha. `app/templates/ponto/partials/painel_fechamento.html:7`, `app/templates/folha/_gestao_pessoa.html:18-30` |
| A83–A85, A87–A88 e A91 — destaque visual perdido; valores permanecem | Leitura, construtor Folha. `app/templates/ponto/partials/painel_fechamento.html:36-73,107-110` |
| c15 — condição redundante | Construtor Folha, retirar na volta. `app/folha/views_gestao.py:64` |
| Clique individual relê a carga leve do universo inteiro, com vínculos completos | Construtor Folha, peso. `app/folha/views_gestao.py:216` |
| Teste dos cinco casos de vínculo não compara explicitamente `somente_vigencia=True` com carga integral | Construtor, testes. `app/escala/tests/test_carregadores_contrato.py:159` |
| A65 — preferência anterior de ordenação deixou de persistir localmente | Ronald, gravação de preferência. `app/static/js/hasner-table.js:192-219`, `app/folha/views_gestao.py:175-185` |

**x_98:** nenhum afrouxamento material identificado nas três alterações. A composição registrada acrescenta a função interna de carga. O selo SQL reconhece o MAX agrupado e limita sua frequência, conservando as asserções de campos. O seletor do smoke distingue os links dos nomes das novas setas. `app/core/tests/test_medida_turno_do_par.py:142,504`, `app/folha/tests/test_gestao_folha.py:1004-1087`, `app/folha/tests/test_smoke_gestao_folha.py:229`.

**Limite da leitura:** hash Git independente [nao verificado]. Suíte, navegador, sombra, junção, leitura final e pouso permanecem nas etapas posteriores determinadas pelo solicitante. Nenhum desses portões entrou na contagem dos cinco bloqueios. [nao verificado]

_7908 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
