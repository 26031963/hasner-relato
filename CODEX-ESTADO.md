# CODEX-ESTADO

> Ultima resposta processada: **18/12/2026 10:19** · publicado em **18/12/2026 10:20** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 18/12 10:19 · sessao ab6b27dae153 · O317 · verificador · origem=Code

RESUMO: bloqueia 2 | fila 3 | proximo: corrigir a publicacao e a validade da chave na aberta | onde: app/ponto/services/fechamento.py:1554

## BLOQUEIO

### 1. A lavra com grade incompleta publica a chave na aberta

A b11 introduz uma regressão recuperável na b10. Sequência demonstrável pelo código:

- A primeira lavra falha ao montar a grade e grava `minutos_previstos`, `minutos_abonados` e `minutos_realizados` como `None`. `app/ponto/services/fechamento.py:1367-1373`
- Se motor e oráculo terminarem, o escritor publica a chave mesmo com esses campos nulos. `app/ponto/services/fechamento.py:1552-1559`
- A segunda batida encontra janela e feriados iguais, aproveita a chave e perde a oportunidade de recuperar a grade. `app/ponto/services/fechamento.py:636-645,2233-2239`

A própria REGEN exige os três campos preenchidos antes de publicar a chave. Essa proteção falta na publicação feita diretamente pelo callback. `app/ponto/portas/regen_exportada.py:300-305`

O produtor existe no caminho operacional do mensal, pela leitura de `grade_do_fechamento`. A ocorrência efetiva dessa falha em produção está [nao verificado]. `app/ponto/services/fechamento.py:1286-1287`

**RED faltante:** versão aberta do R7, com falha transitória da primeira grade, recuperação pela segunda batida e aproveitamento pela terceira. `app/chamados/tests/test_o317_b1_lavra_unica.py:276-311`

### 2. Uma decisão de ausência entre callbacks pode tornar a chave inválida

A prova contém exclusivamente janela e feriados. O mensal também depende de ausências, justificativas, batidas, vínculos e CCT. `app/ponto/services/fechamento.py:869-900,972-988,1556-1559`

Há um produtor operacional concreto:

1. O primeiro callback lavra e libera as travas. `app/ponto/services/fechamento.py:2240-2242,2302-2311`
2. O DP aprova uma ausência da mesma competência pela tela. A porta modifica o insumo financeiro e invalida `derivado_em`. `app/ponto/views.py:2877-2879` · `app/ponto/services/ausencia.py:1285-1286` · `app/ponto/services/fechamento.py:2035-2041`
3. Escolhendo um dia sem célula, o cartório retorna sem lavrar. `app/ponto/signals.py:179-184` · `app/ponto/services/cartorio.py:2418-2420`
4. O segundo callback encontra os mesmos feriados e a mesma janela, descarta a própria reapuração e deixa a projeção vencida. Na b10, esse callback da aberta chegava ao escritor. `app/ponto/services/fechamento.py:636-645,2233-2239`

A edição de CCT pela tela oferece outra manifestação do mesmo defeito. A edição grava a régua e o motor a consulta na apuração. A chave continua válida mesmo quando muda uma rubrica financeira. `app/core/views_config.py:309-324` · `app/ponto/services/fechamento.py:972-978,1556-1559`

A existência das portas operacionais está comprovada. A ocorrência dessa intercalação em produção está [nao verificado].

**RED faltante:** variante do R16 com decisão real de ausência ou edição de CCT entre callbacks, exigindo reapuração dos números alterados. `app/chamados/tests/test_o317_b1_lavra_unica.py:786-817`

## 1. Demais caminhos de supressão

| Situação | Verificação |
|---|---|
| Batida posterior ainda sem commit | Todos os dias do par estão dentro do mesmo atomic. Os callbacks aguardam o commit externo. `app/chamados/services/passivo_validado.py:431-449,536-538` · `app/ponto/services/fechamento.py:2259-2264` |
| Dia ou pergunta recusada | A geometria desfaz o savepoint do dia. A reprovação da pergunta também desfaz seu plantio dentro do atomic. `app/chamados/services/passivo_validado.py:618-662` · `app/chamados/services/materializacao.py:2201-2224` |
| Falha do motor diário | Marca rollback e impede publicação. `app/ponto/services/fechamento.py:1490-1494,1552-1559` |
| Falha do oráculo | `falhou_oraculo=True` impede publicação, inclusive quando o mensal motor sobrevive. `app/ponto/services/fechamento.py:1536-1549,1554` |
| Falha ao sair do atomic da trava | O tratamento da exceção remove a chave publicada. `app/ponto/services/fechamento.py:2242,2251-2253` |
| Mudança de empresa | A empresa é relida sob trava e integra a chave. Uma transferência A → B exige outra chave. `app/ponto/services/fechamento.py:2233,2298-2311` |
| Decisão de HE | A decisão possui despacho próprio. A revogação recalcula dentro do ato, com `apos_lavra`. Ambas chegam sem mapa. `app/ponto/portas/he.py:250,549-550` |

## 2. Vida do mapa

O mapa nasce com `{}` por par. `ExitStack` restaura o atributo anterior ou remove o atributo introduzido, inclusive na saída excepcional. A recursão da irmã recebe a mesma instância de disputa. `app/chamados/services/passivo_validado.py:534-536` · `app/ponto/registro_batida.py:255-264` · `app/chamados/services/materializacao.py:1985`

O callback recebe a referência capturada no agendamento da batida nova. A execução posterior consulta o parâmetro da própria chamada. R17 verifica dois atos consecutivos e o reúso da instância fora do contexto. `app/ponto/registro_batida.py:274-277` · `app/ponto/services/fechamento.py:2232-2239` · `app/chamados/tests/test_o317_b1_lavra_unica.py:819-837`

Não encontrei vazamento pelo caminho operacional examinado. `app/ponto/registro_batida.py:255-277`

## 3. Chamadores sem mapa

O caminho `lavras_do_ato=None` conserva a chamada habitual do escritor, o conjunto local de competências, o tratamento de exceções e os retornos. O parâmetro adicional só afeta a execução dentro do ramo condicionado à presença do mapa. `app/ponto/services/fechamento.py:2198-2267`

Censo dos chamadores operacionais:

| Chamador | Local |
|---|---|
| Folga aceita | `app/chamados/services/validacao.py:635` |
| Resposta validada | `app/chamados/services/validacao.py:816` |
| Evento de batida | `app/ponto/registro_batida.py:276` |
| Exclusão de batida | `app/ponto/registro_batida.py:446` |
| Decisão de HE | `app/ponto/portas/he.py:250` |
| Revogação de HE | `app/ponto/portas/he.py:549` |
| Agendamento por reescrita de células | `app/ponto/portas/celula.py:1411` |
| Lavra individual de célula | `app/ponto/portas/celula.py:1577` |

Somente o evento da batida nova no contexto e o agendamento de células que receberam explicitamente o mapa o propagam. `app/ponto/registro_batida.py:274-277` · `app/ponto/portas/celula.py:1408-1411`

## 4. Exportada, GUARDA e contratos

- **Exportada:** a b11 também passa a publicar chaves nas reapurações dos callbacks de recuperação. O BLOQUEIO 1 alcança esse caminho quando a REGEN deixou a chave livre. `app/ponto/portas/regen_exportada.py:300-305` · `app/ponto/services/fechamento.py:2239`
- **GUARDA_COMPETENCIA:** os vetos continuam anteriores à publicação pelo escritor. Não identifiquei autorização nova de escrita protegida. `app/ponto/services/fechamento.py:855-857,1106-1139`
- **Pedido durável:** a baixa permanece condicionada à chave coberta na emissão e à condição anterior de lavra ou veto definitivo no consumidor. `app/ponto/portas/celula.py:1538-1545` · `app/chamados/reconciliador.py:1655-1659`
- **`apos_lavra` e `pautas_dp`:** o aproveitamento da chave pula esses efeitos juntamente com a escrita. O produtor operacional de `apos_lavra`, na revogação de HE, segue sem mapa. `app/ponto/services/fechamento.py:2234-2247` · `app/ponto/portas/he.py:549-550`
- **Retornos:** permanecem o contador ou o dicionário de leitura, com vetos quando solicitados. `app/ponto/services/fechamento.py:1609-1612`

## 5. Rename e selos antigos

A busca em `app/` e `bin/` não encontrou os nomes antigos `lavras_regen`, `_lavras_regen_do_plantio` ou `acompanhar_lavra_da_regen`. Os pontos renomeados são coerentes. `app/ponto/registro_batida.py:255-277` · `app/ponto/portas/regen_exportada.py:211` · `app/ponto/services/fechamento.py:2181`

Não identifiquei afrouxamento das asserções antigas no delta fornecido. A alteração do teste anterior acompanha o rename. `app/chamados/tests/test_dia_batida_c1.py:109-131`

## 6. R14–R18 e mutantes

| RED | Parecer pela leitura |
|---|---|
| R14 | Adequado. Comando real, commit real, contagem mensal/diária e comparação posterior do hash mensal. `app/chamados/tests/test_o317_b1_lavra_unica.py:747-761` |
| R15 | Adequado para falha do `DiaPago motor`. Distingue tentativa revertida de lavra concluída. `app/chamados/tests/test_o317_b1_lavra_unica.py:763-784` |
| R16 | Adequado para feriado alterado. Intercalação explícita e confirmada por asserção. `app/chamados/tests/test_o317_b1_lavra_unica.py:786-817` |
| R17 | Adequado para independência entre atos e reúso da instância. `app/chamados/tests/test_o317_b1_lavra_unica.py:819-837` |
| R18 | Adequado para duas competências e para distinguir chaves dentro de um mapa compartilhado. `app/chamados/tests/test_o317_b1_lavra_unica.py:839-868` |

Os testes usam `TransactionTestCase`, relógio congelado e preparação própria por teste. R16 força deliberadamente a ordem dos callbacks que pretende verificar. `app/chamados/tests/test_o317_b1_lavra_unica.py:41-58,800-813`

O anexo informa 194 testes verdes na candidata e seis `FAIL` no RED combinado, incluindo R14–R18. `x_9_red.txt:1-8` [nao verificado]

| Mutante | Asserção que deve mordê-lo |
|---|---|
| `b11_mapa_so_exportada` | R14, contagem de lavras. `app/chamados/tests/test_o317_b1_lavra_unica.py:755` |
| `b11_chave_sem_lavra` | R15, número de tentativas. `app/chamados/tests/test_o317_b1_lavra_unica.py:779` |
| `b11_sem_conferencia_insumos` | R16, segunda lavra. `app/chamados/tests/test_o317_b1_lavra_unica.py:814` |
| `b11_mapa_sobrevive_ato` | R17, lavra do segundo ato. `app/chamados/tests/test_o317_b1_lavra_unica.py:829` |

A morte **individual por asserção** dos quatro mutantes na b11 está [nao verificado]. O `b3_m_e` consta como `ERROR` no parecer anterior e sua correção permanece [nao verificado].

## FILA

1. **Recusa tardia do emissor sem `agora`.** As entradas operacionais recusam antes dessa situação. `app/ponto/portas/celula.py:1520,1545` · `app/ponto/portas/regen_exportada.py:212-213` · `app/chamados/services/passivo_validado.py:349`
2. **Consumidor pode baixar pedido com grade incompleta.** Condição anterior preservada no diff fornecido. `app/chamados/reconciliador.py:1655-1656`
3. **Certificação individual dos mutantes pendente**, incluindo `b3_m_e`. [nao verificado]

## Limites da verificação

Nenhuma ocorrência nova em produção pode ser afirmada com o dado fornecido. [nao verificado]

A revisão foi somente leitura. O hash por Git e a execução independente dos testes estão [nao verificado]. Uma janela de leitura excedeu o limite solicitado (`app/chamados/services/passivo_validado.py:521-675`) e houve sobreposição de trechos em leituras posteriores. Nenhum arquivo foi criado ou alterado.

## 18/12 10:18 · sessao 309c346c0995 · O317 · verificador · origem=Code

RESUMO: verde | proximo: registrar DESENHO e colher opus final novo da b11 | onde: .claude/skills/paradas-e-avais/SKILL.md:35

**1. B3 e pouso** [nao verificado]

- A linha literal do Ronald satisfaz `linhas_libera_b3`: obra O317, `lei=escritor unico`, pergunta textual e sítio existente. Deve entrar no topo do RELATO, com a pergunta marcada `RESPONDIDA por O317-B11-1812-1020`. (`bin/disjuntor.py:155`, `bin/disjuntor.py:1122`, `.claude/skills/paradas-e-avais/SKILL.md:35`)
- **Atenção à diferença entre as duas portas:** o DESENHO literal libera mecanicamente o B3 sem amarrar árvore. A solta por `_desenho_respondido` exige resposta posterior ao disparo e à última reprovação de desenho, opus independente aberto e aprovado depois do aval, e handback com `ERRO-BOBO O317` e `arvore=<hex>`. (`bin/disjuntor.py:1282`, `bin/disjuntor.py:2007`, `bin/disjuntor.py:2094`, `bin/disjuntor.py:795`)
- A condição restritiva do Ronald continua obrigatória pela LEI-AKITA 9. O aval permite pousar somente a árvore aprovada pelo novo opus. A árvore efetivamente gravada pelo merge deve coincidir com ela fora de `app/docs/`. (`CLAUDE.md:31`, `bin/disjuntor.py:1518`, `bin/disjuntor.py:2517`)

**Até o merge faltam comprovar** registro da resposta, inteira verde da árvore candidata, opus final novo APROVADO com `arvore=`, APROVA-DIFF exigido pelo aval e ensaio verde do dia para o deploy. O anexo relata a cadeia da b11 desde 09:53, mas seus resultados e hashes estão [nao verificado]. (`.claude/skills/cura-e-selos/SKILL.md:50`, `.claude/skills/codex-e-agentes/SKILL.md:30`, `.claude/skills/raias-e-pouso/SKILL.md:18`)

**2. Desenho da lavra**

Correto. Uma lavra efetiva por colaborador e competência no mesmo ato atende ao escritor único e ao caso B1 registrado no BACKLOG. A célula permanece soberana. (`CLAUDE.md:26`, `app/docs/LEIS.md:71`, `app/docs/BACKLOG.md:1809`)

O sítio `app/ponto/portas/regen_exportada.py:264` está correto: inicia o atomic que regenera as células, recalcula o mensal à linha 274 e retrata a exportada à linha 283. O caminho concorrente nasce em `app/ponto/registro_batida.py:254` e agenda recalculo após o commit em `app/ponto/services/fechamento.py:2247`.

O mapa deve publicar a chave da competência efetivamente lavrada, preservando a guarda da exportada e a trilha. A L-113 rege as competências fora da guarda. O gravado da guardada continua protegido, e o corte anterior proíbe expressamente aplicar o passivo ou mexer no gravado exportado. (`app/ponto/services/fechamento.py:1085`, `.claude/skills/dinheiro-e-exportacao/SKILL.md:30`, `app/docs/CORTES.md:701`)

A redução de 3, 4 e 2 para 1 com valores iguais consta do anexo. Sua reprodução e a implementação da b11 estão [nao verificado].

**3. Se reprovar**

O recorte em fatias 1/2 exportada e 2/2 aberta é compatível com o corte Ronald e com o princípio que permite enfileirar saldo estrutural elegível. (`CLAUDE.md:169`, `CLAUDE.md:208`)

A fatia 1/2 precisa cumprir seu próprio RED, verificação, inteira e opus final, mantendo a aberta igual à main e o gravado protegido. Reprovação posterior de desenho exige nova resposta. (`CLAUDE.md:22`, `.claude/skills/cura-e-selos/SKILL.md:50`, `.claude/skills/paradas-e-avais/SKILL.md:32`)

**Aval verde. Autorização de merge ainda condicionada às provas acima.** (`CLAUDE.md:31`) [nao verificado]

## 18/12 10:17 · sessao 5e2e213549cb · MOTOR-LE-O-TURNO · verificador · origem=Code

RESUMO: vermelho | proximo: complementar o escopo da publicacao da HE pendente | onde: app/ponto/janela_he.py:375

As duas opções (A) são coerentes com a intenção dos cortes. A divergência está na publicação da pendência e na afirmação de que os 40 minutos do col1023 já seguem a regra normal da janela. (`app/docs/CORTES.md:708`, `:710`; `app/ponto/janela_he.py:282-295`)

## 1. MOTOR-LE-O-TURNO

**Aval dos dois sítios: verde.** O `!` complementar nomeia expressamente ambos, satisfazendo a LEI-AKITA 9. (`x_1_aval.txt:2`, anexo fornecido; `CLAUDE.md:31-32`, `:189-192`) [nao verificado]

| Sítio | O que faz |
|---|---|
| `app/ponto/motor_calculo_v2.py:3625` | Acumula as bases de HE dos períodos pelo mesmo dia pago. |
| `app/ponto/motor_calculo_v2.py:3701` | Subtrai da soma o limite de uma única jornada, acrescido do suprimido cabível, produzindo o excedente diário. |

**A opção (A) bate com a lei.** A jornada longa permanece reconhecida, o previsto + 4h vira aviso, o corte de 26h permanece e a HE exige decisão. (`app/docs/LEIS.md:117`; `app/docs/CORTES.md:710`; `app/ponto/turnos.py:390`)

### Cura mínima

- Em `:3625`, identificar o segundo turno efetivo pelo juiz existente e pelo mapa do dia pago. A existência de dois períodos, isoladamente, é insuficiente, pois uma jornada pode conter vários períodos. (`app/ponto/motor_calculo_v2.py:2656-2691`, `:2742-2744`)
- Em `:3701`, obtido o limite diário pela autoridade atual, aplicar ao segundo turno abrangido pela janela, sem autorização do dia pago:

  ```
  saldo = max(0, limite_com_suprimido - bases_anteriores)
  base_admitida = min(base_segundo_turno, saldo)
  pendente_adicional = base_segundo_turno - base_admitida
  ```

  O acumulador diário deve refletir essa base admitida. Gravar conjuntamente os minutos líquidos e o instante correspondente pelo escritor existente, preservando o trabalhado e o noturno integral. (`app/ponto/motor_calculo_v2.py:1976-1992`, `:3676-3701`; `app/docs/LEIS.md:117`)

A autorização continua sendo do dia pago. A recusa conserva o efeito financeiro do padrão, com ciência registrada. (`app/ponto/portas/he.py:214-223`; `app/docs/LEIS.md:117`)

### Caminho existente da pendência

1. Relato do motor em `dias_cadastro_x_realidade`. (`app/ponto/motor_calculo_v2.py:1839-1856`, `:3013`)
2. Tradução por `pontas_do_relato` e publicação em `he_fora_da_janela` no espelho. (`app/ponto/janela_he.py:313-328`; `app/ponto/services/espelho.py:760-762`, `:810`)
3. Retrato lavrado, Gestão de HE e portão do export. (`app/ponto/services/he_pendente_lavrado.py:98-115`; `app/ponto/services/gestao_he.py:9`; `app/folha/porta_export.py:190-201`)

**O escopo ainda é insuficiente.** O leitor atual rejeita uma segunda pendência do mesmo sentido, exige célula `missing` e igualdade do marco. Portanto, publicar o excedente adicional pelo motor pode deixá-lo invisível. É necessário completar o aval para `pontas_do_relato`, especialmente suas guardas de publicação e deduplicação, garantindo a leitura do excedente efetivamente decidido pelo motor. (`app/ponto/janela_he.py:356-410`; `CLAUDE.md:14-16`, `:31-32`)

### Invariantes

- **Feriado** — preservar a classificação pelo ciclo, a dobra cabível e o tratamento do feriado previsto. (`app/docs/LEIS.md:117`, `:120`; `app/ponto/motor_calculo_v2.py:3646-3674`)
- **Suprimido** — conservar `_limite_com_suprimido`, devolvendo ao limite somente o intervalo indenizado que o previsto descontou. Conferir também o leitor que recalcula a intra pela base. (`app/ponto/motor_calculo_v2.py:2018-2056`; `app/ponto/calculador/periodo.py:759-771`)
- **Tolerância** — manter os 10 minutos diários para a HE pagável, com pagamento integral quando ultrapassados. (`app/ponto/motor_calculo_v2.py:3704-3715`)
- **Banco semanal** — preservar a fórmula das 44h, a proporcionalidade pelo vínculo e a exclusão das extras pagas. O excedente pendente também precisa sair da base que alimenta o banco. (`app/ponto/motor_calculo_v2.py:3734-3749`)
- **Saída desligada e Partido** — preservar o contrato cadastral da saída desligada e respeitar a delimitação literal do aval ao Comercial. (`app/ponto/motor_calculo_v2.py:1922-1929`; `x_1_aval.txt:2`, anexo fornecido)

## 2. INTERVALO-PRE-ASSINALADO-CONTRATO

**Desconto parcial: verde.** A L-032 determina o desconto do intervalo cadastrado. O corte posterior limita esse desconto à pausa que a pessoa teve possibilidade de usufruir. A L-031 mantém a distinção entre pausa pré-assinalada sem batida e pausa efetivamente batida a menor. (`app/docs/LEIS.md:79-82`; `app/docs/CORTES.md:708`)

No col1023, pelo dado fornecido, são 500 minutos de presença, menos 20 de pausa alcançada, resultando em 480 trabalhados e 40 excedentes sobre os 440 previstos. (`x_2_relato_topo.txt:4`, anexo fornecido)

**Os 40 minutos já nascem pendentes pela regra normal? Não.** A janela atual identifica antecipação da entrada e prorrogação da saída. O excedente líquido decorrente exclusivamente da pausa parcialmente alcançada pode existir inteiramente dentro dos marcos. O código da janela não publica pendência por essa diferença de duração. (`app/ponto/janela_he.py:282-295`; `app/ponto/motor_calculo_v2.py:3701-3715`)

Há ainda uma delimitação expressa da obra INTERVALO **sem HE por jornada**. Para cumprir integralmente a decisão nova, precisa ficar explícito o encaixe dessa pendência no escopo autorizado. (`app/docs/CORTES.md:702`; `app/docs/BACKLOG.md:2903`)

**Lista existente do admin:** Cadastro x Realidade, assinatura **C12**, alimentada por `resultado.dias_cadastro_x_realidade`, pela lavra `cxr_na_lista` e pelo juiz de dono existente. É o destino dos cadastros de pausa que ultrapassam o fim da própria escala. (`app/docs/LEIS.md:124`; `app/ponto/services/cxr_na_lista.py:7-18`; `app/escala/services/cadastro_realidade.py:129-134`, `:447-466`)

## Lastro

- Col988: 196 + 276 = **472 minutos**, conforme o relato fornecido. (`x_2_relato_topo.txt:3`, anexo fornecido)
- Quantos dos 45 colaboradores têm pausa cadastrada além do fim da própria escala: [nao verificado].
- Resultado da cura, impacto definitivo na frota e publicação efetiva das pendências: [nao verificado].

O próximo passo é complementar o alcance da publicação, escrever os REDs pela regra e medir o impacto antes do pouso com opus final. (`CLAUDE.md:22-23`, `:31-32`, `:162-174`; `x_1_aval.txt:2`, anexo fornecido) [nao verificado]

## 18/12 10:07 · sessao bb20d3a64e33 · DESLIGADO-PORTA-DO-CHAMADO · leitura · origem=Code

RESUMO: achado 1 | proximo: rodar a sonda na sombra isolada [nao verificado] | onde: app/colaboradores/services/desligamento.py:57

```python
"""
CASO-DE-ORIGEM — DESLIGADO-PORTA-DO-CHAMADO
Arvore 16eb92d15b7424a165f3f9ccbe6592b084cdb741.

Executar em processo exclusivo da sombra, com a arvore acima montada
somente para leitura. Referencia do envelope: bin/sombra.sh:183-191.
O isolamento efetivo de rede externa e precondicao [nao verificado].

A PORTA REAL:
    colaboradores.services.desligamento._efetivar
    app/colaboradores/services/desligamento.py:208-271

ACHADO:
    executar_desligamento consulta julgar_desligamento, que recusa
    cadastro ja desligado. A sonda chama o executor real da liquidacao,
    reproduzindo a aquisicao de travas da entrada publica.
    app/colaboradores/services/desligamento.py:57-62,157-185

MIGRATION 0061:
    A via 'desligamento' tem 12 caracteres. A coluna anterior admite 24.
    A 0061 acrescenta uma choice, conservando o tamanho.
    app/chamados/migrations/0051_decisao_pergunta.py:109-113
    app/chamados/migrations/0061_via_desligamento.py:7-36

    Os indices unicos parciais anteriores excluem duplicata e
    motivo_retratado. A nova via cabe no schema previsto.
    app/chamados/migrations/0053_pergunta_unica_por_familia.py:27-66

    Portanto, nenhuma migration e necessaria para este ensaio.
    A sonda confere a coluna e os CHECKs efetivamente instalados.
    Schema instalado na sombra [nao verificado].

LIMITES DA PROVA:
    - Os IDs dos 4 donos e 31 chamados historicos nao vieram no x_4.
      A identidade individual com a foto de novembro [nao verificado].
    - O juiz atual e a passagem do tempo podem alterar a selecao C5.
      app/chamados/juizes.py:1633-1652
    - Zero candidatos atuais significa caso de origem nao exercitado.
    - A sonda exercita o executor interno da liquidacao.
      Um novo POST de desligamento de pessoa ja desligada continua
      recusado pelo juiz. app/colaboradores/services/desligamento.py:57-62
    - Reabertura humana assinada, corrida entre transacoes, efeitos
      pos-commit, toda a frota e producao [nao verificado]. [nao verificado]
    - Contagens iguais demonstram igualdade da quantidade de linhas.
      A igualdade integral do conteudo de todas as tabelas
      [nao verificado]. A sonda verifica tambem o estado dos fios
      exercitados e as sequencias depois do rollback.
    - O comportamento transacional de ALTER SEQUENCE RESTART sera
      conferido na propria execucao [nao verificado].

A sonda inteira ainda nao foi executada [nao verificado].
"""

import sys

sys.dont_write_bytecode = True

import json
import logging
import os
from collections import Counter, defaultdict
from contextlib import contextmanager, redirect_stdout, redirect_stderr
from datetime import date
from functools import lru_cache
from html.parser import HTMLParser
from types import SimpleNamespace

from django.conf import settings
from django.db import connection, transaction


NV = "[nao verificado]"
OUT = sys.stdout

EMPRESA_ID = 2
MES, ANO = 11, 2026
HIST_DONOS, HIST_CHAMADOS = 4, 31  # x_4_caso.txt:1
SCHEMAS = ("public", "juliani")


class FalhaDaSonda(BaseException):
    pass


def exigir(condicao, mensagem):
    if not condicao:
        raise FalhaDaSonda(mensagem)


def emitir(evento, **dados):
    print(
        evento,
        json.dumps(dados, ensure_ascii=False, sort_keys=True, default=str),
        file=OUT,
        flush=True,
    )


class SaidaLivreProibida:
    def write(self, texto):
        if texto.strip():
            raise FalhaDaSonda("saida livre interceptada")
        return len(texto)

    def flush(self):
        pass


class ErroSemDadosPessoais:
    def __enter__(self):
        return self

    def __exit__(self, tipo, erro, quadro):
        if tipo is None:
            return False

        if isinstance(erro, FalhaDaSonda):
            raise SystemExit(f"PAREI: {erro}") from None

        while quadro.tb_next is not None:
            quadro = quadro.tb_next

        arquivo = quadro.tb_frame.f_code.co_filename
        raise SystemExit(
            f"PAREI: {tipo.__name__} em "
            f"{os.path.basename(arquivo)}:{quadro.tb_lineno}"
        ) from None


@contextmanager
def vigiar_logs():
    # Envelope S1. Erros best-effort tambem derrubam a sonda.
    # app/core/observ.py:73-94
    anterior = logging.getLogRecordFactory()
    avisos = Counter()

    def fabrica(*args, **kwargs):
        r = anterior(*args, **kwargs)
        if r.exc_info or r.levelno >= logging.ERROR:
            raise FalhaDaSonda(f"erro registrado em {r.filename}:{r.lineno}")

        if (
            r.name == "chamados.materializacao"
            and isinstance(r.args, tuple)
            and r.args
            and r.args[0] == "tipo_marco_divergente"
        ):
            avisos["tipo_marco_divergente"] += 1

        r.levelno = logging.NOTSET - 1
        return r

    logging.setLogRecordFactory(fabrica)
    try:
        yield
    finally:
        logging.setLogRecordFactory(anterior)
        emitir("AVISOS", contagens=dict(avisos))


def guardas():
    # Guardas do x_1. Settings literais da sombra:
    # app/config/settings/sombra.py:49-60
    exigir(
        getattr(settings, "HASNER_SOMBRA", False) is True,
        "HASNER_SOMBRA ausente",
    )
    exigir(
        settings.SETTINGS_MODULE == "config.settings.sombra",
        "settings fora da sombra",
    )
    db = connection.settings_dict
    exigir(
        (db.get("NAME"), db.get("HOST")) == ("sombra", "sombra_db"),
        "conexao fora da sombra",
    )
    exigir(
        set(settings.DATABASES) == {"default"},
        "alias adicional de banco",
    )
    exigir(
        not connection.in_atomic_block and connection.get_autocommit(),
        "a sonda exige transacao propria",
    )

    with connection.cursor() as cur:
        cur.execute("SELECT current_database()")
        exigir(cur.fetchone() == ("sombra",), "banco efetivo incorreto")

    # O DB ja esta conectado. Impede novas conexoes de rede pelo Python.
    # O isolamento de rede do processo continua sendo precondicao.
    def guardar_rede(evento, argumentos):
        if evento in {
            "socket.connect",
            "socket.getaddrinfo",
            "socket.gethostbyname",
            "socket.gethostbyname_ex",
            "socket.gethostbyaddr",
            "socket.sendto",
            "socket.sendmsg",
            "subprocess.Popen",
            "os.system",
        }:
            raise FalhaDaSonda("tentativa de comunicacao externa")

    sys.addaudithook(guardar_rede)


with ErroSemDadosPessoais(), vigiar_logs():
    guardas()

    with redirect_stdout(SaidaLivreProibida()), redirect_stderr(
        SaidaLivreProibida()
    ):
        from django.contrib.auth.models import User
        from django.db.models import Q
        from django.db.migrations.recorder import MigrationRecorder
        from django.template import Context, engines
        from django.utils import timezone
        from django_tenants.utils import schema_context

        from api.login_helpers import is_admin_user
        from chamados.catalogo.motor import (
            COBRANCA,
            ENCERRADOS,
            NAO_FECHADOS,
            TERMINAIS,
            VIAS_ENCERRAMENTO,
            VIA_CASCADE,
            VIA_SISTEMA,
            VIVOS,
            decidir,
        )
        from chamados.juizes import (
            competencia_do_chamado,
            pergunta_respondida,
            pergunta_viva,
            perguntas_vivas_de,
        )
        from chamados.models import (
            ChamadoColaborador,
            DecisaoPergunta,
            DisputaSupervisao,
            FollowupChamado,
            PerguntaDisputa,
            motivo_implausivel_validacao,
        )
        from chamados.services.acoes_chamado import montar_contexto_detalhe
        from chamados.services.disputa_emissao import (
            criar_ou_atualizar_disputa,
            fecho_do_repasse,
        )
        from chamados.services.fio import (
            chamado_que_lista,
            contexto_parcial_fio,
            disputas_do_chamado_em_lote,
            espera_o_texto_do_colaborador,
            montar_chamados_fio,
        )
        from chamados.services.materializacao import (
            _data_em_disputa,
            estado_aplicacao_pergunta,
            espera_declarado_x_gravado,
        )
        from chamados.services.pergunta_no_app import consulta_do_app
        from chamados.services.tarefa_do_dia import (
            aguarda_admin_pela_tarefa,
            exigencia_das_perguntas,
        )
        from chamados.services.trava_do_colaborador import (
            donos_relidos_sob_a_trava,
        )
        from chamados.services.validacao import (
            _e_aceite_de_folga,
            _resposta_de_hora,
            entrega_que_barra_a_validacao,
            fila_validar_classificada,
        )
        from chamados.services.verbos import particionar_verbos
        from chamados.utils import pode_agir_chamado, pode_agir_departamento
        from chamados.views import _is_gestor
        from chamados.views_cobrar import _pode_validar_lote
        from colaboradores.mixins import tem_acao
        from colaboradores.models import Colaborador, Empresa, HistoricoVinculo
        from colaboradores.services.desligamento import (
            _efetivar,
            esta_desligado,
            universo_da_liquidacao,
        )
        from core.models import LogAuditoria
        from ponto.janelas import janela_fechamento
        from ponto.services.declarar_dia import (
            checar_declaracao,
            o_dia_ja_e_folga,
        )

        AGORA = timezone.now()
        HOJE = timezone.localdate(AGORA)
        VIA = PerguntaDisputa.VIA_DESLIGAMENTO

        VERBOS = {
            "validar_pergunta",
            "recusar_pergunta",
            "corrigir_resposta",
        }

        # --------------------------------------------------------------
        # C5 da S1 — mesmos leitores e testemunhas de acao do DP.
        # app/chamados/catalogo/motor.py:26-33
        # app/chamados/juizes.py:2689
        # app/chamados/models.py:426,462
        # --------------------------------------------------------------

        class Forms(HTMLParser):
            def __init__(self, html):
                super().__init__()
                self.forms = []
                self.locais = set()
                self.form = None
                self.feed(html)
                self.close()

            def handle_starttag(self, tag, attrs):
                a = dict(attrs)
                prefixo, _, ref = (a.get("id") or "").partition("-")
                if prefixo == "pergunta" and ref.isdecimal():
                    self.locais.add(int(ref))

                if tag == "form":
                    self.form = {}
                elif (
                    tag == "input"
                    and self.form is not None
                    and a.get("type") == "hidden"
                    and a.get("name") in {
                        "acao",
                        "chamado_id",
                        "pergunta_id",
                        "confirmar_implausivel",
                    }
                ):
                    self.form[a["name"]] = a.get("value", "")

            def handle_endtag(self, tag):
                if tag == "form" and self.form is not None:
                    if self.form.get("acao") in VERBOS:
                        self.forms.append(self.form)
                    self.form = None


        @lru_cache(maxsize=None)
        def card(pk):
            return ChamadoColaborador.objects.select_related(
                "colaborador__empresa"
            ).filter(pk=pk).first()


        def validar_em_leitura(p, confirma):
            # Predicado literal do x_1.
            # app/chamados/services/validacao.py:218-234,755-784
            if (
                not p.respondida
                or DecisaoPergunta.composta(p).validada_em is not None
            ):
                return False

            if not confirma and motivo_implausivel_validacao(p):
                return False

            if _e_aceite_de_folga(p):
                dia, colab = p.data_evento, p.disputa.colaborador
                return bool(dia and (
                    o_dia_ja_e_folga(colab, dia)
                    or checar_declaracao(
                        colaborador=colab, dias=[dia], tipo="folga"
                    )["aceitos"]
                ))

            if entrega_que_barra_a_validacao(p):
                return False

            if _resposta_de_hora(p):
                if espera_declarado_x_gravado(p):
                    return False
                aplicacao = estado_aplicacao_pergunta(p.disputa, p) or {}
                return aplicacao.get("estado") in (
                    "aplicavel", "ja_satisfeita", "aplicada", [nao verificado]
                )

            if p.tipo_resposta == "data_hora" and _data_em_disputa(p):
                return False

            return True


        class PortasDP:
            """
            Reducao do PortasGestor da S1 para sua testemunha de acao.
            Conserva formularios, RBAC, inline, lote e colisao GLPI.
            app/chamados/services/fio.py:161,697
            app/chamados/services/acoes_chamado.py:341
            app/chamados/views_cobrar.py:356
            """

            def __init__(self, user, verbos):
                self.user = user
                self.req = SimpleNamespace(user=user, GET={})
                self.pode_inline = tem_acao(user, "gerir_chamados")
                self.verbos = verbos
                self.lote = (
                    set(fila_validar_classificada()["refs_lote"])
                    if _pode_validar_lote(self.req) is None else set()
                )
                e = engines["django"].engine
                self.tf = e.get_template("chamados/partials/modal_fio.html")
                self.tl = e.get_template("chamados/partials/_pergunta_card.html")

            @lru_cache(maxsize=None)
            def modal(self, colab):
                ctx = contexto_parcial_fio(self.req, colab)
                ctx.pop("pode_conferir_data", None)
                ctx["cor_disputas_map"] = (
                    DisputaSupervisao.cor_map_por_colaborador(colab)
                )
                cards = {ch.pk: ch for ch in ctx["chamados"]}
                eleitas = disputas_do_chamado_em_lote(cards)
                forms = defaultdict(list)
                html = self.tf.render(Context(ctx, use_l10n=False))

                for f in Forms(html).forms:
                    pid, cid = int(f["pergunta_id"]), int(f["chamado_id"])
                    forms[pid].append((cards[cid], eleitas.get(cid), f))

                return forms

            @lru_cache(maxsize=None)
            def local(self, pk):
                ch = card(pk)
                if ch is None or ch.ticket_id_glpi is not None:
                    return set(), defaultdict(list)

                ctx = montar_contexto_detalhe(self.req, ch, True, ())
                visiveis, forms = set(), defaultdict(list)

                for p in ctx["perguntas_disputa"]:
                    html = self.tl.render(
                        Context({**ctx, "perg": p}, use_l10n=False)
                    )
                    tela = Forms(html)
                    visiveis.update(tela.locais)
                    for f in tela.forms:
                        forms[int(f["pergunta_id"])].append(f)

                return visiveis, forms

            @lru_cache(maxsize=None)
            def inline(self, pk):
                ch = card(pk)
                if not (
                    self.pode_inline
                    and self.verbos.get(pk) == "validar"
                    and pode_agir_chamado(self.user, ch)
                ):
                    return set()

                d = disputas_do_chamado_em_lote([pk]).get(pk)
                if d is None or d.colaborador_id != ch.colaborador_id:
                    return set()

                return {p.pk for p in perguntas_vivas_de(d) if p.respondida}

            def tem_acao(self, p, ch):
                pid, d = p.pk, p.disputa
                ancora = chamado_que_lista(p)
                pks = {d.chamado_id, ancora, ch.pk} - {None}
                cards = [card(pk) for pk in sorted(pks)]
                colabs = {d.colaborador_id: d.colaborador}
                acoes = []

                for c in cards:
                    colabs[c.colaborador_id] = c.colaborador
                    if c.ticket_id_glpi is not None:
                        alvo = card(c.ticket_id_glpi)
                        if (
                            alvo is not None
                            and alvo.ticket_id_glpi is None
                            and pid in self.local(alvo.pk)[0]
                        ):
                            pks.add(alvo.pk)

                def aceito(f, c, canal, eleita=None):
                    if c.pk != ancora or not pode_agir_chamado(self.user, c):
                        return False
                    if canal == "local" and not d.aberta:
                        return False

                    acao = f["acao"]
                    if acao == "validar_pergunta":
                        if canal == "fio" and (
                            c.colaborador_id != d.colaborador_id
                            or (
                                not d.aberta
                                and not pergunta_viva(p, hoje=HOJE)
                            )
                        ):
                            return False
                        return validar_em_leitura(
                            p, f.get("confirmar_implausivel") == "1"
                        )

                    if not d.aberta or (canal == "fio" and eleita is None):
                        return False
                    if DecisaoPergunta.composta(p).validada_em is not None:
                        return False
                    if acao == "recusar_pergunta":
                        return p.respondida and not p.fora_do_fato()
                    return p.tipo_resposta == "hora"

                for pk in sorted(pks):
                    for f in self.local(pk)[1].get(pid, ()):
                        acoes.append(aceito(f, card(pk), "local"))
                    acoes.append(
                        pid in self.inline(pk)
                        and validar_em_leitura(p, False)
                    )

                for colab in colabs.values():
                    for c, eleita, f in self.modal(colab).get(pid, ()):
                        acoes.append(aceito(f, c, "fio", eleita))

                acoes.append(pid in self.lote and validar_em_leitura(p, False))
                return any(acoes)


        @lru_cache(maxsize=None)
        def portas_colab(colab):
            # Predicado literal do x_1.
            # app/chamados/services/pergunta_no_app.py:70
            # app/chamados/services/tarefa_do_dia.py:504,525
            # app/chamados/services/fio.py:448
            pendentes = consulta_do_app(colab, agora=AGORA)["pendentes"]
            exigencias = exigencia_das_perguntas(pendentes, AGORA)
            app = set()

            for p in pendentes:
                razao, acoes = exigencias[p.pk]
                if not aguarda_admin_pela_tarefa(
                    razao, acoes, conservado=p.estado == p.RESPONDIDA
                ):
                    app.add(p.pk)

            web = {
                p.pk
                for c in montar_chamados_fio(colab, so_janela=True)
                for p in c.perguntas_disputa
                if p.viva
            }

            user = colab.usuario
            conta_ativa = bool(user and user.is_active)
            app_login = bool(
                conta_ativa
                and colab.situacao == "ativo"
                and colab.empresa.a

[truncado em 20000 de 56217 caracteres]

## 18/12 10:01 · sessao 6090b977c8bf · - · - · origem=Ronald (tmux)

O predicado C5 pode ser repetido com os mesmos leitores da S1, incluindo RBAC da conta DP 654, formulários efetivamente renderizados, validação seca, ações inline/lote e disponibilidade app/web. A versão compacta equivalente foi encaminhada ao agente principal. `app/chamados/services/fio.py:697`, `app/chamados/services/acoes_chamado.py:341`, `app/chamados/views_cobrar.py:356`.

A seleção deve preservar inclusive chamados sem dia conhecido. A competência trancada pode alterar o total observado hoje, pois exclui perguntas vivas antes da avaliação da resposta. `app/chamados/juizes.py:2689`, `app/chamados/juizes.py:1633`, `app/chamados/models.py:426`.

O resultado histórico de 4/31 não identifica os colaboradores e chamados individualmente. A correspondência histórica individual permanece [nao verificado]. A ausência de candidatos atuais exige informar que o caso não foi exercitado.

## 18/12 10:01 · sessao 62bafff08c85 · - · - · origem=Ronald (tmux)

- `ChamadoColaborador.criar(...)` recusa com `None` e `ChamadoColaborador.abrir(...)` com `(None, False)`, ambos registrando `nascimento_desligado_recusado` com porta e módulo. `app/chamados/models.py:1157`, `app/chamados/models.py:998`, `app/chamados/services/trilha_reabertura.py:18`.
- `ch.reabrir()` recusa com `False`. `ch.recusa_da_reabertura()[0]` fundamenta a recusa como `desligado`. `app/chamados/models.py:1438`, `app/chamados/models.py:1468`.
- `criar_ou_atualizar_disputa(dono, ['saida_sem_entrada'], {'data_evento': dia.isoformat()})` recusa com `None`. `app/chamados/services/disputa_emissao.py:684`, `app/chamados/services/disputa_emissao.py:700`, `app/chamados/tests/test_desligado_porta_do_chamado.py:207`.
- A liquidação efetiva ocorre em `_efetivar`, enquanto a porta pública recusa o desligado existente. A liquidação também registra histórico e programa notificação com `on_commit`. `app/colaboradores/services/desligamento.py:57`, `app/colaboradores/services/desligamento.py:208`, `app/colaboradores/services/desligamento.py:267`.
- Contagem igual após rollback não certifica preservação das sequências PostgreSQL. Para impedir seu avanço persistente, é necessário proteger previamente as sequências com reinício transacional ou declarar essa limitação. [nao verificado]

## 18/12 10:01 · sessao 2141c70f8f9a · - · - · origem=Ronald (tmux)

A via `desligamento` cabe no schema previsto antes da 0061. Tem 12 caracteres, enquanto a coluna já comportava 24. A 0061 acrescenta apenas uma opção em `choices`, mantendo tamanho e demais parâmetros. Nenhuma migração cria CHECK enumerando essas opções. Os índices únicos existentes preservam sua condição de incidência. `app/chamados/migrations/0051_decisao_pergunta.py:109-113`, `app/chamados/migrations/0061_via_desligamento.py:7-36`, `app/chamados/migrations/0053_pergunta_unica_por_familia.py:27-33,55-66`.

O schema efetivamente instalado na sombra permanece [nao verificado]. A sonda deve inspecioná-lo e deixar qualquer incompatibilidade falhar alto. A migration 0061 pode permanecer pendente.

A porta pública `executar_desligamento` recusa quem já consta desligado. Para exercitá-la nesses donos, a alteração preparatória de situação deve ficar no mesmo rollback e ser explicitada. `app/colaboradores/services/desligamento.py:57-62,137-185`.

A trilha gera inserções e pode consumir sequências. Contagens iguais demonstram a restauração da quantidade de linhas, enquanto a restauração de sequências exige verificação adicional [nao verificado]. `app/colaboradores/services/desligamento.py:260-269`, `app/core/observ.py:137-153`.

## 18/12 09:52 · sessao bdab669498ac · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

RESUMO: achado 2 | proximo: validar RED, cura e mutantes | onde: app/ponto/motor_calculo_v2.py:745

Cura e testes entregues em arquivos separados. [nao verificado]

- [D9](ponto/motor_calculo_v2.py:745) — prevalece o dia da ata aceita, inclusive com mapa vazio.
- [D10](ponto/motor_calculo_v2.py:2157) — exige a fonte `janela declarada`.
- [D11](ponto/tests/test_intervalo_pre_assinalado.py:1040) — testa desconto parcial de 30 minutos e o controle com entrada já julgada.

O [r.md](r.md:28) contém os gabaritos e os cinco mutantes em blocos diff aplicáveis.

Em D11, a ata é produzida e lavrada pelas funções reais sobre colunas previamente atribuídas. O reconhecimento automático desse caso pela grade está [nao verificado].

Sintaxe e hunks conferidos em memória. Execução dos REDs, suíte e morte dos mutantes [nao verificado]. [nao verificado]

## 18/12 09:51 · sessao 4e2ab1e019e0 · O156 · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 3 | proximo: Code conferir os mutantes c2 e fechar O156 | onde: app/ponto/tests/test_razao_sobra_c11_sem_banco.py:368

## BLOQUEIO — 0

**1. Corte (c) cumprido.** A coluna e o total usam `_minutos_inteiros` sobre o mesmo `pago_h`. O acumulado é inteiro e sua formatação final é feita por `divmod`, sem novo arredondamento. A projeção anterior em duas casas permanece. `app/ponto/services/espelho.py:849`, `app/relatorios/pdf_espelho.py:327-348,618,692,703`

O badge conserva sua fonte, as rubricas conservam seus valores e o TXT continua lendo o fechamento. `app/relatorios/pdf_espelho.py:448,457-470,628-632`, `app/folha/export.py:419-464,828-846`

**2. Origem única preservada.** `folga_paga_do_dia` centraliza a folga trabalhada e a folga-feriado. `pago_do_dia` conserva inclusive a ordem original das somas. `app/ponto/services/dia_pago.py:913-953`

| Leitor | Verificação |
|---|---|
| Tela | Mesmas rubricas e resumo. `app/templates/ponto/espelho.html:39-55,290-314` |
| App | Mesma derivação por `horas_do_dia`. `app/ponto/services/espelho.py:134-139` |
| Ficha | Mesmo resumo. `app/colaboradores/services/ficha.py:200-210` |
| Rescisão | Mesmo coletor. `app/folha/services/rescisao.py:104-124` |
| Lote e avulso | Ambos chegam ao construtor alterado. `app/relatorios/services.py:72,110,267-282`, `app/relatorios/pdf_espelho.py:793,845` |

Os contadores `diff_pdf_x_espelho`, `pdf_x_espelho_divergentes` e `selo_leitores_no_mesmo_numero` operam sobre os dados coletados. As novas linhas existem exclusivamente no desenho da tabela. `app/relatorios/management/commands/diff_pdf_x_espelho.py:85-108`, `app/relatorios/management/commands/pdf_x_espelho_divergentes.py:76-104`, `app/folha/porta_export.py:547-564`

**3. Bordas.**

| Caso | Resultado |
|---|---|
| `pago_h=0` | Travessão e contribuição zero. `app/relatorios/pdf_espelho.py:342,618` |
| Sem lavratura | Travessão e contribuição zero. `app/ponto/services/dia_pago.py:949-952` |
| Somente HE, sem parcela de trabalho | Rubrica HE preservada, contribuição zero. `app/ponto/services/dia_pago.py:907-923,951-953` |
| Cartão sem dias | Conserva a mensagem anterior. `app/relatorios/pdf_espelho.py:695-696` |
| SPAN com rubricas vazias | Quantidade correta de células, última coluna livre para o valor. `app/relatorios/pdf_espelho.py:706,743` |
| Paginação | Cabeçalho repetido e SPAN horizontal. `app/relatorios/pdf_espelho.py:715,743` |

Renderização efetiva de cartão longo com os dois totais atravessando uma quebra de página e o acento em Helvetica-Bold [nao verificado].

**4. Arredondamento da folga.** Com horas normais não negativas, a parcela jamais ultrapassa o total. As duas conversões são monotônicas. Os ramos do motor limitam os minutos trabalhados a zero como mínimo. `app/ponto/services/dia_pago.py:923,953`, `app/ponto/motor_calculo_v2.py:3093,3205,3550`, `app/relatorios/pdf_espelho.py:327-330`

Contraexemplo sintético com normais negativas: −0,01 h de normais mais 1,00 h de folga resulta em 59 minutos trabalhados e 60 minutos de folga. O modelo admite esses valores numericamente. Ocorrência em lavratura legítima ou histórica [nao verificado]. `app/ponto/models.py:331-338,389-394`

**5. RED e c2.** A exigência anterior de quantidade de linhas foi fortalecida. A c2 exige todas as datas publicadas, na ordem, e exatamente uma linha final de total nesse cenário. Duplicar um dia ou omitir o total viola as asserções. `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:364-370`

Os esperados correspondem ao corte, incluindo 153h58, 13h30, 15h45 e 0h02. A fixture de col37 declara expressamente sua natureza sintética e exercita a tabela real. `app/docs/BACKLOG.md:1605`, `app/relatorios/tests/test_janela_exata.py:21-24,80-105`, `app/relatorios/tests/test_pdf_linha_do_dia_e_o_pago.py:191-242`

O anexo x_9 registra 906 testes na candidata com rc=0 e cinco falhas no RED. Os cinco testes possuem asserções capazes de detectar a ausência da cura. Tracebacks exatos e execução efetiva dos mutantes c2 [nao verificado]. [nao verificado]

**6. Escrita e guarda.** A cura acrescenta derivação, projeção e apresentação em memória. A leitura do fechamento continua com `somente_leitura=True`. A emissão conserva seu registro de auditoria preexistente. `app/ponto/services/dia_pago.py:913-953`, `app/ponto/services/espelho.py:798-851`, `app/ponto/services/fechamento.py:2135-2143`, `app/relatorios/pdf_base.py:92-103`

## FILA — 3

1. **Divergência de origem entre coluna e badge.** A O156 resolve a soma apresentada. A causa da divergência monetária continua pendente, conforme o corte. `app/docs/BACKLOG.md:1605`

2. **Diferença preexistente entre leitores.** O detalhe HTML exibe `rubricas.trabalhadas`, enquanto o PDF usa `pago_h` e o app possui sua regra de apresentação para ausência de lavratura. A O156 preserva esses comportamentos. `app/templates/ponto/espelho.html:296-298`, `app/relatorios/pdf_espelho.py:692`, `app/ponto/services/espelho.py:134-139`

3. **Extrator de teste admite chaves de total.** `linhas_do_pdf` pode incluir as chaves `Total` e `Folga`. Seus consumidores atuais consultam datas específicas, portanto não identifiquei regressão nas verificações. `app/ponto/tests/test_razao_sobra_leitores.py:121-129,203-210`

**Limite da verificação:** a cópia contém as alterações examinadas. A autenticação independente do hash Git e o estado da produção ficam [nao verificado].

## 18/12 09:47 · sessao 7c0195f5b2d6 · O317 · construtor · origem=Code

RESUMO: achado 1 | proximo: certificar R14-R18 e os quatro mutantes | onde: app/ponto/services/fechamento.py:2233

## Cura entregue

- D1–D2. O mapa nasce também na competência aberta e recebe a prova produzida pelo escritor no pós-commit. `app/chamados/services/passivo_validado.py:536` · `app/ponto/services/fechamento.py:2239`
- D3. A reutilização exige a conferência dos insumos sob trava. A publicação continua condicionada à lavra completa. `app/ponto/services/fechamento.py:636,1554,2234`
- D4. O mapa permanece restrito ao ato, com restauração dos atributos ao sair do contexto. `app/ponto/registro_batida.py:255-264`
- D5. Renomeação para `lavras_do_ato`, incluindo os repasses da célula, da REGEN e o teste correspondente. `app/ponto/portas/celula.py:1400` · `app/ponto/portas/regen_exportada.py:211` · `app/chamados/tests/test_dia_batida_c1.py:110`

LEI-AKITA: origem=app/chamados/services/passivo_validado.py:536, testemunha=app/ponto/services/fechamento.py:1554, RED=app/chamados/tests/test_o317_b1_lavra_unica.py:747-868, quem-mais-le=app/ponto/registro_batida.py:274 e app/ponto/services/fechamento.py:2234, juizes novos=0, padrao=Single Writer Principle (app/docs/GLOSSARIO.md:12).

## RED-CERTO

| RED | Expectativa | Onde |
|---|---|---|
| R14 | Uma lavra e mensal igual ao recálculo completo | `test_o317_b1_lavra_unica.py:747` |
| R15 | Segunda tentativa recupera a falha e cobre a terceira batida | `test_o317_b1_lavra_unica.py:763` |
| R16 | Feriado alterado exige nova lavra | `test_o317_b1_lavra_unica.py:786` |
| R17 | Uma lavra por ato e nova lavra fora dele | `test_o317_b1_lavra_unica.py:819` |
| R18 | Uma lavra por competência, inclusive compartilhando o mapa | `test_o317_b1_lavra_unica.py:840` |

Sintaxe Python e `git diff --check` conferidos. Os quatro patches passaram em `git apply --check`. Suite, RED e morte efetiva dos mutantes [nao verificado]. [nao verificado]

## Mutantes

**b11_mapa_so_exportada** — R14 deve falhar por duas lavras efetivas. `app/chamados/tests/test_o317_b1_lavra_unica.py:755`

```diff
--- a/app/chamados/services/passivo_validado.py
+++ b/app/chamados/services/passivo_validado.py
@@ -533,7 +533,7 @@
 
     dias_do_par = _dias_do_par(itens)
     titulares = [p.disputa.colaborador for _dia, grupo in dias_do_par for p, _ts, _ in grupo]
-    with acompanhar_lavras_do_ato([colab, *titulares], {}):
+    with acompanhar_lavras_do_ato([colab, *titulares] if exportada else (), {}):
         for dia, grupo in dias_do_par:
             _plantar_o_dia(colab, dia, grupo, user, local, disputas, n_por_disputa)
         if not exportada or not local['plantada']:
```

**b11_chave_sem_lavra** — R15 deve falhar porque a publicação indevida impede a segunda tentativa. `app/chamados/tests/test_o317_b1_lavra_unica.py:779`

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -1549,14 +1549,14 @@
                                         falha_lavra = _e_or
                 if falha_lavra is None and not somente_leitura and avisar_dp:
                     pauta = _publicar_movimento_exportado(colab, mes, ano, motivo_exportada, hash_antes, antes)
+            if lavras_completas is not None and not somente_leitura and not falhou_oraculo:
+                janela = (_data_ini, _data_fim)
+                lavras_completas[(colab.empresa_id, colab.pk, mes, ano)] = {
+                    'janela': [d.isoformat() for d in janela],
+                    'feriados': _feriados_da_lavra(janela, _feriados_lote),
+                }
             if falha_lavra is None:
                 processados += 1
-                if lavras_completas is not None and not somente_leitura and not falhou_oraculo:
-                    janela = (_data_ini, _data_fim)
-                    lavras_completas[(colab.empresa_id, colab.pk, mes, ano)] = {
-                        'janela': [d.isoformat() for d in janela],
-                        'feriados': _feriados_da_lavra(janela, _feriados_lote),
-                    }
                 if pauta is not None and pautas_dp is not None:
                     pautas_dp.append({'mes': mes, 'ano': ano, 'pauta_id': pauta.pk})
             elif propagar_falha:
```

**b11_sem_conferencia_insumos** — R16 deve falhar pela ausência da segunda lavra após a alteração do feriado. `app/chamados/tests/test_o317_b1_lavra_unica.py:814`

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -2231,8 +2231,7 @@
                     opcoes = {'pautas_dp': pautas_do_evento} if serializar or pautas_dp is not None else {}
                     if lavras_do_ato is not None:
                         chave_da_lavra = (atual.empresa_id, colaborador_id, _m, _a)
-                        if lavras_do_ato and _insumos_da_lavra_conferem(
-                                atual, _m, _a, lavras_do_ato.get(chave_da_lavra)):
+                        if lavras_do_ato and chave_da_lavra in lavras_do_ato:
                             competencias.add(chave)
                             continue
                         lavras_do_ato.pop(chave_da_lavra, None)
```

**b11_mapa_sobrevive_ato** — R17 deve falhar porque a prova do primeiro ato impede a lavra do segundo. `app/chamados/tests/test_o317_b1_lavra_unica.py:829`

```diff
--- a/app/chamados/services/passivo_validado.py
+++ b/app/chamados/services/passivo_validado.py
@@ -519,7 +519,7 @@
 
 
 def _trabalhar_o_par(colab, mes, ano, itens, exportada, user, local, disputas, n_por_disputa,
-                     causa=None, *, hoje, agora=None):
+                     causa=None, *, hoje, agora=None, lavras_do_ato={}):
     """UM par (colaborador, competencia) dentro de UM atomic: plantio -> regen -> pauta.
 
     Os tres juntos ou nenhum. Consertar o `FechamentoMensal` e deixar a Pauta de fora e a
@@ -533,7 +533,7 @@
 
     dias_do_par = _dias_do_par(itens)
     titulares = [p.disputa.colaborador for _dia, grupo in dias_do_par for p, _ts, _ in grupo]
-    with acompanhar_lavras_do_ato([colab, *titulares], {}):
+    with acompanhar_lavras_do_ato([colab, *titulares], lavras_do_ato):
         for dia, grupo in dias_do_par:
             _plantar_o_dia(colab, dia, grupo, user, local, disputas, n_por_disputa)
         if not exportada or not local['plantada']:
```

Construção entregue na cópia, sem commit e sem execução do Django. Certificação pendente pela sessão. [nao verificado]

## 18/12 09:41 · sessao b31e6915df46 · BACKLOG-LINHAS-FEITAS · censo · origem=Code

RESUMO: achado | feitas 14 | em parte 9 | abertas 1 | proximo: conferir as provas de PRONTO restantes | onde: app/docs/BACKLOG.md:861

| ID | PRONTO escrito na linha | Prova | Veredito | O que falta |
|---|---|---|---|---|
| LEI-DESLIGADO-NAO-TRAVA | Desligado nunca retém, informativo ao DP, contador zero, ativo e afastado preservados. `app/docs/BACKLOG.md:740` | `app/folha/export.py:1386`, `:1405`, `app/folha/tests/test_lei_desligado_nao_trava.py:67`, `:79`. Zero retidos registrado em `app/docs/BACKLOG.md:749`. | FEITA | — |
| RC1-3-FRACAO-14 | Texto exige uma fração de pelo menos 14 dias. `app/docs/BACKLOG.md:771` | `app/templates/ferias/agendar.html:10`, `app/ferias/test_frac5_texto_agendar.py:35`. | FEITA | — |
| LANCAR-AUSENCIA-AFASTA-DESLIGADO | POST recusa desligado. `app/docs/BACKLOG.md:811` | `app/ponto/views.py:2608`, `:2637`. Recusa antes da escrita. | FEITA | — |
| TELA-6X1-NAO-MOSTRA-HORARIOS-POR-DIA | Exibir e gravar horários por dia, inclusive domingo. `app/docs/BACKLOG.md:827` | `app/templates/escala/wizard_tipo_escala.html:234`, `:264`, `:460`, `app/escala/views_wizard.py:108`. | FEITA | — |
| UI-EDITOR-CAL-REPETIR-CONFIRMA | Confirmar substituição de grade preenchida e preservar quebras do modal. `app/docs/BACKLOG.md:862` | `app/templates/escala/folga_calendario_editar.html:131`, `app/templates/core/_dialogo.html:123`. Smoke registrado, `e38d3001c`. | FEITA | — |
| BUG-PAR-F6-EXPORTADO | Caso de teste F6 com FechamentoMensal exportado. `app/docs/BACKLOG.md:861` | A guarda cobre ambos os estados em `app/ponto/janelas.py:102`. O fixture usa aprovado em `app/chamados/tests/test_bug_par_volta.py:223`. | ABERTA | Caso nominal com status exportado. |
| UI-VINCULO-MOSTRA-O-CALENDARIO | Dias do calendário selecionado nos dois meses, link, título e calendário padrão. `app/docs/BACKLOG.md:870` | `app/colaboradores/views.py:311`, `app/templates/colaboradores/partials/painel_vinculo.html:198`, `:205`, `app/colaboradores/tests/test_ui_vinculo_mostra_calendario.py:420`. | EM PARTE | Conclusão do smoke [nao verificado]. |
| AUSENCIA-EFEITO-PELO-ESTADO | Coluna, chips e filtro pelo veredito do registro. `app/docs/BACKLOG.md:857` | `app/ponto/views.py:2271`, `:2334`, `:2420`, `app/ponto/tests/test_ausencia_efeito_pelo_estado.py:135`. | EM PARTE | Mordida do C4(c) ainda apontada na linha. |
| TERMOMETRO-GRAVA-SEM-TRILHA | Trilha do escore com antes/depois, autor, motivo e comentário por avaliação. `app/docs/BACKLOG.md:877` | `app/colaboradores/services/vinculo.py:1102`, `app/escala/regua_defesa.py:763`, `app/escala/tests/test_termometro_grava_com_trilha.py:35`. | EM PARTE | Primeiro efeito real da trilha do termômetro [nao verificado]. |
| JUSTIFICATIVA-ADMIN-FORA-DA-PORTA | JustificativaAdmin somente leitura. `app/docs/BACKLOG.md:953` | `app/ponto/admin.py:19`, `app/core/admin.py:59`, `app/core/tests/test_admin_so_leitura.py:194`. | FEITA | — |
| E4CAL-CARD-LE-NUCLEO | Cards de status leem os rótulos do núcleo. `app/docs/BACKLOG.md:1020` | `app/templates/colaboradores/partials/_calendario_grade.html:176`, `:204`, `app/core/templatetags/hasner_filters.py:14`, `:21`. | FEITA | — |
| GRUPO-1-DATA-SAIDA-ESPERADA | Autoridade do dia, RED com troca de vínculo e investigação da pergunta 51310. `app/docs/BACKLOG.md:1220` | Função antiga eliminada em `app/escala/utils.py:1001`. Chamador delegado em `app/escala/servico_jornada.py:509`. | EM PARTE | RED da troca de vínculo e medida da pergunta 51310 [nao verificado]. |
| FASE-12X36-SEM-PAPEL-DA-ATA | Pareamento pelo juiz do turno para pauta, fila e propositor. `app/docs/BACKLOG.md:1178` | `app/ponto/management/commands/censo_fase_12x36.py:180`, `app/escala/services/fase_12x36.py:225`, `app/chamados/services/fila_por_causa.py:184`, `app/escala/services/propositor.py:493`. | FEITA | — |
| API-NAO-TEM-PORTA-DE-ANEXAR-EM-AUSENCIA-EXISTENTE | Porta de anexar e tratamento dos dois achados vizinhos. `app/docs/BACKLOG.md:1245` | Rota em `app/api/urls.py:83`, guarda e anexação em `app/api/views.py:3081`, `:3111`, instrumentação em `:1885`. | EM PARTE | PWA ainda renderiza a exceção com HTTP 200 (`app/ponto/views.py:2796`, `app/core/respostas.py:190`). Uso pelo APK [nao verificado]. |
| O101 | Motivo obrigatório, trilha estruturada e falha de trilha visível. `app/docs/BACKLOG.md:1427` | `app/colaboradores/views.py:172`, `:191`, `:208`, `app/colaboradores/tests/test_passe_livre_trilha.py:64`. | FEITA | — |
| O12 | Eliminar classificação descartada ou mostrar feriado trabalhado. `app/docs/BACKLOG.md:1442` | `app/relatorios/pdf_espelho.py:256`, `:449`, `:563`, `app/relatorios/cartao_pela_celula.py:165`. | FEITA | — |
| O13 | Batidas e cards pelo juiz, retirar laço próprio, DIFF e smoke. `app/docs/BACKLOG.md:1469` | `app/ponto/services/espelho.py:365`, `:483`, `app/ponto/tests/test_espelho_tela_le_o_juiz_do_dia.py:228`. Selo registrado em `6e4251a6`. | EM PARTE | DIFF conclusivo e smoke [nao verificado]. |
| O14 | App lê dia do turno, DIFF sem perda de batidas e smoke no celular. `app/docs/BACKLOG.md:1470` | `app/api/views.py:1418`, `:1430`, `:1446`. Medida registrada em `099fa332`. | EM PARTE | Smoke no celular explicitamente pendente. |
| O22 | Reverter rejeição com motivo, trilha, preservação do registro e cobertura correta. `app/docs/BACKLOG.md:1478` | `app/ponto/services/ausencia.py:1493`, `:1507`, `app/ponto/urls.py:70`, `app/ponto/tests/test_reverter_rejeicao.py:86`, `:112`. | FEITA | — |
| O25 | Piso pelo cadastro, RED col905 e igualdade de dias previstos com contador zero. `app/docs/BACKLOG.md:1483` | `app/ponto/services/espelho.py:44`, `app/ponto/tests/test_caracterizacao_espelho_unit.py:170`. | EM PARTE | Contador `espelho_x_fechamento_dias` igual a zero e RED completo [nao verificado]. |
| O108 | Alimentação com previstos, vínculos do período, justificadas e suprimidos, DIFF e autorização. `app/docs/BACKLOG.md:1420` | `app/ponto/services/espelho.py:1103`, `:1118`, `:1164`. DIFF completo registrado na linha. | EM PARTE | Autorização final indicada pelo `!` [nao verificado]. |
| O154 | Busca pelo texto exibido, fallback numérico e quatro casos nominais. `app/docs/BACKLOG.md:1603` | `app/escala/views.py:456`, `:463`, `app/escala/tests/test_o154_busca_le_o_que_mostra.py:81`, `:88`, `:95`, `:103`. | FEITA | — |
| O169 | Chamado de cluster fecha exclusivamente pelo lastro. `app/docs/BACKLOG.md:1620` | `app/ponto/services/cluster_espurio.py:76`, `:78`, `app/ponto/tests/test_o169_cluster_nao_fecha_por_idade.py:74`. | FEITA | — |
| UI-PILULAS-QUEBRAM-LINHA | Quebra nas duas fileiras e selo de elementos dentro da célula. `app/docs/BACKLOG.md:1740` | `app/templates/colaboradores/partials/_calendario_grade.html:84`, `:150`, `app/colaboradores/tests/test_ui_pilulas_quebram_linha.py:67`. | FEITA | — |

Histórico independente dos commits do anexo x_3 [nao verificado]. Os hashes usados constam nas respectivas linhas do BACKLOG. [nao verificado]

## 18/12 09:38 · sessao e2479cb28458 · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: bloqueia 2 | proximo: continuar | onde: app/ponto/motor_calculo_v2.py:745

## 0. Caso de origem e medida da sombra

O caso de origem é col868, 14/11, e col934, 15/11. A pausa pré-assinalada de 60 minutos, quando alcançada integralmente e sem batida de intervalo, deve produzir desconto de 60, indenização zero e HE decorrente da ausência de marcação zero. A existência de pausa efetivamente batida nesses dois casos está [nao verificado]. `x_8_caso_de_origem.txt:1`, `app/docs/RELATO-ARQUIVO.md:48548`, `app/docs/LEIS.md:79-82`.

A c63 corrige dois defeitos da c62.

- **Procedência do dia.** Nos 22 dias investigados anteriormente, a entrada estava gravada como S e o mapa não publicava seu dia reconhecido. A c63 passa a publicá-lo, permitindo consultar o cadastro da pausa. `x_5_clausulas.md:11`, `app/ponto/motor_calculo_v2.py:578-592,2069-2114`.
- **Jornada curta fora da pausa.** Uma janela fixa inteiramente fora de uma jornada efetiva de até quatro horas passa a receber o mesmo tratamento da duração declarada, zerando o devido quando não houve pausa batida. `x_4_cura_c63.patch`, `app/ponto/motor_calculo_v2.py:2144-2153,2179`.

A sombra registra **34 colaboradores e 55 dias com diferenças**. Entre as diferenças observadas estão os seguintes casos. `x_3_diff_55_dias.txt:1-20`.

| Evidência | Quantidade | Fonte |
|---|---:|---|
| Aumento de atraso e redução de normais | 12 dias | x_3:5 |
| Aumento de atraso e saída antecipada, redução de normais | 10 dias | x_3:6 |
| Aumento exclusivamente de intrajornada indenizada | 9 dias | x_3:7 |
| Redução exclusivamente de intrajornada indenizada | 5 dias | x_3:9 |

Os dois movimentos de intrajornada são compatíveis com as mudanças de D1 e D3. A atribuição individual da causa de cada um dos 55 dias permanece [nao verificado].

A medida ainda não certifica os dois casos de origem, que não aparecem na relação de diferenças fornecida. A certificação vem dos cenários pela regra. `x_3_diff_55_dias.txt`, `app/docs/LEIS.md:159`.

## Decisão do LAÇO (c)

**DECIDIDO PELA LEI L-001, L-002, L-020 e PARADA 3(c): CONTINUAR | contestavel.**

A passagem de zero para três bloqueios dispara o LAÇO conforme `x_2_laudo_c62.md:1`, `x_1_laudo_c63.md:1` e `CLAUDE.md:212-225`.

A continuação se justifica porque os dois defeitos procedentes admitem correções localizadas na publicação do dia já julgado e no consumo da fonte já classificada do intervalo. `app/ponto/motor_calculo_v2.py:745-749,2144-2153`, `app/ponto/juiz_batida.py:149-150`.

O escopo continua sendo o da INTERVALO sobre a main sem a PAR, conforme o corte REAPONTA-SEM-PAR. A revisão geral da atribuição geométrica pertence à MOTOR-LE-O-TURNO. `app/docs/CORTES.md:688-689`, `app/docs/BACKLOG.md:2131,2538,2901`.

## 1. Bloqueio 1 — procedente

**Alcançável pela porta de produção.** O caminho foi demonstrado estaticamente. Execução do contraexemplo e incidência na frota [nao verificado].

A cadeia é esta.

1. A grade processa os dias em ordem reversa e pode casar as batidas S de 00h e 06h com os marcos exatos de D. `app/escala/utils.py:217-252,617-706,1543,1849-1850`.
2. O cartório produz a ata e o fechamento alimenta seus papéis ao motor. `app/ponto/services/cartorio.py:1365-1376,1607-1609,2181-2186`, `app/ponto/services/fechamento.py:397-418`.
3. O pareador reconhece a entrada, mas pode atribuir o turno à véspera pelo envelope noturno. A c63 publica essa resposta. `app/ponto/turnos.py:292-331,1240-1290`, `app/ponto/motor_calculo_v2.py:578-592`.
4. A substituição pela ata de D conserva o período atribuído a D−1 e acrescenta novamente o par. `app/ponto/motor_calculo_v2.py:745-749`.

### Cura mínima na origem

Para o par **efetivamente aceito pela ata**, prevalece o dia da célula que o reconheceu. A L-020 declara a soberania da célula e a L-087 atribui à ata o papel da batida. O próprio pareador explicita que o dia da célula é o dia do turno. `app/docs/LEIS.md:71,121`, `app/ponto/turnos.py:3100-3103`.

A publicação deve ocorrer após todas as guardas de aceitação e imediatamente antes do filtro de substituição.

- Usar a entrada real não-E encontrada em `por_minuto`.
- Publicar `entrada → dia da célula aceita` no próprio `_dia_juiz_para_marco`, inclusive quando o dicionário está vazio.
- Sobrescrever a publicação geométrica divergente desse instante.

`app/ponto/motor_calculo_v2.py:654-670,729-749`.

A cobertura declarada para dias sem ata aceita e para o partido continua regida pela geometria. `app/ponto/motor_calculo_v2.py:606-631`.

A cura também alcança a entrada ausente do mapa quando a substituição pela ata produz o par reconhecido. `app/ponto/motor_calculo_v2.py:693-749`.

## 2. Bloqueio 2 — procedente

**Alcançável por cadastro real.** A recusa do horário escalar degenerado é insuficiente para provar sua impossibilidade no DNA.

O admin permite cadastrar horários por dia e a flag indenizável. Seu escritor passa pelo `save()` com `full_clean()`. `app/escala/admin.py:8-28`, `app/escala/services/cadastro_tipo.py:376-384`, `app/escala/models.py:920-927`.

A validação geométrica rejeita a igualdade dos horários escalares, mas o HPD exige o par completo e valida seu piso. Com flag True, a exigência de 60 minutos é dispensada. Assim, um HPD 08h–17h com `hii=hfi=12:00` atravessa essas guardas. `app/escala/models.py:594-607,645-670,676-703,758-770`.

O gerador congela esses marcos e o leitor pode produzir simultaneamente `fonte='sem intervalo declarado'` e uma janela de comprimento zero. `app/escala/models.py:335-354`, `app/ponto/management/commands/gerar_celulas.py:88-112`, `app/ponto/juiz_batida.py:149-150,166-173,230-241`.

Ocorrência na frota [nao verificado].

**Condição exata do defeito.**

- Fonte `sem intervalo declarado`.
- `janelas` não vazia.
- Nenhuma interseção positiva com os pares.
- Ausência de pausa batida.
- Total efetivo de até 14.400 segundos.

`app/ponto/motor_calculo_v2.py:2144-2153,2269-2273`.

Para haver perda de indenização, o devido da c62 precisa ser positivo, como no caso de previsto superior a seis horas e flag True. `app/ponto/motor_calculo_v2.py:2042-2050,2063-2068,2179-2182`.

A menor cura consiste em exigir a classificação que a autoridade já entregou.

```python
dia_curto_sem_batida = (
    not tem_batida
    and sum(segundos_por_par) <= 240 * 60
    and (
        por_duracao
        or (fonte == 'janela declarada'
            and janelas
            and not any(janelas_por_par))
    )
)
```

A fonte positiva continua válida quando existe uma segunda pausa de comprimento positivo. `app/ponto/juiz_batida.py:149-150`.

A irregularidade cadastral segue a lista do DP pela L-099. A correção do predicado pertence à candidata porque a regressão nasceu na c63. `app/docs/LEIS.md:124`, `CLAUDE.md:164-180`.

## 3. Bloqueio 3 — retirar dos bloqueios

**É D7 aplicado a um dia que passou a receber cadastro por D1.** [nao verificado]

Para um dia já julgado, a c62 descontava a interseção de 30 minutos do exemplo 12h45–19h, com pausa 12h–13h15. A c63 conserva a mesma operação. Quando a entrada S passa a ter dia publicado, esse mesmo cálculo passa a alcançá-la. `app/ponto/tests/test_intervalo_pre_assinalado.py:726-742`, `app/ponto/motor_calculo_v2.py:578-592,2144-2174,2269-2273`.

A pergunta quantitativa já está integralmente coberta pelo x_6.

| Medida da lacuna | Dias | Colaboradores | Diferença A/B |
|---|---:|---:|---:|
| Recorte suspeito da c62 | 69 | 45 | 2.767 min |
| Somente comp 11 | 34 | 25 | 1.460 min |

Fonte fornecida `x_6_lei_aberta.txt:1`. Medição independente [nao verificado].

A pergunta continua esperando Ronald. D7 determina a conservação do comportamento existente enquanto ela está aberta. A cura da procedência pode prosseguir e o item 3, por si só, deixa de bloquear o pouso. A decisão sobre a quantidade definitiva continua pendente. `x_5_clausulas.md:18`, `x_6_lei_aberta.txt:1`, `CLAUDE.md:193-202`. [nao verificado]

## 4. Sonda somente leitura

A sonda usa o universo oficial do fechamento e a janela de cada empresa. Compara duas execuções sobre a mesma fotografia transacional, revertendo em memória os dois hunks funcionais do x_4 para obter a c62. `app/ponto/services/fechamento.py:505-568,627-655,830-833`, `x_4_cura_c63.patch`.

A divergência da ata é observada nos pontos reais de aceitação. A duplicação conserva a multiplicidade dos pares e o desconto vem do campo publicado pelo motor, inclusive no R3. `app/ponto/turnos.py:1820`, `app/ponto/motor_calculo_v2.py:737,749,2204,2739,3026-3031`.

Executar no shell Django da sombra já inicializado, conforme x_7. Execução da sonda abaixo e seus resultados [nao verificado].

```python
import sys
sys.dont_write_bytecode = True

import inspect
import logging
import re
from collections import Counter, defaultdict
from datetime import timedelta
from textwrap import dedent
from unittest.mock import patch

from django.conf import settings
from django.db import connection, transaction

import ponto.motor_calculo_v2 as m
import ponto.turnos as t
import ponto.juiz_batida as j

from escala.models import CelulaDia
from ponto.adaptador_motor import periodos_de_turnos
from ponto.janelas import janela_fechamento
from ponto.services import dia_pago
from ponto.services.fechamento import (
    universo_da_competencia,
    recalcular_fechamento_mes,
    apurar_por_fatia,
)

db = connection.settings_dict
if (settings.SETTINGS_MODULE, db['HOST'], db['NAME']) != (
    'config.settings.sombra', 'sombra_db', 'sombra'
):
    raise RuntimeError('fora da sombra')

if connection.in_atomic_block:
    raise RuntimeError('a sonda exige transacao propria')

real_mes = m.MotorBase.calcular_mes
real_i = m.MotorBase._intervalos_da_jornada
real_cad = m.MotorBase._cadastro_intervalo_da_jornada
real_g = m.turnos_via_autoridade
real_p = m._periodos_pelo_marco
real_montagem = m._periodos_via_autoridade
real_ata = t.papel_por_minuto_da_ata
real_fatia = apurar_por_fatia
real_fechamento = recalcular_fechamento_mes

loc = m.localizar
ANO = 2026
COMPS = (10, 11)


# Confere os pontos observados desta copia.
def conferir_linha(funcao, numero, esperado):
    linhas, inicio = inspect.getsourcelines(funcao)
    if linhas[numero - inicio].strip() != esperado:
        raise RuntimeError('sitio de observacao mudou')


conferir_linha(real_ata, 1820, 'out.update(_reiv)')
conferir_linha(real_p, 737, 'motor._dias_pelo_marco += 1')

if 'mapa.setdefault(localizar(entrada.timestamp), turno.data_turno)' \
        not in inspect.getsource(real_montagem):
    raise RuntimeError('montagem diferente da c63')


# x_4: reversao funcional dos dois hunks, somente em memoria.
def montagem62(motor, batidas):
    return m._periodos_pelo_marco(
        motor, batidas,
        periodos_de_turnos(m.turnos_via_autoridade(motor, batidas)),
    )


fonte63 = dedent(inspect.getsource(real_i))
inicio = fonte63.index('    janelas_por_par = ')
fim = fonte63.index('    descontar_cadastro = ', inicio)

if 'por_duracao or (janelas and not any(janelas_por_par))' \
        not in fonte63[inicio:fim]:
    raise RuntimeError('predicado diferente da c63')

fonte62 = (
    fonte63[:inicio]
    + '    dia_curto_sem_batida = not tem_batida and por_duracao '
      'and sum(segundos_por_par) <= 240 * 60\n'
    + fonte63[fim:]
)

fonte62, n = re.subn(
    r'(?m)^    for \(_, _, janela, _\), dentro, vao, segundos, '
    r'cadastradas in zip\(\n'
    r'[ \t]+pares, internos, vaos, segundos_por_par, janelas_por_par\):$',
    '    for (_, _, janela, _), dentro, vao, segundos in '
    'zip(pares, internos, vaos, segundos_por_par):',
    fonte62,
)
assert n == 1

antigo = 'pausas = cadastradas if descontar_cadastro else dentro'
assert fonte62.count(antigo) == 1
fonte62 = fonte62.replace(
    antigo,
    'pausas = self._intervalos_na_janela(e, s, janelas) '
    'if descontar_cadastro else dentro',
)

funcoes = {}
exec(compile(fonte62, '<c62-em-memoria>', 'exec'), vars(m), funcoes)
intervalo62 = funcoes['_intervalos_da_jornada']


def par(e, s):
    return loc(e), loc(s)


def minuto(x):
    return loc(x).replace(tzinfo=None, second=0, microsecond=0)


def quadro(f, codigo):
    while f is not None and f.f_code is not codigo:
        f = f.f_back
    return f


def uniao(intervalos):
    resposta = []
    for a, z in sorted(set(intervalos)):
        if not resposta or a > resposta[-1][1]:
            resposta.append((a, z))
        else:
            resposta[-1] = (resposta[-1][0], max(z, resposta[-1][1]))
    return resposta


def estado():
    return dict(
        vistos=set(),
        erro_ata=set(),
        conflitos=set(),
        conflitos_entrada=set(),
        duplicados_montagem=set(),
        duplicados_apurados=set(),
        zero_curto=set(),
        zero_exposto=set(),
        parciais=set(),
        parcial_pares=set(),
        pares_sem_dia=set(),
        desconto=Counter(),
        indenizado=Counter(),
    )


def negar_lavra(*args, **kwargs):
    raise RuntimeError('tentativa de lavra')


universo = set()
ids_por_mes = {}
zeros = {}
dna_nao_lidos = set()
falhas = set()
resultados = {62: estado(), 63: estado()}


def coletar(mes, versao, ids):
    R = estado()
    impl_i = intervalo62 if versao == 62 else real_i
    impl_m = montagem62 if versao == 62 else real_montagem

    papeis = {}
    geometrias = {}
    cadastros = {}

    codigos = {
        real_ata.__code__, real_g.__code__, real_p.__code__,
        real_mes.__code__, real_fatia.__code__,
        real_cad.__code__, impl_i.__code__,
    }

    def contexto(f):
        base = quadro(f, real_mes.__code__)
        if base is None:
            return None

        rec = quadro(base.f_back, real_fechamento.__code__)
        fatia = quadro(base.f_back, real_fatia.__code__)

        if rec is None:
            return None

        orfa = fatia is None
        if orfa and not 1039 <= rec.f_lineno <= 1042:
            return None

        cid = base.f_locals['colaborador_id']
        return base, rec, orfa, cid

    def conflito(cid, b, dia_ata, turno):
        if (
            b is None
            or getattr(b, 'pk', None) is None
            or (getattr(b, 'tipo', '') or '').upper()[:1] == 'E'
            or turno.data_turno is None
            or turno.data_turno == dia_ata
            or (mes, cid, dia_ata) not in universo
        ):
            return

        registro = (mes, cid, b.pk, dia_ata, turno.data_turno)
        R['conflitos'].add(registro)

        if getattr(turno.entrada, 'pk', None) == b.pk:
            R['conflitos_entrada'].add(registro)

    def trace(f, evento, arg):
        codigo = f.f_code
        if evento == 'call':
            return trace if codigo in codigos else None

        l = f.f_locals

        # Reivindicacao aceita na autoridade da ata.
        # turnos.py:1813-1820
        if codigo is real_ata.__code__:
            if evento == 'line' and f.f_lineno == 1820:
                mapa = l['out']
                guardado = papeis.setdefault(id(mapa), (mapa, {}))
                if l['_reiv'].get(l['_ini_vao']) == 'E':
                    guardado[1][l['_ini_vao']] = l['_d']
            return trace

        # Cobertura real de dias das fatias.
        # fechamento.py:330-333,440
        if codigo is real_fatia.__code__:
            if evento == 'return' and arg is not None:
                cid = l['colab'].pk
                R['vistos'].update(
                    (mes, cid, d) for d in arg.dias_cobertos
                    if (mes, cid, d) in universo
                )
            return trace

        ctx = contexto(f)
        if ctx is None:
            return trace

        base, rec, orfa, cid = ctx

        # Geometria real, ja alimentada com os papeis da ata.
        # motor_calculo_v2.py:505-557
        if codigo is real_g.__code__:
            if evento == 'return' and arg is not None:
                geometrias[id(base)] = arg

                mapa = l.get('_papel')
                _, dias = papeis.get(id(mapa), (None, {}))

                if mapa is not None:
                    for turno in arg:
                        for b in turno.batidas:
                            mi = minuto(b.timestamp)
                            if mi in dias and mapa.get(mi) == 'E':
                                conflito(cid, b, dias[mi], turno)
            return trace

        # Captura tambem a aceitacao direta do periodo pela ata.
        # motor_calculo_v2.py:677,737
        if codigo is real_p.__code__:
            if evento == 'exception' and f.f_lineno == 677:
                R['erro_ata'].add((mes, cid, l['dia']))

            if evento == 'line' and f.f_lineno == 737:
                mi = loc(l['ent']).replace(second=0, microsecond=0)
                b = l['por_minuto'].get(mi)

                if b is not None:
                    for turno in geometrias.get(id(base), ()):
                        if any(
                            getattr(x, 'pk', None) == b.pk
                            for x in turno.batidas
                        ):
                            conflito(cid, b, l['dia'], turno)
            return trace

        # Testemunha da identidade do cadastro efetivamente julgado.
        # motor_calculo_v2.py:2070-2114
        if codigo is real_cad.__code__:
            if evento == 'return' and arg is not None:
                frame_i = quadro(f.f_back, impl_i.__code__)
                if frame_i is not None:
                    cadastros[id(frame_i)] = (
                        getattr(l['celula'], 'pk', None),
                        getattr(l['vinculo_julgado'], 'pk', None),
                    )
            return trace

        # Medidas da pausa calculadas pelo motor real.
        # motor_calculo_v2.py:2132-2190
        if codigo is impl_i.__code__:
            if evento != 'return' or arg is None:
                return trace

            cadastro = cadastros.pop(id(f), None)
            dia = l['dia']
            chave = (mes, cid, dia)
            segundos = sum(l['segundos_por_par'])

            if dia is None:
                R['pares_sem_dia'].update(
                    (mes, cid, par(e, s))
                    for e, s, _, _ in l['pares']
                )
                return trace

            if chave not in universo:
                return trace

            if orfa and dia not in rec.f_locals.get('_alvo', ()):
                return trace

            if (
                chave in zeros
                and zeros[chave][1] is not None
                and cadastro == zeros[chave]
                and 0 < segundos <= 240 * 60
            ):
                R['zero_curto'].add(chave)

                if (
                    l['fonte'] == 'sem intervalo declarado'
                    and l['janelas']
                    and not l['tem_batida']
                    and not any(
                        l['self']._intervalos_na_janela(
                            janela[0], janela[1], l['janelas']
                        )
                        for _, _, janela, _ in l['pares']
                    )
                ):
                    R['zero_exposto'].add(chave)

            # Classificacao de alcance parcial por janela.
            # Le a pausa que o proprio motor descontou.
            if (
                l['fonte'] == 'janela declarada'
                and not l['indenizavel']
                and not l['tem_batida']
                and l['desconto_sem_batida'] > 0
            ):
                motor = l['self']
                pausas = uniao(
                    (loc(a), loc(z))
                    for medida in arg
                    for a, z in medida.pausas
                )

                parcial = any(
                    0 < motor._intra_real(
                        motor._intervalos_na_janela(a, z, pausas)
                    ) < motor._intra_real(((a, z),))
                    for a, z in l['janelas']
                )

                if parcial:
                    R['parciais'].add(chave)
                    for (e, s, _, _), medida in zip(l['pares'], arg):
                        if medida.sem_batida > 0:
 

[truncado em 20000 de 31664 caracteres]

## 18/12 09:33 · sessao 7e4ab9119203 · - · - · origem=Ronald (tmux)

Sonda estática conferida, com o desenho e os pontos de instrumentação encaminhados ao agente principal.

- Universo pela autoridade da competência e janela da empresa. `app/ponto/services/fechamento.py:505-568,830-833`
- Dias visitados pela cobertura real das fatias e pela passada órfã. `app/ponto/services/fechamento.py:330-333,1039-1055`
- Duplicação pelos pares crus dos períodos retornados, preservando multiplicidade. `app/ponto/motor_calculo_v2.py:3237,3346,3603`
- Desconto efetivo sem batida pela medida publicada pelo período, incluindo R3. `app/ponto/motor_calculo_v2.py:2204,3025-3031`
- Comparação c62/c63 pela reversão em memória dos dois hunks funcionais de x_4.
- Execução apenas na sombra, em transação PostgreSQL somente leitura, com falhas identificadas por PK.

Execução da sonda e resultados na frota [nao verificado]. Nenhum arquivo foi criado, editado ou apagado.

## 18/12 09:32 · sessao b058da5eccf4 · - · - · origem=Ronald (tmux)

**Bloqueio 1 procedente, com alcance estático pela porta de produção.** A incidência na frota permanece [nao verificado].

- A grade percorre os dias em ordem reversa e pode casar as duas batidas S com as bordas exatas do dia D, consumindo-as antes da véspera. `app/escala/utils.py:217-252,617-706,1543,1849-1850`
- O cartório monta e lavra essa ata. O fechamento alimenta seus papéis ao motor real. `app/ponto/services/cartorio.py:1365-1376,1607-1609,2181-2186`; `app/ponto/services/fechamento.py:397-418`
- O pareador reconhece a entrada, mas o envelope pode atribuí-la à véspera. A publicação da c63 conserva essa atribuição e o filtro posterior acrescenta o par novamente. `app/ponto/turnos.py:292-331,1240-1290,1384-1416`; `app/ponto/motor_calculo_v2.py:578-592,745-749`

**DECIDIDO PELA LEI L-020/L-087 e pelo juiz único.** Para o período cuja substituição pela ata foi aceita, publique o dia da célula no mesmo mapa antes do filtro. O próprio código define o dia da célula como dia do turno. O juiz dos períodos responde pela ata aceita e a geometria mantém sua cobertura declarada. `app/docs/LEIS.md:71,121`; `app/ponto/turnos.py:3100-3103`; `app/core/juizes.py:215-216,1219-1221`; `app/ponto/motor_calculo_v2.py:606-617`

A publicação usa a entrada real não-E de `por_minuto`, após as guardas existentes e antes da remoção dos períodos. Deve usar a referência original ao mapa, inclusive quando vazio. `app/ponto/motor_calculo_v2.py:654-670,693-706,729-749`

**D9 RED:** D−1 com cadastro 19h–07h e pausa 22h–23h, sem batidas. D com cadastro 00h–06h e pausa 02h–03h, flag False, duas batidas gravadas S às 00h e 06h. Pela ata válida de D, exigir um período, 360 minutos brutos, desconto 60, trabalhado 300, intra zero, nenhuma HE pela ausência de marcação da pausa. Conferir o dia da lavra. `app/escala/models.py:335-354,672-711`; `app/docs/LEIS.md:79-82,121`; `app/ponto/services/dia_pago.py:198-210`

**Mutante:** omitir a publicação da resposta aceita ou usar `setdefault`, conservando D−1 antes do filtro. O RED deve detectar a duplicação e o dia incorreto. `app/ponto/motor_calculo_v2.py:590,745-749` Execução [nao verificado].

A correção localizada cabe em CONTINUAR. A unificação geral das geometrias pertence à MOTOR-LE-O-TURNO, observados os limites do encerramento da PAR. `app/docs/BACKLOG.md:2131,2538,2901`; `app/docs/CORTES.md:688-689`

## 18/12 09:31 · sessao 4fd620fc51b5 · - · - · origem=Ronald (tmux)

**Bloqueio 2 confirmado por alcance estático de uma porta de produção.** Ocorrência na frota [nao verificado].

- O admin permite editar `TipoEscala`, incluindo a flag e o HPD. Sua gravação chama `save()` com `full_clean()`. `app/config/urls.py:24`, `app/escala/admin.py:8-28`, `app/escala/services/cadastro_tipo.py:376-384`, `app/escala/models.py:107,202-210,920-927`.
- A geometria rejeita igualdade nos horários escalares. O HPD exige presença de ambos os horários e valida o piso, cuja exigência de 60 minutos é dispensada quando a flag é True. Assim, o override `08:00–17:00`, `hii=hfi=12:00`, com flag True, atravessa essas guardas. `app/escala/models.py:594-607,645-670,676-703,758-770`.
- O gerador congela os horários do override, incluindo o par degenerado. O leitor produz `fonte='sem intervalo declarado'` e uma janela de comprimento zero. `app/escala/models.py:335-354`, `app/ponto/management/commands/gerar_celulas.py:88-112`, `app/ponto/juiz_batida.py:149-150,166-173,230-241`.

A menor cura é exigir a fonte já julgada, literalmente `fonte == 'janela declarada'`, no ramo novo de D3. Uma segunda pausa positiva continua qualificando o cadastro, pois a fonte resulta da soma dos comprimentos. `app/ponto/juiz_batida.py:149-150`, `app/ponto/motor_calculo_v2.py:2144-2153`.

**RED proposto:** tipo com HPD acima, célula congelada, flag True, ata válida e batidas E08:00 S11:00. Previsto 540, efetivo 180, desconto zero, devido/suprimido/indenizado 60. O mutante que retira a verificação da fonte volta a zerar os três últimos valores. `app/escala/utils.py:2419-2435,2466-2481`, `app/ponto/motor_calculo_v2.py:2042-2050,2063-2068,2179-2182`. Execução [nao verificado].

Na sonda, a identidade do vínculo deve ser `escala_geradora_id`, referencial escolhido pelo juiz de vínculo. Para detectar a degeneração, `any(i == f for i, f in _pausas_do_dna(marcos))` usa a normalização do leitor real e exclui pares ausentes. `app/escala/alimentacao.py:243-259,281-302`, `app/ponto/juiz_batida.py:75-86,166-173`.

## 18/12 09:30 · sessao 28773047f64e · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: bloqueia 55 | proximo: executar sonda na sombra c63 | onde: x_1_deltas.txt:21

## 1. Classificação pela regra

Os 55 dias admitem uma classificação provisória por mecanismo. A certificação individual exige conhecer a flag, o cadastro vigente e os períodos efetivamente trabalhados. [x_1_deltas.txt:21–75; nao verificado]

| Classe | Dias | Resultado exigido pela regra |
|---|---:|---|
| A. Desconto novo | 28 | Flag False, pausa integral alcançada de 60 minutos, desconto 60, indenização zero e HE da pausa zero. D1/D6. |
| B. Indenização nova | 9 | Flag True, pausa devida de 60 minutos sem gozo, indenização 60 e desconto zero. |
| C. Turno curto | 5 | D3, devido, desconto, suprimido e indenizado iguais a zero. |
| D. Reatribuição de jornada | 7 | Publicar o trabalho no dia julgado pela autoridade, respeitando a competência. D1. |
| E. Outros ou mistos | 6 | Exigem explicação adicional. |
| **Total** | **55** | |

[x_1_deltas.txt:21–75; x_5_clausulas.md:11–18]

### A — 28 dias

Os 16 candidatos a desconto integral e os 12 candidatos a desconto parcial estão discriminados na seção 3. A redução de HE é compatível com D6 quando elimina excedente correspondente à pausa. A existência desse excedente precisa ser demonstrada individualmente. [x_5_clausulas.md:12,17–18]

### B — 9 dias

Todos apresentam exclusivamente `intra 0 → 60`.

- **Comp. 10** — col129 21/09, col922 21/09, 22/09, 23/09, 01/10 e 13/10.
- **Comp. 11** — col94 28/10, col389 28/10 e col866 04/11.

[x_1_deltas.txt:21,33–37,49,56,71]

Fecham com a regra se a pausa devida for 60, a flag for True e o gozo for zero. [nao verificado]

### C — 5 dias

| Competência | Colab | Dias |
|---|---:|---|
| 10 | 723 | 03/10, 13/10 |
| 10 | 892 | 28/09 |
| 11 | 723 | 26/10, 27/10 |

[x_1_deltas.txt:27–28,30,65–66]

Os cinco têm `intra 60 → 0`. D3 autoriza esse resultado nas condições de turno curto sem oportunidade de gozo ou ausência de par fechado. As durações e janelas desses cinco dias ainda precisam ser confirmadas. [x_5_clausulas.md:14; nao verificado]

### D — 7 dias

| Colab | Dia que ganha trabalho | Dia cuja linha desaparece |
|---|---|---|
| 37 | 14/11 | 15/11 |
| 200 | 29/10 | 30/10 |
| 302 | 20/11 | [nao verificado] |
| 727 | 10/11 | 11/11 |

[x_1_deltas.txt:46–47,50–52,67–68]

A associação é compatível com D1. Os três registros subsequentes têm todas as rubricas zeradas nas duas candidatas. A transferência dos períodos e a conservação do trabalho ainda precisam ser demonstradas. [x_1_deltas.txt:47,51,68; nao verificado]

### E — 6 dias que não fecham integralmente com um mecanismo isolado

| Competência | Colab e dia | Delta que exige explicação |
|---|---|---|
| 10 | 297 02/10 | Normais +6,25 e noturno +7,14 |
| 10 | 297 12/10 | Normais e HE100 +4,27, noturno +4,88 |
| 10 | 354 24/09 | Normais anteriores mascaradas |
| 10 | 478 29/09 | Intra +60 juntamente com normais +4,10 |
| 11 | 865 09/11 | Nascimento de HE50 de 18,51 |
| 11 | 999 10/11 | Intra +10 juntamente com normais +3,56 |

[x_1_deltas.txt:22,24–26,70,73]

O componente de indenização do col478 é compatível com B. Seu ganho de trabalho exige uma segunda explicação. O col999 pode ser compatível com D5 se houver alteração legítima da pausa devida ou do gozo reconhecido. [x_5_clausulas.md:16; nao verificado]

**Divergência do censo:** dos 22 casos de x_4, 21 constam em x_1. O col727 de 25/10, competência 11, aparece somente em x_4. [x_4_procedencia.txt:21; x_1_deltas.txt:21–75]

## 2. Explicação dos casos estranhos no código

Os caminhos abaixo existem na cópia da candidata. A passagem efetiva de cada colaborador por esses caminhos permanece [nao verificado].

### Col37, col200, col302 e col727 — trabalho que sai de zero

Existem dois efeitos possíveis da mesma cura.

1. A c63 publica o dia da entrada reconhecida pela ata antes de converter os turnos em períodos. O juiz pode atribuir uma entrada de madrugada à jornada da véspera. A correção altera tanto o filtro de substituição dos períodos pela ata quanto a atribuição à competência. [app/ponto/motor_calculo_v2.py:581–592,745–749,2809–2810,2861–2864; app/ponto/turnos.py:287–316]

2. O dia julgado também posiciona os marcos da janela de HE. Com o marco na data civil errada, uma entrada de madrugada pode acabar efetivamente deslocada para depois da saída. A duração fica zerada. Com o dia correto, o período recupera trabalho e noturno. [app/ponto/janela_he.py:20–60; app/ponto/motor_calculo_v2.py:1702–1720,3247–3259,1087–1090]

Há um teste específico da c63 com entrada gravada S às 00h00, pertencente à véspera, que exige 420 minutos trabalhados, desconto 60 e publicação no dia correto. [app/ponto/tests/test_intervalo_pre_assinalado.py:156–180] [nao verificado]

A hipótese explica os quatro nascimentos e as três linhas subsequentes que somem. A correspondência exata entre os períodos anteriores e posteriores está [nao verificado].

### Precedência entre os dois juízos — D1

O mapa inicial publica somente as batidas gravadas E. A alimentação da c63 acrescenta as entradas reconhecidas pelo motor que possuem outro tipo gravado, excluindo as atas recusadas. Usa `setdefault`, preservando valores que já existam para o instante. [app/ponto/motor_calculo_v2.py:970–980,582–591]

Portanto, para uma chave já publicada prevalece o dia do juiz inicial. Para uma entrada S cuja chave estava ausente prevalece o dia do turno reconhecido pela autoridade alimentada pela ata. [app/ponto/motor_calculo_v2.py:590–591,976–979] [nao verificado]

O teste de divergência simula um julgamento anterior com entrada S. Como essa entrada fica fora da publicação inicial, o teste verifica a segunda situação. Uma colisão real de E e S no mesmo instante permanece [nao verificado]. [app/ponto/tests/test_intervalo_pre_assinalado.py:123–150] [nao verificado]

### Col446 — 20/11

O trabalho cai de 327,94 para 267,94 minutos e a HE100 acompanha exatamente os mesmos 60 minutos. [x_1_deltas.txt:61]

Isso é compatível com a dobra calculada sobre o trabalho efetivo. Primeiro a pausa reduz os minutos trabalhados. Se houver feriado sujeito à dobra, a HE100 é calculada sobre essa base, descontado eventual intervalo indenizado. [app/ponto/motor_calculo_v2.py:1980–1998,3247–3249,3272–3278]

A regra de D6 permite retirar os 60 minutos da pausa de ambas as rubricas. O enquadramento efetivo desse dia na dobra está [nao verificado]. [x_5_clausulas.md:17]

### Col865 — 09/11

O resultado de 498,5140865 minutos trabalhados contém exatamente 18,5140865 minutos acima de 480, valor da HE50 que nasce. [x_1_deltas.txt:70]

O motor calcula o excedente sobre o limite da jornada, ajustado pelo intervalo suprimido indenizado, e descarta excedentes dentro da tolerância. [app/ponto/motor_calculo_v2.py:2001–2039,3529–3546,3766–3779]

Se o previsto aplicável for 480 e o ganho corresponder a trabalho efetivo, o nascimento da HE50 fecha com D6. A origem desse ganho, o previsto e a magnitude anterior de trabalho estão [nao verificado].

### Col999 — 10/11

O aumento da indenização é exatamente 10 minutos. O aumento de normais é 3,56088 minutos. [x_1_deltas.txt:73]

Em x_4 aparece o número 56,922203, sem identificação explícita do campo. [x_4_procedencia.txt:27]

A conta permite duas hipóteses.

| Devido | Gozado | Indenizado |
|---:|---:|---:|
| 60 | 56,922203 | 3,077797 |
| 70 | 56,922203 | 13,077797 |
| 60 | 46,922203 | 13,077797 |

[x_1_deltas.txt:73; x_4_procedencia.txt:27]

A recuperação do cadastro pode alterar o devido. A mudança da janela efetiva ou de sua base pode alterar o gozo computado. Ambos os mecanismos estão no cálculo do intervalo. [app/ponto/motor_calculo_v2.py:2042–2068,2161–2189]

D5 exige preservar a indenização correspondente ao déficit efetivo. Qual das hipóteses ocorreu está [nao verificado].

### Col944 — 11/10

A redução é exatamente 53 minutos. [x_1_deltas.txt:44]

A candidata recorta a pausa cadastrada pela interseção com a janela efetiva do par. Também admite duração declarada e cadastros com quantidades diferentes de 60 minutos. [app/ponto/motor_calculo_v2.py:2145–2173,2266–2274]

Pode ser uma pausa de 60 alcançada durante 53 minutos. Também pode decorrer de outra duração cadastrada ou de alteração concomitante das pontas efetivas. [nao verificado]

### Demais ganhos de trabalho

Os aumentos do col297 em 02/10 e 12/10 têm variação de noturno proporcional a `60/52,5`. Isso é compatível com recuperação de minutos efetivos noturnos pela janela corrigida. O col478 também pode ter ganho minutos na janela simultaneamente à recuperação do cadastro indenizável. [x_1_deltas.txt:22,24,26; app/ponto/motor_calculo_v2.py:1087–1095,1843–1881]

A causa individual desses ganhos e a do col354 estão [nao verificado].

## 3. Alcance parcial da pausa — D7

### Os 12 candidatos a desconto parcial

| Comp. | Colab | Dia | Queda de normais (min) | Referência |
|---|---:|---|---:|---|
| 10 | 944 | 11/10 | 53,00 | x_1_deltas.txt:44 |
| 11 | 32 | 09/11 | 36,76 | x_1_deltas.txt:45 |
| 11 | 328 | 29/10 | 58,79 | x_1_deltas.txt:53 |
| 11 | 358 | 30/10 | 57,74 | x_1_deltas.txt:54 |
| 11 | 362 | 06/11 | 57,67 | x_1_deltas.txt:55 |
| 11 | 428 | 10/11 | 47,85 | x_1_deltas.txt:57 |
| 11 | 444 | 31/10 | 58,44 | x_1_deltas.txt:58 |
| 11 | 469 | 31/10 | 59,52 | x_1_deltas.txt:62 |
| 11 | 567 | 19/11 | 56,62 | x_1_deltas.txt:64 |
| 11 | 850 | 15/11 | 59,24 | x_1_deltas.txt:69 |
| 11 | 911 | 01/11 | 40,10 | x_1_deltas.txt:72 |
| 11 | 1051 | 19/11 | 46,88 | x_1_deltas.txt:75 |

### Os 16 candidatos a desconto integral de 60

- **Comp. 10** — col297 05/10, col820 29/09, col915 10/10 e 16/10, col924 23/09, 02/10, 03/10, 08/10, 09/10 e 14/10. [x_1_deltas.txt:23,29,31–32,38–43]
- **Comp. 11** — col60 10/11, col446 25/10, 27/10 e 20/11, col469 13/11, col1036 14/11. [x_1_deltas.txt:48,59–61,63,74]

**Impacto da decisão aberta.** Se os 12 candidatos tiverem pausa fixa de 60, flag False, ausência de pausa batida e queda de normais correspondente à interseção, a opção B retiraria outros **87,40 minutos** no conjunto. Essas condições ainda estão [nao verificado]. [x_6_lei_aberta.txt:1; x_1_deltas.txt:44–45,53–55,57–58,62,64,69,72,75]

A lista definitiva dos dias afetados depende da sonda. Uma queda inferior a 60 também pode decorrer de cadastro menor ou de alteração da janela, inclusive em dias com outros deltas. [nao verificado]

D7 exige conservar a regra enquanto a pergunta estiver aberta. O teste existente contempla pausa de 75 minutos, alcance parcial de 30 e ausência de alcance. [x_5_clausulas.md:18; app/ponto/tests/test_intervalo_pre_assinalado.py:726–742]

Os dois exemplos da pergunta de lei, col1023 em 06/11 e col446 em 01/11, estão fora dos 55 alvos. [x_6_lei_aberta.txt:1; x_1_deltas.txt:21–75]

## 4. Sonda única de leitura — c63

A sonda incorpora os 55 alvos, conserva o protocolo transacional do x_3 e captura tanto o cadastro vigente quanto aquele efetivamente consultado pelo motor, inclusive quando a consulta recebe `dia=None`. [x_3_sonda_modelo.py; app/ponto/motor_calculo_v2.py:2070–2134]

Usa `calcular_devido=True`, disponível na cópia, para alcançar também as empresas guardadas em modo leitura. Os dias sem períodos são contabilizados pela cobertura da fatia. [app/ponto/services/fechamento.py:627–651,413–444,766–784]

A compatibilidade foi conferida por leitura do código. Execução na sombra [nao verificado].

```python
import sys
sys.dont_write_bytecode = True

import logging
logging.disable(logging.CRITICAL)

import json
from collections import defaultdict
from datetime import date, datetime, time, timedelta
from unittest.mock import patch

from django.conf import settings
from django.db import connection, transaction

import ponto.motor_calculo_v2 as m
from ponto.models import Batida
from ponto.services import dia_pago, fechamento as f

db = connection.settings_dict
if (settings.SETTINGS_MODULE, db['HOST'], db['NAME']) != (
    'config.settings.sombra', 'sombra_db', 'sombra'
):
    raise RuntimeError('fora da sombra')

lista = {
    10: {
        129: '09-21',
        297: '10-02 10-05 10-12',
        354: '09-24',
        478: '09-29',
        723: '10-03 10-13',
        820: '09-29',
        892: '09-28',
        915: '10-10 10-16',
        922: '09-21 09-22 09-23 10-01 10-13',
        924: '09-23 10-02 10-03 10-08 10-09 10-14',
        944: '10-11',
    },
    11: {
        32: '11-09',
        37: '11-14 11-15',
        60: '11-10',
        94: '10-28',
        200: '10-29 10-30',
        302: '11-20',
        328: '10-29',
        358: '10-30',
        362: '11-06',
        389: '10-28',
        428: '11-10',
        444: '10-31',
        446: '10-25 10-27 11-20',
        469: '10-31 11-13',
        567: '11-19',
        723: '10-26 10-27',
        727: '11-10 11-11',
        850: '11-15',
        865: '11-09',
        866: '11-04',
        911: '11-01',
        999: '11-10',
        1036: '11-14',
        1051: '11-19',
    },
}

alvo = {
    (mm, cid, date.fromisoformat('2026-' + d))
    for mm, colabs in lista.items()
    for cid, ds in colabs.items()
    for d in ds.split()
}
assert len(alvo) == 55

loc = m.localizar
real_g = m.turnos_via_autoridade
real_i = m.MotorBase._intervalos_da_jornada
real_c = m.MotorBase._cadastro_intervalo_da_jornada
real_mes = m.MotorBase.calcular_mes
real_ap = f.apurar_por_fatia
real_fech = f.recalcular_fechamento_mes

mes = [None]
um = timedelta(days=1)

papeis = defaultdict(list)
geometria = defaultdict(list)
usadas = defaultdict(list)
mapas = defaultdict(list)
respostas = {}
orfas = {}
cad_lido = []
vistos = set()

campos = dict(
    devido='intra_devida',
    gozado='intra_gozada',
    desconto='intra_descontada',
    suprimido='intra_suprimida',
    indenizado='minutos_intrajornada_indenizada',
)


def ts(t):
    return loc(t).isoformat() if t is not None else None


def cadastro(r):
    n, fonte, janelas, flag = r
    return dict(
        minutos=n,
        fonte=fonte,
        flag=flag,
        janela=[(ts(e), ts(s)) for e, s in janelas],
    )


def bat(b):
    if b is None:
        return None
    return dict(
        pk=b.pk,
        hora=ts(b.timestamp),
        tipo=b.tipo,
        papel=getattr(b, '_papel_ata', None),
        is_intervalo=getattr(b, 'is_intervalo', None),
    )


def c(self, dia, escala, vinculo):
    r = real_c(self, dia, escala, vinculo)
    cad_lido.append(cadastro(r))
    return r


def g(self, batidas):
    r = real_g(self, batidas)
    cid = self._colab_do_calculo
    vinculo = getattr(getattr(self, '_ec', None), 'pk', None)

    for b in getattr(r, 'batidas', ()):
        papeis[mes[0], cid, b.pk].append(dict(
            vinculo=vinculo,
            papel=getattr(b, '_papel_ata', None),
        ))

    for t in r:
        geometria[mes[0], cid].append(dict(
            dia=t.data_turno,
            vinculo=vinculo,
            recusada=t.data_turno in getattr(r, 'atas_recusadas', ()),
            entrada=bat(t.entrada),
            saida=bat(t.saida),
            batidas=[bat(b) for b in t.batidas],
        ))
    return r


def i(self, dia, pares, reconhecidos, escala, vinculo,
      pausas_posicionais=None):
    n = len(cad_lido)

    r = real_i(
        self, dia, pares, reconhecidos, escala,
        vinculo, pausas_posicionais,
    )

    fr = sys._getframe(1)
    while fr and fr.f_code is not real_mes.__code__:
        fr = fr.f_back

    cid = getattr(vinculo, 'colaborador_id', None)
    cid = cid or self._colab_do_calculo
    atribuicoes = {}

    if fr:
        l = fr.f_locals
        atribuicoes = {
            (loc(e), loc(s)): d
            for e, s, d, *_ in l.get('pares_atribuidos', ())
            if s is not None
        }

        for d, trechos in l.get(
            'trechos_abertos_por_dia', {}
        ).items():
            for e, s, *_ in trechos:
                atribuicoes.setdefault((loc(e), loc(s)), d)

    for (e, s, janela, intervalos), med in zip(pares, r):
        d = atribuicoes.get((loc(e), loc(s)), dia)
        k = (mes[0], cid, d)

        if k not in alvo:
            continue

        usadas[k].append(dict(
            dia_consultado=dia,
            vinculo=getattr(vinculo, 'pk', None),
            par=[ts(e), ts(s)],
            efetivo=[ts(janela[0]), ts(janela[1])],
            fim_base=ts(janela[4]) if len(janela) == 5 else
                     ts(janela[1]),
            cadastro=cad_lido[n:],
            intervalos_reconhecidos=[
                (ts(a), ts(z)) for a, z in intervalos
            ],
            pausas_descontadas=[
                (ts(a), ts(z)) for a, z in med.pausas
            ],
            devido=med.devido,
            gozado=med.gozado,
            desconto=med.desconto,
            desconto_sem_batida=med.sem_batida,
            suprimido=med.suprimido,
            indenizado=med.indenizado,
        ))

    return r


def calcular_mes(self, batidas, data_ini, data_fim,
                 tipo_escala=None, escala_colaborador=None,
                 colaborador_id=None):
    r = real_mes(
        self, batidas, data_ini, data_fim,
        tipo_escala=tipo_escala,
        escala_colaborador=escala_colaborador,
        colaborador_id=colaborador_id,
    )

    cid = colaborador_id or self._colab_do_calculo

    for e, d in (
        getattr(self, '_dia_turno_juiz_calc', None) or {}
    ).items():
        mapas[mes[0], cid].append(dict(
            entrada=ts(e),
            dia=d,
            fatia=[data_ini, data_fim],
        ))

    # Passada O85 de dias descobertos pelo vínculo.
    fr = sys._getframe(1)
    while fr and fr.f_code is not real_fech.__code__:
        fr = fr.f_back

    if fr and fr.f_locals.get('_motor_orfa') is self:
        for d in fr.f_locals.get('_alvo', ()):
            k = (mes[0], cid, d)
            if k in alvo:
                orfas[k] = r
                vistos.add(k)

    return r


def ap(colab, ini, fim, batidas, escalas, celulas,
       montar_motor, **kw):
    r = real_ap(
        colab, ini, fim, batidas, escalas,
        celulas, montar_motor, **kw,
    )

    for k in alvo:
        mm, cid, d = k
        if mm == mes[0] and cid == colab.pk and ini <= d <= fim:
            coberto = d in r.dias_cobertos
            respostas[k] = (r.resultado, coberto)
            if coberto:
                vistos.add(k)

    return r


def periodo(p, d):
    return dict(
        dia=d,
        entrada=ts(p.entrada),
        saida=ts(p.saida),
        efetivo=[ts(p.efetivo_entrada), ts(p.efetivo_saida)],
        pausas=[
            (ts(e), ts(s)) for e, s in p.intervalos_do_motor
        ],
        aberto=p.turno_aberto,
        ft=p.folga_trabalhada,
        trabalhado=p.minutos_trabalhados,
        HE50=p.minutos_extra_50,
        HE100=p.minutos_extra_100,
        noturno=p.minutos_noturnos_legais,
        atraso=p.minutos_atraso,
        saida_antecipada=p.minutos_saida_antecipada,
        **{k: getattr(p, v) for k, v in campos.items()},
    )


def periodos_proximos(r, ds):
    ps = []

    for p in r.periodos + r.periodos_ft:
        dia = r.dia_da_jornada.get(id(p))
        civil_e = loc(p.entrada).date()
        civil_s = loc(p.saida).date() if p.saida else None

        if dia in ds or civil_e in ds or civil_s in ds:
            ps.append(periodo(p, dia))

    return ps


def imprimir(k):
    mm, cid, d = k
    ds = (d, d + um)

    # Pergunta independente ao mesmo leitor do cadastro.
    # Funciona também para dia sem par fechado.
    leitor = m.MotorBase()
    leitor._colab_do_calculo = cid
    vigente = cadastro(real_c(leitor, d, None, None))

    ini = loc(datetime.combine(d, time.min))
    fim = loc(datetime.combine(d + 2 * um, time.min))

    bs = [
        dict(
            pk=b.pk,
            hora=ts(b.timestamp),
            tipo=b.tipo,
            aprovada=b.aprovada,
            is_intervalo=b.is_intervalo,
            retratada_em=ts(b.retratada_em),
            papel_ata=papeis.get((mm, cid, b.pk), []),
        )
        for b in Batida.objects.filter(
            colaborador_id=cid,
            timestamp__gte=ini,
            timestamp__lt=fim,


[truncado em 20000 de 22771 caracteres]

## 18/12 09:27 · sessao f2e678f3b319 · - · - · origem=Ronald (tmux)

Sonda completa enviada ao agente principal, com os 55 alvos, guardas de leitura da sombra, cadastro vigente, batidas raspadas, papéis da ata, períodos atribuídos, medidas e contagem de cobertura real pelo motor. Conferida estaticamente, sem execução na sombra. [nao verificado]

## 18/12 09:27 · sessao 6ecc2dc6dde2 · INTERVALO-PRE-ASSINALADO-CONTRATO · verificador · origem=Code

RESUMO: bloqueia 3 | fila 2 | proximo: corrigir D1 e fechar as fronteiras D3/D7 | onde: app/ponto/motor_calculo_v2.py:745

## BLOQUEIO

**1. D1 — a complementação do mapa pode duplicar um período.**

Contraexemplo deduzido pela regra:

- Véspera D−1 com DNA 19h–07h, sem batidas. Dia D com DNA 00h–06h e ata válida reconhecendo `00:00 S → 06:00 S`.
- A autoridade reconhece a entrada gravada S, mas atribui o turno à véspera pelo envelope noturno. `app/ponto/turnos.py:292-316,1241-1290`
- A c63 publica `entrada → D−1`. Ao processar a ata de D, o filtro conserva o período da geometria, pois sua chave aponta para D−1, e acrescenta novamente o mesmo par. `app/ponto/motor_calculo_v2.py:590,745-749`
- A c62, com chave ausente, removia o período pela data civil D antes de acrescentá-lo. A duplicação é nova. Ambos os períodos podem chegar à apuração e à lavra. `app/ponto/motor_calculo_v2.py:2806-2809,2898-2899,2963-2973,3007`

Execução desse contraexemplo e ocorrência na frota [nao verificado].

**2. D3/D4 — a condição alcança uma terceira fonte.**

A condição exige `janelas` preenchidas, independentemente do valor de `fonte`. Um DNA congelado com `hii=hfi=12:00` produz `fonte='sem intervalo declarado'`, mas pode entregar uma janela de comprimento zero. Com 180 minutos efetivos, previsto superior a 360 e flag True, a c62 apurava devido de 60 e a c63 passa a zero. `app/ponto/juiz_batida.py:149-150,166-173,230-241`; `app/ponto/motor_calculo_v2.py:2042-2050,2151-2152,2179`

O cadastro nominal rejeita esse par degenerado. O leitor do DNA congelado admite sua representação. A existência desses registros em produção está [nao verificado]. `app/escala/models.py:661-670`

**3. D7 — a regra de interseção foi preservada, mas D1 altera resultados parcialmente alcançados.**

Tomando o próprio caso comercial de janela 12h–13h15 e jornada 12h45–19h, com entrada gravada S reconhecida pela ata:

| Versão | Trabalhado | Desconto | Indenização |
|---|---:|---:|---:|
| c62, chave ausente | 375 | 0 | 0 |
| c63, dia publicado | 345 | 30 | 0 | [nao verificado]

Dedução por `app/ponto/motor_calculo_v2.py:587-590,2076-2111,2797-2803,2158-2174` e gabarito parcial em `app/ponto/tests/test_intervalo_pre_assinalado.py:726-742`.

A mudança decorre da correção de procedência de D1. Pela exigência expressa de conservar o resultado parcial em D7, a combinação das duas cláusulas precisa ser resolvida antes do pouso. Execução [nao verificado]. [nao verificado]

## Conferência D1

A complementação ocorre no **mesmo dicionário**, antes do adaptador e da substituição pela ata. O chamador sem `_dia_juiz_para_marco` conserva o comportamento da montagem. `app/ponto/motor_calculo_v2.py:578-592,2733-2741`

A ordem dos leitores está correta.

| Leitor | Evidência |
|---|---|
| Substituição pela ata | `app/ponto/motor_calculo_v2.py:745-749` |
| L-097 e L-084 | `app/ponto/motor_calculo_v2.py:1702-1754` |
| Folga e feriado | `app/ponto/motor_calculo_v2.py:2884-2898,3263,3624` |
| Cauda R3 | `app/ponto/motor_calculo_v2.py:2938-2955` |
| DSR | `app/ponto/motor_calculo_v2.py:3063,3123-3128` |
| Partido e Comercial | `app/ponto/motor_calculo_v2.py:3388-3399,3684-3690` |
| Lavra | `app/ponto/services/dia_pago.py:198-210` |

L-084, R3 e a confirmação da virada continuam consultando também os turnos do juiz anterior à ata. A completude do mapa, portanto, não garante concordância entre todas as geometrias. `app/ponto/motor_calculo_v2.py:1752-1762,2768-2790,2903-2923`

### Casos de fronteira

- **Ata recusada:** a publicação exclui `data_turno` recusada, e o adaptador exclui as entradas recusadas. `app/ponto/motor_calculo_v2.py:584-590`; `app/ponto/adaptador_motor.py:54-81`
- **Batida reivindicada por dois turnos:** prevalece a primeira reivindicação da ata. A segunda é recusada. `app/ponto/turnos.py:1813-1820`
- **Duas entradas no mesmo instante:** duplicatas consecutivas do mesmo tipo são eliminadas. Minuto com mais de uma batida impede a alimentação pela ata. `app/ponto/motor_calculo_v2.py:983-998`; `app/ponto/turnos.py:1624-1629,1671-1672`
- **Troca de vínculo:** permanece a exigência de confirmação das duas pontas pelos dois juízos. Na divergência, permanece a herança. O bloqueio 1 demonstra que a nova publicação pode produzir conflito antes dessa etapa. `app/ponto/motor_calculo_v2.py:2823-2844`
- **Partido:** recebe a complementação antes de retornar pela guarda que exclui a substituição pela ata. Conserva a geometria dos blocos. `app/ponto/motor_calculo_v2.py:527-531,582-592,620-631,3328-3343`
- **Sem julgamento genuíno:** a chave da pausa continua exigindo procedência julgada. D2 preservado. `app/ponto/motor_calculo_v2.py:2797-2803,2843-2844`

## Conferência D3/D4/D7

- Dois pares somando até 240 minutos entram na condição se ambos estiverem fora da janela e não houver pausa reconhecida. Uma interseção positiva em qualquer par impede a condição. `app/ponto/motor_calculo_v2.py:2144-2153`
- Encostar exatamente na borda equivale a interseção vazia, porque o recorte exige `_f > _i`. `app/ponto/motor_calculo_v2.py:2269-2273`
- Acima de 240 minutos, a fórmula da pausa permanece equivalente à c62 para os mesmos pares e cadastro. `app/ponto/motor_calculo_v2.py:2144-2179`
- Para uma pausa parcialmente alcançada com procedência já julgada, D7 preserva o recorte de 30 minutos. O teste anterior permanece intacto. `app/ponto/tests/test_intervalo_pre_assinalado.py:726-742`

## RED e certificação

O anexo registra candidata com rc=0 e 621 testes, contra RED com rc=1, 13 falhas e 12 falhas esperadas. `x_9_red.txt:1-15` [nao verificado]

Os gabaritos de desconto 60, indenização zero e HE efetiva de 30 derivam da L-031/L-032. O piso zero até quatro horas consta na autoridade legal do cadastro. `app/docs/LEIS.md:79-82`; `app/escala/models.py:6-20`

O dublê `juiz_com_a_mesma_entrada` comprova a precedência do preenchimento de S diante de uma resposta anterior divergente. Ele não comprova que essa divergência seja produzida pelo juiz real, nem cobre o conflito entre dia da ata e dia da geometria do bloqueio 1. `app/ponto/tests/test_intervalo_pre_assinalado.py:124-154`

Tracebacks completos dos REDs, execução independente dos mutantes e texto literal de INTERVALO-TURNO-CURTO-1712-1710 [nao verificado].

## FILA

1. **Entrada S consumida como intervalo:** se a geometria não produzir `Turno.entrada`, mas a substituição posterior pela ata reconhecer o par, a chave pode continuar ausente. Furo preexistente, preservado pela c63. `app/ponto/turnos.py:1378-1383`; `app/ponto/motor_calculo_v2.py:585-590,697-749`
2. **Quantidade da pausa parcialmente alcançada:** permanece a pergunta de lei registrada no x_6. O recorte quantitativo da c62 continua no código. `app/ponto/motor_calculo_v2.py:2164-2174,2269-2273`

## Escopo e proteção

O delta fornecido abrange somente os dois arquivos autorizados. A cura introduz uma publicação em memória e nenhuma operação de escrita. O caminho existente de fechamento pode persistir valores alterados, quando autorizado pela guarda. `x_1_delta_c62_c63.patch`; `app/ponto/services/fechamento.py:1079-1087,1425-1442`; `app/ponto/services/dia_pago.py:393-395`

GUARDA_COMPETENCIA permanece no escritor existente. Efeito numérico sobre competências exportadas, DIFF na sombra dos 22 alvos e identidade Git do hash solicitado [nao verificado].

Nenhum arquivo foi criado, editado ou apagado.

## 18/12 09:26 · sessao 14ade0e0a6f1 · - · - · origem=Ronald (tmux)

**Classificação condicional dos 55 registros**, pelas cláusulas fornecidas.

| Classe | Dias | Fundamentação |
|---|---:|---|
| A | 28 | Queda de normais compatível com desconto recuperado. D1/D6 exigem flag False, desconto da pausa alcançada e HE da pausa zero. |
| B | 10 | Nove valores intra exclusivamente de 0 para 60, mais col478, que também apresenta aumento de normais. |
| C | 5 | Intra de 60 para zero, compatível com D3 se comprovado turno curto sem pausa batida, janela inteiramente fora do turno ou ausência de par fechado. |
| D | 7 | Quatro dias com trabalho anteriormente zerado e três registros subsequentes zerados em ambas as candidatas. Exigem confrontar os períodos atribuídos. |
| E | 5 | col297 02/10 e 12/10, col354 24/09, col865 09/11, col999 10/11. |

Referências: x_1_deltas.txt:21-75, x_5_clausulas.md:11-18. Flags, cadastros e geometria integral dos dias [nao verificado].

A classe B contém nove casos puros (x_1_deltas.txt:21,33-37,49,56,71). O col478 (x_1_deltas.txt:26) também exige explicação para +4,09958 minutos normais. Se a classificação exigir mecanismo exclusivo, resulta B=9 e E=6.

**Pausa parcial.** As 16 quedas de exatamente 60 estão em x_1_deltas.txt:23,29,31-32,38-43,48,59-61,63,74. Os 12 candidatos a desconto parcial são:

| Colab | Dia | Queda |
|---|---|---:|
| 944 | 11/10 | 53,00 |
| 32 | 09/11 | 36,76 |
| 328 | 29/10 | 58,79 |
| 358 | 30/10 | 57,74 |
| 362 | 06/11 | 57,67 |
| 428 | 10/11 | 47,85 |
| 444 | 31/10 | 58,44 |
| 469 | 31/10 | 59,52 |
| 567 | 19/11 | 56,62 |
| 850 | 15/11 | 59,24 |
| 911 | 01/11 | 40,10 |
| 1051 | 19/11 | 46,88 |

Referências: x_1_deltas.txt:44,45,53-55,57-58,62,64,69,72,75.

Se todos tiverem cadastro de 60 minutos, flag False e a queda de normais representar a interseção efetiva, a opção B descontaria mais 87,40 minutos. Essa equivalência depende dos dados cadastrais e das batidas [nao verificado]. A D7 conserva o comportamento enquanto a questão estiver aberta. (x_5_clausulas.md:18, x_6_lei_aberta.txt:1.)

**Divergências do material.**

- A interseção entre os 22 casos x4 e os 55 casos x1 é 21. Col727 25/10, comp11, encontra-se somente em x4. (x_4_procedencia.txt:21, x_1_deltas.txt:21-75.)
- Os valores anteriores de normais dos col354 e col865 foram mascarados como `[cpf]`. A magnitude das mudanças permanece [nao verificado]. (x_1_deltas.txt:25,70.)
- As linhas subsequentes dos col37, col200 e col727 têm nove rubricas iguais a zero em ambas as versões. A transferência de trabalho necessita dos períodos atribuídos. (x_1_deltas.txt:47,51,68.)
- Os exemplos col1023 06/11 e col446 01/11 da pergunta de lei estão fora dos 55. Os 69 dias medidos em outro universo não determinam a incidência da questão neste conjunto. (x_6_lei_aberta.txt:1, x_1_deltas.txt:21-75.)

## 18/12 09:16 · sessao b614b0eaf4ef · O156 · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: Code executar teste e mutantes c2 | onde: app/chamados/veredito_lavrado.py:90

- D1 cumprida. O teste exige cabeçalho, uma linha por data publicada em ordem e uma linha `Total Trabalhado`. (`app/ponto/tests/test_razao_sobra_c11_sem_banco.py:364-370`)
- D2 cumprida. Alteração restrita ao teste indicado. (`app/ponto/tests/test_razao_sobra_c11_sem_banco.py:364-370`)
- Execução local interrompida por ausência de `django.db`. Resultado verde e morte dos mutantes [nao verificado]. [nao verificado]
- Ambos os diffs passaram em `git apply --check`. (`app/relatorios/pdf_espelho.py:695-702`)

### c2_duplica_dia

RED esperado pela repetição da primeira data (`app/ponto/tests/test_razao_sobra_c11_sem_banco.py:369`).

```diff
diff --git a/app/relatorios/pdf_espelho.py b/app/relatorios/pdf_espelho.py
--- a/app/relatorios/pdf_espelho.py
+++ b/app/relatorios/pdf_espelho.py
@@ -695,6 +695,7 @@
     if len(rows) == 1:
         rows.append(['—', '', 'Sem batidas no mes', ''] + ['']*len(_rub_on) + [''])
     else:
+        rows.insert(2, rows[1][:])
         # O156: soma dos minutos de cada dia que a coluna imprime. A folga e uma parcela do total.
         totais = [('Total Trabalhado', total_min)]
         if folga_min:
```

### c2_omite_total

RED esperado pela ausência do rótulo final (`app/ponto/tests/test_razao_sobra_c11_sem_banco.py:368`).

```diff
diff --git a/app/relatorios/pdf_espelho.py b/app/relatorios/pdf_espelho.py
--- a/app/relatorios/pdf_espelho.py
+++ b/app/relatorios/pdf_espelho.py
@@ -696,7 +696,7 @@
         rows.append(['—', '', 'Sem batidas no mes', ''] + ['']*len(_rub_on) + [''])
     else:
         # O156: soma dos minutos de cada dia que a coluna imprime. A folga e uma parcela do total.
-        totais = [('Total Trabalhado', total_min)]
+        totais = []
         if folga_min:
             totais.append(('Folga trabalhada (incluída no total)', folga_min))
         for rotulo, minutos in totais:
```

_4156 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
