# CODEX-ESTADO

> Ultima resposta processada: **28/12/2026 07:48** · publicado em **28/12/2026 07:52** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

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

## 28/12 07:07 · sessao 23e7468fc22a · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: verde | produto 68 de 70, teste 130 de 130 | proximo: Code conferir RED-CERTO, mutantes e suíte | onde: app/chamados/services/fio.py:882

Diff entregue na cópia, sem commit. [Relatório r.md](/tmp/tmp.JU0hlClBHM/r.md). [nao verificado]

### Quatro curas

- Perguntar exclui os atendimentos com todos os marcos já perguntados. O repasse avisa somente quando nasce pergunta. `app/chamados/services/disputa_emissao.py:1461,1609`.
- Reenviar e encerrar mudas conferem também a identidade da resposta vigente. `app/chamados/services/fio.py:922`.
- Recobrança conta pelo leitor das perguntas pendentes vivas. `app/chamados/services/disputa_emissao.py:2053`.
- A auditoria da resposta registra o estado relido sob trava, preservando a resposta pelo fio legado. `app/chamados/services/fio.py:1280,1323`.

### RED e mutantes

| RED | Teste | Defeito literal a plantar | [nao verificado]
|---|---|---|
| Q1 | [Oferta repetida](chamados/tests/test_resolver_repasse_sem_reenvio.py:45) | Trocar `return orfaos_com_marcos_a_perguntar(colaborador, orfaos)` por `return orfaos`. |
| Q2 | [Marco faltante](chamados/tests/test_resolver_repasse_sem_reenvio.py:50) | Trocar o filtro final por `return [ch for ch in orfaos if ch.pk not in fatos or not vivas[fatos[ch.pk][0]]]`. |
| Q3 | [Repasse direto](chamados/tests/test_resolver_repasse_sem_reenvio.py:68) | Restaurar `if notificar_repasse:`. |
| Q4 | [Resposta alterada](chamados/tests/test_resolver_repasse_sem_reenvio.py:73) | Restaurar `return _confirmacao_mais(sorted((p.pk, p.data_evento) for p in perguntas))`. |
| Q5 | [Quantidade viva](chamados/tests/test_recobrar_questionario.py:144) | Restaurar `PerguntaDisputa.objects.filter(q_nao_respondida(), disputa=disputa).count()`, com o respectivo import. |
| Q6 | [Estado concorrente](chamados/tests/test_resolver_repasse_sem_reenvio.py:92) | Restaurar `anterior = chamado.status_local` antes do `atomic` e reler o estado somente em `if tipo == 'erro':`. |
| Q7 | [Terminal legado](chamados/tests/test_resolver_repasse_sem_reenvio.py:106) | Inserir antes da nota `if chamado.status_local in ENCERRADOS: return resp_final('erro', 'Este chamado já foi decidido.')`. |

Q2 e Q7 são contraprovas de preservação, com falha esperada nos respectivos mutantes. Execução e motivo efetivo das quedas [nao verificado].

### Chamadores do repasse

Permanecem a ação manual, Cobrar dia, o passivo, os alertas e o detector de ausências. A geração conserva seus caminhos existentes e o delta sob trava governa o aviso. `app/chamados/services/acoes_disputa.py:260`, `app/chamados/services/cobrar_dia.py:49`, `app/chamados/services/pergunta_no_app.py:299`, `app/ponto/management/commands/processar_alertas_turno.py:385`, `app/ponto/management/commands/detectar_ausencias.py:818,830`, `app/ponto/management/commands/processar_alertas_avancados.py:192`.

### Conferência

- Dublê existente adaptado. `app/chamados/tests/test_saida_noturna_c45_sem_banco.py:380`.
- AST dos cinco arquivos e `git diff --check` sem erros.
- Suíte, REDs executados, mutantes, concorrência real e custo das consultas [nao verificado]. [nao verificado]

LEI-AKITA: origem=app/chamados/services/disputa_emissao.py, testemunha=a pergunta viva do dia, RED=Q1 a Q7, quem-mais-le=gaveta, fio e fábrica, juizes novos=0, padrao=Single Source of Truth.

## 28/12 06:55 · sessao 7c1544c92e55 · ESCOPO-POR-BASE · verificador · origem=Code

RESUMO: bloqueia 3 | fila 3 | commit 71b1eccb73351e8cce3cef680e4de4b8268de52d | proximo: devolver ao Ronald (teto de 1 volta) | onde: app/colaboradores/views.py:364

**BLOQUEIOS**

1. **Calendário alheio continua exposto.** Supervisor com `ver_cadastro` solicita `/colaboradores/vincular/<cid-alheio>/painel/`. A busca irrestrita pelo PK permite abrir o colaborador alheio. A união acrescentada pela volta reincorpora seus calendários direto e padrão, exibindo nomes e dias. `app/colaboradores/views.py:327`, `app/colaboradores/views.py:364`, `app/templates/colaboradores/partials/painel_vinculo.html:213`.
   - Falharia `test_painel_vinculo_recorta_calendarios_e_so_le_folgas` estendido ao GET de `self.ecs[5].colaborador_id`. `app/escala/tests/test_escopo_do_supervisor.py:206`.

2. **Regressão no POST autorizado do supervisor.** Abra o modal, receba outra mensagem do colaborador e envie uma resposta normal. A resposta é gravada, mas a mensagem recebida permanece não lida. A condição nova abrange qualquer POST do supervisor. `app/chamados/views.py:987`, `app/chamados/services/fio.py:1117`, `app/chamados/services/painel.py:365`.
   - Falharia `test_modal_recusa_sem_carimbar_e_preserva_a_leitura` ampliado com POST autorizado de resposta comum. `app/chamados/tests/test_o199_aceite_de_folga_decide_o_dia.py:218`.

3. **Cache permite autorização vencida durante o pedido.** Supervisor acumulando setor DP inicia POST de aceite de folga no modal. Após a primeira consulta do recorte, outro admin remove seu setor pela porta `vincular_setor_usuario`. Retomado o primeiro pedido, a guarda de escrita reutiliza `False`, embora o perfil efetivo já seja supervisor de posto. `app/chamados/views.py:987`, `app/core/views_usuarios.py:210`, `app/colaboradores/mixins.py:197`, `app/chamados/services/validacao.py:546`.
   - Falharia `test_folga_contestada_recortado` com os dois POSTs intercalados antes da guarda de escrita, exigindo recusa e ausência de folga nova. `app/chamados/tests/test_o199_aceite_de_folga_decide_o_dia.py:183`.

**DEMAIS RESPOSTAS**

- O POST recusado do modal deixa de carimbar a leitura. GET e carimbo dos perfis amplos conservam o comportamento anterior. `app/chamados/views.py:987`.
- A recusa ainda emite a trilha obrigatória de log e o aviso da resposta. Sem HTMX, encaminha também mensagem Django. Persistência efetiva em sessão e emissão de push [nao verificado]. `app/core/respostas.py:199`, `app/core/recusa_critica.py:83`.
- O calendário direto e o padrão do vínculo próprio continuam disponíveis. A lista e o objeto de TipoEscala no admin recebem o recorte. Os perfis amplos conservam o catálogo e os controles anteriores. `app/colaboradores/views.py:362`, `app/escala/admin.py:25`, `app/escala/escopo.py:18`.
- A repetição da consulta de perfil por cartão foi eliminada. O teste entregue confirma deliberadamente que o mesmo objeto mantém a resposta velha após mudança de grupo. Produtor equivalente em comando ou cron [nao verificado]. `app/colaboradores/mixins.py:197`, `app/escala/tests/test_escopo_do_supervisor.py:277`, `app/chamados/tests/test_resolver_decide.py:1182`.

**FILA — dono Code**

- Admin de EscalaColaborador conserva a listagem e o filtro de tipos alheios, fora do cadastro TipoEscala alterado nesta fatia. `app/escala/admin.py:46`.
- Painel conserva o botão de vincular escala recusado pelo servidor e a consulta de fase por `template_id` irrestrito, anteriores à volta. `app/templates/colaboradores/partials/painel_vinculo.html:151`, `app/colaboradores/views.py:508`, `app/colaboradores/views_fase.py:50`.
- Saldo do RED textual registrado em x_1. Mordida específica contra a base [nao verificado]. `app/chamados/tests/test_o199_aceite_de_folga_decide_o_dia.py:324`.

Classificação pelo `CLAUDE.md:166`. Identidade Git da cópia, execução dos testes e contagem atual de contas [nao verificado]. [nao verificado]

## 28/12 06:54 · sessao e3abb4b52d7e · FOLHA-GESTAO-ETAPA-3 · leitura · origem=Code

RESUMO: achado | itens 173 | sumiu 0 | na escrita diferente 84 | commit 1ccff577855bda0921c43df67cd8bb4a4a993e1b | proximo: resolver as diferenças que retiram leitura ou impedem gravação | onde: app/folha/services/gestao_fechamento.py:125-129
| Nº e nome | Na nova: arquivo:linha | Comparação |
|---|---|---|
| R01 Competência anterior | app/templates/folha/_gestao_barra.html:3 | igual |
| R02 Competência atual | app/templates/folha/_gestao_barra.html:4 | igual |
| R03 Competência seguinte | app/templates/folha/_gestao_barra.html:5 | igual |
| R04 Atualizado | app/templates/folha/_gestao_barra.html:6 | igual |
| R05 Aviso de retrato desatualizado | app/folha/views_gestao.py:344-347 | na escrita diferente, acrescenta situação atual e hora da foto, conforme resposta x_3(3) |
| R06 PDF | app/folha/views_retrato.py:439-455 | na escrita diferente, termos da Folha e responsáveis com zero omitidos |
| R07 Raio-X | app/templates/folha/_gestao_barra.html:8-11 | igual |
| R08 Tela anterior | app/folha/views_gestao.py:276-293 | na escrita diferente, em Mais > Tela anterior, item (5), preserva empresa e competência, perde contexto de retorno |
| R09 Folha — total | app/folha/retrato_folha.py:1099 | igual |
| R10 Entram | app/folha/retrato_folha.py:1090-1093 | igual |
| R11 Bloqueados | app/folha/retrato_folha.py:1090-1095 | na escrita diferente, Falta resolver, com subtotal isolado dos bloqueados |
| R12 Rescisão | app/folha/retrato_folha.py:1093 | igual |
| R13 Admin | app/folha/retrato_folha.py:1097-1098 | igual |
| R14 Colab | app/folha/retrato_folha.py:1049,1097 | na escrita diferente, Colaborador |
| R15 Hoje | app/folha/retrato_folha.py:1097-1098 | na escrita diferente, aparece se positivo ou selecionado |
| R16 Sem ação disponível | app/folha/retrato_folha.py:1097-1098 | na escrita diferente, aparece se positivo ou selecionado |
| R17 Sem leitura (sistema) | app/folha/retrato_folha.py:1097-1098 | na escrita diferente, aparece se positivo ou selecionado |
| R18 1 dia | app/folha/retrato_folha.py:1103-1107 | na escrita diferente, aparece também com saldo selecionado pelo endereço |
| R19 2 a 5 | app/folha/retrato_folha.py:1103-1107 | na escrita diferente, aparece também com saldo selecionado pelo endereço |
| R20 6 ou mais | app/folha/retrato_folha.py:1103-1107 | na escrita diferente, aparece também com saldo selecionado pelo endereço |
| R21 Cadastro | app/folha/retrato_folha.py:1103-1107 | na escrita diferente, aparece também com saldo selecionado pelo endereço |
| R22 Tipo | app/folha/retrato_folha.py:716-740,1036-1043,1079-1089 | na escrita diferente, Motivo com tipos agrupados |
| R23 Legenda das cores | app/folha/retrato_folha.py:1049; app/templates/folha/_gestao_barra.html:20 | na escrita diferente, Colaborador |
| R24 Empresa / Todas as empresas | app/templates/folha/_gestao_empresa.html:1-6 | igual |
| R25 Dias que seguram, de | app/templates/core/_filtro_campos.html:43; app/templates/folha/gestao.html:34 | igual |
| R26 Dias que seguram, até | app/templates/core/_filtro_campos.html:48; app/templates/folha/gestao.html:34 | igual |
| R27 Nomes de A a Z, de | app/templates/core/_filtro_campos.html:59; app/templates/folha/gestao.html:34 | igual |
| R28 Nomes de A a Z, até | app/templates/core/_filtro_campos.html:65; app/templates/folha/gestao.html:34 | igual |
| R29 Praça | app/templates/core/_filtro_campos.html:75; app/templates/folha/gestao.html:34 | igual |
| R30 Posto | app/templates/core/_filtro_campos.html:84; app/templates/folha/gestao.html:34 | igual |
| R31 Escala | app/templates/core/_filtro_campos.html:93; app/templates/folha/gestao.html:34 | igual |
| R32 Nome ou CPF | app/templates/core/_filtro_campos.html:106; app/templates/folha/gestao.html:34 | igual |
| R33 Número do total filtrado | app/templates/core/_filtro_ativos.html:11 | igual |
| R34 Filtro ativo e × | app/templates/core/_filtro_ativos.html:12-19 | igual |
| R35 Sem filtro | app/templates/core/_filtro_ativos.html:20-22 | igual |
| R36 Limpar filtros | app/templates/core/_filtro_ativos.html:24-29 | igual |
| R37 Sem retrato lavrado | app/templates/folha/_gestao_lista.html:3-4 | na escrita diferente, aviso resumido, sem explicação de lavratura |
| R38 Coluna LED | app/templates/folha/_gestao_lista.html:27,40 | na escrita diferente, LED acompanhado do texto Responsável |
| R39 Clique no LED que filtra pelo dono ou balde | app/templates/folha/_gestao_lista.html:40; app/folha/views_gestao.py:42-43 | igual |
| R40 Colaborador | app/templates/folha/_gestao_lista.html:27,36 | igual |
| R41 Nome abre gaveta | app/templates/folha/_gestao_lista.html:36; app/folha/views_gestao.py:356 | na escrita diferente, link oculto para quem não possui permissão de cadastro |
| R42 Posto | app/templates/folha/_gestao_lista.html:37 | na escrita diferente, sem posto quando ausente |
| R43 Escala | app/templates/folha/_gestao_lista.html:38 | na escrita diferente, sem escala quando ausente |
| R44 Por quê | app/templates/folha/_gestao_lista.html:39,46 | na escrita diferente, Motivo na linha e detalhe na seta |
| R45 Dias que seguram | app/templates/folha/_gestao_lista.html:27,41 | na escrita diferente, cabeçalho Dias |
| R46 Nenhuma pessoa no recorte | app/templates/folha/_gestao_lista.html:5-8,49-50 | na escrita diferente, mensagem adicional Nenhum motivo neste recorte |
| R47 Ordem por balde, saldo e desempate | app/folha/views_gestao.py:81-105 | na escrita diferente, abertura agrupada por motivo, ordem preservada dentro dos grupos |
| R48 Total no Raio-X | app/templates/folha/_retrato_raiox.html:28-29; app/folha/views_gestao.py:360 | igual |
| R49 Ontem × hoje | app/templates/folha/_retrato_raiox.html:31-33 | igual |
| R50 Enviadas hoje | app/templates/folha/_retrato_raiox.html:41 | igual |
| R51 Enviadas 7d | app/templates/folha/_retrato_raiox.html:41 | igual |
| R52 Abertas hoje | app/templates/folha/_retrato_raiox.html:42 | igual |
| R53 Abertas 7d | app/templates/folha/_retrato_raiox.html:42 | igual |
| R54 Respondidas hoje | app/templates/folha/_retrato_raiox.html:43 | igual |
| R55 Respondidas 7d | app/templates/folha/_retrato_raiox.html:43 | igual |
| R56 Tipo e quantidade | app/templates/folha/_retrato_raiox.html:54-55 | igual |
| R57 LED do Raio-X | app/templates/folha/_retrato_raiox.html:67 | igual |
| R58 Nome abre gaveta | app/templates/folha/_retrato_raiox.html:68-72 | igual |
| R59 Motivo e detalhe | app/templates/folha/_retrato_raiox.html:74 | igual |
| R60 Dias | app/templates/folha/_retrato_raiox.html:74 | igual |
| R61 Nenhuma pessoa | app/templates/folha/_retrato_raiox.html:79-80 | igual |
| R62 O que fazer · folha, competência | app/templates/folha/_retrato_o_que_fazer.html:28 | igual |
| R63 Por quê | app/templates/folha/_retrato_o_que_fazer.html:33-39 | igual |
| R64 Depende de | app/templates/folha/_retrato_o_que_fazer.html:33-39 | igual |
| R65 O que destrava | app/templates/folha/_retrato_o_que_fazer.html:33-39 | igual |
| R66 Tipo | app/templates/folha/_retrato_o_que_fazer.html:33-39 | igual |
| R67 Dias | app/templates/folha/_retrato_o_que_fazer.html:33-39 | igual |
| R68 Datas | app/templates/folha/_retrato_o_que_fazer.html:44-50 | igual |
| R69 Sem porta | app/templates/folha/_retrato_o_que_fazer.html:47 | igual |
| R70 Sem leitura | app/templates/folha/_retrato_o_que_fazer.html:47 | igual |
| R71 Sem batida (rescisão) | app/templates/folha/_retrato_o_que_fazer.html:57-61 | igual |
| R72 Links por dia, data e motivo | app/templates/folha/_retrato_o_que_fazer.html:67-87 | igual |
| R73 Estado do dia e rótulo | app/templates/folha/_retrato_o_que_fazer.html:92-94 | igual |
| R74 Legenda da gaveta | app/templates/folha/_retrato_o_que_fazer.html:102 | igual |
| R75 Folha/Exportação do menu preservando o recorte | app/templates/folha/gestao.html:4-5; app/templates/base.html:346-356 | igual |
| A01 Fechamento Mensal | app/templates/folha/gestao.html:16 | na escrita diferente, Folha |
| A02 Voltar | app/templates/folha/gestao.html:10-12 | igual |
| A03 Painel de Gestão | app/templates/folha/gestao.html:13-15 | igual |
| A04 Competência anterior | app/templates/folha/_gestao_barra.html:3 | igual |
| A05 Mês/ano atual | app/templates/folha/_gestao_barra.html:4 | na escrita diferente, MM/AAAA |
| A06 Competência seguinte | app/templates/folha/_gestao_barra.html:5 | igual |
| A07 Empresa / Todas as empresas | app/templates/folha/_gestao_empresa.html:1-5; app/folha/views_retrato.py:162-170 | na escrita diferente, guarda preferência da empresa |
| A08 Filtrar | app/templates/folha/_gestao_empresa.html:1-2 | na escrita diferente, seleção automática, sem botão separado |
| A09 Total, clique limpa filtro | app/folha/views_gestao.py:239-247 | na escrita diferente, Total do recorte de busca e motivos, limpa situação |
| A10 Aprovados | app/folha/services/gestao_fechamento.py:40-42; app/folha/views_gestao.py:249-252 | na escrita diferente, zero oculto, item (2), filtro global |
| A11 Turno aberto | app/folha/services/gestao_fechamento.py:32-34; app/folha/views_gestao.py:249-252 | na escrita diferente, zero oculto, item (2), filtro global |
| A12 Sem ancora | app/folha/services/gestao_fechamento.py:35-36,82-90 | na escrita diferente, Sem âncora, contado ao abrir colunas, item (2) |
| A13 Sem escala | app/folha/services/gestao_fechamento.py:30-31,86-88 | na escrita diferente, contador também abre lista filtrada |
| A14 † Rescisao | app/folha/retrato_folha.py:1090-1093; app/templates/folha/_gestao_colunas.html:19-21 | na escrita diferente, balde da fotografia, perde contador e filtro vivo da tela anterior |
| A15 Sem calculo | app/folha/services/gestao_fechamento.py:37-39; app/folha/views_gestao.py:249-252 | na escrita diferente, Sem cálculo, agora filtra a lista |
| A16 Folha / Exportar | app/folha/views_gestao.py:285-286 | na escrita diferente, em Mais, link condicionado à permissão de exportar |
| A17 Raio-X da competencia | app/folha/views_gestao.py:283-284 | na escrita diferente, Raio-X dia a dia, em Mais |
| A18 Quem cobrar | app/folha/views_gestao.py:287-290 | na escrita diferente, transmite intervalo da competência e exige permissão de equipe para exibir |
| A19 Reavaliar vazios | app/folha/views_gestao.py:293; app/templates/ponto/fechamento.html:91-98 | a um clique em Mais > Tela anterior, item (5) |
| A20 Recalcular | app/folha/views_gestao.py:293; app/templates/ponto/fechamento.html:102-111 | a um clique em Mais > Tela anterior, item (5) |
| A21 Total, card | app/folha/views_gestao.py:239-247 | na escrita diferente, quadro Situação, total do recorte |
| A22 Ativos | app/folha/services/gestao_fechamento.py:24,97 | na escrita diferente, quadro Situação, zero omitido |
| A23 Deslig. na janela | app/folha/services/gestao_fechamento.py:24,97 | na escrita diferente, Desligados |
| A24 Afast./ferias | app/folha/services/gestao_fechamento.py:24,97 | na escrita diferente, Afast./férias, agora visível no quadro |
| A25 Aprovados, card | app/folha/views_gestao.py:249-252 | na escrita diferente, quadro Situação, zero omitido |
| A26 Pendentes, card | app/folha/services/gestao_fechamento.py:43-47 | na escrita diferente, somente aberto sem turno aberto, item (2) |
| A27 Buscar... | app/templates/ponto/fechamento.html:167,185-187; app/docs/CORTES.md:2962 | não vem, item (6), busca antiga |
| A28 Todos | app/folha/views_gestao.py:239-247 | na escrita diferente, Total abre colunas sem filtro de situação |
| A29 Pendente | app/folha/services/gestao_fechamento.py:43-50 | na escrita diferente, Pendentes, definição literal de aberto |
| A30 T. Aberto | app/folha/services/gestao_fechamento.py:32-43 | na escrita diferente, Turno aberto inclui aprovados com turno aberto |
| A31 Aprovado | app/folha/views_gestao.py:249-252 | na escrita diferente, Aprovados, quadro Situação |
| A32 Com Inc. | app/templates/ponto/fechamento.html:167,193; app/docs/CORTES.md:2962 | não vem, item (6), filtro de inconsistência |
| A33 <50% | app/templates/ponto/fechamento.html:167,196; app/docs/CORTES.md:2962 | não vem, item (6), faixa |
| A34 50–79 | app/templates/ponto/fechamento.html:167,197; app/docs/CORTES.md:2962 | não vem, item (6), faixa |
| A35 80–99 | app/templates/ponto/fechamento.html:167,198; app/docs/CORTES.md:2962 | não vem, item (6), faixa |
| A36 ✓ 100% | app/templates/ponto/fechamento.html:167,199; app/docs/CORTES.md:2962 | não vem, item (6), faixa |
| A37 Cego | app/templates/ponto/fechamento.html:167,200; app/docs/CORTES.md:2962 | não vem, item (6), faixa |
| A38 Recalcular, duplicado | app/folha/views_gestao.py:293; app/templates/ponto/fechamento.html:102-111 | a um clique em Mais > Tela anterior, item (5), pelo botão visível |
| A39 ⚠ Sem cálculo | app/folha/views_gestao.py:249-252 | na escrita diferente, contador no quadro Situação |
| A40 ⚠ Sem escala | app/folha/views_gestao.py:249-252 | na escrita diferente, contador no quadro Situação |
| A41 Fechar período | app/templates/ponto/fechamento.html:167,223-234; app/docs/CORTES.md:2962 | não vem, item (6), fechar mês |
| A42 Período fechado | app/templates/ponto/fechamento.html:167,236-237; app/docs/CORTES.md:2962 | não vem, item (6), bloco fechar mês |
| A43 Motivo (obrigatório) | app/templates/ponto/fechamento.html:167,244-245; app/docs/CORTES.md:2962 | não vem, item (6), reabrir mês |
| A44 Reabrir período | app/templates/ponto/fechamento.html:167,238-248; app/docs/CORTES.md:2962 | não vem, item (6), reabrir mês |
| A45 Mensagens e avisos do ato | app/templates/base.html:338; app/templates/base_app.html:92 | na escrita diferente, mensagem flutuante, sem bloco próprio |
| A46 Colaborador, nome e clique na linha | app/templates/folha/_gestao_colunas.html:10-17 | na escrita diferente, seta abre pessoa, nome abre cadastro |
| A47 Caixa de seleção | app/templates/ponto/_fech_linha.html:4; app/docs/CORTES.md:2962 | não vem, item (6), aprovar selecionados |
| A48 † Data do desligamento | app/templates/folha/_gestao_colunas.html:19-22 | igual |
| A49 Prontidao, %, barra e horas previstas/apuradas | app/templates/folha/_gestao_pessoa.html:5-14 | na escrita diferente, explicações ao passar o mouse reduzidas |
| A50 ✓ entra, espelho, sem cod, cód. inválido, rescisao, não medido | app/templates/folha/_gestao_colunas.html:27-33 | na escrita diferente, coluna própria e explicações reduzidas |
| A51 Link HE sem decisão, dia e minutos | app/templates/folha/_gestao_colunas.html:32; app/templates/folha/_gestao_pessoa.html:1-4,23 | igual |
| A52 Posto | app/templates/folha/_gestao_colunas.html:34 | igual |
| A53 Escala e A definir | app/templates/folha/_gestao_colunas.html:35-39 | igual |
| A54 Causa provavel, com evidência | app/templates/folha/_gestao_colunas.html:41-43; app/templates/folha/_gestao_pessoa.html:28-29 | na escrita diferente, Causa provável, também na pessoa aberta |
| A55 Trabalhadas | app/templates/folha/_gestao_colunas.html:44 | igual |
| A56 Noturnas | app/templates/folha/_gestao_colunas.html:45 | igual |
| A57 Extras | app/templates/folha/_gestao_colunas.html:46 | igual |
| A58 DSR | app/templates/folha/_gestao_colunas.html:47 | igual |
| A59 T.Ab. | app/templates/folha/_gestao_colunas.html:48; app/folha/services/gestao_fechamento.py:157 | na escrita diferente, T. abertos |
| A60 Status — Aprovado, T. Aberto, Pendente, Sem dados | app/templates/folha/_gestao_colunas.html:49; app/folha/services/gestao_fechamento.py:37-51 | na escrita diferente, exportado fica sem etiqueta, conforme x_3(1) |
| A61 Reabrir pessoa | app/templates/folha/_gestao_pessoa.html:53-75; app/folha/services/gestao_fechamento.py:123-129 | na escrita diferente, exige abrir pessoa, dispensa confirmação, oculta ato em competência guardada e para pessoa fora do escopo cadastral |
| A62 Nenhum colaborador | app/templates/folha/_gestao_colunas.html:57-58 | na escrita diferente, Nenhuma pessoa neste recorte |
| A63 Carregando mais N | app/templates/folha/_gestao_colunas.html:76-81; app/folha/views_gestao.py:185 | na escrita diferente, páginas de 50, avanço manual |
| A64 Ordem pior para melhor | app/folha/services/gestao_fechamento.py:83-84,165-169; app/ponto/services/fechamento_lista.py:138-143 | igual |
| A65 Ordenar pelas 11 colunas | app/templates/folha/_gestao_colunas.html:63-67; app/folha/services/gestao_fechamento.py:146-169 | na escrita diferente, 12 colunas, ordenação global, sem persistência local da ordem |
| A66 Redimensionar coluna e ajuste por duplo clique | app/templates/folha/gestao.html:53-66; app/static/js/hasner-table.js:131-190 | na escrita diferente, mesma operação, preferência de largura própria da nova tabela |
| A67 ← Página | app/templates/folha/_gestao_colunas.html:77 | na escrita diferente, Anterior |
| A68 Página N de N, N registros | app/templates/folha/_gestao_colunas.html:78 | na escrita diferente, pessoas |
| A69 → Página | app/templates/folha/_gestao_colunas.html:79 | na escrita diferente, Próxima |
| A70 Seletor de página | app/templates/folha/_gestao_colunas.html:3-7,80 | igual |
| A71 Selecione um colaborador | app/templates/folha/_gestao_colunas.html:12-17 | na escrita diferente, seta na linha, sem frase inicial |
| A72 Carregando... | app/templates/folha/gestao.html:9,36 | na escrita diferente, Carregando… |
| A73 Nome da pessoa no painel | app/templates/folha/_gestao_colunas.html:11-17,51-54 | na escrita diferente, nome permanece na linha acima do detalhe |
| A74 Empresa no painel | app/templates/folha/_gestao_colunas.html:17; app/templates/colaboradores/partials/_cabecalho_drawer.html:38 | na escrita diferente, empresa na gaveta de cadastro, ausente no detalhe da seta |
| A75 Posto no painel | app/templates/folha/_gestao_colunas.html:34,51-54 | na escrita diferente, posto permanece na linha acima do detalhe |
| A76 Status no painel | app/templates/folha/_gestao_pessoa.html:25; app/folha/services/gestao_fechamento.py:107-114 | na escrita diferente, situação pelo fechamento gravado |
| A77 Ver espelho, link direto | app/templates/folha/_gestao_pessoa.html:19-22; app/folha/views_gestao.py:357 | na escrita diferente, link direto condicionado à condição de gestor |
| A78 Perfil | app/templates/folha/_gestao_colunas.html:17; app/templates/colaboradores/partials/painel_colaborador.html:147-154 | na escrita diferente, pela gaveta de cadastro |
| A79 Trabalhadas no painel | app/templates/folha/_gestao_pessoa.html:33 | na escrita diferente, fechamento gravado, item (3) |
| A80 Noturnas no painel | app/templates/folha/_gestao_pessoa.html:34 | na escrita diferente, fechamento gravado, item (3) |
| A81 Extras no painel | app/templates/folha/_gestao_pessoa.html:35 | na escrita diferente, fechamento gravado, item (3) |
| A82 DSR no painel | app/templates/folha/_gestao_pessoa.html:36 | na escrita diferente, fechamento gravado, item (3) |
| A83 Banco H. | app/templates/folha/_gestao_pessoa.html:42 | na escrita diferente, Banco de horas gravado, sem vermelho no negativo |
| A84 Turnos abertos | app/templates/folha/_gestao_pessoa.html:40 | na escrita diferente, número gravado, sem etiqueta colorida |
| A85 Inconsistências | app/templates/folha/_gestao_pessoa.html:41 | na escrita diferente, número gravado, sem etiqueta colorida |
| A86 Aprovado em | app/templates/folha/_gestao_pessoa.html:26 | igual |
| A87 Ausências, quantidade, data, tipo e status | app/templates/folha/_gestao_pessoa.html:46-48 | na escrita diferente, exibe inclusive zero e sem mensal, status em texto |
| A88 Justificativas, quantidade, data, tipo e status | app/templates/folha/_gestao_pessoa.html:49-51 | na escrita diferente, exibe inclusive zero e sem mensal, status em texto |
| A89 Resolva os N turnos abertos antes de aprovar | app/templates/folha/_gestao_pessoa.html:69-71 | na escrita diferente, aviso pelo número gravado |
| A90 Aprovar fechamento | app/templates/folha/_gestao_pessoa.html:61-75; app/folha/services/gestao_fechamento.py:123-129 | na escrita diferente, restrições adicionais na exibição do botão, porta preservada |
| A91 Fechamento aprovado em data/hora | app/templates/folha/_gestao_pessoa.html:25-26 | na escrita diferente, Situação Aprovado e Aprovado em

[truncado em 20000 de 35649 caracteres]

## 28/12 06:50 · sessao f01c6ac00308 · - · - · origem=Ronald (tmux)

A51–A98: 48 itens, 30 diferenças, 14 iguais, 1 permanece na Tela anterior, 3 não vêm pelo item (6), zero SUMIU. Comparação estática, comportamento em navegador e produção [nao verificado].

| Nº e nome | Na nova | Destino |
|---|---|---|
| A51 Link HE sem decisão, dia e minutos | app/templates/folha/_gestao_colunas.html:32; app/templates/folha/_gestao_pessoa.html:1-4,23 | igual, também na pessoa aberta |
| A52 Posto | app/templates/folha/_gestao_colunas.html:34 | igual |
| A53 Escala e A definir | app/templates/folha/_gestao_colunas.html:35-39 | igual |
| A54 Causa provável, com evidência | app/templates/folha/_gestao_colunas.html:41-43; app/templates/folha/_gestao_pessoa.html:16,28-29 | na escrita diferente, acentos corrigidos em alguns rótulos, evidência também visível no detalhe |
| A55 Trabalhadas | app/templates/folha/_gestao_colunas.html:44 | igual |
| A56 Noturnas | app/templates/folha/_gestao_colunas.html:45 | igual |
| A57 Extras | app/templates/folha/_gestao_colunas.html:46 | igual |
| A58 DSR | app/templates/folha/_gestao_colunas.html:47 | igual |
| A59 T.Ab. | app/templates/folha/_gestao_colunas.html:48 | igual |
| A60 Status — Aprovado, T. Aberto, Pendente, Sem dados | app/templates/folha/_gestao_colunas.html:49; app/folha/services/gestao_fechamento.py:37-51 | na escrita diferente, estado exportado fica sem rótulo, decisão x3(1) |
| A61 Reabrir pessoa | app/templates/folha/_gestao_pessoa.html:53-75; app/folha/services/gestao_fechamento.py:123-129; app/ponto/views.py:1482-1505 | na escrita diferente, exige abrir pessoa, passou a dispensar confirmação e omite o ato na competência guardada e fora do escopo cadastral, além da tranca |
| A62 Nenhum colaborador | app/templates/folha/_gestao_colunas.html:57-58 | na escrita diferente, “Nenhuma pessoa neste recorte” |
| A63 Carregando mais N | app/templates/folha/_gestao_colunas.html:76-81; app/folha/views_gestao.py:185 | na escrita diferente, paginação de 50 por pedido, sem carregamento automático dos demais lotes |
| A64 Ordem pior para melhor | app/folha/services/gestao_fechamento.py:83-84,165-169; app/ponto/services/fechamento_lista.py:138-143 | igual |
| A65 Ordenar pelas 11 colunas | app/templates/folha/_gestao_colunas.html:63-67; app/folha/services/gestao_fechamento.py:146-169; app/folha/views_gestao.py:175-185 | na escrita diferente, 12 colunas, ordenação global no servidor pela URL, sem guardar a ordenação no navegador como antes |
| A66 Redimensionar coluna e ajuste por duplo clique | app/templates/folha/gestao.html:53-66; app/templates/folha/_gestao_colunas.html:61; app/static/js/hasner-table.js:63-85,131-190 | na escrita diferente, mesmo mecanismo de largura, preferência em chave própria, larguras anteriormente gravadas não são reaproveitadas |
| A67 ← Página | app/templates/folha/_gestao_colunas.html:77 | na escrita diferente, “Anterior” |
| A68 Página N de N, N registros | app/templates/folha/_gestao_colunas.html:78 | na escrita diferente, “pessoas” |
| A69 → Página | app/templates/folha/_gestao_colunas.html:79 | na escrita diferente, “Próxima” |
| A70 Seletor de página | app/templates/folha/_gestao_colunas.html:3-7,80; app/folha/views_gestao.py:199 | igual |
| A71 Selecione um colaborador | app/templates/folha/_gestao_colunas.html:12-17 | na escrita diferente, seta na linha, sem a frase de instrução do painel |
| A72 Carregando... | app/templates/folha/gestao.html:9,36 | na escrita diferente, “Carregando…” |
| A73 Nome da pessoa no painel | app/templates/folha/_gestao_colunas.html:11-17,51-54 | na escrita diferente, permanece na linha acima do detalhe |
| A74 Empresa no painel | app/templates/folha/_gestao_colunas.html:17; app/templates/colaboradores/partials/_cabecalho_drawer.html:38 | na escrita diferente, empresa truncada na gaveta de cadastro, condicional à permissão, sem empresa no detalhe aberto pela seta |
| A75 Posto no painel | app/templates/folha/_gestao_colunas.html:34,51-54; app/templates/colaboradores/partials/_cabecalho_drawer.html:39 | na escrita diferente, posto na linha acima do detalhe e na gaveta |
| A76 Status no painel | app/templates/folha/_gestao_pessoa.html:25; app/folha/services/gestao_fechamento.py:107-114 | na escrita diferente, situação pela leitura gravada, antes turnos do objeto lido, exportado sem rótulo por x3(1) |
| A77 Ver espelho, link direto | app/templates/folha/_gestao_pessoa.html:19-22; app/folha/views_gestao.py:232,357 | na escrita diferente, só aparece para gestor, pela guarda vigente do espelho |
| A78 Perfil | app/templates/folha/_gestao_colunas.html:17; app/templates/colaboradores/partials/painel_colaborador.html:147-154 | na escrita diferente, via gaveta de cadastro |
| A79 Trabalhadas no painel | app/templates/folha/_gestao_pessoa.html:33; app/folha/services/gestao_fechamento.py:107-114 | na escrita diferente, mensal gravado, item (3) |
| A80 Noturnas no painel | app/templates/folha/_gestao_pessoa.html:34; app/folha/services/gestao_fechamento.py:107-114 | na escrita diferente, mensal gravado, item (3) |
| A81 Extras no painel | app/templates/folha/_gestao_pessoa.html:35; app/folha/services/gestao_fechamento.py:107-114 | na escrita diferente, mensal gravado, item (3) |
| A82 DSR no painel | app/templates/folha/_gestao_pessoa.html:36; app/folha/services/gestao_fechamento.py:107-114 | na escrita diferente, mensal gravado, item (3) |
| A83 Banco H. | app/templates/folha/_gestao_pessoa.html:42; app/folha/services/gestao_fechamento.py:107-114 | na escrita diferente, Banco de horas, gravado, sem vermelho para saldo negativo |
| A84 Turnos abertos | app/templates/folha/_gestao_pessoa.html:40; app/folha/services/gestao_fechamento.py:110-114 | na escrita diferente, gravado, sem etiqueta colorida no detalhe |
| A85 Inconsistências | app/templates/folha/_gestao_pessoa.html:41; app/folha/services/gestao_fechamento.py:107-114 | na escrita diferente, gravado, sem etiqueta colorida |
| A86 Aprovado em | app/templates/folha/_gestao_pessoa.html:26 | igual |
| A87 Ausências, quantidade, data, tipo e status | app/templates/folha/_gestao_pessoa.html:46-48; app/folha/services/gestao_fechamento.py:119-120 | na escrita diferente, mostra inclusive zero e sem mensal, status em texto corrido |
| A88 Justificativas, quantidade, data, tipo e status | app/templates/folha/_gestao_pessoa.html:49-51; app/folha/services/gestao_fechamento.py:121-122 | na escrita diferente, mostra inclusive zero e sem mensal, status em texto corrido |
| A89 Resolva os N turnos abertos antes de aprovar | app/templates/folha/_gestao_pessoa.html:69-71; app/folha/services/gestao_fechamento.py:110,127-129 | na escrita diferente, aviso usa turnos gravados e só aparece onde o ato é oferecido, antes painel usava turnos online |
| A90 Aprovar fechamento | app/templates/folha/_gestao_pessoa.html:61-75; app/folha/services/gestao_fechamento.py:123-129; app/ponto/views.py:1509-1564 | na escrita diferente, mesma porta, botão omitido em guardada e fora do escopo cadastral, desabilitado pelos turnos gravados, juiz da porta permanece online |
| A91 Fechamento aprovado em data/hora | app/templates/folha/_gestao_pessoa.html:25-26 | na escrita diferente, “Situação Aprovado” e “Aprovado em”, sem caixa de confirmação verde |
| A92 Nenhum dado calculado para este período | app/templates/folha/_gestao_pessoa.html:44 | igual |
| A93 Recalcular → | app/folha/views_gestao.py:293; app/templates/ponto/partials/painel_fechamento.html:116; app/ponto/views.py:1256-1257 | a um clique em Mais > Tela anterior, item (5), o antigo link GET do detalhe não efetua recálculo |
| A94 Selecionar visíveis | app/docs/CORTES.md:2962; app/templates/ponto/fechamento.html:147-150 | não vem, item (6) |
| A95 N selecionados | app/docs/CORTES.md:2962; app/templates/ponto/fechamento.html:145-146 | não vem, item (6) |
| A96 Aprovar selecionados | app/docs/CORTES.md:2962; app/templates/ponto/fechamento.html:151-165 | não vem, item (6) |
| A97 Desde, data inicial da escala | app/templates/folha/_gestao_colunas.html:38 | igual |
| A98 Folha/Exportação do menu preservando recorte | app/templates/folha/gestao.html:4-5,23-24; app/templates/base.html:259,346-356; app/folha/views.py:90-107,576-588 | igual, destino preserva competência com empresa selecionada |

**Diferenças individuais**

- A54 — leitura, rótulos com acentos corrigidos, nenhuma informação perdida. app/templates/folha/_gestao_pessoa.html:16.
- A60 — leitura, perde etiqueta de exportado conforme x3(1). app/folha/services/gestao_fechamento.py:48-51.
- A61 — gravação, perde confirmação prévia e possibilidade de reabrir pela tela nova quando guardada ou fora do escopo cadastral. app/templates/ponto/_fech_linha.html:61-68; app/templates/folha/_gestao_pessoa.html:61-75; app/folha/services/gestao_fechamento.py:125-129.
- A62 — leitura, apenas texto alternativo equivalente. app/templates/folha/_gestao_colunas.html:58.
- A63 — leitura, precisa mudar página manualmente. app/templates/folha/_gestao_colunas.html:76-81.
- A65 — gravação de preferência local, perde armazenamento da preferência de ordenação, ganha ordenação global e coluna adicional. app/templates/folha/gestao.html:53-60; app/static/js/hasner-table.js:80-85,192-219; app/folha/views_gestao.py:175-185.
- A66 — gravação de preferência local, precisa ajustar as larguras previamente personalizadas na tela anterior. app/templates/ponto/fechamento.html:261; app/templates/folha/_gestao_colunas.html:61; app/static/js/hasner-table.js:63-85.
- A67 — leitura, seta vira “Anterior”. app/templates/folha/_gestao_colunas.html:77.
- A68 — leitura, “registros” vira “pessoas”. app/templates/folha/_gestao_colunas.html:78.
- A69 — leitura, seta vira “Próxima”. app/templates/folha/_gestao_colunas.html:79.
- A71 — leitura, perde frase de orientação inicial. app/templates/ponto/fechamento.html:289-291; app/templates/folha/_gestao_colunas.html:12-17.
- A72 — leitura, diferença de reticências, nenhuma perda informacional. app/templates/folha/gestao.html:36.
- A73 — leitura, nome deixa de ser repetido no detalhe. app/templates/folha/_gestao_colunas.html:11-17,51-54.
- A74 — leitura, perde empresa no detalhe inline, disponível na gaveta com permissão, nome abreviado. app/templates/ponto/partials/painel_fechamento.html:7; app/templates/folha/_gestao_colunas.html:17; app/templates/colaboradores/partials/_cabecalho_drawer.html:38.
- A75 — leitura, posto permanece na linha, perde repetição no painel. app/templates/folha/_gestao_colunas.html:34,51-54.
- A76 — leitura, perde turno online no julgamento da etiqueta, segue o mensal gravado e x3(1). app/ponto/views.py:1019; app/folha/services/gestao_fechamento.py:107-114.
- A77 — leitura, link direto oculto para usuário que não é gestor. A antiga porta permite ao não gestor ler o próprio espelho. app/templates/folha/_gestao_pessoa.html:19-22; app/folha/views_gestao.py:357; app/ponto/views.py:116-128.
- A78 — leitura, necessita passar primeiro pelo nome e gaveta de cadastro. app/templates/folha/_gestao_colunas.html:17; app/templates/colaboradores/partials/painel_colaborador.html:147-154.
- A79 — leitura, perde apuração online das trabalhadas no painel, conforme item (3). app/ponto/views.py:1019; app/templates/folha/_gestao_pessoa.html:33.
- A80 — leitura, perde apuração online das noturnas no painel, conforme item (3). app/ponto/views.py:1019; app/templates/folha/_gestao_pessoa.html:34.
- A81 — leitura, perde apuração online das extras no painel, conforme item (3). app/ponto/views.py:1019; app/templates/folha/_gestao_pessoa.html:35.
- A82 — leitura, perde apuração online do DSR no painel, conforme item (3). app/ponto/views.py:1019; app/templates/folha/_gestao_pessoa.html:36.
- A83 — leitura, perde banco online e alerta vermelho de saldo negativo. app/templates/ponto/partials/painel_fechamento.html:36-38; app/templates/folha/_gestao_pessoa.html:42.
- A84 — leitura, perde número online e destaque colorido no painel. app/templates/ponto/partials/painel_fechamento.html:39-40; app/templates/folha/_gestao_pessoa.html:40.
- A85 — leitura, perde número online e destaque colorido. app/templates/ponto/partials/painel_fechamento.html:41-42; app/templates/folha/_gestao_pessoa.html:41.
- A87 — leitura, perde destaque colorido por status, passa a ter contador zero mesmo sem mensal. app/templates/ponto/partials/painel_fechamento.html:27,49-60; app/templates/folha/_gestao_pessoa.html:46-48.
- A88 — leitura, perde destaque colorido por status, passa a ter contador zero mesmo sem mensal. app/templates/ponto/partials/painel_fechamento.html:27,62-73; app/templates/folha/_gestao_pessoa.html:49-51.
- A89 — leitura, aviso pode divergir da leitura online da porta. app/folha/services/gestao_fechamento.py:110; app/templates/folha/_gestao_pessoa.html:69-71; app/ponto/views.py:1528,1553-1561.
- A90 — gravação, perde possibilidade de aprovar pela tela nova em guardada ou fora do escopo cadastral. Se gravado tem turno aberto e lido não tem, botão permanece desabilitado apesar de a porta poder aprovar. app/folha/services/gestao_fechamento.py:125-129; app/templates/folha/_gestao_pessoa.html:69-74; app/ponto/views.py:1509-1564.
- A91 — leitura, perde apresentação verde de aprovação, permanece a data. app/templates/ponto/partials/painel_fechamento.html:107-110; app/templates/folha/_gestao_pessoa.html:25-26.

**Gravação que exige atenção:** a guarda adicional dos atos alcança a competência 09/2026 exportada, conforme app/ponto/services/fechamento.py:39-45,1951-1963. Os atos antigos continuam aptos a gravar carimbos pelas portas existentes, app/ponto/services/fechamento.py:1664-1669,1694-1700. Os testes novos deliberadamente exigem a supressão dos atos pela Folha na guardada, app/folha/tests/test_gestao_atos.py:198-206,329-336. O item (4) do corte proíbe nova regra de aprovação e reabertura, app/docs/CORTES.md:2960,2966. Os testes foram somente lidos, execução [nao verificado].

## 28/12 06:49 · sessao d529813a7114 · - · - · origem=Ronald (tmux)

A01–A50 conferidos e enviados para consolidação. Classificação proposta de 10 iguais, 25 diferenças, 3 pela Tela anterior e 12 exclusões do item (6), sem `SUMIU` integral.

Achados que merecem destaque:

- A14 — a contagem de rescisões passou a depender da fotografia, enquanto a anterior consultava o universo vigente. `app/folha/retrato_folha.py:1090-1093`, `app/ponto/views.py:1243`.
- A30 — o novo filtro inclui aprovados com turno aberto, enquanto o filtro oculto anterior consultava a etiqueta individual. Ocorrência em produção [nao verificado]. `app/folha/services/gestao_fechamento.py:32-43`, `app/templates/ponto/fechamento.html:300-313`.
- A49–A50 — números e vereditos preservados, com redução dos textos explicativos dos indicadores. `app/templates/folha/_gestao_pessoa.html:5-14`, `app/templates/folha/_gestao_colunas.html:27-33`, `app/templates/ponto/_fech_linha.html:5-26`.

_7903 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
