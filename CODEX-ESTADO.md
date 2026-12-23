# CODEX-ESTADO

> Ultima resposta processada: **23/12/2026 08:15** · publicado em **23/12/2026 08:15** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 23/12 08:15 · sessao 15e693f4af2f · O121 · construtor · origem=Code

RESUMO: achado | proximo: Code certificar RED-CERTO e medir T1 na sombra | onde: app/colaboradores/services/calendario.py:211

## O121-GERAR-TXT-F2 — T1

Construção entregue na cópia. A carga da abertura chega ao simulador, com histórico integral, células, vínculos e overlays compartilhados. Cada candidato conserva seus dois pareamentos e suas próprias atas. `app/ponto/services/veredito_celula.py:388`, `app/ponto/turnos.py:3451`, `app/escala/utils.py:2093`.

Acrescentei `app/ponto/precedencia.py:333` aos arquivos inicialmente previstos para permitir que a precedência e a grade consumam o mesmo mapa integral de folgas lançadas.

**Relatório completo, incluindo os seis patches independentes:** [r.md](/tmp/tmp.8yLX7YQUYg/r.md).

## Consultas por fonte

Contagem estrutural do percurso T1. Medição efetiva depois da cura [nao verificado].

| Fonte | Antes/grade | Depois/abertura | Onde |
|---|---:|---:|---|
| Vínculos próprios | 1 | 1 | `app/ponto/turnos.py:3355` |
| Células, histórico e reserva | 1 | 1 compartilhada | `app/ponto/turnos.py:3345` |
| Marcos DNA | 1 | 0 adicional | `app/escala/utils.py:1575` |
| Pausas DNA | 1 | 0 adicional | `app/escala/utils.py:1576` |
| Foto mensal | 1 | 1 | `app/ponto/turnos.py:3419` |
| Células históricas, primeiro par | 1 | 0 adicional | `app/ponto/turnos.py:3218` |
| Vínculos históricos, primeiro par | 1–2 | 1–2 compartilhadas | `app/ponto/turnos.py:3400` |
| Folgas lançadas | 1 | 1 | `app/ponto/turnos.py:3426` |
| Ausência de folha | 1 | 1 | `app/ponto/turnos.py:3432` |
| Catálogo | 0–1 | 0–1 | `app/ponto/turnos.py:3437` |
| Justificativas | 1 | 1 | `app/ponto/turnos.py:3443` |
| Células históricas, segundo par | 1 | 0 adicional | `app/escala/utils.py:2093` |
| Vínculos históricos, segundo par | 1–2 | 0 adicional | `app/ponto/turnos.py:3451` |

O percurso mapeado passa de 12–15 consultas por grade para 7–9 consultas compartilhadas por abertura, quando todas essas fontes são necessárias. Atendimento efetivo ao teto de 3 segundos [nao verificado].

## col278

A sonda informa 969 consultas, 9.575 ms e um dia pendente. `x_3_frota_2312.txt:4`.

Se esse dia corresponde a uma chamada de Trabalhou, existem até dois ramos de candidato e cinco montagens de grade. A parcela bruta removível pelo T1 nesse percurso é de até 75 consultas. `app/ponto/services/veredito_celula.py:412-490`.

As quantidades efetivas de candidatos, grades e consultas removidas de col278 permanecem [nao verificado].

Há custo potencial fora do T1 na testemunha das perguntas, na composição de fechos e na derivação dos pares. A atribuição específica das consultas de col278 a esses caminhos está [nao verificado].

- `app/colaboradores/services/calendario.py:107-141`
- `app/chamados/services/materializacao.py:893-1100`
- `app/chamados/services/validacao.py:214-229`

## RED e mutantes

| Caso | Prova | Mutante |
|---|---|---|
| 1, 5 e 31 dias, igualdade das duas telas | `app/core/tests/test_selo_performance.py:495` | M1, M4 |
| Histórico integral, retratada e marca posterior | `app/ponto/tests/test_veredito_view.py:485` | M1, M2, M3, M4 |
| Dia perfeito e flip com eco | `app/ponto/tests/test_resolver_f1a.py:880`, `:909` | M4 |
| Noturno na virada e veto da competência seguinte | `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:748` | M1, M4 |
| Foto mensal, ausência parcial e justificativa | `app/ponto/tests/test_veredito_view.py:556` | M5, M6 |
| Duas pausas | `app/ponto/tests/test_veredito_view.py:604` | M4 |
| Reserva intermitente | `app/ponto/tests/test_veredito_view.py:644` | M4 |

Os patches estão também disponíveis individualmente:

- [M1.patch](/tmp/tmp.8yLX7YQUYg/M1.patch) — retira a propagação da carga.
- [M2.patch](/tmp/tmp.8yLX7YQUYg/M2.patch) — usa o histórico cortado por agora.
- [M3.patch](/tmp/tmp.8yLX7YQUYg/M3.patch) — introduz o lote cru no histórico.
- [M4.patch](/tmp/tmp.8yLX7YQUYg/M4.patch) — reutiliza os turnos de um candidato nos demais.
- [M5.patch](/tmp/tmp.8yLX7YQUYg/M5.patch) — trunca a foto mensal à janela.
- [M6.patch](/tmp/tmp.8yLX7YQUYg/M6.patch) — troca cobertura de folha por cobrança.

Os seis passaram em `git apply --check`. A morte de cada mutante na execução dos selos permanece [nao verificado].

## LEI-AKITA

LEI-AKITA: origem=`app/colaboradores/services/calendario.py:201`, testemunha=`app/ponto/services/veredito_celula.py:388`, RED=`app/core/tests/test_selo_performance.py:495`, quem-mais-le=calendário, gaveta, cartório, espelho, flip automático, fio, explicador e validação, juizes novos=0, padrao=Identity Map (`app/docs/GLOSSARIO.md:31`).

## Execução

- 83 testes sem banco passaram, incluindo os casos de flip e dia perfeito. `app/ponto/tests/test_resolver_f1a.py:880-955`
- AST dos dez arquivos modificados e `git diff --check` passaram.
- Seis testes de formulário ficaram bloqueados pela indisponibilidade de `django.template`. `app/ponto/tests/test_resolver_f1a_grade.py:24`
- Teto anterior de 20 consultas por dia preservado. `app/core/tests/test_selo_performance.py:288`
- RED em banco, suite integral, paridade com a base e desempenho da frota [nao verificado]. [nao verificado]

**Próximo passo da obra:** certificação do Code e medida de T1 isoladamente, conforme o apetite informado.

## 23/12 08:12 · sessao 5e0834978234 · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: achado | decisao: bloqueia | proximo: encerrar a fatia sem pouso | onde: app/ponto/services/fechamento.py:281-335

**1. Mesmo defeito de origem.** A1 e x_2 compartilham a admissão do mesmo par em duas fatias sobrepostas quando `_julgados` está vazio. A diferença está no efeito: A1 identifica crédito duplicado na folha; x_2 deduz duas pendências de 240 minutos na HE. A execução do contraexemplo permanece [nao verificado]. (`app/docs/CORTES.md:801`, `app/ponto/services/fechamento.py:281-335`, `app/ponto/services/espelho.py:771-773`).

**2. Alcance do corte.**

- **A favor da fila:** a volta aproxima a janela da lavra daquela utilizada pela folha. A causa é preexistente e tem destino expresso na O69. A nova sonda encontrou 98 dias sobrepostos, todos com célula, e zero casos. (`app/ponto/services/fechamento.py:1007-1009`, `app/ponto/services/espelho.py:1315-1323`, `app/docs/BACKLOG.md:1568`, `x_4_sonda_frota.txt:3-14`).
- **A favor do bloqueio:** o recorte passa a expor à Gestão de HE uma duplicação que a janela anterior excluía. É alinhamento da janela de apuração, com regressão deduzida na publicação. (`app/ponto/services/fechamento.py:281-335`, `app/ponto/services/espelho.py:1315-1323`, `CLAUDE.md:166-171`).

**3. Consequência persistente.**

- CXR elimina itens idênticos e contabiliza a repetição. (`app/ponto/services/cxr_na_lista.py:105-111`).
- HE soma as pontas. O admin pode gravar os 480 minutos como `minutos_na_decisao`, com trilha e recálculo. A recusa automática exige célula julgada, mas a revogação de recusa existente também consome o total apurado. (`app/ponto/services/he_pendente_lavrado.py:60-74,165-173`, `app/ponto/services/ponta_pequena.py:55-60`, `app/ponto/portas/he.py:66-85,228-250,542-550`).
- O retrato pode ser atualizado e a decisão pode ser trocada com trilha. A próxima lavra, por si só, não desfaz a decisão. Dinheiro efetivamente errado ou alteração de exportada [nao verificado]. (`app/ponto/services/he_pendente_lavrado.py:288-311`, `app/ponto/portas/he.py:72-95`).

**4. Decisão: mantenho x_1.** O corte preserva A1 como fatia latente da O69. A exposição nova de um número duplicado a uma porta de decisão continua sujeita ao PRINCIPIO, inclusive à cláusula «Dúvida bloqueia». Encerrar esta fatia sem pouso é compatível com manter A1 na fila, sem construtor. (`app/docs/CORTES.md:797,801`, `CLAUDE.md:166-171`).

## 23/12 08:08 · sessao 0bf9995d6fbe · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: achado | decisao: bloqueia | proximo: encerrar a fatia sem pouso | onde: app/ponto/services/fechamento.py:286-335

1. **Produtor.** Nas portas rotineiras examinadas, nenhum produtor foi identificado. A manutenção sob ordem permite criar o vínculo inativo e pular a regeneração. No uso padrão, regenera os dias, salvo competência protegida. O cron não recupera dias passados de vínculos inativos. (`app/colaboradores/services/vinculo.py:244-287,1065-1072`, `app/colaboradores/management/commands/corrigir_escala_retroativa.py:223-245`, `app/config/crons.py:1521`, `app/ponto/portas/celula.py:354-366,1511-1524`).

2. **Folha: DEPOIS.** O recorte aproxima a lavra do fechamento, expondo uma ambiguidade preexistente, expressamente registrada em fila. A igualdade financeira efetiva permanece [nao verificado]. (`app/ponto/services/fechamento.py:281-335,875-885,1007-1009`).

3. **Bloqueia pela cláusula “Dúvida bloqueia”.** Existe uma porta de manutenção capaz de produzir o estado. A exceção que permite enfileirar reprodução exclusivamente em memória exige ausência demonstrada de produtor. Dinheiro errado, alteração de exportada e corrupção efetiva [nao verificado]. (`CLAUDE.md:166-171`).

4. **Teto esgotado.** Encerrar a fatia sem pouso. Redução que preserve D-1 e D-2 e elimine o achado [nao verificado]. (`x_5_contrato.md:3,14-15`, `CLAUDE.md:277-283`). [nao verificado]

5. **Impacto atual.** 98 dias sobrepostos, zero pessoas no contraexemplo e zero minutos atribuíveis aos casos encontrados. A sonda não apura minutos trabalhados, dinheiro, exportadas nem validade da geradora. (`x_3_sonda_frota.txt:3-14`, `x_4_codigo_da_sonda.txt:8-29`, anexos).

## 23/12 08:07 · sessao 9bfe5c8e85ef · - · - · origem=Ronald (tmux)

- `gerar_celulas` roda às 05:50, na janela das competências correntes (`app/config/crons.py:467`, `app/ponto/management/commands/gerar_celulas.py:290-300,337-350`). **Não preenche o contraexemplo histórico**, pois os dois vínculos são inativos e o gerador pula dias até hoje de vínculos inativos (`app/ponto/portas/celula.py:1511-1524`).
- A regeneração explícita cria células ausentes dentro da vigência, inclusive de vínculo encerrado, salvo competência protegida (`app/ponto/portas/celula.py:186-195,300-303,354-366`).
- A correção retroativa está catalogada como ato excepcional sob ordem, fora da rotina (`app/config/crons.py:1521`). A porta do propositor fixa `novo_trecho=False` e usa a regeneração normal (`app/escala/services/propositor.py:765-771`).
- A execução efetiva dos crons permanece [nao verificado].

## 23/12 08:07 · sessao 60dd03f83ad1 · - · - · origem=Ronald (tmux)

**Q2 — DEPOIS**, quanto à seleção das fatias. O fechamento começa na competência e chama a mesma `apurar_por_fatia`. A célula histórica de 03/11 fica fora das duas fatias, deixando `_julgados` vazio e ambas apurando o intervalo. `app/ponto/services/fechamento.py:281-335,875-885,1007-1009`, `app/ponto/services/espelho.py:1238-1241,1318-1323`.

O recorte aproxima a lista da folha e expõe uma ambiguidade preexistente, expressamente posta em fila. `app/ponto/services/fechamento.py:295-298`. A igualdade efetiva dos minutos e valores pagos permanece [nao verificado].

## 23/12 08:04 · sessao 8593c76ad67e · DIA-DA-BATIDA-JUIZ-UNICO · verificador · origem=Code

RESUMO: achado | bloqueia 2 | fila 1 | proximo: colher ensaio integral e encerrar a volta com o contraexemplo | onde: app/ponto/services/fechamento.py:284-335

**1. Achado do construtor — procedente, bloqueia.** Existe produtor de sobreposição. `corrigir_escala_retroativa --novo-trecho` cria vínculo inativo com vigência declarada e permite pular a regeneração. A porta `editar_dia` permite criar uma célula isolada. `app/colaboradores/services/vinculo.py:1065-1072`, `app/colaboradores/management/commands/corrigir_escala_retroativa.py:194-245`, `app/ponto/portas/celula.py:772-793`.

Contraexemplo mínimo deduzido:

- Dois vínculos 12x36, iniciados em 01/11 e 02/11, ambos encerrados em 20/12, mesma âncora em 01/11. Única célula em 03/11. Corte em 02/12.
- Antes, `_julgados` restringe ambas as fatias e exclui os dias sobrepostos sem célula. Depois, `_julgados` fica vazio e ambas apuram esses dias. `app/ponto/services/fechamento.py:280-335`.
- Em 02/12, E05:30–S09:30, a previsão é de duas pendências de 240 minutos na folga. Em variante com trabalho em 03/12, a chegada 90 minutos antes do marco gera CXR e repetição. `app/escala/models.py:1439-1442`, `app/ponto/motor_calculo_v2.py:1691-1746,1956-1969`, `app/ponto/services/espelho.py:445-450`, `app/ponto/services/cxr_na_lista.py:105-111`.

Execução desse contraexemplo e ocorrência atual na frota [nao verificado]. A dúvida bloqueia pelo `CLAUDE.md:166-171`.

**2. Alimentação**

| Insumo | Verificação |
|---|---|
| Batidas | Carga igual, seleção por fatia diferente. `espelho.py:1086-1088`, `fechamento.py:399-402`. |
| Feriados | Conjunto do motor preservado. `espelho.py:1095-1096`. |
| Células, geradoras, vínculos | Carga histórica preservada, cobertura sujeita ao achado. `espelho.py:1114-1123`. |
| Folgas, ausências | Alimentação histórica preservada. `espelho.py:1134-1138`. |
| Previstas | Mesmo cálculo diário em D−1 até o fim. `_d_prev` conserva ambos os memos nesse intervalo. Dias anteriores perdem a alimentação antecipada. `espelho.py:1136-1138,1219-1227`. |
| CCT | Fonte e carimbo podem mudar. Os parâmetros atingem rubricas, sem alteração direta identificada nas duas listas. `core/regua_cct.py:459-478`, `ponto/motor_calculo_v2.py:3231-3239,3543-3567`. |
| Contexto FT | Continua associado ao motor da fatia, cuja cobertura pode mudar. `fechamento.py:425-426`. |
| Sobras | Builder preserva a janela histórica e a associação diária. Igualdade nas bordas complexas [nao verificado]. `espelho.py:485-490,509-526`, `escala/services/leitor_celula.py:321-334`. |

**3. Outros leitores.** Com a opção desligada, os argumentos efetivos permanecem iguais para tela, app, PDF e folha. Evento, lote e relavra compartilham a conta alterada. O export também consome o retrato HE publicado. `espelho.py:1274-1276,1312-1323`, `he_pendente_lavrado.py:91-96,148-151,298-311`, `app/folha/export.py:1129-1139`.

**4. Selos.** R1 prova forma. R2 prova regra, mas o vermelho na BASE morreu pela última asserção de forma. M3 morreu semanticamente. M6 morreu pela chamada mockada, antes das asserções de resultado — fila 1. M4 também teve erros de chave ausente, além das falhas legítimas. C1/C2/C4/C5 verificam comportamento, C8 verifica o consumidor simulado. `app/ponto/tests/test_lavra_da_noite_so_a_competencia.py:144-267`, `x_5_placar.txt:1-9` (anexo).

**5. Dinheiro.** O diff muda os minutos que alimentam portas existentes de recusa e revogação. A revogação grava decisão, trilha e dispara fechamento e relavra. A igualdade financeira permanece [nao verificado]. `ponta_pequena.py:98-105`, `he_pendente_lavrado.py:165-173`, `app/ponto/portas/he.py:438-453,542-550`.

**6. Pouso.** Segundo bloqueio: falta comprovar a entrega obrigatória — igualdade integral dos dois comandos reais, decisões, gravados, exportadas, ganho efetivo, consultas, suíte inteira, censo e opus final [nao verificado]. O placar fornecido comprova 179 testes e sete mutantes abatidos (`x_5_placar.txt:1-9`, anexo). Portão obrigatório em `CLAUDE.md:166-178`. [nao verificado]

## 23/12 08:00 · sessao 875be64cdd8d · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: achado | proximo: encaminhar os quatro saldos à bateria v3 e encerrar a fatia 2/2 | onde: app/docs/BACKLOG.md:2955

**A fatia 2/2 não justifica abrir construtor.** O calculador lavra a versão oráculo, enquanto calendário e exportação consomem a versão motor. O destino existente é a bateria v3. `app/ponto/services/fechamento.py:1519-1551`, `CLAUDE.md:268-283`.

### S1 — Noturno prorrogado após a pausa

- **Hoje:** defeito do calculador. O motor preserva os 420 minutos-relógio. O oráculo divide o par pela pausa, perdendo 180 minutos de prorrogação. Regra L-035. `app/ponto/motor_calculo_v2.py:1109-1112`, `app/ponto/calculador/regras.py:82-89`, `app/docs/LEIS.md:85`.
- **Impacto:** dos 341 carimbados com noturno positivo, nenhum tem prorrogação ativa e todos passam na conta do relógio pela regra. Incidência de S1 fora desse recorte [nao verificado]. `x_3_universo_b1.txt:18-32`.

### S2 — Intrajornada da FT no dia misto

- **Hoje:** defeito do calculador. O motor soma a intra normal e a da FT. O oráculo usa a intra carimbada como valor do dia e perde os 60 minutos da FT no contraexemplo. A regra está decidida pelo corte FOLGA-TRABALHADA-NAO-APAGA-RUBRICA, item 2. `app/ponto/motor_calculo_v2.py:399`, `app/ponto/calculador/alimentacao.py:626-638`, `app/ponto/calculador/regras.py:885-896,1006-1010`, `app/docs/PROMPTS.md:299`.
- **Impacto:** zero mistos nos 483 carimbados da comp 11 e 467 da comp 12. Fora desse recorte [nao verificado]. `x_3_universo_b1.txt:2,4,6,8`.

### S3 — FT no trabalhado da L-093

**Hoje:** permanece a divergência. O motor soma períodos normais, dando teto 30. A releitura acrescenta a FT, dando teto zero. A cura d45c06645 exclui dias com FT do novo desconto de duração. `app/ponto/motor_calculo_v2.py:1163,1240-1245,1400-1402`, `app/ponto/calculador/periodo.py:830-835`.

**Candidatas à resposta de lei**

- L-093 define o teto pelo trabalhado do dia, sem explicitar a composição normal + FT. `app/docs/LEIS.md:113`.
- L-084 e FOLGA-TRABALHADA-NAO-APAGA-RUBRICA extinguem a pontualidade da própria FT, sem decidir sua contribuição ao teto do período normal. `app/docs/LEIS.md:118`, `app/docs/PROMPTS.md:299`.
- L-085 determina o dia da jornada. L-097 e L-TETO-USA-O-TRABALHADO-REAL tratam do minuto bloqueado pela janela. `app/docs/LEIS.md:119,117`, `app/docs/PROMPTS.md:14`.
- TETO-PAUSA-BATIDA-2212-0110 resolve exclusivamente a dedução da pausa por duração. `app/docs/CORTES.md:1018-1023`.

**Lacuna confirmada:** Ronald retirou expressamente a afirmação de que 30 era o número da lei, preservou o motor b1 e deixou a pergunta no BACKLOG. `app/docs/PROMPTS.md:4215`.

Impacto observado de zero dias mistos carimbados. Impacto nos demais dias mistos [nao verificado]. `x_3_universo_b1.txt:2,4,6,8`.

### S4 — Fator noturno da col174

- **Hoje:** defeito do calculador. O motor aplica corretamente 60/52,5 no 6x1. A cláusula 38-d afasta a hora reduzida exclusivamente no 12x36. O calculador conserva o parâmetro mensal mesmo após resolver a escala diária. `app/docs/LEIS.md:86`, `app/core/regua_cct.py:470-472`, `app/ponto/calculador/alimentacao.py:479-495,597-608,653`.
- **Impacto:** comp 11, uma pessoa, dois dias, 69,06 minutos divergentes. Comp 12, zero entre carimbados. O RELATO identifica col174 em 07 e 14/11. Os 76 dias 6x1 examinados têm fator correto no motor. `x_3_universo_b1.txt:6,30`, `app/docs/RELATO.md:12321,12325`.

### Contagem que falta

- S1 — comparar `rubricas_por_dia` com `calcular_noturnas` nos pares efetivos com pausa recortada e prorrogação ativa. `app/ponto/calculador/alimentacao.py:650-653`, `app/ponto/motor_calculo_v2.py:1095`.
- S2 — agrupar normal e FT pelo dia da jornada, filtrar carimbo e comparar a intra do oráculo com a soma dos períodos. `app/ponto/motor_calculo_v2.py:321,399`.
- S3 — nos dias mistos, medir ambas as opções do teto pela função real, variando somente a contribuição da FT ao trabalhado. `app/ponto/motor_calculo_v2.py:1205,1400-1402`.
- S4 — comparar réguas por fatia e minutos legais com relógio igual, isolando a diferença do fator. `app/ponto/calculador/nucleo.py:328-335`, `app/ponto/calculador/alimentacao.py:653`.
- Em todos, contar pessoas distintas, dias e minutos por competência, incluindo não carimbados. A sonda registra 248 ocorrências de erro e 356 lacunas. Cobertura integral e dinheiro exportado [nao verificado]. `x_3_universo_b1.txt:2,4,6,8`.

### Fechamento

| Saldo | Afeta | Dono | Saída | O que falta |
|---|---|---|---|---|
| S1 | 180 min no caso de papel | Calculador | Bateria v3 | Incidência real [nao verificado] |
| S2 | 60 min no caso de papel | Calculador | Bateria v3 | Incidência real [nao verificado] |
| S3 | Teto 0 ou 30 | Ronald, questão de lei | Bateria v3, caso pendente | Resposta da lei (`PROMPTS.md:4215`) |
| S4 | 1 pessoa, 2 dias, 69,06 min no oráculo (`x_3_universo_b1.txt:6`) | Calculador | Bateria v3 | Extensão do defeito [nao verificado] |

**Teto de construção: zero voltas.** A bateria existente admite caso com dúvida de lei como `skip` acompanhado da pergunta. `app/docs/BACKLOG.md:1779`. Encerrar a fatia como obra independente, conforme `CLAUDE.md:268-283`.

## 23/12 07:59 · sessao 37db3204be3b · - · - · origem=Ronald (tmux)

RESUMO: achado | proximo: encerrar fatia 2/2 como obra e destinar os saldos à v3 | onde: CLAUDE.md:259-285

**Apetite: zero voltas novas.** O oráculo já tem retirada determinada pelo corte APOSENTA-ORACULO-1112-1645. Sua lavratura é sombra, e a folha consome a versão motor. `app/docs/PROMPTS.md:3766`, `app/ponto/services/fechamento.py:1517-1553`.

### S1 — Noturno prorrogado

O defeito permanece no calculador. O motor mede o par integral descontando a pausa (420 min). `segmentos_do_motor` divide o par e perde a prorrogação no segmento 05h–08h (240 min no total). `periodo.reler` conserva a medição integral. `app/ponto/motor_calculo_v2.py:1110-1113`, `app/ponto/calculador/alimentacao.py:154-176`, `app/ponto/calculador/regras.py:82-89`, `app/ponto/calculador/periodo.py:508-511`.

L-035 e L-032 respondem o caso. Saída: bateria v3. `app/docs/LEIS.md:82,85,138`.

### S2 — Intrajornada da FT no dia misto

Defeito permanece no calculador. O carimbo do período normal fornece zero de intra ao dia inteiro. A partição FT omite essa rubrica, enquanto o motor e o DiaPago somam os 60 minutos do contraexemplo. `app/ponto/calculador/alimentacao.py:150-153,390-433,626-636`, `app/ponto/calculador/regras.py:885-894`, `app/ponto/motor_calculo_v2.py:399`, `app/ponto/services/dia_pago.py:225-242`.

A regra está expressa na L-031 e no corte FOLGA-TRABALHADA-NAO-APAGA-RUBRICA. Saída: bateria v3. `app/docs/LEIS.md:79`, `app/docs/PROMPTS.md:299`.

### S3 — Teto da pontualidade no misto

Motor continua com teto 30, pois agrega somente `resultado.periodos`. A releitura agrega normal e FT, chegando a zero. A cura da pausa batida exclui o misto. `app/ponto/motor_calculo_v2.py:1163-1169,1240-1245,1400-1402`, `app/ponto/calculador/periodo.py:830-836`.

Candidatas à resposta da lei:

- **L-093** — estabelece previsto menos trabalhado do dia. A composição desse trabalhado permanece indeterminada. `app/docs/LEIS.md:113`.
- **L-084 e corte FOLGA-TRABALHADA-NAO-APAGA-RUBRICA** — definem pontualidade contra marcos e rubricas próprias da FT. O corte trata a antecipada da própria FT. `app/docs/LEIS.md:118`, `app/docs/PROMPTS.md:299`.
- **L-085 e L-086** — definem dia da jornada e dobra, respectivamente. `app/docs/LEIS.md:119-120`.
- **L-097 e L-TETO-USA-O-TRABALHADO-REAL** — tratam minutos fora da janela de HE. `app/docs/LEIS.md:117`, `app/docs/PROMPTS.md:14`.
- **TETO-PAUSA-BATIDA-2212-0110** — restringe a cura à pausa por duração elegível. `app/docs/CORTES.md:1021-1022`.
- **Resposta de 21/12, 22:26** — retira expressamente o gabarito de 30 e mantém o comportamento do motor naquele pouso. `app/docs/PROMPTS.md:4215`.

**Lacuna confirmada.** Saída: caso pendente de resposta na bateria v3, conforme L-110. `app/docs/LEIS.md:138`.

### S4 — Fator da col174

Motor aplica corretamente o fator 60/52,5 no 6x1. O calculador obtém uma única régua para o recorte inteiro, embora resolva o vínculo por dia. Essa divergência de alimentação permanece possível. A causa específica na col174 está [nao verificado]. `app/core/regua_cct.py:467-472`, `app/ponto/calculador/alimentacao.py:478-495,596-605`, `app/ponto/services/fechamento.py:987-994,1103-1107`.

L-036 restringe a hora de 60 minutos ao 12x36. Saída: bateria v3. `app/docs/LEIS.md:86,138`.

### Quanto afeta

- **Cobertura:** 950 dias carimbados, 483 na comp 11 e 467 na 12. Zero mistos nesse recorte. São 665 colaboradores somados nas quatro partes, 987 pares colaborador-competência OK e 248 erros. `x_3_universo_b1.txt:5,12,19,26`.
- **S1 e S4:** comp 11 apresenta dois dias carimbados com noturno divergente, de uma pessoa. Minutos e atribuição causal [nao verificado]. O RELATO registra zero prorrogações em 341 dias noturnos e col174 em 07 e 14/11 com fator divergente. A confirmação pelos trechos raspados está [nao verificado]. `app/docs/RELATO.md:12323-12325`.
- **S2 e S3:** zero incidências entre os carimbados mistos observados. Dias mistos sem carimbo, erros da sonda e minutos fora desse recorte [nao verificado]. `x_3_universo_b1.txt:5,12,19,26`.

**Contagem que decide**, pela função real:

- Usar os períodos de `apurar_por_fatia`, agrupados pelo dia da jornada. `app/ponto/services/fechamento.py:167`, `app/ponto/calculador/alimentacao.py:89-94`.
- S1: medir divergência de noturno prorrogado entre par integral e segmentos. `app/ponto/calculador/periodo.py:486-511`, `app/ponto/calculador/regras.py:82-89`.
- S2: comparar a intra somada dos períodos normais e FT com `rubricas_por_dia`. `app/ponto/motor_calculo_v2.py:399`, `app/ponto/calculador/alimentacao.py:436`.
- S3: contar todos os mistos cujo desconto efetivo difere entre os dois tetos. `app/ponto/motor_calculo_v2.py:1387-1415`, `app/ponto/calculador/periodo.py:830-836`.
- S4: comparar minutos noturnos legais pela régua da fatia e pela régua do calculador. `app/ponto/services/fechamento.py:987-994`, `app/ponto/calculador/regras.py:88-89`.
- Consolidar pessoas, dias e minutos absolutos por competência, registrando lacunas. O x₄ agrega resultados já produzidos. `x_4_sonda_universo.txt:14-27`.

### Saída consolidada

| Saldo | Afeta | Dono | Saída | O que falta |
|---|---|---|---|---|
| S1 | 180 min no caso teórico | Calculador (`regras.py:82-89`) | v3 | Incidência real [nao verificado] |
| S2 | 0 mistos carimbados | Calculador (`alimentacao.py:150-153`) | v3 | Cobertura dos erros [nao verificado] |
| S3 | 0 mistos carimbados | Lei (`PROMPTS.md:4215`) | v3, pergunta pendente | Gabarito 0 ou 30 |
| S4 | 2 dias divergentes na comp 11, causa [nao verificado] | Calculador (`alimentacao.py:478-495`) | v3 | Minutos e causa da col174 [nao verificado] |

**Encerra a fatia como obra independente.** A lista do DP existente permanece a indicada no BACKLOG, sem novo caso financeiro comprovado por estes saldos. `app/docs/BACKLOG.md:2955`, `CLAUDE.md:265-285`.

## 23/12 07:58 · sessao 9d9b66cb8d4c · - · - · origem=Ronald (tmux)

**S4 — calculador, caso na bateria v3.**

- Motor correto pela L-036, cuja cláusula 38-d afasta a hora reduzida somente no 12x36. O 6x1 mantém o fator 60/52,5. `app/docs/LEIS.md:86`, `app/core/regua_cct.py:470-472`, `app/ponto/motor_calculo_v2.py:1110-1118`, `app/ponto/tests/test_cl38d_hora_reduzida_12x36.py:140-148`.
- O calculador ainda lê a CCT uma vez pela escala do chamador e propaga o fator mensal mesmo após resolver o vínculo diário. `app/ponto/calculador/alimentacao.py:479-495,597-608,653`. A fórmula está correta em `app/ponto/calculador/regras.py:88-89`.
- X3 registra 1 pessoa, 2 dias, 69,06 minutos divergentes na comp 11 e zero na 12 entre carimbados. A identificação de col174 em 07 e 14/11 consta de `app/docs/RELATO.md:12321,12325`. Os 76 dias 6x1 da conta x5 têm fator correto no motor. Causalidade individual do fator mensal e incidência fora dos carimbados [nao verificado].
- Contagem faltante: por fatia real, comparar `cct_do_motor` com a CCT usada por `rubricas_por_dia`; com relógio igual, somar diferenças de minutos legais, agrupar por pessoa/dia/competência, incluir não carimbados e lacunas. `app/ponto/services/fechamento.py:981-1010`, `app/ponto/calculador/nucleo.py:328-335`, `app/ponto/calculador/alimentacao.py:653`.
- Saída pela bateria v3, conforme `CLAUDE.md:268-272`. Exportação lê a lavra do motor e o calculador lavra a versão oráculo. `app/ponto/services/fechamento.py:1519-1551`.

## 23/12 07:58 · sessao a12e48f21a22 · - · - · origem=Ronald (tmux)

**S2 — Caso na bateria do motor v3.** O defeito permanece no oráculo: o mapa conserva a intra do período pré-assinalado, e a partição FT não restitui a intra da folga. Motor e DiaPago somam ambos os períodos. `app/ponto/calculador/alimentacao.py:150-153,390-433,626-638`, `app/ponto/calculador/regras.py:885-896,1006-1010`, `app/ponto/motor_calculo_v2.py:399`, `app/ponto/services/dia_pago.py:197,227`.

A regra está decidida pelo aval FOLGA-TRABALHADA-NAO-APAGA-RUBRICA, item 2, `app/docs/PROMPTS.md:299`.

Dos 483 dias carimbados na comp 11 e 467 na comp 12, nenhum misto comprovado no x3. A medida histórica de 13 pessoas e 18 dias mistos não identifica pré-assinalação nem intra FT. `app/docs/CORTES.md:974`. Incidência fora da amostra [nao verificado].

Contagem necessária: agrupar períodos normais e FT por `resultado.dia_da_jornada`, selecionar dias com ambas as parcelas e carimbo pré-assinalado, comparar intra de `rubricas_por_dia` à soma dos períodos, contar pessoas, dias e minutos absolutos e assinados por competência. `app/ponto/motor_calculo_v2.py:2877-2879,2911-2913,399`, `app/ponto/services/fechamento.py:1528-1535`.

Cabe na saída existente da entrada de obra, sem abrir construtor. `CLAUDE.md:263-283`.

## 23/12 07:58 · sessao 687176e58922 · - · - · origem=Ronald (tmux)

**S1 — calculador/oráculo, defeito ainda presente.** O motor e `reler` preservam o par integral, resultando em 420 minutos. O oráculo recebe segmentos partidos pela pausa e perde 180 minutos de prorrogação. `motor_calculo_v2.py:105-118,1109-1112`; `calculador/periodo.py:501-511`; `calculador/alimentacao.py:154-176,650-653`; `calculador/regras.py:82-89,976-983`.

A sonda mostra 1 pessoa, 2 dias e 69,0595 minutos divergentes entre carimbados da comp11. Comp12 zero. Nos 341 dias com noturno positivo examinados pela regra, todos têm prorrogação desativada. Incidência específica de S1 e valores exportados [nao verificado]. Anexos x_3 e x_5.

**Saída:** caso na bateria V3, pela L-035 e L-110. A lavratura do oráculo é sombra isolada do motor que paga. `app/docs/LEIS.md:85,138`; `app/docs/BACKLOG.md:1779`; `app/ponto/services/fechamento.py:1514-1555`.

Para decidir a incidência, chamar `rubricas_por_dia` e `MotorBase.calcular_noturnas` nas duas competências, por par efetivo com carimbo, pausa descontada e flag de prorrogação ativa. Comparar relógio separadamente do fator legal e somar divergências por dia, colaborador e competência, declarando erros e lacunas. `calculador/alimentacao.py:436-653`; `motor_calculo_v2.py:1109-1112`.

## 23/12 07:54 · sessao 4b9b5536f09a · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

RESUMO: achado | proximo: Code executar C2 e suíte | onde: app/ponto/tests/test_lavra_da_noite_so_a_competencia.py:210

**Diff** (`app/ponto/tests/test_lavra_da_noite_so_a_competencia.py:193-211`)

```diff
-        """L-085: o plantão anterior e o par do novo vínculo têm seus próprios dias."""
+        """Pela L-085, cada jornada pertence ao seu dia de início.
+
+        Pela L-032, em 20/11 são 720 menos 60 min de pausa batida (660).
+        Em 21/11 são 300 menos 15 min de pausa cadastrada (285).
+        """
-        self.assertEqual(300, self._minutos_por_jornada(atual).get(INI_12))
+        self.assertEqual(285, self._minutos_por_jornada(atual).get(INI_12))
```

**Contas pela regra** (L-032 e L-085, `app/docs/LEIS.md:82,119`)

- **20/11:** 19h às 07h = 720 − 60 de pausa batida (04h30 às 05h30) = **660 min**. `app/ponto/tests/test_lavra_da_noite_so_a_competencia.py:55-58,88-94`.
- **21/11:** 15h às 20h = 300 − 15 de pausa cadastrada (17h às 17h15) = **285 min**. `app/ponto/tests/test_lavra_da_noite_so_a_competencia.py:61-65`.

O diff se limita ao C2 e preserva as três asserções exatas, inclusive a do novo vínculo. `app/ponto/tests/test_lavra_da_noite_so_a_competencia.py:209-211`.

**Mutante proposto:** retornar `()` imediatamente em `_pausa_pre_assinalada`, suprimindo o desconto da pausa pré-assinalada. O C2 deverá reprovar com 300 contra 285. `app/ponto/motor_calculo_v2.py:2157,3663-3677`. [nao verificado]

**Verificação:** sintaxe AST e `git diff --check` aprovados. Execução do C2, suíte e mutante [nao verificado]. [nao verificado]

## 23/12 07:48 · sessao f344fac16a91 · ESMERIL-DA-FABRICA · construtor · origem=Code

RESUMO: verde | proximo: Code certifica suite, RED e mutantes; opus verifica | onde: bin/tests/test_registro_job.sh:1192

Entrega completa em [r.md](/tmp/tmp.vKJVkTwtCn/r.md), com os nove bloqueios, as asserções vermelhas na BASE, os trechos antes e depois de cada mutante e o diff.

**Resultados locais**

- 25 casos verdes no controle.
- 16 casos vermelhos por asserção na BASE.
- 18 execuções de mutantes vermelhas por asserção.
- `bash -n`, `py_compile` e `git diff --check` passaram.

`bin/tests/test_registro_job.sh:1192`.

O diff contra a main ficou vazio nos três scripts da sombra. Foram alterados exclusivamente os nove arquivos autorizados.

```text
9 files changed, 604 insertions(+), 892 deletions(-)
```

A quantidade de avisos perdidos quando escritor e canal falham simultaneamente fica declarada como desconhecida na medida. `bin/registro_job.py:761`.

Certificação independente, efeito em produção e IO físico ininterruptível [nao verificado].

## 23/12 07:47 · sessao 87888f8bab16 · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

RESUMO: achado | proximo: verificador executar REDs, mutantes e conferir sobreposicao | onde: app/ponto/services/fechamento.py:284

### Entrega

- Recorte da apuração aplicado nas duas lavras. `app/ponto/services/espelho.py:1319`, `app/ponto/services/he_pendente_lavrado.py:87`, `app/ponto/services/cxr_na_lista.py:79`.
- R1, R2 e os seis controles escritos em [test_lavra_da_noite_so_a_competencia.py](ponto/tests/test_lavra_da_noite_so_a_competencia.py:144).
- Sintaxe dos quatro arquivos e aplicabilidade dos sete patches conferidas localmente. Execução dos testes [nao verificado]. [nao verificado]

**LEI-AKITA:** origem=espelho.py:1319, testemunha=autoridade_do_periodo:1034, RED=R1/R2, quem-mais-le=admin, app, PDF, folha e relavra individual, juizes novos=0, padrao=Single Source of Truth.

### D-3, D-4 e D-5

**D-3.** A carga histórica conserva vínculos, células, batidas, feriados, efeitos de ausência e folgas. O builder também conserva seu início de carga. O contexto da FT continua associado ao motor da respectiva fatia. `app/ponto/services/espelho.py:509,1086-1138,1199-1226`, `app/ponto/services/fechamento.py:425-426`.

**Achado pendente:** `_julgados` depende do intervalo da fatia. Uma sobreposição com célula apenas antes da competência pode mudar a cobertura dos dias internos sem célula quando a janela encolhe. A confirmação executada desse caso e sua ocorrência na frota estão [nao verificado]. A resolução reside em arquivo fora do escopo desta construção. `app/ponto/services/fechamento.py:284-335`.

O diff reutiliza as consultas existentes. A contagem efetiva por pessoa, inclusive a recuperação do vínculo na nova borda, está [nao verificado]. `app/ponto/services/fechamento.py:268-278`.

**D-4.** A leitura indica que a régua CCT alcança as rubricas de excedente, noturno e dobra. A pendência integral lê minutos trabalhados, enquanto CXR lê as pontas e marcos. `app/core/regua_cct.py:459-478`, `app/ponto/motor_calculo_v2.py:1726-1746,1810-1883,3231-3239,3543-3569`. Prova executada [nao verificado].

**D-5.** A publicação sem dia continua entrando em `sem_dia`. O contador `fora_da_competencia` pode diminuir pela redução das publicações históricas recebidas, conforme esperado. `app/ponto/services/cxr_na_lista.py:85-111,128-129`.

### Mutantes

| Mutante | Asserção que deve matá-lo |
|---|---|
| M1 — opção ignorada | R1, início das lavras, teste:157 | [nao verificado]
| M2 — default verdadeiro | R1, piso da tela, teste:157 | [nao verificado]
| M3 — perda da foto anterior | R2, 240 minutos e sentido `dia`, teste:172 | [nao verificado]
| M4 — início em D+1 | R1, início da competência, teste:157 | [nao verificado]
| M5 — `periodo_exato` | C5, presença do último dia, teste:244 | [nao verificado]
| M6 — encolhimento dos vínculos | C3, carga do vínculo encerrado, teste:220-221 | [nao verificado]
| M7 — descarte sem dia | C8, total e `sem_dia`, teste:260-262 | [nao verificado]

Morte de cada mutante por execução [nao verificado]. Os patches abaixo passaram em `git apply --check` sobre a cópia construída.

**M1**

```diff
--- a/app/ponto/services/espelho.py
+++ b/app/ponto/services/espelho.py
@@ -1316,9 +1316,6 @@
         vis_ini, vis_fim = apur_ini, ate_ontem(apur_fim, hoje=hoje)
     else:
         vis_ini, vis_fim = min(piso_visual(colaborador, hoje), apur_ini), hoje
-        if inicio_na_competencia:
-            carga['inicio_carga'] = vis_ini
-            vis_ini = apur_ini
     # A AUTORIDADE E UMA SO (E4-CALENDARIO): esta tela nao monta mais o motor, ela o pede.
     _aut = autoridade_do_periodo(colaborador, vis_ini, vis_fim, **carga)
     batidas, feriados, esc = _aut.batidas, _aut.feriados, _aut.esc
```

**M2**

```diff
--- a/app/ponto/services/espelho.py
+++ b/app/ponto/services/espelho.py
@@ -1273,7 +1273,7 @@

 def espelho_do_colab(colaborador, hoje: 'datetime.date', apur_ini, apur_fim, *, ano=None,
                      modo_gestor=False, agora, periodo_exato=False, lavratura_parcial: bool = False,
-                     inicio_na_competencia=False):
+                     inicio_na_competencia=True):
     """BUG 139 (14/09): FONTE UNICA do espelho -- a tela do admin e o app do colaborador leem daqui.

     Antes o app montava o proprio motor sobre o MES CIVIL inteiro com a escala do vinculo ATIVO, e contava
```

**M3**

```diff
--- a/app/ponto/services/espelho.py
+++ b/app/ponto/services/espelho.py
@@ -1131,7 +1131,7 @@
     # recebia -- `regua_para` julgava pelo ciclo DESCONHECIDO. Nenhum deles perde resposta.
     esc = vinculo_do_dia(colaborador.pk, fim, _escalas, celulas=_celulas)
     tipo_escala = esc.tipo_escala if esc else None
-    _folgas = _folgas_per([_e.pk for _e in _escalas], inicio_carga, fim)
+    _folgas = _folgas_per([_e.pk for _e in _escalas], ini, fim)
     _ef_aus = _efeitos_aus(colaborador, inicio_carga, fim)
     inicio_previsto = max(inicio_carga, ini - _dt.timedelta(days=1))
     _previstas = _prev_per(_escalas, inicio_previsto, fim, celulas=_celulas, folgas=_folgas,
```

**M4**

```diff
--- a/app/ponto/services/espelho.py
+++ b/app/ponto/services/espelho.py
@@ -1318,7 +1318,7 @@
         vis_ini, vis_fim = min(piso_visual(colaborador, hoje), apur_ini), hoje
         if inicio_na_competencia:
             carga['inicio_carga'] = vis_ini
-            vis_ini = apur_ini
+            vis_ini = apur_ini + datetime.timedelta(days=1)
     # A AUTORIDADE E UMA SO (E4-CALENDARIO): esta tela nao monta mais o motor, ela o pede.
     _aut = autoridade_do_periodo(colaborador, vis_ini, vis_fim, **carga)
     batidas, feriados, esc = _aut.batidas, _aut.feriados, _aut.esc
```

**M5**

```diff
--- a/app/ponto/services/he_pendente_lavrado.py
+++ b/app/ponto/services/he_pendente_lavrado.py
@@ -84,5 +84,5 @@
     no evento (`minutos_fora_por_dia`). Dois filtros da mesma janela divergem no dia em que um deles mudar."""
     from ponto.services.espelho import espelho_do_colab
     esp = espelho_do_colab(colaborador, fim, ini, fim, ano=ano, agora=agora,
-                           inicio_na_competencia=True)
+                           periodo_exato=True)
     return [(dd, d) for d in (esp.get('dias') or []) for dd in (data_do_dia(d),) if dd is not None and ini <= dd <= fim]
--- a/app/ponto/services/cxr_na_lista.py
+++ b/app/ponto/services/cxr_na_lista.py
@@ -76,7 +76,7 @@
                 try:
                     c = Colaborador._base_manager.select_related('empresa').get(pk=pk)
                     esp = espelho_do_colab(c, hoje, ini, fim, agora=agora,
-                                           inicio_na_competencia=True)
+                                           periodo_exato=True)
                     publicados = getattr(esp.get('resultado'), 'dias_cadastro_x_realidade', None) or [] [nao verificado]
                     ins = None
                     for x in publicados: [nao verificado]
```

**M6**

```diff
--- a/app/ponto/services/espelho.py
+++ b/app/ponto/services/espelho.py
@@ -1117,7 +1117,7 @@
     # O VINCULO DO DIA PODE ESTAR FORA DA JANELA e a celula o nomeia (O69, 26/09): aqui as celulas ja
     # estao carregadas ANTES, entao a geradora entra pela PORTA (`mais=`) -- e nao pelo remendo que o
     # PDF ainda carrega por ter a ordem invertida (lapide em `pdf_espelho.py:304-318`).
-    _escalas = sorted(_esc_per(colaborador.pk, inicio_carga, fim,
+    _escalas = sorted(_esc_per(colaborador.pk, ini, fim,
                                mais={g for g in (getattr(c, 'escala_geradora_id', None)
                                                  for c in _celulas.values()) if g}),
                       key=lambda _e: _e.data_inicio)
```

**M7**

```diff
--- a/app/ponto/services/cxr_na_lista.py
+++ b/app/ponto/services/cxr_na_lista.py
@@ -85,6 +85,8 @@
                         it = {'colab': pk, 'empresa': emp.pk, 'competencia': comp, 'data': None, 'ec': None,
                               'template_id': None, 'dono': None}
                         it.update({k: _txt(x.get(k)) for k in _CAMPOS_DO_MOTOR if x.get(k) is not None})
+                        if x.get('dia') is None:
+                            continue
                         if x.get('dia') is not None:
                             d = x['dia'] if isinstance(x['dia'], datetime.date) else \
                                 datetime.date.fromisoformat(str(x['dia'])[:10])
```

### Portão pendente

RED na BASE, controles, suíte inteira, mutantes executados, censo, igualdade integral das duas lavras, ganho de tempo e opus final [nao verificado]. [nao verificado]

**Pouso depende da conferência do achado D-3 pelo verificador.** `app/ponto/services/fechamento.py:284-335`.

## 23/12 07:34 · sessao b1d977c16f6c · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

RESUMO: vermelho | proximo: resolver D-5 | onde: app/ponto/services/cxr_na_lista.py:84

### D-5 — condição de parada

O recorte elimina publicações históricas sem dia exigidas pelo brief.

- O motor pode publicar `dia=None` quando a entrada não consta do mapa do juiz. `app/ponto/motor_calculo_v2.py:2385`
- A janela menor impede a apuração dos períodos anteriores, antes mesmo de calcular sua pontualidade. `app/ponto/motor_calculo_v2.py:2848`
- A lavra atual conserva itens sem dia, inclusive na contagem. O selo exige essa publicação. `app/ponto/services/cxr_na_lista.py:84-110,127` e `app/ponto/tests/test_cxr_tela_le_o_motor.py:208-218`

Preservar as folgas e os vínculos é insuficiente para recuperar essa publicação histórica. A existência de ocorrências concretas na frota está [nao verificado].

O contador `fora_da_competencia` pode diminuir, conforme esperado. `app/ponto/services/cxr_na_lista.py:95-97`

### D-3 — alimentação

- **Vínculos e folgas.** Exigem a carga histórica, inclusive as células que nomeiam vínculos geradores. `app/ponto/services/espelho.py:1108-1131,1223-1253`
- **Células.** Podem afetar a atribuição na borda pela alimentação da geometria. `app/ponto/services/fechamento.py:355-389`
- **Ausências e feriados.** A cobertura é resolvida por data. `app/ponto/turnos.py:2872-2926` e `app/core/feriados.py:135-169`
- **Contexto da folga trabalhada.** Associado ao período e ao motor da respectiva fatia. `app/ponto/services/fechamento.py:425-426`

Equivalência integral [nao verificado].

### D-4 — régua CCT

Nenhuma dependência direta dos parâmetros convencionais foi encontrada nos campos-alvo. Os minutos trabalhados são registrados antes da conversão noturna. `app/core/regua_cct.py:459-478` e `app/ponto/motor_calculo_v2.py:3231-3239,3691-3696`

Resultado executado [nao verificado].

### Encerramento

**LEI-AKITA** — juízes novos=0, padrão=Single Source of Truth. `app/ponto/services/cxr_na_lista.py:8-20`

Quem mais lê — espelho admin, app, PDF, folha e relavra individual. `app/ponto/views.py:164`, `app/api/views.py:1314`, `app/relatorios/pdf_espelho.py:240`, `app/folha/porta_export.py:545`, `app/ponto/services/he_pendente_lavrado.py:300`

Construção interrompida pelo portão D-5. Cópia limpa conforme `git status --short`.

Pendentes cura, REDs, controles, patches dos sete mutantes, suíte, censo, igualdade da frota e verificação final [nao verificado]. [nao verificado]

## 23/12 07:32 · sessao e97642c0c7af · ORDEM-CADASTRO-CELULA · leitura · origem=Code

RESUMO: vermelho | proximo: pergunta ao Ronald | onde: CLAUDE.md:280

## 1. MESMA CLASSE? SIM.

- **x_1, B1/B3:** “cadastro e encerrar o fio sem corrigir a célula” e “regeneração usa a resposta antiga”. `app/ponto/services/declarar_dia.py:217-240`, `app/ponto/portas/celula.py:251-375`.
- **x_3, §6:** “Mesmo quando a regeneração encontra a entrega e barra a célula, a declaração contabiliza o dia como feito”. `app/ponto/services/declarar_dia.py:182-194`.
- **x_4, bloqueio 1:** “A inversão do aceite é herdada.” `app/ponto/portas/celula.py:285-297`.

A classe reincidente é a integração entre cadastro, proteção da célula e escritores concorrentes. `CLAUDE.md:221-225`.

## 2. Julgamento dos bloqueios

| Bloqueio | Origem, contrato e consequência | Ordem operacional |
|---|---|---|
| **B1 — bloqueia** | Nasce na K1 mesmo sem concorrência. K6 recusaria pelo literal `Declare a folga avulsa`. Com marca, o aceite comum chega a `feitos.append(dia)`, grava folga e fecha pergunta com célula divergente. Fora do saldo K1-6. `app/ponto/services/declarar_dia.py:114-117,191,223-240`, `app/chamados/services/validacao.py:597-612`. | Gestor valida pelo cartão. Fila vazia é insuficiente. Evitar o aceite comum durante toda a marca evita esse caminho. `app/chamados/views.py:515-534`. |
| **B2 — bloqueia** | Nasce na K1. O TXT tinha `LOCK TABLE ... IN SHARE MODE`. A marca escreve outra tabela. O consumidor pode gravar `DecisaoHE.NAO` depois da marca. A própria porta declara `nao move dinheiro`. HE está fora da enumeração K1-6. `app/ponto/portas/he.py:336-340,389-410`, `app/folha/services/competencia_paga.py:128-140`. | Esvaziar a fila e garantir ausência de novos consumidores durante os três POSTs elimina a corrida. `app/chamados/reconciliador.py:1713-1718`. Garantia operacional [nao verificado]. |
| **B3 — herdado, saldo K1-6** | Mesma janela do TXT descrita em x_3 §6. `_exp` antecede a transação. Pode mudar `trabalha`, DNA e geradora. A nova marca amplia o alcance dessa corrida. `app/ponto/portas/celula.py:251-300,354-375`. | Marcar sem regeneração, edição ou reversão concorrente. Alteração de vigência também dispara regeneração. `app/escala/signals.py:57-75`. Sem comprovar essa ordem, a dúvida bloqueia o pouso integral. `CLAUDE.md:171`. |
| **B4 — bloqueia** | Seria possível com TXT invalidado sem substituto, mas o produtor localizado fornece substituto. A K1 introduz o desfazimento ordinário pela tela. Perde-se a oportunidade de decisão automática de HE. `app/folha/management/commands/regerar_txt_dominio.py:127`, `app/folha/services/competencia_paga.py:149-164`, `app/chamados/reconciliador.py:1732`. Fora de K1-6. | Só dispara ao desfazer. Outubro já está fora do vigia de hoje/ontem. A decisão manual pela Gestão HE pode recuperar o caso, havendo retrato. `app/ponto/services/vigia_de_hora.py:23-32`, `app/ponto/views.py:556-623`. |

O contrato é literal: “As travas do publicador, do fechamento, da reata e da regeneracao ficam de fora”. `x_6_contrato_k1.md`, K1-6. [nao verificado]

Ocorrência efetiva de B1–B4 e dinheiro errado atribuível a eles [nao verificado].

## 3. QUANTO AFETA

O dado fornecido registra 965 chamados vivos, 499 em cobrança e 116 pessoas. Esses totais medem o caso de origem da K1. Colabs, dias e minutos específicos de B1/B4 [nao verificado].

Sonda para `bin/sonda_leitura.sh`, comparando 09 e 10, com minutos previstos para B1 e minutos efetivamente fora da janela para B4. `app/escala/utils.py:2427-2478`, `app/ponto/services/ponta_pequena.py:39-85`, `bin/sonda_leitura.sh:4-5`.

```python
from collections import defaultdict
from datetime import timedelta
from django.apps import apps
from django.db import connection, transaction
from django.utils import timezone
from colaboradores.models import Empresa, Colaborador
from chamados.models import PerguntaDisputa, DecisaoPergunta
from chamados.juizes import pergunta_respondida
from chamados.services.fio import chamado_que_lista
from chamados.services.validacao import _e_aceite_de_folga
from chamados.reconciliador import eventos_pendentes, filtro_evento_morto
from escala.models import CelulaDia, EventoCelula
from escala.utils import minutos_previstos_do_dia
from folha.export import janela_competencia, competencia_entregue
from holerite.models import Holerite
from ponto.services.declarar_dia import checar_declaracao
from ponto.services.ponta_pequena import motivo_de_nao_decidir, minutos_do_dia
from ponto.portas.he import acima_do_limite
from ponto.turnos import dia_encerrado

def imprimir(rotulo, pares):
    ids = {cid for cid, d in pares}
    print(rotulo, len(ids), len(pares), sum(pares.values()),
          ",".join(f"col{cid:03d}" for cid in sorted(ids)))

with transaction.atomic():
    with connection.cursor() as cur:
        cur.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")
    agora = timezone.now()
    hoje = timezone.localdate()
    Marca = apps.all_models["folha"].get("competenciapagaforadosistema")
    tem_marca = Marca and Marca._meta.db_table in connection.introspection.table_names()

    for e in Empresa.objects.filter(pk__in=(2, 3, 4)):
        for mes in (9, 10):
            tri = (e.pk, mes, 2026)
            ini, fim = janela_competencia(e, mes, 2026)
            txt = bool(competencia_entregue(*tri))
            qs = PerguntaDisputa.objects.filter(
                disputa__colaborador__empresa=e,
                disputa__fechada_em__isnull=True,
                data_evento__range=(ini, fim))
            cols = Colaborador.objects.filter(empresa=e).select_related("empresa")
            marcas = list(Marca.objects.filter(
                empresa=e, mes=mes, ano=2026)) if tem_marca else []
            print("UNIVERSO", tri, ini, fim, "perguntas", qs.count(),
                  "colabs", cols.count(), "TXT", txt,
                  "marcas", len(marcas) if tem_marca else "sem_tabela")

            g, cache = defaultdict(dict), {}
            for p in qs.iterator():
                c, d = p.disputa.colaborador, p.data_evento
                l = DecisaoPergunta.composta(p)
                if (l.validada_em or p.encerrada_no_desligamento()
                    or not chamado_que_lista(p) or not pergunta_respondida(l)
                    or not _e_aceite_de_folga(p)):
                    continue
                if not checar_declaracao(
                    colaborador=c, dias=[d], tipo="folga")["aceitos"]:
                    continue
                if txt or Holerite.objects.filter(
                    colaborador=c, competencia_mes=mes,
                    competencia_ano=2026, lote__publicado_em__isnull=False).exists():
                    continue
                cel = CelulaDia.objects.filter(colaborador=c, data=d).first()
                if cel is None or (cel.origem == "gerada" and cel.trabalha):
                    g["B1_candidato"][c.pk, d] = minutos_previstos_do_dia(c, d)

            for c in cols.iterator():
                for d in CelulaDia.objects.filter(
                    colaborador=c, data__range=(ini, fim),
                    veredito__isnull=False).values_list("data", flat=True):
                    if motivo_de_nao_decidir(c, d, agora, memo={tri: txt}):
                        continue
                    m = minutos_do_dia(c, d, agora, cache=cache)
                    if m <= 0 or acima_do_limite(m, e.limite_decisao_he_min):
                        continue
                    k = (c.pk, d)
                    g["B4_elegivel"][k] = m
                    if eventos_pendentes().filter(colaborador=c, data=d).exists():
                        continue
                    g["B4_sem_pendente"][k] = m
                    if d < hoje - timedelta(days=1):
                        g["B4_fora_horizonte"][k] = m
                    u = EventoCelula.objects.filter(
                        colaborador=c, data=d).exclude(
                            filtro_evento_morto()).order_by("-criado_em").first()
                    if u and u.processado_em and dia_encerrado(c, d, agora=u.criado_em):
                        g["B4_vigia_dispensa"][k] = m
                        if any(x.marcado_em <= u.processado_em and
                               (not x.desfeito_em or u.processado_em < x.desfeito_em)
                               for x in marcas):
                            g["B4_baixa_na_marca"][k] = m
            for rotulo in ("B1_candidato", "B4_elegivel", "B4_sem_pendente",
                           "B4_fora_horizonte", "B4_vigia_dispensa",
                           "B4_baixa_na_marca"):
                imprimir(rotulo, g[rotulo])
```

São candidatos contrafactuais. A retenção de eventos é de sete dias. Causalidade histórica, falsos positivos e negativos e execução da sonda [nao verificado]. `app/chamados/reconciliador.py:1543,1740`.

## 4. DECISÃO — PERGUNTA AO RONALD

O teto acabou. `x_6_contrato_k1.md`, APETITE. Encerrar com lista ao DP deixa sem cumprimento o literal “cadastro pela tela [...] desfazivel pela mesma tela”. `app/docs/CORTES.md:702`. Reduzir exige dispensar parte das decisões K1-2 e K1-5.

**Ronald, qual das duas opções vale?**

- **A — reduzir ao cadastro e à cobrança.** Ficam modelo, admin, K10, espinha de cobrança e marco pago. Saem a marca da proteção K9, do enumerador de células e da recusa automática de HE. Benefício esperado de 499 chamados e 116 pessoas, com três marcas. Exige certificar o recorte e autorizar a redução do contrato. `app/folha/export.py:733-744`, `app/ponto/management/commands/gerar_celulas.py:170-190`, `app/ponto/services/ponta_pequena.py:58-64`, `app/ponto/portas/he.py:396`.
- **B — autorizar uma segunda construção e um verificador**, para cumprir a K1 integral. Mesmo benefício de cobrança, mais as quatro correções abaixo. Impacto adicional [nao verificado].

| Correção mínima | RED | Mutante |
|---|---|---|
| B1 — `_recusa_do_dia` consultar K10 na declaração comum. `declarar_dia.py:114-117`. | POST recusado integralmente, folga/célula/pergunta intactas. | Restituir K6. |
| B2 — `recusar_ponta_pequena` estender a serialização existente à tabela da marca. `he.py:389-396`. | Marca e recusa concorrentes, em duas conexões. | Retirar a proteção da marca. |
| B3 — serializar antes de consultar K9 nas três portas. `celula.py:251-300,738-760,1393-1416`. | Marca vence, célula intacta. | Reutilizar a resposta anterior. |
| B4 — `desfazer` restaurar o sinal elegível pela porta existente. `competencia_paga.py:149-164`, `celula.py:1554`. | Evento baixado durante marca, desfazimento e decisão única. | Suprimir a reemissão. |

Todas essas curas exigem autorização para outra construção. `CLAUDE.md:231-233,277-283`. Certificação concorrente das soluções [nao verificado].

## 5. Órfãos próprios da K1

Confirmadas as seis sobras de x_2 §6, com os respectivos literais:

- `empresas_exportadas_no_escopo` — `app/chamados/views_cobrar.py:96`.
- `competencia_entregue, K6` — `app/chamados/services/fio.py:1733-1734`.
- `K6 ate 2 leituras` — `app/chamados/services/tarefa_do_dia.py:549`.
- `anterior enquanto nao exportada` e `juiz K6` — `app/ponto/management/commands/recusar_ponta_pequena.py:34,55`.
- `JUIZ (K6` — `app/ponto/management/commands/gerar_celulas.py:155,209`.
- `esta competencia foi exportada?` — `app/chamados/tests/test_cobrar_so_o_que_muda_a_folha.py:11-12`.

Outras referências antigas a corrigir em `app/chamados/management/commands/backfill_fio_morto_e4b.py:27`, `app/ponto/management/commands/rederivar_minutos_h06_comp11.py:12` e `app/chamados/tests/test_o261_c_viva_sem_chamado_do_dia.py:388`.

São sobras de prosa. Outros órfãos efetivos pela L-111 [nao verificado]. `app/docs/LEIS.md:139`.

Nenhum arquivo alterado. Houve um desvio da dieta na leitura delegada de `app/chamados/services/validacao.py:511-644`.

## 23/12 07:31 · sessao c6e88a0b2c48 · - · - · origem=Ronald (tmux)

- **B2:** nasce na K1. O TXT estava serializado por `LOCK TABLE ... IN SHARE MODE`, mas a marca é gravada em outra tabela (`app/ponto/portas/he.py:389-410`, `app/folha/services/competencia_paga.py:128-140`). O consumidor real pode gravar recusa depois da marca. Perde-se a regra de parar o automatismo, sem mudança de dinheiro por essa recusa (`app/ponto/portas/he.py:336-340`). Fila vazia mais ausência de novos eventos durante a marcação evita a corrida. K1-6 não inclui a porta de HE (x_6, decisões). Bloqueia pela regressão (`CLAUDE.md:166-170`).

- **B4:** o defeito abstrato existiria na invalidação de TXT sem substituição, mas o único chamador produtivo localizado sempre fornece substituto (`app/folha/models.py:173-200`, `app/folha/management/commands/regerar_txt_dominio.py:127`). Desfazer pela tela introduz caminho produtivo novo, sem recuperar os eventos baixados (`app/folha/admin.py:49-56`, `app/folha/services/competencia_paga.py:149-164`, `app/chamados/reconciliador.py:1732`). Perde-se uma oportunidade de recusa automática, não dinheiro. Outubro está fora do horizonte hoje/ontem (`app/ponto/services/vigia_de_hora.py:23-32`). Não desfazer evita o disparo, mas a reversibilidade é obrigatória (`app/docs/CORTES.md:702`). A recusa manual pela Gestão HE é possível se existir retrato (`app/ponto/views.py:556-623,900-960`). K1-6 não abrange desfazimento (x_6, decisões). Bloqueia pela regressão.

- **Medida:** sonda B4 remetida ao coordenador, usando a competência real, a elegibilidade do consumidor, minutos reais e eventos retidos (`app/ponto/services/ponta_pequena.py:39-85`). Retenção de sete dias limita a atribuição histórica (`app/chamados/reconciliador.py:1543,1740`). Magnitude real [nao verificado].

- As curas concorrentes e a recuperação de evento demandariam nova construção e verificação comportamental, fora do teto consumido (`CLAUDE.md:231-233`, x_6, APETITE). Nenhum arquivo alterado.

## 23/12 07:31 · sessao 4a00dcf85dd6 · - · - · origem=Ronald (tmux)

**Órfãos:** os seis apontamentos de x_2 foram confirmados literalmente, incluindo uma segunda referência indevida ao K6 em `app/ponto/management/commands/gerar_celulas.py:209`. Outras referências desatualizadas estão em `app/chamados/management/commands/backfill_fio_morto_e4b.py:27`, `app/ponto/management/commands/rederivar_minutos_h06_comp11.py:12` e `app/chamados/tests/test_o261_c_viva_sem_chamado_do_dia.py:388`.

São sobras de documentação. As funções novas possuem chamadores. Outros órfãos efetivos pela L-111 [nao verificado]. `app/docs/LEIS.md:139`, `app/folha/services/competencia_paga.py:30,52,65,123-162`, `app/folha/admin.py:52-54`.

Sonda B1 entregue ao agente principal, utilizando a janela real, resposta composta, declaração seca e minutos previstos. Incidência e minutos [nao verificado].

Nenhum arquivo criado, editado ou apagado. Uma janela de leitura excedeu a dieta sem justificativa prévia, `app/chamados/services/validacao.py:511-644`.

## 23/12 07:31 · sessao e2eae5117295 · - · - · origem=Ronald (tmux)

**B1 — bloqueia.** A mesma classe de meia-escrita de x_3 §6, agora possível sem corrida. O TXT vigente é recusado em `app/ponto/services/declarar_dia.py:114-117`, mas a marca ativa bloqueia a célula pelo K9 (`app/ponto/portas/celula.py:354-358`). A declaração aceita os impedimentos e conta `feitos.append(dia)` (`app/ponto/services/declarar_dia.py:182-194`), fechando fio e pergunta (`:235-240`, `app/chamados/services/validacao.py:597-612`). A porta contratava literalmente “As tres partes sao UM ato” (`app/escala/folgas.py:503-509`). A produção alcança essa sequência pelo POST do gestor (`app/chamados/views.py:515-534`). Desfazer a marca não restaura a pergunta nem a célula, e repetir o aceite encontra uma folga pronta (`app/folha/services/competencia_paga.py:155-164`, `app/chamados/services/validacao.py:557-581`). Incidência [nao verificado].

Menor cura em `_recusa_do_dia`, `app/ponto/services/declarar_dia.py:114-117`, consultar K10 na declaração comum, preservando ato humano. RED marca sem TXT e aceite pelo POST recusado integralmente. Mutante restitui K6. Arquivo fora do contrato x_6, portanto exige outra construção autorizada.

**B3 — corrida herdada, ampliada pela K1.** x_3 §6 já documentava leitura anterior à entrega e escrita posterior com a resposta antiga. `_exp` antecede o atomic, e a aquisição condicional de Empresa não o reconfirma (`app/ponto/portas/celula.py:251-300`). Alterar vigência dispara regeneração (`app/escala/signals.py:57-75`), podendo reescrever trabalha, DNA e geradora (`app/ponto/portas/celula.py:354-375`). Edição e reversão têm janelas equivalentes (`:738-760`, `:1393-1416`). Está no saldo expresso K1-6. Marcar sem escritores concorrentes elimina esse intercalamento específico. Fila vazia isoladamente não garante isso. Ocorrências e efeitos financeiros [nao verificado].

Se exigida a cura, antecipar a serialização Empresa → Colaborador à consulta K9 nas três portas e conservar a trava até a escrita. RED concorrente em que marca vence e célula permanece intacta. Mutante mantém `_exp` anterior. Trabalho fora do teto e do escopo escrito, sujeito ao PRINCIPIO (`CLAUDE.md:166-178`).

## 23/12 07:26 · sessao 872ead200c10 · ORDEM-CADASTRO-CELULA · verificador · origem=Code

RESUMO: bloqueia 4 | fila 5 | proximo: corrigir os quatro bloqueios, medir na sombra e rodar a suite certificada | onde: app/ponto/services/declarar_dia.py:217

## 1. Regra e confronto dos leitores

Pelo CORTE-LU2-06-PAGA, a marca representa pagamento por empresa e competência. Pela GUARDA-10-B, a 10 continua recalculável e a 09 conserva sua proteção. `app/docs/CORTES.md:702`, `app/docs/PROMPTS.md:2967`.

| Leitor | Regra exigida | Resultado encontrado |
|---|---|---|
| Cobrança em massa | Excluir paga, identificar motivo e destino DP. | Conforme. `app/chamados/views_cobrar.py:100-128` |
| Cobrança individual | Mesma exclusão, preservando autorização e throttle. | Conforme. `app/chamados/views_cobrar.py:24-65` |
| Vigia do fio | Passivo pago pertence ao DP. | Destino correto, rótulo incorreto. `app/chamados/services/vigia_fio.py:827-835` |
| Tarefa do dia | Veto na extensão automática, preservando as tarefas do colaborador. | Conforme. `app/chamados/services/tarefa_do_dia.py:612-686` |
| Cartório | Respeitar as fronteiras existentes, agora alimentadas pelo K10/K9. | Conforme no caminho ordinário travado. `app/ponto/services/cartorio.py:1083-1099,1313-1330,1426-1434` |
| Célula | K9 protege a competência paga ou com holerite próprio publicado. | Proteção incompleta nas escritas e corridas descritas abaixo. `app/ponto/portas/celula.py:251-254,738-760` |
| Gerador | Incluir marca ativa nas janelas protegidas. | Enumerador conforme, aplicação incompleta. `app/ponto/management/commands/gerar_celulas.py:170-190` |
| HE | Excluir anterior paga, corrente paga da Central e vetar recusa automática. | Leitura conforme, escrita e desfazimento incompletos. `app/ponto/services/he_pendente_lavrado.py:330-346`, `app/ponto/services/gestao_he.py:477-480`, `app/ponto/portas/he.py:370-410` |
| Abandono | Vetar somente o alcance adicional. | Conforme, sob trava de Empresa. `app/ponto/management/commands/marcar_abandono_provisorio.py:77-105` |
| Pautas | Encaminhar ao DP, identificando a fonte verdadeira. | Parcial. `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:101-151`, `app/chamados/services/fabrica_da_celula.py:270-286` |
| Marcos | `paga` pelo K10, `exportada` pelo K6, holerite como evidência independente. | Conforme. `app/ponto/services/fechamento.py:1920-1937` |

## 2. BLOQUEIOS

### B1 — Aceite de folga pode gravar cadastro e encerrar o fio sem corrigir a célula

**Produtor real:** validação pelo cartão do chamado. `app/chamados/views.py:515-534`.

A sequência possível, com marca ativa e sem TXT, é a seguinte.

1. A validação comum chama `validar_pergunta` sem `ato_humano=True`. `app/chamados/services/acoes_disputa.py:27-31`.
2. A guarda de declaração da folga consulta exclusivamente K6 e permite a operação. `app/ponto/services/declarar_dia.py:108-127`.
3. A porta grava `FolgaDia`. `app/escala/folgas.py:526-536`.
4. A regeneração consulta K9 e pula a célula paga. `app/ponto/portas/celula.py:251-254,354-358`.
5. A declaração aceita os impedimentos como informação, fecha o fio e pode retornar sucesso. A validação fecha também a pergunta. `app/ponto/services/declarar_dia.py:179-194,221-240`, `app/chamados/services/validacao.py:597-612`.

**BLOQUEIA.** A marca introduz uma combinação nova de foto cadastrada, célula preservada e pergunta encerrada. A mesma operação precisa decidir integralmente o dia ou recusar integralmente o ato. Valor monetário afetado e quantidade de casos em produção [nao verificado].

### B2 — A recusa automática de HE pode atravessar a marcação

**Produtor real:** consumidor de eventos de célula, executado a cada minuto. `app/config/crons.py:429`, `app/chamados/reconciliador.py:1713-1718`.

A porta automática toma a trava de Empresa somente nas competências integrantes da `GUARDA_COMPETENCIA`. A 10 está fora dessa guarda. `app/ponto/portas/he.py:151-167`, `app/ponto/services/fechamento.py:39-53`.

Na 10, portanto:

- A HE trava o colaborador, consulta K10 e encontra competência aberta. `app/ponto/portas/he.py:370-396`.
- O admin pode adquirir a trava de Empresa e concluir a marcação. `app/folha/services/competencia_paga.py:128-140`.
- A HE prossegue e grava `DecisaoHE.NAO`. A trava SHARE utilizada protege `ExportacaoDominio`, enquanto a marca é escrita em outra tabela. `app/ponto/portas/he.py:389-410`.

**BLOQUEIA.** Existe uma ordem de execução em que a decisão automática é gravada depois da marcação concluída. O consumidor já possui a trava de colaborador, portanto a correção deve respeitar a ordem Empresa → Colaborador. Ocorrência efetiva e diferença monetária [nao verificado].

### B3 — A proteção K9 da regeneração pode vencer antes da escrita

**Produtor real:** regeneração disparada pela alteração da vigência do vínculo. `app/escala/signals.py:57-75`.

A porta calcula `_exp` antes do seu bloco transacional. A aquisição posterior de Empresa, quando necessária por cobrança, não reconfirma esse conjunto. `app/ponto/portas/celula.py:251-254,270-300`.

Se a marca for concluída nesse intervalo, a regeneração usa a resposta antiga e pode alterar `trabalha`, DNA e geradora de uma célula agora protegida por K9. `app/ponto/portas/celula.py:354-375`.

A edição e a reversão têm a mesma janela entre consultar a proteção e escrever. `app/ponto/portas/celula.py:738-760,1393-1416`.

**BLOQUEIA.** A nova proteção da competência paga admite escrita posterior à conclusão do cadastro. Colaboradores atingidos em produção [nao verificado].

### B4 — Desfazer a marca pode deixar HE elegível sem evento para decidir

**Produtores reais:** consumidor de eventos e vigia de hora. `app/config/crons.py:402,429`.

Com a marca ativa, o consumidor encontra `MOTIVO_PAGA`, pula a decisão e posteriormente baixa o evento como processado. `app/ponto/services/ponta_pequena.py:58-64,99-102`, `app/chamados/reconciliador.py:1717-1718,1731-1732`.

Ao desfazer, o K10 volta a responder aberta, porém a porta de desfazimento apenas inativa a marca e grava auditoria. `app/folha/services/competencia_paga.py:149-164`.

O vigia considera também eventos já processados como eventos que não morreram. Se o evento anterior nasceu depois do encerramento do dia, dispensa nova emissão. `app/chamados/reconciliador.py:1585-1588`, `app/ponto/services/vigia_de_hora.py:108-125`.

**BLOQUEIA.** O desfazimento pode reabrir a competência sem restaurar a oportunidade de decisão automática já consumida. A recuperação depende de outro evento ou da evolução do horizonte do vigia. Casos reais [nao verificado].

## 3. FILA

1. **F1 — Pagamento externo identificado como exportação.** A fábrica de perguntas passou a encaminhar limbo pago ao DP, mas escreve a pauta com o título `LIMBO EM COMPETENCIA EXPORTADA` e afirma que a competência foi entregue. O vigia também soma a marca em `exportada`. Produtores reais em `app/chamados/services/fabrica_da_celula.py:216-218,250,281-286`, `app/chamados/management/commands/vigiar_fio_morto.py:234-235`.

2. **F2 — Leitores residuais de competência aberta.** A11, previsto cego e esmeril continuam tratando a marca externa como competência aberta. A foto E4B usa K10 no alcance diário e K6 no mensal. São respostas divergentes na medida, sem efeito financeiro incorreto demonstrado. `app/escala/services/cadastro_realidade.py:679-688`, `app/escala/services/previsto_cego.py:141-149`, `app/ponto/services/esmeril_espelho.py:38-54`, `app/chamados/services/foto_e4b.py:240-256`.

3. **F3 — Diferença devido × pago externo da 10 sem demonstração de destino.** O comando existente de comparação exclui precisamente a competência marcada sem TXT. O corte exige a lista ao DP. A existência de outro produtor dessa lista e dos valores efetivamente pagos fora [nao verificado]. `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:114-137`, `app/docs/PROMPTS.md:2967`.

4. **F4 — Autorização do K10 pendente de registro literal em CORTES.** O juiz está registrado e autorizado em PROMPTS. A frase literal está ausente de CORTES na cópia consultada, enquanto o selo a procura naquele arquivo. `app/core/juizes.py:364-365`, `app/docs/PROMPTS.md:2328`, `bin/tests/test_juiz_novo_tem_corte.sh:37-44`.

5. **F5 — Cobrança concorrente com marcação.** A seleção consulta K10, mas o push posterior utiliza o conjunto anteriormente calculado, sem reconferência. Uma marca concluída nesse intervalo pode deixar passar cobrança. `app/chamados/views_cobrar.py:36-63,98-146`. Ocorrência em produção [nao verificado].

## 4. Competência sem marca

Encontrei as seguintes diferenças deliberadas na volta, mesmo sem marca ativa.

| Caso | Antes → depois | Avaliação |
|---|---|---|
| TXT vigente, cobrança individual | Podia cobrar → exclui. | Exigido pelo portão comum. `app/chamados/views_cobrar.py:34-41` |
| TXT vigente sem holerite | `paga=False` → `paga=True`. | Exigido pelo novo marco. `app/ponto/services/fechamento.py:1926-1937` |
| Holerite publicado sem TXT | `paga=True` → `paga=False`, K9 continua protegido. | Exigido pela distinção das autoridades. `app/folha/export.py:733-744` |
| Corrente exportada, C11 | Reata passa a excluir, lista administrativa permanece incluindo. | Conforme. `app/escala/services/cadastro_realidade.py:644-650,1122-1123` |
| Pauta de folga exportada | Identificação por nome passa a conter PK. | Conforme. `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:121-127` |

No estado estável, o K6 conserva a eleição pelo maior `(gerado_em, pk)` e exclui o último TXT invalidado. K10 individual e em lote delegam a mesma resposta ao K6. `app/folha/models.py:233-265`, `app/folha/export.py:694-708`, `app/folha/services/competencia_paga.py:30-44,65-90`.

Equivalência integral de respostas na frota sem marca [nao verificado].

## 5. Competência marcada sem TXT — escritores e batida de chão

- A marca e seu desfazimento escrevem o cadastro e a auditoria estrita. `app/folha/services/competencia_paga.py:128-163`.
- A tela e o histórico de exportação continuam dependendo do registro real do TXT. O gerador de TXT usa a própria porta de registro de exportação. `app/folha/views.py:298-302,382-383`.
- A batida de chão segue pelo chokepoint com `autoridade_humana=False`, ficando fora da guarda F6 e chegando ao `create`. `app/ponto/services/triagem_batida.py:713-727`, `app/ponto/registro_batida.py:204-237`.
- O gerador geral ainda admite criar célula ausente ou enriquecer DNA nulo no passado. Esses ramos preexistentes não consultam K9. A existência de dias nesses estados nas competências a cadastrar [nao verificado]. `app/ponto/portas/celula.py:1518-1534`.

A afirmação falsa de entrega encontrada na Pauta DP e os escritores problemáticos estão enumerados em F1 e B1–B4.

## 6. Censo dos leitores diretos que permanecem no K6

Considerando marca ativa e ausência de TXT:

| Sítio | Consequência |
|---|---|
| `app/folha/export.py:771,1123` | Sem TXT vigente para comparação ou matrículas efetivamente entregues. Correto. |
| `app/folha/views.py:383` | Sem registro de exportação. Correto. |
| `app/folha/services/ranking_he.py:89-91` | Ranking permanece parcial. Leitura de lavra. |
| `app/ponto/services/fechamento.py:1664,1770,2349,2446` | Mantém os caminhos de aprovação, restauração, recálculo e efeito mensal aplicáveis à competência sem TXT. |
| `app/ponto/services/veredito_celula.py:292,586,661` | Conserva tratamento específico dos atos humanos que atingem TXT. |
| `app/ponto/services/justificativa.py:341` | Sem relavra especial vinculada ao TXT na saída. |
| `app/ponto/services/flip_batida.py:103-108` | Sem relavra especial por entrega. |
| `app/ponto/services/declarar_dia.py:116` | Permite declaração comum de folga. **B1.** |
| `app/escala/folgas.py:460` | Permite alcance automático posterior, sujeito à guarda K9 da regeneração. |
| `app/escala/folgas.py:863,890-900` | Foto futura pode ser sincronizada; regeneração continua sujeita a K9. Efeito em competências autorizadas [nao verificado]. |
| `app/escala/folgas.py:957,1044-1063` | DIFF sem TXT e recálculo on-line. |
| `app/ponto/services/par_relampago_na_lista.py:202-208` | Marca não configura entrega. Preserva a fronteira específica do TXT. |
| `app/chamados/services/materializacao.py:885,1746` | Preserva BUG-PAR e condição específica de dispensa de F6. |
| `app/chamados/services/passivo_validado.py:144,443-449` | Usa caminho de plantio sem exportação. |
| `app/chamados/management/commands/backfill_decisoes_pergunta.py:505,532` | Marca não entra na classificação de exportação. |
| `app/chamados/management/commands/medir_passivo_slot_celula.py:130` | Sem registro TXT para medir seu hash. |
| `app/chamados/services/foto_e4b.py:256` | Alcance mensal continua K6, embora o alcance diário tenha migrado. **F2.** |
| `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:35-45` | Mantém a fronteira TXT do selo. |
| `app/escala/services/cadastro_realidade.py:681`, `app/escala/services/previsto_cego.py:143`, `app/ponto/services/esmeril_espelho.py:50` | Continuam incluindo a marcada no universo aberto. **F2.** |
| `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:114-119` | Exclui a marcada da pauta comparativa. **F3.** |

A migração indiscriminada desses K6 quebraria a distinção exigida pela GUARDA-10-B e pelo BUG-PAR. `app/docs/PROMPTS.md:2967`, `app/chamados/services/materializacao.py:872-885`.

## 7. Corrida e guarda financeira

| Operação | Resultado |
|---|---|
| Marcar × desfazer | Ambas serializam pela mesma Empresa. Desfazimento relê o registro indicado. `app/folha/services/competencia_paga.py:128-133,149-159` |
| Marcar × cartório | Caminho ordinário do cartório toma Empresa antes do colaborador. O ramo de ordem inversa admite lavra ordinária sob trava do colaborador. `app/ponto/services/cartorio.py:1063-1099,2453-2475` |
| Marcar × HE automática | Falta serialização na 10. **B2.** `app/ponto/portas/he.py:151-167,370-410` |
| Marcar × nascimento de TXT pela tela | Ambos tomam a trava de Empresa antes da escrita. `app/folha/views.py:125-127,162-164,298-301`, `app/folha/services/competencia_paga.py:128` |
| Desfazer durante consumo de evento | Retorno do predicado é reversível. O efeito da baixa do evento exige correção. **B4.** `app/folha/services/competencia_paga.py:149-164`, `app/chamados/reconciliador.py:1731-1732` |

**09:** a guarda ainda exige exportação vigente. Uma marca isolada não satisfaz `marcos['exportada']`. A escrita do mensal reconfirma a guarda. `app/ponto/services/fechamento.py:39-53,1902,1926,1959-1963,1124-1148`.

**10:** permanece fora da guarda, inclusive quando marcada. O recálculo continua permitido. `app/ponto/services/fechamento.py:46-53,1959-1963`.

Integridade efetiva do gravado e hashes da 09 [nao verificado].

## 8. Migration 0014 e admin

**Migration**

- A volta para 0013 preserva fisicamente a tabela e o histórico. A reaplicação confere colunas, índice único parcial e três chaves estrangeiras. `app/folha/migrations/0014_competenciapagaforadosistema.py:10-49`.
- A unicidade ativa é garantida no banco por `(empresa, mes, ano)` condicionado a `ativo=True`. `app/folha/migrations/0014_competenciapagaforadosistema.py:88-92`.
- A operação cria tabela nova, com referências à Empresa e ao usuário. Bloqueios efetivos das tabelas referenciadas e duração em produção [nao verificado]. `app/folha/migrations/0014_competenciapagaforadosistema.py:59-83`.

**Admin**

- Inclusão e alteração ficam sob as permissões do ModelAdmin. A alteração exige marca ativa. `app/folha/admin.py:12-14,34-35`.
- O motivo é obrigatório no formulário e validado novamente pelo serviço. `app/folha/admin.py:8-9,49-54`, `app/folha/services/competencia_paga.py:124-127,146-148`.
- Exclusão pela tela é recusada. Empresa, mês, ano, autoria e demais campos históricos ficam somente para leitura na alteração. `app/folha/admin.py:19-38`.
- Um admin com permissão global de alteração pode desfazer marca criada por outro responsável. A autorização específica por empresa ou autoria [nao verificado]. `app/folha/admin.py:27-35,49-56`.
- Ambos os atos efetivos têm autoria, motivo, antes/depois e auditoria estrita no mesmo atomic. `app/folha/services/competencia_paga.py:128-164`.

## 9. Próximo

Corrigir B1–B4. Na medida da sombra, verificar os conjuntos antes, depois e após desfazer, incluindo a diferença contra os 1.134 chamados e 620 colaboradores e a integridade da 09. `app/docs/CORTES.md:702`.

A sombra e a suíte certificada permanecem pendentes, conforme o dado fornecido. Ocorrências e magnitudes dos quatro bloqueios em produção [nao verificado]. [nao verificado]

Revisão exclusivamente por leitura. O hash Git da cópia [nao verificado], pois o diretório fornecido não contém metadados Git acessíveis. Nenhum arquivo criado, alterado ou apagado.

_6729 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
